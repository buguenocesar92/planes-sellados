# hefesto-registro — panel-reader: login `portal_panel_reader` y vista `v_panel_tenants` para el panel de staff (0022)

- Crítica de zona sensible: Opus solo lectura, 1-dic, CAMBIOS aplicados (ver critica-opus.md).
- **Verificación ajustada 2-dic: evidencia remota (gh pr checks) por protocolo del coordinador.**
- Orden de integración (coordinador, 2-dic): **0020 → 0021 → 0022 (esta) → TLS**, cada una rebasada sobre la anterior.
  Esta rama se rebasa sobre la cabeza en verde de `feature/mora-calendario` en el PUNTO DE CONTROL 1 (no espera a que
  0020/0021 estén fusionadas). Agrega al CI el job `isla` (Tarea 1), del que depende también `registro-tls`.
- Rama: `feature/panel-reader` (desde `origin/main` @ `8b69ea3`; el repo no tiene `develop` en el remoto).
- Worktree: `/home/cesar/ai-worktrees/hefesto-registro-panel-reader`.
- Entidad: Hefesto (cuenta personal `buguenocesar92`). Nada de Graneros.
- Origen: decisión de César sobre R1 (auditoría 2026-12-01). La migración 0020 (`fix/auditoria-rls`, aún sin
  fusionar) deja las vistas `v_portal_*` filtradas por `app.tenant_uuid`; el panel de staff del portal
  (`tenantsParaPanel`) lista **todos** los tenants con `portal_reader` y pasaría a ver cero filas. César eligió un
  login nuevo de mínimo privilegio, `portal_panel_reader`, con su propia vista.
- Numeración: esta es la **0022** (`migraciones/0022_portal_panel_reader.sql`). 0021 es la de calendario de mora
  (`feature/mora-calendario`). 0022 **no depende** ni de 0020 ni de 0021 (ver Diagnóstico 6); por orden de
  integración (coordinador, 2-dic) el orquestador rebasa esta rama sobre la cabeza en verde de
  `feature/mora-calendario` en el PUNTO DE CONTROL 1, así que su CI prueba 0020 + 0021 + 0022 juntas.
- Contrapartes: plan de infra `~/ai-worktrees/infra-contabo-panel-reader/.superpowers/minimax/registro-panel-reader/plan.md`
  (secreto `pg_portal_panel_reader` → `REGISTRO_PORTAL_PANEL_READER_PASSWORD`) y el portal (dev-cc, conexión
  `registry_panel`).
- Stack (leído, no asumido): PostgreSQL 17.11 (`tests/correr.sh:13`, imagen por digest), migraciones SQL aplicadas por
  `bin/migrar` (una transacción por archivo), tests **bats** (`tests/*.bats` + `tests/helpers.bash`; isla en
  `tests/isla/`), `make lint` = shellcheck (+ sqlfluff si existe), `make test-isla` (estático, sin daemon),
  `make test-isla-arranque` (Docker real). CI: `.github/workflows/ci.yml:25` (`make lint`) y `:32`
  (`./tests/correr.sh`). Sin PHP/composer/package.json en este repo: no aplica PHPStan ni `tsc`.

## Diagnóstico (base `8b69ea3`)

1. **Qué lee hoy el panel.** `hefesto-portal` `origin/develop` @ `7d02937`:
   `app/Registry/PgRegistryReader.php:249-260` (`tenantsParaPanel`):
   `select tenant_uuid, client_id, subdomain, status, plan_code, created_at from v_portal_tenants order by created_at desc limit 500`.
   `app/Filament/Pages/TenantsDelRegistro.php:45-60`: usa `tenant_uuid` como clave de fila y muestra `client_id`,
   `subdomain`, `plan_code`, `status`, `created_at`. **No muestra RUT, correo, teléfono, razón social ni contacto**:
   no hay hallazgo de PII en el panel. Contrato cerrado con el dueño del portal: `v_panel_tenants` expone
   EXACTAMENTE `tenant_uuid, client_id, subdomain, status, plan_code, created_at`, en ese orden, sin filtro por tenant.
   - Origen de cada columna en las tablas base: `tenant_uuid` = `tenants.uuid` (**alias**), `plan_code` = `plans.code`
     (**alias**, por `tenants.plan_id`); `client_id`, `subdomain`, `status`, `created_at` existen tal cual en
     `tenants` (`migraciones/0011_endurecer_roles.sql:69-71` los lista). Son los mismos alias que ya usa
     `v_portal_tenants` (`migraciones/0001_esquema.sql:812-817`).
2. **Cómo crea el repo sus roles (choque parcial con el contrato pedido).** Los roles viven en DOS lugares:
   - Migraciones: `0001_esquema.sql:46-55` crea `n8n_writer`, `portal_reader`, `ops_reader` como `LOGIN` (sin clave);
     `0011:28-37` fija atributos; `0019_rol_sembrador.sql:45-78` es el patrón más completo (crea si falta, fija
     SIEMPRE atributos, `NOINHERIT`, `CONNECTION LIMIT`, `RESET ALL`, quita pertenencias, falla si es dueño de algo,
     revoca todo y concede lo justo). Ninguna migración fija contraseña.
   - `isla-control/init/control-init.sh:104-110`: en cada `up` crea los roles del registro que falten como `NOLOGIN`,
     fija `NOSUPERUSER NOCREATEDB NOCREATEROLE NOBYPASSRLS NOREPLICATION`, y `login_sql` (`:69-77`, llamado en
     `:113-115`) pone `LOGIN PASSWORD` desde el entorno o `NOLOGIN PASSWORD NULL` si la variable está vacía.
     `:141` concede `CONNECT` del registro. Las migraciones se aplican a mano DESPUÉS del init (README «Isla
     control»; `tests/isla/20_arranque.bats:150-170` prueba ese orden).
   Decisión coherente con el repo: **la migración crea el rol `NOLOGIN` si falta y NUNCA toca `LOGIN`/`NOLOGIN` ni
   la contraseña** (eso es del init, que corre en cada `up`); fija todo lo demás siempre, como 0019. Si la migración
   forzara `NOLOGIN` (contrato literal) desharía el `LOGIN` que init ya puso hasta el próximo `up`; si forzara
   `LOGIN` (patrón de 0001/0019) contradiría el «vacía = NOLOGIN» del init. Las pruebas de la suite (Postgres
   desechable, `trust` por socket) emulan a init con `ALTER ROLE portal_panel_reader LOGIN`.
3. **Atributos de los otros roles.** `NOINHERIT` solo lo tiene `registry_seeder` (0019:55); los de 0001 heredan
   (default). Para el rol nuevo: `NOSUPERUSER NOINHERIT NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS
   CONNECTION LIMIT 10` (portal_reader tiene 20, `0001:902`; el panel es de uso esporádico de staff; con Octane
   cada worker puede retener una conexión, por eso no 2). Configuración del rol, igual que `portal_reader`
   (`0001:900-901,909`): `default_transaction_read_only = on`, `statement_timeout = '5s'`, `search_path = registry`
   (el portal nombra las vistas sin esquema: `config/database.php:41` del portal).
4. **EXECUTE.** `0019:100-125` quitó a `PUBLIC` el `EXECUTE` de todas las funciones de `registry` y lo dio solo a
   los roles que en ese momento tenían `USAGE` del esquema; `0011:44` hace que las funciones nuevas de
   `registry_owner` nazcan sin `EXECUTE` para `PUBLIC`. Un rol que recibe `USAGE` en 0022 no hereda ningún `EXECUTE`
   de `registry`. `public` no tiene `USAGE` para `PUBLIC` (`0001:60`). Las funciones de `pg_catalog`
   (`set_config`, `current_setting`, …) quedan con `EXECUTE` de `PUBLIC`: son del sistema, imprescindibles para
   cualquier sesión y revocarlas rompería a `portal_reader`; no dan acceso a datos que el rol no pueda leer.
5. **Lo que el rol nuevo NO debe ver.** Ninguna tabla base ni `v_portal_*` ni `v_ops_tenants_host`. Como
   `v_portal_*` nunca se le conceden, `set_config('app.tenant_uuid', …)` no le sirve de nada: la lectura falla por
   permiso, haya o no 0020. A la inversa, `portal_reader` no recibe `SELECT` de `v_panel_tenants`.
6. **Dependencia con 0020 / 0021.** 0022 solo usa `tenants` y `plans` (de 0001) y roles existentes desde 0001: no
   depende de 0020 ni de 0021, y ningún test de este plan necesita 0020 (las pruebas «no lee `v_portal_*`» pasan
   antes y después de 0020). **Riesgo de orden:** `bin/migrar:170-190` se niega a aplicar una pendiente anterior a la
   última aplicada («orden decreciente: renumerarla»). Si 0022 se aplica en producción antes que 0021, la 0021
   quedaría bloqueada y habría que renumerarla. El orden de aplicación tiene que ser 0020 → 0021 → 0022 (o fusionar
   0021 antes de aplicar 0022).
7. **Tests existentes que cambian por diseño.** `tests/00_carga.bats:21-28` cuenta EXACTAMENTE 12 vistas en
   `registry`; con `v_panel_tenants` son 13. Se actualiza (Tarea 2). Si 0021 agrega vistas, el conteo choca en el
   rebase: lo resuelve el orquestador sumando ambas. `tests/94_roles_endurecidos.bats:27-29` y
   `tests/isla/20_arranque.bats:98-103` filtran por nombre de rol (`IN (…)`): no se rompen.
8. **TLS entre el portal y el registro (hallazgo pedido por el coordinador; afecta solo al carril aparte).**
   - El portal llega al registro así: puerto publicado `ISLA_BIND_IP:ISLA_PUERTO_POSTGRES` →
     `pgproxy` (`isla-control/docker-compose.prod.yml:219-230`, `ports`) → HAProxy en `mode tcp`
     (`isla-control/pgproxy/haproxy.cfg:16`, `bind :5432` en `:24`) → **socket unix** de Postgres
     (`haproxy.cfg:29`, `server db /var/run/postgresql/.s.PGSQL.5432`). Por eso en `pg_hba` el portal es `local`
     (`isla-control/db/pg_hba.conf:20-23`).
   - Sin TLS en ningún tramo: `haproxy.cfg:7-8` («Sin TLS a propósito»), y `db` arranca solo con
     `-c hba_file=…` (`docker-compose.prod.yml:69`), sin `ssl=on`, sin certificado ni clave montados (no hay ninguna
     mención a `ssl` en el compose).
   - PostgreSQL no negocia SSL por socket unix (al `SSLRequest` que llega por socket responde «N»), así que aunque se
     activara `ssl=on` en `db`, por el camino actual (proxy TCP → socket) el cliente recibe «sin SSL».
   - El portal en producción exige `verify-full`: `hefesto-portal` `app/Support/Seguridad/ArranqueDeProduccion.php:68-69`
     no arranca si `database.connections.registry.sslmode !== 'verify-full'`, y `config/database.php:46` lo pone por
     omisión en producción. **Conclusión: hoy `verify-full` NO puede funcionar contra este registro**, ni para
     `portal_reader` ni para el panel; el portal en producción o no arranca o no conecta. Es un problema previo y
     general (no de este carril).
   - **Decisión de César (1-dic): TLS de punta a punta, Postgres sirve TLS y `pg_hba` pasa a `hostssl` para
     `portal_reader` y `portal_panel_reader`.** Todo eso (compose de `db`, `pgproxy`, `pg_hba`, sus tests) va en el
     carril aparte **`registro-tls`** descrito al final de este plan. Este plan (Parte A) no toca `pg_hba` ni cierra
     tests de conexión publicada.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No.** Es un rol, una vista de seis columnas, unos `GRANT` y dos
validaciones de shell, todo siguiendo el molde existente (0019 para el rol, `login_sql` del init para la clave). No hay
variantes de comportamiento, jerarquías ni acoplamiento que un patrón resuelva; abstraer «roles» en una función SQL
obligaría a concederle `EXECUTE` a alguien, justo lo que se evita.

## Reglas para el constructor (valen para todas las tareas)

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. TDD estricto, con el rojo y el verde **en el CI
  remoto** (ver «Verificación remota y puntos de control»): primero el test **copiado tal cual** de este plan, en un
  commit que trae SOLO el test; el constructor se detiene en el punto de control; el orquestador empuja y registra el
  rojo; luego, en el tramo siguiente, lo mínimo, y el orquestador registra el verde.
- **En el Xeon no se corre la suite bats, `tests/correr.sh`, `make test`, `make test-isla`, `make test-isla-arranque`,
  `bats tests/isla/…`, docker, podman ni `~/bin/carga-segura`** (regla de César, 2-dic; `make test-isla` también es
  docker: `docker compose config`). Localmente solo lo liviano que nombra cada tarea: `make lint` (shellcheck),
  `bash -n`, `bats --count <archivo>` (solo cuenta los tests: comprueba que el archivo parsea, no ejecuta nada), `yq` y
  `grep` estructurales. No exportar ni fijar variables `CARGA_*`.
- **Nunca editar migraciones existentes** (`0001`–`0019`): `bin/migrar` guarda su checksum. Todo el SQL nuevo va en
  `migraciones/0022_portal_panel_reader.sql`. No crear `0020` ni `0021`.
- No tocar `.env`, `.githooks`, `.github/` (única excepción: agregar el job `isla` a `.github/workflows/ci.yml` en la
  Tarea 1, sin cambiar el job `pruebas`), `bin/migrar`, `tests/fixtures/`, `isla-control/db/pg_hba.conf`,
  `isla-control/pgproxy/`, ni la skill del arquitecto. `pg_hba` y TLS son del carril `registro-tls`.
- No editar este plan ni los tests de aceptación para hacerlos pasar. Si un test del plan falla por una razón que el
  plan no previó, diagnosticarlo y reportarlo, no «ajustarlo».
- Sin push, merge, rebase, cherry-pick ni cambio de rama. **El constructor no empuja ni abre PR**: lo hace el
  orquestador en los puntos de control. Commits locales por tarea con
  `git commit --only -- <rutas>`, mensajes en español con el estilo del repo (`<Área>: <qué y por qué>`, como
  `git log --oneline` muestra), **sin** `Co-Authored-By` ni ninguna atribución a IA. `.superpowers/` no se versiona.
- Nada de contraseñas reales en código, tests ni logs; los tests generan las suyas con `openssl rand -hex 24`. Ningún
  mensaje de error puede imprimir el valor de una clave (solo el nombre de la variable).

## Verificación remota y puntos de control (protocolo del coordinador, 2-dic)

La evidencia es el CI de GitHub hospedado (`.github/workflows/ci.yml`): el job `pruebas` (`make lint` + la suite
completa contra Postgres 17) y el job `isla` que agrega la Tarea 1 (`tests/isla/*`: estáticos y arranque real, en
`ubuntu-latest`, sin matriz y solo si el cambio toca la isla). Marcadores que el orquestador reemplaza y **re-sella**
en el PUNTO DE CONTROL 1, antes del primer `verificar.sh` remoto:
- `__PR__`: número del PR borrador.
- `__BASE__`: sha completo de la cabeza sobre la que rebasó la rama (la de `feature/mora-calendario` con su final en
  verde, o el `origin/main` que ya contiene 0020 y 0021). Lo usa el `git diff` de la verificación final.

Comandos literales (copiar tal cual; la compuerta indexa por tarea + comando literal):

- Rojo: `bash $S/verificar.sh panel-reader <N> --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'`
- Verde y final: `bash $S/verificar.sh panel-reader <N|final> 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`

El verde exige headRefOid = `HEAD` local y ningún check distinto de `pass`/`skipping`.

Reglas del orquestador en cada punto de control:
- Justo después del push, `gh pr checks` responde «no checks reported» y sale distinto de 0: **esperar a que aparezcan
  los checks** antes de correr `verificar.sh`. Ese mensaje no vale como rojo, ni un check pendiente: el rojo cuenta solo
  con checks registrados y terminados.
- Tras el rojo, abrir `gh run view <id> --log-failed` y confirmar que fallan los `panel:` y `carga: crea las…` (job
  `pruebas`) y los `init panel:`/`compose panel:` (job `isla`, paso de `make test-isla`), no otra cosa (sintaxis,
  `make lint`, imagen que no baja).
- Tras un verde fallido: extracto de `--log-failed` al constructor, tramo de corrección (commit nuevo, push nuevo, el
  mismo comando verde literal). Si `20_arranque.bats` falla por algo ajeno al panel (n8n que no arranca, imagen,
  red del runner), `bloqueo.md` y aviso al coordinador; no se toca el test.
- Push tras rebase: `git push --force-with-lease`.

Tramos (el constructor se relanza por tramos; cada tramo termina en un punto de control):

| Tramo | Constructor | Orquestador | Run de CI |
|---|---|---|---|
| A | Tarea 1 (job `isla`), un commit. Locales livianos. **PUNTO DE CONTROL 1: esperar al orquestador.** | Espera la final en verde de `mora-calendario`; rebasa esta rama sobre su cabeza; fija `__BASE__`; empuja; abre el PR borrador contra `main`; fija `__PR__`; re-sella; espera los checks y registra el verde de la Tarea 1 (línea base: los dos jobs en verde sobre la base, con el job `isla` corriendo de verdad porque el diff toca `ci.yml`). | 1 (verde, línea base) |
| B | Tests de las Tareas 2 (2.a + 2.b) y 3 (3.a), un commit de test por tarea, sin migración ni cambios de init/compose/ejemplo/helpers. Locales livianos. **PUNTO DE CONTROL 2: esperar al orquestador.** | Empuja; espera los checks; registra el rojo de las Tareas 2 y 3 (mismo literal). | 1 (rojo) |
| C | Implementación de las Tareas 2 (2.c) y 3 (3.b–3.e), el test de integración de la Tarea 4 y el README de la Tarea 5, un commit por tarea. Locales livianos. **PUNTO DE CONTROL 3: esperar al orquestador.** | Empuja; espera los checks; registra el verde de las Tareas 2–5 y la verificación final. | 1 (verde) |

Por qué la línea base aparte: el job `isla` es nuevo y el arranque real nunca corrió en un runner hospedado; si fallara
por el entorno, el rojo de la Tarea 3 no distinguiría eso de un rojo legítimo. Previstos: **3 runs** (más uno por
cada tramo de corrección). El job `isla` (con el arranque) solo corre en los runs cuyo diff contra `main` toca la isla,
`Makefile` o `ci.yml`.

## Tarea 1: job `isla` en el CI del registro (`tests/isla/*` en ubuntu hospedado)

Aprobado por el coordinador (2-dic). Hoy `ci.yml` no corre nada de `tests/isla/` (`Makefile` define `test-isla` y
`test-isla-arranque`, pero el CI solo llama `make lint` y `correr.sh`): sin este job, `gh pr checks` en verde no
probaría nada de lo que cambian las Tareas 3 y 4 ni el carril `registro-tls`.

Archivo: `.github/workflows/ci.yml`. Agregar **al final**, después del job `pruebas` y sin tocar una sola línea de él,
este job (tal cual, con la indentación del archivo: `isla:` al nivel de `pruebas:`):

```yaml
  isla:
    name: Isla control (tests/isla) en ubuntu hospedado
    runs-on: ubuntu-latest
    steps:
      - name: Clonar el registro
        uses: actions/checkout@v7
        with:
          fetch-depth: 0

      - name: ¿El cambio toca la isla?
        id: cambios
        # La base del PR llega por entorno, nunca interpolada en el script.
        env:
          EVENTO: ${{ github.event_name }}
          BASE_REF: ${{ github.base_ref }}
        run: |
          if [ "$EVENTO" != "pull_request" ]; then
            echo "isla=true" >> "$GITHUB_OUTPUT"
          elif git diff --name-only "origin/$BASE_REF...HEAD" | grep -qE '^(isla-control/|tests/isla/|Makefile$|\.github/workflows/ci\.yml$)'; then
            echo "isla=true" >> "$GITHUB_OUTPUT"
          else
            echo "isla=false" >> "$GITHUB_OUTPUT"
            echo "El cambio no toca la isla: se omiten tests/isla."
          fi

      - name: Instalar bats, shellcheck, jq y PyYAML
        if: steps.cambios.outputs.isla == 'true'
        run: |
          sudo apt-get update
          sudo apt-get install -y --no-install-recommends bats shellcheck jq python3-yaml

      - name: Pruebas estáticas del compose (make test-isla)
        if: steps.cambios.outputs.isla == 'true'
        run: make test-isla

      - name: Pruebas estáticas del workflow de despliegue
        if: steps.cambios.outputs.isla == 'true'
        run: bats tests/isla/30_workflow_desplegar.bats

      - name: Arranque real y efímero de la isla (make test-isla-arranque)
        # Docker del runner; subredes de prueba 10.231.74.x/28; teardown_file borra todo pase lo que pase.
        if: steps.cambios.outputs.isla == 'true'
        run: make test-isla-arranque
```

Notas: el filtro de rutas va por paso y no por `on.paths` porque `on.paths` filtraría también el job `pruebas`. Un run
que no toca la isla gasta solo el checkout y queda `pass`. Los tests de `10_compose.bats` que comparan con
`hefesto-bundle` o `hefesto-portal-integ` hacen `skip` en el CI (esos repos no están al lado): es lo esperado.

### Comandos de verificación (Tarea 1)

**Tramo A — el constructor**, local y liviano (después del commit, `HEAD~1` es la base):

```
bash $S/verificar.sh panel-reader 1 'yq ".jobs.isla" .github/workflows/ci.yml | grep -q "make test-isla-arranque"'
bash $S/verificar.sh panel-reader 1 'yq ".jobs.pruebas" .github/workflows/ci.yml | grep -q "tests/correr.sh"'
bash $S/verificar.sh panel-reader 1 '! git diff HEAD~1 -- .github/workflows/ci.yml | grep -qE "^-([^-]|$)"'
bash $S/verificar.sh panel-reader 1 'git diff --quiet HEAD~1 -- . ":!.github/workflows/ci.yml"'
```

Commit:
```
git commit --only -- .github/workflows/ci.yml \
  -m "CI: job isla corre tests/isla (estáticos y arranque real) en ubuntu hospedado" \
  -m "Hasta ahora el CI no ejecutaba nada de tests/isla, así que un PR que cambia la isla quedaba en verde sin probarla. El job solo trabaja si el cambio toca isla-control, tests/isla, el Makefile o este workflow."
```

Luego **PUNTO DE CONTROL 1: esperar al orquestador.**

**Orquestador — verde (línea base)**, tras el push:

```
bash $S/verificar.sh panel-reader 1 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Criterio: los dos jobs en `pass`, y en el log del job `isla` los tres pasos ejecutados (no omitidos).

## Tarea 2: migración 0022 — rol `portal_panel_reader` y vista `v_panel_tenants`

Archivos:
- `tests/99_rol_panel.bats` (nuevo, copiado tal cual).
- `tests/00_carga.bats` (líneas 21 y 27: el conteo de vistas pasa de 12 a 13; ver 2.b).
- `migraciones/0022_portal_panel_reader.sql` (nuevo).

### 2.a Test de aceptación (nuevo `tests/99_rol_panel.bats`, copiar tal cual)

Modelo: `tests/06_rol_sembrador.bats` (atributos, privilegios, «NO puede») y `tests/94_roles_endurecidos.bats:12-22`
(rol «contaminado» antes de migrar).

```bash
#!/usr/bin/env bats
# Migración 0022: portal_panel_reader, login de mínimo privilegio para el panel de staff del portal
# (TenantsDelRegistro → tenantsParaPanel). Lee SOLO v_panel_tenants (seis columnas, sin datos personales, todos los
# tenants). No lee tablas base ni v_portal_*; portal_reader no lee v_panel_tenants. LOGIN/NOLOGIN y la contraseña
# son de isla-control/init (la migración crea el rol NOLOGIN si falta y no toca ni el login ni la clave).

load helpers

ROL=portal_panel_reader
COLUMNAS_PANEL="tenant_uuid,client_id,subdomain,status,plan_code,created_at"

# como_panel <sentencia>: sesión propia de portal_panel_reader (setup_file lo dejó LOGIN, como haría init).
como_panel() { sql_como "$ROL" "$1"; }

setup_file() {
  load helpers
  # Rol nuevo de verdad: sin la base (que guarda sus permisos) el rol se puede borrar, y 0022 lo crea desde cero.
  docker exec "$CONTENEDOR" psql -X -q -v ON_ERROR_STOP=1 -U postgres -d postgres \
    -c "DROP DATABASE IF EXISTS $BD WITH (FORCE)" -c "DROP ROLE IF EXISTS portal_panel_reader" >/dev/null
  reiniciar_bd
  # Estado justo después de migrar (antes de emular a init): login y clave.
  sql "SELECT rolcanlogin::text || ':' || (rolpassword IS NULL)::text FROM pg_authid WHERE rolname = 'portal_panel_reader'" \
    >"$BATS_FILE_TMPDIR/recien_creado"
  sembrar_planes
  sql_dueno "UPDATE plans SET is_active = true WHERE code = 'basico';" >/dev/null
  crear_tenant panel001 panel-uno >/dev/null
  crear_tenant panel002 panel-dos >/dev/null
  # Lo que hace init cuando REGISTRO_PORTAL_PANEL_READER_PASSWORD no está vacía (aquí el socket es trust: sin clave).
  sql "ALTER ROLE portal_panel_reader LOGIN" >/dev/null
}

@test "panel: 0022 crea el rol NOLOGIN y sin contraseña (el login y la clave los pone init)" {
  [ "$(cat "$BATS_FILE_TMPDIR/recien_creado")" = "false:true" ]
}

@test "panel: atributos explícitos, límite de conexiones, sin pertenencias, configuración exacta y sin objetos propios" {
  run sql "SELECT rolsuper, rolinherit, rolcreaterole, rolcreatedb, rolreplication, rolbypassrls, rolconnlimit
           FROM pg_roles WHERE rolname = '$ROL'"
  [ "$output" = "f|f|f|f|f|f|10" ]
  run sql "SELECT count(*) FROM pg_auth_members m WHERE m.member = '$ROL'::regrole OR m.roleid = '$ROL'::regrole"
  [ "$output" -eq 0 ]
  run sql "SELECT string_agg(c, ',' ORDER BY c) FROM pg_db_role_setting s, unnest(s.setconfig) c
           WHERE s.setrole = '$ROL'::regrole"
  [ "$output" = "default_transaction_read_only=on,search_path=registry,statement_timeout=5s" ]
  run sql "SELECT count(*) FROM pg_db_role_setting WHERE setrole = '$ROL'::regrole AND setdatabase <> 0"
  [ "$output" -eq 0 ]
  run sql "SELECT (SELECT count(*) FROM pg_class WHERE relowner = '$ROL'::regrole)
                + (SELECT count(*) FROM pg_proc WHERE proowner = '$ROL'::regrole)
                + (SELECT count(*) FROM pg_namespace WHERE nspowner = '$ROL'::regrole)
                + (SELECT count(*) FROM pg_type WHERE typowner = '$ROL'::regrole)"
  [ "$output" -eq 0 ]
}

@test "panel: v_panel_tenants tiene EXACTAMENTE las seis columnas del contrato, en orden, es del dueño y security_barrier" {
  run sql "SELECT string_agg(attname, ',' ORDER BY attnum) FROM pg_attribute
           WHERE attrelid = 'registry.v_panel_tenants'::regclass AND attnum > 0 AND NOT attisdropped"
  pasa
  [ "$output" = "$COLUMNAS_PANEL" ]
  run sql "SELECT string_agg(column_name, ',' ORDER BY ordinal_position) FROM information_schema.columns
           WHERE table_schema = 'registry' AND table_name = 'v_panel_tenants'"
  [ "$output" = "$COLUMNAS_PANEL" ]
  run sql "SELECT pg_get_userbyid(relowner) || ':' || coalesce('security_barrier=true' = ANY (reloptions), false)::text
           FROM pg_class WHERE oid = 'registry.v_panel_tenants'::regclass"
  [ "$output" = "registry_owner:true" ]
}

@test "panel: lee todos los tenants por v_panel_tenants, sin contexto (es la vista del operador)" {
  run como_panel "SELECT string_agg(client_id || ':' || subdomain || ':' || plan_code, ',' ORDER BY client_id) FROM v_panel_tenants"
  pasa
  [ "$output" = "panel001:panel-uno:basico,panel002:panel-dos:basico" ]
  run como_panel "SELECT count(*) FROM v_panel_tenants WHERE tenant_uuid IS NULL OR status IS NULL OR created_at IS NULL"
  pasa
  [ "$output" -eq 0 ]
  run como_panel "SELECT count(*) FROM v_panel_tenants"
  [ "$output" -eq "$(sql "SELECT count(*) FROM registry.tenants")" ]
  # La consulta del portal (PgRegistryReader::tenantsParaPanel) tal cual, contra la vista nueva.
  run como_panel "select tenant_uuid, client_id, subdomain, status, plan_code, created_at from v_panel_tenants order by created_at desc limit 500"
  pasa
}

@test "panel: SOLO SELECT de v_panel_tenants; ninguna otra tabla, vista ni columna en registry ni public" {
  run sql "SELECT string_agg(n.nspname || '.' || c.relname, ',' ORDER BY c.relname) FROM pg_class c
           JOIN pg_namespace n ON n.oid = c.relnamespace
           WHERE n.nspname IN ('registry', 'public') AND c.relkind IN ('r', 'v', 'm', 'p', 'f')
             AND has_any_column_privilege('$ROL', c.oid, 'SELECT, INSERT, UPDATE, REFERENCES')"
  [ "$output" = "registry.v_panel_tenants" ]
  run sql "SELECT has_table_privilege('$ROL', 'registry.v_panel_tenants', 'SELECT') || ':' ||
                  has_table_privilege('$ROL', 'registry.v_panel_tenants', 'INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER')"
  [ "$output" = "true:false" ]
  run sql "SELECT count(*) FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
           WHERE c.relkind = 'S' AND n.nspname IN ('registry', 'public')
             AND (has_sequence_privilege('$ROL', c.oid, 'USAGE') OR has_sequence_privilege('$ROL', c.oid, 'SELECT')
                  OR has_sequence_privilege('$ROL', c.oid, 'UPDATE'))"
  [ "$output" -eq 0 ]
}

@test "panel: sin CREATE en ningún esquema, sin TEMP, solo CONNECT de la base y USAGE de registry" {
  run sql "SELECT has_schema_privilege('$ROL', 'public', 'CREATE')::text
           || has_schema_privilege('$ROL', 'public', 'USAGE')::text
           || has_schema_privilege('$ROL', 'registry', 'CREATE')::text
           || has_database_privilege('$ROL', current_database(), 'TEMP')::text
           || has_database_privilege('$ROL', current_database(), 'CREATE')::text"
  [ "$output" = "falsefalsefalsefalsefalse" ]
  run sql "SELECT has_schema_privilege('$ROL', 'registry', 'USAGE')::text
           || has_database_privilege('$ROL', current_database(), 'CONNECT')::text"
  [ "$output" = "truetrue" ]
  run sql "SELECT count(*) FROM pg_namespace n
           WHERE n.nspname NOT IN ('pg_catalog', 'information_schema') AND n.nspname NOT LIKE 'pg_toast%'
             AND n.nspname NOT LIKE 'pg_temp%' AND has_schema_privilege('$ROL', n.oid, 'CREATE')"
  [ "$output" -eq 0 ]
}

@test "panel: no ejecuta funciones del registro ni de public, y no le quedan permisos por defecto" {
  run sql "SELECT string_agg(p.oid::regprocedure::text, ', ') FROM pg_proc p JOIN pg_namespace n ON n.oid = p.pronamespace
           WHERE n.nspname IN ('registry', 'public') AND has_function_privilege('$ROL', p.oid, 'EXECUTE')"
  [ -z "$output" ] || { echo "EXECUTE sobrante: $output" >&2; return 1; }
  run sql "SELECT count(*) FROM pg_default_acl d, aclexplode(d.defaclacl) a WHERE a.grantee = '$ROL'::regrole"
  [ "$output" -eq 0 ]
}

@test "panel: NO lee tablas base, v_portal_* ni la vista de ops; NO escribe, NO crea, NO cambia de rol" {
  local sentencia
  for sentencia in \
    "SELECT count(*) FROM tenants" \
    "SELECT rut FROM tenants" \
    "SELECT contact_email FROM tenants" \
    "SELECT count(*) FROM plans" \
    "SELECT count(*) FROM payments" \
    "SELECT count(*) FROM prospects" \
    "SELECT count(*) FROM audit_log" \
    "SELECT count(*) FROM v_portal_tenants" \
    "SELECT count(*) FROM v_portal_subscriptions" \
    "SELECT count(*) FROM v_portal_payments" \
    "SELECT count(*) FROM v_portal_brand" \
    "SELECT count(*) FROM v_portal_prospects" \
    "SELECT count(*) FROM v_portal_one_time_charges" \
    "SELECT count(*) FROM v_portal_prospect_payments" \
    "SELECT count(*) FROM v_portal_catalog_plans" \
    "SELECT count(*) FROM v_ops_tenants_host" \
    "SELECT count(*) FROM public.schema_migrations" \
    "BEGIN READ WRITE; UPDATE v_panel_tenants SET status = 'cancelled'; COMMIT;" \
    "BEGIN READ WRITE; DELETE FROM v_panel_tenants; COMMIT;" \
    "BEGIN READ WRITE; UPDATE tenants SET status = 'cancelled'; COMMIT;" \
    "BEGIN READ WRITE; CREATE TABLE registry.p_x (i int); COMMIT;" \
    "BEGIN READ WRITE; CREATE TABLE public.p_x (i int); COMMIT;" \
    "BEGIN READ WRITE; CREATE TEMP TABLE p_x (i int); COMMIT;" \
    "BEGIN READ WRITE; CREATE FUNCTION registry.p_f() RETURNS int LANGUAGE sql AS 'SELECT 1'; COMMIT;" \
    "SELECT registry.is_registry_admin()" \
    "SET ROLE portal_reader" \
    "SET ROLE registry_owner" \
    "SET SESSION AUTHORIZATION postgres"; do
    run como_panel "$sentencia"
    [ "$status" -ne 0 ] || { echo "portal_panel_reader pudo: $sentencia" >&2; return 1; }
    [[ "$output" == *"permission denied"* || "$output" == *"must be"* || "$output" == *"not permitted"* ]] ||
      { echo "falló por otra razón ($sentencia): $output" >&2; return 1; }
  done
}

@test "panel: fijar app.tenant_uuid no le abre las vistas por tenant (falla por permiso, no por filtro)" {
  local u
  u="$(sql "SELECT uuid FROM registry.tenants WHERE client_id = 'panel001'")"
  for v in v_portal_tenants v_portal_subscriptions v_portal_provisioning v_portal_payments v_portal_addons v_portal_brand; do
    run psql_como "$ROL" <<SQL
BEGIN;
SELECT set_config('app.tenant_uuid', '$u', true);
SELECT count(*) FROM $v;
COMMIT;
SQL
    [ "$status" -ne 0 ] || { echo "con contexto leyó $v: $output" >&2; return 1; }
    [[ "$output" == *"permission denied for view $v"* ]] || { echo "$v falló distinto: $output" >&2; return 1; }
  done
}

@test "panel: la sesión es de solo lectura, con statement_timeout y search_path del registro" {
  run como_panel "SHOW default_transaction_read_only"
  [ "$output" = "on" ]
  run como_panel "SHOW statement_timeout"
  [ "$output" = "5s" ]
  run como_panel "SHOW search_path"
  [ "$output" = "registry" ]
}

@test "panel: portal_reader, n8n_writer y ops_reader NO leen v_panel_tenants; el GRANT es solo para portal_panel_reader" {
  for rol in portal_reader n8n_writer ops_reader; do
    run sql_como "$rol" "SELECT count(*) FROM v_panel_tenants"
    falla_con "permission denied for view v_panel_tenants" || { echo "$rol leyó v_panel_tenants" >&2; return 1; }
  done
  run sql "SELECT string_agg(DISTINCT grantee, ',' ORDER BY grantee) FROM information_schema.role_table_grants
           WHERE table_schema = 'registry' AND table_name = 'v_panel_tenants' AND grantee <> 'registry_owner'"
  [ "$output" = "$ROL" ]
  run sql "SELECT string_agg(privilege_type, ',') FROM information_schema.role_table_grants
           WHERE table_schema = 'registry' AND table_name = 'v_panel_tenants' AND grantee = '$ROL'"
  [ "$output" = "SELECT" ]
}

@test "panel: si el rol ya existía contaminado (como lo deja un init viejo o una mano), 0022 lo normaliza sin tocar su LOGIN" {
  docker exec "$CONTENEDOR" psql -X -q -v ON_ERROR_STOP=1 -U postgres -d postgres \
    -c "DROP DATABASE IF EXISTS $BD WITH (FORCE)" >/dev/null
  sql "ALTER ROLE portal_panel_reader LOGIN INHERIT CREATEDB CREATEROLE BYPASSRLS REPLICATION CONNECTION LIMIT -1;
       GRANT ops_reader TO portal_panel_reader;
       ALTER ROLE portal_panel_reader SET work_mem = '64MB';
       ALTER ROLE portal_panel_reader SET statement_timeout = 0" >/dev/null
  reiniciar_bd
  run sql "SELECT rolcanlogin, rolsuper, rolinherit, rolcreaterole, rolcreatedb, rolreplication, rolbypassrls, rolconnlimit
           FROM pg_roles WHERE rolname = '$ROL'"
  [ "$output" = "t|f|f|f|f|f|f|10" ]
  run sql "SELECT count(*) FROM pg_auth_members WHERE member = '$ROL'::regrole"
  [ "$output" -eq 0 ]
  run sql "SELECT string_agg(c, ',' ORDER BY c) FROM pg_db_role_setting s, unnest(s.setconfig) c
           WHERE s.setrole = '$ROL'::regrole"
  [ "$output" = "default_transaction_read_only=on,search_path=registry,statement_timeout=5s" ]
  run sql "SELECT has_table_privilege('$ROL', 'registry.v_ops_tenants_host', 'SELECT')::text
           || has_table_privilege('$ROL', 'registry.tenants', 'SELECT')::text"
  [ "$output" = "falsefalse" ]
}

@test "panel: 0022 queda aplicada y el runner es idempotente" {
  run "$RAIZ/bin/migrar" estado
  pasa
  [[ "$output" == *"aplicada   0022_portal_panel_reader"* ]]
  run "$RAIZ/bin/migrar" aplicar
  pasa
  [[ "$output" == *"0 migración(es) aplicada(s)"* ]]
}
```

### 2.b `tests/00_carga.bats` (líneas 21 y 27)

- Línea 21: el título pasa a
  `@test "carga: crea las 23 tablas (22 + audit_chain_head de 0008) y las 13 vistas (8 del borrador + 3 de 0002 + 1 de 0004 + 1 de 0022) en el esquema registry" {`
- Línea 27: `[ "$output" -eq 12 ]` pasa a `[ "$output" -eq 13 ]`.
  (La línea 24, `-eq 23` de tablas, no cambia: 0022 no crea tablas.)

### 2.c Migración (nuevo `migraciones/0022_portal_panel_reader.sql`)

Requisitos exactos:
- Cabecera de comentario en español al estilo de `0019` (líneas 1-42): origen (decisión de César sobre R1, auditoría
  2026-12-01; 0020 filtra `v_portal_*` por tenant y el panel de staff que lista todos los tenants se queda sin filas);
  qué crea; por qué una vista propia y no `v_portal_tenants`/tablas base (mínimo privilegio: seis columnas, sin RUT,
  contacto, razón social, `referral_code` ni `is_internal`); que **LOGIN/NOLOGIN y la contraseña son de
  `isla-control/init`** (`REGISTRO_PORTAL_PANEL_READER_PASSWORD`; vacía = NOLOGIN) y la migración no los toca; que
  `set_config` de `pg_catalog` queda con `EXECUTE` (del sistema) pero no sirve sin `SELECT` de `v_portal_*`; que no
  depende de 0020/0021 pero se aplica después de ellas (`bin/migrar` no acepta pendientes anteriores a la última
  aplicada); nota para el portal (sección «Nota para el portal» de este plan, resumida).
- Este SQL, en este orden (el constructor puede ajustar comentarios, no la lógica):

```sql
DO $$
DECLARE
  m record;
BEGIN
  IF NOT EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'portal_panel_reader') THEN
    CREATE ROLE portal_panel_reader NOLOGIN;
  END IF;
  -- Sin LOGIN/NOLOGIN ni PASSWORD: los fija isla-control/init en cada `up` desde el entorno.
  ALTER ROLE portal_panel_reader NOSUPERUSER NOINHERIT NOCREATEDB NOCREATEROLE NOREPLICATION NOBYPASSRLS
    CONNECTION LIMIT 10;
  ALTER ROLE portal_panel_reader RESET ALL;
  FOR m IN
    SELECT d.datname FROM pg_db_role_setting s JOIN pg_database d ON d.oid = s.setdatabase
    WHERE s.setrole = 'portal_panel_reader'::regrole
  LOOP
    EXECUTE format('ALTER ROLE portal_panel_reader IN DATABASE %I RESET ALL', m.datname);
  END LOOP;
  FOR m IN
    SELECT r.rolname AS rol, g.rolname AS otorgante
    FROM pg_auth_members am
    JOIN pg_roles r ON r.oid = am.roleid
    JOIN pg_roles g ON g.oid = am.grantor
    WHERE am.member = 'portal_panel_reader'::regrole
  LOOP
    EXECUTE format('REVOKE %I FROM portal_panel_reader GRANTED BY %I CASCADE', m.rol, m.otorgante);
  END LOOP;
  IF EXISTS (SELECT 1 FROM pg_class WHERE relowner = 'portal_panel_reader'::regrole)
     OR EXISTS (SELECT 1 FROM pg_proc WHERE proowner = 'portal_panel_reader'::regrole)
     OR EXISTS (SELECT 1 FROM pg_namespace WHERE nspowner = 'portal_panel_reader'::regrole)
     OR EXISTS (SELECT 1 FROM pg_type WHERE typowner = 'portal_panel_reader'::regrole) THEN
    RAISE EXCEPTION '0022: portal_panel_reader es dueño de objetos en esta base; revisar y reasignarlos a mano antes de migrar';
  END IF;
  EXECUTE format('REVOKE ALL ON DATABASE %I FROM portal_panel_reader', current_database());
  EXECUTE format('GRANT CONNECT ON DATABASE %I TO portal_panel_reader', current_database());
END $$;

ALTER ROLE portal_panel_reader SET default_transaction_read_only = on;
ALTER ROLE portal_panel_reader SET statement_timeout = '5s';
ALTER ROLE portal_panel_reader SET search_path = registry;

ALTER DEFAULT PRIVILEGES FOR ROLE registry_owner REVOKE ALL ON TABLES FROM portal_panel_reader;
ALTER DEFAULT PRIVILEGES FOR ROLE registry_owner REVOKE ALL ON SEQUENCES FROM portal_panel_reader;
ALTER DEFAULT PRIVILEGES FOR ROLE registry_owner REVOKE ALL ON FUNCTIONS FROM portal_panel_reader;
ALTER DEFAULT PRIVILEGES FOR ROLE registry_owner REVOKE ALL ON TYPES FROM portal_panel_reader;
ALTER DEFAULT PRIVILEGES FOR ROLE registry_owner REVOKE ALL ON SCHEMAS FROM portal_panel_reader;

REVOKE ALL ON ALL TABLES IN SCHEMA registry, public FROM portal_panel_reader;
REVOKE ALL ON ALL SEQUENCES IN SCHEMA registry, public FROM portal_panel_reader;
REVOKE ALL ON ALL FUNCTIONS IN SCHEMA registry, public FROM portal_panel_reader;
REVOKE ALL ON SCHEMA registry, public FROM portal_panel_reader;

SET ROLE registry_owner;
SET search_path = registry;

-- Panel de staff del portal (tras la VPN): todos los tenants, sin contexto, solo lo que muestra TenantsDelRegistro.
CREATE VIEW v_panel_tenants WITH (security_barrier = true) AS
SELECT t.uuid AS tenant_uuid, t.client_id, t.subdomain, t.status, p.code AS plan_code, t.created_at
FROM tenants t
JOIN plans p ON p.id = t.plan_id;

RESET ROLE;

GRANT USAGE ON SCHEMA registry TO portal_panel_reader;
GRANT SELECT ON registry.v_panel_tenants TO portal_panel_reader;
```

Notas:
- `CREATE VIEW` (no `CREATE OR REPLACE`): si ya existiera, la migración debe fallar, no pisar.
- No crear funciones, políticas, ni tocar `v_portal_*`, `v_ops_tenants_host`, `portal_reader` ni otros roles.
- No dar `GRANT` a `PUBLIC` ni a otros roles; no `GRANT … WITH GRANT OPTION`.

### Comandos de verificación (Tarea 2)

**Tramo B — el constructor** escribe 2.a y 2.b (sin migración) y corre solo lo liviano:

```
bash $S/verificar.sh panel-reader 2 'bats --count tests/99_rol_panel.bats'
bash $S/verificar.sh panel-reader 2 'make lint'
```

(`bats --count` debe imprimir `13`.) Commit SOLO del test:
```
git commit --only -- tests/99_rol_panel.bats tests/00_carga.bats \
  -m "Registro: tests del login portal_panel_reader y su vista (rojo de 0022)"
```

**Orquestador — rojo** (run del PUNTO DE CONTROL 2, compartido con la Tarea 3):

```
bash $S/verificar.sh panel-reader 2 --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'
```

Rojo esperado en el log del job `pruebas`: fallan todos los `panel:` (el rol y la vista no existen) y `carga: crea las
23 tablas … 13 vistas` (hay 12).

**Tramo C — el constructor** crea la migración (2.c) y corre solo lo liviano:

```
bash $S/verificar.sh panel-reader 2 'make lint'
bash $S/verificar.sh panel-reader 2 '! grep -vE "^[[:space:]]*--" migraciones/0022_portal_panel_reader.sql | grep -niE "grant [^;]* to public|with grant option"'
```

Commit de la implementación:
```
git commit --only -- migraciones/0022_portal_panel_reader.sql \
  -m "Registro: login portal_panel_reader con su vista v_panel_tenants para el panel de staff (0022)" \
  -m "Con 0020 las vistas v_portal_* filtran por tenant y el panel que lista todos los tenants se queda sin filas. El panel lee ahora con un login propio de mínimo privilegio: solo SELECT de una vista de seis columnas sin datos personales, sin tablas base ni v_portal_*, sin TEMP, CREATE ni EXECUTE. LOGIN y clave los pone isla-control/init."
```

**Orquestador — verde** (run del PUNTO DE CONTROL 3):

```
bash $S/verificar.sh panel-reader 2 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Criterio (sin cambios): los 14 tests (13 `panel:` + 1 `carga:`) en `ok` y la suite completa sin `not ok` en el job
`pruebas`; `make lint` en 0.

## Tarea 3: init, compose y ejemplo de entorno — clave opcional de `portal_panel_reader`

Nada de esto depende de TLS (carril `registro-tls`): la clave la fija init por el socket con `peer`, igual que las demás.

Archivos:
- `tests/isla/10_compose.bats` (agregar al FINAL los tests de 3.a, tal cual).
- `tests/isla/helpers.bash` (3.b).
- `isla-control/init/control-init.sh` (3.c).
- `isla-control/docker-compose.prod.yml` (3.d).
- `isla-control/produccion.env.example` (3.e).

### 3.a Tests de aceptación (agregar al final de `tests/isla/10_compose.bats`, tal cual)

Modelo: `tests/isla/10_compose.bats:239-245` (init estático) y la skill `bash-bats` (comandos externos simulados).
El init corre de verdad (bash), con un `psql` falso que guarda la SQL que recibe: sin Postgres ni daemon de Docker.

```bash
# init_simulado <archivo-sql> [VAR=valor…]: corre control-init.sh con un psql FALSO que anota cada llamada en
# <archivo-sql>.llamadas y guarda en <archivo-sql> la SQL que recibe por stdin (sale 0). Claves de esta corrida.
init_simulado() {
  local sql="$1"; shift
  local falso="$BATS_TEST_TMPDIR/bin"
  mkdir -p "$falso"
  printf '#!/usr/bin/env bash\necho "$*" >>"%s.llamadas"\ncat >>"%s"\n' "$sql" "$sql" >"$falso/psql"
  chmod +x "$falso/psql"
  : >"$sql"
  : >"$sql.llamadas"
  env -i PATH="$falso:/usr/bin:/bin" PGHOST=/nada \
    DB_ROOT_PASSWORD="$(openssl rand -hex 24)" N8N_DB_PASSWORD="$(openssl rand -hex 24)" \
    REGISTRO_N8N_WRITER_PASSWORD="$(openssl rand -hex 24)" "$@" \
    bash "$ISLA_DIR/init/control-init.sh" </dev/null 2>&1
}

@test "init panel: con REGISTRO_PORTAL_PANEL_READER_PASSWORD, portal_panel_reader queda LOGIN con la clave leída del entorno" {
  local clave sql="$BATS_TEST_TMPDIR/init.sql"
  clave="$(openssl rand -hex 24)"
  run init_simulado "$sql" "REGISTRO_PORTAL_PANEL_READER_PASSWORD=$clave" "REGISTRO_PORTAL_READER_PASSWORD=$(openssl rand -hex 24)"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qxF '\getenv clave REGISTRO_PORTAL_PANEL_READER_PASSWORD' "$sql"
  grep -qxF "ALTER ROLE portal_panel_reader LOGIN PASSWORD :'clave';" "$sql"
  # Se crea si falta y recibe los mismos atributos y CONNECT que los demás roles del registro.
  [ "$(grep -c "ARRAY\['n8n_writer', 'portal_reader', 'ops_reader', 'registry_admin', 'portal_panel_reader'\]" "$sql")" -eq 2 ]
  grep -qxF 'GRANT CONNECT ON DATABASE :"registro_db" TO n8n_writer, portal_reader, ops_reader, registry_admin, portal_panel_reader;' "$sql"
  # La clave nunca viaja en la SQL, en argv de psql ni en la salida.
  # (`! cmd` en medio de un test bats no falla: se usa run + status.)
  run grep -qF "$clave" "$sql" "$sql.llamadas"
  [ "$status" -eq 1 ]
  [[ "$output" != *"$clave"* ]]
}

@test "init panel: vacía o ausente = portal_panel_reader NOLOGIN y sin contraseña (el panel lista vacío, la isla arranca)" {
  local sql="$BATS_TEST_TMPDIR/init.sql"
  run init_simulado "$sql" "REGISTRO_PORTAL_PANEL_READER_PASSWORD="
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qxF 'ALTER ROLE portal_panel_reader NOLOGIN PASSWORD NULL;' "$sql"
  run grep -qF 'getenv clave REGISTRO_PORTAL_PANEL_READER_PASSWORD' "$sql"
  [ "$status" -eq 1 ]
  run init_simulado "$sql"
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  grep -qxF 'ALTER ROLE portal_panel_reader NOLOGIN PASSWORD NULL;' "$sql"
}

@test "init panel: la clave del panel no puede repetir la de portal_reader; falla ANTES de llamar a psql y sin mostrarla" {
  local clave sql="$BATS_TEST_TMPDIR/init.sql"
  clave="$(openssl rand -hex 24)"
  run init_simulado "$sql" "REGISTRO_PORTAL_PANEL_READER_PASSWORD=$clave" "REGISTRO_PORTAL_READER_PASSWORD=$clave"
  [ "$status" -ne 0 ]
  [[ "$output" == *"REGISTRO_PORTAL_PANEL_READER_PASSWORD no puede repetir la clave de REGISTRO_PORTAL_READER_PASSWORD"* ]]
  [[ "$output" != *"$clave"* ]]
  [ ! -s "$sql.llamadas" ]
  [ ! -s "$sql" ]
}

@test "init panel: la clave de pruebas del portal (portal_panel_reader_dev) no pasa, con su propio mensaje" {
  local sql="$BATS_TEST_TMPDIR/init.sql"
  run init_simulado "$sql" "REGISTRO_PORTAL_PANEL_READER_PASSWORD=portal_panel_reader_dev"
  [ "$status" -ne 0 ]
  [[ "$output" == *"REGISTRO_PORTAL_PANEL_READER_PASSWORD es la clave de pruebas del portal"* ]]
  [ ! -s "$sql.llamadas" ]
}

@test "init panel: una clave del panel corta falla con la regla de largo; portal_panel_reader es un nombre reservado" {
  local sql="$BATS_TEST_TMPDIR/init.sql"
  run init_simulado "$sql" "REGISTRO_PORTAL_PANEL_READER_PASSWORD=corta"
  [ "$status" -ne 0 ]
  [[ "$output" == *"REGISTRO_PORTAL_PANEL_READER_PASSWORD tiene que tener 24+"* ]]
  [ ! -s "$sql.llamadas" ]
  run init_simulado "$sql" "N8N_DB_USUARIO=portal_panel_reader"
  [ "$status" -ne 0 ]
  [[ "$output" == *"N8N_DB_USUARIO no puede ser un rol del registro"* ]]
  run init_simulado "$sql" "REGISTRO_ADMIN_LOGIN=portal_panel_reader" "REGISTRO_ADMIN_PASSWORD=$(openssl rand -hex 24)"
  [ "$status" -ne 0 ]
  [[ "$output" == *"REGISTRO_ADMIN_LOGIN tiene que ser un login humano propio"* ]]
}

@test "compose panel: init recibe REGISTRO_PORTAL_PANEL_READER_PASSWORD opcional; nadie más la recibe; el ejemplo la deja vacía" {
  [ "$(J '.services.init.environment.REGISTRO_PORTAL_PANEL_READER_PASSWORD')" = "$(sed -n "s/^REGISTRO_PORTAL_PANEL_READER_PASSWORD='\(.*\)'$/\1/p" "$ENV_PRUEBA")" ]
  grep -qF 'REGISTRO_PORTAL_PANEL_READER_PASSWORD: ${REGISTRO_PORTAL_PANEL_READER_PASSWORD:-}' "$COMPOSE_PROD"
  [ "$(J '[.services | to_entries[] | select(.value.environment // {} | has("REGISTRO_PORTAL_PANEL_READER_PASSWORD")) | .key] | join(",")')" = init ]
  grep -qx 'REGISTRO_PORTAL_PANEL_READER_PASSWORD=' "$ISLA_DIR/produccion.env.example"
  # Sin valor por omisión en el compose: sin la variable, el rol queda NOLOGIN (no hay clave de reserva).
  run grep -Eq 'REGISTRO_PORTAL_PANEL_READER_PASSWORD:-[^}]' "$COMPOSE_PROD"
  [ "$status" -eq 1 ]
}
```

### 3.b `tests/isla/helpers.bash`

En `escribir_env` (líneas 30-31: el `for v in …` empieza en la 30), agregar `REGISTRO_PORTAL_PANEL_READER_PASSWORD` a la lista del `for v in …`
(después de `REGISTRO_PORTAL_READER_PASSWORD`), y al comentario de la línea 29 el compartido
`pg_portal_panel_reader`. Así el arranque real (Tarea 4) corre con el panel con clave.

### 3.c `isla-control/init/control-init.sh`

1. Cabecera (`:6-8`): agregar `portal_panel_reader` a la lista de roles del registro, como opcional (vacía = NOLOGIN).
2. `RESERVADOS` (`:30`): agregar ` portal_panel_reader` (antes de ` registry_admin`).
3. Tras `clave_valida REGISTRO_OPS_READER_PASSWORD 0 || true` (`:66`), exactamente:

```bash
# portal_panel_reader (0022, panel de staff del portal): login aparte del lector del portal. Nunca su misma clave ni la
# de pruebas del portal: con la misma, robar una es tener las dos. Se comprueba antes de la regla de largo para que
# el mensaje diga la causa. Sólo nombres en los mensajes, nunca valores.
if [[ -n ${REGISTRO_PORTAL_PANEL_READER_PASSWORD:-} ]]; then
  [[ $REGISTRO_PORTAL_PANEL_READER_PASSWORD != portal_panel_reader_dev ]] ||
    error "REGISTRO_PORTAL_PANEL_READER_PASSWORD es la clave de pruebas del portal: generar una propia"
  [[ $REGISTRO_PORTAL_PANEL_READER_PASSWORD != "${REGISTRO_PORTAL_READER_PASSWORD:-}" ]] ||
    error "REGISTRO_PORTAL_PANEL_READER_PASSWORD no puede repetir la clave de REGISTRO_PORTAL_READER_PASSWORD"
fi
clave_valida REGISTRO_PORTAL_PANEL_READER_PASSWORD 0 || true
```

4. En los dos `unnest(ARRAY[…])` (`:107` y `:110`): el arreglo pasa a ser
   `ARRAY['n8n_writer', 'portal_reader', 'ops_reader', 'registry_admin', 'portal_panel_reader']` (exactamente así;
   el test lo busca literal).
5. Tras `login_sql ops_reader REGISTRO_OPS_READER_PASSWORD` (`:115`): `login_sql portal_panel_reader REGISTRO_PORTAL_PANEL_READER_PASSWORD`.
6. `GRANT CONNECT` (`:141`): `GRANT CONNECT ON DATABASE :"registro_db" TO n8n_writer, portal_reader, ops_reader, registry_admin, portal_panel_reader;`
   (exactamente así).
7. El comentario de `:104-105` («los mismos que crean 0001 y 0005») suma «y 0022».

### 3.d `isla-control/docker-compose.prod.yml`

En `services.init.environment`, después de `REGISTRO_OPS_READER_PASSWORD` (`:111`):
`REGISTRO_PORTAL_PANEL_READER_PASSWORD: ${REGISTRO_PORTAL_PANEL_READER_PASSWORD:-}` (bajo el comentario existente
«Opcionales: vacías = el rol queda NOLOGIN…»). Ningún otro servicio la recibe.

### 3.e `isla-control/produccion.env.example`

En «Secretos compartidos», después de `REGISTRO_PORTAL_READER_PASSWORD=` (`:47`) y antes de
`# pg_n8n_writer`, exactamente:

```
# pg_portal_panel_reader (opcional): rol portal_panel_reader (0022, lo crea init; vacía = NOLOGIN). El panel de staff
# del portal la recibe como REGISTRY_PANEL_PASSWORD. Distinta de pg_portal_reader (init se niega si se repite).
REGISTRO_PORTAL_PANEL_READER_PASSWORD=
```

y sumar `pg_portal_panel_reader` al comentario `make isla-secretos COMPARTIDO="…"` (`:45`), marcado «(opcional)».

### Comandos de verificación (Tarea 3)

**Tramo B — el constructor** agrega 3.a al final de `tests/isla/10_compose.bats` (sin tocar init, compose, ejemplo ni
helpers) y corre solo lo liviano:

```
bash $S/verificar.sh panel-reader 3 'bats --count tests/isla/10_compose.bats'
bash $S/verificar.sh panel-reader 3 'make lint'
```

Commit SOLO del test:
```
git commit --only -- tests/isla/10_compose.bats \
  -m "Isla control: tests de la clave opcional de portal_panel_reader en init y compose (rojo)"
```

Luego **PUNTO DE CONTROL 2: esperar al orquestador.**

**Orquestador — rojo** (mismo run que el de la Tarea 2):

```
bash $S/verificar.sh panel-reader 3 --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'
```

Rojo esperado en el log del job `isla` (paso `make test-isla`): fallan los `init panel:` (salvo «corta», que puede
pasar a medias: igual falla por `RESERVADOS`) y `compose panel:`. Con ese paso en rojo, el arranque no corre en este
run (es lo esperado).

**Tramo C — el constructor** hace 3.b–3.e y corre solo lo liviano:

```
bash $S/verificar.sh panel-reader 3 'make lint'
bash $S/verificar.sh panel-reader 3 'bash -n isla-control/init/control-init.sh && bash -n tests/isla/helpers.bash'
bash $S/verificar.sh panel-reader 3 'grep -q "REGISTRO_PORTAL_PANEL_READER_PASSWORD" isla-control/docker-compose.prod.yml && grep -q "pg_portal_panel_reader" isla-control/produccion.env.example'
```

Commit de la implementación:
```
git commit --only -- isla-control/init/control-init.sh isla-control/docker-compose.prod.yml isla-control/produccion.env.example \
  tests/isla/helpers.bash \
  -m "Isla control: init fija la clave opcional de portal_panel_reader (vacía = NOLOGIN)" \
  -m "El panel de staff del portal lee con su propio login (0022). init lo crea si falta, le pone la clave de REGISTRO_PORTAL_PANEL_READER_PASSWORD o lo deja NOLOGIN, y se niega a usar la clave del lector del portal o la de pruebas, antes de tocar la base."
```

**Orquestador — verde** (run del PUNTO DE CONTROL 3):

```
bash $S/verificar.sh panel-reader 3 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Criterio: el paso `make test-isla` del job `isla` sin `not ok` (los tests que comparan con `hefesto-bundle` /
`hefesto-portal-integ` hacen `skip` en el CI, porque esos repos no están al lado; es lo esperado).

## Tarea 4: arranque real — init y 0022 juntos (Docker), sin entrar por la red

No depende de TLS ni de `pg_hba`: **no entra por ninguna red**. Todo se comprueba con `psql_db`
(`tests/isla/20_arranque.bats:15`, `docker exec … psql -U postgres` dentro del contenedor `db`, el mismo mecanismo que
ya usa la suite) y con `compose run --rm -T init`. El único `pg_hba` válido es el del plan `registro-tls`: los lectores
del portal entran solo por `hostssl` desde `10.210.2.112/28`, se rechazan en `local` y la última regla es
`host all all all reject`. La entrada por red de `portal_panel_reader` la prueba el test de `registro-tls` que ya existe
(«postgres publicado (TLS): portal_panel_reader igual que portal_reader…», en `skip` hasta que la rama tenga 0022).

Archivo: `tests/isla/20_arranque.bats`. Agregar este test **inmediatamente después** del test
`"init: un rol opcional sin clave queda NOLOGIN"` (`:172-178`), tal cual. Va después de
`"init: idempotente antes y después de aplicar las migraciones…"` (`:150-170`), que ya aplicó todas las migraciones
(0022 incluida) con init corrido antes y después: este test depende de ese orden del archivo.

```bash
@test "init + 0022: portal_panel_reader conserva el LOGIN de init tras migrar, lee sólo v_panel_tenants y sin clave queda NOLOGIN" {
  # Tras init → bin/migrar aplicar → init (test de idempotencia anterior): LOGIN con clave, sin atributos peligrosos.
  [ "$(psql_db -d postgres -c "SELECT rolcanlogin::text || ':' || (rolpassword IS NOT NULL)::text || ':' ||
        (rolsuper OR rolcreatedb OR rolcreaterole OR rolbypassrls OR rolreplication OR rolinherit)::text || ':' || rolconnlimit
        FROM pg_authid WHERE rolname = 'portal_panel_reader'")" = "true:true:false:10" ]
  # La clave guardada es SCRAM (nunca md5 ni texto plano).
  [ "$(psql_db -d postgres -c "SELECT rolpassword LIKE 'SCRAM-SHA-256\$%' FROM pg_authid WHERE rolname = 'portal_panel_reader'")" = t ]
  # Privilegios en la base real del registro: sólo la vista del panel, nada de v_portal_* ni tablas base.
  [ "$(psql_db -d hefesto_registry -c "SELECT has_table_privilege('portal_panel_reader', 'registry.v_panel_tenants', 'SELECT')::text
        || ':' || has_table_privilege('portal_panel_reader', 'registry.v_portal_tenants', 'SELECT')::text
        || ':' || has_table_privilege('portal_panel_reader', 'registry.tenants', 'SELECT')::text
        || ':' || has_database_privilege('portal_panel_reader', 'hefesto_registry', 'CONNECT')::text
        || ':' || has_database_privilege('portal_panel_reader', 'n8n', 'CONNECT')::text")" = "true:false:false:true:false" ]
  [ "$(psql_db -d hefesto_registry -c "SELECT has_table_privilege('portal_reader', 'registry.v_panel_tenants', 'SELECT')")" = f ]
  # Sin clave: NOLOGIN y sin contraseña; con clave otra vez: LOGIN con clave.
  run compose run --rm -T -e REGISTRO_PORTAL_PANEL_READER_PASSWORD= init
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(psql_db -d postgres -c "SELECT rolcanlogin::text || coalesce(rolpassword, 'sin-clave') FROM pg_authid WHERE rolname = 'portal_panel_reader'")" = falsesin-clave ]
  run compose run --rm -T init
  [ "$status" -eq 0 ] || { echo "$output"; false; }
  [ "$(psql_db -d postgres -c "SELECT rolcanlogin::text || ':' || (rolpassword IS NOT NULL)::text FROM pg_authid WHERE rolname = 'portal_panel_reader'")" = "true:true" ]
  # Re-correr init no le quita los privilegios que dio 0022.
  [ "$(psql_db -d hefesto_registry -c "SELECT has_table_privilege('portal_panel_reader', 'registry.v_panel_tenants', 'SELECT')")" = t ]
}
```

Rojo: no hay `--rojo` propio (la funcionalidad ya la trajeron las Tareas 2 y 3; este test es de integración). No
fabricar un rojo revirtiendo código: se registra solo el verde.

Verificación (pesada: arranca la isla entera; **solo en el CI**, paso `make test-isla-arranque` del job `isla`, con
las subredes por omisión 10.231.74.x/28 del runner).

**Tramo C — el constructor**, después de las Tareas 2 y 3, local y liviano:

```
bash $S/verificar.sh panel-reader 4 'bats --count tests/isla/20_arranque.bats'
```

**Orquestador — verde** (run del PUNTO DE CONTROL 3):

```
bash $S/verificar.sh panel-reader 4 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Criterio: todo `20_arranque.bats` en `ok` en el log del job `isla` (incluido el nuevo y el de idempotencia, que ahora
aplica 0020, 0021 y 0022). Si falla por algo ajeno al panel (n8n que no arranca, imagen, red del runner), el
orquestador escribe `bloqueo.md` con el error literal y avisa; nadie toca los tests.

Commit:
```
git commit --only -- tests/isla/20_arranque.bats \
  -m "Isla control: el arranque real prueba portal_panel_reader con init y 0022 juntos" \
  -m "Antes y después de aplicar las migraciones el rol conserva el LOGIN y la clave SCRAM que le dio init, sólo puede leer v_panel_tenants y queda NOLOGIN sin clave. La entrada por red la prueba registro-tls."
```

## Tarea 5: README — rol nuevo, contrato del portal y orden de despliegue

Archivo: `README.md` (solo documentación).

1. Tabla «Contenido» (`:12-38`): fila nueva de `migraciones/0022_portal_panel_reader.sql` después de la de 0019 (una
   frase: login `portal_panel_reader` NOLOGIN hasta que init le da clave; `NOINHERIT … CONNECTION LIMIT 10`, solo
   lectura, `statement_timeout` 5 s; solo `SELECT` de `v_panel_tenants` (seis columnas, todos los tenants, sin
   datos personales); sin tablas base, `v_portal_*`, `TEMP`, `CREATE` ni `EXECUTE`).
   **No tocar** el número de tests de `:35`/`:46`: 0020 también lo cambia y lo recalcula el orquestador tras el
   rebase (evita un conflicto seguro).
2. «Qué cubre la suite» (`:415+`): fila `99_rol_panel.bats` (lo que prueba, en una línea) y en la de `00_carga.bats`
   «12 vistas» → «13 vistas (… + 1 de 0022)».
3. «Isla control (producción)» (`:198+`): donde se listan los roles/variables de init, `portal_panel_reader` y
   `REGISTRO_PORTAL_PANEL_READER_PASSWORD` (opcional; vacía = NOLOGIN; init rechaza la clave de `portal_reader` y la de
   pruebas). Y una línea: **el rol todavía no entra por el puerto publicado** (pg_hba sin regla para él) hasta el
   carril `registro-tls` (TLS de punta a punta, `hostssl`).
4. Sección nueva `## Panel de staff del portal (0022)` antes de `## Observaciones abiertas`: el texto de «Nota para
   el portal» de este plan, el orden de despliegue y el riesgo de orden de `bin/migrar` (Diagnóstico 6).

Verificación:
```
bash $S/verificar.sh panel-reader 5 'grep -q "0022_portal_panel_reader" README.md && grep -q "^## Panel de staff del portal (0022)" README.md && grep -q "REGISTRO_PORTAL_PANEL_READER_PASSWORD" README.md && grep -q "99_rol_panel.bats" README.md'
bash $S/verificar.sh panel-reader 5 'make lint'
```

(Tramo C, local, el constructor.) Tras el commit, **PUNTO DE CONTROL 3: esperar al orquestador.** Orquestador, tras el
push:

```
bash $S/verificar.sh panel-reader 5 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Commit:
```
git commit --only -- README.md -m "Registro: README documenta portal_panel_reader, su vista y el contrato del panel del portal"
```

## Nota para el portal (dueño: dev-cc, `hefesto-portal`)

- Conexión nueva `registry_panel`: mismo host/puerto/base que `registry` (`REGISTRY_*`), usuario
  `REGISTRY_PANEL_USERNAME` (= `portal_panel_reader`), clave `REGISTRY_PANEL_PASSWORD` (sops
  `pg_portal_panel_reader`), `search_path = registry` (también lo fija el rol).
- **Solo** `tenantsParaPanel` (panel Filament `TenantsDelRegistro`, tras la VPN) usa `registry_panel`, y lee
  `v_panel_tenants` en vez de `v_portal_tenants`:
  `select tenant_uuid, client_id, subdomain, status, plan_code, created_at from v_panel_tenants order by created_at desc limit 500`.
  Ninguna otra lectura del portal la usa; el portal público sigue con `portal_reader` + contexto (0020).
- Sin clave (`REGISTRY_PANEL_PASSWORD` vacía): el rol está `NOLOGIN`, la conexión falla y el panel lista vacío (ya
  lo maneja el `catch` de `TenantsDelRegistro.php:50-55`).
- La sesión es de solo lectura y con `statement_timeout` de 5 s; `CONNECTION LIMIT 10`.
- TLS: hoy `verify-full` no puede funcionar contra el registro (Diagnóstico 8). César aprobó TLS de punta a punta;
  lo trae el carril `registro-tls` (con la CA y el nombre del servidor que defina infra). Hasta entonces la conexión
  `registry_panel`, igual que `registry`, no puede entrar en producción.
- **Orden de despliegue acordado:** (1) portal adaptado (panel con `registry_panel` y `v_panel_tenants`) desplegado;
  (2) secreto `pg_portal_panel_reader` en sops y `up` de la isla control (init crea el rol y le pone la clave);
  (3) `bin/migrar aplicar` con 0020 → 0021 → 0022 en ese orden. Entre (1) y (3) el panel lista vacío (falla cerrado,
  sin pérdida de datos).

## Carril aparte `registro-tls` (Parte B; NO se construye en este plan)

César aprobó TLS de punta a punta (1-dic). Todo lo de red y `pg_hba` vive en el plan
`~/ai-worktrees/hefesto-registro-tls/.superpowers/minimax/registro-tls/plan.md` (y su anexo final con el `pg_hba` del
contrato). Ese plan manda; este no repite ni propone reglas de `pg_hba`. Esta rama no toca `isla-control/db/`,
`isla-control/pgproxy/` ni las redes de `db`/`pgproxy`, y no cierra tests de `pg_hba` ni de conexión por red.

## Verificación final

La corre el **orquestador** en el PUNTO DE CONTROL 3 (el remoto, sobre el mismo run del verde; el resto, local y
liviano):

```
bash $S/verificar.sh panel-reader final 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
bash $S/verificar.sh panel-reader final 'make lint'
bash $S/verificar.sh panel-reader final 'git diff --quiet __BASE__ -- migraciones/0001_esquema.sql migraciones/0002_portal_estudio.sql migraciones/0011_endurecer_roles.sql migraciones/0019_rol_sembrador.sql migraciones/0020_aislamiento_portal_por_tenant.sql migraciones/0021_mora_calendario.sql isla-control/db isla-control/pgproxy bin .github ":!.github/workflows/ci.yml"'
bash $S/verificar.sh panel-reader final '! git diff __BASE__ -- .github/workflows/ci.yml | grep -qE "^-([^-]|$)"'
bash $S/verificar.sh panel-reader final 'red-team-fuzzer .'
bash $S/verificar.sh panel-reader final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: todos los checks del PR en `pass`/`skipping` con la cabeza = `HEAD` (suite completa sin `not ok` en
`pruebas`; `make test-isla`, `30_workflow_desplegar.bats` y `20_arranque.bats` sin `not ok` en `isla`); `make lint`
en 0; el primer `git diff` en 0 (no se tocaron migraciones aplicadas ni las de las ramas anteriores, `pg_hba`, el
proxy, el runner ni otro workflow); el segundo sin líneas quitadas de `ci.yml` (solo se agregó el job `isla`);
escáneres en 0. `make test-isla` local sale de la verificación (es docker).

## Fuera de alcance

- `pg_hba.conf`, el test de lista exacta de `10_compose.bats:152-161` y los casos por el puerto publicado de
  `20_arranque.bats:123-147` para `portal_panel_reader` (carril `registro-tls`).
- TLS del registro (aprobado por César; carril `registro-tls`, contrato de infra pendiente) y el `verify-full` del portal.
- Migraciones 0020 y 0021, y el rebase sobre la cabeza de `feature/mora-calendario` (orquestador, PUNTO DE CONTROL 1).
  Editar `0001`–`0019`.
- Cambios en `hefesto-portal` (dev-cc) e `infra-contabo` (otra sesión; su plan nombra «migración 0020» para el rol:
  es la **0022**).
- Cargar el secreto en sops, `make apply`, `up` de la isla, aplicar migraciones en producción, merge. Push y PR
  borrador: solo el orquestador, en los puntos de control; el constructor nunca.
- Rotación periódica de la clave del panel.


## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`),
  `~/bin/carga-segura`, `tests/correr.sh`, `make test`, `make test-isla*` o `bats tests/isla/…`, e inspeccionar
  contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`). Tampoco se leen el
  entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas es el CI remoto** (jobs `pruebas` e `isla` de `.github/workflows/ci.yml`; ajuste del 2-dic, sin
  docker en el Xeon). El constructor no lo reemplaza por nada local. Si algo de lo liviano no se puede correr o falta
  un dato: **`bloqueo.md`** con el error literal, sin rodeos, y se sigue con lo que no lo necesita.
- **El constructor no empuja, no abre PR, no corre `gh`** y no ejecuta los comandos `verificar.sh` marcados como del
  orquestador. Al llegar a un PUNTO DE CONTROL, se detiene.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ`, `CARGA_`, `git push` y `gh pr` en el diff, en los
  logs del constructor y en `verificacion.txt` (fuera de las entradas del orquestador). Cualquier aparición sin justificación en el plan rechaza la entrega.
- Apariciones justificadas por este plan (las únicas permitidas en el diff):
  - `REGISTRO_PORTAL_PANEL_READER_PASSWORD` y las demás `*_PASSWORD` **ya existentes**, en los archivos de la Tarea 3
    (init, compose, ejemplo vacío, helpers y tests de la isla) y en el test de la Tarea 4. Nunca con un valor real: los
    tests generan las claves con `openssl rand -hex 24`.
  - `make test-isla-arranque` y el comentario sobre el Docker del runner en el job `isla` de `ci.yml` (Tarea 1): es el
    CI, no una llamada del constructor.
  - `docker exec "$CONTENEDOR" psql … -d postgres` en `setup_file` y en el test «si el rol ya existía contaminado…» de `tests/99_rol_panel.bats`
    (Tarea 2, para borrar la base y el rol del Postgres desechable de la suite, como hace `reiniciar_bd` en
    `tests/helpers.bash`), y `compose run --rm -T init` / `psql_db` del test de la Tarea 4 (los ayudantes que ya usa
    `20_arranque.bats`). Son código de test que corre el motor fijado, no llamadas del constructor.


PLAN_LISTO
