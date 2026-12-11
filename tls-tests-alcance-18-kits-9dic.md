# TLS destino — recuento de alcance (18 kits, 9-dic)

- Tarea: adaptar las suites que quedaban desfasadas tras el cambio del guard de
  destino TLS al **contrato vigente** (canónico
  `~/Dev/personal/mvp/hefesto-boletines-listmonk-supabase` HEAD `869dc0d`).
- Regla aplicada: ninguna aserción se relajó. Cada caso que fijaba el
  comportamiento viejo se reescribió para fijar el nuevo con la misma fuerza, y
  los que el canónico garantiza y la suite anterior no cubría se añadieron.

## Canónicos usados (no se tocaron)

| fichero | sha256 |
|---|---|
| `scripts/tls_destino.sh` | `233cd373f5938fb28ddb72902d25473e84a2b1a2dfdf21e8d2b0ab770b05f219` |
| `scripts/estado-coolify.sh` | `aef98d291c36fc8420784d1e37072d4ddb9de9c2ad3b2cebeb4caac297e97c1a` |
| `scripts/coolify-check.sh` | `113c08b97092d0e9deca07b07feaf37ed6d330194b773fefca132cd8fa7b84b1` (823 líneas, bloque de DSN embebido) |

El bloque de DSN canónico vive **embebido** en `coolify-check.sh`. En 9 kits se
creó además `scripts/verificar_base_de_datos.sh` como fichero aparte: donde su
código era una copia **anterior** del bloque (`sha 1b1004ab…`) se puso al día
(`sha ce08eb51…`, byte a byte con el bloque del canónico) **solo en los kits
cuyas suites adaptadas lo necesitan** (formbricks, signoz, openproject).

## Recuento

`bats` sobre las **72 suites** de los 18 kits (antes: 8 en rojo; después: **71 en
verde y 1 en rojo**, y el que queda no es un test desfasado sino el compose de un
kit).

## Suites adaptadas (7) — commits locales, sin push ni PR

| repo | suite | tests | rojo → verde | por qué el contrato nuevo exige otra expectativa |
|---|---|---|---|---|
| eventos-pretix-supabase | `tests/coolify-estado.bats` | 31 | 4/4 rojo (rc 1) → 31/31 verde (rc 0) | el `estado-coolify.sh` canónico usa códigos 2/1/3 (no 6/4), lee el token de un fichero 0600 y solo admite `http` por túnel SSH o peer WireGuard **declarados** |
| formularios-formbricks | `tests/tls_destino.bats` | 46 | 28/30 rojo (rc 1) → 46/46 verde (rc 0) | los 6 casos del parser de DSN anterior (`DSNS`) los sustituye el verificador canónico: plantilla del compose, `urllib.parse`, esquema raro falla cerrado, `SMTP_*` no es DSN, tipo sin confirmar = error, tres canales |
| observabilidad-signoz | `tests/tls_destino.bats` | 46 | 6/30 rojo (rc 1) → 46/46 verde (rc 0) | ídem que formbricks |
| proyectos-openproject | `tests/tls_destino.bats` | 29 | 1/28 rojo (rc 1) → 29/29 verde (rc 0) | el caso de la puerta miraba `scripts/coolify-check.sh`, que este kit no tiene: la garantía se comprueba sobre el verificador canónico, que es la pieza que existe |
| documentos-nextcloud | `tests/tls_destino.bats` | 5 | 1/5 rojo (rc 1) → 5/5 verde (rc 0) | el test ya fijaba el contrato vigente; el defecto era del comprobador (imprimía «contrato Coolify OK» antes de la puerta) |
| inventario-homebox | `tests/tls_destino.bats` | 28 | 1/28 rojo (rc 1) → 28/28 verde (rc 0) | ídem nextcloud |
| atencion-chatwoot | `tests/env_example.bats` | 9 | 3/9 rojo (rc 1) → 9/9 verde (rc 0) | el compose declara `HEFESTO_DB_LOCALES` y ningún `.env.example` la documentaba |

## Suites que quedan desfasadas (1)

- `formularios-formbricks | tests/compose.bats:97` (1/5, rc 1) — el **compose del
  kit** no cumple la política vigente del destino de la base (DSN con
  `${VAR:?mensaje con espacios}` y partidos en varias líneas → `host_no_parseable`;
  `CUBEJS_DB_HOST` sin `sslmode`; `HUB_DATABASE_URL` con tipo sin confirmar). El
  test está bien: es el compose el que hay que cambiar, y es el artefacto que se
  despliega. Decisión del dueño del kit.

## Hallazgos para el dueño del canónico / de los kits

1. **Verifier standalone anterior en 6 kits** (academia, actas, chatwoot, enlaces,
   nextcloud, inventario): `scripts/verificar_base_de_datos.sh` con sha
   `1b1004ab…` en vez de `ce08eb51…`. Consecuencia: su modo `--base-datos`
   **rechaza `SMTP_*` como si fuera una DSN** y **acepta el tipo de base sin
   confirmar** (justo lo contrario del contrato vigente). No se tocaron porque sus
   suites no lo comprueban.
2. **`tests/puerta_rota.py` sin versionar** en 4 kits (academia, actas, enlaces,
   openproject): la suite que lo usa no puede correr en CI. Se versionó en los 5
   kits tocados (sha `f2e10b0a`, idéntico en los 18).
3. **Ficheros del canónico sin versionar** en 11 kits: `scripts/estado-coolify.sh`
   (sha `aef98d29…`), `scripts/tls_destino.sh` (sha `233cd37…`) y el stub
   `scripts/tls_destino.sh.fail` (27 bytes, siempre `exit 1`, que nada invoca).
4. **La puerta del destino de la base iba después del mensaje de éxito** en 5
   kits (formbricks, signoz, nextcloud, inventario, chatwoot): el comprobador
   anunciaba «cumple el contrato» con una base que no lo cumplía. Corregido en
   esos cinco (el orden, como en el canónico). En los otros 13 kits con
   comprobador la puerta ya iba **antes** del mensaje de éxito (línea de la
   puerta = línea del mensaje − 1): no hubo que tocarlos.
5. **El guard se llamaba sin la lista de servicios** en formbricks y signoz: el
   guard canónico trata como remoto cualquier nombre de una sola etiqueta que no
   esté declarado, así que el comprobador rechazaba su propio compose. Corregido
   en los dos.
6. **`HEFESTO_DB_LOCALES` (chatwoot) vs `TLS_DESTINO_SERVICIOS` (canónico)**: dos
   nombres para la lista de destinos locales declarados. El canónico debería
   decir cuál manda; hoy conviven.
7. **Regla `*_DSN` del canónico demasiado amplia**: `SIGNOZ_OTEL_COLLECTOR_CLICKHOUSE_DSN`
   (ClickHouse) se rechaza con `tipo_base_no_confirmado` porque cualquier variable
   que acabe en `_DSN` se trata como variable de base y `clickhouse` no está en la
   lista de familias conocidas.
8. **`${VAR:?mensaje con espacios}` dentro de un DSN**: el verificador corta la
   URL en el espacio y la DSN queda sin host parseable (`host_no_parseable`). El
   canónico debería documentar que el mensaje de una variable obligatoria no
   puede llevar espacios (o permitirlo).
9. **gitleaks**: `observabilidad-signoz` trae un `.gitleaks.toml` que declara
   `[allowlist]` **y** `[[allowlists]]` → gitleaks 8.19+ aborta con error de
   configuración. Falso positivo conocido: `proyectos-openproject` (4) e
   `inventario-homebox` (2) tienen constantes sintéticas en tests que el preflight
   valida por formato; no se pueden cambiar sin romper el preflight.

## Escáneres (por repo tocado)

`red-team-fuzzer .` 0 · `universal-pattern-detector --with-semgrep .` 0 ·
`gitleaks` 0 salvo los dos casos de falso positivo del punto 9. Ninguno de los
cambios introduce hallazgos nuevos.
