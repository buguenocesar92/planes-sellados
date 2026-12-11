# Servicios gestionados sobre software libre de terceros — lote 1 (verificación upstream)

Fecha de verificación: 2026-11-30. Caso evaluado: hosting administrado de pago, **una instancia por cliente**, **sin modificar el código**, nombre comercial propio y sin apropiarse de la marca del proyecto.

Método: `gh api repos/<owner>/<repo>` (`/license`, `/releases/latest`, `/tags`, `/contents`), archivos LICENSE/README/TRADEMARK leídos de la rama por defecto, páginas oficiales y Docker Hub / PyPI. La imagen que usa cada kit se tomó de la línea `image:` de su compose local.

Marcas: **[V]** verificado hoy en la fuente citada · **[I]** inferido / no verificado contra fuente oficial.

Esto no es asesoría legal: los veredictos son la lectura directa de los textos citados. Donde el texto es ambiguo se indica.

---

## 1. Moodle (academia-moodle-supabase)

1. Repo `moodle/moodle`, rama `main`. Última estable **v5.3.1**, tag del 2026-11-12 [V] https://github.com/moodle/moodle/tags (el repo no publica «releases» en GitHub: `releases/latest` da 404). Kit: imagen propia `hefesto-academia-moodle:5.3`.
2. Licencia **GPL-3.0** según `COPYING.txt` [V] https://github.com/moodle/moodle/blob/main/COPYING.txt («or later» según cabeceras del código [I]). Sin carpetas `ee/`/`enterprise/` en la raíz [V]. Sin restricción de SaaS en la licencia.
3. Marca: **sí hay política**, en el propio repo [V] https://github.com/moodle/moodle/blob/main/TRADEMARK.txt. Frases: «the GNU GPL does not include an implied right or licence to use Moodle's trade marks»; «You can't use the word "Moodle" or any Moodle logos for commercial purposes without prior written permission from Moodle HQ»; «You can't use "Moodle" to describe services around Moodle (such as hosting, training, support, consulting…) that cause consumers to be confused that you are associated with Moodle HQ if you are not. This applies even if you do not charge for the services. Note that usually only Moodle Partners have this permission.» También prohíbe «Moodle» en nombre de software, empresa y dominio. Permitido sin permiso: referirse al «Moodle™ software» y «describing your own implementation of the Moodle™ software platform».
4. **VEREDICTO: permitido con condición.** La GPL permite el servicio; la condición es de marca: no usar «Moodle» ni sus logos para nombrar o promocionar el hosting (ni en dominio ni en palabras clave de publicidad) sin permiso escrito de Moodle HQ. El nombre comercial propio es obligatorio; la mención debe limitarse a un descriptivo del tipo «basado en el software Moodle™».
5. OIDC genérico: **sí, nativo** (OAuth 2 services admite emisores personalizados; si es «Open ID Connect compliant» basta la URL base) [V] https://docs.moodle.org/503/en/OAuth_2_services
6. Datos personales: perfil (nombre, correo, foto, ciudad/país), matrículas, calificaciones, entregas, mensajes, foros, registros de actividad con IP [I]. Exportar/borrar por persona: herramienta nativa de solicitudes de datos (`tool_dataprivacy`) [I] — la página de docs que probé dio 404, no verificado hoy.
7. Recursos oficiales: disco 200 MB de código, «5GB is probably a realistic minimum»; CPU 1 GHz mín., 2 GHz dual core recomendado; RAM «512MB (min), 1GB or more is recommended», 8 GB+ en producción grande [V] https://docs.moodle.org/503/en/Installing_Moodle. Dependencias: PHP + PostgreSQL/MySQL/MariaDB.

## 2. HedgeDoc (actas-hedgedoc-supabase)

1. Repo `hedgedoc/hedgedoc`. La rama por defecto `develop` es la 2.0 (alfa); la línea estable es 1.x (rama `master`). Última estable **1.12.3**, 2026-11-27 [V] https://github.com/hedgedoc/hedgedoc/releases/latest. Kit: `quay.io/hedgedoc/hedgedoc:1.12.0`.
2. Licencia **AGPL-3.0** (`LICENSE`) [V] https://github.com/hedgedoc/hedgedoc/blob/develop/LICENSE. Sin carpetas de pago ni términos §7 detectados (GitHub identifica el texto como AGPL-3.0 limpio) [V].
3. Marca: no encontré página oficial de política de marca [I].
4. **VEREDICTO: permitido.** Sin modificar, la AGPL no añade obligaciones más allá de conservar avisos; si algún día se parchea, §13 obliga a ofrecer el fuente a los usuarios de la instancia.
5. OIDC: **sí, nativo vía OAuth2 genérico** (`CMD_OAUTH2_*`, con endpoint de userinfo y alcance para proveedores OIDC) [V] https://docs.hedgedoc.org/configuration/. No hay descubrimiento OIDC automático en 1.x [I].
6. Datos: correo, nombre visible, foto, id del proveedor, notas y su historial, sesiones [I]. Borrado: CLI `bin/manage_users --del <correo>` [V] https://github.com/hedgedoc/hedgedoc/blob/master/bin/manage_users; el usuario puede exportar y borrar su cuenta desde la interfaz [I].
7. Recursos: no hay cifra oficial de ejecución; solo «For building the HedgeDoc frontend you need a machine with at least 2 GB RAM» [V] https://github.com/hedgedoc/hedgedoc/blob/master/docs/content/setup/manual-setup.md. Ejecución: ~512 MB–1 GB [I]. Dependencias: Node.js 20.17+, PostgreSQL/MariaDB/SQLite.

## 3. ntfy (alertas-ntfy-supabase)

1. Repo `binwiederhier/ntfy`. Última estable **v2.38.3**, 2026-11-27 [V] https://github.com/binwiederhier/ntfy/releases/latest. Kit: `binwiederhier/ntfy:v2.30.0` (8 versiones menores atrás).
2. Licencia **Apache-2.0 OR GPL-2.0** [V]: «The project is dual licensed under the Apache License 2.0 and the GPLv2 License» https://github.com/binwiederhier/ntfy/blob/main/README.md (archivos `LICENSE` y `LICENSE.GPLv2`). Sin carpetas de pago.
3. Marca: no encontré política oficial [I].
4. **VEREDICTO: permitido.**
5. OIDC: **no** — `docs/config.md` no menciona OIDC/OpenID/OAuth/SSO [V] https://github.com/binwiederhier/ntfy/blob/main/docs/config.md. Autenticación propia (usuarios, tokens, ACL).
6. Datos: usuario y hash, tokens, suscripciones, mensajes en caché (por defecto 12 h [I]), adjuntos, IP de visitantes para límites [I]. CLI: `ntfy user list|add|del`, `ntfy access` [V] misma página. Exportación por persona: no hay comando dedicado [I].
7. Recursos: sin cifra oficial. Binario Go único, ~50–100 MB RAM [I]. Sin dependencias obligatorias (SQLite embebido; el kit usa PostgreSQL).

## 4. Rspamd (antispam-rspamd)

1. Repo `rspamd/rspamd`. Última estable **4.3.1**, 2026-11-22 [V] https://github.com/rspamd/rspamd/releases/latest. Kit: `rspamd/rspamd:4.2.2` + `redis:8.10.2` + `clamav/clamav:1.5.4`.
2. Licencia **Apache-2.0** [V] https://github.com/rspamd/rspamd/blob/master/LICENSE.md (GitHub la marca NOASSERTION por el formato Markdown; el texto leído es Apache 2.0). `contrib/` trae terceros con sus licencias [I]. Sin restricciones de servicio. Nota: ClamAV es GPL-2.0 y Redis 8 es tri-licencia (RSALv2/SSPLv1/AGPLv3) [I] — no forman parte de este proyecto pero sí del kit; conviene revisarlos aparte.
3. Marca: no encontré política oficial [I].
4. **VEREDICTO: permitido.**
5. OIDC: **no aplica / no** — la interfaz web usa contraseña compartida, sin cuentas de usuario [I].
6. Datos: no guarda buzones; sí metadatos de correo en historial (remitente, destinatario, IP, asunto según configuración), hashes fuzzy y tokens bayesianos en Redis [V parcial: «scan history… Bayes data is stored in Redis»] https://docs.rspamd.com/getting-started/installation/. Sin API de exportar/borrar por persona [I].
7. Recursos: sin cifra oficial [V, la guía no la da]. Rspamd + Redis ~512 MB–1 GB [I]; **ClamAV añade ~2–3 GB** [I, coherente con la cifra oficial de Mailu]. Dependencias oficiales: Redis/Valkey y un resolvedor DNS recursivo local [V].

## 5. Mailu (correo-mailu)

1. Repo `Mailu/Mailu`. Última estable **2024.06.76**, 2026-11-28 [V] https://github.com/Mailu/Mailu/releases/latest. Kit: `ghcr.io/mailu/*:${MAILU_VERSION:-2024.06.64}`.
2. Licencia **MIT** [V] https://github.com/Mailu/Mailu/blob/master/LICENSE.md. Los componentes empaquetados (Postfix, Dovecot, Rspamd, Roundcube/SnappyMail, ClamAV) tienen sus propias licencias [I].
3. Marca: no encontré política oficial [I].
4. **VEREDICTO: permitido.**
5. OIDC: **no nativo**. Solo autenticación delegada por cabecera de proxy (`PROXY_AUTH_WHITELIST`, `PROXY_AUTH_HEADER`) [V] https://github.com/Mailu/Mailu/blob/master/docs/configuration.rst. Mailu sí actúa como *emisor* OAuth 2.0 para clientes de correo, que es otra cosa [V].
6. Datos: cuentas, alias, **contenido completo de los buzones**, libretas/calendarios si se activa webmail/webdav, logs con IP [I]. Borrado: CLI `flask mailu user-delete` / `user remove` y `config-export` [V] https://github.com/Mailu/Mailu/blob/master/docs/cli.rst; API REST en `/api` con `API_TOKEN` [V] https://github.com/Mailu/Mailu/blob/master/docs/api.rst. Exportar un buzón: con herramientas IMAP/doveadm, no hay comando único [I].
7. Recursos oficiales: «3GB of memory» + 1 GB swap con ClamAV; «1GB of memory» + 1 GB swap sin ClamAV [V] https://mailu.io/2024.06/compose/requirements.html. Sin cifra de CPU/disco.

## 6. Appsmith CE (apps-internas-appsmith)

1. Repo `appsmithorg/appsmith`, rama `release`. Última estable **v2.7.2**, 2026-11-19 [V] https://github.com/appsmithorg/appsmith/releases/latest. Kit: `appsmith/appsmith-ce:v2.5.0`.
2. Licencia **Apache-2.0** [V] https://github.com/appsmithorg/appsmith/blob/release/LICENSE; README: «Appsmith is licensed under the terms of Apache License 2.0». No hay carpeta `ee/` en la raíz del repo público [V]; las ediciones de pago son otra imagen (`appsmith-ee`) [I].
3. Marca: no encontré política oficial [I]. Dato relacionado [V]: quitar «Powered by Appsmith» figura en el plan Business, no en el gratuito https://www.appsmith.com/pricing.
4. **VEREDICTO: permitido** con la imagen `appsmith-ce`. No usar `appsmith-ee` sin licencia y no ocultar la marca «Powered by Appsmith» modificando el código.
5. OIDC: **de pago**. La página de OIDC lleva la etiqueta «Enterprise» [V] https://docs.appsmith.com/getting-started/setup/instance-configuration/authentication/openid-connect-oidc y precios lista «SAML / OIDC SSO» solo en Enterprise; el plan gratuito solo trae OAuth de Google y GitHub [V] https://www.appsmith.com/pricing.
6. Datos: cuentas (correo, nombre), credenciales de fuentes de datos cifradas, apps; envía telemetría salvo que se desactive [I]. Exportar/borrar por persona: sin API documentada en CE [I].
7. Recursos oficiales: «Plan for at least 8 GB of RAM on the host for this all-in-one deployment» [V] https://docs.appsmith.com/getting-started/setup/installation-guides/docker. CPU: 2 vCPU [I]. Embebe MongoDB, Redis y PostgreSQL.

## 7. Baserow (base-datos-baserow)

1. Repo `baserow/baserow`, rama `develop`. Última estable **2.4.3**, 2026-11-14 [V] https://github.com/baserow/baserow/releases/latest. Kit: `baserow/backend` y `baserow/web-frontend` `2.4.1`.
2. Licencia **MIT** para la edición abierta, con partes propietarias [V] https://github.com/baserow/baserow/blob/develop/LICENSE: «All content that resides under the "premium/" directory… is licensed under the license defined in "premium/LICENSE"», ídem `enterprise/`. `premium/LICENSE` [V]: «may only be used in production, if you… have a valid Baserow Premium Edition subscription for the correct number of users… it is forbidden to copy, merge, publish, distribute, sublicense, and/or sell the Software» https://github.com/baserow/baserow/blob/develop/premium/LICENSE (texto equivalente en `enterprise/LICENSE`). Las imágenes oficiales incluyen ese código, bloqueado por licencia [I].
3. Marca: no encontré política oficial [I]. Quitar el logo «Made with Baserow» solo en planes Advanced/Enterprise [V] https://baserow.io/pricing.
4. **VEREDICTO: permitido con condición.** Usar solo la funcionalidad MIT; no activar ni eludir funciones `premium/` o `enterprise/` sin suscripción por usuario. Ofrecer esas funciones a clientes exige comprarles la licencia.
5. OIDC: **de pago** — «SSO is available on the Baserow Advanced and Enterprise plan» [V] https://baserow.io/user-docs/single-sign-on-sso-overview.
6. Datos: cuentas (nombre, correo), datos arbitrarios de las tablas (pueden ser personales), registros de auditoría (enterprise), archivos [I]. Borrado de cuenta desde la interfaz y API REST de administración de usuarios [I].
7. Recursos: la documentación de instalación **no da cifra** de RAM/CPU [V] https://baserow.io/docs/installation%2Finstall-with-docker; la única pista oficial es el ejemplo Helm «Start with 4GB RAM and 2 CPUs» [V] https://github.com/baserow/baserow/blob/develop/docs/installation/install-with-helm.md. Estimación: 2 vCPU / 4 GB [I]. Dependencias: PostgreSQL (con pgvector), Redis.

## 8. linkding (biblioteca-linkding-supabase)

1. Repo `sissbruecker/linkding`. Última estable **v1.47.0**, 2026-09-13 [V] https://github.com/sissbruecker/linkding/releases/latest. Kit: `sissbruecker/linkding:1.47.0` (al día).
2. Licencia **MIT** [V] https://github.com/sissbruecker/linkding/blob/master/LICENSE.txt. Sin carpetas de pago.
3. Marca: no hay política [I].
4. **VEREDICTO: permitido.**
5. OIDC: **sí, nativo** (`LD_ENABLE_OIDC=True` + `OIDC_OP_*`) [V] https://github.com/sissbruecker/linkding/blob/master/docs/src/content/docs/options.md
6. Datos: usuario, correo, marcadores, etiquetas, capturas archivadas [I]. API REST de marcadores y panel de administración de Django para borrar usuarios [I]; exportación de marcadores en HTML Netscape [I].
7. Recursos: sin cifra oficial; el README lo describe como «minimal, fast» [V]. ~256 MB RAM [I]. SQLite o PostgreSQL.

## 9. Discourse (comunidad-discourse)

1. Repo `discourse/discourse`. Última estable **v2026.11.0**, tag del 2026-11-24 [V] https://github.com/discourse/discourse/tags (no hay «releases»; los tags `-latest` son de la rama rápida, no estables). El compose del kit solo declara `caddy:2-alpine`: Discourse se instala con su lanzador oficial, fuera del compose [I].
2. Licencia **GPL-2.0** (`LICENSE.txt`), «either version 2 of the License, or (at your option) any later version» [V] https://github.com/discourse/discourse/blob/main/COPYRIGHT.md. Sin carpetas `ee/`. Los plugins del directorio `plugins/` van en el mismo repo [V].
3. Marca: «Discourse is a registered trademark of Civilized Discourse Construction Kit.» [V] mismo archivo. **No encontré una página oficial de política de marca** (discourse.org/trademark da 404; el hilo de Meta dio 403). Lo que circula —que el logo está registrado y la palabra no— es de segunda mano [I].
4. **VEREDICTO: permitido.** Existen terceros que venden hosting de Discourse [I]. Por prudencia: nombre comercial propio, sin logo de Discourse ni «Discourse» en el dominio.
5. OIDC: **sí, plugin oficial incluido en el repo** (`plugins/discourse-openid-connect`, además de `discourse-oauth2-basic`) [V] https://github.com/discourse/discourse/tree/main/plugins
6. Datos: correo, usuario, IP de registro y de cada acceso, publicaciones, mensajes privados, chat, historial de lectura [I]. Rutas nativas: anonimizar usuario (`put "anonymize"`) y archivo de datos del usuario (`export_csv/latest_user_archive/:user_id`) [V] https://github.com/discourse/discourse/blob/main/config/routes.rb; borrado por API de administración [I].
7. Recursos oficiales: mínimo 1 GB RAM (con swap), 1 núcleo, 10 GB disco; recomendado 2 GB+, 2+ núcleos, 20 GB+ [V] https://github.com/discourse/discourse/blob/main/docs/INSTALL-cloud.md. Dependencias: PostgreSQL, Redis, SMTP obligatorio.

## 10. Dolibarr (crm-dolibarr-mariadb)

1. Repo `Dolibarr/dolibarr`, rama `develop`. Última estable **24.0.4**, 2026-11-25 [V] https://github.com/Dolibarr/dolibarr/releases/latest. Kit: imagen propia `hefesto-crm:24.0.2`.
2. Licencia **GPL-3.0-or-later** [V]: «either version 3 of the License, or (at your option) any later version (GPL-3+)» https://github.com/Dolibarr/dolibarr/blob/develop/COPYRIGHT. Sin carpetas de pago.
3. Marca: **sí hay reglas oficiales** [V] https://wiki.dolibarr.org/index.php/Rules_to_use_the_brand_name_%22Dolibarr%22 (citadas desde `COPYRIGHT`). «As an OpenSource project, you are free to use or build a business with or around Dolibarr.» El nombre del producto o servicio no puede ser «Dolibarr» solo ni compuesto de palabras donde una sea «Dolibarr» (p. ej. «Dolibarr App»); sí se aceptan formas con prefijo/sufijo o parciales («MyDolibarr», «DoliCloud»). Misma regla para dominios. «DoliStore» reservado.
4. **VEREDICTO: permitido con condición** (solo de marca): el nombre del servicio y el dominio no pueden ser «Dolibarr» ni «Dolibarr + palabra».
5. OIDC: **sí, nativo** (`$dolibarr_main_authentication='openid_connect'`) [V] https://github.com/Dolibarr/dolibarr/blob/develop/htdocs/conf/conf.php.example
6. Datos: terceros y contactos (nombre, RUT/identificador fiscal, dirección, correo, teléfono), usuarios y empleados, RR.HH./nómina si se activa, datos bancarios, facturas [I]. Existe el módulo `datapolicy` (anonimización/borrado programado) en el código [V] https://github.com/Dolibarr/dolibarr/tree/develop/htdocs/datapolicy; API REST para exportar y borrar terceros/contactos [I].
7. Recursos oficiales: sin cifra de RAM; «low specification machine», 1 GHz+ con más de 30 usuarios; ~150 MB de programa + 35 MB de base; PHP `memory_limit` 128 MB; MariaDB 10.3+/MySQL 5.7.7+/PostgreSQL 9.1+ [V] https://wiki.dolibarr.org/index.php/Prerequisites. Estimación: 512 MB–1 GB [I].

## 11. OpenSpeedTest (diagnostico-red-openspeedtest)

1. Repo `openspeedtest/Speed-Test` (sin tags ni releases en GitHub). La versión se publica en Docker Hub `openspeedtest/latest`: última **v2.0.9**, 2026-11-21 [V] https://hub.docker.com/r/openspeedtest/latest/tags. Kit: `openspeedtest/latest:v2.0.6` (publicada 2025-01-09).
2. Licencia **MIT** [V] https://github.com/openspeedtest/Speed-Test/blob/main/License.md («Copyright (c) 2022 OpenSpeedTest™»). Sin cláusulas extra en el LICENSE ni en la descripción de Docker Hub [V].
3. Marca: no hay política formal. El sitio dice «The self-hosted widget is free for personal and commercial use» y «© Copyright 2013-2026 OpenSpeedTest™ All Rights Reserved» [V] https://openspeedtest.com/selfhosted-speedtest. No hay términos sobre marca blanca o retirar el logo.
4. **VEREDICTO: permitido.** Mantener el aviso de copyright MIT; no retirar la marca de la interfaz sin modificar (de todos modos no se modifica).
5. OIDC: **no** (aplicación estática sin cuentas) [I]. Si se requiere acceso restringido, va delante en el proxy.
6. Datos: no almacena nada por diseño; la IP del visitante queda solo en los logs del servidor web [I]. No aplica exportar/borrar.
7. Recursos: sin cifra oficial [V]; «Tested up to 10Gbps on real NICs» [V]. Nginx estático, ~64–128 MB RAM [I]; el recurso crítico es **ancho de banda**, y detrás de proxy debe aceptar cuerpos POST de «35MB or more» [V].

## 12. draw.io (diagramas-drawio)

1. Repos `jgraph/drawio` (código, rama `dev`) y `jgraph/docker-drawio` (imagen). Última estable **v32.7.7**, 2026-11-25 [V] https://github.com/jgraph/drawio/releases/latest. Kit: `jgraph/drawio:32.4.1`.
2. Licencia del código **Apache-2.0** [V] https://github.com/jgraph/drawio/blob/dev/LICENSE; el empaquetado Docker es **GPL-3.0** [V] https://github.com/jgraph/docker-drawio/blob/dev/LICENSE. Términos adicionales en el README [V] https://github.com/jgraph/drawio/blob/dev/README.md:
   - Iconos y plantillas: «may not be used as software assets in, distributed for use with, or incorporated into Atlassian products… without explicit written permission» (no afecta a este caso).
   - **«This repository is a test version of draw.io, for evaluating draw.io and trying it out. A paid production version is available for production deployments.»** El README de la imagen dice lo mismo: «This image is a test version of draw.io…» [V] https://github.com/jgraph/docker-drawio/blob/dev/README.md.
3. Marca [V] mismo README: «draw.io is a registered EU trademark (#018062448)… Do not use draw.io logos for your own business, product, project, domain, or social media presence… Use of draw.io trademarks requires prior written permission.»
4. **VEREDICTO: permitido con condición, con riesgo.** La licencia Apache-2.0 no prohíbe alojarlo y cobrar, pero (a) upstream declara que esta edición es «de prueba» y que producción es de pago —no es una cláusula de licencia, sí una señal clara de intención y de falta de soporte—; (b) la marca exige permiso escrito y la aplicación sin modificar muestra su propio nombre y logo. Recomendación: no anunciar «draw.io» en la oferta, describirlo como editor de diagramas, y pedir confirmación escrita al titular antes de venderlo como producto independiente. Es el caso más dudoso del lote junto con Dify.
5. OIDC: **no** (sin cuentas; las integraciones de almacenamiento usan OAuth de terceros) [I].
6. Datos: ninguno en el servidor por diseño; los diagramas viven en el navegador o en el almacenamiento elegido por el usuario [I]. El servicio de exportación procesa el diagrama en memoria [I].
7. Recursos: sin cifra oficial. Tomcat/Java, ~512 MB–1 GB RAM [I].

## 13. LimeSurvey CE (encuestas-limesurvey-mariadb)

1. Repo `LimeSurvey/LimeSurvey`, rama `master`. Última estable **7.12.0+261124**, tag del 2026-11-24 [V] https://github.com/LimeSurvey/LimeSurvey/tags (sin «releases»). Kit: imagen propia `hefesto-encuestas:7.5.1-261007`.
2. Licencia **GPL-2.0-or-later** [V]: «either version 2 of the License, or (at your option) any later version» https://github.com/LimeSurvey/LimeSurvey/blob/master/LICENSE. Sin carpetas de pago en la raíz.
3. Marca: **sí hay directrices oficiales** [V] https://community.limesurvey.org/licence-trademark: el nombre y el logo son marca registrada de LimeSurvey GmbH; para anunciar servicios genéricos de LimeSurvey (hosting, soporte, formación, consultoría, instalaciones…) o usarlo como nombre de un paquete de software «you must seek and receive direct permission in writing from LimeSurvey GmbH»; «There are no restrictions on how you use the name in other contexts».
4. **VEREDICTO: permitido con condición.** La GPL permite el servicio; para **anunciarlo** como hosting de LimeSurvey hace falta permiso escrito. Con nombre comercial propio y sin usar el nombre/logo en la publicidad, no se necesita.
5. OIDC: **no en la edición libre**. Los plugins de autenticación del núcleo son `Authdb`, `AuthLDAP`, `Authwebserver` y `TwoFactorAdminLogin` [V] https://github.com/LimeSurvey/LimeSurvey/tree/master/application/core/plugins. Alternativas: plugin de terceros o `Authwebserver` detrás de un proxy OIDC [I].
6. Datos: administradores (correo, nombre), participantes (nombre, correo, atributos, tokens), respuestas con IP y marca de tiempo si se activa, y lo que pregunte cada encuesta [I]. Exportar/borrar: API RemoteControl 2 (`export_responses`, `delete_participants`, `delete_response`) [I].
7. Recursos oficiales: «Minimum 500 MB disk space»; PHP 8.1.29+ con `memory_limit` de al menos 128 MB; MariaDB 10.3.38+/MySQL 8+/PostgreSQL 14+ [V] https://www.limesurvey.org/manual/Installation_-_LimeSurvey_CE. RAM total ~512 MB–1 GB [I].

## 14. Shlink (enlaces-shlink-supabase)

1. Repo `shlinkio/shlink`, rama `develop`. Última estable **v5.1.9**, 2026-11-21 [V] https://github.com/shlinkio/shlink/releases/latest. Kit: imagen propia `hefesto-enlaces:5.1.7` + `shlinkio/shlink-web-client:4.8.1`.
2. Licencia **MIT** [V] https://github.com/shlinkio/shlink/blob/develop/LICENSE. Sin carpetas de pago.
3. Marca: no encontré política [I].
4. **VEREDICTO: permitido.**
5. OIDC: **no**. El servidor solo usa claves de API y el cliente web no tiene inicio de sesión [I]; se protege con un proxy de autenticación.
6. Datos: por cada visita, IP, agente de usuario, referer y geolocalización. `ANONYMIZE_REMOTE_ADDR` viene en `true` por defecto: «Setting this to false will make your Shlink instance no longer be in compliance with the GDPR»; `DISABLE_TRACKING` lo apaga del todo [V] https://shlink.io/documentation/environment-variables/. Borrado de visitas por URL corta vía API/CLI [I]; no hay «borrar por persona» (la IP ya está ofuscada).
7. Recursos: sin cifra oficial. PHP 8.4/8.5 con extensiones json, curl, pdo, intl, gd, gmp/bcmath [V] https://github.com/shlinkio/shlink/blob/develop/README.md. ~256–512 MB RAM [I].

## 15. pretix (eventos-pretix-supabase)

1. Repo `pretix/pretix`. Última estable **2026.9.3**, 2026-11-20 [V] https://pypi.org/project/pretix/ y tag `v2026.9.3`. Kit: `pretix/standalone:2026.8.0`.
2. Licencia **AGPL-3.0 con términos adicionales §7** (GitHub: NOASSERTION) [V] https://github.com/pretix/pretix/blob/master/LICENSE:
   - Permiso adicional 1: se puede usar pretix **sin cumplir §13** siempre que **no** se use para «a) Making the functionality of pretix available to third parties as a service (SaaS), b) Offering a service the value of which entirely or primarily derives from the value of pretix… d) Using pretix to organize, promote, or sell products or services offered or executed by third parties.» Es decir: el SaaS **no está prohibido**, pero pierde esa exención y queda bajo la AGPL completa.
   - Término 2 (§7b): «you are not allowed to remove the attribution notice indicating the generated website is built using pretix at the bottom of all generated web pages.»
   - Término 3 (§7c): «You may not give the impression that the work being distributed or the service provided is an authorized or original distribution by pretix.»
   - Estáticos, traducciones, docs y scripts de despliegue: Apache-2.0.
   - FAQ oficial [V] https://docs.pretix.eu/trust/licensing/faq/: si lo ejecutas para otros (SaaS o hosting gestionado) debes «make the source code including all your modifications and all installed plugins available under the same license as pretix» a los visitantes. Existe licencia propietaria «pretix Enterprise» a pedido.
3. Marca [V] misma FAQ: se puede usar el nombre para indicar el origen («powered by pretix»); «may not use it to name your modified version» ni variantes como «MyPretix».
4. **VEREDICTO: permitido con condición.** (a) Conservar el pie «powered by pretix» con su enlace; (b) publicar/ofrecer el código fuente de lo que se ejecuta **incluidos todos los plugins instalados**, que deben ser AGPL-compatibles —esto excluye plugins propietarios, salvo con licencia Enterprise—; (c) no presentarse como servicio oficial ni usar variantes del nombre. Si alguna de esas tres no es aceptable: licencia Enterprise.
5. OIDC: **parcial**. El núcleo trae SSO OIDC para **cuentas de clientes** (`src/pretix/base/customersso/oidc.py`) [V] https://github.com/pretix/pretix/tree/master/src/pretix/base/customersso. Para el inicio de sesión del backend (organizadores) no hay OIDC en el núcleo; requiere plugin [I].
6. Datos: compradores y asistentes (nombre, correo, dirección de facturación, respuestas a preguntas del evento), pedidos, pagos, facturas, IP en registros [I]. **Sí hay herramienta nativa de borrado**: «data shredder» con API (`doc/api/resources/shredders.rst`, `src/pretix/api/views/shredders.py`) [V] https://github.com/pretix/pretix/blob/master/doc/api/resources/shredders.rst; opera por evento, con descarga previa de los datos. Exportación por persona: vía API de pedidos [I].
7. Recursos: la guía oficial **no da RAM/CPU**; workers = 2 × CPU [V] https://docs.pretix.eu/self-hosting/installation/docker_smallscale/. Estimación 2 vCPU / 2–4 GB [I]. Dependencias oficiales: PostgreSQL 14+, Redis, SMTP, proxy inverso [V].

## 16. LibreDTE (facturacion-chile-libredte)

1. El kit usa `ghcr.io/libredte/libredte-app-slim` (repo `LibreDTE/libredte-app-slim`, Django) y `ghcr.io/libredte/libredte-lib-core-api` (repo `LibreDTE/libredte-lib-core-api`). **No hay versión estable**: el único tag de app-slim es **v0.1.0b1** (beta), 2026-10-02 [V] https://github.com/LibreDTE/libredte-app-slim/tags; lib-core-api **no tiene tags ni releases**, su imagen se publica como `latest` + SHA (última 2026-11-23) [V] https://github.com/LibreDTE/libredte-lib-core-api. La biblioteca base `libredte-lib-core` sí tiene estable v26.11.0 (2026-11-12) [V].
2. Licencia **AGPL-3.0** (`COPYING`) [V] https://github.com/LibreDTE/libredte-app-slim/blob/master/COPYING, **condicionada a términos propios** [V] https://github.com/LibreDTE/libredte-app-slim/blob/master/README.rst: «La Licencia Pública General Affero de GNU (AGPL) solo aplica para quienes respeten estos términos y condiciones. No existe una licencia comercial de LibreDTE Slim, por lo tanto no es posible usar el proyecto si no aceptas cumplir los términos establecidos.» Resumen del README: liberar bajo AGPL el software que lo incorpore y los cambios; «Debes mencionar de forma pública en tu software el proyecto y autor original de LibreDTE, tanto si usas LibreDTE sin modificar como si realizas cambios». Documento completo (enlazado desde https://core.libredte.cl/legal) [V] https://docs.google.com/document/d/1rwAtXmpLRHTFXw1LH42XpyK4QQvnSRhg_yvb9l8PZto:
   - Cláusula 11ª: aviso obligatorio en la aplicación o sitio: «Aplicación de facturación basada en LibreDTE (https://www.libredte.cl), que tiene como misión proveer facturación electrónica libre para Chile».
   - Cláusula 7ª: «LibreDTE no concede una licencia de tipo comercial a los miembros de la comunidad».
   - Cláusula 17ª: ante infracción, 30 días para corregir; si no, «se entenderá totalmente revocada la autorización de uso».
   - Cláusula 19ª: titular y proveedor «se reservan el derecho de interpretar y modificar lo indicado… sin aviso previo».
   - El documento no contiene una prohibición de ofrecerlo como servicio a terceros [V, búsqueda por términos]; el resumen web aclara que «Conectar tu software a LibreDTE… por su API, como un proceso separado, no te obliga a liberar tu software».
   - Titular: SASCO SpA [V].
3. Marca [V]: «LibreDTE es marca registrada de SASCO SpA»; se puede decir «compatible con LibreDTE» o «construido sobre LibreDTE»; «No puedes presentarte como LibreDTE oficial ni usar el nombre o el logo» de forma que sugiera respaldo https://slim.libredte.cl/legal. Cláusula 14ª: el instrumento «no significa una autorización para utilizar los signos LibreDTE».
4. **VEREDICTO: permitido con condición.** (a) Mostrar el aviso de autoría de la cláusula 11ª; (b) no usar la marca más allá de «basado en / construido sobre LibreDTE»; (c) no modificar sin publicar los cambios. Riesgos no legales pero reales: solo existe una beta, el titular vende servicios equivalentes y se reserva modificar los términos sin aviso. Recomendable confirmación escrita antes de cobrar por esto.
5. OIDC: no verificado [I]; el README solo menciona «autenticación» propia de la app.
6. Datos: contribuyentes (RUT, razón social), receptores de DTE (RUT, nombre, dirección, correo), **certificado digital y CAF** (material criptográfico tributario), y módulos de contabilidad y RR.HH. (`apps/human_resources`: datos laborales) [V estructura del README; categorías I]. Exportar/borrar por persona: no documentado [I]; además los DTE tienen plazo legal de conservación tributaria, que limita el borrado [I].
7. Recursos: sin cifra oficial. Django + worker Celery + API PHP + PostgreSQL + Redis/Valkey: 2 vCPU / 2–4 GB [I]. «La emisión masiva necesita Redis… y el worker corriendo aparte» [V].

## 17. Actual Budget (finanzas-actual-budget)

1. Repo `actualbudget/actual`. Última estable **v26.11.0**, 2026-11-02 [V] https://github.com/actualbudget/actual/releases/latest. Kit: `actualbudget/actual-server:26.10.0`.
2. Licencia **MIT** [V] https://github.com/actualbudget/actual/blob/master/LICENSE.txt. Sin carpetas de pago.
3. Marca: no encontré política [I].
4. **VEREDICTO: permitido.**
5. OIDC: **sí, nativo** (`ACTUAL_OPENID_DISCOVERY_URL`, `ACTUAL_OPENID_CLIENT_ID`, `ACTUAL_OPENID_ENFORCE`…) [V] https://actualbudget.org/docs/config/oauth-auth. Ojo [V]: el primer usuario que entra por OpenID queda como dueño del servidor y los tokens no expiran por defecto.
6. Datos: información financiera personal (cuentas, transacciones, beneficiarios, saldos) y, si se activa sincronización bancaria, credenciales/tokens de proveedores [I]. Cada presupuesto se exporta como archivo desde la interfaz y se borra desde ella [I]; hay paquete de API (`@actual-app/api`) [I]. Soporta cifrado de extremo a extremo opcional [I].
7. Recursos: sin cifra oficial; no usa base externa, guarda en el volumen `/data`; la imagen alpine se recomienda para equipos de poca potencia [V] https://actualbudget.org/docs/install/docker. ~256–512 MB RAM [I].

## 18. Node-RED (flujos-node-red)

1. Repo `node-red/node-red`. Última estable **5.0.10**, 2026-11-17 [V] https://github.com/node-red/node-red/releases/latest. Kit: `nodered/node-red:5.0.8`.
2. Licencia **Apache-2.0** [V] https://github.com/node-red/node-red/blob/main/LICENSE. Sin carpetas de pago. Los nodos de terceros que se instalen tienen licencia propia [I].
3. Marca: proyecto de la OpenJS Foundation [V README]; política de marcas de OpenJS [V] https://trademark-policy.openjsf.org/ (PDF): «A trademark must not be used as part of your product name»; «Do not use the OpenJS Foundation trademarks more prominently than your own company, product or service name»; logos en material comercial requieren permiso escrito; formas correctas: «<your product name> for <the OpenJS Foundation mark>», «compatible with…». No comprobé que Node-RED figure en la lista de marcas del PDF [I].
4. **VEREDICTO: permitido**, con nombre de producto propio (sin «Node-RED» dentro del nombre) y sin su logo en la publicidad.
5. OIDC: **sí, por configuración** — `adminAuth` con `type: "strategy"` y una estrategia Passport (p. ej. passport-openidconnect); no hay configuración OIDC lista para usar y la autorización sigue contra una lista local de usuarios [V] https://nodered.org/docs/user-guide/runtime/securing-node-red. Añadir el módulo Passport implica personalizar `settings.js`/imagen (no el código de Node-RED).
6. Datos: usuarios del editor en `settings.js`, credenciales de nodos cifradas, y lo que procese cada flujo (arbitrario) [I]. Sin API de exportar/borrar por persona [I].
7. Recursos: sin cifra oficial consultada hoy [I]; ~256–512 MB RAM [I]. Sin dependencias externas.

## 19. Formbricks (formularios-formbricks)

1. Repo `formbricks/formbricks`. Última estable **6.2.3**, 2026-11-25 [V] https://github.com/formbricks/formbricks/releases/latest. Kit: `ghcr.io/formbricks/formbricks:6.0.2` + hub, cube, SpiceDB, pgvector, Valkey.
2. Licencia **AGPL-3.0** para el núcleo, con excepciones [V] https://github.com/formbricks/formbricks/blob/main/LICENSE: «All content that resides under the "apps/web/modules/ee" directory… is licensed under the license defined in "apps/web/modules/ee/LICENSE"»; SDK y paquetes de encuestas en MIT. `ee/LICENSE` [V] https://github.com/formbricks/formbricks/blob/main/apps/web/modules/ee/LICENSE: «may only be used in production, if you… have a valid Formbricks Enterprise license for the correct number of user seats… it is forbidden to copy, merge, publish, distribute, sublicense, and/or sell the Software.»
3. Marca: no encontré política formal [I]. La documentación de licencias [V] https://formbricks.com/docs/self-hosting/advanced/license indica que ocultar «Powered by Formbricks» y la marca blanca de correos son funciones Enterprise, y «We offer Formbricks white-labeled in some cases» (caso a caso). La misma tabla lista el autoalojamiento para fines comerciales en ambas ediciones.
4. **VEREDICTO: permitido con condición.** Solo funciones AGPL; no activar nada de `ee/` sin licencia por asiento. Funciones Enterprise según la documentación [V]: equipos y roles de acceso, gestión de contactos, flujos, registros de auditoría, **2FA**, SSO OIDC/SAML, quitar la marca. El servicio se entrega con «Powered by Formbricks» visible.
5. OIDC: **de pago** (la tabla marca OIDC SSO y SAML SSO como no disponibles en Community) [V] misma página.
6. Datos: respuestas de encuestas, contactos/atributos, metadatos de respuesta (país, agente de usuario, URL), cuentas del equipo [I]. API de gestión para exportar y borrar respuestas [I]; la gestión de contactos es Enterprise [V].
7. Recursos: **sin cifra oficial** de CPU/RAM [V] https://formbricks.com/docs/self-hosting/deployment-components. La v6 exige siempre: app, Hub (API y worker), Cube, PostgreSQL con pgvector, Redis/Valkey (`maxmemory-policy noeviction`) y SpiceDB; S3 y SMTP según uso [V]. Estimación 2 vCPU / 4 GB [I] — es la pila más pesada del lote junto con Dify y Appsmith.

## 20. Dify (ia-aplicada-dify)

1. Repo `langgenius/dify`. Última estable **1.20.0**, 2026-11-18 [V] https://github.com/langgenius/dify/releases/latest (existen tags `2.0.0-beta.*`, no estables). Kit: `langgenius/dify-api|web:1.17.1` y satélites.
2. Licencia **propia: «Dify Open Source License», Apache-2.0 modificada** (GitHub: NOASSERTION; no hay SPDX) [V] https://github.com/langgenius/dify/blob/main/LICENSE:
   - «Dify may be utilized commercially, including as a backend service for other applications or as an application development platform for enterprises.»
   - «a. Multi-tenant service: Unless explicitly authorized by Dify in writing, you may not use the Dify source code to operate a multi-tenant environment. — Tenant Definition: Within the context of Dify, one tenant corresponds to one workspace.»
   - «b. LOGO and copyright information: In the process of using Dify's frontend, you may not remove or modify the LOGO or copyright information in the Dify console or applications.»
   - «The interactive design of this product is protected by appearance patent.»
   - Los contribuyentes aceptan que el productor puede hacer la licencia «more strict or relaxed».
3. Marca: no encontré política formal [I]; la cláusula (b) obliga a conservar logo y copyright en el frontend.
4. **VEREDICTO: permitido con condición, lectura ambigua.** Una instancia por cliente con **un solo workspace** no es «multi-tenant» según la definición literal (un tenant = un workspace), y el uso comercial está expresamente permitido. Condiciones: un workspace por instancia, logo y copyright de Dify intactos. La ambigüedad: el texto no aclara si operar muchas instancias monoespacio para terceros cuenta como «operate a multi-tenant environment». Antes de vender, **pedir confirmación escrita** al licenciante; si un cliente necesita varios workspaces, licencia comercial.
5. OIDC: **de pago** — el README reserva «SSO, RBAC Security» a Dify Enterprise [V] https://github.com/langgenius/dify/blob/main/README.md.
6. Datos: cuentas (correo, nombre), **conversaciones completas con los modelos**, documentos de las bases de conocimiento y sus vectores, claves de API de proveedores, registros de uso [I]. API para borrar conversaciones y documentos; exportar por persona no es un comando único [I]. Ojo de cumplimiento: el contenido viaja al proveedor de modelos que se configure.
7. Recursos oficiales: CPU «at least 2 cores», RAM «at least 4 GiB» [V] https://docs.dify.ai/en/self-host/quick-start/docker-compose. Con Weaviate, sandbox, plugin daemon y agentes, 8 GB es más realista [I]. Dependencias: PostgreSQL, Redis, base vectorial, proxy SSRF (squid), nginx.

## 21. Fider (ideas-fider-supabase)

1. Repo `getfider/fider`. Última estable **v0.41.0**, 2026-11-25 [V] https://github.com/getfider/fider/releases/latest. Kit: `getfider/fider:v0.38.2`.
2. Licencia **AGPL-3.0** [V] https://github.com/getfider/fider/blob/main/LICENSE. Sin carpetas `ee/`/`commercial/` en el árbol actual [V]. Existe código de facturación y una columna `license_key` (migración `202511282000_add_license_key_to_billing.sql`) [V]; la documentación dice que las variables `STRIPE_*` son del servicio alojado oficial y no se necesitan al autoalojar [V] https://docs.fider.io/hosting-instance. No pude determinar qué controla esa clave de licencia [I].
3. Marca: no encontré política [I].
4. **VEREDICTO: permitido.** Sin modificar no hay obligaciones adicionales de la AGPL; conviene revisar en cada actualización si aparecen funciones sujetas a licencia.
5. OIDC: **sí, nativo como proveedor OAuth2 personalizado** configurado en el panel (la documentación nombra Microsoft, Keycloak y Authentik; no usa el término «OpenID») [V] https://docs.fider.io/hosting-instance. `ALLOW_PRIVATE_NETWORK_TARGETS=true` si el proveedor está en red interna [V].
6. Datos: nombre, correo, avatar, publicaciones, comentarios y votos [I]. El usuario puede borrar su cuenta desde su perfil (anonimiza) y hay API REST de usuarios y publicaciones [I].
7. Recursos: sin cifra oficial de CPU/RAM [V]. Binario Go, ~128–256 MB RAM [I]. Dependencias oficiales: «Fider requires PostgreSQL 12+» y un proveedor de correo obligatorio («Fider cannot start without an email provider») [V].

---

## Tabla resumen

| Proyecto | Versión estable (fecha) | Licencia SPDX | Términos adicionales / restricción | Veredicto | OIDC en edición libre | RAM |
|---|---|---|---|---|---|---|
| Moodle | 5.3.1 (2026-11-12) | GPL-3.0 (-or-later [I]) | Política de marca: no usar «Moodle» para hosting comercial sin permiso | Permitido con condición (marca) | Sí, nativo | 512 MB mín., 1 GB+ rec. [V] |
| HedgeDoc | 1.12.3 (2026-11-27) | AGPL-3.0 | Ninguno | Permitido | Sí, OAuth2 genérico nativo | ~0,5–1 GB [I] |
| ntfy | 2.38.3 (2026-11-27) | Apache-2.0 OR GPL-2.0 | Ninguno | Permitido | No | ~100 MB [I] |
| Rspamd | 4.3.1 (2026-11-22) | Apache-2.0 | Ninguno (ClamAV y Redis del kit, aparte) | Permitido | No aplica | ~1 GB; +2–3 GB con ClamAV [I] |
| Mailu | 2024.06.76 (2026-11-28) | MIT | Ninguno | Permitido | No (solo cabecera de proxy) | 1 GB sin ClamAV, 3 GB con [V] |
| Appsmith CE | 2.7.2 (2026-11-19) | Apache-2.0 | EE en imagen aparte; quitar marca es de pago | Permitido | No, Enterprise | 8 GB [V] |
| Baserow | 2.4.3 (2026-11-14) | MIT + `premium/` y `enterprise/` propietarias | Premium/Enterprise exigen suscripción por usuario | Permitido con condición (solo parte MIT) | No, Advanced/Enterprise | ~4 GB [I] |
| linkding | 1.47.0 (2026-09-13) | MIT | Ninguno | Permitido | Sí, nativo | ~256 MB [I] |
| Discourse | 2026.11.0 (2026-11-24) | GPL-2.0 (-or-later) | Marca registrada; sin política publicada | Permitido | Sí, plugin oficial incluido | 1 GB mín., 2 GB+ rec. [V] |
| Dolibarr | 24.0.4 (2026-11-25) | GPL-3.0-or-later | Reglas de marca: el nombre no puede ser «Dolibarr» ni «Dolibarr + palabra» | Permitido con condición (marca) | Sí, nativo | ~0,5–1 GB [I] |
| OpenSpeedTest | 2.0.9 (2026-11-21, Docker Hub) | MIT | Ninguno | Permitido | No | ~128 MB [I] |
| draw.io | 32.7.7 (2026-11-25) | Apache-2.0 (imagen: GPL-3.0) | Upstream: «test version… paid production version»; marca exige permiso escrito | Permitido con condición, con riesgo — pedir confirmación | No aplica | ~0,5–1 GB [I] |
| LimeSurvey CE | 7.12.0 (2026-11-24) | GPL-2.0-or-later | Permiso escrito para anunciar hosting con el nombre | Permitido con condición (marca) | No (LDAP / servidor web) | ~0,5–1 GB [I] |
| Shlink | 5.1.9 (2026-11-21) | MIT | Ninguno | Permitido | No | ~256–512 MB [I] |
| pretix | 2026.9.3 (2026-11-20) | AGPL-3.0 + términos §7 | SaaS pierde la exención de §13; atribución no removible; plugins deben ser AGPL | Permitido con condición (fuente + atribución + plugins libres) | Parcial: solo cuentas de clientes | 2–4 GB [I] |
| LibreDTE (app-slim) | Sin estable: v0.1.0b1 beta (2026-10-02) | AGPL-3.0 + términos propios obligatorios | Aviso de autoría obligatorio; sin uso de marca; sin licencia comercial; términos modificables sin aviso | Permitido con condición (aviso + marca) — pedir confirmación | No verificado | 2–4 GB [I] |
| Actual Budget | 26.11.0 (2026-11-02) | MIT | Ninguno | Permitido | Sí, nativo | ~256–512 MB [I] |
| Node-RED | 5.0.10 (2026-11-17) | Apache-2.0 | Marca OpenJS: no usarla en el nombre del producto | Permitido | Sí, vía estrategia Passport | ~256–512 MB [I] |
| Formbricks | 6.2.3 (2026-11-25) | AGPL-3.0 + `ee/` propietaria | EE exige licencia por asiento (SSO, 2FA, roles, quitar marca) | Permitido con condición (solo parte AGPL) | No, Enterprise | ~4 GB [I] |
| Dify | 1.20.0 (2026-11-18) | Propia (Apache-2.0 modificada, sin SPDX) | Prohibido multi-tenant (1 tenant = 1 workspace); no quitar logo | Permitido con condición (1 workspace por instancia, logo intacto) — pedir confirmación | No, Enterprise | 4 GiB mín. [V] |
| Fider | 0.41.0 (2026-11-25) | AGPL-3.0 | Ninguno detectado | Permitido | Sí, OAuth2 personalizado nativo | ~256 MB [I] |

## Lo que no pude verificar

- **Políticas de marca**: no localicé página oficial para HedgeDoc, ntfy, Rspamd, Mailu, Appsmith, Baserow, linkding, Shlink, Actual Budget, Formbricks, Dify, Fider ni pretix (más allá de su FAQ de licencias). Para Discourse solo consta la frase del `COPYRIGHT.md`; `discourse.org/trademark` da 404 y el hilo de Meta dio 403.
- **Node-RED**: no confirmé que figure en la lista de marcas del PDF de OpenJS.
- **Moodle**: la herramienta de solicitudes de datos (la página de docs dio 404) y el sufijo «or later» de la licencia.
- **Fider**: qué controla la columna `license_key` añadida en la migración de 2025-11.
- **Dify**: si operar muchas instancias de un solo workspace para terceros cuenta como «multi-tenant environment»; el texto no lo resuelve.
- **draw.io**: alcance jurídico de la frase «test version… paid production version» (está en el README, no en la licencia).
- **LibreDTE**: OIDC, exportación/borrado de datos y requisitos; no hay versión estable ni tags en `libredte-lib-core-api`.
- **Punto 6 (datos personales y API de exportar/borrar)**: salvo donde se marca [V] (HedgeDoc, ntfy, Mailu, Discourse, Dolibarr, Shlink, pretix), las categorías y mecanismos son [I].
- **Punto 7 (recursos)**: solo hay cifra oficial para Moodle, Mailu, Appsmith, Discourse, Dify, y parciales para Dolibarr y LimeSurvey; el resto son estimaciones.
- **Appsmith**: la página de capacidad no se pudo leer; CPU y disco quedan sin cifra oficial.
- **Imágenes propias del kit** (`hefesto-academia-moodle`, `hefesto-crm`, `hefesto-encuestas`, `hefesto-enlaces`) y Discourse (fuera del compose): no revisé qué empaquetan; el veredicto asume upstream sin modificar.
- **Componentes acompañantes** (ClamAV, Redis 8, Weaviate, SpiceDB, Cube, squid, Mailpit, Caddy): fuera del lote, licencias no verificadas.
