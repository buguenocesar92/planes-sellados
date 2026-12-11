# Plan

César vio en producción que al hacer clic en el encabezado de una columna del panel admin la tabla recargaba pero no cambiaba el orden.

- La causa en `IncidentesTable` ya está corregida en la PR #318, que es otro carril.
- Este carril pone un candado con tests: en CADA tabla del panel, ordenar por una columna ordenable cambia el orden de verdad, en ascendente y en descendente.
- Si algún test revela el mismo bug en otra tabla, se corrige.

## Diagnóstico (develop)

- Un `grep` de `orderBy|orderByRaw|latest(|oldest(|reorder` en `app/Filament` (sin Widgets) no muestra otra tabla con orden forzado en `modifyQueryUsing` ni en `getEloquentQuery()`.
  - `Pages/Despacho.php:180` ordena una colección del tablero, no una tabla.
  - `ActivityResource.php:136` y `Vehiculos/Tables/VehiculosTable.php:63` tienen `sortable(query: ...)` propio. Hay que probarlos.
- Tablas con orden por defecto (el `defaultSort` lo reemplaza Filament cuando el usuario ordena):
  - Turnos `:94` y Procedimientos `:89`, por `iniciado_en` desc.
  - ActivityResource `:133`, por `created_at` desc.
  - RespuestasDelVecino `:26`, por `created_at` desc.
  - CargaCombustibles `:57`, por `cargado_en` desc.
  - MantencionesVehiculo `:70`, por `fecha` desc.
  - Vehiculos `:135`, por `codigo`.
  - TipoIncidentes `:22` y PlantillasCierre `:21`, por `orden`.
- Sin `defaultSort`: ItemInventarios, TipoProcedimientos, UserResource y OnboardingTourResource.
- Plantilla: `tests/Feature/Panel/AuditoriaOrdenadaPorFechaTest.php` (`sortTable('created_at','asc')` + `assertCanSeeTableRecords([...], inOrder: true)`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son tests de regresión.

## Tarea 1 — el orden por columna se aplica en todas las tablas

Archivo `tests/Feature/Panel/OrdenarPorColumnaTest.php`. Para cada página List de `app/Filament/Resources` EXCEPTO `ListIncidentes`, que va en la PR #318:

- Elige UNA columna `->sortable()` de la tabla que NO sea la del `defaultSort`, si existe. Si la tabla tiene una sola ordenable, usa esa. Si hay un `sortable(query: ...)` propio (Activity, Vehiculos), prueba ESA columna.
- Crea 3 registros con valores distintos en esa columna, por factory o con el patrón de los tests existentes de esa tabla.
- Usa un usuario con permisos para ver la tabla: ADMINISTRADOR, o el rol que usen los tests existentes de esa tabla.
- `sortTable('<col>', 'asc')` → `assertCanSeeTableRecords([a, b, c], inOrder: true)`.
- `sortTable('<col>', 'desc')` → `assertCanSeeTableRecords([c, b, a], inOrder: true)`.
- Usa un `dataset` de Pest o un `it` por tabla, con nombres legibles en castellano («Turnos: ordenar por kilómetros»).
- Si una tabla filtra por defecto (por ejemplo, una pestaña), ajusta el estado para que los 3 registros estén visibles. Nunca debilites la aserción del orden.
- Si algún test falla porque el orden no se aplica (el bug), corrige la tabla con el mismo arreglo de la PR #318: saca el `orderBy` de la consulta base y usa `defaultSort`. Documéntalo en `reporte.md` con archivo:línea.
- Si falla por otra razón (columna no ordenable, factory inexistente), arréglalo en el test y explícalo en `reporte.md`.

Verificación (entorno aislado de Seguridad: contenedor MariaDB PROPIO de este carril, o base `sistema_test_orden_tablas` vía `phpunit.xml` local con `git update-index --skip-worktree`, que nunca se commitea y se borra al terminar. Nunca el `app` del checkout principal ni la `sistema_test` compartida. **Solo archivos filtrados, sin `--parallel`**):

```bash
bash "$S/verificar.sh" orden-tablas 1 '<pest aislado> tests/Feature/Panel/OrdenarPorColumnaTest.php tests/Feature/Panel/AuditoriaOrdenadaPorFechaTest.php'
```

Salida esperada: exit 0. No hay rojo obligatorio: es un test de caracterización. Si alguna tabla tenía el bug, registra ADEMÁS un `--rojo` de ese caso antes del arreglo:

```bash
bash "$S/verificar.sh" orden-tablas 1 --rojo '<pest aislado> --filter="<nombre del caso>" tests/Feature/Panel/OrdenarPorColumnaTest.php'
```

Commit: `test(panel): ordenar por columna cambia el orden en todas las tablas del panel`, o `fix(panel): …` si se corrigió alguna tabla.

## Tarea final

Cada comando con `bash "$S/verificar.sh" orden-tablas final '<comando>'`, todos con exit 0:

```bash
<pest aislado> tests/Feature/Panel/OrdenarPorColumnaTest.php tests/Feature/Panel/AuditoriaOrdenadaPorFechaTest.php
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

**No corras la suite completa, Playwright ni el emulador.** **No edites CHANGELOG.md.** Al terminar, borra la base o el contenedor de test propio.

## Fuera de alcance

- `IncidentesTable` y `ListIncidentes` (PR #318).
- Cambiar órdenes por defecto, filtros o columnas.
- Relation managers.

PLAN_LISTO
