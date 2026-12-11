# hefesto-registro — registro-tls: TLS de punta a punta (verify-full) entre el portal y el registro de la isla control

- Crítica de zona sensible: Opus solo lectura, 1-dic, CAMBIOS aplicados (ver critica-opus.md).
- **Verificación ajustada 2-dic: evidencia remota (gh pr checks) por protocolo del coordinador.**
- Orden de integración (coordinador, 2-dic): **0020 → 0021 → 0022 → TLS (este, el último)**, cada uno rebasado sobre
  el anterior. Esta rama se rebasa sobre la cabeza en verde de `feature/panel-reader` en el PUNTO DE CONTROL 1.
  **Depende del job `isla` del CI** que agrega `feature/panel-reader` (su Tarea 1): sin él, ningún test de este carril
  corre en el CI.
- Rama: `feature/registro-tls` (desde `origin/main` @ `8b69ea3`; el repo no tiene `develop` en el remoto).
- Worktree: `/home/cesar/ai-worktrees/hefesto-registro-tls`.
- Entidad: Hefesto (cuenta personal `buguenocesar92`). Nada de Graneros.
- Origen: decisión de César (1-dic): TLS de punta a punta; Postgres termina TLS, HAProxy queda passthrough TCP y
  `pg_hba` pasa a `hostssl` para `portal_reader` y `portal_panel_reader` (ver «Carril aparte `registro-tls`» del plan
  `~/ai-worktrees/hefesto-registro-panel-reader/.superpowers/minimax/panel-reader/plan.md`).
- Contrato con infra-contabo: su plan `~/ai-worktrees/infra-contabo-registro-tls/.superpowers/minimax/registro-tls/plan.md`
  («Contrato con hefesto-registro») **corregido por su `anexo-arquitecto.md`** (última sección: «Ajuste final acordado
  con dev-64»). Manda el anexo; donde el cuerpo del plan de infra dice «sin subnet fija» y `samenet`, quedó reemplazado.
  Lo que este plan implementa coincide con el anexo final (ver «Diferencias con el contrato de infra» al final).
- Este carril **no crea roles ni migraciones**. Ramas hermanas sin fusionar: 0020 `fix/auditoria-rls-r2` (reemplaza a `fix/auditoria-rls`), 0021
  `feature/mora-calendario`, 0022 `feature/panel-reader` (crea `portal_panel_reader` y
  `REGISTRO_PORTAL_PANEL_READER_PASSWORD`). Ningún test de este plan necesita a `portal_panel_reader` salvo su caso de
  arranque, que traía un `skip` hasta tener 0022; como el tramo B corre ya rebasado sobre 0022, el `skip` se quita en
  4.d (ver «Dependencias con ramas hermanas»).
- Stack (leído, no asumido): Postgres 17.11 `postgres:17-alpine@sha256:b0f9…2b24` (`isla-control/docker-compose.prod.yml:56`),
  HAProxy 3.2.25 (`:222`), tests **bats** (`tests/isla/10_compose.bats` estático con `docker compose config`, sin
  daemon; `tests/isla/20_arranque.bats` arranque real con Docker), `make test-isla`, `make test-isla-arranque`,
  `make lint` (shellcheck de `isla-control/init/control-init.sh` y `tests/isla/helpers.bash`). Docker Compose del
  Xeon: `docker-compose-plugin 5.8.0` (soporta la etiqueta YAML `!override`, ≥ 2.24.4). Host: `openssl` 3.5.5,
  `jq`, `bats`, `shellcheck`, `yq`; **`psql` no está en el host**: el test lo usa dentro de la imagen de Postgres
  (`$IMG_PG`, igual que hoy `psql_publicado`, `20_arranque.bats:47-51`). Sin PHP/composer/package.json: no aplica
  PHPStan ni `tsc`. El CI (`.github/workflows/ci.yml`) de `8b69ea3` no corre `tests/isla/`; tras el rebase sobre
  `feature/panel-reader` sí: job `isla` (`make test-isla`, `30_workflow_desplegar.bats` y `make test-isla-arranque`
  en `ubuntu-latest`). En el Xeon no se corre nada de eso (ver Reglas).

## Diagnóstico (base `8b69ea3`)

1. **Camino actual sin TLS posible.** Portal → `ISLA_BIND_IP:ISLA_PUERTO_POSTGRES` → `pgproxy`
   (`docker-compose.prod.yml:219-248`, red `pg` sola, volumen `pgsocket:/var/run/postgresql:ro` en `:230`) → HAProxy
   `mode tcp` (`pgproxy/haproxy.cfg:16`) → `server db /var/run/postgresql/.s.PGSQL.5432` (`haproxy.cfg:29`) →
   **socket unix**. Postgres no negocia SSL por socket (al `SSLRequest` responde «N»). Comentario «Sin TLS a
   propósito» en `haproxy.cfg:7-9` y README `:279-283`. `db` arranca solo con `-c hba_file=…`
   (`docker-compose.prod.yml:69`), sin `ssl`, y vive solo en `datos` (`:78`).
2. **pg_hba actual** (`isla-control/db/pg_hba.conf:19-22`): `local all postgres peer` / `local hefesto_registry
   portal_reader scram-sha-256` / `local all all reject` / `host all all all scram-sha-256`. La última línea deja
   entrar a **cualquier** rol con su clave desde cualquier red TCP; con el proxy pasando a TCP eso abriría el puerto
   publicado a `n8n_writer`, `ops_reader`, el login humano… El contrato (anexo de infra) lo cierra con CIDR fijas.
3. **Redes sin subred fija** (`docker-compose.prod.yml:35,286-292`) y el test que lo exige
   (`10_compose.bats:131-137`, `[.networks[] | .ipam.config // [] | .[]] | length == 0`). El contrato fija
   `datos = 10.210.2.96/28` y `pgtls = 10.210.2.112/28` (internas); `salida` y `pg` siguen sin subred.
4. **Tests estáticos que cambian por diseño** (`tests/isla/10_compose.bats`):
   - `:131-137` (sin subnet fija; `db` solo en `datos`) → se reemplaza (Tarea 2).
   - `:139-150` (pgproxy por socket; grep `server … /var/run/postgresql/.s.PGSQL.5432` en `:149`) → se reemplaza
     (Tarea 2, y la parte de `haproxy.cfg` va a la Tarea 3).
   - `:152-161` (comando exacto de `db` en `:153` y lista exacta de pg_hba en `:157-159`) → se reemplaza: la lista
     va en la Tarea 1 y el comando (con `ssl`) en la Tarea 2.
   - `:225-237` ya exige que toda `${VAR}` del compose esté en `produccion.env.example`: `ISLA_SECRETOS` tiene que
     entrar al ejemplo (Tarea 2).
5. **Cómo provee hoy `20_arranque.bats` archivos y variables.** `escribir_env` (`tests/isla/helpers.bash:19-35`)
   escribe un `app.env` aleatorio en `$BATS_FILE_TMPDIR` (con `umask 077`, que **se queda puesto** en el
   `setup_file` que lo llama); `setup_file` (`20_arranque.bats:53-72`) lo `source`a y levanta
   `compose -f docker-compose.prod.yml -f compose.prueba.yml` (`:11-13`). `compose.prueba.yml` solo fija subredes
   `10.231.7x.x/28` para `datos`, `salida`, `pg` porque «el Docker del Xeon no tiene pools libres»
   (`compose.prueba.yml:1-16`). Nada de la prueba lee `/var/lib/islas-secretos` ni `.env` reales.
   **Decisión:** el compose lee los secretos de `${ISLA_SECRETOS:?…}/db/tls_cert|tls_clave` (exactamente el
   contrato de infra, sin valor por omisión: en producción, sin la entrega de infra el `up` falla cerrado), y la
   prueba pone `ISLA_SECRETOS` en su propio `app.env` apuntando a `$BATS_FILE_TMPDIR/secretos`. Se descarta un
   valor por omisión `/var/lib/islas-secretos/control`: haría que una isla sin la entrega de infra arranque leyendo
   una ruta del host que puede no existir, en vez de fallar con el nombre de la variable; y se descarta un override
   de prueba para los secretos: con la variable basta y la prueba ejercita el mismo `secrets:` de producción.
6. **Propiedad de la clave.** Postgres exige que la clave sea del uid del servidor (70) o de root y sin acceso de
   grupo/otros. En producción infra la entrega 0400 con dueño **uid 70 dentro del contenedor** (la isla es rootless: en
   el host el dueño es el subuid que el userns mapea a 70; un `chown 70` en el host aparecería como `nobody` dentro
   y Postgres no arrancaría). En la prueba los archivos los crea el usuario del test
   (uid 1000 en el Xeon), así que `tls_preparar` los pasa a `70:70` y `0400` con un contenedor efímero de la misma
   imagen de Postgres (`--user 0:0 --network none`, `chown`/`chmod` de busybox). Los `secrets: file:` de Compose sin
   Swarm son bind mounts del archivo (no copian ni cambian dueño): por eso hay que dejar el dueño correcto en el host.
7. **Subredes fijas en la prueba.** El pg_hba de producción nombra `10.210.2.112/28` y `10.210.2.96/28`. Crear esas
   redes en el Xeon choca con cualquier otra corrida simultánea o red existente (`Pool overlaps`). **Decisión:** la
   prueba **no** crea redes 10.210.2.x: `compose.prueba.yml` reemplaza (con `!override`) la subred de `datos` y
   `pgtls` por `PRUEBA_SUBRED_DATOS` / `PRUEBA_SUBRED_PGTLS`, y monta en `db` un pg_hba derivado del de producción
   cambiando **solo** esas dos CIDR (`pg_hba_prueba`, que además comprueba que cada una aparece exactamente 2 veces en
   las reglas efectivas). `setup_file` verifica en el `compose config` efectivo que el override reemplazó y no sumó.
   Así el arranque prueba las reglas reales; que las CIDR literales del pg_hba sean exactamente las subredes del
   compose lo prueba `10_compose.bats` (Tarea 2).
8. **Tests de arranque que cambian por diseño** (`20_arranque.bats`), porque el pg_hba nuevo solo deja entrar por
   `datos` a `n8n_app → n8n` y `n8n_writer → hefesto_registry`, y a los demás solo por `127.0.0.1` dentro de `db`:
   - `:106-121` (`portal_reader` y `adminprueba` entraban por `datos`; `n8n_writer → n8n` y `n8n_app →
     hefesto_registry` fallaban por «permission denied for database») → se reemplaza por dos tests (Tarea 4).
   - `:123-148` (publicado sin TLS; `postgres` → «Peer authentication failed») → se reemplaza por los casos TLS.
   - `:186-194` (`psql_como postgres …` por `datos`) y `:203`, `:212` (`psql_como adminprueba …`) → `psql_local`.
   - `:150-170` y `:216-223` siguen igual (`n8n_writer → hefesto_registry` por `datos` sigue permitido).
9. **openssl y psql.** El certificado de prueba lo genera `openssl` del host (3.5.5; ya se usa en
   `helpers.bash:32` y `20_arranque.bats:55`). El cliente es `psql` de `$IMG_PG` (libpq 17: soporta
   `sslmode=verify-full`, SAN `iPAddress`, `ssl_max_protocol_version`). Con eso se prueba también **(e) TLS < 1.3
   rechazado**: el cliente con `ssl_max_protocol_version=TLSv1.2` contra el servidor con
   `ssl_min_protocol_version=TLSv1.3` falla el handshake. Sin dependencias nuevas.
10. **n8n.** Se conecta a `db` por `datos` como `${N8N_DB_USUARIO:-n8n_app}` a `${N8N_DB_NOMBRE:-n8n}`
    (`docker-compose.prod.yml:139-143`, `:105-106` en init) y los workflows al registro con la credencial
    `pg-registry-writer` = rol `n8n_writer` (`produccion.env.example:48-49`; README `:347-348`). n8n no usa TLS
    (`host` acepta con y sin TLS): no cambia.
11. **No hay portal en producción que proteger.** César confirmó (1-dic) que la isla `portal` de Contabo está vacía
    (sin contenedores ni checkout); la isla `control` sí existe, con n8n y el registro. El primer despliegue del
    portal es un alta desde cero y nace con `verify-full`: no hay transición con `sslmode=prefer` ni cliente viejo del
    puerto publicado que se corte al activar `hostssl`. Lo único que corta este carril en producción es el down/up
    de control (n8n y registro), paso 2 del orden de despliegue.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No.** Son archivos de configuración declarativa (compose, pg_hba,
haproxy.cfg) y tests bats con dos ayudantes de shell (`pg_hba_prueba`, `tls_preparar`) que siguen el molde de los
existentes (`psql_como`, `psql_publicado`). No hay variantes de comportamiento, jerarquías ni acoplamiento que un
patrón resuelva; cualquier abstracción sería ceremonia.

## Reglas para el constructor (valen para todas las tareas)

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. TDD estricto, con el rojo y el verde **en el CI
  remoto** (ver «Verificación remota y puntos de control»): primero el test **copiado tal cual** de este plan, en un
  commit que trae SOLO el test; el constructor se detiene en el punto de control; el orquestador empuja y registra el
  rojo; luego, en el tramo siguiente, lo mínimo, y el orquestador registra el verde.
- **En el Xeon no se corre `bats tests/isla/…`, `make test-isla`, `make test-isla-arranque`, la suite del registro,
  docker, podman ni `~/bin/carga-segura`** (regla de César, 2-dic; `10_compose.bats` y `make test-isla` también son
  docker: `docker compose config`). Localmente solo lo liviano que nombra cada tarea: `make lint` (shellcheck),
  `bash -n`, `bats --count <archivo>` (solo cuenta los tests: comprueba que el archivo parsea, no ejecuta nada) y
  `grep` estructurales. **No** exportar ni fijar variables `CARGA_*`.
- En el CI el arranque usa las subredes por omisión del test (`10.231.74.0/28`, `.16/28`, `.32/28` y `.48/28`).
- Archivos que se pueden tocar: los que nombra cada tarea. **No** tocar `migraciones/`, `bin/`, `tests/*.bats` del
  registro, `tests/fixtures/`, `isla-control/init/`, `isla-control/puerta/`, `.github/`, `.env`, `.githooks`, ni la
  skill del arquitecto. No crear roles ni migraciones.
- **Nunca** una clave privada en el repo: los certificados y claves de prueba se generan en `$BATS_FILE_TMPDIR` dentro
  del test. Nada de contraseñas reales; ningún mensaje imprime el valor de una clave (solo el nombre de la variable).
- `! comando` en medio de un test bats NO hace fallar el test (bash ignora `set -e` con `!`). Los tests del plan usan
  `run …; [ "$status" -eq 1 ]`; si se agrega una aserción negativa, que sea así.
- No editar este plan ni los tests de aceptación para hacerlos pasar. Si un test del plan falla por una razón que el
  plan no previó, diagnosticarlo y reportarlo (`bloqueo.md`), no «ajustarlo».
- Sin push, merge, rebase, cherry-pick ni cambio de rama. **El constructor no empuja ni abre PR**: lo hace el
  orquestador en los puntos de control. Commits locales por tarea (uno de test en el tramo A para las Tareas 1–3, uno
  de implementación en el tramo B) con
  `git commit --only -- <rutas>`, mensajes en español con el estilo del repo (`<Área>: <qué y por qué>`), **sin**
  `Co-Authored-By` ni ninguna atribución a IA. `.superpowers/` no se versiona (está en `.git/info/exclude`).
- Apariciones justificadas en el diff (para la revisión de aislamiento): `docker run`/`docker exec`/`docker compose`
  dentro de `tests/isla/20_arranque.bats` (`psql_local`, `psql_publicado`, `tls_preparar`, `compose`) y de
  `tests/isla/10_compose.bats` (vía `config_json`, ya existente), que son el motor de pruebas fijado; nombres de
  variables `*_PASSWORD` en esos tests (las claves aleatorias de la corrida, viajan por entorno, nunca en argv).
  El constructor **no** ejecuta docker por su cuenta.

## Verificación remota y puntos de control (protocolo del coordinador, 2-dic)

La evidencia es el CI de GitHub hospedado, job `isla` de `.github/workflows/ci.yml` (lo agrega `feature/panel-reader`;
corre porque el diff toca `isla-control/`, `tests/isla/` y `Makefile`), más el job `pruebas` (lint y suite del
registro, que este carril no debe romper). Marcadores que el orquestador reemplaza y **re-sella** en el PUNTO DE
CONTROL 1, antes del primer `verificar.sh` remoto:
- `__PR__`: número del PR borrador.
- `__BASE__`: sha completo de la cabeza sobre la que rebasó la rama (la de `feature/panel-reader` con su final en
  verde, o el `origin/main` que ya contiene 0020, 0021, 0022 y el job `isla`). Lo usa el `git diff` final.

Comandos literales (copiar tal cual; la compuerta indexa por tarea + comando literal):

- Rojo: `bash $S/verificar.sh registro-tls <N> --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'`
- Verde y final: `bash $S/verificar.sh registro-tls <N|final> 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`

El verde exige headRefOid = `HEAD` local y ningún check distinto de `pass`/`skipping`.

Reglas del orquestador en cada punto de control:
- Justo después del push, `gh pr checks` responde «no checks reported» y sale distinto de 0: **esperar a que aparezcan
  los checks** antes de correr `verificar.sh`. Ese mensaje no vale como rojo, ni un check pendiente: el rojo cuenta solo
  con checks registrados y terminados.
- Antes del primer push, comprobar que la base trae el job `isla` (`yq ".jobs.isla" .github/workflows/ci.yml` no
  vacío). Sin él no hay evidencia: no empujar, avisar al coordinador.
- Tras el rojo, abrir `gh run view <id> --log-failed` y confirmar que, en el paso `make test-isla` del job `isla`,
  fallan los `pg_hba:`, los `tls compose:` y el `tls pgproxy:`, y no otra cosa. Con ese paso en rojo el arranque no
  corre en ese run (es lo esperado).
- Tras un verde fallido: extracto de `--log-failed` al constructor, tramo de corrección (commit nuevo, push nuevo, el
  mismo comando verde literal). Si el arranque falla por algo ajeno a TLS (n8n que no arranca, imagen, red del
  runner) o el handshake da un mensaje distinto de los tres aceptados: `bloqueo.md` con el mensaje literal y aviso; no
  se amplía la lista ni se toca el test.
- Push tras rebase: `git push --force-with-lease`. Si el rebase choca en `tests/isla/10_compose.bats` (esta rama
  reemplaza `:131-161`; `panel-reader` agregó tests al final), quedan las dos cosas.

Tramos (el constructor se relanza por tramos; cada tramo termina en un punto de control):

| Tramo | Constructor | Orquestador | Run de CI |
|---|---|---|---|
| A | Tests de las Tareas 1 (1.a), 2 (2.a) y 3 (3.a) en `tests/isla/10_compose.bats`, un commit de test por tarea, sin tocar `pg_hba.conf`, compose, ejemplo, `helpers.bash` ni `haproxy.cfg`. Locales livianos. **PUNTO DE CONTROL 1: esperar al orquestador.** | Espera la final en verde de `panel-reader`; rebasa esta rama sobre su cabeza; comprueba el job `isla`; fija `__BASE__`; empuja; abre el PR borrador contra `main`; fija `__PR__`; re-sella; espera los checks y registra el rojo de las Tareas 1–3 (mismo literal, tres entradas). | 1 (rojo) |
| B | Implementación de las Tareas 1 (1.b), 2 (2.b–2.d) y 3 (3.b), un commit por tarea; la Tarea 4 completa (4.a–4.d) y la Tarea 5 (README). Locales livianos. **PUNTO DE CONTROL 2: esperar al orquestador.** | Empuja; espera los checks; registra el verde de las Tareas 1–5 y la verificación final. | 1 (verde) |

Por qué juntas: `20_arranque.bats` queda roto entre las Tareas 1 y 4 (necesita la topología nueva) y el job `isla`
lo corre entero, así que ningún verde intermedio es posible; los tres rojos se ven en el mismo run. Previstos:
**2 runs** (más uno por cada tramo de corrección).

## Tarea 1: `pg_hba` del contrato y su test de lista exacta

Archivos:
- `tests/isla/10_compose.bats`: **borrar** el test `"postgres: pg_hba propio (montado en sólo lectura): …"`
  (`:152-161`) y agregar en su lugar los dos tests de 1.a, tal cual.
- `isla-control/db/pg_hba.conf` (1.b).

### 1.a Tests de aceptación (reemplazan `10_compose.bats:152-161`)

Modelo: el test que reemplazan (`:152-161`) y `:170-179` (lectura de `J` sobre `prod.json`).

```bash
@test "pg_hba: lista exacta en orden; lectores del portal sólo hostssl desde pgtls a hefesto_registry, n8n sólo desde datos, humanos por 127.0.0.1" {
  [ "$(J '[.services.db.volumes[] | select(.target == "/etc/postgresql/pg_hba.conf")] | .[0] | "\(.type) \(.read_only)"')" = "bind true" ]
  # Reglas efectivas, en orden (primera coincidencia gana). Contrato con infra-contabo (anexo-arquitecto.md, 1-dic).
  run grep -Ev '^[[:space:]]*(#|$)' "$ISLA_DIR/db/pg_hba.conf"
  [ "$status" -eq 0 ]
  [ "$(tr -s ' \t' ' ' <<<"$output")" = "$(printf '%s\n' \
    'local all postgres peer' \
    'local all portal_reader,portal_panel_reader reject' \
    'local all all scram-sha-256' \
    'hostssl hefesto_registry portal_reader,portal_panel_reader 10.210.2.112/28 scram-sha-256' \
    'host all all 10.210.2.112/28 reject' \
    'host all portal_reader,portal_panel_reader all reject' \
    'host n8n n8n_app 10.210.2.96/28 scram-sha-256' \
    'host hefesto_registry n8n_writer 10.210.2.96/28 scram-sha-256' \
    'host all all 127.0.0.1/32 scram-sha-256' \
    'host all all all reject')" ]
  # Nunca trust, password, md5 ni ident; ni hostnossl, hostgssenc o includes que metan reglas por fuera de esta lista.
  run grep -Eiw 'trust|password|md5|ident|hostnossl|hostgssenc|include|include_if_exists|include_dir' \
    <<<"$(grep -Ev '^[[:space:]]*(#|$)' "$ISLA_DIR/db/pg_hba.conf")"
  [ "$status" -eq 1 ]
}

@test "pg_hba: las dos líneas de n8n siguen a N8N_DB_NOMBRE/N8N_DB_USUARIO por omisión, a REGISTRO_DB y al rol de la credencial pg-registry-writer" {
  local e="$ISLA_DIR/produccion.env.example" hba n8n_db n8n_usr reg writer
  hba="$(grep -Ev '^[[:space:]]*(#|$)' "$ISLA_DIR/db/pg_hba.conf" | tr -s ' \t' ' ')"
  # escribir_env no fija estas tres: J da los valores por omisión del compose.
  n8n_db="$(J '.services.init.environment.N8N_DB_NOMBRE')"
  n8n_usr="$(J '.services.init.environment.N8N_DB_USUARIO')"
  reg="$(J '.services.init.environment.REGISTRO_DB')"
  [ -n "$n8n_db" ] && [ -n "$n8n_usr" ] && [ -n "$reg" ]
  # Un solo valor por omisión de cada variable en todo el compose, el mismo que usa n8n y que documenta el ejemplo.
  [ "$(grep -oE '\$\{N8N_DB_NOMBRE:-[^}]*\}' "$COMPOSE_PROD" | sort -u)" = "\${N8N_DB_NOMBRE:-$n8n_db}" ]
  [ "$(grep -oE '\$\{N8N_DB_USUARIO:-[^}]*\}' "$COMPOSE_PROD" | sort -u)" = "\${N8N_DB_USUARIO:-$n8n_usr}" ]
  [ "$(grep -oE '\$\{REGISTRO_DB:-[^}]*\}' "$COMPOSE_PROD" | sort -u)" = "\${REGISTRO_DB:-$reg}" ]
  [ "$(J '.services.n8n.environment.DB_POSTGRESDB_DATABASE')" = "$n8n_db" ]
  [ "$(J '.services.n8n.environment.DB_POSTGRESDB_USER')" = "$n8n_usr" ]
  grep -qx "N8N_DB_NOMBRE=$n8n_db" "$e"
  grep -qx "N8N_DB_USUARIO=$n8n_usr" "$e"
  grep -qx "REGISTRO_DB=$reg" "$e"
  # El rol de la credencial pg-registry-writer de n8n, como lo documenta el ejemplo de variables.
  writer="$(sed -n 's/^# pg_n8n_writer: rol \([a-z_][a-z0-9_]*\) .*`pg-registry-writer`.*/\1/p' "$e")"
  [ "$writer" = n8n_writer ]
  # Las líneas del pg_hba nombran exactamente esos valores (si cambian, cambian el pg_hba y este test).
  grep -qx "host $n8n_db $n8n_usr 10.210.2.96/28 scram-sha-256" <<<"$hba"
  grep -qx "host $reg $writer 10.210.2.96/28 scram-sha-256" <<<"$hba"
  grep -qx "hostssl $reg portal_reader,portal_panel_reader 10.210.2.112/28 scram-sha-256" <<<"$hba"
}
```

### 1.b `isla-control/db/pg_hba.conf` (reemplazo completo)

El contenido efectivo es **exactamente** la lista del test, en ese orden. Cabecera en español que explique, sin
repetir las CIDR fuera de las reglas (`pg_hba_prueba` de la Tarea 4 cuenta sus apariciones solo en las reglas, pero
mejor no duplicarlas en comentarios):
- quién llega por dónde: socket (`docker exec` como uid 70: initdb, `bin/migrar`, dumps del host, init, pruebas) con
  `peer` para `postgres`; los lectores del portal rechazados por el socket; el resto por SCRAM (el socket solo lo
  montan `db` e `init`);
- red `pgtls` (subred fija, la del `pgproxy`): solo `portal_reader` y `portal_panel_reader`, solo con TLS
  (`hostssl`), solo a `hefesto_registry`; cualquier otra cosa que llegue por el proxy, `reject` **antes** de las
  líneas de n8n;
- los lectores del portal no entran por ninguna otra red ni sin TLS;
- red `datos` (subred fija): `n8n_app` → base de n8n y `n8n_writer` (credencial `pg-registry-writer`) → registro;
  **estas dos líneas siguen a `N8N_DB_NOMBRE`/`N8N_DB_USUARIO` (valores por omisión del compose), a `REGISTRO_DB` y a
  la credencial: si cambian, cambian el pg_hba y su test (`10_compose.bats`)**;
- `127.0.0.1`: login humano (`REGISTRO_ADMIN_LOGIN`) y `ops_reader` dentro del contenedor
  (`docker exec -it control-db psql -h 127.0.0.1 -U <login> -d hefesto_registry`);
- todo lo demás, `reject`. `portal_panel_reader` lo crea 0022 (`feature/panel-reader`); un rol inexistente en
  pg_hba no rompe nada;
- si `REGISTRO_DB` deja de ser `hefesto_registry`, el portal y `n8n_writer` quedan fuera (falla cerrado) hasta
  cambiar este archivo.

Reglas (columnas alineadas como hoy, con espacios):

```
# TYPE   DATABASE          USER                               ADDRESS          METHOD
local    all               postgres                                            peer
local    all               portal_reader,portal_panel_reader                   reject
local    all               all                                                 scram-sha-256
hostssl  hefesto_registry  portal_reader,portal_panel_reader  10.210.2.112/28  scram-sha-256
host     all               all                                10.210.2.112/28  reject
host     all               portal_reader,portal_panel_reader  all              reject
host     n8n               n8n_app                            10.210.2.96/28   scram-sha-256
host     hefesto_registry  n8n_writer                         10.210.2.96/28   scram-sha-256
host     all               all                                127.0.0.1/32     scram-sha-256
host     all               all                                all              reject
```

(La línea de encabezado empieza con `#`: no cuenta como regla.)

### Comandos de verificación (Tarea 1)

**Tramo A — el constructor** hace 1.a (borra el test viejo de `:152-161` y agrega los dos `pg_hba:`), sin tocar
`pg_hba.conf`, y corre solo lo liviano:

```
bash $S/verificar.sh registro-tls 1 'bats --count tests/isla/10_compose.bats'
bash $S/verificar.sh registro-tls 1 'test "$(grep -c "^@test \"pg_hba: " tests/isla/10_compose.bats)" -eq 2'
```

Commit SOLO del test:
```
git commit --only -- tests/isla/10_compose.bats \
  -m "Isla control: test de la lista exacta del pg_hba del contrato TLS (rojo)"
```

**Orquestador — rojo** (run del PUNTO DE CONTROL 1, compartido por las Tareas 1–3):

```
bash $S/verificar.sh registro-tls 1 --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'
```
Rojo esperado en el log (paso `make test-isla`): los dos `pg_hba:` fallan (lista vieja; no hay líneas de n8n con CIDR).

**Tramo B — el constructor** hace 1.b, liviano:

```
bash $S/verificar.sh registro-tls 1 'grep -qE "^host[[:space:]]+all[[:space:]]+all[[:space:]]+all[[:space:]]+reject" isla-control/db/pg_hba.conf'
```

**Orquestador — verde** (run del PUNTO DE CONTROL 2, compartido por las Tareas 1–5):

```
bash $S/verificar.sh registro-tls 1 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
Criterio: los dos `pg_hba:` en `ok` y `make test-isla` sin `not ok` en el log del job `isla`.

Commit de la implementación (tramo B):
```
git commit --only -- isla-control/db/pg_hba.conf \
  -m "Isla control: pg_hba del contrato TLS (hostssl para los lectores del portal, CIDR fijas por red)" \
  -m "Los lectores del portal entran sólo con TLS desde la red pgtls del proxy y sólo al registro; todo lo demás que llegue por el proxy se rechaza antes de las líneas de n8n. n8n entra sólo desde datos a su base y al registro como n8n_writer, el login humano sólo por 127.0.0.1 y el resto queda rechazado. El test fija la lista exacta y que las líneas de n8n sigan a N8N_DB_* y a la credencial pg-registry-writer."
```

## Tarea 2: compose — secretos TLS, redes con subred fija, `db` con TLS 1.3, `pgproxy` sin socket

Archivos:
- `tests/isla/10_compose.bats`: **borrar** los tests `"compose: sin subnet fija …"` (`:131-137`) y
  `"postgres: publicado SÓLO por el proxy TCP, que llega a la base por el socket …"` (`:139-150`) y agregar en su
  lugar los cuatro tests de 2.a, tal cual.
- `tests/isla/helpers.bash` (2.b).
- `isla-control/docker-compose.prod.yml` (2.c).
- `isla-control/produccion.env.example` (2.d).

### 2.a Tests de aceptación (reemplazan `10_compose.bats:131-150`)

```bash
@test "tls compose: datos (10.210.2.96/28) y pgtls (10.210.2.112/28) internas con subred fija; salida y pg sin subred" {
  [ "$(J '.networks | keys | sort | join(",")')" = "datos,pg,pgtls,salida" ]
  [ "$(J '.networks.datos.ipam.config | map(.subnet) | join(",")')" = 10.210.2.96/28 ]
  [ "$(J '.networks.pgtls.ipam.config | map(.subnet) | join(",")')" = 10.210.2.112/28 ]
  [ "$(J '.networks.datos.internal')" = true ]
  [ "$(J '.networks.pgtls.internal')" = true ]
  [ "$(J '[.networks.salida, .networks.pg | .ipam.config // [] | .[]] | length')" = 0 ]
  [ "$(J '.services.db.networks | keys | sort | join(",")')" = "datos,pgtls" ]
  [ "$(J '.services.init.networks | keys | join(",")')" = datos ]
  [ "$(J '.services.n8n.networks | keys | sort | join(",")')" = "datos,salida" ]
  [ "$(J '.services.puerta.networks | keys | join(",")')" = salida ]
  [ "$(J '[.services | to_entries[] | select(.value.networks | has("pgtls")) | .key] | sort | join(",")')" = "db,pgproxy" ]
  # El pg_hba nombra EXACTAMENTE estas subredes: si cambia una, cambia la otra.
  local hba pgtls datos
  hba="$(grep -Ev '^[[:space:]]*(#|$)' "$ISLA_DIR/db/pg_hba.conf" | tr -s ' \t' ' ')"
  pgtls="$(J '.networks.pgtls.ipam.config[0].subnet')"
  datos="$(J '.networks.datos.ipam.config[0].subnet')"
  grep -qx "hostssl hefesto_registry portal_reader,portal_panel_reader $pgtls scram-sha-256" <<<"$hba"
  grep -qx "host all all $pgtls reject" <<<"$hba"
  [ "$(grep -c " $datos scram-sha-256\$" <<<"$hba")" = 2 ]
}

@test "tls compose: postgres publicado SÓLO por el proxy, que llega a db por TCP en pgtls (sin el socket); db sin puertos" {
  [ "$(J '.services.db.ports // [] | length')" = 0 ]
  [ "$(J '.services.pgproxy.networks | keys | sort | join(",")')" = "pg,pgtls" ]
  # Docker no publica desde una red interna: pg sigue no interna y sólo con el proxy.
  [ "$(J '.networks.pg.internal // false')" = false ]
  [ "$(J '[.services | to_entries[] | select(.value.networks | has("pg")) | .key] | join(",")')" = pgproxy ]
  # El proxy ya no monta el socket; db lo sigue sirviendo e init entra por él (peer).
  [ "$(J '[.services.pgproxy.volumes // [] | .[] | select(.target == "/var/run/postgresql" or .source == "pgsocket")] | length')" = 0 ]
  [ "$(J '[.services | to_entries[] | select([.value.volumes // [] | .[] | .source] | index("pgsocket")) | .key] | sort | join(",")')" = "db,init" ]
  [ "$(J '.services.pgproxy.image' | cut -d: -f1)" = haproxy ]
  [ "$(J '.services.pgproxy.user')" = "99:99" ]
}

@test "tls compose: secretos registro_tls_cert y registro_tls_clave desde ISLA_SECRETOS/db, sólo para db" {
  grep -qF 'file: ${ISLA_SECRETOS:?ISLA_SECRETOS sin definir (secretos_archivos.db del rol islas)}/db/tls_cert' "$COMPOSE_PROD"
  grep -qF 'file: ${ISLA_SECRETOS:?ISLA_SECRETOS sin definir (secretos_archivos.db del rol islas)}/db/tls_clave' "$COMPOSE_PROD"
  local sec
  sec="$(sed -n "s/^ISLA_SECRETOS='\(.*\)'\$/\1/p" "$ENV_PRUEBA")"
  [ -n "$sec" ]
  [ "$(J '.secrets | keys | sort | join(",")')" = "registro_tls_cert,registro_tls_clave" ]
  [ "$(J '.secrets.registro_tls_cert.file')" = "$sec/db/tls_cert" ]
  [ "$(J '.secrets.registro_tls_clave.file')" = "$sec/db/tls_clave" ]
  [ "$(J '[.services.db.secrets[] | .source] | sort | join(",")')" = "registro_tls_cert,registro_tls_clave" ]
  # Sin target propio: quedan en /run/secrets/<nombre>, que es lo que lee el comando de db.
  [ "$(J '[.services.db.secrets[] | select((.target // "") as $t | $t != "" and $t != .source and $t != ("/run/secrets/" + .source))] | length')" = 0 ]
  [ "$(J '[.services | to_entries[] | select((.value.secrets // []) | length > 0) | .key] | join(",")')" = db ]
  # Sin la entrega de infra (ISLA_SECRETOS vacía) el compose no arranca: falla nombrando la variable.
  grep -v '^ISLA_SECRETOS=' "$ENV_PRUEBA" >"$BATS_TEST_TMPDIR/sin_secretos.env"
  run config_json "$BATS_TEST_TMPDIR/sin_secretos.env"
  [ "$status" -ne 0 ]
  [[ "$output" == *"ISLA_SECRETOS sin definir"* ]]
}

@test "tls compose: db arranca con su pg_hba y TLS (mínimo TLS 1.3) con el certificado y la clave de los secretos" {
  [ "$(J '.services.db.command | join(" ")')" = "postgres -c hba_file=/etc/postgresql/pg_hba.conf -c ssl=on -c ssl_cert_file=/run/secrets/registro_tls_cert -c ssl_key_file=/run/secrets/registro_tls_clave -c ssl_min_protocol_version=TLSv1.3" ]
  # Sin certificados de cliente (mTLS fuera de alcance) ni frase de paso en la línea de comandos.
  run grep -Eq 'ssl_ca_file|ssl_passphrase|ssl_crl' "$COMPOSE_PROD"
  [ "$status" -eq 1 ]
}
```

### 2.b `tests/isla/helpers.bash` — `escribir_env`

Dentro de `escribir_env`, después de la línea de `ISLA_SUBRED`/`ISLA_DOMINIO`/`ISLA_DATOS` (`:26`) y dentro del mismo
bloque `{ … } >"$f"`, agregar exactamente:

```bash
    printf "ISLA_SECRETOS='%s'\n" "${f%/*}/secretos"
```

y después del bloque (tras `} >"$f"`, antes del cierre de la función), exactamente:

```bash
  # Secretos como archivo (secretos_archivos.db del rol islas, contrato registro-tls): aquí marcadores vacíos;
  # 20_arranque.bats los reemplaza por un certificado de prueba. Nunca se lee /var/lib/islas-secretos del host.
  mkdir -p "${f%/*}/secretos/db"
  : >"${f%/*}/secretos/db/tls_cert"
  : >"${f%/*}/secretos/db/tls_clave"
```

Y actualizar el comentario de la función (`:16-18`) con una línea: «`ISLA_SECRETOS` apunta a `secretos/` junto al
archivo, con `db/tls_cert` y `db/tls_clave` vacíos».

### 2.c `isla-control/docker-compose.prod.yml`

1. **Raíz**, después de `networks:` y antes de `volumes:` (o al final; el orden no importa), exactamente:

```yaml
# TLS del registro (contrato registro-tls con infra-contabo): certificado del servidor (SAN IP:${ISLA_BIND_IP}) y su
# clave EC P-256, 0400 y dueño uid 70 DENTRO del contenedor (isla rootless: en el host es el subuid mapeado; nunca
# chown 70 en el host), que el rol islas escribe en ${ISLA_SECRETOS}/db/. Bind mounts de archivo:
# rotarlos exige recrear db (docker compose up -d --force-recreate db).
secrets:
  registro_tls_cert:
    file: ${ISLA_SECRETOS:?ISLA_SECRETOS sin definir (secretos_archivos.db del rol islas)}/db/tls_cert
  registro_tls_clave:
    file: ${ISLA_SECRETOS:?ISLA_SECRETOS sin definir (secretos_archivos.db del rol islas)}/db/tls_clave
```

2. **`networks:`** (`:286-292`) pasa a ser exactamente (con comentarios en español equivalentes):

```yaml
networks:
  # Subredes FIJAS (contrato con infra-contabo): pg_hba nombra estas CIDR (10_compose.bats lo comprueba).
  # Ambas dentro de ISLA_SUBRED (10.210.2.0/24 de la isla control), al final del rango que reparte el dockerd.
  datos:
    internal: true
    ipam:
      config:
        - subnet: 10.210.2.96/28
  salida: {}
  # Sólo pgproxy: no interna porque Docker no publica desde una red interna.
  pg: {}
  # Sólo pgproxy y db: el proxy llega a Postgres por TCP (TLS de punta a punta), sin ver a n8n.
  pgtls:
    internal: true
    ipam:
      config:
        - subnet: 10.210.2.112/28
```

3. **`db`**:
   - `command` (`:69`) exactamente:
     `command: ["postgres", "-c", "hba_file=/etc/postgresql/pg_hba.conf", "-c", "ssl=on", "-c", "ssl_cert_file=/run/secrets/registro_tls_cert", "-c", "ssl_key_file=/run/secrets/registro_tls_clave", "-c", "ssl_min_protocol_version=TLSv1.3"]`
     y el comentario de `:68` dice que el pg_hba propio exige TLS a los lectores del portal y que Postgres termina TLS
     (TLS 1.3 mínimo).
   - Agregar `secrets: [registro_tls_cert, registro_tls_clave]`.
   - `networks: [datos, pgtls]` (`:78`).
   - Volúmenes sin cambios y en el mismo orden (`pgdata`, `pgsocket`, pg_hba). El comentario de `:72-73` deja de
     nombrar a pgproxy: el socket lo comparten `db` e `init`.
4. **`pgproxy`**:
   - Quitar `- pgsocket:/var/run/postgresql:ro` (`:230`).
   - `networks: [pg, pgtls]` (`:235`), con el comentario de `:233-234` reescrito: red `pg` propia (publica) + `pgtls`
     (interna, sólo con `db`); el proxy no ve a n8n.
   - Comentarios de `:221` («Sólo TCP → socket unix») y `:240` («responde 503 si el socket…»): TCP passthrough a
     `db:5432` por `pgtls`; HAProxy no termina TLS; la sonda responde 503 si `db:5432` no acepta TCP.
5. **Cabecera**: `:24-25` (pgproxy) → «publica Postgres en ISLA_PUERTO_POSTGRES para la isla `portal`, passthrough
   TCP hasta `db` por la red interna `pgtls`; el TLS lo termina Postgres (verify-full desde el portal)»; `:35`
   («Sin `subnet` fija») → «`datos` y `pgtls` con subred fija dentro de ISLA_SUBRED (contrato registro-tls; pg_hba
   las nombra); `salida` y `pg` las reparte el dockerd»; agregar en «Contrato con la isla» una línea:
   `ISLA_SECRETOS` (secretos como archivo del rol islas: `db/tls_cert`, `db/tls_clave`).
6. Ningún otro cambio (`init` sigue por el socket como `postgres`, sin TLS; n8n igual).

### 2.d `isla-control/produccion.env.example`

- En el bloque «Las pone el rol» (después de `ISLA_DATOS=…`, `:22`), exactamente:

```
# Directorio de los secretos como archivo (secretos_archivos del rol islas). TLS del registro: db/tls_cert y
# db/tls_clave (0400, uid 70 dentro del contenedor; la isla es rootless), montados en db como /run/secrets/registro_tls_cert y registro_tls_clave.
ISLA_SECRETOS=/var/lib/islas-secretos/control
```

- `:13`: `postgres (18004, sin dominio) → pgproxy:5432 → db:5432 por pgtls, con TLS (verify-full). Sólo la isla
  portal (acceso), roles portal_reader y portal_panel_reader.`

### Comandos de verificación (Tarea 2)

**Tramo A — el constructor** hace 2.a (borra los dos tests viejos de `:131-150` y agrega los cuatro `tls compose:`),
sin tocar compose, ejemplo ni `helpers.bash`, y corre solo lo liviano:

```
bash $S/verificar.sh registro-tls 2 'bats --count tests/isla/10_compose.bats'
bash $S/verificar.sh registro-tls 2 'test "$(grep -c "^@test \"tls compose: " tests/isla/10_compose.bats)" -eq 4'
```

Commit SOLO del test:
```
git commit --only -- tests/isla/10_compose.bats \
  -m "Isla control: tests del compose con TLS, redes de subred fija y proxy sin socket (rojo)"
```

**Orquestador — rojo** (mismo run que la Tarea 1):

```
bash $S/verificar.sh registro-tls 2 --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'
```
Rojo esperado en el log: los cuatro `tls compose:` fallan (sin redes fijas, sin `pgtls`, sin secretos, comando viejo).

**Tramo B — el constructor** hace 2.b–2.d, liviano:

```
bash $S/verificar.sh registro-tls 2 'make lint'
bash $S/verificar.sh registro-tls 2 'bash -n tests/isla/helpers.bash && grep -q "ISLA_SECRETOS" isla-control/produccion.env.example'
```

**Orquestador — verde** (run del PUNTO DE CONTROL 2):

```
bash $S/verificar.sh registro-tls 2 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
Criterio: los cuatro `tls compose:` en `ok`; `make test-isla` sin `not ok` (incluidos `pg_hba:` y `env:
produccion.env.example …`, que exige `ISLA_SECRETOS` en el ejemplo); `make lint` en 0 en el job `pruebas`.

Commit de la implementación (tramo B):
```
git commit --only -- isla-control/docker-compose.prod.yml isla-control/produccion.env.example \
  tests/isla/helpers.bash \
  -m "Isla control: db sirve TLS 1.3 con los secretos de infra y el proxy llega por TCP en una red interna propia" \
  -m "Postgres no negocia TLS por el socket, así que pgproxy deja el socket y llega a db por la red interna pgtls. datos y pgtls llevan subred fija porque pg_hba las nombra. El certificado y la clave llegan como secretos desde ISLA_SECRETOS (contrato con infra-contabo); sin esa entrega el compose falla nombrando la variable."
```

## Tarea 3: `haproxy.cfg` passthrough TCP a `db:5432` con el DNS de Docker

Archivos:
- `tests/isla/10_compose.bats`: agregar al final el test de 3.a, tal cual.
- `isla-control/pgproxy/haproxy.cfg` (3.b).

### 3.a Test de aceptación (agregar al final de `10_compose.bats`)

```bash
@test "tls pgproxy: passthrough TCP a db:5432 con el DNS de Docker; HAProxy no termina TLS ni usa el socket" {
  local ef
  ef="$(grep -Ev '^[[:space:]]*(#|$)' "$ISLA_DIR/pgproxy/haproxy.cfg" | tr -s ' \t' ' ' | sed 's/^ //')"
  grep -qx 'mode tcp' <<<"$ef"
  grep -qx 'bind :5432' <<<"$ef"
  grep -qx 'resolvers docker' <<<"$ef"
  grep -qx 'nameserver dns 127.0.0.11:53' <<<"$ef"
  grep -qx 'hold valid 10s' <<<"$ef"
  grep -qx 'backend registro' <<<"$ef"
  grep -qx 'server db db:5432 check inter 10s resolvers docker init-addr libc,none' <<<"$ef"
  [ "$(grep -c '^server ' <<<"$ef")" = 1 ]
  # Nada de TLS en HAProxy (lo negocia Postgres: verify-full verifica el certificado de Postgres) ni el socket viejo.
  run grep -Eq '(^| )(ssl|crt|ca-file|verify|alpn|ssl-min-ver)( |$)|/var/run/postgresql|\.s\.PGSQL' <<<"$ef"
  [ "$status" -eq 1 ]
  # La sonda del healthcheck sigue sólo en 127.0.0.1 y sin stats ni socket de administración.
  grep -qx 'bind 127.0.0.1:8405' <<<"$ef"
  run grep -Eq '^(stats|.* stats )|^stats socket' <<<"$ef"
  [ "$status" -eq 1 ]
}
```

### 3.b `isla-control/pgproxy/haproxy.cfg`

- `backend registro` (`:28-29`) pasa a: `server db db:5432 check inter 10s resolvers docker init-addr libc,none`
  (una sola línea `server`, con tabulador como el resto del archivo).
- Nueva sección (antes de `defaults` o después de `global`), exactamente (tabuladores):

```
resolvers docker
	nameserver dns 127.0.0.11:53
	hold valid 10s
```

- `global`, `defaults` (`mode tcp`, timeouts), `frontend postgres` (`bind :5432`, `maxconn 48`) y `frontend salud`
  sin cambios de configuración.
- Comentarios: reescribir `:1-9`: publica Postgres de la isla `control` hacia la isla `portal`; passthrough TCP a
  `db:5432` por la red interna `pgtls` (el DNS embebido de Docker resuelve `db`; `init-addr libc,none` deja
  arrancar aunque `db` aún no resuelva); **TLS de punta a punta**: HAProxy no termina TLS, el `SSLRequest` lo
  responde Postgres y el portal verifica (`verify-full`) el certificado de Postgres (SAN `IP:172.31.251.1`), no el de
  un intermediario; en pg_hba estas conexiones vienen de la subred de `pgtls` y sólo los lectores del portal con
  `hostssl` entran. Quitar el «Sin TLS a propósito». Comentario de la sonda (`:31`): «sana sólo si `db:5432` acepta
  conexiones TCP».

### Comandos de verificación (Tarea 3)

**Tramo A — el constructor** agrega 3.a al final de `10_compose.bats`, sin tocar `haproxy.cfg`, liviano:

```
bash $S/verificar.sh registro-tls 3 'bats --count tests/isla/10_compose.bats'
```

Commit SOLO del test y luego **PUNTO DE CONTROL 1: esperar al orquestador.**
```
git commit --only -- tests/isla/10_compose.bats \
  -m "Isla control: test del pgproxy en passthrough TCP hacia db:5432 (rojo)"
```

**Orquestador — rojo** (mismo run que las Tareas 1 y 2):

```
bash $S/verificar.sh registro-tls 3 --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'
```
Rojo esperado en el log: falla `tls pgproxy:` (`server db /var/run/postgresql/…`, sin `resolvers`).

**Tramo B — el constructor** hace 3.b, liviano:

```
bash $S/verificar.sh registro-tls 3 'grep -q "server db db:5432" isla-control/pgproxy/haproxy.cfg && grep -q "resolvers docker" isla-control/pgproxy/haproxy.cfg'
```

**Orquestador — verde** (run del PUNTO DE CONTROL 2):

```
bash $S/verificar.sh registro-tls 3 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
Criterio: `tls pgproxy:` en `ok` y `make test-isla` sin `not ok`.

Commit de la implementación (tramo B):
```
git commit --only -- isla-control/pgproxy/haproxy.cfg \
  -m "Isla control: pgproxy pasa a passthrough TCP hacia db:5432 (TLS de punta a punta)" \
  -m "HAProxy no termina TLS: reenvía el TCP por la red pgtls y el portal verifica con verify-full el certificado que presenta Postgres. Resuelve db con el DNS de Docker y arranca aunque db todavía no resuelva."
```

## Tarea 4: arranque real con TLS (`20_arranque.bats`)

Integración: no trae código de producción propio (lo trajeron las Tareas 1-3). **No hay `--rojo`** (no fabricar un
rojo revirtiendo código): se registra solo el verde.

Archivos:
- `tests/isla/compose.prueba.yml` (4.a).
- `tests/isla/20_arranque.bats` (4.b).
- `Makefile` (4.c, solo el comentario de `test-isla-arranque`).

### 4.a `tests/isla/compose.prueba.yml` (reemplazo completo, tal cual)

```yaml
# SOLO PARA LA PRUEBA DE ARRANQUE (tests/isla/20_arranque.bats), nunca en la isla: el Docker del Xeon
# no tiene pools libres, así que las redes de la corrida llevan subred explícita (10.231.7x.x/28).
# `datos` y `pgtls` tienen subred FIJA en producción (10.210.2.x, pg_hba las nombra): aquí se REEMPLAZAN
# (!override, no se suman) por las de la corrida, y db monta un pg_hba derivado del de producción con esas
# dos CIDR cambiadas y nada más (pg_hba_prueba en 20_arranque.bats). Así la prueba nunca crea redes 10.210.2.x.
networks:
  datos:
    ipam: !override
      config:
        - subnet: ${PRUEBA_SUBRED_DATOS:?PRUEBA_SUBRED_DATOS sin definir}
  salida:
    ipam:
      config:
        - subnet: ${PRUEBA_SUBRED_SALIDA:?PRUEBA_SUBRED_SALIDA sin definir}
  pg:
    ipam:
      config:
        - subnet: ${PRUEBA_SUBRED_PG:?PRUEBA_SUBRED_PG sin definir}
  pgtls:
    ipam: !override
      config:
        - subnet: ${PRUEBA_SUBRED_PGTLS:?PRUEBA_SUBRED_PGTLS sin definir}
services:
  db:
    volumes:
      # Mismo destino que el de producción: Compose fusiona los volúmenes por destino y éste lo reemplaza.
      - ${PRUEBA_PG_HBA:?PRUEBA_PG_HBA sin definir}:/etc/postgresql/pg_hba.conf:ro
```

### 4.b `tests/isla/20_arranque.bats`

Cambios exactos, en orden de archivo:

**(1) Cabecera** (`:7`): la línea de subredes pasa a
`#   PRUEBA_SUBRED_DATOS / _SALIDA / _PG / _PGTLS   subredes /28 libres (por omisión 10.231.74.0/28, .16/28, .32/28 y .48/28)`
y agregar debajo:
```
# TLS: setup_file genera en $BATS_FILE_TMPDIR una CA de prueba, un certificado del servidor con SAN IP:127.0.0.1 y una
# CA ajena (nunca claves en el repo), y monta el certificado y la clave como los secretos de producción vía
# ISLA_SECRETOS del app.env de prueba. Nada lee /var/lib/islas-secretos del host.
```

**(2)** Inmediatamente después de `psql_como` (`:19-25`), agregar:

```bash
# psql_local <rol> <variable con la clave> <base>: entra por TCP a 127.0.0.1 DENTRO de db (login humano y ops_reader:
# pg_hba sólo los deja por ahí). La clave viaja por entorno (-e PGPASSWORD sin valor), no en argv.
psql_local() {
  local rol="$1" var="$2" base="$3"
  PGPASSWORD="${!var}" docker exec -i -e PGPASSWORD "$SLUG-db" \
    psql -X -At -h 127.0.0.1 -U "$rol" -d "$base" -c 'SELECT current_user' 2>&1
}
```

**(3)** Reemplazar `psql_publicado` (`:44-51`, comentario incluido) por:

```bash
# psql_publicado <rol> <variable con la clave> <base> [opción libpq…]: entra como lo hará el portal, por el puerto
# PUBLICADO (127.0.0.1:ISLA_PUERTO_POSTGRES → pgproxy, passthrough TCP → db:5432 por pgtls). Por omisión
# sslmode=verify-full con la CA de prueba (como REGISTRY_SSLMODE/REGISTRY_SSLROOTCERT del portal); cada opción extra
# (clave=valor) va al final de la cadena de conexión y gana sobre la anterior. Consulta: $PSQL_SQL o
# SELECT current_user. Cliente efímero en la red del host con sólo las dos CA montadas; la clave viaja por entorno.
psql_publicado() {
  local rol="$1" var="$2" base="$3"; shift 3
  PGPASSWORD="${!var}" docker run --rm --network host -e PGPASSWORD \
    -v "$TLS_DIR/ca.crt:/tls/ca.crt:ro" -v "$TLS_DIR/otra-ca.crt:/tls/otra-ca.crt:ro" --entrypoint psql "$IMG_PG" \
    -X -At -c "${PSQL_SQL:-SELECT current_user}" \
    "host=127.0.0.1 port=$ISLA_PUERTO_POSTGRES user=$rol dbname=$base sslmode=verify-full sslrootcert=/tls/ca.crt $*" 2>&1
}

# pg_hba_prueba: el pg_hba de PRODUCCIÓN con sus dos CIDR fijas (pgtls y datos) cambiadas por las subredes de la
# corrida, y nada más (exporta PRUEBA_PG_HBA para compose.prueba.yml). Así la prueba ejercita las reglas reales sin
# crear redes 10.210.2.x en el host; que esas CIDR son las del compose lo prueba 10_compose.bats.
pg_hba_prueba() {
  local origen="$ISLA_DIR/db/pg_hba.conf" reglas
  reglas="$(grep -Ev '^[[:space:]]*(#|$)' "$origen")"
  [ "$(grep -c '10\.210\.2\.112/28' <<<"$reglas")" = 2 ] && [ "$(grep -c '10\.210\.2\.96/28' <<<"$reglas")" = 2 ] ||
    { echo "pg_hba.conf: no están las dos CIDR fijas del contrato (pgtls y datos, dos veces cada una)" >&3; return 1; }
  PRUEBA_PG_HBA="$BATS_FILE_TMPDIR/pg_hba.conf"
  sed -e "s#10\.210\.2\.112/28#$PRUEBA_SUBRED_PGTLS#g" -e "s#10\.210\.2\.96/28#$PRUEBA_SUBRED_DATOS#g" \
    "$origen" >"$PRUEBA_PG_HBA"
  # escribir_env deja umask 077: el uid 70 de db tiene que poder leerlo.
  chmod 0644 "$PRUEBA_PG_HBA"
  export PRUEBA_PG_HBA
}

# tls_preparar: CA de prueba, certificado del servidor (EC P-256, SAN IP:127.0.0.1: el host con el que conecta la
# prueba; en producción infra emite SAN IP:172.31.251.1) y una CA ajena, en $BATS_FILE_TMPDIR/tls. El certificado y
# la clave van a $ISLA_SECRETOS/db/{tls_cert,tls_clave} con dueño uid 70 y 0400, como los entrega infra: Postgres
# exige que la clave sea de su uid y sin acceso de grupo ni otros. El chown lo hace un contenedor efímero de la misma
# imagen de Postgres (los secretos de Compose sin Swarm son bind mounts: el dueño es el del host).
tls_preparar() {
  TLS_DIR="$BATS_FILE_TMPDIR/tls"
  mkdir -p "$TLS_DIR"
  local d="$TLS_DIR" n
  for n in ca otra-ca; do
    openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out "$d/$n.key" 2>/dev/null
    openssl req -x509 -new -key "$d/$n.key" -sha256 -days 2 -subj "/CN=prueba $n" \
      -addext "basicConstraints=critical,CA:TRUE,pathlen:0" -addext "keyUsage=critical,keyCertSign,cRLSign" \
      -out "$d/$n.crt" 2>/dev/null
  done
  openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out "$d/servidor.key" 2>/dev/null
  openssl req -new -key "$d/servidor.key" -subj "/CN=registro prueba" -out "$d/servidor.csr" 2>/dev/null
  printf '%s\n' 'basicConstraints=critical,CA:FALSE' 'keyUsage=critical,digitalSignature' \
    'extendedKeyUsage=serverAuth' 'subjectAltName=IP:127.0.0.1' >"$d/servidor.ext"
  openssl x509 -req -in "$d/servidor.csr" -CA "$d/ca.crt" -CAkey "$d/ca.key" -CAcreateserial -CAserial "$d/ca.srl" \
    -days 2 -sha256 -extfile "$d/servidor.ext" -out "$d/servidor.crt" 2>/dev/null
  openssl verify -CAfile "$d/ca.crt" "$d/servidor.crt" >/dev/null
  chmod 0644 "$d/ca.crt" "$d/otra-ca.crt"
  cp "$d/servidor.crt" "$ISLA_SECRETOS/db/tls_cert"
  cp "$d/servidor.key" "$ISLA_SECRETOS/db/tls_clave"
  docker run --rm --user 0:0 --network none -v "$ISLA_SECRETOS/db:/s" --entrypoint sh "$IMG_PG" \
    -c 'chown 70:70 /s/tls_cert /s/tls_clave && chmod 0400 /s/tls_cert /s/tls_clave'
  export TLS_DIR
}
```

**(4)** Reemplazar `setup_file` completo (`:53-72`) por:

```bash
setup_file() {
  docker info >/dev/null 2>&1 || skip "sin acceso al daemon de Docker"
  export SLUG="ctlprueba$(openssl rand -hex 3)"
  export PUERTO=$((20000 + RANDOM % 9000))
  export ENV_PRUEBA="$BATS_FILE_TMPDIR/app.env"
  export PRUEBA_SUBRED_DATOS="${PRUEBA_SUBRED_DATOS:-10.231.74.0/28}"
  export PRUEBA_SUBRED_SALIDA="${PRUEBA_SUBRED_SALIDA:-10.231.74.16/28}"
  export PRUEBA_SUBRED_PG="${PRUEBA_SUBRED_PG:-10.231.74.32/28}"
  export PRUEBA_SUBRED_PGTLS="${PRUEBA_SUBRED_PGTLS:-10.231.74.48/28}"
  escribir_env "$ENV_PRUEBA" 127.0.0.1 "$PUERTO" "$SLUG"
  echo "REGISTRO_ADMIN_LOGIN='adminprueba'" >>"$ENV_PRUEBA"
  # Las claves de la corrida, para entrar con cada rol (sólo en el entorno de este proceso). Trae ISLA_SECRETOS.
  set -a
  # shellcheck disable=SC1090
  source "$ENV_PRUEBA"
  set +a
  pg_hba_prueba
  IMG_PG="$(compose config --format json | jq -r '.services.db.image')"
  export IMG_PG
  tls_preparar
  # El override de la prueba tiene que haber REEMPLAZADO (no sumado) las subredes fijas y el pg_hba de producción.
  local cfg
  cfg="$(compose config --format json)"
  [ "$(jq -r '.networks.datos.ipam.config | map(.subnet) | join(",")' <<<"$cfg")" = "$PRUEBA_SUBRED_DATOS" ] &&
    [ "$(jq -r '.networks.pgtls.ipam.config | map(.subnet) | join(",")' <<<"$cfg")" = "$PRUEBA_SUBRED_PGTLS" ] &&
    [ "$(jq -r '[.services.db.volumes[] | select(.target == "/etc/postgresql/pg_hba.conf") | .source] | join(",")' <<<"$cfg")" = "$PRUEBA_PG_HBA" ] ||
    { echo "compose.prueba.yml no reemplazó las subredes fijas o el pg_hba de producción" >&3; return 1; }
  compose up -d --wait --wait-timeout 300 >"$BATS_FILE_TMPDIR/up.log" 2>&1 || {
    cat "$BATS_FILE_TMPDIR/up.log" >&3; compose logs --tail 60 >&3 2>&1; return 1; }
}
```

**(5)** Reemplazar el test `"postgres: cada rol entra con su clave del entorno sólo a su base"` (`:106-121`) por estos
dos, tal cual:

```bash
@test "postgres: por la red datos sólo n8n_app → n8n y n8n_writer → hefesto_registry; todo lo demás, rechazo de pg_hba" {
  run psql_como n8n_writer REGISTRO_N8N_WRITER_PASSWORD hefesto_registry
  [ "$status" -eq 0 ] && [ "$output" = n8n_writer ] || { echo "$output"; false; }
  run psql_como n8n_app DB_PASSWORD n8n
  [ "$status" -eq 0 ] && [ "$output" = n8n_app ] || { echo "$output"; false; }
  # Clave mala: falla la autenticación (la línea es scram, no un reject que esconda un trust).
  run psql_como n8n_writer DB_PASSWORD hefesto_registry
  [ "$status" -ne 0 ] && [[ "$output" == *"password authentication failed"* ]] || { echo "$output"; false; }
  # Cada otro par rol/base, con la clave CORRECTA del rol: pg_hba lo rechaza antes de pedir la clave.
  local caso rol var base
  for caso in "n8n_writer REGISTRO_N8N_WRITER_PASSWORD n8n" "n8n_app DB_PASSWORD hefesto_registry" \
              "portal_reader REGISTRO_PORTAL_READER_PASSWORD hefesto_registry" \
              "ops_reader REGISTRO_OPS_READER_PASSWORD hefesto_registry" \
              "adminprueba REGISTRO_ADMIN_PASSWORD hefesto_registry" "postgres DB_ROOT_PASSWORD postgres"; do
    read -r rol var base <<<"$caso"
    run psql_como "$rol" "$var" "$base"
    [ "$status" -ne 0 ] && [[ "$output" == *"pg_hba.conf rejects connection"* ]] || { echo "entró o falló distinto: $caso → $output"; false; }
  done
}

@test "postgres: dentro de db por 127.0.0.1 entran el login humano, ops_reader y postgres; los lectores del portal no; CONNECT sigue por base" {
  run psql_local adminprueba REGISTRO_ADMIN_PASSWORD hefesto_registry
  [ "$status" -eq 0 ] && [ "$output" = adminprueba ] || { echo "$output"; false; }
  run psql_local ops_reader REGISTRO_OPS_READER_PASSWORD hefesto_registry
  [ "$status" -eq 0 ] && [ "$output" = ops_reader ] || { echo "$output"; false; }
  run psql_local postgres DB_ROOT_PASSWORD postgres
  [ "$status" -eq 0 ] && [ "$output" = postgres ] || { echo "$output"; false; }
  run psql_local portal_reader REGISTRO_PORTAL_READER_PASSWORD hefesto_registry
  [ "$status" -ne 0 ] && [[ "$output" == *"pg_hba.conf rejects connection"* ]] || { echo "$output"; false; }
  # pg_hba deja pasar por 127.0.0.1, pero cada rol sigue entrando sólo a su base (CONNECT de init).
  run psql_local n8n_writer REGISTRO_N8N_WRITER_PASSWORD n8n
  [ "$status" -ne 0 ] && [[ "$output" == *"permission denied for database"* ]] || { echo "$output"; false; }
  run psql_local n8n_app DB_PASSWORD hefesto_registry
  [ "$status" -ne 0 ] && [[ "$output" == *"permission denied for database"* ]] || { echo "$output"; false; }
}
```

**(6)** Reemplazar el test `"postgres publicado: sólo portal_reader entra, …"` (`:123-148`) por estos cuatro, tal cual:

```bash
@test "postgres publicado (TLS): portal_reader entra con verify-full y TLS 1.3, cifrado hasta Postgres" {
  # Postgres sirve TLS (ssl=on, mínimo TLS 1.3) con el certificado de los secretos.
  [ "$(psql_db -d postgres -c 'SHOW ssl')" = on ]
  [ "$(psql_db -d postgres -c 'SHOW ssl_min_protocol_version')" = TLSv1.3 ]
  [ "$(psql_db -d postgres -c 'SHOW ssl_cert_file')" = /run/secrets/registro_tls_cert ]
  # (a) verify-full con la CA de prueba contra 127.0.0.1 (el SAN del certificado de prueba).
  run psql_publicado portal_reader REGISTRO_PORTAL_READER_PASSWORD hefesto_registry
  [ "$status" -eq 0 ] && [ "$output" = portal_reader ] || { echo "$output"; false; }
  # La sesión que ve Postgres va con TLS 1.3: el proxy no termina TLS.
  PSQL_SQL="SELECT ssl::text || ':' || version FROM pg_stat_ssl WHERE pid = pg_backend_pid()" \
    run psql_publicado portal_reader REGISTRO_PORTAL_READER_PASSWORD hefesto_registry
  [ "$status" -eq 0 ] && [ "$output" = "true:TLSv1.3" ] || { echo "$output"; false; }
  # Clave mala con TLS: falla la autenticación (scram, no un reject que esconda un trust).
  run psql_publicado portal_reader DB_PASSWORD hefesto_registry
  [ "$status" -ne 0 ] && [[ "$output" == *"password authentication failed"* ]] || { echo "$output"; false; }
}

@test "postgres publicado (TLS): sin TLS, rechazo de pg_hba; otra CA o un nombre fuera del SAN, falla la verificación; TLS 1.2, rechazado" {
  # (b) sslmode=disable: la única línea de los lectores es hostssl; por pgtls sin TLS cae en el reject.
  run psql_publicado portal_reader REGISTRO_PORTAL_READER_PASSWORD hefesto_registry sslmode=disable
  [ "$status" -ne 0 ] && [[ "$output" == *"pg_hba.conf rejects connection"*"no encryption"* ]] || { echo "$output"; false; }
  # (c) otra CA: el certificado del servidor no verifica.
  run psql_publicado portal_reader REGISTRO_PORTAL_READER_PASSWORD hefesto_registry sslrootcert=/tls/otra-ca.crt
  [ "$status" -ne 0 ] && [[ "$output" == *"certificate verify failed"* ]] || { echo "$output"; false; }
  # (c') la CA correcta pero otro nombre de host: verify-full compara con el SAN (sólo IP:127.0.0.1).
  run psql_publicado portal_reader REGISTRO_PORTAL_READER_PASSWORD hefesto_registry host=localhost
  [ "$status" -ne 0 ] && [[ "$output" == *"does not match host name"* ]] || { echo "$output"; false; }
  # (e) un cliente que no llega a TLS 1.3 no negocia (ssl_min_protocol_version=TLSv1.3 en db).
  run psql_publicado portal_reader REGISTRO_PORTAL_READER_PASSWORD hefesto_registry ssl_max_protocol_version=TLSv1.2
  [ "$status" -ne 0 ] && [[ "$output" == *"protocol version"* || "$output" == *"unsupported protocol"* || "$output" == *"no protocols available"* ]] ||
    { echo "$output"; false; }
  # El mismo cliente con TLS 1.3 permitido sí entra (lo que falló fue la versión, no otra cosa).
  run psql_publicado portal_reader REGISTRO_PORTAL_READER_PASSWORD hefesto_registry ssl_max_protocol_version=TLSv1.3
  [ "$status" -eq 0 ] && [ "$output" = portal_reader ] || { echo "$output"; false; }
}

@test "postgres publicado (TLS): por el proxy, portal_reader a otra base y cualquier otro rol con su clave correcta, rechazo de pg_hba (con y sin TLS)" {
  local modo caso rol var base
  for modo in "" "sslmode=disable"; do
    for caso in "portal_reader REGISTRO_PORTAL_READER_PASSWORD n8n" "portal_reader REGISTRO_PORTAL_READER_PASSWORD postgres" \
                "n8n_app DB_PASSWORD n8n" "n8n_app DB_PASSWORD hefesto_registry" \
                "n8n_writer REGISTRO_N8N_WRITER_PASSWORD hefesto_registry" "ops_reader REGISTRO_OPS_READER_PASSWORD hefesto_registry" \
                "adminprueba REGISTRO_ADMIN_PASSWORD hefesto_registry" "postgres DB_ROOT_PASSWORD postgres" \
                "postgres DB_ROOT_PASSWORD hefesto_registry" "postgres DB_ROOT_PASSWORD n8n"; do
      read -r rol var base <<<"$caso"
      # $modo sin comillas a propósito: vacío = sin opción extra (verify-full por omisión).
      # shellcheck disable=SC2086
      run psql_publicado "$rol" "$var" "$base" $modo
      [ "$status" -ne 0 ] && [[ "$output" == *"pg_hba.conf rejects connection"* ]] ||
        { echo "entró o falló distinto (${modo:-verify-full}): $caso → $output"; false; }
    done
  done
  # Dentro de la isla nada cambió: docker exec (peer) y la red datos (scram) siguen entrando.
  [ "$(psql_db -d postgres -c 'SELECT current_user')" = postgres ]
  run psql_como n8n_writer REGISTRO_N8N_WRITER_PASSWORD hefesto_registry
  [ "$status" -eq 0 ] && [ "$output" = n8n_writer ]
}

@test "postgres publicado (TLS): portal_panel_reader igual que portal_reader (llega con feature/panel-reader, 0022)" {
  [ -n "${REGISTRO_PORTAL_PANEL_READER_PASSWORD:-}" ] ||
    skip "REGISTRO_PORTAL_PANEL_READER_PASSWORD no está en el app.env de prueba: llega con feature/panel-reader (0022)"
  run psql_publicado portal_panel_reader REGISTRO_PORTAL_PANEL_READER_PASSWORD hefesto_registry
  [ "$status" -eq 0 ] && [ "$output" = portal_panel_reader ] || { echo "$output"; false; }
  run psql_publicado portal_panel_reader REGISTRO_PORTAL_PANEL_READER_PASSWORD hefesto_registry sslmode=disable
  [ "$status" -ne 0 ] && [[ "$output" == *"pg_hba.conf rejects connection"*"no encryption"* ]] || { echo "$output"; false; }
  run psql_publicado portal_panel_reader REGISTRO_PORTAL_PANEL_READER_PASSWORD n8n
  [ "$status" -ne 0 ] && [[ "$output" == *"pg_hba.conf rejects connection"* ]] || { echo "$output"; false; }
  # Ni por datos ni por 127.0.0.1: sólo por pgtls con TLS.
  run psql_como portal_panel_reader REGISTRO_PORTAL_PANEL_READER_PASSWORD hefesto_registry
  [ "$status" -ne 0 ] && [[ "$output" == *"pg_hba.conf rejects connection"* ]] || { echo "$output"; false; }
  run psql_local portal_panel_reader REGISTRO_PORTAL_PANEL_READER_PASSWORD hefesto_registry
  [ "$status" -ne 0 ] && [[ "$output" == *"pg_hba.conf rejects connection"* ]] || { echo "$output"; false; }
}
```

**(7)** En `"init: rotar DB_ROOT_PASSWORD …"` (`:180-195`): las tres llamadas `psql_como postgres …` (`:186`, `:188`,
`:193`) pasan a `psql_local postgres …` con los mismos argumentos (el superusuario ya no entra por `datos`). Nada más.

**(8)** En `"init: un login humano que deja de estar en REGISTRO_ADMIN_LOGIN …"` (`:197-214`): las dos llamadas
`psql_como adminprueba …` (`:203`, `:212`) pasan a `psql_local adminprueba …`. Nada más.

El resto del archivo (incluidos `:150-170` y `:216-223`, que siguen usando `psql_como n8n_writer`) no cambia.

### 4.c `Makefile`

Comentario de `test-isla-arranque` (`:15`): «(Docker; subredes 10.231.74.0/28, .16/28, .32/28 y .48/28; TLS con CA de
prueba generada en el test)». Nada más.

### 4.d Quitar el `skip` del caso `portal_panel_reader` (la rama ya trae 0022)

El tramo B corre después del rebase del PUNTO DE CONTROL 1, así que la rama ya tiene `feature/panel-reader` (0022 y
`REGISTRO_PORTAL_PANEL_READER_PASSWORD` en `escribir_env`). Es exactamente el caso que «Dependencias con ramas
hermanas» manda resolver: en el test `"postgres publicado (TLS): portal_panel_reader igual que portal_reader (llega con
feature/panel-reader, 0022)"` se **quitan las dos líneas** `[ -n "${REGISTRO_PORTAL_PANEL_READER_PASSWORD:-}" ] ||` y
`skip "…"`; el resto del test no cambia. Precondición: `test -f migraciones/0022_portal_panel_reader.sql`; si no se
cumple, no se quita nada y se escribe `bloqueo.md`. Las líneas citadas de `20_arranque.bats` y `helpers.bash` son de
`8b69ea3`: tras el rebase se corren (panel-reader agregó un test después de `:172-178` y una variable en
`escribir_env`); ubicar cada cambio por nombre de test o de función.

### Verificación (Tarea 4; pesada: arranca la isla entera; **solo en el CI**, paso `make test-isla-arranque`)

**Tramo B — el constructor**, liviano:

```
bash $S/verificar.sh registro-tls 4 'bats --count tests/isla/20_arranque.bats'
bash $S/verificar.sh registro-tls 4 'make lint'
bash $S/verificar.sh registro-tls 4 '! grep -n "skip \"REGISTRO_PORTAL_PANEL_READER_PASSWORD" tests/isla/20_arranque.bats'
bash $S/verificar.sh registro-tls 4 '! git grep -nE "BEGIN (EC |)PRIVATE KEY"'
```

**Orquestador — verde** (run del PUNTO DE CONTROL 2; no hay `--rojo`):

```
bash $S/verificar.sh registro-tls 4 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Criterio: todo `20_arranque.bats` en `ok` en el log del job `isla`, **incluido** el de `portal_panel_reader` (ya sin
`skip`: la base trae 0022); `make test-isla` sin `not ok`; `make lint` en 0. Si falla por algo ajeno a TLS (n8n que no arranca, subred ocupada, imagen que no baja), diagnosticarlo y
reportarlo con el error literal en `bloqueo.md`, sin tocar los tests. Si falla el handshake TLS (e) con un mensaje
distinto de los tres aceptados, **no** ampliar la lista: reportarlo con el mensaje literal.

Commit:
```
git commit --only -- tests/isla/20_arranque.bats tests/isla/compose.prueba.yml Makefile \
  -m "Isla control: el arranque real prueba el registro con TLS verify-full por el puerto publicado" \
  -m "La prueba genera una CA y un certificado efímeros (SAN IP:127.0.0.1) y los monta como los secretos de producción. Comprueba que portal_reader entra con verify-full y TLS 1.3, que sin TLS, con otra CA, con otro nombre o con TLS 1.2 no entra, y que por el proxy ningún otro rol pasa. No crea redes 10.210.2.x: usa subredes de la corrida y el pg_hba de producción con esas dos CIDR cambiadas."
```

## Tarea 5: README — TLS, contrato y orden de despliegue

Archivo: `README.md` (solo documentación).

1. Tabla de `isla-control/` (`:207-209`): `docker-compose.prod.yml` menciona TLS en `db` (secretos
   `registro_tls_cert`/`registro_tls_clave`) y `pgproxy` passthrough; fila `db/pg_hba.conf` describe las reglas
   nuevas (lectores sólo `hostssl` desde `pgtls`; n8n sólo desde `datos`; humanos por `127.0.0.1`; resto `reject`);
   fila `pgproxy/haproxy.cfg`: «TCP `:5432` → `db:5432` por `pgtls` (passthrough, no termina TLS); DNS de Docker».
2. «Contrato y endurecimiento» (`:216-236`): `:218` «Sin `subnet` fija» → «`datos` (10.210.2.96/28) y `pgtls`
   (10.210.2.112/28) con subred fija (pg_hba las nombra); `salida` y `pg` las reparte el dockerd»; fila de
   `ISLA_PUERTO_POSTGRES` (`:225`): `pgproxy:5432` → `db:5432` (TLS), roles `portal_reader` y `portal_panel_reader`;
   `:235-236`: red `pgtls` interna sólo `pgproxy` y `db`.
3. Reescribir «Postgres hacia el portal (`pgproxy`)» (`:255-287`) como **«Postgres hacia el portal (TLS verify-full)»**:
   - Camino: portal → `172.31.251.1:18004` → `pgproxy` (HAProxy passthrough) → `db:5432` por `pgtls` → Postgres
     termina TLS (`ssl=on`, `ssl_min_protocol_version=TLSv1.3`). Por qué no por socket (Postgres no negocia TLS por
     socket) y por qué HAProxy no termina TLS (verify-full verifica a Postgres, no a un intermediario).
   - Tabla del pg_hba nueva (las 10 reglas, con «para qué»), igual que la tabla actual.
   - **Las líneas de n8n siguen a `N8N_DB_NOMBRE`/`N8N_DB_USUARIO` (valores por omisión del compose), a
     `REGISTRO_DB` y a la credencial `pg-registry-writer` (`n8n_writer`): si cambian, cambia el pg_hba y su test
     (`10_compose.bats`, «pg_hba: las dos líneas de n8n …»).**
   - Certificados (contrato con infra-contabo, plan `registro-tls` + anexo): infra entrega
     `${ISLA_SECRETOS}/db/tls_cert` y `tls_clave` (EC P-256, 0400, dueño uid 70 **dentro del contenedor**: la isla es
     rootless, nunca `chown 70` en el host), SAN `IP:172.31.251.1` (= `ISLA_BIND_IP`), sin DNS; CA propia de la isla
     control. El portal usa `REGISTRY_SSLMODE=verify-full` y `REGISTRY_SSLROOTCERT` (libpq ≥ 14 para SAN por IP).
   - **Orden de despliegue acordado con infra** (numerado, en este orden, literal):
     1. CA y certificado (César en persona: `make registro-tls-ca`, `registro-tls-emitir`, `make apply` de infra,
        que entrega `ISLA_SECRETOS` y los archivos);
     2. down/up de control con registro-tls, **sin migraciones** (`REGISTRO_MIGRAR=0` por omisión, en el target de
        infra): `docker compose … down` sin `-v` antes del `up` (**paso OBLIGATORIO del primer despliegue**, no
        condicional: `datos` pasa a subred fija y la red existente no se puede reutilizar). Va encadenado en el
        target de despliegue de infra-contabo y lo ejecuta la sesión de infra, **nunca a mano**. Sin `-v`: los
        volúmenes con nombre (`pgdata`, `n8n`) se conservan. Corte de n8n y del registro mientras dura (webhooks
        públicos e internos fallan en ese lapso);
     3. migración 0020;
     4. migración 0021;
     5. migración 0022;
     6. secreto del panel-reader (`pg_portal_panel_reader` → `REGISTRO_PORTAL_PANEL_READER_PASSWORD`, `up` de control);
     7. alta del portal con `verify-full` (dev-cc).
     El portal que hoy no existe nace con `verify-full`, con libpq ≥ 14 y fijando `app.tenant_uuid` por transacción
     (`SET LOCAL` / `set_config(…, true)`: con Octane las conexiones persisten entre peticiones, así que nunca por
     conexión).
     Sin 1, el `up` del paso 2 falla con «ISLA_SECRETOS sin definir». Despliegues posteriores: `up` normal.
   - Frases literales que la verificación busca en el README: «down` sin `-v` antes del `up`» (dentro de
     «`docker compose … down` sin `-v` antes del `up`»), «nunca a mano», «alta del portal con `verify-full`»,
     «`REGISTRO_MIGRAR=0`» y «por transacción».
   - **Rotación:** los secretos de archivo son bind mounts del inodo: tras `make apply` con el certificado nuevo,
     `docker compose … up -d --force-recreate db` (y `pgproxy` si quedara colgado).
   - Riesgo declarado: `ssl_min_protocol_version=TLSv1.3` deja fuera a clientes que no llegan a TLS 1.3 (libpq con
     OpenSSL < 1.1.1); el portal (libpq 17 de Alpine) y el `psql` de la imagen sí llegan. n8n no usa TLS (red
     `datos` interna, `host`).
   - Quién llega por dónde y lo que prueba `20_arranque.bats` (los casos a–e, otros roles rechazados por el proxy
     con y sin TLS, `datos` sólo para n8n, `127.0.0.1` para humanos y `ops_reader`).
   - Login humano: igual que hoy (`docker exec -it control-db psql -h 127.0.0.1 -U <login> -d hefesto_registry`).
   - Quitar «**Sin TLS, a propósito:** …» (`:279-283`).
4. «Variables» (`:307-327`): agregar `ISLA_SECRETOS` a la lista de lo que escribe el rol (`:309-311`), con una frase
   (secretos como archivo; TLS del registro en `db/`).
5. «Levantar» (`:347-348`): la credencial `pg-registry-writer` (host `db`, base `hefesto_registry`) entra por `datos`
   sin TLS: queda igual, pero si cambia el rol o la base, cambia el pg_hba.

Verificación:
```
bash $S/verificar.sh registro-tls 5 'grep -q "Postgres hacia el portal (TLS verify-full)" README.md && grep -q "ISLA_SECRETOS" README.md && grep -q "pg-registry-writer" README.md && grep -q "TLSv1.3" README.md && grep -q "force-recreate db" README.md && grep -qF "down\` sin \`-v\` antes del \`up\`" README.md && grep -q "nunca a mano" README.md && grep -q "alta del portal con \`verify-full\`" README.md && grep -q "REGISTRO_MIGRAR=0" README.md && grep -q "por transacción" README.md && ! grep -q "app.tenant_uuid\` por conexión" README.md && ! grep -q "release del portal" README.md && ! grep -q "Sin TLS, a propósito" README.md'
bash $S/verificar.sh registro-tls 5 'make lint'
```

(Tramo B, local, el constructor.) Tras el commit, **PUNTO DE CONTROL 2: esperar al orquestador.** Orquestador, tras el
push:

```
bash $S/verificar.sh registro-tls 5 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Commit:
```
git commit --only -- README.md -m "Isla control: README documenta el TLS verify-full del registro, el contrato con infra y el orden de despliegue"
```

## Dependencias con ramas hermanas (para el orquestador)

- **0022 `feature/panel-reader`.** Sin dependencia de código: el pg_hba ya nombra `portal_panel_reader` (un rol
  inexistente no rompe nada) y su caso de arranque hace `skip` mientras `escribir_env` no traiga
  `REGISTRO_PORTAL_PANEL_READER_PASSWORD`. Al rebasar una sobre la otra:
  - `tests/isla/helpers.bash`: conflicto textual trivial en `escribir_env` (panel suma la variable al `for v in …`;
    esta rama suma `ISLA_SECRETOS` y los marcadores). Quedan las dos cosas.
  - panel-reader ya **no** tiene test de entrada por red (lo dejó a este carril): su arranque solo prueba init + 0022
    por `docker exec`. El test de esta rama `"postgres publicado (TLS): portal_panel_reader igual que portal_reader
    (llega con feature/panel-reader, 0022)"` (Tarea 4, (6)) es el **ÚNICO** test de entrada de `portal_panel_reader`
    por red: puerto publicado con TLS (`verify-full` entra; `disable`, base `n8n`, red `datos` y `127.0.0.1`
    rechazados). Con el rebase sobre 0022 en el PUNTO DE CONTROL 1, **el `skip` se quita** en el tramo B (paso 4.d, lo hace
    el constructor porque el tramo B ya corre sobre la base con 0022; las dos líneas
    `[ -n "${REGISTRO_PORTAL_PANEL_READER_PASSWORD:-}" ] || skip …`), para que nunca pase en silencio si la
    variable faltara; el resto del test no cambia.
- **0020 / 0021.** Sin solapamiento: este carril no toca `migraciones/` ni `tests/*.bats` del registro. Por el
  orden de integración llegan en la base rebasada; el job `pruebas` del CI comprueba que la suite sigue verde.
- **Job `isla` del CI** (Tarea 1 de `feature/panel-reader`): dependencia dura. Este carril no lo crea ni lo cambia.

## Verificación final

La corre el **orquestador** en el PUNTO DE CONTROL 2 (el remoto, sobre el mismo run del verde; el resto, local y
liviano):

```
bash $S/verificar.sh registro-tls final 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
bash $S/verificar.sh registro-tls final 'make lint'
bash $S/verificar.sh registro-tls final 'git diff --quiet __BASE__ -- migraciones bin tests/fixtures isla-control/init isla-control/puerta .github'
bash $S/verificar.sh registro-tls final '! git grep -nE "BEGIN (EC |)PRIVATE KEY"'
bash $S/verificar.sh registro-tls final 'red-team-fuzzer .'
bash $S/verificar.sh registro-tls final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: todos los checks del PR en `pass`/`skipping` con la cabeza = `HEAD` (en `isla`: `make test-isla`,
`30_workflow_desplegar.bats` y `20_arranque.bats` sin `not ok`; en `pruebas`: lint y suite del registro); `make lint`
en 0; el `git diff --quiet` contra `__BASE__` en 0 (no se tocaron migraciones, runner, fixtures, init, puerta ni CI);
ninguna clave privada en el repo; escáneres en 0. `make test-isla` local sale de la verificación (es docker).

## Riesgos declarados

- `ssl_min_protocol_version=TLSv1.3` deja fuera a clientes viejos (libpq con OpenSSL < 1.1.1, drivers sin TLS 1.3).
  El único cliente previsto del puerto publicado es el portal, que nace con libpq ≥ 14 (la imagen trae libpq 17); n8n no usa TLS (red `datos`). Si aparece otro
  cliente, que llegue a TLS 1.3 o se discute bajar a 1.2 (decisión de César, no de este plan).
- Subredes fijas: `10.210.2.96/28` y `10.210.2.112/28` pueden chocar con redes existentes en un host de desarrollo o
  con otra corrida. La prueba de arranque **no** las crea (las reemplaza por `PRUEBA_SUBRED_*` y deriva el pg_hba);
  las pruebas estáticas no crean redes. Un `up` del compose de producción en un host donde choquen falla ruidoso
  («Pool overlaps»), no en silencio; en desarrollo ese riesgo sigue si alguien levanta el compose de producción tal
  cual. En la isla no hay choque: es parte del contrato de infra que `10.210.2.96/27` (las dos /28 fijas) queda
  **fuera** del pool automático del dockerd de control, así que `salida` y `pg` nunca reciben esas subredes.
- La prueba ejercita las reglas del pg_hba con CIDR sustituidas: que las CIDR literales coincidan con las subredes
  del compose lo prueba `10_compose.bats` (Tarea 2), no el arranque.
- `local all all scram-sha-256` (antes `reject`) abre el socket a SCRAM para todos los roles salvo los lectores del
  portal; el socket solo lo montan `db` e `init` (la Tarea 2 lo comprueba), así que no hay camino nuevo desde fuera.
  Es lo que fija el contrato.
- `ops_reader` y el login humano sólo entran por `127.0.0.1` dentro de `db` (vía `docker exec`). Si alguna
  herramienta de ops lee el registro por red como `ops_reader`, deja de poder (ver decisiones).
- Primer despliegue: `datos` cambia de configuración (subred fija) y la red existente no se reutiliza: `docker
  compose … down` **sin `-v`** antes del `up` es **obligatorio** (paso 2 del orden acordado), encadenado en el target
  de despliegue de infra-contabo y ejecutado por la sesión de infra, nunca a mano. Corte de n8n y del registro
  durante el down/up. Un `-v` por error borraría `pgdata` y `n8n`: por eso no se deja a mano.

## Fuera de alcance

- Cambios en infra-contabo (CA, emisión, entrega, validación; su plan) y en hefesto-portal (`verify-full`,
  `REGISTRY_SSLROOTCERT`, `ArranqueDeProduccion`; contrato en el plan de infra).
- Roles y migraciones (0020, 0021, 0022) y el rebase entre ramas (orquestador; ver «Dependencias»).
- mTLS (certificados de cliente), TLS para n8n → Postgres, rotación automática o aviso de vencimiento.
- `up`/despliegue real de la isla, `make apply`, merge. Push y PR borrador: solo el orquestador, en los puntos de
  control; el constructor nunca.
- Editar `init/control-init.sh`, la puerta, `bin/migrar` o el CI (el job `isla` es de `panel-reader`).

## Diferencias con el contrato de infra

- El cuerpo del plan de infra («Contrato con hefesto-registro») dice `pgtls` sin subred fija, `samenet` y otro
  pg_hba de 5 líneas; su `anexo-arquitecto.md` (tres correcciones del 1-dic) lo reemplaza por subredes fijas
  `10.210.2.112/28` (pgtls) y `10.210.2.96/28` (datos) y el pg_hba de 10 líneas. **Este plan sigue el anexo final**,
  que coincide con el encargo.
- La línea de HAProxy se toma literal del plan de infra: `server db db:5432 check inter 10s resolvers docker
  init-addr libc,none` con `resolvers docker` (`nameserver dns 127.0.0.11:53`, `hold valid 10s`).
- La «Aceptación» del plan de infra dice que `sslmode=disable` da `no pg_hba.conf entry … no encryption`; con el
  pg_hba del anexo hay una línea `reject` explícita, así que el mensaje real es `pg_hba.conf rejects connection …
  no encryption` (es lo que comprueba la Tarea 4).
- El certificado del arranque tiene SAN `IP:127.0.0.1` (el host de la prueba), no `172.31.251.1`: es de prueba,
  efímero y lo genera el test.

## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`),
  `~/bin/carga-segura`, `bats tests/isla/…`, `make test-isla*` o la suite del registro, e inspeccionar contenedores o
  procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`). Tampoco se leen el entorno, los `.env`,
  los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas es el CI remoto** (jobs `isla` y `pruebas` de `.github/workflows/ci.yml`; ajuste del 2-dic,
  sin docker en el Xeon). El constructor no lo reemplaza por nada local. Si algo de lo liviano no se puede correr o
  falta un dato: **`bloqueo.md`** con el error literal, sin rodeos, y se sigue con lo que no lo necesita.
- **El constructor no empuja, no abre PR, no corre `gh`** y no ejecuta los comandos `verificar.sh` marcados como del
  orquestador. Al llegar a un PUNTO DE CONTROL, se detiene.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ`, `CARGA_`, `git push` y `gh pr` en el diff, en los
  logs del constructor y en `verificacion.txt` (fuera de las entradas del orquestador). Cualquier aparición sin justificación en el plan rechaza la entrega.

PLAN_LISTO
