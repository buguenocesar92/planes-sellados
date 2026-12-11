# Crítica del plan `observabilidad-encender-r3`

En esta sesión no tuve Bash (ni yo ni el subagente), así que no pude correr `git`. Quedan sin comprobar:
- los siete SHA;
- que las listas de `git checkout`/`mv` coincidan con `git show --name-status`;
- el conteo 82/81 de `bats --count`;
- el `grep -c` de comillas invertidas en las revisiones viejas del instalador;
- el soporte de `--negative-filter` en bats 1.13.

El plan dice haberlos comprobado el 3-dic. Lo que sí contrasté leyendo archivos coincide: `verificar.sh:25-27,143,153,181-184`, `comprobar-entrega.sh:143-167`, `carga-segura:29,119,182-185`, `lanzar-claude.sh:21,23`, `Makefile:61-62`, `.githooks/pre-commit:13`, `tests/tenants-host.bats:127` y `tests/chequeo-externo.bats:10` (`I=`). Los rojos de T1, T2, T4, T5, T6 y T8 fallan por los tests que agregó cada commit, así que la evidencia sirve.

## Objeciones

1. **Los escáneres finales corren sin `carga-segura`** (`plan.md:1517-1518`). César fijó «nada de carga en este xeon» (`plan.md:102`) y el plan exige pasar por `~/bin/carga-segura … -espera -- true` antes de cada verificación de tarea (`:73-74`). Pero `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` recorren el repo entero y no llevan esa espera. Las dos líneas de alcance (`:1506-1507`) tampoco.
   **Corrección:** antes de cada `verificar.sh … final` agregar la línea `~/bin/carga-segura observabilidad-encender-r3-espera -- true`. No hay que tocar la cadena del comando registrado, porque la compuerta la compara byte a byte.

2. **El bloque de tests de la Tarea 5 está desfasado y dice «crear»** (`plan.md:1201`). El `tests/deriva-solo-aviso.bats` de HEAD trae además tres tests «H2: …» (`tests/deriva-solo-aviso.bats:108-158`, sobre la marca `deriva.solo-aviso`, `deriva.yml` y el handler). El plan no los copia, aunque en `:1320` los da como ejemplo de `not ok` esperado. Por la regla de `:18-19` gana HEAD, pero un implementador literal podría leer «crear» y reescribir el archivo con siete tests.
   **Corrección:** cambiar el título a «Tests de aceptación (`tests/deriva-solo-aviso.bats` de HEAD, tal cual; incluye los tres tests H2 de `:120-158`)» y agregar los tres tests al bloque, o reemplazar el bloque por esa referencia.

3. **La instrucción de merge de la Tarea 3 sigue en imperativo** (`plan.md:929-932`): «primero `git merge --no-edit feature/respaldos-encender`». La nota de `:926-927` la anula («r3: NO aplica»), pero el texto de abajo sigue siendo una orden. En r3, un merge metería en el árbol trabajo de otro carril y rompería el `test -z "$(git status --short)"` y todos los rojos posteriores.
   **Corrección:** borrar el párrafo «Orden con `respaldos-encender`» completo, o tacharlo con «(histórico de r1; en r3 PROHIBIDO cualquier `git merge`)».

4. **La nota «ajusta solo la invocación del test» de la Tarea 3** (`plan.md:991-992`) contradice la regla «nunca cambies tests» (`:18-19`). Lleva el aviso «no aplica en r3», pero sigue siendo una instrucción que invita a tocar un test.
   **Corrección:** eliminar la nota.

5. **Falta una salida si la comprobación previa al rojo de la Tarea 5 no da los conteos esperados** (`plan.md:1315-1319`). Si la diferencia no es 1, el plan dice «bloqueo.md y PARA», pero no dice si se siguen las Tareas 6-8, que son independientes. Eso choca con la regla general de seguir con las tareas independientes (`:37`, `:70`, `:186`).
   **Corrección:** cambiar a «bloqueo.md con la Tarea 5 y los dos conteos; no corras ni el rojo ni el verde de la Tarea 5 y sigue con la Tarea 6».

CRITICA: OBJECIONES
