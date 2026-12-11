# Plan: el respaldo previo a migrar de registro-accesos y escaneo-archivos se escribe cifrado con age

## Datos de cliente: no

Rama `feature/claude-volcado-previo-cifrado-20261206`, creada desde `origin/develop`, en el worktree
`/home/cesar/ai-worktrees/plataforma-graneros-volcado-cifrado`. Slug: `volcado-previo-cifrado`.
Zona sensible (`.github/workflows/` y `deploy/`): la aprobación del revisor queda provisional hasta `confirmar`.
Revisión r4: incorpora las críticas de las rondas 1, 2 y 3 de `critica-plan.md` (ver «Objeciones atendidas» y
«Respuesta a la crítica ronda 3»).

## Objetivo

Hoy el paso «Desplegar y verificar» de `imagen-registro-accesos.yml` y de `imagen-escaneo-archivos.yml` vuelca la base
con `mariadb-dump … > "$DUMP"` a `~/respaldos/<servicio>-AAAAMMDD-HHMMSS.sql` **en claro** (datos personales, Ley
21.719). Tiene que quedar cifrado con el mismo criterio que el respaldo nocturno (`deploy/respaldos/lib-respaldo.sh`,
`volcar_y_cifrar`):

- carpeta propia `~/respaldos/previo-despliegue/` (NO `~/respaldos`, que es del nocturno: ver diagnóstico);
- `MYSQL_PWD=… mariadb-dump -uroot … --databases "$MARIADB_DATABASE" --add-drop-database` (la contraseña nunca por
  `-p`; el volcado trae su `CREATE DATABASE`/`USE`, que `restaurar-graneros.sh` necesita para cargarlo);
- `| awk` que deja pasar todo y falla si la última línea no es `-- Dump completed on` (la marca de cierre que exige
  el nocturno y que `restaurar-graneros.sh` vuelve a exigir) `| gzip -6 | age -r "$CLAVE_AGE" -o "$PARCIAL"`, con
  `set -euo pipefail` dentro del bloque;
- `CLAVE_AGE` es la clave **pública** literal de `deploy/respaldos/lib-respaldo.sh:7`
  (`age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn`), con un comentario que diga de dónde sale;
- antes de volcar, `command -v age` con un `::error::` que diga «Falta age» y el PATH (falla cerrado y con la causa);
- se escribe a `<destino>.sql.gz.age.parcial` (con `age -o`, **nunca** con `>`) y solo si todo salió bien se renombra a
  `~/respaldos/previo-despliegue/<servicio>-AAAAMMDD-HHMMSS.sql.gz.age`;
- si el volcado sale con error, sin marca de cierre o vacío, si gzip o age fallan, o si el `.parcial` pesa menos de
  512 bytes (`tam_minimo` de `lib-respaldo.sh` para MariaDB), el despliegue se corta con `::error::` y no queda ningún
  archivo (`trap … EXIT` borra el `.parcial`; `INT`/`TERM` salen por `exit 143` para que corra). Los `.parcial`
  huérfanos de más de 60 minutos (corrida matada con SIGKILL) se podan antes de volcar. No se descifra en el VPS;
- permisos `640` del archivo final, carpeta `700`, `umask 077` dentro del subshell; la carpeta propia se deja en `700`
  aunque esta vez no haya base que respaldar;
- retención de 37 días sobre `previo-despliegue/<servicio>-*.sql.gz.age`. Se conserva la poda existente de
  `~/respaldos/<servicio>-*.sql` a 37 días (los volcados en claro de antes del cambio: quitarla los dejaría para
  siempre);
- el aviso de `volver_atras` da el comando completo de restauración (`restaurar-graneros.sh $(id -un) --archivo …
  --contenedor … --motor mariadb --detener …`) y `docs/RESPALDOS.md` gana una sección que lo explica.

## Diagnóstico (archivo:línea)

- `.github/workflows/imagen-registro-accesos.yml:459-483`: bloque de respaldo. `:465` `RESPALDOS="${HOME}/respaldos"`;
  `:472` `DUMP="${RESPALDOS}/${SERVICIO}-$(date +%Y%m%d-%H%M%S).sql"`; `:475-477`
  `docker exec -i … 'mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" … "$MARIADB_DATABASE"' > "$DUMP"` (en claro, con
  la contraseña en `-p`, visible en `ps` del contenedor); `:478` `chmod 600`; `:479` poda `"${SERVICIO}-*.sql"`.
- `.github/workflows/imagen-escaneo-archivos.yml:463-485`: el mismo bloque (`:476` DUMP, `:477-479` volcado, `:480`
  chmod, `:481` poda). Los dos llevan `--single-transaction --routines --triggers`: se conservan.
- `.github/workflows/imagen-registro-accesos.yml:515` e `imagen-escaneo-archivos.yml:518`: aviso «restaurar la base es
  MANUAL, con el respaldo de esta corrida (${RESPALDOS})». `:540`/`:543`: `trap volver_atras EXIT` se arma DESPUÉS del
  respaldo, así que `PREVIO` ya está definido cuando corre el aviso.
- `.github/workflows/imagen-escaneo-archivos.yml:280-284`: el runner es un servicio de usuario de la isla
  (`app-escaneo`; registro-accesos, `app-accesos`). Por eso `${HOME}/respaldos` es la misma carpeta del nocturno:
  `deploy/respaldos/lib-respaldo.sh:28-41` (`dir_respaldos` = `<home de la isla>/respaldos`).
  `deploy/respaldos/respaldo-graneros.sh:27` (`RETENCION_LOCAL=7`) y `:122`
  (`find "$dir" -maxdepth 1 -name '*.age' -mtime +7 -delete`): un `.sql.gz.age` dejado en `~/respaldos` duraría 7
  días, no 37, y entraría en la comparación `encogio_demasiado` (`lib-respaldo.sh:76-90`). La subcarpeta
  `previo-despliegue` queda fuera de ese `-maxdepth 1`.
- **Camino de restauración en el workflow: no existe.** `volver_atras` solo vuelve la imagen y el checkout; la base se
  restaura a mano. `deploy/respaldos/restaurar-graneros.sh:232-234` carga con `mariadb -uroot` SIN elegir base (está
  hecho para el nocturno `--all-databases --add-drop-database`, `lib-respaldo.sh:130`): un volcado de una sola base sin
  `--databases` fallaría con «No database selected». Con `--databases … --add-drop-database` carga bien.
  `restaurar-graneros.sh:70-76` acepta `--archivo`, `--contenedor`, `--motor` y `--detener`, y `:86-94` los usa cuando
  la isla no está en `islas.conf` (escaneo-archivos no está; `app-accesos` está en `islas.conf:14` de `develop`, pero
  NO en el de `main`). Por eso el aviso y la documentación pasan los tres explícitos. `:144` descifra y `:146-148` exige la marca de cierre.
- `deploy/respaldos/lib-respaldo.sh:7` (clave pública), `:43-61` (marca de cierre), `:69-74` (`tam_minimo` = 512),
  `:118-130` (contraseña por `MYSQL_PWD`, nunca `-p`), `:241-270` (`volcar_y_cifrar`).
- `deploy/respaldos/notebook/preparar-origen-en-vps.sh:16` y `:86`: «Los .age son 640 y el directorio 750, ambos del
  grupo de la isla»: los `.age` del VPS son 640; este plan los deja igual.
- `escaneo-archivos-graneros/docker-compose.yml:3,51,120`: `container_name` de app, scheduler y mariadb.
- `docs/RESPALDOS.md:69-141` («Cómo se restaura», «Antes de un deploy con migración»): no menciona este volcado.
- Tests: `deploy/tests/*.bats` (bats con dobles, p. ej. `vuelta-atras-imagen-local.bats`), en CI por
  `make deploy-test` (job `shell`, `.github/workflows/ci.yml:300-318`). En `vuelta-atras-imagen-local.bats` el doble de
  `docker` no responde a `ps`: el respaldo se omite y esa prueba no cambia. Hoy `bats deploy/tests` da 66 tests en verde.
- **Pest de los dos servicios (job `servicios` de `.github/workflows/ci.yml:197-291`, matriz `registro-accesos-graneros`
  y `escaneo-archivos-graneros`, `pint --test` + `pest`, checkout completo del monorepo):**
  `registro-accesos-graneros/tests/Unit/WorkflowDeDespliegueTest.php:66` y
  `escaneo-archivos-graneros/tests/Unit/WorkflowDeDespliegueTest.php:66` exigen
  `->and($g)->toContain('RESPALDOS="${HOME}/respaldos"')`. El bloque nuevo quita `RESPALDOS`: sin tocar esos tests el
  CI queda en rojo. Se actualizan en esta tarea. Las otras aserciones de ese `it` (`:62-69`: `DB_CONTENEDOR=…`, sin
  `compose ps … db`, `mariadb-dump` antes de `up -d --wait db redis`) siguen valiendo.
  `tests/Unit/WorkflowVuelveAtrasTest.php` (de los dos servicios) NO cambia: su doble de `docker` (`:48-58`) no
  responde a `ps`, así que el bloque toma la rama «se omite el respaldo»; el aviso usa `${DESTINO:-…}`, seguro con
  `set -u`.
- Runbooks: `registro-accesos-graneros/README-despliegue.md:20` y `escaneo-archivos-graneros/README-despliegue.md:20`
  («Respaldos | `/srv/app-*/respaldos/<servicio>-*.sql` (600, 37 días)») y
  `registro-accesos-graneros/README-despliegue.md:148-150` («restaurar con el respaldo de esa corrida», sin decir
  cómo) quedarían apuntando a archivos que ya no se crean. Se actualizan en esta tarea.
- El `vendor/` de los servicios no está en este worktree y el constructor trabaja sin red: Pest y Pint de los
  servicios se comprueban en GitHub (job `servicios`), no en local.
- `.gitignore:19` ya ignora `.superpowers/`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de una tubería de shell dentro de un paso de
  workflow (volcado → marca de cierre → compresión → cifrado → renombre atómico). No hay jerarquía de tipos ni
  variantes que intercambiar; un patrón solo agregaría indirección a un bloque de 40 líneas.

## Tarea 1: el respaldo previo se cifra con age en los dos workflows

Archivos que se tocan: `.github/workflows/imagen-registro-accesos.yml`, `.github/workflows/imagen-escaneo-archivos.yml`,
`docs/RESPALDOS.md`, `registro-accesos-graneros/README-despliegue.md`, `escaneo-archivos-graneros/README-despliegue.md`,
`registro-accesos-graneros/tests/Unit/WorkflowDeDespliegueTest.php`,
`escaneo-archivos-graneros/tests/Unit/WorkflowDeDespliegueTest.php` y el test nuevo
`deploy/tests/volcado-previo-cifrado.bats`. Nada más.

### Test de aceptación (escribirlo PRIMERO, tal cual)

`deploy/tests/volcado-previo-cifrado.bats`:

```bash
#!/usr/bin/env bats
#
# El respaldo previo a migrar de «Desplegar y verificar» (imagen-registro-accesos.yml
# e imagen-escaneo-archivos.yml) se escribe CIFRADO con age, como el nocturno
# (deploy/respaldos/lib-respaldo.sh): mariadb-dump | marca de cierre | gzip | age -r
# <clave pública>. El volcado lleva datos personales (Ley 21.719) y antes quedaba
# en claro en el VPS.
#
# Va en ~/respaldos/previo-despliegue y no en ~/respaldos: el nocturno rota todo
# *.age de ~/respaldos a los 7 días (respaldo-graneros.sh) y compara su volcado con
# el último *.age de esa carpeta (encogio_demasiado).
#
# Se ejecuta el bash real del bloque, delimitado en el workflow por
# «# --- respaldo previo: inicio ---» y «# --- respaldo previo: fin ---», con
# `docker`, `mariadb-dump` y `age` falsos en el PATH (sin Docker, sin red, sin la
# clave privada). Mismo patrón que vuelta-atras-imagen-local.bats.

setup() {
  RAIZ="$(cd "${BATS_TEST_DIRNAME}/../.." && pwd)"
}

# workflow:servicio:contenedor de la base:primera línea que debe ir DESPUÉS del bloque
DESPLIEGUES=(
  "imagen-registro-accesos.yml:registro-accesos-graneros:registro-accesos-graneros-app-mariadb:\$COMPOSE pull app worker"
  "imagen-escaneo-archivos.yml:escaneo-archivos-graneros:escaneo-archivos-graneros-app-mariadb:\$COMPOSE pull app scheduler clamav"
)

CENTINELA='VECINO-CENTINELA-SIN-CIFRAR'
MARCA_INICIO='# --- respaldo previo: inicio ---'
MARCA_FIN='# --- respaldo previo: fin ---'

campo() { cut -d: -f"$2" <<<"$1"; }

clave_publica() {
  sed -nE 's/^CLAVE_AGE="\$\{CLAVE_AGE:-(age1[a-z0-9]+)\}"$/\1/p' "$RAIZ/deploy/respaldos/lib-respaldo.sh"
}

# Las líneas del bloque delimitado, marcas incluidas.
bloque_respaldo() {  # bloque_respaldo <workflow>
  awk -v ini="$MARCA_INICIO" -v fin="$MARCA_FIN" '
    index($0, ini) { en = 1 }
    en { print }
    en && index($0, fin) { exit }
  ' "$RAIZ/.github/workflows/$1"
}

# El bloque sin comentarios de línea completa ni comentarios finales « #…».
bloque_sin_comentarios() {  # bloque_sin_comentarios <workflow>
  bloque_respaldo "$1" | grep -vE '^[[:space:]]*#' | sed -E 's/[[:space:]]#.*$//'
}

# El paso «Desplegar y verificar» completo (para mirar fuera del bloque).
guion_despliegue() {  # guion_despliegue <workflow>
  awk '
    $0 == "      - name: Desplegar y verificar" { en = 1; next }
    en && /^      - / { exit }
    en && $0 == "        run: |" { dentro = 1; next }
    dentro { sub(/^          /, ""); print }
  ' "$RAIZ/.github/workflows/$1"
}

# Corre el bloque con dobles. Deja todo en $D; código y salida en $status/$output.
# MODO_DUMP: ok | vacio | minimo (solo la marca de cierre: pasa el awk y no el
# piso de 512 bytes) | falla (todo el volcado, con cierre, y sale 2) | cortado
# (sin la marca de cierre, sale 0). MODO_AGE: ok | falla | ausente. MODO_BASE:
# corriendo | ausente.
respaldar() {  # respaldar <servicio> <workflow> <dump> <age> <base> [preparar]
  D="$BATS_TEST_TMPDIR/$2-$3-$4-$5"
  local bin="$D/bin"
  mkdir -p "$D/isla" "$bin"
  {
    echo 'set -euo pipefail'
    bloque_respaldo "$2"
  } > "$D/respaldo.sh"
  grep -qF -- "$MARCA_FIN" "$D/respaldo.sh" \
    || { echo "$2: faltan las marcas «$MARCA_INICIO» / «$MARCA_FIN»" >&2; return 1; }

  # docker: `ps` responde que la base corre (salvo MODO_BASE=ausente);
  # `exec … sh -c '<cmd>'` corre <cmd> acá, donde `mariadb-dump` es el doble.
  cat > "$bin/docker" <<'SH'
#!/usr/bin/env bash
echo "docker $*" >> "$BITACORA"
if [[ " $* " == *" ps "* ]]; then
  [ "${MODO_BASE:-corriendo}" = ausente ] || echo cafe0001
  exit 0
fi
if [[ " $* " == *" exec "* ]]; then
  cmd=""; prev=""
  for a in "$@"; do [ "$prev" = "-c" ] && cmd="$a"; prev="$a"; done
  [ -n "$cmd" ] || exit 0
  MARIADB_ROOT_PASSWORD=falsa MARIADB_DATABASE=muni exec sh -c "$cmd"
fi
exit 0
SH
  # mariadb-dump: 6 KB incompresibles (base64 de azar) para superar el piso de
  # tamaño. Anota en la bitácora sus argumentos y si recibió MYSQL_PWD.
  cat > "$bin/mariadb-dump" <<'SH'
#!/usr/bin/env bash
echo "mariadb-dump $* MYSQL_PWD=${MYSQL_PWD:-}" >> "$BITACORA"
[ "${MODO_DUMP:-ok}" = vacio ] && exit 0
[ "${MODO_DUMP:-ok}" = minimo ] && { echo '-- Dump completed on 2026-12-06 12:00:00'; exit 0; }
echo '-- MariaDB dump 10.11'
echo "INSERT INTO vecinos VALUES ('$CENTINELA');"
head -c 6000 /dev/urandom | base64
[ "${MODO_DUMP:-ok}" = cortado ] && exit 0
echo '-- Dump completed on 2026-12-06 12:00:00'
[ "${MODO_DUMP:-ok}" = falla ] && exit 2
exit 0
SH
  # age: exige -r, anota sus argumentos y escribe una cabecera de age más lo
  # que recibe (ya comprimido), a -o o a la salida estándar.
  cat > "$bin/age" <<'SH'
#!/usr/bin/env bash
echo "age $*" >> "$BITACORA"
if [ "${MODO_AGE:-ok}" = falla ]; then cat > /dev/null; exit 1; fi
r=""; o=""
while [ $# -gt 0 ]; do
  case "$1" in
    -r) r="$2"; shift 2 ;;
    -o) o="$2"; shift 2 ;;
    *) shift ;;
  esac
done
[ -n "$r" ] || { echo 'age: falta -r' >&2; exit 64; }
[ -n "$o" ] && exec > "$o"
printf 'age-encryption.org/v1\n-> X25519 falso\n---\n'
cat
SH
  chmod +x "$bin/docker" "$bin/mariadb-dump" "$bin/age"

  local ruta="$bin:$PATH"
  if [ "$4" = ausente ]; then
    # Un PATH con solo las herramientas que usan el bloque y los dobles: age
    # puede estar instalado en /usr/bin de quien corre el test.
    rm -f "$bin/age"
    mkdir -p "$D/sistema"
    local t
    for t in bash sh env awk gzip date mkdir chmod find mv rm stat cat head base64; do
      ln -sf "$(type -P "$t")" "$D/sistema/$t"
    done
    ruta="$bin:$D/sistema"
  fi

  if [ -n "${6:-}" ]; then "$6" "$1"; fi

  : > "$D/bitacora"
  cd "$D/isla" || return 1
  PATH="$ruta" HOME="$D" BITACORA="$D/bitacora" \
    SERVICIO="$1" CENTINELA="$CENTINELA" MODO_DUMP="$3" MODO_AGE="$4" MODO_BASE="$5" \
    run bash "$D/respaldo.sh"
  cd "$RAIZ" || return 1
}

# Los respaldos previos van a ~/respaldos/previo-despliegue; los .sql en claro
# de antes del cambio quedaron en ~/respaldos.
dir_previo() { printf '%s' "$D/respaldos/previo-despliegue"; }
dir_heredado() { printf '%s' "$D/respaldos"; }

# Nada en claro ni a medias en ninguna de las dos carpetas: ningún .sql nuevo,
# .sql.gz, .parcial ni .cola, y el dato personal no aparece legible.
sin_nada_en_claro() {  # sin_nada_en_claro <etiqueta>
  [ -d "$D/respaldos" ] || return 0
  local claro
  claro="$(find "$D/respaldos" -type f \( -name '*.sql' -o -name '*.sql.gz' -o -name '*.parcial' -o -name '*.cola' \) ! -name '*-20200101-000000.sql')"
  [ -z "$claro" ] || { echo "$1: quedaron archivos en claro o a medias: $claro" >&2; return 1; }
  if grep -rlF -- "$CENTINELA" "$D/respaldos" >/dev/null 2>&1; then
    echo "$1: el dato personal quedó legible en $D/respaldos" >&2; return 1
  fi
}

@test "control: el bloque de respaldo previo está delimitado una vez y va antes de bajar la imagen y migrar" {
  local par w despues guion fin
  for par in "${DESPLIEGUES[@]}"; do
    w="$(campo "$par" 1)"; despues="$(campo "$par" 4)"
    [ "$(grep -cF -- "$MARCA_INICIO" "$RAIZ/.github/workflows/$w")" -eq 1 ] \
      || { echo "$w: la marca de inicio no aparece exactamente una vez" >&2; return 1; }
    [ "$(grep -cF -- "$MARCA_FIN" "$RAIZ/.github/workflows/$w")" -eq 1 ] \
      || { echo "$w: la marca de fin no aparece exactamente una vez" >&2; return 1; }
    bloque_respaldo "$w" | grep -qF 'mariadb-dump -uroot' \
      || { echo "$w: el volcado no está dentro del bloque" >&2; return 1; }
    guion="$(guion_despliegue "$w")"
    fin="$(grep -nF -- "$MARCA_FIN" <<<"$guion" | cut -d: -f1)"
    [ -n "$fin" ] || { echo "$w: el bloque no está en «Desplegar y verificar»" >&2; return 1; }
    [ "$(grep -nF -- "$despues" <<<"$guion" | head -1 | cut -d: -f1)" -gt "$fin" ] \
      || { echo "$w: «$despues» aparece antes del respaldo" >&2; return 1; }
    [ "$(grep -nF -- 'php artisan migrate' <<<"$guion" | head -1 | cut -d: -f1)" -gt "$fin" ] \
      || { echo "$w: hay un artisan migrate antes del respaldo" >&2; return 1; }
  done
}

@test "(a) ningún volcado se escribe a un archivo que no termine en .age" {
  local par w fuera redir
  for par in "${DESPLIEGUES[@]}"; do
    w="$(campo "$par" 1)"
    # Ningún nombre de respaldo en claro ni redirección a un .sql, en todo el workflow.
    if grep -nE '=[[:space:]]*"[^"]*\.sql"' "$RAIZ/.github/workflows/$w"; then
      echo "$w: se arma un nombre de respaldo .sql en claro" >&2; return 1
    fi
    if grep -nE '>[[:space:]]*"[^"]*\.sql(\.gz)?"|>[[:space:]]*[^"[:space:]&]+\.sql(\.gz)?([[:space:]]|$)' "$RAIZ/.github/workflows/$w"; then
      echo "$w: hay una redirección a un .sql/.sql.gz" >&2; return 1
    fi
    # El volcado vive solo en el bloque: fuera de él no hay otro mariadb-dump.
    fuera="$(guion_despliegue "$w" | awk -v ini="$MARCA_INICIO" -v fin="$MARCA_FIN" '
      index($0, ini) { en = 1 }
      !en && /mariadb-dump -u/ { print }
      index($0, fin) { en = 0 }
    ')"
    [ -z "$fuera" ] || { echo "$w: mariadb-dump fuera del bloque: $fuera" >&2; return 1; }
    # Ningún comentario sigue diciendo que el volcado queda en 600 sin cifrar.
    if grep -nF 'en 600 dentro de una carpeta 700' "$RAIZ/.github/workflows/$w"; then
      echo "$w: queda el comentario viejo del volcado en claro" >&2; return 1
    fi
    # Dentro del bloque no hay NINGUNA redirección de salida a archivo (salvo
    # /dev/null): el cifrado escribe con «age -o», nunca con «>».
    redir="$(bloque_sin_comentarios "$w" \
      | grep -E '(^|[^0-9&<>-])>[[:space:]]*[^&[:space:]]' \
      | grep -vE '>[[:space:]]*/dev/null' || true)"
    [ -z "$redir" ] || { echo "$w: redirección a archivo en el bloque: $redir" >&2; return 1; }
  done
}

@test "(b) la tubería usa pipefail, la marca de cierre, gzip y age -r con la clave del nocturno; sin -p" {
  local par w bloque clave
  clave="$(clave_publica)"
  [ -n "$clave" ] || { echo 'no se pudo leer CLAVE_AGE de lib-respaldo.sh' >&2; return 1; }
  for par in "${DESPLIEGUES[@]}"; do
    w="$(campo "$par" 1)"
    bloque="$(bloque_sin_comentarios "$w")"
    grep -qE 'set -[a-z]*o pipefail' <<<"$bloque" \
      || { echo "$w: el bloque no fija pipefail" >&2; return 1; }
    grep -qF 'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump -uroot' <<<"$bloque" \
      || { echo "$w: la contraseña no viaja por MYSQL_PWD" >&2; return 1; }
    if grep -qF -- '-p"$MARIADB_ROOT_PASSWORD"' <<<"$bloque"; then
      echo "$w: la contraseña sigue en -p (visible en ps)" >&2; return 1
    fi
    grep -qF -- '--databases "$MARIADB_DATABASE" --add-drop-database' <<<"$bloque" \
      || { echo "$w: el volcado no trae --databases/--add-drop-database (restaurar-graneros.sh carga sin elegir base)" >&2; return 1; }
    grep -qF -- '-- Dump completed on' <<<"$bloque" \
      || { echo "$w: no se comprueba la marca de cierre del volcado" >&2; return 1; }
    grep -qE '\|[[:space:]]*gzip([[:space:]]|$)' <<<"$bloque" \
      || { echo "$w: el volcado no pasa por gzip" >&2; return 1; }
    grep -qE '\|[[:space:]]*age -r "\$CLAVE_AGE" -o "\$PARCIAL"' <<<"$bloque" \
      || { echo "$w: el volcado no pasa por age -r \"\$CLAVE_AGE\" -o \"\$PARCIAL\"" >&2; return 1; }
    grep -qF 'command -v age' <<<"$bloque" \
      || { echo "$w: no se comprueba que age esté en el PATH" >&2; return 1; }
    # Sin umask el .parcial nace 644 mientras se escribe (el chmod 640 final lo tapa);
    # sin la trampa INT/TERM una cancelación deja el .parcial (la de EXIT no corre).
    grep -qE '^[[:space:]]*umask 077[[:space:]]*$' <<<"$bloque" \
      || { echo "$w: falta umask 077 en el subshell" >&2; return 1; }
    grep -qF "trap 'rm -f \"\$PARCIAL\"' EXIT" <<<"$bloque" \
      || { echo "$w: falta la trampa EXIT que borra el .parcial" >&2; return 1; }
    grep -qF "trap 'exit 143' INT TERM" <<<"$bloque" \
      || { echo "$w: falta la trampa INT/TERM" >&2; return 1; }
    grep -qF "CLAVE_AGE=\"$clave\"" <<<"$bloque" \
      || { echo "$w: CLAVE_AGE no es la de deploy/respaldos/lib-respaldo.sh" >&2; return 1; }
    bloque_respaldo "$w" | grep -qF 'lib-respaldo.sh' \
      || { echo "$w: falta el comentario que dice de dónde sale la clave" >&2; return 1; }
  done
}

@test "(c) la retención de 37 días poda los .sql.gz.age del servicio en su carpeta propia" {
  local par w
  for par in "${DESPLIEGUES[@]}"; do
    w="$(campo "$par" 1)"
    bloque_sin_comentarios "$w" \
      | grep -qE 'find "\$PREVIO" -maxdepth 1 -type f -name "\$\{SERVICIO\}-\*\.sql\.gz\.age" -mtime \+37 -delete' \
      || { echo "$w: falta la poda de *.sql.gz.age a 37 días en \$PREVIO" >&2; return 1; }
    bloque_sin_comentarios "$w" | grep -qF 'PREVIO="${HOME}/respaldos/previo-despliegue"' \
      || { echo "$w: los respaldos previos no van a ~/respaldos/previo-despliegue" >&2; return 1; }
  done
}

@test "(d) un respaldo sano deja solo un .sql.gz.age en 640, escrito al .parcial y renombrado" {
  local par w servicio dir archivos
  for par in "${DESPLIEGUES[@]}"; do
    w="$(campo "$par" 1)"; servicio="$(campo "$par" 2)"
    respaldar "$servicio" "$w" ok ok corriendo
    [ "$status" -eq 0 ] || { echo "$w: salió $status: $output" >&2; return 1; }
    dir="$(dir_previo)"
    archivos="$(find "$D/respaldos" -type f | sort)"
    [ "$(printf '%s\n' "$archivos" | grep -c .)" -eq 1 ] || { echo "$w: se esperaba un archivo: $archivos" >&2; return 1; }
    [[ "$archivos" =~ ^$dir/${servicio}-[0-9]{8}-[0-9]{6}\.sql\.gz\.age$ ]] || { echo "$w: nombre o carpeta inesperados: $archivos" >&2; return 1; }
    [ "$(stat -c %a "$archivos")" = 640 ] || { echo "$w: permisos $(stat -c %a "$archivos"), se esperaba 640" >&2; return 1; }
    [ "$(stat -c %a "$dir")" = 700 ] || { echo "$w: carpeta en $(stat -c %a "$dir"), se esperaba 700" >&2; return 1; }
    [ "$(head -c 21 "$archivos")" = 'age-encryption.org/v1' ] || { echo "$w: no pasó por age" >&2; return 1; }
    sin_nada_en_claro "$w"
    grep -qE '^age -r [^ ]+ -o .*\.sql\.gz\.age\.parcial$' "$D/bitacora" || { echo "$w: age no escribe al .parcial" >&2; return 1; }
    grep -qE "^age -r $(clave_publica) " "$D/bitacora" || { echo "$w: age recibió otra clave" >&2; return 1; }
    grep -qE '^mariadb-dump -uroot .*--single-transaction.*--databases muni --add-drop-database MYSQL_PWD=falsa$' "$D/bitacora" \
      || { echo "$w: el volcado no se llamó como se esperaba: $(cat "$D/bitacora")" >&2; return 1; }
    if grep -qF -- '-pfalsa' "$D/bitacora"; then echo "$w: la contraseña viajó por -p" >&2; return 1; fi
  done
}

@test "(d) corta el despliegue y no deja archivo si el volcado falla, sale cortado, vacío o diminuto, o age falla o falta" {
  local par w servicio caso dump age
  for par in "${DESPLIEGUES[@]}"; do
    w="$(campo "$par" 1)"; servicio="$(campo "$par" 2)"
    for caso in falla:ok cortado:ok vacio:ok minimo:ok ok:falla ok:ausente; do
      dump="${caso%%:*}"; age="${caso#*:}"
      respaldar "$servicio" "$w" "$dump" "$age" corriendo
      [ "$status" -ne 0 ] || { echo "$w ($caso): salió 0" >&2; return 1; }
      [[ "$output" == *"::error::"* ]] || { echo "$w ($caso): cortó sin ::error::: $output" >&2; return 1; }
      [ -z "$(find "$D/respaldos" -type f 2>/dev/null)" ] || { echo "$w ($caso): quedó un archivo" >&2; return 1; }
      sin_nada_en_claro "$w ($caso)"
      if [ "$dump" = minimo ]; then
        # Trae la marca de cierre: solo el piso de 512 bytes lo puede cortar.
        [[ "$output" == *"El respaldo cifrado pesa"* ]] || { echo "$w: el piso de tamaño no cortó: $output" >&2; return 1; }
      fi
      if [ "$age" = ausente ]; then
        [[ "$output" == *"Falta age"* ]] || { echo "$w: sin age el error no lo dice: $output" >&2; return 1; }
        ! grep -q '^mariadb-dump' "$D/bitacora" || { echo "$w: volcó sin tener con qué cifrar" >&2; return 1; }
      fi
    done
  done
}

# Respaldos viejos y nuevos, propios y de otro servicio, y restos de una corrida
# cancelada, antes de correr el bloque.
sembrar_respaldos() {  # sembrar_respaldos <servicio>
  local previo heredado
  previo="$(dir_previo)"; heredado="$(dir_heredado)"
  mkdir -p "$previo"
  chmod 755 "$heredado" "$previo"
  touch -d '2020-01-01 00:00:00' "$previo/$1-20200101-000000.sql.gz.age"
  touch -d '2020-01-01 00:00:00' "$previo/$1-20200101-000000.sql.gz.age.parcial"
  touch -d '2020-01-01 00:00:00' "$previo/otro-servicio-20200101-000000.sql.gz.age"
  touch "$previo/$1-20991231-000000.sql.gz.age"
  touch -d '2020-01-01 00:00:00' "$heredado/$1-20200101-000000.sql"
}

@test "(c) la retención borra lo propio de más de 37 días, los .parcial huérfanos y los .sql heredados viejos" {
  local par w servicio previo
  for par in "${DESPLIEGUES[@]}"; do
    w="$(campo "$par" 1)"; servicio="$(campo "$par" 2)"
    respaldar "$servicio" "$w" ok ok corriendo sembrar_respaldos
    [ "$status" -eq 0 ] || { echo "$w: salió $status: $output" >&2; return 1; }
    previo="$(dir_previo)"
    [ ! -e "$previo/$servicio-20200101-000000.sql.gz.age" ] || { echo "$w: no podó el .age viejo" >&2; return 1; }
    [ ! -e "$previo/$servicio-20200101-000000.sql.gz.age.parcial" ] || { echo "$w: dejó el .parcial huérfano" >&2; return 1; }
    [ -e "$previo/$servicio-20991231-000000.sql.gz.age" ] || { echo "$w: podó uno reciente" >&2; return 1; }
    [ -e "$previo/otro-servicio-20200101-000000.sql.gz.age" ] || { echo "$w: podó el de otro servicio" >&2; return 1; }
    # Los .sql heredados (en claro) siguen saliendo a los 37 días, como antes.
    [ ! -e "$(dir_heredado)/$servicio-20200101-000000.sql" ] || { echo "$w: dejó de podar los .sql heredados" >&2; return 1; }
    # Nada nuevo directo en ~/respaldos: esa carpeta es del nocturno.
    [ -z "$(find "$(dir_heredado)" -maxdepth 1 -type f)" ] || { echo "$w: escribió en ~/respaldos" >&2; return 1; }
  done
}

@test "sin base corriendo no vuelca, sigue y deja la carpeta propia en 700" {
  local par w servicio
  for par in "${DESPLIEGUES[@]}"; do
    w="$(campo "$par" 1)"; servicio="$(campo "$par" 2)"
    respaldar "$servicio" "$w" ok ok ausente sembrar_respaldos
    [ "$status" -eq 0 ] || { echo "$w: salió $status: $output" >&2; return 1; }
    ! grep -q '^mariadb-dump' "$D/bitacora" || { echo "$w: volcó sin base" >&2; return 1; }
    [ "$(stat -c %a "$(dir_previo)")" = 700 ] || { echo "$w: la carpeta quedó en $(stat -c %a "$(dir_previo)")" >&2; return 1; }
  done
}

@test "el aviso de restauración manual da el comando completo para el .sql.gz.age" {
  local par w contenedor lineas linea
  for par in "${DESPLIEGUES[@]}"; do
    w="$(campo "$par" 1)"; contenedor="$(campo "$par" 3)"
    lineas="$(grep -iE 'restaurar la base es' "$RAIZ/.github/workflows/$w")"
    [ -n "$lineas" ] || { echo "$w: no está el aviso de restauración" >&2; return 1; }
    while IFS= read -r linea; do
      for esperado in '.sql.gz.age' '${DESTINO:-' 'sudo -u $(id -un) cat' 'restaurar-graneros.sh $(id -un) --archivo' "--contenedor $contenedor" '--motor mariadb' '--detener' 'docs/RESPALDOS.md'; do
        [[ "$linea" == *"$esperado"* ]] || { echo "$w: el aviso no trae «$esperado»" >&2; return 1; }
      done
    done <<<"$lineas"
  done
}

@test "docs/RESPALDOS.md y los README-despliegue explican el respaldo previo a migrar" {
  local doc="$RAIZ/docs/RESPALDOS.md"
  grep -qF '## Respaldo previo a migrar (registro-accesos, escaneo-archivos)' "$doc" \
    || { echo 'falta la sección del respaldo previo a migrar' >&2; return 1; }
  local seccion
  seccion="$(awk '/^## Respaldo previo a migrar/{en=1; next} en && /^## /{exit} en' "$doc")"
  for esperado in 'previo-despliegue' '.sql.gz.age' '--contenedor registro-accesos-graneros-app-mariadb' \
                  '--contenedor escaneo-archivos-graneros-app-mariadb' '--motor mariadb' '--detener' '37 días'; do
    grep -qF -- "$esperado" <<<"$seccion" || { echo "la sección no menciona «$esperado»" >&2; return 1; }
  done
  local servicio readme
  for servicio in registro-accesos-graneros escaneo-archivos-graneros; do
    readme="$RAIZ/$servicio/README-despliegue.md"
    grep -qF -- "respaldos/previo-despliegue/${servicio}-AAAAMMDD-HHMMSS.sql.gz.age" "$readme" \
      || { echo "$servicio: README-despliegue.md no apunta a previo-despliegue" >&2; return 1; }
    if grep -qF -- "${servicio}-*.sql\` (600" "$readme"; then
      echo "$servicio: README-despliegue.md sigue con el .sql en claro (600)" >&2; return 1
    fi
  done
  grep -qF 'docs/RESPALDOS.md' "$RAIZ/registro-accesos-graneros/README-despliegue.md" \
    || { echo 'registro-accesos: el README no remite a docs/RESPALDOS.md para restaurar' >&2; return 1; }
}
```

Rojo antes de tocar workflows y documentación (los 10 fallan):

```bash
bash $S/verificar.sh volcado-previo-cifrado 1 --rojo 'bats deploy/tests/volcado-previo-cifrado.bats'
```

### Implementación exigida

En cada workflow, reemplazar el bloque de respaldo (desde `DB_CONTENEDOR=` hasta el `fi` del `else … se omite el
respaldo`) por un bloque **delimitado por las dos marcas exactas** `# --- respaldo previo: inicio ---` y
`# --- respaldo previo: fin ---` (cada una una sola vez en el archivo, con la sangría del `run:`). En el
comentario de arriba (`imagen-registro-accesos.yml:461-463`, `imagen-escaneo-archivos.yml:465-467`) reemplazar
`Los` / `# dumps van FUERA del checkout, en 600 dentro de una carpeta 700, y se` / `# podan a los 37 días como en el
resto de las islas.` por:

```text
          # que levantó otro: seguridad-graneros siguió sin respaldo así). Los
          # volcados van cifrados con age a ~/respaldos/previo-despliegue, en 640
          # dentro de una carpeta 700, y se podan a los 37 días.
```

(la primera línea ya existe; solo cambian las dos siguientes). Forma exigida
para registro-accesos:

```bash
          # --- respaldo previo: inicio ---
          # Clave PÚBLICA de age (cifra, no descifra): la misma CLAVE_AGE de
          # deploy/respaldos/lib-respaldo.sh. La privada NO está en el VPS, así
          # que el respaldo no se puede abrir acá, y así debe ser.
          CLAVE_AGE="age1ur5auqg2tchyw6n20dnfptekmuahzdmj7cxz9yuy6x7kzleq6y9qljzhrn"
          DB_CONTENEDOR="registro-accesos-graneros-app-mariadb"
          # Carpeta propia y no ~/respaldos: el nocturno rota todo *.age de
          # ~/respaldos a los 7 días y compara su volcado con el último de ahí.
          PREVIO="${HOME}/respaldos/previo-despliegue"
          if [ -d "$PREVIO" ]; then chmod 700 "$PREVIO"; fi
          if [ -n "$(docker ps -q --filter "name=^${DB_CONTENEDOR}$" --filter status=running 2>/dev/null || true)" ]; then
              echo "📦 Respaldando la base de datos (cifrado con age)..."
              # Fuera del subshell: el aviso de volver_atras nombra el archivo de ESTA corrida.
              DESTINO="${PREVIO}/${SERVICIO}-$(date +%Y%m%d-%H%M%S).sql.gz.age"
              (
                  set -euo pipefail
                  umask 077
                  command -v age >/dev/null 2>&1 \
                    || { echo "::error::Falta age en el PATH del runner (${PATH}): no se puede cifrar el respaldo. No se despliega."; exit 1; }
                  mkdir -p "$PREVIO"
                  chmod 700 "$PREVIO"
                  # Restos de una corrida cancelada (cifrados, pero nadie más los poda).
                  find "$PREVIO" -maxdepth 1 -type f -name "${SERVICIO}-*.parcial" -mmin +60 -delete
                  PARCIAL="${DESTINO}.parcial"
                  trap 'rm -f "$PARCIAL"' EXIT
                  trap 'exit 143' INT TERM
                  # La contraseña por MYSQL_PWD (con -p se ve en ps). --databases y
                  # --add-drop-database: el volcado trae su CREATE DATABASE/USE, que
                  # restaurar-graneros.sh necesita. --triggers incluye los que hacen
                  # la tabla solo-agregar.
                  # El awk deja pasar todo y falla si la última línea no es la marca
                  # de cierre de mariadb-dump (volcado truncado que salió con 0).
                  if ! docker exec -i "$DB_CONTENEDOR" sh -c \
                         'MYSQL_PWD="$MARIADB_ROOT_PASSWORD" mariadb-dump -uroot --single-transaction --routines --triggers --databases "$MARIADB_DATABASE" --add-drop-database' \
                       | LC_ALL=C awk '{ print } NF { ultima = $0 } END { exit (ultima ~ /^-- Dump completed on/ ? 0 : 3) }' \
                       | gzip -6 \
                       | age -r "$CLAVE_AGE" -o "$PARCIAL"; then
                      echo "::error::Falló el respaldo cifrado previo a migrar (volcado, marca de cierre, gzip o age): no se despliega."
                      exit 1
                  fi
                  TAMANO="$(stat -c %s "$PARCIAL" 2>/dev/null || echo 0)"
                  if [ "$TAMANO" -lt 512 ]; then
                      echo "::error::El respaldo cifrado pesa ${TAMANO} bytes: el volcado salió vacío. No se despliega."
                      exit 1
                  fi
                  chmod 640 "$PARCIAL"
                  mv "$PARCIAL" "$DESTINO"
                  find "$PREVIO" -maxdepth 1 -type f -name "${SERVICIO}-*.sql.gz.age" -mtime +37 -delete
                  # Los .sql en claro de antes de este cambio siguen saliendo a los 37 días.
                  find "${HOME}/respaldos" -maxdepth 1 -type f -name "${SERVICIO}-*.sql" -mtime +37 -delete
              )
          else
              echo "::warning::No hay base previa corriendo (${DB_CONTENEDOR}); se omite el respaldo."
          fi
          # --- respaldo previo: fin ---
```

En `imagen-escaneo-archivos.yml` es idéntico salvo `DB_CONTENEDOR="escaneo-archivos-graneros-app-mariadb"` y sin la
frase de los triggers en el comentario (el comando `mariadb-dump` es el mismo, con `--triggers`).

Reglas del bloque: ninguna redirección `>` a archivo (solo `>/dev/null`/`2>/dev/null`); el subshell `( … )` va como
comando suelto (no dentro de `if`, `||` ni `&&`) para que su fallo corte el paso con el `set -euo pipefail` del script.
`PREVIO` y `DESTINO` se definen fuera del subshell porque los usa `volver_atras` (`DESTINO` solo en la rama con base
corriendo: sin base queda sin definir y el aviso cae a la carpeta); `PARCIAL` sigue dentro. No usar `tee >(…)` para la marca de cierre: dentro
de una tubería la sustitución de proceso no deja `$!` en el shell padre y no se puede esperar (probado: `$!` sin
asignar con `set -u`); el `awk` en la tubería no deja nada en claro en disco y su fallo lo ve `pipefail`.

Aviso de restauración. `imagen-registro-accesos.yml:515`: cambiar
`restaurar la base es MANUAL, con el respaldo de esta corrida (${RESPALDOS})."` por

`restaurar la base es MANUAL y desde el equipo (aquí no se descifra): copiar el .sql.gz.age de esta corrida (${DESTINO:-${PREVIO:-${HOME}/respaldos/previo-despliegue}}) con ssh graneros sudo -u $(id -un) cat <ruta> > <copia> y correr deploy/respaldos/restaurar-graneros.sh $(id -un) --archivo <copia> --contenedor registro-accesos-graneros-app-mariadb --motor mariadb --detener registro-accesos-graneros-app-frankenphp,registro-accesos-graneros-app-worker (docs/RESPALDOS.md)."`

`imagen-escaneo-archivos.yml:518`: el mismo texto con `--contenedor escaneo-archivos-graneros-app-mariadb` y
`--detener escaneo-archivos-graneros-app-frankenphp,escaneo-archivos-graneros-app-scheduler`.

`docs/RESPALDOS.md`: insertar, justo antes de `## Qué cubre esto ante un hackeo (y qué no)`, esta sección (texto
exacto, salvo el ejemplo de fecha):

````markdown
## Respaldo previo a migrar (registro-accesos, escaneo-archivos)

El despliegue de registro-accesos (`imagen-registro-accesos.yml`) y de escaneo-archivos
(`imagen-escaneo-archivos.yml`) vuelca la base de su isla **antes de tocar nada**, en
`~/respaldos/previo-despliegue/<servicio>-AAAAMMDD-HHMMSS.sql.gz.age` del usuario de la isla
(`app-accesos`, `app-escaneo`). Va cifrado con la misma clave pública que el nocturno, en 640
dentro de una carpeta 700, y se poda a los **37 días**. Está en una subcarpeta porque el
nocturno rota todo `*.age` de `~/respaldos` a los 7 días. Si el volcado, su marca de cierre,
gzip o age fallan, o `age` no está en el PATH del runner, el despliegue se corta sin tocar
nada.

Es un volcado de UNA base (`--databases <base> --add-drop-database`), no de todo el servidor.
Se copia al equipo con `sudo -u <isla>` (la carpeta es 700 de la isla: `scp` no la lee) y
se restaura como los demás, indicando contenedor, motor y qué detener (escaneo-archivos no
está en `islas.conf`):

```bash
ssh graneros sudo -u app-accesos cat /srv/app-accesos/respaldos/previo-despliegue/registro-accesos-graneros-20261206-153000.sql.gz.age \
    > registro-accesos-graneros-20261206-153000.sql.gz.age
bash deploy/respaldos/restaurar-graneros.sh app-accesos \
     --archivo registro-accesos-graneros-20261206-153000.sql.gz.age \
     --contenedor registro-accesos-graneros-app-mariadb --motor mariadb \
     --detener registro-accesos-graneros-app-frankenphp,registro-accesos-graneros-app-worker

bash deploy/respaldos/restaurar-graneros.sh app-escaneo \
     --archivo escaneo-archivos-graneros-<fecha>.sql.gz.age \
     --contenedor escaneo-archivos-graneros-app-mariadb --motor mariadb \
     --detener escaneo-archivos-graneros-app-frankenphp,escaneo-archivos-graneros-app-scheduler
```

(La ruta depende del home de la isla: `getent passwd app-accesos`; hoy `/srv/app-accesos` y `/srv/app-escaneo`.) Los `.sql` en
claro de antes de este cambio siguen en `~/respaldos` hasta que César decida borrarlos; la
poda de 37 días los alcanza.
````

Runbooks de los servicios:

- `registro-accesos-graneros/README-despliegue.md:20`: reemplazar la fila completa por
  `` | Respaldos previos a migrar | `/srv/app-accesos/respaldos/previo-despliegue/registro-accesos-graneros-AAAAMMDD-HHMMSS.sql.gz.age` (age, 640 en carpeta 700, 37 días) | ``
- `escaneo-archivos-graneros/README-despliegue.md:20`: lo mismo con
  `` | Respaldos previos a migrar | `/srv/app-escaneo/respaldos/previo-despliegue/escaneo-archivos-graneros-AAAAMMDD-HHMMSS.sql.gz.age` (age, 640 en carpeta 700, 37 días) | ``
- `registro-accesos-graneros/README-despliegue.md:149-150`: `restaurar con el respaldo de esa corrida (incluye los
  triggers que hacen la` / `tabla solo-agregar).` pasa a (misma sangría de 2 espacios en la continuación):

```markdown
  restaurar con el respaldo cifrado de esa corrida (incluye los triggers que hacen
  la tabla solo-agregar): ver `docs/RESPALDOS.md`, «Respaldo previo a migrar».
```

Tests Pest de los servicios. En `registro-accesos-graneros/tests/Unit/WorkflowDeDespliegueTest.php:66` y en
`escaneo-archivos-graneros/tests/Unit/WorkflowDeDespliegueTest.php:66`, reemplazar la línea

```php
        ->and($g)->toContain('RESPALDOS="${HOME}/respaldos"')
```

por estas tres (8 espacios de sangría, como las vecinas; el resto del `it` no se toca):

```php
        ->and($g)->toContain('PREVIO="${HOME}/respaldos/previo-despliegue"')
        ->and($g)->toContain('| age -r "$CLAVE_AGE" -o "$PARCIAL"')
        ->and($g)->not->toContain('-p"$MARIADB_ROOT_PASSWORD"')
```

(Comillas simples de PHP: `$g`, `$CLAVE_AGE` y `$MARIADB_ROOT_PASSWORD` no se interpolan.) No se pueden correr en local
(sin `vendor/` ni red): los cubre el criterio en GitHub. Antes del commit, comprobar en local que los textos exigidos
están en los workflows y que el viejo ya no está:

```bash
bash $S/verificar.sh volcado-previo-cifrado 1 'for w in .github/workflows/imagen-registro-accesos.yml .github/workflows/imagen-escaneo-archivos.yml; do grep -qF "PREVIO=\"\${HOME}/respaldos/previo-despliegue\"" "$w" && grep -qF "| age -r \"\$CLAVE_AGE\" -o \"\$PARCIAL\"" "$w" && test "$(grep -cF -- "-p\"\$MARIADB_ROOT_PASSWORD\"" "$w")" -eq 0 && test "$(grep -cF "RESPALDOS=" "$w")" -eq 0 || { echo "FALLA $w"; exit 1; }; done; for t in registro-accesos-graneros escaneo-archivos-graneros; do test "$(grep -cF "RESPALDOS=" "$t/tests/Unit/WorkflowDeDespliegueTest.php")" -eq 0 && grep -qF "previo-despliegue" "$t/tests/Unit/WorkflowDeDespliegueTest.php" || { echo "FALLA $t"; exit 1; }; done'
bash $S/verificar.sh volcado-previo-cifrado 1 'for t in registro-accesos-graneros escaneo-archivos-graneros; do php -l "$t/tests/Unit/WorkflowDeDespliegueTest.php" || exit 1; done'
```

Verde (los 10 en `ok`):

```bash
bash $S/verificar.sh volcado-previo-cifrado 1 'bats deploy/tests/volcado-previo-cifrado.bats'
```

Commit: primero `git add -- deploy/tests/volcado-previo-cifrado.bats` (es nuevo: `commit --only` no acepta rutas
que git no conoce), después `git -c core.fsmonitor=false commit --only -- .github/workflows/imagen-registro-accesos.yml .github/workflows/imagen-escaneo-archivos.yml docs/RESPALDOS.md registro-accesos-graneros/README-despliegue.md escaneo-archivos-graneros/README-despliegue.md registro-accesos-graneros/tests/Unit/WorkflowDeDespliegueTest.php escaneo-archivos-graneros/tests/Unit/WorkflowDeDespliegueTest.php deploy/tests/volcado-previo-cifrado.bats`
con mensaje en español, p. ej. «Cifra con age el respaldo previo a migrar de registro-accesos y escaneo-archivos: el
volcado quedaba en claro en el VPS (Ley 21.719)».

## Verificación final

```bash
bash $S/verificar.sh volcado-previo-cifrado final 'bats deploy/tests'
bash $S/verificar.sh volcado-previo-cifrado final 'actionlint -shellcheck= -ignore "label \".+\" is unknown" .github/workflows/imagen-registro-accesos.yml .github/workflows/imagen-escaneo-archivos.yml'
bash $S/verificar.sh volcado-previo-cifrado final 'for w in .github/workflows/imagen-registro-accesos.yml .github/workflows/imagen-escaneo-archivos.yml; do sed -n "/# --- respaldo previo: inicio ---/,/# --- respaldo previo: fin ---/p" "$w" | shellcheck -S warning -s bash - || exit 1; done'
bash $S/verificar.sh volcado-previo-cifrado final 'red-team-fuzzer .'
bash $S/verificar.sh volcado-previo-cifrado final 'universal-pattern-detector --with-semgrep .'
```

- Escáneres: salida 1 = hallazgo alto, se corrige, no se ignora. No prueban ausencia de vulnerabilidades.

- Criterio local: `bats deploy/tests` sale 0 y su salida lista los 10 tests de `volcado-previo-cifrado.bats` como `ok`.
- Criterio en GitHub (además del `shell`): el job `servicios` (`.github/workflows/ci.yml:197-291`, Pint `--test` +
  Pest) en verde para `registro-accesos-graneros` y `escaneo-archivos-graneros` sobre el commit publicado. Es la
  única ejecución de los dos `WorkflowDeDespliegueTest.php` modificados: sin ese verde la tarea no está cerrada.
- Criterio en GitHub: el job `shell` (`make deploy-test`, `Makefile:138`, imagen `bats/bats:1.11.0`, Alpine con
  busybox) en verde sobre el commit publicado (`ci-github.sh`). Localmente se comprobó con el busybox del host que
  `grep -rlF`, `touch -d`, `find -mmin/-mtime`, `stat -c` y `gzip -6` funcionan; si en el CI falla por una herramienta
  de busybox, se corrige el test sin relajar aserciones.
- `actionlint` va con `-shellcheck=`: con shellcheck integrado se cuelga en el Xeon de 72 núcleos (incluso con
  `taskset`); el shellcheck del bloque se corre aparte. El `-ignore` cubre solo las etiquetas de runner propias
  (`accesos`, `escaneo`), que ya fallan igual en `develop`.
- La suite completa (job `shell`: `make shell-lint`, `deploy-test`, `respaldos-test`) corre en GitHub sobre el commit
  publicado (`ci-github.sh`).

## Pendiente para el coordinador / César (no lo hace el constructor)

1. **PATH de los runners (verificado 2026-12-06, solo lectura, `ps` y `/proc/<pid>/environ` en el VPS).** No son
   unidades systemd del sistema: cada uno corre como su usuario (`/srv/app-accesos/runner/bin/Runner.Listener run` y
   `/srv/app-escaneo/runner/bin/Runner.Listener run`, hijos de `run-helper.sh`). En los dos el PATH del Listener y el
   `.path` de los jobs son `/usr/local/bin:/usr/bin:/bin`; `age` está en `/usr/local/bin/age` (root, 755) y `gzip`
   en `/usr/bin/gzip`. `id -un` del runner es el nombre de la isla. Si se reinstala un runner, volver a mirar su
   `.path`: sin `/usr/local/bin` todo despliegue con base corriendo se corta («Falta age»).
   Ojo en escaneo: `/srv/app-escaneo/respaldos` no existe todavía; el `mkdir -p` del bloque la crea con `umask 077`
   (700). No afecta al nocturno (escaneo no está en `islas.conf`), pero si algún día entra, esa carpeta debe pasar a
   750 del grupo de la isla como las demás. En accesos `~/respaldos` ya existe (750) y el bloque no la toca.
2. Inventariar en el VPS, sin abrirlos, los `.sql` en claro que quedan: `ls -l ~/respaldos/*-graneros-*.sql` como cada
   isla (solo nombres, tamaños y permisos). Decidir si se borran ya o se dejan a la poda de 37 días.
3. `deploy/respaldos/islas.conf` de `main` no tiene `app-accesos`; el de `develop` sí (`:14`). El aviso y la doc pasan
   `--contenedor/--motor/--detener` explícitos, así que restaurar no depende de eso.

## Fuera de alcance

- Borrar los volcados `.sql` en claro que ya existen en `~/respaldos/` del VPS: espera el OK de César (la poda de 37
  días existente sigue igual).
- Restauración automática en `volver_atras`: no existe hoy y no se agrega.
- Agregar escaneo-archivos a `deploy/respaldos/islas.conf`.
- Cambiar el nombre al formato del nocturno (`isla-AAAA-MM-DD_HHMM`) o subir el volcado a R2. Ojo: el
  `.sql.gz.age` de `previo-despliegue` queda **solo en el disco del VPS** (el notebook copia `/*/respaldos/*.age` del
  primer nivel, `respaldo-pull.sh:55-61`, y R2 solo sube el nocturno), igual que los `.sql` de hoy: no darlo por
  respaldado fuera del servidor.
- Push, PR y merge: los hace el coordinador.

## Objeciones atendidas (critica-plan.md, ronda 1)

1. Restauración inservible → `--databases … --add-drop-database`, aviso con el comando completo de
   `restaurar-graneros.sh` con `--contenedor/--motor/--detener`, sección en `docs/RESPALDOS.md` y su test.
2. Retención real de 7 días y cruce con `encogio_demasiado` → carpeta propia `~/respaldos/previo-despliegue`; la poda
   heredada de `.sql` sigue en `~/respaldos`; test de que no se escribe directo en `~/respaldos`.
3. Contraseña en `ps` → `MYSQL_PWD`, y el test (b)/(d) prohíbe `-p"$MARIADB_ROOT_PASSWORD"` y `-pfalsa`.
4. `age` en el PATH → `command -v age` con «Falta age» y test con un PATH sin age; comprobación previa al merge en
   «Pendiente para el coordinador».
5. `.parcial` + `mv` → el test (d) exige `age … -o …sql.gz.age.parcial` en la bitácora.
6. Criterio con cifra no comprobable → criterio «sale 0 y lista los 10 tests como `ok`».

## Objeciones atendidas (critica-plan.md, ronda 2)

1. **[nueva]** El piso de 512 bytes no lo prueba nadie (el `vacio` lo corta el `awk` de r2) → modo `minimo` del doble
   (solo la marca de cierre) y caso `minimo:ok` que exige «El respaldo cifrado pesa». Probado: sin el
   `if [ "$TAMANO" -lt 512 ]` ese test pasa a rojo.
2. Test no verificado en el entorno del CI (busybox) → `grep -rlaF` pasa a `grep -rlF`, y el criterio exige el job
   `shell` en verde en GitHub.
- Nota atendida: el `.sql.gz.age` queda solo en el VPS → escrito en «Fuera de alcance».
- Comunes con los otros 3 repos (de sus críticas): el aviso y la doc copian con `ssh graneros sudo -u <isla> cat`
  (la carpeta es 700 y `scp` no la lee); el comentario viejo «en 600 dentro de una carpeta 700» se reemplaza y el
  test (a) lo exige; `git add` del `.bats` nuevo antes de `commit --only`.

## Objeciones descartadas

- **640 y no 600.** Se mantiene 640 porque es lo que fija el encargo del coordinador y es el modo de los `.age` del
  nocturno. Con la carpeta propia en 700 nadie más que la isla entra, y el notebook no copia `previo-despliegue`:
  en la práctica equivale a 600 (el `.parcial` nace 600 por `umask 077`). Si el coordinador prefiere 600, es cambiar
  `chmod 640` y la aserción `640`.
- Ronda 1: ninguna en su fondo. Solo se cambia el **cómo** de la 1: en vez del `age -d | gzip -dc | ssh … docker exec … mariadb`
  propuesto, se usa `restaurar-graneros.sh` con `--contenedor/--motor/--detener` (`restaurar-graneros.sh:70-76`,
  `:86-94`), porque además exige la marca de cierre (`:144`), cuenta tablas y hace su propio respaldo de seguridad
  antes de cargar; para eso el volcado lleva `--databases`, que trae el `USE`.

## Respuesta a la crítica ronda 3

Las cuatro objeciones se verificaron contra el worktree y se aceptan; ninguna se descarta.

1. **Pest en rojo en el CI** (aceptada). Confirmado: `registro-accesos-graneros/tests/Unit/WorkflowDeDespliegueTest.php:66`
   y `escaneo-archivos-graneros/tests/Unit/WorkflowDeDespliegueTest.php:66` exigen `RESPALDOS="${HOME}/respaldos"`;
   `ci.yml` job `servicios` (matriz de los dos, `pint --test` y `pest`) los corre. → Los dos tests entran en
   «Archivos que se tocan» con el reemplazo exacto de la crítica, en el `commit --only`, en una comprobación local
   (grep sobre los workflows + `php -l`) y en el criterio en GitHub. `WorkflowVuelveAtrasTest.php` no cambia
   (anotado en el diagnóstico). Además se corrigió la cita `:466` → `:465` de `RESPALDOS=` en registro-accesos.
2. **Runbooks desactualizados** (aceptada). Confirmado en `README-despliegue.md:20` de los dos servicios y
   `registro-accesos-graneros/README-despliegue.md:148-150`. → Se reemplazan con el texto exacto y el test de
   documentación del `.bats` (sigue siendo 1 de los 10) exige `previo-despliegue/<servicio>-AAAAMMDD-HHMMSS.sql.gz.age`
   en los dos README, que no quede la fila `-*.sql\` (600` y que el de registro-accesos remita a `docs/RESPALDOS.md`.
3. **El aviso da la carpeta y no el archivo** (aceptada, con un matiz). `DESTINO` se calcula fuera del subshell, pero
   dentro de la rama con base corriendo (no junto a `PREVIO`): si no hay base no se escribe archivo, y un `DESTINO`
   definido haría que el aviso nombrara un archivo inexistente. Así `${DESTINO:-${PREVIO:-…}}` cae a la carpeta solo
   cuando no hubo respaldo. El test del aviso exige `${DESTINO:-`.
4. **Citas** (aceptada). Confirmado: `restaurar-graneros.sh:144` es el `age -d`, la marca de cierre se exige en
   `:146-148` y la carga MariaDB está en `:232-234`. Corregidas en el diagnóstico.

Comunes con la crítica r3 del plan hermano de control-acceso (aplican igual acá): se agregan `red-team-fuzzer .` y
`universal-pattern-detector --with-semgrep .` a la verificación final, y el test (b) afirma `umask 077`,
`trap 'rm -f "$PARCIAL"' EXIT` y `trap 'exit 143' INT TERM` (sin ellos el test seguía verde). El conteo sigue en 10.

Comprobado por el arquitecto el 2026-12-06 en un worktree temporal (ya borrado) con el `.bats` y la implementación
copiados tal cual de este plan: rojo 10/10 por la razón esperada sobre `HEAD`, verde 10/10 tras implementar; borrando
`umask 077` el test (b) cae con «falta umask 077»; la comprobación local de textos sale 1 sobre `HEAD` y 0 tras
implementar; shellcheck del bloque limpio; y con el `vendor/` de `~/Dev/muni/plataforma-graneros` enlazado (no
copiado) `pest --colors=never tests/Unit/WorkflowDeDespliegueTest.php tests/Unit/WorkflowVuelveAtrasTest.php` de
escaneo-archivos dio 14 passed y `pint --test` del test modificado, passed.

Permisos 640: no los objeta la ronda 3; se mantienen (encargo del coordinador, igual que el nocturno y el plan hermano
sellado de dispositivos). **Decisión pendiente de César** solo si quiere 600: cambiar `chmod 640` y las aserciones.

## Reglas para el constructor

- Sin Docker, sin red, sin ssh. No leer `.env` ni ningún secreto.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), este plan, la crítica ni la skill.
- Un commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, mensaje en español, sin atribución a
  IA ni `Co-Authored-By`. Sin push.
- No relajar, saltar ni borrar aserciones del test de aceptación ni de los tests existentes; si un test parece
  equivocado, detenerse y reportarlo.
- Tocar solo los archivos listados en la tarea.

PLAN_LISTO
