# Mora y retiro en un solo calendario: migración 0021 del registro (`mora-calendario`)

Rama `feature/mora-calendario` (desde `origin/main` @ `8b69ea3`), worktree
`/home/cesar/ai-worktrees/hefesto-registro-mora-calendario`. Sin `develop` en el remoto: la base es `origin/main`.

Crítica de zona sensible: Opus solo lectura, 1-dic, CAMBIOS aplicados (ver critica-opus.md)

**Verificación ajustada 2-dic: evidencia remota (gh pr checks) por protocolo del coordinador.**

Origen: contrato de 8 piezas pedido por la sesión del cobro de `hefesto-bundle` (diagnóstico
`~/Dev/reports/personal/hefesto-bundle-cobro-mora-30-60-diagnostico.md`, §4 y §9) y la regla de negocio del spec de
plataforma unificada §5.5 (`/home/cesar/ai-worktrees/hefesto-plataforma-unificada/docs/superpowers/specs/2026-11-30-plataforma-unificada-design.md:374-392`):
día 10 suspendida (solo lectura) · día 30 cancelada, nada se borra · día 60 `retire` (volcado cifrado a R2, subido y
verificado ANTES de borrar recursos) · día 120 se borra el volcado. Entre el día 30 y el 60 quien vuelve conserva sus
datos y paga desde que vuelve con una suscripción NUEVA en Flow (D21); después del 60, revisión manual.

Decisiones de César ya tomadas (1-dic, vía coordinador) que este plan da por cerradas:
1. Al volver, suscripción nueva en Flow: la vieja queda `cancelled`, se inserta otra (el índice
   `subscriptions_one_live` lo permite, `0001:380-381`), el pago viejo pasa `pending → cancelled`
   (`0009:66-71`). `deshacer_cancelacion` NO revive la suscripción vieja.
2. El volcado va a R2 cifrado con clave por tenant, subido y verificado antes de borrar: `retire_dump` registra
   ubicación, huella e identificador de la clave, nunca la clave.
3. El calendario 30/60/120 vale también para la cancelación voluntaria: `retire` y `dump_delete` cuelgan de una run
   `cancel` sin distinguir mora de voluntaria.
4. Pruebas hibernadas: quedan como hoy (`trial:<CLIENT_ID>` por `permanent_delete`, plazo corto, con su aviso). Este
   plan solo comprueba que no se rompen.
5. El registro no tiene clientes reales hoy: el relleno es un script con ensayo por omisión, por si hay tenants de prueba.

**Una sola migración, `migraciones/0021_mora_calendario.sql`, y 6 tareas: un solo carril.**

### Relación con la 0020 (otra rama, no tocar)

- La `0020_aislamiento_portal_por_tenant.sql` se construye en `fix/auditoria-rls-r2`
  (`/home/cesar/ai-worktrees/hefesto-registro-auditoria-rls-r2`, solo lectura; reemplaza al carril `fix/auditoria-rls`,
  detenido). Toca las vistas `v_portal_*` y agrega el
  helper `sql_portal` al final de `tests/helpers.bash`. **Esta rama no toca ninguna vista `v_portal_*` ni
  `tests/helpers.bash`**: los helpers propios van dentro de cada `.bats` nuevo.
- `bin/migrar` rechaza una migración pendiente anterior a la última aplicada (`bin/migrar:187-193`): la 0021 **no se
  fusiona ni se aplica en ningún entorno antes que la 0020**. Orden de integración (coordinador, 2-dic):
  **0020 → 0021 (esta) → 0022 → TLS**, cada una rebasada sobre la anterior. En el PUNTO DE CONTROL 1, con la
  verificación final de `fix/auditoria-rls-r2` ya en verde, el **orquestador** rebasa `feature/mora-calendario` sobre la
  cabeza de esa rama (o sobre `origin/main` si la 0020 ya se fusionó), y el CI de esta rama prueba 0020 + 0021 juntas.
  Conflictos previsibles y triviales: `README.md`, en las dos tablas (solo en el tramo B, que corre ya rebasado), y
  `Makefile` con el carril `registro-tls` (lo resuelve ese carril). El constructor no hace rebase ni merge.
- No expone nada nuevo al portal. Si más adelante hiciera falta mostrar `retired_at` o el ciclo, va por las vistas con
  el contrato de 0020 (filtradas por `app.tenant_uuid`/`app.prospect_uuid` fijados por transacción), en otra migración.

## Diagnóstico

Verificado en `origin/main` @ `8b69ea3` (el diagnóstico del bundle leyó una rama de bugfix; las líneas que cita
coinciden con `main`).

- `migraciones/0001_esquema.sql:632-635`: CHECK en línea de `scheduled_actions.action` (nombre automático
  `scheduled_actions_action_check`): diez acciones, ninguna de cancelación por mora, retiro ni borrado de volcado.
  `:637` estados `scheduled|done|cancelled|failed`; `:642` `UNIQUE (tenant_id, action, reason_ref)`.
- `0001:561-564`: CHECK de `provisioning_runs.kind` (`provisioning_runs_kind_check`), sin `retire` ni `dump_delete`.
  `:565` `idempotency_key text NOT NULL UNIQUE` **sin formato**: `cancel:<client_id>` «una en la vida» es una
  convención del bundle (`d-cancelacion.json:316`), no del registro. `:583-584` una run viva por tenant.
- `0001:283-288`: CHECK de `tenant_resources.kind` (`tenant_resources_kind_check`), con `export_archive` y sin tipo
  para el volcado de retiro. `:289-291` `provider` incluye `r2`. `:298` `UNIQUE (provider, kind, external_id)`.
- `0001:207-218` estados de `tenants` (no hay `cancelled` ni `retired`: cancelado = `suspended` + `cancelled_at`);
  `:233-239` `suspended_at … delete_scheduled_at, deleted_at`; no existe fecha de retiro.
- `0001:333-353` `tenant_brand_check_keys`: modelo de «la clave de objeto queda bajo `<prefijo>/<CLIENT_ID>/` del
  propio tenant», que se reutiliza para el volcado.
- `0001:380-381` `subscriptions_one_live` solo cuenta `trialing|active|past_due|suspended`: con la vieja `cancelled`
  se inserta una nueva (decisión 1).
- `0001:703-805` y `0008`/`0018`: cadena de `audit_log`; `audit_log_verify()` (`0001:771-791`) debe seguir vacía.
- `migraciones/0009_congelar_dinero.sql:113-161` `scheduled_actions_delete_guard()` (SECURITY INVOKER,
  `search_path = registry, pg_temp`): protege **solo** `permanent_delete` (origen `cancel:<run cancel del tenant>` o
  `trial:<CLIENT_ID>` hibernado, `run_at ≥ now() + 7 días`, sin reprogramar ni revivir); exime a `registry_admin` y al
  superusuario vía `is_registry_admin()` (`0005:61-65`). Sus mensajes los fija `tests/92_dinero_congelado.bats:144-179`.
- `0009:168-178`: `n8n_writer` tiene INSERT y UPDATE de `tenants.cancelled_at` y `delete_scheduled_at` por GRANT de
  columna, **sin ninguna regla**. Consecuencia para el piso de 30 días: si el piso se mide desde `cancelled_at`, una
  credencial de n8n podría antedatar `cancelled_at` y luego programar el retiro «a 30 días» en el pasado. Hay que
  congelar `cancelled_at` (y la fecha de retiro) para quien no es `registry_admin`.
- `0001:557-579` `provisioning_runs` y `0001:878-883`: `n8n_writer` tiene INSERT/UPDATE de tabla (también
  `created_at`/`finished_at`), así que ninguna fecha de una run sirve como ancla de plazo.
- `0010:108-133` `anonimizar_tenant`: modelo de función SECURITY DEFINER con auditoría (`actor_type 'system'`,
  `actor_ref = session_user`). `0010:166-171` columnas de `tenants` para `ops_reader`; `0011:63-70` para
  `registry_admin`; `0012:102-108` `registry_admin` en `tenant_resources` por columna.
- `0011:41` nadie tiene `TEMP`; `0011:45` las funciones nuevas del dueño nacen sin `EXECUTE` para `PUBLIC`.
- `0018:88-102` `provisioning_runs_freeze_tenant`: una run no cambia de tenant.
- La auditoría reciente encontró triggers engañables por tablas temporales: las funciones nuevas o reemplazadas aquí
  usan `SET search_path = pg_catalog, pg_temp` y **todos** los nombres de `registry` calificados. Con ese
  `search_path` un nombre sin calificar se buscaría en `pg_temp`: calificar no es opcional (hay tests que lo prueban
  con tablas temporales).
- Tests: framework bats contra Postgres desechable (`tests/correr.sh`, filtro `BATS_FILTRO`), helpers en
  `tests/helpers.bash` (`sql`, `sql_como`, `psql_como`, `crear_tenant`, `falla_con`, `pasa`). Modelo:
  `tests/92_dinero_congelado.bats`. CI: `.github/workflows/ci.yml` (`make lint` y
  `PLANES_SQL=tests/fixtures/planes.sql ./tests/correr.sh`).

### Diseño (cómo queda cada pieza del contrato)

| Pieza | Qué hace la 0021 |
|---|---|
| 1 | `scheduled_actions_action_check` + `cancel_after_dunning`, `retire`, `dump_delete` (mismo nombre de constraint). |
| 2 | `provisioning_runs_kind_check` + `retire`, `dump_delete`; `delete` se conserva. |
| 3 | `tenant_resources_kind_check` + `retire_dump`. Forma (todos los roles): `provider = 'r2'`, `external_id` bajo `retire/<CLIENT_ID>/`, `meta.sha256` (64 hex), `meta.key_id` (identificador, nunca la clave), `meta.verified_at`, `meta.delete_after ≥ verified_at + 60 días`, sin claves `key/secret/password/token…` en `meta`. Un solo volcado vivo por tenant. Para quien no es `registry_admin`: inmutable salvo `status present → deleted`. |
| 4 | `scheduled_actions_delete_guard` reemplazada: `permanent_delete` con `trial:` exactamente como en 0009; `permanent_delete` con `cancel:<uuid>` además exige tenant con `cancelled_at`, `run_at ≥ cancelled_at + 30 días` y, si el tenant ya tiene `retired_at`, un `retire_dump` `present` (crítica B1: antes borraba a los 7 días sin cancelación ni volcado); `retire` solo con `reason_ref = 'cancel:<uuid run cancel del mismo tenant>'`, tenant con `cancelled_at` y `run_at ≥ cancelled_at + 30 días`; `dump_delete` solo con `reason_ref = 'retire:<uuid run retire del mismo tenant en succeeded>'`, `retired_at` fijado y `run_at ≥ retired_at + 60 días`; `cancel_after_dunning` con `reason_ref = 'invoice:<n>'`. Las tres protegidas no se reprograman, reasignan, convierten ni reviven; `retire` sí se marca `cancelled` (vuelta del cliente); `dump_delete` **no** se cancela (Ley 21.719: el volcado se borra a los 120). Además, guarda nueva en `provisioning_runs`: una run `retire` solo nace desde `cancelled_at + 30 días` y una `dump_delete` desde `retired_at + 60 días`, y una `delete` solo con `params.scheduled_action_id` de un `permanent_delete` del mismo tenant, vencido (`run_at <= clock_timestamp()`), en `scheduled` o `done` (no `cancelled`) y vigente para el ciclo actual; los pisos de 30 días y del volcado viven en la guardia de `permanent_delete` al programarla (forma tomada de `hefesto-bundle` `02-planificador.json`, nodos «Acciones vencidas» y «Crear run de borrado») (un bug o una credencial de n8n no adelanta la run aunque no pase por `scheduled_actions`). Todos los «ahora» de los guardianes y del congelador son `clock_timestamp()`, no `now()` (crítica B2). |
| 5 | La unicidad ya admite ciclos (la clave no tiene formato en la BD). Lo que falta es un número de ciclo estable entre reintentos: columna `tenants.cancel_cycle integer NOT NULL DEFAULT 1`, que **solo** sube `deshacer_cancelacion`. Convención para el bundle: `cancel:<CLIENT_ID>:<cancel_cycle>` (y `retire:<CLIENT_ID>:<cancel_cycle>`, `dump_delete:<CLIENT_ID>:<cancel_cycle>`). Un reintento del mismo ciclo choca en el `UNIQUE` (idempotente); tras deshacer, el ciclo siguiente tiene clave nueva. Las `reason_ref` siguen colgando del uuid de la run, distinto por ciclo. La clave vieja `cancel:<CLIENT_ID>` sigue valiendo (equivale al ciclo 1). |
| 6 | `registry.deshacer_cancelacion(p_client_id text) RETURNS boolean`, SECURITY DEFINER, `search_path = pg_catalog, pg_temp`, todo calificado. Rechaza si hay una run `retire`/`delete`/`dump_delete` del tenant en cualquier estado salvo `cancelled`, `retired_at` fijado o estado `deleting/deleted`. Si no: `cancelled_at` y `delete_scheduled_at` a NULL, `cancel_cycle + 1`, anula las acciones programadas que colgaban de la cancelación (`retire`, `permanent_delete`, `permanent_delete_warning`, `export_reminder_7d/25d` con `reason_ref LIKE 'cancel:%'`) y asienta `tenant.cancellation_undone` en `audit_log`. No toca `status` ni suscripciones (la reactivación es una run del bundle). `EXECUTE` a `n8n_writer` y `registry_admin`; ningún GRANT de columna nuevo. |
| 7 | **Columna `tenants.retired_at`**, no el estado de `tenant_resources`. Motivo: el piso del día 120 necesita un ancla que n8n no pueda mover; `tenant_resources.created_at`, `updated_at` y las fechas de las runs las escribe n8n libremente (GRANT de tabla), y un tenant puede tener varias filas de recursos. `retired_at` queda congelada por trigger: quien no es `registry_admin` la fija una vez, NULL → hora del servidor (`clock_timestamp()` ±5 min en los dos extremos: una transacción abierta hace días no antedata con `now()`, igual que `audit_log.occurred_at` en 0018), y solo si existe una run `retire` del tenant `running/succeeded` y un `retire_dump` `present` (no se marca retirado sin volcado). GRANT mínimo: `UPDATE (retired_at)` a `n8n_writer` y `registry_admin`; `SELECT` a `ops_reader` y `registry_admin` (n8n ya lee la tabla entera). Lo mismo vale para `cancelled_at` (fijarlo una vez a la hora del servidor; moverlo o borrarlo solo con `deshacer_cancelacion` o `registry_admin`). |
| 8 | `registry.rellenar_calendario_mora(p_aplicar boolean DEFAULT false)` SECURITY DEFINER, `EXECUTE` solo a `registry_admin`, más el script `bin/rellenar-calendario-mora [--aplicar]` (ensayo por omisión). Nunca corre en la migración. Por qué función y no SQL suelto: `registry_admin` no lee ni escribe `scheduled_actions`, `payments` ni `provisioning_runs.params`; la función evita darle esos GRANT y **pasa por los mismos guardianes** (corre como `registry_owner`, que no es `registry_admin`), así el relleno tampoco puede saltarse los pisos. |

Cómo lo ve el bundle (contrato de salida): la cancelación por mora o voluntaria crea `cancel:<CLIENT_ID>:<cancel_cycle>`,
fija `cancelled_at = now()` (una vez; usar `coalesce(cancelled_at, now())` si el paso se puede repetir), programa
`retire` a `cancelled_at + 30 días` colgando de `cancel:<uuid>`; 02 crea la run `retire` al vencer; la run sube y
verifica el volcado, lo registra como `retire_dump`, borra recursos, fija `retired_at = now()` y termina
(`succeeded`); recién entonces se programa `dump_delete` a `retired_at + 60 días` con `reason_ref = 'retire:<uuid>'`
(dos sentencias: el guardián exige la run ya `succeeded`). Al volver entre el día 30 y el 60:
`SELECT registry.deshacer_cancelacion('<CLIENT_ID>')`, suscripción vieja `cancelled`, pago viejo `cancelled`,
suscripción nueva, run `reactivate`.

Consecuencias para el bundle de las correcciones B1/M3 (anotadas para el orquestador): (a) el paso que programa
`permanent_delete` con `cancel:<uuid>` debe correr **después** de fijar `cancelled_at` y a `≥ cancelled_at + 30 días`
(hoy el bundle ya fija `cancelled_at` y programa a `+31`, así que no se rompe); (b) la run `delete` exige
`params.scheduled_action_id` de un `permanent_delete` vencido y no anulado del mismo tenant. Es lo que ya hace 02
(`02-planificador.json`, nodos «Acciones vencidas» y «Crear run de borrado»: idempotency `'delete:'||client_id` y la
run en la misma sentencia que marca la acción `done`, en otro CTE; la guardia acepta la acción en `scheduled` o
`done` porque comparten snapshot), así que no se rompe; (c) una
suscripción `cancelled` o `ended` ya no vuelve a `trialing/active/past_due/suspended` para `n8n_writer` (sí pasa
`cancelled → ended`): si algún flujo viejo reactivaba la suscripción vieja, debe insertar una nueva (decisión 1).

Orden de despliegue obligado: **registro (esta 0021, después de la 0020) → host (`infra-contabo`, verbo del volcado)
→ bundle → relleno**. Si el bundle llega antes que los CHECK nuevos, sus CTE con acciones o `kind` nuevos fallan
enteras (también lo que ya funcionaba en ese nodo). Lo ya programado sigue funcionando hasta que se corra el
relleno, con una salvedad nueva: la run `delete` solo nace de un `permanent_delete` vencido, no anulado y vigente
(02 ya la crea así). Un `permanent_delete cancel:` viejo programado antes de `cancelled_at + 30` no autoriza la run
(«ya no rige»); el relleno lo anula y lo cambia por `retire`.

Riesgo residual (va al README): n8n es también el ejecutor. Un n8n comprometido puede llamar al despachador del host
sin pasar por el registro; los pisos cierran los cuatro caminos de borrado dentro del registro (`retire`,
`dump_delete`, `permanent_delete` con `cancel:` y la run `delete`) frente a una credencial de `n8n_writer` o un error
del bundle, no el compromiso total de n8n. Siguen abiertos por diseño: n8n puede cancelar a cualquier tenant en
cualquier momento (el piso cuenta desde la cancelación, no desde la mora), y `registry_admin`/superusuario saltan todo. Tampoco impiden que n8n retrase o anule un retiro con `deshacer_cancelacion` (retrasa, no
adelanta).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son CHECK, triggers guardianes y dos funciones SQL que siguen el
  patrón ya establecido del repo (guardián `SECURITY INVOKER` que exime a `registry_admin`, función `SECURITY DEFINER`
  con auditoría como `anonimizar_tenant`); no hay jerarquía de objetos ni variación de comportamiento que un patrón
  ordene, y menos de tres casos que lo pidan.

## Reglas para el constructor (valen para todas las tareas)

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. TDD estricto, con el rojo y el verde **en el CI
  remoto** (ver «Verificación remota y puntos de control»): primero el test **copiado tal cual** de este plan, en un
  commit que trae SOLO el test; el constructor se detiene en el punto de control; el orquestador empuja y registra el
  rojo; luego, en el tramo siguiente, lo mínimo, y el orquestador registra el verde.
- **En el Xeon no se corre la suite bats, `tests/correr.sh`, `make test`, `make test-isla*`, docker, podman ni
  `~/bin/carga-segura`** (regla de César, 2-dic). Localmente solo lo liviano que nombra cada tarea: `make lint`
  (shellcheck), `bash -n`, `bats --count <archivo>` (solo cuenta los tests: comprueba que el archivo parsea, no
  ejecuta nada) y `grep` estructurales. No exportar ni fijar variables `CARGA_*`.
- Sin motor local, la migración se escribe a ciegas: seguir los fragmentos SQL del plan al pie de la letra y releer
  cada sección contra su test antes de commitear. Un fallo del verde vuelve como extracto del log del CI en un tramo
  de corrección.
- Un solo archivo de migración: `migraciones/0021_mora_calendario.sql`. Lo crea la Tarea 1 y cada tarea siguiente le
  agrega su sección en el lugar indicado. **Nunca editar `migraciones/0001` a `0019`** (checksum en
  `bin/migrar`; `tests/00_carga.bats` lo prueba) **ni crear una 0020**.
- No tocar `tests/helpers.bash` (lo cambia la rama de la 0020), `.env`, `.githooks`, `isla-control/`, `.github/`,
  `bin/migrar`, `tests/fixtures/`, ni ninguna vista `v_portal_*`. De los tests existentes solo se toca lo que la
  Tarea 3 manda reemplazar en `tests/92_dinero_congelado.bats` (texto exacto dado en el plan); ningún otro.
- En el cuerpo de `tenants_calendar_freeze` y de `provisioning_runs_calendar_guard` no puede aparecer el texto `now()`
  (ni en comentarios ni en mensajes): los tests lo buscan con `pg_get_functiondef`. Se usa `clock_timestamp()`.
- Estructura de la migración (sin `BEGIN`/`COMMIT`: `bin/migrar` envuelve el archivo en una transacción):
  cabecera de comentarios → `SET ROLE registry_owner;` `SET search_path = registry;` → secciones 1 a 6 → `RESET ROLE;`
  → bloque «Permisos» (cada tarea agrega sus GRANT/REVOKE ahí). Toda función nueva o reemplazada lleva
  `SET search_path = pg_catalog, pg_temp` y **cada** tabla y función de `registry` calificada (`registry.tenants`,
  `registry.is_registry_admin()`, …). Las funciones se crean bajo `SET ROLE registry_owner` (dueño `registry_owner`).
- Los fragmentos SQL de este plan son el contrato: nombres de funciones, triggers, constraints, índices y los
  **prefijos de los mensajes de error** (los tests los buscan con `falla_con`). Los mensajes completos pueden variar en
  la cola, no en el prefijo citado.
- No editar este plan ni los tests de aceptación para hacerlos pasar. Única excepción: si una fila de `setup_file`
  choca con un CHECK o trigger que el plan no previó, se corrige solo ese dato de semilla (nunca un `@test` ni una
  aserción) y se explica en el commit.
- Sin push, merge, rebase, cherry-pick ni cambio de rama. **El constructor no empuja ni abre PR**: lo hace el
  orquestador en los puntos de control. Commits locales por tarea (uno de test en el tramo A, uno de implementación
  en el tramo B) con
  `git commit --only -- <rutas>`, mensajes en español con prefijo Conventional Commits (lo pide el `CLAUDE.md` del
  repo), **sin** `Co-Authored-By` ni ninguna atribución a IA.
- Nada de credenciales en código, tests ni logs. `.superpowers/` no se versiona en este repo (`.git/info/exclude`): no
  lo commitees.

## Verificación remota y puntos de control (protocolo del coordinador, 2-dic)

La evidencia de los tests contra Postgres es el CI de GitHub hospedado (`.github/workflows/ci.yml`, job `pruebas`:
`make lint` y luego `./tests/correr.sh` completo contra Postgres 17 en `ubuntu-latest`). Esta rama no necesita el job
`isla` (lo agrega `panel-reader`). Marcadores que el orquestador reemplaza y **re-sella** antes del primer
`verificar.sh`, en el PUNTO DE CONTROL 1:
- `__PR__`: número del PR borrador.
- `__BASE__`: sha completo de la cabeza sobre la que rebasó la rama (la de `fix/auditoria-rls-r2` en verde, o el
  `origin/main` que ya contiene la 0020). Lo usa el `git diff` de la verificación final.

Comandos literales (copiar tal cual; la compuerta indexa por tarea + comando literal):

- Rojo: `bash $S/verificar.sh mora-calendario <N> --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'`
- Verde y final: `bash $S/verificar.sh mora-calendario <N|final> 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`

El verde exige headRefOid = `HEAD` local y ningún check distinto de `pass`/`skipping`.

Reglas del orquestador en cada punto de control:
- Justo después del push, `gh pr checks` responde «no checks reported» y sale distinto de 0: **esperar a que aparezcan
  los checks** antes de correr `verificar.sh`. Ese mensaje no vale como rojo, ni un check pendiente: el rojo cuenta solo
  con checks registrados y terminados.
- Tras el rojo, abrir `gh run view <id> --log-failed` y confirmar que fallan los tests nuevos de **cada** tarea
  (`mora-esquema:`, `mora-volcado:`, `mora-guardas:` y el `acciones:` reescrito de 92, `mora-deshacer:`,
  `mora-relleno:`) y no otra cosa (sintaxis, `make lint`, imagen). Si falta el rojo de una tarea, el rojo de esa tarea
  no vale.
- Tras un verde fallido: extracto de `--log-failed` al constructor, tramo de corrección (commit nuevo, push nuevo, el
  mismo comando verde literal).
- Push tras rebase: `git push --force-with-lease`.

Tramos (el constructor se relanza por tramos; cada tramo termina en un punto de control):

| Tramo | Constructor | Orquestador | Run de CI |
|---|---|---|---|
| A | Tests de las Tareas 1–5 (1.b, 2.b, 3.b + reescritura de `92_dinero_congelado.bats`, 4.b, 5.c), un commit de test por tarea, sin migración, sin script y **sin tocar `Makefile`** (con `SCRIPTS` apuntando a un script que no existe, `make lint` falla y el CI no llega a los tests). Locales livianos. **PUNTO DE CONTROL 1: esperar al orquestador.** | Espera la final en verde de `auditoria-rls-r2`; rebasa esta rama sobre su cabeza; fija `__BASE__`; empuja; abre el PR borrador contra `main`; fija `__PR__`; re-sella; espera los checks y registra el rojo de las Tareas 1–5 (mismo literal, cinco entradas). | 1 (rojo) |
| B | Implementación de las Tareas 1–5 en orden (secciones de la migración; en la 5 también el script y `Makefile`), un commit por tarea, y la Tarea 6 (README). Locales livianos. **PUNTO DE CONTROL 2: esperar al orquestador.** | Empuja; espera los checks y registra el verde de las Tareas 1–6 y la verificación final. | 1 (verde) |

Por qué juntas: con la suite completa en CI, ninguna tarea puede mostrar su verde mientras haya tests rojos de otra en
la rama, y los cinco rojos se ven en el mismo run. Previstos: **2 runs** (más uno por cada tramo de corrección; con
cinco secciones SQL escritas sin motor, conviene contar con 1–2).

---

## Tarea 1: CHECK nuevos, `tenants.retired_at` y `tenants.cancel_cycle`, y fechas congeladas

**Archivos:** `migraciones/0021_mora_calendario.sql` (nuevo), `tests/99_mora_1_esquema.bats` (nuevo).

### 1.a Migración (secciones 1 y 2, más sus permisos)

Cabecera: título «Migración 0021: mora y retiro en un solo calendario», origen (contrato del bundle, spec §5.5), las
ocho piezas en una línea cada una, el orden de despliegue (registro → host → bundle → relleno), que se aplica después
de la 0020, y el riesgo residual de la sección «Diseño».

Sección 1, exacta:

```sql
ALTER TABLE registry.scheduled_actions DROP CONSTRAINT scheduled_actions_action_check,
  ADD CONSTRAINT scheduled_actions_action_check CHECK (action IN (
    'dunning_reminder', 'suspend_after_grace', 'trial_check', 'hibernate',
    'export_reminder_7d', 'export_reminder_25d', 'permanent_delete_warning',
    'permanent_delete', 'apply_pending_plan', 'rollout_batch',
    'cancel_after_dunning', 'retire', 'dump_delete'));

ALTER TABLE registry.provisioning_runs DROP CONSTRAINT provisioning_runs_kind_check,
  ADD CONSTRAINT provisioning_runs_kind_check CHECK (kind IN (
    'provision', 'suspend', 'reactivate', 'hibernate', 'wake',
    'cancel', 'delete', 'export', 'plan_change', 'addon_activate', 'addon_deactivate',
    'template_update', 'relocate', 'brand_update', 'retire', 'dump_delete'));

ALTER TABLE registry.tenant_resources DROP CONSTRAINT tenant_resources_kind_check,
  ADD CONSTRAINT tenant_resources_kind_check CHECK (kind IN (
    'secrets_folder', 'dns_record', 'coolify_project', 'coolify_service',
    'host_tenant', 'restic_repo', 'backup_job', 'export_archive',
    'odoo_database', 'odoo_api_key', 'chatwoot_account', 'chatwoot_webhook',
    'woocommerce_webhook', 'resend_api_key', 'idp_realm',
    'custom_domain', 'whatsapp_number', 'retire_dump'));

ALTER TABLE registry.tenants
  ADD COLUMN retired_at timestamptz,
  ADD COLUMN cancel_cycle integer NOT NULL DEFAULT 1
    CONSTRAINT tenants_cancel_cycle_check CHECK (cancel_cycle >= 1);
```

Sección 2, `registry.tenants_calendar_freeze()` (SECURITY INVOKER, `SET search_path = pg_catalog, pg_temp`) y su
trigger `tenants_calendar_freeze BEFORE INSERT OR UPDATE OF cancelled_at, retired_at ON registry.tenants FOR EACH ROW`.
Lógica exacta:

```sql
BEGIN
  -- registry_admin y el superusuario corrigen a mano; registry_owner es quien corre deshacer_cancelacion y
  -- rellenar_calendario_mora (SECURITY DEFINER): ningún login lo asume.
  IF registry.is_registry_admin() OR current_user = 'registry_owner' THEN
    RETURN NEW;
  END IF;
  IF TG_OP = 'INSERT' THEN
    IF NEW.cancelled_at IS NOT NULL THEN
      RAISE EXCEPTION 'tenants: cancelled_at no se fija al crear el tenant (solo registry_admin; rol actual: %)', current_user
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    IF NEW.retired_at IS NOT NULL THEN
      RAISE EXCEPTION 'tenants: retired_at no se fija al crear el tenant (solo registry_admin; rol actual: %)', current_user
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    RETURN NEW;
  END IF;
  IF NEW.cancelled_at IS DISTINCT FROM OLD.cancelled_at THEN
    IF OLD.cancelled_at IS NOT NULL THEN
      RAISE EXCEPTION 'tenants: cancelled_at ya fijado: no se mueve ni se borra; se deshace con deshacer_cancelacion (rol actual: %)', current_user
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    -- clock_timestamp() en los dos extremos: la hora de inicio de una transacción larga no pasa (como 0018).
    IF NEW.cancelled_at < clock_timestamp() - interval '5 minutes' OR NEW.cancelled_at > clock_timestamp() + interval '5 minutes' THEN
      RAISE EXCEPTION 'tenants: cancelled_at debe ser la hora del servidor (recibido %)', NEW.cancelled_at
        USING ERRCODE = 'insufficient_privilege';
    END IF;
  END IF;
  IF NEW.retired_at IS DISTINCT FROM OLD.retired_at THEN
    IF OLD.retired_at IS NOT NULL THEN
      RAISE EXCEPTION 'tenants: retired_at ya fijado: no se mueve ni se borra (solo registry_admin; rol actual: %)', current_user
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    IF NEW.retired_at < clock_timestamp() - interval '5 minutes' OR NEW.retired_at > clock_timestamp() + interval '5 minutes' THEN
      RAISE EXCEPTION 'tenants: retired_at debe ser la hora del servidor (recibido %)', NEW.retired_at
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    IF NOT EXISTS (SELECT 1 FROM registry.provisioning_runs r
                   WHERE r.tenant_id = NEW.id AND r.kind = 'retire' AND r.status IN ('running', 'succeeded'))
       OR NOT EXISTS (SELECT 1 FROM registry.tenant_resources x
                      WHERE x.tenant_id = NEW.id AND x.kind = 'retire_dump' AND x.status = 'present') THEN
      RAISE EXCEPTION 'tenants: retired_at exige una run retire en curso o terminada y un retire_dump presente (tenant %)', NEW.id
        USING ERRCODE = 'insufficient_privilege';
    END IF;
  END IF;
  RETURN NEW;
END
```

Permisos (después de `RESET ROLE;`):

```sql
GRANT UPDATE (retired_at) ON registry.tenants TO n8n_writer, registry_admin;
GRANT SELECT (retired_at, cancel_cycle) ON registry.tenants TO ops_reader, registry_admin;
REVOKE ALL ON FUNCTION registry.tenants_calendar_freeze() FROM PUBLIC;
```

### 1.b Test de aceptación: `tests/99_mora_1_esquema.bats` (copiar tal cual)

```bash
#!/usr/bin/env bats
# Migración 0021 (1/5): valores nuevos de los tres CHECK, tenants.retired_at y tenants.cancel_cycle con su GRANT
# mínimo, y cancelled_at / retired_at congelados para quien no es registry_admin (una vez, a la hora del servidor).

load helpers

setup_file() {
  load helpers
  reiniciar_bd
  sembrar_planes
  sql "INSERT INTO registry.servers (name, role, ram_total_mb) VALUES ('morasrv1', 'tenants', 8192)" >/dev/null
  crear_tenant moraa01 mora-a01 >/dev/null
  crear_tenant moraa02 mora-a02 >/dev/null
  sql "UPDATE registry.tenants SET status = 'suspended', suspended_at = now(),
         server_id = (SELECT id FROM registry.servers WHERE name = 'morasrv1')
       WHERE client_id IN ('moraa01', 'moraa02')" >/dev/null
}

A1="(SELECT id FROM tenants WHERE client_id = 'moraa01')"
A2="(SELECT id FROM tenants WHERE client_id = 'moraa02')"
SHA=0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef
META="{\"sha256\":\"$SHA\",\"key_id\":\"age:prueba:2026-12\",\"verified_at\":\"2026-12-01T10:00:00Z\",\"delete_after\":\"2027-02-01T10:00:00Z\"}"

@test "mora-esquema: los tres CHECK conservan su nombre, están validados y suman los valores nuevos" {
  run sql "SELECT string_agg(conrelid::regclass::text || '.' || conname, ',' ORDER BY conname) FROM pg_constraint
           WHERE conname IN ('scheduled_actions_action_check', 'provisioning_runs_kind_check', 'tenant_resources_kind_check')
             AND convalidated"
  pasa
  [ "$output" = "registry.provisioning_runs.provisioning_runs_kind_check,registry.scheduled_actions.scheduled_actions_action_check,registry.tenant_resources.tenant_resources_kind_check" ]
  run sql "SELECT pg_get_constraintdef(oid) FROM pg_constraint WHERE conname = 'scheduled_actions_action_check'"
  [[ "$output" == *"'cancel_after_dunning'"* && "$output" == *"'retire'"* && "$output" == *"'dump_delete'"* && "$output" == *"'permanent_delete'"* ]]
  run sql "SELECT pg_get_constraintdef(oid) FROM pg_constraint WHERE conname = 'provisioning_runs_kind_check'"
  [[ "$output" == *"'retire'"* && "$output" == *"'dump_delete'"* && "$output" == *"'delete'"* ]]
  run sql "SELECT pg_get_constraintdef(oid) FROM pg_constraint WHERE conname = 'tenant_resources_kind_check'"
  [[ "$output" == *"'retire_dump'"* && "$output" == *"'export_archive'"* ]]
}

@test "mora-esquema: el CHECK acepta acciones, runs y recursos nuevos y sigue rechazando lo inventado" {
  run sql "INSERT INTO registry.scheduled_actions (tenant_id, action, run_at, reason_ref)
           SELECT t.id, v.action, now() + v.dias * interval '1 day', 'prueba:esquema'
           FROM registry.tenants t, (VALUES ('cancel_after_dunning', 20), ('retire', 30), ('dump_delete', 90)) AS v(action, dias)
           WHERE t.client_id = 'moraa01'"
  pasa
  run sql "INSERT INTO registry.provisioning_runs (tenant_id, kind, idempotency_key, status)
           SELECT t.id, v.kind, v.kind || ':moraa01:esquema', 'succeeded'
           FROM registry.tenants t, (VALUES ('retire'), ('dump_delete')) AS v(kind) WHERE t.client_id = 'moraa01'"
  pasa
  run sql "INSERT INTO registry.tenant_resources (tenant_id, kind, provider, external_id, meta)
           SELECT t.id, 'retire_dump', 'r2', 'retire/moraa01/esquema.tar.zst.age', '$META'::jsonb
           FROM registry.tenants t WHERE t.client_id = 'moraa01'"
  pasa
  run sql "INSERT INTO registry.scheduled_actions (tenant_id, action, run_at, reason_ref)
           SELECT t.id, 'borrar_ya', now(), 'prueba:esquema' FROM registry.tenants t WHERE t.client_id = 'moraa01'"
  falla_con "scheduled_actions_action_check"
  run sql "INSERT INTO registry.provisioning_runs (tenant_id, kind, idempotency_key, status)
           SELECT t.id, 'purge', 'purge:moraa01', 'succeeded' FROM registry.tenants t WHERE t.client_id = 'moraa01'"
  falla_con "provisioning_runs_kind_check"
  run sql "INSERT INTO registry.tenant_resources (tenant_id, kind, provider, external_id)
           SELECT t.id, 'volcado', 'r2', 'x/moraa01' FROM registry.tenants t WHERE t.client_id = 'moraa01'"
  falla_con "tenant_resources_kind_check"
}

@test "mora-esquema: columnas nuevas con su valor por defecto y el GRANT mínimo" {
  run sql "SELECT format_type(atttypid, atttypmod) || ':' || attnotnull FROM pg_attribute
           WHERE attrelid = 'registry.tenants'::regclass AND attname = 'retired_at'"
  pasa
  [ "$output" = "timestamp with time zone:false" ]
  run sql "SELECT cancel_cycle || ':' || (retired_at IS NULL) FROM registry.tenants WHERE client_id = 'moraa01'"
  pasa
  [ "$output" = "1:true" ]
  run sql "UPDATE registry.tenants SET cancel_cycle = 0 WHERE client_id = 'moraa01'"
  falla_con "tenants_cancel_cycle_check"
  run sql_como n8n_writer "UPDATE tenants SET cancel_cycle = 5 WHERE id = $A1"
  falla_con "permission denied"
  run sql_como n8n_writer "INSERT INTO tenants (client_id, subdomain, plan_id, legal_name, contact_email, referral_code, cancel_cycle)
                           VALUES ('moraa09', 'mora-a09', (SELECT id FROM plans WHERE code = 'basico'), 'X', 'x@example.cl', 'RMORAA09', 3)"
  falla_con "permission denied"
  run sql "SELECT has_column_privilege('n8n_writer', 'registry.tenants', 'retired_at', 'UPDATE')::text || ':' ||
                  has_column_privilege('n8n_writer', 'registry.tenants', 'retired_at', 'INSERT')::text || ':' ||
                  has_column_privilege('ops_reader', 'registry.tenants', 'retired_at', 'SELECT')::text || ':' ||
                  has_column_privilege('ops_reader', 'registry.tenants', 'cancel_cycle', 'SELECT')::text || ':' ||
                  has_column_privilege('registry_admin', 'registry.tenants', 'retired_at', 'UPDATE')::text || ':' ||
                  has_column_privilege('registry_admin', 'registry.tenants', 'cancel_cycle', 'UPDATE')::text || ':' ||
                  has_column_privilege('ops_reader', 'registry.tenants', 'retired_at', 'UPDATE')::text"
  pasa
  [ "$output" = "true:false:true:true:true:false:false" ]
}

@test "mora-esquema: n8n_writer fija cancelled_at una vez a la hora del servidor; no lo antedata, no lo mueve ni lo borra" {
  run sql_como n8n_writer "UPDATE tenants SET cancelled_at = now() - interval '40 days' WHERE id = $A1"
  falla_con "tenants: cancelled_at"
  run sql_como n8n_writer "UPDATE tenants SET cancelled_at = now() + interval '1 day' WHERE id = $A1"
  falla_con "tenants: cancelled_at"
  run sql_como n8n_writer "UPDATE tenants SET cancelled_at = now(), delete_scheduled_at = now() + interval '30 days' WHERE id = $A1"
  pasa
  run sql_como n8n_writer "UPDATE tenants SET cancelled_at = cancelled_at WHERE id = $A1"
  pasa
  run sql_como n8n_writer "UPDATE tenants SET cancelled_at = coalesce(cancelled_at, now()) WHERE id = $A1"
  pasa
  run sql_como n8n_writer "UPDATE tenants SET cancelled_at = now() WHERE id = $A1"
  falla_con "tenants: cancelled_at ya fijado"
  run sql_como n8n_writer "UPDATE tenants SET cancelled_at = NULL WHERE id = $A1"
  falla_con "tenants: cancelled_at ya fijado"
  # delete_scheduled_at sigue libre (92_dinero_congelado lo usa así).
  run sql_como n8n_writer "UPDATE tenants SET delete_scheduled_at = NULL WHERE id = $A1"
  pasa
  run sql_como n8n_writer "INSERT INTO tenants (client_id, subdomain, plan_id, legal_name, contact_email, referral_code, cancelled_at)
                           VALUES ('moraa08', 'mora-a08', (SELECT id FROM plans WHERE code = 'basico'), 'X', 'x@example.cl', 'RMORAA08', now())"
  falla_con "tenants: cancelled_at"
  # registry_admin (aquí el superusuario) sí corrige a mano.
  run sql "UPDATE registry.tenants SET cancelled_at = now() - interval '40 days' WHERE client_id = 'moraa01'"
  pasa
}

@test "mora-esquema: retired_at exige run retire viva o terminada y volcado presente, una vez y a la hora del servidor" {
  sql "UPDATE registry.tenants SET cancelled_at = now() - interval '40 days' WHERE client_id = 'moraa02'" >/dev/null
  run sql_como n8n_writer "UPDATE tenants SET retired_at = now() WHERE id = $A2"
  falla_con "tenants: retired_at exige"
  sql "INSERT INTO registry.provisioning_runs (tenant_id, kind, idempotency_key, status)
       SELECT id, 'retire', 'retire:moraa02:1', 'running' FROM registry.tenants WHERE client_id = 'moraa02'" >/dev/null
  run sql_como n8n_writer "UPDATE tenants SET retired_at = now() WHERE id = $A2"
  falla_con "tenants: retired_at exige"
  sql "INSERT INTO registry.tenant_resources (tenant_id, kind, provider, external_id, meta)
       SELECT id, 'retire_dump', 'r2', 'retire/moraa02/1.tar.zst.age', '$META'::jsonb
       FROM registry.tenants WHERE client_id = 'moraa02'" >/dev/null
  run sql_como n8n_writer "UPDATE tenants SET retired_at = now() - interval '1 day' WHERE id = $A2"
  falla_con "tenants: retired_at debe ser la hora del servidor"
  run sql_como n8n_writer "UPDATE tenants SET retired_at = now() WHERE id = $A2"
  pasa
  run sql_como n8n_writer "UPDATE tenants SET retired_at = now() WHERE id = $A2"
  falla_con "tenants: retired_at ya fijado"
  run sql_como n8n_writer "UPDATE tenants SET retired_at = NULL WHERE id = $A2"
  falla_con "tenants: retired_at ya fijado"
}

@test "mora-esquema: el congelador mide con clock_timestamp(), nunca con now() (una transacción larga no antedata)" {
  # Un test temporal real es inviable con 5 minutos de tolerancia: se prueba la definición (crítica B2).
  run sql "SELECT (pg_get_functiondef('registry.tenants_calendar_freeze()'::regprocedure) ~ 'now\(\)')::text || ':' ||
                  (pg_get_functiondef('registry.tenants_calendar_freeze()'::regprocedure) ~ 'clock_timestamp\(\)')::text"
  pasa
  [ "$output" = "false:true" ]
}
```

### 1.c Verificación

**Tramo A — el constructor** copia el test (sin tocar todavía la migración) y corre solo lo liviano:

```bash
bash $S/verificar.sh mora-calendario 1 'bats --count tests/99_mora_1_esquema.bats'
bash $S/verificar.sh mora-calendario 1 'make lint'
```

(`bats --count` debe imprimir `6`.) Commit SOLO del test: `git commit --only -- tests/99_mora_1_esquema.bats -m "test(mora): esquema del calendario 30/60/120 y fechas congeladas (rojo de la Tarea 1 de 0021)"`

**Orquestador — rojo** (run del PUNTO DE CONTROL 1, compartido por las Tareas 1–5):

```bash
bash $S/verificar.sh mora-calendario 1 --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'
```

**Tramo B — el constructor** escribe la sección de la migración y corre solo lo liviano:

```bash
bash $S/verificar.sh mora-calendario 1 'grep -q "^SET ROLE registry_owner;" migraciones/0021_mora_calendario.sql && grep -q "^RESET ROLE;" migraciones/0021_mora_calendario.sql'
bash $S/verificar.sh mora-calendario 1 'make lint'
```

**Orquestador — verde** (run del PUNTO DE CONTROL 2, compartido por las Tareas 1–6):

```bash
bash $S/verificar.sh mora-calendario 1 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Esperado: rojo antes de la migración (las definiciones no traen los valores nuevos, no existen las columnas); verde
después, 6 tests `ok`.

Commit de la implementación (tramo B): `git commit --only -- migraciones/0021_mora_calendario.sql -m "feat(mora): acciones, runs y recurso del calendario 30/60/120 y fechas de cancelación y retiro congeladas"`

**Criterios:** los tres CHECK con el mismo nombre y validados; `cancel_cycle` sin GRANT de escritura para nadie;
`cancelled_at`/`retired_at` solo NULL → hora del servidor (`clock_timestamp()`, sin `now()` en la función) para quien
no es `registry_admin`.

---

## Tarea 2: el volcado de retiro (`retire_dump`)

**Archivos:** `migraciones/0021_mora_calendario.sql` (sección 3 y sus permisos), `tests/99_mora_2_volcado.bats` (nuevo).

### 2.a Migración

`registry.tenant_resources_retire_dump_guard()` (SECURITY INVOKER, `SET search_path = pg_catalog, pg_temp`), trigger
`tenant_resources_retire_dump_guard BEFORE INSERT OR UPDATE ON registry.tenant_resources FOR EACH ROW`, e índice:

```sql
CREATE UNIQUE INDEX tenant_resources_one_retire_dump ON registry.tenant_resources (tenant_id)
  WHERE kind = 'retire_dump' AND status <> 'deleted';
```

Lógica exacta de la función:

```sql
DECLARE
  v_prefijo    text;
  v_verificado timestamptz;
  v_borrar     timestamptz;
BEGIN
  -- Inmutable salvo el estado, para quien no es registry_admin (también impide convertir otro recurso en volcado).
  IF TG_OP = 'UPDATE' AND 'retire_dump' IN (OLD.kind, NEW.kind) AND NOT registry.is_registry_admin() THEN
    IF NEW.tenant_id IS DISTINCT FROM OLD.tenant_id OR NEW.kind IS DISTINCT FROM OLD.kind
       OR NEW.provider IS DISTINCT FROM OLD.provider OR NEW.external_id IS DISTINCT FROM OLD.external_id
       OR NEW.meta IS DISTINCT FROM OLD.meta THEN
      RAISE EXCEPTION 'tenant_resources: retire_dump es inmutable salvo su estado (solo registry_admin; rol actual: %)', current_user
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    IF NEW.status IS DISTINCT FROM OLD.status AND NOT (OLD.status = 'present' AND NEW.status = 'deleted') THEN
      RAISE EXCEPTION 'tenant_resources: retire_dump solo pasa de present a deleted (% -> %)', OLD.status, NEW.status
        USING ERRCODE = 'insufficient_privilege';
    END IF;
  END IF;
  IF NEW.kind <> 'retire_dump' THEN
    RETURN NEW;
  END IF;
  -- Forma: vale para TODOS los roles, superusuario incluido (como las claves de marca, 0001 [C5]).
  IF NEW.provider <> 'r2' THEN
    RAISE EXCEPTION 'tenant_resources: retire_dump va en r2 (recibido %)', NEW.provider USING ERRCODE = 'check_violation';
  END IF;
  SELECT 'retire/' || t.client_id || '/' INTO v_prefijo FROM registry.tenants t WHERE t.id = NEW.tenant_id;
  IF v_prefijo IS NULL THEN
    RETURN NEW;  -- tenant inexistente: lo rechaza la FK
  END IF;
  IF NOT starts_with(NEW.external_id, v_prefijo) OR NEW.external_id !~ '^[A-Za-z0-9._/-]+$'
     OR NEW.external_id ~ '(^|/)\.\.?(/|$)' THEN
    RAISE EXCEPTION 'tenant_resources: retire_dump % debe quedar bajo %', NEW.external_id, v_prefijo
      USING ERRCODE = 'check_violation';
  END IF;
  IF jsonb_typeof(NEW.meta) IS DISTINCT FROM 'object' THEN
    RAISE EXCEPTION 'tenant_resources: retire_dump exige meta como objeto' USING ERRCODE = 'check_violation';
  END IF;
  IF coalesce(NEW.meta->>'sha256', '') !~ '^[0-9a-f]{64}$' THEN
    RAISE EXCEPTION 'tenant_resources: retire_dump exige meta.sha256 (64 hex)' USING ERRCODE = 'check_violation';
  END IF;
  IF coalesce(NEW.meta->>'key_id', '') !~ '^[A-Za-z0-9._:@/-]{1,128}$' THEN
    RAISE EXCEPTION 'tenant_resources: retire_dump exige meta.key_id (identificador de la clave, nunca la clave)'
      USING ERRCODE = 'check_violation';
  END IF;
  IF EXISTS (SELECT 1 FROM jsonb_object_keys(NEW.meta) AS k(nombre)
             WHERE lower(k.nombre) IN ('key', 'clave', 'secret', 'secreto', 'password', 'passphrase', 'token',
                                       'private_key', 'secret_key', 'age_identity')) THEN
    RAISE EXCEPTION 'tenant_resources: retire_dump no guarda claves ni secretos en meta' USING ERRCODE = 'check_violation';
  END IF;
  BEGIN
    v_verificado := (NEW.meta->>'verified_at')::timestamptz;
    v_borrar := (NEW.meta->>'delete_after')::timestamptz;
  EXCEPTION WHEN invalid_datetime_format OR datetime_field_overflow THEN
    v_verificado := NULL;
  END;
  IF v_verificado IS NULL OR v_borrar IS NULL OR v_borrar < v_verificado + interval '60 days' THEN
    RAISE EXCEPTION 'tenant_resources: retire_dump exige meta.verified_at y meta.delete_after >= verified_at + 60 días'
      USING ERRCODE = 'check_violation';
  END IF;
  RETURN NEW;
END
```

Permisos: `REVOKE ALL ON FUNCTION registry.tenant_resources_retire_dump_guard() FROM PUBLIC;`

### 2.b Test de aceptación: `tests/99_mora_2_volcado.bats` (copiar tal cual)

```bash
#!/usr/bin/env bats
# Migración 0021 (2/5): el volcado de retiro (tenant_resources kind retire_dump). Va en r2, bajo
# retire/<CLIENT_ID>/ del propio tenant, con huella, identificador de clave (nunca la clave), fecha de verificación y
# fecha de borrado prevista a >= 60 días; uno vivo por tenant; n8n_writer solo lo marca deleted.

load helpers

setup_file() {
  load helpers
  reiniciar_bd
  sembrar_planes
  crear_tenant morab01 mora-b01 >/dev/null
  crear_tenant morab02 mora-b02 >/dev/null
}

SHA=0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef

meta() { # meta [sha256] [key_id] [verified_at] [delete_after] [json extra sin llaves]
  printf '{"sha256":"%s","key_id":"%s","verified_at":"%s","delete_after":"%s"%s}' \
    "${1:-$SHA}" "${2:-age:morab01:2026-12}" "${3:-2026-12-01T10:00:00Z}" "${4:-2027-02-01T10:00:00Z}" "${5:+,$5}"
}

volcado() { # volcado <client_id> <external_id> <meta json> [provider]
  sql_como n8n_writer "INSERT INTO tenant_resources (tenant_id, kind, provider, external_id, meta)
                       VALUES ((SELECT id FROM tenants WHERE client_id = '$1'), 'retire_dump', '${4:-r2}', '$2', '$3'::jsonb)
                       RETURNING id"
}

@test "mora-volcado: n8n_writer registra el volcado verificado en r2 bajo retire/<CLIENT_ID>/" {
  run volcado morab01 retire/morab01/2026-12-01.tar.zst.age "$(meta)"
  pasa
  run sql "SELECT meta->>'key_id' || ':' || status FROM registry.tenant_resources WHERE kind = 'retire_dump'"
  pasa
  [ "$output" = "age:morab01:2026-12:present" ]
}

@test "mora-volcado: forma rechazada (proveedor, prefijo ajeno, '..', huella, clave, fechas), también al superusuario" {
  run volcado morab02 retire/morab02/a.age "$(meta)" other
  falla_con "tenant_resources: retire_dump va en r2"
  run volcado morab02 retire/morab01/a.age "$(meta)"
  falla_con "tenant_resources: retire_dump"
  run volcado morab02 retire/morab02/../morab01/a.age "$(meta)"
  falla_con "tenant_resources: retire_dump"
  run volcado morab02 retire/morab02/a.age "$(meta abc123)"
  falla_con "tenant_resources: retire_dump exige meta.sha256"
  run volcado morab02 retire/morab02/a.age "$(meta "$SHA" "")"
  falla_con "tenant_resources: retire_dump exige meta.key_id"
  run volcado morab02 retire/morab02/a.age "$(meta "$SHA" age:x 2026-12-01T10:00:00Z 2027-02-01T10:00:00Z '"key":"no-va-aqui"')"
  falla_con "tenant_resources: retire_dump no guarda claves"
  run volcado morab02 retire/morab02/a.age "$(meta "$SHA" age:x 2026-12-01T10:00:00Z 2027-01-15T10:00:00Z)"
  falla_con "tenant_resources: retire_dump exige meta.verified_at"
  run volcado morab02 retire/morab02/a.age "$(meta "$SHA" age:x ayer 2027-02-01T10:00:00Z)"
  falla_con "tenant_resources: retire_dump exige meta.verified_at"
  run sql "INSERT INTO registry.tenant_resources (tenant_id, kind, provider, external_id, meta)
           VALUES ((SELECT id FROM registry.tenants WHERE client_id = 'morab02'), 'retire_dump', 'r2', 'retire/morab01/b.age', '$(meta)'::jsonb)"
  falla_con "tenant_resources: retire_dump"
}

@test "mora-volcado: un solo volcado vivo por tenant" {
  run volcado morab01 retire/morab01/otro.tar.zst.age "$(meta)"
  falla_con "tenant_resources_one_retire_dump"
}

@test "mora-volcado: n8n_writer no edita el volcado; solo lo pasa de present a deleted" {
  run sql_como n8n_writer "UPDATE tenant_resources SET meta = meta || '{\"key_id\":\"age:otra\"}'::jsonb WHERE kind = 'retire_dump'"
  falla_con "tenant_resources: retire_dump es inmutable"
  run sql_como n8n_writer "UPDATE tenant_resources SET external_id = 'retire/morab01/z.age' WHERE kind = 'retire_dump'"
  falla_con "tenant_resources: retire_dump es inmutable"
  run sql_como n8n_writer "UPDATE tenant_resources SET status = 'stopped' WHERE kind = 'retire_dump'"
  falla_con "tenant_resources: retire_dump solo pasa de present a deleted"
  run sql_como n8n_writer "UPDATE tenant_resources SET status = 'deleted' WHERE kind = 'retire_dump'"
  pasa
  run sql_como n8n_writer "UPDATE tenant_resources SET status = 'present' WHERE kind = 'retire_dump'"
  falla_con "tenant_resources: retire_dump solo pasa de present a deleted"
  # Borrado el anterior, cabe uno nuevo.
  run volcado morab01 retire/morab01/2027-01-01.tar.zst.age "$(meta)"
  pasa
}

@test "mora-volcado: export_archive sigue como antes y no se convierte en retire_dump" {
  run sql_como n8n_writer "INSERT INTO tenant_resources (tenant_id, kind, provider, external_id)
                           VALUES ((SELECT id FROM tenants WHERE client_id = 'morab02'), 'export_archive', 'r2', 'export/morab02/entrega.zip')"
  pasa
  run sql_como n8n_writer "UPDATE tenant_resources SET kind = 'retire_dump' WHERE kind = 'export_archive'"
  falla_con "tenant_resources: retire_dump"
}
```

### 2.c Verificación

**Tramo A — el constructor** copia el test (sin tocar todavía la migración) y corre solo lo liviano:

```bash
bash $S/verificar.sh mora-calendario 2 'bats --count tests/99_mora_2_volcado.bats'
bash $S/verificar.sh mora-calendario 2 'make lint'
```

(`bats --count` debe imprimir `5`.) Commit SOLO del test: `git commit --only -- tests/99_mora_2_volcado.bats -m "test(mora): forma y guarda del volcado de retiro (rojo de la Tarea 2 de 0021)"`

**Orquestador — rojo** (run del PUNTO DE CONTROL 1, compartido por las Tareas 1–5):

```bash
bash $S/verificar.sh mora-calendario 2 --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'
```

**Tramo B — el constructor** escribe la sección de la migración y corre solo lo liviano:

```bash
bash $S/verificar.sh mora-calendario 2 'make lint'
```

**Orquestador — verde** (run del PUNTO DE CONTROL 2, compartido por las Tareas 1–6):

```bash
bash $S/verificar.sh mora-calendario 2 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Esperado: rojo (los rechazos de forma pasan sin la guarda); verde 10 tests (5 + 5).

Commit de la implementación (tramo B): `git commit --only -- migraciones/0021_mora_calendario.sql -m "feat(mora): el volcado de retiro va en r2 bajo su tenant, con huella e identificador de clave, y no se edita"`

---

## Tarea 3: pisos de 30 y 60 días en `scheduled_actions` y en `provisioning_runs`

**Archivos:** `migraciones/0021_mora_calendario.sql` (sección 4 y sus permisos), `tests/99_mora_3_guardas.bats` (nuevo),
`tests/92_dinero_congelado.bats` (solo los dos reemplazos del punto 3).

### 3.a Migración

1. `CREATE OR REPLACE FUNCTION registry.scheduled_actions_delete_guard()` (conserva nombre, dueño y trigger de 0009;
   sigue SECURITY INVOKER; cambia a `SET search_path = pg_catalog, pg_temp`). Lógica exacta:

```sql
DECLARE
  v_protegidas constant text[] := ARRAY['permanent_delete', 'retire', 'dump_delete'];
  v_uuid_re    constant text := '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}';
  v_accion     text;
  v_origen_ok  boolean;
  v_corte      timestamptz;
  v_retiro     timestamptz;
BEGIN
  IF registry.is_registry_admin() THEN
    RETURN NEW;
  END IF;
  IF TG_OP = 'UPDATE' THEN
    IF NOT (OLD.action = ANY (v_protegidas) OR NEW.action = ANY (v_protegidas)) THEN
      RETURN NEW;
    END IF;
    v_accion := CASE WHEN NEW.action = ANY (v_protegidas) THEN NEW.action ELSE OLD.action END;
    IF NEW.action IS DISTINCT FROM OLD.action OR NEW.tenant_id IS DISTINCT FROM OLD.tenant_id
       OR NEW.reason_ref IS DISTINCT FROM OLD.reason_ref OR NEW.run_at IS DISTINCT FROM OLD.run_at THEN
      RAISE EXCEPTION 'scheduled_actions: % no se reprograma ni se reasigna (solo registry_admin; rol actual: %)', v_accion, current_user
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    IF NEW.status = 'scheduled' AND OLD.status <> 'scheduled' THEN
      RAISE EXCEPTION 'scheduled_actions: % cerrada no se revive (solo registry_admin; rol actual: %)', v_accion, current_user
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    IF OLD.action = 'dump_delete' AND NEW.status = 'cancelled' AND OLD.status <> 'cancelled' THEN
      RAISE EXCEPTION 'scheduled_actions: dump_delete no se cancela: el volcado se borra a los 120 días (solo registry_admin; rol actual: %)', current_user
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    RETURN NEW;
  END IF;

  -- INSERT
  IF NEW.action = 'permanent_delete' THEN
    -- Origen y piso de 7 días como en 0009 (mismos mensajes: tests/92_dinero_congelado.bats), con nombres calificados
    -- y clock_timestamp(). Nuevo (crítica B1): el origen cancel: además exige cancelación, su piso de 30 días y, tras
    -- un retiro, el volcado presente. El origen trial: no cambia.
    SELECT CASE
             WHEN NEW.reason_ref ~ ('^cancel:' || v_uuid_re || '$') THEN
               EXISTS (SELECT 1 FROM registry.provisioning_runs r
                       WHERE r.uuid = substr(NEW.reason_ref, 8)::uuid AND r.tenant_id = NEW.tenant_id AND r.kind = 'cancel')
             WHEN NEW.reason_ref LIKE 'trial:%' THEN
               EXISTS (SELECT 1 FROM registry.tenants t
                       WHERE t.id = NEW.tenant_id AND NEW.reason_ref = 'trial:' || t.client_id AND t.status = 'hibernated')
             ELSE false
           END INTO v_origen_ok;
    IF NOT v_origen_ok THEN
      RAISE EXCEPTION 'scheduled_actions: permanent_delete con origen desconocido (%): solo cancel:<run cancel del tenant> o trial:<CLIENT_ID> hibernado', NEW.reason_ref
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    IF NEW.run_at < clock_timestamp() + interval '7 days' THEN
      RAISE EXCEPTION 'scheduled_actions: permanent_delete exige run_at >= now() + 7 días (recibido %)', NEW.run_at
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    IF NEW.reason_ref LIKE 'cancel:%' THEN
      -- FOR SHARE: espera a un deshacer_cancelacion en curso y ve su resultado.
      SELECT t.cancelled_at, t.retired_at INTO v_corte, v_retiro
        FROM registry.tenants t WHERE t.id = NEW.tenant_id FOR SHARE;
      IF v_corte IS NULL THEN
        RAISE EXCEPTION 'scheduled_actions: permanent_delete exige un tenant cancelado (cancelled_at)'
          USING ERRCODE = 'insufficient_privilege';
      END IF;
      IF NEW.run_at < v_corte + interval '30 days' THEN
        RAISE EXCEPTION 'scheduled_actions: permanent_delete exige run_at >= cancelled_at + 30 días (cancelado %, recibido %)', v_corte, NEW.run_at
          USING ERRCODE = 'insufficient_privilege';
      END IF;
      IF v_retiro IS NOT NULL AND NOT EXISTS (
           SELECT 1 FROM registry.tenant_resources x
           WHERE x.tenant_id = NEW.tenant_id AND x.kind = 'retire_dump' AND x.status = 'present') THEN
        RAISE EXCEPTION 'scheduled_actions: permanent_delete tras un retiro exige un retire_dump presente'
          USING ERRCODE = 'insufficient_privilege';
      END IF;
    END IF;

  ELSIF NEW.action = 'cancel_after_dunning' THEN
    IF NEW.reason_ref !~ '^invoice:[0-9]{1,19}$' THEN
      RAISE EXCEPTION 'scheduled_actions: cancel_after_dunning exige reason_ref invoice:<id de factura> (recibido %)', NEW.reason_ref
        USING ERRCODE = 'insufficient_privilege';
    END IF;

  ELSIF NEW.action = 'retire' THEN
    -- Primero la forma (si no calza no se intenta el ::uuid), después el origen.
    IF NEW.reason_ref !~ ('^cancel:' || v_uuid_re || '$') THEN
      RAISE EXCEPTION 'scheduled_actions: retire con origen desconocido (%): solo cancel:<run cancel del tenant>', NEW.reason_ref
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    IF NOT EXISTS (SELECT 1 FROM registry.provisioning_runs r
                   WHERE r.uuid = substr(NEW.reason_ref, 8)::uuid AND r.tenant_id = NEW.tenant_id AND r.kind = 'cancel') THEN
      RAISE EXCEPTION 'scheduled_actions: retire con origen desconocido (%): solo cancel:<run cancel del tenant>', NEW.reason_ref
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    -- FOR SHARE: espera a un deshacer_cancelacion en curso y ve su resultado.
    SELECT t.cancelled_at INTO v_corte FROM registry.tenants t WHERE t.id = NEW.tenant_id FOR SHARE;
    IF v_corte IS NULL THEN
      RAISE EXCEPTION 'scheduled_actions: retire exige un tenant cancelado (cancelled_at)'
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    IF NEW.run_at < v_corte + interval '30 days' THEN
      RAISE EXCEPTION 'scheduled_actions: retire exige run_at >= cancelled_at + 30 días (cancelado %, recibido %)', v_corte, NEW.run_at
        USING ERRCODE = 'insufficient_privilege';
    END IF;

  ELSIF NEW.action = 'dump_delete' THEN
    IF NEW.reason_ref !~ ('^retire:' || v_uuid_re || '$') THEN
      RAISE EXCEPTION 'scheduled_actions: dump_delete solo cuelga de una run retire terminada del tenant (%)', NEW.reason_ref
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    IF NOT EXISTS (SELECT 1 FROM registry.provisioning_runs r
                   WHERE r.uuid = substr(NEW.reason_ref, 8)::uuid AND r.tenant_id = NEW.tenant_id
                     AND r.kind = 'retire' AND r.status = 'succeeded') THEN
      RAISE EXCEPTION 'scheduled_actions: dump_delete solo cuelga de una run retire terminada del tenant (%)', NEW.reason_ref
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    SELECT t.retired_at INTO v_corte FROM registry.tenants t WHERE t.id = NEW.tenant_id FOR SHARE;
    IF v_corte IS NULL THEN
      RAISE EXCEPTION 'scheduled_actions: dump_delete exige retired_at' USING ERRCODE = 'insufficient_privilege';
    END IF;
    IF NEW.run_at < v_corte + interval '60 days' THEN
      RAISE EXCEPTION 'scheduled_actions: dump_delete exige run_at >= retired_at + 60 días (retirado %, recibido %)', v_corte, NEW.run_at
        USING ERRCODE = 'insufficient_privilege';
    END IF;
  END IF;
  RETURN NEW;
END
```

2. `registry.provisioning_runs_calendar_guard()` (SECURITY INVOKER, `SET search_path = pg_catalog, pg_temp`), trigger
   `provisioning_runs_calendar_guard BEFORE INSERT OR UPDATE OF kind ON registry.provisioning_runs FOR EACH ROW`:

```sql
DECLARE
  v_corte    timestamptz;
  v_status   text;
  v_ref      text;
  v_a_status text;
  v_a_run    timestamptz;
  v_a_ref    text;
BEGIN
  IF registry.is_registry_admin() THEN
    RETURN NEW;
  END IF;
  IF TG_OP = 'UPDATE' THEN
    IF NEW.kind IS DISTINCT FROM OLD.kind
       AND (OLD.kind IN ('retire', 'dump_delete', 'delete') OR NEW.kind IN ('retire', 'dump_delete', 'delete')) THEN
      RAISE EXCEPTION 'provisioning_runs: una run no se convierte en retire/dump_delete/delete ni deja de serlo (% -> %; solo registry_admin)', OLD.kind, NEW.kind
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    RETURN NEW;
  END IF;
  -- Todas las horas con clock_timestamp(): la hora de inicio de una transacción larga no adelanta un piso.
  IF NEW.kind = 'retire' THEN
    SELECT t.cancelled_at INTO v_corte FROM registry.tenants t WHERE t.id = NEW.tenant_id FOR SHARE;
    IF v_corte IS NULL OR clock_timestamp() < v_corte + interval '30 days' THEN
      RAISE EXCEPTION 'provisioning_runs: retire solo desde cancelled_at + 30 días (cancelado %)', v_corte
        USING ERRCODE = 'insufficient_privilege';
    END IF;
  ELSIF NEW.kind = 'dump_delete' THEN
    SELECT t.retired_at INTO v_corte FROM registry.tenants t WHERE t.id = NEW.tenant_id FOR SHARE;
    IF v_corte IS NULL OR clock_timestamp() < v_corte + interval '60 days' THEN
      RAISE EXCEPTION 'provisioning_runs: dump_delete solo desde retired_at + 60 días (retirado %)', v_corte
        USING ERRCODE = 'insufficient_privilege';
    END IF;
  ELSIF NEW.kind = 'delete' THEN
    -- Crítica B1: la run delete solo nace de un permanent_delete vencido y vigente del mismo tenant. Así la crea el
    -- bundle (hefesto-bundle 02-planificador.json, nodos «Acciones vencidas» y «Crear run de borrado»):
    -- idempotency 'delete:'||client_id, params.scheduled_action_id, en la MISMA sentencia que marca la acción 'done'
    -- en otro CTE. Comparten snapshot: este trigger ve la acción todavía en 'scheduled'; por eso valen las dos.
    -- Los pisos (cancelled_at + 30, volcado tras retiro, prueba hibernada) los impone scheduled_actions_delete_guard
    -- al programar la acción, que n8n no puede reprogramar ni revivir; aquí no se duplican.
    v_ref := NEW.params->>'scheduled_action_id';
    IF v_ref IS NULL OR v_ref !~ '^[0-9]{1,18}$' THEN
      RAISE EXCEPTION 'provisioning_runs: delete exige params.scheduled_action_id de un permanent_delete vencido del tenant (recibido %)', v_ref
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    -- FOR SHARE: espera a un deshacer_cancelacion en curso (que anula las acciones) y ve su resultado.
    SELECT t.cancelled_at, t.status INTO v_corte, v_status FROM registry.tenants t WHERE t.id = NEW.tenant_id FOR SHARE;
    SELECT a.status, a.run_at, a.reason_ref INTO v_a_status, v_a_run, v_a_ref
      FROM registry.scheduled_actions a
     WHERE a.id = v_ref::bigint AND a.tenant_id = NEW.tenant_id AND a.action = 'permanent_delete';
    IF NOT FOUND OR v_a_status NOT IN ('scheduled', 'done') OR v_a_run > clock_timestamp() THEN
      RAISE EXCEPTION 'provisioning_runs: delete exige params.scheduled_action_id de un permanent_delete vencido del tenant (acción %, estado %)', v_ref, v_a_status
        USING ERRCODE = 'insufficient_privilege';
    END IF;
    -- Única comprobación extra, necesaria para cerrar B1: una acción 'done' de un ciclo anterior no autoriza un
    -- borrado después de que el cliente volvió (deshacer_cancelacion solo anula las 'scheduled'). La acción debe
    -- regir sobre el estado actual: cancel: con la cancelación vigente (run_at >= cancelled_at + 30; tras volver
    -- entre el día 30 y el 60, la nueva cancelación es posterior y la acción vieja queda corta), trial: con el
    -- tenant todavía hibernado.
    IF (v_a_ref LIKE 'cancel:%' AND (v_corte IS NULL OR v_a_run < v_corte + interval '30 days'))
       OR (v_a_ref LIKE 'trial:%' AND v_status IS DISTINCT FROM 'hibernated') THEN
      RAISE EXCEPTION 'provisioning_runs: delete con un permanent_delete que ya no rige (acción %, cancelado %, estado %)', v_ref, v_corte, v_status
        USING ERRCODE = 'insufficient_privilege';
    END IF;
  END IF;
  RETURN NEW;
END
```

Permisos: `REVOKE ALL ON FUNCTION registry.provisioning_runs_calendar_guard() FROM PUBLIC;` (la de 0009 conserva su ACL
con `CREATE OR REPLACE`).

3. **Reescritura obligada de `tests/92_dinero_congelado.bats`** (crítica B1: hoy deja pasar un `permanent_delete`
   `cancel:` sobre `din0001`, que ni está cancelado). Se reemplazan exactamente dos fragmentos y nada más:

   a. Las líneas 7-8 del comentario de cabecera, por:

```bash
# - scheduled_actions permanent_delete: solo con origen conocido (cancel:<run cancel del tenant> de un tenant
#   cancelado, a >= cancelled_at + 30 días desde la 0021, o trial:<client_id> de un tenant hibernado), run_at ≥
#   now() + 7 días, y sin reprogramar ni revivir.
```

   b. El test completo de las líneas 128-136 (`@test "acciones: permanent_delete con run cancel del tenant y 31 días
      pasa …"` hasta su `}`), por este (mismo nombre de prefijo `acciones:`, así el conteo no cambia):

```bash
@test "acciones: permanent_delete con run cancel de un tenant cancelado y 31 días pasa; sin cancelación no (zz-ejecutor schedule.deletion)" {
  local run
  run="$(sql_como n8n_writer "INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key) VALUES ($T1, 'cancel', 'cancel:din0001') RETURNING uuid")"
  # 0021 (crítica B1): sin cancelled_at no se programa el borrado, aunque la run cancel exista.
  run sql_como n8n_writer "INSERT INTO scheduled_actions (tenant_id, action, run_at, reason_ref)
                           VALUES ($T1, 'permanent_delete', now() + interval '31 days', 'cancel:$run')"
  falla_con "scheduled_actions: permanent_delete exige un tenant cancelado"
  # Como hace el bundle: primero cancelled_at (una vez, hora del servidor), después el borrado a +31.
  run sql_como n8n_writer "UPDATE tenants SET cancelled_at = coalesce(cancelled_at, now()) WHERE id = $T1"
  pasa
  run sql_como n8n_writer "INSERT INTO scheduled_actions (tenant_id, action, run_at, reason_ref)
                           VALUES ($T1, 'permanent_delete', now() + interval '31 days', 'cancel:$run'),
                                  ($T1, 'permanent_delete_warning', now() + interval '30 days', 'cancel:$run'),
                                  ($T1, 'export_reminder_7d', now() + interval '7 days', 'cancel:$run')"
  pasa
}
```

   Rojo de este reemplazo: antes de la sección 4 de la migración, el primer `falla_con` falla (el guardián de 0009
   acepta el borrado sin cancelación); lo registra el `--rojo` de la Tarea 3, cuyo filtro incluye `acciones:`.
   Los otros cuatro tests `acciones:` de 92 no se tocan y siguen verdes (sus casos fallan antes, por origen o por
   los 7 días, o son de `trial:`).

### 3.b Test de aceptación: `tests/99_mora_3_guardas.bats` (copiar tal cual)

```bash
#!/usr/bin/env bats
# Migración 0021 (3/5): pisos duros del calendario. retire solo colgando de la run cancel del propio tenant y a
# >= cancelled_at + 30 días; dump_delete solo colgando de una run retire terminada y a >= retired_at + 60 días; sin
# reprogramar, reasignar, convertir ni revivir; retire se puede cancelar (vuelta del cliente) y dump_delete no. Las
# runs retire/dump_delete/delete tampoco nacen antes de su plazo. Una tabla temporal no engaña al guardián.
# permanent_delete trial: sigue como en 0009; con cancel: exige cancelación, cancelled_at + 30 y volcado tras retiro.

load helpers

setup_file() {
  load helpers
  reiniciar_bd
  sembrar_planes
  sql "INSERT INTO registry.servers (name, role, ram_total_mb) VALUES ('morasrv3', 'tenants', 8192)" >/dev/null
  local c
  for c in morac01 morac02 morac03 morac04 morac05 morac06; do
    crear_tenant "$c" "mora-${c#mora}" >/dev/null
  done
  sql "UPDATE registry.tenants SET status = 'suspended', suspended_at = now() - interval '50 days',
         server_id = (SELECT id FROM registry.servers WHERE name = 'morasrv3')
       WHERE client_id IN ('morac01', 'morac02', 'morac03', 'morac05', 'morac06')" >/dev/null
  sql "UPDATE registry.tenants SET cancelled_at = now() - interval '40 days' WHERE client_id IN ('morac01', 'morac02')" >/dev/null
  sql "UPDATE registry.tenants SET cancelled_at = now() - interval '10 days' WHERE client_id = 'morac03'" >/dev/null
  sql "UPDATE registry.tenants SET status = 'hibernated', hibernated_at = now() WHERE client_id = 'morac04'" >/dev/null
  # Run cancel terminada en 01, 02, 03 y 06 (06 NO está cancelado); run suspend en 06.
  sql "INSERT INTO registry.provisioning_runs (tenant_id, kind, idempotency_key, status)
       SELECT id, 'cancel', 'cancel:' || client_id || ':1', 'succeeded' FROM registry.tenants
       WHERE client_id IN ('morac01', 'morac02', 'morac03', 'morac06')" >/dev/null
  sql "INSERT INTO registry.provisioning_runs (tenant_id, kind, idempotency_key, status)
       SELECT id, 'suspend', 'suspend:morac06:1', 'succeeded' FROM registry.tenants WHERE client_id = 'morac06'" >/dev/null
}

teardown_file() {
  load helpers
  sql "REVOKE TEMPORARY ON DATABASE $BD FROM n8n_writer" >/dev/null 2>&1 || true
}

run_uuid() { sql "SELECT uuid FROM registry.provisioning_runs WHERE idempotency_key = '$1'"; }

accion() { # accion <client_id> <action> <expresión run_at sobre tenants> <reason_ref>
  sql_como n8n_writer "INSERT INTO scheduled_actions (tenant_id, action, run_at, reason_ref)
                       SELECT id, '$2', $3, '$4' FROM tenants WHERE client_id = '$1'"
}

upd_accion() { # upd_accion <client_id> <action> <SET ...>
  sql_como n8n_writer "UPDATE scheduled_actions SET $3
                       WHERE tenant_id = (SELECT id FROM tenants WHERE client_id = '$1') AND action = '$2'"
}

@test "mora-guardas: retire colgado de la run cancel del tenant a cancelled_at + 30 días pasa (n8n_writer)" {
  run accion morac01 retire "cancelled_at + interval '30 days'" "cancel:$(run_uuid cancel:morac01:1)"
  pasa
}

@test "mora-guardas: retire no se adelanta ni un día respecto de cancelled_at + 30" {
  local u3
  u3="$(run_uuid cancel:morac03:1)"
  run accion morac03 retire "cancelled_at + interval '29 days'" "cancel:$u3"
  falla_con "scheduled_actions: retire exige run_at >= cancelled_at + 30 días"
  run accion morac03 retire "now()" "cancel:$u3"
  falla_con "scheduled_actions: retire exige run_at >= cancelled_at + 30 días"
  run accion morac03 retire "cancelled_at + interval '30 days'" "cancel:$u3"
  pasa
}

@test "mora-guardas: retire no cuelga de una run de otro tenant, de otro kind ni de un origen inventado" {
  run accion morac03 retire "now() + interval '400 days'" "cancel:$(run_uuid cancel:morac02:1)"
  falla_con "scheduled_actions: retire con origen desconocido"
  run accion morac06 retire "now() + interval '400 days'" "cancel:$(run_uuid suspend:morac06:1)"
  falla_con "scheduled_actions: retire con origen desconocido"
  run accion morac03 retire "now() + interval '400 days'" "invoice:1"
  falla_con "scheduled_actions: retire con origen desconocido"
  run accion morac03 retire "now() + interval '400 days'" "cancel:no-es-un-uuid"
  falla_con "scheduled_actions: retire con origen desconocido"
  # Run cancel propia pero el tenant no está cancelado.
  run accion morac06 retire "now() + interval '400 days'" "cancel:$(run_uuid cancel:morac06:1)"
  falla_con "scheduled_actions: retire exige un tenant cancelado"
}

@test "mora-guardas: retire no se reprograma, reasigna, convierte ni revive; sí se cancela (el cliente volvió)" {
  run upd_accion morac01 retire "run_at = run_at - interval '1 day'"
  falla_con "scheduled_actions: retire no se reprograma"
  run upd_accion morac01 retire "run_at = run_at + interval '1 day'"
  falla_con "scheduled_actions: retire no se reprograma"
  run upd_accion morac01 retire "reason_ref = 'cancel:$(run_uuid cancel:morac02:1)'"
  falla_con "scheduled_actions: retire no se reprograma"
  run accion morac03 export_reminder_7d "now() + interval '7 days'" "cancel:$(run_uuid cancel:morac03:1)"
  pasa
  run upd_accion morac03 export_reminder_7d "action = 'retire'"
  falla_con "scheduled_actions: retire no se reprograma"
  run upd_accion morac03 retire "status = 'cancelled', done_at = now()"
  pasa
  run upd_accion morac03 retire "status = 'scheduled', done_at = NULL"
  falla_con "scheduled_actions: retire cerrada no se revive"
}

@test "mora-guardas: dump_delete solo de una run retire terminada del tenant y a retired_at + 60 días; no se cancela" {
  local ur
  sql "INSERT INTO registry.provisioning_runs (tenant_id, kind, idempotency_key, status)
       SELECT id, 'retire', 'retire:morac01:1', 'running' FROM registry.tenants WHERE client_id = 'morac01'" >/dev/null
  ur="$(run_uuid retire:morac01:1)"
  run accion morac01 dump_delete "now() + interval '400 days'" "retire:$ur"
  falla_con "scheduled_actions: dump_delete solo cuelga de una run retire terminada"
  sql "UPDATE registry.provisioning_runs SET status = 'succeeded' WHERE idempotency_key = 'retire:morac01:1'" >/dev/null
  sql "UPDATE registry.tenants SET retired_at = now() - interval '10 days' WHERE client_id = 'morac01'" >/dev/null
  sql "INSERT INTO registry.provisioning_runs (tenant_id, kind, idempotency_key, status)
       SELECT id, 'retire', 'retire:morac02:1', 'succeeded' FROM registry.tenants WHERE client_id = 'morac02'" >/dev/null
  run accion morac01 dump_delete "retired_at + interval '59 days'" "retire:$ur"
  falla_con "scheduled_actions: dump_delete exige run_at >= retired_at + 60 días"
  run accion morac01 dump_delete "now() + interval '400 days'" "retire:$(run_uuid cancel:morac01:1)"
  falla_con "scheduled_actions: dump_delete solo cuelga de una run retire terminada"
  run accion morac01 dump_delete "now() + interval '400 days'" "retire:$(run_uuid retire:morac02:1)"
  falla_con "scheduled_actions: dump_delete solo cuelga de una run retire terminada"
  run accion morac01 dump_delete "retired_at + interval '60 days'" "retire:$ur"
  pasa
  run upd_accion morac01 dump_delete "run_at = run_at - interval '1 hour'"
  falla_con "scheduled_actions: dump_delete no se reprograma"
  run upd_accion morac01 dump_delete "status = 'cancelled', done_at = now()"
  falla_con "scheduled_actions: dump_delete no se cancela"
  run upd_accion morac01 dump_delete "status = 'done', done_at = now()"
  pasa
}

@test "mora-guardas: las runs retire y dump_delete no nacen antes de su plazo ni por conversión" {
  run sql_como n8n_writer "INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key)
                           VALUES ((SELECT id FROM tenants WHERE client_id = 'morac03'), 'retire', 'retire:morac03:1')"
  falla_con "provisioning_runs: retire solo desde cancelled_at + 30 días"
  run sql_como n8n_writer "INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key)
                           VALUES ((SELECT id FROM tenants WHERE client_id = 'morac06'), 'retire', 'retire:morac06:1')"
  falla_con "provisioning_runs: retire solo desde cancelled_at + 30 días"
  run sql_como n8n_writer "INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key)
                           VALUES ((SELECT id FROM tenants WHERE client_id = 'morac01'), 'retire', 'retire:morac01:2')"
  pasa
  sql "UPDATE registry.provisioning_runs SET status = 'cancelled' WHERE idempotency_key = 'retire:morac01:2'" >/dev/null
  # morac01 se retiró hace 10 días.
  run sql_como n8n_writer "INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key)
                           VALUES ((SELECT id FROM tenants WHERE client_id = 'morac01'), 'dump_delete', 'dump_delete:morac01:1')"
  falla_con "provisioning_runs: dump_delete solo desde retired_at + 60 días"
  sql "UPDATE registry.tenants SET retired_at = now() - interval '61 days' WHERE client_id = 'morac01'" >/dev/null
  run sql_como n8n_writer "INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key)
                           VALUES ((SELECT id FROM tenants WHERE client_id = 'morac01'), 'dump_delete', 'dump_delete:morac01:1')"
  pasa
  sql "UPDATE registry.provisioning_runs SET status = 'succeeded' WHERE idempotency_key = 'dump_delete:morac01:1'" >/dev/null
  run sql_como n8n_writer "UPDATE provisioning_runs SET kind = 'retire' WHERE idempotency_key = 'suspend:morac06:1'"
  falla_con "provisioning_runs: una run no se convierte"
  run sql_como n8n_writer "UPDATE provisioning_runs SET kind = 'delete' WHERE idempotency_key = 'retire:morac01:2'"
  falla_con "provisioning_runs: una run no se convierte"
}

@test "mora-guardas: una tabla temporal con una run cancel y un cancelled_at falsos no engaña al guardián" {
  sql "GRANT TEMPORARY ON DATABASE $BD TO n8n_writer" >/dev/null
  run psql_como n8n_writer <<'SQL'
CREATE TEMP TABLE tenants (id bigint, client_id text, status text, cancelled_at timestamptz, retired_at timestamptz);
INSERT INTO tenants SELECT id, client_id, status, now() - interval '400 days', now() - interval '400 days'
  FROM registry.tenants WHERE client_id = 'morac03';
CREATE TEMP TABLE provisioning_runs (id bigint, uuid uuid, tenant_id bigint, kind text, status text);
INSERT INTO provisioning_runs SELECT 1, '00000000-0000-4000-8000-000000000001', id, 'cancel', 'succeeded'
  FROM registry.tenants WHERE client_id = 'morac03';
SET search_path = pg_temp, registry;
INSERT INTO registry.scheduled_actions (tenant_id, action, run_at, reason_ref)
  VALUES ((SELECT id FROM registry.tenants WHERE client_id = 'morac03'), 'retire', now(),
          'cancel:00000000-0000-4000-8000-000000000001');
SQL
  falla_con "scheduled_actions: retire"
  sql "REVOKE TEMPORARY ON DATABASE $BD FROM n8n_writer" >/dev/null
}

@test "mora-guardas: permanent_delete cancel: exige cancelación, cancelled_at + 30 y volcado tras retiro; trial: como en 0009" {
  local u5
  u5="$(sql_como n8n_writer "INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key)
                             VALUES ((SELECT id FROM tenants WHERE client_id = 'morac05'), 'cancel', 'cancel:morac05') RETURNING uuid")"
  # morac05 tiene su run cancel pero no está cancelado (crítica B1).
  run accion morac05 permanent_delete "now() + interval '31 days'" "cancel:$u5"
  falla_con "scheduled_actions: permanent_delete exige un tenant cancelado"
  run sql_como n8n_writer "UPDATE tenants SET cancelled_at = now() WHERE client_id = 'morac05'"
  pasa
  # Pasa los 7 días de 0009 pero no el piso de 30.
  run accion morac05 permanent_delete "cancelled_at + interval '10 days'" "cancel:$u5"
  falla_con "scheduled_actions: permanent_delete exige run_at >= cancelled_at + 30 días"
  run accion morac05 permanent_delete "cancelled_at + interval '31 days'" "cancel:$u5"
  pasa
  run accion morac05 permanent_delete_warning "now() + interval '30 days'" "cancel:$u5"
  pasa
  # morac01: cancelado hace 40 días y retirado (test de dump_delete) sin retire_dump: no se borra sin volcado.
  run accion morac01 permanent_delete "now() + interval '31 days'" "cancel:$(run_uuid cancel:morac01:1)"
  falla_con "scheduled_actions: permanent_delete tras un retiro exige un retire_dump presente"
  run accion morac04 permanent_delete "now() + interval '1 day'" "trial:morac04"
  falla_con "scheduled_actions: permanent_delete exige run_at >= now() + 7 días"
  run accion morac04 permanent_delete "now() + interval '31 days'" "trial:morac04"
  pasa
  run accion morac05 permanent_delete "now() + interval '31 days'" "trial:morac05"
  falla_con "scheduled_actions: permanent_delete con origen desconocido"
  run upd_accion morac05 permanent_delete "run_at = now()"
  falla_con "scheduled_actions: permanent_delete no se reprograma"
  run upd_accion morac05 permanent_delete "status = 'cancelled', done_at = now()"
  pasa
}

@test "mora-guardas: la run delete solo nace de un permanent_delete vencido y vigente del tenant (forma del bundle 02)" {
  local d="provisioning_runs: delete exige params.scheduled_action_id de un permanent_delete vencido del tenant"
  local v="provisioning_runs: delete con un permanent_delete que ya no rige"
  local a2 a4 a5
  pd_id() { sql "SELECT id FROM registry.scheduled_actions WHERE action = 'permanent_delete'
                 AND tenant_id = (SELECT id FROM registry.tenants WHERE client_id = '$1') ORDER BY id DESC LIMIT 1"; }
  run_delete() { # run_delete <client_id> <clave> <params jsonb>
    sql_como n8n_writer "INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key, params)
                         VALUES ((SELECT id FROM tenants WHERE client_id = '$1'), 'delete', '$2', '$3'::jsonb)"; }
  # Reproduce el CTE de 02-planificador.json: en UNA sentencia marca la acción 'done' e inserta la run.
  run_bundle() { # run_bundle <client_id> <id de la acción>
    sql_como n8n_writer "WITH v AS (
                           UPDATE scheduled_actions SET status = 'done', done_at = now()
                            WHERE id = $2 AND status = 'scheduled' RETURNING id, tenant_id)
                         INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key, params)
                         SELECT v.tenant_id, 'delete', 'delete:$1', jsonb_build_object('scheduled_action_id', v.id) FROM v
                         RETURNING 1"; }
  # morac02 (cancelado hace 40 días): permanent_delete ya vencido. Lo siembra el superusuario (n8n no programa en
  # el pasado); cumple el piso: run_at >= cancelled_at + 30.
  sql "INSERT INTO registry.scheduled_actions (tenant_id, action, run_at, reason_ref)
       SELECT id, 'permanent_delete', now() - interval '1 minute',
              'cancel:' || (SELECT uuid FROM registry.provisioning_runs WHERE idempotency_key = 'cancel:morac02:1')
       FROM registry.tenants WHERE client_id = 'morac02'" >/dev/null
  a2="$(pd_id morac02)"; a4="$(pd_id morac04)"; a5="$(pd_id morac05)"
  # Sin scheduled_action_id, con uno que no es número, de otro tenant, no vencido (trial de morac04 a +31) o anulado
  # (morac05: el test anterior lo pasó a 'cancelled', como la pausa del admin).
  run run_delete morac02 delete:morac02 '{}'
  falla_con "$d"
  run run_delete morac02 delete:morac02 '{"scheduled_action_id": "x"}'
  falla_con "$d"
  run run_delete morac03 delete:morac03 "{\"scheduled_action_id\": $a2}"
  falla_con "$d"
  run run_delete morac04 delete:morac04 "{\"scheduled_action_id\": $a4}"
  falla_con "$d"
  run run_delete morac05 delete:morac05 "{\"scheduled_action_id\": $a5}"
  falla_con "$d"
  # Forma del bundle con la acción vencida en 'scheduled': pasa, y la acción queda 'done'.
  run run_bundle morac02 "$a2"
  pasa
  [ "$output" = "1" ]
  run sql "SELECT status FROM registry.scheduled_actions WHERE id = $a2"
  [ "$output" = "done" ]
  # La acción 'done' de un ciclo anterior no autoriza otro borrado tras volver y cancelar de nuevo.
  sql "UPDATE registry.provisioning_runs SET status = 'cancelled' WHERE idempotency_key = 'delete:morac02'" >/dev/null
  sql "UPDATE registry.tenants SET cancelled_at = now() WHERE client_id = 'morac02'" >/dev/null
  run run_delete morac02 delete:morac02:2 "{\"scheduled_action_id\": $a2}"
  falla_con "$v"
  # Prueba hibernada: cuando su trial: vence (el superusuario mueve run_at) pasa por la misma forma.
  sql "UPDATE registry.scheduled_actions SET run_at = now() - interval '1 minute' WHERE id = $a4" >/dev/null
  run run_bundle morac04 "$a4"
  pasa
  # Tampoco por conversión.
  run sql_como n8n_writer "UPDATE provisioning_runs SET kind = 'delete' WHERE idempotency_key = 'suspend:morac06:1'"
  falla_con "provisioning_runs: una run no se convierte"
  # Crítica B2: el guardián de runs no usa now().
  run sql "SELECT (pg_get_functiondef('registry.provisioning_runs_calendar_guard()'::regprocedure) ~ 'now\(\)')::text"
  pasa
  [ "$output" = "false" ]
}

@test "mora-guardas: cancel_after_dunning exige invoice:<n> y no es una acción protegida" {
  run accion morac06 cancel_after_dunning "now() + interval '20 days'" "invoice:4242"
  pasa
  run accion morac06 cancel_after_dunning "now() + interval '20 days'" "manual:ya"
  falla_con "scheduled_actions: cancel_after_dunning exige reason_ref invoice:"
  run upd_accion morac06 cancel_after_dunning "run_at = now() + interval '5 days'"
  pasa
}

@test "mora-guardas: el superusuario (operación manual) sí mueve el run_at de un retire" {
  run sql "UPDATE registry.scheduled_actions SET run_at = now() WHERE action = 'retire'
           AND tenant_id = (SELECT id FROM registry.tenants WHERE client_id = 'morac01')"
  pasa
}

@test "mora-guardas: los cuatro guardianes son SECURITY INVOKER con search_path pg_catalog, pg_temp" {
  run sql "SELECT string_agg(p.proname || ':' || p.prosecdef || ':' || array_to_string(p.proconfig, ';'), ' '
                             ORDER BY p.proname COLLATE \"C\")
           FROM pg_proc p JOIN pg_namespace n ON n.oid = p.pronamespace
           WHERE n.nspname = 'registry' AND p.proname IN ('scheduled_actions_delete_guard', 'provisioning_runs_calendar_guard',
                                                          'tenants_calendar_freeze', 'tenant_resources_retire_dump_guard')"
  pasa
  [ "$output" = "provisioning_runs_calendar_guard:false:search_path=pg_catalog, pg_temp scheduled_actions_delete_guard:false:search_path=pg_catalog, pg_temp tenant_resources_retire_dump_guard:false:search_path=pg_catalog, pg_temp tenants_calendar_freeze:false:search_path=pg_catalog, pg_temp" ]
}
```

### 3.c Verificación

**Tramo A — el constructor** copia el test (sin tocar todavía la migración) y corre solo lo liviano:

```bash
bash $S/verificar.sh mora-calendario 3 'bats --count tests/99_mora_3_guardas.bats'
bash $S/verificar.sh mora-calendario 3 'make lint'
```

(`bats --count` debe imprimir `12`.) Commit SOLO del test: `git commit --only -- tests/99_mora_3_guardas.bats tests/92_dinero_congelado.bats -m "test(mora): pisos de 30 y 60 días y borrado sin cancelación rechazado (rojo de la Tarea 3 de 0021)"`

**Orquestador — rojo** (run del PUNTO DE CONTROL 1, compartido por las Tareas 1–5):

```bash
bash $S/verificar.sh mora-calendario 3 --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'
```

**Tramo B — el constructor** escribe la sección de la migración y corre solo lo liviano:

```bash
bash $S/verificar.sh mora-calendario 3 'make lint'
```

**Orquestador — verde** (run del PUNTO DE CONTROL 2, compartido por las Tareas 1–6):

```bash
bash $S/verificar.sh mora-calendario 3 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

La suite completa del CI incluye los tests `acciones: …` de `92_dinero_congelado.bats` (guardián de 0009, que se reemplaza aquí).
Esperado: rojo (retire/dump_delete no protegidos, sin guarda de runs, y el `acciones:` reescrito de 92 acepta el
borrado sin cancelación); verde **28 tests**: 6 `mora-esquema:` + 5 `mora-volcado:` + 12 `mora-guardas:` + 5
`acciones:` de 92 (líneas 128, 138, 144, 167 y 181; el reemplazo conserva el prefijo). El 26 que pedía la crítica
(M2) era 5 + 5 + 11 + 5; esta versión suma un test a la Tarea 1 (B2) y otro a la Tarea 3 (run `delete`, B1).

Commit de la implementación (tramo B): `git commit --only -- migraciones/0021_mora_calendario.sql -m "feat(mora): pisos de 30 y 60 días para retirar, borrar el volcado y borrar el tenant, en acciones programadas y en runs"`

---

## Tarea 4: `deshacer_cancelacion` y segundo ciclo de cancelación (D21)

**Archivos:** `migraciones/0021_mora_calendario.sql` (sección 5 y sus permisos), `tests/99_mora_4_deshacer.bats` (nuevo).

### 4.a Migración

```sql
CREATE FUNCTION registry.deshacer_cancelacion(p_client_id text) RETURNS boolean
LANGUAGE plpgsql SECURITY DEFINER
SET search_path = pg_catalog, pg_temp AS $$
DECLARE
  v_id        bigint;
  v_status    text;
  v_cancelado timestamptz;
  v_borrado   timestamptz;
  v_retirado  timestamptz;
  v_ciclo     integer;
  v_anuladas  integer;
BEGIN
  SELECT t.id, t.status, t.cancelled_at, t.delete_scheduled_at, t.retired_at, t.cancel_cycle
    INTO v_id, v_status, v_cancelado, v_borrado, v_retirado, v_ciclo
    FROM registry.tenants t WHERE t.client_id = p_client_id FOR UPDATE;
  IF NOT FOUND OR v_cancelado IS NULL THEN
    RETURN false;  -- inexistente o no cancelado: nada que deshacer (idempotente)
  END IF;
  IF v_retirado IS NOT NULL OR v_status IN ('deleting', 'deleted')
     OR EXISTS (SELECT 1 FROM registry.provisioning_runs r
                WHERE r.tenant_id = v_id AND r.kind IN ('retire', 'delete', 'dump_delete') AND r.status <> 'cancelled') THEN
    RAISE EXCEPTION 'deshacer_cancelacion: el retiro o el borrado de % ya empezó; después del día 60 la vuelta es revisión manual', p_client_id
      USING ERRCODE = 'object_not_in_prerequisite_state';
  END IF;
  UPDATE registry.tenants
     SET cancelled_at = NULL, delete_scheduled_at = NULL, cancel_cycle = cancel_cycle + 1
   WHERE id = v_id;
  UPDATE registry.scheduled_actions a
     SET status = 'cancelled', done_at = now()
   WHERE a.tenant_id = v_id AND a.status = 'scheduled' AND a.reason_ref LIKE 'cancel:%'
     AND a.action IN ('retire', 'permanent_delete', 'permanent_delete_warning', 'export_reminder_7d', 'export_reminder_25d');
  GET DIAGNOSTICS v_anuladas = ROW_COUNT;
  INSERT INTO registry.audit_log (actor_type, actor_ref, tenant_id, client_id, action, subject_type, subject_id,
                                  before_state, after_state)
  VALUES ('system', session_user, v_id, p_client_id, 'tenant.cancellation_undone', 'tenant', v_id,
          jsonb_build_object('cancelled_at', v_cancelado, 'delete_scheduled_at', v_borrado, 'cancel_cycle', v_ciclo),
          jsonb_build_object('cancel_cycle', v_ciclo + 1, 'acciones_anuladas', v_anuladas));
  RETURN true;
END $$;
```

No cambia `tenants.status` ni toca `subscriptions` ni `payments` (decisión 1: suscripción nueva, la vieja queda
`cancelled`; el bundle cierra el pago viejo y crea la run `reactivate`). Permisos:

```sql
REVOKE ALL ON FUNCTION registry.deshacer_cancelacion(text) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION registry.deshacer_cancelacion(text) TO n8n_writer, registry_admin;
```

Además (crítica M3, la base hace cumplir la decisión 1): guardián `registry.subscriptions_no_revive()`
(SECURITY INVOKER, `SET search_path = pg_catalog, pg_temp`, creado bajo `SET ROLE registry_owner`), trigger
`subscriptions_no_revive BEFORE UPDATE OF status ON registry.subscriptions FOR EACH ROW`:

```sql
BEGIN
  IF registry.is_registry_admin() THEN
    RETURN NEW;
  END IF;
  -- cancelled solo puede pasar a ended; ended es terminal. Volver = suscripción nueva (subscriptions_one_live).
  IF (OLD.status = 'cancelled' AND NEW.status NOT IN ('cancelled', 'ended'))
     OR (OLD.status = 'ended' AND NEW.status <> 'ended') THEN
    RAISE EXCEPTION 'subscriptions: una suscripción cancelada o terminada no revive (% -> %); al volver se crea una nueva (solo registry_admin; rol actual: %)', OLD.status, NEW.status, current_user
      USING ERRCODE = 'insufficient_privilege';
  END IF;
  RETURN NEW;
END
```

Permisos: `REVOKE ALL ON FUNCTION registry.subscriptions_no_revive() FROM PUBLIC;`

### 4.b Test de aceptación: `tests/99_mora_4_deshacer.bats` (copiar tal cual)

```bash
#!/usr/bin/env bats
# Migración 0021 (4/5): deshacer_cancelacion (vuelta entre el día 30 y el 60, D21) y el ciclo de cancelación.
# Limpia cancelled_at y delete_scheduled_at, sube cancel_cycle, anula lo que colgaba de la cancelación y lo asienta en
# la auditoría; no revive la suscripción vieja; se niega si el retiro ya empezó. Una tabla temporal no la engaña.
# Y la base impide que n8n_writer reviva una suscripción cancelada o terminada (subscriptions_no_revive).

load helpers

setup_file() {
  load helpers
  reiniciar_bd
  sembrar_planes
  sql "INSERT INTO registry.servers (name, role, ram_total_mb) VALUES ('morasrv4', 'tenants', 8192)" >/dev/null
  local c
  for c in morad01 morad02 morad03 morad04 morad05; do
    crear_tenant "$c" "mora-${c#mora}" >/dev/null
  done
  sql "UPDATE registry.tenants SET status = 'active', provisioned_at = now() - interval '90 days',
         server_id = (SELECT id FROM registry.servers WHERE name = 'morasrv4')" >/dev/null
  sql "UPDATE registry.tenants SET status = 'suspended', cancelled_at = now() - interval '40 days'
       WHERE client_id IN ('morad02', 'morad04', 'morad05')" >/dev/null
  sql "UPDATE registry.tenants SET retired_at = now() - interval '1 day' WHERE client_id = 'morad04'" >/dev/null
}

D1="(SELECT id FROM tenants WHERE client_id = 'morad01')"

@test "mora-deshacer: ciclo completo — cancelar, volver con suscripción nueva y cancelar otra vez con clave nueva" {
  local run1 run2
  sql_como n8n_writer "INSERT INTO subscriptions (tenant_id, plan_id, status) SELECT id, plan_id, 'active' FROM tenants WHERE id = $D1" >/dev/null
  sql_como n8n_writer "INSERT INTO payments (tenant_id, kind, commerce_order, amount, flow_invoice_id)
                       VALUES ($D1, 'subscription', 'morad01-subscription-0000d001', 29990, 9101)" >/dev/null
  # Ciclo 1: la clave lleva cancel_cycle.
  run1="$(sql_como n8n_writer "INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key)
                               SELECT id, 'cancel', 'cancel:' || client_id || ':' || cancel_cycle FROM tenants WHERE id = $D1
                               RETURNING uuid")"
  run sql_como n8n_writer "UPDATE tenants SET status = 'suspended', cancelled_at = now(), delete_scheduled_at = now() + interval '30 days' WHERE id = $D1"
  pasa
  sql_como n8n_writer "UPDATE subscriptions SET status = 'cancelled' WHERE tenant_id = $D1" >/dev/null
  run sql_como n8n_writer "INSERT INTO scheduled_actions (tenant_id, action, run_at, reason_ref)
                           SELECT id, 'retire', cancelled_at + interval '30 days', 'cancel:$run1' FROM tenants WHERE id = $D1
                           UNION ALL
                           SELECT id, 'export_reminder_7d', cancelled_at + interval '7 days', 'cancel:$run1' FROM tenants WHERE id = $D1"
  pasa
  sql_como n8n_writer "UPDATE provisioning_runs SET status = 'succeeded' WHERE uuid = '$run1'" >/dev/null
  # Vuelve el día 40.
  run sql_como n8n_writer "SELECT deshacer_cancelacion('morad01')"
  pasa
  [ "$output" = "t" ]
  run sql "SELECT (cancelled_at IS NULL)::text || ':' || (delete_scheduled_at IS NULL)::text || ':' || cancel_cycle || ':' || status
           FROM registry.tenants WHERE client_id = 'morad01'"
  [ "$output" = "true:true:2:suspended" ]
  run sql "SELECT string_agg(action || '=' || status, ',' ORDER BY action COLLATE \"C\") FROM registry.scheduled_actions
           WHERE tenant_id = (SELECT id FROM registry.tenants WHERE client_id = 'morad01')"
  [ "$output" = "export_reminder_7d=cancelled,retire=cancelled" ]
  run sql "SELECT actor_type || ':' || actor_ref || ':' || (before_state->>'cancel_cycle') || ':' ||
                  (after_state->>'cancel_cycle') || ':' || (after_state->>'acciones_anuladas')
           FROM registry.audit_log WHERE action = 'tenant.cancellation_undone' AND client_id = 'morad01'"
  [ "$output" = "system:n8n_writer:1:2:2" ]
  # La suscripción vieja NO revive; el pago viejo se cierra; entra una suscripción nueva (y solo una).
  run sql "SELECT string_agg(status, ',') FROM registry.subscriptions WHERE tenant_id = (SELECT id FROM registry.tenants WHERE client_id = 'morad01')"
  [ "$output" = "cancelled" ]
  run sql_como n8n_writer "UPDATE payments SET status = 'cancelled' WHERE commerce_order = 'morad01-subscription-0000d001'"
  pasa
  run sql_como n8n_writer "INSERT INTO subscriptions (tenant_id, plan_id, status) SELECT id, plan_id, 'active' FROM tenants WHERE id = $D1"
  pasa
  run sql_como n8n_writer "INSERT INTO subscriptions (tenant_id, plan_id, status) SELECT id, plan_id, 'active' FROM tenants WHERE id = $D1"
  falla_con "subscriptions_one_live"
  # Reintento de la cancelación del ciclo 1: misma clave, no crea nada.
  run sql_como n8n_writer "INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key)
                           VALUES ($D1, 'cancel', 'cancel:morad01:1') ON CONFLICT DO NOTHING RETURNING uuid"
  pasa
  [ -z "$output" ]
  # Ciclo 2: clave nueva, cancelled_at se vuelve a fijar y el retiro cuelga de la run nueva.
  run2="$(sql_como n8n_writer "INSERT INTO provisioning_runs (tenant_id, kind, idempotency_key)
                               SELECT id, 'cancel', 'cancel:' || client_id || ':' || cancel_cycle FROM tenants WHERE id = $D1
                               RETURNING uuid")"
  [ -n "$run2" ]
  run sql "SELECT idempotency_key FROM registry.provisioning_runs WHERE uuid = '$run2'"
  [ "$output" = "cancel:morad01:2" ]
  run sql_como n8n_writer "UPDATE tenants SET cancelled_at = now() WHERE id = $D1"
  pasa
  run sql_como n8n_writer "INSERT INTO scheduled_actions (tenant_id, action, run_at, reason_ref)
                           SELECT id, 'retire', cancelled_at + interval '30 days', 'cancel:$run2' FROM tenants WHERE id = $D1"
  pasa
  run sql_como n8n_writer "UPDATE scheduled_actions SET status = 'scheduled', done_at = NULL
                           WHERE tenant_id = $D1 AND reason_ref = 'cancel:$run1' AND action = 'retire'"
  falla_con "scheduled_actions: retire cerrada no se revive"
}

@test "mora-deshacer: sin cancelación o tenant inexistente devuelve false y no audita" {
  local antes
  antes="$(sql "SELECT count(*) FROM registry.audit_log")"
  run sql_como n8n_writer "SELECT deshacer_cancelacion('morad03')"
  pasa
  [ "$output" = "f" ]
  run sql_como n8n_writer "SELECT deshacer_cancelacion('noexiste1')"
  pasa
  [ "$output" = "f" ]
  [ "$(sql "SELECT count(*) FROM registry.audit_log")" = "$antes" ]
}

@test "mora-deshacer: con el retiro iniciado (run retire viva, fallida o retired_at) se niega" {
  sql "INSERT INTO registry.provisioning_runs (tenant_id, kind, idempotency_key, status)
       SELECT id, 'retire', 'retire:morad02:1', 'running' FROM registry.tenants WHERE client_id = 'morad02'" >/dev/null
  run sql_como n8n_writer "SELECT deshacer_cancelacion('morad02')"
  falla_con "deshacer_cancelacion: el retiro o el borrado de morad02 ya empezó"
  sql "UPDATE registry.provisioning_runs SET status = 'failed' WHERE idempotency_key = 'retire:morad02:1'" >/dev/null
  run sql_como n8n_writer "SELECT deshacer_cancelacion('morad02')"
  falla_con "deshacer_cancelacion: el retiro o el borrado de morad02 ya empezó"
  run sql_como n8n_writer "SELECT deshacer_cancelacion('morad04')"
  falla_con "deshacer_cancelacion: el retiro o el borrado de morad04 ya empezó"
  # Una run retire anulada no cuenta.
  sql "UPDATE registry.provisioning_runs SET status = 'cancelled' WHERE idempotency_key = 'retire:morad02:1'" >/dev/null
  run sql_como n8n_writer "SELECT deshacer_cancelacion('morad02')"
  pasa
  [ "$output" = "t" ]
}

@test "mora-deshacer: SECURITY DEFINER de registry_owner, search_path fijo y EXECUTE solo para n8n_writer y registry_admin" {
  run sql "SELECT p.prosecdef || ':' || pg_get_userbyid(p.proowner) || ':' || array_to_string(p.proconfig, ';')
           FROM pg_proc p WHERE p.oid = 'registry.deshacer_cancelacion(text)'::regprocedure"
  pasa
  [ "$output" = "true:registry_owner:search_path=pg_catalog, pg_temp" ]
  run sql "SELECT string_agg(r || '=' || has_function_privilege(r, 'registry.deshacer_cancelacion(text)', 'EXECUTE'), ' ' ORDER BY r COLLATE \"C\")
           FROM unnest(ARRAY['n8n_writer', 'ops_reader', 'portal_reader', 'registry_admin', 'registry_seeder']) AS r"
  pasa
  [ "$output" = "n8n_writer=true ops_reader=false portal_reader=false registry_admin=true registry_seeder=false" ]
  run sql_como portal_reader "SELECT registry.deshacer_cancelacion('morad05')"
  falla_con "permission denied"
}

@test "mora-deshacer: una tabla temporal tenants en la sesión no desvía la función (nombres calificados)" {
  run psql_como postgres <<'SQL'
CREATE TEMP TABLE tenants (id bigint, status text, cancelled_at timestamptz, delete_scheduled_at timestamptz,
                           retired_at timestamptz, cancel_cycle integer, client_id text);
INSERT INTO tenants VALUES (999999, 'suspended', now(), now(), NULL, 7, 'morad05');
SELECT registry.deshacer_cancelacion('morad05');
SQL
  pasa
  [ "$output" = "t" ]
  run sql "SELECT (cancelled_at IS NULL)::text || ':' || cancel_cycle FROM registry.tenants WHERE client_id = 'morad05'"
  [ "$output" = "true:2" ]
}

@test "mora-deshacer: la cadena de auditoría sigue íntegra y el dinero sigue congelado" {
  run sql "SELECT count(*) FROM registry.audit_log_verify()"
  pasa
  [ "$output" -eq 0 ]
  run sql_como n8n_writer "UPDATE payments SET amount = 1 WHERE commerce_order = 'morad01-subscription-0000d001'"
  falla_con "payments: amount es inmutable"
  run sql_como n8n_writer "UPDATE payments SET status = 'paid' WHERE commerce_order = 'morad01-subscription-0000d001'"
  falla_con "payments: transición de estado no permitida (cancelled -> paid)"
}

@test "mora-deshacer: la suscripción cancelada no revive para n8n_writer (solo pasa a ended); registry_admin sí corrige" {
  sql_como n8n_writer "INSERT INTO subscriptions (tenant_id, plan_id, status)
                       SELECT id, plan_id, 'active' FROM tenants WHERE client_id = 'morad03'" >/dev/null
  run sql_como n8n_writer "UPDATE subscriptions SET status = 'cancelled' WHERE tenant_id = (SELECT id FROM tenants WHERE client_id = 'morad03')"
  pasa
  run sql_como n8n_writer "UPDATE subscriptions SET status = 'active' WHERE tenant_id = (SELECT id FROM tenants WHERE client_id = 'morad03')"
  falla_con "subscriptions: una suscripción cancelada o terminada no revive (cancelled -> active)"
  run sql_como n8n_writer "UPDATE subscriptions SET status = 'past_due' WHERE tenant_id = (SELECT id FROM tenants WHERE client_id = 'morad03')"
  falla_con "subscriptions: una suscripción cancelada o terminada no revive"
  run sql_como n8n_writer "UPDATE subscriptions SET status = 'ended', ended_at = now() WHERE tenant_id = (SELECT id FROM tenants WHERE client_id = 'morad03')"
  pasa
  run sql_como n8n_writer "UPDATE subscriptions SET status = 'cancelled' WHERE tenant_id = (SELECT id FROM tenants WHERE client_id = 'morad03')"
  falla_con "subscriptions: una suscripción cancelada o terminada no revive (ended -> cancelled)"
  # Repetir el estado actual sigue permitido (reintentos idempotentes de n8n).
  run sql_como n8n_writer "UPDATE subscriptions SET status = 'ended' WHERE tenant_id = (SELECT id FROM tenants WHERE client_id = 'morad03')"
  pasa
  run sql "UPDATE registry.subscriptions SET status = 'active' WHERE tenant_id = (SELECT id FROM registry.tenants WHERE client_id = 'morad03')"
  pasa
  run sql "SELECT p.prosecdef || ':' || array_to_string(p.proconfig, ';') FROM pg_proc p
           WHERE p.oid = 'registry.subscriptions_no_revive()'::regprocedure"
  [ "$output" = "false:search_path=pg_catalog, pg_temp" ]
}
```

### 4.c Verificación

**Tramo A — el constructor** copia el test (sin tocar todavía la migración) y corre solo lo liviano:

```bash
bash $S/verificar.sh mora-calendario 4 'bats --count tests/99_mora_4_deshacer.bats'
bash $S/verificar.sh mora-calendario 4 'make lint'
```

(`bats --count` debe imprimir `7`.) Commit SOLO del test: `git commit --only -- tests/99_mora_4_deshacer.bats -m "test(mora): deshacer_cancelacion y suscripción que no revive (rojo de la Tarea 4 de 0021)"`

**Orquestador — rojo** (run del PUNTO DE CONTROL 1, compartido por las Tareas 1–5):

```bash
bash $S/verificar.sh mora-calendario 4 --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'
```

**Tramo B — el constructor** escribe la sección de la migración y corre solo lo liviano:

```bash
bash $S/verificar.sh mora-calendario 4 'make lint'
```

**Orquestador — verde** (run del PUNTO DE CONTROL 2, compartido por las Tareas 1–6):

```bash
bash $S/verificar.sh mora-calendario 4 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Esperado: rojo (la función y el guardián de suscripciones no existen); verde 7 tests.

Commit de la implementación (tramo B): `git commit --only -- migraciones/0021_mora_calendario.sql -m "feat(mora): deshacer_cancelacion para volver entre el día 30 y el 60, con ciclo de cancelación y auditoría"`

---

## Tarea 5: relleno de tenants en vuelo (función + script, ensayo por omisión)

**Archivos:** `migraciones/0021_mora_calendario.sql` (sección 6 y sus permisos), `bin/rellenar-calendario-mora`
(nuevo, ejecutable `chmod +x`), `Makefile` (sumar el script a `SCRIPTS`), `tests/99_mora_5_relleno.bats` (nuevo).

### 5.a Migración

```sql
CREATE FUNCTION registry.rellenar_calendario_mora(p_aplicar boolean DEFAULT false)
RETURNS TABLE (client_id text, accion text, detalle text)
LANGUAGE plpgsql SECURITY DEFINER
SET search_path = pg_catalog, pg_temp AS $$
#variable_conflict use_column
DECLARE
  r        record;
  v_run_at timestamptz;
BEGIN
  IF p_aplicar IS NULL THEN
    RAISE EXCEPTION 'rellenar_calendario_mora: p_aplicar no puede ser NULL';
  END IF;

  -- A. Suspendidos por mora (última run suspend con motivo dunning), sin cancelar y sin cancel_after_dunning vivo.
  --    El día 0 es el de la factura pendiente más antigua (cuando b la registró): cancelación a +30 días.
  FOR r IN
    SELECT t.id AS tid, t.client_id AS cid, f.flow_invoice_id AS factura, f.created_at AS desde
    FROM registry.tenants t
    LEFT JOIN LATERAL (
      SELECT p.flow_invoice_id, p.created_at FROM registry.payments p
      WHERE p.tenant_id = t.id AND p.kind = 'subscription' AND p.status = 'pending' AND p.flow_invoice_id IS NOT NULL
      ORDER BY p.created_at, p.id LIMIT 1) f ON true
    WHERE t.status = 'suspended' AND t.cancelled_at IS NULL
      AND (SELECT s.params->>'motivo' FROM registry.provisioning_runs s
           WHERE s.tenant_id = t.id AND s.kind = 'suspend' ORDER BY s.created_at DESC, s.id DESC LIMIT 1) = 'dunning'
      AND NOT EXISTS (SELECT 1 FROM registry.scheduled_actions a
                      WHERE a.tenant_id = t.id AND a.action = 'cancel_after_dunning' AND a.status = 'scheduled')
    ORDER BY t.client_id
  LOOP
    client_id := r.cid;
    IF r.factura IS NULL THEN
      accion := 'omitido';
      detalle := 'suspendido por mora sin factura pendiente con flow_invoice_id: revisar a mano';
      RETURN NEXT;
      CONTINUE;
    END IF;
    v_run_at := greatest(r.desde + interval '30 days', now() + interval '1 day');
    accion := 'cancel_after_dunning';
    detalle := 'invoice:' || r.factura || ' run_at ' || to_char(v_run_at AT TIME ZONE 'UTC', 'YYYY-MM-DD"T"HH24:MI:SS"Z"');
    RETURN NEXT;
    IF p_aplicar THEN
      INSERT INTO registry.scheduled_actions (tenant_id, action, run_at, reason_ref)
      VALUES (r.tid, 'cancel_after_dunning', v_run_at, 'invoice:' || r.factura)
      ON CONFLICT (tenant_id, action, reason_ref) DO NOTHING;
      INSERT INTO registry.audit_log (actor_type, actor_ref, tenant_id, client_id, action, subject_type, subject_id, after_state)
      VALUES ('system', session_user, r.tid, r.cid, 'tenant.calendar_backfill', 'tenant', r.tid,
              jsonb_build_object('accion', 'cancel_after_dunning', 'reason_ref', 'invoice:' || r.factura, 'run_at', v_run_at));
    END IF;
  END LOOP;

  -- B. Cancelados con el calendario viejo: permanent_delete programado por su run cancel. Se anulan el borrado y su
  --    aviso y se programa retire a cancelled_at + 60 días, colgando de la misma run cancel. Es más holgado que el
  --    +30 del contrato del bundle a propósito: son tenants que entraron con el calendario viejo (sin clientes
  --    reales hoy) y ante la duda se retira más tarde, nunca antes.
  FOR r IN
    SELECT t.id AS tid, t.client_id AS cid, t.cancelled_at AS cancelado, a.reason_ref AS origen
    FROM registry.tenants t JOIN registry.scheduled_actions a ON a.tenant_id = t.id
    WHERE t.cancelled_at IS NOT NULL AND t.status = 'suspended'
      AND a.action = 'permanent_delete' AND a.status = 'scheduled' AND a.reason_ref LIKE 'cancel:%'
    ORDER BY t.client_id, a.id
  LOOP
    v_run_at := greatest(r.cancelado + interval '60 days', now() + interval '1 day');
    client_id := r.cid;
    accion := 'retire';
    detalle := r.origen || ' run_at ' || to_char(v_run_at AT TIME ZONE 'UTC', 'YYYY-MM-DD"T"HH24:MI:SS"Z"')
               || ' (anula permanent_delete y su aviso)';
    RETURN NEXT;
    IF p_aplicar THEN
      UPDATE registry.scheduled_actions a SET status = 'cancelled', done_at = now()
       WHERE a.tenant_id = r.tid AND a.reason_ref = r.origen AND a.status = 'scheduled'
         AND a.action IN ('permanent_delete', 'permanent_delete_warning');
      INSERT INTO registry.scheduled_actions (tenant_id, action, run_at, reason_ref)
      VALUES (r.tid, 'retire', v_run_at, r.origen)
      ON CONFLICT (tenant_id, action, reason_ref) DO NOTHING;
      UPDATE registry.tenants t SET delete_scheduled_at = v_run_at WHERE t.id = r.tid;
      INSERT INTO registry.audit_log (actor_type, actor_ref, tenant_id, client_id, action, subject_type, subject_id, after_state)
      VALUES ('system', session_user, r.tid, r.cid, 'tenant.calendar_backfill', 'tenant', r.tid,
              jsonb_build_object('accion', 'retire', 'reason_ref', r.origen, 'run_at', v_run_at));
    END IF;
  END LOOP;
END $$;
```

Corre como `registry_owner` (no es `registry_admin`): sus INSERT pasan por `scheduled_actions_delete_guard` con los
mismos pisos que n8n. No toca pruebas hibernadas (`trial:`), ni tenants sin acción programada de borrado.
Permisos:

```sql
REVOKE ALL ON FUNCTION registry.rellenar_calendario_mora(boolean) FROM PUBLIC;
GRANT EXECUTE ON FUNCTION registry.rellenar_calendario_mora(boolean) TO registry_admin;
```

### 5.b Script `bin/rellenar-calendario-mora`

Contrato (bash, `set -euo pipefail`, mismo estilo de conexión que `bin/migrar:45` y `:50-52`):

- Cabecera de comentarios: qué hace, que **nunca** corre solo (ni en la migración ni en un timer), que lo corre a mano
  una persona con un login miembro de `registry_admin` por `PSQL`, que la contraseña va en el entorno
  (`PGPASSWORD`), nunca en el comando ni en el repo, y el orden de despliegue (registro → host → bundle → relleno).
  Con el `pg_hba` del carril `registro-tls`, el login humano solo entra por `127.0.0.1` **dentro** del contenedor de
  la base, así que el ejemplo de la cabecera es (desde `isla-control/`):
  `PSQL="docker compose exec -T -e PGPASSWORD db psql -h 127.0.0.1 -U <login de registry_admin> -d hefesto_registry"`
  (equivalente: `docker exec -i -e PGPASSWORD control-db psql -h 127.0.0.1 …`). Es documentación para el operador:
  el constructor no lo ejecuta (regla «Aislamiento del constructor»); los tests usan su propio `PSQL`.
- Uso: sin argumentos = **ensayo**; `--aplicar` = escribe. Cualquier otro argumento, o más de uno: imprime
  `uso: bin/rellenar-calendario-mora [--aplicar]` en stderr y sale con 2 sin conectarse.
- Imprime primero `rellenar: ENSAYO (no se escribe nada; usar --aplicar para escribir)` o
  `rellenar: APLICAR (una sola transacción)`; luego las filas; al terminar bien,
  `rellenar: ENSAYO terminado: no se escribió nada` o `rellenar: APLICADO`.
- Consulta (por stdin, valor por variable de psql, nunca interpolado):

```bash
read -r -a PSQL_CMD <<< "${PSQL:-psql}"
printf '%s\n' "SELECT r.client_id || ' ' || r.accion || ' ' || r.detalle FROM registry.rellenar_calendario_mora(:'aplicar'::boolean) AS r ORDER BY 1;" |
  "${PSQL_CMD[@]}" -X -q -At -v ON_ERROR_STOP=1 --single-transaction -v aplicar="$aplicar" -f -
```

  con `aplicar=false` por omisión y `aplicar=true` con `--aplicar`.
- `shellcheck -x` limpio. `Makefile`: `SCRIPTS := bin/migrar bin/rellenar-calendario-mora tests/correr.sh isla-control/init/control-init.sh`.

### 5.c Test de aceptación: `tests/99_mora_5_relleno.bats` (copiar tal cual)

```bash
#!/usr/bin/env bats
# Migración 0021 (5/5): relleno de tenants en vuelo con el calendario viejo, para registry_admin, a mano.
# Ensayo por omisión (no escribe); --aplicar programa cancel_after_dunning a los suspendidos por mora (día 0 = factura
# pendiente más antigua, +30) y, a los cancelados con permanent_delete, lo anula junto a su aviso y programa retire a
# cancelled_at + 60. Idempotente; no toca pruebas hibernadas ni suspensiones del admin.

load helpers

setup_file() {
  load helpers
  reiniciar_bd
  sembrar_planes
  sql "INSERT INTO registry.servers (name, role, ram_total_mb) VALUES ('morasrv5', 'tenants', 8192)" >/dev/null
  local c par
  for c in morae01 morae02 morae03 morae04 morae05 morae06; do
    crear_tenant "$c" "mora-${c#mora}" >/dev/null
  done
  sql "UPDATE registry.tenants SET status = 'suspended', suspended_at = now() - interval '10 days',
         server_id = (SELECT id FROM registry.servers WHERE name = 'morasrv5')
       WHERE client_id IN ('morae01', 'morae02', 'morae03', 'morae04', 'morae06')" >/dev/null
  sql "UPDATE registry.tenants SET status = 'hibernated', hibernated_at = now() WHERE client_id = 'morae05'" >/dev/null
  # Última run suspend: mora en 01, 03 y 06; suspensión del admin en 02.
  sql "INSERT INTO registry.provisioning_runs (tenant_id, kind, idempotency_key, status, params)
       SELECT id, 'suspend', 'suspend:' || client_id || ':1', 'succeeded',
              jsonb_build_object('motivo', CASE client_id WHEN 'morae02' THEN 'admin' ELSE 'dunning' END)
       FROM registry.tenants WHERE client_id IN ('morae01', 'morae02', 'morae03', 'morae06')" >/dev/null
  # Facturas pendientes de 01, 02 y 06 (03 no tiene), registradas por b hace 15 días.
  for par in morae01:9201 morae02:9202 morae06:9206; do
    sql_como n8n_writer "INSERT INTO payments (tenant_id, kind, commerce_order, amount, flow_invoice_id)
                         VALUES ((SELECT id FROM tenants WHERE client_id = '${par%%:*}'), 'subscription',
                                 '${par%%:*}-subscription-0000${par##*:}', 29990, ${par##*:})" >/dev/null
  done
  sql "UPDATE registry.payments SET created_at = now() - interval '15 days' WHERE flow_invoice_id IN (9201, 9202, 9206)" >/dev/null
  # 06 ya tiene su cancelación por mora programada.
  sql "INSERT INTO registry.scheduled_actions (tenant_id, action, run_at, reason_ref)
       SELECT id, 'cancel_after_dunning', now() + interval '15 days', 'invoice:9206'
       FROM registry.tenants WHERE client_id = 'morae06'" >/dev/null
  # 04: cancelado hace 5 días con el calendario viejo (borrado a los 31, aviso a los 30, recordatorio a los 25).
  sql "INSERT INTO registry.provisioning_runs (tenant_id, kind, idempotency_key, status)
       SELECT id, 'cancel', 'cancel:morae04', 'succeeded' FROM registry.tenants WHERE client_id = 'morae04'" >/dev/null
  sql "UPDATE registry.tenants SET cancelled_at = now() - interval '5 days', delete_scheduled_at = now() + interval '26 days'
       WHERE client_id = 'morae04'" >/dev/null
  sql "INSERT INTO registry.scheduled_actions (tenant_id, action, run_at, reason_ref)
       SELECT t.id, v.action, t.cancelled_at + v.dias * interval '1 day', 'cancel:' || r.uuid
       FROM registry.tenants t JOIN registry.provisioning_runs r ON r.tenant_id = t.id AND r.kind = 'cancel',
            (VALUES ('export_reminder_25d', 25), ('permanent_delete_warning', 30), ('permanent_delete', 31)) AS v(action, dias)
       WHERE t.client_id = 'morae04'" >/dev/null
  # 05: prueba hibernada con su borrado trial (no se toca).
  sql "INSERT INTO registry.scheduled_actions (tenant_id, action, run_at, reason_ref)
       SELECT id, 'permanent_delete', now() + interval '31 days', 'trial:morae05'
       FROM registry.tenants WHERE client_id = 'morae05'" >/dev/null
}

foto() {
  sql "SELECT md5(coalesce(string_agg(a.id || a.action || a.status || a.run_at || a.reason_ref, ',' ORDER BY a.id), '')) || ':' ||
              (SELECT count(*) FROM registry.audit_log) || ':' ||
              (SELECT md5(string_agg(t.client_id || coalesce(t.delete_scheduled_at::text, '-'), ',' ORDER BY t.id))
               FROM registry.tenants t)
       FROM registry.scheduled_actions a"
}

@test "mora-relleno: por omisión es un ensayo: muestra qué haría y no escribe nada" {
  local antes
  antes="$(foto)"
  run "$RAIZ/bin/rellenar-calendario-mora"
  pasa
  [[ "$output" == *"rellenar: ENSAYO"* ]]
  [[ "$output" == *"morae01 cancel_after_dunning invoice:9201 run_at "* ]]
  [[ "$output" == *"morae03 omitido "* ]]
  [[ "$output" == *"morae04 retire cancel:"* ]]
  [[ "$output" != *"morae02"* && "$output" != *"morae05"* && "$output" != *"morae06"* ]]
  [[ "$output" == *"no se escribió nada"* ]]
  [ "$(foto)" = "$antes" ]
}

@test "mora-relleno: argumento desconocido: uso y salida 2, sin tocar la base" {
  local antes
  antes="$(foto)"
  run "$RAIZ/bin/rellenar-calendario-mora" --borrar
  [ "$status" -eq 2 ]
  [[ "$output" == *"uso: bin/rellenar-calendario-mora [--aplicar]"* ]]
  run "$RAIZ/bin/rellenar-calendario-mora" --aplicar --aplicar
  [ "$status" -eq 2 ]
  [ "$(foto)" = "$antes" ]
}

@test "mora-relleno: la función es SECURITY DEFINER de registry_owner y solo la ejecuta registry_admin" {
  run sql "SELECT p.prosecdef || ':' || pg_get_userbyid(p.proowner) || ':' || array_to_string(p.proconfig, ';')
           FROM pg_proc p WHERE p.oid = 'registry.rellenar_calendario_mora(boolean)'::regprocedure"
  pasa
  [ "$output" = "true:registry_owner:search_path=pg_catalog, pg_temp" ]
  run sql "SELECT string_agg(r || '=' || has_function_privilege(r, 'registry.rellenar_calendario_mora(boolean)', 'EXECUTE'), ' ' ORDER BY r COLLATE \"C\")
           FROM unnest(ARRAY['n8n_writer', 'ops_reader', 'portal_reader', 'registry_admin', 'registry_seeder']) AS r"
  pasa
  [ "$output" = "n8n_writer=false ops_reader=false portal_reader=false registry_admin=true registry_seeder=false" ]
  run sql_como n8n_writer "SELECT * FROM rellenar_calendario_mora(true)"
  falla_con "permission denied"
}

@test "mora-relleno: --aplicar programa la cancelación por mora y cambia el borrado viejo por retire a 60 días" {
  run "$RAIZ/bin/rellenar-calendario-mora" --aplicar
  pasa
  [[ "$output" == *"rellenar: APLICADO"* ]]
  run sql "SELECT abs(extract(epoch FROM a.run_at - (p.created_at + interval '30 days'))) < 1
           FROM registry.scheduled_actions a
           JOIN registry.payments p ON p.tenant_id = a.tenant_id AND p.flow_invoice_id = 9201
           WHERE a.action = 'cancel_after_dunning' AND a.reason_ref = 'invoice:9201' AND a.status = 'scheduled'"
  pasa
  [ "$output" = "t" ]
  run sql "SELECT string_agg(a.action || ':' || a.status, ',' ORDER BY a.action COLLATE \"C\")
           FROM registry.scheduled_actions a JOIN registry.tenants t ON t.id = a.tenant_id WHERE t.client_id = 'morae04'"
  [ "$output" = "export_reminder_25d:scheduled,permanent_delete:cancelled,permanent_delete_warning:cancelled,retire:scheduled" ]
  run sql "SELECT (a.run_at = t.cancelled_at + interval '60 days')::text || ':' || (t.delete_scheduled_at = a.run_at)::text || ':' ||
                  (a.reason_ref = 'cancel:' || r.uuid)::text
           FROM registry.scheduled_actions a JOIN registry.tenants t ON t.id = a.tenant_id
           JOIN registry.provisioning_runs r ON r.tenant_id = t.id AND r.kind = 'cancel'
           WHERE t.client_id = 'morae04' AND a.action = 'retire'"
  [ "$output" = "true:true:true" ]
  run sql "SELECT a.action || ':' || a.status FROM registry.scheduled_actions a JOIN registry.tenants t ON t.id = a.tenant_id
           WHERE t.client_id = 'morae05'"
  [ "$output" = "permanent_delete:scheduled" ]
  run sql "SELECT count(*) FROM registry.scheduled_actions a JOIN registry.tenants t ON t.id = a.tenant_id
           WHERE t.client_id IN ('morae02', 'morae03')"
  [ "$output" -eq 0 ]
  run sql "SELECT count(*) FROM registry.scheduled_actions a JOIN registry.tenants t ON t.id = a.tenant_id
           WHERE t.client_id = 'morae06'"
  [ "$output" -eq 1 ]
  run sql "SELECT string_agg(client_id, ',' ORDER BY client_id) FROM registry.audit_log WHERE action = 'tenant.calendar_backfill'"
  [ "$output" = "morae01,morae04" ]
  run sql "SELECT count(*) FROM registry.audit_log_verify()"
  [ "$output" -eq 0 ]
}

@test "mora-relleno: repetir --aplicar no cambia nada (idempotente)" {
  local antes
  antes="$(foto)"
  run "$RAIZ/bin/rellenar-calendario-mora" --aplicar
  pasa
  [[ "$output" != *"morae01"* && "$output" != *"morae04"* ]]
  [[ "$output" == *"morae03 omitido"* ]]
  [ "$(foto)" = "$antes" ]
}
```

### 5.d Verificación

**Tramo A — el constructor** copia el test (sin tocar todavía la migración) y corre solo lo liviano:

```bash
bash $S/verificar.sh mora-calendario 5 'bats --count tests/99_mora_5_relleno.bats'
bash $S/verificar.sh mora-calendario 5 'make lint'
```

(`bats --count` debe imprimir `5`.) Commit SOLO del test: `git commit --only -- tests/99_mora_5_relleno.bats -m "test(mora): relleno manual del calendario con ensayo por omisión (rojo de la Tarea 5 de 0021)"`

**Orquestador — rojo** (run del PUNTO DE CONTROL 1, compartido por las Tareas 1–5):

```bash
bash $S/verificar.sh mora-calendario 5 --rojo 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300'
```

**Tramo B — el constructor** escribe la sección de la migración y el script y corre solo lo liviano:

```bash
bash $S/verificar.sh mora-calendario 5 'bash -n bin/rellenar-calendario-mora && test -x bin/rellenar-calendario-mora'
bash $S/verificar.sh mora-calendario 5 '! grep -nE "^[^#]*docker" bin/rellenar-calendario-mora'
bash $S/verificar.sh mora-calendario 5 'make lint'
```

**Orquestador — verde** (run del PUNTO DE CONTROL 2, compartido por las Tareas 1–6):

```bash
bash $S/verificar.sh mora-calendario 5 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Esperado: rojo (no existen la función ni el script); verde 5 tests; `make lint` sale 0 con el script nuevo.

Commit de la implementación (tramo B): `git commit --only -- migraciones/0021_mora_calendario.sql bin/rellenar-calendario-mora Makefile -m "feat(mora): relleno manual del calendario para tenants en vuelo, con ensayo por omisión"`

---

## Tarea 6: README y regresión completa

**Archivos:** `README.md`.

- Tabla «Contenido» (`README.md:12-38`): fila para `migraciones/0021_mora_calendario.sql` (resumen de las 8 piezas en
  el estilo de las demás filas) y otra para `bin/rellenar-calendario-mora`. No cambiar el número de tests citado.
- Tabla «Qué cubre la suite» (`README.md:417-442`): una fila por cada `99_mora_*.bats`, en el estilo de las demás.
- Sección nueva `### Calendario de mora y retiro (0021)` después de «Aprobar una reubicación» y antes de
  «Isla control (producción)», con:
  - el calendario (10/30/60/120) y que vale para mora y cancelación voluntaria; las pruebas hibernadas siguen por
    `permanent_delete` con `trial:<CLIENT_ID>`;
  - los pisos duros y dónde viven (`scheduled_actions_delete_guard`, `provisioning_runs_calendar_guard`,
    `tenants_calendar_freeze`) y la frase literal «Orden de despliegue: registro → host → bundle → relleno», con la
    consecuencia de invertirlo (las CTE del bundle con acciones o `kind` nuevos fallan enteras);
  - el contrato para el bundle: claves `cancel:<CLIENT_ID>:<cancel_cycle>`, `retire:<CLIENT_ID>:<cancel_cycle>`,
    `dump_delete:<CLIENT_ID>:<cancel_cycle>`; `reason_ref` `cancel:<uuid>`, `retire:<uuid>`, `invoice:<n>`;
    `cancelled_at`/`retired_at` a `now()` una sola vez (usar `coalesce`); `retire_dump` con `provider r2`,
    `external_id` bajo `retire/<CLIENT_ID>/` y `meta` `{sha256, key_id, verified_at, delete_after}` (nunca la clave);
    `dump_delete` se programa después de cerrar la run `retire` en `succeeded`; volver con
    `SELECT registry.deshacer_cancelacion('<CLIENT_ID>')` + suscripción nueva + pago viejo `cancelled` + run
    `reactivate`;
  - el relleno, que corre una persona a mano, primero en ensayo y luego con `--aplicar`, entrando a la base por
    `docker compose exec db …` porque con el `pg_hba` de `registro-tls` el login humano solo entra por `127.0.0.1`
    dentro de `db`:
    `PSQL="docker compose exec -T -e PGPASSWORD db psql -h 127.0.0.1 -U <login de registry_admin> -d hefesto_registry" bin/rellenar-calendario-mora`
    (desde `isla-control/`, con `PGPASSWORD` exportada en la sesión, nunca escrita en el comando); y que el relleno
    programa `retire` a `cancelled_at + 60 días`, más tarde que el `+30` del calendario nuevo, a propósito (tenants del
    calendario viejo: ante la duda, retirar más tarde);
  - los cuatro caminos de borrado con piso (`retire`, `dump_delete`, `permanent_delete` con `cancel:`, run `delete`)
    y que `cancelled_at`/`retired_at` se miden con `clock_timestamp()`;
  - que una suscripción `cancelled`/`ended` no revive (`subscriptions_no_revive`): al volver se crea una nueva;
  - que la 0021 se aplica después de la 0020 (`bin/migrar` no acepta una pendiente anterior a la última aplicada);
  - el riesgo residual (n8n es el ejecutor; los pisos no cubren a un n8n que llame al host directo; `deshacer`
    retrasa, no adelanta).

### 6.a Verificación

Tramo B, después de la Tarea 5; local y liviano (el constructor). El remoto lo registra el orquestador en el PUNTO DE
CONTROL 2.

```bash
bash $S/verificar.sh mora-calendario 6 'grep -q "Orden de despliegue: registro → host → bundle → relleno" README.md && grep -q "0021_mora_calendario.sql" README.md && grep -q "99_mora_5_relleno.bats" README.md && grep -q "docker compose exec -T -e PGPASSWORD db psql -h 127.0.0.1" README.md'
```

Commit: `git commit --only -- README.md -m "docs(mora): calendario 30/60/120, contrato para el bundle, relleno y orden de despliegue"`

Luego **PUNTO DE CONTROL 2: esperar al orquestador.** Orquestador, tras el push:

```bash
bash $S/verificar.sh mora-calendario 6 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

---

## Verificación final

La corre el **orquestador** en el PUNTO DE CONTROL 2 (el remoto, sobre el mismo run del verde; el resto, local y
liviano):

```bash
bash $S/verificar.sh mora-calendario final 'gh pr checks __PR__ -R buguenocesar92/hefesto-registro --watch --interval 300 && test "$(gh pr view __PR__ -R buguenocesar92/hefesto-registro --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks __PR__ -R buguenocesar92/hefesto-registro --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
bash $S/verificar.sh mora-calendario final 'make lint'
bash $S/verificar.sh mora-calendario final 'git diff --quiet __BASE__ -- migraciones/ tests/helpers.bash tests/fixtures isla-control .github bin/migrar tests/isla ":!migraciones/0021_mora_calendario.sql"'
bash $S/verificar.sh mora-calendario final 'red-team-fuzzer .'
bash $S/verificar.sh mora-calendario final 'universal-pattern-detector --with-semgrep .'
```

La suite completa debe quedar verde en el job `pruebas` (todos los checks en `pass` con la cabeza = `HEAD`): en
particular `92_dinero_congelado.bats` (guardián reemplazado), `40_auditoria.bats`/`91_auditoria_endurecida.bats`
(`audit_log_verify()`), `93_datos_personales.bats`, `94_roles_endurecidos.bats`, `06_rol_sembrador.bats` (ninguna
función nueva ejecutable por el sembrador) y los `aislamiento:` de la 0020 (que ya está en la base rebasada). El
`git diff` contra `__BASE__` (no contra `8b69ea3`: tras el rebase la base ya trae 0020 y su helper) prueba que esta
rama solo agregó la 0021 y no tocó helpers, fixtures, la isla, el CI ni el runner.

## Fuera de alcance

- Todo `hefesto-bundle` (b, 02, zz-ejecutor, d, c, portal): día 10, cancelación por mora, run `retire`, D21, pago
  tardío con aviso, textos de correo. Lo hace la sesión del cobro con el contrato de arriba.
- El verbo del host para subir/verificar/borrar el volcado y la clave por tenant en R2 (`infra-contabo`).
- Las vistas `v_portal_*` y cualquier exposición al portal (contrato de la 0020).
- Pruebas hibernadas: no cambian (siguen `trial:` + `permanent_delete`).
- Un estado `retired` en `tenants.status` y el momento de `anonimizar_tenant` tras un retiro (hoy n-purga anonimiza a
  `deleted_at + 1 día`; si el retiro marca `deleted`, la restauración «a pedido» desde el volcado quedaría sin
  contacto): decisión del bundle, anotada en la respuesta al orquestador.
- Para el constructor: push, PR, merge y aplicar en producción. Push y PR borrador los hace el orquestador en los
  puntos de control; el **rebase sobre la cabeza en verde de la 0020 (PUNTO DE CONTROL 1) lo hace el orquestador**, no
  el constructor. Conflictos previsibles, todos triviales: `README.md` (con la 0020) y
  `Makefile` (esta rama cambia `SCRIPTS`; el carril `registro-tls` cambia el comentario de `test-isla-arranque`).
- Diferencia deliberada para el coordinador: el relleno programa `retire` a `cancelled_at + 60 días`; el contrato del
  bundle a `+30`. Se mantiene `+60` (más holgado, sin clientes reales). Si César quiere un solo valor, se cambia en
  la función de relleno sin tocar los pisos.


## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`),
  `~/bin/carga-segura`, `tests/correr.sh`, `make test` o `make test-isla*`, e inspeccionar contenedores o procesos
  ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`). Tampoco se leen el entorno, los `.env`, los
  secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas es el CI remoto** (job `pruebas` de `.github/workflows/ci.yml`; ajuste del 2-dic, sin docker
  en el Xeon). El constructor no lo reemplaza por nada local. Si algo de lo liviano no se puede correr o falta un dato:
  **`bloqueo.md`** con el error literal, sin rodeos, y se sigue con lo que no lo necesita.
- **El constructor no empuja, no abre PR, no corre `gh`** y no ejecuta los comandos `verificar.sh` marcados como del
  orquestador. Al llegar a un PUNTO DE CONTROL, se detiene.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ`, `CARGA_`, `git push` y `gh pr` en el diff, en los
  logs del constructor y en `verificacion.txt` (fuera de las entradas del orquestador). Cualquier aparición sin justificación en el plan rechaza la entrega.
- **Única aparición justificada:** el texto `docker compose exec -T -e PGPASSWORD db psql …` (y su equivalente
  `docker exec -i -e PGPASSWORD control-db …`) en `README.md` y en la cabecera de comentarios de
  `bin/rellenar-calendario-mora`, como instrucción para el operador humano (crítica M4). El constructor no lo ejecuta
  ni lo usa en tests, y el script no invoca `docker` en su código: solo lee `PSQL`.

PLAN_LISTO
