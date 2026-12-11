- **El ítem de la barra lateral con foco de teclado no se leía en claro** (WCAG 1.4.3 y 1.4.11). Reportado en
  inventario-graneros: con `:focus-visible`, el rótulo quedaba a 1,21:1 (`#cfe3e1` sobre `#f4f4f5`) y el icono a
  2,50:1. Filament pinta el ítem enfocado igual que el del puntero (`focus-visible:bg-gray-100`), y el tema solo
  anulaba ese fondo claro en `:hover` y en el ítem activo. Ahora el foco toma lo mismo que el hover (fondo blanco
  al 6 % sobre la barra oscura, rótulo blanco, icono lima), en escritorio y en la barra móvil. En oscuro no
  fallaba. Candado: `ItemEnfocadoDeLaBarraLateralTest` (CSS, y banco por píxel en Chromium, Firefox y WebKit, en
  claro y en oscuro, a 1440 y a 390 px).
