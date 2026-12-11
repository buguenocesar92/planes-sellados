# Plan r2: re-verificación del PR #12 ya fusionado (Ley 21.719 en vigencia el 15-oct-2027) — hefesto-studio-docker

## Por qué r2

El carril `legal-vigencia-2027` (PR #12, merge `a4ef8b0`, en producción desde el 1-dic) se aprobó sobre una
evidencia que no vale: su `verificacion.txt` se archivó como `verificacion-ronda1.txt` y se volvió a registrar, y
eso equivale a editarlo (regla de César del 1-dic). Este r2 rehace la evidencia desde cero y pide una revisión
nueva del diff ya fusionado (`f0e9596..a4ef8b0`, es decir, `a4ef8b0^1..a4ef8b0`). El worktree está desacoplado en
`a4ef8b0` y la base sellada es `f0e9596`, así que la revisión ve exactamente el diff del #12. Aquí no se cambia
código: si aparece un defecto, va por un bugfix normal a `main`, porque el sitio está en producción.

Sellado con `ARQ_CRITICA_PLAN=0`: re-verificación sin código nuevo. La revisión la hace Codex.

## Reglas de aislamiento (obligatorias)

- Prohibido docker, leer `.env` o entornos ajenos, editar `verificacion.txt`, usar `CARGA_MAX*`/nice y hacer push.
- Regla de César (2-dic): en el Xeon solo el test puntual; nada de `npm test` completo, build, E2E ni docker.

## Diagnóstico

- El diff del #12 toca 7 archivos (90 inserciones, 8 eliminaciones): `src/data/legal/privacidad.html`,
  `src/data/legal/proteccion-datos.html`, sus copias en `dist/legal/*/index.html`, `src/data/studio-fragments.json`,
  `dist/index.html` y la prueba guardiana `portable/tests/legal-vigencia.test.mjs` (18 casos).
- Defecto conocido del #12: dejó `scripts/test-unified.cjs:6-7` en rojo en local, porque compara con el commit raíz.
  Su arreglo va en otro carril (`portal-seo-sin-historial`, PR #15), así que aquí queda fuera de alcance.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: es una re-verificación sin código.

## Tarea 1: la prueba guardiana, en rojo sobre la base y en verde sobre el merge

- Rojo (sobre `f0e9596` con solo la prueba copiada, en un worktree temporal):
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh legal-vigencia-2027-r2 1 --rojo 't=$(mktemp -d)/b && git worktree add -q --detach "$t" f0e9596 && mkdir -p "$t/portable/tests" && cp portable/tests/legal-vigencia.test.mjs "$t/portable/tests/" && (cd "$t" && node --test portable/tests/legal-vigencia.test.mjs); r=$?; git worktree remove --force "$t"; exit $r'` → ≠ 0 (la base dice que la ley «rige» desde la fecha antigua).
- Verde (sobre `a4ef8b0`): `... legal-vigencia-2027-r2 1 'node --test portable/tests/legal-vigencia.test.mjs'` → 0, con 18 de 18.

## Verificación final

- El CI del commit fusionado, en GitHub (no hay PR abierto porque ya está fusionado):
  `verificar.sh legal-vigencia-2027-r2 final 'test "$(git rev-parse HEAD)" = "$(git rev-parse a4ef8b0)" && gh api repos/buguenocesar92/hefesto-studio-docker/commits/a4ef8b0/check-runs -q ".check_runs | length" | grep -qvx 0 && ! gh api repos/buguenocesar92/hefesto-studio-docker/commits/a4ef8b0/check-runs -q ".check_runs[] | .status + \":\" + (.conclusion // \"\")" | grep -vqxE "completed:(success|skipped|neutral)"'` → 0.
- `red-team-fuzzer .` → 0 y `universal-pattern-detector --with-semgrep .` → 0, por separado.

## Fuera de alcance

Cambiar código; el arreglo de `test-unified.cjs` (PR #15); reescribir la historia de git.

PLAN_LISTO
