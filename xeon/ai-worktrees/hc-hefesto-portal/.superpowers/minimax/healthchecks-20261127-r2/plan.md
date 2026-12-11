# Plan healthchecks-20261127-r2 (hefesto-portal), versión 1

## Objetivo

Dejar revisado y aprobado el cambio del carril `healthchecks-20261127`: los healthchecks de `db`
(MariaDB) y `redis` en `docker-compose.yml`, que sirven para distinguir «arrancado» de «listo».
El código del carril ya está escrito y commiteado; el trabajo que queda es la evidencia y la
revisión.

## Diagnóstico

- **El cambio ya está commiteado en la rama `feature/healthchecks-20261127`**: commit `3b6ec82`
  (`chore(docker): healthcheck de mariadb y redis para distinguir arrancado de listo`). El
  contenido es:
  - `db` (`docker-compose.yml:171-176`): `test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]`,
    `interval: 30s`, `timeout: 5s`, `retries: 3`, `start_period: 60s`, justo antes de `networks:`.
  - `redis` (`docker-compose.yml:227-232`): `test: ["CMD", "redis-cli", "ping"]`, `interval: 30s`,
    `timeout: 5s`, `retries: 3`, `start_period: 10s`, justo antes de `networks:`.
  - No se toca ningún otro servicio, ni `.env`, ni secretos. **El código no se edita en este carril.**
- **Por qué este slug (`r2`) y no `healthchecks-20261127`:**
  - El estado del slug original quedó inconsistente al purgarse el estado: su `base.txt` apuntaba a
    `f9f2bb5`, que es el HEAD de la rama, así que el diff «desde la base» salía vacío y la compuerta
    pedía cambios aunque no los hubiera. Con la base correcta el carril sí se puede revisar.
  - La base de este slug es `c599f64`: la punta de `origin/develop` que la rama ya contiene. Con esa
    base el diff del carril es exactamente su cambio (`docker-compose.yml`, +12 líneas) y nada del
    contenido de `develop`; es el mismo diff que muestra el PR de la rama.
  - En el momento de sellar, el HEAD del repo está en la base (`c599f64`), que es como el estado
    queda registrada; al terminar el carril el árbol vuelve a la rama `feature/healthchecks-20261127`
    (HEAD `f9f2bb5`), que es la que se publica. El diff que se revisa es `c599f64` → `f9f2bb5`.
  - El `verificacion.txt` del slug original fue editado a mano (se le borraron bloques con `sed`), y por
    eso la compuerta pidió rehacer la evidencia desde cero. Este slug nace con un `verificacion.txt`
    nuevo, escrito solo por `verificar.sh`.
- **Lo que hay que rehacer:** la evidencia, desde cero y con el protocolo de `verificar.sh` (marca de
  inicio, salida real, marca de fin con el código de salida real). Nada más.

## Patrones de diseño (Refactoring Guru)

No: es configuración declarativa de Docker Compose (dos bloques `healthcheck` que el motor ya sabe
interpretar, con los valores oficiales de las imágenes `mariadb` y `redis`) más evidencia de
verificación. No hay código con estructura que rediseñar ni un problema de diseño que un patrón
resuelva; el plan anterior del carril llegó a la misma conclusión.

## Tarea 1: comprobar que el commit del carril tiene los dos healthchecks (el código no se edita)

- **Archivos:** ninguno del repo. Solo
  `.superpowers/minimax/healthchecks-20261127-r2/verificacion.txt`, que lo escribe `verificar.sh`.
- **Qué hacer:** pasar por `verificar.sh` el test de aceptación del carril, en rojo y en verde.
  - **Rojo** (el archivo tal como estaba en la base, que no tiene healthchecks):
    ```bash
    bash $S/verificar.sh healthchecks-20261127-r2 1 --rojo "$CMD_ROJO"; echo "salida=$?"
    ```
    con
    ```bash
    CMD_ROJO=$(cat <<'EOF'
    git show c599f64:docker-compose.yml | docker compose -f - config --format json | python3 -c 'import json,sys;c=json.load(sys.stdin)["services"];assert c["db"]["healthcheck"]["test"]==["CMD","healthcheck.sh","--connect","--innodb_initialized"];assert c["redis"]["healthcheck"]["test"]==["CMD","redis-cli","ping"];print("OK")'
    EOF
    )
    ```
    Se espera un `KeyError: 'healthcheck'` y `salida=0` (con `--rojo`, `verificar.sh` sale 0 cuando el
    comando falló). Si el error no es ese o si sale `salida=1`, DETENTE y repórtalo.
  - **Verde** (el archivo del HEAD):
    ```bash
    CMD_VERDE=$(cat <<'EOF'
    docker compose -f docker-compose.yml config --format json | python3 -c 'import json,sys;c=json.load(sys.stdin)["services"];assert c["db"]["healthcheck"]["test"]==["CMD","healthcheck.sh","--connect","--innodb_initialized"];assert c["redis"]["healthcheck"]["test"]==["CMD","redis-cli","ping"];print("OK")'
    EOF
    )
    bash $S/verificar.sh healthchecks-20261127-r2 1 "$CMD_VERDE"; echo "salida=$?"
    ```
    Se espera una línea `OK` y `salida=0`.
- **Criterio de aceptación:** existen un bloque `tarea=1 rojo=1 exit=1` cuya salida termina en
  `KeyError: 'healthcheck'` y un bloque `tarea=1 rojo=0 exit=0` cuya salida es `OK`; en ambos, el campo
  `cmd=` es el comando literal de arriba.

## Tarea 2: evidencia completa del carril (verde de la tarea 2, escáneres y CI)

- **Archivos:** ninguno del repo. Solo el mismo `verificacion.txt`, que lo escribe `verificar.sh`.
- **Qué hacer:**
  - Verde de la tarea 2 y final con el mismo `CMD_VERDE`:
    ```bash
    bash $S/verificar.sh healthchecks-20261127-r2 2 "$CMD_VERDE"; echo "salida=$?"
    bash $S/verificar.sh healthchecks-20261127-r2 final "$CMD_VERDE"; echo "salida=$?"
    ```
  - Los dos escáneres, porque el carril cambia un archivo de infraestructura:
    ```bash
    bash $S/verificar.sh healthchecks-20261127-r2 final 'red-team-fuzzer .'; echo "salida=$?"
    bash $S/verificar.sh healthchecks-20261127-r2 final 'universal-pattern-detector --with-semgrep .'; echo "salida=$?"
    ```
  - La CI del commit publicado, que es la que manda en las suites completas:
    ```bash
    bash $S/verificar.sh healthchecks-20261127-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-portal'; echo "salida=$?"
    ```
    Si este comando falla (por ejemplo, por el límite de peticiones de la API de GitHub), no se anexa el
    bloque: se deja constancia en el anexo del carril y se sigue. No se maquilla la evidencia.
- **Criterio de aceptación:** bloques `tarea=2 rojo=0 exit=0` y `final rojo=0 exit=0` con salida `OK`;
  los dos escáneres presentes con `exit=0` y sin hallazgos altos.

## Fuera de alcance

- Editar `docker-compose.yml` o cualquier otro archivo del repo: el cambio del carril ya está
  commiteado en `3b6ec82` y no se repite.
- Cambiar `depends_on` de `app` o `worker` (quedó fuera de alcance en el plan v4 del carril).
- Tocar `.env`, secretos o `docker/composer-auth.placeholder`.
- Recrear, reiniciar o inspeccionar contenedores (`docker compose up`, `down`, `restart`); aquí
  `docker compose config` solo resuelve el archivo.
- Push, PR ni merge.

## Docker permitido

`docker compose ... config` (resolución del archivo de Compose, sin contenedores): lo necesitan el
rojo y el verde de la Tarea 1. Nada más de Docker.

PLAN_LISTO
