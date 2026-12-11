# Plan: paridad de LONG_METHOD (y divergencias de Python) entre los dos detectores

## Reglas generales
- Directorio de trabajo único: `/home/cesar/Dev/worktrees/rg-m4` (rama `feature/rg-m4`, base `f1cf612`). No salir de él.
- Prohibido `git push`, `git merge`, `--force`, `reset --hard`, `stash`, `checkout --`, `restore`.
- Un commit por tarea: `git commit --only -m "mensaje" -- <rutas>`. Mensajes en español, SIN atribución a IA (ni `Co-Authored-By` ni "Generated with").
- Alcance de archivos: SOLO `pattern-detector.py` y `tests/test_paridad_long_method.py`. `universal-pattern-detector` solo si es imprescindible. No es imprescindible: el principal es la referencia correcta.
- NO tocar: `extract-refactoring-guru.py`, `audit-ecosistema-patrones.py`, `tests/test_extract_*.py`, `tests/test_audit_*.py`, `tests/test_catalogos_sincronizados.py`, `api-exports/`.
- La suite reescribe `api-exports/refactoring-guru/catalog.json`: no lo stagees ni lo reviertas. Por eso se usa `git commit --only -- <rutas>`.
- Suite: `python3 -m unittest discover -s tests -p 'test_*.py'` (NO usar `-t .`). Baseline: 110 OK.
- TDD estricto: escribir el test, verlo fallar por la razón esperada, implementar y ver el verde.
- Directorio de evidencia: crear `.superpowers/minimax/rg-m4-paridad-long-method/` si no existe. Todas las verificaciones terminan en `2>&1 | tee -a .superpowers/minimax/rg-m4-paridad-long-method/verificacion.txt`.

## Diagnóstico
Reproducido ejecutando ambos detectores sobre archivos temporales.

**1. Off-by-one en LONG_METHOD (PHP/TS/JS) del secundario.**
- Secundario, `pattern-detector.py:896-927`. En la firma (línea 908) hace `lineas_metodo = 0` y luego `continue`. Desde la línea siguiente suma 1 por línea (línea 915). La firma no se cuenta y el método mide N-1.
- Principal, `universal-pattern-detector:1314-1345`. En la firma hace `lineas_metodo = 1` (línea ~1329) y suma por línea. El método mide N, es decir líneas inclusivas firma..`}`.

| Método (líneas inclusivas) | Secundario | Principal |
|---|---|---|
| 50 | nada | nada |
| 51 | NO reporta | reporta, "51 líneas" |
| 60 | "59 líneas" | "60 líneas" |

Con TS ocurre igual: `hacer() {` más 49 líneas de cuerpo da 51 en el principal y nada en el secundario.

**2. Texto de `detalle` distinto.**
- Secundario: `"... contiene N líneas de código (umbral: 50)."` (`pattern-detector.py:924`).
- Principal: `"... contiene N líneas (umbral: 50)."` (`universal-pattern-detector:1340`).
- Los JSON de items no traen `medicion`. El número observable está en `detalle` y en `conveniencia.umbral` ("más de 50 líneas (medido: N)").
- Ningún test existente fija "líneas de código" (grep en `tests/`, `audit-ecosistema-patrones.py` y `extract-refactoring-guru.py`). Se puede cambiar sin riesgo.

**3. OTRA divergencia: LONG_METHOD en Python.**
- El principal lo mide por AST (`universal-pattern-detector:1072-1085`): `fin - inicio + 1 > 50`, excepto `__init__`, `setUp` y `tearDown`. Detalle: `"Función/Método 'x' tiene N líneas (umbral: 50)."`.
- El secundario NO tiene ninguna detección de LONG_METHOD para `.py`. El bucle por llaves solo aplica a `.php` y `.ts/.js/.tsx/.jsx`.
- Medido: función Python de 51 y de 60 líneas dan secundario nada, principal reporta.

**4. OTRA divergencia: LARGE_CLASS por número de métodos en Python.**
- El principal reporta una clase Python con más de 20 métodos (`universal-pattern-detector:1111-1121`), con `linea` en el `class` y `medicion {lineas, metodos}`.
- El secundario (`pattern-detector.py:795`) solo dispara LARGE_CLASS por líneas de archivo (>350).
- Medido: clase Python con 21 métodos en menos de 350 líneas da principal reporta, secundario nada.

**Lo que NO diverge.**
- LARGE_CLASS por líneas de archivo (>350) coincide en la decisión para PHP, TS y Python (probado con 350 y 351). Solo difiere el texto de `detalle`: el secundario agrega "y N métodos". El test de paridad existente ya compara solo `conveniencia`. No se toca.
- PHP/TS con más de 20 métodos y menos de 350 líneas: ninguno reporta. Coinciden.

**Observación del principal, no se corrige (fuera de alcance).** En PHP, el principal aplica también la regex TS y un `if (...) {` a nivel superior de 50 líneas se reporta como `Método 'if'`. Es un falso positivo del principal. El secundario no lo tiene. No se alinea a eso.

## Tarea 1: test de paridad (rojo)
**Archivos:** crear `tests/test_paridad_long_method.py`.

**Código completo:**
```python
#!/usr/bin/env python3
"""
Paridad de LONG_METHOD (y de LARGE_CLASS por métodos en Python) entre el
detector principal (universal-pattern-detector) y el secundario (pattern-detector.py).

Referencia de verdad: el principal. Líneas de un método = inclusivas, de la
firma a la llave de cierre (50 no reporta, 51 sí).

    python3 -m unittest tests.test_paridad_long_method -v
"""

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


def php_metodo(lineas):
    """Clase PHP cuyo método `hacer` mide `lineas` líneas inclusivas (firma..cierre)."""
    cuerpo = "        $x0 = 0;\n" * (lineas - 2)
    return "<?php\nclass C {\n    public function hacer() {\n" + cuerpo + "    }\n}\n"


def ts_metodo(lineas):
    """Clase TS cuyo método `hacer` mide `lineas` líneas inclusivas."""
    cuerpo = "    const x = 0;\n" * (lineas - 2)
    return "export class C {\n  hacer() {\n" + cuerpo + "  }\n}\n"


def py_funcion(lineas):
    """Función Python de `lineas` líneas (def + cuerpo)."""
    return "def hacer():\n" + "    x = 0\n" * (lineas - 1)


def py_clase_con_metodos(n):
    cuerpo = "".join("    def m%d(self):\n        return 1\n" % i for i in range(n))
    return "class C:\n" + cuerpo


class BaseParidad(unittest.TestCase):
    """Repo temporal con git init, HOME y catálogo aislados (fallback embebido)."""

    def setUp(self):
        self._tmp = tempfile.TemporaryDirectory(prefix="paridad-lm-")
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
        res = subprocess.run([sys.executable, str(ejecutable), *args, str(self.base)],
                             capture_output=True, text=True, env=env, cwd=str(REPO))
        self.assertIn(res.returncode, codigos, res.stderr)
        return [i for i in json.loads(res.stdout)["items"] if i.get("tipo") == tipo]

    def items_secundario(self, tipo):
        return self._items(SECUNDARIO, ["--json"], tipo, (0,))

    def items_principal(self, tipo):
        return self._items(PRINCIPAL, ["--json", "--todo"], tipo, (0, 1))

    def assertParidad(self, tipo, esperado):
        sec = self.items_secundario(tipo)
        pri = self.items_principal(tipo)
        self.assertEqual(len(pri), esperado, f"principal: {pri}")
        self.assertEqual(len(sec), esperado, f"secundario: {sec}")
        for s, p in zip(sec, pri):
            self.assertEqual(s["linea"], p["linea"])
            self.assertEqual(s["detalle"], p["detalle"])
            self.assertEqual(s["conveniencia"]["conveniente"], p["conveniencia"]["conveniente"])
            self.assertEqual(s["conveniencia"]["umbral"], p["conveniencia"]["umbral"])
        return sec


class TestParidadLongMethodLlaves(BaseParidad):
    """PHP y TS: el secundario cuenta la firma, igual que el principal."""

    def test_php_50_lineas_ninguno_reporta(self):
        self.escribir("app/Servicio.php", php_metodo(50))
        self.assertParidad("LONG_METHOD", 0)

    def test_php_51_lineas_ambos_reportan_el_mismo_numero(self):
        self.escribir("app/Servicio.php", php_metodo(51))
        sec = self.assertParidad("LONG_METHOD", 1)
        self.assertIn("51 líneas", sec[0]["detalle"])
        self.assertIn("(medido: 51)", sec[0]["conveniencia"]["umbral"])
        self.assertTrue(sec[0]["conveniencia"]["conveniente"])

    def test_php_60_lineas_mismo_numero(self):
        self.escribir("app/Servicio.php", php_metodo(60))
        sec = self.assertParidad("LONG_METHOD", 1)
        self.assertIn("60 líneas", sec[0]["detalle"])

    def test_ts_50_lineas_ninguno_reporta(self):
        self.escribir("src/servicio.ts", ts_metodo(50))
        self.assertParidad("LONG_METHOD", 0)

    def test_ts_51_lineas_ambos_reportan_el_mismo_numero(self):
        self.escribir("src/servicio.ts", ts_metodo(51))
        sec = self.assertParidad("LONG_METHOD", 1)
        self.assertIn("51 líneas", sec[0]["detalle"])

    def test_ts_60_lineas_mismo_numero(self):
        self.escribir("src/servicio.ts", ts_metodo(60))
        sec = self.assertParidad("LONG_METHOD", 1)
        self.assertIn("60 líneas", sec[0]["detalle"])


class TestParidadPython(BaseParidad):
    """Python: el secundario también detecta LONG_METHOD y LARGE_CLASS por métodos."""

    def test_python_50_lineas_ninguno_reporta(self):
        self.escribir("app/servicio.py", py_funcion(50))
        self.assertParidad("LONG_METHOD", 0)

    def test_python_51_lineas_ambos_reportan_el_mismo_numero(self):
        self.escribir("app/servicio.py", py_funcion(51))
        sec = self.assertParidad("LONG_METHOD", 1)
        self.assertIn("51 líneas", sec[0]["detalle"])

    def test_python_60_lineas_mismo_numero(self):
        self.escribir("app/servicio.py", py_funcion(60))
        sec = self.assertParidad("LONG_METHOD", 1)
        self.assertIn("60 líneas", sec[0]["detalle"])

    def test_python_init_largo_se_excluye_en_ambos(self):
        self.escribir("app/servicio.py",
                      "class C:\n    def __init__(self):\n" + "        x = 0\n" * 60)
        self.assertParidad("LONG_METHOD", 0)

    def test_clase_python_con_20_metodos_ninguno_reporta(self):
        self.escribir("app/clase.py", py_clase_con_metodos(20))
        self.assertParidad("LARGE_CLASS", 0)

    def test_clase_python_con_21_metodos_ambos_reportan(self):
        self.escribir("app/clase.py", py_clase_con_metodos(21))
        sec = self.assertParidad("LARGE_CLASS", 1)
        self.assertIn("21 métodos", sec[0]["detalle"])
        self.assertTrue(sec[0]["conveniencia"]["conveniente"])


if __name__ == "__main__":
    unittest.main()
```

**Rojo esperado** (ejecutar antes de tocar `pattern-detector.py`):
```
python3 -m unittest discover -s tests -p 'test_paridad_long_method.py' 2>&1 | tee -a .superpowers/minimax/rg-m4-paridad-long-method/verificacion.txt
```
- Fallan (FAIL, `len(sec) != esperado` o detalle distinto): `test_php_51`, `test_php_60`, `test_ts_51`, `test_ts_60`, `test_python_51`, `test_python_60`, `test_clase_python_con_21_metodos`.
- Pasan en rojo: los de 50 líneas, `test_python_init_largo` y `test_clase_python_con_20`, porque nadie reporta.
- Salida final esperada: `FAILED (failures=7)`, sin errores de import ni de ejecución.

**Aceptación:** el archivo existe, se ven exactamente esas 7 fallas, ningún ERROR.
**Commit:** `git commit --only -m "test: paridad de LONG_METHOD y LARGE_CLASS por métodos entre detectores (rojo)" -- tests/test_paridad_long_method.py`

## Tarea 2: alinear el conteo y el detalle de LONG_METHOD (PHP/TS) en el secundario
**Archivo:** `pattern-detector.py` (bucle `pattern-detector.py:896-927`).

**Cambios exactos:**
1. Línea ~908, en la rama de inicio de método: reemplazar `lineas_metodo = 0` por `lineas_metodo = 1`, con comentario `# la firma cuenta (líneas inclusivas, igual que el principal)`.
2. Línea ~924: cambiar el `detalle` por `f"Método '{nombre_metodo}' contiene {lineas_metodo} líneas "` + `f"(umbral: {UMBRAL_LINEAS_METODO})."` (sin "de código"), idéntico al principal.
3. No tocar nada más. La condición `nivel_llaves <= 0 and ('}' in linea or lineas_metodo > 200)` queda igual. El tope de 200 se alcanza ahora una línea antes, pero el principal ya cuenta así.

**Verificación:**
```
python3 -m unittest discover -s tests -p 'test_paridad_long_method.py' 2>&1 | tee -a .superpowers/minimax/rg-m4-paridad-long-method/verificacion.txt
```
Esperado: quedan fallando solo los 3 tests de Python (`python_51`, `python_60`, `clase_python_con_21`), `FAILED (failures=3)`. Los 6 de PHP/TS y los de 50 líneas pasan.

**Aceptación:** `test_php_*` y `test_ts_*` en verde. Después de este cambio no se modifican los dos primeros puntos.
**Commit:** `git commit --only -m "fix(pattern-detector): LONG_METHOD cuenta la firma como el detector principal" -- pattern-detector.py`

## Tarea 3: LONG_METHOD y LARGE_CLASS por métodos para Python en el secundario
**Archivo:** `pattern-detector.py`.

**Cambios exactos:**
1. Reemplazar `_hallazgos_ciclomaticos_python` (`pattern-detector.py:745-765`) por una función nueva `_hallazgos_ast_python` que hace UN solo `ast.parse` y devuelve las tres familias. Mantener el nombre antiguo como alias es innecesario: es su único llamador.
2. Estructura (copiar la lógica del principal, `universal-pattern-detector:1072-1121`):
```python
def _hallazgos_ast_python(ruta_archivo, contenido):
    """HIGH_CYCLOMATIC, LONG_METHOD y LARGE_CLASS (por métodos) de un archivo Python:
    misma medición y umbral que el detector principal."""
    try:
        arbol = ast.parse(contenido, filename=str(ruta_archivo))
    except Exception:
        return []
    res = []
    for nodo in ast.walk(arbol):
        if isinstance(nodo, (ast.FunctionDef, ast.AsyncFunctionDef)):
            inicio = getattr(nodo, 'lineno', 1)
            fin = getattr(nodo, 'end_lineno', inicio)
            duracion = fin - inicio + 1
            if duracion > UMBRAL_LINEAS_METODO and nodo.name not in {'__init__', 'setUp', 'tearDown'}:
                res.append({
                    'tipo': 'LONG_METHOD', 'archivo': str(ruta_archivo), 'linea': inicio,
                    'detalle': f"Función/Método '{nodo.name}' tiene {duracion} líneas "
                               f"(umbral: {UMBRAL_LINEAS_METODO}).",
                    'medicion': {'lineas': duracion},
                })
            # ...bloque HIGH_CYCLOMATIC existente, sin cambios...
        elif isinstance(nodo, ast.ClassDef):
            inicio = getattr(nodo, 'lineno', 1)
            fin = getattr(nodo, 'end_lineno', inicio)
            metodos = [s for s in nodo.body if isinstance(s, (ast.FunctionDef, ast.AsyncFunctionDef))]
            if len(metodos) > UMBRAL_METODOS_CLASE:
                res.append({
                    'tipo': 'LARGE_CLASS', 'archivo': str(ruta_archivo), 'linea': inicio,
                    'detalle': f"Clase '{nodo.name}' contiene {len(metodos)} métodos "
                               f"(umbral: {UMBRAL_METODOS_CLASE}).",
                    'medicion': {'lineas': fin - inicio + 1, 'metodos': len(metodos)},
                })
    return res
```
3. Actualizar la docstring y, en `analizar_archivo`, la llamada de `pattern-detector.py:930`: `hallazgos.extend(_hallazgos_ast_python(ruta_archivo, contenido))`.
4. No tocar la rama de LARGE_CLASS por líneas de archivo (`pattern-detector.py:795`). Un archivo Python con más de 350 líneas Y una clase con más de 20 métodos da 2 items LARGE_CLASS. El principal también.

**Verificación:**
```
python3 -m unittest discover -s tests -p 'test_paridad_long_method.py' 2>&1 | tee -a .superpowers/minimax/rg-m4-paridad-long-method/verificacion.txt
python3 -m unittest discover -s tests -p 'test_detector_secundario.py' 2>&1 | tee -a .superpowers/minimax/rg-m4-paridad-long-method/verificacion.txt
```
Esperado: ambos `OK` (el primero con 12 tests).

**Aceptación:** los 12 tests de paridad verdes y `test_detector_secundario` sin regresiones (incluyen HIGH_CYCLOMATIC Python).
**Commit:** `git commit --only -m "fix(pattern-detector): LONG_METHOD y LARGE_CLASS por métodos en Python alineados con el principal" -- pattern-detector.py`

## Tarea 4 (final): suite completa y detectores
1. Suite:
```
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m4-paridad-long-method/verificacion.txt
```
Esperado: `Ran 122 tests ... OK` (110 + 12). Si el total difiere pero termina en OK, anotarlo, sin alarma.

2. Fuzzer:
```
red-team-fuzzer . 2>&1 | tee -a .superpowers/minimax/rg-m4-paridad-long-method/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a .superpowers/minimax/rg-m4-paridad-long-method/verificacion.txt
```
3. Detector principal:
```
./universal-pattern-detector --with-semgrep --base f1cf612 . 2>&1 | tee -a .superpowers/minimax/rg-m4-paridad-long-method/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a .superpowers/minimax/rg-m4-paridad-long-method/verificacion.txt
```
Reportar el exit code tal cual. Exit 1 con hallazgos pre-existentes del repo puede ser normal; reportar si algún hallazgo es nuevo en `pattern-detector.py` o en el test.

4. `git status --short`: solo deben aparecer cambios en `catalog.json` (sin stagear) y `.superpowers/`. No hacer commit de esta tarea salvo que quede un archivo de evidencia que se deba versionar. Si no, no hay commit.

**Aceptación:** suite OK, exit codes registrados en `verificacion.txt`, `git log --oneline f1cf612..HEAD` muestra 3 commits (Tareas 1 a 3).

## Fuera de alcance
- Falso positivo del principal en PHP: `if (...) {` a nivel superior se reporta como `Método 'if'` (`universal-pattern-detector` aplica la regex TS también a PHP). Solo se documenta. Corregirlo es otro frente.
- Texto de `detalle` de LARGE_CLASS por líneas (el secundario añade "y N métodos"). La decisión ya coincide y el test existente solo compara `conveniencia`.
- LARGE_CLASS por más de 20 métodos en PHP/TS. Ninguno de los dos lo reporta. La regla textual lo menciona, pero esa decisión es de otro frente.
- Métodos de una sola línea `function f() { ... }` y firmas multilínea. Ambos detectores tienen la misma limitación.
- Cualquier cambio a `extract-refactoring-guru.py`, `audit-ecosistema-patrones.py`, `api-exports/` y sus tests.

PLAN_LISTO
