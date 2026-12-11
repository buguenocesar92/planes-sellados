Tengo 10 objeciones. La más grave: tal como está, el plan rompería la receta que el kit ya tiene y validada.

1. **La Tarea 1 contradice la receta del kit y rompería la CI.** `deploy/compose.yaml` es una copia exacta de `compose.yaml`, no un `include`. Lo explican `deploy/README.md:3-8` y el test `tests/deploy.bats:53-60` (`cmp`): Coolify no admite `include`, y las rutas `./certs` y `./ops` se resuelven con `--project-directory .`. El primer test de `receta.bats` que propone el plan (`plan.md:101-104`) exige un `include` de dos líneas. Eso deja dos salidas: falla, o el implementador reescribe la receta y rompe `deploy.bats:59`. Además, la CI corre `bats tests/` (`ci.yml:98`), así que el fallo llegaría a GitHub. La "forma (B)" tampoco sirve aquí. Su `sed` busca `- ./x:`, pero el compose monta los volúmenes en listas en línea (`[./certs:/certs:ro, ...]`, `compose.yaml:18,63,68`). El `diff` pasaría sin comprobar nada y exigiría rutas `../` que el kit rechaza a propósito.
   **Corrección:** eliminar la Tarea 1. La receta ya existe y `tests/deploy.bats:16-70` cubre presencia, nombres sin valores, cobertura de variables, copia exacta y render. No crear `tests/receta.bats`.

2. **El comando de verificación de la Tarea 1 no funciona.** `$TMP_ENV` no está definido dentro del comando que se pasa a `verificar.sh` (`plan.md:121`). Además, `-f deploy/compose.yaml` sin `--project-directory .` toma `deploy/` como directorio del proyecto, con lo que los volúmenes apuntan a `deploy/certs`, que no existe.
   **Corrección:** si se conserva alguna verificación, usar `bash $S/verificar.sh … 1 'bats tests/deploy.bats'`. El test `deploy.bats:62-70` ya hace el render con `--project-directory` y la plantilla.

3. **La Tarea 2 duplica una prueba real que ya existe, sin decir qué hacer con ella.** `tests/e2e/respaldo_real.sh` ya hace el ciclo backup → check → borrar → restore → `restored_rows=1`. El catálogo la referencia en `prueba_real` y `ultima_prueba` (`catalogo.yaml:90-91`), igual que `deploy/README.md:56-62`. Pero le faltan cosas: imprime `filas_antes` y `tablas_tras_borrado` en vez de las claves exigidas (`:111,120`), usa `DB_SSLMODE=disable` (`:75`) y no prueba la clave incorrecta. Si se crea un segundo script, el catálogo queda con dos pruebas paralelas.
   **Corrección:**
   - `git mv tests/e2e/respaldo_real.sh tests/ensayo-restauracion.sh` y ampliarlo en lugar de escribirlo desde cero.
   - Actualizar `deploy/README.md:61` y `catalogo.yaml:90` (`prueba_real: tests/ensayo-restauracion.sh`).
   - Conservar la clave `prueba_real`, porque la exige `deploy.bats:42`.

4. **No se decide si el ensayo usa TLS.** La frase "si el kit exige TLS con CA" (`plan.md:134`) deja la decisión al implementador. El kit usa `verify-full` por defecto (`compose.yaml:7,41`) y la prueba actual lo desactiva, así que un implementador literal mantendría `disable`.
   **Corrección:** exigir explícitamente `DB_SSLMODE=verify-full` y `DB_SSLROOTCERT=/certs/ca.crt`, con estos pasos:
   - CA y certificado de servidor desechables, con `SAN=DNS:db`, generados en la copia temporal `certs/`.
   - PostgreSQL arrancada con `ssl=on`, `ssl_cert_file` y `ssl_key_file`.
   - Añadir un criterio verificable: el ensayo imprime `db_sslmode=verify-full`.

5. **La prueba de clave incorrecta no está especificada y choca con el diseño de `restore.py`.** `restore.py` ejecuta `restore_db.py` y solo después `restore_files.py` (`restore.py:20-30`). Solo los archivos van cifrados con age (`backup.py:47-57`, `restore_files.py:59-65`). Por eso, con una identidad errónea la base se restaura igual y la salida distinta de 0 llega tarde, con el destino a medias. Ni el ensayo de `plan.md:139-143` ni su verificación lo comprueban.
   **Corrección:**
   - Añadir al ensayo una ejecución previa con `AGE_IDENTITY_FILE` de otra clave `age-keygen`. Debe salir con código distinto de 0 e imprimir `wrong_key_exit=<código>`.
   - Comprobar también que esa ejecución no dejó tablas en `public` (`tables_after_wrong_key=0`).
   - Hoy eso falla, y es un defecto real del contrato. Autorizar la corrección mínima: en `restore.py`, antes de `restore_db.py`, descifrar `files.tar.gz.age` hacia `/dev/null` con `descifrar_con_age` y abortar si no se puede.
   - Añadir un test bats con el stub `tests/stubs/docker` en `tests/backup_restore.bats`.

6. **La verificación de la Tarea 2 no comprueba la salida.** `verificar.sh` solo registra el código de salida, así que "la salida contiene `seeded_rows=1`…" (`plan.md:145-146`) queda sin verificar.
   **Corrección:** usar un comando que falle si falta alguna línea, por ejemplo:
   `out=$(/home/cesar/bin/carga-segura … -- bash tests/ensayo-restauracion.sh) && printf '%s\n' "$out" && for l in seeded_rows=1 tables_after_drop=0 restored_rows=1 'restored_files=1 (files)' db_sslmode=verify-full; do grep -qxF "$l" <<<"$out" || exit 1; done && grep -qE '^wrong_key_exit=[1-9]' <<<"$out"`

7. **Los nombres de los recursos efímeros quedan ambiguos.** El plan exige el prefijo `ensayo-` y `$$`, pero la prueba actual usa `e2e-firmas-$$` y crea volúmenes y red a través de `VOLUME_PREFIX` y `COMPOSE_PROJECT_NAME` (`respaldo_real.sh:21,68-70`).
   **Corrección:** fijar `PROY="ensayo-firmas-$$"` para `COMPOSE_PROJECT_NAME` y `VOLUME_PREFIX`. La limpieza se hace solo con `docker compose -p "$PROY" --profile tools down -v --remove-orphans` en el `trap`.

8. **La Tarea 3 duplica claves del catálogo y su test pasaría antes del cambio.** `despliegue` ya tiene `estado`, `url`, `verificado_el` y `evidencia` (`catalogo.yaml:72-81`), y la licencia ya está declarada (`:12-15`). Añadir `verificado:` crea una clave paralela. El test propuesto (`plan.md:159-163`) pasa hoy en todo menos `ensayo_resultado`, y `'licencia'` sin ancla coincide con cualquier texto.
   **Corrección:**
   - Añadir solo `ensayo: tests/ensayo-restauracion.sh` y `ensayo_resultado` bajo `respaldo`, y actualizar `ultima_prueba`. No añadir `verificado`.
   - Poner el test en `tests/deploy.bats`, con este contenido: `grep -qE '^[[:space:]]+ensayo: tests/ensayo-restauracion\.sh$'` y un `ensayo_resultado` que contenga `restored_rows=1` y `wrong_key_exit=`.
   - La verificación pasa a ser `bats tests/deploy.bats`.

9. **La Tarea 4 está casi resuelta; solo falta un paso concreto.** `ci.yml` ya tiene `permissions: contents: read` (`:8-9`), gitleaks 8.18.4 (`:29,101`), `bats tests/` (`:98`) y el render, que hace `deploy.bats:62-70`. Lo que falta es pasar shellcheck y `bash -n` por los `.sh` de `tests/`, porque hoy solo revisan `scripts/` (`ci.yml:83-85`). Con la redacción actual, "añadir lo que falte" puede terminar duplicando pasos.
   **Corrección:** el único cambio es `find scripts tests -name '*.sh'` en `ci.yml:83-85`. Verificar con `actionlint` si está disponible, o con `python3 -c 'import yaml,sys;yaml.safe_load(open(".github/workflows/ci.yml"))'`.

10. **Detalles menores:**
    - `python3 -m py_compile scripts/*.py` (`plan.md:147,175`) deja `scripts/__pycache__`. Hay que confirmar que `.gitignore` lo excluye, o usar `PYTHONDONTWRITEBYTECODE=1`.
    - La verificación final (`plan.md:175`) debe usar `bats tests/` y no `tests/receta.bats`, que deja de existir con la objeción 1.
    - "Zona sensible" (`plan.md:197-198`): Codex no tiene cuota hasta el 10-dic (`plan.md:12`), así que hay que fijar que construye Sonnet. La confirmación queda para Codex desde el 10-dic.

CRITICA: OBJECIONES
