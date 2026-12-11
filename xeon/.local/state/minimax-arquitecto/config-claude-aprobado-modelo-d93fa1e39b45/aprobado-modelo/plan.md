# Plan aprobado-modelo: solo el modelo arquitecto vigente cierra un APROBADO de Claude como final

Worktree: `/home/cesar/ai-worktrees/config-claude-aprobado-modelo`, rama `feature/aprobado-modelo`, sacada de
`feature/compuerta-sin-detector` en `4a66d92` (se instala con el resto de la lista).

Hallazgo (dev-8a, 2-dic; pos-reglas-r3 05:54:31): cuando Opus no responde, el proveedor `claude` cae a Sonnet
(`proveedores.sh`, `_claude_modelos`) y su APROBADO cierra como definitivo. Lo mismo pasa en las rondas incrementales,
que por diseño revisa Sonnet. Un revisor que no es el arquitecto vigente no debería cerrar: su APROBADO queda
provisional y lo confirma el arquitecto.

## Datos de cliente: no

## Diagnóstico

- `skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh` (bloque `case "$PROVEEDOR"` del veredicto
  APROBADO, línea `claude|claude-api) desencolar; exit 0 ;;`): no mira qué modelo respondió.
- `scripts/proveedores.sh:40-45` (`_claude_modelos`): prueba `MODELO_CLAUDE` y, si difiere, `CLAUDE_REVISOR_MODEL`
  (por omisión `sonnet`). `proveedores.sh:782-784` y `:833-835` dejan el modelo que respondió en `MODELO_USADO`.
- `claude-arquitecto.sh:1160-1171`: rondas incrementales con `CLAUDE_REVISOR_MODEL` (Sonnet); `confirmar` y las rondas
  completas con `CLAUDE_ARQUITECTO_MODEL` (Opus).
- En modo `confirmar`, cualquier APROBADO libera la cola, aunque lo dé Sonnet por caída de Opus.

## Decisión

El arquitecto vigente es `${CLAUDE_ARQUITECTO_MODEL:-opus}`. Un APROBADO de `claude` o `claude-api` es final solo si
`MODELO_USADO` es ese modelo; si no, queda `APROBADO-PROVISIONAL`, se encola como `claude-<modelo>` (o
`claude-api-<modelo>`) y sale 4. En `confirmar`, un APROBADO de un modelo que no es el arquitecto vigente **no**
libera la cola (sale 4). No se cambia `_claude_modelos` ni el valor por omisión de `CLAUDE_REVISOR_MODEL`: la caída a
Sonnet sigue sirviendo para no quedarse sin revisión, solo que ya no cierra.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: una condición más en una rama existente.

## Reglas para el constructor

- Solo este worktree. Archivos: `skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh` (solo el bloque del
  veredicto APROBADO), `skills/minimax-con-arquitecto-claude/tests/respaldo.bats` (solo la línea 335 y los tests
  agregados al final, contenido exacto) y `skills/minimax-con-arquitecto-claude/SKILL.md` (un párrafo y la tabla de
  «Dos chats» si menciona que `claude` es definitivo).
- Si otro test existente de `respaldo.bats` falla **solo** por este cambio, no se toca: `bloqueo.md` con su nombre.
- **Prohibido:** correr `claude-arquitecto.sh revisar`, `confirmar`, `sellar` o `criticar`; `gh`; push; commitear algo
  bajo `.superpowers/`; editar `verificacion.txt` a mano o con `tee`/`>>`; docker; la suite completa de `tests/`; subir
  `CARGA_MAX_*`; `pkill -f`; `.env`; tocar `~/.config-claude` o sus hooks; inspeccionar procesos ajenos; correr
  verificaciones que este plan no pide. Si una verificación se corta, no se corre encima: `bloqueo.md` y se termina.
- Toda verificación con `bash $S/verificar.sh aprobado-modelo <N|final> [--rojo] '<comando exacto de este plan>'`.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.

## Tarea 1: APROBADO de un modelo que no es el arquitecto queda provisional

**Criterios de aceptación:**
1. En el veredicto APROBADO, modo `revisar`: para `claude|claude-api`, si `MODELO_USADO` ≠
   `${CLAUDE_ARQUITECTO_MODEL:-opus}`: `encolar "$PROVEEDOR-$MODELO_USADO"`, imprimir a stderr
   `APROBADO-PROVISIONAL ($PROVEEDOR $MODELO_USADO): no es el arquitecto vigente (${CLAUDE_ARQUITECTO_MODEL:-opus}); confirmar antes de push/merge: claude-arquitecto.sh confirmar $SLUG`
   y `exit 4`. Si es el arquitecto vigente: igual que hoy (`desencolar; exit 0`).
2. Modo `confirmar`: si `PROVEEDOR` es `claude|claude-api` y `MODELO_USADO` ≠ `${CLAUDE_ARQUITECTO_MODEL:-opus}`, no
   se desencola: stderr `CONFIRMACIÓN NO VÁLIDA ($PROVEEDOR $MODELO_USADO): solo confirma el arquitecto vigente` y
   `exit 4`. Los demás proveedores en `confirmar` (sesión MiniMax) no cambian.
3. `tests/respaldo.bats:335` (test «ronda 1: Opus revisa completo; ronda 2: Sonnet revisa solo lo nuevo…»): `[ "$status" -eq 0 ]` → `[ "$status" -eq 4 ]`.
4. Al final de `tests/respaldo.bats`, contenido exacto:

```bash
# ---------------------------------------------------------------- aprobado-modelo: solo el arquitecto vigente cierra

@test "am1: Opus sin cuota y Sonnet aprueba: APROBADO-PROVISIONAL en cola (claude-sonnet), sale 4" {
  sellar; con_trabajo
  sin_cuota claude 1; responder claude 2 'VEREDICTO: APROBADO'
  ARQUITECTO_CADENA=claude run bash "$ARQ" revisar demo
  [ "$status" -eq 4 ]
  [ "$(arg_tras claude 2 --model)" = sonnet ]
  [ "$(en_cola)" = claude-sonnet ]
  [[ "$output" == *"APROBADO-PROVISIONAL (claude sonnet)"* ]]
}

@test "am2: confirmar con Opus libera el APROBADO de Sonnet" {
  sellar; con_trabajo
  sin_cuota claude 1; responder claude 2 'VEREDICTO: APROBADO'
  ARQUITECTO_CADENA=claude bash "$ARQ" revisar demo >/dev/null 2>&1 || true
  [ "$(en_cola)" = claude-sonnet ]
  rm -f "$XDG_STATE_HOME/minimax-arquitecto/cuota/claude-opus"
  responder claude 3 'VEREDICTO: APROBADO'
  run bash "$ARQ" confirmar demo
  [ "$status" -eq 0 ]
  [ "$(arg_tras claude 3 --model)" = opus ]
  [ -z "$(en_cola)" ]
}

@test "am3: en confirmar, si Opus no responde y aprueba Sonnet, la cola no se libera (sale 4)" {
  sellar; con_trabajo
  sin_cuota claude 1; responder claude 2 'VEREDICTO: APROBADO'
  ARQUITECTO_CADENA=claude bash "$ARQ" revisar demo >/dev/null 2>&1 || true
  rm -f "$XDG_STATE_HOME/minimax-arquitecto/cuota/claude-opus"
  sin_cuota claude 3; responder claude 4 'VEREDICTO: APROBADO'
  run bash "$ARQ" confirmar demo
  [ "$status" -eq 4 ]
  [ "$(arg_tras claude 4 --model)" = sonnet ]
  [ "$(en_cola)" = claude-sonnet ]
  [[ "$output" == *"CONFIRMACIÓN NO VÁLIDA (claude sonnet)"* ]]
}

@test "am4: con Opus respondiendo, el APROBADO sigue siendo final" {
  sellar; con_trabajo
  responder claude 1 'VEREDICTO: APROBADO'
  ARQUITECTO_CADENA=claude run bash "$ARQ" revisar demo
  [ "$status" -eq 0 ]
  [ "$(arg_tras claude 1 --model)" = opus ]
  [ -z "$(en_cola)" ]
}

@test "am5: si el arquitecto vigente es Sonnet (CLAUDE_ARQUITECTO_MODEL=sonnet), su APROBADO es final" {
  sellar; con_trabajo
  responder claude 1 'VEREDICTO: APROBADO'
  CLAUDE_ARQUITECTO_MODEL=sonnet ARQUITECTO_CADENA=claude run bash "$ARQ" revisar demo
  [ "$status" -eq 0 ]
  [ "$(arg_tras claude 1 --model)" = sonnet ]
  [ -z "$(en_cola)" ]
}
```

**Verificación:**
- Rojo: `bash $S/verificar.sh aprobado-modelo 1 --rojo 'bats -f "^am[0-9]" skills/minimax-con-arquitecto-claude/tests/respaldo.bats'` ≠ 0
  (tests commiteados antes del código).
- Verde: `bash $S/verificar.sh aprobado-modelo 1 'bats skills/minimax-con-arquitecto-claude/tests/respaldo.bats && shellcheck -S warning skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh'` sale 0.

## Tarea 2: SKILL.md

Un párrafo (y la tabla de «Dos chats», si dice que `claude` es definitivo sin matiz): el APROBADO de Claude es
definitivo solo si lo dio el modelo arquitecto vigente (`CLAUDE_ARQUITECTO_MODEL`, por omisión Opus); el de Sonnet
(caída por cuota o ronda incremental) queda `APROBADO-PROVISIONAL` y lo confirma el arquitecto con `confirmar`, donde un
APROBADO de Sonnet no libera la cola.

**Verificación:**
- Verde: `bash $S/verificar.sh aprobado-modelo 2 'grep -qF "arquitecto vigente" skills/minimax-con-arquitecto-claude/SKILL.md && bats skills/minimax-con-arquitecto-claude/tests/documentacion-patrones.bats'` sale 0.

## Sin universal-pattern-detector: el diff es solo bash, bats y Markdown; el detector analiza 0 archivos aquí

## Verificación final

- `bash $S/verificar.sh aprobado-modelo final 'red-team-fuzzer .'`
- `bash $S/verificar.sh aprobado-modelo final 'test -z "$(git diff --name-only 4a66d92..HEAD | grep -vxE "skills/minimax-con-arquitecto-claude/(scripts/claude-arquitecto\.sh|tests/respaldo\.bats|SKILL\.md)")"'`

## Fuera de alcance

- Cambiar `_claude_modelos` o el valor por omisión de `CLAUDE_REVISOR_MODEL`.
- `universal-pattern-detector` (declarado arriba; la compuerta instalada aún no lo conoce: lo resuelve el arquitecto).
- Reconfirmar aprobaciones pasadas de Sonnet (las coordina dev-8a).
- Instalar en `~/.config-claude` (Brain, con aprobación de César).

PLAN_LISTO
