Contrasté el plan con el código real del kit, en modo solo lectura. La plantilla del plan viene de un kit con base de datos y no encaja con este, que no tiene base: guarda la configuración, dos volúmenes (`keys`, que contiene un SQLite, y `models`) y la copia del `.env`. Las tareas 1, 2 y 4 tienen pasos que no se pueden cumplir tal como están escritos.

1. **La Tarea 2 pide salidas de base de datos que este kit no puede producir.** El plan exige `seeded_rows=1`, `tables_after_drop=0` y `restored_rows=1` (plan.md:132,137), pero no hay servicio de base; solo están los volúmenes `keys` y `models` (compose.yaml:88-90). El SQLite vive en `/app/db/api_keys.db`, dentro de `keys` (compose.yaml:22,38).
   **Corrección:** el testigo de filas es un SQLite sintético que el ensayo crea con `python3 -c 'import sqlite3…'`: una tabla `ensayo` con 1 fila. Se copia a `keys` como `api_keys.db` mediante `docker compose run --rm --no-deps -T --entrypoint sh filetools`; la imagen es postgres-alpine y no trae `sqlite3`, por eso se crea en el host y se copia. A `models` se le añade 1 archivo testigo.
   - "Borrar la tabla" significa vaciar ambos volúmenes. `tables_after_drop=0` se mide con `find <vol> -mindepth 1 | wc -l` en los dos.
   - Tras restaurar, se extrae `api_keys.db`, se cuenta con `sqlite3` de Python y se compara el sha256 de cada testigo.
   - La cabecera del script declara el límite: "base sintética; LibreTranslate no se arranca".

2. **El "contrato común" choca con el código y deja las decisiones al implementador.** Sin decisiones explícitas, el implementador o reescribe los scripts o se salta el contrato.
   - `restore.py` no acepta `--confirmar CONFIRMAR_RESTAURACION`: exige exactamente 1 argumento (restore.py:4).
   - `restore.py` no escribe `restore-report.json`.
   - `check_backup.py` no tiene códigos 1/2/4: `SystemExit('texto')` siempre sale con 1, y sin argumento falla con un `IndexError` (check_backup.py:3, common.py:19-23).
   - El manifest usa `product`, `version`, `status` y `sha256`, no `software` ni `base` (backup.py:17). Además, `verify()` rechaza cualquier cambio en esas claves (common.py:19).

   **Corrección:** el plan debe decidir cada punto por separado, una de dos:
   - (a) "No se cambia: el ensayo llama a `restore.py <ruta>` sin `--confirmar`; `check_backup.py` sale 0/1; el manifest se queda con `product`". Queda anotado como brecha en `VALIDACION.txt` y en el catálogo.
   - (b) Si se añade algo, dar el diff exacto: por ejemplo, `--confirmar` como segundo argumento obligatorio sin romper el primero, y el test que lo comprueba.

   Recomiendo (a) por la regla "no modificar el software ni reescribir".

3. **El `.env` sale en claro y el plan no lo resuelve.** `backup.py` copia el `.env` en claro dentro del respaldo (`CONFIG` incluye `.env`: common.py:4; la copia está en backup.py:15-16) y solo imprime "cifrar fuera del servidor". El plan dice "el `.env` nunca sale en claro" y "4 secreto en claro" (plan.md:120) sin decir cómo. El kit no usa age.
   **Corrección:** decidirlo de forma explícita. O se documenta como brecha conocida (contiene `BASIC_AUTH_HASH`, que es un bcrypt, no la contraseña) en `deploy/README.md`, `VALIDACION.txt` y `catalogo.yaml` (`respaldo.env_en_claro: true`), o se especifica un cifrado concreto con su test. Hoy el implementador puede "arreglarlo" a su manera.

4. **El ensayo no fija qué servicios arrancar.** Las frases "deja en marcha solo los servicios que el kit exige" y "base efímera en contenedor propio" (plan.md:125-128) no sirven para este kit. Si `app` llega a arrancar descarga modelos de varios GB, con un `start_period` de 20 minutos (compose.yaml:53).
   **Corrección:** el ensayo nunca hace `up` ni arranca `app` ni `gateway`. Solo usa `docker compose run --rm --no-deps filetools`/`permissions`, que es lo que ya hacen `backup.py` y `restore.py`. `backup.py` tolera que `app` no esté en marcha (backup.py:8-11). La única red permitida es el pull de `postgres:17-alpine` por su digest.

5. **El aislamiento por nombre de proyecto no está especificado.** `dc()` no pasa `-p` (common.py:5), así que el proyecto se llama como el directorio de la copia y los volúmenes como `<dir>_keys` y `<dir>_models`. Un `ensayo-…-$$` aplicado a "contenedores" no evita colisiones ni fugas.
   **Corrección:**
   - Copiar el kit a `$(mktemp -d)/ensayo-traducciones-$$`, sin `.git` ni `.env`.
   - Exportar `COMPOSE_PROJECT_NAME=ensayo-traducciones-$$`, que hereda el subprocess de `dc`.
   - En el `trap`, ejecutar `docker compose --project-directory "$COPIA" -p ensayo-traducciones-$$ down -v --remove-orphans` y luego `rm -rf` de la copia.
   - Comprobar al final que `docker volume ls -q --filter name=ensayo-traducciones-$$` queda vacío.

6. **`.env` sintético.** `compose.yaml` exige `BASIC_AUTH_USER` y `BASIC_AUTH_HASH` con `:?` (compose.yaml:65-66). Además, `backup.py` aborta si falta `.env` (backup.py:5-6) y `restore.py` compara el sha de los demás archivos de `CONFIG` (restore.py:6-8).
   **Corrección:** generar el `.env` en tiempo de ejecución con `BASIC_AUTH_USER=ensayo` y un hash ficticio construido al vuelo, sin literal bcrypt en el script, para que gitleaks no lo marque. Restaurar sobre la misma copia, que tiene los archivos de configuración idénticos, después de vaciar los volúmenes.

7. **No se especifica cómo localizar el respaldo.** `backup.py` crea `backups/<timestamp>` y solo lo imprime (backup.py:7,18).
   **Corrección:** el ensayo lo localiza con `ls -d "$COPIA"/backups/*/ | tail -1` y aborta si no encuentra exactamente uno. Luego ejecuta `python3 scripts/check_backup.py "$B"` antes de `restore.py "$B"`.

8. **La verificación de la Tarea 2 no comprueba las líneas.** `verificar.sh` solo registra el código de salida, así que "la salida contiene…" (plan.md:137) no se verifica en ninguna parte.
   **Corrección:** el ensayo termina con una comparación interna (`[ "$seeded" = 1 ] && [ "$restored" = 1 ] && sha_testigo_igual || exit 1`). Además, el comando de verificación debe ser `… bash tests/ensayo-restauracion.sh | tee /tmp/ensayo.$$ && grep -qx 'restored_rows=1' /tmp/ensayo.$$ && grep -qx 'tables_after_drop=0' /tmp/ensayo.$$`, con `set -o pipefail`.

9. **Tarea 1: con la forma (A), `--env-file` puede no llegar al compose incluido.** Las variables del `include` se interpolan con el `.env` del directorio del archivo incluido (la raíz), no con el `--env-file` del padre. Puede salir verde solo porque existe un `.env` real en la raíz, o fallar con "Configurar usuario". El plan no lo considera (plan.md:110-113).
   **Corrección:** renderizar con las variables exportadas en el entorno (`set -a; . "$TMP_ENV"; set +a; docker compose -f deploy/compose.yaml config -q`). También hay que comprobar que el render es igual que el de la raíz: `diff <(… -f compose.yaml config) <(… -f deploy/compose.yaml config)`, quitando `name:`. Y añadir `bash scripts/coolify-check.sh deploy/compose.yaml`, que existe en el kit (coolify-check.sh:101-104).

   Además, `deploy/.env.example` debe declarar exactamente `BASIC_AUTH_USER=` y `BASIC_AUTH_HASH=`. Conviene decirlo, porque el `.env.example` de la raíz trae valores (.env.example:1-2) y el implementador podría copiarlo.

10. **El test de catálogo de la Tarea 3 pasa con casi cualquier archivo.** `grep -qE 'licencia'`, `'estado:'` y `'url:'` se cumplen en cualquier parte del YAML (plan.md:150-154).
    **Corrección:** validar con `python3 -c 'import yaml…'` que existen `d["software"]`, `d["respaldo"]["ensayo_resultado"]`, `d["despliegue"]["estado"]=="no-desplegado"` y la clave `d["despliegue"]["url"]` con valor `None`. También que la licencia contiene `AGPL-3.0` (LICENSE-LibreTranslate.txt:1) y que el digest coincide con el de compose.yaml:15.

    El catálogo debe además declarar las brechas de los puntos 2 y 3. No debe dejar una ruta a `docs/ACEPTACION.md`, que no existe entre los archivos versionados (README.md:15, VALIDACION.txt:1).

11. **Tarea 4: no existe ningún workflow y "copia el de gokapi" es ambiguo.** No hay `.github/workflows` (Glob vacío), y el plan solo dice "copia el de gokapi" (plan.md:160). Ese workflow tendrá rutas y pasos de gokapi.
    **Corrección:**
    - Lista cerrada de jobs: gitleaks 8.18.4, `bash -n` y `shellcheck` de `tests/*.sh`, `ops/*.sh` y `scripts/*.sh`, `py_compile` de `scripts/*.py`, `bats tests/receta.bats`, render de `deploy/compose.yaml` por entorno (punto 9) y `bash scripts/coolify-check.sh`.
    - `permissions: contents: read`, con las actions fijadas por SHA.
    - Indicar si el job trivy se copia o no.
    - Verificar con `actionlint .github/workflows/*.yml`, o como mínimo `python3 -c 'import yaml,sys; yaml.safe_load(open(sys.argv[1]))'`.
    - Hoy la verificación de la Tarea 4 no toca el workflow, así que un YAML roto pasaría.

12. **Python mínimo.** `common.py` usa `hashlib.file_digest` (common.py:7), que requiere Python 3.11 o superior. En la CI y en el ensayo hay que fijar `python-version: '3.12'` (o comprobar `python3 -c 'import sys; assert sys.version_info>=(3,11)'`). Si no, `py_compile` pasa pero la ejecución falla.

13. **`VALIDACION.txt` quedaría inconsistente.** Hoy afirma "No se ejecutó … restauracion real" (VALIDACION.txt:1). El plan solo dice "actualizar".
    **Corrección:** reemplazar esa frase por el comando exacto del ensayo, la fecha 2026-12-06 y las líneas reales. Mantener explícito lo que sigue sin probar: modelos reales, traducción, HTTP, Caddy y el `.env` en claro. Lo mismo para la sección "Estado" de README.md:19-20.

CRITICA: OBJECIONES
