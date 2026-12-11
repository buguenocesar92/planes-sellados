# ai-quota-monitor — carril 5 aqm-cd-candado (29-nov)

**Resultado: no hizo falta cambiar código.** Las dos cosas que el relevamiento daba por pendientes ya estaban en main (58fe394, desplegado):

- **Candado del CD:** usa `flock -n 9` sobre `${XDG_RUNTIME_DIR}/ai-quota-monitor-cd.lock` (commit 579b157), no `mkdir`. `scripts/cd_deploy.sh:425-458`.
  Prueba de la falla: maté con SIGKILL a un proceso que tenía el candado. El archivo quedó en disco, pero el `flock -n` siguiente salió 0 (con el titular vivo había salido 1).
  No queda candado huérfano. Lo cubren los bats `candado tomado por otro proceso` y `el candado se suelta al terminar`.
- **Secretos en el `repr` de `Config`:** `token`, `deepseek_api_key`, `telegram_bot_token` y `github_token` llevan `field(repr=False)` (commit ebca79c). `app/aqm/config.py:210-232`.
  `app/tests/test_v3_pulido3.py` y `test_v3_pulido2.py` comprueban que ningún valor aparece en `repr`/`str`. Busqué variantes:
  - `Context` contiene la `Config`, así que hereda su `repr` sin secretos.
  - No hay `asdict`, `vars`, `%r` ni logs de la config.
  - `sync_cli_usage.py` pasa el token como argumento y no lo guarda en un dataclass.
- **El relevamiento se equivocó** en este punto: miró el informe viejo de `aqm-cicd` y no el código.

## Evidencia (29-nov)
- pytest `app/`: 205 passed; `tests_correccion`: 67 passed; bats `tests_cd`: 42 ok, 0 not ok.
- Cabo suelto de `aqm-datos`: corrí `red-team-fuzzer --todo .` sobre el código actual (58fe394, 187 archivos): 0 ALTO, 0 MEDIO, salida 0.
  `universal-pattern-detector --with-semgrep --todo .`: salida 0, sin ALTO; solo olores BAJO de tamaño (funciones largas, muchos argumentos).
  Avisa de 1 archivo sin analizar. Eso cierra el motivo de la revision-8; el plan no se reabrió.
- En vivo:
  - CD a las 14:28: «ya está desplegada la versión 58fe394: no hay nada que hacer».
  - `curl http://100.88.136.51:8098/` → 200; `ai-quota-monitor-app-1 Up (healthy)`.
  - El candado es un archivo regular 0600 en `/run/user/1000`; no hay ningún directorio candado.

## Sin PR ni despliegue
Como no hubo cambio, no hubo plan, construcción, revisión, PR ni merge.

## Pendientes de César (sin cambios)
- Sincronizador en la ThinkPad (`install_sync.sh --codex-limits --claude-limits`).
- `GITHUB_TOKEN`/`GITHUB_USER` para Copilot real.
- Saldos iniciales de MiniMax y Anthropic; recargar DeepSeek.
- Sin probar: qué tarjetas muestran dato real (requiere el token del panel).
