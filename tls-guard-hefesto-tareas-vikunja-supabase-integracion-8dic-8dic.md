# sslmode disable — kit Hefesto Tareas (Vikunja + Supabase)

- Repo: `hefesto-tareas-vikunja-supabase-integracion-8dic`
- Worktree: `/home/cesar/Dev/ai-worktrees/hefesto-tareas-vikunja-supabase-integracion-8dic`
- Rama: `feature/minimax-integracion-vikunja-8dic`
- Commit: `d0400a6` (local, sin push)

## Patron encontrado

| Fichero | Que hacia |
|---|---|
| `ops/preflight.sh` | `psql` contra la base: aceptaba `PGSSLMODE` = `disable`/`allow`/`prefer`/`require`/`verify-ca` con cualquier host, y solo exigia la CA cuando el modo era `verify-full` |

El host llega por `DB_HOST` -> `PGHOST` y el modo por `DB_SSLMODE` ->
`PGSSLMODE`. Con `DB_SSLMODE=disable` y un `DB_HOST` remoto, el trafico de
Postgres (incluida la clave) viajaba en claro o sin verificar el servidor.

## Criterio nuevo

Fallo cerrado con el guard comun (`ops/tls_destino.sh`), antes de abrir el
socket:

- Destino **local o efimero** (loopback o nombre de un servicio del compose del
  ensayo): cualquier modo, `disable` incluido.
- Destino **remoto** (FQDN o IP que no sea loopback): solo `sslmode=verify-full`
  con la CA. Se rechazan `disable`, `allow`, `prefer`, `require` (cifra pero no
  verifica la identidad del servidor) y `verify-ca` (la CA sola no comprueba el
  nombre).

El guard sustituye tambien la lista de modos validos del preflight: un modo
desconocido se rechaza con mensaje, no se pasa en silencio.

## Test que lo fija

`tests/tls_destino.bats` (14 pruebas): remoto con `disable`/`prefer`/
`require`/`verify-ca` se rechaza; remoto con `verify-full` y CA se admite y sin
CA se rechaza; loopback y nombre de servicio con `disable` se admiten; host
vacio y modo desconocido se rechazan; el `preflight` con host remoto aborta
antes de conectar y con host local deja pasar (con un `psql` de mentira).

Suite completa del kit: **108 pruebas, 0 fallos** (antes 86).

## Resultado del ensayo

`tests/ensayo_restauracion.sh` (Postgres efimero real en Docker, ciclo
respaldo -> borrado -> restauracion):

```
ENSAYO_VIKUNJA_EXIT=0
restored_rows=1  restored_files=1 (filetools:/files)
```

Sigue funcionando: el ensayo fija `DB_HOST=127.0.0.1` y `DB_SSLMODE=disable`
y el `preflight` comparte el espacio de red del contenedor efimero
(`network_mode: "service:pgensayo"`), o sea, loopback: destino local.

## Escáneres

- `red-team-fuzzer .` -> 0 ALTO, 0 MEDIO (exit 0).
- `universal-pattern-detector --with-semgrep .` -> 0 ALTO, 0 MEDIO, 0 BAJO (exit 0).
- `gitleaks detect --no-git` -> sin fugas (exit 0).

## Ampliacion del 8-dic (segunda ronda)

### `verify-ca` deja de ser un modo valido

`verify-ca` verifica la cadena contra la CA pero **no comprueba que el nombre
del host coincida con el certificado**: para un destino remoto es tan inseguro
como `disable`. A partir de ahora el unico modo verificado es `verify-full` y
`verify-ca` se rechaza siempre, con un mensaje que explica por que
("no comprueba que el nombre del host coincida con el certificado").

### La CA que se exige es la raiz dedicada a ese PostgreSQL

El guard ya no se conforma con que el fichero de la CA exista: exige que sea
un fichero PEM con el certificado de **ese** PostgreSQL. Se rechazan:

- el bundle generico del sistema (`/etc/ssl/certs/ca-certificates.crt`,
  `/etc/pki/tls/certs/ca-bundle.crt`, `/etc/ssl/cert.pem`, ...);
- un fichero sin ningun certificado PEM;
- un fichero con mas de 5 certificados (eso es un bundle, no la raiz).

### Test que lo fija

`tests/tls_destino.bats` (casos nuevos): `verify-ca` se rechaza tambien con un
destino local; la CA generica del sistema no vale; una CA sin PEM no vale; una
CA con 40 certificados no vale. La CA de prueba de la suite paso a ser un PEM
de verdad.

**Ensayos**: siguen en verde, porque el ensayo real usa loopback o el nombre
del servicio del compose del ensayo con `disable` (destino local), que es el
unico caso sin TLS que queda.
