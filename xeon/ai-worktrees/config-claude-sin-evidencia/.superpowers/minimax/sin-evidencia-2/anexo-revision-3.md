# Anexo — revisiones 2 y 3 de `sin-evidencia-2` (2026-12-10)

Este anexo no es evidencia ni estado sellado: es una nota para quien revise. El estado
vive en `~/.local/state/minimax-arquitecto/config-claude-sin-evidencia-2cbb059184d4/sin-evidencia-2/`
y no se tocó.

## Revisión 2 (aplicada)

1. `grep -m1 -oE` imprimía **todas** las coincidencias de la primera línea que casa: con
   dos coincidencias en la misma línea el aviso «SIN EVIDENCIA» salía partido en dos y la
   segunda línea quedaba sin el prefijo `| verificar.sh:` que lo identifica. Ahora se toma
   solo la primera (`head -n1`). Es lo que pide el criterio 3 del plan («la primera
   coincidencia»).
2. La cabecera «Salidas:» listaba 64, 65 y 75, pero no el 66: ahora lo documenta.

Commits: `97833a8` (el test se8, en rojo) y `9393dec` (los dos arreglos).

## Revisión 3 (aplicada)

El revisor pidió que el carril se ajuste a su plan sellado:

1. La constante del patrón, exacta.
2. El archivo de test, con el contenido exacto del plan (se1 a se6).
3. Evidencia limpia: la corrida de `universal-pattern-detector` sobre el diff analiza 0
   archivos (es un diff de bash y bats) y no es evidencia válida.

Commits: `29929bd` (el archivo de test del plan, en rojo: con el patrón anclado se6 falla)
y `c9e0c81` (la constante del plan).

Sobre el punto 3: `verificacion.txt` es de solo anexar, así que la corrida inválida no se
puede borrar; lo que se puede es **no contarla**: al final del archivo hay una corrida
nueva de `universal-pattern-detector --with-semgrep --todo .` (93 archivos analizados,
`exit=0`), que es la que cuenta ahora para la compuerta de entrega. La corrida sobre el
diff queda atrás, sin contar. Con `--todo` el escáner lee de verdad (sobre el diff no
puede: no hay archivos que sepa leer), aunque no sea evidencia sobre el diff.

Además, al final del archivo se repite todo lo que el plan pide (rojo y verde de la Tarea
1, verde de la Tarea 2, `red-team-fuzzer` y la comprobación de alcance) más una
verificación del criterio 3 (el aviso queda en una sola línea con dos coincidencias en la
misma línea), que el archivo de test del plan no cubre.

## Lo que este carril NO debe mergear

Este carril se cierra contra su propio plan, y su plan tiene un defecto conocido que
corrigió el plan `sin-evidencia-3` (APROBADO, cerrado): con el patrón sin anclar, el
nombre de un test que cita la frase («0 archivos analizados») hace que la salida de la
propia suite case con el patrón. Cuando el `verificar.sh` nuevo esté instalado, la
verificación de una suite que imprima esa frase en el nombre de un test daría `exit=66`.

Ese arreglo (patrón anclado + el test se7) vive en el plan `sin-evidencia-3` y en sus
ramas, `feature/aprobado-modelo` y `feature/sin-evidencia-aserciones`, que son las que
entran a `main`. **No mergear `feature/sin-evidencia`**: los dos arreglos de la revisión 2
(`head -n1` y el 66 de la cabecera) hay que llevarlos a la rama que sí entra
(`feature/sin-evidencia-aserciones`), que es la que tiene el patrón anclado.
