# seg-filtro-sector — la lista de Incidentes del panel se filtra por sector

Rama `feature/incidentes-filtro-sector` desde `origin/develop` @ `ed21d6f8`, en `/home/cesar/ai-worktrees/seg-filtro-sector`. Sin push (lo hace el arquitecto). Ítem 21 de `/home/cesar/Dev/reports/muni/seguridad-pendientes-20261126.md` (línea 31), que cita `traspaso-dev-c9-20261124.md` §3.5 y §6 («Filtro por sector en Incidentes, después de #318 y #324») y la decisión (b) de César en su §4: «sector, después».

## Diagnóstico

- **Los prerrequisitos ya entraron.** #318, #323 y #324 están en `origin/develop` (merges `5fde9089`, `ccc9d303`, `8ecf7d06`). El carril ya no espera a nadie.
- **Cómo se modela el sector.** No hay modelo ni tabla de sectores: es una columna de texto libre, `calles.sector` (`string(80)`, nulable; `database/migrations/2026_09_22_110000_crear_calles.php`), que la supervisión carga «a mano en el panel» (decisión F9). El incidente NO lleva sector: lleva `incidentes.calle_id` (nulable, `nullOnDelete`; `database/migrations/2026_11_24_110000_add_calle_id_a_incidentes.php`, cuyo comentario dice «el sector del incidente se lee desde la calle, no se copia» y que el índice de la llave foránea «es el que usará el filtro por sector»). Relación `Incidente::calle()` en `app/Models/Incidente.php:473`. No se deriva de coordenadas.
- **De dónde sale `calle_id`.** Del autocompletado del panel o de `ReconocedorDeCalle::desdeDireccion()` (`app/Support/Calles/ReconocedorDeCalle.php`), solo con coincidencia exacta; sin certeza queda `null` (`app/Models/Incidente.php:264-273`). Además `incidentes:anonimizar-denunciantes` lo vuelve a `null` en los cerrados fuera de plazo que no son de cámara (`app/Console/Commands/AnonimizarDenunciantes.php:123-130`), y los incidentes anteriores a #324 nunca lo tuvieron (el relleno en producción está prohibido, mismo comentario de la migración). Es decir: «sin sector» es hoy la mayoría del histórico, no una rareza.
- **El filtro no existe.** `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:308-372` declara `estado`, `prioridad`, `desenlace`, `tipo_incidente_id`, `movil` y la papelera. Ninguno toca `calle` ni `sector`.
- **El comentario de `IncidenteForm.php:280-282` no es un pendiente del filtro.** Habla del parámetro «sector» del geocodificador (no pasarle la comuna dos veces a Nominatim). El informe lo cita como la única mención; no se toca.
- **Patrón a seguir, ya en el repo.**
  - `app/Filament/Resources/Calles/Tables/CallesTable.php:48-61`: `SelectFilter::make('sector')` con opciones `[Calle::SIN_SECTOR => 'Sin sector'] + Calle::sectores()` y `->query()` propio. `Calle::SIN_SECTOR` (`app/Models/Calle.php:44`) y `Calle::sectores()` (`app/Models/Calle.php:86-99`, distintos, no nulos, no vacíos, ordenados) ya existen «para sugerirlos y filtrar por ellos».
  - `IncidentesTable.php:347-362`: el filtro `movil`, nativo, de una sola opción, con las opciones guardadas en una variable mientras dura la tabla (Filament las pide más de una vez por petición) y `->query()` con `whereHas`.
- **API de Filament.** `composer.lock` de la rama fija `filament/tables` v5.11.3. El worktree no tiene `vendor/`; se leyó la fuente de v5.10.2 del checkout principal (`vendor/filament/tables/src/Filters/SelectFilter.php`, `Filters/Concerns/InteractsWithTableQuery.php`, `Concerns/HasFilters.php`, `Testing/TestsFilters.php`): `SelectFilter` es nativo por omisión (`$isNative = true`), `->query(Closure)` recibe `$query` y `$data` (`$data['value']` cuando no es múltiple) y `filterTable('nombre', $valor)` escribe `tableFilters.nombre = ['value' => $valor]` tras comprobar que el filtro existe. Sin diferencias conocidas entre 5.10 y 5.11 en estos métodos; el constructor lo confirma al instalar `vendor/`.
- **Todos los filtros comparten UN grupo `where`.** `HasFilters::applyFiltersToTableQuery()` (líneas 194-205 de esa fuente) aplica cada filtro dentro del mismo `$query->where(function …)`. Un `orWhere` suelto en un filtro se combinaría con los demás filtros (por ejemplo, anularía el de estado). Por eso «Sin sector» se escribe con una sola cláusula, sin `OR` (ver Tarea 1).
- **Autorización.** La tabla parte de `IncidenteResource::getEloquentQuery()` (`app/Filament/Resources/Incidentes/IncidenteResource.php:76-87`), que aplica `AlcanceDeIncidentes::aplicar()` (`app/Support/Despacho/AlcanceDeIncidentes.php:91-101`): quien es solo «Gestión de riesgo» ve únicamente el grupo «Emergencias». El filtro solo AGREGA condiciones dentro del grupo de filtros, así que no puede ampliar ese alcance. Las opciones salen del catálogo de calles (nombres de barrios, dato no personal y ya público en la denuncia ciudadana), no de los incidentes: la lista de opciones no revela si existe un incidente fuera del alcance. El valor elegido viaja como parámetro enlazado (`where('sector', $valor)`), nunca concatenado; un valor que no es un sector simplemente no encuentra filas.
- **Tests de referencia.** `tests/Feature/Panel/FiltroDeMovilEnIncidentesTest.php` (patrón `Livewire::actingAs(...)->test(ListIncidentes::class, ['activeTab' => 'todos'])->filterTable(...)`, alcance de gestión de riesgo, conteo de consultas). Ese test exige que `movil` vaya justo después de `tipo_incidente_id`: el filtro nuevo va DESPUÉS de `movil`. `tests/Feature/SelectoresCortosSonNativosTest.php` prohíbe `->searchable(` en cualquier `SelectFilter` fuera de su lista: el filtro nuevo no lo lleva.
- **Persistencia.** `AdminPanelProvider.php:86-89` ya recuerda filtros por sesión (decisión (c)); el filtro nuevo lo hereda sin código.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es un filtro más en una lista de filtros, con el mismo molde que `movil` y que el filtro de sector de Calles. La única decisión de forma es sacarlo a un método privado estático (`filtroDeSector()`), como ya se hace con `restaurar()` en el mismo archivo, para no engordar `configure()`.

## Decisión pendiente

Ninguna bloquea la construcción; se construye con los valores por omisión de abajo y César puede cambiarlos después.

1. **Qué es «sector» cuando el incidente no tiene calle.** Por omisión (lo más conservador): el incidente NO pertenece a ningún sector y aparece solo bajo la opción «Sin sector», junto con los de calles que todavía no tienen sector cargado. No se adivina el sector desde las coordenadas ni desde el texto de la dirección (misma regla de «solo coincidencia exacta» de `ReconocedorDeCalle`). Consecuencia que César debe conocer: casi todo el histórico (anterior a #324 y lo ya anonimizado) cae en «Sin sector».
2. **Una opción o varias.** Por omisión: una sola (como `movil` y como el filtro de Calles). Varias a la vez complica «Sin sector» y nadie lo pidió.
3. **Columna «Sector» en la tabla.** Por omisión: no se agrega (la tabla tiene candado de ancho, `IncidentesTablaCabeEnLaPantallaTest`). El filtro activo se ve en el indicador de Filament («Sector: Centro»).

## Prerrequisito del worktree

El worktree no tiene `vendor/` y `seg-test.sh` ejecuta `./vendor/bin/pest` desde él. Antes de la Tarea 1, dentro del worktree: `~/bin/carga-segura seg-fsector-composer -- composer install --no-interaction --no-progress` (instala lo del lock; NUNCA `composer update`, NUNCA copiar `vendor/` de otra rama). Si falla por credenciales de paquetes privados, se reporta el error tal cual y no se improvisa. `git status --short` debe quedar vacío después.

## Tarea 1 — El filtro «Sector» en la lista de Incidentes

Archivo: `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php`. Test nuevo: `tests/Feature/Panel/FiltroDeSectorEnIncidentesTest.php`.

1. Se agrega `use App\Models\Calle;` (en orden alfabético con los demás `use`).
2. En `->filters([...])`, entre el filtro `movil` y `TrashedFilter`, se agrega `self::filtroDeSector(),`.
3. Método nuevo `private static function filtroDeSector(): SelectFilter`, con su comentario (en español, explicando el porqué):
   - `SelectFilter::make('sector')->label('Sector')`. Nativo (por omisión) y sin `->searchable()` ni `->multiple()`.
   - Opciones: `[Calle::SIN_SECTOR => 'Sin sector'] + Calle::sectores()`, guardadas en una variable local capturada por referencia (`$sectores ??= …`), igual que `$moviles`, para que sea UNA consulta por petición.
   - `->query(function (Builder $query, array $data): Builder { … })`:
     - `$sector = $data['value'] ?? null;` Si no es `string` ni `int`, o es `''`, devuelve `$query` sin tocar (un arreglo u otra cosa en el estado de Livewire no filtra ni revienta en este código). Se convierte a `string` (PHP vuelve `int` las claves numéricas de un arreglo: un sector llamado «12» llega como entero).
     - Si es `Calle::SIN_SECTOR`: `$query->whereDoesntHave('calle', fn (Builder $calle): Builder => $calle->whereNotNull('sector')->where('sector', '!=', ''))`. Una sola cláusula, sin `OR`: cubre el incidente sin calle, la calle con sector `null` y la calle con sector vacío, que es exactamente el complemento de `Calle::sectores()`.
     - Si no: `$query->whereHas('calle', fn (Builder $calle): Builder => $calle->where('sector', $sector))`.
   - El comentario del método dice: que el sector se lee desde la calle y no se copia; que «Sin sector» incluye a los incidentes sin calle (anteriores a #324, sin coincidencia exacta o ya anonimizados); por qué no hay `OR` (todos los filtros comparten un grupo `where`); y que el alcance por rol lo pone la consulta del recurso, no el filtro.
4. No se agrega `with('calle')`: la tabla no muestra la calle y `whereHas`/`whereDoesntHave` son subconsultas, no cargas por fila.
5. No se toca `CallesTable`, `Calle`, `Incidente`, migraciones ni el formulario.

Test de aceptación, completo (se escribe ANTES del cambio y debe quedar en rojo: `filterTable('sector', …)` falla porque el filtro no existe):

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Filament\Resources\Incidentes\Pages\ListIncidentes;
use App\Models\Calle;
use App\Models\Incidente;
use App\Models\TipoIncidente;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Database\Seeders\TiposIncidenteSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Livewire\Livewire;

uses(RefreshDatabase::class);

/*
 * El filtro «Sector» de la lista de incidentes (decisión (b) de César,
 * traspaso dev-c9). El incidente no guarda sector: lo lee de su calle
 * (`incidentes.calle_id` → `calles.sector`). Un incidente sin calle, o con una
 * calle a la que nadie le cargó el sector, no es de ningún sector: aparece
 * sólo bajo «Sin sector».
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    $this->seed(TiposIncidenteSeeder::class);
    conSegundoFactorSuperado();

    $this->operador = usuarioConRol(Roles::OPERADOR);
});

function calleDelSector(?string $sector): Calle
{
    return Calle::factory()->create(['sector' => $sector]);
}

/**
 * Un incidente en esa calle, o sin calle. La dirección es fija y no coincide
 * con ninguna calle del catálogo: así la calle sale SÓLO de `calle_id` y no
 * del reconocimiento por texto.
 *
 * @param  array<string, mixed>  $atributos
 */
function incidenteEnLaCalle(?Calle $calle, array $atributos = []): Incidente
{
    return Incidente::factory()->create(array_merge([
        'direccion' => 'Sin referencia',
        'calle_id' => $calle?->id,
    ], $atributos));
}

it('filtrar por un sector deja sólo los incidentes de las calles de ese sector', function () {
    $centro = calleDelSector('Centro');
    $otraDelCentro = calleDelSector('Centro');
    $quinotos = calleDelSector('Villa Los Quinotos');

    $enCentro = incidenteEnLaCalle($centro);
    $tambienEnCentro = incidenteEnLaCalle($otraDelCentro);
    $enQuinotos = incidenteEnLaCalle($quinotos);
    $sinCalle = incidenteEnLaCalle(null);

    expect($enCentro->fresh()->calle_id)->toBe($centro->id)
        ->and($sinCalle->fresh()->calle_id)->toBeNull();

    Livewire::actingAs($this->operador)
        ->test(ListIncidentes::class, ['activeTab' => 'todos'])
        ->assertCanSeeTableRecords([$enCentro, $tambienEnCentro, $enQuinotos, $sinCalle])
        ->filterTable('sector', 'Centro')
        ->assertCanSeeTableRecords([$enCentro, $tambienEnCentro])
        ->assertCanNotSeeTableRecords([$enQuinotos, $sinCalle]);
});

it('«Sin sector» deja los que no tienen calle y los de calles sin sector cargado', function () {
    $enCentro = incidenteEnLaCalle(calleDelSector('Centro'));
    $sinCalle = incidenteEnLaCalle(null);
    $calleSinSector = incidenteEnLaCalle(calleDelSector(null));
    $calleConSectorVacio = incidenteEnLaCalle(calleDelSector(''));

    Livewire::actingAs($this->operador)
        ->test(ListIncidentes::class, ['activeTab' => 'todos'])
        ->filterTable('sector', Calle::SIN_SECTOR)
        ->assertCanSeeTableRecords([$sinCalle, $calleSinSector, $calleConSectorVacio])
        ->assertCanNotSeeTableRecords([$enCentro]);
});

it('sin elegir un sector, el filtro no filtra', function () {
    $enCentro = incidenteEnLaCalle(calleDelSector('Centro'));
    $sinCalle = incidenteEnLaCalle(null);

    Livewire::actingAs($this->operador)
        ->test(ListIncidentes::class, ['activeTab' => 'todos'])
        ->filterTable('sector', null)
        ->assertCanSeeTableRecords([$enCentro, $sinCalle]);
});

it('se llama «Sector», va después del filtro de móvil y ofrece «Sin sector» y los sectores del catálogo en orden', function () {
    calleDelSector('Villa Los Quinotos');
    calleDelSector('Centro');
    calleDelSector('Centro');
    calleDelSector(null);
    calleDelSector('');

    $filtros = Livewire::actingAs($this->operador)->test(ListIncidentes::class)->instance()->getTable()->getFilters();
    $nombres = array_keys($filtros);

    expect($filtros)->toHaveKey('sector')
        ->and($filtros['sector']->getLabel())->toBe('Sector')
        ->and(array_search('sector', $nombres, true))->toBe(array_search('movil', $nombres, true) + 1)
        ->and($filtros['sector']->isMultiple())->toBeFalse()
        ->and($filtros['sector']->getOptions())->toBe([
            Calle::SIN_SECTOR => 'Sin sector',
            'Centro' => 'Centro',
            'Villa Los Quinotos' => 'Villa Los Quinotos',
        ]);
});

it('el filtro respeta el alcance: gestión de riesgo sigue sin ver lo que no es una emergencia', function () {
    $deTipo = fn (string $codigo): array => ['tipo_incidente_id' => TipoIncidente::where('codigo', $codigo)->sole()->id];
    $centro = calleDelSector('Centro');

    $incendioEnCentro = incidenteEnLaCalle($centro, $deTipo('incendio_estructural'));
    $roboEnCentro = incidenteEnLaCalle($centro, $deTipo('robo'));
    $incendioSinCalle = incidenteEnLaCalle(null, $deTipo('incendio_estructural'));
    $roboSinCalle = incidenteEnLaCalle(null, $deTipo('robo'));

    $gestion = usuarioConRol(Roles::GESTION_RIESGO);

    Livewire::actingAs($gestion)
        ->test(ListIncidentes::class, ['activeTab' => 'todos'])
        ->filterTable('sector', 'Centro')
        ->assertCanSeeTableRecords([$incendioEnCentro])
        ->assertCanNotSeeTableRecords([$roboEnCentro, $incendioSinCalle, $roboSinCalle]);

    Livewire::actingAs($gestion)
        ->test(ListIncidentes::class, ['activeTab' => 'todos'])
        ->filterTable('sector', Calle::SIN_SECTOR)
        ->assertCanSeeTableRecords([$incendioSinCalle])
        ->assertCanNotSeeTableRecords([$roboSinCalle, $incendioEnCentro, $roboEnCentro]);
});

it('«Sin sector» se suma a los otros filtros: no los anula', function () {
    $pendienteSinCalle = incidenteEnLaCalle(null, ['estado' => EstadoIncidente::Pendiente]);
    $resueltoSinCalle = incidenteEnLaCalle(null, ['estado' => EstadoIncidente::Resuelto]);
    $pendienteEnCentro = incidenteEnLaCalle(calleDelSector('Centro'), ['estado' => EstadoIncidente::Pendiente]);

    Livewire::actingAs($this->operador)
        ->test(ListIncidentes::class, ['activeTab' => 'todos'])
        ->filterTable('estado', [EstadoIncidente::Pendiente])
        ->filterTable('sector', Calle::SIN_SECTOR)
        ->assertCanSeeTableRecords([$pendienteSinCalle])
        ->assertCanNotSeeTableRecords([$resueltoSinCalle, $pendienteEnCentro]);
});

it('un valor que no es un sector no muestra nada ni rompe la tabla', function () {
    $enCentro = incidenteEnLaCalle(calleDelSector('Centro'));
    $sinCalle = incidenteEnLaCalle(null);

    Livewire::actingAs($this->operador)
        ->test(ListIncidentes::class, ['activeTab' => 'todos'])
        ->filterTable('sector', "Centro' OR '1'='1")
        ->assertOk()
        ->assertCanNotSeeTableRecords([$enCentro, $sinCalle]);
});

/**
 * Las consultas de renderizar la lista con el filtro de un sector puesto.
 *
 * @return list<string>
 */
function consultasConElFiltroDeSector(User $usuario, string $sector): array
{
    $componente = Livewire::actingAs($usuario)->test(ListIncidentes::class, ['activeTab' => 'todos']);

    $sql = [];
    DB::listen(function ($consulta) use (&$sql): void {
        $sql[] = $consulta->sql;
    });

    $componente->filterTable('sector', $sector)->assertOk();

    return $sql;
}

it('con el filtro puesto la tabla no consulta por fila', function () {
    $centro = calleDelSector('Centro');

    foreach (range(1, 2) as $i) {
        incidenteEnLaCalle($centro);
    }

    $conPocos = count(consultasConElFiltroDeSector($this->operador, 'Centro'));

    foreach (range(1, 6) as $i) {
        incidenteEnLaCalle($centro);
    }

    expect(count(consultasConElFiltroDeSector($this->operador, 'Centro')) - $conPocos)->toBeLessThanOrEqual(2);
});

it('las opciones del filtro salen de una sola consulta', function () {
    $centro = calleDelSector('Centro');
    calleDelSector('Villa Los Quinotos');
    incidenteEnLaCalle($centro);

    $deOpciones = array_filter(
        consultasConElFiltroDeSector($this->operador, 'Centro'),
        fn (string $s): bool => str_contains($s, 'select distinct') && str_contains($s, 'from `calles`') && str_contains($s, 'order by `sector`'),
    );

    expect($deOpciones)->toHaveCount(1);
});
```

Notas para el constructor sobre el test:
- Los nombres `calleDelSector`, `incidenteEnLaCalle` y `consultasConElFiltroDeSector` no existen en `tests/` (comprobado): Pest carga todas las funciones en el mismo espacio y un nombre repetido es un fatal.
- Si el test «una sola consulta» falla porque el SQL real de `Calle::sectores()` no dice literalmente `select distinct` (se ajusta el texto buscado al SQL que se ve, sin debilitar el `toHaveCount(1)`), se anota en el informe. Cualquier otro test que no pase NO se ajusta: se corrige el código.
- No se cambia ningún test existente. Si `FiltroDeMovilEnIncidentesTest` se pone rojo, el filtro quedó en el lugar equivocado.

Verificación:
- ANTES del cambio en `IncidentesTable.php`, con el test ya escrito: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filtro-sector 1 --rojo '~/bin/carga-segura seg-fsector-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filtro-sector tests/Feature/Panel/FiltroDeSectorEnIncidentesTest.php'`
- Después: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filtro-sector 1 '~/bin/carga-segura seg-fsector-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filtro-sector tests/Feature/Panel/FiltroDeSectorEnIncidentesTest.php tests/Feature/Panel/FiltroDeMovilEnIncidentesTest.php tests/Feature/SelectoresCortosSonNativosTest.php'`

Commit local (sin atribución a la IA): `git commit --only -- app/Filament/Resources/Incidentes/Tables/IncidentesTable.php tests/Feature/Panel/FiltroDeSectorEnIncidentesTest.php` con mensaje en español, por ejemplo «Incidentes: filtro por sector de la calle (decisión (b) del panel)».

## Tarea 2 — CHANGELOG

Archivo: `CHANGELOG.md`, sección `## [Sin publicar]` → `### Agregado` (ya existe; se agrega al final de esa lista, sin tocar las demás entradas):

```
- **Filtro «Sector» en la lista de Incidentes.** Filtra por el sector de la calle del incidente (el que la supervisión carga en Calles). «Sin sector» reúne los incidentes sin calle reconocida —los anteriores al catálogo de calles y los ya anonimizados incluidos— y los de calles que aún no tienen sector. Respeta el alcance de cada rol. **Al desplegar:** nada (sin migraciones ni variables).
```

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filtro-sector 2 '~/bin/carga-segura seg-fsector-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filtro-sector tests/Feature/DocumentacionAlDiaTest.php'`

Commit local: `git commit --only -- CHANGELOG.md`.

## Verificación final

Todo con `verificar.sh seg-filtro-sector final`, desde el worktree:

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filtro-sector final '~/bin/carga-segura seg-fsector-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filtro-sector tests/Feature/Panel/FiltroDeSectorEnIncidentesTest.php tests/Feature/Panel/FiltroDeMovilEnIncidentesTest.php tests/Feature/Panel/TablasRecuerdanLaSesionTest.php tests/Feature/Panel/OrdenDeIncidentesTest.php tests/Feature/IncidentesTablaPorPestanaTest.php tests/Feature/IncidentesTablaCabeEnLaPantallaTest.php tests/Feature/SelectoresCortosSonNativosTest.php tests/Feature/GestionDeRiesgoTest.php tests/Feature/Calles/CatalogoDeCallesTest.php tests/Feature/DocumentacionAlDiaTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filtro-sector final '~/bin/carga-segura seg-fsector-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'` (configuración del proyecto; nunca sobre rutas de tests).
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filtro-sector final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filtro-sector final 'universal-pattern-detector --with-semgrep .'`

No se corre la suite completa (la corre el CI). Nunca `pkill`. No se lee `.env`.

Queda SIN verificar en este carril, y se dice en el informe: la vista en navegador (el `<select>` nativo en el desplegable de filtros, claro y oscuro, escritorio y móvil, teclado). La hace el arquitecto con chrome-devtools sobre develop integrado, junto con la revisión visual pendiente del traspaso dev-c9 §3.3.

## Fuera de alcance

- Columna «Sector» o «Calle» en la tabla de Incidentes, y agrupar o exportar por sector.
- Que los contadores de las pestañas reflejen el filtro: hoy no reflejan ningún filtro (`ListIncidentes::conteos()` cuenta sobre el alcance, no sobre la tabla filtrada).
- Rellenar `calle_id` en el histórico (`incidentes:reconocer-calles` sigue prohibido en producción) o derivar el sector de las coordenadas.
- Un catálogo de sectores propio (tabla, modelo, permisos): el sector sigue siendo texto libre en `calles`.
- El filtro por sector en el muro, el mapa operativo, la consola o la API de terreno.
- El comentario de `IncidenteForm.php:280-282` (es del geocodificador) y cualquier cambio en `CallesTable`, `Calle`, `Incidente` o migraciones.
- Los demás puntos del ítem 21 (exportar, fecha por defecto, app de terreno, sellado de sesiones, deuda de triangulación).
- Push, PR y merge.

## Crítica del plan

- **«Sin sector» va a traer casi todo el histórico.** Es correcto y conservador, pero puede leerse como «el filtro no sirve» durante las primeras semanas. Está dicho en el CHANGELOG y en la decisión pendiente 1; el valor real del filtro crece a medida que la supervisión carga sectores en Calles.
- **El sector es texto libre.** «Centro» y «centro » son dos sectores distintos para el filtro, igual que ya lo son en el filtro de Calles. Normalizarlo es otro carril (toca datos cargados a mano).
- **El sector se lee hoy, no el del día del hecho.** Si la supervisión cambia el sector de una calle, sus incidentes viejos cambian de sector en el filtro. Es la consecuencia buscada de «se lee desde la calle, no se copia», pero conviene saberlo antes de usar el filtro para estadística.
- **Rendimiento.** `whereHas`/`whereDoesntHave` son subconsultas correlacionadas sobre `incidentes.calle_id` (indexado por la llave foránea) y `calles` (unos cientos de filas, `sector` sin índice). A esa escala no hace falta índice; si el catálogo creciera mucho, se revisa. El test de «no consulta por fila» cubre el N+1, no el plan de ejecución.
- **Estado manipulado en Livewire.** El código ignora un valor que no sea texto o entero, pero un arreglo en `tableFilters.sector.value` puede hacer fallar el indicador del propio Filament antes de llegar acá (igual que en `movil` y en los demás filtros simples existentes): sería un error 500 para quien manipula su propia petición, sin fuga de datos. No se prueba ni se arregla en este carril.
- **Versión de Filament leída.** La fuente consultada es 5.10.2 (checkout principal) y la rama fija 5.11.3. La API usada es la misma que ya usan `movil` y el filtro de Calles en esta rama, así que el riesgo es bajo; si algún método difiere, el rojo/verde de la Tarea 1 lo muestra.
- **Un test depende del SQL literal** («una sola consulta»). Es el mismo estilo del test de `movil`; la nota de la Tarea 1 acota cómo ajustarlo sin vaciarlo.
- **No se ejecutó nada.** Este plan se escribió leyendo el código; ningún test de acá se corrió. La dirección fija `'Sin referencia'` y el paso de `calle_id` por la fábrica se apoyan en la lectura de `Incidente::reconocerCalleAlGuardar()`; la primera aserción del primer test (`fresh()->calle_id`) existe para delatar si esa lectura fue incorrecta.

PLAN_LISTO
