# sitios-contacto-seguro
## Objetivo
Turnstile con fallo cerrado, POST /api/sitios/contacto (contacto|demo|estudio) con leads cifrados,
aviso a César por Telegram en cola sin datos personales, purga a 12 meses, formularios, WhatsApp/Telegram
por variables de build, asistente de FAQ determinista y CSP del sitio.
## Archivos acotados
- filament-admin/app/{Antibots,Sitios/Contacto,Http/Middleware/OrigenSitios.php,Http/Requests/Sitios,Http/Controllers/Api/Sitios,Jobs/Sitios,Console/Commands/Sitios,Models/SitiosLead.php}
- filament-admin/database/migrations/2026_12_11_000001_create_sitios_leads_table.php
- filament-admin/routes/{api,console}.php (solo agregar al final), AppServiceProvider
- astro-sitios/src/{lib,components}, astro-sitios/public/_headers, tests
## Invariantes
- Turnstile verificado en servidor, host fijo, fallo cerrado; Origin en lista; throttle por ip_hash.
- Respuesta 202 uniforme; datos personales cifrados; nada de PII en Telegram ni en logs.
- Número o usuario faltante = botón oculto, nunca en el código. Asistente sin LLM ni red.
## No tocar
- astro-front/, rutas y tablas de Next-IA (waitlist), phpunit.xml.
## Estado y siguiente paso
Depende de sitios-astro-scaffold y sitios-catalogo-y-paginas. Re-sellar antes de construir.
