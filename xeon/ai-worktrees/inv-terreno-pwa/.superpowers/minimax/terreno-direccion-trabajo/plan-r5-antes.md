# terreno-direccion-trabajo: la cuenta general trabaja acotada a la dirección que eligió

Texto único y consolidado (base + r1 + r2 + r3 + crítica ronda 4). No hay capas: lo que no está aquí no vale.
La copia previa a la consolidación está en `plan-antes-de-consolidar.md` (solo referencia histórica).

## Diagnóstico
Regla de César del 6-dic, aprobada vía CEREBRO:
- La cuenta de un departamento (encargado de dirección) solo trabaja con los activos de SU dirección. Eso **ya se
  cumple** en el servidor:
  - `AccesoInventario::direccionDeEncargado` (`app/Support/AccesoInventario.php`) y el scope
    `Activo::scopeVisiblesPara` (`app/Models/Activo.php:209-224`);
  - `ResuelveActivoVisible::activoVisibleOFallar` (`app/Http/Controllers/Api/V1/ResuelveActivoVisible.php`) responde
    404 «No encontrado.», igual para «no existe» que para «no visible»;
  - `AbrirAuditoriaRequest::reglaDelRecinto` (`app/Http/Requests/Inventario/AbrirAuditoriaRequest.php:56-72`);
  - `AltaDeActivoController:38-39` (`crearEn`), que hoy da **403** al encargado con un recinto ajeno: es un oráculo
    (un recinto inexistente da 422 por `GuardarActivoRequest.php:67`). Este plan lo cierra.
- La cuenta GENERAL (`AccesoInventario::veTodo`: super_admin, admin_inventario y auditor_terreno) **elige la
  dirección en el primer paso del asistente**, y desde ahí todo queda acotado a esa dirección. Hoy la elección vive
  solo en el cliente (`useInventarioLocal().fijarRonda`, en IndexedDB) y el servidor no la conoce: con una dirección
  elegida, la API sigue devolviendo y aceptando activos de cualquier dirección.
- César aceptó que para la cuenta general esto es acotamiento de interfaz y de errores, no un límite de seguridad:
  la cuenta tiene permiso sobre todo y puede cambiar de dirección cuando quiera. Aun así el servidor tiene que
  aplicarlo, para que lo de otra dirección se vea igual que algo inexistente, sin oráculo. Las ESCRITURAS también se
  acotan (requisito del coordinador, aprobado por César); el riesgo para la cola offline está en «Fuera de alcance».
- Las rutas de `/api/v1` van en el grupo de `routes/api.php:113`, con middleware `web`: comparten la sesión con
  terreno y con el panel. Por eso el acotamiento va en un scope NUEVO, usado solo por terreno y por `/api/v1`;
  `scopeVisiblesPara` no cambia y el panel (`app/Filament/Resources/ActivoResource.php:79-84`, que usa
  `visiblesPara`) no se toca.
- El cliente de calle decide si la cuenta está en dirección fija mirando la prop compartida
  `inventario.direccion` (`resources/js/terreno/hooks/useInventarioLocal.ts:55`, sin mirar `modo`), y
  `lib/inventario/ronda.ts:48` rechaza rondas de otra dirección. Si el servidor rellenara `inventario.direccion` en
  modo `ronda`, la cuenta general quedaría trabada en la primera dirección elegida. Por eso
  `ContextoInventarioData::para` (`app/Data/Terreno/Inventario/ContextoInventarioData.php:40-55`) **no se toca**: en
  modo `ronda` `direccion` sigue en null, y la elección se expone solo como `direccion_de_trabajo_id` en
  `BootstrapData` (`app/Data/Inventario/BootstrapData.php:24-34`).
- Borrado de direcciones (para el test de dirección borrada): `Direccion` (`app/Models/Direccion.php:26-29`) NO usa
  `SoftDeletes` y la tabla no tiene `deleted_at` (`database/migrations/2026_11_26_000001_crear_direcciones.php:20-26`).
  Las FK hacia `direcciones` son `restrictOnDelete` en `recintos.direccion_id`
  (`2026_11_26_000002_crear_recintos.php:23`), `activos.direccion_id` (`2026_11_26_000004_crear_activos.php:39`) y
  `movimientos_inventario.{de,a}_direccion_id` (`2026_11_26_000006_crear_movimientos_inventario.php:27-28`), y
  `nullOnDelete` en `users.direccion_id` (`2026_11_26_000011_agregar_direccion_id_a_users.php:21`).

## Datos de cliente
No. No hay datos nuevos de personas. En la sesión se guarda un id entero de dirección.

## Patrones de diseño
**No** (Refactoring Guru): son una clave de sesión, un scope y un endpoint. No hay estructura que modelar.

## Reglas del constructor
- Rutas permitidas (y solo estas):
  - `app/Support/AccesoInventario.php` y `app/Support/DireccionDeTrabajo.php` (nuevo);
  - `app/Models/Activo.php`, solo el scope nuevo;
  - `app/Http/Controllers/Api/V1/{BootstrapController,BuscarActivoController,ResuelveActivoVisible,AuditoriaRecintoController}.php`;
  - `app/Http/Controllers/Api/V1/DireccionDeTrabajoController.php` (nuevo);
  - `app/Http/Requests/Inventario/{AbrirAuditoriaRequest,RegistrarDetallesRequest,ElegirDireccionDeTrabajoRequest}.php`,
    el último nuevo;
  - `app/Http/Requests/Api/V1/GuardarActivoRequest.php`;
  - `app/Http/Controllers/Terreno/{InventarioController,ChecklistDeSalaController}.php`;
  - `app/Data/Inventario/BootstrapData.php`;
  - `routes/api.php`;
  - `resources/js/consola/types/generated.d.ts`, **solo** regenerado con `npm run types:generate`;
  - `tests/Feature/Inventario/Api/DireccionDeTrabajoTest.php` (nuevo) y `tests/Unit/DireccionDeTrabajoEstructuraTest.php`
    (nuevo);
  - `tests/Feature/Inventario/Api/AltaDeActivosTest.php`, **solo** la aserción de `:121-132` (ver Tarea 1).
- **No se modifican:** `AltaDeActivoController`, `VerificarActivoController`, `FotoDeActivoController`,
  `OcrDeActivoController`, `app/Http/Requests/Api/V1/VerificarActivoRequest.php`,
  `app/Data/Terreno/Inventario/ContextoInventarioData.php`, `app/Http/Middleware/TerrenoInertiaRequests.php`,
  `resources/js/**` (salvo el `generated.d.ts` regenerado), `app/Filament/**` y las policies.
- **Tests existentes:** no se edita ninguno. Si cualquier test existente queda rojo, el constructor NO lo edita, lo
  anota en `bloqueo.md` (archivo, test, salida) y se detiene. Única excepción: la aserción de
  `tests/Feature/Inventario/Api/AltaDeActivosTest.php:121-132`, descrita en la Tarea 1.
- Zona sensible (autorización): la revisa Opus.
- Prohibido: Docker, carga-segura, `CARGA_MAX*`, `composer install/update`, `npm ci/install`, la suite completa,
  Playwright, push y `claude-arquitecto.sh`. No editar `verificacion.txt` ni el plan. No leer `.env`. No levantar
  ninguna base de datos.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks y sin
  atribución a una IA. Un hook que bloquea va a `bloqueo.md` y se para ahí.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: la dirección de trabajo en la sesión, el scope, el endpoint y el acotamiento

### Implementación
1. `App\Support\DireccionDeTrabajo` (`final`, métodos estáticos, sin estado estático: Octane):
   - `const string CLAVE = 'inventario.direccion_de_trabajo'`;
   - `fijar(Illuminate\Contracts\Session\Session $sesion, int $direccionId): void` y `olvidar(Session $sesion): void`;
   - `de(User $usuario, Illuminate\Http\Request $peticion): ?int`, en este orden (el mismo de `scopeVisiblesPara`):
     - `veTodo` → si `! $peticion->hasSession()`, null. Si la sesión tiene la clave y la dirección existe
       (`Direccion::query()->whereKey($id)->exists()`), ese id. Si la clave está pero la dirección ya no existe,
       llama a `olvidar` y devuelve null. Sin clave, null;
     - encargado → `AccesoInventario::direccionDeEncargado($usuario)`; la sesión se ignora, porque el encargado no
       elige;
     - cualquier otro → null;
   - el resultado se calcula **una vez por petición**: se guarda en `$peticion->attributes`, clave
     `direccion_de_trabajo`, guardando también el null con un centinela.
2. `Activo::scopeVisiblesEnTerrenoPara(Builder $q, User $usuario, ?int $direccionDeTrabajo)`:
   - aplica `visiblesPara($usuario)`;
   - si `$direccionDeTrabajo` no es null, suma `where('direccion_id', $direccionDeTrabajo)`;
   - quien lo llama le pasa el valor ya resuelto con `DireccionDeTrabajo::de($usuario, $request)`;
   - sin dirección elegida, la cuenta general queda **sin acotar, como hoy** (no se rompen las colas offline que ya
     están en los teléfonos; el asistente obliga a elegir en el paso 1).
3. `PUT /api/v1/direccion-de-trabajo` (`api.v1.direccion-de-trabajo.fijar`) y `DELETE` (`…olvidar`), dentro del
   grupo de `routes/api.php:113` (con su `mfa`, `sesion.acotada` y throttle), en `DireccionDeTrabajoController`:
   - `ElegirDireccionDeTrabajoRequest`: `authorize()` = `veTodo`, evaluado ANTES de validar (mismo patrón que
     `AbrirAuditoriaRequest:33-40`); reglas: `direccion_id` requerido, entero y `exists:direcciones,id`;
   - `fijar` hace `DireccionDeTrabajo::fijar` y responde `204`;
   - `olvidar` abre con `abort_unless(AccesoInventario::veTodo($usuario), 403)`, hace `DireccionDeTrabajo::olvidar`
     y responde `204`;
   - el encargado y las cuentas sin rol de inventario reciben 403 en los dos verbos;
   - cambiar de dirección = otro `PUT`. La dirección se olvida también al cerrar sesión (`routes/web.php:56-62`
     invalida la sesión).
4. Lecturas acotadas:
   - `ResuelveActivoVisible::activoVisibleOFallar` mantiene su firma y usa `request()` (con Octane es el de cada
     petición) para obtener `DireccionDeTrabajo::de($usuario, request())` y llamar a `visiblesEnTerrenoPara`. Así
     quedan acotados `Verificar`, `Foto` y `Ocr` sin tocar sus controladores;
   - `BuscarActivoController` usa `visiblesEnTerrenoPara`;
   - `BootstrapController`: el `indice` usa `visiblesEnTerrenoPara`; `recintos` se filtra por
     `where('direccion_id', $d)` cuando `DireccionDeTrabajo::de` no es null; `direcciones` sigue trayendo TODAS
     para la cuenta general (el paso 1 necesita la lista para cambiar);
   - `InventarioController` usa `visiblesEnTerrenoPara`, y `destinos()` (`:78`) filtra los recintos por
     `DireccionDeTrabajo::de($usuario, $request)` cuando no es null;
   - `ChecklistDeSalaController`: después de resolver el recinto (`:32`), si `DireccionDeTrabajo::de(...)` no es
     null y difiere de `$recinto->direccion_id`, responde el MISMO `abort(404)` de sus líneas 33-34.
5. Escrituras acotadas, sin oráculo:
   - **Alta:** `GuardarActivoRequest` (`app/Http/Requests/Api/V1/GuardarActivoRequest.php:67`): con
     `DireccionDeTrabajo::de($usuario, $this)` no nulo, la regla de `recinto_id` pasa a
     `Rule::exists('recintos','id')->where('direccion_id', $d)`. Para el encargado eso convierte el 403 de hoy en el
     MISMO 422 que un recinto inexistente. `AltaDeActivoController` no se modifica.
   - **Abrir auditoría:** `AbrirAuditoriaRequest::reglaDelRecinto` usa `DireccionDeTrabajo::de` en vez de
     `direccionDeEncargado` (para el encargado es lo mismo; para la cuenta general suma lo elegido).
   - **Auditoría existente (`show`, `detalles`, `cerrar`):** el chequeo va dentro de
     `AuditoriaRecintoController::autorizar()` (`:141`) y en `RegistrarDetallesRequest::authorize()` (antes de
     validar). La dirección del recinto se obtiene con
     `Recinto::query()->whereKey($auditoria->recinto_id)->value('direccion_id')`, nada de relaciones perezosas. Si
     hay dirección de trabajo y difiere, lanza
     `throw (new ModelNotFoundException)->setModel(AuditoriaRecinto::class, [$auditoria->getKey()])`.
   - **Verificar:** el activo se acota (404 si es de otra dirección, vía `ResuelveActivoVisible`). El DESTINO de un
     traslado NO se acota, ni para el encargado ni para la cuenta general: `VerificarActivoRequest` no se toca. Se
     conservan la solicitud de traslado entre direcciones del encargado y el traslado A→B del auditor
     (`tests/Feature/Inventario/Api/VerificacionDeActivoTest.php:30-54`), sin editar esos tests.
6. `BootstrapData` suma `public ?int $direccion_de_trabajo_id` como ÚLTIMO parámetro del constructor, y
   `BootstrapController` lo pasa por nombre: para el encargado vale `$direccionFija`; para la cuenta general,
   `DireccionDeTrabajo::de($usuario, $request)`. Se regenera `resources/js/consola/types/generated.d.ts` con
   `npm run types:generate`.
7. `ContextoInventarioData` no cambia: en modo `ronda` `direccion` sigue en null (ver Diagnóstico).
8. Excepción única sobre tests existentes: en `tests/Feature/Inventario/Api/AltaDeActivosTest.php:121-132`
   (encargado A da de alta en el recinto B), la primera aserción pasa de `assertForbidden()` a
   `assertUnprocessable()`, con los mismos errores de `recinto_id` que para el id 999999. Es intencional: cierra un
   oráculo que ya existía. El resto del archivo no se toca.

### Tests de aceptación
`tests/Feature/Inventario/Api/DireccionDeTrabajoTest.php`:
- Escenario: `$this->e = Tests\Support\Inventario\EscenarioApiInventario::montar()` en `beforeEach` (direcciones
  `dirA` y `dirB`; recintos `recintoA1`, `recintoA2` y `recintoB`; activos `MUNG-900001` = `activoA` y
  `MUNG-900002` = `activoB`; perfiles `auditor`, `admin`, `encargadoA` y `usuario` vía `$e->perfil(...)`; segundo
  factor superado). Cada petición a `/api/v1` lleva `EscenarioApiInventario::cabeceras()` (trae `Idempotency-Key` y
  `Accept: application/json`). En el mismo `beforeEach`: `Storage::fake('activos')` y `Queue::fake()`.
- Foto: en el `beforeEach`, `Storage::disk('activos')->put('fotos/b.webp', RecorteDePrueba::webp())` y
  `$e->activoB->forceFill(['foto_path' => 'fotos/b.webp'])->save()`. El disco es `activos`, el mismo que usa
  `FotoDeActivoController.php:38`.
- Cuerpo OCR válido (el mismo de `tests/Feature/Inventario/Ocr/RegistrarOcrDeActivoTest.php:61-66`, que cumple
  `RegistrarOcrRequest::rules()` y `after()`): `campo` = `'serial_fabricante'`, `valor_wasm` = `'5cd1234xyz'`,
  `confianza_wasm` = `'0.91'`, `recorte` =
  `UploadedFile::fake()->createWithContent('recorte.webp', Tests\Support\Inventario\RecorteDePrueba::webp())`.
  Enviado con `->post(...)` (multipart) y las cabeceras del escenario.
- «Igual que inexistente» para un activo significa: mismo status y `assertExactJson(['message' => 'No encontrado.'])`
  en las dos respuestas (la de B y la de un código inexistente con formato válido, p. ej. `MUNG-999999`).
- «Igual que inexistente» para una auditoría significa: mismo status (404) y mismo mensaje normalizando el id:
  `str_replace((string) $idB, 'ID', $mensajeB) === str_replace('999999', 'ID', $mensajeInexistente)`.
  `assertExactJson` directo no puede dar idéntico, porque el mensaje incluye el id.

1. **Permisos del `PUT`:** el auditor hace `PUT` con A → 204. El auditor con id 999999 → 422. El encargado de A con
   B → **403**. El encargado de A con A → **403**. El usuario común → 403.
2. **`DELETE`:** el auditor, después de un `PUT` con A, hace `DELETE` → 204, y
   `expect(session()->has(DireccionDeTrabajo::CLAVE))->toBeFalse()`. El `DELETE` del encargado de A → 403; el del
   usuario común → 403.
3. **Encargado de A sobre B → como inexistente:**
   - `GET /api/v1/activos/lookup?q=MUNG-900002` → 404 igual que inexistente;
   - `GET /api/v1/activos/MUNG-900002/foto` → 404 con `assertExactJson(['message' => 'No encontrado.'])`;
   - `POST /api/v1/activos/MUNG-900002/verificar` → 404 igual que inexistente, y `activoB` no cambia en la base;
   - `POST /api/v1/activos/MUNG-900002/ocr` con el cuerpo OCR válido → `assertNotFound()` primero, y después el
     mismo JSON exacto que el mismo cuerpo contra `MUNG-999999`;
   - `POST /api/v1/activos` con `recinto_id` de `recintoB` → 422 con status y errores idénticos a los de
     `recinto_id` 999999, y `Activo::count()` no cambia;
   - `POST /api/v1/auditorias` con `recintoB` → la misma respuesta (status y cuerpo) que con un recinto inexistente.
4. **Encargado de A sobre A (control positivo):** lookup de `MUNG-900001`, verificar `MUNG-900001` y el alta en
   `recintoA1` responden 2xx; `POST /api/v1/activos/MUNG-900001/ocr` con el cuerpo válido → 202.
5. **Cuenta general sin elegir** (`it` propio): lookup y verificar funcionan sobre `MUNG-900001` y `MUNG-900002`
   (comportamiento actual), y `GET /api/v1/activos/MUNG-900002/foto` → **200** (control positivo de la foto).
6. **Cuenta general tras `PUT` con A:**
   - sobre A: lookup, verificar, alta en `recintoA1` y abrir auditoría en `recintoA1` responden 2xx;
     `POST /api/v1/activos/MUNG-900001/ocr` con el cuerpo válido → **202** (control positivo del OCR);
   - lookup de `MUNG-900002` → 404 igual que inexistente;
   - `GET /api/v1/activos/MUNG-900002/foto` → 404 con `assertExactJson(['message' => 'No encontrado.'])` (el mismo
     archivo que en el test 5 daba 200);
   - verificar `MUNG-900002` → 404 igual que inexistente, y `activoB` no cambia;
   - `POST /api/v1/activos/MUNG-900002/ocr` con el cuerpo válido → `assertNotFound()` primero, y después el mismo
     JSON exacto que contra `MUNG-999999`;
   - alta con `recinto_id` de `recintoB` → status y errores idénticos a los de 999999, `Activo::count()` no cambia;
   - abrir auditoría en `recintoB` → la misma respuesta que con un recinto inexistente;
   - una auditoría de `recintoB` (creada con `AuditoriaRecinto::factory()` antes del `PUT`):
     `GET /api/v1/auditorias/{idB}`, `POST /api/v1/auditorias/{idB}/detalles` con el cuerpo vacío y
     `POST /api/v1/auditorias/{idB}/cerrar` responden igual que inexistente (id 999999), con la normalización de id;
   - el traslado no se acota: `POST /api/v1/activos/MUNG-900001/verificar` con el `recinto_id` de `recintoB` → 200,
     igual que hoy.
7. **Cuenta general: `PUT` con A y luego `PUT` con B:** lookup de `MUNG-900002` → 2xx y lookup de `MUNG-900001` →
   404 igual que inexistente.
8. **Bootstrap tras `PUT` con A** (cuenta general), `GET /api/v1/bootstrap`:
   - los ids de `recintos` son exactamente los de `recintoA1` y `recintoA2`;
   - `indice`: `toHaveKey(HuellaDeBusqueda::de('MUNG-900001'))`, `not->toHaveKey(HuellaDeBusqueda::de('MUNG-900002'))`,
     `not->toHaveKey(HuellaDeBusqueda::de('SN-SINT-B1'))` y `array_values($indice)` no contiene `MUNG-900002`
     (mismas aserciones que `BootstrapTest.php:67-72`);
   - `direcciones` trae A y B;
   - `direccion_de_trabajo_id` = id de A.
   Además, el bootstrap del encargado de A trae `direccion_de_trabajo_id` = id de A (su dirección fija).
9. **Bootstrap sin elegir** (`it` propio, cuenta general): `recintos` trae los tres recintos, `direcciones` trae A y
   B, y `direccion_de_trabajo_id` es null.
10. **La elección no rellena el contexto de la app de calle (opción B):** tras `PUT` con A, la cuenta general hace
    `GET /terreno/activos/MUNG-900001` y la prop compartida Inertia `inventario` tiene `modo` = `'ronda'` y
    `direccion` = null (`assertInertia(fn ($p) => $p->where('inventario.modo', 'ronda')->where('inventario.direccion', null))`);
    y `GET /api/v1/bootstrap` en la misma sesión trae `direccion_de_trabajo_id` = id de A.
11. **Terreno (Inertia), cuenta general tras `PUT` con A:**
    - `GET /terreno/activos/MUNG-900002` → 404;
    - `GET /terreno/auditorias/{id de recintoB}` → 404;
    - `GET /terreno/activos/MUNG-900001` → la prop `destinos` no está vacía y todos sus elementos son recintos de A.
12. **El panel no cambia:** el perfil `admin` hace `PUT` con A y, en la misma sesión,
    `GET ActivoResource::getUrl('index')` (panel `admin`, path `admin`, slug `activos`: `/admin/activos`;
    `app/Providers/Filament/AdminPanelProvider.php:54-55`, `app/Filament/Resources/ActivoResource.php:67` y `:236`)
    → `assertOk()`, `assertSee('MUNG-900001')` y `assertSee('MUNG-900002')`. Es una petición HTTP real, que pasa
    por el middleware de sesión.
13. **Usuario con los dos roles** (`veTodo` y encargado de A) hace `PUT` con B: queda acotado a B, no a su dirección
    fija (lookup de `MUNG-900002` → 2xx; lookup de `MUNG-900001` → 404 igual que inexistente).
14. **Dirección elegida que deja de existir:** se crea `$c = Direccion::factory()->create()` sin recintos, sin
    activos, sin movimientos y sin usuarios que la referencien (las FK `restrictOnDelete` lo exigen). La cuenta
    general hace `PUT` con C → 204. Luego `$c->delete()` (no hay `SoftDeletes`: es borrado real, y
    `Direccion::whereKey()->exists()` ya no la encuentra). `GET /api/v1/bootstrap` → `direccion_de_trabajo_id`
    null, y `expect(session()->has(DireccionDeTrabajo::CLAVE))->toBeFalse()`.

`tests/Unit/DireccionDeTrabajoEstructuraTest.php` (sin base de datos; `tests/Unit` no hereda `TestCase`,
`tests/Pest.php:21-23`). Resuelve las rutas con `dirname(__DIR__, 2).'/app/...'`, sin helpers de Laravel, y FALLA si
falta un archivo esperado (`expect(file_exists(...))->toBeTrue()`):
- (a) ningún archivo de `app/Http/Controllers/Api/V1/` ni `app/Http/Controllers/Terreno/{InventarioController,ChecklistDeSalaController}.php`
  contiene `->visiblesPara(` (todos usan `visiblesEnTerrenoPara`), y ninguno calza
  `/visiblesEnTerrenoPara\([^,]+,\s*null/`;
- (b) cada archivo de esos directorios que contiene `visiblesEnTerrenoPara(` contiene también, en el mismo archivo,
  `DireccionDeTrabajo::de(`. Límite aceptado: la regex no prueba el flujo de datos; eso lo cubren los tests de
  comportamiento 6 y 7;
- (c) contienen `DireccionDeTrabajo::de(`: `GuardarActivoRequest`, `AuditoriaRecintoController`,
  `RegistrarDetallesRequest`, `ChecklistDeSalaController`, `InventarioController`, `AbrirAuditoriaRequest`,
  `BootstrapController`, `BuscarActivoController` y `ResuelveActivoVisible`;
- (d) `app/Jobs`, `app/Services` y `app/Filament` no contienen `visiblesEnTerrenoPara` ni `DireccionDeTrabajo`.

### Verificación de la Tarea 1 (primero `--rojo`, después verde)
`bash -c 'set -e; ./vendor/bin/pest tests/Unit/DireccionDeTrabajoEstructuraTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test app tests/Feature/Inventario/Api/DireccionDeTrabajoTest.php tests/Feature/Inventario/Api/AltaDeActivosTest.php tests/Unit/DireccionDeTrabajoEstructuraTest.php; ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support app/Http/Controllers/Api/V1 app/Http/Controllers/Terreno app/Http/Requests/Inventario app/Http/Requests/Api/V1 app/Data/Inventario app/Models/Activo.php; npm run types:check'`

Los tests de base de datos (`DireccionDeTrabajoTest`, `tests/Feature/Inventario/Api/*`, `tests/Feature/Terreno/*`,
`tests/Feature/Inventario/Panel/*`) corren en GitHub; en local no hay base. Si `pest` local de esos archivos falla
solo por conexión a la base, no se cuenta como rojo ni verde: se anota en el reporte. La Tarea 1 NO se aprueba sin
`DireccionDeTrabajoTest` en verde en GitHub, visible en el log.

## Verificación final
- `verificar.sh terreno-direccion-trabajo final 'red-team-fuzzer .'`
- `verificar.sh terreno-direccion-trabajo final 'universal-pattern-detector .'`
- El arquitecto empuja y corre `ci-github.sh`. Los tests de base de datos de este plan se dan por verdes solo con la
  suite de GitHub en verde y `DireccionDeTrabajoTest` visible en el log del job (`gh run view --log | grep`).

## Fuera de alcance
- La interfaz de los asistentes: va en el plan `terreno-asistentes`, que consume `PUT /api/v1/direccion-de-trabajo`
  y `direccion_de_trabajo_id`.
- Las policies y el panel Filament.
- Elegir dirección para el encargado: no elige.
- `resources/js/terreno/hooks/useInventarioLocal.ts`: no se toca (opción B, ver Diagnóstico).
- **Nota sobre la cola offline (riesgo conocido, no resuelto en este plan):** una escritura encolada para otra
  dirección (`verificar`, `ocr`, `detalles`, `cerrar`) recibe 404 al sincronizar y **se pierde**:
  `resources/js/terreno/hooks/useColaInventario.ts:101` clasifica todo 4xx como rechazo, `:316` hace
  `quitarMutacion` (la borra de IndexedDB) y `rechazadas` es un `useState` (`:169`) que vive solo en memoria. Por eso
  el plan hermano `terreno-asistentes` tiene como PRECONDICIÓN bloquear en la UI el cambio de dirección (`PUT`)
  mientras la cola tenga mutaciones pendientes. El servidor no puede comprobarlo.

## Crítica
Con `ARQ_CRITICOS=copilot,deepseek,opus` y `ARQ_DEEPSEEK_MUNI=1`.

PLAN_LISTO
