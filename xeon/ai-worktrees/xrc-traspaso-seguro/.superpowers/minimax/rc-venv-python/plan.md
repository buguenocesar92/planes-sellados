# Plan rc-venv-python: el venv no depende del Python del sistema

## Diagnóstico

- El 26-nov el sistema pasó de `python3.12` a `python3.14` (`dpkg.log`). El venv del repo se había creado contra
  `/usr/bin/python3.12`: al desaparecer, `.venv/bin/python` resolvió a 3.14 mientras el venv solo tenía
  `lib/python3.12/`. Resultado: `ModuleNotFoundError: No module named 'xeon_rc'` en el bot
  (`deploy/xeon-rc-orchestrator.service.in:8`), en el vigilante de cuenta
  (`deploy/xeon-rc-orchestrator-cuenta.service.in:8`) y en `~/bin/rc-fleet`. Tres días caído.
- `install.sh:35-39` corre `uv sync` sin exigir un Python gestionado por uv: uv puede elegir el del sistema.
- No existe `.python-version`; `pyproject.toml:5` solo dice `requires-python = ">=3.12"` y el CI
  (`.github/workflows/ci.yml`, paso `setup-python`) usa `'3.12'`.
- `install.sh` no comprueba que el intérprete del venv importe el paquete: termina «bien» con un entorno roto y
  reinicia el bot sobre él (`install.sh:95-97`).
- Hoy (29-nov 12:38) alguien corrió `install.sh` y uv recreó el venv sobre su Python 3.12 gestionado: el servicio
  está activo, pero nada impide que se repita.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es fijar una versión y agregar una comprobación en un script de instalación; un arreglo de causa no es un patrón.

## Tarea 1: fijar la versión de Python y exigir el Python gestionado por uv

Archivos: `.python-version` (nuevo), `install.sh`, `tests/test_python_fijado.py` (nuevo), `tests/test_install.py`, `README.md`.

Contrato:
- `.python-version` contiene exactamente `3.12` y un salto de línea.
- En `install.sh`, las dos llamadas de sincronización quedan literalmente así:
  - `"$UV" sync --frozen --managed-python --project "$REPO"`
  - `"$UV" sync --managed-python --project "$REPO"`
- No se toca `requires-python`, `uv.lock` ni el workflow de CI.
- `README.md`: una o dos líneas que digan que el entorno usa el Python 3.12 gestionado por uv (`.python-version`) y
  que por eso una actualización del Python del sistema no lo rompe.

Test primero. Crear `tests/test_python_fijado.py` con este contenido exacto:

```python
import os
import subprocess
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent


def test_python_version_fijada():
    assert (ROOT / ".python-version").read_text() == "3.12\n"


def test_ci_usa_la_misma_version():
    fijada = (ROOT / ".python-version").read_text().strip()
    assert f"python-version: '{fijada}'" in (ROOT / ".github/workflows/ci.yml").read_text()


def test_install_exige_python_gestionado():
    texto = (ROOT / "install.sh").read_text()
    assert '"$UV" sync --frozen --managed-python --project "$REPO"' in texto
    assert '"$UV" sync --managed-python --project "$REPO"' in texto
    assert '"$UV" sync --frozen --project "$REPO"' not in texto


def test_interprete_del_venv_importa_xeon_rc(tmp_path):
    """Guardia: con -P y fuera del repo, solo importa si el paquete está instalado en el venv."""
    python = ROOT / ".venv/bin/python"
    assert python.exists(), "no hay .venv: corre uv sync"
    limpio = {k: v for k, v in os.environ.items() if not k.startswith("PYTHON")}
    r = subprocess.run([str(python), "-P", "-c", "import xeon_rc"], cwd=tmp_path, env=limpio,
                       capture_output=True, text=True, check=False)
    assert r.returncode == 0, r.stderr
```

Y agregar al final de `tests/test_install.py`:

```python
def test_install_sincroniza_con_python_gestionado(env):
    home, log, e = env
    assert _run(e).returncode == 0
    assert "uv sync --frozen --managed-python --project" in log.read_text()
```

Verificación (rojo antes del código, verde después):

```bash
bash $S/verificar.sh rc-venv-python 1 --rojo 'uv run pytest -q -p no:cacheprovider tests/test_python_fijado.py tests/test_install.py::test_install_sincroniza_con_python_gestionado'
bash $S/verificar.sh rc-venv-python 1 'uv run pytest -q -p no:cacheprovider tests/test_python_fijado.py tests/test_install.py'
```

Salida esperada en rojo: fallan `test_python_version_fijada`, `test_ci_usa_la_misma_version`,
`test_install_exige_python_gestionado` y `test_install_sincroniza_con_python_gestionado`
(`test_interprete_del_venv_importa_xeon_rc` es una guardia y ya pasa). En verde: todo pasa.

Criterios de aceptación: los tests de arriba en verde; `git diff` no toca `uv.lock`, `pyproject.toml` ni `.github/`.

## Tarea 2: install.sh falla si el venv no importa `xeon_rc`

Archivos: `install.sh`, `tests/test_install.py`.

Contrato:
- Junto a `UV`, `SYSTEMCTL` y `LOGINCTL`, una variable sobreescribible:
  `PYTHON_VENV="${PYTHON_VENV:-}"`, que se resuelve a `$REPO/.venv/bin/python` cuando viene vacía (después de
  calcular `REPO`).
- La comprobación va **inmediatamente después del bucle `for separador`** del paso 6 y antes de
  `install -d "$HOME/.config/systemd/user"` (así el test existente de «unico token» sigue fallando por su motivo y
  ninguna unidad se renderiza ni se reinicia sobre un entorno roto):

```bash
if ! "$PYTHON_VENV" -P -c 'import xeon_rc' >/dev/null 2>&1; then
    fallar "el entorno de Python no importa xeon_rc ($PYTHON_VENV): borra $REPO/.venv y vuelve a correr install.sh"
fi
```

- Actualizar el comentario de cabecera de `install.sh` (variables sobreescribibles y qué hace).

Test primero. Agregar al final de `tests/test_install.py`:

```python
def test_install_falla_si_el_venv_no_importa_xeon_rc(env):
    """Reproduce la caída del 26-nov: el intérprete del venv existe pero no ve el paquete."""
    home, log, e = env
    roto = Path(e["UV"]).parent / "python-roto"
    roto.write_text("#!/usr/bin/env bash\n"
                    "echo \"ModuleNotFoundError: No module named 'xeon_rc'\" >&2\nexit 1\n")
    roto.chmod(0o755)
    r = _run({**e, "PYTHON_VENV": str(roto)})
    assert r.returncode == 1
    assert "no importa xeon_rc" in r.stderr
    calls = log.read_text()
    assert "daemon-reload" not in calls and "enable --now" not in calls and "restart" not in calls
    assert not (home / ".config/systemd/user/xeon-rc-orchestrator.service").exists()


def test_install_comprueba_el_venv_con_P(env):
    home, log, e = env
    espia = Path(e["UV"]).parent / "python-espia"
    espia.write_text(f'#!/usr/bin/env bash\necho "python $*" >> "{log}"\n')
    espia.chmod(0o755)
    r = _run({**e, "PYTHON_VENV": str(espia)})
    assert r.returncode == 0, r.stderr
    assert "python -P -c import xeon_rc" in log.read_text()
```

Verificación:

```bash
bash $S/verificar.sh rc-venv-python 2 --rojo 'uv run pytest -q -p no:cacheprovider tests/test_install.py::test_install_falla_si_el_venv_no_importa_xeon_rc tests/test_install.py::test_install_comprueba_el_venv_con_P'
bash $S/verificar.sh rc-venv-python 2 'uv run pytest -q -p no:cacheprovider tests/test_install.py tests/test_python_fijado.py'
```

Salida esperada: en rojo fallan los dos tests nuevos; en verde pasa todo `tests/test_install.py`
(incluido el parametrizado `test_install_aborts_when_repo_path_is_not_one_token`).

Criterios de aceptación: los dos tests nuevos en verde y ningún test existente roto.

## Verificación final

```bash
bash $S/verificar.sh rc-venv-python final 'PYTHONDONTWRITEBYTECODE=1 uv run pytest -q -p no:cacheprovider'
bash $S/verificar.sh rc-venv-python final 'uv run ruff check .'
bash $S/verificar.sh rc-venv-python final 'for f in install.sh scripts/*.sh termux/*.sh; do bash -n "$f" || exit 1; done; shellcheck install.sh scripts/*.sh termux/*.sh'
bash $S/verificar.sh rc-venv-python final 'red-team-fuzzer .'
bash $S/verificar.sh rc-venv-python final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: suite completa en verde, ruff sin hallazgos, shellcheck limpio, escáneres con salida 0.
Un commit local por tarea (`git commit --only -- <rutas>`), mensaje en español con el porqué, sin atribución a IA.

## Fuera de alcance

- Que el CD detecte el bot caído y avise, y `StartLimit` de la unidad: carril `rc-cd-vigila-bot`.
- Cambiar `requires-python`, regenerar `uv.lock`, subir a Python 3.14 o tocar el workflow de CI.
- Borrar o recrear `.venv` automáticamente desde `install.sh`.
- Versión de `pyproject.toml` y prueba de traspaso: carril `rc-traspaso-prueba`.

PLAN_LISTO
