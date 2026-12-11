# calidad-seguridad-2: cierre del barrido de seguridad (Pint en verde y evidencia por el CI del PR)

Worktree `~/ai-worktrees/hefesto-calidad-barrido`, rama `feature/calidad-barrido-20261201` (no cambiar de rama).
Reemplaza al slug `calidad-seguridad` para la evidencia. Su `verificacion.txt` quedó con un `inicio` de la Tarea 3 sin
`fin` (corte del reinicio del Xeon del 2-dic 00:21). Ese archivo no se edita a mano, así que la evidencia se rehace acá.

**Crítica del plan: `ARQ_CRITICA_PLAN=0`.** El cambio son dos archivos de test que pasan por el formateador, sin tocar
código de `app/`, auth, datos, infraestructura ni migraciones. El contenido de seguridad (Tareas 2 a 5 de
`calidad-seguridad`) ya fue criticado y sellado en ese plan, y no cambia.

## Diagnóstico

- Lo construido de `calidad-seguridad` está commiteado: `f8fca320` (T2, frontera VPN en acciones Livewire), `53cd159d`
  (T3, 422 en escrituras inválidas), `e50bda23` (T4, permiso v4 del onboarding), `ac6a8c51` (T5, rechazos de tokens),
  `4ae6c3ef` (CHANGELOG). La T1 (`cf29a5d5`) se revirtió en `52f39377` porque B1 lo lleva otra sesión
  (`fix/tokens-headless-permiso-propio`): ver `calidad-seguridad/t1-retirada.md`.
- `calidad-seguridad/bloqueo.md`: las copias literales de `tests/Feature/HeadlessApiEscrituraInvalidaTest.php` y
  `tests/Feature/HeadlessTokenRechazosTest.php` no pasan `./vendor/bin/pint --test` (fixer `fully_qualified_strict_types`:
  el tipo de retorno `Illuminate\Testing\TestResponse` va con FQCN). El CI (`.github/workflows/ci.yml:154`) corre
  `pint --test` sobre todo el árbol: hoy la rama queda en rojo solo por eso. Los dos commits que los trajeron se hicieron
  con `--no-verify`. Decisión del arquitecto: la salida 1 del bloqueo. Los tests de aceptación de este slug ya vienen
  formateados por Pint (`use Illuminate\Testing\TestResponse;` y el tipo corto). Son el mismo test, con los mismos
  casos y aserciones.
- Desde el 2-dic no hay carga en el Xeon (orden de César). No hay MariaDB local sin docker, así que los tests con base
  los corre el CI del PR en GitHub (`ubuntu-24.04`: `vars.RUNNER_CI` no está definida en el repo).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es formato de dos archivos de test.

## Reglas para el constructor (obligatorias)

- Solo este worktree, esta rama y los dos archivos de la Tarea 1. No tocar `app/`, `.githooks`, `.github/`, `composer.*`,
  `phpstan.neon`, `phpunit.xml` ni crear `pint.json`.
- Prohibido: docker en cualquier forma, suites completas, PHPStan completo, Playwright, `--no-verify`, `git stash`,
  `git add -A`, push, PR, editar `verificacion.txt` a mano, subir `CARGA_MAX*`, leer `.env` o credenciales, `pkill`.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español, sin `Co-Authored-By` ni atribución a IA.
  El hook `pre-commit` corre normalmente.
- Registrar cada verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-2 <N|final> [--rojo] '<comando>'`.

## Tarea 1: los dos tests de la API headless pasan Pint

Archivos: `tests/Feature/HeadlessApiEscrituraInvalidaTest.php` y `tests/Feature/HeadlessTokenRechazosTest.php`. Se
reemplazan con `cp` por las copias de `.superpowers/minimax/calidad-seguridad-2/aceptacion/` (mismo nombre), sin
cambiar una línea.

Verificación, primero con `--rojo` (antes del `cp`) y después en verde, con el comando literalmente idéntico:
```bash
bash -c './vendor/bin/pint --test tests/Feature/HeadlessApiEscrituraInvalidaTest.php tests/Feature/HeadlessTokenRechazosTest.php && php -l tests/Feature/HeadlessApiEscrituraInvalidaTest.php && php -l tests/Feature/HeadlessTokenRechazosTest.php'
```
Además en verde:
```bash
bash -c 'for f in HeadlessApiEscrituraInvalidaTest HeadlessTokenRechazosTest; do diff -q .superpowers/minimax/calidad-seguridad-2/aceptacion/$f.php tests/Feature/$f.php || exit 1; done'
```

Commit:
```bash
git -c core.fsmonitor=false commit --only -m 'pruebas: los tests de la API headless pasan Pint (tipo de retorno importado), sin cambiar casos' -- tests/Feature/HeadlessApiEscrituraInvalidaTest.php tests/Feature/HeadlessTokenRechazosTest.php
```

## Tarea final: verificación completa [ARQUITECTO]

La hace el arquitecto, no el constructor:
1. `bash -c 'test -z "$(git -c core.fsmonitor=false status --porcelain -- app tests)"'` (exit 0).
2. Push de la rama, PR a `develop` y
   el comando literal de «Evidencia remota» de `~/Dev/reports/personal/dev-8c-brief-carril.md` (2-dic), con `P` = número del PR:
   `GH_TOKEN="$(gh auth token --user buguenocesar92)" bash $S/verificar.sh calidad-seguridad-2 final 'gh pr checks P -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`.
   Nunca `gh pr checks` a secas como verde:
   todos los checks en pass o skipping y `headRefOid` igual a `HEAD`. El CI corre la suite completa, PHPStan, Pint y
   los escáneres.

## Fuera de alcance

- B1 (policy propia de los tokens headless): otra sesión.
- Reescribir los commits hechos con `--no-verify`: la rama no se rebasea. Este commit sí pasa por el hook.
- Integrar en esta rama los anexos (arnés, onboarding, terreno, a11y, rendimiento): cada uno va por su propio PR a develop.

PLAN_LISTO
