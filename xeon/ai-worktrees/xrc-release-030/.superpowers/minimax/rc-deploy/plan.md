# Plan rc-deploy — systemd --user, instalador, .env.example, atajos de Termux y README

Spec: `docs/superpowers/specs/2026-11-22-xeon-rc-orchestrator-design.md` (decisiones 6, 7, 11, 12). Se construye en el
worktree de la rama `feat/rc-deploy`, sobre `main` con `rc-base` integrado. **No hacer push, no instalar nada en el
sistema real** (los tests usan un `HOME` temporal y comandos falsos).

## Diagnóstico

- El bot se lanzará como `python -m xeon_rc.bot --env-file <ruta>` (lo construye el carril `rc-app`); la CLI es el
  console script `rc-fleet` del `pyproject.toml` (`.venv/bin/rc-fleet`).
- `ci-xeon-bot-telegram.service` ya consume otro token por long polling: el `.env.example` tiene que decir que el bot
  es propio.
- Si la unidad usa `EnvironmentFile`, el token queda en el entorno del bot y lo heredaría el servidor tmux y cada
  sesión de Claude: **prohibido** `EnvironmentFile`; el bot lee el archivo él mismo.
- Si systemd mata el cgroup del servicio en un restart, mata las sesiones: `KillMode=process` obligatorio.
- No usar `UMask=0077`: la heredarían las sesiones de Claude y dejarían archivos 0600 en los repos (rompe montajes
  Docker que leen con otro uid).
- `~/bin` está en el PATH de César (verificado). `claude` vive en `~/.local/bin/claude`.
- En Termux:Widget los atajos van en `~/.shortcuts/` del teléfono; se entregan en el repo y César los copia.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son archivos de configuración y scripts de shell lineales.

## Tarea 1 — Unidad systemd y `.env.example`

Archivos: `deploy/xeon-rc-orchestrator.service.in`, `.env.example`.

`deploy/xeon-rc-orchestrator.service.in`, contenido exacto (`@REPO@` lo reemplaza el instalador):

```ini
[Unit]
Description=xeon-rc-orchestrator: bot de Telegram para Claude Remote Control en el Xeon
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=@REPO@/.venv/bin/python -m xeon_rc.bot --env-file %h/.config/xeon-rc-orchestrator/env
WorkingDirectory=%h
Environment=PYTHONUNBUFFERED=1
Environment=PATH=%h/.local/bin:%h/bin:/usr/local/bin:/usr/bin:/bin
Restart=always
RestartSec=5
KillMode=process
NoNewPrivileges=yes

[Install]
WantedBy=default.target
```

`.env.example`, contenido exacto:

```dotenv
# xeon-rc-orchestrator — copiar a ~/.config/xeon-rc-orchestrator/env con permisos 600 (install.sh lo hace).
# Bot PROPIO creado con @BotFather: no reutilizar el token de ci-xeon-bot-telegram
# (Telegram entrega cada update a un solo lector por token).
TELEGRAM_BOT_TOKEN=
# Tu user id numérico de Telegram (pregúntaselo a @userinfobot). Sin esto el bot rechaza a todos.
TELEGRAM_ALLOWED_USER_ID=
# Chat permitido; por defecto el mismo user id (chat privado con el bot).
# TELEGRAM_ALLOWED_CHAT_ID=
ALLOWED_ROOTS=~/Dev/personal:~/Dev/muni
RECENT_HOURS=12
MAX_SESSIONS=12
TMUX_SESSION=rc-fleet
# Ruta absoluta a claude si no está en el PATH del servicio.
# CLAUDE_BIN=/home/USUARIO/.local/bin/claude
# Vacío = las sesiones heredan los permisos de la máquina. Valores: acceptEdits, auto, bypassPermissions, default, dontAsk, plan
# PERMISSION_MODE=
```

Test completo (`tests/test_deploy_files.py`), escrito primero:

```python
import re
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
UNIT = ROOT / "deploy" / "xeon-rc-orchestrator.service.in"
ENV = ROOT / ".env.example"


def _unit_lines():
    return [ln.strip() for ln in UNIT.read_text().splitlines()]


def test_unit_restart_policy_and_killmode():
    lines = _unit_lines()
    for needed in ["Restart=always", "RestartSec=5", "KillMode=process", "NoNewPrivileges=yes",
                   "WantedBy=default.target", "Type=simple"]:
        assert needed in lines


def test_unit_never_loads_secrets_into_environment():
    text = UNIT.read_text()
    assert "EnvironmentFile" not in text
    assert "TELEGRAM" not in text
    assert "UMask" not in text


def test_unit_execstart_uses_env_file_flag():
    [exec_line] = [ln for ln in _unit_lines() if ln.startswith("ExecStart=")]
    assert exec_line == ("ExecStart=@REPO@/.venv/bin/python -m xeon_rc.bot "
                         "--env-file %h/.config/xeon-rc-orchestrator/env")


def test_env_example_has_keys_and_no_values_for_secrets():
    text = ENV.read_text()
    assert re.search(r"(?m)^TELEGRAM_BOT_TOKEN=$", text)
    assert re.search(r"(?m)^TELEGRAM_ALLOWED_USER_ID=$", text)
    assert re.search(r"(?m)^ALLOWED_ROOTS=~/Dev/personal:~/Dev/muni$", text)
    assert re.search(r"(?m)^RECENT_HOURS=12$", text) and re.search(r"(?m)^MAX_SESSIONS=12$", text)
    assert "ci-xeon-bot-telegram" in text


def test_env_example_loads_into_settings(tmp_path, monkeypatch):
    from xeon_rc.config import load_settings

    monkeypatch.setenv("HOME", str(tmp_path))
    (tmp_path / "Dev" / "personal").mkdir(parents=True)
    (tmp_path / "Dev" / "muni").mkdir(parents=True)
    env = tmp_path / "env"
    env.write_text(ENV.read_text().replace("TELEGRAM_BOT_TOKEN=\n", "TELEGRAM_BOT_TOKEN=1:x\n")
                   .replace("TELEGRAM_ALLOWED_USER_ID=\n", "TELEGRAM_ALLOWED_USER_ID=5\n"))
    s = load_settings(env)
    assert s.telegram_allowed_user_id == 5 and s.max_sessions == 12 and s.tmux_session == "rc-fleet"
    assert s.allowed_roots == [(tmp_path / "Dev/personal").resolve(), (tmp_path / "Dev/muni").resolve()]
```

Nota: `test_env_example_loads_into_settings` exige que `Settings` (de `rc-base`) acepte `TELEGRAM_ALLOWED_USER_ID=5`
y `ALLOWED_ROOTS` con `~`; si falla por una línea vacía (`TELEGRAM_ALLOWED_USER_ID=` sin reemplazar), es un error del
test, no de `Settings`: el test reemplaza ambas.

Verificación: `uv run pytest -q tests/test_deploy_files.py` → todo verde.

## Tarea 2 — `install.sh`

Archivo: `install.sh` (ejecutable, `#!/usr/bin/env bash`, `set -euo pipefail`). Comandos externos sobreescribibles
para test: `UV="${UV:-uv}"`, `SYSTEMCTL="${SYSTEMCTL:-systemctl}"`, `LOGINCTL="${LOGINCTL:-loginctl}"`.
`REPO` = directorio real del script (`cd "$(dirname "${BASH_SOURCE[0]}")" && pwd -P`). Pasos, en orden:

1. Exige `tmux` y `$UV` en el PATH (`command -v`); si falta alguno: mensaje y `exit 1`.
2. `"$UV" sync --frozen --project "$REPO"` si existe `uv.lock`; si no, `"$UV" sync --project "$REPO"`.
3. `install -d -m 700 "$HOME/.config/xeon-rc-orchestrator" "$HOME/.local/state/xeon-rc-orchestrator"`.
4. Si **no** existe `$HOME/.config/xeon-rc-orchestrator/env`: `install -m 600 "$REPO/.env.example" <env>`.
   Si existe, **no se toca** el contenido, solo `chmod 600`.
5. `install -d "$HOME/bin"` y `ln -sfn "$REPO/.venv/bin/rc-fleet" "$HOME/bin/rc-fleet"`.
6. Renderiza la unidad: `sed "s|@REPO@|$REPO|g"` de `deploy/xeon-rc-orchestrator.service.in` a
   `$HOME/.config/systemd/user/xeon-rc-orchestrator.service` (crear el directorio). Si `$REPO` contiene `|`,
   abortar con mensaje (`exit 1`).
7. `"$SYSTEMCTL" --user daemon-reload`.
8. Si el env tiene `TELEGRAM_BOT_TOKEN=` **y** `TELEGRAM_ALLOWED_USER_ID=` con valor no vacío (grep `^CLAVE=.+`):
   `"$SYSTEMCTL" --user enable --now xeon-rc-orchestrator.service` y luego `"$SYSTEMCTL" --user restart xeon-rc-orchestrator.service`;
   si no: imprime `Falta configurar TELEGRAM_BOT_TOKEN y TELEGRAM_ALLOWED_USER_ID en <env>; luego vuelve a correr install.sh`
   y **no** habilita el servicio.
9. `"$LOGINCTL" show-user "$USER" -p Linger` ; si la salida no es `Linger=yes`, imprime un aviso con
   `sudo loginctl enable-linger $USER` (no lo ejecuta).
10. Copia los atajos a `"$REPO/dist/termux/"` (ver Tarea 3) e imprime cómo pasarlos al teléfono.

Nunca imprime el contenido del env ni el token.

Test completo (`tests/test_install.py`), escrito primero:

```python
import os
import shutil
import stat
import subprocess
from pathlib import Path

import pytest

ROOT = Path(__file__).resolve().parent.parent


def _fake(bin_dir: Path, name: str, log: Path) -> None:
    p = bin_dir / name
    p.write_text(f'#!/usr/bin/env bash\necho "{name} $*" >> "{log}"\n'
                 'if [[ "$*" == *"show-user"* ]]; then echo "Linger=no"; fi\n')
    p.chmod(0o755)


@pytest.fixture
def env(tmp_path):
    home = tmp_path / "home"
    home.mkdir()
    bin_dir = tmp_path / "bin"
    bin_dir.mkdir()
    log = tmp_path / "calls.log"
    for name in ("uv", "systemctl", "loginctl"):
        _fake(bin_dir, name, log)
    tmux = shutil.which("tmux") or "/usr/bin/true"
    (bin_dir / "tmux").symlink_to(tmux)
    e = {"HOME": str(home), "USER": "cesar", "PATH": f"{bin_dir}:/usr/bin:/bin",
         "UV": str(bin_dir / "uv"), "SYSTEMCTL": str(bin_dir / "systemctl"), "LOGINCTL": str(bin_dir / "loginctl")}
    return home, log, e


def _run(e):
    return subprocess.run(["bash", str(ROOT / "install.sh")], env=e, capture_output=True, text=True, check=False)


def test_install_without_token_does_not_enable(env):
    home, log, e = env
    r = _run(e)
    assert r.returncode == 0, r.stderr
    envf = home / ".config/xeon-rc-orchestrator/env"
    assert stat.S_IMODE(envf.stat().st_mode) == 0o600
    assert stat.S_IMODE((home / ".config/xeon-rc-orchestrator").stat().st_mode) == 0o700
    link = home / "bin/rc-fleet"
    assert link.is_symlink() and os.readlink(link) == str(ROOT.resolve() / ".venv/bin/rc-fleet")
    unit = (home / ".config/systemd/user/xeon-rc-orchestrator.service").read_text()
    assert "@REPO@" not in unit and f"ExecStart={ROOT.resolve()}/.venv/bin/python -m xeon_rc.bot" in unit
    calls = log.read_text()
    assert "systemctl --user daemon-reload" in calls and "enable" not in calls
    assert "Falta configurar TELEGRAM_BOT_TOKEN" in r.stdout
    assert "enable-linger" in r.stdout


def test_install_with_token_enables_and_keeps_env(env):
    home, log, e = env
    cfg = home / ".config/xeon-rc-orchestrator"
    cfg.mkdir(parents=True)
    envf = cfg / "env"
    envf.write_text("TELEGRAM_BOT_TOKEN=123:secreto\nTELEGRAM_ALLOWED_USER_ID=42\n")
    envf.chmod(0o644)
    r = _run(e)
    assert r.returncode == 0, r.stderr
    assert envf.read_text() == "TELEGRAM_BOT_TOKEN=123:secreto\nTELEGRAM_ALLOWED_USER_ID=42\n"
    assert stat.S_IMODE(envf.stat().st_mode) == 0o600
    assert "systemctl --user enable --now xeon-rc-orchestrator.service" in log.read_text()
    assert "123:secreto" not in r.stdout + r.stderr


def test_install_fails_without_tmux(env):
    home, log, e = env
    (Path(e["UV"]).parent / "tmux").unlink()
    e["PATH"] = str(Path(e["UV"]).parent)
    r = subprocess.run(["/bin/bash", str(ROOT / "install.sh")], env=e, capture_output=True, text=True, check=False)
    assert r.returncode == 1 and "tmux" in (r.stdout + r.stderr)


def test_install_is_idempotent(env):
    home, log, e = env
    assert _run(e).returncode == 0
    assert _run(e).returncode == 0
    assert (home / "bin/rc-fleet").is_symlink()
```

Nota para `test_install_fails_without_tmux`: con `PATH` reducido al directorio falso, `install`, `sed`, `ln`, etc. no
están, pero el script debe salir con 1 **antes** de usarlos (la comprobación de `tmux` es el paso 1; usar el builtin
`command -v`). Por eso `REPO` se calcula solo con builtins: `src="${BASH_SOURCE[0]}"; [[ $src == */* ]] || src="./$src";
REPO="$(cd "${src%/*}" && pwd -P)"` (sin `dirname` ni `readlink`).

Verificación: `uv run pytest -q tests/test_install.py` → verde; `shellcheck install.sh` → sin salida.

## Tarea 3 — Atajos de Termux:Widget

Archivos: `termux/Reanudar-Claude.sh`, `termux/Nuevo-Claude.sh` (ejecutables,
`#!/data/data/com.termux/files/usr/bin/bash`, `set -euo pipefail`). Variables: `XEON_HOST` (defecto `xeon-x99`),
`RC_HOURS` (defecto `12`), `RC_NO_PAUSE` (si es `1`, no espera Enter al final; para tests).

- `Reanudar-Claude.sh`: valida `RC_HOURS` con `[[ $RC_HOURS =~ ^[0-9]{1,3}$ ]]` (si no: mensaje, `exit 2`, **sin**
  llamar a ssh). Ejecuta
  `ssh -o BatchMode=yes -o ConnectTimeout=10 "$XEON_HOST" "~/bin/rc-fleet resume-recent --hours $RC_HOURS"`.
  Al final, salvo `RC_NO_PAUSE=1`: `read -rp "Enter para cerrar" _`. Sale con el código de ssh.
- `Nuevo-Claude.sh [personal|muni] [nombre]`: si faltan argumentos los pide con `read` (menú `1) personal 2) muni`).
  Valida el grupo (`personal` o `muni`) y el nombre con `^[A-Za-z0-9][A-Za-z0-9._-]{0,63}$` y sin `..`
  (si no: `exit 2` sin ssh). Envía la ruta **por stdin**, nunca en el comando remoto:
  `printf '%s\n' "~/Dev/$grupo/$nombre" | ssh -o BatchMode=yes -o ConnectTimeout=10 "$XEON_HOST" '~/bin/rc-fleet start --stdin'`.
  El comando remoto es la cadena literal `~/bin/rc-fleet start --stdin`.
- `install.sh` (Tarea 2, paso 10) los copia a `dist/termux/` conservando el modo ejecutable.

Test completo (`tests/test_termux.py`), escrito primero:

```python
import subprocess
from pathlib import Path

import pytest

ROOT = Path(__file__).resolve().parent.parent / "termux"


@pytest.fixture
def fake_ssh(tmp_path):
    bin_dir = tmp_path / "bin"
    bin_dir.mkdir()
    args_log = tmp_path / "args"
    stdin_log = tmp_path / "stdin"
    (bin_dir / "ssh").write_text(
        f'#!/usr/bin/env bash\nprintf "%s\\n" "$@" > "{args_log}"\ncat > "{stdin_log}"\necho remoto-ok\n')
    (bin_dir / "ssh").chmod(0o755)
    env = {"PATH": f"{bin_dir}:/usr/bin:/bin", "HOME": str(tmp_path), "RC_NO_PAUSE": "1"}
    return env, args_log, stdin_log


def _run(script, env, *args, stdin=""):
    return subprocess.run(["bash", str(ROOT / script), *args], env=env, input=stdin,
                          capture_output=True, text=True, check=False)


def test_reanudar_calls_rc_fleet(fake_ssh):
    env, args_log, _ = fake_ssh
    r = _run("Reanudar-Claude.sh", {**env, "RC_HOURS": "6"})
    assert r.returncode == 0 and "remoto-ok" in r.stdout
    args = args_log.read_text().splitlines()
    assert args[-2] == "xeon-x99" and args[-1] == "~/bin/rc-fleet resume-recent --hours 6"
    assert "BatchMode=yes" in args


def test_reanudar_rejects_injected_hours(fake_ssh):
    env, args_log, _ = fake_ssh
    r = _run("Reanudar-Claude.sh", {**env, "RC_HOURS": "1;reboot"})
    assert r.returncode == 2 and not args_log.exists()


def test_nuevo_sends_path_via_stdin(fake_ssh):
    env, args_log, stdin_log = fake_ssh
    r = _run("Nuevo-Claude.sh", {**env, "XEON_HOST": "xeon"}, "muni", "seguridad-graneros")
    assert r.returncode == 0
    assert args_log.read_text().splitlines()[-2:] == ["xeon", "~/bin/rc-fleet start --stdin"]
    assert stdin_log.read_text() == "~/Dev/muni/seguridad-graneros\n"


def test_nuevo_interactive_prompts(fake_ssh):
    env, _, stdin_log = fake_ssh
    r = _run("Nuevo-Claude.sh", env, stdin="1\ncalify\n")
    assert r.returncode == 0 and stdin_log.read_text() == "~/Dev/personal/calify\n"


@pytest.mark.parametrize("group,name", [("otro", "x"), ("muni", "../personal/x"), ("muni", "a;b"),
                                        ("muni", "$(id)"), ("muni", "-rf"), ("personal", "a b")])
def test_nuevo_rejects_bad_input_without_ssh(fake_ssh, group, name):
    env, args_log, _ = fake_ssh
    r = _run("Nuevo-Claude.sh", env, group, name)
    assert r.returncode == 2 and not args_log.exists()


def test_scripts_are_executable_and_shellcheck_clean():
    import shutil
    for s in ("Reanudar-Claude.sh", "Nuevo-Claude.sh"):
        assert (ROOT / s).stat().st_mode & 0o111
    if shutil.which("shellcheck"):
        r = subprocess.run(["shellcheck", "-s", "bash", *(str(ROOT / s) for s in
                            ("Reanudar-Claude.sh", "Nuevo-Claude.sh"))], capture_output=True, text=True, check=False)
        assert r.returncode == 0, r.stdout
```

Nota: `shellcheck` avisa SC2088 por `~` entre comillas; ahí es **intencional** (se expande en el Xeon). Silenciar con
`# shellcheck disable=SC2088` en esa línea, con un comentario que diga por qué.

Verificación: `uv run pytest -q tests/test_termux.py` → verde.

## Tarea 4 — README

Archivo: `README.md`, en español: qué es; requisitos (Python 3.12, uv, tmux, Tailscale); crear el bot con @BotFather
y obtener el user id; `./install.sh`; editar `~/.config/xeon-rc-orchestrator/env`; `systemctl --user status
xeon-rc-orchestrator`; comandos de `rc-fleet` con `--json`; pasar `dist/termux/*.sh` a `~/.shortcuts/` del teléfono
(Termux:Widget + `pkg install openssh`, Tailscale activo); sección **Seguridad** (whitelist user+chat, token 0600 sin
entrar al entorno, `KillMode=process`, rutas solo bajo `ALLOWED_ROOTS`, la sesión tmux `claude-rc` no se toca, riesgo:
quien controle la cuenta de Telegram abre sesiones en repos municipales); sección **Límites** (`--continue` solo
reengancha ~4 h; las sesiones usan la cuenta de Claude activa y no siguen la rotación de `claude-rc`).
Sin tokens, IPs de Tailscale ni correos reales.

Verificación: `grep -c "KillMode=process" README.md` ≥ 1 y `grep -Ec "[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+" README.md` → `0`.

## Criterios de aceptación

- `uv run pytest -q` (suite completa) verde; `uv run ruff check .` limpio; `shellcheck install.sh termux/*.sh` limpio.
- Ningún test toca el `HOME` real, el systemd real ni el tmux real.
- Commit local por tarea con `git commit --only -- <rutas>`, mensajes en español, sin atribución a IA. Sin push.
- `verificar.sh` para tareas 1–4 y `final` (suite + ruff + shellcheck + escáneres si existen; si no, registrarlo).

## Fuera de alcance

- Código Python de `src/` (otros carriles). Ejecutar `install.sh` de verdad. Copiar nada al teléfono.

PLAN_LISTO
