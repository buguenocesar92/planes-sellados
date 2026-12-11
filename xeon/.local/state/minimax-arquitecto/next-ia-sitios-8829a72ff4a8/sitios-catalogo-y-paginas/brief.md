# sitios-catalogo-y-paginas
## Objetivo
Catálogo único (filament-admin/resources/catalog/sitios.json + clase Catalogo validada) copiado al sitio, y
las páginas de astro-sitios: inicio, 11 servicios, /estudio/, /precios/, legales, 404, con canonical,
sitemap, robots, llms.txt, JSON-LD y el puente contextual hacia Next-IA.
## Archivos acotados
- filament-admin/resources/catalog/sitios.json, app/Sitios/Catalogo/*, AppServiceProvider (1 línea)
- filament-admin/tests/Feature/Sitios/CatalogoTest.php
- astro-sitios/{scripts,src/data,src/lib,src/pages,src/components,tests}
## Invariantes
- El copy y los precios salen solo del catálogo; nada inventado; legales con [PENDIENTE CÉSAR].
- Orden fijo de secciones de servicio; IVA incluido visible; canónica propia con / final en cada página.
- /estudio/ y /precios/ son destinos exactos de las 301 de hefesto-studio.cl; el stack de IA no entra.
- Paleta y primitivas de Hefesto UI sin colores nuevos.
## No tocar
- astro-front/, routes/, migraciones, tablas o modelos de Next-IA.
## Estado y siguiente paso
Depende de sitios-astro-scaffold. Re-sellar antes de construir. Tareas 1 a 5 y final, verificación local.
