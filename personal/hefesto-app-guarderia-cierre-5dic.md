# hefesto-app-guarderia: cierre (6-dic-2026)

Repo: Hefesto-spa/hefesto-app-guarderia
Estado inicial: `develop` = `main` (80f7816), sin CI. API sin `artisan`/`public/`/`composer.lock`. Web con errores de tipo reales. Una sesión anterior dejó en `feature/cierre-api-ci-guarderia` el commit de la API (750a8d5), que además versionaba por error `api/guarderia_test` (una base SQLite local); lo continué.
Qué hice:
- API (750a8d5, sesión anterior): esqueleto Laravel 13 (`artisan`, `public/index.php`, `storage/`, `bootstrap/cache/`) y `composer.lock` con Composer 2.11.3 (exige PHP 8.4). `php artisan --version` → Laravel Framework 13.45.0. Quité `api/guarderia_test` y lo ignoré.
- Web (3c75c2b): rojo (`nuxt typecheck`: TS2307, TS2345, TS18048, TS2339, TS2304, TS2551) → arreglo → verde. Defectos reales: `useSesion` importaba de `~/../server/utils/api` (no existe); erratas `matrricula`/`matrricula_id` en `pagos.vue` (la columna de pagos de cada matrícula no funcionaba); `plan` opcional comparado solo contra `null`; errata `mensagemError` en `responsables.vue` (el error no se limpiaba); `undefined` a `formatearFecha`. Sin `any`, `!` ni `@ts-ignore`. `package-lock.json` y `@types/node`.
- CI (a973670, nueva): mismo esquema que gimnasio (gitleaks por digest, `herramientas/probar.sh` con PHP 8.4 + Composer 2.11.3 y PostgreSQL desechable con el rol `guarderia_app` sin SUPERUSER/BYPASSRLS, `herramientas/probar-web.sh` con Node 22). `permissions: contents: read`, checkout por sha, agregador «CI listo».
PR: #2 https://github.com/Hefesto-spa/hefesto-app-guarderia/pull/2   Merge develop: aaf866f4fc2a68ea9c5c02a50b9deb9ccdd8ec54   Release main: #3 → 949b24b6c4699dfef1f050c6ac3bae2fbf6ea68d
CI: PR #2 y PR #3 en verde (gitleaks, api, web, CI listo; CodeQL en #3). API: 51 pruebas, 18 pasan, 33 no pasan = exactamente las conocidas.
Producción: no despliega desde GitHub (no hay workflow de imagen ni despliegue; solo `deploy/docker-compose.prod.yml`).
Qué quedó a medias:
- 33 pruebas de API que no pasan (deuda), en `docs/ESTADO-REAL.md`: G1 (24) el modelo `Guarderia` usa timestamps y la tabla solo tiene `creado_en` (todas las tablas siguen esa convención: hay que decidir `$timestamps = false`/`CREATED_AT` por modelo y qué hacer con `actualizado_en` de fichas médicas); G2 (9) `EvaluadorDeAutorizacionTest` extiende `PHPUnit\Framework\TestCase` y necesita el contenedor de Laravel.
- `deploy/api/Dockerfile` sigue en `php:8.3-fpm-bookworm`: con el lock (PHP 8.4) la imagen de producción no instala. Hay que subirla a 8.4 y validarla.
- La deleción de `api/guarderia_test` quedó dentro del commit «Web: …» y no en el de CI (el mensaje del commit de CI la explica).
