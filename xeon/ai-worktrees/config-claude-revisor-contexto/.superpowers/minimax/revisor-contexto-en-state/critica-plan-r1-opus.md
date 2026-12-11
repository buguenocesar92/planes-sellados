Revisé el plan contra el código. Tiene siete objeciones; la más seria es que la lista de herramientas prohibidas sigue dejando abiertas otras vías para lanzar agentes.

1. **La lista de prohibidas sigue incompleta: el mismo lavado de permisos puede pasar por otra herramienta.** Los revisores corren con `--permission-mode dontAsk` y una lista de herramientas prohibidas (`proveedores.sh:78-79`, `:116-117`, `:527-528`). `dontAsk` solo frena las herramientas que piden permiso. Las que no lo piden se ejecutan salvo que estén en `PROHIBIDO`. Por eso funcionó `SendMessage`, y lo mismo vale para otras:
   - `Workflow`, que lanza subagentes.
   - `Task`, el nombre antiguo de `Agent`.
   - `CronCreate`, `CronDelete`, `RemoteTrigger`, `ScheduleWakeup`, `PushNotification` y `TaskStop`.

   **Corrección:**
   - `export PROHIBIDO='Bash,Grep,WebFetch,WebSearch,Edit,Write,NotebookEdit,Agent,Task,Workflow,SendMessage,ListAgents,CronCreate,CronDelete,RemoteTrigger,ScheduleWakeup,PushNotification,TaskStop'`.
   - En ra1, recorrer `SendMessage ListAgents Agent Task Workflow RemoteTrigger CronCreate Bash Grep`.
   - Dejar en «Fuera de alcance», como posible endurecimiento futuro, una lista blanca con `--tools`. Antes hay que comprobar con `claude --help` que la CLI 2.1.318 trae esa opción; no lo verifiqué.

2. **Números de línea corridos en un paso.** `PROHIBIDO` está en `claude-arquitecto.sh:632`, no en `:631`; el comentario ocupa `:629-631`. Un implementador literal puede editar la línea equivocada.
   - **Corrección:** citar `:632` y `:629-631`, y localizar el cambio por contenido: «la línea `export PROHIBIDO=`».
   - Además, el comentario propuesto dice que «un subagente no hereda estas prohibiciones», y eso no está verificado. Reemplazarlo por «un subagente podría correr con otras herramientas».

3. **El texto nuevo de `ROL_REVISOR` dice algo falso sobre dónde están los archivos.** Pone `verificacion.txt` como si estuviera «en el estado», pero vive en `$WORK` (`claude-arquitecto.sh:1144`, `:1242`). En `$STATE` está `verificacion-recortada.txt` (`:1232`). Además omite `plan.md` y la revisión anterior.
   - **Corrección (texto literal):** `No pidas comandos ni datos a otras sesiones ni a otros agentes: todo lo que necesitas está en el repo, en el estado (plan.md, diff.patch, log.txt, archivos.txt, cambiados.txt, status.txt, verificacion-recortada.txt, revisiones anteriores) y en verificacion.txt del directorio de trabajo. Si te falta un dato para decidir, decláralo como un ítem de CAMBIOS que diga qué falta.`
   - ra3 sigue encontrando sus dos fragmentos con `grep -qF`.

4. **ra4 no puede fallar nunca, así que no protege nada.**
   - El plan admite que pasa en rojo y en verde, y repite el test de `claude-arquitecto.bats:266`, que ya corre `revisar` completo y cubrirá el nuevo `status`.
   - Según el comentario de `:633`, `core.fsmonitor` ya va anulado por un `export` global. Entonces un `git -C "$REPO" status` directo, sin `git_seguro`, tampoco dispararía la marca, y ra4 no detectaría el error que dice vigilar.
   - «Igual que el test que ya existe» tampoco es un test escrito completo.
   - **Corrección:** quitar ra4, o reescribirlo completo de modo que falle en rojo:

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

   - En la verificación roja, el filtro pasa a `^ra[1234]:` y se agrega `&& grep -q "^not ok 4 ra4:"`. Se elimina la línea «Guarda».

5. **`git status` escribe en `.git/index`, y la revisión debería ser de solo lectura.** `git status` refresca el índice y toma `index.lock` de forma oportunista. En un repo compartido con el constructor u otras sesiones, eso puede chocar («index.lock exists») o tocar el índice ajeno.
   - **Corrección:** `git_seguro --no-optional-locks status --porcelain=v1 --untracked-files=all > "$STATE/status.txt"`.
   - Es una opción global de git, y `git_seguro` la acepta delante del subcomando porque pasa `"$@"` después de los `-c` (`:652`).
   - Hay que nombrarla en el texto de la Tarea 2, paso 2, para que no se omita.

6. **Algunas verificaciones de la Tarea 2 no dicen qué salida se espera**, y `ROL_ARQUITECTO` (`:672`) exige indicarla.
   - Bats: `ok` en ra1–ra4, salida 0.
   - `shellcheck -x`: el repo puede arrastrar avisos previos. Indicar «sin avisos nuevos respecto de main» y el comando para compararlo: `shellcheck -x <archivos> > /tmp/sc-new; git stash`-free, es decir, correrlo sobre `git show main:<archivo>` en un temporal.
   - Suite completa: 0 `not ok`.
   - Sin esto, el revisor no puede contrastar `verificacion.txt` con nada.

7. **(Menor) Nada prueba la ruta del revisor MiniMax meticuloso** (`proveedores.sh:523-528`, `claude-switch minimax`), que es justamente la de las sesiones MiniMax del diagnóstico. ra1 solo prueba `ARQUITECTO_CADENA=claude` (`claude-arquitecto.bats:42`).
   - **Corrección:** agregar en `respaldo.bats`, o donde ya se simule `claude-switch`, una aserción de pertenencia de `SendMessage` y `Agent` en `--disallowedTools` para esa ruta. Si no, dejarlo explícito en «Fuera de alcance» como riesgo aceptado.

El plan acierta en esto:
- `:1130-1135` y `:686` son correctos.
- El comentario de `minimax-construye.sh:17` efectivamente contradice `_armar_prompt_brief` (`contexto/prompt-brief.sh:24-25` anexa el brief, no lo antepone).
- `SKILL.md:45` tiene el párrafo de **Secretos** que el plan cita.
- Los tests existentes comprueban `--disallowedTools` por pertenencia, no por igualdad (`claude-arquitecto.bats:78`), así que ampliar la lista no los rompe.

Lo que no alcancé a revisar: no tuve shell para buscar en todos los scripts y tests. No comprobé si otro test compara el texto de `ROL_REVISOR`, la lista exacta de prohibidas o el contenido completo del directorio de estado, ni dónde está el `export` que anula `core.fsmonitor`. Conviene confirmarlo con `rg` antes de sellar.

CRITICA: OBJECIONES
