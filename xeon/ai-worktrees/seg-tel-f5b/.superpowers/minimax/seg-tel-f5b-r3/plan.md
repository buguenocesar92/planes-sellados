# seg-tel-f5b-r3 — Revertir el timeout ajeno y repetir Vitest

Worktree `/home/cesar/ai-worktrees/seg-tel-f5b`, base = HEAD actual. Sin push.

## Diagnóstico (revisión de `seg-tel-f5b-r2`)

- El commit `4a19aac2` subió a 15 000 ms el límite de un test de `resources/js/consola/pages/Sala.registrarYAsignar.test.tsx:95-97`.
- Ese archivo viene de develop (`b982aba4`, ya en `origin/develop`), **no** de F5b. El plan pedía detenerse ante un rojo ajeno.
- El rojo fue un timeout de 5103 ms con la máquina cargada. En aislado, el test pasa en unos 4,5 s.

**Decisión del arquitecto:** F5b no toca tests ajenos. Si el timeout se repite con carga baja, se trata aparte sobre develop.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. Es un revert y una nueva verificación.

## Tarea 2 — Revert y verificación

1. Ejecutar `git revert --no-edit 4a19aac2`. La línea 95 vuelve a `    });`.
2. Repetir Vitest con el comando idéntico de abajo.
   - Si pasa, se terminó.
   - Si **vuelve a vencer el plazo** en ese mismo test, **no** tocarlo. Repetir el comando idéntico **una** vez más.
   - Si sigue fallando, anotar en `reporte.md` los ms del test, la carga (`cat /proc/loadavg`) y detenerse.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-tel-f5b-r3 2 '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`

## Verificación final

- `verificar.sh seg-tel-f5b-r3 final '~/bin/carga-segura seg-f5b-vitest -- npx vitest run resources/js/consola'`
- `verificar.sh seg-tel-f5b-r3 final '~/bin/carga-segura seg-f5b-tsc -- npx tsc --noEmit'`
- `verificar.sh seg-tel-f5b-r3 final 'red-team-fuzzer .'`
- `verificar.sh seg-tel-f5b-r3 final 'universal-pattern-detector --with-semgrep .'`

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido **idéntico**, sin cambiar código entre una corrida y otra.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- **No tocar ningún archivo que no sea de F5b.**

## Fuera de alcance

Cualquier test o archivo de develop, push, PR y merge.

## Crítica del plan

Responde a la revisión de Opus. Se sella con ARQ_CRITICA_PLAN=0; revisa Opus todo F5b (base `ac32c474`) y Codex confirma.

PLAN_LISTO
