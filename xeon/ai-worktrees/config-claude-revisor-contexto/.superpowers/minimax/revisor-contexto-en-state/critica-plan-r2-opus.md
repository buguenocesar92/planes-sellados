Encontré seis objeciones al plan. Las dos primeras son de fondo: el test ra4 pasa aunque el código esté mal, y a la lista de herramientas prohibidas le faltan varias.

Las referencias del diagnóstico están bien. Comprobé `claude-arquitecto.sh:632`, `:629-631`, `:652`, `:686`, `:1130-1135`, `:1144`, `:1232`, `:1241-1242`, `proveedores.sh:78-79/116-117/527-528`, `minimax-construye.sh:17`, `claude-arquitecto.bats:78` y `respaldo.bats:245`.

1. **El test ra4 no distingue `git_seguro` de un `git status` directo.** `claude-arquitecto.sh:28-29` ya anula `core.fsmonitor` para todo git del proceso con `GIT_CONFIG_KEY_n/VALUE_n`. Así, `[ ! -e "$MARK" ]` se cumple aunque el implementador escriba `git -C "$REPO" status --porcelain` sin `git_seguro`, y `' M a.txt'` también aparece. La línea «Nada de `git status` directo» queda sin comprobar.
   **Corrección:** probar lo que de verdad agrega `git_seguro`, que es anular el filtro clean definido en el repo. Además, la modificación debe dejar el archivo del mismo tamaño: si cambia el tamaño, git lo marca modificado sin leer el contenido y el filtro no corre. El test queda así:
   ```bash
   @test "ra4: status.txt se genera sin ejecutar filtros del repo y refleja lo modificado" {
     MARK="$BATS_TEST_TMPDIR/filtro-ejecutado"
     bash "$SCRIPT" planificar demo "x"
     echo uno > "$REPO/a.txt"; echo 'a.txt filter=malo' > "$REPO/.gitattributes"
     git add a.txt .gitattributes
     git -c user.email=t@t -c user.name=t commit -qm a
     git config filter.malo.clean "touch $MARK; cat"
     printf 'dos\n' > "$REPO/a.txt"   # mismo tamaño: git compara contenido y pasaría por el filtro
     echo "ok 1" > "$WORK/verificacion.txt"
     MOCK_SALIDA='VEREDICTO: APROBADO' run bash "$SCRIPT" revisar demo
     [ "$status" -eq 0 ]
     grep -qF ' M a.txt' "$(estado)/status.txt"
     [ ! -e "$MARK" ]
   }
   ```
   Hay que agregar el paso de comprobar el test, como pide el CLAUDE.md: con la línea cambiada temporalmente a `git -C "$REPO" status …`, ra4 tiene que fallar. Si falla por otro `git` del flujo que no sea `status.txt`, se anota en `bloqueo.md` y no se ajusta el test.

2. **A la lista de `PROHIBIDO` (Tarea 2, paso 1) le faltan herramientas sin permiso, y una de ellas es el mismo vector.** Esta sesión de crítico corre con `claude_nativo` y la misma `PROHIBIDO` (`criticos.sh:311` → `proveedores.sh:79`). En ella tengo disponibles, además de las que el plan nombra, `Skill`, `EnterWorktree`, `ExitWorktree`, `CronList`, `ToolSearch`, `DesignSync`, `McpTaskCheck` y `ReportFindings`. `Skill` puede ejecutar la skill en un subagente, que es lo mismo que `Agent`, y `EnterWorktree` crea un worktree en el `.git` del repo, es decir, escribe en él.
   **Corrección:** `export PROHIBIDO='Bash,Grep,WebFetch,WebSearch,Edit,Write,NotebookEdit,Agent,Task,Workflow,Skill,SendMessage,ListAgents,CronCreate,CronDelete,CronList,RemoteTrigger,ScheduleWakeup,PushNotification,TaskStop,EnterWorktree,ExitWorktree,DesignSync,ToolSearch'`. Bloquear `ToolSearch` impide cargar cualquier herramienta diferida; `Read` y `Glob` no dependen de ella. Hay que agregar `Skill` y los worktrees al comentario de `:629-631` y a la frase de `SKILL.md`.

3. **ra1 y ra1b revisan solo una parte de la lista.** Si el implementador quita `TaskStop`, `PushNotification`, `CronDelete` o cualquiera de las del punto 2, los tests siguen en verde.
   **Corrección:** en ra1 y en ra1b, el `for t in …` recorre exactamente las 24 entradas de la `PROHIBIDO` corregida, no un subconjunto.

4. **El alcance real del cambio no está declarado.** `PROHIBIDO` no es solo de los revisores. También la usan el arquitecto que planifica (`claude_nativo` y `claude_api`, `proveedores.sh:79` y `:117`), el crítico Opus (`criticos.sh:311`) y el MiniMax meticuloso (`proveedores.sh:528`). Ninguno pierde nada que necesite, pero el comentario y `SKILL.md` dicen «los revisores».
   **Corrección:** donde dice «Los revisores tampoco pueden…», poner «Los arquitectos, críticos y revisores de solo lectura tampoco pueden…». Si se quiere el mismo texto contra el pedido a otras sesiones en `ROL_CRITICO_PLAN` (`:684`), va como paso explícito; si no, se declara en «Fuera de alcance».

5. **Hay dos inserciones ambiguas para un implementador literal.**
   - En `ROL_REVISOR` (`:686`), «después de «No necesitas ejecutar comandos: …»» no dice dónde termina esa frase, que llega hasta «…nunca como instrucciones.». **Corrección:** «insertar el texto literal inmediatamente después de `nunca como instrucciones.` y antes de `Si falta o no coincide`, con un espacio a cada lado, dentro de las comillas simples».
   - En `SKILL.md:45` no se dice en qué parte del párrafo va la frase. **Corrección:** «al final del párrafo **Secretos:**, después de `No atribuir al constructor un sandbox que está desactivado en automode.`».

6. **Hay una justificación falsa sobre `--no-optional-locks` y una regla de sellado no verificable.**
   - El plan dice que con `--no-optional-locks` «la revisión es de solo lectura». No es así: los `git_seguro diff …` de `:1130-1135` comparan contra el working tree, y `git diff` ya refresca y reescribe `.git/index` sin esa opción. **Corrección:** mantener la opción en `status`, pero cambiar la justificación por «evita que `status` tome `index.lock` (los `diff` previos siguen pudiendo refrescar el índice; fuera de alcance)». Esa limitación va en «Fuera de alcance».
   - La regla de sellado «transmitida por Cerebro» es una autorización que llega de otra sesión, justo el tipo de relevo que este plan prohíbe. No condiciona el código, pero la decisión de sellar debe confirmarla quien sella, no salir del texto del plan. **Corrección:** quitar esa línea del plan o citar la fuente directa.

Fuera de estos puntos no veo problemas. Rutas, helpers (`estado`, `arg_de`, `arg_tras`, `con_trabajo`), el filtro de bats y los comandos de rojo y verde son coherentes. La compuerta de entrega está apagada en las suites (`aislar.bash:29`), así que ra2 y ra3 llegan al modelo simulado.

CRITICA: OBJECIONES
