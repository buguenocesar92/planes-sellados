# Plan

> Crítica: Copilot ronda 1 con 10 objeciones: 9 resueltas y 1 en parte (ver sección al final). Gemini sin arnés; DeepSeek sin saldo.

**Plan `modulo-mantenciones`: dominio, migraciones e importador del MVP para el módulo `mantenciones` (ola 1, sin pantallas)**

Spec: `/home/cesar/Dev/reports/personal/specs-nucleo/2026-12-01-modulo-mantenciones-design.md` §2.2, §2.3 (M1–M20), §4.1, §4.3, §4.5, §4.6 y §10.1. Además se leyeron la revisión `revision-mantenciones-distribuidora-soporte-20261201.md` §4.1 y §6.1-12, los pedidos `pedidos-a-piezas-comunes-20261201.md` y el anexo E de PC.
Entidad: Hefesto. Worktree: `/home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones`, rama `feature/modulo-mantenciones`, sobre `origin/develop` @ `a62d497a`. Slug de verificación: `modulo-mantenciones`.

## Diagnóstico

**Base**
- El árbol está limpio y en `a62d497a` (`git status`, `git log`). El worktree tiene **`vendor/` propio** (copia del de develop), con `vendor/hefesto/laravel-shared` (trae `DecodificadorAcotado`) y `vendor/bin/phpstan`.
- Versiones (de `composer.json` y `package.json`, no de memoria):
  - PHP `^8.4` (`composer.json:15`), aunque CLAUDE.md dice que el runtime es 8.5.
  - `laravel/framework ^13.0` (`:22`), `pestphp/pest ^4.7` (`:43`), `larastan ^3.10` (`:36`).
  - `hefesto/laravel-shared ^0.1` (`:20`), bloqueado en `v0.1.0` con ref `0446d4a5` (`composer.lock:2847-2851`).
  - En npm no se toca nada.

**El molde de módulo no está en develop**
- `presets/modulos/` no existe en develop.
- `generador/Registro/Registro.php:20` se salta todo directorio sin `preset.json`, así que `presets/modulos/mantenciones/` no rompe `ContratosDePresetsTest`.
- El molde es `presets/modulos/requerimientos/` de `origin/feature/req-nucleo`. Sus tests viven en `tests/Generador/Modulos/Requerimientos/` y su `Arranque.php` hace tres cosas:
  - `addPsr4` en tiempo de ejecución;
  - `migrate:fresh --path=[database/migrations, <módulo>]`;
  - una transacción por test, que se revierte al terminar.
- `composer.json:47-52` solo autoloadea `App\` y `Database\`. Por eso el módulo se carga con `addPsr4` en los tests, igual que el molde.

**Ninguna pieza común existe en este código**
- `grep -rlE "FuenteDeDatosDelCliente|registrarTipoDeCita|CatalogoDeInventario|ArchivoEmitido|PerteneceATenant|TenantScope|Cobrable|doc_archivos"` sobre `app/`, `packages/`, `presets/`, `database/` y `config/` no encuentra nada.
- `comun` se está construyendo en otra rama: `feature/nucleo-piezas-comunes-spec` @ `d1fed650`, worktree `hefesto-piezas-comunes`.
- `importador` es solo un plan en borrador sin sellar, en `feature/nucleo-importador` @ `fd4fb4c6`.
- `agenda` no tiene plan.
- Consecuencia para esta ola: no hay modelos Eloquent con tenant, ni `CifradoCast` en modelos, ni FK hacia `cli_`, `age_` o `doc_`.

**Motor de máquinas de estado**
- `packages/hefesto-php/src/StateMachine/TransitionValidator.php:18` (`validate`) revisa en orden fijo:
  - transición desconocida, después `from` (`:26`), roles (`:30`), motivo (`:38`, `REASON_MIN_CHARS = 10` en `:13`) y guardas (`:42`).
- Formato de nombres: `Machine.php:22` exige `^[a-z][a-z0-9_]*$` para transiciones y `:24` exige `^[A-Z][A-Za-z0-9]*$` para la máquina.
- `Machine.php:188-194`: `guard`, `allowedRoles`, `auditReasonRequired` y `emitEvent` son opcionales.
- `StateMachine/` solo importa Illuminate y Filament, sin otras partes de `hefesto/php`. Fuera de `packages/` nadie lo usa (grep sin resultados).

**PHPStan**
- `phpstan.neon:5` fija nivel 8, y `:30-37` incluye `presets` en `paths`. El código de `presets/modulos/mantenciones/src` se analiza.
- Si `src/` no referencia `Hefesto\StateMachine\*`, no hace falta tocar `phpstan.neon`. Solo los tests, que no se analizan, cargan el motor.
- `tests/Generador/LosConfigDeLosPresetsEstanEnLaPlantillaTest.php:20` revisa los `config/*.php` de los presets que llaman a `env()`. El config del módulo no usará `env()`, así que no hay que tocar `.env.example`.

**Tests y entorno**
- `tests/Pest.php:16-18` aplica `TestCase` a `Feature` y `Generador`, y `phpunit.xml:16-18` declara la suite `Generador`.
- `database/migrations/0001_01_01_000000_create_users_table.php:15`: `users.id` es bigint (`$table->id()`).
- `Dockerfile:16` instala `gd`, que necesita `DecodificadorAcotado`.

**Fotos**
- En el commit bloqueado, `Hefesto\Shared\Imagen\DecodificadorAcotado::preparar(string $binario, int $maximoPixeles, int $maximoBytes = 8_388_608): ImagenPreparada{binario, extension, mime, sha256}` (`src/Imagen/DecodificadorAcotado.php:5,59`).
- Acepta solo JPEG, PNG y WebP, detectados por contenido con `finfo`, y re-codifica quitando los metadatos.

**Forma de los datos de origen (MVP)**
- `hefesto-mantenciones/lib/transfer.ts:2` (`validateTransfer`):
  - acepta el sobre `{format, version, exportedAt, state}` o el `state` suelto;
  - exige `format: 'hefesto-mantenciones'` y `schemaVersion === 1`;
  - colecciones: `customers, technicians, templates, assets, visits, incidents, audit`, con ids string únicos;
  - fotos `data:image/(jpeg|png|webp);base64,`.
- `lib/domain.ts:1` define `stages`; `:2-3` define `today` en `America/Santiago` y `addDays` a mediodía UTC.
- `lib/domain.ts:8`:
  - `text()` hace `trim().slice(0,n)` (cuenta unidades UTF-16; nosotros contaremos caracteres);
  - `num()` **rechaza** lo que no sea entero seguro entre `min` y 10 000 000. No recorta. La spec dice «truncados» solo para textos.
- `history[]` = `{date, text}`. `audit` = `{id, date, actor, action, reference, detail}`, donde `detail` trae nombres (§2.5-4).
- El seed del MVP tiene en `settings` un móvil que podría ser real. **No se usa como fixture**: todo fixture es sintético.

**Regla del Xeon (César, 2-dic-2026): «nada de carga en este xeon nunca mas todo por github solo construccion de codigo»**
- `~/bin/carga-segura` y `tools/dev/test-aislado.sh` ya no se usan en este plan (corren contenedores).
- En el Xeon solo se construye código. Pint, PHPStan nivel 8, la suite Pest completa, las migraciones sobre base y los candados del generador los corre el CI del PR (`.github/workflows/ci.yml`: Pint, PHPStan, migraciones y Pest completo con MariaDB).
- Localmente, por tarea, solo `./vendor/bin/pest <un archivo de tests/Generador/Modulos/Mantenciones>` (pruebas puras, sin base ni servicios) y `php -l`.
- **Queda solo para el CI** el test con base de datos: `MigracionesDelModuloTest.php` (Tarea 4, 33 tests, usa `Arranque::prepararBase()`/`migrarDesdeCero()`). El rojo y el verde locales de la Tarea 4 los da `MigracionesEstaticasTest.php`, un test puro que se agrega en ella (5 tests).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: las traducciones son mapas de valores en enums y el cierre es una función pura; ninguna llega a tres variantes con comportamiento distinto (detalle abajo).
- **Strategy** (https://refactoring.guru/es/design-patterns/strategy). La regla de conveniencia dice «Conveniente cuando un switch/match evalúa tipos o estados con 3 o más ramas… Con 2 ramas no conviene». Nada aquí llega a ese umbral:
  - las traducciones del MVP son mapas de valores en `match` de enums, sin comportamiento distinto por rama;
  - el importador lee un solo formato, `hefesto-mantenciones` v1.
  - El Strategy de fuentes y mapeadores pertenece a la pieza `importador`, y esta ola no lo replica.
- **State**: no aplica. Los estados de la visita y del incidente los gobierna el motor declarativo `hefesto.statemachine/v1`. El estado del equipo son dos reglas en métodos de un enum (§4.6).
- `CierreDeVisita`, `VentanaDeVisita` y `ProximaPreventiva` son funciones puras con objetos de valor. No son una jerarquía.

## Reglas para el constructor (valen en todas las tareas)

**Dónde se trabaja**
- Solo en `/home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones`. No se tocan los worktrees `-modulo-soporte`, `-modulo-distribuidora` ni `hefesto-piezas-comunes`.
- Rutas permitidas:
  - `presets/modulos/mantenciones/**`
  - `tests/Generador/Modulos/Mantenciones/**`
  - `CHANGELOG.md` (solo en el cierre)
- No se tocan `.env*`, `.githooks/`, `composer.json`, `composer.lock`, `package*.json`, `phpstan.neon`, `packages/`, `generador/`, `app/` ni otros presets.

**Qué no se construye**
- Nada de pantallas: ni Filament, ni Livewire, ni Inertia, ni Blade, ni rutas, ni controladores.
- No se crean modelos Eloquent ni se usan clases de `comun`, `clientes`, `agenda`, `documentos` ni `importador`: no existen en esta base.

**Sin instalar `vendor/`**
- El worktree ya trae `vendor/` propio (copia del de develop). Nada de `composer install`, `composer update` ni `composer require`. Los tests usan ese `vendor/` con `./vendor/bin/pest`. Si falta `vendor/` o falla por autoload: `.superpowers/minimax/modulo-mantenciones/bloqueo.md` con el error literal, y se para.

**Cómo se verifica**
- **Nada de carga en el Xeon: solo los comandos locales literales de este plan.** Sin contenedores, sin `test-aislado.sh`, sin `carga-segura`, sin Pint, sin PHPStan, sin suites ni escáneres. Un archivo de test por comando de `pest`.
- Los comandos se registran con:
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-mantenciones <N|final> [--rojo] '<comando>'`
- PHPStan y Pint los corre el CI del PR. Escribe el código con tipos completos y con el estilo de los archivos vecinos (`declare(strict_types=1)`, comillas simples, imports ordenados y usados).
- No se define ninguna variable `CARGA_MAX*` ni `TEST_AISLADO_*`.

**Datos**
- Todo dato de prueba es **sintético**: correos `@demo.invalid`, teléfonos vacíos, nombres «Cliente Uno», «Técnico Uno».
- Prohibido abrir o copiar `seed/*.state.json`, `domain.ts` o cualquier estado de los MVP hacia el repo.

**Código**
- Los errores, excepciones y códigos del validador y del importador **nunca** llevan valores del archivo. Solo llevan ruta (`coleccion[i].campo`) y motivo.
- JSON siempre con `JSON_THROW_ON_ERROR`. Nada de `exec`, `shell_exec`, `proc_open` ni `unserialize`.
- `declare(strict_types=1)`, tipos de retorno explícitos, PHPDoc con forma de array y claves de enum en TitleCase.
- Namespace `Hefesto\Modulos\Mantenciones\`.
- Las funciones globales de los tests Pest llevan prefijo `mant`, para no chocar con las de otros módulos.

**Commits**
- Uno por tarea, con `git commit --only -- <rutas>`.
- Mensaje en español con Conventional Commits, sin atribución a IA.
- Sin push ni PR.

Abreviatura usada en las tareas: `V=bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-mantenciones`. En el registro se escribe el comando **expandido**, tal como aparece en cada tarea.

## Tarea 1: esqueleto del módulo y máquinas `visita` e `incidente`

**Archivos**
- `presets/modulos/mantenciones/README.md`. Contenido:
  - qué trae esta ola;
  - que todavía **no se instala solo** y depende de `comun`, `clientes`, `agenda`, `documentos` e `importador`;
  - instalación manual futura: PSR-4 `Hefesto\Modulos\Mantenciones\` → `src/`, registrar el provider y requerir `hefesto/php`.
- `presets/modulos/mantenciones/config/mantenciones.php`, **sin `env()`**:
  ```php
  return [
      'habilitado' => false,
      'fotos_max' => 8,
      'importacion' => ['max_bytes' => 52_428_800, 'max_bytes_foto' => 8_388_608, 'max_pixeles_foto' => 16_000_000],
  ];
  ```
- `src/MantencionesServiceProvider.php`: en `register()` solo hace `mergeConfigFrom(__DIR__.'/../config/mantenciones.php', 'mantenciones')`. Nada de `loadMigrationsFrom`.
- `resources/statemachine/visita.machine.json`:
  ```json
  {
    "format": "hefesto.statemachine/v1",
    "machine": "Visita",
    "field": "estado",
    "initial": "programada",
    "states": ["programada", "en_curso", "completada", "observada", "cancelada"],
    "final": ["completada", "observada", "cancelada"],
    "transitions": [
      {"name": "iniciar", "from": ["programada"], "to": "en_curso",
       "guard": [{"field": "es_hoy_o_pasado", "op": "eq", "value": true}],
       "allowedRoles": ["tecnico", "coordinador", "dueno"]},
      {"name": "completar", "from": ["en_curso"], "to": "completada",
       "guard": [{"field": "cierre_valido", "op": "eq", "value": true}, {"field": "con_fallas", "op": "eq", "value": false}],
       "allowedRoles": ["tecnico", "coordinador", "dueno"], "emitEvent": "visita.cerrada"},
      {"name": "observar", "from": ["en_curso"], "to": "observada",
       "guard": [{"field": "cierre_valido", "op": "eq", "value": true}, {"field": "con_fallas", "op": "eq", "value": true}],
       "allowedRoles": ["tecnico", "coordinador", "dueno"], "emitEvent": "visita.cerrada"},
      {"name": "cancelar", "from": ["programada"], "to": "cancelada",
       "allowedRoles": ["coordinador", "dueno"], "auditReasonRequired": true, "emitEvent": "visita.cancelada"}
    ]
  }
  ```
- `resources/statemachine/incidente.machine.json`:
  - máquina `Incidente`, campo `estado`, inicial `abierto`;
  - estados `[abierto, resuelto, descartado]`, finales `[resuelto, descartado]`;
  - `resolver`: de `abierto` a `resuelto`, roles `[tecnico, coordinador, dueno]`, `auditReasonRequired: true`;
  - `descartar`: de `abierto` a `descartado`, roles `[coordinador, dueno]`, `auditReasonRequired: true`.
- `tests/Generador/Modulos/Mantenciones/Arranque.php`, literal:

```php
<?php

declare(strict_types=1);

namespace Tests\Generador\Modulos\Mantenciones;

use Composer\Autoload\ClassLoader;
use Hefesto\Modulos\Mantenciones\MantencionesServiceProvider;
use Hefesto\StateMachine\Machine;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

/**
 * Prepara el módulo para un test: autoload del módulo y del motor de máquinas,
 * provider y, si se pide, tablas con una transacción que se revierte al terminar.
 */
final class Arranque
{
    public const RUTA_MODULO = 'presets/modulos/mantenciones';

    public const RUTA_MIGRACIONES = self::RUTA_MODULO.'/database/migrations';

    /** @var list<string> */
    public const TABLAS = [
        'man_ajustes', 'man_tecnicos', 'man_plantillas', 'man_plantilla_puntos', 'man_equipos',
        'man_visitas', 'man_visita_puntos', 'man_materiales', 'man_incidentes', 'man_notas',
    ];

    private static bool $autoload = false;

    public static function registrarAutoload(): void
    {
        if (self::$autoload) {
            return;
        }
        /** @var ClassLoader $loader */
        $loader = require base_path('vendor/autoload.php');
        $loader->addPsr4('Hefesto\\Modulos\\Mantenciones\\', base_path(self::RUTA_MODULO.'/src/'));
        $loader->addPsr4('Hefesto\\StateMachine\\', base_path('packages/hefesto-php/src/StateMachine/'));
        self::$autoload = true;
    }

    public static function preparar(): void
    {
        self::registrarAutoload();
        app()->register(MantencionesServiceProvider::class);
    }

    /** @return list<string> las tablas del módulo que no existen en la base actual */
    public static function tablasFaltantes(): array
    {
        return array_values(array_filter(self::TABLAS, fn (string $tabla): bool => ! Schema::hasTable($tabla)));
    }

    /**
     * migrate:fresh con el módulo. Solo corre sobre una base de pruebas (su nombre termina en `_test`)
     * y termina en excepción si la migración falla o si después falta alguna tabla.
     */
    public static function migrarDesdeCero(): void
    {
        $base = (string) DB::connection()->getDatabaseName();
        if (! str_ends_with($base, '_test')) {
            throw new \RuntimeException('migrate:fresh solo corre sobre una base de pruebas (nombre terminado en _test).');
        }

        $codigo = Artisan::call('migrate:fresh', [
            '--path' => ['database/migrations', self::RUTA_MIGRACIONES],
            '--force' => true,
        ]);
        if ($codigo !== 0) {
            throw new \RuntimeException('migrate:fresh con el módulo falló: '.Artisan::output());
        }

        $faltan = self::tablasFaltantes();
        if ($faltan !== []) {
            throw new \RuntimeException('Tras migrar faltan tablas del módulo: '.implode(', ', $faltan));
        }
    }

    public static function prepararBase(): void
    {
        self::preparar();

        // Un esquema parcial (falta cualquier tabla del módulo) se rehace entero.
        if (self::tablasFaltantes() !== []) {
            self::migrarDesdeCero();
        }

        DB::beginTransaction();
        test()->beforeApplicationDestroyed(function (): void {
            while (DB::transactionLevel() > 0) {
                DB::rollBack();
            }
        });
    }

    public static function maquina(string $nombre): Machine
    {
        return Machine::fromFile(base_path(self::RUTA_MODULO."/resources/statemachine/{$nombre}.machine.json"));
    }
}
```

**Test de aceptación**: `tests/Generador/Modulos/Mantenciones/MaquinasTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\StateMachine\TransitionContext;
use Hefesto\StateMachine\TransitionErrorCode;
use Hefesto\StateMachine\TransitionResult;
use Hefesto\StateMachine\TransitionValidator;
use Tests\Generador\Modulos\Mantenciones\Arranque;

beforeEach(function (): void {
    Arranque::preparar();
});

/**
 * @param  array<string, mixed>  $payload
 * @param  list<string>  $roles
 */
function mantTransicion(string $maquina, string $estado, string $accion, array $payload = [], array $roles = ['coordinador'], ?string $motivo = null): TransitionResult
{
    return TransitionValidator::validate(Arranque::maquina($maquina), $estado, $accion, $payload, new TransitionContext($roles, false, $motivo));
}

it('las dos máquinas cargan con el validador del núcleo y el módulo trae su configuración', function (): void {
    $visita = Arranque::maquina('visita');
    $incidente = Arranque::maquina('incidente');

    expect($visita->machine)->toBe('Visita')
        ->and($visita->field)->toBe('estado')
        ->and($visita->initial)->toBe('programada')
        ->and($visita->states)->toBe(['programada', 'en_curso', 'completada', 'observada', 'cancelada'])
        ->and($visita->final)->toBe(['completada', 'observada', 'cancelada'])
        ->and($incidente->machine)->toBe('Incidente')
        ->and($incidente->initial)->toBe('abierto')
        ->and($incidente->final)->toBe(['resuelto', 'descartado'])
        ->and(config('mantenciones.habilitado'))->toBeFalse()
        ->and(config('mantenciones.fotos_max'))->toBe(8)
        ->and(config('mantenciones.importacion.max_bytes_foto'))->toBe(8_388_608);
});

it('iniciar solo desde programada y desde el día agendado', function (): void {
    $ok = mantTransicion('visita', 'programada', 'iniciar', ['es_hoy_o_pasado' => true]);
    $antes = mantTransicion('visita', 'programada', 'iniciar', ['es_hoy_o_pasado' => false]);
    $dosVeces = mantTransicion('visita', 'en_curso', 'iniciar', ['es_hoy_o_pasado' => true]);

    expect($ok->ok)->toBeTrue()->and($ok->to)->toBe('en_curso')
        ->and($antes->code)->toBe(TransitionErrorCode::GuardFailed)->and($antes->detail)->toBe('es_hoy_o_pasado')
        ->and($dosVeces->code)->toBe(TransitionErrorCode::InvalidFrom);
});

it('cerrar va a completada sin fallas y a observada con fallas', function (): void {
    $limpia = ['cierre_valido' => true, 'con_fallas' => false];
    $conFallas = ['cierre_valido' => true, 'con_fallas' => true];

    $completar = mantTransicion('visita', 'en_curso', 'completar', $limpia);
    $observar = mantTransicion('visita', 'en_curso', 'observar', $conFallas);

    expect($completar->to)->toBe('completada')->and($completar->emitEvent)->toBe('visita.cerrada')
        ->and($observar->to)->toBe('observada')->and($observar->emitEvent)->toBe('visita.cerrada')
        ->and(mantTransicion('visita', 'en_curso', 'completar', $conFallas)->detail)->toBe('con_fallas')
        ->and(mantTransicion('visita', 'en_curso', 'observar', $limpia)->detail)->toBe('con_fallas')
        ->and(mantTransicion('visita', 'en_curso', 'observar', ['cierre_valido' => false, 'con_fallas' => true])->detail)->toBe('cierre_valido')
        ->and(mantTransicion('visita', 'programada', 'completar', $limpia)->code)->toBe(TransitionErrorCode::InvalidFrom);
});

it('cancelar solo una programada, con motivo y por coordinación', function (): void {
    $motivo = 'El cliente pidió otra fecha';

    expect(mantTransicion('visita', 'programada', 'cancelar', [], ['coordinador'], $motivo)->to)->toBe('cancelada')
        ->and(mantTransicion('visita', 'programada', 'cancelar', [], ['dueno'], $motivo)->ok)->toBeTrue()
        ->and(mantTransicion('visita', 'programada', 'cancelar', [], ['coordinador'])->code)->toBe(TransitionErrorCode::ReasonRequired)
        ->and(mantTransicion('visita', 'programada', 'cancelar', [], ['coordinador'], 'corto')->code)->toBe(TransitionErrorCode::ReasonRequired)
        ->and(mantTransicion('visita', 'programada', 'cancelar', [], ['tecnico'], $motivo)->code)->toBe(TransitionErrorCode::RoleDenied)
        ->and(mantTransicion('visita', 'en_curso', 'cancelar', [], ['coordinador'], $motivo)->code)->toBe(TransitionErrorCode::InvalidFrom);
});

it('ninguna acción sale de una visita cerrada o cancelada', function (): void {
    $payload = ['es_hoy_o_pasado' => true, 'cierre_valido' => true, 'con_fallas' => false];

    foreach (['completada', 'observada', 'cancelada'] as $estado) {
        foreach (['iniciar', 'completar', 'observar', 'cancelar'] as $accion) {
            expect(mantTransicion('visita', $estado, $accion, $payload, ['dueno'], 'Motivo suficientemente largo')->code)
                ->toBe(TransitionErrorCode::InvalidFrom);
        }
    }
});

it('el técnico opera su visita y un rol ajeno no', function (): void {
    expect(mantTransicion('visita', 'programada', 'iniciar', ['es_hoy_o_pasado' => true], ['tecnico'])->ok)->toBeTrue()
        ->and(mantTransicion('visita', 'en_curso', 'completar', ['cierre_valido' => true, 'con_fallas' => false], ['tecnico'])->ok)->toBeTrue()
        ->and(mantTransicion('visita', 'programada', 'iniciar', ['es_hoy_o_pasado' => true], ['cliente'])->code)->toBe(TransitionErrorCode::RoleDenied);
});

it('un incidente se resuelve con motivo y solo coordinación lo descarta', function (): void {
    $motivo = 'Se cambió el filtro del equipo';

    expect(mantTransicion('incidente', 'abierto', 'resolver', [], ['tecnico'], $motivo)->to)->toBe('resuelto')
        ->and(mantTransicion('incidente', 'abierto', 'resolver', [], ['tecnico'])->code)->toBe(TransitionErrorCode::ReasonRequired)
        ->and(mantTransicion('incidente', 'abierto', 'descartar', [], ['tecnico'], $motivo)->code)->toBe(TransitionErrorCode::RoleDenied)
        ->and(mantTransicion('incidente', 'abierto', 'descartar', [], ['coordinador'], 'Abierto por error en la visita')->to)->toBe('descartado')
        ->and(mantTransicion('incidente', 'resuelto', 'resolver', [], ['dueno'], $motivo)->code)->toBe(TransitionErrorCode::InvalidFrom);
});
```

**Rojo esperado:** `Error: Class "Hefesto\Modulos\Mantenciones\MantencionesServiceProvider" not found`, con salida distinta de 0.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR):
1. `V 1 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones && ./vendor/bin/pest tests/Generador/Modulos/Mantenciones/MaquinasTest.php'` → registra `exit=` distinto de 0.
2. Implementar.
3. El mismo comando sin `--rojo` → `Tests:    7 passed`.
4. `V 1 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones && find presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

**Commit:** `feat(mantenciones): esqueleto del módulo y máquinas de visita e incidente`.

## Tarea 2: calendario de Santiago, próxima preventiva, ventana de visita y normalización

**Archivos** (todos en `presets/modulos/mantenciones/src/Dominio/`)
- `Calendario.php`:
  - `ZONA = 'America/Santiago'`;
  - `hoy(): string` = `now()->setTimezone(ZONA)->format('Y-m-d')`;
  - `sumarDias(string $dia, int $n): string`: valida `^\d{4}-\d{2}-\d{2}$` y `checkdate`, si no lanza `\InvalidArgumentException`. Calcula a las 12:00 UTC (M1).
- `Enums/TipoVisita.php`:
  - casos `Preventiva='preventiva'`, `Correctiva='correctiva'`;
  - `static desdeMvp(string): self`, que acepta `Preventiva` y `Correctiva`; cualquier otro valor lanza `\InvalidArgumentException`.
- `FechasDeMantencion.php`: `final readonly`, con `string $proxima` y `string $ultima`.
- `ProximaPreventiva.php`: `static alCerrar(TipoVisita $tipo, int $intervaloDias, string $proximaActual, string $hoy): FechasDeMantencion` (M12, M13):
  - intervalo menor que 1 lanza `\InvalidArgumentException`;
  - si es preventiva, `proxima = sumarDias(hoy, intervalo)`; si es correctiva, conserva la actual;
  - siempre `ultima = hoy`.
- `VisitaInvalida.php`: extiende `\DomainException`, con `public readonly string $codigo`; el mensaje es el código.
- `VentanaDeVisita.php`: `final readonly` con `int $inicioMinutos` y `int $finMinutos`.
  - `static desde(string $hora, int $duracion): self` valida en este orden:
    1. hora con `^\d{2}:\d{2}$`, horas de 0 a 23 y minutos de 0 a 59, si no `hora:formato`;
    2. duración entre 1 y 480, si no `duracion:rango`;
    3. `inicio + duración ≤ 1440`, si no `fin:otro_dia`.
  - `traslapaCon(self $otra): bool` aplica `ini < fin2 && fin > ini2`, sin buffer (M5).
  - **Provisional:** el traslape oficial lo dará `agenda`. Aquí solo sirve para validar el respaldo.
- `Normalizar.php` (M19, `domain.ts:8`):
  - `texto(mixed $valor, int $max = 2000): string`: escalar a string, `null` u otro valor a `''`, después `trim` y `mb_substr`;
  - `entero(mixed $valor, int $min = 0): int`: acepta un `int`, un string de solo dígitos o un `float` finito integral (`12.0`, como JSON y JavaScript), entre `$min` y 10 000 000. `12.7`, `NAN`, `INF`, booleanos, `null` y cualquier otro valor lanzan `\InvalidArgumentException`; **no recorta**.

**Test de aceptación**: `tests/Generador/Modulos/Mantenciones/ReglasDeFechaYVentanaTest.php`

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Mantenciones\Dominio\Calendario;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\TipoVisita;
use Hefesto\Modulos\Mantenciones\Dominio\Normalizar;
use Hefesto\Modulos\Mantenciones\Dominio\ProximaPreventiva;
use Hefesto\Modulos\Mantenciones\Dominio\VentanaDeVisita;
use Hefesto\Modulos\Mantenciones\Dominio\VisitaInvalida;
use Tests\Generador\Modulos\Mantenciones\Arranque;

beforeEach(function (): void {
    Arranque::preparar();
});

it('hoy es la fecha de Santiago, no la de UTC', function (): void {
    $this->travelTo(CarbonImmutable::parse('2026-12-02 02:30:00', 'UTC'));
    expect(Calendario::hoy())->toBe('2026-12-01');

    $this->travelTo(CarbonImmutable::parse('2026-12-02 03:30:00', 'UTC'));
    expect(Calendario::hoy())->toBe('2026-12-02');
});

it('suma días por calendario, sin correrse con el cambio de hora', function (string $desde, int $dias, string $esperado): void {
    expect(Calendario::sumarDias($desde, $dias))->toBe($esperado);
})->with([
    'noventa días' => ['2026-09-05', 90, '2026-12-04'],
    'cruza el cambio de abril' => ['2027-04-03', 1, '2027-04-04'],
    'cruza el cambio de septiembre' => ['2027-09-04', 2, '2027-09-06'],
    'fin de año' => ['2026-12-31', 1, '2027-01-01'],
]);

it('rechaza fechas imposibles o mal escritas', function (string $mala): void {
    Calendario::sumarDias($mala, 1);
})->with(['2026-02-31', '2026-2-01', 'ayer', ''])->throws(InvalidArgumentException::class);

it('una preventiva cerrada mueve la próxima a hoy más el intervalo', function (): void {
    $fechas = ProximaPreventiva::alCerrar(TipoVisita::Preventiva, 90, '2026-11-20', '2026-12-01');

    expect($fechas->proxima)->toBe('2027-03-01')->and($fechas->ultima)->toBe('2026-12-01');
});

it('una correctiva no mueve la próxima preventiva pero sí la última mantención', function (): void {
    $fechas = ProximaPreventiva::alCerrar(TipoVisita::Correctiva, 90, '2026-11-20', '2026-12-01');

    expect($fechas->proxima)->toBe('2026-11-20')
        ->and($fechas->ultima)->toBe('2026-12-01')
        ->and(TipoVisita::desdeMvp('Preventiva'))->toBe(TipoVisita::Preventiva);
});

it('el intervalo debe ser al menos un día', function (): void {
    ProximaPreventiva::alCerrar(TipoVisita::Preventiva, 0, '2026-11-20', '2026-12-01');
})->throws(InvalidArgumentException::class);

it('acepta ventanas que terminan el mismo día', function (string $hora, int $duracion, int $fin): void {
    expect(VentanaDeVisita::desde($hora, $duracion)->finMinutos)->toBe($fin);
})->with([
    'normal' => ['09:00', 90, 630],
    'máximo 480' => ['08:00', 480, 960],
    'termina a medianoche' => ['23:00', 60, 1440],
]);

it('rechaza ventanas mal formadas o que pasan de día', function (string $hora, int $duracion, string $codigo): void {
    expect(fn () => VentanaDeVisita::desde($hora, $duracion))->toThrow(VisitaInvalida::class, $codigo);
})->with([
    'duración cero' => ['09:00', 0, 'duracion:rango'],
    'duración 481' => ['08:00', 481, 'duracion:rango'],
    'pasa a otro día' => ['23:30', 60, 'fin:otro_dia'],
    'hora sin cero' => ['9:00', 30, 'hora:formato'],
    'hora 24' => ['24:00', 30, 'hora:formato'],
    'minuto 60' => ['10:60', 30, 'hora:formato'],
]);

it('detecta el traslape con la regla del MVP, sin buffer', function (): void {
    $nueve = VentanaDeVisita::desde('09:00', 90);

    expect($nueve->traslapaCon(VentanaDeVisita::desde('09:30', 60)))->toBeTrue()
        ->and($nueve->traslapaCon(VentanaDeVisita::desde('10:30', 60)))->toBeFalse()
        ->and($nueve->traslapaCon(VentanaDeVisita::desde('08:00', 60)))->toBeFalse()
        ->and($nueve->traslapaCon(VentanaDeVisita::desde('08:00', 61)))->toBeTrue();
});

it('normaliza textos y enteros como el MVP', function (): void {
    expect(Normalizar::texto(str_repeat('á', 2500)))->toHaveLength(2000)
        ->and(Normalizar::texto(str_repeat('a', 7000), 6000))->toHaveLength(6000)
        ->and(Normalizar::texto('  hola  '))->toBe('hola')
        ->and(Normalizar::texto(null))->toBe('')
        ->and(Normalizar::texto(42))->toBe('42')
        ->and(Normalizar::entero(0))->toBe(0)
        ->and(Normalizar::entero('12'))->toBe(12)
        ->and(Normalizar::entero(10_000_000))->toBe(10_000_000)
        ->and(Normalizar::entero(12.0))->toBe(12)
        ->and(Normalizar::entero(5, 1))->toBe(5);
});

it('rechaza enteros fuera de rango o que no son enteros', function (mixed $malo): void {
    Normalizar::entero($malo);
})->with([-1, 10_000_001, 'abc', 12.7, INF, 10_000_001.0])->throws(InvalidArgumentException::class);
```

**Rojo esperado:** `Class "Hefesto\Modulos\Mantenciones\Dominio\Calendario" not found`.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR):
1. `V 2 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones && ./vendor/bin/pest tests/Generador/Modulos/Mantenciones/ReglasDeFechaYVentanaTest.php'`
2. Implementar.
3. El mismo comando sin `--rojo` → `Tests:    29 passed`.
4. `V 2 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones && find presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

**Commit:** `feat(mantenciones): fecha de Santiago, próxima preventiva, ventana de visita y normalización del MVP`.

## Tarea 3: cierre de visita, estado del equipo y enums del dominio

**Archivos** (en `src/Dominio/`)
- `Enums/EstadoVisita.php`:
  - casos `Programada='programada'`, `EnCurso='en_curso'`, `Completada='completada'`, `Observada='observada'`, `Cancelada='cancelada'`;
  - `esAbierta(): bool`, que es verdadero solo para Programada y EnCurso (M2);
  - `desdeMvp`.
- `Enums/EstadoEquipo.php`:
  - casos `Operativo='operativo'`, `RequiereAtencion='requiere_atencion'`, `FueraServicio='fuera_servicio'`;
  - `alAbrirIncidente(): self`: FueraServicio se queda igual; cualquier otro pasa a RequiereAtencion (M15);
  - `alCerrarIncidente(int $abiertosRestantes): self`: un conteo menor que 0 lanza `\InvalidArgumentException`. Con 0 restantes y estado RequiereAtencion vuelve a Operativo; en otro caso se queda igual (M16);
  - `desdeMvp`, con `Operativo`, `Requiere atención` y `Fuera de servicio`.
- `Enums/ResultadoPunto.php`: casos `Pendiente`, `Cumple`, `NoCumple='no_cumple'`, `NoAplica='no_aplica'`, y `desdeMvp`.
- `Enums/Criticidad.php`, `Enums/Severidad.php` y `Enums/Prioridad.php`, cada uno con `desdeMvp`:
  - Criticidad: `Normal`, `Alta`;
  - Severidad: `Normal`, `Alta`;
  - Prioridad: `Normal`, `Urgente`.
  - Valores en minúsculas. Un texto desconocido lanza `\InvalidArgumentException`.
- `PuntoDeChecklist.php`: `final readonly`, con `string $etiqueta`, `ResultadoPunto $resultado` y `?string $nota`.
- `IncidenteNuevo.php`: `final readonly`, con `int $indicePunto`, `string $etiqueta` y `Severidad $severidad`.
- `EvaluacionDeCierre.php`, `final readonly`:
  - propiedades `bool $valido`, `bool $conFallas`, `list<string> $faltas`, `list<int> $puntosConFalla` y `list<PuntoDeChecklist> $puntos`;
  - `estadoDestino(): ?EstadoVisita`: null si no es válida;
  - `accion(): ?string`: `'completar'`, `'observar'` o null;
  - `payload(): array{cierre_valido: bool, con_fallas: bool}`;
  - `incidentesAAbrir(Criticidad $c): list<IncidenteNuevo>`: severidad Alta si la criticidad es Alta (M12).
- `CierreDeVisita.php`: `static evaluar(list<PuntoDeChecklist> $puntos, ?string $trabajo, ?string $recibidoPor, bool $aceptacion): EvaluacionDeCierre` (M11).
  - Códigos de falta, en este orden: `puntos:vacio` (lista de puntos vacía: nunca se cierra una visita sin revisar puntos; con la lista vacía solo se informa este código del grupo de puntos), `puntos:pendientes`, `no_cumple:sin_nota`, `trabajo:vacio`, `recepcion:sin_nombre` y `recepcion:sin_aceptacion`.
  - `trim` se aplica a la nota, al trabajo y al nombre de quien recibe.

**Test de aceptación**: `tests/Generador/Modulos/Mantenciones/CierreYEstadoDeEquipoTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Mantenciones\Dominio\CierreDeVisita;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\Criticidad;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\EstadoEquipo;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\EstadoVisita;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\Prioridad;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\ResultadoPunto;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\Severidad;
use Hefesto\Modulos\Mantenciones\Dominio\PuntoDeChecklist;
use Hefesto\StateMachine\TransitionContext;
use Hefesto\StateMachine\TransitionValidator;
use Tests\Generador\Modulos\Mantenciones\Arranque;

beforeEach(function (): void {
    Arranque::preparar();
});

/**
 * @param  list<array{0: ResultadoPunto, 1?: ?string}>  $resultados
 * @return list<PuntoDeChecklist>
 */
function mantPuntos(array $resultados): array
{
    return array_map(
        fn (array $r, int $i): PuntoDeChecklist => new PuntoDeChecklist('Punto '.($i + 1), $r[0], $r[1] ?? null),
        $resultados,
        array_keys($resultados),
    );
}

it('todo cumple con informe y recepción cierra como completada', function (): void {
    $ev = CierreDeVisita::evaluar(mantPuntos([[ResultadoPunto::Cumple], [ResultadoPunto::NoAplica]]), 'Se limpió el filtro.', 'Recepción Uno', true);

    expect($ev->valido)->toBeTrue()
        ->and($ev->conFallas)->toBeFalse()
        ->and($ev->faltas)->toBe([])
        ->and($ev->estadoDestino())->toBe(EstadoVisita::Completada)
        ->and($ev->payload())->toBe(['cierre_valido' => true, 'con_fallas' => false]);
});

it('un no cumple con nota cierra como observada', function (): void {
    $ev = CierreDeVisita::evaluar(mantPuntos([[ResultadoPunto::Cumple], [ResultadoPunto::NoCumple, 'Fuga en la unión']]), 'Se ajustó la unión.', 'Recepción Uno', true);

    expect($ev->valido)->toBeTrue()
        ->and($ev->conFallas)->toBeTrue()
        ->and($ev->puntosConFalla)->toBe([1])
        ->and($ev->estadoDestino())->toBe(EstadoVisita::Observada);
});

it('informa cada falta del cierre', function (array $resultados, string $trabajo, string $recibe, bool $aceptacion, string $codigo): void {
    $ev = CierreDeVisita::evaluar(mantPuntos($resultados), $trabajo, $recibe, $aceptacion);

    expect($ev->valido)->toBeFalse()
        ->and($ev->faltas)->toContain($codigo)
        ->and($ev->estadoDestino())->toBeNull()
        ->and($ev->accion())->toBeNull();
})->with([
    'punto pendiente' => [[[ResultadoPunto::Pendiente]], 'Trabajo hecho', 'Recepción', true, 'puntos:pendientes'],
    'checklist vacío' => [[], 'Trabajo hecho', 'Recepción', true, 'puntos:vacio'],
    'no cumple sin nota' => [[[ResultadoPunto::NoCumple, null]], 'Trabajo hecho', 'Recepción', true, 'no_cumple:sin_nota'],
    'no cumple con nota en blanco' => [[[ResultadoPunto::NoCumple, '   ']], 'Trabajo hecho', 'Recepción', true, 'no_cumple:sin_nota'],
    'informe vacío' => [[[ResultadoPunto::Cumple]], '   ', 'Recepción', true, 'trabajo:vacio'],
    'sin nombre de quien recibe' => [[[ResultadoPunto::Cumple]], 'Trabajo hecho', '', true, 'recepcion:sin_nombre'],
    'sin aceptación' => [[[ResultadoPunto::Cumple]], 'Trabajo hecho', 'Recepción', false, 'recepcion:sin_aceptacion'],
]);

it('un checklist vacío no se puede cerrar ni con la máquina', function (): void {
    $ev = CierreDeVisita::evaluar([], 'Trabajo hecho', 'Recepción', true);
    $ctx = new TransitionContext(['coordinador']);
    $maquina = Arranque::maquina('visita');

    expect($ev->faltas)->toBe(['puntos:vacio'])
        ->and($ev->valido)->toBeFalse()
        ->and($ev->payload())->toBe(['cierre_valido' => false, 'con_fallas' => false])
        ->and(TransitionValidator::validate($maquina, 'en_curso', 'completar', $ev->payload(), $ctx)->detail)->toBe('cierre_valido')
        ->and(TransitionValidator::validate($maquina, 'en_curso', 'observar', $ev->payload(), $ctx)->detail)->toBe('cierre_valido');
});

it('un no cumple abre un incidente por punto, alta si el equipo es crítico', function (): void {
    $ev = CierreDeVisita::evaluar(mantPuntos([[ResultadoPunto::NoCumple, 'Fuga'], [ResultadoPunto::Cumple], [ResultadoPunto::NoCumple, 'Ruido']]), 'Trabajo hecho', 'Recepción', true);

    $criticos = $ev->incidentesAAbrir(Criticidad::Alta);

    expect(array_map(fn ($i): array => [$i->indicePunto, $i->etiqueta, $i->severidad], $criticos))
        ->toBe([[0, 'Punto 1', Severidad::Alta], [2, 'Punto 3', Severidad::Alta]])
        ->and(array_map(fn ($i): Severidad => $i->severidad, $ev->incidentesAAbrir(Criticidad::Normal)))
        ->toBe([Severidad::Normal, Severidad::Normal]);
});

it('el payload calculado pasa las guardas de la máquina de visita', function (): void {
    $maquina = Arranque::maquina('visita');
    $ctx = new TransitionContext(['tecnico']);
    $limpia = CierreDeVisita::evaluar(mantPuntos([[ResultadoPunto::Cumple]]), 'Trabajo hecho', 'Recepción', true);
    $conFalla = CierreDeVisita::evaluar(mantPuntos([[ResultadoPunto::NoCumple, 'Fuga']]), 'Trabajo hecho', 'Recepción', true);
    $incompleta = CierreDeVisita::evaluar(mantPuntos([[ResultadoPunto::Pendiente]]), 'Trabajo hecho', 'Recepción', true);

    expect(TransitionValidator::validate($maquina, 'en_curso', 'completar', $limpia->payload(), $ctx)->to)->toBe('completada')
        ->and(TransitionValidator::validate($maquina, 'en_curso', 'observar', $conFalla->payload(), $ctx)->to)->toBe('observada')
        ->and(TransitionValidator::validate($maquina, 'en_curso', 'completar', $conFalla->payload(), $ctx)->ok)->toBeFalse()
        ->and(TransitionValidator::validate($maquina, 'en_curso', 'completar', $incompleta->payload(), $ctx)->ok)->toBeFalse()
        ->and(TransitionValidator::validate($maquina, 'en_curso', 'observar', $incompleta->payload(), $ctx)->ok)->toBeFalse()
        ->and($limpia->accion())->toBe('completar')
        ->and($conFalla->accion())->toBe('observar');
});

it('abrir un incidente pone el equipo en requiere atención, salvo fuera de servicio', function (): void {
    expect(EstadoEquipo::Operativo->alAbrirIncidente())->toBe(EstadoEquipo::RequiereAtencion)
        ->and(EstadoEquipo::RequiereAtencion->alAbrirIncidente())->toBe(EstadoEquipo::RequiereAtencion)
        ->and(EstadoEquipo::FueraServicio->alAbrirIncidente())->toBe(EstadoEquipo::FueraServicio);
});

it('cerrar el último incidente devuelve a operativo solo desde requiere atención', function (): void {
    expect(EstadoEquipo::RequiereAtencion->alCerrarIncidente(0))->toBe(EstadoEquipo::Operativo)
        ->and(EstadoEquipo::RequiereAtencion->alCerrarIncidente(1))->toBe(EstadoEquipo::RequiereAtencion)
        ->and(EstadoEquipo::FueraServicio->alCerrarIncidente(0))->toBe(EstadoEquipo::FueraServicio)
        ->and(EstadoEquipo::Operativo->alCerrarIncidente(0))->toBe(EstadoEquipo::Operativo);
});

it('rechaza un conteo negativo de incidentes abiertos', function (): void {
    EstadoEquipo::RequiereAtencion->alCerrarIncidente(-1);
})->throws(InvalidArgumentException::class);

it('traduce los textos del MVP y rechaza los desconocidos', function (): void {
    expect(EstadoVisita::desdeMvp('En curso'))->toBe(EstadoVisita::EnCurso)
        ->and(EstadoVisita::desdeMvp('Observada')->esAbierta())->toBeFalse()
        ->and(EstadoVisita::Programada->esAbierta())->toBeTrue()
        ->and(EstadoEquipo::desdeMvp('Requiere atención'))->toBe(EstadoEquipo::RequiereAtencion)
        ->and(ResultadoPunto::desdeMvp('No cumple'))->toBe(ResultadoPunto::NoCumple)
        ->and(Criticidad::desdeMvp('Alta'))->toBe(Criticidad::Alta)
        ->and(Prioridad::desdeMvp('Urgente'))->toBe(Prioridad::Urgente)
        ->and(Severidad::desdeMvp('Normal'))->toBe(Severidad::Normal);

    expect(fn () => EstadoVisita::desdeMvp('Pausada'))->toThrow(InvalidArgumentException::class);
});
```

**Rojo esperado:** `Class "Hefesto\Modulos\Mantenciones\Dominio\PuntoDeChecklist" not found`.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR):
1. `V 3 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones && ./vendor/bin/pest tests/Generador/Modulos/Mantenciones/CierreYEstadoDeEquipoTest.php'`
2. Implementar.
3. El mismo comando sin `--rojo` → `Tests:    16 passed`.
4. `V 3 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones && find presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

**Commit:** `feat(mantenciones): reglas de cierre de visita y de estado del equipo`.

## Tarea 4: migraciones `man_*` portables

**Archivos:** `presets/modulos/mantenciones/database/migrations/000N_create_man_<tabla>_table.php`, de 0001 a 0010. Cada uno con `down()` que borra su tabla.

**Reglas comunes**
- Clave primaria `ulid('id')->primary()`.
- **`tenant_id string(64)` indexado en todas las tablas, también en las hijas** (revisión §6.1-12).
- **Aislamiento entre tenants también dentro de la base (Copilot ronda 1, obj. 1).** Cada tabla padre interna lleva `unique(['tenant_id', 'id'])` (`man_plantillas`, `man_equipos`, `man_visitas`, `man_visita_puntos`) y **toda FK interna es compuesta**: `$table->foreign(['tenant_id', 'X_id'])->references(['tenant_id', 'id'])->on('man_padre')` más la acción de borrado de la tabla. Así una fila de un tenant no puede apuntar a una fila de otro. Es portable con Blueprint (MariaDB y Postgres), sin SQL crudo. Las columnas `X_id` se declaran `ulid('X_id')` (o `ulid('X_id')->nullable()`), no `foreignUlid`.
- **Borrado en FK compuestas.** Se conservan `cascadeOnDelete()` y `restrictOnDelete()`. **No se usa `nullOnDelete()` en una FK compuesta**: pondría en NULL también `tenant_id`, que no admite NULL. Por eso `man_incidentes.visita_id` y `man_incidentes.punto_id` (nulables) usan `restrictOnDelete()`: una visita o un punto con incidentes no se borra, porque los incidentes son historial. Con la columna en NULL la FK no se evalúa (MATCH SIMPLE, igual en MariaDB y Postgres). La alternativa `SET NULL (columna)` existe solo en Postgres 15 o superior y no es portable con Blueprint, así que no se usa. El comportamiento se prueba (dataset de borrado restringido).
- Columnas de estado y enums como `string`, no `enum` de base de datos. Sin SQL crudo.
- Los textos que se cifrarán son `text` nullable; el `CifradoCast` llega con los modelos en la ola 2.
- Las referencias a piezas que no existen van como columna `ulid` **sin FK**, con índice cuando corresponde. La FK se agrega en una migración de la ola 2, cuando `clientes`, `agenda` y `documentos` estén en develop.
- Las referencias a usuarios usan `foreignId(...)->nullable()->constrained('users')->nullOnDelete()` (FK simple: aquí `nullOnDelete()` sí es correcto).

| N | Tabla | Columnas, además de `id` y `tenant_id` | Claves e índices |
|---|---|---|---|
| 0001 | `man_ajustes` | `aviso_preventiva_dias` usmallint def 7, `fotos_max` utinyint def 8, `terreno_ve_contacto` bool def true, `ficha_publica_qr` string(10) def `minima`, `conservacion_informes_anios` utinyint def 5, timestamps | `unique(tenant_id)` |
| 0002 | `man_tecnicos` | `recurso_id` ulid (sin FK), `especialidad` string(100) null, `telefono` text null, `user_id` → users, `activo` bool def true, timestamps | `unique(tenant_id, recurso_id)`, `unique(tenant_id, user_id)` |
| 0003 | `man_plantillas` | `nombre` string(150), `activa` bool def true, timestamps | `unique(tenant_id, nombre)`, `unique(tenant_id, id)` |
| 0004 | `man_plantilla_puntos` | `plantilla_id` ulid, `orden` usmallint, `etiqueta` string(300) | `unique(plantilla_id, orden)`; FK `(tenant_id, plantilla_id)` → `man_plantillas(tenant_id, id)` cascadeOnDelete |
| 0005 | `man_equipos` | `codigo` string(50), `nombre` string(150), `categoria` y `marca` string(80) null, `modelo` y `serie` string(100) null, `cliente_id` ulid (sin FK), `ubicacion` text null, `estado` string(20), `criticidad` string(10), `intervalo_dias` uint, `proxima_preventiva` date, `ultima_mantencion` date null, `plantilla_id` ulid, `notas` text null, `qr_token_hash` char(64), `qr_emitido_en` y `qr_revocado_en` timestamp null, timestamps | `unique(tenant_id, codigo)`, `unique(qr_token_hash)`, `unique(tenant_id, id)`, `index(tenant_id, cliente_id)`, `index(tenant_id, proxima_preventiva)`, `index(tenant_id, estado)`; FK `(tenant_id, plantilla_id)` → `man_plantillas(tenant_id, id)` restrictOnDelete |
| 0006 | `man_visitas` | `numero` ubigint, `cita_id` ulid (sin FK), `equipo_id` ulid, `recurso_id` ulid (sin FK), `tipo` string(12), `prioridad` string(10), `estado` string(20), `instrucciones` text null, `trabajo_realizado` text null, `mano_obra_clp` ubigint def 0, `recibido_por` text null, `nota_recepcion` text null, `aceptacion_registrada_por` → users, `minutos_reales` uint null, `iniciada_en` y `finalizada_en` timestamp null, `motivo_cancelacion` text null, `informe_documento_id` ulid null (sin FK), timestamps | `unique(tenant_id, numero)`, `unique(cita_id)`, `unique(tenant_id, id)`, `index(tenant_id, recurso_id, estado)`, `index(tenant_id, equipo_id, finalizada_en)`, `index(tenant_id, estado)`; FK `(tenant_id, equipo_id)` → `man_equipos(tenant_id, id)` restrictOnDelete |
| 0007 | `man_visita_puntos` | `visita_id` ulid, `orden` usmallint, `etiqueta` string(300), `resultado` string(12) def `pendiente`, `nota` text null, `marcado_por` → users, `marcado_en` timestamp null | `unique(visita_id, orden)`, `unique(tenant_id, id)`; FK `(tenant_id, visita_id)` → `man_visitas(tenant_id, id)` cascadeOnDelete |
| 0008 | `man_materiales` | `visita_id` ulid, `nombre` string(150), `cantidad` uint, `costo_unitario_clp` ubigint, `creado_por` → users, timestamps | FK `(tenant_id, visita_id)` → `man_visitas(tenant_id, id)` cascadeOnDelete |
| 0009 | `man_incidentes` | `equipo_id` ulid, `visita_id` ulid null, `punto_id` ulid null, `titulo` text, `severidad` string(10), `estado` string(20), `resolucion` text null, `abierto_en` timestamp, `abierto_por` → users, `cerrado_en` timestamp null, `cerrado_por` → users | `index(tenant_id, equipo_id, estado)`; FK `(tenant_id, equipo_id)` → `man_equipos(tenant_id, id)`, `(tenant_id, visita_id)` → `man_visitas(tenant_id, id)` y `(tenant_id, punto_id)` → `man_visita_puntos(tenant_id, id)`, las tres restrictOnDelete |
| 0010 | `man_notas` | `visita_id` ulid, `texto` text, `autor_id` → users, `creado_en` timestamp | `index(tenant_id, visita_id)`; FK `(tenant_id, visita_id)` → `man_visitas(tenant_id, id)` cascadeOnDelete |

`man_fotos` **no** se crea en esta ola: depende de la pieza `archivos` (MAN P-5).

**Test de aceptación**: `tests/Generador/Modulos/Mantenciones/MigracionesDelModuloTest.php`

```php
<?php

declare(strict_types=1);

use Illuminate\Database\QueryException;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Mantenciones\Arranque;

/** @return list<string> */
function mantTablas(): array
{
    return Arranque::TABLAS;
}

/**
 * Esquema esperado por tabla. Cada único se escribe `col1,col2`; cada FK, `cols>tabla(cols):borrado`.
 * No se afirman todos los tipos ni los defaults: solo columnas clave, únicos y FK.
 *
 * @return array<string, array{columnas: list<string>, unicos: list<string>, fks: list<string>}>
 */
function mantEsperado(): array
{
    return [
        'man_ajustes' => [
            'columnas' => ['id', 'tenant_id', 'aviso_preventiva_dias', 'fotos_max', 'terreno_ve_contacto', 'ficha_publica_qr', 'conservacion_informes_anios'],
            'unicos' => ['tenant_id'],
            'fks' => [],
        ],
        'man_tecnicos' => [
            'columnas' => ['id', 'tenant_id', 'recurso_id', 'especialidad', 'telefono', 'user_id', 'activo'],
            'unicos' => ['tenant_id,recurso_id', 'tenant_id,user_id'],
            'fks' => ['user_id>users(id):set null'],
        ],
        'man_plantillas' => [
            'columnas' => ['id', 'tenant_id', 'nombre', 'activa'],
            'unicos' => ['tenant_id,nombre', 'tenant_id,id'],
            'fks' => [],
        ],
        'man_plantilla_puntos' => [
            'columnas' => ['id', 'tenant_id', 'plantilla_id', 'orden', 'etiqueta'],
            'unicos' => ['plantilla_id,orden'],
            'fks' => ['tenant_id,plantilla_id>man_plantillas(tenant_id,id):cascade'],
        ],
        'man_equipos' => [
            'columnas' => ['id', 'tenant_id', 'codigo', 'nombre', 'categoria', 'marca', 'modelo', 'serie', 'cliente_id', 'ubicacion', 'estado', 'criticidad', 'intervalo_dias', 'proxima_preventiva', 'ultima_mantencion', 'plantilla_id', 'notas', 'qr_token_hash', 'qr_emitido_en', 'qr_revocado_en'],
            'unicos' => ['tenant_id,codigo', 'qr_token_hash', 'tenant_id,id'],
            'fks' => ['tenant_id,plantilla_id>man_plantillas(tenant_id,id):restrict'],
        ],
        'man_visitas' => [
            'columnas' => ['id', 'tenant_id', 'numero', 'cita_id', 'equipo_id', 'recurso_id', 'tipo', 'prioridad', 'estado', 'instrucciones', 'trabajo_realizado', 'mano_obra_clp', 'recibido_por', 'nota_recepcion', 'aceptacion_registrada_por', 'minutos_reales', 'iniciada_en', 'finalizada_en', 'motivo_cancelacion', 'informe_documento_id'],
            'unicos' => ['tenant_id,numero', 'cita_id', 'tenant_id,id'],
            'fks' => ['aceptacion_registrada_por>users(id):set null', 'tenant_id,equipo_id>man_equipos(tenant_id,id):restrict'],
        ],
        'man_visita_puntos' => [
            'columnas' => ['id', 'tenant_id', 'visita_id', 'orden', 'etiqueta', 'resultado', 'nota', 'marcado_por', 'marcado_en'],
            'unicos' => ['visita_id,orden', 'tenant_id,id'],
            'fks' => ['marcado_por>users(id):set null', 'tenant_id,visita_id>man_visitas(tenant_id,id):cascade'],
        ],
        'man_materiales' => [
            'columnas' => ['id', 'tenant_id', 'visita_id', 'nombre', 'cantidad', 'costo_unitario_clp', 'creado_por'],
            'unicos' => [],
            'fks' => ['creado_por>users(id):set null', 'tenant_id,visita_id>man_visitas(tenant_id,id):cascade'],
        ],
        'man_incidentes' => [
            'columnas' => ['id', 'tenant_id', 'equipo_id', 'visita_id', 'punto_id', 'titulo', 'severidad', 'estado', 'resolucion', 'abierto_en', 'abierto_por', 'cerrado_en', 'cerrado_por'],
            'unicos' => [],
            'fks' => [
                'abierto_por>users(id):set null',
                'cerrado_por>users(id):set null',
                'tenant_id,equipo_id>man_equipos(tenant_id,id):restrict',
                'tenant_id,punto_id>man_visita_puntos(tenant_id,id):restrict',
                'tenant_id,visita_id>man_visitas(tenant_id,id):restrict',
            ],
        ],
        'man_notas' => [
            'columnas' => ['id', 'tenant_id', 'visita_id', 'texto', 'autor_id', 'creado_en'],
            'unicos' => [],
            'fks' => ['autor_id>users(id):set null', 'tenant_id,visita_id>man_visitas(tenant_id,id):cascade'],
        ],
    ];
}

function mantPlantilla(string $tenant): string
{
    $id = (string) Str::ulid();
    DB::table('man_plantillas')->insert([
        'id' => $id, 'tenant_id' => $tenant, 'nombre' => 'General '.Str::random(6), 'activa' => true,
        'created_at' => now(), 'updated_at' => now(),
    ]);

    return $id;
}

function mantPlantillaPunto(string $tenant, string $plantillaId, int $orden): string
{
    $id = (string) Str::ulid();
    DB::table('man_plantilla_puntos')->insert([
        'id' => $id, 'tenant_id' => $tenant, 'plantilla_id' => $plantillaId, 'orden' => $orden, 'etiqueta' => 'Revisar filtro',
    ]);

    return $id;
}

function mantEquipo(string $tenant, string $plantillaId, string $codigo): string
{
    $id = (string) Str::ulid();
    DB::table('man_equipos')->insert([
        'id' => $id, 'tenant_id' => $tenant, 'codigo' => $codigo, 'nombre' => 'Equipo de prueba',
        'cliente_id' => (string) Str::ulid(), 'estado' => 'operativo', 'criticidad' => 'normal',
        'intervalo_dias' => 90, 'proxima_preventiva' => '2026-12-15', 'plantilla_id' => $plantillaId,
        'qr_token_hash' => hash('sha256', $id), 'created_at' => now(), 'updated_at' => now(),
    ]);

    return $id;
}

function mantVisita(string $tenant, string $equipoId, int $numero, ?string $citaId = null): string
{
    $id = (string) Str::ulid();
    DB::table('man_visitas')->insert([
        'id' => $id, 'tenant_id' => $tenant, 'numero' => $numero, 'cita_id' => $citaId ?? (string) Str::ulid(),
        'equipo_id' => $equipoId, 'recurso_id' => (string) Str::ulid(), 'tipo' => 'preventiva',
        'prioridad' => 'normal', 'estado' => 'programada', 'created_at' => now(), 'updated_at' => now(),
    ]);

    return $id;
}

function mantPunto(string $tenant, string $visitaId, int $orden): string
{
    $id = (string) Str::ulid();
    DB::table('man_visita_puntos')->insert([
        'id' => $id, 'tenant_id' => $tenant, 'visita_id' => $visitaId, 'orden' => $orden,
        'etiqueta' => 'Revisar filtro', 'resultado' => 'pendiente',
    ]);

    return $id;
}

function mantMaterial(string $tenant, string $visitaId): string
{
    $id = (string) Str::ulid();
    DB::table('man_materiales')->insert([
        'id' => $id, 'tenant_id' => $tenant, 'visita_id' => $visitaId, 'nombre' => 'Filtro', 'cantidad' => 2,
        'costo_unitario_clp' => 3500, 'created_at' => now(), 'updated_at' => now(),
    ]);

    return $id;
}

function mantNota(string $tenant, string $visitaId): string
{
    $id = (string) Str::ulid();
    DB::table('man_notas')->insert([
        'id' => $id, 'tenant_id' => $tenant, 'visita_id' => $visitaId, 'texto' => 'Nota de prueba', 'creado_en' => now(),
    ]);

    return $id;
}

function mantIncidente(string $tenant, string $equipoId, ?string $visitaId = null, ?string $puntoId = null): string
{
    $id = (string) Str::ulid();
    DB::table('man_incidentes')->insert([
        'id' => $id, 'tenant_id' => $tenant, 'equipo_id' => $equipoId, 'visita_id' => $visitaId, 'punto_id' => $puntoId,
        'titulo' => 'Incidente de prueba', 'severidad' => 'normal', 'estado' => 'abierto', 'abierto_en' => now(),
    ]);

    return $id;
}

/**
 * Una cadena completa y coherente de un solo tenant.
 *
 * @return array{plantilla: string, equipo: string, visita: string, punto: string}
 */
function mantCadena(string $tenant): array
{
    $plantilla = mantPlantilla($tenant);
    $equipo = mantEquipo($tenant, $plantilla, 'EQ-'.Str::random(8));
    $visita = mantVisita($tenant, $equipo, random_int(100_000, 900_000_000));

    return ['plantilla' => $plantilla, 'equipo' => $equipo, 'visita' => $visita, 'punto' => mantPunto($tenant, $visita, 1)];
}

/**
 * @param  array{plantilla: string, equipo: string, visita: string, punto: string}  $propia  cadena del tenant T1
 * @param  array{plantilla: string, equipo: string, visita: string, punto: string}  $ajena  cadena del tenant T2
 */
function mantInsertarCruzado(string $caso, array $propia, array $ajena): void
{
    match ($caso) {
        'equipo con plantilla ajena' => mantEquipo('T1', $ajena['plantilla'], 'EQ-CRUZ'),
        'punto de plantilla con plantilla ajena' => mantPlantillaPunto('T1', $ajena['plantilla'], 1),
        'visita con equipo ajeno' => mantVisita('T1', $ajena['equipo'], 700_001),
        'punto de visita con visita ajena' => mantPunto('T1', $ajena['visita'], 2),
        'material con visita ajena' => mantMaterial('T1', $ajena['visita']),
        'nota con visita ajena' => mantNota('T1', $ajena['visita']),
        'incidente con equipo ajeno' => mantIncidente('T1', $ajena['equipo']),
        'incidente con visita ajena' => mantIncidente('T1', $propia['equipo'], $ajena['visita']),
        'incidente con punto ajeno' => mantIncidente('T1', $propia['equipo'], $propia['visita'], $ajena['punto']),
    };
}

it('crea las tablas del módulo con tenant_id en todas, también en las hijas', function (): void {
    Arranque::prepararBase();

    foreach (mantTablas() as $tabla) {
        expect(Schema::hasTable($tabla))->toBeTrue($tabla)
            ->and(Schema::hasColumn($tabla, 'tenant_id'))->toBeTrue($tabla);
    }

    expect(Schema::hasTable('man_fotos'))->toBeFalse();
});

it('cada tabla trae sus columnas clave, únicos y claves foráneas', function (string $tabla): void {
    Arranque::prepararBase();
    $esperado = mantEsperado()[$tabla];

    $columnas = array_column(Schema::getColumns($tabla), 'name');
    $unicos = collect(Schema::getIndexes($tabla))
        ->filter(fn (array $indice): bool => $indice['unique'] && ! $indice['primary'])
        ->map(fn (array $indice): string => implode(',', $indice['columns']))
        ->sort()->values()->all();
    $fks = collect(Schema::getForeignKeys($tabla))
        ->map(fn (array $fk): string => implode(',', $fk['columns']).'>'.$fk['foreign_table'].'('.implode(',', $fk['foreign_columns']).'):'.strtolower((string) $fk['on_delete']))
        ->sort()->values()->all();

    expect($columnas)->toContain(...$esperado['columnas'])
        ->and($unicos)->toBe(collect($esperado['unicos'])->sort()->values()->all())
        ->and($fks)->toBe(collect($esperado['fks'])->sort()->values()->all());
})->with(array_keys(mantEsperado()));

it('las columnas opcionales admiten nulo y las obligatorias no', function (): void {
    Arranque::prepararBase();
    $nulable = fn (string $tabla, string $columna): bool => (bool) collect(Schema::getColumns($tabla))->firstWhere('name', $columna)['nullable'];

    expect($nulable('man_equipos', 'ultima_mantencion'))->toBeTrue()
        ->and($nulable('man_equipos', 'proxima_preventiva'))->toBeFalse()
        ->and($nulable('man_equipos', 'plantilla_id'))->toBeFalse()
        ->and($nulable('man_visitas', 'cita_id'))->toBeFalse()
        ->and($nulable('man_visitas', 'informe_documento_id'))->toBeTrue()
        ->and($nulable('man_incidentes', 'equipo_id'))->toBeFalse()
        ->and($nulable('man_incidentes', 'visita_id'))->toBeTrue()
        ->and($nulable('man_incidentes', 'punto_id'))->toBeTrue();
});

it('el código de equipo es único por tenant, no global', function (): void {
    Arranque::prepararBase();
    $plantilla = mantPlantilla('T1');
    mantEquipo('T1', $plantilla, 'EQ-001');
    mantEquipo('T2', mantPlantilla('T2'), 'EQ-001');

    expect(DB::table('man_equipos')->where('codigo', 'EQ-001')->count())->toBe(2)
        ->and(fn () => DB::transaction(fn () => mantEquipo('T1', $plantilla, 'EQ-001')))
        ->toThrow(UniqueConstraintViolationException::class);
});

it('el número de visita es único por tenant y una cita no se repite', function (): void {
    Arranque::prepararBase();
    $equipo = mantEquipo('T1', mantPlantilla('T1'), 'EQ-001');
    $equipoB = mantEquipo('T2', mantPlantilla('T2'), 'EQ-001');
    $cita = (string) Str::ulid();
    mantVisita('T1', $equipo, 3001, $cita);
    mantVisita('T2', $equipoB, 3001);

    expect(DB::table('man_visitas')->where('numero', 3001)->count())->toBe(2)
        ->and(fn () => DB::transaction(fn () => mantVisita('T1', $equipo, 3001)))
        ->toThrow(UniqueConstraintViolationException::class)
        ->and(fn () => DB::transaction(fn () => mantVisita('T1', $equipo, 3002, $cita)))
        ->toThrow(UniqueConstraintViolationException::class);
});

it('las referencias a piezas comunes todavía no llevan clave foránea', function (): void {
    Arranque::prepararBase();

    $equipos = collect(Schema::getForeignKeys('man_equipos'))->pluck('foreign_table')->all();
    $visitas = collect(Schema::getForeignKeys('man_visitas'))->pluck('foreign_table')->all();

    expect($equipos)->toContain('man_plantillas')->not->toContain('cli_clientes')
        ->and($visitas)->toContain('man_equipos')->not->toContain('age_citas')->not->toContain('doc_documentos');
});

it('rechaza referencias entre tenants', function (string $caso): void {
    Arranque::prepararBase();
    $propia = mantCadena('T1');
    $ajena = mantCadena('T2');

    expect(fn () => DB::transaction(fn () => mantInsertarCruzado($caso, $propia, $ajena)))
        ->toThrow(QueryException::class);
})->with([
    'equipo con plantilla ajena',
    'punto de plantilla con plantilla ajena',
    'visita con equipo ajeno',
    'punto de visita con visita ajena',
    'material con visita ajena',
    'nota con visita ajena',
    'incidente con equipo ajeno',
    'incidente con visita ajena',
    'incidente con punto ajeno',
]);

it('las mismas referencias dentro de un solo tenant sí entran', function (): void {
    Arranque::prepararBase();
    $cadena = mantCadena('T1');

    mantPlantillaPunto('T1', $cadena['plantilla'], 1);
    mantMaterial('T1', $cadena['visita']);
    mantNota('T1', $cadena['visita']);
    mantIncidente('T1', $cadena['equipo'], $cadena['visita'], $cadena['punto']);
    mantIncidente('T1', $cadena['equipo']);

    expect(DB::table('man_incidentes')->where('tenant_id', 'T1')->count())->toBe(2)
        ->and(DB::table('man_incidentes')->whereNull('visita_id')->count())->toBe(1);
});

it('no borra lo que otras filas todavía usan', function (string $caso): void {
    Arranque::prepararBase();
    $cadena = mantCadena('T1');
    mantIncidente('T1', $cadena['equipo'], $cadena['visita'], $cadena['punto']);

    $borrar = match ($caso) {
        'equipo con visitas' => fn () => DB::table('man_equipos')->where('id', $cadena['equipo'])->delete(),
        'plantilla con equipos' => fn () => DB::table('man_plantillas')->where('id', $cadena['plantilla'])->delete(),
        'visita con incidentes' => fn () => DB::table('man_visitas')->where('id', $cadena['visita'])->delete(),
        'punto con incidentes' => fn () => DB::table('man_visita_puntos')->where('id', $cadena['punto'])->delete(),
    };

    expect(fn () => DB::transaction($borrar))->toThrow(QueryException::class);
})->with(['equipo con visitas', 'plantilla con equipos', 'visita con incidentes', 'punto con incidentes']);

it('borrar una visita borra sus puntos, materiales y notas', function (): void {
    Arranque::prepararBase();
    $visita = mantVisita('T1', mantEquipo('T1', mantPlantilla('T1'), 'EQ-009'), 3005);
    mantPunto('T1', $visita, 1);
    mantMaterial('T1', $visita);
    mantNota('T1', $visita);

    DB::table('man_visitas')->where('id', $visita)->delete();

    expect(DB::table('man_visita_puntos')->where('visita_id', $visita)->count())->toBe(0)
        ->and(DB::table('man_materiales')->where('visita_id', $visita)->count())->toBe(0)
        ->and(DB::table('man_notas')->where('visita_id', $visita)->count())->toBe(0);
});

it('borrar una plantilla sin equipos borra sus puntos', function (): void {
    Arranque::prepararBase();
    $plantilla = mantPlantilla('T1');
    mantPlantillaPunto('T1', $plantilla, 1);

    DB::table('man_plantillas')->where('id', $plantilla)->delete();

    expect(DB::table('man_plantilla_puntos')->where('plantilla_id', $plantilla)->count())->toBe(0);
});

it('un esquema parcial se rehace entero', function (): void {
    Arranque::preparar();
    Arranque::migrarDesdeCero();
    Schema::drop('man_notas');
    expect(Arranque::tablasFaltantes())->toBe(['man_notas']);

    Arranque::prepararBase();

    expect(Arranque::tablasFaltantes())->toBe([]);
});

it('se revierte entero sin tocar las tablas del sistema', function (): void {
    Arranque::preparar();
    Arranque::migrarDesdeCero();

    expect(Artisan::call('migrate:rollback', ['--path' => [Arranque::RUTA_MIGRACIONES], '--force' => true]))->toBe(0);

    foreach (mantTablas() as $tabla) {
        expect(Schema::hasTable($tabla))->toBeFalse($tabla);
    }
    expect(Schema::hasTable('users'))->toBeTrue();

    Artisan::call('migrate', ['--path' => [Arranque::RUTA_MIGRACIONES], '--force' => true]);
    expect(Schema::hasTable('man_equipos'))->toBeTrue();
});
```

**Test estático sin base (agregar; escribirlo primero)**, `tests/Generador/Modulos/Mantenciones/MigracionesEstaticasTest.php`. Es lo que da rojo y
verde locales a las migraciones: lee los archivos, no abre base ni arranca el módulo.

```php
<?php

declare(strict_types=1);

use Tests\Generador\Modulos\Mantenciones\Arranque;

/** @return array<string, string> contenido de cada migración del módulo, por nombre de archivo */
function mantMigracionesComoTexto(): array
{
    $texto = [];

    foreach (glob(dirname(__DIR__, 4).'/presets/modulos/mantenciones/database/migrations/*.php') ?: [] as $ruta) {
        $texto[basename($ruta)] = (string) file_get_contents($ruta);
    }

    ksort($texto);

    return $texto;
}

/** @return list<string> */
function mantTablasEsperadas(): array
{
    return [
        'man_ajustes', 'man_tecnicos', 'man_plantillas', 'man_plantilla_puntos', 'man_equipos',
        'man_visitas', 'man_visita_puntos', 'man_materiales', 'man_incidentes', 'man_notas',
    ];
}

it('hay diez migraciones, una por tabla y en el orden del plan', function (): void {
    $esperadas = [];

    foreach (mantTablasEsperadas() as $indice => $tabla) {
        $esperadas[] = sprintf('%04d_create_%s_table.php', $indice + 1, $tabla);
    }

    expect(array_keys(mantMigracionesComoTexto()))->toBe($esperadas)
        ->and(Arranque::TABLAS)->toEqualCanonicalizing(mantTablasEsperadas());
});

it('cada migración crea su tabla con tenant_id de 64 y tiene down', function (): void {
    $textos = array_values(mantMigracionesComoTexto());

    foreach (mantTablasEsperadas() as $indice => $tabla) {
        expect($textos[$indice] ?? '')->toContain("'{$tabla}'")
            ->and($textos[$indice] ?? '')->toContain("string('tenant_id', 64)")
            ->and($textos[$indice] ?? '')->toContain('function down')
            ->and($textos[$indice] ?? '')->toContain('dropIfExists');
    }
});

it('son portables: sin SQL crudo ni enum de base', function (): void {
    foreach (mantMigracionesComoTexto() as $texto) {
        expect($texto)->not->toMatch('/DB::(statement|unprepared|raw)|->enum\(/');
    }
});

it('las claves internas son compuestas y ninguna usa nullOnDelete', function (): void {
    $todo = implode("\n", mantMigracionesComoTexto());

    expect($todo)->toContain("unique(['tenant_id', 'id'])")
        ->and($todo)->toContain("foreign(['tenant_id', 'plantilla_id'])")
        ->and($todo)->toContain("foreign(['tenant_id', 'visita_id'])")
        ->and($todo)->not->toMatch('/foreign\(\[\'tenant_id\'[^;]*nullOnDelete/');
});

it('man_fotos no se crea en esta ola', function (): void {
    expect(implode("\n", array_keys(mantMigracionesComoTexto())))->not->toContain('man_fotos');
});
```

**Rojo esperado:** `MigracionesEstaticasTest`: el primer test falla porque no hay migraciones (`[]` en lugar de las diez). `MigracionesDelModuloTest` (solo en el CI): `Failed asserting that false is true` con el mensaje `man_ajustes`, porque las tablas no existen.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR):
1. `V 4 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones && ./vendor/bin/pest tests/Generador/Modulos/Mantenciones/MigracionesEstaticasTest.php'` → falla: no hay migraciones (`[]` en lugar de las diez).
2. Implementar.
3. El mismo comando sin `--rojo` → `Tests:    5 passed`.
4. `V 4 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones && find presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.
5. **Solo en el CI del PR (no se corre aquí, necesita base de datos):** `MigracionesDelModuloTest.php` (`Tests:    33 passed`, escrito literal arriba: crea las tablas con `migrate:fresh`, únicos, FK compuestas, borrados, rollback). Lo local para las migraciones es `MigracionesEstaticasTest`; el comportamiento sobre base lo verifica el CI.

**Commit:** `feat(mantenciones): migraciones man_* portables con tenant en todas las tablas`.

## Tarea 5: lector y validador del respaldo `hefesto-mantenciones` v1

**Archivos** (en `src/Importacion/`)
- `RespaldoInvalido.php`: extiende `\DomainException`, con `public readonly string $codigo`; el mensaje es el código.
- `RespaldoLeido.php`: `final readonly`, con `string $sha256` y `array<string, mixed> $estado`.
- `LectorDeRespaldo.php`: `static leer(string $ruta, int $maximoBytes = 52_428_800): RespaldoLeido`.
  - **Provisional**: lo reemplaza `Fuente\ArchivoDeRespaldo` de la pieza `importador` cuando esté en develop.
  - **Lectura acotada y sin carrera (Copilot ronda 1, obj. 2).** Abre el archivo **una sola vez** con `fopen($ruta, 'rb')` y todo lo demás se hace sobre ese descriptor, en este orden, siempre con `fclose` en un `finally`:
    1. no existe, no abre o no se puede leer → `archivo:no_legible`;
    2. enlace simbólico → `archivo:no_legible`. Se detecta con `lstat($ruta)` de tipo enlace (`mode & 0170000 === 0120000`) o con `dev`/`ino` de `lstat($ruta)` distintos de los de `fstat($descriptor)` (el archivo cambió entre `lstat` y `fopen`);
    3. `fstat($descriptor)['size'] > $maximoBytes` → `archivo:tamano`;
    4. lee con `stream_get_contents($descriptor, $maximoBytes + 1)`, nunca más. Si trae más de `$maximoBytes` bytes (un archivo que creció durante la lectura o un dispositivo sin fin) → `archivo:tamano`. No se vuelve a abrir el archivo: el `sha256` y el JSON salen de los bytes ya leídos.
  - Después, sobre los bytes leídos:
    5. JSON inválido (profundidad 64, `JSON_THROW_ON_ERROR`) → `json:invalido`;
    6. lo decodificado no es un objeto → `formato:incompatible`;
    7. **Si trae `state` como array, es un sobre** y se valida en este orden:
       - `format` distinto de `hefesto-mantenciones` → `formato:incompatible`;
       - `version` ausente o distinta de `1` en forma estricta (`=== 1`; ni `"1"` ni `1.0`) → `formato:version`;
       - `exportedAt` es opcional; si viene debe ser un texto ISO 8601 estricto, `AAAA-MM-DDTHH:MM:SS` con fracción opcional de 1 a 3 dígitos y zona obligatoria (`Z` o `±HH:MM`), con fecha real (`checkdate`) y hora de 00:00:00 a 23:59:59. Si no, `sobre.exportedAt:fecha`. Un valor que no es texto también falla;
       - `state.format` distinto de `hefesto-mantenciones` → `formato:incompatible`;
       - `state.schemaVersion !== 1` → `formato:version`. El resultado es `state`.
    8. **Si no trae `state` como array, es un estado suelto**: `format` distinto → `formato:incompatible` y `schemaVersion !== 1` → `formato:version`. El resultado es el objeto entero.
- `ValidadorDeEstado.php`: `static validar(mixed $estado, ?int $fotosMax = null, ?int $maximoBytesFoto = null): list<string>`.
  - Los topes `null` salen de la configuración: `config('mantenciones.fotos_max')` y `config('mantenciones.importacion.max_bytes_foto')`.
  - Port de `validateTransfer` (`transfer.ts:2`) que **reúne todos los errores** en vez de parar en el primero, más las reglas de dominio M3, M4 y M5.
  - Formato de cada código: `ruta:motivo`, por ejemplo `assets[0].customerId:referencia`. **Nunca** lleva valores. Tampoco se interpolan valores del archivo en ningún otro lugar (ni siquiera claves de objetos anidados).
  - **Orden de los errores** (lo fija el test con listas exactas): `format`, `schemaVersion`, `settings`, y después las colecciones en este orden: `customers`, `technicians`, `templates`, `assets`, `visits`, `incidents`, `audit`. Dentro de cada elemento, los campos en el orden de la lista de reglas de abajo.
  - **Referencias:** un id inválido o duplicado no entra al conjunto de ids de su colección, así que lo que lo referencia informa `:referencia`. Si la colección referenciada no es una lista, no se informan referencias hacia ella (evita ruido en cascada).
  - **Números:** todo número se valida con `Normalizar::entero`, que acepta `12` y `12.0` pero no `12.7`.
  - Reglas:
    - `estado:no_es_objeto`;
    - `format:valor`, `schemaVersion:valor`;
    - `<col>:no_es_lista` para las 7 colecciones;
    - `<col>[i].id:invalido` (no es texto o está vacío) y `:duplicado`;
    - `settings.name:falta`;
    - plantillas: `templates[i].items:invalido` (no es lista, está vacía o tiene algo que no es texto) y `:rango` (más de 40 puntos);
    - equipos:
      - `assets[i].customerId:referencia` y `templateId:referencia`;
      - `code:falta` y `code:duplicado`;
      - `interval:rango` (entero de 1 a 10 000 000);
      - `nextDue:fecha` y `lastService:fecha` (fecha real; `lastService` acepta `''`);
      - `status:valor` y `criticality:valor`;
    - visitas:
      - `visits[i].assetId:referencia` y `technicianId:referencia`;
      - `id:formato` (`^[1-9]\d{0,8}$`: sin ceros a la izquierda y hasta 9 dígitos, para que entre sin pérdida en `numero ubigint` y en `siguienteNumeroVisita`);
      - `status:valor`, `type:valor` y `priority:valor`;
      - `date:fecha`;
      - `time:formato`, `duration:rango` y `time:otro_dia`, vía `VentanaDeVisita` (los códigos de `VisitaInvalida` `hora:formato`, `duracion:rango` y `fin:otro_dia` se traducen a esos); se informa solo el primero que falle;
      - `checklist:no_es_lista`, `photos:no_es_lista`, `materials:no_es_lista` e `history:no_es_lista`;
      - `checklist[j].result:valor`;
      - `photos:rango` (más de `$fotosMax` fotos en la visita; si se excede no se revisa cada foto);
      - por cada foto, en este orden y parando en el primer fallo: `photos[j].data:formato` (prefijo `^data:image/(jpeg|png|webp);base64,`), `photos[j].data:tamano` (tamaño decodificado estimado `intdiv(strlen($carga) * 3, 4)` mayor que `$maximoBytesFoto`; **se comprueba antes de decodificar**) y `photos[j].data:base64` (`base64_decode($carga, true) === false`);
      - `materials[j].qty:rango` (de 1 a 10 000 000) y `materials[j].cost:rango` (de 0 a 10 000 000);
      - `labor:rango`;
    - incidentes: `incidents[i].assetId:referencia`, `visitId:referencia` (solo si no está vacío) y `status:valor`.
  - Un tipo inesperado se informa como error; nunca lanza excepción.
- `tests/Generador/Modulos/Mantenciones/Fixtures/RespaldoSintetico.php`, literal:

```php
<?php

declare(strict_types=1);

namespace Tests\Generador\Modulos\Mantenciones\Fixtures;

/**
 * Respaldo `hefesto-mantenciones` v1 INVENTADO: ningún dato sale de un MVP real.
 * Correos @demo.invalid, teléfonos vacíos y nombres genéricos.
 */
final class RespaldoSintetico
{
    /** @return array<string, mixed> */
    public static function estado(): array
    {
        $foto = 'data:image/jpeg;base64,'.base64_encode(self::jpegConExif());
        $equipo = fn (string $id, string $codigo, string $nombre, string $cliente, string $estado, string $criticidad, int $intervalo, string $proxima, string $ultima, string $plantilla): array => [
            'id' => $id, 'code' => $codigo, 'name' => $nombre, 'category' => 'General', 'brand' => 'Marca A',
            'model' => 'M-1', 'serial' => 'S-'.$id, 'customerId' => $cliente, 'location' => 'Piso 1',
            'status' => $estado, 'criticality' => $criticidad, 'interval' => $intervalo, 'nextDue' => $proxima,
            'lastService' => $ultima, 'templateId' => $plantilla, 'notes' => '',
        ];

        return [
            'format' => 'hefesto-mantenciones',
            'schemaVersion' => 1,
            'demo' => true,
            'settings' => ['name' => 'Empresa Demo', 'email' => 'empresa@demo.invalid', 'phone' => '', 'address' => 'Ciudad de prueba'],
            'customers' => [
                ['id' => 'c1', 'name' => 'Cliente Uno SpA', 'contact' => 'Contacto Uno', 'email' => 'contacto.uno@demo.invalid', 'phone' => '', 'address' => 'Dirección de prueba 1'],
                ['id' => 'c2', 'name' => 'Cliente Dos Ltda', 'contact' => '', 'email' => '', 'phone' => '', 'address' => 'Dirección de prueba 2'],
            ],
            'technicians' => [
                ['id' => 't1', 'name' => 'Técnico Uno', 'specialty' => 'Climatización', 'phone' => ''],
                ['id' => 't2', 'name' => 'Técnico Dos', 'specialty' => 'Electricidad', 'phone' => ''],
            ],
            'templates' => [
                ['id' => 'p1', 'name' => 'Climatización', 'items' => ['Revisar filtro', 'Medir presión', 'Limpiar serpentín']],
                ['id' => 'p2', 'name' => 'General', 'items' => ['Inspección visual']],
            ],
            'assets' => [
                $equipo('a1', 'EQ-001', 'Split sala 1', 'c1', 'Operativo', 'Alta', 90, '2026-12-15', '2026-09-16', 'p1'),
                $equipo('a2', 'EQ-002', 'Tablero general', 'c1', 'Requiere atención', 'Normal', 180, '2027-01-10', '', 'p2'),
                $equipo('a3', 'EQ-003', 'Extractor cocina', 'c2', 'Fuera de servicio', 'Normal', 30, '2026-12-05', '', 'p2'),
            ],
            'visits' => [
                [
                    'id' => '3001', 'assetId' => 'a1', 'technicianId' => 't1', 'date' => '2026-11-20', 'time' => '09:00',
                    'duration' => 90, 'type' => 'Preventiva', 'priority' => 'Normal', 'status' => 'Completada',
                    'checklist' => [
                        ['id' => 'k1', 'label' => 'Revisar filtro', 'result' => 'Cumple', 'note' => ''],
                        ['id' => 'k2', 'label' => 'Medir presión', 'result' => 'Cumple', 'note' => ''],
                        ['id' => 'k3', 'label' => 'Limpiar serpentín', 'result' => 'No aplica', 'note' => ''],
                    ],
                    'photos' => [['id' => 'f1', 'name' => 'filtro.jpg', 'data' => $foto]],
                    'notes' => 'Llevar escalera', 'work' => 'Se limpió el filtro y se midió la presión.',
                    'materials' => [
                        ['id' => 'm1', 'name' => 'Filtro', 'qty' => 2, 'cost' => 3500],
                        ['id' => 'm2', 'name' => 'Refrigerante', 'qty' => 1, 'cost' => 12000],
                    ],
                    'labor' => 25000, 'startedAt' => '2026-11-20T12:05:00.000Z', 'finishedAt' => '2026-11-20T13:20:00.000Z',
                    'receiver' => 'Recepción Uno', 'receiptNote' => '', 'acceptanceRecordedBy' => 'Técnico Uno', 'actualMinutes' => 75,
                    'history' => [
                        ['date' => '2026-11-15T14:00:00.000Z', 'text' => 'Visita programada'],
                        ['date' => '2026-11-20T13:20:00.000Z', 'text' => 'Visita completada'],
                    ],
                ],
                [
                    'id' => '3002', 'assetId' => 'a2', 'technicianId' => 't2', 'date' => '2026-11-25', 'time' => '10:30',
                    'duration' => 60, 'type' => 'Correctiva', 'priority' => 'Urgente', 'status' => 'Observada',
                    'checklist' => [['id' => 'k4', 'label' => 'Inspección visual', 'result' => 'No cumple', 'note' => 'Borne suelto']],
                    'photos' => [], 'notes' => '', 'work' => 'Se ajustó el borne; queda pendiente el cambio.',
                    'materials' => [['id' => 'm3', 'name' => 'Borne', 'qty' => 1, 'cost' => 4990]],
                    'labor' => 18000, 'startedAt' => '2026-11-25T13:35:00.000Z', 'finishedAt' => '2026-11-25T14:25:00.000Z',
                    'receiver' => 'Recepción Dos', 'receiptNote' => 'Sin observaciones', 'acceptanceRecordedBy' => 'Técnico Dos', 'actualMinutes' => 50,
                    'history' => [['date' => '2026-11-24T15:00:00.000Z', 'text' => 'Visita programada']],
                ],
                [
                    'id' => '3003', 'assetId' => 'a3', 'technicianId' => 't1', 'date' => '2026-12-05', 'time' => '15:00',
                    'duration' => 120, 'type' => 'Preventiva', 'priority' => 'Normal', 'status' => 'Programada',
                    'checklist' => [['id' => 'k5', 'label' => 'Inspección visual', 'result' => 'Pendiente', 'note' => '']],
                    'photos' => [], 'notes' => '', 'work' => '', 'materials' => [], 'labor' => 0,
                    'startedAt' => '', 'finishedAt' => '', 'receiver' => '', 'receiptNote' => '', 'acceptanceRecordedBy' => '',
                    'actualMinutes' => 0, 'history' => [],
                ],
            ],
            'incidents' => [
                ['id' => 'i1', 'assetId' => 'a2', 'visitId' => '3002', 'title' => 'Inspección visual', 'severity' => 'Normal', 'status' => 'Abierta', 'created' => '2026-11-25T14:25:00.000Z', 'resolution' => '', 'closedAt' => ''],
                ['id' => 'i2', 'assetId' => 'a1', 'visitId' => '', 'title' => 'Ruido en ventilador', 'severity' => 'Alta', 'status' => 'Resuelta', 'created' => '2026-10-01T12:00:00.000Z', 'resolution' => 'Se ajustó el soporte.', 'closedAt' => '2026-10-02T12:00:00.000Z'],
            ],
            'audit' => [
                ['id' => 'u1', 'date' => '2026-11-20T13:20:00.000Z', 'actor' => 'tecnico.uno@demo.invalid', 'action' => 'close', 'reference' => '3001', 'detail' => 'Recepción Uno'],
                ['id' => 'u2', 'date' => '2026-11-25T14:25:00.000Z', 'actor' => 'tecnico.dos@demo.invalid', 'action' => 'close', 'reference' => '3002', 'detail' => 'Recepción Dos'],
            ],
        ];
    }

    /** @return array<string, mixed> */
    public static function sobre(): array
    {
        return ['format' => 'hefesto-mantenciones', 'version' => 1, 'exportedAt' => '2026-12-01T12:00:00.000Z', 'state' => self::estado()];
    }

    /** @param array<string, mixed> $contenido */
    public static function escribir(array $contenido): string
    {
        $ruta = storage_path('framework/testing/mant-respaldo-'.bin2hex(random_bytes(6)).'.json');
        file_put_contents($ruta, json_encode($contenido, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE));

        return $ruta;
    }

    /** JPEG de 8×8 con un segmento APP1 «Exif» que trae la marca «GPS»: debe salir limpio. */
    public static function jpegConExif(): string
    {
        $imagen = imagecreatetruecolor(8, 8);
        imagefill($imagen, 0, 0, (int) imagecolorallocate($imagen, 200, 30, 30));
        ob_start();
        imagejpeg($imagen, null, 90);
        $jpeg = (string) ob_get_clean();
        $app1 = "Exif\x00\x00"."MM\x00\x2A\x00\x00\x00\x08".'GPS-PRUEBA-0000';

        return substr($jpeg, 0, 2)."\xFF\xE1".pack('n', strlen($app1) + 2).$app1.substr($jpeg, 2);
    }
}
```

**Test de aceptación**: `tests/Generador/Modulos/Mantenciones/LectorYValidadorDeRespaldoTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Mantenciones\Importacion\LectorDeRespaldo;
use Hefesto\Modulos\Mantenciones\Importacion\RespaldoInvalido;
use Hefesto\Modulos\Mantenciones\Importacion\ValidadorDeEstado;
use Illuminate\Support\Facades\File;
use Tests\Generador\Modulos\Mantenciones\Arranque;
use Tests\Generador\Modulos\Mantenciones\Fixtures\RespaldoSintetico;

beforeEach(function (): void {
    Arranque::preparar();
    File::ensureDirectoryExists(storage_path('framework/testing'));
});

afterEach(function (): void {
    foreach (glob(storage_path('framework/testing/mant-respaldo-*.json')) ?: [] as $archivo) {
        @unlink($archivo);
    }
});

/** Escribe un texto crudo en un archivo de prueba y devuelve su ruta. */
function mantArchivo(string $contenido): string
{
    $ruta = storage_path('framework/testing/mant-respaldo-'.bin2hex(random_bytes(6)).'.json');
    file_put_contents($ruta, $contenido);

    return $ruta;
}

/** Sobre mínimo con una cabecera a medida (por ejemplo `"version":2`) y un estado mínimo válido en formato. */
function mantSobreJson(string $cabecera): string
{
    return '{"format":"hefesto-mantenciones",'.$cabecera.',"state":{"format":"hefesto-mantenciones","schemaVersion":1}}';
}

/**
 * Cambia el valor en una ruta con puntos (`visits.0.photos.0.data`) o lo borra si el valor es `@@borrar@@`.
 *
 * @param  array<string, mixed>  $estado
 * @return array<string, mixed>
 */
function mantMutar(array $estado, string $ruta, mixed $valor): array
{
    $claves = explode('.', $ruta);
    $ultima = (string) array_pop($claves);
    $nodo = &$estado;
    foreach ($claves as $clave) {
        $nodo = &$nodo[$clave];
    }
    if ($valor === '@@borrar@@') {
        unset($nodo[$ultima]);
    } else {
        $nodo[$ultima] = $valor;
    }

    return $estado;
}

it('lee el sobre de exportación y el estado suelto por igual', function (): void {
    $sobre = LectorDeRespaldo::leer(RespaldoSintetico::escribir(RespaldoSintetico::sobre()));
    $suelto = LectorDeRespaldo::leer(RespaldoSintetico::escribir(RespaldoSintetico::estado()));

    expect($sobre->estado['format'])->toBe('hefesto-mantenciones')
        ->and(array_keys($sobre->estado))->toEqual(array_keys($suelto->estado))
        ->and($sobre->sha256)->toMatch('/\A[0-9a-f]{64}\z/')
        ->and($sobre->sha256)->not->toBe($suelto->sha256);
});

it('rechaza lo que no es un respaldo de mantenciones v1', function (string $contenido, string $codigo): void {
    expect(fn () => LectorDeRespaldo::leer(mantArchivo($contenido)))->toThrow(RespaldoInvalido::class, $codigo);
})->with([
    'no es JSON' => ['{roto', 'json:invalido'],
    'es una lista' => ['[1,2]', 'formato:incompatible'],
    'otro formato' => ['{"format":"hefesto-distribuidora","schemaVersion":1}', 'formato:incompatible'],
    'sobre de otro formato' => ['{"format":"hefesto-soporte","state":{"format":"hefesto-mantenciones","schemaVersion":1}}', 'formato:incompatible'],
    'versión 2' => ['{"format":"hefesto-mantenciones","schemaVersion":2}', 'formato:version'],
    'versión como texto' => ['{"format":"hefesto-mantenciones","schemaVersion":"1"}', 'formato:version'],
    'sobre sin versión' => [mantSobreJson('"exportedAt":"2026-12-01T12:00:00Z"'), 'formato:version'],
    'sobre versión 2' => [mantSobreJson('"version":2'), 'formato:version'],
    'sobre versión como texto' => [mantSobreJson('"version":"1"'), 'formato:version'],
    'exportedAt con texto libre' => [mantSobreJson('"version":1,"exportedAt":"ayer"'), 'sobre.exportedAt:fecha'],
    'exportedAt solo con fecha' => [mantSobreJson('"version":1,"exportedAt":"2026-12-01"'), 'sobre.exportedAt:fecha'],
    'exportedAt con fecha imposible' => [mantSobreJson('"version":1,"exportedAt":"2026-02-31T10:00:00Z"'), 'sobre.exportedAt:fecha'],
    'exportedAt numérico' => [mantSobreJson('"version":1,"exportedAt":1764590400'), 'sobre.exportedAt:fecha'],
    'estado del sobre de otro formato' => ['{"format":"hefesto-mantenciones","version":1,"state":{"format":"hefesto-soporte","schemaVersion":1}}', 'formato:incompatible'],
]);

it('el sobre puede no traer exportedAt y acepta fechas con zona horaria', function (): void {
    $sin = LectorDeRespaldo::leer(mantArchivo(mantSobreJson('"version":1')));
    $conZona = LectorDeRespaldo::leer(mantArchivo(mantSobreJson('"version":1,"exportedAt":"2026-12-01T09:00:00-03:00"')));

    expect($sin->estado['schemaVersion'])->toBe(1)
        ->and($conZona->estado['schemaVersion'])->toBe(1);
});

it('no sigue enlaces simbólicos, no lee lo que pasa el tope ni lo que no existe', function (): void {
    $real = RespaldoSintetico::escribir(RespaldoSintetico::sobre());
    $enlace = storage_path('framework/testing/mant-respaldo-enlace.json');
    @unlink($enlace);
    symlink($real, $enlace);

    expect(fn () => LectorDeRespaldo::leer($enlace))->toThrow(RespaldoInvalido::class, 'archivo:no_legible')
        ->and(fn () => LectorDeRespaldo::leer($real, 100))->toThrow(RespaldoInvalido::class, 'archivo:tamano')
        ->and(fn () => LectorDeRespaldo::leer(storage_path('framework/testing/mant-respaldo-no-existe.json')))
        ->toThrow(RespaldoInvalido::class, 'archivo:no_legible');
});

it('el tope de tamaño es inclusivo y cuenta bytes, no caracteres', function (): void {
    $json = '{"format":"hefesto-mantenciones","schemaVersion":1,"nota":"ñ"}';
    $ruta = mantArchivo($json);
    $bytes = strlen($json);

    expect(LectorDeRespaldo::leer($ruta, $bytes)->estado['schemaVersion'])->toBe(1)
        ->and(fn () => LectorDeRespaldo::leer($ruta, $bytes - 1))->toThrow(RespaldoInvalido::class, 'archivo:tamano');
});

it('lee como máximo el tope más un byte aunque la fuente no tenga fin', function (): void {
    expect(fn () => LectorDeRespaldo::leer('/dev/zero', 100))->toThrow(RespaldoInvalido::class, 'archivo:tamano');
});

it('el respaldo sintético es válido', function (): void {
    expect(ValidadorDeEstado::validar(RespaldoSintetico::estado()))->toBe([]);
});

it('acepta enteros escritos como 90.0, igual que el MVP', function (): void {
    $estado = mantMutar(RespaldoSintetico::estado(), 'assets.0.interval', 90.0);
    $estado = mantMutar($estado, 'visits.0.labor', 25000.0);

    expect(ValidadorDeEstado::validar($estado))->toBe([]);
});

it('informa cada problema con su ruta y código, y nada más', function (string $ruta, mixed $valor, array $codigos): void {
    $estado = mantMutar(RespaldoSintetico::estado(), $ruta, $valor);

    expect(ValidadorDeEstado::validar($estado))->toBe($codigos);
})->with([
    'colección que no es lista' => ['assets', 'x', ['assets:no_es_lista']],
    'falta una colección' => ['audit', '@@borrar@@', ['audit:no_es_lista']],
    'id duplicado' => ['customers.1.id', 'c1', ['customers[1].id:duplicado']],
    'id de técnico vacío (y sus visitas quedan sin técnico)' => ['technicians.0.id', '', ['technicians[0].id:invalido', 'visits[0].technicianId:referencia', 'visits[2].technicianId:referencia']],
    'id de auditoría vacío' => ['audit.0.id', '', ['audit[0].id:invalido']],
    'sin nombre de negocio' => ['settings.name', '', ['settings.name:falta']],
    'plantilla vacía' => ['templates.1.items', [], ['templates[1].items:invalido']],
    'plantilla de 41 puntos' => ['templates.0.items', array_fill(0, 41, 'Punto'), ['templates[0].items:rango']],
    'equipo con cliente inexistente' => ['assets.0.customerId', 'cliente-secreto-xyz', ['assets[0].customerId:referencia']],
    'equipo con plantilla inexistente' => ['assets.0.templateId', 'zz', ['assets[0].templateId:referencia']],
    'código repetido' => ['assets.1.code', 'EQ-001', ['assets[1].code:duplicado']],
    'intervalo cero' => ['assets.2.interval', 0, ['assets[2].interval:rango']],
    'intervalo con decimales' => ['assets.0.interval', 12.7, ['assets[0].interval:rango']],
    'próxima imposible' => ['assets.0.nextDue', '2026-02-31', ['assets[0].nextDue:fecha']],
    'estado de equipo inventado' => ['assets.0.status', 'Roto', ['assets[0].status:valor']],
    'visita con técnico inexistente' => ['visits.0.technicianId', 't9', ['visits[0].technicianId:referencia']],
    'número de visita no numérico' => ['visits.0.id', 'V-1', ['visits[0].id:formato']],
    'número de visita con cero a la izquierda' => ['visits.0.id', '03001', ['visits[0].id:formato']],
    'número de visita de diez dígitos' => ['visits.0.id', '1000000000', ['visits[0].id:formato']],
    'duración 481' => ['visits.1.duration', 481, ['visits[1].duration:rango']],
    'hora mal escrita' => ['visits.1.time', '9:30', ['visits[1].time:formato']],
    'estado de visita inventado' => ['visits.2.status', 'Pausada', ['visits[2].status:valor']],
    'tipo de visita inventado' => ['visits.0.type', 'Garantía', ['visits[0].type:valor']],
    'resultado inválido' => ['visits.0.checklist.0.result', 'Bien', ['visits[0].checklist[0].result:valor']],
    'foto que no es imagen aceptada' => ['visits.0.photos.0.data', 'data:image/svg+xml;base64,PHN2Zz4=', ['visits[0].photos[0].data:formato']],
    'nueve fotos en una visita' => ['visits.0.photos', array_fill(0, 9, ['id' => 'fx', 'name' => 'x.jpg', 'data' => 'data:image/jpeg;base64,AAAA']), ['visits[0].photos:rango']],
    'base64 inválido' => ['visits.0.photos.0.data', 'data:image/jpeg;base64,@@@@', ['visits[0].photos[0].data:base64']],
    'material con cantidad cero' => ['visits.0.materials.0.qty', 0, ['visits[0].materials[0].qty:rango']],
    'incidente con visita inexistente' => ['incidents.0.visitId', '9999', ['incidents[0].visitId:referencia']],
]);

it('rechaza una foto de más de 8 MiB antes de decodificarla', function (): void {
    $estado = mantMutar(RespaldoSintetico::estado(), 'visits.0.photos.0.data', 'data:image/png;base64,'.str_repeat('A', 11_300_000));

    expect(ValidadorDeEstado::validar($estado))->toBe(['visits[0].photos[0].data:tamano']);
});

it('los topes de fotos salen de la configuración del módulo', function (): void {
    config(['mantenciones.fotos_max' => 0]);
    expect(ValidadorDeEstado::validar(RespaldoSintetico::estado()))->toBe(['visits[0].photos:rango']);

    config(['mantenciones.fotos_max' => 8, 'mantenciones.importacion.max_bytes_foto' => 10]);
    expect(ValidadorDeEstado::validar(RespaldoSintetico::estado()))->toBe(['visits[0].photos[0].data:tamano'])
        ->and(ValidadorDeEstado::validar(RespaldoSintetico::estado(), 8, 8_388_608))->toBe([]);
});

it('ningún código lleva valores del archivo', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['assets'][0]['customerId'] = 'cliente-secreto-xyz';
    $estado['visits'][0]['time'] = 'Recepción Uno';

    $errores = implode("\n", ValidadorDeEstado::validar($estado));

    expect($errores)->toContain('assets[0].customerId:referencia')
        ->not->toContain('cliente-secreto-xyz')
        ->not->toContain('Recepción Uno');
});

it('ningún código filtra valores, con centinelas en varios campos y tipos anidados inesperados', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['customers'][0]['name'] = 'CENT-NOMBRE';
    $estado['customers'][0]['email'] = 'CENT-CORREO@demo.invalid';
    $estado['customers'][1]['id'] = ['CENT-ID' => ['CENT-ID-ANIDADO']];
    $estado['templates'][0]['items'] = [['CENT-ITEM'], 'Punto válido'];
    $estado['assets'][1]['status'] = ['CENT-ESTADO'];
    $estado['assets'][2]['interval'] = 'CENT-INTERVALO';
    $estado['visits'][0]['materials'][0]['qty'] = ['CENT-QTY' => ['CENT-ANIDADO']];
    $estado['visits'][0]['history'][0]['text'] = 'CENT-HISTORIAL';
    $estado['visits'][1]['checklist'][0]['note'] = 'CENT-NOTA';
    $estado['visits'][1]['photos'] = 'CENT-FOTOS';
    $estado['visits'][2]['time'] = ['CENT-HORA'];
    $estado['incidents'][0]['status'] = ['CENT-INCIDENTE'];

    $errores = ValidadorDeEstado::validar($estado);

    expect($errores)->not->toBe([])
        ->and(implode("\n", $errores))->not->toContain('CENT-')
        ->and(implode("\n", $errores))->not->toContain('demo.invalid');
    foreach ($errores as $codigo) {
        expect($codigo)->toMatch('/\A[A-Za-z]+(\[\d+\])?(\.[A-Za-z]+(\[\d+\])?)*:[a-z_]+\z/');
    }
});

it('no revienta con tipos inesperados', function (): void {
    expect(ValidadorDeEstado::validar(['format' => 'hefesto-mantenciones', 'schemaVersion' => 1, 'customers' => [null, 5]]))->not->toBe([])
        ->and(ValidadorDeEstado::validar('texto'))->toBe(['estado:no_es_objeto']);
});
```

**Rojo esperado:** `Class "Hefesto\Modulos\Mantenciones\Importacion\LectorDeRespaldo" not found`.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR):
1. `V 5 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones && ./vendor/bin/pest tests/Generador/Modulos/Mantenciones/LectorYValidadorDeRespaldoTest.php'`
2. Implementar.
3. El mismo comando sin `--rojo` → `Tests:    55 passed`.
4. `V 5 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones && find presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

**Commit:** `feat(mantenciones): lector y validador del respaldo del MVP, sin valores en los errores`.

## Tarea 6: plan de importación puro (estado → DTO), fotos limpias y cuadratura

**Archivos**
- `src/Dominio/Enums/EstadoIncidente.php`: casos `Abierto='abierto'`, `Resuelto='resuelto'`, `Descartado='descartado'`; `desdeMvp` acepta `Abierta` y `Resuelta`.
- DTOs `final readonly` en `src/Importacion/Dto/`, con los nombres que usa el test:

| DTO | Propiedades |
|---|---|
| `EmisorImportado` | `nombre`, `correo`, `telefono`, `direccion` |
| `ContactoImportado` | `nombre`, `correo`, `telefono` |
| `ClienteImportado` | `idExterno`, `nombre`, `direccion`, `?ContactoImportado contacto` (null si `contact` está vacío) |
| `TecnicoImportado` | `idExterno`, `nombre`, `especialidad`, `telefono` |
| `PlantillaImportada` | `idExterno`, `nombre`, `list<string> puntos` |
| `EquipoImportado` | `idExterno`, `codigo`, `nombre`, `categoria`, `marca`, `modelo`, `serie`, `clienteExterno`, `ubicacion`, `EstadoEquipo estado`, `Criticidad criticidad`, `int intervaloDias`, `proximaPreventiva`, `?string ultimaMantencion`, `plantillaExterna`, `notas` |
| `MaterialImportado` | `nombre`, `int cantidad`, `int costoUnitarioClp` |
| `NotaImportada` | `?CarbonImmutable fecha`, `texto` (máximo 2000) |
| `FotoImportada` | `nombreOriginal` (máximo 100), `mime`, `extension`, `sha256`, `binario` |
| `VisitaImportada` | `idExterno`, `int numero`, `equipoExterno`, `tecnicoExterno`, `fecha`, `hora`, `int duracion`, `TipoVisita tipo`, `Prioridad prioridad`, `EstadoVisita estado`, `list<PuntoDeChecklist> puntos`, `list<MaterialImportado> materiales`, `int manoObraClp`, `trabajoRealizado` (máximo 6000), `instrucciones`, `recibidoPor`, `notaRecepcion`, `?int minutosReales`, `?CarbonImmutable iniciadaEn`, `?CarbonImmutable finalizadaEn`, `list<NotaImportada> notas`, `list<FotoImportada> fotos` |
| `IncidenteImportado` | `idExterno`, `equipoExterno`, `?string visitaExterna`, `titulo`, `Severidad severidad`, `EstadoIncidente estado`, `resolucion`, `?CarbonImmutable abiertoEn`, `?CarbonImmutable cerradoEn` |
| `RegistroDeAuditoria` | `accion`, `referencia`, `fecha`. **Sin** `actor` ni `detail` (§2.5-4) |
| `Cuadratura` | `array<string,int> conteos`, `int manoObraClp`, `int materialesClp` |

- `src/Importacion/PlanDeImportacion.php`, `final readonly`:
  - propiedades `emisor`, `clientes`, `tecnicos`, `plantillas`, `equipos`, `visitas`, `incidentes`, `auditoria`, `cuadratura`, `int siguienteNumeroVisita` = `max(3000, números) + 1` (M7) y `list<string> fotosRechazadas`;
  - `public const CAMPOS_PERSONALES`, con la misma forma que `Mapeador::camposPersonales()` del borrador del importador. Mapa completo, en este orden (el test lo compara entero con `toBe`):
    - `settings.name` => `nombre`, `settings.email` => `correo`, `settings.phone` => `telefono`, `settings.address` => `texto`;
    - `customers.*.name` => `nombre`, `customers.*.contact` => `nombre`, `customers.*.email` => `correo`, `customers.*.phone` => `telefono`, `customers.*.address` => `texto`;
    - `technicians.*.name` => `nombre`, `technicians.*.phone` => `telefono` (la especialidad no es dato personal);
    - `assets.*.location` => `texto`;
    - `visits.*.receiver` => `nombre`, `visits.*.receiptNote` => `texto`, `visits.*.acceptanceRecordedBy` => `nombre`, `visits.*.history.*.text` => `texto` (los materiales no);
  - `static desde(array $estado, ?int $maximoPixelesFoto = null, ?int $fotosMax = null, ?int $maximoBytesFoto = null): self`. Un tope `null` sale de la configuración: `mantenciones.importacion.max_pixeles_foto`, `mantenciones.fotos_max` y `mantenciones.importacion.max_bytes_foto`.
- Reglas de `desde`:
  - Si `ValidadorDeEstado::validar($estado, $fotosMax, $maximoBytesFoto)` no devuelve vacío, lanza `RespaldoInvalido('estado:invalido')`.
  - Textos con `Normalizar::texto`, números con `Normalizar::entero`.
  - `history[]` pasa a `NotaImportada` (destino `man_notas`, PC anexo D P-7), **nunca** a `com_transiciones`.
  - Las fechas ISO vacías o inválidas quedan en null.
  - Fotos (ya validadas en cantidad, tamaño y base64): `base64_decode($carga, true)`, después `DecodificadorAcotado::preparar($bytes, $maximoPixelesFoto, $maximoBytesFoto)`. Si falla, se agrega `visits[i].photos[j]:rechazada` y nunca el contenido.
  - El orden de `conteos` es fijo, el que exige el test, y se cuenta sobre el **origen**. La cuadratura es Σ`labor` y Σ`qty×cost` del origen.
  - No se generan tokens QR (D-18) ni informes (D-15).

**Test de aceptación**: `tests/Generador/Modulos/Mantenciones/PlanDeImportacionTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Mantenciones\Dominio\Enums\Criticidad;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\EstadoEquipo;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\EstadoIncidente;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\EstadoVisita;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\Prioridad;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\ResultadoPunto;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\Severidad;
use Hefesto\Modulos\Mantenciones\Dominio\Enums\TipoVisita;
use Hefesto\Modulos\Mantenciones\Importacion\PlanDeImportacion;
use Hefesto\Modulos\Mantenciones\Importacion\RespaldoInvalido;
use Tests\Generador\Modulos\Mantenciones\Arranque;
use Tests\Generador\Modulos\Mantenciones\Fixtures\RespaldoSintetico;

beforeEach(function (): void {
    Arranque::preparar();
});

it('cuenta lo que hay en cada colección del origen', function (): void {
    $plan = PlanDeImportacion::desde(RespaldoSintetico::estado());

    expect($plan->cuadratura->conteos)->toBe([
        'customers' => 2, 'contacts' => 1, 'technicians' => 2, 'templates' => 2, 'template_items' => 4,
        'assets' => 3, 'visits' => 3, 'checklist' => 5, 'materials' => 3, 'photos' => 1, 'notes' => 3,
        'incidents' => 2, 'audit' => 2,
    ]);
});

it('cuadra mano de obra y materiales al peso', function (): void {
    $plan = PlanDeImportacion::desde(RespaldoSintetico::estado());

    expect($plan->cuadratura->manoObraClp)->toBe(43000)
        ->and($plan->cuadratura->materialesClp)->toBe(23990)
        ->and(array_sum(array_map(fn ($v): int => $v->manoObraClp, $plan->visitas)))->toBe(43000)
        ->and(array_sum(array_map(
            fn ($v): int => array_sum(array_map(fn ($m): int => $m->cantidad * $m->costoUnitarioClp, $v->materiales)),
            $plan->visitas,
        )))->toBe(23990);
});

it('traduce estados y conserva el número de visita del MVP', function (): void {
    $plan = PlanDeImportacion::desde(RespaldoSintetico::estado());
    $visitas = collect($plan->visitas)->keyBy('idExterno');
    $equipos = collect($plan->equipos)->keyBy('idExterno');
    $incidentes = collect($plan->incidentes)->keyBy('idExterno');

    expect($visitas['3001']->numero)->toBe(3001)
        ->and($visitas['3001']->estado)->toBe(EstadoVisita::Completada)
        ->and($visitas['3001']->finalizadaEn?->toIso8601ZuluString())->toBe('2026-11-20T13:20:00Z')
        ->and($visitas['3002']->estado)->toBe(EstadoVisita::Observada)
        ->and($visitas['3002']->tipo)->toBe(TipoVisita::Correctiva)
        ->and($visitas['3002']->prioridad)->toBe(Prioridad::Urgente)
        ->and($visitas['3002']->puntos[0]->resultado)->toBe(ResultadoPunto::NoCumple)
        ->and($visitas['3002']->puntos[0]->nota)->toBe('Borne suelto')
        ->and($visitas['3003']->estado)->toBe(EstadoVisita::Programada)
        ->and($visitas['3003']->iniciadaEn)->toBeNull()
        ->and($plan->siguienteNumeroVisita)->toBe(3004)
        ->and($equipos['a1']->criticidad)->toBe(Criticidad::Alta)
        ->and($equipos['a1']->intervaloDias)->toBe(90)
        ->and($equipos['a2']->estado)->toBe(EstadoEquipo::RequiereAtencion)
        ->and($equipos['a2']->ultimaMantencion)->toBeNull()
        ->and($equipos['a3']->estado)->toBe(EstadoEquipo::FueraServicio)
        ->and($incidentes['i1']->estado)->toBe(EstadoIncidente::Abierto)
        ->and($incidentes['i1']->visitaExterna)->toBe('3002')
        ->and($incidentes['i2']->estado)->toBe(EstadoIncidente::Resuelto)
        ->and($incidentes['i2']->visitaExterna)->toBeNull()
        ->and($incidentes['i2']->severidad)->toBe(Severidad::Alta);
});

it('el contacto vacío no crea contacto y el historial va a notas', function (): void {
    $plan = PlanDeImportacion::desde(RespaldoSintetico::estado());
    $clientes = collect($plan->clientes)->keyBy('idExterno');
    $visita = collect($plan->visitas)->firstWhere('idExterno', '3001');

    expect($clientes['c1']->contacto?->correo)->toBe('contacto.uno@demo.invalid')
        ->and($clientes['c2']->contacto)->toBeNull()
        ->and($visita->notas)->toHaveCount(2)
        ->and($visita->notas[0]->texto)->toBe('Visita programada')
        ->and($visita->instrucciones)->toBe('Llevar escalera');
});

it('la auditoría importada no trae actor ni detalle', function (): void {
    $plan = PlanDeImportacion::desde(RespaldoSintetico::estado());
    $serializada = json_encode($plan->auditoria, JSON_THROW_ON_ERROR | JSON_UNESCAPED_UNICODE);

    expect($plan->auditoria[0]->accion)->toBe('close')
        ->and($plan->auditoria[0]->referencia)->toBe('3001')
        ->and($serializada)->not->toContain('demo.invalid')->not->toContain('Recepción');
});

it('las fotos salen re-codificadas sin EXIF y la que no es imagen se rechaza sin su contenido', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['visits'][1]['photos'][] = ['id' => 'f2', 'name' => 'falsa.png', 'data' => 'data:image/png;base64,'.base64_encode('<?php echo "x"; ?>')];

    $plan = PlanDeImportacion::desde($estado);
    $foto = collect($plan->visitas)->firstWhere('idExterno', '3001')->fotos[0];

    expect($foto->mime)->toBe('image/jpeg')
        ->and($foto->binario)->not->toContain('Exif')->not->toContain('GPS')
        ->and($foto->sha256)->toBe(hash('sha256', $foto->binario))
        ->and($foto->nombreOriginal)->toBe('filtro.jpg')
        ->and(collect($plan->visitas)->firstWhere('idExterno', '3002')->fotos)->toBe([])
        ->and($plan->fotosRechazadas)->toBe(['visits[1].photos[0]:rechazada'])
        ->and(implode('', $plan->fotosRechazadas))->not->toContain('php');
});

it('un estado inválido no produce plan', function (): void {
    $estado = RespaldoSintetico::estado();
    $estado['assets'][0]['customerId'] = 'zz';

    PlanDeImportacion::desde($estado);
})->throws(RespaldoInvalido::class, 'estado:invalido');

it('el tope de bytes por foto llega al plan por parámetro', function (): void {
    expect(fn () => PlanDeImportacion::desde(RespaldoSintetico::estado(), 16_000_000, 8, 10))
        ->toThrow(RespaldoInvalido::class, 'estado:invalido');
});

it('el tope de píxeles por foto llega al plan por parámetro y la foto se rechaza sin su contenido', function (): void {
    $plan = PlanDeImportacion::desde(RespaldoSintetico::estado(), 10);

    expect($plan->fotosRechazadas)->toBe(['visits[0].photos[0]:rechazada'])
        ->and(collect($plan->visitas)->firstWhere('idExterno', '3001')->fotos)->toBe([])
        ->and($plan->cuadratura->conteos['photos'])->toBe(1);
});

it('declara el mapa completo de campos personales para seudonimizar', function (): void {
    expect(PlanDeImportacion::CAMPOS_PERSONALES)->toBe([
        'settings.name' => 'nombre',
        'settings.email' => 'correo',
        'settings.phone' => 'telefono',
        'settings.address' => 'texto',
        'customers.*.name' => 'nombre',
        'customers.*.contact' => 'nombre',
        'customers.*.email' => 'correo',
        'customers.*.phone' => 'telefono',
        'customers.*.address' => 'texto',
        'technicians.*.name' => 'nombre',
        'technicians.*.phone' => 'telefono',
        'assets.*.location' => 'texto',
        'visits.*.receiver' => 'nombre',
        'visits.*.receiptNote' => 'texto',
        'visits.*.acceptanceRecordedBy' => 'nombre',
        'visits.*.history.*.text' => 'texto',
    ]);
});
```

**Rojo esperado:** `Class "Hefesto\Modulos\Mantenciones\Importacion\PlanDeImportacion" not found`.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR):
1. `V 6 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones && ./vendor/bin/pest tests/Generador/Modulos/Mantenciones/PlanDeImportacionTest.php'`
2. Implementar.
3. El mismo comando sin `--rojo` → `Tests:    10 passed`.
4. `V 6 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-mantenciones && find presets/modulos/mantenciones tests/Generador/Modulos/Mantenciones -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

**Commit:** `feat(mantenciones): plan de importación puro con cuadratura y fotos re-codificadas sin EXIF`.

## Cierre (tarea final) — sin carga en el Xeon

1. El constructor termina con `git status --short` limpio salvo `.superpowers/`, un commit por tarea (`git log --oneline origin/develop..HEAD`), **sin `git push` y sin suites**: no corre PHPStan, Pint, la suite completa, `red-team-fuzzer` ni `universal-pattern-detector`.
2. Luego el coordinador hace push, abre el PR a `develop` y registra: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-mantenciones final 'gh pr checks <N> --watch --fail-fast -R buguenocesar92/hefesto-scaffold'`, con todos los checks `pass`/`skipping` y `headRefOid` = HEAD local.
3. Lo que verifica el CI del PR (`ci.yml`): Pint (`pint --test`), PHPStan nivel 8 completo sin baseline ni `@phpstan-ignore` (`[OK] No errors`), `composer audit`, migraciones sobre MariaDB, la suite Pest completa (incluye `tests/Generador/Modulos/Mantenciones`: `Tests:    155 passed` = 7 + 29 + 16 + 5 + 33 + 55 + 10, con `MigracionesDelModuloTest` incluido; los candados `ContratosDePresetsTest`, `PresetsRealesTest`, `LosConfigDeLosPresetsEstanEnLaPlantillaTest`, `ElGeneradorNoViajaNiContaminaTest`; y `tests/Feature/MigracionesPortablesTest.php`, que corre las migraciones en MariaDB y Postgres porque el CI declara `PORTABILIDAD_*`), Trivy y gitleaks. **Ese CI tiene que estar en verde antes de fusionar.**

Además, una entrada en `CHANGELOG.md`: «Módulo mantenciones, ola 1: dominio puro, máquinas, migraciones `man_*` sin FK a piezas comunes e importador del respaldo sin escritura. No se instala solo.». Commit: `docs(mantenciones): changelog de la ola 1`.

## Regla de seguridad del constructor (1-dic noche, obligatoria; incidente de lectura de claves ajenas)

- **Prohibido** ejecutar `docker`, `docker compose`, `podman` o `nerdctl` directamente, e inspeccionar contenedores, procesos o servicios ajenos (`docker inspect`, `docker exec`, `docker ps`, `ps e`, `/proc/*/environ`, `systemctl show`).
- **Prohibido** leer el entorno, las variables o las credenciales de otros procesos, contenedores, usuarios o repos: `.env*`, `printenv` de terceros, cualquier variable `*_PASSWORD`, `*_TOKEN`, `*_KEY`, `*_SECRET`.
- **Prohibido** editar a mano `verificacion.txt` o cualquier archivo bajo `.superpowers/` o `~/.local/state/`. Ese registro solo lo escribe `verificar.sh`.
- **Motor de pruebas fijo:** solo los comandos de verificación literales de este plan, sin cambiar argumentos ni variables. No se definen `TEST_AISLADO_DB`, `TEST_AISLADO_IMAGEN` ni otra variable que elija contenedor, imagen o base. Si el script del plan usa docker por dentro, se llama tal cual; el constructor no replica ni depura esos pasos a mano.
- Si un comando del plan falla por algo que exigiría romper una de estas reglas (stack caído, contenedor que no existe, credencial que falta), **no se improvisa**: se escribe `.superpowers/minimax/modulo-mantenciones/bloqueo.md` con el error literal y se para (única excepción a no escribir bajo `.superpowers/`).

## Fuera de alcance

**Pantallas**
- Toda pantalla. Los recursos Filament y la agenda técnica de §4.8 **se rehacen en Inertia + React en otra ola**. Filament queda solo para los agentes de Hefesto tras la VPN (PC anexo G).
- La app de terreno `/terreno` (§4.9), la ficha pública `/e/{token}` y `/v/{token}`. Todas pasan por César.

**Modelos y piezas comunes**
- Modelos Eloquent, `PerteneceATenant`, `CifradoCast` en modelos, policies y Actions. Dependen de `comun`, que está en otra rama.
- La numeración con secuencia común (MAN P-1 / SOP PCS-2: dependencia compartida con soporte).
- Las FK de `cliente_id`, `recurso_id`, `cita_id` e `informe_documento_id`. Van en una migración de la ola 2, cuando `clientes`, `agenda` y `documentos` estén en develop.

**Importador, agenda, fotos e informe**
- Escribir en la base desde el importador: el comando, `imp_corridas`, `--ejecutar` y `--seudonimizar`. Dependen de `importador`, que es un borrador sin sellar.
  - `LectorDeRespaldo` se reemplaza por `ArchivoDeRespaldo`. El sobre `{format, version, state}` es el mismo en mantenciones, distribuidora y soporte: dependencia compartida.
  - `FilaD1Sites` (MAN P-8 + DIS P-8) también es dependencia compartida.
- Cita por tipo con `Agenda::registrarTipoDeCita('mantencion', <ruta visita.machine.json>, ['programada','en_curso'])`, recurso sin jornada (P-2), bypass del importador (P-9) y liberar la cita. `agenda` no tiene plan.
- `man_fotos` y la pieza `archivos` (MAN P-5 + SOP PCS-5: dependencia compartida).
- El informe de visita: tipo de documento, `doc_archivos` con `titular_tipo`/`titular_id`, `ArchivoEmitido::delTitular()`, QR sin PII y vista Blade.

**ARCOP y operación**
- ARCOP con `FuenteDeDatosDelCliente` (exportar y suprimir). Falta en PC el veto `puedeSuprimir` antes de suprimir, y los titulares que no son `Cliente`: contacto y receptor. Es dependencia compartida de las tres verticales.
- Retención, demo y avisos de vencimiento.
- `caja`, `inventario`, `CatalogoDeInventario::metodoCosteo`, `Cobrable` y el límite de crédito: mantenciones v1 no cobra ni descuenta stock (§5.6). No aplican.
- Correr la suite en Postgres (lo hace el CI del PR) y cambiar dependencias, `.env`, CI o archivos fuera de los listados.
- **Pendiente anotado, no se agrega al Xeon:** `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` no corren en el CI del repo (`ci.yml` tiene Trivy y gitleaks). Quien fusiona decide si hace falta correrlos en otro lugar o agregarlos al CI en otro plan.

## Crítica Copilot ronda 1

Crítica completa en `/home/cesar/ai-worktrees/_planes-respaldo/modulo-mantenciones-critica-copilot-1.md`; el plan anterior quedó en `/home/cesar/ai-worktrees/_planes-respaldo/modulo-mantenciones-plan-v1-antes-copilot.md`.

1. **Aislamiento por tenant en las FK (resuelta).** Cada padre interno lleva `unique(tenant_id, id)` y toda FK interna es compuesta `(tenant_id, X_id)` → `(tenant_id, id)`, portable con Blueprint. `nullOnDelete()` no se usa en FK compuestas (anularía `tenant_id`): `incidentes.visita_id` y `punto_id` usan `restrictOnDelete()`, y se prueba. Tests de referencia cruzada (9 casos), de control en el mismo tenant y de borrado restringido (4 casos).
2. **Lectura acotada y sin carrera (resuelta).** Un solo `fopen`, rechazo de enlace con `lstat` contra `fstat` del descriptor, tamaño por `fstat` y lectura de a lo más `maximoBytes + 1`. Tests: sobredimensionado, tope inclusivo y fuente sin fin (`/dev/zero`).
3. **Sobre completo (resuelta).** `version === 1` obligatorio (`formato:version`); `exportedAt` opcional y, si viene, ISO 8601 estricto (`sobre.exportedAt:fecha`). 8 casos nuevos más el de aceptación.
4. **Números JSON y número de visita (resuelta).** `Normalizar::entero` acepta floats finitos integrales (`12.0`), no `12.7`, `INF` ni fuera de rango. Ids de visita `^[1-9]\d{0,8}$` (`'03001'` y `'1000000000'` fallan).
5. **Fotos (resuelta).** `fotos_max` por visita (`photos:rango`), tope de 8 MiB por foto antes de decodificar (`data:tamano`) y base64 estricto (`data:base64`); topes por parámetro con default de config, también en `PlanDeImportacion`. Se agrega `importacion.max_bytes_foto` a la config. El tope total del archivo ya lo aplica el lector (`importacion.max_bytes`).
6. **Checklist vacío (resuelta).** `puntos:vacio`, con test de que la máquina rechaza ese cierre.
7. **Migraciones y `prepararBase()` (resuelta en parte, como se decidió).** El test afirma columnas clave, únicos, FK declaradas por tabla (con `Schema::getColumns/getIndexes/getForeignKeys`) y nulabilidad de las columnas críticas; **no** todos los tipos ni los defaults. `prepararBase()` exige las 10 tablas, rehace todo con `migrate:fresh` si falta alguna, falla con `RuntimeException` si la migración falla, y antes verifica que la base termine en `_test`.
8. **Tests exactos (resuelta).** El dataset de defectos usa `toBe([...])` con la lista exacta (una mutación, el técnico sin id, produce tres códigos y se escriben los tres). Test de centinelas en varios campos y tipos anidados: ningún código los contiene y todos cumplen el formato `ruta:motivo`.
9. **Mapa de datos personales (resuelta).** `CAMPOS_PERSONALES` pasa a 16 rutas (`settings.*`, `customers.*`, `technicians.*` nombre y teléfono, `assets.*.location`, `visits.*.receiver/receiptNote/acceptanceRecordedBy/history.*.text`) y el test compara el mapa completo con `toBe`. `technicians.*.specialty` y los materiales quedan fuera a propósito: no son datos personales.
10. **Verificación reproducible (resuelta).** PHPStan con `~/bin/carga-segura mant-phpstan -- ./vendor/bin/phpstan ...` desde la raíz del worktree, que ya trae su `vendor/`; se quitó toda referencia al checkout principal y a instalar dependencias. Escáneres con `command -v` previo y `carga-segura mant-escaneo`, criterio salida 0.

## Re-sella del 2026-12-11 (estado del carril reparado)

El carril conserva el `plan.md` y las revisiones 1 y 2, pero el `base.txt` del estado apuntaba a `0315cfa8` (el propio commit de la corrección de la revisión 2): con esa base, la revisión siguiente habría visto como «cambios del carril» solo el merge de `develop` y no la obra del módulo. Por eso el plan se re-sella con la base que este mismo plan declara en el Diagnóstico, `a62d497a` (el commit previo al primero del módulo, `f8d8b602`): es la única base desde la que `git diff` muestra la obra completa del carril. No cambia ninguna tarea, criterio de aceptación ni comando de verificación.

**Crítica del plan: omitida con `ARQ_CRITICA_PLAN=0`, y el porqué queda escrito aquí.**
- La cadena de críticos del script no respondió el 2026-12-11: Copilot sin créditos, DeepSeek sin saldo (y vetado en repos de la Municipalidad) y Opus no disponible desde una sesión MiniMax.
- Antigravity directo tampoco pudo: `agy` y `agy2` están con el límite semanal de Gemini en 0 % (se restablece el 2026-12-13); la llamada `flock ~/.cache/agy1.turno agy2 -p «…» --model gemini-4-neon-high` devolvió `RESOURCE_EXHAUSTED (429)`.
- El plan ya pasó una crítica de otra casa: la ronda 1 de Copilot (10 objeciones, 9 resueltas y 1 en parte), transcrita en la sección «## Crítica Copilot ronda 1» de más arriba; y dos rondas de revisión de la obra, que quedan en `anexo-revision-1.md` y `anexo-revision-2.md` (la revisión 2 pidió tres correcciones, ya aplicadas en `0315cfa8`).

PLAN_LISTO
