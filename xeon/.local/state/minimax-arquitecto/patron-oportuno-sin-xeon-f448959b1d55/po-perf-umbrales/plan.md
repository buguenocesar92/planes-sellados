# Plan po-perf-umbrales — los topes de rendimiento del extractor PHP dejan de ser frágiles en máquinas cargadas

Rama `integracion/ronda2` (PR #5). El CI del Xeon corrió dos veces el mismo commit `54cff4b`: el run `push` salió verde (851 pasan) y el `pull_request` falló solo en `tests/test_php_rendimiento.py::test_mil_niveles_if_foreach` con `assert 4.432151478999998 < 4.0` (run 45010692080). En local ese caso tarda ~2,9 s. Es ruido de una VM cargada contra un tope absoluto, no una regresión: el código cúbico anterior tardaba minutos en ese caso.

## Diagnóstico

- `tests/test_php_rendimiento.py:26` — `segundos(caso, repeticiones=1, tope=30.0)` mide una sola corrida por defecto: el mínimo de una muestra absorbe todo el ruido del host.
- `tests/test_php_rendimiento.py:36-65` — topes absolutos (2,0 / 4,0 / 3,0 s) sin margen para máquinas lentas; el más ajustado es `if-foreach-1000` (2,9 s locales contra 4,0).
- `tests/test_php_rendimiento.py:111-115` — `test_crecimiento_subcubico` ya es relativo (razón 800/200) y es el que discrimina cúbico de cuadrático; su aserción no cambia, solo sus topes de pared.
- `tests/test_php_rendimiento.py:99-108` — `test_corpus_completo_rapido` tiene su propio `timeout=60` fijo.
- `.github/workflows/ci.yml` — el paso Tests no declara ninguna holgura de tiempo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un factor de escala leído del entorno y más repeticiones en una función de test existente.

## Tarea 1 — Factor de holgura y mejor de tres

Archivos: `tests/test_php_rendimiento.py`, `.github/workflows/ci.yml`, nuevo `tests/test_php_rendimiento_factor.py`.

1. En `tests/test_php_rendimiento.py`:
   - Agrega una constante de módulo `FACTOR = _factor()` con:

     ```python
     def _factor() -> float:
         valor = os.environ.get("PO_FACTOR_TIEMPO", "1")
         try:
             factor = float(valor)
         except ValueError:
             return 1.0
         return factor if 1.0 <= factor <= 20.0 else 1.0


     FACTOR = _factor()
     ```

     `FACTOR = _factor()` va inmediatamente después de `_factor` y antes de `segundos` (la firma de `segundos` lo usa en su valor por defecto).

     (importa `os`).
   - El valor por defecto de `repeticiones` en `segundos` pasa de 1 a 3 (mejor de tres), salvo donde un test ya pase otro valor.
   - Cada tope absoluto de las líneas 36-65 y el de `test_corpus_completo_rapido` (`< 10.0`) se multiplica por `FACTOR` (p. ej. `assert segundos("if-foreach-1000") < 4.0 * FACTOR`). El `tope=` de pared de `segundos` (30 s por defecto) también se multiplica por `FACTOR`.
   - `test_crecimiento_subcubico` conserva su aserción relativa (`grande < 24 * chico + 0.5`), pero sus `tope=` de pared pasan a `30.0 * FACTOR`.
   - En `test_corpus_completo_rapido`, el `timeout=60` del `subprocess.run` pasa a `60 * FACTOR`.
2. En `.github/workflows/ci.yml`, en el `env` del paso Tests, agrega `PO_FACTOR_TIEMPO: "3"` (las VMs del Xeon comparten el host con otras VMs; un algoritmo cúbico seguiría fallando por órdenes de magnitud).
3. Nuevo `tests/test_php_rendimiento_factor.py`:

```python
from pathlib import Path

import pytest

import test_php_rendimiento


@pytest.mark.parametrize("valor, esperado", [(None, 1.0), ("3", 3.0), ("1.5", 1.5), ("0.5", 1.0),
                                             ("50", 1.0), ("abc", 1.0), ("", 1.0)])
def test_factor_desde_el_entorno(monkeypatch, valor, esperado):
    if valor is None:
        monkeypatch.delenv("PO_FACTOR_TIEMPO", raising=False)
    else:
        monkeypatch.setenv("PO_FACTOR_TIEMPO", valor)
    assert test_php_rendimiento._factor() == esperado


def test_ci_declara_el_factor_en_el_paso_tests():
    """Sin PyYAML: el `env` con PO_FACTOR_TIEMPO debe estar dentro del bloque del paso `- name: Tests`."""
    lineas = (Path(__file__).resolve().parents[1] / ".github/workflows/ci.yml").read_text().splitlines()
    inicio = next(i for i, linea in enumerate(lineas) if linea.strip() == "- name: Tests")
    sangria = len(lineas[inicio]) - len(lineas[inicio].lstrip())
    bloque = []
    for linea in lineas[inicio + 1:]:
        if linea.strip() and len(linea) - len(linea.lstrip()) <= sangria:
            break
        bloque.append(linea)
    activas = [linea.split("#", 1)[0] for linea in bloque]
    assert any(linea.strip() == "env:" for linea in activas)
    assert any(linea.strip() == 'PO_FACTOR_TIEMPO: "3"' for linea in activas)


def test_mejor_de_tres_por_defecto():
    import inspect

    assert inspect.signature(test_php_rendimiento.segundos).parameters["repeticiones"].default == 3


def test_todos_los_topes_absolutos_escalan_con_el_factor():
    import ast

    fuente = (Path(__file__).resolve().parent / "test_php_rendimiento.py").read_text()
    arbol = ast.parse(fuente)
    comparaciones = 0
    for nodo in ast.walk(arbol):
        if isinstance(nodo, ast.Compare) and len(nodo.ops) == 1 and isinstance(nodo.ops[0], ast.Lt):
            derecha = ast.unparse(nodo.comparators[0])
            izquierda = ast.unparse(nodo.left)
            if izquierda.startswith("segundos(") or izquierda.startswith("float(p.stdout)"):
                comparaciones += 1
                assert "FACTOR" in derecha, f"tope sin FACTOR: {izquierda} < {derecha}"
    assert comparaciones >= 9
    for nodo in ast.walk(arbol):
        if isinstance(nodo, ast.keyword) and nodo.arg in {"tope", "timeout"}:
            valor = ast.unparse(nodo.value)
            assert valor == "tope" or "FACTOR" in valor, f"{nodo.arg} sin FACTOR: {valor}"
    firma = next(n for n in ast.walk(arbol) if isinstance(n, ast.FunctionDef) and n.name == "segundos")
    nombres = [x.arg for x in firma.args.args]
    defectos = dict(zip(nombres[-len(firma.args.defaults):], firma.args.defaults))
    assert "FACTOR" in ast.unparse(defectos["tope"])
```

Si `tests/test_php_rendimiento.py` no se puede importar como módulo `test_php_rendimiento` desde otro test (por cómo pytest arma `sys.path`), ajusta el import con el mismo mecanismo que ya usa `tests/test_php_dorado.py` para importar `test_php` y `sinteticos_php`.

Verificación: `.venv/bin/pytest -q tests/test_php_rendimiento_factor.py tests/test_php_rendimiento.py`.

4. En `README.md`, sección `## Desarrollo y tests`, una línea: `PO_FACTOR_TIEMPO` (1 a 20, por defecto 1) multiplica los topes de tiempo de `tests/test_php_rendimiento.py`; el CI del Xeon usa 3. No la exportes en tu entorno local o los topes se aflojan.

## Tarea final

- `uv pip install --python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q` → todo en verde.
- `.venv/bin/ruff check src tests scripts` → sin errores.
- `red-team-fuzzer --base 54cff4b .` y `universal-pattern-detector --with-semgrep --base 54cff4b .`.

## Fuera de alcance

- Cambiar `php.py`, los sintéticos, la salida dorada o la aserción relativa de `test_crecimiento_subcubico` (sus topes de pared sí pasan a `30.0 * FACTOR`); reintentar tests automáticamente (pytest-rerunfailures).

PLAN_LISTO
