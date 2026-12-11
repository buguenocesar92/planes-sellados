Se ha revisado la implementación realizada por MiniMax contra el plan sellado (`plan.md`), el diff (`diff.patch`), el historial de commits (`log.txt`), la salida de verificaciones (`verificacion.txt`) y los archivos correspondientes en el repositorio.

---

### 1. Cumplimiento de Criterios de Aceptación

- **Tarea 1 — `presupuesto` en el vocabulario de errores:**
  - `src/patron_oportuno/herramientas.py`: Se incorporó `"presupuesto"` al conjunto `ERRORES` (línea 54). Con esto se evita que `mcp_servidor._resultado` degrade el error a `fallo_interno` al agotarse el límite de CPU o memoria en `revisar_cambio`.
  - `tests/test_mcp_errores.py`: Se implementó el test `test_presupuesto_llega_como_error_estructurado_sin_convertirse_en_fallo_interno` (líneas 143-147) validando que `"presupuesto"` pertenece a `herramientas.ERRORES`, que `resultado.is_error` es `True` y que `resultado.structured_content == {"error": "presupuesto"}`.
  - Verificación: Pasó en rojo inicialmente (`exit=1`) y en verde tras el cambio (16 pruebas pasadas en `tests/test_mcp_errores.py`).

- **Tarea 2 — Documentación de topes de presupuesto en README:**
  - `README.md`:
    - En la tabla de la sección `## CLI` (líneas 75-76), se documentaron las opciones `[--max-cpu S] [--max-memoria MB]` tanto para `medidas` como para `revisar`.
    - Bajo la tabla (líneas 81-85), se agregó el párrafo explicativo con los valores por defecto (60 s CPU, 60 + `--max-segundos` en modo árbol, 2048 MB de `RLIMIT_AS`), la salida con código 3, error por stderr sin stdout y la aclaración de compatibilidad con Linux.
    - En la sección `## Servidor MCP` (líneas 122-123), se documentó que `revisar_cambio` se ejecuta con tope y devuelve `{"error": "presupuesto"}` al agotarse.

- **Tarea Final:**
  - Suite de pruebas completa: 821 pasadas (`exit=0`).
  - Linter: `.venv/bin/ruff check src tests scripts` pasó limpio (`exit=0`).
  - `red-team-fuzzer`: 0 ALTO, 0 MEDIO (`exit=0`).
  - `universal-pattern-detector`: 0 ALTO, 0 MEDIO, 6 BAJO (todos preexistentes fuera del alcance en `cli.py`, `herramientas.py` y `hook.py`).

---

### 2. Análisis del Cambio en `tests/test_readme.py` (Alcance)

- En `tests/test_readme.py` (`_opciones`, líneas 33-41), la función original extraía opciones haciendo un regex sobre la salida completa de `--help`. Debido a que la descripción del argumento `--max-cpu` en `cli.py` menciona `--todo/--base` y `--max-segundos`, el test extraía erróneamente estas cadenas como opciones declaradas del subcomando `medidas`.
- Para cumplir el plan sin documentar opciones inexistentes en la tabla de `medidas`, MiniMax ajustó `_opciones` para delimitar la búsqueda al bloque `usage:`.
- El cambio no modifica código de producción en `src/`, mantiene estrictas las aserciones contra opciones inventadas o no documentadas y resuelve un defecto de extracción del propio test de documentación. Se considera justificado y dentro del propósito de la tarea.

---

### 3. Seguridad y Secretos

- No se introducen regresiones, riesgos de inyección, IDOR ni SSRF.
- No se exponen credenciales, tokens ni secretos en el código ni en la documentación.

---

VEREDICTO: APROBADO
