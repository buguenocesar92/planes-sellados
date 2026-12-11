# Crítica Antigravity (agy, gemini-4-argon-high, bwrap solo lectura) — 2026-11-28T16:42:20-03:00

Revisión en solo lectura de [plan.md](file:///home/cesar/ai-worktrees/scripts-rotar-token/.superpowers/minimax/rotar-token-composer/plan.md) y contraste con los archivos citados en el repositorio:

1. **Referencias del Diagnóstico y rutas del repo**:
   - [publicar-ramas/lib.sh](file:///home/cesar/ai-worktrees/scripts-rotar-token/publicar-ramas/lib.sh#L17-L31) y [publicar-ramas/lib.sh](file:///home/cesar/ai-worktrees/scripts-rotar-token/publicar-ramas/lib.sh#L99-L115): coinciden las líneas citadas (`export CLAUDE_SESSION_WHO` en L17, `dueno_de_url` en L23-30 y `preparar_auth` en L99-117).
   - [ci-xeon/cve-merge-gate](file:///home/cesar/ai-worktrees/scripts-rotar-token/ci-xeon/cve-merge-gate#L709): coincide el patrón `DBUS_SESSION_BUS_ADDRESS=unix:path=/nonexistent ... gh auth token --user` en L709.
   - [avisar-telegram.sh](file:///home/cesar/ai-worktrees/scripts-rotar-token/avisar-telegram.sh#L1-L13): coinciden las líneas y la regla de enviar solo estados, nombres y conteos.
   - [publicar-ramas/tests/ayudante.bash](file:///home/cesar/ai-worktrees/scripts-rotar-token/publicar-ramas/tests/ayudante.bash#L6-L57) y [verificar.sh](file:///home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh#L1-L94): existen en las rutas indicadas y su interfaz (`verificar.sh <slug> <tarea|final> [--rojo] '<comando>'`) coincide con los comandos del plan.
2. **Consistencia Contrato ↔ Stubs ↔ Tests**:
   - Los conteos de tests coinciden en cada tarea: `lib.bats` (22), `rotar.bats` (18 → 40), `ejecutar.bats` (12 → 52), `vencimiento.bats` (13 → 65) y verificación final (65 + 55 = 120).
   - Los argv esperados por los stubs (`tests/stubs/{gh,curl,avisar}`), los códigos de salida (`0`, `1`, `2`), los canales (`stdout` vs `stderr` con `run --separate-stderr`) y los formatos de informe y avisos de Telegram coinciden exactamente entre el Contrato y las aserciones.
3. **Protección del token (`RTC_TOKEN` y `CUENTA_TOKEN`)**:
   - `RTC_TOKEN` se lee de archivo validado por `rtc_archivo_seguro` (no symlink, regular, dueño `RTC_UID`, permisos `<= 600`), no se exporta al entorno, no se imprime en errores de formato ni de opción desconocida, y viaja únicamente por `stdin` hacia `curl -K -` y `gh secret set`.
   - `CUENTA_TOKEN` solo se pasa en el entorno de cada invocación a `gh` (`GH_TOKEN="$CUENTA_TOKEN"`).
4. **Aislamiento de entidades, SSRF/inyección y fallas cerradas**:
   - Se limpia `GH_TOKEN`/`GITHUB_TOKEN` con `env -u` al pedir `gh auth token --user <e>`, se filtran repos por prefijo `<e>/`, se filtran paquetes del `composer.lock` exclusivamente del dueño `<e>`, y la configuración se separa en `$RTC_CONFIG_DIR/<entidad>/`.
   - `rtc_zipball` valida `<dueño/paquete>` y `<ref>` por regex estricta, fija `https://api.github.com/repos/...`, fuerza `--proto =https` y omite `-L`.
   - Los IDs de caché se validan con `^[0-9]+$`, `caches.tsv` y `vencimiento` se procesan como datos sin `source`/`eval`, y cualquier fallo en listado de secretos, lectura de lock (distinto de HTTP 404) o verificación de zipball aborta antes de tocar secretos.

CRITICA: SIN_OBJECIONES
