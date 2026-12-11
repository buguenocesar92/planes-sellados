# sitios-cotizador-aceptar
## Objetivo
Parte 3 de 4 de sitios-cotizador: GET /api/sitios/cotizaciones/{codigo} y POST …/aceptar con X-Cotizacion-Token
(404 uniforme), presentación sin PII, aceptación con constancia (huellas, snapshot, versión de términos, exclusión
del retracto), todo tras la compuerta config('sitios.aceptacion_en_linea') APAGADA en el archivo versionado.
## Archivos acotados
- filament-admin/app/Sitios/Cotizador/Snapshot.php, app/Sitios/Contacto/Huellas.php (solo el método agente)
- filament-admin/app/Http/{Controllers/Api/Sitios/CotizacionController.php,Requests/Sitios/AceptarCotizacionRequest.php}
- filament-admin/config/sitios.php (solo aceptacion_en_linea), docs/CONTRATO-SITIOS.md
- filament-admin/tests/Feature/Sitios/AccesoACotizacionTest.php
## Invariantes
- Mismo 404 para token ausente, malo, código inexistente o mal formado; la comparación del token corre siempre.
- Token solo en la cabecera; la presentación nunca trae nombre, correo, teléfono, negocio ni hashes.
- Compuerta apagada: 409 sin Turnstile, sin huellas, sin eventos y sin tocar la fila.
- Montos y constancia congelados tras aceptar; sin PII en Telegram.
- Texto legal del retracto = [PENDIENTE CÉSAR]; no se redacta.
## No tocar
- astro-front/, astro-sitios/, phpunit.xml, AvisarNuevoLead.
## Estado y siguiente paso
Depende de sitios-cotizador-emitir. Re-sellar con esa base. Siguiente: sitios-cotizador-islas.
