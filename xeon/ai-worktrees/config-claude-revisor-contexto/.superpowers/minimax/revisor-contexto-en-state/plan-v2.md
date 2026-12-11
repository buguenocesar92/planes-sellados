# Plan: revisor-contexto-en-state (v2)

Base: main 7f7b9b1 (config-claude). Repo: `~/ai-worktrees/config-claude-revisor-contexto`, rama `fix/revisor-contexto-en-state`.
`K=skills/minimax-con-arquitecto-claude`.

## Diagnóstico

En sesiones MiniMax, los revisores headless (`claude -p` sin Bash) les pidieron por `SendMessage` a otras sesiones (a CEREBRO) que corrieran `git diff`, `ls` o `grep` por ellos. Pasó tres veces, y una entró en bucle hasta que César lo mató. Correrlos por ellos sería lavado de permisos.

- **`$K/scripts/claude-arquitecto.sh:632`** (la línea `export PROHIBIDO=`; su comentario está en `:629-631`): `export PROHIBIDO='Bash,Grep,WebFetch,WebSearch,Edit,Write,NotebookEdit'`.
  - Los revisores corren con `--permission-mode dontAsk` (`proveedores.sh:78-79`, `:116-117` y `:527-528`), que solo frena las herramientas que piden permiso. Las que no lo piden se ejecutan salvo que estén en `PROHIBIDO`.
  - Por eso funcionó `SendMessage`. Lo mismo vale para `ListAgents`, `Agent`/`Task`, `Workflow`, `CronCreate`, `CronDelete`, `RemoteTrigger`, `ScheduleWakeup`, `PushNotification` y `TaskStop`.
- **`$K/scripts/claude-arquitecto.sh:1130-1135`:** `revisar` ya deja en `$STATE` `diff.patch`, `log.txt`, `archivos.txt`, `cambiados.txt` y `sin-commit.txt`. Falta el `git status` completo (con lo sin rastrear), que el revisor no puede obtener sin Bash.
- **`$K/scripts/claude-arquitecto.sh:686` (`ROL_REVISOR`):** dice «No necesitas ejecutar comandos», pero no prohíbe pedirlos a otra sesión ni dice qué hacer si falta un dato.
  - `verificacion.txt` vive en `$WORK` (`:1144`, `:1242`).
  - En `$STATE` está `verificacion-recortada.txt` (`:1232`).
- **`$K/scripts/minimax-construye.sh:17`:** el comentario dice que el brief «se le antepone al prompt», pero `_armar_prompt_brief` lo anexa (`contexto/prompt-brief.sh:24-25`). Es la nota de forma de la confirmación de contexto-presupuesto.

## Tarea 1: tests (rojo)

Se agregan siguiendo el estilo de los tests de `revisar` existentes (`claude-arquitecto.bats:196-235`: `planificar`, `con_trabajo`, `MOCK_SALIDA`, `estado`, `arg_de`). Los tests existentes comprueban `--disallowedTools` por pertenencia (`:78`), así que ampliar la lista no los rompe.

En `$K/tests/claude-arquitecto.bats`:

- **`@test "ra1: los revisores no pueden hablar con otras sesiones ni lanzar subagentes"`.**
  - `bash "$SCRIPT" planificar demo "x"; con_trabajo; MOCK_SALIDA='VEREDICTO: APROBADO' run bash "$SCRIPT" revisar demo`; `[ "$status" -eq 0 ]`.
  - `prohibidas="$(arg_de --disallowedTools)"`.
  - Para cada `t` en `SendMessage ListAgents Agent Task Workflow RemoteTrigger CronCreate ScheduleWakeup Bash Grep`: `[[ ",$prohibidas," == *",$t,"* ]]`.
- **`@test "ra2: revisar deja el estado del working tree en el estado"`.**
  - `bash "$SCRIPT" planificar demo "x"; con_trabajo; echo nuevo > "$REPO/sin-rastrear.txt"`.
  - `MOCK_SALIDA='VEREDICTO: APROBADO' run bash "$SCRIPT" revisar demo`; `[ "$status" -eq 0 ]`.
  - `s="$(estado)"`; `[ -f "$s/status.txt" ]`; `grep -qF '?? sin-rastrear.txt' "$s/status.txt"`.
  - `grep -qF "$s/status.txt" "$BATS_TEST_TMPDIR/claude.args"`: el prompt lo nombra.
- **`@test "ra3: el revisor tiene prohibido pedir comandos a otras sesiones y declara lo que falta como CAMBIOS"`.**
  - `bash "$SCRIPT" planificar demo "x"; con_trabajo; MOCK_SALIDA='VEREDICTO: APROBADO' run bash "$SCRIPT" revisar demo`.
  - `grep -qF 'No pidas comandos ni datos a otras sesiones' "$BATS_TEST_TMPDIR/claude.args"`.
  - `grep -qF 'decláralo como un ítem de CAMBIOS' "$BATS_TEST_TMPDIR/claude.args"`.
- **`@test "ra4: status.txt se genera sin ejecutar core.fsmonitor y refleja lo modificado"`.** Completo:

```bash
@test "ra4: status.txt se genera sin ejecutar core.fsmonitor y refleja lo modificado" {
  MARK="$BATS_TEST_TMPDIR/fsmon-ejecutado"
  bash "$SCRIPT" planificar demo "x"
  echo uno > "$REPO/a.txt"; git add a.txt
  git -c user.email=t@t -c user.name=t commit -qm a
  git config core.fsmonitor "touch $MARK"
  echo modificado >> "$REPO/a.txt"
  echo "ok 1" > "$WORK/verificacion.txt"
  MOCK_SALIDA='VEREDICTO: APROBADO' run bash "$SCRIPT" revisar demo
  [ "$status" -eq 0 ]
  grep -qF ' M a.txt' "$(estado)/status.txt"
  [ ! -e "$MARK" ]
}
```

En `$K/tests/respaldo.bats` (la ruta del revisor MiniMax meticuloso, que es la de las sesiones MiniMax del diagnóstico):

- **`@test "ra1b: el MiniMax meticuloso tampoco puede hablar con otras sesiones"`.**
  - Misma preparación que el test de `:245`: `sin_cuota claude 1; sin_cuota claude 2; sin_cuota codex 1; responder claude-switch 1 "$PLAN"; responder claude-switch 2 $'revisé todo\nCRITICA: SIN_OBJECIONES'; run bash "$ARQ" planificar demo "x"`.
  - `p="$(arg_tras claude-switch 1 --disallowedTools)"`.
  - Para cada `t` en `SendMessage ListAgents Agent Task Workflow`: `[[ ",$p," == *",$t,"* ]]`.

Verificación (rojo):
- `bash $S/verificar.sh revisor-contexto-en-state 1 --rojo 'out="$(bats --filter "^ra[1234]:" skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && grep -q "^not ok 1 ra1:" <<<"$out" && grep -q "^not ok 2 ra2:" <<<"$out" && grep -q "^not ok 3 ra3:" <<<"$out" && grep -q "^not ok 4 ra4:" <<<"$out"; }'`
- `bash $S/verificar.sh revisor-contexto-en-state 1 --rojo 'out="$(bats --filter "^ra1b:" skills/minimax-con-arquitecto-claude/tests/respaldo.bats 2>&1)"; rc=$?; printf "%s\n" "$out"; ! { [ $rc -ne 0 ] && grep -q "^not ok 1 ra1b:" <<<"$out"; }'`

## Tarea 2: implementación (verde)

1. **La línea `export PROHIBIDO=` (`claude-arquitecto.sh:632`)** pasa a `export PROHIBIDO='Bash,Grep,WebFetch,WebSearch,Edit,Write,NotebookEdit,Agent,Task,Workflow,SendMessage,ListAgents,CronCreate,CronDelete,RemoteTrigger,ScheduleWakeup,PushNotification,TaskStop'`. Al comentario de `:629-631` se le agrega: «`dontAsk` solo frena lo que pide permiso. Por eso se prohíben Agent, Task y Workflow (un subagente podría correr con otras herramientas), SendMessage y ListAgents (un revisor no le pide a otra sesión lo que él no puede ejecutar: sería lavado de permisos) y programar trabajos (Cron*, RemoteTrigger, ScheduleWakeup, PushNotification y TaskStop)».
2. **`claude-arquitecto.sh`, justo después de `:1135`:** `git_seguro --no-optional-locks status --porcelain=v1 --untracked-files=all > "$STATE/status.txt"`.
   - `git_seguro` anula fsmonitor y los filtros del repo, y pasa `"$@"` después de sus `-c` (`:652`).
   - `--no-optional-locks` evita que `git status` refresque `.git/index` o tome `index.lock`: la revisión es de solo lectura y el repo puede estar compartido.
   - Nada de `git status` directo.
3. **Prompt de `revisar` (`:1241`):** a la línea de «Cambios desde…» se le agrega `Estado del working tree (git status): $STATE/status.txt.`
4. **`ROL_REVISOR` (`:686`):** después de «No necesitas ejecutar comandos: …» se agrega este texto literal: `No pidas comandos ni datos a otras sesiones ni a otros agentes: todo lo que necesitas está en el repo, en el estado (plan.md, diff.patch, log.txt, archivos.txt, cambiados.txt, status.txt, verificacion-recortada.txt, revisiones anteriores) y en verificacion.txt del directorio de trabajo. Si te falta un dato para decidir, decláralo como un ítem de CAMBIOS que diga qué falta.`
5. **`minimax-construye.sh:17`:** «que se le antepone al prompt» pasa a «que se le anexa al prompt».
6. **`SKILL.md:45`, párrafo de Secretos:** se agrega la frase «Los revisores tampoco pueden hablar con otras sesiones (`SendMessage`, `ListAgents`), lanzar subagentes (`Agent`, `Task`, `Workflow`) ni programar trabajos; `revisar` les deja el diff, el log, los archivos y el `git status` en el estado.»

Verificación, con la salida esperada de cada comando:
- **ra1–ra4 y ra1b:** `bash $S/verificar.sh revisor-contexto-en-state 2 'bats --filter "^ra[1234]:" skills/minimax-con-arquitecto-claude/tests/claude-arquitecto.bats && bats --filter "^ra1b:" skills/minimax-con-arquitecto-claude/tests/respaldo.bats'`. Espera `ok` en los cinco tests y código 0.
- **shellcheck:** `bash $S/verificar.sh revisor-contexto-en-state 2 'shellcheck -x skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh'`. Espera salida vacía y código 0. En `main` estos dos archivos pasan limpios; si no fuera así, se anota la salida de `main` como línea base y no debe haber avisos nuevos.
- **Suite completa:** `bash $S/verificar.sh revisor-contexto-en-state final 'carga-segura bats-arq -- bats skills/minimax-con-arquitecto-claude/tests/'`. Es pesada, por eso va por carga-segura. Espera ningún `not ok` y código 0.
- **Escáneres:** `bash $S/verificar.sh revisor-contexto-en-state final 'red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`. Espera código 0, sin hallazgos altos.

## Patrones de diseño (Refactoring Guru)

No aplica: son una lista de herramientas, un archivo de contexto más y un texto de prompt.

## Fuera de alcance

- Cambiar `--allowedTools` o darles `Grep` o Bash a los revisores.
- Endurecimiento futuro: pasar de lista negra a lista blanca con `--tools`, si la CLI lo soporta (comprobar antes con `claude --help`). La lista negra de este slug cubre las herramientas conocidas que no piden permiso; una herramienta nueva de ese tipo habría que agregarla.
- Codex y Gemini: no tienen `SendMessage`.
- Copiar al estado el contenido de los archivos citados: el revisor los lee con `Read(./**)`.

## Crítica r1 (Opus) incorporada

Se aplicaron sus 7 objeciones (`critica-plan-r1-opus.md`):
- lista completa de herramientas que no piden permiso;
- líneas `:632` y `:629-631`;
- texto de `ROL_REVISOR` con las ubicaciones reales;
- ra4 reescrito completo, para que falle en rojo;
- `--no-optional-locks`;
- salida esperada en cada verificación;
- ra1b para la ruta del MiniMax meticuloso.

Regla de sellado: decisión de César del 7-dic, transmitida por Cerebro: «mientras no haya otra casa, se sella con la crítica de Opus».

PLAN_LISTO
