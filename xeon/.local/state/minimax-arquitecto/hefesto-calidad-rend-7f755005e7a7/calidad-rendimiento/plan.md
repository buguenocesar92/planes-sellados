# calidad-rendimiento: N+1 y listados con 10 mil filas en el panel de hefesto-scaffold

Rama `feature/calidad-rendimiento-20261201` (worktree `~/ai-worktrees/hefesto-calidad-rend`, base `origin/develop` @ a62d497a).
Se integra después en `feature/calidad-barrido-20261201`. Zona sensible: una migración.

**Estado: criticado (Opus, objeciones aplicadas; agy sin autenticar) y calibrado el 1-dic (ver «Calibración»).**

## Reglas para el constructor (obligatorias)

- **Prohibido** exportar, modificar o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX*`, ni editar
  `~/bin/carga-segura` ni `~/.config/carga-segura.max`. La revisión busca `CARGA_MAX` en `verificacion.txt` y lo rechaza.
- Todo lo pesado (suites, PHPStan) va por `~/bin/carga-segura <nombre> -- <comando>`.
- Antes de cada comando de tests: `source .superpowers/minimax/_base/env-tests.sh` (MariaDB efímera propia del carril en
  127.0.0.1:18762; `APP_ENV=testing`; APP_KEY desechable). No crear ni leer `.env`. No usar otra base.
- Los tests de aceptación están en `.superpowers/minimax/calidad-rendimiento/aceptacion/`. Se copian **literales** a
  `tests/Feature/` (mismo nombre) con `cp`, sin cambiar una línea; la revisión los compara con `diff`. Si uno es imposible
  de cumplir, `bloqueo.md` con la salida exacta; no editarlo, no subir umbrales.
- Commits en español, sin `Co-Authored-By` ni atribución a IA, con `git -c core.fsmonitor=false commit --only -- <rutas>`.
  Nunca `git stash`, nunca `git add -A`, nunca push.
- No tocar `.githooks`, `.github/`, `composer.*`, `phpstan.neon`, `phpunit.xml`.
- Registrar cada verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-rendimiento <N|final> [--rojo] '<comando>'`.

## Diagnóstico

- `Model::preventLazyLoading(! $this->app->isProduction())` ya está en `app/Providers/AppServiceProvider.php:290`: en tests
  todo lazy load de relación lanza excepción. Falta medir lo que ese candado no ve (consultas por fila sin relación, counts).
- Listados del panel (paginación por defecto de Filament, 10 filas):
  - `app/Filament/Resources/UserResource.php:136-139`: `roles.name` (eager loading automático de Filament), búsqueda
    `LIKE` sobre `name`/`email`.
  - `app/Filament/Resources/ActivityResource.php:50-66`: `causer.name` buscable, orden por `id desc`; ordenable por
    `created_at`, **sin índice**.
  - `app/Filament/Resources/OnboardingTourResource.php:90-91`: `->counts('steps')` (withCount).
- `app/Filament/Widgets/ActividadReciente.php:59-63`: `WHERE created_at >= ? GROUP BY DATE(created_at)` sobre
  `activity_log` cada vez que vence su caché de 10 min. La migración
  `database/migrations/2026_06_02_124830_create_activity_log_table.php:11-21` solo indexa `log_name` (más los morphs):
  sin índice en `created_at` es un escaneo completo de la tabla de auditoría, la que más crece del sistema.
- Ningún test cuenta consultas por petición ni prueba con volumen (`tests/Feature/PerformanceBenchmarkTest.php` solo hace
  microbenchmarks).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son pruebas de presupuesto y un índice: no hay variación de
  comportamiento que encapsular.

## Calibración (arquitecto, 1-dic, Xeon con carga ~15, MariaDB 11 en tmpfs)

Corrida de los dos tests de aceptación sobre `origin/develop` sin cambios (copias temporales, ya borradas):

```
[10k] usuarios (GET): 3 consultas, 115 ms
[10k] usuarios (búsqueda): 6 consultas, 125 ms
[10k] auditoría (GET): 3 consultas, 89 ms
[10k] auditoría (orden por fecha): 6 consultas, 122 ms
[10k] widget actividad (caché fría): 1 consultas, 11 ms
```

`ListadosSinConsultasPorFilaTest` ya pasa en los tres listados (5 vs 60 filas, conteo igual): hoy no hay N+1. Solo
falla, como se espera, la prueba del índice (`Schema::hasIndex('activity_log', ['created_at'])` da falso). Por eso la
Tarea 1 tiene un único rojo verdadero: el índice. Las pruebas de listados son de **regresión** y entran en verde.

Umbrales fijados en el test: `CONSULTAS_MAXIMAS_POR_MEDICION = 15` (2,5 × el máximo medido) y
`MILISEGUNDOS_MAXIMOS_POR_MEDICION = 1_500` (unas 12 × el máximo medido, que deja margen para el runner de GitHub y
para el Xeon con carga). Los 8 avisos de la corrida son de phpdotenv (el worktree no tiene `.env`), no de los tests.

## Tarea 1: los listados no hacen consultas por fila, e índice de fecha en la auditoría

Archivos:
- Nueva migración `database/migrations/2026_12_01_120000_agregar_indice_de_fecha_a_activity_log.php`.
- `tests/Feature/ListadosSinConsultasPorFilaTest.php` (copia literal).

Las tres pruebas de listados son de cobertura (se espera verde con el código actual); la cuarta exige el índice y
está en rojo hasta la migración. Si algún listado crece en consultas con los datos, es un N+1 real: corregirlo en su
Resource (`->modifyQueryUsing(fn ($q) => $q->with(...))` o `->counts()`), sin tocar el test, y explicarlo en el commit.

Contrato de la migración (portable MariaDB/PostgreSQL/SQLite, misma conexión y tabla que la del paquete; activitylog
4.12.3 resuelve `table_name=activity_log` y `database_connection=null` desde su config fusionada):
```php
return new class extends Migration
{
    public function up(): void
    {
        Schema::connection(config('activitylog.database_connection'))
            ->table(config('activitylog.table_name'), function (Blueprint $table): void {
                $table->index('created_at', 'activity_log_created_at_index');
            });
    }

    public function down(): void
    {
        Schema::connection(config('activitylog.database_connection'))
            ->table(config('activitylog.table_name'), function (Blueprint $table): void {
                $table->dropIndex('activity_log_created_at_index');
            });
    }
};
```
Con un docblock corto del porqué (filtro de 14 días del widget `ActividadReciente` y orden por fecha del visor).

Verificación:
```bash
source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cr-t1 -- php artisan test --compact tests/Feature/ListadosSinConsultasPorFilaTest.php
```
Primero con `--rojo` antes de la migración (falla solo la prueba del índice), después en verde: 4 pruebas.
Además en verde, por `carga-segura` y con el entorno del carril:
`bash -c 'php artisan migrate:fresh --force && php artisan migrate:rollback --step=1 --force && php artisan migrate --force'`
(comprueba que `down()` funciona) y `tests/Feature/MigracionesPortablesTest.php`.

## Tarea 2: presupuesto de los listados con 10 mil filas

Archivos: `tests/Feature/ListadosConDiezMilFilasTest.php` (copia literal). Prueba de cobertura y medición: se espera
verde con la Tarea 1 hecha. Umbrales calibrados por el arquitecto antes de sellar (ver «Calibración»). Si falla por
umbral, `bloqueo.md` con las líneas `[10k]`; no subir umbrales.

Verificación:
```bash
source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cr-t2 -- php artisan test --compact tests/Feature/ListadosConDiezMilFilasTest.php
```
Verde: 5 pruebas. Las líneas `[10k] …` (consultas y ms por medición) tienen que quedar en `verificacion.txt`.

## Tarea final: verificación completa

Registrar con `verificar.sh calidad-rendimiento final`:
1. `bash -c 'for f in ListadosSinConsultasPorFilaTest ListadosConDiezMilFilasTest; do diff -q .superpowers/minimax/calidad-rendimiento/aceptacion/$f.php tests/Feature/$f.php || exit 1; done'` (exit 0).
2. `~/bin/carga-segura cr-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (exit 0).
3. `bash -c 'source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cr-suite -- php artisan test --compact'` (exit 0).
4. `./vendor/bin/pint --test` sobre los archivos tocados (exit 0).
5. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (exit 0).
6. `git -c core.fsmonitor=false status --porcelain` limpio (salvo `.superpowers/`, ignorado).

## Fuera de alcance

- Índices en `users.name`/`users.created_at` y `activity_log.event`: sin consulta medida que los necesite.
- LCP/INP en navegador: van en `calidad-a11y` (mismo stack de Playwright).
- Cambios de paginación o de columnas visibles de los listados.
- Push, PR y otros repos.

PLAN_LISTO
