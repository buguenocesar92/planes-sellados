# seg-asterisk-lab-r4 — documentación del cutover fiel al código y prueba de humo sin CDR de verdad

Worktree `/home/cesar/ai-worktrees/seg-asterisk`, rama `feature/telefonia-1511-lab-asterisk`, base = HEAD actual. Sin push. Hallazgos de la segunda casa (Opus, `~/ai-worktrees/_logs/opus2-asterisk-lab-r3.md`).

## Diagnóstico

1. `infra/asterisk/CUTOVER_GTD.md:5-6` dice que «sólo esa IP y la red Tailscale» pueden usar el troncal. El código acepta solo `GTD_SBC_IP/32`. Quien haga el cutover siguiendo el documento podría volver a abrir el troncal a la tailnet.
2. `infra/asterisk/tests/humo.sh` (prueba c2, ~`:1147`) busca solo `Master.csv`, `cdr-*` y `cel-*`. Le falta `master.db`, que escribe `cdr_sqlite3_custom`, y no comprueba en el contenedor que **ningún** módulo CDR o CEL esté cargado.
3. `infra/asterisk/README.md:199`: a la línea de transporte le falta el punto final.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: documentación y una prueba de humo.

## Tarea 1 — Cutover, prueba c2 y README

1. **Prueba (rojo primero)**: extender c2 en `humo.sh`.
   - Agregar `master.db` y cualquier `*.db` en `/var/log/asterisk` a la búsqueda de archivos.
   - Ejecutar `asterisk -rx 'module show like cdr_'` y `asterisk -rx 'module show like cel_'` y exigir **0 módulos corriendo**. Parsear la línea de conteo de la salida o, si no la hay, que no aparezca ningún `Running`.
   - Ejecutar `asterisk -rx 'cdr show status'` y exigir que no haya ningún backend registrado.

   Si con la configuración actual alguno de estos módulos aparece cargado, es un defecto real: agregar el `noload` que falte en `templates/modules.conf.tpl`.
2. **Documentación:**
   - `CUTOVER_GTD.md`: quitar «y la red Tailscale». El troncal acepta solo `GTD_SBC_IP/32`, y el documento debe decir explícitamente que **no** se amplía.
   - `README.md:199`: agregar el punto final.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-asterisk-lab-r4 1 '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'`
- `verificar.sh seg-asterisk-lab-r4 1 'bats infra/asterisk/tests'`
- `verificar.sh seg-asterisk-lab-r4 1 '! grep -qi "red tailscale" infra/asterisk/CUTOVER_GTD.md'`

Commit: `fix(telefonia): cutover sin la tailnet y prueba de humo que confirma cero módulos CDR/CEL`.

## Verificación final

- `verificar.sh seg-asterisk-lab-r4 final 'bats infra/asterisk/tests'`
- `verificar.sh seg-asterisk-lab-r4 final '~/bin/carga-segura seg-asterisk-humo -- bash infra/asterisk/tests/humo.sh'`
- `verificar.sh seg-asterisk-lab-r4 final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Repetir un comando fallido **idéntico**. Una corrida en rojo se registra **solo** con `--rojo`. Si cambia `modules.conf.tpl`, recrear el contenedor con `docker compose -f infra/asterisk/docker-compose.asterisk.yml --env-file infra/asterisk/.env up -d --build`. Nunca `pkill`.

## Fuera de alcance

La app Laravel, el troncal real, push, PR y merge.

## Crítica del plan

Ronda mínima por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
