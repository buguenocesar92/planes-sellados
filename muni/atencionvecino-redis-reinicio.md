# atencionvecino — test de reinicio del Redis de producción (2026-11-16)

- **PR:** https://github.com/muni-graneros/atencionvecino/pull/167 (`bugfix/claude-redis-reinicio-test` → `develop`), commits `830c558` y `0f700c2`.
- **Resultado:** el Redis de este sistema NO tiene el defecto del 16-nov (corre entero como `user: redis`). No se tocó el compose. Queda el test de protección, el fixture defectuoso que lo pone en rojo y el enganche al CI (job `scripts`).
- **Evidencia local:** `bats tests/bash/redis-reinicio.bats` 3/3; con la variante defectuosa, `ROJO: reinicio 1` y `sh: can't create /tmp/redis.conf: Permission denied`. `bats tests/bash` 46/46, `phpunit tests/Unit` 182, Pint, shellcheck y actionlint limpios.
- **Producción (solo lectura):** contenedor creado el 15-nov, reiniciado el 16-nov, `RestartCount=0`, `/tmp/redis.conf` `redis:redis 600`.
- **Revisión:** Codex aprobó provisional (salida 4, zona sensible); Claude Opus confirmó (salida 0). Copilot estaba en enfriamiento por cuota.
- **Pendiente:** merge a `develop`/`main` (César). La suite `tests/Feature` solo corre en el CI.
