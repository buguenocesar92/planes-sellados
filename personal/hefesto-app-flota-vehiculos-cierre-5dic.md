# hefesto-app-flota-vehiculos — cierre 5-dic (construible)

Repo: Hefesto-spa/hefesto-app-flota-vehiculos
Estado inicial: `develop` = `main` = 3acf2a0 (un solo commit). Sin CI (solo CodeQL por defecto), sin
`composer.lock`; `artisan` y `public/index.php` **sí existían**. La app nunca se había ejecutado (lo dice
`docs/10-PRUEBAS-Y-ESTADO.md`). Había trabajo sin commitear de una sesión anterior en
`/home/cesar/Dev/ai-worktrees/construible-flota-vehiculos` (lock, middleware de cabeceras, `bootstrap/app.php`);
lo revisé, descarté su mecanismo de «fallos conocidos» y lo terminé.

Notas sobre el encargo: esta app usa **Laravel 12 / PHPUnit 11 / predis 2** y **no declara `laravel/tinker`**:
no había nada que quitar. No existía lock previo: el lock es nuevo (PHP 8.4.28 + Composer 2.11.3); exige PHP 8.4
porque Symfony 8 pide >= 8.4.1, por eso `php ^8.4` y `deploy/Dockerfile.api` pasa de `php:8.3-fpm` a
`php:8.4-fpm` (si no, `composer install` de la imagen fallaría).

Qué hice:
- API — migraciones (no corrían en PostgreSQL): FK a la misma tabla (`centros_costo`, `lecturas_kilometraje`)
  después de crearla; SQL crudo (CHECK, índices parciales) fuera del closure de `Schema::create` en 7 migraciones.
- API — errores reales que destapó la suite: `PerteneceATenant` solo tomaba el tenant del usuario autenticado
  (nada creado en `ejecutarAislado()` funcionaba: consola, colas); `RegistroDeKilometraje` usaba `$ultima` sin
  capturarla (las lecturas no se encadenaban); `EstadoVehiculo` tipaba `array` y recibía Collection;
  `NormalizadorPatente` devolvía `AB-CD12` en vez de la forma documentada `ABCD-12`; `bootstrap/app.php` con
  `self::` sobre función global y `Middleware::headers()` inexistente (middleware propio con prueba).
- Pruebas: base vacía antes de cada caso (migrate:fresh + TRUNCATE, sin transacciones que fijarían el contexto
  de tenant); lecturas dentro de `ejecutarAislado()`; datos corregidos (VIN «válido» de 18 caracteres, un vencido
  creado con fecha en vez de días; test de patente `BB-BB-10` contradecía el docblock `BBBB-10`).
- `deploy/postgres/inicializar-rol.sh` (nuevo): crea `flota_app` sin superusuario ni BYPASSRLS; lo usa
  `scripts/probar-api.sh`. `scripts/install-ci.sh` + `php-pruebas.Dockerfile` (PHP 8.4 + pdo_pgsql + bcmath).
- Web (rojo = `nuxt typecheck` con TS2304/TS2339 → verde): Nuxt 3 no leía `app/` (faltaba `srcDir`; se servía la
  bienvenida de Nuxt); `$fetch` sin tipos → `app/tipos/api.ts` con las respuestas de los controladores; el proxy
  usaba `URL.path` (no existe; caía en cada petición) → `pathname`. Se quitaron dos `(d: any)`; sin `!` ni
  `@ts-ignore`. `@types/node`, `pnpm-lock.yaml` (versiones exactas sin cambios), `node_modules/` en `.gitignore`.
- CI nueva: API, web (typecheck + build, los scripts que declara package.json), gitleaks 8.30.1 con sha256,
  agregador «CI listo»; acciones por sha de 40, `permissions: contents: read`.

PR: #1 https://github.com/Hefesto-spa/hefesto-app-flota-vehiculos/pull/1   Merge develop: 049bc1c209da47c08e45d5b77fe9ded1f8a74055
Release: #2 https://github.com/Hefesto-spa/hefesto-app-flota-vehiculos/pull/2   Release main: 8cb36414ad20b44cade4510f5b65acb4ec95fe89
CI: verde en PR #1 (run 47664987281) y release #2 (runs 47665153638 y 47665161791): API, web, gitleaks, CI listo, CodeQL.
Local: `probar-api.sh` → OK (43 tests, 99 assertions, ninguna saltada); typecheck exit 0; build completo;
`gitleaks git .` sin hallazgos.
Producción: no despliega desde GitHub (no hay workflow de imagen ni de despliegue; los compose y Dockerfiles de
`deploy/` nunca se ejecutaron).
Qué quedó a medias:
- `deploy/compose.*.yaml` aún no monta `deploy/postgres/inicializar-rol.sh`: hoy el compose no crea `flota_app`
  (nunca lo hizo). Hay que conectarlo antes del primer despliegue.
- La forma canónica de patentes del formato antiguo (dos letras + cuatro cifras) queda como `AB12-34`; es
  consistente (no duplica) pero conviene que producto decida si debe ser `AB-1234`.
- `phpunit.xml` sigue con SQLite por omisión; contra SQLite las migraciones no corren (SQL de PostgreSQL). La suite
  válida es `scripts/probar-api.sh`.
- La web no tiene suite propia (no declara `test`).
