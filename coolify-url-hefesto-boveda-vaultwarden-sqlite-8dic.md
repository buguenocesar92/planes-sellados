# Script de estado de Coolify — kit Hefesto Bóveda (Vaultwarden)

- Repo: `hefesto-boveda-vaultwarden-sqlite`
- Worktree: `/home/cesar/Dev/personal/mvp/hefesto-boveda-vaultwarden-sqlite`
- Rama: `feature/minimax-integracion-grupo-a-boveda`
- Commit: `9a6afb8` (local, sin push)

Este kit no tiene rama SSH (el panel se consulta en local o por un tunel), asi
que aqui no hay shell remoto: el punto a corregir es el **allowlist** y el
**parseo de la URL**.

## El hallazgo

El host se recortaba a mano de la URL:

```sh
ESQUEMA="${COOLIFY_URL%%://*}"
RESTO="${COOLIFY_URL#*://}"
...
HOST="${RESTO%%/*}"; HOST="${HOST%%:*}"
```

Con eso:

- la URL podia llevar **usuario y contrasena** (`http://user:pass@host/`), y el
  recorte los aceptaba en silencio: el token del panel no deberia viajar ahi;
- los **caracteres de control** no se rechazaban;
- no se comprobaba que la API no respondiera con una **redireccion**.

El allowlist de loopback de este repo ya era exacto (`127.0.0.1|localhost|::1`),
asi que el bypass del prefijo `127.*` no estaba aqui.

## Criterio nuevo

- **La URL se parsea con un parser** (`urllib.parse.urlsplit`): esquema y host
  de verdad.
- **Usuario/contrasena en la URL: rechazados.**
- **Caracteres de control: rechazados.**
- **Loopback exacto** (se mantiene): `127.0.0.1`, `::1`, `localhost`.
- **No se siguen redirecciones**: un 3xx es un fallo.

Los codigos de salida no cambian (2 para URL rechazada, 1 para lo demas), para
no romper la suite que ya existia.

## Test que lo fija

`tests/estado_coolify_url.bats` (7 pruebas): el host que solo empieza por
`127.0.0.1`, el `localhost` con sufijo, las credenciales en la URL, los
caracteres de control, el esquema no soportado, el `https://` a cualquier host
y el token fuera de los argumentos del proceso.

Comprobado que el test detecta el defecto: el script de `HEAD` falla 2 de las
7 (las credenciales en la URL y los caracteres de control).

## Resultado

- Suite del repo: **76 pruebas, 0 fallos** (antes 65).
- `shellcheck -S warning -x`: limpio.
- No se hizo push, PR ni merge.
