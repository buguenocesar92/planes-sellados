Los dos ítems de la revisión 4 están corregidos en el código. Pido cambios igual, porque la verificación registrada en `verificacion.txt` es anterior al último commit y no cubre el código que hay que aprobar.

**Estado de la revisión 4:**
- **Ítem 1 (enlace simbólico) — corregido.** En `privado/sala-limpia/caja.sh:83-92` las rutas que no existen se saltan; las demás se resuelven con `realpath -e`. Si no se puede resolver, sale 2 y nombra la línea. El destino canónico se vuelve a validar con `motivo_de_rechazo`, y lo que se monta es ese destino, sobre la ruta declarada. El caso nuevo en `privado/pruebas/caja.bats:142-148` crea un enlace hacia `~/Dev` y exige salida 2 con «línea 2». `teardown` borra con `rm -rf` sin barra final, así que elimina el enlace y no lo que hay detrás.
- **Ítem 2 (variables `CUMPLIMIENTO_PRUEBAS_`) — corregido.** `compgen -e` desapareció. `caja.sh:101-103` pasa una lista fija con las seis variables que usa `ConexionDePrueba`. `caja.bats:80-86` comprueba que `CUMPLIMIENTO_PRUEBAS_EXTRA` no entra y que `CUMPLIMIENTO_PRUEBAS_MOTOR=mariadb` sí.
- **Alcance:** el commit `9fee107` toca solo `caja.sh` y `caja.bats`. No hay cambios fuera de alcance ni secretos en el código.

**CAMBIOS:**

1. `.superpowers/minimax/cumplimiento-c0/verificacion.txt:4745-4789`: la corrida del commit `9fee107` no pasó por `verificar.sh`.
   - **Qué está mal:**
     - La salida en rojo y la de «verde ronda 4» están pegadas a mano, sin los marcadores `### VERIFICAR inicio` y `### VERIFICAR fin … exit=`. No queda registrado ningún código de salida real.
     - El último bloque válido de la Tarea final (líneas 4697-4744) se corrió a las 03:13. Es anterior al commit, que es de las 06:18. Muestra 14 casos de caja, no 15, así que no incluye el caso nuevo del enlace.
     - Los escáneres (`red-team-fuzzer` y `universal-pattern-detector`) tampoco se volvieron a correr después de cambiar `caja.sh`.
   - **Corrección exacta:** sin tocar código, correr después de `9fee107`, en este orden:
     - `bash $S/verificar.sh cumplimiento-c0 6 'bats privado/pruebas/caja.bats privado/pruebas/similitud.bats'`
     - `bash $S/verificar.sh cumplimiento-c0 final 'bats privado/pruebas && privado/bin/guardia-privada && actionlint .github/workflows/ci.yml'`
     - `bash $S/verificar.sh cumplimiento-c0 final 'red-team-fuzzer .'`
     - `bash $S/verificar.sh cumplimiento-c0 final 'universal-pattern-detector --with-semgrep .'`

     Los dos primeros bloques deben terminar con `exit=0`, el de la Tarea final debe mostrar `1..41` y el caso «un enlace desde una ruta permitida hacia una zona vedada se rechaza nombrando la línea» tiene que aparecer como `ok`. En los escáneres, una salida 1 es un hallazgo alto y se corrige. Además, el texto pegado a mano entre las líneas 4745 y 4789 no debe usarse como evidencia.

El aviso SC2088 de shellcheck en `caja.sh:77` es un falso positivo: ahí se compara contra el `~` literal a propósito. Shellcheck no está entre las verificaciones del plan, así que no lo cuento como ítem.

VEREDICTO: CAMBIOS
