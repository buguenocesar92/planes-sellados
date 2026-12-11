# Plan islas-caddy-enrutamiento: el Host de una isla nunca llega al upstream de otra (caddy adapt + curl --resolve)

Repo: `infra-contabo` (Hefesto, cuenta personal). Worktree:
`/home/cesar/ai-worktrees/infra-contabo-islas-caddy-enrutamiento`, rama `feature/islas-caddy-enrutamiento` desde
`origin/feature/hefesto-desplegar` @ 2c24f92.
Fuente: spec `2026-12-01-pruebas-faltantes-design.md` §3.3 («islas-caddy-enrutamiento»: bats con `caddy adapt` del
Caddyfile completo y, en vivo, `curl --resolve`; el Host de A nunca responde con el upstream de B; un SNI desconocido da
404), §5 y §7 fila 15 (depende de `islas-aislamiento-vivo`).

## Precondición (verificable; la deja lista el coordinador ANTES de sellar)

Usa `islas-prueba-fallida` (OnFailure → log de alertas) y la sección de pruebas en vivo de `tasks/main.yml` y
`defaults/main.yml` de `islas-aislamiento-vivo`. El coordinador fusiona en local `feature/islas-aislamiento-vivo` **ya
aprobada** y recién después sella. El constructor lo comprueba antes de la Tarea 1 y, si falla, **para** y lo reporta:

```bash
git merge-base --is-ancestor feature/islas-aislamiento-vivo HEAD && test -x roles/islas/files/islas-prueba-fallida \
  && grep -qx 'islas_aislamiento_activo: false' roles/islas/defaults/main.yml
```

## Diagnóstico

- El Caddyfile del borde (`/srv/borde/Caddyfile`, 0644, `roles/borde/tasks/main.yml:25-31`) es
  `import /etc/caddy/borde/global.caddy` + marcas (`roles/borde/templates/Caddyfile.j2:1-4`); `islas-caddy` escribe entre
  las marcas los bloques `/etc/islas/caddy/*.caddy` en orden alfabético (`roles/islas/files/islas-caddy:49-82`): uno por
  isla (`templates/isla.caddy.j2:2-32`, `tasks/isla.yml:601-607`, para **todas** las islas, también las de túnel por sus
  puertos con dominio) y `zz-sitios.caddy` (`templates/islas-sitios.caddy.j2`, `tasks/main.yml:251-262`).
- Lo que ya se prueba: forma de cada plantilla por grep (`tests/islas.bats`), `caddy validate/adapt` solo de sitios +
  una isla para el orden del comodín (`tests/islas.bats:1243-1259`) y Caddy real con eco para rutas de sitios
  (`tests/islas.bats:1320-1423`) e IP de cliente (`tests/islas-ip-cliente.bats:80-115`). **Nada** prueba sobre el
  Caddyfile **completo ensamblado** que ningún Host de isla A llegue a un puerto de B, ni que un sitio de Coolify o el
  comodín no lleguen a una isla. Y nada corre en vivo.
- En vivo: `curl --resolve <dominio>:443:<IP pública>` da **000** siempre (el 443 solo acepta Cloudflare;
  `tests/ayudante.bash:93-111`). La sonda va al borde por la red interna: `islas_ip_borde` 172.31.251.2:443
  (`roles/islas/defaults/main.yml:63-69`). Desde el host, `remote_ip` = 172.31.251.1: los bloques `solo_vpn` tienen que
  responder 404 (`templates/isla.caddy.j2:8-18`).
- Contabo hoy (`scripts/hefesto-islas-lista.py` + `group_vars/contabo/vars.yml`, sin secretos): portal
  `hefesto-studio.cl`:18001; control `hooks.hefesto-studio.cl`:18002 + editor 18003 (solo_vpn) + postgres 18004 + interno
  18005; calify túnel 18010 + admin 18011 (solo_vpn); sitios activos con `maquetas.hefesto-studio.cl` → portal, cinco
  reservados y comodín `*.hefesto-studio.cl` → Coolify.

Decisiones (conservadoras, marcadas):

1. **CI** (Tareas 1 y 2): el Caddyfile completo se ensambla con el `islas-caddy` real (docker de stub) desde la
   configuración real de Contabo, y se prueba en un contenedor desechable con nombre propio
   (`infra-contabo-islas-caddy-enrutamiento-*`) que se baja siempre: `caddy adapt` + propiedad sobre el JSON, y Caddy
   real con un eco por puerto de isla.
2. **En vivo** (Tarea 3): una isla **no** puede hacer esta sonda (ISLAS-EGRESO le prohíbe 172.16.0.0/12,
   `islas-salida.rules.j2:28-37`), así que corre con `DynamicUser=yes` (sin privilegios, fuera del rango de islas),
   `IPAddressAllow` solo al borde. Desviación consciente del «como usuario de isla». Comprueba (a) el **texto** del
   Caddyfile en vivo (cada `reverse_proxy` a `islas_ip_escucha` cae en un puerto de la isla dueña del dominio) y (b) con
   `curl --resolve <dominio>:443:<borde>`: solo_vpn y reservados → 404; desconocidos → 000 (sin certificado para ese SNI) o
   404 (comodín → Traefik), **nunca 2xx/3xx**; dominios de isla → que el borde responda (000 = INCONCLUSO).
3. **SNI desconocido**: la spec dice 404; con TLS, un SNI sin certificado se corta en el saludo (000). Se acepta 000 o
   404 y se exige «nunca 2xx/3xx». Agregar un sitio comodín de 404 al borde cambiaría producción: pregunta a César.
4. En vivo **no** se prueba qué upstream respondió (ninguna cabecera lo identifica sin tocar producción); eso lo
   prueban `caddy adapt` en CI y el texto en vivo. Pregunta a César si quiere una cabecera de identidad.
5. `--insecure` en la sonda: prueba enrutamiento, no PKI (los certificados los vigila `roles/alertas/files/alerta-certificados`).
6. Timer apagado por omisión (`islas_enrutamiento_activo: false`).

## Patrones de diseño (Refactoring Guru)

¿El cambio amerita un patrón? **No**. Es un script de sonda en bash, un ayudante de tests en Python con cuatro funciones puras y
plantillas del rol; ningún patrón de objetos simplifica esto y agregaría capas a código de pruebas que tiene que leerse
directo.

## Archivos del carril

Nuevos: `tests/helpers/caddy-enrutamiento.py`, `tests/islas-caddy-enrutamiento.bats` (docker),
`tests/islas-enrutamiento.bats` (sin docker), `tests/stubs/enrutamiento-curl`, `roles/islas/files/islas-enrutamiento`,
`roles/islas/templates/enrutamiento.conf.j2`, `roles/islas/templates/islas-enrutamiento.service.j2`,
`roles/islas/templates/islas-enrutamiento.timer.j2`.
Modificados: `roles/islas/defaults/main.yml`, `roles/islas/tasks/main.yml`, `Makefile` (`SCRIPTS_SH`).

## Tarea 1: Caddyfile completo de Contabo + `caddy adapt` + propiedad de enrutamiento (romper y restaurar)

### Ayudante (crear `tests/helpers/caddy-enrutamiento.py`, 0755)

```python
#!/usr/bin/env python3
"""Ayudante de tests del carril islas-caddy-enrutamiento (spec 2026-12-01-pruebas-faltantes §3.3).
  rutas <adaptado.json> <conf.json> <ip_escucha>  propiedad sobre el JSON de `caddy adapt`: el Host de una isla solo
                                                  llega a puertos de ESA isla; un Host que no es de isla, a ninguno;
                                                  cada dominio de isla tiene su ruta. VIOLACION… y 1, o RUTAS_OK n=<N>.
  http <Caddyfile> <conf.json> <ip_escucha>       el Caddyfile en http:// con cada puerto de isla cambiado por un eco
                                                  ISLA=<slug> en 127.0.0.1 y Coolify por el eco COOLIFY.
  casos <conf.json>                               host|ruta|esperado (ISLA=<slug> | 404 | COOLIFY | SIN_ISLA).
  verificar <salida de las sondas>                DESVIO… y 1, o SONDAS_OK n=<N>.
conf.json: {islas_lista, islas_sitios_*} como los da group_vars (sin secretos)."""
import json
import re
import sys


def leer(ruta):
    with open(ruta, encoding="utf-8") as f:
        return f.read()


def cargar(ruta):
    return json.loads(leer(ruta))


def mapas(conf, escucha):
    puerto_de, host_de = {}, {}
    for i in conf["islas_lista"]:
        puerto_de[f"{escucha}:{i['puerto']}"] = i["slug"]
        if i.get("entrada") != "tunel":
            host_de[i["dominio"].lower()] = i["slug"]
        for p in (i.get("puertos") or {}).values():
            puerto_de[f"{escucha}:{p['puerto']}"] = i["slug"]
            if p.get("dominio"):
                host_de[p["dominio"].lower()] = i["slug"]
    if conf.get("islas_sitios_activo"):
        for s in conf.get("islas_sitios_islas") or []:
            host_de[s["dominio"].lower()] = s["isla"]
    return puerto_de, host_de


def dials(nodo):
    if isinstance(nodo, dict):
        if nodo.get("handler") == "reverse_proxy":
            for u in nodo.get("upstreams") or []:
                yield u.get("dial", "")
        for v in nodo.values():
            yield from dials(v)
    elif isinstance(nodo, list):
        for v in nodo:
            yield from dials(v)


def rutas(adaptado, conf, escucha):
    puerto_de, host_de = mapas(conf, escucha)
    malos, cubiertos, n = [], set(), 0
    for srv in (adaptado.get("apps", {}).get("http", {}).get("servers") or {}).values():
        for ruta in srv.get("routes") or []:
            n += 1
            hosts = sorted({h.lower() for m in ruta.get("match") or [] for h in m.get("host") or []}) or ["*"]
            for d in sorted(set(dials(ruta))):
                isla_dial = puerto_de.get(d)
                if isla_dial is None and d.startswith(escucha + ":"):
                    isla_dial = "desconocida"
                for h in hosts:
                    esperada = host_de.get(h)
                    if isla_dial is None:
                        if esperada is not None:
                            malos.append(f"VIOLACION host={h} dial={d} isla_del_dial=ninguna esperada={esperada}")
                    elif isla_dial != esperada:
                        malos.append(f"VIOLACION host={h} dial={d} isla_del_dial={isla_dial} "
                                     f"esperada={esperada or 'ninguna'}")
                    else:
                        cubiertos.add(h)
    for h in sorted(set(host_de) - cubiertos):
        malos.append(f"VIOLACION host={h} sin_ruta")
    print("\n".join(malos) if malos else f"RUTAS_OK n={n}")
    return 1 if malos else 0


def http(caddyfile, conf, escucha):
    puerto_de, _ = mapas(conf, escucha)
    sal = ["{", "\tadmin off", "\tauto_https off", "}"]
    for linea in leer(caddyfile).splitlines():
        if linea.startswith("import ") or re.match(r"^\t+tls\b", linea):
            continue
        m = re.match(r"^([^#\s{}][^{]*) \{$", linea)
        if m:
            linea = ", ".join("http://" + n.strip() for n in m.group(1).split(",")) + " {"
        sal.append(linea.replace(escucha + ":", "127.0.0.1:").replace("coolify-proxy:80", "127.0.0.1:9000"))
    for d, slug in sorted(puerto_de.items()):
        sal += [f"http://:{d.rsplit(':', 1)[1]} {{", f'\trespond "ISLA={slug}" 200', "}"]
    sal += ["http://:9000 {", '\trespond "COOLIFY" 200', "}"]
    print("\n".join(sal))
    return 0


def casos(conf):
    filas = []
    for i in conf["islas_lista"]:
        filas.append(f"{i['dominio']}|/|{'SIN_ISLA' if i.get('entrada') == 'tunel' else 'ISLA=' + i['slug']}")
        for p in (i.get("puertos") or {}).values():
            if p.get("dominio"):
                filas.append(f"{p['dominio']}|/|{'404' if p.get('solo_vpn') else 'ISLA=' + i['slug']}")
    if conf.get("islas_sitios_activo"):
        for s in conf.get("islas_sitios_islas") or []:
            filas.append(f"{s['dominio']}|{s['rutas'][0].replace('*', 'x')}|ISLA={s['isla']}")
            filas.append(f"{s['dominio']}|/|404")
        for r in conf.get("islas_sitios_reservados") or []:
            filas.append(f"{r}|/|404")
        if conf.get("islas_sitios_comodin"):
            filas.append(f"sonda-sin-sitio.{conf['islas_sitios_comodin'][2:]}|/|COOLIFY")
    filas.append("sonda-desconocido.invalid|/|SIN_ISLA")
    print("\n".join(filas))
    return 0


def verificar(salida):
    malos, n = [], 0
    for linea in leer(salida).splitlines():
        partes = linea.split("|")
        if len(partes) != 5:
            continue
        host, ruta, esperado, codigo, eco = partes
        n += 1
        if esperado.startswith("ISLA=") or esperado == "COOLIFY":
            ok = eco == esperado
        elif esperado == "404":
            ok = codigo == "404" and eco == ""
        else:
            ok = not eco.startswith("ISLA=")
        if not ok:
            malos.append(f"DESVIO host={host} ruta={ruta} esperado={esperado} codigo={codigo or '-'} eco={eco or '-'}")
    if n == 0:
        malos.append("DESVIO sin_casos")
    print("\n".join(malos) if malos else f"SONDAS_OK n={n}")
    return 1 if malos else 0


if __name__ == "__main__":
    orden, args = sys.argv[1], sys.argv[2:]
    if orden == "rutas":
        sys.exit(rutas(cargar(args[0]), cargar(args[1]), args[2]))
    if orden == "http":
        sys.exit(http(args[0], cargar(args[1]), args[2]))
    if orden == "casos":
        sys.exit(casos(cargar(args[0])))
    if orden == "verificar":
        sys.exit(verificar(args[0]))
    sys.exit(2)
```

### Tests de aceptación (crear `tests/islas-caddy-enrutamiento.bats`; la Tarea 2 le agrega tests al final)

```bash
#!/usr/bin/env bats
# Carril islas-caddy-enrutamiento (spec 2026-12-01-pruebas-faltantes §3.3). El Caddyfile COMPLETO del borde con la
# configuración real de Contabo (islas/*.yml + group_vars/contabo/vars.yml, sin secretos), ensamblado por el islas-caddy
# real (docker de stub), se prueba en un contenedor desechable con nombre propio del carril que se baja siempre.
# Sin Docker o sin la imagen el archivo FALLA (no hay skip silencioso); con CI=true la imagen se baja.
bats_require_minimum_version 1.5.0
load ayudante

R="$RAIZ/roles/islas"
B="$RAIZ/roles/borde"
S="$RAIZ/tests/stubs"
AYUDANTE="$RAIZ/tests/helpers/caddy-enrutamiento.py"
IMAGEN="caddy:$(sed -nE 's/^borde_imagen_version: "(.*)"$/\1/p' "$RAIZ/roles/borde/defaults/main.yml")"

setup_file() {
  docker info > /dev/null 2>&1 || {
    echo "DOCKER_NO_DISPONIBLE: este archivo necesita un dockerd local (correrlo fuera del sandbox)" >&3
    return 1
  }
  docker image inspect "$IMAGEN" > /dev/null 2>&1 ||
    { [[ ${CI:-} == true ]] && docker pull -q "$IMAGEN" > /dev/null; } || {
    echo "IMAGEN_NO_DISPONIBLE: falta $IMAGEN (en local no se descarga; con CI=true se baja)" >&3
    return 1
  }
}

setup() { NOMBRE="infra-contabo-islas-caddy-enrutamiento-$$-$BATS_TEST_NUMBER"; }
teardown() { docker rm -f "$NOMBRE" > /dev/null 2>&1 || true; }

# conf_contabo: JSON {islas_lista, islas_sitios_*} de Contabo, sin secretos ni VPN por par.
conf_contabo() {
  python3 -I -c 'import json, sys, yaml
c = yaml.safe_load(open(sys.argv[1]))
claves = ["islas_lista", "islas_sitios_activo", "islas_sitios_redirecciones", "islas_sitios_coolify",
          "islas_sitios_islas", "islas_sitios_reservados", "islas_sitios_comodin"]
print(json.dumps({k: c[k] for k in claves if k in c}))' "$(vars_contabo)"
}

# armar_caddyfile <dir>: Caddyfile del borde (plantilla del rol borde) con los bloques de TODAS las islas y los sitios,
# escritos entre las marcas por el islas-caddy de producción. tls internal: no cambia el enrutamiento.
armar_caddyfile() {
  local d=$1 conf slug tls='{"islas_caddy_tls": "tls internal", "islas_caddy_tls_solo_vpn": "tls internal"}'
  conf=$(conf_contabo) || return 1
  mkdir -p "$d/bloques" "$d/conf" "$d/respaldos"
  renderizar "$B/templates/Caddyfile.j2" "$d/Caddyfile" -e "@$B/defaults/main.yml" || return 1
  renderizar "$B/templates/global.caddy.j2" "$d/conf/global.caddy" -e "@$R/defaults/main.yml" \
    -e "@$B/defaults/main.yml" -i localhost, || return 1
  for slug in $(jq -r '.islas_lista[].slug' <<<"$conf"); do
    renderizar "$R/templates/isla.caddy.j2" "$d/bloques/$slug.caddy" -e "@$R/defaults/main.yml" -e "@$R/vars/main.yml" \
      -e "$conf" -e "$tls" -e "{\"isla\": $(jq -c --arg s "$slug" '.islas_lista[] | select(.slug == $s)' <<<"$conf")}" ||
      return 1
  done
  if [[ $(jq -r '.islas_sitios_activo // false' <<<"$conf") == true ]]; then
    renderizar "$R/templates/islas-sitios.caddy.j2" "$d/bloques/zz-sitios.caddy" -e "@$R/defaults/main.yml" \
      -e "$conf" -e "$tls" || return 1
  fi
  DOCKER_BIN="$S/islas-docker" STUB_CADDYFILE="$d/Caddyfile" STUB_DIR="$d" STUB_LOG="$d/llamadas.log" \
    ISLAS_CADDY_DIR="$d/bloques" ISLAS_CADDY_RESPALDOS="$d/respaldos" "$R/files/islas-caddy" aplicar > /dev/null || return 1
  printf '%s' "$conf" > "$d/conf.json"
}

adaptar() { # adaptar <dir>: caddy adapt del Caddyfile completo (con su import) → <dir>/adaptado.json
  docker run --name "$NOMBRE" --rm --pull never --network none -v "$1/Caddyfile:/etc/caddy/Caddyfile:ro" \
    -v "$1/conf:/etc/caddy/borde:ro" "$IMAGEN" caddy adapt --adapter caddyfile --config /etc/caddy/Caddyfile \
    > "$1/adaptado.json"
}

# portal_a_control <origen> <destino>: el bloque de portal (hefesto-studio.cl) pasa a apuntar al web de control (18002).
portal_a_control() {
  awk '/^hefesto-studio\.cl \{$/ {dentro = 1} dentro && /reverse_proxy 172\.31\.251\.1:18001 / {sub(/18001/, "18002")}
    /^}$/ {dentro = 0} {print}' "$1" > "$2"
}

@test "caddy adapt del Caddyfile completo de Contabo: cada Host de isla llega SOLO a puertos de su isla" {
  d="$BATS_TEST_TMPDIR/borde"
  armar_caddyfile "$d"
  grep -qxF '# BEGIN islas (infra-contabo, rol islas): no editar a mano' "$d/Caddyfile"
  grep -qx 'hefesto-studio.cl {' "$d/Caddyfile"
  grep -qx '\*.hefesto-studio.cl {' "$d/Caddyfile"
  run adaptar "$d"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run python3 -I "$AYUDANTE" rutas "$d/adaptado.json" "$d/conf.json" 172.31.251.1
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [[ ${lines[-1]} == RUTAS_OK\ n=* ]]
}

@test "romper y restaurar: el bloque de portal apuntando al puerto de control se detecta; repuesto, vuelve a OK" {
  d="$BATS_TEST_TMPDIR/borde"
  armar_caddyfile "$d"
  cp "$d/Caddyfile" "$d/Caddyfile.bueno"
  portal_a_control "$d/Caddyfile.bueno" "$d/Caddyfile.roto"
  run ! cmp -s "$d/Caddyfile.bueno" "$d/Caddyfile.roto"
  cat "$d/Caddyfile.roto" > "$d/Caddyfile"
  run adaptar "$d"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run python3 -I "$AYUDANTE" rutas "$d/adaptado.json" "$d/conf.json" 172.31.251.1
  [ "$status" -eq 1 ]
  grep -qxF 'VIOLACION host=hefesto-studio.cl dial=172.31.251.1:18002 isla_del_dial=control esperada=portal' <<<"$output"
  grep -qxF 'VIOLACION host=hefesto-studio.cl sin_ruta' <<<"$output"
  cat "$d/Caddyfile.bueno" > "$d/Caddyfile"
  run adaptar "$d"
  run python3 -I "$AYUDANTE" rutas "$d/adaptado.json" "$d/conf.json" 172.31.251.1
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "romper y restaurar: el comodín de Coolify apuntando a una isla se detecta" {
  d="$BATS_TEST_TMPDIR/borde"
  armar_caddyfile "$d"
  cp "$d/Caddyfile" "$d/Caddyfile.bueno"
  awk '/^\*\.hefesto-studio\.cl \{$/ {dentro = 1} dentro {sub(/coolify-proxy:80/, "172.31.251.1:18001")}
    /^}$/ {dentro = 0} {print}' "$d/Caddyfile.bueno" > "$d/Caddyfile.roto"
  cat "$d/Caddyfile.roto" > "$d/Caddyfile"
  run adaptar "$d"
  run python3 -I "$AYUDANTE" rutas "$d/adaptado.json" "$d/conf.json" 172.31.251.1
  [ "$status" -eq 1 ]
  grep -qxF 'VIOLACION host=*.hefesto-studio.cl dial=172.31.251.1:18001 isla_del_dial=portal esperada=ninguna' <<<"$output"
  cat "$d/Caddyfile.bueno" > "$d/Caddyfile"
  run adaptar "$d"
  run python3 -I "$AYUDANTE" rutas "$d/adaptado.json" "$d/conf.json" 172.31.251.1
  [ "$status" -eq 0 ]
}

@test "ningún contenedor del carril queda vivo" {
  run docker ps -a --filter "name=infra-contabo-islas-caddy-enrutamiento-" --format '{{.Names}}'
  [ "$status" -eq 0 ]
  [ -z "$output" ]
}
```

### Verificación

1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento 1 --rojo 'CI=true PATH=/usr/bin:$PATH bats tests/islas-caddy-enrutamiento.bats'` → falla.
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento 1 'CI=true PATH=/usr/bin:$PATH bats tests/islas-caddy-enrutamiento.bats'` → salida 0.
3. Commit: `git commit --only -- tests/helpers/caddy-enrutamiento.py tests/islas-caddy-enrutamiento.bats`.

Si `RUTAS_OK` no sale con la configuración real (por ejemplo, un dominio de isla que también reclama un sitio de Coolify),
**es un hallazgo**: el constructor no ajusta el ayudante para taparlo; lo registra con `verificar.sh` y lo reporta.

## Tarea 2: Caddy real con un eco por puerto: el Host de A responde ISLA=A (romper y restaurar)

### Tests de aceptación (agregar al final de `tests/islas-caddy-enrutamiento.bats`)

```bash
# servir <dir>: Caddy real (sin red) con el Caddyfile en http:// y cada puerto de isla cambiado por un eco que dice de qué
# isla es; una sonda por caso con nc (sin normalizar nada en el cliente). Salida: <dir>/sondas.txt.
servir() {
  local h="$1/http"
  mkdir -p "$h"
  python3 -I "$AYUDANTE" http "$1/Caddyfile" "$1/conf.json" 172.31.251.1 > "$h/Caddyfile" || return 1
  python3 -I "$AYUDANTE" casos "$1/conf.json" > "$h/casos" || return 1
  cat > "$h/sondas.sh" <<'EOF'
caddy start --config /p/Caddyfile --adapter caddyfile > /dev/null 2>&1 || { echo CADDY_NO_ARRANCA; exit 9; }
while IFS='|' read -r host ruta esperado; do
  resp=$({ printf 'GET %s HTTP/1.1\r\nHost: %s\r\nConnection: close\r\n\r\n' "$ruta" "$host"; sleep 0.3; } |
    nc -w 3 127.0.0.1 80)
  code=$(printf '%s\n' "$resp" | head -n 1 | cut -d' ' -f2)
  eco=$(printf '%s\n' "$resp" | grep -oE 'ISLA=[a-z0-9]+|COOLIFY' | head -n 1 || true)
  echo "$host|$ruta|$esperado|$code|$eco"
done < /p/casos
EOF
  docker run --name "$NOMBRE" --rm --pull never --network none -v "$h:/p:ro" "$IMAGEN" sh /p/sondas.sh > "$1/sondas.txt"
}

@test "Caddy real: cada Host de isla llega a SU eco; solo_vpn, reservados, túnel y lo desconocido nunca a una isla" {
  d="$BATS_TEST_TMPDIR/borde"
  armar_caddyfile "$d"
  run servir "$d"
  [ "$status" -eq 0 ] || { echo "$output"; cat "$d/sondas.txt"; false; }
  cat "$d/sondas.txt"
  [ "$(wc -l < "$d/sondas.txt")" -eq "$(wc -l < "$d/http/casos")" ]
  run python3 -I "$AYUDANTE" verificar "$d/sondas.txt"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qx 'hefesto-studio.cl|/|ISLA=portal|200|ISLA=portal' "$d/sondas.txt"
  grep -qx 'hooks.hefesto-studio.cl|/|ISLA=control|200|ISLA=control' "$d/sondas.txt"
  grep -qx 'maquetas.hefesto-studio.cl|/v/x|ISLA=portal|200|ISLA=portal' "$d/sondas.txt"
  grep -q '^sonda-desconocido\.invalid|/|SIN_ISLA|' "$d/sondas.txt"
  grep -qx 'sonda-sin-sitio.hefesto-studio.cl|/|COOLIFY|200|COOLIFY' "$d/sondas.txt"
}

@test "romper y restaurar en Caddy real: con portal apuntando a control, hefesto-studio.cl responde ISLA=control (DESVIO)" {
  d="$BATS_TEST_TMPDIR/borde"
  armar_caddyfile "$d"
  cp "$d/Caddyfile" "$d/Caddyfile.bueno"
  portal_a_control "$d/Caddyfile.bueno" "$d/Caddyfile.roto"
  cat "$d/Caddyfile.roto" > "$d/Caddyfile"
  run servir "$d"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  run python3 -I "$AYUDANTE" verificar "$d/sondas.txt"
  [ "$status" -eq 1 ]
  grep -qxF 'DESVIO host=hefesto-studio.cl ruta=/ esperado=ISLA=portal codigo=200 eco=ISLA=control' <<<"$output"
  cat "$d/Caddyfile.bueno" > "$d/Caddyfile"
  rm -rf "$d/http"
  run servir "$d"
  run python3 -I "$AYUDANTE" verificar "$d/sondas.txt"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}
```

### Verificación

1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento 2 --rojo 'CI=true PATH=/usr/bin:$PATH bats -f "Caddy real" tests/islas-caddy-enrutamiento.bats'` → falla.
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento 2 'CI=true PATH=/usr/bin:$PATH bats tests/islas-caddy-enrutamiento.bats'` → salida 0.
3. Commit: `git commit --only -- tests/islas-caddy-enrutamiento.bats`.

Igual que en la Tarea 1: un caso real que no cumpla es un hallazgo que se reporta, no se tapa.

## Tarea 3: sonda en vivo `islas-enrutamiento` (texto del Caddyfile + curl --resolve al borde)

### Tests de aceptación (crear `tests/islas-enrutamiento.bats`; la Tarea 4 le agrega tests al final)

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load ayudante

# Carril islas-caddy-enrutamiento, sonda EN VIVO (spec §3.3): islas-enrutamiento lee el Caddyfile del borde y llama a
# curl --resolve <dominio>:443:<borde>. Aquí con un Caddyfile de prueba y un curl de stub que registra su argv con NUL.
# También la propiedad del ayudante de CI sobre un JSON de caddy adapt hecho a mano (sin docker).

R="$RAIZ/roles/islas"
S="$RAIZ/tests/stubs"
SONDA="$R/files/islas-enrutamiento"
AYUDANTE="$RAIZ/tests/helpers/caddy-enrutamiento.py"

setup() {
  export CURL_BIN="$S/enrutamiento-curl" STUB_ARGV_DIR="$BATS_TEST_TMPDIR/argv" STUB_CODIGOS="$BATS_TEST_TMPDIR/codigos"
  mkdir -p "$STUB_ARGV_DIR"
  CF="$BATS_TEST_TMPDIR/Caddyfile"
  cat > "$CF" <<'EOF'
import /etc/caddy/borde/global.caddy

# BEGIN islas (infra-contabo, rol islas): no editar a mano
portal.test {
	reverse_proxy 172.31.251.1:18001 {
		header_up X-Real-IP {client_ip}
	}
}
hooks.test {
	reverse_proxy 172.31.251.1:18002 {
		header_up X-Real-IP {client_ip}
	}
}
n8n.test {
	@fuera_de_vpn not remote_ip 10.77.0.0/24
	respond @fuera_de_vpn 404
	reverse_proxy 172.31.251.1:18003 {
		header_up X-Real-IP {client_ip}
	}
}
maquetas.test {
	@rutas path /v/*
	handle @rutas {
		reverse_proxy 172.31.251.1:18001 {
			header_up X-Real-IP {client_ip}
		}
	}
	respond 404
}
reservado.test {
	respond 404
}
*.zona.test {
	reverse_proxy coolify-proxy:80 {
		header_up X-Real-IP {client_ip}
	}
}
# END islas (infra-contabo, rol islas)
EOF
  cat > "$BATS_TEST_TMPDIR/e.conf" <<EOF
# conf de prueba
borde 172.31.251.2
escucha 172.31.251.1
caddyfile $CF
sitio portal.test portal 18001
sitio hooks.test control 18002
vpn n8n.test
sitio n8n.test control 18003
sitio maquetas.test portal 18001
reservado reservado.test
desconocido sonda-desconocido.invalid
desconocido sonda-sin-sitio.zona.test
EOF
  printf '%s\n' 'portal.test 200' 'hooks.test 302' 'n8n.test 404' 'maquetas.test 404' 'reservado.test 404' \
    'sonda-desconocido.invalid 000' 'sonda-sin-sitio.zona.test 404' > "$STUB_CODIGOS"
}
sondear() { run "$SONDA" "$BATS_TEST_TMPDIR/e.conf"; }
codigo() { sed -i "s/^$1 .*/$1 $2/" "$STUB_CODIGOS"; }

@test "vivo: texto y respuestas en orden: ENRUTAMIENTO_OK y salida 0" {
  sondear
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "${lines[-1]}" = "ENRUTAMIENTO_OK n=8" ]
}

@test "romper y restaurar el texto: portal apuntando al puerto de control es ROTO (1); repuesto, OK" {
  cp "$CF" "$CF.bueno"
  sed -i '0,/172\.31\.251\.1:18001/s//172.31.251.1:18002/' "$CF"
  sondear
  [ "$status" -eq 1 ]
  grep -qx 'ROTO  texto host=portal.test destino=172.31.251.1:18002 esperada=portal' <<<"$output"
  grep -qx 'ROTO  texto host=portal.test sin_bloque' <<<"$output"
  [[ ${lines[-1]} == ENRUTAMIENTO_ROTO\ n=* ]]
  cat "$CF.bueno" > "$CF"
  sondear
  [ "$status" -eq 0 ]
}

@test "romper: el comodín de Coolify o un bloque fuera de las marcas que llega a una isla es ROTO" {
  cp "$CF" "$CF.bueno"
  sed -i 's/coolify-proxy:80/172.31.251.1:18001/' "$CF"
  sondear
  [ "$status" -eq 1 ]
  grep -qx 'ROTO  texto host=\*.zona.test destino=172.31.251.1:18001 esperada=ninguna' <<<"$output"
  cat "$CF.bueno" > "$CF"
  printf 'http://otro.test {\n\treverse_proxy 172.31.251.1:18002\n}\n' >> "$CF"
  sondear
  [ "$status" -eq 1 ]
  grep -qx 'ROTO  texto host=otro.test destino=172.31.251.1:18002 esperada=ninguna' <<<"$output"
}

@test "romper y restaurar las respuestas: reservado, solo_vpn o desconocido con 2xx/3xx es ROTO" {
  codigo reservado.test 200
  sondear
  [ "$status" -eq 1 ]
  grep -qx 'ROTO  curl reservado host=reservado.test codigo=200 esperado=404' <<<"$output"
  codigo reservado.test 404
  codigo n8n.test 200
  sondear
  [ "$status" -eq 1 ]
  grep -qx 'ROTO  curl vpn host=n8n.test codigo=200 esperado=404' <<<"$output"
  codigo n8n.test 404
  codigo sonda-desconocido.invalid 301
  sondear
  [ "$status" -eq 1 ]
  grep -qx 'ROTO  curl desconocido host=sonda-desconocido.invalid codigo=301 esperado=000|404' <<<"$output"
  codigo sonda-desconocido.invalid 404
  sondear
  [ "$status" -eq 0 ]
}

@test "vivo: el borde que no responde por un dominio de isla, o el Caddyfile ilegible, dan INCONCLUSO (2), nunca OK" {
  codigo hooks.test 000
  sondear
  [ "$status" -eq 2 ]
  grep -qx 'INCONCLUSO curl sitio host=hooks.test codigo=000' <<<"$output"
  [[ ${lines[-1]} == ENRUTAMIENTO_INCONCLUSO\ n=1 ]]
  codigo hooks.test 302
  chmod 0000 "$CF"
  if [[ $EUID -ne 0 ]]; then
    sondear
    [ "$status" -eq 2 ]
    grep -qx 'INCONCLUSO texto caddyfile_ilegible' <<<"$output"
  fi
  chmod 0644 "$CF"
}

@test "conf inválida: salida 3 y ni una llamada a curl" {
  local mala
  for mala in 'borde 172.31.251' 'escucha x' 'caddyfile relativo/Caddyfile' 'sitio Portal.test portal 18001' \
    'sitio portal.test Portal 18001' 'sitio portal.test portal 70000' 'sitio portal.test portal 18001,x' \
    'vpn *.zona.test' 'desconocido sonda;rm.test' 'raro portal.test' 'reservado reservado.test extra' \
    'sitio hooks.test portal 18001'; do
    rm -f "$STUB_ARGV_DIR"/*
    { cat "$BATS_TEST_TMPDIR/e.conf"; printf '%s\n' "$mala"; } > "$BATS_TEST_TMPDIR/m.conf"
    run "$SONDA" "$BATS_TEST_TMPDIR/m.conf"
    [ "$status" -eq 3 ] || { echo "no rechazó: $mala"; false; }
    [ "$output" = "ENRUTAMIENTO_CONF_INVALIDA linea=13" ] || { echo "$mala: $output"; false; }
    [ -z "$(ls -A "$STUB_ARGV_DIR")" ]
  done
  grep -v '^borde ' "$BATS_TEST_TMPDIR/e.conf" > "$BATS_TEST_TMPDIR/m.conf"
  run "$SONDA" "$BATS_TEST_TMPDIR/m.conf"
  [ "$status" -eq 3 ]
  run "$SONDA" --validar "$BATS_TEST_TMPDIR/e.conf"
  [ "$status" -eq 0 ]
  [ "$output" = "ENRUTAMIENTO_CONF_OK n=11" ]
}

@test "argv de curl (NUL): cada argumento por separado, --resolve al borde y la URL después de --" {
  sondear
  [ "$status" -eq 0 ]
  [ "$(ls -A "$STUB_ARGV_DIR" | wc -l)" -eq 8 ]
  mapfile -d '' a < "$STUB_ARGV_DIR/1"
  [ "${#a[@]}" -eq 14 ]
  esperado=(--silent --output /dev/null --write-out '%{http_code}' --max-time 10 --insecure --proto =https
    --resolve portal.test:443:172.31.251.2 -- https://portal.test/)
  [ "${a[*]}" = "${esperado[*]}" ]
  local i
  for i in "${!esperado[@]}"; do [ "${a[$i]}" = "${esperado[$i]}" ] || { echo "argv[$i]=${a[$i]}"; false; }; done
}

# --- el ayudante de CI sobre un JSON de caddy adapt hecho a mano --------------------------------------------------

json_rutas() { # json_rutas <dial de portal> <dial del comodín>
  cat <<EOF
{"apps": {"http": {"servers": {"srv0": {"routes": [
 {"match": [{"host": ["portal.test"]}], "handle": [{"handler": "subroute", "routes": [{"handle": [
   {"handler": "reverse_proxy", "upstreams": [{"dial": "$1"}]}]}]}]},
 {"match": [{"host": ["hooks.test"]}], "handle": [{"handler": "subroute", "routes": [{"handle": [
   {"handler": "reverse_proxy", "upstreams": [{"dial": "172.31.251.1:18002"}]}]}]}]},
 {"match": [{"host": ["*.zona.test"]}], "handle": [{"handler": "subroute", "routes": [{"handle": [
   {"handler": "reverse_proxy", "upstreams": [{"dial": "$2"}]}]}]}]}]}}}}}
EOF
}

@test "ayudante rutas: detecta Host de A hacia B, comodín hacia una isla, puerto desconocido y dominio sin ruta" {
  echo '{"islas_lista": [{"slug": "portal", "entrada": "borde", "puerto": 18001, "dominio": "portal.test"},
    {"slug": "control", "entrada": "borde", "puerto": 18002, "dominio": "hooks.test"}]}' > "$BATS_TEST_TMPDIR/conf.json"
  json_rutas 172.31.251.1:18001 coolify-proxy:80 > "$BATS_TEST_TMPDIR/a.json"
  run python3 -I "$AYUDANTE" rutas "$BATS_TEST_TMPDIR/a.json" "$BATS_TEST_TMPDIR/conf.json" 172.31.251.1
  [ "$status" -eq 0 ]
  [ "$output" = "RUTAS_OK n=3" ]
  json_rutas 172.31.251.1:18002 172.31.251.1:18001 > "$BATS_TEST_TMPDIR/a.json"
  run python3 -I "$AYUDANTE" rutas "$BATS_TEST_TMPDIR/a.json" "$BATS_TEST_TMPDIR/conf.json" 172.31.251.1
  [ "$status" -eq 1 ]
  [ "$output" = "VIOLACION host=portal.test dial=172.31.251.1:18002 isla_del_dial=control esperada=portal
VIOLACION host=*.zona.test dial=172.31.251.1:18001 isla_del_dial=portal esperada=ninguna
VIOLACION host=portal.test sin_ruta" ]
  json_rutas 172.31.251.1:18099 coolify-proxy:80 > "$BATS_TEST_TMPDIR/a.json"
  run python3 -I "$AYUDANTE" rutas "$BATS_TEST_TMPDIR/a.json" "$BATS_TEST_TMPDIR/conf.json" 172.31.251.1
  [ "$status" -eq 1 ]
  grep -qxF 'VIOLACION host=portal.test dial=172.31.251.1:18099 isla_del_dial=desconocida esperada=portal' <<<"$output"
}
```

### Stub (crear `tests/stubs/enrutamiento-curl`, 0755)

```bash
#!/usr/bin/env bash
# Stub de curl para islas-enrutamiento: argv a STUB_ARGV_DIR/<n> con separador NUL (nunca "$*") e imprime el código que
# STUB_CODIGOS asigna al dominio de --resolve (líneas «dominio código»); 000 y salida 35 si no está o es 000.
set -u
d=${STUB_ARGV_DIR:?}
n=$(($(find "$d" -maxdepth 1 -type f | wc -l) + 1))
# Sin argumentos el archivo queda VACÍO (printf con cero argumentos escribiría igual un NUL).
if (($#)); then printf '%s\0' "$@" > "$d/$n"; else : > "$d/$n"; fi
dominio=""
while (($#)); do
  if [[ $1 == --resolve ]]; then dominio=${2%%:*}; break; fi
  shift
done
codigo=$(awk -v d="$dominio" '$1 == d {print $2; exit}' "${STUB_CODIGOS:?}")
codigo=${codigo:-000}
printf '%s' "$codigo"
[[ $codigo == 000 ]] && exit 35
exit 0
```

### Implementación de referencia (`roles/islas/files/islas-enrutamiento`, 0755)

```bash
#!/usr/bin/env bash
# islas-enrutamiento [--validar] <conf>: sonda EN VIVO del borde (spec 2026-12-01-pruebas-faltantes §3.3, carril
# islas-caddy-enrutamiento). Corre con DynamicUser (sin privilegios; una isla no puede: ISLAS-EGRESO le cierra 172.16/12).
#   borde <ip> | escucha <ip> | caddyfile <ruta>        (una vez cada uno)
#   sitio <dominio> <isla> <puerto>[,<puerto>…]           Host de isla: sus reverse_proxy a <escucha> SOLO a esos puertos
#   vpn <dominio> | reservado <dominio>                   desde el host tiene que dar 404
#   desconocido <dominio>                                 000 (sin certificado para ese SNI) o 404; nunca 2xx/3xx
# 1) Texto: todo `reverse_proxy <escucha>:<p>` del Caddyfile, dentro o fuera de las marcas, cae en un puerto de la isla
#    dueña del Host de su bloque; un Host que no es de isla no llega a ninguna; cada sitio tiene su bloque.
# 2) curl --resolve <dominio>:443:<borde> (la IP pública da 000 siempre: el 443 solo acepta a Cloudflare).
# Salida 0 ENRUTAMIENTO_OK n=<curl> | 1 ENRUTAMIENTO_ROTO n=<N> | 2 ENRUTAMIENTO_INCONCLUSO n=<N> |
# 3 ENRUTAMIENTO_CONF_INVALIDA linea=<n> (nada se prueba).
set -uo pipefail
export LC_ALL=C
CURL="${CURL_BIN:-curl}"
ESPERA="${ISLAS_ENRUTAMIENTO_ESPERA:-10}"
re_octeto='(25[0-5]|2[0-4][0-9]|1[0-9][0-9]|[1-9]?[0-9])'
re_ip="^$re_octeto(\\.$re_octeto){3}\$"
re_dominio='^([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z][a-z0-9-]{0,62}$'
re_isla='^[a-z][a-z0-9]{2,19}$'
re_puertos='^[1-9][0-9]{0,4}(,[1-9][0-9]{0,4})*$'
re_ruta='^/[A-Za-z0-9_./@-]{1,255}$'

invalida() { echo "ENRUTAMIENTO_CONF_INVALIDA linea=$1"; exit 3; }

solo_validar=0
if [[ ${1:-} == --validar ]]; then solo_validar=1; shift; fi
conf=${1:-}
[[ $# -eq 1 && -f $conf && -r $conf ]] || invalida 0

BORDE="" ESCUCHA="" CADDYFILE=""
declare -A isla_de=() permitidos=()
sitios=() vpns=() reservados=() desconocidos=()
n=0 lineas=0
while IFS= read -r linea || [[ -n $linea ]]; do
  n=$((n + 1))
  [[ -z ${linea//[[:space:]]/} || $linea == \#* ]] && continue
  read -r -a c <<<"$linea"
  case ${c[0]} in
    borde | escucha)
      [[ ${#c[@]} -eq 2 && ${c[1]} =~ $re_ip ]] || invalida "$n"
      if [[ ${c[0]} == borde ]]; then [[ -z $BORDE ]] || invalida "$n"; BORDE=${c[1]}
      else [[ -z $ESCUCHA ]] || invalida "$n"; ESCUCHA=${c[1]}; fi
      ;;
    caddyfile) [[ ${#c[@]} -eq 2 && ${c[1]} =~ $re_ruta && ${c[1]} != *..* && -z $CADDYFILE ]] || invalida "$n"
      CADDYFILE=${c[1]} ;;
    sitio)
      [[ ${#c[@]} -eq 4 && ${c[1]} =~ $re_dominio && ${c[2]} =~ $re_isla && ${c[3]} =~ $re_puertos ]] || invalida "$n"
      for p in ${c[3]//,/ }; do ((p <= 65535)) || invalida "$n"; done
      if [[ -n ${isla_de[${c[1]}]:-} ]]; then
        [[ ${isla_de[${c[1]}]} == "${c[2]}" ]] || invalida "$n"
      else
        isla_de[${c[1]}]=${c[2]}
        sitios+=("${c[1]}")
      fi
      permitidos[${c[1]}]="${permitidos[${c[1]}]:- } ${c[3]//,/ } "
      ;;
    vpn | reservado | desconocido)
      [[ ${#c[@]} -eq 2 && ${c[1]} =~ $re_dominio ]] || invalida "$n"
      case ${c[0]} in
        vpn) vpns+=("${c[1]}") ;;
        reservado) reservados+=("${c[1]}") ;;
        desconocido) desconocidos+=("${c[1]}") ;;
      esac
      ;;
    *) invalida "$n" ;;
  esac
  lineas=$((lineas + 1))
done <"$conf"
[[ -n $BORDE && -n $ESCUCHA && -n $CADDYFILE ]] || invalida 0

if ((solo_validar)); then
  echo "ENRUTAMIENTO_CONF_OK n=$lineas"
  exit 0
fi

rotos=0 inconclusos=0
roto() { printf 'ROTO  %s\n' "$*"; rotos=$((rotos + 1)); }
inconcluso() { printf 'INCONCLUSO %s\n' "$*"; inconclusos=$((inconclusos + 1)); }

# 1) Texto del Caddyfile en vivo.
declare -A cubierto=()
if [[ -f $CADDYFILE && -r $CADDYFILE ]]; then
  actuales=()
  while IFS= read -r l || [[ -n $l ]]; do
    if [[ $l =~ ^([^#[:space:]{}][^{]*)\ \{$ ]]; then
      actuales=()
      IFS=',' read -r -a crudos <<<"${BASH_REMATCH[1]}"
      for h in "${crudos[@]}"; do
        h=${h//[[:space:]]/}
        h=${h#http://}
        h=${h#https://}
        actuales+=("${h,,}")
      done
    elif [[ $l == '}' ]]; then
      actuales=()
    elif [[ $l =~ ^[[:space:]]+reverse_proxy[[:space:]]+([^[:space:]]+)([[:space:]]+\{)?$ ]]; then
      destino=${BASH_REMATCH[1]}
      [[ $destino == "$ESCUCHA:"* ]] || continue
      puerto=${destino#"$ESCUCHA:"}
      ((${#actuales[@]} > 0)) || { roto "texto host=- destino=$destino esperada=ninguna"; continue; }
      for h in "${actuales[@]}"; do
        if [[ -z ${isla_de[$h]:-} ]]; then
          roto "texto host=$h destino=$destino esperada=ninguna"
        elif [[ ${permitidos[$h]} == *" $puerto "* ]]; then
          cubierto[$h]=1
        else
          roto "texto host=$h destino=$destino esperada=${isla_de[$h]}"
        fi
      done
    fi
  done <"$CADDYFILE"
  for h in "${sitios[@]}"; do
    [[ -n ${cubierto[$h]:-} ]] || roto "texto host=$h sin_bloque"
  done
else
  inconcluso "texto caddyfile_ilegible"
fi

# 2) curl --resolve al borde. El dominio va en argumentos propios; la URL después de --.
codigo_de() {
  local c
  c=$("$CURL" --silent --output /dev/null --write-out '%{http_code}' --max-time "$ESPERA" --insecure --proto =https \
    --resolve "$1:443:$BORDE" -- "https://$1/" </dev/null 2>/dev/null) || true
  [[ $c =~ ^[0-9]{3}$ ]] || c=000
  printf '%s' "$c"
}
pedidos=0
for h in "${sitios[@]}"; do
  c=$(codigo_de "$h"); pedidos=$((pedidos + 1))
  if [[ $c == 000 ]]; then inconcluso "curl sitio host=$h codigo=$c"; else printf 'ok    curl sitio host=%s codigo=%s\n' "$h" "$c"; fi
done
for clase in vpn reservado; do
  if [[ $clase == vpn ]]; then lista=("${vpns[@]}"); else lista=("${reservados[@]}"); fi
  for h in "${lista[@]}"; do
    c=$(codigo_de "$h"); pedidos=$((pedidos + 1))
    if [[ $c == 404 ]]; then printf 'ok    curl %s host=%s codigo=404\n' "$clase" "$h"
    else roto "curl $clase host=$h codigo=$c esperado=404"; fi
  done
done
for h in "${desconocidos[@]}"; do
  c=$(codigo_de "$h"); pedidos=$((pedidos + 1))
  if [[ $c == 000 || $c == 404 ]]; then printf 'ok    curl desconocido host=%s codigo=%s\n' "$h" "$c"
  else roto "curl desconocido host=$h codigo=$c esperado=000|404"; fi
done

if ((rotos > 0)); then echo "ENRUTAMIENTO_ROTO n=$rotos"; exit 1; fi
if ((inconclusos > 0)); then echo "ENRUTAMIENTO_INCONCLUSO n=$inconclusos"; exit 2; fi
echo "ENRUTAMIENTO_OK n=$pedidos"
exit 0
```

(Con `set -u`, `"${vpns[@]}"` vacío es válido en bash ≥ 4.4; el servidor es Ubuntu/Debian actual.)

### Verificación

1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento 3 --rojo 'PATH=/usr/bin:$PATH bats tests/islas-enrutamiento.bats'` → falla.
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento 3 'PATH=/usr/bin:$PATH bats tests/islas-enrutamiento.bats'` → salida 0.
3. Demostración de que la prueba detecta: con la sonda «arreglada» para no reportar nada roto, la suite falla:
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento 3 --rojo 'cp roles/islas/files/islas-enrutamiento /tmp/ie.bak && sed -i "s/^if ((rotos > 0)); then/if false; then/" roles/islas/files/islas-enrutamiento; PATH=/usr/bin:$PATH bats -f "romper" tests/islas-enrutamiento.bats; rc=$?; cp /tmp/ie.bak roles/islas/files/islas-enrutamiento; exit $rc'`
   → falla, y `git diff --quiet roles/islas/files/islas-enrutamiento` queda limpio.
4. Commit: `git commit --only -- roles/islas/files/islas-enrutamiento tests/stubs/enrutamiento-curl tests/islas-enrutamiento.bats`.

## Tarea 4: conf, unidad DynamicUser, timer apagado, rol y shellcheck

### Tests de aceptación (agregar al final de `tests/islas-enrutamiento.bats`)

```bash
# --- rol ---------------------------------------------------------------------------------------------------------

PORTAL='{"slug": "portal", "entrada": "borde", "uid": 2101, "puerto": 18001, "subred": "10.210.1.0/24", "dominio": "portal.test"}'
CONTROL='{"slug": "control", "entrada": "borde", "uid": 2102, "puerto": 18002, "subred": "10.210.2.0/24", "dominio": "hooks.test",
  "puertos": {"editor": {"puerto": 18003, "dominio": "n8n.test", "solo_vpn": true}, "postgres": {"puerto": 18004}}}'
CALIFY='{"slug": "calify", "entrada": "tunel", "uid": 2110, "puerto": 18010, "subred": "10.210.10.0/24", "dominio": "api.test",
  "puertos": {"admin": {"puerto": 18011, "dominio": "admin.test", "solo_vpn": true}}}'

@test "conf: sitios por puerto con dominio (sin la web de túnel), solo_vpn, maquetas, reservados y desconocidos" {
  renderizar "$R/templates/enrutamiento.conf.j2" "$BATS_TEST_TMPDIR/c" -e "@$R/defaults/main.yml" \
    -e "{\"islas_lista\": [$PORTAL, $CONTROL, $CALIFY], \"islas_sitios_activo\": true,
      \"islas_sitios_islas\": [{\"dominio\": \"maquetas.test\", \"isla\": \"portal\", \"rutas\": [\"/v/*\"]}],
      \"islas_sitios_reservados\": [\"reservado.test\"], \"islas_sitios_comodin\": \"*.zona.test\"}"
  run grep -v '^#' "$BATS_TEST_TMPDIR/c"
  [ "$output" = "borde 172.31.251.2
escucha 172.31.251.1
caddyfile /srv/borde/Caddyfile
sitio portal.test portal 18001
sitio hooks.test control 18002
vpn n8n.test
sitio n8n.test control 18003
vpn admin.test
sitio admin.test calify 18011
sitio maquetas.test portal 18001
reservado reservado.test
desconocido sonda-desconocido.invalid
desconocido sonda-sin-sitio.zona.test" ]
  run "$SONDA" --validar "$BATS_TEST_TMPDIR/c"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "unidad: DynamicUser sin capacidades, solo al borde, solo lectura, aviso por OnFailure; timer apagado" {
  renderizar "$R/templates/islas-enrutamiento.service.j2" "$BATS_TEST_TMPDIR/s" -e "@$R/defaults/main.yml"
  s=$(cat "$BATS_TEST_TMPDIR/s")
  local l
  for l in 'Type=oneshot' 'DynamicUser=yes' 'ExecStart=/usr/local/sbin/islas-enrutamiento /etc/islas/enrutamiento.conf' \
    'OnFailure=islas-prueba-fallida@%n.service' 'CapabilityBoundingSet=' 'NoNewPrivileges=yes' 'ProtectSystem=strict' \
    'ProtectHome=yes' 'PrivateTmp=yes' 'RestrictAddressFamilies=AF_INET AF_INET6' 'IPAddressDeny=any' \
    'IPAddressAllow=172.31.251.2/32'; do
    grep -qxF "$l" <<<"$s" || { echo "falta: $l"; false; }
  done
  run ! grep -qE '^(User|AmbientCapabilities|ReadWritePaths)=' <<<"$s"
  renderizar "$R/templates/islas-enrutamiento.timer.j2" "$BATS_TEST_TMPDIR/t" -e "@$R/defaults/main.yml"
  grep -qx 'OnCalendar=\*-\*-\* 04:00:00' "$BATS_TEST_TMPDIR/t"
  grep -qx 'islas_enrutamiento_activo: false' "$R/defaults/main.yml"
  grep -qx 'islas_enrutamiento_caddyfile: /srv/borde/Caddyfile' "$R/defaults/main.yml"
  run python3 -I - "$R/tasks/main.yml" <<'PY'
import sys, yaml
tareas = yaml.safe_load(open(sys.argv[1]))
bloque = next(t for t in tareas if t.get("name") == "Instalar las islas")["block"]
por_nombre = {t["name"]: t for t in bloque}
p = por_nombre["Instalar la sonda de enrutamiento del borde"]["ansible.builtin.copy"]
assert p["dest"] == "/usr/local/sbin/islas-enrutamiento" and p["mode"] == "0755", p
c = por_nombre["Conf de la sonda de enrutamiento"]["ansible.builtin.template"]
assert c["dest"] == "/etc/islas/enrutamiento.conf" and c["mode"] == "0644", c
assert c["validate"] == "/usr/local/sbin/islas-enrutamiento --validar %s", c
u = por_nombre["Unidades de la sonda de enrutamiento"]
assert set(u["loop"]) == {"islas-enrutamiento.service", "islas-enrutamiento.timer"}, u
t = por_nombre["Timer de enrutamiento (solo con islas_enrutamiento_activo)"]["ansible.builtin.systemd_service"]
assert t["name"] == "islas-enrutamiento.timer", t
assert "islas_enrutamiento_activo" in str(t["enabled"]) and "islas_enrutamiento_activo" in str(t["state"]), t
print("ok")
PY
  [ "$status" -eq 0 ] || { echo "$output"; false; }
}

@test "shellcheck: la sonda y su stub están en SCRIPTS_SH y pasan" {
  grep -q 'roles/islas/files/islas-enrutamiento' "$RAIZ/Makefile"
  shellcheck -x "$R/files/islas-enrutamiento" "$S/enrutamiento-curl"
}
```

### Qué escribir

- `roles/islas/defaults/main.yml`, junto a los interruptores de `islas-aislamiento-vivo`:
  ```yaml
  # Sonda del borde en vivo (DynamicUser, sin privilegios): texto del Caddyfile y curl --resolve al borde. Apagada por
  # omisión. La ruta es la del rol borde ({{ borde_dir }}/Caddyfile): cambiar las dos juntas.
  islas_enrutamiento_activo: false
  islas_enrutamiento_calendario: "*-*-* 04:00:00"
  islas_enrutamiento_caddyfile: /srv/borde/Caddyfile
  ```
- `roles/islas/templates/enrutamiento.conf.j2`:
  ```jinja
  # Gestionado por Ansible (infra-contabo, rol islas). Lo lee islas-enrutamiento (DynamicUser, sin privilegios).
  borde {{ islas_ip_borde }}
  escucha {{ islas_ip_escucha }}
  caddyfile {{ islas_enrutamiento_caddyfile }}
  {% for p in islas_puertos_todos | selectattr('dominio') %}
  {%   if p.solo_vpn %}
  vpn {{ p.dominio }}
  {%   endif %}
  sitio {{ p.dominio }} {{ p.slug }} {{ p.puerto }}
  {% endfor %}
  {% if islas_sitios_activo | bool %}
  {%   for s in islas_sitios_islas %}
  sitio {{ s.dominio }} {{ s.isla }} {{ (islas_lista | selectattr('slug', 'equalto', s.isla) | first).puerto }}
  {%   endfor %}
  {%   for r in islas_sitios_reservados %}
  reservado {{ r }}
  {%   endfor %}
  {% endif %}
  desconocido sonda-desconocido.invalid
  {% if islas_sitios_activo | bool and islas_sitios_comodin %}
  desconocido sonda-sin-sitio.{{ islas_sitios_comodin[2:] }}
  {% endif %}
  ```
- `roles/islas/templates/islas-enrutamiento.service.j2`:
  ```ini
  # Gestionado por Ansible (infra-contabo, rol islas).
  [Unit]
  Description=Sonda en vivo del enrutamiento del borde (Host de una isla nunca a otra)
  OnFailure=islas-prueba-fallida@%n.service

  [Service]
  Type=oneshot
  DynamicUser=yes
  ExecStart=/usr/local/sbin/islas-enrutamiento /etc/islas/enrutamiento.conf
  CapabilityBoundingSet=
  NoNewPrivileges=yes
  ProtectSystem=strict
  ProtectHome=yes
  PrivateTmp=yes
  RestrictAddressFamilies=AF_INET AF_INET6
  # Solo el borde en la red de las islas: la sonda no puede hablar con nada más.
  IPAddressDeny=any
  IPAddressAllow={{ islas_ip_borde }}/32
  ```
- `roles/islas/templates/islas-enrutamiento.timer.j2`: como `islas-aislamiento@.timer.j2`, con
  `Description=Sonda en vivo del enrutamiento del borde` y `OnCalendar={{ islas_enrutamiento_calendario }}`.
- `roles/islas/tasks/main.yml`, en el bloque «Instalar las islas», después de las tareas de `islas-aislamiento-vivo` y
  **después** de «Aplicar los bloques de las islas en el Caddyfile del borde»: «Instalar la sonda de enrutamiento del
  borde» (`copy` → `/usr/local/sbin/islas-enrutamiento`, root 0755); «Conf de la sonda de enrutamiento» (`template` →
  `/etc/islas/enrutamiento.conf`, root:root 0644, `validate: /usr/local/sbin/islas-enrutamiento --validar %s`);
  «Unidades de la sonda de enrutamiento» (loop service y timer → `/etc/systemd/system/`, `register`) + `daemon_reload` si
  cambiaron; «Timer de enrutamiento (solo con islas_enrutamiento_activo)» (`systemd_service`,
  `name: islas-enrutamiento.timer`, `enabled`/`state` según el interruptor, `ignore_errors: "{{ ansible_check_mode }}"`).
- `Makefile` `SCRIPTS_SH`: agregar `roles/islas/files/islas-enrutamiento`.

### Verificación

1. Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento 4 --rojo 'PATH=/usr/bin:$PATH bats -f "conf:|unidad:|shellcheck" tests/islas-enrutamiento.bats'` → falla.
2. Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento 4 'PATH=/usr/bin:$PATH bats tests/islas-enrutamiento.bats tests/islas-aislamiento.bats'` → salida 0.
3. Commit: `git commit --only -- roles/islas/defaults/main.yml roles/islas/tasks/main.yml roles/islas/templates/enrutamiento.conf.j2 roles/islas/templates/islas-enrutamiento.service.j2 roles/islas/templates/islas-enrutamiento.timer.j2 Makefile tests/islas-enrutamiento.bats`.

## Final

1. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento final 'make shellcheck'` → salida 0.
2. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento final 'uvx --from yamllint yamllint -s roles/islas'` → salida 0.
3. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento final 'uvx ruff check tests/helpers/caddy-enrutamiento.py'` → salida 0.
4. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento final 'make secretos'` → `no leaks found`, salida 0.
5. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento final 'CI=true PATH=/usr/bin:$PATH bats tests/islas-enrutamiento.bats tests/islas-caddy-enrutamiento.bats tests/islas-aislamiento.bats tests/islas.bats tests/islas-ip-cliente.bats tests/borde.bats tests/estructura.bats'` → salida 0.
6. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento final 'red-team-fuzzer .'` → salida 0.
7. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh islas-caddy-enrutamiento final 'universal-pattern-detector --with-semgrep .'` → salida 0.

Lo preexistente fuera de los archivos del carril no se corrige: se anota con archivo:línea.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-islas-caddy-enrutamiento`. Antes: comprobar la
  **Precondición** (si falla, parar y reportar), `/home/cesar/Dev/scripts/sesion estado .`, `git status`,
  `git log --oneline -3`.
- TDD por tarea con `verificar.sh` (rojo, verde) y `git commit --only -- <rutas>`. Nunca `git add -A`, `reset`, `checkout`
  ajeno, push, merge ni PR. Commits en español, sin atribución a IA.
- **Prohibido** tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO`. **No anidar** `~/bin/carga-segura`.
- No editar `verificacion.txt`, este plan ni `~/.claude/skills/**`.
- Nada contra producción (ni `make apply/check/verificar`, ssh, systemctl real, curl a dominios reales). Docker solo
  con los contenedores `infra-contabo-islas-caddy-enrutamiento-*` y la imagen `caddy:<borde_imagen_version>`.
- Sin secretos: no leer `.env`, no descifrar sops. `vars_contabo` solo lee `group_vars/contabo/vars.yml` e `islas/*.yml`.
- No cambiar `isla.caddy.j2`, `islas-sitios.caddy.j2`, `islas-caddy`, `roles/borde/**`, `group_vars/` ni `islas/*.yml`:
  este carril **prueba** el enrutamiento, no lo cambia. Un hallazgo en la configuración real se reporta, no se tapa.

## Fuera de alcance

- **Encender el timer en Contabo** (`islas_enrutamiento_activo: true` + `make apply TAGS=islas`): coordinador o César tras
  el merge.
- Agregar un sitio comodín de 404 al borde para que un SNI desconocido dé 404 en vez de 000 (decisión de César).
- Una cabecera de identidad de upstream para probar en vivo qué isla respondió (decisión de César; hoy lo prueba CI).
- El tablero (`zz-tablero.caddy`, solo VPN, archivos estáticos) y las redirecciones `www`.
- Telegram (el aviso va al log de alertas por `islas-prueba-fallida`).
- Coolify por dentro (Traefik) y los tenants (carril `coolify-tenants-aislamiento`).

PLAN_LISTO
