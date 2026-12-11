# Plan `desplegar-tablero-costo`: tablero y costo por cliente (spec §4.6)

Repo infra-contabo, worktree `/home/cesar/ai-worktrees/infra-contabo-desplegar-tablero-costo`, rama
`feature/desplegar-tablero-costo`. Spec: `/home/cesar/ai-worktrees/infra-contabo-desplegar/docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md`
§4.3.2 (smoke horario) y §4.6 (tablero y costo); decisión §10.2: costo por **tarifa interna por plan** en `group_vars`.
Solo Hefesto. Todo local: ningún test toca Contabo, Cloudflare, R2 ni un dockerd real.

## Objetivo

Un timer horario en el servidor (root) mide cada isla de `islas_lista`, calcula su costo estimado con tarifas de
`group_vars` y publica `index.html` + `estado.json` en el borde Caddy **solo por VPN**. `scripts/hefesto-estado` lee
ese JSON en la terminal del operador (`hefesto estado [<c>]`; el carril `desplegar-comando` lo enlaza).

## Diagnóstico

Verificado en el worktree (HEAD `a318168`):

1. **Las islas y su forma.** `roles/islas/defaults/main.yml:8-30` documenta cada entrada de `islas_lista` (`slug`,
   `uid`, `recursos: {cpus, memoria, pids}`, `respaldo: {plan,…}`, `env`). Contabo las define en
   `group_vars/contabo/vars.yml:52` (portal, control, calify). El home de cada isla es `islas_raiz/<slug>` =
   `/srv/islas/<slug>` (`roles/islas/tasks/isla.yml:7`).
2. **Root nunca lee ni escribe dentro del home de una isla** (`roles/islas/tasks/isla.yml:1-3`: la isla puede poner
   enlaces ahí). La versión desplegada vive en el home: `isla-desplegar` guarda la etiqueta en
   `$HOME/.local/state/isla-desplegar/actual` (`roles/islas/files/isla-desplegar:27`), con el proyecto en `$HOME/repo`
   y el `.env` en `$HOME/config/app.env` (`:21-22`). ⇒ el tablero lee la versión y corre el smoke **como la isla**
   (`runuser -u isla-<slug> --`), nunca abriendo esos archivos como root.
3. **CPU y memoria:** el tope de la isla es el slice `user-<uid>.slice` (`roles/islas/tasks/isla.yml:66-70`,
   `templates/slice-isla.conf.j2`). Sus contadores están en `/sys/fs/cgroup/user.slice/user-<uid>.slice/{cpu.stat,memory.current}`
   (archivos del kernel, seguros para root).
4. **Disco: contradicción con el pedido.** `hefesto-tenant-disco cuotas` (`roles/tenants_host/files/hefesto-tenant-disco:316-329`)
   solo lista los **tenants** de `/var/lib/hefesto/tenants/*.conf` (`:298-305`, discos loop en `/srv/hefesto/tenants`);
   las islas viven en `/srv/islas/<slug>` sin disco propio. **Salida:** usar `hefesto-tenant-disco cuotas` cuando la
   isla aparezca montada ahí (fuente `tenant-disco`, con total) y, si no, `du -sxm /srv/islas/<slug>` con `nice`,
   `ionice -c 3` y `timeout 600`, guardado `islas_tablero_disco_cada_horas` (24) para no recorrer el árbol cada hora
   (fuente `du`, sin total). `du` solo hace `stat` (no sigue enlaces, `-x` no cruza montajes).
5. **Respaldo:** repo restic `isla-<slug>` (`roles/respaldos/vars/main.yml:24`), solo con `respaldos_activo` y
   `respaldo:` declarado. `respaldo estado <repo>` imprime `repo=… ultimo=… horas=…` sin crear nada
   (`roles/respaldos/files/respaldo:376-385`; `asegurar_repo` sin `crear`, `:128-141`). El tamaño ya lo mide
   `respaldo cuota` una vez al día y lo deja en el log de alertas como `RESPALDO_USO repo=<r> backend=r2 bytes=<n>`
   (`:353`): el tablero toma la última línea de ese repo (log actual y `.1`) y **no** corre `restic stats` cada hora.
6. **`ISLA_SMOKE_CMD` no puede ir en `env`:** `roles/islas/tasks/validar.yml:40` rechaza toda clave `ISLA_*` en
   `isla.env`. **Salida (contrato que este carril consume):** campo opcional de la isla
   `smoke: {cmd, servicio (app), compose ([docker-compose.endurecido.yml])}`. `desplegar-firma-canales` debería usar el
   mismo campo para exportar `ISLA_SMOKE_CMD` en el paso 3b; `desplegar-comando` lo agrega a `isla-v1`. Si la isla no
   lo declara, la salud es «sin dato». El `smoke.json` que deje firma-canales se lee aparte, como una fuente más.
7. **Campos nuevos de la isla que este carril lee** (brief, «Contratos»): `canal` (`estable` por omisión), `cliente`
   (nombre visible; por omisión el slug), `costo: {plan?, extras?: [{concepto, mensual}]}`. El plan comercial es
   `costo.plan`, si no `respaldo.plan`, si no `intermedio` (los mismos nombres que los planes de respaldo).
8. **Borde y solo VPN.** Patrón `solo_vpn` en `roles/islas/templates/isla.caddy.j2:8-18` (404 fuera de
   `islas_vpn_subred` y al propio servidor) y, para nombres que no son de una isla, `islas-sitios.caddy.j2:21-26`
   (con `vpn_acceso_activo`, solo `vpn_acceso_ips_admin`). Los bloques van en `/etc/islas/caddy/*.caddy` y los aplica
   `islas-caddy` (`roles/islas/files/islas-caddy`); `roles/islas/tasks/main.yml:217-229` **borra** todo bloque cuyo
   nombre no sea un slug o `zz-sitios`, así que `zz-tablero` tiene que entrar en esa lista. El borde ya monta
   `{{ borde_dir }}/conf` en `/etc/caddy/borde:ro` (`roles/borde/templates/compose.yml.j2:16`): publicar en
   `/srv/borde/conf/tablero` lo sirve `file_server` sin tocar el compose ni recrear `vps-ingress`.
9. **Alertas.** Biblioteca `roles/alertas/files/alertas.sh` (`alerta`, `valor`); las inmediatas se listan en
   `roles/alertas_envio/defaults/main.yml:14-29` (ahí entra `TABLERO_SALUD_FALLA`).
10. **Dónde va el código.** Un rol nuevo obligaría a tocar `playbooks/site.yml` y `tests/estructura.bats:97` (lista
    exacta de 20 roles, que otros carriles también podrían tocar). Va dentro del rol `islas` en un archivo de tareas
    propio (`tasks/tablero.yml`), incluido desde `main.yml`. Las tarifas van en un archivo nuevo
    `group_vars/contabo/tablero.yml` (Ansible carga todos los `.yml` de `group_vars/contabo/`, como `vpn.yml`): no
    choca con la migración de `islas_lista` que hace `desplegar-comando` en `vars.yml`.
11. **Entorno del Xeon (28-nov).** Los venv de pipx quedaron rotos al pasar el python del sistema a 3.14; otra sesión
    los reinstaló durante esta planificación y hoy `ansible-playbook` 2.21.6, `ansible-lint` 26.9.0 y `yamllint`
    1.38.0 responden. Si vuelven a fallar con `ModuleNotFoundError`, los bats corren con
    `PATH=/usr/bin:$PATH` (ansible-core 2.20 del sistema); ver Reglas.

Los tests de las tareas 1 a 5 se escribieron y se corrieron en rojo contra una copia del worktree (fallan porque los
archivos no existen) y en verde contra una implementación de referencia del arquitecto (no entregada): son coherentes
entre sí.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? **No.** Es un script de medición secuencial (leer, validar, escribir) más plantillas
de Ansible. Las fuentes de métricas son cinco funciones con entradas y salidas distintas (cgroup, runuser, du,
respaldo, archivos JSON); no hay tres variantes intercambiables de un mismo comportamiento que justifiquen Strategy
ni una jerarquía que justifique Template Method. Una función por fuente y un `jq` por fila basta.

## Contratos que expone este carril

- **Configuración** `/etc/islas/tablero.json` (root 0600), la escribe `templates/tablero.json.j2`:
  `{"version":1,"moneda","respaldo_max_horas","disco_cada_horas","tarifas":{"planes":{"basico","intermedio","premium"},"vps_mensual","vps_cpus","vps_memoria_gib","r2_gb_mensual"},"islas":[{"slug","uid","cliente","canal","plan","cpus","memoria_mib","respaldo":bool,"smoke":null|{"cmd","servicio","compose":[…]},"extras":[{"concepto","mensual"}]}]}`.
- **`islas-tablero medir`** (`/usr/local/sbin/islas-tablero`, root). Salidas: `0 TABLERO_OK islas=<n>` ·
  `1 TABLERO_FALLO etapa=<json|html|estado|publicar>` · `2` uso o configuración inválida (`error: …` por stderr, sin
  llamar a nada) · `3 TABLERO_EN_CURSO` (flock en `$TABLERO_ESTADO_DIR/lock`). stdout es solo esa línea; stderr
  vacío en una pasada normal.
- **`estado.json` v1** (en `/var/lib/islas-tablero/estado.json` y publicado): sobre
  `{"version":1,"generado_el":"<UTC Z>","moneda","tarifas_cargadas":bool,"islas":[…]}`; cada isla con exactamente
  `slug, cliente, canal, plan, version (null), estado (ok|atencion|sin_dato), cpu {nucleos|null, tope},
  memoria {usada_mib|null, tope_mib}, disco {usado_mib|null, total_mib|null, fuente tenant-disco|du|null},
  respaldo {activo, ultimo|null, horas|null, bytes|null}, salud {estado ok|falla|sin_dato, fallidos []},
  fuentes {vencimientos, restauracion, smoke} (null | {ok, detalle, medido_el} | {"ok":null,"detalle":"invalido","medido_el":null}),
  costo {plan, vps, r2|null, extras, total_mes, parcial}`.
- **Fuentes que lee** (de otros carriles): `/var/lib/hefesto-estado/<slug>/<fuente>.json`, `<fuente>` ∈
  `vencimientos, restauracion, smoke`, forma `{"fuente","slug","ok","detalle","medido_el"}`. Este carril crea
  `/var/lib/hefesto-estado` (root 0755); cada carril crea su subcarpeta.
- **Alertas:** `TABLERO_SALUD_FALLA isla=<slug> fallidos=<a,b>` (inmediata) al pasar a falla y
  `TABLERO_SALUD_OK isla=<slug>` (resumen) al volver; una por transición.
- **`scripts/hefesto-estado [--json] [--servidor <s>] [<cliente>]`:** 0 bien · 1 `TABLERO_INALCANZABLE` o
  `TABLERO_INVALIDO` · 2 uso · 3 `ISLA_DESCONOCIDA cliente=<c>`. Lee `https://<islas_tablero_dominio>/estado.json`
  (dominio de `group_vars/<s>/tablero.yml`), o `HEFESTO_ESTADO_ARCHIVO`.

## Tarea 1: `islas-tablero medir`: métricas por isla en `estado.json`

**Archivos (crear):** `roles/islas/files/islas-tablero` (0755, bash + jq), `tests/tablero-ayudante.bash`,
`tests/stubs/tablero-runuser`, `tests/stubs/tablero-respaldo`, `tests/stubs/tablero-tenant-disco`,
`tests/stubs/tablero-du` (0755), `tests/islas-tablero-medir.bats`.

**Contrato del script** (cabecera con uso y salidas como `isla-desplegar`; `set -uo pipefail`, `LC_ALL=C`, `umask 022`):

- Variables (los tests las cambian; en el servidor valen los valores por omisión):
  `TABLERO_CONF=/etc/islas/tablero.json`, `TABLERO_ESTADO_DIR=/var/lib/islas-tablero`,
  `TABLERO_PUBLICAR_DIR=/srv/borde/conf/tablero`, `TABLERO_FUENTES_DIR=/var/lib/hefesto-estado`,
  `TABLERO_CGROUP_RAIZ=/sys/fs/cgroup/user.slice`, `TABLERO_ISLAS_RAIZ=/srv/islas`, `TABLERO_AHORA` (epoch; por
  omisión `date +%s`), `RUNUSER_BIN=runuser`, `RESPALDO_BIN=/usr/local/sbin/respaldo`,
  `TENANT_DISCO_BIN=/usr/local/sbin/hefesto-tenant-disco`, `DU_BIN=du`, y las de `alertas.sh`
  (`ALERTAS_LIB=/usr/local/lib/alertas.sh`, que da `$ALERTAS_LOG`). Rutas validadas `^/[A-Za-z0-9_./-]+$`.
- Orden: uso (`medir` y nada más, si no 2) → configuración validada **entera** con un solo `jq -e` (si no, 2) →
  `mkdir -p` + `chmod 0700` de `TABLERO_ESTADO_DIR` → `flock -n` → medir → escribir.
- Validación de la configuración (regex exactas): `version == 1`; `moneda` `^[A-Z]{3}$`; `respaldo_max_horas` y
  `disco_cada_horas` números > 0; `tarifas.planes` con claves exactas `basico, intermedio, premium` y todo número de
  `tarifas` ≥ 0; slugs únicos; por isla `slug` `^[a-z][a-z0-9]{2,19}$`, `uid` entero 1000–65535, `cliente` string de
  1 a 80 sin `[[:cntrl:]]`, `canal` ∈ estable|adelantado, `plan` ∈ basico|intermedio|premium, `cpus` > 0,
  `memoria_mib` entero > 0, `respaldo` booleano, `smoke` null o `{cmd: ^[A-Za-z0-9][A-Za-z0-9 _:./=-]{0,199}$,
  servicio: ^[a-z0-9][a-z0-9_-]{0,62}$, compose: 1 a 5 de ^[A-Za-z0-9][A-Za-z0-9._-]{0,99}$}`, `extras` lista de
  `{concepto: string ≤ 60, mensual: número ≥ 0}`.
- **CPU:** `usage_usec` de `cpu.stat`; guarda `<epoch> <usage>` en `$ESTADO/cpu-<slug>`; `nucleos =
  round2(Δusage / (Δt·10⁶))`; null si no hay muestra previa, si el contador retrocede o si no hay slice (borra la
  muestra). **Memoria:** `memory.current / 1048576` (entero). Tope = `cpus` y `memoria_mib` de la configuración.
- **Versión:** exactamente `"$RUNUSER" -u "isla-$slug" -- head -c 200 -- "$TABLERO_ISLAS_RAIZ/$slug/.local/state/isla-desplegar/actual"`,
  primera línea, válida solo si cumple `^[A-Za-z0-9][A-Za-z0-9_.-]{0,127}$` y no es `latest`; si no, null.
- **Disco:** una sola llamada `timeout 60 "$TENANT_DISCO" cuotas` por pasada; si la isla está con `montado: true` →
  `{usado_mib, total_mib, fuente: "tenant-disco"}`. Si no: muestra en `$ESTADO/disco-<slug>` (`<epoch> <MiB>`) válida
  mientras `AHORA - epoch < disco_cada_horas·3600`; si venció, `nice -n 19 ionice -c 3 timeout 600 "$DU" -sxm -- /srv/islas/<slug>`
  (primer campo, `^[0-9]{1,12}$`) → `{usado_mib, total_mib: null, fuente: "du"}`; sin nada, todo null.
- **Respaldo** (solo si `respaldo: true`): `timeout 120 "$RESPALDO" estado "isla-$slug"`, primera línea contra
  `^repo=isla-<slug> ultimo=([^ ]{1,60}) horas=([0-9]{1,6})$` con `ultimo` ISO
  (`^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}(\.[0-9]{1,9})?(Z|[+-][0-9]{2}:[0-9]{2})$`); `bytes` =
  último `" RESPALDO_USO repo=isla-<slug> backend=r2 bytes=<n>"` (`grep -F`) de `"$ALERTAS_LOG.1"` y `"$ALERTAS_LOG"`,
  `^[0-9]{1,18}$`. Sin respaldo: `{"activo":false,"ultimo":null,"horas":null,"bytes":null}` y no llama a nada.
- **Fuentes:** por `vencimientos restauracion smoke`: archivo ausente → null; enlace, no regular, > 4096 bytes, más de
  un valor JSON, `fuente`/`slug` distintos, `ok` no booleano, `detalle` fuera de `^[\p{L}\p{N} _.,:;=/()+%-]{0,200}$`
  (regex de jq) o `medido_el` fuera de la ISO de arriba → `{"ok":null,"detalle":"invalido","medido_el":null}`.
  Nunca se copia nada del archivo salvo esos tres campos validados.
- En esta tarea `salud` = `{"estado":"sin_dato","fallidos":[]}`, `costo` = null y `estado` = `"sin_dato"` (la tarea
  2 los calcula); `tarifas_cargadas` = alguna de `planes.*`, `vps_mensual` o `r2_gb_mensual` > 0.
- **Escritura:** `estado.json` (compacto, una línea) en `$TABLERO_ESTADO_DIR` por temporal oculto `.<nombre>.$$` +
  `chmod 0644` + `mv -f`; sin restos. stderr limpio: comprobar que el archivo existe antes de `read < archivo` (una
  redirección fallida escribe en stderr aunque el comando lleve `2>/dev/null`).

**Tests** (completos, pegar tal cual):

`tests/tablero-ayudante.bash`
```bash
# Utilidades de los tests de islas-tablero (plan desplegar-tablero-costo). Se cargan con `load tablero-ayudante`
# DESPUÉS de `load ayudante`. Nada toca el servidor: cgroup, estado, publicación y fuentes viven en BATS_TEST_TMPDIR;
# runuser, respaldo, hefesto-tenant-disco y du son stubs (tests/stubs/tablero-*).

T="$RAIZ/roles/islas/files/islas-tablero"
S="$RAIZ/tests/stubs"
# 2026-11-28T12:00:00Z: el reloj del tablero en los tests (TABLERO_AHORA).
AHORA=1795867200

preparar_tablero() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log" STUB_DIR="$BATS_TEST_TMPDIR/stub"
  export TABLERO_CONF="$BATS_TEST_TMPDIR/tablero.json"
  export TABLERO_ESTADO_DIR="$BATS_TEST_TMPDIR/estado"
  export TABLERO_PUBLICAR_DIR="$BATS_TEST_TMPDIR/publicar"
  export TABLERO_FUENTES_DIR="$BATS_TEST_TMPDIR/hefesto-estado"
  export TABLERO_CGROUP_RAIZ="$BATS_TEST_TMPDIR/cgroup"
  export TABLERO_ISLAS_RAIZ=/srv/islas
  export TABLERO_AHORA=$AHORA
  export RUNUSER_BIN="$S/tablero-runuser" RESPALDO_BIN="$S/tablero-respaldo"
  export TENANT_DISCO_BIN="$S/tablero-tenant-disco" DU_BIN="$S/tablero-du"
  export LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log" ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado-alertas"
  export ALERTAS_LIB="$RAIZ/roles/alertas/files/alertas.sh" LOGGER_BIN=true
  mkdir -p "$STUB_DIR" "$TABLERO_PUBLICAR_DIR" "$TABLERO_FUENTES_DIR" "$TABLERO_CGROUP_RAIZ" "$ESTADO_ALERTAS"
  : > "$STUB_LOG"
  : > "$LOG_ALERTAS"
  conf_tablero
}

# conf_tablero [filtro jq]: escribe TABLERO_CONF (la forma que renderiza roles/islas/templates/tablero.json.j2) con dos
# islas: calify (respaldo, smoke, extras) y portal (sin respaldo ni smoke). El filtro jq opcional la modifica.
conf_tablero() {
  jq -n --argjson base '{
    "version": 1, "moneda": "CLP", "respaldo_max_horas": 26, "disco_cada_horas": 24,
    "tarifas": {"planes": {"basico": 10000, "intermedio": 20000, "premium": 40000},
                "vps_mensual": 60000, "vps_cpus": 12, "vps_memoria_gib": 48, "r2_gb_mensual": 15},
    "islas": [
      {"slug": "calify", "uid": 2110, "cliente": "Calify", "canal": "estable", "plan": "intermedio",
       "cpus": 5, "memoria_mib": 5120, "respaldo": true,
       "smoke": {"cmd": "php artisan smoke", "servicio": "app",
                 "compose": ["docker-compose.endurecido.yml", "cloudflared.compose.yml"]},
       "extras": [{"concepto": "dominio", "mensual": 1500}]},
      {"slug": "portal", "uid": 2101, "cliente": "Portal Hefesto", "canal": "adelantado", "plan": "premium",
       "cpus": 6, "memoria_mib": 10240, "respaldo": false, "smoke": null, "extras": []}
    ]}' '$base | '"${1:-.}" > "$TABLERO_CONF"
}

# cgroup <uid> <usage_usec> <memoria_bytes>: el slice user-<uid>.slice con cpu.stat y memory.current.
cgroup() {
  local d="$TABLERO_CGROUP_RAIZ/user-$1.slice"
  mkdir -p "$d"
  printf 'usage_usec %s\nuser_usec 1\nsystem_usec 1\n' "$2" > "$d/cpu.stat"
  printf '%s\n' "$3" > "$d/memory.current"
}

# fuente <slug> <fuente> <json>: un archivo de estado de otro timer en TABLERO_FUENTES_DIR/<slug>/<fuente>.json.
fuente() {
  mkdir -p "$TABLERO_FUENTES_DIR/$1"
  printf '%s\n' "$3" > "$TABLERO_FUENTES_DIR/$1/$2.json"
}

# isla <slug>: el objeto de esa isla en el estado.json que dejó la última medición.
isla() { jq -c --arg s "$1" '.islas[] | select(.slug == $s)' "$TABLERO_ESTADO_DIR/estado.json"; }

# medir [segundos después de AHORA]: corre islas-tablero medir con el reloj movido.
medir() { TABLERO_AHORA=$((AHORA + ${1:-0})) run "$T" medir; }
```

`tests/stubs/tablero-runuser`
```bash
#!/usr/bin/env bash
# Stub de runuser para tests/islas-tablero-*.bats. Registra "runuser <args>" en STUB_LOG. Solo acepta -u isla-<slug> --.
#   … head -c 200 -- <home>/.local/state/isla-desplegar/actual   imprime $STUB_DIR/version-<slug> (sale 1 si no está)
#   … docker compose … exec -T …                                  imprime $STUB_DIR/smoke-<slug>.jsonl y sale con el
#                                                                 número de $STUB_DIR/smoke-<slug>.rc (0 por omisión)
echo "runuser $*" >> "${STUB_LOG:?}"
[[ ${1:-} == -u && ${2:-} == isla-* && ${3:-} == -- ]] || exit 2
slug=${2#isla-}
case " $* " in
  *"/.local/state/isla-desplegar/actual "*)
    [[ -f $STUB_DIR/version-$slug ]] || exit 1
    cat -- "$STUB_DIR/version-$slug"
    ;;
  *" compose "*" exec -T "*)
    [[ ! -f $STUB_DIR/smoke-$slug.jsonl ]] || cat -- "$STUB_DIR/smoke-$slug.jsonl"
    exit "$(cat -- "$STUB_DIR/smoke-$slug.rc" 2> /dev/null || echo 0)"
    ;;
esac
exit 0
```

`tests/stubs/tablero-respaldo`
```bash
#!/usr/bin/env bash
# Stub de respaldo para tests/islas-tablero-*.bats. Registra "respaldo <args>" en STUB_LOG.
#   estado <repo>   imprime $STUB_DIR/respaldo-<repo> y sale 0; sin ese archivo, "repo=<repo> ultimo=- horas=-" y sale 1
echo "respaldo $*" >> "${STUB_LOG:?}"
[[ ${1:-} == estado && $# -eq 2 ]] || exit 2
if [[ -f $STUB_DIR/respaldo-$2 ]]; then
  cat -- "$STUB_DIR/respaldo-$2"
  exit 0
fi
echo "repo=$2 ultimo=- horas=-"
exit 1
```

`tests/stubs/tablero-tenant-disco`
```bash
#!/usr/bin/env bash
# Stub de hefesto-tenant-disco para tests/islas-tablero-*.bats. Registra "tenant-disco <args>" en STUB_LOG.
#   cuotas   imprime $STUB_DIR/cuotas.json o, sin él, {"ok":true,"tenants":[]}
echo "tenant-disco $*" >> "${STUB_LOG:?}"
[[ ${1:-} == cuotas && $# -eq 1 ]] || exit 2
if [[ -f $STUB_DIR/cuotas.json ]]; then
  cat -- "$STUB_DIR/cuotas.json"
else
  echo '{"ok":true,"tenants":[]}'
fi
```

`tests/stubs/tablero-du`
```bash
#!/usr/bin/env bash
# Stub de du para tests/islas-tablero-*.bats. Registra "du <args>" en STUB_LOG.
#   -sxm -- <ruta>   imprime "<MiB><TAB><ruta>" con los MiB de $STUB_DIR/du-<último componente de la ruta>; sin ese
#                    archivo sale 1 sin imprimir nada
echo "du $*" >> "${STUB_LOG:?}"
[[ ${1:-} == -sxm && ${2:-} == -- && $# -eq 3 ]] || exit 2
f="$STUB_DIR/du-${3##*/}"
[[ -f $f ]] || exit 1
printf '%s\t%s\n' "$(cat -- "$f")" "$3"
```

`tests/islas-tablero-medir.bats`
```bash
#!/usr/bin/env bats
# islas-tablero medir (plan desplegar-tablero-costo, tarea 1): una medición por isla de islas_lista (CPU y memoria del
# slice, disco, respaldo, versión, canal y las fuentes de los otros timers) en estado.json. Todo simulado: cgroup,
# estado y fuentes en BATS_TEST_TMPDIR; runuser, respaldo, hefesto-tenant-disco y du son stubs.
bats_require_minimum_version 1.5.0
load ayudante
load tablero-ayudante

setup() { preparar_tablero; }

@test "medir: estado.json con una fila por isla, en el orden de la configuración, y TABLERO_OK" {
  cgroup 2110 1000000000 536870912
  medir
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$output" = "TABLERO_OK islas=2" ]
  jq -e '.version == 1 and .generado_el == "2026-11-28T12:00:00Z" and .moneda == "CLP"' \
    "$TABLERO_ESTADO_DIR/estado.json"
  [ "$(jq -r '[.islas[].slug] | join(",")' "$TABLERO_ESTADO_DIR/estado.json")" = calify,portal ]
  isla calify | jq -e '.cliente == "Calify" and .canal == "estable" and .plan == "intermedio"'
  isla portal | jq -e '.cliente == "Portal Hefesto" and .canal == "adelantado" and .plan == "premium"'
}

@test "medir: cpu en núcleos promedio desde la medición anterior (la primera no tiene) y memoria del slice en MiB" {
  cgroup 2110 1000000000 536870912
  medir
  isla calify | jq -e '.cpu == {"nucleos": null, "tope": 5} and .memoria == {"usada_mib": 512, "tope_mib": 5120}'
  # Una hora después el slice consumió 1800 s de CPU: 0,5 núcleos de promedio.
  cgroup 2110 2800000000 1073741824
  medir 3600
  [ "$status" -eq 0 ]
  isla calify | jq -e '.cpu == {"nucleos": 0.5, "tope": 5} and .memoria.usada_mib == 1024'
  # Una isla sin slice (parada o sin sesión) no falla: sin dato.
  isla portal | jq -e '.cpu == {"nucleos": null, "tope": 6} and .memoria == {"usada_mib": null, "tope_mib": 10240}'
}

@test "medir: un contador que retrocede (reinicio del slice) no da CPU negativa: sin dato y vuelve a empezar" {
  cgroup 2110 5000000000 1
  medir
  cgroup 2110 1000 1
  medir 3600
  isla calify | jq -e '.cpu.nucleos == null'
  cgroup 2110 3600001000 1
  medir 7200
  isla calify | jq -e '.cpu.nucleos == 1'
}

@test "medir: versión desde isla-desplegar leída COMO la isla (runuser), nunca por root; fuera de forma no se publica" {
  printf 'v1.4.2\n' > "$STUB_DIR/version-calify"
  medir
  isla calify | jq -e '.version == "v1.4.2"'
  isla portal | jq -e '.version == null'
  grep -qxF 'runuser -u isla-calify -- head -c 200 -- /srv/islas/calify/.local/state/isla-desplegar/actual' "$STUB_LOG"
  printf 'v1;rm -rf /\n' > "$STUB_DIR/version-calify"
  medir 60
  isla calify | jq -e '.version == null'
  printf 'latest\n' > "$STUB_DIR/version-calify"
  medir 120
  isla calify | jq -e '.version == null'
}

@test "medir: disco por hefesto-tenant-disco si la isla tiene disco montado; si no, du de su raíz" {
  printf '%s\n' '{"ok":true,"tenants":[{"id":"portal","montado":true,"pct":20,"usado_mib":2048,"total_mib":10240},
    {"id":"calify","montado":false}]}' > "$STUB_DIR/cuotas.json"
  printf '1234\n' > "$STUB_DIR/du-calify"
  medir
  isla portal | jq -e '.disco == {"usado_mib": 2048, "total_mib": 10240, "fuente": "tenant-disco"}'
  isla calify | jq -e '.disco == {"usado_mib": 1234, "total_mib": null, "fuente": "du"}'
  grep -qxF 'du -sxm -- /srv/islas/calify' "$STUB_LOG"
  run ! grep -qF 'du -sxm -- /srv/islas/portal' "$STUB_LOG"
}

@test "medir: el du se guarda y no se repite antes de disco_cada_horas; sin du ni disco, sin dato" {
  printf '1234\n' > "$STUB_DIR/du-calify"
  medir
  printf '9999\n' > "$STUB_DIR/du-calify"
  medir 3600
  isla calify | jq -e '.disco.usado_mib == 1234'
  [ "$(grep -cF 'du -sxm -- /srv/islas/calify' "$STUB_LOG")" -eq 1 ]
  medir $((24 * 3600 + 1))
  isla calify | jq -e '.disco.usado_mib == 9999'
  isla portal | jq -e '.disco == {"usado_mib": null, "total_mib": null, "fuente": null}'
}

@test "medir: respaldo solo para las islas con respaldo; último snapshot de respaldo estado y bytes del último RESPALDO_USO" {
  printf 'repo=isla-calify ultimo=2026-11-28T05:00:00.123456789-03:00 horas=4\n' > "$STUB_DIR/respaldo-isla-calify"
  {
    echo '2026-11-26T03:10:00-03:00 RESPALDO_USO repo=isla-calify backend=r2 bytes=1000'
    echo '2026-11-27T03:10:00-03:00 RESPALDO_USO repo=isla-portal backend=r2 bytes=7'
    echo '2026-11-28T03:10:00-03:00 RESPALDO_USO repo=isla-calify backend=r2 bytes=2500000000'
  } > "$LOG_ALERTAS"
  medir
  isla calify | jq -e '.respaldo == {"activo": true, "ultimo": "2026-11-28T05:00:00.123456789-03:00", "horas": 4,
    "bytes": 2500000000}'
  isla portal | jq -e '.respaldo == {"activo": false, "ultimo": null, "horas": null, "bytes": null}'
  grep -qxF 'respaldo estado isla-calify' "$STUB_LOG"
  run ! grep -qF 'respaldo estado isla-portal' "$STUB_LOG"
}

@test "medir: un respaldo sin snapshot o con salida fuera de forma da null, no rompe la medición" {
  medir
  [ "$status" -eq 0 ]
  isla calify | jq -e '.respaldo == {"activo": true, "ultimo": null, "horas": null, "bytes": null}'
  printf 'repo=isla-calify ultimo=$(id) horas=x\n' > "$STUB_DIR/respaldo-isla-calify"
  medir 60
  [ "$status" -eq 0 ]
  isla calify | jq -e '.respaldo.ultimo == null and .respaldo.horas == null'
}

@test "fuentes: vencimientos, restauracion y smoke válidos pasan; ausentes son null" {
  fuente calify vencimientos '{"fuente":"vencimientos","slug":"calify","ok":true,"detalle":"dominio vence en 41 días","medido_el":"2026-11-28T06:00:00Z"}'
  fuente calify restauracion '{"fuente":"restauracion","slug":"calify","ok":false,"detalle":"conteos distintos","medido_el":"2026-11-23T04:00:00-03:00"}'
  medir
  isla calify | jq -e '.fuentes.vencimientos == {"ok": true, "detalle": "dominio vence en 41 días",
    "medido_el": "2026-11-28T06:00:00Z"}'
  isla calify | jq -e '.fuentes.restauracion.ok == false and .fuentes.smoke == null'
  isla portal | jq -e '.fuentes == {"vencimientos": null, "restauracion": null, "smoke": null}'
}

@test "fuentes: de otra isla, de otra fuente, enlaces, grandes o con detalle raro quedan inválidas sin copiar su contenido" {
  fuente calify vencimientos '{"fuente":"vencimientos","slug":"portal","ok":true,"detalle":"SECRETO-A","medido_el":"2026-11-28T06:00:00Z"}'
  fuente calify restauracion '{"fuente":"smoke","slug":"calify","ok":true,"detalle":"SECRETO-B","medido_el":"2026-11-28T06:00:00Z"}'
  fuente calify smoke '{"fuente":"smoke","slug":"calify","ok":true,"detalle":"<script>SECRETO-C</script>","medido_el":"2026-11-28T06:00:00Z"}'
  fuente portal vencimientos "{\"fuente\":\"vencimientos\",\"slug\":\"portal\",\"ok\":true,\"detalle\":\"$(printf 'x%.0s' {1..5000})\",\"medido_el\":\"2026-11-28T06:00:00Z\"}"
  printf 'SECRETO-D\n' > "$BATS_TEST_TMPDIR/ajeno"
  mkdir -p "$TABLERO_FUENTES_DIR/portal"
  ln -s "$BATS_TEST_TMPDIR/ajeno" "$TABLERO_FUENTES_DIR/portal/smoke.json"
  medir
  [ "$status" -eq 0 ]
  local invalida='{"ok": null, "detalle": "invalido", "medido_el": null}'
  isla calify | jq -e --argjson i "$invalida" '.fuentes == {"vencimientos": $i, "restauracion": $i, "smoke": $i}'
  isla portal | jq -e --argjson i "$invalida" '.fuentes.vencimientos == $i and .fuentes.smoke == $i'
  run ! grep -qE 'SECRETO|xxxxxxxxxx' "$TABLERO_ESTADO_DIR/estado.json"
}

@test "contrato: cada isla trae exactamente las claves del sobre v1 y nada más" {
  medir
  [ "$(jq -r '.islas[0] | keys | join(",")' "$TABLERO_ESTADO_DIR/estado.json")" = \
    "canal,cliente,costo,cpu,disco,estado,fuentes,memoria,plan,respaldo,salud,slug,version" ]
  [ "$(jq -r 'keys | join(",")' "$TABLERO_ESTADO_DIR/estado.json")" = \
    "generado_el,islas,moneda,tarifas_cargadas,version" ]
}

@test "uso y configuración: otro subcomando, argumentos de más o configuración fuera de forma salen 2 sin medir nada" {
  run "$T"
  [ "$status" -eq 2 ]
  run "$T" publicar
  [ "$status" -eq 2 ]
  run "$T" medir extra
  [ "$status" -eq 2 ]
  local f
  for f in '.islas[0].slug = "Calify"' '.islas[0].slug = "a;b"' '.islas[0].uid = "2110; id"' \
    '.islas[0].canal = "beta"' '.islas[0].plan = "oro"' '.islas[0].smoke.cmd = "php artisan smoke; id"' \
    '.islas[0].smoke.cmd = "$(id)"' '.islas[0].smoke.servicio = "app x"' '.islas[0].smoke.compose = ["../x.yml"]' \
    '.islas[0].extras = [{"concepto": "x", "mensual": -1}]' '.tarifas.vps_mensual = -5' '.version = 2' \
    '.islas[0].memoria_mib = "5G"'; do
    conf_tablero "$f"
    run "$T" medir
    [ "$status" -eq 2 ] || { echo "pasó: $f"; false; }
  done
  rm -f "$TABLERO_CONF"
  run "$T" medir
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
  [ ! -e "$TABLERO_ESTADO_DIR/estado.json" ]
}

@test "dos mediciones a la vez: la segunda sale 3 TABLERO_EN_CURSO sin tocar nada" {
  mkdir -p "$TABLERO_ESTADO_DIR"
  exec 8>> "$TABLERO_ESTADO_DIR/lock"
  flock 8
  run "$T" medir
  exec 8>&-
  [ "$status" -eq 3 ]
  [ "$output" = TABLERO_EN_CURSO ]
  [ ! -s "$STUB_LOG" ]
}

@test "estado.json se reemplaza de una vez (sin temporales) y es de root 0644 con su directorio 0700" {
  medir
  [ -z "$(find "$TABLERO_ESTADO_DIR" -name '*.tmp*')" ]
  [ "$(stat -c %a "$TABLERO_ESTADO_DIR")" = 700 ]
  [ "$(stat -c %a "$TABLERO_ESTADO_DIR/estado.json")" = 644 ]
}
```

**Verificación** (desde la raíz del worktree):
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 1 --rojo 'bats tests/islas-tablero-medir.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 1 'bats tests/islas-tablero-medir.bats && shellcheck roles/islas/files/islas-tablero tests/stubs/tablero-* roles/alertas/files/alertas.sh'
```
Esperado: rojo antes del script (`islas-tablero: No existe el archivo`); después `1..14`, todos `ok`, y shellcheck
sin salida.

**Aceptación:** los 14 tests en verde; root nunca abre archivos bajo `/srv/islas/<slug>` (solo `runuser` y `du`);
nada de lo que no pasa la validación llega al JSON; stdout de una pasada = `TABLERO_OK islas=<n>`.

## Tarea 2: salud por smoke, alertas, costo estimado y estado global

**Archivos:** modificar `roles/islas/files/islas-tablero`; crear `tests/islas-tablero-salud.bats`.

- **Smoke** (si `smoke` no es null), argv exacto, stdin `/dev/null`, stderr descartado, salida truncada a 64 KiB:
  ```
  "$RUNUSER" -u isla-<slug> -- env -i HOME=/srv/islas/<slug> XDG_RUNTIME_DIR=/run/user/<uid> \
    DOCKER_HOST=unix:///run/user/<uid>/docker.sock PATH=/usr/local/bin:/usr/bin:/bin timeout 120 docker compose \
    --project-directory /srv/islas/<slug>/repo --env-file /srv/islas/<slug>/config/app.env \
    -f <compose[0]> [-f <compose[1]>…] exec -T <servicio> <palabras de cmd>
  ```
  `cmd` se parte en palabras con `read -r -a` (nunca `eval` ni `sh -c`). Código de salida real del runuser (no el del
  `head`): `salida=$(… | head -c 65536; exit "${PIPESTATUS[0]}")`.
- **Líneas válidas:** cada línea que `fromjson?` da como objeto con `chequeo` `^[a-z0-9_.-]{1,40}$` y `ok`
  booleano; solo se guardan `chequeo` y `ok` (cualquier otro campo se descarta: nada de datos de negocio). Reglas, en
  orden: rc 124 → `falla ["tiempo_agotado"]`; algún `ok:false` → `falla` con esos nombres (máx. 10, en orden); rc ≠ 0
  → `falla ["salida"]`; ninguna línea válida → `falla ["salida_invalida"]`; si no `{"estado":"ok","fallidos":[]}`.
- **Alertas:** estado anterior en `$ESTADO/salud-<slug>`; `alerta TABLERO_SALUD_FALLA "isla=$(valor "$slug")"
  "fallidos=$(valor "a,b")"` al pasar a falla desde cualquier otro estado; `alerta TABLERO_SALUD_OK "isla=…"` al pasar
  de falla a ok; `sin_dato` nunca alerta.
- **Costo** (en jq, `def r2: (. * 100 | round) / 100;`, todas las tarifas desde `.tarifas` de la configuración):
  ```
  plan   = r2(tarifas.planes[isla.plan])
  vps    = r2(vps_mensual × ((vps_cpus > 0 ? cpus / vps_cpus : 0) + (vps_memoria_gib > 0 ? (memoria_mib/1024) / vps_memoria_gib : 0)) / 2)
  r2     = isla.respaldo ? (bytes == null ? null : r2(r2_gb_mensual × bytes / 10^9)) : 0
  extras = r2(suma de extras[].mensual)
  total_mes = r2(plan + vps + (r2 // 0) + extras);  parcial = (r2 == null)
  ```
- **Estado global:** `atencion` si salud = falla, o alguna fuente no null con `ok != true`, o respaldo activo con
  `horas` null o > `respaldo_max_horas`, o `usada_mib·100 ≥ tope_mib·90`, o disco con total y
  `usado·100 ≥ total·90`; si no, `ok` cuando salud = ok; si no, `sin_dato`.
- Ningún literal de tarifa en el script (el test lo comprueba con `grep`).

`tests/islas-tablero-salud.bats`
```bash
#!/usr/bin/env bats
# islas-tablero (plan desplegar-tablero-costo, tarea 2): salud por el smoke de la isla (corrido COMO la isla contra su
# dockerd rootless), alerta cuando deja de pasar, costo estimado con las tarifas de la configuración y estado global.
bats_require_minimum_version 1.5.0
load ayudante
load tablero-ayudante

setup() { preparar_tablero; }

smoke() { printf '%s\n' "${@:2}" > "$STUB_DIR/smoke-$1.jsonl"; }
smoke_rc() { printf '%s\n' "$2" > "$STUB_DIR/smoke-$1.rc"; }
alertas_de() { grep -E " $1( |$)" "$LOG_ALERTAS" | cut -d' ' -f2- || true; }

@test "salud: el smoke corre como la isla, con env -i, su dockerd rootless y su compose, y todo ok da ok" {
  smoke calify '{"chequeo":"rutas","ok":true,"ms":12}' '{"chequeo":"cola","ok":true,"ms":3}'
  medir
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  isla calify | jq -e '.salud == {"estado": "ok", "fallidos": []}'
  local esperado="runuser -u isla-calify -- env -i HOME=/srv/islas/calify XDG_RUNTIME_DIR=/run/user/2110"
  esperado+=" DOCKER_HOST=unix:///run/user/2110/docker.sock PATH=/usr/local/bin:/usr/bin:/bin timeout 120 docker compose"
  esperado+=" --project-directory /srv/islas/calify/repo --env-file /srv/islas/calify/config/app.env"
  esperado+=" -f docker-compose.endurecido.yml -f cloudflared.compose.yml exec -T app php artisan smoke"
  grep -qxF "$esperado" "$STUB_LOG"
}

@test "salud: sin smoke declarado no se corre nada y queda sin dato" {
  medir
  isla portal | jq -e '.salud == {"estado": "sin_dato", "fallidos": []}'
  run ! grep -qE 'runuser -u isla-portal .* exec ' "$STUB_LOG"
}

@test "salud: un chequeo en falso o salida distinta de 0 da falla con los nombres de los chequeos que fallaron" {
  smoke calify '{"chequeo":"rutas","ok":true,"ms":12}' '{"chequeo":"cola","ok":false,"ms":3}' \
    '{"chequeo":"base","ok":false,"ms":9}'
  smoke_rc calify 1
  medir
  isla calify | jq -e '.salud == {"estado": "falla", "fallidos": ["cola", "base"]}'
  smoke calify '{"chequeo":"rutas","ok":true,"ms":12}'
  smoke_rc calify 1
  medir 3600
  isla calify | jq -e '.salud == {"estado": "falla", "fallidos": ["salida"]}'
}

@test "salud: tiempo agotado, salida sin líneas válidas o con nombres raros no inventan chequeos" {
  smoke_rc calify 124
  medir
  isla calify | jq -e '.salud == {"estado": "falla", "fallidos": ["tiempo_agotado"]}'
  smoke calify 'Warning: algo' '{"chequeo":"Rutas Públicas;id","ok":false,"ms":1}' '[1,2]' '{"chequeo":"cola","ok":"no"}'
  smoke_rc calify 0
  medir 3600
  isla calify | jq -e '.salud == {"estado": "falla", "fallidos": ["salida_invalida"]}'
}

@test "salud: nada de datos de negocio: campos extra del smoke no llegan al estado" {
  smoke calify '{"chequeo":"base","ok":true,"ms":4,"detalle":"RUT 12.345.678-9 Juana Pérez","filas":1532}'
  medir
  isla calify | jq -e '.salud.estado == "ok"'
  run ! grep -qE 'RUT|Juana|1532' "$TABLERO_ESTADO_DIR/estado.json"
}

@test "alertas: TABLERO_SALUD_FALLA una vez al pasar a falla y TABLERO_SALUD_OK al volver" {
  smoke calify '{"chequeo":"cola","ok":false,"ms":3}'
  smoke_rc calify 1
  medir
  medir 3600
  [ "$(alertas_de TABLERO_SALUD_FALLA)" = "TABLERO_SALUD_FALLA isla=calify fallidos=cola" ]
  smoke calify '{"chequeo":"cola","ok":true,"ms":3}'
  smoke_rc calify 0
  medir 7200
  [ "$(alertas_de TABLERO_SALUD_OK)" = "TABLERO_SALUD_OK isla=calify" ]
  [ "$(alertas_de TABLERO_SALUD_FALLA | wc -l)" -eq 1 ]
  # Una isla sin smoke nunca alerta.
  run ! grep -q 'isla=portal' "$LOG_ALERTAS"
}

@test "costo: plan + parte del VPS por cpu y memoria + R2 por GB + extras, con dos decimales" {
  printf 'repo=isla-calify ultimo=2026-11-28T05:00:00-03:00 horas=4\n' > "$STUB_DIR/respaldo-isla-calify"
  echo '2026-11-28T03:10:00-03:00 RESPALDO_USO repo=isla-calify backend=r2 bytes=2500000000' > "$LOG_ALERTAS"
  medir
  jq -e '.tarifas_cargadas == true' "$TABLERO_ESTADO_DIR/estado.json"
  # VPS: 60000 × (5/12 + 5/48) / 2 = 15625. R2: 15 × 2,5 GB = 37,5. Plan intermedio 20000. Extras 1500.
  isla calify | jq -e '.costo == {"plan": 20000, "vps": 15625, "r2": 37.5, "extras": 1500, "total_mes": 37162.5,
    "parcial": false}'
  # Sin respaldo: R2 = 0. VPS: 60000 × (6/12 + 10/48) / 2 = 21250. Plan premium 40000.
  isla portal | jq -e '.costo == {"plan": 40000, "vps": 21250, "r2": 0, "extras": 0, "total_mes": 61250,
    "parcial": false}'
}

@test "costo: con respaldo y sin bytes medidos, R2 null y total parcial; tarifas en cero = tarifas_cargadas false" {
  medir
  isla calify | jq -e '.costo == {"plan": 20000, "vps": 15625, "r2": null, "extras": 1500, "total_mes": 37125,
    "parcial": true}'
  conf_tablero '.tarifas = {"planes": {"basico": 0, "intermedio": 0, "premium": 0}, "vps_mensual": 0, "vps_cpus": 0,
    "vps_memoria_gib": 0, "r2_gb_mensual": 0}'
  medir 60
  [ "$status" -eq 0 ]
  jq -e '.tarifas_cargadas == false' "$TABLERO_ESTADO_DIR/estado.json"
  isla portal | jq -e '.costo.total_mes == 0 and .costo.vps == 0'
}

@test "costo: las tarifas salen de la configuración, nunca del script" {
  run grep -nE '(60000|20000|40000|15625)' "$T"
  [ "$status" -eq 1 ]
}

@test "estado: ok con smoke en verde; atención por falla, fuente en falso o inválida, respaldo viejo o memoria al 90 %" {
  smoke calify '{"chequeo":"rutas","ok":true,"ms":1}'
  printf 'repo=isla-calify ultimo=2026-11-28T05:00:00-03:00 horas=4\n' > "$STUB_DIR/respaldo-isla-calify"
  cgroup 2110 1 104857600
  medir
  isla calify | jq -e '.estado == "ok"'
  isla portal | jq -e '.estado == "sin_dato"'
  printf 'repo=isla-calify ultimo=2026-11-26T05:00:00-03:00 horas=52\n' > "$STUB_DIR/respaldo-isla-calify"
  medir 60
  isla calify | jq -e '.estado == "atencion"'
  printf 'repo=isla-calify ultimo=2026-11-28T05:00:00-03:00 horas=4\n' > "$STUB_DIR/respaldo-isla-calify"
  cgroup 2110 1 $((4608 * 1048576))
  medir 120
  isla calify | jq -e '.estado == "atencion"'
  cgroup 2110 1 104857600
  fuente calify restauracion '{"fuente":"restauracion","slug":"calify","ok":false,"detalle":"conteos","medido_el":"2026-11-23T04:00:00Z"}'
  medir 180
  isla calify | jq -e '.estado == "atencion"'
  rm "$TABLERO_FUENTES_DIR/calify/restauracion.json"
  fuente portal smoke 'no es json'
  medir 240
  isla calify | jq -e '.estado == "ok"'
  isla portal | jq -e '.estado == "atencion"'
}
```

**Verificación:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 2 --rojo 'bats tests/islas-tablero-salud.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 2 'bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats && shellcheck roles/islas/files/islas-tablero roles/alertas/files/alertas.sh'
```
Esperado: rojo por las aserciones de salud/costo (la tarea 1 deja sin_dato y null); después `1..24` todos `ok`.

**Aceptación:** 24 tests en verde; el smoke solo corre como la isla y con `env -i`; ningún campo del smoke salvo
`chequeo`/`ok` llega al estado; costo exacto a dos decimales.

## Tarea 3: publicar `index.html` + `estado.json` (WCAG 2.2 AA, claro y oscuro)

**Archivos:** modificar `roles/islas/files/islas-tablero`; crear `roles/islas/files/tablero.css` y
`tests/islas-tablero-html.bats`.

- Tras `estado.json` local, escribir en `TABLERO_PUBLICAR_DIR` (`mkdir -p`) `estado.json` (idéntico al local) e
  `index.html`, ambos 0644, por temporal oculto + `mv -f`. El script **no** escribe `tablero.css` (lo copia el rol).
- HTML generado con `jq -r` y `@html` en **todo** valor (cliente, detalle, versión, fechas…). Sin `<script>`, sin
  `style=`, sin atributos `on*` (la CSP del borde es `default-src 'none'; style-src 'self'`). Estructura:
  `<!doctype html>`, `<html lang="es">`, `<meta charset="utf-8">`,
  `<meta name="viewport" content="width=device-width, initial-scale=1">`, `<title>Tablero de islas</title>`,
  `<link rel="stylesheet" href="tablero.css">`, `<main>`, `<h1>`, un párrafo «Generado el
  `<time datetime="<generado_el>">…</time>`. Solo métricas de operación, sin datos de negocio.
  `<a href="estado.json">Estado en JSON</a>`», y
  `<div class="tabla" role="region" aria-labelledby="titulo-tabla" tabindex="0"><table><caption id="titulo-tabla">…</caption>`.
  Columnas (`<th scope="col">`): Cliente, Estado, Versión y canal, Salud (smoke), CPU (núcleos), Memoria (MiB),
  Disco (MiB), Último respaldo, Restauración, Vencimientos, Smoke de despliegue, Costo mensual. Cada fila empieza con
  `<th scope="row">cliente</th>`.
- Celda de estado exacta: `<td class="estado estado-ok"><span aria-hidden="true">✓</span> Correcto</td>`,
  `estado-atencion` con `!` y `Atención`, `estado-sin_dato` con `–` y `Sin dato`. Valor null = «sin dato»; versión y
  canal como `<versión|sin dato> · <canal>`; costo `<total_mes> <moneda>` (+ « (parcial)»), «sin tarifas» si
  `tarifas_cargadas` es false; fuentes `ok · <detalle>`, `falla · <detalle>`, `inválida` o `sin dato`.
- `tablero.css` (pegar tal cual; los tokens están medidos por el test de contraste):

```css
/* Tablero de las islas (rol islas de infra-contabo). Sin recursos externos: lo sirve el borde solo por VPN con
   CSP default-src 'none'; style-src 'self'. Contraste medido en tests/islas-tablero-html.bats (4.5:1 texto, 3:1 UI). */
:root {
  color-scheme: light dark;
  --fondo: #ffffff;
  --fondo-cabecera: #eef1f4;
  --texto: #1b1f24;
  --ok: #0a6b2e;
  --falla: #a3121a;
  --sin-dato: #4b5563;
  --borde: #6b7280;
  --foco: #1d4ed8;
}

@media (prefers-color-scheme: dark) {
  :root {
    --fondo: #111418;
    --fondo-cabecera: #1c2128;
    --texto: #e8eaed;
    --ok: #6ee38f;
    --falla: #ff8f8a;
    --sin-dato: #b6bdc6;
    --borde: #8a939e;
    --foco: #8ab4ff;
  }
}

*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 1rem;
  background: var(--fondo);
  color: var(--texto);
  font: 1rem/1.5 system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
}

h1 {
  font-size: 1.5rem;
  margin: 0 0 0.5rem;
}

a {
  color: var(--foco);
}

:focus-visible {
  outline: 3px solid var(--foco);
  outline-offset: 2px;
}

.tabla {
  max-width: 100%;
  overflow-x: auto;
  border: 1px solid var(--borde);
}

table {
  border-collapse: collapse;
  width: 100%;
  min-width: 60rem;
  font-variant-numeric: tabular-nums;
}

caption {
  text-align: start;
  font-weight: 600;
  padding: 0.5rem;
}

th,
td {
  border: 1px solid var(--borde);
  padding: 0.5rem 0.75rem;
  text-align: start;
  vertical-align: top;
}

thead th {
  background: var(--fondo-cabecera);
}

tbody th {
  font-weight: 600;
}

.estado {
  font-weight: 600;
  white-space: nowrap;
}

.estado-ok {
  color: var(--ok);
}

.estado-atencion {
  color: var(--falla);
}

.estado-sin_dato {
  color: var(--sin-dato);
}

@media (prefers-reduced-motion: reduce) {
  * {
    animation: none !important;
    transition: none !important;
    scroll-behavior: auto !important;
  }
}
```

`tests/islas-tablero-html.bats`
```bash
#!/usr/bin/env bats
# islas-tablero (plan desplegar-tablero-costo, tarea 3): publica index.html + estado.json en TABLERO_PUBLICAR_DIR (lo
# sirve el borde solo por VPN). WCAG 2.2 AA: tabla con th y scope, estado con texto y no solo color, contraste 4.5:1
# de texto y 3:1 de UI en claro y oscuro (tablero.css), foco visible. Sin JavaScript ni estilos en línea (CSP).
bats_require_minimum_version 1.5.0
load ayudante
load tablero-ayudante

CSS="$RAIZ/roles/islas/files/tablero.css"

setup() { preparar_tablero; }

html() { cat "$TABLERO_PUBLICAR_DIR/index.html"; }

@test "publicar: index.html y estado.json en el directorio publicado, sin temporales, 0644, el JSON igual al local" {
  medir
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ -s "$TABLERO_PUBLICAR_DIR/index.html" ]
  cmp "$TABLERO_PUBLICAR_DIR/estado.json" "$TABLERO_ESTADO_DIR/estado.json"
  [ "$(stat -c %a "$TABLERO_PUBLICAR_DIR/index.html")" = 644 ]
  [ "$(stat -c %a "$TABLERO_PUBLICAR_DIR/estado.json")" = 644 ]
  [ -z "$(find "$TABLERO_PUBLICAR_DIR" -name '.*' -o -name '*.tmp*')" ]
}

@test "html: documento en español, viewport, título, hoja de estilos propia y nada de script ni estilos en línea" {
  medir
  run html
  [[ "$output" == '<!doctype html>'* ]]
  [[ "$output" == *'<html lang="es">'* ]]
  [[ "$output" == *'<meta charset="utf-8">'* ]]
  [[ "$output" == *'<meta name="viewport" content="width=device-width, initial-scale=1">'* ]]
  [[ "$output" == *'<title>Tablero de islas</title>'* ]]
  [[ "$output" == *'<link rel="stylesheet" href="tablero.css">'* ]]
  [[ "$output" == *'<a href="estado.json">'* ]]
  run ! grep -qiE '<script|style=|[[:space:]]on[a-z]+=|javascript:' "$TABLERO_PUBLICAR_DIR/index.html"
}

@test "html: una tabla con caption, encabezados de columna con scope=col y una fila por cliente con th scope=row" {
  medir
  run python3 -I - "$TABLERO_PUBLICAR_DIR/index.html" <<'PY'
import sys
from html.parser import HTMLParser
class P(HTMLParser):
    def __init__(self):
        super().__init__()
        self.pila, self.tablas, self.caption, self.th_col, self.th_fila, self.filas = [], 0, "", [], [], 0
        self.region = False
    def handle_starttag(self, tag, attrs):
        a = dict(attrs)
        self.pila.append(tag)
        if tag == "table": self.tablas += 1
        if tag == "div" and a.get("role") == "region" and a.get("tabindex") == "0" and a.get("aria-labelledby"):
            self.region = True
        if tag == "th":
            if "thead" in self.pila: self.th_col.append(a.get("scope"))
            elif "tbody" in self.pila: self.th_fila.append(a.get("scope"))
        if tag == "tr" and "tbody" in self.pila: self.filas += 1
    def handle_endtag(self, tag):
        while self.pila and self.pila.pop() != tag: pass
    def handle_data(self, d):
        if self.pila and self.pila[-1] == "caption": self.caption += d
p = P(); p.feed(open(sys.argv[1], encoding="utf-8").read())
assert p.tablas == 1, p.tablas
assert p.caption.strip(), "sin caption"
assert len(p.th_col) >= 8 and set(p.th_col) == {"col"}, p.th_col
assert p.th_fila == ["row", "row"], p.th_fila
assert p.filas == 2, p.filas
assert p.region, "la tabla no está en una región con tabindex=0 y aria-labelledby (desplazamiento por teclado)"
print("ok")
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "html: el estado de cada isla lleva texto (Correcto, Atención, Sin dato), no solo color" {
  printf '%s\n' '{"chequeo":"rutas","ok":true,"ms":1}' > "$STUB_DIR/smoke-calify.jsonl"
  printf 'repo=isla-calify ultimo=2026-11-28T05:00:00-03:00 horas=4\n' > "$STUB_DIR/respaldo-isla-calify"
  fuente portal restauracion '{"fuente":"restauracion","slug":"portal","ok":false,"detalle":"conteos","medido_el":"2026-11-23T04:00:00Z"}'
  medir
  grep -qE '<td class="estado estado-ok"><span aria-hidden="true">[^<]+</span> Correcto</td>' \
    "$TABLERO_PUBLICAR_DIR/index.html"
  grep -qE '<td class="estado estado-atencion"><span aria-hidden="true">[^<]+</span> Atención</td>' \
    "$TABLERO_PUBLICAR_DIR/index.html"
  conf_tablero '.islas[0].smoke = null | .islas = [.islas[0]]'
  medir 60
  grep -qE '<td class="estado estado-sin_dato"><span aria-hidden="true">[^<]+</span> Sin dato</td>' \
    "$TABLERO_PUBLICAR_DIR/index.html"
}

@test "html: todo valor sale escapado (un cliente con marcado no inyecta nada)" {
  conf_tablero '.islas[0].cliente = "<script>alert(1)</script> & \"x\""'
  medir
  [ "$status" -eq 0 ]
  grep -qF '&lt;script&gt;alert(1)&lt;/script&gt; &amp; &quot;x&quot;' "$TABLERO_PUBLICAR_DIR/index.html"
  run ! grep -qF '<script>' "$TABLERO_PUBLICAR_DIR/index.html"
}

@test "html: sin dato se escribe «sin dato», versión y canal juntos, costo con su moneda y fecha de generación" {
  printf 'v1.4.2\n' > "$STUB_DIR/version-calify"
  medir
  grep -qF 'v1.4.2 · estable' "$TABLERO_PUBLICAR_DIR/index.html"
  grep -qF 'sin dato · adelantado' "$TABLERO_PUBLICAR_DIR/index.html"
  grep -qF 'CLP' "$TABLERO_PUBLICAR_DIR/index.html"
  grep -qF '<time datetime="2026-11-28T12:00:00Z">' "$TABLERO_PUBLICAR_DIR/index.html"
}

@test "css: contraste 4.5:1 de texto y estados y 3:1 de bordes y foco, en claro y en oscuro" {
  run python3 -I - "$CSS" <<'PY'
import re, sys
css = open(sys.argv[1], encoding="utf-8").read()
def tokens(bloque):
    return dict(re.findall(r"--([a-z-]+):\s*(#[0-9a-fA-F]{6})\s*;", bloque))
claro = tokens(re.search(r":root\s*\{([^}]*)\}", css).group(1))
m = re.search(r"@media\s*\(prefers-color-scheme:\s*dark\)\s*\{\s*:root\s*\{([^}]*)\}", css)
assert m, "falta el modo oscuro (prefers-color-scheme: dark)"
oscuro = tokens(m.group(1))
def lum(h):
    c = [int(h[i:i + 2], 16) / 255 for i in (1, 3, 5)]
    c = [x / 12.92 if x <= 0.04045 else ((x + 0.055) / 1.055) ** 2.4 for x in c]
    return 0.2126 * c[0] + 0.7152 * c[1] + 0.0722 * c[2]
def contraste(a, b):
    x, y = sorted((lum(a), lum(b)), reverse=True)
    return (x + 0.05) / (y + 0.05)
malos = []
for nombre, t in (("claro", claro), ("oscuro", oscuro)):
    for fondo in ("fondo", "fondo-cabecera"):
        for k, minimo in (("texto", 4.5), ("ok", 4.5), ("falla", 4.5), ("sin-dato", 4.5), ("borde", 3), ("foco", 3)):
            r = contraste(t[k], t[fondo])
            if r < minimo:
                malos.append(f"{nombre}: --{k} sobre --{fondo} = {r:.2f} < {minimo}")
print("\n".join(malos) or "ok")
sys.exit(1 if malos else 0)
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "css: foco visible, movimiento reducido, sin recursos externos y la tabla se desplaza en móvil sin romper la página" {
  tr -d '\n' < "$CSS" | grep -qE ':focus-visible[^{]*\{[^}]*outline:[^}]*var\(--foco\)'
  grep -qF '@media (prefers-reduced-motion: reduce)' "$CSS"
  grep -qE 'overflow-x:\s*auto' "$CSS"
  run ! grep -qE 'url\(|@import|https?://' "$CSS"
}
```

**Verificación:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 3 --rojo 'bats tests/islas-tablero-html.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 3 'bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats tests/islas-tablero-html.bats'
```
Esperado: `1..32` todos `ok`.

**Aceptación:** tabla con `caption`, `th scope="col"` y `th scope="row"`; estado con texto además del color;
contraste ≥ 4.5:1 (texto y estados) y ≥ 3:1 (borde y foco) en claro y oscuro; todo escapado.

## Tarea 4: rol `islas`: configuración, validación, timer, Caddy solo VPN y alerta inmediata

**Archivos:**
- crear `roles/islas/tasks/tablero.yml`, `roles/islas/tasks/tablero-validar.yml`,
  `roles/islas/templates/tablero.json.j2`, `roles/islas/templates/tablero.caddy.j2`,
  `roles/islas/templates/islas-tablero.service.j2`, `roles/islas/templates/islas-tablero.timer.j2`,
  `group_vars/contabo/tablero.yml`, `tests/islas-tablero-rol.bats`;
- modificar `roles/islas/defaults/main.yml` (al final), `roles/islas/tasks/main.yml` (dos cambios),
  `roles/alertas_envio/defaults/main.yml` (una línea), `tests/alertas-envio.bats` (línea 456), `Makefile`
  (`SCRIPTS_SH`), `README.md` (sección corta).

**Defaults** (agregar al final de `roles/islas/defaults/main.yml`, con comentario de una línea cada uno):
```yaml
islas_tablero_activo: false
islas_tablero_dominio: ""
islas_tablero_moneda: CLP
islas_tablero_tarifas:
  planes: {basico: 0, intermedio: 0, premium: 0}
  vps_mensual: 0
  vps_cpus: 0
  vps_memoria_gib: 0
  r2_gb_mensual: 0
islas_tablero_calendario: "*:17"
islas_tablero_respaldo_max_horas: 26
islas_tablero_disco_cada_horas: 24
islas_tablero_publicar_dir: /srv/borde/conf/tablero
islas_tablero_raiz_borde: /etc/caddy/borde/tablero
```

**`group_vars/contabo/tablero.yml`** (pegar tal cual; las tarifas las fija César, quedan en cero y el tablero dice
«tarifas sin cargar»):
```yaml
# Tablero y costo por cliente (rol islas, tablero.yml; plan desplegar-tablero-costo, spec §4.6). Encenderlo es decisión
# del dueño: islas_tablero_activo: true y luego make check TAGS=islas VIA=vpn antes de make apply.
islas_tablero_activo: false
# Nombre SOLO VPN del tablero (registro DNS gris hacia la IP pública, como n8n): el borde responde 404 fuera de la VPN.
islas_tablero_dominio: tablero.hefesto-studio.cl
islas_tablero_moneda: CLP
# Tarifa interna por plan (decisión de César, 2026-11-28): la factura real del VPS y de R2 se incorpora después.
# Montos mensuales en islas_tablero_moneda. CAMBIAR los ceros por las tarifas que fije el dueño.
islas_tablero_tarifas:
  planes: {basico: 0, intermedio: 0, premium: 0}   # cargo fijo mensual de cada plan
  vps_mensual: 0                                    # costo interno del VPS completo
  vps_cpus: 0                                       # CPUs y GiB del VPS: denominadores de la parte proporcional
  vps_memoria_gib: 0                                # (recursos de la isla); 0 = esa parte vale 0
  r2_gb_mensual: 0                                  # por GB (10^9 bytes) de respaldo restic en R2
```

**`tablero.json.j2`** (pegar tal cual):
```jinja
{# Configuración de islas-tablero (rol islas, tasks/tablero.yml). Sin secretos; root 0600. #}
{% set islas = [] %}
{% for i in islas_lista %}
{%   set s = i.smoke | default(none) %}
{%   set _ = islas.append({
       'slug': i.slug,
       'uid': i.uid | int,
       'cliente': i.cliente | default(i.slug),
       'canal': i.canal | default('estable'),
       'plan': (i.costo | default({})).plan | default((i.respaldo | default({})).plan | default('intermedio')),
       'cpus': i.recursos.cpus,
       'memoria_mib': ((i.recursos.memoria | human_to_bytes) // 1048576) | int,
       'respaldo': (respaldos_activo | default(false) | bool) and i.respaldo is defined,
       'smoke': none if s is none else {'cmd': s.cmd, 'servicio': s.servicio | default('app'),
                                        'compose': s.compose | default(['docker-compose.endurecido.yml'])},
       'extras': (i.costo | default({})).extras | default([])
     }) %}
{% endfor %}
{{ {'version': 1, 'moneda': islas_tablero_moneda, 'respaldo_max_horas': islas_tablero_respaldo_max_horas | int,
    'disco_cada_horas': islas_tablero_disco_cada_horas | int, 'tarifas': islas_tablero_tarifas,
    'islas': islas} | to_nice_json }}
```

**`tablero.caddy.j2`** (pegar tal cual; sigue `isla.caddy.j2:8-18` e `islas-sitios.caddy.j2:21-26`, con 404):
```
# tablero de las islas (rol islas de infra-contabo, tasks/tablero.yml): SOLO VPN, archivos estáticos sin JavaScript.
{{ islas_tablero_dominio }} {
{% if islas_caddy_tls_solo_vpn %}
	{{ islas_caddy_tls_solo_vpn }}
{% endif %}
	# Solo la VPN: remote_ip es el par directo de la conexión (nunca X-Forwarded-For). 404 y no 403: fuera de la VPN
	# no se revela que el nombre exista. Con vpn_acceso_activo, solo los administradores (el par de una isla no ve
	# las demás); sin él, la subred entera.
	@fuera_de_vpn not remote_ip {{ (vpn_acceso_ips_admin | join(' ')) if vpn_acceso_activo | default(false) | bool else islas_vpn_subred }}
	respond @fuera_de_vpn 404
{% if not (vpn_acceso_activo | default(false) | bool) %}
	# El propio servidor llega con su IP de la VPN (un proceso local del host): no es un par.
	@servidor_vpn remote_ip {{ islas_vpn_servidor_ip }}
	respond @servidor_vpn 404
{% endif %}
	header {
		Content-Security-Policy "default-src 'none'; style-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'"
		X-Content-Type-Options nosniff
		Referrer-Policy no-referrer
		Cache-Control no-store
	}
	root * {{ islas_tablero_raiz_borde }}
	file_server
}
```

**Unidades:** servicio `Type=oneshot`, `Environment=TABLERO_PUBLICAR_DIR={{ islas_tablero_publicar_dir }}`,
`ExecStart=/usr/local/sbin/islas-tablero medir`, `Nice=10`, `IOSchedulingClass=idle`, `TimeoutStartSec=45min`,
`After=docker.service`; timer `OnCalendar={{ islas_tablero_calendario }}`, `Persistent=true`,
`WantedBy=timers.target` (copiar la forma de `islas-vigia.{service,timer}.j2`).

**`tablero.yml`:** bloque `when: islas_tablero_activo | bool` con tareas de estos nombres exactos (los busca el
test): «Validar el tablero» (`include_tasks: tablero-validar.yml`), «Directorios del tablero» (`/var/lib/islas-tablero`
0700, `/var/lib/hefesto-estado` 0755, `{{ islas_tablero_publicar_dir }}` 0755, root:root), «Instalar islas-tablero»
(copy a `/usr/local/sbin/islas-tablero` 0755), «Configuración del tablero» (template a `/etc/islas/tablero.json`
0600), «Hoja de estilos del tablero» (copy `tablero.css` a `{{ islas_tablero_publicar_dir }}/tablero.css` 0644),
«Bloque de Caddy del tablero (solo VPN)» (template a `/etc/islas/caddy/zz-tablero.caddy` 0644), «Unidades del
tablero» (loop service/timer, register), «Recargar systemd por el tablero» (si cambió), «Habilitar el timer del
tablero» (`systemd_service name: islas-tablero.timer enabled/started`, `ignore_errors: "{{ ansible_check_mode }}"`).
Bloque `when: not (islas_tablero_activo | bool)`: `stat` del timer → detenerlo y deshabilitarlo si existe → borrar
las dos unidades → `daemon_reload` si cambió.

**`tablero-validar.yml`:** dos `assert` con `quiet: true` y `fail_msg` que no imprime valores:
1. `islas_tablero_dominio` con la regex de dominio de `validar.yml:27` y no bajo
   `borde_zonas_prohibidas | default(['kraftdo.cl'])`
   (`is not search('(^|\.)(' ~ (… | map('regex_escape') | join('|')) ~ ')$')`); moneda `^[A-Z]{3}$`; calendario
   `^[A-Za-z0-9 *:/,.-]{1,40}$`; `islas_tablero_publicar_dir == (borde_dir | default('/srv/borde')) ~ '/conf/tablero'`;
   `islas_tablero_raiz_borde == '/etc/caddy/borde/tablero'`; `planes.keys() | sort == ['basico','intermedio','premium']`
   y cada tarifa `| string` contra `^[0-9]{1,9}(\.[0-9]{1,4})?$`.
2. Por isla (`loop: islas_lista`, `loop_var: isla`, `label: slug`): `canal` ∈ estable|adelantado; `cliente` string
   ≤ 80 sin `[\x00-\x1f\x7f]`; `costo` mapa, `costo.plan` ∈ planes; `extras` lista de mapas con `concepto` ≤ 60 sin
   control y `mensual` con la regex numérica; `smoke` ausente o mapa con `cmd`, `servicio` y `compose` (1–5) con las
   regex de la tarea 1.

**`main.yml`:** (a) en «Borrar los bloques de Caddy de islas que salieron de la lista» (`:217-229`) agregar
`+ (['zz-tablero'] if islas_tablero_activo | bool else [])` junto a `zz-sitios`; (b) después de «Bloque de Caddy de
los sitios del borde…» y antes de «Aplicar los bloques de las islas en el Caddyfile del borde», una tarea
`- name: Tablero de las islas` con `ansible.builtin.include_tasks: tablero.yml` (sin `when`: `tablero.yml` decide).

**`roles/alertas_envio/defaults/main.yml`:** después de `  - "ISLA_DESPLIEGUE_*"` (`:29`), comentario y
`  - TABLERO_SALUD_FALLA`. **Además** `tests/alertas-envio.bats:456` fija la lista exacta renderizada: en esa línea,
cambiar el final `MONITOREO_LATIDO_FALLO ISLA_DESPLIEGUE_\*"'` por
`MONITOREO_LATIDO_FALLO ISLA_DESPLIEGUE_\* TABLERO_SALUD_FALLA"'` (sin eso falla el test 122 de esa suite; si otro
carril ya agregó un tipo ahí, sumar el tuyo al final de la lista sin quitar el ajeno).

**`Makefile`:** en `SCRIPTS_SH`, la línea `roles/islas/files/isla-ghcr-login \` (`:81`) pasa a
`roles/islas/files/isla-ghcr-login roles/islas/files/islas-tablero scripts/hefesto-estado \`.

**`README.md`:** subsección «Islas: tablero y costo» dentro de la sección de islas (≤ 20 líneas): qué mide, que es
solo VPN, dónde van las tarifas, que el registro DNS del dominio va gris como `n8n` (lo crea el dueño o el carril de
DNS), `make check TAGS=islas VIA=vpn` antes de encender, y el campo `smoke:` de la isla.

`tests/islas-tablero-rol.bats`
```bash
#!/usr/bin/env bats
# Rol islas, tablero (plan desplegar-tablero-costo, tarea 4): configuración del tablero desde islas_lista y las tarifas
# de group_vars, validación, timer horario, bloque de Caddy SOLO por VPN que sirve el directorio publicado y alerta
# inmediata cuando el smoke deja de pasar. Todo en local (ansible-playbook contra localhost, plantillas renderizadas).
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/islas"
G="$RAIZ/group_vars/contabo/tablero.yml"

CALIFY='{"slug": "calify", "entrada": "tunel", "uid": 2110, "puerto": 18010, "subred": "10.210.10.0/24",
  "dominio": "api-calify.hefesto.test", "repo": "buguenocesar92/calify-fit-api",
  "recursos": {"cpus": 5, "memoria": "5G", "pids": 2048}, "cliente": "Calify", "respaldo": {"plan": "intermedio"},
  "smoke": {"cmd": "php artisan smoke", "servicio": "app",
            "compose": ["docker-compose.endurecido.yml", "cloudflared.compose.yml"]},
  "costo": {"extras": [{"concepto": "dominio", "mensual": 1500}]}}'
PORTAL='{"slug": "portal", "entrada": "borde", "uid": 2101, "puerto": 18001, "subred": "10.210.1.0/24",
  "dominio": "portal.hefesto.test", "repo": "buguenocesar92/hefesto-portal", "canal": "adelantado",
  "recursos": {"cpus": 2, "memoria": "512M", "pids": 4096}, "costo": {"plan": "premium"}}'
TARIFAS='{"islas_tablero_tarifas": {"planes": {"basico": 10000, "intermedio": 20000, "premium": 40000},
  "vps_mensual": 60000, "vps_cpus": 12, "vps_memoria_gib": 48, "r2_gb_mensual": 15}}'

# plantilla <nombre sin .j2> [-e…]: renderiza una plantilla del tablero con las dos islas, tarifas y respaldos activos.
plantilla() {
  local t=$1
  shift
  renderizar "$R/templates/$t.j2" "$BATS_TEST_TMPDIR/$t" -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" \
    -e "{\"islas_lista\": [$CALIFY, $PORTAL]}" -e "$TARIFAS" -e respaldos_activo=true \
    -e islas_tablero_dominio=tablero.hefesto.test "$@"
  cat "$BATS_TEST_TMPDIR/$t"
}

# validar [-e…]: corre tasks/tablero-validar.yml en local con los defaults del rol y una configuración correcta.
validar() {
  ansible-playbook "$RAIZ/tests/render/tareas.yml" -e "tareas=$R/tasks/tablero-validar.yml" \
    -e "@$R/defaults/main.yml" -e "{\"islas_lista\": [$CALIFY, $PORTAL]}" -e "$TARIFAS" \
    -e islas_tablero_activo=true -e islas_tablero_dominio=tablero.hefesto.test "$@" </dev/null 2>&1
}

@test "defaults: apagado, tarifas en cero en el rol y las de verdad solo en group_vars (sin secretos)" {
  grep -qx 'islas_tablero_activo: false' "$R/defaults/main.yml"
  run python3 -I -c 'import sys, yaml; d = yaml.safe_load(open(sys.argv[1]))
t = d["islas_tablero_tarifas"]
assert set(t) == {"planes", "vps_mensual", "vps_cpus", "vps_memoria_gib", "r2_gb_mensual"}, t
assert set(t["planes"]) == {"basico", "intermedio", "premium"}, t
assert all(v == 0 for v in [*t["planes"].values(), t["vps_mensual"], t["r2_gb_mensual"]]), t
assert d["islas_tablero_publicar_dir"] == "/srv/borde/conf/tablero"
assert d["islas_tablero_raiz_borde"] == "/etc/caddy/borde/tablero"' "$R/defaults/main.yml"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run python3 -I -c 'import sys, yaml; d = yaml.safe_load(open(sys.argv[1]))
assert set(d) >= {"islas_tablero_activo", "islas_tablero_dominio", "islas_tablero_moneda", "islas_tablero_tarifas"}, d
assert set(d["islas_tablero_tarifas"]["planes"]) == {"basico", "intermedio", "premium"}' "$G"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run ! grep -qiE 'password|secret|token|api_key' "$G"
}

@test "configuración: una entrada por isla con canal, cliente, plan, recursos en MiB, respaldo, smoke y extras" {
  run plantilla tablero.json
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  local c="$BATS_TEST_TMPDIR/tablero.json"
  jq -e '.version == 1 and .moneda == "CLP" and .respaldo_max_horas == 26 and .disco_cada_horas == 24' "$c"
  jq -e '.tarifas.vps_mensual == 60000 and .tarifas.planes.premium == 40000' "$c"
  jq -e '.islas[0] == {"slug": "calify", "uid": 2110, "cliente": "Calify", "canal": "estable", "plan": "intermedio",
    "cpus": 5, "memoria_mib": 5120, "respaldo": true,
    "smoke": {"cmd": "php artisan smoke", "servicio": "app",
              "compose": ["docker-compose.endurecido.yml", "cloudflared.compose.yml"]},
    "extras": [{"concepto": "dominio", "mensual": 1500}]}' "$c"
  jq -e '.islas[1] == {"slug": "portal", "uid": 2101, "cliente": "portal", "canal": "adelantado", "plan": "premium",
    "cpus": 2, "memoria_mib": 512, "respaldo": false, "smoke": null, "extras": []}' "$c"
}

@test "configuración: sin respaldos_activo ninguna isla mide respaldo; smoke sin servicio ni compose toma los del despliegue" {
  run plantilla tablero.json -e respaldos_activo=false \
    -e "{\"islas_lista\": [$(jq -c '.smoke = {"cmd": "php artisan smoke"}' <<<"$CALIFY")]}"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  jq -e '.islas[0].respaldo == false' "$BATS_TEST_TMPDIR/tablero.json"
  jq -e '.islas[0].smoke == {"cmd": "php artisan smoke", "servicio": "app", "compose": ["docker-compose.endurecido.yml"]}' \
    "$BATS_TEST_TMPDIR/tablero.json"
}

@test "validar: la configuración correcta pasa" {
  run validar
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "validar: dominio, smoke, extras, plan, canal, tarifas o directorio publicado fuera de forma fallan" {
  local caso
  [ -f "$R/tasks/tablero-validar.yml" ]
  for caso in \
    '{"islas_tablero_dominio": "Tablero.hefesto.test"}' \
    '{"islas_tablero_dominio": "tablero.kraftdo.cl"}' \
    '{"islas_tablero_dominio": ""}' \
    "{\"islas_lista\": [$(jq -c '.smoke.cmd = "php artisan smoke; id"' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.servicio = "app x"' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.smoke.compose = ["../x.yml"]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo.extras = [{"concepto": "x", "mensual": -1}]' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.costo.plan = "oro"' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.canal = "beta"' <<<"$CALIFY")]}" \
    "{\"islas_lista\": [$(jq -c '.cliente = "x\ny"' <<<"$CALIFY")]}" \
    '{"islas_tablero_tarifas": {"planes": {"basico": 0, "intermedio": 0, "premium": 0}, "vps_mensual": -1,
      "vps_cpus": 12, "vps_memoria_gib": 48, "r2_gb_mensual": 0}}' \
    '{"islas_tablero_tarifas": {"planes": {"basico": 0}, "vps_mensual": 0, "vps_cpus": 0, "vps_memoria_gib": 0,
      "r2_gb_mensual": 0}}' \
    '{"islas_tablero_publicar_dir": "/srv/borde/certs"}' \
    '{"islas_tablero_calendario": "*:0/5; id"}'; do
    run validar -e "$caso"
    [ "$status" -ne 0 ] || { echo "pasó: $caso"; false; }
  done
}

@test "Caddy: el dominio del tablero solo por VPN (404 fuera y al propio servidor), archivos del directorio publicado" {
  run plantilla tablero.caddy -e islas_vpn_servidor_ip=10.77.0.1 -e islas_vpn_subred=10.77.0.0/24
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == *$'tablero.hefesto.test {\n'* ]]
  [[ "$output" == *$'\t@fuera_de_vpn not remote_ip 10.77.0.0/24\n\trespond @fuera_de_vpn 404\n'* ]]
  [[ "$output" == *$'\t@servidor_vpn remote_ip 10.77.0.1\n\trespond @servidor_vpn 404\n'* ]]
  [[ "$output" == *$'\troot * /etc/caddy/borde/tablero\n'* ]]
  [[ "$output" == *$'\tfile_server\n'* ]]
  [[ "$output" == *"Content-Security-Policy \"default-src 'none'; style-src 'self'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'\""* ]]
  [[ "$output" == *'X-Content-Type-Options nosniff'* ]]
  [[ "$output" == *'Cache-Control no-store'* ]]
  [[ "$output" != *reverse_proxy* ]]
  [[ "$output" != *browse* ]]
  [[ "$output" != *header_up* ]]
}

@test "Caddy: con el acceso VPN por isla, solo los administradores ven el tablero (ni los pares de las islas)" {
  run plantilla tablero.caddy -e islas_vpn_servidor_ip=10.77.0.1 -e vpn_acceso_activo=true \
    -e '{"vpn_acceso_ips_admin": ["10.77.0.10", "10.77.0.11"]}'
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ "$output" == *$'\t@fuera_de_vpn not remote_ip 10.77.0.10 10.77.0.11\n'* ]]
  [[ "$output" != *@servidor_vpn* ]]
}

@test "Caddy: la tls de los nombres solo_vpn (registro DNS gris)" {
  run plantilla tablero.caddy -e islas_vpn_servidor_ip=10.77.0.1 -e '{"islas_caddy_tls_solo_vpn": "tls internal"}'
  [[ "$output" == *$'tablero.hefesto.test {\n\ttls internal\n'* ]]
}

@test "unidades: timer horario persistente y servicio oneshot con prioridad baja que corre islas-tablero medir" {
  run plantilla islas-tablero.timer
  [[ "$output" == *$'OnCalendar=*:17\n'* ]]
  [[ "$output" == *'Persistent=true'* ]]
  [[ "$output" == *'WantedBy=timers.target'* ]]
  run plantilla islas-tablero.service
  [[ "$output" == *'Type=oneshot'* ]]
  [[ "$output" == *'ExecStart=/usr/local/sbin/islas-tablero medir'* ]]
  [[ "$output" == *'Nice=10'* ]]
  [[ "$output" == *'IOSchedulingClass=idle'* ]]
  [[ "$output" == *'Environment=TABLERO_PUBLICAR_DIR=/srv/borde/conf/tablero'* ]]
}

@test "tareas: main.yml incluye el tablero antes de aplicar el Caddy y no borra su bloque mientras esté encendido" {
  run python3 -I - "$R/tasks/main.yml" <<'PY'
import sys, yaml
tareas = yaml.safe_load(open(sys.argv[1]))
bloque = [t for t in tareas if t.get("name") == "Instalar las islas"][0]["block"]
nombres = [t["name"] for t in bloque]
i = nombres.index("Tablero de las islas")
assert i < nombres.index("Aplicar los bloques de las islas en el Caddyfile del borde"), nombres
t = bloque[i]
assert t["ansible.builtin.include_tasks"] == "tablero.yml", t
borrar = [x for x in bloque if x["name"] == "Borrar los bloques de Caddy de islas que salieron de la lista"][0]
assert "zz-tablero" in borrar["loop"] and "islas_tablero_activo" in borrar["loop"], borrar["loop"]
print("ok")
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "tareas: tablero.yml valida, instala el script 0755, la configuración root 0600, el css 0644 y el bloque de Caddy" {
  local f=roles/islas/tasks/tablero.yml
  run tarea "$f" "Instalar islas-tablero"
  [[ "$output" == *'"dest": "/usr/local/sbin/islas-tablero"'* && "$output" == *'"mode": "0755"'* ]]
  run tarea "$f" "Configuración del tablero"
  [[ "$output" == *'"dest": "/etc/islas/tablero.json"'* && "$output" == *'"mode": "0600"'* ]]
  run tarea "$f" "Hoja de estilos del tablero"
  [[ "$output" == *'"dest": "{{ islas_tablero_publicar_dir }}/tablero.css"'* && "$output" == *'"mode": "0644"'* ]]
  run tarea "$f" "Bloque de Caddy del tablero (solo VPN)"
  [[ "$output" == *'"dest": "/etc/islas/caddy/zz-tablero.caddy"'* ]]
  run tarea "$f" "Directorios del tablero"
  [[ "$output" == *'/var/lib/islas-tablero'* && "$output" == *'/var/lib/hefesto-estado'* ]]
  run tarea "$f" "Habilitar el timer del tablero"
  [[ "$output" == *'"name": "islas-tablero.timer"'* ]]
  grep -q 'tablero-validar.yml' "$RAIZ/$f"
}

@test "alertas y lint: TABLERO_SALUD_FALLA es inmediata y shellcheck cubre islas-tablero" {
  grep -qx '  - TABLERO_SALUD_FALLA' "$RAIZ/roles/alertas_envio/defaults/main.yml"
  run make -n shellcheck
  [[ "$output" == *' roles/islas/files/islas-tablero '* || "$output" == *' roles/islas/files/islas-tablero' ]]
}

@test "Caddy real: el bloque del tablero valida con el caddy del borde (se salta sin la imagen)" {
  command -v docker > /dev/null || skip "sin docker"
  local imagen
  imagen="caddy:$(sed -nE 's/^borde_imagen_version: "(.*)"$/\1/p' "$RAIZ/roles/borde/defaults/main.yml")"
  docker image inspect "$imagen" > /dev/null 2>&1 || skip "sin la imagen $imagen en este equipo (no se descarga)"
  run plantilla tablero.caddy -e islas_vpn_servidor_ip=10.77.0.1 -e '{"islas_caddy_tls_solo_vpn": "tls internal"}'
  run docker run --rm --network none -i "$imagen" caddy validate --adapter caddyfile --config /dev/stdin \
    < "$BATS_TEST_TMPDIR/tablero.caddy"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```

**Verificación:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 4 --rojo 'bats tests/islas-tablero-rol.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 4 'bats tests/islas-tablero-rol.bats tests/islas.bats tests/alertas-envio.bats tests/estructura.bats tests/isla-calify.bats tests/borde.bats tests/isla-desplegar.bats'
```
Esperado: `islas-tablero-rol` 13 `ok` (el de Caddy real se salta sin la imagen `caddy:2.11.4-alpine`) y las suites
vecinas sin ningún `not ok`.

**Aceptación:** con `islas_tablero_activo: false` (lo que queda en Contabo) el rol no instala nada nuevo y borra lo
que hubiera; encendido, el dominio responde 404 fuera de la VPN; ninguna tarifa ni dominio en el código.

## Tarea 5: `scripts/hefesto-estado` (`hefesto estado [<c>]`)

**Archivos:** crear `scripts/hefesto-estado` (0755) y `tests/hefesto-estado.bats`.

- Argumentos en cualquier orden: `--json`, `--servidor <s>` (`^[a-z][a-z0-9_-]{0,30}$`, por omisión `contabo`),
  `<cliente>` (uno, `^[a-z][a-z0-9]{2,19}$`); cualquier otro `-…` o un segundo cliente → 2.
- Fuente: `HEFESTO_ESTADO_ARCHIVO` (lectura local, tope 2 MB) o, si no, URL = `HEFESTO_ESTADO_URL` o
  `https://<islas_tablero_dominio>/estado.json`, con el dominio leído con
  `sed -nE 's/^islas_tablero_dominio: "?([a-z0-9.-]+)"?$/\1/p' "$RAIZ_REPO/group_vars/<s>/tablero.yml"`
  (`RAIZ_REPO` = `INFRA_REPO` o la carpeta padre de `scripts/`; archivo ausente → 2). La URL final tiene que cumplir
  `^https://([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z]{2,63}/estado\.json$` (si no, 2). curl exacto:
  `"$CURL" -fsS --proto =https --tlsv1.2 --max-time 20 --max-filesize 2000000 "$url"` (`CURL_BIN`, por omisión
  `curl`); falla → `TABLERO_INALCANZABLE`, rc 1. Sobre que no es `version == 1` con `islas` lista → `TABLERO_INVALIDO`.
- Antigüedad: si `ahora - generado_el > 7200` s (`HEFESTO_ESTADO_AHORA` para los tests), `AVISO tablero_antiguo
  horas=<h>` por stderr y sigue.
- Línea por isla (exacta, solo campos del sobre):
  `<slug> estado=<e> version=<v|-> canal=<c> salud=<ok|sin_dato|falla:<a,b>> cpu=<n|->/<tope> memoria=<u|->/<tope>MiB disco=<u>MiB|<u>/<t>MiB|- respaldo=<h>h|-|no costo=<total> <moneda>|sin_tarifas`.
  Con `<cliente>`, después, una línea por fuente: `  <fuente> sin dato` o
  `  <fuente> ok=<true|false|null> medido_el=<m|-> detalle=<detalle>`. `--json` imprime el sobre (con cliente, solo
  esa isla en `islas`).

`tests/hefesto-estado.bats`
```bash
#!/usr/bin/env bats
# scripts/hefesto-estado (plan desplegar-tablero-costo, tarea 5): `hefesto estado [<cliente>]` en la terminal del
# operador. Lee el estado.json que publica el tablero (por VPN, del dominio fijado en group_vars) y lo resume; --json
# entrega el sobre tal cual. curl simulado: nunca sale a la red.
bats_require_minimum_version 1.5.0
load ayudante

E="$RAIZ/scripts/hefesto-estado"

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  : > "$STUB_LOG"
  export HEFESTO_ESTADO_AHORA=1795867200
  ESTADO="$BATS_TEST_TMPDIR/estado.json"
  jq -n '{version: 1, generado_el: "2026-11-28T11:17:00Z", moneda: "CLP", tarifas_cargadas: true, islas: [
    {slug: "calify", cliente: "Calify", canal: "estable", plan: "intermedio", version: "v1.4.2", estado: "ok",
     cpu: {nucleos: 0.5, tope: 5}, memoria: {usada_mib: 812, tope_mib: 5120},
     disco: {usado_mib: 1234, total_mib: null, fuente: "du"},
     respaldo: {activo: true, ultimo: "2026-11-28T05:00:00-03:00", horas: 4, bytes: 2500000000},
     salud: {estado: "ok", fallidos: []},
     fuentes: {vencimientos: {ok: true, detalle: "dominio vence en 41 días", medido_el: "2026-11-28T06:00:00Z"},
               restauracion: null, smoke: null},
     costo: {plan: 20000, vps: 15625, r2: 37.5, extras: 1500, total_mes: 37162.5, parcial: false}},
    {slug: "portal", cliente: "Portal Hefesto", canal: "adelantado", plan: "premium", version: null,
     estado: "atencion", cpu: {nucleos: null, tope: 6}, memoria: {usada_mib: null, tope_mib: 10240},
     disco: {usado_mib: null, total_mib: null, fuente: null},
     respaldo: {activo: false, ultimo: null, horas: null, bytes: null},
     salud: {estado: "falla", fallidos: ["cola", "base"]},
     fuentes: {vencimientos: null, restauracion: null, smoke: null},
     costo: {plan: 40000, vps: 21250, r2: 0, extras: 0, total_mes: 61250, parcial: false}}]}' > "$ESTADO"
}

# curl_stub <archivo|-> [rc]: un curl que registra sus argumentos y entrega ese archivo.
curl_stub() {
  cat > "$BATS_TEST_TMPDIR/curl" <<EOF
#!/usr/bin/env bash
echo "curl \$*" >> "$STUB_LOG"
[[ "$1" == - ]] || cat -- "$1"
exit ${2:-0}
EOF
  chmod +x "$BATS_TEST_TMPDIR/curl"
  export CURL_BIN="$BATS_TEST_TMPDIR/curl"
}

@test "estado: una línea clave=valor por isla, en el orden del tablero" {
  HEFESTO_ESTADO_ARCHIVO="$ESTADO" run "$E"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "${#lines[@]}" -eq 2 ]
  [ "${lines[0]}" = "calify estado=ok version=v1.4.2 canal=estable salud=ok cpu=0.5/5 memoria=812/5120MiB disco=1234MiB respaldo=4h costo=37162.5 CLP" ]
  [ "${lines[1]}" = "portal estado=atencion version=- canal=adelantado salud=falla:cola,base cpu=-/6 memoria=-/10240MiB disco=- respaldo=no costo=61250 CLP" ]
}

@test "estado <cliente>: su línea más una por fuente; un cliente que no está sale 3 ISLA_DESCONOCIDA" {
  HEFESTO_ESTADO_ARCHIVO="$ESTADO" run "$E" calify
  [ "$status" -eq 0 ]
  [ "${lines[0]}" = "calify estado=ok version=v1.4.2 canal=estable salud=ok cpu=0.5/5 memoria=812/5120MiB disco=1234MiB respaldo=4h costo=37162.5 CLP" ]
  [ "${lines[1]}" = "  vencimientos ok=true medido_el=2026-11-28T06:00:00Z detalle=dominio vence en 41 días" ]
  [ "${lines[2]}" = "  restauracion sin dato" ]
  [ "${lines[3]}" = "  smoke sin dato" ]
  HEFESTO_ESTADO_ARCHIVO="$ESTADO" run "$E" zzz
  [ "$status" -eq 3 ]
  [ "$output" = "ISLA_DESCONOCIDA cliente=zzz" ]
}

@test "estado --json: el sobre del tablero; con cliente, solo esa isla" {
  HEFESTO_ESTADO_ARCHIVO="$ESTADO" run "$E" --json
  [ "$status" -eq 0 ]
  diff <(jq -S . <<<"$output") <(jq -S . "$ESTADO")
  HEFESTO_ESTADO_ARCHIVO="$ESTADO" run "$E" --json portal
  [ "$status" -eq 0 ]
  jq -e '.version == 1 and (.islas | length) == 1 and .islas[0].slug == "portal" and .moneda == "CLP"' <<<"$output"
}

@test "red: por omisión pide https://<islas_tablero_dominio de group_vars>/estado.json, solo https y con tope" {
  curl_stub "$ESTADO"
  run "$E"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  local dominio
  dominio=$(sed -nE 's/^islas_tablero_dominio: "?([a-z0-9.-]+)"?$/\1/p' "$RAIZ/group_vars/contabo/tablero.yml")
  [ -n "$dominio" ]
  grep -qxF "curl -fsS --proto =https --tlsv1.2 --max-time 20 --max-filesize 2000000 https://$dominio/estado.json" \
    "$STUB_LOG"
}

@test "red: tablero que no responde sale 1 TABLERO_INALCANZABLE; respuesta que no es el sobre v1 sale 1 TABLERO_INVALIDO" {
  curl_stub - 7
  run "$E"
  [ "$status" -eq 1 ]
  [ "$output" = TABLERO_INALCANZABLE ]
  printf '<html>login</html>\n' > "$BATS_TEST_TMPDIR/otro"
  curl_stub "$BATS_TEST_TMPDIR/otro"
  run "$E"
  [ "$status" -eq 1 ]
  [ "$output" = TABLERO_INVALIDO ]
  jq '.version = 2' "$ESTADO" > "$BATS_TEST_TMPDIR/v2"
  HEFESTO_ESTADO_ARCHIVO="$BATS_TEST_TMPDIR/v2" run "$E"
  [ "$status" -eq 1 ]
  [ "$output" = TABLERO_INVALIDO ]
}

@test "un tablero de hace más de dos horas avisa por stderr y sigue" {
  jq '.generado_el = "2026-11-28T08:00:00Z"' "$ESTADO" > "$BATS_TEST_TMPDIR/viejo"
  HEFESTO_ESTADO_ARCHIVO="$BATS_TEST_TMPDIR/viejo" run --separate-stderr "$E"
  [ "$status" -eq 0 ]
  [ "$stderr" = "AVISO tablero_antiguo horas=4" ]
  [ "${#lines[@]}" -eq 2 ]
}

@test "uso: cliente, servidor, URL u opciones fuera de forma salen 2 sin llamar a curl" {
  curl_stub "$ESTADO"
  local a
  for a in 'a;b' 'Calify' '../x' '-x' '--otra'; do
    run "$E" "$a"
    [ "$status" -eq 2 ] || { echo "pasó: $a"; false; }
  done
  run "$E" calify portal
  [ "$status" -eq 2 ]
  run "$E" --servidor '../x'
  [ "$status" -eq 2 ]
  run "$E" --servidor noexiste
  [ "$status" -eq 2 ]
  HEFESTO_ESTADO_URL='http://tablero.hefesto.test/estado.json' run "$E"
  [ "$status" -eq 2 ]
  HEFESTO_ESTADO_URL='https://evil.example/estado.json?x=1' run "$E"
  [ "$status" -eq 2 ]
  [ ! -s "$STUB_LOG" ]
}

@test "nunca imprime nada fuera del sobre: un campo extra del JSON no sale en la tabla" {
  jq '.islas[0].secreto = "SECRETO-X"' "$ESTADO" > "$BATS_TEST_TMPDIR/extra"
  HEFESTO_ESTADO_ARCHIVO="$BATS_TEST_TMPDIR/extra" run "$E"
  [ "$status" -eq 0 ]
  [[ "$output" != *SECRETO-X* ]]
}
```

**Verificación:**
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 5 --rojo 'bats tests/hefesto-estado.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo 5 'bats tests/hefesto-estado.bats && shellcheck scripts/hefesto-estado'
```
Esperado: `1..8` todos `ok`, shellcheck sin salida.

**Aceptación:** el host nunca lo elige quien llama (dominio fijo de `group_vars` o URL https validada); sin red en
los tests; nada fuera del sobre sale por la terminal.

## Tarea 6: lint, secretos y escáneres

Sin código nuevo: corregir lo que encuentren en los archivos de este carril.
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'make shellcheck'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'yamllint -s . && ansible-lint'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'make secretos'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'bats tests/islas-tablero-medir.bats tests/islas-tablero-salud.bats tests/islas-tablero-html.bats tests/islas-tablero-rol.bats tests/hefesto-estado.bats tests/islas.bats tests/alertas-envio.bats tests/estructura.bats tests/isla-calify.bats tests/borde.bats tests/isla-desplegar.bats tests/gitleaks.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'red-team-fuzzer .'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-tablero-costo final 'universal-pattern-detector --with-semgrep .'
```
Esperado: todo con salida 0 (`make secretos`: «no leaks found»; ansible-lint: «Passed»). Una salida 1 de los
escáneres es un hallazgo alto: corregirlo en el archivo del carril y repetir.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-desplegar-tablero-costo`, rama
  `feature/desplegar-tablero-costo`. Antes de empezar: `/home/cesar/Dev/scripts/sesion estado .`, `git status`.
- TDD por tarea: primero los tests (rojo registrado con `--rojo`), luego lo mínimo, verde, y commit local
  `git commit --only -- <rutas de la tarea>` con mensaje en español y el porqué. Sin atribución a IA. Nunca push, PR,
  `make apply` ni `make check`.
- Tests pegados tal cual; si uno parece mal, no lo cambies: anota el motivo en el commit y sigue con lo demás.
- bash + jq en los scripts (nada de python en `islas-tablero` ni en `hefesto-estado`). Nada de `eval`, `sh -c` ni
  `source` de datos. Toda variable entre comillas; los valores de la configuración van como argv o `--arg`/`--argjson`
  de jq, nunca interpolados en un programa jq ni en una línea de shell.
- shellcheck limpio en los archivos del carril (usa `if … then … fi` en vez de `a && b || c`, SC2015).
- Ningún secreto, token ni valor real: tarifas en cero, dominios de prueba `*.hefesto.test`. Prohibido abrir
  `group_vars/*/secretos.sops.yaml`.
- Si `ansible-playbook`, `ansible-lint` o `yamllint` fallan con `ModuleNotFoundError` (venv de pipx roto), correr los
  bats con `PATH=/usr/bin:$PATH` (ansible-core del sistema) y anotarlo en `verificacion.txt`; no reinstalar pipx.
- No tocar los archivos de otros carriles (ver Fuera de alcance). Si `Makefile`, `main.yml` o
  `alertas_envio/defaults/main.yml` cambiaron por otro carril, agregar tu línea sin reordenar las ajenas.

## Fuera de alcance

- `islas/*.yml`, `islas/_asignaciones.yml`, `schemas/*`, `bin/hefesto` y el enlace `hefesto estado` →
  `scripts/hefesto-estado` (carril `desplegar-comando`, que además agrega `smoke`, `canal`, `cliente` y `costo` a
  `isla-v1`).
- `roles/islas/files/isla-desplegar` y su paso 3b / `ISLA_SMOKE_CMD`, y quién escribe `smoke.json`
  (`desplegar-firma-canales`); `vencimientos.json` (`desplegar-vencimientos`, `roles/alertas`); `restauracion.json`
  (`desplegar-restauracion`).
- `group_vars/contabo/vars.yml` (encender el tablero o cargar tarifas es decisión de César), el registro DNS del
  dominio del tablero, el compose del borde, `roles/respaldos` y `hefesto-tenant-disco`.
- Costo con la factura real del VPS y de R2 (decisión §10.2: después). Gráficos, histórico o JavaScript en el tablero.

PLAN_LISTO
