# hefesto-app-clinica-dental — cierre (6-dic-2026)

Repo: Hefesto-spa/hefesto-app-clinica-dental
Estado inicial: `main` = `develop` = 115f617 («Publica el estado validado del proyecto»), sin CI. La `api/` no tenía `artisan`, `public/`, `storage/` ni `composer.lock`; `composer.json` **no** declaraba `laravel/tinker`. La API no arrancaba aunque tuviera `artisan`: tenía errores fatales de PHP y migraciones que no parseaban. Producto real: odontograma FDI con cronología inmutable, alergias que bloquean la agenda, planes, RLS por consultorio y bitácora.

Qué hice (worktree /home/cesar/Dev/ai-worktrees/construible-clinica-dental, rama `feature/api-y-web-construibles`):
- API construible: `artisan`, `public/index.php`, `storage/`, `bootstrap/cache/`, `composer.lock` (Composer 2.11.3, PHP 8.4; `php` pasa a `^8.4`). `composer validate` OK.
- Defectos que impedían arrancar/migrar: `Usuario extends Model` sin import (ahora `Authenticatable`, lo exige `Auth::login`); `use App\Models\Usuario` duplicado en `UsuarioPolicy` (fatal); `AuthController::usuario()` incompatible con `Controller::usuario()` y recursivo (pasa a `sesion()`, la URL `/api/v1/usuario` no cambia); `PanelController` y `AuditoriaController` registrados como invocables sin `__invoke`; `;` faltante en la migración 000013; `Blueprint::raw()` (no existe) en 000012; concatenación `.` de PHP dentro de PL/pgSQL en 000020.
- Defectos que destapó la suite: `ResolverTenant` antes que `SubstituteBindings` (500 por RLS en toda ruta con modelo); render 404 de Policy que nunca corría; el 404 por defecto filtraba «No query results for model [App\Models\Paciente] <id>»; la bitácora guardaba `paciente_id` null cuando el parámetro ya era el modelo; `diasDesdeElUltimoCambio()` devolvía float (Carbon 3) → 500 en el mapa; la bitácora sale del grupo `admin` (la autoriza `AccesoOdontogramaPolicy`, 404); `PiezaFdi::lado()` devuelve `derecha`/`izquierda` como espera `web/app/tipos/api.ts`; `EstadoCita::NoAsistio` también es hecho consumado (lo pedía la prueba).
- Pruebas: `TruncaTablas`; `phpunit.xml` tenía `--` dentro de un comentario XML (inválido) y la suite Feature duplicaba Aislamiento/Permisos; las pruebas leen la bitácora dentro del consultorio, comparan enums con enums, `dentroDe()` acepta `Profesional` y los correos de prueba no chocan.
- Web (TDD, rojo → fix → verde; sin `any`, `!` ni `@ts-ignore`): TS2339 en `server/utils/api.ts` (`headers` no existe en el contexto de ofetch; en ejecución reventaba y no reenviaba cookies) → `response.headers.getSetCookie()`; TS18048 en `agenda.vue` (comparaba con `null`, `useAsyncData` arranca en `undefined`) → `bloqueaAgendar()` en `app/utils/agenda.ts` con prueba; TS2339 en `index.vue` → el tipo `planes_en_curso` declara `etapas_con_fecha_vencida` (la API lo devuelve). Agrega `typescript`, `vue-tsc`, `@types/node`, script `test`.
- Scripts `scripts/install-ci.sh` y `scripts/probar-api.sh` y CI `.github/workflows/ci.yml` iguales a los de clinica-salud.

PR: #1 https://github.com/Hefesto-spa/hefesto-app-clinica-dental/pull/1   Merge develop: f65fd624540dfd1ef2b6411a4e3630c82603f3ec   Release main: #2 → 1530dec7bc62ff98aae4a3aeba252ce1f6cb7ec3
CI: PR #1 y PR #2 en verde — API (migraciones + PHPUnit) pass, Web (typecheck + pruebas + build) pass, Gitleaks pass, CI listo pass (+ CodeQL en la release). Local: Laravel 13.45.0, 21 migraciones, OK (78 tests, 259 assertions); web 4/4 pruebas, typecheck limpio, build completo.
Producción: no despliega desde GitHub (no hay `imagen.yml` ni flujo con `RUTA_DESPLIEGUE`). Hay `deploy/docker-compose.prod.yml` y Dockerfiles; el despliegue sería a mano.
Qué quedó a medias / decisiones a revisar:
- Dos cambios siguen lo que piden las pruebas y conviene confirmarlos con producto: `NoAsistio` es un hecho consumado (no se reescribe la cita) y la bitácora responde 404 (no 403) a quien no es administrador.
- La CI usa PHP 8.4 (no 8.3 como veterinaria) porque el lock lo exige.
- Sin despliegue automatizado.
