# Bloqueo: commit de la tarea 1 rechazado por el pre-commit

Qué pasó: al hacer `git commit --only` de la tarea 1 (modelo, API, formulario, migración y `OnboardingPreAccionTest.php`),
el hook `.githooks/pre-commit` corrió PHPStan sobre los `.php` staged y cortó el commit. No se usó `--no-verify`.

Salida literal del commit (exit 1):

```
ok 2 files changed, 251 insertions(+)
[90m3:21AM[0m [32mINF[0m [1m0 commits scanned.[0m
[90m3:21AM[0m [32mINF[0m [1mscanned ~13378 bytes (13.38 KB) in 314ms[0m
[90m3:21AM[0m [32mINF[0m [1mno leaks found[0m
pre-commit: no encuentro ./vendor/bin/pint (¿corriste composer install?); omito el formateo.
pre-commit: PHPStan sobre 3 archivo(s)…
error while interpolating services.app.environment.DB_PASSWORD: required variable DB_PASSWORD is missing a value: Defina DB_PASSWORD en el entorno local
error while interpolating services.db.environment.MARIADB_PASSWORD: required variable DB_PASSWORD is missing a value: Defina DB_PASSWORD en el entorno local
error while interpolating services.db.environment.MARIADB_ROOT_PASSWORD: required variable MARIADB_ROOT_PASSWORD is missing a value: Defina MARIADB_ROOT_PASSWORD en el entorno local
error while interpolating services.worker.environment.DB_PASSWORD: required variable DB_PASSWORD is missing a value: Defina DB_PASSWORD en el entorno local

❌ pre-commit: PHPStan encontró errores en los archivos staged. Se canceló.
   Arréglalos antes de commitear. Si es deuda heredada del archivo y no
   de tu cambio: git commit --no-verify, y déjalo anotado.
commit exit=1
```

Causa: el PHPStan del hook corre vía Docker (`docker compose`) y necesita `DB_PASSWORD` / `MARIADB_ROOT_PASSWORD`, y
`./vendor/bin/*` no existe en este worktree. Ambas cosas están fuera de lo permitido al constructor (sin `composer install`,
sin Docker, sin leer `.env`). El error no es del código: el hook no pudo analizar nada.

Estado tras el bloqueo: los dos archivos nuevos se desmarcaron del índice (`git restore --staged`); el índice quedó limpio.
Los cambios de la tarea 1 están en el árbol sin commitear:
- `M app/Models/OnboardingStep.php`
- `M app/Http/Controllers/OnboardingController.php`
- `M app/Filament/Resources/OnboardingTourResource/RelationManagers/StepsRelationManager.php`
- `?? database/migrations/2026_12_01_130000_sanear_pre_action_selector_de_onboarding.php`
- `?? tests/Feature/OnboardingPreAccionTest.php`

Lo que lo desbloquea: correr el commit de la tarea 1 desde un entorno con `vendor/` y el PHPStan del hook disponibles
(el arquitecto, con el CI del PR), o aprobar explícitamente `--no-verify` para esta tarea.

## Tarea 2: commit parcial

`45784f1` commitea solo la parte JS (`public/js/onboarding.js`, `resources/views/onboarding/scripts.blade.php`,
`tests/js/onboarding-pre-accion*.test.mjs`): sin `.php` staged el pre-commit no corre PHPStan. Queda sin commitear
`tests/Feature/OnboardingJsPreAccionTest.php` (es `.php`, dispara el mismo bloqueo). `php -l` sobre él da 0.

Paso final 5 (`git status --porcelain -- app database public resources tests` vacío): **falla** (exit 1) mientras no
se commiteen los archivos PHP de las tareas 1 y 2.
