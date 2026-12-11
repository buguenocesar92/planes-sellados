# Traspaso a infra-contabo: segunda capa de red de la isla `rescate`

De: carril `rescate-red-segura` (hefesto-scaffold, plan en este mismo directorio). Para: el carril de infra-contabo
que agregue la ficha de la isla `rescate`. Spec: hefesto-scaffold
`docs/superpowers/specs/2026-11-29-rescatar-mi-sitio-motor-design.md` §6 y §9.1.9.

## Qué es
`ClienteHttpSeguro` (paquete `hefesto/red-segura`) es la primera capa: lista de hosts, IP fijada, lista de redes
prohibidas y topes. nftables es la segunda capa y tiene que funcionar aunque la primera falle (un bug, un `curl`
nuevo en una dependencia, un `allow_url_fopen`).

## Reglas pedidas (por contenedor, salida)
1. Contenedor `red` (trabajador Horizon de descarga):
   - Permitido: TCP 80 y 443 hacia direcciones públicas; DNS (UDP/TCP 53) solo al resolvedor que declare la ficha.
   - Denegado (antes del permitido, con contador y log con límite de tasa): `0.0.0.0/8`, `10.0.0.0/8`,
     `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.0.0.0/24`, `192.0.2.0/24`,
     `192.168.0.0/16`, `198.18.0.0/15`, `198.51.100.0/24`, `203.0.113.0/24`, `224.0.0.0/4`, `240.0.0.0/4`,
     `::1/128`, `::/128`, `::ffff:0:0/96`, `64:ff9b::/96`, `64:ff9b:1::/48`, `fc00::/7`, `fe80::/10`, `ff00::/8`,
     `2002::/16`, `2001::/32`, más las subredes WireGuard y las internas de Contabo de la ficha (las mismas que van en
     `RESCATE_RED_REDES_PROHIBIDAS`).
   - Sin salida hacia Postgres ni Redis de otras islas, la VPN ni los metadatos de Contabo.
   - Todo lo demás: drop.
2. Contenedor `transcripcion`: solo el proveedor de IA (por nombre resuelto en la ficha) y `extract-ir` por la red
   interna. Nada más.
3. App y Horizon general de la isla: sin salida a Internet. Entrada solo desde la isla `portal` (red interna) y
   WireGuard (panel).

## Resolvedor DNS del contenedor `red`
Tiene que ser un resolvedor **público** (o uno propio que no conozca nombres internos), fijado en la ficha. Si el
contenedor usa el DNS interno de Docker o de Contabo, un dominio hostil no puede apuntar a una IP interna (eso lo
bloquea `RedesProhibidas`), pero sí puede sondear qué nombres internos existen.

## Imagen del trabajador `red`
- `php.ini`: `allow_url_fopen=0` y `allow_url_include=0`.
- libcurl con brotli y TLS 1.2+ (el test `TransporteCurlTest` cubre los dos casos, pero sin brotli el contenido br no
  se lee).
- `ext-intl` (IDN) y `ext-curl`.

## Variables (sops)
- `RESCATE_RED_REDES_PROHIBIDAS`: CIDRs separados por coma (WireGuard, internas de Contabo).
- `RESCATE_RED_CACHE_STORE`: el store Redis compartido por los trabajadores (ritmo por host y presupuesto).

## Prueba de aceptación sugerida (en la isla, no en CI)
Desde el contenedor `red`: `curl -m 3 http://169.254.169.254/` y `curl -m 3 http://<IP interna de Postgres>:5432/`
fallan por la regla (contador > 0), y `curl -m 5 https://example.com/` responde.

## Agregado tras la crítica de Copilot (29-nov)
- `resolv.conf` del contenedor `red`: `options timeout:2 attempts:2`. `dns_get_record` no acepta un plazo propio: este es
  el plazo real del DNS. El paquete además descarta toda respuesta que tarde más de 5 s y corta la operación completa
  a los 20 s.
- Redis de la isla `rescate`, compartido por los trabajadores `red`: lleva el contador atómico del presupuesto de medios
  (script Lua, `KEEPTTL`, así que hace falta Redis 6.0 o superior) y las ranuras del ritmo por host. Va con clave
  (`REDIS_PASSWORD` en sops), sin exposición fuera de la isla y con `maxmemory-policy noeviction`, para que no desalojen
  el contador.
- Variable nueva: `RESCATE_RED_REDIS_CONEXION`, el nombre de la conexión Redis (por omisión `default`).
- Si la libcurl de la imagen no trae brotli, las respuestas `br` se rechazan (`codificacion_no_soportada`) y esos sitios
  quedan en gap. Conviene una imagen con brotli.
