# POS del núcleo: requisitos de UI acumulados para POS-8 (backoffice Inertia) y POS-9 (terminal)

Se planifican cuando terminal y backoffice pasen la parada de diseño con César. Fuente: mensajes del coordinador dev-8a (1-dic).

1. Línea original de Hefesto (orden de César): kit `hefesto-laravel-ui`, hefesto-studio.cl, artifact hefesto.css,
   captura `~/Dev/screencapture-hefesto-studio-cl-2026-12-01-19_58_51.png`. Fondo casi negro, coral en el primario,
   etiquetas en mono, tarjetas oscuras de borde fino. Solo `var(--hf-*)`, ningún color literal.
2. Animaciones del kit con `prefers-reduced-motion`, sin regresión de INP ni CLS. Filament tras VPN: solo marca y tokens.
3. Tema (aviso de dev-2c, anfitrión del kit): el paquete no lee la cookie del tema; lo hace el anfitrión. Cuando salga
   `kit-linea-original`, el POS acepta `light`, `dark` y `system` y escribe `data-hf-theme` en `<html>` desde el
   servidor (sin parpadeo); sin valor o valor desconocido → oscuro. Test: valor fuera de la lista se ignora (no se
   refleja en el HTML: evita inyección de atributo).
4. Bloqueo corto por PIN de mostrador compartido (R-PIN, spec 177d8be5): cajero activo siempre visible.
5. Backoffice de la pyme en Inertia (no Filament), con página `Pos/Fiado`; parada con César antes de construir.
