# Plan `mora-aviso-y-gracia`: pago tardío con aviso y gracia de 10 días (hefesto-bundle)

> Crítica: Opus (solo lectura), 1-dic-2026, con 8 objeciones, todas incorporadas: `tardio` atado a `p`; e2e que cuenta envíos reales al stub; ruta de `bloqueo.md`; comandos vía `verificar.sh`; CTE protegidas; riesgo de Flow anotado; ids aleatorios declarados; rutas comprobadas. Gemini sin arnés y DeepSeek sin saldo.

**Objetivo.** En `n8n/workflows/b-cobranza.json`, cuando llega el pago de una factura de un tenant ya cancelado o borrado, la factura se marca pagada como hoy y nada se reactiva. Además queda una fila de auditoría propia (`dunning.paid_late`) y sale una alerta al administrador por el mismo `Enviar (zz-email)` de las otras alertas, una sola vez por pago. Aparte, la gracia por omisión de la cobranza (`dunning_dias_gracia`) pasa de 5 a 10 días en el SQL, el README y los tests; el reparto de avisos no se toca porque ya es proporcional a la gracia.

Repo: `/home/cesar/ai-worktrees/hefesto-bundle-cobro-mora-30-60` (rama `feature/cobro-mora-30-60`, limpia y al día con `origin/main`). Todas las rutas del plan son relativas a ese worktree salvo que se indique.

## Diagnóstico

**A. Pago tardío**

- `n8n/workflows/b-cobranza.json:618` — consulta del nodo «Factura pagada» (nodo en `:616-638`, id `89da44f3-…`). Hoy:
  - marca el pago `paid` (CTE `p`, solo si estaba `pending`) y anula las acciones `invoice:<id>` (CTE `canc`);
  - crea la run `reactivate` solo con `x.status = 'suspended' AND x.cancelled_at IS NULL AND x.motivo = 'dunning' AND otras.n = 0`;
  - audita `dunning.paid` (CTE `aud2`, condicionada a `EXISTS (SELECT 1 FROM p)`);
  - devuelve `conocida, marcada, run_id, nuevo`. Para un cancelado o borrado no hay aviso a nadie.
- `b-cobranza.json:1000-1010` — «Factura pagada» tiene una sola salida conectada, a «¿Run de reactivación nueva?» (`:639-673`). Su salida de error (`onError: continueErrorOutput`, `:637`) no está conectada.
- Entradas a «Factura pagada»: «Para pagada» (`:600-613`, desde R) y «Pagada en Flow» (desde 02, al vencer `suspend_after_grace` y ver la factura pagada).
- Mecanismo de alerta del workflow: un nodo `set` arma `{tenant_id, idempotency_key, template, to_kind: 'admin', subject, text}` y lo conecta a «Enviar (zz-email)». Ejemplo: «Alerta factura dudosa» (`:585-599`, conexión en `:978-988`).
- `n8n/workflows/zz-email.json`, nodo «Reservar correo»: `INSERT INTO outbound_emails … ON CONFLICT (idempotency_key) DO NOTHING`; si ya estaba `sent` no reenvía. `outbound_emails.idempotency_key` es `UNIQUE` (`hefesto-registro` `origin/main:migraciones/0001_esquema.sql:653`), así que la alerta es idempotente por clave.
- `n8n/workflows/r-reconciliacion-flow.json`, nodo «Facturas por pagar»: consulta en Flow todo pago `pending` con `flow_invoice_id`, sin mirar el estado del tenant. Por eso el pago de un cancelado llega a b una vez. La rama `reactivar` excluye `cancelled_at IS NOT NULL`.
- `audit_log.action` es texto libre: `action text NOT NULL`, sin CHECK (`origin/main:migraciones/0001_esquema.sql:710`). Ninguna migración 0002–0019 le agrega uno; el único CHECK posterior es `audit_log_sin_pii` sobre las claves del jsonb (`0010_datos_personales.sql:63`). **Una acción nueva no necesita migración.**
- `outbound_emails.template` también es texto libre (`0001_esquema.sql:654`); `to_kind` admite `admin` (`:655`).
- `tenant.mark_cancelled` (`n8n/workflows/zz-ejecutor.json:575`) no anula las acciones `invoice:<id>` de la cobranza. El e2e lo aprovecha: no se cambia.
- Tests estáticos que condicionan el cambio (`tests/estaticos/n8n.bats`, 51 tests hoy):
  - `:499-534` fija `'reactivate:' || x.client_id || ':' || $1` y que cada `INSERT INTO provisioning_runs` de b tenga `ON CONFLICT DO NOTHING`;
  - `:536-550` prohíbe montos literales (`(amount|price|precio|monto|price_monthly)["' ]*[:=][ ]*[0-9]`);
  - `:552-564` prohíbe `contact_email|rut|legal_name|display_name|description` dentro de cada `INSERT INTO audit_log`. Busca la subcadena `rut`: no usar palabras como «ruta» en ese INSERT ni en el texto de la alerta;
  - `:604-611` exige que todo nodo tenga entrada y toda conexión apunte a un nodo existente;
  - `:12-23` exige ids de workflow únicos y `:31-35` limita los tipos de nodo (`if` y `set` están permitidos).
- `tests/estaticos/dedicado-guardas.bats:30-37` (`tests/lib/n8n-grafo.py corte`): los nodos nuevos cuelgan de «Factura pagada», detrás de la guarda, así que no lo rompen.

**B. Gracia de 10 días**

- **Riesgo explícito (crítica Opus):** el comentario actual coordinaba los 5 días con los 3 reintentos de cobro de Flow. Los 10 días los decidió César (calendario único §5.5, día 10 = suspensión). No está verificado qué estado devuelve `invoice/get` cuando Flow agota sus reintentos: si al día 10 no es 0 ni 1, «¿Estado de la factura?» lo manda a la salida 2 (alerta «dudosa») y no suspende. Queda anotado para el PR; no se cambia aquí.

- `b-cobranza.json:144` (nodo «Registrar factura vencida», `:150`): comentario `-- [DECISIÓN 4-3: default = 5 días de gracia, …]` y `coalesce(nullif(current_setting('hefesto.dunning_dias_gracia', true), ''), '5')::int AS dias`.
- **El reparto ya es proporcional, no se cambia** (misma línea, CTE `acc`): `('dunning_reminder', now() + (g.grace_until - now()) / 2)` y `('suspend_after_grace', g.grace_until)`. Con 10 días queda aviso 1 el día 0, aviso 2 el día 5 y suspensión el día 10.
- Los correos (`:238`, `:350`) muestran la fecha `grace`, no un número de días: no hay texto que cambiar ahí.
- `n8n/README.md:40` («gracia `dunning_dias_gracia` (5, DECISIÓN 4-3)») y `n8n/README.md:550` (`| dunning_dias_gracia | 5 | …`).
- `tests/n8n/82_cobranza_b.bats:2` (comentario), `:28` (título «gracia de 5 días») y `:33` (aserción `= 5`).
- `tests/n8n/harness.sh:134-165` no fija `dunning_dias_gracia`: las e2e usan el valor por omisión del SQL.
- El valor por omisión vive solo en este repo. `git -C /home/cesar/Dev/personal/hefesto-registro grep dias_gracia origin/main` no devuelve nada. En el registro solo hay un comentario «3–5 días de gracia» en `migraciones/0001_esquema.sql:372` (según el diagnóstico previo; fuera de alcance).
- No hay más «5 días» de gracia en `README.md`, `docs/`, `scripts/` ni otros workflows (grep hecho).

**Entorno de pruebas**

- **Regla del Xeon (César, 2-dic-2026): «nada de carga en este xeon nunca mas todo por github solo construccion de codigo».** En el Xeon solo se construye código: nada de docker, suites completas ni escáneres pesados. Aquí solo se corre `bats tests/estaticos/n8n.bats`, `bats tests/estaticos/dedicado-guardas.bats` y un `jq` (sin servicios ni base). `carga-segura` y `tests/n8n/correr.sh` ya no se usan en este plan.
- `Makefile:22-24`: `make test` corre `bats --recursive` de todo `tests/` menos `tests/n8n`, más `make test-js`. Sin docker; **lo corre el CI del PR** (`.github/workflows/ci.yml`: `make validar-packs`, `bats` de todo `tests/` menos `tests/n8n`, `make test-js`, `make lint ESTRICTO=1`), no el Xeon.
- `Makefile:30-31`: `make test-n8n` corre `tests/n8n/correr.sh` (docker). **El CI del repo NO lo corre** (`ci.yml:43`: «todo tests/ menos tests/n8n, que usa docker»). Los e2e de `tests/n8n/82_cobranza_b.bats` se escriben igual, literales, pero quedan sin verificar en el PR: anotado en «Fuera de alcance».
- `tests/n8n/harness.sh:31` y `:82`: el e2e necesita `HEFESTO_REGISTRO` porque `../hefesto-registro` no existe junto a este worktree (dato para quien lo corra fuera del Xeon; el constructor no lo corre).
- No usar `/home/cesar/Dev/personal/hefesto-registro`: está en una rama de bugfix.
- No existe `CHANGELOG*` en el repo.

## Patrones de diseño (Refactoring Guru)

Ninguno. El cambio son dos CTE y dos nodos (`if` + `set`) dentro de un workflow declarativo de n8n, reutilizando tal cual el mecanismo de alerta que ya existe, más una constante. No hay código orientado a objetos ni variación de comportamiento que justifique Strategy, Observer o Template Method.

## Tarea 1 — Pago tardío: auditoría propia y alerta al administrador

**Archivos:** `n8n/workflows/b-cobranza.json`, `tests/estaticos/n8n.bats`, `tests/n8n/82_cobranza_b.bats`, `n8n/README.md`.

### 1.1 Test estático (agregar al final de `tests/estaticos/n8n.bats`)

```bash
@test "b: pago tardío (tenant cancelado o borrado) → auditoría 'dunning.paid_late' una sola vez y alerta al admin por zz-email, sin reactivar" {
  local c a
  c="$(jq -r '.nodes[] | select(.name == "Factura pagada") | .parameters.query' "$WF/b-cobranza.json")"
  # quién es tardío: cancelado (cancelled_at) o borrado
  grep -qF "tarde AS (SELECT x.id, x.client_id, x.status FROM x WHERE x.cancelled_at IS NOT NULL OR x.status IN ('deleting', 'deleted'))" <<<"$c"
  # la fila propia nace solo en la transición pending → paid (EXISTS p): un segundo aviso del mismo pago no la repite
  grep -qF "'dunning.paid_late', 'payment', pp.id" <<<"$c"
  grep -qF "FROM pp, tarde WHERE EXISTS (SELECT 1 FROM p) RETURNING 1" <<<"$c"
  grep -qF "EXISTS (SELECT 1 FROM tarde) AND EXISTS (SELECT 1 FROM p) AS tardio" <<<"$c"
  # el resto de la consulta no se toca: marcar solo si estaba pending, anular las acciones de la factura, reactivar la suscripción
  grep -qF "FROM pp WHERE x.id = pp.id AND x.status = 'pending' RETURNING x.id)" <<<"$c"
  grep -qF "WHERE a.tenant_id = pp.tenant_id AND a.reason_ref = 'invoice:' || \$1 AND a.status = 'scheduled' RETURNING a.id)" <<<"$c"
  grep -qF "WHERE s.id = pp.subscription_id AND s.status IN ('past_due', 'suspended') AND otras.n = 0 RETURNING s.id)" <<<"$c"
  jq -e '.nodes[] | select(.name == "Factura pagada") | .parameters.options.queryReplacement == "={{ [ String($json.invoice_id), $execution.id ] }}"' "$WF/b-cobranza.json" >/dev/null
  # la factura se sigue marcando pagada como antes y un cancelado nunca se reactiva (condición de la run intacta)
  grep -qF "'dunning.paid', 'payment', pp.id" <<<"$c"
  grep -qF "FROM x, otras WHERE x.status = 'suspended' AND x.cancelled_at IS NULL AND x.motivo = 'dunning' AND otras.n = 0" <<<"$c"
  # grafo: «Factura pagada» → «¿Pago tardío?» (además de la reactivación) → «Alerta pago tardío» → «Enviar (zz-email)»
  jq -e '.connections["Factura pagada"].main[0] | map(.node) | (index("¿Run de reactivación nueva?") != null) and (index("¿Pago tardío?") != null)' "$WF/b-cobranza.json" >/dev/null
  jq -e '.nodes[] | select(.name == "¿Pago tardío?") | .type == "n8n-nodes-base.if" and .parameters.conditions.conditions[0].leftValue == "={{ $json.tardio === true }}"' "$WF/b-cobranza.json" >/dev/null
  jq -e '.connections["¿Pago tardío?"].main | length == 1 and .[0][0].node == "Alerta pago tardío"' "$WF/b-cobranza.json" >/dev/null
  jq -e '.connections["Alerta pago tardío"].main[0][0].node == "Enviar (zz-email)"' "$WF/b-cobranza.json" >/dev/null
  # el aviso: al admin, clave por factura (zz-email no lo manda dos veces), sin datos personales
  a="$(jq -r '.nodes[] | select(.name == "Alerta pago tardío") | .parameters.jsonOutput' "$WF/b-cobranza.json")"
  grep -qF "idempotency_key: 'alert:late_payment:' + \$json.invoice_id" <<<"$a"
  grep -qF "template: 'alert_late_payment'" <<<"$a"
  grep -qF "to_kind: 'admin'" <<<"$a"
  grep -qF "tenant_id: \$json.tenant_id" <<<"$a"
  ninguna grep -Eq "contact_email|rut|legal_name|display_name" <<<"$a"
  # documentado
  grep -qF 'alert:late_payment:<invoiceId>' "$RAIZ/n8n/README.md"
  grep -qF 'dunning.paid_late' "$RAIZ/n8n/README.md"
}
```

### 1.2 Test e2e (agregar como ÚLTIMO test de `tests/n8n/82_cobranza_b.bats`)

Debe quedar último porque cancela el tenant que comparte el archivo.

```bash
@test "b: pago tardío de un tenant cancelado → factura pagada, sin reactivar, auditoría 'dunning.paid_late' y alerta al admin una sola vez" {
  local inv=$((900000 + RANDOM))
  factura "$inv" 0
  reconciliar
  esperar_sql 60 "SELECT count(*) = 1 FROM payments WHERE flow_invoice_id = $inv AND status = 'pending'"
  # el tenant se cancela con la factura todavía impaga (camino real: d-cancelacion + ejecutor)
  interno cancelar "{\"tenant_uuid\":\"$TENANT_UUID\"}" "cancel-tardio-$CLIENT_ID"
  [ "$HTTP_STATUS" = 202 ]
  esperar_run "$CLIENT_ID" cancel succeeded 90
  [ "$(sql "SELECT status || ' ' || (cancelled_at IS NOT NULL) FROM tenants WHERE client_id = '$CLIENT_ID'")" = "suspended true" ]
  [ "$(servicio)" = exited ]
  # el cliente paga la factura vieja: R lo ve en Flow y b la marca pagada como siempre
  factura "$inv" 1
  reconciliar
  esperar_sql 60 "SELECT status = 'paid' FROM payments WHERE flow_invoice_id = $inv"
  # constancia propia del pago tardío y alerta al admin
  esperar_sql 30 "SELECT count(*) = 1 FROM audit_log a JOIN payments p ON p.id = a.subject_id WHERE a.action = 'dunning.paid_late' AND a.subject_type = 'payment' AND p.flow_invoice_id = $inv"
  [ "$(sql "SELECT a.client_id || ' ' || (a.after_state->>'invoice_id') || ' ' || (a.after_state->>'tenant_status') FROM audit_log a JOIN payments p ON p.id = a.subject_id WHERE a.action = 'dunning.paid_late' AND p.flow_invoice_id = $inv")" = "$CLIENT_ID $inv suspended" ]
  [ "$(sql "SELECT count(*) FROM audit_log a JOIN payments p ON p.id = a.subject_id WHERE a.action = 'dunning.paid' AND a.subject_type = 'payment' AND p.flow_invoice_id = $inv")" = 1 ]
  esperar_sql 30 "SELECT count(*) = 1 FROM outbound_emails WHERE idempotency_key = 'alert:late_payment:$inv' AND to_kind = 'admin' AND status = 'sent'"
  local filtro=".method == \"POST\" and .path == \"/emails\" and (.body.subject | tostring | contains(\"Pago de un tenant cancelado o borrado ($CLIENT_ID)\"))"
  [ "$(n_peticiones resend "$filtro")" = 1 ]
  # nada se reactiva: ni run, ni tenant, ni suscripción, ni servicio
  [ "$(sql "SELECT count(*) FROM provisioning_runs WHERE idempotency_key = 'reactivate:$CLIENT_ID:$inv'")" = 0 ]
  [ "$(sql "SELECT status || ' ' || (cancelled_at IS NOT NULL) FROM tenants WHERE client_id = '$CLIENT_ID'")" = "suspended true" ]
  [ "$(sql "SELECT s.status FROM subscriptions s JOIN tenants t ON t.id = s.tenant_id WHERE t.client_id = '$CLIENT_ID'")" = cancelled ]
  [ "$(servicio)" = exited ]
  # segundo aviso del mismo pago: se revive a mano (dato de prueba) la acción de la factura; 02 la toma, b consulta Flow,
  # la ve pagada y vuelve a pasar por «Factura pagada», que la anula otra vez
  sql "UPDATE scheduled_actions SET status = 'scheduled', done_at = NULL, run_at = now() - interval '1 second' WHERE reason_ref = 'invoice:$inv' AND action = 'suspend_after_grace'" >/dev/null
  tick
  esperar_sql 60 "SELECT count(*) = 1 FROM scheduled_actions WHERE reason_ref = 'invoice:$inv' AND action = 'suspend_after_grace' AND status = 'cancelled'"
  sleep 5
  [ "$(sql "SELECT count(*) FROM audit_log a JOIN payments p ON p.id = a.subject_id WHERE a.action = 'dunning.paid_late' AND p.flow_invoice_id = $inv")" = 1 ]
  [ "$(sql "SELECT count(*) FROM outbound_emails WHERE idempotency_key LIKE 'alert:late_payment:$inv%'")" = 1 ]
  # ningún envío real nuevo al proveedor de correo en la segunda pasada
  [ "$(n_peticiones resend "$filtro")" = 1 ]
  [ "$(sql "SELECT count(*) FROM provisioning_runs WHERE idempotency_key = 'reactivate:$CLIENT_ID:$inv'")" = 0 ]
  [ "$(sql "SELECT count(*) FROM audit_log_verify()")" = 0 ]
}
```

El caso «borrado» queda cubierto solo por el estático (fragmento `x.status IN ('deleting', 'deleted')`). Llevar un tenant hasta `deleted` en e2e ya lo hace `50_cancelacion.bats` y no se duplica aquí.

### 1.3 Rojo antes del cambio

- **Estático:** `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mora-aviso-y-gracia 1 --rojo 'bats /home/cesar/ai-worktrees/hefesto-bundle-cobro-mora-30-60/tests/estaticos/n8n.bats -f "pago tardío"'` da `not ok 1 b: pago tardío …`, fallando en el primer `grep -qF "tarde AS …"`.
- **E2E:** no se corre en el Xeon (docker). Se escribe literal; su rojo/verde queda fuera del registro local (ver «Fuera de alcance»). El rojo de la tarea lo da el estático.

### 1.4 Cambio exacto

**(a) Consulta de «Factura pagada» (`b-cobranza.json:618`).** Dentro del JSON cada salto de línea es `\n`. No se toca ninguna CTE existente.

Insertar entre el cierre de `aud2 AS (… RETURNING 1),` y `aud AS (`:

```sql
-- Pago tardío: el tenant ya está cancelado (cancelled_at) o borrado. La factura queda pagada y nada se reactiva (ver run);
-- queda constancia propia y aviso al admin. La fila nace solo en la transición pending → paid (p): un segundo aviso no la repite.
tarde AS (SELECT x.id, x.client_id, x.status FROM x WHERE x.cancelled_at IS NOT NULL OR x.status IN ('deleting', 'deleted')),
aud3 AS (
  INSERT INTO audit_log (actor_type, actor_ref, tenant_id, client_id, action, subject_type, subject_id, after_state)
  SELECT 'n8n', $2, pp.tenant_id, tarde.client_id, 'dunning.paid_late', 'payment', pp.id,
         jsonb_build_object('invoice_id', $1::bigint, 'tenant_status', tarde.status)
  FROM pp, tarde WHERE EXISTS (SELECT 1 FROM p) RETURNING 1),
```

Reemplazar el `SELECT` final por:

```sql
SELECT EXISTS (SELECT 1 FROM pp) AS conocida, EXISTS (SELECT 1 FROM p) AS marcada, (SELECT id FROM run) AS run_id,
       EXISTS (SELECT 1 FROM run) AS nuevo, EXISTS (SELECT 1 FROM tarde) AND EXISTS (SELECT 1 FROM p) AS tardio,
       (SELECT id FROM tarde) AS tenant_id, (SELECT client_id FROM tarde) AS client_id, $1::text AS invoice_id
```

`queryReplacement` no cambia (`$1` factura, `$2` ejecución).

Decisión de idempotencia:
- La auditoría depende de `p` (la transición `pending → paid`, protegida por el candado de fila de `payments`).
- La bandera `tardio` también depende de `p`: solo la pasada que hizo la transición `pending → paid` envía la alerta. Dos pasadas simultáneas (R y 02 al vencer la gracia) no mandan dos correos, y volver a pasar por un pago ya pagado no genera una alerta falsa. Un correo que falle **no se reintenta** (no hay pasada posterior: R solo mira pagos `pending` y `canc` anula las acciones). El registro permanente es la fila `dunning.paid_late` de `audit_log`.

**(b) Dos nodos nuevos** en `nodes` (después de «Ejecutar reactivación», `:689-710`). Los `id` se generan con `uuidgen` (tres valores distintos: dos nodos y la condición) y no pueden repetir ninguno del archivo. Excepción declarada: el archivo usa ids deterministas, pero ningún test ni herramienta exige ese esquema; un UUID aleatorio es válido para n8n:

```json
{
  "parameters": {
    "conditions": {
      "options": { "caseSensitive": true, "leftValue": "", "typeValidation": "loose", "version": 2 },
      "conditions": [
        {
          "id": "<uuidgen>",
          "leftValue": "={{ $json.tardio === true }}",
          "rightValue": "",
          "operator": { "type": "boolean", "operation": "true", "singleValue": true }
        }
      ],
      "combinator": "and"
    },
    "looseTypeValidation": true,
    "options": {}
  },
  "id": "<uuidgen>",
  "name": "¿Pago tardío?",
  "type": "n8n-nodes-base.if",
  "typeVersion": 2.2,
  "position": [1920, 1440]
},
{
  "parameters": {
    "mode": "raw",
    "jsonOutput": "={{ JSON.stringify({ tenant_id: $json.tenant_id, idempotency_key: 'alert:late_payment:' + $json.invoice_id, template: 'alert_late_payment', to_kind: 'admin',\n      subject: '[Hefesto] Pago de un tenant cancelado o borrado (' + $json.client_id + ')', text: 'Flow informa pagada la factura ' + $json.invoice_id + ' del tenant ' + $json.client_id + ', que ya está cancelado o borrado. '\n      + 'El pago quedó marcado como pagado y NO se reactivó nada. Revisar a mano: reembolso o acuerdo con el cliente.' }) }}",
    "options": {}
  },
  "id": "<uuidgen>",
  "name": "Alerta pago tardío",
  "type": "n8n-nodes-base.set",
  "typeVersion": 3.4,
  "position": [2160, 1440]
}
```

Mantener el formato del archivo: sangría de 2 espacios y arreglos expandidos, como los nodos vecinos.

**(c) Conexiones** (`:1000-1010` y bloque nuevo):

- `"Factura pagada".main[0]` pasa a tener dos destinos: el actual `¿Run de reactivación nueva?` y `{"node": "¿Pago tardío?", "type": "main", "index": 0}`.
- Nuevo `"¿Pago tardío?": {"main": [[{"node": "Alerta pago tardío", "type": "main", "index": 0}]]}`. Solo la rama verdadera, igual que «¿Dunning nuevo?».
- Nuevo `"Alerta pago tardío": {"main": [[{"node": "Enviar (zz-email)", "type": "main", "index": 0}]]}`.

**(d) `n8n/README.md`:**

- `:40` (fila de `b-cobranza.json`), agregar tras «solo si la suspensión fue del dunning.»: «Pago de un tenant cancelado o borrado → la factura queda pagada, no se reactiva nada, auditoría `dunning.paid_late` y aviso al admin (`alert:late_payment:<invoiceId>`), una sola vez por pago.»
- `:869-872` (supuesto 4, Dunning), agregar la misma regla en una frase.

### 1.5 Verificación

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mora-aviso-y-gracia 1 'bats /home/cesar/ai-worktrees/hefesto-bundle-cobro-mora-30-60/tests/estaticos/n8n.bats'
```
Esperado: `1..52` (51 + 1), todo `ok`, incluida la línea `ok … b: pago tardío (tenant cancelado o borrado) → …`.

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mora-aviso-y-gracia 1 'jq -e "[.nodes[].id] | length == (unique | length)" /home/cesar/ai-worktrees/hefesto-bundle-cobro-mora-30-60/n8n/workflows/b-cobranza.json'
```
Esperado: `true`.

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mora-aviso-y-gracia 1 'bats /home/cesar/ai-worktrees/hefesto-bundle-cobro-mora-30-60/tests/estaticos/dedicado-guardas.bats'
```
Esperado: todo `ok`.

El e2e (`tests/n8n/82_cobranza_b.bats`, test «b: pago tardío …») se escribe igual pero **no se corre aquí**: necesita docker. Local solo: los tres comandos de arriba (estático, `jq`, guardas).

Commit: `git commit --only -- n8n/workflows/b-cobranza.json tests/estaticos/n8n.bats tests/n8n/82_cobranza_b.bats n8n/README.md`.

## Tarea 2 — Gracia por omisión de 10 días

**Archivos:** `n8n/workflows/b-cobranza.json`, `n8n/README.md`, `tests/estaticos/n8n.bats`, `tests/n8n/82_cobranza_b.bats`.

### 2.1 Test estático (agregar al final de `tests/estaticos/n8n.bats`)

```bash
@test "b: la gracia por omisión es de 10 días; el recordatorio va a la mitad y la suspensión al final (proporcional a la gracia)" {
  local c
  c="$(jq -r '.nodes[] | select(.name == "Registrar factura vencida") | .parameters.query' "$WF/b-cobranza.json")"
  grep -qF "coalesce(nullif(current_setting('hefesto.dunning_dias_gracia', true), ''), '10')::int AS dias" <<<"$c"
  grep -qF "grace_until = coalesce(x.grace_until, now() + make_interval(days => cfg.dias))" <<<"$c"
  # el reparto no lleva días fijos: mitad de la gracia y fin de la gracia
  grep -qF "('dunning_reminder', now() + (g.grace_until - now()) / 2)," <<<"$c"
  grep -qF "('suspend_after_grace', g.grace_until)) AS a(action, run_at)" <<<"$c"
  ninguna grep -qF "5 días" <<<"$c"
  # documentación y pruebas al día
  grep -qF '| `dunning_dias_gracia` | `10` |' "$RAIZ/n8n/README.md"
  grep -qF 'gracia `dunning_dias_gracia` (10' "$RAIZ/n8n/README.md"
  [ -d "$RAIZ/docs" ] && [ -f "$RAIZ/README.md" ]
  ninguna grep -rqF "gracia de 5 días" "$RAIZ/n8n" "$RAIZ/tests/n8n" "$RAIZ/README.md" "$RAIZ/docs"
}
```

### 2.2 Test e2e (modificar el primer test de `tests/n8n/82_cobranza_b.bats`)

- Líneas 2-3 (comentario de cabecera): «gracia de 5 días (DECISIÓN 4-3)» pasa a «gracia de 10 días (DECISIÓN 4-3, revisada)».
- Línea 28 (título): pasa a
  `@test "b: vencida → past_due, gracia de 10 días, aviso 1; al vencer, recordatorio y suspensión; al pagar, reactivación" {`
  Este cambio de título lo pide el alcance («textos que digan 5 días») y va junto con el cambio de la aserción. No es un renombre para esquivar un fallo.
- Línea 33: `= 5 ]` pasa a `= 10 ]`.
- Insertar inmediatamente después de la línea 35 (la del `printf 'dunning_reminder\nsuspend_after_grace'`):

```bash
  # reparto proporcional: el recordatorio queda a mitad de la gracia (día 5 de 10)
  [ "$(sql "SELECT round(extract(epoch FROM a.run_at - now()) / 86400) FROM scheduled_actions a JOIN tenants t ON t.id = a.tenant_id WHERE t.client_id = '$CLIENT_ID' AND a.reason_ref = 'invoice:$inv' AND a.action = 'dunning_reminder'")" = 5 ]
```

El resto del test no cambia.

### 2.3 Rojo antes del cambio

- **Estático:** `not ok … b: la gracia por omisión es de 10 días …`, fallando en el primer `grep` (el SQL dice `'5'`).
- **E2E:** fallaría en la aserción de la línea 33 (`5` contra `10`). No se corre aquí (docker); el rojo se observa en el estático.

### 2.4 Cambio exacto

- `b-cobranza.json:144`, dos fragmentos de la consulta:
  - `-- [DECISIÓN 4-3: default = 5 días de gracia, coordinados con los 3 reintentos de cobro de Flow]` pasa a `-- [DECISIÓN 4-3, revisada: default = 10 días de gracia; recordatorio a la mitad (día 5) y suspensión al final (día 10)]`.
  - `''), '5')::int AS dias` pasa a `''), '10')::int AS dias`.
  - Nada más: la CTE `acc` ya reparte en proporción.
- `n8n/README.md:40`: `(5, DECISIÓN 4-3)` pasa a `(10 días por omisión, DECISIÓN 4-3 revisada)`.
- `n8n/README.md:550`: la fila pasa a ``| `dunning_dias_gracia` | `10` | Gracia de la cobranza en días (DECISIÓN 4-3, revisada). El aviso 2 va a la mitad de la gracia y la suspensión al final. |``
- `tests/n8n/82_cobranza_b.bats`: lo de 2.2.

### 2.5 Verificación

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mora-aviso-y-gracia 2 'bats /home/cesar/ai-worktrees/hefesto-bundle-cobro-mora-30-60/tests/estaticos/n8n.bats'
```
Esperado: `1..53`, todo `ok`.

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mora-aviso-y-gracia 2 '! grep -rn "gracia de 5 días" /home/cesar/ai-worktrees/hefesto-bundle-cobro-mora-30-60/n8n /home/cesar/ai-worktrees/hefesto-bundle-cobro-mora-30-60/tests/n8n/82_cobranza_b.bats'
```
Esperado: ninguna línea que hable de la gracia. Las de `50_cancelacion.bats` sobre 7 y 25 días no están en esas rutas ni son de este plan.

Commit: `git commit --only -- n8n/workflows/b-cobranza.json n8n/README.md tests/estaticos/n8n.bats tests/n8n/82_cobranza_b.bats`.

## Tarea final — Cierre sin carga

No toca archivos, salvo correcciones que salgan de aquí (cada una con su commit y su porqué).

1. El constructor termina con `git status --short` limpio salvo `.superpowers/`, un commit por tarea (`git log --oneline origin/main..HEAD`), **sin `git push` y sin suites**. No corre `make test`, `make test-n8n`, `red-team-fuzzer` ni `universal-pattern-detector`.
2. Luego el coordinador hace push, abre el PR a `develop` (o a la rama base que corresponda del repo; el worktree está al día con `origin/main`) y registra:
   ```
   bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh mora-aviso-y-gracia final 'gh pr checks <N> --watch --fail-fast -R buguenocesar92/hefesto-bundle'
   ```
   con todos los checks `pass`/`skipping` y `headRefOid` = HEAD local.
3. Lo que verifica el CI del PR (`ci.yml`): `make validar-packs`, `bats` de todo `tests/` salvo `tests/n8n`, `make test-js`, `make lint ESTRICTO=1` (shellcheck, yamllint, gitleaks). Los escáneres `red-team-fuzzer` y `universal-pattern-detector` no están en ese CI: pendiente anotado en «Fuera de alcance».
4. CHANGELOG: no existe en el repo. No se crea.

## Reglas para el constructor

- TDD: primero el test, verlo en rojo, luego el cambio mínimo, verlo en verde.
- Un commit local por tarea con `git commit --only -- <rutas>`. Mensaje en español que explique el porqué. Sin `Co-Authored-By` ni ninguna atribución a IA. Sin `git push`.
- No tocar `.githooks/`, `.env` (ni leerlo) ni la skill del arquitecto.
- `b-cobranza.json` debe seguir siendo JSON válido, con ids de nodo únicos (`uuidgen`) y el mismo formato que el resto del archivo. No reordenar ni reformatear nodos existentes.
- No renombrar ni debilitar tests existentes para que pasen. La única excepción autorizada es el título y la aserción «5 → 10» del primer test de `82_cobranza_b.bats` (Tarea 2).
- En el texto de la alerta y en el `INSERT INTO audit_log` nuevo no usar palabras que contengan `rut` ni `description`, ni un número pegado a `amount|precio|monto` (tests `n8n.bats:536` y `:552`).
- **Nada de carga en el Xeon: solo los comandos locales literales de este plan.** Sin docker, sin `make test`/`make test-n8n`, sin escáneres, sin `carga-segura`.
- No modificar `tests/n8n/harness.sh`, `helpers.bash` ni el stub: no hace falta.
- Si algo del plan no calza con lo que hay en disco, parar y reportar; no improvisar fuera del alcance.


## Regla de seguridad del constructor (1-dic noche, obligatoria; incidente de lectura de claves ajenas)

- **Prohibido** ejecutar `docker`, `docker compose`, `podman` o `nerdctl` directamente, e inspeccionar contenedores,
  procesos o servicios ajenos (`docker inspect`, `docker exec`, `docker ps`, `ps e`, `/proc/*/environ`, `systemctl show`).
- **Prohibido** leer el entorno, las variables o las credenciales de otros procesos, contenedores, usuarios o repos:
  `.env*`, `printenv` de terceros, cualquier variable `*_PASSWORD`, `*_TOKEN`, `*_KEY`, `*_SECRET`.
- **Prohibido** editar a mano `verificacion.txt` o cualquier archivo bajo `.superpowers/` o `~/.local/state/`.
  Ese registro solo lo escribe `verificar.sh`.
- **Motor de pruebas fijo:** solo los comandos de verificación literales de este plan, sin cambiar argumentos ni
  variables. No se definen `TEST_AISLADO_DB`, `TEST_AISLADO_IMAGEN`, `HEFESTO_REGISTRO` ni otra variable que elija
  contenedor, imagen o base, salvo las que el plan escribe literalmente. Si el script del plan usa docker por dentro,
  se llama tal cual; el constructor no replica ni depura esos pasos a mano.
- Si un comando del plan falla por algo que exigiría romper una de estas reglas (stack caído, contenedor que no
  existe, credencial que falta), **no se improvisa**: se escribe `.superpowers/minimax/mora-aviso-y-gracia/bloqueo.md` con el error literal y se para. Es la única excepción a la prohibición de escribir bajo `.superpowers/`.

## Fuera de alcance

Pendientes que quedan para quien tenga docker o para el CI (no se agregan al Xeon):
- Los e2e `tests/n8n/82_cobranza_b.bats` (primer test con gracia de 10 días y reparto a mitad; test nuevo de pago tardío) no los corre el CI del repo (`ci.yml` excluye `tests/n8n`). Hay que correrlos con `make test-n8n` en una máquina con docker antes de fusionar, o agregar un job de CI aparte (otro plan).
- `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` no están en el CI del repo.

Cancelación automática al día 30, retiro, volcado, día 120, la vuelta entre día 30 y 60, migraciones de `hefesto-registro`, cambios en `infra-contabo`, tenants ya en mora, y cualquier despliegue o acceso a un n8n o base en vivo.

Consecuencias de ese corte, que no se tocan aquí:
- El comentario «3–5 días de gracia» del esquema del registro queda como está.
- Los `grace_until` y las acciones ya programadas de tenants en mora no se recalculan.
- La alerta de «factura huérfana» que R puede generar por una factura vencida de un tenant ya cancelado sigue igual.

PLAN_LISTO
