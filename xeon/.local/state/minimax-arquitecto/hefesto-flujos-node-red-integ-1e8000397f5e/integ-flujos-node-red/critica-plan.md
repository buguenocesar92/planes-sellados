Plan leído y contrastado con el código del kit. Lo central: el plan sale de una plantilla pensada para kits con base de datos y no encaja con este, que es Node-RED y solo guarda un volumen. Tal como está, el implementador tendría que forzar o inventar evidencia en las Tareas 1, 2 y 3.

1. **Tarea 2: el ensayo exige filas de base de datos y este kit no tiene base.** El README dice «No requiere Supabase ni otra base externa» (`README.md:6`). `scripts/backup.py:10` solo empaqueta el volumen `data` con `filetools`, y el compose no tiene ningún servicio de base (`compose.yaml:1-48`). Pero la verificación de la Tarea 2 (`plan.md:137-138`) pide que la salida contenga `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`. Para pasar, el implementador tendría que imprimir líneas sin sentido o inventar una «base sintética», es decir, fabricar evidencia.
   **Corrección:** quitar las tres líneas de filas para este kit. El ensayo debe:
   - correr `initialize`;
   - sembrar con `filetools` el archivo `/files/ensayo-testigo.txt` con un contenido aleatorio (nonce);
   - correr `backup.py` y `check_backup.py`;
   - vaciar el volumen con `filetools` usando `find /files -mindepth 1 -delete`, sin volver a correr `initialize`, porque repoblaría el volumen y `restore.py:19-20` se negaría a restaurar;
   - correr `restore.py` y comprobar con `sha256sum` que vuelven el testigo y `flows.json`.

   Debe imprimir exactamente `seeded_files=1`, `files_after_wipe=0` y `restored_files=2 (data)`, y la verificación debe exigir esas tres cadenas. `catalogo.ensayo_resultado` debe usar esas mismas líneas.

2. **Tarea 2: riesgo de borrar el volumen real de producción en el host.** El volumen tiene nombre fijo `name: ${VOLUME_PREFIX:-hefesto-flujos}-data` (`compose.yaml:51`) y no depende del nombre de proyecto. Si el `.env` sintético no define `VOLUME_PREFIX`, el ensayo usaría `hefesto-flujos-data`, el mismo volumen de cualquier instancia local. El paso de vaciado lo borraría.
   **Corrección:** hacer obligatorio en el ensayo:
   - `VOLUME_PREFIX=ensayo-flujos-$$` y `COMPOSE_PROJECT_NAME=ensayo-flujos-$$` en el `.env` sintético y exportados;
   - antes de cualquier `run` o borrado, una comprobación que aborte si `docker compose config --volumes` o el nombre renderizado no empieza por `ensayo-flujos-$$`;
   - en el `trap`: `docker compose down -v --remove-orphans` más `docker volume rm ensayo-flujos-$$-data`.

   Añadir a la verificación de la Tarea 2: `grep -q 'VOLUME_PREFIX=ensayo-' tests/ensayo-restauracion.sh`.

3. **Tarea 2: el «contrato común» choca con el código y no tiene ningún test.**
   - `restore.py` no tiene `--confirmar` ni escribe `restore-report.json` (`scripts/restore.py:5` y `:23`).
   - `check_backup.py` sale siempre con código 1 (`SystemExit(str)`, `scripts/check_backup.py:10-11`); no existen las salidas 2 y 4.
   - `backup.py` copia el `.env` en claro (`scripts/backup.py:11`) y el manifiesto no trae ni `software` ni `base`.

   La frase «si algo falta, corrección mínima» deja al implementador entre no tocar nada, que contradice el contrato, o reescribir los scripts, que el plan prohíbe, y además añadir cifrado age sin ningún test. Cualquiera de las dos opciones pasa las verificaciones actuales.
   **Corrección:** decidirlo de forma explícita. Opción A, recomendada: declarar estas desviaciones como deuda conocida en `deploy/README.md` y en el catálogo (`respaldo.desviaciones: [...]`) y no tocar los scripts. Opción B: si se cambian, que la Tarea 2 traiga tests bats completos en `tests/contrato-respaldo.bats` (sin Docker, con un respaldo sintético en un directorio temporal) que comprueben:
   - `check_backup.py` sale 2 con un hash alterado y 1 sin argumentos;
   - `restore.py` sin `--confirmar CONFIRMAR_RESTAURACION` sale distinto de 0 antes de llamar a Docker;
   - el manifiesto lleva `software` y `base`.

   Con la opción B también hay que actualizar `deploy/README.md:10`, `README.md:44` y `docs/RESTORE.md` para la nueva forma de uso.

4. **Tarea 1: el `deploy/compose.yaml` del kit no tiene ninguna de las formas A, B o C, y el test de la plantilla falla.** Es una copia idéntica de la raíz con binds `./ops` y `./examples` (`deploy/compose.yaml:7` y `:37`), no `../`. Con `-f deploy/compose.yaml`, esas rutas apuntan a `deploy/ops` y `deploy/examples`, que no existen. `docker compose config -q` no lo detecta, así que la verificación de la Tarea 1 pasaría con una receta rota. El primer test de la plantilla (forma A, dos líneas, `plan.md:93-96`) falla. El diff de la forma B (`plan.md:87`) tampoco sirve aquí: la regex `[A-Za-z0-9_.-]+` no admite `/`, así que no cubre `./ops/settings.js:`, y tampoco cubre la lista en línea de la línea 7. «Se conserva la que ya tenga el kit» no tiene respuesta posible.
   **Corrección:** ordenar la forma A: reemplazar `deploy/compose.yaml` por `include:` y `  - ../compose.yaml`. Añadir a `tests/receta.bats` un test que demuestre que las rutas se resuelven a la raíz del repo:
   ```bash
   @test "deploy/compose.yaml resuelve los binds dentro de la raíz" {
     tmp="$(mktemp)"; sed -E 's/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/' "$RAIZ/deploy/.env.example" > "$tmp"
     run docker compose --env-file "$tmp" -f "$RAIZ/deploy/compose.yaml" config --format json
     rm -f "$tmp"; [ "$status" -eq 0 ]
     echo "$output" | jq -e --arg r "$RAIZ/ops" '[.services[].volumes[]?|select(.type=="bind")|.source]|all(startswith($r) or startswith($r|sub("/ops$";"/examples")))'
   }
   ```
   Además, verificar que Coolify acepta `include` en la versión del VPS. Si no se puede comprobar, el README debe mantener `compose.yaml` en la raíz como archivo para Coolify, como ya dice `README.md:33`, y `deploy/README.md:5` debe corregirse para que no contradiga eso.

5. **Tarea 1: `deploy/.env.example` hoy trae valores y el plan no ordena vaciarlos.** Las seis líneas tienen valor, por ejemplo `NR_CREDENTIAL_SECRET=REEMPLAZAR_SECRETO_ALEATORIO` (`deploy/.env.example:1-6`). El test 2 de la plantilla falla, y «completar, no reescribir» invita a no tocarlo.
   **Corrección:** ordenar de forma explícita «vaciar todos los valores (`VAR=`) conservando los seis nombres». Los opcionales caen a su valor por defecto con `:-` (`compose.yaml:20`, `:22` y `:51`). Mover a `deploy/README.md` la indicación de que `VOLUME_PREFIX` debe ser único por cliente.

6. **Tarea 1: `TMP_ENV` en la verificación no está definido.** El comando de `plan.md:113` usa `"$TMP_ENV"`, pero no dice dónde se crea. Si `verificar.sh` corre el comando en un shell aparte, la variable llega vacía.
   **Corrección:** poner el comando completo y autocontenido:
   `bash $S/verificar.sh integ-flujos-node-red 1 'T=$(mktemp) && sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*\$/\1__PLACEHOLDER__/" deploy/.env.example > "$T" && bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q; r=$?; rm -f "$T"; exit $r'`
   Añadir también `bash scripts/coolify-check.sh`, que ya existe y comprueba el contrato de Coolify (`scripts/coolify-check.sh:1-18`).

7. **Tarea 3: las claves del catálogo actual chocan con las que exige el test, y el test pasa aunque el catálogo esté mal.**
   - `catalogo.yaml:1-5` usa `nombre`, `estado: integrado`, `url: pendiente-de-url-coolify` y `recipe:`. El test pide `^receta:` y `^software:`, que no existen, y «conserva su estructura y claves» lo impide.
   - Los patrones `estado:` y `url:` ya coinciden con las claves de primer nivel, y `licencia` coincide con cualquier texto. Esas comprobaciones pasan aunque falte el bloque `despliegue`.
   - Quedarían dos estados contradictorios: `estado: integrado` y `despliegue.estado: no-desplegado`.

   **Corrección:** decidir el esquema. Recomiendo la forma de gokapi: renombrar `recipe` a `receta`, mover `estado` y `url` dentro de `despliegue:` y añadir `software: {nombre: Node-RED, version: 5.0.8, imagen: nodered/node-red:5.0.8@sha256:b5adb6c9…}` y `licencia: Apache-2.0` (verificar contra `LICENSE-Node-RED.txt`). Cambiar el test por un parseo real:
   ```bash
   python3 -c 'import yaml,sys;d=yaml.safe_load(open(sys.argv[1]));assert d["software"]["version"]=="5.0.8";assert d["licencia"];assert d["receta"];assert d["respaldo"]["ensayo"]=="tests/ensayo-restauracion.sh";assert "restored_files=" in d["respaldo"]["ensayo_resultado"];assert d["despliegue"]["estado"]=="no-desplegado";assert d["despliegue"]["url"] is None' "$RAIZ/catalogo.yaml"
   ```
   Antes, comprobar con `grep -r catalogo` que ningún consumidor (portal o bundle) lee la clave `recipe`. Si alguno la lee, conservarla además de `receta`.

8. **Tarea 4: copiar el workflow de gokapi sin adaptarlo.** Ese workflow probablemente referencia servicios, archivos o el ensayo propios de gokapi. «Copia y añade bats» puede dejar una CI que falle o que no pruebe nada de este kit.
   **Corrección:** especificar los pasos exactos:
   - checkout;
   - `bash -n tests/*.sh scripts/*.sh` y `shellcheck -S warning tests/*.sh scripts/*.sh`;
   - `python3 -m py_compile scripts/*.py`;
   - instalar bats y correr `bats tests/receta.bats`;
   - `bash scripts/coolify-check.sh`;
   - gitleaks 8.18.4;
   - `permissions: contents: read`;
   - quitar todo paso que nombre gokapi.

   Añadir a la verificación: `! grep -ri gokapi .github/workflows/`.

9. **Tarea 2: la verificación estática se cumple sin probar nada.** `grep -c "scripts/(backup|check_backup|restore)\.py" -ge 3` lo satisface un comentario. El ensayo además debe comprobar algo de forma negativa.
   **Corrección:** que el ensayo también compruebe que `check_backup.py` falla tras alterar un byte de `files.tar.gz` en una copia del respaldo (salida distinta de 0) y que imprima `tamper_rejected=1`. Exigir esa cadena en la verificación.

10. **Menores:**
    - `VALIDACION.txt` «si existe» no existe hoy (`plan.md:28`). Decidir si se crea; si no, quitar la mención.
    - El ensayo no debe usar el override `compose.rehearsal.yaml` (red `internal: true`, `compose.rehearsal.yaml:5-7`) salvo que se diga, porque bloquea la descarga de imágenes. Indicar que se haga `docker compose pull` antes de vaciar el volumen.
    - `backup.py` escribe en `<copia>/backups/`, que queda dentro del directorio temporal del ensayo. Confirmar que el `trap` lo borra porque contiene el `.env` sintético en claro.

CRITICA: OBJECIONES
