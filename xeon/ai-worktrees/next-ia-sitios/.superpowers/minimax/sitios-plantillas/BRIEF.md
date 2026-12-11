# sitios-plantillas
## Objetivo
Galería estática de las 48 plantillas reales en astro-sitios: /plantillas/, una página por plataforma
(WordPress, WooCommerce, Reservas, Moodle, Odoo) y una ficha por plantilla, con miniaturas WebP reales.
## Archivos acotados
- astro-sitios/src/data/plantillas.json, astro-sitios/public/plantillas/*
- astro-sitios/src/lib/{plantillas,rutas}.ts, src/components/TarjetaPlantilla.astro
- astro-sitios/src/pages/plantillas/**, astro-sitios/tests/{plantillas,galeria}.test.ts
## Invariantes
- Datos e imágenes copiados de docs/superpowers/specs/assets-sitios (no regenerar ni inventar).
- Filtros como enlaces, sin JS; conteos 16/14/12/6/14; «Vista previa» en las draft.
- img con width/height; avisos de terceros conservados; sitemap y canónica en cada página.
## No tocar
- astro-front/, filament-admin/.
## Estado y siguiente paso
Depende de sitios-astro-scaffold y sitios-catalogo-y-paginas. Re-sellar antes de construir.
