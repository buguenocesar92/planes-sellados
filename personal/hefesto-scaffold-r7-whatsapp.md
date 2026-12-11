# hefesto-scaffold · r7-whatsapp

**Qué:** módulo de WhatsApp transaccional para los sistemas que nazcan del scaffold de Hefesto.
**Rama:** `feature/r7-whatsapp-spec` (worktree `~/ai-worktrees/hefesto-r7-whatsapp`).
**Estado:** revisión del arquitecto APROBADA (ronda 4). Sin push, PR ni merge: el plan los deja fuera de alcance.

## Qué trae

- `config/whatsapp.php`: apagado por defecto (`WHATSAPP_ENABLED=false`). Cada negocio lo enciende con su cuenta de Meta y su número; el token y el app secret viven en `.env`.
- `App\WhatsApp\WhatsAppNotifier` + `App\WhatsApp\WhatsAppChannel`: cualquier notificación de Laravel sale por WhatsApp con una clave de idempotencia (la misma clave no manda dos veces).
- Consentimiento demostrable (`whatsapp_consents`): finalidad, base de licitud, origen, texto aceptado y su hash, IP con hash. Sin consentimiento vigente no se manda nada; la fila queda como traza (`blocked_no_consent`) sin número ni parámetros.
- Un solo consentimiento vigente por número, garantizado por la base: marca de vigencia (`active_phone_hash`) con índice único, que el modelo calcula y nadie puede elegir.
- El número y los parámetros van cifrados (`EncryptedSeguro`); el job lleva sólo el id de la fila y el seudónimo es lo que viaja en la cola y en el webhook.
- Driver intercambiable (Strategy): `meta` (Cloud API de Meta, host fijo en el código) o `fake` (desarrollo y pruebas).
- Webhook de Meta firmado (`X-Hub-Signature-256`): estados del proveedor (un `failed` es terminal) y baja por WhatsApp (`BAJA`, `STOP`, `NO`, `CANCELAR`).
- Retención: `whatsapp:purgar` borra número y parámetros de los avisos cerrados (180 días por omisión) y deja la fila para trazabilidad. El consentimiento no se purga.

## Rondas de corrección

| Ronda | Qué pidió | Qué se hizo |
| --- | --- | --- |
| 1 (compuertas) | La corrida final de Pest y el Pint de `bootstrap` salían en rojo | El provider de WhatsApp iba después del panel y rompía el ancla del aplicador de Inertia (se movió antes); Pint miraba la caché que genera Laravel (`pint.json` la excluye) |
| 2 | Consentimientos duplicados en PostgreSQL; un `failed` que se podía borrar; parámetros no textuales | Marca de vigencia con índice único, la baja cierra todas las filas vivas, `failed` es terminal y el catálogo valida que cada valor sea texto |
| 3 | Avisos atascados en `sending` si el driver revienta; marca de vigencia asignable a mano | La excepción devuelve el aviso a la cola y `failed()` lo cierra al agotar los intentos; la marca la calcula siempre el modelo |

## Verificación

- Suite final: 735 pasadas, 23 saltadas, 1 riesgosa (de un test del generador, ajena a WhatsApp), 0 fallidas.
- PHPStan nivel 8: `[OK] No errors`.
- Pint `--test`: sin archivos a corregir.
- `red-team-fuzzer`: 0 altos, 0 medios. `universal-pattern-detector`: 0 altos, 0 medios, 4 bajos de estilo (dos métodos largos, el `match` del driver — que es el Strategy que pide el plan — y una lista larga de parámetros en un helper privado).

## Fuera de alcance (para otra vuelta)

Pantallas (casilla de opt-in, panel de consentimientos y mensajes), marketing, autenticación, drivers de BSP, sincronización de plantillas con Meta, purga del consentimiento tras la baja, integración con Calify/pedidos/R9.
