Revisé el plan contra el kit real en `hefesto/main`, que es el mismo commit que `HEAD` (7401bd8). El plan sale de una plantilla pensada para kits con base de datos y scripts en Python. Este kit es Kopia: no tiene base de datos, no tiene Python y su contrato de respaldo está en shell. Las Tareas 2 y 4 y la verificación final, tal como están escritas, no se pueden cumplir. Si el implementador las sigue al pie de la letra, tendrá que inventarse archivos `.py` para que los comandos pasen.

**Objeciones**

1. **La Tarea 2 apunta a archivos que no existen.** Pide llamar a `scripts/backup.py`, `check_backup.py` y `restore.py`. En el repo no hay ningún `*.py`: el contrato real es `scripts/crear-repositorio.sh`, `scripts/respaldar.sh`, `scripts/restaurar.sh` y `scripts/verificar.sh`, con `scripts/lib.sh` como base.
   - **Corrección:** reescribir el contrato de la Tarea 2 sobre esos scripts. Los códigos de salida reales son:
     - `restaurar.sh`: 0 si restaura, 1 si falla; con destino ocupado y sin `--force` también sale con 1 (`restaurar.sh:152-173`).
     - `verificar.sh`: 0, 1, 2 o 3.
     - En lugar de `manifest.json` existe `manifiestos/<corrida>.manifiesto.json` con su `.sha256` (`lib.sh:189-202`).
   - Quitar `--confirmar CONFIRMAR_RESTAURACION`, `restore-report.json` y "check_backup sale 4", que no existen en este kit.
   - Quitar toda mención a `backup.py`, `check_backup.py` y `restore.py`.

2. **El kit tiene un defecto que impide respaldar y restaurar en el modo por defecto, y el plan no lo menciona.** `kopia()` (`scripts/lib.sh:154-165`) hace `docker run --rm` montando solo `/app/config` y `/app/cache`.
   - `respaldar.sh:140` pasa a `kopia snapshot create` rutas del host que no existen dentro del contenedor.
   - `restaurar.sh:210` restaura dentro de un contenedor efímero, y lo restaurado se pierde.
   - El ensayo no puede salir 0 honestamente sin arreglar esto.
   - **Corrección:** añadir a la Tarea 2 un arreglo mínimo, con su test bats que simule `docker` como hace `tests/lib.bats`:
     - montar cada `--fuente` en `respaldar.sh` como `-v "$f:$f:ro"`;
     - montar el destino en `restaurar.sh` como `-v "$DESTINO:$DESTINO"`;
     - pasar los montajes con una variable o argumento de `kopia()`, sin cambiar las llamadas que ya existen.
   - El test debe comprobar que aparece `-v /ruta:/ruta:ro`, y debe fallar antes del arreglo.

3. **Las salidas que exige el ensayo hablan de una base de datos que no existe.** El plan pide imprimir `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1`.
   - **Corrección:** la salida exacta debe ser `seeded_files=<n>`, `files_after_wipe=0`, `restored_files=<n>` y `sha256_match=1`. Esta última sale de comparar el sha256 de cada archivo sembrado con el restaurado.
   - El ensayo debe usar `crear-repositorio.sh`, `respaldar.sh --fuente <dir>` y `restaurar.sh <id> <destino-vacío>` del kit, nunca `kopia` directo.
   - Hay que fijar `KOPIA_STORAGE_TYPE=filesystem` con `KOPIA_FILESYSTEM_PATH=/app/config/repo-ensayo`, dentro del volumen efímero. Si no, la ruta tampoco está montada, por el mismo problema del punto 2.
   - Las verificaciones de la Tarea 2 deben buscar esas cadenas, no las de filas de tabla.

4. **El ensayo puede tocar volúmenes reales del host.** `kopia()` usa `${VOLUME_PREFIX:-hefesto}-kopia-config` y `-kopia-cache` (`lib.sh:158-159`). Si el ensayo no fija el prefijo, monta los volúmenes `hefesto-kopia-*` de producción o de otras pruebas, y puede crear o conectar un repositorio ahí.
   - Además, los `docker run --rm` de `kopia()` crean contenedores sin nombre, cosa que contradice la regla "nombre con `ensayo-`" de `## Docker permitido`.
   - **Corrección:**
     - exigir `VOLUME_PREFIX=ensayo-kopia-$$` en el `.env` sintético;
     - el `trap` hace `docker volume rm` solo de `ensayo-kopia-$$-kopia-{config,cache}`;
     - un test previo comprueba que el ensayo nunca contiene la cadena `hefesto-kopia`;
     - en `## Docker permitido`, aceptar contenedores efímeros sin nombre de `kopia()` con `--rm`, siempre que lleven volúmenes `ensayo-*`.

5. **La prueba de cifrado de la zona sensible queda sin definir.** El plan exige que restaurar con una clave incorrecta falle, pero no dice cómo. En Kopia el cifrado lo da `KOPIA_PASSWORD`.
   - **Corrección:** el ensayo repite `restaurar.sh` con otra `KOPIA_PASSWORD` sobre un destino vacío nuevo. Debe salir distinto de 0, dejar el destino sin archivos e imprimir `wrong_password_rc=<n≠0>`.
   - La `KOPIA_PASSWORD` sintética se genera con `openssl rand` en cada corrida y nunca se imprime.

6. **Las verificaciones fallan siempre o premian archivos falsos.**
   - `python3 -m py_compile scripts/*.py` (Tarea 2, línea 139, y verificación final, línea 167) falla siempre porque el glob no encuentra nada.
   - `grep -cE "scripts/(backup|check_backup|restore)\.py" ... -ge 3` obliga a escribir referencias a archivos inexistentes.
   - **Corrección:**
     - cambiar ambos por `bash -n scripts/*.sh tests/*.sh && shellcheck -S warning scripts/*.sh tests/*.sh`;
     - cambiar el conteo por `grep -cE 'scripts/(crear-repositorio|respaldar|restaurar)\.sh' tests/ensayo-restauracion.sh` con mínimo 3.

7. **La verificación final no corre los tests que ya existen.** Solo ejecuta `bats tests/receta.bats`, así que un cambio en `lib.sh` (punto 2) podría romper `tests/lib.bats` o `tests/coolify-check.bats` sin que nadie lo vea.
   - **Corrección:** la verificación final pasa a ser `bats tests/ && bash scripts/coolify-check.sh`. El chequeo de Coolify garantiza que no aparezcan `ports`, binds fuera del kit ni `name:` en la raíz.

8. **Tarea 4: el diagnóstico es ambiguo y la copia de gokapi no sirve.** Dice `workflows: ```, que en realidad significa que no hay ninguno: el repo no tiene `.github/`. Copiar el workflow de gokapi metería pasos de Python o de base de datos que aquí no aplican. Además no está comprobado que `hefesto/main` de gokapi tenga `.github/workflows/ci.yml`: el subagente solo lo vio en otra rama y no pudo leer `hefesto/main` sin git.
   - **Corrección:** escribir el contenido exacto de `.github/workflows/ci.yml`:
     - `permissions: contents: read`;
     - job `checks` con `bash -n` y `shellcheck -S warning` sobre `scripts/*.sh tests/*.sh`;
     - `bats tests/`;
     - `bash scripts/coolify-check.sh`;
     - render de `docker compose --env-file <plantilla con __PLACEHOLDER__> -f deploy/compose.yaml config -q`;
     - `gitleaks` 8.18.4 fijado por versión, descargado y verificado con checksum.
   - Quitar las menciones al job `trivy`, que no existe.

9. **Tarea 1: faltan variables en la receta.**
   - `VOLUME_PREFIX` se usa en `compose.yaml:134-139` y en `lib.sh:158`, pero no aparece en ningún `.env.example`. El README de Coolify exige usar el mismo prefijo en el servidor y en los scripts. Con la regla "las `${VAR:-x}` pueden omitirse", quedaría fuera.
   - **Corrección:** exigir `VOLUME_PREFIX=` en `deploy/.env.example`, con un test bats que lo compruebe.
   - `deploy/README.md` debe explicar que los scripts de operación leen el `.env` de la raíz (`cargar_env`), cuya plantilla es el `.env.example` raíz, y no `deploy/.env.example`.
   - Debe aclarar también si la receta cubre `compose.tls.yaml`, que pide `KOPIA_TLS_FINGERPRINT:?`. Si no lo cubre, decirlo en el README y en `## Fuera de alcance`.

10. **Hay un defecto de seguridad sin cubrir: la contraseña de ejemplo pasa el chequeo.** `crear-repositorio.sh:38` busca `cambia-esto*`, pero `.env.example` usa `cambie-esto-...` (líneas 64, 68 y 76). El chequeo nunca salta, y el repositorio puede crearse cifrado con una clave pública. Es justo el tipo de cosa que el objetivo "secretos limpios" debería atrapar.
    - **Corrección:** añadir a la Tarea 2 (o a una nueva) el cambio a `cambi[ae]-esto*` y un test bats con `docker` simulado. Con `KOPIA_PASSWORD=cambie-esto-x`, el script debe salir distinto de 0 sin llegar a llamar a `docker`. Ese test debe fallar contra el código actual.

11. **Tarea 3: el catálogo copiaría una forma que no aplica.** Copiar la forma de gokapi arrastra `respaldo.scripts` con nombres `.py`. Además, el test acepta cualquier línea con `licencia` o `estado:`, y un `ensayo_resultado` de relleno.
    - **Corrección:**
      - `respaldo.scripts` lista los cuatro `.sh` reales;
      - `software.version: 0.23.1` y la imagen con el digest de `compose.yaml:20`;
      - `licencia: Apache-2.0`, según `LICENCIAS.md:8-18` (incluye rclone, `:56-68`).
    - Endurecer el test:
      - `grep -qE '^[[:space:]]+licencia:[[:space:]]*Apache-2\.0'`;
      - `grep -qE 'ensayo_resultado:.*restored_files=[1-9].*sha256_match=1'`;
      - `grep -qE 'sha256:89fd95ee'`.

12. **Un detalle práctico del ensayo: los permisos.** El contenedor de Kopia corre como root (`VERSION.md:76-90`), así que los archivos restaurados en el host quedan de root y el `rm -rf` del `trap` puede fallar.
    - **Corrección:** el ensayo limpia el destino con `docker run --rm -v "$DEST:/d" <IMAGE_KOPIA> ...`, o pasa `--user "$(id -u):$(id -g)"` mediante la variable de montajes del punto 2. Además, el ensayo debe comprobar al salir que no quedó ningún volumen `ensayo-kopia-$$*`.

13. **Las referencias del plan no sirven.** El plan obliga a leer gokapi, kimai y listmonk, y la plantilla `_integracion-5dic/ensayo_restauracion.sh`, que existe pero es para PostgreSQL con `backup.py`. Ninguna se parece a este kit.
    - **Corrección:** quitarlas o marcarlas como "solo forma de `receta.bats` y del catálogo". La referencia del ensayo es `scripts/restaurar-desde-cero.md` y `docs/05-RESPALDOS-Y-RESTAURACION.md` del propio kit.

CRITICA: OBJECIONES
