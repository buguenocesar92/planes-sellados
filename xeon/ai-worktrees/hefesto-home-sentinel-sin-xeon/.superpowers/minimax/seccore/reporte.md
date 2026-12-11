# Reporte de construcción — seccore

Plan: `.superpowers/minimax/seccore/plan.md` · base `f04581c` · rama `feature/seccore`.

## Qué se hizo

**Tarea 1 — la ruta del log va sin caracteres de control**
(`services/core/src/sentinel_core/middleware.py`, commit `7aaf0b9`)

Se agregó `_ruta_para_log()`: antes de registrar, la ruta pasa por un escape de todo
carácter de control, formato o separador de línea (`\x0a`, `\x1b`, ` `, …) y se corta
a 512 caracteres con `…`. El formato del resto de la línea (método, estado, ms) no cambia.

Tests en `tests/test_correccion.py`: `test_ruta_con_saltos_no_forja_lineas_en_el_log` y
`test_ruta_para_log_trunca_y_escapa`. Se comprobó que el primero **detecta el defecto**
revirtiendo el fix: el log queda con la línea forjada `FALSO POST /pwa/mode 200`.

**Tarea 2 — sesión MQTT persistente**
(`services/core/src/sentinel_core/bus.py`, commit `6339ad9`)

`_cliente_por_defecto()` pasa `clean_session=False`; el `identifier="sentinel-core"` queda.
Con la sesión limpia (lo que MQTT 3.1.1 hace por omisión) el broker olvidaba lo publicado
con QoS 1 mientras el núcleo reconectaba.

Test en `tests/test_bus.py`: `test_core_pide_sesion_mqtt_persistente`. También se comprobó
que falla si se saca el `clean_session=False`.

## Desviación de la regla escrita en el plan

El plan dice escapar «todo carácter con `unicodedata.category(c)[0] == "C"`», pero su propio
test exige que ` ` quede escapado. U+2028 (SEPARATOR DE LÍNEA) es categoría **`Zl`**, no
`C`, así que la regla escrita no lo cubre: implementarla tal cual hace fallar el test del plan.
La implementación escapa la categoría `C` **más** U+2028 y U+2029 (los dos separadores de línea
de Unicode, categorías `Zl` y `Zp`), que parten la línea de un log igual que un `\n`. Es el
único cambio respecto de la regla literal y cumple el criterio de aceptación tal como está
escrito.

## Verificaciones

Todo con `verificar.sh`; el código de salida real está en `verificacion.txt`.

| Tarea | Comando | Exit |
|---|---|---|
| 1 (rojo) | `pytest -q tests/test_correccion.py` | 2 (rojo esperado) |
| 1 | `pytest -q && ruff check . && ruff format --check . && mypy` | 0 |
| 2 (rojo) | `pytest -q -k sesion_mqtt_persistente` | 1 (rojo esperado) |
| 2 | `pytest -q && ruff check . && ruff format --check . && mypy` | 0 |
| final | `pytest -q && ruff check . && mypy` | 0 — 475 tests |
| final | `red-team-fuzzer .` | 0 — 0 ALTO, 0 MEDIO |
| final | `universal-pattern-detector --with-semgrep .` | 0 — 0 ALTO, 0 MEDIO, 1 BAJO |

El único hallazgo BAJO es «Lista larga de parámetros» en `MqttBus.__init__` (8 argumentos):
es **preexistente** (el diff de `bus.py` solo agrega `clean_session=False`) y está en el
`__init__`, no en lo que el plan pedía cambiar. No se corrigió: el plan dice explícitamente
que la solución no amerita patrón de diseño, y meter un Builder o un Parameter Object sería
salirse del alcance.

## Fuera de alcance

No se tocó: autenticación de go2rtc, bot, voice, agent, web; ni el formato del log.
