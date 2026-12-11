# Plan: endurecer (logs sin secretos y carpeta de estado)

Objetivo: dos defectos encontrados en la primera corrida real contra YouTube Music (2026-11-11).

## Diagnóstico

- `ytm_curator/daemon.py:196-198` (`_setup_logging`): `logger.add(sys.stderr, level=level, serialize=...)` deja los
  defectos de loguru `backtrace=True, diagnose=True`. Con `diagnose=True` cada traceback imprime los **valores de las
  variables locales** de cada frame. En la corrida real con OAuth el traceback mostró el cuerpo de la petición de
  `ytmusicapi`; con `browser.json` los frames de `ytmusicapi` contienen la cookie de sesión y el header
  `authorization`. Un log del contenedor (o `docker logs`) expondría la sesión de la cuenta de Google.
- `ytm_curator/db.py:174-176` (`StateDB.__init__`): `sqlite3.connect(path)` falla con
  `sqlite3.OperationalError: unable to open database file` si la carpeta padre no existe (pasó en la primera corrida
  local con `STATE_DB=.../data/state/state.db`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos arreglos de causa puntuales (un parámetro de loguru y un
  `mkdir`); no hay variación ni acoplamiento que justificar.

## Tarea 1 — Logs sin variables locales y carpeta de estado automática

Archivos: `ytm_curator/daemon.py`, `ytm_curator/db.py`, `tests/test_hardening.py`.

Cambios:
- Renombrar `_setup_logging` a `configure_logging(*, level: str, json_logs: bool) -> None` (pública; `main` la llama
  con `settings.log_json`). Debe hacer `logger.remove()` y
  `logger.add(sys.stderr, level=level, serialize=json_logs, backtrace=False, diagnose=False)`.
- `StateDB.__init__`: si `path != ":memory:"`, `Path(path).parent.mkdir(parents=True, exist_ok=True)` antes de
  conectar.

`tests/test_hardening.py` (copiar literal, escribirlo primero y registrar el rojo con `--rojo`):

```python
from pathlib import Path

import pytest
from loguru import logger

from ytm_curator.daemon import configure_logging
from ytm_curator.db import StateDB


@pytest.mark.parametrize("json_logs", [False, True])
def test_tracebacks_do_not_leak_local_values(capsys: pytest.CaptureFixture[str], json_logs: bool) -> None:
    configure_logging(level="INFO", json_logs=json_logs)

    def call_api() -> None:
        cookie = "SAPISID=COOKIE-SUPER-SECRETA"  # noqa: F841 - el test verifica que no se imprima
        raise RuntimeError("HTTP 400")

    try:
        call_api()
    except RuntimeError:
        logger.exception("motor falló")
    err = capsys.readouterr().err
    assert "motor falló" in err
    assert "HTTP 400" in err
    assert "COOKIE-SUPER-SECRETA" not in err


def test_statedb_creates_parent_dir(tmp_path: Path) -> None:
    target = tmp_path / "no" / "existe" / "state.db"
    db = StateDB(target)
    db.set_meta("k", "v")
    db.close()
    assert target.exists()
```

Verificación:
- `bash $S/verificar.sh endurecer 1 --rojo '.venv/bin/pytest -q tests/test_hardening.py'` (antes del código: falla).
- `bash $S/verificar.sh endurecer 1 '.venv/bin/pytest -q tests/test_hardening.py'` → verde.
- `bash $S/verificar.sh endurecer final '.venv/bin/pytest -q'` → suite completa verde.
- `bash $S/verificar.sh endurecer final '.venv/bin/mypy --strict ytm_curator'` y `'.venv/bin/ruff check .'` → limpios.
- `bash $S/verificar.sh endurecer final 'red-team-fuzzer .'` y `'universal-pattern-detector --with-semgrep .'`.

Criterios: ningún `logger.add` del paquete queda con `diagnose` activo (`grep -rn "logger.add" ytm_curator` muestra
solo la línea de `configure_logging`).

## Tarea 2 — MiniMax como LLM (endpoint Anthropic-compatible) y API key desde archivo

Contexto: César eligió MiniMax (2026-11-11), su única API key de LLM. Endpoint verificado en uso diario en esta máquina
(`~/.local/bin/claude-switch:11`, `minimax-cuentas.sh:17,97`): base `https://api.minimax.io/anthropic`, cabecera
`x-api-key`, modelo `MiniMax-M3`. Hoy `ytm_curator/llm.py:92` crea `Anthropic(api_key=key, timeout=120)` **sin**
`base_url`, así que ignora `LLM_BASE_URL` con `LLM_PROVIDER=anthropic`. Además la política del entorno impide que los
agentes lean/escriban `.env`: los secretos deben poder vivir en archivos montados (`/data/credentials`, solo lectura).

Cambios:
- `config.py`: nueva variable `LLM_API_KEY_FILE` (ruta). Si `LLM_API_KEY` está vacía y `LLM_API_KEY_FILE` está
  definida, la key es el contenido del archivo sin espacios al borde; archivo inexistente o vacío → `ValueError` con un
  mensaje que **no** incluye el contenido. Nueva `LLM_MAX_TOKENS` (`llm_max_tokens`, defecto 8192, ≥ 256).
- `llm.py` `build_llm`: con `anthropic`, pasar `base_url=settings.llm_base_url` cuando esté definida, y
  `max_tokens=settings.llm_max_tokens` a `AnthropicLLM`. `AnthropicLLM.complete_json` sigue concatenando solo bloques
  `text` (MiniMax-M3 puede devolver bloques de razonamiento: se ignoran).
- `docker-compose.yml`: `env_file` pasa a `- path: .env` con `required: false`; `environment:` agrega los valores no
  secretos por defecto: `LLM_PROVIDER: anthropic`, `LLM_BASE_URL: https://api.minimax.io/anthropic`,
  `LLM_MODEL: MiniMax-M3`, `LLM_API_KEY_FILE: /data/credentials/llm.key`,
  `YTM_AUTH_FILE: /data/credentials/browser.json`, `DRY_RUN: ${DRY_RUN:-true}` (el `.env`, si existe, los
  sobrescribe — verificar el orden de precedencia de Compose y, si `environment:` gana sobre `env_file`, usar
  interpolación `${VAR:-defecto}` en todas).
- `.env.example` y `README.md`: documentar `LLM_API_KEY_FILE`, `LLM_MAX_TOKENS` y la configuración MiniMax como
  ejemplo principal (Gemini/Ollama/OpenAI quedan como alternativas comentadas).

Test (agregar a `tests/test_hardening.py`, copiar literal):

```python
from ytm_curator.config import Settings
from ytm_curator.llm import AnthropicLLM, build_llm

MINIMAX = {"LLM_PROVIDER": "anthropic", "LLM_MODEL": "MiniMax-M3",
           "LLM_BASE_URL": "https://api.minimax.io/anthropic"}


def test_api_key_from_file(tmp_path: Path) -> None:
    f = tmp_path / "llm.key"
    f.write_text("clave-de-archivo\n")
    s = Settings.from_env({**MINIMAX, "LLM_API_KEY_FILE": str(f)})
    assert s.llm_api_key.get_secret_value() == "clave-de-archivo"
    assert "clave-de-archivo" not in repr(s)


def test_env_key_wins_over_file(tmp_path: Path) -> None:
    f = tmp_path / "llm.key"
    f.write_text("de-archivo")
    s = Settings.from_env({**MINIMAX, "LLM_API_KEY": "de-env", "LLM_API_KEY_FILE": str(f)})
    assert s.llm_api_key.get_secret_value() == "de-env"


def test_missing_key_file_rejected(tmp_path: Path) -> None:
    with pytest.raises(ValueError):
        Settings.from_env({**MINIMAX, "LLM_API_KEY_FILE": str(tmp_path / "no-existe")})


def test_anthropic_client_uses_base_url_and_max_tokens() -> None:
    s = Settings.from_env({**MINIMAX, "LLM_API_KEY": "k", "LLM_MAX_TOKENS": "9000"})
    llm = build_llm(s)
    assert isinstance(llm, AnthropicLLM)
    assert str(llm.client.base_url).startswith("https://api.minimax.io/anthropic")
    assert llm.max_tokens == 9000
    assert llm.model == "MiniMax-M3"
```

Verificación:
- `bash $S/verificar.sh endurecer 2 --rojo '.venv/bin/pytest -q tests/test_hardening.py -k "key or base_url"'`
  (antes del código) y luego sin `--rojo` → verde.
- `bash $S/verificar.sh endurecer final 'docker compose config -q'` (sin `.env` presente: debe pasar gracias a
  `required: false`).

## Fuera de alcance

- Cambiar el formato de los logs, rotación de archivos, o cualquier otro motor.

PLAN_LISTO
