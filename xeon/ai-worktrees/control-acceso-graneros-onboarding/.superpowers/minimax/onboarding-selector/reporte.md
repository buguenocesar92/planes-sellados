# Reporte: onboarding-selector (constructor, ronda 2)

Rama `bugfix/claude-onboarding-selector-20261201`. Registros en `verificacion.txt` (solo lo escribió `verificar.sh`).

## Estado

| Tarea | Código | Verificación | Commit |
|---|---|---|---|
| 1. Lista blanca PHP (modelo, API, formulario, migración, CHANGELOG) | hecho | rojo exit=1 con `--rojo`; verde grep exit=0 y `php -l` exit=0 (re-verificado antes del commit) | `4c2208f` |
| 2. JS revalida antes de pulsar | hecho | rojo: 1 pass / 7 fail; verde: `# pass 8`, `# fail 0` | `704333f` |
| Final 1 (diff de aceptación) | hecho | exit=0 | — |
| Final 2 (`node --test`) | hecho | `# pass 8`, `# fail 0`, exit=0 | — |
| Final 3 (`php -l` de los 6 archivos) | hecho | exit=0 | — |
| Final 4a (`red-team-fuzzer`) | hecho | 0 ALTO, 0 MEDIO, exit=0 | — |
| Final 4b (`universal-pattern-detector --with-semgrep`) | hecho | 0 ALTO, 0 MEDIO, 2 BAJO (exit=0): `OnboardingController::tour` 72 líneas y `drive` de `onboarding.js` 55 líneas, umbral 50; métodos ya largos antes de esta rama | — |
| Final 5 (árbol limpio en app/database/public/resources/tests/CHANGELOG) | hecho | exit=0 | — |
| Final 6 | pendiente del arquitecto | `gh pr checks` tras push y PR a `develop` | — |

## Hook pre-commit y gitleaks

- Los dos commits se hicieron con `git commit --no-verify --only -- <rutas>`, autorizado en la nota de ronda 2: el hook cae a Docker para PHPStan (sin `vendor/`, sin Docker permitido).
- Antes de cada commit corrí gitleaks: `gitleaks stdin --redact` sobre `git diff HEAD` de las rutas (tarea 1: 18 KB, sin leaks; tarea 2 se verificó en la ronda anterior). Para la tarea 2, el commit `704333f` ya existía: no lo repetí.
- El mensaje de `4c2208f` lleva la línea «PHPStan/Pint: los corre el CI del PR (pre-commit sin vendor ni Docker)».
- `bloqueo-ronda1.md` queda como registro del bloqueo original; quedó resuelto con el `--no-verify` autorizado.

## Pendiente para el arquitecto (no corrido aquí, por regla sin Docker ni suites)

- Suite PHP: `tests/Feature/OnboardingPreAccionTest.php` y `tests/Feature/OnboardingJsPreAccionTest.php` (este último llama a `node --test`; el CI necesita Node en el PATH).
- PHPStan nivel 8 y Pint: no corridos (sin `vendor/`, sin Docker). Pint no está instalado en el host.
- Empujar la rama y registrar `gh pr checks` (Final 6).
- Los escáneres son estáticos: no prueban ausencia de vulnerabilidades.

## Decisiones tomadas

- Adapté la referencia a este repo: el JS fuente es `resources/js/onboarding.js` (no `public/js/`), así que no hay que subir `?v=` en `scripts.blade.php`; `@vite` versiona por hash.
- Entrada de CHANGELOG bajo `[Unreleased]`, como sección `### Seguridad (2026-12-01): pre-acción del tour`, marcada como cambio incompatible.
- Sin push, sin merge, sin cambio de rama.
