# Anexo (11-dic-2026) — por qué la verificación final no corre `ruff format --check .`

Contexto: la revisión 1 pidió decidir entre (a) reformatear con `ruff` y (b) replanificar la verificación
final para que sea la de `ci.yml` (sin `ruff format --check`). El arquitecto ya decidió (b) en el plan
`xrc-release-030-r2` («CAMBIO 2»), porque reformatear 43 archivos queda fuera de alcance y el CI no ejecuta
`ruff format --check`. Este anexo deja la evidencia de que la deuda de formato es previa al release.

## Estado en `2d27447` (HEAD de `origin/develop`)

`uv run ruff format --check .` → exit 1: **26 archivos** por formatear, 64 en total.

Los 26:

```
src/xeon_rc/bot.py            src/xeon_rc/cli.py            src/xeon_rc/pane.py
src/xeon_rc/tmux_manager.py   src/xeon_rc/traspaso.py       tests/test_bot.py
tests/test_bot_robustez.py    tests/test_bot_stop_all.py    tests/test_cd.py
tests/test_ci_workflow.py     tests/test_confianza_fix_bot.py
tests/test_confianza_fix_manager.py                          tests/test_config.py
tests/test_deploy_files.py    tests/test_e2e_cli.py         tests/test_install.py
tests/test_pane.py            tests/test_python_fijado.py   tests/test_restart_seguro.py
tests/test_termux.py          tests/test_termux_trust.py    tests/test_tmux_manager.py
tests/test_tmux_robustez.py   tests/test_traspaso.py        tests/test_traspaso_real.py
tests/test_trust_bot.py
```

## La deuda es anterior a la base del release (`69497aa`)

De los 26, el release toca 6 (`src/xeon_rc/traspaso.py`, `tests/test_cd.py`, `tests/test_install.py`,
`tests/test_python_fijado.py`, `tests/test_traspaso.py`, `tests/test_traspaso_real.py`). Los seis ya estaban
sin formatear en la base: comprobado archivo por archivo con
`git show 69497aa:<archivo> | ruff format --check --line-length 110 --target-version py312 --stdin-filename <archivo> -`
→ exit 1 (「would be reformatted」) en todos. El release solo añadió líneas a archivos que ya estaban
desalineados; no introduce deuda nueva.

`ruff check .` (lo que sí corre el CI) está en verde, y la suite completa pasa: 422 tests, 0 saltados.

## Consecuencia

La verificación final que corre y que está registrada en `verificacion.txt` es la de `ci.yml:64-76`
(pytest completo con `-rs`, `ruff check`, `bash -n` por script, `shellcheck`), más la aceptación del Cierre A
(`.superpowers` fuera del índice y en `.gitignore`) y las comprobaciones de la Tarea 4. Sale con 0
(`CIERRE_B_VERDE`). Es la decisión (b) del arquitecto; no se reformatea nada.
