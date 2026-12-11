# sslmode disable — kit Hefesto Bóveda (Vaultwarden)

- Repo: `hefesto-boveda-vaultwarden-sqlite`
- Worktree: `/home/cesar/Dev/personal/mvp/hefesto-boveda-vaultwarden-sqlite`
- Rama: `feature/minimax-integracion-grupo-a-boveda`
- Commit de este cambio: `944f664` (local, sin push). El HEAD de la rama es
  `85ac6cf`: otro carril commiteo encima (`.gitleaks.toml`) y su commit lleva
  el nuestro como padre.

## Patron encontrado

La boveda usa SQLite (`DATABASE_URL: sqlite:///data/db.sqlite3`): no hay
conexion a Postgres. El patron aparece en el **comprobador del contrato
Coolify**, `scripts/coolify-check.sh`, que es la pieza que certifica los kits
con base `supabase-pg`:

| Fichero | Que hacia |
|---|---|
| `scripts/coolify-check.sh` | Con `KIND=supabase-pg` exigia `DB_SSLMODE=disable` y `DB_NAME=mvp_prueba` en el render, pero **no miraba a donde apuntaba la base**: un render con `DB_HOST` remoto y la verificacion desactivada pasaba el contrato |

Ademas, el `.env` temporal del render daba a toda variable `*_HOST` el valor
`https://ejemplo.invalid` (una URL, no un host), con lo que ni siquiera se
podia juzgar si el destino era local.

## Criterio nuevo

- `scripts/tls_destino.sh` (guard comun, mismo fichero que en los kits con
  Postgres): destino **local o efimero** (loopback o nombre de un servicio del
  compose) -> cualquier modo; destino **remoto** -> solo `sslmode=verify-full`
  con CA.
- El comprobador, en `KIND=supabase-pg`, extrae los hosts de base del render
  (`DB_HOST`, `POSTGRES_HOST`, `DATABASE_HOST`, `PGHOST`) y exige que sean
  locales: el contrato de `supabase-pg` es justamente conexion sin verificar
  contra el Postgres del propio proyecto, en la red interna de Compose. Un host
  remoto con `disable` no se certifica (sale con codigo 5).
- Las variables `*_HOST` del `.env` temporal pasan a valer `servicio-local`
  (un nombre de servicio local) en vez de una URL, para que el render sea
  juzgable. `COOLIFY_CHECK_DB_HOST` sobrescribe ese valor: lo usa la suite
  para comprobar el caso remoto.

## Test que lo fija

`tests/tls_destino.bats` (14 pruebas): las 12 del guard (remoto con
`disable`/`prefer`/`require`/`verify-ca` se rechaza; remoto con `verify-full`
y CA se admite y sin CA se rechaza; loopback y nombre de servicio se admiten;
host vacio y modo desconocido se rechazan) mas dos del comprobador:

- certifica un destino local con la verificacion desactivada (exit 0);
- **rechaza un host remoto con la verificacion desactivada** (exit 5).

Comprobado que el test detecta el defecto: el comprobador de `HEAD` (antes del
cambio) certificaba el render con `DB_HOST=db.ejemplo.example.invalid` y
`DB_SSLMODE=disable` (exit 0).

Suite completa del kit: **76 pruebas, 0 fallos** (antes 47).

## Resultado del ensayo

`scripts/ensayo_restauracion.sh` (SQLite real en un contenedor de Vaultwarden,
ciclo respaldo -> borrado -> restauracion):

```
ENSAYO_BOVEDA_EXIT=0
/alive del servicio restaurado: 200   integrity_check: ok   tablas: 29
item de boveda restaurado: PRUEBA-RESTAURACION-...
== RESULTADO: ciclo de respaldo y restauracion verificado sobre instancias reales
```

Sigue funcionando: la boveda no toca la red de la base, asi que el guard no
interviene; el ensayo no cambia.

## Escáneres

- `red-team-fuzzer .` -> 0 ALTO, 0 MEDIO (exit 0).
- `universal-pattern-detector --with-semgrep .` -> 0 ALTO, 0 MEDIO, 2 BAJO
  (los dos BAJO son de `scripts/respaldo_contrato.py`, preexistentes).
- `gitleaks detect --no-git` -> sin fugas (exit 0).
- `shellcheck -S warning -x` -> limpio en los scripts tocados.

## Nota de concurrencia

En este worktree habia un cambio sin commitear de otro carril
(`.gitleaks.toml`, modificado a las 12:40 por un barrido de todos los kits).
No se toco: el commit se hizo con `git commit --only` sobre los tres ficheros
de este cambio.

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
