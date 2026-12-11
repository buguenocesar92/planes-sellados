# Auditoría hefesto-registro — R1: el registro acota a `portal_reader` a un tenant (o prospecto)

**Verificación ajustada 2-dic: evidencia remota (gh pr checks) por protocolo del coordinador.**

- Rama: `fix/auditoria-rls-r2` (desde `origin/main` @ `8b69ea3`; el repo no tiene `develop` en el remoto).
- Worktree: `/home/cesar/ai-worktrees/hefesto-registro-auditoria-rls-r2`. Slug `auditoria-rls-r2`.
- Por qué `-r2` (autorizado por el coordinador, dev-8a): el carril `auditoria-rls`
  (`/home/cesar/ai-worktrees/hefesto-registro-auditoria-rls`, rama `fix/auditoria-rls`) quedó con un constructor
  detenido en la Tarea 2 y un `### VERIFICAR inicio tarea=2 rojo=0` sin su `fin` en `verificacion.txt` (línea 83). Ese
  worktree, su rama, su commit `325f4a1` y sus cambios sin commitear **no se tocan**. Este plan es el mismo (alcance,
  diseño y tests de aceptación idénticos); solo cambia cómo se verifica (sin docker en el Xeon, regla de César del 2-dic).
- Orden de integración del registro: **0020 (este) → 0021 `mora-calendario` → 0022 `panel-reader` → `registro-tls`**,
  cada uno rebasado sobre el anterior. Este carril es el primero: su base es `8b69ea3` y su PR va contra `main`.
- Hallazgo que cubre: **R1** del informe `~/Dev/reports/personal/auditoria-hefesto-hefesto-registro-20261201.md`
  («Sin RLS: `portal_reader` lee las filas de TODOS los tenants; el aislamiento depende solo del portal»).
  El informe lo marca MEDIA; el encargo lo trata como prioridad alta (fuga entre clientes).
- Fuera de este plan: R2 (datos personales en claro, lo lleva otra sesión), R3 y R4 (bajas, no imprescindibles para R1).
- Stack (leído, no asumido): PostgreSQL 17.11 (`tests/correr.sh:13`, imagen `postgres:17-alpine` por digest),
  migraciones SQL aplicadas por `bin/migrar` (una transacción por archivo, checksum por archivo), tests **bats 1.13**
  (`tests/*.bats`, helpers en `tests/helpers.bash`), `make lint` = shellcheck (+ sqlfluff si existe; aquí no está
  instalado). CI: `.github/workflows/ci.yml:25` (`make lint`) y `:31-32` (`PLANES_SQL=tests/fixtures/planes.sql ./tests/correr.sh`).
  No hay PHP, composer, PHPStan ni package.json en este repo.

## Diagnóstico

R1 **se confirma** en la base `8b69ea3`:

- `migraciones/0001_esquema.sql:810-811`: «El portal filtra por el tenant del usuario autenticado (Laravel). Si se
  quiere que la BD lo imponga, ver RLS al final (opcional).»
- `migraciones/0001_esquema.sql:812-857`: `v_portal_tenants` (`:812`), `v_portal_subscriptions` (`:819`),
  `v_portal_provisioning` (`:829`), `v_portal_payments` (`:836`), `v_portal_addons` (`:841`), `v_portal_brand`
  (`:851`): **ninguna tiene filtro por tenant**. `v_portal_tenants` expone además `referral_code` (`:816`).
- `migraciones/0001_esquema.sql:898-900`: `GRANT SELECT` de esas vistas a `portal_reader`.
- `migraciones/0001_esquema.sql:915-925`: la RLS está solo comentada («OPCIONAL (fase 4B)»), no se activa.
- `migraciones/0002_portal_estudio.sql:27-29`: «la base no lo impone (RLS diferido a 4B)». Vistas sin filtro:
  `v_portal_prospects` (`:71-74`), `v_portal_one_time_charges` (`:79-84`), `v_portal_prospect_payments` (`:88-93`);
  GRANT a `portal_reader` en `:100` y a `n8n_writer, ops_reader` en `:102`.
- `migraciones/0011_endurecer_roles.sql:21-24` y `:50-59`: `security_barrier` en 10 vistas, **no** en
  `v_portal_prospects` ni `v_portal_one_time_charges` (porque entonces no filtraban). `:13` dejó `TEMP` fuera de
  `PUBLIC` (sin funciones «filtradoras» en `pg_temp`); `:38-40` dejó todos los roles `NOBYPASSRLS`.
- Catálogo, global por diseño y **sin dueño**: `v_portal_catalog_plans` (`0001:846-849`) y
  `v_portal_catalog_addons` (`0004:31-35`). No se tocan.
- `README.md:491-495` («`portal_reader` ve todas las filas…») y `README.md:625-640` («Propuesta (no activada): RLS
  por tenant para el portal») documentan el hueco y ya proponen la forma elegida aquí (opción «más simple», `:633-634`).
- Ninguna migración posterior a 0002/0004 redefine una vista `v_portal_*` (`grep -n VIEW migraciones/*.sql`): las
  definiciones vigentes son exactamente las de 0001/0002.

Cómo se conecta hoy el portal (repo `hefesto-portal`, `origin/develop` @ `7d02937`, solo lectura, no se toca aquí):

- `app/Registry/PgRegistryReader.php:282-291` (`delTenant`): las lecturas de tenant (`tenant` `:61`,
  `subscription` `:82`, `provisioning` `:106`, `payments` `:135`, `addons` `:154`, `brand` `:174` y la rama tenant de
  `oneTimeCharges` `:196`) ya corren **dentro de una transacción** con `select set_config('app.tenant_uuid', ?, true)`.
  Con este plan, esas lecturas siguen funcionando igual.
- `PgRegistryReader.php:216` (rama prospecto de `oneTimeCharges`) y `:229` (`prospectPayments`): **no fijan nada**.
  Con este plan devolverían cero filas hasta que el portal fije `app.prospect_uuid` (cambio de contrato, ver abajo).
- `PgRegistryReader.php:249` (`tenantsParaPanel`, usado por `app/Filament/Pages/TenantsDelRegistro.php:45`): lista
  **todos** los tenants por `portal_reader`. Con este plan devuelve cero filas. Es exactamente el acceso que R1 cierra;
  el panel necesita otra credencial (decisión de César, ver abajo).
- El propio portal ya dejó escrita la advertencia en `database/registry/politicas-rls.sql` (develop): RLS sobre
  tablas base obliga a dar a `portal_reader` `SELECT` sobre las tablas base (columnas que hoy no ve) y rompe el panel.

### Decisión de diseño: vistas con filtro por GUC (no RLS en tablas base)

Se elige **filtrar dentro de las vistas** (`WHERE … = nullif(current_setting('app.…', true), '')::uuid`, vistas
`security_barrier`), no `ENABLE ROW LEVEL SECURITY` + `security_invoker`:

1. RLS sobre las tablas base exige `GRANT SELECT` de `tenants`, `payments`, `prospects`, … a `portal_reader`
   (`security_invoker` evalúa los permisos con quien consulta). Eso **ensancha** lo que hoy ve el rol (RUT, correo y
   teléfono en `tenants`, contacto en `prospects`, `description`, `flow_*`) y rompe los tests de minimización
   (`tests/50_roles.bats:71-97`, `tests/60_portal_estudio.bats:76-83`). Las vistas ya son la lista blanca de columnas.
2. Con el filtro en la vista, **las tablas base no cambian**: los triggers de dinero (0009, 0013, 0016, 0018), la
   cadena de auditoría (0008) y lo que leen/escriben `registry_owner`, `n8n_writer`, `ops_reader`, `registry_admin` y
   `registry_seeder` quedan idénticos.
3. El filtro vale para **todos** los roles que lean la vista (falla cerrado): sin GUC, nadie ve filas de tenant o
   prospecto por `v_portal_*`. Nadie más que el portal las usa en producción: n8n lee tablas base (en
   `hefesto-bundle` solo dos tests, `tests/n8n/88_cobros_unicos_i.bats:54,65` y `93_estudio_cobro_i1.bats:71-72`,
   leen estas vistas como superusuario; ver «Avisos a otros dueños»).
4. `nullif(…, '')` evita que el valor vacío (lo que deja un `set_config(…, true)` al terminar la transacción) haga
   fallar la consulta: el vacío da `NULL` y cero filas. Un valor que no es uuid **sí** falla
   (`invalid input syntax for type uuid`): también es cerrado.
5. `security_barrier = true` en las nueve vistas con dueño: un predicado del que consulta no puede evaluarse antes que
   el filtro (no hay filtración por funciones con efectos laterales; además el rol no puede crear funciones: sin
   `CREATE` en `registry` ni `TEMP`, `0011:13`).

Límite honesto (va al README y al PR): el GUC lo fija quien tiene la sesión de `portal_reader`. La base cierra los
fallos de **lógica** del portal (consulta sin `where`, IDOR con un `charge_uuid`/`payment_uuid`/`tenant_uuid` ajeno
mientras el contexto es otro tenant, lectura en el contexto equivocado). **No** cierra el robo de la credencial ni una
inyección SQL que pueda llamar a `set_config` con otro uuid. Para eso haría falta un contexto firmado que la base
verifique o credenciales por tenant: fuera de alcance, decisión de César.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una cláusula `WHERE` en nueve vistas SQL y un helper de test;
  no hay jerarquía de clases, variantes ni acoplamiento que justifique un patrón (no hay 3 casos de código a
  abstraer, y la «abstracción» natural, una función SQL de contexto, obligaría a conceder `EXECUTE` a
  `portal_reader`, porque las funciones de una vista se comprueban contra quien consulta).

## Reglas para el constructor (valen para todas las tareas)

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. TDD estricto, con el rojo y el verde **en el CI
  remoto** (ver «Verificación remota y puntos de control»): primero el test **copiado tal cual** de este plan, en un
  commit que trae SOLO el test; el constructor se detiene en el punto de control; el orquestador empuja y registra el
  rojo; luego, en el tramo siguiente, lo mínimo, y el orquestador registra el verde.
- **En el Xeon no se corre la suite bats, `tests/correr.sh`, `make test`, `make test-isla*`, docker, podman ni
  `~/bin/carga-segura`** (regla de César, 2-dic). Localmente solo lo liviano que nombra cada tarea: `make lint`
  (shellcheck), `bash -n`, `bats --count <archivo>` (solo cuenta los tests: comprueba que el archivo parsea, no ejecuta
  nada) y `grep` estructurales.
- No exportar ni fijar variables `CARGA_*`.
- **Nunca editar migraciones ya existentes** (`migraciones/0001` a `0019`): `bin/migrar` guarda su checksum y una base
  real se negaría a migrar (`tests/00_carga.bats` lo prueba). El cambio va solo en la migración nueva `0020`.
- No tocar `.env`, `.githooks`, `isla-control/`, `.github/`, `bin/migrar`, `tests/fixtures/`.
- No editar este plan ni los tests de aceptación para hacerlos pasar. Única excepción: si **una fila del
  `setup_file`** de `tests/99_aislamiento_por_tenant.bats` choca con un CHECK o trigger que el plan no previó, se
  corrige solo ese dato de semilla (nunca un `@test` ni una aserción) y se explica en el mensaje de commit.
- Sin push, merge, rebase, cherry-pick ni cambio de rama. **El constructor no empuja ni abre PR**: lo hace el
  orquestador en los puntos de control. Commits locales por tarea con
  `git commit --only -- <rutas>`, mensajes en español con prefijo Conventional Commits (lo pide `CLAUDE.md` del repo),
  **sin** `Co-Authored-By` ni ninguna atribución a IA.
- Nada de credenciales en código, tests ni logs. `.superpowers/` no se versiona en este repo: no lo commitees.

## Verificación remota y puntos de control (protocolo del coordinador, 2-dic)

La evidencia de los tests contra Postgres es el CI de GitHub hospedado (`.github/workflows/ci.yml`, job `pruebas`:
`make lint` y luego `./tests/correr.sh` completo contra Postgres 17 en `ubuntu-latest`). `` es un marcador: el
orquestador lo reemplaza por el número del PR borrador y **re-sella** antes del primer `verificar.sh`. Comandos
literales (copiar tal cual; la compuerta indexa por tarea + comando literal):

- Rojo: `bash $S/verificar.sh auditoria-rls-r2 <N> --rojo 'gh pr checks 6 -R buguenocesar92/hefesto-registro --watch --interval 300'`
- Verde y final: `bash $S/verificar.sh auditoria-rls-r2 <N|final> 'gh pr checks 6 -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view 6 -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 6 -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`

El verde exige que el PR tenga como cabeza el `HEAD` local (headRefOid = HEAD) y que ningún check quede distinto de
`pass`/`skipping` (cancelados y pendientes no valen).

Reglas del orquestador en cada punto de control:
- Empujar con `git push` (sin `--force` salvo tras un rebase que el plan ordene; entonces `--force-with-lease`).
- Justo después del push, `gh pr checks` responde «no checks reported» y sale distinto de 0: **esperar a que aparezcan
  los checks** antes de correr `verificar.sh`. Ese mensaje no vale como rojo, ni un check pendiente: el rojo cuenta solo
  con checks registrados y terminados.
- Tras un rojo, abrir el log del job (`gh run view <id> --log-failed`) y confirmar que los `not ok` son los que el plan
  espera (no un error de sintaxis, un fallo de `make lint` que impida llegar a los tests, ni una imagen que no baja).
  Si no, el rojo no vale: se corrige y se vuelve a empujar.
- Tras un verde fallido, pasarle al constructor el extracto de `--log-failed` y relanzarlo en un tramo de corrección
  (nuevo commit, nuevo push, el mismo comando verde literal).

Tramos (el constructor se relanza por tramos; cada tramo termina en un punto de control):

| Tramo | Constructor | Orquestador | Run de CI |
|---|---|---|---|
| A | Tarea 1 (1.a helper + 1.b test, un commit) y Tarea 2 (2.a–2.d, un commit). Solo tests. Locales livianos. **PUNTO DE CONTROL 1.** | Empuja la rama, abre el PR borrador contra `main`, reemplaza ``, re-sella, espera los checks y registra el rojo de las Tareas 1 y 2 (mismo literal, dos entradas). | 1 (rojo) |
| B | Tarea 1 (1.c migración, un commit) y Tarea 3 (README). Locales livianos. **PUNTO DE CONTROL 2.** | Empuja, espera los checks y registra el verde de las Tareas 1 y 2, y la verificación final. | 1 (verde) |

Por qué juntas: con la suite completa en CI, el verde de la Tarea 1 sin la Tarea 2 es imposible (los tests de 50/60/94/97
fallan por diseño en cuanto existe 0020), y el rojo de las dos se ve en el mismo run. Previstos: **2 runs** (más uno por
cada tramo de corrección).

## Tarea 1: migración 0020 — las nueve vistas con dueño filtran por `app.tenant_uuid` / `app.prospect_uuid`

Archivos:
- `tests/helpers.bash` (agregar el helper `sql_portal`, al final del archivo).
- `tests/99_aislamiento_por_tenant.bats` (nuevo, copiado tal cual).
- `migraciones/0020_aislamiento_portal_por_tenant.sql` (nuevo).

### 1.a Helper (agregar al final de `tests/helpers.bash`, tal cual)

```bash

# sql_portal <tenant_uuid> <prospect_uuid> <sentencia>: como portal_reader, dentro de UNA transacción con
# app.tenant_uuid y app.prospect_uuid fijados por SET LOCAL (lo mismo que hace PgRegistryReader del portal con
# set_config(..., true)). Pasar '' deja el parámetro vacío (equivale a no fijarlo: las vistas no devuelven filas).
sql_portal() {
  psql_como portal_reader <<SQL
BEGIN;
SET LOCAL app.tenant_uuid = '$1';
SET LOCAL app.prospect_uuid = '$2';
$3;
COMMIT;
SQL
}
```

(`psql_como` ya pasa `-q`, así que `BEGIN`/`SET`/`COMMIT` no imprimen nada: la salida es solo la del `SELECT`.)

### 1.b Test de aceptación (nuevo `tests/99_aislamiento_por_tenant.bats`, copiar tal cual)

Modelo de estilo: `tests/60_portal_estudio.bats` (semilla con `psql_como n8n_writer <<SQL`, `uuid_de`) y
`tests/94_roles_endurecidos.bats:61-66` (comprobación de `security_barrier`).

```bash
#!/usr/bin/env bats
# Migración 0020 (auditoría 2026-12-01, R1): la base, y no solo el portal, acota a portal_reader a un tenant o
# a un prospecto. Las nueve vistas v_portal_* con dueño filtran por app.tenant_uuid / app.prospect_uuid
# (set_config(..., true) por transacción); sin fijarlos no devuelven filas. El catálogo sigue global, las
# tablas base y los demás roles no cambian, y los guardianes del dinero y la cadena de auditoría siguen.

load helpers

setup_file() {
  load helpers
  reiniciar_bd
  sembrar_planes
  sql_dueno "UPDATE plans SET is_active = true WHERE code = 'basico';" >/dev/null
  crear_tenant aisla001 aisla-uno >/dev/null
  crear_tenant aisla002 aisla-dos >/dev/null
  psql_como n8n_writer >/dev/null <<SQL
INSERT INTO subscriptions (tenant_id, plan_id)
  SELECT id, plan_id FROM tenants WHERE client_id IN ('aisla001', 'aisla002');
INSERT INTO payments (tenant_id, kind, commerce_order, amount) VALUES
  ((SELECT id FROM tenants WHERE client_id = 'aisla001'), 'subscription', 'aisla001-subscription-0a1b2c3d', 19990),
  ((SELECT id FROM tenants WHERE client_id = 'aisla002'), 'subscription', 'aisla002-subscription-0a1b2c3d', 19990);
INSERT INTO tenant_brand (tenant_id, display_name, sender_name, primary_color) VALUES
  ((SELECT id FROM tenants WHERE client_id = 'aisla001'), 'Marca Uno', 'Uno', '#1a2b3c'),
  ((SELECT id FROM tenants WHERE client_id = 'aisla002'), 'Marca Dos', 'Dos', '#3c2b1a');
INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key) VALUES
  ((SELECT id FROM tenants WHERE client_id = 'aisla001'), 'provision', 'provision:aisla001'),
  ((SELECT id FROM tenants WHERE client_id = 'aisla002'), 'provision', 'provision:aisla002');
INSERT INTO provisioning_steps (tenant_id, run_id, step, seq) VALUES
  ((SELECT id FROM tenants WHERE client_id = 'aisla001'),
   (SELECT id FROM provisioning_runs WHERE idempotency_key = 'provision:aisla001'), 'dns.records', 1),
  ((SELECT id FROM tenants WHERE client_id = 'aisla002'),
   (SELECT id FROM provisioning_runs WHERE idempotency_key = 'provision:aisla002'), 'dns.records', 1);
INSERT INTO prospects (order_ref, contact_email, display_name) VALUES
  ('p0000000a1', 'ana@example.cl', 'Ana Prospecto'),
  ('p0000000b2', 'beto@example.cl', 'Beto Prospecto');
INSERT INTO one_time_charges (tenant_id, prospect_id, kind, description, total_amount, deposit_amount, status) VALUES
  (NULL, (SELECT id FROM prospects WHERE order_ref = 'p0000000a1'), 'studio_project', 'Landing A', 300000, 150000, 'deposit_pending'),
  (NULL, (SELECT id FROM prospects WHERE order_ref = 'p0000000b2'), 'customization_package', 'Paquete B', 100000, 50000, 'deposit_pending'),
  ((SELECT id FROM tenants WHERE client_id = 'aisla001'), NULL, 'setup', 'Puesta en marcha aisla001', 200000, 100000, 'quoted'),
  ((SELECT id FROM tenants WHERE client_id = 'aisla002'), NULL, 'setup', 'Puesta en marcha aisla002', 200000, 100000, 'quoted');
INSERT INTO payments (prospect_id, one_time_charge_id, kind, commerce_order, amount) VALUES
  ((SELECT id FROM prospects WHERE order_ref = 'p0000000a1'), (SELECT id FROM one_time_charges WHERE description = 'Landing A'),
   'deposit', 'p0000000a1-deposit-0a1b2c3d', 150000),
  ((SELECT id FROM prospects WHERE order_ref = 'p0000000b2'), (SELECT id FROM one_time_charges WHERE description = 'Paquete B'),
   'deposit', 'p0000000b2-deposit-0a1b2c3d', 50000);
SQL
}

VISTAS_CON_DUENO="v_portal_tenants v_portal_subscriptions v_portal_provisioning v_portal_payments v_portal_addons
                  v_portal_brand v_portal_prospects v_portal_one_time_charges v_portal_prospect_payments"
VISTAS_DE_TENANT="v_portal_tenants v_portal_subscriptions v_portal_provisioning v_portal_payments v_portal_brand"

uuid_tenant() { sql "SELECT uuid FROM registry.tenants WHERE client_id = '$1'"; }
uuid_prospecto() { sql "SELECT uuid FROM registry.prospects WHERE order_ref = '$1'"; }

@test "aislamiento: la semilla tiene filas de dos tenants y dos prospectos (los demás tests no son vacíos por construcción)" {
  run sql "SELECT (SELECT count(*) FROM registry.tenants) || ':' || (SELECT count(*) FROM registry.prospects) || ':' ||
                  (SELECT count(*) FROM registry.payments) || ':' || (SELECT count(*) FROM registry.one_time_charges)"
  pasa
  [ "$output" = "2:2:4:4" ]
}

@test "aislamiento: sin app.tenant_uuid fijado, portal_reader no ve filas de ningún tenant ni prospecto" {
  for v in $VISTAS_CON_DUENO; do
    run sql_como portal_reader "SELECT count(*) FROM $v"
    pasa
    [ "$output" -eq 0 ] || { echo "$v devolvió $output filas sin tenant fijado" >&2; return 1; }
  done
}

@test "aislamiento: con el parámetro vacío (lo que queda tras una transacción anterior) tampoco ve nada" {
  run psql_como portal_reader <<SQL
BEGIN;
SET LOCAL app.tenant_uuid = '$(uuid_tenant aisla001)';
SET LOCAL app.prospect_uuid = '$(uuid_prospecto p0000000a1)';
COMMIT;
SELECT (SELECT count(*) FROM v_portal_tenants) + (SELECT count(*) FROM v_portal_prospects)
     + (SELECT count(*) FROM v_portal_one_time_charges);
SQL
  pasa
  [ "$output" -eq 0 ]
  for v in $VISTAS_CON_DUENO; do
    run sql_portal '' '' "SELECT count(*) FROM $v"
    pasa
    [ "$output" -eq 0 ] || { echo "$v devolvió $output filas con el parámetro vacío" >&2; return 1; }
  done
}

@test "aislamiento: con un tenant fijado, cada vista de tenant devuelve solo sus filas (también si la consulta pide las del otro)" {
  local a b
  a="$(uuid_tenant aisla001)"
  b="$(uuid_tenant aisla002)"
  for par in "$a:$b" "$b:$a"; do
    local propio="${par%%:*}" ajeno="${par##*:}"
    for v in $VISTAS_DE_TENANT; do
      run sql_portal "$propio" '' "SELECT count(*) FILTER (WHERE tenant_uuid = '$propio') || ':' ||
                                          count(*) FILTER (WHERE tenant_uuid IS DISTINCT FROM '$propio') FROM $v"
      pasa
      [[ "$output" =~ ^[1-9][0-9]*:0$ ]] || { echo "$v con tenant $propio: $output" >&2; return 1; }
      # IDOR: el portal pide por error las filas del otro tenant con este contexto.
      run sql_portal "$propio" '' "SELECT count(*) FROM $v WHERE tenant_uuid = '$ajeno'"
      pasa
      [ "$output" -eq 0 ] || { echo "$v filtró filas de $ajeno con el contexto de $propio" >&2; return 1; }
    done
    run sql_portal "$propio" '' "SELECT string_agg(coalesce(tenant_uuid::text, '-'), ',') FROM v_portal_one_time_charges"
    pasa
    [ "$output" = "$propio" ]
    run sql_portal "$propio" '' "SELECT (SELECT count(*) FROM v_portal_prospects) + (SELECT count(*) FROM v_portal_prospect_payments)"
    pasa
    [ "$output" -eq 0 ]
  done
  run sql_portal "$a" '' "SELECT client_id FROM v_portal_tenants"
  [ "$output" = "aisla001" ]
  run sql_portal "$b" '' "SELECT client_id FROM v_portal_tenants"
  [ "$output" = "aisla002" ]
}

@test "aislamiento: con un prospecto fijado ve solo su prospecto, su cobro y sus pagos; nada de tenants" {
  local pa pb
  pa="$(uuid_prospecto p0000000a1)"
  pb="$(uuid_prospecto p0000000b2)"
  run sql_portal '' "$pa" "SELECT string_agg(order_ref, ',') FROM v_portal_prospects"
  pasa
  [ "$output" = "p0000000a1" ]
  run sql_portal '' "$pa" "SELECT count(*) FILTER (WHERE prospect_uuid = '$pa') || ':' ||
                                  count(*) FILTER (WHERE prospect_uuid IS DISTINCT FROM '$pa') FROM v_portal_one_time_charges"
  pasa
  [ "$output" = "1:0" ]
  run sql_portal '' "$pa" "SELECT count(*) FILTER (WHERE prospect_uuid = '$pa') || ':' ||
                                  count(*) FILTER (WHERE prospect_uuid IS DISTINCT FROM '$pa') FROM v_portal_prospect_payments"
  pasa
  [ "$output" = "1:0" ]
  run sql_portal '' "$pa" "SELECT count(*) FROM v_portal_prospect_payments WHERE prospect_uuid = '$pb'"
  pasa
  [ "$output" -eq 0 ]
  for v in $VISTAS_DE_TENANT; do
    run sql_portal '' "$pa" "SELECT count(*) FROM $v"
    pasa
    [ "$output" -eq 0 ] || { echo "$v devolvió filas de tenant con contexto de prospecto" >&2; return 1; }
  done
}

@test "aislamiento: un valor que no es uuid hace fallar la consulta (cerrado, sin filas)" {
  run sql_portal 'no-es-un-uuid' '' "SELECT count(*) FROM v_portal_tenants"
  falla_con "invalid input syntax for type uuid"
  run sql_portal '' 'no-es-un-uuid' "SELECT count(*) FROM v_portal_prospects"
  falla_con "invalid input syntax for type uuid"
}

@test "aislamiento: el catálogo (planes y complementos) sigue siendo global, sin tenant fijado" {
  for v in v_portal_catalog_plans v_portal_catalog_addons; do
    run sql_como portal_reader "SELECT count(*) FROM $v"
    pasa
    [ "$output" -eq "$(sql "SELECT count(*) FROM registry.$v")" ] || { echo "$v distinto sin tenant: $output" >&2; return 1; }
  done
  run sql_como portal_reader "SELECT count(*) FROM v_portal_catalog_plans"
  [ "$output" -ge 1 ]
}

@test "aislamiento: el dueño, n8n_writer, ops_reader y el runner siguen como antes" {
  run sql_dueno "SELECT count(*) FROM tenants"
  pasa
  [ "$output" -eq 2 ]
  run sql_como n8n_writer "SELECT count(*) FROM payments"
  pasa
  [ "$output" -eq 4 ]
  run sql_como ops_reader "SELECT count(*) FROM payments"
  pasa
  [ "$output" -eq 4 ]
  run "$RAIZ/bin/migrar" estado
  pasa
  [[ "$output" == *"aplicada   0020_aislamiento_portal_por_tenant"* ]]
  run "$RAIZ/bin/migrar" aplicar
  pasa
  [[ "$output" == *"0 migración(es) aplicada(s)"* ]]
}

@test "aislamiento: las nueve vistas con dueño son security_barrier, filtran por los parámetros y portal_reader sigue solo con SELECT de vistas" {
  for v in $VISTAS_CON_DUENO; do
    run sql "SELECT coalesce('security_barrier=true' = ANY (reloptions), false) FROM pg_class WHERE oid = 'registry.$v'::regclass"
    [ "$output" = "t" ] || { echo "$v sin security_barrier" >&2; return 1; }
    run sql "SELECT pg_get_viewdef('registry.$v'::regclass) ~ 'app\.(tenant|prospect)_uuid'"
    [ "$output" = "t" ] || { echo "$v sin filtro por app.tenant_uuid/app.prospect_uuid" >&2; return 1; }
    run sql "SELECT has_table_privilege('portal_reader', 'registry.$v', 'SELECT') || ':' ||
                    has_table_privilege('portal_reader', 'registry.$v', 'INSERT, UPDATE, DELETE, TRUNCATE, REFERENCES, TRIGGER')"
    [ "$output" = "true:false" ] || { echo "privilegios inesperados en $v: $output" >&2; return 1; }
  done
  # Sin GRANT nuevo sobre tablas base (ni por columna) y sin RLS activada en ellas.
  run sql "SELECT count(*) FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
           WHERE n.nspname = 'registry' AND c.relkind = 'r'
             AND (has_any_column_privilege('portal_reader', c.oid, 'SELECT') OR c.relrowsecurity)"
  pasa
  [ "$output" -eq 0 ]
}

@test "aislamiento: los guardianes del dinero y la cadena de auditoría siguen intactos" {
  run sql_como n8n_writer "UPDATE payments SET amount = 1 WHERE commerce_order = 'aisla001-subscription-0a1b2c3d'"
  falla_con "payments: amount es inmutable"
  run sql_como n8n_writer "INSERT INTO audit_log (actor_type, action) VALUES ('n8n', 'aislamiento.test')"
  pasa
  run sql "SELECT count(*) FROM registry.audit_log_verify()"
  pasa
  [ "$output" -eq 0 ]
}
```

### 1.c Migración (nuevo `migraciones/0020_aislamiento_portal_por_tenant.sql`)

Requisitos exactos (el constructor redacta la cabecera; el SQL de las vistas es este):

- Cabecera de comentario en español, al estilo de `0011`/`0018`: origen (auditoría 2026-12-01, R1), qué cierra,
  por qué vistas filtradas y no RLS de tablas base (los cinco puntos de «Decisión de diseño», resumidos), el límite
  honesto (el GUC lo fija quien tiene la sesión) y **el contrato del portal** (ver «Cambio de contrato» abajo).
- `SET ROLE registry_owner;` + `SET search_path = registry;` al inicio y `RESET ROLE;` al final (como `0002:31-32,97`).
- `CREATE OR REPLACE VIEW … WITH (security_barrier = true) AS …` para las nueve vistas. **El `WITH` es obligatorio en
  las nueve**: `CREATE OR REPLACE VIEW` reemplaza las opciones de la vista, y sin él se perdería el
  `security_barrier` que puso 0011. Las columnas (nombre, orden, tipo y expresión) quedan **idénticas** a 0001/0002;
  lo único nuevo es el `WHERE`. Los GRANT existentes se conservan con `CREATE OR REPLACE` (no repetirlos, no agregar
  ninguno). No crear funciones, roles, políticas ni `ENABLE ROW LEVEL SECURITY`. No tocar `v_portal_catalog_plans`,
  `v_portal_catalog_addons` ni `v_ops_tenants_host`.

```sql
CREATE OR REPLACE VIEW v_portal_tenants WITH (security_barrier = true) AS
SELECT t.uuid AS tenant_uuid, t.client_id, t.subdomain, t.status, t.is_internal,
       p.code AS plan_code, p.name AS plan_name, t.template_version,
       t.provisioned_at, t.suspended_at, t.hibernated_at, t.cancelled_at, t.delete_scheduled_at,
       t.referral_code, t.created_at
FROM tenants t JOIN plans p ON p.id = t.plan_id
WHERE t.uuid = nullif(current_setting('app.tenant_uuid', true), '')::uuid;

CREATE OR REPLACE VIEW v_portal_subscriptions WITH (security_barrier = true) AS
SELECT s.uuid AS subscription_uuid, t.uuid AS tenant_uuid, s.status, p.code AS plan_code,
       pp.code AS pending_plan_code, s.trial_ends_at, s.current_period_end AS next_charge_at,
       s.grace_until, s.card_registered
FROM subscriptions s
JOIN tenants t ON t.id = s.tenant_id
JOIN plans p ON p.id = s.plan_id
LEFT JOIN plans pp ON pp.id = s.pending_plan_id
WHERE t.uuid = nullif(current_setting('app.tenant_uuid', true), '')::uuid;

CREATE OR REPLACE VIEW v_portal_provisioning WITH (security_barrier = true) AS
SELECT t.uuid AS tenant_uuid, r.uuid AS run_uuid, r.kind, r.status AS run_status,
       s.seq, s.step, s.status AS step_status, s.started_at, s.finished_at
FROM provisioning_steps s
JOIN provisioning_runs r ON r.id = s.run_id
JOIN tenants t ON t.id = s.tenant_id
WHERE t.uuid = nullif(current_setting('app.tenant_uuid', true), '')::uuid;

CREATE OR REPLACE VIEW v_portal_payments WITH (security_barrier = true) AS
SELECT py.uuid AS payment_uuid, t.uuid AS tenant_uuid, py.kind, py.status, py.amount, py.currency,
       py.paid_at, py.created_at
FROM payments py JOIN tenants t ON t.id = py.tenant_id
WHERE t.uuid = nullif(current_setting('app.tenant_uuid', true), '')::uuid;

CREATE OR REPLACE VIEW v_portal_addons WITH (security_barrier = true) AS
SELECT ta.uuid AS tenant_addon_uuid, t.uuid AS tenant_uuid, a.code AS addon_code, a.name,
       ta.status, ta.quantity, ta.price, ta.currency, ta.activated_at
FROM tenant_addons ta JOIN tenants t ON t.id = ta.tenant_id JOIN addons a ON a.id = ta.addon_id
WHERE t.uuid = nullif(current_setting('app.tenant_uuid', true), '')::uuid;

CREATE OR REPLACE VIEW v_portal_brand WITH (security_barrier = true) AS
SELECT t.uuid AS tenant_uuid, b.display_name, b.primary_color, b.secondary_color,
       b.logo_object_key, b.favicon_object_key, b.sender_name, b.version, b.applied_version
FROM tenant_brand b JOIN tenants t ON t.id = b.tenant_id
WHERE t.uuid = nullif(current_setting('app.tenant_uuid', true), '')::uuid;

CREATE OR REPLACE VIEW v_portal_prospects WITH (security_barrier = true) AS
SELECT pr.uuid AS prospect_uuid, pr.order_ref, t.uuid AS converted_tenant_uuid, pr.purge_after
FROM prospects pr
LEFT JOIN tenants t ON t.id = pr.converted_tenant_id
WHERE pr.uuid = nullif(current_setting('app.prospect_uuid', true), '')::uuid;

CREATE OR REPLACE VIEW v_portal_one_time_charges WITH (security_barrier = true) AS
SELECT c.uuid AS charge_uuid, t.uuid AS tenant_uuid, pr.uuid AS prospect_uuid,
       c.kind, c.status, c.total_amount, c.deposit_amount, c.currency, c.created_at
FROM one_time_charges c
LEFT JOIN tenants t ON t.id = c.tenant_id
LEFT JOIN prospects pr ON pr.id = c.prospect_id
WHERE t.uuid = nullif(current_setting('app.tenant_uuid', true), '')::uuid
   OR pr.uuid = nullif(current_setting('app.prospect_uuid', true), '')::uuid;

CREATE OR REPLACE VIEW v_portal_prospect_payments WITH (security_barrier = true) AS
SELECT py.uuid AS payment_uuid, pr.uuid AS prospect_uuid, c.uuid AS charge_uuid,
       py.kind, py.status, py.amount, py.currency, py.paid_at, py.created_at
FROM payments py
JOIN prospects pr ON pr.id = py.prospect_id
LEFT JOIN one_time_charges c ON c.id = py.one_time_charge_id
WHERE pr.uuid = nullif(current_setting('app.prospect_uuid', true), '')::uuid;
```

Si `CREATE OR REPLACE VIEW` falla con «cannot change name/data type of view column», es que una columna no quedó
idéntica: compararla con `0001:812-857` / `0002:71-93` y corregir la migración (nunca con `DROP VIEW`: perdería los
GRANT y rompería a quien dependa de la vista).

Referencia permitida para 1.c: la rama `fix/auditoria-rls` tiene en `325f4a1` una `0020` que pasó los 10 tests
`aislamiento:` el 2-dic (`verificacion.txt` del carril anterior). Se puede partir de
`git show 325f4a1:migraciones/0020_aislamiento_portal_por_tenant.sql` comprobando que cumple 1.c punto por punto. **El
test y el helper NO se toman de ese commit**: se copian de 1.a/1.b de este plan (ese commit cambió una aserción de 1.b,
`-eq` por `=`, y eso no está permitido).

### Comandos de verificación (Tarea 1)

**Tramo A — el constructor** escribe 1.a y 1.b (todavía sin migración) y corre solo lo liviano:

```
bash $S/verificar.sh auditoria-rls-r2 1 'make lint'
bash $S/verificar.sh auditoria-rls-r2 1 'bats --count tests/99_aislamiento_por_tenant.bats'
```

(`bats --count` debe imprimir `10`.) Commit SOLO del test:

```
git commit --only -- tests/99_aislamiento_por_tenant.bats tests/helpers.bash \
  -m "test(registro): las vistas del portal deben filtrar por app.tenant_uuid y app.prospect_uuid (rojo de 0020)" \
  -m "Auditoría 2026-12-01, R1: el test fija que sin contexto portal_reader no ve filas y que cada tenant o prospecto ve solo lo suyo. Falla hasta que exista 0020."
```

Luego sigue con la parte de tests de la Tarea 2 (abajo) y se detiene en el **PUNTO DE CONTROL 1**.

**Orquestador — rojo** (tras el push del tramo A y con los checks ya registrados):

```
bash $S/verificar.sh auditoria-rls-r2 1 --rojo 'gh pr checks 6 -R buguenocesar92/hefesto-registro --watch --interval 300'
```

Rojo esperado en el log del job `pruebas`: fallan al menos «sin app.tenant_uuid fijado…», «con un tenant fijado…»,
«con un prospecto fijado…», «un valor que no es uuid…», «el dueño… y el runner…» (0020 no existe) y «las nueve
vistas…» (prospects y one_time_charges sin `security_barrier`).

**Tramo B — el constructor** crea la migración (1.c) y corre solo lo liviano:

```
bash $S/verificar.sh auditoria-rls-r2 1 'make lint'
bash $S/verificar.sh auditoria-rls-r2 1 '! grep -vE "^[[:space:]]*--" migraciones/0020_aislamiento_portal_por_tenant.sql | grep -nEi "drop |grant |revoke |create (or replace )?function|create policy|row level security"'
bash $S/verificar.sh auditoria-rls-r2 1 'test "$(grep -ciE "with \(security_barrier = true\)" migraciones/0020_aislamiento_portal_por_tenant.sql)" -ge 9'
```

Commit:
```
git commit --only -- migraciones/0020_aislamiento_portal_por_tenant.sql \
  -m "security(registro): las vistas del portal filtran por app.tenant_uuid y app.prospect_uuid (0020)" \
  -m "Auditoría 2026-12-01, R1: portal_reader leía las filas de todos los tenants y el aislamiento dependía solo del portal. Ahora la base lo impone en las nueve vistas con dueño (security_barrier, falla cerrado sin parámetro). Sin RLS en tablas base para no darle a portal_reader columnas con datos personales."
```

**Orquestador — verde** (tras el push del tramo B):

```
bash $S/verificar.sh auditoria-rls-r2 1 'gh pr checks 6 -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view 6 -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 6 -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Criterios de aceptación (sin cambios): los 10 tests `aislamiento:` en verde (en el log del job); `make lint` en verde;
la migración no contiene `DROP`, `GRANT`, `REVOKE`, `CREATE FUNCTION`, `CREATE POLICY` ni `ROW LEVEL SECURITY` fuera
de comentarios; las nueve vistas con `security_barrier`.

## Tarea 2: los tests existentes leen las vistas con el contexto fijado (nuevo contrato)

Tras la Tarea 1, estos tests existentes **fallan por diseño** (leían filas sin contexto). Se adaptan al contrato nuevo
usando `sql_portal`; ninguna aserción se debilita (los valores esperados son los mismos) y se agrega la comprobación de
que sin contexto no hay filas donde aplica.

Archivos: `tests/50_roles.bats`, `tests/60_portal_estudio.bats`, `tests/94_roles_endurecidos.bats`,
`tests/97_minimizacion_y_congelamiento.bats`.

### 2.a `tests/50_roles.bats:59-69` — reemplazar el test completo por:

```bash
@test "portal_reader: lee todas las vistas v_portal_*" {
  for v in v_portal_tenants v_portal_subscriptions v_portal_provisioning v_portal_payments \
           v_portal_addons v_portal_catalog_plans v_portal_brand \
           v_portal_prospects v_portal_one_time_charges v_portal_prospect_payments \
           v_portal_catalog_addons; do
    run sql_como portal_reader "SELECT count(*) FROM $v"
    pasa || { echo "no pudo leer $v" >&2; return 1; }
  done
  # Desde 0020 las vistas con dueño filtran por app.tenant_uuid: sin fijarlo no hay filas.
  run sql_como portal_reader "SELECT count(*) FROM v_portal_tenants"
  pasa
  [ "$output" -eq 0 ]
  run sql_portal "$(sql "SELECT uuid FROM registry.tenants WHERE client_id = 'roles1'")" '' "SELECT client_id FROM v_portal_tenants"
  pasa
  [ "$output" = "roles1" ]
}
```

### 2.b `tests/94_roles_endurecidos.bats:67-69` — reemplazar las tres líneas

```bash
  run sql_como portal_reader "SELECT client_id FROM v_portal_tenants"
  pasa
  [ "$output" = "rol0001" ]
```

por:

```bash
  run sql_portal "$(sql "SELECT uuid FROM registry.tenants WHERE client_id = 'rol0001'")" '' "SELECT client_id FROM v_portal_tenants"
  pasa
  [ "$output" = "rol0001" ]
```

### 2.c `tests/97_minimizacion_y_congelamiento.bats:106-108` — reemplazar

```bash
  run sql_como portal_reader "SELECT display_name FROM v_portal_brand"
```

por:

```bash
  run sql_portal "$(sql "SELECT uuid FROM registry.tenants WHERE client_id = 'minim001'")" '' "SELECT display_name FROM v_portal_brand"
```

(las dos líneas siguientes, `pasa` y `[ "$output" = "Panadería Ana" ]`, quedan igual).

### 2.d `tests/60_portal_estudio.bats` — reemplazar los cinco tests de las líneas 85-166 por estos (mismo orden):

```bash
@test "estudio: el pago de un prospecto aparece por su prospect_uuid, con el cobro al que pertenece" {
  local ua ut ca
  ua="$(uuid_de prospects "order_ref = 'p0000000aa'")"
  ut="$(uuid_de tenants "client_id = 'estudio1'")"
  ca="$(uuid_de one_time_charges "description = 'Landing para Ana'")"
  run sql_portal '' "$ua" "SELECT kind || ':' || status || ':' || amount || ':' || currency || ':' || charge_uuid || ':' || (paid_at IS NOT NULL)
                           FROM v_portal_prospect_payments WHERE prospect_uuid = '$ua'"
  pasa
  [ "$output" = "deposit:paid:150000:CLP:$ca:true" ]
  # v_portal_payments sigue siendo solo de tenants: el pago del prospecto no está ahí, el del tenant sí.
  run sql_portal "$ut" '' "SELECT count(*) FROM v_portal_payments"
  pasa
  [ "$output" -eq 1 ]
  run sql_portal '' "$ua" "SELECT count(*) FROM v_portal_payments"
  pasa
  [ "$output" -eq 0 ]
}

@test "estudio: el cobro único se lee por charge_uuid con su dueño (prospecto O tenant) y su estado" {
  local ua ut ca
  ua="$(uuid_de prospects "order_ref = 'p0000000aa'")"
  ut="$(uuid_de tenants "client_id = 'estudio1'")"
  ca="$(uuid_de one_time_charges "description = 'Landing para Ana'")"
  run sql_portal '' "$ua" "SELECT coalesce(tenant_uuid::text, '-') || ':' || prospect_uuid || ':' || kind || ':' || status || ':' || total_amount || ':' || deposit_amount || ':' || currency
                           FROM v_portal_one_time_charges WHERE charge_uuid = '$ca'"
  pasa
  [ "$output" = "-:$ua:studio_project:deposit_paid:300000:150000:CLP" ]
  run sql_portal "$ut" '' "SELECT tenant_uuid || ':' || coalesce(prospect_uuid::text, '-') || ':' || kind || ':' || status
                           FROM v_portal_one_time_charges WHERE tenant_uuid = '$ut'"
  pasa
  [ "$output" = "$ut:-:setup:quoted" ]
  # El cobro del prospecto no se ve con el contexto del tenant (ni al revés).
  run sql_portal "$ut" '' "SELECT count(*) FROM v_portal_one_time_charges WHERE charge_uuid = '$ca'"
  pasa
  [ "$output" -eq 0 ]
}

@test "estudio: el reembolso del anticipo queda visible (cobro refunded + pago kind=refund)" {
  local ua
  ua="$(uuid_de prospects "order_ref = 'p0000000aa'")"
  # El reembolso lo registra el operador (desde 0018, n8n_writer no inserta pagos cerrados ni kind refund).
  psql_como postgres <<SQL
SET search_path = registry;
UPDATE one_time_charges SET status = 'refunded' WHERE id = $CA;
INSERT INTO payments (prospect_id, one_time_charge_id, kind, commerce_order, amount, status, paid_at)
  VALUES ($PA, $CA, 'refund', 'p0000000aa-refund-0a1b2c3d', 150000, 'paid', now());
SQL
  run sql_portal '' "$ua" "SELECT status FROM v_portal_one_time_charges WHERE prospect_uuid = '$ua'"
  pasa
  [ "$output" = "refunded" ]
  run sql_portal '' "$ua" "SELECT string_agg(kind || ':' || status, ',' ORDER BY kind) FROM v_portal_prospect_payments WHERE prospect_uuid = '$ua'"
  pasa
  [ "$output" = "deposit:paid,refund:paid" ]
}

@test "estudio: sin fuga entre prospectos: filtrar por el uuid de uno nunca trae filas del otro ni del tenant" {
  local ua ub ut cb
  ua="$(uuid_de prospects "order_ref = 'p0000000aa'")"
  ub="$(uuid_de prospects "order_ref = 'p0000000bb'")"
  ut="$(uuid_de tenants "client_id = 'estudio1'")"
  cb="$(uuid_de one_time_charges "description = 'Paquete para Beto'")"
  run sql_portal '' "$ua" "SELECT count(*) FROM v_portal_prospect_payments
                           WHERE prospect_uuid = '$ua' AND (charge_uuid = '$cb' OR payment_uuid IN (SELECT payment_uuid FROM v_portal_prospect_payments WHERE prospect_uuid = '$ub'))"
  pasa
  [ "$output" -eq 0 ]
  run sql_portal '' "$ua" "SELECT count(*) FROM v_portal_one_time_charges WHERE prospect_uuid = '$ua' AND (charge_uuid = '$cb' OR tenant_uuid IS NOT NULL)"
  pasa
  [ "$output" -eq 0 ]
  run sql_portal '' "$ub" "SELECT count(*) FROM v_portal_one_time_charges WHERE charge_uuid = '$cb' AND prospect_uuid <> '$ub'"
  pasa
  [ "$output" -eq 0 ]
  # Desde 0020: con el contexto de A, el cobro y los pagos de B no existen para el portal.
  run sql_portal '' "$ua" "SELECT (SELECT count(*) FROM v_portal_one_time_charges WHERE charge_uuid = '$cb')
                              + (SELECT count(*) FROM v_portal_prospect_payments WHERE prospect_uuid = '$ub')"
  pasa
  [ "$output" -eq 0 ]
  # Cada fila de pago de prospecto tiene exactamente un dueño; ninguna sale sin prospect_uuid.
  run sql_portal '' "$ua" "SELECT count(*) FROM v_portal_prospect_payments WHERE prospect_uuid IS NULL"
  [ "$output" -eq 0 ]
  run sql_portal "$ut" "$ua" "SELECT count(*) FROM v_portal_one_time_charges WHERE num_nonnulls(tenant_uuid, prospect_uuid) <> 1"
  [ "$output" -eq 0 ]
}

@test "estudio: v_portal_prospects muestra order_ref, purge_after y la conversión a tenant, sin contacto" {
  local ua ub ut
  ua="$(uuid_de prospects "order_ref = 'p0000000aa'")"
  ub="$(uuid_de prospects "order_ref = 'p0000000bb'")"
  ut="$(uuid_de tenants "client_id = 'estudio1'")"
  sql_como n8n_writer "UPDATE prospects SET converted_tenant_id = $T1 WHERE id = $PB" >/dev/null
  run sql_portal '' "$ua" "SELECT order_ref || ':' || coalesce(converted_tenant_uuid::text, '-') || ':' || (purge_after > now())
                           FROM v_portal_prospects WHERE prospect_uuid = '$ua'"
  pasa
  [ "$output" = "p0000000aa:-:true" ]
  run sql_portal '' "$ub" "SELECT converted_tenant_uuid FROM v_portal_prospects WHERE prospect_uuid = '$ub'"
  pasa
  [ "$output" = "$ut" ]
}
```

Nota: si las líneas exactas de 60 no calzan con `85-166` (el archivo es el de la base `8b69ea3`), reemplazar por
nombre de test: son los cinco `@test` cuyos títulos aparecen arriba, sin tocar los demás.

### Comandos de verificación (Tarea 2)

Esta tarea es solo de tests y va entera en el **tramo A**, después del commit de test de la Tarea 1 (sin migración:
contra la base vieja, los tests adaptados fallan, p. ej. «sin contexto, cero filas»; ese es su rojo).

**Tramo A — el constructor**, liviano:

```
bash $S/verificar.sh auditoria-rls-r2 2 'make lint'
bash $S/verificar.sh auditoria-rls-r2 2 'bats --count tests/50_roles.bats tests/60_portal_estudio.bats tests/94_roles_endurecidos.bats tests/97_minimizacion_y_congelamiento.bats'
```

Commit (abajo) y luego **PUNTO DE CONTROL 1: esperar al orquestador.** No sigas con la migración en este tramo.

**Orquestador — rojo** (mismo run que el rojo de la Tarea 1):

```
bash $S/verificar.sh auditoria-rls-r2 2 --rojo 'gh pr checks 6 -R buguenocesar92/hefesto-registro --watch --interval 300'
```

Rojo esperado en el log: fallan «portal_reader: lee todas las vistas v_portal_*», los cinco `estudio:` reescritos que
comprueban el aislamiento, «vistas: las del portal…» y «ops_reader: n8n_writer y portal_reader…» o equivalentes con
contexto fijado (sin 0020 las vistas devuelven filas sin contexto).

**Orquestador — verde** (mismo run que el verde de la Tarea 1, tras el push del tramo B):

```
bash $S/verificar.sh auditoria-rls-r2 2 'gh pr checks 6 -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view 6 -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 6 -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Criterio (sin cambios): la suite completa en verde en el job `pruebas` (0 `not ok`), incluidos `30_dinero_y_recursos`,
`40_auditoria`, `91_auditoria_endurecida`, `92_dinero_congelado` y `99_pago_vinculos_congelados` (dinero y auditoría
intactos).

Commit:
```
git commit --only -- tests/50_roles.bats tests/60_portal_estudio.bats tests/94_roles_endurecidos.bats tests/97_minimizacion_y_congelamiento.bats \
  -m "test(registro): los tests del portal leen las vistas con app.tenant_uuid/app.prospect_uuid fijados" \
  -m "Desde 0020 las vistas con dueño no devuelven filas sin contexto; los tests usan sql_portal (como PgRegistryReader) y suman comprobaciones de que el contexto de uno no ve lo del otro."
```

## Tarea 3: README — contrato nuevo del portal y observaciones cerradas

Archivo: `README.md` (solo documentación; no tocar migraciones ni tests).

1. Tabla «Contenido» (`README.md:12-38`): agregar la fila de `migraciones/0020_aislamiento_portal_por_tenant.sql`
   después de la de 0019 (qué hace en una frase: las nueve vistas `v_portal_*` con dueño filtran por `app.tenant_uuid`
   / `app.prospect_uuid` con `security_barrier`; sin parámetro, cero filas; catálogo global; tablas base sin cambios).
   Actualizar «La suite (274 tests)» (`:35`) y «274 tests» (`:46`) al número real que imprime
   `bats --count tests` (correrlo, no inventarlo).
2. Tabla «Qué cubre la suite»: fila nueva `99_aislamiento_por_tenant.bats` y, en las filas de `50_roles.bats`,
   `60_portal_estudio.bats`, `94_roles_endurecidos.bats` y `97_minimizacion_y_congelamiento.bats`, una frase de que
   leen las vistas con el contexto fijado.
3. Reemplazar la sección `## Propuesta (no activada): RLS por tenant para el portal` (`:625-640`) por
   `## Aislamiento por tenant en la base (0020)` con: qué se eligió y por qué no RLS de tablas base (resumen de la
   «Decisión de diseño»), el **contrato del portal** (texto de «Cambio de contrato» de este plan), el límite honesto
   (GUC fijado por quien tiene la sesión: cierra fallos de lógica del portal, no credencial robada ni inyección que
   llame a `set_config`) y el orden de despliegue (abajo).
4. `## Observaciones abiertas` (`:491-495`): quitar el punto «`portal_reader` ve todas las filas de
   `v_portal_prospects`…» o reescribirlo como cerrado por 0020. En `:482-485` («Sin `security_barrier`… la RLS de la
   fase 4B») agregar que desde 0020 las tres vistas de 0002 sí filtran y son `security_barrier`.

Verificación (Tarea 3; no hay test nuevo, es documentación; va en el **tramo B**, después de la migración; todo
local y liviano — `bats --count tests` solo cuenta, no ejecuta):

```
bash $S/verificar.sh auditoria-rls-r2 3 'grep -q "0020_aislamiento_portal_por_tenant" README.md && grep -q "^## Aislamiento por tenant en la base (0020)" README.md && ! grep -q "^## Propuesta (no activada): RLS" README.md && grep -q "app.prospect_uuid" README.md'
bash $S/verificar.sh auditoria-rls-r2 3 'grep -q "La suite ($(bats --count tests) tests)" README.md'
bash $S/verificar.sh auditoria-rls-r2 3 'make lint'
```

Commit:
```
git commit --only -- README.md -m "docs(registro): contrato del portal tras 0020 (app.tenant_uuid y app.prospect_uuid por transacción)"
```

Luego **PUNTO DE CONTROL 2: esperar al orquestador** (fin del trabajo del constructor en este carril salvo tramos de
corrección).

## Cambio de contrato para el portal (nota para su dueño, sesión dev-cc)

Lo que el portal (`hefesto-portal`) debe hacer **antes** de que 0020 se aplique en producción:

1. **Toda lectura de una vista con dueño corre dentro de una transacción** y fija el contexto con
   `select set_config('app.tenant_uuid', ?, true)` y/o `select set_config('app.prospect_uuid', ?, true)` (el tercer
   argumento `true` = solo esa transacción). Nunca `set_config(…, false)` ni `SET` de sesión: con Octane/FrankenPHP y
   conexiones persistentes, un valor de sesión quedaría pegado a la conexión y la siguiente petición (de otro usuario)
   leería con el tenant anterior.
2. El uuid sale **del lado servidor** (membresía del usuario autenticado: `TenantContext`, `ProspectContext`,
   `OwnerContext`), nunca de un parámetro de la petición.
3. Lo que ya cumple: `PgRegistryReader::delTenant` (`app/Registry/PgRegistryReader.php:282-291`) para `tenant`,
   `subscription`, `provisioning`, `payments`, `addons`, `brand` y la rama tenant de `oneTimeCharges`.
4. Lo que **falta** y se rompe (cero filas) sin el cambio:
   - `oneTimeCharges` rama prospecto (`:216`, `$lectura()` sin contexto) y `prospectPayments` (`:229`): envolver en
     transacción con `app.prospect_uuid` (un `delProspecto` análogo a `delTenant`). Afecta al Estudio (anticipo,
     saldo, reembolso) y al job `SyncStudioCharges` (`app/Jobs/SyncStudioCharges.php:73`).
   - `tenantsParaPanel` (`:249`, panel Filament `TenantsDelRegistro`): con 0020 devuelve cero filas, a propósito: listar
     todos los tenants por `portal_reader` es lo que R1 cierra. Necesita **otra credencial** (decisión de César, ver
     abajo). No resolverlo con un GUC «comodín».
5. Sin cambios: `catalogPlans` (`v_portal_catalog_plans`) y el catálogo de complementos siguen globales, sin contexto.
6. Un valor que no es uuid en el parámetro hace fallar la consulta (`invalid input syntax for type uuid`): el portal
   debe validar el uuid antes (ya lo hace con los contextos tipados) y tratar el error como fallo del registro.

Orden de despliegue: (1) portal con `app.prospect_uuid` y el panel movido a su credencial, desplegado; (2) recién
entonces `bin/migrar aplicar` con 0020 en el registro. Al revés, el Estudio y el panel quedan vacíos hasta que llegue
el portal (no hay pérdida de datos: es solo lectura, y se revierte con una migración que restaure las vistas de 0001/0002).

## Avisos a otros dueños

- `hefesto-bundle`: `tests/n8n/88_cobros_unicos_i.bats:54,65` y `tests/n8n/93_estudio_cobro_i1.bats:71-72` leen
  `v_portal_one_time_charges` / `v_portal_prospect_payments` como superusuario sin contexto: con 0020 darán cero filas.
  Deben fijar `app.prospect_uuid` en la sesión del test o leer las tablas base. Ningún workflow de n8n usa las vistas
  `v_portal_*` (n8n lee tablas base).

## Lo que debe decir el PR (datos a completar por César, no los inventa el constructor)

- **¿Hay clientes reales en producción en el registro?** `[COMPLETAR: sí / no]`. Si sí: la fuga de R1 estuvo abierta
  para ellos (ver si hay indicios en los logs del portal) y el orden de despliegue de arriba es obligatorio.
- **¿El panel `TenantsDelRegistro` está en uso en producción?** `[COMPLETAR]`.
- Que 0020 es zona sensible (migración) y que el portal debe desplegarse antes (orden de arriba).

## Decisiones que son de César (no del plan)

- Credencial del panel de staff que lista todos los tenants: (a) que el panel lea con `ops_reader` (ya existe, solo
  lectura, sin datos personales desde 0010/0018; hoy está pensado para depuración por VPN), o (b) un login nuevo
  `portal_panel_reader` con su propia vista sin datos personales (implica `isla-control/init`, `pg_hba.conf`, el
  compose, un secreto nuevo en SOPS y una isla del portal con dos credenciales). Este plan no crea ninguno.
- Si se quiere cerrar también la credencial robada / inyección que llame a `set_config`: contexto firmado (HMAC con una
  clave que `portal_reader` no puede leer, verificada por una función `SECURITY DEFINER`) o credenciales por tenant.

## Verificación final

La corre el **orquestador** en el PUNTO DE CONTROL 2 (el remoto, sobre el mismo run del verde; el resto, local y
liviano):

```
bash $S/verificar.sh auditoria-rls-r2 final 'gh pr checks 6 -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view 6 -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 6 -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
bash $S/verificar.sh auditoria-rls-r2 final 'make lint'
bash $S/verificar.sh auditoria-rls-r2 final 'git diff --quiet 8b69ea3 -- migraciones/0001_esquema.sql migraciones/0002_portal_estudio.sql migraciones/0004_vista_catalogo_complementos.sql migraciones/0011_endurecer_roles.sql isla-control bin .github tests/isla'
bash $S/verificar.sh auditoria-rls-r2 final 'red-team-fuzzer .'
bash $S/verificar.sh auditoria-rls-r2 final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: todos los checks del PR en `pass` con la cabeza = `HEAD` (suite completa sin `not ok` en el job
`pruebas`); `make lint` en 0; el `git diff --quiet` en 0 (no se tocaron migraciones aplicadas, la isla ni sus tests, el
runner ni el CI); escáneres en 0. `make test-isla` sale de la verificación (es `docker compose config`, y este carril
no toca nada de la isla: lo prueba el `git diff` sobre `isla-control` y `tests/isla`). No hay analizador estático de
PHP/TS en este repo (no aplica PHPStan ni `tsc`).

Dependencias con los carriles siguientes: ninguno de ellos parte hasta que esta verificación final esté en verde;
`mora-calendario` se rebasa sobre la cabeza de esta rama. El job `isla` del CI lo agrega `panel-reader` (este carril
no lo necesita).

## Fuera de alcance

- R2 (cifrado/seudonimización de RUT, correo, teléfono y razón social; `n8n_writer` leyendo PII): otra sesión.
- R3 (`pg_hba` con `host all all all`) y R4 (índices de FK): bajas, no necesarias para cerrar R1.
- RLS sobre tablas base (`ENABLE ROW LEVEL SECURITY`, `CREATE POLICY`, `security_invoker`) y cualquier GRANT nuevo.
- Cambios en `hefesto-portal` (los hace dev-cc según la nota de contrato) y en `hefesto-bundle` (tests 88/93).
- Credencial o vista para el panel de staff; contexto firmado o credenciales por tenant.
- Editar migraciones ya aplicadas (`0001`–`0019`), `isla-control/`, `bin/migrar`, `.github/`, `tests/fixtures/`.
- Para el constructor: push, PR, merge, rebase, despliegue o aplicar 0020 en cualquier base que no sea el Postgres
  desechable del CI. Push y PR borrador los hace el orquestador en los puntos de control; merge y despliegue, nadie en
  este plan.
- El carril viejo `auditoria-rls` (worktree, rama `fix/auditoria-rls`, `325f4a1`, cambios sin commitear,
  `verificacion.txt`): queda intacto.

## Aislamiento del constructor (regla obligatoria, 1-dic; ajustada 2-dic)

- **Prohibido** ejecutar `docker` o `podman` (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), `~/bin/carga-segura`,
  `tests/correr.sh`, `make test` o `make test-isla*`, e inspeccionar contenedores o procesos ajenos (`ps e`,
  `/proc/*/environ`, `systemctl show-environment`). Tampoco se leen el entorno, los `.env`, los secretos ni las
  credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas es el CI remoto** (job `pruebas` de `.github/workflows/ci.yml`). El constructor no lo
  reemplaza por nada local. Si algo de lo liviano no se puede correr o falta un dato: **`bloqueo.md`** con el error
  literal, sin rodeos, y se sigue con lo que no lo necesita.
- **El constructor no empuja, no abre PR, no corre `gh`** y no ejecuta los comandos `verificar.sh` marcados como del
  orquestador. Al llegar a un PUNTO DE CONTROL, se detiene.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ`, `CARGA_`, `git push` y `gh pr` en el diff, en los logs
  del constructor y en `verificacion.txt` (fuera de las entradas del orquestador). Cualquier aparición sin
  justificación en el plan rechaza la entrega. Apariciones justificadas: ninguna en el diff de este carril.

PLAN_LISTO

## Datos de cliente: no
