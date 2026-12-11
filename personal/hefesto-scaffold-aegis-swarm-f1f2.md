# hefesto-scaffold — Aegis Swarm Engine, Fases 1 y 2 (2026-11-19)

Rama local `feature/aegis-swarm-engine` (desde `develop` ac6049a), worktree `/tmp/hefesto-swarm/personal/wt-aegis-swarm`.
Sin push ni PR.

## Aprobación
- `aegis-swarm-f1f2`: 7 tareas, construidas por MiniMax-M3 en 3 rondas. La revisión la hizo Claude, porque Copilot y Codex estaban sin cuota: CAMBIOS (12 ítems, 3 de seguridad) → CAMBIOS (faltaba evidencia) → APROBADO.
- `aegis-llm-sin-ui`: llama.cpp v1.0.0 no compilaba porque la descarga de la UI web falla con el clon superficial. Ahora se compila sin UI. APROBADO.

## Desplegado en el Xeon
- `aegis-llm.service` (systemd de usuario), llama-server en modo router en `127.0.0.1:8086`, con API key en `~/.config/aegis-llm/api-keys`.
  El 8080 lo ocupa Reverb de seguridad-graneros.
- Modelos Q4_K_M con sha256 verificado: Qwen3.6-35B-A3B-MTP (22.7 GB), LFM2.5-24B-A2B (14.5 GB) y gemma-4-E4B (5 GB).
- `~/.local/bin/hefesto-swarm` con los perfiles personal, muni y muni-kit en `~/.config/hefesto-swarm/profiles` (base_url :8086) y `catalog.json`.

## Medido (`hefesto-doctor --check-llm`, con load average del host entre 20 y 30)
- gemma4-e4b 3.7 tok/s, lfm2.5-24b-a2b 6.9 tok/s, qwen3.6-35b-a3b-mtp 2.9 tok/s. Queda "degradado" con el umbral de 5.
- 1 nodo NUMA visible: `numactl --interleave=all` no tiene efecto, porque el BIOS ya intercala la memoria.
- Con dos modelos cargados, la RAM disponible baja a 5–10 GiB.

## Pendiente
- Ajustar los hilos (32 compiten con el CI y las otras sesiones) y medir con el host en reposo.
- Push y PR draft a develop. Fase 3 (index-xeon-workspaces, grafos .ua). Fase 4 (paquetes públicos; laravel-blind-index no puede salir de código municipal).
- muni-kit: no existe `~/Dev/muni-kit` ni tiene cuenta configurada.
- `pre_push_gate` vacío en los perfiles: `--open-pr` no funciona hasta configurarlo.
