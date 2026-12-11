# Plan r2: vig-sin-camara — entorno mínimo en los tests y CI local equivalente a GitHub

Repo: `buguenocesar92/vigilancia-ia` (personal/Hefesto). Rama `fix/vig-sin-camara`, worktree
`~/ai-worktrees/vigilancia-ia-sin-camara`, PR #3 a `main`. Parte de `cc1bb92` (HEAD de la rama, tarea del slug
`vig-sin-camara` ya commiteada y aprobada en el fondo por la revisión 2). Este r2 resuelve solo las dos objeciones de
`.superpowers/minimax/vig-sin-camara/revision-2.md`.

## Datos de cliente: no

No hay datos de clientes ni personales: se cambian tests de infraestructura y se registra evidencia de CI.

## Diagnóstico

- **Objeción (a), secreto en la evidencia.** `tests/test_infra.py:431` (`_levantar`) y `:478` (`_levantar_con`)
  arman el ambiente del subproceso con `dict(os.environ, PATH=...)`. Cuando un test falla con el traceback por defecto
  (`long`), pytest imprime los argumentos de cada frame (`Popen._execute_child(..., env=...)`) y la reescritura de
  `assert` muestra los valores de las expresiones que contienen `env` (p. ej. `tests/test_infra.py:296,299`); así ese dict completo (con los secretos de la sesión, p. ej. `ANTHROPIC_AUTH_TOKEN`) quedó en
  `verificacion.txt` del slug anterior (redactado el 10-dic, ver `vig-sin-camara/redaccion-secreto-20261210.md`).
  El mismo patrón está en `tests/test_infra.py:22` (`compose_config`), `:148` (`run_detect`), `:177`, `:202`,
  `:244` (`_env_sin_bind_ip` copia `os.environ.items()`), `:308` y `:375`. Las 10 llamadas a `subprocess.run` del
  archivo ya pasan `env=` (líneas 23, 151, 176, 201, 256, 277, 310, 376, 432, 481).
- **Objeción (b), la CI local no era la de GitHub.** `.github/workflows/ci.yml:23-45`: Python 3.11,
  `pip install -r detector/requirements-test.txt -r tests/requirements.txt shellcheck-py==0.11.0.1`,
  `VIG_CI_PYTHON=python bash scripts/ci.sh .` y `shellcheck scripts/*.sh`. La reproducción anterior corrió con
  Python 3.14 y `/usr/bin/shellcheck`.
- **Causa del rojo en GitHub (no es el diff):** runs 48648884560 (pull_request) y 48648866483 (push) sobre
  `cc1bb92`, job 149518525715 con 0 pasos; anotación: «The job was not started because recent account payments
  have failed or your spending limit needs to be increased». Facturación de Actions de la cuenta. `main` no tiene
  protección de rama (API 404 «Branch not protected»). César aceptó la CI local como evidencia (10-dic); va
  documentado en `compuerta-apagada-20261210.md` de este slug.
- Python 3.11 disponible con uv: `uv python find 3.11` (CPython 3.11.15 instalado por uv).
  `.venv/` ya está en `.gitignore:4`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un helper de tres líneas que reemplaza una copia de
  diccionario; no hay variantes ni acoplamiento que justifique un patrón.

## Tarea 1: entorno mínimo explícito en `tests/test_infra.py` y test candado

Archivo único: `tests/test_infra.py`. No tocar ningún otro archivo del repo.

Preparación (no se commitea; `.venv/` está ignorado), en la raíz del worktree:
```
uv venv --seed --python 3.11 .venv
uv pip install --python .venv/bin/python -r detector/requirements-test.txt -r tests/requirements.txt shellcheck-py==0.11.0.1
```
Prohibido crear el venv en `/tmp` y prohibido `--break-system-packages`.

**Todo comando de verificación** de este plan corre con entorno limpio, así (la variable `E` es solo notación del
plan; en el comando va escrito entero):
`env -i PATH="$PWD/.venv/bin:/usr/local/bin:/usr/bin:/bin" HOME="$HOME" <comando>`
Así ni un volcado de pytest puede llevar secretos a la evidencia.

1. Helper nuevo, justo después de la lista `REQUIRED_ENV` (antes de `def compose_config`), exacto:
```python
def _entorno_minimo(**extra):
    """Entorno explícito para un subproceso: PATH, HOME y solo lo que el test pide.

    Nunca copiar os.environ: al fallar un test, pytest imprime los argumentos y valores del
    traceback y la evidencia guardaría los secretos de la sesión (incidente del 10-dic-2026).
    """
    env = {"PATH": os.environ["PATH"], "HOME": os.environ.get("HOME", "/nonexistent")}
    env.update(extra)
    return env
```
2. Reemplazos (mismo comportamiento, sin copiar `os.environ`):
   - `:22` → `env = _entorno_minimo(TAILSCALE_BIND_IP=TS_IP)`
   - `:148-149` → `env = _entorno_minimo(VIG_SYSFS_V4L=str(v4l), VIG_ASOUND_CARDS=str(asound), VIG_TS_IP=TS_IP, VIG_PROJECT_DIR=str(work))`
   - `:177-179` → `env=_entorno_minimo(VIG_SYSFS_V4L=str(tmp_path / "v4l"), VIG_ASOUND_CARDS=str(tmp_path / "cards"), VIG_TS_IP=TS_IP, VIG_PROJECT_DIR=str(work)),`
   - `:202-203` → `env=_entorno_minimo(VIG_SYSFS_V4L=str(v4l), VIG_ASOUND_CARDS=str(asound), VIG_TS_IP=TS_IP, VIG_PROJECT_DIR=str(work)),`
   - `:244` (`_env_sin_bind_ip`) → `return _entorno_minimo()` (conserva el nombre de la función). `_fakes` (`:269-270`) no se modifica.
   - `:308` y `:375` → `env = _entorno_minimo(HOME=str(tmp_path / "home"), PATH=f"{bin_dir}:{os.environ['PATH']}")`
   - `:431` → `env = _entorno_minimo(PATH=f"{bin_dir}:{os.environ['PATH']}")`
   - `:478` → `env = _entorno_minimo(PATH=f"{bin_dir}:{os.environ['PATH']}", **(entorno_extra or {}))`
   Si un test existente falla por falta de otra variable de entorno: no ampliar `permitidas` ni leer `os.environ`.
   Detenerse y dejarlo en `.superpowers/minimax/vig-sin-camara-r2/bloqueo.md` con el nombre de la variable, sin su valor.
3. Tests de aceptación nuevos, al final del archivo, exactos:
```python
# Candado del incidente del 10-dic-2026: un subproceso que heredaba el entorno completo del proceso hizo que
# pytest volcara los secretos de la sesión en la evidencia. Solo se permite leer PATH y HOME.
def test_candado_ningun_subproceso_copia_el_entorno_completo():
    import ast

    arbol = ast.parse((ROOT / "tests" / "test_infra.py").read_text())
    padres = {hijo: nodo for nodo in ast.walk(arbol) for hijo in ast.iter_child_nodes(nodo)}
    permitidas = {"PATH", "HOME"}
    malos = []
    for nodo in ast.walk(arbol):
        if isinstance(nodo, ast.Import) and any(a.name in ("os", "subprocess") and a.asname for a in nodo.names):
            malos.append(("alias", nodo.lineno))
        if isinstance(nodo, ast.ImportFrom) and nodo.module == "subprocess":
            malos.append(("from subprocess", nodo.lineno))
        if isinstance(nodo, ast.ImportFrom) and nodo.module == "os" and any(
                a.name in ("environ", "getenv") for a in nodo.names):
            malos.append(("import", nodo.lineno))
        if (isinstance(nodo, ast.Attribute) and isinstance(nodo.value, ast.Name)
                and nodo.value.id == "os" and nodo.attr in ("environ", "getenv")):
            p = padres.get(nodo)
            lectura = (nodo.attr == "environ" and isinstance(p, ast.Subscript)
                       and isinstance(p.slice, ast.Constant) and p.slice.value in permitidas)
            abuelo = padres.get(p)
            con_get = (nodo.attr == "environ" and isinstance(p, ast.Attribute) and p.attr == "get"
                       and isinstance(abuelo, ast.Call) and abuelo.args
                       and isinstance(abuelo.args[0], ast.Constant) and abuelo.args[0].value in permitidas)
            if not (lectura or con_get):
                malos.append(("os." + nodo.attr, nodo.lineno))
        if (isinstance(nodo, ast.Call) and isinstance(nodo.func, ast.Attribute)
                and isinstance(nodo.func.value, ast.Name) and nodo.func.value.id == "subprocess"
                and nodo.func.attr in {"run", "call", "check_call", "check_output", "Popen"}
                and not any(k.arg == "env" and not (isinstance(k.value, ast.Constant) and k.value.value is None)
                            for k in nodo.keywords)):
            malos.append(("subprocess sin env=", nodo.lineno))
        if (isinstance(nodo, ast.Attribute) and isinstance(nodo.value, ast.Name) and nodo.value.id == "os"
                and (nodo.attr in {"system", "popen"} or nodo.attr.startswith(("exec", "spawn")))):
            malos.append(("os." + nodo.attr, nodo.lineno))
    assert malos == [], f"copia o hereda el entorno completo: {malos}"


def test_entorno_minimo_no_lleva_variables_de_la_sesion(monkeypatch):
    monkeypatch.setenv("ANTHROPIC_AUTH_TOKEN", "canario-no-debe-llegar")
    monkeypatch.setenv("VIG_CANARIO_SECRET", "canario-no-debe-llegar")
    env = _entorno_minimo(VIG_X="1")
    assert set(env) == {"PATH", "HOME", "VIG_X"}
    r = subprocess.run(["env"], capture_output=True, text=True, env=env, check=True)
    assert "canario" not in r.stdout
```
   Ninguno de los 43 tests existentes cambia sus aserciones; solo cambia cómo se arma `env`.

Orden TDD y verificación (cada comando con `bash $S/verificar.sh vig-sin-camara-r2 1 [--rojo] '<comando>'`, desde la
raíz del worktree):
0. Entorno listo, antes del rojo (si falla: `bloqueo.md`, sin rojo previo):
   `'env -i PATH="$PWD/.venv/bin:/usr/local/bin:/usr/bin:/bin" HOME="$HOME" sh -c "command -v docker && docker compose version && python -c \"import yaml, pytest\""'`
   → salida 0.
1. Rojo, con los dos tests nuevos agregados y **antes** de los reemplazos y del helper:
   `--rojo 'env -i PATH="$PWD/.venv/bin:/usr/local/bin:/usr/bin:/bin" HOME="$HOME" python -m pytest -q --tb=line tests/test_infra.py -k "candado or entorno_minimo"'`
   → el comando falla.
   Inmediatamente después, sin `--rojo`, que el rojo sea por los 2 tests y no por el entorno:
   `'env -i PATH="$PWD/.venv/bin:/usr/local/bin:/usr/bin:/bin" HOME="$HOME" python -m pytest -q --tb=line tests/test_infra.py -k "candado or entorno_minimo" 2>&1 | grep -E "^2 failed"'`
   → salida 0.
2. Verde, tras helper y reemplazos:
   `'set -o pipefail; env -i PATH="$PWD/.venv/bin:/usr/local/bin:/usr/bin:/bin" HOME="$HOME" python -m pytest -q --tb=line tests/test_infra.py 2>&1 | tail -n 1 | grep -E "^45 passed( in|, [0-9]+ warnings? in)"'`
   → salida 0.
3. `'env -i PATH="$PWD/.venv/bin:/usr/local/bin:/usr/bin:/bin" HOME="$HOME" python -c "import sys; assert sys.version_info[:2] == (3, 11), sys.version"'` → salida 0.
4. `'! grep -nE "dict\(os\.environ|os\.environ\.(items|copy)\(|\*\*os\.environ" tests/test_infra.py'` → salida 0.
5. Después del commit: `'test "$(git diff --name-only cc1bb92 HEAD)" = "tests/test_infra.py"'` → salida 0 (un solo archivo tocado).

Criterios de aceptación:
- Los 2 tests nuevos en rojo antes y en verde después; los 43 previos siguen en verde (45 en total).
- `tests/test_infra.py` no contiene `dict(os.environ`, `os.environ.items(`, `os.environ.copy(` ni `**os.environ`.
- Commit local: `git commit --only -- tests/test_infra.py`, mensaje en español con el porqué, sin atribución a IA.

## Tarea 2: evidencia de CI local con el mismo entorno que el workflow de GitHub

Sin cambios de código. Requiere la Tarea 1 commiteada. Cada comando con
`bash $S/verificar.sh vig-sin-camara-r2 final '<comando>'`, desde la raíz del worktree:
1. `'test "$(env -i PATH="$PWD/.venv/bin:/usr/local/bin:/usr/bin:/bin" sh -c "command -v python")" = "$PWD/.venv/bin/python"'` → salida 0.
2. `'test "$(env -i PATH="$PWD/.venv/bin:/usr/local/bin:/usr/bin:/bin" sh -c "command -v shellcheck")" = "$PWD/.venv/bin/shellcheck"'` → salida 0.
3. `'env -i PATH="$PWD/.venv/bin:/usr/local/bin:/usr/bin:/bin" HOME="$HOME" python -c "import sys, importlib.metadata as m; assert sys.version_info[:2] == (3, 11); assert m.version(\"shellcheck-py\") == \"0.11.0.1\""'` → salida 0.
4. Paso «Suites del detector y de infraestructura» del workflow:
   `'env -i PATH="$PWD/.venv/bin:/usr/local/bin:/usr/bin:/bin" HOME="$HOME" VIG_CI_PYTHON=python bash scripts/ci.sh .'`
   → salida 0.
5. Paso «shellcheck» del workflow:
   `'env -i PATH="$PWD/.venv/bin:/usr/local/bin:/usr/bin:/bin" HOME="$HOME" shellcheck scripts/*.sh'` → salida 0.
6. `'test -z "$(git status --porcelain --untracked-files=all)"'` → salida 0.
7. Causa del rojo en GitHub (solo lectura): `'gh api repos/buguenocesar92/vigilancia-ia/check-runs/149518525715/annotations --jq ".[].message" | grep -qF "recent account payments have failed"'`
   → salida 0.

8. Último, para cubrir toda la evidencia: la de este slug no trae secretos:
   `'! grep -qE "(TOKEN|_KEY|SECRET|PASSWORD)[A-Z_]*.{0,3}(: |=).{0,1}[A-Za-z0-9_./+-]{20,}" .superpowers/minimax/vig-sin-camara-r2/verificacion.txt'`
   → salida 0.
9. Ningún nombre de variable de la sesión en la evidencia:
   `'! grep -qE "(ANTHROPIC_|OPENAI_|GH_TOKEN|GITHUB_TOKEN|COPILOT_|MINIMAX_API_KEY).{0,3}(: |=)" .superpowers/minimax/vig-sin-camara-r2/verificacion.txt'`
   → salida 0.

**Regla de parada:** si `ci.sh` o `shellcheck` fallan bajo `env -i`, no tocar ningún archivo ni quitar `env -i`.
Detenerse y dejar en `.superpowers/minimax/vig-sin-camara-r2/bloqueo.md` el test que falla y el nombre de la variable
faltante, sin su valor. Si el paso 7 falla por autenticación o red: no reintentar con otras credenciales ni otra
cuenta; detenerse y dejarlo en `bloqueo.md` con el mensaje de error, sin tokens. Nunca correr `scripts/ci.sh` ni
`pytest` sobre `tests/` sin el prefijo `env -i …`, tampoco para diagnosticar un fallo.

La CI local de esta tarea reemplaza a `ci-github.sh` por decisión de César (10-dic-2026): Actions no corre por
facturación (paso 7). Ver `compuerta-apagada-20261210.md`. Nota informativa para el coordinador (no es criterio):
`gh run list -R buguenocesar92/vigilancia-ia --branch main -L 3`.

Criterios de aceptación: los nueve comandos registrados con `final` y salida 0.

## Despliegue (coordinador, no el constructor)

Igual que en `vig-sin-camara/plan.md`, sección «Despliegue»: tras salida 0 de `claude-arquitecto.sh revisar vig-sin-camara-r2` (revisor Opus con `ARQUITECTO_CADENA=claude`, por instrucción de César del 10-dic registrada en `compuerta-apagada-20261210.md` de este slug), push, merge de la #3 con
`--merge --match-head-commit`, `git -C ~/vigilancia-ia merge --ff-only origin/main`, `scripts/instalar-servicio.sh`,
`systemctl --user restart vigilancia-ia` y comprobar `active`, `NRestarts` estable 2 minutos y el aviso de cámara ausente.

## Fuera de alcance

- **Pendiente de César: rotar `ANTHROPIC_AUTH_TOKEN`** (quedó en texto plano en la evidencia de `vig-sin-camara`,
  redactado el 10-dic). El informe de cierre debe recordarlo.

- No tocar `scripts/`, `deploy/`, `README.md`, `docker-compose.yml`, `detector/` ni `.github/`.
- `tests/test_cicd.py:105,142,225,255` y `tests/test_cd_github.py:41,113` usan el mismo `dict(os.environ, ...)`:
  queda para otro slug. Mientras tanto, la evidencia se corre siempre con `env -i` (como en este plan).
- No editar `verificacion.txt` ni el espejo. Sin Docker más allá de `docker compose ... config` que corren los tests
  (ver abajo). Sin push, PR ni merge (los hace el coordinador). No tocar `~/vigilancia-ia`.

## Docker permitido

Solo `docker compose ... config` (de solo lectura), que corren `tests/test_infra.py` y `scripts/ci.sh`. Prohibido
`docker compose up/down/run/exec/build/stop`, `docker run`, `docker exec` y cualquier comando que cree, pare o
modifique contenedores, imágenes, redes o volúmenes.

## Sellado forzado (César, 10-dic)

Tras 5 rondas de crítica de Opus (todas sus objeciones incorporadas, la 5.ª solo con objeciones menores de
endurecimiento ya aplicadas), se sella con `ARQ_CRITICA_PLAN=0` según el brief de César del 10-dic (máximo 5 rondas).

PLAN_LISTO
