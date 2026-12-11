# sslmode disable — kit Hefesto Métricas (Umami + Supabase)

- Repo: `hefesto-metricas-umami-supabase-integracion-5dic`
- Worktree: `/home/cesar/Dev/ai-worktrees/hefesto-metricas-umami-supabase-integracion-5dic`
- Rama: `feature/integracion-umami`
- Commit: `288b5db` (local, sin push)

## Patron encontrado

| Fichero | Que hacia |
|---|---|
| `ops/preflight.sh` | `psql` contra la base: solo exigia la CA cuando el modo verificaba el certificado; `disable`/`prefer`/`require` con cualquier host |
| `ops/urls.mjs` | construye `DATABASE_URL` y `DIRECT_DATABASE_URL` con el `sslmode` que venga del entorno, sin mirar el host |

El host llega por `DB_HOST` -> `HEFESTO_DB_HOST` -> `PGHOST` y el modo por
`DB_SSLMODE` -> `HEFESTO_DB_SSLMODE` -> `PGSSLMODE`. Peor que en los otros
kits: `urls.mjs` es el punto donde la app (y Prisma Migrate) abre la conexion,
y traducia cualquier modo distinto de `disable` a `sslmode=require` para la
URL de Prisma, es decir, cifrado sin verificar el servidor.

## Criterio nuevo

Mismo guard comun (`ops/tls_destino.sh`) y la misma regla en `urls.mjs`:

- Destino **local o efimero** (loopback o nombre de un servicio del compose del
  ensayo): cualquier modo, `disable` incluido.
- Destino **remoto** (FQDN o IP que no sea loopback): solo `sslmode=verify-full`.
  En `urls.mjs` eso significa que la URL de Prisma vuelve a llevar la CA
  (`sslcert` + `sslaccept=strict`), que es lo que ya hacia para `verify-full`.

En `urls.mjs` el fallo es un arranque abortado (`databaseUrls` lanza), no una
conexion en claro.

## Test que lo fija

`tests/tls_destino.bats` (17 pruebas): las 14 del guard y del `preflight`
(remoto con `disable`/`prefer`/`require`/`verify-ca` se rechaza; remoto con
`verify-full` y CA se admite; loopback y nombre de servicio se admiten; host
vacio y modo desconocido se rechazan) mas tres sobre `urls.mjs`:

- `urls.mjs` no construye una URL sin verificar contra un host remoto;
- acepta un host local con `disable`;
- acepta un host remoto con `verify-full`.

Suite completa del kit: **43 pruebas, 0 fallos** (antes 18).

## Resultado del ensayo

`tests/ensayo_restauracion.sh` (Postgres efimero real en Docker, ciclo
respaldo -> borrado -> restauracion):

```
ENSAYO_UMAMI_EXIT=0
restored_rows=1
```

Sigue funcionando: el ensayo fija `DB_HOST=127.0.0.1` y `DB_SSLMODE=disable`
(loopback, destino local).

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
