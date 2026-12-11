# sitios-astro-scaffold
## Objetivo
Crear astro-sitios/ (segundo sitio Astro de next-ia para Next-IA Sitios) con tokens, primitivas Hefesto UI,
layout, cabecera y pie copiados de astro-front en el commit base, y config/sitios.php en filament-admin.
## Archivos acotados
- astro-sitios/** (nuevo)
- filament-admin/config/sitios.php, filament-admin/.env.example (solo agregar al final)
- filament-admin/tests/Feature/Sitios/ConfiguracionTest.php
## Invariantes
- Nada bajo astro-front/ cambia. Copias de assets y componentes con git show del SHA base.
- Paleta naranja/cian de Next-IA sin colores nuevos; «Hefesto» solo en el pie.
- Sin secretos ni números de contacto en código; .env.example con variables vacías.
- Sin terceros en la red del sitio (lista blanca del test politicaRed).
## No tocar
- astro-front/, routes/, migraciones, phpunit.xml, vitest.config de astro-front.
## Estado y siguiente paso
Sellado; construir tareas 1 a 4 en orden y la verificación final. Sin remoto: verificación local.
