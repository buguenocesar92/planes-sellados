## [Sin publicar]

Se publicará como **0.23.2** (corrección). Solo cambia el tema del panel: **los sistemas con `MuniPanel` deben
volver a publicar `muni-ui-filament.css`** (`php artisan vendor:publish --tag=muni-ui-filament --force`); subir
el `composer.json` no aplica nada por sí solo. No toca PHP, Blade ni dependencias.

### Corregido

- **El botón de color del panel no mostraba el foco del teclado** (WCAG 2.2 AA 2.4.7). Reportado en el
  `/admin/login` de un sistema: con Tab, «Entrar» no cambiaba un píxel. La sombra decorativa que el tema le pone
  al botón primario iba sin capa CSS y reemplazaba el anillo de foco de Filament, que también es una
  `box-shadow` (en `@layer components`). Pasaba desde 0.19 como mínimo; no es una regresión.
- El anillo de Filament de los demás botones de color (danger, success, warning, info) sí se dibujaba, pero a
  1,37–2,22:1 sobre el papel del panel, bajo el 3:1 de WCAG 1.4.11. Ahora todo `.fi-btn.fi-color` (y el
  `.fi-btn-color-primary` heredado) recibe un contorno propio de 3 px con `--muni-focus`, separado 2 px, sin capa
  y con `!important`: 6,35:1 o más en claro (petróleo) y 8,18:1 o más en oscuro (celeste). Los alternadores
  (`label.fi-btn` y `[aria-pressed]`) quedan como estaban. Candado: `FocoDelBotonDelPanelTest` (CSS, y banco
  por píxel en Chromium, Firefox y WebKit, en claro y en oscuro, sobre el componente de Filament con el tema).

### Qué hacer al subir

- `composer update muni-graneros/laravel-muni-ui` y `php artisan vendor:publish --tag=muni-ui-filament --force`.
  Comprobar con `diff public/vendor/muni-ui/filament.css vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css`
  (sin salida = al día). Reiniciar Octane si el sistema lo usa.

