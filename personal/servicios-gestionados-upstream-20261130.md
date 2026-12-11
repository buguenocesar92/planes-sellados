# Software libre de terceros como servicio gestionado: hechos upstream

Fecha de verificación: 2026-11-30. Método: `gh api` (releases, license, búsqueda de código) y lectura directa de los archivos LICENSE, README y documentación oficial de cada proyecto. Solo lectura; nada instalado ni clonado.

Marcas: **[V]** = verificado hoy contra la URL citada. **[I]** = inferido o de conocimiento previo, sin confirmar hoy.

Advertencia: esto es un levantamiento de hechos, no asesoría legal. Las conclusiones sobre marca y licencia de los proyectos con riesgo alto (Nextcloud, DocuSeal, Vaultwarden/Bitwarden, Metabase, Easy!Appointments) conviene validarlas con un abogado antes de publicar una oferta comercial.

Regla general de licencias usada en el punto 3 de cada proyecto:

- **MIT / Apache-2.0**: se puede alojar para terceros, modificado o no, sin obligación de publicar código. Solo hay que conservar los avisos de copyright/licencia si se redistribuye. Apache-2.0 §6 no concede uso de marcas.
- **GPL-3.0**: alojar el software para terceros no es «distribuir»; no hay obligación de entregar código por ofrecerlo como servicio, ni siquiera modificado. La obligación nace al entregar copias (p. ej. una imagen o instalación en servidor del cliente).
- **AGPL-3.0**: sin modificar, basta con que el servicio no oculte la licencia y que el código upstream sea accesible. Si se modifica, §13 obliga a ofrecer el código fuente modificado a todos los usuarios que interactúan por red.

---

## 1. Chatwoot

1. **Repo y versión.** https://github.com/chatwoot/chatwoot (rama `develop`). Última estable **v4.20.2**, 2026-11-28 [V] (`gh api repos/chatwoot/chatwoot/releases/latest`).
2. **Licencia.** MIT («MIT Expat») para todo lo que está fuera de `enterprise/`; GitHub la reporta como `NOASSERTION` porque el archivo trae un preámbulo [V] https://github.com/chatwoot/chatwoot/blob/develop/LICENSE — «All content that resides under the "enterprise/" directory … is licensed under the license defined in "enterprise/LICENSE"». La carpeta `enterprise/` es propietaria [V] https://github.com/chatwoot/chatwoot/blob/develop/enterprise/LICENSE — «may only be used in production, if you … have a valid Chatwoot Enterprise License for the correct number of user seats» y «it is forbidden to copy, merge, publish, distribute, sublicense, and/or sell the Software».
3. **Servicio alojado.** La parte MIT se puede alojar y modificar sin publicar código [V, por el texto MIT]. El código de `enterprise/` no puede usarse en producción sin suscripción de pago por asiento. Riesgo práctico: la imagen oficial incluye la carpeta `enterprise/`; hay que operar la edición Community sin activar funciones Enterprise [I: existe una imagen/etiqueta `-ce` sin esa carpeta; no lo verifiqué hoy].
4. **Marca.** No encontré política de marca publicada: `chatwoot.com/trademark`, `/trademark-policy` y `/brand-assets` dan 404 y la búsqueda de «trademark» en el repo solo devuelve un spec [V]. Lo único relacionado: los términos de suscripción (aplican a clientes de pago) prohíben «remove, alter or obscure any of Chatwoot's … trademark or service mark attributions» [V] https://www.chatwoot.com/terms-of-service. El white-label («Custom branding») es función de pago: «Custom branding Not included in Community Edition» [V] https://www.chatwoot.com/pricing/self-hosted-plans. Al ser MIT, quitar la marca en el código de la parte MIT no lo prohíbe la licencia, pero la función de configuración de marca vive en la edición de pago [I].
5. **SSO.** Sin OIDC genérico en la edición libre. La edición libre trae OAuth de Google (variables `GOOGLE_OAUTH_CLIENT_ID`…) [V] https://github.com/chatwoot/chatwoot/blob/develop/.env.example. SAML existe pero está en `enterprise/` (`enterprise/config/initializers/omniauth_saml.rb`) y en el plan Enterprise: «SSO / SAML Not included in Community Edition … Included in Enterprise Edition» [V] búsqueda de código y https://www.chatwoot.com/pricing/self-hosted-plans. Alternativa en la edición libre: enlace de inicio de sesión generado por la Platform API (`GET /platform/api/v1/users/{id}/login`) [V] https://developers.chatwoot.com/api-reference/users/get-user-sso-link.
6. **Aprovisionamiento y derechos.** Platform API (token de Platform App creado en la consola Super Admin): crear/borrar cuentas, usuarios y usuarios de cuenta [V] https://developers.chatwoot.com/api-reference/introduction (limitación: «They can only access accounts, users, and other objects created by the specific platform API key»). Contactos: `DELETE` contacto y exportación de contactos (`create-contact-export`) [V] https://developers.chatwoot.com/api-reference/contacts/delete-contact. Exportación completa de las conversaciones de un contacto en un solo paquete: no vi un endpoint dedicado [I].
7. **Datos personales.** Contactos (nombre, correo, teléfono, identificadores de canal), mensajes y adjuntos de conversaciones, agentes (correo, contraseña con hash), IP y datos del navegador del widget [I, por el modelo de producto].
8. **Recursos.** Oficial [V] https://developers.chatwoot.com/self-hosted/deployment/requirements: «4 cores is the recommended minimum», «4GB RAM is the required minimum memory size», 1 GB de swap, PostgreSQL («the only supported database») y Redis ≥ 7.0; Sidekiq puede pasar de 1 GB. Almacenamiento de objetos S3 opcional [I].
9. **Multi-tenant.** Sí: una instalación maneja varias «accounts» aisladas y la Platform API las crea [V] https://developers.chatwoot.com/api-reference/introduction. Aun así, 4 GB por instalación hace cara la instancia por cliente.
10. **Precio oficial.** Nube: Hacker $0, Startups $19, Business $39, Enterprise $99 por agente/mes [V] https://www.chatwoot.com/pricing. Autoalojado: Community $0, Premium Support $19, Enterprise $99 por agente/mes [V] https://www.chatwoot.com/pricing/self-hosted-plans.

---

## 2. DocuSeal

1. **Repo y versión.** https://github.com/docusealco/docuseal (rama `master`). **3.4.0**, 2026-11-23 [V].
2. **Licencia.** AGPL-3.0 con términos adicionales de la sección 7(b) [V] https://github.com/docusealco/docuseal/blob/master/LICENSE y https://github.com/docusealco/docuseal/blob/master/LICENSE_ADDITIONAL_TERMS — «a covered work must retain the original DocuSeal attribution in interactive user interfaces». El README lo confirma: «Distributed under the AGPLv3 License with Section 7(b) Additional Terms» [V].
3. **Servicio alojado.** Permitido sin modificar. Si se modifica, AGPL §13 obliga a ofrecer el fuente a los usuarios de red. En ambos casos **no se puede quitar la atribución DocuSeal de la interfaz**: el white-label exige licencia Pro.
4. **Marca.** No hay política de marca publicada (la página de términos no menciona marca; el repo solo tiene el texto de la AGPL) [V] https://www.docuseal.com/terms. La restricción efectiva es el término 7(b). «Company logo and white-label» figura como función Pro [V] README.
5. **SSO.** Sin OIDC en la edición libre (búsqueda de «openid» en el repo: 0 resultados) [V]. «SSO / SAML» es función Pro [V] README y https://www.docuseal.com/on-premises. Alternativas libres: ninguna documentada (usuario y contraseña, 2FA) [I].
6. **Aprovisionamiento y derechos.** API REST para plantillas, envíos y firmantes [V] https://www.docuseal.com/docs/api. El borrado por API es **archivado**, no supresión: «The API endpoint allows you to archive a submission» [V]. No encontré endpoint de borrado definitivo ni de gestión de usuarios [V sobre el índice de la doc]. Ojo: la página de precios dice que la API y el embedding requieren Pro también on-premises («all DocuSeal API and Embedding integration features are available in both Pro On-Premises and Pro Cloud. The same API and Embedding fees per document apply») [V] https://www.docuseal.com/pricing, mientras el README lista «API and Webhooks for integrations» entre las funciones libres [V]. Contradicción sin resolver.
7. **Datos personales.** Nombre, correo y teléfono de firmantes; imagen de firma manuscrita e iniciales; documentos firmados (pueden contener cualquier dato); registro de auditoría con IP y marca de tiempo [I].
8. **Recursos.** Sin cifra oficial de RAM/CPU. Dependencias [V] README: SQLite por defecto, PostgreSQL o MySQL con `DATABASE_URL`; archivos en disco o S3/Google Storage/Azure. RAM mínima estimada 1 GB (Rails) [I].
9. **Multi-tenant.** No en la edición libre: «Teams and Tenants» está en la lista de funciones Pro [V] https://www.docuseal.com/pricing. Instancia por cliente.
10. **Precio oficial.** Nube gratis $0; Pro $20/usuario/mes; API/embedding $0,20 por documento completado; on-premises Pro $20/usuario/mes ($240/año) [V] https://www.docuseal.com/pricing.

---

## 3. Easy!Appointments

1. **Repo y versión.** https://github.com/alextselegidis/easyappointments (rama `main`). **1.6.1**, 2026-10-19 [V].
2. **Licencia.** GPL-3.0 [V] https://github.com/alextselegidis/easyappointments/blob/main/LICENSE. Sin términos adicionales en el archivo. Sin carpeta enterprise.
3. **Servicio alojado.** Permitido, modificado o no, sin obligación de publicar código mientras no se entreguen copias (GPL, no AGPL).
4. **Marca.** No hay política de marca publicada (`/trademark` da 404) [V]. Pero el proyecto **vende** el white-label como servicio con licencia escrita [V] https://easyappointments.org/services/white-label/ — «White Label is rebranding work plus a written licence»; Regular €50 (una instalación) y Extended €500 («For SaaS providers and resellers rebranding installations for many end customers»). La GPL-3.0 por sí sola no prohíbe cambiar el nombre visible, así que esa licencia no es jurídicamente imprescindible, pero indica que el autor espera que quien revende con otra marca la compre [I].
5. **SSO.** Sin OIDC ni SAML (búsqueda de «openid» y «saml» en el repo: 0) [V]. LDAP/Active Directory desde 1.5.0 (2024-07-07) [V] https://github.com/alextselegidis/easyappointments/blob/main/CHANGELOG.md y https://github.com/alextselegidis/easyappointments/blob/main/docs/ldap.md. Forward-auth por cabecera: no documentado.
6. **Aprovisionamiento y derechos.** API REST v1 con Basic Auth o token Bearer [V] https://github.com/alextselegidis/easyappointments/blob/main/docs/rest-api.md: `GET/POST/PUT/DELETE /api/v1/customers`, `/admins`, `/providers`, `/appointments`. Además hay autoservicio de supresión para el cliente (`Privacy::delete_personal_information`) [V] https://github.com/alextselegidis/easyappointments/blob/main/application/controllers/Privacy.php. Exportación: vía `GET` de la API (JSON).
7. **Datos personales.** Clientes (nombre, correo, teléfono, dirección, notas), citas, proveedores y secretarias, IP para limitación de tasa [I salvo IP, visible en Privacy.php].
8. **Recursos.** Sin cifra de RAM/CPU. Oficial [V] https://github.com/alextselegidis/easyappointments/blob/main/docs/installation-guide.md: Apache 2.4+, PHP 8.2+, MySQL 5.7+. Estimación: 256–512 MB [I].
9. **Multi-tenant.** No. Una instalación = un negocio [I; la doc no describe aislamiento por empresa].
10. **Precio oficial.** Managed Hosting €20/mes facturado anual (€240/año, sin IVA) [V] https://easyappointments.org/services/managed-hosting/.

---

## 4. Nextcloud (server)

1. **Repo y versión.** https://github.com/nextcloud/server (rama `master`). **v35.0.3**, 2026-11-12 [V].
2. **Licencia.** AGPL-3.0 [V] https://github.com/nextcloud/server/blob/master/COPYING. Sin términos adicionales en el archivo. No hay carpeta enterprise en el server; Nextcloud Enterprise es suscripción de soporte [V] https://nextcloud.com/pricing/ («The AGPL license provides legal certainty…»).
3. **Servicio alojado.** Permitido. Si se modifica, AGPL §13. La restricción real es de marca (punto 4).
4. **Marca. Es el caso más restrictivo de los 13.** Política oficial [V] https://nextcloud.com/trademarks/:
   - «You are not allowed to use the Nextcloud marks for advertisement, promotion, marketing or sales purposes for commercial Nextcloud services like support or hosting or development around Nextcloud without permission from Nextcloud GmbH.»
   - «you can not use the Nextcloud marks to advertise hosting of a Nextcloud VM or Docker image on your hosting service without permission.»
   - Nombres: «You should not include a Nextcloud mark in the name of your application, product or service»; dominios: «For commercial purposes (a service provider hosting Nextcloud), do NOT include the Nextcloud mark in your domain name».
   - Modificación: no se puede deshabilitar el updater, Files, Talk o la app de soporte ni instalar una app de theming o autenticación fuera de la tienda y seguir usando la marca: «you must remove the Nextcloud name and marks from the application user interface completely».
   - Consecuencia: «Nextcloud gestionado» como nombre o reclamo publicitario requiere permiso escrito (o el programa de proveedores de servicio, que la propia página enlaza como «Enterprise for service providers»).
5. **SSO.** OIDC por app oficial `user_oidc` (AGPL, mantenida en la organización nextcloud), gratuita; versión 8.13.0 del 2026-11-05, compatible con Nextcloud 29–36 [V] https://github.com/nextcloud/user_oidc y su `appinfo/info.xml`. No es nativo del core. Alternativas libres: LDAP en el core y app `user_saml` [I].
6. **Aprovisionamiento y derechos.** API OCS de aprovisionamiento [V] https://docs.nextcloud.com/server/latest/admin_manual/configuration_user/instruction_set_for_users.html: `POST ocs/v1.php/cloud/users` y `DELETE ocs/v1.php/cloud/users/{userid}`. CLI `occ user:delete` [V] https://docs.nextcloud.com/server/latest/admin_manual/occ_command.html. Exportación: descarga por WebDAV; la app `user_migration` exporta la cuenta completa [I].
7. **Datos personales.** Archivos, contactos, calendarios, correo (si se activa), chat, registro de actividad, IP en logs, contraseñas con hash [I].
8. **Recursos.** Oficial [V] https://docs.nextcloud.com/server/latest/admin_manual/installation/system_requirements.html: «minimum of 128MB RAM per process, and we recommend a minimum of 512MB RAM per process»; MariaDB/MySQL/PostgreSQL (SQLite «only recommended for testing and minimal-instances»); PHP 8.5 recomendado. Redis para bloqueo/caché [I]. En la práctica 2 GB por instancia [I].
9. **Multi-tenant.** No nativo: una instancia es una organización (grupos y cuotas, sin aislamiento de inquilinos) [I]. Instancia por cliente.
10. **Precio oficial.** Nextcloud Enterprise desde 100 usuarios: Standard 71,29 €/usuario/año, Premium 104,99 €, Ultimate 204,75 € [V] https://nextcloud.com/pricing/. No hay nube pública operada por el proyecto; se deriva a proveedores.

---

## 5. listmonk

1. **Repo y versión.** https://github.com/knadh/listmonk (rama `master`). `releases/latest` devuelve **v7.0.0-beta.3** (2026-11-28) porque las betas no están marcadas como prerelease; la última estable real es **v6.2.0**, 2026-06-26 [V] (`gh api repos/knadh/listmonk/releases`).
2. **Licencia.** AGPL-3.0 [V] https://github.com/knadh/listmonk/blob/master/LICENSE. Sin términos adicionales, sin edición de pago.
3. **Servicio alojado.** Permitido; si se modifica, AGPL §13.
4. **Marca.** No hay política publicada (búsqueda de «trademark» en el repo: solo el texto de la licencia) [V]. El sitio menciona «One-click hosted listmonk instances from various 3rd party providers» [V] https://listmonk.app/, lo que indica tolerancia al hosting por terceros.
5. **SSO.** OIDC genérico nativo y gratuito desde v4.1.0 (2024-11-12): «Support for OIDC (OpenID Connect) authentication» [V] notas de la versión v4.1.0; doc con Keycloak, Authentik y Google y creación automática de usuarios [V] https://listmonk.app/docs/oidc/.
6. **Aprovisionamiento y derechos.** API [V] https://listmonk.app/docs/apis/subscribers/: `GET /api/subscribers/{id}/export` (exporta todos los datos del suscriptor), `DELETE /api/subscribers/{id}`, `PUT …/blocklist`, borrado masivo por consulta. Autenticación BasicAuth o token de usuario API [V] https://listmonk.app/docs/apis/apis/. Además hay autoservicio de exportación y borrado para el suscriptor [I].
7. **Datos personales.** Suscriptores (correo, nombre, atributos JSON libres), historial de envíos, aperturas y clics, rebotes [I].
8. **Recursos.** Sin mínimo formal. El sitio da una referencia [V] https://listmonk.app/: campaña de más de 7 millones de correos con «peak RAM usage of 57 MB». Dependencia única: PostgreSQL ≥ 12 [V] https://listmonk.app/docs/installation/. Estimación 256 MB más Postgres [I].
9. **Multi-tenant.** No. Desde v4.1.0 hay multiusuario con roles y permisos por lista [V], pero no aislamiento entre empresas (SMTP, plantillas y ajustes son globales) [I]. Instancia por cliente.
10. **Precio.** No existe oferta alojada oficial [V]. Comparables SaaS no verificados hoy.

---

## 6. Metabase (edición OSS)

1. **Repo y versión.** https://github.com/metabase/metabase (rama `master`). **v0.65.7**, 2026-11-29 [V].
2. **Licencia.** AGPL-3.0 fuera de `enterprise/`; dentro, Metabase Commercial License [V] https://github.com/metabase/metabase/blob/master/LICENSE.txt — «Outside of the top-level "enterprise" directory, source code in a given file is licensed under the AGPL». Binarios: la imagen `metabase/metabase` es AGPL y `metabase/metabase-enterprise` es comercial [V, mismo archivo]. `enterprise/LICENSE.txt`: «Access to files in this directory … does not constitute permission to use this code» [V].
3. **Servicio alojado.** Permitido con el binario OSS. Si se modifica, AGPL §13. Para **incrustar** (iframes) hay tres vías [V] https://www.metabase.com/license/: cumplir la AGPL, cumplir la Embedding License («which includes leaving the "Powered by Metabase" logo on embedded artifacts») o comprar licencia comercial.
4. **Marca.** Hay guía de marca, breve [V] https://www.metabase.com/brand: «Please don't modify it … or use it in a way that would imply false association or endorsement». No dice nada explícito sobre «Metabase hosting» ni sobre nombres de producto. El white-label es de pago («Whitelabel ready» en Pro) [V] https://www.metabase.com/pricing/.
5. **SSO.** OIDC **de pago**: la documentación lista «OIDC-based authentication», SAML y JWT bajo «Paid SSO options» [V] https://www.metabase.com/docs/latest/people-and-groups/start. En la edición libre: Google Sign-In y LDAP [V, misma página].
6. **Aprovisionamiento y derechos.** API REST con claves de API [V, misma página]; endpoints de usuario `POST /api/user` y `DELETE /api/user/:id` [I, no confirmados hoy]. SCIM es de pago [I]. **No hay borrado de cuenta**: «Metabase doesn't explicitly support account deletion. Instead, Metabase deactivates accounts» [V] https://www.metabase.com/docs/latest/people-and-groups/managing. Para supresión real habría que intervenir la base de aplicación.
7. **Datos personales.** Usuarios (nombre, correo, contraseña con hash, historial de inicio de sesión), consultas guardadas y resultados en caché; los datos analizados viven en las bases del cliente, con credenciales de conexión guardadas en la base de aplicación [I].
8. **Recursos.** Oficial [V] https://www.metabase.com/learn/metabase-basics/administration/administration-and-operation/metabase-at-scale: «a single-core machine with 2 gigabytes of RAM should be more than enough for solo users or small teams»; «For every 20 concurrent users, figure roughly need 1 CPU core and 1GB of RAM». Base de aplicación: H2 embebida solo para pruebas; PostgreSQL o MySQL en producción [V] https://www.metabase.com/docs/latest/installation-and-operation/running-metabase-on-docker.
9. **Multi-tenant.** No en OSS: «Multi-tenant embedded analytics» y la segregación de datos por inquilino son Pro [V] https://www.metabase.com/pricing/. Instancia por cliente.
10. **Precio oficial.** Metabase Cloud Starter $100/mes más $6 por usuario; Pro $575/mes más $12 por usuario [V] https://www.metabase.com/pricing/.

---

## 7. Vaultwarden

1. **Repo y versión.** https://github.com/dani-garcia/vaultwarden (rama `main`). **1.37.5**, 2026-11-01 [V].
2. **Licencia.** AGPL-3.0 [V] https://github.com/dani-garcia/vaultwarden/blob/main/LICENSE.txt. Sin términos adicionales. La bóveda web que sirve es el cliente web de Bitwarden parcheado, repo aparte con licencia GPL-3.0 [V] https://github.com/dani-garcia/bw_web_builds («Scripts and CI to patch (including branding) and build the Bitwarden web client»).
3. **Servicio alojado.** Permitido; si se modifica el servidor, AGPL §13.
4. **Marca.** Vaultwarden no publica política propia. El README declara: «This project is not associated with Bitwarden or Bitwarden, Inc.» [V]. El riesgo es la marca **Bitwarden**, cuyos clientes oficiales (apps y extensiones) son los que usará el cliente final. Política de Bitwarden [V] https://github.com/bitwarden/server/blob/main/TRADEMARK_GUIDELINES.md: «Our Marks may not be applied to products or services provided by anyone else» y «You may not use or register … the Marks as part of your own … product name, service name». Es decir: no llamar al servicio «Bitwarden gestionado» ni usar su logo; describirlo como compatible con los clientes Bitwarden es uso descriptivo [I].
5. **SSO.** OIDC genérico nativo y gratuito desde 1.35.0 (2025-12-27): «Implemented support for SSO with OpenID Connect» [V] notas de la versión; configuración con `SSO_ENABLED`, `SSO_AUTHORITY`, `SSO_ONLY` [V] https://github.com/dani-garcia/vaultwarden/wiki/Enabling-SSO-support-using-OpenId-Connect. Límite importante: «A master password will still be required and not controlled by the SSO» [V].
6. **Aprovisionamiento y derechos.** No hay API pública documentada de administración; existe el panel `/admin` protegido por `ADMIN_TOKEN` (invitar, borrar usuarios) [V sobre la existencia del token en https://github.com/dani-garcia/vaultwarden/blob/main/.env.template; I sobre las acciones]. Altas controladas con `SIGNUPS_ALLOWED`, `INVITATIONS_ALLOWED`, `ORG_CREATION_USERS` [V]. Exportación: el propio usuario exporta su bóveda desde el cliente; el operador no puede (cifrado de extremo a extremo) [I]. El README menciona compatibilidad con Directory Connector [V].
7. **Datos personales.** Correo y nombre del usuario, bóveda cifrada (contraseñas, notas, tarjetas, identidades), adjuntos cifrados, hash de la contraseña maestra, secretos de 2FA, registro de eventos de organización, IP en logs [I].
8. **Recursos.** Sin cifra oficial. El README lo presenta como alternativa a «the official resource-heavy service» [V]. Base SQLite por defecto, MySQL o PostgreSQL [V] `.env.template`. Estimación 128–256 MB [I].
9. **Multi-tenant.** Parcial: admite varias organizaciones en una instancia [V] README, pero los usuarios, el panel admin y la configuración (SSO, SMTP) son globales; no hay aislamiento entre empresas [I]. Instancia por cliente.
10. **Precio.** Sin oferta oficial. Comparable: Bitwarden Teams $4 y Enterprise $6 por usuario/mes [V] https://bitwarden.com/pricing/business/.

---

## 8. Kopia

1. **Repo y versión.** https://github.com/kopia/kopia (rama `master`). **v0.23.1**, 2026-06-16 [V].
2. **Licencia.** Apache-2.0 [V] https://github.com/kopia/kopia/blob/master/LICENSE. Sin términos adicionales ni edición de pago.
3. **Servicio alojado.** Permitido, modificado o no, sin obligación de publicar código. Apache §6: «This License does not grant permission to use the trade names, trademarks, service marks, or product names of the Licensor» [V].
4. **Marca.** No hay política publicada (búsqueda en el repo: solo el texto de la licencia) [V]. Aplica la cláusula §6 anterior.
5. **SSO.** Ninguno. El Repository Server autentica con usuario y contraseña propios (`kopia server user add usuario@host`) [V] https://kopia.io/docs/repository-server/. No hay OIDC, SAML ni LDAP para ese acceso [I; la doc no los menciona].
6. **Aprovisionamiento y derechos.** CLI: `kopia server user add/set/delete` y ACL [V, misma doc]. Borrado de datos: eliminar las instantáneas del usuario y ejecutar mantenimiento (`kopia snapshot delete`, `kopia maintenance`) [I]. No hay API de administración documentada para terceros.
7. **Datos personales.** Contenido de los respaldos (cualquier dato del cliente, cifrado con la contraseña del repositorio), nombres de usuario y host, rutas de archivos [I]. Si el proveedor opera el servidor de repositorio, conoce la contraseña del repositorio: no es «conocimiento cero» frente al operador [I].
8. **Recursos.** Sin cifra oficial. Sin base de datos; necesita almacenamiento de objetos o de archivos (S3 y compatibles, GCS, WebDAV, SFTP, Rclone) [V] README. La RAM depende del tamaño del índice del repositorio; estimación 512 MB–2 GB [I].
9. **Multi-tenant.** No en sentido de aislamiento entre empresas: un servidor expone un solo repositorio con varios usuarios y ACL, todos bajo la misma clave [V sobre usuarios y ACL; I sobre la clave compartida]. Un repositorio (y servidor) por cliente.
10. **Precio.** Sin oferta oficial. El costo comparable es el almacenamiento de objetos del proveedor elegido; no verifiqué una cifra hoy.

---

## 9. Uptime Kuma

1. **Repo y versión.** https://github.com/louislam/uptime-kuma (rama `master`). **2.5.12**, 2026-11-17 [V].
2. **Licencia.** MIT [V] https://github.com/louislam/uptime-kuma/blob/master/LICENSE. Sin términos adicionales.
3. **Servicio alojado.** Permitido, modificado o no, sin obligaciones más allá de conservar el aviso de copyright al redistribuir.
4. **Marca.** No hay política publicada [V, README y wiki sin mención].
5. **SSO.** Ninguno nativo. El PR de OIDC (#6161) se cerró sin fusionar y las peticiones de SSO están cerradas [V] https://github.com/louislam/uptime-kuma/pull/6161. Alternativa: desactivar la autenticación propia («Disable Auth», presente en `server/auth.ts` y `Security.vue`) y proteger con un proxy autenticado (forward-auth) [V sobre la existencia del ajuste; I sobre el patrón].
6. **Aprovisionamiento y derechos.** No hay API REST de administración documentada (las páginas de API del wiki no existen) [V]. Restablecer contraseña por CLI [V] https://github.com/louislam/uptime-kuma/wiki/Reset-Password-via-CLI. Casi no guarda datos de personas, así que el impacto es bajo.
7. **Datos personales.** Usuario administrador, destinos de notificación (correos, teléfonos, tokens de Telegram/Slack), URLs y credenciales de los monitores [I].
8. **Recursos.** Sin cifra de RAM. Oficial [V] https://github.com/louislam/uptime-kuma/wiki/%F0%9F%94%A7-How-to-Install: Node.js ≥ 20.4, SQLite o MariaDB, sistema de archivos con bloqueos POSIX (no NFS). Estimación 256–512 MB [I].
9. **Multi-tenant.** No, y ni siquiera multiusuario: la petición «Add basic multiple admin users support» (#3571) sigue abierta [V] https://github.com/louislam/uptime-kuma/issues/3571. Instancia por cliente obligada.
10. **Precio.** Sin oferta oficial. Comparable: UptimeRobot desde $9–10/mes en el plan de entrada de pago [V] https://uptimerobot.com/pricing/.

---

## 10. Umami

1. **Repo y versión.** https://github.com/umami-software/umami (rama `master`). **v3.5.0**, 2026-11-12 [V].
2. **Licencia.** MIT [V] https://github.com/umami-software/umami/blob/master/LICENSE. Sin carpeta enterprise ni términos adicionales en el repo (búsqueda de «trademark»: 0) [V].
3. **Servicio alojado.** Permitido, modificado o no.
4. **Marca.** No hay política publicada [V, búsqueda en el repo].
5. **SSO.** Ninguno en la edición libre: la petición «External auth/OIDC» (#3163) sigue abierta y no hay código OIDC en el repo [V] https://github.com/umami-software/umami/issues/3163. SAML SSO solo en el plan Enterprise de la nube [V] https://umami.is/pricing. Alternativa libre: ninguna documentada.
6. **Aprovisionamiento y derechos.** API con rutas de usuarios; `POST` y `DELETE /api/users/{userId}` existen en el código, con control de permiso de administrador [V] https://github.com/umami-software/umami/blob/master/src/app/api/users/%5BuserId%5D/route.ts. La doc de la API no cargó como texto (se renderiza en el navegador). Los visitantes medidos no son identificables por diseño, así que los derechos aplican sobre todo a las cuentas del panel.
7. **Datos personales.** «Umami collects pageviews, referrer URLs, browsers, operating systems, device types, and approximate location»; el rastreador no usa cookies [V] https://umami.is/docs/faq. Cuentas del panel: usuario y contraseña con hash [I].
8. **Recursos.** Sin cifra de RAM. Oficial [V] https://umami.is/docs/install: Node.js ≥ 20.19 (22 LTS recomendado) y PostgreSQL ≥ 12.14 (única base soportada). Estimación 512 MB [I].
9. **Multi-tenant.** Parcial: equipos («Teams») que agrupan sitios y miembros [V, aparecen en la tabla de precios y en el producto], sin aislamiento fuerte entre empresas [I]. Instancia por cliente recomendable.
10. **Precio oficial.** Umami Cloud: Hobby $0 (100 mil eventos/mes), Pro $20/mes (1 millón de eventos), Enterprise $200/mes [V] https://umami.is/pricing.

---

## 11. BookStack

1. **Repo y versión.** El repo principal ahora es Codeberg: https://codeberg.org/bookstack/bookstack; GitHub (`BookStackApp/BookStack`) queda como espejo con la descripción «NOW MANAGED ON CODEBERG» [V]. **v26.09.3**, 2026-11-11 [V] en ambos (`codeberg.org/api/v1/repos/bookstack/bookstack/releases/latest`).
2. **Licencia.** MIT [V] https://codeberg.org/bookstack/bookstack/src/branch/development/LICENSE. Sin términos adicionales ni edición de pago.
3. **Servicio alojado.** Permitido, modificado o no.
4. **Marca.** No encontré política publicada: `bookstackapp.com/about/trademark/` y `/trademark/` dan 404 y el README solo habla de la licencia MIT [V]. La doc oficial enlaza a un proveedor externo de hosting gestionado, señal de tolerancia [V] https://www.bookstackapp.com/docs/admin/installation/.
5. **SSO.** OIDC genérico nativo y gratuito, con autodescubrimiento y alta automática de usuarios [V] https://www.bookstackapp.com/docs/admin/oidc-auth/ («OpenID Connect (OIDC) can be used within BookStack as a primary method of authentication»). Versión de introducción: v21.10 [I]. También LDAP y SAML2 nativos [V, enlaces de la doc].
6. **Aprovisionamiento y derechos.** API REST [V] https://demo.bookstackapp.com/api/docs: `/api/users` (crear, listar, actualizar) y `DELETE /api/users/{id}` con `migrate_ownership_id` para traspasar el contenido; exportación de libros, capítulos y páginas (HTML, PDF, texto, Markdown, ZIP).
7. **Datos personales.** Usuarios (nombre, correo, contraseña con hash, avatar), contenido redactado, registro de auditoría y actividad con IP [I].
8. **Recursos.** Sin cifra de RAM. Oficial [V] https://www.bookstackapp.com/docs/admin/installation/: PHP ≥ 8.2 y MySQL ≥ 8.0 o MariaDB ≥ 10.6. Estimación 512 MB [I].
9. **Multi-tenant.** No; la doc habla de «Multiple Instances» como forma de separar [V, índice de https://www.bookstackapp.com/docs/admin/security/]. Instancia por cliente.
10. **Precio.** Sin nube oficial. Planes de soporte oficiales: Professional £450/año, Enterprise £4.500/año [V] https://www.bookstackapp.com/support/. Hosting de un tercero enlazado desde la doc: $20/mes [V] https://zenith.hosting/host/bookstack.

---

## 12. Paperless-ngx

1. **Repo y versión.** https://github.com/paperless-ngx/paperless-ngx (rama `dev`; estable en `main`). **v3.5.1**, 2026-11-18 [V].
2. **Licencia.** GPL-3.0 [V] https://github.com/paperless-ngx/paperless-ngx/blob/dev/LICENSE. Sin términos adicionales ni edición de pago.
3. **Servicio alojado.** Permitido, modificado o no, sin obligación de publicar código mientras no se entreguen copias.
4. **Marca.** No hay política publicada (búsqueda en el repo: solo el texto de la licencia) [V].
5. **SSO.** OIDC genérico nativo y gratuito vía django-allauth desde 2.5.0: «Feature: OIDC & social authentication» [V] https://github.com/paperless-ngx/paperless-ngx/blob/main/docs/changelog.md. Configuración con `PAPERLESS_APPS=allauth.socialaccount.providers.openid_connect` y `PAPERLESS_SOCIALACCOUNT_PROVIDERS`; alta automática con `PAPERLESS_SOCIAL_AUTO_SIGNUP`; `PAPERLESS_DISABLE_REGULAR_LOGIN` [V] https://github.com/paperless-ngx/paperless-ngx/blob/main/docs/configuration.md. Alternativa: cabecera de proxy autenticado con `PAPERLESS_ENABLE_HTTP_REMOTE_USER` [V].
6. **Aprovisionamiento y derechos.** API REST con token [V] https://github.com/paperless-ngx/paperless-ngx/blob/main/docs/api.md; rutas `/api/users/`, `/api/groups/`, `/api/documents/` y papelera `/api/trash/` registradas en el código [V] https://github.com/paperless-ngx/paperless-ngx/blob/main/src/paperless/urls.py. Exportación completa con el comando `document_exporter` [V] https://github.com/paperless-ngx/paperless-ngx/blob/main/docs/administration.md. Atención: el borrado pasa por papelera antes de ser definitivo [V, usage.md menciona «trash»].
7. **Datos personales.** Documentos escaneados (facturas, contratos, documentos de identidad), texto OCR indexado, metadatos y corresponsales, cuentas de correo configuradas para ingesta con sus credenciales, usuarios [I].
8. **Recursos.** Sin cifra mínima oficial; la doc solo dice que funciona en Raspberry Pi 3 B con el OCR muy lento [V] https://github.com/paperless-ngx/paperless-ngx/blob/main/docs/faq.md. Dependencias [V] setup.md: broker compatible con Redis (obligatorio), PostgreSQL recomendado, MariaDB o SQLite. Estimación 2 GB por el OCR [I].
9. **Multi-tenant.** No. Tiene «multi-user permissions» por documento y objeto [V] https://github.com/paperless-ngx/paperless-ngx/blob/main/docs/index.md, pero no aislamiento entre empresas. Instancia por cliente.
10. **Precio.** No existe oferta oficial. Comparables no verificados hoy.

---

## 13. Snipe-IT

1. **Repo y versión.** https://github.com/grokability/snipe-it (rama `master`). **v8.8.4**, 2026-11-20 [V].
2. **Licencia.** AGPL-3.0 [V] https://github.com/grokability/snipe-it/blob/master/LICENSE. Sin términos adicionales en el archivo ni carpeta enterprise.
3. **Servicio alojado.** Permitido; si se modifica, AGPL §13.
4. **Marca.** No encontré política publicada: `snipeitapp.com/trademark`, `/trademarks` y `/legal/trademark` dan 404 y la página de hosting no enlaza ninguna [V]. El upstream vende su propio hosting, así que competir con el nombre «Snipe-IT hosting» es terreno sin regla escrita [I].
5. **SSO.** Sin inicio de sesión OIDC genérico. Libres y nativos: SAML, LDAP/Active Directory y Google Secure LDAP [V] README y https://snipe-it.readme.io/docs/saml; inicio de sesión con Google Workspace (Socialite) y cabecera de proxy autenticado `REMOTE_USER` configurable [V] https://github.com/grokability/snipe-it/blob/master/resources/lang/en-US/admin/settings/general.php y `composer.json`. En `master` existe validación de tokens OIDC (JWT) solo para autenticar la **API**, no para el login web (`app/Services/Oidc/OidcTokenValidator.php`, `app/Auth/OidcGuard.php`) [V]; no confirmé si ya está en v8.8.4.
6. **Aprovisionamiento y derechos.** SCIM (`laravel-scim-server` en `composer.json`) [V] https://snipe-it.readme.io/docs/scim; API REST `/users` [V] https://snipe-it.readme.io/reference/users; sincronización LDAP. El borrado es lógico y la supresión definitiva exige purga: «PERMANENTLY delete all soft-deleted items and users» [V] archivo de idioma y https://snipe-it.readme.io/docs/purge.
7. **Datos personales.** Empleados (nombre, correo, teléfono, cargo, ubicación, jefatura), activos asignados, historial de entregas y aceptaciones firmadas [I].
8. **Recursos.** Sin cifra de RAM. Oficial [V] https://snipe-it.readme.io/docs/installation: PHP ≥ 8.2 y < 8.6, MySQL 5.7+ o MariaDB. Estimación 1 GB [I].
9. **Multi-tenant.** «Multi-Tenancy (ish)»: Full Multiple Company Support filtra listas, búsquedas, exportaciones y API por empresa, pero es un filtro de visibilidad dentro de una instancia, no aislamiento [V] https://snipe-it.readme.io/docs/multi-tenancy-ish. Instancia por cliente.
10. **Precio oficial.** Hosting Basic $39,99/mes ($399,99/año), Small Business $99,99/mes, Dedicated $249,99/mes [V] https://snipeitapp.com/hosting.

---

## Tabla resumen

| Proyecto | Versión (fecha) | Licencia SPDX | Términos adicionales | OIDC en edición libre | Política de marca | RAM mínima |
|---|---|---|---|---|---|---|
| Chatwoot | v4.20.2 (2026-11-28) | MIT | `enterprise/` propietaria, de pago por asiento | No. Google OAuth; SAML solo Enterprise | No publicada; white-label es de pago | 4 GB [V] |
| DocuSeal | 3.4.0 (2026-11-23) | AGPL-3.0 | §7(b): conservar la atribución DocuSeal en la interfaz | No. SSO/SAML solo Pro | No publicada; manda el §7(b) | 1 GB [I] |
| Easy!Appointments | 1.6.1 (2026-10-19) | GPL-3.0 | Ninguno; venden licencia white-label (€50 / €500) | No. LDAP desde 1.5.0 | No publicada | 256–512 MB [I] |
| Nextcloud server | v35.0.3 (2026-11-12) | AGPL-3.0 | Ninguno en la licencia | Sí, app oficial `user_oidc` (gratis) | Sí, estricta: hosting comercial con la marca requiere permiso | 128 MB/proceso mín., 512 MB recom. [V] |
| listmonk | v6.2.0 (2026-06-26); v7 en beta | AGPL-3.0 | Ninguno | Sí, nativo desde v4.1.0 | No publicada | 57 MB de pico citados [V]; sin mínimo formal |
| Metabase OSS | v0.65.7 (2026-11-29) | AGPL-3.0 | `enterprise/` comercial; incrustar exige AGPL, logo «Powered by» o licencia | No, OIDC/SAML/JWT son de pago. Google y LDAP | Guía de marca breve; white-label de pago | 2 GB, 1 núcleo [V] |
| Vaultwarden | 1.37.5 (2026-11-01) | AGPL-3.0 | Ninguno; bóveda web GPL-3.0 de Bitwarden | Sí, nativo desde 1.35.0 (sigue pidiendo contraseña maestra) | Propia no; aplica la de Bitwarden | 128–256 MB [I] |
| Kopia | v0.23.1 (2026-06-16) | Apache-2.0 | Ninguno (§6 no concede marcas) | No. Usuario y contraseña propios | No publicada | 512 MB–2 GB [I] |
| Uptime Kuma | 2.5.12 (2026-11-17) | MIT | Ninguno | No. Solo desactivar auth tras un proxy | No publicada | 256–512 MB [I] |
| Umami | v3.5.0 (2026-11-12) | MIT | Ninguno | No. SAML solo en la nube Enterprise | No publicada | 512 MB [I] |
| BookStack | v26.09.3 (2026-11-11) | MIT | Ninguno | Sí, nativo; también LDAP y SAML2 | No publicada | 512 MB [I] |
| Paperless-ngx | v3.5.1 (2026-11-18) | GPL-3.0 | Ninguno | Sí, nativo desde 2.5.0; también cabecera de proxy | No publicada | 2 GB [I] |
| Snipe-IT | v8.8.4 (2026-11-20) | AGPL-3.0 | Ninguno | No para login. SAML, LDAP, Google, `REMOTE_USER` | No publicada | 1 GB [I] |

## Lo que no pude verificar

- **Chatwoot**: existencia actual de una imagen o etiqueta Community sin la carpeta `enterprise/`; endpoint de exportación completa de las conversaciones de un contacto.
- **DocuSeal**: si la API REST funciona sin licencia Pro en la edición autoalojada (el README y la página de precios se contradicen); endpoint de borrado definitivo (solo vi archivado); requisitos de recursos.
- **Easy!Appointments**: texto de la licencia white-label (solo se entrega al comprar); requisitos de RAM.
- **Nextcloud**: condiciones y precio del programa para proveedores de servicio; app de exportación de cuenta (`user_migration`).
- **listmonk**: autoservicio de exportación/borrado del suscriptor; precios de comparables.
- **Metabase**: endpoints exactos de usuario en la API (la referencia no cargó como texto); que SCIM sea de pago.
- **Vaultwarden**: acciones concretas del panel `/admin`; requisitos de recursos; la página de marca en bitwarden.com (404, usé el archivo del repo `bitwarden/server`).
- **Kopia**: ausencia de SSO (solo consta que la doc no lo menciona); requisitos de recursos; precio de almacenamiento comparable.
- **Uptime Kuma**: requisitos de RAM; patrón oficial de forward-auth.
- **Umami**: documentación de la API de usuarios (se renderiza en el navegador; verifiqué las rutas en el código); requisitos de RAM.
- **BookStack**: versión en que se introdujo OIDC (v21.10 es de memoria); requisitos de RAM.
- **Paperless-ngx**: `docs.paperless-ngx.com` devuelve 403 a clientes automáticos; usé los mismos documentos desde la rama `main` del repo. Requisitos de RAM y precios de comparables.
- **Snipe-IT**: si la autenticación OIDC de la API ya está en v8.8.4 o solo en `master`; requisitos de RAM.
- **Transversal**: todas las categorías de datos personales (punto 7) son inferidas del modelo de cada producto salvo donde se indica; ningún proyecto publica un inventario formal.
