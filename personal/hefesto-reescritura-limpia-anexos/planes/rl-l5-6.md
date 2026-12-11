# Plan rl-l5-6: la suite del panel también corre contra MariaDB y PostgreSQL

## Diagnóstico

- `tests/TestCase.php:35` fija `database.default` en `testing` (SQLite en memoria). La única migración del panel,
  `database/migrations/2026_09_03_000000_agregar_solicitud_ref_a_privacidad_bitacora.php`, agrega una columna GENERADA a
  la bitácora del paquete compartido: es justo lo que se comporta distinto entre SQLite, MariaDB y PostgreSQL, y hoy
  ninguna prueba lo ejerce fuera de SQLite.
- `.github/workflows/ci.yml` tiene un solo job (`calidad`, SQLite). El paquete compartido tiene además un job `motores`
  con matriz `mariadb`/`pgsql` y la variable `PRUEBAS_MOTOR` (mismo patrón que se pide aquí).

## Patrones de diseño (Refactoring Guru)

**No.** Configuración de pruebas y de CI.

## Tarea 1: `PRUEBAS_MOTOR` elige la conexión de pruebas

Archivo: `tests/TestCase.php` (y crear `tests/Feature/MotorDePruebasTest.php`).

En `defineEnvironment`, reemplaza `$app['config']->set('database.default', 'testing');` por:

```php
// SQLite en memoria por defecto; en CI, PRUEBAS_MOTOR=mariadb|pgsql usa las conexiones estándar de Laravel,
// que leen DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME y DB_PASSWORD.
$motor = getenv('PRUEBAS_MOTOR');
$app['config']->set('database.default', is_string($motor) && $motor !== '' ? $motor : 'testing');
```

Test completo `tests/Feature/MotorDePruebasTest.php`:

```php
<?php

declare(strict_types=1);

it('usa SQLite en memoria salvo que PRUEBAS_MOTOR diga otra cosa', function () {
    $esperado = getenv('PRUEBAS_MOTOR') ?: 'testing';

    expect(config('database.default'))->toBe($esperado);
});

it('deja la columna solicitud_ref en la bitácora con el motor elegido', function () {
    expect(Illuminate\Support\Facades\Schema::hasColumn('privacidad_bitacora', 'solicitud_ref'))->toBeTrue();
});
```

Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-6 1 --rojo "PRUEBAS_MOTOR=sqlite vendor/bin/pest tests/Feature/MotorDePruebasTest.php"`
(falla: hoy la conexión queda en `testing` aunque se pida `sqlite`).
Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-6 1 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest'`

Commit: `git commit --only -- tests/TestCase.php tests/Feature/MotorDePruebasTest.php` (con `git add` previo del test
nuevo si hace falta).

## Tarea 2: Job `motores` en el CI del Xeon

Archivo: `.github/workflows/ci.yml`.

Agrega, después del job `calidad`, un job `motores` que:
- use EXACTAMENTE el mismo `runs-on` y `timeout-minutes` que `calidad` (copia esas dos líneas y el comentario);
- tenga `strategy: { fail-fast: false, matrix: { motor: [mariadb, pgsql] } }`;
- declare los servicios `mariadb` (imagen `mariadb:11`, env `MARIADB_DATABASE: pruebas`, `MARIADB_USER: pruebas`,
  `MARIADB_PASSWORD: pruebas_ci`, `MARIADB_ROOT_PASSWORD: raiz_ci`, `ports: ['3306:3306']`, health
  `healthcheck.sh --connect --innodb_initialized`) y `postgres` (imagen `postgres:17-alpine`, env `POSTGRES_DB: pruebas`,
  `POSTGRES_USER: pruebas`, `POSTGRES_PASSWORD: pruebas_ci`, `ports: ['5432:5432']`, health `pg_isready -U pruebas`),
  con `--health-interval=10s --health-timeout=5s --health-retries=10`;
- tenga `env:` `PRUEBAS_MOTOR: ${{ matrix.motor }}`, `DB_HOST: 127.0.0.1`,
  `DB_PORT: ${{ matrix.motor == 'mariadb' && '3306' || '5432' }}`, `DB_DATABASE: pruebas`, `DB_USERNAME: pruebas`,
  `DB_PASSWORD: pruebas_ci` (contraseñas de servicios efímeros de prueba, no secretos);
- repita los MISMOS dos pasos de checkout de `calidad` (panel y paquete compartido, con `persist-credentials: false` y
  el token de solo lectura), el `setup-php` con `php-version: '8.4'`, `coverage: none` y
  `extensions: mbstring, intl, fileinfo, pdo_mysql, pdo_pgsql`, el paso de dependencias, y un paso final
  `vendor/bin/pest` con `working-directory: hefesto-laravel-arcop-panel`.

Verificación: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-6 2 "python3 -c \"import yaml; w=yaml.safe_load(open('.github/workflows/ci.yml')); j=w['jobs']['motores']; assert j['runs-on']==w['jobs']['calidad']['runs-on']; assert j['strategy']['matrix']['motor']==['mariadb','pgsql']; assert set(j['services'])=={'mariadb','postgres'}; assert all(s.get('with',{}).get('persist-credentials') is False for s in j['steps'] if 'actions/checkout' in s.get('uses',''))\""`
(si el python del sistema no trae `yaml`, instala `pyyaml` con `pip install --user pyyaml` antes; dilo en el commit).

Commit: `git commit --only -- .github/workflows/ci.yml`.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l5-6 final 'vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && red-team-fuzzer --todo . && universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- Correr la suite contra MariaDB/PostgreSQL aquí (no hay motor en este entorno; lo hace el arquitecto y luego el CI).
- Cualquier otro archivo.

PLAN_LISTO
