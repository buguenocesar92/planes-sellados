# Workflows de n8n del ciclo de vida de los tenants (prompt 4)

Entidad: **KraftDo SpA** (Hefesto). Workflows **deterministas**: cero nodos de IA, cero llamadas a modelos y
cero Code nodes (la única lógica "de programa" son expresiones de n8n y SQL contra el registro). Diseño de
origen: `prompts-contabo/serie/diseno-04-n8n/` (`workflows.md`, `investigacion.md`); registro de tenants:
repo `hefesto-registro` (migraciones probadas).

## Licencia de n8n (Sustainable Use License) — uso interno

- n8n Community se usa **solo como herramienta interna de KraftDo** para operar Hefesto: orquestar altas,
  cobros, suspensiones, cancelaciones y borrados que diseña y mantiene César.
- **Ningún cliente tiene ni tendrá acceso al editor de n8n**, ni puede crear, editar o configurar workflows.
  No se ofrece n8n como servicio y **el bundle de un tenant no incluye n8n**.
- El portal (fase 4B) y el panel único (prompt 13) solo pueden llamar a los webhooks internos de esta carpeta con
  **campos fijos** (`plan_code`, `tenant_uuid`, …). Nunca un constructor de automatizaciones: eso sería "configurar
  sus propios workflows" y exigiría licencia Enterprise (consultar a license@n8n.io).
- Esto no es asesoría legal.

## Qué hay

| Archivo | Disparador | Qué hace |
|---|---|---|
| `00-flow-buzon.json` | Webhook **público** `POST /webhook/flow/<segmento>/confirmacion` y `/suscripcion` | Valida que el cuerpo sea solo `token` con forma esperada, guarda `sha256(token)` en `webhook_events` (`ON CONFLICT DO NOTHING`), responde 200 y llama a 01 sin esperar. |
| `01-flow-procesar.json` | Subworkflow (desde 00) | `payment/getStatus` **firmado** (Flow no firma sus notificaciones: la autenticidad la prueba Flow al reconocer el token), clave canónica `payment:<flowOrder>:status:<n>` (deduplicación por ID de evento), verifica monto y moneda contra `payments`, actualiza el pago y despacha el alta. Pago que no cuadra → `rejected` + alerta, nunca provisiona. |
| `a0-registro.json` | Webhook interno `POST /webhook/interno/registro` | HMAC + ventana + `X-Idempotency-Key`; valida plan, subdominio (mismo CHECK que el registro), correo y RUT (módulo 11 en SQL), reserva `client_id` (`c` + 7) y el tenant `pending`, y abre el checkout en Flow: con prueba (C2, `trial_days > 0`) `customer/create` + `customer/register`; sin prueba `payments` + `payment/create`. Reintentar con la misma clave devuelve el mismo tenant y la misma URL; si el intento anterior falló contra Flow, el reintento **vuelve a abrir el checkout** (ver «Idempotencia frente a Flow»). |
| `a1-registro-tarjeta.json` | Webhook interno `POST /webhook/interno/registro-tarjeta` | El portal avisa que el cliente volvió de Flow; n8n **verifica** con `customer/getRegisterStatus` (estado 1 y mismo `customerId`) antes de fijar `trial_ends_at` y despachar el alta. Flow caído → 502 y el evento queda `failed`: la misma clave lo reintenta. |
| `a2-cambiar-tarjeta.json` | Webhooks internos `POST /webhook/interno/cambiar-tarjeta` `{tenant_uuid}` y `POST /webhook/interno/confirmar-tarjeta` `{tenant_uuid, token}` | **Cambiar (o registrar) la tarjeta** de un tenant con suscripción viva: `customer/register` del `flow_customer_id` del registro → 201 `{tenant_uuid, checkout_url}` (misma clave → misma URL; en curso → 503). Sin cliente en Flow (un alta con prueba que terminó sin URL) lo crea con `externalId = client_id`: así **se recupera esa alta** (la vuelta del navegador sigue por a1, como siempre). La vuelta se verifica con `customer/getRegisterStatus` firmado (estado 1 **y** el mismo `customerId`; si no → 402) → `card_registered`, `audit_log` `subscription.card_registered` sin datos de la tarjeta, y si el tenant era un alta con prueba pendiente, `trial_ends_at` y despacho del alta. Alta sin prueba → 409 `alta_sin_prueba`. La clave queda atada a la acción y al cuerpo (huella sha256): la de otra acción o con otro cuerpo → 409 `clave_reutilizada` en las dos rutas, sin reclamarla ni pisar su payload; «Guardar URL de checkout» solo cierra la clave si sigue siendo de su intento (si no, 503 y el portal reintenta). El portal las usa desde la rama `feature/r2-alta` (acción «Cambiar tarjeta» y vuelta de Flow con `confirmar-tarjeta`). |
| `a-alta.json` | Subworkflow (desde 01 y a1) | Crea la run `provision:<client_id>` (una en la vida) con sus 24 pasos y la entrega al ejecutor. `secrets.create` y `mail.key` van **después** de `coolify.service` (el depósito real no devuelve valores: se cargan en Coolify en la misma ejecución). |
| `b-suspension.json` | Webhooks internos `interno/suspender` y `interno/reactivar` | Run `suspend` (detener, nunca borrar) o `reactivate` (iniciar, healthcheck, activo). Estado previo validado (409 si no corresponde). Tenant en un servidor `dedicated` → alerta a César y fin (ver «Guarda del servidor dedicado»). |
| `d-cancelacion.json` | Webhook interno `interno/cancelar` | Run `cancel`: `subscription/cancel` en Flow, detener, `tenant.mark_cancelled` con `delete_scheduled_at = cancelled_at + 31 días` [DECISIÓN C1], exportación (`ops-dispatch export-tenant`), programa recordatorios día 7 y 25, aviso al admin día 30 y borrado día 31. Tenant en un servidor `dedicated` → alerta a César y fin (ver «Guarda del servidor dedicado»). |
| `02-planificador.json` | Cron cada minuto + webhook interno `interno/planificador` (tick a pedido) | Retoma runs con la lease vencida cuyo primer paso pendiente ya cumplió su backoff; ejecuta `scheduled_actions` vencidas (recordatorios, aviso, y el día 31 crea la run `delete:<client_id>`). |
| `99-errores.json` | Error Trigger (workflow de errores de todos los de entrada) | `audit_log` (`workflow.error`, con paso y tenant si la ejecución tenía una run) + correo al admin por Resend. Devuelve a `failed` el paso que quedó `running`. El mensaje se redacta antes (nodo `ctx`, y otra vez en el SQL): valores de claves con nombre de secreto (`password`, `secret`, `token`, `apiKey`, `api_key`, `key`, `authorization`…, en JSON o `clave=valor`), `?s=`/`?apiKey=` en URLs, `Bearer`/`Basic` y los valores que cita Postgres (`Key (col)=(valor)`, `: "valor"`). |
| `zz-ejecutor.json` | Subworkflow | Ejecuta **cualquier** run paso a paso (contrato de abajo). Un `Switch` por nombre de paso; cada rama es check-then-create. Tenant en un servidor `dedicated` → alerta a César y fin (ver «Guarda del servidor dedicado»), salvo que se pueda rutear: entonces la run va a la copia del ejecutor de ese servidor (ver «Ruteo por servidor»). |
| `zz-secretos.json` | Subworkflow, **sin historial** | Los únicos pasos que tocan valores secretos. n8n **genera** cada valor (Crypto *generate*), lo carga en Coolify y lo deposita por stdin (`put`) en la misma ejecución: `secrets.create` (contraseñas de BD de WordPress y Odoo), `mail.key` (key SMTP de Resend por tenant), `chatwoot.user` (contraseña y token del usuario de integración), `bundle.bootstrap` (contraseñas del admin de WordPress y de Odoo y API key de Odoo: van al host por stdin y a Coolify y al depósito solo cuando el host aceptó esa entrada). `coolify.env` solo comprueba (por nombre) que Coolify tenga todo antes del despliegue. Devuelve solo nombres e ids. |
| `zz-flow.json` | Subworkflow, **sin historial** | Firma (`s` = HMAC-SHA256 de los parámetros ordenados, con la credencial `flow-firma`) y llama a Flow. Quita `payer` de la respuesta (minimización). |
| `zz-email.json` | Subworkflow | Correo idempotente: `outbound_emails.idempotency_key` + cabecera `Idempotency-Key` de Resend. |
| `zz-firmar-respuesta.json` | Subworkflow, **sin historial** | Firma cada respuesta de un webhook interno: `X-Hefesto-Respuesta: v1` y `X-Hefesto-Firma-Respuesta: sha256=HMAC(internal-webhook-hmac, "hefesto-respuesta-v1\n<status>\n<ruta>\n<X-Idempotency-Key>\n<X-Hefesto-Timestamp de la petición>\n<cuerpo crudo de la respuesta>")`. Ver «Respuestas firmadas». |
| `zz-hmac.json` | Subworkflow | Firma **v1** (`X-Hefesto-Firma: v1`, `X-Hefesto-Signature: sha256=HMAC(secreto, "v1\nPOST\n<ruta>\n<X-Idempotency-Key>\n<ts>\n<cuerpo crudo>")`; cada workflow le pasa su **propia** ruta fija) y v0 (`ts + "." + cuerpo`) **rechazada por defecto** (solo en una ventana de migración: `hmac_v1_obligatoria = false` y `hmac_v0_hasta` futura); ventana de 5 min, comparación por hash de ambos lados, nonce **encendido por defecto**. Ver «Firma de los webhooks internos (v1)». |
| `r-reconciliacion-flow.json` | Cron cada hora + `interno/reconciliar` | **R**, red de seguridad (Flow no reintenta): pagos `pending` de más de `reconciliar_pendiente`, de a 20 **rotando** por última consulta (`last_checked_at NULLS FIRST`, `FOR UPDATE SKIP LOCKED`; los viejos abandonados ya no tapan a uno nuevo) → `payment/getStatusByCommerceId` firmado → la consulta se anota (`last_checked_at = now()`, `check_count + 1` si Flow contestó) solo `WHERE status = 'pending'`: un pago que 01 cerró mientras tanto se salta sin error → si Flow lo sigue dando pendiente y tiene más de `reconciliar_expira` o ya suma `reconciliar_max_consultas` consultas, `cancelled` + `audit_log` `payment.expired`; si cambió, se inyecta en 01 con el cuerpo ya verificado (misma clave canónica); facturas vencidas (`invoice/getOverdue`) → b; facturas en cobranza que Flow ya da por pagadas → b; suscripciones vivas vs `subscription/get` → aviso diario (nunca corrige); informe diario de lo que el registro no resolvió (altas sin confirmar en 24 h, suscripciones sin Flow, pruebas vencidas, créditos sin aplicar); complementos pagados sin activar → h. Antes de todo, **eventos de Flow abandonados**: uno que lleva más de `evento_procesando_max` en `processing` (01 murió a mitad) vuelve a `failed` y suelta su clave (ver «Eventos de Flow abandonados en `processing`»). |
| `b-cobranza.json` | Subworkflow (R y 02) | **b, dunning**: factura vencida → `past_due`, gracia `dunning_dias_gracia` (10 días por omisión, DECISIÓN 4-3 revisada), aviso `dunning:<invoiceId>:1`, `scheduled_actions` `dunning_reminder` (mitad de la gracia, aviso 2) y `suspend_after_grace` (`invoice:<invoiceId>`). Al vencer vuelve a consultar `invoice/get`: impaga → run `suspend:<client_id>:<invoiceId>`; pagada → anula la cobranza; estado dudoso o error de Flow → **no suspende** y avisa; Flow caído → la acción se reintenta. Pago → run `reactivate:<client_id>:<invoiceId>` solo si la suspensión fue del dunning. Pago de un tenant cancelado o borrado → la factura queda pagada, no se reactiva nada, auditoría `dunning.paid_late` y aviso al admin (`alert:late_payment:<invoiceId>`), una sola vez por pago. Tenant en un servidor `dedicated` → alerta a César y fin (ver «Guarda del servidor dedicado»). |
| `c-trial.json` | Subworkflow (02, `trial_check`) + `interno/despertar` + cron diario / `interno/ultimo-login` | **c, prueba de 30 días** (C2): `tenant.activate` agenda `trial_check` en `trial_ends_at`. Al vencer: convertida → nada; con login dentro de la prueba → nada (queda en el informe de R); sin login ni conversión → run `hibernate:<client_id>:<trial_ends_at>` (detener servicio y Chatwoot, datos intactos, borrado a `trial_ends_at + 31 días` con aviso 24 h antes, correo). Despertar desde el portal → run `wake:<client_id>:<hibernated_at>` (anula el borrado), **solo si alguien va a cobrar**: un pago real de la suscripción, la suscripción ya `active` o tarjeta registrada con suscripción en Flow (cobro programado; si falla, sigue la cobranza de b). Si no → 402 `pago_requerido` sin escribir nada (la misma clave sirve cuando haya pago). Último login del admin (DECISIÓN 4-2) por el host (`odoo-info`, JSON-2): n8n nunca ve la API key de Odoo. Tenant en un servidor `dedicated` → alerta a César y fin (ver «Guarda del servidor dedicado»). |
| `d1-export-link.json` | `interno/export-link`, **sin historial** | d.5: URL de 15 min a la exportación de un tenant cancelado, firmada por el host (`export-link <id> <fecha>`, propósito `entrega` por defecto). Nunca se guarda ni va por correo; queda `audit_log` con la fecha. Tenant en un servidor `dedicated` → alerta a César y fin (ver «Guarda del servidor dedicado»). |
| `e-referidos.json` | Subworkflow (01, pago de suscripción > 0) | **e**: al primer pago real del referido (DECISIÓN 4-14) → `qualified`, `billing_credits` para ambos (UNIQUE `tenant, reason, source_ref`; el referidor solo si sigue siendo cliente) → `subscription/addCoupon` con `flow_cupon_referido` → `applied` → `rewarded` → correo a ambos. Sin suscripción en Flow o sin cupón: crédito `pending`, aviso al admin y ningún correo al cliente. |
| `f-plantilla.json` | Subworkflow (02 cada tick; `rollout_batch`) | **f**: César inserta `template_rollouts` (por SQL, VPN). Canary en el tenant interno (run `template_update:<client_id>:<versión>`: `coolify.update_compose`, `health.check`, `backup.verify`, `tenant.template_updated`) → `awaiting_approval` + correo; **solo** `approved_at` de César lo pasa a `rolling`; lotes de `batch_size` con `pause_minutes` entre lotes; un fallo → `paused` + aviso; al final `completed`. **Nunca** incluye tenants de un servidor `dedicated` (prompt 16: se actualizan en su propio ciclo con el cliente); un destino que pasó a un dedicado se marca `skipped`. |
| `g-cambio-plan.json` | `interno/cambiar-plan` + subworkflow (02, `apply_pending_plan`) | **g**: subir → run `plan_change:<client_id>:<plan>:<fecha>` ya; bajar → solo si cabe (usuarios de Odoo por `odoo-info`, disco por `cuotas`), `pending_plan_id` y aplicación a fin de periodo. Una subida aceptada (o una bajada nueva) anula en la misma transacción las bajadas programadas (`pending_plan_id = NULL`, `apply_pending_plan` → `cancelled`, `audit_log` `plan.pending_cancelled`). Al vencer, 02 → g revisa antes de aplicar: si el plan actual ya no es el que tenía al programarla (`plan_anterior` en el evento del portal) o el pendiente cambió → `cancelled` + `plan.pending_aborted`; si no, vuelve a medir el uso y, si ya no cabe → `cancelled` + `plan.pending_rejected` (con los motivos) + aviso al admin; host caído → la acción espera a la próxima vuelta de 02. Premium (`requires_dedicated`) → reubicación manual (409 + aviso). Con suscripción en Flow y plan sin `flow_plan_id` → 409. Pasos: `flow.change_plan`, `tenant.plan_updated`, `host.tenant` (no al bajar), `coolify.update_compose`, Chatwoot (crear/activar al subir, **detener** al bajar), `health.check`, correo. Tenant en un servidor `dedicated` → alerta a César y fin (ver «Guarda del servidor dedicado»). |
| `h-complementos.json` | `interno/complemento` + subworkflow (01 y R) | **h**: precio del registro (congelado en `tenant_addons.price`; precio 0 = no se vende) → `payment/create` → al pagarse, run `addon:<uuid>:activate`. Flow caído → complemento y pago anulados, clave `failed`, 502; la misma clave contrata de nuevo con ids nuevos. Dominio propio (Cloudflare for SaaS, DECISIÓN 3-8): `cf.custom_hostname`, `domain.verify` (paso fallido con backoff hasta ~72 h, `max_attempts` 80), `coolify.domain_add`, `addon.activate`. **Baja del dominio propio**: el mismo webhook con `{"accion":"cancelar","tenant_uuid","tenant_addon_uuid"}` → run `addon:<uuid>:deactivate` con `coolify.domain_remove` (host: `coolify dominio-quitar <id>`), `cf.custom_hostname_delete` (busca el hostname y lo borra por su id; 404 = ya no estaba) y `addon.deactivate` (`cancelled`), en ese orden: hasta el último paso el complemento sigue `active` y el dominio reservado (`tenant_addons_domain_unique`), así que un fallo del host o de Cloudflare no lo libera; la run reintenta con backoff y alerta al agotar (reanudar: «Reanudar una run detenida»). Respuestas: 202 `cancelando` (run nueva o ya creada), 200 `cancelled` + `repetido` (ya dado de baja), 404 `tenant_desconocido`/`complemento_desconocido`, 409 `estado_no_permite` (complemento no `active`, tenant no `active`/`suspended`; `estado` es el del complemento si es él el que no está `active`, si no el del tenant), 422 `baja_no_disponible` (solo `custom_domain`), 503 si el tenant tiene otra run viva. Almacenamiento extra: `host.tenant` con las unidades. WhatsApp extra: manual (DECISIÓN 4-13). Tenant en un servidor `dedicated` → alerta a César y fin (ver «Guarda del servidor dedicado»). |
| `i-cobros-unicos.json` | `interno/cobro-unico` + subworkflow (01) | **i**: abre el anticipo (`deposit_amount`) o el saldo (`total − anticipo`, cuando César marca entregado) de un `one_time_charges` de un tenant **o** de un prospecto; `commerce_order` `<dueño>-deposit|balance-<hex>`; la clave sigue «Idempotencia frente a Flow» y queda atada a la acción y al cuerpo (huella sha256 del cuerpo crudo): la misma clave con otro cobro, otra fase u otra acción → 409 `clave_reutilizada`, sin reclamar ni pisar la clave fallida de otra acción; 01 confirma → `deposit_paid` / `paid` + aviso a César (el trabajo no empieza solo). |
| `i1-estudio-cobro.json` | Webhook interno `POST /webhook/interno/estudio-cobro` | **i.1–i.2 del Estudio** (portal, spec §5.3): con el dueño (`tenant_uuid`, o el prospecto del portal) y los montos que fijó César, **crea o reutiliza el prospecto del registro** (uno por `portal_uuid`, con solo correo y nombre), el `one_time_charges` (`deposit_pending`) y el pago del anticipo (`<client_id\|order_ref>-deposit-<hex>`), y abre `payment/create` → 201 `{charge_uuid, prospect_uuid, order_ref, checkout_url}`. La clave sigue «Idempotencia frente a Flow». La confirmación del pago es la de siempre: 00 → 01 (`getStatus`) → i (`deposit_paid` + aviso). Contrato abajo, en «Contrato con el portal: Estudio». |
| `i2-estudio-reembolso.json` | Webhook interno `POST /webhook/interno/estudio-reembolso` | **Pendiente (Q5)**: firma por `zz-hmac` y responde **501** `no_implementado` sin tocar el registro ni Flow, hasta capturar en sandbox `refund/create` y su confirmación. Mientras, el reembolso se hace a mano en Flow. |
| `j-control-diario.json` | Cron cada 15 min (RAM) y diario + `interno/control` + subworkflow (k) | **j**, solo lee y alerta: `host-metrics` → `server_metrics`; ≥ `ram_alert_pct` aviso, ≥ `ram_bloqueo_pct` (85) `accepts_new_tenants = false`. Diario: `cuotas` del host (disco sobre `disco_alerta_pct`, sin montar, tenants sin disco, discos sin tenant), dos healthchecks fallidos seguidos, coherencia `tenant_resources` vs Coolify y Cloudflare, poda de métricas. Un informe por día. Los tenants de un servidor `dedicated` entran a la salud diaria pero no al cruce de discos del host compartido (su disco lo vigila su host; sus métricas de RAM, el Kuma del compartido por WireGuard: `docs/runbook-servidor-dedicado.md`; con el ruteo por servidor encendido, además su RAM por su despachador con la copia `zz-metricas@<servidor>`). |
| `k-ubicacion.json` | Subworkflow (paso `placement.choose`) | **k**: candidatos activos, rol `tenants`, con muestra de < 30 min (si no, pide una a j); RAM usada + **comprometida** (tenants ya asignados que la muestra no ve) + tope del plan ≤ 70 %; el de más RAM libre, empate menor id. Serializado con un candado de fila (`FOR UPDATE` sobre los servidores `tenants`, DECISIÓN 4-12; ya no un advisory lock, que cualquier rol del clúster podía retener para congelar las altas). Sin capacidad → tenant `queued`, run y paso `waiting` (sin gastar intentos), un aviso; 02 reintenta cada `cola_reintento`. |
| `l-reubicacion.json` | Webhook interno `POST /webhook/interno/reubicacion-limpieza` `{tenant_uuid}` | **l, `relocate_cleanup`** (prompt 16, servidor dedicado): tras el corte de un tenant a su servidor dedicado, borra del **compartido** solo lo que ya no usa: run `relocate` (`relocate_cleanup:<client_id>:<epoch del corte>`) con `coolify.service_delete`, `coolify.project_delete`, `host.tenant_remove` y `backups.purge`, `audit_log` por paso. **Nunca** `dns.delete_*` (los registros apuntan al dedicado), `mail.key_delete` (la key SMTP la usa el dedicado), `idp.realm_delete`, `chatwoot.account_delete` (la cuenta sigue en el Chatwoot compartido, 16-6) ni `secrets.delete`. Exige, en el registro y escrito por César (actor `admin`, por VPN): el corte (`tenants.server_id` en un servidor `dedicated` con `dedicated_tenant_id` = el tenant + `audit_log` `tenant.relocated`), 7 días desde el corte (si no, 409 `antes_de_7_dias`), `dedicated.restore_test_ok` del dedicado posterior al corte (si no, 409 `falta_prueba_restauracion`) y `relocate.cleanup_approved` (si no, 202 `awaiting_approval` y un aviso con el SQL exacto). **Límite conocido:** hoy `n8n_writer` podría insertar esas filas `admin` (la compuerta no resiste a un n8n comprometido) hasta la migración del registro con un rol `registry_admin` y un trigger que lo exija (runbook, «Pendiente»). Runbook: `docs/runbook-servidor-dedicado.md`. |
| `m-marca.json` | Webhook interno `POST /webhook/interno/marca` | **Marca (M51, spec del portal §5.3)**: el portal manda el kit firmado (claves de objeto bajo `brand/<client_id>/` y colores `#rrggbb`); n8n valida el cuerpo con lista cerrada, saca el `client_id` del **registro** por el tenant (nunca del cuerpo) y exige el prefijo con la regla del trigger C5, y en **una** consulta crea la run `brand_update` (`brand_update:<client_id>:<clave>`, un paso `brand.apply` de 8 intentos), sube `tenant_brand.version` y cierra la clave → 202 `{version, run_uuid, logo_pendiente}`. Clave con lease (como a0/h/i1/i). Tenant en un servidor `dedicated` → alerta a César y fin. El host no puede leer R2: **colores y nombre se aplican, logo y favicon quedan pendientes** (aviso al admin). Contrato abajo, en «Contrato con el portal: Marca». |
| `p-puente-buzon.json` | Webhook **público** `POST /webhook/<webhookId>/puente/<provider>/<tenant uuid>`, **sin historial** | **P**: WooCommerce (`X-WC-Webhook-Signature` = base64 HMAC del cuerpo crudo) o Chatwoot (`sha256=` HMAC de `ts.cuerpo`, ±5 min) con `secreto_tenant = HMAC(puente-hmac-master, "<provider>:<uuid>:v1")`, recalculado en cada petición y nunca guardado; tenant `active`. Todo lo que decide sale del **cuerpo firmado** (las cabeceras de tópico, recurso y entrega no van firmadas): deduplica por `<client_id>:<woo\|chatwoot>:<sha256 del cuerpo>` en `webhook_events` (`received` = cola del consumidor del prompt 10), payload solo `{entidad, id[, evento]}`; en WooCommerce la entidad se deduce de la forma del recurso (`order_key` → order, `discount_type` → coupon, `sku` → product, `username`+`role` → customer, `{id}` solo → `eliminado`) y el consumidor debe releer el recurso por id. Firma mala → 401 y un **contador** por tenant, proveedor y hora (`rejected:<client_id>:<provider>:<AAAAMMDDHH>`, `attempts`), nunca una fila por intento. |
| `n-ancla-auditoria.json` | Cron diario (04:15) + webhook interno `POST /webhook/interno/ancla-auditoria` | **Ancla externa de la auditoría** (registro 0008): lee `audit_log_anchor()` y manda la posición y el hash (`chain_seq`, `row_hash` en hex, fechas; **sin datos personales**) a César por `zz-email` (`to_kind = admin`, clave `audit_anchor:<día>:<seq>`) y, si `ancla_r2_url` está configurada, lo sube a R2 (bucket con Object Lock). Deja `audit.anchor_exported` en la auditoría. Correo o R2 fallido → `99-errores`. Ver «Mantenimiento del registro». |
| `n-purga-registro.json` | Cron diario (03:15) + webhook interno `POST /webhook/interno/purga-registro` | **Retención** (registro 0010): `purgar_webhook_events` (90 días), `purgar_prospecto` de los prospectos vencidos (`purge_after`) y `anonimizar_tenant` de los tenants `deleted` hace más de `anonimizar_tenant_dias`. Idempotente; en la auditoría solo conteos (`registry.retention_applied`). Ver «Retención del registro». |

## Guarda del servidor dedicado (b, c, d, d1, g, h, m, 02 y zz-ejecutor)

`ops_dispatch_url`, `escrow_url` (y con ellos el Coolify del host, que solo el host usa) y la zona de Cloudflare son **globales**: n8n solo sabe actuar sobre el
host compartido (no hay ruteo por servidor). Por eso un tenant que está en un servidor `dedicated`, o que tiene uno
activo registrado a su nombre (`servers.dedicated_tenant_id`, status distinto de `retired`), no recibe **ninguna**
acción automática de infraestructura: sin la guarda, una cancelación borraría sus DNS (que apuntan al dedicado), una
suspensión por impago detendría el servicio viejo del compartido sin tocar el dedicado y g recrearía el disco en el
compartido después de `relocate_cleanup`.

Cada punto de entrada lo detecta **antes de su primer efecto** con el mismo predicado
(`sd.role = 'dedicated' AND (sd.id = t.server_id OR (sd.dedicated_tenant_id = t.id AND sd.status <> 'retired'))`) y
hace «alerta a César y fin»:

- correo al admin (`zz-email`, plantilla `alert_dedicated`, clave `alert:dedicated:<ref>`, solo el `client_id`);
- una fila de `audit_log` `dedicated.guard_blocked` (`after_state` = workflow, acción y `ref`; una por `ref`, porque R y
  02 repiten la misma entrada cada hora o cada 10 min), sin datos personales;
- ningún efecto: ni run, ni Flow, ni Coolify, Cloudflare, Chatwoot o el despachador; en los webhooks del portal,
  **409 `{"error":"servidor_dedicado"}`**. Las acciones programadas que llegan por 02 (`suspend_after_grace`,
  `dunning_reminder`, `apply_pending_plan`, `trial_check`) quedan `cancelled` para que no vuelvan a vencer.

| Entrada | `ref` |
|---|---|
| b `interno/suspender` · `interno/reactivar` | `b:suspend:<X-Idempotency-Key>` · `b:reactivate:<clave>` |
| b-cobranza (R: vencida, pagada; 02: recordatorio, suspender) | `b:vencida:<invoiceId>` · `b:pagada:<invoiceId>` · `b:recordatorio:<acción>` · `b:suspender:<acción>` |
| d `interno/cancelar` | `d:cancel:<clave>` |
| g `interno/cambiar-plan` · 02 `apply_pending_plan` | `g:plan_change:<clave>` · `g:apply_pending_plan:<acción>` |
| h `interno/complemento` · pago confirmado (01 y R) | `h:addon:<clave>` · `h:addon_activate:<payment id>` (la baja, `accion: cancelar`: `h:addon:<clave>`) |
| c `interno/despertar` · 02 `trial_check` | `c:wake:<clave>` · `c:trial_check:<acción>` |
| d1 `interno/export-link` | `d1:export_link:<clave>` |
| m `interno/marca` | `m:marca:<clave>` (ni la versión de la marca sube ni se crea la run) |
| 02, run de borrado del día 31 | `02:delete:<acción>` |
| zz-ejecutor, al tomar cualquier run (creada antes del corte, retomada por 02, cola de k) | `zz-ejecutor:run:<run uuid>`: la run queda `cancelled` con `last_error = 'servidor_dedicado: …'` y sus pasos sin ejecutar |

La única excepción es la run `relocate` de **l** (limpia el compartido a propósito, con sus compuertas). El último login
diario de **c** (`odoo-info`) tampoco consulta el compartido por un dedicado. No necesitan guarda: **a** (alta nueva,
todavía sin servidor; k nunca elige un dedicado), **f** (excluye a los dedicados), **j** (solo lee), **k**, **e**, **i**,
**i1**, **a2** y **P** (no tocan infraestructura por tenant). `tests/estaticos/dedicado-guardas.bats` comprueba que
quitar la guarda es lo único que separa cada disparador de su primer efecto y obliga a clasificar cualquier workflow
nuevo que toque infraestructura; `tests/n8n/95_dedicado_guardas.bats`, de punta a punta, que no sale ninguna petición
por ese tenant. Para devolver un tenant al compartido (reversa del runbook) hay que mover `tenants.server_id` **y**
retirar el dedicado (`status = 'retired'`); mientras el dedicado siga activo y a su nombre, la guarda lo protege.

**La guarda de `zz-ejecutor` se evalúa en cada paso**, no solo al tomar la run: «Reclamar paso» repite el mismo predicado
y, si el tenant pasó a un dedicado a mitad de la run (corte), no renueva la lease y la suelta; 02 la retoma enseguida y la
guarda de la entrada la cancela (o, con ruteo, la manda a la copia del servidor). La copia de un servidor hace lo inverso:
deja de ejecutar en cuanto la run ya no se rutea a él.

La salida de esta guarda, para parte de las acciones, es el ruteo por servidor (abajo): **apagado por defecto**.

## Ruteo por servidor (prompt 16; apagado por defecto)

Con el ruteo encendido, la guarda deja de ser «alerta y fin» para un tenant dedicado y su run se ejecuta contra **su**
servidor: su despachador y su depósito, con **sus** credenciales (su Coolify lo usa su host, con el token que solo él
tiene: §6 opción a). Todo lo demás (Flow, Resend, el Chatwoot
compartido de 16-6, el registro) es global de verdad y no cambia.

**Cuándo se rutea.** Las tres condiciones a la vez, comprobadas en SQL en cada guarda (fragmento canónico:
`scripts/lib/ruta_servidor.py fragmento ruta`); si falta una, sigue la guarda de siempre:

1. Bandera `hefesto.ruteo_por_servidor = on` (`ALTER ROLE n8n_writer IN DATABASE hefesto_registry SET …`; apagar =
   `RESET`). Se lee del catálogo (`pg_db_role_setting`), no con `current_setting`: las sesiones del pool de n8n guardan los
   parámetros de cuando se conectaron, y **apagarla tiene que surtir efecto en la consulta siguiente** sin reiniciar n8n.
   `n8n_writer` no puede fijarse ese parámetro (PG 17 lo exige al superusuario), así que n8n no se enciende el ruteo solo.
2. El tenant ya está en su dedicado (`tenants.server_id` = el servidor, `dedicated_tenant_id` = el tenant, `status =
   'active'`): antes del corte, con un dedicado registrado pero el tenant todavía en el compartido, **no** se rutea.
3. Las dos URL del servidor en el registro con su forma (`servers.ops_dispatch_url` y `escrow_url` `https://host[:puerto]`;
   host en minúscula, sin credenciales, consulta ni fragmento). `servers.coolify_url` ya no se usa (§6 opción a: n8n no
   habla con ningún Coolify; la columna puede quedar vacía). Esas columnas las agrega la migración 0012 de `hefesto-registro`
   (`migraciones/0012_ruteo_por_servidor.sql`; la propuesta previa `docs/propuestas/registro-0012-ruteo-por-servidor.sql`
   quedó superada y el e2e usa la del registro). Hasta que César la aplique en producción: las consultas las leen con `to_jsonb(sd) ->> '…'`, así que antes de la migración dan NULL y el
   ruteo queda apagado sin romper nada. La migración deja las URL y el nombre de un dedicado **solo a `registry_admin`**
   (0005 cubría el rol y el tenant, no otras columnas: un n8n comprometido podría haber apuntado el ruteo a un host suyo).

**Qué se rutea.** Solo los tipos de run que usan exclusivamente el despachador y el depósito del servidor (y por él, su Coolify):
`suspend`, `reactivate`, `hibernate`, `wake` y `brand_update`. Por eso rutean **b** (suspender, reactivar y la cobranza),
**c** (despertar y fin de prueba), **m** (marca) y **zz-ejecutor**. Siguen con la guarda aunque el ruteo esté encendido:
**d** y el borrado del día 31 de **02** (la cancelación de un dedicado toca su VPS, sus DNS y su contrato: es manual), **d1**
(llama al host fuera de una run), **g** (mide el uso con `odoo-info` y `cuotas` fuera de una run), **h** (el dominio propio
crea un Custom Hostname con el origen del compartido) y el último login diario de **c**. En `zz-ejecutor`, una run de otro
tipo para un dedicado se cancela como antes; `relocate` (l) nunca se rutea.

**Credenciales por servidor (decisión).** En n8n la credencial de un nodo es fija (se elige por nombre en el JSON; no
admite expresiones). En vez de una CA común (un solo certificado de cliente aceptado por todos los despachadores, viajando
a un host que también administra el cliente), cada servidor tiene **sus propias credenciales**, con el nombre derivado del
servidor (ninguna de Coolify: el token de cada Coolify vive solo en su host):

| Nombre | Tipo | Contenido |
|---|---|---|
| `ops-dispatch-mtls@<servidor>` | SSL Certificates | CA del canal de **ese** despachador + certificado y llave de cliente `CN=n8n-ops` emitidos para él |
| `secret-escrow-mtls@<servidor>` | SSL Certificates | La misma CA, certificado y llave `CN=n8n-escrow` de ese servidor |

Y cada servidor tiene su **copia** del ejecutor: `scripts/n8n-ruta-servidor.sh <servidor> <dir>` genera desde
`n8n/workflows` `zz-ejecutor@<servidor>`, `zz-secretos@<servidor>` y `zz-metricas@<servidor>` (de
`n8n/plantillas/zz-ruta-metricas.json`), con las dos credenciales renombradas y las URL leídas del registro **solo** para
ese servidor (`servers.name = '<servidor>'`). El ejecutor compartido llama a la copia por un id derivado del nombre
(`hfWfXe` + 10 hex de `md5(nombre)`, igual en SQL y en el generador) y la copia vuelve a comprobar todo antes de tomar la
run: si no es de un tenant de **su** servidor con el ruteo encendido y un tipo ruteable, la cancela con la guarda. La copia
del ejecutor solo cuenta los recursos de Coolify del tenant marcados con su servidor (`tenant_resources.meta.server =
'<servidor>'`: los del compartido siguen registrados hasta `relocate_cleanup`), deja el destino DNS en NULL (ningún tipo
ruteable crea registros) y nunca vuelve a rutear. Ninguna credencial del compartido sale hacia un dedicado, ni al revés.
Las copias **no se versionan** (`scripts/n8n-exportar.sh` salta los ids `hfWfX…`): se regeneran en cada importación.

**j.** Además de la muestra del compartido, cada dedicado con ruteo se muestrea con su `zz-metricas@<servidor>`: llama a
`host-metrics` de su despachador y guarda la muestra **para ese servidor** (por id), y solo si el host se identifica con su
nombre: un host dedicado (que también administra el cliente) nunca escribe métricas de otro servidor ni cierra el
compartido. Aviso si pasa `servers.ram_alert_pct` o si el host dice ser otro.

**Si la copia no está importada** (o falla al llamarla): aviso al admin (`alert:ruteo:zz-ejecutor:ruta:<run uuid>`), la run
no se cancela y 02 la reintenta. Encender la bandera solo después de importar y publicar las copias.

**Encenderlo** (runbook §8, en este orden): migración 0012 aplicada; credenciales del servidor creadas en n8n; copias
generadas, importadas y publicadas (`scripts/n8n-ruta-servidor.sh <servidor> /tmp/ruta && FLOW_WEBHOOK_SEGMENTO=…
scripts/n8n-importar.sh <contenedor> --publicar /tmp/ruta`, y reiniciar); recursos de Coolify del dedicado registrados con
`meta.server` en el registro **y** en el host del dedicado (`hefesto-deriva registrar <id> <uuid>` y el estado de la acción
`coolify`, README de infra-contabo, «Coolify por el host»); URL del servidor escritas por `registry_admin`; y al final la
bandera.
`tests/estaticos/ruteo.bats` fija las reglas; `tests/n8n/97_ruteo_servidor.bats` lo prueba de punta a punta con un
segundo stub de Coolify (cuyo token solo tiene el segundo host) y un segundo despachador (con su propia CA) haciendo de
dedicado.

## Idempotencia frente a Flow (a0, a1, a2, h, i, i1)

La `X-Idempotency-Key` del portal (`webhook_events`, `provider = 'portal'`) se **cierra solo cuando Flow respondió bien**.
Antes quedaba `processed` antes de llamar a Flow: si Flow fallaba, el reintento del portal (SendN8nCommand reintenta un
5xx con la misma clave, 10/60/300 s) volvía «repetido» sin `checkout_url`.

- La clave nace `processing` con `payload.lease_until = now() + 5 min` y `payload.intento = <id de ejecución>`.
- Éxito: `Guardar URL de checkout` escribe la URL y `processed` en el mismo UPDATE, solo si nadie la escribió antes (gana
  el primero; un intento vencido que termina tarde no pisa la URL entregada).
- Fallo de Flow (5xx, red, respuesta sin URL) o del guardado: la clave queda `failed` (solo la del propio `intento`) y se
  responde 502.
- La **misma clave** reclama la clave si quedó sin URL y el intento anterior está `failed`, su lease venció (una ejecución
  que murió) o es una clave de antes de este cambio (`processed` sin URL). Si otra ejecución la tiene (lease vigente) o un
  envío simultáneo acaba de insertarla → **503** (`registro_en_curso`, `complemento_en_curso`…): el portal reintenta y
  recibe la URL. Nunca 409 (en a0, 409 es solo `subdominio_ocupado`: el portal vuelve al paso del subdominio).
- **a0 sin prueba**: el reintento adopta el pago `pending` de la suscripción y pregunta a Flow por **esa** orden
  (`payment/getStatusByCommerceId`, firmado) antes de crear otra: Flow no la conoce (4xx) → `payment/create` con el mismo
  `commerceOrder`; la conoce y no está pagada (la creó pero la respuesta se perdió: su token nunca salió de Flow, nadie
  puede pagarla) → la fila local pasa a `cancelled` y se abre una orden nueva; ya pagada (2) → no se cobra otra: 200
  `{checkout_url: null, estado: "pagado"}` y la confirmación sigue por 01/R. **a0 con prueba**: si la suscripción ya tiene
  `flow_customer_id` no repite `customer/create`; `customer/register` sí se repite (cada llamada da un token nuevo).
- **h**: el fallo anula el complemento y su pago (el dominio queda libre) y el reintento contrata con ids nuevos; un
  intento abandonado (lease vencida) se anula al validar, antes de contratar de nuevo.
- **i1**: igual que h: el fallo anula el cobro (`cancelled`) y su pago, la clave queda `failed` y el reintento abre un cobro
  nuevo (ids nuevos, **mismo** prospecto del registro); un intento abandonado se anula al validar. `Guardar URL de checkout`
  además exige que la clave siga siendo del mismo `intento`. El mismo pedido (`studio_request_uuid`) con **otra** clave
  devuelve el cobro que ya existe (el portal perdió la respuesta), nunca un segundo cobro.
- **i (`cobro-unico`, anticipo y saldo; lo usan `estudio-anticipo` y `estudio-saldo` del portal)**: mismo patrón. El cobro
  único (`one_time_charges`) es el registro de César y no se anula: lo que se anula es el **pago**. Un fallo de Flow
  (`payment/create` 5xx, red, respuesta sin URL) o del guardado anula el pago (`cancelled`), deja la clave `failed` y responde
  502; la misma clave reabre y abre un pago nuevo (el cobro sigue en `deposit_pending` / `balance_pending`, que la validación
  admite). `Guardar URL de checkout` exige además que la clave siga siendo del mismo `intento`, que nadie haya escrito URL y
  que el pago siga `pending`, y guarda el `commerce_order` realmente usado. Un envío concurrente con la misma clave, o con
  otra clave para el mismo cobro y fase, recibe **503** `cobro_en_curso`. Tres pasos: (1) `Abrir cobro` valida y reclama la
  **clave**; (2) `Reservar fase` toma el **candado de la fase** (una fila `provider = 'bundle'`, `fase:<charge_uuid>:<deposit|balance>`,
  con lease de 5 min: el `INSERT … ON CONFLICT DO UPDATE … WHERE` sobre el índice UNIQUE hace esperar a la segunda sesión y,
  confirmada la primera, la deja fuera; lo prueba un test de dos sesiones psql); (3) `Decidir pago`, con una instantánea
  nueva y la fase ya tomada, crea el pago, adopta el pendiente o devuelve el enlace que otra clave ya abrió. El candado se
  libera al cerrar (URL guardada, pago anulado, clave liberada, «pagado») o al vencer la lease. Un pago pendiente del cobro
  sin enlace (intento que murió, lease vencida, o clave de antes de este cambio: antes 409 `pago_pendiente_sin_enlace`)
  se adopta como en a0 con `payment/getStatusByCommerceId` firmado, **fail-closed**: solo un «no existe» explícito (404, o
  400 con `code` 105 como el stub: el código real de Flow **no está verificado**, ajustar al capturarlo) reutiliza el mismo
  `commerceOrder`; orden conocida y no pagada (status 1, 3 o 4) → se anula la fila local y se abre un pago nuevo; pagada
  (2) → no se cobra otra vez: 200 `{checkout_url: null, estado: "pagado"}` y la confirmación sigue por 01/R. **Cualquier
  otra cosa** (5xx, red, 401/403/429, cuerpo sin `status`, `status` desconocido) es un error: 502, clave `failed`, fase
  liberada, el pago pendiente se conserva y no se crea nada ni se marca pagado.
  Otra clave sobre un pago que ya tiene enlace devuelve ese enlace (200 `repetido`).
- Las notificaciones de Flow siguen sin creerse: todo pago se confirma con `getStatus` (00 → 01, R).

- **a0, igual que i/i1 (auditoría 2026-10-04):** «¿Qué hacer con la orden previa?» es fail-closed (solo 404, o 400 con
  código 105, cuenta como «no existe» y reusa la orden; cualquier otro error de Flow → 502 sin crear nada) y «Guardar URL
  de checkout» exige `payload->>'intento'` = esta ejecución: un intento cuya lease reclamó otro no guarda su URL ni responde 201.
- **01 cobrado sobre un pago cerrado:** si Flow confirma pagada (estado 2) una orden que en el registro ya estaba
  `cancelled` o `rejected`, no se toca el pago (auditoría `payment.transition_ignored`) y se avisa al admin
  (`alert:payment_paid_closed:<payment id>`): hay dinero cobrado sin nada provisionado; César decide reembolso o aplicarlo a mano.

## Eventos de Flow abandonados en `processing` (R)

01 marca el evento `processing` al empezar («Marcar procesando») y lo cierra (`processed` / `rejected` /
`ignored_duplicate`) en la **misma consulta** que aplica el pago («Aplicar pago»). Si 01 muere a mitad (Flow o el
registro caídos, n8n reiniciado), el evento se quedaba en `processing` para siempre y, si 01 alcanzó a ponerle la clave
canónica `payment:<flowOrder>:status:<n>`, esa clave tapaba a la conciliación de R y a toda notificación nueva de la
misma orden y estado (`ignored_duplicate`): el pago no se aplicaba nunca.

- **R, nodo «Eventos abandonados»**, antes de «Pagos pendientes»: eventos `provider = 'flow'` en `processing` con
  `received_at` más viejo que `evento_procesando_max` (30 min) → `failed`, `last_error` con el motivo, clave
  `<clave>:abandonado:<id>` y `audit_log` `webhook_event.abandoned`. De a 100, `FOR UPDATE SKIP LOCKED`.
- **Idempotencia intacta:** un evento que sigue en `processing` no aplicó el pago ni despachó nada (eso pasa en la
  consulta que lo cierra), así que liberar su clave no permite aplicar dos veces. El evento que la toma después (la
  conciliación de R, por `getStatusByCommerceId`) vuelve a pasar por «Clave canónica» y por las transiciones permitidas
  de «Aplicar pago». Un evento sin clave canónica todavía (01 murió antes de `getStatus`) solo queda `failed`: el token
  no se guarda en claro, así que no se puede repetir, y el pago lo recoge la consulta de pendientes de R igual que antes.
- Las claves del portal (`provider = 'portal'`, con su propia lease en `payload.lease_until`) y las colas del puente no
  se tocan.
- **Límite conocido:** el corte es por `received_at` (el esquema no guarda cuándo empezó el `processing`). 01 corre al
  recibir el evento y tarda segundos; una ejecución de 01 que siguiera viva pasada media hora y aplicara el pago
  después del barrido sería la única forma de que dos eventos crucen «Aplicar pago» para la misma orden y estado
  (el segundo entra como repetición del estado actual, `p.status = nuevo.estado`). No se cubre con más código: con
  30 min de margen frente a los segundos que tarda 01 es improbable, y bajar `evento_procesando_max` lo haría más probable.

Pruebas: `tests/estaticos/lease-y-eventos.bats` (sin docker) y `tests/n8n/31_lease_y_eventos.bats`.

## Firma de los webhooks internos (v1)

**Por qué.** La v0 firmaba solo `ts + "." + cuerpo crudo`: un cuerpo firmado capturado —`{"tenant_uuid":X}` de
`interno/cambiar-tarjeta` o `interno/export-link`— se podía reenviar dentro de los 300 s de la ventana a `interno/cancelar`
(o a `interno/suspender`) con otra `X-Idempotency-Key`, y verificaba. La v1 mete el método, la ruta y la clave dentro de
la firma (mismo formato que `App\Services\N8n\Signer` del portal):

```
X-Hefesto-Firma: v1
X-Hefesto-Signature: sha256=<hex HMAC-SHA256(secreto, "v1\nPOST\n<ruta>\n<X-Idempotency-Key>\n<X-Hefesto-Timestamp>\n<cuerpo crudo>")>
```

- `<ruta>` es el path **sin host**, p. ej. `/webhook/interno/cancelar`. Cada workflow la escribe fija en su nodo «Entrada»
  (nunca sale del request); el portal firma `parse_url(N8N_INTERNAL_URL + acción, PATH)`. **`N8N_INTERNAL_URL` debe terminar
  en `/webhook`** (sin otro prefijo de ruta delante, p. ej. ningún proxy que monte n8n bajo `/n8n/`), o la ruta firmada no
  calza y todo da 401.
- Cabecera ausente → v0; cualquier otro valor → 401. Una firma v1 nunca se compara como v0 (no hay degradación).
- El cuerpo que usan los workflows es `JSON.parse(cuerpo crudo)`, el mismo texto firmado; un `Content-Type` distinto de
  `application/json` o un cuerpo que no es un objeto JSON → **400** antes de verificar la firma (el `Content-Type` no va firmado
  y n8n parsearía el cuerpo de otra forma).
- `j-control-diario` (`interno/control`, solo lo llama César o las pruebas) sigue las mismas reglas que el resto: pasa su ruta a
  `zz-hmac`, parsea `raw_body`, responde 400 a lo que no es JSON y firma sus respuestas. No hay excepciones: el test estático
  revisa todos los webhooks internos y falla si alguno no es v1.

**Seguro por defecto (revisión 2026-10-05, hallazgo 5).** Antes, sin configuración, n8n aceptaba v0 y el nonce venía
apagado: una petición v0 capturada se reenviaba en < 5 min a otra ruta o con otra `X-Idempotency-Key` y creaba una
segunda orden de pago. Ahora, sin ningún GUC definido:

- **v0 se rechaza** (401). Solo pasa con `hefesto.hmac_v1_obligatoria = 'false'` **y** `hefesto.hmac_v0_hasta` con una
  fecha **futura** (ISO 8601, p. ej. `2026-11-05T00:00:00Z`). Sin fecha, vencida o ilegible → rechazada (fail-closed).
- **El nonce está encendido**: la misma firma válida se acepta una sola vez en su ventana. Solo `hefesto.hmac_nonce = 'false'`
  lo apaga. El portal firma cada intento con su propia hora, así que sus reintentos no chocan con el nonce.

El portal (`hefesto-portal`, `Signer` v1 y `N8nClient` con `X-Hefesto-Firma`) ya firma v1: desplegar este bundle no
requiere nada más. Antes de desplegarlo, confirmar que nada más firma v0 (solo el portal llama a `interno/*`, más los
ticks manuales de César, que deben firmarse v1).

**Migrar un emisor que todavía firma v0** (ventana con fecha límite; por VPN, como admin del registro):

1. Abrir la ventana con una fecha cercana y concreta, nunca indefinida:

   ```sql
   ALTER ROLE n8n_writer IN DATABASE hefesto_registry SET hefesto.hmac_v1_obligatoria = 'false';
   ALTER ROLE n8n_writer IN DATABASE hefesto_registry SET hefesto.hmac_v0_hasta = '2026-11-05T00:00:00Z';
   -- un GUC de rol se lee al abrir la sesión: cerrar las conexiones de n8n (las reabre solo), o reiniciar n8n
   SELECT pg_terminate_backend(pid) FROM pg_stat_activity WHERE usename = 'n8n_writer' AND state = 'idle';
   ```

2. Cambiar el emisor a v1: `X-Hefesto-Firma: v1` y la canónica `v1\nPOST\n<ruta>\n<X-Idempotency-Key>\n<ts>\n<cuerpo crudo>`
   (ver arriba; `App\Services\N8n\Signer` del portal es la referencia). Comprobar en n8n que sus ejecuciones responden
   2xx/4xx de negocio y no 401.
3. Cerrar la ventana sin esperar a la fecha (vuelve al default seguro) y el mismo cierre de conexiones:

   ```sql
   ALTER ROLE n8n_writer IN DATABASE hefesto_registry RESET hefesto.hmac_v1_obligatoria;
   ALTER ROLE n8n_writer IN DATABASE hefesto_registry RESET hefesto.hmac_v0_hasta;
   ```

   Si se olvida, la ventana se cierra sola en `hmac_v0_hasta`. Una instalación que ya tenía
   `hmac_v1_obligatoria = 'true'` sigue igual (ese valor rechaza v0 con o sin fecha).

Las filas del nonce (`provider = 'internal'`, `event_type = 'internal.hmac_nonce'`) no se borran solas (`n8n_writer` no
tiene `DELETE` en `webhook_events`); una vencida se reutiliza y el admin puede purgarlas. Apagar el nonce
(`hmac_nonce = 'false'`) solo tiene sentido para depurar: con él encendido, un reenvío idéntico dentro de la ventana ni
siquiera llega al workflow.

## Auditoría de seguridad 2026-10-04 (decisiones y residuales)

- **Historial de ejecuciones (hallazgo 8).** `zz-email` y los webhooks que recibe del portal (a0, a1, a2, d, d1, g, h, i, i1,
  i2, m) tienen `saveDataSuccessExecution = none`: el correo del cliente, el cuerpo y las cabeceras firmadas ya no quedan 14
  días en la base de n8n por cada ejecución exitosa. Las **fallidas** se siguen guardando (hacen falta para diagnosticar; las
  poda `EXECUTIONS_DATA_MAX_AGE`), y por el hallazgo 8 de abajo el disparador se escribe igual hasta la siguiente poda.
  Los workflows de cron o internos (01, 02, R, b, c, j, l, zz-ejecutor) conservan su historial: no reciben datos del portal
  y sin él no se puede depurar una run.
- **Autorreferido (hallazgo 9, decisión de negocio).** El crédito solo nace al primer pago real del referido (DECISIÓN
  4-14). a0 rechaza el referido con el mismo correo salvo `+alias` (y puntos en gmail) o el mismo RUT; e vuelve a mirar al
  calificar, con los datos de ese momento: mismo RUT, mismo correo salvo alias, o **mismo dominio de correo y mismo teléfono**
  → `rejected` sin crédito (`audit_log` `referral.rejected`). **Residual:** otra persona real, otro correo sin RUT y otra
  tarjeta no se distinguen; Flow no expone un identificador de la tarjeta y `zz-flow` quita `payer` por minimización, así que
  comparar el cliente o el RUT de Flow no es posible hoy. Lo acota el costo (un mes por un pago real) y lo revisa César en el
  informe diario de créditos.
- **Volumen de tokens desconocidos en el buzón 00.** Cada token con forma válida cuesta un `getStatus` a Flow; 01 cuenta los
  rechazados del último minuto y sobre `flow_tokens_desconocidos_umbral` avisa al admin (`alert:flow_tokens_desconocidos:<hora>`,
  uno por hora). No corta nada: el rate limit va en el proxy.
- **02 y `permanent_delete`.** La acción queda `done` solo en la consulta que crea (o encuentra) la run de borrado; si el
  tenant ya no se puede borrar queda `failed` con aviso (`alert:delete_skipped:<id>`); en un dedicado queda `failed` tras la
  alerta de la guarda.
- **Redirecciones.** HTTP Request ≥ 4 sigue redirecciones por defecto con cualquier método: todo nodo HTTP Request fija
  `options.redirect.redirect.followRedirects = false` (`tests/estaticos/sin-redirecciones.bats`).

## Respuestas firmadas (n8n → portal)

El portal crea membresías y guarda URLs de checkout a partir del **cuerpo de la respuesta** de n8n: sin firma, quien se
pusiera en medio (o un proxy mal configurado) podría cambiarlo. Toda respuesta de un webhook interno (incluido `j`, que ya firma: ver arriba) pasa por «`<respuesta> (cuerpo)`» → `zz-firmar-respuesta` → la respuesta, que devuelve **el mismo texto**
que se firmó (`respondWith: text`, `Content-Type: application/json; charset=utf-8`; n8n no lo vuelve a serializar):

```
X-Hefesto-Respuesta: v1
X-Hefesto-Firma-Respuesta: sha256=<hex HMAC-SHA256(secreto,
  "hefesto-respuesta-v1\n<status HTTP>\n<ruta>\n<X-Idempotency-Key>\n<X-Hefesto-Timestamp de la petición>\n<cuerpo crudo>")>
```

`<ruta>` es la misma de la firma v1 de la petición (`/webhook/interno/<acción>`, fija en cada workflow) y
`<X-Hefesto-Timestamp>` el que mandó el portal en ESA petición: una respuesta firmada capturada no sirve para otra ruta ni
para otra petición con la misma clave. El secreto es el mismo de `zz-hmac` (credencial `internal-webhook-hmac`), con
separación de dominio por el prefijo `hefesto-respuesta-v1` (una canónica de petición empieza por `v1\nPOST\n`): una firma
de petición nunca verifica como firma de respuesta ni al revés. Las respuestas de error (400, 401, 5xx) también
van firmadas; el portal debe verificar sobre los bytes recibidos antes de parsear y, con la verificación encendida, tratar
una respuesta sin firma o con firma mala como un error de red (reintento), nunca como datos. Orden de despliegue: este
bundle primero (el portal ignora las cabeceras mientras su flag esté apagado), después encender la verificación en el portal.

## Contrato con el portal: Estudio (spec del portal §5.3, `hefesto-portal` rama `feature/r3-estudio`)

Acciones de `config/n8n.php` del portal y a qué webhook van:

| Acción del portal | Webhook | Cuerpo | Respuestas |
|---|---|---|---|
| `estudio-cobro` | `interno/estudio-cobro` (i1) | `{owner: {tenant_uuid} \| {prospect: {portal_uuid, contact_email, display_name}}, kind ∈ {studio_project, customization_package}, description (1–200), total_amount, deposit_amount, currency: "CLP", studio_request_uuid}` | **201** `{charge_uuid, prospect_uuid, order_ref, checkout_url}` (tenant: `prospect_uuid`/`order_ref` null) · **200** lo mismo + `repetido` (misma clave, o el mismo pedido con otra clave) · 401 · 404 `tenant_desconocido` · 409 `estado_no_permite` (tenant borrándose o borrado) · 422 `dueno_invalido`, `prospecto_invalido`, `pedido_invalido`, `tipo_invalido`, `descripcion_invalida`, `moneda_invalida`, `monto_invalido`, `anticipo_invalido`, `clave_reutilizada` · 502 `flow_no_disponible` · 503 `cobro_en_curso` |
| `estudio-anticipo` | `interno/cobro-unico` (i) | `{charge_uuid, fase: "anticipo"}` | reabre el pago con los montos **del registro** |
| `estudio-saldo` | `interno/cobro-unico` (i) | `{charge_uuid, fase: "saldo"}` | `total − anticipo` del registro; no necesita un workflow propio |
| (`estudio-reembolso`, aún no está en el portal) | `interno/estudio-reembolso` (i2) | `{charge_uuid, reason_code}` | **501** hasta Q5 (el job del portal trata un 5xx como reintentable: 3 intentos y `failed`) |

- **De dónde sale el monto.** El spec (§5.3, §6) fija que `total_amount`/`deposit_amount` los pone César (catálogo
  `studio_catalog` o su cotización en el panel) y viajan en el cuerpo **firmado** por el portal: el cliente no participa en
  ese cuerpo. i1 solo acepta ese origen (firma HMAC + ventana), enteros positivos, `CLP` y un anticipo **exactamente** igual
  a `round(total / 2)` (`GestionarPedido::anticipo`); cualquier otro → 422. Desde que existe la fila, la verdad es
  `one_time_charges`: 01 compara lo que cobra Flow contra el pago, e i reabre y cobra el saldo con esos montos.
- **Prospecto del registro.** El esquema no tiene columna para el `portal_uuid`: la correspondencia `portal_uuid → prospects.uuid`
  queda en el `payload` del evento de la clave (`webhook_events`, solo ids, nunca el correo). Otro pedido del mismo
  prospecto del portal reutiliza esa fila (y deja al día correo y nombre); si se purgó, se crea otra. Dos `estudio-cobro`
  **simultáneos** del mismo prospecto nuevo con claves distintas podrían crear dos filas: el portal no lo permite (índice
  único de comandos vivos por acción y prospecto).
- **`ContratoConN8nTest` del portal** (pest, lee estos JSON de solo lectura): para cada acción comprobada exige (1) un webhook
  con esa ruta; (2) que el workflow contenga `x-hefesto-timestamp`, `x-hefesto-signature`, `x-idempotency-key` y
  `hfWfZzHmac000001`; (3) que los campos que lee de `$('Entrada').first().json.body.<campo>` sean **exactamente** las claves
  del cuerpo del portal (i1 lee `owner, kind, description, total_amount, deposit_amount, currency, studio_request_uuid`;
  `make test` lo repite con la misma regex); (4) que todo `responseCode` esté entre 200 y 599. Hoy el test marca
  `estudio-cobro` como «sin workflow todavía» y comprueba que **no** exista: con i1 ese caso falla a propósito. En el portal hay
  que pasar `estudio-cobro` de `ACCIONES_SIN_WORKFLOW_TODAVIA` a `ACCIONES_DEL_PORTAL` y agregar su caso a `cuerpoDelPortal()`
  (un pedido `quoted` con `quote_total`/`deposit_amount` y `SolicitarAnticipo`), igual que los de `estudio-anticipo`.

## Contrato con el portal: Marca (spec del portal §5.3 y §7, M51; `hefesto-portal` rama `feature/r4-marca`)

Acción `marca` de `config/n8n.php` → `interno/marca` (m). El portal la manda desde `AplicarMarca` con
`OutboundCommand::registrar('marca', …)`, firmada y con su `X-Idempotency-Key`.

| Cuerpo (exactamente estas claves; las opcionales se omiten, nunca `null`) | Respuestas |
|---|---|
| `{tenant_uuid, display_name, primary_color, secondary_color?, logo_object_key?, favicon_object_key?, sender_name?}` | **202** `{version, run_uuid, logo_pendiente}` · **200** lo mismo + `repetido: true` (misma clave y mismo cuerpo) · 400 `cuerpo ilegible` · 401 (firma o ventana) · 404 `tenant_desconocido` · 409 `servidor_dedicado` · 409 `estado_no_permite` (+ `estado`; solo un tenant `active` recibe la marca) · 422 `cuerpo_invalido`, `campo_desconocido`, `tenant_invalido`, `nombre_invalido`, `color_invalido`, `remitente_invalido`, `clave_invalida`, `clave_reutilizada` · 500 · 503 `marca_en_curso` (la clave la tiene otra ejecución) · 503 `run_en_curso` (el tenant tiene otra run viva) |

- **Validación (todo lo demás → 422, sin escribir nada).** Lista cerrada de claves (`client_id`, `logo_url` o cualquier
  otra → `campo_desconocido`). `display_name` y `sender_name`: texto de 1 a 60 caracteres **y** hasta 120 bytes en UTF-8,
  sin caracteres de control, sin `<` ni `>` y sin `-` inicial (`texto_valido` del host cuenta bytes con `LC_ALL=C`: 60
  emojis pasaban aquí y fallaban en el host a mitad de la run; el portal ya los acota a 60 caracteres). Colores `^#[0-9a-f]{6}$` (CHECK
  de `tenant_brand`; en mayúscula → 422). Claves de objeto: el `client_id` sale del **registro** por `tenant_uuid`
  (nunca del cuerpo) y cada clave tiene que empezar con `brand/<client_id>/` del propio tenant, solo `[A-Za-z0-9._/-]`,
  sin segmentos `.`/`..` y hasta 255 caracteres: la misma regla del trigger C5, que la vuelve a exigir al escribir.
  Ninguna URL ni host viaja ni se usa (anti-SSRF).
- **Idempotencia (lease, como a0/h/i1/i).** La clave nace `processing` con `lease_until = now() + 5 min`, el `intento` y la
  `huella` (sha256 del cuerpo crudo). «Aplicar marca» hace **todo o nada** en una consulta: run `brand_update`, `tenant_brand`
  (inserta o `version + 1`; lo que no viene queda vacío: el portal manda el kit completo), su paso, `audit_log` y la clave
  `processed` con `{version, run_uuid, logo_pendiente}`, solo si la clave sigue siendo de este intento. La run va primero
  con `ON CONFLICT DO NOTHING`: si el tenant tiene otra run viva (índice único `provisioning_runs_one_active`) no nace y
  la versión **no** sube; la clave queda `failed` y responde 503 `run_en_curso`: el job del portal reintenta (10/60/300 s)
  con la misma clave, que la reclama. Misma clave y otro cuerpo → 422 `clave_reutilizada`. Dos envíos simultáneos con
  la misma clave → una sola run (el otro recibe 503 o 200 `repetido`).
- **Run `brand_update`.** La ejecuta `zz-ejecutor` (paso `brand.apply`, el mismo del alta): lee `tenant_brand`, llama a
  `brand-apply <client_id>` por el despachador mTLS con la entrada por stdin (`{version, display_name, primary_color,
  secondary_color, sender_name}`: **sin** las claves de R2) y, con la respuesta `ok`, fija `applied_version`. La primera
  respuesta del host es `marca_en_curso` (trabajo aparte): gasta un intento y 02 la retoma con backoff.
- **Límite conocido: el logo y el favicon no se aplican.** El host de tenants no tiene credencial de lectura del bucket de
  marca (R2) y `brand-apply` los devuelve en `omitido`. Decisión conservadora, sin inventar una vía de credenciales:
  se aplican nombre, colores y remitente; `applied_version` sube (es lo que el host puede aplicar), el paso guarda
  `output.omitido` y, si el kit trae logo o favicon, la respuesta lleva `logo_pendiente: true` y César recibe un aviso
  (`alert:brand_logo:<client_id>:<versión>`, plantilla `alert_brand_logo`) para aplicarlos a mano. Cerrarlo exige una
  credencial de solo lectura del bucket en el host (o que n8n entregue el binario): decisión pendiente.
- **Sin datos personales en auditoría ni eventos**: `audit_log` (`run.created`) y la clave guardan versión, run y
  `logo_pendiente`; nunca el nombre visible ni el remitente (pueden ser el nombre de una persona).
- **`ContratoConN8nTest` del portal**: hoy marca `marca` como «sin workflow todavía» y comprueba que **no** exista: con m ese
  caso falla a propósito. Lo que exige al pasar `marca` a `ACCIONES_DEL_PORTAL` y m lo cumple: (1) un webhook con la ruta
  `interno/marca`; (2) `x-hefesto-timestamp`, `x-hefesto-signature`, `x-idempotency-key` y `hfWfZzHmac000001` en el
  workflow; (3) que los campos leídos de `$('Entrada').first().json.body.<campo>` sean **exactamente** las claves del cuerpo
  del portal: m lee las 7 (`display_name, favicon_object_key, logo_object_key, primary_color, secondary_color, sender_name,
  tenant_uuid`; `make test` lo repite con la misma regex), así que el caso `marca` de `cuerpoDelPortal()` tiene que mandar
  el kit **completo** (secundario, logo, favicon y remitente; si omite uno, el `array_diff($lee, $manda)` falla); (4) todo
  `responseCode` entre 200 y 599. El cambio en el portal (mover `marca` de `ACCIONES_SIN_WORKFLOW_TODAVIA` a
  `ACCIONES_DEL_PORTAL`, agregar ese caso a `cuerpoDelPortal()` y quitar el «OJO» de `config/n8n.php`) es del portal.

## Contrato de un paso (todas las runs)

1. **Tomar la run** (`locked_by` = id de ejecución, `lease_until` = +10 min; se renueva en cada paso **y en cada vuelta
   de un sondeo**: `coolify.start: renovar lease` y `health.check: renovar lease`, porque el sondeo de `coolify.start`
   llega a 30 s × 40 = 20 min y 02 retomaría la run con la lease vencida mientras la primera ejecución sigue sondeando).
   Si al renovar la run ya es de otra ejecución (o dejó de estar `running`), el sondeo se detiene sin tocar el paso.
2. **Reclamar** el primer paso no terminado (`pending`/`failed`, o `running` si la ejecución anterior murió), si su
   `next_attempt_at` ya pasó y quedan intentos: `status='running'`, `attempts+1`. Si no hay nada que hacer, se suelta
   la lease (espera de backoff) o se cierra la run (`succeeded`).
3. **Comprobar antes de crear**: cada rama busca el recurso (en `tenant_resources` y en la API, por nombre
   `hf-<CLIENT_ID>`, comentario `hefesto:<CLIENT_ID>` o id guardado) y lo **adopta** si existe. Un registro DNS que ya
   apunta a otro destino hace **fallar** el paso (nunca se pisa). Un recurso que pertenece a otro tenant, también.
4. **Registrar**: `succeeded`/`skipped` + `output` (ids, nunca secretos) + `audit_log`; o `failed` + `last_error`
   saneado (sin `apiKey`, `s`, `token` ni cabeceras) + `next_attempt_at = now() + min(2^intentos, 60) × backoff_unidad`.
   «Paso OK» y «Paso falló» solo escriben si el paso sigue `running` **y** la run sigue `running` con `locked_by` = esta
   ejecución: una ejecución que perdió la lease no pisa el resultado de la que retomó la run ni la falla o alerta por ella.
5. Sin intentos (`max_attempts`, 5 por defecto): run `failed`, tenant `failed` si era alta, y **alerta al admin**.

Los pasos que no aplican al plan nacen `skipped` (la secuencia no cambia entre planes): con los defaults, los 3 de
Chatwoot en Básico, `bridge.webhooks` (el puente del prompt 10 no existe todavía), `idp.realm` (7-1: SSO pospuesto)
y `credentials.issue` (3-10: el correo de bienvenida indica usar "¿Olvidaste tu contraseña?" de cada sistema; nunca
lleva contraseñas).

### Reanudar una run detenida (por VPN, como admin del registro)

Corregir la causa (`provisioning_steps.last_error`) y volver a habilitar **la misma** run; 02 la retoma en el
siguiente minuto (o al instante con un tick firmado a `interno/planificador`). Los pasos ya hechos se saltan.

```sql
UPDATE registry.provisioning_steps SET status = 'pending', attempts = 0, next_attempt_at = NULL
 WHERE run_id = (SELECT id FROM registry.provisioning_runs WHERE uuid = '<run uuid>') AND status = 'failed';
UPDATE registry.provisioning_runs SET status = 'running', finished_at = NULL WHERE uuid = '<run uuid>';
```

### Diferencias con `workflows.md` (decididas al implementar)

- **`dns.records` → `dns.web` + `dns.erp`** (mismos nombres que `scripts/ciclo/alta.sh`): un registro por paso, para que
  un fallo en el segundo no repita el primero.
- **`coolify.service` antes de `secrets.create`, `mail.key` y `coolify.env`**: el depósito del host (infra-contabo-tenants)
  puede guardar pero **no leer** (no hay `create` ni `env`), así que n8n genera cada valor, lo carga en Coolify (por el host:
  `coolify env`, stdin) y lo deposita
  por stdin en la misma ejecución sin historial; para eso el servicio tiene que existir. Primero Coolify, después el depósito:
  un valor que está en el depósito ya está en Coolify. Lo que falta en el depósito se regenera y se pisa en Coolify **solo
  si el servicio nunca arrancó** (`desplegado`); si ya arrancó, el paso falla para revisión manual (nunca se pisa una
  contraseña en uso). La contraseña de restic ya no la genera n8n: los respaldos son del rol de respaldos del host, y
  `host.tenant` ya no registra `restic_repo` ni `backup_job`.
- **`chatwoot.account` → `chatwoot.account` + `chatwoot.user` + `chatwoot.link`** (igual que el ciclo). El `user_id` y
  `linked` van en `tenant_resources.meta` de la cuenta (el esquema no tiene un `kind` para el usuario).
- **Un solo ejecutor** (`zz-ejecutor`) para todas las runs (alta, suspensión, reactivación, hibernación, despertar,
  cancelación, borrado, cambio de plan, complementos, plantilla) en vez de un subworkflow `zz-step` por paso.
- **Sin capacidad (workflow k) = run y paso `waiting`** (tenant `queued`, una alerta `alert:queued:<run>`), sin gastar
  intentos; 02 la reintenta cada `cola_reintento` (1 h). La serialización de altas (4-12) es un candado de fila (servidores `tenants`, `FOR UPDATE`) en la
  ubicación más la RAM comprometida, no "una run de alta a la vez".
- `credentials.issue`, `bridge.webhooks`, `idp.realm` se registran `skipped` con su motivo; `brand.apply` queda
  `skipped` al ejecutarse si el tenant no tiene fila en `tenant_brand`.
- **`bundle.bootstrap` vive en `zz-secretos`** (no en el ejecutor, que guarda historial): lleva contraseñas generadas por n8n
  y el correo del cliente. Tiene 8 intentos (no 5) en la run de alta, igual que `brand.apply`: el host responde
  `bootstrap_en_curso` / `marca_en_curso` mientras instala en un trabajo aparte y cada respuesta así gasta un intento.
- **Ningún nodo HTTP sigue redirecciones** (anti-SSRF). En 2.41.5 un HTTP Request 4.x sin `options.redirect` sigue todas
  las redirecciones de cualquier método: el sitio de un tenant podría llevar a n8n a hosts internos (registro,
  `127.0.0.1:5678`, Coolify) y el error volvería como oráculo en `last_error` o en el aviso, y `api_access_token` de
  Chatwoot viajaría al host nuevo. Cada nodo lleva `followRedirects: false` (`tests/estaticos/sin-redirecciones.bats`). En
  la salud (alta, reactivación y j) un 3xx cuenta como sano solo si su `Location` es relativo o del mismo host del tenant
  (p. ej. http → https del propio sitio); a otro host, no.
- **Reintento del nodo HTTP vs. backoff del paso.** Los nodos HTTP responden con *Never Error* (un 4xx/5xx es dato) y tienen
  *Retry On Fail* (3 intentos, 2 s), que por eso solo cubre errores de red y timeouts. Un 5xx o 429 cuenta como un intento
  del paso y lo absorbe el backoff (`workflows.md` §0.2 preveía el reintento corto del nodo también para 5xx/429).
- **El buzón deduplica por `token_hash`, no solo por `external_event_id`** (índice UNIQUE parcial de la migración 0003).
- **Acciones programadas de b, c, f y g**: 02 las toma con una *lease* (`run_at + 10 min`) y el workflow dueño las marca
  `done`/`cancelled` al terminar; si algo se cae a mitad, vuelven a vencer y se reintentan (cada dueño es idempotente). Las
  de d (recordatorios y borrado) siguen como antes.
- **R inyecta en 01** el cuerpo de `getStatusByCommerceId` (llamada firmada por nosotros): 01 no vuelve a llamar a Flow y
  sigue igual (clave canónica, monto y moneda, despacho).
- **`export-link <id> <fecha> [entrega|reubicacion]`** (sin propósito rige `entrega`) en vez de `export-link <id> <clave>`: el despachador no admite `/` en los argumentos; el
  host arma `exports/<id>/export-<fecha>.tar.zst.age`.
- **Runs sin `kind` propio**: los referidos (e) y los cobros únicos (i) no crean runs (el esquema no tiene ese `kind` y no
  tocan infraestructura): su idempotencia es `billing_credits` UNIQUE y `commerce_order` UNIQUE.

## Configuración no secreta (en el registro, no en el workflow)

Community no tiene *Variables* y los workflows corren con `N8N_BLOCK_ENV_ACCESS_IN_NODE=true`, así que la
configuración vive como parámetros del rol `n8n_writer` en `hefesto_registry` (la leen las consultas con
`current_setting('hefesto.<clave>', true)`). La fija el admin, nunca un request (anti-SSRF). **Ningún precio vive aquí ni
en los workflows**: los montos salen de `plans`, `addons` y `one_time_charges` del registro (precios sin decidir).

```sql
ALTER ROLE n8n_writer IN DATABASE hefesto_registry SET hefesto.<clave> = '<valor>';
```

| Clave | Default | Qué es |
|---|---|---|
| `flow_api_base` | — (obligatoria) | `https://sandbox.flow.cl/api` o `https://www.flow.cl/api`. La instancia decide el entorno. |
| `flow_api_key` | — (obligatoria) | apiKey de Flow (identifica al comercio; **no** es el secreto de firma, que va en la credencial `flow-firma`). |
| `flow_url_confirmacion` / `flow_url_retorno` | — | `https://hooks.<zona>/webhook/flow/<segmento>/confirmacion` y la URL de retorno del portal. |
| `cf_api_base` · `cf_zone_id` | `https://api.cloudflare.com/client/v4` · — | API y zona de clientes (DNS y Custom Hostnames). |
| `dominio_base` · `dns_destino` | — | Zona de los hostnames (`<slug>.<zona>`, `erp-<slug>.<zona>`) y destino CNAME del servidor. |
| `coolify_poll_seconds` · `coolify_poll_max` | `30` · `40` | Sondeo del arranque (`coolify estado` del host; tope 20 min). La URL, el servidor y el entorno de Coolify ya no son de n8n: los fija el host (§6 opción a; `coolify_url`, `coolify_environment` y `servers.coolify_server_uuid` quedan sin uso). |
| `chatwoot_url` | — | Instalación compartida (3-1), sin `/platform/api/v1`. |
| `resend_api_base` · `resend_domain_id` · `mail_from` · `admin_email` | `https://api.resend.com` · — · — · — | Envío y key por tenant acotada al dominio de avisos. |
| `health_scheme` · `health_tries` · `health_wait_seconds` | `https` · `10` · `30` | Healthcheck del alta, la reactivación y el control diario. |
| `ops_dispatch_url` · `escrow_url` | — (obligatorias) | Base HTTPS del despachador del host de tenants (`https://<host>:8443`, por WireGuard), una por rol. Nunca vienen de un request (anti-SSRF). |
| `backoff_unidad` | `1 minute` | Unidad del backoff exponencial (1, 2, 4… tope 60). |
| `dunning_dias_gracia` | `10` | Gracia de la cobranza en días (DECISIÓN 4-3, revisada). El aviso 2 va a la mitad de la gracia y la suspensión al final. |
| `portal_url` | — | Se menciona en los avisos de cobranza (dónde pagar o actualizar la tarjeta); sin ella el aviso no trae enlace. |
| `flow_cupon_referido` | — | Id del cupón de Flow de un periodo al 100 % (lo crea César en Flow). Sin él, los créditos de referidos quedan `pending` y se avisa al admin. |
| `cola_reintento` | `1 hour` | Cada cuánto 02 reintenta una run en cola por falta de capacidad (k). |
| `reconciliar_pendiente` | `10 minutes` | Antigüedad desde la que R consulta en Flow un pago `pending`. |
| `reconciliar_expira` | `72 hours` | Un pago `pending` (sin factura) que Flow sigue dando pendiente pasada esta antigüedad se da por abandonado: `cancelled` + `payment.expired`. Si el cliente pagara después en Flow, 01 no puede pasarlo de `cancelled` a `paid` (lo rechaza y avisa): conviene que `payment/create` lleve un `timeout` de Flow menor que esto. |
| `evento_procesando_max` | `30 minutes` | Antigüedad (desde `received_at`) a partir de la cual R da por abandonado un evento de Flow que sigue en `processing`: vuelve a `failed` y suelta su clave (ver «Eventos de Flow abandonados en `processing`»). 01 tarda segundos: no bajarlo de unos minutos. |
| `reconciliar_max_consultas` | `30` | Número de consultas a Flow (`payments.check_count`, migración 0013 del registro) tras el cual un pago `pending` que Flow sigue dando pendiente vence igual que por `reconciliar_expira`, aunque sea joven. Con Flow caído no cuenta (solo suben las consultas contestadas). |
| `zonas_propias` | — | Zonas que un dominio propio de cliente (complemento `custom_domain`, h) nunca puede ser ni colgar de ellas, separadas por comas (p. ej. `kraftdo.cl,hefesto.cl`); `dominio_base` siempre cuenta. Sin `dominio_base`, h rechaza todo dominio (`zona_no_configurada`). |
| `flow_tokens_desconocidos_umbral` | `30` | Tokens que Flow no reconoce por minuto en el buzón público desde los que 01 avisa al admin (un correo por hora). |
| `flow_orden_timeout` | `172800` (48 h) | `timeout` (segundos) que zz-flow agrega a todo `payment/create` (a0, h, i, i1): pasado ese plazo Flow ya no deja pagar la orden. Siempre se recorta a 2/3 de `reconciliar_expira`, así una orden nunca se puede pagar después de que R la pasó a `cancelled` (pago que el registro rechazaría, 0009). Parámetro verificado en https://developers.flow.cl/api (`payment/create`: «tiempo en segundos para que una orden expire después de haber sido creada»); `customer/register` no tiene `timeout`. |
| `hmac_v1_obligatoria` | **encendida** (sin definir = encendida) | zz-hmac rechaza la firma v0 (sin ruta ni clave dentro). Solo `false` la apaga, y únicamente mientras `hmac_v0_hasta` sea futura (ventana de migración de un emisor v0; ver «Firma de los webhooks internos (v1)»). |
| `hmac_v0_hasta` | — (sin ventana) | Fecha límite ISO 8601 (p. ej. `2026-11-05T00:00:00Z`) hasta la que se acepta v0 con `hmac_v1_obligatoria = false`. Sin fecha, vencida o ilegible → v0 rechazada. |
| `hmac_nonce` | **encendido** (sin definir = encendido) | Cada firma válida se acepta una sola vez en 10 min (fila `internal`/`hmac:<sha256 de la firma>` en `webhook_events`). Solo `false` lo apaga. |
| `ram_bloqueo_pct` · `disco_alerta_pct` · `metricas_retencion` | `85` · `80` · `90 days` | Control diario (j). El umbral de aviso de RAM es `servers.ram_alert_pct` (70). |
| `ruteo_por_servidor` | apagado | `on` rutea a un dedicado lo que se puede rutear (sección «Ruteo por servidor»). Se lee del catálogo: apagarlo surte efecto sin reiniciar n8n. |
| `ancla_r2_url` | sin definir (solo correo) | n-ancla-auditoria: `https://<cuenta>.r2.cloudflarestorage.com/<bucket>` del bucket con Object Lock. Solo `https://` (otro esquema → error visible). Sin definir, el ancla va solo por correo. |
| `purga_webhook_dias` | `90` | n-purga-registro: antigüedad de `webhook_events` terminados que se purgan. Mínimo 90 (lo exige `purgar_webhook_events`; un valor menor se sube a 90). |
| `anonimizar_tenant_dias` | `1` | n-purga-registro: días tras `deleted_at` para anonimizar un tenant borrado (mínimo 1). |

## Credenciales que hay que crear a mano en n8n (una vez; sin valores en el repo)

Los JSON refieren las credenciales **por nombre** (`"id": null`); al importar, n8n las resuelve por nombre y tipo, así que
deben existir antes con estos nombres exactos. La copia maestra de cada valor vive en SOPS+age (B1); en n8n se cargan a
mano (External Secrets es Enterprise). Rotar = actualizar ambos.

| Nombre | Tipo en n8n | Contenido | Alcance mínimo |
|---|---|---|---|
| `pg-registry-writer` | Postgres | rol `n8n_writer`, base `hefesto_registry` | El único que escribe el registro; sin DELETE salvo métricas y prospectos. |
| `flow-firma` | Crypto (*Hmac Secret*) | secretKey de Flow | Solo firma `s`. Sandbox y producción en **instancias distintas**. |
| `internal-webhook-hmac` | Crypto (*Hmac Secret*) | secreto compartido con el portal | Valida `X-Hefesto-Signature`. |
| `puente-hmac-master` | Crypto (*Hmac Secret*) | secreto maestro del puente (32 bytes aleatorios) | Solo P: deriva `HMAC(maestro, "<provider>:<tenant uuid>:v1")`. **Nunca** se configura en un sistema de un tenant; rotar = `v1` → `v2` y reconfigurar los webhooks. |
| `cloudflare-dns` | Header Auth | `Authorization: Bearer <token>` | Token `Zone:DNS:Edit` solo de la zona de clientes; para el dominio propio (h) además *SSL and Certificates: Edit* de esa zona (Custom Hostnames; nombre exacto del permiso NO VERIFICADO). |
| `chatwoot-platform` | Header Auth | `api_access_token: <token>` | Platform App de la instalación compartida. |
| `resend-admin` | Header Auth | `Authorization: Bearer <key>` | Crear/borrar las keys SMTP por tenant. |
| `resend-send` | Header Auth | `Authorization: Bearer <key>` | Solo envío, dominio de avisos. |
| `ops-dispatch-mtls` | SSL Certificates (`httpSslAuth`) | **CA** del canal (`make despachador-credenciales` en infra-contabo-tenants: es la única que n8n acepta como servidor), certificado y llave de cliente `CN=n8n-ops` | El despachador solo deja a este CN llamar a `/v1/ops/<verbo>` (`ops-dispatch ops`). |
| `secret-escrow-mtls` | SSL Certificates (`httpSslAuth`) | La misma CA, otro certificado y otra llave de cliente `CN=n8n-escrow` | Solo `/v1/escrow/<verbo>` (`ops-dispatch escrow`: `put`, `list`, `delete`). |
| `ops-dispatch-mtls@<servidor>` · `secret-escrow-mtls@<servidor>` | como las de arriba | Las de **un servidor dedicado** con ruteo (CA y certificados propios de ese servidor) | Solo las usan sus copias generadas (sección «Ruteo por servidor»). |
| `r2-ancla-auditoria` | AWS (`aws`): Access Key ID + Secret Access Key de un token de API de R2, región `auto` | Token R2 *Object Read & Write* **solo** del bucket del ancla | Solo n-ancla-auditoria (PUT de `anclas/<día>-<seq>.json`). Opcional: sin `ancla_r2_url` no se usa y puede no existir. |

Nunca escribir un token en un nodo (cabeceras a mano): `scripts/n8n-verificar-secretos.sh` y `make test` lo rechazan.

**No hay credencial de Coolify (§6 opción a).** Con el token de Coolify que tenía n8n, Coolify 4.3.23 desplegó en la VM
de ensayo servicios `privileged` y con `/:/host` (root en el host sin pasar por ops-dispatch). El token vive **solo** en
el host (`/etc/hefesto/coolify-api.env`, root 0600) y n8n pide operaciones cerradas con `coolify <operación>` (sección
siguiente). **Corte:** después de desplegar el host (infra-contabo, «Coolify por el host») e importar estos workflows,
**borrar las credenciales `coolify-api` y `coolify-api@<servidor>` de n8n y revocar ese token en Coolify** (Keys &
Tokens): mientras exista, quien lea la base de n8n tiene root a un compose de distancia. `make test` falla si un workflow,
el harness o esta tabla vuelven a nombrar una credencial de Coolify.

## Contrato del host de tenants (despachador HTTPS, TLS mutuo)

n8n **no usa SSH** (hallazgos 1 a 3 de abajo). Llama por HTTPS con TLS mutuo, por WireGuard, al despachador del host.
El lado host **existe** en `infra-contabo` (rol `tenants_host`: `hefesto-despachador`, `hefesto-ops-puente`, `ops-dispatch`,
`hefesto-secret-escrow`, `hefesto-tenant-disco` y las acciones de `roles/tenants_host/files/acciones/`); el stub de las
pruebas (`tests/n8n/stub/`) reproduce ese contrato.

```
POST /v1/ops/<verbo>      {"args": ["…", …]}                                   → /usr/local/sbin/ops-dispatch ops
POST /v1/ops/bootstrap    {"args": [<id>, "wp"|"odoo"], "stdin": "<JSON>"}      → ops-dispatch ops (entrada por stdin)
POST /v1/ops/brand-apply  {"args": [<id>], "stdin": "<JSON>"}                   → ops-dispatch ops (entrada por stdin)
POST /v1/ops/coolify      {"args": [<operación>, <id>, …]}                      → ops-dispatch ops (env: valores por stdin)
POST /v1/escrow/<verbo>   {"args": ["…", …], "stdin": "<valor>"}                → /usr/local/sbin/ops-dispatch escrow
200 {"code": <salida de ops-dispatch>, "stdout": "…", "stderr": "…"}
```

- **Solo TLS 1.3, autenticación mutua con CA fijada.** n8n verifica al servidor solo contra la CA de la credencial y por
  nombre (SAN); el servidor exige certificado de cliente de esa CA. El CN decide la ruta: `n8n-ops` → `/v1/ops/*`,
  `n8n-escrow` → `/v1/escrow/*`, cualquier otro → 403. Ningún nodo usa *Ignore SSL Issues* (lo comprueba `make test`).
- **Solo `<verbo> <args>`.** Verbo `[a-z-]`, argumentos `[A-Za-z0-9_.,-]{1,200}` (máx. 6, **sin `/`**), sin claves extra,
  `stdin` de máx. **4096 bytes** solo en escrow, en `ops/bootstrap`, `ops/brand-apply` y `ops/coolify` con la operación
  `env` → si no, 400 (el puente y
  ops-dispatch repiten la regla). Después ops-dispatch exige un espacio entre palabras, `[A-Za-z0-9_.,/-]`, 256 caracteres,
  su lista blanca por perfil y una regex por argumento (126 si no), con límite de ritmo (30 llamadas/min ops, 60 escrow).
  Códigos: 0 bien, 1 fallo operativo (`{"ok":false,"error":…}`), 2 argumentos rechazados por el script, 69 acción no
  instalada, 126 rechazo. Para n8n, todo lo que no es 0 es un paso fallido con backoff.
- **Verbos de `ops` que usan los workflows:** `tenant-host <id> <plan> [unidades]` (disco del plan + unidades de
  `extra_storage`; devuelve `host_tenant, plan, extra, disco_gib, montaje, accion`; **nunca achica**:
  `reducir_no_soportado`; no crea timers de restic), `tenant-host-remove <id>`, `cuotas`
  (`{"tenants":[{"id","montado","pct","usado_mib","total_mib"}]}`), `coolify <operación> …` (abajo), `bootstrap <id>
  wp|odoo` y `brand-apply <id>` (con stdin, abajo),
  `verify-first-backup <id>`, `export-tenant <id> [reubicacion|entrega]` (la cancelación pide `entrega`; sin propósito rige `reubicacion`, que exige dumps), `export-link <id> <fecha> [entrega|reubicacion]`, `backups-purge <id>`, `host-metrics`,
  `odoo-info <id>`. Las acciones (`coolify`, `bootstrap` … `host-metrics`) son *acciones externas*: hasta que root las
  instale, el host responde 69 `accion_no_instalada`. `render` ya no la usa n8n (el compose no sale del host).
- **`coolify <operación> …` (§6 opción a: la única vía hacia Coolify).** El token, la URL, el servidor y el entorno de
  Coolify son del host; n8n manda solo la operación y el `client_id` (nunca un uuid, una ruta de la API ni un compose).
  Cada operación responde una línea JSON y actúa sobre el servicio que el host creó y registró; uno que no registró no se
  adopta (`servicio_no_registrado`).

  | Paso | Llamada | Respuesta usada |
  |---|---|---|
  | `coolify.project` | `coolify proyecto <id>` | `proyecto` → `tenant_resources` (`coolify_project`) |
  | `coolify.service` | `coolify servicio <id> <slug> <plan> <addons>` (render del bundle fijado en el host, sin desplegar) | `servicio` → `tenant_resources` (`coolify_service`) |
  | `coolify.start` / `coolify.deploy` | `coolify iniciar <id>`; después `coolify estado <id>` cada `coolify_poll_seconds` | `estado` (`running…`), `ya_corria` |
  | `coolify.stop` | `coolify detener <id>` | — |
  | `coolify.update_compose` (f, g) | `coolify actualizar <id> <slug> <plan> <addons>` (render + PATCH + restart) | `bundle_version` |
  | `coolify.domain_add` (h) | `coolify dominio <id> <dominio>` (nunca bajo el dominio base del host) | — |
  | `coolify.domain_remove` (h, baja) | `coolify dominio-quitar <id>` (deja solo `<slug>.<base>` y libera la reserva del host; sin dominio o sin servicio: ok sin llamar a Coolify) | `quitado` (dominio o `null`) |
  | `secrets.create`, `mail.key`, `bundle.bootstrap` (zz-secretos) | `coolify env <id>` con `stdin` = `{"NOMBRE":"valor",…}` (nombres de la lista cerrada del host) | `claves` |
  | `coolify.env` (zz-secretos) | `coolify env-nombres <id>` | `claves` (nunca valores) |
  | `coolify.service_delete` / `coolify.project_delete` (d, l, 02) | `coolify borrar-servicio <id>` / `coolify borrar-proyecto <id>` | `borrado` |
  | control diario (j) | `coolify inventario` | servicios `hf-*`: uuid, tenant, estado y si el host los registró (aviso si no) |

  Un error del host llega al paso como `<nodo>: <error>[ (HTTP <código>)]` (p. ej. `coolify.service: ¿ok?: coolify_http
  (HTTP 503)`), con backoff como cualquier fallo.
- **`bootstrap` y `brand-apply` (entrada por stdin, trabajo aparte).** Instalar WordPress u Odoo no cabe en 60 s: la
  acción guarda la entrada (root, 0600), la corre aparte con los scripts del bundle (`scripts/bootstrap/{wp,odoo}.sh`,
  `scripts/branding/aplicar-host.sh`) y responde enseguida.
  - Entrada de `bootstrap … wp`: `{"slug","admin_email","site_title","admin_password"?,"pack"?,"admin_user"?}` (la URL la
    arma el host con su dominio base; `site_title` ≤ 120 **bytes**, que es lo que mide `wp.sh` con `LC_ALL=C`: zz-secretos
    lo recorta a ≤ 60 caracteres y ≤ 120 bytes sin partir un carácter multibyte). De `bootstrap … odoo`: `{"admin_password"?,"api_key"?}` (API key = 40 hex). Las
    contraseñas y la API key las genera n8n en `zz-secretos` y **solo** viajan ahí; el host nunca devuelve un secreto.
  - Entrada de `brand-apply`: `{"version","display_name","primary_color","secondary_color"?,"sender_name"?}`, de
    `tenant_brand`, sin secretos (Odoo se escribe por JSON-2 desde el host con la key del usuario técnico que dejó `bootstrap … odoo`
    en el disco del host, nunca por `odoo shell`; n8n no necesita ninguna key). El logo y el favicon no
    se aplican (R2, sin credencial en el host): la respuesta los lista en `omitido`.
  - Respuestas: primera llamada `{"ok":false,"error":"bootstrap_en_curso"|"marca_en_curso","accion":"iniciada"}` (el host
    **aceptó esa entrada**: recién ahí n8n carga los secretos que generó en Coolify y los deposita; un reintento después
    los manda sin secretos y el host usa los que aceptó), luego `*_en_curso` sin `accion` mientras corre, y al terminar la
    línea del bundle `{"ok":true,"app":"wp"|"odoo"|"marca","acciones":[…]}`. Si el intento anterior falló, el host lo
    relanza y avisa `"anterior":"<error>"`. Errores definitivos (con la misma entrada no se reintentan solos):
    `requiere_entrada` + `faltan` (p. ej. WordPress sin instalar y sin `admin_password`), `entrada_invalida`,
    `salida_con_secreto`. Otros: `contenedor_no_disponible` + `servicio`, `tenant_sin_disco`, `plan_desconocido`,
    `bundle_sin_script`, `wordpress_no_listo`, `odoo_fallido` / `marca_fallida` + `paso`.
  - Si la respuesta `iniciada` se pierde, n8n no persistió nada y en el reintento genera otros secretos: el host ve que
    cambiaron y vuelve a aplicar con esos (otra vez `iniciada`). Así lo que está en Coolify y en el depósito es siempre lo
    que tienen WordPress y Odoo.
- **`export-link <id> <fecha> [entrega|reubicacion]`**: con `entrega` (el de d1, sin cambios) hoy responde siempre 1 `enlace_no_disponible` (+ `motivo`, `key`): no hay bucket ni
  credencial de exportación en el host (README de infra-contabo, «Acciones del host de tenants»). d1 falla de forma visible.
- **Depósito (`escrow`): guarda pero no lee.** `put <id> <NOMBRE>` (`^[A-Z][A-Z0-9_]{2,63}$`) recibe el valor **solo por
  stdin** (ASCII imprimible, una línea, 1..4096 bytes), lo cifra con la clave **pública** age y **nunca sobrescribe**
  (`{"stored":false,"reason":"exists"}`); `list <id>` da solo nombres; `delete <id>` se niega mientras el tenant tenga disco
  (por eso `host.tenant_remove` va antes de `secrets.delete` en el borrado). No hay `create` ni `env`: n8n genera los
  valores, los carga en Coolify y los deposita en la misma ejecución (`zz-secretos`, sin historial).
- **Secretos solo por stdin.** El valor nunca está en la URL, los argumentos, `SSH_ORIGINAL_COMMAND` ni ningún registro.
  `make test-n8n` lo verifica con los valores reales de una alta completa (registros del host, `execution_data`, errores) y
  comprueba que las credenciales del bootstrap que aplicó el host son las mismas de Coolify y del depósito.

## Importar y exportar (Community no tiene Git nativo)

```bash
# Importar en la instancia (por VPN). El segmento aleatorio de las rutas de Flow no se versiona:
FLOW_WEBHOOK_SEGMENTO=<segmento> scripts/n8n-importar.sh <contenedor-n8n>            # quedan despublicados
FLOW_WEBHOOK_SEGMENTO=<segmento> scripts/n8n-importar.sh <contenedor-n8n> --publicar # y reiniciar n8n
# Exportar desde la instancia al repo (forma canónica, falla si encuentra algo con forma de secreto):
scripts/n8n-exportar.sh <contenedor-n8n>        # y revisar git diff n8n/workflows antes de commitear
```

- `n8n import:workflow --separate` conserva el id del JSON: reimportar **sobrescribe** el mismo workflow.
- **Todos** se publican, también los `zz-*`: en n8n 2.x un subworkflow despublicado falla con *"Workflow is not active
  and cannot be executed"* (verificado en 2.41.5).
- Tras publicar con la instancia corriendo hay que reiniciarla para que registre webhooks y el cron.

## Pruebas

- `make test` (sin docker) incluye `tests/estaticos/n8n.bats`: cero IA y cero Code nodes, lista corta de tipos de nodo (sin
  `ssh`), credenciales por nombre y documentadas aquí, ningún nodo ni credencial SSH, toda llamada al despachador con mTLS y
  CA fijada, cuerpos `{args:[…]}` (+`stdin` solo en los 9 `put` de `zz-secretos`, en sus 2 `bootstrap` y en el `brand-apply` del ejecutor, sin secretos), solo verbos del contrato del host, stubs
  con el contrato real (perfil `ops|escrow`, sin `create`/`env`, `put` por stdin de hasta 4096 bytes que nunca sobrescribe,
  `delete` bloqueado con disco, `tenant-host` en unidades que nunca achica) y el despachador probado con openssl + curl
  (TLS 1.3, `stdin` solo en escrow, `bootstrap` y `brand-apply`), rutas públicas solo las dos de Flow y la del puente, todo webhook interno pasa por
  `zz-hmac`, workflow de errores asignado, subworkflows con secretos sin historial, gitleaks. Del catálogo: disparadores de
  cada workflow, claves de idempotencia del diseño con `ON CONFLICT` sin objetivo, ningún monto literal (precios del
  registro), ningún dato personal en auditoría ni eventos (P solo guarda IDs), secreto de P derivado de la credencial y
  comparado por hash, candado de k y aprobación de f solo humana.
- `make test-n8n` (docker, **no** forma parte de `make test`): `tests/n8n/correr.sh` levanta n8n 2.41.5 fijado por digest,
  el Postgres del registro con las migraciones de `../hefesto-registro`, un stub de Flow/Cloudflare (DNS y Custom
  Hostnames)/Coolify/Chatwoot/Resend/Odoo JSON-2 (`tests/n8n/stub/stub.py`) y un host con el despachador HTTPS (TLS mutuo)
  y stubs de `ops-dispatch` y del depósito; todo en una red docker `--internal` sin puertos publicados y con credenciales
  aleatorias de la corrida. Cada workflow nuevo tiene su camino feliz y uno de falla o reintento (`80_ubicacion_k` …
  `93_estudio_cobro_i1`, `96_marca_m`, `99_cadena`); `21_registro_reintento` y `87_complementos_h` prueban Flow que falla una vez
  (también «creó la orden y la respuesta se perdió») y dos envíos simultáneos con la misma clave (un solo checkout). El
  stub acepta `POST /_control/fail {…, despues: true}` (procesa y responde el error) y `POST /_control/delay`. Al terminar borra todo (trap) y verifica con `docker ps -a` y `docker network ls` que
  no quedó nada. Variables: `HEFESTO_REGISTRO`, `HF_N8N_SUBRED`, `BATS_FILTRO`.

## Endurecimiento de la instancia (lo que usa el harness; aplicar igual en producción)

`N8N_COMMUNITY_PACKAGES_ENABLED=false`, `N8N_COMMUNITY_PACKAGES_PREVENT_LOADING=true`,
`N8N_(UN)VERIFIED_PACKAGES_ENABLED=false`, `N8N_DIAGNOSTICS_ENABLED=false`, `N8N_VERSION_NOTIFICATIONS_ENABLED=false`,
`N8N_TEMPLATES_ENABLED=false`, `N8N_PERSONALIZATION_ENABLED=false`, `N8N_AI_ENABLED=false`, `N8N_BLOCK_ENV_ACCESS_IN_NODE=true`,
`N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS=true`, `EXECUTIONS_DATA_PRUNE=true`, `EXECUTIONS_DATA_MAX_AGE=336` (14 días, DECISIÓN 4-6), `EXECUTIONS_DATA_PRUNE_HARD_DELETE_INTERVAL=1` (hallazgo 8) y `NODES_EXCLUDE` con **`ssh`**, `executeCommand`, `localFileTrigger`, **`code`**,
`readWriteFile` y `git` (los workflows funcionan con el Code node excluido: lo prueba `make test-n8n`).

### NODES_INCLUDE: la lista blanca de nodos vive en DOS sitios

n8n 2.41.5 carga por omisión unos 568 tipos de nodo, entre ellos Function/FunctionItem y el Code de LangChain (ejecutan JS
dentro del proceso que tiene `DB_POSTGRESDB_PASSWORD` y `N8N_ENCRYPTION_KEY`), `toolCode`, `aiTransform`, Read/Write Binary
File, MCP y formularios. Por eso producción carga SOLO los 16 tipos que usan los workflows (`NODES_INCLUDE`), con los
candados de proceso `N8N_RESTRICT_FILE_ACCESS_TO=/home/node/.n8n-files`, `N8N_BLOCK_FILE_ACCESS_TO_N8N_FILES=true`,
`N8N_RUNNERS_MODE=internal`, `N8N_RUNNERS_INSECURE_MODE=false`, `N8N_PYTHON_ENABLED=false` y `N8N_SECURE_COOKIE=true`.

La misma lista (misma forma: arreglo JSON en una línea, orden alfabético) está en:

1. **este repo**: `n8n/produccion.env.example` y el harness (`tests/n8n/harness.sh`), de modo que `make test-n8n` corre
   con la configuración de producción;
2. **`hefesto-registro/isla-control/docker-compose.prod.yml`** (`services.n8n.environment.NODES_INCLUDE`), que es la que
   de verdad arranca en producción (su `tests/isla/10_compose.bats` también la compara con los workflows).

**Al agregar un nodo a un workflow** (o una plantilla en `n8n/plantillas`): 1) `make test` falla en
`tests/estaticos/n8n-nodos.bats` diciendo qué tipo falta; 2) agregarlo en el mismo orden en `produccion.env.example` y
en el harness; 3) agregarlo igual en `isla-control/docker-compose.prod.yml` de hefesto-registro; 4) revisar a mano que no
sea de código, disco, comandos, formularios, MCP ni IA (el test mantiene una lista negra y falla si se cuela uno).
Para quitar un tipo que ya nadie usa, lo mismo al revés: el test también falla si la lista trae tipos de más.

Cómo se mantienen iguales: `tests/estaticos/n8n-nodos.bats` (sin docker) exige que produccion.env.example y el harness
lleven exactamente la misma lista, y —si `hefesto-registro` está al lado o en `HEFESTO_REGISTRO`— que la de la isla sea
idéntica byte a byte. `tests/n8n/00_nodos_incluidos.bats` (docker) comprueba que n8n arrancó con ella, que cargó solo esos
tipos y que los 34 workflows están importados y activos sin «Unrecognized node type». Nota: n8n agrega solo las variantes
`<nodo>Tool` (cryptoTool, httpRequestTool, postgresTool) de los nodos permitidos; el test las admite porque no son tipos nuevos.

**Producción.** Este repo no define el despliegue de n8n (compose, host de control); lo único versionado es la parte no
secreta de su entorno: `n8n/produccion.env.example`, con las mismas claves y valores que el harness. Los secretos
(`DB_POSTGRESDB_PASSWORD`, `N8N_ENCRYPTION_KEY`) se inyectan desde SOPS/Vaultwarden, nunca ahí. La poda
(`EXECUTIONS_DATA_PRUNE=true`, `EXECUTIONS_DATA_PRUNE_HARD_DELETE_INTERVAL=1`, `EXECUTIONS_DATA_MAX_AGE=336`) es obligatoria:
con «guardar datos: ninguno» n8n conserva igualmente los datos de entrada hasta la siguiente poda (hallazgo 8). `make test`
verifica que ese archivo y el harness no se desvíen.

## Hallazgos al probar contra n8n 2.41.5 (stable al 2026-10-01)

1. **El nodo SSH no verifica la llave del host** (`node-ssh` sin `hostVerifier`; la credencial `sshPrivateKey` solo tiene
   host, puerto, usuario, llave y passphrase: no hay dónde fijar una huella). **Resuelto sin SSH:** HTTPS con TLS mutuo y CA
   fijada (sección «Contrato del host de tenants»); `NODES_EXCLUDE` incluye `n8n-nodes-base.ssh` y `make test` rechaza el
   nodo y las credenciales SSH. Decisión: SSH con fijación era imposible en 2.41.5, y Execute Command está excluido.
2. **El nodo SSH antepone `cd <cwd> ;`** si el directorio de trabajo no es vacío. **Resuelto:** ya no hay nodo SSH ni cwd;
   los nodos mandan `{args:[…]}` y el comando forzado (stub y real) rechaza `cd` y metacaracteres (126).
3. **El nodo SSH no permite stdin**: el valor de `put` viajaba por `SSH_ORIGINAL_COMMAND` (visible para root en el host).
   **Resuelto:** el valor va en `stdin` del cuerpo HTTPS; el escrow rechaza un valor en la línea de comandos.
4. **Motor de expresiones `vm` (default de 2.41.5)**: el proceso n8n murió tres veces (`Check failed:
   isolate_->IsOnCentralStack()`) al evaluar un Set sobre la respuesta de un HTTP Request con cuerpo `raw` (n8n la
   procesa como stream). Cambiado a form-urlencoded "Using Single Field" no volvió a ocurrir. Evitar cuerpos `raw` en
   HTTP Request. (`N8N_EXPRESSION_ENGINE=legacy` también lo evita, pero cambió el comportamiento de otras expresiones.)
5. **`Object.prototype` está bloqueado en expresiones** ("Cannot access prototype due to security concerns"): usar
   `obj['clave'] !== undefined`.
6. **Salida a Internet aunque la telemetría esté apagada**: n8n intenta `https://api.n8n.io/api/mcp-servers` (registro MCP).
   En el harness la red interna lo bloquea; en producción, filtrar la salida del contenedor.
7. Un parámetro de nodo escrito como **expresión en `sendBody`** hace que n8n oculte `contentType`/`body` (displayOptions) y
   el POST sale sin cuerpo: los booleanos de visibilidad van fijos.
8. **"Sin historial" no es "nunca escrito"**: con `saveDataSuccessExecution/ErrorExecution = none`, n8n igual guarda la
   ejecución al empezar (con la salida del disparador) y al terminar solo la marca borrada (`deletedAt` en el pasado); el
   borrado definitivo lo hace la poda cada `EXECUTIONS_DATA_PRUNE_HARD_DELETE_INTERVAL` minutos (15 por defecto). En P eso
   significa que el cuerpo de un webhook de WooCommerce (datos de clientes del tenant) queda en la base de n8n hasta la
   siguiente poda: se fija en **1 minuto** (harness y producción) y `make test-n8n` comprueba que desaparece. Los
   subworkflows `zz-*` sin historial reciben solo ids y configuración, nunca valores secretos como entrada.

## Mantenimiento del registro (n): ancla de auditoría y retención

Dos workflows internos, cada uno con un cron diario y un webhook `interno/` firmado con zz-hmac (para correrlo a
demanda y para las pruebas; responde 202 y sigue el mismo camino del cron). Ninguno tiene ruta pública.

**n-ancla-auditoria (registro 0008).** La cadena de `audit_log` no resiste al dueño ni al superusuario (pueden
recalcular todos los hashes); la defensa es un ancla que ellos no controlen. Cada día n8n lee `audit_log_anchor()` y:

1. manda `chain_seq`, `row_hash` (hex), `occurred_at` y `exported_at` al admin (`hefesto.admin_email`) por `zz-email`,
   con la consulta de verificación lista para pegar. El correo es el ancla: guardarlo **fuera del VPS**;
2. si `ancla_r2_url` está definida, sube el mismo JSON a `<ancla_r2_url>/anclas/<día>-<seq>.json` con la credencial
   `r2-ancla-auditoria` (firma SigV4 de n8n) y `If-None-Match: *`. El bucket lleva **Object Lock en modo compliance**
   (regla de retención del bucket en R2, p. ej. 400 días): el objeto no se puede borrar ni reescribir, ni con la cuenta.
   `412` (ya estaba) cuenta como hecho;
3. deja `audit.anchor_exported` (`chain_seq`, estado del correo y de R2; **sin** el hash) en `audit_log`.

Correo fallido o R2 con error → `stopAndError` → `99-errores` avisa. Verificar (por VPN, como `ops_reader` o admin):
`SELECT * FROM registry.audit_log_verify(decode('<row_hash>', 'hex'), <chain_seq>);` — 0 filas = íntegra hasta el ancla;
cualquier fila dice qué se editó, se borró o se truncó. Sin redirecciones (`followRedirects: false`) y sin relajar TLS.

### Retención del registro (n-purga-registro, registro 0010)

Valores (el diseño fija el plazo del tenant; el resto es la propuesta conservadora, a confirmar con César y el abogado):

| Qué | Plazo | Fuente |
|---|---|---|
| `webhook_events` terminados | 90 días (`purga_webhook_dias`) | Mínimo que acepta `purgar_webhook_events`. Lo referido por una run no se borra (FK): queda con `payload = '{}'`. |
| Prospectos | su `purge_after` (por defecto 6 meses desde el alta) | DECISIÓN 6-4 (`diseno-04-n8n/esquema-registro.sql`). `purgar_prospecto` **anonimiza** (correo `purgado+…@invalid.invalid`, nombre NULL) y conserva cobros y pagos (obligación contable). |
| Tenants `deleted` | 1 día tras `deleted_at` (`anonimizar_tenant_dias`) | La política de privacidad (`diseno-06-datos`) guarda los datos de la cuenta «hasta el **día 31** desde la cancelación», que es cuando el workflow d borra. El día de margen deja salir el correo de constancia del borrado (`email.deleted` va después de `tenant.mark_deleted`); además nunca se toca un tenant con una run viva. |

Cada corrida: como mucho 5000 eventos, 500 prospectos y 500 tenants (lo que sobre sale al día siguiente). Idempotente:
los filtros dejan fuera lo ya purgado o anonimizado y cada función es segura de repetir. En la auditoría solo
conteos (`registry.retention_applied`: `webhook_events`, `prospectos`, `tenants` y los plazos usados); las funciones
dejan además su propia fila por prospecto (`prospect.purged`) y por tenant (`tenant.anonymized`), sin datos personales.
Pendiente legal (L7 de `pendientes-legales.md`): `anonimizar_tenant` borra RUT y razón social del registro; los
documentos tributarios viven en Flow/SII, pero el plazo de conservación frente al SII lo debe validar el abogado.

## NO VERIFICADO (contra servicios reales; el stub solo fija el contrato que asumen los workflows)

- R2 (n-ancla-auditoria): que la firma SigV4 de la credencial `aws` del nodo HTTP de n8n 2.41.5 use servicio `s3` y la región de la credencial (`auto`) contra un host `*.r2.cloudflarestorage.com` (no es un host de AWS), y que R2 responda `412` a `If-None-Match: *` sobre un objeto existente. El harness no tiene R2: las pruebas cubren solo el camino del correo. Probarlo una vez a mano contra el bucket antes de definir `ancla_r2_url`.
- Flow: qué hace `customer/create` con un `externalId` que ya existe (a0 y a2 lo llaman de nuevo solo si el registro no
  guardó el `customerId`: si la respuesta se perdió, podría quedar un cliente duplicado en Flow, sin tarjeta y sin uso);
  que `payment/getStatusByCommerceId` responda 4xx para una orden que no existe; si `customer/register` sobre un cliente
  con tarjeta la reemplaza solo al completarse (a2 no toca `card_registered` hasta confirmar).
- Flow: que `urlCallback` de planes envíe `token` y se verifique con `payment/getStatus`; códigos de error de token inválido;
  nombre del parámetro `externalId` de `customer/create`; que `customer/register` no notifique al servidor; nombres y formas
  de `payment/getStatusByCommerceId`, `invoice/getOverdue` (lista con `data` como texto JSON o arreglo: R acepta ambos),
  `invoice/get` (`status` 0 impaga, 1 pagada, otro = dudoso), `subscription/get` (4 = cancelada), `subscription/changePlan` y
  `subscription/addCoupon` (el diseño decía `addDiscount`; se usa un cupón de un periodo al 100 % creado a mano); qué
  `commerceOrder` trae la notificación del cobro de una suscripción (hoy 01 la deja `rejected` + aviso, y el dunning lo
  resuelve R por `invoice/get`).
- Coolify: forma de `GET /projects` y `GET /services` (arreglo o `{data}`), que `POST /services/{uuid}/start` despliegue un
  servicio recién creado, el campo `status` (`running:healthy`), `GET /services/{uuid}/envs` (solo se leen nombres),
  `PATCH /services/{uuid}` con `docker_compose_raw` (base64) y con `urls` para el dominio propio, y `POST …/restart`.
- Cloudflare: el stub no valida permisos del token ni el proxy/TTL; Custom Hostnames (`ssl.method = http`, estado
  `active`) y el nombre exacto de su permiso; `DELETE /zones/{zona}/custom_hostnames/{id}` (baja de h): el cuerpo de la
  respuesta y el código para un id que ya no existe (el workflow acepta 2xx o 404 y no lee el cuerpo).
- Chatwoot CE: alcance del token de Platform App; `GET/DELETE /accounts/{id}` y `/users/{id}`; `PATCH` de `status`.
- Resend: `POST /api-keys` con `permission: sending_access` + `domain_id`; cabecera `Idempotency-Key` en `/emails`.
- `odoo-info` ya no usa JSON-2: el host lee la base por `psql` en el contenedor `odoo-db` (verificado en la VM de ensayo).
- Que Coolify no inyecte en los contenedores las variables que no usa el compose (`WP_ADMIN_PASSWORD`, `ODOO_ADMIN_PASSWORD`,
  `ODOO_API_KEY` quedan en Coolify solo como copia).
- WooCommerce/Chatwoot: cabeceras `X-WC-Webhook-*` y `X-Chatwoot-Delivery`; el *ping* sin firma que manda WooCommerce al
  crear el webhook hoy recibe 404/401 (lo resuelve `bridge.webhooks` del prompt 10, hoy `skipped`).

## Supuestos (decisiones conservadoras que los documentos no zanjan)

1. **Nadie crea todavía la suscripción en Flow** (`subscription/create` necesita `plans.flow_plan_id`, dato comercial sin
   decidir). R, b, e y g operan sobre `subscriptions.flow_subscription_id` cuando existe; si no, omiten el paso de Flow
   (`skipped`) o dejan el crédito pendiente, y R lo reporta a diario.
2. **Precio 0 = sin decidir**: un complemento a precio 0 no se vende (422); un cambio de plan con suscripción en Flow y sin
   `flow_plan_id` del plan destino se rechaza (409). Ningún monto está en los workflows.
3. **Mensualidad de complementos**: se cobra el primer periodo con `payment/create`; la recurrencia
   (`subscription/addItem`, NO VERIFICADO) queda pendiente hasta tener suscripciones en Flow.
4. **Dunning**: nunca suspende ante la duda (Flow caído → reintento; factura en estado desconocido → aviso y no suspende);
   solo reactiva lo que suspendió el propio dunning, nunca un tenant cancelado ni una suspensión del admin. El pago de un
   tenant cancelado o borrado deja la factura pagada, no reactiva nada y avisa al admin (`dunning.paid_late`, una sola vez
   por pago). El aviso de cobro no lleva enlaces de Flow, solo `portal_url`. La notificación de Flow de un cobro rechazado
   no dispara el dunning: lo dispara R con `invoice/getOverdue`.
5. **Trial**: "uso" = último login de un usuario interno de Odoo dentro de la prueba (4-2). Con uso y sin pago al vencer no
   se hiberna (lo cobrará Flow cuando exista la suscripción) y queda en el informe de R. La suscripción no cambia al
   hibernar. Una prueba hibernada solo programa el aviso al admin y el borrado (no hay exportación que recordar). Despertar
   es solo a pedido del portal (`interno/despertar`); un pago no despierta solo. Y solo si alguien va a cobrar (pago real,
   suscripción `active` o tarjeta con suscripción en Flow); si no, 402 `pago_requerido`: mientras no existan las
   suscripciones en Flow, despertar exige un pago. Se eligió rechazar antes que programar un `trial_check` nuevo porque
   ese camino reabría el mismo hueco (con login, «uso sin pago» no hiberna) y repetía la clave de la hibernación.
6. **Referidos**: crédito del referidor solo si sigue activo o suspendido; sin cupón o sin suscripción en Flow no se le
   promete nada al cliente (aviso al admin para aplicarlo a mano y marcarlo `applied`).
7. **Plantilla**: la versión que renderiza el host es la de su checkout (`render` recibe 4 argumentos); actualizar ese
   checkout al tag del rollout es parte de crear el rollout. Sin vuelta atrás automática: volver = rollout nuevo con la
   versión anterior. Creación y aprobación por SQL (VPN); el Form Trigger de 4-10 no está en la lista corta de nodos. Las
   acciones `rollout_batch` cuelgan del tenant interno (el esquema exige un tenant).
8. **Bajar de plan** no achica el disco (el host no lo soporta) y detiene, no borra, la cuenta de Chatwoot; el uso
   (usuarios de Odoo y disco) tiene que caber o se rechaza con los motivos. Sin fin de periodo conocido se aplica en el
   siguiente tick.
9. **Dominio propio**: `www.<dominio>` (3-8), nunca de la zona propia; verificación hasta ~72 h con backoff (80 intentos).
   Almacenamiento extra en unidades de `complementos.yml` (`unidad_gib`); el máximo lo fija el host (`EXTRA_MAX`).
10. **Control diario**: se muestrea el servidor que responde en `ops_dispatch_url` y, con el ruteo por servidor encendido,
    cada dedicado con ruteo por su propio despachador (su copia `zz-metricas@<servidor>`); k descalifica los servidores sin
    muestra fresca. Sin credencial de lectura de R2/analytics, el uso de R2
    no se mide. La purga de prospectos (`purge_after`) no está en ningún workflow todavía.
11. **Puente**: la cola es `webhook_events` en `received` (las tablas `bridge.*` las diseña el prompt 10). Firma mala →
    `rejected` sin cuerpo; tenant inexistente, inactivo o forma inválida (incluido un timestamp de Chatwoot fuera de
    ±5 min) → 404 sin registrar nada. La URL lleva el `webhookId` del nodo como primer segmento (n8n lo antepone a las
    rutas con parámetros; verificado en el código de 2.41.5).
12. **Secretos de un tenant ya desplegado**: si falta una clave en el depósito y el servicio ya arrancó, `secrets.create`
    falla para revisión manual en vez de generar otra (pisaría una contraseña en uso).
