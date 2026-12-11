# Plan rc-residuos — configuración con valores vacíos y tope del registro de rechazos

Rama `feat/rc-residuos` desde `develop`, worktree `~/Dev/personal/wt-rc-residuos`. **No hacer push.** En paralelo corre
`feat/rc-trust`: tocar **solo** `src/xeon_rc/config.py`, `src/xeon_rc/security_log.py`, sus tests y `README.md` (sección
de configuración).

## Diagnóstico

1. **Bug real (prueba en el Xeon, 2026-11-22 10:46).** `install.sh` copia `.env.example` a
   `~/.config/xeon-rc-orchestrator/env`, que trae `TELEGRAM_ALLOWED_USER_ID=` vacío (`.env.example`). Con eso
   **toda** la CLI falla, aunque no use Telegram:
   `Error: configuración inválida: 1 validation error for Settings / telegram_allowed_user_id / Input should be a valid
   integer ... input_value=''`. Lo mismo pasaría con `TELEGRAM_ALLOWED_CHAT_ID=`, `PERMISSION_MODE=`, `CLAUDE_BIN=` y la
   credencial del bot vacía. El test `tests/test_deploy_files.py::test_env_example_loads_into_settings` no lo vio porque
   rellena los dos valores antes de cargar.
2. **Deuda de la auditoría.** `src/xeon_rc/security_log.py` agrega una línea por rechazo sin tope: cualquiera que
   escriba al bot hace crecer el archivo sin límite.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: un validador previo y una rotación simple.

## Tarea 1 — Vacío = no configurado

`src/xeon_rc/config.py`: un `field_validator(..., mode="before")` sobre los campos opcionales
`telegram_bot_token`, `telegram_allowed_user_id`, `telegram_allowed_chat_id`, `permission_mode`, `tmux_socket`
que convierte un `str` vacío o de solo espacios en `None`. Para `claude_bin` (no opcional), vacío → valor por defecto
`"claude"` (y luego la resolución con `shutil.which` de siempre). No se cambia ningún otro comportamiento.

Test completo (`tests/test_config_vacios.py`), escrito primero:

```python
from pathlib import Path

import pytest

from xeon_rc.config import Settings, load_settings

ROOT = Path(__file__).resolve().parent.parent


def test_env_example_as_installed_loads(tmp_path, monkeypatch):
    monkeypatch.setenv("HOME", str(tmp_path))
    (tmp_path / "Dev" / "personal").mkdir(parents=True)
    (tmp_path / "Dev" / "muni").mkdir(parents=True)
    env = tmp_path / "env"
    env.write_text((ROOT / ".env.example").read_text())
    s = load_settings(env)
    assert s.telegram_allowed_user_id is None and s.telegram_bot_token is None
    assert s.allowed_chat_id is None


@pytest.mark.parametrize("campo", ["TELEGRAM_ALLOWED_USER_ID", "TELEGRAM_ALLOWED_CHAT_ID", "PERMISSION_MODE",
                                   "TMUX_SOCKET"])
def test_empty_values_mean_unset(tmp_path, campo):
    env = tmp_path / "env"
    env.write_text(f"ALLOWED_ROOTS={tmp_path}\n{campo}=\n")
    s = load_settings(env)
    assert getattr(s, campo.lower()) is None


def test_empty_claude_bin_falls_back_to_default(tmp_path):
    env = tmp_path / "env"
    env.write_text(f"ALLOWED_ROOTS={tmp_path}\nCLAUDE_BIN=   \n")
    assert load_settings(env).claude_bin.endswith("claude")


def test_non_numeric_user_id_still_fails(tmp_path):
    env = tmp_path / "env"
    env.write_text(f"ALLOWED_ROOTS={tmp_path}\nTELEGRAM_ALLOWED_USER_ID=abc\n")
    with pytest.raises(ValueError):
        load_settings(env)


def test_empty_bot_credential_is_none():
    s = Settings(_env_file=None, allowed_roots=["/tmp"], telegram_bot_token="  ")
    assert s.telegram_bot_token is None
```

Nota: `pydantic.ValidationError` hereda de `ValueError`, por eso el test usa `ValueError`. `allowed_chat_id` es la
**propiedad** existente de `Settings` (chat efectivo); la crítica de DeepSeek que la daba por inexistente es un falso
positivo. Se aplicó su sugerencia de comprobar los permisos de `security.log.1` (Tarea 2).

Verificación: `uv run pytest -q tests/test_config_vacios.py` → verde; suite completa verde.

## Tarea 2 — Tope del registro de rechazos

`src/xeon_rc/security_log.py`:
- `MAX_BYTES = 1_048_576`.
- `log_denied(path, *, …, max_bytes: int = MAX_BYTES)`: antes de escribir, si `path` existe y su tamaño es
  `>= max_bytes`, `os.replace(path, path.with_name(path.name + ".1"))` (una sola copia anterior; la vieja `.1` se pisa).
  El archivo nuevo se crea con `0o600` como hoy; la copia `.1` conserva sus permisos.

Test completo (`tests/test_security_log_tope.py`), escrito primero:

```python
import json
import stat

from xeon_rc.security_log import log_denied


def _log(path, n=1, **kw):
    for _ in range(n):
        log_denied(path, user_id=9, chat_id=9, chat_type="private", kind="message", **kw)


def test_rotates_when_over_cap(tmp_path):
    f = tmp_path / "state" / "security.log"
    _log(f, 5, max_bytes=200)
    viejo = f.with_name("security.log.1")
    assert viejo.exists() and f.exists()
    assert f.stat().st_size < 400
    assert stat.S_IMODE(f.stat().st_mode) == 0o600
    assert stat.S_IMODE(viejo.stat().st_mode) == 0o600
    for linea in f.read_text().splitlines() + viejo.read_text().splitlines():
        assert json.loads(linea)["event"] == "denied"


def test_keeps_single_backup(tmp_path):
    f = tmp_path / "state" / "security.log"
    _log(f, 30, max_bytes=200)
    assert sorted(p.name for p in f.parent.iterdir()) == ["security.log", "security.log.1"]


def test_no_rotation_under_cap(tmp_path):
    f = tmp_path / "state" / "security.log"
    _log(f, 3)
    assert not f.with_name("security.log.1").exists() and len(f.read_text().splitlines()) == 3
```

Verificación: `uv run pytest -q tests/test_security_log_tope.py` → verde.

## Criterios de aceptación

- `uv run pytest -q` (suite completa) verde; `uv run ruff check .` limpio.
- `README.md`: en la sección de configuración, una línea que diga que los valores vacíos cuentan como «sin configurar» y
  que la CLI funciona sin el bot; y que `security.log` rota a `security.log.1` al pasar 1 MiB.
- Commit local por tarea con `git commit --only -- <rutas>` (`git add` antes para archivos nuevos), en español, sin
  atribución a IA. Sin push.
- `verificar.sh` para tareas 1–2 (`--rojo` antes del código) y `final`: suite, ruff,
  `red-team-fuzzer --base develop .` y `universal-pattern-detector --with-semgrep --base develop .`.

## Fuera de alcance

- Todo lo demás (tmux, bot, CLI, Termux: carril `rc-trust`).

PLAN_LISTO
