# Marca Hefesto con solo configuración oficial: 9 servicios gestionados

Fecha: 2026-12-01. Investigación de solo lectura (documentación oficial, código publicado y kits en `/home/cesar/Dev/personal/mvp/`). Regla: sin tocar código fuente y sin funciones de pago. El informe dice QUÉ se puede configurar, no con qué valores; no se definió ningún color ni variable de marca. «No encontrado» = no hallé fuente oficial.

## Tabla resumen

Leyenda: sí / no / de pago / parcial / nv (no verificado).

| Servicio | Nombre | Logotipo | Color | Tema oscuro | CSS oficial | Correos | Página pública |
|---|---|---|---|---|---|---|---|
| Agenda (Easy!Appointments 1.6.0) | sí | sí (favicon no) | sí (1 color) | sí (tema `darkly`, no por omisión) | no (marca blanca de pago) | parcial (nombre y enlace; «Powered by» fijo) | parcial (campos y textos; pie fijo) |
| Boletines (listmonk 6.2.x) | sí | sí (logo y favicon por URL) | solo vía CSS | no encontrado | sí (público) | sí en campañas; sistema solo con `--static-dir` | sí (CSS e idioma; pie «listmonk» fijo) |
| Manual (BookStack 26.x) | sí | sí (logo e ícono) | sí (7 colores por modo) | sí | sí (HTML de cabecera) | parcial (remitente y nombre) | sí |
| Bóveda (Vaultwarden 1.37.x) | parcial (solo remitente e invitaciones) | no | solo vía CSS | nv | sí (desde 1.33) | sí (plantillas, en inglés) | no existe |
| Métricas (Umami 3.x) | no | de pago (Business) | no encontrado | no encontrado | no encontrado | no aplica | de pago (marca blanca) |
| Firmas (DocuSeal 3.3.x libre) | no encontrado | de pago (Pro) | no encontrado | no encontrado | no encontrado | sí en texto; HTML de pago (dudoso) | marca blanca de pago |
| Atención (Chatwoot 4.x CE) | de pago | de pago | parcial (por inbox y portal) | nv | no | remitente sí; «Powered by» de pago | parcial (widget y portal; «Powered by» de pago) |
| Documentos (Nextcloud 35) | sí | sí | sí (2 colores) | sí | sí (app `theming_customcss`) | sí (nombre, color; remitente en config.php) | sí (tema general, sin confirmar con URL) |
| Analítica (Metabase OSS 0.64/0.65) | de pago (solo `MB_SITE_NAME` interno) | de pago | de pago | solo embeds de invitado | no | remitente sí; resto nv | parcial (tema, título, idioma; banner de pago) |

## Clasificación final

- **Se alinea bien con configuración:** Nextcloud (nombre, logo, favicon, 2 colores, tema oscuro forzable, CSS por app oficial), BookStack (nombre, logo, 7 colores en claro y oscuro, CSS de cabecera).
- **Se alinea a medias:** Easy!Appointments (nombre, logo y 1 color, pero sin CSS y con «Powered By» fijo), listmonk (logo, favicon y CSS público, pero pie «listmonk» fijo y sin selector de color), Vaultwarden (CSS oficial y correos, pero logo sin soporte y cliente web Bitwarden).
- **Casi nada:** Chatwoot CE (nombre, logo y «Powered by» son premium), Metabase OSS (apariencia entera es Pro/Enterprise), DocuSeal (logo y marca blanca Pro, atribución obligatoria por licencia), Umami (marca blanca de pago, sin ajustes de marca documentados).

## Fichas

### 1. Agenda — Easy!Appointments 1.6.0
Kit: `hefesto-agenda-easyappointments-mariadb`.
- **Nombre:** sí. Ajustes generales, «Company name», con correo y enlace. Sale en la reserva, el título y el pie de correos. El sufijo «| Easy!Appointments» queda fijo en `<title>` y `og:title`. Fuente: https://raw.githubusercontent.com/alextselegidis/easyappointments/1.6.0/application/views/pages/general_settings.php y `.../layouts/booking_layout.php`.
- **Logotipo/favicon:** «Company logo» sí (cabecera de reserva, máx. 56 px de alto; `.../components/booking_header.php`). Favicon no configurable (archivo fijo `assets/img/logo.png`). El login del backend usa también ese archivo fijo. No es de pago.
- **Color/tema:** un solo «Company color». Selector «Theme» con 10 temas Bootstrap, entre ellos `darkly` (oscuro, no por omisión). Fuente: https://api.github.com/repos/alextselegidis/easyappointments/contents/assets/css/themes?ref=1.6.0 y notas https://github.com/alextselegidis/easyappointments/releases/tag/1.6.0
- **CSS oficial:** no hay campo. White Label es de pago (50 EUR; 500 EUR Extended): https://easyappointments.org/premium
- **Correos:** configurables nombre y enlace de empresa en el pie. Color del correo y textos fijos (idioma). SMTP y remitente en el panel.
- **Página pública:** `booking_settings.php`: mostrar/exigir campos estándar, 5 campos personalizados con etiqueta, avisos legales, mensaje de reserva desactivada.
- **Idioma:** sí, «Default language» en ajustes generales.
- **Marca no removible:** «Powered By Easy!Appointments» en pie de reserva y correos, sufijo del título, página «Acerca de». Solo White Label (pago) lo quita.
- **Licencia:** GPL-3.0 sin cláusula de marca. https://raw.githubusercontent.com/alextselegidis/easyappointments/master/LICENSE
- **Kit:** fija `MAIL_FROM_NAME: Hefesto Agenda` (`compose.yaml:35`). Falta nombre de empresa, logo, color, tema e idioma (la doc solo dice «usar opciones nativas»).

### 2. Boletines — listmonk 6.2.x
Kit: `hefesto-boletines-listmonk-supabase` (imagen `listmonk/listmonk:v6.2.0`).
- **Nombre:** sí, en el panel (Ajustes > General); aparece en el título de las páginas públicas. Etiqueta exacta en 6.2 no verificada. Fuente: https://raw.githubusercontent.com/knadh/listmonk/master/static/public/templates/index.html
- **Logotipo/favicon:** sí, por URL (`LogoURL`, `FaviconURL`). Afecta a páginas del suscriptor; que cambie el logo del panel no está confirmado. No es de pago.
- **Color/tema:** sin selector de color; solo por CSS. Tema oscuro: no encontrado.
- **CSS oficial:** sí, CSS/JS para páginas públicas en Ajustes > Appearance, guardado en la base (sobrevive a actualizaciones): https://listmonk.app/docs/templating/. CSS de administración: PR https://github.com/knadh/listmonk/pull/438, estado en 6.2 no verificado. Plantillas del sistema solo con `--static-dir` (mantenimiento manual en cada actualización).
- **Correos:** plantilla de campaña HTML libre. Correos del sistema llevan «Powered by listmonk» en `static/email-templates/base.html`; solo cambia con `--static-dir`. Remitente en el panel.
- **Página pública:** formulario con listas, captcha opcional; textos por claves de idioma, sobrescribibles con `--i18n-dir`: https://listmonk.app/docs/i18n/
- **Idioma:** existe `es.json`; dónde se fija el idioma por omisión no está en la doc leída.
- **Marca no removible:** «Propulsado por listmonk» en páginas públicas y correos del sistema; solo con `--static-dir`. No hay opción de pago.
- **Licencia:** AGPL-3.0 sin términos de marca vistos. https://raw.githubusercontent.com/knadh/listmonk/master/LICENSE
- **Kit:** `templates/boletin-base.html` con cabecera «HEFESTO · BOLETINES» y enlace de baja; envío desactivado. Falta logo, favicon, CSS público, idioma, nombre del sitio y `--static-dir`.

### 3. Manual interno — BookStack 26.x
Kit: `hefesto-wiki-bookstack-mariadb` (`linuxserver/bookstack:version-v26.09.1`).
- **Nombre:** sí, «Application Name» (Ajustes > Personalización); sale en cabecera (se puede ocultar) y correos. https://raw.githubusercontent.com/BookStackApp/BookStack/development/lang/en/settings.php
- **Logotipo/favicon:** sí. Logo (86 px de alto) e ícono PNG cuadrado de 256 px. No de pago.
- **Color/tema:** 7 colores por modo (principal, enlaces, estantería, libro, capítulo, página, borrador). Oscuro soportado con colores propios; omisión clara, `APP_DEFAULT_DARK_MODE=true` lo invierte; la preferencia del usuario manda. https://www.bookstackapp.com/docs/admin/visual-customisation/
- **CSS oficial:** sí, «Custom HTML Head Content» en la base (sobrevive). Temas visuales `APP_THEME` (`themes/<nombre>`): oficial pero con vistas no estables entre versiones. https://github.com/BookStackApp/BookStack/blob/development/dev/docs/visual-theme-system.md y https://www.bookstackapp.com/docs/admin/hacking-bookstack/
- **Correos:** `MAIL_FROM` y `MAIL_FROM_NAME`; nombre de la app en los textos. Cambiar el texto/plantilla: no encontrado en la doc. https://www.bookstackapp.com/docs/admin/email-webhooks/
- **Página pública:** esquema de color y logo en login y páginas públicas, enlaces de pie, página de inicio elegible.
- **Idioma:** `APP_LANG`.
- **Marca no removible:** no encontré «Powered by» obligatorio; solo logo e ícono por omisión (reemplazables). «BookStack®» es marca registrada de Daniel Brown (https://www.bookstackapp.com/about/); política de marca: no encontrada (404).
- **Licencia:** MIT, solo exige conservar el aviso. https://raw.githubusercontent.com/BookStackApp/BookStack/development/LICENSE
- **Kit:** `APP_LANG=es`, zona horaria, `MAIL_FROM_NAME: Hefesto Wiki`, SMTP. Falta logo, ícono, colores, modo oscuro, tema (`docs/ESTRUCTURA-Y-PERMISOS.md:10` solo lo menciona).

### 4. Bóveda — Vaultwarden 1.37.x
Kit: `hefesto-boveda-vaultwarden-sqlite`.
- **Nombre:** sin variable de nombre de producto. `SMTP_FROM_NAME` (remitente) e `INVITATION_ORG_NAME` (invitaciones). https://raw.githubusercontent.com/dani-garcia/vaultwarden/main/.env.template
- **Logotipo/favicon:** sin soporte oficial; reemplazar archivos dejó de funcionar (SVG compilados en el cliente). https://vaultwarden.discourse.group/t/custom-logo-replacement-no-longer-works-in-recent-vaultwarden-versions/4891 y https://vaultwarden.discourse.group/t/is-there-a-way-to-customize-logo-icons/4924 (foros, no documentación oficial).
- **Color/tema:** sin ajuste; solo por CSS. Tema claro/oscuro: nv.
- **CSS oficial:** sí desde 1.33.0, `TEMPLATES_FOLDER/scss/user.vaultwarden.scss.hbs`. Cubre carga, login y barra lateral. Sobrevivencia a actualizaciones no declarada; selectores sobre un cliente compilado pueden romperse. https://github.com/dani-garcia/vaultwarden/wiki/Customize-Vaultwarden-CSS
- **Correos:** plantillas handlebars editables en `TEMPLATES_FOLDER/email`; se actualizan a mano en cada versión; salen en inglés. https://github.com/dani-garcia/vaultwarden/wiki/Translating-the-email-templates
- **Página pública:** no hay; solo la pantalla de ingreso (por CSS).
- **Idioma:** sin variable de idioma por omisión en el servidor; el del cliente web lo elige cada usuario (no encontrado en fuente oficial).
- **Marca no removible:** cliente web, apps móviles y extensiones son Bitwarden y no se configuran desde el servidor. `WEB_VAULT_FOLDER` apunta a otro cliente, lo que ya es otro artefacto. https://github.com/dani-garcia/vaultwarden/wiki/Disabling-or-overriding-the-Vault-interface-hosting
- **Licencia:** servidor AGPL-3.0 sin términos de marca. https://raw.githubusercontent.com/dani-garcia/vaultwarden/main/LICENSE.txt . Licencia del cliente web y marcas de Bitwarden: no encontrado.
- **Kit:** `SMTP_FROM_NAME` «Hefesto Boveda» (`compose.yaml:28`) y `DOMAIN`. Falta `INVITATION_ORG_NAME`, `TEMPLATES_FOLDER` con CSS y correos en español.

### 5. Métricas — Umami 3.x
Kit: `hefesto-metricas-umami-supabase` (imagen `3.4.0`).
- **Nombre/logo/favicon:** las variables oficiales no incluyen marca. https://docs.umami.is/docs/environment-variables . La marca blanca de páginas de compartir es del plan Business (https://docs.umami.is/docs/cloud/white-label); esa página es de Cloud y no dice si aplica a instalaciones propias.
- **Color/tema/CSS:** no encontrado.
- **Correos:** no envía correos de producto.
- **Página pública:** compartir existe; solo se documenta la marca blanca de pago. `docs.umami.is/docs/share-url` dio 404.
- **Idioma:** `DEFAULT_LOCALE` (desde 3.1.0) es variable de build; la imagen prefabricada no la toma. El usuario elige idioma al entrar.
- **Marca no removible:** qué marca muestra la página de compartir: no encontrado; la quita solo la marca blanca de pago.
- **Licencia:** MIT. https://raw.githubusercontent.com/umami-software/umami/master/LICENSE
- **Kit:** `APP_SECRET`, `TWO_FACTOR_ENCRYPTION_KEY`, `NEXT_TELEMETRY_DISABLED`. Falta (opcional, de ejecución) `DISABLE_TELEMETRY`, `DISABLE_UPDATES`, `TRACKER_SCRIPT_NAME`, `COLLECT_API_ENDPOINT`.

### 6. Firmas — DocuSeal 3.3.x libre
Kit: `hefesto-firmas-docuseal-supabase` (`docuseal/docuseal:3.3.2`).
- **Nombre:** no encontrado.
- **Logotipo:** el logo de empresa es Pro (https://www.docuseal.com/resources/upload-company-logo.md ; https://www.docuseal.com/pricing). Favicon: no encontrado.
- **Color/tema/CSS:** no encontrado.
- **Correos:** mensajes con variables (`{{submitter.name}}`, `{{documents.link}}`); HTML solo Pro. Las dos fuentes oficiales se contradicen sobre si el texto plano es gratis. https://www.docuseal.com/resources/personalize-email-messages.md . Remitente: la tabla de precios lista «email from company address» como libre.
- **Página de firma:** contenido y pie no documentados; marca blanca Pro.
- **Idioma:** panel 7 idiomas (Ajustes > Cuenta); formulario de firma 14, según navegador del firmante; sin variable por omisión. https://www.docuseal.com/resources/languages-support.md
- **Marca no removible / licencia:** AGPLv3 con Sección 7(b): «a covered work must retain the original DocuSeal attribution in interactive user interfaces». Quitarla incumple la licencia. https://raw.githubusercontent.com/docusealco/docuseal/master/LICENSE_ADDITIONAL_TERMS . Dónde aparece exactamente: no encontrado.
- **Kit:** README: sin modificar ni Pro. `SMTP_FROM` con valor de ejemplo `firmas@example.invalid` (`compose.yaml:52`). Falta remitente real y textos de correo (desde el panel).

### 7. Atención — Chatwoot 4.x CE
Kit: `hefesto-atencion-chatwoot-supabase` (`chatwoot/chatwoot:v4.18.0-ce`).
- **Nombre:** `INSTALLATION_NAME` (omisión «Chatwoot»), bloqueado; no aparece en `super_admin/installation_configs`; Chatwoot puede sobrescribirlo al actualizar. https://raw.githubusercontent.com/chatwoot/chatwoot/develop/config/installation_config.yml
- **Logo/favicon:** claves `LOGO`, `LOGO_DARK`, `LOGO_THUMBNAIL` (favicon 512x512). Personalizar la marca es premium: «customise the branding by modifying the source code» en CE. https://developers.chatwoot.com/self-hosted/faq . Con plan `community` se reponen a «Chatwoot» (`enterprise/config/premium_installation_config.yml`, https://raw.githubusercontent.com/chatwoot/chatwoot/develop/enterprise/config/premium_installation_config.yml). Si la imagen `-ce` incluye `enterprise/`: nv.
- **Color/tema:** sin clave global. Color por inbox (widget) y por portal (cabecera, hex; logo claro y oscuro). https://developers.chatwoot.com/api-reference/help-center/update-a-portal
- **CSS oficial:** no encontrado (`DASHBOARD_SCRIPTS` bloqueado).
- **Correos:** `MAILER_SENDER_EMAIL` acepta `Marca <correo@dominio>`: https://developers.chatwoot.com/self-hosted/configuration/environment-variables . El pie «Powered by» usa `BRAND_NAME`/`BRAND_URL`, bloqueados y premium.
- **Widget:** «Powered by» se oculta con `disable_branding`, premium (`config/features.yml`). `WIDGET_BRAND_URL` premium. Textos/lanzador por inbox: no encontrado (manual dio 404).
- **Idioma:** `DEFAULT_LOCALE`, gratis.
- **Marca no removible:** «Powered by» de widget y correos, nombre y logo en login y panel, apps móviles (no encontrado).
- **Licencia:** CE MIT; `enterprise/` con otra licencia; sin cláusula de marca. https://raw.githubusercontent.com/chatwoot/chatwoot/develop/LICENSE
- **Kit:** `MAILER_SENDER_EMAIL` «Hefesto Atencion <soporte@example.invalid>» provisional (`compose.yaml:26`), SMTP. Falta `DEFAULT_LOCALE`, widget y portal. `docs/FLUJO-COMERCIAL.md` ya advierte no prometer funciones de pago.

### 8. Documentos — Nextcloud 35
Kit: `hefesto-documentos-nextcloud-supabase`.
- **Nombre/lema/enlace:** Ajustes > Theming u `occ theming:config name|slogan|url`. https://docs.nextcloud.com/server/stable/admin_manual/configuration_server/theming.html (la doc `stable` ya muestra la 36)
- **Logo/favicon:** `occ theming:config logo|favicon|logoheader`. Sin indicación de pago. Favicon SVG requiere `imagick` o subida manual.
- **Color:** color primario y de fondo (2), más imagen de fondo y de login. https://raw.githubusercontent.com/nextcloud/server/master/apps/theming/lib/Command/UpdateConfig.php
- **Tema oscuro:** `enforce_theme` en `config.php` (visto en `master`; en 35: nv). https://raw.githubusercontent.com/nextcloud/server/master/config/config.sample.php
- **CSS oficial:** no en la doc de administración. App `theming_customcss` (AGPL, 1.22.0, Nextcloud 26 a 35): https://raw.githubusercontent.com/nextcloud/theming_customcss/master/appinfo/info.xml . El CSS puede romperse entre versiones.
- **Correos:** plantilla con nombre, logo y color primario de theming; remitente `mail_from_address`/`mail_domain` en `config.php`. Texto del pie: nv.
- **Página pública:** el enlace compartido usa el theming general (inferencia, sin URL).
- **Idioma:** `default_language`, `default_locale` en `config.php`.
- **Marca no removible / licencia:** apps móviles y de escritorio solo permiten cambiar enlaces de descarga; el branding de clientes es servicio de pago de Nextcloud GmbH. Marca registrada «Nextcloud»: no usar para publicitar hosting ni en dominios sin permiso; un cliente modificado no puede llevar «Nextcloud» en el nombre. https://nextcloud.com/trademarks/ . Código AGPL-3.0 sin términos de marca: https://raw.githubusercontent.com/nextcloud/server/master/COPYING . Riesgo comercial: vender «hosting de Nextcloud» cae en las reglas de la marca.
- **Kit:** `scripts/container/configure.sh` fija nombre «Hefesto Documentos», lema, color y URL (usa la clave obsoleta `color`). `config/hefesto.config.php`: idioma `es`, `es_CL`, región `CL`. Falta logo, favicon, `enforce_theme`, `theming_customcss`, enlaces de apps y `mail_from_address`. El color ya presente en el kit no se verificó como el oficial de la marca.

### 9. Analítica — Metabase OSS 0.64/0.65
Kit: `hefesto-analitica-metabase-supabase`.
- **Nombre/logo/favicon/colores/fuente:** `MB_APPLICATION_NAME`, `MB_APPLICATION_COLORS`, `MB_APPLICATION_LOGO_URL`, `MB_APPLICATION_FAVICON_URL` y `MB_SHOW_METABASE_LINKS` son Pro/Enterprise. https://www.metabase.com/docs/latest/configuring-metabase/appearance y https://www.metabase.com/docs/latest/configuring-metabase/environment-variables . `MB_SITE_NAME` es gratis pero solo interno.
- **Tema oscuro:** solo en embeds de invitado (https://www.metabase.com/docs/latest/embedding/guest-embedding). Tema de la aplicación en OSS: nv.
- **CSS oficial:** no encontrado.
- **Correos:** `MB_EMAIL_FROM_ADDRESS` y `MB_EMAIL_FROM_NAME` gratis. Pie y textos: nv.
- **Página pública:** embeds de invitado con `locale` y `with-title` gratis; banner «Powered by Metabase» solo se quita en Pro/Enterprise. SSO de embebido es de pago.
- **Idioma:** `MB_SITE_LOCALE`, gratis (interfaz, correos y alertas).
- **Marca no removible y licencia:** nombre, logo, favicon, colores, enlaces y banner. AGPL; el embebido exige AGPL, licencia comercial o la de embebido, que obliga a mantener «Powered by Metabase». https://www.metabase.com/license/ . La licencia comercial prohíbe quitar o tapar el logo si el plan lo exige (secciones 1.3, 1.5, 2.1): https://www.metabase.com/license/commercial
- **Kit:** `compose.yaml:28-31` fija `MB_SITE_URL`, `MB_SITE_LOCALE: es`, `MB_REPORT_TIMEZONE`, `MB_ANON_TRACKING_ENABLED: false`. Falta `MB_SITE_NAME` y remitente de correo. `scripts/configure.py` solo genera secretos.

## Lo que no pude verificar

- **Easy!Appointments:** si el correo incluye el logo de empresa configurado (usa `cid:logo.png`); si el backend muestra el logo y nombre configurados; otras cadenas «Powered by» fuera de los archivos leídos.
- **listmonk:** etiquetas exactas en 6.2 de nombre, logo, favicon, «from email» e idioma por omisión (archivos `.vue` dieron 404); CSS de administración y modo oscuro del panel; si el logo del panel cambia; compatibilidad de `--static-dir` con el kit.
- **BookStack:** plantilla del esquema de 7 colores (deducido de las claves de idioma); política de marca (404); texto de correos con tema visual; «Powered by» en vistas no leídas.
- **Vaultwarden:** tema claro/oscuro, idioma por usuario, licencia del cliente web y condiciones de marca de Bitwarden en apps y extensión; vigencia del CSS tras cada actualización. Logo: solo foros.
- **Umami:** color, tema, CSS y título en edición libre; contenido y marca de la página de compartir; si la marca blanca de Business aplica a instalaciones propias. `share-url` y `themes` dieron 404.
- **DocuSeal:** nombre, favicon, tema oscuro, CSS, contenido y pie de la página de firma, idioma de correos, si el texto plano de correos es gratis, dónde aparece la atribución.
- **Chatwoot:** guía de personalización del widget (404); si la imagen `-ce` incluye `enterprise/` y qué pasa con claves editadas en la base tras actualizar; modo oscuro; apps móviles; ubicación exacta de los campos del portal en el panel.
- **Nextcloud:** compatibilidad de `theming_customcss` con 35 en producción y con 36; pie de correos y de enlace compartido; `enforce_theme` en 35.
- **Metabase:** tema de la aplicación en OSS, pie de correos, banner en enlaces públicos no de invitado.
- Nada de lo anterior incluye valores de color ni variables propias de la marca Hefesto: no se inventaron.
