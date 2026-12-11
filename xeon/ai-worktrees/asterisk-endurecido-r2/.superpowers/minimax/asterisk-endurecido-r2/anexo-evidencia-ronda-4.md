# Anexo: transcripción completa de la evidencia (asterisk-endurecido-r2, ronda 4)

## Qué pedía la revisión 3

`verificacion.txt` había quedado con un tramo nuevo (desde la línea 581) que solo registraba las
corridas verdes: faltaban las tres verificaciones `rojo=1` de las Tareas 1, 2 y 3. La corrección
exacta que pedía la revisión era «anexar, sin editar lo existente, una transcripción completa y no
editada mediante `verificar.sh` de todas las verificaciones del plan, incluidas esas tres corridas
rojas y todas las verdes».

## Qué se hizo

Se anexó (sin tocar ni una línea de lo que ya estaba) una transcripción completa de todas las
verificaciones del plan, en el orden del plan:

- Tarea 1: el rojo `p-ip` y sus tres verdes (bats de los ocho archivos sin Docker, `git grep` de la
  IP y shellcheck).
- Tarea 2: el rojo `ci-imagen.bats` y sus dos verdes (bats de `ci-imagen.bats` y actionlint).
- Tarea 3: el rojo `p-host` y sus tres verdes (bats de los nueve archivos, `git grep` del nombre de
  host y el chequeo de la configuración del softphone con node).
- Verificación final: bats de los nueve archivos, `git grep` de la IP, actionlint, `git grep` del
  nombre de host, shellcheck de los cuatro scripts y los dos escáneres (`red-team-fuzzer` y
  `universal-pattern-detector --with-semgrep`).

Todo se escribió con `verificar.sh`, que es el único autorizado a escribir ese archivo.

## Cómo se reprodujeron los tres rojos (sin maquillar la evidencia)

El código ya estaba corregido, así que los tres tests rojos no podían volver a fallar tal cual.
Para que la evidencia fuera real y no una transcripción escrita a mano, se reprodujo el estado
previo al arreglo con la propia historia del repo y se corrieron los tests contra ese estado:

- Tarea 1 (rojo `p-ip`): `git checkout d245260c^ -- infra/asterisk/` (el árbol con la IP del Xeon)
  y `git checkout d245260c -- infra/asterisk/tests/publicacion.bats` (el test nuevo sobre el árbol
  viejo). El test encontró la IP en el árbol y falló.
- Tarea 2 (rojo `ci-imagen.bats`): el workflow se movió a un lado del repo
  (`mv .github/workflows/asterisk-imagen.yml /home/cesar/ai-worktrees/.tmp-asterisk-imagen.yml`),
  que es exactamente el estado previo a crearlo. Los nueve tests del archivo fallaron.
- Tarea 3 (rojo `p-host`): `git checkout b51e0877 -- infra/asterisk/` (el estado previo al cambio
  del nombre de host, con el arreglo de la IP ya aplicado) y `publicacion.bats` de `2f5f69ff` (el
  test `p-host` presente). El test encontró el nombre de host y falló.

En los tres casos el test falló de verdad y `verificar.sh` registró `rojo=1 ... exit=1`. Después de
cada rojo se restauró el árbol con `git checkout <sha> -- infra/asterisk/`.

## Estado al cierre de la ronda

- El working tree quedó limpio: `git status --porcelain` sin una sola línea.
- `verificacion.txt` y su espejo en el estado son idénticos byte a byte.
- La compuerta de entrega (`comprobar-entrega.sh`) sale 0.
- No hay cambios de código que commitear: el carril ya tenía sus tres commits (IP, workflow,
  nombre de host) y lo que faltaba era la evidencia.
