# Plan `desplegar-vencimientos` (infra-contabo, spec §4.7)

Repo: `infra-contabo`, worktree `/home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos`, rama
`feature/desplegar-vencimientos`. Entidad: solo Hefesto. Spec aprobada:
`/home/cesar/ai-worktrees/infra-contabo-desplegar/docs/superpowers/specs/2026-11-28-hefesto-desplegar-design.md` §4.7,
§4.6 (el tablero lee lo que este carril escribe) y §10.4 (dominios `*.hefesto-studio.cl`, alias del cliente vigilados
por RDAP).

Objetivo: vigilar (1) el vencimiento del **registro** de cada dominio por RDAP y (2) el vencimiento del
**certificado público** que presenta cada nombre público de isla (túnel y borde, ambos detrás de Cloudflare); avisar a
30, 14 y 7 días por el canal existente y escribir `/var/lib/hefesto-estado/<slug>/vencimientos.json` para el tablero.

## Diagnóstico

Verificado en el worktree (rama `feature/desplegar-vencimientos` @ `a318168`) y en la red el 28-nov-2026.

1. `roles/alertas/files/alerta-certificados:9,21` solo pregunta al 443 **local** (`ALERTAS_CERT_DESTINO`,
   `127.0.0.1:443`) con SNI: es el certificado de origen (Caddy/Origin CA). No mira el certificado que entrega
   Cloudflare en el nombre público. Umbral único `ALERTAS_CERT_DIAS` (14), dedupe diario por
   `certificados-alertados` (`:12-18,28,33`). Sus tests: `tests/alertas-sistema.bats:286-320` (stub
   `tests/stubs/alertas-openssl`, que entrega el mismo PEM a cualquier host). **Ese comportamiento no cambia** y esos
   tests siguen verdes sin tocarlos.
2. `roles/alertas/files/alertas.sh:10-35`: `alerta`, `valor`, `ya_visto`. Se reutilizan tal cual.
3. `roles/alertas/defaults/main.yml:2-16`: `alertas_programas` (nombre, calendario, entorno). `alerta-certificados` es
   el índice `[5]` (`:11-15`); `tests/alertas-sistema.bats:362-372` renderiza `alertas_programas[1]` y `[5]`, así que
   el programa nuevo se agrega **después** de `alerta-certificados` (índice `[6]`) y `alerta-resumen` pasa a `[7]`
   (nadie lo referencia por índice: verificado con grep).
4. `roles/alertas/templates/alerta.service.j2:7-9` vuelca `entorno` como `Environment="CLAVE=valor"`: es la vía para
   pasar la lista de islas al script (no hay otra lectura de `islas_lista` en el host).
5. `roles/alertas/tasks/main.yml:17-23` instala `alertas.sh` en `/usr/local/lib`; `:42-52` instala cada
   `alertas_programas[].nombre` desde `files/`. No existe `/var/lib/hefesto-estado` en ningún rol (grep).
6. `roles/alertas_envio/defaults/main.yml:13-30` (`alertas_envio_inmediatas`): lo que no está ahí sale en el
   `RESUMEN_DIARIO`. El canal de aviso **es** el log `/var/log/alertas-seguridad.log` que lee `alerta-enviar`.
7. Islas: `group_vars/contabo/vars.yml:52` (`islas_lista`), `islas_activo: true` (`:51`). Nombres públicos:
   `dominio` de cada isla (`portal` → `hefesto-studio.cl` borde `:63`; `control` → `hooks.hefesto-studio.cl` borde;
   `calify` → `api-calify.hefesto-studio.cl` túnel `:161`) y `puertos.<x>.dominio` **sin** `solo_vpn`
   (`n8n.hefesto-studio.cl` y `admin-calify.hefesto-studio.cl` son `solo_vpn: true` → no son públicos, no pasan por
   Cloudflare, se excluyen). `roles/islas/defaults/main.yml:8-28` documenta el formato. El borde de Hefesto es
   «naranja» (proxied) con Origin CA (`docs/borde-hefesto.md:32,196,271`): preguntar al nombre público en `:443`
   devuelve el certificado del edge de Cloudflare, igual que por túnel.
8. **Contradicción real con el brief: NIC Chile no tiene RDAP público.**
   - Bootstrap IANA `https://data.iana.org/rdap/dns.json` (publicación `2026-11-20T23:00:03Z`): **no hay entrada
     para `cl`**. Sí para `com` y `net` (`https://rdap.verisign.com/com/v1/`, `https://rdap.verisign.com/net/v1/`) y
     `org` (`https://rdap.publicinterestregistry.org/rdap/`).
   - `rdap.nic.cl` no resuelve (NXDOMAIN local y en 1.1.1.1 y 8.8.8.8); `https://www.nic.cl/rdap/domain/...` da 404
     HTML. Solo un sitio de terceros (domaindetails.com) nombra `https://rdap.nic.cl/`, y ese host no existe.
   - Prueba de forma real: `curl -H 'Accept: application/rdap+json' https://rdap.verisign.com/com/v1/domain/example.com`
     → `ldhName: "EXAMPLE.COM"`, `events[] {eventAction: "expiration", eventDate: "2027-08-13T04:00:00Z"}`.
   - **Salida propuesta** (sin whois, que el brief prohíbe): la tabla RDAP por TLD queda en configuración
     (`alertas_rdap_servidores`, sin `cl`). Para un TLD sin servidor RDAP vale una **fecha manual** declarada en
     `alertas_dominios_vencimiento_manual` (`dominio=AAAA-MM-DD`, la que César lee en su panel de NIC Chile); sin ella el
     dominio queda `error: sin_rdap`, la isla `ok: false` en el tablero y sale `DOMINIO_SIN_RDAP` una vez al día. Si
     NIC Chile publica RDAP (y entra al bootstrap), basta agregar `cl=<url>` a la lista: el código no cambia.
   - Consecuencia que César debe saber: hoy **todas** las islas cuelgan de `hefesto-studio.cl`, así que hasta que cargue
     esa fecha el tablero muestra los vencimientos de todas en rojo. Es lo honesto: no hay fuente automática.
9. Contrato con `desplegar-comando` (aún sin plan escrito): el campo opcional `dominios` de la isla no tiene forma
   fijada. Este carril acepta cada elemento como texto (`"calify.cl"`) **o** como mapa con `nombre`
   (`{nombre: calify.cl, dueno: cliente}`) e ignora las demás claves. Si `comando` fija otra clave, se ajusta la
   plantilla Jinja de la Tarea 4 (una línea).
10. Entorno: el `ansible-playbook` de pipx estaba roto (venv sobre python3.12, sistema en 3.14:
    `ModuleNotFoundError: No module named 'ansible'`), lo que hacía fallar los tests que renderizan
    (`tests/alertas-sistema.bats` 14-16 y 27). El arquitecto lo reinstaló (`pipx install --force ansible==14.4.0
    --include-deps` y `ansible-lint==26.9.0`) por `carga-segura`. Si vuelve a fallar, es el entorno, no el código.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? **No.** Son dos scripts de shell (certificados y dominios) que comparten una
biblioteca de funciones; no hay tres o más variantes intercambiables de una misma operación (las «fuentes» RDAP y
fecha manual son dos ramas de un `if`, no una familia). Un Strategy o un Template Method en bash solo agregaría
indirección. Se sigue el patrón del repo: biblioteca `source`-able (`alertas.sh`) + scripts `alerta-*` + stubs en
`tests/stubs`.

## Contratos (los consumen otros carriles; no cambiarlos)

### Entrada: `ALERTAS_VENCIMIENTOS_ISLAS` (variable de entorno del servicio, la arma Ansible)
Fichas separadas por espacio. Cada ficha: `slug|nombre@entrada[,nombre@entrada…]|dominio[,dominio…]`
(exactamente dos `|`; el segundo y tercer campo pueden ir vacíos).
- `slug`: `^[a-z][a-z0-9]{2,19}$` (el de `roles/islas/defaults/main.yml:9`).
- `nombre` y `dominio`: `^([a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\.)+[a-z]{2,63}$`, largo ≤ 253. Sin mayúsculas, puertos,
  rutas ni metacaracteres.
- `entrada`: `tunel` | `borde`.
- Una ficha con cualquier elemento inválido se descarta **entera** (ni openssl ni curl la ven) y deja
  `VENCIMIENTO_CONFIG_INVALIDA ficha=<valor>` una vez al día.

### Otras variables de entorno
| Variable | Default | Uso |
|---|---|---|
| `ALERTAS_VENCIMIENTO_UMBRALES` | `30 14 7` | umbrales en días |
| `ALERTAS_RDAP_SERVIDORES` | vacío | `tld=https://host/ruta/` separadas por espacio. Válida solo si calza `^[a-z]{2,63}=https://[a-z0-9]([a-z0-9.-]*[a-z0-9])?(/[A-Za-z0-9._~-]+)*/$` (sin `@`, puerto, query ni `http`); si no, `VENCIMIENTO_CONFIG_INVALIDA rdap=<valor>` una vez al día y ese TLD queda sin servidor |
| `ALERTAS_DOMINIOS_MANUAL` | vacío | `dominio=AAAA-MM-DD` separadas por espacio; solo rige si el TLD no tiene servidor RDAP; fecha = 00:00 UTC |
| `HEFESTO_ESTADO_DIR` | `/var/lib/hefesto-estado` | raíz de los archivos para el tablero |
| `VENCIMIENTOS_LIB` | `/usr/local/lib/vencimientos.sh` | biblioteca |
| `CURL_BIN`, `OPENSSL_BIN` | `curl`, `openssl` | binarios (los tests los cambian por stubs) |

### Llamadas externas (exactas; los tests las comparan con `grep -x`)
- Certificado público: `timeout 20 "$OPENSSL" s_client -connect <nombre>:443 -servername <nombre> </dev/null` →
  el stub registra exactamente `openssl s_client -connect <nombre>:443 -servername <nombre>`. Fecha:
  `"$OPENSSL" x509 -noout -enddate`.
- RDAP: `"$CURL" -fsS --proto =https --max-redirs 0 --max-time 20 --max-filesize 1048576 -H 'Accept: application/rdap+json' -- <base>domain/<dominio>`
  → el stub registra `curl -fsS --proto =https --max-redirs 0 --max-time 20 --max-filesize 1048576 -H Accept: application/rdap+json -- <url>`.
  Sin redirecciones: un RDAP que redirige a otro host es un host no fijado y se trata como error (`rdap_http`).
  Una consulta por dominio por pasada aunque lo compartan varias islas.
- Respuesta RDAP válida: JSON con `ldhName` igual al dominio (sin distinguir mayúsculas) y un evento
  `eventAction == "expiration"` con `eventDate` parseable. Motivos de error: `rdap_http` (curl ≠ 0),
  `rdap_formato` (JSON inválido o sin expiración), `rdap_otro_dominio` (`ldhName` distinto), `manual_invalida`
  (fecha manual que no es `AAAA-MM-DD` válida), `sin_rdap` (ni servidor ni fecha manual).

### Alertas (líneas del log; mismo formato de `alerta`)
| Tipo | Campos | Dedupe |
|---|---|---|
| `DOMINIO_POR_VENCER` | `dominio= dias= umbral= vence_el= origen=rdap\|manual` | una por (dominio, vence_el, umbral), persistente |
| `DOMINIO_SIN_RDAP` | `dominio=` | una por dominio y día |
| `DOMINIO_ERROR` | `dominio= motivo=` | una por dominio y día |
| `CERT_PUBLICO_POR_VENCER` | `isla= nombre= entrada= dias= umbral= vence_el=` | una por (nombre, vence_el, umbral), persistente |
| `CERT_PUBLICO_ERROR` | `isla= nombre= entrada=` | una por nombre y día |
| `VENCIMIENTO_CONFIG_INVALIDA` | `ficha=` o `rdap=` | una por valor y día |

`umbral` = el menor umbral `U` de la lista con `dias <= U` (el más urgente ya cruzado); si `dias` supera el mayor, no
hay aviso. `dias = (epoch_fin - ahora) / 86400` (división entera de bash; negativo si ya venció → umbral 7).
`vence_el` = fecha UTC (`date -u +%F`) del `notAfter` o del `eventDate`. Archivos de dedupe en `$ALERTAS_ESTADO`:
`vencimientos-alertados` (persistente) y `vencimientos-errores` (cada línea empieza con `AAAA-MM-DD `; se poda a las del
día al inicio de cada script, como `alerta-certificados:16-18`). `DOMINIO_POR_VENCER` y `CERT_PUBLICO_POR_VENCER` son
inmediatas; el resto va al resumen diario.

### Salida para el tablero: `$HEFESTO_ESTADO_DIR/<slug>/vencimientos.json`
Exactamente cinco claves (contrato del brief): 
```json
{"fuente":"vencimientos","slug":"calify","ok":false,"medido_el":"2026-11-28T07:40:01-03:00",
 "detalle":{"dias_min":5,"pendiente":[],
   "certificados":[{"nombre":"api-calify.hefesto-studio.cl","entrada":"tunel","vence_el":"2026-12-03","dias":5}],
   "dominios":[{"nombre":"hefesto-studio.cl","error":"sin_rdap"}]}}
```
- `detalle.certificados[]`: `{nombre, entrada, vence_el, dias}` o `{nombre, entrada, error: "sin_certificado"}`.
- `detalle.dominios[]`: `{nombre, vence_el, dias, origen}` o `{nombre, error: <motivo>}`.
- `detalle.pendiente`: fuentes (`"certificados"`, `"dominios"`) sin medir o medidas hace más de 172800 s (2 días).
- `detalle.dias_min`: mínimo de `dias` de todas las entradas con fecha; `null` si no hay ninguna.
- `ok` = `pendiente` vacío **y** ninguna entrada con `error` **y** (`dias_min` es `null` o `dias_min` > mayor umbral).
- `medido_el`: `date -Is` al publicar. Sin secretos ni datos de negocio.
- Directorio `<slug>` 0755, archivo 0644 root, escrito atómico (temporal en el mismo directorio + `mv -f`); no queda
  ningún otro archivo en `<slug>/` por este carril.
- Partes internas (no son contrato con otros carriles): `$ALERTAS_ESTADO/vencimientos/<slug>.<certificados|dominios>.json`
  = `{"medido_epoch": <int>, "entradas": [...]}`. Cada script escribe su parte y llama a `venc_publicar <slug>`, así el
  archivo final queda al día sin importar qué script corrió último.

### Biblioteca `roles/alertas/files/vencimientos.sh` (se carga después de `alertas.sh`)
| Función | Contrato |
|---|---|
| `venc_slug_valido <s>` | 0 si calza la regex del slug |
| `venc_nombre_valido <n>` | 0 si calza la regex de nombre y largo ≤ 253 |
| `venc_umbral <dias>` | imprime el umbral cruzado y sale 0; sin umbral, no imprime y sale 1 |
| `venc_limpiar_errores` | poda `vencimientos-errores` a las líneas de hoy |
| `venc_islas` | lee `ALERTAS_VENCIMIENTOS_ISLAS`; imprime una línea `slug<TAB>nombres<TAB>dominios` por ficha válida (en el orden recibido) y avisa las inválidas |
| `venc_parte <slug> <certificados\|dominios> <json-array>` | escribe la parte; slug o fuente inválidos → sale 2 sin escribir |
| `venc_publicar <slug>` | compone el archivo final; slug inválido → sale 2 sin escribir |

## Tarea 1: biblioteca `vencimientos.sh`

Archivos:
- crear `roles/alertas/files/vencimientos.sh` (`# shellcheck shell=bash`, sin `set -e` propio, sin efectos al cargarse;
  usa `alerta`, `valor`, `ya_visto` y `ALERTAS_ESTADO` de `alertas.sh` y `jq`);
- crear `tests/vencimientos.bats` con el encabezado y el bloque de la biblioteca de abajo (patrón de
  `tests/alertas-sistema.bats:1-22`).

Test (contenido completo inicial de `tests/vencimientos.bats`):

```bash
#!/usr/bin/env bats
bats_require_minimum_version 1.5.0
load ayudante

S="$RAIZ/tests/stubs"
A="$RAIZ/roles/alertas/files"

setup() {
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  export LOG_ALERTAS="$BATS_TEST_TMPDIR/alertas.log"
  export ESTADO_ALERTAS="$BATS_TEST_TMPDIR/estado"
  export HEFESTO_ESTADO_DIR="$BATS_TEST_TMPDIR/hefesto-estado"
  export ALERTAS_LIB="$A/alertas.sh"
  export VENCIMIENTOS_LIB="$A/vencimientos.sh"
  export LOGGER_BIN=true
  export STUB_CERT_DIR="$BATS_TEST_TMPDIR/certs"
  export STUB_RDAP_DIR="$BATS_TEST_TMPDIR/rdap"
  unset ALERTAS_VENCIMIENTOS_ISLAS ALERTAS_DOMINIOS ALERTAS_RDAP_SERVIDORES ALERTAS_DOMINIOS_MANUAL \
    ALERTAS_VENCIMIENTO_UMBRALES
  mkdir -p "$ESTADO_ALERTAS" "$STUB_CERT_DIR" "$STUB_RDAP_DIR"
  : > "$LOG_ALERTAS"
  : > "$STUB_LOG"
}

lineas() { grep -E "^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9:]{8}[+-][0-9]{2}:[0-9]{2} $1( |$)" "$LOG_ALERTAS" | cut -d' ' -f2- || true; }
cargar() { source "$ALERTAS_LIB"; source "$VENCIMIENTOS_LIB"; }

# --- biblioteca vencimientos.sh -----------------------------------------------------------

@test "lib: cargar la biblioteca no hace nada por sí sola" {
  run bash -c 'set -euo pipefail; source "$ALERTAS_LIB"; source "$VENCIMIENTOS_LIB"; echo listo'
  [ "$status" -eq 0 ]
  [ "$output" = "listo" ]
  [ ! -s "$LOG_ALERTAS" ]
  [ ! -e "$HEFESTO_ESTADO_DIR" ]
}

@test "lib: nombres de host válidos y rechazados (regex anclada, minúsculas, sin rutas ni metacaracteres)" {
  cargar
  for n in hefesto-studio.cl api-calify.hefesto-studio.cl a1.example.com xn--bcher-kva.cl; do
    venc_nombre_valido "$n"
  done
  for n in "" x cl. .cl -x.cl x-.cl "a b.cl" 'x.cl;id' '$(id).cl' ../etc/passwd X.CL x.cl/ruta x..cl x.c \
    1.2.3.4 x.cl:8443 'x.cl|y.cl' x@y.cl; do
    run ! venc_nombre_valido "$n"
  done
  run ! venc_nombre_valido "$(printf 'a%.0s' {1..250}).cl"
}

@test "lib: slugs válidos y rechazados (los de roles/islas)" {
  cargar
  for s in portal calify abc a1234567890123456789; do venc_slug_valido "$s"; done
  for s in "" ab Portal a-b ../x 1abc a12345678901234567890 'abc;id'; do
    run ! venc_slug_valido "$s"
  done
}

@test "lib: venc_umbral da el umbral más urgente ya cruzado (30 14 7) y nada por encima de 30" {
  cargar
  run venc_umbral 45
  [ "$status" -eq 1 ]
  [ -z "$output" ]
  run venc_umbral 31
  [ "$status" -eq 1 ]
  [ "$(venc_umbral 30)" = 30 ]
  [ "$(venc_umbral 15)" = 30 ]
  [ "$(venc_umbral 14)" = 14 ]
  [ "$(venc_umbral 8)" = 14 ]
  [ "$(venc_umbral 7)" = 7 ]
  [ "$(venc_umbral 0)" = 7 ]
  [ "$(venc_umbral -3)" = 7 ]
  [ "$(ALERTAS_VENCIMIENTO_UMBRALES="60 5" venc_umbral 40)" = 60 ]
  [ "$(ALERTAS_VENCIMIENTO_UMBRALES="60 5" venc_umbral 2)" = 5 ]
}

@test "lib: venc_islas entrega solo las fichas válidas y avisa una vez al día de las inválidas" {
  cargar
  export ALERTAS_VENCIMIENTOS_ISLAS='portal|hefesto-studio.cl@borde|hefesto-studio.cl calify|api-calify.hefesto-studio.cl@tunel|hefesto-studio.cl,calify.com MAL|x.cl@borde|x.cl mala|evil.cl;id@borde| rara|a.cl@satelite|a.cl dosb|a.cl@borde vacia||'
  run venc_islas
  [ "$status" -eq 0 ]
  [ "$output" = "$(printf 'portal\thefesto-studio.cl@borde\thefesto-studio.cl\ncalify\tapi-calify.hefesto-studio.cl@tunel\thefesto-studio.cl,calify.com\nvacia\t\t')" ]
  venc_islas > /dev/null
  [ "$(lineas VENCIMIENTO_CONFIG_INVALIDA | wc -l)" -eq 4 ]
  lineas VENCIMIENTO_CONFIG_INVALIDA | grep -qxF 'VENCIMIENTO_CONFIG_INVALIDA ficha=mala|evil.cl;id@borde|'
  lineas VENCIMIENTO_CONFIG_INVALIDA | grep -qxF 'VENCIMIENTO_CONFIG_INVALIDA ficha=dosb|a.cl@borde'
}

@test "lib: venc_publicar compone vencimientos.json con el contrato del tablero (5 claves, 0644, atómico)" {
  cargar
  venc_parte portal certificados '[{"nombre":"hefesto-studio.cl","entrada":"borde","vence_el":"2027-01-01","dias":90}]'
  venc_parte portal dominios '[{"nombre":"hefesto-studio.cl","vence_el":"2027-03-01","dias":120,"origen":"manual"}]'
  venc_publicar portal
  f="$HEFESTO_ESTADO_DIR/portal/vencimientos.json"
  [ "$(stat -c %a "$f")" = 644 ]
  [ "$(stat -c %a "$HEFESTO_ESTADO_DIR/portal")" = 755 ]
  [ "$(jq -c 'keys' "$f")" = '["detalle","fuente","medido_el","ok","slug"]' ]
  [ "$(jq -c '[.fuente, .slug, .ok, .detalle.dias_min, .detalle.pendiente]' "$f")" = '["vencimientos","portal",true,90,[]]' ]
  jq -e '.detalle.certificados[0].entrada == "borde" and .detalle.dominios[0].origen == "manual"' "$f"
  jq -r .medido_el "$f" | grep -qE '^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9:]{8}[+-][0-9]{2}:[0-9]{2}$'
  [ "$(find "$HEFESTO_ESTADO_DIR/portal" -type f | wc -l)" -eq 1 ]
  jq -e '.medido_epoch > 0 and (.entradas | length) == 1' "$ESTADO_ALERTAS/vencimientos/portal.dominios.json"
}

@test "lib: sin una parte, con una parte vieja, con un error o bajo 30 días, ok es false" {
  cargar
  f="$HEFESTO_ESTADO_DIR/calify/vencimientos.json"
  venc_parte calify certificados '[{"nombre":"api-calify.hefesto-studio.cl","entrada":"tunel","vence_el":"2027-01-01","dias":90}]'
  venc_publicar calify
  [ "$(jq -c '[.ok, .detalle.pendiente, .detalle.dominios]' "$f")" = '[false,["dominios"],[]]' ]
  venc_parte calify dominios '[{"nombre":"calify.cl","error":"sin_rdap"}]'
  venc_publicar calify
  [ "$(jq -c '[.ok, .detalle.pendiente, .detalle.dias_min]' "$f")" = '[false,[],90]' ]
  venc_parte calify dominios '[{"nombre":"calify.com","vence_el":"2027-01-01","dias":20,"origen":"rdap"}]'
  venc_publicar calify
  [ "$(jq -c '[.ok, .detalle.dias_min]' "$f")" = '[false,20]' ]
  venc_parte calify dominios '[{"nombre":"calify.com","vence_el":"2027-03-01","dias":90,"origen":"rdap"}]'
  venc_publicar calify
  [ "$(jq -c '.ok' "$f")" = true ]
  p="$ESTADO_ALERTAS/vencimientos/calify.dominios.json"
  jq '.medido_epoch -= 259200' "$p" > "$p.tmp" && mv "$p.tmp" "$p"
  venc_publicar calify
  [ "$(jq -c '[.ok, .detalle.pendiente]' "$f")" = '[false,["dominios"]]' ]
}

@test "lib: slug o fuente inválidos no escriben nada (sin rutas fuera del estado)" {
  cargar
  run venc_parte ../x dominios '[]'
  [ "$status" -eq 2 ]
  run venc_parte calify otra '[]'
  [ "$status" -eq 2 ]
  run venc_publicar ../x
  [ "$status" -eq 2 ]
  [ ! -e "$HEFESTO_ESTADO_DIR" ]
  [ -z "$(find "$BATS_TEST_TMPDIR" -name '*x*.json')" ]
}
```

Verificación:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos 1 --rojo 'bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/vencimientos.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos 1 'bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/vencimientos.bats && shellcheck /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/roles/alertas/files/vencimientos.sh'
```
Esperado: en rojo, `not ok` por falta de `vencimientos.sh`; en verde, `1..8` y todo `ok`, shellcheck sin salida.

Criterios de aceptación:
- Las 7 funciones con el contrato de la tabla; ninguna imprime ni registra valores que no vengan de la configuración.
- `venc_publicar` produce exactamente las 5 claves; escritura atómica; modos 0755/0644 (forzar con `install -d -m 0755`
  y `chmod 0644` antes del `mv`, no depender del umask).
- Commit: `git commit --only -- roles/alertas/files/vencimientos.sh tests/vencimientos.bats`.

## Tarea 2: `alerta-certificados` mira también el certificado público de cada isla

Archivos:
- modificar `roles/alertas/files/alerta-certificados` (el bucle de origen queda **idéntico**; después, si
  `ALERTAS_VENCIMIENTOS_ISLAS` no está vacía, carga `vencimientos.sh`, poda errores y recorre `venc_islas`);
- crear `tests/stubs/vencimientos-openssl` (ejecutable);
- agregar el bloque de abajo al final de `tests/vencimientos.bats`.

Comportamiento: por cada ficha y cada `nombre@entrada`, la llamada exacta de «Contratos»; con PEM → `vence_el`,
`dias`, aviso `CERT_PUBLICO_POR_VENCER` según umbral y dedupe; sin PEM o sin `notAfter` → entrada
`error: sin_certificado` y `CERT_PUBLICO_ERROR` diaria. Un nombre repetido en la misma pasada se consulta una vez.
Al terminar cada ficha: `venc_parte <slug> certificados <array>` y `venc_publicar <slug>`. Sin
`ALERTAS_VENCIMIENTOS_ISLAS` no carga la biblioteca, no consulta nada público y no crea `HEFESTO_ESTADO_DIR`. Nunca
sale ≠ 0 por un nombre que falla.

Stub `tests/stubs/vencimientos-openssl` (completo):
```bash
#!/usr/bin/env bash
# Stub de openssl para tests/vencimientos.bats: `s_client` entrega el PEM de STUB_CERT_DIR/<servername>.pem (o falla
# como un 443 que no contesta si no existe); x509 y lo demás lo hace el openssl real.
echo "openssl $*" >> "${STUB_LOG:?}"
if [[ ${1:-} == s_client ]]; then
  nombre=""
  anterior=""
  for a in "$@"; do
    [[ $anterior == -servername ]] && nombre=$a
    anterior=$a
  done
  pem="${STUB_CERT_DIR:?}/$nombre.pem"
  [[ -n $nombre && -f $pem ]] || exit 1
  echo "CONNECTED(00000003)"
  cat "$pem"
  exit 0
fi
exec openssl "$@"
```

Bloque de test (agregar al final de `tests/vencimientos.bats`):
```bash
# --- alerta-certificados: certificado público de las islas --------------------------------

cert_de() { # cert_de <nombre> <días> → PEM autofirmado en $STUB_CERT_DIR/<nombre>.pem
  openssl req -x509 -newkey rsa:2048 -nodes -keyout "$BATS_TEST_TMPDIR/k.pem" -subj "/CN=$1" \
    -days "$2" -out "$STUB_CERT_DIR/$1.pem" 2>/dev/null
}
vence_cert() { date -u -d "$(openssl x509 -noout -enddate -in "$STUB_CERT_DIR/$1.pem" | cut -d= -f2)" +%F; }
publicos() { OPENSSL_BIN="$S/vencimientos-openssl" "$A/alerta-certificados"; }

@test "certificados públicos: pregunta a cada nombre declarado en su 443 público y avisa con el umbral cruzado" {
  cert_de hefesto-studio.cl 90
  cert_de api-calify.hefesto-studio.cl 5
  ALERTAS_VENCIMIENTOS_ISLAS='portal|hefesto-studio.cl@borde|hefesto-studio.cl calify|api-calify.hefesto-studio.cl@tunel|hefesto-studio.cl' run publicos
  [ "$status" -eq 0 ]
  [ "$(lineas CERT_PUBLICO_POR_VENCER | wc -l)" -eq 1 ]
  lineas CERT_PUBLICO_POR_VENCER | grep -qE "^CERT_PUBLICO_POR_VENCER isla=calify nombre=api-calify\.hefesto-studio\.cl entrada=tunel dias=[45] umbral=7 vence_el=$(vence_cert api-calify.hefesto-studio.cl)$"
  grep -qx 'openssl s_client -connect api-calify.hefesto-studio.cl:443 -servername api-calify.hefesto-studio.cl' "$STUB_LOG"
  grep -qx 'openssl s_client -connect hefesto-studio.cl:443 -servername hefesto-studio.cl' "$STUB_LOG"
  run ! grep -q '127.0.0.1' "$STUB_LOG"
  f="$HEFESTO_ESTADO_DIR/calify/vencimientos.json"
  [ "$(jq -c '[.ok, .detalle.pendiente, (.detalle.certificados | length)]' "$f")" = '[false,["dominios"],1]' ]
  jq -e '.detalle.certificados[0] | .nombre == "api-calify.hefesto-studio.cl" and .entrada == "tunel" and (.dias == 4 or .dias == 5)' "$f"
  jq -e '.detalle.certificados[0].dias >= 89' "$HEFESTO_ESTADO_DIR/portal/vencimientos.json"
}

@test "certificados públicos: un aviso por nombre, vencimiento y umbral (no uno por pasada)" {
  export ALERTAS_VENCIMIENTOS_ISLAS='calify|api-calify.hefesto-studio.cl@tunel|'
  cert_de api-calify.hefesto-studio.cl 20
  publicos
  publicos
  [ "$(lineas CERT_PUBLICO_POR_VENCER | wc -l)" -eq 1 ]
  lineas CERT_PUBLICO_POR_VENCER | grep -q ' umbral=30 '
  cert_de api-calify.hefesto-studio.cl 10
  publicos
  publicos
  [ "$(lineas CERT_PUBLICO_POR_VENCER | wc -l)" -eq 2 ]
  lineas CERT_PUBLICO_POR_VENCER | tail -1 | grep -q ' umbral=14 '
}

@test "certificados públicos: un nombre sin certificado deja CERT_PUBLICO_ERROR una vez al día y error en el estado" {
  export ALERTAS_VENCIMIENTOS_ISLAS='calify|api-calify.hefesto-studio.cl@tunel|'
  run publicos
  [ "$status" -eq 0 ]
  publicos
  [ "$(lineas CERT_PUBLICO_ERROR | wc -l)" -eq 1 ]
  lineas CERT_PUBLICO_ERROR | grep -qx 'CERT_PUBLICO_ERROR isla=calify nombre=api-calify.hefesto-studio.cl entrada=tunel'
  jq -e '.ok == false and .detalle.certificados[0] == {"nombre":"api-calify.hefesto-studio.cl","entrada":"tunel","error":"sin_certificado"}' \
    "$HEFESTO_ESTADO_DIR/calify/vencimientos.json"
}

@test "certificados públicos: un nombre mal formado nunca llega a openssl ni deja estado de esa ficha" {
  ALERTAS_VENCIMIENTOS_ISLAS='mala|evil.cl;id@borde|' run publicos
  [ "$status" -eq 0 ]
  run ! grep -q s_client "$STUB_LOG"
  [ ! -e "$HEFESTO_ESTADO_DIR/mala" ]
  lineas VENCIMIENTO_CONFIG_INVALIDA | grep -qxF 'VENCIMIENTO_CONFIG_INVALIDA ficha=mala|evil.cl;id@borde|'
}

@test "certificados públicos: sin ALERTAS_VENCIMIENTOS_ISLAS no consulta nada público ni crea el estado" {
  cert_de app.kraftdo.cl 60
  ALERTAS_DOMINIOS=app.kraftdo.cl run publicos
  [ "$status" -eq 0 ]
  grep -qx 'openssl s_client -connect 127.0.0.1:443 -servername app.kraftdo.cl' "$STUB_LOG"
  [ "$(grep -c s_client "$STUB_LOG")" -eq 1 ]
  [ ! -e "$HEFESTO_ESTADO_DIR" ]
}

@test "certificados públicos: el chequeo de origen (127.0.0.1:443, 14 días) sigue igual junto al público" {
  cert_de hefesto-studio.cl 5
  ALERTAS_DOMINIOS=hefesto-studio.cl ALERTAS_VENCIMIENTOS_ISLAS='portal|hefesto-studio.cl@borde|' run publicos
  [ "$status" -eq 0 ]
  lineas CERT_POR_VENCER | grep -qE '^CERT_POR_VENCER dominio=hefesto-studio\.cl dias=[45]$'
  lineas CERT_PUBLICO_POR_VENCER | grep -qE '^CERT_PUBLICO_POR_VENCER isla=portal nombre=hefesto-studio\.cl entrada=borde dias=[45] umbral=7 '
  grep -qx 'openssl s_client -connect 127.0.0.1:443 -servername hefesto-studio.cl' "$STUB_LOG"
  grep -qx 'openssl s_client -connect hefesto-studio.cl:443 -servername hefesto-studio.cl' "$STUB_LOG"
}
```

Verificación:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos 2 --rojo 'bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/vencimientos.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos 2 'bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/vencimientos.bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/alertas-sistema.bats && shellcheck /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/roles/alertas/files/alerta-certificados /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/stubs/vencimientos-openssl'
```
Esperado: rojo por los 6 tests nuevos; verde `1..14` en `vencimientos.bats` y todo `ok` en `alertas-sistema.bats`
(incluidos los de certificados de origen, sin tocarlos).

Criterios de aceptación:
- Los tests de origen de `tests/alertas-sistema.bats:286-320` siguen verdes sin modificar.
- El único host al que va `s_client` fuera de `ALERTAS_CERT_DESTINO` es un `nombre` validado de la ficha, en `:443`.
- `timeout 20` envuelve cada `s_client` hacia un nombre público (un edge colgado no traba el timer).
- Commit: `git commit --only -- roles/alertas/files/alerta-certificados tests/stubs/vencimientos-openssl tests/vencimientos.bats`.

## Tarea 3: `alerta-dominios` (RDAP)

Archivos:
- crear `roles/alertas/files/alerta-dominios` (ejecutable, `set -euo pipefail`, `source` de `ALERTAS_LIB` y
  `VENCIMIENTOS_LIB` como `alerta-certificados:6-7`);
- crear `tests/stubs/vencimientos-curl` (ejecutable);
- agregar el bloque de abajo al final de `tests/vencimientos.bats`.

Comportamiento: poda errores; valida `ALERTAS_RDAP_SERVIDORES` (inválidos → aviso, TLD sin servidor) y
`ALERTAS_DOMINIOS_MANUAL`; junta los dominios únicos de todas las fichas válidas; por cada uno: TLD = última etiqueta;
con servidor → la llamada curl exacta y su validación; sin servidor → fecha manual (`origen=manual`) o `sin_rdap`.
Luego escribe la parte `dominios` de cada ficha y publica. Una ficha sin dominios escribe parte con `[]`. Nunca sale
≠ 0 por un dominio que falla. La respuesta RDAP no se guarda ni se imprime (solo la fecha extraída).

Stub `tests/stubs/vencimientos-curl` (completo):
```bash
#!/usr/bin/env bash
# Stub de curl para tests/vencimientos.bats: registra los argumentos y responde con STUB_RDAP_DIR/<dominio>.json
# (el dominio es lo que sigue a /domain/ en la URL, el último argumento). Sin ese archivo sale 22, como -f ante un 404.
echo "curl $*" >> "${STUB_LOG:?}"
url=${!#}
dominio=${url##*/domain/}
f="${STUB_RDAP_DIR:?}/$dominio.json"
[[ -f $f ]] || exit 22
cat "$f"
```

Bloque de test (agregar al final de `tests/vencimientos.bats`):
```bash
# --- alerta-dominios (RDAP) ---------------------------------------------------------------

rdap() { # rdap <dominio> <días> [ldhName] → respuesta RDAP en $STUB_RDAP_DIR/<dominio>.json
  local fin
  fin=$(date -u -d "+$2 days" +%Y-%m-%dT%H:%M:%SZ)
  jq -n --arg n "${3:-${1^^}}" --arg f "$fin" \
    '{objectClassName: "domain", ldhName: $n, events: [{eventAction: "registration", eventDate: "2020-01-01T00:00:00Z"}, {eventAction: "expiration", eventDate: $f}]}' \
    > "$STUB_RDAP_DIR/$1.json"
}
RDAP_FIJOS='com=https://rdap.verisign.com/com/v1/ org=https://rdap.publicinterestregistry.org/rdap/'
dominios() { CURL_BIN="$S/vencimientos-curl" ALERTAS_RDAP_SERVIDORES="${RDAP:-$RDAP_FIJOS}" "$A/alerta-dominios"; }

@test "dominios: consulta RDAP en el servidor fijo del TLD y avisa DOMINIO_POR_VENCER con su umbral" {
  rdap cliente.com 10
  export ALERTAS_VENCIMIENTOS_ISLAS='tienda|tienda.hefesto-studio.cl@borde|cliente.com'
  run dominios
  [ "$status" -eq 0 ]
  vence=$(date -u -d '+10 days' +%F)
  lineas DOMINIO_POR_VENCER | grep -qE "^DOMINIO_POR_VENCER dominio=cliente\.com dias=(9|10) umbral=14 vence_el=$vence origen=rdap$"
  grep -qxF 'curl -fsS --proto =https --max-redirs 0 --max-time 20 --max-filesize 1048576 -H Accept: application/rdap+json -- https://rdap.verisign.com/com/v1/domain/cliente.com' "$STUB_LOG"
  jq -e --arg v "$vence" '.detalle.dominios[0] | .nombre == "cliente.com" and .origen == "rdap" and .vence_el == $v' \
    "$HEFESTO_ESTADO_DIR/tienda/vencimientos.json"
  dominios
  [ "$(lineas DOMINIO_POR_VENCER | wc -l)" -eq 1 ]
}

@test "dominios: un dominio compartido por varias islas se consulta y se avisa una sola vez" {
  rdap cliente.com 10
  ALERTAS_VENCIMIENTOS_ISLAS='uno|uno.hefesto-studio.cl@borde|cliente.com dos|dos.hefesto-studio.cl@tunel|cliente.com' run dominios
  [ "$status" -eq 0 ]
  [ "$(grep -c '^curl ' "$STUB_LOG")" -eq 1 ]
  [ "$(lineas DOMINIO_POR_VENCER | wc -l)" -eq 1 ]
  jq -e '.detalle.dominios[0].nombre == "cliente.com"' "$HEFESTO_ESTADO_DIR/uno/vencimientos.json"
  jq -e '.detalle.dominios[0].nombre == "cliente.com"' "$HEFESTO_ESTADO_DIR/dos/vencimientos.json"
}

@test "dominios: .cl no tiene RDAP; sin fecha manual avisa DOMINIO_SIN_RDAP una vez al día y nunca llama a curl" {
  export ALERTAS_VENCIMIENTOS_ISLAS='portal|hefesto-studio.cl@borde|hefesto-studio.cl'
  run dominios
  [ "$status" -eq 0 ]
  dominios
  run ! grep -q '^curl ' "$STUB_LOG"
  [ "$(lineas DOMINIO_SIN_RDAP | wc -l)" -eq 1 ]
  lineas DOMINIO_SIN_RDAP | grep -qx 'DOMINIO_SIN_RDAP dominio=hefesto-studio.cl'
  jq -e '.ok == false and .detalle.dominios[0] == {"nombre":"hefesto-studio.cl","error":"sin_rdap"}' \
    "$HEFESTO_ESTADO_DIR/portal/vencimientos.json"
}

@test "dominios: con fecha manual (TLD sin RDAP) la usa con origen=manual; una fecha mal escrita es DOMINIO_ERROR" {
  fecha=$(date -d '+20 days' +%F)
  ALERTAS_DOMINIOS_MANUAL="hefesto-studio.cl=$fecha calify.cl=mañana" \
    ALERTAS_VENCIMIENTOS_ISLAS='portal|hefesto-studio.cl@borde|hefesto-studio.cl,calify.cl' run dominios
  [ "$status" -eq 0 ]
  lineas DOMINIO_POR_VENCER | grep -qE "^DOMINIO_POR_VENCER dominio=hefesto-studio\.cl dias=(19|20) umbral=30 vence_el=$fecha origen=manual$"
  lineas DOMINIO_ERROR | grep -qx 'DOMINIO_ERROR dominio=calify.cl motivo=manual_invalida'
  run ! grep -q '^curl ' "$STUB_LOG"
}

@test "dominios: RDAP de otro dominio, sin expiración o caído deja DOMINIO_ERROR con su motivo" {
  rdap cliente.com 90 EVIL.COM
  printf '{"ldhName":"SINFECHA.COM","events":[]}' > "$STUB_RDAP_DIR/sinfecha.com.json"
  ALERTAS_VENCIMIENTOS_ISLAS='tres|tres.hefesto-studio.cl@borde|cliente.com,sinfecha.com,caido.com' run dominios
  [ "$status" -eq 0 ]
  diff <(lineas DOMINIO_ERROR | LC_ALL=C sort) - <<'ESPERADO'
DOMINIO_ERROR dominio=caido.com motivo=rdap_http
DOMINIO_ERROR dominio=cliente.com motivo=rdap_otro_dominio
DOMINIO_ERROR dominio=sinfecha.com motivo=rdap_formato
ESPERADO
  [ "$(jq -c '[.detalle.dominios[].error] | sort' "$HEFESTO_ESTADO_DIR/tres/vencimientos.json")" = '["rdap_formato","rdap_http","rdap_otro_dominio"]' ]
  [ -z "$(lineas DOMINIO_POR_VENCER)" ]
}

@test "dominios: solo hosts RDAP fijos y limpios; un servidor mal configurado se ignora y se avisa" {
  rdap cliente.com 10
  RDAP='com=http://rdap.verisign.com/com/v1/ net=https://x@evil.example/ org=https://rdap.publicinterestregistry.org/rdap io=https://rdap.example:8443/' \
    ALERTAS_VENCIMIENTOS_ISLAS='tres|tres.hefesto-studio.cl@borde|cliente.com' run dominios
  [ "$status" -eq 0 ]
  run ! grep -q '^curl ' "$STUB_LOG"
  [ "$(lineas VENCIMIENTO_CONFIG_INVALIDA | wc -l)" -eq 4 ]
  lineas DOMINIO_SIN_RDAP | grep -qx 'DOMINIO_SIN_RDAP dominio=cliente.com'
}

@test "dominios + certificados: todo medido y sobre 30 días deja la isla en ok=true y sin avisos" {
  cert_de api-calify.hefesto-studio.cl 90
  rdap calify.com 200
  export ALERTAS_VENCIMIENTOS_ISLAS='calify|api-calify.hefesto-studio.cl@tunel|calify.com'
  OPENSSL_BIN="$S/vencimientos-openssl" "$A/alerta-certificados"
  dominios
  jq -e '.ok == true and .detalle.pendiente == [] and (.detalle.dias_min == 89 or .detalle.dias_min == 90)' \
    "$HEFESTO_ESTADO_DIR/calify/vencimientos.json"
  [ ! -s "$LOG_ALERTAS" ]
}
```

Verificación:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos 3 --rojo 'bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/vencimientos.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos 3 'bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/vencimientos.bats && shellcheck /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/roles/alertas/files/alerta-dominios /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/stubs/vencimientos-curl'
```
Esperado: rojo por los 7 tests nuevos; verde `1..21`, todo `ok`.

Criterios de aceptación:
- curl solo recibe `<base fija validada>domain/<dominio validado>`; nunca una URL derivada de la respuesta.
- La respuesta RDAP se lee en una variable acotada por `--max-filesize`, se parsea con `jq` y no se registra.
- Commit: `git commit --only -- roles/alertas/files/alerta-dominios tests/stubs/vencimientos-curl tests/vencimientos.bats`.

## Tarea 4: cableado del rol (variables, timer, directorio de estado, envío inmediato)

Archivos:
- `roles/alertas/defaults/main.yml`: variables nuevas, `entorno` extendido de `alerta-certificados` y programa nuevo
  `alerta-dominios` justo después (índice `[6]`):
  ```yaml
    - nombre: alerta-certificados
      calendario: "*-*-* 07:30:00"
      entorno:
        ALERTAS_DOMINIOS: "{{ alertas_dominios | join(' ') }}"
        ALERTAS_CERT_DIAS: "{{ alertas_cert_dias }}"
        ALERTAS_VENCIMIENTOS_ISLAS: "{{ alertas_vencimientos_islas }}"
        ALERTAS_VENCIMIENTO_UMBRALES: "{{ alertas_vencimiento_umbrales | join(' ') }}"
    # Registro de dominios por RDAP (spec desplegar §4.7). Después de alerta-certificados: los dos publican vencimientos.json.
    - nombre: alerta-dominios
      calendario: "*-*-* 07:40:00"
      entorno:
        ALERTAS_VENCIMIENTOS_ISLAS: "{{ alertas_vencimientos_islas }}"
        ALERTAS_VENCIMIENTO_UMBRALES: "{{ alertas_vencimiento_umbrales | join(' ') }}"
        ALERTAS_RDAP_SERVIDORES: "{{ alertas_rdap_servidores | join(' ') }}"
        ALERTAS_DOMINIOS_MANUAL: "{{ alertas_dominios_vencimiento_manual | join(' ') }}"
  ```
  y, al final del bloque de dominios:
  ```yaml
  # Vencimientos (spec desplegar §4.7): umbrales de aviso en días, servidores RDAP por TLD copiados del bootstrap de IANA
  # (https://data.iana.org/rdap/dns.json, 2026-11-20) y dominios que vigila toda isla. .cl NO tiene RDAP (ni en el
  # bootstrap ni rdap.nic.cl): su vencimiento va a mano en alertas_dominios_vencimiento_manual ("dominio=AAAA-MM-DD").
  alertas_vencimiento_umbrales: [30, 14, 7]
  alertas_rdap_servidores:
    - com=https://rdap.verisign.com/com/v1/
    - net=https://rdap.verisign.com/net/v1/
    - org=https://rdap.publicinterestregistry.org/rdap/
  alertas_dominios_comunes: [hefesto-studio.cl]
  alertas_dominios_vencimiento_manual: []
  # Fichas "slug|nombre@entrada,…|dominio,…" desde islas_lista: nombre público = dominio de la isla (su entrada) y
  # puertos.<x>.dominio sin solo_vpn (borde). Los solo_vpn no pasan por Cloudflare y no se miran. dominios: de la isla
  # (texto o {nombre: …}) más alertas_dominios_comunes.
  alertas_vencimientos_islas: >-
    {%- set ns = namespace(fichas=[]) -%}
    {%- if islas_activo | default(false) | bool -%}
    {%- for i in islas_lista | default([]) -%}
    {%- set n = namespace(nombres=[i.dominio ~ '@' ~ i.entrada], dominios=alertas_dominios_comunes | list) -%}
    {%- for p in (i.puertos | default({})).values() -%}
    {%- if p.dominio is defined and not (p.solo_vpn | default(false) | bool) -%}
    {%- set n.nombres = n.nombres + [p.dominio ~ '@borde'] -%}
    {%- endif -%}
    {%- endfor -%}
    {%- for d in i.dominios | default([]) -%}
    {%- set n.dominios = n.dominios + [d.nombre if d is mapping else d] -%}
    {%- endfor -%}
    {%- set ns.fichas = ns.fichas + [i.slug ~ '|' ~ (n.nombres | join(',')) ~ '|' ~ (n.dominios | unique | join(','))] -%}
    {%- endfor -%}
    {%- endif -%}
    {{ ns.fichas | join(' ') }}
  ```
  (El constructor puede reescribir la expresión si `ansible-lint` lo pide, siempre que el test de render dé lo mismo.
  Sin `.append()`: en ansible-core 2.19+ conviene concatenar con `namespace`.)
- `roles/alertas/tasks/main.yml`: después de «Instalar la biblioteca de alertas», dos tareas:
  `Instalar la biblioteca de vencimientos` (`copy` `vencimientos.sh` → `/usr/local/lib/vencimientos.sh`, root:root
  `0644`) y `Directorio de estado de Hefesto` (`file` `/var/lib/hefesto-estado`, `directory`, root:root `0755`; lo
  comparten los carriles tablero/restauración: misma ruta y modo).
- `roles/alertas_envio/defaults/main.yml`: agregar `DOMINIO_POR_VENCER` y `CERT_PUBLICO_POR_VENCER` a
  `alertas_envio_inmediatas` con un comentario (salen a 30, 14 y 7 días, como mucho tres correos por nombre).
- `Makefile`: `roles/alertas/files/vencimientos.sh` en `SCRIPTS_SH` (línea 73, junto a `alertas.sh`;
  `alerta-dominios` y los stubs ya entran por los comodines).
- `tests/servidor/verificar-alertas.sh:42-50`: agregar `alerta-dominios.timer` a la lista (y «los 8 timers»,
  `= "8"`) y `alerta-dominios` al bucle de oneshot. Solo se edita, **no se ejecuta** (toca el servidor).
- `tests/estructura.bats:149-153`: agregar `roles/alertas/files/vencimientos.sh roles/alertas/files/alerta-dominios`
  a la lista del test de `make -n lint`.
- agregar el bloque de abajo al final de `tests/vencimientos.bats`.

Bloque de test:
```bash
# --- rol alertas: cableado ----------------------------------------------------------------

ISLAS_JSON='{"islas_activo": true, "islas_lista": [
  {"slug": "portal", "entrada": "borde", "dominio": "hefesto-studio.cl"},
  {"slug": "control", "entrada": "borde", "dominio": "hooks.hefesto-studio.cl",
   "puertos": {"editor": {"puerto": 18003, "dominio": "n8n.hefesto-studio.cl", "solo_vpn": true}, "postgres": {"puerto": 18004}}},
  {"slug": "calify", "entrada": "tunel", "dominio": "api-calify.hefesto-studio.cl",
   "puertos": {"admin": {"puerto": 18011, "dominio": "admin-calify.hefesto-studio.cl", "solo_vpn": true}},
   "dominios": ["calify.com", {"nombre": "calify.cl", "dueno": "cliente"}, "hefesto-studio.cl"]},
  {"slug": "tienda", "entrada": "borde", "dominio": "tienda.hefesto-studio.cl",
   "puertos": {"api": {"puerto": 18020, "dominio": "api-tienda.hefesto-studio.cl", "solo_vpn": false}}}]}'
ISLAS_ENV='Environment="ALERTAS_VENCIMIENTOS_ISLAS=portal|hefesto-studio.cl@borde|hefesto-studio.cl control|hooks.hefesto-studio.cl@borde|hefesto-studio.cl calify|api-calify.hefesto-studio.cl@tunel|hefesto-studio.cl,calify.com,calify.cl tienda|tienda.hefesto-studio.cl@borde,api-tienda.hefesto-studio.cl@borde|hefesto-studio.cl"'

@test "rol: alerta-certificados recibe las fichas de las islas (sin solo_vpn) y los umbrales" {
  [ "$(python3 -c 'import yaml; print(yaml.safe_load(open("roles/alertas/defaults/main.yml"))["alertas_programas"][5]["nombre"])')" = alerta-certificados ]
  renderizar roles/alertas/templates/alerta.service.j2 "$BATS_TEST_TMPDIR/cert" \
    -e "@$RAIZ/roles/alertas/defaults/main.yml" -e '{"alertas_programa": "{{ alertas_programas[5] }}"}' -e "$ISLAS_JSON"
  grep -qx 'ExecStart=/usr/local/sbin/alerta-certificados' "$BATS_TEST_TMPDIR/cert"
  grep -qxF "$ISLAS_ENV" "$BATS_TEST_TMPDIR/cert"
  grep -qx 'Environment="ALERTAS_VENCIMIENTO_UMBRALES=30 14 7"' "$BATS_TEST_TMPDIR/cert"
  grep -qx 'Environment="ALERTAS_CERT_DIAS=14"' "$BATS_TEST_TMPDIR/cert"
  run ! grep -q 'n8n.hefesto-studio.cl\|admin-calify' "$BATS_TEST_TMPDIR/cert"
}

@test "rol: alerta-dominios corre a las 07:40 con los servidores RDAP fijos (sin .cl) y las mismas fichas" {
  [ "$(python3 -c 'import yaml; print(yaml.safe_load(open("roles/alertas/defaults/main.yml"))["alertas_programas"][6]["nombre"])')" = alerta-dominios ]
  grep -qF '"*-*-* 07:40:00"' roles/alertas/defaults/main.yml
  renderizar roles/alertas/templates/alerta.service.j2 "$BATS_TEST_TMPDIR/dom" \
    -e "@$RAIZ/roles/alertas/defaults/main.yml" -e '{"alertas_programa": "{{ alertas_programas[6] }}"}' -e "$ISLAS_JSON"
  grep -qx 'ExecStart=/usr/local/sbin/alerta-dominios' "$BATS_TEST_TMPDIR/dom"
  grep -qxF "$ISLAS_ENV" "$BATS_TEST_TMPDIR/dom"
  grep -qx 'Environment="ALERTAS_RDAP_SERVIDORES=com=https://rdap.verisign.com/com/v1/ net=https://rdap.verisign.com/net/v1/ org=https://rdap.publicinterestregistry.org/rdap/"' "$BATS_TEST_TMPDIR/dom"
  grep -qx 'Environment="ALERTAS_DOMINIOS_MANUAL="' "$BATS_TEST_TMPDIR/dom"
}

@test "rol: con islas_activo=false no hay fichas (no se mira nada público)" {
  renderizar roles/alertas/templates/alerta.service.j2 "$BATS_TEST_TMPDIR/cert" \
    -e "@$RAIZ/roles/alertas/defaults/main.yml" -e '{"alertas_programa": "{{ alertas_programas[5] }}"}' \
    -e "$ISLAS_JSON" -e '{"islas_activo": false}'
  grep -qx 'Environment="ALERTAS_VENCIMIENTOS_ISLAS="' "$BATS_TEST_TMPDIR/cert"
}

@test "rol: instala la biblioteca de vencimientos 0644 y crea /var/lib/hefesto-estado 0755" {
  run tarea roles/alertas/tasks/main.yml "Instalar la biblioteca de vencimientos"
  [[ "$output" == *'"dest": "/usr/local/lib/vencimientos.sh"'* ]]
  [[ "$output" == *'"mode": "0644"'* ]]
  run tarea roles/alertas/tasks/main.yml "Directorio de estado de Hefesto"
  [[ "$output" == *'"path": "/var/lib/hefesto-estado"'* ]]
  [[ "$output" == *'"mode": "0755"'* ]]
}

@test "rol: los avisos de vencimiento salen al momento por el canal existente" {
  run python3 -c 'import yaml; print(" ".join(yaml.safe_load(open("roles/alertas_envio/defaults/main.yml"))["alertas_envio_inmediatas"]))'
  [[ " $output " == *" DOMINIO_POR_VENCER "* ]]
  [[ " $output " == *" CERT_PUBLICO_POR_VENCER "* ]]
  [[ " $output " != *" DOMINIO_SIN_RDAP "* ]]
}

@test "rol: make lint pasa shellcheck por la biblioteca, alerta-dominios y los stubs nuevos" {
  run make -n lint
  for s in roles/alertas/files/vencimientos.sh roles/alertas/files/alerta-dominios \
    tests/stubs/vencimientos-curl tests/stubs/vencimientos-openssl; do
    [[ "$output" == *" $s "* || "$output" == *" $s" ]]
  done
}
```

Verificación:
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos 4 --rojo 'bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/vencimientos.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos 4 'bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/vencimientos.bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/alertas-sistema.bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/alertas-envio.bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/estructura.bats'
```
Esperado: rojo por los 6 tests nuevos; verde `1..27` en `vencimientos.bats` y todo `ok` en los otros tres.

Criterios de aceptación:
- `alertas_programas[5]` sigue siendo `alerta-certificados` (el test existente `alertas-sistema.bats:362-372` sigue
  verde) y `[6]` es `alerta-dominios`.
- Ninguna variable nueva en `group_vars/` (los defaults bastan; `islas_lista` ya está en `group_vars/contabo`).
- Commit: `git commit --only -- roles/alertas/defaults/main.yml roles/alertas/tasks/main.yml roles/alertas_envio/defaults/main.yml Makefile tests/servidor/verificar-alertas.sh tests/estructura.bats tests/vencimientos.bats`.

## Tarea 5: documentación, lint y escáneres

Archivos:
- `README.md`, sección «Sistema, Docker y alertas (spec B)» (línea ~301): un subapartado
  `### Vencimientos de dominio y certificado (spec desplegar §4.7)` que diga: qué mira cada script y a qué hora; los
  tipos de alerta y cuáles son inmediatos; que `.cl` no tiene RDAP y que César debe poner
  `alertas_dominios_vencimiento_manual: ["hefesto-studio.cl=AAAA-MM-DD"]` en `group_vars/contabo/vars.yml` (y
  actualizarla al renovar), o el tablero queda en rojo con `DOMINIO_SIN_RDAP`; que un dominio propio del cliente
  (alias CNAME, §10.4) entra por `dominios:` de la isla; y el formato de `vencimientos.json`.
- `tests/vencimientos.bats`: agregar al final:
  ```bash
  @test "README documenta vencimientos, el caso .cl sin RDAP y la fecha manual" {
    grep -qF '### Vencimientos de dominio y certificado (spec desplegar §4.7)' README.md
    grep -qF 'alertas_dominios_vencimiento_manual' README.md
    grep -qF 'DOMINIO_SIN_RDAP' README.md
    grep -qF '/var/lib/hefesto-estado/<slug>/vencimientos.json' README.md
  }
  ```

Verificación (cada una por separado):
```
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos 5 'bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/vencimientos.bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/documentacion-desfasada.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos final 'make -C /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos lint'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos final 'make -C /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos secretos'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos final 'bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/vencimientos.bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/alertas-sistema.bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/alertas.bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/alertas-envio.bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/estructura.bats /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos/tests/gitleaks.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos final 'red-team-fuzzer /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh desplegar-vencimientos final 'universal-pattern-detector --with-semgrep /home/cesar/ai-worktrees/infra-contabo-desplegar-vencimientos'
```
Esperado: todo salida 0. `make lint` = yamllint + ansible-lint + shellcheck + gitleaks (`Makefile:86-90`).
`make test` completo (`bats tests/`) **no** es criterio de este carril: es largo y lo corre el coordinador por
`carga-segura`.

Criterios de aceptación:
- `make lint` y `make secretos` verdes; escáneres con salida 0 (un hallazgo alto se corrige, no se silencia).
- Commit: `git commit --only -- README.md tests/vencimientos.bats`.

## Reglas para el constructor

- TDD por tarea: pegar el bloque de test, registrar el rojo con `--rojo`, implementar lo mínimo, registrar el verde,
  commit local con `git commit --only -- <rutas>` y mensaje en español con el porqué. Sin `Co-Authored-By` ni firma
  de IA.
- No modificar los tests de otras tareas ni los existentes salvo los dos puntos que nombra la Tarea 4
  (`tests/estructura.bats:149-153`, `tests/servidor/verificar-alertas.sh:42-50`). Si un test del plan está mal, se
  deja constancia en el commit y se avisa; no se rebaja la aserción.
- Todo valor externo (nombres, fechas, motivos) que llegue a una línea de alerta pasa por `valor`. Nunca `eval`, nunca
  `source` de la configuración, nunca interpolar sin comillas.
- Ningún comando toca la red real: en los tests, `CURL_BIN`/`OPENSSL_BIN` apuntan a los stubs. No correr
  `make check`, `make apply`, `tests/servidor/*` ni nada contra Contabo, Cloudflare o los RDAP reales.
- Nada de whois. Nada de bajar el bootstrap de IANA en tiempo de ejecución (la tabla vive en `defaults`).
- No anidar `carga-segura` (el constructor ya corre dentro). No escribir en `/tmp`: los tests usan `BATS_TEST_TMPDIR`.
- No tocar `group_vars/contabo/vars.yml` (lo migra el carril `desplegar-comando`), ni `roles/islas/`, ni el harness de
  revisión (`~/.claude/skills/...`).
- Solo commits locales: nada de push, PR ni CI.

## Fuera de alcance

- Cargar la fecha de vencimiento real de `hefesto-studio.cl` (dato de César, desde su panel de NIC Chile).
- Whois o scraping de nic.cl; descarga dinámica del bootstrap IANA; RDAP para `.cl` mientras NIC Chile no lo publique.
- El tablero HTML y su lectura de `vencimientos.json` (carril `desplegar-tablero-costo`).
- El esquema `isla-v1` y la forma definitiva de `dominios:` (carril `desplegar-comando`; aquí se acepta texto o
  `{nombre: …}`).
- Borrar el `vencimientos.json` de una isla retirada (lo hace `--retirar` del carril `desplegar-comando`).
- Nombres públicos que no son campos de la isla (p. ej. `MAQUETAS_HOST`, `FRONTEND_URL` dentro de `env`): solo cuentan
  `dominio` y `puertos.<x>.dominio`.
- Verificar la cadena del certificado público (solo vencimiento) y alertar por certificados de los nombres `solo_vpn`.
- Cambiar el chequeo de origen (`ALERTAS_DOMINIOS`, 14 días) o sus tests.

PLAN_LISTO
