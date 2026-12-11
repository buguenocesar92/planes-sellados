# sslmode disable — inventario de los demas kits con el patron (8 dic 2026)

Barrido de `/home/cesar/Dev/personal/mvp/` y `/home/cesar/Dev/ai-worktrees/`
(buscando `sslmode`, `PGSSLMODE`, `DB_SSLMODE`, `ssl_mode`, `DB_SSL`) para
dejar constancia de donde queda el patron y de la receta para corregirlo.

## Corregidos en esta tanda

| Kit | Worktree | Rama | Commit |
|---|---|---|---|
| Boletines (listmonk) | `ai-worktrees/hefesto-boletines-listmonk-supabase-cierre-7dic` | `feature/minimax-cierre-contrato-7dic` | `525b0b6` |
| Tareas (Vikunja) | `ai-worktrees/hefesto-tareas-vikunja-supabase-integracion-8dic` | `feature/minimax-integracion-vikunja-8dic` | `4d94919` |
| Métricas (Umami) | `ai-worktrees/hefesto-metricas-umami-supabase-integracion-5dic` | `feature/integracion-umami` | `3861e54` |
| Bóveda (Vaultwarden) | `personal/mvp/hefesto-boveda-vaultwarden-sqlite` | `feature/minimax-integracion-grupo-a-boveda` | `8835dd3` |
| Activos (Snipe-IT) | `~/ai-worktrees/hefesto-activos-snipeit-mariadb-minimax-cierre` | `feature/integracion-activos-cierre` | `937abe6` |

Sin cambios: Comunidad (Discourse) — el patron no existe (socket Unix dentro
del contenedor). Analítica (Metabase) — carril vivo, en la lista de NO TOCAR.

## Deteccionados y pendientes (mismo patron)

En `personal/mvp/` (checkout principal de cada kit; **no** se ha tocado ninguno
de estos: hay otros carriles vivos, entre ellos un barrido de `.gitleaks.toml`
que estaba tocando todos los kits el 8-dic a las 12:40):

| Kit | Donde esta el patron |
|---|---|
| hefesto-academia-moodle-supabase | `scripts/coolify-check.sh` (modo `supabase-pg`) |
| hefesto-actas-hedgedoc-supabase | `scripts/coolify-check.sh` |
| hefesto-alertas-ntfy-supabase | `ops/preflight.sh`, `scripts/preflight.sh`, `scripts/coolify-check.sh` |
| hefesto-analitica-metabase-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` (**carril vivo**) |
| hefesto-archivo-paperless-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` (**carril vivo**) |
| hefesto-atencion-chatwoot-supabase | `scripts/coolify-check.sh` |
| hefesto-biblioteca-linkding-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` |
| hefesto-boletines-listmonk-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` |
| hefesto-documentos-nextcloud-supabase | `compose.yaml` (host de la base) |
| hefesto-enlaces-shlink-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` |
| hefesto-eventos-pretix-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` |
| hefesto-firmas-docuseal-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` |
| hefesto-formularios-formbricks | `scripts/coolify-check.sh` |
| hefesto-ideas-fider-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` |
| hefesto-inventario-homebox-supabase | `ops/preflight.sh`, `scripts/preflight.sh`, `scripts/coolify-check.sh` |
| hefesto-metricas-umami-supabase | `ops/preflight.sh`, `ops/urls.mjs`, `scripts/coolify-check.sh` |
| hefesto-notas-memos-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` |
| hefesto-observabilidad-signoz | `scripts/coolify-check.sh` |
| hefesto-proyectos-openproject-postgresql-supabase | `scripts/preflight.sh` |
| hefesto-radar-freshrss-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` |
| hefesto-reuniones-rallly-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` |
| hefesto-secretos-privatebin-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` |
| hefesto-tareas-vikunja-supabase | `ops/preflight.sh`, `scripts/coolify-check.sh` |

Worktrees de integracion con el mismo patron (mismo kit, otro carril):
`ai-worktrees/hefesto-boletines-listmonk-supabase-integracion-5dic`,
`ai-worktrees/hefesto-tareas-vikunja-supabase-integracion-5dic`,
`ai-worktrees/hefesto-radar-freshrss-supabase-integracion-5dic`,
`ai-worktrees/hefesto-secretos-privatebin-supabase-integracion-5dic`,
`ai-worktrees/academia-moodle-integracion`,
`ai-worktrees/analitica-integracion` (**carril vivo**),
`ai-worktrees/atencion-chatwoot-integracion`,
`ai-worktrees/atencion-ensayo`,
`ai-worktrees/hefesto-observabilidad-signoz-integracion-5dic`,
`ai-worktrees/ci-boletines`,
`ai-worktrees/integ-5dic/hefesto-proyectos-openproject-postgresql-supabase`,
`ai-worktrees/integ-hefesto-eventos-pretix-supabase`,
`ai-worktrees/integ-hefesto-firmas-docuseal-supabase`,
`ai-worktrees/integ-hefesto-formularios-formbricks`,
`~/ai-worktrees/hefesto-metricas-umami-supabase`,
`~/ai-worktrees/hefesto-tareas-vikunja-supabase` (carril de gitleaks en curso).

## Receta para corregir cada uno (4 pasos, el guard es el mismo fichero)

1. Copiar `ops/tls_destino.sh` (o `scripts/tls_destino.sh`) al kit: es el
   fichero identico que se uso en Boletines, Vikunja, Umami, Bóveda y Activos.
2. En `ops/preflight.sh`, antes del `psql`, llamar al guard:
   `"$GUARD" "${PGHOST:-}" "${PGSSLMODE:-verify-full}" "${PGSSLROOTCERT:-}"`.
   Si el compose monta `ops/` en `/opt/hefesto`, el guard ya esta disponible
   dentro del contenedor.
3. En `scripts/coolify-check.sh` (modo `supabase-pg`), exigir que el host de la
   base del render sea local: el contrato de `supabase-pg` es conexion sin
   verificar contra el Postgres del propio proyecto, en la red interna.
4. `tests/tls_destino.bats`: remoto + `disable`/`prefer`/`require`/`verify-ca` se
   rechaza; remoto + `verify-full` con CA se admite y sin CA se rechaza;
   loopback y nombre de servicio + `disable` se admiten; host vacio y modo
   desconocido se rechazan; el `preflight` con host remoto aborta antes de
   conectar y con host local deja pasar.

Comprobar siempre que el ensayo del kit sigue en verde: usa `DB_HOST=127.0.0.1`
o el nombre del servicio del compose, que es el destino local que el guard
admite.

## Ampliacion del 8-dic (segunda ronda): lo que queda por hacer en los demas kits

Tres correcciones que aplican a **todos** los kits con Postgres y que en esta
tanda solo se hicieron en los seis tocados:

1. **`verify-ca` no es un modo verificado.** Verifica la cadena contra la CA
   pero no comprueba el nombre del host: para un destino remoto es tan
   inseguro como `disable`. El unico modo verificado es `verify-full`, y la CA
   que se exige tiene que ser la raiz dedicada a ese PostgreSQL (no el bundle
   generico del sistema ni un fichero con montones de certificados).
2. **La allowlist de valor de gitleaks va anclada** (`^...$`): sin anclar,
   `GENERAR_CON_SCRIPT` perdona cualquier valor que contenga esa cadena y un
   secreto real que empiece por `GENERAR` pasa el escaner. Y el fixture de la
   prueba no puede ser un secreto en el repo (el valor se arma en tiempo de
   ejecucion).
3. **La URL del panel de Coolify se parsea** (`urllib.parse`), no se recorta a
   mano: sin usuario/contraseña, sin caracteres de control, loopback exacto
   (nada de prefijos `127.*`), sin seguir redirecciones y, en modo SSH, sin
   interpolar la URL en el shell remoto.

Los ficheros son los mismos que se copieron en los kits tocados:
`ops/tls_destino.sh` (o `scripts/tls_destino.sh`),
`tests/tls_destino.bats`, `tests/gitleaks_allowlist.bats` y, para los kits con
script de estado, `scripts/estado-coolify.sh` + `tests/estado_coolify_url.bats`.

## Canonico del guard (tercer carril) — 9-dic

El guard que se aplica a partir de ahora es el **canonico del tercer carril**
(`a10db9a64cdfaada4`, sobre `hefesto-boletines-listmonk-supabase`), no una
version paralela:

- `tls_destino.sh`: sha256 `d87d5bfd3440c4ae67c2c4899c83ebcbd3746dd9d3ca7e085396be992c035f9d`
  (identico en los 5 kits donde se aplico).
- `scripts/verificar_base_de_datos.sh`: el bloque canonico de validacion del
  destino de la base (519 lineas), que recorre el compose de ORIGEN y valida
  cada DSN de la aplicacion.

Lo que el canonico deja resuelto frente a las versiones anteriores:

- **La localidad sale de la lista blanca de servicios del Compose renderizado**
  (`TLS_DESTINO_SERVICIOS`), nunca de la ausencia de un punto: un nombre de una
  sola etiqueta desconocido es REMOTO y exige `verify-full` con la CA dedicada.
- **verify-ca no se admite** (no comprueba el nombre del host) y **require**
  tampoco (cifra pero no verifica la identidad).
- **La CA se verifica de verdad**: `CA:TRUE`, huella SHA-256 distinta de
  cualquier certificado del bundle del sistema y, si hay certificado del
  servidor, cadena y nombre con `openssl verify -verify_hostname`.
- **Las DSN se parsean con un parser**: el ultimo `@` separa el userinfo,
  `postgresql+driver://` se reconoce y normaliza, un esquema de la familia
  PostgreSQL no reconocido falla cerrado y un `sslmode` duplicado o ambiguo se
  rechaza.

Antes de aplicar el canonico en un repo hay que **comprobar el sha** de su
`tls_destino.sh`: si ya tiene esta version, no se reescribe.
