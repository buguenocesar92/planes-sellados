Ya revisé el plan contra el código real del kit (`compose.yaml`, `scripts/*.py`, `coolify-check.sh`, `VALIDACION.txt`, `CATALOGO.md`). El plan es una plantilla pensada para kits con base de datos, pero este kit es solo configuración. Las objeciones:

1. **La Tarea 2 da por hecho una base de datos y volúmenes que el kit no tiene.** El README dice «no utiliza PostgreSQL… sin BD» (`README.md:5`), y `compose.yaml` no tiene volúmenes con nombre: solo el bind `./ops:/ops:ro` (`compose.yaml:29`). `backup.py` copia cinco archivos de configuración (`scripts/common.py:4`, `scripts/backup.py:8-9`). Pedir `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`, más la salida de la «base sintética», empuja al implementador a levantar un contenedor de base que no prueba nada del kit.
   **Corrección:** reescribir la Tarea 2 como un ensayo de configuración, sin Docker:
   - copia temporal con un `.env` sintético en el formato de `configure.py:9` (`BASIC_AUTH_HASH='$2b$12$'+53 caracteres de relleno`);
   - correr `python3 scripts/backup.py` y luego `check_backup.py` sobre el respaldo;
   - alterar un byte de una copia y exigir que `check_backup.py` falle;
   - restaurar en una carpeta nueva y comparar el sha256 de las cinco rutas de `CONFIG`;
   - comprobar que restaurar sobre una carpeta que ya existe falla.
   
   La salida exacta debe ser `backed_files=5`, `corrupt_rejected=1`, `restored_files=5`, `existing_dest_rejected=1`. Hay que quitar el ensayo de «## Docker permitido» y dejar Docker solo para `docker compose … config`.

2. **El «contrato común» choca con el código y el plan no dice qué hacer.**
   - `.env` se respalda en claro (`common.py:4`, `backup.py:9`), lo que viola «el `.env` nunca sale en claro».
   - `check_backup.py` y `verify()` terminan con `SystemExit('texto')`, que siempre sale con código 1. No existen los códigos 2 y 4 (`common.py:8-12`, `check_backup.py:1-3`).
   - Falta `scripts/restore.py`. Lo que existe es `restore_config.py`, con argumentos posicionales y sin `--confirmar` (`restore_config.py:4`), y no escribe `restore-report.json`.
   - El manifest no tiene `software` ni `base` (`backup.py:10`).
   
   La frase «solo si un defecto real impide el contrato» deja al implementador entre no hacer nada y reescribirlo todo.
   **Corrección:** decidirlo explícitamente en el plan. Lo mínimo que propongo:
   - (a) mantener `restore_config.py` y que el ensayo y el catálogo lo nombren a él, no a `restore.py`;
   - (b) declarar como límite documentado en `deploy/README.md` y en el catálogo que el respaldo contiene el `.env` en claro (hash bcrypt) con permisos 0700/0600 y debe guardarse cifrado fuera del host, o bien cifrarlo con age, especificando cómo;
   - (c) dejar los códigos de salida 0/1/2/4 como fuera de alcance, o especificar el cambio exacto en `common.py` con su test.

3. **La verificación de la Tarea 2 apunta a un archivo inexistente y se puede pasar en falso.** La regla `grep -cE "scripts/(backup|check_backup|restore)\.py" … -ge 3` obliga a nombrar `scripts/restore.py`, que no existe, y además la cumplen tres comentarios. Que la salida «contenga» las líneas no lo comprueba nadie: `verificar.sh` solo guarda el código de salida.
   **Corrección:** encadenar en el mismo comando `… bash tests/ensayo-restauracion.sh | tee /dev/stderr | grep -qx 'restored_files=5'`, una vez por cada línea, y quitar el conteo con grep.

4. **En la Tarea 1, `$TMP_ENV` no está definido dentro del comando de `verificar.sh`.**
   **Corrección:** poner el comando autocontenido: `'T=$(mktemp); sed -E "s/^([A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example >"$T"; bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q; rc=$?; rm -f "$T"; exit $rc'`.

5. **En la Tarea 1 no está verificado que Coolify acepte `include:`.** La forma (A) cambia la receta, pero `coolify-check.sh:18` solo revisa `compose.yaml` en la raíz.
   **Corrección:** indicar que en Coolify se despliega `compose.yaml` de la raíz, o añadir `deploy/compose.yaml` a `compose_files` en `coolify-check.sh` y hacer que `bash tests/coolify-check-test.sh` siga en verde. Además, `deploy/README.md` debe explicar que en Coolify los `$` de `BASIC_AUTH_HASH` se escriben como `$$` (`README.md:36`).

6. **En la Tarea 3 el test del catálogo es débil y no se usan las fuentes que ya están en el repo.**
   - `'licencia'` y `'estado:'` sin anclar los cumplen un comentario o una clave anidada cualquiera.
   - Ya existen `CATALOGO.md` (con propósito, stack y pendientes) y `LICENSE-OpenSpeedTest.md`.
   
   **Corrección:** exigir que la licencia y el digest salgan de `LICENSE-OpenSpeedTest.md` y de `compose.yaml:3,20`, y que se trasladen los pendientes de `CATALOGO.md:4`. Anclar las claves (`'^[[:space:]]+licencia:'`, `'^[[:space:]]+estado: no-desplegado'`) y comprobar que el digest de `compose.yaml` aparece en `catalogo.yaml`. `ensayo_resultado` tiene que usar las líneas de la objeción 1.

7. **La Tarea 4 se contradice: no hay ningún workflow** (no hay archivos en `.github/workflows/`). «Copia el de gokapi» y «no toques el job trivy» chocan, y los pasos propios de gokapi (sus scripts y su ensayo) romperían esta CI.
   **Corrección:** listar los pasos exactos del workflow nuevo:
   - `permissions: contents: read`;
   - shellcheck y `bash -n` sobre `tests/*.sh` y `scripts/*.sh`;
   - `python3 -m py_compile scripts/*.py`;
   - `bats tests/receta.bats`;
   - render de `deploy/compose.yaml` con la plantilla;
   - `bash tests/coolify-check-test.sh`, que ya existe y nadie corre;
   - gitleaks 8.18.4 con su checksum;
   - trivy sobre las dos imágenes fijadas por digest, solo si viene en la referencia.
   
   Agregar un test que verifique que el YAML parsea.

8. **`VALIDACION.txt` dice «No se ejecutó Docker…»** (`VALIDACION.txt:1`). El plan pide «actualizar» sin decir si se reemplaza o se agrega.
   **Corrección:** agregar una línea fechada «2026-12-06: ensayo de respaldo de configuración: <líneas reales>» y conservar el texto anterior, porque sigue siendo cierto para HTTP y la medición.

CRITICA: OBJECIONES
