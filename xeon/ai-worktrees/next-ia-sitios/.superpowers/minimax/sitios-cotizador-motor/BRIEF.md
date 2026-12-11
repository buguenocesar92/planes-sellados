# sitios-cotizador-motor
## Objetivo
Parte 1 de 4 de sitios-cotizador: motor de precios determinista (sin LLM, sin red, sin base de datos) sobre el
catálogo, tablas sitios_cotizaciones y sitios_cotizacion_eventos, modelos con montos y constancia congelados,
código NS-AAMM-XXXXXX y token de 256 bits guardado solo como SHA-256.
## Archivos acotados
- filament-admin/app/Sitios/Cotizador/{Montos,EntradaInvalida,PreciosEnRevision,ResultadoCotizacion,Cotizador,CodigoDeCotizacion,TokenDeAcceso}.php
- filament-admin/app/Sitios/Catalogo/Catalogo.php (solo agregar validezDias y terminosVersion)
- filament-admin/app/Models/SitiosCotizacion{,Evento}.php
- filament-admin/database/migrations/2026_12_11_00010{1,2}_*
- filament-admin/tests/Feature/Sitios/{CotizadorTest,CotizacionModeloTest}.php
## Invariantes
- El precio sale del catálogo; el cliente nunca fija montos; 409 sin precios aprobados (JSON y config).
- 422 ante toda entrada inválida, nunca se ignora; opciones y líneas en el orden del catálogo.
- Ticket: 129960 = 109210 + 20750; MVP mitad: anticipo 245000.
- Eventos de solo inserción; montos y constancia congelados tras aceptar.
- Funciones de test con nombres únicos y namespace por archivo.
## No tocar
- astro-front/, astro-sitios/, rutas, controladores, phpunit.xml.
## Estado y siguiente paso
Depende de sitios-astro-scaffold y sitios-catalogo-y-paginas. Re-sellar con esa base antes de construir.
Siguiente: sitios-cotizador-emitir.
