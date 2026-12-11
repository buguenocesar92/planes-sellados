# Revisión ronda 1: langfuse-kit

**Resumen:** la parte de solo PostgreSQL está verificada de punta a punta con el ensayo real. Pero el respaldo completo, que es el modo por defecto, falla siempre y deja Langfuse detenido. Además, el último commit no tiene evidencia de verificación.

Cumplen el plan y quedan contrastados con el diff:
- Las tres guardas copiadas byte a byte, con sus SHA fijados en `scripts/coolify-check.sh`.
- `ops/preflight.sh`, que rechaza por variable y exige una CA saneada y fresca.
- El checker llama al verificador canónico por subproceso.
- `deploy/compose.yaml` idéntico al de la raíz (`cmp`).
- `deploy/.env.example` solo con nombres.
- La firma se verifica antes de descifrar y antes de `pg_restore`.
- Destino ocupado sale con código 5 y queda auditado.
- `extraer_tar.py` usa `dir_fd`, `O_NOFOLLOW` y `O_EXCL`.
- `gitleaks` sin hallazgos.
- No se tocaron `LICENCIAS.md`, `README.md`, `VERSION.md` ni el `.env.example` de la raíz.

## CAMBIOS

1. **`scripts/backup-langfuse.sh:429-430`: el respaldo completo está roto y deja el servicio caído.**
   - **Qué pasa:** se usa `"${carga}/clickhouse.tar.gz"` y `"${carga}/minio.tar.gz"`, pero `carga` no existe dentro de `main`; la variable global es `CARGA`. Con `set -u` el script muere por "unbound variable" justo después de `compose stop langfuse-worker langfuse-web clickhouse minio`. Un error de variable sin definir no dispara la trampa `ERR`, así que nadie vuelve a levantar los servicios.
   - **Por qué no lo detectó nada:** el ensayo solo prueba `--solo-postgres`.
   - **Corrección:** cambiar a `"${CARGA}/clickhouse.tar.gz"` y `"${CARGA}/minio.tar.gz"`. Añadir un test en bats que ejecute la rama sin `--solo-postgres` con `docker`/`compose` falsos (stubs) en el `PATH`, o al menos `bash -n` más un `grep` que impida `${carga}` en `main`. Ese test tiene que fallar con el código actual.
   - **Además:** que un fallo entre `compose stop` y `compose up -d` siempre vuelva a levantar los servicios. Basta con que la trampa `EXIT` llame a `compose up -d` mientras un indicador `SERVICIOS_DETENIDOS=1` esté activo.

2. **`verificacion.txt` no cubre el commit `a1c6314` (11:13).**
   - **Qué pasa:** la última corrida de `bats tests/` es de las 10:56 y tiene 76 tests. No incluye `tests/symlinks_volumen.bats` (7 tests) ni los cambios en `scripts/archivar_volumen.sh` y `scripts/backup-langfuse.sh`. La evidencia final no corresponde al HEAD.
   - **Corrección:** volver a correr con `verificar.sh langfuse-kit final` los cuatro comandos de la verificación final (`bats tests/`, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .` y `gitleaks …`) sobre el HEAD final. La suite tiene que mostrar los tests de `symlinks_volumen.bats`.

3. **`scripts/restore-langfuse.sh:447`: `--confirmar` acepta cualquier valor no vacío.**
   - **Qué pasa:** el plan exige `--confirmar CONFIRMAR_RESTAURACION`, pero `--confirmar x` también pasa. Y `--confirmar` sin argumento rompe con "unbound" (código 1) en vez del código 2 de uso.
   - **Corrección:**
     - En la línea 435: `--confirmar) [ $# -ge 2 ] || { uso >&2; exit "${SALIDA_USO}"; }; CONFIRMAR="$2"; shift 2 ;;`.
     - En la línea 447: `if [ "${CONFIRMAR}" != "CONFIRMAR_RESTAURACION" ]; then …`.
     - En `tests/restaurar.bats`, un caso con `--confirmar otro` que espere un estado distinto de 0 y que el mensaje mencione `--confirmar`.

4. **`scripts/restore-langfuse.sh:403-424`: se perdió la puerta de destino vacío para los volúmenes de ClickHouse y MinIO.**
   - **Qué pasa:** el código anterior se negaba si el volumen ya tenía datos y no había `--force`. Ahora `restaurar_volumen` extrae encima del volumen existente y mezcla datos viejos con los restaurados.
   - **Corrección:** antes de extraer, comprobar si el volumen está vacío con `docker run --rm -v "${volumen}:/v:ro" "${IMG_TAR}" sh -c 'ls -A /v | head -n1'`.
     - Si tiene contenido y no hay `--force`: `auditar "aborto_destino_ocupado" "volumen ${volumen}"` y `exit "${SALIDA_OCUPADO}"`.
     - Esa comprobación de los dos volúmenes tiene que hacerse antes de `restaurar_postgres` (junto a la línea 481), para no dejar PostgreSQL restaurado y los volúmenes a medias.

5. **`scripts/restore-langfuse.sh:421-423`: la restauración de volúmenes no conserva dueño ni permisos.**
   - **Qué pasa:** `extraer_tar.py` crea los ficheros con el UID del operador y los directorios con 0755. Después, el `tar` del contenedor copia ese UID. ClickHouse corre como UID 101, así que tras una restauración completa puede no arrancar. Este camino no se prueba en ningún sitio.
   - **Corrección:** que el `tar` dentro del contenedor termine con un `chown -R` al dueño que tenía la raíz del volumen. Por ejemplo `sh -c 'tar -xf - -C /destino && chown -R "$(stat -c %u:%g /destino)" /destino'`, con la raíz del volumen creada por la imagen del servicio. Si no se hace, dejar escrito en `docs`/`catalogo` que la restauración completa no está ensayada.

6. **`scripts/restore-langfuse.sh:478-481`: la puerta de destino ocupado corre después de detener los servicios.**
   - **Qué pasa:** en producción, el caso normal (base ocupada) sale con código 5 y deja `langfuse-web`, el worker, ClickHouse y MinIO detenidos.
   - **Corrección:** mover `verificar_destino_libre` (y la comprobación de volúmenes del punto 4) antes de `compose stop …` (línea 478). Esa función solo necesita `postgres`, y ya lo levanta ella misma.

7. **`tests/contrato_respaldo.bats:15,66-132`: los tests usan la clave privada real del operador y se saltan si no está.**
   - **Qué pasa:** el plan (Tarea 5, puntos a y d) pide firmar con una clave temporal. Ahora mismo:
     - se firman manifiestos sintéticos con la clave de producción, que es justo la que la restauración da por buena;
     - sin esa clave, 6 tests terminan en `skip` y la suite sale en verde sin probar nada.
   - **Corrección:** en `setup`, generar un par Ed25519 temporal con `openssl genpkey -algorithm ED25519`. Copiar `scripts/` y `certs/` a `${TMP}/kit`, poner ahí la pública temporal como `certs/respaldo-firma.pub` y ejecutar `check_backup.py`/`respaldo_firma.py` desde esa copia. Nada de `skip`. No añadir una variable de entorno que cambie la clave pública fijada en los scripts reales.
   - **Además:** que `ensayo_respaldo.sh` haga lo mismo y no lea `~/.config/hefesto/…`.

8. **`catalogo.yaml:131-136` y `deploy/README.md:149-153`: la limitación conocida quedó desactualizada.**
   - **Qué pasa:** los dos dicen que la restauración del volumen de ClickHouse "se rechaza" por los enlaces simbólicos. Después de `a1c6314` el respaldo resuelve los enlaces al empaquetar. El catálogo, que es la fuente del portal, contradice el código.
   - **Corrección:** reescribir ambos párrafos según el comportamiento real: enlaces dentro del volumen resueltos al empaquetar, enlaces hacia fuera rechazados con código 3, y restauración completa sin ensayo real si sigue así.

9. **`catalogo.yaml:65-70`: el componente BusyBox no es real.**
   - **Qué pasa:** el kit no usa BusyBox. `IMG_TAR` es la imagen de PostgreSQL fijada (`scripts/backup-langfuse.sh:126`). El plan dice "sin inventar".
   - **Corrección:** quitar el componente BusyBox, o cambiarlo por una nota de que el archivado usa la misma imagen de PostgreSQL.

10. **`deploy/README.md:33` y `:78`: instrucciones contradictorias sobre `SALT` y `ENCRYPTION_KEY`.**
    - **Qué pasa:** el README dice que "no van en el despliegue", pero `deploy/compose.yaml` aborta sin ellos (`${SALT:?}`, `${ENCRYPTION_KEY:?}`) y `deploy/.env.example` los lista. Un operador que lo siga al pie de la letra no puede arrancar el servicio.
    - **Corrección:** decir que van como secretos del recurso en Coolify y que además se guarda una copia aparte, en el gestor de secretos del cliente. De paso, corregir la errata "despliegue:Derived de ellos" en la línea 33.

11. **`docs/05-RESPALDOS-Y-RESTAURACION.md:90-119`: cambio fuera de alcance.**
    - **Qué pasa:** el plan dice "no tocar los `docs/` que no se citan en una tarea", y `docs/05` no se cita en ninguna.
    - **Corrección:** revertir ese bloque. Ese contenido ya cabe en `deploy/README.md` (punto 8). Si el arquitecto quiere conservar `archivar_volumen.sh` y su doc, que lo apruebe en "Correcciones del plan".

12. **`.gitleaks.toml:34-37`: el allowlist se amplió sin justificación y el anclaje no hace lo que dice.**
    - **Qué pasa:** el diagnóstico del plan registra un único hallazgo (`docs/04`), así que las cuatro entradas `CAMBIAR-…$` amplían el allowlist sin motivo. Además, el comentario promete que un secreto "con el mismo prefijo" no pasa, pero la regex solo ancla el final: un secreto que termine en ese texto sí pasaría.
    - **Corrección:** eliminar las cuatro entradas. Si `gitleaks` vuelve a marcarlas, anclarlas por los dos extremos (`^…$`) y anotar en el plan cuál regla las detecta.

13. **`scripts/ensayo_respaldo.sh:186`: un rango de red inválido.**
    - **Qué pasa:** `"10.256.0.0/16"` no es una red válida, y `ipaddress.ip_network` lanza `ValueError` si `10.255.0.0/16` se agota. El ensayo moriría con un traceback en vez de probar `172.31.0.0/16`.
    - **Corrección:** cambiarlo por `"10.254.0.0/16"`.

14. **Ruta por omisión de la clave privada inconsistente.**
    - **Qué pasa:** el plan fija `~/.config/hefesto/langfuse-respaldo-firma.pem`. El código usa `respaldo-firma-llave.pem` (`scripts/backup-langfuse.sh:109`, `scripts/ensayo_respaldo.sh`, `tests/contrato_respaldo.bats:15`) y `certs/respaldo-firma.pub:13-15` documenta `firma_ed25519.pem`.
    - **Corrección:** unificar las tres en la ruta del plan.

**Nota que no bloquea:** el plan pedía firmar con `cryptography` y se firma con `openssl pkeyutl -rawin`. Es Ed25519 correcto sobre los bytes exactos, así que lo acepto.

**Pendiente en la evidencia:** `verificacion.txt` no tiene ninguna corrida `--rojo`. La Corrección 2 del plan explica que la evidencia se regrabó desde cero, así que no queda constancia de que los tests fallaran antes de la implementación.

VEREDICTO: CAMBIOS
