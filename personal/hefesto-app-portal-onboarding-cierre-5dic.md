# hefesto-app-portal-onboarding — cierre 5-dic (ejecutado 6-dic-2026)

Repo: Hefesto-spa/hefesto-app-portal-onboarding
Estado inicial: `main` = `develop` = 37197c4 (un único commit «Aplicacion: …»), sin CI, sin `composer.lock`, sin
`pnpm-lock.yaml`. Distinto de lo que decía el encargo: `api/` usa Laravel 12 (no 13) y ya traía `artisan` y
`public/index.php`, pero `artisan` cargaba `../bootstrap/app.php` sin autoloader; `laravel/tinker ^2.9` SÍ es
compatible con `laravel/framework ^12` (se resolvió a 2.11.1, no se tocó). `nuxt typecheck` ya pasaba sin errores
con las versiones fijadas; lo que fallaba era `nuxt build` (`error.vue` sin `<script setup>`).

Qué hice (rama `feature/api-y-web-construibles`, 4 commits):
1. API construible: ruta de `artisan` + autoloader, `storage/`, `bootstrap/cache/`, `composer.lock` nuevo
   (Composer 2.11.3, PHP 8.4; Symfony 8 exige >= 8.4.1, `php` sube a `^8.4`), `.gitignore` raíz, llave faltante en
   `OperacionesProhibidas`, `use RuntimeException` global sobrante en la migración de RLS.
2. Defectos reales que destapó la suite (42 pruebas, empezó con 22 rotas):
   - `bootstrap/app.php`: `use Throwable` global y `withBindings(..., is_singleton:)` inexistente → `withSingletons()`.
   - `ValidateCsrfToken` antepuesto al grupo `api` (antes de `StartSession`): toda petición a la API daba 500
     («Session store not set on request»), catálogo y `/v1/salud` incluidos. Se quita: el grupo `web` ya trae CSRF.
   - `SubstituteBindings` (grupo `api`) resolvía `{solicitud}` antes de que `ResolverEmpresa` fijara el contexto:
     500 con RLS, o 403 en vez de 404. `ResolverEmpresa` pasa a tener prioridad sobre `SubstituteBindings`.
   - `ContextoEmpresa` dejaba el contexto puesto dentro de una transacción externa: ahora devuelve el anterior.
   - `empresas.tema_ntfy` (cast `encrypted`) no cabía en `varchar(255)`: pasa a `text`, la unicidad va a
     `tema_ntfy_huella`.
   - La política de Coolify dejaba pasar `/projects/x/../../databases`: se rechazan `..` y `%2e`.
   - `phpunit.xml`: sesión y caché en `array` (producción usa Redis).
   - Pruebas: `TestCase` arma datos con el acceso de Hefesto a nivel de sesión (rol de la app sin BYPASSRLS); las de
     aislamiento lo limpian antes de afirmar; erratas `aprovisonable()` y `withoutGlobalScope()->query()`; UPDATE de
     fila ajena = 0 filas (semántica de USING en PostgreSQL); listado comprobado por id (el Resource no expone
     `empresa_id`).
3. Web: `error.vue` sin `<script setup>` (build roto); `@types/node`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`.
4. CI nueva `.github/workflows/ci.yml`, igual a la de autoservicio (patrón veterinaria): install-ci + probar-api
   (PHP 8.4 Docker, PostgreSQL 18 desechable), web typecheck + build, gitleaks con sha256, acciones por sha,
   `permissions: contents: read`, «CI listo».

PR: #1 https://github.com/Hefesto-spa/hefesto-app-portal-onboarding/pull/1   Merge develop: 1cdbb8ffa042466baee557849db2e4835b5598b2
Release: #2 https://github.com/Hefesto-spa/hefesto-app-portal-onboarding/pull/2   Release main: 7c959269609744268ff205c364d0dc61c41cc042
CI: PR #1 y PR #2 en verde — API pass, Web (typecheck + build) pass, Gitleaks pass, CI listo pass (+ CodeQL en el
release). Local: 42 pruebas / 126 aserciones OK; typecheck 0 errores; build OK.
Producción: no despliega desde GitHub (solo `ci.yml`, sin flujo de imagen ni secretos).
Qué quedó a medias:
- **Bloqueante antes de desplegar (decisión de diseño):** `usuarios` tiene RLS y el guard de sesión busca al
  usuario antes de que exista contexto de empresa; en producción el login fallaría cerrado. Las pruebas no lo ven
  porque `actingAs()` entrega el usuario ya cargado. Hay que elegir cómo se resuelve la identidad (función
  `SECURITY DEFINER` acotada a la búsqueda por id, o lectura con contexto de Hefesto). Anotado en
  `docs/10-PRUEBAS-Y-ESTADO.md`.
- `tests/Estatico/*.py` no corre en la CI.
- `web/` sin pruebas propias (no declara `test`).
- Sin despliegue cableado.
