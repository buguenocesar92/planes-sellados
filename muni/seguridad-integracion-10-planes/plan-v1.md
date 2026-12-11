# Plan

Cerrar la release `release/claude-integracion-10-20261124`: unir #326 (`c76c2a28`), #327 (`1a1ef5d0`) y #329 (`242ac30b`), conciliando los conflictos con #322/#325/#330 ya unidos, y dejar migraciones y tests coherentes con el conjunto.

Crítica DeepSeek omitida (`ARQ_CRITICA_PLAN=0`): sin saldo. Ya unidos en la rama, cada uno con veredicto APROBADO propio: #331, #305, #317, #322, #325, #330, #311, #310, #314, #318, #319, #323, #321 (unión de listas en el ejemplo de entorno) y #324 (`8ecf7d06`, unión de dos closures de `booted()` en `app/Models/Incidente.php:212-240`: `deleted` de proximidad y `saving` de calle; revisar también).

## Diagnóstico

- `app/Http/Controllers/Api/PatrulleroController.php:692-860`: #326 trae `guardarEvidenciaDeReserva()` privada y decide con `SelectorDeFuente`; la rama ya trae `Vehiculo::registrarEvidenciaDeReserva()` (`app/Models/Vehiculo.php:548`, candado del móvil como primera sentencia, #325) y la geocerca (`leerLaGeocercaAntesDeLaTransaccion`, `rastroDeLaRespuesta`, #330). Quedarse con la función privada de #326 desharía el arreglo del 1020.
- `app/Models/Vehiculo.php`: los dos lados cambian `registrarRastro()`: zona (geocerca) y `PosicionVigenteCambio`/rumbo/precisión en caché (dotación). Son independientes: van las dos.
- Precisión: `precisionReportada()` quedó duplicada con reglas distintas (#330: entero, acota a 5000, acepta 0; #326: decimal, descarta 0 y >5000).
- `resources/app-terreno/terreno-nativo.js`, `tipos.ts`, `resources/js/consola/sala/{store.ts,useSalaEnVivo.ts}`, `tests/Feature/AvisoEnVivoConBroadcasterCaidoTest.php`, `CHANGELOG.md`: uniones.
- `app/Models/Incidente.php` (#327): tercer closure de `booted()`. `composer.json`/`composer.lock` (#329): shared `^1.26` con ui `^0.23`.
- Dos pares de migraciones nuevas comparten fecha: `2026_11_24_100000` (calles #324 y códigos de consulta #329) y `2026_11_24_120000` (avisos de proximidad #322 e índice de RUT #327).
- #319 (`tests/Feature/Panel/OrdenarPorColumnaTest.php`) siembra registros de otros días y #323 hace arrancar tablas en «Hoy» y agrupadas por día.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es conciliar ramas ya aprobadas; la Strategy de #326 (`SelectorDeFuente`) se conserva tal cual y no se agrega ninguna estructura.

## Reglas comunes

- Merge con `git merge --no-ff -m "integra #N en la release de integración 10" <sha>`. Los hooks quedan ACTIVOS: nada de `--no-verify` ni `core.hooksPath`. Si un hook falla, se corrige la causa. El hook de commit corre PHPStan: lanzar el commit con `flock /tmp/claude-1000/pesado-seg.lock`.
- Nunca push, rebase, stash, cambio de rama, `pkill`, ni tocar contenedores o worktrees ajenos. Nada paralelo en Pest.
- Pest SIEMPRE con `flock /tmp/claude-1000/pesado-seg.lock /home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" …` (base propia del worktree). No pasar un archivo y su carpeta a la vez.
- Los tests de ambos lados deben quedar verdes; no se debilita ninguno. Toda línea de test cambiada se declara en el reporte con su porqué.
- Si conciliar exige una decisión de comportamiento que no esté aquí: `git merge --abort`, escribirlo en `bloqueo.md` y parar esa tarea.
- Mensajes en español sin atribución a IA. Arreglos posteriores al merge en commit aparte `fix(integracion): …`.

## Tarea 1

Unir #326 (`c76c2a28`).

1. Controlador: la decisión viene de `$this->fuentes->para($turno)->decidir(...)`. Los puntos que no mueven van a `Vehiculo::registrarEvidenciaDeReserva()`; `guardarEvidenciaDeReserva()` se elimina. Se conservan `leerLaGeocercaAntesDeLaTransaccion()` antes de la transacción en `ubicacion()` y `ubicacionLote()` y `rastroDeLaRespuesta($turno)` en las respuestas. Dentro de la transacción la PRIMERA sentencia es el candado del móvil: `decidir()` y toda lectura quedan fuera, antes.
2. Precisión: un solo `precisionReportada(mixed): ?float` que entrega el número finito ≥ 0 sin acotar. La columna y la zona (#330) redondean y acotan a 5000 al escribir (`Vehiculo`); la fusión, la caché y `PosicionVigente` (#326) tratan 0 y > 5000 como «sin dato». Cada regla en un solo lugar.
3. `registrarRastro()`: primero el estado de zona (geocerca), luego precisión/rumbo en caché y `PosicionVigenteCambio`, luego difusión y `RevisarProximidad`. El rumbo no se guarda en la base; la precisión sólo con la geocerca encendida. Docblocks unidos y exactos.
4. App: `reportarUbicacion(lat, lng, capturadoEn, lectura = {})`; `precision_m` es `Math.round(accuracy)` si es finito y ≥ 0; `rumbo` si es finito. Una sola declaración de `precision_m` en `tipos.ts`. `dejaPasarElPunto` y la reserva se conservan.
5. `store.ts`: `atrasadoHoras` y `aPie`. `useSalaEnVivo.ts`: `.dotacion.a_pie`, `.dotacion.separada` y `escucharAvisosDeProximidad(canal)`. Test de broadcaster: unión de la lista de eventos. CHANGELOG: ambos.
6. Regenerar los tipos TypeScript con el comando del repo si difieren.

Test de aceptación nuevo `tests/Feature/Integracion/DotacionConGeocercaYProximidadTest.php` (escribirlo tal cual; se admite ajustar sólo lo que el linter exija):

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Events\PosicionVigenteCambio;
use App\Jobs\RevisarProximidad;
use App\Models\PosicionVehiculo;
use App\Models\Turno;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Queue;
use Laravel\Pennant\Feature;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * La dotación en el mapa (#326), la geocerca (#330), el aviso por proximidad
 * (#322) y el candado del móvil (#325) encendidos a la vez.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    $this->conductor = usuarioConRol(Roles::PATRULLERO);
    $this->acompanante = usuarioConRol(Roles::PATRULLERO);
    $this->vehiculo = Vehiculo::factory()->create(['ultima_lat' => null, 'ultima_lng' => null, 'ultima_actualizacion' => null]);
    $this->turno = Turno::abrir([
        [$this->conductor, RolOcupante::Conductor],
        [$this->acompanante, RolOcupante::Acompanante],
    ], $this->vehiculo, usuarioConRol(Roles::OPERADOR));
    $this->turno->update(['iniciado_en' => now()->subHours(4)]);

    foreach (['dotacion-en-el-mapa', 'geocerca-de-terreno', 'aviso-por-proximidad'] as $interruptor) {
        Feature::activate($interruptor);
    }
});

it('el punto que mueve y el que queda de evidencia guardan su precisión, y sólo el primero anuncia y encola', function () {
    Event::fake([PosicionVigenteCambio::class]);
    Queue::fake([RevisarProximidad::class]);

    Sanctum::actingAs($this->conductor, ['terreno']);
    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0660, 'longitud' => -70.7271, 'capturado_en' => now()->toIso8601String(), 'precision_m' => 20.4, 'rumbo' => 90])->assertOk();

    // Más que el antirrebote de proximidad (10 s) y menos que el silencio de la fuente (45 s).
    $this->travel(15)->seconds();
    Sanctum::actingAs($this->acompanante, ['terreno']);
    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0670, 'longitud' => -70.7271, 'capturado_en' => now()->toIso8601String(), 'precision_m' => 12.6])->assertOk();

    expect(PosicionVehiculo::query()->orderBy('registrado_en')->pluck('precision_m')->all())->toBe([20, 13])
        ->and($this->vehiculo->refresh()->ultima_lat)->toBe(-34.0660);
    Event::assertDispatchedTimes(PosicionVigenteCambio::class, 1);
    Queue::assertPushed(RevisarProximidad::class, 1);
});

it('una precisión de 0 o sobre 5000 m se guarda acotada pero no cuenta como dato de la posición vigente', function (int $enviada, int $guardada) {
    Sanctum::actingAs($this->conductor, ['terreno']);
    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0660, 'longitud' => -70.7271, 'capturado_en' => now()->toIso8601String(), 'precision_m' => $enviada])->assertOk();

    expect(PosicionVehiculo::query()->sole()->precision_m)->toBe($guardada)
        ->and($this->vehiculo->refresh()->posicionVigente()?->precisionM)->toBeNull();
})->with(['cero' => [0, 0], 'enorme' => [7000, 5000]]);

it('la primera consulta dentro de la transacción del rastro es el candado del móvil', function (string $ruta, array $cuerpo) {
    $base = DB::transactionLevel();
    $primeras = [];
    $pendiente = false;
    DB::beforeExecuting(function (string $sql) use (&$primeras, &$pendiente, $base): void {
        if (DB::transactionLevel() <= $base) {
            $pendiente = true;

            return;
        }

        if ($pendiente && ! str_starts_with(strtolower($sql), 'savepoint')) {
            $primeras[] = strtolower($sql);
            $pendiente = false;
        }
    });

    Sanctum::actingAs($this->conductor, ['terreno']);
    $this->postJson($ruta, $cuerpo())->assertOk();

    expect($primeras)->not->toBeEmpty();
    $delRastro = array_values(array_filter($primeras, fn (string $sql): bool => str_contains($sql, 'vehiculos')));
    expect($delRastro)->not->toBeEmpty()
        ->and($delRastro[0])->toContain('for update');
})->with([
    'punto suelto' => ['/api/patrullero/ubicacion', [fn () => fn (): array => ['latitud' => -34.0660, 'longitud' => -70.7271, 'capturado_en' => now()->toIso8601String()]]],
    'lote' => ['/api/patrullero/ubicacion/lote', [fn () => fn (): array => ['puntos' => [['latitud' => -34.0660, 'longitud' => -70.7271, 'capturado_en' => now()->toIso8601String()]]]]],
]);
```

Si el dataset con closures no resuelve como está escrito, usar un `match` por ruta dentro del test, conservando las afirmaciones. El tercer test no reemplaza a `CandadoDelMovilAntesDeLeerTest`: ése manda.

Verificación (registrar con número 1):

```bash
flock /tmp/claude-1000/pesado-seg.lock /home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="Dotacion|Candado|Geocerca|Proximidad|Rastro|Posicion|AvisoEnVivo|ApiPatrullero|EstadoDeZona|IngresoEnLaZona" tests/Feature
flock /tmp/claude-1000/pesado-seg.lock npx vitest run resources/js/consola resources/app-terreno
npx tsc --noEmit
```

## Tarea 2

Unir #327 (`1a1ef5d0`) y #329 (`242ac30b`).

1. `Incidente::booted()`: los tres closures separados (proximidad `deleted`, calle `saving`, índice de RUT `saving`). Ejemplo de entorno: ambos bloques.
2. Composer: shared `^1.26` y ui `^0.23`; partir del `composer.lock` de la rama y actualizar SOLO `muni-graneros/laravel-muni-shared` a v1.26.0 (`composer update muni-graneros/laravel-muni-shared --no-scripts --no-interaction`, con la credencial ya disponible). `web-auth/webauthn-lib` 5.3.17, `web-token/jwt-library` 4.2.8, `laravel-muni-mfa` v1.26.3 y `laravel-muni-ui` v0.23.0 no cambian. Al cerrar, `git diff 8ecf7d06 -- composer.lock` sólo muestra shared y el hash, y `composer validate` pasa.
3. Anonimización: la de #329 y la de #327 conviven (posición redondeada, índice de RUT borrado, códigos vencidos borrados) en la misma corrida. Si un incidente anonimizado conserva `calle_id` (#324), comprobar qué hacía #324 y NO cambiarlo; informarlo en el reporte.

Verificación (número 2):

```bash
flock /tmp/claude-1000/pesado-seg.lock /home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="Busqueda|Indice|Anonimiz|Codigo|Emergencia|Denuncia|Calle|Publico|Proximidad|Interruptor" tests/Feature
composer validate --no-check-publish
composer audit --locked
```

## Tarea 3

Coherencia del conjunto.

1. Migraciones: renombrar con `git mv` `2026_11_24_100000_crear_codigos_de_consulta.php` a `2026_11_24_180000_crear_codigos_de_consulta.php` y `2026_11_24_120000_agregar_reportante_rut_indice_a_incidentes.php` a `2026_11_24_180100_agregar_reportante_rut_indice_a_incidentes.php`; `2026_11_24_120100_indice_de_patente_confirmada_en_procedimiento_fotos.php` a `2026_11_24_180200_…`. Ninguna se desplegó. Contenido intacto; actualizar las referencias al nombre.
2. #319 con #323: si `OrdenarPorColumnaTest` falla, el test quita el filtro por defecto como lo haría la persona (`removeTableFilters()`), y donde la tabla agrupa por día comprueba el orden dentro de un mismo día, sin dejar de exigir orden exacto asc y desc. No se cambia el código de las tablas ni se elimina ningún caso.
3. Listas y conteos que fijan tests (permisos, interruptores, rutas, README, horario de tareas) en verde con la unión.
4. Alcance: la búsqueda global (#327) usa el alcance de incidentes y procedimientos vigente (#311). Comprobarlo con los tests de ambos; si no hay ninguno que una los dos, agregar en `tests/Feature/Busqueda/` uno que pruebe que quien sólo tiene gestión de riesgo no encuentra por patente un procedimiento fuera de su alcance.

Verificación (número 3):

```bash
flock /tmp/claude-1000/pesado-seg.lock /home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --filter="OrdenarPorColumna|TablasRecuerdan|Panel|Shield|Permisos|Interruptor|Alcance|Busqueda|Migraci" tests/Feature
```

## Tarea final

Cada comando con `verificar.sh integracion-10 final`:

```bash
flock /tmp/claude-1000/pesado-seg.lock ./vendor/bin/pint --test
flock /tmp/claude-1000/pesado-seg.lock ./vendor/bin/phpstan analyse --memory-limit=2G
flock /tmp/claude-1000/pesado-seg.lock npx tsc --noEmit
composer audit --locked
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

`reporte.md`: por merge, la salida de `git show --remerge-diff <merge>` (resolución exacta, también la de `a40f25eb` y `8ecf7d06`) y el porqué; tests cambiados; migraciones del conjunto en orden; comandos y variables nuevas. La suite completa y el migrate desde cero los corre el arquitecto después.

## Fuera de alcance

- Cambios de comportamiento que no sean conciliar; #316, #315, #328, #312, #313, #295; push, PR, despliegue, workflows, secretos.

PLAN_LISTO
