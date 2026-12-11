# Plan critica-gemini-2: orden acordado de críticos, sellar no sella sin crítica, evidencia desde cero

Worktree: `/home/cesar/ai-worktrees/config-claude-critica-gemini`, rama `feature/critica-gemini`, sacada de `62dd3cb`.
Reemplaza al slug `critica-gemini`: su `verificacion.txt` quedó con un bloque interrumpido (línea 393, la suite completa
por `carga-segura`), que la compuerta no deja pasar nunca, y su rojo de la Tarea 4 no es válido (lo reconoció el
constructor). El código de ese slug ya está commiteado (`4623a28`, `e34181d`, `35b523d`) y **se conserva**; sus
criterios siguen vigentes por referencia: `.superpowers/minimax/critica-gemini/plan.md` (Tareas 1 a 4). Este slug
agrega dos cambios acordados con dev-8a (2-dic) y rehace toda la evidencia.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/criticos.sh:36`: `CRITICOS_DEFECTO='deepseek,copilot,gemini,opus'`. El
  orden acordado es `gemini,copilot,deepseek,opus` (DeepSeek procesa en China y hoy no tiene saldo: va después de las
  dos casas sin transferencia internacional).
- `skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh:1321`: si ningún crítico responde (rc 1 o 6),
  `sellar` sella igual con `AVISO`. Acordado: **no se sella**. La salida explícita es `ARQ_CRITICA_PLAN=0` con el porqué
  escrito en el plan (ya existe, `:1312`/`:1323-1326`).
- `skills/minimax-con-arquitecto-claude/tests/criticos.bats`: varios tests asumen el orden viejo por defecto (`:108`,
  `:122`, `:130`, `:143-197`) y tres asumen el sellado con `AVISO` (`:261`, `:464`, `:474`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es cambiar un valor por omisión y una rama de un `case`.

## Reglas para el constructor

- Solo este worktree. Archivos: los seis que ya toca la rama (ver la verificación final). Nada más.
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar` reales; `gh` en cualquier
  forma; push; commitear algo bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; la suite
  completa de `tests/` (el Xeon no lleva carga desde el 2-dic: solo los archivos bats de abajo); subir `CARGA_MAX_*`;
  `pkill -f`; leer `.env` o el entorno de otras sesiones; tocar `~/.config-claude` (instalación viva) o sus hooks.
- Toda verificación se registra con `bash $S/verificar.sh critica-gemini-2 <N|final> [--rojo] '<comando exacto>'`, con
  el comando **literal** de este plan.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: orden por defecto y sellar sin crítica falla

**Criterios de aceptación:**
1. `criticos.sh`: `CRITICOS_DEFECTO='gemini,copilot,deepseek,opus'`. Comentarios y encabezados que nombren el orden se
   actualizan.
2. `claude-arquitecto.sh`, rama `sellar`: si `criticar_plan` sale con algo distinto de 0 y 2, **no** se llama a
   `sellar_plan`; se imprime a stderr
   `PLAN SIN CRÍTICA: ningún crítico respondió (rc=<rc>). No se sella. Si hay que sellar igual, ARQ_CRITICA_PLAN=0 y el porqué escrito en el plan.`
   y se sale con ese mismo rc (1 o 6). El comentario de `:1310-1311` se actualiza. `criticar` no cambia.
3. Tests nuevos al final de `criticos.bats`, con este contenido exacto:

```bash
# ---------------------------------------------------------------- t5: orden acordado y sellar sin crítica

@test "t5: orden por defecto gemini → copilot → deepseek → opus: cada 6/1 pasa al siguiente" {
  responder agy 1 "fallo raro" 1
  responder agy 2 "fallo raro" 1
  responder copilot-worker default "modelo no habilitado" 3
  ds_clave sinsaldo
  responder claude default "$OK_TXT"
  run bash "$ARQ" sellar demo
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(orden)" = "agy agy copilot-worker deepseek claude" ]
  sellado
  [ "$(cut -d' ' -f1 "$(estado)/critico-plan.txt")" = opus ]
}

@test "t5: gemini SIN_OBJECIONES detiene la cadena: no se consulta a copilot, deepseek ni opus" {
  responder agy default "$OK_TXT"
  ds_clave ok
  run bash "$ARQ" sellar demo
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(orden)" = "agy" ]
  [ "$(cut -d' ' -f1 "$(estado)/critico-plan.txt")" = gemini ]
}

@test "t5: ningún crítico responde: sellar no sella, sale con el rc de la cadena y nombra ARQ_CRITICA_PLAN=0" {
  responder agy default "fallo raro" 1
  responder copilot-worker default "modelo no habilitado" 3
  ds_clave sinsaldo
  responder claude default "fallo" 1
  run bash "$ARQ" sellar demo
  [ "$status" -eq 1 ] || [ "$status" -eq 6 ]
  ! sellado
  [[ "$output" == *"PLAN SIN CRÍTICA"* ]]
  [[ "$output" == *"ARQ_CRITICA_PLAN=0"* ]]
  [ "$(cat "$(estado)/critico-plan.txt")" = ninguno ]
}

@test "t5: con ARQ_CRITICA_PLAN=0 y sin críticos disponibles, sellar sí sella" {
  export ARQ_CRITICA_PLAN=0
  responder agy default "fallo raro" 1
  run bash "$ARQ" sellar demo
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  sellado
  [ "$(llamadas agy)" -eq 0 ]
}
```

4. Tests existentes de `criticos.bats` (y de `critica-deepseek.bats`, si alguno asume el orden viejo): **los únicos
   cambios permitidos** son
   a. agregar como primera línea `  export ARQ_CRITICOS=deepseek,copilot,gemini,opus` en los tests que asumen el orden
      viejo por defecto (su intención era probar la caída de la cadena, no el valor por omisión);
   b. en `:261`, `:464` y `:474` (los que esperaban sellado con `AVISO`): cambiar el título para decir que no se sella,
      y reemplazar `[ "$status" -eq 0 ]` + `[[ "$output" == *"AVISO"* ]]` + `sellado` (del `sellar`) por
      `[ "$status" -ne 0 ]`, `! sellado` y `[[ "$output" == *"PLAN SIN CRÍTICA"* ]]`. El resto de sus aserciones queda.
   Ningún otro test se toca, ni se borra.

**Verificación:**
- Rojo: `bash $S/verificar.sh critica-gemini-2 1 --rojo 'bats -f "^t5: " skills/minimax-con-arquitecto-claude/tests/criticos.bats'` ≠ 0
  (con los tests nuevos escritos y el código todavía sin cambiar; commit del test aparte, antes del código).
- Verde: `bash $S/verificar.sh critica-gemini-2 1 'bats skills/minimax-con-arquitecto-claude/tests/criticos.bats skills/minimax-con-arquitecto-claude/tests/critica-deepseek.bats'` sale 0.

## Tarea 2: SKILL.md y evidencia de lo heredado

1. `SKILL.md`: la sección de la crítica del plan dice el orden nuevo y que, si ningún crítico responde, `sellar` **no**
   sella (salida 1/6) salvo con `ARQ_CRITICA_PLAN=0` y el porqué escrito. Se quita toda frase que diga «se sella igual
   con AVISO» para la crítica del plan.
2. Se registra en verde la evidencia de las Tareas 1 a 4 del plan anterior, con estos comandos.

**Verificación:**
- Verde: `bash $S/verificar.sh critica-gemini-2 2 'bats skills/minimax-con-arquitecto-claude/tests/calidad.bats skills/minimax-con-arquitecto-claude/tests/raiz-por-partes.bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats && ! grep -n "se sella igual con .AVISO" skills/minimax-con-arquitecto-claude/SKILL.md && grep -q "gemini → copilot → deepseek → opus" skills/minimax-con-arquitecto-claude/SKILL.md'` sale 0.
- Verde: `bash $S/verificar.sh critica-gemini-2 2 '~/bin/carga-segura critica-gemini-2-respaldo -- bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats'` sale 0.

## Verificación final

- `bash $S/verificar.sh critica-gemini-2 final 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/*.sh'`
- `bash $S/verificar.sh critica-gemini-2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh critica-gemini-2 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh critica-gemini-2 final 'test -z "$(git diff --name-only 62dd3cb..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/criticos\.sh|scripts/claude-arquitecto\.sh|tests/criticos\.bats|tests/critica-deepseek\.bats|tests/aislar\.bash|SKILL\.md)")"'`

## Fuera de alcance

- La suite completa de `tests/` (sin carga en el Xeon; la integración la corre quien instale).
- Instalar en `~/.config-claude` (lo hace el integrador tras la revisión, con aprobación de César).
- Cambiar los manejadores de cada crítico (ya revisados en el plan anterior).

PLAN_LISTO
