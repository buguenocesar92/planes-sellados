# Plan

Widget «Resumen de hoy» en el escritorio del panel admin: lo que pasó HOY, para que el administrador sepa qué revisar
sin abrir cada lista (pedido de César, punto g del orden del panel admin). Respeta el alcance del usuario y no agrega
N+1.

## Diagnóstico (develop)

- Escritorio: `app/Filament/Pages/Dashboard.php` (`getWidgets()` :33-43); los widgets se descubren con
  `->discoverWidgets(in: app_path('Filament/Widgets'))` (`app/Providers/Filament/AdminPanelProvider.php:472-473`).
- Patrón a seguir: `app/Filament/Widgets/ResumenOperativo.php` — `StatsOverviewWidget`, `HasWidgetShield` (permiso
  `widget_resumen_operativo`), `canView()` que lo oculta con `consola-react` o si
  `AlcanceDeIncidentes::soloEmergencias()`, `$pollingInterval = '30s'`, listeners de Echo
  (`echo-private:central,.incidente.*` → `$refresh`), conteos con
  `AlcanceDeIncidentes::aplicar(Incidente::query(), AlcanceDeIncidentes::usuario())`.
- Permisos: `database/seeders/RolesSeeder.php` `asignarPermisosDelDominio()` → lista `$lectura` (:74-97, incluye
  `widget_resumen_operativo`), repartida a OPERADOR, SUPERVISOR y JEFATURA. El seeder corre en cada despliegue.
- `Incidente`: `created_at`, `resuelto_en`, `cancelado_en`, `estado` (`EstadoIncidente`: `sin_confirmar`, `pendiente`,
  `asignado`, `aceptado`, `en_sitio`, `resuelto`, `cancelado`), `latitud`/`longitud` nulables. `Procedimiento`:
  `iniciado_en`. Zona: `config('app.timezone')` = `America/Santiago`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Un widget más con el patrón del existente.

## Tarea 1 — `ResumenDeHoy`

`app/Filament/Widgets/ResumenDeHoy.php` (`StatsOverviewWidget`, `HasWidgetShield`, mismo `canView()` que
`ResumenOperativo`, `$heading = 'Resumen de hoy'`, `$pollingInterval = '60s'`, mismos listeners de Echo,
`protected static ?int $sort = 2`):

- `public static function conteos(): array` con UNA sola consulta de agregados sobre incidentes (con
  `AlcanceDeIncidentes::aplicar(...)`), usando `selectRaw` con `SUM(CASE ...)` y límites de día calculados en PHP en
  `config('app.timezone')` ([hoy 00:00, mañana 00:00)):
  - `recibidos_hoy`: `created_at` hoy.
  - `cerrados_hoy`: `resuelto_en` hoy o `cancelado_en` hoy.
  - `abiertos`: estado en `sin_confirmar`, `pendiente`, `asignado`, `aceptado`, `en_sitio` (cualquier fecha).
  - `sin_ubicacion`: abiertos con `latitud` o `longitud` nulos.
  - y una segunda consulta (una sola) para `procedimientos_hoy`: `Procedimiento::whereBetween('iniciado_en', ...)` —
    si procedimientos tiene alcance propio en su Resource, aplícalo igual; si no tiene, déjalo como está (no inventes
    alcance) y dilo en `reporte.md`.
- `getStats()`: cuatro o cinco `Stat` con etiqueta en castellano, `icon()` heroicon outline, `description()` corta y
  `url()` a la lista correspondiente del panel (`IncidenteResource::getUrl('index')` con la pestaña o filtro que ya
  exista; si no existe el filtro, solo la lista). El color nunca es el único portador de información (WCAG 1.4.1).
- `RolesSeeder`: agregar `'widget_resumen_de_hoy'` junto a `'widget_resumen_operativo'` en `$lectura`, con un comentario
  de una línea.

Tests en `tests/Feature/Widgets/ResumenDeHoyTest.php` (patrón de los tests de `ResumenOperativo` si existen; buscar con
`git grep -l ResumenOperativo tests`):
1. Con tiempo congelado (America/Santiago), los cuatro conteos de incidentes cuentan bien: incluyen las 00:00 y 23:59
   de hoy, excluyen ayer 23:59 y mañana 00:00.
2. `sin_ubicacion` cuenta solo abiertos sin coordenadas (un cerrado sin coordenadas no cuenta).
3. Alcance: un usuario `soloEmergencias` (rol GESTION_RIESGO solo) ve solo incidentes del grupo Emergencias en los
   conteos (y `canView()` es false, como `ResumenOperativo`).
4. `conteos()` de incidentes hace UNA consulta (`DB::enableQueryLog()`/`DB::getQueryLog()` o `expectsDatabaseQueryCount`
   si existe en el proyecto): incidentes ≤ 1 consulta, procedimientos ≤ 1.
5. El widget aparece en el escritorio para un OPERADOR (render del Dashboard con el permiso sembrado) y no para un rol
   sin el permiso.

Verificación (en el entorno aislado de Seguridad que usaron los carriles anteriores — contenedor propio con MariaDB,
`DB_DATABASE=sistema_test`, nunca el `app` del checkout principal —, **solo el archivo de test filtrado, sin
`--parallel`**: el Xeon está con poca memoria):

```bash
bash "$S/verificar.sh" resumen-de-hoy 1 --rojo '<pest aislado> tests/Feature/Widgets/ResumenDeHoyTest.php'
bash "$S/verificar.sh" resumen-de-hoy 1 '<pest aislado> tests/Feature/Widgets/ResumenDeHoyTest.php'
```

Commit: `feat(panel): widget «Resumen de hoy» en el escritorio, con el alcance del usuario y una consulta`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" resumen-de-hoy final '<comando>'`, todos con exit 0:

```bash
<pest aislado> tests/Feature/Widgets/ResumenDeHoyTest.php
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

**No corras la suite completa ni Playwright ni el emulador** (OOM en el Xeon): la suite la valida el CI en la PR.
Una línea al CHANGELOG.

## Fuera de alcance

- Pestañas, filtros, badges y orden de las tablas (otros carriles).
- `IncidenteForm` y `EditIncidente` (los toca dev-10).
- Cambiar `ResumenOperativo`.

PLAN_LISTO
