# Servicios gestionados — datos personales y derechos ARCOP en el nivel «a pedido» (18 kits + Odoo Community)

Fecha de consulta: **2026-11-30**. Complementa §5.2 y §8.2 de
`docs/superpowers/specs/2026-11-30-servicios-gestionados-design.md` (rama `servicios-gestionados` de hefesto-scaffold).
Informe hermano (nivel «catálogo»): `servicios-gestionados-datos-personales-catalogo-20261130.md`.

## Método y límites

- Fuentes: solo documentación oficial o repositorio oficial upstream. Sin blogs ni memoria.
- Marcas: **[V-doc]** = leído en la documentación oficial; **[V-cód]** = leído en el código del repositorio oficial;
  **[D]** = deducción mía a partir de lo anterior; **sin verificar** = no encontré o no leí fuente oficial.
- **Rama leída:** la **rama por omisión de cada repositorio hoy**, no la etiqueta de la versión fijada en §5.2, con
  dos excepciones leídas en la rama de la versión: **Mailu (`2024.06`)** y **Odoo (`19.0`)**. Mautic se leyó en `7.x`,
  que es su rama por omisión y coincide con la serie del kit (no con la etiqueta 7.2.3). `taller-odoo` fija 18.0: no
  se leyó esa rama. Antes de escribir un conector hay que repetir la lectura sobre la etiqueta exacta.
- No se leyó ningún compose ni configuración de los kits locales (no los ubiqué en disco sin búsqueda profunda): lo
  que el kit activa o desactiva (API de Mailu, servicios web de Moodle, etc.) queda **sin verificar**.
- No se levantó ninguna instancia: «automatizable» significa «existe el mecanismo», no «lo ejecuté».
- Las páginas largas se leyeron con una herramienta que resume; donde el dato salió de un resumen y no de la cita
  literal lo trato como [V-doc] solo si el resumen citó la frase.
- Veredictos: las clases de §8.2.1 («automatizable por API», «supresión solo por CLI», «manual documentado», «sin
  titular identificable», «sin vía de supresión»). Cuando un producto cae en dos clases según el tipo de dato, lo digo.

## Tabla resumen

| Proyecto | Datos personales | Exportar | Suprimir | API/CLI | Veredicto |
|---|---|---|---|---|---|
| Moodle | Alumnos y docentes: perfil, entregas, notas, foros, mensajes, bitácora | Solicitud de exportación (zip) creada por el titular **o por el encargado de privacidad en su nombre** | Solicitud de borrado: cada componente borra lo suyo y al final `delete_user`, que **deja la fila marcada `deleted=1`** con el correo dentro del nombre de usuario; foros quedan como «Deleted user» | Sí: servicios web `tool_dataprivacy_*` | Automatizable por API (con rastro declarado) |
| Discourse | Usuarios: correo, nombre, IP, perfil; publicaciones y mensajes | `POST /export_csv/export_entity.json` con `entity=user_archive`; un admin puede pedir el de otro (`args[export_user_id]`) | `DELETE /admin/users/{id}.json` (real, con `delete_posts`) o `PUT /admin/users/{id}/anonymize.json`; queda una entrada en la bitácora de staff con usuario, nombre e IP | Sí | Automatizable por API |
| Mailu + Rspamd | Buzones (todo el correo), alias, reenvíos, respuestas automáticas, tokens con IP; historial de Rspamd | Configuración: CLI `config-export`. **Buzón: sin vía administrativa documentada** (IMAP del titular) | `DELETE /api/v1/user/{email}` o CLI `user-delete -r` borran la cuenta; **el correo y los contactos del webmail quedan en disco** | Sí para la cuenta; no para el buzón | Manual documentado (cuenta por API, buzón a mano) |
| Appsmith CE | Usuarios (nombre, correo), aplicaciones, credenciales de fuentes de datos | Exportar aplicación (JSON); nada por persona | **Sin borrado de usuario en CE**: ni endpoint ni servicio; petición abierta en el repositorio | No | **Sin vía de supresión** |
| Baserow | Usuarios; filas con cualquier dato de terceros; comentarios e historial | Exportación por espacio de trabajo (`/api/workspaces/{id}/export/async/`); nada por persona | `DELETE /api/admin/users/{id}/` (real, sin licencia); autoservicio con 30 días de gracia; comentarios y cambios quedan atribuidos | Sí (JWT de administrador) | Automatizable por API (cuentas); filas: sin verificar |
| pretix | Compradores y asistentes: correo, teléfono, dirección de facturación, respuestas; cuentas de cliente | API de pedidos con filtro `email`; trituradora exporta por evento | Cuenta de cliente: `POST …/customers/{id}/anonymize/`. **Pedidos: solo se borran en modo prueba**; la trituradora es por evento completo, terminado y con la tienda cerrada | Parcial | **Sin vía de supresión por persona en pedidos**; cuentas de cliente automatizable (anonimiza) |
| Node-RED | Usuarios del editor en el archivo de ajustes (usuario + hash); lo que los flujos del cliente guarden | No aplica | Editar el archivo de ajustes | No (para usuarios) | Sin titular identificable (con condición) |
| Formbricks (AGPL) | Usuarios; respuestas (contenido libre, metadatos); **contactos identificados solo en `ee/`** | `GET /api/v1/management/responses?surveyId=` | `DELETE /api/v1/management/responses/{id}` (real). Cuenta: solo el titular desde la interfaz | Parcial (respuestas sí, usuarios no, contactos requieren licencia) | Manual documentado |
| Mautic | Contactos (campos libres, IP, actividad, correos), usuarios | `GET /api/contacts/ID`, `/contacts/ID/activity`, búsqueda con `search` | `DELETE /api/contacts/ID/delete` y por lote; **la bitácora de auditoría conserva el identificador principal (nombre o correo) del borrado** | Sí | Automatizable por API (con rastro declarado) |
| Langfuse | Miembros (nombre, correo); trazas con `userId` y contenido de prompts | API pública de observaciones; sin exportación por persona | Trazas: `DELETE /api/public/traces` (asíncrono, ~15 min, sin confirmación). Cuenta: solo el titular, o SQL documentado por upstream. Retención automática = Enterprise | Parcial | Automatizable por API (trazas); cuentas manual documentado |
| SigNoz | Usuarios (nombre, correo); telemetría con lo que las aplicaciones envíen | `POST /api/v1/export_raw_data` (no por persona) | **`DELETE /api/v2/users/{id}` es borrado lógico** («for now we are only soft deleting users») | Sí, pero no borra | **Sin vía de supresión** (cuentas); telemetría sin titular indexado |
| OpenProject CE | Usuarios; paquetes de trabajo, comentarios, horas | Sin exportación por persona | `DELETE /api/v3/users/{id}` (permanente, exige el ajuste `users_deletable_by_admin`); actividad, horas y presupuestos quedan como «Deleted user» | Sí | Automatizable por API (supresión); exportar sin vía |
| Infisical | Usuarios (correo, nombre), sesiones, MFA; secretos del cliente | Sin exportación por persona | `DELETE /api/v1/admin/user-management/users/{userId}` (real, administrador de servidor) | Sí | Automatizable por API (supresión); exportar sin vía |
| LibreTranslate | Sin cuentas; claves de API sin identidad; sugerencias si se activan | No aplica | `ltmanage keys remove <clave>` | CLI para claves | Sin titular identificable (con condición) |
| rclone + Authelia | Authelia: usuarios en archivo (correo, nombre, grupos), TOTP, llaves, **bitácora de autenticación con usuario e IP**. rclone: credenciales del remoto | CLI `authelia storage user totp export`, `webauthn export`, `identifiers export` | CLI `totp delete`, `webauthn delete`; la cuenta se quita editando el archivo; **la bitácora de autenticación no tiene comando de borrado** | Parcial (CLI) | Manual documentado; bitácora sin vía |
| Coolify | Usuarios (nombre, correo), equipos, llaves SSH, auditoría | API de equipos y miembros (lectura) | Solo el titular desde su perfil; la auditoría se anonimiza al borrar | No para usuarios | Manual documentado |
| Odoo Community 19.0 | Contactos (`res.partner`), usuarios, empleados, mensajes, facturas | Asistente «Privacy Lookup» (busca por nombre y correo en todos los modelos); exportación de listas | Privacy Lookup archiva o borra registro por registro; **bloqueado si el contacto tiene asientos contables** o un usuario activo | Parcial (`/json/2`; disponibilidad en Community sin verificar) | Manual documentado (con contabilidad: solo archivar) |

---

## 1. Moodle 5.3.1 (`academia`, `academia-moodle-supabase`)

Rama leída: `main` (por omisión), no la etiqueta 5.3.1.

1. **Datos:** alumnos y docentes: perfil, campos extra, matrículas, entregas, calificaciones (con historial),
   mensajes, foros, etiquetas, preferencias, tokens [V-cód, tablas que limpia `delete_user`]. Es el servicio con más
   datos de terceros del nivel, y con menores de edad si el cliente es un colegio [D].
2. **Acceso/portabilidad:** herramienta «Data privacy»: el titular va a su perfil → «Data requests» → «New request»
   → «Export all of my personal data» [V-doc]. **El encargado de privacidad o un administrador pueden crearla en
   nombre del usuario** («The privacy officer can then make a data request on behalf of a user») [V-doc]. La
   descarga caduca por omisión a la semana [V-doc]. Formato del archivo: **sin verificar** (la página solo dice
   «a copy of all of their personal data»).
3. **Supresión:** solicitud «Delete all of my personal data»; aprobada, la tarea llama a
   `delete_data_for_user` de cada componente y luego a `delete_user` [V-cód]. Rastros:
   - `delete_user` **no borra la fila**: pone `deleted = 1`, `username = <correo>.<marca de tiempo>` («Remember it
     just in case»), `email = md5(username)`, limpia `idnumber` y foto [V-cód]. No toca nombre ni apellido en esa
     función [V-cód]; si algún proveedor de privacidad los limpia antes: **sin verificar**.
   - Las calificaciones se borran pero «backup is kept in grade_grades_history table» [V-cód].
   - El evento `user_deleted` lleva usuario, correo e `idnumber` originales en `other` [V-cód]; si eso queda en la
     bitácora estándar y por cuánto tiempo: **sin verificar**.
   - Foros: «the posts are removed with a comment that the content is no longer available» y el nombre pasa a
     «Deleted user»; tareas: «any files related to those submissions are NOT deleted» [V-doc].
   - No se puede borrar a un administrador local [V-cód].
4. **API/CLI:** sí. Servicios web `tool_dataprivacy_create_data_request` (parámetros `type` 1 = exportar, 2 = borrar,
   y `foruserid`), `tool_dataprivacy_approve_data_request`, `tool_dataprivacy_get_data_requests`,
   `tool_dataprivacy_get_users` [V-cód]. Existe también `core_user_delete_users` (capacidad `moodle/user:delete`),
   que solo llama a `delete_user` sin pasar por los proveedores de privacidad [V-cód]: no es el camino correcto.
   Descarga del zip por token de servicio web: **sin verificar**. No hay CLI en `tool/dataprivacy` (no encontré el
   directorio `cli`; la consulta falló, **sin verificar**).
5. **Veredicto:** automatizable por API, con rastro declarado (fila marcada, historial de notas).

URLs: https://docs.moodle.org/en/Data_privacy ·
https://github.com/moodle/moodle/blob/main/public/admin/tool/dataprivacy/db/services.php ·
https://github.com/moodle/moodle/blob/main/public/admin/tool/dataprivacy/classes/external/create_data_request.php ·
https://github.com/moodle/moodle/blob/main/public/admin/tool/dataprivacy/classes/task/process_data_request_task.php ·
https://github.com/moodle/moodle/blob/main/public/lib/moodlelib.php (`delete_user`) ·
https://github.com/moodle/moodle/blob/main/public/user/externallib.php

## 2. Discourse 2026.11.0 (`comunidad-discourse`)

Rama leída: `main` (por omisión).

1. **Datos:** usuarios (correo principal y secundarios, nombre, fecha de nacimiento, título, avatar, IP actual y de
   registro, perfil con ubicación, sitio y biografía, cuentas asociadas de SSO/OAuth, segundos factores)
   [V-cód, campos que limpia `UserAnonymizer`]; publicaciones y mensajes privados.
2. **Acceso/portabilidad:** `POST /export_csv/export_entity.json` con `entity=user_archive`. Sin
   `args[export_user_id]` exporta al usuario en sesión; **con él, un administrador exporta a otro** (`can_export_entity?`
   devuelve verdadero para admin; un moderador no puede pedir el archivo de un tercero) [V-cód]. Es un trabajo en
   segundo plano; `GET …/latest_user_archive` devuelve el último [V-cód]. Límite de una exportación diaria por
   usuario, que no aplica al admin [V-cód]. Esta ruta **no aparece en la especificación OpenAPI oficial** [V-cód]:
   contrato no documentado.
3. **Supresión:** dos vías, ambas en la API documentada [V-cód, `openapi.json`]:
   - `DELETE /admin/users/{id}.json` con `delete_posts`, `block_email`, `block_urls`, `block_ip`: borrado real
     (`user.destroy`). Sin `delete_posts` falla si el usuario tiene publicaciones (`PostsExistError`) [V-cód].
   - `PUT /admin/users/{id}/anonymize.json`: cambia usuario a `anonNNNN`, correo a `…@anonymized.invalid`, borra
     nombre, nacimiento, título, avatar, perfil, cuentas asociadas, claves y segundos factores; IP solo si se pasa
     `anonymize_ip`; conserva las publicaciones [V-cód].
   - Rastros: el borrado deja una entrada en la bitácora de staff con `id`, `username`, `name`, fechas y la IP del
     borrado (`USER_FIELDS` + `ip_address`) [V-cód]. Con `block_email` o `block_ip` el correo y la IP quedan en las
     listas de bloqueo [V-cód]: **no usarlos en una supresión ARCOP**. La anonimización solo guarda el correo y
     usuario previos si `log_anonymizer_details` está activo [V-cód]. Citas del usuario dentro de publicaciones
     ajenas y respaldos: **sin verificar**.
4. **API/CLI:** sí (clave de API de administrador).
5. **Veredicto:** automatizable por API.

URLs: https://github.com/discourse/discourse/blob/main/app/controllers/export_csv_controller.rb ·
https://github.com/discourse/discourse/blob/main/lib/guardian.rb ·
https://github.com/discourse/discourse/blob/main/app/controllers/admin/users_controller.rb ·
https://github.com/discourse/discourse/blob/main/app/services/user_destroyer.rb ·
https://github.com/discourse/discourse/blob/main/app/services/user_anonymizer.rb ·
https://github.com/discourse/discourse/blob/main/app/services/staff_action_logger.rb ·
https://github.com/discourse/discourse_api_docs/blob/main/openapi.json

## 3. Mailu 2024.06 + Rspamd 4.3.1 (`correo-mailu`, `antispam-rspamd`)

Rama leída: **`2024.06` de Mailu (la del kit)**. Rspamd: solo documentación actual.

1. **Datos:** por usuario: dirección, hash, nombre visible, cuota, reenvío con destinos, respuesta automática (asunto,
   cuerpo, fechas), ajustes de spam, tokens (con IP autorizada), cuentas externas a recoger (`fetch`), alias [V-cód].
   Más **todo el correo del buzón**, con datos de cualquier tercero que escriba [D]. Rspamd guarda historial en Redis:
   la documentación solo detalla el asunto (ofuscable con `subject_privacy`), 200 filas por omisión y **sin caducidad
   por omisión** («keys are kept indefinitely unless this option is set») [V-doc]; remitente, destinatario e IP en el
   historial: **sin verificar**.
2. **Acceso/portabilidad:** configuración: CLI `flask mailu config-export` (YAML o JSON, filtrable) [V-doc];
   `GET /api/v1/user/{email}` [V-cód]. **Exportar un buzón: no hay vía administrativa documentada**; el titular puede
   descargarlo por IMAP [D]. Herramientas de Dovecot dentro del contenedor: **sin verificar**.
3. **Supresión:** `DELETE /api/v1/user/{email}` hace `db.session.delete` [V-cód]. CLI `user-delete`: «the user is
   only deactivated by default»; con `-r` borra de verdad [V-doc, V-cód]. **Rastro grave y documentado:** «mailu does
   not remove user-data (emails and webmail contacts) when a user is deleted» [V-doc]: el buzón queda en el volumen
   y hay que eliminarlo a mano. Registros de los servicios de correo e historial de Rspamd: **sin verificar** (no
   encontré en la documentación un reinicio del historial).
4. **API/CLI:** sí para la cuenta. API REST con `API=true`, `WEB_API` y `API_TOKEN`; Swagger en
   `/api/v1/swagger.json`; «Anything that can be configured via the Mailu web administration interface, can also be
   configured via the API» [V-doc]. No para el contenido del buzón.
5. **Veredicto:** manual documentado. La cuenta es automatizable por API; la supresión real exige además borrar el
   directorio del buzón, fuera de API y CLI.

URLs: https://mailu.io/2024.06/cli.html · https://mailu.io/2024.06/api.html ·
https://github.com/Mailu/Mailu/blob/2024.06/core/admin/mailu/api/v1/user.py ·
https://github.com/Mailu/Mailu/blob/2024.06/core/admin/mailu/manage.py ·
https://github.com/Mailu/Mailu/blob/2024.06/core/admin/mailu/models.py ·
https://docs.rspamd.com/modules/history_redis/

## 4. Appsmith CE 2.7.2 (`apps-internas-appsmith`)

Rama leída: `release` (por omisión).

1. **Datos:** usuarios (nombre, correo, hash, origen de acceso, espacios de trabajo, foto) [V-cód]; aplicaciones y
   credenciales de las fuentes de datos del cliente. Los datos de terceros viven en las bases que la aplicación
   consulta, no en Appsmith [D].
2. **Acceso/portabilidad:** `GET /api/v1/users/me` (solo el propio) y exportación de una aplicación
   (`GET …/applications/export/{id}`) [V-cód]. Nada por persona.
3. **Supresión:** **no existe en CE.** El controlador de usuarios CE no tiene ningún `DELETE` de cuenta (solo
   `DELETE /photo`) y la interfaz de servicio `UserServiceCE` no declara ningún método de borrado [V-cód]. La
   documentación dice «Deactivate or remove users from the instance» sin indicar edición [V-doc]; en el repositorio
   oficial la petición «Allow instance admins to manage users at the instance level» (#21205) sigue **abierta**
   [V-cód, estado del issue]. Lo que sí hay: `PUT /api/v1/users/leaveWorkspace/{id}` (salir de un espacio) [V-cód].
4. **API/CLI:** no.
5. **Veredicto:** **sin vía de supresión**. Entra en la categoría de Firmas, Analítica y Fider.

URLs: https://github.com/appsmithorg/appsmith/blob/release/app/server/appsmith-server/src/main/java/com/appsmith/server/controllers/ce/UserControllerCE.java ·
https://github.com/appsmithorg/appsmith/blob/release/app/server/appsmith-server/src/main/java/com/appsmith/server/services/ce/UserServiceCE.java ·
https://github.com/appsmithorg/appsmith/blob/release/app/server/appsmith-server/src/main/java/com/appsmith/server/domains/User.java ·
https://docs.appsmith.com/getting-started/setup/instance-configuration/user-management ·
https://github.com/appsmithorg/appsmith/issues/21205

## 5. Baserow 2.4.3 (`base-datos-baserow`)

Rama leída: `develop` (por omisión).

1. **Datos:** usuarios (nombre, correo); filas con cualquier dato de terceros que el cliente cargue; comentarios e
   historial de cambios atribuidos al usuario [V-doc].
2. **Acceso/portabilidad:** exportación de un espacio de trabajo completo
   (`/api/workspaces/{id}/export/async/`) [V-cód]. Por persona: no existe. Endpoints de filas para buscar a un
   tercero dentro de una tabla: **sin verificar** (no leí hoy la referencia de la API de filas).
3. **Supresión:** `DELETE /api/admin/users/{user_id}/` (`admin_delete_user`) ejecuta `user.delete()` [V-cód]. Está
   en `backend/src/baserow/api/admin/` (parte MIT), con permiso `IsAdminUser` y sin comprobación de licencia a la
   vista [V-cód]. Autoservicio: «My settings → Delete account», con 30 días de gracia configurables en autoalojado;
   se borran los espacios donde era único administrador y «comments and changes you made remain attributed to you»
   [V-doc]. Papelera e historial de filas (plazos y variables): **sin verificar** (no encontré las variables en
   `configuration.md`).
4. **API/CLI:** sí, con JWT de un usuario administrador (no con token de base de datos) [D a partir de
   `IsAdminUser`].
5. **Veredicto:** automatizable por API para cuentas. Para terceros dentro de las filas: sin verificar.

URLs: https://github.com/baserow/baserow/blob/develop/backend/src/baserow/api/admin/users/views.py ·
https://github.com/baserow/baserow/blob/develop/backend/src/baserow/core/admin/users/handler.py ·
https://github.com/baserow/baserow/blob/develop/backend/src/baserow/api/workspaces/urls.py ·
https://baserow.io/user-docs/delete-your-baserow-account

## 6. pretix 2026.9.3 (`eventos-pretix-supabase`)

Rama leída: `master` y documentación `dev`.

1. **Datos:** pedido: correo, teléfono, comentario, dirección de facturación (empresa, nombre, calle, ciudad, RUT o
   identificador tributario); posición: nombre y correo del asistente, dirección, respuestas a preguntas (pueden ser
   sensibles: dieta, salud) [V-doc]. Cuentas de cliente: correo, teléfono, nombre, notas [V-doc]. Lista de espera,
   información de pago, facturas [V-cód, trituradoras].
2. **Acceso/portabilidad:** `GET …/orders/?email=` («Only return orders created with the given email address») y
   `search` [V-doc]; `GET …/customers/?email=` [V-doc]. Trituradora: `POST …/shredders/export/` entrega un archivo
   por evento [V-doc].
3. **Supresión:**
   - Cuenta de cliente: `POST /api/v1/organizers/{org}/customers/{id}/anonymize/` — «Deletes personal data and
     disconnects from existing orders» [V-doc]. No hay `DELETE` [V-doc].
   - Pedido: `DELETE` «Works only if the order has `testmode` set to `true`» [V-doc, V-cód].
   - Trituradora de datos: **por evento completo, no por persona**; exige que el evento haya terminado y que la
     tienda esté cerrada [V-cód, `shred_constraints`]. Trituradoras: teléfonos, correos, lista de espera, datos de
     asistentes, direcciones de facturación, respuestas, facturas, entradas en caché, pago [V-cód]. «Unlike the user
     interface, the API will not force you to download tax-relevant data before you delete it» [V-doc].
   - Borrar a una persona de un evento vigente: `email`, `phone`, `comment` e `invoice_address` no están entre los
     campos de solo lectura del serializador de pedidos [V-cód], así que un `PATCH` que los vacíe es posible [D];
     no es un procedimiento documentado y no cubre asistentes ni respuestas. **Sin verificar**.
4. **API/CLI:** parcial.
5. **Veredicto:** **sin vía de supresión por persona en pedidos** (solo por evento terminado); cuentas de cliente:
   automatizable por API, y es anonimización. Las facturas se conservan por obligación tributaria [D].

URLs: https://docs.pretix.eu/dev/api/resources/shredders.html · https://docs.pretix.eu/dev/api/resources/customers.html ·
https://docs.pretix.eu/dev/api/resources/orders.html · https://github.com/pretix/pretix/blob/master/src/pretix/base/shredder.py ·
https://github.com/pretix/pretix/blob/master/src/pretix/api/views/order.py ·
https://github.com/pretix/pretix/blob/master/src/pretix/api/serializers/order.py

## 7. Node-RED 5.0.10 (`flujos-node-red`)

Rama leída: `master` (por omisión).

1. **Datos:** usuarios del editor definidos en el archivo de ajustes (`adminAuth`: usuario, hash bcrypt, permisos)
   o en un módulo propio [V-doc]. Credenciales de los nodos cifradas con `credentialSecret` [V-cód]. Todo lo demás
   es lo que los flujos del cliente procesen o guarden en contexto [D]. Auditoría en el registro: apagada por
   omisión (`audit: false`) [V-cód].
2. **Acceso/portabilidad:** no aplica: no hay base de usuarios.
3. **Supresión:** editar el archivo de ajustes; la guía no describe «any user database, UI, or API» de usuarios
   [V-doc, resumen]. Datos que los flujos hayan escrito (contexto persistente, archivos): fuera del producto.
4. **API/CLI:** no para usuarios.
5. **Veredicto:** sin titular identificable, con condición: auditoría apagada y la pyme responde por lo que sus
   flujos guarden. Con `adminAuth` de tipo `strategy` (OIDC) sigue habiendo lista de usuarios en el archivo [V-doc].

URLs: https://nodered.org/docs/user-guide/runtime/securing-node-red ·
https://github.com/node-red/node-red/blob/master/packages/node_modules/node-red/settings.js

## 8. Formbricks 6.2.3 (`formularios-formbricks`)

Rama leída: `main` (por omisión).

1. **Datos:** usuarios del panel; respuestas a encuestas (contenido libre, que puede incluir correo o salud);
   contactos identificados con atributos. Campos exactos del modelo de respuesta (metadatos, IP, agente):
   **sin verificar** (la lectura del esquema no devolvió contenido).
2. **Acceso/portabilidad:** `GET /api/v1/management/responses?surveyId=` y `GET …/responses/{id}` [V-cód]. Por
   persona: solo con contactos, y **toda la API de contactos vive en `modules/ee/` y comprueba
   `getIsContactsEnabled`** [V-cód]: con «solo funciones AGPL» (§5.2) no hay forma de buscar a un titular.
3. **Supresión:** `DELETE /api/v1/management/responses/{id}` → `prisma.response.delete` (real) [V-cód]; también
   `…/v3/responses/batch-delete` [V-cód, solo la ruta]. Archivos subidos en la respuesta: **sin verificar**.
   Cuenta de usuario: componente «Delete account» en el perfil del propio usuario [V-cód]; la API de usuarios de la
   organización solo expone `GET`, `POST` y `PATCH` [V-cód]. Borrado de la cuenta de otro por un administrador:
   **sin verificar** (no lo encontré).
4. **API/CLI:** parcial: respuestas sí; usuarios no; contactos solo con licencia.
5. **Veredicto:** manual documentado. Sin `ee/` las respuestas son anónimas salvo por su contenido: hay que
   localizarlas a mano y borrarlas por identificador.

URLs: https://github.com/formbricks/formbricks/blob/main/apps/web/app/api/v1/management/responses/%5BresponseId%5D/route.ts ·
https://github.com/formbricks/formbricks/blob/main/apps/web/app/api/v1/management/responses/route.ts ·
https://github.com/formbricks/formbricks/blob/main/apps/web/modules/ee/contacts/api/v1/management/contacts/%5BcontactId%5D/route.ts ·
https://github.com/formbricks/formbricks/blob/main/apps/web/lib/response/service.ts ·
https://github.com/formbricks/formbricks/blob/main/apps/web/app/api/v2/organizations/%5BorganizationId%5D/users/route.ts

## 9. Mautic 7.2.3 (`marketing-mautic-mysql`)

Rama leída: `7.x` (por omisión, serie del kit). Documentación de la API: versión 5.x (la ruta `7.x` dio 404).

1. **Datos:** contactos (campos libres, IP asociadas, actividad, correos enviados y abiertos), empresas, usuarios
   [V-cód, V-doc].
2. **Acceso/portabilidad:** `GET /api/contacts/ID`, `GET /api/contacts/ID/activity`, `GET /api/contacts` con
   `search` o `where` [V-doc]. La búsqueda por correo sirve para «buscar titular» [D]. Comando de exportación
   programada de contactos (`ContactScheduledExportCommand`) [V-cód, solo el nombre].
3. **Supresión:** `DELETE /api/contacts/ID/delete` y `DELETE /api/contacts/batch/delete?ids=` [V-doc]. **Rastro:**
   al borrar, `onLeadDelete` escribe en la bitácora de auditoría `details: {name: getPrimaryIdentifier()}` y la IP
   de quien borra [V-cód]: el nombre o correo del contacto borrado sobrevive ahí. Purga de esa bitácora, estadísticas
   de correo y lista «no contactar» tras el borrado: **sin verificar**.
4. **API/CLI:** sí. Hay también API de usuarios (`UserApiController`) [V-cód, solo el nombre].
5. **Veredicto:** automatizable por API, con rastro declarado en la bitácora de auditoría.

URLs: https://devdocs.mautic.org/en/5.x/rest_api/contacts.html ·
https://github.com/mautic/mautic/blob/7.x/app/bundles/LeadBundle/EventListener/LeadSubscriber.php ·
https://github.com/mautic/mautic/blob/7.x/app/bundles/LeadBundle/Model/LeadModel.php ·
https://github.com/mautic/mautic/tree/7.x/app/bundles/LeadBundle/Command

## 10. Langfuse 4.88.0 (`observabilidad-ia-langfuse`)

Rama leída: `main` (por omisión).

1. **Datos:** miembros (nombre, correo, sesiones); trazas con `userId`, sesión y **el contenido de los prompts y
   respuestas**, que puede traer cualquier dato de los usuarios finales del cliente [V-doc, D].
2. **Acceso/portabilidad:** API pública `GET /api/public/v2/observations` [V-cód, OpenAPI]; filtro por `userId`:
   **sin verificar** (la especificación actual ya no trae `GET /api/public/traces`). Exportación a almacenamiento
   de objetos disponible en autoalojado [V-doc]. Nada «por persona» como función.
3. **Supresión:**
   - Trazas: `DELETE /api/public/traces/{traceId}` y `DELETE /api/public/traces` (lote) [V-doc, V-cód]. Asíncrono:
     se eliminan «within 15 minutes of the delete call», sin confirmación [V-doc]. No hay función por `userId`, y
     borrar las trazas «does **not** remove personal data that may also be stored in other objects, such as
     datasets» [V-doc].
   - Cuenta: el propio usuario desde «Account Settings» (autoalojado desde v3.117.0); si no puede entrar, upstream
     documenta `DELETE FROM users WHERE email = '<email>';`, que «bypasses the last-owner check» [V-doc].
     `DELETE /api/public/scim/Users/{userId}` existe en la especificación [V-cód]; si requiere licencia en
     autoalojado: **sin verificar**.
   - Retención automática: «Self Hosted | Enterprise Edition» [V-doc]. Sin ella, autoalojado conserva
     indefinidamente [V-doc]. No disponible con «sin funciones `ee/`».
4. **API/CLI:** parcial.
5. **Veredicto:** automatizable por API para trazas (hay que reunir los identificadores y volver a consultar para
   confirmar); cuentas: manual documentado, con SQL avalado por upstream.

URLs: https://langfuse.com/docs/administration/data-deletion · https://langfuse.com/docs/administration/data-retention ·
https://langfuse.com/docs/api-and-data-platform/features/export-to-blob-storage ·
https://github.com/langfuse/langfuse/blob/main/web/public/generated/api/openapi.yml ·
https://github.com/langfuse/langfuse/blob/main/fern/apis/server/definition/trace.yml

## 11. SigNoz 0.152.0 (`observabilidad-signoz`)

Rama leída: `main` (por omisión). Ojo: §5.2 exige cambiar a la imagen Community; lo leído es el repositorio común.

1. **Datos:** usuarios (nombre, correo, roles, preferencias); telemetría (trazas, registros, métricas) con lo que
   las aplicaciones del cliente envíen: IP, identificadores de usuario, a veces cuerpos de petición [D].
2. **Acceso/portabilidad:** `GET /api/v2/users`, `GET /api/v2/users/{id}`; `POST /api/v1/export_raw_data` para
   telemetría [V-cód, OpenAPI]. Nada por persona.
3. **Supresión:** `DELETE /api/v2/users/{id}` — «This endpoint deletes the user by id» [V-cód, OpenAPI], pero la
   implementación pone el estado en `deleted`, revoca roles y tokens, borra contraseña y preferencias y llama a
   `SoftDeleteUser` con el comentario literal **«for now we are only soft deleting users»** [V-cód]. Si el correo y
   el nombre quedan en la fila: probable [D], **sin verificar** (no leí el final de `SoftDeleteUser`). Telemetría:
   no hay borrado por persona; retención por TTL: **sin verificar** (no encontré el endpoint en la especificación).
4. **API/CLI:** sí para usuarios, pero no borra.
5. **Veredicto:** **sin vía de supresión** para cuentas (borrado lógico). Telemetría: sin titular indexado; se
   cubre con retención corta y con no enviar datos personales.

URLs: https://github.com/SigNoz/signoz/blob/main/docs/api/openapi.yml ·
https://github.com/SigNoz/signoz/blob/main/pkg/modules/user/impluser/setter.go ·
https://github.com/SigNoz/signoz/blob/main/pkg/modules/user/impluser/store.go

## 12. OpenProject CE 17.9.8 (`proyectos-openproject-postgresql-supabase`)

Rama leída: documentación oficial actual (rama por omisión del repositorio: `dev`; no leí código).

1. **Datos:** usuarios (nombre, correo, acceso); paquetes de trabajo, comentarios, horas y costos imputados [V-doc].
2. **Acceso/portabilidad:** `GET /api/v3/users` (administrador o permiso global `manage_user`) y
   `GET /api/v3/users/{id}` [V-doc]. Exportación de los datos de una persona: la guía no la menciona [V-doc].
3. **Supresión:** «Permanently remove a user from the instance» por API, permitido a un administrador si el ajuste
   `users_deletable_by_admin` está activo, o al propio usuario con `users_deletable_by_self` [V-doc]. «Deleting a
   user account is a permanent action and cannot be reversed» [V-doc]. Rastros: la actividad, las horas en paquetes
   de trabajo, los reportes de tiempo y costo y los presupuestos **se conservan reasignados a «Deleted user»**
   [V-doc]. El texto de sus comentarios: la guía no lo dice, **sin verificar**. Código de respuesta y si es
   asíncrono: **sin verificar** (la sección quedó fuera de lo leído).
4. **API/CLI:** sí (API v3).
5. **Veredicto:** automatizable por API para supresión (con el ajuste activado por la ficha del servicio); exportar
   sin vía.

URLs: https://www.openproject.org/docs/api/endpoints/users/ ·
https://www.openproject.org/docs/system-admin-guide/users-permissions/users/

## 13. Infisical 0.167.17 (`secretos-infisical`)

Rama leída: `main` (por omisión).

1. **Datos:** usuarios (correo, nombre, métodos de acceso, MFA, sesiones, llaves WebAuthn) [V-cód, rutas]; secretos
   del cliente. Registro de auditoría: **sin verificar** (qué guarda y si es función de pago).
2. **Acceso/portabilidad:** `GET /api/v1/admin/user-management/users` (administrador de servidor) y `GET /me`
   (propio) [V-cód]. Sin exportación por persona.
3. **Supresión:** `DELETE /api/v1/admin/user-management/users/{userId}` (y por lote), reservado a administrador de
   servidor, con JWT o token de identidad de máquina; ejecuta `userDAL.deleteById` en transacción [V-cód]. No deja
   borrar al único administrador del servidor [V-cód]. El titular puede borrarse con `DELETE /me` tras
   `GET /me/deletion-eligibility` [V-cód]. Rastros en auditoría: **sin verificar**. Si estas rutas figuran en la
   referencia pública de la API: **sin verificar**.
4. **API/CLI:** sí.
5. **Veredicto:** automatizable por API (supresión); exportar sin vía.

URLs: https://github.com/Infisical/infisical/blob/main/backend/src/server/routes/v1/admin-router.ts ·
https://github.com/Infisical/infisical/blob/main/backend/src/services/super-admin/super-admin-service.ts ·
https://github.com/Infisical/infisical/blob/main/backend/src/server/routes/v2/user-router.ts ·
https://github.com/Infisical/infisical/blob/main/backend/src/server/routes/v1/user-router.ts

## 14. LibreTranslate 1.10.0 (`traducciones-libretranslate`)

Rama leída: `main` (por omisión).

1. **Datos:** sin cuentas. Tabla `api_keys` con clave, límite de peticiones y de caracteres, sin identidad [V-cód].
   Tabla `suggestions` (texto original, sugerencia, idiomas) solo si se activan las sugerencias [V-cód]. La IP se
   usa para limitar peticiones [V-cód]; si se persiste: **sin verificar**. Los textos traducidos no tienen tabla
   [V-cód]; archivos de traducción de documentos: hay un módulo que los elimina (`remove_translated_files`)
   [V-cód, solo el nombre], plazo **sin verificar**.
2. **Acceso/portabilidad:** no aplica.
3. **Supresión:** claves: `ltmanage keys remove <clave>` [V-cód]. Sugerencias: sin comando de borrado [V-cód].
4. **API/CLI:** CLI para claves.
5. **Veredicto:** sin titular identificable, con condición: sugerencias desactivadas y claves emitidas sin asociar a
   una persona fuera del panel.

URLs: https://github.com/LibreTranslate/LibreTranslate/blob/main/libretranslate/api_keys.py ·
https://github.com/LibreTranslate/LibreTranslate/blob/main/libretranslate/suggestions.py ·
https://github.com/LibreTranslate/LibreTranslate/blob/main/libretranslate/manage.py ·
https://github.com/LibreTranslate/LibreTranslate/blob/main/libretranslate/app.py

## 15. rclone 1.76.0 + Authelia 4.39.28 (`vault-onedrive-api-2fa-v3`)

Rama leída: `master` de Authelia y documentación actual de ambos. No leí el compose del kit.

1. **Datos:** Authelia: usuarios en un archivo (o LDAP), con atributos extra configurables [V-doc]; en la base:
   `authentication_logs` (**usuario, IP remota, URI pedida**), `identity_verification`, `totp_configurations`,
   dispositivos WebAuthn y Duo, `user_preferences`, sesiones de consentimiento OIDC [V-cód]. rclone: no tiene
   cuentas; guarda las credenciales y tokens del remoto en su archivo de configuración («obscured», cifrado
   opcional) y usa un directorio de caché [V-doc]. Los archivos del cliente están en su OneDrive, no en el kit [D].
2. **Acceso/portabilidad:** CLI `authelia storage user totp export`, `webauthn export`, `identifiers export`
   [V-doc]. Sin exportación de la bitácora de autenticación [V-doc].
3. **Supresión:** CLI `authelia storage user totp delete` y `webauthn delete` [V-doc]. La cuenta: no hay comando ni
   API; se quita editando el archivo de usuarios [D: la página no lo dice de forma explícita]. **La bitácora de
   autenticación no tiene comando de exportación ni de borrado** [V-doc]; si Authelia la depura sola: **sin
   verificar**. Caché de rclone tras retirar a un usuario: **sin verificar**.
4. **API/CLI:** parcial (CLI solo para credenciales de segundo factor).
5. **Veredicto:** manual documentado para la cuenta; la bitácora de autenticación queda sin vía (SQL).

URLs: https://www.authelia.com/reference/cli/authelia/authelia_storage_user/ ·
https://www.authelia.com/configuration/first-factor/file/ ·
https://github.com/authelia/authelia/blob/master/internal/storage/migrations/postgres/V0001.Initial_Schema.up.sql ·
https://rclone.org/docs/

## 16. Coolify 4.7.10 (`vps-administrado-coolify`)

Rama leída: `v4.x`. (La API de GitHub informa `main` como rama por omisión; los archivos se sirvieron desde
`v4.x`. Correspondencia entre ambas: **sin verificar**.)

1. **Datos:** usuarios (nombre, correo, avatar), equipos, tokens; llaves SSH y variables de entorno de los
   despliegues; eventos de auditoría [V-cód].
2. **Acceso/portabilidad:** API de lectura `GET /api/v1/teams`, `/teams/{id}/members`, `/team/members` [V-cód].
   Sin exportación por persona.
3. **Supresión:** el propio usuario, desde su perfil (`deleteAccount`, pide contraseña) [V-cód]. Al borrar, el
   modelo resuelve la propiedad de los equipos y ejecuta `AuditEvent::anonymizeUser` [V-cód]. **La API no tiene
   ninguna ruta para borrar usuarios** [V-cód]. Borrado de la cuenta de otro por un administrador desde la interfaz:
   **sin verificar**.
4. **API/CLI:** no para usuarios. Comandos de consola: **sin verificar** (el listado no respondió).
5. **Veredicto:** manual documentado. Es un servidor por cliente con pocos usuarios internos: el volumen es mínimo.

URLs: https://github.com/coollabsio/coolify/blob/v4.x/routes/api.php ·
https://github.com/coollabsio/coolify/blob/v4.x/app/Models/User.php ·
https://github.com/coollabsio/coolify/blob/v4.x/app/Livewire/Profile/Index.php

## 17. Odoo Community 19.0 (`distribuidora-odoo`, `mantenciones-odoo`, `reservas-odoo`; `taller-odoo` fija 18.0)

Rama leída: **`19.0` (la que fijan tres de los cuatro kits)**. No se leyó 18.0.

1. **Datos:** contactos (`res.partner`: nombre, correo, teléfono, dirección, RUT), usuarios internos y de portal,
   mensajes y adjuntos del chatter, facturas y asientos; según los módulos, empleados y más [V-cód, D].
2. **Acceso/portabilidad:** módulo `privacy_lookup` (LGPL-3, `auto_install`, depende de `mail`): asistente
   «Privacy Lookup» que busca por nombre y correo en los modelos de la base y lista cada registro [V-cód]. No es una
   exportación: es un listado en pantalla; la exportación se hace con la función estándar de exportar listas [D].
3. **Supresión:** desde el mismo asistente, registro por registro o en bloque: **archivar** (`active = False`) o
   **borrar** (`unlink`) [V-cód]. Deja un `privacy.log` con el nombre y correo **enmascarados** (`J*** P****`),
   quién lo ejecutó y el detalle [V-cód]. Bloqueos:
   - «The partner cannot be deleted because it is used in Accounting» si tiene asientos en borrador o publicados
     [V-cód]: con facturas solo se puede archivar.
   - «You cannot delete contacts linked to an active user» [V-cód].
   - Portal: el usuario puede pedir la baja; se archiva, se le cambia el `login` a `__deleted_user_<id>_<tiempo>`,
     se quitan sus claves y una tarea programada intenta borrar usuario y contacto; si falla (por una factura) queda
     archivado [V-cód]. Solo usuarios de portal [V-cód]. El nombre queda en el registro del servidor
     («User #… deleted») [V-cód].
   Mensajes del chatter donde se le menciona y PDF ya generados: **sin verificar**.
4. **API/CLI:** parcial. `POST /json/2/<model>/<method>` con clave de API como portador [V-doc]; la ruta está en el
   repositorio Community (`addons/rpc/controllers/json2.py`) [V-cód]. La documentación dice «Access to data via the
   external API is only available on *Custom* Odoo pricing plans» [V-doc]: se refiere a planes de pago del
   servicio; **si esa restricción alcanza a Community autoalojado: sin verificar**. XML-RPC y JSON-RPC «scheduled
   for removal in Odoo 22 (fall 2028)» [V-doc]. Que el asistente de privacidad se pueda invocar por esa API es
   deducción [D].
5. **Veredicto:** manual documentado (asistente de privacidad en la interfaz). Con contabilidad asociada la
   supresión correcta es archivar, igual que Dolibarr y Kimai.

URLs: https://github.com/odoo/odoo/tree/19.0/addons/privacy_lookup ·
https://github.com/odoo/odoo/blob/19.0/addons/privacy_lookup/wizard/privacy_lookup_wizard.py ·
https://github.com/odoo/odoo/blob/19.0/addons/privacy_lookup/models/privacy_log.py ·
https://github.com/odoo/odoo/blob/19.0/odoo/addons/base/models/res_users_deletion.py ·
https://github.com/odoo/odoo/blob/19.0/odoo/addons/base/models/res_users.py ·
https://github.com/odoo/odoo/blob/19.0/odoo/addons/base/models/res_partner.py ·
https://github.com/odoo/odoo/blob/19.0/addons/account/models/partner.py ·
https://github.com/odoo/odoo/blob/19.0/addons/rpc/controllers/json2.py ·
https://www.odoo.com/documentation/19.0/developer/reference/external_api.html

---

## Clasificación según §8.2.1

| Clase | Proyectos |
|---|---|
| Automatizable por API | Moodle (rastro: fila marcada), Discourse, Mautic (rastro: bitácora de auditoría), OpenProject (supresión), Infisical (supresión), Baserow (cuentas), Langfuse (solo trazas) |
| Supresión solo por CLI | Ninguno completo; Authelia solo para TOTP y llaves |
| Manual documentado | Mailu (buzón a mano), Formbricks, Coolify, rclone + Authelia, Odoo, Langfuse (cuentas) |
| Sin titular identificable | Node-RED, LibreTranslate; telemetría de SigNoz |
| Sin vía de supresión | Appsmith CE, SigNoz (cuentas: borrado lógico), pretix (pedidos por persona) |

## Hallazgos que cambian el diseño

1. **Tres productos entran en la categoría de Firmas, Analítica y Fider.** Appsmith CE no tiene borrado de usuario;
   SigNoz borra lógicamente aunque el endpoint se llame `DELETE`; pretix no borra pedidos reales por persona (solo
   anonimiza la cuenta de cliente; la trituradora es por evento terminado y cerrado). Limitación declarada y
   procedimiento manual probado, o no entran.
2. **Mailu: borrar la cuenta no borra el correo.** La documentación lo dice sin rodeos. El conector necesita un
   tercer tipo de paso que §8.2 no contempla: ni API ni CLI del producto, sino eliminar un directorio del volumen de
   la instancia. Tampoco hay exportación administrativa del buzón.
3. **«Borrado» que deja el dato en una bitácora.** Moodle conserva la fila con el correo dentro del nombre de
   usuario y el historial de notas; Mautic escribe el nombre o correo del contacto borrado en su auditoría;
   Discourse guarda usuario, nombre e IP en la bitácora de staff (y con `block_email`/`block_ip` además el correo y
   la IP). Hace falta un quinto dato en la ficha: «rastro residual», y el conector de Discourse no debe usar los
   bloqueos.
4. **Las funciones que permitirían cumplir están detrás de la parte de pago** que §5.2 prohíbe usar: en Formbricks
   los contactos identificados (toda su API está en `ee/`), en Langfuse la retención automática. «Solo la parte
   libre» y «cumplir ARCOP» chocan en esos dos: sin `ee/`, Formbricks no puede buscar a un titular y Langfuse
   conserva indefinidamente.
5. **Moodle y Discourse permiten que el administrador exporte a un tercero**, al revés que casi todo el nivel
   «catálogo». Son los dos únicos del nivel donde «exportar» puede declararse automática; en Discourse la ruta no
   está en la especificación OpenAPI oficial.
6. **Varios borrados dependen de un ajuste o de un tipo de credencial que la ficha debe fijar:** OpenProject exige
   `users_deletable_by_admin`; Baserow, un JWT de administrador (no un token de base de datos); Infisical, un
   administrador de servidor; Mailu, `API=true` con `API_TOKEN`; Moodle, servicios web activados y un usuario con
   `tool/dataprivacy:managedatarequests`. Ninguno se comprobó en los kits.

## Lo que no hice

- No leí las etiquetas exactas de §5.2 (salvo Mailu 2024.06 y Odoo 19.0) ni la rama 18.0 de Odoo.
- No leí ningún compose ni configuración de los kits; no ejecuté nada.
- Rspamd quedó casi entero «sin verificar»: solo leí la página del historial en Redis.
- OpenProject se verificó solo por documentación, sin código.
