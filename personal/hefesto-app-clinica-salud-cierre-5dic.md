# hefesto-app-clinica-salud — cierre (6-dic-2026)

Repo: Hefesto-spa/hefesto-app-clinica-salud
Estado inicial: `main` = `develop` = 6bfc34d («Aplicacion: hefesto-app-clinica-salud»), sin CI. La `api/` no tenía `artisan`, `public/`, `storage/` ni `composer.lock`; la web no tenía `typescript`/`vue-tsc`/`@types/node` (sin `nuxt typecheck` posible). `composer.json` **no** declaraba `laravel/tinker`. Producto real: agenda, pacientes, evoluciones, recetas, RLS por clínica y bitácora de fichas.

Qué hice (worktree /home/cesar/Dev/ai-worktrees/construible-clinica-salud, rama `feature/api-y-web-construibles`):
- API: `artisan`, `public/index.php`, `storage/` y `bootstrap/cache/`; `composer.lock` resuelto con Composer 2.11.3 y PHP 8.4 (`php` pasa a `^8.4`: PHPUnit 13 y Symfony 8 lo exigen). Corrige defectos reales que salieron al correr la suite: reglas `'max', '240'` partidas en 4 FormRequest, clase `Evolución` (con tilde) en la Policy y en el TestCase, el render 404 de los rechazos de Policy (nunca corría), `ResolverTenant` antes que `SubstituteBindings` (500 por RLS), `HasFactory` en Clinica y `ProfesionalFactory`. Pruebas con `TruncaTablas` en vez de `RefreshDatabase`.
- Scripts: `scripts/install-ci.sh` (composer en `php:8.4-cli` + pdo_pgsql + bcmath + Composer 2.11.3 fijados por digest; pnpm `--frozen-lockfile`) y `scripts/probar-api.sh` (PostgreSQL 18 desechable con el rol sin BYPASSRLS).
- Web (TDD): prueba roja `Cannot read properties of undefined (reading 'get')` → `onResponse` usaba `headers` inexistente (TS2339) y las cookies de sesión/XSRF nunca llegaban al navegador → fix con `response.headers.getSetCookie()` → verde. Agrega `typescript`, `vue-tsc`, `@types/node` y script `test`.
- CI `.github/workflows/ci.yml`: Node 22, PHP 8.4 en contenedor (el lock lo exige), gitleaks 8.30.1 con sha256, `permissions: contents: read`, acciones por sha de 40, check agregador «CI listo».

PR: #1 https://github.com/Hefesto-spa/hefesto-app-clinica-salud/pull/1   Merge develop: 1f12cc16a56883bf43159bd81524d2ef39e0e442   Release main: #2 → c8ecc7267547b3df5cc854e2ab177572c5830e9a
CI: PR #1 y PR #2 en verde — API (migraciones + PHPUnit) pass, Web (typecheck + pruebas + build) pass, Gitleaks pass, CI listo pass (+ CodeQL en la release). Local: OK (32 tests, 117 assertions), Laravel 13.45.0, 16 migraciones.
Producción: no despliega desde GitHub (no hay `imagen.yml` ni flujo con `RUTA_DESPLIEGUE`). Hay `deploy/docker-compose.prod.yml` y Dockerfiles; el despliegue sería a mano.
Qué quedó a medias:
- La CI usa PHP 8.4 (no 8.3 como veterinaria) porque el lock lo exige; documentado en el workflow.
- Sin despliegue automatizado.
