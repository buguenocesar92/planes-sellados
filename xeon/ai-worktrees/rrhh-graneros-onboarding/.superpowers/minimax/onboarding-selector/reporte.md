# Reporte del constructor: onboarding-selector (M-1)

Rama `bugfix/claude-onboarding-selector-20261201`, base `11594e7`. No se hizo push ni se cambió de rama.

## Commits locales

- `473e4d8` Onboarding: la pre-acción del tour solo admite `[data-tour-accion="id"]` (tarea 1, PHP).
  Modelo `OnboardingStep` (`PATRON_PRE_ACCION`, `preAccionPermitida`, `booted`), controlador (`pre_action_selector` filtrado), `StepsRelationManager` (regex y placeholder) y migración de saneo `2026_12_01_130000`.
  Test: `tests/Feature/OnboardingPreAccionTest.php`.
- `30491fd` Onboarding: el JS revalida la pre-acción antes de pulsar y sube la versión del asset (tarea 2, JS).
  `public/js/onboarding.js` (`preAccionPermitida`, `prepareStep`, `usableSteps`, `window.Onboarding`), `scripts.blade.php` `?v=1` → `?v=2`.
  Tests: `tests/js/*.test.mjs` y `tests/Feature/OnboardingJsPreAccionTest.php`.

## Verificación (todo con verificar.sh, registrado en verificacion.txt)

- Tarea 1: rojo rc=1 (grep de la implementación antes del cambio). Verde rc=0 (grep y `php -l`).
- Tarea 2: rojo con `node --test` → 7 fallos de 8. Verde → `# pass 8`, `# fail 0`. Grep de `?v=2` rc=0.
- Final:
  - Los 4 tests copiados son idénticos a `aceptacion/`.
  - `node --test` → pass 8, fail 0.
  - `php -l` sobre los 6 archivos PHP → rc=0.
  - `red-team-fuzzer --base 11594e7` → 0 ALTO, 0 MEDIO.
  - `universal-pattern-detector --with-semgrep --base 11594e7` → 0 ALTO, 0 MEDIO, 2 BAJO. Ambos BAJO son métodos largos preexistentes (`OnboardingController::tour`, 76 líneas; `onboarding.js` `drive`, 53 líneas). No se tocaron.
  - `git status` de app, database, public, resources y tests limpio.

## Lo que no se corrió (por regla de César, sin carga en el Xeon)

- PHPUnit/Pest (`OnboardingPreAccionTest.php`, `OnboardingJsPreAccionTest.php`), PHPStan y Pint. Corren en el CI del PR.
- Pint no se ejecutó localmente. Revisar formato en el CI.
- `gh pr checks` (paso 6): lo registra el arquitecto tras abrir el PR a `develop`.

## Desvíos respecto del plan

- `tests/Feature/OnboardingJsPreAccionTest.php` se copió en la tarea 1, no en la 2. El lint verde de la tarea 1 lo incluía en su lista, y el plan no lo cubría. Se commiteó en `30491fd` con la tarea 2.
- En la tarea 1, el hook de formato quitó temporalmente el `use App\Models\OnboardingStep;` del formulario, porque el símbolo aún no se usaba. Se volvió a agregar antes del verde. El commit contiene el import.

## Pendiente

- Nada bloqueado. Sin `bloqueo.md`.
