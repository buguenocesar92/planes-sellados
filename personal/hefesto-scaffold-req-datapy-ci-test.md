# hefesto-scaffold: req-datapy-ci-test aprobado (30-nov)

Rama `feature/req-datapy` (PR #143), commit d86a8095.
- **Causa:** `tests/Generador/CiDelNucleoTest.php:200` exigía `uv run mypy` y `uv run pip-audit`, pero la rama cambió `data-py.yml` a propósito por `uv sync --locked --extra requerimientos` + `uv run --no-sync`. El test ahora exige las órdenes reales, de forma más estricta.
- Antes: `req-datapy` integra `req-nucleo`, que a su vez integra `origin/develop` (94ed15a7; trae el arreglo del token de Composer, que era la causa de las otras fallas de #145 y #143).
- **Verificación:** rojo previo exit=1; archivo completo en verde (372 aserciones); pint passed; red-team-fuzzer 0 ALTO; universal-pattern-detector solo con hallazgos BAJO fuera del diff.
- **Construcción:** haiku headless (MiniMax sin saldo). **Revisión:** Fable 5.2 (ronda 2 APROBADO; la ronda 1 pidió cambios solo porque faltaban los escáneres). Codex y Copilot sin cuota; sellado sin crítica (DeepSeek sin saldo).
- **Pendiente:** CI de #145 y #143 en verde; los 40 avisos + 1 test riesgoso de `CiDelNucleoTest.php` vienen de antes y se ven en el barrido de calidad.
