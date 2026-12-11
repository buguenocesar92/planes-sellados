# sslmode disable — kit Hefesto Activos (Snipe-IT + MariaDB)

- Repo: `hefesto-activos-snipeit-mariadb`
- Worktree: `/home/cesar/ai-worktrees/hefesto-activos-snipeit-mariadb-minimax-cierre`
- Rama: `feature/integracion-activos-cierre`
- Commit: `de904c0` (local, sin push)

## Patron encontrado

MariaDB, no Postgres: el equivalente de `sslmode=disable` aqui es `DB_SSL`.

| Fichero | Que hacia |
|---|---|
| `compose.yaml` | `DB_HOST: db` (servicio local del compose) y `DB_SSL: "false"` |
| `scripts/coolify-check.sh` | validaba las clausulas 1 y 2 del contrato Coolify pero **no de donde venia la base**: un compose con `DB_HOST` apuntando a un host remoto y `DB_SSL=false` pasaba el chequeo |

Este kit no monta ninguna CA, asi que no puede verificar el certificado de un
servidor remoto: la unica conexion admisible es al servicio `db` del propio
compose, por la red interna de Docker. Con `DB_HOST` parametrizado a una base
real, el trafico de MariaDB (con la clave) viajaba sin cifrar ni verificar.

## Criterio nuevo

- `scripts/tls_destino.sh` (guard comun, el mismo fichero que en los kits con
  Postgres): el modo de MariaDB (`DB_SSL` on/off) se trata como "sin verificar"
  para un destino remoto, igual que `disable`/`prefer`/`require` en Postgres.
  Destino **local o efimero** (loopback o nombre de un servicio del compose) ->
  se admite; destino **remoto** -> se rechaza.
- `scripts/coolify-check.sh` gains una clausula 3: los hosts de base que llegan
  al render tienen que ser locales. Si no hay ningun host de base en el render,
  el checker falla (falla cerrado). El comprobador acepta ahora un compose
  alternativo como argumento (ruta absoluta o relativa a la raiz) para poder
  probar el caso remoto.

## Test que lo fija

`tests/tls_destino.bats` (12 pruebas): las 10 del guard (host remoto con TLS
desactivado o con `disable`/`require`/`verify-ca` se rechaza; remoto con
`verify-full` y CA se admite y sin CA se rechaza; el servicio local `db` con
TLS desactivado se admite; host vacio se rechaza) mas dos del comprobador:

- acepta la base en el servicio local (exit 0);
- **rechaza una base remota con TLS desactivado** (exit 1).

Comprobado que el test detecta el defecto: el comprobador de `HEAD` (antes del
cambio) certificaba el compose con `DB_HOST` remoto y `DB_SSL=false`
("OK: compose.yaml cumple puntos 1 y 2 del contrato", exit 0).

Suite completa del kit: **55 pruebas, 0 fallos** (antes 35).

## Resultado del ensayo

`tests/ensayo-restauracion.sh` (MariaDB efimera real en Docker, ciclo
respaldo -> borrado -> restauracion):

```
ENSAYO_SNIPEIT_EXIT=0
restored_rows=1  tables_after_restore=62  restored_files=1 (storage)
```

Sigue funcionando: el ensayo usa el servicio `db` del propio compose, que es
el destino local que el guard admite.

## Escáneres

- `red-team-fuzzer .` -> 0 ALTO, 0 MEDIO (exit 0).
- `universal-pattern-detector --with-semgrep .` -> 0 ALTO, 0 MEDIO, 0 BAJO (exit 0).
- `gitleaks detect --no-git` -> sin fugas (exit 0).
- `shellcheck -S warning -x` y `bash -n` -> limpios.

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
