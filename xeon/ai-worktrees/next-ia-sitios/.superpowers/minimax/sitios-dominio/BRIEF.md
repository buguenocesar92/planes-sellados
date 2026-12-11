# sitios-dominio
## Objetivo
Consulta de disponibilidad de dominio: .cl por whois de NIC Chile (whois.nic.cl:43, RDAP .cl no existe hoy),
.com/.net/.org por Namecheap namecheap.domains.check (XML con LIBXML_NONET, sin entidades), endpoint
POST /api/sitios/dominios/consulta con Turnstile, origen, throttle y caché, e isla de 5 estados en
#consulta-dominio de /dominio/.
## Archivos acotados
- filament-admin/app/Sitios/Dominios/* (NombreDeDominio, EstadoDeDominio, ConsultorDeDominio, ConexionWhois,
  SocketWhois, WhoisNicCl, NamecheapCheck, ConsultaDeDominio, DominioInvalido)
- filament-admin/app/Http/{Requests/Sitios/ConsultaDominioRequest.php,Controllers/Api/Sitios/DominioController.php}
- filament-admin/app/Providers/AppServiceProvider.php, routes/api.php, docs/CONTRATO-SITIOS.md (solo agregar)
- filament-admin/tests/Feature/Sitios/{NombreDeDominio,WhoisNicCl,NamecheapCheck,ConsultaDominio}Test.php
- astro-sitios/src/lib/dominio.ts, src/components/ConsultaDominio.tsx, src/pages/[servicio].astro (solo el hueco)
- astro-sitios/tests/dominio.{test,dist}.ts
## Invariantes
- El cliente nunca manda host ni URL; hosts fijos; nombre con la regex de la spec, sin "--" en 3-4.
- Nunca «disponible» ante error: todo fallo = desconocido (caché 60 s; el resto 600 s).
- La respuesta whois trae datos del titular: no se guarda, no se loguea, no se devuelve.
- La ApiKey de Namecheap nunca en logs (ni el mensaje de la excepción, que trae la URL).
- Límites 10/min y 60/h por IP con claves distintas; global 500/h tras Turnstile; nada en base de datos.
## No tocar
- astro-front/, rutas y tablas de Next-IA, config/sitios.php (no hay variables nuevas), la CSP.
## Estado y siguiente paso
Depende de sitios-cotizador (WidgetTurnstile, interpretarRespuesta) y de los planes previos. Re-sellar con esa base.
