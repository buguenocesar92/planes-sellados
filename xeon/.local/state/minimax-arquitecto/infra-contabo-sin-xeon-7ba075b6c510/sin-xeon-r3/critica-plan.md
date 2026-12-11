# Crítica de `sin-xeon-r3/plan.md`

Revisé el plan contra los scripts de la skill (`claude-arquitecto.sh`, `comprobar-entrega.sh`, `verificar.sh`, `ci-github.sh`), contra `~/bin/carga-segura` y contra el repo. El worktree está sobre la base `bec4ed05`, como el plan avisa, así que no pude leer `1a7e9b34` directamente: no comprobé el conteo de 5 tests de `ci-sin-xeon.bats` ni de `runners-ci.bats`.

**Lo que sí se sostiene:**
- Las banderas de `ci-github.sh` (`--repo/--sha/--intervalo/--timeout`, `ci-github.sh:18-45`) existen.
- Las reglas de la compuerta coinciden con lo que dice el plan: los escáneres se detectan por nombre en el comando (`comprobar-entrega.sh:131-132`) y cada tarea necesita su bloque verde (`:160-167`). El espejo se escribe en el mismo `$STATE` (`verificar.sh:118-119`).
- El encabezado `# Revisión N — compuertas mecánicas` es literal (`claude-arquitecto.sh:1161`).
- `.yamllint` ignora `.ansible/` y `.superpowers/` (`.yamllint:10-14`), así que el paso final 2 no se ensucia con la caché.
- `ci-tests-reales.bats` tiene 5 `@test` en la base (`:9,20,33,69,88`) y el diff no lo toca.
- Con la cadena solo `claude`, un APROBADO sale 0 también en zona sensible (`claude-arquitecto.sh:1306`). La salida 4 no puede ocurrir.

## Objeciones

1. **Una salida 2 del modelo reescribe este plan sola, en contra de lo que dice el plan.** Cuando el modelo responde `VEREDICTO: CAMBIOS`, `revisar` llama a `hacer_replan` porque `ARQ_REPLAN_AUTO` vale 1 por defecto (`claude-arquitecto.sh:1337-1341`). Esa función copia un plan nuevo encima de `$STATE/plan.md` y de `$WORK/plan.md` (`:1016-1018`). El plan dice lo contrario: con una salida 2 «se escribe un r4 y no se edita nada aquí» (líneas 51-52, 171 y 177).
   **Corrección:** cambiar la línea 163 por
   `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=claude bash "$S/claude-arquitecto.sh" revisar sin-xeon-r3`
   y añadir: «sin re-plan automático; una salida 2 del modelo deja el plan sellado intacto».

2. **El código 8 del paso 8 nunca se produce, así que esa instrucción no sirve.** Con `--json`, `gh pr checks` escribe el JSON y termina sin pasar por la lógica de pendiente o fallo. No es 100 % seguro porque no lo corrí, pero según el código de gh que recuerdo, el resultado lo decide `jq -e`. Además, `verificar.sh` corre el comando con `bash -c` sin `pipefail` (`verificar.sh:175`), así que el código de la tubería es el de `jq`. Un check pendiente da 1, no 8. Con la regla de las líneas 158-159, quien ejecuta trataría ese 1 como un rechazo y pararía.
   **Corrección:** reescribir las líneas 158-159 así: «Si el paso 8 sale distinto de 0, leer el JSON del bloque. Si algún `bucket` es `pending`, repetir los pasos 7 y 8 con la misma cadena exacta, una sola vez. Si es `fail` o `cancel`, o si vuelve a salir pendiente, parar y escribir `bloqueo.md`». Opcionalmente, anteponer al paso 8 `gh pr checks 94 -R Hefesto-spa/infra-contabo --json name,bucket;` para que el JSON quede en la evidencia.

3. **No se dice dónde va `bloqueo.md`, ni que bloquea `revisar`.** Las líneas 102-103, 111 y 152 mandan escribir `bloqueo.md` sin ruta. `revisar` solo lo mira en `$WORK` y, si existe, sale con 1 (`claude-arquitecto.sh:1132-1135`). Un `bloqueo.md` en otra ruta no frena nada. Uno en la ruta correcta deja bloqueado el slug y obliga a un r4.
   **Corrección:** fijar la ruta `/home/cesar/ai-worktrees/infra-contabo-sin-xeon/.superpowers/minimax/sin-xeon-r3/bloqueo.md` y añadir: «escribir `bloqueo.md` termina el carril: no correr `revisar`; reportar y, si hace falta, un r4».

4. **La salida 6 no tiene límite.** «Esperar el enfriamiento y repetir el mismo comando, o reportar» (línea 172) deja la elección a quien ejecuta, y quien ejecuta no tiene criterio propio. Puede quedarse en un bucle.
   **Corrección:** «Salida 6: esperar `ARQ_ENFRIAMIENTO_MIN`, que por defecto son 30 minutos (`claude-arquitecto.sh:63`), y repetir el comando una sola vez. Si vuelve a salir 6, parar y reportar con la salida de `claude-arquitecto.sh estado sin-xeon-r3`».

5. **La revisión queda dentro de la misma casa y el plan no cita la orden que lo permite.** El diff lo escribió Claude Sonnet, y la primera ronda la revisa Claude Opus (`usar_opus=1`, `claude-arquitecto.sh:1220-1221,1240`). No interviene ninguna otra casa. Eso contradice la regla global: el code review lo hace Copilot y, en zona sensible, otra casa confirma. Un workflow de CI cuenta como zona sensible. El plan se apoya en una «orden de César del 10-dic» que no tiene enlace ni cita, y yo no la puedo verificar.
   **Corrección:** citar en «Modo r3» dónde consta esa orden (mensaje o archivo). En el informe de cierre de la línea 166, añadir una línea explícita: «revisión solo de Claude, sin otra casa, por orden de César (fuente: …)». Así el merge a `main` no se decide creyendo que hubo una revisión externa.

CRITICA: OBJECIONES
