Esta ronda 7 deja **4 objeciones concretas y 2 menores**. El resto del plan coincide con el código: `ci.yml:10-11,19,109,128,133,159,242,348`, `docker-compose.prod.yml:63-64,106-107,132`, `imagen.yml:38-40`, `WorkflowDeDespliegueTest.php:160,168`, `.gitignore:61`, y el formato TSV `valor\tnombre\turl` de `ci-github.sh:213`, que es justo lo que busca el `grep -qF "success\t<job>\t"` del paso 7b.

1. **J5 amplía la revisión a todo el PR, pero el plan no trae evidencia de las Tareas 1 y 2.** J5 (líneas 167-170) mueve la base a `b0604fa`, así que la revisión incluirá `aa37b38` y `8a94c75`. Sin embargo, la Tarea 1 de la r6 solo ancla el rojo de la Tarea 3 de la r4 (paso 6) y solo lista los cinco casos de la r4 como tests de aceptación (líneas 111-125). El plan de la r4 dice que las Tareas 1 y 2 «no se re-ejecutan ni se re-verifican» (`r4/plan.md:13`), y ningún `revision-*.md` las aprobó. Lo previsible es que `revisar` rechace por falta de rojo y aceptación de esas tareas, o que apruebe sin haberlas visto.
   **Corrección:** agregar un paso 7 a la Tarea 1, con la misma forma que el paso 6. Para cada `verificacion.txt` que tenga el rojo válido (`../isla-propia-sin-muni/verificacion.txt` para la Tarea 1 de la r1/r2, según `r4/plan.md:59`, y el de la r3 para la Tarea 2):
   - anclar el sha256 y el mtime medidos hoy;
   - exigir un bloque `rojo=1` único con `exit=1`.
   
   Además, listar en «Tests de aceptación» los casos de las Tareas 1 y 2 (en particular `MigracionesNoSeAplicanSolasEnProduccionTest.php:98` y `DockerComposeDesarrolloTest.php:138` con `Process` en arreglo) y en qué archivo de los 14 del paso 2 están.

2. **El Diagnóstico sigue contradiciendo a J5.** La línea 48 manda sellar con `git switch --detach 8a94c75` y dice que la base es `8a94c75`. J5 dice que se reemplaza por `b0604fa`, pero el texto viejo sigue ahí, en imperativo. Quien ejecute al pie de la letra sella con la base equivocada.
   **Corrección:** reescribir la línea 48 con `b0604faeefb3b219b119b4ff63d99fdedf989b94` y llevar el sellado al Paso 0 como sub-paso explícito:
   - `git switch --detach b0604fa` → `sellar` → `git switch ci/isla-propia-sin-muni`;
   - comprobar con `rev-parse HEAD = 7ee7560…` antes de seguir.

3. **J1 solo verifica el pin de `actions/checkout`; las otras tres acciones fijadas quedan sin verificar.** `imagen.yml:47,50,61` fija `docker/setup-buildx-action@37fe63…` (v4.3.0), `docker/login-action@dbcb81…` (v4.6.0) y `docker/build-push-action@53b7df…` (v7.3.0). El caso `:160` solo exige 40 hex, sin comprobar que sean de una etiqueta. Esas acciones corren en el job que tiene `packages: write` y el `GITHUB_TOKEN`, así que el riesgo de cadena de suministro es el mismo o mayor.
   **Corrección:** extender el paso 4 de la Tarea final a las tres, con el mismo patrón:
   - `gh api --paginate repos/docker/<acción>/tags --jq '.[] | select(.name=="v4.3.0") | .commit.sha' | grep -qx <sha>`, una por acción y con su etiqueta;
   - si alguna falla, `bloqueo.md` y sin push.

4. **Dos autoridades de publicación que se contradicen.** La línea 146 cita como autoridad el brief en `/tmp/claude-1000/s/…/brief-carril.md`, una ruta efímera de otra sesión que el revisor no podrá abrir. J4 (líneas 164-166) dice que la autoridad es el `CLAUDE.md` global.
   **Corrección:** borrar de la línea 146 la cita al brief y dejar solo la de J4. El texto del brief, si hace falta, se copia a `.superpowers/minimax/isla-propia-sin-muni-r6/` y se cita desde ahí.

5. **(Menor) El caso «rama remota ya en `7ee7560`» de J3 no está en los pasos.** J3 lo resuelve («sin push»), pero el paso 5 manda el push sin condición. Si la rama remota ya está en ese SHA, el push no hace nada, pero el plan no lo dice.
   **Corrección:** en 4b, escribir `ls-remote` a un archivo y condicionar el paso 5 con `test "$(cut -f1 <archivo>)" != 7ee75609…`.

6. **(Menor) Ninguna de las dos herramientas de la Tarea final está verificada en este equipo.** No están en `~/.local/bin`, y no verifiqué que el binario acepte `--base`. Si no lo acepta, se rompe una compuerta en la entrega.
   **Corrección:** agregar al Paso 0 del arquitecto:
   - `command -v red-team-fuzzer universal-pattern-detector`;
   - `red-team-fuzzer --help | grep -q -- --base`;
   - `universal-pattern-detector --help | grep -q -- --base`.

CRITICA: OBJECIONES
