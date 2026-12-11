# Servicios gestionados — datos personales y derechos ARCOP en los 23 kits del nivel «catálogo»

Fecha de consulta: **2026-11-30**. Complementa §5.1 y §8.2 de
`docs/superpowers/specs/2026-11-30-servicios-gestionados-design.md` (rama `servicios-gestionados` de hefesto-scaffold).

## Método y límites

- Fuentes: solo documentación oficial o repositorio oficial upstream. Sin blogs ni memoria.
- Marcas: **[V-doc]** = leído en la documentación oficial; **[V-cód]** = leído en el código del repositorio oficial;
  **[D]** = deducción mía a partir de lo anterior; **sin verificar** = no encontré fuente oficial.
- **Límite importante:** el código se leyó en la **rama por omisión de cada repositorio hoy**, no en la etiqueta de la
  versión fijada en §5.1. Rutas y nombres de endpoints pueden diferir en la versión que el kit despliega (caso seguro:
  Memos, donde el kit está en 0.31.0 y la API cambió de prefijo; probable: Homebox). Antes de escribir un conector hay
  que repetir la lectura sobre la etiqueta exacta.
- No se levantó ninguna instancia: nada de esto está probado en ejecución. «Automatizable» significa «existe el
  mecanismo», no «lo ejecuté».
- Veredictos: **automatizable** (API o CLI sin tocar la base), **manual documentado** (existe por interfaz, o solo
  desde la sesión del propio titular), **no hay vía: requiere SQL directo**. Cuando la vía es CLI y no API lo digo,
  porque la spec §8.2 pide que los conectores usen la API del producto.

## Tabla resumen

| Proyecto | Datos personales | Exportar | Suprimir | API admin | Veredicto |
|---|---|---|---|---|---|
| HedgeDoc | Cuenta (correo o perfil del proveedor), notas, autoría | `/me/export` (zip), solo el titular en sesión | Borrado real con cascada: `/me/delete` o CLI `bin/manage_users --del` | No | Manual documentado (supresión por CLI) |
| ntfy | Usuario, hash, tokens con IP, teléfono, correo; mensajes en caché 12 h | Sin exportación por usuario | Borrado real: CLI `ntfy user del`; `DELETE /v1/users` (código) | Parcial (en código, no documentada) | Automatizable (supresión); exportar sin vía |
| linkding | Cuenta, marcadores, notas, capturas | Interfaz Ajustes → Exportar (HTML, solo propios); `GET /api/bookmarks/` con token del usuario | Borrado real con cascada desde el admin de Django | No (sin endpoints de usuarios) | Manual documentado |
| Shlink | Sin cuentas; visitas: IP anonimizada, agente, referente, ubicación | `GET /short-urls/{shortCode}/visits` | `DELETE /short-urls/{shortCode}/visits` (por URL, no por persona) | Sí | Automatizable por URL corta; no hay titular identificable |
| Actual Budget | Usuario OpenID, nombre, rol; finanzas y beneficiarios | Ajustes → Export data (por presupuesto) | Directorio de usuarios → eliminar; destino de sus presupuestos no documentado | Parcial (endpoints internos del servidor, sin documentar) | Manual documentado |
| Fider | Nombre, correo, avatar; publicaciones, comentarios, votos | Admin → Export: `posts.csv`, `backup.zip` (sitio completo) | **Solo el titular, y solo anonimiza**; el admin solo bloquea | Parcial (lista y crea usuarios; no borra) | **No hay vía administrativa: requiere SQL** |
| Homebox | Nombre, correo; ítems con campos libres y adjuntos | `GET /api/v1/entities/export` y exportaciones de grupo (rama principal) | Solo el titular: `DELETE /api/v1/users/self`; el dueño solo saca del grupo | Parcial | Manual documentado |
| Memos | Usuario, correo, apodo, avatar; notas y adjuntos | Exportación de notas por usuario (código; ruta exacta sin verificar) | Borrado real: `DELETE /api/users/{id}` (admin o titular) | Sí | Automatizable (verificar en 0.31.0) |
| FreshRSS | Usuario, correo opcional, hash; suscripciones y artículos | CLI `export-zip-for-user.php`, `export-opml-for-user.php`, `export-sqlite-for-user.php` | Borrado real: CLI `delete-user.php` (tablas y carpeta del usuario) | No (solo CLI) | Automatizable por CLI |
| Wallos | Usuario, correo, avatar, TOTP; suscripciones, miembros del hogar, destinos de aviso | Interfaz (exportar suscripciones); API de lectura con clave | Borrado real en ~38 tablas, desde Admin o por el titular (por sesión) | Parcial (lectura) | Manual documentado |
| Vikunja | Usuario, nombre, correo, avatar; tareas, comentarios, adjuntos | `POST /api/v1/user/export/request` (solo el titular, con contraseña) | Borrado real: CLI `vikunja user delete`; autoservicio con confirmación por correo | Parcial (panel admin tras función de licencia) | Supresión automatizable por CLI; exportación manual |
| Kimai | Usuarios (correo, alias, título, n.º de personal, avatar); clientes; registros de horas | Módulo de exportación y CLI `kimai:export:create`; API de lectura | Usuario: solo por interfaz (con o sin reemplazo); la API no borra usuarios. Clientes: `DELETE /api/customers/{id}` | Parcial | Manual documentado (clientes: automatizable) |
| Gokapi | Usuarios; archivos subidos; registro de actividad | `GET /files/list`, `/logs/get` | Borrado real: `/user/delete`, `/files/delete`, `/logs/delete` | Sí | Automatizable |
| PrivateBin | Sin cuentas; contenido cifrado; IP solo como hash | No aplica (conocimiento cero) | Por ID: token de borrado o CLI `bin/administration --delete` | No por persona | No aplica por persona; borrado por ID con CLI |
| IT-Tools | Nada en servidor | No aplica | No aplica | No | No aplica (solo registros del proxy) |
| OpenSpeedTest | Nada por omisión (guardar resultados es opcional y externo) | No aplica | No aplica | No | No aplica (solo registros de acceso) |
| Paperless-ngx | Usuarios; documentos con cualquier contenido; corresponsales; notas; cuentas de correo | CLI `document_exporter` (todo); `GET /api/documents/{id}/download/` | Papelera 30 días y vaciado; `PAPERLESS_EMPTY_TRASH_DIR` puede conservar originales | Sí | Automatizable (con vaciado de papelera) |
| Snipe-IT | Nombre, correo, teléfono, dirección, cargo, n.º de empleado, firmas y EULA | API `GET /api/v1/users/{id}` | **`DELETE` por API es borrado lógico**; el real es `snipeit:purge`, que purga TODO lo borrado | Sí (borrado lógico) | Automatizable en dos pasos (API + CLI global) |
| Rallly | Usuarios (nombre, correo); participantes (nombre, correo opcional); comentarios | CSV por encuesta en la interfaz; API `GET /polls/{id}/participants` | Borrado real desde Panel de control → Usuarios; `DELETE /polls/{id}` | Parcial (encuestas, no usuarios) | Manual documentado |
| changedetection.io | Sin cuentas; URL vigiladas, capturas, destinos de aviso | `GET /api/v1/watch/{uuid}/history` | `DELETE /api/v1/watch/{uuid}` | Sí (por vigilancia) | Automatizable por vigilancia; no hay titular indexado |
| LimeSurvey | Administradores; participantes (nombre, correo, token, atributos); respuestas | RemoteControl 2: `export_responses`, `export_responses_by_token`, `list_participants` | RemoteControl 2: `delete_participants`, `delete_response` | Sí (si RemoteControl está activado) | Automatizable |
| Dolibarr | Terceros, contactos, usuarios/empleados; facturas y documentos | API REST: `GET /thirdparties`, `/contacts`, `/users` | `DELETE` por API, **bloqueado si el registro está en uso**; entonces solo anonimiza el módulo DataPolicy | Sí | Automatizable parcial (con facturas: solo anonimización) |
| Ghost | Personal; miembros (correo, nombre, etiquetas, suscripción, eventos de correo); comentarios | `GET /members/upload` (CSV), `GET /members/{id}`, `GET /db` | Borrado real: `DELETE /members/{id}`, `DELETE /users/{id}` | Sí | Automatizable |

---

## 1. HedgeDoc 1.12.3 (`actas-hedgedoc-supabase`)

1. **Datos:** cuenta (correo en acceso local, o `profile` JSON del proveedor externo con nombre y foto), notas,
   revisiones y marcas de autoría por nota [V-cód].
2. **Acceso/portabilidad:** `GET /me/export` — «Exports a zip-archive with all notes of the current user» [V-doc].
   Solo lo puede pedir el propio usuario con su sesión; no incluye el perfil. En la interfaz es «Export user data»
   [V-cód]. No hay exportación de un tercero hecha por un administrador.
3. **Supresión:** borrado real. `GET /me/delete/:token` ejecuta `user.destroy()` [V-cód]; CLI
   `bin/manage_users --del user-email` [V-cód]. Las relaciones Nota→Usuario y Autor→Usuario son
   `onDelete: 'CASCADE'`: se borran las notas propias y las marcas de autoría en notas ajenas [V-cód]. El texto que
   escribió dentro de notas de otros queda [D]. Imágenes subidas: **sin verificar**. La CLI solo trata cuentas de
   correo local (`user-email`); cuentas de OIDC: **sin verificar**.
4. **API administrativa:** no. La página de API no documenta ninguna [V-doc].
5. **Veredicto:** manual documentado. Supresión automatizable solo por CLI dentro del contenedor y solo para cuentas
   locales; exportación solo desde la sesión del titular.

URLs: https://docs.hedgedoc.org/dev/api/ · https://github.com/hedgedoc/hedgedoc/blob/master/lib/web/userRouter.js ·
https://github.com/hedgedoc/hedgedoc/blob/master/bin/manage_users ·
https://github.com/hedgedoc/hedgedoc/blob/master/lib/models/note.js ·
https://github.com/hedgedoc/hedgedoc/blob/master/lib/models/author.js

## 2. ntfy 2.38.3 (`alertas-ntfy-supabase`)

1. **Datos:** usuario, hash de contraseña, rol, permisos, tokens de acceso (con la IP desde la que se usó cada uno),
   nivel y contadores diarios [V-doc]; teléfono verificado y correo [V-doc los menciona, almacenamiento no
   detallado]. Visitantes identificados por IP para límites de uso [V-doc]. Mensajes en caché 12 h y adjuntos 3 h por
   omisión; suscripciones web push caducan a los 60 días [V-doc].
2. **Acceso/portabilidad:** no hay exportación de los datos de un usuario documentada. `GET /v1/account` existe en el
   código y devuelve la cuenta del propio usuario [V-cód]; alcance exacto **sin verificar**.
3. **Supresión:** borrado real. CLI `ntfy user del <usuario>` [V-doc]. En código: `DELETE /v1/users` (admin) llama a
   `RemoveUser`; `DELETE /v1/account` (el titular) marca la cuenta, borra los tokens y la elimina de verdad a los
   7 días (`userHardDeleteAfterDuration`) [V-cód]. Rastros: mensajes ya publicados siguen en caché hasta
   `cache-duration` [D]; registros del servidor con IP: **sin verificar** (la página de configuración se leyó hasta
   el carácter 100.000 de 164.222).
4. **API administrativa:** parcial. `/v1/users` (GET, POST, PUT, DELETE) está en el código pero no la encontré en la
   página de configuración [V-cód]. Estabilidad del contrato: **sin verificar**.
5. **Veredicto:** supresión automatizable (CLI documentada; API en código). Exportación: sin vía documentada.

URLs: https://docs.ntfy.sh/config/ · https://docs.ntfy.sh/subscribe/api/ ·
https://github.com/binwiederhier/ntfy/blob/main/server/server.go ·
https://github.com/binwiederhier/ntfy/blob/main/server/server_admin.go ·
https://github.com/binwiederhier/ntfy/blob/main/server/server_account.go ·
https://github.com/binwiederhier/ntfy/blob/main/user/manager.go

## 3. linkding 1.47.0 (`biblioteca-linkding-supabase`)

1. **Datos:** cuenta de Django (usuario, correo, hash), perfil, marcadores con notas, capturas HTML y adjuntos,
   tokens de API y de fuente [V-cód]. No guarda terceros salvo lo que el usuario escriba.
2. **Acceso/portabilidad:** Ajustes generales → sección Export → *Download* (HTML Netscape). Límites declarados: «It
   only exports your own bookmarks, not those of other users», no exporta perfiles, capturas ni favicons [V-doc].
   Ruta `settings/export` [V-cód]. Por API: `GET /api/bookmarks/` y `/api/bookmarks/<id>/assets/<id>/download/` con
   el token **del propio usuario** [V-doc]. Copia completa: `python manage.py full_backup` [V-doc].
3. **Supresión:** desde el admin de Django: «Here you can add and delete users» [V-doc]. Borrado real: marcadores,
   etiquetas, perfil y tokens llevan `on_delete=CASCADE` [V-cód]. Archivos de capturas en disco: **sin verificar**.
4. **API administrativa:** no. La API documenta solo `GET /api/user/profile/`; no hay crear, borrar ni exportar
   usuarios [V-doc].
5. **Veredicto:** manual documentado.

URLs: https://linkding.link/api/ · https://linkding.link/admin/ ·
https://github.com/sissbruecker/linkding/blob/master/docs/src/content/docs/backups.md ·
https://github.com/sissbruecker/linkding/blob/master/bookmarks/models.py ·
https://github.com/sissbruecker/linkding/blob/master/bookmarks/urls.py

## 4. Shlink 5.1.9 (`enlaces-shlink-supabase`)

1. **Datos:** no tiene cuentas de usuario (se opera con claves de API). Por visita: dirección remota, agente de
   usuario, referente, URL visitada, ubicación, fecha y marca de posible bot [V-cód]. Por omisión guarda «only an
   anonymized version of the visitor's IP address» [V-doc].
2. **Acceso/portabilidad:** `GET /short-urls/{shortCode}/visits` y `GET /visits/orphan` [V-cód, especificación
   swagger del repo]. No se puede buscar por persona: con la IP anonimizada no hay identificador del visitante [D].
3. **Supresión:** `DELETE /short-urls/{shortCode}/visits` borra las visitas de una URL corta [V-cód]. Borrado de
   visitas huérfanas: **sin verificar**. Se puede desactivar el seguimiento completo, o solo el de IP, referente o
   agente [V-doc]; nombres exactos de las variables: **sin verificar**.
4. **API administrativa:** sí (API REST con clave).
5. **Veredicto:** automatizable por URL corta. No hay titular identificable por diseño: caso equivalente a «Métricas»
   en §8.2. Si se desactiva la anonimización, la IP completa pasa a ser dato personal y este veredicto cambia.

URLs: https://shlink.io/documentation/tracking-visits/ ·
https://github.com/shlinkio/shlink/tree/develop/docs/swagger/paths ·
https://github.com/shlinkio/shlink/blob/develop/module/Core/src/Visit/Entity/Visit.php

## 5. Actual Budget 26.11.0 (`finanzas-actual-budget`)

1. **Datos:** con multiusuario (requiere OpenID): nombre de usuario del proveedor, nombre visible, rol y estado
   [V-doc]. El archivo de presupuesto contiene cuentas, movimientos y beneficiarios, que pueden ser personas [D].
2. **Acceso/portabilidad:** Ajustes → sección Data → **Export data**, por presupuesto [V-doc]. El formato y el
   contenido del archivo no los describe la página leída: **sin verificar**. El servidor tiene
   `GET /download-user-file` [V-cód].
3. **Supresión:** menú del servidor → User Directory → marcar y eliminar: «Removes the selected users» [V-doc]. Qué
   pasa con sus presupuestos **no está documentado** [V-doc]; existe «Transfer ownership» por presupuesto [V-doc] y
   `POST /delete-user-file` en el servidor [V-cód]. Borrado físico del archivo: **sin verificar**.
4. **API administrativa:** parcial. El servidor tiene rutas `GET/POST/PATCH/DELETE /users` y `/access` validadas por
   sesión [V-cód], sin documentación pública; la página de multiusuario no menciona ninguna API [V-doc]. La API
   oficial (`@actual-app/api`) opera sobre datos del presupuesto, no sobre usuarios [D].
5. **Veredicto:** manual documentado.

URLs: https://actualbudget.org/docs/backup-restore/backup/ · https://actualbudget.org/docs/config/multi-user/ ·
https://actualbudget.org/docs/api/ ·
https://github.com/actualbudget/actual/blob/master/packages/sync-server/src/app-admin.ts ·
https://github.com/actualbudget/actual/blob/master/packages/sync-server/src/app-sync.ts

## 6. Fider 0.41.0 (`ideas-fider-supabase`)

1. **Datos:** usuarios (nombre, correo, avatar, clave de API, proveedores de acceso), publicaciones, comentarios,
   votos y suscripciones [V-cód]. En un portal público son terceros: los clientes de la pyme.
2. **Acceso/portabilidad:** Administración → Export: `/admin/export/posts.csv`, `/admin/export/backup.zip`,
   `/admin/export/tags.json` — del sitio completo, por interfaz [V-cód]. Por API: `GET /api/v1/users` [V-doc]. No hay
   exportación de una persona.
3. **Supresión:** **solo la puede pedir el propio titular** (`DELETE /_api/user`) y **es anonimización, no borrado**:
   `UPDATE users SET role, status, name = '', email = '', api_key = null`; se borran proveedores, ajustes,
   notificaciones, votos, suscripciones y verificaciones de correo [V-cód]. La fila del usuario, sus publicaciones y
   comentarios permanecen [D: no están en la lista de tablas borradas]. El administrador solo puede bloquear
   (`PUT /_api/admin/users/:userID/block`) [V-cód].
4. **API administrativa:** parcial. Documenta solo listar y crear usuarios; no hay borrado ni bloqueo por API pública
   [V-doc]. Si la suplantación por clave de API alcanza a `/_api/user`: **sin verificar**.
5. **Veredicto:** **no hay vía administrativa: requiere SQL directo** (o que el titular lo haga él mismo, y aun así
   su contenido queda).

URLs: https://docs.fider.io/api/users · https://docs.fider.io/api/overview ·
https://github.com/getfider/fider/blob/main/app/cmd/routes.go ·
https://github.com/getfider/fider/blob/main/app/services/sqlstore/postgres/user.go

## 7. Homebox 0.27.1 (`inventario-homebox-supabase`)

1. **Datos:** usuarios (nombre, correo, hash, identidad OIDC) [V-cód]. Los ítems tienen campos libres y adjuntos
   (boletas, garantías) que pueden nombrar personas [D].
2. **Acceso/portabilidad:** `GET /api/v1/entities/export` y exportaciones de colección por grupo
   (`POST/GET /api/v1/group/exports`, `…/{id}/download`) [V-cód, rama principal]. Si estas rutas existen con ese
   nombre en 0.27.1: **sin verificar**.
3. **Supresión:** `DELETE /api/v1/users/self`, solo el propio usuario [V-cód]. El dueño del grupo puede sacar a un
   miembro (`DELETE /api/v1/groups/members/{user_id}`), que no es borrar su cuenta [V-cód]. No encontré ruta para que
   un administrador borre la cuenta de otro. Si el borrado propio arrastra adjuntos: **sin verificar**.
4. **API administrativa:** parcial (exportación sí; borrado de terceros no).
5. **Veredicto:** manual documentado: la supresión de una cuenta la hace el titular; si no puede, no hay vía sin base.

URLs: https://homebox.software/en/api/ ·
https://github.com/sysadminsmedia/homebox/blob/main/backend/app/api/routes.go ·
https://github.com/sysadminsmedia/homebox/blob/main/backend/internal/data/repo/repo_users.go

## 8. Memos 26.11.3 (`notas-memos-supabase`; el kit está en 0.31.0)

1. **Datos:** usuario, correo, apodo, avatar, identidades vinculadas, tokens de acceso; notas, adjuntos, reacciones y
   comentarios [V-cód].
2. **Acceso/portabilidad:** existe una exportación de notas por usuario que incluye comentarios, notas archivadas y
   adjuntos (`server/api/user_service_memo_export.go`, `server/fileserver/memo_export.go`) [V-cód]. La ruta HTTP
   exacta: **sin verificar**. `GET /api/users/{id}` devuelve el perfil [V-cód].
3. **Supresión:** borrado real. `DELETE /api/{name=users/*}`, permitido al administrador o al propio usuario [V-cód].
   La transacción borra notas, adjuntos, reacciones, enlaces compartidos, relaciones, bandeja, identidades y ajustes
   [V-cód]. Se rechaza si es el último administrador o tiene membresías de espacio [V-cód]. Archivos de adjuntos en
   almacenamiento externo: **sin verificar**.
4. **API administrativa:** sí [V-cód]. Todo esto es de la rama principal: en 0.31.0 el prefijo y el esquema eran
   otros (§5.1 ya avisa del cambio). Para la versión del kit: **sin verificar**.
5. **Veredicto:** automatizable en la versión actual; pendiente de confirmar en la versión que el kit despliega.

URLs: https://usememos.com/docs · https://github.com/usememos/memos/blob/main/proto/api/user_service.proto ·
https://github.com/usememos/memos/blob/main/server/api/user_service.go ·
https://github.com/usememos/memos/blob/main/store/db/postgres/user_delete.go ·
https://github.com/usememos/memos/blob/main/server/api/user_service_memo_export.go

## 9. FreshRSS 1.31.0 (`radar-freshrss-supabase`)

1. **Datos:** nombre de usuario, correo opcional, hash de contraseña y de contraseña de API, token; suscripciones,
   artículos y etiquetas por usuario [V-doc, opciones de `create-user.php`]. No guarda terceros.
2. **Acceso/portabilidad:** CLI por usuario: `./cli/export-zip-for-user.php --user <u>`,
   `./cli/export-opml-for-user.php --user <u>`, `./cli/export-sqlite-for-user.php --user <u> --filename <ruta>`;
   `./cli/user-info.php --json --user <u>` [V-doc].
3. **Supresión:** borrado real. `./cli/delete-user.php --user <u>` [V-doc]; el código borra los datos del usuario en
   la base y elimina su carpeta (`recursive_unlink`) [V-cód]. Registros de la aplicación: **sin verificar**.
4. **API administrativa:** no hay API REST de administración; la vía es la CLI [D].
5. **Veredicto:** automatizable por CLI (exportación y supresión por persona, ambas documentadas).

URLs: https://github.com/FreshRSS/FreshRSS/blob/edge/cli/README.md ·
https://github.com/FreshRSS/FreshRSS/blob/edge/app/Controllers/userController.php ·
https://freshrss.github.io/FreshRSS/en/admins/09_AccessControl.html

## 10. Wallos 5.13.0 (`suscripciones-wallos-sqlite`)

1. **Datos:** usuario, correo, avatar, TOTP, tokens de sesión; suscripciones, miembros del hogar, medios de pago y
   destinos de notificación (correo, Telegram, Discord, etc.) [V-cód, tablas del borrado].
2. **Acceso/portabilidad:** `endpoints/subscriptions/export.php`, por sesión del propio usuario [V-cód]. API con
   clave del usuario documentada en https://api.wallosapp.com/ [V-doc: el README la enlaza]; en el árbol solo vi
   lecturas (`api/users/get_user.php`, etc.) [V-cód]. Copia completa: `endpoints/db/backup.php` [V-cód].
3. **Supresión:** borrado real. `endpoints/admin/deleteuser.php` (administrador) y
   `endpoints/settings/deleteaccount.php` (titular) ejecutan `DELETE FROM` sobre `user` y unas 38 tablas más [V-cód].
   Ambos van por sesión, no por clave de API [V-cód]. Archivos de avatar y logos en disco: **sin verificar**.
4. **API administrativa:** parcial: lectura con clave; el borrado no está en la API [V-cód].
5. **Veredicto:** manual documentado.

URLs: https://github.com/ellite/Wallos/blob/main/README.md · https://api.wallosapp.com/ ·
https://github.com/ellite/Wallos/blob/main/endpoints/admin/deleteuser.php ·
https://github.com/ellite/Wallos/blob/main/endpoints/settings/deleteaccount.php ·
https://github.com/ellite/Wallos/blob/main/endpoints/subscriptions/export.php

## 11. Vikunja 2.8.0 (`tareas-vikunja-supabase`)

1. **Datos:** usuario, nombre, correo, avatar; proyectos, tareas, comentarios y adjuntos [D, por el alcance del
   borrado]. Terceros solo en el contenido libre.
2. **Acceso/portabilidad:** `POST /api/v1/user/export/request`, `GET /api/v1/user/export`,
   `POST /api/v1/user/export/download` — lo pide el propio usuario [V-cód]. No vi exportación de otro usuario hecha
   por un administrador.
3. **Supresión:** borrado real. `DeleteUser`: «completely removes a user and all their associated projects and
   tasks. This action is irrevocable» [V-cód]. Vías: autoservicio `POST /api/v1/user/deletion/request` + `confirm`,
   con ejecución diferida por cron y activable con `service.enableuserdeletion` (por omisión `true`) [V-cód]; y CLI
   `vikunja user delete [user id]`, que no depende de ese ajuste [V-cód]. Proyectos compartidos con otros: qué se
   conserva, **sin verificar**.
4. **API administrativa:** parcial. El grupo `/api/v1/admin` está tras `RequireFeature(license.FeatureAdminPanel)`
   [V-cód]: depende de una licencia [D]. Qué plan la incluye: **sin verificar**.
5. **Veredicto:** supresión automatizable por CLI; exportación manual (solo el titular).

URLs: https://vikunja.io/docs/cli/ · https://github.com/go-vikunja/vikunja/blob/main/pkg/routes/routes.go ·
https://github.com/go-vikunja/vikunja/blob/main/pkg/cmd/user.go ·
https://github.com/go-vikunja/vikunja/blob/main/pkg/models/user_delete.go ·
https://github.com/go-vikunja/vikunja/blob/main/config-raw.json

## 12. Kimai 2.74.0 (`tiempo-kimai-mariadb`)

1. **Datos:** usuarios: nombre de usuario, correo, alias, título, avatar, número de personal, tarifa horaria, tokens
   de API, TOTP, roles y equipos [V-doc]. Clientes de la pyme (entidad `customers`) [V-cód]; sus campos exactos:
   **sin verificar**. Registros de horas con descripción libre.
2. **Acceso/portabilidad:** módulo de exportación de la interfaz y comando `ExportCreateCommand` [V-cód; nombre exacto
   del comando **sin verificar**]. API: `GET /api/users`, `GET /api/users/{id}`, `GET /api/customers` [V-cód].
3. **Supresión:** usuario: solo por interfaz. Con usuario de reemplazo se le traspasan registros y facturas; sin
   reemplazo, Kimai borra de forma permanente registros, facturas, tarifas, equipos, datos de contrato, preferencias
   y tokens — «There is no undo» [V-doc]. La documentación recomienda, para conservar las horas por contabilidad,
   desactivar y anonimizar a mano alias, correo, título y avatar [V-doc]. La API de usuarios **no tiene `DELETE`**
   (solo `GET`, `POST`, `PATCH`) y los comandos solo activan o desactivan [V-cód]. Clientes:
   `DELETE /api/customers/{id}` [V-cód].
4. **API administrativa:** parcial: clientes sí; usuarios solo desactivar o editar (con `PATCH` se podría anonimizar
   [D]).
5. **Veredicto:** manual documentado para usuarios; automatizable para clientes.

URLs: https://www.kimai.org/documentation/users.html · https://www.kimai.org/documentation/user-offboarding.html ·
https://kimai.org/documentation/rest-api.html ·
https://github.com/kimai/kimai/blob/main/src/API/UserController.php ·
https://github.com/kimai/kimai/blob/main/src/API/CustomerController.php ·
https://github.com/kimai/kimai/tree/main/src/Command

## 13. Gokapi 2.2.4 (`transferencias-gokapi-sqlite`)

1. **Datos:** usuarios (nombre, grupo, última conexión, cantidad de subidas) [V-doc]; archivos subidos, de contenido
   arbitrario; registro de actividad del sistema [V-doc]. Si el registro guarda la IP de quien descarga:
   **sin verificar** (usa la IP del cliente tras proxies de confianza [V-doc]).
2. **Acceso/portabilidad:** API: `/files/list`, `/files/list/{id}`, `/files/download/{id}`, `/logs/get` [V-cód,
   `openapi.json` del repo]. La referencia completa vive en cada instancia, en `/apidocumentation/` [V-doc].
3. **Supresión:** borrado real por API: `/user/delete`, `/files/delete`, `/logs/delete`, `/uploadrequest/delete`
   [V-cód]. Borrar un archivo lo elimina del disco de inmediato; la limpieza horaria borra los caducados [V-doc].
   Existe `/files/restore` [V-cód]: plazo de recuperación **sin verificar**.
4. **API administrativa:** sí.
5. **Veredicto:** automatizable.

URLs: https://gokapi.readthedocs.io/en/latest/advanced.html ·
https://github.com/Forceu/Gokapi/blob/master/openapi.json ·
https://github.com/Forceu/Gokapi/blob/master/docs/usage.rst

## 14. PrivateBin 2.1.1 (`secretos-privatebin-supabase`)

1. **Datos:** sin cuentas. Contenido cifrado en el navegador. La IP se usa para el límite de tráfico y para el icono
   de autor de comentarios (HMAC de la IP; la configuración advierte que es un mecanismo débil si se filtra la sal)
   [V-doc, `conf.sample.php`].
2. **Acceso/portabilidad:** no aplica: el servidor no puede leer el contenido ni asociarlo a una persona [D].
3. **Supresión:** por documento: `DELETE` con `pasteid` y `deletetoken` (el token solo se entrega al crear) [V-doc];
   CLI `bin/administration --delete <id>`, `--purge`, `--delete-all` [V-cód]. Caducidad configurable [V-doc].
4. **API administrativa:** no por persona. Por ID, la CLI [V-cód].
5. **Veredicto:** no aplica por persona; borrado por ID automatizable con CLI si el solicitante entrega el enlace.

URLs: https://github.com/PrivateBin/PrivateBin/wiki/API ·
https://github.com/PrivateBin/PrivateBin/blob/master/cfg/conf.sample.php ·
https://github.com/PrivateBin/PrivateBin/blob/master/bin/administration

## 15. IT-Tools, fork sharevb 2026.11.22 (`utilidades-it-tools`)

1. **Datos:** ninguno en el servidor. Es un sitio estático servido por Nginx; las preferencias se guardan en el
   almacenamiento del navegador (`useITStorage`) [V-doc, README]. No encontré una declaración de privacidad del
   proyecto: **sin verificar** que ninguna herramienta envíe datos a terceros.
2–4. No aplica.
5. **Veredicto:** no aplica. Lo único con datos personales son los registros de acceso del proxy, que son de Hefesto.

URLs: https://github.com/sharevb/it-tools/blob/chore/all-my-stuffs/README.md

## 16. OpenSpeedTest 2.0.9 (`diagnostico-red-openspeedtest`)

1. **Datos:** ninguno por omisión: aplicación estática sobre Nginx. Guardar resultados es opcional y hacia una URL
   externa (`saveData`, `saveDataURL`) [V-doc, README]. El README recomienda desactivar los registros de acceso
   [V-doc].
2–4. No aplica.
5. **Veredicto:** no aplica mientras `saveData` siga apagado. Estado de `saveData` en la imagen Docker:
   **sin verificar**.

URLs: https://github.com/openspeedtest/Speed-Test/blob/main/README.md

## 17. Paperless-ngx 3.5.1 (`archivo-paperless-supabase`)

1. **Datos:** usuarios y grupos; documentos escaneados con cualquier contenido (potencialmente sensible),
   corresponsales, notas, cuentas de correo, enlaces compartidos, bitácora de auditoría [V-cód, V-doc].
2. **Acceso/portabilidad:** CLI `document_exporter <destino>` exporta documentos, miniaturas y `manifest.json`
   [V-doc]. Por documento: `GET /api/documents/{id}/download/` y búsqueda en `/api/documents/?query=` [V-doc]. No hay
   concepto de «titular»: se busca por texto o corresponsal [D].
3. **Supresión:** borrar un documento lo envía a la papelera; se elimina a los `PAPERLESS_EMPTY_TRASH_DELAY` días
   (30 por omisión, mínimo 1) o vaciándola [V-doc]. **Ojo:** con `PAPERLESS_EMPTY_TRASH_DIR` los originales se mueven
   a esa carpeta «instead of being removed» [V-doc]. Bitácora de auditoría activa por omisión
   (`PAPERLESS_AUDIT_LOG_ENABLED`) [V-doc]; si conserva datos del documento borrado: **sin verificar**. Usuarios:
   `UserViewSet` es un `ModelViewSet` en `/api/users/` [V-cód], lo que implica `DELETE` [D].
4. **API administrativa:** sí: `/api/documents/`, `/api/documents/bulk_edit/` (operación `delete`), `/api/trash/`,
   `/api/users/` [V-doc, V-cód]. Cuerpo exacto de la llamada para vaciar la papelera: **sin verificar**.
5. **Veredicto:** automatizable, con dos condiciones: vaciar la papelera y no configurar `EMPTY_TRASH_DIR`.

URLs: https://github.com/paperless-ngx/paperless-ngx/blob/main/docs/administration.md ·
https://github.com/paperless-ngx/paperless-ngx/blob/main/docs/api.md ·
https://github.com/paperless-ngx/paperless-ngx/blob/main/docs/configuration.md ·
https://github.com/paperless-ngx/paperless-ngx/blob/main/src/paperless/urls.py
(el sitio docs.paperless-ngx.com respondió 403; se leyó la misma documentación en el repositorio)

## 18. Snipe-IT 8.8.4 (`activos-snipeit-mariadb`)

1. **Datos:** usuarios y empleados: nombre, correo, teléfono, dirección, cargo, número de empleado [V-cód]; firmas de
   aceptación y PDF de EULA; historial de asignaciones (`action_log`) [V-cód].
2. **Acceso/portabilidad:** API `GET /api/v1/users` y `/api/v1/users/{id}` [V-cód; referencia oficial en
   https://snipe-it.readme.io/reference/users-3]. Exportación empaquetada de una persona: **sin verificar**.
3. **Supresión:** el modelo usa `SoftDeletes`: `DELETE /api/v1/users/{id}` es **borrado lógico** y existe
   `api.users.restore` [V-cód]. El borrado real es `php artisan snipeit:purge`: «Purge all soft-deleted records in
   the database… cleans up their polymorphic action_log children, and removes their uploaded files… No undo»
   [V-cód]. Purga **todo** lo borrado de todos los modelos, no a una persona. Entradas de bitácora donde el usuario
   figura como actor: **sin verificar**.
4. **API administrativa:** sí para buscar, exportar y borrar lógicamente; la purga es solo CLI [V-cód].
5. **Veredicto:** automatizable en dos pasos (API + CLI), con el efecto lateral de purgar también el resto de lo
   borrado.

URLs: https://snipe-it.readme.io/reference/users-3 ·
https://github.com/grokability/snipe-it/blob/master/routes/api.php ·
https://github.com/grokability/snipe-it/blob/master/app/Console/Commands/Purge.php ·
https://github.com/grokability/snipe-it/blob/master/app/Models/User.php

## 19. Rallly 4.17.2 (`reuniones-rallly-supabase`)

1. **Datos:** usuarios (nombre, correo); participantes de encuestas, que suelen ser terceros sin cuenta (nombre,
   correo opcional), votos y comentarios [D, por las rutas de la API].
2. **Acceso/portabilidad:** CSV por encuesta desde la interfaz (`use-csv-exporter.ts`) [V-cód]. API v1:
   `GET /polls`, `/polls/:pollId`, `/polls/:pollId/results`, `/polls/:pollId/participants`,
   `/polls/:pollId/participants/:participantId` [V-cód]. No hay búsqueda transversal de una persona. Si la API exige
   licencia: **sin verificar**.
3. **Supresión:** borrado real desde `/control-panel` → Users («manage users» [V-doc]); la acción `delete_user`
   llama a `hardDeleteUser` [V-cód]. El titular puede borrar su cuenta desde su perfil [V-cód]. Encuestas:
   `DELETE /polls/:pollId` [V-cód]; tareas de mantenimiento eliminan las encuestas marcadas pasados 7 días, usuarios
   borrados y anónimos huérfanos [V-cód]. Borrar un solo participante por API: **sin verificar**.
4. **API administrativa:** parcial: encuestas y participantes, no usuarios [V-cód].
5. **Veredicto:** manual documentado.

URLs: https://support.rallly.co/self-hosting/configuration ·
https://github.com/lukevella/rallly/blob/main/apps/docs/self-hosting/control-panel.mdx ·
https://github.com/lukevella/rallly/tree/main/apps/web/src/app/api/v1 ·
https://github.com/lukevella/rallly/tree/main/apps/web/src/app/%5Blocale%5D/control-panel/users ·
https://github.com/lukevella/rallly/tree/main/apps/web/src/app/api/house-keeping

## 20. changedetection.io 0.70.4 (`vigilancia-changedetection`)

1. **Datos:** sin cuentas (acceso por contraseña única) [D]. Guarda las URL vigiladas, capturas del contenido y los
   destinos de notificación, que pueden incluir correos o tokens [D]. Las capturas contienen lo que tenga la página.
2. **Acceso/portabilidad:** API v1 con clave: lectura de vigilancias y su historial; respaldos desde `/backups`
   [V-cód]. Rutas exactas en https://changedetection.io/docs/api_v1/index.html, que no leí en detalle:
   **sin verificar** los nombres.
3. **Supresión:** la especificación de la API incluye operaciones `delete` sobre vigilancias, etiquetas y
   notificaciones [V-cód, `docs/api-spec.yaml`]. Si borra también las capturas en disco: **sin verificar**.
4. **API administrativa:** sí, por vigilancia.
5. **Veredicto:** automatizable por vigilancia; no hay titular indexado.

URLs: https://changedetection.io/docs/api_v1/index.html ·
https://github.com/dgtlmoon/changedetection.io/blob/master/docs/api-spec.yaml ·
https://github.com/dgtlmoon/changedetection.io/blob/master/changedetectionio/flask_app.py

## 21. LimeSurvey CE 7.12.0 (`encuestas-limesurvey-mariadb`)

1. **Datos:** administradores; participantes (nombre, apellido, correo, token, atributos) y respuestas, de contenido
   libre y potencialmente sensible [D, por los métodos de la API]. Modo de respuestas anonimizadas y registro de IP:
   **sin verificar** (no pude leer esa página del manual).
2. **Acceso/portabilidad:** RemoteControl 2: `export_responses`, `export_responses_by_token`, `list_participants`,
   `get_participant_properties`, `get_response_ids` [V-cód]. Es por encuesta: una persona en varias encuestas exige
   recorrerlas [D].
3. **Supresión:** RemoteControl 2: `delete_participants`, `delete_response` [V-cód]. Si es borrado físico y qué queda
   en la base central de participantes: **sin verificar**.
4. **API administrativa:** sí, RemoteControl 2 (JSON-RPC), que hay que activar [V-doc, manual]. `list_users` existe;
   borrar administradores por API: **sin verificar**.
5. **Veredicto:** automatizable.

URLs: https://www.limesurvey.org/manual/RemoteControl_2_API ·
https://github.com/LimeSurvey/LimeSurvey/blob/master/application/helpers/remotecontrol/remotecontrol_handle.php

## 22. Dolibarr 24.0.4 (`crm-dolibarr-mariadb`)

1. **Datos:** terceros (nombre, dirección, teléfono, correo, identificadores tributarios, redes sociales,
   geolocalización, IP), contactos (nombre, cargo, teléfonos personal y móvil, correo, foto) y usuarios/empleados
   [V-cód, campos que anonimiza el módulo DataPolicy]. Más facturas y documentos adjuntos.
2. **Acceso/portabilidad:** API REST: `GET /thirdparties`, `/thirdparties/email/{email}`, `/contacts`,
   `/contacts/email/{email}`, `/users`, `/users/email/{email}` [V-cód]. La búsqueda por correo sirve para «buscar
   titular».
3. **Supresión:** `delete($id)` en las API de terceros y contactos [V-cód], pero el borrado de un tercero comprueba
   `isObjectUsed` y se rechaza si tiene registros dependientes [V-cód]. Para esos casos está el módulo **DataPolicy**:
   tarea programada que, pasado el plazo configurado por tipo, anonimiza (nombre → `MAKEANONYMOUS`, correo →
   `anonymous+ID@example.com`, dirección y teléfonos → `---`) o borra [V-cód, V-doc README]. Si se puede anonimizar
   un registro a pedido: **sin verificar**. Documentos PDF ya generados con sus datos: **sin verificar**.
4. **API administrativa:** sí.
5. **Veredicto:** automatizable parcial: sin documentos asociados, borrado por API; con facturas, solo anonimización
   (coherente con la obligación tributaria de conservarlas [D]).

URLs: https://github.com/Dolibarr/dolibarr/blob/develop/htdocs/societe/class/api_thirdparties.class.php ·
https://github.com/Dolibarr/dolibarr/blob/develop/htdocs/societe/class/api_contacts.class.php ·
https://github.com/Dolibarr/dolibarr/blob/develop/htdocs/user/class/api_users.class.php ·
https://github.com/Dolibarr/dolibarr/blob/develop/htdocs/datapolicy/README.md ·
https://github.com/Dolibarr/dolibarr/blob/develop/htdocs/datapolicy/class/datapolicycron.class.php ·
https://github.com/Dolibarr/dolibarr/blob/develop/htdocs/societe/class/societe.class.php
(wiki.dolibarr.org no respondió)

## 23. Ghost 6.79.0 (`publicaciones-ghost-mysql`)

1. **Datos:** personal del sitio; miembros/suscriptores (correo, nombre, suscripciones, sesiones, eventos de
   actividad) y comentarios [V-cód, rutas]. Campos exactos del miembro: **sin verificar**.
2. **Acceso/portabilidad:** Admin API: `GET /members/:id`, `GET /members/upload` (exportación CSV),
   `GET /members/events`, `GET /db` (exportación de contenido) [V-cód].
3. **Supresión:** borrado real por Admin API: `DELETE /members/:id`, `DELETE /members` (masivo),
   `DELETE /users/:id` [V-cód]. No encontré la página «deleting a member» en la documentación oficial (404): el
   endpoint está en el código pero **sin verificar** como contrato documentado. Datos del miembro en el proveedor de
   correo o de pagos, y qué pasa con sus comentarios: **sin verificar**.
4. **API administrativa:** sí.
5. **Veredicto:** automatizable.

URLs: https://docs.ghost.org/admin-api ·
https://github.com/TryGhost/Ghost/blob/main/ghost/core/server/web/api/endpoints/admin/routes.js

---

## Hallazgos que cambian el diseño

1. **Fider no tiene supresión administrativa y la que tiene no borra.** Solo el titular puede «eliminar» su cuenta, y
   eso anonimiza nombre y correo dejando publicaciones y comentarios. Entra en la misma categoría que Firmas y
   Analítica en §8.2: limitación declarada y procedimiento manual sobre la base, o no entra.
2. **Snipe-IT borra lógicamente por API.** El borrado real es un comando global que purga todo lo borrado de la
   instancia. El conector necesita dos pasos (API + CLI) y la pyme debe saber que la purga no es selectiva.
3. **En la mitad del catálogo la exportación de una persona solo la puede pedir el propio titular** (HedgeDoc,
   linkding, Vikunja, Wallos, Homebox) o no existe (ntfy). La operación «exportar» del conector ARCOP no se puede
   declarar automática ahí: tarea manual, o ayuda al titular para que la ejecute él.
4. **Varias supresiones solo existen por CLI, no por API** (FreshRSS, HedgeDoc, Vikunja, PrivateBin, purga de
   Snipe-IT). §8.2 dice «los conectores usan la API del producto, nunca su base»: hay que ampliar la regla a «API o
   CLI oficial del producto», y el conector necesita poder ejecutar comandos dentro del contenedor de la instancia.
5. **Cinco kits no tienen titular identificable** (Shlink, PrivateBin, changedetection.io, IT-Tools, OpenSpeedTest):
   el conector no puede «buscar titular». Conviene un cuarto estado en el catálogo, «no aplica por diseño», con su
   condición (Shlink: anonimización de IP activada; OpenSpeedTest: `saveData` apagado; Paperless: sin
   `EMPTY_TRASH_DIR`). Dolibarr y Kimai añaden el caso contrario: la supresión correcta es anonimizar, no borrar,
   cuando hay facturas u horas que conservar.
