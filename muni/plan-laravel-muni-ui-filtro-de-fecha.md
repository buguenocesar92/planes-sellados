# Plan

Una pieza reutilizable para filtrar tablas Filament 5 por fecha, con atajos y zona horaria de Chile, para que los
paneles municipales muestren «lo de hoy» y lo más reciente primero (pedido de César para el panel admin de
seguridad-graneros, que la adopta después). Versión menor nueva del paquete.

## Diagnóstico

- laravel-muni-ui (`origin/develop`, último tag `v0.22.4`, namespace `Muni\Ui\`) no tiene filtros ni columnas de tabla
  reutilizables. La única clase con `Filament\Tables` es `src/Filament/Privacidad/SolicitudResource.php`.
- Filament es `require-dev` (`filament/filament ^5.10`, `conflict` `<5.10.1`). API verificada en Filament v5.10.2:
  - `Filament\Tables\Filters\Filter::make()->schema([...])` (`Filters/Concerns/HasSchema.php:24`) y `->query(fn ($query, array $data) => ...)`
    (`Filters/Concerns/InteractsWithTableQuery.php:68`), `->indicateUsing(fn (array $data) => ...)` (`HasIndicators.php:23`).
  - **Con `schema()` propio, `Filter::default()` NO se aplica** (`HasSchema.php:53-59`): el valor por defecto va en cada
    campo (`Select::make(...)->default(...)`).
  - `persistFiltersInSession()` (`Table/Concerns/HasFilters.php:173`): con la clave en sesión, los valores por defecto
    ya no se usan (`tables/src/Concerns/InteractsWithTable.php:71-77`). Por eso el filtro guarda el ATAJO («hoy»), no
    una fecha: si guardara la fecha, al día siguiente seguiría mostrando el de ayer.
  - `DatePicker::native(false)`, `->locale()`, `->timezone()`, `->displayFormat()` (`forms/src/Components/DateTimePicker.php`).
- Tests: Pest + Orchestra Testbench (`tests/TestCase.php`, sqlite en memoria, providers de Filament registrados),
  panel de prueba `tests/Fixtures/PanelDePruebaProvider.php`, modelos y migraciones de prueba en `tests/Fixtures/`.
  `composer test` / `composer stan` / `composer lint`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una fábrica estática que arma un `Filter` de Filament; no hay
  jerarquía ni variantes que justifiquen un patrón.

## Tarea 1 — `FiltroDeFecha`

`src/Filament/Tablas/FiltroDeFecha.php`, `final class FiltroDeFecha`:

- `public static function make(string $columna = 'created_at', ?string $nombre = null): Filter` — devuelve un
  `Filter` de Filament configurado, con nombre `$nombre ?? 'fecha'` y etiqueta «Fecha».
- `public static function desdeHoy(string $columna = 'created_at', ?string $nombre = null): Filter` — igual, pero el
  atajo por defecto es «Hoy».
- Esquema del filtro:
  - `Select` `atajo` con opciones `todo` («Todo»), `hoy` («Hoy»), `ayer` («Ayer»), `semana` («Esta semana»), `mes`
    («Este mes»), `rango` («Rango»). Por defecto `todo` (o `hoy` en `desdeHoy`). No nativo, sin opción vacía.
  - `DatePicker` `desde` y `hasta`, visibles solo con `atajo === rango`, `native(false)`, `locale('es')`,
    `displayFormat('d/m/Y')`, `firstDayOfWeek(1)`, zona `self::zona()`.
- `query()`: calcula el rango en CADA consulta con `self::zona()` = `config('app.timezone') ?: 'America/Santiago'`:
  - `hoy` → [inicio de hoy, inicio de mañana); `ayer` → [inicio de ayer, inicio de hoy); `semana` → [lunes 00:00 de
    esta semana, lunes siguiente); `mes` → [día 1 00:00, día 1 del mes siguiente); `rango` → [`desde` 00:00,
    `hasta` + 1 día 00:00) usando solo los extremos presentes; `todo` → sin restricción.
  - Siempre `where($columna, '>=', $ini)->where($columna, '<', $fin)` (límite superior abierto; nunca `whereDate`).
  - `rango` con `desde` posterior a `hasta`: intercambiarlos.
- `indicateUsing()`: «Fecha: Hoy», «Fecha: Ayer», «Fecha: Esta semana», «Fecha: Este mes», «Fecha: del 01/11/2026 al
  15/11/2026»; nada con `todo`.
- Docblock: por qué guarda el atajo y no la fecha (persistencia en sesión), y que la zona sale de `app.timezone`.

Tests en `tests/Filament/FiltroDeFechaTest.php` (Testbench, con un modelo y migración de prueba con columna
`created_at` y otra `ocurrido_en`; congelar el tiempo con `$this->travelTo()` en `America/Santiago`):
1. `hoy` incluye un registro de las 00:00 y uno de las 23:59 de hoy y excluye uno de las 23:59 de ayer y uno de las
   00:00 de mañana.
2. `ayer`, `semana` (con hoy miércoles: incluye el lunes, excluye el domingo anterior) y `mes` (incluye el día 1,
   excluye el último del mes anterior).
3. `rango` con ambos extremos, solo `desde`, solo `hasta`, y con los extremos invertidos.
4. `todo` no filtra.
5. La columna es configurable (`make('ocurrido_en')` filtra por esa columna).
6. `desdeHoy()` arranca en `hoy` (el estado por defecto del formulario del filtro es `hoy`); `make()` arranca en `todo`.
7. Indicadores: los textos de arriba.
8. Con la zona `America/Santiago`, un registro de las 22:00 hora de Chile del día de hoy está dentro de «Hoy» (no se
   corre al día siguiente por UTC).

Verificación:

```bash
bash "$S/verificar.sh" filtro-de-fecha 1 --rojo './vendor/bin/pest tests/Filament/FiltroDeFechaTest.php'
bash "$S/verificar.sh" filtro-de-fecha 1 './vendor/bin/pest tests/Filament/FiltroDeFechaTest.php'
```

Salida esperada: rojo exit ≠ 0 (la clase no existe); verde exit 0.

Commit: `feat(filament): FiltroDeFecha con atajos Hoy, Ayer, Esta semana, Este mes y Rango, en la zona del sistema`.

## Tarea 2 — documentación y versión

- README: sección «Filtro de fecha para tablas Filament» con el uso (`->filters([FiltroDeFecha::desdeHoy('ocurrido_en')])`
  y `->persistFiltersInSession()`), y la advertencia de que el valor por defecto solo aplica en la primera visita de la
  sesión (comportamiento de Filament) y por eso se guarda el atajo.
- CHANGELOG: sección `## [0.23.0] - 2026-11-24` con «Añadido: `Muni\Ui\Filament\Tablas\FiltroDeFecha`».
- Commit: `docs: FiltroDeFecha y versión 0.23.0`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" filtro-de-fecha final '<comando>'`, todos con exit 0:

```bash
./vendor/bin/pest tests/Filament
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

**No corras la suite completa ni Playwright**: el Xeon está con poca memoria; el arquitecto corre el resto.

## Fuera de alcance

- Usarlo en seguridad-graneros (carril aparte).
- Tag, push, merge o release (los hace el arquitecto / dev-b4).

PLAN_LISTO
