# Plan req-nucleo: núcleo de dominio del módulo `requerimientos` (carril R2)

Spec: `docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md` (commit e73e8a7). Rama `feature/req-nucleo`
desde `feature/requerimientos-spec`. Worktree: `/home/cesar/ai-worktrees/hefesto-req-nucleo`.

## Diagnóstico

- No existe `presets/modulos/` en develop. El diseño de `scaffold import`
  (`git show feature/scaffold-import:docs/superpowers/specs/2026-11-26-scaffold-import-design.md`, tabla §2) fija el
  layout de un módulo: `presets/modulos/<slug>/database/migrations/<NNNN>_create_<tabla>_table.php` en orden
  topológico por FK, sin `preset.json` (así `Registro::desdeDirectorio` lo ignora). `presets/` ya está fuera de los
  proyectos generados (`presets/completo/preset.json`, «exclusiones ancladas … `presets/`»). Su `manifest.json` exige
  `generador: "scaffold-import/1"` y `modulo.ir.json`: es para módulos **importados**, no para uno escrito a mano;
  la compatibilidad con `module verify` queda fuera de alcance (ver al final).
- `phpstan.neon:31-37` analiza **todo** `presets/` a nivel 8: el código del módulo bajo
  `presets/modulos/requerimientos/src` y sus migraciones entran al análisis sin tocar la configuración.
- `phpunit.xml:8-19`: la suite `Generador` (`tests/Generador`) no viaja a los proyectos generados. Ahí van los tests
  del módulo: `tests/Generador/Modulos/Requerimientos/`. `tests/Pest.php:16-17` ya los extiende con `Tests\TestCase`.
  `Tests\TestCase` no trae `RefreshDatabase` (`tests/TestCase.php`).
- `RefreshDatabase` migra antes de que un `beforeEach` pueda registrar el módulo, así que los tests del módulo usan su
  propio arranque (`Arranque::preparar()`): registra el autoload PSR-4 del módulo en el `ClassLoader` de Composer,
  registra el provider, corre `migrate:fresh` con las rutas del proyecto **y** del módulo cuando falta la tabla
  `req_requerimientos`, y aísla cada test en una transacción que se revierte.
- `tests/Feature/MigracionesPortablesTest.php:30-115`: patrón de portabilidad (conexiones `portabilidad_mariadb` /
  `portabilidad_pgsql` armadas desde `PORTABILIDAD_*`, base que termina en `_test`, `migrate:fresh` + `migrate:reset`,
  prohibido `DB::statement` sin preguntar por el motor). Solo mira `database/migrations`: el módulo necesita su propia
  versión con `--path`.
- Cifrado: `Hefesto\Shared\Casts\EncryptedSeguro` (`vendor/hefesto/laravel-shared/src/Casts/EncryptedSeguro.php`).
- Roles: `App\Models\User` usa `Spatie\Permission\Traits\HasRoles` (`app/Models/User.php:18-28`). Permisos Shield v4 en
  snake con `_` (`config/filament-shield.php:57-58`): `view_any_requerimiento`, `create_requerimiento`,
  `update_requerimiento`. Patrón de policy: `app/Policies/OnboardingProgressPolicy.php`. Usuarios con `id()` entero
  (`database/migrations/0001_01_01_000000_create_users_table.php:15`).
- Step-up MFA: no existe gate en la app; el diseño de import fija `Gate::allows('step-up-mfa')`, que sin gate definido
  niega (falla cerrado). Se usa igual.
- Máquina de estados: formato `hefesto.statemachine/v1` (`git show feature/sm-contrato:schemas/statemachine/statemachine.schema.json`)
  y semántica de validación (`git show feature/sm-contrato:docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md`,
  líneas 60-90): orden `unknown_transition`, `invalid_from`, `role_denied` (`allowedRoles` vacío = cualquiera),
  `step_up_required`, `reason_required` (motivo recortado < 10 caracteres o null), `guard_failed` (`detail` = campo de
  la primera condición que falla). `gt/gte/lt/lte` exigen números en ambos lados (`"5"` no es número); `eq/ne`
  comparan numéricamente si ambos son números, si no igualdad estricta; clave ausente → `eq` falla, `ne` se cumple;
  `in` exige lista; `present` = clave existe y no es null. Máquina mal formada → excepción, nunca `ok:false`.
  Los fixtures `conformance.json` (21 casos) e `invalid-machines.json` (11) son la autoridad. El validador PHP oficial
  (`sm-php`, otra sesión) solo tiene diseño: este carril implementa un adaptador mínimo detrás de una interfaz para
  reemplazarlo después sin tocar el dominio.
- v1 no tiene plazos: el vencimiento de 24 h usa un campo calculado (`regularizacion_vencida`) en el payload y un
  comando programado que ejecuta `vencer` como `sistema`.
- Entorno de verificación: el PHP del host no tiene `pdo_pgsql`. `.superpowers/minimax/req-nucleo/pest.sh` corre Pest
  dentro de `hefesto-scaffold-app:release-20261122` (PHP 8.5 con `pdo_mysql` y `pdo_pgsql`) contra MariaDB 11
  (`127.0.0.1:33611`) y PostgreSQL 17 (`127.0.0.1:54611`) desechables, que levanta si faltan. Comprobado antes de
  sellar: `bash .superpowers/minimax/req-nucleo/pest.sh tests/Feature/MigracionesPortablesTest.php` → verde en los dos
  motores. PHPStan acotado: `.superpowers/minimax/req-nucleo/phpstan-modulo.neon` incluye `phpstan.neon` y apaga
  `reportUnmatchedIgnoredErrors` (si no, analizar una sola carpeta reporta los ignores de otras); comprobado con
  `presets/completo` → `[OK] No errors`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: **Adapter** para `ValidadorTransiciones`.
- Regla de conveniencia (`claude-arquitecto.sh patron adapter`): usar Adapter cuando se quiere usar una clase existente
  cuya interfaz no es compatible con el resto del código, o reutilizar subclases que carecen de funcionalidad común.
  Acá hay un acoplamiento probado: el dominio necesita validar transiciones hoy, y el validador oficial
  (`TransitionValidator` de `packages/hefesto-php`, carril `sm-php`) llegará con otra firma. La interfaz
  `ValidadorTransiciones` aísla al dominio; hoy la implementa `ValidadorMaquinaJson` y mañana un adaptador sobre
  `TransitionValidator`, sin tocar `RequerimientoTransiciones` ni los tests de dominio.
- Enlace oficial: https://refactoring.guru/design-patterns/adapter
- Nada más: el resto son servicios y modelos Eloquent planos. No introducir Strategy, Factory ni Repository.

## Reglas para el constructor (todas las tareas)

- Namespace del módulo: `Hefesto\Modulos\Requerimientos\` → `presets/modulos/requerimientos/src/`. Todo archivo PHP con
  `declare(strict_types=1);`. Clases `final` salvo modelos Eloquent y excepciones base.
- Los tests de este plan se copian **tal cual**. No se debilitan ni se borran. Si uno es imposible, se escribe
  `bloqueo.md` con el motivo.
- Cada tarea registra su verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-nucleo <N> '<comando>'` y su rojo
  previo con `--rojo`. Commit local por tarea con `git commit --only -- <rutas>` (mensaje en español, sin atribución a
  IA). Nada de push.
- No tocar `composer.json`, `phpunit.xml`, `phpstan.neon`, `tests/Pest.php` ni nada fuera de
  `presets/modulos/requerimientos/` y `tests/Generador/Modulos/Requerimientos/` (salvo lo que cada tarea nombre).
- No modificar `.superpowers/minimax/req-nucleo/pest.sh` ni `phpstan-modulo.neon` ni nada de `~/.claude/skills`.

## Tarea 1: árbol del módulo, migraciones portables y arranque de tests

Archivos:
- `presets/modulos/requerimientos/README.md` (qué es, layout, cómo se prueba, que `module add` y el manifiesto quedan
  pendientes).
- `presets/modulos/requerimientos/config/requerimientos.php`: `return ['emergencia_horas' => 24, 'motivo_minimo' => 10];`
- `presets/modulos/requerimientos/src/RequerimientosServiceProvider.php` (en esta tarea: `register()` hace
  `mergeConfigFrom` de ese config con clave `requerimientos`; sin `loadMigrationsFrom`: en un proyecto las migraciones
  se copian a `database/migrations`).
- Migraciones en `presets/modulos/requerimientos/database/migrations/` (clases anónimas, `Schema::create` /
  `Schema::dropIfExists`, sin `->after()`, sin `enum()`, sin SQL crudo; estados y enums como `string`):
  - `0001_create_req_correlativos_table.php`: `id()`, `string('tenant_id', 64)`, `unsignedSmallInteger('anio')`,
    `unsignedInteger('ultimo')->default(0)`, `timestamps()`, `unique(['tenant_id', 'anio'])`.
  - `0002_create_req_requerimientos_table.php`: `id()`, `string('tenant_id', 64)->index()`, `string('codigo', 16)`,
    `string('departamento', 80)`, `foreignId('solicitante_id')->constrained('users')`, `string('sistema_destino', 80)`,
    `string('canal_origen', 30)`, `string('estado', 40)->index()`, `text('descripcion_original')`,
    `text('descripcion_anonimizada')->nullable()`, `json('especificacion_json')->nullable()`,
    `longText('borrador_tsp')->nullable()`, `string('version_actual', 10)->nullable()`,
    `char('hash_integridad_sha256', 64)->nullable()`, `timestamp('aprobado_en')->nullable()`,
    `boolean('es_emergencia')->default(false)`, `timestamp('fecha_limite_regularizacion')->nullable()->index()`,
    `timestamps()`, `unique(['tenant_id', 'codigo'])`.
  - `0003_create_req_versiones_table.php`: `id()`, `foreignId('requerimiento_id')->constrained('req_requerimientos')`,
    `string('version', 10)`, `json('snapshot_json')`, `char('sha256', 64)`, `string('motivo', 500)->nullable()`,
    `foreignId('autor_id')->nullable()->constrained('users')`, `timestamp('creado_en')`,
    `unique(['requerimiento_id', 'version'])`.
  - `0004_create_req_clarificaciones_table.php`: `id()`, `foreignId('requerimiento_id')->constrained('req_requerimientos')`,
    `string('eje_tecnico', 40)`, `text('pregunta')`, `string('tipo', 10)`, `json('opciones_json')->nullable()`,
    `boolean('bloqueante')->default(true)`, `text('respuesta')->nullable()`,
    `foreignId('respondido_por')->nullable()->constrained('users')`, `timestamp('respondido_en')->nullable()`,
    `timestamps()`.
  - `0005_create_req_trazas_table.php`: `id()`, `foreignId('requerimiento_id')->constrained('req_requerimientos')`,
    `string('github_repo', 140)`, `string('github_branch', 200)->nullable()`,
    `unsignedInteger('github_pr_number')->nullable()`, `char('commit_sha', 40)->nullable()`,
    `string('audit_lote_id', 64)->nullable()`, `string('estado_ci', 30)->nullable()`,
    `timestamp('sincronizado_en')->nullable()`, `timestamps()`.
  - `0006_create_req_eventos_table.php`: `id()`, `foreignId('requerimiento_id')->constrained('req_requerimientos')`,
    `string('transicion', 40)`, `string('estado_desde', 40)`, `string('estado_hasta', 40)`,
    `foreignId('actor_id')->nullable()->constrained('users')`, `json('roles')`, `string('motivo', 500)->nullable()`,
    `char('ip_hash', 64)->nullable()`, `timestamp('ocurrido_en')`.
- `tests/Generador/Modulos/Requerimientos/Arranque.php`:

```php
<?php

declare(strict_types=1);

namespace Tests\Generador\Modulos\Requerimientos;

use Composer\Autoload\ClassLoader;
use Hefesto\Modulos\Requerimientos\RequerimientosServiceProvider;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

/**
 * Prepara el módulo para un test: autoload, provider, tablas y una transacción
 * que se revierte al terminar. RefreshDatabase no sirve acá porque migra antes
 * de que el test pueda registrar el módulo.
 */
final class Arranque
{
    public const RUTA_MODULO = 'presets/modulos/requerimientos';

    public const RUTA_MIGRACIONES = self::RUTA_MODULO.'/database/migrations';

    private static bool $autoload = false;

    public static function registrarAutoload(): void
    {
        if (self::$autoload) {
            return;
        }
        /** @var ClassLoader $loader */
        $loader = require base_path('vendor/autoload.php');
        $loader->addPsr4('Hefesto\\Modulos\\Requerimientos\\', base_path(self::RUTA_MODULO.'/src/'));
        self::$autoload = true;
    }

    public static function preparar(): void
    {
        self::registrarAutoload();
        app()->register(RequerimientosServiceProvider::class);

        if (! Schema::hasTable('req_requerimientos')) {
            $codigo = Artisan::call('migrate:fresh', [
                '--path' => ['database/migrations', self::RUTA_MIGRACIONES],
                '--force' => true,
            ]);
            if ($codigo !== 0) {
                throw new \RuntimeException('migrate:fresh con el módulo falló: '.Artisan::output());
            }
        }

        DB::beginTransaction();
        test()->beforeApplicationDestroyed(function (): void {
            while (DB::transactionLevel() > 0) {
                DB::rollBack();
            }
        });
    }
}
```

Test `tests/Generador/Modulos/Requerimientos/MigracionesDelModuloTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Tests\Generador\Modulos\Requerimientos\Arranque;

const TABLAS_DEL_MODULO = ['req_correlativos', 'req_requerimientos', 'req_versiones', 'req_clarificaciones', 'req_trazas', 'req_eventos'];

const MOTORES_DEL_MODULO = [
    'MariaDB' => ['req_portabilidad_mariadb', 'mariadb', 'PORTABILIDAD_MARIADB', '3306'],
    'PostgreSQL' => ['req_portabilidad_pgsql', 'pgsql', 'PORTABILIDAD_PGSQL', '5432'],
];

function conexionDelModulo(string $motor): ?string
{
    [$conexion, $driver, $prefijo, $puerto] = MOTORES_DEL_MODULO[$motor];
    $host = getenv($prefijo.'_HOST');
    if (! is_string($host) || $host === '') {
        return null;
    }
    $leer = fn (string $clave, string $porDefecto): string => is_string(getenv($prefijo.'_'.$clave)) && getenv($prefijo.'_'.$clave) !== '' ? (string) getenv($prefijo.'_'.$clave) : $porDefecto;
    config()->set("database.connections.{$conexion}", array_filter([
        'driver' => $driver,
        'host' => $host,
        'port' => $leer('PORT', $puerto),
        'database' => $leer('DATABASE', 'sistema_portabilidad_test'),
        'username' => $leer('USERNAME', 'sistema'),
        'password' => $leer('PASSWORD', ''),
        'charset' => $driver === 'pgsql' ? 'utf8' : 'utf8mb4',
        'collation' => $driver === 'pgsql' ? null : 'utf8mb4_unicode_ci',
        'prefix' => '',
        'search_path' => $driver === 'pgsql' ? 'public' : null,
    ], fn ($v) => $v !== null));

    return $conexion;
}

/**
 * Tablas de la base (MariaDB) o del esquema (PostgreSQL) de ESA conexión, sin calificar.
 * getTableListing() sin esquema lista en MariaDB todas las bases visibles para el usuario
 * (MySqlGrammar::compileTables(null)), y la suite deja las req_* en sistema_test.
 *
 * @return list<string>
 */
function tablasDeLaConexion(string $conexion): array
{
    $c = DB::connection($conexion);
    $esquema = $c->getDriverName() === 'pgsql' ? 'public' : $c->getDatabaseName();

    return array_values($c->getSchemaBuilder()->getTableListing($esquema, false));
}

it('crea las seis tablas del módulo en la base de la suite', function () {
    Arranque::preparar();

    foreach (TABLAS_DEL_MODULO as $tabla) {
        expect(Schema::hasTable($tabla))->toBeTrue("Falta la tabla {$tabla}");
    }
    expect(Schema::hasColumns('req_requerimientos', [
        'tenant_id', 'codigo', 'departamento', 'solicitante_id', 'sistema_destino', 'canal_origen', 'estado',
        'descripcion_original', 'descripcion_anonimizada', 'especificacion_json', 'borrador_tsp', 'version_actual',
        'hash_integridad_sha256', 'aprobado_en', 'es_emergencia', 'fecha_limite_regularizacion',
    ]))->toBeTrue();
});

it('las migraciones del módulo corren y se revierten en el motor', function (string $motor) {
    Arranque::registrarAutoload();
    $conexion = conexionDelModulo($motor);
    if ($conexion === null) {
        expect(true)->toBeTrue();
        test()->markTestSkipped("Sin host para {$motor} (PORTABILIDAD_*_HOST).");
    }
    $base = (string) config("database.connections.{$conexion}.database");
    expect(str_ends_with($base, '_test'))->toBeTrue("La base {$base} no termina en _test.");

    try {
        expect(Artisan::call('migrate:fresh', [
            '--database' => $conexion,
            '--path' => ['database/migrations', Arranque::RUTA_MIGRACIONES],
            '--force' => true,
        ]))->toBe(0, Artisan::output());

        $tablas = tablasDeLaConexion($conexion);
        foreach (TABLAS_DEL_MODULO as $tabla) {
            expect($tablas)->toContain($tabla);
        }

        expect(Artisan::call('migrate:reset', [
            '--database' => $conexion,
            '--path' => Arranque::RUTA_MIGRACIONES,
            '--force' => true,
        ]))->toBe(0, Artisan::output());

        $quedan = array_values(array_intersect(TABLAS_DEL_MODULO, tablasDeLaConexion($conexion)));
        expect($quedan)->toBe([])
            ->and(tablasDeLaConexion($conexion))->toContain('users'); // reset del módulo no toca las del proyecto
    } finally {
        DB::purge($conexion);
    }
})->with(array_keys(MOTORES_DEL_MODULO));

it('ninguna migración del módulo usa SQL crudo, enum() ni after()', function () {
    $archivos = glob(base_path(Arranque::RUTA_MIGRACIONES.'/*.php')) ?: [];
    expect($archivos)->toHaveCount(6);
    foreach ($archivos as $archivo) {
        $codigo = (string) file_get_contents($archivo);
        expect(preg_match('/DB::(statement|unprepared)\s*\(|->enum\(|->after\(/', $codigo))
            ->toBe(0, basename($archivo).' usa una construcción atada a un motor');
        expect(preg_match('/^\d{4}_create_req_[a-z_]+_table\.php$/', basename($archivo)))->toBe(1);
    }
});
```

Verificación (desde la raíz del worktree):
1. `bash .superpowers/minimax/req-nucleo/pest.sh tests/Generador/Modulos/Requerimientos/MigracionesDelModuloTest.php`
   → `Tests: 4 passed` (los dos motores verdes, ningún `skipped`).

Criterios: las 6 tablas en MariaDB 11 y PostgreSQL 17; `migrate:reset --path` del módulo no deja tablas `req_`.

## Tarea 2: modelos, enums, aislamiento por tenant y correlativo `REQ-YYYY-NNNN`

Archivos (todos bajo `presets/modulos/requerimientos/src/`):
- `Enums/EstadoRequerimiento.php` (`string`-backed): `Borrador='borrador'`, `EnClarificacion='en_clarificacion'`,
  `AprobadoSolicitante='aprobado_solicitante'`, `EnConstruccion='en_construccion'`,
  `DesplegadoAuditado='desplegado_auditado'`, `EmergenciaFastTrack='emergencia_fast_track'`,
  `RegularizacionVencida='regularizacion_vencida'`.
- `Enums/CanalOrigen.php`: `PortalWeb='portal_web'`, `WhatsappEstructurado='whatsapp_estructurado'`,
  `EmergenciaOperativa='emergencia_operativa'`.
- `Enums/EjeTecnico.php`: `ColisionDatos='colision_datos'`, `Rbac='rbac'`, `Auditoria='auditoria'`,
  `Privacidad21719='privacidad_21719'`, `CriterioAceptacion='criterio_aceptacion'`.
- `Enums/TipoPregunta.php`: `Opcion='opcion'`, `Texto='texto'`.
- `Tenancy/ResolutorDeTenant.php`: `interface ResolutorDeTenant { public function tenantActual(): ?string; }`.
- `Tenancy/TenantDesdeUsuario.php`: implementa la interfaz leyendo `auth()->user()?->getAttribute('tenant_id')`;
  devuelve `null` si no hay usuario o el valor no es un string no vacío.
- `Tenancy/TenantScope.php` (`Illuminate\Database\Eloquent\Scope`): sin tenant → `whereRaw('1 = 0')` (falla cerrado);
  con tenant → `where($model->qualifyColumn('tenant_id'), $tenant)`.
- `Tenancy/TenantNoResuelto.php` (`RuntimeException`).
- `Excepciones/RegistroInmutable.php` (`RuntimeException`).
- `Models/Requerimiento.php` (tabla `req_requerimientos`): `$guarded = ['id']`; casts:
  `estado` → `EstadoRequerimiento`, `canal_origen` → `CanalOrigen`, `descripcion_original` → `EncryptedSeguro::class`,
  `especificacion_json` → `array`, `es_emergencia` → `boolean`, `aprobado_en` y `fecha_limite_regularizacion` →
  `datetime`. `booted()`: `static::addGlobalScope(new TenantScope)`; `creating`: si `tenant_id` vacío lo toma de
  `ResolutorDeTenant`, si sigue vacío lanza `TenantNoResuelto`; si `codigo` vacío lo pide a `GeneradorDeCodigo`; si
  `estado` vacío pone `Borrador`. `deleting` lanza `RegistroInmutable` (no hay borrado). Relaciones: `versiones()`,
  `clarificaciones()`, `trazas()`, `eventos()` (`HasMany`, ordenadas por `id`), `solicitante()` (`BelongsTo` al modelo
  de `config('auth.providers.users.model')`). Scope local `porVencer(int $horas = 24)`: estado `EmergenciaFastTrack`
  y `fecha_limite_regularizacion` entre ahora y ahora + `$horas`.
- `Models/RequerimientoVersion.php` (tabla `req_versiones`, `$timestamps = false`, casts `snapshot_json` → `array`,
  `creado_en` → `datetime`): `updating` y `deleting` lanzan `RegistroInmutable`. Global scope
  `fn (Builder $q) => $q->whereHas('requerimiento')` (hereda el aislamiento del padre).
- `Models/RequerimientoClarificacion.php` (tabla `req_clarificaciones`, casts `eje_tecnico` → `EjeTecnico`,
  `tipo` → `TipoPregunta`, `opciones_json` → `array`, `bloqueante` → `boolean`, `respondido_en` → `datetime`),
  mismo global scope `whereHas('requerimiento')`.
- `Models/RequerimientoTraza.php` (tabla `req_trazas`, `sincronizado_en` → `datetime`), mismo global scope.
- `Models/RequerimientoEvento.php` (tabla `req_eventos`, `$timestamps = false`, casts `roles` → `array`,
  `ocurrido_en` → `datetime`): `updating` y `deleting` lanzan `RegistroInmutable`; mismo global scope.
- `Codigos/GeneradorDeCodigo.php`: `public function siguiente(string $tenantId, \DateTimeInterface $fecha): string`.
  Dentro de `DB::transaction`: `lockForUpdate()` sobre la fila `(tenant_id, anio)` de `req_correlativos`; si no existe
  la inserta con `ultimo = 0` (si choca por la unique, vuelve a leer con lock) y luego incrementa. Devuelve
  `sprintf('REQ-%04d-%04d', $anio, $n)`.
- `RequerimientosServiceProvider::register()`: `singleton(ResolutorDeTenant::class, TenantDesdeUsuario::class)` solo si
  no está ya ligado (`bindIf`).

Test `tests/Generador/Modulos/Requerimientos/ModelosYTenantTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Requerimientos\Codigos\GeneradorDeCodigo;
use Hefesto\Modulos\Requerimientos\Enums\EstadoRequerimiento;
use Hefesto\Modulos\Requerimientos\Excepciones\RegistroInmutable;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoClarificacion;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoEvento;
use Hefesto\Modulos\Requerimientos\Tenancy\ResolutorDeTenant;
use Hefesto\Modulos\Requerimientos\Tenancy\TenantNoResuelto;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Requerimientos\Arranque;

function tenantDePrueba(?string $tenant): void
{
    app()->instance(ResolutorDeTenant::class, new class($tenant) implements ResolutorDeTenant
    {
        public function __construct(private ?string $tenant) {}

        public function tenantActual(): ?string
        {
            return $this->tenant;
        }
    });
}

function nuevoRequerimiento(User $solicitante, array $extra = []): Requerimiento
{
    return Requerimiento::create(array_merge([
        'departamento' => 'Rentas',
        'solicitante_id' => $solicitante->id,
        'sistema_destino' => 'venta-puestos',
        'canal_origen' => 'portal_web',
        'descripcion_original' => 'Bloquear ocho puestos por error de conteo',
    ], $extra));
}

beforeEach(function () {
    Arranque::preparar();
    Carbon::setTestNow('2026-11-26 10:00:00');
    $this->usuario = User::factory()->create();
});

afterEach(fn () => Carbon::setTestNow());

it('asigna tenant, código correlativo y estado inicial al crear', function () {
    tenantDePrueba('muni-a');
    $primero = nuevoRequerimiento($this->usuario);
    $segundo = nuevoRequerimiento($this->usuario);

    expect($primero->tenant_id)->toBe('muni-a')
        ->and($primero->codigo)->toBe('REQ-2026-0001')
        ->and($segundo->codigo)->toBe('REQ-2026-0002')
        ->and($primero->estado)->toBe(EstadoRequerimiento::Borrador);
});

it('el correlativo es independiente por tenant y se reinicia cada año', function () {
    tenantDePrueba('muni-a');
    nuevoRequerimiento($this->usuario);
    tenantDePrueba('cliente-b');
    expect(nuevoRequerimiento($this->usuario)->codigo)->toBe('REQ-2026-0001');

    Carbon::setTestNow('2027-01-02 09:00:00');
    tenantDePrueba('muni-a');
    expect(nuevoRequerimiento($this->usuario)->codigo)->toBe('REQ-2027-0001');
});

it('el correlativo toma la fila con bloqueo de escritura', function () {
    $sql = [];
    DB::listen(function ($consulta) use (&$sql) {
        $sql[] = strtolower($consulta->sql);
    });
    app(GeneradorDeCodigo::class)->siguiente('muni-a', now());

    expect(collect($sql)->contains(fn (string $s) => str_contains($s, 'req_correlativos') && str_contains($s, 'for update')))
        ->toBeTrue('El correlativo no usa SELECT ... FOR UPDATE');
});

it('sin tenant no se puede crear un requerimiento', function () {
    tenantDePrueba(null);
    nuevoRequerimiento($this->usuario);
})->throws(TenantNoResuelto::class);

it('un tenant no ve ni encuentra por id los requerimientos de otro (IDOR)', function () {
    tenantDePrueba('muni-a');
    $ajeno = nuevoRequerimiento($this->usuario);
    $ajeno->clarificaciones()->create([
        'eje_tecnico' => 'rbac', 'pregunta' => '¿Quién revierte?', 'tipo' => 'texto', 'bloqueante' => true,
    ]);

    tenantDePrueba('cliente-b');
    expect(Requerimiento::find($ajeno->id))->toBeNull()
        ->and(Requerimiento::query()->count())->toBe(0)
        ->and(RequerimientoClarificacion::query()->count())->toBe(0);

    tenantDePrueba(null);
    expect(Requerimiento::query()->count())->toBe(0);
});

it('la descripción original se guarda cifrada', function () {
    tenantDePrueba('muni-a');
    $r = nuevoRequerimiento($this->usuario);
    $crudo = (string) DB::table('req_requerimientos')->where('id', $r->id)->value('descripcion_original');

    expect($crudo)->not->toContain('Bloquear ocho puestos')
        ->and($r->fresh()->descripcion_original)->toBe('Bloquear ocho puestos por error de conteo');
});

it('no se borra un requerimiento ni se edita un evento de la bitácora', function () {
    tenantDePrueba('muni-a');
    $r = nuevoRequerimiento($this->usuario);
    $evento = RequerimientoEvento::create([
        'requerimiento_id' => $r->id, 'transicion' => 'analizar', 'estado_desde' => 'borrador',
        'estado_hasta' => 'en_clarificacion', 'actor_id' => $this->usuario->id, 'roles' => ['jefatura'],
        'ocurrido_en' => now(),
    ]);

    expect(fn () => $r->delete())->toThrow(RegistroInmutable::class)
        ->and(fn () => $evento->update(['motivo' => 'otra cosa']))->toThrow(RegistroInmutable::class)
        ->and(fn () => $evento->delete())->toThrow(RegistroInmutable::class);
});

it('porVencer lista solo emergencias que vencen dentro del plazo', function () {
    tenantDePrueba('muni-a');
    $pronto = nuevoRequerimiento($this->usuario, ['estado' => 'emergencia_fast_track', 'es_emergencia' => true, 'fecha_limite_regularizacion' => now()->addHours(3)]);
    nuevoRequerimiento($this->usuario, ['estado' => 'emergencia_fast_track', 'es_emergencia' => true, 'fecha_limite_regularizacion' => now()->addHours(30)]);
    nuevoRequerimiento($this->usuario);

    expect(Requerimiento::query()->porVencer()->pluck('id')->all())->toBe([$pronto->id]);
});
```

Verificación:
1. `bash .superpowers/minimax/req-nucleo/pest.sh tests/Generador/Modulos/Requerimientos/ModelosYTenantTest.php`
   → `Tests: 8 passed`.

## Tarea 3: `ValidadorTransiciones` (Adapter) y la máquina del requerimiento

Archivos:
- `tests/Generador/Modulos/Requerimientos/fixtures/statemachine/{conformance.json,invalid-machines.json,remate_cierre.machine.json}`:
  copia **byte a byte** con `git show feature/sm-contrato:schemas/statemachine/fixtures/<archivo> > <destino>`.
- `presets/modulos/requerimientos/resources/statemachine/requerimiento.machine.json`, exactamente:

```json
{
  "format": "hefesto.statemachine/v1",
  "machine": "Requerimiento",
  "field": "estado",
  "initial": "borrador",
  "states": ["borrador", "en_clarificacion", "aprobado_solicitante", "en_construccion", "desplegado_auditado", "emergencia_fast_track", "regularizacion_vencida"],
  "final": ["desplegado_auditado"],
  "transitions": [
    {"name": "analizar", "from": ["borrador"], "to": "en_clarificacion", "allowedRoles": ["solicitante", "jefatura"], "emitEvent": "requerimiento.analizado"},
    {"name": "aprobar", "from": ["en_clarificacion"], "to": "aprobado_solicitante", "guard": [{"field": "clarificaciones_pendientes", "op": "eq", "value": 0}], "allowedRoles": ["solicitante", "jefatura"], "emitEvent": "requerimiento.aprobado"},
    {"name": "construir", "from": ["aprobado_solicitante"], "to": "en_construccion", "guard": [{"field": "hash_integridad_sha256", "op": "present"}], "allowedRoles": ["tech_lead", "devsecops"], "emitEvent": "requerimiento.en_construccion"},
    {"name": "desplegar", "from": ["en_construccion"], "to": "desplegado_auditado", "guard": [{"field": "pr_mergeado", "op": "eq", "value": true}], "allowedRoles": ["sistema", "devsecops"], "emitEvent": "requerimiento.desplegado"},
    {"name": "activar_emergencia", "from": ["borrador", "en_clarificacion"], "to": "emergencia_fast_track", "allowedRoles": ["super_admin", "administrador", "devsecops"], "requiresStepUpMfa": true, "auditReasonRequired": true, "emitEvent": "requerimiento.emergencia_activada"},
    {"name": "regularizar", "from": ["emergencia_fast_track"], "to": "aprobado_solicitante", "guard": [{"field": "regularizacion_vencida", "op": "eq", "value": false}], "allowedRoles": ["jefatura"], "emitEvent": "requerimiento.regularizado"},
    {"name": "vencer", "from": ["emergencia_fast_track"], "to": "regularizacion_vencida", "guard": [{"field": "regularizacion_vencida", "op": "eq", "value": true}], "allowedRoles": ["sistema"], "emitEvent": "requerimiento.regularizacion_vencida"},
    {"name": "regularizar_tardio", "from": ["regularizacion_vencida"], "to": "aprobado_solicitante", "allowedRoles": ["jefatura", "administrador"], "auditReasonRequired": true, "emitEvent": "requerimiento.regularizado_tardio"}
  ]
}
```

- `src/Maquina/ValidadorTransiciones.php`:
  ```php
  interface ValidadorTransiciones
  {
      /** @param array<string,mixed> $maquina  @throws MaquinaInvalida */
      public function validarMaquina(array $maquina): void;

      /**
       * @param array<string,mixed> $maquina
       * @param array<string,mixed> $payload
       * @param array{roles: list<string>, mfaFresh: bool, reason: ?string} $contexto
       * @throws MaquinaInvalida
       */
      public function validar(array $maquina, string $estado, string $accion, array $payload, array $contexto): ResultadoTransicion;
  }
  ```
- `src/Maquina/ResultadoTransicion.php`: `final readonly class` con `bool $ok`, `?string $to`, `?string $emitEvent`,
  `?string $codigo`, `?string $detalle`; constructores estáticos `exito(string $to, ?string $emitEvent)` y
  `fallo(string $codigo, ?string $detalle = null)`; `toArray()`: éxito → `['ok' => true, 'to' => …, 'emitEvent' => …]`,
  fallo → `['ok' => false, 'code' => …, 'detail' => …]`.
- `src/Maquina/MaquinaInvalida.php` (`InvalidArgumentException`).
- `src/Maquina/ValidadorMaquinaJson.php` (`final class … implements ValidadorTransiciones`): reglas del diagnóstico.
  `validarMaquina` rechaza: claves requeridas ausentes, `format` distinto, `states` con duplicados, `initial` / cada
  `final` / cada `from` / cada `to` fuera de `states`, `from` que contenga un estado final, `name` duplicado o que no
  cumpla `^[a-z][a-z0-9_]*$`, `op` fuera de la lista, `in` sin `value` lista. `validar` llama primero a
  `validarMaquina`.
- `src/Maquina/MaquinaRequerimiento.php`: `public function definicion(): array` lee y decodifica (con
  `JSON_THROW_ON_ERROR`) `dirname(__DIR__, 2).'/resources/statemachine/requerimiento.machine.json'` una sola vez.
- Provider: `bindIf(ValidadorTransiciones::class, ValidadorMaquinaJson::class)` y `singleton(MaquinaRequerimiento::class)`.

Test `tests/Generador/Modulos/Requerimientos/ValidadorTransicionesTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Maquina\MaquinaInvalida;
use Hefesto\Modulos\Requerimientos\Maquina\MaquinaRequerimiento;
use Hefesto\Modulos\Requerimientos\Maquina\ValidadorMaquinaJson;
use Hefesto\Modulos\Requerimientos\Maquina\ValidadorTransiciones;
use Tests\Generador\Modulos\Requerimientos\Arranque;

function fixtureDeMaquina(string $archivo): array
{
    return json_decode((string) file_get_contents(__DIR__.'/fixtures/statemachine/'.$archivo), true, 512, JSON_THROW_ON_ERROR);
}

beforeEach(fn () => Arranque::registrarAutoload());

it('cumple los 21 casos de conformidad del formato v1', function () {
    $maquina = fixtureDeMaquina('remate_cierre.machine.json');
    $casos = fixtureDeMaquina('conformance.json');
    expect($casos)->toHaveCount(21);

    $validador = new ValidadorMaquinaJson;
    foreach ($casos as $caso) {
        $resultado = $validador->validar($maquina, $caso['state'], $caso['action'], $caso['payload'], $caso['context']);
        expect($resultado->toArray())->toBe($caso['expect'], "Caso {$caso['name']}");
    }
});

it('rechaza las 11 máquinas inválidas con excepción, nunca con ok:false', function () {
    $invalidas = fixtureDeMaquina('invalid-machines.json');
    expect($invalidas)->toHaveCount(11);

    $validador = new ValidadorMaquinaJson;
    foreach ($invalidas as $caso) {
        expect(fn () => $validador->validarMaquina($caso['machine']))
            ->toThrow(MaquinaInvalida::class, null, "Máquina {$caso['name']}");
    }
});

it('la máquina del requerimiento es válida y declara los siete estados', function () {
    $maquina = (new MaquinaRequerimiento)->definicion();
    (new ValidadorMaquinaJson)->validarMaquina($maquina);

    expect($maquina['machine'])->toBe('Requerimiento')
        ->and($maquina['states'])->toHaveCount(7)
        ->and(array_column($maquina['transitions'], 'name'))->toBe([
            'analizar', 'aprobar', 'construir', 'desplegar', 'activar_emergencia', 'regularizar', 'vencer', 'regularizar_tardio',
        ]);
});

it('emergencia exige rol, MFA reciente y motivo, en ese orden', function () {
    $maquina = (new MaquinaRequerimiento)->definicion();
    $v = new ValidadorMaquinaJson;
    $ctx = fn (array $roles, bool $mfa, ?string $motivo) => ['roles' => $roles, 'mfaFresh' => $mfa, 'reason' => $motivo];

    expect($v->validar($maquina, 'borrador', 'activar_emergencia', [], $ctx(['jefatura'], true, 'motivo suficiente'))->codigo)->toBe('role_denied')
        ->and($v->validar($maquina, 'borrador', 'activar_emergencia', [], $ctx(['devsecops'], false, 'motivo suficiente'))->codigo)->toBe('step_up_required')
        ->and($v->validar($maquina, 'borrador', 'activar_emergencia', [], $ctx(['devsecops'], true, '  corto  '))->codigo)->toBe('reason_required')
        ->and($v->validar($maquina, 'borrador', 'activar_emergencia', [], $ctx(['devsecops'], true, 'Bloqueo urgente de puestos'))->toArray())
        ->toBe(['ok' => true, 'to' => 'emergencia_fast_track', 'emitEvent' => 'requerimiento.emergencia_activada']);
});

it('el contenedor entrega el adaptador detrás de la interfaz', function () {
    app()->register(\Hefesto\Modulos\Requerimientos\RequerimientosServiceProvider::class);
    expect(app(ValidadorTransiciones::class))->toBeInstanceOf(ValidadorMaquinaJson::class);
});
```

Verificación:
1. `bash .superpowers/minimax/req-nucleo/pest.sh tests/Generador/Modulos/Requerimientos/ValidadorTransicionesTest.php`
   → `Tests: 5 passed`.
2. `cmp <(git show feature/sm-contrato:schemas/statemachine/fixtures/conformance.json) tests/Generador/Modulos/Requerimientos/fixtures/statemachine/conformance.json && cmp <(git show feature/sm-contrato:schemas/statemachine/fixtures/invalid-machines.json) tests/Generador/Modulos/Requerimientos/fixtures/statemachine/invalid-machines.json && echo fixtures-identicos`
   → `fixtures-identicos`.

## Tarea 4: `ProbanzaRequerimientoService`: sello SHA-256, verificación y adendas

Archivos:
- `src/Probanza/ProbanzaRequerimientoService.php`:
  - `public const CAMPOS_SELLADOS = ['codigo', 'tenant_id', 'departamento', 'solicitante_id', 'sistema_destino', 'canal_origen', 'descripcion_anonimizada', 'especificacion_json', 'borrador_tsp', 'es_emergencia'];`
  - `public function snapshot(Requerimiento $r): array`: los `CAMPOS_SELLADOS` (enums como `->value`, `especificacion_json`
    bajo la clave `especificacion_json` como array o null, `solicitante_id` como int, `es_emergencia` como bool) más
    `clarificaciones`: lista ordenada por `id` de `['eje_tecnico' => string, 'pregunta' => string, 'respuesta' => ?string, 'tipo' => string]`.
    **No** incluye `descripcion_original` (cifrada y anonimizable por ARCOP) ni el estado.
  - `public static function canonico(array $datos): string`: ordena recursivamente las claves de los arreglos
    asociativos (`ksort`, `SORT_STRING`), deja las listas (`array_is_list`) en su orden, y codifica con
    `JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES | JSON_PRESERVE_ZERO_FRACTION | JSON_THROW_ON_ERROR`.
  - `public static function huella(array $datos): string` = `hash('sha256', self::canonico($datos))`.
  - `public function sellar(Requerimiento $r, ?int $autorId, ?string $motivo = null): RequerimientoVersion`: si ya
    tiene hash lanza `YaSellado`; crea la versión `1.0` con `snapshot_json`, `sha256`, `motivo`, `autor_id`,
    `creado_en = now()`; actualiza el requerimiento (`hash_integridad_sha256`, `version_actual = '1.0'`,
    `aprobado_en = now()`) dentro de `Requerimiento::sinCandado()`. Todo en una transacción.
  - `public function verificar(Requerimiento $r): bool`: `false` si no está sellado; si no, `true` solo si se cumplen
    las tres: `huella(snapshot($r->fresh()))` === hash guardado; la última versión (mayor `id`) tiene
    `sha256` === hash guardado; y `huella(version.snapshot_json)` === `version.sha256`.
  - `public function crearAdenda(Requerimiento $r, array $cambios, string $motivo, ?int $autorId): RequerimientoVersion`:
    exige sellado (si no, `NoSellado`); claves permitidas `departamento`, `sistema_destino`, `descripcion_anonimizada`,
    `especificacion_json`, `borrador_tsp` (otra clave → `InvalidArgumentException`); `motivo` recortado de al menos
    `config('requerimientos.motivo_minimo')` caracteres (si no, `InvalidArgumentException`). Nueva versión =
    mayor de `version_actual` + `.` + (menor + 1) (`1.0` → `1.1` → `1.2`). Aplica los cambios con `sinCandado`,
    recalcula snapshot y huella, crea la versión y actualiza `hash_integridad_sha256` y `version_actual`. Las versiones
    anteriores no se tocan.
- `src/Probanza/YaSellado.php`, `src/Probanza/NoSellado.php`, `src/Probanza/RequerimientoSellado.php`
  (`RuntimeException`).
- `Models/Requerimiento.php`: `public static function sinCandado(callable $fn): mixed` (bandera estática con
  `try/finally`); evento `updating`: si `getOriginal('hash_integridad_sha256') !== null`, la bandera está apagada y
  alguno de `CAMPOS_SELLADOS`, `hash_integridad_sha256`, `version_actual` o `aprobado_en` está sucio → lanza
  `RequerimientoSellado`. `estado`, `fecha_limite_regularizacion` y `updated_at` siguen editables.
- `Models/RequerimientoClarificacion.php`: evento `saving` y `deleting`: si su requerimiento está sellado → lanza
  `RequerimientoSellado`.

Test `tests/Generador/Modulos/Requerimientos/ProbanzaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Probanza\NoSellado;
use Hefesto\Modulos\Requerimientos\Probanza\ProbanzaRequerimientoService;
use Hefesto\Modulos\Requerimientos\Probanza\RequerimientoSellado;
use Hefesto\Modulos\Requerimientos\Probanza\YaSellado;
use Hefesto\Modulos\Requerimientos\Tenancy\ResolutorDeTenant;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Requerimientos\Arranque;

beforeEach(function () {
    Arranque::preparar();
    app()->instance(ResolutorDeTenant::class, new class implements ResolutorDeTenant
    {
        public function tenantActual(): ?string
        {
            return 'muni-a';
        }
    });
    $this->usuario = User::factory()->create();
    $this->probanza = app(ProbanzaRequerimientoService::class);
    $this->req = Requerimiento::create([
        'departamento' => 'Rentas', 'solicitante_id' => $this->usuario->id, 'sistema_destino' => 'venta-puestos',
        'canal_origen' => 'portal_web', 'descripcion_original' => 'Texto con datos', 'descripcion_anonimizada' => 'Texto anonimizado',
        'especificacion_json' => ['b' => 2, 'a' => ['z' => 1, 'y' => [3, 1, 2]]],
    ]);
    $this->req->clarificaciones()->create(['eje_tecnico' => 'rbac', 'pregunta' => '¿Quién revierte?', 'tipo' => 'texto', 'bloqueante' => true, 'respuesta' => 'Solo administrador']);
});

it('la forma canónica ordena claves de objetos y respeta el orden de las listas', function () {
    expect(ProbanzaRequerimientoService::canonico(['b' => 1, 'a' => ['d' => 'ñ/x', 'c' => [3, 1]], 'e' => 1.0]))
        ->toBe('{"a":{"c":[3,1],"d":"ñ/x"},"b":1,"e":1.0}')
        ->and(ProbanzaRequerimientoService::huella(['b' => 1, 'a' => 2]))
        ->toBe(hash('sha256', '{"a":2,"b":1}'));
});

it('sellar crea la versión 1.0 con la huella del snapshot y la deja verificable', function () {
    $version = $this->probanza->sellar($this->req, $this->usuario->id);
    $req = $this->req->fresh();

    expect($version->version)->toBe('1.0')
        ->and($req->version_actual)->toBe('1.0')
        ->and($req->hash_integridad_sha256)->toBe($version->sha256)
        ->and($version->sha256)->toBe(ProbanzaRequerimientoService::huella($this->probanza->snapshot($req)))
        ->and($version->snapshot_json)->not->toHaveKey('descripcion_original')
        ->and($version->snapshot_json['clarificaciones'][0]['respuesta'])->toBe('Solo administrador')
        ->and($this->probanza->verificar($req))->toBeTrue();
});

it('no se sella dos veces', function () {
    $this->probanza->sellar($this->req, $this->usuario->id);
    $this->probanza->sellar($this->req->fresh(), $this->usuario->id);
})->throws(YaSellado::class);

it('alterar la fila sellada por fuera rompe la verificación', function () {
    $this->probanza->sellar($this->req, $this->usuario->id);
    DB::table('req_requerimientos')->where('id', $this->req->id)->update(['descripcion_anonimizada' => 'Texto cambiado a escondidas']);

    expect($this->probanza->verificar($this->req->fresh()))->toBeFalse();
});

it('alterar el snapshot guardado de la versión rompe la verificación', function () {
    $this->probanza->sellar($this->req, $this->usuario->id);
    DB::table('req_versiones')->where('requerimiento_id', $this->req->id)
        ->update(['snapshot_json' => json_encode(['manipulado' => true])]);

    expect($this->probanza->verificar($this->req->fresh()))->toBeFalse();
});

it('Eloquent no deja editar campos sellados ni clarificaciones de un sellado', function () {
    $this->probanza->sellar($this->req, $this->usuario->id);
    $req = $this->req->fresh();

    expect(fn () => $req->update(['sistema_destino' => 'otro-sistema']))->toThrow(RequerimientoSellado::class)
        ->and(fn () => $req->clarificaciones()->first()->update(['respuesta' => 'Cualquiera']))->toThrow(RequerimientoSellado::class);

    $req->update(['estado' => 'en_construccion']);
    expect($req->fresh()->estado->value)->toBe('en_construccion');
});

it('una adenda crea la versión 1.1 sin tocar la 1.0', function () {
    $v1 = $this->probanza->sellar($this->req, $this->usuario->id);
    $v11 = $this->probanza->crearAdenda($this->req->fresh(), ['sistema_destino' => 'ferias-api'], 'Cambio de sistema destino pedido por Rentas', $this->usuario->id);
    $v12 = $this->probanza->crearAdenda($this->req->fresh(), ['borrador_tsp' => 'model X {}'], 'Se agrega el borrador del contrato', $this->usuario->id);
    $req = $this->req->fresh();

    expect($v11->version)->toBe('1.1')
        ->and($v12->version)->toBe('1.2')
        ->and($req->version_actual)->toBe('1.2')
        ->and($req->sistema_destino)->toBe('ferias-api')
        ->and($req->hash_integridad_sha256)->toBe($v12->sha256)
        ->and($v1->fresh()->sha256)->toBe($v1->sha256)
        ->and($v1->fresh()->snapshot_json['sistema_destino'])->toBe('venta-puestos')
        ->and($this->probanza->verificar($req))->toBeTrue();
});

it('una adenda exige sello previo, campos permitidos y motivo', function () {
    expect(fn () => $this->probanza->crearAdenda($this->req, ['departamento' => 'DIDECO'], 'Motivo suficientemente largo', null))
        ->toThrow(NoSellado::class);

    $this->probanza->sellar($this->req, $this->usuario->id);
    expect(fn () => $this->probanza->crearAdenda($this->req->fresh(), ['tenant_id' => 'otro'], 'Motivo suficientemente largo', null))
        ->toThrow(InvalidArgumentException::class)
        ->and(fn () => $this->probanza->crearAdenda($this->req->fresh(), ['departamento' => 'DIDECO'], ' corto ', null))
        ->toThrow(InvalidArgumentException::class);
});
```

Verificación:
1. `bash .superpowers/minimax/req-nucleo/pest.sh tests/Generador/Modulos/Requerimientos/ProbanzaTest.php`
   → `Tests: 8 passed`.

## Tarea 5: `RequerimientoTransiciones`, bitácora, emergencia de 24 h y comando programado

Archivos:
- `src/Transiciones/TransicionRechazada.php` (`RuntimeException`) con `public readonly string $codigo` y
  `public readonly ?string $detalle`; mensaje `"Transición «{$accion}» rechazada: {$codigo}"`.
- `src/Transiciones/TransicionEjecutada.php` (evento, `final readonly`): `int $requerimientoId`, `string $transicion`,
  `string $desde`, `string $hasta`, `?string $emitEvent`.
- `src/Transiciones/RequerimientoTransiciones.php`:
  - Constructor: `ValidadorTransiciones $validador`, `ProbanzaRequerimientoService $probanza`,
    `MaquinaRequerimiento $maquina`, `ResolutorDeTenant $tenants`.
  - `public function payload(Requerimiento $r): array` → `['clarificaciones_pendientes' => int` (bloqueantes con
    `respuesta` null o vacía), `'hash_integridad_sha256' => ?string`, `'pr_mergeado' => bool` (existe traza con
    `github_pr_number` no nulo y `estado_ci === 'mergeado'`), `'regularizacion_vencida' => bool` (`es_emergencia` y
    `fecha_limite_regularizacion` no nula y `<= now()`)`]`.
  - `public function ejecutar(Requerimiento $r, string $accion, Authenticatable $actor, ?string $motivo = null, ?string $ip = null): Requerimiento`:
    si `$r->tenant_id !== $this->tenants->tenantActual()` → `TransicionRechazada('tenant_denied')`. Roles =
    `$actor->getRoleNames()->values()->all()` si existe el método, si no `[]`. `mfaFresh` =
    `Gate::forUser($actor)->allows('step-up-mfa')`. Delega en `aplicar()`.
  - `public function ejecutarComoSistema(Requerimiento $r, string $accion, ?string $motivo = null): Requerimiento`:
    roles `['sistema']`, `mfaFresh = false`, actor null, sin control de tenant (lo usa el comando).
  - `private function aplicar(...)`: dentro de `DB::transaction`, relee el requerimiento sin global scope con
    `lockForUpdate()`, valida contra el estado **releído** (`$validador->validar($maquina, $estado, $accion, $this->payload($fresco), $contexto)`);
    si falla, `TransicionRechazada($resultado->codigo, $resultado->detalle)`. Efectos según la acción:
    `aprobar`, `regularizar`, `regularizar_tardio` → `probanza->sellar()` si no está sellado (`autorId` = id del actor);
    `activar_emergencia` → `es_emergencia = true` y `fecha_limite_regularizacion = now()->addHours(config('requerimientos.emergencia_horas'))`.
    Luego `estado = $resultado->to`; crea `RequerimientoEvento` (`transicion`, `estado_desde`, `estado_hasta`,
    `actor_id`, `roles`, `motivo` recortado o null, `ip_hash` = `hash_hmac('sha256', $ip, (string) config('app.key'))`
    o null, `ocurrido_en = now()`). Tras el commit, `event(new TransicionEjecutada(...))`. Devuelve el modelo fresco.
- `src/Consola/VencerEmergencias.php`: comando `requerimientos:vencer-emergencias` (descripción: «Pasa a
  regularizacion_vencida las emergencias sin regularizar dentro del plazo»). Recorre, **sin** global scope de tenant,
  los requerimientos en `emergencia_fast_track` con `fecha_limite_regularizacion <= now()`; ejecuta
  `ejecutarComoSistema($r, 'vencer')` en cada uno; captura `TransicionRechazada` por requerimiento (lo informa y sigue);
  imprime `Vencidas: N`; sale 0.
- Provider: `commands([VencerEmergencias::class])` y
  `callAfterResolving(Schedule::class, fn (Schedule $s) => $s->command('requerimientos:vencer-emergencias')->everyFiveMinutes()->withoutOverlapping())`.

Test `tests/Generador/Modulos/Requerimientos/TransicionesTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Requerimientos\Enums\EstadoRequerimiento;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Models\RequerimientoEvento;
use Hefesto\Modulos\Requerimientos\Probanza\ProbanzaRequerimientoService;
use Hefesto\Modulos\Requerimientos\Tenancy\ResolutorDeTenant;
use Hefesto\Modulos\Requerimientos\Transiciones\RequerimientoTransiciones;
use Hefesto\Modulos\Requerimientos\Transiciones\TransicionEjecutada;
use Hefesto\Modulos\Requerimientos\Transiciones\TransicionRechazada;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Gate;
use Spatie\Permission\Models\Role;
use Tests\Generador\Modulos\Requerimientos\Arranque;

function usuarioConRol(string $rol): User
{
    Role::findOrCreate($rol, 'web');
    $u = User::factory()->create();
    $u->assignRole($rol);

    return $u;
}

function rechazoDe(callable $fn): ?string
{
    try {
        $fn();
    } catch (TransicionRechazada $e) {
        return $e->codigo;
    }

    return null;
}

beforeEach(function () {
    Arranque::preparar();
    Carbon::setTestNow('2026-11-26 10:00:00');
    $this->tenant = 'muni-a';
    app()->instance(ResolutorDeTenant::class, new class($this) implements ResolutorDeTenant
    {
        public function __construct(private object $test) {}

        public function tenantActual(): ?string
        {
            return $this->test->tenant;
        }
    });
    $this->jefatura = usuarioConRol('jefatura');
    $this->devsecops = usuarioConRol('devsecops');
    $this->transiciones = app(RequerimientoTransiciones::class);
    $this->req = Requerimiento::create([
        'departamento' => 'Rentas', 'solicitante_id' => $this->jefatura->id, 'sistema_destino' => 'venta-puestos',
        'canal_origen' => 'portal_web', 'descripcion_original' => 'Bloquear puestos', 'descripcion_anonimizada' => 'Bloquear puestos',
    ]);
});

afterEach(fn () => Carbon::setTestNow());

it('no se aprueba con clarificaciones bloqueantes pendientes', function () {
    $this->transiciones->ejecutar($this->req, 'analizar', $this->jefatura);
    $pregunta = $this->req->clarificaciones()->create(['eje_tecnico' => 'colision_datos', 'pregunta' => '¿Ventas activas?', 'tipo' => 'opcion', 'bloqueante' => true]);
    $this->req->clarificaciones()->create(['eje_tecnico' => 'auditoria', 'pregunta' => 'Opcional', 'tipo' => 'texto', 'bloqueante' => false]);

    expect(rechazoDe(fn () => $this->transiciones->ejecutar($this->req->fresh(), 'aprobar', $this->jefatura)))->toBe('guard_failed')
        ->and($this->req->fresh()->estado)->toBe(EstadoRequerimiento::EnClarificacion);

    $pregunta->update(['respuesta' => 'Omitir los puestos con venta activa']);
    $aprobado = $this->transiciones->ejecutar($this->req->fresh(), 'aprobar', $this->jefatura);

    expect($aprobado->estado)->toBe(EstadoRequerimiento::AprobadoSolicitante)
        ->and($aprobado->hash_integridad_sha256)->toHaveLength(64)
        ->and(app(ProbanzaRequerimientoService::class)->verificar($aprobado))->toBeTrue();
});

it('registra cada transición en la bitácora con actor, roles e ip anonimizada, y emite el evento', function () {
    Event::fake([TransicionEjecutada::class]);
    $this->transiciones->ejecutar($this->req, 'analizar', $this->jefatura, null, '10.0.0.7');

    $evento = RequerimientoEvento::query()->sole();
    expect($evento->transicion)->toBe('analizar')
        ->and($evento->estado_desde)->toBe('borrador')
        ->and($evento->estado_hasta)->toBe('en_clarificacion')
        ->and($evento->actor_id)->toBe($this->jefatura->id)
        ->and($evento->roles)->toBe(['jefatura'])
        ->and($evento->ip_hash)->toBe(hash_hmac('sha256', '10.0.0.7', (string) config('app.key')))
        ->and($evento->ip_hash)->not->toContain('10.0.0.7');
    Event::assertDispatched(TransicionEjecutada::class, fn (TransicionEjecutada $e) => $e->transicion === 'analizar' && $e->emitEvent === 'requerimiento.analizado');
});

it('rechaza un rol ajeno y un actor de otro tenant', function () {
    expect(rechazoDe(fn () => $this->transiciones->ejecutar($this->req, 'construir', $this->jefatura)))->toBe('invalid_from')
        ->and(rechazoDe(fn () => $this->transiciones->ejecutar($this->req, 'analizar', $this->devsecops)))->toBe('role_denied');

    $this->tenant = 'cliente-b';
    expect(rechazoDe(fn () => $this->transiciones->ejecutar($this->req, 'analizar', $this->jefatura)))->toBe('tenant_denied');
});

it('emergencia exige MFA reciente y motivo, y fija el límite a 24 horas', function () {
    expect(rechazoDe(fn () => $this->transiciones->ejecutar($this->req, 'activar_emergencia', $this->devsecops, 'Bloqueo urgente de puestos')))->toBe('step_up_required');

    Gate::define('step-up-mfa', fn (User $u) => $u->is($this->devsecops));
    expect(rechazoDe(fn () => $this->transiciones->ejecutar($this->req, 'activar_emergencia', $this->devsecops, 'corto')))->toBe('reason_required');

    $r = $this->transiciones->ejecutar($this->req, 'activar_emergencia', $this->devsecops, 'Bloqueo urgente de puestos');
    expect($r->estado)->toBe(EstadoRequerimiento::EmergenciaFastTrack)
        ->and($r->es_emergencia)->toBeTrue()
        ->and($r->fecha_limite_regularizacion->toDateTimeString())->toBe('2026-11-27 10:00:00')
        ->and(RequerimientoEvento::query()->latest('id')->first()->motivo)->toBe('Bloqueo urgente de puestos');
});

it('la jefatura regulariza dentro del plazo y queda sellado', function () {
    Gate::define('step-up-mfa', fn () => true);
    $this->transiciones->ejecutar($this->req, 'activar_emergencia', $this->devsecops, 'Bloqueo urgente de puestos');

    Carbon::setTestNow('2026-11-27 09:59:00');
    $r = $this->transiciones->ejecutar($this->req->fresh(), 'regularizar', $this->jefatura);
    expect($r->estado)->toBe(EstadoRequerimiento::AprobadoSolicitante)
        ->and($r->hash_integridad_sha256)->not->toBeNull();
});

it('el comando vence las emergencias sin regularizar y no toca las vigentes', function () {
    Gate::define('step-up-mfa', fn () => true);
    $vencida = $this->transiciones->ejecutar($this->req, 'activar_emergencia', $this->devsecops, 'Bloqueo urgente de puestos');
    Carbon::setTestNow('2026-11-27 08:00:00');
    $vigente = Requerimiento::create([
        'departamento' => 'Tránsito', 'solicitante_id' => $this->jefatura->id, 'sistema_destino' => 'licencias',
        'canal_origen' => 'emergencia_operativa', 'descripcion_original' => 'Otro', 'descripcion_anonimizada' => 'Otro',
    ]);
    $this->transiciones->ejecutar($vigente, 'activar_emergencia', $this->devsecops, 'Contención operativa urgente');

    Carbon::setTestNow('2026-11-27 10:00:01');
    $this->tenant = null; // el comando corre sin usuario: no depende del tenant de la sesión
    expect(Artisan::call('requerimientos:vencer-emergencias'))->toBe(0)
        ->and(Artisan::output())->toContain('Vencidas: 1');

    $this->tenant = 'muni-a';
    expect(Requerimiento::find($vencida->id)->estado)->toBe(EstadoRequerimiento::RegularizacionVencida)
        ->and(Requerimiento::find($vigente->id)->estado)->toBe(EstadoRequerimiento::EmergenciaFastTrack)
        ->and(RequerimientoEvento::query()->where('transicion', 'vencer')->sole()->roles)->toBe(['sistema'])
        ->and(rechazoDe(fn () => $this->transiciones->ejecutar(Requerimiento::find($vencida->id), 'regularizar', $this->jefatura)))->toBe('invalid_from');

    $tardio = $this->transiciones->ejecutar(Requerimiento::find($vencida->id), 'regularizar_tardio', $this->jefatura, 'Regularización fuera de plazo por licencia médica');
    expect($tardio->estado)->toBe(EstadoRequerimiento::AprobadoSolicitante);
});

it('el comando queda programado cada cinco minutos', function () {
    $evento = collect(app(Schedule::class)->events())
        ->first(fn ($e) => str_contains((string) $e->command, 'requerimientos:vencer-emergencias'));

    expect($evento)->not->toBeNull()
        ->and($evento->expression)->toBe('*/5 * * * *');
});

it('desplegar exige un PR mergeado registrado en las trazas', function () {
    $this->req->clarificaciones()->delete();
    $this->transiciones->ejecutar($this->req, 'analizar', $this->jefatura);
    $this->transiciones->ejecutar($this->req->fresh(), 'aprobar', $this->jefatura);
    $this->transiciones->ejecutar($this->req->fresh(), 'construir', $this->devsecops);

    expect(rechazoDe(fn () => $this->transiciones->ejecutar($this->req->fresh(), 'desplegar', $this->devsecops)))->toBe('guard_failed');

    $this->req->trazas()->create(['github_repo' => 'org/venta-puestos', 'github_pr_number' => 12, 'estado_ci' => 'mergeado']);
    expect($this->transiciones->ejecutar($this->req->fresh(), 'desplegar', $this->devsecops)->estado)
        ->toBe(EstadoRequerimiento::DesplegadoAuditado);
});
```

Verificación:
1. `bash .superpowers/minimax/req-nucleo/pest.sh tests/Generador/Modulos/Requerimientos/TransicionesTest.php`
   → `Tests: 8 passed`.

## Tarea 6: policy, provider completo, PHPStan nivel 8 y Pint

Archivos:
- `src/Policies/RequerimientoPolicy.php` (patrón `app/Policies/OnboardingProgressPolicy.php`, recibe
  `Illuminate\Foundation\Auth\User $user`):
  - `viewAny`: `can('view_any_requerimiento') || can('create_requerimiento')`.
  - `view`: mismo tenant que `ResolutorDeTenant::tenantActual()` **y** (`solicitante_id === $user->id` o
    `can('view_any_requerimiento')`).
  - `create`: `can('create_requerimiento')`.
  - `update`: mismo tenant, `can('update_requerimiento')` y `hash_integridad_sha256 === null` (lo sellado se cambia
    solo por adenda).
  - `delete`, `restore`, `forceDelete`: siempre `false`.
- Provider: `Gate::policy(Requerimiento::class, RequerimientoPolicy::class)` en `boot()`.

Test `tests/Generador/Modulos/Requerimientos/PolicyTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Hefesto\Modulos\Requerimientos\Models\Requerimiento;
use Hefesto\Modulos\Requerimientos\Probanza\ProbanzaRequerimientoService;
use Hefesto\Modulos\Requerimientos\Tenancy\ResolutorDeTenant;
use Spatie\Permission\Models\Permission;
use Tests\Generador\Modulos\Requerimientos\Arranque;

beforeEach(function () {
    Arranque::preparar();
    $this->tenant = 'muni-a';
    app()->instance(ResolutorDeTenant::class, new class($this) implements ResolutorDeTenant
    {
        public function __construct(private object $test) {}

        public function tenantActual(): ?string
        {
            return $this->test->tenant;
        }
    });
    foreach (['view_any_requerimiento', 'create_requerimiento', 'update_requerimiento'] as $p) {
        Permission::findOrCreate($p, 'web');
    }
    $this->solicitante = User::factory()->create();
    $this->solicitante->givePermissionTo('create_requerimiento', 'update_requerimiento');
    $this->otro = User::factory()->create();
    $this->otro->givePermissionTo('create_requerimiento');
    $this->triage = User::factory()->create();
    $this->triage->givePermissionTo('view_any_requerimiento');
    $this->req = Requerimiento::create([
        'departamento' => 'Rentas', 'solicitante_id' => $this->solicitante->id, 'sistema_destino' => 'venta-puestos',
        'canal_origen' => 'portal_web', 'descripcion_original' => 'x', 'descripcion_anonimizada' => 'x',
    ]);
});

it('el solicitante ve el suyo; otro solicitante no; triage ve todos los del tenant', function () {
    expect($this->solicitante->can('view', $this->req))->toBeTrue()
        ->and($this->otro->can('view', $this->req))->toBeFalse()
        ->and($this->triage->can('view', $this->req))->toBeTrue();

    $this->tenant = 'cliente-b';
    expect($this->triage->can('view', $this->req))->toBeFalse();
});

it('nadie borra y lo sellado no se edita por update', function () {
    expect($this->solicitante->can('update', $this->req))->toBeTrue()
        ->and($this->solicitante->can('delete', $this->req))->toBeFalse()
        ->and($this->triage->can('delete', $this->req))->toBeFalse();

    app(ProbanzaRequerimientoService::class)->sellar($this->req, $this->solicitante->id);
    expect($this->solicitante->can('update', $this->req->fresh()))->toBeFalse();
});

it('sin permisos no se lista ni se crea', function () {
    $nadie = User::factory()->create();
    expect($nadie->can('viewAny', Requerimiento::class))->toBeFalse()
        ->and($nadie->can('create', Requerimiento::class))->toBeFalse()
        ->and($this->otro->can('viewAny', Requerimiento::class))->toBeTrue();
});
```

Verificación:
1. `bash .superpowers/minimax/req-nucleo/pest.sh tests/Generador/Modulos/Requerimientos/PolicyTest.php` → `Tests: 3 passed`.
2. `vendor/bin/phpstan analyse -c .superpowers/minimax/req-nucleo/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos`
   → `[OK] No errors` (sin `@phpstan-ignore` ni entradas nuevas en baseline; los genéricos de Eloquent se anotan con
   PHPDoc `@property` y `@use HasFactory`/`@extends` donde haga falta).
3. `vendor/bin/pint --test presets/modulos/requerimientos tests/Generador/Modulos/Requerimientos` → sin cambios
   pendientes (correr `vendor/bin/pint <rutas>` antes).

## Verificación final (tarea `final`)

1. `bash .superpowers/minimax/req-nucleo/pest.sh tests/Generador/Modulos/Requerimientos` → `Tests: 36 passed`.
2. `bash .superpowers/minimax/req-nucleo/pest.sh tests/Feature/MigracionesPortablesTest.php tests/Generador/LosTestsDelGeneradorNoViajanTest.php`
   → verde (no se rompe nada existente que toque migraciones o la frontera del generador).
3. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → salida 0.

## Fuera de alcance

- `manifest.json` / `modulo.ir.json` y `module verify` / `module add` (carril `import-ir-contrato`, otra sesión). El
  manifiesto de import exige `generador: "scaffold-import/1"`, que no aplica a un módulo escrito a mano: se resuelve
  cuando ese carril llegue a develop.
- Generar `requerimiento.machine.json` desde `schemas/modulos/requerimiento.tsp` (carril R1) y el validador oficial
  `TransitionValidator` (carril `sm-php`): este carril deja la copia JSON y el adaptador.
- Filament, puente GitHub, API REST, portal Astro, gatekeeper Python (R3 a R6).
- Seeder de roles y permisos de Shield del módulo (R5).
- Integrar el registro del provider en proyectos generados.

PLAN_LISTO
