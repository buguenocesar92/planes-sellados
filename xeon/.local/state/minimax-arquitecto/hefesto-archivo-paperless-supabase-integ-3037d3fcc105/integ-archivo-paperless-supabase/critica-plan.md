La revisión encontró 11 objeciones. Las tres más graves: el ensayo podría vaciar los volúmenes reales de producción, la CI dejaría de pasar después de la Tarea 1, y el ensayo tal como está redactado no puede pasar contra el código real.

1. **Riesgo de borrar volúmenes reales (Tarea 2).** `compose.yaml:83-92` da a los volúmenes nombres fijos: `${VOLUME_PREFIX:-hefesto-archivo}-data`, `-media`, etc. Si el `.env` sintético no define `VOLUME_PREFIX`, el ensayo usa `hefesto-archivo-*`, los mismos volúmenes de un despliegue real en el host. El paso "vacía los volúmenes" los borraría, y lo mismo haría `down -v` en el `trap`. El nombre del proyecto saldría del directorio temporal.
   **Corrección:** el `.env` sintético debe fijar `COMPOSE_PROJECT_NAME=ensayo-archivo-$$` y `VOLUME_PREFIX=ensayo-archivo-$$`. El script aborta si `VOLUME_PREFIX` no empieza por `ensayo-`. El `trap` hace `docker compose down -v --remove-orphans` solo dentro de ese proyecto.

2. **La CI se rompe con la Tarea 1 (Tareas 1 y 4).** Hoy `deploy/.env.example:3-15` trae valores. El test 2 de `receta.bats` obliga a dejarlos vacíos. Pero el paso de CI `.github/workflows/ci.yml:70-71` (`docker compose --env-file deploy/.env.example -f deploy/compose.yaml config --quiet`) usa la plantilla tal cual, sin marcador. Con `POSTGRES_HOST=` vacío, `${POSTGRES_HOST:?...}` falla y el job se cae. La Tarea 4 prohíbe tocar ese paso. La verificación local de la Tarea 1 sí usa `__PLACEHOLDER__`, así que pasa en local y falla en GitHub.
   **Corrección:** autorizar en la Tarea 4 un único cambio en ese paso: el render usa la plantilla con el `sed` que cambia los vacíos por `__PLACEHOLDER__`, igual que en `ci.yml:53-54`. La verificación de la Tarea 4 debe reproducir ese paso tal como quede en el YAML.

3. **"Borra la tabla" no alcanza (Tarea 2).** `scripts/restore_db.py:42-46` aborta con código 5 si queda cualquier tabla en `public`. Paperless crea decenas de tablas al migrar. Borrar solo la tabla testigo hace que la restauración falle siempre.
   **Corrección:** como superusuario, `DROP SCHEMA public CASCADE; CREATE SCHEMA public AUTHORIZATION paperless_app;`, y luego medir `tables_after_drop` con `SELECT count(*) FROM pg_tables WHERE schemaname='public'`. El esquema debe existir: `restore_db.py:51` omite la entrada SCHEMA public del volcado.

4. **"Usa el rol que fija el compose" no apunta a nada.** El compose no fija ningún rol (`POSTGRES_USERNAME` es una variable). Lo fija `ops/preflight.sql:6`: `current_user` debe ser `paperless_app`. Además, `preflight.sql:7-11` exige permiso CREATE sobre `public` y que todas las tablas sean de `paperless_app`. En PostgreSQL 17 ese permiso no viene concedido por defecto.
   **Corrección:** la base efímera crea el rol `paperless_app` con contraseña sintética, y le da la propiedad de `public` o `GRANT USAGE, CREATE`. La fila testigo se siembra conectado como `paperless_app`, nunca como `postgres`. `DB_NAME` debe ser `postgres`, porque `restore_db.py:60` lo tiene fijo (`--dbname=postgres`).

5. **No se dice cómo los servicios llegan a la base.** `preflight`, `dbtools` y `app` se conectan a `POSTGRES_HOST` dentro de la red del proyecto. Un contenedor suelto no está en esa red, y con `verify-full` el nombre de host debe coincidir con el SAN.
   **Corrección:** en la copia temporal, escribir un `compose.override.yaml` con un servicio `db` (`postgres:17-alpine` con el mismo digest de `compose.yaml:11`) en las redes `default` y `backend`. `docker compose` lo carga solo, así que `backup.py` y `restore_*.py` lo ven sin modificarse.
   - Datos de conexión: `POSTGRES_HOST=db`, certificado de servidor con `SAN=DNS:db`, `certs/ca.crt` en la copia temporal y `DB_SSLMODE=verify-full`, que es el valor del kit (`compose.yaml:7`).
   - La clave del servidor debe ser de uid 70 con permisos 0600, o Postgres no arranca con TLS.
   - Quitar el "si el kit exige TLS": lo exige.

6. **El testigo de `consume` desaparece antes del respaldo.** Paperless procesa todo archivo que cae en `/usr/src/paperless/consume` y lo saca de ahí mientras `app` está en marcha. Y `backup.py:34-36` exige que `app` y `broker` estén en marcha. El testigo no llega al respaldo y el ensayo falla, o peor, se "arregla" relajando la comparación.
   **Corrección:** sembrar en `consume` un archivo que el consumidor ignore (por ejemplo `consume/._ensayo-testigo`, que cae en los patrones de ignorar por defecto de Paperless; confirmarlo en la doc de 3.3.1). Los otros cuatro volúmenes (`data`, `media`, `export` y `broker:/data`) llevan un archivo testigo normal.

7. **La comparación final es ambigua.** "restored_files=<n>" no dice qué se cuenta. `data` y `broker` ya traen archivos propios (índice, `dump.rdb`), así que contar archivos no prueba nada.
   **Corrección:** `restored_files=5 (data media consume export broker)`, y salir con 0 solo si cada testigo existe y su sha256 coincide con el sembrado. Vaciar los volúmenes con `find <ruta> -mindepth 1 -delete`, como exige `restore_files.py:55-58`, y no con `rm *`, que deja los archivos ocultos.

8. **Falta orden y espera en el ensayo.** Si `backup.py` para `app` en plena migración, el volcado sale incompleto. Además, `backup.py:63-65` vuelve a arrancar `app` y `broker` en el `finally`, y `restore_files.py:51-53` aborta si siguen arriba.
   **Corrección:** fijar la secuencia:
   1. `docker compose up -d --wait app`, que espera el healthcheck.
   2. Sembrar los testigos.
   3. `backup.py`.
   4. `check_backup.py <dir>` y exigir salida 0.
   5. `docker compose stop app broker`.
   6. Borrar el esquema y vaciar los volúmenes.
   7. `restore.py <dir> --confirmar CONFIRMAR_RESTAURACION`.
   8. Comparar.

9. **Receptor age heredado del entorno.** `respaldo_contrato.py:61-67` lee `AGE_RECIPIENT` o `SOPS_AGE_RECIPIENT`. Si el shell del host exporta uno, el ensayo cifra con esa clave real, o falla con código 5 si falta `age`.
   **Corrección:** `unset AGE_RECIPIENT SOPS_AGE_RECIPIENT` al inicio. Si `age-keygen` existe, generar una clave desechable en el directorio temporal, como hace `tests/ayudante.bash:40-57`, y comprobar que aparece `env.age`.

10. **El catálogo choca con sus claves actuales y el test pasa sin cambios (Tarea 3).** `catalogo.yaml:3-8` ya tiene `estado: pendiente_despliegue`, `url: null`, `recipe:` y `coolify.verificado`.
    - El test busca `estado:` y `url:` en cualquier parte, así que ya pasan hoy.
    - Pide `^receta:`, que no existe, cuando la regla es "conserva las claves".
    - Añadir `despliegue.estado: no-desplegado` deja dos estados contradictorios.

    **Corrección:**
    - Mantener `recipe:` y que el test busque `^recipe:`, o decidir explícitamente renombrarla.
    - Decir qué pasa con `estado:` y `coolify:` de la raíz: mover su contenido bajo `despliegue:` o dejarlos sin duplicar.
    - Reescribir el test con anclas de anidamiento, por ejemplo con `python3 -c 'import yaml…'`, comprobando `d["despliegue"]["estado"]`, `d["respaldo"]["ensayo_resultado"]` y `d["licencia"]`. Así no pasa con las claves de la raíz.
    - Licencias a verificar: Paperless-ngx GPL-3.0, Valkey BSD-3-Clause, PostgreSQL License; si no se pueden verificar, escribir `NO VERIFICADO`.

11. **Ambigüedades menores.**
    - (a) En la Tarea 1, `$TMP_ENV` va entre comillas simples dentro de `verificar.sh`. Si no se exporta antes, queda vacío y la verificación falla por motivo ajeno. Indicar `export TMP_ENV="$(mktemp)"`, generarlo y borrarlo después.
    - (b) `VALIDACION.txt` falta según el propio diagnóstico, pero la Tarea 2 dice "si existe". Decir si se crea o no.
    - (c) La Tarea 4 debe nombrar el único hueco real: `ci.yml:86-89` corre shellcheck y `bash -n` solo sobre `scripts/`, no sobre `tests/*.sh`. Lo demás ya existe y no debe tocarse.
    - (d) Aclarar que el ensayo no debe llamarse `*.bats`, porque `ci.yml:101` corre `bats tests/` y la CI no debe ejecutar el ensayo.

Qué está bien: `/home/cesar/bin/carga-segura` existe, la forma (A) de `deploy/compose.yaml` coincide con el repo, y la expresión del test 3 de `receta.bats` capta bien las variables `${VAR:?}` del compose.

CRITICA: OBJECIONES
