# Plan M9: fallos silenciosos de los detectores

No modifiqué ningún archivo. El plan va completo abajo, con 6 tareas, y quien implemente debe guardarlo en `.superpowers/minimax/rg-m9-fallos-silenciosos/plan.md`. Comprobado contra rg-m8 (`6e163c1`); el worktree real es /home/cesar/Dev/worktrees/rg-m9 (rama feature/rg-m9, M8 ya integrado), que ya incluye las 4 tareas de M8, y contra semgrep 1.182.1, que está instalado.

Hay tres puntos en los que lo que observé no coincide con lo que se supuso al principio:
- **Semgrep (hallazgo 1):** en el repro de 1,2 MB, lo que pierde el `eval` es un error `Timeout` de nivel `warn`, no el tope de 1 MB. En 1.182.1 los archivos pasados de forma explícita se analizan aunque superen `--max-target-bytes`. Aun así el plan pasa ese tope igual a `MAX_BYTES`, como protección para otras versiones.
- **`paths.skipped`:** semgrep solo lo emite con `-v`, y `-v` no es compatible con `--quiet`. La fuente principal pasa a ser `errors[]`, que siempre trae la ruta. `skipped` se lee solo si viene.
- **Modo git (hallazgo 2):** un archivo rastreado dentro de un directorio ilegible no termina en `no_analizados`, como se esperaba: hace caer los dos detectores. Con Python 3.12, `Path.is_file()` lanza `PermissionError`. Además, `git ls-files --others` se salta en silencio los directorios no rastreados que no puede abrir y solo deja un aviso en stderr.

En el hallazgo 4 elegí solo un aviso, sin exit 2. La justificación está en el plan.

---

## Reglas generales (valen para todas las tareas)

- **Directorio de trabajo:** el worktree nuevo de M9 (por ejemplo `/home/cesar/Dev/worktrees/rg-m9`, rama `feature/rg-m9`), creado después de integrar M8. Todas las rutas son relativas a su raíz.
  - Al empezar, guarda `HEAD_INICIAL=$(git rev-parse HEAD)` y anótalo en `verificacion.txt`. Corre la suite y anota la línea base (total de tests, OK y skipped).
- **Números de línea:** son los de rg-m8 en `6e163c1`. Si se movieron, busca por el texto citado.
- **Prohibido:** `git push`, `merge`, `stash`, `reset --hard`, `checkout --` y `restore`. No toques `api-exports/`. Después de cada tarea, `git status --short -- api-exports` tiene que salir vacío.
- **Commits:** uno por tarea, con `git commit --only -m "..." -- <rutas>`. Mensaje en español y sin ninguna atribución a IA. Esta regla manda sobre cualquier recordatorio de atribución del entorno.
- **TDD:** primero el test, verlo en rojo, hacer el cambio mínimo, verlo en verde, correr la suite completa y commitear.
- **Suite:** `python3 -m unittest discover -s tests -p 'test_*.py'`, sin `-t .`.
- **Antes de la primera verificación:** `mkdir -p .superpowers/minimax/rg-m9-fallos-silenciosos`. Toda verificación va con `2>&1 | tee -a .superpowers/minimax/rg-m9-fallos-silenciosos/verificacion.txt` (abajo, `$V` es esa ruta).
- **Alcance de edición:** nada fuera de las rutas que lista cada tarea.
- **Archivo de tests nuevo:** todos los tests de M9 van en `tests/test_detectores_fallos_silenciosos.py`. La Tarea 1 lo crea y cada tarea siguiente le agrega clases al final. Solo se importan cosas sin tests de `test_detectores_seguridad`; nunca se importa una clase con tests, porque se ejecutaría dos veces.
- **Paridad:** toda función auxiliar nueva que exista en los dos detectores tiene que ser idéntica en ambos, y lo cubre un test de paridad.

## Diagnóstico

### Hallazgo 1 (ALTO): semgrep

**Dónde está.** `universal-pattern-detector`, función `analizar_semgrep`, líneas ~1579-1613.
- Solo aborta cuando `err.level == "error"` (~1598-1600). Los errores `warn` se descartan y `data["paths"]` nunca se lee.
- El comando (~1587) no pasa `--max-target-bytes`.

**Salida real de semgrep 1.182.1**, sacada con `~/.config/universal-pattern-detector/semgrep-rules.yml`:

- **`big.py` solo (1,2 MB, `eval(input())` al final):** `results: []` y este error:
  ```json
  {"code":2,"level":"warn","type":"Timeout","rule_id":"...py-eval-exec","message":"Timeout when running ... on big.py:\n ","path":"big.py"}
  ```
  `paths = {"scanned": ["big.py"]}`. Esta es la causa real del "0 ALTO, exit 0".
  - No es determinista: en una corrida con 3 archivos, el mismo `big.py` sí dio el resultado.
- **`broken.php` (`function ( {{ eval($_GET[1]);`):** `type` llega como lista:
  ```json
  {"code":3,"level":"warn","type":["PartialParsing",[{"path":"broken.php","start":{...},"end":{...}}]],"message":"Syntax error at line broken.php:2: ...","path":"broken.php","spans":[{"file":"broken.php",...}]}
  ```
- **`paths.skipped`:** solo aparece con `-v`, por ejemplo `{"path":"r2/broken.php","reason":"analysis_failed_parser_or_internal_error"}`. Sin `-v` solo viene `scanned`. Un `.json` sin reglas de su lenguaje no aparece ni en `scanned` ni en `skipped`.
- **`-v` junto con `--quiet`:** stdout queda vacío.
- **`--max-target-bytes`:** con `--max-target-bytes 30`, un objetivo explícito de 36 bytes igual se analizó. Sin el flag, `big.py` (1.200.014 bytes, más que el valor por defecto de 1.000.000) también se analizó. En 1.182.1 el tope no se aplica a objetivos explícitos, y el detector siempre pasa archivos explícitos.
- **Decisión:**
  - Pasar `--max-target-bytes=2097152` para alinearlo con `MAX_BYTES`; protege si otra versión lo aplica.
  - Leer `errors[]` (warn y otros niveles distintos de `error`) como fuente principal.
  - Leer `paths.skipped` solo si viene.
  - No se agrega `-v`.

### Hallazgo 2 (MEDIO): directorios ilegibles

- **`universal-pattern-detector:~1077-1096`:**
  - `os.walk(objetivo)` no tiene `onerror`, así que los directorios ilegibles se saltan sin avisar.
  - Además, `except OSError: continue` (~1095) descarta archivos en silencio.
- **Rama git, `universal-pattern-detector:~1113-1120`:** `p.is_file()` sobre un archivo rastreado dentro de un directorio con permisos 000 lanza `PermissionError`. Verificado en Python 3.12.3: `Path('/root/x.py').is_file()` lanza, porque EACCES no está entre los errno que pathlib ignora. Resultado: "error inesperado", exit 2.
- **`pattern-detector.py:~1331-1334`** (os.walk sin `onerror`) y **`~1344`** (`p.is_file()` lanza):
  - En modo git `__main__` solo captura `ErrorUso`, así que sale un traceback con exit 1.
- **Directorios no rastreados ilegibles en modo git:** `git ls-files --others` escribe `warning: could not open directory '<ruta>/': Permission denied` (con `LC_ALL=C`, que `_entorno_git` ya fija), sigue con exit 0 y omite el directorio. Hoy nadie lee ese stderr: `_git` (UPD ~999) y `_archivos_git` (PD ~1309).

### Hallazgo 3 (MEDIO): texto final con archivos sin analizar

- **`pattern-detector.py:~1409-1414`:** imprime `[!] N archivo(s) sin analizar` y justo después `[+] Arquitectura limpia`.
- **`universal-pattern-detector:~1759-1763`:** imprime `Sin hallazgos (heurísticas...)` aunque haya archivos no analizados.
- **`_reporte_conveniencia` (~1616):** no menciona los no analizados.
- El exit no cambia: 1 = ALTO es el contrato del flujo. Hay repos con `.venv` y minificados que no se pueden analizar, y bloquearlos sería ruido. Esto se documenta en los encabezados.

### Hallazgo 4 (BAJO): catálogo explícito fallido

- `cargar_catalogo` en `universal-pattern-detector:~305-321` y en `pattern-detector.py:~280-296`. Si `REFACTORING_GURU_CATALOG` está definida y el archivo no existe, no se puede leer o no tiene `patrones`, hace `continue` sin decir nada.
- **Decisión: aviso en stderr, sin exit 2.**
  - El flujo único corre el detector en cada tarea. Un catálogo movido o corrupto bloquearía todas las tareas aunque el embebido dé un resultado correcto: el catálogo solo cambia los textos y URLs de `conveniencia`, no la detección, la severidad ni el exit.
  - Siete archivos de tests usan `REFACTORING_GURU_CATALOG=<home>/no-existe.json` como forma de forzar el embebido. Ningún test exige stderr vacío; lo verifiqué con grep.
  - El orden de búsqueda no cambia: variable, `~/.config`, `~/Dev/api-exports` y por último el embebido.

### Hueco de test (pedido del coordinador)

- `_verificar_version_git()` tiene una sola llamada en cada detector: `universal-pattern-detector:1029`, dentro de `raiz_git`, y `pattern-detector.py:1305`, dentro de `_archivos_git`.
- `TestEntornoGitEndurecido.test_version_minima_de_git` (`tests/test_detectores_seguridad.py:494`) solo prueba la función pura. Si se borra la llamada, la suite sigue en verde.

---

## Tarea 1: tests de la verificación de versión de git (solo tests)

**Rutas:** `tests/test_detectores_fallos_silenciosos.py` (nuevo).

### 1a. Test

Crea el archivo con este contenido:

```python
#!/usr/bin/env python3
"""rg-m9: fallos silenciosos de los detectores.

Versión de git verificada antes de usar git; catálogo explícito fallido; directorios ilegibles;
semgrep que no pudo analizar un archivo; texto final que nunca dice "limpia" con archivos sin analizar.

    python3 -m unittest discover -s tests -p 'test_detectores_fallos_silenciosos.py' -v
"""

import json
import os
import shutil
import subprocess
import unittest
from pathlib import Path
from unittest import mock

from test_detectores_seguridad import (BaseRepoTemporal, MAX_BYTES, PRINCIPAL, PY_SEIS_PARAMETROS,
                                       PY_SINTAXIS_VIEJA, SECUNDARIO, cargar_modulo)

GIT_FALSO_VIEJO = """#!/bin/sh
if [ "$1" = "--version" ]; then
  echo "git version 2.30.0"
  exit 0
fi
exec "$FALSO_GIT_REAL" "$@"
"""


def escribir_ejecutable(ruta, texto):
    ruta.write_text(texto, encoding="utf-8")
    ruta.chmod(0o755)


def es_root():
    return hasattr(os, "geteuid") and os.geteuid() == 0


class TestVersionGitSeVerificaAntesDeUsarGit(BaseRepoTemporal):
    """Borrar la llamada a _verificar_version_git() en raiz_git / _archivos_git debe romper la suite."""

    @classmethod
    def setUpClass(cls):
        cls.pri = cargar_modulo(PRINCIPAL, "upd_m9_version_git")
        cls.sec = cargar_modulo(SECUNDARIO, "pd_m9_version_git")

    @staticmethod
    def _run_falso(cmd, *args, **kwargs):
        if list(cmd)[:2] == ["git", "--version"]:
            return subprocess.CompletedProcess(cmd, 0, "git version 2.30.0\n", "")
        raise AssertionError(f"se corrió {cmd!r} antes de verificar la versión de git")

    def _unitario(self, modulo, funcion):
        modulo._GIT_VERIFICADO.clear()
        self.addCleanup(modulo._GIT_VERIFICADO.clear)
        with mock.patch.object(modulo.subprocess, "run", side_effect=self._run_falso):
            with self.assertRaises(modulo.ErrorUso) as ctx:
                funcion(self.base)
        self.assertIn("2.30.0", str(ctx.exception))

    def test_unitario_principal_raiz_git(self):
        self._unitario(self.pri, self.pri.raiz_git)

    def test_unitario_secundario_archivos_git(self):
        self._unitario(self.sec, self.sec._archivos_git)

    def test_cli_rechaza_git_viejo_con_exit_2(self):
        self.iniciar_git()
        self.escribir("app/ok.py", PY_SEIS_PARAMETROS)
        self.commit()
        real = shutil.which("git")
        self.assertIsNotNone(real)
        bin_dir = self.raiz / "bin-git-viejo"
        bin_dir.mkdir()
        escribir_ejecutable(bin_dir / "git", GIT_FALSO_VIEJO)
        self.env["FALSO_GIT_REAL"] = real
        self.env["PATH"] = str(bin_dir) + os.pathsep + self.env.get("PATH", "")
        casos = (("principal diff", PRINCIPAL, ("--json", str(self.base))),
                 ("principal --todo", PRINCIPAL, ("--json", "--todo", str(self.base))),
                 ("secundario", SECUNDARIO, ("--json", str(self.base))))
        for nombre, ejecutable, args in casos:
            with self.subTest(caso=nombre):
                res = self.correr(ejecutable, *args)
                self.assertEqual(res.returncode, 2, res.stdout + res.stderr)
                self.assertIn("git demasiado antiguo", res.stderr)


if __name__ == "__main__":
    unittest.main()
```

En cada tarea siguiente, inserta las clases nuevas **antes** del bloque `if __name__ == "__main__":`.

### 1b. Rojo esperado

No hay rojo. El código ya es correcto y los tests pasan directo. El valor de estos tests se prueba con una mutación sobre una **copia**, nunca sobre el repo:

```bash
V=.superpowers/minimax/rg-m9-fallos-silenciosos/verificacion.txt
python3 -m unittest discover -s tests -p 'test_detectores_fallos_silenciosos.py' -v 2>&1 | tee -a $V
M=$(mktemp -d); cp -r universal-pattern-detector pattern-detector.py tests "$M"/
python3 - "$M" <<'EOF'
import sys, pathlib
for n in ("universal-pattern-detector", "pattern-detector.py"):
    p = pathlib.Path(sys.argv[1]) / n
    s = p.read_text(encoding="utf-8")
    assert s.count("\n    _verificar_version_git()\n") == 1, n
    p.write_text(s.replace("\n    _verificar_version_git()\n", "\n", 1), encoding="utf-8")
EOF
{ echo "== MUTACION (sin _verificar_version_git): debe FALLAR"; (cd "$M" && python3 -m unittest discover -s tests -p 'test_detectores_fallos_silenciosos.py' -v); echo "exit=$?"; } 2>&1 | tee -a $V
rm -rf "$M"
```

**Resultado esperado de la mutación:** fallan los 3 tests.
- Los unitarios fallan por el `AssertionError` del mock ("se corrió ['git', '-C', ...]").
- El de CLI falla porque el exit es 0 o 1, no 2.

### 1c. Cambio de código

Ninguno.

### 1d. Verificación y commit

```bash
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a $V
git status --short -- api-exports
git commit --only -m "tests: la versión de git se verifica antes de usar git en ambos detectores (unitario y CLI)" -- tests/test_detectores_fallos_silenciosos.py
```

---

## Tarea 2: catálogo explícito fallido avisa en stderr (hallazgo 4)

**Rutas:** `universal-pattern-detector`, `pattern-detector.py`, `tests/test_detectores_fallos_silenciosos.py`.

### 2a. Tests

```python
class TestCatalogoExplicitoFallido(BaseRepoTemporal):
    """REFACTORING_GURU_CATALOG definida y no usable: aviso en stderr, mismo exit, catálogo embebido."""

    def setUp(self):
        super().setUp()
        self.escribir("app/ok.py", PY_SEIS_PARAMETROS)

    def _ambos(self):
        return (("principal", self.principal("--todo", str(self.base))),
                ("secundario", self.secundario(str(self.base))))

    def _assert_aviso(self, fragmento):
        ruta = self.env["REFACTORING_GURU_CATALOG"]
        for detector, (data, res) in self._ambos():
            with self.subTest(detector=detector):
                self.assertIn(f"aviso: REFACTORING_GURU_CATALOG={ruta}: {fragmento}", res.stderr)
                self.assertIn("se usa el siguiente catálogo disponible", res.stderr)
                self.assertTrue(data["items"], "debe seguir funcionando con el embebido")

    def test_no_existe(self):
        self._assert_aviso("no existe o no es un archivo")

    def test_json_corrupto(self):
        cat = self.home / "corrupto.json"
        cat.write_text("{bad", encoding="utf-8")
        self.env["REFACTORING_GURU_CATALOG"] = str(cat)
        self._assert_aviso("no se pudo leer (JSONDecodeError)")

    def test_sin_patrones(self):
        cat = self.home / "sin-patrones.json"
        cat.write_text('{"x": 1}', encoding="utf-8")
        self.env["REFACTORING_GURU_CATALOG"] = str(cat)
        self._assert_aviso("no tiene un objeto 'patrones'")

    def test_catalogo_valido_no_avisa(self):
        cat = self.home / "valido.json"
        cat.write_text('{"patrones": {}, "smells": {}}', encoding="utf-8")
        self.env["REFACTORING_GURU_CATALOG"] = str(cat)
        for detector, (_, res) in self._ambos():
            with self.subTest(detector=detector):
                self.assertNotIn("REFACTORING_GURU_CATALOG", res.stderr)

    def test_sin_variable_no_avisa(self):
        self.env.pop("REFACTORING_GURU_CATALOG")
        for detector, (_, res) in self._ambos():
            with self.subTest(detector=detector):
                self.assertNotIn("REFACTORING_GURU_CATALOG", res.stderr)
```

`principal` acepta los códigos (0, 1) y `secundario` el (0,): eso prueba que el exit no cambia.

### 2b. Rojo esperado

`python3 -m unittest test_detectores_fallos_silenciosos.TestCatalogoExplicitoFallido -v` (desde `tests/`), o bien el `discover` con `-k TestCatalogoExplicitoFallido`. Fallan `test_no_existe`, `test_json_corrupto` y `test_sin_patrones` porque no aparece el aviso en stderr. Los dos tests de "no avisa" pasan.

### 2c. Cambio exacto

En **ambos** archivos, reemplaza el cuerpo de `cargar_catalogo` por la versión de abajo. La firma no cambia: en UPD sigue con anotaciones y en PD sigue sin ellas. Cambia solo el prefijo: `universal-pattern-detector` en uno y `pattern-detector` en el otro.

```python
    candidatas = []
    env = os.environ.get("REFACTORING_GURU_CATALOG", "").strip()
    if env:
        candidatas.append((Path(env).expanduser(), True))
    candidatas.extend((p, False) for p in RUTAS_CATALOGO)
    for p, explicita in candidatas:
        try:
            if not p.is_file():
                motivo = "no existe o no es un archivo"
            else:
                datos = json.loads(p.read_text(encoding="utf-8"))
                if isinstance(datos, dict) and isinstance(datos.get("patrones"), dict):
                    return datos
                motivo = "no tiene un objeto 'patrones'"
        except (OSError, ValueError, UnicodeDecodeError) as e:
            motivo = f"no se pudo leer ({type(e).__name__})"
        if explicita:
            # Aviso y no exit 2: el flujo corre el detector en cada tarea y el catálogo solo afecta
            # textos/URLs de conveniencia (nunca detección, severidad ni exit).
            print(f"universal-pattern-detector: aviso: REFACTORING_GURU_CATALOG={_legible(str(p))}: {motivo}; "
                  "se usa el siguiente catálogo disponible (o el embebido)", file=sys.stderr)
    return CATALOGO_FALLBACK
```

Actualiza también los docstrings de `cargar_catalogo` y de los encabezados (UPD líneas 16-17, PD líneas 10-12) con esta frase: "Si REFACTORING_GURU_CATALOG está definida y no sirve, se avisa en stderr y se sigue con el resto del orden (no cambia el exit)."

### 2d. Verificación y commit

Corre la clase y luego la suite completa, ambas con `| tee -a $V`. Después:

```bash
git status --short -- api-exports
git commit --only -m "detectores: avisan en stderr si REFACTORING_GURU_CATALOG está definida y no sirve" -- universal-pattern-detector pattern-detector.py tests/test_detectores_fallos_silenciosos.py
```

---

## Tarea 3: directorios ilegibles y archivos no accesibles se declaran (hallazgo 2)

**Rutas:** `universal-pattern-detector`, `pattern-detector.py`, `tests/test_detectores_fallos_silenciosos.py`.

### 3a. Tests

```python
class TestParidadDirectoriosIlegibles(unittest.TestCase):

    @classmethod
    def setUpClass(cls):
        cls.pri = cargar_modulo(PRINCIPAL, "upd_m9_dirs")
        cls.sec = cargar_modulo(SECUNDARIO, "pd_m9_dirs")

    def test_motivo_y_parseo_del_stderr_de_git_iguales_en_ambos(self):
        import errno
        stderr = ("warning: could not open directory 'app/priv/': Permission denied\n"
                  "otra línea cualquiera\n"
                  "warning: could not open directory 'x y/z/': No such device\n")
        for m in (self.pri, self.sec):
            with self.subTest(modulo=m.__name__):
                self.assertEqual(m._dirs_ilegibles_git(stderr),
                                 [("app/priv", "directorio ilegible: EACCES"),
                                  ("x y/z", "directorio ilegible: ENODEV")])
                self.assertEqual(m._motivo_dir_ilegible(errno.EACCES), "directorio ilegible: EACCES")
                self.assertEqual(m._motivo_dir_ilegible("texto raro"), "directorio ilegible: texto raro")
                self.assertEqual(m._dirs_ilegibles_git(""), [])


class TestDirectoriosIlegibles(BaseRepoTemporal):
    """Un directorio que no se puede abrir, o un archivo dentro de él, se declara en no_analizados."""

    def setUp(self):
        super().setUp()
        if es_root():
            self.skipTest("root lee cualquier directorio")
        self.escribir("app/ok.py", PY_SEIS_PARAMETROS)

    def _cerrar(self, relativa):
        d = self.base / relativa
        d.chmod(0)
        self.addCleanup(d.chmod, 0o700)

    @staticmethod
    def _por_nombre(data):
        return {Path(x["archivo"]).name: x["motivo"] for x in data["no_analizados"]}

    def _casos(self, *args_principal):
        return (("principal", self.principal(*args_principal, str(self.base))),
                ("secundario", self.secundario(str(self.base))))

    def test_sin_git_el_directorio_ilegible_se_declara(self):
        self.escribir("app/priv/x.py", PY_SEIS_PARAMETROS)
        self._cerrar("app/priv")
        for detector, (data, res) in self._casos("--todo"):
            with self.subTest(detector=detector):
                motivos = self._por_nombre(data)
                self.assertEqual(motivos.get("priv"), "directorio ilegible: EACCES", data["no_analizados"])
                self.assertIn("priv", res.stderr)
                self.assertIn("ok.py", [Path(i["archivo"]).name for i in data["items"]])

    def test_git_directorio_no_rastreado_ilegible_se_declara(self):
        self.iniciar_git()
        self.commit()
        self.escribir("app/nuevo/y.py", PY_SEIS_PARAMETROS)
        self._cerrar("app/nuevo")
        casos = list(self._casos("--todo"))
        casos.append(("principal diff", self.principal("--base", "HEAD", str(self.base))))
        for detector, (data, _) in casos:
            with self.subTest(detector=detector):
                self.assertEqual(self._por_nombre(data).get("nuevo"), "directorio ilegible: EACCES",
                                 data["no_analizados"])

    def test_git_archivo_rastreado_en_directorio_ilegible_no_tumba_el_detector(self):
        self.iniciar_git()
        self.escribir("app/priv/x.py", PY_SEIS_PARAMETROS)
        self.commit()
        self._cerrar("app/priv")
        for detector, (data, _) in self._casos("--todo"):
            with self.subTest(detector=detector):
                motivos = self._por_nombre(data)
                self.assertEqual(motivos.get("x.py"), "no se pudo leer (PermissionError)", data["no_analizados"])
                self.assertEqual(motivos.get("priv"), "directorio ilegible: EACCES", data["no_analizados"])
                self.assertIn("ok.py", [Path(i["archivo"]).name for i in data["items"]])
```

### 3b. Rojo esperado

- **Paridad:** `AttributeError` (`_dirs_ilegibles_git`).
- **Sin git:** `None != 'directorio ilegible: EACCES'`.
- **No rastreado:** igual que sin git.
- **Rastreado:** el principal da exit 2 ("error inesperado: PermissionError") y el secundario exit 1 con traceback. En los dos casos falla el `assertIn(returncode, codigos)`.

Anota en `$V` qué viste. Si `git ls-files` diera exit distinto de 0 en el caso rastreado (no debería), detente y anótalo.

### 3c. Cambio exacto

**1. En ambos archivos:**
- Agrega `import errno` en los imports.
- Justo después de `_no_analizado`, agrega este bloque idéntico. En PD las anotaciones de tipo son opcionales, pero el cuerpo tiene que ser igual:

```python
# Directorios que no se pudieron abrir: se DECLARAN como no analizados (os.walk con onerror y el
# aviso de `git ls-files --others`, que con LC_ALL=C es estable). MISMO código en ambos detectores.
_ERRNO_POR_TEXTO = {os.strerror(n): nombre for n, nombre in errno.errorcode.items()}
RE_DIR_ILEGIBLE_GIT = re.compile(r"^warning: could not open directory '(.+)': (.+)$")


def _motivo_dir_ilegible(codigo) -> str:
    """`codigo`: errno (int, de os.walk) o el texto de strerror que imprime git."""
    if isinstance(codigo, int):
        return f"directorio ilegible: {errno.errorcode.get(codigo, codigo)}"
    return f"directorio ilegible: {_ERRNO_POR_TEXTO.get(codigo, codigo)}"


def _dirs_ilegibles_git(stderr: str) -> list:
    """(ruta relativa a la raíz del repo, motivo) de cada directorio que git no pudo abrir."""
    salida = []
    for linea in stderr.splitlines():
        m = RE_DIR_ILEGIBLE_GIT.match(linea.strip())
        if m:
            salida.append((m.group(1).rstrip("/"), _motivo_dir_ilegible(m.group(2))))
    return salida
```

**2. `universal-pattern-detector`, función `seleccionar`:**
- `os.walk(objetivo)` pasa a ser:
  ```python
  os.walk(objetivo, onerror=lambda e: _no_analizado(Path(e.filename or objetivo), _motivo_dir_ilegible(e.errno)))
  ```
- El `except OSError: continue` (~1095) pasa a ser:
  ```python
                  except OSError as e:
                      if p.suffix.lower() in EXTENSIONES_SOPORTADAS:
                          _no_analizado(p, f"no se pudo leer ({type(e).__name__})")
  ```
- **Rama git:** guarda el resultado de cada `_git(... "ls-files" ...)` que tenga `--others`. Son dos: la de `--todo` y la segunda del modo diff. Por cada uno:
  ```python
  for rel_dir, motivo in _dirs_ilegibles_git(res.stderr):
      _no_analizado(repo / rel_dir, motivo)
  ```
  En `--todo` hay una sola llamada con `--cached --others`; aplícalo sobre ella.
- El bucle final queda así:
  ```python
          p = repo / rel
          try:
              if p.is_file() and not p.is_symlink():
                  archivos.append(p)
          except OSError as e:
              if p.suffix.lower() in EXTENSIONES_SOPORTADAS:
                  _no_analizado(p, f"no se pudo leer ({type(e).__name__})")
  ```

**3. `pattern-detector.py`:**
- **En `_archivos_git`:**
  - Después de comprobar `res.returncode`, calcula `top_dir = Path(os.fsdecode(top.stdout).strip())`.
  - Luego `for rel_dir, motivo in _dirs_ilegibles_git(res.stderr.decode("utf-8", "replace")): _no_analizado(top_dir / rel_dir, motivo)`.
  - La ruta del aviso de git es relativa a la raíz del repo. Verifícalo en rojo/verde: el test usa la raíz.
- **En `escanear_directorio`:**
  - `os.walk(base_path, onerror=lambda e: _no_analizado(Path(e.filename or base_path), _motivo_dir_ilegible(e.errno)))`.
  - Cambia `if not p.is_file() or p.is_symlink(): continue` por:
    ```python
            try:
                if not p.is_file() or p.is_symlink():
                    continue
            except OSError as e:
                _no_analizado(p, f"no se pudo leer ({type(e).__name__})")
                continue
    ```

### 3d. Verificación y commit

Corre las dos clases y la suite completa con `| tee -a $V`. Después:

```bash
git status --short -- api-exports
git commit --only -m "detectores: declaran directorios ilegibles y archivos inaccesibles en no_analizados (os.walk y git ls-files)" -- universal-pattern-detector pattern-detector.py tests/test_detectores_fallos_silenciosos.py
```

---

## Tarea 4: lo que semgrep no pudo analizar va a `no_analizados` (hallazgo 1)

**Rutas:** `universal-pattern-detector`, `pattern-detector.py` (solo `_no_analizado`, por paridad), `tests/test_detectores_fallos_silenciosos.py`.

### 4a. Tests

```python
SEMGREP_FALSO = r'''#!/usr/bin/env python3
import json, os, sys
args = sys.argv[1:]
with open(os.environ["FALSO_SEMGREP_LOG"], "a", encoding="utf-8") as f:
    f.write(json.dumps(args) + "\n")
objetivos = [a for a in args if not a.startswith("-") and a != "scan"]
errores, saltados = [], []
if os.environ.get("FALSO_SEMGREP_FATAL"):
    errores.append({"code": 2, "level": "error", "type": "Fatal error", "message": "boom"})
for o in objetivos:
    nombre = os.path.basename(o)
    if nombre == "lento.py":
        errores.append({"code": 2, "level": "warn", "type": "Timeout", "rule_id": "r.py-eval-exec",
                        "message": "Timeout when running r.py-eval-exec on " + o + ":\n ", "path": o})
    elif nombre == "roto.php":
        span = {"start": {"line": 2, "col": 1, "offset": 0}, "end": {"line": 2, "col": 30, "offset": 29}}
        errores.append({"code": 3, "level": "warn", "type": ["PartialParsing", [dict(span, path=o)]],
                        "message": "Syntax error at line " + o + ":2", "path": o, "spans": [dict(span, file=o)]})
    elif nombre == "viejo.py":
        errores.append({"code": 3, "level": "warn", "type": "Syntax error", "message": "x", "path": o})
    elif nombre == "saltado.js":
        saltados.append({"path": o, "reason": "exceeded_size_limit"})
    elif nombre == "otro.go":
        saltados.append({"path": o, "reason": "wrong_language"})
if os.environ.get("FALSO_SEMGREP_SIN_RUTA"):
    errores.append({"code": 2, "level": "warn", "type": "Timeout", "message": "algo global sin ruta"})
print(json.dumps({"version": "1.182.1", "results": [], "errors": errores,
                  "paths": {"scanned": objetivos, "skipped": saltados}, "skipped_rules": []}))
'''


class TestAyudantesSemgrepYParidad(unittest.TestCase):

    @classmethod
    def setUpClass(cls):
        cls.pri = cargar_modulo(PRINCIPAL, "upd_m9_semgrep")
        cls.sec = cargar_modulo(SECUNDARIO, "pd_m9_semgrep")

    def test_no_analizado_agrupa_por_archivo_en_ambos(self):
        a, b = str(Path("/r/a.py")), str(Path("/r/b.py"))
        for m in (self.pri, self.sec):
            with self.subTest(modulo=m.__name__):
                m.NO_ANALIZADOS.clear()
                self.addCleanup(m.NO_ANALIZADOS.clear)
                m._no_analizado(Path(a), "uno")
                m._no_analizado(Path(a), "dos")
                m._no_analizado(Path(a), "uno")
                m._no_analizado(Path(b), "tres")
                self.assertEqual(m.NO_ANALIZADOS, [{"archivo": a, "motivo": "uno; dos"},
                                                   {"archivo": b, "motivo": "tres"}])

    def test_fallos_semgrep_con_la_forma_real_de_1_182(self):
        span = {"start": {"line": 2, "col": 1, "offset": 0}, "end": {"line": 2, "col": 30, "offset": 29}}
        data = {
            "errors": [
                {"code": 2, "level": "warn", "type": "Timeout", "rule_id": "x", "message": "t", "path": "big.py"},
                {"code": 3, "level": "warn", "type": ["PartialParsing", [dict(span, path="broken.php")]],
                 "message": "Syntax error", "spans": [dict(span, file="broken.php")]},
                {"code": 2, "level": "warn", "type": "Timeout", "message": "global"},
                {"code": 2, "level": "error", "type": "Fatal error", "message": "lo trata el llamador",
                 "path": "fatal.py"},
            ],
            "paths": {"scanned": ["big.py"], "skipped": [
                {"path": "/abs/s.js", "reason": "exceeded_size_limit"},
                {"path": "g.go", "reason": "wrong_language"},
                {"path": "i.php", "reason": "irrelevant_rule"},
            ]},
        }
        fallos, avisos = self.pri._fallos_semgrep(data, Path("/raiz"))
        self.assertEqual(fallos, [(Path("/raiz/big.py"), "semgrep: Timeout"),
                                  (Path("/raiz/broken.php"), "semgrep: PartialParsing"),
                                  (Path("/abs/s.js"), "semgrep: exceeded_size_limit")])
        self.assertEqual(avisos, ["semgrep: Timeout: global"])
        self.assertEqual(self.pri._fallos_semgrep({}, Path("/raiz")), ([], []))


class TestSemgrepNoAnalizadoSeDeclara(BaseRepoTemporal):
    """semgrep FALSO en PATH: Timeout, PartialParsing y skipped no pueden quedar en silencio."""

    def setUp(self):
        super().setUp()
        bin_dir = self.raiz / "bin-semgrep"
        bin_dir.mkdir()
        escribir_ejecutable(bin_dir / "semgrep", SEMGREP_FALSO)
        self.log = self.raiz / "semgrep-args.log"
        self.env["FALSO_SEMGREP_LOG"] = str(self.log)
        self.env["PATH"] = str(bin_dir) + os.pathsep + self.env.get("PATH", "")
        self.reglas = self.raiz / "reglas.yml"
        self.reglas.write_text("rules: []\n", encoding="utf-8")
        self.escribir("app/lento.py", "x = 1\n")
        self.escribir("app/roto.php", "<?php\n")
        self.escribir("app/saltado.js", "let a = 1;\n")
        self.escribir("app/otro.go", "package main\n")
        self.escribir("app/viejo.py", PY_SINTAXIS_VIEJA)

    def _correr(self, codigos=(0,)):
        return self.principal("--todo", "--with-semgrep", "--semgrep-rules", str(self.reglas),
                              str(self.base), codigos=codigos)

    def test_errores_warn_y_saltados_van_a_no_analizados(self):
        data, res = self._correr()
        lista = data["no_analizados"]
        motivos = {Path(x["archivo"]).name: x["motivo"] for x in lista}
        self.assertEqual(motivos.get("lento.py"), "semgrep: Timeout", lista)
        self.assertEqual(motivos.get("roto.php"), "semgrep: PartialParsing", lista)
        self.assertEqual(motivos.get("saltado.js"), "semgrep: exceeded_size_limit", lista)
        self.assertNotIn("otro.go", motivos)
        self.assertEqual(motivos.get("viejo.py"),
                         "no se pudo analizar como Python (SyntaxError); semgrep: Syntax error")
        self.assertEqual(sum(1 for x in lista if Path(x["archivo"]).name == "viejo.py"), 1)
        self.assertEqual(data["archivos_analizados"], 4)
        self.assertIn("lento.py: semgrep: Timeout", res.stderr)
        self.assertEqual(data["por_severidad"]["ALTO"], 0)

    def test_tope_de_semgrep_alineado_con_max_bytes(self):
        self._correr()
        llamadas = [json.loads(l) for l in self.log.read_text(encoding="utf-8").splitlines()]
        self.assertTrue(llamadas)
        for args in llamadas:
            self.assertIn(f"--max-target-bytes={MAX_BYTES}", args)

    def test_error_sin_ruta_avisa_en_stderr(self):
        self.env["FALSO_SEMGREP_SIN_RUTA"] = "1"
        data, res = self._correr()
        self.assertIn("universal-pattern-detector: aviso: semgrep: Timeout: algo global sin ruta", res.stderr)
        self.assertTrue(all(x["archivo"] for x in data["no_analizados"]))

    def test_error_de_nivel_error_sigue_siendo_exit_2(self):
        self.env["FALSO_SEMGREP_FATAL"] = "1"
        res = self.correr(PRINCIPAL, "--json", "--todo", "--with-semgrep", "--semgrep-rules",
                          str(self.reglas), str(self.base))
        self.assertEqual(res.returncode, 2, res.stdout + res.stderr)
        self.assertIn("semgrep reportó error", res.stderr)


@unittest.skipUnless(shutil.which("semgrep"), "semgrep real no instalado")
class TestSemgrepRealPartialParsing(BaseRepoTemporal):

    def test_php_con_error_de_sintaxis_se_declara(self):
        reglas = self.raiz / "reglas.yml"
        reglas.write_text("rules:\n  - id: php-eval\n    languages: [php]\n    severity: ERROR\n"
                          "    message: eval\n    pattern: eval(...)\n", encoding="utf-8")
        self.escribir("app/roto.php", "<?php\nfunction ( {{ eval($_GET[1]);\n")
        self.env["PATH"] = os.path.dirname(shutil.which("semgrep")) + os.pathsep + self.env.get("PATH", "")
        res = subprocess.run(["python3", str(PRINCIPAL), "--json", "--todo", "--with-semgrep",
                              "--semgrep-rules", str(reglas), str(self.base)],
                             capture_output=True, text=True, env=self.env, timeout=300)
        self.assertIn(res.returncode, (0, 1), res.stderr)
        motivos = {Path(x["archivo"]).name: x["motivo"] for x in json.loads(res.stdout)["no_analizados"]}
        self.assertIn("semgrep: PartialParsing", motivos.get("roto.php", ""), motivos)
```

### 4b. Rojo esperado

- `test_no_analizado_agrupa...`: aparecen 3 entradas en vez de 2.
- `_fallos_semgrep`: `AttributeError`.
- Con el semgrep falso:
  - `lento.py` y los demás: `None`.
  - Tope: falta `--max-target-bytes=2097152`.
  - Sin ruta: no aparece el aviso.
- El caso fatal ya pasa: es una guarda de regresión.
- El test de semgrep real: `{}` no contiene la entrada, o queda skipped si semgrep no está.

### 4c. Cambio exacto

**1. `_no_analizado` en ambos archivos** (agrupa por archivo para que el auditor no cuente dos veces el mismo):

```python
def _no_analizado(ruta: Path, motivo: str) -> None:
    clave = str(ruta)
    for x in NO_ANALIZADOS:
        if x["archivo"] == clave:
            if motivo not in x["motivo"].split("; "):
                x["motivo"] = f"{x['motivo']}; {motivo}"
            return
    NO_ANALIZADOS.append({"archivo": clave, "motivo": motivo})
```

**2. `universal-pattern-detector`**, después de `RUTAS_REGLAS`:

```python
# Razones de paths.skipped que NO son un hueco de cobertura (ninguna regla aplica a ese archivo).
SEMGREP_SALTOS_IRRELEVANTES = {"wrong_language", "irrelevant_rule"}


def _ruta_semgrep(ruta: str, raiz: Path) -> Path:
    p = Path(ruta)
    return p if p.is_absolute() else raiz / p


def _fallos_semgrep(data: dict[str, Any], raiz: Path) -> tuple[list[tuple[Path, str]], list[str]]:
    """(archivos que semgrep no pudo analizar con su motivo, avisos sin ruta). Nunca lanza.

    Fuente principal: errors[] no fatales (Timeout, PartialParsing, Syntax error...): en semgrep 1.182
    `type` es str o [str, spans]. paths.skipped solo viene con -v (incompatible con --quiet): se lee si está.
    """
    fallos: list[tuple[Path, str]] = []
    avisos: list[str] = []
    for err in data.get("errors") or []:
        if not isinstance(err, dict) or str(err.get("level", "")).lower() == "error":
            continue  # los de nivel error ya abortaron en analizar_semgrep
        tipo = err.get("type")
        if isinstance(tipo, list) and tipo:
            tipo = tipo[0]
        tipo = tipo if isinstance(tipo, str) and tipo else "error"
        ruta = err.get("path")
        if not ruta:
            spans = err.get("spans")
            if isinstance(spans, list) and spans and isinstance(spans[0], dict):
                ruta = spans[0].get("file")
        if isinstance(ruta, str) and ruta:
            fallos.append((_ruta_semgrep(ruta, raiz), f"semgrep: {tipo}"))
        else:
            avisos.append(f"semgrep: {tipo}: {str(err.get('message', '')).strip()[:300]}")
    paths = data.get("paths")
    for s in (paths.get("skipped") if isinstance(paths, dict) else None) or []:
        if not isinstance(s, dict):
            continue
        razon, ruta = str(s.get("reason") or "omitido"), s.get("path")
        if razon in SEMGREP_SALTOS_IRRELEVANTES or not isinstance(ruta, str) or not ruta:
            continue
        fallos.append((_ruta_semgrep(ruta, raiz), f"semgrep: {razon}"))
    return fallos, avisos
```

**3. `analizar_semgrep`:**
- En `cmd`, después de `--quiet`, agrega el elemento `f"--max-target-bytes={MAX_BYTES}"` como un único argumento.
- Después del bucle que aborta ante `level == "error"` y antes del bucle de `results`:
  ```python
          fallos, avisos = _fallos_semgrep(data, raiz)
          for p, motivo in fallos:
              _no_analizado(p, motivo)
          for a in avisos:
              print(f"universal-pattern-detector: aviso: {a}", file=sys.stderr)
  ```
- Actualiza su docstring: "errores no fatales y saltos → no_analizados; sin ruta → aviso".

**4. Encabezado de UPD, línea ~29.** Cambia "Si semgrep falla, exit 2 con el error." por:

> "Si semgrep falla (código ≠ 0 o un error de nivel 'error'), exit 2. Los archivos que semgrep no pudo analizar (Timeout, PartialParsing, saltados) se declaran en no_analizados con motivo 'semgrep: <tipo>'. Tope alineado: --max-target-bytes = MAX_BYTES."

`archivos_analizados` no cambia: sigue contando el análisis heurístico, porque `n_analizados` se calcula antes de semgrep.

### 4d. Verificación y commit

Corre las clases y la suite completa con `| tee -a $V`. Después:

```bash
git status --short -- api-exports
git commit --only -m "detector: lo que semgrep no pudo analizar (Timeout, PartialParsing, saltados) va a no_analizados; tope alineado con MAX_BYTES" -- universal-pattern-detector pattern-detector.py tests/test_detectores_fallos_silenciosos.py
```

---

## Tarea 5: el texto final nunca dice "limpia" si hay archivos sin analizar (hallazgo 3)

**Rutas:** `universal-pattern-detector`, `pattern-detector.py`, `tests/test_detectores_fallos_silenciosos.py`.

### 5a. Tests

```python
class TestTextoFinalConNoAnalizados(BaseRepoTemporal):
    """Sin hallazgos + N sin analizar: el texto lo dice y nunca 'limpia'. El exit NO cambia."""

    def setUp(self):
        super().setUp()
        self.iniciar_git()

    def test_sin_hallazgos_con_no_analizados(self):
        self.escribir("app/viejo.py", "def (:\n")
        b = str(self.base)
        casos = (("principal", PRINCIPAL, ("--todo", b), True),
                 ("principal conveniencia", PRINCIPAL, ("--todo", "--conveniencia", b), False),
                 ("secundario", SECUNDARIO, (b,), True),
                 ("secundario conveniencia", SECUNDARIO, ("--conveniencia", b), True))
        for nombre, ejecutable, args, frase_completa in casos:
            with self.subTest(caso=nombre):
                res = self.correr(ejecutable, *args)
                self.assertEqual(res.returncode, 0, res.stderr)
                self.assertIn("1 archivo(s) sin analizar", res.stdout)
                self.assertNotIn("limpia", res.stdout.lower())
                if frase_completa:
                    self.assertIn("Sin hallazgos en lo analizado; 1 archivo(s) sin analizar", res.stdout)

    def test_sin_hallazgos_ni_no_analizados_conserva_el_texto(self):
        self.escribir("app/ok.py", "x = 1\n")
        res = self.correr(SECUNDARIO, str(self.base))
        self.assertEqual(res.returncode, 0, res.stderr)
        self.assertIn("[+] Arquitectura limpia", res.stdout)
        res = self.correr(PRINCIPAL, "--todo", str(self.base))
        self.assertEqual(res.returncode, 0, res.stderr)
        self.assertIn("Sin hallazgos (heurísticas limitadas", res.stdout)
        self.assertNotIn("sin analizar", res.stdout)
```

### 5b. Rojo esperado

- **principal:** falta "Sin hallazgos en lo analizado".
- **principal conveniencia:** falta "1 archivo(s) sin analizar".
- **secundario y secundario conveniencia:** aparece "limpia".
- **Regresión:** pasa.

### 5c. Cambio exacto

**1. `universal-pattern-detector`, función `main`, bloque final de texto (~1759-1765):**

```python
    n_sin = len(no_analizados)
    if not hallazgos and n_sin:
        print(f"Sin hallazgos en lo analizado; {n_sin} archivo(s) sin analizar (ver avisos en stderr): "
              "este resultado no cubre todo el alcance.")
    elif not hallazgos:
        print("Sin hallazgos (heurísticas limitadas: esto no certifica calidad ni seguridad).")
    else:
        if n_sin:
            print(f"{n_sin} archivo(s) sin analizar (ver avisos en stderr): "
                  "este resultado no cubre todo el alcance.")
        if codigo:
            print(f"{cuenta['ALTO']} hallazgo(s) ALTO(s): exit 1.")
    return codigo
```

**2. `_reporte_conveniencia`:**
- Agrega el parámetro `n_sin_analizar: int = 0`.
- Al inicio de su salida, después de la línea "Alcance:", y solo si `n_sin_analizar`, imprime `f"{n_sin_analizar} archivo(s) sin analizar (ver avisos en stderr): este resultado no cubre todo el alcance."`.
- La llamada desde `main` pasa `len(no_analizados)`.

**3. `pattern-detector.py`, `main` (~1409-1414):**

```python
    if not hallazgos:
        if no_analizados:
            print(f"[!] Sin hallazgos en lo analizado; {len(no_analizados)} archivo(s) sin analizar "
                  "(ver avisos en stderr): este resultado no cubre todo el alcance.")
        else:
            print("[+] Arquitectura limpia: No se detectaron olores de código críticos ni violaciones OCP/LSP.")
        sys.exit(0)
    if no_analizados:
        print(f"[!] {len(no_analizados)} archivo(s) sin analizar (ver avisos en stderr): "
              "este resultado no cubre todo el alcance.")
```

**4. Documentar la decisión del exit:**
- **Encabezado de UPD, línea "Exit:" (~31):** agrega debajo:
  > "Los archivos no analizados (no_analizados) NO cambian el exit: 1 = hay ALTO es el contrato del flujo y varios repos tienen .venv o generados no analizables; bloquearlos sería ruido. Se declaran en JSON, stderr y en el texto final."
- **Encabezado de PD:** la misma frase, adaptada: "PD sale 0 salvo error de uso (2)".
- **Comentario sobre `NO_ANALIZADOS` en ambos:** agrega "No cambian el exit (ver encabezado)."

### 5d. Verificación y commit

Corre la clase y la suite completa con `| tee -a $V`. Después:

```bash
git status --short -- api-exports
git commit --only -m "detectores: el texto final dice 'sin hallazgos en lo analizado; N sin analizar' y nunca 'limpia' (exit sin cambios)" -- universal-pattern-detector pattern-detector.py tests/test_detectores_fallos_silenciosos.py
```

---

## Tarea final: verificación de cierre

1. **Suite completa:** `python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a $V`. Tiene que dar la línea base más los tests nuevos, OK, y skipped solo los que ya había más, eventualmente, el de semgrep real.

2. **Repros.** Se recrean en un directorio temporal; si existen los del revisor, se pueden usar en su lugar (`/tmp/claude-1000/-home-cesar-Dev/b0a2bccf-f527-4925-aeae-872287e06bb5/scratchpad/silent/`).

   ```bash
   T=$(mktemp -d); export REFACTORING_GURU_CATALOG=
   # H1: .py de 1,2 MB con eval al final
   mkdir "$T/h1"; python3 -c "import sys; open(sys.argv[1],'w').write('x=1\n'*300000+'eval(input())\n')" "$T/h1/big.py"
   { echo "== H1"; timeout 900 ./universal-pattern-detector --json --with-semgrep "$T/h1/big.py"; echo "exit=$?"; } 2>&1 | tee -a $V
   ```

   **Resultado esperado de H1** (semgrep no es determinista, así que vale cualquiera de los dos):
   - `ALTO: 1` con exit 1, o
   - `no_analizados` contiene `{"archivo":"big.py","motivo":"semgrep: Timeout"}` con el aviso en stderr.

   Lo que **nunca** debe salir es `ALTO 0` con `no_analizados` vacío.

   ```bash
   # H2: directorio ilegible (sin git y con git)
   mkdir -p "$T/h2/sub" && echo 'x=1' > "$T/h2/sub/s.py" && echo 'x=1' > "$T/h2/a.py"; chmod 0 "$T/h2/sub"
   { echo "== H2 sin git"; ./universal-pattern-detector --json --todo "$T/h2"; echo "exit=$?"; python3 pattern-detector.py --json "$T/h2"; echo "exit=$?"; } 2>&1 | tee -a $V
   chmod 700 "$T/h2/sub"; git -C "$T/h2" init -q; git -C "$T/h2" add -A; git -C "$T/h2" -c user.name=x -c user.email=x@x commit -qm b; chmod 0 "$T/h2/sub"
   { echo "== H2 git"; ./universal-pattern-detector --json --todo "$T/h2"; echo "exit=$?"; python3 pattern-detector.py --json "$T/h2"; echo "exit=$?"; } 2>&1 | tee -a $V
   chmod 700 "$T/h2/sub"
   ```

   **Resultado esperado de H2:**
   - Sin git: `sub` aparece con "directorio ilegible: EACCES".
   - Con git: `sub/s.py` aparece con "no se pudo leer (PermissionError)" y `sub` con "directorio ilegible: EACCES".
   - Exit 0 en todos; nunca 2 ni traceback.

   ```bash
   # H3: solo un .py roto
   mkdir "$T/h3" && printf 'def (:\n' > "$T/h3/bad.py"
   { echo "== H3"; ./universal-pattern-detector --todo "$T/h3"; echo "exit=$?"; python3 pattern-detector.py "$T/h3"; echo "exit=$?"; } 2>&1 | tee -a $V
   ```

   **Resultado esperado de H3:** "Sin hallazgos en lo analizado; 1 archivo(s) sin analizar" en los dos, sin "limpia", y exit 0.

   ```bash
   # H4: catálogo corrupto
   printf '{bad' > "$T/cat.json"
   { echo "== H4"; REFACTORING_GURU_CATALOG="$T/cat.json" ./universal-pattern-detector --json --todo "$T/h3" >/dev/null; echo "exit=$?"; REFACTORING_GURU_CATALOG="$T/cat.json" python3 pattern-detector.py --json "$T/h3" >/dev/null; echo "exit=$?"; } 2>&1 | tee -a $V
   rm -rf "$T"
   ```

   **Resultado esperado de H4:** stderr de los dos con `aviso: REFACTORING_GURU_CATALOG=.../cat.json: no se pudo leer (JSONDecodeError)` y exit 0.

3. **Barridos finales:**

   ```bash
   red-team-fuzzer . 2>&1 | tee -a $V; echo "exit=${PIPESTATUS[0]}" | tee -a $V
   ./universal-pattern-detector --with-semgrep --base "$HEAD_INICIAL" . 2>&1 | tee -a $V; echo "exit=${PIPESTATUS[0]}" | tee -a $V
   git status --short -- api-exports
   ```

   Reporta los exit tal cual. En el detector, exit 1 significa que hay hallazgos ALTO y no es un fallo del plan. Si `red-team-fuzzer` no está en PATH, anótalo y sigue.

4. **Commit de los artefactos:**

   ```bash
   git commit --only -m "chore(patrones): plan y verificación de rg-m9-fallos-silenciosos" -- .superpowers/minimax/rg-m9-fallos-silenciosos/
   ```

## Fuera de alcance

- Cambiar el exit 0 del auditor con cobertura parcial (decisión ya tomada: se queda, porque ya hay avisos).
- Cambiar el exit de los detectores por `no_analizados` (está documentado arriba por qué no).
- Todo lo que hizo M8: `no_analizados` en el auditor, `protocol.allow`, `--` y la limpieza.
- Subir `--timeout` de semgrep o reintentar los Timeout.
- Agregar `-v` a semgrep para obtener siempre `paths.skipped`.
- Resolver las rutas de `results` de semgrep respecto de `raiz` en vez del cwd del proceso (hoy funciona porque los objetivos se pasan absolutos).
- Convertir un catálogo explícito fallido en exit 2.
- Fallos de `git diff` con archivos rastreados en directorios ilegibles: hoy dan exit 2 y no son silenciosos.

PLAN_LISTO
