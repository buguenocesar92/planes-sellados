### Revisión contra el plan (`alertas-personal`, ronda 1)

Se revisaron los cambios respecto a [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/ci-xeon-personal-claude-alertas-personal-b2021d1737aa/alertas-personal/plan.md) usando [diff.patch](file:///home/cesar/.local/state/minimax-arquitecto/ci-xeon-personal-claude-alertas-personal-b2021d1737aa/alertas-personal/diff.patch), [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/ci-xeon-personal-claude-alertas-personal-b2021d1737aa/alertas-personal/log.txt) y [verificacion.txt](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/.superpowers/minimax/alertas-personal/verificacion.txt):

- **Tarea 1 — [alertas-enviar.sh](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/alertas-enviar.sh) y [tests/test-alertas-enviar.bats](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/tests/test-alertas-enviar.bats)**:
  - Cumple el contrato completo: valida `CI_ESTADO` (ruta absoluta obligatoria, salida `2`), etiqueta (`^[A-Za-z0-9_-]{1,40}$`), `CI_ALERTAS_CRED` y `CI_ALERTAS_CRED_PROHIBIDAS` con `:-` y `realpath -m` rechazando la credencial municipal, permisos `0600` y dueño, lectura como datos sin `source` ni `eval`, y validación estricta de `TELEGRAM_BOT_TOKEN` y `TELEGRAM_CHAT_ID`.
  - El token y el chat pasan a `curl` por stdin (`-K -`) y nunca por `argv`, entorno ni logs; `ALERTAS_SECO=1` no invoca `curl` ni borra/marca archivos; descarta alertas fallidas > 86400 s como `descartada.*` y gestiona pausa/reanudación con `alertas-pausa-avisada`.
  - Los 19 tests de [tests/test-alertas-enviar.bats](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/tests/test-alertas-enviar.bats) coinciden con el plan y pasan junto a `shellcheck -x`.

- **Tarea 2 — [alerta-dejar.sh](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/alerta-dejar.sh), [tests/test-alerta-dejar.bats](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/tests/test-alerta-dejar.bats) y [tests/test-cuota-github-dueno.bats](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/tests/test-cuota-github-dueno.bats)**:
  - Valida exactamente 1 argumento no vacío y `CI_ESTADO` absoluto (salida `2`), normaliza saltos/tabuladores a una línea, recorta a 500 caracteres, escapa HTML con `sed` y escribe atómicamente vía `.alerta.XXXXXX` + `mv -f`.
  - Los 5 tests nuevos y el test agregado a [tests/test-cuota-github-dueno.bats](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/tests/test-cuota-github-dueno.bats) coinciden con el plan y pasan; `cuota-github.sh` no fue modificado.

- **Tarea 3 — [despachador.sh](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/despachador.sh) y [tests/test-alerta-lanzamiento.bats](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/tests/test-alerta-lanzamiento.bats)**:
  - El diff de [despachador.sh](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/despachador.sh) se limita a la cabecera (`#L56-L57`), `alerta_lanzamiento()` (`#L122-L139`) y sus dos llamadas en `lanzar()` (`#L616` y `#L627`), guardadas con `CI_ALERTAR_LANZAMIENTO=1` y freno por TTL (`alerta-lanzamiento`), sin exponer respuestas de la API ni el JIT.
  - Los 6 tests nuevos en [tests/test-alerta-lanzamiento.bats](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/tests/test-alerta-lanzamiento.bats) coinciden con el plan y pasan junto a `test-dueno-despachador.bats`, `test-cuota.bats` y `shellcheck -x`.

- **Tarea 4 — [instalar-personal.sh](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/instalar-personal.sh), [tests/test-instalar-personal.bats](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/tests/test-instalar-personal.bats) y [docs/cuenta-personal.md](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/docs/cuenta-personal.md)**:
  - Valida `PERSONAL_ALERTAS_CRED` en todos los modos (ruta absoluta segura y distinta de `telegram.env` vía `realpath -m`), añade `CUOTA_AVISAR`, `CI_ALERTAS_CRED`, `CI_ALERTAS_ETIQUETA` y `CI_ALERTAR_LANZAMIENTO=1` a `personal.env` sin secretos, genera `ci-xeon-alertas-personal.service` y `.timer`, los incluye en `--seco` y los activa en `--activar` sin tocar unidades municipales ni crear la credencial.
  - Los tests (19 en total) y la documentación en [docs/cuenta-personal.md](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/docs/cuenta-personal.md) cumplen todos los puntos del plan sin secretos reales.

- **Alcance y verificación final**:
  - Ningún archivo fuera de alcance fue modificado (`notificador-telegram.sh`, `bot-telegram.py`, `cuota-github.sh`, `tren.sh`, `config.sh`, `instalar-notificador.sh`, `instalar-bot.sh` intactos).
  - En [verificacion.txt](file:///tmp/ai-worktrees/ci-xeon-personal-claude-alertas-personal/.superpowers/minimax/alertas-personal/verificacion.txt#L1218-L1398), la corrida final completa reporta `1..184` todos `ok`, `shellcheck -x` limpio y diff vacío en los archivos protegidos.

VEREDICTO: APROBADO
