# patron-oportuno — po-integracion: CLI `revisar`, predictor propio y medición comparada

**Fecha:** 2026-11-17 · **Entidad:** Hefesto / personal (`~/Dev/personal/patron-oportuno`) · **Rama:** `feature/po-integracion` (base `9dfcd43`) · **Plan:** `po-integracion` (v1, sellado) · **Revisión:** ronda 1 pidió CAMBIOS (compuerta mecánica), ronda 2 **APROBADO** (revisor Gemini, salida 0, sin pendientes provisionales). Sin push ni merge: el objetivo del plan no los incluye.

## Qué se entregó

| Tarea | Qué quedó | Commit |
|---|---|---|
| 1 — Predictor propio | `src/patron_oportuno/predictor.py`: `predecir(caso, raiz)` lee con `leer_fuente`, devuelve `evaluar(extraer(...))` y nunca lanza (`no_analizado`/`error_interno`). Registrado en `PREDICTORES` como `patron-oportuno`. | `d67a45f` |
| 2 — Subcomando `revisar` | `python -m patron_oportuno revisar <archivo> [--raiz DIR] [--json] [--sombra]`: texto `archivo:linea veredicto recomendacion [motivo] mensaje`, JSON `{"archivo", "veredictos"}`, omisiones como `omitido: <motivo>`, salida 0 salvo uso incorrecto. | `7ecad4a` |
| 3 — Medición comparada | `docs/medicion/patron-oportuno{,-sombra}.{json,md}` y `comparacion-fase1.md`; `--sombra` y versión del paquete en `medir.py`, con sus dos tests. | `f7e52ec` |
| Final | Linter limpio y escáneres sin hallazgos. | `5bf2e60`, `ad6a54e`, `489b3a4` |

## Cifras (corpus PHP, 60 casos, 0 no analizados)

| Métrica | Línea base | Predictor propio | Propio con sombra |
|---|---:|---:|---:|
| Exactitud | 0,4167 | **0,65** | 0,6333 |
| Sobreingeniería | 0,8205 | **0,0256** | 0,0513 |

La línea base acierta en exclusiva 17 casos y el predictor propio en exclusiva 31. La comparación usa IC95% de Wilson por etiqueta y no decide el corte: esa decisión es de César, y el corpus tiene 14 casos en disputa (`docs/revision-corpus-2026-11-17.md`), así que la medición se repetirá cuando se resuelvan.

## Verificación (códigos reales en `.superpowers/minimax/po-integracion/verificacion.txt`)

- `uv venv .venv && uv pip install --python .venv -e ".[dev]" && .venv/bin/pytest -q tests/test_predictor.py` → 5 passed
- `.venv/bin/pytest -q tests/test_cli_revisar.py` → 4 passed
- `.venv/bin/python -m patron_oportuno.medir …` (con y sin `--sombra`) → 0, `total` = 60 en ambos JSON
- `.venv/bin/pytest -q` → 98 passed · `.venv/bin/ruff check src tests` → limpio
- `red-team-fuzzer --base 9dfcd43 .` → 0 alto, 0 medio · `universal-pattern-detector --with-semgrep --base 9dfcd43 .` → 0 hallazgos

## La ronda 1 y su corrección

La compuerta mecánica rechazó la entrega porque el bloque **verde** de la tarea 1 había salido con código 2: la segunda corrida del comando exacto del plan chocaba con el virtualenv que ya existía (`uv venv` no reemplaza uno previo). No era un defecto del código, sino de la secuencia de corridas. Se rehizo el venv (artefacto descartable) y se volvió a correr el comando tal cual del plan: sale con 0 y 5 tests en verde. Después se repitieron las verificaciones de las tareas 2, 3 y final para dejar la evidencia coherente.

## Desviación que conviene conocer

El plan daba por hecho que `ruff check src tests` ya estaba limpio. Con el ruff 0.17.5 del entorno no lo estaba: la base `9dfcd43` ya traía 18 hallazgos y la rama añadía 4. Para cumplir el criterio de la tarea final se corrigieron los 22, todos mecánicos y sin cambio de comportamiento (orden de imports, `dict()` → literal, `typing.Callable` → `collections.abc`, `check=False` explícito, el carácter bidi U+202E escrito como escape y un `# noqa: BLE001` justificado en el `except` del predictor, que por diseño no debe lanzar). Eso tocó `tests/test_reglas.py`, `tests/test_reglas_extra.py` y `src/patron_oportuno/linea_base.py`, que son de carriles anteriores. Si se prefiere dejarlos como estaban, el lint se resuelve en su propio carril y se revierte `5bf2e60` sin tocar nada más.

## Lo que falta

- El corte (adoptar o no el predictor propio) es decisión de César, con 14 casos del corpus todavía en disputa.
- Push, merge y PR: fuera del objetivo de este plan; la rama queda lista en local.
