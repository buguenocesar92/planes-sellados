# CI del Xeon: descargas que se cuelgan o fallan en las VM (1-dic-2026)

Diagnóstico de solo lectura: no se tocaron slots, VM vivas, configuración del host ni imagen.
Fuentes: logs de los jobs en GitHub, consola serie `/var/lib/ci-xeon/logs/slot-1.20261201-121635.log`,
`~/Dev/scripts/ci-xeon` (guest/provisionar.sh, host/qemu-vm, config.sh) y el código de setup-php
en el SHA fijado `eb7c497e`.

## (a) setup-php colgado (seguridad-graneros, job 142736583650, xeon-ci-1, «Escenarios de terreno»)

**Evidencia**
- El job colgado ejecutó `run.sh` a las 15:04:52 UTC y no escribió nada hasta la cancelación a las 15:16:26.
  Nunca llegó a imprimir `==> Setup PHP`.
- Dos jobs sanos del mismo workflow hoy (142585100366 y 142510841994):
  - estuvieron 38 a 51 s en silencio antes de `==> Setup PHP`;
  - después tardaron 2 a 2,5 min más hasta `Installed PHP 8.5.13`.
  - Es decir, **cada job instala PHP desde internet**.
- La fase silenciosa es `self_hosted_setup` → `self_hosted_helper >/dev/null 2>&1` (unix.sh:286).
  Esa función ejecuta `install_packages apt-transport-https … autoconf automake gcc g++ gnupg` (linux.sh:24).
- La imagen dorada no trae autoconf, automake ni apt-transport-https (provisionar.sh:55-61). Además borra
  `/var/lib/apt/lists/*` (provisionar.sh:373). Entonces `apt install` falla y setup-php hace un
  `apt-get update` completo de los repos de Ubuntu sin mostrar nada (linux.sh:39 → ppa.sh:45).
- Después agrega el PPA ondrej/php: consulta la API de Launchpad, keyserver.ubuntu.com y
  ppa.launchpadcontent.net, y descarga PHP 8.5 con 9 extensiones.
- PHP 8.5 no está horneado en la imagen. La caché nocturna de dependencias cubre composer, npm,
  Playwright y Node, pero no los paquetes apt de PHP.

**Causa raíz**
- La red de usuario de QEMU (`-netdev user`, host/qemu-vm:88) congela conexiones TCP sin cerrarlas.
  Ya está documentado en provisionar.sh:189 y config.sh:232 (incidente del 4-oct).
- Las defensas que existen no alcanzan a apt:
  - `~runner/.curlrc` solo lo leen los `curl` del usuario runner;
  - `http.lowSpeed*` solo aplica a git;
  - el keepalive del kernel (sysctl) solo actúa en sockets con SO_KEEPALIVE, y apt no lo activa.
- apt corre sin `Acquire::Retries`, y su salida va a /dev/null. Si una conexión del `apt-get update`
  queda congelada, el paso espera hasta que GitHub lo cancela.
- El detector de VM colgada no lo atrapa porque su ventana es de 1800 s (config.sh, `CI_COLGADA_VENTANA`).

**Descartado o menos probable**
- DNS: la VM usa 1.1.1.1, 9.9.9.9 y 8.8.8.8 con caché obsoleta de 1 h (provisionar.sh:41-49). Un fallo
  de DNS daría error rápido, no 11 min mudo.
- MTU: slirp termina el TCP en el host, así que la VM no negocia el MTU del camino.
- Proxy: no hay ninguno configurado.
- **No puedo excluir** que el servicio de Launchpad o del PPA estuviera lento a esa hora. Sin la salida
  de apt no hay forma de saber qué URL quedó colgada. Ese es justamente el segundo problema: la
  falla es invisible.

## (b) ffmpeg-static no descarga (seguridad-graneros)

- `ffmpeg-static` 5.3.0 llega como dependencia de desarrollo vía `demo-engine` (package-lock.json:3528).
- Su postinstall baja el binario `b6.1.1` desde github.com/eugeneware/ffmpeg-static/releases con el
  cliente HTTP de Node (install.js:100-108: 30 s de timeout, retry). Como no usa curl, `.curlrc` no le aplica.
- El binario no queda en la caché de npm. El FileCache del paquete vive en `~/.cache/ffmpeg-static`
  (install.js:80) y no forma parte de la caché de dependencias del Xeon.
- Mirror: el paquete acepta `FFMPEG_BINARIES_URL` (package.json:13).
- **No vi el log del fallo**, así que no sé si fue un timeout o un código HTTP. Hace falta el id del job
  para confirmarlo.

## (c) gitleaks: curl 22 (scaffold-laravel-filament-pwa #207, job 142584456133, xeon-ci-2)

- `curl -sfLO …/gitleaks_8.30.1_linux_x64.tar.gz` falló en **0,9 s** con código 22, es decir HTTP ≥ 400.
  No es un cuelgue de red.
- Los assets existen en la release v8.30.1, así que fue un rechazo transitorio de GitHub o de su CDN.
- Que fallara sin reintentar indica un 4xx: curl `--retry` no reintenta 403 ni 404, y un 429 o 5xx
  habría esperado al menos 1 s antes de reintentar.
- El código exacto no se ve porque el workflow usa `-s` sin `-S`.
- Todas las VM salen a internet por la misma IP pública y descargan sin autenticar.

## Propuesta de arreglo durable, por costo

Todo se aplica en la **imagen dorada** con `sudo` y lo hace César.

**Esperar** a que termine el release 2 de seguridad (#407). Además, `~/Dev/scripts/ci-xeon` está en la rama
de otra sesión (feature/ci-prioridad-deploy-20261129). El cambio va en una rama propia desde develop,
con PR y test bats.

### 1. apt robusto y visible (barato)

`/etc/apt/apt.conf.d/80-ci-xeon` en provisionar.sh:

```
Acquire::Retries "3";
Acquire::http::Timeout "30";
Acquire::https::Timeout "30";
```

Además:
- No borrar `/var/lib/apt/lists` al final de la provisión. Así `apt install` de algo ya instalado no
  dispara un `apt-get update`.
- Agregar autoconf, automake y apt-transport-https al `apt-get install`. Con eso el `self_hosted_helper`
  de setup-php queda sin red.

### 2. Hornear PHP 8.5 y las extensiones en la imagen

En provisionar.sh, desde el PPA ondrej/php en la VM de mantenimiento:
- `php8.5-{cli,dev,mysql,redis,gd,intl,zip,bcmath,gmp,opcache}`; pcntl viene en cli;
- esa es la unión de las extensiones que piden los workflows de muni.

Efectos:
- Con `/usr/bin/php8.5` y `php-config8.5` presentes, setup-php toma la rama «Found/Switched» y no
  descarga nada (linux.sh:290-305).
- Las extensiones ya cargadas no se reinstalan.
- El timer semanal actualizar-imagen.sh ya hace `apt upgrade`, así que los parches de PHP siguen entrando.
- Se ahorran unos 3 min por job además de quitar el punto de falla.

### 3. Binarios de releases en la caché de dependencias

gitleaks, trivy y ffmpeg b6.1.1, con versión fija y verificación de checksum, construidos por la VM
nocturna de actualizar-cache.sh, que ya tiene ese aislamiento:
- ffmpeg: precargar `~runner/.cache/ffmpeg-static` en la caché montada. Si la ruta del FileCache no calza,
  usar `FFMPEG_BINARIES_URL` contra un archivo local.
- gitleaks: el workflow del scaffold debe saltar la descarga si `gitleaks version` ya responde 8.30.1.
  Ese es un cambio del repo y queda para su sesión.

### 4. curl de los workflows (barato)

Agregar en `~runner/.curlrc`:

```
retry-all-errors
retry-delay = 5
connect-timeout = 20
show-error
```

- `retry-all-errors` cubre el 403/429 transitorio de (c).
- `show-error` deja ver el código HTTP aunque el workflow use `-s`.

### 5. Detector de VM colgada (opcional)

- No bajar la ventana global: subirla a 1800 s fue por falsos positivos en el mismo paso.
- Sí se puede poner `timeout-minutes` por paso en los workflows, para que un cuelgue falle rápido en vez
  de esperar la cancelación. Eso es por repo.

**Orden sugerido:** 1 y 4 (una sola imagen nueva), después 2 y por último 3.

**Validación:**
- Repetir los 3 casos en una VM de prueba que no sea un slot vivo, con la red cortada a mitad de la
  descarga (iptables DROP en el guest) para simular el congelamiento.
- Medir el tiempo de «Setup PHP» antes y después.
