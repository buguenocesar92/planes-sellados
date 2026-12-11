Revisé el plan entero contra el código en `637d5b2`. Las referencias archivo:línea son correctas: `isla-desplegar:45, 180-195, 217-271, 273-305`, `islas-vigia:97`, `validar.yml:120-151` y `511-549`, `secretos-archivo.yml:14-36`, `defaults/main.yml:177-203`, `README.md:1534`, `rotacion-secretos.md:163`, `runbook-isla-calify.md:130` y los nombres de los jobs de `ci.yml`. El orden de `git commit --only -m … --` también está bien. Encontré estas objeciones:

1. **El candado supone que el nombre del proyecto compose es el slug, y no lo comprueba ni lo cita.**
   - `CANDADO_JQ` toma `$proy = .name` para exigir la red `<proy>_rescate-ir` y la imagen `<proy>-extract-ir:`.
   - En producción, `compose()` (`isla-desplegar:94-98`, `compose_args` en `:77-81`) no pasa `-p`, y `app.env.j2` no define `COMPOSE_PROJECT_NAME`. El nombre sale entonces del `name:` del compose de la app o del nombre de la carpeta `$HOME/repo`, que da `repo`.
   - Si no es el slug, toda isla con el bloque falla con `extract_ir_sin_endurecer` o `red_externa`, porque la plantilla usa `${ISLA_SLUG}-extract-ir`.
   - El test de paridad usa `docker compose -p calify`, que no es como lo llama `isla-desplegar`, así que no lo detecta.
   - **Corrección:**
     - El diagnóstico tiene que citar (archivo:línea de hefesto-scaffold) dónde el compose de la app fija `name: ${ISLA_SLUG}`, o el candado debe exigir `.name == $SLUG` con su propio motivo.
     - La paridad debe correr sin `-p`, con `--project-directory` cuya carpeta se llame `repo` y con un compose de la app que declare `name:`, igual que en producción.
     - Hay que agregar a la Tarea 4 la variación `.name = "repo"` con su motivo esperado.

2. **Hueco: un tercero puede compartir el espacio de procesos (`pid`) o de IPC con otro contenedor, o usar `network_mode: host`.**
   - `CANDADO_JQ` solo rechaza un tercero con `network_mode` `service:`/`container:` (líneas 1339-1341).
   - Un compose comprometido, que está dentro del alcance declarado, puede declarar `otro: {pid: "service:worker-rescate", cap_add: [SYS_PTRACE]}`. Con eso lee `/proc/<pid>/root/run/secrets/extract-ir/token` y entra a su red con `/proc/<pid>/ns/net`.
   - Con `network_mode: host`, el contenedor queda en el espacio de red de rootlesskit, donde están los puentes. Que alcance a `extract-ir` está sin descartar; la plantilla promete que «solo worker-rescate alcanza a extract-ir».
   - **Corrección:** agregar a `token_otro_servicio` (o a `network_mode`) cualquier tercero con `pid` o `ipc` igual a `host` o que empiece por `service:`/`container:`, y con `network_mode` presente y distinto de `none`. Sumar en la Tarea 4 las variaciones `.services.otro = {image:"x", pid:"service:worker-rescate"}`, `{…, pid:"host"}`, `{…, ipc:"service:extract-ir"}` y `{…, network_mode:"host"}`, y actualizar `[ "$n" -eq 77 ]`.

3. **Hueco: un enlace simbólico versionado en el repo de la app esquiva la regla de los ancestros.**
   - Un bind `./datos-x:/m`, donde `datos-x` es un enlace guardado en git hacia `/var/lib/islas-secretos/<slug>/extract-ir-cliente`, sale en el render como `/srv/islas/<slug>/repo/datos-x`.
   - Esa ruta no es ancestro del token, no contiene `extract-ir` ni `..`, así que pasa.
   - El dockerd rootless sigue el enlace al montar, y el root del contenedor lee el token con `CAP_DAC_OVERRIDE`. El plan mismo lo admite: «llegar al archivo basta para leerlo».
   - **Corrección:** en el chequeo f (bash), extraer del mismo `$cfg` (antes de `cfg=""`) los `source` de los bind y de los `driver_opts.device` de los terceros, resolverlos con `realpath -m --` y aplicar la misma regla de ancestro o igualdad contra el archivo del token, con motivo `token_otro_servicio`. Test: un enlace en `$BATS_TEST_TMPDIR/repo/x` → `$SECRETOS`, montado por `otro`, falla. Si se decide no cubrirlo, decirlo explícitamente en «Alcance de seguridad» y en la plantilla.

4. **La prueba de paridad no se salta en el Xeon si el host tiene Docker.**
   - `guarda_paridad` solo salta cuando `command -v docker && docker compose version` falla.
   - La memoria del repo (imágenes fijadas que «desaparecen del host») indica que este equipo sí tiene Docker. Entonces el constructor correría `docker compose config` en local.
   - Eso contradice «Sin docker en local» (Fuera de alcance) y la regla del 2026-12-01: sin `## Docker permitido`, nada de Docker.
   - **Corrección:** que la paridad corra solo con el CI activo, por ejemplo `[[ ${CI:-} == true ]] || guarda_paridad "solo CI"` antes de buscar Docker. Corregir también la frase «en el Xeon se salta de forma declarada» para que diga cuál condición la salta.

5. **La regla 9 del assert de la Tarea 1 puede romperse con un error de plantilla.**
   - `'token' in isla.secretos_archivos['extract-ir-cliente'].archivos` no lleva `| default({})`.
   - Si la entrada no trae `archivos`, la regla anterior pasa (porque tiene `default`) y esta lanza un error de variable indefinida. Ese error no lleva `fail_msg`, así que no aparece «Isla calify: red_interna».
   - **Corrección:** escribir `'token' in (isla.secretos_archivos['extract-ir-cliente'].archivos | default({}))` y sumar al test de formas inválidas las mutaciones `del(.secretos_archivos["extract-ir-cliente"].archivos)` y `.secretos_archivos["extract-ir-cliente"].archivos = {"otro": "EXTRACT_IR_TOKEN"}`.

6. **Los tests no prueban que el chequeo f mire la carpeta con su dueño real.**
   - En los tests, la carpeta y `desplegar.json` son del mismo uid (`ISLA_DESPLEGAR_DUENO_TEST=$(id -u)`), así que comparar contra `$CONF_DUENO` o contra `$(id -u)` da lo mismo.
   - **Corrección:** agregar un caso en `isla-red-interna-def.bats` con `ISLA_DESPLEGAR_DUENO_TEST` distinto del uid del test. Hay que escribir el `desplegar.json` de modo que `conf_confiable` lo siga aceptando. Si no es posible sin root, fijar con `grep -F` que el script compara `"751 $CONF_DUENO"` y no `$(id -u)`.

7. **Un paso es ambiguo para un implementador literal.**
   - El paso 1 de la Tarea 3 dice que `RED` «es `"MAL"`», pero con `jq -c` el valor real lleva comillas (`"MAL"` como JSON).
   - **Corrección:** decir literalmente `[[ $RED == '"MAL"' ]] && conf_mal "red_interna sin la forma esperada"`, o mejor, hacer que el jq de forma (`jq -e`) se aplique a todo `RED != null` sin distinguir `"MAL"`, y quitar ese valor centinela.

CRITICA: OBJECIONES
