# BLOQUEADO: 1c/1d sin confirmar (1c refutado en el código de Mautic 7.2.1)

10-dic-2026. Constructor Sonnet. Fuente: código de Mautic en el tag `7.2.1` (commit `8cbb7ef874d52a411ae5a884f979acf6cc320181`,
https://github.com/mautic/mautic/tree/7.2.1), clon parcial fuera del repo.

## Lo que bloquea (1c, primera parte)

**Registrar un DNC no actualiza `leads.date_modified`.** Por eso, la consulta del plan
(`where[0][col]=date_modified`, `gte`, inicio de la ventana) no devuelve los contactos que solo se dieron de baja.
El workflow no fallaría, pero tampoco enviaría avisos.

- `app/bundles/LeadBundle/Entity/Lead.php:53`: `class Lead ... implements ... SkipModifiedInterface`.
- `app/bundles/LeadBundle/Entity/Lead.php:1925-1937`: `shouldSkipSettingModifiedProperties()` descarta los cambios
  `dnc_channel_status` y `manipulator`. El comentario dice: «Do not update modified_by and date_modified fields if only DNC
  or manipulator was changed».
- `app/bundles/CoreBundle/Model/FormModel.php:269-271`: si la entidad es `SkipModifiedInterface` y
  `shouldSkipSettingModifiedProperties()` es verdadero, `setTimestamps` retorna sin tocar `dateModified`.
- `app/bundles/CoreBundle/Model/FormModel.php:280`: además, `setModifiedData` solo asigna `dateModified` cuando
  está vacío. Una edición de un contacto existente tampoco lo mueve por esta vía.
- `app/bundles/LeadBundle/Model/DoNotContact.php:76-126`: `addDncForContact` (baja por enlace o manual) llama
  `leadModel->saveEntity($contact)`, que termina en el `FormModel::saveEntity` de arriba.

Con esto, la cadena exacta de la Tarea 2 y el test del kit, que fija `where[0][col]` = `date_modified`, no pueden
cumplir el objetivo del workflow. No se commitea la Tarea 2. Las Tareas 3 y 4 no se ejecutan.

## Lo que sí quedó confirmado (sirve para replanificar)

- **1a, `where`:** `FetchCommonApiController.php:220-221,253-259` lee `where[]` de la query.
  `CommonRepository.php:1007-1030` (`validateWhereClause`) exige `col`, `expr` y `val`. En
  `CommonRepository.php:1610-1700` (`buildWhereClauseFromArray`), `gte` pasa `val` como parámetro de Doctrine, y una
  columna sin punto recibe el alias `l.`. `convertOrmPropertiesToColumns` (`CommonRepository.php:1842-1862`) convierte
  `dateModified` en `date_modified`.
- **1a, paginación:** `FetchCommonApiController.php:198-209` define `start`, `limit` (por defecto
  `default_pagelimit`), `orderBy` con alias y `orderByDir` (por defecto `ASC`). `CommonRepository.php:1367-1376`
  aplica `setFirstResult`/`setMaxResults`. No vi un tope de `limit` en este camino.
- **1b, forma de la respuesta:** `FetchCommonApiController.php:235-240` devuelve `{"total": N, "contacts": ...}`.
  `LeadRepository.php:577-590` (`indexBy($alias, 'l.id')`) indexa el resultado por id, así que `contacts` es un
  objeto `{"<id>": {...}}`. No comprobé que la lista vacía se serialice como `[]`.
- **1c, segunda parte:** el listado usa los mismos grupos de serialización que el detalle
  (`LeadApiController.php:88`: `leadDetails`, `doNotContactList`, …). Con `minimal`, `FetchCommonApiController.php:192-196`
  cambia `leadDetails` a `leadList` y se pierde `doNotContact`. `Lead.php:505-525` pone `doNotContact` en `leadDetails`.
  `DoNotContact.php:98-117` incluye en `doNotContactList` los campos `id`, `dateAdded`, `reason`, `comments`,
  `channel` y `channelId`. Nombres en camelCase por `IdenticalPropertyNamingStrategy` (`app/config/config.php:314-317`).
  Fecha: `app/config/config.php:281-286` usa JMS `datetime` con `default_format: 'c'` (ISO 8601 con offset) y
  `default_timezone: 'UTC'`, así que corresponde `DateTime.fromISO(d.dateAdded)`. Motivos en `DoNotContact.php:17-32`:
  `UNSUBSCRIBED = 1`, `BOUNCED = 2`, `MANUAL = 3`.
- **1d, zona horaria:** `val` llega tal cual como parámetro de Doctrine (`CommonRepository.php`, caso `default`
  de `buildWhereClauseFromArray`), sin conversión de zona. `app/config/config.php:204` registra
  `UTCDateTimeType` para `datetime`, así que las columnas se guardan en UTC. La comparación es en UTC, tal cual.

## Alternativas para el arquitecto (no construidas, no confirmadas del todo)

1. **Webhook de Mautic:** `LeadEvents.php:143-150` (`mautic.lead_channel_subscription_changed`, «dispatched when a
   lead's DNC status changes»), registrado en `LeadBundle/EventListener/WebhookSubscriber.php:35,87,206`. El aviso
   pasaría a `clase: evento`. Falta confirmar si el webhook de Mautic 7.2.1 permite una cabecera propia o Basic Auth en
   la URL (regla de webhooks del carril). Si no lo permite, esta vía queda descartada.
2. **Sondeo sobre la DNC:** listar los contactos con baja usando el filtro `search` de la API (comandos de búsqueda de
   `LeadRepository`, ver alrededor de `LeadRepository.php:957`, que consulta `lead_donotcontact`) y filtrar
   `dateAdded` en la ventana dentro de n8n. Cambia el `where` que fija el test del kit. Requiere replanificar y
   confirmar la sintaxis de búsqueda.

Ambas alternativas cambian el test literal o `kit.json`, así que requieren un plan nuevo.
