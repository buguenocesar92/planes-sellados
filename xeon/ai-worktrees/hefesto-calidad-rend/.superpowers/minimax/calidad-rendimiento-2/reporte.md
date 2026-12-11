# Reporte de construcción — calidad-rendimiento-2

Worktree `~/ai-worktrees/hefesto-calidad-rend`, rama `feature/calidad-rendimiento-20261201`, base `origin/develop`
@ `a62d497a`. La rama tiene 2 commits locales y **no está pusheada** (el plan reserva push y PR al arquitecto).

## Estado: Tarea 1 y Tarea 2 implementadas y verificadas

| Tarea | Commit | Estado |
|---|---|---|
| 1 — índice por fecha en `activity_log`, sin `pint.json`, prueba de N+1 | `acf85a98` | verde |
| 2 — presupuesto de los listados con 10 mil filas | `1e15e8c8` | verde |

Diff de la rama contra `origin/develop`: 4 archivos, 346 inserciones, 0 modificaciones de código existente más allá
del bloque del CHANGELOG.

```
 CHANGELOG.md                                       |  12 ++
 ...0000_agregar_indice_de_fecha_a_activity_log.php |  33 +++++
 tests/Feature/ListadosConDiezMilFilasTest.php      | 140 ++++++++++++++
 tests/Feature/ListadosSinConsultasPorFilaTest.php  | 161 ++++++++++
```

`pint.json` nunca estuvo versionado: se borró del árbol y no entró en ningún commit (el diff de la rama lo confirma).

## Verificaciones registradas en `verificacion.txt`

Todas en verde, en serie, con el código de salida real. La marca `--rojo` de la Tarea 1 (falla porque existía
`pint.json`) quedó registrada antes del cambio, con `exit=1`.

- Tarea 1: `test ! -e pint.json && pint --test … && php -l … && diff -q … && grep …` → `exit=0`
- Tarea 2: `pint --test … && php -l … && diff -q …` → `exit=0`
- final: `test ! -e pint.json && test -z "$(git status --porcelain -- app database tests CHANGELOG.md)"` → `exit=0`
- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO (4 archivos analizados)
- `universal-pattern-detector --with-semgrep .` → 0 hallazgos. Como el escáner excluye `tests/` y sólo lee código
  (el diff dio «0 archivos analizados»), se le pasó además cada archivo cambiado por separado: 0 hallazgos en los tres.

## Revisión estática de lo que ejecutará el CI (aquí no hay base de datos)

Como el anexo prohíbe docker y los tests con base, se comprobó estáticamente que los dos tests de aceptación no
pueden fallar por una referencia rota:

- Clases referenciadas existentes: `ListActivities`, `ListOnboardingTours`, `ListUsers`, `ActividadReciente`, `User`,
  `Role`; `pestphp/pest-plugin-livewire` instalado; `config/mfa.php` tiene `enabled`.
- APIs disponibles en las versiones instaladas: `Schema::hasIndex()` existe en Laravel 13
  (`vendor/laravel/framework/src/Illuminate/Database/Schema/Builder.php:462`) y `HasRecords::getTableRecords()` es
  público en Filament 5 (`vendor/filament/tables/src/Concerns/HasRecords.php:113`), que es lo que exige
  `assertCanSeeTableRecords`.
- Tablas y columnas de la siembra: `onboarding_tours` (`name`, `system`, `role`, `surface`, `active`,
  `timestamps`) y `model_has_roles` coinciden con sus migraciones; `activity_log` la crea
  `2026_06_02_124830_create_activity_log_table.php`, seis meses antes que la del índice, así que el orden de
  `migrate` es correcto.
- El acceso no va a fallar por permisos: `User::canAccessPanel()` (`app/Models/User.php:63`) deja pasar a
  `super_admin`, y `ActivityResource::canViewAny()` pide `view_any_activity`, que el `Gate::before` de Shield
  concede a `super_admin` (`config/filament-shield.php`: `define_via_gate => true`, `intercept_gate => 'before'`).
  El test crea ese rol con `Role::findOrCreate('super_admin', 'web')`, que es el mismo nombre y guard del seeder.
- `huboError` que el test de presupuesto inspecciona es `public bool $huboError = false` en
  `app/Filament/Widgets/WidgetDePanel.php:69`.
- Sin colisiones de nombres globales: las seis funciones y las tres constantes que declaran los tests no están
  definidas en ningún otro archivo de `tests/`, así que no hay «Cannot redeclare» al cargar la suite.
- `Model::preventLazyLoading(! isProduction())` está activo en tests (`app/Providers/AppServiceProvider.php:290`):
  el test de N+1 falla con `LazyLoadingViolationException` si aparece un lazy load, que es justo lo que se busca.

## Lo que queda (tarea final del plan, marcada [ARQUITECTO])

El plan asigna al arquitecto los puntos 2 y 3 de la tarea final, y las reglas del constructor prohíben push y PR.
Por eso la rama queda local a propósito. Para continuar, en orden:

1. `bash $S/verificar.sh calidad-rendimiento-2 final 'test ! -e pint.json && test -z "$(git -c core.fsmonitor=false status --porcelain -- app database tests CHANGELOG.md)"'` (ya en verde; repetir tras el push si el árbol cambia).
2. Push de la rama y PR a `develop`. Cuando aparezcan los checks, registrar la evidencia remota con
   `GH_TOKEN="$(gh auth token --user buguenocesar92)" bash $S/verificar.sh calidad-rendimiento-2 final '$SP/evidencia-pr.sh hefesto-scaffold P'`
   (`$SP` expandido, `P` = número del PR). Exige todos los checks en pass o skipping y `headRefOid` = `HEAD`.
   `MigracionesPortablesTest` corre `migrate:fresh` y luego `migrate:reset --path=database/migrations`, así que
   ejecuta el `down()` de esta migración.
3. Las cinco líneas `[10k] …` del log del CI: obtener `RUN` con
   `RUN=$(GH_TOKEN="$(gh auth token --user buguenocesar92)" gh run list -R buguenocesar92/hefesto-scaffold -w ci.yml -b feature/calidad-rendimiento-20261201 --json databaseId,headSha -q ".[] | select(.headSha==\"$(git -C ~/ai-worktrees/hefesto-calidad-rend rev-parse HEAD)\") | .databaseId" | head -1)`
   y después
   `GH_TOKEN="$(gh auth token --user buguenocesar92)" bash $S/verificar.sh calidad-rendimiento-2 final 'set -o pipefail; n=$(gh run view <RUN> -R buguenocesar92/hefesto-scaffold --log | grep -F "[10k]" | tee /dev/stderr | wc -l); test "$n" -eq 5'`.
   Si `ListadosConDiezMilFilasTest` falla por umbral en GitHub, se anotan las líneas `[10k]` y no se suben umbrales
   sin un plan nuevo.

## Fuera de alcance respetado

No se tocaron los índices de `users.name`/`users.created_at` ni `activity_log.event`, ni LCP/INP, ni la paginación o
las columnas de los listados, ni la rama del barrido. No se creó `pint.json`, ni se tocó `.githooks`, `.github/`,
`composer.*`, `phpstan.neon` o `phpunit.xml`.
