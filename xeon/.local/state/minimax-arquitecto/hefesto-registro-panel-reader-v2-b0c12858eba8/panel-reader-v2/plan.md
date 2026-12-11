# hefesto-registro — panel-reader v2: login `portal_panel_reader` y vista `v_panel_tenants` para el panel de staff del portal (migración 0021)

## Datos de cliente: no

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

Base: `origin/develop` @ `d933273` (merge del PR #6, `bugfix/claude-auditoria-rls-r2`). Rama `feature/panel-reader-v2`,
worktree `/home/cesar/ai-worktrees/hefesto-registro-panel-reader-v2`, entidad Hefesto (cuenta personal), nada de
Graneros. Este plan **reemplaza** al plan `panel-reader` (base `8b69ea3`, migración «0022», nunca construido) y aplica
todas las correcciones de su `critica-opus.md` (CAMBIOS: B1, M1, M2, M3). Stack leído, no asumido: PostgreSQL 17.11
(`tests/correr.sh:14`, imagen por digest), migraciones SQL aplicadas por `bin/migrar`, tests **bats** (`tests/*.bats`,
helpers en `tests/helpers.bash`; la isla en `tests/isla/`). Sin PHP, composer ni package.json: no aplica PHPStan ni `tsc`.

**Contrato confirmado con el portal (dev-2c, hoy):** vista `v_panel_tenants` con EXACTAMENTE
`tenant_uuid, client_id, subdomain, status, plan_code, created_at` (ese orden, mismos alias que `v_portal_tenants`),
sin filtro por tenant; login `portal_panel_reader` con `SELECT` SOLO sobre esa vista; sin acceso a `v_portal_*`, a
tablas base ni a otras vistas; sin GUC. Rol `NOSUPERUSER NOBYPASSRLS NOCREATEDB NOCREATEROLE NOREPLICATION`, `LOGIN` solo
si tiene clave (patrón de init). Pedido de dev-8e: tests que prueben que el rol lee la vista y NO puede leer tablas base
ni otras vistas.

### Qué cambió respecto del plan viejo (contrastado con develop)

1. **Numeración: 0021, no 0022.** `ls migraciones/` en develop termina en `0020_aislamiento_portal_por_tenant.sql`; la
   0021 de `feature/mora-calendario` nunca entró (esa rama sigue en la 0019). Archivo nuevo:
   `migraciones/0021_portal_panel_reader.sql`. `bin/migrar:190` rechaza una pendiente anterior a la última aplicada, así
   que la 0021 se aplica en producción después de la 0020 (ya está en develop). Si `mora-calendario` se reanuda con su
   «0021», tendrá que renumerarse a 0022 (aviso, no es de este carril).
2. **La 0020 ya entró** (`migraciones/0020_aislamiento_portal_por_tenant.sql`): las nueve vistas `v_portal_*` con dueño
   filtran por `app.tenant_uuid`/`app.prospect_uuid` (`:54` `v_portal_tenants`, todas `security_barrier`). Es el origen de
   este trabajo: el panel de staff lista todos los tenants y con `portal_reader` vería cero filas. La 0021 NO depende de
   la 0020 (solo usa `tenants` y `plans` de 0001), y `v_panel_tenants` queda **sin** filtro a propósito
   (`0001_esquema.sql:812-817` es la definición de columnas que se imita; la 0020 solo les agregó el `WHERE`).
3. **Quitado: job `isla` en el CI (Tarea 1 vieja).** Sigue sin existir (`.github/workflows/ci.yml` solo tiene el job
   `pruebas`: `make lint` en `:23-25` y `./tests/correr.sh` en `:27-33`), pero agregarlo es una decisión de CI aparte, no de
   este carril. Consecuencia declarada: **la CI no corre `tests/isla/`**. Los tests de init/compose los corre el constructor
   localmente (estáticos, sin contenedores) y el arranque real (`make test-isla-arranque`, Docker real) lo corre el
   arquitecto (ver «Solo arquitecto»).
4. **Quitado: puntos de control del 2-dic, rebase sobre mora-calendario, `__PR__`/`__BASE__`.** La verificación ya no
   espera al CI remoto para el rojo/verde: el constructor tiene un Postgres desechable propio (sección
   «Docker permitido»). La evidencia remota (`ci-github.sh`) la registra el arquitecto al final.
5. **B1 de la crítica (aplicada).** El test de init/compose y el de arranque NO entran por la red ni suponen ninguna
   regla de `pg_hba`: usan `psql_db` (socket, `docker exec … -U postgres`, `tests/isla/20_arranque.bats:15`) y miran
   atributos, `LOGIN`/clave y `has_table_privilege`. No hay borrador de `pg_hba` en este plan. TLS, `hostssl` y la
   entrada por red son del carril `registro-tls` (plan `~/ai-worktrees/hefesto-registro-tls/.superpowers/minimax/registro-tls/plan.md`
   y su anexo final): ese plan manda y este no repite ni propone reglas. Consecuencia (crítica de Opus, objeción 2):
   en develop `isla-control/db/pg_hba.conf:19-21` (fijado por `tests/isla/10_compose.bats:152-161`) solo deja entrar por
   el socket (por donde llega `pgproxy`, el camino del portal) a `postgres` y `portal_reader`, y luego `local all all
   reject`; la línea `host` es solo la red interna `datos`. Mientras `registro-tls` no esté integrado y desplegado,
   `portal_panel_reader` no conecta aunque tenga clave: el README y los avisos de «Solo arquitecto» lo nombran como
   dependencia (sin escribir reglas).
6. **M1 aplicada:** ninguna aserción negativa a media prueba con `! cmd` (bats no falla con eso); se usa
   `run …; [ "$status" -eq 1 ]`. **M2/M3:** las líneas citadas de `control-init.sh` se re-verificaron contra develop (abajo),
   y el conteo de tests es el real.
7. **Bug del plan viejo corregido:** el test «rol contaminado» hacía `DROP DATABASE` y luego `sql …`, que se conecta a
   esa misma base (`tests/helpers.bash:15-21`: `psql_como` en `:15-18` usa `-d "$BD"` y `sql` en `:21` lo llama) y
   habría fallado. Ahora contamina el rol con la base viva y recién después llama a `reiniciar_bd` (que ya borra y recrea
   la base, `tests/helpers.bash:37-41`).
8. **UPDATE/DELETE sobre la vista:** una vista con JOIN no es actualizable y Postgres falla con «cannot update view»
   ANTES de mirar permisos (`tests/60_portal_estudio.bats:200` lo dice). El test lo contempla: para escrituras sobre la
   vista acepta ese mensaje y la prueba real del permiso es `has_table_privilege(... 'INSERT, UPDATE, DELETE, ...')`.
9. **Test nuevo, dinámico (pedido de dev-8e):** recorre TODAS las tablas y vistas de `registry` y `public` salvo
   `v_panel_tenants` y comprueba que el rol no puede `SELECT`ar ninguna (por permiso, no por filtro). Así una vista
   futura que alguien exponga por error al panel rompe el test sin tocarlo.

### Hechos de develop `d933273` que sostienen el diseño

- **Qué lee el panel hoy:** `hefesto-portal` (`PgRegistryReader::tenantsParaPanel`, `app/Registry/PgRegistryReader.php`):
  `select tenant_uuid, client_id, subdomain, status, plan_code, created_at from v_portal_tenants order by created_at desc limit 500`.
  Esas seis columnas son todo lo que muestra el panel (no hay RUT, correo, teléfono ni razón social). Origen en tablas:
  `tenant_uuid` = `tenants.uuid`, `plan_code` = `plans.code` (por `tenants.plan_id`); el resto existe tal cual en `tenants`.
- **Roles:** `0001_esquema.sql:51-52` crea `portal_reader` `LOGIN` sin clave; `:62` `GRANT USAGE ON SCHEMA registry`;
  `:900-902` y `:909` fijan en `portal_reader` `default_transaction_read_only = on`, `statement_timeout = '5s'`,
  `CONNECTION LIMIT 20`, `search_path = registry`. `0011_endurecer_roles.sql:28-37` fija atributos de los roles
  existentes; `:45` hace que las funciones nuevas de `registry_owner` nazcan sin `EXECUTE` para `PUBLIC`.
  `0019_rol_sembrador.sql:45-78` es el molde más completo (crea si falta, fija SIEMPRE atributos, `NOINHERIT`,
  `CONNECTION LIMIT`, `RESET ALL`, quita pertenencias con `GRANTED BY`, falla si es dueño de algo, revoca todo y concede lo
  justo); `:79-88` revoca `ALTER DEFAULT PRIVILEGES` y `ALL … IN SCHEMA`; `:100-125` quitó `EXECUTE` de `PUBLIC` en todas
  las funciones de `registry` y lo dio solo a los roles con `USAGE` en ese momento. Un rol nuevo con `USAGE` en 0021 no
  hereda ningún `EXECUTE` de `registry`. `public` no tiene `USAGE` para `PUBLIC` (`0001`).
- **LOGIN y clave son de init, no de la migración.** `isla-control/init/control-init.sh`: `:30` `RESERVADOS`; `:65-66`
  `clave_valida REGISTRO_PORTAL_READER_PASSWORD 0 || true` y `…OPS_READER…`; `:69-77` `login_sql` (LOGIN con clave por
  `\getenv`, o `NOLOGIN PASSWORD NULL` si la variable está vacía); `:104-110` crea los roles que falten como `NOLOGIN` y
  les fija los atributos (dos `unnest(ARRAY[…])` en `:107` y `:110`); `:113-115` los `login_sql`; `:141`
  `GRANT CONNECT ON DATABASE :"registro_db" TO …`. Las migraciones se aplican a mano DESPUÉS de init
  (`tests/isla/20_arranque.bats:150-170`). Decisión coherente: **la 0021 crea el rol `NOLOGIN` si falta y NUNCA toca
  `LOGIN`/`NOLOGIN` ni la contraseña**; fija todo lo demás siempre, como la 0019. Forzar `NOLOGIN` deshace el `LOGIN` que
  init ya puso; forzar `LOGIN` contradice «clave vacía = NOLOGIN». Los tests (Postgres desechable con `trust` por socket)
  emulan a init con `ALTER ROLE portal_panel_reader LOGIN`.
- **Compose:** `isla-control/docker-compose.prod.yml:108` (`REGISTRO_N8N_WRITER_PASSWORD`, obligatoria), `:109`
  comentario «Opcionales: vacías = el rol queda NOLOGIN…», `:110-111` `REGISTRO_PORTAL_READER_PASSWORD` y
  `REGISTRO_OPS_READER_PASSWORD` con `${…:-}`. **Ejemplo de entorno:** `isla-control/produccion.env.example:45` (comentario
  `make isla-secretos COMPARTIDO="pg_portal_reader pg_n8n_writer hmac_portal_n8n"`), `:46-47`
  `REGISTRO_PORTAL_READER_PASSWORD=`, `:49-50` `REGISTRO_N8N_WRITER_PASSWORD=`.
  `tests/isla/10_compose.bats:225-237` exige que toda variable del compose esté en el ejemplo.
  `tests/isla/helpers.bash:30-31` lista las variables que `escribir_env` llena con valores aleatorios.
- **Tests que dependen de números y cambian por diseño:** `tests/00_carga.bats:21` (título) y `:27` (`-eq 12`: son 12
  vistas en `registry`; con `v_panel_tenants` son 13; la 0020 usa `CREATE OR REPLACE`, no agregó vistas).
  `tests/94_roles_endurecidos.bats:27` y `tests/isla/20_arranque.bats:98-103` filtran por nombre de rol (`IN (…)`): no se
  rompen. `tests/50_roles.bats:59-66` lista las `v_portal_*` por nombre: no se rompe. README: `:36` dice «299 tests» y es
  el conteo real de `tests/*.bats` hoy.
- **`bin/migrar`:** cada migración corre en una transacción dentro de un `DO … EXECUTE` (`bin/migrar:19-40`); las
  migraciones 0019/0020 ya usan `SET ROLE registry_owner` / `RESET ROLE` ahí dentro, así que el patrón vale.
- **Hallazgo aceptado:** `set_config`/`current_setting` de `pg_catalog` quedan con `EXECUTE` de `PUBLIC` (son del
  sistema). Como el rol no recibe `SELECT` de ninguna `v_portal_*`, fijar `app.tenant_uuid` no le abre nada: falla por
  permiso, no por filtro.

### Cómo se construye (vale para todas las tareas)

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todos los comandos se corren desde la raíz del
  worktree. TDD estricto: primero el test **copiado tal cual** de este plan y su rojo registrado con
  `verificar.sh --rojo` (leer la salida: tiene que fallar por los tests nuevos, no por Docker, imagen o sintaxis);
  después lo mínimo y el verde; un commit por paso de test y otro por la implementación.
- Constantes del carril para el Postgres desechable: `CONTENEDOR=hefesto-registro-panel-v2`, `PUERTO=55473`,
  `PLANES_SQL="$PWD/tests/fixtures/planes.sql"` (el helper tiene por omisión una ruta del bundle que no existe en el
  worktree). Todo lo pesado va envuelto en `~/bin/carga-segura panel-v2 -- env …`. No exportar ni fijar variables `CARGA_*`.
- Commits locales con `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`, mensajes en español con
  el estilo del repo (`<Área>: <qué y por qué>`), **sin** `Co-Authored-By` ni ninguna atribución a IA. `git commit --only`
  rechaza archivos sin seguimiento: los archivos NUEVOS se agregan antes con `git add -- <ruta>` (solo esa ruta).
- `.superpowers/` está excluido por `.git/info/exclude`: no se versiona.
- Nada de contraseñas reales en código, tests ni logs: los tests generan las suyas con `openssl rand -hex 24`. Ningún
  mensaje de error imprime el valor de una clave, solo el nombre de la variable.

### Verificado por el arquitecto (crítica 2)
- `--base` existe en ambos escáneres: `red-team-fuzzer --help` → `usage: red-team-fuzzer [-h] [--base BASE] …` y `universal-pattern-detector --help` → `[--base BASE]` («ref git contra la que se calcula el diff»), en `/usr/local/bin`. Se mantiene `--base origin/develop`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No.** Es un rol, una vista de seis columnas, unos `GRANT` y dos validaciones de shell, todo sobre
el molde existente (0019 para el rol, `login_sql` de init para la clave). No hay variantes de comportamiento ni
jerarquías que un patrón resuelva. Abstraer «crear rol de mínimo privilegio» en una función SQL (¿Template Method /
Factory?) obligaría a dar `EXECUTE` a alguien, justo lo que se evita, y las migraciones aplicadas son inmutables
(checksum), así que no se puede refactorizar 0019 para compartir código. Se duplica a propósito, como hizo la 0019 con
la 0011.

## Tarea 1: migración 0021 — rol `portal_panel_reader` y vista `v_panel_tenants` (TDD contra Postgres desechable)

Archivos exactos:
- `tests/99_rol_panel.bats` (nuevo, copiar tal cual).
- `tests/00_carga.bats` (líneas 21 y 27: de 12 a 13 vistas).
- `migraciones/0021_portal_panel_reader.sql` (nuevo).

### 1.a Test de aceptación (nuevo `tests/99_rol_panel.bats`, copiar tal cual)

Modelo: `tests/06_rol_sembrador.bats` (atributos, privilegios, «NO puede») y `tests/94_roles_endurecidos.bats:12-22`
(rol contaminado antes de migrar). Son 14 tests.

```bash
#!/usr/bin/env bats
# Migración 0021: portal_panel_reader, login de mínimo privilegio para el panel de staff del portal
# (TenantsDelRegistro → tenantsParaPanel). Lee SOLO v_panel_tenants (seis columnas, sin datos personales, todos los
# tenants). No lee tablas base ni v_portal_* ni ninguna otra vista; portal_reader no lee v_panel_tenants. LOGIN/NOLOGIN y
# la contraseña son de isla-control/init (la migración crea el rol NOLOGIN si falta y no toca ni el login ni la clave).

load helpers

ROL=portal_panel_reader
COLUMNAS_PANEL="tenant_uuid,client_id,subdomain,status,plan_code,created_at"

# como_panel <sentencia>: sesión propia de portal_panel_reader (setup_file lo dejó LOGIN, como haría init).
como_panel() { sql_como "$ROL" "$1"; }

setup_file() {
  load helpers
  # Rol nuevo de verdad: sin la base (que guarda sus permisos) el rol se puede borrar, y 0021 lo crea desde cero.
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

@test "panel: 0021 crea el rol NOLOGIN y sin contraseña (el login y la clave los pone init)" {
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

@test "panel: NO lee tablas base, v_portal_* ni la vista de ops; NO escribe tablas, NO crea, NO cambia de rol" {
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
    "SELECT count(*) FROM v_portal_catalog_addons" \
    "SELECT count(*) FROM v_ops_tenants_host" \
    "SELECT count(*) FROM public.schema_migrations" \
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
    [[ "$output" == *"permission denied"* ]] || { echo "falló por otra razón ($sentencia): $output" >&2; return 1; }
  done
  # Escrituras sobre la propia vista: no es actualizable (tiene JOIN), así que Postgres puede fallar con «cannot … view»
  # antes de mirar permisos. Lo que cuenta es que fallen; la prueba del GRANT es has_table_privilege (test de SOLO SELECT).
  for sentencia in \
    "BEGIN READ WRITE; UPDATE v_panel_tenants SET status = 'cancelled'; COMMIT;" \
    "BEGIN READ WRITE; DELETE FROM v_panel_tenants; COMMIT;" \
    "BEGIN READ WRITE; INSERT INTO v_panel_tenants (client_id) VALUES ('x'); COMMIT;"; do
    run como_panel "$sentencia"
    [ "$status" -ne 0 ] || { echo "portal_panel_reader pudo escribir: $sentencia" >&2; return 1; }
    [[ "$output" == *"permission denied"* || "$output" == *"cannot "* ]] ||
      { echo "falló por otra razón ($sentencia): $output" >&2; return 1; }
  done
}

@test "panel: NINGUNA otra tabla ni vista de registry o public se puede leer (recorrido dinámico del catálogo)" {
  local relaciones rel n=0
  relaciones="$(sql "SELECT string_agg(format('%I.%I', n.nspname, c.relname), ' ' ORDER BY n.nspname, c.relname)
                     FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
                     WHERE n.nspname IN ('registry', 'public') AND c.relkind IN ('r', 'v', 'm', 'p', 'f')
                       AND c.relname <> 'v_panel_tenants'")"
  for rel in $relaciones; do
    n=$((n + 1))
    run como_panel "SELECT count(*) FROM $rel"
    [ "$status" -ne 0 ] || { echo "portal_panel_reader leyó $rel" >&2; return 1; }
    [[ "$output" == *"permission denied for"* ]] || { echo "$rel falló por otra razón: $output" >&2; return 1; }
  done
  # Que el recorrido no sea vacío: 23 tablas + 12 vistas de registry + public.schema_migrations, menos la vista del panel.
  [ "$n" -ge 30 ] || { echo "el recorrido vio solo $n relaciones: $relaciones" >&2; return 1; }
  # Y la vista del panel sigue siendo la única que sí lee.
  run como_panel "SELECT count(*) FROM registry.v_panel_tenants"
  pasa
}

@test "panel: fijar app.tenant_uuid no le abre las vistas por tenant (falla por permiso, no por filtro)" {
  local u v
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
  local rol
  for rol in portal_reader n8n_writer ops_reader; do
    run sql_como "$rol" "SELECT count(*) FROM registry.v_panel_tenants"
    falla_con "permission denied for view v_panel_tenants" || { echo "$rol leyó v_panel_tenants" >&2; return 1; }
  done
  run sql "SELECT string_agg(DISTINCT grantee, ',' ORDER BY grantee) FROM information_schema.role_table_grants
           WHERE table_schema = 'registry' AND table_name = 'v_panel_tenants' AND grantee <> 'registry_owner'"
  [ "$output" = "$ROL" ]
  run sql "SELECT string_agg(privilege_type || ':' || is_grantable, ',') FROM information_schema.role_table_grants
           WHERE table_schema = 'registry' AND table_name = 'v_panel_tenants' AND grantee = '$ROL'"
  [ "$output" = "SELECT:NO" ]
}

@test "panel: si el rol ya existía contaminado (como lo deja un init viejo o una mano), 0021 lo normaliza sin tocar su LOGIN" {
  # Contaminar con la base VIVA (sql se conecta a ella) y recién después reiniciarla: reiniciar_bd borra y recrea la base.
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

@test "panel: 0021 queda aplicada y el runner es idempotente" {
  run "$RAIZ/bin/migrar" estado
  pasa
  [[ "$output" == *"aplicada   0021_portal_panel_reader"* ]]
  run "$RAIZ/bin/migrar" aplicar
  pasa
  [[ "$output" == *"0 migración(es) aplicada(s)"* ]]
}
```

### 1.b `tests/00_carga.bats` (líneas 21 y 27)

- Línea 21: el título pasa a
  `@test "carga: crea las 23 tablas (22 + audit_chain_head de 0008) y las 13 vistas (8 del borrador + 3 de 0002 + 1 de 0004 + 1 de 0021) en el esquema registry" {`
- Línea 27: `[ "$output" -eq 12 ]` pasa a `[ "$output" -eq 13 ]`. (La línea 24, `-eq 23` de tablas, no cambia.)

### 1.c Rojo (solo tests, sin migración)

```
bash $S/verificar.sh panel-reader-v2 1 'bats --count tests/99_rol_panel.bats | grep -qx 14'
bash $S/verificar.sh panel-reader-v2 1 'make lint'
bash $S/verificar.sh panel-reader-v2 1 --rojo '~/bin/carga-segura panel-v2 -- env CONTENEDOR=hefesto-registro-panel-v2 PUERTO=55473 PLANES_SQL="$PWD/tests/fixtures/planes.sql" BATS_FILTRO="panel: |carga: 0001_esquema|carga: crea las 23" ./tests/correr.sh'
```

Rojo esperado (leerlo en `verificacion.txt`): UNA línea `not ok … setup_file failed` de `tests/99_rol_panel.bats` (bats-core no lista los 14 `panel:` cuando falla `setup_file`; que no aparezcan es lo esperado), cuyo mensaje es la falla de `setup_file` en `sql "ALTER ROLE portal_panel_reader LOGIN"` con `role "portal_panel_reader" does not exist`
(la 0021 no existe), y `carga: crea las 23 tablas … 13 vistas` falla en la aserción de vistas (`-eq 13`, hay 12) con la de 23 tablas ya en verde (el filtro incluye `carga: 0001_esquema`, que aplica las migraciones). Solo esa falla de `setup_file` cuenta como rojo
válido de los `panel:`: este rojo no prueba las aserciones una por una (eso lo hace el verde de 1.e contra la 0021). Si
`setup_file` falla en otra línea (p. ej. `reiniciar_bd`, `sembrar_planes`, `crear_tenant`) o falla otra cosa (imagen que no baja, `docker: …`, sintaxis de bats),
no es un rojo válido: diagnosticar, no registrar. Commit SOLO de los tests:

```
git add -- tests/99_rol_panel.bats
git -c core.fsmonitor=false commit --only -m "Registro: tests del login portal_panel_reader y su vista (rojo de 0021)" -- tests/99_rol_panel.bats tests/00_carga.bats
```

### 1.d Migración (nuevo `migraciones/0021_portal_panel_reader.sql`)

Requisitos exactos:
- Cabecera de comentario en español al estilo de `0019` (líneas 1-42): origen (decisión de César sobre R1, auditoría
  2026-12-01; la 0020 filtra `v_portal_*` por tenant y el panel de staff, que lista todos los tenants, se queda sin
  filas); qué crea; por qué una vista propia y no `v_portal_tenants`/tablas base (mínimo privilegio: seis columnas, sin
  RUT, contacto, razón social, `referral_code` ni `is_internal`); que **LOGIN/NOLOGIN y la contraseña son de
  `isla-control/init`** (`REGISTRO_PORTAL_PANEL_READER_PASSWORD`; vacía = NOLOGIN) y la migración no los toca; que
  `set_config` de `pg_catalog` queda con `EXECUTE` (es del sistema) pero no sirve sin `SELECT` de `v_portal_*`; que no
  depende de la 0020 pero se aplica después de ella (`bin/migrar` no acepta pendientes anteriores a la última aplicada);
  que la entrada por red (TLS, `hostssl`) es de otro carril y no está en esta migración.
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
    RAISE EXCEPTION '0021: portal_panel_reader es dueño de objetos en esta base; revisar y reasignarlos a mano antes de migrar';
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
-- Mismos alias que v_portal_tenants (0001:812-817). SIN filtro por tenant: es la vista del operador.
CREATE VIEW v_panel_tenants WITH (security_barrier = true) AS
SELECT t.uuid AS tenant_uuid, t.client_id, t.subdomain, t.status, p.code AS plan_code, t.created_at
FROM tenants t
JOIN plans p ON p.id = t.plan_id;

RESET ROLE;

GRANT USAGE ON SCHEMA registry TO portal_panel_reader;
GRANT SELECT ON registry.v_panel_tenants TO portal_panel_reader;
```

Notas: `CREATE VIEW` (no `CREATE OR REPLACE`): si ya existiera, la migración debe fallar, no pisar. No crear funciones ni
políticas, ni tocar `v_portal_*`, `v_ops_tenants_host`, `portal_reader` ni otros roles. Ningún `GRANT` a `PUBLIC` ni a
otros roles ni `WITH GRANT OPTION`. No editar las migraciones `0001`–`0020` (checksum en `bin/migrar`).

### 1.e Verde y commit

```
bash $S/verificar.sh panel-reader-v2 1 'make lint'
bash $S/verificar.sh panel-reader-v2 1 '! grep -vE "^[[:space:]]*--" migraciones/0021_portal_panel_reader.sql | grep -niE "grant [^;]* to public|with grant option|password"'
bash $S/verificar.sh panel-reader-v2 1 '~/bin/carga-segura panel-v2 -- env CONTENEDOR=hefesto-registro-panel-v2 PUERTO=55473 PLANES_SQL="$PWD/tests/fixtures/planes.sql" ./tests/correr.sh'
```

El segundo comando comprueba que la migración no fija contraseña ni concede a `PUBLIC` (el `NOLOGIN` de `CREATE ROLE`
no coincide con el patrón). El tercero corre la suite COMPLETA (los 14 `panel:` y el resto, para detectar regresiones en `50_roles`,
`94_roles_endurecidos`, `60_portal_estudio`, `99_aislamiento_por_tenant`, `00_carga`). Criterio: sale 0, ningún
`not ok`. Commit de la implementación:

```
git add -- migraciones/0021_portal_panel_reader.sql
git -c core.fsmonitor=false commit --only -m "Registro: login portal_panel_reader con su vista v_panel_tenants para el panel de staff (0021)" -m "Con la 0020 las vistas v_portal_* filtran por tenant y el panel que lista todos los tenants se queda sin filas. El panel lee ahora con un login propio de mínimo privilegio: solo SELECT de una vista de seis columnas sin datos personales, sin tablas base ni v_portal_*, sin TEMP, CREATE ni EXECUTE. LOGIN y clave los pone isla-control/init." -- migraciones/0021_portal_panel_reader.sql
```

## Tarea 2: init, compose y ejemplo de entorno — clave opcional de `portal_panel_reader`

Nada de esto depende de TLS ni de `pg_hba`: la clave la fija init por el socket con `peer`, igual que las demás, y los
tests no entran por la red (B1).

Archivos exactos:
- `tests/isla/10_compose.bats` (agregar al FINAL los tests de 2.a, tal cual).
- `tests/isla/20_arranque.bats` (un test nuevo, 2.b; solo `bats --count` local, lo corre el arquitecto).
- `tests/isla/helpers.bash` (2.c).
- `isla-control/init/control-init.sh` (2.d).
- `isla-control/docker-compose.prod.yml` (2.e).
- `isla-control/produccion.env.example` (2.f).

### 2.a Tests estáticos (agregar al final de `tests/isla/10_compose.bats`, tal cual)

El init corre de verdad (bash) con un `psql` falso que guarda la SQL que recibe: sin Postgres ni daemon. Son 6 tests.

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
  # La clave nunca viaja en la SQL ni en argv de psql (`! cmd` en medio de un test bats no falla: run + status).
  run grep -qF "$clave" "$sql" "$sql.llamadas"
  [ "$status" -eq 1 ]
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

### 2.b Test de arranque real (en `tests/isla/20_arranque.bats`; NO lo corre el constructor)

Agregarlo **inmediatamente después** del test `"init: un rol opcional sin clave queda NOLOGIN"` (`:172-178`), tal cual.
Va después de `"init: idempotente antes y después de aplicar las migraciones a mano con bin/migrar"` (`:150-170`), que ya
aplicó todas las migraciones (la 0021 incluida) con init corrido antes y después: este test depende de ese orden. **No
entra por ninguna red** (B1): usa `psql_db` (`docker exec … -U postgres`, `:15`) y `compose run --rm -T init`.

```bash
@test "init + 0021: portal_panel_reader conserva el LOGIN de init tras migrar, lee sólo v_panel_tenants y sin clave queda NOLOGIN" {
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
  # Re-correr init no le quita los privilegios que dio la 0021.
  [ "$(psql_db -d hefesto_registry -c "SELECT has_table_privilege('portal_panel_reader', 'registry.v_panel_tenants', 'SELECT')")" = t ]
}
```

No tiene rojo propio (es de integración: la funcionalidad la traen la Tarea 1 y 2.c–2.f); no fabricar un rojo
revirtiendo código. El constructor solo comprueba que el archivo parsea y que el conteo subió de 20 a 21.

### 2.c `tests/isla/helpers.bash`

En `escribir_env` (el `for v in …` está en `:30-31`), agregar `REGISTRO_PORTAL_PANEL_READER_PASSWORD` a la lista, después
de `REGISTRO_PORTAL_READER_PASSWORD`; y al comentario de `:28-29` sumar el compartido `pg_portal_panel_reader`. Así el
arranque real corre con el panel con clave.

### 2.d `isla-control/init/control-init.sh`

1. Cabecera (`:6-8`): agregar `portal_panel_reader` a la lista de roles del registro, como opcional (vacía = NOLOGIN).
2. `RESERVADOS` (`:30`): agregar ` portal_panel_reader` (antes de ` registry_admin`).
3. Tras `clave_valida REGISTRO_OPS_READER_PASSWORD 0 || true` (`:66`), exactamente:

```bash
# portal_panel_reader (0021, panel de staff del portal): login aparte del lector del portal. Nunca su misma clave ni la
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

4. En los dos `unnest(ARRAY[…])` (`:107` y `:110`): el arreglo pasa a
   `ARRAY['n8n_writer', 'portal_reader', 'ops_reader', 'registry_admin', 'portal_panel_reader']` (exactamente así; el
   test lo busca literal).
5. Tras `login_sql ops_reader REGISTRO_OPS_READER_PASSWORD` (`:115`): `login_sql portal_panel_reader REGISTRO_PORTAL_PANEL_READER_PASSWORD`.
6. `GRANT CONNECT` (`:141`): `GRANT CONNECT ON DATABASE :"registro_db" TO n8n_writer, portal_reader, ops_reader, registry_admin, portal_panel_reader;`
   (exactamente así).
7. El comentario de `:104-105` («los mismos que crean 0001 y 0005») suma «y 0021».

### 2.e `isla-control/docker-compose.prod.yml`

En `services.init.environment`, después de `REGISTRO_OPS_READER_PASSWORD` (`:111`), bajo el comentario existente de `:109`:
`REGISTRO_PORTAL_PANEL_READER_PASSWORD: ${REGISTRO_PORTAL_PANEL_READER_PASSWORD:-}` (misma sangría). Ningún otro servicio la recibe.

### 2.f `isla-control/produccion.env.example`

En «Secretos compartidos», después de `REGISTRO_PORTAL_READER_PASSWORD=` (`:47`) y antes del comentario de `pg_n8n_writer`
(`:48`), exactamente:

```
# pg_portal_panel_reader (opcional): rol portal_panel_reader (0021, lo crea init; vacía = NOLOGIN). El panel de staff
# del portal la recibe como REGISTRY_PANEL_PASSWORD. Distinta de pg_portal_reader (init se niega si se repite).
REGISTRO_PORTAL_PANEL_READER_PASSWORD=
```

y sumar `pg_portal_panel_reader` al comentario `make isla-secretos COMPARTIDO="…"` (`:45`), marcado «(opcional)».

### 2.g Rojo, verde y commits

Paso 1: agregar SOLO 2.a y 2.b (sin tocar init, compose, ejemplo ni helpers):

```
bash $S/verificar.sh panel-reader-v2 2 'bats --count tests/isla/10_compose.bats | grep -qx 33'
bash $S/verificar.sh panel-reader-v2 2 'bats --count tests/isla/20_arranque.bats | grep -qx 21'
bash $S/verificar.sh panel-reader-v2 2 --rojo 'bats --filter "init panel|compose panel" tests/isla/10_compose.bats'
```

Rojo esperado: fallan los 6 (init sin la variable, compose sin ella). `docker compose config` (setup_file) es estático: no
crea nada. Commit SOLO de tests:

```
git -c core.fsmonitor=false commit --only -m "Isla control: tests de la clave opcional de portal_panel_reader en init y compose (rojo)" -- tests/isla/10_compose.bats tests/isla/20_arranque.bats
```

Paso 2: implementar 2.c–2.f y verificar:

```
bash $S/verificar.sh panel-reader-v2 2 'make lint'
bash $S/verificar.sh panel-reader-v2 2 'bash -n isla-control/init/control-init.sh && bash -n tests/isla/helpers.bash'
bash $S/verificar.sh panel-reader-v2 2 'make test-isla'
bash $S/verificar.sh panel-reader-v2 2 'bats --count tests/isla/20_arranque.bats | grep -qx 21'
```

`make test-isla` corre `10_compose.bats` y `30_workflow_desplegar.bats` completos (estáticos; los tests que comparan con
`hefesto-bundle` o `hefesto-portal-integ` hacen `skip` si esos repos no están al lado). Criterio: sale 0, sin `not ok`.
Si un test AJENO a `panel` falla, escribir `bloqueo.md` con el error literal y parar (no tocar ese test). Commit:

```
git -c core.fsmonitor=false commit --only -m "Isla control: init fija la clave opcional de portal_panel_reader (vacía = NOLOGIN)" -m "El panel de staff del portal lee con su propio login (0021). init lo crea si falta, le pone la clave de REGISTRO_PORTAL_PANEL_READER_PASSWORD o lo deja NOLOGIN, y se niega a usar la clave del lector del portal o la de pruebas, antes de tocar la base." -- isla-control/init/control-init.sh isla-control/docker-compose.prod.yml isla-control/produccion.env.example tests/isla/helpers.bash
```

(El test de arranque 2.b se ejecuta de verdad solo en `make test-isla-arranque`, que corre el arquitecto.)

## Tarea 3: README — rol nuevo, contrato del portal y orden de despliegue

Archivo: `README.md` (solo documentación).

1. Tabla «Contenido» (`:12-38`): fila nueva de `migraciones/0021_portal_panel_reader.sql` después de la de 0020 (`:33`
   aprox.; una frase: login `portal_panel_reader` `NOLOGIN` hasta que init le da clave; `NOINHERIT … CONNECTION LIMIT 10`,
   solo lectura, `statement_timeout` 5 s; solo `SELECT` de `v_panel_tenants` (seis columnas, todos los tenants, sin datos
   personales); sin tablas base, `v_portal_*`, `TEMP`, `CREATE` ni `EXECUTE`). La fila `tests/*.bats` (`:36`): «299 tests»
   pasa a «313 tests» (299 + los 14 de `99_rol_panel.bats`; `00_carga.bats` solo cambia un número), y `README.md:47`
   (`make test   # contenedor desechable + 299 tests + …`): `299 tests` → `313 tests`. No debe quedar «299 tests» en el
   README.
2. «Qué cubre la suite» (`:416+`): fila `99_rol_panel.bats` (una línea de lo que prueba, incluido el recorrido dinámico de
   «ninguna otra tabla ni vista») y, en la de `00_carga.bats`, «12 vistas (8 del borrador + 3 de 0002 + 1 de 0004)» →
   «13 vistas (… + 1 de 0021)».
3. «Isla control (producción)» (`:199+`), donde se listan los roles y variables de init: `portal_panel_reader` y
   `REGISTRO_PORTAL_PANEL_READER_PASSWORD` en la tabla «Variables» (`:313+`): opcional, vacía = `NOLOGIN`, init rechaza la
   clave de `portal_reader` y la de pruebas del portal; fuente compartida `pg_portal_panel_reader`; en el portal es
   `REGISTRY_PANEL_PASSWORD`. Una línea: **la entrada de este rol por el puerto publicado y TLS no están en esta rama**
   (carril `registro-tls`); no escribir reglas de `pg_hba` en el README.
4. Sección nueva `## Panel de staff del portal (0021)` antes de `## Observaciones abiertas` (`:494`), con: el contrato
   (vista de seis columnas, sin filtro, solo `SELECT`), la nota para el portal de abajo y el orden de despliegue y el
   riesgo de orden de `bin/migrar` (Diagnóstico, punto 1).

Nota para el portal (dueño: dev-2c, `hefesto-portal`), tal cual para la sección:
- Conexión nueva `registry_panel`: mismo host/puerto/base que `registry`; usuario `portal_panel_reader`, clave
  `REGISTRY_PANEL_PASSWORD` (sops `pg_portal_panel_reader`), `search_path = registry` (también lo fija el rol).
- **Solo** `tenantsParaPanel` (panel `TenantsDelRegistro`, tras la VPN) usa `registry_panel` y lee `v_panel_tenants`:
  `select tenant_uuid, client_id, subdomain, status, plan_code, created_at from v_panel_tenants order by created_at desc limit 500`.
  El portal público sigue con `portal_reader` + contexto (0020).
- Sin clave (variable vacía): el rol está `NOLOGIN`, la conexión falla y el panel lista vacío (falla cerrado).
- La sesión es de solo lectura, `statement_timeout` de 5 s, `CONNECTION LIMIT 10`.
- Orden de despliegue: (1) portal adaptado desplegado; (2) secreto `pg_portal_panel_reader` en sops y `up` de la isla
  (init crea el rol y le pone la clave); (3) `bin/migrar aplicar` con la 0021 (después de la 0020); (4) el carril
  `registro-tls` integrado y desplegado, con la entrada de `portal_panel_reader` por el puerto publicado (sin eso el rol
  no puede conectarse aunque tenga clave). Hasta (4) el panel lista vacío, sin pérdida de datos.

Verificación y commit:

```
bash $S/verificar.sh panel-reader-v2 3 'grep -q "0021_portal_panel_reader" README.md && grep -q "^## Panel de staff del portal (0021)" README.md && grep -q "REGISTRO_PORTAL_PANEL_READER_PASSWORD" README.md && grep -q "99_rol_panel.bats" README.md && grep -q "313 tests" README.md && ! grep -q "299 tests" README.md && grep -q "registro-tls" README.md'
bash $S/verificar.sh panel-reader-v2 3 '! grep -nEi "hostssl|hostnossl|pg_hba.*portal_panel" README.md | grep -i panel'
bash $S/verificar.sh panel-reader-v2 3 'make lint'
git -c core.fsmonitor=false commit --only -m "Registro: README documenta portal_panel_reader, su vista y el contrato del panel del portal" -- README.md
```

## Verificación final

Desde la raíz del worktree, con el árbol limpio tras el último commit:

```
bash $S/verificar.sh panel-reader-v2 final 'make lint'
bash $S/verificar.sh panel-reader-v2 final 'make test-isla'
bash $S/verificar.sh panel-reader-v2 final '~/bin/carga-segura panel-v2 -- env CONTENEDOR=hefesto-registro-panel-v2 PUERTO=55473 PLANES_SQL="$PWD/tests/fixtures/planes.sql" ./tests/correr.sh'
bash $S/verificar.sh panel-reader-v2 final 'git fetch origin develop && ! git diff --name-only origin/develop...HEAD | grep -vE "^(migraciones/0021_portal_panel_reader\.sql|tests/99_rol_panel\.bats|tests/00_carga\.bats|tests/isla/(10_compose|20_arranque)\.bats|tests/isla/helpers\.bash|isla-control/init/control-init\.sh|isla-control/docker-compose\.prod\.yml|isla-control/produccion\.env\.example|README\.md)$"'
bash $S/verificar.sh panel-reader-v2 final 'git diff --name-only --diff-filter=DMR origin/develop...HEAD -- migraciones | wc -l | grep -qx 0'
bash $S/verificar.sh panel-reader-v2 final 'test -z "$(git status --porcelain)"'
bash $S/verificar.sh panel-reader-v2 final 'red-team-fuzzer --base origin/develop .'
bash $S/verificar.sh panel-reader-v2 final 'universal-pattern-detector --with-semgrep --base origin/develop .'
```

Salida esperada: todos en 0. El cuarto comando exige que el diff contra `origin/develop` toque SOLO las rutas permitidas
(sin salida del `grep -v`); el quinto, que ninguna migración existente se modifique, borre o renombre; los escáneres
(`red-team-fuzzer`, `universal-pattern-detector`) salen 0 (salida 1 = hallazgo alto: se corrige; no prueban ausencia de
vulnerabilidades). `git fetch` es de solo lectura. Las apariciones de `_PASSWORD` del diff están justificadas
(Tarea 2: init, compose, ejemplo vacío, helpers y tests de la isla); ningún valor real. La evidencia remota la registra
el arquitecto (ver «Solo arquitecto»).

## Docker permitido

Excepción acotada a este plan (el constructor no tiene Docker salvo esta sección). Se permite SOLO:

1. El contenedor desechable que levanta `tests/correr.sh`, con el nombre y puerto propios del carril:
   `CONTENEDOR=hefesto-registro-panel-v2` y `PUERTO=55473` (publicado solo en `127.0.0.1`, como hace el script), siempre
   invocado como `~/bin/carga-segura panel-v2 -- env CONTENEDOR=hefesto-registro-panel-v2 PUERTO=55473 PLANES_SQL="$PWD/tests/fixtures/planes.sql" [BATS_FILTRO=…] ./tests/correr.sh`.
   Dentro de esa corrida los tests usan `docker exec "$CONTENEDOR" psql …` y `docker rm -f "$CONTENEDOR"` (el `trap` del
   script): únicamente contra ese contenedor. Hace falta porque los tests bats del registro necesitan un Postgres 17 real
   (`tests/correr.sh:29-33`; los helpers hablan por `docker exec` al socket local) y no hay forma de probar
   migraciones, atributos de rol ni `has_table_privilege` sin él.
2. `docker compose --env-file <archivo> -f isla-control/docker-compose.prod.yml config`, que es lo que hacen
   `tests/isla/helpers.bash:43` (`config_json`) y `10_compose.bats` en su `setup_file` vía `make test-isla` y `bats
   tests/isla/10_compose.bats`: renderiza el compose sin daemon y no crea contenedores, redes ni volúmenes.

Prohibido incluso con esta sección: cualquier contenedor, red o volumen ajenos; `docker ps` para inspeccionar otros;
`docker system prune`, `docker volume prune`, `docker network prune`, `docker rm`/`docker kill`/`docker stop` fuera del
nombre `hefesto-registro-panel-v2`; `docker compose up|run|exec|down`; `make test-isla-arranque` y `bats tests/isla/20_arranque.bats`
(arranque real con subredes `10.231.74.x/28`: lo corre el arquitecto); cambiar `PUERTO` o `CONTENEDOR`. Si el puerto
`55473` está ocupado o `correr.sh` falla por Docker: `bloqueo.md` con el error literal, sin rodeos.

## Prohibido

- Editar migraciones existentes (`migraciones/0001`–`0020`): `bin/migrar` guarda su checksum. No crear ninguna otra
  migración ni renumerar.
- Tocar `.github/` (no se agrega el job `isla`), `.githooks`, `bin/migrar`, `tests/fixtures/`, `tests/correr.sh`,
  `tests/helpers.bash`, `Makefile`, `isla-control/db/` (incluido `pg_hba.conf`), `isla-control/pgproxy/`,
  `isla-control/puerta/`, `tests/isla/30_workflow_desplegar.bats`, `tests/isla/compose.prueba.yml`, el plan, los tests de
  aceptación para «hacerlos pasar» y la skill del arquitecto. Si un test del plan falla por una razón que el plan no
  previó, diagnosticarlo y reportarlo en `bloqueo.md`, no ajustarlo.
- Escribir reglas, borradores o ejemplos de `pg_hba` (`host`, `hostssl`, `local … reject`) en código, tests o README:
  son del carril `registro-tls` (B1 de la crítica).
- Push, merge, rebase, cherry-pick, cambio de rama, PR, `gh`, `git stash`, `git reset`, `git checkout -- <ruta>`.
- Editar a mano `verificacion.txt` (lo escribe solo `verificar.sh`; es de solo anexar) y su espejo. Si tiene un bloque
  `VERIFICAR inicio` sin su `fin`: ver «Datos de cliente: no».
- Docker fuera de lo que permite «Docker permitido»; exportar o fijar variables `CARGA_*`; leer `.env`, secretos, entorno
  o credenciales de otros repos, contenedores o sesiones; inspeccionar procesos ajenos (`ps e`, `/proc/*/environ`).
- Contraseñas reales, claves o connection strings en cualquier archivo; imprimir el valor de una clave en un mensaje.
- Atribución a IA en commits (`Co-Authored-By` o similar).

## Fuera de alcance

- La conexión `registry_panel` en el portal y el cambio de `tenantsParaPanel` a `v_panel_tenants` (carril posterior de
  dev-2c, `hefesto-portal`).
- Aplicación en producción de la 0021 (dev-71, con `bin/migrar`), `up` de la isla y cualquier merge o release.
- Cargar el secreto `pg_portal_panel_reader` en sops / `infra-contabo` (dev-71) y el plan
  `~/ai-worktrees/infra-contabo-panel-reader/.superpowers/minimax/registro-panel-reader/plan.md` (su texto nombra una
  «migración 0020» para el rol: es la **0021**).
- TLS, `pg_hba.conf`, `hostssl`, `pgproxy`, la entrada por red de `portal_panel_reader` y los tests de conexión
  publicada: carril `registro-tls` (su plan y su anexo manda; el test de ese carril para `portal_panel_reader` seguirá en
  `skip` hasta que su rama tenga esta migración, y deberá referirla como 0021).
- Agregar el job `isla` al CI (decisión de CI aparte) y la rotación periódica de la clave del panel.
- La migración «0021» de `feature/mora-calendario` (nunca entró; si se reanuda, se renumera a 0022).

## Solo arquitecto

El constructor no hace nada de esto:
- Revisar `verificacion.txt` (rojos genuinos, verdes con exit 0) y el diff contra `origin/develop`.
- Correr `make test-isla-arranque` (Docker real, subredes `10.231.74.x/28`) para ejecutar de verdad el test «init + 0021»
  de `20_arranque.bats`, o registrar explícitamente que no corrió: la CI actual no ejecuta `tests/isla/`.
- Push de `feature/panel-reader-v2`, PR a `develop` (cuenta personal `buguenocesar92`, repo `Hefesto-spa/hefesto-registro`),
  espera del CI y evidencia remota con `ci-github.sh` sobre el commit publicado (`headRefOid` = `HEAD`, ningún check
  distinto de `pass`/`skipping`).
- Revisión de otra casa: Copilot cuenta 2 con `copilot2.sh` (zona sensible: roles y permisos de base de datos; la
  aprobación queda provisional hasta que la confirme otra casa, nunca Codex).
- Release a `main` cuando corresponda, verificar `behind_by=0` antes de fusionar, y avisar a dev-2c el SHA de `main` y el
  nombre de la variable de contraseña (`REGISTRO_PORTAL_PANEL_READER_PASSWORD` en la isla; `pg_portal_panel_reader` en
  sops; `REGISTRY_PANEL_PASSWORD` en el portal), y que el panel no conecta hasta que el carril `registro-tls` esté
  integrado y desplegado con la entrada de `portal_panel_reader`.
- Avisar a dev-71 del orden de aplicación (portal adaptado → secreto en sops y `up` → `bin/migrar aplicar`, 0020 → 0021
  → carril `registro-tls` integrado y desplegado) y de esa misma dependencia: hoy el `pg_hba.conf` de develop solo deja
  entrar por el socket (que es por donde llega `pgproxy`) a `portal_reader`.
- Cierre: informe en `~/Dev/reports/personal/hefesto-registro-panel-reader-v2.md` y aviso por Telegram solo con estado y nombres.

PLAN_LISTO
