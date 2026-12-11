hefesto-portada-ingreso: hefesto-studio.cl solo con la tesis tecnológica + ingreso con marca Hefesto + 301 de lo comercial

## Objetivo
hefesto-studio.cl explica la tesis (motor, seguridad, gobernanza, ecosistema), las dos líneas de Next-IA y la confianza, y da el ingreso.
Sin precios, catálogo ni cotización. Lo comercial se va con 301 1:1 (con y sin /, query cruda) a next-ia.cl y sitios.next-ia.cl.

## Archivos acotados
- lang/{es,en}/sitio.php (corporativo + meta/nav de marca), SiteContentSeeder, generar-fixtures.php, migración de marca
- frontend-astro: index.astro, en/index.astro, components/corporativo/*, Cabecera, Pie, scripts/movimiento.ts, scripts/forja/*
- resources/redirecciones-comerciales.json (fuente única), RedireccionesComerciales, RedireccionComercialController
- routes/sitio.php, routes/web.php:170-178 (solo el GET) y :202-214, Idioma::PAGINAS_BILINGUES, sitemap, escribir-estaticos.mjs
- cuenta/layout.blade.php (prop panel), verificar-mfa.blade.php:30, VerificarMfa.php:200, errors/429.blade.php

## Invariantes
- Motion (^13.2.0) y three (0.186.1) solo por import() dinámico; GSAP prohibido
- Sin style="" ni JS en línea en el Astro (CSP); sin logos inventados; Next-IA solo como texto en el ingreso
- validar(): https, host exacto next-ia.cl o sitios.next-ia.cl, nunca la raíz, nunca pisar rutas vivas
- Textos de error genéricos intactos (salvo los dos del voseo); WCAG 2.2 AA, reduced-motion, pausa por teclado
- PHP solo con tools/dev/test-aislado.sh (único Docker permitido); un rojo PHP exige "N failed"

## No tocar
- Backend de pedidos/Flow, api-publica, POST /asistente/faq, vista sitio/asistente.blade.php, limitador contacto
- OIDC/SSO (plan hefesto-sso-oidc), /registro, two_factor_code, .env
- Push, PR, merge, despliegue; levantar contenedores

## Estado y siguiente paso
Empezar por la Tarea 1 (test rojo de los textos). Matriz: docs/matriz-ecosistema-hefesto.md.
