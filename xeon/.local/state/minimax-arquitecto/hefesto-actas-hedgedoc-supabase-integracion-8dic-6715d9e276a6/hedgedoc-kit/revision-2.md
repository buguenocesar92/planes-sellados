1. `scripts/restore.py:86-89`: `--dbname=postgres` ignora `DB_NAME` de `dbtools`; en despliegues multi-base restaura en la base equivocada o falla. Corrección: eliminar ese argumento o derivarlo de la configuración, y añadir un test con `DB_NAME` distinto de `postgres`.

2. `tests/ensayo_restauracion.sh:25-36,67-70,96`: acepta una ruta arbitraria y ejecuta `rm -rf` sobre ella. Corrección: usar exclusivamente `TMP="$(mktemp -d)"`, eliminar el argumento de directorio y `--conservar`, y borrar sólo ese temporal.

3. `tests/ensayo_restauracion.sh:65-66,80-81,304-305`: usa `docker network ls/inspect` y `docker volume rm`, comandos fuera del alcance Docker permitido por el plan. Corrección: eliminarlos; usar únicamente los comandos autorizados y `down -v`.

4. `tests/ensayo_restauracion.sh:303-307`: ignora errores de `down` y sólo comprueba volúmenes; no prueba que no queden contenedores. Corrección: verificar también que `dc ps -aq` no devuelva contenedores antes de imprimir `ENSAYO OK`.

5. `deploy/README.md:13`: usa `deploy/.env.example`, cuyos valores están vacíos, por lo que el `config` falla con variables requeridas ausentes. Corrección: usar el `.env.example` raíz como indica el plan, o generar explícitamente una plantilla temporal con placeholders válidos.

6. `catalogo.yaml:9,27-29,51-55`: registra 2026-12-10, pero el criterio sellado exige reflejar el estado observado del 2026-12-08. Corrección: usar la fecha y descripción exactas exigidas por el plan, sin inventar una observación distinta.

7. `scripts/coolify-check.sh:21,55-56,74-76,85,174`: se modificaron varias partes además de `COMPOSE_FILES`, pese a que el plan declara fuera de alcance cualquier cambio adicional en ese script. Corrección: revertir esos cambios y conservar únicamente la sustitución autorizada, o aportar una autorización explícita del plan.

8. `tests/ensayo_restauracion.sh:228-232`: el ensayo no implementa el contenido especificado: falta la columna `creado` y el adjunto no usa la ruta anidada `<uuid>/<uuid>`. Corrección: usar exactamente el `CREATE TABLE` y la ruta de adjunto definidos en el plan.

9. `verificacion.txt:1-54,103-150`: la evidencia no coincide con el plan: la fase roja de Tarea 1 reporta 11 fallos, no 13; Tarea 3 no tiene fase roja y reporta 31 tests frente a los 28 esperados; tampoco aparece la verificación `py_compile` exigida en `plan.md:549-551`. Corrección: repetir y registrar las verificaciones contra la base indicada, incluyendo `py_compile` y resultados coherentes con el plan.

VEREDICTO: CAMBIOS
1. `scripts/restore.py:86-89`: `--dbname=postgres` ignora `DB_NAME` de `dbtools`; en despliegues multi-base restaura en la base equivocada o falla. Corrección: eliminar ese argumento o derivarlo de la configuración, y añadir un test con `DB_NAME` distinto de `postgres`.

2. `tests/ensayo_restauracion.sh:25-36,67-70,96`: acepta una ruta arbitraria y ejecuta `rm -rf` sobre ella. Corrección: usar exclusivamente `TMP="$(mktemp -d)"`, eliminar el argumento de directorio y `--conservar`, y borrar sólo ese temporal.

3. `tests/ensayo_restauracion.sh:65-66,80-81,304-305`: usa `docker network ls/inspect` y `docker volume rm`, comandos fuera del alcance Docker permitido por el plan. Corrección: eliminarlos; usar únicamente los comandos autorizados y `down -v`.

4. `tests/ensayo_restauracion.sh:303-307`: ignora errores de `down` y sólo comprueba volúmenes; no prueba que no queden contenedores. Corrección: verificar también que `dc ps -aq` no devuelva contenedores antes de imprimir `ENSAYO OK`.

5. `deploy/README.md:13`: usa `deploy/.env.example`, cuyos valores están vacíos, por lo que el `config` falla con variables requeridas ausentes. Corrección: usar el `.env.example` raíz como indica el plan, o generar explícitamente una plantilla temporal con placeholders válidos.

6. `catalogo.yaml:9,27-29,51-55`: registra 2026-12-10, pero el criterio sellado exige reflejar el estado observado del 2026-12-08. Corrección: usar la fecha y descripción exactas exigidas por el plan, sin inventar una observación distinta.

7. `scripts/coolify-check.sh:21,55-56,74-76,85,174`: se modificaron varias partes además de `COMPOSE_FILES`, pese a que el plan declara fuera de alcance cualquier cambio adicional en ese script. Corrección: revertir esos cambios y conservar únicamente la sustitución autorizada, o aportar una autorización explícita del plan.

8. `tests/ensayo_restauracion.sh:228-232`: el ensayo no implementa el contenido especificado: falta la columna `creado` y el adjunto no usa la ruta anidada `<uuid>/<uuid>`. Corrección: usar exactamente el `CREATE TABLE` y la ruta de adjunto definidos en el plan.

9. `verificacion.txt:1-54,103-150`: la evidencia no coincide con el plan: la fase roja de Tarea 1 reporta 11 fallos, no 13; Tarea 3 no tiene fase roja y reporta 31 tests frente a los 28 esperados; tampoco aparece la verificación `py_compile` exigida en `plan.md:549-551`. Corrección: repetir y registrar las verificaciones contra la base indicada, incluyendo `py_compile` y resultados coherentes con el plan.

VEREDICTO: CAMBIOS
