### Evaluación de la implementación frente al plan sellado (Ronda 2 de 6)

#### 1. Corrección del hallazgo de la Ronda 1
- **Subsanado:** En la ronda anterior, la verificación de la Tarea 1 (`uv venv .venv && uv pip install --python .venv -e ".[dev]" && .venv/bin/pytest -q tests/test_predictor.py`) había salido con código 2 debido a la colisión con un virtualenv preexistente. En `verificacion.txt` (líneas 727–747) se verifica que el entorno fue recreado limpiamente y el comando exacto del plan concluyó con código de salida 0 y los 5 tests en verde.

#### 2. Cumplimiento de criterios de aceptación

- **Tarea 1 — Predictor propio:**
  - `src/patron_oportuno/predictor.py` implementa `predecir(caso, raiz)` consumiendo `leer_fuente(raiz / caso["fuente"], raiz)`. Ante lecturas no exitosas retorna `[{"veredicto": "no_analizado", "motivo": lectura.motivo}]`.
  - Captura `Exception` y devuelve `[{"veredicto": "no_analizado", "motivo": "error_interno"}]`, garantizando que la función nunca lance excepciones no controladas.
  - Registrado en `src/patron_oportuno/medir.py:PREDICTORES` bajo la clave `"patron-oportuno"`.
  - `tests/test_predictor.py` cubre registro, detección de objeto parámetro, omisión segura por enlaces simbólicos, integración con `medir()` y tolerancia a excepciones internas.

- **Tarea 2 — Subcomando `revisar`:**
  - `src/patron_oportuno/cli.py` agrega el subcomando `revisar` con soporte para `archivo`, `--raiz`, `--json` y `--sombra`.
  - Ante omisión por `leer_fuente`, imprime `omitido: <motivo>` o `{"omitido": "<motivo>"}` y sale con 0.
  - Filtra veredictos con `sombra: true` salvo si se pasa `--sombra`.
  - Salida de texto formateada como `<archivo>:<linea> <veredicto> <recomendacion o -> [<motivo>] <mensaje>` o `sin observaciones`, y salida `--json` con `{"archivo": "...", "veredictos": [...]}`.
  - `tests/test_cli_revisar.py` verifica los 4 escenarios estipulados en el plan.

- **Tarea 3 — Medición comparada sobre el corpus:**
  - `src/patron_oportuno/medir.py` incorpora `--sombra` (pasando `incluir_sombra=True` a `medir()`) y reporta la versión del paquete `patron-oportuno` en lugar del sha256 del binario previo. Se agregaron tests unitarios específicos (`test_cli_incluye_sombra_si_se_pide` y `test_cli_reporta_version_del_paquete`).
  - Se generaron los archivos `docs/medicion/patron-oportuno.json`, `docs/medicion/patron-oportuno.md`, `docs/medicion/patron-oportuno-sombra.json` y `docs/medicion/patron-oportuno-sombra.md`, con `total: 60` en ambos JSONs.
  - `docs/medicion/comparacion-fase1.md` incluye la tabla comparativa con intervalos de Wilson al 95%, los IDs exactos donde acierta únicamente la línea base (17 casos) y donde acierta únicamente el predictor propio (31 casos), la sección «Criterio de corte» neutra sin tomar decisiones y la mención explícita a los 14 casos en disputa documentados en `docs/revision-corpus-2026-11-17.md`.

- **Tarea final y verificaciones de cierre:**
  - `.venv/bin/pytest -q` corre toda la suite (98 tests passed).
  - `.venv/bin/ruff check src tests` pasa sin errores.
  - `red-team-fuzzer --base 9dfcd43 .` y `universal-pattern-detector --with-semgrep --base 9dfcd43 .` corrieron con una única ruta sobre el hash base `9dfcd43` con 0 hallazgos reportados.

#### 3. Seguridad y control de alcance
- **Seguridad:** No se detectan riesgos de inyección (no hay ejecución arbitraria de shell ni llamadas inseguras a `eval`), IDOR, SSRF ni secretos expuestos en código. El acceso al sistema de archivos se encuentra restringido a la raíz mediante `leer_fuente`.
- **Alcance:** No se modificaron umbrales ni reglas para manipular métricas, ni se alteró el corpus. Las modificaciones en `tests/test_reglas.py`, `tests/test_reglas_extra.py` y `src/patron_oportuno/linea_base.py` se limitaron estrictamente a correcciones sintácticas exigidas por el linter (orden de importaciones, literales de diccionario, formato de escapes Unicode y tipos de `collections.abc`), necesarias para satisfacer el criterio de aceptación de `ruff check src tests` limpio.

VEREDICTO: APROBADO
