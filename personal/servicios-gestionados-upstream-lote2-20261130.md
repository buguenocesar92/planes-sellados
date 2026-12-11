# Servicios gestionados sobre software libre — verificación upstream, lote 2

Fecha de verificación: 2026-11-30. Caso evaluado: hosting administrado de pago, **una instancia por cliente**, código
**sin modificar**, nombre comercial propio para el servicio, sin apropiarse de la marca del proyecto.

Método: `gh api repos/<owner>/<repo>/license`, `.../releases`, lectura del LICENSE crudo de la rama por defecto,
README y docs oficiales. La imagen exacta de cada kit se tomó de la línea `image:` del compose local.

Leyenda: **[V]** verificado hoy contra la fuente citada · **[I]** inferido (no hay fuente oficial o no se pudo abrir).

Esto no es asesoría legal: los veredictos son la lectura literal de las licencias y políticas publicadas.

## Hallazgos que cambian decisiones

1. **SigNoz: el kit usa la imagen Enterprise.** `signoz/signoz` se construye desde `cmd/enterprise`; la build MIT
   es `signoz/signoz-community`. El código `ee/` solo puede usarse en producción con licencia Enterprise.
2. **File Browser está archivado** (2026-09-01): sin más releases ni parches de seguridad; quedan dos clases de
   vulnerabilidad sin corregir declaradas por el propio proyecto.
3. **Rallly pide licencia de pago para instancias multiusuario** (Plus 49 USD hasta 5 usuarios, Organization
   499 USD hasta 50). Es «honor system», pero es la condición publicada por el autor.
4. **OIDC es de pago en OpenProject, SigNoz e Infisical**; no existe en Ghost, Kimai (núcleo), changedetection.io,
   File Browser.
5. **Marca con reglas explícitas que afectan el nombre del servicio y los subdominios:** Mautic (prohíbe la marca en
   dominios y subdominios), Ghost («Hosting for Ghost», nunca «Ghost Hosting»; sin logo), LibreTranslate (ofrecerlo
   como servicio cloud con automatización se considera «modificado»: no se puede usar el nombre en el servicio),
   changedetection.io (nombre y logo fuera de Apache-2.0).
6. **Versiones fijadas en los kits atrasadas** respecto de upstream en casi todos (detalle por proyecto). Memos cambió
   de esquema de versión (`0.31.0` → `26.11.3`); changedetection.io saltó a `0.70.x`.

Nota común a AGPL-3.0 (Homebox, FreshRSS, Rallly, Vikunja, Kimai, LibreTranslate, Gokapi): la §13 obliga a ofrecer el
código fuente a los usuarios remotos **solo si se modifica** el programa. Sin modificar no hay obligación adicional
para ofrecerlo como servicio; ningún LICENSE de este lote trae términos §7 añadidos [V: se compararon cabecera y cola
de cada archivo, todos son el texto estándar].

---

## Homebox (`inventario-homebox-supabase`)

1. Repo: https://github.com/sysadminsmedia/homebox (fork mantenido del original archivado) [V]. Última estable
   **v0.27.1**, 2026-10-23 [V: releases]. El kit fija `0.26.2-rootless`.
2. Licencia **AGPL-3.0** [V: https://github.com/sysadminsmedia/homebox/blob/main/LICENSE]. Sin carpeta `ee/` ni
   términos adicionales [V].
3. Marca: no hay página ni archivo de política de marca en el repo [V: búsqueda en el repo]. Sin política publicada.
4. **Permitido.**
5. OIDC: **sí, nativo** (`HBOX_OIDC_ENABLED`, `HBOX_OIDC_ISSUER_URL`, `HBOX_OIDC_CLIENT_ID`…) [V:
   https://github.com/sysadminsmedia/homebox/blob/main/docs/src/content/docs/en/quick-start/configure/oidc.mdx].
6. Datos personales: cuenta (nombre, correo, hash de contraseña, identidad OIDC), inventario del hogar/empresa,
   adjuntos y fotos [I]. Exportación CSV del inventario y API REST [I]; sin herramienta específica de
   exportación/borrado por titular [I].
7. Recursos: «idle memory usage is less than 50MB for the whole container» [V: README]. SQLite o PostgreSQL.
   Estimación con Postgres: 256–512 MB [I].

## Mautic (`marketing-mautic-mysql`)

1. Repo: https://github.com/mautic/mautic, rama por defecto `7.x` [V]. Última estable **7.2.3**, 2026-11-25 [V].
   El kit usa una imagen propia `hefesto-marketing-mautic:7.2.1` (construida localmente).
2. Licencia **GPL-3.0-or-later** («either version 3 of the License, or (at your option) any later version»;
   GitHub la marca NOASSERTION por el encabezado) [V: https://github.com/mautic/mautic/blob/7.x/LICENSE.txt]. Sin
   `ee/`. El LICENSE declara: «Mautic is a trademark of the Mautic project of the Open Source Collective» [V].
3. Marca: política oficial en https://contribute.mautic.org/policies/trademark [V]:
   - «A hosting company can state that it “hosts, configures and supports Mautic”, but it can’t say that it offers a
     solution called “Mautic-as-a-Service.”»
   - «You may not use the Mautic Trademarks in any domain name or sub-domain name, in part or whole».
   - «You may not use the Mautic Trademarks in a company name, in part or in whole».
   - Uso de logos y marca «for your own purposes»: «you must first obtain a license»
     [V: https://mautic.org/about/trademark].
4. **Permitido con condición:** nombre comercial propio, sin «Mautic» en el nombre del servicio ni en dominios o
   **subdominios** (p. ej. `mautic.cliente.cl` infringe la política); se puede decir que se «aloja, configura y
   soporta Mautic».
5. OIDC: SAML nativo [V: `app/bundles/CoreBundle/Loader/EnvVars/SAMLEnvVars.php` en 7.x]. Existe la entidad
   `UserBundle/Entity/OidcSubjectId.php` en 7.x [V], pero no se pudo abrir la documentación de autenticación (404):
   OIDC genérico **sin confirmar** [I].
6. Datos personales: contactos/leads (nombre, correo, teléfono, IP, geolocalización, historial de navegación y de
   correos, puntuación), usuarios internos [I]. API REST de contactos con alta/edición/borrado y exportación CSV
   [I]; trae preferencias de «Do Not Contact» [I].
7. Recursos: PHP 8.2–8.5, MySQL ≥ 8.4 o MariaDB ≥ 10.11 [V: https://mautic.org/mautic-requirements/]. No publica
   RAM/CPU; recomienda VPS, no hosting compartido [V]. Estimación: 2 vCPU / 2–4 GB con MySQL y cron [I].

## Memos (`notas-memos-supabase`)

1. Repo: https://github.com/usememos/memos [V]. Última estable **26.11.3**, 2026-11-28 [V]. Cambió el esquema:
   «Releases are tagged `YY.MM.N`… no `v` prefix» [V: README]. El kit fija `0.31.0` (2026-09-19).
2. Licencia **MIT** [V: https://github.com/usememos/memos/blob/main/LICENSE]. Sin términos adicionales.
3. Marca: sin política publicada en el repo [V: búsqueda].
4. **Permitido.**
5. OIDC: **sí, nativo vía OAuth2 genérico** (se configuran `authUrl`, `tokenUrl`, `userInfoUrl` y `fieldMapping`)
   [V: https://usememos.com/docs/configuration/authentication]. No documenta discovery OIDC ni validación de
   ID token: funciona con IdP OIDC por sus endpoints OAuth2 [I].
6. Datos personales: cuenta (usuario, correo, hash), notas y adjuntos de contenido libre [I]. API REST/gRPC para
   listar y borrar memos y usuarios [I]; sin exportación por titular dedicada [I].
7. Recursos: sin cifra oficial hallada. Binario Go único con SQLite/Postgres/MySQL; estimación 128–256 MB [I].

## Langfuse (`observabilidad-ia-langfuse`)

1. Repo: https://github.com/langfuse/langfuse [V]. Última estable **v4.88.0**, 2026-11-26 [V]. El kit fija por
   digest (sin etiqueta legible); **MinIO va en `:latest`** (sin fijar).
2. Licencia **MIT con excepción `ee/`** (GitHub: NOASSERTION). Copyright «2023-2026 ClickHouse, Inc.» [V:
   https://github.com/langfuse/langfuse/blob/main/LICENSE]: «All content that resides under the "ee/",
   "web/src/ee/", "worker/src/ee/", and/or "packages/shared/src/server/ee/" directories… is licensed under the
   license defined in "ee/LICENSE"». El `ee/LICENSE` [V:
   https://github.com/langfuse/langfuse/blob/main/ee/LICENSE]: el software Enterprise «may only be used, if you…
   have a valid Langfuse Enterprise License»; y aclara que el núcleo «can be used and run without infringing the
   below license». Docs: «Everything outside the `/ee` folders is MIT-licensed… Fork it, extend it, ship it—even in
   commercial products» [V: https://langfuse.com/docs/open-source]. No hay cláusula que prohíba ofrecerlo como
   servicio.
3. Marca: la página de open source no contiene declaración de marca [V]; sin política hallada.
4. **Permitido con condición:** no activar funciones Enterprise sin license key (roles por proyecto, retención,
   audit logs, SCIM, personalización de UI, Organization/Instance Management API) [V:
   https://langfuse.com/self-hosting/license-key]. La personalización de UI (marca blanca) es Enterprise.
5. OIDC: **sí, nativo** (`AUTH_CUSTOM_CLIENT_ID`, `AUTH_CUSTOM_CLIENT_SECRET`, `AUTH_CUSTOM_ISSUER`,
   `AUTH_CUSTOM_NAME`) [V: https://langfuse.com/self-hosting/security/authentication-and-sso]. La página no lo
   condiciona a licencia; «All core Langfuse features and APIs are available in the open-source edition without a
   license key» [V].
6. Datos personales: usuarios de la consola (nombre, correo) y, sobre todo, **trazas de LLM** con prompts,
   respuestas, `userId`, `sessionId` y metadatos, que pueden contener cualquier dato personal [V/I]. Borrado: **sí**
   — `DELETE /api/public/traces/{traceId}` y `DELETE /api/public/traces` (lote), borrado de cuenta desde la UI; no
   borra datos copiados a datasets [V: https://langfuse.com/docs/administration/data-deletion]. Exportación por
   titular: no documentada en esa página [V]; hay API pública de lectura de trazas [I].
7. Recursos: «at least 4 cores, 16 GiB memory, 100 GiB disk» [V:
   https://langfuse.com/self-hosting/deployment/docker-compose]. Dependencias: web, worker, ClickHouse, MinIO/S3,
   Redis, Postgres [V].

## SigNoz (`observabilidad-signoz`)

1. Repo: https://github.com/SigNoz/signoz [V]. Última estable **v0.152.0**, 2026-11-26 [V]. El kit fija
   `signoz/signoz:v0.146.0` y `signoz-otel-collector:v0.144.14`.
2. Licencia **MIT con excepción `ee/`** (NOASSERTION) [V: https://github.com/SigNoz/signoz/blob/main/LICENSE]:
   «All content that resides under the "ee/" and the "cmd/enterprise/" directory… is licensed under the license
   defined in "ee/LICENSE"». `ee/LICENSE` [V: https://github.com/SigNoz/signoz/blob/main/ee/LICENSE]: «may only be
   used in production, if you… have a valid SigNoz Enterprise license for the correct number of user seats… it is
   forbidden to copy, merge, publish, distribute, sublicense, and/or sell the Software».
   **La imagen `docker.io/signoz/signoz` es la build Enterprise** y `docker.io/signoz/signoz-community` la
   comunitaria [V: `DOCKER_REGISTRY_ENTERPRISE ?= docker.io/signoz/signoz`,
   `DOCKER_REGISTRY_COMMUNITY ?= docker.io/signoz/signoz-community` en
   https://github.com/SigNoz/signoz/blob/main/Makefile].
3. Marca: sin política hallada en el repo [V: búsqueda].
4. **Tal como está el kit: no permitido sin licencia comercial** (usa la imagen que incluye `ee/` y
   `cmd/enterprise/`, cláusula de `ee/LICENSE`). **Con `signoz/signoz-community`: permitido** (MIT).
5. OIDC: **no en Community**. «OIDC: Available on SigNoz Cloud and Enterprise Self-Hosted»; solo Google Workspace
   está en Community [V: https://signoz.io/docs/manage/administrator-guide/sso/overview/].
6. Datos personales: usuarios de la consola (nombre, correo, hash) y telemetría (logs, trazas, métricas) que puede
   arrastrar IPs, identificadores de usuario y cuerpos de petición según lo que envíe el cliente [I]. Sin API de
   exportación/borrado por titular; el borrado es por retención (TTL) en ClickHouse [I].
7. Recursos: «At least 4GB of memory allocated to Docker» [V: https://signoz.io/docs/install/docker/]; sin CPU/disco
   oficiales. Dependencias: ClickHouse + Keeper, otel-collector, Postgres/SQLite para metadatos [V: compose del
   kit]. Estimación realista: 4 vCPU / 8 GB / 50+ GB [I].

## OpenProject Community (`proyectos-openproject-postgresql-supabase`)

1. Repo: https://github.com/opf/openproject, rama por defecto `dev` [V]. Última estable real **v17.9.8**,
   2026-11-19 (GitHub marca como «latest» la v17.8.3, publicada el mismo día para la rama anterior) [V]. El kit
   fija `17.9.1-slim` y `hocuspocus:17.9.1`.
2. Licencia **GPL-3.0-only** («under the terms of the GNU General Public License version 3») [V:
   https://github.com/opf/openproject/blob/dev/COPYRIGHT y `/LICENSE`]. No hay carpeta con otra licencia: «all
   features, also the Enterprise add-ons, are developed under the GPL v3» [V:
   https://www.openproject.org/docs/enterprise-guide/enterprise-on-premises-guide/enterprise-on-premises-faq/]. Los
   add-ons Enterprise se desbloquean con un token de suscripción [V: misma página]. Sin cláusula contra el servicio
   alojado.
3. Marca: no hay página de marca entre las páginas legales oficiales [V: https://www.openproject.org/legal/ lista
   imprint, privacy, ToS, DPA, CLA; ninguna de marca]. Sin política publicada hallada.
4. **Permitido** (edición Community, sin token). Activar add-ons Enterprise exige suscripción.
5. OIDC: **no en Community**. «OpenID Connect providers is an Enterprise add-on» [V:
   https://www.openproject.org/docs/system-admin-guide/authentication/openid-providers/].
6. Datos personales: usuarios (nombre, correo, avatar, idioma, zona horaria), actividad, comentarios, registro de
   tiempo y costos por persona, adjuntos [I]. API v3 con borrado de usuario y borrado de cuenta desde la
   administración [I]; sin exportación por titular dedicada [I].
7. Recursos: «Quad Core CPU (>= 2ghz)», «4096 MB», «20 GB» para hasta 200 usuarios; PostgreSQL 16+ (recomendado 17)
   [V: https://www.openproject.org/docs/installation-and-operations/system-requirements/]. Memcached [V: compose].

## Ghost (`publicaciones-ghost-mysql`)

1. Repo: https://github.com/TryGhost/Ghost [V]. Última estable **v6.79.0**, 2026-11-24 [V]. El kit fija `6.70.0`.
2. Licencia **MIT**, «Copyright (c) 2013-2026 Ghost Foundation» [V:
   https://github.com/TryGhost/Ghost/blob/main/LICENSE]. Sin `ee/`. Sin restricción de servicio alojado.
3. Marca: https://ghost.org/trademark/ [V]:
   - «We consider managed services provided by others to be a separate product from our own».
   - «You do not use the logo on your managed service.» / «You make it clear that Ghost Foundation is not the source
     of the service.» / «You do not imply that Ghost Foundation sponsors or approves your service.»
   - «Do not prefix your offering with "Ghost." Use a trailing descriptor instead.» No: «Ghost Hosting»; sí:
     «Hosting for Ghost».
   - «You need permission to register or use a domain name that contains a Ghost mark in it.»
4. **Permitido con condición:** sin logo de Ghost, sin «Ghost» como prefijo del nombre, sin la marca en dominios,
   y dejando claro que el servicio no es de Ghost Foundation.
5. OIDC: **no**. Solo existe el contrato de adaptador SSO (`@tryghost/adapter-base-sso`), que exige escribir un
   adaptador propio [V: https://github.com/TryGhost/Ghost/blob/main/packages/adapters/sso-base/README.md]. El
   repo trae un plugin `better-auth/plugins/sso.ts` que menciona «team SSO is `@better-auth/sso`» [V], sin
   documentación pública de OIDC para autoalojados hallada [I].
6. Datos personales: staff (nombre, correo, hash), **miembros/suscriptores** (correo, nombre, suscripción y pagos
   vía Stripe, geolocalización, aperturas y clics de boletines), comentarios [I]. Admin API de members con
   exportación CSV y borrado [I].
7. Recursos: «A server with at least 1GB memory», Ubuntu 22.04/24.04/26.04, Node 22 o 24, MySQL 8.0 o 8.4 [V:
   https://docs.ghost.org/hosting].

## FreshRSS (`radar-freshrss-supabase`)

1. Repo: https://github.com/FreshRSS/FreshRSS, rama `edge` [V]. Última estable **1.31.0**, 2026-11-23 [V]. El kit
   fija `1.30.1`.
2. Licencia **AGPL-3.0** [V: https://github.com/FreshRSS/FreshRSS/blob/edge/LICENSE.txt]. Sin términos adicionales.
3. Marca: sin política hallada [V: búsqueda en el repo].
4. **Permitido.**
5. OIDC: **sí, nativo**. «Different login methods are supported: Web form…, HTTP Authentication…, OpenID Connect»
   [V: README].
6. Datos personales: cuenta (usuario, correo opcional, hash), suscripciones y artículos leídos/favoritos [I].
   Exportación OPML/JSON por usuario y CLI (`./cli/export-*`, `delete-user.php`) [I].
7. Recursos: «It even works on Raspberry Pi 1»; PHP 8.2+, PostgreSQL 10+ / SQLite / MariaDB 10.6+ / MySQL 8.0+ [V:
   README]. Estimación 128–256 MB [I].

## Rallly (`reuniones-rallly-supabase`)

1. Repo: https://github.com/lukevella/rallly [V]. Última estable **v4.17.2**, 2026-11-23 [V]. El kit fija `4.15.4`.
2. Licencia **AGPL-3.0-or-later** («AGPLv3 or any later version») [V: README y
   https://github.com/lukevella/rallly/blob/main/LICENSE]. Sin `ee/` ni §7 en el LICENSE [V]. **Término comercial
   fuera del LICENSE:** «Rallly is open-source and always free for personal use. If you want to run a multi-user
   setup, we ask that you purchase a license key.» Personal 1 usuario gratis; Plus hasta 5 por 49 USD;
   Organization hasta 50 por 499 USD; Enterprise desde 999 USD. «We operate an honor system for user limits… your
   instance will continue to function». Licencia perpetua para v4.x; la activación llama a `licensing.rallly.co`
   [V: https://github.com/lukevella/rallly/blob/main/apps/docs/self-hosting/licensing.mdx =
   https://support.rallly.co/self-hosting/licensing]. La página no trata el alojamiento para terceros ni la reventa.
3. Marca: sin política hallada [V: búsqueda].
4. **Permitido con condición:** la AGPL lo permite, pero el autor pide una license key por instancia con más de un
   usuario registrado (los votantes invitados no cuentan). Para un servicio de pago corresponde comprar una clave
   por instancia cliente o acordar un precio con el autor.
5. OIDC: **sí, nativo** (`OIDC_DISCOVERY_URL`, `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET`), sin mención de licencia [V:
   https://support.rallly.co/self-hosting/single-sign-on].
6. Datos personales: usuarios (nombre, correo, avatar), participantes de encuestas (nombre, correo opcional,
   disponibilidad), comentarios [I]. Borrado de cuenta desde la UI y panel de control de administración [I]; sin
   API de exportación por titular [I].
7. Recursos: sin cifra oficial hallada. Next.js + Postgres + SMTP; estimación 512 MB–1 GB [I].

## Infisical (`secretos-infisical`)

1. Repo: https://github.com/Infisical/infisical [V]. Última estable **v0.167.17**, 2026-11-27 [V]. El kit fija
   `v0.166.8`, con `postgres:14-alpine` y `redis:7.4-alpine`.
2. Licencia **MIT con excepción `ee/`** (NOASSERTION) [V: https://github.com/Infisical/infisical/blob/main/LICENSE]:
   «All content that resides under any "ee/" directory… [is] licensed under the license defined in "ee/LICENSE"».
   Licencia Enterprise [V: https://github.com/Infisical/infisical/blob/main/backend/src/ee/LICENSE.md]: «may only be
   used in production, if you… have a valid Infisical Enterprise License for the correct number of user seats…
   it is forbidden to copy, merge, publish, distribute, sublicense, and/or sell the Software».
3. Marca: sin política hallada en el repo [V: búsqueda].
4. **Permitido con condición:** solo funciones del núcleo MIT; ninguna función `ee/` sin licencia. La imagen oficial
   `infisical/infisical` incluye el código `ee/` bloqueado por licencia [I]: el texto literal de `ee/LICENSE` habla
   de «used in production», por lo que conviene pedir confirmación escrita a Infisical antes de vender el servicio.
5. OIDC: **de pago**. «If you're self-hosting Infisical, then you should contact sales@infisical.com to purchase a
   self-hosted license to use it» [V:
   https://infisical.com/docs/documentation/platform/sso/general-oidc/overview].
6. Datos personales: usuarios (nombre, correo, dispositivos, IP en logs de auditoría), identidades de máquina; el
   contenido son secretos del cliente [I]. API de usuarios y organizaciones con borrado [I]; sin exportación por
   titular [I].
7. Recursos: 2 CPU / 4 GB por contenedor (despliegue pequeño), Postgres 14+ (probado en 16) y Redis 6.x/7.x
   obligatorio con `noeviction` [V: https://infisical.com/docs/self-hosting/configuration/requirements].

## PrivateBin (`secretos-privatebin-supabase`)

1. Repo: https://github.com/PrivateBin/PrivateBin [V]. Última estable **2.1.1**, 2026-11-04 [V]. El kit fija
   `privatebin/nginx-fpm-alpine:2.0.6`.
2. Licencia **Zlib** para el código propio, más bibliotecas GPL-2.0 (rawinflate), BSD-3-Clause, MIT, Apache-2.0 y
   CC-BY (favicon, icono, logo) (NOASSERTION) [V: https://github.com/PrivateBin/PrivateBin/blob/master/LICENSE.md].
   «Permission is granted to anyone to use this software for any purpose, including commercial applications».
3. Marca: sin política hallada. El logo es CC-BY (exige atribución) [V: LICENSE.md].
4. **Permitido.**
5. OIDC: no aplica (no tiene cuentas de usuario) [I].
6. Datos personales: por diseño «the server has zero knowledge of stored data» [V: README]; el servidor guarda
   texto cifrado y, en discusiones, identicons derivados de IP [V: README]. Borrado por token de borrado del propio
   paste o por expiración [I]; no hay sujeto identificable que exportar.
7. Recursos: sin cifra oficial. PHP + almacenamiento en archivos o base de datos; estimación 64–128 MB [I].

## Wallos (`suscripciones-wallos-sqlite`)

1. Repo: https://github.com/ellite/Wallos [V]. Última estable **v5.13.0**, 2026-11-29 [V]. El kit fija `5.8.3`.
2. Licencia **GPL-3.0** [V: https://github.com/ellite/Wallos/blob/main/LICENSE.md]. Sin términos adicionales.
3. Marca: sin política hallada [V: búsqueda].
4. **Permitido.**
5. OIDC: **sí, nativo**. «OIDC can be enabled on the Admin page»; variables `OIDC_*` con discovery por
   `OIDC_ISSUER` [V: README].
6. Datos personales: cuenta (usuario, correo, hash, TOTP), suscripciones y montos (datos financieros personales),
   miembros del hogar [I]. Exportación JSON/CSV de suscripciones desde la UI y API con clave [I]; borrado de cuenta
   por el administrador [I].
7. Recursos: PHP 8.3 y SQLite ≥ 3.16.0 [V: README]. Sin RAM oficial; estimación 64–128 MB [I].

## Vikunja (`tareas-vikunja-supabase`)

1. Repo: https://github.com/go-vikunja/vikunja [V]. Última estable **v2.8.0**, 2026-11-05 [V]. El kit fija `2.7.0`.
2. Licencia **AGPL-3.0-or-later** (el directorio `desktop/` es GPL-3.0-or-later) [V: README y
   https://github.com/go-vikunja/vikunja/blob/main/LICENSE]. Sin términos adicionales.
3. Marca: sin política hallada. El proyecto ofrece su propio servicio alojado (vikunja.cloud) [V: README].
4. **Permitido.**
5. OIDC: **sí, nativo** (`auth.openid.enabled`, `auth.openid.providers.<id>.authurl/clientid/clientsecret`) [V:
   https://vikunja.io/docs/openid/].
6. Datos personales: usuarios (nombre, correo, avatar), tareas, comentarios, adjuntos [I]. Exportación de datos y
   eliminación de cuenta iniciadas por el propio usuario desde ajustes, y CLI `vikunja user delete` [I].
7. Recursos: la guía de instalación no da RAM/CPU [V: https://vikunja.io/docs/installing/]. MySQL 8.0+, MariaDB
   10.2+, PostgreSQL 9.5+ o SQLite [V]. Estimación 128–256 MB [I].

## Kimai (`tiempo-kimai-mariadb`)

1. Repo: https://github.com/kimai/kimai [V]. Última estable **2.74.0**, 2026-11-28 [V]. El kit fija
   `kimai/kimai2:2.69.0`.
2. Licencia **AGPL-3.0** [V: https://github.com/kimai/kimai/blob/main/LICENSE]. Sin `ee/`. Los plugins del
   marketplace tienen licencias propias, varias de pago [I].
3. Marca: sin política hallada en el repo [V: búsqueda].
4. **Permitido** (núcleo, sin plugins comerciales).
5. OIDC: **no en el núcleo**. README: «authentication via SAML/LDAP/Database» [V]; el árbol solo tiene
   `SamlController` y `Ldap/` [V]. SAML sí es nativo [V: https://www.kimai.org/documentation/saml.html].
6. Datos personales: usuarios (nombre, correo, cargo, tarifa por hora), registros de tiempo por persona, clientes
   (contacto, RUT/VAT, dirección) [I]. API REST y exportaciones de hojas de tiempo; comandos de consola para
   usuarios [I].
7. Recursos: PHP 8.2+ (8.3–8.5), MariaDB ≥ 10.6 o MySQL ≥ 8.4, extensiones `gd intl json mbstring pdo tokenizer xml
   xsl zip` [V: README]. Sin RAM oficial; estimación 512 MB con MariaDB [I].

## LibreTranslate (`traducciones-libretranslate`)

1. Repo: https://github.com/LibreTranslate/LibreTranslate [V]. Última estable **v1.10.0**, 2026-11-24 [V]. El kit
   fija `v1.9.6`.
2. Licencia **AGPL-3.0** [V: https://github.com/LibreTranslate/LibreTranslate/blob/main/LICENSE]. Sin `ee/`.
3. Marca: https://github.com/LibreTranslate/LibreTranslate/blob/main/TRADEMARK.md [V]:
   - «LibreTranslate software combined with, or integrated into, any other software program, including but not
     limited to automation software for offering LibreTranslate as a cloud service or orchestration software for
     offering LibreTranslate in containers is considered "modified" LibreTranslate software».
   - «Don't use LibreTranslate trademarks in the name of your business, product, service, app, domain name».
   - «Don't use LibreTranslate trademarks for any other form of commercial use…, unless such use is limited to a
     truthful and descriptive reference».
   - «This includes any use of a LibreTranslate trademark in a domain name» (requiere permiso escrito).
4. **Permitido con condición:** nombre de servicio y dominios sin «LibreTranslate»; solo referencia descriptiva y
   veraz («basado en el software LibreTranslate, sin asociación oficial»).
5. OIDC: no aplica; el control de acceso es por API keys [V: https://docs.libretranslate.com/guides/installation/].
6. Datos personales: no tiene cuentas. API keys en `db/api_keys.db`; con métricas activadas, Prometheus etiqueta por
   API key e IP de cliente [V: misma página]. Los textos traducidos pueden contener datos personales y no se
   persisten por defecto [I]. Gestión de claves con la CLI `ltmanage keys` [I].
7. Recursos: la guía no da RAM/CPU/disco [V]. Estimación: 2 vCPU / 2–4 GB y varios GB de modelos según idiomas
   cargados (`--load-only` reduce) [I].

## Gokapi (`transferencias-gokapi-sqlite`)

1. Repo: https://github.com/Forceu/Gokapi [V]. Última estable **v2.2.4**, 2026-03-10 [V]. El kit fija `v2.2.4`
   (al día).
2. Licencia **AGPL-3.0** [V: https://github.com/Forceu/Gokapi/blob/master/LICENSE.md]. Sin términos adicionales.
3. Marca: sin política hallada [V: búsqueda].
4. **Permitido.**
5. OIDC: **sí, nativo**. «OpenID Connect support: Integrate with identity providers like Authelia or Keycloak» [V:
   README].
6. Datos personales: usuarios (nombre, correo), archivos subidos y registro de descargas con IP [I]. API REST para
   listar y borrar archivos y usuarios [I].
7. Recursos: mínimo 1 core / 256 MB / 100 MB + archivos; recomendado 2+ cores / 512 MB+ / SSD [V: README].

## IT-Tools, fork sharevb (`utilidades-it-tools`)

1. El kit usa el fork https://github.com/sharevb/it-tools (padre: `CorentinTh/it-tools`) [V]. Última estable del
   fork **v2026.11.22**, 2026-11-22 [V]; el kit fija `2026.9.27`. El upstream original no publica desde
   `v2024.10.22-7ca5933` (2024-10-22) [V].
2. Licencia **GPL-3.0** en ambos [V: https://github.com/sharevb/it-tools/blob/chore/all-my-stuffs/LICENSE]. Sin
   términos adicionales.
3. Marca: sin política hallada [V: búsqueda].
4. **Permitido.** Riesgo no legal: fork de un solo mantenedor.
5. OIDC: no; no tiene autenticación. El README remite a proteger con proxy (Authentik) [V: README].
6. Datos personales: ninguno por diseño; las herramientas corren en el navegador [I]. Solo logs del servidor web.
7. Recursos: nginx estático; estimación < 64 MB [I]. (Compilar exige ~8 GB, no aplica al usar la imagen) [V].

## changedetection.io (`vigilancia-changedetection`)

1. Repo: https://github.com/dgtlmoon/changedetection.io [V]. Última estable **0.70.4**, 2026-11-19 [V]. El kit fija
   `0.60.9` (hay salto de serie 0.60 → 0.70).
2. Licencia **Apache-2.0** [V: https://github.com/dgtlmoon/changedetection.io/blob/master/LICENSE]. No hay archivo
   de licencia comercial en la raíz hoy [V: listado de la raíz]. NOTICE [V:
   https://github.com/dgtlmoon/changedetection.io/blob/master/NOTICE]: «The changedetection.io name, logo and other
   brand assets are not licensed under Apache-2.0. Trade mark rights are not granted by that licence in any case
   (section 6), and copyright in the brand assets is reserved.» Sin cláusula contra el servicio alojado.
3. Marca: solo la declaración del NOTICE; no hay política detallada [V].
4. **Permitido con condición:** nombre y logo propios (retirar o no explotar la marca del proyecto) y conservar
   LICENSE/NOTICE.
5. OIDC: no; protección por contraseña única [I].
6. Datos personales: no tiene cuentas; guarda URLs vigiladas, instantáneas de páginas y destinos de notificación
   (correos, webhooks, tokens) [I]. API REST para listar y borrar watches [V: `docs/api-spec.yaml` en el repo].
7. Recursos: sin cifra oficial. Solo HTTP: ~256 MB; con navegador Chrome/Playwright: 1–2 GB adicionales [I].

## rclone (componente de `vault-onedrive-api-2fa-v3`)

1. Repo: https://github.com/rclone/rclone [V]. Última estable **v1.76.0**, 2026-11-06 [V]. El kit usa
   `rclone/rclone:latest` por omisión (**sin fijar**).
2. Licencia **MIT** [V: https://github.com/rclone/rclone/blob/master/COPYING]. Sin términos adicionales.
3. Marca: sin política hallada [V: búsqueda].
4. **Permitido.** Ojo aparte: los términos de la API de OneDrive/Microsoft Graph los fija Microsoft, no rclone [I].
5. OIDC: no aplica (herramienta de línea de comandos).
6. Datos personales: tokens OAuth del almacenamiento remoto en `rclone.conf` y los archivos que transporta [I].
7. Recursos: sin mínimo oficial; uso de memoria documentado en https://rclone.org/memory/ [V: enlace del README].
   Estimación 64–256 MB según caché VFS [I].

## File Browser (componente de `vault-onedrive-api-2fa-v3`)

1. Repo: https://github.com/filebrowser/filebrowser — **archivado** [V: `archived=true`]. Última versión
   **v2.63.23**, 2026-07-27 [V]. README: «File Browser is archived on 2026-09-01… There will be no further releases,
   bug fixes, or security fixes» [V]. El compose del kit no referencia una imagen de File Browser (usa
   `storage-api-local` y `storage-portal-local`, construidas localmente) [V: líneas `image:`].
2. Licencia **Apache-2.0** [V: https://github.com/filebrowser/filebrowser/blob/master/LICENSE].
3. Marca: sin política hallada [V: búsqueda].
4. **Permitido** por licencia, **desaconsejado**: el propio README lista dos clases de fallas que no se corregirán
   (ejecución de comandos; sesiones JWT irrevocables) y pide «Do not expose it directly to the internet» [V].
5. OIDC: no. Métodos: JSON (propio), Proxy Header y None [V:
   https://github.com/filebrowser/filebrowser/blob/master/docs/authentication.md]. Se integra con Authelia por
   cabecera de proxy.
6. Datos personales: usuarios (nombre, hash) y los archivos del cliente [I]. CLI `filebrowser users` para
   alta/baja [I].
7. Recursos: binario Go; estimación < 128 MB [I].

## Authelia (componente de `vault-onedrive-api-2fa-v3`)

1. Repo: https://github.com/authelia/authelia [V]. Última estable **v4.39.28**, 2026-09-17 [V]. El kit usa
   `authelia/authelia:4.39` (etiqueta móvil de serie).
2. Licencia **Apache-2.0** [V: https://github.com/authelia/authelia/blob/master/LICENSE]. El archivo
   `LICENSES/LicenseRef-Trademark.txt` cubre marcas **de terceros** incluidas en el repo, no una política de la
   marca Authelia [V].
3. Marca: sin política propia hallada [V].
4. **Permitido.**
5. OIDC: es **proveedor** OpenID Connect certificado («OpenID Certified™ to the Basic OP / Implicit OP / Hybrid OP…»)
   [V: README]. Como cliente no aplica.
6. Datos personales: usuarios (nombre, correo, grupos, hash), dispositivos TOTP/WebAuthn, registros de autenticación
   con IP [I]. CLI `authelia storage user …` para exportar y eliminar credenciales de un usuario [I].
7. Recursos: sin cifra en el README leído; estimación < 100 MB [I].

## Coolify (`vps-administrado-coolify`)

1. Repo: https://github.com/coollabsio/coolify [V]. Última estable **v4.7.10**, 2026-11-28; existe `v4.8.0-rc.1`
   (prerelease, 2026-11-29) [V]. La carpeta del kit no tiene líneas `image:` en un compose [V].
2. Licencia **Apache-2.0** [V: https://github.com/coollabsio/coolify/blob/main/LICENSE]. Sin `ee/`. README:
   «Coolify is fully free and open source… Nothing is locked behind a paywall» [V]. Sin cláusula contra el servicio
   alojado ni la reventa.
3. Marca: sin política de marca hallada (ni en el repo ni por búsqueda) [V: búsqueda; resultado negativo]. Apache-2.0
   §6 no concede derechos de marca.
4. **Permitido** (con nombre comercial propio; sin presentarlo como «Coolify Cloud», que es el servicio del autor).
5. OIDC: **sí, nativo y genérico**. «Use a generic OpenID Connect (OIDC) provider for sign-in to a self-hosted
   Coolify instance» [V:
   https://github.com/coollabsio/coolify-docs/blob/HEAD/content/docs/core/security/authentication/sso/oidc.mdx].
6. Datos personales: usuarios y equipos (nombre, correo), claves SSH, tokens de proveedores y variables de entorno
   de las aplicaciones desplegadas [I]. API REST (`openapi.yaml` en el repo [V]); sin exportación por titular [I].
7. Recursos: «2 CPU cores, 2 GB RAM, and 10 GB disk space», amd64 o arm64, solo Linux [V:
   https://coolify.io/docs/get-started/installation].

## Odoo Community (kits `*-odoo`)

1. Repo: https://github.com/odoo/odoo, rama por defecto `20.0` [V]. No publica releases en GitHub (404) [V]; se
   distribuye por ramas y nightly. Los kits usan `odoo:18.0`; hay dos series mayores posteriores (19.0, 20.0) [V:
   rama por defecto]. Vigencia de soporte de la 18.0: no verificada [I].
2. Licencia **LGPL-3.0** («Odoo is published under the GNU LESSER GENERAL PUBLIC LICENSE, Version 3») [V:
   https://github.com/odoo/odoo/blob/20.0/LICENSE]; «Odoo 18 Community Edition is licensed under LGPL version 3» [V:
   https://www.odoo.com/documentation/18.0/legal/licenses.html]. Enterprise es otro repositorio bajo «Odoo
   Enterprise Edition License v1.0»: «It is forbidden to publish, distribute, sublicense, or sell copies of the
   Software» [V: misma página]. Sin cláusula que restrinja alojar Community.
3. Marca: https://www.odoo.com/page/brand-assets [V] solo regula logos: los de partner «Can only be used by Official
   Odoo Partners»; el logo comunitario es «For active members / contributors». No se halló una política general de
   marca para proveedores de hosting ([V] que esa página no lo trata; resto no verificado).
4. **Permitido** con Community y módulos LGPL/compatibles. **No permitido sin suscripción:** cualquier módulo
   Enterprise. No usar logos de partner ni presentarse como partner oficial.
5. OIDC: módulo `auth_oauth` («OAuth2 Authentication… Allow users to login through OAuth2 Provider», LGPL-3, en
   Community) [V: https://github.com/odoo/odoo/blob/20.0/addons/auth_oauth/__manifest__.py]. Es OAuth2 configurable
   por proveedor, no OIDC completo con discovery [I].
6. Datos personales: contactos (`res.partner`: nombre, RUT, dirección, teléfono, correo), usuarios, empleados,
   mensajería, facturación [I]. Módulo `privacy_lookup` («Privacy», LGPL-3, auto-instalable) para buscar y
   archivar/eliminar registros de una persona [V:
   https://github.com/odoo/odoo/blob/20.0/addons/privacy_lookup/__manifest__.py]; exportación por la exportación
   estándar de registros y la API externa XML-RPC/JSON [I].
7. Recursos: regla oficial «(#CPU * 2) + 1» workers, «1 worker ~= 6 concurrent users», worker pesado ~1 GB y liviano
   ~150 MB; ejemplo 4 CPU / 60 usuarios: «~= 3GB RAM for Odoo» [V:
   https://www.odoo.com/documentation/18.0/administration/on_premise/deploy.html]. PostgreSQL aparte.

---

## Tabla resumen

| Proyecto | Versión estable (fecha) | Licencia SPDX | Términos adicionales / restricción | Veredicto | OIDC libre | RAM |
|---|---|---|---|---|---|---|
| Homebox | v0.27.1 (2026-10-23) | AGPL-3.0 | Ninguno | Permitido | Sí, nativo | < 50 MB en reposo [V] |
| Mautic | 7.2.3 (2026-11-25) | GPL-3.0-or-later | Marca: no «Mautic-as-a-Service», no en dominios ni subdominios | Permitido con condición (marca) | SAML sí; OIDC sin confirmar [I] | 2–4 GB [I] |
| Memos | 26.11.3 (2026-11-28) | MIT | Ninguno | Permitido | Sí, OAuth2 genérico | 128–256 MB [I] |
| Langfuse | v4.88.0 (2026-11-26) | MIT + `ee/` comercial | Funciones `ee/` exigen license key | Permitido con condición (sin `ee/`) | Sí, nativo | 16 GiB, 4 cores, 100 GiB [V] |
| SigNoz | v0.152.0 (2026-11-26) | MIT + `ee/` comercial | Imagen `signoz/signoz` = build Enterprise | No permitido con la imagen actual; permitido con `signoz-community` | No (solo Google) | ≥ 4 GB [V] |
| OpenProject CE | v17.9.8 (2026-11-19) | GPL-3.0-only | Add-ons Enterprise tras token | Permitido | No (add-on Enterprise) | 4 GB, 4 cores, 20 GB [V] |
| Ghost | v6.79.0 (2026-11-24) | MIT | Marca: «Hosting for Ghost», sin logo, sin dominio con la marca | Permitido con condición (marca) | No | ≥ 1 GB [V] |
| FreshRSS | 1.31.0 (2026-11-23) | AGPL-3.0 | Ninguno | Permitido | Sí, nativo | 128–256 MB [I] |
| Rallly | v4.17.2 (2026-11-23) | AGPL-3.0-or-later | El autor pide license key para multiusuario (49/499 USD) | Permitido con condición (license key por instancia) | Sí, nativo | 0,5–1 GB [I] |
| Infisical | v0.167.17 (2026-11-27) | MIT + `ee/` comercial | `ee/` solo con licencia Enterprise | Permitido con condición (sin `ee/`) | No (de pago) | 4 GB + Postgres + Redis [V] |
| PrivateBin | 2.1.1 (2026-11-04) | Zlib (+ libs GPL-2.0, BSD, MIT, Apache, CC-BY) | Logo CC-BY | Permitido | No aplica | 64–128 MB [I] |
| Wallos | v5.13.0 (2026-11-29) | GPL-3.0 | Ninguno | Permitido | Sí, nativo | 64–128 MB [I] |
| Vikunja | v2.8.0 (2026-11-05) | AGPL-3.0-or-later | Ninguno | Permitido | Sí, nativo | 128–256 MB [I] |
| Kimai | 2.74.0 (2026-11-28) | AGPL-3.0 | Plugins del marketplace aparte [I] | Permitido | No (SAML/LDAP) | ~512 MB [I] |
| LibreTranslate | v1.10.0 (2026-11-24) | AGPL-3.0 | TRADEMARK.md: servicio cloud = «modificado»; sin la marca en nombre ni dominio | Permitido con condición (marca) | No aplica (API keys) | 2–4 GB [I] |
| Gokapi | v2.2.4 (2026-03-10) | AGPL-3.0 | Ninguno | Permitido | Sí, nativo | 256 MB mín., 512 MB rec. [V] |
| IT-Tools (fork sharevb) | v2026.11.22 (2026-11-22) | GPL-3.0 | Ninguno | Permitido | No (sin auth) | < 64 MB [I] |
| changedetection.io | 0.70.4 (2026-11-19) | Apache-2.0 | NOTICE: nombre y logo no licenciados | Permitido con condición (marca) | No | 256 MB; +1–2 GB con Chrome [I] |
| rclone | v1.76.0 (2026-11-06) | MIT | Ninguno | Permitido | No aplica | 64–256 MB [I] |
| File Browser | v2.63.23 (2026-07-27), archivado | Apache-2.0 | Sin mantenimiento ni parches desde 2026-09-01 | Permitido, desaconsejado | No (proxy header) | < 128 MB [I] |
| Authelia | v4.39.28 (2026-09-17) | Apache-2.0 | Ninguno | Permitido | Es proveedor OIDC | < 100 MB [I] |
| Coolify | v4.7.10 (2026-11-28) | Apache-2.0 | Ninguno | Permitido | Sí, nativo genérico | 2 GB, 2 cores, 10 GB [V] |
| Odoo Community | rama 18.0 en los kits (sin releases; rama por defecto 20.0) | LGPL-3.0 | Enterprise prohibido sin suscripción; logos de partner reservados | Permitido (solo Community) | OAuth2 (`auth_oauth`), no OIDC completo [I] | ~3 GB para 60 usuarios [V] |

## No verificado

- **Políticas de marca:** no se encontró página oficial para Homebox, Memos, Langfuse, SigNoz, OpenProject, FreshRSS,
  Rallly, Infisical, Wallos, Vikunja, Kimai, Gokapi, IT-Tools, rclone, File Browser, Authelia (marca propia) ni
  Coolify. Se buscó en el repo y en la web; la ausencia no equivale a permiso de uso de la marca. La búsqueda por
  nombre de archivo en GitHub se cortó por límite de API en un primer intento y se repitió para los repos
  afectados.
- **Odoo:** política general de marca para terceros/hosting (solo se verificó la página de logos); vigencia de
  soporte de la serie 18.0.
- **Mautic:** si 7.x trae OIDC genérico (hay una entidad `OidcSubjectId`, la documentación dio 404).
- **Ghost:** documentación pública de SSO/OIDC para autoalojados (404); el plugin `better-auth` del repo no se analizó.
- **Infisical y Langfuse:** si ejecutar la imagen oficial, que incluye código `ee/` inactivo, cuenta como «uso en
  producción» de ese código. Langfuse lo descarta en su `ee/LICENSE`; Infisical no lo aclara.
- **Rallly:** si la license key cubre alojar instancias para terceros (la página no lo trata).
- **Punto 6 (datos personales y exportación/borrado)** en casi todos: marcado [I]. Solo se verificaron Langfuse
  (API de borrado), Odoo (`privacy_lookup`), LibreTranslate (almacenamiento de API keys), PrivateBin (conocimiento
  cero) y changedetection.io (existencia de la especificación de API).
- **Requisitos de RAM/CPU** sin cifra oficial: Mautic, Memos, FreshRSS, Rallly, PrivateBin, Wallos, Vikunja, Kimai,
  LibreTranslate, IT-Tools, changedetection.io, rclone, File Browser, Authelia.
- **Kit de Coolify:** la carpeta no tiene líneas `image:`; no se pudo saber qué versión despliega.
- **Kit del vault:** solo se leyeron las líneas `image:`; no se comprobó si File Browser está realmente en uso
  dentro de las imágenes locales `storage-*`.
