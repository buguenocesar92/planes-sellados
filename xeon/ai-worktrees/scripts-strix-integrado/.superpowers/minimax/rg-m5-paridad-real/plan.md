# Plan: paridad real entre el detector principal y el secundario (LONG_METHOD y LONG_PARAM_LIST)

## Reglas generales
- Directorio de trabajo único: `/home/cesar/Dev/worktrees/rg-m5` (rama `feature/rg-m5`, base `6c7e3a3`). No salir de él.
- Prohibido `git push`, `git merge`, `--force`, `reset --hard`, `stash`, `checkout --`, `restore`.
- Un commit por tarea: `git commit --only -m "mensaje" -- <rutas>`. Si el archivo es nuevo, hacer antes `git add <ruta>`. Mensajes en español, SIN atribución a IA (ni `Co-Authored-By` ni "Generated with").
- Archivos permitidos: SOLO `universal-pattern-detector`, `pattern-detector.py` y `tests/test_paridad_real.py` (nuevo).
- NO tocar: `extract-refactoring-guru.py`, `audit-ecosistema-patrones.py`, `tests/test_extract_*.py`, `tests/test_audit_*.py`, `tests/test_catalogos_sincronizados.py`, `api-exports/`. **Ningún test existente se modifica** (ver el criterio de cada tarea).
- La suite reescribe `api-exports/refactoring-guru/catalog.json`: no lo stagees ni lo reviertas. Por eso se usa `git commit --only -- <rutas>`.
- Suite: `python3 -m unittest discover -s tests -p 'test_*.py'` (NO usar `-t .`). Baseline: 136 OK.
- TDD estricto: escribir el test, verlo fallar por la razón esperada, implementar y ver el verde.
- Evidencia: `mkdir -p .superpowers/minimax/rg-m5-paridad-real`. Toda verificación termina en `2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt`. No commitear `.superpowers/`.
- Para correr un solo archivo de tests: `python3 -m unittest discover -s tests -p 'test_paridad_real.py' -v`.

## Diagnóstico
Lo reproduje cargando ambos detectores como módulo con el contenido de cada caso. Los números de línea son de HEAD `6c7e3a3`.

**1. LONG_METHOD en PHP del principal usa también la regex TS.**
- `universal-pattern-detector:1313-1314` define `re_metodo_php` y `re_metodo_ts`. En `:1324` hace `m_fn = re_metodo_php.search(linea) or re_metodo_ts.search(linea)` para todos los archivos, `.php` incluido. La regex TS toma `declare(strict_types=1);` y `if (...) {` como firmas.
- El secundario (`pattern-detector.py:924-927`) usa solo `re_metodo_php` para `.php`.
- El problema que comparten (`universal-pattern-detector:1324-1330` y `pattern-detector.py:929`): cualquier coincidencia abre un "método", aunque sea una estructura de control (`if (` o `for (` en TS/JS), una llamada de nivel superior (`iniciar();`) o una firma abstracta o de interfaz sin cuerpo (`abstract public function x(): void;`). Ese falso método se traga el método real siguiente.

| Caso | Principal | Secundario |
|---|---|---|
| PHP `declare` + `largo` de 60 líneas | `'declare'` línea 3, 66 líneas | `'largo'` línea 8, 60 |
| PHP `if (...) {` de nivel superior, 60 líneas | `'if'` 60 | nada |
| PHP firma abstracta + `largo` 60 | `'plantilla'` línea 4, 61 | igual (mal) |
| TS `if (...) {` de nivel superior | `'if'` 60 | igual (mal) |
| TS `iniciar();` + `function largo` 60 | `'iniciar'` línea 1, 61 | igual (mal) |

En laravel-muni-mfa esto dio 23 falsos `declare` y 5 métodos reales perdidos.

**2. LONG_PARAM_LIST en Python.**
- Principal, `universal-pattern-detector:1088-1097`: `total_args = len(nodo.args.args)`. Cuenta `self`/`cls` y no cuenta los solo posicionales, `*args`, `**kwargs` ni los solo por nombre.
- Secundario, `pattern-detector.py:901-909`: aplica `_parametros_por_linea` (`:959-977`, regex TS de una línea en `:970-974`) también a `.py`. No reconoce `def` y toma como métodos las llamadas (`procesar(1,...,6)`) y el SQL (`VALUES (?, ...)`). `_hallazgos_ast_python` (`:745-788`) no mide parámetros.

| Caso | Principal | Secundario |
|---|---|---|
| `def m(self, a..e)` | "6 argumentos", reporta | nada |
| `def m(self, a..f)` | "7 argumentos" | nada |
| llamada con 6 args + SQL `VALUES (6)` | nada | `'procesar'` 6, `'VALUES'` 6 |
| `def f(a, b, /, c, *args, d, **kw)` | cuenta 1 | nada |

**3. Arrays asociativos sin tipar.**
- Solo el principal los detecta (`universal-pattern-detector:1292` y `:1302-1310`, con el helper `_arrays_asociativos` en `:818-857` y `LLAMADAS_IGNORADAS` en `:584-588`).
- La regla es explícita (`REGLA_BUILDER`, `:155-158`; `_eval_builder`, `:406-426`).
- Cuenta `=>` dentro de cualquier `[...]` de una llamada, lo que produce falsos positivos:
  - En TS/TSX `=>` es una flecha: `pintar([(f) => f.id, (f) => f.nombre])` y los `.map`/`table` de hefesto-pos.
  - En PHP salta en llamadas al framework, cuya firma no se puede cambiar (`publishes`, `withProperties`, `warning`, `forceFill`).
  - Atribuye a `''` el array de `if ($fila->update([...]))`.

**4. Alcance de archivos.**
- El principal con `--todo` usa `git ls-files --cached --others --exclude-standard` (`universal-pattern-detector:994-996`).
- El secundario recorre el disco con `os.walk` (`pattern-detector.py:980-998`). Su `IGNORAR_DIRS` (`:735-739`) no cubre `.wrangler/` ni `.venv/`.

## Tarea 1: LONG_METHOD solo abre método en firmas reales (ambos detectores)

**Archivos:** `tests/test_paridad_real.py` (nuevo), `universal-pattern-detector`, `pattern-detector.py`.

### 1.a Test (primero). Crear `tests/test_paridad_real.py` con EXACTAMENTE este contenido:

```python
#!/usr/bin/env python3
"""
Paridad REAL entre el detector principal (universal-pattern-detector) y el secundario
(pattern-detector.py): los casos que divergían al correr ambos sobre repos reales
(laravel-muni-mfa, dahua-bridge, hefesto-pos, alerta-graneros, hefesto-anonimizador).

Cada test escribe archivos en un repo temporal (git init, HOME y catálogo aislados) y exige
que AMBOS detectores tomen la MISMA decisión con el MISMO número sobre el MISMO archivo.

    python3 -m unittest discover -s tests -p 'test_paridad_real.py' -v
"""

import ast
import importlib.machinery
import importlib.util
import json
import os
import subprocess
import sys
import tempfile
import unittest
from pathlib import Path

REPO = Path(__file__).resolve().parent.parent
SECUNDARIO = REPO / "pattern-detector.py"
PRINCIPAL = REPO / "universal-pattern-detector"


def cargar_modulo(ruta, nombre):
    """Importa un detector (con o sin extensión .py) como módulo."""
    loader = importlib.machinery.SourceFileLoader(nombre, str(ruta))
    spec = importlib.util.spec_from_loader(loader.name, loader)
    modulo = importlib.util.module_from_spec(spec)
    loader.exec_module(modulo)
    return modulo


def clave(item):
    return (item["linea"], item["detalle"])


# ----------------------------------------------------------------------------- fixtures LONG_METHOD

# Laravel moderno: `declare(strict_types=1);` antes de la clase. El método real mide 60 líneas
# inclusivas y su firma está en la línea 8.
PHP_DECLARE_CON_METODO_LARGO = (
    "<?php\n\ndeclare(strict_types=1);\n\nnamespace App\\Services;\n\nclass C {\n"
    "    public function largo() {\n" + "        $x0 = 0;\n" * 58 + "    }\n}\n"
)

# `if` de nivel superior en un script PHP: no es un método.
PHP_IF_DE_NIVEL_SUPERIOR = "<?php\n\nif ($activo) {\n" + "    $x0 = 0;\n" * 58 + "}\n"

# Firma abstracta sin cuerpo (termina en `;`) seguida de un método real de 60 líneas (línea 5).
PHP_ABSTRACTO_Y_METODO_LARGO = (
    "<?php\n\nabstract class Base {\n"
    "    abstract public function plantilla(): void;\n"
    "    public function largo() {\n" + "        $x0 = 0;\n" * 58 + "    }\n}\n"
)

TS_IF_DE_NIVEL_SUPERIOR = "const activo = true;\nif (activo) {\n" + "  console.log(0);\n" * 58 + "}\n"

# Llamada de nivel superior (`iniciar();`) seguida de una función real de 60 líneas (línea 2).
TS_LLAMADA_Y_FUNCION_LARGA = (
    "iniciar();\nexport function largo() {\n" + "  const x0 = 0;\n" * 58 + "}\n"
)


# ----------------------------------------------------------------------------- base

class BaseParidadReal(unittest.TestCase):
    """Repo temporal con git init, HOME y catálogo aislados (fallback embebido)."""

    def setUp(self):
        self._tmp = tempfile.TemporaryDirectory(prefix="paridad-real-")
        self.addCleanup(self._tmp.cleanup)
        raiz = Path(self._tmp.name)
        self.base = raiz / "repo"
        self.home = raiz / "home"
        self.base.mkdir()
        self.home.mkdir()
        subprocess.run(["git", "init", "-q", str(self.base)], check=True, capture_output=True)

    def escribir(self, relativa, texto):
        destino = self.base / relativa
        destino.parent.mkdir(parents=True, exist_ok=True)
        destino.write_text(texto, encoding="utf-8")

    def _items(self, ejecutable, args, tipo, codigos):
        env = dict(os.environ, HOME=str(self.home),
                   REFACTORING_GURU_CATALOG=str(self.home / "no-existe.json"))
        res = subprocess.run([sys.executable, str(ejecutable), *args],
                             capture_output=True, text=True, env=env, cwd=str(REPO))
        self.assertIn(res.returncode, codigos, res.stderr)
        return [i for i in json.loads(res.stdout)["items"] if i.get("tipo") == tipo]

    def items_secundario(self, tipo, objetivo=None):
        return self._items(SECUNDARIO, ["--json", "--max-smells", "1000", str(objetivo or self.base)],
                           tipo, (0,))

    def items_principal(self, tipo):
        return self._items(PRINCIPAL, ["--json", "--todo", "--max-smells", "1000", str(self.base)],
                           tipo, (0, 1))

    def assertParidad(self, tipo, esperado):
        """Mismo número de items, misma línea, mismo detalle y misma decisión en ambos."""
        sec = sorted(self.items_secundario(tipo), key=clave)
        pri = sorted(self.items_principal(tipo), key=clave)
        self.assertEqual(len(pri), esperado, f"principal: {[clave(i) for i in pri]}")
        self.assertEqual(len(sec), esperado, f"secundario: {[clave(i) for i in sec]}")
        for s, p in zip(sec, pri):
            self.assertEqual(clave(s), clave(p))
            self.assertEqual(s["conveniencia"]["conveniente"], p["conveniencia"]["conveniente"])
            self.assertEqual(s["conveniencia"]["umbral"], p["conveniencia"]["umbral"])
        return sec, pri


# ----------------------------------------------------------------------------- Tarea 1: LONG_METHOD

class TestLongMethodFirmas(BaseParidadReal):
    """Solo una firma con cuerpo abre un método: ni `declare`, ni `if`, ni `iniciar();`, ni abstractas."""

    def test_php_con_declare_reporta_el_metodo_real(self):
        self.escribir("app/Services/Servicio.php", PHP_DECLARE_CON_METODO_LARGO)
        sec, _ = self.assertParidad("LONG_METHOD", 1)
        self.assertEqual(sec[0]["linea"], 8)
        self.assertEqual(sec[0]["detalle"], "Método 'largo' contiene 60 líneas (umbral: 50).")
        self.assertIn("(medido: 60)", sec[0]["conveniencia"]["umbral"])

    def test_php_if_de_nivel_superior_no_es_metodo(self):
        self.escribir("app/Services/arranque.php", PHP_IF_DE_NIVEL_SUPERIOR)
        self.assertParidad("LONG_METHOD", 0)

    def test_php_firma_abstracta_no_se_traga_el_metodo_siguiente(self):
        self.escribir("app/Services/Base.php", PHP_ABSTRACTO_Y_METODO_LARGO)
        sec, _ = self.assertParidad("LONG_METHOD", 1)
        self.assertEqual(sec[0]["linea"], 5)
        self.assertEqual(sec[0]["detalle"], "Método 'largo' contiene 60 líneas (umbral: 50).")

    def test_ts_if_de_nivel_superior_no_es_metodo(self):
        self.escribir("src/arranque.ts", TS_IF_DE_NIVEL_SUPERIOR)
        self.assertParidad("LONG_METHOD", 0)

    def test_ts_llamada_de_nivel_superior_no_se_traga_la_funcion(self):
        self.escribir("src/arranque.ts", TS_LLAMADA_Y_FUNCION_LARGA)
        sec, _ = self.assertParidad("LONG_METHOD", 1)
        self.assertEqual(sec[0]["linea"], 2)
        self.assertEqual(sec[0]["detalle"], "Método 'largo' contiene 60 líneas (umbral: 50).")


class TestContratoFirmas(unittest.TestCase):
    """Ambos detectores deciden igual qué línea abre un método."""

    CASOS = [
        ("if", "if (activo) {", False),
        ("declare", "declare(strict_types=1);", False),
        ("iniciar", "iniciar();", False),
        ("plantilla", "    abstract public function plantilla(): void;", False),
        ("hacer", "  hacer() {", True),
        ("largo", "    public function largo() {", True),
        ("__construct", "    public function __construct(", True),
    ]

    @classmethod
    def setUpClass(cls):
        cls.sec = cargar_modulo(SECUNDARIO, "pattern_detector_firmas_bajo_prueba")
        cls.pri = cargar_modulo(PRINCIPAL, "universal_pattern_detector_firmas_bajo_prueba")

    def test_mismo_criterio_de_inicio_de_metodo_en_ambos(self):
        self.assertEqual(self.sec.PALABRAS_DE_CONTROL, self.pri.PALABRAS_DE_CONTROL)
        for nombre, linea, esperado in self.CASOS:
            with self.subTest(linea=linea):
                self.assertEqual(self.pri._es_inicio_de_metodo(nombre, linea), esperado)
                self.assertEqual(self.sec._es_inicio_de_metodo(nombre, linea), esperado)


if __name__ == "__main__":
    unittest.main()
```

Ejecutar (rojo):
```
mkdir -p .superpowers/minimax/rg-m5-paridad-real
python3 -m unittest discover -s tests -p 'test_paridad_real.py' -v 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
```
Esperado: `FAILED (failures=5, errors=1)`.
- `test_php_con_declare...`: `principal: [(3, "Método 'declare' contiene 66 líneas ...")]`.
- `test_php_if...`: principal reporta `'if'`.
- `test_php_firma_abstracta...` y `test_ts_llamada...`: ambos reportan 1 item, pero con la línea equivocada (`4 != 5` y `1 != 2`).
- `test_ts_if...`: ambos reportan `'if'`.
- `TestContratoFirmas`: ERROR `AttributeError: ... 'PALABRAS_DE_CONTROL'`.

### 1.b Cambios en `universal-pattern-detector`

1. Justo ANTES de `def _parametros_por_linea(` (~línea 1350), insertar:
```python
PALABRAS_DE_CONTROL = frozenset({"if", "for", "while", "switch", "catch", "return"})


def _es_inicio_de_metodo(nombre: str, linea: str) -> bool:
    """False si la coincidencia de la regex de firma no es una declaración con cuerpo.

    Descarta estructuras de control (`if (...) {`) y sentencias terminadas en `;` (una llamada
    `iniciar();` o una firma abstracta/de interfaz sin cuerpo): abrirlas como "método" se tragaba
    el método real que venía después.
    """
    return nombre not in PALABRAS_DE_CONTROL and not linea.rstrip().endswith(";")


```
2. En el bucle de métodos extensos (~1324-1325), reemplazar:
```python
            m_fn = re_metodo_php.search(linea) or re_metodo_ts.search(linea)
            if m_fn:
```
por:
```python
            # PHP solo con la regex PHP: la TS tomaba `declare(strict_types=1);` como método
            # y absorbía el archivo entero.
            m_fn = (re_metodo_php if es_php else re_metodo_ts).search(linea)
            if m_fn and _es_inicio_de_metodo(m_fn.group(1), linea):
```
3. En `_parametros_por_linea`, rama no PHP (~1365-1366), reemplazar:
```python
        m = re_metodo_ts.search(linea)
        if m:
```
por:
```python
        m = re_metodo_ts.search(linea)
        if m and m.group(1) not in PALABRAS_DE_CONTROL:
```

### 1.c Cambios en `pattern-detector.py`

1. Justo ANTES de `def _parametros_por_linea(` (~línea 959), insertar:
```python
PALABRAS_DE_CONTROL = frozenset({"if", "for", "while", "switch", "catch", "return"})


def _es_inicio_de_metodo(nombre, linea):
    """False si la coincidencia de la regex de firma no es una declaración con cuerpo.

    Descarta estructuras de control (`if (...) {`) y sentencias terminadas en `;` (una llamada
    `iniciar();` o una firma abstracta/de interfaz sin cuerpo): abrirlas como "método" se tragaba
    el método real que venía después.
    """
    return nombre not in PALABRAS_DE_CONTROL and not linea.rstrip().endswith(";")


```
2. En el bucle (~929) reemplazar `        if m_def and not en_metodo:` por:
```python
        if m_def and not en_metodo and _es_inicio_de_metodo(m_def.group(1), linea):
```
3. En `_parametros_por_linea` (~973-974), el mismo reemplazo que en 1.b.3 (`if m:` pasa a `if m and m.group(1) not in PALABRAS_DE_CONTROL:`).

### 1.d Verificación (verde)
```
python3 -m unittest discover -s tests -p 'test_paridad_real.py' -v 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
python3 -m unittest discover -s tests -p 'test_paridad_long_method.py' 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
python3 -m unittest discover -s tests -p 'test_detector_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
```
Esperado: `Ran 6 tests ... OK`, `Ran 12 tests ... OK`, y OK en `test_detector_*`.

**Criterio:** no se modifica ningún test existente. Las fixtures existentes (`php_metodo`, `ts_metodo`, `smells_sample.php`) no tienen `declare`, `if` de nivel superior, llamadas de nivel superior ni firmas que terminen en `;`, así que su resultado no cambia.

**Commit:**
```
git add tests/test_paridad_real.py
git commit --only -m "fix(detectores): LONG_METHOD solo abre método en firmas con cuerpo (declare, if, llamadas y abstractas)" -- universal-pattern-detector pattern-detector.py tests/test_paridad_real.py
```

## Tarea 2: LONG_PARAM_LIST de Python por AST en ambos, sin `self`/`cls`

**Archivos:** `tests/test_paridad_real.py`, `universal-pattern-detector`, `pattern-detector.py`.

### 2.a Test (primero). Agregar al final de `tests/test_paridad_real.py`, ANTES de `if __name__ == "__main__":`:

```python
# ----------------------------------------------------------------------------- Tarea 2: Python

PY_SELF_Y_CINCO = "class C:\n    def m(self, a, b, c, d, e):\n        return a\n"
PY_CLS_Y_CINCO = "class C:\n    @classmethod\n    def crear(cls, a, b, c, d, e):\n        return a\n"
PY_SELF_Y_SEIS = "class C:\n    def m(self, a, b, c, d, e, f):\n        return a\n"
# Firma multilínea, como dahua_bridge/vpn_forti.py:generar_conn.
PY_FIRMA_MULTILINEA = (
    "def generar_conn(\n    nombre: str,\n    gateway: str,\n    usuario: str,\n"
    "    clave: str,\n    psk: str,\n    red: str,\n) -> str:\n    return nombre\n"
)
PY_VARIADICOS = "def f(a, b, /, c, *args, d, **kw):\n    return a\n"
# Una llamada con 6 argumentos y un INSERT con `VALUES (` NO son métodos.
PY_LLAMADAS_Y_SQL = (
    "def procesar(a, b):\n    return a\n\n\nprocesar(1, 2, 3, 4, 5, 6)\n"
    'SQL = """\nINSERT INTO t (a, b, c, d, e, f)\nVALUES (?, ?, ?, ?, ?, ?)\n"""\n'
)


class TestLongParamListPython(BaseParidadReal):
    """`self`/`cls` no son parámetros (como `$this` en PHP); *args, **kwargs y keyword-only cuentan 1."""

    def test_metodo_con_self_y_cinco_parametros_no_se_reporta(self):
        self.escribir("app/servicio.py", PY_SELF_Y_CINCO)
        self.assertParidad("LONG_PARAM_LIST", 0)

    def test_classmethod_con_cls_y_cinco_parametros_no_se_reporta(self):
        self.escribir("app/servicio.py", PY_CLS_Y_CINCO)
        self.assertParidad("LONG_PARAM_LIST", 0)

    def test_metodo_con_self_y_seis_parametros_se_reporta_igual(self):
        self.escribir("app/servicio.py", PY_SELF_Y_SEIS)
        sec, _ = self.assertParidad("LONG_PARAM_LIST", 1)
        self.assertEqual(sec[0]["linea"], 2)
        self.assertEqual(sec[0]["detalle"], "Método 'm' recibe 6 argumentos (umbral: 5).")
        self.assertIn("medido: 6 argumentos, 0 arrays", sec[0]["conveniencia"]["umbral"])
        self.assertTrue(sec[0]["conveniencia"]["conveniente"])

    def test_firma_multilinea_se_reporta_en_la_linea_del_def(self):
        self.escribir("app/vpn.py", PY_FIRMA_MULTILINEA)
        sec, _ = self.assertParidad("LONG_PARAM_LIST", 1)
        self.assertEqual(sec[0]["linea"], 1)
        self.assertEqual(sec[0]["detalle"], "Método 'generar_conn' recibe 6 argumentos (umbral: 5).")

    def test_variadicos_y_keyword_only_cuentan_uno_cada_uno(self):
        self.escribir("app/servicio.py", PY_VARIADICOS)
        sec, _ = self.assertParidad("LONG_PARAM_LIST", 1)
        self.assertEqual(sec[0]["detalle"], "Método 'f' recibe 6 argumentos (umbral: 5).")

    def test_llamadas_y_sql_no_son_metodos(self):
        self.escribir("app/checkpoint.py", PY_LLAMADAS_Y_SQL)
        self.assertParidad("LONG_PARAM_LIST", 0)


class TestContratoParametrosPython(unittest.TestCase):
    """La misma función de medición AST en ambos detectores."""

    CASOS = {
        "def f(self, a, b):\n    pass\n": 2,
        "def f(cls, a):\n    pass\n": 1,
        "def f(a, b, /, c, *args, d, **kw):\n    pass\n": 6,
        "async def f(a, b, c, d, e, f):\n    pass\n": 6,
        "def f(*, a, b):\n    pass\n": 2,
        "def f():\n    pass\n": 0,
    }

    @classmethod
    def setUpClass(cls):
        cls.sec = cargar_modulo(SECUNDARIO, "pattern_detector_params_bajo_prueba")
        cls.pri = cargar_modulo(PRINCIPAL, "universal_pattern_detector_params_bajo_prueba")

    def test_mismo_conteo_en_ambos_detectores(self):
        for codigo, esperado in self.CASOS.items():
            nodo = ast.parse(codigo).body[0]
            with self.subTest(codigo=codigo):
                self.assertEqual(self.pri._parametros_python(nodo), esperado)
                self.assertEqual(self.sec._parametros_python(nodo), esperado)
```

Ejecutar (rojo):
```
python3 -m unittest discover -s tests -p 'test_paridad_real.py' -v 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
```
Esperado: `FAILED (failures=6, errors=1)`. Los 6 tests de Tarea 1 siguen OK.
- `self_y_cinco` y `cls_y_cinco`: el principal reporta 6.
- `self_y_seis`: el secundario da 0 (el principal dice 7).
- `multilinea`: el secundario da 0.
- `variadicos`: ambos dan 0.
- `llamadas_y_sql`: el secundario reporta `'procesar'` y `'VALUES'`.
- Contrato: `AttributeError ... '_parametros_python'`.

### 2.b Cambios en `universal-pattern-detector`
1. Justo ANTES de `def _deps_clase_python(` (~1161), insertar:
```python
def _parametros_python(nodo: ast.FunctionDef | ast.AsyncFunctionDef) -> int:
    """Parámetros declarados de una función Python, sin el receptor `self`/`cls`.

    Mismo criterio que en PHP/TS, donde `$this`/`this` no es parámetro: cada posicional,
    keyword-only, `*args` y `**kwargs` cuenta como UN parámetro declarado (igual que
    `...$resto` en PHP o `...resto` en TS).
    """
    a = nodo.args
    posicionales = [*a.posonlyargs, *a.args]
    if posicionales and posicionales[0].arg in ("self", "cls"):
        posicionales = posicionales[1:]
    return len(posicionales) + len(a.kwonlyargs) + (a.vararg is not None) + (a.kwarg is not None)


```
2. Reemplazar (~1088-1089):
```python
            # Contar parámetros
            total_args = len(nodo.args.args)
```
por:
```python
            # Contar parámetros declarados (sin self/cls), mismo criterio que PHP/TS.
            total_args = _parametros_python(nodo)
```
El texto de `detalle` NO cambia.

### 2.c Cambios en `pattern-detector.py`
1. Justo ANTES de `def _hallazgos_ast_python(` (~745), insertar la misma función sin anotaciones de tipo:
```python
def _parametros_python(nodo):
    """Parámetros declarados de una función Python, sin el receptor `self`/`cls`.

    Mismo criterio que en PHP/TS, donde `$this`/`this` no es parámetro: cada posicional,
    keyword-only, `*args` y `**kwargs` cuenta como UN parámetro declarado (igual que
    `...$resto` en PHP o `...resto` en TS).
    """
    a = nodo.args
    posicionales = [*a.posonlyargs, *a.args]
    if posicionales and posicionales[0].arg in ("self", "cls"):
        posicionales = posicionales[1:]
    return len(posicionales) + len(a.kwonlyargs) + (a.vararg is not None) + (a.kwarg is not None)


```
2. En la docstring de `_hallazgos_ast_python`, cambiar `"""HIGH_CYCLOMATIC, LONG_METHOD y LARGE_CLASS (por métodos) de un archivo Python:` por `"""HIGH_CYCLOMATIC, LONG_METHOD, LONG_PARAM_LIST y LARGE_CLASS (por métodos) de un archivo Python:`.
3. En `_hallazgos_ast_python`, entre el bloque LONG_METHOD y `bifurcaciones = ...`, reemplazar:
```python
                'medicion': {'lineas': duracion},
            })
        bifurcaciones = sum(1 for sub in ast.walk(nodo)
```
por:
```python
                'medicion': {'lineas': duracion},
            })
        total_args = _parametros_python(nodo)
        if total_args > UMBRAL_ARGUMENTOS:
            res.append({
                'tipo': 'LONG_PARAM_LIST', 'archivo': str(ruta_archivo), 'linea': inicio,
                'detalle': f"Método '{nodo.name}' recibe {total_args} argumentos (umbral: {UMBRAL_ARGUMENTOS}).",
                'medicion': {'argumentos': total_args, 'arrays_asociativos': 0},
            })
        bifurcaciones = sum(1 for sub in ast.walk(nodo)
```
4. En `analizar_archivo`, paso 7 (~900-901), reemplazar:
```python
    # 7. Listas largas de parámetros (soporta declaraciones multilínea).
    for linea, nombre_metodo, params in _parametros_por_linea(lineas, contenido, es_php, inicios):
```
por:
```python
    # 7. Listas largas de parámetros (soporta declaraciones multilínea). Python se mide por AST
    #    en _hallazgos_ast_python: la regex de una línea tomaba llamadas y SQL (`VALUES (`) como métodos.
    params_por_linea = [] if ext == '.py' else _parametros_por_linea(lineas, contenido, es_php, inicios)
    for linea, nombre_metodo, params in params_por_linea:
```

### 2.d Verificación (verde)
```
python3 -m unittest discover -s tests -p 'test_paridad_real.py' -v 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
python3 -m unittest discover -s tests -p 'test_detector_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
python3 -m unittest discover -s tests -p 'test_paridad_long_method.py' 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
```
Esperado: `Ran 13 tests ... OK` y OK en los demás.

**Criterio:** ningún test existente fija LONG_PARAM_LIST de Python (los tests de Builder del secundario y `smells_sample.php` son PHP), así que no se modifica ninguno.

**Commit:** `git commit --only -m "fix(detectores): LONG_PARAM_LIST de Python por AST en ambos, sin contar self/cls" -- universal-pattern-detector pattern-detector.py tests/test_paridad_real.py`

## Tarea 3: arrays asociativos sin tipar solo en PHP y hacia métodos propios (ambos)

**Archivos:** `tests/test_paridad_real.py`, `universal-pattern-detector`, `pattern-detector.py`.

### 3.a Test (primero). Agregar ANTES de `if __name__ == "__main__":`:

```python
# ----------------------------------------------------------------------------- Tarea 3: arrays asociativos

# Método PROPIO (declarado en el mismo archivo) que recibe un array asociativo: conviene un DTO.
# La llamada está en la línea 13.
PHP_ARRAY_A_METODO_PROPIO = (
    "<?php\n\nnamespace App\\Services;\n\nclass Registro\n{\n"
    "    public function guardar(array $datos): void\n    {\n    }\n\n"
    "    public function usar(): void\n    {\n"
    "        $this->guardar(['nombre' => 'a', 'rut' => 'b']);\n    }\n}\n"
)

# Llamadas al framework (firma ajena) y un `if (` sin nombre: no son firmas que se puedan tipar.
PHP_ARRAYS_DEL_FRAMEWORK = (
    "<?php\n\nnamespace App\\Services;\n\nclass Proveedor\n{\n"
    "    public function boot($fila): void\n    {\n"
    "        $this->publishes(['a' => 'b', 'c' => 'd'], 'config');\n"
    "        Log::warning('aviso', ['usuario' => 1, 'motivo' => 'x']);\n"
    "        if ($fila->update(['codigo' => null, 'expira' => null]) === 1) {\n"
    "            return;\n        }\n    }\n}\n"
)

# En TS `=>` es una función flecha, no una clave de array asociativo.
TS_FLECHAS_EN_ARRAY = (
    "export function pintar(columnas: unknown[]) {\n  return columnas;\n}\n\n"
    "export function tabla() {\n  return pintar([(f: Fila) => f.id, (f: Fila) => f.nombre]);\n}\n"
)


class TestArraysAsociativos(BaseParidadReal):
    """La regla de Builder/DTO por arrays sin tipar: solo PHP y solo hacia métodos propios."""

    def test_array_a_metodo_propio_se_reporta_en_ambos(self):
        self.escribir("app/Services/Registro.php", PHP_ARRAY_A_METODO_PROPIO)
        sec, _ = self.assertParidad("LONG_PARAM_LIST", 1)
        self.assertEqual(sec[0]["linea"], 13)
        self.assertEqual(
            sec[0]["detalle"],
            "La llamada 'guardar' recibe un array asociativo de 2 entradas sin tipar "
            "(umbral: 5 argumentos o un array sin tipar).",
        )
        self.assertIn("medido: 0 argumentos, 1 arrays", sec[0]["conveniencia"]["umbral"])
        self.assertTrue(sec[0]["conveniencia"]["conveniente"])

    def test_arrays_a_llamadas_del_framework_no_se_reportan(self):
        self.escribir("app/Services/Proveedor.php", PHP_ARRAYS_DEL_FRAMEWORK)
        self.assertParidad("LONG_PARAM_LIST", 0)

    def test_flechas_de_typescript_no_son_arrays_asociativos(self):
        self.escribir("src/tabla.ts", TS_FLECHAS_EN_ARRAY)
        self.assertParidad("LONG_PARAM_LIST", 0)


class TestContratoArrays(unittest.TestCase):

    @classmethod
    def setUpClass(cls):
        cls.sec = cargar_modulo(SECUNDARIO, "pattern_detector_arrays_bajo_prueba")
        cls.pri = cargar_modulo(PRINCIPAL, "universal_pattern_detector_arrays_bajo_prueba")

    def test_misma_deteccion_en_ambos_detectores(self):
        self.assertEqual(self.sec.LLAMADAS_IGNORADAS, self.pri.LLAMADAS_IGNORADAS)
        casos = [(PHP_ARRAY_A_METODO_PROPIO, [(13, "guardar", 2)]), (PHP_ARRAYS_DEL_FRAMEWORK, [])]
        for texto, esperado in casos:
            with self.subTest(esperado=esperado):
                self.assertEqual(self.pri._arrays_a_metodos_propios(texto, set()), esperado)
                self.assertEqual(self.sec._arrays_a_metodos_propios(texto, set()), esperado)
```

Ejecutar (rojo, mismo comando que en 2.a). Esperado: `FAILED (failures=3, errors=1)`.
- `metodo_propio`: el secundario da 0.
- `framework`: el principal reporta 3 (`publishes`, `warning`, `''`).
- `flechas`: el principal reporta `'pintar'`.
- Contrato: `AttributeError`.

### 3.b Cambios en `universal-pattern-detector`
1. Justo ANTES de `def _mapas_de_reglas(` (~860), insertar:
```python
def _arrays_a_metodos_propios(contenido: str, comentarios: set[int]) -> list[tuple[int, str, int]]:
    """Arrays asociativos sin tipar pasados a un método DECLARADO en el mismo archivo (solo PHP).

    La regla de Builder/DTO apunta a firmas propias que aceptan arrays sin tipar: a una llamada al
    framework (publishes, withProperties, Log::warning, forceFill) no se le puede cambiar la firma,
    y una llamada sin nombre (`if (`) no es una firma.
    """
    declarados = {m.group(1).lower() for m in RE_FUNC_PHP.finditer(contenido)}
    return [(linea, llamada, entradas)
            for linea, llamada, entradas in _arrays_asociativos(contenido, comentarios=comentarios)
            if llamada.lower() in declarados]


```
2. En `analizar_generico_regex` (~1292), reemplazar:
```python
    arrays = _arrays_asociativos(contenido, comentarios=comentarios)
```
por:
```python
    # Solo PHP: en TS/JS `=>` es una flecha, no una clave de array asociativo.
    arrays = _arrays_a_metodos_propios(contenido, comentarios) if es_php else []
```
El bucle `for linea, llamada, entradas in arrays:` (~1302-1310) NO cambia.

### 3.c Cambios en `pattern-detector.py`
1. Justo ANTES de `IGNORAR_DIRS = {` (~735), insertar (copia del principal sin anotaciones):
```python
LLAMADAS_IGNORADAS = {
    "create", "insert", "update", "upsert", "insertgetid", "firstorcreate", "updateorcreate",
    "where", "first", "get", "make", "of", "from", "collect", "all", "find", "findorfail",
    "paginate", "raw", "select", "store", "put", "save", "delete",
}


def _arrays_asociativos(contenido, minimo=2, comentarios=None):
    """(línea, llamada, entradas) de arrays asociativos sin tipar pasados como argumento."""
    res = []
    comentarios = comentarios or set()
    inicios = _inicios_de_linea(contenido)
    i = 0
    n = len(contenido)
    while i < n:
        if contenido[i] != "(":
            i += 1
            continue
        j = i - 1
        while j >= 0 and (contenido[j].isalnum() or contenido[j] in "_$"):
            j -= 1
        nombre = contenido[j + 1:i]
        k = i + 1
        while k < n:
            ch = contenido[k]
            if ch == "(":
                k += 1
                continue
            if ch == "[":
                fin = _cerrar(contenido, k, "[", "]")
                if fin is None:
                    k += 1
                    continue
                frag = contenido[k:fin + 1]
                entradas = frag.count("=>")
                linea = _numero_de_linea(k, inicios)
                if (entradas >= minimo and nombre.lower() not in LLAMADAS_IGNORADAS
                        and linea not in comentarios):
                    res.append((linea, nombre, entradas))
                k = fin + 1
                continue
            if ch == ")":
                break
            k += 1
        i = k + 1
    return res


def _arrays_a_metodos_propios(contenido, comentarios):
    """Arrays asociativos sin tipar pasados a un método DECLARADO en el mismo archivo (solo PHP).

    La regla de Builder/DTO apunta a firmas propias que aceptan arrays sin tipar: a una llamada al
    framework (publishes, withProperties, Log::warning, forceFill) no se le puede cambiar la firma,
    y una llamada sin nombre (`if (`) no es una firma.
    """
    declarados = {m.group(1).lower() for m in RE_FUNC_PHP.finditer(contenido)}
    return [(linea, llamada, entradas)
            for linea, llamada, entradas in _arrays_asociativos(contenido, comentarios=comentarios)
            if llamada.lower() in declarados]


```
2. En `analizar_archivo`, inmediatamente DESPUÉS del bucle del paso 7 (el `for linea, nombre_metodo, params in params_por_linea:` y su `hallazgos.append`) y ANTES de `    # Analizadores por bloque de método/función`, insertar:
```python
    #    Arrays asociativos sin tipar pasados a un método propio (misma regla que el principal).
    if es_php:
        for linea, llamada, entradas in _arrays_a_metodos_propios(contenido, comentarios):
            hallazgos.append({
                'tipo': 'LONG_PARAM_LIST',
                'archivo': str(ruta_archivo),
                'linea': linea,
                'detalle': (f"La llamada '{llamada}' recibe un array asociativo de {entradas} entradas sin tipar "
                            f"(umbral: {UMBRAL_ARGUMENTOS} argumentos o un array sin tipar)."),
                'medicion': {'argumentos': 0, 'arrays_asociativos': 1},
            })

```

### 3.d Verificación (verde)
```
python3 -m unittest discover -s tests -p 'test_paridad_real.py' -v 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
python3 -m unittest discover -s tests -p 'test_detector_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
```
Esperado: `Ran 17 tests ... OK` y OK en `test_detector_*`.

**Criterio:** `test_detector_rules.test_lista_larga_de_argumentos_marca_dto_conveniente` sigue verde. El LONG_PARAM_LIST de `smells_sample.php` viene de `registrarPago` (7 parámetros). Sus arrays (`Http::post(..., ['cuenta' => ...])`, `Log::info(..., ['estado' => ...])`) tienen 1 entrada y nunca alcanzaron el mínimo de 2. No se modifica ningún test existente.

**Commit:** `git commit --only -m "fix(detectores): arrays asociativos sin tipar solo en PHP y hacia métodos propios, también en el secundario" -- universal-pattern-detector pattern-detector.py tests/test_paridad_real.py`

## Tarea 4: en un repo git, el secundario analiza los mismos archivos que el principal con `--todo`

**Archivos:** `tests/test_paridad_real.py`, `pattern-detector.py`.

### 4.a Test (primero). Agregar ANTES de `if __name__ == "__main__":`:

```python
# ----------------------------------------------------------------------------- Tarea 4: alcance de archivos

def php_con_argumentos(n):
    """Clase PHP con un método `registrar` de `n` argumentos (línea 7)."""
    params = ", ".join("int $p%d" % i for i in range(n))
    return (
        "<?php\n\nnamespace App\\Services;\n\nclass Registro\n{\n"
        "    public function registrar(" + params + "): void\n    {\n    }\n}\n"
    )


PY_VENV_SEIS = "def f(a, b, c, d, e, f):\n    return a\n"


class TestAlcanceDeArchivos(BaseParidadReal):
    """En un repo git el secundario no analiza lo que git ignora (.venv/, .wrangler/, generados)."""

    def test_secundario_no_analiza_lo_que_git_ignora(self):
        self.escribir(".gitignore", "generado/\n.venv/\n")
        self.escribir("app/Services/Registro.php", php_con_argumentos(7))
        self.escribir("generado/Copia.php", php_con_argumentos(7))
        self.escribir(".venv/lib/mod.py", PY_VENV_SEIS)
        sec, pri = self.assertParidad("LONG_PARAM_LIST", 1)
        self.assertTrue(sec[0]["archivo"].endswith("app/Services/Registro.php"), sec[0]["archivo"])
        self.assertTrue(pri[0]["archivo"].endswith("app/Services/Registro.php"), pri[0]["archivo"])

    def test_secundario_sobre_un_subdirectorio_del_repo(self):
        # Guarda de regresión (verde antes y después): rutas relativas al subdirectorio.
        self.escribir("app/Services/Registro.php", php_con_argumentos(7))
        self.escribir("otro/Fuera.php", php_con_argumentos(7))
        sec = self.items_secundario("LONG_PARAM_LIST", objetivo=self.base / "app")
        self.assertEqual(len(sec), 1, sec)
        self.assertTrue(Path(sec[0]["archivo"]).is_file(), sec[0]["archivo"])
        self.assertTrue(sec[0]["archivo"].endswith("app/Services/Registro.php"), sec[0]["archivo"])
```

Ejecutar (rojo). Esperado: `FAILED (failures=1)`. En `test_secundario_no_analiza...`, `secundario: [...]` trae 3 items (`Registro.php`, `generado/Copia.php`, `.venv/lib/mod.py`). La guarda del subdirectorio pasa.

### 4.b Cambios en `pattern-detector.py`
1. Imports: después de `import re` (línea ~19) agregar `import subprocess`.
2. Reemplazar la función `escanear_directorio` completa (~980-998) por:
```python
def _archivos_git(base_path):
    """Archivos rastreados y no rastreados NO ignorados bajo base_path (mismo universo que
    `universal-pattern-detector --todo`). None si base_path no está en un repo git o git no está
    disponible: entonces se recorre el disco. Solo lectura: `git ls-files` no toca el índice."""
    env = dict(os.environ, GIT_OPTIONAL_LOCKS="0", LC_ALL="C")
    try:
        res = subprocess.run(
            ["git", "-C", str(base_path), "ls-files", "-z", "--cached", "--others", "--exclude-standard", "--", "."],
            capture_output=True, text=True, env=env,
        )
    except OSError:
        return None
    if res.returncode != 0:
        return None
    return [base_path / rel for rel in dict.fromkeys(p for p in res.stdout.split("\0") if p)]


def escanear_directorio(directorio, explicito=False):
    """Recorre el directorio y devuelve (hallazgos, perfiles).

    En un repo git analiza lo mismo que el principal con --todo (sin generados ignorados como
    .venv/ o .wrangler/); fuera de git recorre el disco."""
    todos_hallazgos = []
    perfiles = {}
    base_path = Path(directorio).resolve()
    candidatos = _archivos_git(base_path)
    if candidatos is None:
        candidatos = []
        for root, dirs, files in os.walk(base_path):
            dirs[:] = [d for d in dirs if d not in IGNORAR_DIRS]
            candidatos.extend(Path(root) / f for f in files)
    for p in candidatos:
        if any(parte in IGNORAR_DIRS for parte in p.relative_to(base_path).parts[:-1]):
            continue
        if p.suffix.lower() not in EXTENSIONES_SOPORTADAS:
            continue
        # Mismo criterio que el detector principal en su rama git: archivo regular, nunca symlink
        # (un symlink a /dev/zero o una FIFO colgaban la lectura).
        if not p.is_file() or p.is_symlink():
            continue
        h, perfil = analizar_archivo(p, explicito)
        perfiles[str(p)] = perfil
        todos_hallazgos.extend(h)
    return todos_hallazgos, perfiles
```
Notas:
- `git ls-files` lista rutas relativas al directorio de `-C`, por eso `base_path / rel` es correcto también en subdirectorios.
- Los symlinks, los gitlinks de submódulos y los rastreados borrados del disco se descartan con `is_file()`/`is_symlink()`.
- `IGNORAR_DIRS` se sigue aplicando en las dos ramas, así que `tests/`, `database/`, `vendor/`, etc. siguen excluidos.

### 4.c Verificación (verde)
```
python3 -m unittest discover -s tests -p 'test_paridad_real.py' -v 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
python3 -m unittest discover -s tests -p 'test_detectores_entrada_hostil.py' -v 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
python3 -m unittest discover -s tests -p 'test_detector_secundario.py' 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
```
Esperado: `Ran 19 tests ... OK`, `Ran 3 tests ... OK`, y OK en `test_detector_secundario`.

**Criterio:**
- `test_detectores_entrada_hostil` usa `GIT_CEILING_DIRECTORIES`, así que git falla y se usa `os.walk` (rama sin git intacta).
- Los tests del secundario escriben archivos no rastreados y sin `.gitignore`, que `--others --exclude-standard` incluye.
- No se modifica ningún test existente.

**Commit:** `git commit --only -m "fix(pattern-detector): en un repo git analiza los mismos archivos que el principal con --todo" -- pattern-detector.py tests/test_paridad_real.py`

## Tarea 5 (final): suite, paridad sobre repos reales y detectores

1. Suite:
```
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
```
Esperado: `Ran 155 tests ... OK` (136 + 19). Si el total difiere pero termina en OK, anotarlo.

2. Paridad sobre los mismos repos reales. Copia de `cmp2.py` apuntando a rg-m5, con `--max-smells` también para el principal y salida en otro directorio para no pisar el `disc.json` original:
```
D=/tmp/claude-1000/-home-cesar-Dev/b0a2bccf-f527-4925-aeae-872287e06bb5/scratchpad
mkdir -p $D/paridad-rg-m5
sed -e 's#/home/cesar/Dev/worktrees/scripts-refactoring-guru#/home/cesar/Dev/worktrees/rg-m5#' \
    -e "s#'--json','--todo',r\]#'--json','--todo','--max-smells','100000',r]#" \
    $D/paridad/cmp2.py > $D/paridad-rg-m5/cmp2.py
grep -n "rg-m5\|max-smells" $D/paridad-rg-m5/cmp2.py 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
python3 $D/paridad-rg-m5/cmp2.py /home/cesar/Dev/muni/dahua-bridge /home/cesar/Dev/personal/spaudit-corregido /home/cesar/Dev/muni/laravel-muni-mfa /home/cesar/Dev/muni/laravel-centinela /home/cesar/Dev/muni/alerta-graneros /home/cesar/Dev/personal/hefesto-pos 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
```
- El `grep` debe mostrar `W='/home/cesar/Dev/worktrees/rg-m5'` y `--max-smells` en ambos comandos.
- Esperado en la línea `DISCREPANCIAS`: `'LONG_METHOD': 0` y `'LONG_PARAM_LIST': 0`. Antes eran 5 y 26. Lo simulé en memoria con estos mismos cambios sobre los 6 repos: 0 y 0, sobre 21 y 12 items comparados.
- `LARGE_CLASS`, `SWITCH_ABUSE` y `HIGH_CYCLOMATIC` deben seguir en 0.
- Si queda algún residual, copiar la línea del item y explicar la causa en `verificacion.txt` (no corregir fuera de alcance).

3. Ningún "método" con nombre de control en el principal (el filtro de `cmp2.py` ya no debería ocultar nada):
```
for r in /home/cesar/Dev/muni/dahua-bridge /home/cesar/Dev/personal/spaudit-corregido /home/cesar/Dev/muni/laravel-muni-mfa /home/cesar/Dev/muni/laravel-centinela /home/cesar/Dev/muni/alerta-graneros /home/cesar/Dev/personal/hefesto-pos; do
  printf '%s ' "$(basename $r)"; python3 ./universal-pattern-detector --json --todo --max-smells 100000 "$r" | python3 -c "import json,sys,re; d=json.load(sys.stdin); print(sum(1 for i in d['items'] if re.search(r\"Método '(if|for|while|switch|catch|declare)'\", i.get('detalle',''))))"
done 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
```
Esperado: `0` en cada repo.

4. El secundario ya no recorre `.venv/` en hefesto-anonimizador (antes tardaba más de 120 s):
```
( time python3 pattern-detector.py /home/cesar/Dev/personal/hefesto-anonimizador --json > /dev/null ) 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
```
Esperado: `real` de unos pocos segundos (medido: 0,2 s).

5. Fuzzer:
```
red-team-fuzzer . 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
```

6. Detector principal sobre la rama:
```
./universal-pattern-detector --with-semgrep --base 6c7e3a3 . 2>&1 | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a .superpowers/minimax/rg-m5-paridad-real/verificacion.txt
```
Reportar el exit code tal cual. Los hallazgos BAJO ya existentes en `pattern-detector.py` (`analizar_archivo` y `main` largos o complejos) son normales. Reportar cualquier hallazgo nuevo de severidad ALTO o MEDIO.

7. `git status --short` y `git log --oneline 6c7e3a3..HEAD`, ambos con `tee -a` a `verificacion.txt`:
   - En `git status` solo deben quedar `api-exports/refactoring-guru/catalog.json` (sin stagear) y `.superpowers/`.
   - El log debe mostrar 4 commits (Tareas 1 a 4).
   - Esta tarea no lleva commit.

**Aceptación:** suite OK (155), discrepancias de LONG_METHOD y LONG_PARAM_LIST en 0 (o cada residual explicado), 0 nombres de control, y los exit codes registrados en `verificacion.txt`.

## Fuera de alcance
- Arrays asociativos pasados a métodos propios declarados en OTRO archivo (p. ej. `Auditoria::registrarDesdeConsola` llamado desde `CodigoDeRescate.php`). Se dejan de reportar a propósito: el filtro por archivo es determinista y no depende del alcance del diff.
- El error de nombre en `_arrays_asociativos`, que atribuye el array a la llamada exterior. Queda neutralizado por el filtro de método propio y no se reescribe.
- Llamadas de nivel superior en varias líneas sin `;` en la primera (`foo(\n a,\n);`), y `VALUES (` dentro de template strings de TS. Afectan igual a ambos detectores.
- El principal aplica la regex TS a `.go` y `.rs`. El secundario no soporta esas extensiones.
- Diferencias de exclusión por carpeta: `IGNORAR_DIRS` del secundario (`database`, `test`, `dist`…) frente a `EXCLUIR_RUTAS` del principal (`database/migrations/`, `public/build/`…). Siguen como diferencia documentada.
- Un subdirectorio ignorado por git pasado explícitamente al secundario no se analiza (igual que el principal).
- Unificar la redacción de `detalle` ("argumentos" en Python frente a "parámetros" en PHP/TS), el texto de `REGLA_BUILDER`, el README y la documentación.
- Cualquier cambio a `extract-refactoring-guru.py`, `audit-ecosistema-patrones.py`, `api-exports/` y sus tests.

PLAN_LISTO
