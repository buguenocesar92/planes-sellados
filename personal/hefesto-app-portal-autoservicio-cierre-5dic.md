# hefesto-app-portal-autoservicio — cierre 5-dic (ejecutado 6-dic-2026)

Repo: Hefesto-spa/hefesto-app-portal-autoservicio
Estado inicial: `main` = `develop` = 7389f03 (un único commit «Aplicacion: …»), sin CI. `api/` sin `artisan` ni
`public/`, sin `composer.lock`; `laravel/tinker ^2.10` incompatible con `laravel/framework ^13.37`. `web/` sin lock,
sin `@types/node`, `nuxt typecheck` con 26 errores de tipo.

Qué hice (rama `feature/api-y-web-construibles`, 4 commits):
1. API construible: `artisan`, `public/index.php`, `bootstrap/cache/`, `storage/`; tinker `^3.0`; `php ^8.4`;
   `composer.lock` nuevo (Composer 2.11.3, PHP 8.4; el repo no tenía lock). `phpunit.xml` válido (sin `--` en
   comentarios, Feature excluye Aislamiento) y error de sintaxis de comillas en la migración de RLS.
2. Defectos reales que destapó la suite: `creado_en` → `created_at` (índice de solicitudes + 3 `orderByDesc`);
   el 404 ante Policy no funcionaba (Laravel convierte AuthorizationException en AccessDeniedHttpException antes de
   los callbacks); `ContextoTenant::ejecutarAislado` dejaba el tenant puesto en una transacción externa;
   `SolicitudFactory` creaba el usuario en otro tenant. Dos aserciones ajustadas a la semántica de RLS (UPDATE de
   fila ajena = 0 filas, no excepción; `assertDatabaseHas` mirado desde el tenant dueño).
3. Web: 26 errores TS arreglados en el código, sin `any`/`!`/`@ts-ignore` (detalle de solicitud no desenvolvía
   `{ data }`, `datos`/`data` en historial, errata `enviendo`, tipo del cuerpo de error, `readRawBody` en el BFF).
   `@types/node`, `pnpm-lock.yaml`, `pnpm-workspace.yaml` (allowBuilds esbuild).
4. CI nueva `.github/workflows/ci.yml`: `scripts/install-ci.sh` + `scripts/probar-api.sh` (PHP 8.4 en Docker,
   PostgreSQL 18 desechable, rol sin BYPASSRLS), web typecheck + build, gitleaks 8.30.1 con sha256, acciones por
   sha, `permissions: contents: read`, agregador «CI listo».

PR: #1 https://github.com/Hefesto-spa/hefesto-app-portal-autoservicio/pull/1   Merge develop: eb5f47190b1b83c08056287c1081fbe38d5bde3b
Release: #2 https://github.com/Hefesto-spa/hefesto-app-portal-autoservicio/pull/2   Release main: 3a896d0c1621988e04d26dcec8b2ad1823e18cb0
CI: PR #1 y PR #2 en verde — API (migraciones + PHPUnit) pass, Web (typecheck + build) pass, Gitleaks pass,
CI listo pass (+ CodeQL en el release). Local: 25 pruebas / 88 aserciones OK; typecheck 0 errores; build OK.
Producción: no despliega desde GitHub (el repo solo tiene `ci.yml`, sin secretos ni flujo de imagen).
Qué quedó a medias:
- Sin despliegue: no hay workflow de imagen ni destino configurado; desplegar requiere definirlo (deploy/ trae
  Dockerfiles y compose, sin cablear a Coolify).
- `web/` no tiene pruebas propias (no declara script `test`); la CI corre lo que declara: typecheck y build.
- Dependabot avisa 5 vulnerabilidades (4 moderadas, 1 baja) en la rama por defecto: no revisadas en este carril.
