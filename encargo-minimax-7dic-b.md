# Encargos para minimax-cerebro (7-dic, tanda B). Usa tus subagentes en paralelo, uno por encargo.

## B1. Runbook de migración del Xeon antes de venderlo
Escribe `~/Dev/reports/migracion-xeon.md`. Es SOLO DOCUMENTO: no ejecutes nada destructivo ni modifiques repos. Contiene:
1. **Inventario vivo, con comandos de solo lectura:**
   - commits sin push (`git log --branches --not --remotes`), stashes, `git worktree list` y `~/ai-worktrees/*`, y ramas locales de `~/Dev/personal` y `~/Dev/muni`;
   - volúmenes de Docker (también los rootless), PostgreSQL, MariaDB y Redis;
   - claves age y sops (solo las rutas, nunca el contenido);
   - Tailscale y WireGuard;
   - `systemctl --user list-unit-files` y los timers.
2. **Respaldo cifrado:**
   - volcados de bases, secretos y estado con `age -r <clave pública>` hacia un disco externo;
   - `sha256sum` de cada archivo y prueba de descifrado en seco con `age -d … > /dev/null`;
   - una lista de verificación de lo que NO puede quedar fuera: `~/.config/sops/age/*`, secretos-graneros, `~/.config-claude`, memorias de `~/.claude/projects/*/memory` y `~/Dev/reports`.
3. **Sanitización, solo el día de la entrega:**
   - revocar en GitHub las llaves SSH y los deploy keys del Xeon (cuentas buguenocesar92, muni-graneros y Hefesto-spa) y los tokens locales de gh, Cloudflare, MiniMax y Codex;
   - sacar el Xeon de Tailscale;
   - los dos NVMe de 1 TB (WD Blue SN570 y WD Green SN3000) se RETIRAN por defecto;
   - si se entrega algún disco: `nvme format --ses=1` o `blkdiscard --secure`, previa verificación del modelo.

Al final, un resumen de 15 líneas o menos.

## B2. Auditoría adicional (MiniMax como crítico extra; NO reemplaza a Codex)
Lee `~/Dev/reports/paquete-codex-10dic.md` (secciones A, C y D) y los 3 planes muni sin sellar que se nombran ahí, más los 2 de MFA. Es solo lectura y sin LLM externos.
- Por cada plan, un veredicto `SIN_OBJECIONES` u objeciones numeradas con archivo:línea, contestando las preguntas de la sección D.
- En MFA, confirma que WhatsApp queda solo en fuerza 1 / compatibilidad y fuera de los roles administrativos.

Escribe el resultado en `~/Dev/reports/auditoria-minimax-planes-muni-7dic.md`. NO audites hefesto-determinismo-100: lo construyó MiniMax, así que no sería otra casa. Esa revisión la hace Codex el 10-dic.

Reglas: las de `arranque-minimax-cerebro.md`. No se toca `~/ai-worktrees/hefesto-determinismo-100`, no se hace merge ni push.
