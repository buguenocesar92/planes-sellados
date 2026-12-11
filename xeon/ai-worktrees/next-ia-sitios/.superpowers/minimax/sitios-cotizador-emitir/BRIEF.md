# sitios-cotizador-emitir
## Objetivo
Parte 2 de 4 de sitios-cotizador: POST /api/sitios/cotizaciones con Turnstile, origen, límites por IP, global y
por correo; código y token en el fragmento (201); demo SIEMPRE 202 {"data":{"recibido":true}} con el enlace solo
por correo (1 por correo cada 30 días); correo cifrado en la cola; aviso a Telegram sin PII; stubs 404 de show y
aceptar; purga a 90 días de las no aceptadas.
## Archivos acotados
- filament-admin/app/Http/{Controllers/Api/Sitios/CotizacionController.php,Requests/Sitios/CotizacionRequest.php}
- filament-admin/app/{Jobs/Sitios/{AvisarCotizacion,EnviarCotizacionPorCorreo}.php,Mail/Sitios,Console/Commands/Sitios/PurgarCotizaciones.php}
- filament-admin/resources/{catalog/plantillas.json,views/mail/sitios/}
- filament-admin/routes/{api,console}.php y AppServiceProvider (solo agregar), config/sitios.php (sitio_url)
- filament-admin/tests/Feature/Sitios/{CrearCotizacionTest,PurgaCotizacionesTest}.php, docs/CONTRATO-SITIOS.md
## Invariantes
- El precio sale del motor; el cuerpo del cliente nunca fija montos; 409 sin precios aprobados; 422 nunca se ignora.
- Token solo en el fragmento (y en la demo solo en el correo); en la base solo su SHA-256; correo cifrado en cola.
- Segundo argumento de AvisarCotizacion = nombre del servicio, nunca el nombre de la persona.
- IP con IpCliente, Huellas por instancia, limitadores con claves distintas; global después de Turnstile.
## No tocar
- astro-front/, astro-sitios/, tablas y rutas de Next-IA, phpunit.xml, AvisarNuevoLead.
## Estado y siguiente paso
Depende de sitios-contacto-seguro y sitios-cotizador-motor. Re-sellar con esa base. Siguiente: sitios-cotizador-aceptar.
