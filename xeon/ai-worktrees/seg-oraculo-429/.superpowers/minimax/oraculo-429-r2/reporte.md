# Reporte del constructor — oraculo-429-r2 (10-dic)

Rama `bugfix/oraculo-429-r2`, base `46a15124` (origin/develop). Sin push ni PR.

## Tarea 1 — cherry-pick de los dos commits del arreglo
- `0421cf97` «La mala precisión cobra el cupo de zona antes de mirar la clave» (cherry-pick de `692b2423`, sin conflicto; el hook pasó).
- `d673376d` «Fuera de comuna usa el cupo de zona y no el de fallos» (cherry-pick de `ed9e39a9`). Conflicto solo en
  `CHANGELOG.md` (`### Seguridad`): resuelto con la entrada del arreglo primero y la #402 de develop a continuación,
  ambas íntegras. `--continue` con `GIT_EDITOR=true`. El pre-commit corrió: gitleaks sin fugas, Pint sobre 5 `.php`
  (sin cambios: los 7 archivos quedan idénticos a `ed9e39a9`), PHPStan sobre 3 archivos `[OK] No errors`.
- Verificación: rojo `exit=1`, verde `exit=0`.

## Tarea final
- `test -z "$(git status --porcelain)"` → exit=0
- `red-team-fuzzer .` → 0 ALTO, 0 MEDIO (11 archivos del diff), exit=0
- `universal-pattern-detector --with-semgrep .` → 0 ALTO, 0 MEDIO, 2 BAJO, exit=0 (BAJO informativo, p. ej. «Long
  Parameter List» en `respuestaConToken`, 6 parámetros; no se tocó: el código se traslada byte a byte)
- `test -z "$(git status --porcelain --untracked-files=all)"` → exit=0

## Desvíos
Ninguno. Sin Pest, Docker, carga-segura ni composer. Pendiente del arquitecto: push, PR y `ci-github.sh`.
