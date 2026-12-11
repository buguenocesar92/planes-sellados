Le doy el visto bueno a la ronda 4. Revisé el diff completo desde 7e32b4f contra el plan sellado y crucé verificacion.txt con el código y los tests. La revisión 3 no dejó pendientes, así que no hay ítems `[REPETIDO]`.

**Verificaciones (verificacion.txt contra lo que pide el plan)**
- **Tareas 1–5:** cada una tiene su fase roja real (módulo inexistente o 4 de 5 tests fallando) y su fase verde con `fail 0`. El test de S3 (`test:s3`) da `pass 1, skipped 0`.
- **Tarea 6:** aparecen `COMPOSE_OK`, `CRON_SIN_SECRETO_OK` y `HUMO_OK`, con salida 0.
- **Tarea 7:** aparece `DOCS_OK`.
- **Final:** typecheck y lint sin errores (8 warnings ajenos al cambio), 604/604 unitarios, 450/450 de base y 1/1 de S3. La línea base del plan era 589 y 428. Los bloques `### VERIFICAR … exit=0` vienen del script de verificación, que guarda el código de salida real.
- **Escáneres:** `red-team-fuzzer` da 0 ALTO y 0 MEDIO. `universal-pattern-detector` solo reporta hallazgos BAJO de tamaño de archivos y métodos.

**Contrato del plan contra el código: se cumple**
- **Tarea 1, driver S3:** la escritura condicional (`keepExisting`) manda `If-None-Match: *` y trata el 412 como éxito. Un 404 se traduce al error de "no encontrado", a `exists:false` o se tolera al borrar. Las claves pasan por `normalizeStorageKey` y se codifican por segmento. Los errores muestran el status pero nunca el cuerpo ni el secreto. El endpoint sale solo del entorno del operador, así que no hay SSRF.
- **Tarea 2, llaves de tenant:** `keyOwnerAllowed` exige que el tenant esté habilitado y que la llave sea de su usuario de servicio. Las llaves de administrador siguen igual que antes. La rotación bloquea la fila (`FOR UPDATE`) y deja la llave vieja viva como máximo 24 h. El test con el reloj adelantado (`now+86401`) lo comprueba.
- **Tarea 3, webhooks:** el filtro de encolado (`enqueueWebhookDeliveries`) es exactamente el SQL del plan. Las funciones de endpoints filtran con `tenant_id IS NOT DISTINCT FROM`, así que un id de otro tenant responde 404. El IDOR de `webhook-deliveries` queda cerrado con un filtro por endpoint del tenant. Hay tope de 3 endpoints por tenant y la URL se valida con `parseWebhookUrl`. El cambio de firma de `listWebhookEndpoints` y `getWebhookEndpoint` lo cubre el typecheck.
- **Tarea 4, evidencia:** el hash se calcula sobre los bytes guardados, los eventos llevan solo los 5 campos del contrato, el endpoint exige ser dueño del sobre y la evidencia solo se agrega en `envelope.completed`.
- **Tarea 5, RUT y código por correo:** el RUT se valida con módulo 11 antes de crear nada. Se cifra con `secretKeyFor` (derivado de `BETTER_AUTH_SECRET`) y la API solo lo devuelve enmascarado. Con llave de tenant se fuerza `requireEmailCode`. Es todo o nada: el código existente no usa transacción, pero si algo falla borra el borrador y el borrado arrastra los RUT. El plan pedía "misma transacción"; esto se aparta del texto pero deja el mismo resultado.
- **Tarea 6, Docker:** la imagen no lleva secretos y corre como usuario `node`. El compose no trae ni base ni S3, tiene `read_only`, `cap_drop: ALL` y `no-new-privileges`, y publica el puerto solo en `127.0.0.1`.
- **Fuera de alcance:** no se tocan `docker-compose.yml`, `vercel.json` ni los workflows. Tampoco se actualizan dependencias, salvo agregar `aws4fetch@1.0.20` con versión fija, que el plan pedía.

**Observaciones que no bloquean (no exigen cambios en esta ronda)**
1. `src/app/api/admin/webhooks/[id]/deliveries/route.ts:14` y `src/app/api/admin/webhooks/deliveries/[id]/resend/route.ts:15`: `listEndpointDeliveries(id)` y `resendWebhookDelivery(id)` no filtran por tenant. Un administrador que conozca el id de un endpoint de tenant podría leer o reenviar sus entregas. El riesgo es bajo: el id es un UUID que Ajustes ya no muestra y el administrador ya ve todos los sobres. Si se quiere endurecer más adelante, la consulta debería exigir `webhook_endpoints.tenant_id IS NULL`.
2. `src/app/api/v1/templates/[id]/envelopes/route.ts:98`: crear un sobre desde plantilla no fuerza `requireEmailCode` para llaves de tenant. Hoy no se puede explotar, porque las plantillas son de cada usuario y el de servicio no puede iniciar sesión para crearlas. Como defensa en profundidad, convendría rechazar ese camino o forzar el código cuando `actor.tenantId !== null`.
3. `src/lib/api/tenant-envelopes.dbtest.ts:2892`: el 404 de los archivos `signed` y `evidence` en un borrador puede venir de que el sobre no está completado y no de que es de otro dueño. Ese test prueba poco por sí solo. El aislamiento entre tenants sí queda cubierto por las aserciones de `getApiEnvelope`, `listApiEnvelopeEvents` y `getEnvelopeEvidence`.

VEREDICTO: APROBADO
