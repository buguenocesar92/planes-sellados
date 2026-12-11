# hefesto-app-gimnasio: cierre (6-dic-2026)

Repo: Hefesto-spa/hefesto-app-gimnasio
Estado inicial: `develop` = `main` (8a6de91), sin CI. API sin `artisan`/`public/`/`composer.lock` y con `laravel/tinker ^2.10` (incompatible con Laravel 13). Web sin `tsconfig.json` (`nuxt typecheck` imprimía la ayuda de `tsc` y no chequeaba nada). Una sesión anterior dejó en `feature/cierre-api-ci-gimnasio` el commit de la API (771a6e4); lo continué, no lo rehice.
Qué hice:
- API (771a6e4, sesión anterior): esqueleto Laravel 13 (`artisan`, `public/index.php`, `storage/`, `bootstrap/cache/`), tinker `^3.0`, `composer.lock` con Composer 2.11.3 (exige PHP 8.4), dos migraciones que no arrancaban y `HasFactory` en los modelos. `php artisan --version` → Laravel Framework 13.45.0.
- Web (8713614): `tsconfig.json` estricto; error real TS2339 en `layouts/default.vue` (`sesion.permisos` no estaba en el tipo de `/sesion`; la API sí lo devuelve). Corregido con un tipo `Sesion` completo, sin `any`, `!` ni `@ts-ignore`. Rojo (typecheck con TS2339) → arreglo → verde. `package-lock.json` versionado y `@types/node`.
- CI (098492e, nueva): gitleaks 8.30.1 (digest), `herramientas/probar.sh` (PHP 8.4 + Composer 2.11.3 por digest, `composer install` desde el lock, `artisan --version`, migraciones en PostgreSQL desechable con el rol de la app, suite comparada con `api/tests/fallos-conocidos.txt`), `herramientas/probar-web.sh` (Node 22 por digest: `npm ci`, `npm run typecheck`, `npm run build`). `permissions: contents: read`, checkout por sha, agregador «CI listo».
- Prueba no determinista (97e2e47): `cada_gimnasio_solo_ve_sus_propias_filas` comparaba el primer socio por nombre con nombres de Faker; pasaba o fallaba según la corrida (la primera CI del PR la vio pasar y quedó en rojo). Nombres fijos; sale de la lista de conocidos.
PR: #2 https://github.com/Hefesto-spa/hefesto-app-gimnasio/pull/2   Merge develop: 8517f2c12dcee68262e3209f2a00ef8caade0440   Release main: #3 → 230c775c847be5baa581129e2ce73268508666e8
CI: PR #2 y PR #3 en verde (gitleaks, api, web, CI listo; CodeQL en #3). API: 69 pruebas, 54 pasan, 15 no pasan = exactamente las conocidas.
Producción: no despliega desde GitHub (no hay workflow de imagen ni despliegue; solo `deploy/docker-compose.prod.yml`).
Qué quedó a medias:
- 15 pruebas de API que no pasan (deuda, no excepción), en `docs/ESTADO-REAL.md`: G1 (6) `Usuario` no implementa `Authenticatable`; G2 (1) `RefreshDatabase` impide probar que el contexto no sobrevive a la transacción; G3 (1) supuesto erróneo de la prueba sobre UPDATE con RLS; G4 (1) `/api/v1/salud` la toma el health check de Laravel; G5 (3) membresías y G6 (3) visitas/invitados sin diagnosticar.
- `deploy/api/Dockerfile` sigue en `php:8.3-fpm-bookworm` y Composer 2.8.12: con el lock (PHP 8.4) la imagen de producción no instala. Hay que subirla a 8.4 y actualizar el candado de versión de `api/tests/Unit`.
- El menú enlaza a `/socios` y no existe `pages/socios/index.vue` (el build lo avisa, NUXT_B4025). No inventé la página.
- `vue-router ^4.6` con Nuxt 4.7 da un aviso de Volar (`vue-router/volar/sfc-route-blocks`); no rompe ni typecheck ni build.
