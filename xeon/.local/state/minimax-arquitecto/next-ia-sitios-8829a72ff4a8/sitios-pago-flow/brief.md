# sitios-pago-flow
## Objetivo
Cobrar con Flow una cotización aceptada: adaptador `FlowPasarela` (HMAC-SHA256 de parámetros ordenados, hosts
fijos sandbox/producción), POST …/pagar que cobra exactamente `charge_now`, confirmación por webhook que
siempre re-consulta `payment/getStatus` (status 2 + commerceOrder + monto + CLP), idempotencia, retorno 303 a
/cotizacion/?retorno=flow y botón de pago en la isla (location.assign a la URL de Flow validada; la CSP no cambia).
Zona sensible: billing y datos personales (el correo va a Flow).
## Archivos acotados
- filament-admin/app/Sitios/Pagos/*, app/Sitios/Cotizador/LocalizadorDeCotizacion.php
- filament-admin/app/Models/SitiosPago.php (+ relación `pagos()` en SitiosCotizacion)
- filament-admin/app/Http/Controllers/Api/Sitios/{PagoController,CotizacionController}.php
- filament-admin/app/Jobs/Sitios/{VerificarPagoFlow,EnviarConfirmacionDePago,AvisarCotizacion}.php, app/Mail/Sitios/PagoRecibido.php
- filament-admin/database/migrations/2026_12_11_000201_*, resources/views/mail/sitios/pago.blade.php
- filament-admin/routes/api.php, AppServiceProvider, config/sitios.php, .env.example (solo agregar)
- filament-admin/tests/Feature/Sitios/{FlowPasarela,IniciarPago,ConfirmacionFlow,Configuracion}Test.php
- astro-sitios/src/lib/{pago,politicaRed}.ts, src/components/VerCotizacion.tsx, tests/pago.test.ts
## Invariantes
- El cuerpo del webhook nunca decide nada: solo el token, y siempre se re-consulta getStatus firmado.
- Monto entero exacto en CLP; el token debe ser el del intento (hash), orden conocida; repetidas = sin efecto.
- Hosts de Flow fijos por configuración; nada de URL armada con datos del pedido; 303 a destino fijo.
- pagar: pasos 2-5 bajo lockForUpdate; el webhook solo encola si hay intento creado, rechazado o anulado con ese hash; solo pagado corta; reintento si Flow cae.
- Nunca apiKey, secretKey, s, token, email ni URL en logs. Webhook siempre 200 "OK" (sin oráculo).
- Vector de firma: 35fba016…456a sobre amount5000apiKeyXXXX-XXXX-XXXXcommerceOrderNS-2612-7KQ4PZ-1currencyCLP.
## No tocar
- astro-front/, tablas y rutas de Next-IA, phpunit.xml, astro-sitios/scripts/csp.mjs.
## Estado y siguiente paso
Depende de sitios-cotizador construido. Re-sellar con esa base antes de construir.
