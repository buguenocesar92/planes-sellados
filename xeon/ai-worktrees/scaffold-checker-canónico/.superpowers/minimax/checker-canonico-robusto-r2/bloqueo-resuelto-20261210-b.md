# Bloqueo (constructor Sonnet, 10-dic): la directiva "justo encima" no silencia 6 de los 7 SC2016

Hecho: rojo registrado (`verificar.sh … final --rojo 'shellcheck tools/security/check-workflow-policy.test.sh tools/security/check-workflow-policy.canonico.test.sh'`).

Inserté `# shellcheck disable=SC2016  # literal a propósito: es el texto que se muta, no debe expandirse`
justo encima de cada línea avisada. Resultado: `shellcheck` sigue saliendo con 1 en 6 de los 7 avisos
(test.sh :157, :346, :350, :441, :511 y canonico.test.sh :227, numeración con las directivas puestas).

Causa: esas líneas tienen la forma `nuevo; mutar '…' …`. Una directiva de shellcheck se aplica al
comando siguiente, que es `nuevo`. El `mutar`, que va después del `;`, queda fuera.
El único aviso que sí se silenció es el de test.sh:582, que está dentro de `for forma in \`:
ahí la directiva tuvo que ir encima del `for` (línea 578), porque un comentario a mitad de la continuación `\`
rompe el comando. Como el `for` es un comando compuesto, la directiva lo cubre entero.

Revertí los cambios: el árbol está limpio en 92f2f44e y no hice commit.

Opciones para el arquitecto (cualquiera cambia más que "solo la directiva"):
1. Partir cada `nuevo; mutar …` en dos líneas, `nuevo` y debajo la directiva + `mutar …`.
   La semántica es idéntica.
2. Poner un `# shellcheck disable=SC2016` a nivel de archivo, después del shebang. Silencia todo el archivo.
3. Cambiar el criterio de verificación a `shellcheck -S warning`.
