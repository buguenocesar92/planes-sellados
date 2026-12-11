**Revisión ronda 3: openproject-kit**

Las compuertas que señalaron las rondas 1 y 2 están resueltas. La tarea 6 termina en verde con `test $? -eq 3`, y los dos escáneres salen con 0. Lo que sigue en esta revisión estaba fuera de su alcance, así que ningún ítem es `[REPETIDO]`.

Se cumplen estos puntos:
- **Guard y verificadores intactos:** `tls_destino.sh`, `verificar_base_de_datos.sh` y `estado-coolify.sh` no aparecen en `cambiados.txt`.
- **Sin cambios prohibidos:** no se tocó `.github/` y no hay secretos versionados.
- **Receta e imágenes:** `deploy/` es copia exacta de los composes de la raíz y las seis imágenes van fijadas por digest.
- **Respaldo:** sin receptor sale con código 5; el cifrado va por tubería y el verificador rechaza con 4 una pieza en claro.
- **Base de destino:** el `psql` y el `pg_restore` usan la misma base, y un fallo del conteo de tablas se trata como error.
- **Tar de adjuntos:** se valida entero antes de extraer, cada miembro se crea relativo al descriptor del destino y se rechazan symlinks y hardlinks.

**CAMBIOS**

1. **`tests/puerta_rota.py:35,40,42`: los tests de la puerta nunca llegan al stub.** `scripts_dir` es `<raíz>/scripts`, así que el stub se busca en `<raíz>/scripts/tests/stubs/guard_falla.sh`, que no existe.
   - El preflight aborta en `scripts/preflight.sh:75` ("Falta el guard de destino TLS"), no porque el guard falle o no se pueda ejecutar.
   - Los tests `tls_destino.bats:307-332` pasan por el motivo equivocado y el criterio 1(c) queda sin probar.
   - **Corrección:**
     - Construir el stub como `os.path.join(os.path.dirname(scripts_dir), "tests", "stubs", ...)`.
     - Que `puerta_rota.py` salga con 2 si el stub no existe.
     - En `tls_destino.bats`, el modo `guard_falla` debe exigir `[[ "$output" == *"destino no admisible (simulado)"* ]]`.
     - Los dos modos deben exigir `[[ "$output" != *"Falta el guard"* ]]`.

2. **`scripts/restore.sh:245-248`: el volcado descifrado queda en claro en el destino.** El script copia `${TEMPORAL}/database.dump` a `${DESTINO}/database.dump` y lo deja ahí para siempre.
   - Contradice la Tarea 4.2: se descifra "en un temporal (nunca en el destino)".
   - El volcado son datos personales (Ley 21.719).
   - Los tests lo exigen en `tests/backup_restore.bats:120` y `:337-338`.
   - **Corrección:**
     - Eliminar ese bloque de `restore.sh`.
     - En los dos tests, cambiar la aserción a `[ ! -e "$BATS_TEST_TMPDIR/destino/database.dump" ]`.
     - Demostrar el descifrado por el registro del stub, comprobando que hubo una llamada `pg_restore --exit-on-error`.

3. **`scripts/restore.sh:193-238`: el tar se valida después de restaurar la base.** La validación (paso 7) va después del `pg_restore` (paso 6).
   - Un tar con un symlink aborta con código 2 cuando la base ya está restaurada.
   - El destino queda a medias, y al reintentar la puerta lo rechaza con 5.
   - Incumple el criterio 4(c) ("se rechaza antes de escribir nada").
   - **Corrección:**
     - Separar la validación de `extraer_adjuntos` en `validar_adjuntos(origen_tar)` en `respaldo_contrato.py`, expuesta como `manifiesto.py validar <tar>`.
     - Llamarla justo después de descifrar y antes de `contar_tablas_del_destino`.
     - En `tests/restauracion_base.bats:79-95`, añadir `! grep -q 'pg_restore --exit-on-error' "$STUB_REGISTRO"`.

4. **`tests/ensayo-restauracion.sh:370-377`: el rechazo del destino ocupado no prueba la puerta de la base.** La segunda restauración reutiliza `$SANDBOX/restauracion`, que ya no está vacío.
   - El código 5 lo da la puerta del directorio (`restore.sh:101`), no la de la base.
   - Por eso `catalogo.yaml` (`respaldo.prueba`) y `deploy/README.md` afirman algo que el ensayo no demuestra.
   - **Corrección:**
     - Usar un directorio nuevo y vacío (`"$SANDBOX/restauracion-ocupada"`).
     - Capturar la salida y exigir código 5 junto con el mensaje `no esta vacio (` … `tablas en public)`.
     - Volver a ejecutar el ensayo y añadir su salida a `verificacion.txt`.

5. **`scripts/preflight.sh:37-65`: las reglas de formato no se separan por variable.** `declara_destino` aplica la regla de URI (autoridad no vacía) también a `PGCONNECT_PARAMS`/`PGCONNECT_STRING`.
   - Una conninfo legítima sin destino, como `PGCONNECT_PARAMS='sslmode=verify-full'`, se rechaza con "declara el destino".
   - El plan (Tarea 2.3) pide la regla de conninfo para `PGCONNECT_*` y la de URI solo para `DATABASE_URL`, `PGDATABASE_URL` y `DATABASE_DSN`.
   - **Corrección:**
     - Separar `declara_destino_conninfo` y `declara_destino_uri` y aplicar a cada variable la de su formato.
     - Añadir a `tests/preflight_runtime.bats` un caso con `PGCONNECT_PARAMS='sslmode=verify-full'` que exija estado 0.

6. **`catalogo.yaml` (componente alpine, línea ~56): se declara una licencia sin verificar.** El componente dice `licencia: MIT`, pero su propia nota dice "LICENCIA SIN VERIFICAR".
   - El plan pide declarar el hueco, no inventar la licencia.
   - **Corrección:**
     - Poner `licencia: null` con `licencia_estado: sin-verificar`.
     - Añadir a `tests/catalogo.bats` una comprobación: ningún componente con nota "SIN VERIFICAR" puede tener una `licencia` no nula.

7. **`tests/estado_coolify.bats:77-82`: el test "no imprime el token" no prueba nada.** El primer `run grep` se sobrescribe sin comprobarse, y solo se verifica que exista `header = `.
   - **Corrección:** usar un fichero de token 0600 con un centinela (`centinela-token-xyz`) y `COOLIFY_URL=https://127.0.0.1:9/`, y exigir `[[ "$output" != *"centinela-token-xyz"* ]]`.

8. **`tests/backup_restore.bats:246-275`: el test "la firma se verifica antes de descifrar" es vacío.** Busca `scripts/restore*.py`, que no existe (la restauración es `restore.sh`), y pasa siempre.
   - El orden correcto en `restore.sh` (líneas 79 y 126) queda sin una prueba de comportamiento.
   - **Corrección:**
     - Sustituirlo por un test que altere la envoltura (`alterar_firma`) y ejecute `restore.sh --confirmar`.
     - Exigir código 6 y `[ ! -e "$BATS_TEST_TMPDIR/destino/assets" ]`.
     - Usar un `age` de mentira en el PATH que deje constancia de sus llamadas, y exigir que no se haya invocado.

9. **`tests/ensayo-restauracion.sh:319-327`: el criterio 3(a) solo se comprueba por nombre de fichero.** El ensayo mira que no existan `database.dump` ni `assets.tar.gz`. El único test que mira el contenido (`backup_restore.bats:304`) usa un respaldo fabricado, no el de `backup.sh`.
   - **Corrección:** añadir al ensayo `! grep -rq 'Proyecto de ensayo' "$RESPALDO"` y `! grep -rq 'adjunto de ensayo' "$RESPALDO"`, con `die` si aparecen.

**Fuera del alcance del plan (no bloquean, pero César debe saberlo)**
- `compose.yaml:61-65` añade `TLS_DESTINO_SERVICIOS: db` al preflight. El plan solo permitía cambiar el digest. Está justificado (sin eso el modo local siempre se bloqueaba) y tiene test.
- El commit `985634e` toca `scripts/respaldo_firma.py`, `docs/CONTRATO-RESPALDO.md` y `tests/firma_permisos.bats`. Ninguno está en el plan: endurece permisos de la clave de firma.
- `restore.sh:233-237` devuelve los adjuntos al volumen `opdata` mediante `assets-init`. Tampoco lo pedía el plan.

VEREDICTO: CAMBIOS
