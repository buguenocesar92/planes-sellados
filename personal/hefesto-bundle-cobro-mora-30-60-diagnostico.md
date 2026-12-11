# hefesto-bundle · carril `cobro-mora-30-60` · diagnóstico de solo lectura

Fecha: 2026-12-01. Worktree: `/home/cesar/ai-worktrees/hefesto-bundle-cobro-mora-30-60` (rama `feature/cobro-mora-30-60`, al día con `origin/main`, sin cambios locales).
No se editó nada, no se corrió ningún test ni docker, no se leyó ningún `.env`.
Rutas relativas a ese worktree salvo que se indique. Las líneas de los JSON apuntan a la línea del `"query"`/`"jsonOutput"` del nodo.

**Avisos previos**

- El repo **no tiene `CLAUDE.md` ni `AGENTS.md`** (`git ls-files` no los lista). Las reglas de trabajo salen de `n8n/README.md` y del global.
- El **esquema del registro no vive en este repo**: está en `hefesto-registro` (`/home/cesar/Dev/personal/hefesto-registro/migraciones/`). Ese checkout está hoy en la rama `bugfix/strix-hefesto-registro-2026-10-20`, no en `main`: lo que cito de ahí puede diferir de `main`.
- El calendario nuevo **no se puede implementar solo en este repo**: exige una migración en `hefesto-registro` (CHECK de acciones y de `kind`, trigger de `permanent_delete`) y una acción nueva en el host (`infra-contabo`, rol `tenants_host`) para el volcado. Ver §4, §9 y la propuesta de corte.

---

## 1. Flujo actual de mora, de punta a punta

### 1.1 Quién hace qué

| Paso | Workflow · nodo | Archivo:línea | Plazo y de dónde sale |
|---|---|---|---|
| Detectar factura vencida | R · `invoice/getOverdue` → «Facturas vencidas» → «Para b (vencida)» | `n8n/workflows/r-reconciliacion-flow.json:488`, `:561`, `:584` | Cron de R cada hora (README `n8n/README.md:39`). Lee `id, subscriptionId, amount, currency, status`; **no lee fecha de vencimiento**. |
| Abrir la cobranza | b-cobranza · «Registrar factura vencida» | `n8n/workflows/b-cobranza.json:144` | `subscriptions.status = 'past_due'`, `grace_until = coalesce(grace_until, now() + dunning_dias_gracia)`. El día 0 es **cuando R la ve**, no cuando venció en Flow. Parámetro `hefesto.dunning_dias_gracia`, por omisión `'5'` (constante en el SQL). Inserta `payments` `pending` con `flow_invoice_id`. |
| Acciones programadas de la cobranza | mismo nodo, CTE `acc` | `b-cobranza.json:144` | `dunning_reminder` en `now() + (grace_until - now()) / 2` (expresión) y `suspend_after_grace` en `grace_until`. `reason_ref = 'invoice:<invoiceId>'`. |
| Aviso 1 | «Aviso de cobro 1» | `b-cobranza.json:238` | Inmediato. Clave `dunning:<invoiceId>:1`. |
| Aviso 2 | 02 «Acciones delegadas» → b «Recordatorio» → «Aviso de cobro 2» | `02-planificador.json:558`, `:594`; `b-cobranza.json:291`, `:350` | A mitad de la gracia. 02 toma la acción con lease `run_at = now() + interval '10 minutes'` (constante). |
| Fin de gracia | 02 → b «Factura a revisar» → `invoice/get` → «¿Estado de la factura?» | `02-planificador.json:609`; `b-cobranza.json:365`, `:389`, `:439` | Estado 0 → suspende; 1 → va a «Factura pagada»; otro o error → **no suspende**, acción `cancelled` + alerta (`:564`, `:588`); Flow caído → se reintenta por la lease. |
| Suspender | b «Crear run de suspensión» | `b-cobranza.json:468` | Run `suspend:<client_id>:<invoiceId>`, `params.motivo = 'dunning'`, pasos `coolify.stop`, `chatwoot.suspend`, `tenant.mark_suspended`, `email.suspended`. `subscriptions.status = 'suspended'`. |
| Pago | R «Facturas en cobranza» → `invoice/get` → «¿Pagada?» → b «Factura pagada» | `r-reconciliacion-flow.json:622`, `:725`, `:751`; `b-cobranza.json:618` | Cada hora, sin fecha de corte. |
| Cancelar | d-cancelacion · «Crear run cancel» (**solo** por webhook `interno/cancelar`) | `d-cancelacion.json:316` | Run `cancel:<client_id>` (una en la vida). Pasos: `flow.subscription_cancel`, `coolify.stop`, `chatwoot.suspend`, `tenant.mark_cancelled`, `export.build`, `schedule.deletion`, `email.cancelled`. |
| Marcar cancelado | zz-ejecutor · nodo de transiciones `tenant.*` | `zz-ejecutor.json:575` | `status = 'suspended'` + `cancelled_at = now()`; `delete_scheduled_at = cancelled_at + interval '31 days'` (**constante SQL**). `subscriptions.status = 'cancelled'`. |
| Programar recordatorios y borrado | zz-ejecutor · `schedule.deletion` | `zz-ejecutor.json:2526` | `export_reminder_7d` (+7 días), `export_reminder_25d` (+25 días), `permanent_delete_warning` (`delete_scheduled_at - 24 hours`), `permanent_delete` (`delete_scheduled_at`). Todo constantes SQL. `reason_ref = 'cancel:<uuid de la run>'`. |
| Ejecutar lo programado | 02 · «Acciones vencidas» → switch «Acción» | `02-planificador.json:250`, `:272` | Cron cada minuto (`:12`). |
| Borrar | 02 · «Crear run de borrado» → zz-ejecutor | `02-planificador.json:382` | Ver §2. |
| Anonimizar | n-purga-registro | `n-purga-registro.json:241` | `deleted_at + anonimizar_tenant_dias` (por omisión 1, mínimo 1). Cron 03:15. |
| Prueba sin uso (camino paralelo) | zz-ejecutor · `schedule.trial_deletion` | `zz-ejecutor.json:3455` | `trial_ends_at + interval '31 days'`, aviso 24 h antes. |

### 1.2 Línea de tiempo «hoy»

Dos relojes distintos que **no están conectados entre sí**:

**Reloj de mora (día 0 = R detecta la factura vencida)**

| Día | Qué pasa |
|---|---|
| 0 | `past_due`, pago `pending`, aviso 1, se programan aviso 2 y suspensión. |
| 2,5 | Aviso 2 si sigue impaga. |
| 5 | Se consulta Flow; impaga → suspendida (detenida, datos intactos). |
| 5 → ∞ | **Nada más.** No existe cancelación automática por mora: el tenant queda `suspended` indefinidamente y R consulta la factura cada hora para siempre. |

**Reloj de cancelación (día 0 = `interno/cancelar` desde el portal)**

| Día | Qué pasa |
|---|---|
| 0 | `subscription/cancel` en Flow, detener, `cancelled_at`, exportación `entrega`, correo. |
| 7 y 25 | Recordatorio de descarga al cliente. |
| 30 | Aviso al admin (24 h antes). |
| 31 | Run `delete`: se borra todo, respaldos incluidos. |
| 32 | Anonimización del registro. |

Diferencia con el calendario decidido: no hay día 10 (es día 5), no hay paso de suspendido a cancelado, el borrado es a 31 días de la cancelación sin volcado previo, y no existen el día 60 (`retirar`) ni el día 120.

---

## 2. El borrado del día 31

- **Qué lo programa:** `schedule.deletion` (`zz-ejecutor.json:2526`), paso 6 de la run `cancel`, con la fecha que fijó `tenant.mark_cancelled` (`zz-ejecutor.json:575`). Para pruebas hibernadas, `schedule.trial_deletion` (`zz-ejecutor.json:3455`).
- **Qué lo ejecuta:** 02 «Acciones vencidas» (`02-planificador.json:250`) → «Dedicado: consulta» (`:286`) → «Crear run de borrado» (`:382`) → zz-ejecutor. La run solo nace si el tenant está `(cancelled_at IS NOT NULL AND status = 'suspended') OR status = 'hibernated'` y `delete_scheduled_at <= now()`. Si no, la acción queda `failed` y sale `alert:delete_skipped:<id>` (`:868`).
- **Qué borra** (13 pasos, `02-planificador.json:382`): `chatwoot.account_delete`, `coolify.service_delete`, `coolify.project_delete`, `dns.delete_web`, `dns.delete_erp`, `mail.key_delete`, **`backups.purge`** (`backups-purge <id>` en el host, `zz-ejecutor.json:3135`), **`host.tenant_remove`** (`tenant-host-remove <id>`: disco del tenant), `secrets.delete` (depósito), `tenant.mark_deleted`, `email.deleted`. `idp.realm_delete` y `bridge.webhooks_delete` nacen `skipped`.
- **Volcado previo:** no hay ninguno en la run de borrado. Lo único parecido es `export.build` del **día 0 de la cancelación** (`zz-ejecutor.json:2426`, `export-tenant <id> entrega`), pensado para que el cliente descargue. Además, el README dice que `export-link` hoy responde siempre `enlace_no_disponible` porque el host no tiene bucket ni credencial de exportación (`n8n/README.md:678`).
- **Reversible:** no. El correo lo dice («de forma permanente, respaldos incluidos», `zz-ejecutor.json:2335`) y `secrets.delete` elimina las claves. El único freno es el aviso de 24 h al admin con el SQL para cancelar la acción (`02-planificador.json:463`).
- **Copia manual:** `scripts/ciclo/eliminar.sh:38-40` repite la regla del día 31 fuera de n8n.

---

## 3. Qué pasa hoy cuando llega un pago

Todo pasa por «Factura pagada» (`b-cobranza.json:618`), llamada por R cada hora o por b al vencer la gracia.

| Tramo | Efecto real |
|---|---|
| En gracia (`past_due`, tenant activo) | Pago `paid`, se anulan las acciones `invoice:<id>`, suscripción `active` si no quedan otras facturas impagas. Sin run. |
| Suspendido por la cobranza | Lo anterior + run `reactivate:<client_id>:<invoiceId>`. Condición literal: `x.status = 'suspended' AND x.cancelled_at IS NULL AND x.motivo = 'dunning' AND otras.n = 0`. |
| Suspendido por el admin | Pago `paid` y suscripción `active`, pero **no se reactiva** (el motivo de la última run `suspend` no es `dunning`). |
| Cancelado (aún sin borrar) | Pago `paid` y fila `dunning.paid` en auditoría. La suscripción sigue `cancelled`, no hay run y **no hay aviso a nadie**. Plata cobrada sin efecto. |
| Borrado | Igual que cancelado: pago `paid`, sin aviso. |

**Qué se cobra.** Siempre la **factura vencida que emitió Flow**, por su monto (`amount` de `invoice/getOverdue`). n8n no genera cobros en la cobranza: b no llama a `payment/create`. El reintento del portal por `interno/reactivar` (`b-suspension.json:864`) solo exige `status = 'suspended'`: no mira pagos ni `cancelled_at`.

**Relación con Flow.**

- Llamadas de Flow que existen en los workflows: `invoice/getOverdue`, `invoice/get`, `subscription/get`, `subscription/cancel` (`zz-ejecutor.json:2373`, con `at_period_end: 0`), `subscription/changePlan`, `subscription/addCoupon`, `payment/create`, `payment/getStatus*`, `customer/*`.
- **No existe** ninguna llamada para anular una factura, ni `subscription/create`. El README lo declara como supuesto: «Nadie crea todavía la suscripción en Flow» (`n8n/README.md:862`).
- En el registro sí se puede cerrar la factura vieja: `payments` admite `pending → cancelled` (trigger `payments_freeze`, `hefesto-registro/migraciones/0009_congelar_dinero.sql:66-71`). Pero eso no impide que el cliente la pague en Flow después.

**¿Se puede «cobrar solo desde que vuelve» sin anular la factura en Flow?** Con lo que hay hoy, no de forma limpia:

1. La suscripción de Flow ya se canceló en el día 30 (paso 1 de la run `cancel`), así que volver exige **una suscripción nueva o un cobro único**, y ninguno de los dos caminos existe para este caso.
2. Si la factura vieja queda viva en Flow y el cliente la paga, hoy se marcaría `paid` en silencio. Para D21 hay que cerrarla localmente (`cancelled`) y además tratar un pago posterior de esa factura como excepción con aviso (01 ya tiene ese patrón: `alert:payment_paid_closed`, `n8n/README.md:230`).
3. El patrón más cercano ya escrito es el despertar de una prueba (`c-trial.json:521`): exige que «alguien vaya a cobrar» antes de reactivar y devuelve 402 `pago_requerido` si no.

---

## 4. Esquema (repo `hefesto-registro`, `migraciones/0001_esquema.sql`)

| Objeto | Línea | Valores permitidos |
|---|---|---|
| `tenants.status` | 207-218 | `pending, queued, provisioning, active, suspended, hibernated, deleting, deleted, failed`. **No hay `cancelled` ni `retired`**: cancelado = `suspended` + `cancelled_at`. |
| `tenants.suspended_at, hibernated_at, cancelled_at, delete_scheduled_at, deleted_at` | 233-239 | Comentario «cancelled_at + 31 días» en 236-238. |
| `subscriptions.status` | 363-365 | `trialing, active, past_due, suspended, cancelled, ended`. |
| `subscriptions.grace_until`, `cancel_requested_at`, `current_period_*` | 370-374 | Comentario «3–5 días de gracia». |
| Índice `subscriptions_one_live` | 380-381 | Una suscripción viva por tenant; una `cancelled` permite insertar otra. |
| `payments.status` · `flow_invoice_id` | 460-462 | `pending, paid, rejected, cancelled, refunded`; `flow_invoice_id` UNIQUE. |
| `provisioning_runs.kind` | 561-564 | `provision, suspend, reactivate, hibernate, wake, cancel, delete, export, plan_change, addon_activate, addon_deactivate, template_update, relocate, brand_update`. |
| Índice `provisioning_runs_one_active` | 583-584 | Una run viva por tenant. |
| `provisioning_steps.step` | 592 | Libre con forma `^[a-z_]+\.[a-z_]+$`: pasos nuevos no requieren migración. |
| `scheduled_actions.action` | 632-635 | `dunning_reminder, suspend_after_grace, trial_check, hibernate, export_reminder_7d, export_reminder_25d, permanent_delete_warning, permanent_delete, apply_pending_plan, rollout_batch`. |
| `scheduled_actions.status` · UNIQUE | 637, 642 | `scheduled, done, cancelled, failed`; UNIQUE `(tenant_id, action, reason_ref)`. |
| `tenant_resources.kind` | 283-288 | Incluye `export_archive` y `restic_repo`; no hay un tipo para el volcado de retiro. |

**¿Existe un `kind` para retirar, volcar o borrar el volcado?** No. Hay `delete` y un `export` que ningún workflow usa. Tampoco existe acción programada para «cancelar por mora», «retirar» ni «borrar volcado».

**Trigger que condiciona el diseño** — `scheduled_actions_delete_guard` (`0009_congelar_dinero.sql:113-161`), para todo rol que no sea `registry_admin`:

- Un `permanent_delete` solo se inserta con `reason_ref = 'cancel:<uuid de una run cancel del mismo tenant>'` o `'trial:<client_id>'` con el tenant hibernado, y con `run_at >= now() + 7 días`.
- No se puede reprogramar (`run_at`), reasignar ni revivir. Marcarla `done/cancelled/failed` sí.
- Consecuencia: n8n **no puede mover** los borrados ya programados al calendario nuevo; eso lo hace una migración o `registry_admin`.

Permisos por columna de `n8n_writer` sobre `tenants`: `0009_congelar_dinero.sql:168-178`. Una columna nueva (p. ej. fecha de retiro) necesita su `GRANT`.

---

## 5. Parámetros configurables

Se leen con `current_setting('hefesto.<clave>', true)` como GUC del rol `n8n_writer` (`n8n/README.md:526-535`). Los que tocan este carril:

| Clave | Por omisión | Dónde se lee |
|---|---|---|
| `dunning_dias_gracia` | `5` | `b-cobranza.json:144`; documentado en `n8n/README.md:550`. |
| `portal_url` | sin valor | `b-cobranza.json:144`, `:291` (enlace en los avisos). |
| `anonimizar_tenant_dias` | `1` (mínimo 1) | `n-purga-registro.json:241`; `n8n/README.md:568`. |
| `backoff_unidad` | `1 minute` | `zz-ejecutor.json:188`. |

**Todo lo demás es constante en el SQL**, no parámetro: 31 días (`zz-ejecutor.json:575` y `:3455`), 7 y 25 días y 24 h (`:2526`), mitad de la gracia (`b-cobranza.json:144`), lease de 10 min de 02 (`02-planificador.json:558`). El calendario nuevo necesita o bien constantes nuevas, o bien parámetros nuevos (suspensión, cancelación, retiro, borrado del volcado), que habría que documentar en la tabla del README y fijar en el harness (`tests/n8n/harness.sh:134-137`).

---

## 6. Pruebas existentes

**Cómo se corren** (`Makefile:22-31`):

- `make test`: `bats --recursive` de todo `tests/` menos `tests/n8n`, más `node --test`. **Sin docker.** Aquí viven las estáticas.
- `make test-n8n` → `tests/n8n/correr.sh`: levanta n8n 2.41.5, Postgres con las migraciones de `hefesto-registro`, el stub de APIs y un host con despachador mTLS, en red docker interna; destruye todo al salir. **Requiere docker** y `../hefesto-registro` o `HEFESTO_REGISTRO=<ruta>` (`tests/n8n/harness.sh:31`, `:82`). Filtro: `BATS_FILTRO=<regex>`.
- Desde este worktree `../hefesto-registro` no existe: hay que exportar `HEFESTO_REGISTRO`. Sin entorno, los e2e hacen `skip` (`tests/n8n/helpers.bash:7-10`), no fallan.

**Estáticas** (leen el JSON con `jq`/`grep`, sin levantar nada):

- `tests/estaticos/n8n.bats` (52 tests): disparadores por workflow (`:470`), claves de idempotencia como **fragmentos SQL literales** (`:499-534`, p. ej. `'suspend:' || x.client_id || ':' || x.inv`), ningún monto literal (`:536`), sin PII en auditoría (`:552`), lista cerrada de verbos del host (`:575-577`), grafo sin nodos huérfanos (`:604`), tipos de nodo permitidos (`:31-34`).
- `tests/estaticos/dedicado-guardas.bats`: usa `tests/lib/n8n-grafo.py` para probar que la guarda está antes de todo efecto; `:39` nombra los nodos «Crear run de borrado, Ejecutar borrado» de 02.
- `tests/estaticos/ruteo.bats:39-47`, `lease-y-eventos.bats`, `n8n-mantenimiento.bats:87-116`, `n8n-nodos.bats`.
- `tests/ciclo/eliminar.bats:42-49`: el día 31 del script manual.
- `tests/lib`: `comun.bash` (4 líneas, define `RAIZ`), `n8n-grafo.py` (`corte`, `corte-hasta`, `rama`), `n8n-nodos.bash`.

**E2E** (`tests/n8n/`): `82_cobranza_b.bats` (2 tests), `50_cancelacion.bats` (4), `97_borrado_02.bats` (1), `98_mantenimiento_n.bats` (2), `40_suspension.bats` (3), `83_trial_c.bats` (5), `95_dedicado_guardas.bats`, `95_transiciones_pago.bats`.

**Cómo simulan el tiempo:** nunca esperan. O bien `vencer_acciones <client_id> [filtro]` (`helpers.bash:274-277`, pone `run_at = now() - 1 s`) seguido de `tick` (`helpers.bash:121`, webhook firmado de 02); o bien mueven las fechas al pasado por SQL como superusuario (`50_cancelacion.bats:53-54`).

**Cómo simulan a Flow:** `tests/n8n/stub/stub.py`. Facturas: `POST /_control/flow/invoice {id, subscriptionId, amount, status, overdue}` con `status` 0 impaga, 1 pagada, **2 anulada** (`stub.py:69`, `:362-370`); suscripciones en `/_control/flow/subscription`; fallas con `/_control/fail`. El host se simula con `tests/n8n/stub/ops-dispatch` (`export-tenant` en `:346`, `backups-purge` en `:358`).

**Test e2e representativo** (`tests/n8n/82_cobranza_b.bats:66-85`, completo):

```bash
@test "b: Flow caído al vencer la gracia → no se suspende y la acción se reintenta; si ya se pagó, se anula sin suspender" {
  local inv=$((800000 + RANDOM))
  factura "$inv" 0
  reconciliar
  esperar_sql 60 "SELECT count(*) = 2 FROM scheduled_actions WHERE reason_ref = 'invoice:$inv' AND status = 'scheduled'"
  stub POST /_control/fail '{"service":"flow","method":"GET","path":"^/invoice/get$","count":1,"status":500}' >/dev/null
  vencer_acciones "$CLIENT_ID" "a.reason_ref = 'invoice:$inv' AND a.action = 'suspend_after_grace'"
  tick
  # la acción sigue programada (lease de 10 min) y el tenant activo: ante la duda, nunca se suspende
  esperar_sql 30 "SELECT run_at > now() + interval '5 minutes' FROM scheduled_actions WHERE reason_ref = 'invoice:$inv' AND action = 'suspend_after_grace' AND status = 'scheduled'"
  [ "$(sql "SELECT status FROM tenants WHERE client_id = '$CLIENT_ID'")" = active ]
  # mientras tanto el cliente pagó: al reintentar, Flow dice pagada → se anula todo, sin run de suspensión nueva
  factura "$inv" 1
  vencer_acciones "$CLIENT_ID" "a.reason_ref = 'invoice:$inv'"
  tick
  esperar_sql 60 "SELECT count(*) = 0 FROM scheduled_actions WHERE reason_ref = 'invoice:$inv' AND status = 'scheduled'"
  [ "$(sql "SELECT status FROM payments WHERE flow_invoice_id = $inv")" = paid ]
  [ "$(sql "SELECT count(*) FROM provisioning_runs WHERE idempotency_key = 'suspend:$CLIENT_ID:$inv'")" = 0 ]
  [ "$(sql "SELECT status FROM tenants WHERE client_id = '$CLIENT_ID'")" = active ]
}
```

Andamiaje que lo acompaña (`82_cobranza_b.bats:5-26`): `setup_file` con `alta_completa` y contexto en `$BATS_FILE_TMPDIR/ctx`; helpers locales `reconciliar`, `factura <id> <estado>`, `servicio`.

**Test estático representativo** (`tests/estaticos/lease-y-eventos.bats:69-83`, estilo a copiar: `consulta <wf> <nodo>` + `grep -qF` de fragmentos):

```bash
consulta() { jq -r --arg n "$2" '.nodes[] | select(.name == $n) | .parameters.query' "$1"; }
reemplazo() { jq -r --arg n "$2" '.nodes[] | select(.name == $n) | .parameters.options.queryReplacement' "$1"; }
ninguna() { if "$@" >/dev/null; then echo "coincidencia inesperada: $*" >&2; return 1; fi; }

@test "R: solo eventos de Flow en 'processing' y más viejos que hefesto.evento_procesando_max (30 min); vuelven a 'failed' y sueltan la clave" {
  local q
  q="$(consulta "$R" 'Eventos abandonados')"
  grep -qF "WHERE w.provider = 'flow' AND w.status = 'processing' AND w.received_at < now() - cfg.max" <<<"$q"
  grep -qF "current_setting('hefesto.evento_procesando_max', true), ''), '30 minutes')::interval" <<<"$q"
  ...
  [ "$(reemplazo "$R" 'Eventos abandonados')" = '={{ [ $execution.id ] }}' ]
}
```

Regla de la casa: nunca `! grep` a mitad de un test; se usa `ninguna grep …`.

---

## 7. Cómo se generan y validan los workflows

- **Se editan a mano** (o en una instancia y se exportan con `scripts/n8n-exportar.sh`, que normaliza con `scripts/lib/n8n-normalizar.jq`). No hay plantillas ni generador para `n8n/workflows/*.json`.
- Lo único generado son las copias de ruteo por servidor (`scripts/n8n-ruta-servidor.sh` + `n8n/plantillas/zz-ruta-metricas.json`), que no se versionan. `n8n/lib/normalizacion.js` es una librería con sus tests JS, no un generador.
- **Ids:** el del workflow es una cadena fija de 16 caracteres (`hfWfBCobranza001`) que los demás referencian por valor. Los ids de nodo tienen forma de UUID v5, pero **no hay en el repo ningún script que los derive** (búsqueda de `uuid5|NAMESPACE` sin resultados).
- **No hay golden de workflows.** `tests/golden/` es del render de compose y de `planes.sql`.
- **Qué valida un cambio:** las estáticas de §6 más estas reglas que un workflow o nodo nuevo rompe si no se atienden:
  - nombre de archivo = prefijo del `name`, ids únicos, `name` ≤ 128 (`tests/estaticos/n8n.bats:12-23`);
  - tipos de nodo de la lista corta, sin Code (`:25-35`); la lista `NODES_INCLUDE` vive en tres sitios (`n8n/README.md:734-759`);
  - todo webhook interno pasa por `zz-hmac` y firma su respuesta;
  - todo nodo HTTP con `followRedirects: false` (`tests/estaticos/sin-redirecciones.bats`);
  - un workflow que toque infraestructura debe clasificarse en la guarda del dedicado (`tests/estaticos/dedicado-guardas.bats:18-28`);
  - **verbos del host en lista cerrada** (`tests/estaticos/n8n.bats:577`): un verbo nuevo para el volcado obliga a tocar ese test, el stub `ops-dispatch`, el README y el host real;
  - `tests/n8n/00_nodos_incluidos.bats` cuenta 34 workflows activos (`n8n/README.md:758`): agregar un archivo cambia ese número;
  - en zz-ejecutor, un tipo de run nuevo debe decidirse en la guarda y el ruteo (`zz-ejecutor.json:188`, lista `'suspend','reactivate','hibernate','wake','brand_update'`).

---

## 8. Otros lugares que mencionan los plazos

**En este repo**

- `n8n/README.md`: 30, 31, 40, 41, 88, 134, 344-346, 516-518, 550, 823, 869-870, 873-875.
- `README.md:107` y `scripts/ciclo/eliminar.sh:7`, `:11`, `:38-40`, `:118`, `:130`; su test `tests/ciclo/eliminar.bats:3`, `:42-49`.
- `docs/runbook-servidor-dedicado.md:143`, `:156`, `:274`.
- Textos de correo:
  - `b-cobranza.json:238` y `:350` (avisos 1 y 2: «si no se regulariza, el sistema se suspende»);
  - `zz-ejecutor.json:2335`: `email.suspended` («se reactiva al regularizar»), `email.cancelled` («se borrarán… a los 31 días»), `email.deleted`, `email.hibernated` («31 días desde el fin de la prueba»);
  - `02-planificador.json:463` (aviso al admin «Borrado permanente en 24 h») y `:478` (recordatorio de exportación).
- Títulos y aserciones de tests: `tests/n8n/50_cancelacion.bats:2`, `:18`, `:22`, `:27`, `:44`, `:51`; `82_cobranza_b.bats:2`, `:28`, `:33`; `83_trial_c.bats:4`, `:52`; `95_dedicado_guardas.bats:2`, `:219`; `tests/estaticos/dedicado-guardas.bats:39`; `ruteo.bats:39`.

**Fuera de este repo**

- `hefesto-registro/migraciones/0001_esquema.sql:236-238`, `:372`, `:581-582`, `:625-628`; cabecera de `0009_congelar_dinero.sql:21-32`.
- Política de privacidad `diseno-06-datos` («hasta el día 31 desde la cancelación», citada en `n8n/README.md:823`) y `prompts-contabo/serie/diseno-04-n8n/`. No los encontré en disco.
- Portal (`hefesto-portal`): no lo revisé; consume `v_portal_tenants` y `v_portal_subscriptions` y es quien debería mostrar los plazos y ofrecer «volver».

---

## 9. Riesgos

1. **Tenants ya en mora al desplegar.**
   - `grace_until` existente no se recalcula (`coalesce(x.grace_until, …)`), y las acciones `suspend_after_grace` ya programadas vencen con 5 días.
   - Los suspendidos por mora de antes **no tienen ninguna acción de cancelación**: sin un relleno, nunca entran al día 30.
   - Los cancelados tienen `delete_scheduled_at` a 31 días y un `permanent_delete` que n8n no puede reprogramar (trigger de §4). Si se cambia el significado del borrado sin migrarlos, se borrarán a los 31 días sin volcado.
2. **Orden de despliegue entre repos.** Si el bundle llega antes que la migración del registro, los `INSERT` con acciones o `kind` nuevos violan el CHECK y la consulta entera falla (son CTE únicas: se cae también lo que ya funcionaba en ese nodo).
3. **La run `cancel:<client_id>` es una en la vida** (`d-cancelacion.json:316`), y `delete:<client_id>` también. Con D21 un tenant que vuelve y más tarde cae otra vez en mora o cancela recibiría «200 repetido» y **no se cancelaría nunca**. La clave tiene que llevar algo que distinga el ciclo, y el trigger exige que `permanent_delete` cuelgue de una run `cancel`.
4. **`tenant.mark_active` no deshace una cancelación** (`zz-ejecutor.json:575`): acepta `suspended`, pero no limpia `cancelled_at` ni `delete_scheduled_at`, ni anula `permanent_delete` (solo lo hace para `trial:<client_id>`), ni revive la suscripción. Hoy `interno/reactivar` sobre un cancelado lo dejaría activo **con el borrado todavía programado**; 02 lo frenaría con `delete_skipped`, pero el estado queda incoherente. Hay que cerrarlo en este carril.
5. **Pago tardío en silencio** (§3): un cancelado o borrado que paga la factura vieja no genera aviso. Con «después del día 60 queda para revisión manual» ese aviso es obligatorio.
6. **Día 0 mal medido.** La gracia cuenta desde que R ve la factura, no desde el vencimiento. Si R estuvo caído o Flow tarda en listar la vencida, todo el calendario se corre. Además `invoice/getOverdue` pide `limit: 100` sin paginar (`r-reconciliacion-flow.json:488`) y «Facturas en cobranza» tiene `LIMIT 50` sin `ORDER BY` (`:622`): con muchas facturas pendientes para siempre, algunas pueden no consultarse.
7. **Volcado como condición del borrado.** «Recién ahí se borran los recursos» exige que el paso de volcado verifique el resultado antes de `backups.purge` y `secrets.delete`. Si las claves del depósito se borran y el volcado depende de ellas, el volcado queda inservible. Es además dato personal de terceros fuera del nodo durante 60 días: cifrado, ubicación y borrado del día 120 deben quedar auditados (Ley 21.719) y la política de privacidad actual promete otra cosa (día 31).
8. **Una run viva por tenant.** Cancelación por mora, retiro y vuelta compiten por el mismo cupo; cada creación debe usar `ON CONFLICT DO NOTHING` y dejar la acción programada para reintentar, como hace b.
9. **Servidor dedicado.** Cancelación y borrado no se rutean nunca. La cancelación automática por mora de un dedicado tiene que terminar en «alerta y fin», y los tests de guarda deben cubrir las entradas nuevas.
10. **Tests que fijan literales.** Cualquier cambio de texto SQL en b, 02 o el ejecutor puede romper estáticas que buscan fragmentos exactos.
11. **Entorno e2e.** El checkout de `hefesto-registro` que usaría el harness está en una rama de bugfix; el carril necesita una rama propia del registro con la migración nueva, y correr docker por `carga-segura`.

---

## 10. Propuesta de corte en tareas

Orden pensado para que cada tarea deje el sistema coherente. E = e2e (`make test-n8n`, docker); S = estática (`make test`).

| # | Tarea | Test que la demuestra |
|---|---|---|
| 0 | **Decisiones previas de César** (ver «No pude determinar» 1-5). Sin ellas, las tareas 6-8 no se pueden sellar. | — |
| 1 | **Registro (repo `hefesto-registro`)**: migración con las acciones nuevas (cancelar por mora, retirar, borrar volcado), los `kind` de run nuevos, la columna o recurso del volcado con su `GRANT`, y el trigger de `permanent_delete` ajustado al origen y plazo nuevos. | Bats del registro (docker): acepta lo nuevo, rechaza lo de antes que deba rechazar. |
| 2 | **Pago tardío con aviso**: en «Factura pagada», tenant cancelado o borrado → auditoría y alerta al admin, sin reactivar. Cierra el riesgo 5 y es independiente del resto. | E nuevo en `82_cobranza_b.bats`; S: fragmento de la alerta. |
| 3 | **Día 10**: gracia por omisión 10 y avisos repartidos en 0-9; textos de los correos. | E: `82_cobranza_b.bats:33` espera 10; S: `'10'` en la consulta y README. |
| 4 | **Día 30, cancelación por mora**: b programa la acción al suspender; 02 la delega; nace la run `cancel` con motivo de mora y clave por ciclo (riesgo 3). Pago antes del día 30 anula la acción y reactiva. | E: suspender → vencer → cancelado; y suspender → pagar → activo sin cancelación pendiente. S: clave de idempotencia y guarda del dedicado. |
| 5 | **Calendario tras cancelar**: `tenant.mark_cancelled` y `schedule.deletion` pasan a «30 días para exportar, nada se borra»; recordatorios y correos re-fechados; el día 60 dispara `retirar` en vez de `delete`. | E: `50_cancelacion.bats` reescrito (plazos y «antes del día 60 no se borra nada»). S: sin `interval '31 days'` en el ejecutor. |
| 6 | **Run `retirar`**: paso de volcado cifrado fuera del nodo con verificación, y solo después los pasos de borrado; registra el volcado y programa su borrado al día 120. Verbo nuevo del host en stub, lista cerrada y README (el host real va en `infra-contabo`, fuera de este carril). | E: volcado falla → no se borra nada y se reintenta; volcado ok → borrado y acción del día 120. S: orden de pasos y verbo en la lista. |
| 7 | **Día 120**: borrado del volcado y constancia en auditoría. | E: vencer la acción → host recibe el borrado, recurso `deleted`. |
| 8 | **Vuelta entre día 30 y 60 (D21)**: entrada firmada del portal que exige cobro nuevo; al confirmarse, deshace la cancelación (fechas, acciones programadas, suscripción nueva), cierra la factura vieja como `cancelled` y reactiva. Después del día 60 → 409 y aviso para revisión manual. | E: volver en día 40 → activo, factura vieja `cancelled`, sin acciones de retiro; volver en día 61 → no reactiva. S: `tenant.mark_active` limpia la cancelación. |
| 9 | **Tenants en vuelo**: SQL de relleno para `registry_admin` (suspendidos sin acción de cancelación, cancelados con borrado a 31 días) y runbook de despliegue con el orden registro → host → bundle → relleno. | Bats del registro sobre datos sembrados con el calendario viejo; S: el runbook nombra los pasos. |
| 10 | **Documentación y script manual**: README de n8n, `README.md`, runbook del dedicado, `scripts/ciclo/eliminar.sh` y su test. | S: `tests/ciclo/eliminar.bats` y un test de README sin «día 31». |

---

## 11. No pude determinar

1. **Cómo se cobra al volver (D21)**: suscripción nueva en Flow (no existe `subscription/create` en ningún workflow y depende de `plans.flow_plan_id`) o cobro único del primer período. Es decisión de César.
2. **Si Flow permite anular una factura vencida** y con qué endpoint; y si `subscription/cancel` deja la factura vencida pagable. El README marca `invoice/get`, `invoice/getOverdue` y `subscription/*` como no verificados contra Flow real (`n8n/README.md:839-845`). El stub modela «2 = anulada» pero ningún workflow lo usa.
3. **Si `invoice/getOverdue` trae la fecha de vencimiento**, para medir el día 0 desde el vencimiento real y no desde la detección.
4. **Si el calendario aplica igual a la cancelación voluntaria** (día 0 = fecha de cancelación, 30 días y retiro) y a las **pruebas hibernadas** (hoy 31 días desde el fin de la prueba).
5. **Dónde va el volcado** («fuera del nodo»), con qué clave se cifra y quién puede restaurarlo. El host hoy no tiene bucket ni credencial de exportación (`n8n/README.md:678`).
6. **Qué hace exactamente `backups-purge` en el host real** y si borra también la exportación del día 0: en este repo solo está el stub. `scripts/ciclo/eliminar.sh:130` sugiere que el script manual sí la borra.
7. **Qué generó los ids de nodo con forma de UUID v5**: no hay generador en el repo. Para nodos nuevos basta un id único; no encontré ningún test que exija derivarlo.
8. **El estado de `main` de `hefesto-registro`**: leí un checkout en rama de bugfix. No comprobé si hay migraciones posteriores a la 0019 en otra rama o worktree.
9. **Cuántos tenants reales están hoy en mora, suspendidos o cancelados**: no consulté ninguna base en vivo (prohibido por el encargo). El tamaño del relleno de la tarea 9 depende de eso.
10. **El portal**: no revisé `hefesto-portal`; no sé qué plazos muestra ni si ya tiene una acción «volver».
11. **Si alguna otra sesión toca los mismos workflows**: no corrí `sesion estado`; solo confirmé que el worktree está limpio.

## Agregado 1-dic noche: `backups-purge` ya no borra (aviso de infra-contabo, IC-09)

`backups-purge <id>` registra una solicitud, levanta una alerta y responde `pending_approval`; la purga real la aprueba una persona con root y n8n no llega a ese comando. Se niega ante un id sin configuración local de tenant. Consecuencia para los días 60 (retiro) y 120 (borrado del volcado), en todo paso que use `backups-purge`: la run debe aceptar `pending_approval` como estado intermedio y esperar o reintentar, no tratarlo como error; el borrado del volcado deja de ser automático de punta a punta. Pendiente del plan `tenant-volcado-retiro`: nombres finales de los verbos, tiempos máximos y qué borra hoy `backups-purge`.

Contrato confirmado por infra-contabo (IC-09, anexo): la solicitud se identifica por el id del tenant; repetir `backups-purge <id>` con la solicitud pendiente devuelve el mismo `{"ok":true,"pending_approval":true,"id","requested_at"}` sin otra alerta. Resuelta, responde `{"ok":true,"pending_approval":false,"estado":"purgado"|"rechazado","id","resuelto_en"}` sin abrir nada nuevo, aunque ya no exista la configuración del tenant. n8n reintenta la misma llamada hasta `pending_approval=false` y ramifica por `estado`; `rechazado` solo se reabre con `hefesto-purga reabrir` (root). Errores: `solicitud_invalida` y los de siempre.

## Contrato final del volcado de retiro (infra-contabo feature/tenant-volcado-retiro, 7415aab, 1-dic noche)

- Verbos de ops-dispatch y tiempo máximo de cada llamada: `tenant-retire-dump <id>` 30 s, `tenant-retire-verify <id>` 45 s, `tenant-dump-delete <id>` 50 s. Todos con `timeout -k 5`; si se agotan, salida 124 y `tiempo_agotado`. Una línea JSON; 0 = bien, 1 = fallo operativo (con JSON), 2 = error de uso (sin JSON).
- **El volcado es asíncrono**, con tope de 6 h. La primera llamada lanza el trabajo `hefesto-retiro-<id>` y responde `{"ok":false,"error":"volcado_en_curso","accion":"iniciada"}`. Mientras corre, `volcado_en_curso`. Si falló, responde una sola vez `volcado_fallido` con `motivo` y la siguiente llamada reintenta. Verificado, responde siempre `{"ok":true,"ubicacion":"retiro/<id>/<fecha>","sha256","bytes","creado_en","manifiesto_sha256"}`, también después de `tenant-host-remove`.
- n8n repite el volcado hasta `ok:true`, llama a `verify` y solo entonces borra recursos. Errores sin reintento (alerta y revisión manual): `sin_clave_retiro`, `clave_retiro_invalida`, `sin_credencial_r2_retiro`, `tenant_sin_disco`, `prefijo_en_conflicto`.
- `verify` compara el tamaño y la huella del manifiesto y devuelve el tamaño de cada base y de cada volumen; rechaza volcados vacíos o truncados.
- `tenant-dump-delete` es idempotente, deja constancia y se niega «antes del día 59». **Por aclarar:** no está dicho desde cuándo se cuenta.
- `backups-purge` hoy borra `restic/<id>/` en R2 y en Hetzner, y además `exports/<id>`, que es la exportación del día 0. Tras IC-09 lo hace `hefesto-purga aprobar`, con aprobación humana. Ninguno toca `retiro/`. Consecuencia: en el día 60 la purga se pide solo después de un `verify` en `ok`.
- Prerrequisitos de César: token de R2, dos claves age para el llavero, `alta <id>` por tenant y la regla de ciclo de vida de `retiro/` a 75 días, que funciona como respaldo detrás del borrado del día 120.
- La política de privacidad promete hoy el borrado al día 31 y debe pasar al día 120. Es texto legal: el cambio lo aprueba César.

## Cambio de dev-78 tras la crítica del plan de retiro (1-dic noche)

- El host exige el volcado: `tenant-host-remove` sale 1 con `sin_volcado_retiro` si no hay volcado verificado, y `hefesto-purga aprobar` se niega salvo `--sin-volcado` explícito (deja registro). La run de borrado trata `sin_volcado_retiro` como error de orden: llama a `tenant-retire-dump`, espera el volcado verificado y reintenta, sin escalar. n8n nunca usa `--sin-volcado`.
- El volcado va al bucket R2 propio `hefesto-retiro` (no a un prefijo de hefesto-respaldos). La `ubicacion` sigue opaca (`retiro/<id>/<fecha>`): el contrato no cambia.
