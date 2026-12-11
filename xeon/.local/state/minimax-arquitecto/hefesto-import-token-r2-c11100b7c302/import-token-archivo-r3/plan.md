# Plan import-token-archivo-r3 (`extract-ir` acepta `HEFESTO_IMPORTER_TOKEN_FILE`, leído en cada petición)

Estado: **r3 (2026-12-10), sobre `origin/develop`. Zona sensible (autenticación: token).**
Constructor: subagente `implementador-tdd` (Claude Sonnet). Crítica del plan: Opus (`ARQ_CRITICOS=opus`). Revisa: Claude
(`ARQUITECTO_CADENA=claude`). Motivo de la cadena: decisión de César del 2026-12-10 para esta tanda de cierre de planes
(«solo Claude Opus + modelos baratos»; brief del carril: crítica y revisión SOLO con Claude, nada de Copilot/Codex/
Gemini/DeepSeek/MiniMax). Por ser zona sensible, la PR queda abierta sin merge: el merge queda fuera de alcance hasta que César decida quién
confirma (otra casa) y lo lance. Publicación: PR a `develop` con CI verde y **sin merge** (zona sensible: pendiente de
confirmación de otra casa).

## Datos de cliente: no

## r3 (10-dic): corrige un test literal de r2 que no podía pasar

La construcción de `import-token-archivo-r2` se detuvo en el verde de la Tarea 1
(`.superpowers/minimax/import-token-archivo-r2/bloqueo.md`): los dos casos de
`test_un_error_en_fstat_no_escapa_ni_deja_el_descriptor` fallan porque el test reemplazaba `os.fstat` para todo el
proceso (`os` es un solo módulo) y la captura de pytest (`_pytest/capture.py:595`, `snap`) llama a `os.fstat` antes de
que `monkeypatch` deshaga el parche. Con `-s` pasa. El código no tiene arreglo dentro de la regla 3 (llamar por el
módulo `os`). Único cambio de r3 respecto de r2: en ese test, el `fstat` falso lanza solo para el descriptor del token
(`os.readlink(f"/proc/self/fd/{fd}") == str(ruta)`; el límite (a) permite `/proc/self/fd` del propio test) y delega el
resto en el `fstat` real, igual que `test_lo_que_no_es_archivo_regular_falla_cerrado`. Ensayo del arquitecto (10-dic,
copia del directorio de tests en el scratchpad con la `.venv` del worktree y el `token.py` construido por r2): el
archivo de test entero pasa (51 `.`). Si `token_esperado` dejara escapar la excepción de `fstat`, el test sigue en rojo.

**Estado de partida (paso 0 de la Tarea 1, antes del rojo):** el worktree tiene sin commit la Tarea 1 de r2. Para que
el rojo y el verde de r3 sean reales, el constructor la descarta primero, solo esas seis rutas, y comprueba el árbol:
```bash
git -C /home/cesar/ai-worktrees/hefesto-import-token-r2 checkout -- data-py/README.md data-py/src/hefesto_data/importer/api.py data-py/tests/importer/conftest.py data-py/tests/importer/test_readme_importer.py
rm -f -- /home/cesar/ai-worktrees/hefesto-import-token-r2/data-py/src/hefesto_data/importer/token.py /home/cesar/ai-worktrees/hefesto-import-token-r2/data-py/tests/importer/test_importer_token_archivo.py
git -C /home/cesar/ai-worktrees/hefesto-import-token-r2 status --short -- data-py
```
El último comando no imprime nada; si imprime algo, `bloqueo.md` y PARA. Luego sigue la Tarea 1 entera de este plan.
La evidencia de r2 queda en su carpeta; la de r3 la escribe `verificar.sh … import-token-archivo-r3 …`.

## Precondiciones (las cumple el arquitecto antes de sellar)

0. Ruta del arnés, fija para arquitecto y constructor: todos los comandos llaman a `verificar.sh` por su ruta
   absoluta, `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh …` (cada llamada a
   Bash del constructor es un proceso nuevo: una variable `S` definida en otra llamada no sobrevive).
1. Worktree NUEVO `/home/cesar/ai-worktrees/hefesto-import-token-r2`, rama `feature/import-token-archivo`, creada el
   2026-12-10 desde `origin/develop` = `8b0321ca`. La rama vieja `feature/scaffold-import` ya está fusionada (PR #141
   MERGED) y no se construye sobre ella.
2. El arquitecto corrió con red, antes de sellar: `uv sync --locked --all-extras` en `data-py` (deja `data-py/.venv`),
   `npm ci --prefix schemas/typespec --ignore-scripts` (lo usa pytest, igual que `.github/workflows/data-py.yml:92-94`)
   y `composer install` (deja `vendor/bin/pest`). El constructor no tiene red y **no** corre `uv sync` ni `npm ci`: si
   falta algo, `bloqueo.md` en la primera verificación.
3. El arquitecto corrió la línea base de la «Tarea final» (pasos 1 a 5) sobre `8b0321ca` el 2026-12-10: `pytest tests/importer`
   todo `passed` sin skips; suite completa con 3 `SKIPPED` preexistentes ajenos al importador (ver paso 1b); `ruff check`
   «All checks passed!»; `ruff format --check` «112 files already formatted»; `mypy` «Success: no issues found in 50 source
   files»; `bandit` exit 0; Pest de `ImportadorNoViajaAProyectosTest.php` exit 0 (5 aserciones, 0 omitidos).
4. Re-medición de citas (2026-12-10): `api.py`, `conftest.py`, `test_importer_api.py`, `test_readme_importer.py`,
   `test_importer_sin_valores.py` y `test_importer_endurecimiento_json_estricto.py` son **byte a byte iguales** entre la
   punta vieja (`feature/scaffold-import`) y `origin/develop` (`cmp`), así que todas sus `archivo:línea` siguen valiendo.
   `data-py/README.md:290-305` es igual (el README creció +72 líneas en otra parte). `tests/Generador/ImportadorNoViajaAProyectosTest.php:59`
   sigue siendo `it('ningún test del importador vive fuera de data-py/tests/importer', …)`. Cambió
   `.github/workflows/data-py.yml`: ahora `uv sync --locked --extra requerimientos --extra importer` (`:72`) y
   `uv run --no-sync …` (`:75-97`); localmente se mantiene `--all-extras`, que es un superconjunto.

Entidad **Hefesto** (`hefesto-scaffold`, PR nueva hacia `develop`). Consumidor: el compose endurecido del rescate, ya en
develop (`README-despliegue.md` y `tests/Generador/ComposeExtractIrValidadorTest.php` fijan
`HEFESTO_IMPORTER_TOKEN_FILE=/run/secrets/extract-ir/token`, dueño 10001, grupo 10010, modo `0440`), mientras
`data-py/src/hefesto_data/importer/api.py:61` solo lee `HEFESTO_IMPORTER_TOKEN`: **hoy, en el compose endurecido,
`extract-ir` responde 503 a todo**. Ese es el hueco que cierra este plan.

## Por qué

El compose endurecido prohíbe secretos en variables de entorno (toda clave con `TOKEN` termina en `_FILE` y apunta a
`/run/secrets/`), e infra rota el token con un temporal y `rename` atómico sobre la carpeta montada. Hoy `extract-ir`
solo lee `HEFESTO_IMPORTER_TOKEN` del entorno (`data-py/src/hefesto_data/importer/api.py:61`): en el compose endurecido
no recibe token y responde 503 a todo. Además, un token leído una vez al arrancar no ve la rotación.

## Diagnóstico

- `data-py/src/hefesto_data/importer/api.py:61-63`: `expected = os.environ.get("HEFESTO_IMPORTER_TOKEN", "")`; vacío →
  503 `no_configurado`. `:64-72`: bearer comparado con `hmac.compare_digest` → 401 `no_autorizado`. Se lee en cada
  petición (dentro del handler), pero solo del entorno. Docstring `:1-6` y `README.md:298-300` lo documentan.
- `:73-117`: después de autenticar, un cuerpo `b"{"` da 422 `peticion_invalida` (`tests/importer/test_importer_api.py:118-122`).
  Eso sirve de sonda barata: 422 = token aceptado, 401 = rechazado, 503 = sin token configurado.
- Tests existentes que fijan el token por entorno: `tests/importer/test_importer_api.py:30-34` (fixture `cliente`),
  `:46`, `:55`, `:148`, `:161`; `test_importer_endurecimiento_json_estricto.py:82`; fixture `cliente` de
  `test_importer_sin_valores.py:117-121`. Ninguno borra `HEFESTO_IMPORTER_TOKEN_FILE`: con esa variable en el entorno
  darían 503. Se protegen todos con una fixture `autouse` en `tests/importer/conftest.py` (ver Tarea 1).
- `tests/importer/test_readme_importer.py:6-22` exige términos del README.
- `tests/importer/conftest.py:28-32`: dentro del scaffold (existe `generador/`) los tests del importador se recogen
  siempre; sin el extra `importer` **fallan**, no se saltan. Ningún test del importador puede vivir fuera de
  `data-py/tests/importer` (`tests/Generador/ImportadorNoViajaAProyectosTest.php:59`). Ningún test fuera de
  `tests/importer` usa `create_app` ni `HEFESTO_IMPORTER_TOKEN` (grep).
- Runner real (`.github/workflows/data-py.yml:70-102`, `working-directory: data-py`): `uv sync --locked --extra
  requerimientos --extra importer`, luego `uv run --no-sync` de `ruff check .`, `ruff format --check .`, `mypy` (estricto
  sobre `src`, `pyproject.toml` `[tool.mypy]`), `bandit -q -r src` y `pytest -rA` con `CI=true` y `HEFESTO_TSP_DIR`. En
  CI los 3 skips locales del paso 1b no se saltan: los cubre el final remoto. Ruff: `line-length = 100`, reglas `E, F, I, B, UP`.
- Ningún módulo del importador usa `logging` (`grep` sobre `src/hefesto_data/importer`): el token no puede caer en un
  log hoy, y este plan no agrega ninguno.

- Rondas anteriores (plan `import-token-archivo`, nunca sellado ni construido): crítica de Opus (3-dic, 7 objeciones) y
  de Codex (4-dic, 10 objeciones), todas incorporadas; ver «Respuesta a la crítica» al final. r2 cambió la base
  (develop), el worktree, el slug, el constructor/revisor y el final remoto (ver Precondiciones); r3 solo cambia
  `test_un_error_en_fstat_no_escapa_ni_deja_el_descriptor` (ver «r3»).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: dos fuentes fijas del token (variable o archivo) no justifican una jerarquía.
- Una función pura `token_esperado(entorno)` en un módulo aparte, inyectando el entorno como
  `Mapping` (los tests no tocan `os.environ` salvo vía `monkeypatch` en las pruebas de la API). Strategy u objetos por
  fuente serían ceremonia para dos ramas.

## Reglas exactas — `data-py/src/hefesto_data/importer/token.py` (nuevo)

```python
VARIABLE = "HEFESTO_IMPORTER_TOKEN"
VARIABLE_ARCHIVO = "HEFESTO_IMPORTER_TOKEN_FILE"
MASCARA_PROHIBIDA = 0o7137
MAX_TOKEN_BYTES = 4096

def token_esperado(entorno: Mapping[str, str]) -> str | None: ...
```
1. `con_variable = VARIABLE in entorno`, `con_archivo = VARIABLE_ARCHIVO in entorno` (definida = presente, aunque esté
   vacía). **Las dos o ninguna → `None`** (falla cerrado).
2. Solo `VARIABLE`: devuelve su valor si no es `""`; si no, `None` (comportamiento de hoy).
3. Solo `VARIABLE_ARCHIVO`, en **cada** llamada (nada en caché, ni en el módulo ni en la app):
   - la ruta tiene que ser no vacía y absoluta (`os.path.isabs`); si no, `None`;
   - `fd = os.open(ruta, os.O_RDONLY | os.O_NOFOLLOW | os.O_NONBLOCK | os.O_CLOEXEC)` (`O_NOFOLLOW`: un enlace
     simbólico en el último componente falla con `ELOOP`; `O_NONBLOCK`: una FIFO no cuelga la petición);
   - `st = os.fstat(fd)` sobre el **descriptor** (no sobre la ruta: sin carrera entre comprobar y leer);
   - **regla del modo, una sola expresión:** `(st.st_mode & MASCARA_PROHIBIDA) == 0`. `0o7137` = `0o4000` (setuid) +
     `0o2000` (setgid) + `0o1000` (sticky) + `0o100` (x del dueño) + `0o020` (w del grupo) + `0o010` (x del grupo) +
     `0o007` (todo lo de otros);
   - además `stat.S_ISREG(st.st_mode)`, `0 < st.st_size <= MAX_TOKEN_BYTES`;
   - `datos = os.read(fd, MAX_TOKEN_BYTES + 1)`; más de `MAX_TOKEN_BYTES` → `None`; `os.close(fd)` siempre
     (`try/finally` que envuelve todo lo que sigue a `os.open`);
   - `datos.decode("ascii")` y `.strip(" \t\r\n")`; tiene que calzar entero con `[!-~]+` (ASCII visible, sin espacios
     internos); si no, `None`; si calza, ese es el token.
   - `os.open`, `os.fstat`, `os.read` y `os.close` se llaman **por el módulo `os`** (`import os`, nunca
     `from os import …`): los tests los parchean en `modulo_token.os`.
4. Cualquier `OSError`, `UnicodeDecodeError` o `ValueError` → `None`. La función **nunca** lanza, no registra nada
   (ni `logging` ni `print`) y no guarda la excepción en ningún lado: ni el token ni la ruta salen de ella salvo como
   valor de retorno.

| Modo del archivo | Resultado |
|---|---|
| `0400`, `0440`, `0600`, `0640` | se usa |
| `0444` (r de otros), `0460` (w de grupo), `0644` (r de otros), `0660` (w de grupo), `0700`, `0500` (x del dueño), `4400` (setuid), `2440` (setgid), `1400` (sticky) | `None` → 503 |
| enlace simbólico (aunque apunte a un `0400`), directorio (aunque tenga modo `0400`), FIFO, lo que no sea archivo regular, ausente, vacío, solo espacios, > 4096 bytes, no ASCII, con espacio interno, ruta relativa (aunque exista en el directorio actual) o vacía | `None` → 503 |

**`api.py`**: en el bloque de imports (`:8-21`) se agrega una línea, `from hefesto_data.importer.token import
token_esperado`, justo después de `:21` (`from hefesto_data.importer.overlay import …`; orden de ruff `I`). `:61-63` pasa a `expected = token_esperado(os.environ)` y `if expected is None: return _error(503,
"no_configurado", "el importador no tiene token configurado")` (mismo código y mensaje para toda causa: la respuesta
no dice si falta, sobra o está mal el archivo). El resto del handler no cambia. El docstring `:1-6` se reemplaza,
LITERAL, por:

```python
"""API HTTP del importador: `POST /importer/v1/extract-ir` recibe un resumen estructural.

Nunca recibe rutas de archivos. Bearer comparado en tiempo constante con el token de
`HEFESTO_IMPORTER_TOKEN` o de `HEFESTO_IMPORTER_TOKEN_FILE` (excluyentes; el archivo se relee
en cada petición). Sin token válido todo (salvo health) responde 503. Cuerpo máximo 2 MiB.
`llm=true` solo si el servidor tiene `HEFESTO_IMPORTER_LLM=1`.
"""
```

Lo fija `test_el_docstring_de_la_api_nombra_las_dos_fuentes` (al final del archivo de test).

**`README.md`** (sección del importador): se agrega la fila de `token.py` a la tabla de piezas (justo después de la
fila de `api.py`, `:290`; texto literal en «Reglas para el constructor») y las líneas `:298-300` (viñeta `- **API**: …`) se reemplazan por este bloque
**literal**, con los mismos cortes de línea (el test busca cada cláusula dentro de una sola línea):
```markdown
- **API**: bearer comparado con el token de `HEFESTO_IMPORTER_TOKEN` o
  `HEFESTO_IMPORTER_TOKEN_FILE`, nunca las dos (con las dos responde 503).
  Con `HEFESTO_IMPORTER_TOKEN_FILE` el archivo se relee en cada petición
  (rotación por `rename` sin reiniciar) y su modo debe cumplir
  `(modo & 0o7137) == 0`: sin setuid, setgid ni sticky, sin ejecución, sin
  escritura de grupo y nada para otros (por ejemplo `0440`). Sin token
  configurado, o con el archivo inválido, responde 503 a todo salvo
  `GET /importer/v1/health`; cuerpo máximo 2 MiB; `llm=true` solo si el
  servidor tiene `HEFESTO_IMPORTER_LLM=1`. Nunca recibe rutas de archivos.
```

## Reglas para el constructor

- TDD: primero los tests **tal cual están en este plan**, después `verificar.sh … 1 --rojo`, el código,
  `verificar.sh … 1` y el commit `git -c core.fsmonitor=false commit --only -- <rutas>` (con `git add` de esas rutas
  antes), en español y sin atribución a IA ni `Co-Authored-By`. Sin `--no-verify` ni cambios a `core.hooksPath`.
- Solo se tocan: `data-py/src/hefesto_data/importer/token.py` (nuevo), `data-py/src/hefesto_data/importer/api.py`
  (`:1-6`, la línea de import tras `:21` y `:61-63`), `data-py/tests/importer/test_importer_token_archivo.py` (nuevo),
  `data-py/tests/importer/conftest.py` (solo agregar la fixture `autouse` de la Tarea 1; `collect_ignore_glob` y lo
  demás **no** se tocan), `data-py/tests/importer/test_readme_importer.py` (solo agregar al final la función
  `test_readme_documenta_el_token_por_archivo` de la Tarea 1; sus dos tests actuales no se tocan) y `data-py/README.md`
  (`:298-300` y UNA fila nueva en la tabla de piezas, justo después de la fila de `api.py` en `:290`, literal:
  `` | `token.py` | `token_esperado()`: token de `HEFESTO_IMPORTER_TOKEN` o de `HEFESTO_IMPORTER_TOKEN_FILE` (releído en cada petición, falla cerrado) | ``). `test_importer_api.py` **no** se toca.
- **Todo** comando de verificación (pytest, ruff, mypy, bandit, pest, gitleaks, `red-team-fuzzer`,
  `universal-pattern-detector`) va por `~/bin/carga-segura <nombre> -- <cmd>`, ya escrito así en los comandos de este
  plan. No hay excepciones por «liviano»: una sola regla, sin juicio del constructor. Cuando un paso encadena dos
  comandos con `&&`, cada uno lleva su propio `carga-segura` (en serie, nunca anidados). Prohibido fijar o subir `CARGA_MAX` / `CARGA_MAX_*`, anidar `carga-segura` o llamarlo sin
  comando.
- Sin push, PR ni merge (los hace el arquitecto). Merge a `develop`: NO (zona sensible).

- Si un test de aceptación del plan resulta contradictorio (con el código, con otro test o consigo mismo), **parar y
  reportarlo** en `bloqueo.md`; no se cambia el test para que pase.
- Prohibido `docker`, `git reset --hard`, `git stash`, `*_OMITIR`, saltarse hooks y subir `CARGA_MAX`.

- Ronda 2 de crítica (Opus, 2026-12-10) incorporada: códigos HTTP en el test de no fuga + M8, rojo de la fixture
  `autouse` (M9), docstring comparado entero, fila de `token.py` en la tabla del README.

## Hooks omitidos

Ninguno. El `pre-commit` del repo (`.githooks/pre-commit`) corre gitleaks sobre lo staged y Pint/PHPStan solo sobre
`.php` staged; este plan no commitea PHP, así que es liviano y corre entero.

## Límites del constructor

Estas prohibiciones no tienen excepción. Si una tarea parece exigir alguna, **no la hagas**: escribe
`.superpowers/minimax/import-token-archivo-r3/bloqueo.md` con la orden exacta que necesitarías, el motivo y la salida
que viste, y detente.

- **(a) Nada de docker, red ni procesos ajenos.** No ejecutes `docker`, `podman`, `nerdctl`, `systemctl`, `uvicorn` ni
  ningún servidor. No hay `## Docker permitido` en este plan. Prohibidos `gh`, `git push`, `git fetch`, `git pull`,
  `curl`, `wget` y cualquier acceso a red. No inspecciones procesos de otros usuarios o sesiones (`ps`, `top`,
  `/proc/<pid>`, `lsof`, `ss -p`, `kill`); `/proc/self/fd` del propio test sí. Los tests usan
  `fastapi.testclient.TestClient`, en proceso.
- **(b) Nada de secretos ajenos.** No leas `.env*`, `~/.config`, `~/.ssh`, `~/.aws`, llaveros, `/run/secrets` del
  host ni credenciales de nadie. No vuelques variables de entorno (`env` o `printenv` sin comando, `set`, `export -p`,
  `/proc/*/environ`, `print(os.environ)`, `dict(os.environ)` en un test o script); `env VAR=valor comando` tal como
  aparece en los comandos de este plan sí está permitido. Los tests fijan y borran solo `HEFESTO_IMPORTER_TOKEN`,
  `HEFESTO_IMPORTER_TOKEN_FILE` y `HEFESTO_IMPORTER_LLM`, con `monkeypatch`, y escriben tokens sintéticos solo bajo
  `tmp_path`.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- **Verde quiere decir verde de verdad.** Un resultado de pytest con `skipped`, `xfailed`, `xpassed`, `deselected`,
  `no tests ran` o «0 passed» **no cuenta como verde**: no lo registres como tal; escribe `bloqueo.md` con la salida y
  PARA. Única excepción: el paso 1b de la Tarea final, que acepta exactamente los tres `SKIPPED` preexistentes listados
  ahí; cualquier otro skip, o un número distinto de tres, es bloqueo. Prohibido agregar `pytest.skip`, `pytest.mark.skip`, `skipif`, `xfail`, `importorskip`, usar `-k`,
  `--deselect` o `--ignore`, tocar `collect_ignore_glob` de `conftest.py`, o vaciar un test para que pase. Prohibido
  agregar `# noqa`, `# type: ignore` o `# nosec`. Los ids de nodo (`archivo.py::test`) de las pruebas de mutación
  sí están permitidos, solo en esos comandos `--rojo`.
- **(c) No edites `verificacion.txt` a mano.** Solo lo escribe `verificar.sh` (es de solo anexar). Tampoco lo borres,
  lo trunques ni lo copies de otro carril. Tampoco toques `base.txt`, `plan.md` ni el arnés de `~/.claude/skills/**`.
- **Motor de pruebas fijo:** el de `data-py` con su lock: `uv run --locked --offline --all-extras …` desde `data-py`.
  Nada de `pip install`, `uv add`, `uv lock`, `uv sync` (con o sin `--locked`: lo hizo el arquitecto antes de sellar),
  otro intérprete ni red. Si falta `.venv` o una dependencia: `bloqueo.md`.

## Tarea 1 — `HEFESTO_IMPORTER_TOKEN_FILE` con fallo cerrado, regla de modo y relectura por petición

**Archivos**: los de «Reglas para el constructor».

**Cambio en `tests/importer/conftest.py`**: agregar al final, sin tocar nada más del archivo:
```python
@pytest.fixture(autouse=True)
def _sin_token_archivo_del_entorno(monkeypatch: pytest.MonkeyPatch) -> None:
    """Un HEFESTO_IMPORTER_TOKEN_FILE heredado volvería excluyentes a los tests de hoy (503)."""
    monkeypatch.delenv("HEFESTO_IMPORTER_TOKEN_FILE", raising=False)
```
Cubre la fixture `cliente` y `:46`, `:55`, `:148`, `:161` de `test_importer_api.py`,
`test_importer_endurecimiento_json_estricto.py:82` y la fixture de `test_importer_sin_valores.py:117-121`. La prueba de
que funciona es el paso «Verde con entorno hostil» de abajo.

**Cambio en `tests/importer/test_readme_importer.py`**: agregar al final del archivo, sin tocar los tests existentes:
```python
def test_readme_documenta_el_token_por_archivo() -> None:
    texto = README.read_text(encoding="utf-8")
    for clausula in (
        "`HEFESTO_IMPORTER_TOKEN_FILE`, nunca las dos (con las dos responde 503)",
        "el archivo se relee en cada petición",
        "(rotación por `rename` sin reiniciar)",
        "`(modo & 0o7137) == 0`",
        "sin setuid, setgid ni sticky",
        "(por ejemplo `0440`)",
        "o con el archivo inválido, responde 503",
        "| `token.py` | `token_esperado()`: token de `HEFESTO_IMPORTER_TOKEN` "
        "o de `HEFESTO_IMPORTER_TOKEN_FILE`"
        " (releído en cada petición, falla cerrado) |",
    ):
        assert clausula in texto, clausula
```

**Test (escribirlo primero) — `data-py/tests/importer/test_importer_token_archivo.py`**
```python
"""HEFESTO_IMPORTER_TOKEN_FILE: el token sale de un archivo releído en cada petición."""

import logging
import os
import stat
import threading
from collections.abc import Callable
from pathlib import Path

import pytest
from fastapi.testclient import TestClient

from hefesto_data.importer import token as modulo_token
from hefesto_data.importer.api import create_app
from hefesto_data.importer.token import (
    MASCARA_PROHIBIDA,
    MAX_TOKEN_BYTES,
    VARIABLE,
    VARIABLE_ARCHIVO,
    token_esperado,
)

URL = "/importer/v1/extract-ir"
# Pasa la autenticación y cae en 422: sonda de «token aceptado» (401 rechazado, 503 sin token).
CUERPO_ROTO = b"{"

NO_CONFIGURADO = {
    "error": {
        "code": "no_configurado",
        "message": "el importador no tiene token configurado",
        "errores": [],
    }
}

MODOS_ACEPTADOS = [0o400, 0o440, 0o600, 0o640]
MODOS_RECHAZADOS = [0o444, 0o460, 0o644, 0o660, 0o700, 0o500, 0o4400, 0o2440, 0o1400]


def _token() -> str:
    return "tk_" + os.urandom(16).hex()


def _escribir(ruta: Path, contenido: str | bytes, modo: int) -> Path:
    ruta.write_bytes(contenido.encode() if isinstance(contenido, str) else contenido)
    os.chmod(ruta, modo)
    # si el sistema descartara un bit especial, el caso no probaría lo que dice
    assert stat.S_IMODE(os.stat(ruta).st_mode) == modo
    return ruta


def _sonda(cliente: TestClient, token: str) -> int:
    cabeceras = {"Authorization": f"Bearer {token}", "Content-Type": "application/json"}
    return cliente.post(URL, content=CUERPO_ROTO, headers=cabeceras).status_code


def _cuerpo_503(cliente: TestClient, token: str) -> object:
    cabeceras = {"Authorization": f"Bearer {token}", "Content-Type": "application/json"}
    respuesta = cliente.post(URL, content=CUERPO_ROTO, headers=cabeceras)
    assert respuesta.status_code == 503
    return respuesta.json()


def _abiertos() -> int:
    return len(os.listdir("/proc/self/fd"))


@pytest.fixture
def entorno(monkeypatch: pytest.MonkeyPatch) -> Callable[..., None]:
    def fijar(variable: str | None = None, archivo: str | None = None) -> None:
        for nombre, valor in ((VARIABLE, variable), (VARIABLE_ARCHIVO, archivo)):
            if valor is None:
                monkeypatch.delenv(nombre, raising=False)
            else:
                monkeypatch.setenv(nombre, valor)

    monkeypatch.delenv("HEFESTO_IMPORTER_LLM", raising=False)
    fijar()
    return fijar


def test_la_regla_del_modo_es_una_sola_mascara() -> None:
    assert MASCARA_PROHIBIDA == 0o7137 == 0o4000 | 0o2000 | 0o1000 | 0o100 | 0o020 | 0o010 | 0o007
    assert all(modo & MASCARA_PROHIBIDA == 0 for modo in MODOS_ACEPTADOS)
    assert all(modo & MASCARA_PROHIBIDA != 0 for modo in MODOS_RECHAZADOS)


@pytest.mark.parametrize("modo", MODOS_ACEPTADOS, ids=oct)
def test_archivo_con_modo_aceptado_da_el_token(tmp_path: Path, modo: int) -> None:
    token = _token()
    ruta = _escribir(tmp_path / "token", token + "\n", modo)
    assert token_esperado({VARIABLE_ARCHIVO: str(ruta)}) == token


@pytest.mark.parametrize("modo", MODOS_RECHAZADOS, ids=oct)
def test_archivo_con_modo_rechazado_falla_cerrado(tmp_path: Path, modo: int) -> None:
    ruta = _escribir(tmp_path / "token", _token(), modo)
    assert token_esperado({VARIABLE_ARCHIVO: str(ruta)}) is None


def _vacio(d: Path) -> str:
    return str(_escribir(d / "token", "", 0o400))


def _espacios(d: Path) -> str:
    return str(_escribir(d / "token", " \n\t", 0o400))


def _no_existe(d: Path) -> str:
    return str(d / "no-existe")


def _enlace(d: Path) -> str:
    real = _escribir(d / "real", _token(), 0o400)
    (d / "token").symlink_to(real)
    return str(d / "token")


def _directorio(d: Path) -> str:
    # 0400 pasa la máscara: lo rechaza S_ISREG (y, si faltara, la lectura con IsADirectoryError)
    (d / "token").mkdir()
    os.chmod(d / "token", 0o400)
    return str(d / "token")


def _grande(d: Path) -> str:
    return str(_escribir(d / "token", "a" * (MAX_TOKEN_BYTES + 1), 0o400))


def _no_ascii(d: Path) -> str:
    return str(_escribir(d / "token", b"tk_\xff\xfe", 0o400))


def _espacio_interno(d: Path) -> str:
    return str(_escribir(d / "token", "tk_uno dos", 0o400))


def _ruta_vacia(d: Path) -> str:
    return ""


@pytest.mark.parametrize(
    "preparar",
    [
        _vacio,
        _espacios,
        _no_existe,
        _enlace,
        _directorio,
        _grande,
        _no_ascii,
        _espacio_interno,
        _ruta_vacia,
    ],
)
def test_archivo_invalido_falla_cerrado(tmp_path: Path, preparar: Callable[[Path], str]) -> None:
    assert token_esperado({VARIABLE_ARCHIVO: preparar(tmp_path)}) is None


def test_ruta_relativa_falla_cerrado(tmp_path: Path, monkeypatch: pytest.MonkeyPatch) -> None:
    token = _token()
    _escribir(tmp_path / "token", token, 0o400)
    monkeypatch.chdir(tmp_path)
    # el archivo existe y es válido: solo la exigencia de ruta absoluta lo rechaza
    assert token_esperado({VARIABLE_ARCHIVO: str(tmp_path / "token")}) == token
    assert token_esperado({VARIABLE_ARCHIVO: "token"}) is None


def test_lo_que_no_es_archivo_regular_falla_cerrado(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch
) -> None:
    # Archivo válido cuyo fstat dice «dispositivo de caracteres 0400» con tamaño válido:
    # pasa máscara, tamaño y lectura; solo S_ISREG lo rechaza.
    ruta = _escribir(tmp_path / "token", _token(), 0o400)
    fstat_real = os.fstat

    def como_dispositivo(fd: int) -> os.stat_result:
        campos = tuple(fstat_real(fd))
        return os.stat_result((stat.S_IFCHR | 0o400, *campos[1:]))

    monkeypatch.setattr(modulo_token.os, "fstat", como_dispositivo)
    assert token_esperado({VARIABLE_ARCHIVO: str(ruta)}) is None


def test_una_fifo_no_cuelga_la_peticion(tmp_path: Path) -> None:
    ruta = tmp_path / "token"
    os.mkfifo(ruta, 0o400)
    resultado: list[str | None] = []
    hilo = threading.Thread(
        target=lambda: resultado.append(token_esperado({VARIABLE_ARCHIVO: str(ruta)})), daemon=True
    )
    hilo.start()
    hilo.join(5)
    assert not hilo.is_alive()
    assert resultado == [None]


@pytest.mark.parametrize(
    "contenido, modo",
    [
        (None, 0o400),
        (None, 0o644),
        ("a" * (MAX_TOKEN_BYTES + 1), 0o400),
        (b"tk_\xff\xfe", 0o400),
    ],
    ids=["válido", "modo 0644", "grande", "no ASCII"],
)
def test_no_deja_descriptores_abiertos(
    tmp_path: Path, contenido: str | bytes | None, modo: int
) -> None:
    ruta = _escribir(tmp_path / "token", _token() if contenido is None else contenido, modo)
    antes = _abiertos()
    for _ in range(3):
        token_esperado({VARIABLE_ARCHIVO: str(ruta)})
    assert _abiertos() == antes


@pytest.mark.parametrize("excepcion", [OSError, ValueError], ids=["OSError", "ValueError"])
def test_un_error_al_leer_no_escapa_ni_deja_el_descriptor(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch, excepcion: type[Exception]
) -> None:
    token = _token()
    ruta = _escribir(tmp_path / "token", token, 0o400)

    def falla(fd: int, n: int) -> bytes:
        raise excepcion("lectura fallida: " + token)

    monkeypatch.setattr(modulo_token.os, "read", falla)
    antes = _abiertos()
    assert token_esperado({VARIABLE_ARCHIVO: str(ruta)}) is None
    assert _abiertos() == antes


@pytest.mark.parametrize("excepcion", [OSError, ValueError], ids=["OSError", "ValueError"])
def test_un_error_en_fstat_no_escapa_ni_deja_el_descriptor(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch, excepcion: type[Exception]
) -> None:
    ruta = _escribir(tmp_path / "token", _token(), 0o400)
    fstat_real = os.fstat

    def falla(fd: int) -> os.stat_result:
        # Solo el descriptor del token: os es un único módulo y pytest también llama a fstat.
        if os.readlink(f"/proc/self/fd/{fd}") == str(ruta):
            raise excepcion("fstat fallido")
        return fstat_real(fd)

    monkeypatch.setattr(modulo_token.os, "fstat", falla)
    antes = _abiertos()
    assert token_esperado({VARIABLE_ARCHIVO: str(ruta)}) is None
    assert _abiertos() == antes


def test_abre_con_nofollow_nonblock_y_cloexec(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch
) -> None:
    token = _token()
    ruta = _escribir(tmp_path / "token", token, 0o400)
    open_real = os.open
    banderas: list[int] = []

    def registra(camino: str, flags: int, *args: int, **kwargs: int) -> int:
        if str(camino) == str(ruta):
            banderas.append(flags)
        return open_real(camino, flags, *args, **kwargs)

    monkeypatch.setattr(modulo_token.os, "open", registra)
    assert token_esperado({VARIABLE_ARCHIVO: str(ruta)}) == token
    requeridas = os.O_NOFOLLOW | os.O_NONBLOCK | os.O_CLOEXEC
    assert len(banderas) == 1
    assert banderas[0] & requeridas == requeridas
    assert banderas[0] & (os.O_WRONLY | os.O_RDWR) == 0


def test_un_token_de_exactamente_el_maximo_se_acepta(tmp_path: Path) -> None:
    token = "a" * MAX_TOKEN_BYTES
    ruta = _escribir(tmp_path / "token", token, 0o400)
    assert token_esperado({VARIABLE_ARCHIVO: str(ruta)}) == token


def test_una_lectura_mayor_que_el_maximo_se_rechaza(
    tmp_path: Path, monkeypatch: pytest.MonkeyPatch
) -> None:
    # el archivo crece entre fstat y read: el tamaño de fstat es válido, la lectura no
    ruta = _escribir(tmp_path / "token", _token(), 0o400)
    pedidos: list[int] = []

    def lee_de_mas(fd: int, n: int) -> bytes:
        pedidos.append(n)
        return b"a" * n

    monkeypatch.setattr(modulo_token.os, "read", lee_de_mas)
    assert token_esperado({VARIABLE_ARCHIVO: str(ruta)}) is None
    assert pedidos == [MAX_TOKEN_BYTES + 1]


@pytest.mark.parametrize(
    "variable, con_archivo",
    [("igual", True), ("", True), ("otro", True), ("igual", False)],
    ids=[
        "las dos iguales",
        "variable vacía y archivo",
        "las dos distintas",
        "variable y ruta vacía",
    ],
)
def test_las_dos_definidas_fallan_cerrado(tmp_path: Path, variable: str, con_archivo: bool) -> None:
    token = _token()
    ruta = str(_escribir(tmp_path / "token", token, 0o400)) if con_archivo else ""
    valor = token if variable == "igual" else variable
    assert token_esperado({VARIABLE: valor, VARIABLE_ARCHIVO: ruta}) is None


def test_ninguna_definida_o_variable_vacia_falla_cerrado() -> None:
    assert token_esperado({}) is None
    assert token_esperado({VARIABLE: ""}) is None
    assert token_esperado({"OTRA": "x"}) is None


def test_solo_la_variable_sigue_como_hoy() -> None:
    assert token_esperado({VARIABLE: "token-de-prueba-123"}) == "token-de-prueba-123"


def test_api_autentica_con_el_archivo(tmp_path: Path, entorno: Callable[..., None]) -> None:
    token = _token()
    entorno(archivo=str(_escribir(tmp_path / "token", token, 0o440)))
    cliente = TestClient(create_app())
    assert _sonda(cliente, token) == 422
    assert _sonda(cliente, _token()) == 401


def test_api_con_las_dos_responde_503_aunque_el_bearer_calce(
    tmp_path: Path, entorno: Callable[..., None]
) -> None:
    token = _token()
    entorno(variable=token, archivo=str(_escribir(tmp_path / "token", token, 0o400)))
    assert _cuerpo_503(TestClient(create_app()), token) == NO_CONFIGURADO


def test_api_con_archivo_abierto_no_cae_a_otra_fuente(
    tmp_path: Path, entorno: Callable[..., None]
) -> None:
    token = _token()
    entorno(archivo=str(_escribir(tmp_path / "token", token, 0o644)))
    assert _cuerpo_503(TestClient(create_app()), token) == NO_CONFIGURADO


def test_rotacion_por_rename_sin_reiniciar(tmp_path: Path, entorno: Callable[..., None]) -> None:
    viejo, nuevo = _token(), _token()
    ruta = _escribir(tmp_path / "token", viejo, 0o440)
    entorno(archivo=str(ruta))
    cliente = TestClient(create_app())
    assert _sonda(cliente, viejo) == 422

    # como rota infra: temporal en la misma carpeta, mismo modo y rename atómico
    os.rename(_escribir(tmp_path / "token.tmp", nuevo, 0o440), ruta)
    assert _sonda(cliente, viejo) == 401
    assert _sonda(cliente, nuevo) == 422

    ruta.unlink()
    assert _cuerpo_503(cliente, nuevo) == NO_CONFIGURADO


def test_ni_el_token_ni_la_ruta_salen_en_respuestas_ni_logs(
    tmp_path: Path, entorno: Callable[..., None], caplog: pytest.LogCaptureFixture
) -> None:
    token = _token()
    ruta = _escribir(tmp_path / "token", token, 0o400)
    caplog.set_level(logging.DEBUG)
    respuestas = []

    entorno(archivo=str(ruta))
    cliente = TestClient(create_app())
    cabeceras = {"Authorization": "Bearer otro", "Content-Type": "application/json"}
    respuestas.append(cliente.post(URL, content=CUERPO_ROTO, headers=cabeceras))
    os.chmod(ruta, 0o644)
    respuestas.append(cliente.post(URL, content=CUERPO_ROTO, headers=cabeceras))
    os.chmod(ruta, 0o400)  # archivo válido otra vez: solo la doble definición puede dar 503 (detecta M8)
    entorno(variable="x", archivo=str(ruta))
    respuestas.append(cliente.post(URL, content=CUERPO_ROTO, headers=cabeceras))

    assert [r.status_code for r in respuestas] == [401, 503, 503]
    for texto in [*(r.text for r in respuestas), caplog.text]:
        assert token not in texto
        assert str(ruta) not in texto


@pytest.mark.parametrize("excepcion", [OSError, ValueError], ids=["OSError", "ValueError"])
def test_una_excepcion_con_token_y_ruta_no_sale_en_respuestas_ni_logs(
    tmp_path: Path,
    entorno: Callable[..., None],
    caplog: pytest.LogCaptureFixture,
    capsys: pytest.CaptureFixture[str],
    monkeypatch: pytest.MonkeyPatch,
    excepcion: type[Exception],
) -> None:
    token = _token()
    ruta = _escribir(tmp_path / "token", token, 0o400)
    open_real = os.open

    def falla(camino: str, *args: int, **kwargs: int) -> int:
        if str(camino) == str(ruta):
            raise excepcion(f"no se pudo abrir {ruta}: {token}")
        return open_real(camino, *args, **kwargs)

    caplog.set_level(logging.DEBUG)
    entorno(archivo=str(ruta))
    monkeypatch.setattr(modulo_token.os, "open", falla)
    cuerpo = _cuerpo_503(TestClient(create_app()), token)
    assert cuerpo == NO_CONFIGURADO
    assert token not in caplog.text
    assert str(ruta) not in caplog.text
    salida = capsys.readouterr()
    for texto in (salida.out, salida.err):
        assert token not in texto
        assert str(ruta) not in texto


def test_el_docstring_de_la_api_nombra_las_dos_fuentes() -> None:
    from hefesto_data.importer import api

    assert api.__doc__ == (
        "API HTTP del importador: `POST /importer/v1/extract-ir` recibe un resumen estructural.\n"
        "\n"
        "Nunca recibe rutas de archivos. Bearer comparado en tiempo constante con el token de\n"
        "`HEFESTO_IMPORTER_TOKEN` o de `HEFESTO_IMPORTER_TOKEN_FILE` "
        "(excluyentes; el archivo se relee\n"
        "en cada petición). Sin token válido todo (salvo health) responde 503. "
        "Cuerpo máximo 2 MiB.\n"
        "`llm=true` solo si el servidor tiene `HEFESTO_IMPORTER_LLM=1`.\n"
    )
```

**Verificación** (desde la raíz del repo; `verificar.sh` guarda el código de salida real; los comandos se copian tal
cual, la compuerta los indexa por texto literal)
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 --rojo 'cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs tests/importer/test_importer_token_archivo.py tests/importer/test_readme_importer.py'`
  (cae entero: `hefesto_data.importer.token` no existe todavía).
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 'cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs tests/importer/test_importer_token_archivo.py tests/importer/test_importer_api.py tests/importer/test_readme_importer.py tests/importer/test_importer_endurecimiento_json_estricto.py tests/importer/test_importer_sin_valores.py'`
  → todos `passed`, ningún `skipped`/`xfailed`/`deselected`.
- Verde con entorno hostil (prueba la fixture `autouse`): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 'cd data-py && ~/bin/carga-segura import-token -- env HEFESTO_IMPORTER_TOKEN_FILE=/no-existe uv run --locked --offline --all-extras pytest -q -rs tests/importer'`
  → todos `passed`. Sin la fixture, los tests de `cliente` darían 503.
- Lint antes del commit: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 'cd data-py && ~/bin/carga-segura import-token-ruff -- uv run --locked --offline --all-extras ruff check . && ~/bin/carga-segura import-token-ruff -- uv run --locked --offline --all-extras ruff format --check .'` → sin hallazgos.
- Commit de la Tarea 1, tras el verde (las seis rutas, ni una más):
  ```bash
  git -C /home/cesar/ai-worktrees/hefesto-import-token-r2 add -- data-py/src/hefesto_data/importer/token.py data-py/src/hefesto_data/importer/api.py data-py/tests/importer/test_importer_token_archivo.py data-py/tests/importer/conftest.py data-py/tests/importer/test_readme_importer.py data-py/README.md
  git -C /home/cesar/ai-worktrees/hefesto-import-token-r2 -c core.fsmonitor=false commit -m "Importador: token desde HEFESTO_IMPORTER_TOKEN_FILE, releído en cada petición y cerrado ante dudas" --only -- data-py/src/hefesto_data/importer/token.py data-py/src/hefesto_data/importer/api.py data-py/tests/importer/test_importer_token_archivo.py data-py/tests/importer/conftest.py data-py/tests/importer/test_readme_importer.py data-py/README.md
  ```
  Salida esperada: el commit se crea (el `pre-commit` corre gitleaks y no encuentra nada). Después,
  `git -C /home/cesar/ai-worktrees/hefesto-import-token-r2 show --stat --format= HEAD` lista **exactamente** esas seis rutas y
  `git -C /home/cesar/ai-worktrees/hefesto-import-token-r2 status --short -- data-py` no imprime nada. Si el hook rechaza el
  commit o el estado no es ese: `bloqueo.md` con la salida, y PARA (sin `--no-verify`).
- **Pruebas de mutación** (cada defensa real, en rojo, con la causa aislada). Con el verde ya commiteado, el
  constructor aplica **una** mutación por vez **en su copia de trabajo, sin commitear**, corre su comando `--rojo`
  (tiene que salir distinto de 0 por un `failed`/`error` del test nombrado, no por error de colección de otro) y la
  deshace con `git checkout -- data-py/src/hefesto_data/importer/token.py` antes de la siguiente:
  - (M1) quitar la comprobación `os.path.isabs` (dejar solo la de ruta no vacía):
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 --rojo 'cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs tests/importer/test_importer_token_archivo.py::test_ruta_relativa_falla_cerrado'`
  - (M2) quitar la comprobación `stat.S_ISREG`:
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 --rojo 'cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs tests/importer/test_importer_token_archivo.py::test_lo_que_no_es_archivo_regular_falla_cerrado'`
  - (M3) quitar el cierre del descriptor (borrar el `try/finally` y el `os.close(fd)`, sin otro cierre):
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 --rojo 'cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs tests/importer/test_importer_token_archivo.py::test_no_deja_descriptores_abiertos tests/importer/test_importer_token_archivo.py::test_un_error_al_leer_no_escapa_ni_deja_el_descriptor'`
  - (M4) quitar `os.O_NOFOLLOW` de las banderas (cae el caso `_enlace`):
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 --rojo 'cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs tests/importer/test_importer_token_archivo.py::test_archivo_invalido_falla_cerrado'`
  - (M5) quitar `os.O_NONBLOCK` de las banderas (el hilo queda colgado y el test cae a los 5 s):
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 --rojo 'cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs tests/importer/test_importer_token_archivo.py::test_una_fifo_no_cuelga_la_peticion'`
  - (M6) guardar el token en una variable del módulo tras la primera lectura válida y devolverla en las siguientes
    llamadas con archivo:
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 --rojo 'cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs tests/importer/test_importer_token_archivo.py::test_rotacion_por_rename_sin_reiniciar'`
  - (M7) quitar `os.O_CLOEXEC` de las banderas:
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 --rojo 'cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs tests/importer/test_importer_token_archivo.py::test_abre_con_nofollow_nonblock_y_cloexec'`
  - (M8) en `api.py`, tomar al crear la app una copia de las dos variables del token
    (`entorno = {k: v for k, v in os.environ.items() if k.startswith("HEFESTO_IMPORTER_TOKEN")}` dentro de
    `create_app`; temporal y sin commit, no es un volcado del entorno del límite (b)) y pasar `token_esperado(entorno)`
    en el handler (se deshace con `git checkout -- data-py/src/hefesto_data/importer/api.py`):
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 --rojo 'cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs tests/importer/test_importer_token_archivo.py::test_ni_el_token_ni_la_ruta_salen_en_respuestas_ni_logs'`
  - (M9) borrar la fixture `autouse` `_sin_token_archivo_del_entorno` de `conftest.py` (se deshace con
    `git checkout -- data-py/tests/importer/conftest.py`):
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 --rojo 'cd data-py && ~/bin/carga-segura import-token -- env HEFESTO_IMPORTER_TOKEN_FILE=/no-existe uv run --locked --offline --all-extras pytest -q -rs tests/importer/test_importer_api.py'`
  - (M10) en el `except` de `token_esperado`, capturar la excepción (`as exc`) y agregar `print(exc)` antes de
    devolver `None` (se deshace con `git checkout -- data-py/src/hefesto_data/importer/token.py`):
    `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 1 --rojo 'cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs tests/importer/test_importer_token_archivo.py::test_una_excepcion_con_token_y_ruta_no_sale_en_respuestas_ni_logs'`
  - Tras M10 y su `git checkout`, `git status --short` sin cambios y se repite el comando «Verde» de arriba, idéntico.
    Si alguna mutación **no** da rojo, no se ajusta el test: `bloqueo.md` con la mutación y la salida, y PARA.

## Tarea final

Cada comando se registra con `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 final '<comando>'`, con el texto exacto, en
este orden y con el árbol limpio sobre el commit de la Tarea 1.
1. `cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs tests/importer` → todos `passed`, ningún `skipped`/`xfailed`.
1b. `cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras pytest -q -rs` → suite completa de `data-py`: 0 `failed`/`error`.
   Línea base medida por el arquitecto el 2026-12-10 sobre `8b0321ca`: exactamente 3 `SKIPPED`, ajenos al importador y
   preexistentes (`tests/test_requerimientos_trozos.py:129` «Sin anonimizador real…» y `tests/test_requerimientos_tsp.py:130`
   y `:136` «HEFESTO_TSP_DIR no configurado»). Esos tres no son bloqueo; cualquier otro `skipped`, `xfailed` o `deselected`
   sí lo es. El rigor «sin skips» del importador lo da el paso 1.
2. `cd data-py && ~/bin/carga-segura import-token-ruff -- uv run --locked --offline --all-extras ruff check . && ~/bin/carga-segura import-token-ruff -- uv run --locked --offline --all-extras ruff format --check .` → sin hallazgos.
3. `cd data-py && ~/bin/carga-segura import-token -- uv run --locked --offline --all-extras mypy` → `Success`.
4. `cd data-py && ~/bin/carga-segura import-token-bandit -- uv run --locked --offline --all-extras bandit -q -r src` → sin hallazgos.
5. `~/bin/carga-segura import-token-pest -- env DB_CONNECTION=sqlite php -d memory_limit=1G vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/ImportadorNoViajaAProyectosTest.php` → 0 fallidos, 0 incompletos, 0 omitidos.
6. `~/bin/carga-segura import-token-gitleaks -- gitleaks dir --no-banner --redact data-py/src/hefesto_data/importer && ~/bin/carga-segura import-token-gitleaks -- gitleaks dir --no-banner --redact data-py/tests/importer/test_importer_token_archivo.py` → `no leaks found`.
7. `~/bin/carga-segura import-token-fuzzer -- red-team-fuzzer --base 8b0321ca .` → salida 0 (solo el diff contra la base;
   línea base medida el 2026-12-10 sobre `8b0321ca`: «sin hallazgos en las reglas estáticas», exit 0).
8. `bash -c "for f in data-py/src/hefesto_data/importer/token.py data-py/src/hefesto_data/importer/api.py; do ~/bin/carga-segura import-token-patrones -- universal-pattern-detector --with-semgrep --todo \$f > /tmp/upd-itr2.out 2>&1; cat /tmp/upd-itr2.out; grep -qE \"Alcance:.* 1 archivos analizados\" /tmp/upd-itr2.out || exit 2; grep -qE \"Hallazgos: 0 ALTO, 0 MEDIO\" /tmp/upd-itr2.out || exit 1; done"` → salida 0:
   ningún hallazgo ALTO ni MEDIO en los dos archivos (el detector sale 0 aunque encuentre algo, por eso se lee su
   línea `Hallazgos:`; y no se usa `grep ALTO` suelto porque imprime «0 ALTO»). Los BAJO que propongan un patrón se
   anotan y no se siguen (decisión de `## Patrones de diseño`). Línea base de `api.py` sobre `8b0321ca`: «0 ALTO, 0 MEDIO,
   2 BAJO». Si sale 1 o 2: `bloqueo.md` y PARAR.

## Final remoto (lo corre el arquitecto tras el push, no el constructor)

El arquitecto empuja `feature/import-token-archivo`, abre la PR a `develop` y registra la suite completa de GitHub sobre
el commit publicado (jobs relevantes: `Tests, tipos y seguridad del motor de datos` de `data-py.yml`, `Pint + Pest` y
`Secretos (gitleaks)` de `ci.yml`, `generador.yml`, `integracion-nucleo.yml`, `motor-declarativo.yml`):
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-token-archivo-r3 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'
```
`ci-github.sh` agrupa por nombre y exige todos los checks en verde (un cancelado no cuenta como verde). Si sale ≠ 0, el
arquitecto escribe `bloqueo.md` con el job y el test que fallan y re-planifica con `-r4` (slug `import-token-archivo-r4`).

## Fuera de alcance

- **Imagen, servidor (`uvicorn`) y puerto de `extract-ir`**: no son parte de este plan; los fija quien construya la imagen,
  coordinado con `rescate-compose-extract-ir` e infra.
- **El compose y el archivo del token** (dueño 10001, grupo 10010, `0440`, rotación por `rename`): carril
  `rescate-compose-extract-ir` e infra-contabo.
- **Dueño del archivo**: la regla mira el modo, no el uid/gid; lo fija infra y lo vigila su candado.
- **`O_NOFOLLOW` solo protege el último componente** de la ruta: los directorios intermedios los controla el montaje
  de solo lectura del compose.
- **Retirar `HEFESTO_IMPORTER_TOKEN`** (variable plana): sigue para desarrollo y los tests de hoy; su retiro es otra
  decisión.
- **Comparar el token sin decodificar a texto** u otros cambios de `hmac.compare_digest`: no cambian.
- **Pruebas fuera de Linux**: `test_no_deja_descriptores_abiertos` usa `/proc/self/fd`; el CI y el Xeon son Linux.

## Respuesta a la crítica (opus, 3-dic)

Crítica de opus (`critica-import-token-archivo.txt`, 2026-12-03), 7 objeciones, contrastadas con el código del worktree:

1. **Ruta relativa no aislada — corregida.** Cierto: `_relativa` devolvía `"token"` relativo a `data-py/`, donde no
   existe, y `os.open` fallaba igual. Sale del parametrizado; `test_ruta_relativa_falla_cerrado` hace `chdir` a
   `tmp_path`, comprueba que la absoluta da el token y que la relativa da `None`. Mutación M1.
2. **Directorio rechazado por la máscara — corregida, con un ajuste.** Cierto: `0o700 & 0o137 = 0o100`. El directorio
   pasa a `0o400` (pasa `0o7137`). Pero la crítica tiene razón en que un directorio real tampoco aísla `S_ISREG`
   (`os.read` lanza `IsADirectoryError` → `None`), y una FIFO cae por tamaño 0. En vez de declararlo fuera de alcance,
   `test_lo_que_no_es_archivo_regular_falla_cerrado` parchea `os.fstat` para que un archivo válido se vea como
   dispositivo `0400` con tamaño válido: solo `S_ISREG` lo rechaza. Mutación M2.
3. **Cierre del descriptor sin test — corregida.** `test_no_deja_descriptores_abiertos` (válido, `0644`, grande, no
   ASCII) y el test de error de lectura cuentan `/proc/self/fd` antes y después. Mutación M3.
4. **`delenv` incompleto — corregida.** Fixture `autouse` en `tests/importer/conftest.py`; se retira el cambio a
   `test_importer_api.py`; `conftest.py` entra en las rutas permitidas y `collect_ignore_glob` no se toca. Se agrega
   el verde con `HEFESTO_IMPORTER_TOKEN_FILE=/no-existe` en el entorno, que la prueba. Precisión: la fixture de
   `test_importer_sin_valores.py` está en `:117-121` (la crítica citó `:118`, dentro de ella).
5. **Mutación inútil — corregida.** Se elimina la mutación de la máscara (la delataba el literal). Seis mutaciones
   M1–M6, cada una con su `--rojo` sobre el id del test que la detecta: `isabs`, `S_ISREG` y cierre (las tres
   pedidas), más `O_NOFOLLOW`, `O_NONBLOCK` y caché (las de la crítica).
6. **Precondiciones desactualizadas — corregida.** `HEAD` ya no es `9b927c66`; se cita el commit de este plan con padre
   `d1655440`, y `origin` = `61c0f551` (= `headRefOid` del PR). `.venv` no existe (confirmado): `uv sync` lo hace el
   arquitecto antes de sellar, y el constructor tiene prohibido `uv sync`.
7. **Bits especiales — corregida (decisión: rechazarlos).** `MASCARA_PROHIBIDA = 0o7137`; `0o4400`, `0o2440` y
   `0o1400` entran en `MODOS_RECHAZADOS`; la prueba de la regla, la tabla, el README y su test usan `0o7137`.
   `_escribir` comprueba que el modo quedó puesto, para que un bit descartado por el sistema no dé un caso falso.

Además, fuera de la crítica: el commit del constructor ya no desactiva los hooks (ahora
`git -c core.fsmonitor=false commit --only -- <rutas>`, con `## Hooks omitidos: ninguno`), se agrega
`## Datos de cliente: no` (su falta hizo que gemini, copilot y deepseek omitieran la crítica), todo lo pesado va por
`carga-segura`, y se agrega el final remoto.

## Respuesta a la crítica (Codex, 4-dic)

agy sin sesión, 4-dic. Por excepción de Brain criticó Codex y el plan se sella con ARQ_CRITICA_PLAN=0.

Veredicto literal en `.superpowers/minimax/import-token-archivo/critica-codex.txt`. Las 10 se comprobaron contra el
código del worktree y son reales:

| # | Objeción | Resultado y motivo |
|---|---|---|
| 1 | `api.py` necesita importar `token_esperado` y solo se permitían `:1-6` y `:61-63` | **Corregida.** Cierto: imports en `api.py:8-21`, sin ese import. Se permite una línea de import tras `:21`, con su texto exacto. |
| 2 | `$S` sin definir | **Corregida.** Precondición 0 fija `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`; todos los comandos usan `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`. |
| 3 | `bandit`, `gitleaks` y `ruff` fuera de `carga-segura` | **Corregida.** Decisión: todo comando de verificación va por `carga-segura`, sin excepciones por «liviano»; los pasos con `&&` llevan un `carga-segura` por comando, en serie. |
| 4 | El test de logs no provoca ningún error con secretos | **Corregida.** Test nuevo que hace fallar `os.open` (solo para la ruta del token) con `OSError` y `ValueError` cuyo mensaje lleva token y ruta: 503 con el cuerpo completo y `caplog` sin token ni ruta. |
| 5 | «Nunca lanza» sin probar en `fstat` | **Corregida.** `fstat` que lanza `OSError` y `ValueError`, y el test de `read` ahora prueba ambas: `None` y mismo recuento de descriptores. |
| 6 | `O_CLOEXEC` sin probar | **Corregida.** Test que registra las banderas de `os.open` y exige `O_NOFOLLOW`, `O_NONBLOCK` y `O_CLOEXEC`, sin escritura; mutación M7. (Python ya abre no heredable por PEP 446; el test fija el requisito igual.) |
| 7 | Sin límite exacto ni lectura sobredimensionada | **Corregida.** Archivo de exactamente `MAX_TOKEN_BYTES` se acepta; `os.read` parcheado que devuelve `MAX_TOKEN_BYTES + 1` se rechaza y se comprueba que se pidió ese tamaño. |
| 8 | 503 solo por status | **Corregida.** `NO_CONFIGURADO` con código, mensaje y `errores` (`api.py:37-48`); se compara el cuerpo entero en modo inválido, las dos variables, archivo desaparecido y excepción. |
| 9 | README comprobado por palabras sueltas | **Corregida.** El bloque del README es literal y un test nuevo exige siete cláusulas: exclusividad, relectura por petición, rotación por `rename`, máscara, bits especiales, ejemplo `0440` y 503 con archivo inválido. |
| 10 | Commit sin comando ni salida esperada | **Corregida.** `git add` y `git commit --only` completos con las seis rutas y mensaje, más `show --stat` y `status --short` esperados. |

Los comandos de `verificar.sh` no llevan comillas simples anidadas: las aserciones complejas viven en tests de pytest, no en
`verificar.sh … '<cmd>'`.

## Sellado forzado (César, 10-dic) — re-sello tras pérdida del estado

El estado del arnés se borró a las ~16:53 antes de construir. Re-sello con una ronda de crítica Opus (autorizada por
César), 3 objeciones y un punto menor, resueltos en este plan antes de sellar:
1. `$S` no sobrevive entre llamadas a Bash del constructor → todos los comandos usan la ruta absoluta de `verificar.sh`.
2. M8 chocaba con el límite (b) (`dict(os.environ)`) → M8 copia solo las dos variables del token.
3. «Nunca `print`» sin test → `test_una_excepcion_con_token_y_ruta_no_sale_en_respuestas_ni_logs` revisa también
   `capsys` (stdout y stderr) y se agrega la mutación M10 (`print(exc)` en el `except`).
Punto menor no aplicado: el docstring dice «Sin token válido todo (salvo health) responde 503» y un bearer incorrecto da
401. Se deja: la frase habla del token configurado en el servidor y reescribirla obliga a rehacer el corte de líneas
del literal (E501). Se sella con `ARQ_CRITICA_PLAN=0`.

PLAN_LISTO
