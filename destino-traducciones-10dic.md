# Destino de base del kit `hefesto-traducciones-libretranslate` — 2026-12-10

Repo: `~/Dev/personal/mvp/hefesto-traducciones-libretranslate`
Rama: `feature/minimax-destino-base` (worktree `~/Dev/ai-worktrees/destino-base-traducciones`)
Commit local: `29db821` — sin push, sin PR, sin merge.

## 1. Qué base real tiene el kit

**Ninguna base de red.** La base del kit es un **fichero SQLite dentro del propio
servicio `app`**:

| Evidencia | Fichero:línea |
| --- | --- |
| `LT_API_KEYS_DB_PATH: /app/db/api_keys.db` (SQLite de las claves API) | `compose.yaml:27` |
| Volumen `keys` montado en `/app/db` | `compose.yaml:53` |
| El respaldo **vuelca volumenes**, no bases: `tar` de `keys` y `models` con el contenedor `filetools` | `scripts/backup.py:64-72`, `scripts/backup.py:129-134` |
| El manifiesto declara la base como `sqlite` | `scripts/respaldo_contrato.py:34` (`DATABASE = "sqlite"`) |
| La restauración copia ficheros de los volumenes | `scripts/restore.py:137-139` |
| `pg_dump`/`psql` en el kit | **ninguno** (grep de todo el repo) |

`app` es `libretranslate/libretranslate:v1.9.6` (`compose.yaml:20`). Los servicios
`permissions` y `filetools` **no son bases de datos**: son contenedores de utilidad
(`chown` de los volúmenes; `tar`/`find`/`cp` para respaldar). Antes usaban la
imagen `postgres:17-alpine`, lo que hacía que el compose **pareciese** un despliegue
con base de datos.

## 2. Qué se declaraba antes y por qué era una tautología

El compose declaraba en el servicio `app` (líneas 42-46 de la versión anterior):

```yaml
DB_DESTINO_SERVICIOS: app
TLS_DESTINO_SERVICIOS: app
PGHOST: app
PGSSLMODE: disable
PGSSLROOTCERT: ''
```

El `PGHOST` apuntaba **a la propia aplicación**, y `TLS_DESTINO_SERVICIOS` la
incluía **en su propia lista blanca** de "servicios locales". El guard
(`ops/tls_destino.sh`) clasifica de local cualquier host que esté en esa lista, así
que:

1. el destino declarado no era una base de datos: era la app;
2. la comprobación que lo daba por bueno la fazia el **mismo fichero** que declaraba
   el destino → **tautología**, sin ninguna comprobación real;
3. `PGSSLMODE: disable` no era el problema (es admisible para un destino local),
   sino que el **destino local** no existía.

Medido: el verificador canónico daba **0** (verde) sobre esa declaración, es decir,
la puerta pasaba sobre una ficción.

### El detalle que obliga a tocar más que las cuatro líneas

Quitar las cinco declaraciones **deja la puerta en rojo**, porque el verificador
canónico infiere "este servicio habla con PostgreSQL" del `depends_on` de `app` →
`permissions`, cuya imagen era `postgres:17-alpine`; sin DSN declarada, la regla
`sin_dsn` del canónico salta:

```
FAIL: sin_dsn: app/-/- host='-' sslmode=''      (exit 1)
```

Es decir: **la imagen de PostgreSQL de los contenedores de utilidad era la raíz de
la ficción**. Mientras `app` dependiera de un servicio con imagen de PostgreSQL, la
única forma de dejar la puerta verde era volver a apuntar el destino a un servicio
del compose — o sea, a la propia app o a una utilidad. Por eso los contenedores de
utilidad pasan a la imagen de **Alpine** (solo necesitan shell y utilidades
básicas; comportamiento de `tar -czf`, `cp -R`, `sha256sum`, `find -mindepth` y
`chown` verificado con Docker real), y el compose se queda **sin ninguna imagen de
PostgreSQL**.

## 3. Qué se cambió (ficheros y líneas)

| Fichero | Cambio |
| --- | --- |
| `compose.yaml` | `permissions`: imagen `postgres:17-alpine` → `alpine:3.22@sha256:5291449c…` (líneas 3-8, con el porqué). `app`: **eliminadas** las 5 declaraciones de destino y el comentario que las justificaba (antes 37-46; ahora 42-46 el comentario nuevo). `filetools`: misma imagen de utilidad (líneas 91-93). |
| `deploy/compose.yaml` | **copia byte a byte** de `compose.yaml` (el test `cmp` de `tests/deploy.bats:39` lo fija; `cmp` → idénticos). |
| `scripts/verificar_destino_base.sh` (nuevo, 231 líneas) | Verificador **de este kit** (no el canónico): comprueba la mitad que el canónico no puede —que un destino local declarado sea de verdad un **servidor de base de datos** de este compose, y que la lista blanca no traiga nada más que servidores de base de datos—. |
| `tests/destino_base.bats` (nuevo, 11 casos) | Los casos que se detallan en §4. |
| `catalogo.yaml` | Componente: `PostgreSQL (imagen de utilidad…)` → `Alpine (imagen de utilidad…)` (líneas 30-33). `base_de_datos`: ahora dice explícitamente que **no hay base de red** y que la puerta de destino TLS **no aplica** (caso Q del canónico) — líneas 34-38. |
| `deploy/README.md` | Tabla de servicios con la imagen nueva (líneas 18-24) y §8 "Destino de los datos" rehecha: por qué ya no se declara destino y qué verifica cada puerta. |
| `docs/CONTRATO-RESPALDO.md` | §5 rehecha (mismo criterio, sin la declaración ficticia). |
| `docs/INSTALACION.md` | Sección "Destino de los datos" rehecha. |
| `tests/ensayo-restauracion.sh` | `IMAGEN_UTIL` → la imagen de Alpine (la del compose). |

**No se tocaron** `ops/tls_destino.sh`, `scripts/verificar_base_de_datos.sh`,
`scripts/estado-coolify.sh` ni `scripts/respaldo_contrato.py`.

## 4. Los casos del test y su resultado

`tests/destino_base.bats` (nuevo) — **rojo registrado antes del arreglo**:

| # | Caso | Antes del arreglo | Después |
| --- | --- | --- | --- |
| 1 | un destino declarado que no es un servidor de base de datos se rechaza (`PGHOST: app`) | **ok** (fixture) | ok |
| 2 | la lista blanca no puede traer al servicio de la aplicación (`db,app`) | **ok** (fixture) | ok |
| 3 | la lista blanca no puede traer un servicio que no existe (`db,fantasma`) | **ok** (fixture) | ok |
| 4 | el destino declarado tiene que estar en la lista blanca | **ok** (fixture) | ok |
| 5 | un destino local contra un PostgreSQL de verdad es verde (**caso legítimo → 0**) | **ok** (fixture) | ok |
| 6 | un compose sin base de red no declara destino y es verde | **ok** (fixture) | ok |
| 7 | **el compose del kit no declara ningún destino de datos** | **not ok** (rojo) | ok |
| 8 | **el compose del kit no usa ninguna imagen de PostgreSQL** | **not ok** (rojo) | ok |
| 9 | **el compose del kit pasa el verificador del destino declarado** | **not ok** (rojo) | ok |
| 10 | el compose del kit sigue entrando por la puerta canónica del destino | ok | ok |
| 11 | el compose del kit y el de deploy son el mismo fichero | ok | ok |

Rojo: `bats tests/destino_base.bats` → `not ok 7`, `not ok 8`, `not ok 9`,
**exit 1**. Verde: `bats tests/destino_base.bats` → 11 ok, **exit 0**.

Motivo del rojo del caso 9 (evidencia del propio verificador):

```
FAIL: app: la lista blanca TLS_DESTINO_SERVICIOS declara 'app', que no es un servidor de base de datos de este compose (imagen: libretranslate/…)
FAIL: app: el destino declarado PGHOST='app' es el servicio 'app' de este compose, que no es un servidor de base de datos (imagen: libretranslate/…)
```

## 5. Verificación

| Comprobación | Resultado |
| --- | --- |
| `bats tests/` (suite del repo) | **137 ok, 0 fallos, exit 0** (126 preexistentes + 11 nuevos) |
| `bash scripts/verificar_base_de_datos.sh compose.yaml` (canónico, versión del repo) | **exit 0** |
| El mismo verificador contra el compose, con la **versión nueva del canónico** del carril paralelo (`~/Dev/ai-worktrees/tlsfix-libretranslate`, sha `64e11e5d…`) | **exit 0** |
| `bash scripts/coolify-check.sh --base-datos` (compose y deploy) | **exit 0** |
| `red-team-fuzzer .` | **exit 0** — 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | **exit 0** — 0 ALTO, 0 MEDIO, 6 BAJO (los 6 son preexistentes en `backup.py`, `respaldo_contrato.py` y `restore.py`, ficheros que no se tocaron) |
| `gitleaks detect --source . --no-git --no-banner --redact --exit-code 1 --config .gitleaks.toml` | **exit 0** — `no leaks found` |
| `shellcheck -S style -x` sobre el fichero nuevo | **exit 0** (limpio) |
| `python3 -m compileall -q scripts` | **exit 0** |
| **Ensayo real** `bash tests/ensayo-restauracion.sh` (Docker de verdad) | **exit 0** — `ENSAYO REAL OK: respaldo verificado, restaurado y destino ocupado rechazado`; sha256 idéntico en origen y destino, y la segunda restauración rechazada con **5** |

## 6. Avisos para el coordinador

1. **El canónico del guard no se tocó**, pero mi rama tiene la copia **anterior**
   del guard (`ops/tls_destino.sh` sha `233cd373…`, `verificar_base_de_datos.sh`
   sha `8ec895af…`, `estado-coolify.sh` sha `aef98d29…`). Las shas que da el
   encargo (`c075b94c…` / `64e11e5d…` / `46dbfa08…`) son las del **canónico
   nuevo**, que está instalando en paralelo el carril
   `~/Dev/ai-worktrees/tlsfix-libretranslate` (mismo repo, rama `coolify`).
   `46dbfa08…` (estado-coolify) es el de los kits hermanos
   (`hefesto-boveda-vaultwarden-sqlite`, `hefesto-boletines-listmonk-supabase`).
   Mi rama **no toca** esos tres ficheros, así que los dos carriles encajan sin
   conflicto; y el compose corregido pasa **las dos** versiones del verificador.
2. **La base de la rama**: el encargo pedía `origin/develop`, pero ese remote no
   existe (el repo tiene `origin/coolify` y `origin/main`) y el `develop` local
   (561b2b0) es **anterior** al guard, al `deploy/` y a la suite. La rama sale de
   `d7ba3d5` (la punta de `coolify`, 14 commits por delante de `origin/coolify`),
   que es donde vive el compose con la declaración ficticia.
3. **Suite en rojo en el CI, y no es de este cambio**: `shellcheck -S style -x` ya
  (findaba) tres avisos *info* (`ops/gateway-start.sh:4` SC2016,
   `tests/ensayo-restauracion.sh` SC2329 y SC2012) en la base, sin tocar. Con
   `-S style` shellcheck sale con 1 → el paso "Shellcheck limpio" del CI está en
   rojo desde antes. Corregirlo es de otro carril.
4. `tests/coolify_base_datos.bats` tiene un caso llamado "el compose de este kit
   declara el destino de datos y la puerta lo acepta": **sigue en verde** (la
   puerta no tiene nada que juzgar), pero su nombre ya no describe la realidad.
   No se tocó ese fichero porque el carril paralelo lo está editando; el
   criterio nuevo está en `tests/destino_base.bats`.
