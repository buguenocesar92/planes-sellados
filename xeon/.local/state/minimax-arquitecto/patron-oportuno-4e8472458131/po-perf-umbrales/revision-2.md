**Revisión de po-perf-umbrales: aprobada, sin cambios pendientes**

Revisé el diff completo desde `54cff4b` contra el plan sellado, junto con `log.txt`, `verificacion.txt` y el archivo real `tests/test_php_rendimiento.py`. La revisión anterior (`revision-1.md`) no dejó ítems abiertos, así que no hay nada [REPETIDO].

**Cumplimiento del plan, Tarea 1**
- **`_factor()` y `FACTOR`** (`tests/test_php_rendimiento.py:27-37`): la función es idéntica a la del plan. `FACTOR` queda entre `_factor` y `segundos`, y se agregó `import os`.
- **Firma de `segundos`:** ahora es `segundos(caso, repeticiones=3, tope=30.0 * FACTOR)`, como pide el plan.
- **Topes escalados:** los 8 topes absolutos (`2.0`, `4.0` y `3.0`) ahora van multiplicados por `FACTOR`. También `float(p.stdout) < 10.0 * FACTOR`, `timeout=60 * FACTOR` (línea 121) y `tope=30.0 * FACTOR` en `test_crecimiento_subcubico` (línea 127).
- **Aserción relativa:** `grande < 24 * chico + 0.5` quedó intacta. No hay otra aserción de tiempo sin escalar; `test_profundidades_igual_al_calculo_por_pares` no mide tiempo.
- **CI:** `.github/workflows/ci.yml` tiene `PO_FACTOR_TIEMPO: "3"` dentro del `env` del paso Tests.
- **Tests de aceptación:** `tests/test_php_rendimiento_factor.py` copia el bloque del plan tal cual y agrega un test, `test_el_factor_del_modulo_se_lee_al_importar`. Ese test viene de una sugerencia de `critica-plan.md`, no contradice el plan y refuerza la comprobación de que `FACTOR` sale de `_factor()`. El AST cuenta exactamente 9 comparaciones (8 de `segundos(...)` y 1 de `float(p.stdout)`), que es el mínimo de 9 que exige el test.
- **README:** tiene la línea pedida en `## Desarrollo y tests`.

**Verificaciones (contrastadas con el diff)**
- El rojo es creíble: hay 11 fallos y cada uno tiene la causa esperada (falta `_factor`, falta `FACTOR`, `1 == 3`, el CI no tiene la variable y `anidado-800 < 2.0` no usa `FACTOR`).
- Los comandos registrados coinciden con los del plan y todos terminaron con exit 0: verde en la Tarea 1 (22 tests) y en el cierre suite completa (866), `ruff`, `red-team-fuzzer` y `universal-pattern-detector`. El último dice «0 archivos analizados»; el plan no fija una salida esperada y el cambio no toca código de producción, así que no lo bloqueo.

**Alcance y seguridad**
- No se tocaron `php.py`, los sintéticos ni la salida dorada, y no se agregó `pytest-rerunfailures`.
- El commit `9953f4d` solo guarda un artefacto `.superpowers` del slug anterior (po-auditoria-2), sin código. Los logs de construcción modificados y sin commitear son del propio flujo.
- No hay inyección, SSRF, IDOR ni secretos. La variable de entorno se convierte con `float` y se acota entre 1 y 20, y no llega a ningún comando.

**Observación menor, no bloqueante:** en `tests/test_php_rendimiento_factor.py:18-27`, si el `assert FACTOR == 4.0` fallara después del `reload`, el módulo quedaría cargado con `FACTOR=4` para los tests que corran después en el mismo proceso. Hoy no afecta: los tests de rendimiento corren antes por orden alfabético y la aserción pasa. Si se quisiera blindar, bastaría con un `try/finally` que haga `monkeypatch.undo()` y `importlib.reload(...)`.

VEREDICTO: APROBADO
