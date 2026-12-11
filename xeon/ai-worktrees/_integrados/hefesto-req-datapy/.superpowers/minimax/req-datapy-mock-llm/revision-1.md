Revisé la ronda 1 de req-datapy-mock-llm contra el plan sellado. El cambio cumple las dos tareas y no encontré nada que corregir.

**Tarea 1 (el modo mock apaga el LLM)**
- **Código:** en `data-py/src/hefesto_requerimientos/api.py:156-160`, el proveedor queda en `None` cuando `REQUERIMIENTOS_MODO == "mock"`. Es la misma condición que usa `anonimizador.py:202`, así que el valor de `REQUERIMIENTOS_LLM` ya no importa. Trae el comentario de una línea que pide el plan (Ley 21.719). Fuera del modo mock, el proveedor se sigue armando con `proveedor_desde_entorno()`, como antes.
- **README:** `data-py/README.md:230` agrega el texto pedido.
- **Test:** `data-py/tests/test_requerimientos_mock_llm.py` es idéntico al del plan, carácter por carácter, y no se tocó ningún test existente.
- **Rojo real:** antes del arreglo, los dos tests `modo_mock` fallaron porque salía una petición a `api.anthropic.com/v1/messages` (`verificacion.txt:1-56`).
- **Verde:** después, el comando completo da `4 passed`, mypy limpio, `All checks passed!` y `38 files already formatted`, con salida 0 (`verificacion.txt:252-264`).

**Tarea 2 (límite de cuerpo sin content-length)**
- No hay cambio de código, como dice el plan. Los dos tests dan `2 passed` (`verificacion.txt:265-282`).
- El test de 413 comprueba de verdad que el pedido va en `transfer-encoding: chunked` y sin `content-length`.

**Verificación final** (`verificacion.txt:283-315`)
- El comando completo del plan sale con 0: `uv lock --check`, ruff, ruff format, mypy, bandit y pytest con 221 tests en verde.
- `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` no dan hallazgos ALTO ni MEDIO.
- Hay tres corridas anteriores que conviene conocer, aunque ninguna afecta el resultado:
  - Dos fallaron por lint (I001 y E501, de cuando el test no estaba copiado tal cual).
  - Otra encadenaba con `;`, lo que tapaba el código de salida real.
  - Una final omitía `ruff check`.
  
  Las tres quedaron reemplazadas por corridas completas posteriores con salida 0, y el diff coincide con esas salidas.

**Alcance y seguridad**
- El cambio toca solo los tres archivos previstos: `api.py`, el README y el test nuevo.
- La clave del test es un valor falso escrito en `tmp_path` con permisos 600. El espía intercepta `httpx` y no sale a la red.
- No hay secretos en el código, ni superficie nueva de inyección, IDOR o SSRF. El cambio quita una salida de datos hacia el LLM en vez de agregar una.

VEREDICTO: APROBADO
