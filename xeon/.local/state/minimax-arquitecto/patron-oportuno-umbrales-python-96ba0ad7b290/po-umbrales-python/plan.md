# po-umbrales-python: Extract Method en Python con >40 líneas o CC >10

- **Entidad:** Hefesto (cuenta personal). **Repo:** `Hefesto-spa/patron-oportuno`.
- **Rama:** `feature/po-calibracion-lenguaje-r2` (sale de `origin/feature/po-calibracion-lenguaje` = `316420a`, PR #12
  en borrador, con `origin/develop` = `2c47d16` ya integrado por el arquitecto).
- **Worktree:** `/home/cesar/ai-worktrees/patron-oportuno-umbrales-python` (con `.venv` instalado desde
  `requirements-ci.txt` por hash; no instalar nada más).
- **Base:** `f2b7761db528c6a23fc6d891f87457cba68bcb64` (commit de merge con develop; HEAD está ahí al sellar).
- **Constructor:** MiniMax; si MiniMax no tiene saldo, construye `sonnet`. **Revisión:** si construyó MiniMax, revisa
  Opus; si construyó sonnet, revisa Copilot y su aprobación cuenta como segunda casa (2).

## Datos de cliente: no

Solo código, corpus propio ya versionado y documentos de medición. Ningún dato personal ni de clientes.

## Diagnóstico

Decisión del dueño (6-dic-2026), que reemplaza la propuesta «6/1/4 con X2» del PR #12: en Python, Extract Method se
sugiere cuando una función tiene **más de 40 líneas o complejidad ciclomática mayor que 10**. PHP queda igual byte a
byte y TypeScript sigue heredando PHP.

- `src/patron_oportuno/reglas.py:29-46`: `UMBRALES`, calibrados con PHP. No se tocan.
- `src/patron_oportuno/reglas.py:50-54`: `UMBRALES_POR_LENGUAJE` (lo agregó el PR #12). Hoy
  `"python": {"frag_entradas": 6, "frag_salidas": 1, "frag_sent": 4, "em_exigir_x2": True}`. Eso es el «6/1/4»:
  un fragmento es separable con **≤6 entradas, ≤1 salida y ≥4 sentencias**, y además se exige una **segunda señal
  (X2)**. Sale del barrido `docs/medicion/calibracion-lenguajes-20261123/` (`barrido.py`, `barrido.json`,
  `final.json`, `final.txt`), que fija `tests/test_calibracion_lenguajes.py` y
  `tests/test_umbrales_lenguaje.py::test_overrides_coinciden_con_la_propuesta_del_barrido`.
- `src/patron_oportuno/reglas.py:59-63`: `umbrales_para(lenguaje)` = `UMBRALES` + override; `tsx` → `typescript`;
  desconocido → PHP. Se conserva.
- `src/patron_oportuno/reglas.py:143-172` (`_extract_method`) y `:175-182` (`_dispara_extract_method`): la regla PHP
  dispara por `n_sent ≥ 25`, `n_nodos ≥ 500`, `bytes ≥ 4000` o fragmentos repetidos, y decide por fragmentos
  separables y `declarativo`. **No mide líneas de función ni complejidad ciclomática.**
- `src/patron_oportuno/python.py:864-906` (`_unidad`): la unidad Python trae `linea_inicio` (línea del `def`, sin
  decoradores) y `linea_fin`, pero **no** `lineas` ni `complejidad`. El extractor es tree-sitter, no `ast`.
- `src/patron_oportuno/flanco.py:59-75` (`metricas`) y `:78-87` (`rearma`): la histéresis del hook usa
  `n_sent/n_nodos/bytes/dup_hash` al 80 %. Con la regla nueva, una función Python de 45 líneas y pocas sentencias
  **rearmaría en cada edición** y avisaría de nuevo cada vez. Hay que rearmar por líneas y CC.
- `src/patron_oportuno/estado.py:66` (`_CLAVES_METRICAS`) y `:243-249`: el estado exige exactamente esas cinco
  métricas; agregar `lineas`/`complejidad` sin tocar esto invalida el estado de los archivos Python.
- `catalogo/catalogo.json:252-257`: motivos de la ficha `extract-method`;
  `tests/test_herramientas_explicar.py:51-53` exige que cada motivo de `reglas.MOTIVOS` tenga ficha una sola vez.
- `tests/test_reglas_extra.py:40-45` formatea cada plantilla de `_MENSAJES` solo con `simbolo, n, k, o, g`, y
  `:104-106` fija `len(MOTIVOS) == 19`.
- `tests/test_medicion_regenerada.py:88-90` y `tests/test_comparar_lenguajes.py:105` fijan las cifras de Python
  medidas con «6/1/4» (0.7833 / 0.05). `scripts/comparar_lenguajes.py:53-54` y `README.md:147-152` citan el barrido.
- `.superpowers/minimax/po-calibracion-lenguaje/*` está versionado por el PR (plan, reporte, revisión,
  verificación). No va en PRs. `develop` **no** lo ignora en `.gitignore` (de hecho versiona otros
  `.superpowers/minimax/*`), así que **no se toca `.gitignore`**; el checkout ya lo excluye por
  `.git/info/exclude` (`/.superpowers/`), por lo que al sacarlo del índice el árbol queda limpio.

### Lo que el arquitecto midió sobre la base (6-dic-2026)

- Suite completa en la base: `1004 passed` (`carga-segura … .venv/bin/pytest -q`).
- Ensayo completo de este plan en un worktree desechable sobre `f2b7761` (`~/ai-worktrees/po-umbrales-ensayo`,
  ya borrado), con todos los cambios de las Tareas 2-4 aplicados: suite completa `1034 passed` (base: `1004`; +30 tests nuevos, −barrido) y `ruff check src tests scripts` limpio; `src/patron_oportuno/php.py`, `typescript.py` y las mediciones PHP/TypeScript sin diff. Los ajustes de la ronda 2 de crítica se probaron sobre el prototipo (archivos tocados: 135 passed, ruff limpio).
- `.venv/bin/ruff --version` = `ruff 0.12.12`; `ruff check src tests scripts` sobre `f2b7761`: `All checks passed!`.
- La gramática tree-sitter-python 0.25.0 no tiene `except_group_clause` (`id_for_node_kind` → `None`): `except*`
  sale como `except_clause` y ya cuenta; el caso `try_star` del test lo fija.
- La medición Python regenerada da **exactitud 0.5 y sobreingeniería 0.575 (23/40)**, Extract Method TP 11 / FP 29 /
  FN 1 (precisión 0.275, recall 0.9167). Antes: develop 0.65 / 0.15; PR #12 0.7833 / 0.05. **Es una caída fuerte de
  exactitud y una sobreingeniería alta; el dueño la decidió y el plan la fija tal cual en los tests.** PHP y
  TypeScript regeneran idénticos.
- Complejidad: se cuenta sobre el árbol tree-sitter que ya produce la unidad (no se re-parsea con `ast`, que
  además falla con un archivo con error de sintaxis). Los nodos son exactamente los equivalentes a la regla `ast`
  pedida y el test lo fija contra un oráculo `ast` en cada caso. Única diferencia declarada: los decoradores no
  cuentan (el nodo `function_definition` no los incluye; el oráculo recorre firma y cuerpo, no `decorator_list`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son dos reglas de Extract Method (la calibrada de PHP y la de
  tamaño de Python) elegidas por la presencia de un umbral; dos casos no justifican Strategy (la regla pide al menos
  3 casos concretos o acoplamiento probado). Un `if` al inicio de `_extract_method` basta.

## Restricciones del constructor

- Constructor: MiniMax (o `sonnet` si MiniMax no tiene saldo). Trabaja solo en el worktree de arriba.
- **Prohibido:** Docker, red, `push`, PR, `merge`, `stash`, `reset`, `rebase`, `checkout`, `commit --amend`,
  `pip`/`uv` install o cualquier instalación de paquetes.
- Nunca `pkill`/`killall`: si hay que matar un proceso, solo por PID propio (`kill <PID>`).
- Prohibido exportar o usar `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `CARGA_MAX_*`, `--no-verify`, `core.hooksPath` u otra
  forma de saltar hooks. Si un hook bloquea, se anota en el informe y no se rodea.
- Solo se tocan los archivos listados en el **Alcance** de cada tarea.
- Los tests de este plan se copian **literales**; no se editan para que pasen. Si uno parece mal, se para y se
  reporta en `bloqueo.md`.
- Commits en español, sin `Co-Authored-By` ni ninguna atribución a IA. Forma literal:
  `git -c core.fsmonitor=false commit --only -F .superpowers/minimax/po-umbrales-python/msg-N.txt -- <rutas>`
  (salvo la excepción justificada de la Tarea 1).
- `verificacion.txt` solo lo anexa `verificar.sh`; no se edita, no se regenera, no se borra.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos desde la raíz del worktree.

## Tarea 1: sacar `.superpowers/minimax/po-calibracion-lenguaje` del índice

**Alcance:** solo el índice de `.superpowers/minimax/po-calibracion-lenguaje/` (los archivos quedan en disco). No se
toca `.gitignore`.

**Por qué está en este plan:** lo pide el coordinador en el encargo de este plan (6-dic-2026) y es regla vigente
desde el 2-dic-2026 (coordinador Hefesto, al revisar los PR #49-#51 de Hefesto): «un PR no debe añadir
`.superpowers/minimax/<slug>/plan.md`; si ya está, `git rm --cached` + commit plano». Que `develop` arrastre
artefactos de antes de esa regla no cambia que este PR no los agregue.

Rojo (falla porque hoy están versionados):

```bash
bash $S/verificar.sh po-umbrales-python 1 --rojo 'test -z "$(git ls-files .superpowers/minimax/po-calibracion-lenguaje)"'
```

Cambio:

```bash
git rm -r -q --cached .superpowers/minimax/po-calibracion-lenguaje
test -z "$(git diff --cached --name-only | grep -v '^\.superpowers/minimax/po-calibracion-lenguaje/')"   # índice solo con esas bajas
printf '%s\n' 'Saca del índice los artefactos de .superpowers del PR #12' '' 'Los planes y revisiones del flujo no van en PRs; quedan en disco, excluidos por .git/info/exclude.' > .superpowers/minimax/po-umbrales-python/msg-1.txt
git -c core.fsmonitor=false commit -F .superpowers/minimax/po-umbrales-python/msg-1.txt
```

**Excepción a `--only`, justificada:** `git commit --only -- <ruta>` toma la ruta desde el árbol de trabajo, y aquí
los archivos siguen en disco: volvería a agregarlos. Por eso se comprueba antes que el índice tiene solo estas bajas
(la línea `test -z …`; si sale distinto de 0, parar y reportar) y se commitea sin `--only`.

Verde:

```bash
bash $S/verificar.sh po-umbrales-python 1 'test -z "$(git ls-files .superpowers/minimax/po-calibracion-lenguaje)" && test -f .superpowers/minimax/po-calibracion-lenguaje/plan.md && git check-ignore -q .superpowers/minimax/po-calibracion-lenguaje/plan.md && test -z "$(git status --porcelain)" && test -z "$(git show --name-status --format= HEAD | grep -vE '^D[[:space:]]+\.superpowers/minimax/po-calibracion-lenguaje/')"'
```

Aceptación: `git ls-files .superpowers/minimax/po-calibracion-lenguaje` vacío, archivos en disco, árbol limpio, el
commit solo contiene esas bajas.

## Tarea 2: líneas y complejidad ciclomática por función Python

**Alcance:** `src/patron_oportuno/python.py`, `tests/test_complejidad_python.py` (nuevo).

Test (nuevo, literal, se escribe primero):

```python
"""Líneas y complejidad ciclomática de cada función Python (umbral del dueño: >40 líneas o CC >10)."""

import ast
import sys

import pytest

from patron_oportuno.python import extraer

# nombre: (fuente, complejidad esperada, líneas esperadas)
CASOS = {
    "vacia": ("def f():\n    return 1\n", 1, 2),
    "if_elif_else": (
        "def f(a):\n    if a > 1:\n        return 1\n    elif a < 0:\n        return 2\n"
        "    else:\n        return 3\n", 3, 7),
    "bucles": (
        "async def f(xs):\n    for x in xs:\n        pass\n    async for y in xs:\n        pass\n"
        "    while xs:\n        break\n", 4, 7),
    "try": (
        "def f():\n    try:\n        g()\n    except ValueError:\n        pass\n"
        "    except (KeyError, TypeError) as e:\n        pass\n    else:\n        pass\n"
        "    finally:\n        pass\n", 3, 11),
    "try_star": (
        "def f():\n    try:\n        g()\n    except* ValueError:\n        pass\n"
        "    except* TypeError:\n        pass\n", 3, 7),
    "with_assert": (
        "def f(p):\n    with open(p) as a, open(p) as b:\n        assert a\n    x = 1\n", 3, 4),
    "comprensiones": (
        "def f(xs):\n    a = [x for x in xs if x]\n    b = {x: y for x in xs for y in xs}\n"
        "    c = (x for x in xs)\n    d = {x for x in xs}\n", 6, 5),
    "bool_ops": ("def f(a, b, c):\n    return a and b or c and not a\n", 4, 2),
    "match_case": (
        "def f(v):\n    match v:\n        case 1:\n            return 'a'\n"
        "        case [x, y] if x:\n            return 'b'\n        case _:\n            return 'c'\n", 4, 8),
    "anidada_y_ternario": (
        "def f(xs):\n    def g(y):\n        if y:\n            return 1\n"
        "    return [g(x) for x in xs] if xs else None\n", 3, 5),
}


def _unidad(fuente, simbolo="-::f"):
    (unidad,) = [u for u in extraer(fuente.encode())["unidades"] if u["simbolo"] == simbolo]
    return unidad


def _cc_ast(fuente):
    """Oráculo: la regla escrita sobre ast (if/elif, for, while, except, with, assert,
    comprensión, bool ops y case suman 1; BoolOp suma len(values) - 1), más 1. Recorre la
    firma y el cuerpo, no los decoradores: el nodo tree-sitter de la función no los incluye."""
    funcion = next(n for n in ast.parse(fuente).body
                   if isinstance(n, (ast.FunctionDef, ast.AsyncFunctionDef)))
    total = 1
    raices = [funcion.args, *funcion.body]
    for nodo in (n for raiz in raices for n in ast.walk(raiz)):
        if isinstance(nodo, (ast.If, ast.For, ast.AsyncFor, ast.While, ast.ExceptHandler,
                             ast.With, ast.AsyncWith, ast.Assert, ast.comprehension,
                             ast.match_case)):
            total += 1
        elif isinstance(nodo, ast.BoolOp):
            total += len(nodo.values) - 1
    return total


@pytest.mark.parametrize("nombre", sorted(CASOS))
def test_complejidad_y_lineas_exactas(nombre):
    fuente, complejidad, lineas = CASOS[nombre]
    unidad = _unidad(fuente)
    assert (unidad["complejidad"], unidad["lineas"]) == (complejidad, lineas)


@pytest.mark.parametrize("nombre", sorted(CASOS))
def test_coincide_con_la_regla_sobre_ast(nombre):
    if nombre == "try_star" and sys.version_info < (3, 11):
        pytest.skip("except* requiere Python 3.11")
    fuente, _, _ = CASOS[nombre]
    assert _unidad(fuente)["complejidad"] == _cc_ast(fuente)


def test_lineas_van_del_def_a_la_ultima_linea_sin_decoradores():
    fuente = "import x\n\n@dec(a or b)\n@dec2(1)\ndef f(a):\n    # comentario\n\n    return a\n"
    unidad = _unidad(fuente)
    assert (unidad["linea_inicio"], unidad["linea_fin"], unidad["lineas"]) == (5, 8, 4)
    assert unidad["complejidad"] == 1 == _cc_ast(fuente)


def test_metodo_mide_igual_que_una_funcion():
    fuente = "class C:\n    def m(self, a):\n        while a and self:\n            a -= 1\n"
    unidad = _unidad(fuente, "C::m")
    assert (unidad["complejidad"], unidad["lineas"]) == (3, 3)


def test_funcion_de_41_lineas_y_cc_11():
    cuerpo = "".join(f"    if a == {i}:\n        a += 1\n" for i in range(10))
    fuente = "def f(a):\n" + cuerpo + "".join("    a += 0\n" for _ in range(20))
    unidad = _unidad(fuente)
    assert (unidad["complejidad"], unidad["lineas"]) == (11, 41)


def test_php_y_typescript_no_cambian_sus_unidades():
    from patron_oportuno.php import extraer as extraer_php
    from patron_oportuno.typescript import extraer as extraer_ts
    (php,) = extraer_php(b"<?php function f($a) { if ($a) { return 1; } return 2; }\n")["unidades"]
    (ts,) = extraer_ts(b"function f(a) { if (a) { return 1; } return 2; }\n")["unidades"]
    for unidad in (php, ts):
        assert "lineas" not in unidad and "complejidad" not in unidad
```

Rojo:

```bash
bash $S/verificar.sh po-umbrales-python 2 --rojo '.venv/bin/pytest -q -p no:cacheprovider tests/test_complejidad_python.py'
```

Cambio en `src/patron_oportuno/python.py` (fragmentos exactos):

1. Debajo de `_UNIDADES = {"function_definition"}`:

```python
# Complejidad ciclomática: 1 + cada nodo de decisión del subárbol de la función (incluye
# funciones anidadas y lambdas). Equivale a contar sobre ast If/For/AsyncFor/While/
# ExceptHandler/With/AsyncWith/Assert/comprehension/match_case y len(BoolOp.values) - 1.
_DECISIONES = {
    "if_statement",
    "elif_clause",
    "for_statement",
    "while_statement",
    "except_clause",
    "with_statement",
    "assert_statement",
    "for_in_clause",
    "boolean_operator",
    "case_clause",
}
```

2. En `_unidad`, en el mismo recorrido que ya existe: `complejidad = 1` junto a `contiene_error = False`, y justo
   después del `if _tiene_error(subnodo): …` (antes de `if not subnodo.is_named: continue`), en dos líneas
   (ruff E701 rechaza la forma de una línea):

```python
        if subnodo.type in _DECISIONES:
            complejidad += 1
```

3. Al final del `dict` que devuelve `_unidad`, después de `"usos_conjuntos_max"`:
   `"lineas": linea_fin - linea_inicio + 1,` y `"complejidad": complejidad,`.

No se toca `php.py` ni `typescript.py`.

Verde:

```bash
bash $S/verificar.sh po-umbrales-python 2 '.venv/bin/pytest -q -p no:cacheprovider tests/test_complejidad_python.py tests/test_python.py tests/test_php.py tests/test_typescript.py && .venv/bin/ruff check src tests scripts'
```

Commit: `msg-2.txt` = «Mide líneas y complejidad ciclomática de cada función Python» + línea en blanco + «Base del
umbral de Extract Method que fijó el dueño: más de 40 líneas o complejidad mayor que 10.»;
`git -c core.fsmonitor=false commit --only -F .superpowers/minimax/po-umbrales-python/msg-2.txt -- src/patron_oportuno/python.py tests/test_complejidad_python.py`

## Tarea 3: regla de Python (>40 líneas o CC >10), flanco, estado, catálogo y mediciones

Va todo junto para que el commit quede con la suite completa en verde: la regla cambia las cifras de Python, que
`tests/test_medicion_regenerada.py` y `tests/test_comparar_lenguajes.py` re-miden, y deja sin sentido
`tests/test_calibracion_lenguajes.py`.

**Qué pasa con «6/1/4» y el barrido:** la decisión del dueño reemplaza la propuesta. Su test
(`tests/test_calibracion_lenguajes.py`) se borra en esta tarea; el directorio del barrido
(`docs/medicion/calibracion-lenguajes-20261123/`) se borra en la Tarea 4 junto con la documentación que lo cita. La
historia queda en git (`316420a`). Las mediciones Python **se regeneran** aquí (local: corpus y fuentes en `corpus/`;
sin red ni Docker). La línea base (`linea-base-*`) y PHP/TypeScript **no** se regeneran: no cambian y el test las
re-mide.

**Alcance:** `src/patron_oportuno/reglas.py`, `src/patron_oportuno/flanco.py`, `src/patron_oportuno/estado.py`,
`catalogo/catalogo.json`, `tests/test_umbrales_lenguaje.py` (se reemplaza entero), `tests/test_reglas_extra.py`
(solo `19` → `20`), `tests/test_medicion_regenerada.py`, `tests/test_comparar_lenguajes.py`,
`tests/test_calibracion_lenguajes.py` (se borra), `docs/medicion/patron-oportuno-python.json`,
`docs/medicion/patron-oportuno-python.md`, `docs/medicion/patron-oportuno-python-sombra.json`,
`docs/medicion/patron-oportuno-python-sombra.md`, `docs/medicion/comparacion-lenguajes.md`.

Test (reemplaza **entero** `tests/test_umbrales_lenguaje.py`, literal):

```python
"""Umbrales por lenguaje: PHP intacto, TypeScript hereda PHP y Python sugiere Extract Method
con más de 40 líneas o complejidad ciclomática mayor que 10 (decisión del dueño, 6-dic-2026)."""

import pytest

from patron_oportuno import estado, flanco
from patron_oportuno.herramientas import explicar
from patron_oportuno.reglas import UMBRALES, UMBRALES_POR_LENGUAJE, evaluar, umbrales_para

# Copia literal de reglas.UMBRALES en develop (2c47d16): los umbrales de PHP no se mueven.
PHP_CALIBRADO = {
    "em_sent": 25, "em_nodos": 500, "em_bytes": 4000, "frag_sent": 6, "frag_entradas": 3,
    "frag_salidas": 2, "frag_profundidad": 3, "em_exigir_x2": False, "declarativo": 0.8,
    "op_params": 5, "op_obligatorios": 5, "op_juntos": 3, "op_grupo": 3, "op_funciones": 3,
    "desp_brazos": 3, "desp_sitios": 2,
}
PYTHON = {"em_lineas_max": 40, "em_cc_max": 10}


def u(**k):
    base = dict(simbolo="C::m", tipo="metodo", linea_inicio=10, linea_fin=49, confiable=True,
                es_constructor=False, n_sent=30, n_nodos=50, bytes=300, parametros=[],
                despachos=[], fragmentos=[], declarativo=0.0, usos_conjuntos_max=0,
                lineas=40, complejidad=10)
    base.update(k)
    return base


def f(li, lf, n=6, ent=1, sal=0, prof=1, h="aaaaaaaaaaaa"):
    return dict(linea_inicio=li, linea_fin=lf, n_sent=n, profundidad=prof,
                entradas=ent, salidas=sal, ancla="rama", hash=h)


def ex(lenguaje, *unidades):
    return {"lenguaje": lenguaje, "tiene_error": False, "primera_linea_error": None,
            "unidades": list(unidades)}


def em(extraccion, umbrales=None):
    return [v for v in evaluar(extraccion, umbrales) if v["regla"] == "extract_method"]


def sin_metricas_python(**k):
    unidad = u(**k)
    del unidad["lineas"], unidad["complejidad"]
    return unidad


# --- Umbrales -------------------------------------------------------------------------------

def test_php_conserva_exactamente_los_umbrales():
    assert UMBRALES == PHP_CALIBRADO
    assert UMBRALES_POR_LENGUAJE == {"php": {}, "python": PYTHON, "typescript": {}}
    assert umbrales_para("php") == PHP_CALIBRADO


@pytest.mark.parametrize("lenguaje", ["typescript", "tsx", None, "", "rust", 3])
def test_typescript_y_desconocidos_heredan_php(lenguaje):
    assert umbrales_para(lenguaje) == PHP_CALIBRADO


def test_python_solo_suma_sus_dos_umbrales():
    assert umbrales_para("python") == {**PHP_CALIBRADO, **PYTHON}


def test_umbrales_para_devuelve_una_copia():
    umbrales_para("python")["em_lineas_max"] = 99
    assert UMBRALES_POR_LENGUAJE["python"]["em_lineas_max"] == 40
    assert "em_lineas_max" not in UMBRALES


# --- Regla de Python ------------------------------------------------------------------------

def test_python_40_lineas_y_cc_10_no_sugiere():
    assert em(ex("python", u(lineas=40, complejidad=10))) == []


def test_python_41_lineas_sugiere():
    (v,) = em(ex("python", u(lineas=41, complejidad=1)))
    assert (v["veredicto"], v["motivo"], v["recomendacion"]) == (
        "conviene", "funcion_extensa", "Extract Method")
    assert v["linea"] == 10 and v["sombra"] is False
    assert v["mensaje"] == ("Extraer método: C::m tiene 41 líneas y complejidad ciclomática 1; "
                            "el umbral es más de 40 líneas o complejidad mayor que 10.")
    assert v["firma_causa"] == ["extract_method", "C::m"]


def test_python_cc_11_sugiere():
    (v,) = em(ex("python", u(lineas=12, complejidad=11)))
    assert (v["veredicto"], v["motivo"]) == ("conviene", "funcion_extensa")


def test_python_ignora_fragmentos_y_declarativo():
    separables = u(lineas=30, complejidad=5, fragmentos=[f(12, 20), f(25, 33)])
    assert em(ex("python", separables)) == []
    assert em(ex("php", separables))[0]["veredicto"] == "conviene"
    (v,) = em(ex("python", u(lineas=60, complejidad=2, declarativo=1.0)))
    assert v["motivo"] == "funcion_extensa"


def test_python_sin_metricas_no_sugiere():
    assert em(ex("python", sin_metricas_python())) == []


def test_python_unidad_no_confiable_sigue_como_error_de_sintaxis():
    (v,) = evaluar(ex("python", u(confiable=False, lineas=99)))
    assert (v["regla"], v["motivo"]) == ("unidad", "error_sintaxis")


def test_umbrales_explicitos_ganan_al_de_python():
    assert em(ex("python", u(lineas=41)), {"em_lineas_max": 50}) == []


def test_umbral_python_parcial_no_rompe_php():
    assert em(ex("php", u(n_sent=3)), {"em_lineas_max": 50}) == []
    m = {"n_sent": 20, "n_nodos": 400, "bytes": 3200, "n_params": 0, "dup_hash": False}
    assert flanco.rearma("extract_method", m, {**umbrales_para("php"), "em_lineas_max": 50}) is True


@pytest.mark.parametrize("lenguaje", ["php", "typescript", "tsx", None])
def test_php_y_typescript_ignoran_lineas_y_complejidad(lenguaje):
    (v,) = em(ex(lenguaje, u(lineas=500, complejidad=90)))
    assert (v["veredicto"], v["motivo"]) == ("no_conviene", "sin_bloques_separables")
    assert em(ex(lenguaje, u(lineas=500, complejidad=90, n_sent=3))) == []


def test_motivo_funcion_extensa_tiene_ficha_de_extract_method():
    r = explicar("funcion_extensa")
    assert (r["ficha"], r["nombre"]) == ("extract-method", "Extract Method")
    assert "40 líneas" in r["frase"] and "10" in r["frase"]


# --- Flanco y estado ------------------------------------------------------------------------

def _aplicar(e, lenguaje, unidad, mtime):
    extraccion = ex(lenguaje, unidad)
    medicion = flanco.Medicion(mtime, f"{mtime:016x}", extraccion, evaluar(extraccion))
    return flanco.aplicar(e, "a.py", medicion, flanco.BASE_CERO, "a" * 40)


def _metricas(e, unidad):
    return e["archivos"]["a.py"]["simbolos"][estado.hash_corto(unidad["simbolo"])]["metricas"]


def test_flanco_guarda_lineas_y_complejidad_solo_en_python():
    e = estado.nuevo_estado("refs/heads/main", "a" * 40, 1)
    unidad = u(lineas=41, complejidad=3)
    _aplicar(e, "python", unidad, 1)
    m = _metricas(e, unidad)
    assert (m["lineas"], m["complejidad"]) == (41, 3)
    assert estado.es_valido(e)

    e = estado.nuevo_estado("refs/heads/main", "a" * 40, 1)
    unidad = sin_metricas_python()
    _aplicar(e, "php", unidad, 1)
    assert set(_metricas(e, unidad)) == {"n_sent", "n_nodos", "bytes", "n_params", "dup_hash"}
    assert estado.es_valido(e)


def test_estado_rechaza_metricas_python_a_medias_o_no_enteras():
    e = estado.nuevo_estado("refs/heads/main", "a" * 40, 1)
    unidad = u(lineas=41, complejidad=3)
    _aplicar(e, "python", unidad, 1)
    m = _metricas(e, unidad)
    m["complejidad"] = "3"
    assert not estado.es_valido(e)
    del m["complejidad"]
    assert not estado.es_valido(e)


@pytest.mark.parametrize(("lineas", "cc", "esperado"), [(32, 8, True), (33, 8, False), (32, 9, False)])
def test_rearma_python_por_lineas_y_complejidad(lineas, cc, esperado):
    m = {"n_sent": 999, "n_nodos": 9999, "bytes": 99999, "n_params": 0, "dup_hash": True,
         "lineas": lineas, "complejidad": cc}
    assert flanco.rearma("extract_method", m, umbrales_para("python")) is esperado


def test_rearma_php_sin_cambios():
    m = {"n_sent": 20, "n_nodos": 400, "bytes": 3200, "n_params": 0, "dup_hash": False}
    assert flanco.rearma("extract_method", m, umbrales_para("php")) is True
    m["n_sent"] = 21
    assert flanco.rearma("extract_method", m, umbrales_para("php")) is False


def test_flanco_python_avisa_una_vez_mientras_sigue_arriba():
    e = estado.nuevo_estado("refs/heads/main", "a" * 40, 1)
    chica = dict(n_sent=5, n_nodos=50, bytes=300)  # con métricas PHP rearmaría en cada edición
    r1 = _aplicar(e, "python", u(lineas=45, complejidad=3, **chica), 1)
    assert [v["motivo"] for v in r1.avisos] == ["funcion_extensa"]
    r2 = _aplicar(e, "python", u(lineas=46, complejidad=3, **chica), 2)
    assert r2.avisos == []
    r3 = _aplicar(e, "python", u(lineas=30, complejidad=3, **chica), 3)
    assert r3.avisos == [] and r3.resueltos == ("extract_method",)
    r4 = _aplicar(e, "python", u(lineas=45, complejidad=3, **chica), 4)
    assert [v["motivo"] for v in r4.avisos] == ["funcion_extensa"]


def test_catalogo_cambia_si_cambia_el_umbral_de_python(monkeypatch):
    antes = estado.catalogo()
    monkeypatch.setitem(UMBRALES_POR_LENGUAJE, "python", {"em_lineas_max": 41, "em_cc_max": 10})
    assert estado.catalogo() != antes
```

Cambios literales en tests existentes (se hacen antes del Rojo):

- `tests/test_reglas_extra.py:106`: `assert len(MOTIVOS) == 20`.
- `tests/test_medicion_regenerada.py`, en `test_numeros_de_referencia`: docstring → `"""Fija las cifras medidas
  (Python con el umbral del dueño, 6-dic-2026); si cambian, es una decisión de calibración."""` y
  `"patron-oportuno-python": (0.5, 0.575),`; y al final del archivo, literal:

```python
def test_extract_method_python_con_umbral_del_dueno():
    r = _cargar(DOCS / "patron-oportuno-python.json")["por_etiqueta"]["Extract Method"]
    assert (r["tp"], r["fp"], r["fn"]) == (11, 29, 1)
```

- `tests/test_comparar_lenguajes.py:105` →
  `"| python | patron-oportuno | 0.1.0 | 60 | 0 | 0.5 | (0.3773, 0.6227) | 0.575 | 23/40 |",`

Rojo:

```bash
bash $S/verificar.sh po-umbrales-python 3 --rojo '.venv/bin/pytest -q -p no:cacheprovider tests/test_umbrales_lenguaje.py tests/test_reglas_extra.py tests/test_medicion_regenerada.py tests/test_comparar_lenguajes.py'
```

Cambios (fragmentos exactos):

- `reglas.py`:
  - `MOTIVOS`: agregar `"funcion_extensa"` (queda en 20).
  - `UMBRALES_POR_LENGUAJE["python"] = {"em_lineas_max": 40, "em_cc_max": 10}`; `"php"` y `"typescript"` siguen `{}`.
    Las líneas 48-49 (comentario `# Overrides sobre UMBRALES …` / `# de PHP. Calibración por lenguaje: docs/medicion/calibracion-lenguajes-20261123/.`)
    se reemplazan **completas** por estas dos:
    `# Python: umbral fijado por decisión del dueño (6-dic-2026): >40 líneas o CC >10. PHP y` y
    `# TypeScript usan UMBRALES tal cual.` `UMBRALES` no se toca.
  - `_MENSAJES["funcion_extensa"] = "Extraer método: {simbolo} tiene {n} líneas y complejidad ciclomática {k}; "
    "el umbral es más de {o} líneas o complejidad mayor que {g}."` (las claves `n/k/o/g` son las que usa
    `tests/test_reglas_extra.py:42`).
  - Primeras dos líneas de `_extract_method` (las dos claves: un umbral explícito parcial no debe lanzar `KeyError`;
    en dos líneas por ruff E701):

```python
    if {"em_lineas_max", "em_cc_max"} <= umbrales.keys():
        return _extract_method_por_tamano(unidad, umbrales)
```

  - Función nueva:

```python
def _extract_method_por_tamano(unidad, umbrales):
    lineas = _entero(unidad.get("lineas"))
    cc = _entero(unidad.get("complejidad"))
    lmax = _entero(umbrales["em_lineas_max"])
    cmax = _entero(umbrales["em_cc_max"])
    if lineas <= lmax and cc <= cmax:
        return None
    simbolo = _simbolo(unidad)
    return _veredicto("extract_method", "conviene", "funcion_extensa", simbolo,
                      linea=_entero(unidad.get("linea_inicio")),
                      mensaje=_mensaje("funcion_extensa", simbolo, n=lineas, k=cc, o=lmax, g=cmax),
                      recomendacion="Extract Method")
```

- `flanco.py`:
  - `metricas`: si la unidad trae `"lineas"` **y** `"complejidad"`, agregar `"lineas"` y `"complejidad"` (con
    `_entero`) al `dict`; si no, el `dict` queda exactamente como hoy (PHP y TypeScript sin cambios).
  - `rearma`: antes del caso `extract_method` actual,

```python
    if regla == "extract_method" and {"em_lineas_max", "em_cc_max"} <= umbrales.keys():
        return (
            m.get("lineas", 0) <= 0.8 * umbrales["em_lineas_max"]
            and m.get("complejidad", 0) <= 0.8 * umbrales["em_cc_max"]
        )
```

- `estado.py`: `_CLAVES_METRICAS_PYTHON = _CLAVES_METRICAS | {"lineas", "complejidad"}`; en `_es_simbolo`, aceptar
  `set(metricas) in (_CLAVES_METRICAS, _CLAVES_METRICAS_PYTHON)` y validar con `_es_entero` todas las claves salvo
  `dup_hash` (que sigue siendo `bool`). No cambia `ESQUEMA`: `catalogo()` ya incluye `UMBRALES_POR_LENGUAJE`, así
  que el estado viejo se descarta solo.
- `catalogo/catalogo.json`, ficha `tecnicas.extract-method` (JSON válido, misma indentación, no tocar otras fichas):
  - `"regla"` pasa a `"Extrae cuando el trozo tiene sentido propio y pocas dependencias; no para bajar el número de líneas. En Python se sugiere además por tamaño: más de 40 líneas o complejidad ciclomática mayor que 10 (decisión del dueño, 6-dic-2026)."`
  - en `"motivos"`, después de `"sin_bloques_separables"`:
    `"funcion_extensa": "En Python la función supera el umbral fijado (más de 40 líneas o complejidad ciclomática mayor que 10) y conviene partirla en métodos con nombre propio."`
- Mediciones (regenerar, no editar a mano) y borrado del test del barrido:

```bash
.venv/bin/python -m patron_oportuno.medir --casos corpus/casos-python.jsonl --raiz . --predictor patron-oportuno --json docs/medicion/patron-oportuno-python.json --md docs/medicion/patron-oportuno-python.md
.venv/bin/python -m patron_oportuno.medir --casos corpus/casos-python.jsonl --raiz . --predictor patron-oportuno --sombra --json docs/medicion/patron-oportuno-python-sombra.json --md docs/medicion/patron-oportuno-python-sombra.md
.venv/bin/python scripts/comparar_lenguajes.py
git rm -q tests/test_calibracion_lenguajes.py
```

Resultado esperado: Python 0.5 / 0.575, Extract Method TP 11 / FP 29 / FN 1. Si sale otra cifra, **no** se ajustan
los tests: se para y se reporta en `bloqueo.md`.

Verde (suite completa, para que el commit no quede en rojo):

```bash
bash $S/verificar.sh po-umbrales-python 3 '~/bin/carga-segura po-umbrales -- .venv/bin/pytest -q -p no:cacheprovider && .venv/bin/ruff check src tests scripts'
```

Commit: `msg-3.txt` = «Python sugiere Extract Method con más de 40 líneas o complejidad mayor que 10» + línea en
blanco + «Reemplaza la propuesta 6/1/4 del barrido por la decisión del dueño. PHP queda igual y TypeScript lo
hereda; el flanco rearma por líneas y complejidad para no repetir el aviso en cada edición. Exactitud de Python 0.5
y sobreingeniería 0.575 en el corpus.»;
`git -c core.fsmonitor=false commit --only -F .superpowers/minimax/po-umbrales-python/msg-3.txt -- src/patron_oportuno/reglas.py src/patron_oportuno/flanco.py src/patron_oportuno/estado.py catalogo/catalogo.json tests/test_umbrales_lenguaje.py tests/test_reglas_extra.py tests/test_medicion_regenerada.py tests/test_comparar_lenguajes.py tests/test_calibracion_lenguajes.py docs/medicion/patron-oportuno-python.json docs/medicion/patron-oportuno-python.md docs/medicion/patron-oportuno-python-sombra.json docs/medicion/patron-oportuno-python-sombra.md docs/medicion/comparacion-lenguajes.md`

## Tarea 4: documentación del umbral y barrido fuera

Referencias a `calibracion-lenguajes-20261123` en `f2b7761` fuera de `.superpowers/` y del propio directorio
(`git grep`): `README.md:151`, `docs/medicion/comparacion-lenguajes.md:4`, `scripts/comparar_lenguajes.py:54`,
`src/patron_oportuno/reglas.py:49` (se va en la Tarea 3), `tests/test_calibracion_lenguajes.py:10` (se borra en la
Tarea 3) y `tests/test_umbrales_lenguaje.py:19` (se reemplaza en la Tarea 3). Las tres primeras se van aquí; el test
de abajo lo fija.

**Alcance:** `scripts/comparar_lenguajes.py`, `docs/medicion/comparacion-lenguajes.md`, `README.md`,
`tests/test_umbral_python_docs.py` (nuevo), `docs/medicion/calibracion-lenguajes-20261123/` (se borra entero).

Test (nuevo, literal):

```python
"""La documentación declara el umbral de Python fijado por el dueño y no queda la propuesta 6/1/4."""

from pathlib import Path

RAIZ = Path(__file__).resolve().parents[1]
DOCS = RAIZ / "docs" / "medicion"
LINEA = "umbral fijado por decisión del dueño (6-dic-2026): >40 líneas o CC >10"


def _texto(ruta):
    return " ".join(ruta.read_text(encoding="utf-8").split())


def test_readme_declara_el_umbral_del_dueno():
    texto = _texto(RAIZ / "README.md")
    assert LINEA in texto
    assert "calibracion-lenguajes-20261123" not in texto
    assert "propuesta del 2026-11-23" not in texto


def test_comparacion_declara_el_umbral_del_dueno():
    texto = _texto(DOCS / "comparacion-lenguajes.md")
    assert LINEA in texto
    assert "calibracion-lenguajes-20261123" not in texto


def test_el_barrido_descartado_no_queda_en_el_repo():
    assert not (DOCS / "calibracion-lenguajes-20261123").exists()
    assert not (RAIZ / "tests" / "test_calibracion_lenguajes.py").exists()


def test_codigo_no_cita_el_barrido():
    for ruta in (RAIZ / "src" / "patron_oportuno" / "reglas.py", RAIZ / "scripts" / "comparar_lenguajes.py"):
        assert "calibracion-lenguajes-20261123" not in ruta.read_text(encoding="utf-8")
```

Rojo:

```bash
bash $S/verificar.sh po-umbrales-python 4 --rojo '.venv/bin/pytest -q -p no:cacheprovider tests/test_umbral_python_docs.py'
```

Cambios:

1. `scripts/comparar_lenguajes.py:53-54`: las dos cadenas pasan a
   `"Intervalos IC95% de Wilson. Extract Method en Python: umbral fijado por decisión del dueño "` y
   `"(6-dic-2026): >40 líneas o CC >10; PHP y TypeScript usan la calibración PHP.",`.
2. `README.md:147-152`: el ítem entero se reemplaza por

```markdown
- **Extract Method en Python:** umbral fijado por decisión del dueño (6-dic-2026): >40 líneas o CC >10
  (`UMBRALES_POR_LENGUAJE` en `src/patron_oportuno/reglas.py`). PHP conserva su calibración y
  TypeScript la hereda. Las cifras por lenguaje están en `docs/medicion/comparacion-lenguajes.md`.
```

3. Regenerar y borrar:

```bash
.venv/bin/python scripts/comparar_lenguajes.py
git rm -r -q docs/medicion/calibracion-lenguajes-20261123
```

Verde (suite completa):

```bash
bash $S/verificar.sh po-umbrales-python 4 '~/bin/carga-segura po-umbrales -- .venv/bin/pytest -q -p no:cacheprovider && .venv/bin/ruff check src tests scripts'
```

Commit: `msg-4.txt` = «Documenta el umbral de Python del dueño y retira el barrido 6/1/4» + línea en blanco +
«README y comparación por lenguaje citan la decisión del 6-dic-2026; el barrido descartado queda en la historia.»;
`git -c core.fsmonitor=false commit --only -F .superpowers/minimax/po-umbrales-python/msg-4.txt -- scripts/comparar_lenguajes.py docs/medicion/comparacion-lenguajes.md README.md tests/test_umbral_python_docs.py docs/medicion/calibracion-lenguajes-20261123`

## Verificación final

Desde la raíz del worktree, sin Docker; base `f2b7761`:

```bash
bash $S/verificar.sh po-umbrales-python final '~/bin/carga-segura po-umbrales -- .venv/bin/pytest -q -p no:cacheprovider'
bash $S/verificar.sh po-umbrales-python final '~/bin/carga-segura po-umbrales -- .venv/bin/ruff check src tests scripts'
bash $S/verificar.sh po-umbrales-python final '~/bin/carga-segura po-umbrales -- red-team-fuzzer --base f2b7761 .'
bash $S/verificar.sh po-umbrales-python final '~/bin/carga-segura po-umbrales -- universal-pattern-detector --with-semgrep --base f2b7761 .'
bash $S/verificar.sh po-umbrales-python final 'gitleaks git --redact --log-opts="f2b7761..HEAD" .'
bash $S/verificar.sh po-umbrales-python final '! git log --format=%B f2b7761..HEAD | grep -iE "co-authored-by|claude|minimax|generated with|anthropic|openai"'
bash $S/verificar.sh po-umbrales-python final 'test -z "$(git status --porcelain)"'
```

Remoto (lo corre el coordinador después de empujar; rutas absolutas porque `verificar.sh` ejecuta con `bash -c` y una `S=` sin `export` no llega):

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-umbrales-python final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/patron-oportuno --intervalo 120'
```

## Fuera de alcance
- **Limitación conocida (objeción de la ronda 4, válida):** la revisión de un PR no marca «empeorado» una función Python larga que sigue creciendo, porque `revision.py:392` clasifica por firma (`["extract_method", simbolo]`) y `_crecio` (`:418-423`) no compara líneas ni CC. Ya pasaba antes de este cambio y no lo introduce este plan. Va a un slug aparte (`po-revision-crece`), con su test.

- Cambiar `UMBRALES` de PHP, la regla PHP o cualquier cosa del extractor PHP/TypeScript.
- Re-calibrar o discutir el umbral del dueño, aunque la medición empeore (queda reportado arriba).
- Regenerar las mediciones de la línea base o las de PHP/TypeScript (el test las re-mide y deben salir iguales).
- Aplicar el veto `declarativo` u otras señales a la regla de Python: la decisión es solo líneas y CC.
- `.gitignore`, workflows de CI, `pyproject.toml`, `requirements-ci.txt`, versión del paquete.
- Push, PR, comentarios en el PR #12 o merge (lo hace el coordinador).
- Limitación conocida y aceptada: el veredicto `funcion_extensa` lleva `firma_causa = ["extract_method", simbolo]`,
  así que su `firma_libre` (sin símbolo) es igual para toda función larga. Si en una misma edición se borra una
  función larga y aparece otra, la nueva puede heredar (`flanco._heredar`) el registro de la borrada y no avisar
  hasta que rearme. Corregirlo exige cambiar la herencia del flanco, que sirve a todas las reglas.

## Respuesta a la crítica

Crítica de la ronda 1: `opus` (Copilot no criticó: el registro dice `criticar copilot sin-entidad`, porque el
worktree está fuera de `~/Dev/personal`). Las siete objeciones se aceptan:

1. Comando remoto con `$S` vacío dentro de `bash -c`: ahora con rutas absolutas.
2. `except*`: la gramática 0.25.0 no tiene `except_group_clause` (`id_for_node_kind` → `None`); `except*` es
   `except_clause` y ya cuenta. Se agrega el caso `try_star` (CC 3, 7 líneas). El oráculo `ast` recorre firma y
   cuerpo, no decoradores, y un test fija que `@dec(a or b)` no suma.
3. Ensayo completo en worktree desechable anotado en el diagnóstico. La regla, las mediciones, sus tests y el borrado
   de `tests/test_calibracion_lenguajes.py` van juntos en la Tarea 3, con la suite completa como verde; la Tarea 4
   también verifica con la suite completa.
4. ruff medido: `.venv` trae 0.12.12 y `ruff check src tests scripts` pasa en la base.
5. Catálogo: `"regla"` de `extract-method` declara la excepción de Python (en el alcance de la Tarea 3).
6. Tarea 1: se cita su fuente (encargo del coordinador del 6-dic y regla del 2-dic-2026).
7. `firma_libre` constante: aceptada como limitación conocida en «Fuera de alcance».

Ronda 2 (`opus`; Copilot otra vez `sin-entidad`). Se aceptan las cinco:

1. `reglas.py:48-49` se reemplazan completas (instrucción literal) y `test_codigo_no_cita_el_barrido` lo fija; la
   lista del `git grep` está al inicio de la Tarea 4.
2. `try_star` con `ast` se salta en Python < 3.11 (`pyproject.toml` declara `>=3.10`); el caso tree-sitter no.
3. La regla por tamaño y su rearme exigen las dos claves; `test_umbral_python_parcial_no_rompe_php` lo fija.
4. El verde de la Tarea 1 comprueba con `git show --name-status` que el commit solo trae esas bajas.
5. `test_extract_method_python_con_umbral_del_dueno` fija TP 11 / FP 29 / FN 1.
- `red-team-fuzzer` y `universal-pattern-detector` aceptan `--base` (comprobado con `--help`) y corrieron limpios
  sobre la base con ese argumento.

Ronda 3 (`opus`; Copilot `sin-entidad`). Se aceptan las dos: los dos `if` van en dos líneas (E701) y los verdes de
las Tareas 2, 3 y 4 suman `ruff check src tests scripts`. `git grep 0.7833` en `f2b7761`: las únicas menciones de
Python están en `tests/test_medicion_regenerada.py`, `tests/test_comparar_lenguajes.py`, las mediciones Python y
`comparacion-lenguajes.md`, todas dentro del alcance de la Tarea 3.

- Ronda 4 (Opus): la objeción sobre `revision.py:392` es válida y previa al cambio. El arquitecto principal (dev-b6) decide dejarla fuera de alcance como limitación conocida, con un slug aparte, y sellar con `ARQ_CRITICA_PLAN=0`. Copilot no criticó en ninguna ronda (`sin-entidad`, porque el worktree está fuera de ~/Dev/personal).

PLAN_LISTO
