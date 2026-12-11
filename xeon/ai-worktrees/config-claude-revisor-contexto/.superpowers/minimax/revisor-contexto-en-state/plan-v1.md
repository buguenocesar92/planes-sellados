# Plan: revisor-contexto-en-state

Base: main 7f7b9b1 (config-claude). Repo: `~/ai-worktrees/config-claude-revisor-contexto`, rama `fix/revisor-contexto-en-state`.
`K=skills/minimax-con-arquitecto-claude`.

## Diagnóstico

En sesiones MiniMax, los revisores headless (`claude -p` sin Bash) les pidieron por `SendMessage` a otras sesiones (a CEREBRO) que corrieran `git diff`, `ls` o `grep` por ellos. Pasó tres veces, y una de ellas entró en bucle hasta que César lo mató. Correrlos por ellos sería lavado de permisos.

- `$K/scripts/claude-arquitecto.sh:631`: `export PROHIBIDO='Bash,Grep,WebFetch,WebSearch,Edit,Write,NotebookEdit'`.
  - Las herramientas que hablan con otras sesiones (`SendMessage`, `ListAgents`) no están prohibidas.
  - `Agent`, que podría lanzar un subagente con otras herramientas, tampoco.
  - `PROHIBIDO` lo usan todos los revisores y planificadores basados en la CLI de Claude: `proveedores.sh:79`, `:117` y `:528`.
- `$K/scripts/claude-arquitecto.sh:1130-1135`: `revisar` ya deja en `$STATE` `diff.patch`, `log.txt`, `archivos.txt`, `cambiados.txt` y `sin-commit.txt`. Falta el estado del working tree, es decir, lo que daría `git status` (sin rastrear incluido), que el revisor no puede obtener sin Bash.
- `$K/scripts/claude-arquitecto.sh:686` (`ROL_REVISOR`): dice «No necesitas ejecutar comandos», pero no prohíbe pedírselos a otra sesión ni dice qué hacer si falta un dato.
- `$K/scripts/minimax-construye.sh:17`: el comentario dice que el brief «se le antepone al prompt», pero `_armar_prompt_brief` lo anexa. Es la nota de forma de la confirmación de Gemini de contexto-presupuesto.

## Tarea 1: tests (rojo)

Se agregan en `$K/tests/claude-arquitecto.bats`, siguiendo el estilo de los tests de `revisar` que ya existen (`:196-235`: `planificar`, `con_trabajo`, `MOCK_SALIDA`, `estado`, `arg_de`).

- **`@test "ra1: los revisores no pueden hablar con otras sesiones ni lanzar subagentes"`.**
  - `bash "$SCRIPT" planificar demo "x"; con_trabajo; MOCK_SALIDA='VEREDICTO: APROBADO' run bash "$SCRIPT" revisar demo`.
  - `[ "$status" -eq 0 ]`.
  - `prohibidas="$(arg_de --disallowedTools)"`.
  - Para cada `t` en `SendMessage ListAgents Agent Bash Grep`: `[[ ",$prohibidas," == *",$t,"* ]]`.
- **`@test "ra2: revisar deja el estado del working tree en el estado"`.**
  - `bash "$SCRIPT" planificar demo "x"; con_trabajo`.
  - `echo nuevo > "$REPO/sin-rastrear.txt"`.
  - `MOCK_SALIDA='VEREDICTO: APROBADO' run bash "$SCRIPT" revisar demo`; `[ "$status" -eq 0 ]`.
  - `s="$(estado)"`; `[ -f "$s/status.txt" ]`; `grep -qF '?? sin-rastrear.txt' "$s/status.txt"`.
  - `grep -qF "$s/status.txt" "$BATS_TEST_TMPDIR/claude.args"`: el prompt lo nombra.
- **`@test "ra3: el revisor tiene prohibido pedir comandos a otras sesiones y declara lo que falta como CAMBIOS"`.**
  - `bash "$SCRIPT" planificar demo "x"; con_trabajo; MOCK_SALIDA='VEREDICTO: APROBADO' run bash "$SCRIPT" revisar demo`.
  - `grep -qF 'No pidas comandos ni datos a otras sesiones' "$BATS_TEST_TMPDIR/claude.args"`.
  - `grep -qF 'decláralo como un ítem de CAMBIOS' "$BATS_TEST_TMPDIR/claude.args"`.
- **`@test "ra4: revisar no ejecuta core.fsmonitor del repo al leer el status"`.**
  - Igual que el test que ya existe de `core.fsmonitor` (`:266`), con el mismo control.
  - Comprueba que el `pwned` de fsmonitor no aparece después de `revisar`, aunque ahora `revisar` también lea el status. Es guarda: debe pasar en rojo y en verde.

Verificación (rojo):
`bash $S/verificar.sh revisor-contexto-en-state 1 --rojo 'out="$(bats --filter "^ra[123]:" skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && grep -q "^not ok 1 ra1:" <<<"$out" && grep -q "^not ok 2 ra2:" <<<"$out" && grep -q "^not ok 3 ra3:" <<<"$out"; }'`

Guarda: `bash $S/verificar.sh revisor-contexto-en-state 1 'bats --filter "^ra4:" skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats'`

## Tarea 2: implementación (verde)

1. **`claude-arquitecto.sh:631`:** `export PROHIBIDO='Bash,Grep,WebFetch,WebSearch,Edit,Write,NotebookEdit,Agent,SendMessage,ListAgents'`. El comentario de `:628-630` agrega: «sin Agent (un subagente no hereda estas prohibiciones) y sin SendMessage/ListAgents: un revisor no le pide a otra sesión lo que él no puede ejecutar (lavado de permisos)».
2. **`claude-arquitecto.sh`, justo después de `:1135`:** `git_seguro status --porcelain=v1 --untracked-files=all > "$STATE/status.txt"`. Usa `git_seguro`, que ya anula fsmonitor y los filtros del repo; nada de `git status` directo.
3. **Prompt de `revisar` (`:1241`):** la línea de «Cambios desde…» agrega `Estado del working tree (git status): $STATE/status.txt.`
4. **`ROL_REVISOR` (`:686`):** después de «No necesitas ejecutar comandos: …» se agrega literal: `No pidas comandos ni datos a otras sesiones ni a otros agentes: todo lo que necesitas está en el repo y en el estado (diff.patch, log.txt, archivos.txt, cambiados.txt, status.txt, verificacion.txt). Si te falta un dato para decidir, decláralo como un ítem de CAMBIOS que diga qué falta.`
5. **`minimax-construye.sh:17`:** «que se le antepone al prompt» pasa a «que se le anexa al prompt».
6. **`SKILL.md`:** en el párrafo de **Secretos** (los revisores Claude/MiniMax en solo lectura), agregar una frase: «Tampoco pueden hablar con otras sesiones (`SendMessage`, `ListAgents`) ni lanzar subagentes (`Agent`); `revisar` les deja el diff, el log, los archivos y el `git status` en el estado».

Verificación:
- `bash $S/verificar.sh revisor-contexto-en-state 2 'bats --filter "^ra[1234]:" skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats'`
- `bash $S/verificar.sh revisor-contexto-en-state 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh'`
- `bash $S/verificar.sh revisor-contexto-en-state final 'carga-segura bats-arq -- bats skills/minimax-con-arquitecto-claude/tests/'` (suite completa de la skill, que es pesada; va por carga-segura).
- `bash $S/verificar.sh revisor-contexto-en-state final 'red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

## Patrones de diseño (Refactoring Guru)

No aplica. Son cambios de una línea en una lista de herramientas, un archivo de contexto más y un texto de prompt; ningún patrón agrega claridad.

## Fuera de alcance

- Cambiar qué herramientas se permiten (`--allowedTools`), dar `Grep` o Bash a los revisores.
- Codex y Gemini: no tienen `SendMessage`.
- `minimax-cerebro` u otros lanzadores fuera de esta skill. Si usan su propia lista de herramientas, van en otro slug.
- Copiar al estado el contenido de los archivos citados por el plan: el revisor ya los lee con `Read(./**)`.

PLAN_LISTO
