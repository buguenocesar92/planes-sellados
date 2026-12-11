# Script de estado de Coolify — kit Hefesto Comunidad (Discourse)

- Repo: `hefesto-comunidad-discourse`
- Worktree: `/home/cesar/Dev/personal/mvp/hefesto-comunidad-discourse`
- Rama: `feature/minimax-integracion-grupo-a-discourse`
- Commit: `65cb862` (local, sin push)

## Los dos hallazgos

### 1. Inyeccion de comando (la URL interpolada en el shell remoto)

El script montaba el comando remoto asustando el marcador:

```sh
cmd="${CONSULTA_REMOTA/__URL__/$URL}"
respuesta="$(printf '%s' "$TOKEN" | ssh -o BatchMode=yes "$HOST_SSH" "$cmd")"
```

La URL acababa dentro de una linea de shell **del servidor remoto**. La
proteccion era un filtro de caracteres (`[^A-Za-z0-9._:/-]`) aplicado con
`grep`, que es **por linea**: un `\n` en la URL hacia pasar el filtro (grep ve
dos lineas, cada una sin caracteres prohibidos) y la URL se partia en dos
lineas de shell remoto.

### 2. Bypass del allowlist de loopback

El host se recortaba a mano:

```sh
host_de_la_url() { ... "${resto##*@}" ... }
es_loopback() { case "$1" in 127.*|localhost|::1|'[::1]') return 0 ;; esac; }
```

Dos fallos:

- **`127.*` es un prefijo, no un loopback**: `http://127.0.0.1.atacante.example`
  pasaba el allowlist y el bearer (el token del panel) viajaba **en claro** a un
  host del atacante. Lo mismo con `localhost.atacante.example` en la rama
  remota, donde el `case` del servidor remoto tenia el mismo `127.*`.
- **La URL podia llevar usuario y contrasena** (`http://user:pass@host/`), y el
  recorte `##*@` la hacia pasar en silencio.

Ademas no se comprobaba que la API no respondiera con una redireccion.

## Criterio nuevo

- **La URL se parsea con un parser** (`urllib.parse.urlsplit`), no se recorta a
  mano. De ahi salen esquema y host.
- **Usuario/contrasena en la URL: rechazados.** El bearer no viaja en la URL.
- **Caracteres de control: rechazados**, antes de parsear y tambien en el
  servidor remoto.
- **Loopback exacto**: `127.0.0.1`, `::1`, `localhost`. Sin prefijos.
- **No se siguen redirecciones**: un 3xx es un fallo, no se reintenta en otro
  sitio (se mira el codigo HTTP).
- **En modo SSH la URL no se interpola**: al servidor se le manda un **script
  fijo** y la URL viaja **como dato por stdin** (primera linea), junto con el
  token (resto). El token sigue sin aparecer nunca en los argumentos del
  proceso.
- **Misma regla en las dos ramas**: las dos parsean la URL, rechazan
  credenciales y caracteres de control. La diferencia es legitimately del
  alcance de la comprobacion de red: en la rama directa el bearer sale de esta
  maquina, asi que el http en claro solo vale para loopback; en la rama SSH el
  bearer llega cifrado al servidor y **es el servidor** el que comprueba que su
  destino (el panel) sea loopback o una direccion de su propia red local (el
  panel sin TLS que hay detras del tunel).

## Test que lo fija

`tests/estado_coolify_url.bats` (11 pruebas):

- un `http://` a un host que no es loopback se rechaza (exit 6);
- un host que **empieza** por `127.0.0.1` pero no es loopback se rechaza;
- un `localhost` con sufijo se rechaza;
- una URL con usuario/contrasena se rechaza;
- una URL con caracteres de control se rechaza;
- un esquema que no es http/https se rechaza;
- un `https://` a cualquier host se acepta (el fallo, si hay, es de conexion);
- un `http://` en loopback se acepta (tunel SSH);
- **en modo SSH la URL no aparece en ningun argumento del `ssh`** (se usa un
  `ssh` de mentira que graba sus argumentos);
- **en modo SSH la URL viaja por stdin** (primera linea) con el token
  (segunda linea);
- el token nunca viaja en los argumentos del proceso.

Comprobado que el test detecta el defecto: el script de `HEAD` falla 5 de las
11 pruebas (el host `127.0.0.1.atacante.example`, las credenciales en la URL,
los caracteres de control y las dos del modo SSH).

## Resultado

- Suite del repo: **51 pruebas, 0 fallos** (antes 40).
- `shellcheck -S warning -x`: limpio.
- No se hizo push, PR ni merge.
