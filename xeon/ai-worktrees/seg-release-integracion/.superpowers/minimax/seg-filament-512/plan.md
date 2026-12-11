# seg-filament-512 — adoptar Filament 5.12.2 (arrastra Livewire 4.4.9) y adaptar lo que rompe

Rama `feature/filament-5-12` desde `origin/develop` @ `ed21d6f8`. Sin push (lo hace el arquitecto).

Abreviaturas de este plan:
- `VERIFICAR` = `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512`
- Los comandos de Pest van SIEMPRE completos, en la forma exacta que aparece en cada tarea (carga-segura + flock + seg-test.sh).

## Diagnóstico

Evidencia de partida: `/home/cesar/ai-worktrees/seg-deps-20261129/.superpowers/minimax/seg-deps-menores/verificacion.txt` (bloque 33715–45338, «40 failed, 430 passed») y su `reporte.md`. Con Filament 5.11.3 los mismos 14 archivos corren verdes.

Los 40 fallos son **tres causas**, no cuatro. El «1 × Failed asserting that false is true (poll/MFA)» del reporte es un conteo doble: esa línea es el pie de cada fallo de `assertHasNoFormErrors`. El reparto real es 30 + 9 + 1.

### Causa A — 30 fallos: `data.latitud` / `data.longitud` «debe ser una cadena de caracteres»

- Upstream: Filament **#21091** «fix: validate textual field state as strings», commit `6e05b1a03e8175d012a8b4637feb2ee0ba66e754` (entra en v5.12.1; v5.12.0 no lo trae). https://github.com/filamentphp/filament/pull/21091
  `packages/forms/src/Components/TextInput.php` gana un `setUp()` que agrega la regla `string` a todo `TextInput` que no sea `numeric()`/`integer()`:
  `$this->string(static fn (TextInput $component): bool => ! $component->isNumeric());`
  Lo mismo para `Textarea`, `MarkdownEditor`, `CodeEditor`, `ColorPicker` y `OneTimeCodeInput`. No hay API para quitar una regla ya agregada (`rule()` solo acumula en `$this->rules`).
- En la app los campos de coordenada son `TextInput` de texto A PROPÓSITO (`app/Filament/Componentes/UbicacionEnGraneros.php:152-155`: «un `type="number"` descarta en silencio lo que pega una persona»), pero su estado es un `float` cada vez que lo pone el servidor:
  - al editar, el modelo los castea: `app/Models/Incidente.php:175-176` y `app/Models/Procedimiento.php:79-80` (`'float'`);
  - punto marcado en el mapa: `UbicacionEnGraneros.php:68-69` (`$set('latitud', round($latitud, 7))`);
  - «Buscar calle»: `UbicacionEnGraneros.php:146-147` e `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php:221-222` (`centro_lat`/`centro_lng`, casteados a float en `app/Models/Calle.php:62`);
  - geocodificación: `IncidenteForm.php:311-312`; par pegado: `UbicacionEnGraneros.php:199-200`.
  Ese `float` viaja en el snapshot como número JSON y vuelve como número: el navegador solo manda texto si la persona reescribe el campo.
- **No es un problema solo de tests**: con 5.12.2 sin adaptar, en producción «Guardar cambios» falla en cualquier incidente o procedimiento que ya tenga punto (o al que se le marque uno en el mapa) mientras la persona no reescriba las dos coordenadas a mano.
- Campos afectados (los únicos): `IncidenteForm.php:348` y `:359`, `app/Filament/Resources/Procedimientos/Schemas/ProcedimientoForm.php:98` y `:109`.
- Barrido del resto: 78 campos de texto en `app/` (62 no numéricos). Ningún otro `TextInput`/`Textarea` no numérico está atado a un atributo con cast numérico o de enum ni recibe un `$set()` con número (revisados los casts de Incidente, Procedimiento, Calle, Vehiculo, MantencionVehiculo, TipoIncidente, TipoProcedimiento, ItemInventario, Turno, PlantillaCierre, User). `CalleForm` usa `centro_lat`/`centro_lng` con `numeric()`: no le afecta.
- Tests rojos (30): `tests/Feature/Calles/IncidenteConCalleTest.php` (5), `tests/Feature/GuardarUbicacionDelIncidenteTest.php` (2), `tests/Feature/IncidenteCreadoTest.php` (1), `tests/Feature/IncidenteFormDatosDelReportanteTest.php` (2), `tests/Feature/ProcedimientoResourceTest.php` (1), `tests/Feature/TelefonoDelReportanteEnElPanelTest.php` (11), `tests/Feature/Ubicacion/PuntoMarcadoEnElMapaTest.php` (4), `tests/Feature/Ubicacion/UbicacionDelProcedimientoTest.php` (3), `tests/Feature/UbicarDesdeLaBandejaTest.php` (1).
- Restricción para el arreglo: los tests fijan que el ESTADO sigue siendo número (`PuntoMarcadoEnElMapaTest.php:59-64`, `assertSchemaStateSet(['latitud' => -34.0672346, …])`). No se puede «arreglar» pasando el estado a texto.

### Causa B — 9 fallos: 404 inesperado en actualizaciones de Livewire armadas a mano

- **No es Filament: es Livewire 4.4.9**, que entra obligado porque `filament/support` 5.12 pasa de `"livewire/livewire": "^4.4.8"` a `"^4.4.9"` (`packages/support/composer.json`, https://github.com/filamentphp/filament/compare/v5.11.3...v5.12.2). Por eso «volver Filament a 5.11.3 con el lock de HEAD» lo arreglaba: Livewire volvía a 4.4.8.
- Upstream (https://github.com/livewire/livewire/compare/v4.4.8...v4.4.9), `src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php`:
  - `f68bcad1c563932c02d60bf8366bf851f1cefd1c` «Reject Livewire updates with mismatched route context»: cada snapshot firma además `memo.origin` (esquema + host) y `memo.route` (`['uri' => …, 'domain' => …]` de la ruta donde se montó). En la actualización: sin esas claves → `abort(404)`; si `memo.origin` no es el host de la petición → 404; si la ruta que hoy calza con `memo.path` no tiene el mismo `uri`/`domain` que `memo.route` → 404.
  - `fd1466f6456c37494a1d3a6376f5939d7665536a` «Keep updates working for components rendered without a route».
  - `0d8135b5bea37aed164dd57a6d8dd57035460eaf` (`src/Drawer/Utils.php::applyMiddleware`): antes solo abortaba si el middleware persistente devolvía un `RedirectResponse`; ahora CUALQUIER respuesta de un middleware que no llama a `$next` se lanza tal cual (`HttpResponseException`).
- Los cuatro tests afectados toman el snapshot de `Livewire::test(...)` (montado en la ruta sintética `livewire-unit-test-endpoint/<azar>`), le reescriben SOLO `memo.path` y `memo.method` y recalculan el checksum. Con 4.4.9 `memo.route` sigue diciendo la ruta sintética y `memo.path` otra: 404 antes de que corra ningún middleware de la app. Sitios:
  - `tests/Feature/GateMfaLivewireTest.php:54-71` (función `enviarActualizacionLivewireDesde`) — 1 rojo (`:78`).
  - `tests/Feature/MetodoFuerte/GestionConSesionDebilTest.php:77-97` — 4 rojos (`:136`, `:154`, `:177`, `:189`).
  - `tests/Feature/MetodoFuerte/InscripcionObligadaTest.php:93-113` — 2 rojos (`:242`, `:250`).
  - `tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php:46-55` — 2 rojos (`:83`, `:107`).
- Es un cambio del formato del snapshot firmado, no del comportamiento de la app: una página real trae `path`, `origin` y `route` coherentes. Lo que hay que adaptar es cómo los tests fabrican el snapshot «montado en otra ruta». Ninguna aserción cambia.
- Falsos verdes HOY con 5.12.2: `GateMfaLivewireTest.php:81-98` (dos tests con `expect($respuesta->status())->not->toBe(302)`) pasan con el 404. Con el arreglo vuelven a probar lo que dicen.
- `ValidatePanelOrigin` de Filament 5.12 (`packages/panels/src/Livewire/ValidatePanelOrigin.php`, nuevo; agrega `memo.filamentPanel`, `filamentTenant`, `filamentConfiguration`) fue descartado por lectura como origen de estos 404: un snapshot tomado fuera de una ruta con `SetUpPanel` lleva las tres claves en `false` y `verifyRestoredContext()` no compara nada si `filamentPanel` no es texto. Ver «Crítica del plan» (no reproducido en ejecución).

### Causa C — 1 fallo: `Component missing error: data.email`

- Mismo #21091: el campo de contraseña de `Filament\Auth\Pages\Login::getPasswordFormComponent()` es un `TextInput` y ahora lleva `string`. Upstream lo fija con un test propio (`tests/src/Panels/Auth/Pages/LoginTest.php`, «can validate `password` is a string whether or not the email is registered»: error en `password`, ninguno en `email`).
- `tests/Feature/IngresoConElMismoTrabajoTest.php:95-101` («una clave que no es texto se rechaza igual exista o no la cuenta», puerta `panel`, `:72`) manda `['x']` como clave y exige el error en `data.email` y UNA comprobación de hash (`costos === [4]`). Con 5.12.2 la validación corta antes: error en `data.password`, cero hasheos.
- `app/Filament/Pages/Auth/Ingresar.php` no redefine el campo de contraseña (solo el de correo, `:165-171`).
- La propiedad de seguridad («mismo trabajo exista o no la cuenta») se cumple de las dos maneras; lo que cambia es CUÁL trabajo y qué error ve el formulario. Ver `## Decisión pendiente`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: son dos llamadas a una API que Filament ya trae (`mutateStateForValidationUsing`), una función pura de conversión y un helper de test. `CoordenadaEscrita` ya es el Adapter del texto de coordenadas y se reutiliza tal cual.

## Tarea 1 — Subir Filament a 5.12.2 y publicar sus assets

Antes: `sesion estado .` y, si el worktree no tiene `vendor/`, `~/bin/carga-segura seg-f512-composer -- composer install --no-interaction` (como los demás carriles de seguridad).

1. `~/bin/carga-segura seg-f512-composer -- composer update filament/filament filament/upgrade --with-dependencies --no-interaction`. NO `--with-all-dependencies`, NO `composer update` sin lista, NO editar restricciones de `composer.json`.
2. Auditar el diff de `composer.lock` y dejarlo en `reporte.md`. Esperado: `filament/*` 5.11.3 → 5.12.2, `livewire/livewire` 4.4.8 → 4.4.9 o parche posterior de 4.4, `ueberdosis/tiptap-php` ≥ 2.2.1 si estaba por debajo, y transitivas menores. **Ningún número MAYOR cambia**: si alguno cambia, revertir ese paquete a su versión exacta anterior (`composer update <paquete>:<versión> --with filament/filament:5.12.2`) y reportarlo. Si composer resuelve un Filament posterior a 5.12.2, se acepta solo dentro de 5.12.x y se anota.
3. `php artisan filament:upgrade` y `php artisan filament:assets` (el primero ya corre en `post-autoload-dump`; correrlos igual). Incluir en el commit lo que cambie bajo `public/css/filament`, `public/js/filament`, `public/fonts/filament` (están versionados) y lo que republique `post-update-cmd` (`public/vendor/muni-ui`, `laravel-assets`) si cambió.
4. `composer audit --locked` → 0 avisos.
5. No se toca código de la app en esta tarea. La suite queda roja en los 14 archivos del diagnóstico: son el rojo de las tareas 2–4.

Verificación (desde la raíz del worktree):
- Verde: `VERIFICAR 1 'composer audit --locked'`
- Verde: `VERIFICAR 1 'php -r "\$l=json_decode(file_get_contents(\"composer.lock\"),true); \$v=[]; foreach(array_merge(\$l[\"packages\"],\$l[\"packages-dev\"]) as \$p){\$v[\$p[\"name\"]]=ltrim(\$p[\"version\"],\"v\");} echo \$v[\"filament/filament\"],\" \",\$v[\"filament/upgrade\"],\" \",\$v[\"livewire/livewire\"],PHP_EOL; exit(version_compare(\$v[\"filament/filament\"],\"5.12.2\",\">=\") && version_compare(\$v[\"filament/upgrade\"],\"5.12.2\",\">=\") && version_compare(\$v[\"livewire/livewire\"],\"4.4.9\",\">=\") ? 0 : 1);"'` (el lock quedó en Filament ≥ 5.12.2 y Livewire ≥ 4.4.9)
- Rojo (uno por causa, registra el punto de partida):
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512 1 --rojo '~/bin/carga-segura seg-f512-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/Ubicacion/PuntoMarcadoEnElMapaTest.php tests/Feature/GateMfaLivewireTest.php tests/Feature/IngresoConElMismoTrabajoTest.php'`
  Si alguno de los tres archivos sale VERDE acá, parar y reportarlo: el diagnóstico de esa causa estaría mal.

Commit: `git commit --only -m "deps(filament): 5.12.2 con Livewire 4.4.9 y sus assets publicados" -- composer.lock public/css/filament public/js/filament public/fonts/filament [otros publicados que cambiaron]`.

## Tarea 2 — Las coordenadas que pone el servidor validan como el texto que son (causa A)

Archivos: `app/Filament/Componentes/UbicacionEnGraneros.php`, `app/Filament/Resources/Incidentes/Schemas/IncidenteForm.php`, `app/Filament/Resources/Procedimientos/Schemas/ProcedimientoForm.php`. Test nuevo: `tests/Unit/CoordenadaParaValidarTest.php`.

1. En `UbicacionEnGraneros`, junto a `coordenadaRedondeada()` (`:204-210`), agregar:

```php
    /**
     * Para VALIDAR, no para guardar: la coordenada que puso el servidor (el
     * mapa, «Buscar calle», el registro al editar) es un número en el estado,
     * y desde Filament 5.12 un `TextInput` de texto exige una cadena (#21091).
     * Se mide como el texto que la persona ve en el campo, con los 7 decimales
     * de la columna. Lo que no es número pasa intacto: lo juzgan las reglas.
     */
    public static function coordenadaParaValidar(mixed $estado): mixed
    {
        return is_int($estado) || is_float($estado)
            ? number_format((float) $estado, 7, '.', '')
            : $estado;
    }
```

2. En los CUATRO campos (`IncidenteForm.php:348` y `:359`, `ProcedimientoForm.php:98` y `:109`), agregar a la cadena, inmediatamente antes de `->dehydrateStateUsing(...)`:

```php
                        ->mutateStateForValidationUsing(fn (mixed $state): mixed => UbicacionEnGraneros::coordenadaParaValidar($state))
```

   `mutateStateForValidationUsing()` existe en 5.11.3 y en 5.12.2 (`packages/schemas/src/Components/Concerns/HasState.php`) y solo afecta lo que ve el validador: `Schema::getState()` repone el estado crudo después de validar, así que `dehydrateStateUsing` sigue recibiendo el número y el estado del componente no cambia (lo exige `PuntoMarcadoEnElMapaTest.php:59-64`).
3. NO se hace nada de esto: `->numeric()` en los campos (cambia el `type`, agrega `NumberStateCast` y la regla `numeric`, y rompe el pegado del par «lat, lng»), pasar a texto los `$set(...)`, subclasificar `TextInput`, tocar `reglaDeCoordenada()` o `CoordenadaEscrita`.
4. Actualizar el docblock de `reglaDeCoordenada()` (`:152-163`) con una línea: el número que pone el servidor llega a la regla ya como texto (`coordenadaParaValidar`).

Test nuevo, completo (`tests/Unit/CoordenadaParaValidarTest.php`):

```php
<?php

declare(strict_types=1);

use App\Filament\Componentes\UbicacionEnGraneros;
use App\Support\Ubicacion\CoordenadaEscrita;

it('el número que pone el servidor se valida como texto, con los 7 decimales de la columna', function (int|float $numero, string $texto) {
    $paraValidar = UbicacionEnGraneros::coordenadaParaValidar($numero);

    expect($paraValidar)->toBe($texto)
        // y `CoordenadaEscrita`, que es quien lo interpreta en la regla, lee el mismo número
        ->and(CoordenadaEscrita::numero($paraValidar))->toBe(round((float) $numero, 7));
})->with([
    'punto del mapa' => [-34.0672346, '-34.0672346'],
    'centro de calle' => [-70.7271, '-70.7271000'],
    'entero' => [-34, '-34.0000000'],
    'muy chico, sin notación científica' => [0.00001, '0.0000100'],
]);

it('lo que no es número pasa intacto: lo juzgan las reglas del campo', function (mixed $estado) {
    expect(UbicacionEnGraneros::coordenadaParaValidar($estado))->toBe($estado);
})->with([
    'texto escrito' => ['-34,0672'],
    'par pegado' => ['-34.0672, -70.7271'],
    'vacío' => [''],
    'nulo' => [null],
    'arreglo de un envío manipulado' => [['x']],
]);
```

Los 30 tests existentes del diagnóstico (causa A) son el rojo y NO se tocan.

Verificación:
- Rojo, con el test nuevo ya escrito y ANTES de tocar `app/`:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512 2 --rojo '~/bin/carga-segura seg-f512-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Unit/CoordenadaParaValidarTest.php tests/Feature/Ubicacion/PuntoMarcadoEnElMapaTest.php tests/Feature/Ubicacion/UbicacionDelProcedimientoTest.php'`
- Verde, después:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512 2 '~/bin/carga-segura seg-f512-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Unit/CoordenadaParaValidarTest.php tests/Feature/Calles/IncidenteConCalleTest.php tests/Feature/GuardarUbicacionDelIncidenteTest.php tests/Feature/IncidenteCreadoTest.php tests/Feature/IncidenteFormDatosDelReportanteTest.php tests/Feature/ProcedimientoResourceTest.php tests/Feature/TelefonoDelReportanteEnElPanelTest.php tests/Feature/Ubicacion/PuntoMarcadoEnElMapaTest.php tests/Feature/Ubicacion/UbicacionDelProcedimientoTest.php tests/Feature/UbicarDesdeLaBandejaTest.php'`
- `VERIFICAR 2 '~/bin/carga-segura seg-f512-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`

Commit: `fix(panel): la coordenada que pone el servidor valida como texto (Filament 5.12 exige cadena en los campos de texto)`.

## Tarea 3 — Los tests que fabrican un snapshot «montado en otra ruta» firman también su contexto de ruta (causa B)

Solo `tests/`. Ninguna aserción cambia; cambia el armado del snapshot.

1. En `tests/Pest.php`, junto a los demás helpers globales, agregar (más `use Illuminate\Http\Request;` arriba: hoy `tests/Pest.php` no lo importa):

```php
/**
 * El contexto de ruta que Livewire (4.4.9 en adelante) firma en cada snapshot
 * (`memo.route`) y compara, en cada actualización, con la ruta que calza con
 * `memo.path`: si no coinciden responde 404 antes de aplicar ningún
 * middleware. Un test que fabrica «el snapshot de un componente montado en
 * $ruta» tiene que firmar las dos cosas, como hace una página real.
 *
 * Falla con NotFoundHttpException si $ruta no existe: a propósito.
 *
 * @return array{uri: string, domain: string|null}
 */
function contextoDeRutaLivewire(string $ruta, string $metodo = 'GET'): array
{
    $encontrada = app('router')->getRoutes()->match(Request::create('/'.ltrim($ruta, '/'), $metodo));

    return ['uri' => $encontrada->uri(), 'domain' => $encontrada->getDomain()];
}
```

2. En los cuatro armados, agregar UNA línea después de la que fija `memo.method` y antes del `unset($snapshot['checksum'])`:
   - `tests/Feature/GateMfaLivewireTest.php:58` → `$snapshot['memo']['route'] = contextoDeRutaLivewire($path, $metodo);`
   - `tests/Feature/MetodoFuerte/GestionConSesionDebilTest.php:84` → `$snapshot['memo']['route'] = contextoDeRutaLivewire($ruta);`
   - `tests/Feature/MetodoFuerte/InscripcionObligadaTest.php:100` → `$snapshot['memo']['route'] = contextoDeRutaLivewire($ruta);`
   - `tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php:50` → `$snapshot['memo']['route'] = contextoDeRutaLivewire('admin/incidentes');`
   `memo.origin` NO se toca: lo puso `Livewire::test()` con el mismo host que usa después `postJson()`.
3. Actualizar el comentario de cabecera de `GateMfaLivewireTest.php` (`:17-40`) con un punto 3: desde Livewire 4.4.9 el snapshot firma `origin` y `route`, y por eso el helper fija también `memo.route`.
4. En `reporte.md`, anotar el código de estado que devuelven ahora los dos tests de `GateMfaLivewireTest.php:81-98` (los de `not->toBe(302)`): con el 404 pasaban en falso. Se espera 200. No se cambian sus aserciones en este carril.
5. **Si después de esto algún test sigue rojo con un estado distinto del que afirma** (en especial `PollDelPanelConLaSesionVencidaTest.php:83`, que afirma 403 y cuyo comentario dice «lo que da hoy con el middleware real es esto»): NO cambiar la aserción ni tocar middleware de la app. Es un cambio real de comportamiento de Livewire 4.4.9 (`Utils::applyMiddleware` ahora devuelve la respuesta de cualquier middleware persistente que corta, no solo las redirecciones). Dejar en `reporte.md` el test, el estado esperado, el recibido, la cabecera `Location` si la hay y qué middleware respondió, y cerrar la tarea como bloqueada por decisión (ver `## Decisión pendiente`, D2).

Verificación:
- Rojo, antes de tocar los tests:
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512 3 --rojo '~/bin/carga-segura seg-f512-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/GateMfaLivewireTest.php tests/Feature/MetodoFuerte/GestionConSesionDebilTest.php tests/Feature/MetodoFuerte/InscripcionObligadaTest.php tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php'`
- Verde, después: el mismo comando sin `--rojo`.

Commit: `test(livewire): el snapshot fabricado firma su contexto de ruta (Livewire 4.4.9 rechaza con 404 el que no coincide)`.

## Tarea 4 — La clave que no es texto sigue llegando a la comprobación de credenciales del panel (causa C)

Opción conservadora de D1 (ver `## Decisión pendiente`): se conserva EXACTAMENTE el comportamiento de hoy y no se toca ningún test.

Archivo: `app/Filament/Pages/Auth/Ingresar.php`. Agregar, después de `getEmailFormComponent()` (`:165-171`):

```php
    /**
     * El campo de la contraseña, sin el corte temprano de Filament 5.12.
     *
     * Desde 5.12 (#21091) el campo de fábrica valida que la clave sea texto y
     * rechaza un array -un envío manipulado- al validar, con el error en la
     * contraseña y sin comprobar nada. Acá ese envío sigue el MISMO camino que
     * una clave equivocada: llega a la comprobación de credenciales, gasta la
     * misma comprobación de hash exista o no la cuenta (`ComprobacionDeClave`)
     * y responde el mismo error en el correo. Una sola respuesta para todo
     * rechazo, también para éste (IngresoConElMismoTrabajoTest).
     *
     * Solo cambia lo que ve el VALIDADOR: el estado crudo sigue siendo lo que
     * llegó, y `ComprobacionDeClave::calza()` nunca lo trata como texto.
     */
    protected function getPasswordFormComponent(): Component
    {
        /** @var TextInput $campo */
        $campo = parent::getPasswordFormComponent();

        return $campo->mutateStateForValidationUsing(
            fn (mixed $state): mixed => is_string($state) || $state === null ? $state : 'no-es-texto',
        );
    }
```

- `null` y el texto vacío pasan intactos: `required` los sigue rechazando como hoy.
- Nada más de `Ingresar` cambia (en particular `authenticate()` y `rateLimit()`).

Test de aceptación (existente, NO se toca): `tests/Feature/IngresoConElMismoTrabajoTest.php:95-101`, dataset `panel`.

Verificación:
- Rojo, antes: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512 4 --rojo '~/bin/carga-segura seg-f512-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/IngresoConElMismoTrabajoTest.php'`
- Verde, después: el mismo comando sin `--rojo`, y además
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512 4 '~/bin/carga-segura seg-f512-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/IngresoConElMismoTrabajoTest.php tests/Feature/TiempoDelIngresoTest.php'` (`TiempoDelIngresoTest` mide el mismo camino en CPU con las rondas de producción).
- `VERIFICAR 4 '~/bin/carga-segura seg-f512-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`

Commit: `fix(ingreso): la clave que no es texto sigue el mismo camino que una clave equivocada (Filament 5.12 la cortaba al validar)`.

## Verificación final

`VERIFICAR final` con cada uno de:
- Suite completa: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512 final '~/bin/carga-segura seg-f512-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512'` → 0 failed. Comparar el total con la línea base de 5.11.3 (470 tests en la corrida de referencia más los 9 casos nuevos de `CoordenadaParaValidarTest`).
- `VERIFICAR final '~/bin/carga-segura seg-f512-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'` (solo la configuración del proyecto; nunca sobre rutas de tests).
- `VERIFICAR final 'composer audit --locked'`
- `VERIFICAR final 'red-team-fuzzer .'`
- `VERIFICAR final 'universal-pattern-detector --with-semgrep .'`

Después de construir, comprobar que el constructor no tocó la skill ni el arnés (`git -C ~/.claude/skills/minimax-con-arquitecto-claude status --short`).

## Decisión pendiente

**D1 — ¿El panel adopta el corte temprano de Filament para una clave que no es texto?** (no bloquea el carril)
- Hoy (y con la Tarea 4): un envío manipulado con la clave como array recorre el mismo camino que una clave equivocada: una comprobación de hash y el error en el correo.
- Filament 5.12 de fábrica: lo corta al validar, con el error «debe ser una cadena» en la contraseña y sin hashear; upstream lo fija con su propio test. También es igual exista o no la cuenta, así que no abre un oráculo.
- La Tarea 4 conserva lo de hoy porque es lo que no cambia comportamiento ni tests. Si César prefiere el de fábrica: se elimina `getPasswordFormComponent()` de `Ingresar` y hay que reescribir la puerta `panel` de `IngresoConElMismoTrabajoTest.php:72` y `:95-101` (error en `data.password`, `costos === []`). Eso es cambiar una aserción de seguridad: lo decide César, no el constructor.

**D2 — Solo si aparece en la Tarea 3, punto 5.** Si con Livewire 4.4.9 una actualización del panel con la sesión vencida deja de responder 403 (por ejemplo, porque un middleware persistente que antes era ignorado ahora corta con su propia respuesta), qué estado es el correcto para `PollDelPanelConLaSesionVencidaTest.php:83` lo decide César con la evidencia del `reporte.md`. Lo que no puede cambiar en ningún caso: la sesión queda como invitada (`:85`) y la respuesta no trae el folio (`:88`).

## Fuera de alcance

- Subir otras dependencias (el resto de la lista de `seg-deps-menores` va en su carril), restricciones de `composer.json`, npm.
- Adoptar funciones nuevas de 5.12 (estado diferido, `ValidatePanelOrigin` por dominio, middleware persistente de verificación de correo): la app no usa tenancy, dominios por panel ni verificación de correo de Filament.
- Reforzar las aserciones `not->toBe(302)` de `GateMfaLivewireTest.php:81-98` (se reporta su estado; endurecerlas es otro carril).
- Aplicar `string` o conversiones a otros campos: el barrido no encontró más campos de texto con estado numérico.
- `laravel-muni-mfa` y demás paquetes `muni/*`. Otros sistemas municipales que suban a Filament 5.12 (control-acceso, dispositivos, rrhh…) tendrán las causas A y B si tienen campos de texto con estado numérico o tests con snapshots fabricados: avisar, no tocar acá.
- Push, PR, merge, despliegue.

## Crítica del plan

- **Lo que está probado**: la causa A y la C, leyendo el diff de `v5.11.3...v5.12.2` (commit `6e05b1a0`, sus tests y su doc) contra el código de la app; que el 404 de la causa B no puede salir de otro sitio que `ValidatePanelOrigin` o Livewire (únicos `abort(404)` nuevos en el camino de una actualización), y que Livewire 4.4.9 lo produce para un snapshot con `memo.route` de una ruta y `memo.path` de otra.
- **Lo que NO se ejecutó**: no se reprodujo nada con 5.12.2 instalado (el worktree no tiene `vendor/` y la cola de `carga-segura` no dio turno para un proyecto de prueba). En particular no está comprobado en ejecución que (a) con `memo.route` corregido los 9 tests den exactamente los estados que afirman, y (b) `ValidatePanelOrigin` no agregue un 404 propio para el snapshot de `ListIncidentes` tomado fuera de una ruta del panel y reenviado como `admin/incidentes`. Por eso la Tarea 1 registra el rojo por causa y la Tarea 3 trae el punto 5 con salida explícita en vez de permiso para ajustar aserciones.
- Riesgo de la Tarea 2: `number_format(…, 7)` redondea para VALIDAR a los 7 decimales de la columna; un valor guardado con más precisión no existe (`decimal(10,7)`), y lo que se guarda sigue saliendo del estado crudo por `coordenadaRedondeada()`.
- Riesgo de la Tarea 4: depende de que `Schema::getState()` siga reponiendo el estado crudo tras validar (comentado así en `packages/schemas/src/Concerns/HasState.php` de 5.12.2). Si un parche futuro lo cambia, `IngresoConElMismoTrabajoTest` lo detecta.
- La Tarea 1 deja un commit con la suite roja a propósito (el rojo de las tareas 2–4): la rama no se integra hasta la verificación final.
- Se sella con crítica (no es mecánico: toca validación del panel y la pantalla de ingreso; zona sensible → la aprobación queda provisional hasta `confirmar`).

PLAN_LISTO
