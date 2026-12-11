# sitios-cotizador
## Objetivo
Motor de precios determinista (sin LLM) sobre el catálogo, POST /api/sitios/cotizaciones con Turnstile,
origen y throttle, código NS-AAMM-XXXXXX, token de 256 bits guardado solo como hash, GET con
X-Cotizacion-Token (404 uniforme), aceptación con constancia de términos y exclusión del retracto,
demo sin precio (1 por correo cada 30 días), purga a 90 días de no aceptadas e islas /cotizar/ y /cotizacion/.
## Archivos acotados
- filament-admin/app/Sitios/Cotizador, app/Sitios/Catalogo/Catalogo.php (2 lectores), app/Models/SitiosCotizacion*.php
- filament-admin/app/Http/{Controllers/Api/Sitios/CotizacionController.php,Requests/Sitios/*Cotizacion*}
- filament-admin/app/{Jobs/Sitios/{AvisarCotizacion,EnviarCotizacionPorCorreo}.php,Mail/Sitios,Console/Commands/Sitios/PurgarCotizaciones.php}
- filament-admin/database/migrations/2026_12_11_00010{1,2}_*, resources/views/mail/sitios/
- filament-admin/routes/{api,console}.php y AppServiceProvider (solo agregar), config/sitios.php (sitio_url)
- Huellas.php (solo el método agente), tests/Feature/Sitios/*Cotiza*
- astro-sitios/src/{lib/cotizacion.ts,components/{Cotizador,VerCotizacion,WidgetTurnstile}.tsx,pages/cotizar.astro,pages/cotizacion.astro}
- astro-sitios/tests/cotizacion.{test,dist}.ts, [servicio].astro y paginas.dist.ts (solo el CTA de la demo)
## Invariantes
- El precio sale del catálogo y del servidor; el cuerpo del cliente nunca fija montos.
- 409 sin precios aprobados (JSON y config); 422 ante toda entrada inválida, nunca se ignora.
- Ticket: 129960 = 109210 + 20750; MVP mitad: anticipo 245000.
- Token solo en el fragmento y en la cabecera; en la base solo su SHA-256; correo cifrado en la cola.
- Eventos de solo inserción; montos congelados tras aceptar; sin PII en Telegram ni logs.
- IP con IpCliente, Huellas por instancia, limitadores con claves distintas.
- Texto legal del retracto = [PENDIENTE CÉSAR]; funciones de test con nombres únicos.
## No tocar
- astro-front/, tablas y rutas de Next-IA, phpunit.xml, AvisarNuevoLead.
## Estado y siguiente paso
Depende de sitios-astro-scaffold, sitios-catalogo-y-paginas y sitios-contacto-seguro. Re-sellar con esa base
antes de construir.
