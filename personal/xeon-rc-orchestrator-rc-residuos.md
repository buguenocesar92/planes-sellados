# xeon-rc-orchestrator — rc-residuos

**Fecha:** 2026-11-22 · **Rama:** `feat/rc-residuos` (worktree `~/Dev/personal/wt-rc-residuos`) · **Base:** `develop`
**Estado:** revisión del arquitecto APROBADO (salida 0, Gemini). Sin push: el plan lo excluye.

## Qué se corrigió

1. **Valores vacíos = «sin configurar»** (`src/xeon_rc/config.py`). El archivo de entorno que deja
   `install.sh` trae `TELEGRAM_ALLOWED_USER_ID=` y la credencial del bot vacías: con eso **toda** la
   CLI fallaba al cargar los ajustes (`Input should be a valid integer ... input_value=''`), aunque
   no usara Telegram. Ahora un valor vacío o de solo espacios es `None` en los campos opcionales
   (`telegram_bot_token`, `telegram_allowed_user_id`, `telegram_allowed_chat_id`, `permission_mode`,
   `tmux_socket`) y `CLAUDE_BIN` vacío vuelve a `claude`. Un valor no numérico sigue fallando.
2. **Tope del registro de rechazos** (`src/xeon_rc/security_log.py`). `security.log` crecía sin
   límite: cualquiera que escribiera al bot podía llenarlo. Ahora rota a `security.log.1` al pasar
   1 MiB, dejando una sola copia anterior.

Sin patrón de diseño: el plan evaluó que no lo amerita (un validador previo y una rotación simple).

## Evidencia

- Tarea 1: rojo `exit=1` (7 fallos por los campos vacíos) → verde `exit=0` (8/8 y suite completa).
- Tarea 2: rojo `exit=1` (2 fallos por `max_bytes` inexistente) → verde `exit=0` (3/3 y suite completa).
- `uv run pytest -q`: 243 passed. `uv run ruff check .`: limpio.
- `red-team-fuzzer --base develop .`: 0 ALTO, 0 MEDIO.
- `universal-pattern-detector --with-semgrep --base develop .`: 0 ALTO, 0 MEDIO, 1 BAJO
  (lista larga de parámetros en `log_denied`: el parámetro `max_bytes` lo exige el test de
  aceptación; no se introduce patrón, según el plan).
- Prueba de extremo a extremo: con el `.env.example` tal como lo instala `install.sh` (sin bot),
  `rc-fleet recent --json` responde `{"hours": 12.0, "projects": [], "skipped": []}` con salida 0.

## Commits

`c70bd17` Tarea 1 · `0fc2368` Tarea 2 · `ec6474d` README · `a7ebe51` evidencia · `cf9e0b1` revisión.

## Pendiente fuera de este carril

El carril paralelo `feat/rc-trust` sigue con tmux, bot, CLI y Termux.
