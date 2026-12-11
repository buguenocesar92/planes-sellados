# hefesto-app-peluqueria — cierre 5-dic (construible)

Repo: Hefesto-spa/hefesto-app-peluqueria
Estado inicial: `develop` = `main` = 8b3c585 (un solo commit «Aplicacion: hefesto-app-peluqueria»). Sin CI
(solo CodeQL por defecto), sin `composer.lock`, sin `artisan` ni `public/index.php`, web sin lockfile ni
dependencias de tipos. Había trabajo sin commitear de una sesión anterior en
`/home/cesar/Dev/ai-worktrees/construible-peluqueria` (rama `feature/api-y-web-construibles`); lo revisé, descarté
su mecanismo de «fallos conocidos» (la suite pasa entera, no hace falta) y lo terminé.

Nota sobre el encargo: el `composer.json` de esta app **no declaraba `laravel/tinker`**, así que no había nada que
quitar. Tampoco había un lock previo que conservar: el lock es nuevo (PHP 8.4.28 + Composer 2.11.3).

Qué hice:
- API: `artisan`, `public/index.php`, `storage/`, `bootstrap/cache`; `php ^8.4` (Laravel 13, PHPUnit 13 y
  Symfony 8 lo exigen); `composer.lock`.
- Suite real contra PostgreSQL 18.6 desechable con el rol de producción (`deploy/postgres/inicializar-rol.sh`,
  sin superusuario ni BYPASSRLS) vía `scripts/install-ci.sh` + `scripts/probar-api.sh` (imagen PHP 8.4 +
  pdo_pgsql + bcmath fijada por digest). Corrigió errores reales: `$obstaclos` (typo), `Blueprint::check()`
  inexistente, orden de migraciones usuarios/cortes_caja (FK), id del pivote sin default, concatenación PHP dentro
  de plpgsql, ruta del panel, casts de enum dobles; pruebas que leían fuera del contexto de salón.
- Web (rojo = `nuxt typecheck` con TS2552/TS2339 → verde): `Limpiar`/`limpiar` en servicios.vue (ReferenceError al
  guardar y al cancelar) y `onResponse({ headers })` en `server/utils/api.ts` (las cookies de Laravel nunca se
  copiaban; ahora `response.headers`). Sin `any`, `!` ni `@ts-ignore`. typescript, vue-tsc, @types/node,
  `pnpm-lock.yaml`, `pnpm-workspace.yaml` (solo esbuild autorizado).
- CI nueva `.github/workflows/ci.yml`: API, web (typecheck + build: los dos scripts que declara package.json),
  gitleaks 8.30.1 con sha256, agregador «CI listo»; acciones por sha de 40, `permissions: contents: read`.

PR: #1 https://github.com/Hefesto-spa/hefesto-app-peluqueria/pull/1   Merge develop: 7a0c1211053f14df09882bea11dade923bdb59ae
Release: #2 https://github.com/Hefesto-spa/hefesto-app-peluqueria/pull/2   Release main: 73227b32fdc8982d8ffcf5c2d05577a0346aaa52
CI: verde en el PR #1 (run 47664169954) y en el release #2 (runs 47664505566 y 47664513083): API 53 tests /
163 assertions, web typecheck + build, gitleaks, CI listo, CodeQL.
Local: `probar-api.sh` → OK (53 tests, 163 assertions); `pnpm run typecheck` exit 0; `pnpm run build` completo.
Producción: no despliega desde GitHub (no hay workflow de imagen ni de despliegue; `deploy/` tiene compose y
Dockerfiles sin ejecutar). Para desplegar hay que construir `deploy/api/Dockerfile` (ya en PHP 8.4) a mano.
Qué quedó a medias:
- Las migraciones `..._000015`/`..._000016` cambiaron de número para respetar la FK; si alguna base ya las hubiera
  corrido habría que ajustarlas a mano (no hay ninguna desplegada que sepamos).
- La web no tiene suite de pruebas propia (no declara `test`); su verificación es typecheck + build.
