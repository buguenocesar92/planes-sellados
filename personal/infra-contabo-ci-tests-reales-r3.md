# infra-contabo: ci-tests-reales-r3 (PR #82)

- Fecha: 2026-12-11. Carril del slug `ci-tests-reales-r3`, worktree `~/ai-worktrees/infra-contabo-ci-tests-reales`.
- El plan **ya estaba sellado** (`plan.md` idéntico byte a byte a la copia del worktree, `base.txt` = `c46d60b`);
  no hubo que reconstruirlo desde cero. El bloqueo real era **la evidencia**, no el código: los dos bloques del
  «Final remoto» estaban en `exit=1` porque se registraron el 4-dic, cuando el HEAD local era `d1b8469` y su
  run de CI (47291687959) dejó «Tests (bats)» en `fail`.
- **Corrección 1**: se repitieron los tres comandos del plan (`plan.md:206`, `:214`, `:215`) con
  `verificar.sh ci-tests-reales-r3 final` → los tres salen `exit=0` (el HEAD de hoy, `a86a7d8`, tiene su run
  47350100249 en verde). Espejo idéntico byte a byte; compuerta de entrega en 0.
- **Corrección 2 (Codex, ronda 3)**: el diff que se revisaba era el de `a86a7d8` (r7), no el commit de cierre
  del plan. Se re-selló con la base que el propio plan fija (`d21aff7`) y se detachment el HEAD **solo del
  worktree** a `cac800b` (la rama compartida `bugfix/ci-tests-reales` no se movió), para que el diff de la
  revisión fuera `d21aff7..cac800b`: los tres commits del carril y nada más.
- **Corrección 3 (Codex, ronda 3)**: faltaba acreditar el cierre con el paso 3 exacto. El plan nuevo (re-plan
  automático de la propia skill tras dos `[REPETIDO]`, con Tareas 1–5) pide acreditar los pasos 3, 4a y 4b del
  run de `cac800b` (47285835532, intento 1) y presentar `d21aff7..cac800b` a revisión. Registrado con
  `verificar.sh`: `tarea=4` (test completo del verificador, sintético), `final` (los tres pasos remotos del run
  del cierre: los tres jobs en `pass`, la preparación del runner en `success` y el log con `TESTS_REALES: 1` y
  los cuatro `ok`) y `tarea=5` (`Alcance r3: OK`). Todos en `exit=0`.
- Dos desviaciones documentadas del plan, porque la plataforma cambió: la API de GitHub ya no puebla
  `pull_requests[]` en las ejecuciones antiguas (la asociación con el PR #82 se comprueba por la lista de
  commits del PR) y el log de esa ejecución viene con la columna del paso como `UNKNOWN STEP` (el paso
  «Correr los tests (make test)» se aísla por su ventana de tiempo).
- **Cero cambios de código**: el árbol quedó limpio y no hubo commit. El commit propio de r3 es `cac800b`
  (Tarea 3, solo `tests/islas.bats` + `tests/ci-tests-reales.bats`), ya fusionado en `main`.
- Cadenas del 11-dic: Copilot sin cuota; Codex revisó (escribió el re-plan y la revisión) y después quedó sin
  cuota; **las dos cuentas de Antigravity con `RESOURCE_EXHAUSTED (429) Individual quota reached`, reset
  ~13-dic 14:00** (también los modelos orquestadores); `claude-api` responde «Invalid API key»; y el eslabón
  `claude` de la skill corre contra MiniMax en esta máquina (el CLI hereda el endpoint), así que no cuenta como
  casa independiente. Como el diff toca `.github/workflows/ci.yml`, la zona es sensible: la aprobación de Codex
  queda **provisional** y la segunda casa sería Antigravity, hoy sin cuota.
- PR #82 ya está fusionado (`38a30d33`) y con los tres jobs en `pass`; el r7 de la misma familia fue revisado
  por Codex y confirmado por Opus el 4-dic.
- Comprobaciones locales del carril: `bats` de los 9 archivos de tests del carril → **154/154 `ok`**;
  `tests/islas.bats` → 87 tests; los dos escáneres en verde (0 hallazgos); compuerta de entrega → 0.
- Anexo con el detalle: `~/ai-worktrees/infra-contabo-ci-tests-reales/.superpowers/minimax/ci-tests-reales-r3/anexo-arquitecto-r3.md`.
