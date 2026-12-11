La crítica está lista. Revisé el plan contra `compose.yaml`, `deploy/*`, `catalogo.yaml`, `ci.yml`, `scripts/{backup,restore,restore_db,check_backup}.py`, `scripts/kit.json`, `sql/01-supabase-app.sql`, `ops/preflight.*` y la plantilla `_integracion-5dic/ensayo_restauracion.sh`. Encontré 13 objeciones: la plantilla del ensayo no sirve para este kit sin adaptarla, y un paso de la Tarea 4 rompería la CI.

1. **Tarea 2: los nombres de las variables de base no coinciden con la plantilla.** La plantilla genera `DB_USER`/`DB_HOST`/`DB_PASSWORD` (`ensayo_restauracion.sh:52,62-65`). Este kit conecta con `POSTGRES_HOST`, `POSTGRES_USERNAME` y `POSTGRES_PASSWORD` (`compose.yaml:2,5-6`) y usa el puerto fijo `5432` (`compose.yaml:3,24`). El bucle de `ensayo_restauracion.sh:58-60` pondría `POSTGRES_HOST=ensayo_<aleatorio>`. Además `ROL_APP` caería en `ensayo_app`, mientras `sql/01-supabase-app.sql:8` crea `metabase_app` y `ops/preflight.sql:6` lo exige. El `ALTER ROLE` de la línea 152 fallaría.
   **Corrección:** fijar en el plan `ROL_APP=metabase_app`, y en el `.env` sintético `POSTGRES_HOST=127.0.0.1`, `POSTGRES_USERNAME=metabase_app` y `POSTGRES_PASSWORD=<aleatorio>`. La clave del `ALTER ROLE` se lee de `POSTGRES_PASSWORD`.

2. **Tarea 2: age no cifraría nada.** `backup.py:104` lee `AGE_RECIPIENTE`, pero la plantilla exporta `AGE_RECIPIENT` (`ensayo_restauracion.sh:79-80`). Resultado: no se genera `env.age` y el ensayo no prueba el cifrado.
   **Corrección:** exportar `AGE_RECIPIENTE`, y que el ensayo compruebe `test -f "$RESPALDO/env.age"` y que `manifest.json` tenga `"env_encriptado": true`.

3. **Tarea 2: lo de TLS queda ambiguo y además contradice a la plantilla.** El plan dice «si el kit exige TLS (`verify-full`)…». La plantilla, en cambio, fija `DB_SSLMODE=disable` (línea 67), y el bucle asigna `DB_SSLROOTCERT=ensayo_<aleatorio>`. Como el compose usa `${DB_SSLROOTCERT-…}` sin dos puntos (`compose.yaml:8`), esa basura llegaría a `PGSSLROOTCERT`. `catalogo.yaml:31-32` afirma que la prueba se hizo con `verify-full`.
   **Corrección:** decidirlo en el plan. Mi propuesta: `DB_SSLMODE=verify-full` y `DB_SSLROOTCERT=/run/supabase/ca.crt`. La CA desechable va en `certs/ca.crt` de la copia temporal. El certificado del servidor lleva `subjectAltName=IP:127.0.0.1` y se arranca `pgensayo` con `-c ssl=on -c ssl_cert_file=… -c ssl_key_file=…`. La llave debe quedar con `chmod 600` y dueño uid 70 (postgres:alpine), porque si no Postgres no arranca.

4. **Tarea 2: no dice si Metabase corre de verdad o con suplente.** `kit.json:8-13` exige `metabase` en marcha para `backup.py`. La cláusula «si la app no crea su base sin asistente web…» no resuelve el caso: Metabase sí crea su esquema sin asistente, pero pide `-Xmx2g` y 180 s de arranque (`compose.yaml:33,42`). Un implementador sin criterio no sabe qué hacer.
   **Corrección:** fijar `KIT_APP_SUPLENTE=metabase`, `KIT_VOLUMENES=""`, `KIT_RESTORE_EXTRA=""` y `KIT_COMPOSE_FIJO=no` (`backup.py:34` y `restore_db.py:33` no pasan `-f`). Declarar en la cabecera el límite: «Metabase reemplazado por suplente; se prueba la base, no la app». Si se quiere Metabase real, decirlo explícitamente con su tope de memoria.

5. **Tarea 2: se exige una salida imposible.** El plan pide imprimir «exactamente» `restored_files=<n> (<volúmenes>)`, pero este kit no respalda volúmenes: solo `public.dump`, según `kit.json:5-7`. `./certs` es un bind de solo lectura.
   **Corrección:** para este kit, imprimir `restored_files=0 (sin volúmenes)` o quitar ese requisito.

6. **Tarea 2: la salida del ensayo no se verifica de verdad.** La regla «la salida contiene `seeded_rows=1`, `tables_after_drop=0`…» nadie la comprueba: `verificar.sh` solo guarda el código de salida. La plantilla sale 0 aunque `tables_after_drop` no sea 0 (solo comprueba `FILAS`, línea 189).
   **Corrección:** que el script termine con `[ "$SEMBRADAS" = 1 ] && [ "$TRAS_BORRAR" = 0 ] && [ "$FILAS" = 1 ]`. O que la verificación sea `bash -o pipefail -c 'carga-segura … -- bash tests/ensayo-restauracion.sh | tee "$T"' && grep -qx 'seeded_rows=1' "$T" && grep -qx 'tables_after_drop=0' "$T" && grep -qx 'restored_rows=1' "$T"`.

7. **Tarea 2: el chequeo con `grep -c … -ge 3` pasa aunque los scripts nunca se llamen.** La cabecera de la plantilla ya nombra `scripts/backup.py`, `scripts/check_backup.py` y `scripts/restore.py` en comentarios (líneas 5-7), así que el conteo se cumple solo con eso.
   **Corrección:** exigir líneas de invocación ancladas: `grep -qE '^python3 scripts/backup\.py' && grep -qE '^python3 scripts/check_backup\.py' && grep -qE '^python3 scripts/restore\.py .*--confirmar CONFIRMAR_RESTAURACION'`.

8. **Tarea 2: el umbral de shellcheck es más laxo que el de la CI.** La verificación usa `shellcheck -S warning`, pero la CI corre `shellcheck -S style -x` sobre `tests/*.sh` (`ci.yml:25-26`). Un ensayo que pasa en local puede romper la CI.
   **Corrección:** usar `shellcheck -S style -x tests/ensayo-restauracion.sh`.

9. **Tarea 4: renderizar con `deploy/.env.example` rompería la CI.** Esa plantilla tiene `POSTGRES_HOST=` vacío, y `${POSTGRES_HOST:?…}` falla con vacío, no solo sin definir (`compose.yaml:2,5,6,24-28`). La CI actual ya cumple casi todo: `permissions` (`ci.yml:8-9`), shellcheck (23-26), render de `deploy/compose.yaml` (33), `bats tests/` (46) y gitleaks 8.18.4 (21,48).
   **Corrección:** declarar que la Tarea 4 no cambia `ci.yml`. Si se quiere renderizar con `deploy/.env.example`, hacerlo con el mismo `sed` a `__PLACEHOLDER__` de la Tarea 1. Quitar «`bash -n`» como añadido obligatorio: shellcheck ya valida la sintaxis.

10. **Tarea 1: `$TMP_ENV` no está definido dentro de `verificar.sh`.** Nada lo crea ni lo exporta en el comando.
    **Corrección:** poner la creación dentro del comando: `'T=$(mktemp) && sed -E "s/^([[:space:]]*[A-Za-z_][A-Za-z0-9_]*=)[[:space:]]*$/\1__PLACEHOLDER__/" deploy/.env.example > "$T" && bats tests/receta.bats && docker compose --env-file "$T" -f deploy/compose.yaml config -q; rc=$?; rm -f "$T"; exit $rc'`. Añadir a `receta.bats` un test de que `deploy/README.md` menciona `scripts/backup.py`, `scripts/restore.py` y la frecuencia: hoy el README no se verifica.

11. **Tarea 3: el catálogo ya tiene parte de lo que el plan manda añadir.** `despliegue` ya tiene `estado`, `url` y `verificado` (`catalogo.yaml:21-25`). Añadir otro `despliegue:` crea una clave YAML duplicada. Además, `respaldo.prueba` (líneas 30-34) afirma Metabase real con 173 tablas, lo que contradice un ensayo con suplente (objeción 4). Tampoco se dice cómo nombrar el digest.
    **Corrección:** «no tocar `despliegue`». Reescribir `respaldo.prueba` para que coincida con lo que realmente prueba el ensayo. Añadir `software.digest: sha256:fcf3ad4c00f303d96c63233967a24f0d0348bbb725d4704ee1961f9185674e13` (`compose.yaml:20`).

12. **Tarea 3: el test del catálogo pasa casi sin cambios.** `'licencia'`, `'estado:'` y `'url:'` ya están en el catálogo, y no se comprueba que el ensayo exista.
    **Corrección:** añadir `ruta=$(sed -nE 's/^  ensayo: *//p' "$RAIZ/catalogo.yaml"); [ -n "$ruta" ] && [ -f "$RAIZ/$ruta" ]` y `grep -qE '^  ensayo_resultado:.*restored_rows=1' "$RAIZ/catalogo.yaml"`.

13. **Diagnóstico: rama base y `VALIDACION.txt`.**
    - El plan dice «Base de la rama: `hefesto/develop`», pero el worktree está en `feature/integracion-ensayo-6dic` sobre `368b73d`, el merge del PR #3 en `main`. Hay que indicar la rama y el SHA reales sobre los que se trabaja.
    - El diagnóstico marca `VALIDACION.txt` como «FALTA», pero la Tarea 2 solo lo actualiza «si existe». Hay que decidir: crearlo con fecha, comando y salida del ensayo, o quitarlo del diagnóstico.

CRITICA: OBJECIONES
