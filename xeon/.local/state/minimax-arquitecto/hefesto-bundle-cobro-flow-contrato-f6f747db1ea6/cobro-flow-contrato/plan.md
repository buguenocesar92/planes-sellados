# Plan sellado: cobro-flow-contrato (hefesto-bundle)

Origen: spec `docs/superpowers/specs/2026-12-01-pruebas-faltantes-design.md` de hefesto-scaffold (rama
`hefesto-spec-pruebas-faltantes`), §1 fila 3, §3.1 y §7 orden 1. Entidad: **Hefesto**. Solo tests: **no se toca
ningún workflow de `n8n/workflows/`**.

## Diagnóstico

### Rama base (decisión con evidencia; duda abierta para César)

La spec dice que el cobro vive en `bugfix/strix-hefesto-bundle-2026-10-20` (decisión 6 de §6, sin confirmar por
César). Evidencia del 2026-12-01 tras `git fetch`:

- `origin` no tiene `develop`; la rama de integración de hecho es `main`: los PR #5 a #8 se fusionaron en `main` y
  `.github/workflows/ci.yml:5` solo corre en PR hacia `main`.
- `git rev-list --left-right --count origin/main...origin/bugfix/strix-hefesto-bundle-2026-10-20` = `10 1`. El único
  commit propio de la rama strix (`e3894e7`) toca solo `.gitignore`. Los 10 de `main` son el gate de secretos
  (`.githooks/`), el digest de WordPress (`plantilla/`, `tests/golden/`, `tests/render/`) y docs.
- `git diff --stat origin/main origin/bugfix/strix-hefesto-bundle-2026-10-20` no toca `n8n/` ni `tests/n8n/`:
  **`01-flow-procesar.json` y el arnés son idénticos byte a byte en las dos ramas**.

Por eso el carril sale de `origin/main` (`08045b9`) y su PR va a `main`: prueba exactamente la lógica de cobro de la
rama strix y no arrastra una rama vieja sin los arreglos del gate. **Duda para César:** cuál de las dos está
desplegada (Coolify). Para estos tests da lo mismo porque el workflow es idéntico; sí importa para `cobro-mora-30-60`.

`HEFESTO_REGISTRO` (migraciones que usa el arnés) apunta a `/home/cesar/Dev/personal/hefesto-registro`, que está en
`bugfix/strix-hefesto-registro-2026-10-20`, la rama que la spec da como vigente para el esquema.

### Dónde vive la lógica

- `n8n/workflows/01-flow-procesar.json:209`, nodo **«Aplicar pago»** (Postgres, no un nodo Code). La comparación es
  SQL: `cuadra = (p.amount = $2::bigint AND p.currency = $3)` con `$2 = body.amount` y `$3 = body.currency` del
  `getStatus` de Flow (`:211`). Solo si `cuadra AND permitida` corre el `UPDATE payments`.
- El evento queda `rejected` con `last_error = 'monto o moneda no cuadran'` y la auditoría registra
  `payment.mismatch` (CASE de `aud` en `:209`). Luego `¿Cuadra con lo esperado?` (`:241`) manda la alerta
  `alert:payment:<event_id>` al admin (`:267`).
- Idempotencia en dos capas: `00-flow-buzon` deduplica el **mismo token** por `token_hash` (índice parcial de
  `0003_indice_token_hash.sql`, ya probado en `10_buzon_flow.bats`); `01` deduplica **misma orden y estado** con la
  clave canónica `payment:<flowOrder>:status:<n>` (nodo «Clave canónica», `:140`), que manda a «Duplicado (ignorado)».
- El harness ya prueba: token desconocido (`10_buzon_flow.bats:34`), firma saliente de las llamadas a Flow
  (`10_buzon_flow.bats:43`) y transiciones/estado retrocedido (`95_transiciones_pago.bats`).

### Por qué bats n8n y no `node --test`

No hay nodo Code que extraer: la lógica es SQL dentro de un nodo Postgres, con parámetros que arma una expresión
n8n. Además el arnés **excluye** `n8n-nodes-base.code` (`tests/n8n/harness.sh:260`, `NODES_EXCLUDE`). Ejecutar el SQL
aislado obligaría a reimplementar la expresión `queryReplacement` (cómo n8n pasa `null`, decimales o texto a `$2`),
que es justo donde está el riesgo. Por eso los tests corren el workflow real en el arnés desechable existente
(`tests/n8n/correr.sh`: Postgres 17 + n8n + stub de Flow, todo en contenedores que se destruyen con trap).

### Huecos que cubre el carril (ningún bats lo prueba hoy)

`grep -rn "mismatch\|monto o moneda" tests/n8n` no encuentra nada: el rechazo por monto o moneda nunca se ejercita.
El stub (`tests/n8n/stub/stub.py:641-650`, `/_control/flow/pay`) permite cambiar `amount` (siempre con `int()`), pero
**no** `currency`, ni un `amount` nulo, ni uno no entero.

### Hallazgos previstos (se dejan en ROJO, no se arreglan aquí)

Ajustados tras la crítica del plan (Opus en subagente aparte; `agy` sin sesión iniciada: «Please sign in»).

1. **`amount` o `currency` nulos** (`:209`). `cuadra` queda `NULL`. El `UPDATE` no corre (bien). El evento queda
   `rejected` por el `coalesce`, pero `last_error` queda NULL (ninguna rama del CASE de `ev` aplica). El CASE de `aud`
   (`WHEN NOT chk.cuadra ... WHEN NOT chk.permitida ... ELSE 'payment.verified'`) no ve el NULL y, con `pending → paid`
   permitida, registra **`payment.verified`** de un pago que no se aplicó. La alerta al admin sí sale (el SELECT final
   hace `coalesce(cuadra, false)`). Vector: la auditoría de dinero dice «verificado» cuando no lo fue. Depende de que
   n8n entregue `null` como NULL; el diagnóstico del test deja escrito cuál mecanismo ocurrió.
2. **Monto no entero que redondea al del pedido** (`99999.5`). pg-promise formatea el número sin comillas
   (`99999.5::bigint`) y Postgres redondea numeric→bigint a `100000`: `cuadra` es TRUE y el pago queda `paid` con un
   monto que no es el del pedido. Es el único hallazgo con efecto directo en dinero.
3. **Monto no entero como texto** (`"100000.5"`). `'100000.5'::bigint` lanza error de cast: el evento queda en
   `processing` (el workflow 99 no cierra `webhook_events` y R está inactivo, `r-reconciliacion-flow.json:4`), con
   `workflow.error` en vez de `payment.mismatch`.
4. **Estado de Flow fuera de 1..4** (`status: 5`). `nuevo.estado` y `permitida` son NULL: no hay UPDATE, pero el
   evento queda `processed` y la auditoría dice `payment.verified`, sin alerta.
5. **Carrera en «Clave canónica»** (`:140`). Con dos notificaciones de la misma orden y estado en paralelo, el
   `NOT EXISTS` pasa en las dos transacciones (READ COMMITTED) y la segunda choca con `UNIQUE (provider,
   external_event_id)` (`hefesto-registro/migraciones/0001_esquema.sql:547`): `unique_violation`, `workflow.error` y el
   evento atascado en `processing`, en vez de `ignored_duplicate`. El pago no se aplica dos veces (lo frena el
   `FOR UPDATE`), así que es robustez, no dinero. Se reproduce de forma determinista en la base con dos sesiones
   `psql`, como `88_cobros_unicos_i.bats:271`, sin depender de que n8n haga coincidir las ejecuciones.

Estos tests van en `95_contrato_flow_hallazgos.bats` y se registran con `--rojo`. El arreglo se planifica aparte (lo
coordina dev-8a).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tests de contrato sobre un workflow existente; no se cambia
  código de producción ni hay jerarquía que ordenar.

## Tarea 1: el stub de Flow acepta monto y moneda manipulados

Archivo: `tests/n8n/stub/stub.py`, rama `ruta == "/_control/flow/pay"` (`:641-650`). Agregar, **después** del bloque
`if "amount" in c:` existente y antes de `o["paid"] = ...`, exactamente:

```python
            # Contrato (95_contrato_flow*): getStatus manipulado. amount_crudo y currency pasan TAL CUAL al
            # getStatus (null, decimales, texto u otra moneda), sin int(): así se prueba lo que haría un Flow anómalo.
            if "amount_crudo" in c:
                o["amount"] = c["amount_crudo"]
            if "currency" in c:
                o["currency"] = c["currency"]
```

Nada más cambia en el stub (el `int()` de `amount` se conserva: lo usan otros bats).

Verificación (registrar con `verificar.sh cobro-flow-contrato 1 '<cmd>'`):

```bash
python3 -m py_compile tests/n8n/stub/stub.py && grep -c 'o\["currency"\] = c\["currency"\]' tests/n8n/stub/stub.py
```

Salida esperada: código 0 y `1`.

## Tarea 2: tests de contrato en verde (archivo principal + helpers)

Crear `tests/n8n/contrato_flow.bash` (helpers compartidos por los dos archivos) con este contenido exacto:

```bash
# Helpers de 95_contrato_flow*.bats: contrato del monto y la moneda de getStatus contra el pago pendiente
# (n8n/workflows/01-flow-procesar.json:209, nodo «Aplicar pago»). Solo datos sintéticos: el stub hace de Flow.
# shellcheck shell=bash
# shellcheck disable=SC2154,SC2034 # HF_* vienen de $HF_N8N_RUN/env; CH, ORDEN y TOKEN los leen los .bats

# prospecto_contrato: crea el prospecto del archivo y deja REF en $BATS_FILE_TMPDIR/ctx (va en setup_file).
prospecto_contrato() {
  local ref
  ref="p$(openssl rand -hex 5 | cut -c1-9)"
  sql "INSERT INTO prospects (order_ref, contact_email, display_name) VALUES ('$ref', 'contrato@ejemplo.example', 'Prospecto contrato')" >/dev/null
  echo "REF=$ref" >"$BATS_FILE_TMPDIR/ctx"
}

# nuevo_anticipo: cobro único de 200000 con anticipo de 100000 CLP. Deja CH (uuid del cobro) y ORDEN (pago pendiente).
nuevo_anticipo() {
  CH="$(sql "INSERT INTO one_time_charges (prospect_id, kind, description, total_amount, deposit_amount)
             SELECT id, 'studio_project', 'contrato', 200000, 100000 FROM prospects WHERE order_ref = '$REF' RETURNING uuid")"
  interno cobro-unico "{\"charge_uuid\":\"$CH\",\"fase\":\"anticipo\"}" "contrato-$(openssl rand -hex 6)"
  [ "$HTTP_STATUS" = 201 ] || { echo "cobro-unico: $HTTP_STATUS $HTTP_BODY" >&2; return 1; }
  ORDEN="$(sql "SELECT commerce_order FROM payments p JOIN one_time_charges c ON c.id = p.one_time_charge_id WHERE c.uuid = '$CH' AND p.status = 'pending'")"
  [ -n "$ORDEN" ] || { echo "sin pago pendiente para $CH" >&2; return 1; }
  [ "$(sql "SELECT amount || ' ' || currency FROM payments WHERE commerce_order = '$ORDEN'")" = "100000 CLP" ]
}

# flow_responde <orden> <estado> [campos JSON extra para /_control/flow/pay]: Flow pasa la orden a ese estado (con el
# monto o la moneda manipulados si se indican) y notifica con un token NUEVO (con el mismo, 00 lo descartaría). Deja TOKEN.
flow_responde() {
  stub POST /_control/flow/pay "{\"commerceOrder\":\"$1\",\"status\":$2${3:+,$3}}" >/dev/null
  TOKEN="$(stub POST /_control/flow/extra_token "{\"commerceOrder\":\"$1\"}" | jq -r .token)"
  [ -n "$TOKEN" ] && [ "$TOKEN" != null ] || { echo "sin token del stub para $1" >&2; return 1; }
  flow_notificar "$TOKEN"
  [ "$HTTP_STATUS" = 200 ]
}

hash_de() { printf "encode(sha256(convert_to('%s', 'UTF8')), 'hex')" "$1"; }
# evento <token>: "status|last_error" del evento del buzón de ese token.
evento() { sql "SELECT status || '|' || coalesce(last_error, '') FROM webhook_events WHERE token_hash = $(hash_de "$1")"; }
evento_id() { sql "SELECT id FROM webhook_events WHERE token_hash = $(hash_de "$1")"; }
# esperar_evento <token> <estado> [segundos]: espera a que el evento de ese token quede en ese estado.
esperar_evento() { esperar_sql "${3:-40}" "SELECT coalesce((SELECT status = '$2' FROM webhook_events WHERE token_hash = $(hash_de "$1")), false)"; }
# esperar_fin_evento <token> [segundos]: espera a que el evento salga de received/processing. No falla si no sale:
# quien llama imprime el diagnóstico y afirma después (un evento atascado es un resultado, no un error del arnés).
esperar_fin_evento() {
  esperar_sql "${2:-40}" "SELECT coalesce((SELECT status NOT IN ('received', 'processing') FROM webhook_events WHERE token_hash = $(hash_de "$1")), false)" 2>/dev/null || true
}
# fila_pago <orden>: foto de TODO lo que un UPDATE podría cambiar en el pago (updated_at lo toca el trigger payments_touch).
fila_pago() { sql "SELECT status, amount, currency, flow_order, paid_at, verified_at, provider_snapshot::text, updated_at, tenant_id, prospect_id, kind FROM payments WHERE commerce_order = '$1'"; }
estado_cobro() { sql "SELECT status FROM one_time_charges WHERE uuid = '$CH'"; }
# auditorias <orden> <acción>: filas de audit_log de esa acción sobre ese pago.
auditorias() { sql "SELECT count(*) FROM audit_log WHERE action = '$2' AND subject_type = 'payment' AND subject_id = (SELECT id FROM payments WHERE commerce_order = '$1')"; }
errores_wf() { sql "SELECT count(*) FROM audit_log WHERE action = 'workflow.error'"; }
alerta_pago() { sql "SELECT count(*) FROM outbound_emails WHERE idempotency_key = 'alert:payment:$1' AND template = 'alert_payment' AND to_kind = 'admin' AND status = 'sent'"; }
# diagnostico <orden> <token>: lo que hizo 01, a stderr (bats lo muestra si el test falla).
diagnostico() {
  echo "diagnóstico $1: evento=[$(evento "$2")] pago=[$(sql "SELECT status || ' ' || amount FROM payments WHERE commerce_order = '$1'")] verified=$(auditorias "$1" payment.verified) mismatch=$(auditorias "$1" payment.mismatch) ignored=$(auditorias "$1" payment.transition_ignored) workflow.error=$(errores_wf)" >&2
}

# no_cuadra <campos JSON extra>: Flow dice PAGADA (2) con lo manipulado → evento rejected por monto o moneda, pago y
# cobro sin ningún cambio, una auditoría payment.mismatch, ninguna payment.verified, una alerta al admin y ningún
# workflow.error nuevo. Primero espera el final de la ejecución (la alerta es el último nodo) y recién después compara.
no_cuadra() {
  local antes cobro_antes ev err_antes
  nuevo_anticipo
  antes="$(fila_pago "$ORDEN")"
  cobro_antes="$(estado_cobro)"
  err_antes="$(errores_wf)"
  flow_responde "$ORDEN" 2 "$1"
  esperar_fin_evento "$TOKEN"
  ev="$(evento_id "$TOKEN")"
  esperar_sql 40 "SELECT count(*) = 1 FROM outbound_emails WHERE idempotency_key = 'alert:payment:$ev' AND status = 'sent'" 2>/dev/null || true
  diagnostico "$ORDEN" "$TOKEN"
  [ "$(evento "$TOKEN")" = 'rejected|monto o moneda no cuadran' ]
  [ "$(auditorias "$ORDEN" payment.verified)" = 0 ]
  [ "$(auditorias "$ORDEN" payment.mismatch)" = 1 ]
  [ "$(fila_pago "$ORDEN")" = "$antes" ]
  [ "$(estado_cobro)" = "$cobro_antes" ]
  [ "$(alerta_pago "$ev")" = 1 ]
  [ "$(errores_wf)" = "$err_antes" ]
}
```

Crear `tests/n8n/95_contrato_flow.bats` con este contenido exacto:

```bash
#!/usr/bin/env bats
# 01-flow-procesar «Aplicar pago» (n8n/workflows/01-flow-procesar.json:209): contrato del monto y la moneda que
# devuelve Flow en getStatus contra el pago pendiente. Un getStatus que no cuadra NUNCA cambia el pago ni el cobro:
# evento rejected, auditoría payment.mismatch y alerta al admin. Más la idempotencia por orden y estado (clave
# canónica payment:<flowOrder>:status:<n>); el mismo token repetido ya lo prueba 10_buzon_flow.bats.
# La firma: Flow no firma su notificación (solo manda el token); la autenticidad la da getStatus, y eso ya lo prueban
# 10_buzon_flow.bats (token desconocido → rejected) y la firma saliente s=HMAC del stub.

setup_file() {
  load helpers
  load contrato_flow
  cargar_entorno
  prospecto_contrato
}

setup() {
  load helpers
  load contrato_flow
  cargar_entorno
  # shellcheck disable=SC1091
  source "$BATS_FILE_TMPDIR/ctx"
}

@test "contrato flow: control, monto y moneda exactos → pagado, processed, payment.verified y anticipo pagado" {
  nuevo_anticipo
  flow_responde "$ORDEN" 2
  esperar_sql 40 "SELECT status = 'paid' FROM payments WHERE commerce_order = '$ORDEN'"
  esperar_evento "$TOKEN" processed
  [ "$(evento "$TOKEN")" = 'processed|' ]
  [ "$(auditorias "$ORDEN" payment.verified)" = 1 ]
  [ "$(auditorias "$ORDEN" payment.mismatch)" = 0 ]
  esperar_sql 40 "SELECT status = 'deposit_paid' FROM one_time_charges WHERE uuid = '$CH'"
}

@test "contrato flow: monto menor al del pedido (99999 de 100000) → rechazo sin cambios, mismatch y alerta" {
  no_cuadra '"amount":99999'
}

@test "contrato flow: monto mayor al del pedido (100001) → rechazo sin cambios" {
  no_cuadra '"amount":100001'
}

@test "contrato flow: monto cero → rechazo sin cambios" {
  no_cuadra '"amount":0'
}

@test "contrato flow: monto negativo (-100000) → rechazo sin cambios" {
  no_cuadra '"amount":-100000'
}

@test "contrato flow: monto no entero que redondea a otro valor (100000.5) → rechazo sin cambios" {
  no_cuadra '"amount_crudo":100000.5'
}

@test "contrato flow: mismo monto en otra moneda (USD) → rechazo sin cambios" {
  no_cuadra '"currency":"USD"'
}

@test "contrato flow: moneda en minúsculas (clp) no se normaliza → rechazo sin cambios" {
  no_cuadra '"currency":"clp"'
}

@test "contrato flow: monto y moneda manipulados a la vez (1 CLF) → rechazo sin cambios" {
  no_cuadra '"amount":1,"currency":"CLF"'
}

@test "contrato flow: alta de suscripción con monto manipulado → el tenant no se provisiona y el pago queda intacto" {
  local slug antes tenant_antes monto ev
  slug="$(slug_libre)"
  registrar "$slug" basico
  [ "$HTTP_STATUS" = 201 ] || { echo "registro: $HTTP_STATUS $HTTP_BODY" >&2; return 1; }
  ORDEN="$(sql "SELECT commerce_order FROM payments p JOIN tenants t ON t.id = p.tenant_id WHERE t.client_id = '$CLIENT_ID' AND p.status = 'pending' ORDER BY p.id DESC LIMIT 1")"
  [ -n "$ORDEN" ]
  antes="$(fila_pago "$ORDEN")"
  tenant_antes="$(sql "SELECT status FROM tenants WHERE client_id = '$CLIENT_ID'")"
  monto="$(sql "SELECT amount FROM payments WHERE commerce_order = '$ORDEN'")"
  flow_responde "$ORDEN" 2 "\"amount\":$((monto - 1))"
  esperar_evento "$TOKEN" rejected
  # la alerta es el último nodo: un despacho erróneo de a-alta ya habría salido antes que ella
  ev="$(evento_id "$TOKEN")"
  esperar_sql 40 "SELECT count(*) = 1 FROM outbound_emails WHERE idempotency_key = 'alert:payment:$ev' AND status = 'sent'"
  sleep 3
  diagnostico "$ORDEN" "$TOKEN"
  [ "$(evento "$TOKEN")" = 'rejected|monto o moneda no cuadran' ]
  [ "$(fila_pago "$ORDEN")" = "$antes" ]
  [ "$(sql "SELECT status FROM tenants WHERE client_id = '$CLIENT_ID'")" = "$tenant_antes" ]
  [ "$(sql "SELECT count(*) FROM provisioning_runs r JOIN tenants t ON t.id = r.tenant_id WHERE t.client_id = '$CLIENT_ID'")" = 0 ]
  [ "$(auditorias "$ORDEN" payment.mismatch)" = 1 ]
  [ "$(auditorias "$ORDEN" payment.verified)" = 0 ]
}

@test "contrato flow: otra notificación (token nuevo) de la misma orden y estado → ignored_duplicate, sin volver a aplicar el pago" {
  local antes tok2 err_antes
  nuevo_anticipo
  flow_responde "$ORDEN" 2
  esperar_sql 40 "SELECT status = 'deposit_paid' FROM one_time_charges WHERE uuid = '$CH'"
  esperar_evento "$TOKEN" processed
  antes="$(fila_pago "$ORDEN")"
  err_antes="$(errores_wf)"
  tok2="$(stub POST /_control/flow/extra_token "{\"commerceOrder\":\"$ORDEN\"}" | jq -r .token)"
  flow_notificar "$tok2"; [ "$HTTP_STATUS" = 200 ]
  esperar_evento "$tok2" ignored_duplicate
  [ "$(fila_pago "$ORDEN")" = "$antes" ]
  [ "$(auditorias "$ORDEN" payment.verified)" = 1 ]
  [ "$(errores_wf)" = "$err_antes" ]
}
```

Reglas de la tarea:
- Los tests son el contrato: **no se cambian las aserciones** para que pasen. Si un test de este archivo sale rojo,
  primero se descarta un error del propio test (nombre de columna, helper, JSON del stub). Si la causa está en el
  workflow (por ejemplo, `100000.5` llega como texto y da error de cast), **no se arregla el workflow**: el test se
  mueve tal cual a `95_contrato_flow_hallazgos.bats` cambiando el prefijo del nombre a `contrato flow hallazgo:`, y la
  causa (archivo:línea y la línea `diagnóstico` de la salida) se anota en `verificacion.txt`.
- No subir los tiempos de espera para que algo pase; una espera vencida es un resultado.
- No se toca nada de `n8n/workflows/` (en particular, **nunca** `b-cobranza.json`, que corrige otro carril),
  `.githooks/` ni `.github/`.

Verificación (registrar con `verificar.sh cobro-flow-contrato 2 '<cmd>'`), desde la raíz del worktree:

```bash
/home/cesar/bin/carga-segura cfc-t2 -- env HEFESTO_REGISTRO=/home/cesar/Dev/personal/hefesto-registro HF_N8N_PREFIJO=hf-n8n-cfc BATS_FILTRO='^contrato flow:' tests/n8n/correr.sh
```

Salida esperada: código 0; salida TAP `1..11` (o el número que quede si algún test se movió a hallazgos, justificado)
sin ninguna línea `not ok`; y la línea `limpieza: docker ps -a y docker network ls sin recursos hf-n8n-cfc-*`.

## Tarea 3: hallazgos en ROJO (sin arreglo)

Crear `tests/n8n/95_contrato_flow_hallazgos.bats` con este contenido exacto (más los tests que la Tarea 2 haya
movido aquí):

```bash
#!/usr/bin/env bats
# Hallazgos del contrato de 01-flow-procesar (n8n/workflows/01-flow-procesar.json:140 «Clave canónica» y :209
# «Aplicar pago»). Cada test fija el comportamiento correcto y HOY FALLA. Este carril NO arregla el workflow: el
# arreglo se planifica aparte. Ver el plan .superpowers/minimax/cobro-flow-contrato/plan.md, «Hallazgos previstos».

setup_file() {
  load helpers
  load contrato_flow
  cargar_entorno
  prospecto_contrato
}

setup() {
  load helpers
  load contrato_flow
  cargar_entorno
  # shellcheck disable=SC1091
  source "$BATS_FILE_TMPDIR/ctx"
}

@test "contrato flow hallazgo: getStatus sin monto (amount null) → rechazo por monto o moneda, payment.mismatch y nunca payment.verified" {
  no_cuadra '"amount_crudo":null'
}

@test "contrato flow hallazgo: getStatus sin moneda (currency null) → rechazo por monto o moneda, payment.mismatch y nunca payment.verified" {
  no_cuadra '"currency":null'
}

@test "contrato flow hallazgo: monto no entero que redondea al del pedido (99999.5) → rechazo, nunca pagado" {
  no_cuadra '"amount_crudo":99999.5'
}

@test "contrato flow hallazgo: monto no entero como texto (\"100000.5\") → rechazo por monto o moneda, sin error del workflow ni evento atascado" {
  no_cuadra '"amount_crudo":"100000.5"'
}

@test "contrato flow hallazgo: estado de Flow fuera de 1..4 (5) → pago intacto, evento no processed y nunca payment.verified" {
  local antes
  nuevo_anticipo
  antes="$(fila_pago "$ORDEN")"
  flow_responde "$ORDEN" 5
  esperar_fin_evento "$TOKEN"
  sleep 3
  diagnostico "$ORDEN" "$TOKEN"
  [ "$(fila_pago "$ORDEN")" = "$antes" ]
  [ "$(auditorias "$ORDEN" payment.verified)" = 0 ]
  [[ "$(evento "$TOKEN")" != processed* ]]
}

@test "contrato flow hallazgo: carrera en «Clave canónica» (base de datos) → la segunda sesión queda como duplicado, sin unique_violation" {
  local q a b ev_a ev_b fo
  q="$(jq -r '.nodes[] | select(.name == "Clave canónica") | .parameters.query' "$BATS_TEST_DIRNAME/../../n8n/workflows/01-flow-procesar.json")"
  [ -n "$q" ]
  sesion() { docker exec -i -e PGOPTIONS='-c search_path=registry' "$HF_PG" psql -X -q -At -v ON_ERROR_STOP=1 -U postgres -d hefesto_registry; }
  ev_a="$(sql "INSERT INTO webhook_events (provider, external_event_id, event_type, status) VALUES ('flow', 'carrera-a-$(openssl rand -hex 6)', 'flow.payment_confirmation', 'processing') RETURNING id")"
  ev_b="$(sql "INSERT INTO webhook_events (provider, external_event_id, event_type, status) VALUES ('flow', 'carrera-b-$(openssl rand -hex 6)', 'flow.payment_confirmation', 'processing') RETURNING id")"
  fo="$((900000000 + RANDOM * 1000 + RANDOM % 1000))"
  # A fija la clave canónica de (fo, 2) y la sostiene 4 s dentro de su transacción; B llega a los 1,5 s con la misma
  ( printf 'BEGIN;\nPREPARE r(text, text, text, text) AS %s;\nEXECUTE r($$%s$$, $$%s$$, $$2$$, $$contrato-carrera$$);\nSELECT pg_sleep(4);\nCOMMIT;\n' "$q" "$ev_a" "$fo" | sesion | head -1 >"$BATS_TEST_TMPDIR/a" ) &
  sleep 1.5
  b="$(printf 'PREPARE r(text, text, text, text) AS %s;\nEXECUTE r($$%s$$, $$%s$$, $$2$$, $$contrato-carrera$$);\n' "$q" "$ev_b" "$fo" | sesion 2>&1)" || true
  wait
  a="$(cat "$BATS_TEST_TMPDIR/a")"
  echo "diagnóstico carrera: A=[$a] B=[$b] evento_b=$(sql "SELECT status FROM webhook_events WHERE id = $ev_b")" >&2
  [ "$a" = t ]
  [ "$b" = f ]
  [ "$(sql "SELECT status FROM webhook_events WHERE id = $ev_b")" = ignored_duplicate ]
}
```

Reglas de la tarea:
- **No se arregla el workflow ni se relajan las aserciones.** Si un test de este archivo pasa en verde contra el
  código actual, se mueve al archivo principal con el prefijo `contrato flow:` y se anota en `verificacion.txt`
  (con la salida que lo muestra verde); el `--rojo` de abajo se registra solo con los que siguen rojos.
- Antes de registrar el rojo, comprobar en la salida que **cada** test falla por una aserción del contrato y que la
  línea `diagnóstico` muestra el mecanismo (p. ej. `verified=1`, `evento=[rejected|]`, `evento=[processing|]`,
  `B=[ERROR: duplicate key ...]`) y no por el arnés (Docker, arranque, error de SQL del propio test, prospecto
  inexistente). Un rojo por el arnés no vale: se corrige el test (no la aserción) y se repite. Copiar la línea
  `diagnóstico` de cada test a `verificacion.txt`.
- La marca final (skip con referencia o grupo aparte) la decide dev-8a antes del PR; el archivo aparte con su propio
  prefijo permite que `BATS_FILTRO='^contrato flow:'` corra solo lo verde.

Verificación (registrar con `verificar.sh cobro-flow-contrato 3 --rojo '<cmd>'`):

```bash
/home/cesar/bin/carga-segura cfc-t3 -- env HEFESTO_REGISTRO=/home/cesar/Dev/personal/hefesto-registro HF_N8N_PREFIJO=hf-n8n-cfc BATS_FILTRO='^contrato flow hallazgo:' tests/n8n/correr.sh
```

Salida esperada: código distinto de 0; TAP con `not ok` en **cada** test del archivo; y aun así la línea de
limpieza `sin recursos hf-n8n-cfc-*`.

## Verificación final

Registrar con `verificar.sh cobro-flow-contrato final '<cmd>'`, cada uno por separado:

1. Lint del CI: `make lint ESTRICTO=1` → código 0 (shellcheck, gitleaks sobre los archivos nuevos, etc.).
2. `shellcheck -x tests/n8n/contrato_flow.bash` → código 0 (no está en `SCRIPTS_SH` de `Makefile:5`).
3. Bats que corre el CI (sin Docker): `bats --recursive $(ls -d tests/* | grep -v '^tests/n8n$')` → código 0.
4. Regresión de los vecinos que pasan por 01 o por el stub de Flow:
   `/home/cesar/bin/carga-segura cfc-reg -- env HEFESTO_REGISTRO=/home/cesar/Dev/personal/hefesto-registro HF_N8N_PREFIJO=hf-n8n-cfc BATS_FILTRO='^(transiciones|buzón|token que Flow|las llamadas a Flow|i[: ]|R:|alta:|contrato flow:)' tests/n8n/correr.sh` → código 0, sin `not ok`.
5. `red-team-fuzzer .` → código 0.
6. `universal-pattern-detector --with-semgrep .` → código 0.

## Reglas del carril

- Solo fixtures sintéticos (`*.example`, montos inventados). Nunca datos reales de clientes ni credenciales de Flow.
  No leer `.env` ni ningún secreto.
- Todo lo pesado (cualquier `tests/n8n/correr.sh`) va por `/home/cesar/bin/carga-segura`. **Prohibido** exportar o
  fijar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*` / `CARGA_*` que afloje los frenos; si la
  cola está llena, se espera.
- Commits en español, Conventional Commits (`test(n8n): ...`), sin atribución a IA, con
  `git -c core.fsmonitor=false commit --only -- <rutas>`. Nunca `git stash`, nunca `HUMAN_OVERRIDE`, nunca `--no-verify`.
- Un commit por tarea. No hacer push ni PR (lo hace el arquitecto tras la revisión).
- No tocar el arnés de revisión (`~/.claude/skills/...`) ni el plan.

## Fuera de alcance

- Arreglar «Aplicar pago» o «Clave canónica» (NULL de `cuadra`, `last_error`, montos no enteros, estado fuera de
  1..4, carrera de la clave): se planifica aparte, lo coordina dev-8a.
- `b-cobranza.json` y la mora 30–60: los corrige otro carril (dev-6a).
- El monto cobrado al subir de plan (prorrateo): depende de la decisión 2 de §6 de la spec, que César no ha tomado.
- Estado retrocedido y transiciones: ya los cubre `95_transiciones_pago.bats`. El mismo token repetido (también en
  paralelo): `10_buzon_flow.bats:51`.
- Firma de la notificación de Flow: Flow no firma la notificación; la autenticidad por `getStatus` y la firma
  saliente ya están probadas en `10_buzon_flow.bats`.
- Anotados para otro carril: `commerceOrder desconocido` (alerta sin fila de auditoría, sin bats) y `currency` con
  espacio final (`'CLP '`: con `char(3)` la comparación bpchar ignora el espacio y cuadra; decidir si se acepta).
- `hefesto-registro` (bats SQL), `hefesto-pos` y `hefesto-portal`: otros carriles.
- Agregar `tests/n8n` al CI de GitHub (usa Docker y minutos): se queda en el Xeon por `make test-n8n`.

PLAN_LISTO
