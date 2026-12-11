# hefesto-app-colegio — cierre (6-dic-2026)

Repo: hefesto-app-colegio
Estado inicial: `develop` = `main` = `80e4a42`. Tiene producto real (matrícula, comunicaciones, asistencia, conducta, entrevistas, aislamiento por colegio con RLS), pero nunca se había ejecutado: `api/` sin `artisan` ni `public/`, `laravel/tinker` ^2.10 incompatible con `laravel/framework` ^13.37, sin `composer.lock` ni lock de la web, sin `tsconfig.json` (el `typecheck` no corría) y sin CI.
Qué hice (worktree `/home/cesar/Dev/ai-worktrees/construible-colegio`, rama `feature/api-y-web-construibles`, 4 commits):
- API: agregué `artisan`, `public/index.php`, `storage/`, `bootstrap/cache/` y `bootstrap/providers.php` (registra `ColegioServiceProvider`); pasé `laravel/tinker` a ^3.2 y PHP a ^8.4; generé `composer.lock` con Composer 2.11.3 y PHP 8.4.28 (no había un lock anterior, así que no se movió ninguna dependencia fijada).
- Defectos de verdad que aparecieron al correr: `Gate::policy()` recibía un arreglo (TypeError al arrancar); un comando sin namespace; un error de sintaxis en la migración RLS; `curso_profesional` creada antes que `profesionales`; un pivote sin id UUID; la bitácora de accesos que nunca se escribía (`created_at` inexistente, y abortaba la transacción); el 404 de autorización que salía como 403; la familia sin acceso a la asistencia de su hijo; `edad()` con float de Carbon 3; el dígito verificador del RUT de la fábrica calculado al revés.
- Pruebas: arreglos de fixtures (colegio y remitente en las fábricas, correos únicos, madre y padre en el aviso), UPDATE con RLS = 0 filas, y el contexto de transacción probado en una conexión propia, como en control-obras.
- Web: `tsconfig.json` y `@types/node`; corregí TS2305 (faltaba el tipo `Apoderado`) y TS2339 (`event.req.text()` es de h3 2; con h3 1 el BFF no reenviaba el cuerpo de los POST) sin `any`, `!` ni `@ts-ignore`. El rojo fue `pnpm run typecheck` (exit 2 con esos errores) y el verde, exit 0. Agregué `pnpm-lock.yaml` y `pnpm-workspace.yaml` (solo esbuild).
- CI `ci.yml`: el patrón de control-obras/veterinaria (acciones fijadas por sha, `permissions: contents: read`, Node 22, gitleaks 8.30.1 verificado por sha256) con `scripts/install-ci.sh`, `scripts/probar-api.sh` (PostgreSQL 18 desechable, rol sin BYPASSRLS), `pnpm run typecheck` (la app lo declara) y `pnpm run build`.
- Imágenes: `deploy/api/Dockerfile` copiaba `docker/*` desde fuera de su contexto y compilaba extensiones sin cabeceras; `deploy/web/Dockerfile` usaba `npm ci` sin lock. Las dos construyen ahora (la de la API responde `php artisan --version`).
PR: #1 https://github.com/Hefesto-spa/hefesto-app-colegio/pull/1 (develop) · #2 https://github.com/Hefesto-spa/hefesto-app-colegio/pull/2 (Release)
Merge develop: 69c85849b87d496ed7a94d602d22e3cc320b74d5   Release main: d371a3459f4424678d3486c7ee1b5478de131e04
CI: verde en el PR #1 (run 47665521628: «OK (45 tests, 112 assertions)», Laravel Framework 13.45.0) y en la release #2 (runs 47665843291 y 47665848287, más CodeQL): API, «Web (tipos + build)», Gitleaks y «CI listo».
Producción: no despliega desde GitHub (solo `ci.yml`; `docker-compose.prod.yml` espera `API_IMAGE`/`WEB_IMAGE` ya publicadas). Para desplegar hay que construir y publicar las imágenes (la de la API con `--build-context configuracion=deploy/api/docker`) o agregar un flujo de imagen.
Qué quedó a medias:
- La app sigue sin estar lista para datos reales de menores: no hubo auditoría de seguridad ni revisión legal (lo advierte el README). Esta release la deja construible y probada, no lista para producción.
- `docs/10-PRUEBAS-Y-ESTADO.md` y el README todavía dicen que el código «no se ejecutó»; ya no es verdad para la suite y la construcción, y hay que actualizarlos.
- Dependabot avisa 5 vulnerabilidades (4 moderadas y 1 baja) en la rama por defecto; no se revisaron en este carril.
- No hay flujo de imagen ni de despliegue.
