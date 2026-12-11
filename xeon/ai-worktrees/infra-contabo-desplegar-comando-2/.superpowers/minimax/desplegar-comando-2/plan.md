# Plan desplegar-comando-2: `hefesto desplegar --aplicar`, `--cortar`, `--retirar` con reversión y CNAME colgante

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: `infra-contabo` (Hefesto, cuenta personal; nunca Graneros). Worktree:
`/home/cesar/ai-worktrees/infra-contabo-desplegar-comando-2`, rama `feature/desplegar-comando-2` desde
`origin/feature/hefesto-desplegar` (PR #66). Diseño aprobado: `docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md`
§4.3 y **§11 (anexo del 1-dic, commit 9b68f88)**. Se asume integrado antes el carril `desplegar-smoke-argv`
(`smoke.cmd` es arreglo argv); este carril no toca `isla-desplegar`, el tablero ni la restauración, así que no choca.

## Diagnóstico

- `scripts/hefesto-desplegar.sh:402-404` acepta `--aplicar | --cortar | --retirar` solo para salir en `:420-423` con
  `2 NO_DISPONIBLE` («llega con el plan desplegar-comando-2»); `:424-426` es el uso; `:11` lista las salidas 0-4 (falta
  el 5 `REVERSION_FALLIDA` de §11.2); `:431-433` exige `git sops yq jq age-keygen`; `:435-438` despacha.
  `publicar()` (`:110-128`) fija el título `desplegar: $SLUG ($ACCION)` y un cuerpo de PR de «isla preparada».
- `tests/hefesto-desplegar.bats:204-220` exige hoy `NO_DISPONIBLE` para los tres: se reescribe en la tarea 3.
  `:633-636` exige un único `mktemp` en `hefesto-desplegar.sh` y ningún `/tmp` en él: el código nuevo no agrega
  `mktemp` (el diario usa `<archivo>.tmp.$$` + `mv`) ni `/tmp`.
- No hay cliente de la API de Cloudflare: el único uso (`scripts/cf-apex/crear-hooks.sh:13-22`) pone el token en argv
  con `-H "Authorization: Bearer $CF_T"` (hallazgo aparte, fuera de alcance). `group_vars/contabo/vars.yml` no tiene
  `hefesto_cf_zona_id` (grep vacío) y sops no tiene `cloudflare_api_token`: son prerrequisitos de César (§11.6), los
  tests los simulan.
- No existe ejecutor remoto: ni `roles/islas/files/isla-operar` ni `make isla-operar`. El patrón de ad hoc como root es
  `Makefile:124` (`confirmar`) y `:192` (`respaldo-restaurar-prueba`): `ansible $(SERVIDOR) -b -m ansible.builtin.command
  -a "…" $(ANSIBLE_EXTRA)$(SELECCION)`. Ansible ad hoc no conserva el código de salida y agrega stderr DESPUÉS de stdout
  (por eso el contrato es la ÚLTIMA línea que empieza con `ISLA_OPERAR`, no la última línea).
- `roles/islas/files/isla-desplegar:1-31` corre como la isla y sale 0 OK · 1 FALLIDO/REVERTIDO · 2 uso · 3 en curso ·
  4 REVERSION_FALLIDA, con una línea `DESPLIEGUE_*`; resuelve `-f` contra el directorio actual
  (`docs/runbook-isla-calify.md:126-129`: el `cd ~/repo` importa) y usa `docker-compose.endurecido.yml` y el servicio
  `api` por omisión. Root llega al dockerd rootless con `XDG_RUNTIME_DIR=/run/user/<uid>` y
  `DOCKER_HOST=unix:///run/user/<uid>/docker.sock` (`roles/islas/files/islas-tablero:290-296`).
  `roles/islas/tasks/main.yml:85-95` instala los programas de las islas (0755, los corre la isla).
- El servicio del túnel se llama `cloudflared` (`docs/plantillas/isla/cloudflared.compose.yml:11`).
- Respaldo: el repo restic de una isla es `isla-<slug>` (`roles/respaldos/vars/main.yml:18-28`) y
  `respaldo snapshot <repo>` imprime `repo=… snapshot=<id> ultimo=… horas=<h>` (`roles/respaldos/files/respaldo:11,387-405`).
- Compuerta del corte: `scripts/hefesto-estado --json <slug>` (`:101-106`) entrega `.islas[0]` con `salud.estado`
  (`ok|falla|sin_dato`, `islas-tablero:280-330`) y `fuentes.{smoke,restauracion}.{ok,medido_el}` (`islas-tablero:426-427`);
  `HEFESTO_ESTADO_ARCHIVO` (`hefesto-estado:51-59`) deja a los tests darle un estado.json.
- `islas/portal.yml` y `islas/control.yml` no traen `runner` ni `gestion` (son manuales, entrada `borde`), y
  `islas/calify.yml` es manual (sin `gestion`): **todas las acciones nuevas exigen `gestion: comando`** (`ISLA_MANUAL`, 3),
  así que nunca las leen más allá de ese campo. `schemas/isla-v1.schema.json` **no cambia** en este carril.
- La isla de prueba es `tests/fixtures/esquemas/isla-comando.yml` (tallerperez, `entrada: tunel`, `dominio`
  `tallerperez.hefesto-studio.cl`, `puertos.admin.dominio` `admin-tallerperez.hefesto-studio.cl`).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No.** Son tres flujos lineales en bash con un registro write-ahead y su inverso explícito por
etapa; un Command/Memento formal (objetos con `ejecutar/deshacer`) no tiene dónde vivir en un script de shell sin
inventar una mini-infraestructura que el lector tendría que aprender. La reversión se escribe como funciones con nombre
(`revertir_corte`, `deshacer_retiro`) que leen el diario: misma idea, sin ceremonia.

## Decisiones del arquitecto (dentro de la spec §11; no se discuten en las tareas)

1. **Semántica de revertir.** Automática dentro de la corrida y explícita solo para el corte (spec §11.2):
   - `--aplicar`: `make apply` no se deshace (declarativo). Si `isla-desplegar` falla en un **primer** despliegue (el
     diario no tiene `etiqueta`), `isla-operar cortar-entrada` y luego `bajar` (`down` sin `-v`); con versión anterior,
     la vuelta atrás es la de `isla-desplegar` y el comando solo la informa.
   - `--cortar`: el previo completo (todos los A/AAAA/CNAME del nombre, con id) se escribe en el diario **antes** del
     primer cambio; si el alta o la verificación fallan se restaura el previo. `--revertir cortar` lo deshace después.
   - `--retirar`: hasta el borrado del túnel, un fallo recrea los registros borrados (del diario) y corre
     `abrir-entrada`; después, `RETIRO_INCOMPLETO` y la corrida siguiente retoma desde `bajar`.
   - `--revertir aplicar|retirar` sale 2 `REVERTIR_NO_SOPORTADO` con la explicación de §11.2.
2. **CNAME colgante.** El destino liberado es `<t>.cfargotunnel.com`, con `<cuenta> <t>` sacados del token del túnel en
   sops por una tubería `sops | base64 -d | jq` (el secreto `s` nunca sale a variable, argv ni mensaje). Antes de tocar
   nada se lista la zona entera (paginada): otro nombre con contenido = ese host → `RETIRO_REGISTRO_AJENO`. Después de
   borrar túnel y bajar se relista: queda un A/AAAA/CNAME con un nombre de la isla, o cualquier registro con contenido =
   ese host, o el túnel no figura con `deleted_at` → `RETIRO_CNAME_COLGANTE` (3), una línea `COLGANTE …` por hallazgo
   en stderr, diario en `retirando`, sin PR.
3. `--cortar` y `--retirar` también exigen `main` alineado con `origin/main` (la definición que se usa es la mergeada);
   `--revertir cortar` no (es la orden de emergencia: solo usa el diario y sops).
4. Corte con previo vacío (nombre sin registros): se crea el CNAME y su reversión lo borra (inverso exacto). Corte con un
   registro de otro tipo en el nombre (TXT, MX…): `CORTE_NOMBRE_OCUPADO` (3), no se toca.
5. «Destino liberado» en `--revertir cortar`: el túnel previo se consulta en la **cuenta del túnel de la isla**; si la
   consulta falla, no existe o tiene `deleted_at`, no se restaura (falla cerrado).
6. Cliente de Cloudflare: `curl -sS --fail-with-body --max-time 30 --proto =https -K - -X <MÉTODO> [-H 'Content-Type:
   application/json' --data-binary <json sin secretos>] <URL>`; la configuración de stdin es exactamente
   `printf 'header = "Authorization: Bearer %s"\n' "$CF_TOKEN"` (printf interno de bash). Base constante
   `readonly CF_BASE=https://api.cloudflare.com/client/v4`; `CURL="${CURL_BIN:-curl}"` cambia el binario, nunca el host.
7. `isla-operar` usa siempre `docker-compose.endurecido.yml` y deja a `isla-desplegar` sus valores por omisión (las islas
   de `gestion: comando` nacen del preset con ese compose). Una lista de compose por isla queda fuera de alcance.

## Contratos (los fijan los tests; copiar tal cual)

**Salidas** (`hefesto-desplegar.sh`): 0 ok · 1 entrada rechazada · 2 uso · 3 conflicto de estado · 4 herramienta externa
· 5 `REVERSION_FALLIDA`. Códigos nuevos: `ETIQUETA_INVALIDA` 2, `REVERTIR_NO_SOPORTADO` 2, `ISLA_DESCONOCIDA` 3,
`ISLA_MANUAL` 3, `RAMA_NO_MAIN` 3, `ISLA_RETIRADA` 3, `DIARIO_OCUPADO` 3, `CF_SIN_CONFIGURAR` 4,
`TUNEL_TOKEN_INVALIDO` 3, `OPERAR_SIN_RESPUESTA` 4, `APLICAR_APPLY_FALLIDO` 4, `APLICAR_FALLIDO` 4,
`APLICAR_REVERTIDO` 4, `DESPLIEGUE_EN_CURSO` 3, `CORTE_SIN_APLICAR` 3, `CORTE_SIN_VOLCADO` 3, `CORTE_COMPUERTA` 3,
`CORTE_NOMBRE_OCUPADO` 3, `CORTE_FALLIDO` 4, `CF_FALLA` 4, `REVERTIR_SIN_CORTE` 3, `REVERTIR_SIN_PREVIO` 3,
`REVERTIR_DERIVA` 3, `REVERTIR_DESTINO_LIBERADO` 3, `NOMBRE_FUERA_DE_ZONA` 1, `RETIRO_REGISTRO_AJENO` 3,
`RETIRO_SIN_RESPALDO` 3, `RETIRO_FALLIDO` 4, `RETIRO_INCOMPLETO` 4, `RETIRO_CNAME_COLGANTE` 3, `REVERSION_FALLIDA` 5.

**Argumentos**: `hefesto desplegar <slug> (--solo-preparar | --proyecto <ruta> | --aplicar --etiqueta <e> | --cortar |
--retirar | --revertir cortar) [--json] [--sin-pr]`. Dos acciones juntas, `--etiqueta` sin `--aplicar`, `--aplicar`
sin `--etiqueta` o `--revertir` sin valor/con otro valor → `USO`; `--revertir aplicar|retirar` → `REVERTIR_NO_SOPORTADO`
(mensaje: aplicar se revierte con `--aplicar --etiqueta <anterior>`; retirar no tiene inverso pasado el borrado del
túnel, lo que vuelve es el respaldo final). Etiqueta: `^[A-Za-z0-9][A-Za-z0-9_.-]{0,127}$` y distinta de `latest`.
`accion` en el JSON: `aplicar`, `cortar`, `revertir-cortar`, `retirar`. Texto: `DESPLEGAR <accion> <slug> <estado>[ pr=…]`
y luego `PENDIENTE …`. Estados: `aplicada`; `cortada`|`sin_cambios`; `revertida`; `retirada`|`sin_cambios`.
`PENDIENTE VOLCADO` tras `--aplicar` mientras el diario no tenga `volcado.restaurado_el`; `PENDIENTE AVISAR_ALIAS:<d>`
por cada `dominios[].nombre` que no sea `hefesto-studio.cl` ni termine en `.hefesto-studio.cl`.

**Diario** (`${HEFESTO_DESPLEGAR_ESTADO:-$HOME/.local/state/hefesto-desplegar}/<SERVIDOR>/<slug>/diario.json`, carpeta
0700, archivo 0600, `diario.lock` con `flock -n` en el fd 8, escritura `diario.json.tmp.$$` + `mv`). Inicial:
`{"version":1,"slug":…,"servidor":…,"estado":"nueva","etapa":null,"etiqueta":null,"aplicada_el":null,
"volcado":{"restaurado_el":null},"corte":null,"retiro":null}`. `estado`: `nueva|aplicada|cortada|retirando|retirada`.
`etapa`: `null|aplicando|cortando|revirtiendo-corte|retirando|tunel-borrado`. `corte`: `{nombre, tunel (host),
previo: [registros completos con id] | "desconocido", cortado_el}`. `retiro`: `{estado_previo, snapshot, borrados:
[registros completos], tunel_borrado_el}`. Fechas `AAAA-MM-DDTHH:MM:SSZ` (UTC). Nunca un secreto. El candado se toma
**antes** de leer el diario.

**isla-operar** (`roles/islas/files/isla-operar <slug> <acción> [<etiqueta>]`, root): acciones `desplegar <e>`,
`cortar-entrada`, `abrir-entrada`, `bajar`, `respaldo-final`. Todo lo de docker con
`runuser -u isla-<slug> -- env -i -C <home>/repo HOME=<home> XDG_RUNTIME_DIR=/run/user/<uid>
DOCKER_HOST=unix:///run/user/<uid>/docker.sock PATH=/usr/local/bin:/usr/bin:/bin …` (uid y home de
`getent passwd isla-<slug>`; home tiene que ser `/srv/islas/<slug>`): `desplegar` →
`/usr/local/sbin/isla-desplegar <e>` (reenvía su salida, hasta 4000 bytes); las de compose → `docker compose
--project-directory <home>/repo --env-file <home>/config/app.env -f docker-compose.endurecido.yml stop cloudflared |
start cloudflared | down` (salida de docker a /dev/null). `respaldo-final` como root: `respaldo backup isla-<slug>` y, si
sale 0, `respaldo snapshot isla-<slug>`. Última línea: `ISLA_OPERAR accion=<a> rc=<rc>` (+ ` resultado=<DESPLIEGUE_…|NINGUNO>`
en desplegar; + ` snapshot=<id|-> horas=<h|->` en respaldo-final, con `rc=1` si el id no cumple `^[0-9a-f]{8,64}$` o
las horas no son número). Sale 0 tras la línea; 2 en uso (sin línea). Binarios fijos `RUNUSER=/usr/sbin/runuser`,
`RESPALDO=/usr/local/sbin/respaldo`, `GETENT=getent`; solo con `ISLA_OPERAR_MODO_TEST=1` **y** la copia fuera de
`/usr/local` (`[[ … && $yo != /usr/local/* ]]`, mismo resguardo que `isla-desplegar:55-61`) se aceptan `RUNUSER_BIN`,
`RESPALDO_BIN`, `GETENT_BIN` y no se exige root.

**Comando → servidor**: `"$MAKE" -C "$RAIZ" -s apply TAGS=islas VIA=vpn` y
`"$MAKE" -C "$RAIZ" -s isla-operar ISLA=<slug> ACCION=<a> [ETIQUETA=<e>] VIA=vpn`, con `MAKE="${MAKE_BIN:-make}"`.
El resultado se lee de la ÚLTIMA línea que calce `^ISLA_OPERAR accion=<a esperada> rc=[0-9]+( .*)?$`; sin ella →
`OPERAR_SIN_RESPUESTA` (4). El código de salida de make no decide nada.

## Regla para todo simulado que registre argv (obligatoria)

Cada stub de `tests/stubs/` que registre argumentos lo hace con `printf '%s\0' "$@" > <archivo>.argv` (un archivo por
llamada, separador NUL) y los tests los leen con `llamadas` (Python separa por `\0`). **Nunca `$*`, `"$@"` unido con
espacios, `echo "$@"` ni `printf '%s ' "$@"`** para registrar argv: una revisión anterior rechazó exactamente eso (pierde
los límites y oculta un `-K -` partido o un token pegado). Las líneas de `$STUB_DIR/orden` son solo un orden legible de
operaciones, no un registro de argv. `tests/stubs/hefesto-gh` (preexistente) no se toca.

## Stubs y ayudante (los crea la tarea 1, salvo los de isla-operar que crea la tarea 2; código literal)

```bash
# tests/stubs/hefesto-cf-curl
#!/usr/bin/env bash
# curl simulado de la API de Cloudflare para hefesto desplegar (plan desplegar-comando-2). Sin red: la zona y los
# túneles viven en $CF_ESTADO ({zona, registros: [...], tuneles: {"<cuenta>/<túnel>": {deleted_at}}}).
# Cada llamada deja $STUB_DIR/curl/<n>.argv (argumentos separados por NUL: nunca "$*", se conservan los límites) y
# <n>.cfg (lo que llegó por stdin con -K -), y una línea «curl <MÉTODO> <ruta>» en $STUB_DIR/orden.
# Exige el token de prueba $CF_TOKEN_ESPERADO en la configuración de stdin, nunca en argv.
#   CF_FALLA="<MÉTODO> <regex ERE de la ruta>"      falla toda llamada que calce
#   CF_FALLA_UNA="<MÉTODO> <regex ERE de la ruta>"  falla solo la primera que calce
#   CF_TUNEL_NO_BORRA=1                             DELETE del túnel contesta bien pero no lo borra
#   CF_REAPARECE='<registro JSON>'                  al borrar el túnel, ese registro aparece en la zona
set -uo pipefail
: "${CF_ESTADO:?falta CF_ESTADO}" "${STUB_DIR:?falta STUB_DIR}" "${CF_TOKEN_ESPERADO:?falta CF_TOKEN_ESPERADO}"
mkdir -p "$STUB_DIR/curl"
n=$(find "$STUB_DIR/curl" -name '*.argv' | wc -l)
n=$(printf '%04d' "$((n + 1))")
printf '%s\0' "$@" > "$STUB_DIR/curl/$n.argv"
metodo=GET url="" cuerpo="" cfg=0
while (($#)); do
  case $1 in
    -X) metodo=$2; shift 2 ;;
    --data-binary | --data | -d) cuerpo=$2; shift 2 ;;
    -K) [[ $2 == - ]] && cfg=1; shift 2 ;;
    -H | -o | -w | --max-time | --connect-timeout | --proto) shift 2 ;;
    https://* | http://*) url=$1; shift ;;
    *) shift ;;
  esac
done
if ((cfg)); then cat > "$STUB_DIR/curl/$n.cfg"; else : > "$STUB_DIR/curl/$n.cfg"; fi
base=https://api.cloudflare.com/client/v4
ruta=${url#"$base"}
consulta=""
if [[ $ruta == *\?* ]]; then
  consulta=${ruta#*\?}
  ruta=${ruta%%\?*}
fi
printf 'curl %s %s\n' "$metodo" "$ruta" >> "$STUB_DIR/orden"

responder() { printf '%s\n' "$1"; exit "${2:-0}"; }
error_cf() { responder "$(jq -cn --argjson c "$1" --arg m "$2" '{success: false, errors: [{code: $c, message: $m}], result: null}')" 22; }
ok() { responder "$(jq -cn --argjson r "$1" '{success: true, errors: [], result: $r}')"; }
guardar() { printf '%s\n' "$1" > "$CF_ESTADO"; }

[[ $url == "$base/"* ]] || error_cf 7000 "host no permitido"
grep -qxF "header = \"Authorization: Bearer $CF_TOKEN_ESPERADO\"" "$STUB_DIR/curl/$n.cfg" ||
  error_cf 10000 "sin autorizacion"
if [[ -n ${CF_FALLA:-} ]]; then
  read -r fm fr <<<"$CF_FALLA"
  [[ $metodo == "$fm" && $ruta =~ $fr ]] && error_cf 1001 "falla simulada"
fi
if [[ -n ${CF_FALLA_UNA:-} && ! -e $STUB_DIR/falla-una-hecha ]]; then
  read -r fm fr <<<"$CF_FALLA_UNA"
  if [[ $metodo == "$fm" && $ruta =~ $fr ]]; then
    : > "$STUB_DIR/falla-una-hecha"
    error_cf 1001 "falla simulada"
  fi
fi

estado=$(cat "$CF_ESTADO")
re_reg='^/zones/([0-9a-f]{32})/dns_records(/([0-9a-f]{32}))?$'
re_tun='^/accounts/([0-9a-f]{32})/cfd_tunnel/([0-9a-f-]{36})(/connections)?$'
# shellcheck disable=SC2016 # es un filtro de jq: $id es de jq, no de bash
normalizar='{id: $id, type: .type, name: .name, content: .content, proxied: (.proxied // false), ttl: (.ttl // 1)}'

if [[ $ruta =~ $re_reg ]]; then
  zona=${BASH_REMATCH[1]} id=${BASH_REMATCH[3]}
  [[ $zona == "$(jq -r '.zona' <<<"$estado")" ]] || error_cf 7003 "zona desconocida"
  existe=false
  [[ -n $id ]] && jq -e --arg id "$id" 'any(.registros[]; .id == $id)' <<<"$estado" > /dev/null && existe=true
  case "$metodo ${id:+id}" in
    "GET ")
      pagina=$(sed -nE 's/(^|.*&)page=([0-9]+).*/\2/p' <<<"$consulta")
      por=$(sed -nE 's/(^|.*&)per_page=([0-9]+).*/\2/p' <<<"$consulta")
      responder "$(jq -c --argjson p "${pagina:-1}" --argjson n "${por:-100}" '
        .registros as $r | ($r | length) as $t | $r[(($p - 1) * $n):($p * $n)] as $pag
        | {success: true, errors: [], result: $pag,
           result_info: {page: $p, per_page: $n, count: ($pag | length), total_count: $t,
                         total_pages: ((($t + $n - 1) / $n) | floor)}}' <<<"$estado")" ;;
    "POST ")
      nid=$(printf 'registro-%s-%s' "$n" "$(jq '.registros | length' <<<"$estado")" | sha256sum | cut -c1-32)
      nuevo=$(jq -c --arg id "$nid" "$normalizar" <<<"$cuerpo" 2>/dev/null) || error_cf 9207 "cuerpo invalido"
      guardar "$(jq -c --argjson r "$nuevo" '.registros += [$r]' <<<"$estado")"
      ok "$nuevo" ;;
    "PUT id")
      $existe || error_cf 81044 "registro inexistente"
      nuevo=$(jq -c --arg id "$id" "$normalizar" <<<"$cuerpo" 2>/dev/null) || error_cf 9207 "cuerpo invalido"
      guardar "$(jq -c --argjson r "$nuevo" '.registros |= map(if .id == $r.id then $r else . end)' <<<"$estado")"
      ok "$nuevo" ;;
    "DELETE id")
      $existe || error_cf 81044 "registro inexistente"
      guardar "$(jq -c --arg id "$id" '.registros |= map(select(.id != $id))' <<<"$estado")"
      ok "$(jq -cn --arg id "$id" '{id: $id}')" ;;
    *) error_cf 7001 "metodo no soportado" ;;
  esac
elif [[ $ruta =~ $re_tun ]]; then
  clave="${BASH_REMATCH[1]}/${BASH_REMATCH[2]}" t=${BASH_REMATCH[2]} con=${BASH_REMATCH[3]}
  tun=$(jq -c --arg k "$clave" '.tuneles[$k] // empty' <<<"$estado")
  [[ -n $tun ]] || error_cf 1003 "tunel inexistente"
  case "$metodo $con" in
    "GET ") ok "$(jq -c --arg t "$t" '{id: $t, deleted_at: .deleted_at}' <<<"$tun")" ;;
    "DELETE /connections") ok '{}' ;;
    "DELETE ")
      if [[ -z ${CF_TUNEL_NO_BORRA:-} ]]; then
        estado=$(jq -c --arg k "$clave" '.tuneles[$k].deleted_at = "2026-12-01T12:00:00Z"' <<<"$estado")
      fi
      if [[ -n ${CF_REAPARECE:-} ]]; then
        estado=$(jq -c --argjson r "$CF_REAPARECE" '.registros += [$r]' <<<"$estado")
      fi
      guardar "$estado"
      ok "$(jq -cn --arg t "$t" '{id: $t}')" ;;
    *) error_cf 7001 "metodo no soportado" ;;
  esac
else
  error_cf 7003 "ruta desconocida"
fi
```

```bash
# tests/stubs/hefesto-make
#!/usr/bin/env bash
# make simulado para hefesto desplegar (plan desplegar-comando-2): nada llega a un servidor. Cada llamada deja
# $STUB_DIR/make/<n>.argv (argumentos separados por NUL: nunca "$*") y una línea «make apply» o
# «make isla-operar <acción>» en $STUB_DIR/orden.
#   apply        sale $STUB_MAKE_APPLY_RC (0)
#   isla-operar  imprime ruido de Ansible antes y DESPUÉS de la línea del contrato
#                «ISLA_OPERAR accion=<a> rc=<rc>[ …]» y sale 0 (como Ansible con isla-operar, que siempre sale 0):
#                rc de $STUB_DIR/operar-<acción>.rc (0); en desplegar « resultado=<…>» de
#                $STUB_DIR/operar-desplegar.resultado (DESPLIEGUE_OK); en respaldo-final « snapshot=… horas=…» de
#                $STUB_DIR/operar-respaldo-final.extra (snapshot=5f3a9c21 horas=0). Con
#                $STUB_DIR/operar-<acción>.sin-contrato no hay línea de contrato y sale 4 (Ansible no llegó).
set -uo pipefail
: "${STUB_DIR:?falta STUB_DIR}"
mkdir -p "$STUB_DIR/make"
n=$(find "$STUB_DIR/make" -name '*.argv' | wc -l)
printf '%s\0' "$@" > "$STUB_DIR/make/$(printf '%04d' "$((n + 1))").argv"
objetivo="" accion=""
for a in "$@"; do
  case $a in
    apply | isla-operar) objetivo=$a ;;
    ACCION=*) accion=${a#ACCION=} ;;
  esac
done
case $objetivo in
  apply)
    printf 'make apply\n' >> "$STUB_DIR/orden"
    exit "${STUB_MAKE_APPLY_RC:-0}" ;;
  isla-operar)
    printf 'make isla-operar %s\n' "$accion" >> "$STUB_DIR/orden"
    if [[ -e $STUB_DIR/operar-$accion.sin-contrato ]]; then
      echo "contabo | UNREACHABLE! => {\"changed\": false, \"unreachable\": true}"
      exit 4
    fi
    rc=$(cat "$STUB_DIR/operar-$accion.rc" 2>/dev/null || echo 0)
    extra=""
    case $accion in
      desplegar) extra=" resultado=$(cat "$STUB_DIR/operar-desplegar.resultado" 2>/dev/null || echo DESPLIEGUE_OK)" ;;
      respaldo-final) extra=" $(cat "$STUB_DIR/operar-respaldo-final.extra" 2>/dev/null || echo 'snapshot=5f3a9c21 horas=0')" ;;
    esac
    echo "contabo | CHANGED | rc=0 >>"
    echo "DESPLIEGUE_OK etiqueta=ruido-que-no-es-el-contrato"
    echo "ISLA_OPERAR accion=$accion rc=$rc$extra"
    echo "aviso: línea de stderr que Ansible agrega al final"
    exit 0 ;;
  *) exit 2 ;;
esac
```

```bash
# tests/desplegar-ayudante.bash
# Ayudante de los bats de `hefesto desplegar --aplicar/--cortar/--retirar` (plan desplegar-comando-2). Se carga
# después de `load ayudante`. Un repo de prueba con la isla tallerperez (gestion: comando) ya en main y publicado,
# sops con un token de API y un token de túnel FALSOS, y Cloudflare, make y gh simulados: nada sale a la red ni a un
# servidor. Todo registro de argv de los simulados va separado por NUL.

ZONA=0123456789abcdef0123456789abcdef
CUENTA=fedcba9876543210fedcba9876543210
TUNEL=11111111-2222-4333-8444-555555555555
TUNEL_HOST="$TUNEL.cfargotunnel.com"
OTRO_TUNEL=99999999-8888-4777-8666-555555555555
TOKEN_API=cfprueba_NOESREAL_0123456789abcdef # gitleaks:allow (valor falso de prueba)
SECRETO_TUNEL=SECRETOTUNELPRUEBA0123456789 # gitleaks:allow (valor falso de prueba)
NOMBRE=tallerperez.hefesto-studio.cl
ADMIN=admin-tallerperez.hefesto-studio.cl

# rid <n>: id de registro DNS de prueba (32 hex).
rid() { printf '%032x' "$1"; }

# preparar_desplegar: el repo de prueba, en main alineado con origin/main.
preparar_desplegar() {
  preparar_repo
  mkdir -p "$REPO/bin" "$REPO/schemas" "$REPO/islas"
  cp "$RAIZ/bin/hefesto" "$REPO/bin/"
  cp "$RAIZ"/scripts/hefesto-*.py "$RAIZ/scripts/hefesto-estado" "$REPO/scripts/"
  cp "$RAIZ"/schemas/*.schema.json "$REPO/schemas/"
  cp "$RAIZ"/islas/*.yml "$REPO/islas/"
  cp "$RAIZ/tests/fixtures/esquemas/isla-comando.yml" "$REPO/islas/tallerperez.yml"
  printf 'hefesto_cf_zona_id: "%s"\n' "$ZONA" >> "$REPO/group_vars/contabo/vars.yml"
  TOKEN_TUNEL=$(jq -cn --arg a "$CUENTA" --arg t "$TUNEL" --arg s "$SECRETO_TUNEL" '{a: $a, t: $t, s: $s}' | base64 -w0)
  (cd "$REPO" && sops set group_vars/contabo/secretos.sops.yaml '["cloudflare_api_token"]' "\"$TOKEN_API\"" &&
    sops set group_vars/contabo/secretos.sops.yaml '["islas_secretos"]["tallerperez"]["CLOUDFLARED_TUNNEL_TOKEN"]' \
      "\"$TOKEN_TUNEL\"")
  export GIT_CONFIG_GLOBAL=/dev/null GIT_CONFIG_NOSYSTEM=1
  export GIT_AUTHOR_NAME=prueba GIT_AUTHOR_EMAIL=prueba@ejemplo.invalid
  export GIT_COMMITTER_NAME=prueba GIT_COMMITTER_EMAIL=prueba@ejemplo.invalid
  git -C "$REPO" init -q -b main
  git -C "$REPO" add -A
  git -C "$REPO" commit -qm base
  git init -q --bare "$BATS_TEST_TMPDIR/remoto.git"
  git -C "$REPO" remote add origin "$BATS_TEST_TMPDIR/remoto.git"
  git -C "$REPO" push -q -u origin main
  export STUB_DIR="$BATS_TEST_TMPDIR/stub" STUB_LOG="$BATS_TEST_TMPDIR/gh.log"
  export GH_BIN="$RAIZ/tests/stubs/hefesto-gh" CURL_BIN="$RAIZ/tests/stubs/hefesto-cf-curl"
  export MAKE_BIN="$RAIZ/tests/stubs/hefesto-make" CF_ESTADO="$BATS_TEST_TMPDIR/cf.json"
  export CF_TOKEN_ESPERADO="$TOKEN_API" HEFESTO_DESPLEGAR_ESTADO="$BATS_TEST_TMPDIR/estado"
  export HEFESTO_ESTADO_ARCHIVO="$BATS_TEST_TMPDIR/tablero.json"
  mkdir -p "$STUB_DIR"
  : > "$STUB_LOG"
  : > "$STUB_DIR/orden"
  cf_estado
}

H() { "$REPO/bin/hefesto" desplegar "$@"; }

# cf_estado [jq]: la zona simulada con el túnel de la isla vivo; el jq opcional agrega registros u otros túneles.
cf_estado() {
  jq -n --arg z "$ZONA" --arg k "$CUENTA/$TUNEL" "{zona: \$z, registros: [], tuneles: {(\$k): {deleted_at: null}}}
    | ${1:-.}" > "$CF_ESTADO"
}

# registros [nombre]: los registros de la zona simulada (de un nombre), como arreglo JSON compacto sin id.
registros() {
  jq -c --arg n "${1:-}" '[.registros[] | select($n == "" or .name == $n) | {type, name, content, proxied, ttl}]' \
    "$CF_ESTADO"
}

diario() { printf '%s' "$HEFESTO_DESPLEGAR_ESTADO/contabo/tallerperez/diario.json"; }

# diario_jq <filtro>: aplica un jq al diario (lo que otro carril escribiría, p. ej. volcado.restaurado_el).
diario_jq() {
  local d
  d=$(diario)
  jq "$1" "$d" > "$d.prueba" && mv "$d.prueba" "$d"
}

# tablero_ok [jq]: estado.json del tablero con la isla sana y smoke y restauración medidos dentro de un minuto.
tablero_ok() {
  local despues
  despues=$(date -u -d '+1 minute' +%Y-%m-%dT%H:%M:%SZ)
  jq -n --arg m "$despues" '{version: 1, generado_el: $m, islas: [{slug: "tallerperez", cliente: "taller-perez",
    estado: "ok", canal: "estable", salud: {estado: "ok", fallidos: []},
    fuentes: {vencimientos: null, smoke: {ok: true, medido_el: $m, detalle: "-"},
              restauracion: {ok: true, medido_el: $m, detalle: "-"}}}]}' | jq "${1:-.}" > "$HEFESTO_ESTADO_ARCHIVO"
}

# aplicada: tallerperez con --aplicar en verde (etiqueta v1) y, opcional, el volcado restaurado.
aplicada() {
  H tallerperez --aplicar --etiqueta v1 > /dev/null
  [[ ${1:-} != con-volcado ]] || diario_jq '.volcado.restaurado_el = "2026-12-01T00:00:00Z"'
  : > "$STUB_DIR/orden"
}

# llamadas <curl|make>: cada llamada registrada, como arreglo JSON de sus argumentos (leídos con límites NUL).
llamadas() {
  local f
  for f in "$STUB_DIR/$1"/*.argv; do
    [[ -e $f ]] || continue
    python3 -I -c 'import json, sys
print(json.dumps(open(sys.argv[1], "rb").read().decode().split("\0")[:-1], ensure_ascii=False, separators=(",", ":")))' "$f"
  done
}

# sin_secretos <texto…>: ni el token de la API ni el secreto del túnel aparecen en el texto, en los argv registrados
# (curl, make, gh), en el diario ni en el repo; el token de la API sí llegó a curl, pero solo por stdin (-K -).
sin_secretos() {
  local t
  for t in "$TOKEN_API" "$SECRETO_TUNEL" "$TOKEN_TUNEL"; do
    [[ "$*" != *"$t"* ]] || { echo "secreto en la salida"; return 1; }
    ! grep -rqaF --include='*.argv' -- "$t" "$STUB_DIR/curl" 2>/dev/null || { echo "secreto en argv de curl"; return 1; }
    ! grep -rqaF -- "$t" "$STUB_DIR/make" "$STUB_LOG" 2>/dev/null || { echo "secreto en make o gh"; return 1; }
    ! grep -rqaF -- "$t" "$HEFESTO_DESPLEGAR_ESTADO" 2>/dev/null || { echo "secreto en el diario"; return 1; }
    ! grep -rqaF -- "$t" "$REPO/islas" "$REPO/.git/logs" 2>/dev/null || { echo "secreto en el repo"; return 1; }
  done
  ! grep -rqaF -- "$SECRETO_TUNEL" "$STUB_DIR/curl" 2>/dev/null || { echo "secreto del túnel en curl"; return 1; }
  local c
  for c in "$STUB_DIR"/curl/*.cfg; do
    [[ -e $c ]] || continue
    grep -qxF "header = \"Authorization: Bearer $TOKEN_API\"" "$c" || { echo "el token no llegó por stdin: $c"; return 1; }
  done
}
```

## Tarea 1: biblioteca `scripts/desplegar-cf.sh` (Cloudflare + túnel de la isla + diario) y simulados

Archivos: `scripts/desplegar-cf.sh` (nuevo, se carga con `source`; **no** lleva prefijo `hefesto-` para que
`bin/hefesto` no lo liste como subcomando; `preparar_repo` ya copia `scripts/*.sh`), `tests/stubs/hefesto-cf-curl`,
`tests/stubs/hefesto-make`, `tests/desplegar-ayudante.bash`, `tests/hefesto-desplegar-cf.bats` (nuevos; stubs con
`chmod +x`). `make shellcheck` ya cubre `scripts/*.sh` y `tests/stubs/*`.

Funciones (todas devuelven 1 sin imprimir valores de sops cuando algo falta o no tiene forma):
- `cf_cargar`: `CF_ZONA` = `leer_var hefesto_cf_zona_id` con `^[0-9a-f]{32}$`; `CF_TOKEN` =
  `sops decrypt --extract '["cloudflare_api_token"]' "$SECRETOS_REL"` con `^[A-Za-z0-9_-]{20,200}$`. Ninguna se exporta.
- `cf_api <MÉTODO> <ruta> [<json>]`: método `GET|POST|PUT|DELETE`; ruta validada con
  `^/zones/[0-9a-f]{32}/dns_records(/[0-9a-f]{32}|\?page=[0-9]{1,4}&per_page=100)?$` o
  `^/accounts/[0-9a-f]{32}/cfd_tunnel/[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}(/connections)?$`
  (y sin salto de línea). Llamada exacta de la decisión 6. Imprime la respuesta (JSON compacto) si `.success == true`;
  si no, 1 y en stderr `cf: <MÉTODO> <ruta>: <códigos de .errors[].code o curl=<rc>>`.
- `cf_registros`: `GET /zones/$CF_ZONA/dns_records?page=N&per_page=100` hasta `result_info.total_pages` (máximo 100
  páginas); imprime UN arreglo con todos los `.result`; cualquier página que falle → 1 sin imprimir.
- `tunel_de_isla <slug>`: `sops decrypt --extract "[\"islas_secretos\"][\"$1\"][\"CLOUDFLARED_TUNNEL_TOKEN\"]"
  "$SECRETOS_REL" 2>/dev/null | base64 -d 2>/dev/null | jq -r 'select(…) | "\(.a) \(.t)"' 2>/dev/null` y validación
  `^[0-9a-f]{32} [0-9a-f]{8}-…-[0-9a-f]{12}$`; imprime `<cuenta> <túnel>`. Nada del token pasa por una variable.
- `diario_preparar` (usa `SLUG` y `SERVIDOR`): fija `DIARIO`, crea la carpeta (`umask 077`, `chmod 700`), abre
  `exec 8>>"$dir/diario.lock"` y `flock -n 8` (ocupado → 1). `diario_leer`: el archivo o el inicial. `diario_escribir
  <json>`: exige objeto con `version == 1`; escribe `"$DIARIO.tmp.$$"` (0600) y `mv -f`.

Tests (completos):

```bash
#!/usr/bin/env bats
# scripts/desplegar-cf.sh (plan desplegar-comando-2, tarea 1): cliente mínimo de la API de Cloudflare (token por stdin,
# host constante, rutas con regex anclada, paginado), el túnel de la isla desde su token en sops sin sacar el secreto,
# y el diario por isla (0700/0600, temporal + mv, flock). Cloudflare simulado: tests/stubs/hefesto-cf-curl.
bats_require_minimum_version 1.5.0
load ayudante
load desplegar-ayudante

# con_lib <código bash>: corre el código con la biblioteca cargada, en el repo de prueba.
con_lib() {
  (cd "$REPO" && RAIZ="$REPO" bash -c 'set -uo pipefail; source scripts/servidor.sh; source scripts/desplegar-cf.sh; eval "$1"' _ "$1")
}

@test "cf_cargar: zona de group_vars y token de sops en variables NO exportadas; sin zona o sin token, 1 sin imprimir" {
  preparar_desplegar
  run --separate-stderr con_lib 'cf_cargar && echo "zona=$CF_ZONA" && [[ -n $CF_TOKEN ]] && ! env | grep -q "^CF_TOKEN=" && echo exportado=no'
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$output" = "zona=$ZONA"$'\n'"exportado=no" ]
  # Zona sin forma de id (32 hex): no se usa.
  sed -i "s/^hefesto_cf_zona_id: .*/hefesto_cf_zona_id: \"hefesto-studio.cl\"/" "$REPO/group_vars/contabo/vars.yml"
  run --separate-stderr con_lib 'cf_cargar'
  [ "$status" -eq 1 ]
  sed -i '/^hefesto_cf_zona_id:/d' "$REPO/group_vars/contabo/vars.yml"
  run --separate-stderr con_lib 'cf_cargar'
  [ "$status" -eq 1 ]
  printf 'hefesto_cf_zona_id: "%s"\n' "$ZONA" >> "$REPO/group_vars/contabo/vars.yml"
  (cd "$REPO" && sops unset group_vars/contabo/secretos.sops.yaml '["cloudflare_api_token"]')
  run --separate-stderr con_lib 'cf_cargar'
  [ "$status" -eq 1 ]
  [[ "$output$stderr" != *"$TOKEN_API"* ]]
}

@test "cf_api: el token va solo por stdin (-K -), el host es constante aunque el entorno traiga otro y el argv conserva sus límites" {
  preparar_desplegar
  cf_estado ".registros = [{id: \"$(rid 1)\", type: \"A\", name: \"$NOMBRE\", content: \"203.0.113.10\", proxied: true, ttl: 1}]"
  CF_BASE=https://otro.invalid/client/v4 CF_API_BASE=https://otro.invalid \
    run --separate-stderr con_lib "cf_cargar && cf_api GET /zones/$ZONA/dns_records/$(rid 1)"
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -c '.result | {type, content}' <<<"$output")" = '{"type":"A","content":"203.0.113.10"}' ]
  local argv
  argv=$(llamadas curl)
  [ "$(wc -l <<<"$argv")" -eq 1 ]
  # Un argumento por elemento: «-K» y «-» separados, la URL entera y con el host de la API.
  [ "$(jq -c 'index("-K") as $i | .[$i + 1]' <<<"$argv")" = '"-"' ]
  [ "$(jq -r '.[-1]' <<<"$argv")" = "https://api.cloudflare.com/client/v4/zones/$ZONA/dns_records/$(rid 1)" ]
  jq -e 'index("--proto") as $i | .[$i + 1] == "=https"' <<<"$argv" > /dev/null
  [[ "$argv" != *otro.invalid* ]]
  sin_secretos "$output$stderr"
  # El host no se mueve por ninguna variable: la base es una constante de solo lectura.
  grep -qE '^readonly CF_BASE=https://api\.cloudflare\.com/client/v4$' "$RAIZ/scripts/desplegar-cf.sh"
  run grep -nE 'Authorization: Bearer \$|-H[[:space:]]+"?Authorization|/tmp|mktemp'"$RAIZ/scripts/desplegar-cf.sh"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
}

@test "cf_api: ruta fuera de la lista (traversal, otro host, consulta libre) o método desconocido → 1 sin llamar a curl" {
  preparar_desplegar
  local r
  for r in "/zones/$ZONA/dns_records/../../user/tokens" "https://otro.invalid/x" "/zones/$ZONA/dns_records?name=x" \
    "/zones/ABC/dns_records" "/accounts/$CUENTA/cfd_tunnel/$TUNEL/token" "/zones/$ZONA/dns_records"$'\n'"/x"; do
    run --separate-stderr con_lib "cf_cargar && cf_api GET '$r'"
    [ "$status" -eq 1 ] || { echo "$r → $status"; false; }
  done
  run --separate-stderr con_lib "cf_cargar && cf_api PATCH /zones/$ZONA/dns_records/$(rid 1) '{}'"
  [ "$status" -eq 1 ]
  [ -z "$(llamadas curl)" ]
}

@test "cf_api: un error de la API sale 1 con el código en stderr (sin el token ni el cuerpo pedido)" {
  preparar_desplegar
  CF_FALLA="DELETE /dns_records/" run --separate-stderr con_lib "cf_cargar && cf_api DELETE /zones/$ZONA/dns_records/$(rid 7)"
  [ "$status" -eq 1 ]
  [ -z "$output" ]
  [[ "$stderr" == *"DELETE"*"1001"* ]]
  sin_secretos "$output$stderr"
}

@test "cf_registros: recorre todas las páginas de a 100 (250 registros → 3 llamadas) y devuelve un solo arreglo" {
  preparar_desplegar
  cf_estado '.registros = [range(250) as $i | {id: ("\($i)" | . + ("0" * (32 - length))), type: "A",
    name: "r\($i).hefesto-studio.cl", content: "203.0.113.1", proxied: false, ttl: 1}]'
  run --separate-stderr con_lib 'cf_cargar && cf_registros'
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq 'length' <<<"$output")" -eq 250 ]
  [ "$(jq -r '.[249].name' <<<"$output")" = r249.hefesto-studio.cl ]
  [ "$(llamadas curl | jq -r '.[-1]' | sed 's/.*?//' | paste -sd' ')" = \
    'page=1&per_page=100 page=2&per_page=100 page=3&per_page=100' ]
  # Una página que falla hace fallar todo: nunca una lista a medias.
  rm -rf "$STUB_DIR/curl"
  CF_FALLA_UNA='GET /dns_records$' run --separate-stderr con_lib 'cf_cargar && cf_registros'
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}

@test "tunel_de_isla: cuenta y túnel del token en sops; el secreto s nunca sale; token ausente o sin forma → 1 sin eco" {
  preparar_desplegar
  run --separate-stderr con_lib 'tunel_de_isla tallerperez'
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$output" = "$CUENTA $TUNEL" ]
  sin_secretos "$output$stderr"
  # La función no guarda el token ni el secreto en una variable: va de sops a jq por una tubería.
  run grep -nE '(TOKEN|token|secreto)[A-Za-z_]*=\$\(sops' "$RAIZ/scripts/desplegar-cf.sh"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  local malo
  for malo in 'no-es-base64!!' "$(printf '{"a":"%s","t":"no-uuid","s":"%s"}' "$CUENTA" "$SECRETO_TUNEL" | base64 -w0)" \
    "$(printf '{"a":"cuenta","t":"%s","s":"%s"}' "$TUNEL" "$SECRETO_TUNEL" | base64 -w0)"; do
    (cd "$REPO" && sops set group_vars/contabo/secretos.sops.yaml '["islas_secretos"]["tallerperez"]["CLOUDFLARED_TUNNEL_TOKEN"]' "\"$malo\"")
    run --separate-stderr con_lib 'tunel_de_isla tallerperez'
    [ "$status" -eq 1 ] || { echo "$malo → $output"; false; }
    [ -z "$output" ]
    [[ "$stderr" != *"$SECRETO_TUNEL"* && "$stderr" != *no-es-base64* ]]
  done
  run --separate-stderr con_lib 'tunel_de_isla otraisla'
  [ "$status" -eq 1 ]
}

@test "diario: inicial nueva; escribir deja 0600 en carpeta 0700 por temporal + mv; JSON inválido no lo pisa" {
  preparar_desplegar
  run --separate-stderr con_lib 'SLUG=tallerperez; diario_preparar && diario_leer'
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -cS . <<<"$output")" = '{"aplicada_el":null,"corte":null,"estado":"nueva","etapa":null,"etiqueta":null,"retiro":null,"servidor":"contabo","slug":"tallerperez","version":1,"volcado":{"restaurado_el":null}}' ]
  [ "$(stat -c %a "$HEFESTO_DESPLEGAR_ESTADO/contabo/tallerperez")" = 700 ]
  run --separate-stderr con_lib 'SLUG=tallerperez; diario_preparar && diario_escribir "$(diario_leer | jq -c ".estado = \"aplicada\" | .etiqueta = \"v1\"")"'
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -r '.estado + " " + .etiqueta' "$(diario)")" = 'aplicada v1' ]
  [ "$(stat -c %a "$(diario)")" = 600 ]
  local antes
  antes=$(sha256sum "$(diario)")
  for malo in 'no es json' '[1,2]' '{"version":2}'; do
    run --separate-stderr con_lib "SLUG=tallerperez; diario_preparar && diario_escribir '$malo'"
    [ "$status" -eq 1 ] || { echo "$malo → $status"; false; }
  done
  [ "$(sha256sum "$(diario)")" = "$antes" ]
  # Sin temporales sueltos junto al diario.
  [ "$(find "$HEFESTO_DESPLEGAR_ESTADO/contabo/tallerperez" -type f -not -name diario.json -not -name diario.lock | wc -l)" -eq 0 ]
}

@test "diario: con el candado tomado por otra corrida, diario_preparar sale 1 (no espera ni escribe)" {
  preparar_desplegar
  mkdir -p "$HEFESTO_DESPLEGAR_ESTADO/contabo/tallerperez"
  flock "$HEFESTO_DESPLEGAR_ESTADO/contabo/tallerperez/diario.lock" sleep 3 3>&- &
  local p=$!
  sleep 0.5
  run --separate-stderr con_lib 'SLUG=tallerperez; diario_preparar'
  [ "$status" -eq 1 ]
  [ ! -e "$(diario)" ]
  kill "$p" 2>/dev/null || true
  wait "$p" 2>/dev/null || true
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 1 --rojo '~/bin/carga-segura desplegar-comando-2-t1 -- env PATH=/usr/bin:$PATH bats tests/hefesto-desplegar-cf.bats'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 1 '~/bin/carga-segura desplegar-comando-2-t1 -- env PATH=/usr/bin:$PATH bats tests/hefesto-desplegar-cf.bats'` → 0 (mismo comando literal que el rojo).
- Verde, lint puntual: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 1 '~/bin/carga-segura desplegar-comando-2-t1 -- shellcheck -x scripts/desplegar-cf.sh tests/stubs/hefesto-cf-curl tests/stubs/hefesto-make'` → 0.
- Commit: `git commit --only -- scripts/desplegar-cf.sh tests/stubs/hefesto-cf-curl tests/stubs/hefesto-make tests/desplegar-ayudante.bash tests/hefesto-desplegar-cf.bats -m "desplegar: cliente de Cloudflare con el token por stdin, túnel de la isla desde sops sin sacar el secreto y diario por isla"` (antes `git add` de esas rutas).

## Tarea 2: `roles/islas/files/isla-operar`, `make isla-operar` y su instalación

Archivos: `roles/islas/files/isla-operar` (nuevo, `chmod +x`), `tests/stubs/isla-operar-runuser`,
`tests/stubs/isla-operar-respaldo`, `tests/stubs/isla-operar-getent` (nuevos), `tests/isla-operar.bats` (nuevo),
`Makefile`, `roles/islas/tasks/main.yml`.

- `isla-operar`: contrato de la sección «Contratos». `set -uo pipefail`, `LC_ALL=C`. Validación anclada: slug
  `^[a-z][a-z0-9]{2,19}$`, acción de la lista cerrada, etiqueta solo (y obligatoria) en `desplegar` con la regex de la
  etiqueta y ≠ `latest`, ni un argumento de más. uid `^[1-9][0-9]*$`. Errores de uso: `error: …` a stderr y 2.
  `resultado` = primera palabra de la última línea `^DESPLIEGUE_[A-Z_]+` de la salida de isla-desplegar, o `NINGUNO`.
- `Makefile`: objetivo `isla-operar` (y en `.PHONY`), junto a `respaldo-ahora`:
  `ACCIONES_ISLA := desplegar cortar-entrada abrir-entrada bajar respaldo-final`; valida con `$(error …)` que ISLA sea una
  sola palabra de `$(VALIDOS)`, ACCION exactamente una de `ACCIONES_ISLA`, ETIQUETA una sola palabra de
  `$(BUNDLE_VALIDOS)` presente si y solo si ACCION=desplegar; receta
  `ansible $(SERVIDOR) -b -m ansible.builtin.command -a "/usr/local/sbin/isla-operar $(ISLA) $(ACCION)$(if $(strip $(ETIQUETA)), $(ETIQUETA))" $(ANSIBLE_EXTRA)$(SELECCION)`
  (validaciones con el `@:$(if …)` de `empaquetar`, `Makefile:243-249`). Agregar `roles/islas/files/isla-operar` a
  `SCRIPTS_SH` (`Makefile:81`).
- `roles/islas/tasks/main.yml`: tarea nueva, después de `:85-95`, `name: Instalar isla-operar (ejecutor de hefesto
  desplegar)`, `ansible.builtin.copy` con `src: isla-operar`, `dest: /usr/local/sbin/isla-operar`, `owner: root`,
  `group: root`, `mode: "0700"` (lo corre root vía Ansible; ninguna isla). No se toca el loop existente.

Stubs (código literal):

```bash
# tests/stubs/isla-operar-runuser
#!/usr/bin/env bash
# runuser simulado para isla-operar (plan desplegar-comando-2): deja $STUB_DIR/runuser/<n>.argv (argumentos separados
# por NUL: nunca "$*") y contesta según lo que se pidió correr como la isla:
#   …/isla-desplegar <e>   imprime $STUB_DIR/desplegar.salida (DESPLIEGUE_OK etiqueta=<e> anterior=-) y sale
#                          $STUB_DIR/desplegar.rc (0)
#   docker compose … <sub> sale $STUB_DIR/compose-<sub>.rc (0); <sub> es stop, start o down
set -uo pipefail
: "${STUB_DIR:?falta STUB_DIR}"
mkdir -p "$STUB_DIR/runuser"
n=$(find "$STUB_DIR/runuser" -name '*.argv' | wc -l)
printf '%s\0' "$@" > "$STUB_DIR/runuser/$(printf '%04d' "$((n + 1))").argv"
args=("$@")
for ((i = 0; i < ${#args[@]}; i++)); do
  if [[ ${args[i]} == */isla-desplegar ]]; then
    if [[ -e $STUB_DIR/desplegar.salida ]]; then
      cat "$STUB_DIR/desplegar.salida"
    else
      echo "DESPLIEGUE_OK etiqueta=${args[i + 1]:-} anterior=-"
    fi
    exit "$(cat "$STUB_DIR/desplegar.rc" 2>/dev/null || echo 0)"
  fi
  if [[ ${args[i]} == compose ]]; then
    for sub in stop start down; do
      for a in "${args[@]:i}"; do
        [[ $a == "$sub" ]] && exit "$(cat "$STUB_DIR/compose-$sub.rc" 2>/dev/null || echo 0)"
      done
    done
  fi
done
exit 0
```

```bash
# tests/stubs/isla-operar-respaldo
#!/usr/bin/env bash
# respaldo simulado para isla-operar (plan desplegar-comando-2): deja $STUB_DIR/respaldo/<n>.argv (separados por NUL).
#   backup <repo>    sale $STUB_DIR/respaldo-backup.rc (0)
#   snapshot <repo>  imprime $STUB_DIR/respaldo-snapshot.salida
#                    (repo=<repo> snapshot=5f3a9c21 ultimo=2026-12-01T12:00:00Z horas=0) y sale 0
set -uo pipefail
: "${STUB_DIR:?falta STUB_DIR}"
mkdir -p "$STUB_DIR/respaldo"
n=$(find "$STUB_DIR/respaldo" -name '*.argv' | wc -l)
printf '%s\0' "$@" > "$STUB_DIR/respaldo/$(printf '%04d' "$((n + 1))").argv"
case ${1:-} in
  backup) exit "$(cat "$STUB_DIR/respaldo-backup.rc" 2>/dev/null || echo 0)" ;;
  snapshot)
    if [[ -e $STUB_DIR/respaldo-snapshot.salida ]]; then
      cat "$STUB_DIR/respaldo-snapshot.salida"
    else
      echo "repo=${2:-} snapshot=5f3a9c21 ultimo=2026-12-01T12:00:00Z horas=0"
    fi ;;
  *) exit 2 ;;
esac
```

```bash
# tests/stubs/isla-operar-getent
#!/usr/bin/env bash
# getent simulado para isla-operar (plan desplegar-comando-2): solo conoce a isla-tallerperez (uid 2111).
set -u
[[ ${1:-} == passwd && ${2:-} == isla-tallerperez ]] || exit 2
echo "isla-tallerperez:x:2111:2111::/srv/islas/tallerperez:/usr/sbin/nologin"
```

Tests (completos):

```bash
#!/usr/bin/env bats
# roles/islas/files/isla-operar y `make isla-operar` (plan desplegar-comando-2, tarea 2): el ejecutor remoto único de
# hefesto desplegar. Acciones cerradas, todo lo de docker como la isla (runuser + su dockerd rootless), `down` sin -v,
# y la última línea «ISLA_OPERAR accion=… rc=…» como contrato. runuser, respaldo y getent simulados
# (tests/stubs/isla-operar-*), con argv separado por NUL.
bats_require_minimum_version 1.5.0
load ayudante
load desplegar-ayudante

OP="$RAIZ/roles/islas/files/isla-operar"

op() {
  ISLA_OPERAR_MODO_TEST=1 RUNUSER_BIN="$RAIZ/tests/stubs/isla-operar-runuser" \
    RESPALDO_BIN="$RAIZ/tests/stubs/isla-operar-respaldo" GETENT_BIN="$RAIZ/tests/stubs/isla-operar-getent" "$OP" "$@"
}

setup() {
  export STUB_DIR="$BATS_TEST_TMPDIR/stub"
  mkdir -p "$STUB_DIR"
}

PREFIJO='["-u","isla-tallerperez","--","env","-i","-C","/srv/islas/tallerperez/repo","HOME=/srv/islas/tallerperez","XDG_RUNTIME_DIR=/run/user/2111","DOCKER_HOST=unix:///run/user/2111/docker.sock","PATH=/usr/local/bin:/usr/bin:/bin"'
COMPOSE='"docker","compose","--project-directory","/srv/islas/tallerperez/repo","--env-file","/srv/islas/tallerperez/config/app.env","-f","docker-compose.endurecido.yml"'

@test "isla-operar desplegar: isla-desplegar como la isla en su repo, salida reenviada y contrato con rc y resultado" {
  run --separate-stderr op tallerperez desplegar v1.2.3
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(llamadas runuser)" = "$PREFIJO,\"/usr/local/sbin/isla-desplegar\",\"v1.2.3\"]" ]
  [ "$(sed -n 1p <<<"$output")" = 'DESPLIEGUE_OK etiqueta=v1.2.3 anterior=-' ]
  [ "$(tail -n 1 <<<"$output")" = 'ISLA_OPERAR accion=desplegar rc=0 resultado=DESPLIEGUE_OK' ]
  # Falla con vuelta atrás: el rc de isla-desplegar va en la línea; isla-operar sale 0 (Ansible ad hoc lo perdería).
  printf 'DESPLIEGUE_REVERTIDO etiqueta=v2 anterior=v1 etapa=readyz\n' > "$STUB_DIR/desplegar.salida"
  echo 1 > "$STUB_DIR/desplegar.rc"
  run --separate-stderr op tallerperez desplegar v2
  [ "$status" -eq 0 ]
  [ "$(tail -n 1 <<<"$output")" = 'ISLA_OPERAR accion=desplegar rc=1 resultado=DESPLIEGUE_REVERTIDO' ]
  printf 'DESPLIEGUE_REVERSION_FALLIDA etiqueta=v2 anterior=v1 etapa=up\n' > "$STUB_DIR/desplegar.salida"
  echo 4 > "$STUB_DIR/desplegar.rc"
  run --separate-stderr op tallerperez desplegar v2
  [ "$(tail -n 1 <<<"$output")" = 'ISLA_OPERAR accion=desplegar rc=4 resultado=DESPLIEGUE_REVERSION_FALLIDA' ]
  # Sin ninguna línea DESPLIEGUE_* (p. ej. error de uso de isla-desplegar): resultado NINGUNO.
  printf 'error: etiqueta inválida\n' > "$STUB_DIR/desplegar.salida"
  echo 2 > "$STUB_DIR/desplegar.rc"
  run --separate-stderr op tallerperez desplegar v2
  [ "$(tail -n 1 <<<"$output")" = 'ISLA_OPERAR accion=desplegar rc=2 resultado=NINGUNO' ]
}

@test "isla-operar cortar-entrada, abrir-entrada y bajar: compose de la isla (stop/start cloudflared, down SIN -v)" {
  run --separate-stderr op tallerperez cortar-entrada
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$output" = 'ISLA_OPERAR accion=cortar-entrada rc=0' ]
  run --separate-stderr op tallerperez abrir-entrada
  [ "$output" = 'ISLA_OPERAR accion=abrir-entrada rc=0' ]
  echo 1 > "$STUB_DIR/compose-down.rc"
  run --separate-stderr op tallerperez bajar
  [ "$status" -eq 0 ]
  [ "$output" = 'ISLA_OPERAR accion=bajar rc=1' ]
  [ "$(llamadas runuser | paste -sd'|')" = \
    "$PREFIJO,$COMPOSE,\"stop\",\"cloudflared\"]|$PREFIJO,$COMPOSE,\"start\",\"cloudflared\"]|$PREFIJO,$COMPOSE,\"down\"]" ]
  # Nunca se borran volúmenes ni imágenes, y el script no tiene forma de pedirlo.
  run grep -nE -- '(^|[[:space:]"])(-v|--volumes|--rmi)([[:space:]"]|$)' "$OP"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
}

@test "isla-operar respaldo-final: backup y snapshot del repo isla-<slug> como root; contrato con snapshot y horas" {
  run --separate-stderr op tallerperez respaldo-final
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(tail -n 1 <<<"$output")" = 'ISLA_OPERAR accion=respaldo-final rc=0 snapshot=5f3a9c21 horas=0' ]
  [ "$(llamadas respaldo | paste -sd'|')" = '["backup","isla-tallerperez"]|["snapshot","isla-tallerperez"]' ]
  [ -z "$(llamadas runuser)" ]
  # El backup falla: rc del backup, sin snapshot.
  rm -rf "$STUB_DIR/respaldo"
  echo 3 > "$STUB_DIR/respaldo-backup.rc"
  run --separate-stderr op tallerperez respaldo-final
  [ "$(tail -n 1 <<<"$output")" = 'ISLA_OPERAR accion=respaldo-final rc=3 snapshot=- horas=-' ]
  [ "$(llamadas respaldo)" = '["backup","isla-tallerperez"]' ]
  # snapshot sin id o con basura: rc=1 y nada inventado.
  echo 0 > "$STUB_DIR/respaldo-backup.rc"
  local s
  for s in 'repo=isla-tallerperez snapshot=- ultimo=- horas=-' 'repo=isla-tallerperez snapshot=x;rm ultimo=- horas=0'; do
    printf '%s\n' "$s" > "$STUB_DIR/respaldo-snapshot.salida"
    run --separate-stderr op tallerperez respaldo-final
    [ "$(tail -n 1 <<<"$output")" = 'ISLA_OPERAR accion=respaldo-final rc=1 snapshot=- horas=-' ] || { echo "$s → $output"; false; }
  done
}

@test "isla-operar: slug, acción o etiqueta fuera de forma, isla desconocida o argumentos de más → 2 sin contrato ni runuser" {
  local args
  while IFS= read -r args; do
    local -a a
    read -r -a a <<<"$args"
    run --separate-stderr op "${a[@]}"
    [ "$status" -eq 2 ] || { echo "«$args» → $status"; false; }
    [[ "$output" != *ISLA_OPERAR* ]]
  done <<'CASOS'
x;y bajar
Tallerperez bajar
../tallerperez bajar
tallerperez borrar
tallerperez desplegar
tallerperez desplegar latest
tallerperez desplegar v1;rm
tallerperez desplegar -v
tallerperez bajar v1
tallerperez cortar-entrada extra
otraisla bajar
CASOS
  run --separate-stderr op
  [ "$status" -eq 2 ]
  [ -z "$(llamadas runuser)" ]
  [ -z "$(llamadas respaldo)" ]
}

@test "isla-operar: fuera del modo de prueba exige root e ignora los binarios del entorno; el modo de prueba no vale instalado" {
  run --separate-stderr env RUNUSER_BIN="$RAIZ/tests/stubs/isla-operar-runuser" STUB_DIR="$STUB_DIR" "$OP" tallerperez bajar
  [ "$status" -eq 2 ]
  [[ "$stderr" == *root* ]]
  [ -z "$(llamadas runuser)" ]
  # La copia instalada (bajo /usr/local) no acepta el modo de prueba (mismo resguardo que isla-desplegar).
  grep -qF '$yo != /usr/local/*' "$OP"
  grep -qE '^RUNUSER=/usr/sbin/runuser$' "$OP"
  grep -qE '^RESPALDO=/usr/local/sbin/respaldo$' "$OP"
}

@test "make isla-operar: ansible ad hoc como root con la acción validada; entradas inválidas no llegan a ansible" {
  run make -n -s isla-operar ISLA=tallerperez ACCION=desplegar ETIQUETA=v1.2.3
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == *'ansible contabo -b -m ansible.builtin.command -a "/usr/local/sbin/isla-operar tallerperez desplegar v1.2.3"'* ]]
  run make -n -s isla-operar ISLA=tallerperez ACCION=bajar VIA=vpn
  [ "$status" -eq 0 ]
  [[ "$output" == *'-a "/usr/local/sbin/isla-operar tallerperez bajar" -e ansible_host='* ]]
  local args
  while IFS= read -r args; do
    local -a a
    read -r -a a <<<"$args"
    run make -n -s isla-operar "${a[@]}"
    [ "$status" -ne 0 ] || { echo "«$args» pasó: $output"; false; }
    [[ "$output" != *"ansible contabo"* ]]
  done <<'CASOS'
ACCION=bajar
ISLA=tallerperez
ISLA=tallerperez ACCION=borrar
ISLA=tallerperez ACCION=desplegar
ISLA=tallerperez ACCION=bajar ETIQUETA=v1
ISLA=talle;rperez ACCION=bajar
ISLA=tallerperez ACCION=desplegar ETIQUETA=v1;id
CASOS
  run make -n -s isla-operar ISLA=tallerperez "ACCION=bajar cortar-entrada"
  [ "$status" -ne 0 ]
}

@test "rol islas: instala isla-operar de root 0700 (no lo corre una isla) y shellcheck lo cubre" {
  run tarea roles/islas/tasks/main.yml 'Instalar isla-operar (ejecutor de hefesto desplegar)'
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(jq -c '."ansible.builtin.copy" | {src, dest, owner, group, mode}' <<<"$output")" = \
    '{"src":"isla-operar","dest":"/usr/local/sbin/isla-operar","owner":"root","group":"root","mode":"0700"}' ]
  grep -qF 'roles/islas/files/isla-operar' Makefile
  shellcheck -x "$OP"
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 2 --rojo '~/bin/carga-segura desplegar-comando-2-t2 -- env PATH=/usr/bin:$PATH bats tests/isla-operar.bats tests/islas-desplegar-rol.bats'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 2 '~/bin/carga-segura desplegar-comando-2-t2 -- env PATH=/usr/bin:$PATH bats tests/isla-operar.bats tests/islas-desplegar-rol.bats'` → 0 (mismo comando literal que el rojo).
- Verde, lint puntual: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 2 '~/bin/carga-segura desplegar-comando-2-t2 -- shellcheck -x roles/islas/files/isla-operar tests/stubs/isla-operar-runuser tests/stubs/isla-operar-respaldo tests/stubs/isla-operar-getent'` → 0. `ansible-lint` de `roles/islas/tasks/main.yml` lo comprueba el CI del PR (job Tests).
- Commit: `git commit --only -- roles/islas/files/isla-operar tests/stubs/isla-operar-runuser tests/stubs/isla-operar-respaldo tests/stubs/isla-operar-getent tests/isla-operar.bats Makefile roles/islas/tasks/main.yml -m "islas: isla-operar, ejecutor remoto de hefesto desplegar con acciones cerradas y contrato de última línea"`.

## Tarea 3: `--aplicar --etiqueta <e>` y `--revertir` (aplicar|retirar no soportados)

Archivos: `scripts/hefesto-desplegar.sh`, `tests/hefesto-desplegar-aplicar.bats` (nuevo), `tests/hefesto-desplegar.bats`.

En `hefesto-desplegar.sh`:
1. Cabecera y `:11`: las acciones nuevas y la salida 5. `source "$RAIZ/scripts/desplegar-cf.sh"` tras `servidor.sh`.
2. Argumentos (`:383-427`): `--aplicar`, `--cortar`, `--retirar` como acciones; `--etiqueta <e>`; `--revertir <v>`
   (`cortar` → acción `revertir-cortar`; `aplicar|retirar` → `salir 2 REVERTIR_NO_SOPORTADO …`; otro → USO). Desaparece
   `NO_DISPONIBLE`. Uso nuevo en el mensaje de `USO`. `--cortar`, `--retirar` y `revertir-cortar` quedan, en esta tarea,
   con `salir 2 NO_DISPONIBLE "… llega en la tarea 4/5"` (solo hasta la tarea 4/5; ningún test nuevo lo exige).
3. Común de las acciones nuevas (`preparar_isla`): `islas/<slug>.yml` existe (`ISLA_DESCONOCIDA` 3) y su
   `gestion` es `comando` (`ISLA_MANUAL` 3); `git fetch -q origin main` (falla → `HERRAMIENTA` 4), rama `main` y
   `HEAD == origin/main` (`RAMA_NO_MAIN` 3); `diario_preparar` (`DIARIO_OCUPADO` 3); estado `retirando|retirada` →
   `ISLA_RETIRADA` 3. `operar <acción> [<etiqueta>]`: corre make como en «Contratos», deja `OPERAR_RC` y `OPERAR_LINEA`,
   o `salir 4 OPERAR_SIN_RESPUESTA`.
4. `aplicar`: diario con `etapa: "aplicando"` (write-ahead) → `make apply` (≠0: diario `etapa: null`,
   `salir 4 APLICAR_APPLY_FALLIDO`) → `operar desplegar <e>`. rc 0: `estado` = `cortada` si ya lo era, si no `aplicada`;
   `etiqueta`, `aplicada_el` (ahora), `etapa: null`. rc≠0 sin `etiqueta` previa: `operar cortar-entrada` y
   `operar bajar` (las dos rc 0 → `APLICAR_FALLIDO` 4, si no `REVERSION_FALLIDA` 5); con etiqueta previa:
   `DESPLIEGUE_REVERTIDO` → `APLICAR_REVERTIDO` 4, `DESPLIEGUE_REVERSION_FALLIDA` o rc 4 → `REVERSION_FALLIDA` 5,
   rc 3 → `DESPLIEGUE_EN_CURSO` 3, el resto → `APLICAR_FALLIDO` 4. En todo fallo con respuesta: `etapa: null` y el
   resto del diario como estaba; el mensaje de error incluye el `resultado`. Sin respuesta: el diario queda en
   `aplicando`. Éxito: `PENDIENTE VOLCADO` si `volcado.restaurado_el` es null.
5. `salir()` sale con 5 cuando se le pasa 5 (ya lo hace: `exit "$1"`).
6. `tests/hefesto-desplegar.bats:204-220`: el test pasa a llamarse
   `"desplegar: uso y slug inválido salen 2 sin tocar nada; --aplicar sin --etiqueta es USO"` y el `for s in --aplicar
   --cortar --retirar … NO_DISPONIBLE` se reemplaza por:

```bash
  run --separate-stderr "$REPO/bin/hefesto" desplegar tallerperez --aplicar --json
  [ "$status" -eq 2 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = USO ]
```

Tests (completos):

```bash
#!/usr/bin/env bats
# hefesto desplegar <slug> --aplicar --etiqueta <e> (plan desplegar-comando-2, tarea 3): make apply TAGS=islas VIA=vpn
# y make isla-operar ACCION=desplegar, diario write-ahead y la reversión de un primer despliegue fallido
# (cortar-entrada + bajar). make y gh simulados (tests/stubs/hefesto-make, hefesto-gh): nada llega a Contabo.
bats_require_minimum_version 1.5.0
load ayudante
load desplegar-ayudante

@test "aplicar: apply de islas y desplegar por isla-operar; diario aplicada con etiqueta; PENDIENTE VOLCADO" {
  preparar_desplegar
  run --separate-stderr H tallerperez --aplicar --etiqueta v1.2.3 --json
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -c '{accion, slug, estado, pendientes, error}' <<<"$output")" = \
    '{"accion":"aplicar","slug":"tallerperez","estado":"aplicada","pendientes":["VOLCADO"],"error":null}' ]
  [ "$(cat "$STUB_DIR/orden")" = $'make apply\nmake isla-operar desplegar' ]
  [ "$(llamadas make | paste -sd'|')" = \
    "[\"-C\",\"$REPO\",\"-s\",\"apply\",\"TAGS=islas\",\"VIA=vpn\"]|[\"-C\",\"$REPO\",\"-s\",\"isla-operar\",\"ISLA=tallerperez\",\"ACCION=desplegar\",\"ETIQUETA=v1.2.3\",\"VIA=vpn\"]" ]
  [ "$(jq -r '[.estado, .etiqueta, (.etapa // "null")] | join(" ")' "$(diario)")" = 'aplicada v1.2.3 null' ]
  jq -e '.aplicada_el | test("^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$")' "$(diario)" > /dev/null
  [ "$(stat -c %a "$(diario)")" = 600 ]
  # Ni Cloudflare ni git: aplicar no toca DNS ni el repo.
  [ -z "$(llamadas curl)" ]
  [ -z "$(git -C "$REPO" status --porcelain)" ]
  [ "$(git -C "$REPO" rev-parse --abbrev-ref HEAD)" = main ]
  # Con el volcado ya restaurado (lo registra el carril desplegar-volcado), sin PENDIENTE; texto plano.
  diario_jq '.volcado.restaurado_el = "2026-12-01T00:00:00Z"'
  run --separate-stderr H tallerperez --aplicar --etiqueta v1.2.3
  [ "$status" -eq 0 ]
  [ "$output" = 'DESPLEGAR aplicar tallerperez aplicada' ]
}

@test "aplicar: idempotente con la misma etiqueta; una isla cortada sigue cortada tras aplicar otra versión" {
  preparar_desplegar
  aplicada
  run --separate-stderr H tallerperez --aplicar --etiqueta v1
  [ "$status" -eq 0 ]
  [ "$(jq -r '.estado + " " + .etiqueta' "$(diario)")" = 'aplicada v1' ]
  diario_jq '.estado = "cortada" | .corte = {nombre: "tallerperez.hefesto-studio.cl", tunel: "x", previo: [], cortado_el: "2026-12-01T00:00:00Z"}'
  run --separate-stderr H tallerperez --aplicar --etiqueta v2
  [ "$status" -eq 0 ]
  [ "$(jq -r '.estado + " " + .etiqueta + " " + .corte.nombre' "$(diario)")" = 'cortada v2 tallerperez.hefesto-studio.cl' ]
}

@test "aplicar: uso — sin --etiqueta, etiqueta fuera de forma, --etiqueta sin --aplicar y --revertir aplicar|retirar → 2" {
  preparar_desplegar
  local args
  while IFS='@' read -r args codigo; do
    local -a a
    read -r -a a <<<"$args"
    run --separate-stderr H tallerperez "${a[@]}" --json
    [ "$status" -eq 2 ] || { echo "«$args» → $status $output"; false; }
    [ "$(jq -r '.error.codigo' <<<"$output")" = "$codigo" ] || { echo "«$args» → $output"; false; }
  done <<'CASOS'
--aplicar@USO
--aplicar --etiqueta latest@ETIQUETA_INVALIDA
--aplicar --etiqueta v1;rm@ETIQUETA_INVALIDA
--aplicar --etiqueta -v@ETIQUETA_INVALIDA
--cortar --etiqueta v1@USO
--aplicar --cortar --etiqueta v1@USO
--revertir aplicar@REVERTIR_NO_SOPORTADO
--revertir retirar@REVERTIR_NO_SOPORTADO
--revertir otra@USO
--revertir@USO
CASOS
  run --separate-stderr H tallerperez --revertir retirar
  [[ "$stderr" == *"respaldo final"* ]]
  [ ! -s "$STUB_DIR/orden" ]
  [ ! -e "$(diario)" ]
}

@test "aplicar: isla desconocida, manual (calify, portal y control sin runner), fuera de main o desalineada → 3 sin llamar a make" {
  preparar_desplegar
  local s
  for s in calify portal control; do
    run --separate-stderr H "$s" --aplicar --etiqueta v1 --json
    [ "$status" -eq 3 ] || { echo "$s → $status $output"; false; }
    [ "$(jq -r '.error.codigo' <<<"$output")" = ISLA_MANUAL ]
  done
  run --separate-stderr H otraisla --aplicar --etiqueta v1 --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = ISLA_DESCONOCIDA ]
  git -C "$REPO" switch -q -c otra
  run --separate-stderr H tallerperez --aplicar --etiqueta v1 --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = RAMA_NO_MAIN ]
  git -C "$REPO" switch -q main
  git -C "$REPO" commit -q --allow-empty -m 'sin publicar'
  run --separate-stderr H tallerperez --aplicar --etiqueta v1 --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = RAMA_NO_MAIN ]
  [ ! -s "$STUB_DIR/orden" ]
  # portal y control siguen pasando el esquema (no traen runner): el comando no los tocó.
  run "$REPO/scripts/hefesto-esquema.py" isla-v1 "$REPO/islas/portal.yml" "$REPO/islas/control.yml"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "aplicar: isla retirada o retirándose → 3 ISLA_RETIRADA; diario tomado por otra corrida → 3 DIARIO_OCUPADO" {
  preparar_desplegar
  aplicada
  local e
  for e in retirando retirada; do
    diario_jq ".estado = \"$e\""
    run --separate-stderr H tallerperez --aplicar --etiqueta v2 --json
    [ "$status" -eq 3 ]
    [ "$(jq -r '.error.codigo' <<<"$output")" = ISLA_RETIRADA ]
  done
  diario_jq '.estado = "aplicada"'
  flock "$HEFESTO_DESPLEGAR_ESTADO/contabo/tallerperez/diario.lock" sleep 3 3>&- &
  local p=$!
  sleep 0.5
  run --separate-stderr H tallerperez --aplicar --etiqueta v2 --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = DIARIO_OCUPADO ]
  kill "$p" 2>/dev/null || true
  wait "$p" 2>/dev/null || true
  [ ! -s "$STUB_DIR/orden" ]
}

@test "aplicar: make apply falla → 4 APLICAR_APPLY_FALLIDO, sin desplegar y el diario como estaba" {
  preparar_desplegar
  STUB_MAKE_APPLY_RC=2 run --separate-stderr H tallerperez --aplicar --etiqueta v1 --json
  [ "$status" -eq 4 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = APLICAR_APPLY_FALLIDO ]
  [ "$(cat "$STUB_DIR/orden")" = 'make apply' ]
  [ "$(jq -r '[.estado, (.etiqueta // "null"), (.etapa // "null")] | join(" ")' "$(diario)")" = 'nueva null null' ]
}

@test "aplicar: primer despliegue fallido → cortar-entrada y bajar (4 APLICAR_FALLIDO); si bajar falla, 5 REVERSION_FALLIDA" {
  preparar_desplegar
  echo 1 > "$STUB_DIR/operar-desplegar.rc"
  echo DESPLIEGUE_FALLIDO > "$STUB_DIR/operar-desplegar.resultado"
  run --separate-stderr H tallerperez --aplicar --etiqueta v1 --json
  [ "$status" -eq 4 ] || { echo "$output $stderr"; false; }
  [ "$(jq -r '.error.codigo' <<<"$output")" = APLICAR_FALLIDO ]
  [[ "$(jq -r '.error.mensaje' <<<"$output")" == *DESPLIEGUE_FALLIDO* ]]
  [ "$(cat "$STUB_DIR/orden")" = $'make apply\nmake isla-operar desplegar\nmake isla-operar cortar-entrada\nmake isla-operar bajar' ]
  [ "$(jq -r '[.estado, (.etiqueta // "null"), (.etapa // "null")] | join(" ")' "$(diario)")" = 'nueva null null' ]
  : > "$STUB_DIR/orden"
  echo 1 > "$STUB_DIR/operar-bajar.rc"
  run --separate-stderr H tallerperez --aplicar --etiqueta v1 --json
  [ "$status" -eq 5 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = REVERSION_FALLIDA ]
}

@test "aplicar: con versión anterior la vuelta atrás es la de isla-desplegar (4 APLICAR_REVERTIDO, 5, 3 EN_CURSO), sin bajar la isla" {
  preparar_desplegar
  aplicada
  local rc resultado codigo salida
  while read -r rc resultado codigo salida; do
    echo "$rc" > "$STUB_DIR/operar-desplegar.rc"
    echo "$resultado" > "$STUB_DIR/operar-desplegar.resultado"
    : > "$STUB_DIR/orden"
    run --separate-stderr H tallerperez --aplicar --etiqueta v2 --json
    [ "$status" -eq "$salida" ] || { echo "$resultado → $status $output"; false; }
    [ "$(jq -r '.error.codigo' <<<"$output")" = "$codigo" ]
    [ "$(cat "$STUB_DIR/orden")" = $'make apply\nmake isla-operar desplegar' ]
    [ "$(jq -r '.estado + " " + .etiqueta' "$(diario)")" = 'aplicada v1' ]
  done <<'CASOS'
1 DESPLIEGUE_REVERTIDO APLICAR_REVERTIDO 4
1 DESPLIEGUE_FALLIDO APLICAR_FALLIDO 4
4 DESPLIEGUE_REVERSION_FALLIDA REVERSION_FALLIDA 5
3 NINGUNO DESPLIEGUE_EN_CURSO 3
CASOS
}

@test "aplicar: sin línea ISLA_OPERAR (Ansible no llegó) → 4 OPERAR_SIN_RESPUESTA y el diario queda en etapa aplicando" {
  preparar_desplegar
  : > "$STUB_DIR/operar-desplegar.sin-contrato"
  run --separate-stderr H tallerperez --aplicar --etiqueta v1 --json
  [ "$status" -eq 4 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = OPERAR_SIN_RESPUESTA ]
  [ "$(jq -r '.etapa' "$(diario)")" = aplicando ]
  # La corrida siguiente, con el servidor alcanzable, termina.
  rm -f "$STUB_DIR/operar-desplegar.sin-contrato"
  run --separate-stderr H tallerperez --aplicar --etiqueta v1
  [ "$status" -eq 0 ]
  [ "$(jq -r '[.estado, (.etapa // "null")] | join(" ")' "$(diario)")" = 'aplicada null' ]
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 3 --rojo '~/bin/carga-segura desplegar-comando-2-t3 -- env PATH=/usr/bin:$PATH bats tests/hefesto-desplegar-aplicar.bats tests/hefesto-desplegar.bats'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 3 '~/bin/carga-segura desplegar-comando-2-t3 -- env PATH=/usr/bin:$PATH bats tests/hefesto-desplegar-aplicar.bats tests/hefesto-desplegar.bats'` → 0 (mismo comando literal que el rojo).
- Verde, lint puntual: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 3 '~/bin/carga-segura desplegar-comando-2-t3 -- shellcheck -x scripts/hefesto-desplegar.sh'` → 0. La regresión de `tests/hefesto-desplegar-cf.bats` la comprueba el CI del PR (job Tests).
- Commit: `git commit --only -- scripts/hefesto-desplegar.sh tests/hefesto-desplegar-aplicar.bats tests/hefesto-desplegar.bats -m "desplegar: --aplicar con diario write-ahead y bajada de la isla si falla el primer despliegue"`.

## Tarea 4: `--cortar` (compuerta + CNAME al túnel) y `--revertir cortar`

Archivos: `scripts/hefesto-desplegar.sh`, `tests/hefesto-desplegar-cortar.bats` (nuevo).

1. `cortar`: `preparar_isla`; estado `aplicada|cortada` si no `CORTE_SIN_APLICAR` 3; `volcado.restaurado_el` null →
   `CORTE_SIN_VOLCADO` 3; compuerta: `"$RAIZ/scripts/hefesto-estado" --json --servidor "$SERVIDOR" "$SLUG"` sale 0,
   `.islas | length == 1`, `salud.estado == "ok"`, `fuentes.smoke.ok` y `fuentes.restauracion.ok` verdaderos y ambos
   `medido_el` (epoch con `date -u -d`) **mayores** que `aplicada_el`; si no, `CORTE_COMPUERTA` 3 con el motivo. Todo
   esto antes de tocar Cloudflare. Luego `cf_cargar` (`CF_SIN_CONFIGURAR` 4), `tunel_de_isla` (`TUNEL_TOKEN_INVALIDO`
   3), `cf_registros` (`CF_FALLA` 4) y los registros del `dominio`:
   - otro tipo que A/AAAA/CNAME → `CORTE_NOMBRE_OCUPADO` 3;
   - exactamente un CNAME al host del túnel: con `corte` en el diario → `sin_cambios`; sin él → `corte.previo =
     "desconocido"`, `estado: cortada`, salida `cortada`, sin escribir en Cloudflare;
   - si no: diario `etapa: cortando` + `corte {nombre, tunel, previo: <registros completos>, cortado_el: null}` (antes
     de escribir); un CNAME previo → `PUT` sobre su id; vacío → `POST`; si no → `DELETE` de cada uno y `POST`.
     Cuerpo: `{"type":"CNAME","name":<dominio>,"content":<host>,"proxied":true,"ttl":1}`.
   - Verificación: relistar; tiene que quedar exactamente un registro del nombre, CNAME al host. Fallo del alta o de la
     verificación → restaurar el previo (`PUT` del previo sobre el id si fue PUT; si no, borrar lo que haya del nombre y
     `POST` de cada previo) → con éxito `corte: null`, `etapa: null`, `CORTE_FALLIDO` 4; si la restauración falla,
     `REVERSION_FALLIDA` 5 y el diario queda en `cortando` con el previo.
   - Éxito: `estado: cortada`, `etapa: null`, `cortado_el`.
2. `revertir-cortar` (sin exigir main ni `islas/<slug>.yml`): `diario_preparar`; `retirando|retirada` →
   `ISLA_RETIRADA` 3; sin `corte` → `REVERTIR_SIN_CORTE` 3; previo `desconocido` → `REVERTIR_SIN_PREVIO` 3;
   `cf_cargar`, `tunel_de_isla`, `cf_registros`; si los registros del nombre ya son el previo (tipo, contenido) → solo
   limpiar el diario; si no son exactamente un CNAME a `corte.tunel` → `REVERTIR_DERIVA` 3; por cada previo CNAME con
   contenido `^<uuid>\.cfargotunnel\.com$` → `cf_api GET /accounts/<cuenta>/cfd_tunnel/<uuid>`: fallo, o
   `.result.deleted_at != null` → `REVERTIR_DESTINO_LIBERADO` 3. Luego `etapa: revirtiendo-corte`; previo un solo CNAME →
   `PUT` sobre el id actual con los campos del previo; previo vacío → `DELETE`; si no → `DELETE` y `POST` de cada previo
   (si un `POST` falla, recrear el CNAME del corte: éxito → `CF_FALLA` 4, fallo → `REVERSION_FALLIDA` 5). Éxito:
   `estado: aplicada`, `corte: null`, `etapa: null`, salida `revertida`.

Tests (completos):

```bash
#!/usr/bin/env bats
# hefesto desplegar <slug> --cortar y --revertir cortar (plan desplegar-comando-2, tarea 4): compuerta del tablero,
# el nombre público pasa al túnel de la isla con el registro previo en el diario (write-ahead), reversión automática
# si el cambio no se verifica y reversión explícita con detección de deriva y de destino liberado.
# Cloudflare simulado (tests/stubs/hefesto-cf-curl): argv separado por NUL, el token solo por stdin.
bats_require_minimum_version 1.5.0
load ayudante
load desplegar-ayudante

A_PREVIO='{"type":"A","name":"tallerperez.hefesto-studio.cl","content":"203.0.113.10","proxied":true,"ttl":1}'
CORTADO="[{\"type\":\"CNAME\",\"name\":\"tallerperez.hefesto-studio.cl\",\"content\":\"11111111-2222-4333-8444-555555555555.cfargotunnel.com\",\"proxied\":true,\"ttl\":1}]"

# listo_para_cortar [jq de la zona]: aplicada con volcado, tablero sano, y la zona con el A previo del nombre público
# y el A del admin (VPN), que el corte no toca.
listo_para_cortar() {
  preparar_desplegar
  aplicada con-volcado
  tablero_ok
  cf_estado ".registros = [{id: \"$(rid 1)\", type: \"A\", name: \"$NOMBRE\", content: \"203.0.113.10\", proxied: true, ttl: 1},
    {id: \"$(rid 2)\", type: \"A\", name: \"$ADMIN\", content: \"10.77.0.1\", proxied: false, ttl: 1}] | ${1:-.}"
}

escrituras() { grep -cE '^curl (POST|PUT|DELETE) ' "$STUB_DIR/orden" || true; }

@test "cortar: de un A previo a CNAME al túnel (borrar y crear), previo completo en el diario, admin intacto, sin secretos" {
  listo_para_cortar
  run --separate-stderr H tallerperez --cortar --json
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -c '{accion, slug, estado, error}' <<<"$output")" = '{"accion":"cortar","slug":"tallerperez","estado":"cortada","error":null}' ]
  [ "$(registros "$NOMBRE")" = "$CORTADO" ]
  [ "$(registros "$ADMIN")" = '[{"type":"A","name":"admin-tallerperez.hefesto-studio.cl","content":"10.77.0.1","proxied":false,"ttl":1}]' ]
  [ "$(jq -r '.estado' "$(diario)")" = cortada ]
  [ "$(jq -c '.corte.previo | map({type, name, content, proxied, ttl})' "$(diario)")" = "[$A_PREVIO]" ]
  [ "$(jq -r '.corte.previo[0].id' "$(diario)")" = "$(rid 1)" ]
  [ "$(jq -r '.corte.nombre + " " + .corte.tunel' "$(diario)")" = "$NOMBRE $TUNEL_HOST" ]
  grep -qx "curl DELETE /zones/$ZONA/dns_records/$(rid 1)" "$STUB_DIR/orden"
  [ "$(grep -c '^curl POST ' "$STUB_DIR/orden")" -eq 1 ]
  # El diario se escribió con el previo ANTES del primer cambio (write-ahead): la etapa intermedia existió.
  sin_secretos "$output$stderr"
}

@test "cortar: un CNAME previo se cambia con PUT sobre el mismo id (atómico); repetir es sin_cambios sin escribir" {
  listo_para_cortar ".registros[0] |= (.type = \"CNAME\" | .content = \"mvp-tallerperez.coolify.hefesto-studio.cl\")"
  run --separate-stderr H tallerperez --cortar
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$output" = 'DESPLEGAR cortar tallerperez cortada' ]
  [ "$(grep -E '^curl (POST|PUT|DELETE) ' "$STUB_DIR/orden")" = "curl PUT /zones/$ZONA/dns_records/$(rid 1)" ]
  [ "$(jq -r '.registros[] | select(.name == "'"$NOMBRE"'") | .id' "$CF_ESTADO")" = "$(rid 1)" ]
  : > "$STUB_DIR/orden"
  run --separate-stderr H tallerperez --cortar
  [ "$status" -eq 0 ]
  [ "$output" = 'DESPLEGAR cortar tallerperez sin_cambios' ]
  [ "$(escrituras)" -eq 0 ]
}

@test "cortar: el nombre ya apuntaba al túnel sin pasar por el comando → previo desconocido; revertir sale REVERTIR_SIN_PREVIO" {
  listo_para_cortar ".registros[0] |= (.type = \"CNAME\" | .content = \"$TUNEL_HOST\")"
  run --separate-stderr H tallerperez --cortar
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -r '.estado + " " + (.corte.previo | tostring)' "$(diario)")" = 'cortada desconocido' ]
  [ "$(escrituras)" -eq 0 ]
  run --separate-stderr H tallerperez --revertir cortar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = REVERTIR_SIN_PREVIO ]
  [ "$(registros "$NOMBRE")" = "$CORTADO" ]
}

@test "cortar: compuerta — sin aplicar, sin volcado o tablero sin salud/smoke/restauración posteriores → 3 sin tocar Cloudflare" {
  listo_para_cortar
  local antes
  antes=$(cat "$CF_ESTADO")
  diario_jq '.volcado.restaurado_el = null'
  run --separate-stderr H tallerperez --cortar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = CORTE_SIN_VOLCADO ]
  diario_jq '.volcado.restaurado_el = "2026-12-01T00:00:00Z"'
  local filtro
  while IFS= read -r filtro; do
    tablero_ok "$filtro"
    run --separate-stderr H tallerperez --cortar --json
    [ "$status" -eq 3 ] || { echo "$filtro → $status $output"; false; }
    [ "$(jq -r '.error.codigo' <<<"$output")" = CORTE_COMPUERTA ] || { echo "$filtro → $output"; false; }
  done <<'CASOS'
.islas[0].salud.estado = "falla"
.islas[0].fuentes.smoke.ok = false
.islas[0].fuentes.restauracion = null
.islas[0].fuentes.smoke.medido_el = "2020-01-01T00:00:00Z"
.islas[0].fuentes.restauracion.medido_el = "2020-01-01T00:00:00Z"
.islas = []
.version = 2
CASOS
  rm -f "$HEFESTO_ESTADO_ARCHIVO"
  run --separate-stderr H tallerperez --cortar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = CORTE_COMPUERTA ]
  diario_jq '.estado = "nueva"'
  tablero_ok
  run --separate-stderr H tallerperez --cortar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = CORTE_SIN_APLICAR ]
  [ -z "$(llamadas curl)" ]
  [ "$(cat "$CF_ESTADO")" = "$antes" ]
}

@test "cortar: un registro de otro tipo en el nombre (TXT) → 3 CORTE_NOMBRE_OCUPADO sin cambios" {
  listo_para_cortar ".registros += [{id: \"$(rid 3)\", type: \"TXT\", name: \"$NOMBRE\", content: \"v=spf1 -all\", proxied: false, ttl: 1}]"
  run --separate-stderr H tallerperez --cortar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = CORTE_NOMBRE_OCUPADO ]
  [ "$(escrituras)" -eq 0 ]
  [ "$(jq -r '.estado' "$(diario)")" = aplicada ]
}

@test "cortar: el alta del CNAME falla → se recrea el A previo (4 CORTE_FALLIDO); si también falla, 5 y el diario conserva el previo" {
  listo_para_cortar
  CF_FALLA_UNA='POST /dns_records$' run --separate-stderr H tallerperez --cortar --json
  [ "$status" -eq 4 ] || { echo "$output $stderr"; false; }
  [ "$(jq -r '.error.codigo' <<<"$output")" = CORTE_FALLIDO ]
  [ "$(registros "$NOMBRE")" = "[$A_PREVIO]" ]
  [ "$(jq -r '[.estado, (.etapa // "null"), (.corte | tostring)] | join(" ")' "$(diario)")" = 'aplicada null null' ]
  CF_FALLA='POST /dns_records$' run --separate-stderr H tallerperez --cortar --json
  [ "$status" -eq 5 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = REVERSION_FALLIDA ]
  [ "$(jq -r '.etapa' "$(diario)")" = cortando ]
  [ "$(jq -c '.corte.previo | map({type, name, content, proxied, ttl})' "$(diario)")" = "[$A_PREVIO]" ]
}

@test "cortar: sin zona o sin token de API → 4 CF_SIN_CONFIGURAR; token del túnel ausente → 3 TUNEL_TOKEN_INVALIDO" {
  listo_para_cortar
  sed -i '/^hefesto_cf_zona_id:/d' "$REPO/group_vars/contabo/vars.yml"
  git -C "$REPO" commit -qam 'sin zona' && git -C "$REPO" push -q origin main
  run --separate-stderr H tallerperez --cortar --json
  [ "$status" -eq 4 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = CF_SIN_CONFIGURAR ]
  printf 'hefesto_cf_zona_id: "%s"\n' "$ZONA" >> "$REPO/group_vars/contabo/vars.yml"
  (cd "$REPO" && sops unset group_vars/contabo/secretos.sops.yaml '["islas_secretos"]["tallerperez"]["CLOUDFLARED_TUNNEL_TOKEN"]')
  git -C "$REPO" commit -qam 'sin token' && git -C "$REPO" push -q origin main
  run --separate-stderr H tallerperez --cortar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = TUNEL_TOKEN_INVALIDO ]
  [ "$(escrituras)" -eq 0 ]
}

@test "revertir cortar: vuelve el A previo (borrar CNAME y recrear) aun fuera de main; diario aplicada sin corte" {
  listo_para_cortar
  H tallerperez --cortar > /dev/null
  git -C "$REPO" switch -q -c urgencia
  run --separate-stderr H tallerperez --revertir cortar --json
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -c '{accion, estado, error}' <<<"$output")" = '{"accion":"revertir-cortar","estado":"revertida","error":null}' ]
  [ "$(registros "$NOMBRE")" = "[$A_PREVIO]" ]
  [ "$(jq -r '[.estado, (.etapa // "null"), (.corte | tostring)] | join(" ")' "$(diario)")" = 'aplicada null null' ]
  sin_secretos "$output$stderr"
  # Sin corte en el diario: nada que revertir.
  run --separate-stderr H tallerperez --revertir cortar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = REVERTIR_SIN_CORTE ]
}

@test "revertir cortar: un CNAME previo vuelve con PUT sobre el mismo id" {
  listo_para_cortar ".registros[0] |= (.type = \"CNAME\" | .content = \"mvp-tallerperez.coolify.hefesto-studio.cl\")"
  H tallerperez --cortar > /dev/null
  : > "$STUB_DIR/orden"
  run --separate-stderr H tallerperez --revertir cortar
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$output" = 'DESPLEGAR revertir-cortar tallerperez revertida' ]
  [ "$(grep -E '^curl (POST|PUT|DELETE) ' "$STUB_DIR/orden")" = "curl PUT /zones/$ZONA/dns_records/$(rid 1)" ]
  [ "$(registros "$NOMBRE")" = '[{"type":"CNAME","name":"tallerperez.hefesto-studio.cl","content":"mvp-tallerperez.coolify.hefesto-studio.cl","proxied":true,"ttl":1}]' ]
}

@test "revertir cortar: si alguien cambió el nombre a mano → 3 REVERTIR_DERIVA y no se pisa" {
  listo_para_cortar
  H tallerperez --cortar > /dev/null
  jq '(.registros[] | select(.name == "'"$NOMBRE"'") | .content) = "otro.hefesto-studio.cl"' "$CF_ESTADO" > "$CF_ESTADO.n" &&
    mv "$CF_ESTADO.n" "$CF_ESTADO"
  local antes
  antes=$(cat "$CF_ESTADO")
  run --separate-stderr H tallerperez --revertir cortar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = REVERTIR_DERIVA ]
  [ "$(cat "$CF_ESTADO")" = "$antes" ]
  [ "$(jq -r '.estado' "$(diario)")" = cortada ]
}

@test "revertir cortar: el previo apuntaba a otro túnel ya borrado o inexistente → 3 REVERTIR_DESTINO_LIBERADO; vivo → se restaura" {
  listo_para_cortar ".registros[0] |= (.type = \"CNAME\" | .content = \"$OTRO_TUNEL.cfargotunnel.com\")
    | .tuneles[\"$CUENTA/$OTRO_TUNEL\"] = {deleted_at: null}"
  H tallerperez --cortar > /dev/null
  local antes
  jq --arg k "$CUENTA/$OTRO_TUNEL" '.tuneles[$k].deleted_at = "2026-11-30T00:00:00Z"' "$CF_ESTADO" > "$CF_ESTADO.n" &&
    mv "$CF_ESTADO.n" "$CF_ESTADO"
  antes=$(jq -c '.registros' "$CF_ESTADO")
  run --separate-stderr H tallerperez --revertir cortar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = REVERTIR_DESTINO_LIBERADO ]
  [ "$(jq -c '.registros' "$CF_ESTADO")" = "$antes" ]
  jq --arg k "$CUENTA/$OTRO_TUNEL" 'del(.tuneles[$k])' "$CF_ESTADO" > "$CF_ESTADO.n" && mv "$CF_ESTADO.n" "$CF_ESTADO"
  run --separate-stderr H tallerperez --revertir cortar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = REVERTIR_DESTINO_LIBERADO ]
  jq --arg k "$CUENTA/$OTRO_TUNEL" '.tuneles[$k] = {deleted_at: null}' "$CF_ESTADO" > "$CF_ESTADO.n" && mv "$CF_ESTADO.n" "$CF_ESTADO"
  run --separate-stderr H tallerperez --revertir cortar
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -r '.registros[] | select(.name == "'"$NOMBRE"'") | .content' "$CF_ESTADO")" = "$OTRO_TUNEL.cfargotunnel.com" ]
}

@test "cortar y revertir: con la isla retirándose o retirada → 3 ISLA_RETIRADA" {
  listo_para_cortar
  H tallerperez --cortar > /dev/null
  diario_jq '.estado = "retirando"'
  run --separate-stderr H tallerperez --revertir cortar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = ISLA_RETIRADA ]
  run --separate-stderr H tallerperez --cortar --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = ISLA_RETIRADA ]
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 4 --rojo '~/bin/carga-segura desplegar-comando-2-t4 -- env PATH=/usr/bin:$PATH bats tests/hefesto-desplegar-cortar.bats'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 4 '~/bin/carga-segura desplegar-comando-2-t4 -- env PATH=/usr/bin:$PATH bats tests/hefesto-desplegar-cortar.bats'` → 0 (mismo comando literal que el rojo).
- Verde, lint puntual: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 4 '~/bin/carga-segura desplegar-comando-2-t4 -- shellcheck -x scripts/hefesto-desplegar.sh scripts/desplegar-cf.sh'` → 0. La regresión de `tests/hefesto-desplegar-aplicar.bats` y `tests/hefesto-desplegar.bats` la comprueba el CI del PR (job Tests).
- Commit: `git commit --only -- scripts/hefesto-desplegar.sh tests/hefesto-desplegar-cortar.bats -m "desplegar: --cortar con compuerta del tablero y previo en el diario, y --revertir cortar con deriva y destino liberado"`.

## Tarea 5: `--retirar` con verificación de CNAME colgante y PR de retiro

Archivos: `scripts/hefesto-desplegar.sh`, `tests/hefesto-desplegar-retirar.bats` (nuevo).

1. Orden de comprobaciones: `diario_preparar`; estado `retirada` → `sin_cambios` (con `pr=` de
   `gh pr view retirar/<slug>` si no hay `--sin-pr`), sin llamar a nada más. Luego `preparar_isla` sin el chequeo de
   `ISLA_RETIRADA` (un `retirando` se retoma). Nombres = `.dominio` + `.puertos[].dominio` (los que existan): cada uno
   `^([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.)*hefesto-studio\.cl$` o `NOMBRE_FUERA_DE_ZONA` 1. `cf_cargar`,
   `tunel_de_isla`, `cf_registros`.
2. Si `retiro.tunel_borrado_el` existe, saltar a 6. Si no: otro nombre con `content` = host del túnel →
   `RETIRO_REGISTRO_AJENO` 3 (con los nombres en stderr). Diario `estado: retirando`, `etapa: retirando`,
   `retiro {estado_previo: <estado anterior>, snapshot: null, borrados: [], tunel_borrado_el: null}`.
3. `operar cortar-entrada` → `operar respaldo-final`: exige `rc=0`, `snapshot=<id>` y `horas=0`; si no,
   `deshacer_retiro` y `RETIRO_SIN_RESPALDO` 3. Guardar `retiro.snapshot`.
4. Por cada A/AAAA/CNAME con un nombre de la isla: agregarlo completo a `retiro.borrados` (escribir el diario) y
   `DELETE`. Luego `DELETE …/cfd_tunnel/<t>/connections` y `DELETE …/cfd_tunnel/<t>`. Cualquier fallo en 4 →
   `deshacer_retiro` y `RETIRO_FALLIDO` 4.
5. `deshacer_retiro`: `POST` de cada registro de `retiro.borrados` (type, name, content, proxied, ttl) y
   `operar abrir-entrada`; todo bien → diario `estado: <estado_previo>`, `etapa: null`, `retiro: null`; si algo falla →
   `REVERSION_FALLIDA` 5 (el diario conserva `retiro`).
6. Túnel borrado (punto sin retorno): `etapa: tunel-borrado`, `retiro.tunel_borrado_el`. `operar bajar` (rc≠0 o sin
   respuesta → `RETIRO_INCOMPLETO` 4, diario en `retirando`).
7. Colgantes: `cf_registros` y `cf_api GET` del túnel. Por cada hallazgo una línea a stderr:
   `COLGANTE nombre=<n> tipo=<t> destino=<c>` (A/AAAA/CNAME con nombre de la isla, o cualquier registro con contenido =
   host) o `COLGANTE tunel=<host> estado=vivo|desconocido`; si hay alguno → `RETIRO_CNAME_COLGANTE` 3 sin PR.
8. PR: `git switch -c retirar/<slug>` (o `switch` si existe) desde main, `git rm -q islas/<slug>.yml`, `ARCHIVOS=(islas/<slug>.yml)`,
   `RAMA=retirar/<slug>`, `publicar "retirar <slug>: la isla deja islas/ (túnel y DNS revocados, respaldo final <snapshot>)"
   islas/<slug>.yml` con el cuerpo de PR propio de retiro (agregar a `publicar` una variable `PR_CUERPO` con el texto
   actual como valor por omisión; el título sigue `desplegar: <slug> (retirar)`). `_asignaciones.yml`, `<slug>.age.pub`
   y sops no se tocan. Diario `estado: retirada`, `etapa: null`. Salida `retirada` + `PENDIENTE AVISAR_ALIAS:<d>`.

Tests (completos):

```bash
#!/usr/bin/env bats
# hefesto desplegar <slug> --retirar (plan desplegar-comando-2, tarea 5): cortar-entrada → respaldo final (horas=0) →
# borrar DNS de los nombres de la isla → borrar el túnel (punto sin retorno) → bajar → verificación de CNAME/A/AAAA
# colgantes → PR retirar/<slug> que saca islas/<slug>.yml. Antes del túnel, un fallo deshace (DNS recreado del diario
# y abrir-entrada); después, RETIRO_INCOMPLETO y la corrida siguiente retoma. Cloudflare, make y gh simulados.
bats_require_minimum_version 1.5.0
load ayudante
load desplegar-ayudante

# para_retirar [jq de la zona]: aplicada y cortada (CNAME del nombre al túnel), el A del admin y un registro ajeno a la
# isla que no se toca.
para_retirar() {
  preparar_desplegar
  aplicada con-volcado
  cf_estado ".registros = [{id: \"$(rid 1)\", type: \"CNAME\", name: \"$NOMBRE\", content: \"$TUNEL_HOST\", proxied: true, ttl: 1},
    {id: \"$(rid 2)\", type: \"A\", name: \"$ADMIN\", content: \"10.77.0.1\", proxied: false, ttl: 1},
    {id: \"$(rid 3)\", type: \"A\", name: \"leads.hefesto-studio.cl\", content: \"203.0.113.20\", proxied: true, ttl: 1}] | ${1:-.}"
  diario_jq ".estado = \"cortada\" | .corte = {nombre: \"$NOMBRE\", tunel: \"$TUNEL_HOST\", previo: [], cortado_el: \"2026-12-01T00:00:00Z\"}"
  : > "$STUB_DIR/orden"
}

linea() { grep -nxF -- "$1" "$STUB_DIR/orden" | head -n 1 | cut -d: -f1; }
tunel_borrado() { jq -e --arg k "$CUENTA/$TUNEL" '.tuneles[$k].deleted_at != null' "$CF_ESTADO" > /dev/null; }

@test "retirar: orden completo, DNS de la isla y túnel borrados, lo ajeno intacto, PR local que saca islas/tallerperez.yml" {
  para_retirar
  local asign secretos
  asign=$(sha256sum < "$REPO/islas/_asignaciones.yml")
  secretos=$(sha256sum < "$REPO/group_vars/contabo/secretos.sops.yaml")
  run --separate-stderr H tallerperez --retirar --sin-pr --json
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -c '{accion, slug, estado, rama, archivos, pendientes, error}' <<<"$output")" = \
    '{"accion":"retirar","slug":"tallerperez","estado":"retirada","rama":"retirar/tallerperez","archivos":["islas/tallerperez.yml"],"pendientes":[],"error":null}' ]
  local corte respaldo dns1 dns2 conex tunel bajar
  corte=$(linea 'make isla-operar cortar-entrada')
  respaldo=$(linea 'make isla-operar respaldo-final')
  dns1=$(linea "curl DELETE /zones/$ZONA/dns_records/$(rid 1)")
  dns2=$(linea "curl DELETE /zones/$ZONA/dns_records/$(rid 2)")
  conex=$(linea "curl DELETE /accounts/$CUENTA/cfd_tunnel/$TUNEL/connections")
  tunel=$(linea "curl DELETE /accounts/$CUENTA/cfd_tunnel/$TUNEL")
  bajar=$(linea 'make isla-operar bajar')
  [[ -n $corte && -n $respaldo && -n $dns1 && -n $dns2 && -n $conex && -n $tunel && -n $bajar ]] || { cat "$STUB_DIR/orden"; false; }
  ((corte < respaldo && respaldo < dns1 && respaldo < dns2 && dns1 < tunel && dns2 < tunel && conex < tunel && tunel < bajar))
  # Después de bajar hay una relectura de la zona y del túnel (verificación de colgantes).
  [ "$(sed -n "$((bajar + 1)),\$p" "$STUB_DIR/orden" | grep -c '^curl GET ')" -ge 2 ]
  [ "$(grep -cE '^make (apply|isla-operar (desplegar|abrir-entrada))' "$STUB_DIR/orden" || true)" -eq 0 ]
  [ "$(registros "$NOMBRE")" = '[]' ]
  [ "$(registros "$ADMIN")" = '[]' ]
  [ "$(registros leads.hefesto-studio.cl)" = '[{"type":"A","name":"leads.hefesto-studio.cl","content":"203.0.113.20","proxied":true,"ttl":1}]' ]
  tunel_borrado
  # Git: rama retirar/tallerperez con un commit que solo borra la isla; asignaciones y sops se conservan.
  [ "$(git -C "$REPO" rev-parse --abbrev-ref HEAD)" = retirar/tallerperez ]
  [ "$(git -C "$REPO" log -1 --format=%s)" = 'retirar tallerperez: la isla deja islas/ (túnel y DNS revocados, respaldo final 5f3a9c21)' ]
  [ "$(git -C "$REPO" show --name-status --format= HEAD)" = $'D\tislas/tallerperez.yml' ]
  [ "$(sha256sum < "$REPO/islas/_asignaciones.yml")" = "$asign" ]
  [ "$(sha256sum < "$REPO/group_vars/contabo/secretos.sops.yaml")" = "$secretos" ]
  [ ! -s "$STUB_LOG" ]
  # Diario: retirada, con el respaldo final y lo borrado (registros completos, para auditoría).
  [ "$(jq -r '[.estado, (.etapa // "null"), .retiro.snapshot] | join(" ")' "$(diario)")" = 'retirada null 5f3a9c21' ]
  [ "$(jq -c '.retiro.borrados | map(.id) | sort' "$(diario)")" = "[\"$(rid 1)\",\"$(rid 2)\"]" ]
  jq -e '.retiro.tunel_borrado_el | test("Z$")' "$(diario)" > /dev/null
  sin_secretos "$output$stderr"
}

@test "retirar: sin --sin-pr publica retirar/tallerperez y abre el PR; repetir es sin_cambios sin tocar nada" {
  para_retirar
  run --separate-stderr H tallerperez --retirar --json
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -r '.pr' <<<"$output")" = 'https://github.com/buguenocesar92/infra-contabo/pull/999' ]
  grep -qF 'gh pr create --base main --head retirar/tallerperez' "$STUB_LOG"
  git -C "$BATS_TEST_TMPDIR/remoto.git" rev-parse --verify -q refs/heads/retirar/tallerperez
  : > "$STUB_DIR/orden"
  run --separate-stderr H tallerperez --retirar
  [ "$status" -eq 0 ]
  [ "$(head -n 1 <<<"$output")" = 'DESPLEGAR retirar tallerperez sin_cambios pr=https://github.com/buguenocesar92/infra-contabo/pull/999' ]
  [ "$(grep -cE '^(make|curl (POST|PUT|DELETE))' "$STUB_DIR/orden" || true)" -eq 0 ]
  [ "$(grep -c 'pr create' "$STUB_LOG")" -eq 1 ]
}

@test "retirar: un nombre de la isla fuera de hefesto-studio.cl → 1 NOMBRE_FUERA_DE_ZONA antes de tocar nada" {
  para_retirar
  yq -i '.puertos.admin.dominio = "admin.tallerperez.cl"' "$REPO/islas/tallerperez.yml"
  git -C "$REPO" commit -qam 'admin fuera de la zona' && git -C "$REPO" push -q origin main
  run --separate-stderr H tallerperez --retirar --sin-pr --json
  [ "$status" -eq 1 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = NOMBRE_FUERA_DE_ZONA ]
  [ ! -s "$STUB_DIR/orden" ]
  [ "$(jq -r '.estado' "$(diario)")" = cortada ]
}

@test "retirar: otro nombre de la zona apunta al túnel de la isla → 3 RETIRO_REGISTRO_AJENO sin cambiar nada" {
  para_retirar ".registros += [{id: \"$(rid 4)\", type: \"CNAME\", name: \"viejo.hefesto-studio.cl\", content: \"$TUNEL_HOST\", proxied: true, ttl: 1}]"
  local antes
  antes=$(cat "$CF_ESTADO")
  run --separate-stderr H tallerperez --retirar --sin-pr --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = RETIRO_REGISTRO_AJENO ]
  [[ "$stderr" == *viejo.hefesto-studio.cl* ]]
  [ "$(cat "$CF_ESTADO")" = "$antes" ]
  [ "$(grep -cE '^make ' "$STUB_DIR/orden" || true)" -eq 0 ]
}

@test "retirar: sin respaldo final fresco (horas>0 o rc≠0) → 3 RETIRO_SIN_RESPALDO, reabre la entrada y no borra DNS" {
  para_retirar
  local extra
  for extra in 'snapshot=5f3a9c21 horas=3' 'snapshot=- horas=-'; do
    printf '%s\n' "$extra" > "$STUB_DIR/operar-respaldo-final.extra"
    : > "$STUB_DIR/orden"
    run --separate-stderr H tallerperez --retirar --sin-pr --json
    [ "$status" -eq 3 ] || { echo "$extra → $status $output"; false; }
    [ "$(jq -r '.error.codigo' <<<"$output")" = RETIRO_SIN_RESPALDO ]
    [ "$(grep '^make ' "$STUB_DIR/orden")" = $'make isla-operar cortar-entrada\nmake isla-operar respaldo-final\nmake isla-operar abrir-entrada' ]
    [ "$(grep -cE '^curl (POST|PUT|DELETE)' "$STUB_DIR/orden" || true)" -eq 0 ]
    [ "$(jq -r '[.estado, (.etapa // "null"), (.retiro | tostring)] | join(" ")' "$(diario)")" = 'cortada null null' ]
  done
  rm -f "$STUB_DIR/operar-respaldo-final.extra"
  echo 1 > "$STUB_DIR/operar-abrir-entrada.rc"
  printf 'snapshot=5f3a9c21 horas=3\n' > "$STUB_DIR/operar-respaldo-final.extra"
  run --separate-stderr H tallerperez --retirar --sin-pr --json
  [ "$status" -eq 5 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = REVERSION_FALLIDA ]
}

@test "retirar: el borrado del túnel falla → DNS recreado del diario y entrada reabierta (4 RETIRO_FALLIDO); el túnel sigue vivo" {
  para_retirar
  local antes
  antes=$(registros)
  CF_FALLA="DELETE ^/accounts/[0-9a-f]+/cfd_tunnel/[0-9a-f-]+\$" run --separate-stderr H tallerperez --retirar --sin-pr --json
  [ "$status" -eq 4 ] || { echo "$output $stderr"; false; }
  [ "$(jq -r '.error.codigo' <<<"$output")" = RETIRO_FALLIDO ]
  [ "$(registros | jq -c 'sort_by(.name)')" = "$(jq -c 'sort_by(.name)' <<<"$antes")" ]
  run ! tunel_borrado
  [ "$(tail -n 1 "$STUB_DIR/orden")" = 'make isla-operar abrir-entrada' ]
  [ "$(grep -cE '^make isla-operar bajar' "$STUB_DIR/orden" || true)" -eq 0 ]
  [ "$(jq -r '[.estado, (.etapa // "null"), (.retiro | tostring)] | join(" ")' "$(diario)")" = 'cortada null null' ]
  [ "$(git -C "$REPO" rev-parse --abbrev-ref HEAD)" = main ]
  [ -e "$REPO/islas/tallerperez.yml" ]
}

@test "retirar: falla después del túnel (bajar) → 4 RETIRO_INCOMPLETO en retirando; la corrida siguiente retoma desde bajar" {
  para_retirar
  echo 1 > "$STUB_DIR/operar-bajar.rc"
  run --separate-stderr H tallerperez --retirar --sin-pr --json
  [ "$status" -eq 4 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = RETIRO_INCOMPLETO ]
  tunel_borrado
  [ "$(jq -r '.estado' "$(diario)")" = retirando ]
  jq -e '.retiro.tunel_borrado_el != null' "$(diario)" > /dev/null
  [ "$(git -C "$REPO" rev-parse --abbrev-ref HEAD)" = main ]
  rm -f "$STUB_DIR/operar-bajar.rc"
  : > "$STUB_DIR/orden"
  run --separate-stderr H tallerperez --retirar --sin-pr
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(head -n 1 <<<"$output")" = 'DESPLEGAR retirar tallerperez retirada' ]
  [ "$(grep '^make ' "$STUB_DIR/orden")" = 'make isla-operar bajar' ]
  [ "$(grep -cE '^curl (POST|PUT|DELETE)' "$STUB_DIR/orden" || true)" -eq 0 ]
}

@test "retirar: un CNAME que reaparece o el túnel que no figura borrado → 3 RETIRO_CNAME_COLGANTE, sin PR; limpio, termina" {
  para_retirar
  CF_REAPARECE="{\"id\":\"$(rid 9)\",\"type\":\"CNAME\",\"name\":\"$NOMBRE\",\"content\":\"$TUNEL_HOST\",\"proxied\":true,\"ttl\":1}" \
    run --separate-stderr H tallerperez --retirar --sin-pr --json
  [ "$status" -eq 3 ] || { echo "$output $stderr"; false; }
  [ "$(jq -r '.error.codigo' <<<"$output")" = RETIRO_CNAME_COLGANTE ]
  [[ "$stderr" == *"COLGANTE nombre=$NOMBRE tipo=CNAME destino=$TUNEL_HOST"* ]]
  [ "$(jq -r '.estado' "$(diario)")" = retirando ]
  [ "$(git -C "$REPO" rev-parse --abbrev-ref HEAD)" = main ]
  [ -e "$REPO/islas/tallerperez.yml" ]
  # Alguien limpió el registro: la corrida siguiente termina.
  jq --arg id "$(rid 9)" '.registros |= map(select(.id != $id))' "$CF_ESTADO" > "$CF_ESTADO.n" && mv "$CF_ESTADO.n" "$CF_ESTADO"
  run --separate-stderr H tallerperez --retirar --sin-pr
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$(jq -r '.estado' "$(diario)")" = retirada ]
}

@test "retirar: el túnel no figura borrado tras el DELETE → 3 RETIRO_CNAME_COLGANTE (COLGANTE tunel=…)" {
  para_retirar
  CF_TUNEL_NO_BORRA=1 run --separate-stderr H tallerperez --retirar --sin-pr --json
  [ "$status" -eq 3 ]
  [ "$(jq -r '.error.codigo' <<<"$output")" = RETIRO_CNAME_COLGANTE ]
  [[ "$stderr" == *"COLGANTE tunel=$TUNEL_HOST"* ]]
  [ "$(jq -r '.estado' "$(diario)")" = retirando ]
}

@test "retirar: un nombre ajeno que pasa a apuntar al túnel después del borrado → 3 RETIRO_CNAME_COLGANTE" {
  para_retirar
  CF_REAPARECE="{\"id\":\"$(rid 8)\",\"type\":\"CNAME\",\"name\":\"otro.hefesto-studio.cl\",\"content\":\"$TUNEL_HOST\",\"proxied\":true,\"ttl\":1}" \
    run --separate-stderr H tallerperez --retirar --sin-pr --json
  [ "$status" -eq 3 ]
  [[ "$stderr" == *"COLGANTE nombre=otro.hefesto-studio.cl tipo=CNAME destino=$TUNEL_HOST"* ]]
}

@test "retirar: un dominio propio del cliente (alias externo) deja PENDIENTE AVISAR_ALIAS" {
  para_retirar
  yq -i '.dominios += [{"nombre": "tallerperez.cl", "dueno_registro": "cliente"}]' "$REPO/islas/tallerperez.yml"
  git -C "$REPO" commit -qam 'alias del cliente' && git -C "$REPO" push -q origin main
  run --separate-stderr H tallerperez --retirar --sin-pr
  [ "$status" -eq 0 ] || { echo "$output $stderr"; false; }
  [ "$output" = $'DESPLEGAR retirar tallerperez retirada\nPENDIENTE AVISAR_ALIAS:tallerperez.cl' ]
}

@test "retirar: islas manuales (calify, portal, control) → 3 ISLA_MANUAL sin llamar a nada" {
  para_retirar
  local s
  for s in calify portal control; do
    run --separate-stderr H "$s" --retirar --sin-pr --json
    [ "$status" -eq 3 ] || { echo "$s → $status"; false; }
    [ "$(jq -r '.error.codigo' <<<"$output")" = ISLA_MANUAL ]
  done
  [ ! -s "$STUB_DIR/orden" ]
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 5 --rojo '~/bin/carga-segura desplegar-comando-2-t5 -- env PATH=/usr/bin:$PATH bats tests/hefesto-desplegar-retirar.bats'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 5 '~/bin/carga-segura desplegar-comando-2-t5 -- env PATH=/usr/bin:$PATH bats tests/hefesto-desplegar-retirar.bats'` → 0 (mismo comando literal que el rojo).
- Verde, lint puntual: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 5 '~/bin/carga-segura desplegar-comando-2-t5 -- shellcheck -x scripts/hefesto-desplegar.sh'` → 0. La regresión de cortar, aplicar y `tests/hefesto-desplegar.bats` la comprueba el CI del PR (job Tests).
- Commit: `git commit --only -- scripts/hefesto-desplegar.sh tests/hefesto-desplegar-retirar.bats -m "desplegar: --retirar con respaldo final, punto sin retorno en el túnel y verificación de CNAME colgante antes del PR"`.

## Tarea 6: README

Archivo: `README.md`. Sección nueva `### hefesto desplegar: aplicar, cortar y retirar (spec desplegar §11)` antes de
`### Vencimientos de dominio y certificado (spec desplegar §4.7)` (`README.md:374`): el orden
`--solo-preparar → --proyecto → merge → --aplicar --etiqueta <e> → (volcado) → --cortar → … → --retirar`, qué revierte
cada uno (decisión 1), `--revertir cortar`, la salida 5, dónde vive el diario, `make isla-operar`, y los
prerrequisitos de César: `cloudflare_api_token` en sops (zona `hefesto-studio.cl`, DNS edit + Tunnel edit) y
`hefesto_cf_zona_id` en `group_vars/contabo/vars.yml`. Sin valores reales.

- Verificación: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 6 '~/bin/carga-segura desplegar-comando-2-t6 -- grep -qF "hefesto_cf_zona_id" README.md && ~/bin/carga-segura desplegar-comando-2-t6 -- grep -qF -- "--revertir cortar" README.md && ~/bin/carga-segura desplegar-comando-2-t6 -- grep -qF "RETIRO_CNAME_COLGANTE" README.md && ~/bin/carga-segura desplegar-comando-2-t6 -- grep -qF "make isla-operar" README.md'` → 0.
- Commit: `git commit --only -- README.md -m "docs: hefesto desplegar aplicar, cortar y retirar con su reversión y prerrequisitos"`.

## Final: escáneres y verificación en el CI del PR

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-comando-2 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.
- Lo comprueba el CI del PR (job Tests): `make shellcheck`, `make islas-validar` (portal, control, calify y la isla de prueba siguen válidas), `yamllint -s roles/islas/tasks`, `make secretos` (`no leaks found`; los valores de prueba `cfprueba_NOESREAL_…` y `SECRETOTUNELPRUEBA…` no deben disparar gitleaks; si lo hacen, `gitleaks:allow` en esa línea del ayudante, nunca tocar `.gitleaks.toml`) y los 11 archivos bats del carril juntos (`hefesto-desplegar`, `-cf`, `-aplicar`, `-cortar`, `-retirar`, `isla-operar`, `isla-desplegar`, `islas-desplegar-rol`, `hefesto-esquemas`, `hefesto-estado`, `multi-servidor`).

Si un escáner marca algo preexistente fuera de los archivos del carril (p. ej. `scripts/cf-apex/crear-hooks.sh`), no se
corrige: se anota con archivo:línea en el commit final.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-desplegar-comando-2`. Antes de empezar:
  `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`.
- TDD por tarea: tests → rojo con `verificar.sh … --rojo` → implementación → verde → `git commit --only -- <rutas>`.
  Nunca `git add -A`, `reset`, `checkout` de archivos ajenos, push, merge ni PR.
- **Los tests del plan son el contrato: no se editan** (ni para relajarlos); si uno parece contradictorio, se deja en
  rojo y se explica en el commit.
- Todo simulado nuevo que registre argv usa `printf '%s\0' "$@"` (ver «Regla para todo simulado…»). Nunca `$*`.
- **Prohibido** exportar, subir o tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO` (ni en comandos, ni en archivos).
- Los comandos de verificación de cada tarea van envueltos en `~/bin/carga-segura` (según la regla de César del 2-dic), uno por comando simple; no anidar uno dentro de otro.
- No editar `.superpowers/minimax/desplegar-comando-2/verificacion.txt` a mano, ni este plan, ni la spec, ni nada en
  `~/.claude/skills/**`.
- Nada contra producción: ni `make apply`, `make check`, `make isla-operar` real, `ansible` contra Contabo, ssh, docker
  real, systemctl ni la API real de Cloudflare. Solo los stubs de `tests/stubs/`.
- Sin secretos: no leer `.env`, no descifrar el sops real, no imprimir tokens; los tests usan valores falsos.
- No tocar `schemas/isla-v1.schema.json`, `islas/*.yml`, `group_vars/`, `roles/islas/files/isla-desplegar`,
  `roles/islas/files/islas-tablero`, `tests/stubs/hefesto-gh` ni `bin/hefesto`.
- En `scripts/hefesto-desplegar.sh`: ningún `mktemp` nuevo, ningún `/tmp`, ningún secreto en una variable exportada,
  argv o mensaje; slug, etiqueta y nombres siempre entre comillas.
- Si un comando no puede correr por el entorno (no por el código), registrarlo igual con `verificar.sh` y explicar la
  causa en el commit.
- Mensajes de commit en español, sin atribución a IA.

## Fuera de alcance

- Firma, tablero, vencimientos, paquete, restauración automática (otros carriles); `isla-desplegar` y el smoke.
- El volcado de graduar (`desplegar-volcado`): aquí solo `PENDIENTE VOLCADO` y `CORTE_SIN_VOLCADO`.
- `make apply` real, Calify real, `respaldos_activo`, cargar `cloudflare_api_token` o `hefesto_cf_zona_id` reales.
- Lista de compose o servicios de readyz por isla en `isla-operar` (decisión 7).
- Retirar islas manuales (portal, control, calify): salen `ISLA_MANUAL`.
- El token en argv de `scripts/cf-apex/crear-hooks.sh:13-22` (hallazgo aparte).
- Al mergear el PR de retiro, el rol respaldos borra del servidor la configuración y la clave del repo `isla-<slug>`
  (`roles/respaldos/tasks/main.yml:219-237`); la clave sigue en sops. Cambiar ese comportamiento es otro carril.
- Push, PR o merge a `feature/hefesto-desplegar`.

PLAN_LISTO
