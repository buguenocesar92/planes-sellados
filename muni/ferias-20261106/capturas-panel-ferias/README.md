# Capturas del panel de ferias (para aprobación, sin publicar)

Entorno temporal (rama feature/claude-ferias-panel-20261108): datos ficticios, formulario externo simulado con un HTML local.
Ferias: «8 de Diciembre 2026» (publicada, banner de prueba), «Formulario temporal» (publicada, sin banner), «Feria de Primavera» (sin publicar).

- 01-panel-listado-ferias.png: listado, origen/en la API, subtítulo «apagada», botones Encender / Actualizar / Nuevo.
- 01b-panel-confirmar-encender.png: confirmación al encender.
- 01c-panel-listado-ferias-encendida.png: tras encender (aviso, botón «Apagar la página de ferias»).
- 02-panel-edicion-feria-api.png: edición (slug, datos de la API, banner, «Publicar en el sitio»).
- 03a/03b/03c: página APAGADA: /ferias da 404, portada sin enlace Ferias (escritorio y móvil).
- 04a-ferias-listado-{escritorio,movil}.png: tarjetas.
- 04b-feria-8-de-diciembre-{escritorio,movil}.png: banner, título, formulario incrustado.
- 04c-feria-formulario-temporal-sin-banner-{escritorio,movil}.png.
- 04d-portada-con-enlace-ferias-{escritorio,movil}.png.
- La feria sin publicar da 404 en su URL (comprobado).

## Observaciones
- Subtítulo del panel: «Última lectura de la API: nunca» (no se probó «Actualizar desde la API»: no hay API en este entorno).
- Título de página del panel: «Formularios De Ferias» (mayúscula en «De»), no «Ferias» como el menú.
- Tarjeta sin banner en móvil: bloque verde vacío del mismo alto que un banner; el título queda tapado por el botón flotante de accesibilidad en la captura de página completa (botones fijos: efecto de la captura).
- Alto del iframe fijo (1100/1400 px): mucho espacio en blanco bajo un formulario corto (el simulado).
- Faltan en el entorno la foto del alcalde y el icono de «Concejo» (404 de recursos): no es del cambio.
- El aviso «¿Prefiere una versión más simple?» se cerró antes de capturar.
