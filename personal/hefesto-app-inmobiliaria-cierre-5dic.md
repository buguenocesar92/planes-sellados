# hefesto-app-inmobiliaria: cierre (6-dic-2026)

Repo: Hefesto-spa/hefesto-app-inmobiliaria
Estado inicial: rama `feature/cierre-api-ci-inmobiliaria` ya publicada por una sesión anterior con la API construible (artisan, public/index.php, storage, tinker ^3.0, composer.lock con Composer 2.11.3, 40 fallos conocidos documentados), sin PR. **No había CI**. Web: 6 errores TS, sin lockfile ni `@types/node`.
Qué hice:
- Web: corregí los 6 errores de tipo, que eran defectos reales: la ficha de propiedad declaraba `cargar` dos veces (error de sintaxis: no compilaba) y nunca pedía la ficha (ahora `onMounted(cargar)`, como el listado); el BFF leía las cookies de sesión de la **petición** y no de la respuesta de Laravel (nunca llegaban al navegador); `historial.get.ts` importaba `../../utils/api`, ruta inexistente desde esa profundidad; el color de estado `null` iba directo al estilo. Sin `any`, `!` ni `@ts-ignore`. Rojo: 6 TS; verde: `npm run typecheck` y `npm run build` → 0.
- `@types/node` + `web/package-lock.json`.
- `scripts/install-ci.sh [api|web]` y `.github/workflows/ci.yml` (mismo diseño que imprenta: gitleaks pinneado por sha256, API en PHP 8.4 + PostgreSQL 18.6 con el rol sin privilegios y suite comparada con los fallos conocidos, web con typecheck **y build**, agregador «CI listo»).
PR: #2 https://github.com/Hefesto-spa/hefesto-app-inmobiliaria/pull/2   Merge develop: 20a4abbba467ae0a023a973a4654dbe17428bccf   Release main: #3, 7ad269c720326578e9d0a38b306c9d95161eeaca
CI: verde en el PR #2 y en la release #3 (gitleaks, api, web typecheck + build, CI listo, CodeQL). Suite: 57 pruebas, 17 pasan, 40 = lista de conocidos (verificado también en local con PHP 8.4.28 + Composer 2.11.3).
Producción: no despliega desde GitHub (el único workflow es `ci.yml`).
Qué quedó a medias:
- 40 pruebas de la API en la lista de fallos conocidos: 39 porque las pruebas no fijan el contexto de inmobiliaria (`app.tenant_id`) y la RLS falla cerrada, 1 de redondeo (3501 vs 3500) sin diagnosticar.
- `deploy/api/Dockerfile` usa `php:8.3-fpm-bookworm` y el lock exige PHP 8.4: la imagen de producción de la API no construye hasta subirla a 8.4 (no lo hice en este cierre).
- Aviso de `nuxt typecheck`: `vue-router 4` no trae `volar/sfc-route-blocks`.
