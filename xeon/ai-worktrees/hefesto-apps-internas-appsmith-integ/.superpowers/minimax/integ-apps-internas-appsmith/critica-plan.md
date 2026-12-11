Revisé el plan contra el código del worktree. Encontré 10 objeciones; las tres primeras impiden que el plan funcione tal como está escrito.

1. **El ensayo de la Tarea 2 no encaja con este kit.** El plan exige una base en un contenedor efímero, una "fila testigo", borrar una tabla y las líneas `seeded_rows/tables_after_drop/restored_rows`. Pero este kit no tiene base externa:
   - `compose.yaml:33-77` declara un solo servicio con MongoDB embebido dentro del volumen `appsmith-stacks`.
   - `scripts/backup.py:9` solo empaqueta un directorio (`--source-dir`).
   - `respaldo_contrato.py:50` declara `database: mongodb-embedded`.

   No existe "tabla" que borrar, y no hay rol, TLS ni CA que configurar. El implementador inventará una base PostgreSQL ajena al kit o un ensayo vacío.
   **Corrección:** reescribir el apartado para este kit con esta secuencia:
   1. Levantar `appsmith/appsmith-ce` con el digest de `compose.yaml:42` sobre un volumen `ensayo-appsmith-$$` y esperar a que el healthcheck dé `healthy`.
   2. Sembrar 1 documento con `docker exec <c> sh -c 'mongosh "$APPSMITH_DB_URL" --quiet --eval ...'`, en una colección `ensayo_testigo`.
   3. `docker stop` del contenedor.
   4. `docker cp <c>:/appsmith-stacks "$TMP/src"`, seguido de `python3 scripts/backup.py --source-dir "$TMP/src" --output ... --env-file "$TMP/.env"`.
   5. `check_backup.py`, luego `restore.py --destination "$TMP/dest" --confirmar CONFIRMAR_RESTAURACION`.
   6. Copiar `dest` a un volumen nuevo y arrancar otro contenedor.
   7. Contar el documento.

   Las salidas exigidas pasan a ser `seeded_docs=1`, `docs_after_wipe=0`, `restored_docs=1` y `restored_files=<n> (appsmith-stacks)`. Hay que borrarlas también de las verificaciones de las Tareas 2 y 3.
   Si se descarta el contenedor real por coste (imagen de varios GB y varios GB de RAM bajo `carga-segura`), el plan debe decirlo de forma explícita. En ese caso el árbol sintético debe reproducir la estructura real: `configuration/docker.env`, `data/mongodb/…`, `data/redis/…`, `data/postgres/…`, `logs/…`. Y la sección «Docker permitido» sobra para el ensayo.

2. **Defecto real que el plan no nombra: el respaldo de un volumen real siempre falla.**
   - `respaldo_contrato.py:47` solo excluye los archivos cuyo nombre es exactamente `.env`.
   - El volumen real contiene `/appsmith-stacks/configuration/docker.env` (`compose.yaml:64`), con secretos.
   - `secreto()` (`respaldo_contrato.py:55`) marca cualquier nombre que termine en `.env`. Por eso `verificar` (`:75-76`) sale con 4 en cualquier volumen real.
   - El test actual `tests/backup_restore.bats:5-6` no lo detecta porque usa `appsmith/data/record`.

   Además, `docker.env` viaja en claro dentro del tar, lo que rompe el contrato de que el `.env` nunca salga en claro.
   **Corrección:** añadir una subtarea explícita, con un test bats rojo que siembre `configuration/docker.env` y espere salida 0 sin `docker.env` en el tar. Hay que decidir una de dos opciones:
   - excluir `docker.env` del tar y documentar en `deploy/README.md` cómo se regenera tras restaurar, incluidas las credenciales internas de Mongo que la imagen genera ahí. Esto hay que verificarlo, no suponerlo;
   - cifrarlo con age.

   El ensayo del punto 1 debe cubrir este caso.

3. **La Tarea 1 rompe la CI y la Tarea 4 prohíbe arreglarla.**
   - `deploy/.env.example:3-7,11-12` tiene valores (`GENERAR_EN_COOLIFY`, URL, `true`). El test "solo declara nombres" obliga a vaciarlos, aunque el plan dice "completar, no reescribir".
   - `ci.yml:25` renderiza con `--env-file deploy/.env.example` tal cual. Con `APPSMITH_ENCRYPTION_PASSWORD=` vacío, `${VAR:?…}` (`compose.yaml:94-95`) falla, porque `:?` también rechaza el valor vacío.
   - La Tarea 4 dice que "el ÚNICO cambio permitido es añadir".

   **Corrección:**
   - En la Tarea 1, decir explícitamente que se vacían todos los valores de `deploy/.env.example`.
   - En la Tarea 4, autorizar a modificar el paso de `ci.yml:24-25` para que haga `sed -E 's/^([A-Za-z_][A-Za-z0-9_]*=)$/\1__PLACEHOLDER__/' deploy/.env.example > "$RUNNER_TEMP/env"` y renderice con ese archivo.

4. **El catálogo choca con las claves existentes.** `catalogo.yaml:3-8` ya tiene `estado: pendiente_despliegue`, `url: null` y `recipe:` en la raíz, además de `coolify.verificado`. El plan pide "conservar claves" y a la vez exige `^receta:` y un bloque `despliegue:` con `estado`/`url`. El resultado sería tener las claves duplicadas: `recipe` y `receta`, y dos campos `estado`.
   Además, el test es débil: `'estado:'` y `'url:'` ya pasan por las claves de la raíz, y `'licencia'` se cumple con cualquier comentario.
   **Corrección:**
   - Dar el mapeo exacto: renombrar `recipe` a `receta`, mover `estado`/`url`/`coolify` dentro de `despliegue:`, o lo contrario, pero decidido en el plan.
   - Validar la estructura con un parser real, por ejemplo `python3 -c 'import yaml,sys; d=yaml.safe_load(open(sys.argv[1])); assert d["despliegue"]["estado"]=="no-desplegado" and "url" in d["despliegue"] and d["respaldo"]["ensayo"] and d["licencia"]' catalogo.yaml`. Antes hay que confirmar que PyYAML está disponible; si no, usar `yq`.
   - Indicar que la licencia se toma de `LICENCIAS.md` del repo.

5. **La verificación de la Tarea 1 no se puede ejecutar tal cual.** `"$TMP_ENV"` va dentro de comillas simples que ejecuta `verificar.sh`, pero el plan no dice dónde se crea ni se exporta. Si llega vacía, `docker compose --env-file ""` falla.
   **Corrección:** un comando autocontenido:
   `'t=$(mktemp); sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example >"$t"; bats tests/receta.bats && docker compose --env-file "$t" -f deploy/compose.yaml config -q; rc=$?; rm -f "$t"; exit $rc'`.
   Sobra la línea sobre `env_file: .env`: el compose no lo usa.

6. **La salida del ensayo no se comprueba de forma automática.** `verificar.sh` guarda el código de salida; nada verifica que la salida "contiene seeded_rows=1".
   El chequeo `grep -c "scripts/(backup|check_backup|restore)\.py" ≥ 3` pasa con tres comentarios.
   **Corrección:**
   - Que el propio ensayo termine con `exit 1` si algún contador difiere del valor esperado.
   - Que la verificación encadene `| tee "$t" && grep -qx 'restored_docs=1' "$t"`, con la línea correspondiente al punto 1.
   - Que el grep ignore los comentarios, por ejemplo `grep -vE '^\s*#' … | grep -cE '^\s*python3 .*scripts/(backup|check_backup|restore)\.py'`.

7. **El contrato que describe el plan no coincide con el código.** `restore.py` sale con 5 si el destino no está vacío (`respaldo_contrato.py:82`) y con 3 si falta la confirmación (`:84`). Además, `restore-report.json` y `restore-audit.log` se escriben dentro del destino (`:94-97`), es decir, dentro del volumen restaurado.
   **Corrección:**
   - Documentar los códigos 3 y 5 en el contrato.
   - Indicar que `restored_files` excluye esos dos archivos.
   - Explicar en `deploy/README.md` cómo se lleva `dest` a un volumen Docker con nombre (contenedor auxiliar con `-v vol:/dst`), porque `restore.py` escribe en un directorio y no en un volumen.

8. **Hay dos caminos de respaldo y el plan no lo dice.** `scripts/respaldo.sh` (`appsmithctl backup` más copia en frío; `docker.env` incluido a propósito, `:67-68`) y `scripts/respaldo_contrato.py` tienen formatos de paquete distintos: `manifiesto.json` frente a `manifest.json`. El README de despliegue no puede describir los dos como "el" respaldo.
   **Corrección:** declarar en la Tarea 1 cuál es el canónico (debería ser `backup.py` más copia en frío con el servicio parado) y qué papel queda para `respaldo.sh`/`restaurar.sh`.

9. **La Tarea 4 trae restos de la plantilla.** Pide "No toques el job `trivy`", pero `ci.yml` no tiene ningún job `trivy`.
   **Corrección:** quitar esa frase y listar lo único que falta de verdad: `shellcheck -S warning` y `bash -n` sobre `tests/*.sh`, porque `ci.yml:29` solo revisa `scripts/`. Lo demás (gitleaks 8.18.4, `bats tests/`, `permissions`) ya existe.

10. **El diagnóstico no fija la base.** El plan dice "Base de la rama: `hefesto/develop`", pero el worktree está en `feature/integracion-ensayo-6dic` sobre `7697437`.
    **Corrección:** añadir como paso 0 `git merge-base --is-ancestor hefesto/develop HEAD` (o el SHA exacto medido) y abortar si no coincide.

CRITICA: OBJECIONES
