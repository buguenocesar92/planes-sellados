Encontré estos cambios requeridos:

1. [REPETIDO] `infra/asterisk/tests/ci-imagen.bats:15-18,84-92,199` y `infra/asterisk/tests/ci-imagen-mutaciones.bats:163-168`: se eliminan comentarios antes de comparar `env:`, por lo que c7 acepta comentarios dentro del bloque. La corrección exacta es comparar el bloque original completo, incluyendo comentarios, contra los 11 pares esperados; la mutación de comentario debe fallar.

2. `infra/asterisk/tests/ci-imagen.bats:271-307` y `verificacion.txt:1234-1247`: la suite tiene 12 pruebas (`c11` y `c12` adicionales), pero el plan exige exactamente 10 y la salida esperada `1..10`. Eliminar c11 y c12.

3. `infra/asterisk/tests/ci-imagen-mutaciones.bats:1-174`: archivo nuevo fuera del alcance; Tarea 2 solo permite modificar `ci-imagen.bats`. Eliminarlo y ejecutar las mutaciones únicamente sobre copias temporales durante la verificación.

4. `infra/asterisk/tests/humo-tuberias.bats:1-178`: archivo nuevo fuera de alcance. Eliminarlo.

5. `infra/asterisk/tests/humo.sh:113-289`: se modificó un archivo que el plan exige conservar sin cambios. Restaurarlo al estado sellado; cualquier endurecimiento adicional requiere otro plan.

6. `infra/asterisk/tests/humo-transcripcion.sh:136`: modificación fuera de alcance. Restaurar el archivo al estado sellado.

No observé hallazgos adicionales de inyección, IDOR, SSRF o secretos expuestos en los archivos revisados.

VEREDICTO: CAMBIOS
Encontré estos cambios requeridos:

1. [REPETIDO] `infra/asterisk/tests/ci-imagen.bats:15-18,84-92,199` y `infra/asterisk/tests/ci-imagen-mutaciones.bats:163-168`: se eliminan comentarios antes de comparar `env:`, por lo que c7 acepta comentarios dentro del bloque. La corrección exacta es comparar el bloque original completo, incluyendo comentarios, contra los 11 pares esperados; la mutación de comentario debe fallar.

2. `infra/asterisk/tests/ci-imagen.bats:271-307` y `verificacion.txt:1234-1247`: la suite tiene 12 pruebas (`c11` y `c12` adicionales), pero el plan exige exactamente 10 y la salida esperada `1..10`. Eliminar c11 y c12.

3. `infra/asterisk/tests/ci-imagen-mutaciones.bats:1-174`: archivo nuevo fuera del alcance; Tarea 2 solo permite modificar `ci-imagen.bats`. Eliminarlo y ejecutar las mutaciones únicamente sobre copias temporales durante la verificación.

4. `infra/asterisk/tests/humo-tuberias.bats:1-178`: archivo nuevo fuera de alcance. Eliminarlo.

5. `infra/asterisk/tests/humo.sh:113-289`: se modificó un archivo que el plan exige conservar sin cambios. Restaurarlo al estado sellado; cualquier endurecimiento adicional requiere otro plan.

6. `infra/asterisk/tests/humo-transcripcion.sh:136`: modificación fuera de alcance. Restaurar el archivo al estado sellado.

No observé hallazgos adicionales de inyección, IDOR, SSRF o secretos expuestos en los archivos revisados.

VEREDICTO: CAMBIOS
