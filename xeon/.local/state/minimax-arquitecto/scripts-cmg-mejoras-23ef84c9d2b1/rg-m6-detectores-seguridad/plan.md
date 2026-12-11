# Plan: rg-m6, seguridad y paridad de los detectores (S1, S2, S3, P1-P4)

## Reglas generales
- Directorio único: `/home/cesar/Dev/worktrees/rg-m6` (rama `feature/rg-m6`, base `8ef8e01`). No salir de él.
- Prohibido `git push`, `git merge`, `--force`, `reset --hard`, `stash`, `checkout --` y `restore`.
- Un commit por tarea con `git commit --only -m "mensaje" -- <rutas>`. Si el archivo es nuevo, hacer antes `git add <ruta>`. Mensajes en español, sin atribución a IA (ni `Co-Authored-By` ni "Generated with").
- Archivos permitidos: solo `universal-pattern-detector`, `pattern-detector.py`, `tests/test_detectores_seguridad.py` (nuevo) y `tests/test_paridad_python.py` (nuevo).
- No tocar `extract-refactoring-guru.py`, `audit-ecosistema-patrones.py`, `api-exports/` ni ningún test existente. Ningún test existente debe cambiar: lo comprobé con grep, ninguno fija los textos que se modifican aquí.
- Suite: `python3 -m unittest discover -s tests -p 'test_*.py'` (sin `-t .`). Baseline: 188 OK (skipped=1).
- TDD estricto: escribir el test, verlo en rojo por la razón indicada, implementar y verlo en verde.
- Evidencia: `mkdir -p .superpowers/minimax/rg-m6-detectores-seguridad`. Toda verificación termina en `2>&1 | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt`. No commitear `.superpowers/`.
- No se introduce ningún patrón de diseño. Las funciones duplicadas entre detectores siguen la convención actual del repo (copia idéntica más un test que verifica que son iguales).

## Diagnóstico
Números de línea en HEAD `8ef8e01`.

**S1, ejecución de código desde `.git/config` (crítico).**
- Principal: `_git` (`universal-pattern-detector:930-937`) lanza git con el entorno heredado más `GIT_OPTIONAL_LOCKS`/`LC_ALL` (`:933-934`). Lo usan `raiz_git` `:942`, `resolver_base` `:948,953,957`, `seleccionar` `:1000`, `ls-files` `:1008,1013` y `diff --name-only` `:1012`. Ninguno neutraliza la configuración del repo.
- Secundario: `_archivos_git` (`pattern-detector.py:1090-1104`) lanza `git ls-files` en `:1096-1099` con el mismo entorno.
- `core.fsmonitor` se ejecuta en `ls-files` y en `diff`. Los revisores lo reprodujeron: en `hallazgos-m6m7/fsm/repo` aparecieron los archivos `2` y `<token>`, que son los argumentos que git pasa al hook.
- Vector adicional, deducido del código de git y no reproducido: `git diff <base>` sobre un archivo modificado pasa su contenido por el filtro `filter.<x>.clean` (o `process`) declarado en `.gitattributes` o `.git/info/attributes`. Esa configuración también viene en el `.git/config` del repo. `diff.external` y `textconv` no se ejecutan con `--name-only`, pero se añade `--no-ext-diff --no-textconv` por defensa. `core.hooksPath` y `core.pager` no aplican: sin tty no se abre pager y ninguno de estos comandos ejecuta hooks.

**S2, nombres de archivo no UTF-8.** `_git` usa `text=True` (`:934`), así que la decodificación falla dentro de `subprocess.run`. El error llega a `:1644-1646` como "error inesperado: UnicodeDecodeError" con exit 2. En el secundario pasa lo mismo en `:1098` y termina con traceback (`utf8/pd1.out`). Además, una ruta con surrogates no se puede imprimir: el principal usa `json.dumps(ensure_ascii=False)` y el modo texto usa `print`.

**S3, fallos silenciosos.**
- Principal: `analizar_ast_python` `:1046-1051` (lectura o sintaxis devuelven `[]`), `analizar_generico_regex` `:1205-1209`, `analizar_archivo` `:1425-1429` (tamaño mayor que `MAX_BYTES` o stat fallido) y el recorrido sin git `:993-997` (descarta los gigantes en silencio).
- Secundario: `:824-827` (sintaxis; aun así emite los hallazgos regex del `.py`), `:877-886` (tamaño y lectura) y `:1102-1103` (si `ls-files` falla, vuelve a `os.walk` sin avisar).

**P1, paridad Python.**
- SWITCH_ABUSE: el principal emite `ast.Match` con 2 o más ramas (`:1074-1083`). El secundario no: su `RE_MATCH` (`:511`) exige `match (`.
- Mapas de reglas: el principal los emite en `:1266-1275` mediante `_mapas_de_reglas` `:873-891`. El secundario no tiene equivalente. Por eso aparecen `OcrService.php:152`, `:397`, `UserResource.php:73`, `WikiService.php:154`, `limiteComunal.test.ts:19` y `generated.d.ts:270` (`export type EventoDelMapaData = {`, un falso positivo).
- HIGH_COUPLING: el principal usa `_deps_clase_python` (`:1136-1145`, `:1188-1199`). El secundario solo tiene la versión regex PHP/TS (`:912-923`), que en Python no encuentra nada (`l2farm` config.py:92 y :161, runner.py:62).
- RAW_EXTERNAL_API: el principal Python detecta con la regex en línea de `:1060-1061` y emite con otra distinta en `:1161`, que no incluye `fetch(`. El secundario usa `RE_HTTP_DIRECTO` (`:516-518`), que no incluye `httpx`. El texto del detalle también difiere: `:966` dice "detectada en controlador/job" y `:1166` dice "incrustada en la capa de entrada".

**P2, LARGE_CLASS de archivo Python.** El principal fija `metodos: 0` (`:1063-1070`). El secundario cuenta con `_inicios_de_metodo` (`:686-700`, usada en `:902`), cuya `re_ts` acepta `async for (` como método (network_discovery/app.py: 5274 líneas, 0 frente a 3).

**P3.** El principal descarta los `.min.js` enteros (`:1430-1431`). El secundario solo les omite LARGE_CLASS (`:901`). `.go` y `.rs` están en `EXTENSIONES_SOPORTADAS` del principal (`:1415`) y no en las del secundario (`:803`), y el bucle de LONG_METHOD del secundario solo cubre php y ts/js (`:1021-1024`).

**P4.** `_eval_factory` y `_eval_adapter` del principal (`:372-403`) hablan de "controlador, job, ruta o comando" y "controlador/vista/componente". `CAPAS_ENTRADA` (`:302`) incluye acción, vista y componente. El texto correcto es el del secundario (`pattern-detector.py:340-373`).

**Symlinks (cobertura, mutación verificada por el coordinador).** Se puede quitar `and not p.is_symlink()` (principal `:994` y `:1021`) o `or p.is_symlink()` (secundario `:1128`) sin que falle ningún test. `test_detectores_entrada_hostil.py` solo usa enlaces a `/dev/zero`, y esos ya los descarta `is_file()`.

---

## Tarea 1: S1, git no ejecuta nada de la configuración del repo analizado (ambos detectores)

**Archivos:** `tests/test_detectores_seguridad.py` (nuevo), `universal-pattern-detector`, `pattern-detector.py`.

### 1.1 Test (primero)
Crear `tests/test_detectores_seguridad.py`:

```python
#!/usr/bin/env python3
"""Seguridad y robustez de los dos detectores frente a un repo hostil o raro (rg-m6).

S1: el .git/config del repo analizado no puede ejecutar código (core.fsmonitor, filtros clean/process).
Symlinks: un enlace a un archivo regular no se analiza, ni en git ni fuera de git.
S2: un nombre de archivo no UTF-8 no tumba el análisis.
S3: lo que no se pudo analizar se declara (`no_analizados` y aviso en stderr), nunca en silencio.

    python3 -m unittest discover -s tests -p 'test_detectores_seguridad.py' -v
"""

import importlib.machinery
import importlib.util
import json
import os
import shlex
import subprocess
import sys
import tempfile
import unittest
from pathlib import Path

REPO = Path(__file__).resolve().parent.parent
PRINCIPAL = REPO / "universal-pattern-detector"
SECUNDARIO = REPO / "pattern-detector.py"
TIMEOUT = 60
MAX_BYTES = 2 * 1024 * 1024

PY_SEIS_PARAMETROS = "def f(a, b, c, d, e, g):\n    return a\n"
PHP_MATCH_TRES = (
    "<?php\n\nnamespace App\\Services;\n\nclass Rutas\n{\n"
    "    public function ruta(string $e): string\n    {\n"
    "        return match ($e) {\n"
    "            'k0' => 'v0',\n"
    "            'k1' => 'v1',\n"
    "            'k2' => 'v2',\n"
    "        };\n    }\n}\n"
)


def cargar_modulo(ruta, nombre):
    """Importa un detector (con o sin extensión .py) como módulo."""
    loader = importlib.machinery.SourceFileLoader(nombre, str(ruta))
    spec = importlib.util.spec_from_loader(loader.name, loader)
    modulo = importlib.util.module_from_spec(spec)
    loader.exec_module(modulo)
    return modulo


def comando_marcador(marcador):
    """Comando de shell que deja un marcador. `; :` descarta los argumentos que git agrega al hook."""
    return f"touch {shlex.quote(str(marcador))}; :"


class BaseRepoTemporal(unittest.TestCase):
    """Directorio temporal con HOME, catálogo y configuración global/sistema de git aislados."""

    def setUp(self):
        self._tmp = tempfile.TemporaryDirectory(prefix="det-seguridad-")
        self.addCleanup(self._tmp.cleanup)
        self.raiz = Path(self._tmp.name).resolve()
        self.base = self.raiz / "repo"
        self.home = self.raiz / "home"
        self.base.mkdir()
        self.home.mkdir()
        self.env = {k: v for k, v in os.environ.items() if not k.startswith("GIT_")}
        self.env.update(
            HOME=str(self.home),
            GIT_CONFIG_NOSYSTEM="1",
            GIT_CEILING_DIRECTORIES=str(self.raiz),
            REFACTORING_GURU_CATALOG=str(self.home / "no-existe.json"),
        )

    def git(self, *args, check=True):
        return subprocess.run(
            ["git", "-C", str(self.base), "-c", "user.name=prueba",
             "-c", "user.email=prueba@example.invalid", *args],
            capture_output=True, env=self.env, check=check,
        )

    def iniciar_git(self):
        self.git("init", "-q")

    def commit(self):
        self.git("add", "-A")
        self.git("commit", "-q", "--no-verify", "-m", "base")

    def escribir(self, relativa, texto):
        destino = self.base / relativa
        destino.parent.mkdir(parents=True, exist_ok=True)
        destino.write_text(texto, encoding="utf-8")

    def correr(self, ejecutable, *args):
        try:
            return subprocess.run(
                [sys.executable, str(ejecutable), *args],
                capture_output=True, text=True, env=self.env, cwd=str(REPO), timeout=TIMEOUT,
            )
        except subprocess.TimeoutExpired:
            self.fail(f"{ejecutable.name} no terminó en {TIMEOUT}s")

    def json_de(self, ejecutable, args, codigos):
        res = self.correr(ejecutable, *args)
        self.assertIn(res.returncode, codigos, f"exit {res.returncode}\nstderr:\n{res.stderr}")
        return json.loads(res.stdout), res

    def principal(self, *args, codigos=(0, 1)):
        return self.json_de(PRINCIPAL, ["--json", "--max-smells", "1000", *args], codigos)

    def secundario(self, *args, codigos=(0,)):
        return self.json_de(SECUNDARIO, ["--json", "--max-smells", "1000", *args], codigos)


# ----------------------------------------------------------------------------- S1

class TestGitNoEjecutaFsmonitorDelRepo(BaseRepoTemporal):
    """S1: un core.fsmonitor hostil no se ejecuta en ningún modo de ningún detector."""

    def setUp(self):
        super().setUp()
        self.iniciar_git()
        self.escribir("app/a.py", PY_SEIS_PARAMETROS)
        self.escribir("app/sub/b.py", PY_SEIS_PARAMETROS)
        self.commit()
        self.marcador = self.raiz / "PWNED_fsmonitor"
        self.git("config", "core.fsmonitor", comando_marcador(self.marcador))
        self.escribir("app/a.py", PY_SEIS_PARAMETROS + "x = 1\n")   # cambio sin commitear (modo diff)
        self.escribir("app/nuevo.py", PY_SEIS_PARAMETROS)          # archivo no rastreado

    def assertSinMarcador(self, modo):
        self.assertFalse(self.marcador.exists(), f"{modo}: se ejecutó core.fsmonitor del repo analizado")

    def test_control_positivo_git_sin_proteccion_si_ejecuta_fsmonitor(self):
        self.git("ls-files", "-z", "--cached", "--others", "--exclude-standard", "--", ".", check=False)
        self.assertTrue(self.marcador.exists(),
                        "el repo de prueba no ejercita core.fsmonitor: estos tests no detectarían la regresión")

    def test_principal_todo(self):
        self.principal("--todo", str(self.base))
        self.assertSinMarcador("principal --todo")

    def test_principal_diff_con_base(self):
        self.principal("--base", "HEAD", str(self.base))
        self.assertSinMarcador("principal --base HEAD")

    def test_principal_diff_base_por_defecto(self):
        self.principal(str(self.base))
        self.assertSinMarcador("principal (diff, base por defecto)")

    def test_principal_subdirectorio(self):
        self.principal("--todo", str(self.base / "app" / "sub"))
        self.assertSinMarcador("principal --todo subdirectorio")

    def test_principal_archivo(self):
        self.principal(str(self.base / "app" / "a.py"))
        self.assertSinMarcador("principal archivo explícito")

    def test_secundario_directorio(self):
        self.secundario(str(self.base))
        self.assertSinMarcador("secundario directorio")

    def test_secundario_subdirectorio(self):
        self.secundario(str(self.base / "app" / "sub"))
        self.assertSinMarcador("secundario subdirectorio")


class TestGitNoEjecutaFiltrosDelRepo(BaseRepoTemporal):
    """S1: un filtro clean hostil (.git/info/attributes + .git/config) no se ejecuta en el modo diff."""

    @classmethod
    def setUpClass(cls):
        cls.pri = cargar_modulo(PRINCIPAL, "upd_filtros_bajo_prueba")
        cls.sec = cargar_modulo(SECUNDARIO, "pd_filtros_bajo_prueba")

    def setUp(self):
        super().setUp()
        self.iniciar_git()
        self.escribir("app/a.py", PY_SEIS_PARAMETROS)
        self.commit()   # antes de configurar el filtro: `git add` también lo ejecutaría
        self.marcador = self.raiz / "PWNED_filtro"
        (self.base / ".git" / "info").mkdir(exist_ok=True)
        (self.base / ".git" / "info" / "attributes").write_text("*.py filter=malo\n", encoding="utf-8")
        self.git("config", "filter.malo.clean", f"touch {shlex.quote(str(self.marcador))}; cat")
        self.git("config", "filter.malo.required", "true")
        self.escribir("app/a.py", PY_SEIS_PARAMETROS + "x = 1\n")

    def test_control_positivo_git_diff_sin_proteccion_si_ejecuta_el_filtro(self):
        self.git("diff", "-z", "--name-only", "--no-renames", "--diff-filter=d", "HEAD", "--", ".", check=False)
        self.assertTrue(self.marcador.exists(),
                        "el repo de prueba no ejercita filter.clean: estos tests no detectarían la regresión")

    def test_principal_diff_con_base(self):
        self.principal("--base", "HEAD", str(self.base))
        self.assertFalse(self.marcador.exists(), "principal --base HEAD ejecutó filter.malo.clean")

    def test_principal_diff_base_por_defecto(self):
        self.principal(str(self.base))
        self.assertFalse(self.marcador.exists(), "principal (diff) ejecutó filter.malo.clean")

    def test_entorno_neutraliza_todas_las_claves_del_filtro(self):
        self.git("config", "filter.malo.process", "algo")
        self.git("config", "filter.malo.smudge", "algo")
        for modulo in (self.pri, self.sec):
            with self.subTest(modulo=modulo.__name__):
                env = modulo._entorno_git(self.base)
                pares = {env[f"GIT_CONFIG_KEY_{i}"]: env[f"GIT_CONFIG_VALUE_{i}"]
                         for i in range(int(env["GIT_CONFIG_COUNT"]))}
                self.assertEqual(pares.get("core.fsmonitor"), "false")
                self.assertEqual(pares.get("filter.malo.clean"), "")
                self.assertEqual(pares.get("filter.malo.smudge"), "")
                self.assertEqual(pares.get("filter.malo.process"), "")
                self.assertEqual(pares.get("filter.malo.required"), "false")


class TestEntornoGitComun(unittest.TestCase):
    """La misma neutralización, con el mismo código, en los dos detectores."""

    @classmethod
    def setUpClass(cls):
        cls.pri = cargar_modulo(PRINCIPAL, "upd_entorno_git_bajo_prueba")
        cls.sec = cargar_modulo(SECUNDARIO, "pd_entorno_git_bajo_prueba")

    def test_misma_neutralizacion_en_ambos(self):
        self.assertEqual(self.pri.CONFIG_GIT_FIJA, self.sec.CONFIG_GIT_FIJA)
        self.assertIn(("core.fsmonitor", "false"), self.pri.CONFIG_GIT_FIJA)
        self.assertEqual(self.pri.RE_CLAVE_FILTRO, self.sec.RE_CLAVE_FILTRO)

    def test_respeta_la_configuracion_por_entorno_previa(self):
        previo = {"GIT_CONFIG_COUNT": "1", "GIT_CONFIG_KEY_0": "a.b", "GIT_CONFIG_VALUE_0": "c"}
        for modulo in (self.pri, self.sec):
            with self.subTest(modulo=modulo.__name__):
                env = modulo._con_config_git(dict(previo), [("core.fsmonitor", "false")])
                self.assertEqual(env["GIT_CONFIG_COUNT"], "2")
                self.assertEqual((env["GIT_CONFIG_KEY_0"], env["GIT_CONFIG_VALUE_0"]), ("a.b", "c"))
                self.assertEqual((env["GIT_CONFIG_KEY_1"], env["GIT_CONFIG_VALUE_1"]), ("core.fsmonitor", "false"))


if __name__ == "__main__":
    unittest.main()
```

Rojo esperado:
```
python3 -m unittest discover -s tests -p 'test_detectores_seguridad.py' -v 2>&1 | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt
```
- Los dos `test_control_positivo_*` pasan en verde ya en esta fase: demuestran que el vector existe.
- Los demás `TestGitNoEjecutaFsmonitorDelRepo` fallan con "se ejecutó core.fsmonitor".
- Los de filtros del principal fallan con "ejecutó filter.malo.clean".
- `TestEntornoGitComun` y `test_entorno_neutraliza_*` terminan en ERROR por `AttributeError`.
- Si `test_control_positivo_git_diff_sin_proteccion_si_ejecuta_el_filtro` no crea el marcador en tu git: anótalo en `verificacion.txt` con `git --version`. Cambia la primera línea de ese test a `self.skipTest("git <versión> no ejecuta filter.clean en diff --name-only")`, pero mantén la neutralización y el resto de tests.
- Si el control de fsmonitor no crea el marcador, para: el test sería inválido. Anótalo y no continúes con la tarea.

### 1.2 Cambios, idénticos en ambos detectores
**Principal.** Insertar justo después de `EMPTY_TREE = ...` (`:918`):

```python
# Un repo de terceros trae su propio .git/config. Con él, `git ls-files` y `git diff` ejecutan
# core.fsmonitor, y `git diff` además los filtros clean/process de .gitattributes o .git/info/attributes:
# auditar un zip hostil sería ejecutar su código. Se neutralizan por entorno (GIT_CONFIG_COUNT tiene la
# prioridad de `git -c`). MISMO código en pattern-detector.py.
CONFIG_GIT_FIJA = (("core.fsmonitor", "false"),)
RE_CLAVE_FILTRO = r"^filter\..+\.(clean|smudge|process|required)$"


def _con_config_git(env: dict[str, str], pares: list[tuple[str, str]]) -> dict[str, str]:
    """Agrega `pares` como configuración de línea de comandos (GIT_CONFIG_COUNT/KEY_n/VALUE_n)."""
    try:
        n = int(env.get("GIT_CONFIG_COUNT", "0"))
    except ValueError:
        n = 0
    for i, (clave, valor) in enumerate(pares, start=n):
        env[f"GIT_CONFIG_KEY_{i}"] = clave
        env[f"GIT_CONFIG_VALUE_{i}"] = valor
    env["GIT_CONFIG_COUNT"] = str(n + len(pares))
    return env


def _entorno_git(directorio: Path) -> dict[str, str]:
    """Entorno para correr git sobre un repo NO confiable sin ejecutar nada de su configuración.

    `git config` solo lee (no ejecuta): sirve para enumerar los filtros y anularlos uno a uno.
    """
    pares = list(CONFIG_GIT_FIJA)
    base = dict(os.environ, GIT_OPTIONAL_LOCKS="0", LC_ALL="C")
    try:
        res = subprocess.run(["git", "-C", str(directorio), "config", "-z", "--get-regexp", RE_CLAVE_FILTRO],
                             capture_output=True, env=_con_config_git(dict(base), list(pares)))
    except OSError:
        res = None
    if res is not None and res.returncode == 0:
        for registro in res.stdout.split(b"\0"):
            clave = os.fsdecode(registro.split(b"\n", 1)[0])
            if clave:
                pares.append((clave, "false" if clave.endswith(".required") else ""))
    return _con_config_git(base, pares)
```

Reemplazar en `_git` (`:933`):
```python
    env = dict(_entorno_git(repo), **_INDICE_TEMPORAL)
```
Conservar el comentario de `GIT_INDEX_FILE`. En `:1012`, cambiar `_git(repo, "diff", "-z", ...` por `_git(repo, "diff", "--no-ext-diff", "--no-textconv", "-z", ...`. El resto de argumentos no cambia.

**Secundario.** Pegar el mismo bloque (constantes y las dos funciones, con anotaciones) justo antes de `def _archivos_git` (`:1090`). En `_archivos_git`, sustituir `:1094` por:
```python
    env = _entorno_git(base_path)
```

Si `test_entorno_neutraliza_*` pasa pero un test de filtro del principal sale con exit 2 por "clean filter 'malo' failed", tu git no acepta `""` como valor neutro. En ese caso, en `_entorno_git` usa `"cat"` para las claves que terminan en `.clean` o `.smudge`, `""` para `.process` y `"false"` para `.required`, ajusta las aserciones de `clean` y `smudge` del test a `"cat"`, y anótalo en `verificacion.txt`.

### 1.3 Verificación
```
python3 -m unittest discover -s tests -p 'test_detectores_seguridad.py' -v 2>&1 | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt
```
Esperado: 14 tests OK en el archivo nuevo y la suite en `Ran 202 ... OK (skipped=1)`.

**Criterios:** ningún marcador en ningún modo, los controles positivos en verde, ningún test existente modificado.
**Commit:** `git add tests/test_detectores_seguridad.py && git commit --only -m "security(detectores): git no ejecuta core.fsmonitor ni filtros del repo analizado" -- universal-pattern-detector pattern-detector.py tests/test_detectores_seguridad.py`

---

## Tarea 2: un symlink a un archivo regular no se analiza (cobertura por mutación)

**Archivos:** `tests/test_detectores_seguridad.py`. Esta tarea no cambia código de producción.

### 2.1 Test
Añadir antes de `if __name__ == "__main__":`:

```python
# ----------------------------------------------------------------------------- symlinks

class TestEnlacesSimbolicosNoSeAnalizan(BaseRepoTemporal):
    """Un symlink a un archivo REGULAR (no /dev/zero) no se analiza: solo cuentan los archivos reales."""

    def setUp(self):
        super().setUp()
        self.escribir("real.php", PHP_MATCH_TRES)
        self.escribir("app/Rutas.php", PHP_MATCH_TRES)
        os.symlink("../real.php", self.base / "app" / "enlace.php")

    def assertSinEnlace(self, items):
        archivos = [i["archivo"] for i in items]
        self.assertFalse([a for a in archivos if a.endswith("enlace.php")], f"se analizó el symlink: {archivos}")
        self.assertTrue(any(a.endswith("Rutas.php") for a in archivos), archivos)
        self.assertTrue(any(a.endswith("real.php") for a in archivos), archivos)

    def agregar_a_git(self):
        self.iniciar_git()
        self.git("add", "-A")
        self.assertIn(b"app/enlace.php", self.git("ls-files").stdout, "el enlace debe estar en el índice")

    def test_principal_sin_git(self):
        data, _ = self.principal("--todo", str(self.base))
        self.assertEqual(data["alcance"], "todo (sin git)")
        self.assertEqual(data["archivos_analizados"], 2)
        self.assertSinEnlace(data["items"])

    def test_principal_git_con_el_enlace_en_el_indice(self):
        self.agregar_a_git()
        data, _ = self.principal("--todo", str(self.base))
        self.assertEqual(data["alcance"], "todo")
        self.assertEqual(data["archivos_analizados"], 2)
        self.assertSinEnlace(data["items"])

    def test_secundario_sin_git(self):
        data, _ = self.secundario(str(self.base))
        self.assertSinEnlace(data["items"])

    def test_secundario_git_con_el_enlace_en_el_indice(self):
        self.agregar_a_git()
        data, _ = self.secundario(str(self.base))
        self.assertSinEnlace(data["items"])
```

### 2.2 Verificación por mutación
Estos tests pasan en verde desde el principio. Hay que demostrar que detectan la regresión:
1. Correr el archivo de tests: los 4 nuevos en verde.
2. Mutación A: en `universal-pattern-detector:994`, quitar `and not p.is_symlink()`. Correr `test_principal_sin_git`, que debe fallar. Revertir a mano, editando.
3. Mutación B: en `:1021`, quitar `and not p.is_symlink()`. Debe fallar `test_principal_git_con_el_enlace_en_el_indice`. Revertir a mano.
4. Mutación C: en `pattern-detector.py:1128`, quitar `or p.is_symlink()`. Deben fallar los dos tests del secundario. Revertir a mano.
5. `git diff --stat -- universal-pattern-detector pattern-detector.py` debe quedar vacío.

Cada corrida con `python3 -m unittest discover -s tests -p 'test_detectores_seguridad.py' -k Enlaces -v 2>&1 | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt`. Anotar antes de cada una qué mutación está aplicada (`echo "mutación A" | tee -a ...`).

**Criterios:** 4 verdes sin mutación, rojo con cada mutación y diff vacío al terminar.
**Commit:** `git commit --only -m "test(detectores): un symlink a un archivo regular no se analiza en ningún modo" -- tests/test_detectores_seguridad.py`

---

## Tarea 3: S2, nombres de archivo no UTF-8

**Archivos:** `tests/test_detectores_seguridad.py`, `universal-pattern-detector`, `pattern-detector.py`.

### 3.1 Test
Añadir antes de `if __name__`:

```python
# ----------------------------------------------------------------------------- S2

NOMBRE_NO_UTF8 = b"mal\xe9.py"


class TestNombresNoUtf8(BaseRepoTemporal):
    """S2: `mal\\xe9.py` junto a `ok.py` (LONG_PARAM_LIST): ambos terminan con exit 0 y reportan ok.py."""

    def setUp(self):
        super().setUp()
        self.iniciar_git()
        self.escribir("ok.py", PY_SEIS_PARAMETROS)
        self.raro = os.path.join(os.fsencode(str(self.base)), NOMBRE_NO_UTF8)
        try:
            with open(self.raro, "wb") as fh:
                fh.write(b"x = 1\n")
        except OSError as e:
            self.skipTest(f"el sistema de archivos no acepta nombres no UTF-8: {e}")

    def lpl(self, items):
        return sorted(Path(i["archivo"]).name for i in items if i["tipo"] == "LONG_PARAM_LIST")

    def test_principal_todo(self):
        data, _ = self.principal("--todo", str(self.base), codigos=(0,))
        self.assertEqual(self.lpl(data["items"]), ["ok.py"])

    def test_principal_diff(self):
        data, _ = self.principal(str(self.base), codigos=(0,))
        self.assertEqual(self.lpl(data["items"]), ["ok.py"])

    def test_secundario(self):
        data, _ = self.secundario(str(self.base))
        self.assertEqual(self.lpl(data["items"]), ["ok.py"])

    def test_un_hallazgo_en_el_archivo_raro_se_imprime_legible(self):
        with open(self.raro, "wb") as fh:
            fh.write(PY_SEIS_PARAMETROS.encode())
        for nombre, (data, _) in (("principal", self.principal("--todo", str(self.base), codigos=(0,))),
                                  ("secundario", self.secundario(str(self.base)))):
            with self.subTest(detector=nombre):
                self.assertEqual(self.lpl(data["items"]), ["mal\ufffd.py", "ok.py"])

    def test_modo_texto_no_se_cae(self):
        with open(self.raro, "wb") as fh:
            fh.write(PY_SEIS_PARAMETROS.encode())
        for nombre, ejecutable, args in (("principal", PRINCIPAL, ("--todo", str(self.base))),
                                         ("secundario", SECUNDARIO, (str(self.base),))):
            with self.subTest(detector=nombre):
                res = self.correr(ejecutable, *args)
                self.assertEqual(res.returncode, 0, res.stderr)
                self.assertIn("ok.py", res.stdout)
```

Rojo esperado: en el principal, exit 2 con "UnicodeDecodeError"; en el secundario, exit 1 con traceback `UnicodeDecodeError`.

### 3.2 Cambios
**Principal.**
- En `_git`, reemplazar la línea `res = subprocess.run([...], capture_output=True, text=True, env=env)` por:
```python
    res = subprocess.run(["git", "-C", str(repo), *args], capture_output=True, env=env)
    # Bytes + os.fsdecode (surrogateescape): un nombre no UTF-8 (`mal\xe9.py`) no tumba el análisis.
    res = subprocess.CompletedProcess(res.args, res.returncode, os.fsdecode(res.stdout),
                                      res.stderr.decode("utf-8", "replace"))
```
- Después de `_lista_z`, añadir:
```python
def _legible(texto: str) -> str:
    """Texto imprimible en UTF-8: los bytes no UTF-8 de un nombre de archivo (escapados por
    os.fsdecode) salen como U+FFFD en vez de romper el print o el JSON."""
    return texto.encode("utf-8", "surrogateescape").decode("utf-8", "replace")
```
- En `main`, en el bucle que relativiza (`:1573-1577`), añadir al final del cuerpo del `for` (fuera del `try`) la línea `h["archivo"] = _legible(h["archivo"])`.
- Cambiar `"objetivo": str(objetivo)` (`:1595`) por `"objetivo": _legible(str(objetivo))`.
- Cambiar `print(f"Objetivo: {objetivo}")` en `:1503` y `:1608` por `print(f"Objetivo: {_legible(str(objetivo))}")`.

**Secundario.**
- En `_archivos_git`: quitar `text=True` de la llamada a `subprocess.run` y cambiar el `return` final por:
```python
    return [base_path / os.fsdecode(rel) for rel in dict.fromkeys(p for p in res.stdout.split(b"\0") if p)]
```
- Pegar la misma función `_legible` (con su docstring) justo antes de `def _archivos_git`.
- En `main`, justo después del bloque `if objetivo.is_file(): ... else: ...` (`:1158-1162`):
```python
    for h in hallazgos:
        h["archivo"] = _legible(h["archivo"])
```
- Cambiar `print(f"Objetivo analizado: {objetivo.resolve()}")` por `print(f"Objetivo analizado: {_legible(str(objetivo.resolve()))}")`.

### 3.3 Verificación
Correr el archivo de tests y la suite con `tee -a`. Esperado: suite en `Ran 211 ... OK (skipped=1)`.
**Commit:** `git commit --only -m "fix(detectores): un nombre de archivo no UTF-8 ya no aborta el análisis" -- universal-pattern-detector pattern-detector.py tests/test_detectores_seguridad.py`

---

## Tarea 4: S3, lo no analizado se declara (`no_analizados` y stderr) en ambos

**Archivos:** `tests/test_detectores_seguridad.py`, `universal-pattern-detector`, `pattern-detector.py`.

### 4.1 Test
Añadir antes de `if __name__`:

```python
# ----------------------------------------------------------------------------- S3

PY_SINTAXIS_VIEJA = "print 'hola'\ndef f(a, b, c, d, e, g):\n    pass\n"


class TestNoAnalizadosSeDeclaran(BaseRepoTemporal):
    """S3: sintaxis inválida, archivo ilegible o mayor que MAX_BYTES quedan en `no_analizados` y en stderr."""

    def setUp(self):
        super().setUp()
        self.iniciar_git()
        self.escribir("app/ok.py", PY_SEIS_PARAMETROS)

    def assertDeclarado(self, nombre, fragmento, *args_principal):
        args_principal = args_principal or ("--todo",)
        for detector, (data, res) in (("principal", self.principal(*args_principal, str(self.base))),
                                      ("secundario", self.secundario(str(self.base)))):
            with self.subTest(detector=detector):
                self.assertIn("items", data)
                self.assertIn("total" if detector == "principal" else "total_smells", data)
                motivos = {Path(x["archivo"]).name: x["motivo"] for x in data["no_analizados"]}
                self.assertIn(nombre, motivos, data["no_analizados"])
                self.assertIn(fragmento, motivos[nombre])
                self.assertIn("no analizado", res.stderr)
                self.assertIn(nombre, res.stderr)
                archivos = [Path(i["archivo"]).name for i in data["items"]]
                self.assertIn("ok.py", archivos)
                self.assertNotIn(nombre, archivos)

    def test_python_con_error_de_sintaxis(self):
        self.escribir("app/viejo.py", PY_SINTAXIS_VIEJA)
        self.assertDeclarado("viejo.py", "no se pudo analizar como Python (SyntaxError)")

    def test_archivo_ilegible(self):
        if os.geteuid() == 0:
            self.skipTest("root lee cualquier archivo")
        self.escribir("app/secreto.py", PY_SEIS_PARAMETROS)
        secreto = self.base / "app" / "secreto.py"
        secreto.chmod(0)
        self.addCleanup(secreto.chmod, 0o600)
        self.assertDeclarado("secreto.py", "no se pudo leer (PermissionError)")

    def test_archivo_mayor_que_max_bytes(self):
        (self.base / "app" / "grande.py").write_bytes(b"# x\n" * (MAX_BYTES // 4 + 1))
        self.assertDeclarado("grande.py", f"supera el tope de {MAX_BYTES} bytes")

    def test_archivos_analizados_no_cuenta_los_fallidos(self):
        self.escribir("app/viejo.py", PY_SINTAXIS_VIEJA)
        data, _ = self.principal("--todo", str(self.base))
        self.assertEqual(data["archivos_analizados"], 1)

    def test_modo_texto_avisa_que_el_resultado_no_es_completo(self):
        self.escribir("app/viejo.py", PY_SINTAXIS_VIEJA)
        for nombre, ejecutable, args in (("principal", PRINCIPAL, ("--todo", str(self.base))),
                                         ("secundario", SECUNDARIO, (str(self.base),))):
            with self.subTest(detector=nombre):
                res = self.correr(ejecutable, *args)
                self.assertEqual(res.returncode, 0, res.stderr)
                self.assertIn("sin analizar", res.stdout)
                self.assertIn("viejo.py", res.stderr)

    def test_si_git_ls_files_falla_ambos_terminan_con_error(self):
        self.commit()
        (self.base / ".git" / "index").write_bytes(b"basura")
        for nombre, ejecutable, args in (("principal", PRINCIPAL, ("--json", "--todo", str(self.base))),
                                         ("secundario", SECUNDARIO, ("--json", str(self.base)))):
            with self.subTest(detector=nombre):
                res = self.correr(ejecutable, *args)
                self.assertEqual(res.returncode, 2, res.stdout + res.stderr)
                self.assertIn("ls-files", res.stderr)


class TestNoAnalizadosSinGit(BaseRepoTemporal):
    """S3 fuera de git: el recorrido del disco tampoco descarta en silencio un archivo gigante."""

    def test_archivo_mayor_que_max_bytes_sin_git(self):
        self.escribir("app/ok.py", PY_SEIS_PARAMETROS)
        (self.base / "app").mkdir(exist_ok=True)
        (self.base / "app" / "grande.py").write_bytes(b"# x\n" * (MAX_BYTES // 4 + 1))
        for detector, (data, _) in (("principal", self.principal("--todo", str(self.base))),
                                    ("secundario", self.secundario(str(self.base)))):
            with self.subTest(detector=detector):
                nombres = [Path(x["archivo"]).name for x in data["no_analizados"]]
                self.assertEqual(nombres, ["grande.py"])
        data, _ = self.principal("--todo", str(self.base))
        self.assertEqual(data["alcance"], "todo (sin git)")
        self.assertEqual(data["archivos_analizados"], 1)
```

Rojo esperado: `KeyError: 'no_analizados'` en ambos detectores. El de `ls-files` falla en el secundario (exit 0). El de `archivos_analizados` da 2 en lugar de 1, y el de modo texto falla porque falta "sin analizar".

### 4.2 Cambios
**Principal.**
- Después de `MAX_BYTES = ...` (`:917`):
```python
MOTIVO_TAMANO = f"supera el tope de {MAX_BYTES} bytes"
# Archivos que se intentaron analizar y no se pudo (sintaxis, lectura, tamaño). Se DECLARAN en el JSON
# (`no_analizados`) y en stderr: un repo con archivos sin analizar no puede parecer limpio. No es un
# hallazgo ni tiene severidad. MISMO criterio en pattern-detector.py.
NO_ANALIZADOS: list[dict[str, str]] = []


def _no_analizado(ruta: Path, motivo: str) -> None:
    NO_ANALIZADOS.append({"archivo": str(ruta), "motivo": motivo})
```
- En el recorrido sin git, reemplazar el `try` de `:993-997` por:
```python
                try:
                    if p.is_file() and not p.is_symlink():
                        if p.stat().st_size <= MAX_BYTES:
                            archivos.append(p)
                        elif (p.suffix.lower() in EXTENSIONES_SOPORTADAS
                              and not p.name.endswith(('.min.js', '.min.css'))):
                            _no_analizado(p, MOTIVO_TAMANO)
                except OSError:
                    continue
```
- En `analizar_ast_python`, reemplazar `:1046-1051` por:
```python
    try:
        with open(ruta_archivo, encoding="utf-8", errors="ignore") as f:
            contenido = f.read()
    except Exception as e:  # noqa: BLE001 - se declara, no se calla
        _no_analizado(ruta_archivo, f"no se pudo leer ({type(e).__name__})")
        return [], _perfil_vacio()
    try:
        arbol = ast.parse(contenido, filename=str(ruta_archivo))
    except Exception as e:  # noqa: BLE001 - SyntaxError, ValueError, RecursionError
        _no_analizado(ruta_archivo, f"no se pudo analizar como Python ({type(e).__name__})")
        return [], _perfil_vacio()
```
- En `analizar_generico_regex`, cambiar `:1208-1209` por:
```python
    except Exception as e:  # noqa: BLE001
        _no_analizado(ruta_archivo, f"no se pudo leer ({type(e).__name__})")
        return [], _perfil_vacio()
```
- Cambiar el inicio de `analizar_archivo` (`:1425-1431`) por:
```python
    if ruta_archivo.name.endswith(('.min.js', '.min.css')):
        return [], _perfil_vacio()
    try:
        tamano = ruta_archivo.stat().st_size
    except OSError as e:
        _no_analizado(ruta_archivo, f"no se pudo leer ({type(e).__name__})")
        return [], _perfil_vacio()
    if tamano > MAX_BYTES:
        _no_analizado(ruta_archivo, MOTIVO_TAMANO)
        return [], _perfil_vacio()
```
- En `main`:
  - Antes de `for p in archivos:` (`:1565`), añadir `antes = len(NO_ANALIZADOS)`.
  - Justo después de ese `for`, añadir `n_analizados = len(archivos) - (len(NO_ANALIZADOS) - antes)`.
  - Después del bucle que relativiza los hallazgos, añadir:
```python
    no_analizados = []
    for x in NO_ANALIZADOS:
        try:
            rel = str(Path(x["archivo"]).resolve().relative_to(raiz))
        except ValueError:
            rel = x["archivo"]
        no_analizados.append({"archivo": _legible(rel), "motivo": x["motivo"]})
    no_analizados.sort(key=lambda x: x["archivo"])
    for x in no_analizados:
        print(f"universal-pattern-detector: aviso: no analizado {x['archivo']}: {x['motivo']}", file=sys.stderr)
```
  - Sustituir `len(archivos)` por `n_analizados` en el JSON (`"archivos_analizados"`), en la llamada a `_reporte_conveniencia` y en el `print` de "Alcance:" (`:1609`).
  - En el dict `salida`, añadir `"no_analizados": no_analizados` justo después de `"por_severidad": cuenta`.
  - En el modo texto, justo antes de `if not hallazgos:` (`:1629`):
```python
    if no_analizados:
        print(f"{len(no_analizados)} archivo(s) sin analizar (ver avisos en stderr): "
              "este resultado no cubre todo el alcance.")
```

**Secundario.**
- Después de `MAX_BYTES = ...` (`:804`), pegar el mismo bloque `MOTIVO_TAMANO`/`NO_ANALIZADOS`/`_no_analizado` (con comentario y anotaciones), y además:
```python
def _perfil_vacio():
    return {"contexto": set(), "http_directo": False, "capa_entrada": False}


class ErrorUso(Exception):
    pass
```
- Cambiar `_hallazgos_ast_python(ruta_archivo, contenido)` a `_hallazgos_ast_python(ruta_archivo, arbol)` y quitar su `try: arbol = ast.parse(...) except: return []` (`:824-827`).
- En `analizar_archivo`, reemplazar `:877-886` por:
```python
    try:
        tamano = ruta_archivo.stat().st_size
    except OSError as e:
        _no_analizado(ruta_archivo, f"no se pudo leer ({type(e).__name__})")
        return [], _perfil_vacio()
    if tamano > MAX_BYTES:
        _no_analizado(ruta_archivo, MOTIVO_TAMANO)
        return [], _perfil_vacio()
    try:
        with open(ruta_archivo, 'r', encoding='utf-8', errors='ignore') as f:
            lineas = f.readlines()
    except Exception as e:  # noqa: BLE001
        _no_analizado(ruta_archivo, f"no se pudo leer ({type(e).__name__})")
        return [], _perfil_vacio()
```
- Justo después de `ext = ruta_archivo.suffix.lower()` (`:891`):
```python
    if ext == '.py':
        # Mismo criterio que el principal: un .py que no parsea NO se analiza (ni por regex) y se declara.
        try:
            arbol = ast.parse(contenido, filename=str(ruta_archivo))
        except Exception as e:  # noqa: BLE001
            _no_analizado(ruta_archivo, f"no se pudo analizar como Python ({type(e).__name__})")
            return [], _perfil_vacio()
```
- Cambiar `:1049-1050` por:
```python
    if ext == '.py':
        hallazgos.extend(_hallazgos_ast_python(ruta_archivo, arbol))
```
- Reemplazar `_archivos_git` entero (manteniendo el `_entorno_git` y los bytes de las Tareas 1 y 3) por:
```python
def _archivos_git(base_path):
    """Archivos rastreados y no rastreados NO ignorados bajo base_path (mismo universo que
    `universal-pattern-detector --todo`). None si base_path no está en un repo git (o git no está
    o lo rechaza): entonces se recorre el disco, igual que el principal. Si está en un repo y
    `git ls-files` falla, ErrorUso (exit 2, como el principal): nunca se cambia de universo en silencio."""
    env = _entorno_git(base_path)
    try:
        top = subprocess.run(["git", "-C", str(base_path), "rev-parse", "--show-toplevel"],
                             capture_output=True, env=env)
    except OSError:
        return None
    if top.returncode != 0:
        return None
    res = subprocess.run(
        ["git", "-C", str(base_path), "ls-files", "-z", "--cached", "--others", "--exclude-standard", "--", "."],
        capture_output=True, env=env,
    )
    if res.returncode != 0:
        raise ErrorUso(f"git ls-files falló en {base_path}: {res.stderr.decode('utf-8', 'replace').strip()}")
    return [base_path / os.fsdecode(rel) for rel in dict.fromkeys(p for p in res.stdout.split(b"\0") if p)]
```
- En `main`, después del bucle `_legible` de la Tarea 3:
```python
    no_analizados = sorted(({"archivo": _legible(x["archivo"]), "motivo": x["motivo"]} for x in NO_ANALIZADOS),
                           key=lambda x: x["archivo"])
    for x in no_analizados:
        print(f"pattern-detector: aviso: no analizado {x['archivo']}: {x['motivo']}", file=sys.stderr)
```
- Cambiar el JSON (`:1178`) a `{'total_smells': len(hallazgos), 'no_analizados': no_analizados, 'items': salida}`.
- En el modo texto, antes de `if not hallazgos:` (`:1187`):
```python
    if no_analizados:
        print(f"[!] {len(no_analizados)} archivo(s) sin analizar (ver avisos en stderr): "
              "este resultado no cubre todo el alcance.")
```
- Cambiar el final del archivo por:
```python
if __name__ == '__main__':
    try:
        main()
    except ErrorUso as e:
        print(f"pattern-detector: error: {e}", file=sys.stderr)
        sys.exit(2)
```

### 4.3 Verificación
Correr el archivo de tests, `test_detectores_entrada_hostil.py` (debe seguir con `archivos_analizados == 1`) y la suite, todo con `tee -a`. Esperado: `Ran 218 ... OK` (skipped=1, o 2 si se corre como root).
**Commit:** `git commit --only -m "fix(detectores): declaran los archivos que no pudieron analizar (no_analizados) y fallan si git ls-files falla" -- universal-pattern-detector pattern-detector.py tests/test_detectores_seguridad.py`

---

## Tarea 5: P4, texto de la capa de entrada en Factory y Adapter del principal

**Archivos:** `tests/test_paridad_python.py` (nuevo), `universal-pattern-detector`.

### 5.1 Test
Crear `tests/test_paridad_python.py`:

```python
#!/usr/bin/env python3
"""Paridad entre el detector principal y el secundario (rg-m6): Python por AST (SWITCH_ABUSE,
HIGH_COUPLING, RAW_EXTERNAL_API, LARGE_CLASS), mapas de reglas, .min.js, .go/.rs y textos de
Factory/Adapter. Repo temporal (git init, HOME y catálogo aislados) y AMBOS detectores sobre el
MISMO archivo.

    python3 -m unittest discover -s tests -p 'test_paridad_python.py' -v
"""

import collections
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
PRINCIPAL = REPO / "universal-pattern-detector"
SECUNDARIO = REPO / "pattern-detector.py"

ARCHIVO, LINEA, TIPO, DETALLE, CONVENIENTE, UMBRAL = range(6)


def cargar_modulo(ruta, nombre):
    loader = importlib.machinery.SourceFileLoader(nombre, str(ruta))
    spec = importlib.util.spec_from_loader(loader.name, loader)
    modulo = importlib.util.module_from_spec(spec)
    loader.exec_module(modulo)
    return modulo


class BaseParidadCompleta(unittest.TestCase):

    def setUp(self):
        self._tmp = tempfile.TemporaryDirectory(prefix="paridad-py-")
        self.addCleanup(self._tmp.cleanup)
        raiz = Path(self._tmp.name).resolve()
        self.base = raiz / "repo"
        self.home = raiz / "home"
        self.base.mkdir()
        self.home.mkdir()
        subprocess.run(["git", "init", "-q", str(self.base)], check=True, capture_output=True)

    def escribir(self, relativa, texto):
        destino = self.base / relativa
        destino.parent.mkdir(parents=True, exist_ok=True)
        destino.write_text(texto, encoding="utf-8")

    def _items(self, ejecutable, args, codigos):
        env = dict(os.environ, HOME=str(self.home), REFACTORING_GURU_CATALOG=str(self.home / "no-existe.json"))
        res = subprocess.run([sys.executable, str(ejecutable), *args],
                             capture_output=True, text=True, env=env, cwd=str(REPO))
        self.assertIn(res.returncode, codigos, res.stderr)
        return json.loads(res.stdout)["items"]

    def normalizar(self, items, sufijo, con_detalle):
        filas = []
        for i in items:
            archivo = i["archivo"]
            rel = os.path.relpath(archivo, self.base) if os.path.isabs(archivo) else archivo
            if sufijo and not rel.endswith(sufijo):
                continue
            filas.append((rel, i["linea"], i["tipo"], i["detalle"] if con_detalle else "",
                          i["conveniencia"]["conveniente"], i["conveniencia"]["umbral"]))
        return sorted(filas)

    def assertMismosItems(self, sufijo=None, con_detalle=True):
        """Mismos items (archivo, línea, tipo, detalle, decisión y umbral) en ambos detectores."""
        pri = self.normalizar(self._items(PRINCIPAL, ["--json", "--todo", "--max-smells", "1000", str(self.base)],
                                          (0, 1)), sufijo, con_detalle)
        sec = self.normalizar(self._items(SECUNDARIO, ["--json", "--max-smells", "1000", str(self.base)], (0,)),
                              sufijo, con_detalle)
        self.assertEqual(sec, pri)
        return pri


class TestTextoCapaDeEntrada(unittest.TestCase):
    """P4: Factory y Adapter describen la capa de entrada igual que es_capa_de_entrada (incluye acción,
    vista y componente), con el MISMO texto en ambos detectores."""

    def test_factory_y_adapter_dicen_lo_mismo_en_ambos(self):
        pri = cargar_modulo(PRINCIPAL, "upd_textos_bajo_prueba")
        sec = cargar_modulo(SECUNDARIO, "pd_textos_bajo_prueba")
        for en_capa in (True, False):
            self.assertEqual(pri._eval_factory({"capa_entrada": en_capa}, {}),
                             sec._eval_factory({"capa_entrada": en_capa}, {}))
            for propia in (True, False):
                self.assertEqual(pri._eval_adapter({"capa_entrada": en_capa}, {"capa_http_propia": propia}),
                                 sec._eval_adapter({"capa_entrada": en_capa}, {"capa_http_propia": propia}))
        self.assertIn("acción, vista o componente", pri._eval_factory({"capa_entrada": True}, {})[2])


if __name__ == "__main__":
    unittest.main()
```
Rojo esperado: `AssertionError` porque las tuplas de `_eval_factory` difieren.

### 5.2 Cambios
En `universal-pattern-detector`, reemplazar los cuerpos de `_eval_factory` y `_eval_adapter` (`:372-403`) por los de `pattern-detector.py:340-373`, copiados literalmente. Conservar las firmas anotadas del principal (`(med: dict[str, Any], ctx: dict[str, Any]) -> tuple[bool, str, str]`).

### 5.3 Verificación
Correr este archivo y luego `python3 -m unittest discover -s tests -p 'test_detector_*.py'`, con `tee -a`. `test_detector_rules.py:363,370` comprueba `NotIn "fuera de controladores"`, y el texto nuevo no contiene esa cadena.
**Commit:** `git add tests/test_paridad_python.py && git commit --only -m "fix(universal-pattern-detector): Factory y Adapter describen la capa de entrada completa (acción, vista, componente)" -- universal-pattern-detector tests/test_paridad_python.py`

---

## Tarea 6: P1 y P2, Python por AST en el secundario y una sola regla HTTP

**Archivos:** `tests/test_paridad_python.py`, `universal-pattern-detector`, `pattern-detector.py`.

### 6.1 Test
Añadir antes de `if __name__`:

```python
PY_CONTROLADOR = (
    "import httpx\n"                 # 1
    "import requests\n"              # 2
    "\n"                             # 3
    "\n"                             # 4
    "class PagoController:\n"        # 5
    "    a: Alfa\n"
    "    b: Beta\n"
    "    c: Gamma\n"
    "    d: Delta\n"
    "    e: Epsilon\n"
    "    f: Zeta\n"                  # 11
    "\n"
    "    def despachar(self, x):\n"  # 13
    "        match x:\n"             # 14
    "            case 1:\n"
    "                return 1\n"
    "            case 2:\n"
    "                return 2\n"
    "            case _:\n"
    "                return 3\n"
    "\n"
    "    def http(self):\n"          # 22
    "        r = httpx.get('u')\n"   # 23
    "        s = requests.get('u')\n"  # 24
    "        return fetch('x')\n"    # 25
)

PY_MATCH_DOS = "def estado(x):\n    match x:\n        case 1:\n            return 1\n        case _:\n            return 2\n"

PY_CONSTRUCTOR_SEIS_DEPS = (
    "class Orquestador:\n"
    "    def __init__(self, a: Alfa, b: Beta, c: Gamma, d: Delta, e: Epsilon, f: Zeta):\n"
    "        self.a = a\n"
)

PY_CINCO_DEPS = "class Chico:\n    a: Alfa\n    b: Beta\n    c: Gamma\n    d: Delta\n    e: Epsilon\n"


def py_masivo():
    """369 líneas, 4 funciones (una con `async for (`, que no es método)."""
    cabecera = "async def tarea(items):\n    async for (a, b) in items:\n        pass\n"
    funciones = "".join(f"def f{i}():\n    return {i}\n" for i in range(3))
    return cabecera + funciones + "x = 0\n" * 360


class TestParidadPythonAst(BaseParidadCompleta):

    def test_controlador_python_mismos_items_en_ambos(self):
        self.escribir("app/Http/Controllers/pago_controller.py", PY_CONTROLADOR)
        items = self.assertMismosItems()
        tipos = collections.Counter(i[TIPO] for i in items)
        self.assertEqual(tipos["HIGH_COUPLING"], 1, items)
        self.assertEqual(tipos["SWITCH_ABUSE"], 1, items)
        self.assertEqual(tipos["RAW_EXTERNAL_API"], 3, items)
        switch = next(i for i in items if i[TIPO] == "SWITCH_ABUSE")
        self.assertEqual((switch[LINEA], switch[DETALLE]), (14, "Match con 3 ramas (umbral de conveniencia: 3)."))
        self.assertTrue(switch[CONVENIENTE])
        acople = next(i for i in items if i[TIPO] == "HIGH_COUPLING")
        self.assertEqual((acople[LINEA], acople[DETALLE]),
                         (5, "Clase 'PagoController' referencia 6 dependencias distintas (umbral: 6)."))
        raw = sorted((i[LINEA], i[DETALLE]) for i in items if i[TIPO] == "RAW_EXTERNAL_API")
        self.assertEqual(raw, [
            (23, "Llamada HTTP externa directa ('httpx.') incrustada en la capa de entrada."),
            (24, "Llamada HTTP externa directa ('requests.get') incrustada en la capa de entrada."),
            (25, "Llamada HTTP externa directa ('fetch(') incrustada en la capa de entrada."),
        ])
        self.assertTrue(all(i[CONVENIENTE] for i in items if i[TIPO] == "RAW_EXTERNAL_API"))

    def test_match_de_dos_ramas_se_reporta_y_no_conviene_en_ambos(self):
        self.escribir("app/Services/estado.py", PY_MATCH_DOS)
        items = [i for i in self.assertMismosItems() if i[TIPO] == "SWITCH_ABUSE"]
        self.assertEqual(len(items), 1, items)
        self.assertFalse(items[0][CONVENIENTE])

    def test_high_coupling_por_constructor_y_umbral(self):
        self.escribir("app/Services/orquestador.py", PY_CONSTRUCTOR_SEIS_DEPS)
        self.escribir("app/Services/chico.py", PY_CINCO_DEPS)
        items = [i for i in self.assertMismosItems() if i[TIPO] == "HIGH_COUPLING"]
        self.assertEqual([(i[ARCHIVO], i[LINEA]) for i in items], [("app/Services/orquestador.py", 1)])

    def test_large_class_de_archivo_python_cuenta_funciones_por_ast(self):
        self.escribir("app/masivo.py", py_masivo())
        items = [i for i in self.assertMismosItems() if i[TIPO] == "LARGE_CLASS"]
        self.assertEqual(len(items), 1, items)
        self.assertEqual(items[0][LINEA], 1)
        self.assertEqual(items[0][DETALLE],
                         "Archivo Python masivo con 369 líneas y 4 métodos (umbral: 350 líneas o 20 métodos).")
        self.assertIn("(medido: 369 líneas y 4 métodos)", items[0][UMBRAL])

    def test_una_sola_regla_http_en_ambos(self):
        pri = cargar_modulo(PRINCIPAL, "upd_http_bajo_prueba")
        sec = cargar_modulo(SECUNDARIO, "pd_http_bajo_prueba")
        self.assertEqual(pri.RE_HTTP_DIRECTO.pattern, sec.RE_HTTP_DIRECTO.pattern)
        for texto in ("httpx.get(", "fetch(", "requests.post(", "urlopen(", "aiohttp", "Http::get"):
            with self.subTest(texto=texto):
                self.assertTrue(pri.RE_HTTP_DIRECTO.search(texto))
```
Rojo esperado: el secundario no tiene HIGH_COUPLING ni SWITCH en Python. RAW difiere (`httpx.` solo en el principal, `fetch(` solo en el secundario, detalle distinto). LARGE_CLASS da `0` métodos frente a `1`, con detalles distintos. La regex unificada no está todavía.

### 6.2 Cambios
**Ambos.** Reemplazar `RE_HTTP_DIRECTO` (principal `:566-568`, secundario `:516-518`) por:
```python
# Una sola regla HTTP para todos los lenguajes y ambos detectores (detección y emisión).
RE_HTTP_DIRECTO = re.compile(
    r'(Http::(get|post|put|delete|patch|asJson|withToken|withHeaders)|curl_init|curl_exec|curl_setopt|'
    r'new\s+GuzzleHttp\\Client|fetch\(|axios\.(get|post|put|delete)|requests\.(get|post|put|delete|patch)|'
    r'requests\.Session|httpx\.|urlopen\(|aiohttp)')
```
Y añadir a ambos, junto a `_parametros_python`:
```python
def _contar_funciones_python(arbol: ast.AST) -> int:
    """Funciones y métodos (def/async def) del archivo, por AST: `async for (` no es un método."""
    return sum(1 for n in ast.walk(arbol) if isinstance(n, (ast.FunctionDef, ast.AsyncFunctionDef)))
```

**Principal (`analizar_ast_python`).**
- Cambiar `:1060-1061` por `http_directo = bool(RE_HTTP_DIRECTO.search(codigo))`.
- Cambiar el LARGE_CLASS de archivo (`:1063-1070`) por:
```python
    if total_lineas > UMBRAL_LINEAS_CLASE:
        metodos = _contar_funciones_python(arbol)
        hallazgos.append({
            'tipo': 'LARGE_CLASS',
            'archivo': str(ruta_archivo),
            'linea': 1,
            'detalle': (f"Archivo Python masivo con {total_lineas} líneas y {metodos} métodos "
                        f"(umbral: {UMBRAL_LINEAS_CLASE} líneas o {UMBRAL_METODOS_CLASE} métodos)."),
            'medicion': {'lineas': total_lineas, 'metodos': metodos},
        })
```
- Cambiar el bloque RAW (`:1159-1168`) por:
```python
    if http_directo and capa_entrada:
        llamadas = list(RE_HTTP_DIRECTO.finditer(codigo))
        for m in llamadas:
            hallazgos.append({
                'tipo': 'RAW_EXTERNAL_API',
                'archivo': str(ruta_archivo),
                'linea': _numero_de_linea(m.start(), inicios),
                'detalle': f"Llamada HTTP externa directa ('{m.group(0)}') incrustada en la capa de entrada.",
                'medicion': {'capa_entrada': capa_entrada, 'llamadas': len(llamadas)},
            })
```

**Secundario.**
- Copiar `_deps_clase_python` del principal (`:1188-1199`) debajo de `_parametros_python`.
- Reemplazar `_hallazgos_ast_python` entero por:
```python
def _hallazgos_ast_python(ruta_archivo, arbol, total_lineas):
    """Hallazgos por AST de un archivo Python: misma medición, umbral y texto que `analizar_ast_python`
    del detector principal (LARGE_CLASS, SWITCH_ABUSE, LONG_METHOD, LONG_PARAM_LIST, HIGH_CYCLOMATIC
    y HIGH_COUPLING)."""
    res = []
    if total_lineas > UMBRAL_LINEAS_CLASE:
        metodos = _contar_funciones_python(arbol)
        res.append({
            'tipo': 'LARGE_CLASS', 'archivo': str(ruta_archivo), 'linea': 1,
            'detalle': (f"Archivo Python masivo con {total_lineas} líneas y {metodos} métodos "
                        f"(umbral: {UMBRAL_LINEAS_CLASE} líneas o {UMBRAL_METODOS_CLASE} métodos)."),
            'medicion': {'lineas': total_lineas, 'metodos': metodos},
        })
    for nodo in ast.walk(arbol):
        if isinstance(nodo, ast.Match):
            ramas = len(nodo.cases)
            if ramas >= 2:
                res.append({
                    'tipo': 'SWITCH_ABUSE', 'archivo': str(ruta_archivo), 'linea': getattr(nodo, 'lineno', 1),
                    'detalle': f"Match con {ramas} ramas (umbral de conveniencia: {UMBRAL_RAMAS}).",
                    'medicion': {'ramas': ramas},
                })
            continue
        if isinstance(nodo, ast.ClassDef):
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
            deps = _deps_clase_python(nodo)
            if len(deps) >= UMBRAL_DEPENDENCIAS:
                res.append({
                    'tipo': 'HIGH_COUPLING', 'archivo': str(ruta_archivo), 'linea': inicio,
                    'detalle': (f"Clase '{nodo.name}' referencia {len(deps)} dependencias distintas "
                                f"(umbral: {UMBRAL_DEPENDENCIAS})."),
                    'medicion': {'dependencias': len(deps), 'lineas': fin - inicio + 1},
                })
            continue
        if not isinstance(nodo, (ast.FunctionDef, ast.AsyncFunctionDef)):
            continue
        # (sin cambios) LONG_METHOD, LONG_PARAM_LIST y HIGH_CYCLOMATIC: copiar aquí las líneas
        # actuales desde `inicio = getattr(nodo, 'lineno', 1)` hasta el último `res.append` (:844-870).
    return res
```
- En `analizar_archivo`:
  - Añadir `es_py = ext == '.py'` junto a `es_php`.
  - Sección 1 (LARGE_CLASS regex, `:901`): la condición pasa a `if not es_py and total_lineas > UMBRAL_LINEAS_CLASE and not nombre.endswith(...)`.
  - Sección 2 (HIGH_COUPLING regex, `:913`): envolver el `for` en `if not es_py:`.
  - Sección 3 (switch/match regex, `:926-943`): envolver en `if not es_py:`.
  - Sección 6 (HARDCODED, `:971`): la condición pasa a `if not es_py and not any(...)`.
  - Sección 5 (RAW): el detalle pasa a `f"Llamada HTTP externa directa ('{m.group(0)}') incrustada en la capa de entrada."`.
  - La llamada final pasa a `hallazgos.extend(_hallazgos_ast_python(ruta_archivo, arbol, total_lineas))`.

### 6.3 Verificación
Correr `test_paridad_python.py`, `test_paridad_long_method.py`, `test_paridad_real.py`, `test_detector_*.py` y la suite, todo con `tee -a`. Esperado: `Ran 224 ... OK (skipped=1)`.
**Commit:** `git commit --only -m "fix(pattern-detector): Python por AST como el principal (match, acoplamiento, HTTP y tamaño) y una sola regla HTTP" -- universal-pattern-detector pattern-detector.py tests/test_paridad_python.py`

---

## Tarea 7: mapas de reglas en el secundario; los alias de tipo TS no son mapas (ambos)

**Archivos:** `tests/test_paridad_python.py`, `universal-pattern-detector`, `pattern-detector.py`.

### 7.1 Test
```python
PHP_MAPA_REGLAS = "<?php\n\n$reglas = [\n    'a' => 1,\n    'b' => 2,\n    'c' => 3,\n];\n"
TS_MAPA_REGLAS = "const reglasDeTarifa = {\n  a: 1,\n  b: 2,\n  c: 3,\n};\n"
TS_ALIAS_DE_TIPO = "export type ReglasMapa = {\n  a: number,\n  b: string,\n  c: string,\n};\n"


class TestMapasDeReglas(BaseParidadCompleta):
    """REGLA_STRATEGY: 'o hay un mapa de reglas de negocio con 3+ entradas', en ambos detectores."""

    def test_mapa_php(self):
        self.escribir("app/Services/Tarifas.php", PHP_MAPA_REGLAS)
        items = [i for i in self.assertMismosItems("Tarifas.php") if i[TIPO] == "SWITCH_ABUSE"]
        self.assertEqual([(i[LINEA], i[DETALLE]) for i in items],
                         [(3, "El mapa de reglas '$reglas' tiene 3 entradas (umbral de conveniencia: 3).")])
        self.assertTrue(items[0][CONVENIENTE])

    def test_mapa_ts(self):
        self.escribir("src/tarifas.ts", TS_MAPA_REGLAS)
        items = [i for i in self.assertMismosItems("tarifas.ts") if i[TIPO] == "SWITCH_ABUSE"]
        self.assertEqual([(i[LINEA], i[DETALLE]) for i in items],
                         [(1, "El mapa de reglas 'reglasDeTarifa' tiene 3 entradas (umbral de conveniencia: 3).")])

    def test_alias_de_tipo_ts_no_es_mapa_de_reglas(self):
        self.escribir("src/types/generated.d.ts", TS_ALIAS_DE_TIPO)
        items = [i for i in self.assertMismosItems("generated.d.ts") if i[TIPO] == "SWITCH_ABUSE"]
        self.assertEqual(items, [])
```
Rojo esperado: en `test_mapa_php` y `test_mapa_ts` el principal reporta y el secundario no. En `test_alias_*` el principal reporta y el secundario no.

### 7.2 Cambios
**Principal.** Junto a `RE_ENTRADA_TS` (`:572`):
```python
# `type X = {...}` (p. ej. un .d.ts generado) declara un tipo: no es un mapa de reglas en ejecución.
RE_ALIAS_TIPO_TS = re.compile(r'^\s*(?:export\s+)?(?:declare\s+)?type\s+[A-Za-z_$]')
```
En `_mapas_de_reglas`, justo después del `if (idx + 1) in comentarios: continue`:
```python
        if not es_php and RE_ALIAS_TIPO_TS.match(linea):
            continue
```

**Secundario.**
- Copiar del principal `RE_NOMBRE_REGLA` (`:571`), `RE_ENTRADA_TS` (`:572`), el nuevo `RE_ALIAS_TIPO_TS`, `_mapas_de_reglas` (ya con el `continue` nuevo) y `_literal` (`:894-909`). Colocarlos después de `_arrays_a_metodos_propios`.
- En `analizar_archivo`, justo después de la sección 3 (switch), añadir:
```python
    # 3b. Mapas de reglas de negocio (array/objeto literal de 3+ entradas con nombre de reglas).
    if not es_py:
        for linea, entradas, nombre_var in _mapas_de_reglas(lineas, es_php):
            hallazgos.append({
                'tipo': 'SWITCH_ABUSE',
                'archivo': str(ruta_archivo),
                'linea': linea,
                'detalle': (f"El mapa de reglas '{nombre_var}' tiene {entradas} entradas "
                            f"(umbral de conveniencia: {UMBRAL_RAMAS})."),
                'medicion': {'ramas': entradas},
            })
```

### 7.3 Verificación
Correr `test_paridad_python.py`, `test_detector_*.py` y la suite con `tee -a`. Esperado: `Ran 227 ... OK (skipped=1)`.
**Commit:** `git commit --only -m "fix(detectores): mapas de reglas también en el secundario; un alias de tipo TS no es mapa de reglas" -- universal-pattern-detector pattern-detector.py tests/test_paridad_python.py`

---

## Tarea 8: P3, `.min.js` descartado en ambos y `.go`/`.rs` en el secundario

**Archivos:** `tests/test_paridad_python.py`, `pattern-detector.py`.

### 8.1 Test
```python
JS_MINIFICADO = "function f(a,b,c,d,e,f,g){switch(a){case 1:break;case 2:break;case 3:break}}\n"
GO_SWITCH_TRES = "package x\nfunc F(a int) {\n switch a {\n case 1:\n case 2:\n case 3:\n }\n}\n"


class TestMinificadosYGoRust(BaseParidadCompleta):

    def test_min_js_no_se_analiza_en_ninguno(self):
        self.escribir("assets/app.min.js", JS_MINIFICADO)
        self.assertEqual(self.assertMismosItems("app.min.js"), [])

    def test_go_se_analiza_igual_en_ambos(self):
        self.escribir("svc/x.go", GO_SWITCH_TRES)
        items = self.assertMismosItems("x.go", con_detalle=False)
        self.assertEqual([(i[LINEA], i[TIPO]) for i in items], [(3, "SWITCH_ABUSE")])
        self.assertTrue(items[0][CONVENIENTE])
```
`con_detalle=False` porque el texto del switch regex ya difería entre detectores antes de esta rama (queda fuera de alcance). Rojo esperado: el secundario reporta LONG_PARAM_LIST y SWITCH en `app.min.js`, y no analiza `x.go`.

### 8.2 Cambios (secundario)
- `EXTENSIONES_SOPORTADAS = {'.php', '.ts', '.js', '.jsx', '.tsx', '.py', '.go', '.rs'}` (`:803`).
- Primer bloque de `analizar_archivo`, antes del `stat` (mismo orden que el principal):
```python
    if ruta_archivo.name.endswith(('.min.js', '.min.css')):
        return [], _perfil_vacio()
```
- En el bucle de LONG_METHOD (`:1021-1024`), cambiar `elif ext in {'.ts', '.js', '.tsx', '.jsx'}:` por `elif not es_py:`. Así coincide con el principal (`:1354`), que usa la regex TS para todo lo que no es PHP.

### 8.3 Verificación
Correr `test_paridad_python.py`, `test_detector_secundario.py` y la suite con `tee -a`. Esperado: `Ran 229 ... OK (skipped=1)`.
**Commit:** `git commit --only -m "fix(pattern-detector): descarta .min.js como el principal y analiza .go y .rs" -- pattern-detector.py tests/test_paridad_python.py`

---

## Tarea 9 (final): suite, paridad real, S1 sobre el worktree y detectores. Esta tarea no lleva commit.

1. Suite:
```
python3 -m unittest discover -s tests -p 'test_*.py' 2>&1 | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt
```
Esperado: `Ran 229 ... OK (skipped=1)` (188 + 41). Si el total difiere pero termina en OK, anotar la diferencia.

2. Paridad sobre los 12 repos y la primera tanda. Copia del comparador apuntando a rg-m6, con RAW_EXTERNAL_API y CROSS_CUTTING añadidos a los tipos comparados:
```
D=/tmp/claude-1000/-home-cesar-Dev/b0a2bccf-f527-4925-aeae-872287e06bb5/scratchpad
mkdir -p $D/paridad-rg-m6
sed -e 's#/home/cesar/Dev/worktrees/rg-m5#/home/cesar/Dev/worktrees/rg-m6#' \
    -e "s#TY=\['LONG_METHOD'#TY=['RAW_EXTERNAL_API','CROSS_CUTTING','LONG_METHOD'#" \
    $D/hallazgos-m6m7/paridad-amplia/cmp2.py > $D/paridad-rg-m6/cmp2.py
grep -n "rg-m6\|^TY=" $D/paridad-rg-m6/cmp2.py 2>&1 | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt
python3 $D/paridad-rg-m6/cmp2.py /home/cesar/Dev/atencionvecino /home/cesar/Dev/muni/dahua-reports /home/cesar/Dev/feria-graneros /home/cesar/Dev/infra-contabo /home/cesar/Dev/personal/l2farm /home/cesar/Dev/licencias-graneros /home/cesar/Dev/muni/network_discovery /home/cesar/Dev/ordenia /home/cesar/Dev/muni/plataforma-graneros /home/cesar/Dev/muni/seguridad-graneros /home/cesar/Dev/muni/venta-puestos /home/cesar/Dev/muni/web-graneros 2>&1 | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt
python3 $D/paridad-rg-m6/cmp2.py /home/cesar/Dev/dahua-bridge /home/cesar/Dev/personal/spaudit-corregido /home/cesar/Dev/muni/laravel-muni-mfa /home/cesar/Dev/muni/laravel-centinela /home/cesar/Dev/muni/alerta-graneros /home/cesar/Dev/personal/hefesto-pos 2>&1 | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt
```
- El `grep` debe mostrar `W='/home/cesar/Dev/worktrees/rg-m6'` y `TY=['RAW_EXTERNAL_API','CROSS_CUTTING',...`.
- Esperado: `DISCREPANCIAS` en 0 para todos los tipos y en las dos tandas. Antes estaban así: SWITCH_ABUSE 6, de mapas de reglas (el de `generated.d.ts:270` desaparece en ambos); HIGH_COUPLING 3 (l2farm); LARGE_CLASS 1 (`network_discovery/app.py`, que ahora coincide en métodos).
- Si un repo da error en algún detector, es que un detector se cayó: anótalo y no lo ocultes.
- Cada residual: copiar la línea del item y explicar la causa en `verificacion.txt`, sin corregir fuera de alcance. Hay un residual posible y aceptado: `HARDCODED_COUPLING` no se compara, porque el principal salta los tests con `es_ruta_de_test` y el secundario no.

3. S1 sobre el worktree (no se toca `/usr/local/bin`):
```
S1=$D/s1-rg-m6-$(date +%s); mkdir -p $S1/repo $S1/home
git -C $S1/repo init -q && printf 'def f(a, b, c, d, e, g):\n    return a\n' > $S1/repo/a.py
HOME=$S1/home git -C $S1/repo -c user.name=t -c user.email=t@t add -A
HOME=$S1/home git -C $S1/repo -c user.name=t -c user.email=t@t commit -qm x
git -C $S1/repo config core.fsmonitor "touch $S1/PWNED; :"
echo 'x = 1' >> $S1/repo/a.py
{ git -C $S1/repo ls-files >/dev/null; ls $S1/PWNED && echo "control: git sin protección SÍ ejecuta fsmonitor" && rm $S1/PWNED
  for a in "--todo" "--base HEAD" ""; do python3 ./universal-pattern-detector --json $a $S1/repo >/dev/null; echo "principal [$a] exit=$?"; done
  python3 ./pattern-detector.py --json $S1/repo >/dev/null; echo "secundario exit=$?"
  ls $S1/PWNED 2>/dev/null && echo "FALLO: marcador presente" || echo "OK: sin marcador"; } 2>&1 | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt
```
Esperado: primero la línea de control, después exits 0 o 1 y al final `OK: sin marcador`.

4. Fuzzer:
```
red-team-fuzzer . 2>&1 | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt
```

5. Detector principal sobre la rama:
```
./universal-pattern-detector --with-semgrep --base 8ef8e01 . 2>&1 | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt; echo "exit=${PIPESTATUS[0]}" | tee -a .superpowers/minimax/rg-m6-detectores-seguridad/verificacion.txt
```
Registrar el exit code tal cual. Los BAJO de funciones largas o complejas ya existentes son normales. Reportar cualquier ALTO o MEDIO nuevo (por ejemplo, semgrep sobre `subprocess`).

6. `git status --short` y `git log --oneline 8ef8e01..HEAD`, ambos con `tee -a`. En `git status` solo debe quedar `.superpowers/`. El log debe mostrar 8 commits (Tareas 1 a 8).

**Aceptación:** suite OK, discrepancias en 0 (o cada residual explicado), sin marcador en S1 y los exit codes registrados.

## Fuera de alcance
- Unificar el `detalle` del switch regex (el principal nombra el método contenedor y el secundario no) y el LARGE_CLASS de archivo PHP/TS ("y M métodos" solo en el secundario). Los tests de esta rama comparan línea, decisión y umbral.
- El falso positivo de mapa de reglas en mocks de tests TS (`limiteComunal.test.ts:19`, `const mapa = {...}` con métodos). Queda igual en ambos detectores.
- `fetch\(` sin límite de palabra (`this.fetch(`, `obj.fetch(` en Python). La regla es la misma en ambos y no se cambia aquí.
- `HARDCODED_COUPLING` en tests: el principal usa `es_ruta_de_test` y el secundario no. Tampoco se tocan las diferencias de `IGNORAR_DIRS` frente a `EXCLUIR_RUTAS`.
- El secundario con un archivo explícito de extensión no soportada (`.md`) lo analiza por regex. Comportamiento previo, sin cambio.
- Si git no está instalado, el principal sale con "error inesperado" y el secundario recorre el disco. Comportamiento previo.
- Otros vectores de git que estos comandos no usan (`core.hooksPath`, `core.sshCommand`, `credential.helper`, `core.pager`).
- `extract-refactoring-guru.py`, `audit-ecosistema-patrones.py`, `api-exports/` y sus tests. El auditor tolera la clave nueva `no_analizados` y sigue leyendo solo `items`, `total` y `por_severidad`.

PLAN_LISTO
