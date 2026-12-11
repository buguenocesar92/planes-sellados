# Plan

Panel admin de seguridad-graneros: que las tablas operativas muestren primero lo más reciente, filtren por fecha con atajos («Hoy» por defecto donde corresponde), recuerden filtros y orden durante la sesión, y que el menú lateral se ordene en grupos con sentido. Es el pedido de César (opción A, puntos a–k), decidido por dev-b4.

Hay dos decisiones previas:
- (c) La persistencia dura solo la sesión.
- (b) Sector queda fuera.

`IncidentesTable` y `ListIncidentes` van en otro carril. No se tocan aquí.

## Diagnóstico (develop)

- `composer.json:32` declara `"muni-graneros/laravel-muni-ui": "^0.22"`, y `composer.lock:5765-5770` fija la v0.22.0. La v0.23.0 ya está publicada, con tag y release; trae `Muni\Ui\Filament\Tablas\FiltroDeFecha`:
  - `FiltroDeFecha::make(string $columna = 'created_at', ?string $nombre = null): Filter` arranca en «Todo».
  - `FiltroDeFecha::desdeHoy(...)` arranca en «Hoy».
  - Atajos: `todo`, `hoy`, `ayer`, `semana`, `mes` y `rango`.
  - El filtro se llama `fecha` por omisión. Su formulario lleva el campo `atajo` y, para el rango, `desde` y `hasta`.
  - Guarda el atajo y no la fecha. Por eso «Hoy» persistido en sesión sigue siendo hoy al día siguiente.
  - Su README dice que el valor por defecto solo aplica en la primera visita de la sesión. Es comportamiento de Filament.
- `app/Providers/Filament/AdminPanelProvider.php:81-91` tiene `Table::configureUsing(...)` con formatos de fecha, `data-demo` y `filtersTriggerAction`. Hoy ninguna tabla usa `persistFiltersInSession`, `persistSortInSession` ni `persistSearchInSession`.
- Tablas operativas, todas en `app/Filament/Resources/`:

| Tabla | Columna de fecha | defaultSort | Filtros de fecha hoy |
|---|---|---|---|
| `Turnos/Tables/TurnosTable.php` | `iniciado_en` | `:94` desc | ninguno (`:79` estado, `:85` estado_despacho) |
| `Procedimientos/Tables/ProcedimientosTable.php` | `iniciado_en` | `:89` desc | ninguno (`:70-84`) |
| `ActivityResource.php` (tabla inline) | `created_at` | `:133` desc | ninguno (`:156` event, `:157` log_name) |
| `RespuestasDelVecino/Tables/RespuestasDelVecinoTable.php` | `created_at` | `:26` desc | ninguno (`:56`, `:59`) |
| `CargaCombustibles/Tables/CargaCombustiblesTable.php` | `cargado_en` | `:57` desc | `:50` Filter `periodo` propio (desde/hasta) |
| `MantencionesVehiculo/Tables/MantencionesVehiculoTable.php` | `fecha` (date) | `:70` desc | `:61` Filter `periodo` propio |

- `Procedimientos/Tables/ProcedimientosConEvidenciaTable.php` (`:62` desc) la usan los relation managers de las fichas de turno e incidente. No se toca.
- Hoy ninguna tabla usa `->groups(` ni `defaultGroup`.
- Navegación: todos usan la propiedad `$navigationGroup`. `AdminPanelProvider` no define `navigationGroups(` (panel en `:184`, plugin Shield con `->navigationGroup('Administración')` en `:476`, resources y pages en `:462-471`).
  - «Seguridad Pública» agrupa hoy:
    - Resources: Incidentes, ItemInventarios, PlantillasCierre, MantencionesVehiculo, Procedimientos, TipoIncidentes, Turnos, RespuestasDelVecino, CargaCombustibles, TipoProcedimientos y Vehiculos.
    - Pages: `Despacho`, `ReporteOperacion`, `ReporteTendencias`, `MapaOperativo`, `TableroDeGestion` y `AcreditarEdadArcop`.
  - «Administración» agrupa `UserResource:63`, `ActivityResource:27` y Shield.
  - «Sistema» agrupa `OnboardingTourResource:38`, `Pages/InterruptoresDelSistema.php:59` y `Pages/SaludDelSistema.php:55`.
- Tests de tablas: el patrón es `Livewire::actingAs($user)->test(ListX::class)->assertCanSeeTableRecords([...], inOrder: true)` con `filterTable` y `sortTable`. La plantilla del orden es `tests/Feature/Panel/AuditoriaOrdenadaPorFechaTest.php`. Las tablas operativas ya tienen tests que crean registros de días pasados:
  - `CargaCombustiblesTablaTest.php`
  - `MantencionVehiculoResourceTest.php`
  - `Vecino/BandejaDeRespuestasTest.php`
  - `SinLazyLoadingTest.php`
  - `ProcedimientosEnLaFicha*Test.php`
  - `Panel/Auditoria*Test.php`
  - `Trazabilidad/LecturaDeFichaEnLaSalaTest.php`

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es configuración de tablas con una pieza ya publicada en muni-ui.

## Tarea 1 — muni-ui 0.23 y persistencia por sesión

- Sube a `"muni-graneros/laravel-muni-ui": "^0.23"` y corre `composer update muni-graneros/laravel-muni-ui muni-graneros/laravel-muni-mfa` solo para esos dos paquetes. Antes arma `COMPOSER_AUTH` desde `gh auth token --user muni-graneros`, sin imprimirlo.
  - laravel-muni-mfa **v1.26.3** es obligatoria: la v1.26.2 no acepta muni-ui 0.23. El arquitecto revisó el diff v1.26.2→v1.26.3 y solo amplía la restricción `muni-graneros/laravel-muni-ui` a `|| ^0.23` en `composer.json`, más su test y el CHANGELOG del paquete. No cambia código de MFA.
  - En `composer.lock` solo pueden cambiar el bloque de muni-ui (v0.22.0 → v0.23.0), el de muni-mfa (v1.26.2 → v1.26.3) y el `content-hash`.
  - Si cambia cualquier otro paquete, detente y explícalo en `reporte.md`.
- En `Table::configureUsing` (`AdminPanelProvider.php:81-91`) agrega `->persistFiltersInSession()`, `->persistSortInSession()` y `->persistSearchInSession()`, con un comentario de una línea: decisión (c), solo por sesión. Las columnas ya se persisten en sesión por omisión de Filament 5. Verifícalo en `vendor/filament/tables` y dilo en el comentario.
- Tests en `tests/Feature/Panel/TablasRecuerdanLaSesionTest.php`:
  1. En `ListTurnos`: `filterTable('estado', ...)`. Luego una segunda instancia `Livewire::test(ListTurnos::class)` en la MISMA sesión arranca con ese filtro aplicado. Usa `assertTableFilterExists` o el estado `tableFilters`, el que exista en Filament 5.10; revisa el vendor.
  2. Lo mismo con `sortTable('iniciado_en', 'asc')` en `ListProcedimientos`: la segunda instancia conserva el orden asc (`inOrder`).
  3. Con una sesión nueva (otro usuario o `session()->flush()`) vuelven los valores por defecto.

Verificación (entorno aislado de Seguridad: contenedor propio con MariaDB y `DB_DATABASE=sistema_test`, nunca el `app` del checkout principal; **solo archivos filtrados, sin `--parallel`**):

```bash
bash "$S/verificar.sh" tablas-panel 1 --rojo '<pest aislado> tests/Feature/Panel/TablasRecuerdanLaSesionTest.php'
bash "$S/verificar.sh" tablas-panel 1 '<pest aislado> tests/Feature/Panel/TablasRecuerdanLaSesionTest.php'
bash "$S/verificar.sh" tablas-panel 1 'grep -q "\"muni-graneros/laravel-muni-ui\": \"\^0.23\"" composer.json && test -f vendor/muni-graneros/laravel-muni-ui/src/Filament/Tablas/FiltroDeFecha.php'
```

Commit: `feat(panel): las tablas recuerdan filtros, orden y búsqueda durante la sesión; muni-ui 0.23`.

## Tarea 2 — filtro de fecha en las tablas operativas

- `TurnosTable`: `FiltroDeFecha::desdeHoy('iniciado_en')` como PRIMER filtro.
- `ProcedimientosTable`: `FiltroDeFecha::desdeHoy('iniciado_en')`, también primero.
- `ActivityResource` (tabla): `FiltroDeFecha::desdeHoy('created_at')`.
- `RespuestasDelVecinoTable`: `FiltroDeFecha::make('created_at')`, que arranca en «Todo». Es una bandeja de moderación y un «Hoy» por defecto escondería pendientes de días anteriores. Explícalo en un comentario de una línea.
- `CargaCombustiblesTable` y `MantencionesVehiculoTable`: NO cambian su filtro `periodo`, que tiene sus tests. Queda fuera.
- Los `defaultSort` desc de esas tablas ya están. No los cambies.
- Tests existentes que se rompan porque crean registros de días anteriores y ahora el filtro «Hoy» los esconde: corrígelos SOLO agregando `->filterTable('fecha', ['atajo' => 'todo'])` (o la forma que use Filament 5.10 para un filtro con esquema; revisa el vendor) antes de la aserción, o creando los registros hoy. Nunca borres ni debilites una aserción. Lista en `reporte.md` cada test tocado y por qué.
- Tests nuevos en `tests/Feature/Panel/FiltroDeFechaEnTablasOperativasTest.php`, con tiempo congelado en America/Santiago:
  1. `ListTurnos` sin filtrar muestra un turno iniciado hoy a las 08:00 y NO uno de ayer a las 23:30.
  2. Con `atajo` = `todo` muestra ambos, y lo más reciente primero (`inOrder`).
  3. Lo mismo para `ListProcedimientos` y para `ListActivities`, con una entrada de `activity_log` de ayer y una de hoy.
  4. `ListRespuestasDelVecino` sin filtrar muestra una respuesta de hace 3 días. Con `atajo` = `hoy`, no la muestra.
  5. `atajo` = `ayer` en `ListTurnos` muestra solo el de ayer.

Verificación:

```bash
bash "$S/verificar.sh" tablas-panel 2 --rojo '<pest aislado> tests/Feature/Panel/FiltroDeFechaEnTablasOperativasTest.php'
bash "$S/verificar.sh" tablas-panel 2 '<pest aislado> tests/Feature/Panel/FiltroDeFechaEnTablasOperativasTest.php tests/Feature/Panel tests/Feature/Vecino tests/Feature/SinLazyLoadingTest.php tests/Feature/ProcedimientosEnLaFichaDelIncidenteTest.php tests/Feature/ProcedimientosEnLaFichaDelTurnoTest.php tests/Feature/Trazabilidad/LecturaDeFichaEnLaSalaTest.php'
```

Commit: `feat(panel): turnos, procedimientos y auditoría arrancan en «Hoy»; respuestas del vecino con filtro de fecha`.

## Tarea 3 — agrupar por día en turnos y procedimientos

- `TurnosTable` y `ProcedimientosTable` (no `ProcedimientosConEvidenciaTable`): `->groups([Group::make('iniciado_en')->label('Día')->date()->collapsible()])` y `->defaultGroup('iniciado_en')`.
- El día más reciente va PRIMERO. Usa la API de `Group` de Filament 5.10 que fije la dirección (`orderQueryUsing` o la equivalente del vendor; verifícala en `vendor/filament/tables/src/Grouping/Group.php`). El título del grupo sale en formato `d-m-Y`. El usuario puede quitar la agrupación.
- Tests en `tests/Feature/Panel/AgruparPorDiaTest.php`:
  1. Con `atajo` = `todo`, `ListTurnos` lista un turno de hoy antes que uno de ayer (`inOrder`), y la tabla tiene `defaultGroup` `iniciado_en` (revisa la aserción disponible o lee `$livewire->getTable()->getGrouping()`).
  2. Lo mismo para `ListProcedimientos`.
  3. Dentro del mismo día, el más reciente primero.

Verificación:

```bash
bash "$S/verificar.sh" tablas-panel 3 --rojo '<pest aislado> tests/Feature/Panel/AgruparPorDiaTest.php'
bash "$S/verificar.sh" tablas-panel 3 '<pest aislado> tests/Feature/Panel/AgruparPorDiaTest.php tests/Feature/Panel/FiltroDeFechaEnTablasOperativasTest.php tests/Feature/SinLazyLoadingTest.php'
```

Commit: `feat(panel): turnos y procedimientos agrupados por día, el más reciente primero`.

## Tarea 4 — navegación en grupos y columnas ocultables

- `AdminPanelProvider`: `->navigationGroups([...])` en este orden: `Operación`, `Flota`, `Configuración`, `Auditoría`, `Administración`. Usa `NavigationGroup::make()`, sin íconos de grupo si los ítems ya tienen íconos (regla de Filament).
- Reasigna `$navigationGroup`:
  - **Operación**: Incidentes, Procedimientos, Turnos, RespuestasDelVecino y las Pages `Despacho`, `MapaOperativo`, `ReporteOperacion`, `ReporteTendencias` y `TableroDeGestion`.
  - **Flota**: Vehiculos, CargaCombustibles, MantencionesVehiculo e ItemInventarios.
  - **Configuración**: TipoIncidentes, TipoProcedimientos, PlantillasCierre, OnboardingTour y la Page `InterruptoresDelSistema`.
  - **Auditoría**: ActivityResource y la Page `SaludDelSistema`.
  - **Administración**: UserResource, Shield (sin cambios) y la Page `AcreditarEdadArcop`.
- Antes de cambiar nada, `git grep -n "Seguridad Pública\|'Sistema'\|navigationGroup" -- tests app resources config` para localizar tests o código que dependan de los nombres viejos. Ajústalos al nombre nuevo sin debilitar aserciones y lístalos en `reporte.md`.
- Columnas ocultables (`->toggleable()`, visibles por defecto) donde hoy ninguna lo es:
  - `TurnosTable`: `estado_despacho`, `es_mixto`, `kilometros`, `rondas_count`.
  - `RespuestasDelVecinoTable`: `calificacion`, `quiere_felicitar`.
  - Las demás columnas no cambian.
- Tests en `tests/Feature/Panel/NavegacionAgrupadaTest.php`:
  1. Para un ADMINISTRADOR, `Filament::getPanel('admin')->getNavigationGroups()` (o la API equivalente de 5.10) da exactamente ese orden de grupos.
  2. `IncidenteResource::getNavigationGroup() === 'Operación'`, `VehiculoResource` → `Flota`, `TipoIncidenteResource` → `Configuración`, `ActivityResource` → `Auditoría` y `UserResource` → `Administración`.
  3. GET `/admin` como ADMINISTRADOR da 200 y muestra «Operación» y «Flota» en el HTML.
  4. `assertTableColumnExists` más la condición de ocultable de las columnas nuevas. Revisa la aserción disponible (`assertTableColumnToggleable` o leer `isToggleable()`).

Verificación:

```bash
bash "$S/verificar.sh" tablas-panel 4 --rojo '<pest aislado> tests/Feature/Panel/NavegacionAgrupadaTest.php'
bash "$S/verificar.sh" tablas-panel 4 '<pest aislado> tests/Feature/Panel tests/Feature/Vecino'
```

Commit: `feat(panel): menú en Operación, Flota, Configuración, Auditoría y Administración; columnas ocultables`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" tablas-panel final '<comando>'`, todos con exit 0:

```bash
<pest aislado> tests/Feature/Panel tests/Feature/Vecino tests/Feature/SinLazyLoadingTest.php tests/Feature/CargaCombustiblesTablaTest.php tests/Feature/MantencionVehiculoResourceTest.php tests/Feature/ProcedimientosEnLaFichaDelIncidenteTest.php tests/Feature/ProcedimientosEnLaFichaDelTurnoTest.php tests/Feature/Trazabilidad/LecturaDeFichaEnLaSalaTest.php
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

**No corras la suite completa, Playwright ni el emulador.** El Xeon tiene poca memoria y la suite la valida el CI en la PR. **No edites CHANGELOG.md**, que lo consolida dev-b4.

## Fuera de alcance

- `IncidentesTable`, `ListIncidentes`, `IncidenteForm` y `EditIncidente`: pestañas, orden y badges de incidentes van en otro carril, y los formularios los toca dev-10.
- Los filtros `periodo` de combustible y mantenciones.
- Filtro por sector (pendiente; llega con el catálogo de calles F9).
- Exportar (carril posterior).
- Consola, sala, muro y app de terreno.
- Cambiar `RolesSeeder` o los permisos.

PLAN_LISTO
