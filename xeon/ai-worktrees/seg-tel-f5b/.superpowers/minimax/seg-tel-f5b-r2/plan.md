# seg-tel-f5b-r2 — Vitest en verde con el arreglo del botón del release 3

Worktree `/home/cesar/ai-worktrees/seg-tel-f5b`, base = HEAD actual. El arquitecto ya fusionó en esta rama `release3/telefonia-app`, con el arreglo `seg-tel-r3-boton-r2`. Sin push.

## Diagnóstico (revisión de `seg-tel-f5b-r1`)

La única objeción fue Vitest con exit 1 en la tarea 2 y en la final. El rojo era `BarraDeSala.registrar.test.tsx`, por el choque entre develop y telefonía, que ya se arregló en la rama base y llegó con el merge. El código de F5b no cambia.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es una verificación después de un merge.

## Tarea 2 — Volver a verificar Vitest

No se toca código. Si Vitest sigue en rojo por algo de F5b, se corrige con TDD dentro de los archivos de F5b y se commitea; si es por otra cosa, se detiene y se reporta.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5b-r2 2 '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r2 2 '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`

## Verificación final

- `verificar.sh seg-tel-f5b-r2 final '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r2 final '~/bin/carga-segura seg-f5b-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-tel-f5b tests/Feature/Telefonia tests/Feature/Consola tests/Unit'`
- `verificar.sh seg-tel-f5b-r2 final '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-tel-f5b-r2 final '~/bin/carga-segura seg-f5b-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-tel-f5b-r2 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f5b-r2 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.

## Fuera de alcance

Cambios de diseño, `infra/`, push, PR y merge.

## Crítica del plan

Ronda de verificación tras un merge. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus sobre todo F5b (base `f1185047`) y Codex confirma.

PLAN_LISTO
