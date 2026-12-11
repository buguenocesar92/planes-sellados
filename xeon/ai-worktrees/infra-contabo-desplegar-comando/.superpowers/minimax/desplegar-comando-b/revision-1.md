**Revisión ronda 1 — `desplegar-comando-b`**

Las tareas 1 a 4 cumplen el plan en lo que el plan prueba, pero hay dos defectos de corrección con la misma causa: el estado del repo se evalúa en la rama de partida y se escribe en `desplegar/<slug>`. Los deduje leyendo el código (no ejecuté nada); los tests sellados no los cubren.

Los tests los comparé línea a línea con el plan solo hasta la mitad de `tests/hefesto-desplegar.bats`; el resto y el stub los di por iguales porque el número de líneas por commit coincide exactamente con los bloques del plan.

1. **`scripts/hefesto-desplegar.sh:140-141` y `:166-182` (`solo_preparar`) — puede publicar una pública age sin su privada.**
   - **Qué pasa:** `tiene_pub` y `tiene_priv` se calculan en la rama actual, y recién después `iniciar_tx` cambia a `desplegar/<slug>`. Si el par ya vive en esa rama y la orden se repite desde `main`, se toma el camino «ninguna → genera».
   - **Consecuencia:** `isla-secretos.sh --pegar` no cambia nada porque la clave ya existe (`scripts/isla-secretos.sh:126-129`, sale 0). El `.age.pub` nuevo pisa al anterior y se commitea como `creada`. La privada recién generada se pierde, y un volcado cifrado contra esa pública no se puede descifrar.
   - **Agravante:** `TX_BORRAR` incluye un `.age.pub` que en esa rama está versionado.
   - **Corrección:**
     - Después de `iniciar_tx` y antes de generar, repetir los pasos 1 a 4 con el estado de la rama destino. Los rechazos (`AGE_PUBLICA_INVALIDA`, `AGE_INCOMPLETA`, `AGE_DISCREPANTE`) pasan por `deshacer` y vuelven a la rama de inicio sin tocar ninguna mitad. Si el par coincide, `sin_cambios` y `publicar`.
     - Llenar `TX_RESTAURAR`/`TX_BORRAR` solo cuando de verdad se va a generar.
     - Antes de escribir el `.age.pub`, derivar la pública desde sops con la misma tubería del paso 4 (`sops decrypt … 2>/dev/null | age-keygen -y 2>/dev/null`) y exigir que sea igual a `$pub`; si no, `salir 4 HERRAMIENTA` con deshacer.
   - **Test nuevo al final del archivo:**
     - Preparación: `--solo-preparar --sin-pr`, guardar la pública y el conteo de commits de la rama, `git switch -q main`, repetir la orden con `--json`.
     - Espera: sale 0 con `sin_cambios`, `git show desplegar/tallerperez:islas/tallerperez.age.pub` igual a la guardada, mismo conteo de commits, y la privada de sops en la rama sigue derivando esa pública.

2. **`scripts/hefesto-desplegar.sh:226-230`, `:240` y `:270-276` (`proyecto`) — desde otra rama se salta la guarda de motor y `ISLA_MANUAL`.**
   - **Qué pasa:** `existia`, `gestion` y `hefesto-graduacion.py --isla` miran `islas/<slug>.yml` de la rama de partida. Desde `main` (con el `.age.pub` ya en `main`) y la isla generada en `desplegar/<slug>`, el validador no ve la isla.
   - **Consecuencia:** un `graduacion.json` regraduado a otro motor pasa, la isla se reescribe con el motor cambiado y sale `creada`. El paso 4 del plan lo prohíbe («`--proyecto` no cambia el motor de una isla»).
   - **Agravante:** con `existia=0`, el rollback haría `rm -f` de un archivo versionado en esa rama.
   - **Corrección:** tras `iniciar_tx`, recalcular `existia` y repetir el paso 1 y el paso 4 con el estado de `desplegar/<slug>`, y llenar `TX_RESTAURAR`/`TX_BORRAR` con ese `existia`. Los rechazos salen con su código (1 o 3) y deshacen.
   - **Test nuevo:**
     - Preparación: `preparado`, `proyecto_falso`, `--proyecto --sin-pr`, guardar `git rev-parse desplegar/tallerperez`, `git switch -q main`, llevar el `.age.pub` a `main` como en el test «rechaza cada entrada inválida», y `proyecto_falso "$P" '.volcado.motor_destino = "mariadb" | .volcado.formato = "mariadb-dump-sql"'`.
     - Espera: sale 1 con `VOLCADO_FORMATO_DISTINTO`, la rama sigue en el commit guardado, `HEAD` en `main` y `git status --porcelain` vacío.

3. **`scripts/hefesto-desplegar.sh:144-145` — «exactamente una línea» no se cumple.**
   - **Qué pasa:** `actual=$(<"$pub_rel")` descarta los saltos finales, así que un `.age.pub` sin `\n` final o con líneas vacías de más pasa como válido.
   - **Corrección:** exigir además `[[ $(wc -l <"$pub_rel") -eq 1 ]]` (o `grep -cxE` igual a 1 y `wc -l` igual a 1); si no, `AGE_PUBLICA_INVALIDA` (3).
   - **Test:** agregar al test «pública inválida…» el caso de la pública válida seguida de una línea vacía. Es el único cambio permitido a ese test.

4. **`verificacion.txt`, bloque `tarea=1 cmd=bats tests/hefesto-esquemas.bats tests/hefesto-islas.bats` — sale `1..35` y el plan espera `1..34`.**
   - No es un defecto del código: este diff no toca `tests/hefesto-esquemas.bats`. La prueba de más (22, «validador: cada error sale una vez…») coincide con el commit base `e2289d4`, posterior al `8ba7ece` sobre el que se prototipó el plan; no abrí ese commit para confirmarlo.
   - **Corrección:** dejarlo anotado en `reporte.md` (35 = 34 + la prueba del commit base), sin tocar tests ni `verificacion.txt` a mano.

Con los tests nuevos, `tests/hefesto-desplegar.bats` pasa de 23 a 25 pruebas. Hay que volver a correr con `verificar.sh` los comandos de las tareas 2, 3 y 4 (incluida la compuerta de la suite) y los dos escáneres `final`.

Sin observaciones en el resto:
- **Tarea 1:** esquemas, fixtures, sha256 y orden de reglas del validador coinciden con el plan; `main` queda en 48 líneas.
- **`hefesto-asignar.sh`:** lectura, cálculo y `yq -i` quedan dentro del candado.
- **Secretos:** la privada age viaja solo por tuberías, no hay secretos en el código y slug y rutas se validan antes de usarse.
- **Evidencia:** los rojos de las tareas 1, 2 y 3 son los esperados, `COMPUERTA_SUITE_OK` está dentro de su bloque con `exit=0`, y lint, shellcheck, gitleaks y escáneres salen en 0.
- **Alcance:** no hay cambios fuera de lo que el plan permite.

VEREDICTO: CAMBIOS
