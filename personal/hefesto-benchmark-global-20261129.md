# Hefesto: comparación con referentes globales y brechas (29-nov-2026)

Investigación web hecha solo en modo lectura. Ningún repo se tocó y no hubo push. Las búsquedas se hicieron por categorías
genéricas, sin mencionar a Hefesto ni sus productos.

**Cómo leer las etiquetas**
- **[V]** = verificado en una fuente durante esta investigación (la URL está en §D). Si la fuente es de un tercero, se dice.
- **[I]** = inferencia mía o conocimiento previo que no volví a comprobar en esta sesión.
- Los precios cambian por país y por fecha. Hay que confirmarlos antes de usarlos en material comercial.

---

## Resumen ejecutivo

1. **El plan «Rescatar mi sitio» ya tiene un competidor directo en preparación.** Wix ofrece una *Site Import API* agéntica en beta
   cerrada [V]. Recibe una URL o archivos CSV, la migración tarda 15–60 min y en cada etapa entrega documentos de revisión
   («mapping plan», «gaps»). El agente puede hacer preguntas a mitad del proceso y el import se puede retomar durante 7 días.
   Cart2Cart y LitExtension cobran por volumen y dan una demo gratis limitada [V]. LitExtension cobra aparte los URLs SEO,
   los 301 y la migración de contraseñas [V].
   Hefesto puede ganar en tres frentes: la vista previa antes de pagar, que los 301 y el SEO vengan incluidos, y la integración
   con lo chileno (SII y Webpay) desde el primer día.
2. **Para cobrar suscripciones en Chile no hace falta construir pasarela propia.**
   - Transbank Oneclick Mall: inscribe la tarjeta una vez y cobra «en cualquier momento» con el `tbkUser` [V].
   - Fintoc: Checkout Session con `flow=subscription` y PAC sobre cuenta bancaria [V].
   - Mercado Pago: `/preapproval` [V].
   - Flow: tiene suscripciones con «Cargo Automático» [V, manual de Flow].
3. **Boleta y factura.** Lo realista es un conector intercambiable con un proveedor que ya tiene API (OpenFactura/Haulmer [V],
   Bsale [V vía terceros], LibreDTE Plus [V]). La emisión directa al SII queda para una fase posterior. El SII tiene REST para
   boleta y SOAP para factura [V], así que la emisión directa es cara de mantener.
4. **La IA sobre los datos del negocio ya es lo esperado.** Shopify Sidekick viene incluido en el plan, es proactivo, respeta
   los permisos del personal y crea automatizaciones desde lenguaje natural [V]. HubSpot cobra a su agente de atención
   USD 0,50 por conversación resuelta [V].
5. **Ley 21.719.** El Congreso despachó la postergación al **15-oct-2027** (17-nov-2026). Al 18-nov no había salido en el Diario
   Oficial, y mientras no salga la fecha legal sigue siendo el 1-dic-2026 [V, fuentes secundarias]. El panel ARCOP es un
   diferenciador real ahora mismo: el 72 % de 127 organizaciones consultadas no se sentía preparada [V].
6. **Certificación.** Un SOC 2 Type II cuesta del orden de USD 15–45 k solo en auditoría, más USD 4–25 k al año de plataforma, y toma
   6–15 meses [V, fuentes de proveedores]. Para una empresa chica lo realista hoy es hacer visibles los controles (página de
   confianza, página de estado, exportación total, auditoría visible, passkeys) y alinearse con ISO 27001 sin certificar todavía
   [I].

---

## A. Tabla de brechas priorizada

Escala de esfuerzo: C = chico (≤2 semanas), M = mediano (2–6 semanas), G = grande (más de 6 semanas). Las estimaciones de esfuerzo
son inferencia [I].

| # | Función | Quién la tiene (evidencia) | Impacto para el cliente | Esfuerzo | Prio |
|---|---|---|---|---|---|
| 1 | Migración guiada por agente: rastreo más API, plan de mapeo revisable, preguntas a mitad de camino, reanudable | Wix Site Import (beta cerrada) [V]; Cart2Cart y LitExtension sin agente [V] | Alto: es la puerta de entrada de «Rescatar mi sitio» | G | P1 |
| 2 | Demo de migración gratis con datos reales antes de pagar | Cart2Cart (demo limitada, el precio sale después) [V]; LitExtension [V] | Alto: baja la fricción de la compra | M | P1 |
| 3 | 301 automáticos más URLs SEO más contraseñas de clientes incluidos, no como extras | LitExtension los cobra aparte [V]; MigrationPro incluye 301 [V] | Alto: no se pierde SEO; diferenciador de precio | M | P1 |
| 4 | Suscripción con tarjeta inscrita (cobro recurrente sin el cliente presente) | Transbank Oneclick Mall [V]; Shopify con Webpay Plus desde dic-2025 [V] | Alto: es el cobro del propio Hefesto y de Calify | M | P1 |
| 5 | Boleta y factura electrónica integradas en POS y tienda | Bsale y Jumpseller+Bsale [V]; Odoo con localización CL [I] | Crítico en Chile: sin DTE no hay venta formal | M (vía proveedor) / G (directo al SII) | P1 |
| 6 | Asistente de IA sobre los datos del negocio, proactivo y con permisos por rol | Shopify Sidekick incluido en el plan [V]; HubSpot Breeze [V] | Alto: es lo esperado en 2026 | G | P1 |
| 7 | Exportación total del negocio (CSV/JSON de todo, programable) | Shopify CSV nativo más apps [V parcial]; Odoo [I] | Medio-alto: confianza y Ley 21.719 (portabilidad) | C | P1 |
| 8 | Página de estado pública más SLA escrito | Habitual en Vercel, Laravel Cloud, Shopify [I] | Medio: confianza B2B | C | P1 |
| 9 | Notificaciones por WhatsApp (pedido, cita, cobro) | Meta Cloud API, cobro por mensaje y CLP desde abr-2026 [V] | Alto en Chile [I] | M | P1 |
| 10 | Multicourier con cotización y etiqueta (Shipit/Envíame) | Shopify y Tiendanube con apps de couriers [V] | Alto en comercio electrónico | M | P2 |
| 11 | Ambientes de vista previa por cambio, rollback instantáneo y protección de versiones | Vercel (rollback, skew protection) [V]; Laravel Cloud (previews, hibernación) [V] | Medio: es de Studio y del lado del desarrollador | M | P2 |
| 12 | Constructor por prompt o desde una URL que se puede seguir editando | Wix Harmony/Vibe «crear desde URL» [V]; Squarespace Blueprint; Framer; Webflow AI [V vía terceros] | Medio-alto: onboarding en minutos | G | P2 |
| 13 | Sincronización con marketplaces (Mercado Libre y Falabella) | Defontana, Jumpseller, Multivende [V] | Medio-alto para quien vende productos | M–G | P2 |
| 14 | Registro de auditoría visible para el cliente dueño | HubSpot y Zoho en planes altos [I] | Medio: confianza y Ley 21.719 (trazabilidad) | C | P2 |
| 15 | Passkeys y 2FA obligatoria para el personal | Shopify y Google [I] | Medio | C | P2 |
| 16 | Simulación o pruebas A/B de cambios de tienda | Shopify SimGym (Winter '26) [V] | Bajo-medio | G | P3 |
| 17 | POS por ubicación con inventario multibodega | Shopify POS Pro USD 89 por ubicación al mes [V] | Medio para retail | M | P2 |
| 18 | Multi-idioma y multi-moneda | Shopify Markets, Wix [I] | Bajo para pymes locales; medio para turismo | M | P3 |
| 19 | Google Business Profile (reseñas, horarios, publicaciones) | La API exige solicitud y aprobación (unos 14 días) [V] | Medio para negocios locales | M (incluye el trámite) | P2 |
| 20 | Contabilidad conectada (Nubox) | Buk–Nubox, HubSpot–Nubox [V] | Medio | M | P3 |
| 21 | Agente de atención cobrado por resultado | HubSpot USD 0,50 por conversación resuelta [V] | Medio: es modelo comercial más que función | M | P3 |
| 22 | Core Web Vitals visibles para el cliente (informe mensual) | Wix y Shopify con informes de velocidad [I] | Medio: diferenciador si Hefesto mide de verdad | C | P2 |

---

## B. Integraciones chilenas: API y prioridad

| Integración | API pública | Modelo de acceso (evidencia) | Prio |
|---|---|---|---|
| **Transbank Webpay Plus** | Sí (REST con SDK) | Código de comercio; validación y paso a producción según «Cómo empezar» [V]. Comisión según rubro y volumen; referencias de terceros entre 1,49 % y 2,95 % + IVA en crédito [V, terceros, no coinciden entre sí] | P1 |
| **Transbank Oneclick Mall** | Sí | Solo en modalidad Mall (código padre e hijos). Se inscribe la tarjeta, se obtiene `tbkUser` y se autoriza «en cualquier momento». Una tarjeta por usuario. Los límites diarios se fijan en la afiliación [V] | P1 |
| **Mercado Pago (CL)** | Sí | OAuth/credenciales. Suscripciones con `/preapproval` y `/preapproval_plan`; `status=authorized` para el cobro automático [V]. Comisiones chilenas no verificadas | P1 |
| **Flow** | Sí (REST) | apiKey con firma [I]. Suscripciones, planes, cupones y Cargo Automático [V manual]. Khipu y Etpay por Flow cobran 0,99 % + IVA + $100 [V guía Flow] | P2 |
| **Fintoc** | Sí | API key. Checkout Sessions `flow=subscription` con `pac` (cuenta bancaria CL) o tarjeta [V]. Las transferencias salientes están en preview privada [V] | P1 (PAC barato para suscripciones) |
| **Khipu** | Sí (v3) | API keys. `POST /v3/payments`; webhook por cobro con `notify_url` [V]. Pagos automáticos en v3 sin confirmar | P3 |
| **OpenFactura (Haulmer)** | Sí | API key por emisor; JSON en formato SII; ambiente dev y prod [V] | P1 (proveedor DTE A) |
| **Bsale** | Sí | Token de acceso; `api.bsale.io/v1` (algunos endpoints v2); webhooks de stock [V, terceros]. También es competidor en POS [I] | P1 (proveedor DTE B y migración desde Bsale) |
| **LibreDTE** | Sí (Servicio Plus) | API REST en el plan Plus, unos $40.000 + IVA al mes (FAQ de feb-2026) [V]. La librería core es **AGPL-3.0**: usarla embebida obliga a liberar el código [V]. No embeber; usar solo la API | P2 |
| **SII directo** | Sí | Boleta: REST (semilla, token, envío, estado, consulta; OAS 3.0). Factura: SOAP [V]. Requiere certificado digital y certificación [I] | P3 (después de tener un proveedor funcionando) |
| **WhatsApp Business (Cloud API)** | Sí | Cuenta Meta Business verificada [I]. Cobro por mensaje entregado; facturación en CLP desde 1-abr-2026 [V]. Chile: utility y auth unos USD 0,02 por mensaje, marketing USD 0,089–0,10 [V, terceros, cifras en conflicto] | P1 |
| **Shipit** | Sí | Credenciales de Shipit; packages, mass_create, couriers, cobertura y webhooks [V] | P1 (un multicourier cubre varios couriers) |
| **Envíame** | Sí (OpenAPI v2) | `id_seller` con `api-key` en el encabezado [V] | P2 (alternativa a Shipit) |
| **Chilexpress** | Hay portal de desarrolladores [I, no lo pude abrir] | Apps de terceros cotizan sin contrato; las tarifas propias requieren cuenta empresa [V, terceros] | P2 (vía multicourier) |
| **Starken / Blue Express** | No encontré portal público | Solo plugins de socios y agregadores de tracking (AfterShip) [V] | P3 (vía multicourier) |
| **Mercado Libre** | Sí | Aplicación con OAuth (authorization code con refresh). En CL hay que validar al titular antes de crear la app [V]. Nuevo modelo de publicación «User Products» [V] | P2 |
| **Falabella Seller Center** | Sí | UserID con API key por usuario; staging y producción; alta vía KAM [V] | P2 |
| **Paris (Cencosud)** | No encontré documentación pública | Conectores de terceros afirman usar una API de seller [V, débil] | P3 |
| **Google Business Profile** | Sí, con solicitud | Proyecto en GCP y formulario de acceso básico; revisión en unos 14 días; el solicitante tiene que ser dueño o administrador del perfil; demo exigible en 7 días [V] | P2 |
| **Meta/Instagram Shopping** | Catálogo sí; Shopping no | Meta **retiró** Facebook e Instagram Shopping en Chile desde el 10-ago-2023 [V, Tiendanube]. Queda el catálogo para anuncios y el enlace a la web [I] | P3 (solo catálogo de anuncios) |
| **Nubox** | Sí | Token de partner más X-Api-Key por empresa; UAT en `api.nubox.com/certificacion`; certificar antes de producción [V, terceros] | P3 |
| **Defontana** | Existe (REST según prensa), sin documentación pública | Vía canal de partner [V, débil] | P3 |
| **WordPress/WooCommerce** (origen de migraciones) | Sí | REST API de WP y claves de consumidor de WooCommerce [I, documentación conocida] | P1 (para «Rescatar») |
| **Odoo** (origen de migraciones) | Sí, con condición | La API externa solo funciona en el plan **Custom**; Standard no la incluye [V, terceros]. Clientes en Standard: exportación CSV o rastreo | P1 (para «Rescatar») |

---

## C. 10 carriles recomendados para construir primero

Orden por impacto sobre el ingreso y la confianza, con las dependencias resueltas. Todo es inferencia [I] basada en §A y §B.

1. **R1. Cobro recurrente nacional:** el núcleo cobra la suscripción de Hefesto (y la de Calify a sus socios) con Oneclick Mall y
   Fintoc PAC detrás de una interfaz `PasarelaRecurrente`, con reintentos y dunning.
2. **R2. Conector DTE intercambiable:** emitir boleta y factura desde POS, tienda y Cotizador a través de OpenFactura o Bsale (driver
   por cliente), con cola, reintento y PDF/XML guardados.
3. **R3. Rescate, fase de inventario y plan:** verificar el dominio por DNS, leer WP/Woo (REST) o rastrear la web, y entregar un
   «plan de mapeo» con lo que se migra y lo que no, antes de cobrar.
4. **R4. Rescate, fase de vista previa y corte:** sitio migrado en un subdominio de vista previa, 301 y URLs SEO incluidos,
   contraseñas de clientes cuando el origen lo permita, pago y luego cambio de DNS con rollback.
5. **R5. Exportación total y portabilidad ARCOP:** un botón que entrega ZIP con CSV y JSON de todo el negocio, programable, enlazado
   al panel ARCOP para las solicitudes de portabilidad de los titulares.
6. **R6. Página de confianza:** página de estado pública (uptime por servicio e historial de incidentes), SLA escrito, auditoría
   visible al cliente dueño, passkeys y 2FA obligatoria para el personal.
7. **R7. WhatsApp transaccional:** plantillas *utility* (pedido, cita de Calify, recordatorio, cobro) por Cloud API con opt-in
   registrado. El marketing queda fuera al principio por costo y consentimiento.
8. **R8. Asistente del negocio con RAG:** preguntas en lenguaje natural sobre ventas, stock y socios. Datos pseudonimizados antes del
   LLM, permisos por rol, respuesta citando el registro y «no lo encuentro» cuando no hay dato. Proactivo: 3 sugerencias al
   entrar.
9. **R9. Multicourier:** cotizar, emitir la etiqueta y hacer tracking vía Shipit (o Envíame) en la tienda y el POS, con webhook de
   estado hacia el cliente final (puede usar R7).
10. **R10. Informe mensual de calidad:** Core Web Vitals de campo, WCAG 2.2 AA, respaldos verificados y CVE parchados, enviados al
    cliente. Convierte en evidencia lo que Hefesto ya hace por dentro.

Siguen después: Mercado Libre y Falabella (P2), Google Business Profile (empezar el trámite de acceso ya, porque tarda unos 14 días),
constructor desde URL o prompt (sale de R3) y ambientes de vista previa en Studio.

---

## D. Modelo comercial: cómo cobran los referentes y qué le conviene a Hefesto

| Referente | Modelo (evidencia) |
|---|---|
| Shopify | Plan fijo desde USD 5; **comisión 2 % / 1 % / 0,6 % / 0,2 % si se usa una pasarela de terceros**; POS Pro USD 89 por ubicación al mes [V] |
| Odoo | Una app gratis; Standard unos USD 24,9–31 por usuario al mes; Custom (Studio y API externa) USD 37–76 por usuario, según la fuente [V, en conflicto] |
| Zoho One | USD 37 por empleado al mes (todos los empleados) o USD 90 por usuario (flexible); más de 40–50 apps [V] |
| HubSpot | Por asiento y plan; créditos de IA (Starter 500 / Pro 5.000 / Ent 10.000 al mes); agentes **cobrados por resultado** (USD 0,50 por resolución, USD 1 por lead) [V] |
| Laravel Cloud | Starter USD 0, Growth USD 20 y Business USD 200 más uso por segundo; hibernación [V] |
| Lovable / Bolt / v0 | Freemium con créditos o tokens; unos USD 20–25 al mes de entrada [V, terceros] |
| Cart2Cart / LitExtension | Pago único por volumen de entidades después de una demo gratis; los extras SEO se cobran aparte [V] |

**Recomendación para Hefesto [I]:**
- **Prueba gratis de 14 días sin tarjeta para la plataforma, sin freemium permanente.** El freemium atrae costo de soporte que una
  empresa chica no puede absorber.
- **Precio por negocio y por ubicación (POS), sin cobro por usuario hasta un tope razonable** (por ejemplo, 5). La pyme chilena
  castiga el precio por asiento; Zoho «por empleado» y Odoo «por usuario» son justamente su punto débil frente a Bsale o Jumpseller.
- **Sin comisión por venta sobre la pasarela que elija el cliente.** Es un diferenciador explícito frente a Shopify, que cobra hasta
  2 % con pasarela de terceros.
- **«Rescatar mi sitio» como pago único por tramo de volumen, descontado del primer año de suscripción.** Así la migración funciona
  como adquisición y no como un ingreso aparte. Incluir 301, SEO y contraseñas, que la competencia cobra como extras.
- **IA con cupo incluido en el plan y excedente por resultado** (por ejemplo, por conversación resuelta), siguiendo a HubSpot.
- **Precios en CLP con IVA explícito**, y facturar la propia suscripción con DTE (R2).

---

## E. Diferenciadores de confianza: qué es realista

| Elemento | Realista para Hefesto hoy | Nota |
|---|---|---|
| Página de estado y SLA | Sí (C) | 99,5 % mensual con crédito es honesto en un VPS propio [I] |
| SOC 2 Type II | No todavía | USD 25 k+ el primer año y 6–15 meses [V]. Reevaluar cuando un cliente corporativo lo exija |
| ISO 27001 | Alinear sin certificar | La investigación no encontró costos; dato pendiente |
| Portabilidad y exportación total | Sí (C) | La portabilidad es un derecho bajo la Ley 21.719 [I] |
| Passkeys y 2FA | Sí (C) | Ya existe MFA en los proyectos municipales; portarlo está permitido por la excepción del scaffold [I] |
| Auditoría visible | Sí (C–M) | Trazabilidad exigida por el enfoque de la Ley 21.719 [I] |
| Multi-idioma y multi-moneda | P3 | Bajo retorno para la pyme local |
| Accesibilidad y CWV | Ya es fortaleza | Hay que *mostrarla* (R10) |
| IA con RAG | Sí, con salvaguardas | Pseudonimizar antes del proveedor externo, indicar la base de licitud, no mezclar inquilinos en el índice [I] |

**Riesgos que conviene señalar**
- **Multi-inquilino en RAG.** Un índice vectorial compartido sin filtro duro por inquilino permite que un negocio vea los datos de
  otro (IDOR). El filtro tiene que aplicarse en la consulta, no en el prompt [I].
- **Migración por rastreo.** Hay que verificar la propiedad del dominio (DNS TXT) **antes** de rastrear, y el servidor no puede
  aceptar URL arbitrarias del cliente para conectarse a hosts internos (SSRF). La lista de hosts tiene que derivarse del dominio
  verificado [I].
- **Credenciales de origen (WP, Woo, Odoo).** Deben ser de un solo uso, cifradas y borradas al terminar la migración [I].
- **LibreDTE AGPL.** No embeber la librería en código cerrado [V].
- **WhatsApp marketing.** Requiere opt-in demostrable [I].

---

## F. Fuentes

Pagos
- Transbank Oneclick: https://www.transbankdevelopers.cl/documentacion/oneclick
- Transbank API 1.2 (endpoint de inscripciones): https://www.transbankdevelopers.cl/public/files/Upgrade_API_1.2_V2.pdf
- Webpay Plus en Shopify (dic-2025): https://g5noticias.cl/2025/12/15/transbank-lanza-integracion-de-webpay-plus-para-comercios-de-shopify-en-chile/
- Comisiones (terceros): https://simplo.cl/medios-de-pago-empresa-chile/ · https://www.guiadesoftware.com/blog/mejor-pasarela-pago-chile · https://tasas.cl/boton-de-pago
- Fintoc pagos recurrentes: https://docs.fintoc.com/docs/accept-recurring-payments · transferencias: https://docs.fintoc.com/docs/transfers/transfers-overview
- Mercado Pago suscripciones: https://www.mercadopago.cl/developers/es/docs/subscriptions/overview · https://www.mercadopago.cl/developers/es/reference/online-payments/subscriptions/overview
- Flow suscripciones: https://web.flow.cl/manual-suscripciones-flowpagos.pdf · Khipu en Flow: https://web.flow.cl/en-cl/preguntas-frecuentes/khipu/
- Khipu API v3: https://docs.khipu.com/portal/en/payment-api · https://docs.khipu.com/en/apis/v3/instant-payments/openapi.md

DTE / SII
- OpenFactura API: https://docsapi-openfactura.haulmer.com/view/metadata/RztfvrGa
- Bsale (vía plugins): https://es-co.wordpress.org/plugins/australcode-dte-stock-sync-bsale/ · https://jumpseller.cl/apps/bsale/
- LibreDTE precios y licencia: https://www.libredte.cl/faq/activacion-precios-y-terminos.pdf?full=1 · https://www.mintlify.com/LibreDTE/libredte-lib-core/resources/faq
- SII boleta REST: https://www.sii.cl/factura_electronica/factura_mercado/Instructivo_Emision_Boleta_Elect.pdf

Mensajería, logística y marketplaces
- WhatsApp pricing (Meta): https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing · terceros: https://help.sleekflow.io/en_US/pricing · https://docs.sent.dm/docs/guides/whatsapp-pricing
- Shipit: https://developers.shipit.cl/v1.0/reference/crear-un-envío · Envíame: https://docs.enviame.io/docs/en/v2
- Chilexpress (terceros): https://www.tiendanube.com/cl/tienda-aplicaciones-nube/cotizador-chilexpress · https://apps.shopify.com/chilexpress
- Blue Express tracking (agregador): https://www.aftership.com/carriers/bluex/api · Starken: https://apps.shopify.com/starken-envios-a-todo-chile
- Mercado Libre auth: https://developers.mercadolibre.cl/en_us/authentication-and-authorization · publicar: https://developers.mercadolibre.com.ar/publica-productos
- Falabella Seller Center: https://developers.falabella.com/v600/reference
- Paris (débil): https://nocnocstore.com/marketplace/paris
- Google Business Profile: https://developers.google.com/my-business/content/prereqs · https://developers.google.com/my-business/content/policies
- Instagram Shopping retirado en CL: https://ayuda.tiendanube.com/es_CO/como-activar-facebook-e-instagram-shopping
- Nubox (terceros): https://docs.rocketbot.com/2026/05/07/saturn-studio-credencial-nubox/?print=pdf · https://www.buk.cl/productos/finanzas/integraciones/nubox
- Defontana: https://intercom.help/defontanaerp/es/articles/8395409-configuracion-y-uso-plugin-ecommerce · https://www.apideck.com/accounting-software/defontana

Referentes globales
- Wix Site Import (beta cerrada): https://dev.wix.com/docs/api-reference/account-level/sites/skills/site-import
- Wix crear desde URL: https://support.wix.com/en/article/wix-harmony-editor-creating-a-site-from-a-url · https://support.wix.com/en/article/wix-vibe-creating-a-site-from-a-design-or-url
- Cart2Cart: https://apps.shopify.com/cart2cart-shopify-migration-module · https://wordpress.org/plugins/cart2cart-universal-store-migration-app/
- LitExtension: https://litextension.com/pricing.html · https://litextension.com/migration-services/seo-urls-migrations.html
- Apps de migración en Shopify: https://apps.shopify.com/migrationpro-shopify-migration-app · https://apps.shopify.com/ps2-migration
- Shopify Sidekick y Winter '26: https://www.shopify.com/news/winter-26-edition-merchant · https://www.shopify.com/ai · https://www.modernretail.co/technology/marketplace-briefing-shopify-leans-deeper-into-ai-with-beefed-up-merchant-assistant-and-new-store-simulation-tools/
- Shopify pricing: https://www.shopify.com/pricing · https://www.nerdwallet.com/article/small-business/shopify-pricing · https://www.stylefactoryproductions.com/blog/shopify-pos-pricing
- Shopify exportación (terceros): https://www.putler.com/?p=131894
- Odoo pricing: https://odoo.com/pricing · https://www.erpresearch.com/pricing/odoo · https://toolradar.com/tools/odoo/pricing.md
- Zoho One: https://www.capterra.com/p/166175/Zoho-One/pricing/ · https://www.cloudwards.net/zoho-one-pricing/
- HubSpot por resultado: https://www.hubspot.com/company-news/hubspots-customer-agent-and-prospecting-agent-now-you-pay-when-the-task-is-complete · créditos: https://knowledge.hubspot.com/account-management/understand-hubspot-credits-and-billing · topes: https://www.cmswire.com/digital-experience/hubspot-rolls-out-ai-spend-caps-flexible-billing/
- Laravel Cloud: https://cloud.laravel.com/docs/pricing · https://laravel.com/cloud/pricing
- Vercel: https://vercel.com/docs/instant-rollback · https://vercel.com/docs/skew-protection?from=graph · https://vercel.com/docs/rolling-releases
- Constructores con IA (terceros): https://www.techradar.com/pro/website-building/wix-ai-vs-squarespace-blueprint · https://builtin.com/articles/ai-site-builders
- Lovable / Bolt / v0 (terceros): https://www.superblocks.com/blog/lovable-dev-pricing · https://uibakery.io/blog/vercel-v0-pricing-explained-what-you-get-and-how-it-compares

Confianza y legal
- SOC 2 costos: https://drata.com/blog/soc-2-audit-cost · https://www.scrut.io/soc-2/cost-of-soc-2-audit · https://soc2auditors.org/insights/soc-2-audit-cost-for-startups/
- Ley 21.719, postergación: https://www.garrigues.com/es_ES/noticia/senado-chileno-aprueba-proyecto-ley-busca-postergar-15-octubre-2027-entrada-vigencia-nueva · https://www.thenextsecurity.cl/insights/congreso-despacha-postergacion-ley-21719-octubre-2027/ · https://tusdatosprotegidos.cl/blog/postergacion-ley-21719-octubre-2027
- Ley 21.719, preparación de empresas: https://iapp.org/news/a/d-a-de-la-pdp-en-chile-estamos-preparados-para-la-entrada-en-vigor-de-la-normativa · https://www.diarioconstitucional.cl/2026/06/12/la-ley-21-719-entra-en-vigor-el-1-de-diciembre-y-expone-vacios-en-regulacion-de-pequenas-empresas/

## Pendientes no verificados
- Tarifas oficiales vigentes de Transbank, Mercado Pago CL y Flow. Solo se encontraron cifras de terceros que no coinciden.
- Portales de desarrolladores de Chilexpress, Starken y Blue Express: no encontré ninguno público.
- Documentación oficial de Bsale (docs.bsale.dev no se abrió) y precios de Bsale.
- Si el Diario Oficial ya publicó la postergación de la Ley 21.719.
- Costo de certificar ISO 27001 en Chile.
- La tabla oficial de Meta con las tarifas de WhatsApp para Chile.
