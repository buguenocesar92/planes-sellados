# po-ci-lock: instalación del CI reproducible y verificada por hash

Hallazgo de auditoría B-4. Rama `feature/po-ci-lock` desde `origin/develop` = `f65adde`. Worktree
`/home/cesar/.local/share/ai-worktrees/po-ci-lock`, `.venv` con `[dev,mcp]` ya instalado.

## Diagnóstico

- `.github/workflows/ci.yml:22`: `.venv/bin/pip install --quiet --upgrade pip` instala la última versión de pip
  que publique PyPI en ese momento, sin versión ni hash.
- `.github/workflows/ci.yml:23`: `.venv/bin/pip install --quiet -e ".[dev,mcp]"` resuelve contra PyPI en
  cada corrida. Lo único fijado son las dependencias directas con `==` en `pyproject.toml`; nada se verifica por hash.
- `pyproject.toml:22`: `dev = ["pytest>=8", "ruff==0.12.12"]`: `pytest` queda abierto (hoy resuelve 9.2.0).
- `pyproject.toml:24`: `mcp = ["mcp==2.3.0"]`: sus transitivas (pydantic, starlette, uvicorn, httpx2, cryptography,
  pyjwt, jsonschema…, unas 30) quedan libres.
- `pyproject.toml:2`: `requires = ["hatchling"]` sin fijar; con aislamiento de build, pip baja el hatchling más
  reciente en cada corrida.
- `tests/test_ci.py:8-17`: solo comprueba que no se usa `--global` y que hay identidad git por entorno.
- `README.md:154-169` ("Desarrollo y tests"): no habla de ningún lock.

### Lo que el arquitecto validó en el host (2026-11-23)

`uv 0.13.5 (x86_64-unknown-linux-gnu)` y `python3` = 3.12.3 (igual que las VMs, Ubuntu 24.04). Prototipo en
`/tmp/claude-1000/-home-cesar-Dev/5d08fb23-05de-4ce1-a304-bd75d64b52d2/scratchpad/ci-lock-proto/`:

1. El comando que pide la tarea (`uv pip compile pyproject.toml --extra dev --extra mcp --generate-hashes
   --python-version 3.12 -o requirements-ci.txt`) funciona y fija 38 paquetes, pero **no incluye ni hatchling ni pip**:
   `uv pip compile` no lee `[build-system]`. Por eso el lock se compila con un segundo archivo de entrada,
   `requirements-build.in` (`editables`, `hatchling`, `pip`). Resultado: 43 paquetes, 583 hashes.
2. **Hace falta `editables`**: con `pip install --no-build-isolation -e .`, hatchling 1.33.0 falla con
   `ModuleNotFoundError: No module named 'editables'` porque el `force-include` de `pyproject.toml:33-34` lo obliga al
   modo de detección del build editable. Con `editables==0.6` en el lock, funciona.
3. `--python-platform x86_64-unknown-linux-gnu` da el mismo conjunto que el host y fija el resultado aunque se
   regenere desde otra máquina. `--custom-compile-command scripts/actualizar_lock.sh` deja ese texto en la cabecera
   del archivo, sin rutas absolutas. Los comentarios `# via` usan las rutas tal como se pasaron: el script tiene que
   correr desde la raíz del repo y con rutas relativas.
4. La secuencia del CI, probada en un venv `python3 -m venv` (arranca con pip 24.0 de Ubuntu):
   ```
   .venv/bin/pip install --quiet --require-hashes --no-deps --only-binary :all: -r requirements-ci.txt   # rc=0, pip pasa a 26.3
   .venv/bin/pip install --quiet --no-index --no-deps --no-build-isolation -e .                           # rc=0, sin red
   .venv/bin/pip check                                                                                   # No broken requirements found.
   .venv/bin/pytest -q -x tests/test_licencia.py                                                         # 4 passed
   ```
   `--no-index` en el segundo paso demuestra que instalar el paquete no toca la red. `--only-binary :all:` impide
   compilar un sdist (eso pediría backends de build fuera del lock): todos los paquetes tienen wheel para cp312 linux.
   `--no-deps` más `pip check` detectan una transitiva que falte en el lock en vez de bajarla.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: es configuración de CI, un archivo de lock generado, un script de
shell de cuatro líneas útiles y tests de contrato sobre texto. No hay jerarquía de objetos, variación de
comportamiento ni acoplamiento que un patrón resuelva. Agregar uno sería sobreingeniería.

## Tarea 1: lock con hashes, archivo de build y script para regenerarlo

**Archivos**: `requirements-build.in` (nuevo), `requirements-ci.txt` (nuevo, generado), `scripts/actualizar_lock.sh`
(nuevo, ejecutable), `tests/test_lock_ci.py` (nuevo).

**Especificación**

- `requirements-build.in`, exactamente (comentario + tres nombres sin versión; el lock fija la versión):
  ```
  # Backend de build y pip para el CI: uv pip compile no lee [build-system] de pyproject.toml.
  # editables: hatchling lo necesita para `pip install --no-build-isolation -e .` (force-include).
  editables
  hatchling
  pip
  ```
- `scripts/actualizar_lock.sh` (modo 755), estilo de `scripts/install_cd.sh` (cabecera de comentario + `set -euo pipefail`):
  ```bash
  #!/usr/bin/env bash
  # actualizar_lock.sh: regenera requirements-ci.txt, el lock con hashes que instala el CI.
  #
  # Compila pyproject.toml (extras dev y mcp) más requirements-build.in (backend de build y pip)
  # para Python 3.12 en Linux x86_64, que es lo que corren las VMs del CI. Corre desde la raíz
  # del repo con rutas relativas para que el lock no guarde rutas absolutas. Necesita uv y red.
  # Los argumentos extra pasan a uv (p. ej. --upgrade para subir también las transitivas).
  set -euo pipefail

  cd "$(dirname "$0")/.."
  "${UV:-uv}" pip compile pyproject.toml requirements-build.in \
    --extra dev --extra mcp \
    --generate-hashes \
    --python-version 3.12 \
    --python-platform x86_64-unknown-linux-gnu \
    --custom-compile-command scripts/actualizar_lock.sh \
    -o requirements-ci.txt \
    "$@"
  ```
- `requirements-ci.txt`: se genera corriendo `bash scripts/actualizar_lock.sh` en el worktree (el host tiene uv 0.13.5 y
  red). **No se edita a mano.** Se commitea tal como sale. Debe quedar con `mcp==2.3.0`, `ruff==0.12.12`,
  `tree-sitter==0.26.1`, `hatchling==`, `editables==` y `pip==`, todos con `--hash=sha256:`.
- La Tarea 1 no toca `ci.yml`. El test que exige `--require-hashes` en el CI va en la Tarea 2.

**Tests** (`tests/test_lock_ci.py`, completo):

```python
"""requirements-ci.txt corresponde a pyproject.toml y cada paquete va fijado y con hash (sin red)."""

import re
import subprocess
import tomllib
from pathlib import Path

import pytest
from packaging.requirements import Requirement
from packaging.utils import canonicalize_name
from packaging.version import Version

RAIZ = Path(__file__).resolve().parents[1]
LOCK = RAIZ / "requirements-ci.txt"
BUILD_IN = RAIZ / "requirements-build.in"
PYPROJECT = RAIZ / "pyproject.toml"
SCRIPT = RAIZ / "scripts" / "actualizar_lock.sh"

FIJADO = re.compile(r"([A-Za-z0-9][A-Za-z0-9._-]*)==([A-Za-z0-9.+!_-]+)\s*\\?")
HASH = re.compile(r"--hash=sha256:[0-9a-f]{64}\s*\\?")


def _fijados() -> dict[str, dict]:
    """{nombre canónico: {"version": str, "hashes": int}}; falla ante una línea que no sea `nombre==versión`."""
    fijados: dict[str, dict] = {}
    actual = None
    for linea in LOCK.read_text(encoding="utf-8").splitlines():
        limpia = linea.strip()
        if not limpia or limpia.startswith("#"):
            continue
        if not linea[0].isspace():
            m = FIJADO.fullmatch(limpia)
            assert m, f"requisito sin fijar con == (o con marcador) en el lock: {linea!r}"
            actual = canonicalize_name(m[1])
            fijados[actual] = {"version": m[2], "hashes": 0}
        else:
            assert actual is not None, f"línea indentada antes del primer requisito: {linea!r}"
            assert HASH.fullmatch(limpia), f"línea inesperada en el lock: {linea!r}"
            fijados[actual]["hashes"] += 1
    return fijados


def _declarados() -> list[str]:
    datos = tomllib.loads(PYPROJECT.read_text(encoding="utf-8"))
    extras = datos["project"]["optional-dependencies"]
    build = [linea.strip() for linea in BUILD_IN.read_text(encoding="utf-8").splitlines()
             if linea.strip() and not linea.strip().startswith("#")]
    return [*datos["project"]["dependencies"], *extras["dev"], *extras["mcp"],
            *datos["build-system"]["requires"], *build]


def test_el_lock_existe_y_no_esta_vacio():
    assert LOCK.is_file()
    assert len(_fijados()) >= 10


def test_cada_paquete_del_lock_tiene_al_menos_un_hash():
    sin_hash = [nombre for nombre, dato in _fijados().items() if dato["hashes"] == 0]
    assert sin_hash == []


def test_cada_dependencia_declarada_esta_fijada_y_cumple_su_especificador():
    fijados = _fijados()
    for texto in _declarados():
        req = Requirement(texto)
        nombre = canonicalize_name(req.name)
        assert nombre in fijados, f"{texto} está declarada pero no está en requirements-ci.txt"
        version = Version(fijados[nombre]["version"])
        assert req.specifier.contains(version, prereleases=True), (
            f"{texto} no se cumple con {nombre}=={version}: regenera con scripts/actualizar_lock.sh")


@pytest.mark.parametrize("paquete", ["pip", "hatchling", "editables", "mcp", "pytest", "ruff"])
def test_el_lock_trae_el_backend_de_build_pip_y_los_extras(paquete):
    assert paquete in _fijados()


def test_el_lock_no_guarda_rutas_absolutas_y_cita_el_script():
    texto = LOCK.read_text(encoding="utf-8")
    assert "/home/" not in texto and "/tmp/" not in texto
    assert "#    scripts/actualizar_lock.sh" in texto


def test_requirements_build_in_lista_el_backend_de_build():
    nombres = {canonicalize_name(Requirement(t).name) for t in _declarados()[-3:]}
    assert nombres == {"editables", "hatchling", "pip"}


def test_actualizar_lock_es_ejecutable():
    assert SCRIPT.is_file()
    assert SCRIPT.stat().st_mode & 0o111


def test_actualizar_lock_llama_a_uv_desde_la_raiz_con_hashes_y_python_312(tmp_path):
    registro = tmp_path / "uv.log"
    uv_falso = tmp_path / "uv"
    uv_falso.write_text('#!/bin/bash\nprintf "%s\\n" "$PWD" "$@" > "$UV_LOG"\nexit 0\n')
    uv_falso.chmod(0o755)
    p = subprocess.run(["bash", str(SCRIPT), "--upgrade"], capture_output=True, text=True, timeout=60,
                       env={"PATH": "/usr/bin:/bin", "UV": str(uv_falso), "UV_LOG": str(registro)})
    assert p.returncode == 0, p.stderr
    lineas = registro.read_text().splitlines()
    assert lineas[0] == str(RAIZ)
    args = lineas[1:]
    assert args[:4] == ["pip", "compile", "pyproject.toml", "requirements-build.in"]
    for par in (["--extra", "dev"], ["--extra", "mcp"], ["--python-version", "3.12"],
                ["--python-platform", "x86_64-unknown-linux-gnu"],
                ["--custom-compile-command", "scripts/actualizar_lock.sh"], ["-o", "requirements-ci.txt"]):
        assert any(args[j:j + 2] == par for j in range(len(args))), par
    assert "--generate-hashes" in args
    assert args[-1] == "--upgrade"


def test_actualizar_lock_falla_si_uv_falla(tmp_path):
    uv_falso = tmp_path / "uv"
    uv_falso.write_text("#!/bin/bash\nexit 7\n")
    uv_falso.chmod(0o755)
    p = subprocess.run(["bash", str(SCRIPT)], capture_output=True, text=True, timeout=60,
                       env={"PATH": "/usr/bin:/bin", "UV": str(uv_falso)})
    assert p.returncode == 7
```

Rojo: `.venv/bin/pytest -q tests/test_lock_ci.py` falla porque no existen el lock, `requirements-build.in` ni el
script. Verde: crear los dos archivos, el script y correr `bash scripts/actualizar_lock.sh`.

**Verificación**:
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-ci-lock 1 --rojo '.venv/bin/pytest -q tests/test_lock_ci.py'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-ci-lock 1 '.venv/bin/pytest -q tests/test_lock_ci.py && shellcheck scripts/actualizar_lock.sh'
```
Commit: `git commit --only -- requirements-build.in requirements-ci.txt scripts/actualizar_lock.sh tests/test_lock_ci.py`
(mensaje en español: lock con hashes para el CI, B-4).

## Tarea 2: el CI instala solo desde el lock

**Archivos**: `.github/workflows/ci.yml`, `tests/test_ci.py`.

**Especificación**

- Reemplazar `ci.yml:22-23` (las dos líneas `pip install`) por, en este orden y dentro del mismo paso `Entorno`
  (se mantienen `python3 --version` y `python3 -m venv .venv`):
  ```yaml
            .venv/bin/pip install --quiet --require-hashes --no-deps --only-binary :all: -r requirements-ci.txt
            .venv/bin/pip install --quiet --no-index --no-deps --no-build-isolation -e .
            .venv/bin/pip check
  ```
- Desaparece `--upgrade pip`: pip queda fijado y con hash en el lock, y la primera línea lo instala.
- No cambia nada más: `on`, `permissions: contents: read`, `concurrency`, `runs-on`, `timeout-minutes`, checkout fijado
  por SHA `3d3c42e5aac5ba805825da76410c181273ba90b1` con `persist-credentials: false`, los pasos Ruff y Tests, y el bloque
  `env` (`PO_FACTOR_TIEMPO: "3"` y las cuatro `GIT_*`). No usar `--global` en ningún lado (lo prohíbe `tests/test_ci.py:11`).

**Tests**: agregar al final de `tests/test_ci.py` (sin tocar los dos tests que ya hay):

```python
def test_ci_instala_solo_desde_el_lock_con_hashes():
    texto = CI.read_text(encoding="utf-8")
    assert ("pip install --quiet --require-hashes --no-deps --only-binary :all: -r requirements-ci.txt"
            in texto)
    assert "pip install --quiet --no-index --no-deps --no-build-isolation -e ." in texto
    assert ".venv/bin/pip check" in texto


def test_ci_no_resuelve_fuera_del_lock():
    texto = CI.read_text(encoding="utf-8")
    assert "--upgrade" not in texto
    assert '".[dev,mcp]"' not in texto
    assert texto.count("pip install") == 2
    for linea in texto.splitlines():
        if "pip install" in linea:
            assert "--no-deps" in linea, linea


def test_ci_instala_el_lock_antes_que_el_paquete():
    texto = CI.read_text(encoding="utf-8")
    assert texto.index("-r requirements-ci.txt") < texto.index("--no-build-isolation -e .")


def test_ci_conserva_permisos_checkout_fijado_y_factor_de_tiempo():
    texto = CI.read_text(encoding="utf-8")
    assert "permissions:\n  contents: read" in texto
    assert re.search(r"uses: actions/checkout@[0-9a-f]{40}\b", texto)
    assert "persist-credentials: false" in texto
    assert 'PO_FACTOR_TIEMPO: "3"' in texto
```

Agregar `import re` arriba de `tests/test_ci.py` (junto a `from pathlib import Path`, orden alfabético de stdlib).

Rojo: los tres primeros tests nuevos fallan con el `ci.yml` actual; el cuarto pasa desde antes y protege lo que ya
existe. Verde: editar `ci.yml`.

**Verificación**:
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-ci-lock 2 --rojo '.venv/bin/pytest -q tests/test_ci.py'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-ci-lock 2 '.venv/bin/pytest -q tests/test_ci.py tests/test_lock_ci.py'
```
Commit: `git commit --only -- .github/workflows/ci.yml tests/test_ci.py`.

## Tarea 3: README documenta cómo regenerar el lock

**Archivos**: `README.md`, `tests/test_lock_ci.py`.

**Especificación**

- En `README.md`, sección `## Desarrollo y tests` (línea 154), después del párrafo de `PO_FACTOR_TIEMPO` (termina en
  la línea 169, "No la exportes en tu entorno local o los topes se aflojan.") y antes de la sección siguiente si la hay,
  agregar:

  ````markdown
  ### Dependencias fijadas del CI

  El CI no resuelve dependencias: instala `requirements-ci.txt`, donde cada paquete va fijado con `==` y verificado
  por hash (`pip install --require-hashes --no-deps --only-binary :all:`). El lock incluye `pip` y el backend de
  build (`hatchling` y `editables`, listados en `requirements-build.in`), así que el paquete se instala después con
  `--no-index --no-deps --no-build-isolation`, sin tocar la red. `pip check` confirma que no falte ninguna transitiva.

  Tras cambiar una dependencia en `pyproject.toml` o en `requirements-build.in`, regenera el lock y commitéalo junto
  con el cambio (hace falta `uv` y red):

  ```bash
  scripts/actualizar_lock.sh            # mismas versiones si siguen cumpliendo lo declarado
  scripts/actualizar_lock.sh --upgrade  # además sube las transitivas a su última versión
  ```

  `tests/test_lock_ci.py` falla si una dependencia declarada no está fijada o con hash en el lock, o si no cumple su
  especificador.
  ````
- **No escribir la palabra `patron-oportuno` en este bloque**: `tests/test_readme.py` analiza cada invocación de la CLI
  que aparezca en el README y exige que sus opciones existan.

**Tests**: agregar al final de `tests/test_lock_ci.py`:

```python
def test_readme_explica_como_regenerar_el_lock():
    readme = (RAIZ / "README.md").read_text(encoding="utf-8")
    seccion = readme.split("## Desarrollo y tests", 1)[1]
    siguiente = re.search(r"^## ", seccion, flags=re.MULTILINE)
    if siguiente:
        seccion = seccion[: siguiente.start()]
    for texto in ("scripts/actualizar_lock.sh", "requirements-ci.txt", "requirements-build.in", "--require-hashes"):
        assert texto in seccion, texto
```

Rojo: el test nuevo falla. Verde: editar el README. `tests/test_readme.py` y `tests/test_readme_licencia.py` deben
seguir verdes.

**Verificación**:
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-ci-lock 3 --rojo '.venv/bin/pytest -q tests/test_lock_ci.py::test_readme_explica_como_regenerar_el_lock'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-ci-lock 3 '.venv/bin/pytest -q tests/test_lock_ci.py tests/test_readme.py tests/test_readme_licencia.py'
```
Commit: `git commit --only -- README.md tests/test_lock_ci.py`.

## Tarea final

Desde la raíz del worktree, cada comando con `verificar.sh po-ci-lock final`:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-ci-lock final 'uv pip install --python .venv -e ".[dev,mcp]" && .venv/bin/pytest -q'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-ci-lock final '.venv/bin/ruff check src tests scripts'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-ci-lock final 'shellcheck scripts/*.sh'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-ci-lock final 'red-team-fuzzer --base f65adde .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-ci-lock final 'universal-pattern-detector --with-semgrep --base f65adde .'
```

Además, reproducir la instalación del CI en un venv limpio fuera del repo (prueba de que el lock alcanza):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh po-ci-lock final 'd=$(mktemp -d) && python3 -m venv "$d/v" && "$d/v/bin/pip" install --quiet --require-hashes --no-deps --only-binary :all: -r requirements-ci.txt && "$d/v/bin/pip" install --quiet --no-index --no-deps --no-build-isolation -e . && "$d/v/bin/pip" check && "$d/v/bin/pytest" -q -x tests/test_licencia.py tests/test_lock_ci.py'
```

Nota: ese `pip install -e .` en el venv temporal registra el paquete apuntando al worktree, pero no escribe nada en
él. Después de esa prueba, el `.venv` del worktree no cambia.

## Fuera de alcance

- Fijar `hatchling` en `[build-system].requires` de `pyproject.toml` y cerrar `pytest>=8`: el lock ya fija ambos en el
  CI. Las instalaciones locales con `uv pip install -e ".[dev,mcp]"` siguen resolviendo libremente, a propósito.
- Lock universal (`--universal`) o para otras versiones de Python o plataformas: el CI solo corre 3.12 en Linux x86_64.
- Migrar a `uv sync`/`uv.lock` o instalar uv en las VMs del CI: se usa el pip del sistema.
- Dependabot o Renovate para el lock: el repo no tiene `.github/dependabot.yml`.
- Instalar en el CI con el paquete no editable (sin `-e`), o quitar `editables`.
- Comprobar en los tests que el lock sea la clausura transitiva exacta de una resolución nueva: eso necesita red.
  `pip check` en el CI cubre que no falte ninguna transitiva.
- Cambios en `cd_deploy.sh`, `install_cd.sh` o el resto del workflow.

PLAN_LISTO
