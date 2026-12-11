# sslmode disable — kit Hefesto Boletines (listmonk + Supabase)

- Repo: `hefesto-boletines-listmonk-supabase-cierre-7dic`
- Worktree: `/home/cesar/Dev/ai-worktrees/hefesto-boletines-listmonk-supabase-cierre-7dic`
- Rama: `feature/minimax-cierre-contrato-7dic`
- Commit: `4e97628` (local, sin push)

## Patron encontrado

El destino de Postgres y el modo TLS llegan por variable de entorno
(`POSTGRES_HOST` -> `PGHOST`, `DB_SSLMODE` -> `PGSSLMODE`), y el compose fija
`DB_SSLMODE=disable` cuando la base es el Postgres del propio proyecto
(`supabase-pg`, red interna de Compose).

| Fichero | Que hacia |
|---|---|
| `ops/preflight.sh` | `psql` contra la base: aceptaba `PGSSLMODE=disable`/`prefer`/`require` con cualquier host |
| `ops/configure.sh` | `psql` contra la base: mismo problema |

Con eso, apuntar el kit a una base real con `DB_SSLMODE=disable` mandaba el
trafico (incluida la clave) en claro: el cambio era una linea en el `.env`.

## Criterio nuevo

Fallo cerrado con un guard comun (`ops/tls_destino.sh`):

- Destino **local o efimero** (loopback o nombre de un servicio del compose del
  ensayo, un solo rotulo DNS sin punto): se admite cualquier modo, incluido
  `disable`. Es el caso del compose del ensayo (`POSTGRES_HOST=supabase`) y del
  Postgres del propio proyecto.
- Destino **remoto** (un FQDN o una IP que no sea loopback): solo se admite
  `sslmode=verify-full` con la CA presente. `disable`, `allow`, `prefer`,
  `require` y `verify-ca` se rechazan: los tres primeros no verifican nada y
  los dos ultimos no comprueban el nombre del servidor.

El guard corre **antes de abrir el socket** en los dos scripts que conectan.

## Test que lo fija

`tests/tls_destino.bats` (14 pruebas):

- remoto + `disable` / `prefer` / `require` / `verify-ca` -> se rechaza;
- remoto + `verify-full` con CA -> se admite; sin CA -> se rechaza;
- loopback y nombre de servicio + `disable` -> se admite;
- host vacio y modo TLS desconocido -> se rechaza;
- el `preflight` con host remoto y `disable` aborta antes de conectar, y con
  host local deja pasar (se comprueba con un `psql` de mentira que devuelve 0).

Suite completa del kit: **66 pruebas, 0 fallos** (antes 44).

## Resultado del ensayo

`tests/ensayo-restauracion.sh` (Postgres efimero real, ciclo backup -> borrado
-> restore completo):

```
ENSAYO_EXIT=0  (reejecutado con el guard nuevo: ENSAYO OK)
seeded_rows=1  tables_after_drop=0  restored_rows=1  restored_files=1 (uploads)
ENSAYO OK
```

Sigue funcionando: el compose del ensayo levanta su Postgres efimero con
`POSTGRES_HOST=supabase` y `DB_SSLMODE=disable`, que es exactamente el destino
local que el guard admite.

## Escáneres

- `red-team-fuzzer .` -> 0 ALTO, 0 MEDIO (exit 0).
- `universal-pattern-detector --with-semgrep .` -> 0 ALTO, 0 MEDIO, 4 BAJO (los
  cuatro BAJO son de `scripts/restore.py` y `scripts/validar_catalogo.py`,
  preexistentes).
- `gitleaks detect --no-git` -> sin fugas (exit 0).
- `shellcheck -S warning -x` -> limpio en los scripts tocados.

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
