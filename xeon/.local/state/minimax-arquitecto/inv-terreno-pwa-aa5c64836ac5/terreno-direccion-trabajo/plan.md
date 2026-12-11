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
  aplicarlo, para que lo de otra dirección se vea igual que algo inexistente, sin oráculo. Las ESCRITURAS también se acotan
  (requisito del coordinador, aprobado por César); el riesgo para la cola offline está en «Fuera de alcance».
- **Oráculo del alta para cuentas SIN rol de inventario (se cierra en este plan):** hoy
  `GuardarActivoRequest::authorize()` (`:29-32`) solo exige sesión. Para `usuario`, `administrador` y el encargado sin
  dirección, un recinto que existe da 403 (`AltaDeActivoController.php:38-39`, `crearEn`) y uno inexistente da 422:
  pueden enumerar recintos. Se cierra con el patrón de `AbrirAuditoriaRequest.php:33-41` (403 antes de validar). No
  se usa `can('create', Activo::class)`: `ActivoPolicy::create` (`app/Policies/ActivoPolicy.php:64-67`) excluye al
  encargado, que `AltaDeActivosTest.php:128-130` espera en 201. El único test existente que da de alta con esas
  cuentas, `AltaDeActivosTest.php:134-140`, ya espera 403 (y 401 al anónimo): sigue verde. Comprobado con
  `grep -rnE "api/v1/activos['\"]|activos\.store" tests`: todas las altas están en `AltaDeActivosTest.php`
  (`:59, :82, :93, :105, :124, :130, :137, :141, :146, :159-160, :170, :178, :190, :215, :225-227, :238, :256`), y
  sus actores son `auditor`, `admin`, `encargadoA` o anónimo, salvo `:137` (`usuario`, `administrador`,
  `encargadoSinDireccion`, que espera 403). Ningún test espera 422 de una cuenta sin rol. Con
  `grep -rlnE "perfil\('usuario'\)|perfil\('administrador'\)|encargadoSinDireccion" tests` salen además
  `ReglasDeLaApiTest.php`, `BusquedaYFotoTest.php` y `BootstrapTest.php`, que no hacen altas.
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
- **Otros usos que podrían romperse con el parámetro nuevo de `BootstrapData`:** `grep -rn "BootstrapData\|direccion_de_trabajo" tests app`
  solo encuentra `app/Http/Controllers/Api/V1/BootstrapController.php:7` y `:86` (la única construcción, que este plan
  edita). Ningún test construye `BootstrapData` ni usa `direccion_de_trabajo`, y ningún test de `/api/v1/bootstrap`
  usa `assertExactJson` ni `assertJsonStructure`, así que agregar el campo no rompe aserciones. Fuera de PHP, el
  tipo generado `BootstrapData` (`resources/js/consola/types/generated.d.ts:77`) no lo importa nadie: la app de calle
  usa su propio tipo `Bootstrap`, escrito a mano (`resources/js/terreno/lib/inventario/apiInventario.ts:29`), que este
  plan no toca. Regenerar los tipos no rompe ningún `.ts` (`npm run types:check` lo comprueba).
- **Cambio de comportamiento aceptado (cuenta con los dos roles):** hoy `AbrirAuditoriaRequest::reglaDelRecinto`
  (`:60-62`) usa `direccionDeEncargado`, así que un usuario que es `veTodo` y además encargado queda acotado a su
  dirección de encargado al abrir una auditoría. Con `DireccionDeTrabajo::de`, que mira `veTodo` primero, esa
  cuenta queda SIN acotar mientras no elija dirección, y acotada a lo que elija después. Es coherente con
  `scopeVisiblesPara`, pero es un cambio.
- **Traslados:** el traslado entre direcciones sigue disponible en la ficha de terreno (`InventarioController::destinos()`,
  `:78`, no se filtra) y en la API (`VerificarActivoRequest` no se toca). Se acota el activo que se opera, no el
  destino.

## Datos de cliente: no
Son activos e inventario municipal. No se agregan ni se exponen datos de personas: en la sesión solo se guarda un id
entero de dirección.

## Patrones de diseño (Refactoring Guru)
**No** (Refactoring Guru): son una clave de sesión, un scope y un endpoint. No hay estructura que modelar.

## Docker permitido
SOLO `tools/dev/test-aislado.sh dir_trabajo <archivos de test> [flags de pest]` (contenedor desechable
sobre el stack local ya levantado; ver su cabecera, `tools/dev/test-aislado.sh:2-20`). El nombre es `dir_trabajo`
en todos lados: el script solo acepta `^[a-z0-9_]{1,32}$` (`tools/dev/test-aislado.sh:49`) y con guiones sale 2 sin
correr Pest; el slug de `verificar.sh` sigue siendo `terreno-direccion-trabajo`. Si `test-aislado.sh` sale con un
código distinto de 0 o 1, o su salida no muestra que Pest corrió (no aparece el resumen `Tests:` de Pest), es un
FALLO DE ENTORNO y no un rojo ni un verde: el constructor se detiene y lo reporta en `bloqueo.md`. Ojo: el script
también sale 1 por entorno (`:77`, `:78`, `:93`, `:189`, p. ej. «No corre … levanta el stack»), por eso la salida 1
sin resumen de Pest cuenta como fallo de entorno. Ningún otro comando docker:
prohibidos `docker` directo, `docker compose`, tocar contenedores (crear, parar, reiniciar, borrar), `carga-segura`
y `CARGA_MAX*`. Si el stack local no está arriba, no se levanta: se anota en `bloqueo.md` y se detiene.

## Reglas del constructor
- Rutas permitidas (y solo estas):
  - `app/Support/DireccionDeTrabajo.php` (nuevo);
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
  - `tests/Feature/Inventario/Api/AltaDeActivosTest.php`, **solo** el título de `:121` y la aserción de `:125`
    (ver Tarea 1, punto 8).
- **No se modifican:** `AltaDeActivoController`, `VerificarActivoController`, `FotoDeActivoController`,
  `OcrDeActivoController`, `app/Http/Requests/Api/V1/VerificarActivoRequest.php`,
  `app/Data/Terreno/Inventario/ContextoInventarioData.php`, `app/Http/Middleware/TerrenoInertiaRequests.php`,
  `resources/js/**` (salvo el `generated.d.ts` regenerado), `app/Filament/**`, las policies y
  `routes/api/inventario-auditorias.php` (las cuatro rutas de auditoría viven ahí; no hace falta tocarlas: el
  acotamiento va en `autorizar()` y en `RegistrarDetallesRequest`).
- **Tests existentes:** no se edita ninguno. Si cualquier test existente queda rojo (en la verificación de la tarea
  con `test-aislado.sh` o en la del arquitecto), el constructor NO lo edita, lo anota en `bloqueo.md` (archivo, test,
  salida) y se detiene; se resuelve con un replan. Única excepción: la aserción de
  `tests/Feature/Inventario/Api/AltaDeActivosTest.php` (título de `:121` y línea `:125`), descrita en la Tarea 1,
  punto 8. Es la única edición permitida a un test existente.
- **No se modifica** tampoco `app/Support/AccesoInventario.php`: se usa tal cual.
- Zona sensible (autorización): la revisa Opus.
- Prohibido: Docker salvo lo de «Docker permitido», carga-segura, `CARGA_MAX*`, `composer install/update`, `npm ci/install`, la suite completa,
  Playwright, push y `claude-arquitecto.sh`. No editar `verificacion.txt` ni el plan. No leer `.env`. No levantar
  ninguna base de datos ni ningún contenedor.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks y sin
  atribución a una IA. Un hook que bloquea va a `bloqueo.md` y se para ahí.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: la dirección de trabajo en la sesión, el scope, el endpoint y el acotamiento

### Implementación
1. `App\Support\DireccionDeTrabajo` (`final`, métodos estáticos, sin estado estático: Octane):
   - `const string CLAVE = 'inventario.direccion_de_trabajo'`;
   - `fijar(Illuminate\Contracts\Session\Session $sesion, User $usuario, int $direccionId): void` guarda en la clave
     el valor `['usuario' => $usuario->getKey(), 'direccion' => $direccionId]`, atado a la cuenta (el login hace
     `session()->regenerate()`, que conserva los datos: sin esto, otra cuenta general que entre en el mismo navegador
     sobre una sesión no invalidada heredaría la dirección). `olvidar(Session $sesion): void` borra la clave;
   - `de(User $usuario): ?int`. Resuelve SIEMPRE con `request()`, la petición base del contenedor (con Octane es
     la de cada petición); nunca recibe ni usa la copia de un `FormRequest` (`$this`) ni un `$request` inyectado.
     Orden (el mismo de `scopeVisiblesPara`):
     - `veTodo` → si `! request()->hasSession()`, null. Lee `$valor = request()->session()->get(self::CLAVE)`; sin
       clave, null. Se trata como AUSENTE (llama a `olvidar` y devuelve null) todo valor que no tenga la forma
       `array{usuario:int, direccion:int}`, o cuyo `usuario` no sea `$usuario->getKey()`. En `direccion` se acepta un
       `int` positivo o un string numérico positivo (`is_string($v) && ctype_digit($v) && (int) $v > 0`), convertido a
       `int`; cualquier otra cosa cuenta como forma inválida. PHPStan nivel 8 exige acotar así el `mixed` de `get()`.
       Con un valor válido, `$id = (int) $valor['direccion']`: si la dirección existe
       (`Direccion::query()->whereKey($id)->exists()`), ese id; si ya no existe, llama a `olvidar` y devuelve null;
     - encargado → `AccesoInventario::direccionDeEncargado($usuario)`; la sesión se ignora, porque el encargado no
       elige;
     - cualquier otro → null;
   - el resultado se calcula **una vez por petición y por usuario**: se guarda en `request()->attributes`, bajo la
     clave `'direccion_de_trabajo:'.$usuario->getKey()`, guardando también el null con un centinela. Como siempre es
     la petición base, los `FormRequest` (`GuardarActivoRequest`, `AbrirAuditoriaRequest`, `RegistrarDetallesRequest`)
     leen el mismo valor guardado y no repiten la consulta;
   - `fijar` y `olvidar` invalidan ese caché: quitan de `request()->attributes` todas las claves que empiezan por
     `direccion_de_trabajo:` (`olvidar` no recibe el usuario, así que no puede armar una sola clave). Límite aceptado: ningún
     test ejercita `fijar`/`olvidar` y `de()` dentro de una MISMA petición; los tests 2, 8 y 15 cubren el cambio entre
     peticiones.
2. `Activo::scopeVisiblesEnTerrenoPara(Builder $q, User $usuario, ?int $direccionDeTrabajo): void`, con el docblock
   `/** @param Builder<$this> $q */`, igual que `scopeVisiblesPara` (`Activo.php:207`; sin él PHPStan nivel 8 con
   Larastan marca `missingType.generics`):
   - aplica `visiblesPara($usuario)`;
   - si `$direccionDeTrabajo` no es null, suma `where('direccion_id', $direccionDeTrabajo)`;
   - quien lo llama le pasa el valor ya resuelto con `DireccionDeTrabajo::de($usuario)`;
   - sin dirección elegida, la cuenta general queda **sin acotar, como hoy** (no se rompen las colas offline que ya
     están en los teléfonos; el asistente obliga a elegir en el paso 1).
3. `PUT /api/v1/direccion-de-trabajo` (`api.v1.direccion-de-trabajo.fijar`) y `DELETE` (`…olvidar`), dentro del
   grupo de `routes/api.php:113` (con su `mfa`, `sesion.acotada` y throttle), en `DireccionDeTrabajoController`.
   Las dos rutas llevan además `->middleware('throttle:api-inventario-escritura')`, como el resto de las escrituras
   (`routes/api.php:121` y `:125`; el limitador está en `:81-88`):
   - `ElegirDireccionDeTrabajoRequest`: `authorize()` = `veTodo`, evaluado ANTES de validar (mismo patrón que
     `AbrirAuditoriaRequest:33-40`); reglas: `direccion_id` requerido, entero y `exists:direcciones,id`;
   - `fijar` hace literalmente `$usuario = $request->user(); abort_unless($usuario instanceof User, 403);` y
     `DireccionDeTrabajo::fijar($request->session(), $usuario, $request->integer('direccion_id'))`
     (sesión de la petición inyectada, nunca el helper `session()`; `integer` convierte `"5"`) y responde `204`;
   - `ElegirDireccionDeTrabajoRequest::authorize()`, literal: `$u = $this->user(); return $u instanceof User && AccesoInventario::veTodo($u);`;
   - `olvidar` abre con `$usuario = $request->user(); abort_unless($usuario instanceof User && AccesoInventario::veTodo($usuario), 403);`, hace `DireccionDeTrabajo::olvidar`
     con `$request->session()` y responde `204`;
   - el encargado y las cuentas sin rol de inventario reciben 403 en los dos verbos;
   - cambiar de dirección = otro `PUT`. La dirección se olvida también al cerrar sesión (`routes/web.php:56-62`
     invalida la sesión).
4. Lecturas acotadas:
   - `ResuelveActivoVisible::activoVisibleOFallar` mantiene su firma y obtiene `DireccionDeTrabajo::de($usuario)`
     para llamar a `visiblesEnTerrenoPara`. Así
     quedan acotados `Verificar`, `Foto` y `Ocr` sin tocar sus controladores;
   - `BuscarActivoController` usa `visiblesEnTerrenoPara`;
   - `BootstrapController`: al inicio, `$d = DireccionDeTrabajo::de($usuario);` UNA sola vez, y ese `$d` se usa en el
     `indice` (`visiblesEnTerrenoPara($usuario, $d)`) y en el filtro de `recintos` (`where('direccion_id', $d)` cuando
     no es null); `direcciones` sigue trayendo TODAS
     para la cuenta general (el paso 1 necesita la lista para cambiar);
   - `InventarioController` usa `visiblesEnTerrenoPara` para resolver el activo. `destinos()` (`:78`) NO se filtra
     (ver «Traslados» en el Diagnóstico);
   - `ChecklistDeSalaController`: ojo, `$recinto` es el parámetro `string` de la ruta (`:27`) y el modelo cargado es
     `$modelo` (`:32`). Tras la línea 35, si `$d = DireccionDeTrabajo::de($usuario)` no es null y
     `$d !== (int) $modelo->direccion_id`, `abort(404)` (el mismo de `:34`).
5. Escrituras acotadas, sin oráculo:
   - **Alta, autorización:** `GuardarActivoRequest::authorize()` (`:29-32`) pasa a
     `$u = $this->user(); return $u instanceof User && (AccesoInventario::veTodo($u) || AccesoInventario::direccionDeEncargado($u) !== null);`
     (importando `App\Support\AccesoInventario` con `use`). Se evalúa antes de validar: las cuentas sin rol de
     inventario reciben el mismo 403 exista o no el recinto.
   - **Alta, regla:** `GuardarActivoRequest` (`app/Http/Requests/Api/V1/GuardarActivoRequest.php:50-91`). Al inicio de
     `rules()`: `$usuario = $this->user(); $d = $usuario instanceof User ? DireccionDeTrabajo::de($usuario) : null;`,
     importando `App\Models\User` y `App\Support\DireccionDeTrabajo` con `use`, como `AbrirAuditoriaRequest.php:7-8`
     (`$this->user()` puede ser null; PHPStan nivel 8 exige comprobarlo). La regla de `:67` queda
     `'recinto_id' => ['required', 'integer', $d === null ? Rule::exists('recintos', 'id') : Rule::exists('recintos', 'id')->where('direccion_id', $d)],`.
     Para el encargado eso convierte el 403 de hoy en el
     MISMO 422 que un recinto inexistente. `AltaDeActivoController` no se modifica.
   - **Abrir auditoría:** `AbrirAuditoriaRequest::reglaDelRecinto` usa `DireccionDeTrabajo::de` en vez de
     `direccionDeEncargado` (para el encargado es lo mismo; para la cuenta general suma lo elegido).
   - **Auditoría existente (`show`, `detalles`, `cerrar`):** el chequeo va dentro de
     `AuditoriaRecintoController::autorizar()` (`:141`) y en `RegistrarDetallesRequest::authorize()` (antes de
     validar). La dirección del recinto se obtiene con
     `Recinto::query()->whereKey($auditoria->recinto_id)->value('direccion_id')`, nada de relaciones perezosas
     (devuelve `mixed`: se convierte con `(int)`). Condición literal, con `$d = DireccionDeTrabajo::de($usuario)`:
     `$d !== null && $d !== (int) Recinto::query()->whereKey($auditoria->recinto_id)->value('direccion_id')`. Si se
     cumple, lanza `throw (new ModelNotFoundException)->setModel(AuditoriaRecinto::class, [$auditoria->getKey()])`.
     Ubicación: en `autorizar()`, después del chequeo de `Gate` actual (`AuditoriaRecintoController.php:145-149`); en
     `RegistrarDetallesRequest::authorize()`, después del `denies` de `:39-41` y solo cuando
     `$auditoria instanceof AuditoriaRecinto`.
   - **Verificar:** el activo se acota (404 si es de otra dirección, vía `ResuelveActivoVisible`). El DESTINO de un
     traslado NO se acota, ni para el encargado ni para la cuenta general: `VerificarActivoRequest` no se toca. Se
     conservan la solicitud de traslado entre direcciones del encargado y el traslado A→B del auditor
     (`tests/Feature/Inventario/Api/VerificacionDeActivoTest.php:30-54`), sin editar esos tests.
6. `BootstrapData` suma `public ?int $direccion_de_trabajo_id` como ÚLTIMO parámetro del constructor, y
   `BootstrapController` lo pasa por nombre como `direccion_de_trabajo_id: $d` (el mismo `$d` del punto 4; para el
   encargado `de()` ya devuelve `direccionDeEncargado`, así que no hay dos ramas que puedan divergir).
   `direccion_fija_id` sigue igual. Se regenera `resources/js/consola/types/generated.d.ts` con
   `npm run types:generate`.
7. `ContextoInventarioData` no cambia: en modo `ronda` `direccion` sigue en null (ver Diagnóstico).
8. Excepción única sobre tests existentes, en `tests/Feature/Inventario/Api/AltaDeActivosTest.php` (encargado A da
   de alta en el recinto B). Es intencional: cierra un oráculo que ya existía. Solo estas dos ediciones:
   - línea `:125`: `->assertForbidden();` pasa a `->assertUnprocessable()->assertJsonValidationErrors(['recinto_id']);`;
   - título de `:121`: `'encargado: alta en su dirección sí; en otra 403 sin crear ni consumir códigos'` pasa a
     `'encargado: alta en su dirección sí; en otra 422 sin crear ni consumir códigos'`.
   El resto del archivo no se toca.
9. Comentarios que quedan desactualizados (en archivos ya autorizados; actualizarlos es obligatorio, para que nombren
   `visiblesEnTerrenoPara` y `DireccionDeTrabajo`):
   - `GuardarActivoRequest.php:18-19` («Acá solo se valida la FORMA. La autorización por recinto va en el
     controlador»): ahora también autoriza por rol en `authorize()` y acota el recinto por `DireccionDeTrabajo`;
   - `AbrirAuditoriaRequest.php:64-65` («Sin dirección solo llega quien ve todo»): la dirección puede venir ahora de
     la sesión (`DireccionDeTrabajo::de`);
   - `BuscarActivoController.php:22-23` e `InventarioController.php:29-31`: describen `visiblesPara` como la
     consulta; pasan a nombrar `visiblesEnTerrenoPara` con `DireccionDeTrabajo::de`;
   - `BootstrapController.php:31-34` («Todo sale recortado por la MISMA regla que la policy y el scope»): ahora
     también se recorta por `DireccionDeTrabajo` (`visiblesEnTerrenoPara`);
   - `ChecklistDeSalaController.php:23-25`: a la lista de casos del 404 se suma «recinto fuera de la dirección de
     trabajo» (`DireccionDeTrabajo`);
   - `ResuelveActivoVisible.php:12-18` y `:21`: «no visible» incluye ahora «fuera de la dirección de trabajo»
     (`visiblesEnTerrenoPara`, `DireccionDeTrabajo`).

### Tests de aceptación
`tests/Feature/Inventario/Api/DireccionDeTrabajoTest.php`:
- Al inicio del archivo: `uses(Illuminate\Foundation\Testing\LazilyRefreshDatabase::class);`, como
  `BootstrapTest.php:14` (`tests/Pest.php:21-23` no lo aplica a todos). Sin él, cada `it` vuelve a montar el
  escenario sobre los datos del anterior y chocan los códigos fijos y los conteos.
- Perfil explícito en cada `it` (revisado contra `app/Policies/ActivoPolicy.php:15-30` y
  `AuditoriaRecintoPolicy.php:58-62`): `auditor_terreno` NO tiene `update` (`ActivoPolicy.php:69-72`), que exige
  el OCR (`OcrDeActivoController.php:46`). Por eso los `it` con OCR, alta o update usan `$e->perfil('admin')`
  (admin_inventario: `view`, `create`, `crearEn`, `update`, `verificar`, `trasladar` y abrir auditorías), y
  `$e->perfil('auditor')` va solo donde no se tocan.
- Escenario: `$this->e = Tests\Support\Inventario\EscenarioApiInventario::montar()` en `beforeEach` (direcciones
  `dirA` y `dirB`; recintos `recintoA1`, `recintoA2` y `recintoB`; activos `MUNG-900001` = `activoA` y
  `MUNG-900002` = `activoB`; perfiles `auditor`, `admin`, `encargadoA` y `usuario` vía `$e->perfil(...)`; segundo
  factor superado). Cada petición a `/api/v1` lleva `EscenarioApiInventario::cabeceras()` (trae `Idempotency-Key` y
  `Accept: application/json`; genera una `Idempotency-Key` nueva en cada llamada, `EscenarioApiInventario.php:100-103`).
  En el mismo `beforeEach`: `Storage::fake('activos')`, `Queue::fake()` y tres códigos libres para el alta (sin ellos
  `RegistrarAltaDeActivos` lanza `CorrelativoAgotado` → 503, `AltaDeActivoController.php:56-57`), igual que
  `AltaDeActivosTest.php:47-50`:
  `foreach (['MUNG-000046', 'MUNG-000055', 'MUNG-000420'] as $codigo) { App\Models\CodigoDisponible::factory()->create(['codigo' => $codigo, 'estado' => App\Enums\EstadoCodigo::Disponible]); }`.
- Cuerpo del alta (`GuardarActivoRequest.php:57-58` exige `categoria` y `tipo_equipo`), enviado con `postJson` a
  `/api/v1/activos`: `['categoria' => 'Computador', 'tipo_equipo' => 'Notebook', 'recinto_id' => <id>]`. Las
  comparaciones `recintoB` contra 999999 usan ese mismo cuerpo cambiando solo `recinto_id`.
- Cuerpo de verificar (`VerificarActivoRequest` valida antes de resolver el activo), enviado con `postJson`:
  `['estado' => 'Bueno']`, como `VerificacionDeActivoTest.php:20`. El mismo cuerpo contra B y contra el inexistente.
- «`activoB` no cambia» significa (los valores se guardan como escalares: `toBe` es `===` y un `Carbon` distinto en
  cada `fresh()` nunca sería idéntico):
  - antes: `$a = $e->activoB->fresh(); $previo = ['estado' => $a->getRawOriginal('estado'), 'recinto_id' => $a->recinto_id, 'updated_at' => $a->updated_at?->toDateTimeString()];`
    y `$movPrevios = App\Models\Movimiento::query()->where('activo_id', $e->activoB->id)->count();`;
  - después: se arma `$ahora` igual desde un nuevo `$e->activoB->fresh()`, y
    `expect($ahora)->toBe($previo)` y
    `expect(App\Models\Movimiento::query()->where('activo_id', $e->activoB->id)->count())->toBe($movPrevios)`.
- Auditoría de `recintoB` (la factory crea un recinto nuevo por defecto y no pone `user_id`,
  `AuditoriaRecintoFactory.php:22-29`):
  `$auditoriaB = App\Models\AuditoriaRecinto::factory()->create(['recinto_id' => $e->recintoB->id, 'user_id' => $e->perfil('auditor')->id])`.
- Foto: en el `beforeEach`, `Storage::disk('activos')->put('fotos/b.webp', RecorteDePrueba::webp())` y
  `$e->activoB->forceFill(['foto_path' => 'fotos/b.webp'])->save()`; lo mismo para A, con `fotos/a.webp` en
  `$e->activoA` (es el control positivo de la foto). El disco es `activos`, el mismo que usa
  `FotoDeActivoController.php:38`.
- Cuerpo OCR válido (el mismo de `tests/Feature/Inventario/Ocr/RegistrarOcrDeActivoTest.php:61-66`, que cumple
  `RegistrarOcrRequest::rules()` y `after()`): `campo` = `'serial_fabricante'`, `valor_wasm` = `'5cd1234xyz'`,
  `confianza_wasm` = `'0.91'`, `recorte` =
  `UploadedFile::fake()->createWithContent('recorte.webp', Tests\Support\Inventario\RecorteDePrueba::webp())`.
  Se define como closure, `$ocr = fn (): array => ['campo' => 'serial_fabricante', 'valor_wasm' => '5cd1234xyz', 'confianza_wasm' => '0.91', 'recorte' => UploadedFile::fake()->createWithContent('recorte.webp', RecorteDePrueba::webp())];`,
  y cada petición llama a `$ocr()` (nunca se reutiliza la misma instancia de `UploadedFile`: la segunda petición
  podría leer un temporal ya consumido). Enviado con `->post(...)` (multipart) y las cabeceras del escenario.
- «`direccion_de_trabajo_id` null» se comprueba SIEMPRE con `expect($r->json())->toHaveKey('direccion_de_trabajo_id')`
  además de `expect($r->json('direccion_de_trabajo_id'))->toBeNull()`: hoy el campo no existe y `json('…')` daría
  null, así que sin la primera aserción el test pasaría sin implementar (tests 10, 15, 16 y 17).
- «Igual que inexistente» para un activo significa: mismo status y `assertExactJson(['message' => 'No encontrado.'])`
  en las dos respuestas (la de B y la de un código inexistente con formato válido, p. ej. `MUNG-999999`).
- «Igual que inexistente» para una auditoría significa: mismo status (404) y mismo mensaje normalizando el id:
  `str_replace((string) $idB, 'ID', $mensajeB) === str_replace('999999', 'ID', $mensajeInexistente)`.
  `assertExactJson` directo no puede dar idéntico, porque el mensaje incluye el id.

Helpers HTTP del endpoint nuevo, en todos los tests: `$this->putJson('/api/v1/direccion-de-trabajo', ['direccion_id' => $id], EscenarioApiInventario::cabeceras())`
y `$this->deleteJson('/api/v1/direccion-de-trabajo', [], EscenarioApiInventario::cabeceras())`. Nunca `put()` ni
`delete()`: el 422 dependería de la cabecera `Accept` y el cuerpo iría como formulario. Todo `PUT` y `DELETE` de
dirección de trabajo, en cualquier test, afirma su status: `->assertNoContent()` cuando se espera éxito, y el
`assertForbidden()`/`assertUnprocessable()` que corresponda en los tests 1 y 2. Ninguno queda sin aserción (si el
`PUT` fallara en silencio, el rojo o el verde del resto del `it` tendría otra causa).

Variable del escenario: la primera línea de cada `it` es `$e = $this->e;`, como `ReglasDeLaApiTest.php:45`.

Regla de sesión para todos los `it`: la sesión de prueba persiste entre peticiones del mismo test, y de eso dependen
los tests (el `PUT` y las peticiones que siguen). Cuando un `it` cambia de usuario, llama a `$this->flushSession()`
antes del `actingAs` del usuario nuevo; nunca entre peticiones del mismo usuario (borraría la dirección elegida).
Así ningún usuario hereda la sesión de otro (`auth.session`, `sesion.acotada`). Única excepción: el test 17.

1. **Permisos del `PUT`:** el auditor hace `PUT` con A → 204. El auditor con id 999999 → 422. El encargado de A con
   B → **403**. El encargado de A con A → **403**. El usuario común → 403.
2. **`DELETE`:** el auditor hace `PUT` con A → 204; justo después,
   `expect(session()->get(DireccionDeTrabajo::CLAVE)['direccion'])->toBe($e->dirA->id)`,
   `expect(session()->get(DireccionDeTrabajo::CLAVE)['usuario'])->toBe($e->perfil('auditor')->getKey())` (el mismo
   objeto de perfil que hizo el `PUT`) y `lookup?q=MUNG-900002` → 404. Luego
   `DELETE` → 204, `expect(session()->has(DireccionDeTrabajo::CLAVE))->toBeFalse()` y `lookup?q=MUNG-900002` →
   `assertOk()` (vuelve el comportamiento de antes). El `DELETE` del encargado de A → 403; el del
   usuario común → 403.
3. **Encargado de A sobre B → como inexistente:**
   - `GET /api/v1/activos/lookup?q=MUNG-900002` → 404 igual que inexistente;
   - `GET /api/v1/activos/MUNG-900002/foto` → 404 con `assertExactJson(['message' => 'No encontrado.'])`;
   - `POST /api/v1/activos/MUNG-900002/verificar` → 404 igual que inexistente, y `activoB` no cambia en la base;
   - `POST /api/v1/activos/MUNG-900002/ocr` con el cuerpo OCR válido → `assertNotFound()` primero, y después el
     mismo JSON exacto que el mismo cuerpo contra `MUNG-999999`;
   - `POST /api/v1/activos` con `recinto_id` de `recintoB` → 422 con status y errores idénticos a los de
     `recinto_id` 999999, y `Activo::count()` no cambia;
   - `POST /api/v1/auditorias` con `recintoB` → la misma respuesta (status y cuerpo) que con un recinto inexistente;
   - `GET /terreno/auditorias/{$e->recintoB->id}` → 404, y `GET /terreno/auditorias/{$e->recintoA1->id}` →
     `assertOk()` con `assertInertia(fn ($p) => $p->component('Terreno/Inventario/Checklist'))` (el orden de los dos
     chequeos de `ChecklistDeSalaController` no cambia la respuesta del encargado).
4. **Control positivo del test 3, en el MISMO `it` y la misma sesión (encargado de A sobre A):** lookup de
   `MUNG-900001` → 200; `GET /api/v1/activos/MUNG-900001/foto` → 200; verificar `MUNG-900001` con
   `['estado' => 'Bueno']` → 200; `POST /api/v1/activos/MUNG-900001/ocr` con el cuerpo válido → 202; alta en
   `recintoA1` → 201; `POST /api/v1/auditorias` con `recintoA1` → `assertSuccessful()` (201 si la abre, 200 si ya había una en curso,
   `AuditoriaRecintoController.php:63-73`).
5. **Cuenta general sin elegir** (`it` propio, perfil `admin`, porque hay alta; sin ningún `PUT`): lookup y verificar
   responden 200 sobre `MUNG-900001` y `MUNG-900002` (comportamiento actual); `GET /api/v1/activos/MUNG-900002/foto` →
   **200** (control positivo de la foto); alta en `recintoB` → **201** y `POST /api/v1/auditorias` con `recintoB` →
   `assertSuccessful()` (201 o 200) (prueban la rama `$d === null` de `GuardarActivoRequest` y de `AbrirAuditoriaRequest`).
6. **Cuenta general tras `PUT` con A** (perfil `admin`: `$u = $e->perfil('admin')`, porque hay OCR y alta):
   - sobre A (controles positivos): lookup → 200, `GET /api/v1/activos/MUNG-900001/foto` → 200, verificar → 200,
     alta en `recintoA1` → 201 y abrir auditoría en `recintoA1` → `assertSuccessful()` (201 o 200); `POST /api/v1/activos/MUNG-900001/ocr` con el
     cuerpo válido → **202**;
   - auditoría existente de A: con la respuesta de abrir auditoría en `recintoA1`, `$idA = $r->json('id')`
     (`AuditoriaRecintoData::desde` expone `id`, `app/Data/Inventario/AuditoriaRecintoData.php:29` y `:77`):
     `GET /api/v1/auditorias/{$idA}` → 200; `POST /api/v1/auditorias/{$idA}/detalles` con cuerpo vacío → **422**
     (pasa la autorización y falla la validación: `detalles` es `required`, `RegistrarDetallesRequest.php:52`),
     distinto del 404 de `$idB`; y, como última petición sobre `$idA`, `POST /api/v1/auditorias/{$idA}/cerrar` →
     200 (`AuditoriaRecintoController.php:107-129`);
   - lookup de `MUNG-900002` → 404 igual que inexistente;
   - `GET /api/v1/activos/MUNG-900002/foto` → 404 con `assertExactJson(['message' => 'No encontrado.'])` (el mismo
     archivo que en el test 5 daba 200);
   - verificar `MUNG-900002` → 404 igual que inexistente, y `activoB` no cambia;
   - `POST /api/v1/activos/MUNG-900002/ocr` con el cuerpo válido → `assertNotFound()` primero, y después el mismo
     JSON exacto que contra `MUNG-999999`;
   - alta con `recinto_id` de `recintoB` → status y errores idénticos a los de 999999, `Activo::count()` no cambia;
   - abrir auditoría en `recintoB` → la misma respuesta que con un recinto inexistente;
   - con `$auditoriaB`: `GET /api/v1/auditorias/{idB}`, `POST /api/v1/auditorias/{idB}/detalles` con el cuerpo vacío y
     `POST /api/v1/auditorias/{idB}/cerrar` responden igual que inexistente (id 999999), con la normalización de id;
   - la auditoría de `recintoB` es `$auditoriaB`, creada antes del `PUT`.
   Este `it` NO hace ningún traslado (movería `activoA` a B y cambiaría las aserciones sobre A).
7. **El traslado no se acota** (`it` propio, perfil `auditor`, que tiene `trasladar`): el auditor hace `PUT` con A
   (`assertNoContent()`), comprueba que el acotamiento está activo (`lookup?q=MUNG-900002` → 404 igual que
   inexistente) y luego `POST /api/v1/activos/MUNG-900001/verificar` con `['recinto_id' => $e->recintoB->id]` → 200, igual que hoy
   (`VerificacionDeActivoTest.php:30-32`).
8. **Cuenta general (perfil `auditor`): `PUT` con A y luego `PUT` con B:** lookup de `MUNG-900002` → `assertOk()` y lookup de `MUNG-900001` →
   404 igual que inexistente.
9. **Bootstrap tras `PUT` con A** (cuenta general, perfil `auditor`), `GET /api/v1/bootstrap`:
   - `expect(collect($r->json('recintos'))->pluck('id')->sort()->values()->all())->toBe(collect([$e->recintoA1->id, $e->recintoA2->id])->sort()->values()->all())`;
   - `indice`: `toHaveKey(HuellaDeBusqueda::de('MUNG-900001'))`, `not->toHaveKey(HuellaDeBusqueda::de('MUNG-900002'))`,
     `not->toHaveKey(HuellaDeBusqueda::de('SN-SINT-B1'))` y `array_values($indice)` no contiene `MUNG-900002`
     (mismas aserciones que `BootstrapTest.php:67-72`);
   - `expect(collect($r->json('direcciones'))->pluck('id')->sort()->values()->all())->toBe(collect([$e->dirA->id, $e->dirB->id])->sort()->values()->all())`;
   - `expect($r->json('direccion_de_trabajo_id'))->toBe($e->dirA->id)`.
   En un `it` aparte (sin mezclar usuarios en la misma sesión): el bootstrap del encargado de A trae
   `direccion_de_trabajo_id` = `$e->dirA->id` (su dirección fija).
10. **Bootstrap sin elegir** (`it` propio, cuenta general, perfil `auditor`), con la misma forma que
    `BootstrapTest.php:36`: `expect(collect($r->json('recintos'))->pluck('id')->sort()->values()->all())->toBe(collect([$e->recintoA1->id, $e->recintoA2->id, $e->recintoB->id])->sort()->values()->all())`,
    `expect(collect($r->json('direcciones'))->pluck('id')->sort()->values()->all())->toBe(collect([$e->dirA->id, $e->dirB->id])->sort()->values()->all())` y
    `expect($r->json('direccion_de_trabajo_id'))->toBeNull()`.
11. **La elección no rellena el contexto de la app de calle (opción B):** tras `PUT` con A, la cuenta general (perfil `auditor`) hace
    `GET /terreno/activos/MUNG-900001` y la prop compartida Inertia `inventario` tiene `modo` = `'ronda'` y
    `direccion` = null (`assertInertia(fn ($p) => $p->where('inventario.modo', 'ronda')->where('inventario.direccion', null))`);
    y `GET /api/v1/bootstrap` en la misma sesión trae `direccion_de_trabajo_id` = id de A.
12. **Terreno (Inertia), cuenta general (perfil `auditor`) tras `PUT` con A:**
    - `GET /terreno/activos/MUNG-900002` → 404; control positivo en la misma sesión: `GET /terreno/activos/MUNG-900001`
      → `assertOk()` y `assertInertia(fn ($p) => $p->component('Terreno/Inventario/Activo'))`
      (`InventarioController.php:64`);
    - `GET /terreno/auditorias/{id de recintoB}` → 404; control positivo en la misma sesión:
      `GET /terreno/auditorias/{$e->recintoA1->id}` → `assertOk()` y
      `assertInertia(fn ($p) => $p->component('Terreno/Inventario/Checklist'))` (`ChecklistDeSalaController.php:40`).
13. **Usuario con los dos roles** (`veTodo` y encargado de A):
    `$u = $e->usuario(App\Support\Roles::AUDITOR_TERRENO, $e->dirA->id); $u->assignRole(App\Support\Roles::ENCARGADO_DIRECCION); app(Spatie\Permission\PermissionRegistrar::class)->forgetCachedPermissions(); $u->refresh();`.
    **Antes del `PUT`** (comportamiento sin elegir; cambio aceptado, ver Diagnóstico: hoy
    `AbrirAuditoriaRequest::reglaDelRecinto` la acota a su dirección de encargado y daría 422):
    `POST /api/v1/auditorias` con `recintoB` → `assertSuccessful()`; `lookup?q=MUNG-900002` → `assertOk()`;
    `GET /api/v1/bootstrap` → `toHaveKey('direccion_de_trabajo_id')` y `direccion_de_trabajo_id` null.
    Después hace `PUT` con B (`assertNoContent()`): queda acotado a B, no a su dirección fija (lookup de `MUNG-900002` → `assertOk()`; lookup de
    `MUNG-900001` → 404 igual que inexistente).
14. **Alta de una cuenta sin rol de inventario, sin oráculo** (`it` propio): `$e->perfil('usuario')` hace el alta
    con `recinto_id` de `recintoB` y con 999999: las dos → `assertForbidden()`, y
    `expect($rB->json('message'))->toBe($r999->json('message'))` con `assertJsonPath('message', 'This action is unauthorized.')`
    en las dos (`GuardarActivoRequest` no sobrescribe `failedAuthorization()`: es la `AuthorizationException` por
    defecto; se compara solo `message` porque con `APP_DEBUG` el cuerpo suma `exception`, `file`, `line` y `trace`); `Activo::count()` no cambia. Tras `$this->flushSession()`, el encargado
    de A da de alta en `recintoA1` → 201 (control positivo). Además, `usuario` con un cuerpo inválido
    (`['recinto_id' => 999999]`, sin `categoria` ni `tipo_equipo`) → `assertForbidden()` (hoy daría 422: el 403 de
    `authorize()` va antes de validar).
15. **Dirección elegida que deja de existir:** se crea `$c = Direccion::factory()->create()` sin recintos, sin
    activos, sin movimientos y sin usuarios que la referencien (las FK `restrictOnDelete` lo exigen). La cuenta
    general (perfil `auditor`) hace `PUT` con C → 204 y
    `expect(session()->get(DireccionDeTrabajo::CLAVE)['direccion'])->toBe($c->id)`. Luego `$c->delete()` (no hay `SoftDeletes`: es borrado real, y
    `Direccion::whereKey()->exists()` ya no la encuentra). `GET /api/v1/bootstrap` → `direccion_de_trabajo_id`
    null, y `expect(session()->has(DireccionDeTrabajo::CLAVE))->toBeFalse()`.
16. **Valor con otra forma en la sesión** (`it` propio, perfil `auditor`): `$this->withSession([DireccionDeTrabajo::CLAVE => 'abc'])`
    (un string, no `array{usuario, direccion}`)
    y luego `lookup?q=MUNG-900002` → `assertOk()` y `lookup?q=MUNG-900001` → `assertOk()` (sin acotar);
    `GET /api/v1/bootstrap` → `expect($r->json('direccion_de_trabajo_id'))->toBeNull()`; y
    `expect(session()->has(DireccionDeTrabajo::CLAVE))->toBeFalse()` (la clave se olvidó).
17. **La elección no pasa de una cuenta a otra** (`it` propio). **Excepción escrita a la regla de sesión:** este
    `it` NO llama a `$this->flushSession()` al cambiar de usuario, porque simula justamente una sesión que no se
    invalidó. Se crean dos auditores, `$a1 = $e->usuario(Roles::AUDITOR_TERRENO)` y
    `$a2 = $e->usuario(Roles::AUDITOR_TERRENO)`. `$a1` hace `PUT` con A → 204 y `lookup?q=MUNG-900002` → 404
    (control: la elección sí aplica a `$a1`). Luego, sin `flushSession()`, `actingAs($a2)`:
    `lookup?q=MUNG-900002` → `assertOk()` y `GET /api/v1/bootstrap` →
    `expect($r->json('direccion_de_trabajo_id'))->toBeNull()`. Si `de()` no comparara el `usuario` guardado, `$a2`
    heredaría A y el lookup daría 404: el test falla.

`tests/Unit/DireccionDeTrabajoEstructuraTest.php` (sin base de datos; `tests/Unit` no hereda `TestCase`,
`tests/Pest.php:21-23`). Resuelve las rutas con `dirname(__DIR__, 2).'/app/...'`, sin helpers de Laravel, y FALLA si
falta un archivo esperado (`expect(file_exists(...))->toBeTrue()`):
- (a) ningún archivo de `app/Http/Controllers/Api/V1/` ni `app/Http/Controllers/Terreno/{InventarioController,ChecklistDeSalaController}.php`
  contiene `->visiblesPara(` (todos usan `visiblesEnTerrenoPara`), y ninguno calza
  `/visiblesEnTerrenoPara\([^,]+,\s*null/`;
- (b) cada archivo de esos directorios que contiene `visiblesEnTerrenoPara(` contiene también, en el mismo archivo,
  `DireccionDeTrabajo::de(`. Límite aceptado: la regex no prueba el flujo de datos; eso lo cubren los tests de
  comportamiento 6 y 8;
- (c) contienen `DireccionDeTrabajo::de(`: `GuardarActivoRequest`, `AuditoriaRecintoController`,
  `RegistrarDetallesRequest`, `ChecklistDeSalaController`, `InventarioController`, `AbrirAuditoriaRequest`,
  `BootstrapController`, `BuscarActivoController` y `ResuelveActivoVisible`;
- (d) `app/Jobs`, `app/Services` y `app/Filament` no contienen `visiblesEnTerrenoPara` ni `DireccionDeTrabajo`;
- (e) candado de que `scopeVisiblesPara` no cambia (el panel depende de él, `ActivoResource.php:79-84`):
  `app/Models/Activo.php` contiene literal `public function scopeVisiblesPara(Builder $q, User $usuario): void`
  (`:209`), y el cuerpo del método (desde esa firma hasta la siguiente línea `    }` con cuatro espacios, extraído
  con `preg_match('/public function scopeVisiblesPara\(.*?\n    \}/s', ...)`) no contiene `DireccionDeTrabajo`,
  `direccion_de_trabajo` ni `session`.

### Verificación de la Tarea 1
Antes de todo: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` (ahí está `verificar.sh`; no está en el
PATH). Todos los registros van con `bash "$S/verificar.sh" …`.

Orden obligatorio:
1. **Rojo de comportamiento, antes de implementar.** El constructor escribe `tests/Feature/Inventario/Api/DireccionDeTrabajoTest.php`
   y `tests/Unit/DireccionDeTrabajoEstructuraTest.php`, hace un commit que contiene SOLO esos dos archivos, y corre:
   - `bash "$S/verificar.sh" terreno-direccion-trabajo 1 --rojo 'tools/dev/test-aislado.sh dir_trabajo tests/Feature/Inventario/Api/DireccionDeTrabajoTest.php'`
   - `bash "$S/verificar.sh" terreno-direccion-trabajo 1 --rojo './vendor/bin/pest tests/Unit/DireccionDeTrabajoEstructuraTest.php --fail-on-skipped --fail-on-incomplete'`
   Criterio del rojo:
   - tienen que fallar POR LA LÓGICA (salida con `Failed asserting…` o un status distinto del esperado), nunca por
     `ParseError`, clase o función inexistente en el propio test, ni por conexión a la base o al contenedor;
   - lista exacta de `it` que deben fallar hoy, y por qué:
     - 1: el `PUT` no existe (404/405 ≠ 204);
     - 2: el `PUT` previo falla su `assertNoContent()`;
     - 3+4 (un solo `it`): solo por el alta del encargado con `recintoB` (hoy 403 por `crearEn`, se espera 422); el
       resto de sus aserciones ya pasa hoy;
     - 6, 7, 8, 9 (auditor), 11, 12, 15 y 17: el `PUT` falla su `assertNoContent()`;
     - 9 (`it` del encargado) y 10: `toHaveKey('direccion_de_trabajo_id')` (hoy el campo no existe);
     - 13: antes del `PUT`, abrir auditoría con `recintoB` da 422 (hoy acotada a su dirección de encargado);
     - 14: hoy `recintoB` da 403 y 999999 da 422 (los status difieren), y el cuerpo inválido da 422;
     - 16: `toHaveKey('direccion_de_trabajo_id')` y la clave corrupta sigue en la sesión;
   - **regresión, ya verde** (no cuenta para el rojo; se documenta así en el reporte): el `it` del test 5;
   - estructura (`DireccionDeTrabajoEstructuraTest`): (a), (b) si aplica (hoy ningún archivo contiene
     `visiblesEnTerrenoPara(`, así que puede pasar vacía) y (c) fallan hoy; (d) y (e) quedan verdes hoy
     (**regresión, ya verde**) y se documentan así;
   - una salida 2, un mensaje de uso de `test-aislado.sh` o una salida sin el resumen `Tests:` de Pest NO cuentan como
     rojo (ver «Docker permitido»): es un fallo de entorno y el constructor se detiene;
   - si alguno de los `it` de los tests 1, 2, 3+4 o 6 sale verde, o un rojo es de sintaxis o de entorno, el constructor corrige el
     TEST (es suyo y aún no hay implementación) y repite; si no puede, `bloqueo.md`.
2. Implementación.
3. Formato: `vendor/bin/pint --dirty --format agent` (formatea), y recién después la comprobación del paso 4.
4. **Verde:**
   - `bash "$S/verificar.sh" terreno-direccion-trabajo 1 'set -e; ./vendor/bin/pest tests/Unit/DireccionDeTrabajoEstructuraTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test app/Support/DireccionDeTrabajo.php app/Models/Activo.php app/Http/Controllers/Api/V1/BootstrapController.php app/Http/Controllers/Api/V1/BuscarActivoController.php app/Http/Controllers/Api/V1/ResuelveActivoVisible.php app/Http/Controllers/Api/V1/AuditoriaRecintoController.php app/Http/Controllers/Api/V1/DireccionDeTrabajoController.php app/Http/Requests/Inventario/AbrirAuditoriaRequest.php app/Http/Requests/Inventario/RegistrarDetallesRequest.php app/Http/Requests/Inventario/ElegirDireccionDeTrabajoRequest.php app/Http/Requests/Api/V1/GuardarActivoRequest.php app/Http/Controllers/Terreno/InventarioController.php app/Http/Controllers/Terreno/ChecklistDeSalaController.php app/Data/Inventario/BootstrapData.php routes/api.php tests/Feature/Inventario/Api/DireccionDeTrabajoTest.php tests/Feature/Inventario/Api/AltaDeActivosTest.php tests/Unit/DireccionDeTrabajoEstructuraTest.php; ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support app/Http/Controllers/Api/V1 app/Http/Controllers/Terreno app/Http/Requests/Inventario app/Http/Requests/Api/V1 app/Data/Inventario app/Models/Activo.php; npm run types:check'`
     (estructura + `pint --test` + PHPStan + `types:check`, con `set -e`);
   - `bash "$S/verificar.sh" terreno-direccion-trabajo 1 'tools/dev/test-aislado.sh dir_trabajo tests/Feature/Inventario/Api/DireccionDeTrabajoTest.php tests/Feature/Inventario/Api/AltaDeActivosTest.php tests/Feature/Inventario/Api/BootstrapTest.php tests/Feature/Terreno/Inventario/ChecklistDeSalaTest.php'`.

La Tarea 1 NO se aprueba sin `DireccionDeTrabajoTest` en verde en GitHub, visible en el log.

## Verificación final
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- `bash "$S/verificar.sh" terreno-direccion-trabajo final 'red-team-fuzzer .'`
- `bash "$S/verificar.sh" terreno-direccion-trabajo final 'universal-pattern-detector --with-semgrep .'`
- Tests de base de datos, en local, los corre el ARQUITECTO (no el constructor) después de la construcción, con el
  stack local arriba, registrados con `verificar.sh`:
  `bash "$S/verificar.sh" terreno-direccion-trabajo final 'tools/dev/test-aislado.sh dir_trabajo tests/Feature/Inventario/Api tests/Feature/Terreno/Inventario/ChecklistDeSalaTest.php tests/Feature/Inventario/Panel'`.
  (Solo directorios, sin repetir archivos: `DireccionDeTrabajoTest.php` y `BootstrapTest.php` están dentro de
  `tests/Feature/Inventario/Api`; su resultado se lee en el log.) Misma regla de fallo de entorno que en
  «Docker permitido». El constructor no corre esta verificación.
- Después, el arquitecto empuja y corre `ci-github.sh`. Los tests de base de datos de este plan se dan por verdes
  solo con la suite de GitHub en verde y `DireccionDeTrabajoTest` visible en el log del job (`gh run view --log | grep`).
- Si un test existente queda rojo (en local o en GitHub; en especial `tests/Feature/Inventario/Api/*`,
  `tests/Feature/Terreno/Inventario/ChecklistDeSalaTest.php` y `tests/Feature/Inventario/Panel/*`), se hace un
  replan; el constructor no lo edita.

## Fuera de alcance
- La interfaz de los asistentes: va en el plan `terreno-asistentes`, que consume `PUT /api/v1/direccion-de-trabajo`
  y `direccion_de_trabajo_id`.
- Las policies y el panel Filament.
- Elegir dirección para el encargado: no elige.
- `resources/js/terreno/hooks/useInventarioLocal.ts`: no se toca (opción B, ver Diagnóstico).
- **Nota sobre la cola offline (riesgo conocido, no resuelto en este plan):** una escritura encolada para otra
  dirección recibe un 4xx al sincronizar y **se pierde**: `verificar`, `ocr`, `detalles` y `cerrar` reciben 404, y
  el alta (`POST /api/v1/activos`) y abrir auditoría (`POST /api/v1/auditorias`) reciben 422.
  Motivo: `resources/js/terreno/hooks/useColaInventario.ts:101` clasifica todo 4xx como rechazo, `:316` hace
  `quitarMutacion` (la borra de IndexedDB) y `rechazadas` es un `useState` (`:169`) que vive solo en memoria. Por eso
  el plan hermano `terreno-asistentes` tiene como PRECONDICIÓN bloquear en la UI el cambio de dirección (`PUT`)
  mientras la cola tenga mutaciones pendientes. El servidor no puede comprobarlo.
- **Segunda precondición para `terreno-asistentes` (resincronización):** la elección vive solo en la sesión y se
  pierde al cerrar sesión (`routes/web.php:56-62`), cuando la sesión vence por inactividad, al entrar otra cuenta
  (test 17) o si el `PUT` falla sin conexión; la ronda del teléfono (`useInventarioLocal().fijarRonda`, IndexedDB)
  sobrevive a todo eso. Entonces el teléfono mostraría «dirección A» con el servidor sin acotar
  (`direccion_de_trabajo_id` null). Precondición: al recibir `/api/v1/bootstrap`, si hay ronda local y
  `direccion_de_trabajo_id` es distinto de la dirección de esa ronda, el cliente reenvía
  `PUT /api/v1/direccion-de-trabajo` con esa dirección (o vuelve al paso 1) antes de habilitar escrituras; mientras
  no lo logre, no las habilita.

## Crítica
Con `ARQ_CRITICOS=copilot,deepseek,opus` y `ARQ_DEEPSEEK_MUNI=1`.

PLAN_LISTO
