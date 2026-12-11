# CI ferias-api-graneros PR #131: diagnóstico (2026-11-27)

## Causa
Job «Pint + Pest» (run 46093235726), paso 12 «Auditoría de dependencias» (`composer audit --no-dev --format=plain`,
.github/workflows/ci.yml) sale 1. Pint y PHPStan pasaron; Migraciones/Pest/bats quedaron omitidos por esa salida.
7 avisos en 5 paquetes (publicados 22-25 nov): league/csv 9.28.0 (GHSA-m9j4-54gj-jvf8), symfony/html-sanitizer v8.1.11
(CVE-2026-133756), http-kernel v8.1.11 (CVE-2026-133743), mailer v8.1.10 (CVE-2026-133751 y -133755),
routing v8.1.11 (CVE-2026-133746 y -133754). Pines en composer.lock.

## Clasificación: (a) deriva de dependencias / avisos nuevos. No es (c).
Evidencia: `git diff origin/develop HEAD` = solo docker-compose.yml (+12 líneas); composer.lock idéntico al de develop.
Reproducido en worktree ~/ai-worktrees/ci-diag-ferias-api sobre develop c9fe370: `composer audit --no-dev --locked` exit 1,
mismos 7 avisos. Preexistente: develop está rojo por esto (el CI verde del 22-nov es anterior a los avisos).

## Arreglo
Rama local `bugfix/ci-composer-audit-20261128` (worktree ~/ai-worktrees/ci-diag-ferias-api), commit 54f0dc7, solo composer.lock:
league/csv 9.30.0, symfony html-sanitizer/http-kernel/http-foundation 8.1.13, mailer/mime/routing/var-dumper 8.1.12,
egulias/email-validator 4.0.5, polyfill-php85 1.44.0. Tras el cambio: `composer audit --no-dev --locked` exit 0, `composer validate` ok,
red-team-fuzzer y universal-pattern-detector 0 hallazgos. Plan sellado: slug ci-composer-audit.
Constructor: MiniMax (minimax-construye.sh) sí tenía saldo; actualizó el lock pero llegó al timeout de 550 s (rc 124) sin commitear;
el commit lo hice yo con `git commit --only -- composer.lock`.

## Pendiente
- Sin push (no se empujó; el repo corre CI en pull_request y secretos.yml también). Sin PR.
- Revisión: `revisar` (cadena gemini,claude,claude-api) sale 2 (CAMBIOS) solo por compuerta mecánica: queda en historial de la
  tarea 1 una verificación en rojo (PHPStan/Pest no se pueden correr aquí: php8.4 por defecto no cumple >=8.5, y php8.5 local
  no tiene ext-zip, ZipArchive, por lo que Larastan no arranca). No se manipuló el estado del arquitecto. No llegó a revisión de modelo.
  Opciones: que César acepte esa compuerta, o correr PHPStan/Pest en CI/VM del Xeon con php8.5+zip (re-sellar con otro slug).
- PHPStan/Pest con las versiones nuevas sin probar localmente (subidas de parche dentro de 8.1.x; riesgo bajo).
- Tras mergear este arreglo a develop, #131 debe rebasarse/mergear develop para quedar verde (sin relanzar CI antes).
- Worktree ci-diag-ferias-api conserva vendor instalado con las versiones nuevas.
