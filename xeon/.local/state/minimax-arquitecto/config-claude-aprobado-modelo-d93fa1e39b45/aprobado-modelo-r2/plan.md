# Plan aprobado-modelo-r2: tres regresiones de la suite completa

Worktree: `/home/cesar/ai-worktrees/config-claude-aprobado-modelo`, rama `feature/aprobado-modelo`. Continúa sobre
`30add42` (slug `aprobado-modelo`: sus commits se conservan y sus criterios siguen vigentes por referencia en
`.superpowers/minimax/aprobado-modelo/plan.md`).

Hallazgo de Brain (3-dic), reproducido por el arquitecto en este worktree: la suite completa de la skill falla en tres
tests que en `main` pasan. El plan anterior solo pedía `respaldo.bats` como verde: error del arquitecto, no del
constructor.

## Datos de cliente: no

## Diagnóstico

1. `tests/calidad.bats:9-11` («shellcheck -x de scripts y hooks no emite avisos»): falla por dos avisos *info* en
   `scripts/verificar.sh`, que vienen de `verificar-senales` (`532aa0b`), no de este carril:
   - `verificar.sh:185` SC2329: `_interrumpido` «never invoked» (lo invoca `trap`, shellcheck no lo ve).
   - `verificar.sh:225` SC2016: comillas simples en el `bash -c` interno, a propósito (`$$`, `$1` y `$2` los
     expande el bash interno).
2. `tests/claude-arquitecto.bats:205` («revisar: APROBADO=0 …, CAMBIOS=2, sin veredicto=1»): la tercera revisión es
   incremental, la responde Sonnet y con este carril sale 4 (provisional), que es el diseño.
3. `tests/claude-arquitecto.bats:521` («tras un rechazo mecánico la revisión sigue siendo incremental…»): el test
   afirma que revisa Sonnet (`arg_de --model` = sonnet) y que sale 0; con este carril sale 4, por diseño.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: dos directivas de shellcheck y dos códigos esperados.

## Reglas para el constructor

- Solo este worktree. Archivos y cambios, exactamente:
  - `skills/minimax-con-arquitecto-claude/scripts/verificar.sh`: una línea justo antes de `_interrumpido() {`:
    `# shellcheck disable=SC2329  # la invoca trap (TERM/INT/HUP), shellcheck no lo ve.`
    y una línea justo antes del bloque `{ setsid -w bash -c '…`:
    `# shellcheck disable=SC2016  # $$, $1 y $2 los expande el bash interno, no este.`
    Nada más en ese archivo.
  - `skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats:205`: `[ "$status" -eq 0 ]` →
    `[ "$status" -eq 4 ]`, y en la línea siguiente a esa agregar `[[ "$output" == *"APROBADO-PROVISIONAL (claude sonnet)"* ]]`.
  - `skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats:521`: `[ "$status" -eq 0 ]` →
    `[ "$status" -eq 4 ]`. Nada más en ese test.
- Si con estos cambios la suite completa sigue con algún `not ok`, **no** se toca otro test: `bloqueo.md` con el nombre
  del test, su salida y la causa.
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh`; push; commitear algo
  bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; subir `CARGA_MAX_*`; `pkill -f`;
  `.env`; tocar `~/.config-claude` o sus hooks; inspeccionar procesos ajenos; correr verificaciones que este plan no
  pide. Si una verificación se corta, no se corre encima: `bloqueo.md` y se termina.
- Toda verificación con `bash $S/verificar.sh aprobado-modelo-r2 <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: suite completa en verde

**Verificación:**
- Rojo (antes de tocar nada): `bash $S/verificar.sh aprobado-modelo-r2 1 --rojo 'env -u ARQUITECTO_CADENA -u CLAUDE_REVISOR_MODEL -u CLAUDE_ARQUITECTO_MODEL carga-segura aprobado-modelo-r2 -- bats skills/minimax-con-arquitecto-claude/tests/'` ≠ 0.
- Verde: `bash $S/verificar.sh aprobado-modelo-r2 1 'env -u ARQUITECTO_CADENA -u CLAUDE_REVISOR_MODEL -u CLAUDE_ARQUITECTO_MODEL carga-segura aprobado-modelo-r2 -- bats skills/minimax-con-arquitecto-claude/tests/'` sale 0.

## Sin universal-pattern-detector: el diff es bash y bats; el detector analiza 0 archivos aquí

## Verificación final

- `bash $S/verificar.sh aprobado-modelo-r2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh aprobado-modelo-r2 final 'test -z "$(git diff --name-only 30add42..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/verificar\.sh|tests/claude-arquitecto\.bats)")"'`

## Fuera de alcance

- Cambiar el comportamiento de `aprobado-modelo` (ya aprobado).
- `universal-pattern-detector` (declarado arriba).
- Instalar en `~/.config-claude`.

PLAN_LISTO
