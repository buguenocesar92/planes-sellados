# terreno-direccion-trabajo: la cuenta general trabaja acotada a la dirección que eligió

## Diagnóstico
Regla de César del 6-dic, aprobada vía CEREBRO:
- La cuenta de un departamento (encargado de dirección) solo trabaja con los activos de SU dirección. Eso **ya se
  cumple** en el servidor:
  - `AccesoInventario::direccionDeEncargado` (`app/Support/AccesoInventario.php`) y el scope
    `Activo::scopeVisiblesPara` (`app/Models/Activo.php:209-224`);
  - `ResuelveActivoVisible::activoVisibleOFallar` responde 404 «No encontrado.», igual para «no existe» que para
    «no visible»;
  - `AbrirAuditoriaRequest::reglaDelRecinto` (`:56-72`);
  - `AltaDeActivoController:38-39` (`crearEn`).
- La cuenta GENERAL (`AccesoInventario::veTodo`: super_admin, admin_inventario y auditor_terreno) **elige la
  dirección en el primer paso del asistente**, y desde ahí todo queda acotado a esa dirección. Hoy la elección vive
  solo en el cliente (`useInventarioLocal().fijarRonda`, en IndexedDB) y el servidor no la conoce: con una dirección
  elegida, la API sigue devolviendo y aceptando activos de cualquier dirección.
- César aceptó que para la cuenta general esto es acotamiento de interfaz y de errores, no un límite de seguridad:
  la cuenta tiene permiso sobre todo y puede cambiar de dirección cuando quiera. Aun así el servidor tiene que
  aplicarlo, para que lo de otra dirección se vea igual que algo inexistente, sin oráculo.

**Lo que este plan NO toca:** el panel Filament (`ActivoResource`, widgets, actas), las policies y el padrón. La
elección se guarda en la sesión web, que el panel comparte; por eso el acotamiento va en un scope NUEVO, usado solo
por terreno y por la API `/api/v1`. `scopeVisiblesPara` no cambia.

## Datos de cliente: no
No hay datos nuevos de personas. En la sesión se guarda un id entero de dirección.

## Patrones de diseño (Refactoring Guru)
**No**: son una clave de sesión, un scope y un endpoint. No hay estructura que modelar.

## Docker permitido
No.

## Reglas del constructor
- Rutas permitidas:
  - `app/Support/AccesoInventario.php` y `app/Support/DireccionDeTrabajo.php` (nuevo);
  - `app/Models/Activo.php`, solo el scope nuevo;
  - `app/Http/Controllers/Api/V1/{BootstrapController,BuscarActivoController,ResuelveActivoVisible,AltaDeActivoController,AuditoriaRecintoController}.php`;
  - `app/Http/Controllers/Api/V1/DireccionDeTrabajoController.php` (nuevo);
  - `app/Http/Requests/Inventario/{AbrirAuditoriaRequest,ElegirDireccionDeTrabajoRequest}.php`, el segundo nuevo;
  - `app/Http/Controllers/Terreno/{InventarioController,ChecklistDeSalaController}.php`;
  - `app/Data/Terreno/Inventario/ContextoInventarioData.php` y el `BootstrapData` que usa `BootstrapController`;
  - `routes/api.php`;
  - `resources/js/terreno/types/generated.d.ts`, **solo** regenerado con `npm run types:generate`;
  - `tests/Feature/Inventario/Api/DireccionDeTrabajoTest.php` (nuevo) y `tests/Unit/DireccionDeTrabajoEstructuraTest.php`
    (nuevo).
- No se edita ningún test existente. Todos siguen verdes.
- Zona sensible (autorización): la revisa Opus.
- Prohibido: Docker, carga-segura, `CARGA_MAX*`, `composer install/update`, `npm ci/install`, la suite completa,
  Playwright, push y `claude-arquitecto.sh`. No editar `verificacion.txt` ni el plan. No leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, con hooks y sin
  atribución a una IA. Un hook que bloquea va a `bloqueo.md` y se para ahí.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: la dirección de trabajo en la sesión, el scope y el endpoint
- `App\Support\DireccionDeTrabajo` (`final`, métodos estáticos que reciben `User` y `Illuminate\Contracts\Session\Session`):
  - `const string CLAVE = 'inventario.direccion_de_trabajo'`;
  - `fijar(Session, int $direccionId): void` y `olvidar(Session): void`;
  - `de(User, ?Session): ?int`:
    - encargado → `AccesoInventario::direccionDeEncargado($usuario)`; la sesión se ignora, porque el encargado no
      elige;
    - `veTodo` → el entero de la sesión si existe **y** la dirección sigue existiendo (`Direccion::whereKey()->exists()`);
      si no, null;
    - cualquier otro → null.
- `Activo::scopeVisiblesEnTerrenoPara(Builder $q, User $usuario, ?Session $sesion)`:
  - aplica `visiblesPara($usuario)`;
  - si `DireccionDeTrabajo::de($usuario, $sesion)` no es null, suma `where('direccion_id', …)`;
  - sin dirección elegida, la cuenta general queda **sin acotar, como hoy**. Así no se rompen las colas offline que
    ya están en los teléfonos. El asistente obliga a elegir en el paso 1.
- `PUT /api/v1/direccion-de-trabajo` (`api.v1.direccion-de-trabajo.fijar`) y `DELETE` (`…olvidar`), dentro del grupo
  ya autenticado de `routes/api.php:113` (con su `mfa`, `sesion.acotada` y throttle):
  - `ElegirDireccionDeTrabajoRequest`:
    - `authorize()` = `veTodo`, evaluado ANTES de validar (mismo patrón que `AbrirAuditoriaRequest:33-40`);
    - reglas: `direccion_id` requerido, entero y `exists:direcciones,id`;
  - el controlador hace `fijar` y responde `204`; `DELETE` hace `olvidar` y responde `204`;
  - el encargado y las cuentas sin rol de inventario reciben 403 en los dos verbos;
  - cambiar de dirección = otro `PUT`. La dirección se olvida también al cerrar sesión, porque la sesión se
    invalida.
- `ContextoInventarioData::para`: en modo `ronda`, `direccion` = la dirección de trabajo de la sesión, si hay (id y
  nombre). Si no hay, null, como hoy. Para eso la firma pasa a `para(User, ?Session = null)`, y quien la llama
  (`TerrenoInertiaRequests`, en su closure `inventario`) le pasa `$request->session()`. **Excepción a las rutas
  permitidas:** se permite editar `app/Http/Middleware/TerrenoInertiaRequests.php` solo para pasar la sesión en esa
  llamada.

Tests (`tests/Feature/Inventario/Api/DireccionDeTrabajoTest.php`, con el arranque de
`VerificacionDeActivoTest.php`: dos direcciones A y B, cada una con un recinto y un activo; segundo factor
superado):
1. El auditor (`veTodo`) hace `PUT` con A: 204. El auditor hace `PUT` con un id inexistente: 422. El encargado de A
   hace `PUT` con B: **403**. El encargado de A hace `PUT` con A: **403**. Un usuario común: 403.
2. `DELETE` del auditor: 204, y después la sesión ya no tiene la clave.
3. **Encargado de A, lectura y escritura sobre B → como inexistente:**
   - `GET /api/v1/activos/lookup?q=<código de B>` da 404 o una lista vacía, con el MISMO cuerpo y status que un
     código inexistente (comparar las dos respuestas);
   - `GET /api/v1/activos/<código B>/foto` → 404;
   - `POST /api/v1/activos/<código B>/verificar` → 404, igual que un código inexistente, y el activo de B no cambia
     en la base;
   - `POST /api/v1/activos` con `recinto_id` de B → 403 o 422, sin crear nada;
   - `POST /api/v1/auditorias` con el recinto de B → la misma respuesta que con un recinto inexistente.
4. **Encargado de A sobre A:** lookup, verificar y el alta en el recinto de A funcionan (2xx). Es el control
   positivo.
5. **Cuenta general sin elegir:** lookup y verificar funcionan sobre A y sobre B (comportamiento actual).
6. **Cuenta general tras elegir A:**
   - sobre A, lookup, verificar, alta y auditoría responden 2xx;
   - sobre B, lookup y foto dan 404 o vacío y verificar da 404, con el mismo cuerpo que un inexistente;
   - el alta en el recinto de B → 403 o 422, sin crear nada;
   - abrir una auditoría en el recinto de B → la misma respuesta que con un recinto inexistente;
   - `GET /api/v1/auditorias/{id}` de una auditoría de B → 404.
7. **Cuenta general tras elegir A y luego `PUT` con B:** ahora B responde 2xx y A, 404.
8. **Bootstrap de la cuenta general tras elegir A:**
   - `recintos` solo de A;
   - `indice` sin códigos de B;
   - `direcciones` sigue trayendo TODAS, porque el paso 1 necesita la lista para cambiar;
   - el campo nuevo `direccion_de_trabajo_id` vale el id de A.
   Sin elegir: todas, y `direccion_de_trabajo_id` null.
9. **Terreno (Inertia), cuenta general tras elegir A:**
   - `GET /terreno/activos/<código B>` → 404;
   - `GET /terreno/auditorias/<recinto B>` → 404;
   - la prop compartida `inventario.direccion` = `{id: A, nombre: …}`.
10. **El panel no cambia:** el admin de inventario elige A en la API y luego `GET /admin/activos` (o la ruta del
    resource) sigue listando el activo de B. Usar el patrón de los tests de `tests/Feature/Inventario/Panel`.

`tests/Unit/DireccionDeTrabajoEstructuraTest.php` (sin base de datos):
- ningún archivo de `app/Http/Controllers/Api/V1/` ni `app/Http/Controllers/Terreno/{InventarioController,ChecklistDeSalaController}.php`
  contiene `->visiblesPara(` (todos usan `visiblesEnTerrenoPara`);
- `app/Filament` no contiene `visiblesEnTerrenoPara` ni `DireccionDeTrabajo`.

Cambios que hacen pasar los tests:
- `ResuelveActivoVisible`, `BuscarActivoController`, `BootstrapController` (el `indice`, y `recintos` filtrados por
  la dirección de trabajo), `InventarioController` y `ChecklistDeSalaController` pasan a `visiblesEnTerrenoPara($usuario,
  $request->session())`, o al equivalente para recintos: `where('direccion_id', DireccionDeTrabajo::de(...))` cuando
  no es null.
- `AltaDeActivoController`: después de `crearEn`, si `DireccionDeTrabajo::de` no es null y difiere de
  `$recinto->direccion_id`, la respuesta es la misma que un recinto no permitido hoy.
- `AbrirAuditoriaRequest::reglaDelRecinto`: usar `DireccionDeTrabajo::de` en vez de `direccionDeEncargado`.
  Para el encargado es lo mismo; para la cuenta general suma lo elegido.
- `AuditoriaRecintoController::show|detalles|cerrar`: si hay dirección de trabajo y la auditoría es de un recinto
  de otra dirección, responder 404 con el cuerpo de `ResuelveActivoVisible::NO_ENCONTRADO`, antes de la policy.
- `BootstrapData` suma `direccion_de_trabajo_id: ?int`, y se regenera `generated.d.ts`.

Verificación de la Tarea 1 (primero `--rojo`, después verde):
`bash -c 'set -e; ./vendor/bin/pest tests/Unit/DireccionDeTrabajoEstructuraTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test app tests/Feature/Inventario/Api/DireccionDeTrabajoTest.php tests/Unit/DireccionDeTrabajoEstructuraTest.php; ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support app/Http/Controllers/Api/V1 app/Http/Controllers/Terreno app/Http/Requests/Inventario app/Data/Terreno app/Data/Inventario app/Http/Requests/Api/V1 app/Models/Activo.php app/Http/Middleware/TerrenoInertiaRequests.php; npm run types:check'`

Los tests de base de datos (`DireccionDeTrabajoTest`, `tests/Feature/Inventario/Api/*`, `tests/Feature/Terreno/*`)
corren en GitHub; en local no hay base. Si `pest` local de esos archivos falla solo por conexión a la base, no se
cuenta como rojo ni verde: se anota en el reporte. **No** levantar ninguna base.

## Correcciones r1 (crítica de Opus; MANDAN sobre el texto anterior)
1. Tipos: el archivo generado es `resources/js/consola/types/generated.d.ts`, y solo se toca regenerándolo con
   `npm run types:generate`. Reemplaza la ruta `resources/js/terreno/types/generated.d.ts`.
2. Firma única: `DireccionDeTrabajo::de(User $usuario, Illuminate\Http\Request $peticion): ?int`.
   - La calcula **una vez por petición**: la guarda en `$peticion->attributes`, clave `direccion_de_trabajo`,
     guardando también el null con un centinela. Así no repite la consulta `Direccion::whereKey()->exists()`. Nada
     de estado estático (Octane).
   - El scope pasa a `scopeVisiblesEnTerrenoPara(Builder $q, User $usuario, ?int $direccionDeTrabajo)`: quien lo
     llama le pasa el valor ya resuelto.
   - `ResuelveActivoVisible::activoVisibleOFallar` mantiene su firma y usa `request()` (con Octane es el de cada
     petición) para obtener `DireccionDeTrabajo::de($usuario, request())`. `Verificar`, `Foto` y `Ocr` no se tocan.
   - Tests 3 y 6: agregar `POST /api/v1/activos/<código B>/ocr` → 404, con el mismo JSON exacto que un código
     inexistente.
3. Auditorías, sin oráculo:
   - el chequeo de la dirección va dentro de `AuditoriaRecintoController::autorizar()`;
   - si hay dirección de trabajo y la auditoría es de un recinto de otra dirección, lanza
     `throw (new ModelNotFoundException)->setModel(AuditoriaRecinto::class, [$auditoria->getKey()])`;
   - test: `GET /api/v1/auditorias/{id de B}` da el mismo status y el mismo JSON exacto que `/api/v1/auditorias/999999`.
4. Se suma a las rutas permitidas `app/Http/Requests/Inventario/RegistrarDetallesRequest.php`:
   - su `authorize()` aplica el mismo chequeo y lanza la misma `ModelNotFoundException` antes de validar;
   - tests: `POST /api/v1/auditorias/{id B}/detalles` con el cuerpo vacío responde idéntico a `…/999999/detalles`;
     lo mismo para `POST …/cerrar`.
5. Alta, sin oráculo:
   - se suma a las rutas permitidas `app/Http/Requests/Inventario/GuardarActivoRequest.php`;
   - su regla de `recinto_id` pasa a `Rule::exists('recintos','id')->where('direccion_id', $d)` cuando
     `DireccionDeTrabajo::de` no es null. Para el encargado, eso convierte el 403 de hoy en el MISMO 422 que un
     recinto inexistente (se cierra el oráculo que ya había);
   - tests: `POST /api/v1/activos` con el `recinto_id` de B responde con status y errores idénticos a los de
     `recinto_id` 999999, y `Activo::count()` no cambia. Vale para el encargado de A y para la cuenta general tras
     elegir A;
   - si un test existente de `AltaDeActivosTest` exige el 403 para el encargado con un recinto ajeno, **no** se
     edita: el constructor se detiene, lo anota en `bloqueo.md` y el arquitecto decide.
6. `InventarioController::destinos()` filtra los recintos por `DireccionDeTrabajo::de($usuario, $request)` cuando no
   es null. Test: con A elegida, la prop de recintos de `GET /terreno/activos/nuevo` no trae el recinto de B.
7. `ChecklistDeSalaController`: después de resolver el recinto, si `DireccionDeTrabajo::de(...)` no es null y difiere
   de `$recinto->direccion_id`, responde el MISMO `abort(404)` de sus líneas 33-34.
8. Test de estructura, endurecido:
   - (a) ningún archivo de los directorios nombrados calza `/visiblesEnTerrenoPara\([^,]+,\s*null/`;
   - (b) `AltaDeActivoController` o `GuardarActivoRequest`, más `AuditoriaRecintoController`,
     `RegistrarDetallesRequest`, `ChecklistDeSalaController`, `InventarioController`, `AbrirAuditoriaRequest`,
     `BootstrapController`, `BuscarActivoController` y `ResuelveActivoVisible` contienen `DireccionDeTrabajo::de(`;
   - (c) lo de antes.
   La Tarea 1 NO se aprueba sin `DireccionDeTrabajoTest` en verde en GitHub, visible en el log.
9. Lookup: 404 exacto con `assertExactJson(['message' => 'No encontrado.'])` para el código de B y para uno
   inexistente. Nada de «o lista vacía».
10. Panel: seguir `tests/Feature/Inventario/Panel/ActivoResourceTest.php`. En la misma sesión, `PUT` con A y luego
    `livewire(<la clase real de la página del listado>)->assertCanSeeTableRecords([$activoA, $activoB])`.
11. PHPStan suma `app/Data/Inventario` a sus rutas.
12. El bootstrap del encargado trae `direccion_de_trabajo_id` = su dirección fija. Se agrega al test 8.

## Correcciones r2 (crítica de Opus, ronda 2; MANDAN sobre r1 y el texto anterior)
1. El archivo es `app/Http/Requests/Api/V1/GuardarActivoRequest.php` (regla de `recinto_id` en `:67`). Se corrige la
   ruta en las rutas permitidas, en la r1-5 y en la r1-8(b). PHPStan suma `app/Http/Requests/Api/V1`.
2. **Excepción decidida por el arquitecto:** se permite editar SOLO la aserción de
   `tests/Feature/Inventario/Api/AltaDeActivosTest.php:121-132` (encargado A da de alta en el recinto B). Pasa de
   `assertForbidden()` a `assertUnprocessable()`, con los mismos errores de `recinto_id` que para el id 999999. Es
   intencional: cierra un oráculo que ya existía. El resto del archivo no se toca.
3. Traslado acotado:
   - se suma `app/Http/Requests/Api/V1/VerificarActivoRequest.php` a las rutas permitidas;
   - con `DireccionDeTrabajo::de($usuario, $this)` no nulo, la regla de `recinto_id` pasa a
     `Rule::exists('recintos','id')->where('direccion_id', $d)`;
   - test: con A elegida, `POST /api/v1/activos/<código A>/verificar` con el `recinto_id` de B da el mismo 422 y los
     mismos errores que con 999999, y el `recinto_id` del activo no cambia en la base. Lo mismo para el encargado
     de A.
4. El test de la r1-6 pasa a ser: con A elegida, `GET /terreno/activos/<código A>` → la prop `destinos` no está vacía
   y todos sus elementos son recintos de A. El escenario tiene al menos dos recintos en A y uno en B.
5. El orden de `DireccionDeTrabajo::de` es el mismo de `scopeVisiblesPara`:
   - primero `veTodo`, que toma la dirección de la sesión;
   - después el encargado, con su dirección fija;
   - si no, null.
   Test: un usuario con los dos roles que hace `PUT` con B queda acotado a B, no a su dirección fija.
6. La firma queda `ContextoInventarioData::para(User $usuario, ?Request $peticion = null)`.
   `TerrenoInertiaRequests.php:97` e `InventarioController.php:45` le pasan `$request`. `ContextoInventarioData` se
   suma a la lista de la r1-8(b).
7. El método `olvidar` del controlador abre con `abort_unless(AccesoInventario::veTodo($usuario), 403)`. El test 1
   suma el `DELETE` del encargado de A → 403 y el del usuario común → 403.
8. El test de estructura resuelve las rutas con `dirname(__DIR__, 2).'/app/...'`, sin helpers de Laravel, y FALLA
   si falta un archivo esperado (`expect(file_exists(...))->toBeTrue()`).
9. Regex del test de estructura: cada `visiblesEnTerrenoPara(` de esos archivos debe tener, en el mismo archivo, un
   `DireccionDeTrabajo::de(`. Límite aceptado y anotado: la regex no prueba el flujo de datos; eso lo cubren los
   tests de comportamiento 6 y 7.
10. Si la dirección elegida ya no existe, `de()` llama a `olvidar` en la sesión y devuelve null. Test: elegir una
    dirección C sin activos, borrarla, y el bootstrap da `direccion_de_trabajo_id` null y la sesión ya no tiene la
    clave.
11. El test de estructura (c) comprueba que `app/Jobs`, `app/Services` y `app/Filament` no contienen
    `visiblesEnTerrenoPara` ni `DireccionDeTrabajo`.
12. Auditorías (rutas en `routes/api/inventario-auditorias.php`):
    - el 404 de la auditoría de B se compara con el de un id inexistente por status y por mensaje, normalizando el id:
      `str_replace((string) $idB, 'ID', $mensajeB) === str_replace('999999', 'ID', $mensajeInexistente)`;
    - `assertExactJson` directo entre los dos casos no puede dar idéntico, porque el mensaje incluye el id;
    - vale igual para `detalles` y `cerrar`.

## Correcciones r3 (crítica de Opus, ronda 3). PRIORIDAD: r3 > r2 > r1 > texto base
1. **Se ANULA la r2-3 completa.** `VerificarActivoRequest` no se toca y se quita de las rutas permitidas. El destino
   de un traslado NO se acota ni para el encargado ni para la cuenta general: lo que se acota es el activo que se
   verifica (404 si es de otra dirección). Se conservan:
   - la solicitud de traslado entre direcciones del encargado (`VerificacionDeActivoTest.php:44-54`);
   - el traslado A→B del auditor (`:30-42`).
   Los dos tests siguen verdes sin editarlos. Test nuevo: con A elegida, la cuenta general verifica `MUNG-900001` con
   el `recinto_id` de `recintoB` → 200, igual que hoy.
2. Auditorías: la dirección se obtiene con `Recinto::query()->whereKey($auditoria->recinto_id)->value('direccion_id')`,
   en `autorizar()` y en `RegistrarDetallesRequest::authorize()`. Nada de relaciones perezosas.
3. `DireccionDeTrabajo::de`: si `! $peticion->hasSession()`, la rama `veTodo` devuelve null.
   `ContextoInventarioData::para($usuario, null)` con una cuenta general da `direccion` null.
4. Test 8, el índice: las aserciones de `BootstrapTest.php:67-72`:
   - `not->toHaveKey(HuellaDeBusqueda::de('MUNG-900002'))` y `not->toHaveKey(HuellaDeBusqueda::de('SN-SINT-B1'))`;
   - `array_values($indice)` no contiene `MUNG-900002`.
   Controles positivos:
   - la huella de `MUNG-900001` está;
   - los ids de `recintos` son exactamente los de `recintoA1` y `recintoA2`.
5. Los escenarios «sin elegir» (el test 5 y la parte sin elegir del test 8) van en `it` propios. El test 2 comprueba
   `expect(session()->has(DireccionDeTrabajo::CLAVE))->toBeFalse()`.
6. El escenario de los tests es `Tests\Support\Inventario\EscenarioApiInventario::montar()`:
   - recintos `recintoA1`, `recintoA2` y `recintoB`;
   - activos `MUNG-900001` (A) y `MUNG-900002` (B);
   - perfiles `auditor`, `admin`, `encargadoA` y `usuario`.
   Cada petición lleva `EscenarioApiInventario::cabeceras()`. Esto reemplaza la descripción «dos direcciones A y B,
   cada una con un recinto».
7. `BootstrapData`: `public ?int $direccion_de_trabajo_id` va como ÚLTIMO parámetro del constructor y
   `BootstrapController` lo pasa por nombre. Para el encargado vale `$direccionFija`; para la cuenta general,
   `DireccionDeTrabajo::de($usuario, $request)`.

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
- Las colas offline con activos de una dirección distinta a la elegida: al sincronizar reciben 404 y la cola ya las
  marca como rechazadas. El asistente lo explica en texto simple (plan de UI).

## Crítica
Con `ARQ_CRITICOS=copilot,deepseek,opus` y `ARQ_DEEPSEEK_MUNI=1`.

PLAN_LISTO
