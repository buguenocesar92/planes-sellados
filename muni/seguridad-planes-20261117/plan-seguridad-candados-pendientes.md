# Plan: Seguridad — candados pendientes: fotos por recurso, último administrador, segundo factor sin caché, vuelta al sistema, barra de la sala y alertas sin destinatario

Slug: `candados-pendientes`. Base: `<<BASE>>` (la punta de `release/claude-integracion-20261117`; al escribir este plan era `c9dc1e33`). Se construye en una rama nueva que parte de ese commit.

## Diagnóstico

Siete hallazgos de dos revisiones independientes y una prueba en navegador. Cada `archivo:línea` se comprobó contra `c9dc1e33`. «Preexistente» se midió con `git diff --stat origin/main c9dc1e33 -- <archivo>` sobre el `origin/main` local (`a990f7c1`, 2026-11-14, sin `fetch`).

### 1. Las fotos de terreno se sirven sin mirar de qué recurso son

- `app/Http/Controllers/FotoPrivadaController.php:30`: la única autorización es `view_any_incidente`. `:74-78` y `:111-128` (`rutaParaMostrar()`) sólo deciden si sale la copia difuminada; no preguntan si quien pide puede ver ESE procedimiento o ESE incidente. Ruta: `routes/web.php:221-224` (`fotos.ver`, `auth` + `mfa`).
- El mismo controlador sirve cinco carpetas (`app/Services/Terreno/FotoDeTerreno.php:64-72`): `incidentes/` (foto de cierre, columna `incidentes.foto_cierre_path`), `odometros/` (`turno_vehiculo.foto_apertura_path` y `foto_cierre_path`), `procedimientos/` (`procedimiento_fotos.ruta`), `capturas/` (`capturas_de_camara.ruta`) y `adjuntas/` (`incidente_fotos.ruta`). Sólo `procedimientos/` y `adjuntas/` exigen hoy que exista la fila; un archivo huérfano de las otras tres se sirve.
- Las policies son por permiso, no por dueño: `ProcedimientoPolicy::view` = `view_procedimiento`, `IncidentePolicy::view` = `view_incidente`, `TurnoPolicy::view` = `view_turno`. La regla del audio (`app/Policies/AudioDeTerrenoPolicy.php:61-68`) es el precedente: lo que cuelga SÓLO de un procedimiento exige `view_procedimiento`; lo que cuelga de un incidente sigue al incidente.
- Quién consume hoy `fotos.ver` (todos revisados):
  - Consola React, ficha del incidente: `app/Support/Consola/ArmadorDeFicha.php:111` (foto de cierre), `:128` (fotos de los procedimientos DEL incidente) y `:148` (adjuntas). La ficha exige `view` sobre el incidente (`app/Http/Controllers/Consola/SalaController.php:70`). Por eso una foto de procedimiento que cuelga de un incidente se tiene que poder ver con el permiso del incidente: si no, el operador de sala perdería las fotos de la ficha.
  - Panel: `app/Filament/Acciones/AccionVerFoto.php:34` (modal), usada por `EditIncidente.php:161-168` (cierre), `FotosAdjuntasRelationManager.php:83` (adjuntas), `ProcedimientoInfolist.php:157` (procedimiento) y `TurnoInfolist.php:125` (odómetro); y la miniatura de la bandeja, `IncidentesTable.php:137-140` (captura de cámara, visible con sólo listar incidentes).
  - App de terreno: NO usa esta ruta. Pide `GET /api/patrullero/procedimientos/{procedimiento}/fotos/{foto}` (`routes/api.php:163`, `ProcedimientoController::miniatura()`, sólo al turno dueño). No se toca.
  - `fotos.original` (`FotoPrivadaController.php:138-158`): exige `ver_foto_original` y un pase de un solo uso emitido desde la ficha del procedimiento. No se toca.
- Los roles sembrados (`database/seeders/RolesSeeder.php:60-70`, `$lectura`) tienen `view_incidente`, `view_procedimiento` y `view_turno`: operador, supervisor y jefatura siguen viendo todo lo que ven hoy. Pierde acceso sólo un rol delegado con `view_any_incidente` y sin el permiso del recurso, que es exactamente el hallazgo.
- Preexistente en `origin/main`: sí (`FotoPrivadaController.php` sin diferencias).
- Decisión: se conserva la puerta `view_any_incidente` con 403 (no revela nada: se evalúa antes de mirar el archivo) y se SUMA la regla por recurso con 404. Nadie gana acceso; sólo se quita.

### 2. El último administrador puede borrarse, y la regla no aguanta dos peticiones a la vez

- `app/Policies/UserPolicy.php:64-81` prohíbe borrar la cuenta propia y al último administrador, pero al rol administrador nunca se le consulta la policy (`Gate::before` de Shield; lo dice el propio docblock, `:13-17`). `DeleteAction::make()` en `app/Filament/Resources/UserResource/Pages/EditUser.php:27` y `DeleteBulkAction` en `app/Filament/Resources/UserResource.php:263` llaman a `$record->delete()` (`vendor/filament/actions/src/DeleteAction.php:52`, `vendor/filament/actions/src/DeleteBulkAction.php:101`): un administrador se borra a sí mismo o borra al último.
- `tests/Feature/UserResourceEliminacionTest.php:44-60` y `tests/Feature/EscaladaDePrivilegiosUsuariosTest.php:134` sólo lo prueban con un rol delegado.
- `UserPolicy::esElUltimoAdministrador()` (`:124-133`) y la regla del selector (`UserResource.php:201-203`) son una lectura sin candado: dos guardados simultáneos pasan los dos.
- El precedente del repo para saltarse el `Gate::before` es poner el candado en el modelo: `app/Observers/RoleObserver.php` y `app/Providers/AppServiceProvider.php:385-387`.
- Dónde se quita un rol desde el panel: sólo el formulario de `EditUser` (el selector `roles`, que Filament sincroniza directo sobre la relación, sin pasar por `removeRole()` ni `syncRoles()`). `UserResource.php:432` quita sólo `patrullero`.
- **Corrección al encargo:** el guardián del retiro del rol NO va en `syncRoles()`/`removeRole()` del modelo. `app/Console/Commands/CuentasDemo.php:129` deshabilita una cuenta de demostración con `syncRoles([])`; si esa cuenta fuera la única administradora, un candado ahí impediría cerrar una cuenta de contraseña conocida. El borrado SÍ va en el modelo; el retiro del rol va en el único camino del panel, dentro de una transacción con candado.
- `EditRecord::save()` abre su transacción antes de validar si la página la pide (`vendor/filament/filament/src/Resources/Pages/EditRecord.php:171-205`, `vendor/filament/filament/src/Pages/Concerns/CanUseDatabaseTransactions.php:12-17`): el candado se toma en `beforeValidate` y la regla existente se evalúa ya con las filas bloqueadas.
- Preexistente en `origin/main`: sí (`UserPolicy.php` sin diferencias; `EditUser.php` y `UserResource.php` cambiaron en esta rama por otros motivos, el `DeleteAction` y el `DeleteBulkAction` ya estaban).

### 3. Las páginas del segundo factor no declaran `no-store`

- `config/muni-mfa.php:236-241`: la lista de middleware del paquete (`web`, `auth`, `sesion.no.recordada`, CSP del panel) no lleva `SinCacheParaAutenticados`. El paquete la aplica a `/verificar-mfa`, `/mfa/metodos`, `/mfa/respaldo` y las rutas de passkey (`vendor/muni-graneros/laravel-muni-mfa/routes/web.php:18-20` y `:28-56`).
- **Corrección al encargo:** en la suite esas páginas SÍ salen con `no-store`, pero de rebote: lo pone `Livewire\Features\SupportDisablingBackButtonCache\DisableBackButtonCacheMiddleware` cuando arranca un componente (lo cuenta `tests/Feature/PantallasAutenticadasSinCacheTest.php:71-77` y su docblock). La garantía depende de un detalle interno de Livewire y la prueba en navegador la vio ausente en producción. No se pudo comprobar la cabecera real de producción (exige una sesión). El arreglo es declararla; el test apaga el middleware de Livewire para medir sólo lo declarado.
- `SinCacheParaAutenticados` ya es persistente en Livewire (`app/Providers/AppServiceProvider.php:827-830`): agregarlo a la ruta no cambia las actualizaciones.
- Preexistente en `origin/main`: no. `config/muni-mfa.php` es nuevo en esta rama (243 líneas agregadas) y en `origin/main` no existen `/mfa/metodos` ni `/mfa/respaldo`.

### 4. «Volver al sistema» de `/mfa/metodos` lleva a `/admin`

- `vendor/muni-graneros/laravel-muni-mfa/src/Livewire/MetodosDeVerificacion.php:406`: `'urlDeVuelta' => Filament::getUrl() ?? '/'`. El paquete 1.25.2 **no ofrece gancho**: ni configuración (`muni-mfa.destino` y `muni-mfa.ruta_de_salida` son para otra cosa), ni contrato, ni evento. La misma clase ya sabe a dónde va cada cuenta (`inicioDeLaCuenta()`, `:128-137`, usa `homePath()`), pero sólo lo usa «Continuar». El enlace se pinta en la vista del paquete (`metodos-de-verificacion.blade.php:284`).
- **Corrección al encargo:** un operador NO recibe 403. Tiene `access_panel_admin` y `/admin` le responde 200 (`tests/Feature/AccesoPanelesTest.php:38-44`): vuelve al panel en vez de a la sala, que es incómodo pero no un error. El 403 es de quien no entra al panel (patrullero, cuenta sin roles): `vendor/filament/filament/src/Http/Middleware/Authenticate.php:35-41`, enganchado en `app/Providers/Filament/AdminPanelProvider.php:472-479`.
- Mitigación local sin tocar `vendor/`: quien pide `GET /admin` (sólo la portada del panel, sólo navegación) sin poder entrar va a su `User::homePath()` (`app/Models/User.php:164-177`), que para esas cuentas es `/app-de-terreno` o `/` y nunca el panel: no hay bucle. Es coherente con `app/Support/DestinoTrasIngresar.php:65-77`, que ya evita mandar al panel a quien no tiene `access_panel_admin`. No revela nada: la persona ya está autenticada y el destino sale del servidor.
- Preexistente en `origin/main`: no (el paquete entra en esta rama).

### 5. La barra de la sala no enlaza «Métodos de verificación» y pide la demostración donde no existe

- El enlace vive en `resources/js/consola/components/ui/Marco.tsx:233-242`. `resources/js/consola/pages/Sala.tsx` no usa `Marco`: dibuja `BarraDeSala` (`resources/js/consola/components/sala/BarraDeSala.tsx:256-292`, bloque `secundarios`: «Escritorio», «Panel», controles, «Pantalla completa», «?»).
- En la sala los enlaces que salen de Inertia abren en otra pestaña a propósito (`BarraDeSala.tsx:262-276`): salir de la sala corta Reverb, la sirena y los recordatorios. El enlace nuevo sigue esa regla, y así «Volver al sistema» tampoco saca al operador de la sala.
- `Sala.tsx:99` monta `useModoDemostracion({ activo: !enUnMarco })`, y el gancho pide `consola.sala.demostracion` al montar (`resources/js/consola/components/sala/ModoDemostracion.tsx:67-91`). Fuera de la doble llave el servidor responde 404, y sin rol de quien presenta, 403 (`app/Http/Controllers/Consola/DemostracionController.php:96-105`): un error en la consola del navegador en cada carga.
- Las props de página de la consola tienen que ser Data classes (`tests/Feature/Consola/PropsDeLaConsolaSonDataTest.php:101-110`) y sus tipos se generan. El dato va entonces en la prop compartida `app` (`app/Http/Middleware/HandleInertiaRequests.php:107-110`), cuyo tipo es de mano (`resources/js/consola/types/inertia.d.ts:33-36`).
- Preexistente en `origin/main`: el pedido de la demostración sí (`Sala.tsx` y `ModoDemostracion.tsx` sin diferencias); el enlace faltante es nuevo de esta rama (`Marco.tsx`, 14 líneas agregadas).

### 6. `/app/…` responde 500 a un sondeo HTTP corriente

- No sale del repo. El Caddy del host manda `/app/*` y `/apps/*` a Reverb (`/etc/caddy/Caddyfile:253-263` del VPS, bloque `seguridad.municipalidadgraneros.cl`, `reverse_proxy 127.0.0.1:8051`). Reverb, ante un `GET /app/<lo que sea>` que no es un WebSocket, responde `500 Internal server error.` (22 bytes). Medido en el host, sólo lectura: `curl http://127.0.0.1:8051/app/sonda-cualquiera` → `500`, 22 bytes; la misma ruta contra la aplicación (`127.0.0.1:8050`) → `404`. `/.env` da 404 porque cae en la aplicación.
- Ni `docker/Caddyfile` ni `FotoPrivadaController` ni ninguna ruta del repo participan. No hay arreglo ni test posible en el repo: es un paso manual en el host (ver «Fuera de alcance»).
- Los tres clientes usan sólo WebSocket (`resources/js/echo.js:57`, `resources/js/consola/sala/echo.ts:155`, `resources/app-terreno/tiempo-real.js:115`, `enabledTransports: ['ws', 'wss']`): rechazar lo que no es WebSocket en `/app/*` no les quita nada.

### 7. Alertas de salud encendidas sin destinatario

- `config/health.php:43` (`HEALTH_NOTIFICATIONS_ENABLED`, `true` por omisión) y `:72` (`HEALTH_TO_ADDRESS`, vacío por omisión): nada exige el destinatario. `app/Console/Commands/PreflightDespliegue.php:73-97` no lo mira y `app/Filament/Pages/SaludDelSistema.php:64-78` no lo muestra.
- Coordinación con el plan `alertas-etapa-1` (Tarea 5 de ese plan): aquél agrega `App\Support\Salud\DestinatarioDeAlertasCheck`, la revisión «Alertas técnicas» y hace FALLAR el preflight con `verificarDestinatarioDeAlertas()`. Este plan deja sólo el aviso, con los mismos nombres donde se cruzan: el método del preflight se llama igual (`verificarDestinatarioDeAlertas`, etiqueta `Alertas`) para que aquél cambie `avisar` por `fallar` en vez de agregar otro. No se crea ningún `Check` de Spatie, ni la franja, ni `docs/ALERTAS-TECNICAS.md`.
- Preexistente en `origin/main`: sí (los tres archivos sin diferencias).

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Los tests de PHP se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros). Nunca `php artisan test` directo. El worktree necesita su `vendor/` (el `composer.lock` de `<<BASE>>`) y su `node_modules/` (el `package-lock.json` de `<<BASE>>`).
- Cada verificación se registra con `bash "$S/verificar.sh" candados-pendientes <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. **No se ensayaron**: el plan se escribió sin levantar contenedores. Si un test falla por un detalle del propio test (un nombre de helper, un import), se corrige ese detalle sin cambiar lo que afirma y se anota en `reporte.md`. Si falla por la implementación, se corrige la implementación. Nunca `->skip()` ni `->todo()`.
- No se lee ni se modifica `.env`. No se toca nada bajo `vendor/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Si algo del plan resulta imposible, se escribe `.superpowers/minimax/candados-pendientes/bloqueo.md` con el error literal y se detiene esa tarea.
- **Reparto entre constructores:** las Tareas 1 a 6 tocan archivos disjuntos y no dependen entre sí; se pueden repartir en cualquier combinación. La Tarea 7 (`CHANGELOG.md`, `README.md`) va al final, cuando las otras seis están commiteadas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: son seis arreglos de causa en sitios distintos (un `match` por carpeta en un controlador, un candado de fila en el modelo, una línea de middleware, un middleware que hereda del de Filament, un enlace y una advertencia). Ninguno tiene tres variantes concretas ni un acoplamiento probado que un patrón resuelva; el candado en el modelo sigue el mecanismo que el repo ya usa (`RoleObserver`), no introduce uno nuevo.

## Tarea 1: las fotos de terreno se autorizan por recurso

**Archivos:**

- Nuevo: `tests/Feature/FotosAutorizadasPorRecursoTest.php`
- Modificar: `app/Http/Controllers/FotoPrivadaController.php`
- Modificar: `tests/Feature/VerFotoEnModalTest.php` (un caso)
- Modificar: `tests/Feature/FotoDeTerrenoCarpetasTest.php` (un caso)

**Contrato:**

- Sin `view_any_incidente`: 403, como hoy, antes de mirar el archivo.
- Con la puerta, la foto se sirve sólo si quien pide puede ver su recurso; si no, **404** (igual que una ruta que no existe):
  - `procedimientos/`: `can('view', $procedimiento)`, o el procedimiento cuelga de un incidente y la persona puede abrir ese incidente.
  - `adjuntas/` e `incidentes/`: puede abrir el incidente, es decir `can('view', $incidente)` o `can('update', $incidente)` (las dos fichas que las muestran: la de la sala y la de edición del panel).
  - `odometros/`: `can('view', $turno)` del tramo (`foto_apertura_path` o `foto_cierre_path`).
  - `capturas/`: basta la puerta (la bandeja de incidentes la muestra a quien lista), pero la fila tiene que existir.
- Cerrado en falla: un archivo de cualquiera de las cinco carpetas sin su fila responde 404.
- La regla del difuminado (`rutaParaMostrar()`, `ver_foto_original`) y la bitácora `activity('fotos')` no cambian: el acceso servido se anota; el rechazado no.

**Paso 1 — el test, completo (crear `tests/Feature/FotosAutorizadasPorRecursoTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\CapturaDeCamara;
use App\Models\Incidente;
use App\Models\IncidenteFoto;
use App\Models\Procedimiento;
use App\Models\ProcedimientoFoto;
use App\Models\TurnoVehiculo;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

/*
 * Las fotos de terreno se autorizan POR RECURSO.
 *
 * `fotos.ver` pedía sólo `view_any_incidente`: quien podía listar incidentes
 * veía, escribiendo la dirección, la foto de cualquier procedimiento, de
 * cualquier turno y de cualquier incidente, aunque su rol no le dejara abrir
 * esa ficha. La puerta sigue (403, no revela nada) y encima va la regla del
 * recurso, con 404: la respuesta no dice si el archivo existe.
 *
 * Los roles sembrados tienen los tres permisos de lectura, así que para medir
 * la regla se arman roles a la medida.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
    Storage::fake('privado');
});

/** Una cuenta con EXACTAMENTE estos permisos. */
function cuentaDeFotosCon(array $permisos): User
{
    $rol = Role::create(['name' => 'fotos_'.Str::lower(Str::random(10)), 'guard_name' => 'web']);

    foreach ($permisos as $permiso) {
        $rol->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    }

    $cuenta = User::factory()->create();
    $cuenta->assignRole($rol);

    return $cuenta;
}

/** Deja el archivo en el disco privado y devuelve su ruta. */
function fotoGuardadaEn(string $ruta): string
{
    Storage::disk('privado')->put($ruta, 'contenido');

    return $ruta;
}

function vistasDeFotos(): int
{
    return Activity::query()->where('log_name', 'fotos')->count();
}

it('sin la puerta de incidentes sigue respondiendo 403, exista o no la foto', function () {
    ProcedimientoFoto::factory()->create(['ruta' => fotoGuardadaEn('procedimientos/a.jpg')]);
    $cuenta = cuentaDeFotosCon(['view_procedimiento']);

    $this->actingAs($cuenta)->get('/fotos/procedimientos/a.jpg')->assertForbidden();
    $this->actingAs($cuenta)->get('/fotos/procedimientos/no-existe.jpg')->assertForbidden();

    expect(vistasDeFotos())->toBe(0);
});

it('la foto de un procedimiento suelto exige poder ver ese procedimiento: sin el permiso, 404 y sin rastro de vista', function () {
    ProcedimientoFoto::factory()->create(['ruta' => fotoGuardadaEn('procedimientos/a.jpg')]);

    $this->actingAs(cuentaDeFotosCon(['view_any_incidente', 'view_incidente']))
        ->get('/fotos/procedimientos/a.jpg')
        ->assertNotFound();

    expect(vistasDeFotos())->toBe(0);
});

it('con el permiso del procedimiento la foto se sirve, sin caché, y la vista queda anotada', function () {
    ProcedimientoFoto::factory()->create(['ruta' => fotoGuardadaEn('procedimientos/a.jpg')]);
    $cuenta = cuentaDeFotosCon(['view_any_incidente', 'view_procedimiento']);

    $respuesta = $this->actingAs($cuenta)->get('/fotos/procedimientos/a.jpg')->assertOk();

    expect($respuesta->headers->get('Cache-Control'))->toContain('no-store');

    $vista = Activity::query()->where('log_name', 'fotos')->sole();

    expect((int) $vista->causer_id)->toBe((int) $cuenta->getKey())
        ->and($vista->description)->toBe('vio una foto de terreno')
        ->and($vista->properties['ruta'])->toBe('procedimientos/a.jpg');
});

it('la foto de un procedimiento que cuelga de un incidente se ve con el permiso del incidente (la ficha de la sala)', function () {
    $incidente = Incidente::factory()->create();
    $procedimiento = Procedimiento::factory()->create(['incidente_id' => $incidente->id]);
    ProcedimientoFoto::factory()->create(['procedimiento_id' => $procedimiento->id, 'ruta' => fotoGuardadaEn('procedimientos/a.jpg')]);

    $this->actingAs(cuentaDeFotosCon(['view_any_incidente', 'view_incidente']))
        ->get('/fotos/procedimientos/a.jpg')
        ->assertOk();

    // Listar incidentes no es poder abrir ESE incidente.
    $this->actingAs(cuentaDeFotosCon(['view_any_incidente']))
        ->get('/fotos/procedimientos/a.jpg')
        ->assertNotFound();
});

it('la foto adjunta a un incidente exige poder abrir ese incidente', function (array $permisos, int $esperado) {
    $incidente = Incidente::factory()->create();
    IncidenteFoto::factory()->create(['incidente_id' => $incidente->id, 'ruta' => fotoGuardadaEn('adjuntas/a.jpg')]);

    $this->actingAs(cuentaDeFotosCon($permisos))
        ->get('/fotos/adjuntas/a.jpg')
        ->assertStatus($esperado);
})->with([
    'sólo listar' => [['view_any_incidente'], 404],
    'ver el incidente' => [['view_any_incidente', 'view_incidente'], 200],
    'editar el incidente (la ficha del panel)' => [['view_any_incidente', 'update_incidente'], 200],
    'ver procedimientos no alcanza' => [['view_any_incidente', 'view_procedimiento'], 404],
]);

it('la foto de cierre exige poder abrir su incidente, y sin incidente que la tenga no se sirve', function () {
    Incidente::factory()->create(['foto_cierre_path' => fotoGuardadaEn('incidentes/cierre.jpg')]);
    fotoGuardadaEn('incidentes/huerfana.jpg');

    $this->actingAs(cuentaDeFotosCon(['view_any_incidente']))
        ->get('/fotos/incidentes/cierre.jpg')
        ->assertNotFound();

    $supervisor = usuarioConRol(Roles::SUPERVISOR);

    $this->actingAs($supervisor)->get('/fotos/incidentes/cierre.jpg')->assertOk();
    $this->actingAs($supervisor)->get('/fotos/incidentes/huerfana.jpg')->assertNotFound();
});

it('la foto del odómetro exige poder ver el turno de ese tramo', function (string $columna) {
    TurnoVehiculo::factory()->create([$columna => fotoGuardadaEn('odometros/a.jpg')]);
    fotoGuardadaEn('odometros/huerfana.jpg');

    $this->actingAs(cuentaDeFotosCon(['view_any_incidente', 'view_incidente', 'view_procedimiento']))
        ->get('/fotos/odometros/a.jpg')
        ->assertNotFound();

    $conTurno = cuentaDeFotosCon(['view_any_incidente', 'view_turno']);

    $this->actingAs($conTurno)->get('/fotos/odometros/a.jpg')->assertOk();
    $this->actingAs($conTurno)->get('/fotos/odometros/huerfana.jpg')->assertNotFound();
})->with(['foto_apertura_path', 'foto_cierre_path']);

it('la captura de cámara la ve quien lista incidentes (la bandeja la muestra), pero sólo si tiene su fila', function () {
    CapturaDeCamara::factory()->create(['ruta' => fotoGuardadaEn('capturas/a.jpg')]);
    fotoGuardadaEn('capturas/huerfana.jpg');

    $cuenta = cuentaDeFotosCon(['view_any_incidente']);

    $this->actingAs($cuenta)->get('/fotos/capturas/a.jpg')->assertOk();
    $this->actingAs($cuenta)->get('/fotos/capturas/huerfana.jpg')->assertNotFound();
});

it('los roles sembrados siguen viendo lo que veían', function (string $rol) {
    $incidente = Incidente::factory()->create(['foto_cierre_path' => fotoGuardadaEn('incidentes/c.jpg')]);
    $procedimiento = Procedimiento::factory()->create(['incidente_id' => $incidente->id]);
    ProcedimientoFoto::factory()->create(['procedimiento_id' => $procedimiento->id, 'ruta' => fotoGuardadaEn('procedimientos/p.jpg')]);
    ProcedimientoFoto::factory()->create(['ruta' => fotoGuardadaEn('procedimientos/suelta.jpg')]);
    IncidenteFoto::factory()->create(['incidente_id' => $incidente->id, 'ruta' => fotoGuardadaEn('adjuntas/a.jpg')]);
    TurnoVehiculo::factory()->create(['foto_cierre_path' => fotoGuardadaEn('odometros/o.jpg')]);
    CapturaDeCamara::factory()->create(['incidente_id' => $incidente->id, 'ruta' => fotoGuardadaEn('capturas/k.jpg')]);

    $cuenta = usuarioConRol($rol);

    foreach (['incidentes/c.jpg', 'procedimientos/p.jpg', 'procedimientos/suelta.jpg', 'adjuntas/a.jpg', 'odometros/o.jpg', 'capturas/k.jpg'] as $ruta) {
        $this->actingAs($cuenta)->get('/fotos/'.$ruta)->assertOk();
    }
})->with([Roles::OPERADOR, Roles::SUPERVISOR, Roles::JEFATURA, Roles::ADMINISTRADOR]);

it('la regla del difuminado sigue igual: sin la copia en el disco, quien no puede ver el original recibe 404', function () {
    fotoGuardadaEn('procedimientos/a.jpg');
    ProcedimientoFoto::factory()->create(['ruta' => 'procedimientos/a.jpg', 'ruta_difuminada' => 'difuminadas/falta.jpg']);

    $this->actingAs(cuentaDeFotosCon(['view_any_incidente', 'view_procedimiento']))
        ->get('/fotos/procedimientos/a.jpg')
        ->assertNotFound();

    $this->actingAs(cuentaDeFotosCon(['view_any_incidente', 'view_procedimiento', 'ver_foto_original']))
        ->get('/fotos/procedimientos/a.jpg')
        ->assertOk();
});
```

**Paso 2 — rojo (antes de tocar `app/`):**

```bash
bash "$S/verificar.sh" candados-pendientes 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/FotosAutorizadasPorRecursoTest.php'
```

Esperado: fallan los casos que esperan 404 (hoy salen 200); `verificar.sh` registra el rojo y sale 0.

**Paso 3 — `app/Http/Controllers/FotoPrivadaController.php`, archivo completo:**

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use App\Models\CapturaDeCamara;
use App\Models\Incidente;
use App\Models\IncidenteFoto;
use App\Models\Procedimiento;
use App\Models\ProcedimientoFoto;
use App\Models\TurnoVehiculo;
use App\Models\User;
use App\Services\Terreno\FotoDeTerreno;
use App\Support\AutorizacionDeFotoOriginal;
use App\Support\Permisos;
use Illuminate\Contracts\Filesystem\Filesystem;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Storage;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\HttpFoundation\StreamedResponse;

/**
 * Sirve las fotos de terreno, autenticadas, autorizadas por recurso y con registro.
 *
 * Nunca por URL directa desde `public/`: una foto de un procedimiento puede
 * mostrar personas y domicilios, y una del odómetro ubica a un trabajador
 * municipal en un lugar y hora concretos (Ley 21.719). Quien mira tiene que
 * estar autenticado, pasar la puerta de incidentes, poder ver EL RECURSO al
 * que pertenece esa foto (`puedeVerElRecurso()`), y queda anotado.
 */
class FotoPrivadaController extends Controller
{
    public function __invoke(Request $request, string $ruta): Response|StreamedResponse
    {
        $usuario = $request->user();

        // La puerta. 403 y no 404: se evalúa antes de mirar el archivo, así
        // que no dice nada sobre si existe.
        if (! $usuario instanceof User || ! $usuario->can('view_any_incidente')) {
            abort(Response::HTTP_FORBIDDEN);
        }

        // La ruta llega de la URL, así que se trata como hostil. `..` en
        // cualquier forma, rutas absolutas o bytes nulos: fuera. Sin esto,
        // pedir `../../.env` devolvería las credenciales de la base.
        if (str_contains($ruta, '..') || str_contains($ruta, "\0") || str_starts_with($ruta, '/')) {
            abort(Response::HTTP_NOT_FOUND);
        }

        // Solo la forma canónica `carpeta/archivo`: sin segmentos vacíos (`//`,
        // barra final) ni `.` (también `%2E`, que el router ya decodificó).
        // Flysystem descarta esos segmentos al leer, pero la búsqueda de la copia
        // difuminada compara la ruta cruda con la base: con `procedimientos//x.jpg`
        // la consulta fallaba y salía el original con las caras ajenas.
        $segmentos = explode('/', $ruta);

        if (in_array('', $segmentos, true) || in_array('.', $segmentos, true)) {
            abort(Response::HTTP_NOT_FOUND);
        }

        $carpeta = $segmentos[0];

        // Lista blanca: nada fuera de las carpetas que `FotoDeTerreno` realmente
        // escribe. Fuente única compartida con la purga (PurgarRastroVehiculos),
        // para que no se vuelvan a desincronizar.
        if (! in_array($carpeta, FotoDeTerreno::CARPETAS, true)) {
            abort(Response::HTTP_NOT_FOUND);
        }

        // La carpeta de copias difuminadas no se pide por ruta: se llega por
        // la foto. Pedirla directo es un intento de saltarse la regla de abajo.
        // Las miniaturas de la galería del APK, tampoco: sólo las sirve
        // `ProcedimientoController::miniatura()` al turno dueño.
        if (in_array($carpeta, FotoDeTerreno::CARPETAS_SIN_RUTA_DIRECTA, true)) {
            abort(Response::HTTP_NOT_FOUND);
        }

        // Autorización por recurso. 404 y no 403: quien no puede ver el
        // procedimiento, el incidente o el turno recibe lo mismo que si la
        // foto no existiera.
        if (! $this->puedeVerElRecurso($usuario, $carpeta, $ruta)) {
            abort(Response::HTTP_NOT_FOUND);
        }

        // Fase 4.9: si la foto tiene copia con las caras ajenas difuminadas, es
        // la copia lo que se muestra por defecto (spec §3.4). El original queda
        // detrás de `fotos.original`, con permiso y un pase de un solo uso.
        $disco = Storage::disk('privado');

        // Las fotos adjuntas al incidente (vecino / otro canal, spec 2026-09-30)
        // siguen la MISMA regla que las del procedimiento, con su propia tabla.
        if ($carpeta === FotoDeTerreno::CARPETA_PROCEDIMIENTOS) {
            $ruta = $this->rutaParaMostrar($request, $ruta, $disco, ProcedimientoFoto::class);
        } elseif ($carpeta === FotoDeTerreno::CARPETA_ADJUNTAS) {
            $ruta = $this->rutaParaMostrar($request, $ruta, $disco, IncidenteFoto::class);
        }

        if (! $disco->exists($ruta)) {
            abort(Response::HTTP_NOT_FOUND);
        }

        activity('fotos')
            ->causedBy($usuario)
            ->withProperties(['ruta' => $ruta])
            ->log('vio una foto de terreno');

        // `inline` y no descarga: se mira desde el panel. Y sin caché de
        // intermediarios: es material sensible que no debe quedar en un proxy.
        return $disco->response($ruta, null, [
            'Cache-Control' => 'private, no-store, max-age=0',
            'X-Content-Type-Options' => 'nosniff',
        ]);
    }

    /**
     * ¿Quien pide puede ver el recurso al que pertenece esta foto?
     *
     * Cada carpeta es de un recurso distinto y se decide con la misma policy
     * que protege su ficha. Sin fila que diga de quién es el archivo, nadie lo
     * ve: un huérfano no tiene a quién preguntarle.
     *
     * - `procedimientos/`: la ficha del procedimiento, o la del incidente del
     *   que cuelga (la sala muestra esas fotos en la ficha del incidente). Es
     *   la regla de `AudioDeTerrenoPolicy::alcanzaElExpediente()`.
     * - `adjuntas/` e `incidentes/`: la ficha del incidente.
     * - `odometros/`: la ficha del turno de ese tramo.
     * - `capturas/`: la bandeja de incidentes ya la muestra a quien lista, y
     *   esa es la puerta de arriba; acá sólo se exige que la fila exista.
     */
    private function puedeVerElRecurso(User $usuario, string $carpeta, string $ruta): bool
    {
        return match ($carpeta) {
            FotoDeTerreno::CARPETA_PROCEDIMIENTOS => $this->puedeVerElProcedimiento(
                $usuario,
                ProcedimientoFoto::query()->where('ruta', $ruta)->first()?->procedimiento,
            ),
            FotoDeTerreno::CARPETA_ADJUNTAS => $this->puedeAbrirElIncidente(
                $usuario,
                $this->incidenteConId(IncidenteFoto::query()->where('ruta', $ruta)->value('incidente_id')),
            ),
            FotoDeTerreno::CARPETA_INCIDENTES => $this->puedeAbrirElIncidente(
                $usuario,
                Incidente::withTrashed()->where('foto_cierre_path', $ruta)->first(),
            ),
            FotoDeTerreno::CARPETA_ODOMETROS => $this->puedeVerElTurnoDelTramo($usuario, $ruta),
            FotoDeTerreno::CARPETA_CAPTURAS => CapturaDeCamara::query()->where('ruta', $ruta)->exists(),
            default => false,
        };
    }

    private function puedeVerElProcedimiento(User $usuario, ?Procedimiento $procedimiento): bool
    {
        if ($procedimiento === null) {
            return false;
        }

        if ($usuario->can('view', $procedimiento)) {
            return true;
        }

        return $this->puedeAbrirElIncidente($usuario, $this->incidenteConId($procedimiento->getAttribute('incidente_id')));
    }

    /**
     * Las dos fichas que muestran las fotos de un incidente: la de la sala y
     * la de lectura del panel (`view`), y la de edición del panel (`update`).
     */
    private function puedeAbrirElIncidente(User $usuario, ?Incidente $incidente): bool
    {
        if ($incidente === null) {
            return false;
        }

        return $usuario->can('view', $incidente) || $usuario->can('update', $incidente);
    }

    private function puedeVerElTurnoDelTramo(User $usuario, string $ruta): bool
    {
        $turno = TurnoVehiculo::query()
            ->where('foto_cierre_path', $ruta)
            ->orWhere('foto_apertura_path', $ruta)
            ->first()
            ?->turno;

        return $turno !== null && $usuario->can('view', $turno);
    }

    /**
     * Con los borrados: la foto de un incidente en la papelera la sigue viendo
     * quien puede abrir ese incidente (hoy, sólo administración).
     */
    private function incidenteConId(mixed $id): ?Incidente
    {
        if ($id === null) {
            return null;
        }

        return Incidente::withTrashed()->whereKey($id)->first();
    }

    /**
     * Qué archivo se muestra de una foto de `procedimientos/` o `adjuntas/`,
     * cerrando en falla.
     *
     * Sin su fila (`ProcedimientoFoto` / `IncidenteFoto`), 404: un archivo huérfano de esa carpeta no
     * pasó por el difuminado y nadie sabe si muestra caras ajenas. Con copia
     * difuminada anotada, se sirve la copia; si el archivo de la copia no está,
     * solo quien tiene `ver_foto_original` cae al original, el resto recibe 404.
     * Sin copia anotada (difuminado apagado o todavía sin procesar) se sirve el
     * original, como antes.
     *
     * @param  class-string<ProcedimientoFoto|IncidenteFoto>  $modelo
     */
    private function rutaParaMostrar(Request $request, string $ruta, Filesystem $disco, string $modelo): string
    {
        $foto = $modelo::query()->where('ruta', $ruta)->first(['ruta', 'ruta_difuminada']);

        abort_if($foto === null, Response::HTTP_NOT_FOUND);

        if ($foto->ruta_difuminada === null) {
            return $foto->ruta;
        }

        if ($disco->exists($foto->ruta_difuminada)) {
            return $foto->ruta_difuminada;
        }

        abort_unless($request->user()?->can(Permisos::VER_FOTO_ORIGINAL) === true, Response::HTTP_NOT_FOUND);

        return $foto->ruta;
    }

    /**
     * El original de una foto con caras difuminadas: permiso propio y un pase
     * de un solo uso que deja en la sesión la acción «Ver original» del panel
     * después de pedir el motivo y registrarlo ({@see AutorizacionDeFotoOriginal}).
     * El motivo no viaja en esta URL: terminaría en los logs de acceso del
     * servidor web, del proxy y de Caddy (Ley 21.719). Sin pase válido, 403 seco:
     * el enlace no se recarga, no se reusa y no se comparte.
     */
    public function original(Request $request, ProcedimientoFoto $foto): Response|StreamedResponse
    {
        abort_unless($request->user()?->can(Permisos::VER_FOTO_ORIGINAL) === true, Response::HTTP_FORBIDDEN);

        abort_unless(
            AutorizacionDeFotoOriginal::consumir($request->session(), $request->user(), $foto),
            Response::HTTP_FORBIDDEN,
            'Pide el original desde la ficha del procedimiento.',
        );

        $disco = Storage::disk('privado');

        if (! $disco->exists($foto->ruta)) {
            abort(Response::HTTP_NOT_FOUND);
        }

        return $disco->response($foto->ruta, null, [
            'Cache-Control' => 'private, no-store, max-age=0',
            'X-Content-Type-Options' => 'nosniff',
        ]);
    }
}
```

`rutaParaMostrar()` y `original()` quedan como estaban (sólo se fusionaron los dos docblocks seguidos de `rutaParaMostrar()` en uno). Si PHPStan objeta algún tipo de los métodos nuevos, se ajusta la anotación sin cambiar la regla.

**Paso 4 — actualizar dos tests que servían archivos sin fila.** Son cambios de expectativa por el requisito nuevo (cerrado en falla), no arreglos para que algo pase.

`tests/Feature/VerFotoEnModalTest.php`: agregar `use App\Models\TurnoVehiculo;` y reemplazar el caso `'la ruta de la foto sigue exigiendo permiso y sigue sin caché'` completo por:

```php
it('la ruta de la foto sigue exigiendo permiso y sigue sin caché', function () {
    Storage::disk('privado')->put('odometros/a.jpg', 'contenido');
    // Desde la autorización por recurso, la foto del odómetro se sirve sólo si
    // es la de un tramo: un archivo suelto no tiene turno al que preguntarle.
    TurnoVehiculo::factory()->create(['foto_cierre_path' => 'odometros/a.jpg']);

    $sinPermiso = User::factory()->create();
    $this->actingAs($sinPermiso)->get(route('fotos.ver', ['ruta' => 'odometros/a.jpg']))->assertForbidden();

    $respuesta = $this->actingAs($this->supervisor)->get(route('fotos.ver', ['ruta' => 'odometros/a.jpg']));
    $respuesta->assertOk();
    expect($respuesta->headers->get('Cache-Control'))->toContain('no-store')
        ->and($respuesta->headers->get('X-Content-Type-Options'))->toBe('nosniff');
});
```

`tests/Feature/FotoDeTerrenoCarpetasTest.php`: agregar `use App\Models\CapturaDeCamara;`, `use App\Models\Incidente;` y `use App\Models\TurnoVehiculo;`, y en el caso `'sirve una foto reciente de cada carpeta que se puede ver por ruta directa'`, justo después del `if` de `CARPETA_ADJUNTAS` y antes del `$this->actingAs(...)`, agregar:

```php
    // Y lo mismo, desde la autorización por recurso, para las otras tres: sin
    // la fila que dice de quién es la foto, no hay a quién preguntarle.
    if ($carpeta === FotoDeTerreno::CARPETA_INCIDENTES) {
        Incidente::factory()->create(['foto_cierre_path' => "{$carpeta}/prueba.jpg"]);
    }

    if ($carpeta === FotoDeTerreno::CARPETA_ODOMETROS) {
        TurnoVehiculo::factory()->create(['foto_cierre_path' => "{$carpeta}/prueba.jpg"]);
    }

    if ($carpeta === FotoDeTerreno::CARPETA_CAPTURAS) {
        CapturaDeCamara::factory()->create(['ruta' => "{$carpeta}/prueba.jpg"]);
    }
```

**Paso 5 — verde:**

```bash
bash "$S/verificar.sh" candados-pendientes 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/FotosAutorizadasPorRecursoTest.php'
bash "$S/verificar.sh" candados-pendientes 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/VerFotoEnModalTest.php tests/Feature/FotoDeTerrenoCarpetasTest.php tests/Feature/FotoDifuminadaYOriginalTest.php tests/Feature/FotosAdjuntasCadenaTest.php tests/Feature/FotoOdometroTest.php tests/Feature/VerFotoEnModalIncidenteTest.php tests/Feature/VerFotoEnModalTurnoTest.php tests/Feature/VerFotoEnModalAdjuntasTest.php tests/Feature/VerFotoEnModalProcedimientoTest.php tests/Feature/VerOriginalDeLaFotoTest.php tests/Feature/Consola/FichaDeIncidenteTest.php tests/Feature/CapturaEnLaTablaDeIncidentesTest.php tests/Feature/SesionYCacheFueraDelPanelTest.php tests/Feature/RotacionDeClaveCierraSesionesTest.php tests/Feature/Auditoria/B2MiniaturaSinCopiaDifuminadaTest.php tests/Feature/GaleriaDelProcedimientoTest.php'
bash "$S/verificar.sh" candados-pendientes 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/FotoPrivadaController.php'
```

Esperado: los tres con `exit=0`.

**Paso 6 — commit:**

```bash
git add -- tests/Feature/FotosAutorizadasPorRecursoTest.php
git commit --only -- tests/Feature/FotosAutorizadasPorRecursoTest.php app/Http/Controllers/FotoPrivadaController.php tests/Feature/VerFotoEnModalTest.php tests/Feature/FotoDeTerrenoCarpetasTest.php -m "fix(fotos): la foto de terreno se sirve sólo a quien puede ver su procedimiento, incidente o turno"
```

**Aceptación:**

- Una cuenta con `view_any_incidente` y sin permiso sobre el recurso recibe 404 en la foto de un procedimiento suelto, de un incidente, de una adjunta y de un odómetro; con el permiso, 200.
- La foto de un procedimiento que cuelga de un incidente se ve con el permiso del incidente.
- Operador, supervisor, jefatura y administrador siguen viendo las seis fotos del caso de control.
- Sin `view_any_incidente` sigue el 403; un archivo sin fila responde 404 en las cinco carpetas.
- Cada foto servida deja su `activity('fotos')`; un rechazo no deja ninguna.

## Tarea 2: el último administrador no se borra ni pierde el rol, tampoco con dos peticiones a la vez

**Archivos:**

- Nuevo: `tests/Feature/UltimoAdministradorProtegidoTest.php`
- Nuevo: `tests/Feature/UltimoAdministradorConcurrenciaTest.php` (grupo `concurrencia`)
- Nuevo: `app/Exceptions/CuentaProtegida.php`
- Nuevo: `app/Support/UltimoAdministrador.php`
- Modificar: `app/Models/User.php` (un `use` y el método `delete()`)
- Modificar: `app/Filament/Resources/UserResource/Pages/EditUser.php`
- Modificar: `app/Policies/UserPolicy.php` (sólo el docblock de la clase)

**Contrato:**

- `UltimoAdministrador::administradoresBajoCandado(): list<int>` — bloquea (`lockForUpdate`) la fila del rol `administrador`, las filas del pivote de ese rol y las cuentas, y devuelve los ids de las cuentas administradoras leídos con candado. Sólo sirve dentro de una transacción.
- `UltimoAdministrador::protegiendo(Closure $operacion): mixed` — corre la operación en una transacción con ese candado; si había administradores y al terminar no queda ninguno, lanza `CuentaProtegida` y la transacción se deshace.
- `User::delete()` — dentro de una transacción con el candado: lanza `CuentaProtegida::ultimoAdministrador()` si la cuenta es la única administradora, y `CuentaProtegida::cuentaPropia()` si quien tiene la sesión se borra a sí mismo. Vale para el panel, un comando o tinker: el `Gate::before` no lo salta.
- `EditUser`: la acción «Eliminar» no se ofrece en la ficha propia y, si el modelo rechaza el borrado, avisa «No se pudo eliminar» con el motivo en vez de un error 500. Guardar corre en una transacción (`$hasDatabaseTransactions = true`) que toma el candado en `beforeValidate`; `afterSave` comprueba que siga habiendo un administrador y, si no, avisa y deshace.
- El borrado masivo no cambia de código: Filament atrapa la excepción del modelo y avisa «No se pudo eliminar» (`vendor/filament/actions/src/DeleteBulkAction.php:99-113`).
- `syncRoles()` y `removeRole()` del modelo NO se tocan (ver el diagnóstico: `cuentas:demo`).

**Paso 1 — los tests, completos.**

Crear `tests/Feature/UltimoAdministradorProtegidoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Exceptions\CuentaProtegida;
use App\Filament\Resources\UserResource\Pages\EditUser;
use App\Filament\Resources\UserResource\Pages\ListUsers;
use App\Models\User;
use App\Support\Roles;
use App\Support\UltimoAdministrador;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

/*
 * «Siempre queda al menos un administrador», también para un administrador.
 *
 * `UserPolicy` ya lo prohibía, pero al rol administrador nunca se le consulta
 * la policy (`Gate::before` de Shield): podía borrarse a sí mismo o borrar al
 * último desde «Eliminar» y desde el borrado masivo. La invariante vive ahora
 * en el modelo, que es donde el `Gate::before` no llega.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    // Estado conocido: ninguna cuenta sembrada conserva el rol.
    $rol = Role::where('name', Roles::ADMINISTRADOR)->where('guard_name', 'web')->sole();
    DB::table('model_has_roles')->where('role_id', $rol->getKey())->delete();
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    $this->unico = User::factory()->create();
    $this->unico->assignRole(Roles::ADMINISTRADOR);

    $this->idDeRol = fn (string $nombre): int => (int) Role::where('name', $nombre)->where('guard_name', 'web')->sole()->getKey();
});

it('el modelo no deja borrar al único administrador, por ningún camino', function () {
    expect(fn () => $this->unico->delete())->toThrow(CuentaProtegida::class);

    expect(User::query()->whereKey($this->unico->getKey())->exists())->toBeTrue()
        ->and($this->unico->fresh()->hasRole(Roles::ADMINISTRADOR))->toBeTrue();
});

it('con otro administrador en el sistema, una cuenta administradora sí se borra', function () {
    $otro = User::factory()->create();
    $otro->assignRole(Roles::ADMINISTRADOR);

    expect($otro->delete())->toBeTrue()
        ->and(User::query()->whereKey($otro->getKey())->exists())->toBeFalse()
        ->and(User::role(Roles::ADMINISTRADOR)->count())->toBe(1);
});

it('nadie borra su propia cuenta con la sesión abierta, aunque queden otros administradores', function () {
    $otro = User::factory()->create();
    $otro->assignRole(Roles::ADMINISTRADOR);

    $this->actingAs($otro);

    expect(fn () => $otro->delete())->toThrow(CuentaProtegida::class);
    expect(User::query()->whereKey($otro->getKey())->exists())->toBeTrue();
});

it('una cuenta que no administra se borra como siempre', function () {
    $operador = User::factory()->create();
    $operador->assignRole(Roles::OPERADOR);

    $this->actingAs($this->unico);

    expect($operador->delete())->toBeTrue();
});

it('«Eliminar» no se ofrece en la ficha de la cuenta propia', function () {
    Livewire::actingAs($this->unico)
        ->test(EditUser::class, ['record' => $this->unico->getRouteKey()])
        ->assertActionHidden('delete');
});

it('un administrador sí elimina a otro desde su ficha cuando no es el último', function () {
    $otro = User::factory()->create();
    $otro->assignRole(Roles::ADMINISTRADOR);

    Livewire::actingAs($this->unico)
        ->test(EditUser::class, ['record' => $otro->getRouteKey()])
        ->assertActionVisible('delete')
        ->callAction('delete');

    expect(User::query()->whereKey($otro->getKey())->exists())->toBeFalse()
        ->and(User::query()->whereKey($this->unico->getKey())->exists())->toBeTrue();
});

it('el único administrador no se borra a sí mismo con el borrado masivo: se rechaza y se le avisa', function () {
    Livewire::actingAs($this->unico)
        ->test(ListUsers::class)
        ->callTableBulkAction('delete', [$this->unico])
        ->assertNotified('No se pudo eliminar');

    expect(User::query()->whereKey($this->unico->getKey())->exists())->toBeTrue()
        ->and($this->unico->fresh()->hasRole(Roles::ADMINISTRADOR))->toBeTrue();
});

it('el borrado masivo tampoco deja a un administrador borrar su propia cuenta habiendo otro', function () {
    $otro = User::factory()->create();
    $otro->assignRole(Roles::ADMINISTRADOR);

    Livewire::actingAs($otro)
        ->test(ListUsers::class)
        ->callTableBulkAction('delete', [$otro]);

    expect(User::query()->whereKey($otro->getKey())->exists())->toBeTrue();
});

it('el borrado masivo de todos los administradores deja siempre uno, aunque la policy los autorice de a uno', function () {
    $segundo = User::factory()->create();
    $segundo->assignRole(Roles::ADMINISTRADOR);

    // Un encargado con permiso de borrar: a él SÍ se le consulta la policy, que
    // mira cada cuenta por separado y a las dos les ve «todavía queda la otra».
    $rol = Role::create(['name' => 'encargado_de_personal', 'guard_name' => 'web']);

    foreach (['view_any_user', 'delete_user', 'delete_any_user'] as $permiso) {
        $rol->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    }

    $encargado = User::factory()->create();
    $encargado->assignRole($rol);

    Livewire::actingAs($encargado)
        ->test(ListUsers::class)
        ->callTableBulkAction('delete', [$this->unico, $segundo]);

    expect(User::role(Roles::ADMINISTRADOR)->count())->toBe(1);
});

it('el único administrador no se quita el rol desde su ficha: el formulario lo rechaza', function () {
    Livewire::actingAs($this->unico)
        ->test(EditUser::class, ['record' => $this->unico->getRouteKey()])
        ->fillForm([
            'name' => $this->unico->name,
            'email' => $this->unico->email,
            'roles' => [($this->idDeRol)(Roles::OPERADOR)],
        ])
        ->call('save')
        ->assertHasFormErrors(['roles']);

    expect($this->unico->fresh()->hasRole(Roles::ADMINISTRADOR))->toBeTrue();
});

it('guardar una ficha toma el candado de los administradores', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);

    $consultas = [];
    DB::listen(function ($consulta) use (&$consultas): void {
        $consultas[] = strtolower((string) $consulta->sql);
    });

    Livewire::actingAs($this->unico)
        ->test(EditUser::class, ['record' => $cuenta->getRouteKey()])
        ->fillForm([
            'name' => $cuenta->name,
            'email' => $cuenta->email,
            'roles' => [($this->idDeRol)(Roles::SUPERVISOR)],
        ])
        ->call('save')
        ->assertHasNoFormErrors();

    expect(collect($consultas)->contains(fn (string $sql): bool => str_contains($sql, 'for update')))
        ->toBeTrue('guardar la ficha no bloqueó las filas de los administradores');

    expect($cuenta->fresh()->getRoleNames()->all())->toBe([Roles::SUPERVISOR]);
});

it('el guardián deshace cualquier operación que deje al sistema sin administradores', function () {
    expect(fn () => UltimoAdministrador::protegiendo(fn () => $this->unico->removeRole(Roles::ADMINISTRADOR)))
        ->toThrow(CuentaProtegida::class);

    expect($this->unico->fresh()->hasRole(Roles::ADMINISTRADOR))->toBeTrue();
});

it('el guardián deja pasar la operación cuando queda otro administrador', function () {
    $otro = User::factory()->create();
    $otro->assignRole(Roles::ADMINISTRADOR);

    UltimoAdministrador::protegiendo(fn () => $otro->removeRole(Roles::ADMINISTRADOR));

    expect($otro->fresh()->hasRole(Roles::ADMINISTRADOR))->toBeFalse()
        ->and(UltimoAdministrador::administradoresBajoCandado())->toBe([(int) $this->unico->getKey()]);
});

it('el mensaje dice qué hacer y no nombra a nadie', function () {
    expect(CuentaProtegida::ultimoAdministrador()->getMessage())->toContain('administrador')
        ->and(CuentaProtegida::cuentaPropia()->getMessage())->toContain('propia cuenta');
});
```

Crear `tests/Feature/UltimoAdministradorConcurrenciaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Roles;
use Illuminate\Process\Pool;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Process;
use Illuminate\Support\Str;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

/**
 * Concurrencia REAL sobre «siempre queda un administrador».
 *
 * Ocho administradores y ocho procesos de PHP, cada uno con su conexión, que a
 * la vez borran (o le quitan el rol a) SU cuenta. Una comprobación sin candado
 * deja pasar a varios «porque todavía quedan otros» y el sistema termina con
 * cero. Con el candado de fila se atienden de a uno: pasan siete y el octavo
 * se rechaza.
 *
 * Sin `RefreshDatabase` a propósito, como `IncidenteFolioConcurrenciaTest`:
 * cada proceso tiene que ver comiteado lo de los demás. El test deja la base
 * como la encontró en el `finally`: aparta los administradores que hubiera y
 * los devuelve, y borra lo que creó.
 */
const ADMINISTRADORES_EN_CARRERA = 8;

it('con todos los administradores saliendo a la vez, queda exactamente uno', function (string $operacion) {
    $maximos = collect(['users', 'activity_log'])
        ->mapWithKeys(fn (string $tabla): array => [$tabla => (int) DB::table($tabla)->max('id')]);

    $rolExistia = Role::query()->where('name', Roles::ADMINISTRADOR)->where('guard_name', 'web')->exists();
    $rol = Role::findOrCreate(Roles::ADMINISTRADOR, 'web');

    // Los administradores que ya hubiera en la base compartida se apartan
    // mientras dura la carrera: si no, «el último» no sería ninguno de los ocho.
    $apartados = DB::table('model_has_roles')->where('role_id', $rol->getKey())->get()
        ->map(fn (object $fila): array => (array) $fila)
        ->all();
    DB::table('model_has_roles')->where('role_id', $rol->getKey())->delete();
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    $script = tempnam(sys_get_temp_dir(), 'ultimo_administrador_');
    $basePath = base_path();

    file_put_contents($script, <<<PHP
        <?php

        require '{$basePath}/vendor/autoload.php';

        \$app = require '{$basePath}/bootstrap/app.php';
        \$app->make(Illuminate\Contracts\Console\Kernel::class)->bootstrap();

        try {
            \$cuenta = App\Models\User::findOrFail((int) \$argv[1]);

            if (\$argv[2] === 'borrar') {
                \$cuenta->delete();
            } else {
                App\Support\UltimoAdministrador::protegiendo(
                    fn () => \$cuenta->removeRole(App\Support\Roles::ADMINISTRADOR),
                );
            }

            fwrite(STDOUT, 'OK');
            exit(0);
        } catch (\Throwable \$e) {
            fwrite(STDOUT, 'ERROR:'.get_class(\$e).':'.\$e->getMessage());
            exit(1);
        }
        PHP);

    try {
        $cuentas = collect(range(1, ADMINISTRADORES_EN_CARRERA))->map(function () {
            $cuenta = User::factory()->create();
            $cuenta->assignRole(Roles::ADMINISTRADOR);

            return $cuenta;
        });

        $resultados = Process::pool(function (Pool $pool) use ($script, $cuentas, $operacion): void {
            foreach ($cuentas as $cuenta) {
                $pool->as((string) $cuenta->getKey())
                    ->path(base_path())
                    // Hereda la BD del test padre, igual que el test del folio.
                    ->env(['DB_DATABASE' => (string) config('database.connections.mariadb.database')])
                    ->timeout(60)
                    ->command(['php', $script, (string) $cuenta->getKey(), $operacion]);
            }
        })->run();

        $salidas = $resultados->collect()->map(fn ($resultado) => trim($resultado->output()));
        $exitosas = $salidas->filter(fn (string $salida): bool => $salida === 'OK');
        $rechazadas = $salidas->reject(fn (string $salida): bool => $salida === 'OK');

        $quedan = (int) DB::table('model_has_roles')
            ->where('role_id', $rol->getKey())
            ->whereIn('model_id', $cuentas->map->getKey()->all())
            ->count();

        expect($quedan)->toBe(1, "Quedaron {$quedan} administradores. Salidas:\n".$salidas->implode("\n"))
            ->and($exitosas)->toHaveCount(ADMINISTRADORES_EN_CARRERA - 1)
            ->and($rechazadas)->toHaveCount(1)
            ->and(Str::contains((string) $rechazadas->first(), 'CuentaProtegida'))->toBeTrue(
                'El rechazo no vino del candado: '.$rechazadas->first(),
            );
    } finally {
        @unlink($script);

        $usuarios = DB::table('users')->where('id', '>', $maximos['users'])->pluck('id');

        DB::table('activity_log')->where('id', '>', $maximos['activity_log'])->delete();
        DB::table('notifications')->where('notifiable_type', User::class)->whereIn('notifiable_id', $usuarios)->delete();
        DB::table('model_has_roles')->where('model_type', User::class)->whereIn('model_id', $usuarios)->delete();
        DB::table('model_has_permissions')->where('model_type', User::class)->whereIn('model_id', $usuarios)->delete();
        DB::table('users')->whereIn('id', $usuarios)->delete();

        if ($apartados !== []) {
            DB::table('model_has_roles')->insert($apartados);
        }

        // Por la tabla y no por el modelo: `RoleObserver` no deja borrar este
        // rol, y acá sólo se retira el que creó el propio test.
        if (! $rolExistia) {
            DB::table('roles')->where('id', $rol->getKey())->delete();
        }

        app(PermissionRegistrar::class)->forgetCachedPermissions();
    }
})->with(['borrar', 'quitar-rol'])->group('concurrencia');
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" candados-pendientes 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/UltimoAdministradorProtegidoTest.php'
bash "$S/verificar.sh" candados-pendientes 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia tests/Feature/UltimoAdministradorConcurrenciaTest.php'
```

Esperado: el primero falla (`Class "App\Exceptions\CuentaProtegida" not found` y los borrados que hoy pasan); el segundo falla (con `borrar` quedan cero administradores). `verificar.sh` sale 0 en los dos.

**Paso 3 — crear `app/Exceptions/CuentaProtegida.php`:**

```php
<?php

declare(strict_types=1);

namespace App\Exceptions;

use DomainException;

/**
 * Una cuenta que no se puede borrar ni dejar sin el rol de administración.
 *
 * `UserPolicy` ya prohíbe las dos cosas, pero al rol `administrador` nunca se
 * le consulta la policy: el `Gate::before` de Shield lo deja pasar antes. Esta
 * excepción sale del modelo (`User::delete()`) y de `UltimoAdministrador`, que
 * es donde ese atajo no llega. Mismo criterio que `RolProtegidoInvalido`.
 *
 * Los mensajes se muestran tal cual en el panel: dicen qué pasó y qué hacer, y
 * no nombran a ninguna persona.
 */
class CuentaProtegida extends DomainException
{
    public static function ultimoAdministrador(): self
    {
        return new self('El sistema no puede quedar sin ningún administrador. Dale antes el rol a otra cuenta.');
    }

    public static function cuentaPropia(): self
    {
        return new self('Nadie elimina su propia cuenta. Pídeselo a otro administrador.');
    }
}
```

**Paso 4 — crear `app/Support/UltimoAdministrador.php`:**

```php
<?php

declare(strict_types=1);

namespace App\Support;

use App\Exceptions\CuentaProtegida;
use App\Models\User;
use Closure;
use Illuminate\Support\Facades\DB;
use Spatie\Permission\Models\Role;

/**
 * La invariante «siempre queda al menos un administrador», con candado.
 *
 * `UserPolicy::esElUltimoAdministrador()` es una lectura suelta: dos peticiones
 * a la vez la pasan las dos («todavía queda el otro») y el sistema termina sin
 * nadie que reparta permisos. Acá la lectura se hace con `lockForUpdate`:
 *
 *  1. la fila del rol `administrador` hace de turno: quien llega segundo espera
 *     a que el primero confirme o deshaga;
 *  2. las filas del pivote de ese rol y las cuentas se leen también con
 *     candado, así que la lista es la del momento y no la de una foto anterior
 *     de la transacción.
 *
 * Todo esto sólo tiene sentido DENTRO de una transacción: sin ella el candado
 * se suelta al terminar cada consulta.
 */
final class UltimoAdministrador
{
    /**
     * Corre la operación con el candado tomado y la deshace si deja al sistema
     * sin administradores.
     *
     * @template TResultado
     *
     * @param  Closure(): TResultado  $operacion
     * @return TResultado
     */
    public static function protegiendo(Closure $operacion): mixed
    {
        return DB::transaction(function () use ($operacion): mixed {
            $antes = self::administradoresBajoCandado();

            $resultado = $operacion();

            if ($antes !== [] && self::administradoresBajoCandado() === []) {
                throw CuentaProtegida::ultimoAdministrador();
            }

            return $resultado;
        });
    }

    /**
     * Los ids de las cuentas administradoras, leídos con candado.
     *
     * @return list<int>
     */
    public static function administradoresBajoCandado(): array
    {
        $rol = Role::query()
            ->where('name', Roles::ADMINISTRADOR)
            ->where('guard_name', 'web')
            ->lockForUpdate()
            ->first();

        if ($rol === null) {
            return [];
        }

        $conElRol = DB::table('model_has_roles')
            ->where('role_id', $rol->getKey())
            ->where('model_type', (new User)->getMorphClass())
            ->lockForUpdate()
            ->pluck('model_id')
            ->all();

        // Sólo las que existen: una fila de pivote huérfana no administra nada.
        $ids = User::query()
            ->whereKey($conElRol)
            ->lockForUpdate()
            ->orderBy('id')
            ->pluck('id')
            ->all();

        return array_values(array_map(static fn (mixed $id): int => (int) $id, $ids));
    }
}
```

**Paso 5 — `app/Models/User.php`:** agregar `use App\Exceptions\CuentaProtegida;` y `use App\Support\UltimoAdministrador;` junto a los demás `use`, y el método `delete()` justo después de `booted()`:

```php
    /**
     * Borrar una cuenta, con los dos candados que la policy no alcanza a
     * ponerle a un administrador (el `Gate::before` de Shield lo deja pasar
     * antes de consultarla): nadie borra su propia cuenta con la sesión
     * abierta, y nunca se borra al último administrador.
     *
     * Va en el modelo, como `RoleObserver`: lo cumplen «Eliminar», el borrado
     * masivo, un comando y tinker. La comprobación corre dentro de una
     * transacción con las filas de los administradores bloqueadas, así que dos
     * borrados a la vez no pasan los dos (`UltimoAdministrador`).
     *
     * No lo ve un borrado por consulta (`User::where(...)->delete()`), que no
     * instancia el modelo: el sistema no tiene ninguno.
     */
    public function delete(): ?bool
    {
        if (! $this->exists) {
            return parent::delete();
        }

        $quien = auth()->user();

        if ($quien instanceof self && $quien->is($this)) {
            throw CuentaProtegida::cuentaPropia();
        }

        return DB::transaction(function (): ?bool {
            if (UltimoAdministrador::administradoresBajoCandado() === [(int) $this->getKey()]) {
                throw CuentaProtegida::ultimoAdministrador();
            }

            return parent::delete();
        });
    }
```

(`Illuminate\Support\Facades\DB` ya está importada en el archivo.)

**Paso 6 — `app/Filament/Resources/UserResource/Pages/EditUser.php`, archivo completo:**

```php
<?php

namespace App\Filament\Resources\UserResource\Pages;

use App\Exceptions\CuentaProtegida;
use App\Filament\Resources\UserResource;
use App\Models\User;
use App\Support\CorteDeAccesoPorCambioDeRoles;
use App\Support\UltimoAdministrador;
use Filament\Actions\DeleteAction;
use Filament\Notifications\Notification;
use Filament\Resources\Pages\EditRecord;
use Filament\Support\Exceptions\Halt;

class EditUser extends EditRecord
{
    protected static string $resource = UserResource::class;

    /**
     * Guardar corre en UNA transacción: el candado de los administradores se
     * toma en `beforeValidate()` y dura hasta que Filament confirma, así que la
     * regla del selector («no se le quita el rol al último administrador») se
     * evalúa con las filas bloqueadas y dos guardados a la vez no pasan los dos.
     */
    protected ?bool $hasDatabaseTransactions = true;

    /**
     * Los roles que la cuenta tenía justo antes de guardar. Se leen en
     * `beforeSave()` porque Filament sincroniza la relación `roles` DESPUÉS de
     * ese gancho y ANTES de `afterSave()` (`EditRecord::save()`).
     *
     * @var array<int, string>|null
     */
    private ?array $rolesAntesDeGuardar = null;

    /**
     * Las cuentas administradoras al empezar a guardar, leídas con candado.
     *
     * @var list<int>|null
     */
    private ?array $administradoresAntesDeGuardar = null;

    protected function getHeaderActions(): array
    {
        return [
            DeleteAction::make()
                // Nadie se elimina a sí mismo. A un administrador la policy no
                // se lo impide (el `Gate::before` de Shield lo deja pasar), así
                // que el botón se esconde acá y el modelo lo rechaza igual.
                ->hidden(fn (User $record): bool => $record->is(auth()->user()))
                ->using(function (User $record): bool {
                    try {
                        return (bool) $record->delete();
                    } catch (CuentaProtegida $excepcion) {
                        Notification::make()
                            ->danger()
                            ->title('No se pudo eliminar')
                            ->body($excepcion->getMessage())
                            ->send();

                        return false;
                    }
                }),
        ];
    }

    /**
     * Primera consulta de la transacción de `save()`: el candado.
     */
    protected function beforeValidate(): void
    {
        $this->administradoresAntesDeGuardar = UltimoAdministrador::administradoresBajoCandado();
    }

    protected function beforeSave(): void
    {
        $cuenta = $this->getRecord();

        $this->rolesAntesDeGuardar = $cuenta instanceof User
            ? $cuenta->roles()->pluck('name')->all()
            : null;
    }

    /**
     * Primero, la invariante: si había administradores y este guardado dejó al
     * sistema sin ninguno, se avisa y se deshace todo (`Halt` con rollback). La
     * regla del selector ya lo rechaza antes; esto es el cierre por si los ids
     * llegaron por otro lado.
     *
     * Después, si los roles cambiaron, se cierran las sesiones de la cuenta
     * editada (`CorteDeAccesoPorCambioDeRoles`). Si la cuenta es la de quien
     * guarda, la respuesta lo manda al ingreso: su sesión ya quedó antes del
     * corte y `CerrarSesionesRevocadas` la cierra en esa misma petición siguiente.
     */
    protected function afterSave(): void
    {
        if ($this->administradoresAntesDeGuardar !== null
            && $this->administradoresAntesDeGuardar !== []
            && UltimoAdministrador::administradoresBajoCandado() === []) {
            Notification::make()
                ->danger()
                ->title('No se guardó')
                ->body(CuentaProtegida::ultimoAdministrador()->getMessage())
                ->send();

            throw (new Halt)->rollBackDatabaseTransaction();
        }

        $cuenta = $this->getRecord();

        if (! $cuenta instanceof User || $this->rolesAntesDeGuardar === null) {
            return;
        }

        $cambiaron = app(CorteDeAccesoPorCambioDeRoles::class)->alCambiarRoles(
            $cuenta,
            $this->rolesAntesDeGuardar,
            $cuenta->roles()->pluck('name')->all(),
        );

        if ($cambiaron && $cuenta->is(auth()->user())) {
            $this->redirect(route('ingresar'));
        }
    }
}
```

API de Filament comprobada en `vendor/`: `CanCustomizeProcess::using()` (`vendor/filament/actions/src/Concerns/CanCustomizeProcess.php:11-24`), el `process()` de `DeleteAction` (`vendor/filament/actions/src/DeleteAction.php:51-60`: un `false` llama a `failure()` y no redirige), `Halt::rollBackDatabaseTransaction()` (`vendor/filament/support/src/Exceptions/Halt.php:11-16`) y los ganchos `beforeValidate`/`beforeSave`/`afterSave` dentro de la transacción (`EditRecord.php:171-205`).

**Paso 7 — `app/Policies/UserPolicy.php`:** en el docblock de la clase, reemplazar el párrafo que empieza en «La invariante «siempre queda al menos un administrador» vive acá una sola vez» por:

```php
 * La invariante «siempre queda al menos un administrador» se pregunta acá
 * (`esElUltimoAdministrador()`, que reusa la validación del selector de roles
 * de `UserResource`), pero quien la HACE CUMPLIR para todos -también para un
 * administrador, y también con dos peticiones a la vez- es el modelo:
 * `User::delete()` y `App\Support\UltimoAdministrador`, con candado de fila.
```

El código de la policy no cambia.

**Paso 8 — verde:**

```bash
bash "$S/verificar.sh" candados-pendientes 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/UltimoAdministradorProtegidoTest.php'
bash "$S/verificar.sh" candados-pendientes 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia tests/Feature/UltimoAdministradorConcurrenciaTest.php'
bash "$S/verificar.sh" candados-pendientes 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/UserResourceEliminacionTest.php tests/Feature/EscaladaDePrivilegiosUsuariosTest.php tests/Feature/CambioDeRolesCierraLaSesionTest.php tests/Feature/PatrulleroEsRolExcluyenteTest.php tests/Feature/RevocarDesdeElPanelTest.php tests/Feature/Strix/CuentasDemoTest.php tests/Feature/SeederSinCuentasDemoTest.php tests/Feature/PoliciesCubrenTodoTest.php'
bash "$S/verificar.sh" candados-pendientes 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Models/User.php app/Support/UltimoAdministrador.php app/Exceptions/CuentaProtegida.php app/Filament/Resources/UserResource/Pages/EditUser.php'
```

Esperado: los cuatro con `exit=0`. Si un test que YA existía borra a la única cuenta administradora, o una cuenta con la sesión abierta, por un motivo ajeno a esta regla, se le agrega un segundo administrador en su preparación (o se borra sin sesión) y se anota en `reporte.md`; el candado no se afloja.

**Paso 9 — commit:**

```bash
git add -- tests/Feature/UltimoAdministradorProtegidoTest.php tests/Feature/UltimoAdministradorConcurrenciaTest.php app/Exceptions/CuentaProtegida.php app/Support/UltimoAdministrador.php
git commit --only -- tests/Feature/UltimoAdministradorProtegidoTest.php tests/Feature/UltimoAdministradorConcurrenciaTest.php app/Exceptions/CuentaProtegida.php app/Support/UltimoAdministrador.php app/Models/User.php app/Filament/Resources/UserResource/Pages/EditUser.php app/Policies/UserPolicy.php -m "fix(usuarios): el último administrador no se borra ni pierde el rol, tampoco con dos peticiones a la vez"
```

**Aceptación:**

- El único administrador no se borra por `delete()`, por «Eliminar» ni por el borrado masivo; sigue existiendo y con su rol, y el panel avisa «No se pudo eliminar».
- Nadie borra su propia cuenta con la sesión abierta; la acción no se ofrece en la ficha propia.
- Quitar el rol al último administrador desde su ficha se rechaza con error en `roles`.
- Con ocho administradores saliendo a la vez (borrado o retiro del rol), queda exactamente uno.
- Una cuenta administradora que no es la última, y cualquier cuenta que no administra, se borran como antes.

## Tarea 3: las páginas del segundo factor declaran `no-store`

**Archivos:**

- Nuevo: `tests/Feature/PaginasDelSegundoFactorSinCacheTest.php`
- Modificar: `config/muni-mfa.php` (la lista `middleware`)
- Modificar: `tests/Feature/ConfiguracionDelSegundoFactorTest.php` (la lista esperada, que es exacta)

**Contrato:** `/verificar-mfa`, `/mfa/metodos` y `/mfa/respaldo` (y las rutas de passkey, que comparten la lista) llevan `SinCacheParaAutenticados` en su ruta. La cabecera deja de depender de que Livewire la ponga de rebote. Va ÚLTIMO en la lista: es el más interno y sólo escribe sobre la respuesta ya armada; `auth` corre antes, que es lo que necesita para saber si hay sesión.

**Paso 1 — el test, completo (crear `tests/Feature/PaginasDelSegundoFactorSinCacheTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\SinCacheParaAutenticados;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Route;
use Livewire\Features\SupportDisablingBackButtonCache\DisableBackButtonCacheMiddleware;
use Muni\Mfa\Support\MarcaDeVerificacion;

uses(RefreshDatabase::class);

/*
 * `/mfa/metodos` muestra el secreto de la aplicación autenticadora y los
 * códigos de recuperación; `/verificar-mfa`, el correo de quien entra. Ninguna
 * puede quedar en el disco del navegador ni volver con «Atrás».
 *
 * Hasta acá salían con `no-store` DE REBOTE: lo pone un middleware global de
 * Livewire cuando arranca un componente (ver PantallasAutenticadasSinCacheTest).
 * Eso es un detalle interno de un paquete, y la prueba en navegador lo vio
 * ausente en producción. La cabecera pasa a ser una decisión declarada del
 * sistema: estos casos apagan el middleware de Livewire y miden sólo lo propio.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('muni-mfa.enabled', true);
});

dataset('páginas del segundo factor', [
    'la pantalla del código' => ['mfa.verify', false],
    'los métodos de verificación' => ['mfa.metodos', true],
    'el respaldo de la cuenta nueva' => ['mfa.respaldo', true],
]);

it('la ruta declara el middleware de no guardar', function (string $ruta) {
    $pila = app('router')->gatherRouteMiddleware(Route::getRoutes()->getByName($ruta));

    expect($pila)->toContain(SinCacheParaAutenticados::class);
})->with('páginas del segundo factor');

it('responde con no-store aunque Livewire no lo ponga', function (string $ruta, bool $conElSegundoFactorPasado) {
    $cuenta = usuarioConRol(Roles::ADMINISTRADOR);

    $peticion = $this->withoutMiddleware(DisableBackButtonCacheMiddleware::class)->actingAs($cuenta);

    if ($conElSegundoFactorPasado) {
        $peticion = $peticion->withSession([MarcaDeVerificacion::CLAVE => (string) $cuenta->getKey()]);
    }

    $respuesta = $peticion->get(route($ruta))->assertOk();

    expect((string) $respuesta->headers->get('Cache-Control'))->toContain('no-store');
})->with('páginas del segundo factor');

it('las rutas de passkey comparten la lista y tampoco se guardan', function (string $ruta) {
    $pila = app('router')->gatherRouteMiddleware(Route::getRoutes()->getByName($ruta));

    expect($pila)->toContain(SinCacheParaAutenticados::class);
})->with(['mfa.passkey.options', 'mfa.passkey.register.options']);
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" candados-pendientes 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PaginasDelSegundoFactorSinCacheTest.php'
```

Esperado: fallan al menos los casos «la ruta declara el middleware» (la lista no lo lleva). `verificar.sh` sale 0.

**Paso 3 — `config/muni-mfa.php`:** agregar `use App\Http\Middleware\SinCacheParaAutenticados;` arriba (en orden alfabético, antes de `use App\Support\Csp\PoliticaDelPanel;`) y dejar la lista así:

```php
    'middleware' => [
        'web',
        'auth',
        'sesion.no.recordada',
        AddCspHeaders::class.':'.PoliticaDelPanel::class,
        // `no-store` DECLARADO en la primera carga de `/verificar-mfa`,
        // `/mfa/metodos` (el secreto del autenticador y los códigos de
        // recuperación) y `/mfa/respaldo`. Antes salía de rebote, por un
        // middleware interno de Livewire. Va último: escribe sobre la respuesta
        // ya armada y necesita que `auth` haya corrido. En las actualizaciones
        // de Livewire ya era persistente (AppServiceProvider).
        SinCacheParaAutenticados::class,
    ],
```

La clase y no el alias `sin-cache`: es la misma forma que usa la línea de la CSP y sobrevive a `config:cache`.

**Paso 4 — `tests/Feature/ConfiguracionDelSegundoFactorTest.php`:** el caso `'conserva los cinco valores propios de Seguridad'` fija la lista EXACTA (`:21-26`). Es un cambio de expectativa por el requisito: agregar `use App\Http\Middleware\SinCacheParaAutenticados;` y dejar la lista esperada así:

```php
        ->and(config('muni-mfa.middleware'))->toBe([
            'web',
            'auth',
            'sesion.no.recordada',
            AddCspHeaders::class.':'.PoliticaDelPanel::class,
            SinCacheParaAutenticados::class,
        ]);
```

**Paso 5 — verde:**

```bash
bash "$S/verificar.sh" candados-pendientes 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PaginasDelSegundoFactorSinCacheTest.php'
bash "$S/verificar.sh" candados-pendientes 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PantallasAutenticadasSinCacheTest.php tests/Feature/SinCacheParaAutenticadosTest.php tests/Feature/MfaMetodosProtegidosTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/MfaRespaldoCuentaNuevaTest.php tests/Feature/ConfiguracionDelSegundoFactorTest.php tests/Feature/PantallaDelSegundoFactorConLaPoliticaDelPanelTest.php tests/Feature/GateMfaLivewireTest.php tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/ConfiguracionDeProduccionTest.php'
bash "$S/verificar.sh" candados-pendientes 3 'php -l config/muni-mfa.php'
```

Esperado: los tres con `exit=0`.

**Paso 6 — commit:**

```bash
git add -- tests/Feature/PaginasDelSegundoFactorSinCacheTest.php
git commit --only -- tests/Feature/PaginasDelSegundoFactorSinCacheTest.php config/muni-mfa.php tests/Feature/ConfiguracionDelSegundoFactorTest.php -m "fix(mfa): las páginas del segundo factor declaran no-store en su primera carga"
```

**Aceptación:**

- Las tres páginas responden 200 con `Cache-Control` que contiene `no-store` con el middleware de Livewire apagado.
- La pila de las tres rutas (y de las de passkey) contiene `SinCacheParaAutenticados`.
- La CSP del panel, la sesión no recordada y los candados existentes del segundo factor siguen en verde.

## Tarea 4: quien no entra al panel y pide `/admin` va a su inicio, no a un 403

**Archivos:**

- Nuevo: `tests/Feature/VolverAlSistemaSinPanelTest.php`
- Nuevo: `app/Http/Middleware/EntradaAlPanel.php`
- Modificar: `app/Providers/Filament/AdminPanelProvider.php` (el `use` y la primera entrada de `authMiddleware`)

**Contrato:**

- `GET /admin` exacto (la portada del panel), de navegación (ni JSON ni Livewire), con sesión y sin acceso al panel: redirección a `User::homePath()`.
- Todo lo demás queda igual: cualquier otra ruta del panel, cualquier otro método y las peticiones JSON o de Livewire siguen en 403; sin sesión, al ingreso; quien entra al panel no se desvía.
- Nunca redirige a una ruta del propio panel (si `homePath()` devolviera `/admin…`, se deja el 403).

**Paso 1 — el test, completo (crear `tests/Feature/VolverAlSistemaSinPanelTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

/*
 * «Volver al sistema», en la página de métodos de verificación del paquete
 * laravel-muni-mfa, apunta siempre a `/admin`. Quien no entra al panel -el
 * patrullero, que sí puede registrar su passkey- terminaba en un 403 sin
 * salida. El paquete 1.25.2 no deja cambiar ese enlace, así que la portada del
 * panel manda a esa persona a SU inicio.
 *
 * Sólo la portada y sólo una navegación: más adentro, y en cualquier petición
 * que no sea abrir la página, el 403 sigue siendo la respuesta.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
});

it('un patrullero que pide la portada del panel va a su pantalla', function () {
    $this->actingAs(usuarioConRol(Roles::PATRULLERO))
        ->get('/admin')
        ->assertRedirect(User::INICIO_DEL_PATRULLERO);
});

it('una cuenta sin roles va a la portada pública', function () {
    $this->actingAs(User::factory()->create())
        ->get('/admin')
        ->assertRedirect('/');
});

it('más adentro del panel el 403 sigue igual', function () {
    $this->actingAs(usuarioConRol(Roles::PATRULLERO))
        ->get('/admin/users')
        ->assertForbidden();
});

it('una petición que no es abrir la página sigue en 403', function () {
    $patrullero = usuarioConRol(Roles::PATRULLERO);

    $this->actingAs($patrullero)->getJson('/admin')->assertForbidden();
    $this->actingAs($patrullero)->withHeader('X-Livewire', 'true')->get('/admin')->assertForbidden();
});

it('quien entra al panel no se desvía', function (string $rol) {
    $this->actingAs(usuarioConRol($rol))->get('/admin')->assertOk();
})->with([Roles::OPERADOR, Roles::JEFATURA, Roles::ADMINISTRADOR]);

it('sin sesión se sigue yendo al ingreso del panel', function () {
    $this->get('/admin')->assertRedirect('/admin/login');
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" candados-pendientes 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/VolverAlSistemaSinPanelTest.php'
```

Esperado: fallan los dos primeros casos (hoy 403). `verificar.sh` sale 0.

**Paso 3 — crear `app/Http/Middleware/EntradaAlPanel.php`:**

```php
<?php

declare(strict_types=1);

namespace App\Http\Middleware;

use App\Models\User;
use Filament\Facades\Filament;
use Filament\Http\Middleware\Authenticate;
use Illuminate\Http\Exceptions\HttpResponseException;
use Illuminate\Http\Request;
use Symfony\Component\HttpKernel\Exception\HttpException;

/**
 * La autenticación del panel, con una salida para quien no entra.
 *
 * El `Authenticate` de Filament responde 403 a toda cuenta que no pasa
 * `canAccessPanel()`. Eso está bien en cualquier pantalla del panel, pero la
 * PORTADA (`/admin`) es a donde manda «Volver al sistema» de la página de
 * métodos de verificación de laravel-muni-mfa (`Filament::getUrl()`, sin
 * gancho para cambiarlo en 1.25.2): un patrullero que fue a registrar su
 * passkey quedaba frente a un 403.
 *
 * Acá, y sólo ahí, se le manda a su inicio (`User::homePath()`), igual que
 * hace `DestinoTrasIngresar` al entrar. Nada más cambia:
 *  - sólo `GET` de navegación a la portada exacta; el resto del panel, los
 *    otros métodos y las peticiones JSON o de Livewire siguen en 403;
 *  - el destino lo calcula el servidor, nunca viene de la petición;
 *  - jamás se redirige a una ruta del propio panel (sería un bucle).
 */
class EntradaAlPanel extends Authenticate
{
    /**
     * @param  Request  $request
     * @param  array<string>  $guards
     */
    protected function authenticate($request, array $guards): void
    {
        try {
            parent::authenticate($request, $guards);
        } catch (HttpException $excepcion) {
            $inicio = $excepcion->getStatusCode() === 403 ? $this->inicioDeQuienNoEntra($request) : null;

            if ($inicio === null) {
                throw $excepcion;
            }

            throw new HttpResponseException(redirect($inicio));
        }
    }

    private function inicioDeQuienNoEntra(Request $request): ?string
    {
        if (! $request->isMethod('GET') || $request->expectsJson() || $request->hasHeader('X-Livewire')) {
            return null;
        }

        $portada = trim(Filament::getCurrentOrDefaultPanel()->getPath(), '/');

        if (trim($request->path(), '/') !== $portada) {
            return null;
        }

        $usuario = Filament::auth()->user();

        if (! $usuario instanceof User) {
            return null;
        }

        $inicio = $usuario->homePath();

        // `homePath()` sólo devuelve el panel a quien SÍ entra. Si eso cambiara,
        // se prefiere el 403 de siempre a un bucle de redirecciones.
        if ($inicio === '/'.$portada || str_starts_with($inicio, '/'.$portada.'/')) {
            return null;
        }

        return $inicio;
    }
}
```

**Paso 4 — `app/Providers/Filament/AdminPanelProvider.php`:** reemplazar `use Filament\Http\Middleware\Authenticate;` por `use App\Http\Middleware\EntradaAlPanel;` (en su lugar alfabético entre los `use App\…`) y, en `->authMiddleware([...])`, la entrada `Authenticate::class,` por:

```php
                // El `Authenticate` de Filament, más una salida: quien no entra
                // al panel y pide la portada va a su inicio (ver la clase).
                EntradaAlPanel::class,
```

El resto de la lista (`'sesion.no.recordada'`, `'mfa'`) y su orden no cambian. Si `Authenticate` se usa en otro punto del archivo, ese uso se deja con su `use`.

**Paso 5 — verde:**

```bash
bash "$S/verificar.sh" candados-pendientes 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/VolverAlSistemaSinPanelTest.php'
bash "$S/verificar.sh" candados-pendientes 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AccesoPanelesTest.php tests/Feature/AccesoRecursosTest.php tests/Feature/Consola/AterrizajePorRolTest.php tests/Feature/PantallaDelPatrulleroEnLaWebTest.php tests/Feature/PatrulleroAterrizaFueraDeTerrenoTest.php tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/CambioDeRolesCierraLaSesionTest.php tests/Feature/PantallasAutenticadasSinCacheTest.php tests/Feature/GateMfaLivewireTest.php tests/Feature/ConfiguracionDeProduccionTest.php tests/Feature/Sitio/RedirectPorRolAlIngresarTest.php'
bash "$S/verificar.sh" candados-pendientes 4 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Middleware/EntradaAlPanel.php app/Providers/Filament/AdminPanelProvider.php'
```

Esperado: los tres con `exit=0`.

**Paso 6 — commit:**

```bash
git add -- tests/Feature/VolverAlSistemaSinPanelTest.php app/Http/Middleware/EntradaAlPanel.php
git commit --only -- tests/Feature/VolverAlSistemaSinPanelTest.php app/Http/Middleware/EntradaAlPanel.php app/Providers/Filament/AdminPanelProvider.php -m "fix(panel): quien no entra al panel y pide su portada va a su inicio en vez de un 403"
```

**Aceptación:**

- Patrullero → `/app-de-terreno`; cuenta sin roles → `/`; ambos desde `GET /admin`.
- `/admin/users`, `getJson('/admin')` y una petición con `X-Livewire` siguen en 403.
- Operador, jefatura y administrador reciben 200 en `/admin`; sin sesión, `/admin/login`.

## Tarea 5: la barra de la sala enlaza «Métodos de verificación» y la sala no pide la demostración donde no existe

**Archivos:**

- Nuevo: `resources/js/consola/components/sala/BarraDeSala.metodos.test.tsx`
- Nuevo: `resources/js/consola/pages/Sala.sinDemostracion.test.tsx`
- Nuevo: `tests/Feature/Consola/DemostracionAnunciadaTest.php`
- Modificar: `resources/js/consola/components/sala/BarraDeSala.tsx`
- Modificar: `resources/js/consola/pages/Sala.tsx` (una línea)
- Modificar: `resources/js/consola/types/inertia.d.ts` (un campo)
- Modificar: `app/Http/Middleware/HandleInertiaRequests.php`
- Modificar: `app/Support/Demo/EntornoDeDemo.php`
- Modificar: `app/Http/Controllers/Consola/DemostracionController.php` (una línea)

**Contrato:**

- `BarraDeSala` muestra siempre (la sala exige sesión) un `<a>` «Métodos de verificación» con `href` de Ziggy (`mfa.metodos`), en otra pestaña (`target="_blank"`, `rel="noopener noreferrer"`), con nombre accesible «Métodos de verificación (se abre en otra pestaña)», el mismo foco visible y la misma altura mínima (32 px, sobre el mínimo de 24 de WCAG 2.5.8) que «Escritorio» y «Panel», y los mismos colores (`text-atenuado` → `text-texto`, ya medidos en esa barra). En el teléfono queda dentro de «Más». Es `<a>` y no `<Link>`: la página es Blade + Livewire.
- `EntornoDeDemo::ROLES_QUE_PRESENTAN` y `EntornoDeDemo::ofreceA(User $usuario): bool` (doble llave Y rol): una sola fuente para el controlador y para la prop.
- Prop compartida `app.demostracion` (booleano): `EntornoDeDemo::ofreceA()` de quien tiene la sesión; `false` en el muro y sin sesión.
- `Sala` monta el modo demostración con `activo: !enUnMarco && app.demostracion !== false`. Ausente (un doble de pruebas viejo) se comporta como antes.

**Paso 1 — los tests, completos.**

Crear `resources/js/consola/components/sala/BarraDeSala.metodos.test.tsx`:

```tsx
import { fireEvent, render, screen, within } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import { BarraDeSala } from './BarraDeSala';

/*
 * «Métodos de verificación» en la barra de la sala.
 *
 * El enlace vivía sólo en `Marco`, y la sala no usa `Marco`: quien aterriza en
 * `/consola/sala` (operador y supervisor) tenía que pasar por «Escritorio»
 * para registrar su passkey. Va en la barra, en otra pestaña como «Panel»:
 * salir de la sala corta Reverb, la sirena y los recordatorios.
 */
const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}` }));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));

const permisos = vi.hoisted(() => ({ lista: [] as string[] }));
vi.mock('@/consola/lib/permisos', () => ({ usePermiso: (nombre: string) => permisos.lista.includes(nombre) }));

const GENERADO = '2026-09-26T14:32:05-03:00';
const NOMBRE = 'Métodos de verificación (se abre en otra pestaña)';

beforeEach(() => {
    permisos.lista = [];
    restablecerParaPruebas();
    despachar({ tipo: 'sala/cargar', sala: { incidentes: [], patrullas: [], umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 }, centro: { lat: 0, lng: 0 }, generado_en: GENERADO, umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} } });
    despachar({ tipo: 'tick', ahora: Date.parse(GENERADO) + 4_000 });
});

afterEach(() => vi.unstubAllGlobals());

const barra = () => render(<BarraDeSala alPantallaCompleta={() => {}} alAyuda={() => {}} />);

describe('BarraDeSala — métodos de verificación', () => {
    it('enlaza la página con la dirección de Ziggy, en otra pestaña y avisándolo', () => {
        barra();

        const enlace = screen.getByRole('link', { name: NOMBRE });

        // La dirección sale de Ziggy (mfa.metodos), nunca escrita a mano.
        expect(enlace.getAttribute('href')).toBe('/mfa.metodos');
        expect(enlace.tagName).toBe('A');
        expect(enlace.getAttribute('target')).toBe('_blank');
        expect(enlace.getAttribute('rel')).toContain('noopener');
        // El texto visible está contenido en el nombre accesible (2.5.3).
        expect(within(enlace).getByText('Métodos de verificación')).not.toBeNull();
    });

    it('tiene foco visible y el área mínima de sus vecinos', () => {
        barra();

        const clases = screen.getByRole('link', { name: NOMBRE }).className.split(/\s+/);

        expect(clases).toContain('focus-visible:outline-2');
        expect(clases).toContain('focus-visible:outline-offset-2');
        expect(clases).toContain('focus-visible:outline-foco');
        expect(clases).toContain('min-h-[32px]');
        // Los mismos colores que «Escritorio», ya medidos en esta barra.
        expect(clases).toContain('text-atenuado');
        expect(screen.getByRole('link', { name: 'Escritorio' }).className.split(/\s+/)).toContain('text-atenuado');
    });

    it('no depende del acceso al panel', () => {
        barra();

        expect(screen.queryByRole('link', { name: /panel de administración/i })).toBeNull();
        expect(screen.getByRole('link', { name: NOMBRE })).not.toBeNull();
    });

    it('va después de «Escritorio» y de «Panel», y antes de «Pantalla completa»', () => {
        permisos.lista = ['access_panel_admin'];
        barra();

        const sigue = (a: Element, b: Element) => Boolean(a.compareDocumentPosition(b) & Node.DOCUMENT_POSITION_FOLLOWING);
        const enlace = screen.getByRole('link', { name: NOMBRE });

        expect(sigue(screen.getByRole('link', { name: 'Escritorio' }), enlace)).toBe(true);
        expect(sigue(screen.getByRole('link', { name: /panel de administración/i }), enlace)).toBe(true);
        expect(sigue(enlace, screen.getByRole('button', { name: 'Pantalla completa' }))).toBe(true);
    });

    it('en el teléfono vive dentro de «Más»', () => {
        vi.stubGlobal('matchMedia', (consulta: string) => ({ matches: consulta.includes('max-width'), media: consulta, addEventListener: () => {}, removeEventListener: () => {} }));
        barra();

        expect(screen.queryByRole('link', { name: NOMBRE })).toBeNull();

        const mas = screen.getByRole('button', { name: /^más/i });
        fireEvent.click(mas);
        const menu = document.getElementById(mas.getAttribute('aria-controls') ?? '') as HTMLElement;

        expect(menu.contains(screen.getByRole('link', { name: NOMBRE }))).toBe(true);
    });
});
```

Crear `resources/js/consola/pages/Sala.sinDemostracion.test.tsx`:

```tsx
import type { ReactNode } from 'react';
import { render } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { restablecerParaPruebas } from '@/consola/sala/store';
import Sala from './Sala';

/*
 * La sala preguntaba por el modo demostración en cada carga, y fuera de la
 * demostración el servidor responde 404 (o 403 sin rol): un error en la
 * consola del navegador de cada operador, en cada turno. El servidor ya sabe
 * si hay demostración para esa persona y lo dice en `app.demostracion`; con
 * `false` la sala no monta el reproductor y no pide nada.
 */
const pagina = vi.hoisted(() => ({ app: { nombre: 'Seguridad' } as { nombre: string; demostracion?: boolean } }));
vi.mock('@inertiajs/react', () => ({ Head: () => null, Link: (p: { children: unknown }) => <a>{String(p.children)}</a>, usePage: () => ({ props: { app: pagina.app, auth: { usuario: { id: 1, nombre: 'Ana', permisos: [] } } } }) }));
const { rutaFalsa, marco } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}`, marco: { dentro: false } }));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));
vi.mock('@/consola/lib/marco', () => ({ estaEnUnMarco: () => marco.dentro }));
vi.mock('@/consola/sala/useSalaEnVivo', () => ({ useSalaEnVivo: () => {} }));
vi.mock('@/consola/sala/useMapaEnOtraVentana', () => ({ useMapaEnOtraVentana: () => ({ abierta: false, ocultoAqui: false, abrir: vi.fn(), ocultarAqui: vi.fn(), mostrarAqui: vi.fn() }) }));
vi.mock('@/consola/components/sala/MapaVivo', () => ({ MapaVivo: ({ barra }: { barra?: ReactNode }) => <section aria-label="Mapa">{barra}</section> }));
vi.mock('@/consola/components/sala/FichaDeIncidente', () => ({ FichaDeIncidente: () => null }));
vi.mock('@/consola/components/sala/ResaltadoDeDemostracion', () => ({ ResaltadoDeDemostracion: () => null }));

// El gancho real se prueba en ModoDemostracion.test.tsx (con `activo: false`
// no pide el estado). Acá se mide con qué opciones lo monta la sala.
const demo = vi.hoisted(() => ({ opciones: [] as Array<{ activo?: boolean } | undefined> }));
vi.mock('@/consola/components/sala/ModoDemostracion', () => ({
    useModoDemostracion: (opciones?: { activo?: boolean }) => {
        demo.opciones.push(opciones);

        return { estado: null, reproduccion: { paso: null, reproduciendo: false, ocupado: false, error: null }, aviso: null, guiado: true, setGuiado: () => {}, reproductor: {}, detener: async () => {}, panelRef: { current: null } };
    },
    BotonDeDemostracion: () => null,
    PanelDeDemostracion: () => null,
}));

const SALA = { incidentes: [], patrullas: [], umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 }, centro: { lat: 0, lng: 0 }, generado_en: 'x', umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} };

const activoAlMontar = () => demo.opciones[demo.opciones.length - 1]?.activo;

describe('Sala — el modo demostración sólo se monta donde existe', () => {
    afterEach(() => {
        restablecerParaPruebas();
        demo.opciones.length = 0;
        marco.dentro = false;
        pagina.app = { nombre: 'Seguridad' };
    });

    it('con `app.demostracion` en false no monta el reproductor: no se pide nada al servidor', () => {
        pagina.app = { nombre: 'Seguridad', demostracion: false };
        render(<Sala sala={SALA} />);

        expect(activoAlMontar()).toBe(false);
    });

    it('con `app.demostracion` en true lo monta', () => {
        pagina.app = { nombre: 'Seguridad', demostracion: true };
        render(<Sala sala={SALA} />);

        expect(activoAlMontar()).toBe(true);
    });

    it('dentro de un marco la vista de demostración manda: no lo monta aunque exista', () => {
        marco.dentro = true;
        pagina.app = { nombre: 'Seguridad', demostracion: true };
        render(<Sala sala={SALA} />);

        expect(activoAlMontar()).toBe(false);
    });

    it('sin el dato (un servidor anterior) se comporta como antes', () => {
        render(<Sala sala={SALA} />);

        expect(activoAlMontar()).toBe(true);
    });
});
```

Crear `tests/Feature/Consola/DemostracionAnunciadaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Demo\EntornoDeDemo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Inertia\Testing\AssertableInertia;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

/*
 * El servidor le dice a la sala si hay modo demostración PARA ESA PERSONA
 * (`app.demostracion`). Sin ese dato la sala lo preguntaba en cada carga y,
 * fuera de la demostración, recibía un 404 o un 403 que quedaba como error en
 * la consola del navegador.
 *
 * Lo anunciado y lo que responde el endpoint salen de la misma regla
 * (`EntornoDeDemo::ofreceA()`): no pueden contradecirse.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
});

it('con el interruptor apagado la sala recibe demostracion en false, sea quien sea', function (string $rol) {
    Feature::deactivate('modo-demostracion');

    $this->actingAs(usuarioConRol($rol))
        ->get('/consola/sala')
        ->assertOk()
        ->assertInertia(fn (AssertableInertia $pagina) => $pagina->component('Sala')->where('app.demostracion', false));
})->with([Roles::OPERADOR, Roles::SUPERVISOR, Roles::ADMINISTRADOR]);

it('con la doble llave abierta, sólo se le anuncia a quien puede presentar', function (string $rol, bool $esperado) {
    Feature::activate('modo-demostracion');

    $cuenta = usuarioConRol($rol);

    $this->actingAs($cuenta)
        ->get('/consola/sala')
        ->assertOk()
        ->assertInertia(fn (AssertableInertia $pagina) => $pagina->where('app.demostracion', $esperado));

    expect(EntornoDeDemo::ofreceA($cuenta))->toBe($esperado);

    // Lo anunciado coincide con lo que responde el endpoint.
    $estado = $this->actingAs($cuenta)->getJson(route('consola.sala.demostracion'))->status();

    expect($estado === 200)->toBe($esperado);
})->with([
    'supervisor' => [Roles::SUPERVISOR, true],
    'administrador' => [Roles::ADMINISTRADOR, true],
    'operador' => [Roles::OPERADOR, false],
]);

it('la regla es la doble llave Y el rol', function () {
    $supervisor = usuarioConRol(Roles::SUPERVISOR);

    Feature::deactivate('modo-demostracion');
    expect(EntornoDeDemo::ofreceA($supervisor))->toBeFalse();

    Feature::activate('modo-demostracion');
    expect(EntornoDeDemo::ofreceA($supervisor))->toBeTrue()
        ->and(EntornoDeDemo::ofreceA(User::factory()->create()))->toBeFalse()
        ->and(EntornoDeDemo::ROLES_QUE_PRESENTAN)->toBe([Roles::ADMINISTRADOR, Roles::SUPERVISOR]);
});

it('el escritorio también lo recibe: es una prop compartida de la consola', function () {
    Feature::deactivate('modo-demostracion');

    $this->actingAs(usuarioConRol(Roles::SUPERVISOR))
        ->get('/consola')
        ->assertOk()
        ->assertInertia(fn (AssertableInertia $pagina) => $pagina->where('app.demostracion', false));
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" candados-pendientes 5 --rojo 'npx vitest run resources/js/consola/components/sala/BarraDeSala.metodos.test.tsx resources/js/consola/pages/Sala.sinDemostracion.test.tsx'
bash "$S/verificar.sh" candados-pendientes 5 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/DemostracionAnunciadaTest.php'
```

Esperado: el primero falla (no existe el enlace; la sala monta el reproductor con `demostracion: false`); el segundo falla (`app.demostracion` no existe, `EntornoDeDemo::ofreceA()` no existe). `verificar.sh` sale 0 en los dos.

**Paso 3 — `resources/js/consola/components/sala/BarraDeSala.tsx`:** dentro de `secundarios`, justo después del bloque `{irAlPanel ? ( … ) : null}` y antes de `{cerrarMenu ? (`, agregar:

```tsx
            {/*
             * `<a>` y no `<Link>`: la página es de laravel-muni-mfa (Blade +
             * Livewire), no de Inertia. En OTRA pestaña, como «Panel»: salir de
             * la sala cortaría Reverb, la sirena y los recordatorios. Sin
             * permiso que mirar: la sala exige sesión y cada persona administra
             * sus propios métodos.
             */}
            <a
                href={ruta('mfa.metodos')}
                target="_blank"
                rel="noopener noreferrer"
                // El nombre accesible CONTIENE el texto visible (2.5.3) y avisa la pestaña nueva (3.2.5).
                aria-label="Métodos de verificación (se abre en otra pestaña)"
                className="flex min-h-[32px] items-center rounded-consola-sm px-2 text-sm text-atenuado underline-offset-4 hover:text-texto hover:underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foco"
            >
                Métodos de verificación
            </a>
```

Son exactamente las clases del enlace «Panel» de arriba: mismo contraste, mismo foco y misma altura.

**Paso 4 — `resources/js/consola/pages/Sala.tsx`:** reemplazar la línea `const demo = useModoDemostracion({ activo: !enUnMarco });` por:

```tsx
    // Y fuera de la demostración (`app.demostracion` en false: lo decide el servidor) tampoco: pedir el estado era un 404 en cada carga.
    const demo = useModoDemostracion({ activo: !enUnMarco && app.demostracion !== false });
```

(`app` ya se lee de `usePage<PropsCompartidas>().props` al comienzo del componente.)

**Paso 5 — `resources/js/consola/types/inertia.d.ts`:** en `PropsCompartidas`, dentro de `app`, después de `marca: MarcaDeLaConsola;`:

```ts
        /**
         * ¿Este entorno y esta persona tienen modo demostración? Lo decide el
         * servidor (`EntornoDeDemo::ofreceA()`); con `false` la sala no lo pide.
         */
        demostracion?: boolean;
```

**Paso 6 — `app/Support/Demo/EntornoDeDemo.php`, archivo completo:**

```php
<?php

declare(strict_types=1);

namespace App\Support\Demo;

use App\Models\User;
use App\Support\Roles;
use Laravel\Pennant\Feature;

/**
 * La doble llave del modo demostración (spec 2026-09-30 §2, D1): el entorno
 * (código) y el interruptor `modo-demostracion` (operación). Con cualquiera de
 * las dos cerrada, las rutas responden 404 y el director no ejecuta nada.
 */
final class EntornoDeDemo
{
    /** Entornos donde un aviso ficticio en la sala no engaña a nadie. */
    public const ENTORNOS = ['local', 'testing', 'demo'];

    /**
     * Quién puede presentar una demostración.
     *
     * @var list<string>
     */
    public const ROLES_QUE_PRESENTAN = [Roles::ADMINISTRADOR, Roles::SUPERVISOR];

    public static function permite(): bool
    {
        return in_array((string) app()->environment(), self::ENTORNOS, true)
            && Feature::active('modo-demostracion');
    }

    /**
     * ¿Hay modo demostración PARA ESTA PERSONA? La doble llave y el rol.
     *
     * Es lo que la consola recibe en `app.demostracion`, para que la sala no
     * pregunte por un endpoint que le va a responder 404 o 403. No autoriza
     * nada: la autorización sigue en `DemostracionController::presentador()`.
     */
    public static function ofreceA(User $usuario): bool
    {
        return self::permite() && $usuario->hasAnyRole(self::ROLES_QUE_PRESENTAN);
    }
}
```

**Paso 7 — `app/Http/Controllers/Consola/DemostracionController.php`:** en `presentador()`, reemplazar `$usuario->hasAnyRole([Roles::ADMINISTRADOR, Roles::SUPERVISOR])` por `$usuario->hasAnyRole(EntornoDeDemo::ROLES_QUE_PRESENTAN)`. Los dos `abort_unless` (404 y 403) y su orden quedan igual. Si `Roles` deja de usarse en el archivo, se quita su `use` (Pint lo exige).

**Paso 8 — `app/Http/Middleware/HandleInertiaRequests.php`:** agregar `use App\Support\Demo\EntornoDeDemo;`, y la prop `app` queda:

```php
            'app' => [
                'nombre' => config('app.name'),
                'marca' => $this->marca(),
                // ¿Hay modo demostración para quien tiene la sesión? La sala lo
                // preguntaba en cada carga y fuera de la demostración recibía un
                // 404. En producción el entorno corta antes de consultar el
                // interruptor. El muro no saluda a nadie: siempre false.
                'demostracion' => ! $esElMuro && $this->ofreceDemostracion($request),
            ],
```

y el método, junto a `marca()`:

```php
    private function ofreceDemostracion(Request $request): bool
    {
        $usuario = $request->user();

        return $usuario instanceof User && EntornoDeDemo::ofreceA($usuario);
    }
```

**Paso 9 — verde:**

```bash
bash "$S/verificar.sh" candados-pendientes 5 'npx vitest run resources/js/consola/components/sala/BarraDeSala.metodos.test.tsx resources/js/consola/pages/Sala.sinDemostracion.test.tsx'
bash "$S/verificar.sh" candados-pendientes 5 'npx vitest run resources/js/consola/components/sala resources/js/consola/pages resources/js/consola/components/ui/Marco.test.tsx'
bash "$S/verificar.sh" candados-pendientes 5 'npx tsc --noEmit'
bash "$S/verificar.sh" candados-pendientes 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/DemostracionAnunciadaTest.php'
bash "$S/verificar.sh" candados-pendientes 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/ModoDemostracionEndpointsTest.php tests/Feature/Consola/PropsDeLaConsolaSonDataTest.php tests/Feature/Consola/TiposGeneradosAlDiaTest.php tests/Feature/Consola/ConsolaRespondeInertiaTest.php tests/Feature/Consola/VistaMuroTest.php tests/Feature/Consola/SalaMapaSegundaPantallaTest.php tests/Feature/Consola/AterrizajePorRolTest.php'
bash "$S/verificar.sh" candados-pendientes 5 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Demo/EntornoDeDemo.php app/Http/Controllers/Consola/DemostracionController.php app/Http/Middleware/HandleInertiaRequests.php'
```

Esperado: los seis con `exit=0`. Si un test de Vitest que YA existía cuenta o enumera los enlaces de la barra de la sala y falla por el enlace nuevo, se le agrega el enlace a su lista esperada (cambio de expectativa por el requisito) y se anota en `reporte.md`.

**Paso 10 — commit:**

```bash
git add -- resources/js/consola/components/sala/BarraDeSala.metodos.test.tsx resources/js/consola/pages/Sala.sinDemostracion.test.tsx tests/Feature/Consola/DemostracionAnunciadaTest.php
git commit --only -- resources/js/consola/components/sala/BarraDeSala.metodos.test.tsx resources/js/consola/pages/Sala.sinDemostracion.test.tsx tests/Feature/Consola/DemostracionAnunciadaTest.php resources/js/consola/components/sala/BarraDeSala.tsx resources/js/consola/pages/Sala.tsx resources/js/consola/types/inertia.d.ts app/Support/Demo/EntornoDeDemo.php app/Http/Controllers/Consola/DemostracionController.php app/Http/Middleware/HandleInertiaRequests.php -m "fix(sala): la barra enlaza los métodos de verificación y la sala no pide la demostración donde no existe"
```

**Aceptación:**

- La barra de la sala tiene el enlace, con `href` de Ziggy, en otra pestaña, con nombre accesible que contiene el texto visible, foco visible, y dentro de «Más» en el teléfono.
- Con `app.demostracion` en `false`, la sala monta el modo demostración inactivo (no pide `consola.sala.demostracion`).
- El servidor manda `app.demostracion` según la doble llave y el rol, y coincide con lo que responde el endpoint.
- `npx tsc --noEmit` en verde; las props de página siguen siendo Data classes.

## Tarea 6: alertas de salud encendidas sin destinatario — el preflight avisa y «Salud del sistema» lo muestra

**Archivos:**

- Nuevo: `tests/Feature/SaludAvisaAlertasSinDestinatarioTest.php`
- Nuevo: `app/Support/Salud/DestinatarioDeAlertas.php`
- Modificar: `tests/Feature/Console/PreflightDespliegueTest.php` (cuatro casos al final)
- Modificar: `app/Console/Commands/PreflightDespliegue.php`
- Modificar: `app/Filament/Pages/SaludDelSistema.php`

**Contrato:**

- `DestinatarioDeAlertas::encendidas()`, `::definido()` y `::mudas()` leen `health.notifications.enabled` y `health.notifications.mail.to`. Nunca devuelven ni escriben la dirección.
- `app:preflight-despliegue` (sin `--solo-infra`) agrega la línea `Alertas`: **aviso** (no fallo, código de salida 0) si están encendidas sin destinatario; «APAGADO» si están apagadas; «con destinatario» si lo tienen. Con avisos, antes del mensaje final dice cuántos hubo. El método se llama `verificarDestinatarioDeAlertas()`: el plan `alertas-etapa-1` lo endurece a fallo cambiando `avisar` por `fallar`.
- «Salud del sistema»: revisión «Destinatario de las alertas», `atención` cuando están mudas, `bien` con destinatario, y sin fila cuando están apagadas a propósito.

**Paso 1 — los tests, completos.**

Crear `tests/Feature/SaludAvisaAlertasSinDestinatarioTest.php`:

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\SaludDelSistema;
use App\Models\User;
use App\Support\Roles;
use App\Support\Salud\DestinatarioDeAlertas;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;

use function Pest\Livewire\livewire;

uses(RefreshDatabase::class);

/*
 * `config/health.php` no exige el destinatario de los avisos de salud: con
 * `HEALTH_NOTIFICATIONS_ENABLED` en su valor por omisión (encendido) y
 * `HEALTH_TO_ADDRESS` vacío, el sistema «avisa» a nadie y nada lo delata. Así
 * estaba producción el 17-nov-2026. «Salud del sistema» lo dice en palabras.
 */

beforeEach(function () {
    config()->set('muni-mfa.enabled', false);
    $this->seed(RolesSeeder::class);
    Cache::flush();

    $this->jefe = User::factory()->create();
    $this->jefe->assignRole(Roles::ADMINISTRADOR);
    $this->actingAs($this->jefe);
});

function revisionDelDestinatario(): ?array
{
    return collect(app(SaludDelSistema::class)->revisiones())->firstWhere('nombre', 'Destinatario de las alertas');
}

it('encendidas y sin destinatario: advertencia que nombra la variable', function (mixed $para) {
    config()->set('health.notifications.enabled', true);
    config()->set('health.notifications.mail.to', $para);

    expect(DestinatarioDeAlertas::mudas())->toBeTrue();

    $revision = revisionDelDestinatario();

    expect($revision)->not->toBeNull()
        ->and($revision['estado'])->toBe('atención')
        ->and($revision['detalle'])->toContain('HEALTH_TO_ADDRESS');

    livewire(SaludDelSistema::class)
        ->assertSuccessful()
        ->assertSee('Destinatario de las alertas')
        ->assertSee('HEALTH_TO_ADDRESS');
})->with([
    'vacío' => [''],
    'sólo espacios' => ['   '],
    'nulo' => [null],
    'lista vacía' => [[]],
]);

it('con destinatario está bien, y la dirección no aparece en la pantalla', function () {
    config()->set('health.notifications.enabled', true);
    config()->set('health.notifications.mail.to', 'guardia-tecnica@ejemplo.cl');

    expect(DestinatarioDeAlertas::mudas())->toBeFalse()
        ->and(DestinatarioDeAlertas::definido())->toBeTrue();

    $revision = revisionDelDestinatario();

    expect($revision['estado'])->toBe('bien')
        ->and(json_encode(app(SaludDelSistema::class)->revisiones()))->not->toContain('guardia-tecnica@ejemplo.cl');

    livewire(SaludDelSistema::class)->assertDontSee('guardia-tecnica@ejemplo.cl');
});

it('apagadas a propósito no es una advertencia: la fila no aparece', function () {
    config()->set('health.notifications.enabled', false);
    config()->set('health.notifications.mail.to', '');

    expect(DestinatarioDeAlertas::mudas())->toBeFalse()
        ->and(DestinatarioDeAlertas::encendidas())->toBeFalse()
        ->and(revisionDelDestinatario())->toBeNull();
});
```

`tests/Feature/Console/PreflightDespliegueTest.php`: agregar al FINAL del archivo, sin tocar nada de lo que ya hay:

```php
/*
 * Los avisos de salud encendidos y sin destinatario: el preflight lo AVISA y
 * no falla. Bloquear el despliegue por una dirección que todavía tiene que
 * definir el dueño dejaría sin desplegar los arreglos de seguridad; el plan de
 * alertas técnicas lo endurece a fallo cuando la dirección exista.
 */
it('avisa, sin fallar, cuando los avisos de salud están encendidos y no tienen destinatario', function () {
    config()->set('health.notifications.enabled', true);
    config()->set('health.notifications.mail.to', '');

    $codigo = Artisan::call('app:preflight-despliegue');
    $salida = Artisan::output();

    expect($codigo)->toBe(0)
        ->and($salida)->toContain('Alertas')
        ->toContain('HEALTH_TO_ADDRESS')
        ->toContain('1 aviso')
        ->toContain('Preflight OK');
});

it('con destinatario no avisa, y no imprime la dirección', function () {
    config()->set('health.notifications.enabled', true);
    config()->set('health.notifications.mail.to', 'guardia-tecnica@ejemplo.cl');

    $codigo = Artisan::call('app:preflight-despliegue');
    $salida = Artisan::output();

    expect($codigo)->toBe(0)
        ->and($salida)->toContain('con destinatario')
        ->not->toContain('guardia-tecnica@ejemplo.cl')
        ->not->toContain('aviso(s)');
});

it('con los avisos de salud apagados a propósito lo dice y no avisa', function () {
    config()->set('health.notifications.enabled', false);
    config()->set('health.notifications.mail.to', '');

    $codigo = Artisan::call('app:preflight-despliegue');
    $salida = Artisan::output();

    expect($codigo)->toBe(0)
        ->and($salida)->toContain('APAGADO')
        ->not->toContain('aviso(s)');
});

it('con --solo-infra no mira las alertas', function () {
    config()->set('health.notifications.enabled', true);
    config()->set('health.notifications.mail.to', '');

    $codigo = Artisan::call('app:preflight-despliegue', ['--solo-infra' => true]);
    $salida = Artisan::output();

    expect($codigo)->toBe(0)
        ->and($salida)->not->toContain('Alertas');
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" candados-pendientes 6 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SaludAvisaAlertasSinDestinatarioTest.php tests/Feature/Console/PreflightDespliegueTest.php'
```

Esperado: falla (`Class "App\Support\Salud\DestinatarioDeAlertas" not found`; el preflight no dice `Alertas`). `verificar.sh` sale 0.

**Paso 3 — crear `app/Support/Salud/DestinatarioDeAlertas.php`:**

```php
<?php

declare(strict_types=1);

namespace App\Support\Salud;

/**
 * ¿Los avisos de salud por correo tienen a quién llegar?
 *
 * `config/health.php` no exige el destinatario: `HEALTH_NOTIFICATIONS_ENABLED`
 * vale `true` si la variable no está y `HEALTH_TO_ADDRESS` nace vacía. Un
 * despliegue sin esas dos variables deja los avisos «encendidos» y mudos.
 *
 * Fuente única para el preflight de despliegue y para «Salud del sistema».
 * Sólo responde sí o no: nunca devuelve ni escribe la dirección.
 */
final class DestinatarioDeAlertas
{
    public static function encendidas(): bool
    {
        return (bool) config('health.notifications.enabled');
    }

    public static function definido(): bool
    {
        $para = config('health.notifications.mail.to');

        foreach (is_array($para) ? $para : [$para] as $direccion) {
            if (is_string($direccion) && trim($direccion) !== '') {
                return true;
            }
        }

        return false;
    }

    /** Encendidas y sin destinatario: avisan a nadie. */
    public static function mudas(): bool
    {
        return self::encendidas() && ! self::definido();
    }
}
```

**Paso 4 — `app/Console/Commands/PreflightDespliegue.php`:** agregar `use App\Support\Salud\DestinatarioDeAlertas;`; cambiar `$description` a `'Verifica base de datos, Redis, Reverb, almacenamiento y destinatario de alertas antes de reiniciar los contenedores.'`; agregar la propiedad debajo de `$fallos`:

```php
    /**
     * Cuántas comprobaciones dejaron un aviso: no bloquean el despliegue.
     */
    private int $avisos = 0;
```

En `handle()`, dentro del `if (! $this->option('solo-infra'))`, después de `$this->verificarStorage();`, agregar `$this->verificarDestinatarioDeAlertas();`. Y justo antes de la línea `$this->info('✅ Preflight OK: se puede reiniciar la aplicación.');`:

```php
        if ($this->avisos > 0) {
            $this->warn('⚠ '.$this->avisos.' aviso(s): no bloquean el despliegue, pero hay que resolverlos.');
        }
```

Y los dos métodos, antes de `pasar()`:

```php
    /**
     * Los avisos de salud por correo: que tengan a quién llegar.
     *
     * Encendidos y sin destinatario, el sistema «avisa» a nadie. Acá es un
     * AVISO y no un fallo: la dirección la define el dueño del sistema y hasta
     * entonces el despliegue no se bloquea. Apagarlos es una decisión válida,
     * pero explícita: entonces pasa y lo dice. Nunca se imprime la dirección.
     */
    private function verificarDestinatarioDeAlertas(): void
    {
        if (! DestinatarioDeAlertas::encendidas()) {
            $this->pasar('Alertas', 'correo de alertas APAGADO a propósito (HEALTH_NOTIFICATIONS_ENABLED=false)');

            return;
        }

        if (! DestinatarioDeAlertas::definido()) {
            $this->avisar('Alertas', 'los avisos de salud están encendidos pero HEALTH_TO_ADDRESS está vacía: no llegarían a nadie. Define el correo, o apágalos con HEALTH_NOTIFICATIONS_ENABLED=false');

            return;
        }

        $this->pasar('Alertas', 'correo de alertas con destinatario');
    }

    private function avisar(string $comprobacion, string $detalle = ''): void
    {
        $this->avisos++;

        $this->line('<fg=yellow>⚠</> '.$comprobacion.': '.$detalle);
    }
```

**Paso 5 — `app/Filament/Pages/SaludDelSistema.php`:** agregar `use App\Support\Salud\DestinatarioDeAlertas;`; en `revisiones()`, agregar `$this->destinatarioDeAlertas(),` después de `$this->permisoParaEnviarCorreo(),`; y el método, después de `permisoParaEnviarCorreo()`:

```php
    /**
     * Los avisos de salud por correo: ¿tienen a quién llegar?
     *
     * Apagados a propósito no se muestran (misma regla que el permiso de
     * Microsoft cuando no aplica). Nunca se escribe la dirección.
     *
     * @return array{nombre: string, estado: string, detalle: string}|null
     */
    private function destinatarioDeAlertas(): ?array
    {
        if (! DestinatarioDeAlertas::encendidas()) {
            return null;
        }

        if (! DestinatarioDeAlertas::definido()) {
            return [
                'nombre' => 'Destinatario de las alertas',
                'estado' => 'atención',
                'detalle' => 'Si el sistema falla, el aviso por correo no le llega a nadie: los avisos de salud están encendidos pero no tienen destinatario. '
                    .'Falta definir HEALTH_TO_ADDRESS y volver a desplegar.',
            ];
        }

        return [
            'nombre' => 'Destinatario de las alertas',
            'estado' => 'bien',
            'detalle' => 'Si el sistema falla, el aviso por correo tiene a quién llegar.',
        ];
    }
```

**Paso 6 — verde:**

```bash
bash "$S/verificar.sh" candados-pendientes 6 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SaludAvisaAlertasSinDestinatarioTest.php tests/Feature/Console/PreflightDespliegueTest.php'
bash "$S/verificar.sh" candados-pendientes 6 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SaludDelSistemaTest.php tests/Feature/Panel/SaludDelSistemaLegibleTest.php tests/Feature/CorreoSinTransporteEnElDiagnosticoTest.php tests/Feature/SaludComprobadaTest.php tests/Feature/SaludOperativaTest.php tests/Feature/EndpointDeSaludTest.php'
bash "$S/verificar.sh" candados-pendientes 6 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Salud/DestinatarioDeAlertas.php app/Console/Commands/PreflightDespliegue.php app/Filament/Pages/SaludDelSistema.php'
```

Esperado: los tres con `exit=0`.

**Paso 7 — commit:**

```bash
git add -- tests/Feature/SaludAvisaAlertasSinDestinatarioTest.php app/Support/Salud/DestinatarioDeAlertas.php
git commit --only -- tests/Feature/SaludAvisaAlertasSinDestinatarioTest.php app/Support/Salud/DestinatarioDeAlertas.php tests/Feature/Console/PreflightDespliegueTest.php app/Console/Commands/PreflightDespliegue.php app/Filament/Pages/SaludDelSistema.php -m "feat(salud): el preflight y la pantalla de salud avisan cuando las alertas no tienen destinatario"
```

**Aceptación:**

- Encendidas y sin destinatario: el preflight sale 0, nombra `HEALTH_TO_ADDRESS` y cuenta el aviso; «Salud del sistema» muestra «Destinatario de las alertas» en `atención`.
- Con destinatario: sin aviso y la dirección no aparece ni en la salida ni en la pantalla.
- Apagadas: el preflight dice «APAGADO» y la pantalla no muestra la fila.
- `--solo-infra` no las mira.

## Tarea 7: registro de cambios

Va después de las seis anteriores.

**Archivos:**

- Modificar: `CHANGELOG.md`
- Modificar: `README.md` (sólo si `DocumentacionAlDiaTest` lo pide)

**Paso 1 — `CHANGELOG.md`:** en `## [Sin publicar]`, agregar al comienzo de `### Corregido` (antes de la primera entrada que ya hay):

```markdown
- **Las fotos de terreno se sirven sólo a quien puede ver su recurso.** `/fotos/…` pedía únicamente poder listar incidentes: escribiendo la dirección se veía la foto de cualquier procedimiento, incidente o turno. Ahora, además, hay que poder abrir el procedimiento (o el incidente del que cuelga), el incidente o el turno de esa foto; si no, responde 404. Un archivo sin su fila en la base tampoco se sirve. Operador, supervisor y jefatura ven lo mismo que antes; un rol hecho a medida que liste incidentes sin `view_incidente`, `view_procedimiento` o `view_turno` deja de ver esas fotos. Candado: `tests/Feature/FotosAutorizadasPorRecursoTest.php`.

- **El último administrador no se puede borrar ni quedar sin el rol, tampoco por un administrador ni con dos peticiones a la vez.** La regla existía en la policy, que a un administrador no se le consulta: podía borrarse a sí mismo desde «Eliminar» o desde el borrado masivo. Ahora la hace cumplir el modelo, con candado de fila. Nadie elimina su propia cuenta con la sesión abierta. Candados: `tests/Feature/UltimoAdministradorProtegidoTest.php`, `tests/Feature/UltimoAdministradorConcurrenciaTest.php`.

- **Las páginas del segundo factor declaran `no-store`** (`/verificar-mfa`, «Métodos de verificación» y el respaldo de la cuenta nueva): antes dependía de un detalle interno de Livewire. Candado: `tests/Feature/PaginasDelSegundoFactorSinCacheTest.php`.

- **«Volver al sistema» ya no deja a un patrullero frente a un error 403.** Quien no entra al panel y pide su portada va a su propio inicio. Candado: `tests/Feature/VolverAlSistemaSinPanelTest.php`.

- **La sala ya no pide el modo demostración donde no existe** (era un error 404 en la consola del navegador en cada carga). Candados: `tests/Feature/Consola/DemostracionAnunciadaTest.php`, `resources/js/consola/pages/Sala.sinDemostracion.test.tsx`.
```

Y al final de `### Agregado`:

```markdown
- **La barra de la sala enlaza «Métodos de verificación»**, en otra pestaña (salir de la sala corta el tiempo real y la sirena). Candado: `resources/js/consola/components/sala/BarraDeSala.metodos.test.tsx`.

- **El preflight de despliegue y «Salud del sistema» avisan cuando los avisos de salud no tienen destinatario.** Con `HEALTH_NOTIFICATIONS_ENABLED` encendido (lo está si la variable falta) y `HEALTH_TO_ADDRESS` vacía, las alertas por correo no le llegan a nadie. El preflight lo dice como AVISO y no bloquea el despliegue. **Al desplegar:** definir `HEALTH_TO_ADDRESS` con la casilla que debe recibir las alertas, o apagar los avisos a propósito con `HEALTH_NOTIFICATIONS_ENABLED=false`. Candados: `tests/Feature/SaludAvisaAlertasSinDestinatarioTest.php`, `tests/Feature/Console/PreflightDespliegueTest.php`.
```

**Paso 2 — verificación:**

```bash
bash "$S/verificar.sh" candados-pendientes 7 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php'
```

Esperado: `exit=0`. Si falla por la cantidad de pruebas del `README.md` («el número quedó viejo»), se actualiza ese número al total que informa el propio mensaje, se suma `README.md` al commit y se vuelve a correr.

**Paso 3 — commit:**

```bash
git commit --only -- CHANGELOG.md -m "docs(changelog): candados de fotos, último administrador, segundo factor, sala y alertas"
```

**Aceptación:** el `CHANGELOG.md` nombra los siete cambios con su candado y el paso de despliegue de las alertas; `DocumentacionAlDiaTest` en verde.

## Verificación final

Después del commit de la Tarea 7, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" candados-pendientes final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" candados-pendientes final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" candados-pendientes final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia'
bash "$S/verificar.sh" candados-pendientes final 'npx vitest run'
bash "$S/verificar.sh" candados-pendientes final 'npx tsc --noEmit'
bash "$S/verificar.sh" candados-pendientes final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" candados-pendientes final './vendor/bin/pint --test'
bash "$S/verificar.sh" candados-pendientes final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" candados-pendientes final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" candados-pendientes final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|public/build/|node_modules/)")"'
```

- Las tres primeras son la suite completa de Pest, con la partición de `make test` (`Makefile:107-108` y `:118-119`: todo menos el grupo `concurrencia`, y ese grupo aparte) y en dos mitades por orden alfabético: `phpunit.xml` fija `memory_limit` y un solo proceso con toda la suite lo agota. Entre las dos cubren `tests/Unit` y todo `tests/Feature`. El grupo `concurrencia` va porque este plan agrega un test ahí.
- `<<BASE>>` es el commit del que partió la rama: el arquitecto lo reemplaza al sellar.
- Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `<<BASE>>` con el mismo comando; si allá también falla, se anota en `reporte.md` y no se toca. La excepción son los dos casos ya previstos: un test que borraba a la única cuenta administradora (Tarea 2) y un test que enumeraba los enlaces de la barra de la sala (Tarea 5).
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` y se agrega un commit `style(...)` aparte, sólo de esos archivos.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan. Del detector de patrones sólo obliga un hallazgo con `conveniencia.conveniente == true`.
- En `.superpowers/minimax/candados-pendientes/reporte.md`: `git log --oneline -8`, las últimas 40 líneas de `verificacion.txt` y cada ajuste hecho a un test (cuál y por qué).
- UI: este plan no verifica la barra de la sala en un navegador. Queda para la revisión de rama: capturas de `/consola/sala` en escritorio y teléfono (menú «Más» abierto), en claro y oscuro, recorrido con teclado y contraste del enlace nuevo (`revisor-a11y`).

## Lo que nunca se afloja

- **La puerta de las fotos y la regla del difuminado.** `view_any_incidente` sigue siendo obligatorio para toda foto; la regla por recurso se SUMA. `rutaParaMostrar()`, `ver_foto_original`, el pase de un solo uso de `fotos.original`, la lista blanca de carpetas y el rechazo de rutas no canónicas no se tocan. Las fotos se siguen sirviendo con `private, no-store` y cada vista se anota.
- **Cerrado en falla.** Un archivo sin fila no se sirve, tampoco a un administrador. No se agrega ninguna excepción «por compatibilidad».
- **El candado del último administrador vive en el modelo y corre con candado de fila dentro de una transacción.** No se reemplaza por una comprobación en la policy, en la acción de Filament ni por una lectura sin `lockForUpdate`. `UserPolicy` y `reglaDelRolDeAdministracion()` quedan como están.
- **`cuentas:demo` tiene que poder deshabilitar cualquier cuenta de demostración**, también si fuera la única administradora: por eso `syncRoles()` y `removeRole()` del modelo no llevan el guardián.
- **El desvío de `/admin` es sólo la portada, sólo `GET` de navegación y sólo a `homePath()`.** No se extiende al resto del panel, no acepta un destino de la petición y no redirige al propio panel.
- **`no-store` no va al grupo `web` ni a `CabecerasDeEndurecimiento`** (lo vigila `PantallasAutenticadasSinCacheTest`): va en la lista del paquete.
- **Nada de datos personales de más.** La pantalla de salud y el preflight nombran variables, nunca la dirección. `app.demostracion` es un booleano. Las excepciones del último administrador no nombran a nadie.
- **Las props de página de la consola siguen siendo Data classes** y sus tipos, generados: el dato nuevo va en la prop compartida `app`.
- **El preflight no falla por las alertas** en este plan: avisa. Endurecerlo es del plan `alertas-etapa-1`.
- **Los tests no se debilitan.** Sólo cambian las expectativas listadas en las Tareas 1, 2, 3 y 5, y cada ajuste queda en `reporte.md`.

## Fuera de alcance

- **Hallazgo 6, paso manual del arquitecto en el host (no es del repo).** El 500 de `/app/…` lo responde Reverb. En `/etc/caddy/Caddyfile` del VPS (`ssh graneros`), bloque `seguridad.municipalidadgraneros.cl`, DENTRO de `handle @reverb { … }` y antes de su `reverse_proxy 127.0.0.1:8051 { … }`, agregar:

  ```
          # Un sondeo HTTP corriente a /app/… no es un WebSocket: Reverb le
          # respondía 500. Se corta acá con 404. /apps/* (la API firmada) no cambia.
          @sonda_de_reverb {
              path /app/*
              not method CONNECT
              not header_regexp Upgrade (?i)^websocket$
          }
          respond @sonda_de_reverb 404
  ```

  Respaldo: `sudo cp -a /etc/caddy/Caddyfile /etc/caddy/Caddyfile.antes-sonda-reverb-$(date +%Y%m%d%H%M%S)`. Validación: `sudo caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile` y recién entonces `sudo systemctl reload caddy`. Comprobación: `curl -s -o /dev/null -w '%{http_code}\n' https://seguridad.municipalidadgraneros.cl/app/sonda-cualquiera` debe dar `404`; la sala (`/consola/sala`) debe seguir en «En vivo» y la app de terreno debe conectar su tiempo real. Vuelta atrás: restaurar el respaldo y `sudo systemctl reload caddy`. El fragmento no se ensayó en el host: si tras recargar la sala cae a «Sin conexión en vivo», se vuelve atrás de inmediato. `not method CONNECT` está para no cortar un WebSocket que llegue por HTTP/2.
- **Hallazgo 4, el arreglo de fondo es del paquete (`laravel-muni-mfa` 1.25.3).** En `src/Livewire/MetodosDeVerificacion.php:406`, cambiar `'urlDeVuelta' => Filament::getUrl() ?? '/',` por `'urlDeVuelta' => $this->inicioDeLaCuenta(),` (el método ya existe en la clase, `:128-137`, y usa `homePath()` validado con `OfertaDeRespaldo::destinoSeguro()`), con su test en el paquete. Con eso el operador vuelve a la sala y el patrullero a su pantalla sin pasar por `/admin`. No se parchea `vendor/` ni se publica la vista del paquete. Hasta entonces el operador que usa «Volver al sistema» llega al panel (200), no a la sala.
- El plan `alertas-etapa-1` completo: `DestinatarioDeAlertasCheck`, la revisión «Alertas técnicas», la franja del panel, `docs/ALERTAS-TECNICAS.md` y el preflight que FALLA. Cuando ese plan se construya sobre éste, su Tarea 5 REEMPLAZA el cuerpo de `verificarDestinatarioDeAlertas()` (que ya existe) en vez de agregarlo, y sus casos de `PreflightDespliegueTest` sustituyen al caso «avisa, sin fallar».
- Definir el valor de `HEALTH_TO_ADDRESS` o tocar cualquier secreto o variable de producción.
- Un rol con `view_turno` o `view_procedimiento` pero sin `view_any_incidente` sigue sin ver fotos (403 en la puerta): es el comportamiento de hoy y ampliarlo es otra decisión.
- La autorización por dueño (qué patrullero, qué turno): las policies del sistema son por permiso. La app de terreno y `ProcedimientoController::miniatura()` no se tocan.
- El guardián del último administrador sobre `syncRoles()`/`removeRole()`, sobre los comandos y sembradores, y sobre un borrado por consulta. Tampoco se encienden los eventos de Spatie.
- Impedir seleccionar la cuenta propia en la tabla de Usuarios: el borrado masivo de la cuenta propia se rechaza en el modelo y se avisa, pero la casilla sigue ahí.
- `IncidenteFotoPolicy`, `routes/web.php`, `DestinoTrasIngresar`, `User::homePath()` y el enlace de `Marco.tsx`.
- `git push`, PR, merge, despliegue, migraciones (este plan no trae ninguna) y cualquier acción sobre producción.

PLAN_LISTO
