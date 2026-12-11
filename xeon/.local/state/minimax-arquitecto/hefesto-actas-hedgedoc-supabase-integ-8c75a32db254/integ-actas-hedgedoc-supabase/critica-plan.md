La crítica está lista y no edité nada. Encontré 10 objeciones; las dos primeras hacen que un constructor que siga el plan al pie de la letra rompa la receta o el ensayo.

1. **El test 1 de la Tarea 1 obliga a deshacer una decisión que ya funciona.** `deploy/compose.yaml:1-2` es solo `include: - ../compose.yaml`, y `deploy/README.md:3-4` explica por qué: no mantener dos versiones del stack. El test `diff <(sed … compose.yaml) deploy/compose.yaml` falla siempre. Para pasarlo, el constructor tendría que convertir `deploy/compose.yaml` en una copia, y eso contradice «conservar, no reescribir».
   **Corrección:** reemplazar el test 1 por:
   ```bash
   @test "deploy/compose.yaml incluye el compose de la raiz y nada mas" {
     grep -qxE '[[:space:]]*-[[:space:]]*\.\./compose\.yaml' "$RAIZ/deploy/compose.yaml"
     [ "$(grep -cvE '^[[:space:]]*(#|$)' "$RAIZ/deploy/compose.yaml")" -eq 2 ]
   }
   ```
   Además, borrar del texto de la Tarea 1 la regla de reescribir `./x:` como `../x:`.

2. **El test 3 pasa aunque falten variables.** Busca `${VAR}` en `deploy/compose.yaml`, que no tiene ninguna porque solo hace `include`. El bucle no recorre nada y el test da verde. El compose real (`compose.yaml:8-30,48,52`) usa `DOMAIN`, `SESSION_SECRET`, `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_SSLMODE`, `DB_ALLOW_INTERNAL_HOST` y `DB_ALLOW_INSECURE_SSL`. `deploy/.env.example:1-4` solo declara cuatro de ellas.
   **Corrección:** buscar en `"$RAIZ/compose.yaml"`. Añadir antes `[ -n "$(grep -oE '\$\{[A-Za-z_]' "$RAIZ/compose.yaml")" ]`, para que un compose sin variables no pase en silencio. Exigir en `deploy/.env.example` también las variables que tienen valor por defecto `:-`, o bien excluirlas de forma explícita en el test y explicar por qué.

3. **El test 4 choca con el catálogo actual, y la Tarea 3 lo reescribiría.** `catalogo.yaml:27-35` guarda la evidencia en `respaldo.prueba`, no en `ensayo_resultado`, y no tiene `licencia_nota` (la nota está en `software.licencia.nota`, líneas 10-17). Pedir «el formato exacto de gokapi» lleva a reescribir una entrada que ya es válida y que la CI ya comprueba (`ci.yml:82-97`). Encima, la verificación de la Tarea 1 deja en `verificacion.txt` un registro en rojo que la propia Tarea 1 da por aceptable.
   **Corrección:** pasar el test 4 a la Tarea 3 (en la Tarea 1, `receta.bats` tiene tres tests). En la Tarea 3, completar el catálogo sin reescribirlo:
   - añadir `respaldo.ensayo: tests/ensayo-restauracion.sh` y `respaldo.ensayo_resultado` con la línea real;
   - poner el digest en `software.imagen` (está en `compose.yaml:3`);
   - mantener `respaldo.prueba`.

4. **El ensayo no puede funcionar con la plantilla sin adaptarla, y el plan no dice cómo.** Hay cuatro choques con el código real:
   - **Servicios en marcha.** `backup.py:29-32` aborta si corre cualquier servicio fuera de `SERVICES=['app']`. `restore.py:36-38` aborta con código 5 si corre cualquiera. La plantilla (`ensayo_restauracion.sh:90-105,126-131`) mete `pgensayo` en el mismo proyecto Compose y lo deja encendido. Además `common.py:22-23` fija `-f compose.yaml`, así que `KIT_COMPOSE_FIJO=si` funde `pgensayo` dentro de ese compose. Resultado: backup y restore fallan siempre.
   - **TLS y usuario fijos.** `dbtools` fija `PGSSLMODE: verify-full`, `PGSSLROOTCERT: /certs/ca.crt` y `PGUSER: hedgedoc_app` (`compose.yaml:48-54`). La plantilla, en cambio, pone `DB_SSLMODE=disable` y el rol `ensayo_app`, porque el `.env.example` de la raíz no tiene `DB_USER`.
   - **Falta el certificado.** `certs/ca.crt` es obligatorio (`common.py:17`) y no está versionado: solo existe `certs/LEEME.txt`.
   - **Prerrequisito no declarado.** El plan no nombra `compose.bootstrap.yaml` como requisito de la copia temporal.

   **Corrección:** especificar en la Tarea 2:
   - **(a)** Postgres efímero en un proyecto Compose aparte (`ensayo-pg-$$`) o con `docker run --name ensayo-pg-$$`, borrado en el `trap`. `dbtools` lo alcanza mediante `network_mode: "container:ensayo-pg-$$"`, fundido en el `compose.yaml` de la copia.
   - **(b)** CA y certificado de servidor desechables con `openssl`, con `subjectAltName=IP:127.0.0.1` y `DB_HOST=127.0.0.1`. La CA va a `$TRABAJO/certs/ca.crt` y Postgres arranca con `ssl=on`.
   - **(c)** Rol `hedgedoc_app` sin ser dueño de `public`.
   - **(d)** `KIT_APP_SUPLENTE=app`, `KIT_VOLUMENES="filetools:/files"`, `KIT_RESTORE_EXTRA=""`, `KIT_COMPOSE_FIJO=si`.
   - **(e)** Antes de `restore.py`, detener el suplente y comprobar que `docker compose ps --services --status running` del proyecto del kit sale vacío.

5. **El criterio de aceptación del ensayo no garantiza una prueba real.** «Sale 0 y aparece `restored_rows=` ≥ 1» se cumple con un `echo`.
   **Corrección:**
   - la salida debe contener exactamente `seeded_rows=1`, `tables_after_drop=0`, `restored_rows=1` y `restored_files=1 (filetools:/files)`;
   - el script debe llamar a `python3 scripts/backup.py`, `scripts/check_backup.py` y `scripts/restore.py` del kit, sin `pg_dump`/`pg_restore` directos;
   - en la verificación, añadir `grep -c 'scripts/\(backup\|check_backup\|restore\)\.py' tests/ensayo-restauracion.sh` ≥ 3 y `bash -n` + `shellcheck tests/ensayo-restauracion.sh`.

6. **Las referencias no existen en el árbol de trabajo.** `~/Dev/personal/mvp/hefesto-transferencias-gokapi-sqlite/tests/receta.bats` no existe en el checkout actual. El plan dice «rama `hefesto/main`» y a la vez prohíbe tocar ese checkout.
   **Corrección:** ordenar leer solo con `git -C <repo> show hefesto/main:tests/receta.bats` (y lo mismo para el resto), nunca con `checkout`. La plantilla real está en `~/Dev/ai-worktrees/_integracion-5dic/ensayo_restauracion.sh` (bajo `~/Dev`, no en `~/ai-worktrees`); citarla con la ruta absoluta.

7. **Render de la Tarea 1 ambiguo.** Si se copia `deploy/compose.yaml` a un directorio temporal, el `include: ../compose.yaml` se rompe. Además, `deploy/.env.example` no cubre `DB_*` con valor por defecto (punto 2).
   **Corrección:** ejecutar desde la raíz del repo `docker compose --env-file "$TMP_ENV" -f deploy/compose.yaml config -q`, con `TMP_ENV` generado por el `sed` de `ci.yml:79` aplicado a `deploy/.env.example`. Registrarlo con `verificar.sh … 1`.

8. **La Tarea 4 pide pasos que ya existen y deja un hueco.** `ci.yml` ya tiene render, `py_compile`, shellcheck, `bats tests/`, gitleaks 8.18.4 y `permissions: contents: read`. Lo que falta es otra cosa:
   - shellcheck solo recorre `scripts/` (`ci.yml:112-117`), así que el nuevo `tests/ensayo-restauracion.sh` queda fuera;
   - el render de la receta usa el `.env.example` de la raíz (`ci.yml:79`), no el de `deploy/`.

   **Corrección:** en la Tarea 4, como único cambio, añadir `tests/*.sh` a shellcheck y `bash -n`, y renderizar `deploy/compose.yaml` con `deploy/.env.example`. Prohibir explícitamente tocar el job `trivy` y los demás pasos.

9. **`VALIDACION.txt` contradice el cierre.** Su línea 1 dice «No se ejecutó Docker, app, TLS ni restauración real». Eso choca con el catálogo y con el criterio «probado».
   **Corrección:** añadir `VALIDACION.txt` a los archivos de la Tarea 2 y actualizarlo con la fecha, el comando y las líneas `seeded_rows`/`restored_rows`/`restored_files` reales.

10. **Comando con `~` entre comillas simples.** `'~/bin/carga-segura …'` depende de que `verificar.sh` lo pase por `bash -c`.
    **Corrección:** usar `"$HOME/bin/carga-segura ensayo-hefesto-actas-hedgedoc-supabase -- bash tests/ensayo-restauracion.sh"` o la ruta absoluta.

CRITICA: OBJECIONES
