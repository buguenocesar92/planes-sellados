# Plan po-ajuste-ronda2 — alinear el vocabulario de errores del MCP y el README tras integrar las cuatro ramas

Rama `integracion/ronda2` (desde `origin/develop` + `feature/po-ci`, `bugfix/po-presupuesto-cpu`, `feature/po-medicion-multilenguaje`, `feature/po-pulido-mcp-docs`, ya fusionadas). La suite da 818 verdes y 2 rojos, ambos por la cruza de dos ramas aprobadas por separado.

## Diagnóstico

- `tests/test_mcp_errores.py::test_todo_codigo_de_error_de_la_fachada_esta_en_el_vocabulario` falla: `src/patron_oportuno/herramientas.py:190` (de `po-presupuesto-cpu`) devuelve `{"error": "presupuesto"}`, pero `herramientas.ERRORES` (`herramientas.py:38`, de `po-pulido-mcp-docs`) no lo incluye. Consecuencia real: `mcp_servidor._resultado` convertiría ese error en `fallo_interno`.
- `tests/test_readme.py::test_la_tabla_cubre_todas_las_opciones_de_cada_subcomando` falla: la tabla de la sección `## CLI` de `README.md` (líneas ~74-75) no documenta `--max-cpu` ni `--max-memoria`, que `po-presupuesto-cpu` agregó a `medidas` y `revisar` (`python -m patron_oportuno medidas --help`, `revisar --help`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es agregar un código a un conjunto existente y dos opciones a una tabla de documentación.

## Tarea 1 — `presupuesto` en el vocabulario de errores

Archivos: `src/patron_oportuno/herramientas.py`, `tests/test_mcp_errores.py`.

1. Agrega `"presupuesto"` a `ERRORES` en `herramientas.py`.
2. Agrega al final de `tests/test_mcp_errores.py` este test (ajusta el import si el archivo ya importa esos nombres):

```python
def test_presupuesto_llega_como_error_estructurado_sin_convertirse_en_fallo_interno():
    from patron_oportuno import herramientas, mcp_servidor

    assert "presupuesto" in herramientas.ERRORES
    resultado = mcp_servidor._resultado({"error": "presupuesto"})
    assert resultado.is_error is True
    assert resultado.structured_content == {"error": "presupuesto"}
```

Si `_resultado` tiene otro nombre o firma en `mcp_servidor.py`, usa la función real que convierte la respuesta de la fachada en `CallToolResult` y mantén las tres aserciones.

Verificación: `.venv/bin/pytest -q tests/test_mcp_errores.py`.

## Tarea 2 — README: opciones de presupuesto

Archivos: `README.md`.

1. En la tabla de `## CLI`, la fila de `medidas` pasa a citar `` `medidas ARCHIVO [--raiz RAIZ] [--max-cpu S] [--max-memoria MB]` `` y la de `revisar` agrega `[--max-cpu S] [--max-memoria MB]` al final de su invocación entre backticks.
2. Debajo de la tabla, un párrafo corto: `--max-cpu` son segundos de CPU del proceso (por defecto 60; en modo árbol 60 + `--max-segundos`) y `--max-memoria` el tope de memoria virtual en MB (por defecto 2048); al agotarse cualquiera de los dos, la CLI termina con código 3, mensaje en la salida de error y sin salida estándar. Solo en Linux; en otros sistemas avisa y corre sin tope. Toma los valores por defecto del `--help` real y no inventes otros.
3. En `## Servidor MCP`, menciona que `revisar_cambio` corre la revisión con tope de CPU y memoria y que, si lo agota, devuelve `{"error": "presupuesto"}`.

Verificación: `.venv/bin/pytest -q tests/test_readme.py`.

## Tarea final

- `uv pip install --python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q` → todo en verde.
- `.venv/bin/ruff check src tests scripts` → sin errores.
- `red-team-fuzzer --base origin/develop .` y `universal-pattern-detector --with-semgrep --base origin/develop .`.

## Fuera de alcance

- Cualquier otro cambio de código o de documentación; reabrir lo aprobado en las cuatro ramas.

PLAN_LISTO
