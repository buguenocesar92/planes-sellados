# Plan modulo-soporte, ola 1: dominio puro, migraciones de catálogo, importador del MVP y tests

> Crítica: Copilot ronda 1 con 7 objeciones: 7 resueltas (la 6 como marca de provisional más vendor propio del worktree; ver sección al final). Gemini sin arnés; DeepSeek sin saldo.

Spec: `/home/cesar/Dev/reports/personal/specs-nucleo/2026-12-01-modulo-soporte-design.md` (§4.4, §4.6, §4.7, §10.1, §11 F2, F3 y F5). Revisión: `revision-mantenciones-distribuidora-soporte-20261201.md` §4.3. Pedidos: `pedidos-a-piezas-comunes-20261201.md` §1, §2 y §4. Worktree `/home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte`, rama `feature/modulo-soporte`, base `origin/develop` @ `a62d497a`.

Esta ola construye solo lo que no depende de piezas sin código: el calendario hábil, el reloj de SLA, la bolsa de horas, tres tablas de catálogo y el importador como función pura que va del archivo a un plan, sin escribir en la base. No hay pantallas ni modelos Eloquent con datos personales.

## Diagnóstico

- **Versiones (verificadas en el worktree).** `composer.json:22` `laravel/framework ^13.0`, `:19` `filament/filament ^5.10.1`, `:43` `pestphp/pest ^4.7`, `:36` `larastan/larastan ^3.10`, `:15` `php ^8.4`. `CLAUDE.md:421-423` fija el lock en Laravel `v13.42.0` y Filament `v5.10.1`. `package.json:11-20` no trae React ni Inertia, así que el dominio no puede depender de ningún frente y esta ola no lo necesita.
- **El worktree ya tiene `vendor/` propio**, copia del de `develop`. El `composer.lock` del checkout principal NO coincide con el de `develop`, así que el `vendor/` del principal no sirve y no se usa. `tools/dev/test-aislado.sh:112-113` toma el `vendor/` propio del checkout. PHPStan corre con `./vendor/bin/phpstan` desde la raíz del worktree. No se instala ni se actualiza nada (ver Reglas).
- **No existe ninguna pieza común en el código.** `grep` sobre el worktree (sin `vendor`) de `FuenteDeDatosDelCliente`, `ArchivoEmitido`, `doc_archivos`, `PerteneceATenant`, `TenantScope`, `ResolutorDeTenant`, `com_transiciones` y `cli_clientes` → 0 resultados. Tampoco hay ramas remotas `nucleo-comun` ni `nucleo-clientes` en este repo. Esas piezas solo existen como spec:
  - `FuenteDeDatosDelCliente`: PC `docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md:430`.
  - `doc_archivos.titular_tipo/titular_id` y `ArchivoEmitido::delTitular()`: PC `:461-462`.

  Por eso toda tabla que apunta directa o indirectamente a `cli_*` queda fuera de esta ola.
- **El molde del módulo no está en develop.** `presets/modulos/` no existe. El molde es `origin/feature/req-nucleo:tests/Generador/Modulos/Requerimientos/Arranque.php`: hace `addPsr4` en runtime y corre `migrate:fresh --path`. El plan `nucleo-comun` de PC usa el mismo molde: `~/ai-worktrees/hefesto-piezas-comunes/.superpowers/minimax/nucleo-comun/plan.md:8-10,41-42`.
- **Un `presets/modulos/` sin `preset.json` no rompe el generador.** `generador/Registro/Registro.php:20` salta los directorios sin `preset.json`.
- **PHPStan nivel 8 ya analiza `presets/` entero** (`phpstan.neon:5`, `:30-37`). La raíz no depende de `hefesto/php` a propósito (`phpstan.neon:92-97`). Por eso la máquina de estados (`Hefesto\StateMachine`) no se usa en esta ola.
- **Tests.** La suite `Generador` es `phpunit.xml:16-18`, y `tests/Pest.php:16-18` le da `Tests\TestCase`. Las funciones globales de Pest se comparten entre archivos, así que cada test usa nombres con prefijo `soporte` y los helpers comunes viven en `Arranque`.
- **Motor de base.** `tools/dev/test-aislado.sh:73` usa `TEST_AISLADO_MOTOR`, que por omisión es `mariadb`. La regla de seguridad prohíbe cambiar esa variable, así que en esta ola se prueba solo MariaDB. `config/database.php:26` tiene `mariadb` por omisión.
- **Regla del Xeon (César, 2-dic-2026): «nada de carga en este xeon nunca mas todo por github solo construccion de codigo».** `tools/dev/test-aislado.sh` y `carga-segura` ya no se usan en este plan (corren contenedores). En el Xeon solo se construye código; PHPStan nivel 8, Pint, la suite Pest completa y las migraciones sobre base los corre el CI del PR (`.github/workflows/ci.yml`: Pint, PHPStan, migraciones y Pest completo con MariaDB). Localmente, por tarea, solo `./vendor/bin/pest <un archivo de tests/Generador/Modulos/Soporte>` (pruebas puras, sin base ni servicios) y `php -l`. **Queda solo para el CI** el test con base de datos: `MigracionesDelModuloTest.php` (Tarea 4). El rojo local de la Tarea 4 lo da `MigracionesEstaticasTest.php`, un test puro que se agrega en ella.
- **Cifrado.** `app/` no tiene ningún patrón de cifrado (`grep -rl "Cifrado|encrypted" app` → 0). `CifradoCast` vive en `hefesto/laravel-shared` (`composer.json:20`), que no está instalado en el worktree. Esta ola no guarda datos personales en la base, así que el cifrado entra con los modelos de la próxima ola.
- **MVP de origen.** Es `~/Dev/personal/mvp/hefesto-soporte-supabase-odoo`.
  - El formato se valida en `lib/transfer.ts:2`: `{format:'hefesto-soporte', schemaVersion:1}` y `payload.state ?? payload`.
  - Colecciones: `customers`, `agents`, `contracts`, `tickets` (con `messages`, `timeEntries`, `history`), `articles`, `audit`.
  - Estados y prioridades: `lib/domain.ts:4-5`. Consumo de bolsa: `lib/domain.ts:9`. Anulación que pone los minutos en 0: `lib/domain.ts:12`, rama `voidTime`.
  - Valores de paridad de la bolsa: `tests/sla-bolsa.test.mjs:52-91`.
  - **No se lee ni se copia `seed()`.** Los fixtures son sintéticos y usan `@demo.invalid`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son funciones puras y objetos de valor sin tres casos de variación (ver abajo).
- **Strategy** (calendario continuo frente a hábil): son dos ramas y alcanza con un `if`.
- **Builder** (`PlanDeImportacion`): se construye en una sola función, sin pasos opcionales que combinar.
- **Adapter** (lector del respaldo): hay una sola fuente. Los adaptadores `FilaSupabase` y `FilaD1Sites` son de la pieza `importador` (PC §7), no de este módulo.
- **Chain of Responsibility** (validador): hay una sola versión de formato y las reglas son secuenciales.

`Calendario`, `Tramo`, `ObjetivosSla` y `LineaDeTiempo` son objetos de valor, no patrones GoF.

## Reglas para el constructor (valen en todas las tareas)

- Trabaja solo en este worktree.
  - No toques `.env*`, `.githooks`, `composer.json`, `composer.lock`, `package.json`, `phpstan.neon`, `phpunit.xml`, `app/`, `database/`, `routes/`, `resources/` ni `config/`.
  - Todo el código va en `presets/modulos/soporte/` (namespace `Hefesto\Modulos\Soporte\`). Los tests van en `tests/Generador/Modulos/Soporte/` (namespace `Tests\Generador\Modulos\Soporte`).
- **Sin pantallas.** Nada de Filament, Inertia, Livewire, Blade, rutas ni controladores. El dominio no importa nada de `Filament`, `Livewire`, `Inertia`, `Illuminate\Http`, `Illuminate\Routing`, `Illuminate\View` ni `App\*`. Lo vigila `DominioSinFrenteTest`.
- **Sin datos reales.** No abras bases ni el `seed()` del MVP. Solo el fixture sintético de este plan.
- **Ley 21.719.** El dominio no escribe logs ni lee el entorno. Un mensaje de excepción nunca repite contenido de entrada (cuerpos, correos, títulos), solo códigos e ids cortos.
- **Nada de carga en el Xeon: solo los comandos locales literales de este plan.** Sin contenedores, sin `test-aislado.sh`, sin `carga-segura`, sin PHPStan, sin Pint, sin suites ni escáneres. Un archivo de test por comando de `pest` (no se pasan varios).
- **El worktree tiene `vendor/` propio de `develop`: no se instala ni se actualiza nada** (nada de `composer install`, `update` ni `require`). Si `./vendor/bin/pest` no existe, no se improvisa: se escribe `bloqueo.md` y se para.
- **Registro de verificaciones:** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte <N|final> [--rojo] '<comando literal>'`.
- **PHPStan y Pint los corre el CI del PR.** Escribe el código con tipos completos y con el estilo de los archivos vecinos (`declare(strict_types=1)`, comillas simples, imports ordenados y usados). Si aparece `class.notFound` sobre `Hefesto\Modulos\Soporte\*` en el CI, no edites `phpstan.neon`: escribe `.superpowers/minimax/modulo-soporte/bloqueo.md` (única excepción a no escribir bajo `.superpowers/`).
- **Commits:** un commit por tarea, en español y con formato convencional: `git add <rutas> && git commit --only -- <rutas>`. Sin Co-Authored-By ni atribución a IA. No hagas push ni abras PR. No renombres ni borres los tests de este plan.

## Tarea 1: esqueleto, `Calendario` y `MinutosHabiles`

**Archivos:**
- `presets/modulos/soporte/README.md`. Explica:
  - qué trae esta ola;
  - que no lo instala el generador todavía;
  - la instalación manual (PSR-4 `Hefesto\Modulos\Soporte\` → `src/`, migraciones de `database/migrations/`);
  - que el resto depende de `comun` y `clientes`;
  - que `Calendario::porOmision` (D-3) y el `max(0)` de la bolsa son **PROVISIONALES**, pendientes de César: se implementan para no bloquear la ola y pueden cambiar.
- `src/Calendario/Calendario.php`, `final readonly`.
  - `static habil(array $horario, array $feriados, string $zona = 'America/Santiago'): self` y `static continuo(string $zona = 'America/Santiago'): self`.
  - `static porOmision(array $feriados = []): self` = lunes a viernes 09:00–18:00. Es la propuesta D-3 y es **PROVISIONAL**, pendiente de César (no bloquea la ola): la clase no fija objetivos por prioridad. Márcalo con ese texto en el docblock.
  - Formato de horario: `list<array{dia:int(1-7 ISO), inicio:'HH:MM', fin:'HH:MM'}>`.
  - Valida con `CalendarioInvalido`: horario vacío, día fuera de 1–7, hora que no cumple `^([01]\d|2[0-3]):[0-5]\d$`, `inicio >= fin`, tramos del mismo día que se solapan, feriado que no es `Y-m-d` válido (`checkdate`) y zona que no está en `DateTimeZone::listIdentifiers()`.
- `src/Calendario/CalendarioInvalido.php` (`extends \InvalidArgumentException`).
- `src/Calendario/MinutosHabiles.php`: `__construct(private Calendario $calendario)`.
  - `entre(CarbonImmutable $a, CarbonImmutable $b): int` = minutos hábiles en `[a, b)`. Devuelve 0 si `b <= a`.
  - `sumar(CarbonImmutable $desde, int $minutos): CarbonImmutable` = el **primer** instante en que se completan. Lanza `\InvalidArgumentException` si `minutos < 0` y devuelve `desde` si es 0. El resultado sale en la zona del calendario.
  - Algoritmo: recorrer día local por día local. Por cada tramo, construir inicio y fin con `CarbonImmutable::create(..., $zona)` y cruzar con instantes reales (`getTimestamp()`). Nunca «día × 24 h».
  - En continuo se trabaja directo con timestamps.
  - `sumar` busca como máximo 3660 días. Si no encuentra minutos hábiles, lanza `CalendarioInvalido`.
- `tests/Generador/Modulos/Soporte/Arranque.php`.
- Tests: `CalendarioTest.php` y `DominioSinFrenteTest.php` (este último analiza con tokens, no con regex).

`tests/Generador/Modulos/Soporte/Arranque.php` (soporte de test, se escribe antes del rojo):

```php
<?php

declare(strict_types=1);

namespace Tests\Generador\Modulos\Soporte;

use Carbon\CarbonImmutable;
use Composer\Autoload\ClassLoader;

/**
 * Carga el módulo soporte en un test: autoload en runtime (el módulo no está en
 * composer.json) y helpers compartidos entre archivos de test.
 */
final class Arranque
{
    public const RUTA_MODULO = 'presets/modulos/soporte';

    private static bool $autoload = false;

    public static function registrarAutoload(): void
    {
        if (self::$autoload) {
            return;
        }
        /** @var ClassLoader $loader */
        $loader = require base_path('vendor/autoload.php');
        $loader->addPsr4('Hefesto\\Modulos\\Soporte\\', base_path(self::RUTA_MODULO.'/src/'));
        self::$autoload = true;
    }

    public static function enSantiago(string $local): CarbonImmutable
    {
        return CarbonImmutable::parse($local, 'America/Santiago');
    }
}
```

Test `tests/Generador/Modulos/Soporte/CalendarioTest.php`:

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Carbon\CarbonInterface;
use Hefesto\Modulos\Soporte\Calendario\Calendario;
use Hefesto\Modulos\Soporte\Calendario\CalendarioInvalido;
use Hefesto\Modulos\Soporte\Calendario\MinutosHabiles;
use Tests\Generador\Modulos\Soporte\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
});

function soporteHabil(array $feriados = []): MinutosHabiles
{
    return new MinutosHabiles(Calendario::porOmision($feriados));
}

it('viernes 17:30 más una hora hábil vence el lunes 09:30', function (): void {
    expect(soporteHabil()->sumar(Arranque::enSantiago('2026-12-04 17:30'), 60)->toIso8601String())
        ->toBe('2026-12-07T09:30:00-03:00');
});

it('con feriado el lunes vence el martes 09:30', function (): void {
    expect(soporteHabil(['2026-12-07'])->sumar(Arranque::enSantiago('2026-12-04 17:30'), 60)->toIso8601String())
        ->toBe('2026-12-08T09:30:00-03:00');
});

it('creado el sábado, el reloj parte el lunes 09:00', function (): void {
    expect(soporteHabil()->sumar(Arranque::enSantiago('2026-12-05 10:00'), 60)->toIso8601String())
        ->toBe('2026-12-07T10:00:00-03:00');
});

it('el calendario continuo suma la hora exacta', function (): void {
    $minutos = new MinutosHabiles(Calendario::continuo());

    expect($minutos->sumar(Arranque::enSantiago('2026-12-05 10:00'), 60)->toIso8601String())
        ->toBe('2026-12-05T11:00:00-03:00');
});

it('se completa al cierre del tramo y no al día hábil siguiente', function (): void {
    expect(soporteHabil()->sumar(Arranque::enSantiago('2026-12-04 17:00'), 60)->toIso8601String())
        ->toBe('2026-12-04T18:00:00-03:00');
});

it('sumar cero minutos devuelve el mismo instante', function (): void {
    $desde = Arranque::enSantiago('2026-12-05 10:00');

    expect(soporteHabil()->sumar($desde, 0)->getTimestamp())->toBe($desde->getTimestamp());
});

it('sumar minutos negativos se rechaza', function (): void {
    soporteHabil()->sumar(Arranque::enSantiago('2026-12-04 10:00'), -1);
})->throws(InvalidArgumentException::class);

it('entre cuenta solo minutos hábiles y salta fin de semana y feriados', function (): void {
    expect(soporteHabil()->entre(Arranque::enSantiago('2026-12-04 17:30'), Arranque::enSantiago('2026-12-07 09:30')))->toBe(60)
        ->and(soporteHabil(['2026-12-07'])->entre(Arranque::enSantiago('2026-12-04 17:30'), Arranque::enSantiago('2026-12-08 09:30')))->toBe(60)
        ->and(soporteHabil()->entre(Arranque::enSantiago('2026-12-07 09:00'), Arranque::enSantiago('2026-12-07 09:00')))->toBe(0)
        ->and(soporteHabil()->entre(Arranque::enSantiago('2026-12-07 10:00'), Arranque::enSantiago('2026-12-07 09:00')))->toBe(0);
});

it('respeta varios tramos en el mismo día', function (): void {
    $calendario = Calendario::habil([
        ['dia' => 1, 'inicio' => '09:00', 'fin' => '13:00'],
        ['dia' => 1, 'inicio' => '14:00', 'fin' => '18:00'],
    ], []);

    expect((new MinutosHabiles($calendario))->entre(Arranque::enSantiago('2026-12-07 12:30'), Arranque::enSantiago('2026-12-07 14:30')))
        ->toBe(60);
});

it('rechaza un calendario mal formado', function (array $horario, array $feriados, string $zona): void {
    Calendario::habil($horario, $feriados, $zona);
})->throws(CalendarioInvalido::class)->with([
    'sin tramos' => [[], [], 'America/Santiago'],
    'día cero' => [[['dia' => 0, 'inicio' => '09:00', 'fin' => '18:00']], [], 'America/Santiago'],
    'día ocho' => [[['dia' => 8, 'inicio' => '09:00', 'fin' => '18:00']], [], 'America/Santiago'],
    'hora sin cero' => [[['dia' => 1, 'inicio' => '9:00', 'fin' => '18:00']], [], 'America/Santiago'],
    'inicio después del fin' => [[['dia' => 1, 'inicio' => '18:00', 'fin' => '09:00']], [], 'America/Santiago'],
    'tramos solapados' => [[['dia' => 1, 'inicio' => '09:00', 'fin' => '13:00'], ['dia' => 1, 'inicio' => '12:00', 'fin' => '18:00']], [], 'America/Santiago'],
    'feriado imposible' => [[['dia' => 1, 'inicio' => '09:00', 'fin' => '18:00']], ['2026-02-31'], 'America/Santiago'],
    'zona inexistente' => [[['dia' => 1, 'inicio' => '09:00', 'fin' => '18:00']], [], 'Marte/Base'],
]);

it('cuenta bien los días de cambio de hora que trae la base de zonas', function (): void {
    $zona = new DateTimeZone('America/Santiago');
    $transiciones = array_slice($zona->getTransitions((int) strtotime('2026-01-01T00:00:00Z'), (int) strtotime('2027-12-31T00:00:00Z')) ?: [], 1);
    expect($transiciones)->not->toBeEmpty();

    $continuo = new MinutosHabiles(Calendario::continuo());
    foreach ($transiciones as $transicion) {
        $antes = CarbonImmutable::createFromTimestamp($transicion['ts'] - 43200, 'America/Santiago');
        $despues = CarbonImmutable::createFromTimestamp($transicion['ts'] + 43200, 'America/Santiago');
        expect($continuo->entre($antes, $despues))->toBe(1440)
            ->and($continuo->sumar($antes, 720)->getTimestamp())->toBe($transicion['ts']);

        $lunes = CarbonImmutable::createFromTimestamp($transicion['ts'], 'America/Santiago')->startOfWeek(CarbonInterface::MONDAY);
        $viernes = $lunes->addDays(4)->setTime(9, 0);
        expect(soporteHabil()->entre($viernes, $lunes->addDays(7)->setTime(18, 0)))->toBe(1080)
            ->and(soporteHabil()->sumar($viernes->setTime(17, 0), 120)->format('Y-m-d H:i'))
            ->toBe($lunes->addDays(7)->setTime(10, 0)->format('Y-m-d H:i'));
    }
});
```

Test `tests/Generador/Modulos/Soporte/DominioSinFrenteTest.php`:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Finder\Finder;
use Tests\Generador\Modulos\Soporte\Arranque;

/**
 * Analiza el código con tokens (no con regex). Devuelve hallazgos con prefijo
 * `ns:` (nombre de un frente o del App, en `use` o completamente cualificado)
 * o `llamada:` (env/getenv/error_log/logger/dump/dd o `Log::`).
 * Los comentarios y docblocks no cuentan: se descartan antes de mirar.
 *
 * @return list<string>
 */
function soporteViolacionesDeDominio(string $codigo): array
{
    $prohibidos = ['Filament', 'Livewire', 'Inertia', 'App', 'Illuminate\\Http', 'Illuminate\\Routing', 'Illuminate\\View', 'Illuminate\\Support\\Facades'];
    $funciones = ['env', 'getenv', 'error_log', 'logger', 'dump', 'dd'];
    $sig = array_values(array_filter(
        PhpToken::tokenize($codigo),
        fn (PhpToken $t): bool => ! $t->is([T_WHITESPACE, T_COMMENT, T_DOC_COMMENT]),
    ));
    $hallazgos = [];

    foreach ($sig as $i => $token) {
        if (! $token->is([T_NAME_QUALIFIED, T_NAME_FULLY_QUALIFIED, T_STRING])) {
            continue;
        }
        $anterior = $sig[$i - 1] ?? null;
        $siguiente = $sig[$i + 1] ?? null;
        $nombre = ltrim($token->text, '\\');
        $partes = explode('\\', $nombre);
        $ultimo = $partes[array_key_last($partes)];

        // Un T_STRING suelto solo es un nombre de clase si va justo después de `use`.
        if ($token->id !== T_STRING || $anterior?->is(T_USE) === true) {
            foreach ($prohibidos as $prefijo) {
                if ($nombre === $prefijo || str_starts_with($nombre, $prefijo.'\\')) {
                    $hallazgos[] = 'ns:'.$nombre;
                }
            }
        }

        $esLlamada = $siguiente?->text === '('
            && $anterior?->is([T_OBJECT_OPERATOR, T_NULLSAFE_OBJECT_OPERATOR, T_DOUBLE_COLON, T_FUNCTION, T_NEW]) !== true;
        if ($esLlamada && in_array(strtolower($nombre), $funciones, true)) {
            $hallazgos[] = 'llamada:'.$nombre;
        }
        if ($ultimo === 'Log' && $siguiente?->is(T_DOUBLE_COLON) === true) {
            $hallazgos[] = 'llamada:Log::';
        }
    }

    return $hallazgos;
}

/** @return list<string> */
function soporteViolacionesDelModulo(string $prefijo): array
{
    $archivos = Finder::create()->files()->name('*.php')->in(base_path(Arranque::RUTA_MODULO.'/src'));
    expect(iterator_count($archivos))->toBeGreaterThan(0);

    $todos = [];
    foreach ($archivos as $archivo) {
        foreach (soporteViolacionesDeDominio($archivo->getContents()) as $hallazgo) {
            if (str_starts_with($hallazgo, $prefijo)) {
                $todos[] = $archivo->getRelativePathname().' '.$hallazgo;
            }
        }
    }

    return $todos;
}

it('el dominio de soporte no depende de ningún frente', function (): void {
    expect(soporteViolacionesDelModulo('ns:'))->toBe([]);
});

it('el dominio no escribe logs ni lee el entorno', function (): void {
    expect(soporteViolacionesDelModulo('llamada:'))->toBe([]);
});

it('el detector atrapa las formas prohibidas', function (string $codigo, string $prefijo): void {
    expect(soporteViolacionesDeDominio($codigo))->not->toBeEmpty()
        ->and(array_filter(soporteViolacionesDeDominio($codigo), fn (string $h): bool => str_starts_with($h, $prefijo)))
        ->not->toBeEmpty();
})->with([
    'nombre completamente cualificado' => ['<?php $x = \Illuminate\Http\Request::capture();', 'ns:'],
    'use de Filament' => ['<?php use Filament\Panel;', 'ns:'],
    'getenv' => ['<?php $x = getenv("X");', 'llamada:'],
    'env' => ['<?php $x = env("APP_KEY");', 'llamada:'],
    'fachada Log' => ['<?php Log::info("x");', 'llamada:'],
]);

it('el detector no marca código limpio, métodos homónimos ni comentarios', function (): void {
    $limpio = '<?php use Carbon\CarbonImmutable; /** env("X") */ // getenv("X")'."\n".'final class A { public function dump(): void {} public function f(self $a): void { $a->dump(); $a->env("X"); } }';

    expect(soporteViolacionesDeDominio($limpio))->toBe([]);
});
```

**Rojo esperado:** `Class "Hefesto\Modulos\Soporte\Calendario\Calendario" not found` y `DirectoryNotFoundException` en `DominioSinFrenteTest`.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR):
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 1 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/CalendarioTest.php'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 1 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/DominioSinFrenteTest.php'`
- Sin `--rojo` → `CalendarioTest`: `Tests:    18 passed`; `DominioSinFrenteTest`: `Tests:    8 passed` (26 en total).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 1 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && find presets/modulos/soporte tests/Generador/Modulos/Soporte -name "*.php" -print0 | xargs -0 -n1 php -l'` → sin errores de sintaxis (sale 0).

**Commit:** `feat(soporte): calendario hábil y minutos hábiles, puros y correctos en cambio de hora`.

## Tarea 2: reloj de SLA (`RelojSla`, `Tramo`, `ObjetivosSla`)

**Archivos en `presets/modulos/soporte/src/Sla/`:**
- `Tramo.php` (`final readonly`: `CarbonImmutable $inicio`, `?CarbonImmutable $fin`). Si `fin < inicio`, lanza `RelojInvalido`.
- `RelojInvalido.php` (`\InvalidArgumentException`).
- `ObjetivosSla.php` (`final readonly`: `int $respuestaMin`, `int $resolucionMin`). Cada valor va entre 1 y 525 600 y se exige `resolucion >= respuesta` (MVP `domain.ts`, rama `settings`). Si no, `PoliticaSlaInvalida`.
- `PoliticaSlaInvalida.php`.
- `EstadoReloj.php` (`final readonly`: `int $objetivoMin`, `int $consumidoMin`, `?CarbonImmutable $venceEn`, `bool $corriendo`, `bool $incumplido`, y el método `alcanzo(int $porcentaje): bool` = `consumido * 100 >= objetivo * porcentaje`).
- `RelojSla.php`: `__construct(private MinutosHabiles $minutos)` y `estado(int $objetivoMin, array $tramos, CarbonImmutable $ahora, bool $yaIncumplido = false): EstadoReloj`. Reglas:
  - **Tramos.** Van en orden. A lo más hay uno abierto y tiene que ser el último. Un tramo no puede empezar antes del fin del anterior. Si no se cumple, `RelojInvalido`.
  - **Consumido** = Σ `entre(inicio, fin)` de los cerrados + `entre(inicio, ahora)` del abierto.
  - **`venceEn`**: si el reloj corre, `sumar(ahora, max(0, objetivo − consumido))`. Si está detenido, `null`.
  - **`incumplido`** = `yaIncumplido || consumido > objetivo`. La marca no se borra (D-9).

Test `tests/Generador/Modulos/Soporte/RelojSlaTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Soporte\Calendario\Calendario;
use Hefesto\Modulos\Soporte\Calendario\MinutosHabiles;
use Hefesto\Modulos\Soporte\Sla\ObjetivosSla;
use Hefesto\Modulos\Soporte\Sla\PoliticaSlaInvalida;
use Hefesto\Modulos\Soporte\Sla\RelojInvalido;
use Hefesto\Modulos\Soporte\Sla\RelojSla;
use Hefesto\Modulos\Soporte\Sla\Tramo;
use Tests\Generador\Modulos\Soporte\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
});

function soporteReloj(): RelojSla
{
    return new RelojSla(new MinutosHabiles(Calendario::porOmision()));
}

function soporteTramo(string $inicio, ?string $fin = null): Tramo
{
    return new Tramo(Arranque::enSantiago($inicio), $fin === null ? null : Arranque::enSantiago($fin));
}

it('con el reloj corriendo consume y proyecta el vencimiento', function (): void {
    $estado = soporteReloj()->estado(120, [soporteTramo('2026-12-07 09:00')], Arranque::enSantiago('2026-12-07 10:00'));

    expect([$estado->consumidoMin, $estado->corriendo, $estado->incumplido])->toBe([60, true, false])
        ->and($estado->venceEn?->toIso8601String())->toBe('2026-12-07T11:00:00-03:00');
});

it('la espera del cliente pausa el reloj', function (): void {
    $estado = soporteReloj()->estado(480, [
        soporteTramo('2026-12-07 09:00', '2026-12-07 10:00'),
        soporteTramo('2026-12-07 15:00'),
    ], Arranque::enSantiago('2026-12-07 16:00'));

    expect($estado->consumidoMin)->toBe(120)
        ->and($estado->venceEn?->toIso8601String())->toBe('2026-12-08T13:00:00-03:00');
});

it('detenido no proyecta vencimiento', function (): void {
    $estado = soporteReloj()->estado(480, [soporteTramo('2026-12-07 09:00', '2026-12-07 11:00')], Arranque::enSantiago('2026-12-09 10:00'));

    expect([$estado->consumidoMin, $estado->corriendo, $estado->venceEn])->toBe([120, false, null]);
});

it('reabrir conserva lo consumido y no los plazos absolutos', function (): void {
    $estado = soporteReloj()->estado(300, [
        soporteTramo('2026-12-07 09:00', '2026-12-07 12:00'),
        soporteTramo('2026-12-09 09:00'),
    ], Arranque::enSantiago('2026-12-09 10:00'));

    expect($estado->consumidoMin)->toBe(240)
        ->and($estado->venceEn?->toIso8601String())->toBe('2026-12-09T11:00:00-03:00');
});

it('subir la prioridad acorta el vencimiento sin cambiar lo consumido', function (): void {
    $tramos = [soporteTramo('2026-12-07 09:00')];
    $ahora = Arranque::enSantiago('2026-12-07 10:00');
    $normal = soporteReloj()->estado(480, $tramos, $ahora);
    $alta = soporteReloj()->estado(240, $tramos, $ahora);

    expect([$normal->consumidoMin, $alta->consumidoMin])->toBe([60, 60])
        ->and($normal->venceEn?->toIso8601String())->toBe('2026-12-07T17:00:00-03:00')
        ->and($alta->venceEn?->toIso8601String())->toBe('2026-12-07T13:00:00-03:00');
});

it('pasarse del objetivo marca incumplido y llegar justo no', function (): void {
    $justo = soporteReloj()->estado(60, [soporteTramo('2026-12-07 09:00')], Arranque::enSantiago('2026-12-07 10:00'));
    $pasado = soporteReloj()->estado(60, [soporteTramo('2026-12-07 09:00')], Arranque::enSantiago('2026-12-07 10:01'));

    expect($justo->incumplido)->toBeFalse()
        ->and($justo->venceEn?->toIso8601String())->toBe('2026-12-07T10:00:00-03:00')
        ->and($pasado->incumplido)->toBeTrue();
});

it('bajar la prioridad no borra un incumplido ya marcado', function (): void {
    $estado = soporteReloj()->estado(600, [soporteTramo('2026-12-07 09:00')], Arranque::enSantiago('2026-12-07 10:00'), yaIncumplido: true);

    expect($estado->incumplido)->toBeTrue();
});

it('avisa por umbral de consumo', function (): void {
    $ochenta = soporteReloj()->estado(100, [soporteTramo('2026-12-07 09:00')], Arranque::enSantiago('2026-12-07 10:20'));
    $setentaYNueve = soporteReloj()->estado(100, [soporteTramo('2026-12-07 09:00')], Arranque::enSantiago('2026-12-07 10:19'));

    expect([$ochenta->alcanzo(80), $ochenta->alcanzo(100), $setentaYNueve->alcanzo(80)])->toBe([true, false, false]);
});

it('rechaza tramos inconsistentes', function (array $pares): void {
    $tramos = array_map(fn (array $par): Tramo => soporteTramo($par[0], $par[1]), $pares);
    soporteReloj()->estado(480, $tramos, Arranque::enSantiago('2026-12-07 16:00'));
})->throws(RelojInvalido::class)->with([
    'dos tramos abiertos' => [[['2026-12-07 09:00', null], ['2026-12-07 11:00', null]]],
    'abierto antes de uno cerrado' => [[['2026-12-07 09:00', null], ['2026-12-07 11:00', '2026-12-07 12:00']]],
    'cerrados que se solapan' => [[['2026-12-07 09:00', '2026-12-07 11:00'], ['2026-12-07 10:00', '2026-12-07 12:00']]],
]);

it('un tramo no termina antes de empezar', function (): void {
    soporteTramo('2026-12-07 10:00', '2026-12-07 09:00');
})->throws(RelojInvalido::class);

it('rechaza objetivos de SLA imposibles', function (int $respuesta, int $resolucion): void {
    new ObjetivosSla($respuesta, $resolucion);
})->throws(PoliticaSlaInvalida::class)->with([
    'respuesta en cero' => [0, 60],
    'resolución antes que la respuesta' => [120, 60],
    'más de un año' => [60, 525601],
]);

it('acepta objetivos válidos', function (): void {
    $objetivos = new ObjetivosSla(60, 480);

    expect([$objetivos->respuestaMin, $objetivos->resolucionMin])->toBe([60, 480]);
});
```

**Rojo esperado:** `Class "Hefesto\Modulos\Soporte\Sla\RelojSla" not found`.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR):
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 2 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/RelojSlaTest.php'`
- Sin `--rojo` → `Tests:    16 passed`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 2 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/DominioSinFrenteTest.php'` → `Tests:    8 passed`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 2 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && find presets/modulos/soporte tests/Generador/Modulos/Soporte -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

**Commit:** `feat(soporte): reloj de SLA con pausa, reapertura y cambio de prioridad`.

## Tarea 3: bolsa de horas (`CalculoDeBolsa`, `Periodo`, `ReglasDeTiempo`)

**Archivos en `presets/modulos/soporte/src/Bolsa/`:**
- `LineaDeTiempo.php` (`final readonly`: `int $minutos`, `bool $facturable`, `bool $anulado`, `bool $ajuste = false`). Un registro que no es ajuste no puede tener minutos negativos: lanza `TiempoInvalido`.
- `CalculoDeBolsa.php`: `__construct(int $minutosIncluidos, int $minutosArrastrados, int $tarifaHoraExtraClp)`. Cualquier valor negativo lanza `BolsaInvalida`.
  - `calcular(list<LineaDeTiempo>): ResultadoBolsa`.
  - `arrastreParaSiguiente(ResultadoBolsa $r, bool $arrastre): int`.
- `ResultadoBolsa.php` (`final readonly`: `consumidoMin`, `disponibleMin`, `extraMin`, `montoExtraClp`).
- `Periodo.php`: `static de(CarbonImmutable $instante): string` (`Y-m` en `America/Santiago`) y `static valido(string $periodo): bool`.
- `ReglasDeTiempo.php`: `static validarRegistro(int $minutos, int $minutosNoAnuladosDelAgenteEseDia): void`. Exige minutos entre 1 y 1440 y una suma ≤ 1440. Si no, `TiempoInvalido`.
- `BolsaInvalida.php` y `TiempoInvalido.php`.

**Reglas:**
- **Consumo** = Σ `minutos` de las líneas `facturable && !anulado`, con signo en los ajustes.
- **Extra** = `max(0, consumo − incluidos − arrastrados)`.
- **Disponible** = `max(0, incluidos + arrastrados − consumo)`. El `max(0)` se toma por paridad con el MVP (`tests/sla-bolsa.test.mjs:66`, «nunca queda bolsa negativa») y es **PROVISIONAL**, pendiente de César (no bloquea la ola): la spec §4.7 lo escribe sin `max`. Márcalo con ese texto en el docblock.
- **Monto** = `intdiv(extra × tarifa + 30, 60)`: mitad hacia arriba, solo enteros.
- **Arrastre** = `max(0, incluidos − max(0, consumo − arrastrados))` si `arrastre`; si no, 0. Lo arrastrado vence primero y nunca se acumula (D-4).

Test `tests/Generador/Modulos/Soporte/BolsaTest.php`:

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Soporte\Bolsa\BolsaInvalida;
use Hefesto\Modulos\Soporte\Bolsa\CalculoDeBolsa;
use Hefesto\Modulos\Soporte\Bolsa\LineaDeTiempo;
use Hefesto\Modulos\Soporte\Bolsa\Periodo;
use Hefesto\Modulos\Soporte\Bolsa\ReglasDeTiempo;
use Hefesto\Modulos\Soporte\Bolsa\TiempoInvalido;
use Tests\Generador\Modulos\Soporte\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
});

function soporteBolsa(int $incluidos = 300, int $arrastrados = 0, int $tarifa = 25000): CalculoDeBolsa
{
    return new CalculoDeBolsa($incluidos, $arrastrados, $tarifa);
}

function soporteLinea(int $minutos, bool $facturable = true, bool $anulado = false, bool $ajuste = false): LineaDeTiempo
{
    return new LineaDeTiempo($minutos, $facturable, $anulado, $ajuste);
}

it('alcanza la bolsa: 300 incluidos y 120 usados', function (): void {
    $r = soporteBolsa()->calcular([soporteLinea(120)]);

    expect([$r->consumidoMin, $r->disponibleMin, $r->extraMin, $r->montoExtraClp])->toBe([120, 180, 0, 0]);
});

it('calcula el excedente y su monto en pesos', function (): void {
    $r = soporteBolsa()->calcular([soporteLinea(360)]);

    expect([$r->consumidoMin, $r->disponibleMin, $r->extraMin, $r->montoExtraClp])->toBe([360, 0, 60, 25000]);
});

it('lo no facturable no consume', function (): void {
    $r = soporteBolsa()->calcular([soporteLinea(500, facturable: false), soporteLinea(60)]);

    expect([$r->consumidoMin, $r->extraMin])->toBe([60, 0]);
});

it('lo anulado deja de consumir', function (): void {
    expect(soporteBolsa()->calcular([soporteLinea(120), soporteLinea(200, anulado: true)])->consumidoMin)->toBe(120);
});

it('un ajuste con signo corrige el consumo', function (): void {
    $r = soporteBolsa()->calcular([soporteLinea(400), soporteLinea(-100, ajuste: true)]);

    expect([$r->consumidoMin, $r->disponibleMin, $r->extraMin])->toBe([300, 0, 0]);
});

it('los minutos arrastrados se suman a lo incluido', function (): void {
    $r = soporteBolsa(300, 60)->calcular([soporteLinea(330)]);

    expect([$r->disponibleMin, $r->extraMin])->toBe([30, 0]);
});

it('redondea el monto mitad hacia arriba en enteros', function (int $extra, int $tarifa, int $monto): void {
    expect(soporteBolsa(0, 0, $tarifa)->calcular([soporteLinea($extra)])->montoExtraClp)->toBe($monto);
})->with([
    'un minuto a 25000' => [1, 25000, 417],
    'medio peso sube' => [1, 30, 1],
    'menos de medio peso baja' => [1, 29, 0],
    'hora y media a 25000' => [90, 25000, 37500],
]);

it('el período sale de la fecha local de Santiago', function (): void {
    expect(Periodo::de(CarbonImmutable::parse('2026-03-01T02:00:00Z')))->toBe('2026-02')
        ->and(Periodo::de(CarbonImmutable::parse('2026-03-01T03:00:00Z')))->toBe('2026-03');
});

it('arrastra un solo mes y nunca acumula', function (): void {
    $calculo = soporteBolsa(300, 100);

    expect($calculo->arrastreParaSiguiente($calculo->calcular([soporteLinea(120)]), true))->toBe(280)
        ->and($calculo->arrastreParaSiguiente($calculo->calcular([soporteLinea(120)]), false))->toBe(0)
        ->and($calculo->arrastreParaSiguiente($calculo->calcular([soporteLinea(500)]), true))->toBe(0);
});

it('rechaza parámetros negativos', function (int $incluidos, int $arrastrados, int $tarifa): void {
    new CalculoDeBolsa($incluidos, $arrastrados, $tarifa);
})->throws(BolsaInvalida::class)->with([
    'incluidos' => [-1, 0, 25000],
    'arrastrados' => [300, -1, 25000],
    'tarifa' => [300, 0, -1],
]);

it('un registro que no es ajuste no puede ser negativo', function (): void {
    soporteLinea(-10);
})->throws(TiempoInvalido::class);

it('exige entre 1 y 1440 minutos y respeta el tope diario', function (int $minutos, int $existentes): void {
    ReglasDeTiempo::validarRegistro($minutos, $existentes);
})->throws(TiempoInvalido::class)->with([
    'cero minutos' => [0, 0],
    'más de un día' => [1441, 0],
    'supera el tope del día' => [41, 1400],
]);

it('acepta registros dentro del tope', function (): void {
    ReglasDeTiempo::validarRegistro(40, 1400);
    ReglasDeTiempo::validarRegistro(1440, 0);

    expect(true)->toBeTrue();
});

it('valida la forma del período', function (): void {
    expect([Periodo::valido('2026-02'), Periodo::valido('2026-13'), Periodo::valido('26-02')])->toBe([true, false, false]);
});
```

**Rojo esperado:** `Class "Hefesto\Modulos\Soporte\Bolsa\CalculoDeBolsa" not found`.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR):
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 3 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/BolsaTest.php'`
- Sin `--rojo` → `Tests:    21 passed`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 3 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/DominioSinFrenteTest.php'` → `Tests:    8 passed`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 3 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && find presets/modulos/soporte tests/Generador/Modulos/Soporte -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

**Commit:** `feat(soporte): cálculo de la bolsa de horas con aritmética entera`.

## Tarea 4: migraciones de catálogo y cargador de feriados

Solo entran las tablas que no tocan `cli_*`. Contratos, períodos, tickets, mensajes, notas, adjuntos, registros, tramos, accesos, políticas y agentes van en Fuera de alcance.

**Archivos:**
- `presets/modulos/soporte/database/migrations/0001_create_sop_calendarios_table.php`:
  - `ulid('id')->primary()`, `string('tenant_id', 64)->index()`, `string('nombre', 80)`, `string('zona', 40)->default('America/Santiago')`, `boolean('continuo')->default(false)`, `json('horario')`, `boolean('es_omision')->default(false)`, `timestamps()`;
  - `unique(['tenant_id', 'nombre'])` y `unique(['tenant_id', 'id'])` (esta última es el destino de la FK compuesta de los feriados).
- `0002_create_sop_feriados_table.php`:
  - `ulid('id')->primary()`, `string('tenant_id', 64)->index()`, `ulid('calendario_id')`, `date('fecha')`, `string('nombre', 120)`, `string('origen', 10)` (`semilla|manual`), `timestamps()`;
  - `unique(['tenant_id', 'calendario_id', 'fecha'])`;
  - FK compuesta, sin SQL crudo: `$table->foreign(['tenant_id', 'calendario_id'])->references(['tenant_id', 'id'])->on('sop_calendarios')->cascadeOnDelete();`. Así un feriado de un tenant no puede colgar del calendario de otro. `Blueprint::foreign($columns)` acepta arreglos (`Blueprint.php:752` en el `vendor/` de Laravel).
- `0003_create_sop_categorias_table.php`:
  - `ulid('id')->primary()`, `string('tenant_id', 64)->index()`, `string('nombre', 80)`, `boolean('activo')->default(true)`, `timestamps()`;
  - `unique(['tenant_id', 'nombre'])`.
- Las tres migraciones son clases anónimas con `down()` (`dropIfExists`), sin SQL crudo y sin `enum`. El índice único parcial de `es_omision` (solo Postgres) no entra: la regla «un calendario por omisión por tenant» la hará la Action de la próxima ola.
- `src/Calendario/CargadorDeFeriados.php`: `desdeJson(string $json, int $anio): list<array{fecha:string, nombre:string}>`, ordenado por fecha.
  - Formato `{formato:'hefesto-feriados', version:1, pais:'CL', anio, fuente, revisado_por, revisado_en:'Y-m-d', feriados:[{fecha, nombre}]}`.
  - Rechaza con `FeriadosInvalidos`: JSON roto, clave desconocida, formato o versión ajenos, `anio` distinto del pedido, `revisado_en` que no es una fecha válida, una fecha inválida o de otro año, una fecha repetida y un nombre vacío o de más de 120 caracteres.
  - **No se crea ningún archivo de feriados reales** (R-3: una persona lo revisa contra la fuente oficial).
- `src/Calendario/FeriadosInvalidos.php`.
- `Arranque.php`: se agregan la constante y el método:

```php
    public const RUTA_MIGRACIONES = self::RUTA_MODULO.'/database/migrations';

    /** Bases de prueba aceptadas: `sistema_test` (CI de GitHub, phpunit.xml) o `sistema_def_<nombre>_test`. */
    public const PATRON_BASE_AISLADA = '/^sistema(_def_[a-z0-9_]{1,32})?_test$/';

    /**
     * Corre `migrate:fresh --path`: ejecuta solo las migraciones del módulo, pero BORRA TODAS las tablas de la
     * base actual, no solo las del módulo. Por eso exige la base aislada de test-aislado.sh y, si no lo es,
     * falla ANTES de tocar nada. Sin transacción: MariaDB hace commit implícito en DDL.
     */
    public static function migrarModulo(): void
    {
        $base = (string) \Illuminate\Support\Facades\DB::connection()->getDatabaseName();
        if (preg_match(self::PATRON_BASE_AISLADA, $base) !== 1) {
            throw new \RuntimeException('migrarModulo exige una base de pruebas (sistema_test o sistema_def_<nombre>_test)');
        }

        $codigo = \Illuminate\Support\Facades\Artisan::call('migrate:fresh', [
            '--path' => [self::RUTA_MIGRACIONES],
            '--force' => true,
        ]);
        if ($codigo !== 0) {
            throw new \RuntimeException('migrate:fresh del módulo soporte falló');
        }
    }
```

Test `tests/Generador/Modulos/Soporte/MigracionesDelModuloTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Schema;
use Illuminate\Support\Str;
use Tests\Generador\Modulos\Soporte\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
    Arranque::migrarModulo();
});

function soporteCalendario(string $tenant): string
{
    $id = (string) Str::ulid();
    DB::table('sop_calendarios')->insert([
        'id' => $id, 'tenant_id' => $tenant, 'nombre' => 'Hábil', 'zona' => 'America/Santiago', 'continuo' => false,
        'horario' => (string) json_encode([['dia' => 1, 'inicio' => '09:00', 'fin' => '18:00']]),
        'es_omision' => true, 'created_at' => now(), 'updated_at' => now(),
    ]);

    return $id;
}

function soporteFeriado(string $tenant, string $calendario, string $fecha): void
{
    DB::table('sop_feriados')->insert([
        'id' => (string) Str::ulid(), 'tenant_id' => $tenant, 'calendario_id' => $calendario, 'fecha' => $fecha,
        'nombre' => 'Feriado de prueba', 'origen' => 'manual', 'created_at' => now(), 'updated_at' => now(),
    ]);
}

it('crea las tablas del módulo, todas con tenant', function (): void {
    expect(Schema::hasColumns('sop_calendarios', ['id', 'tenant_id', 'nombre', 'zona', 'continuo', 'horario', 'es_omision']))->toBeTrue()
        ->and(Schema::hasColumns('sop_feriados', ['id', 'tenant_id', 'calendario_id', 'fecha', 'nombre', 'origen']))->toBeTrue()
        ->and(Schema::hasColumns('sop_categorias', ['id', 'tenant_id', 'nombre', 'activo']))->toBeTrue();
});

it('un feriado no se repite en el mismo calendario y tenant', function (): void {
    $calendario = soporteCalendario('isla-a');
    soporteFeriado('isla-a', $calendario, '2027-01-04');
    soporteFeriado('isla-a', $calendario, '2027-01-04');
})->throws(QueryException::class);

it('la misma categoría puede existir en dos tenants pero no dos veces en uno', function (): void {
    $fila = fn (string $tenant): array => [
        'id' => (string) Str::ulid(), 'tenant_id' => $tenant, 'nombre' => 'Correo', 'activo' => true,
        'created_at' => now(), 'updated_at' => now(),
    ];
    DB::table('sop_categorias')->insert($fila('isla-a'));
    DB::table('sop_categorias')->insert($fila('isla-b'));

    expect(DB::table('sop_categorias')->count())->toBe(2)
        ->and(fn () => DB::table('sop_categorias')->insert($fila('isla-a')))->toThrow(QueryException::class);
});

it('un feriado de un tenant no puede colgar del calendario de otro tenant', function (): void {
    $calendarioDeA = soporteCalendario('isla-a');
    soporteFeriado('isla-b', $calendarioDeA, '2027-01-04');
})->throws(QueryException::class);

it('migrarModulo se niega fuera de la base aislada y no toca nada', function (): void {
    $conexion = (string) config('database.default');
    $clave = "database.connections.{$conexion}.database";
    $original = config($clave);
    config([$clave => 'sistema']);
    DB::purge($conexion);

    try {
        expect(fn () => Arranque::migrarModulo())->toThrow(RuntimeException::class);
    } finally {
        config([$clave => $original]);
        DB::purge($conexion);
    }

    expect(Schema::hasTable('sop_calendarios'))->toBeTrue();
});

it('borrar un calendario borra sus feriados', function (): void {
    $calendario = soporteCalendario('isla-a');
    soporteFeriado('isla-a', $calendario, '2027-01-04');
    DB::table('sop_calendarios')->where('id', $calendario)->delete();

    expect(DB::table('sop_feriados')->count())->toBe(0);
});

it('revierte sin dejar tablas', function (): void {
    expect(Artisan::call('migrate:rollback', ['--path' => [Arranque::RUTA_MIGRACIONES], '--force' => true]))->toBe(0)
        ->and(Schema::hasTable('sop_calendarios'))->toBeFalse()
        ->and(Schema::hasTable('sop_feriados'))->toBeFalse()
        ->and(Schema::hasTable('sop_categorias'))->toBeFalse();
});

it('las migraciones son portables: sin SQL crudo ni enum', function (): void {
    $archivos = File::files(base_path(Arranque::RUTA_MIGRACIONES));

    expect($archivos)->toHaveCount(3);
    foreach ($archivos as $archivo) {
        expect(preg_match('/DB::(statement|unprepared|raw)|->enum\(/', $archivo->getContents()))->toBe(0, $archivo->getFilename());
    }
});
```

Test `tests/Generador/Modulos/Soporte/FeriadosTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Soporte\Calendario\Calendario;
use Hefesto\Modulos\Soporte\Calendario\CargadorDeFeriados;
use Hefesto\Modulos\Soporte\Calendario\FeriadosInvalidos;
use Hefesto\Modulos\Soporte\Calendario\MinutosHabiles;
use Tests\Generador\Modulos\Soporte\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
});

function soporteArchivoFeriados(array $cambios = []): string
{
    return (string) json_encode(array_merge([
        'formato' => 'hefesto-feriados',
        'version' => 1,
        'pais' => 'CL',
        'anio' => 2027,
        'fuente' => 'Fixture sintético de prueba',
        'revisado_por' => 'Revisor de prueba',
        'revisado_en' => '2026-12-01',
        'feriados' => [
            ['fecha' => '2027-03-15', 'nombre' => 'Feriado de prueba B'],
            ['fecha' => '2027-01-04', 'nombre' => 'Feriado de prueba A'],
        ],
    ], $cambios));
}

it('carga un archivo válido, ordenado, y el calendario lo respeta', function (): void {
    $feriados = (new CargadorDeFeriados)->desdeJson(soporteArchivoFeriados(), 2027);
    $minutos = new MinutosHabiles(Calendario::porOmision(array_column($feriados, 'fecha')));

    expect($feriados)->toBe([
        ['fecha' => '2027-01-04', 'nombre' => 'Feriado de prueba A'],
        ['fecha' => '2027-03-15', 'nombre' => 'Feriado de prueba B'],
    ])->and($minutos->sumar(Arranque::enSantiago('2027-01-01 17:30'), 60)->toIso8601String())
        ->toBe('2027-01-05T09:30:00-03:00');
});

it('rechaza un archivo de feriados que no cumple el formato', function (array $cambios): void {
    (new CargadorDeFeriados)->desdeJson(soporteArchivoFeriados($cambios), 2027);
})->throws(FeriadosInvalidos::class)->with([
    'formato ajeno' => [['formato' => 'otro']],
    'versión desconocida' => [['version' => 2]],
    'año distinto al pedido' => [['anio' => 2026]],
    'sin revisión humana' => [['revisado_en' => '']],
    'fecha de otro año' => [['feriados' => [['fecha' => '2026-12-25', 'nombre' => 'Feriado de prueba']]]],
    'fecha imposible' => [['feriados' => [['fecha' => '2027-02-30', 'nombre' => 'Feriado de prueba']]]],
    'fecha repetida' => [['feriados' => [['fecha' => '2027-01-04', 'nombre' => 'A'], ['fecha' => '2027-01-04', 'nombre' => 'B']]]],
    'nombre vacío' => [['feriados' => [['fecha' => '2027-01-04', 'nombre' => '']]]],
    'clave desconocida' => [['url' => 'https://ejemplo.invalid']],
]);

it('rechaza lo que no es JSON', function (): void {
    (new CargadorDeFeriados)->desdeJson('{roto', 2027);
})->throws(FeriadosInvalidos::class);
```

**Test estático sin base (agregar; escribirlo primero)**, `tests/Generador/Modulos/Soporte/MigracionesEstaticasTest.php`. Es lo que
da rojo y verde locales a las migraciones: lee los archivos, no abre base ni arranca el módulo.

```php
<?php

declare(strict_types=1);

use Tests\Generador\Modulos\Soporte\Arranque;

/** @return array<string, string> contenido de cada migración del módulo, por nombre de archivo */
function soporteMigracionesComoTexto(): array
{
    $texto = [];

    foreach (glob(dirname(__DIR__, 4).'/presets/modulos/soporte/database/migrations/*.php') ?: [] as $ruta) {
        $texto[basename($ruta)] = (string) file_get_contents($ruta);
    }

    ksort($texto);

    return $texto;
}

it('hay tres migraciones con los nombres del plan', function (): void {
    expect(array_keys(soporteMigracionesComoTexto()))->toBe([
        '0001_create_sop_calendarios_table.php',
        '0002_create_sop_feriados_table.php',
        '0003_create_sop_categorias_table.php',
    ]);
});

it('declaran las columnas, los únicos y la clave foránea compuesta', function (): void {
    $migraciones = soporteMigracionesComoTexto();

    expect($migraciones['0001_create_sop_calendarios_table.php'] ?? '')
        ->toContain("'sop_calendarios'", "'es_omision'", "'horario'", "unique(['tenant_id', 'nombre'])", "unique(['tenant_id', 'id'])")
        ->and($migraciones['0002_create_sop_feriados_table.php'] ?? '')
        ->toContain(
            "'sop_feriados'",
            "unique(['tenant_id', 'calendario_id', 'fecha'])",
            "foreign(['tenant_id', 'calendario_id'])",
            "references(['tenant_id', 'id'])",
            "on('sop_calendarios')",
            'cascadeOnDelete',
        )
        ->and($migraciones['0003_create_sop_categorias_table.php'] ?? '')
        ->toContain("'sop_categorias'", "unique(['tenant_id', 'nombre'])");
});

it('son portables: sin SQL crudo ni enum, con down y dropIfExists', function (): void {
    foreach (soporteMigracionesComoTexto() as $texto) {
        expect($texto)->not->toMatch('/DB::(statement|unprepared|raw)|->enum\(/')
            ->and($texto)->toContain('function down')
            ->and($texto)->toContain('dropIfExists');
    }
});

it('la guarda de migrarModulo acepta solo la base aislada de pruebas', function (): void {
    expect(preg_match(Arranque::PATRON_BASE_AISLADA, 'sistema_def_soporte_test'))->toBe(1)
        ->and(preg_match(Arranque::PATRON_BASE_AISLADA, 'sistema_test'))->toBe(1)
        ->and(preg_match(Arranque::PATRON_BASE_AISLADA, 'sistema'))->toBe(0)
        ->and(preg_match(Arranque::PATRON_BASE_AISLADA, 'sistema_prod_test_x'))->toBe(0)
        ->and(preg_match(Arranque::PATRON_BASE_AISLADA, 'sistema_def_soporte'))->toBe(0)
        ->and(preg_match(Arranque::PATRON_BASE_AISLADA, 'produccion'))->toBe(0);
});
```

**Rojo esperado:** `FeriadosTest`: `Class "...CargadorDeFeriados" not found`; `MigracionesEstaticasTest`: el primer test falla porque no hay migraciones (`[]` en lugar de las tres) y `Arranque::PATRON_BASE_AISLADA` no existe aún.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR):
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 4 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/FeriadosTest.php'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 4 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/MigracionesEstaticasTest.php'`
- Sin `--rojo` → `FeriadosTest`: `Tests:    11 passed`; `MigracionesEstaticasTest`: `Tests:    4 passed` (15 en total locales).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 4 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/DominioSinFrenteTest.php'` → `Tests:    8 passed`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 4 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && find presets/modulos/soporte tests/Generador/Modulos/Soporte -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.
- **Solo en el CI del PR (no se corre aquí, necesita base):** `MigracionesDelModuloTest.php` (8 tests, escrito literal arriba: migra
  con `migrate:fresh --path` sobre MariaDB, únicos, FK compuesta, rollback). Lo local para las migraciones es
  `MigracionesEstaticasTest`; el comportamiento sobre base lo verifica el CI.

**Commit:** `feat(soporte): migraciones de calendarios, feriados y categorías, y cargador de feriados`.

## Tarea 5: lector y validador del respaldo `hefesto-soporte` v1

**Archivos:**
- `src/Importador/LectorDeRespaldo.php`: `__construct(private string $directorioPermitido, private int $maxBytes = 20_971_520)` y `leer(string $ruta): array`. Algoritmo, en este orden, rechazando con `RespaldoIlegible` en cada paso:
  1. `realpath($directorioPermitido)`; si es `false`, rechazo.
  2. `is_link($ruta)` sobre el último componente → rechazo (aunque el enlace apunte dentro del directorio).
  3. `realpath($ruta)`; si es `false`, rechazo. La ruta canónica debe empezar por `<directorio canónico>/`; si no (ruta fuera, `../`, o un directorio padre que es un enlace hacia fuera), rechazo.
  4. `fopen($real, 'rb')` **una sola vez**; `fstat` sobre el descriptor: debe ser archivo regular y `size <= maxBytes`.
  5. Leer con `stream_get_contents($h, $maxBytes + 1)`; si devuelve más de `maxBytes` bytes, rechazo. Cerrar el descriptor.
  6. `json_decode(..., JSON_THROW_ON_ERROR)`; JSON inválido o que no es objeto ni arreglo → rechazo.
  - El mensaje lleva solo un código corto (`ruta`, `enlace`, `tamano`, `json`, `forma`): nunca contenido del archivo ni la ruta.
  - La ruta y el directorio los entrega el operador por línea de comandos (ola 2), nunca una petición. Queda una carrera residual entre `realpath` y `fopen` si alguien con escritura en el directorio cambia un padre por un enlace; se acepta porque el directorio es del operador y se documenta en el README.
  - No se conecta a ninguna base ni lee credenciales: solo lee el archivo de exportación.
- `src/Importador/RespaldoIlegible.php`.
- `src/Importador/ValidadorEstadoV1.php`: `validar(mixed $payload): array` devuelve el estado sin cambios. Es un port de `lib/transfer.ts:2` con controles extra:
  1. Formato:
     - El payload tiene que ser un arreglo.
     - `$estado = $payload['state'] ?? $payload`.
     - Si el envoltorio declara un `format` distinto de `hefesto-soporte` → `formato`.
     - El estado debe traer `format === 'hefesto-soporte'` y `schemaVersion === 1` → si no, `formato`.
  2. `customers`, `agents`, `contracts`, `tickets`, `articles` y `audit` tienen que ser listas de arreglos → si no, `coleccion:<k>`. Cada elemento lleva un `id` string no vacío y único dentro de su colección → si no, `id:<k>`.
  3. `settings.name` es un string no vacío y `settings.email` y `settings.phone` son strings (pueden ser vacíos) → si no, `ajustes`. Para `Baja`, `Normal`, `Alta` y `Urgente`, `response` y `resolution` son enteros ≥ 1 → si no, `plazos`.
  4. **Tipo y presencia: todo campo que lee el mapeador es obligatorio y se comprueba su tipo** (un string vacío es válido donde se indica; `null` o ausente no lo son salvo en los campos «opcionales»). Reglas de fecha:
     - **Instante**: cumple `^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d{1,3})?Z$`, con `checkdate` sobre año-mes-día, hora < 24, minuto < 60 y segundo < 60. Nada de fechas relativas (`tomorrow`, `now`), sin zona ni con desfase.
     - **Día**: `Y-m-d` con `checkdate`.
  5. Clientes → `cliente:<id>`: `name` string no vacío; `contact`, `email`, `phone` y `notes` strings.
  6. Agentes → `agente:<id>`: `name` string no vacío, `specialty` string y `active` booleano.
  7. Contratos → `contrato:<id>`:
     - `customerId` existe y `name` es un string no vacío; `notes` es string;
     - `start` y `end` son días válidos y `end >= start`;
     - `includedMinutes`, `monthlyFee` y `hourlyRate` son enteros ≥ 0.
  8. Tickets → `ticket:<id>`:
     - `id` cumple `^[1-9]\d{0,8}$` (decimal canónico sin ceros iniciales y ≤ 999999999, para que `max(id)+1` no desborde); como no admite ceros iniciales, la unicidad como string equivale a la numérica;
     - `customerId` existe; `title` string no vacío; `description` y `category` strings;
     - `agentId` es vacío o existe; `contractId` es vacío, ausente o un contrato **del mismo cliente**;
     - `status` está en los cinco estados (`domain.ts:4`) y `priority` en las cuatro prioridades (`domain.ts:5`);
     - `createdAt`, `responseDue` y `resolutionDue` son instantes; `firstResponseAt`, `resolvedAt` y `closedAt` son opcionales (ausentes o `null`) y, si están, instantes;
     - `resolution` y `verification` son opcionales y, si están, strings;
     - `messages`, `timeEntries` y `history` son listas (cada elemento de `history` es un arreglo).
  9. Registros de tiempo → `tiempo:<id>`:
     - `id` único dentro del ticket y `agentId` existente;
     - `minutes` entero entre 0 y 1440, `date` día válido, `billable` booleano y `description` string;
     - `voided` es opcional y, si está, booleano; si `voided === true`, `originalMinutes` es un entero entre 1 y 1440 y `voidReason` es un string.
  10. Mensajes → `mensaje:<idTicket>`: `id` string, `kind` es uno de los tres, `body`, `reference` y `actor` son strings y `date` es un instante.
  11. Artículos → `articulo:<id>`: `title`, `category` y `body` son strings (`title` no vacío).
  12. Auditoría → `auditoria:<id>`: `date` es un instante y `action` es un string. Los demás campos (`actor`, `detail`, `reference`) no se leen.

  Los ids del código se limpian con `^[A-Za-z0-9_-]{1,40}$`; si no cumplen, se usa `?`. **Ningún mensaje de excepción lleva texto del respaldo** (descripciones, cuerpos, notas, títulos): solo el código.
- `src/Importador/EstadoMvpInvalido.php` (`RuntimeException` con `public readonly string $codigo`). Mensaje: `Respaldo de soporte inválido ({codigo})`.
- `Arranque.php`: se agrega

```php
    /** @return array<string, mixed> */
    public static function respaldoMvp(): array
    {
        $datos = json_decode((string) file_get_contents(base_path('tests/Generador/Modulos/Soporte/fixtures/respaldo-soporte-v1.json')), true, 512, JSON_THROW_ON_ERROR);
        if (! is_array($datos)) {
            throw new \RuntimeException('fixture de soporte ilegible');
        }

        return $datos;
    }
```

- Fixture sintético `tests/Generador/Modulos/Soporte/fixtures/respaldo-soporte-v1.json`, tal cual. Usa nombres de fantasía, el dominio `@demo.invalid` y teléfonos `0000`. No trae ningún dato del `seed()` del MVP.

```json
{
  "format": "hefesto-soporte",
  "schemaVersion": 1,
  "exportedAt": "2026-11-20T15:00:00.000Z",
  "state": {
    "format": "hefesto-soporte",
    "schemaVersion": 1,
    "settings": {
      "name": "Mesa Ficticia",
      "email": "",
      "phone": "",
      "sla": {
        "Baja": {"response": 24, "resolution": 120},
        "Normal": {"response": 8, "resolution": 48},
        "Alta": {"response": 4, "resolution": 24},
        "Urgente": {"response": 1, "resolution": 8}
      }
    },
    "customers": [
      {"id": "c1", "name": "Empresa Ficticia Uno", "contact": "Contacto Ficticio Uno", "email": "contacto.uno@demo.invalid", "phone": "+56 2 0000 0001", "notes": "Cliente de prueba"},
      {"id": "c2", "name": "Empresa Ficticia Dos", "contact": "", "email": "mesa.dos@demo.invalid", "phone": "", "notes": ""}
    ],
    "agents": [
      {"id": "a1", "name": "Agente Ficticio A", "specialty": "Redes", "active": true},
      {"id": "a2", "name": "Agente Ficticio B", "specialty": "", "active": false}
    ],
    "contracts": [
      {"id": "k1", "customerId": "c1", "name": "Bolsa mensual de prueba", "start": "2026-09-01", "end": "2027-08-31", "includedMinutes": 300, "monthlyFee": 90000, "hourlyRate": 25000, "notes": ""}
    ],
    "tickets": [
      {
        "id": "2001", "customerId": "c1", "contractId": "k1", "title": "Impresora de prueba no imprime", "description": "Descripción sintética CANARIO-DESC-9c1e",
        "category": "Hardware", "priority": "Normal", "status": "Cerrado", "agentId": "a1",
        "createdAt": "2026-10-05T12:00:00.000Z", "responseDue": "2026-10-05T20:00:00.000Z", "resolutionDue": "2026-10-07T12:00:00.000Z",
        "firstResponseAt": "2026-10-05T13:00:00.000Z", "resolvedAt": "2026-10-06T12:00:00.000Z", "closedAt": "2026-10-07T12:00:00.000Z",
        "resolution": "Se reinstaló el controlador", "verification": "Imprime página de prueba",
        "messages": [
          {"id": "m1", "kind": "Mensaje del cliente", "body": "No imprime desde ayer CANARIO-MSG-52bd", "reference": "", "date": "2026-10-05T12:00:00.000Z", "actor": "operador@demo.invalid"},
          {"id": "m2", "kind": "Nota interna", "body": "CANARIO-NOTA-7f3a revisar cola de impresión", "reference": "", "date": "2026-10-05T12:30:00.000Z", "actor": "operador@demo.invalid"},
          {"id": "m3", "kind": "Respuesta entregada", "body": "Te llamamos para revisar", "reference": "Llamada 1", "date": "2026-10-05T13:00:00.000Z", "actor": "operador@demo.invalid"}
        ],
        "timeEntries": [
          {"id": "e1", "agentId": "a1", "date": "2026-10-05", "minutes": 90, "billable": true, "description": "Diagnóstico remoto"},
          {"id": "e2", "agentId": "a1", "date": "2026-10-06", "minutes": 0, "billable": true, "description": "Visita duplicada", "voided": true, "originalMinutes": 45, "voidReason": "Registro duplicado"},
          {"id": "e3", "agentId": "a1", "date": "2026-10-06", "minutes": 30, "billable": false, "description": "Seguimiento interno"}
        ],
        "history": [
          {"date": "2026-10-07T12:00:00.000Z", "text": "Estado: Cerrado · HISTORIA-SECRETA", "actor": "operador@demo.invalid"}
        ]
      },
      {
        "id": "2002", "customerId": "c1", "contractId": "k1", "title": "Correo de prueba rebota", "description": "Descripción sintética dos",
        "category": "Correo", "priority": "Alta", "status": "En curso", "agentId": "a1",
        "createdAt": "2026-11-10T12:00:00.000Z", "responseDue": "2026-11-10T16:00:00.000Z", "resolutionDue": "2026-11-11T12:00:00.000Z",
        "messages": [],
        "timeEntries": [
          {"id": "e4", "agentId": "a1", "date": "2026-11-10", "minutes": 120, "billable": true, "description": "Revisión de registros DNS"}
        ],
        "history": []
      },
      {
        "id": "2003", "customerId": "c2", "title": "Consulta general de prueba", "description": "Sin contrato",
        "category": "General", "priority": "Baja", "status": "Nuevo", "agentId": "",
        "createdAt": "2026-11-18T12:00:00.000Z", "responseDue": "2026-11-19T12:00:00.000Z", "resolutionDue": "2026-11-23T12:00:00.000Z",
        "messages": [], "timeEntries": [], "history": []
      }
    ],
    "articles": [
      {"id": "ar1", "title": "Procedimiento de prueba", "category": "General", "body": "Paso 1. Paso 2.", "updatedAt": "2026-09-01T12:00:00.000Z"}
    ],
    "audit": [
      {"id": "au1", "date": "2026-10-07T12:00:00.000Z", "actor": "operador@demo.invalid", "action": "status", "reference": "2001", "detail": "DETALLE-SECRETO"}
    ]
  }
}
```

Test `tests/Generador/Modulos/Soporte/ValidadorEstadoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Soporte\Importador\EstadoMvpInvalido;
use Hefesto\Modulos\Soporte\Importador\ValidadorEstadoV1;
use Illuminate\Support\Arr;
use Tests\Generador\Modulos\Soporte\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
});

function soporteCodigoDeRechazo(mixed $payload): string
{
    try {
        (new ValidadorEstadoV1)->validar($payload);
    } catch (EstadoMvpInvalido $e) {
        return $e->codigo;
    }

    return 'aceptado';
}

it('acepta el respaldo envuelto y el estado suelto', function (): void {
    $respaldo = Arranque::respaldoMvp();

    expect((new ValidadorEstadoV1)->validar($respaldo))->toBe($respaldo['state'])
        ->and((new ValidadorEstadoV1)->validar($respaldo['state']))->toBe($respaldo['state']);
});

it('rechaza cada defecto del estado con su código', function (string $ruta, mixed $valor, string $codigo): void {
    $estado = Arranque::respaldoMvp()['state'];
    if ($valor === '__quitar__') {
        Arr::forget($estado, $ruta);
    } else {
        Arr::set($estado, $ruta, $valor);
    }

    expect(soporteCodigoDeRechazo($estado))->toBe($codigo);
})->with([
    'formato ajeno' => ['format', 'hefesto-taller', 'formato'],
    'versión 2' => ['schemaVersion', 2, 'formato'],
    'agentes no es lista' => ['agents', 'x', 'coleccion:agents'],
    'cliente duplicado' => ['customers.1.id', 'c1', 'id:customers'],
    'ajustes sin nombre' => ['settings.name', '', 'ajustes'],
    'plazo en cero' => ['settings.sla.Baja.response', 0, 'plazos'],
    'contrato al revés' => ['contracts.0.end', '2026-08-01', 'contrato:k1'],
    'contrato de cliente inexistente' => ['contracts.0.customerId', 'c9', 'contrato:k1'],
    'ticket con id no numérico' => ['tickets.0.id', 'T-1', 'ticket:T-1'],
    'contrato de otro cliente' => ['tickets.2.contractId', 'k1', 'ticket:2003'],
    'agente inexistente' => ['tickets.0.agentId', 'zz', 'ticket:2001'],
    'prioridad inventada' => ['tickets.1.priority', 'Crítica', 'ticket:2002'],
    'estado inventado' => ['tickets.1.status', 'Pausado', 'ticket:2002'],
    'minutos sobre 1440' => ['tickets.1.timeEntries.0.minutes', 1441, 'tiempo:e4'],
    'facturable no booleano' => ['tickets.1.timeEntries.0.billable', 'si', 'tiempo:e4'],
    'anulado sin minutos originales' => ['tickets.0.timeEntries.1.originalMinutes', '__quitar__', 'tiempo:e2'],
    'tipo de mensaje desconocido' => ['tickets.0.messages.0.kind', 'Correo', 'mensaje:2001'],
    'ticket sin título' => ['tickets.1.title', '__quitar__', 'ticket:2002'],
    'ticket con título mal tipado' => ['tickets.1.title', 123, 'ticket:2002'],
    'fecha relativa' => ['tickets.1.createdAt', 'tomorrow', 'ticket:2002'],
    'instante sin zona' => ['tickets.1.createdAt', '2026-11-10T12:00:00', 'ticket:2002'],
    'instante opcional mal formado' => ['tickets.0.closedAt', 'mañana', 'ticket:2001'],
    'id con cero inicial' => ['tickets.2.id', '01', 'ticket:01'],
    'id sobre el tope' => ['tickets.2.id', '1000000000', 'ticket:1000000000'],
    'id de ticket repetido' => ['tickets.2.id', '2001', 'id:tickets'],
    'cliente sin nombre' => ['customers.0.name', '__quitar__', 'cliente:c1'],
    'mensaje con fecha relativa' => ['tickets.0.messages.0.date', 'yesterday', 'mensaje:2001'],
    'tiempo con fecha imposible' => ['tickets.1.timeEntries.0.date', '2026-02-31', 'tiempo:e4'],
    'tiempo sin descripción' => ['tickets.1.timeEntries.0.description', '__quitar__', 'tiempo:e4'],
    'agente con activo no booleano' => ['agents.0.active', 'si', 'agente:a1'],
    'artículo sin cuerpo' => ['articles.0.body', '__quitar__', 'articulo:ar1'],
    'auditoría con fecha relativa' => ['audit.0.date', 'now', 'auditoria:au1'],
    'contrato sin notas' => ['contracts.0.notes', '__quitar__', 'contrato:k1'],
]);

it('rechaza lo que no es un arreglo', function (): void {
    expect(soporteCodigoDeRechazo('texto'))->toBe('formato');
});

it('el envoltorio no puede declarar otro formato', function (): void {
    $respaldo = Arranque::respaldoMvp();
    $respaldo['format'] = 'hefesto-taller';

    expect(soporteCodigoDeRechazo($respaldo))->toBe('formato');
});

it('el rechazo no repite contenido del respaldo', function (): void {
    $estado = Arranque::respaldoMvp()['state'];
    $estado['tickets'][0]['messages'][1]['kind'] = 'Correo';
    $error = null;
    try {
        (new ValidadorEstadoV1)->validar($estado);
    } catch (EstadoMvpInvalido $capturado) {
        $error = $capturado;
    }

    expect($error)->toBeInstanceOf(EstadoMvpInvalido::class)
        ->and($error?->getMessage())->not->toContain('CANARIO-NOTA-7f3a')
        ->not->toContain('demo.invalid');
});

it('ninguna excepción del validador repite textos libres', function (string $ruta, mixed $valor): void {
    $estado = Arranque::respaldoMvp()['state'];
    Arr::set($estado, $ruta, $valor);
    $texto = '';
    try {
        (new ValidadorEstadoV1)->validar($estado);
    } catch (EstadoMvpInvalido $capturado) {
        $texto = $capturado->getMessage().' '.$capturado->codigo;
    }

    expect($texto)->not->toBe('')
        ->and($texto)->not->toContain('CANARIO-');
})->with([
    'prioridad inválida junto a la descripción' => ['tickets.0.priority', 'Crítica'],
    'fecha relativa en un mensaje con canario' => ['tickets.0.messages.0.date', 'ayer'],
    'tipo inválido en la nota interna' => ['tickets.0.messages.1.kind', 'Correo'],
    'descripción mal tipada' => ['tickets.0.description', 5],
]);
```

Test `tests/Generador/Modulos/Soporte/LectorDeRespaldoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Soporte\Importador\LectorDeRespaldo;
use Hefesto\Modulos\Soporte\Importador\RespaldoIlegible;
use Illuminate\Support\Facades\File;
use Tests\Generador\Modulos\Soporte\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
    $this->dir = storage_path('framework/testing/soporte-'.bin2hex(random_bytes(4)));
    File::ensureDirectoryExists($this->dir);
});

afterEach(function (): void {
    File::deleteDirectory($this->dir);
});

it('lee el archivo de exportación del MVP desde el directorio permitido', function (): void {
    $directorio = base_path('tests/Generador/Modulos/Soporte/fixtures');
    $datos = (new LectorDeRespaldo($directorio))->leer($directorio.'/respaldo-soporte-v1.json');

    expect($datos['format'])->toBe('hefesto-soporte')
        ->and($datos['state']['tickets'])->toHaveCount(3);
});

it('rechaza un archivo que no existe', function (): void {
    (new LectorDeRespaldo($this->dir))->leer($this->dir.'/no-existe.json');
})->throws(RespaldoIlegible::class);

it('rechaza un directorio permitido que no existe', function (): void {
    File::put($this->dir.'/a.json', '{}');

    (new LectorDeRespaldo($this->dir.'/no-existe'))->leer($this->dir.'/a.json');
})->throws(RespaldoIlegible::class);

it('rechaza un enlace simbólico hacia fuera del directorio', function (): void {
    $fuera = storage_path('framework/testing/soporte-fuera-'.bin2hex(random_bytes(4)).'.json');
    File::put($fuera, '{}');
    symlink($fuera, $this->dir.'/enlace.json');

    try {
        (new LectorDeRespaldo($this->dir))->leer($this->dir.'/enlace.json');
    } finally {
        File::delete($fuera);
    }
})->throws(RespaldoIlegible::class);

it('rechaza un enlace simbólico aunque apunte dentro del directorio', function (): void {
    File::put($this->dir.'/real.json', '{}');
    symlink($this->dir.'/real.json', $this->dir.'/enlace.json');

    (new LectorDeRespaldo($this->dir))->leer($this->dir.'/enlace.json');
})->throws(RespaldoIlegible::class);

it('rechaza una ruta fuera del directorio permitido', function (): void {
    $fuera = storage_path('framework/testing/soporte-fuera-'.bin2hex(random_bytes(4)).'.json');
    File::put($fuera, '{}');

    try {
        (new LectorDeRespaldo($this->dir))->leer($fuera);
    } finally {
        File::delete($fuera);
    }
})->throws(RespaldoIlegible::class);

it('rechaza una ruta con ../ que sale del directorio', function (): void {
    $fuera = storage_path('framework/testing/soporte-fuera-'.bin2hex(random_bytes(4)).'.json');
    File::put($fuera, '{}');

    try {
        (new LectorDeRespaldo($this->dir))->leer($this->dir.'/../'.basename($fuera));
    } finally {
        File::delete($fuera);
    }
})->throws(RespaldoIlegible::class);

it('rechaza un directorio padre que es un enlace hacia fuera', function (): void {
    $otro = storage_path('framework/testing/soporte-otro-'.bin2hex(random_bytes(4)));
    File::ensureDirectoryExists($otro);
    File::put($otro.'/a.json', '{}');
    symlink($otro, $this->dir.'/sub');

    try {
        (new LectorDeRespaldo($this->dir))->leer($this->dir.'/sub/a.json');
    } finally {
        File::deleteDirectory($otro);
    }
})->throws(RespaldoIlegible::class);

it('rechaza un archivo demasiado grande', function (): void {
    File::put($this->dir.'/grande.json', (string) json_encode(['x' => str_repeat('a', 200)]));

    (new LectorDeRespaldo($this->dir, 100))->leer($this->dir.'/grande.json');
})->throws(RespaldoIlegible::class);

it('el límite de tamaño es exacto: justo en maxBytes pasa y un byte más no', function (): void {
    $contenido = (string) json_encode(['x' => str_repeat('a', 50)]);
    File::put($this->dir.'/justo.json', $contenido);

    $datos = (new LectorDeRespaldo($this->dir, strlen($contenido)))->leer($this->dir.'/justo.json');
    $rechazado = null;
    try {
        (new LectorDeRespaldo($this->dir, strlen($contenido) - 1))->leer($this->dir.'/justo.json');
    } catch (RespaldoIlegible $capturado) {
        $rechazado = $capturado;
    }

    expect($datos)->toBe(['x' => str_repeat('a', 50)])
        ->and($rechazado)->toBeInstanceOf(RespaldoIlegible::class);
});

it('rechaza lo que no es JSON sin repetir su contenido', function (): void {
    File::put($this->dir.'/roto.json', '{"secreto":"CANARIO-LECTOR"');
    $error = null;
    try {
        (new LectorDeRespaldo($this->dir))->leer($this->dir.'/roto.json');
    } catch (RespaldoIlegible $capturado) {
        $error = $capturado;
    }

    expect($error)->toBeInstanceOf(RespaldoIlegible::class)
        ->and($error?->getMessage())->not->toContain('CANARIO-LECTOR');
});

it('rechaza un JSON escalar', function (): void {
    File::put($this->dir.'/escalar.json', '"solo texto"');

    (new LectorDeRespaldo($this->dir))->leer($this->dir.'/escalar.json');
})->throws(RespaldoIlegible::class);
```

**Rojo esperado:** `Class "Hefesto\Modulos\Soporte\Importador\ValidadorEstadoV1" not found` y `...LectorDeRespaldo" not found`.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR):
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 5 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/ValidadorEstadoTest.php'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 5 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/LectorDeRespaldoTest.php'`
- Sin `--rojo` → `ValidadorEstadoTest`: `Tests:    41 passed` (1 + 33 + 3 sueltos + 4 de canario); `LectorDeRespaldoTest`: `Tests:    12 passed` (53 en total).
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 5 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/DominioSinFrenteTest.php'` → `Tests:    8 passed`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 5 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && find presets/modulos/soporte tests/Generador/Modulos/Soporte -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

**Commit:** `feat(soporte): lector y validador del respaldo hefesto-soporte v1`.

## Tarea 6: mapeador del MVP a un plan de importación, con cuadratura

**Archivos:**
- `src/Enums/Prioridad.php` (string enum: `Baja='baja'`, `Normal='normal'`, `Alta='alta'`, `Urgente='urgente'`) con `static desdeMvp(string): self`. Traduce `Baja`… por nombre y lanza `\InvalidArgumentException` si no reconoce el valor; el mensaje es fijo y **no repite el valor recibido** (igual en `EstadoTicket`).
- `src/Enums/EstadoTicket.php` (`Nuevo='nuevo'`, `EnCurso='en_curso'`, `EsperandoCliente='esperando_cliente'`, `Resuelto='resuelto'`, `Cerrado='cerrado'`) con `desdeMvp`.
- `src/Importador/PlanDeImportacion.php`, `final readonly`, con propiedades públicas promovidas y formas en PHPDoc. **El orden de las claves es contrato:**
  - `emisor` `{nombre, correo, telefono}`;
  - `clientes` `list{origen, tipo:'empresa', razon_social, correo, telefono, notas, contacto: ?{nombre, correo, telefono}}`. Si hay `contact`, el correo y el teléfono van al contacto y en el cliente quedan en `null`. Los strings vacíos pasan a `null`;
  - `agentes` `list{origen, nombre_visible, especialidad, activo, user_id:null}`;
  - `contratos` `list{origen, cliente_origen, nombre, inicio, fin, minutos_incluidos_mes, cuota_mensual_clp, tarifa_hora_extra_clp, arrastre:false, notas}`;
  - `politicas` `list{prioridad, respuesta_min, resolucion_min, calendario:'continuo'}`, en orden baja, normal, alta, urgente, con horas × 60 (D-21);
  - `tickets` `list{origen, numero:'TK-<id>', cliente_origen, contrato_origen, agente_origen, categoria, titulo, descripcion, prioridad, estado, canal:'importado', creado_en, sla_respuesta_objetivo_min, sla_resolucion_objetivo_min, sla_respuesta_consumido_min, sla_resolucion_consumido_min, sla_respuesta_incumplido, sla_resolucion_incumplido, primera_respuesta_en, resuelto_en, cerrado_en, resolucion, verificacion}`. Los cálculos de SLA siguen la §10.1 de la spec:
    - **Objetivo** = minutos continuos de `createdAt` a `responseDue` / `resolutionDue`.
    - **Consumido de respuesta**: de `createdAt` a `firstResponseAt` o, si no hay, a `ahora`.
    - **Consumido de resolución**: de `createdAt` a `resolvedAt`, `closedAt` o `ahora`, en ese orden.
    - **Incumplido** = `consumido > objetivo`.
  - `mensajes` `list{ticket_origen, autor_tipo:'agente'|'solicitante', canal:'otro', cuerpo, referencia, creado_en}`: solo `Respuesta entregada` y `Mensaje del cliente`;
  - `notasInternas` `list{ticket_origen, cuerpo, creado_en}`: solo `Nota interna`;
  - `registrosTiempo` `list{origen, ticket_origen, agente_origen, contrato_origen, periodo, fecha, minutos, facturable, descripcion, anulado, motivo_anulacion}`. En un anulado, `minutos = originalMinutes`. `periodo` = `substr(fecha,0,7)` solo si es facturable y tiene contrato;
  - `periodos` `list{contrato_origen, periodo, estado, minutos_incluidos}`, uno por cada par (contrato, mes) con registros facturables, ordenados. Quedan `abierto` solo si coinciden con `Periodo::de($ahora)`;
  - `articulos` `list{origen, titulo, categoria, cuerpo, visibilidad:'interno'}`;
  - `auditoria` `list{accion, fecha}`: solo `action` (si no cumple `^[A-Za-z]{1,40}$`, se pone `desconocida`) y `date`;
  - `descartados` `{historial:int, auditoria:int}`;
  - `secuenciaSiguiente` = `max(id) + 1`.

  Los instantes se normalizan a `Y-m-d\TH:i:s\Z` en UTC. **El plan no lleva** `actor`, `history[].text`, `audit.detail` ni `audit.actor`, ni ningún `tenant`: el tenant lo fija quien escriba, nunca el archivo.
- `src/Importador/MapeadorSoporteV1.php`: `mapear(array $estado, CarbonImmutable $ahora): PlanDeImportacion`. Recibe un estado ya validado. No escribe en la base.
- `src/Importador/Cuadratura.php`: `verificar(array $estado, PlanDeImportacion $plan): void`. Lanza `CuadraturaFallida` (el mensaje lleva solo el contrato de origen y el período) en estos casos:
  - por (contrato, mes), Σ minutos facturables no anulados antes ≠ después;
  - por (contrato, mes), Σ `originalMinutes` de los anulados facturables antes ≠ Σ minutos de los anulados después;
  - cambia el número de tickets;
  - mensajes + notas ≠ Σ `messages`;
  - registros ≠ Σ `timeEntries`.
- `src/Importador/CuadraturaFallida.php`.

Test `tests/Generador/Modulos/Soporte/MapeadorSoporteV1Test.php`:

```php
<?php

declare(strict_types=1);

use Carbon\CarbonImmutable;
use Hefesto\Modulos\Soporte\Enums\EstadoTicket;
use Hefesto\Modulos\Soporte\Enums\Prioridad;
use Hefesto\Modulos\Soporte\Importador\Cuadratura;
use Hefesto\Modulos\Soporte\Importador\CuadraturaFallida;
use Hefesto\Modulos\Soporte\Importador\MapeadorSoporteV1;
use Hefesto\Modulos\Soporte\Importador\PlanDeImportacion;
use Hefesto\Modulos\Soporte\Importador\ValidadorEstadoV1;
use Illuminate\Support\Arr;
use Tests\Generador\Modulos\Soporte\Arranque;

beforeEach(function (): void {
    Arranque::registrarAutoload();
    $this->estado = (new ValidadorEstadoV1)->validar(Arranque::respaldoMvp());
});

function soportePlan(array $estado): PlanDeImportacion
{
    return (new MapeadorSoporteV1)->mapear($estado, CarbonImmutable::parse('2026-11-20T15:00:00Z'));
}

it('numera los tickets como TK-n y deja lista la secuencia', function (): void {
    $plan = soportePlan($this->estado);

    expect(array_column($plan->tickets, 'numero'))->toBe(['TK-2001', 'TK-2002', 'TK-2003'])
        ->and(array_values(array_unique(array_column($plan->tickets, 'canal'))))->toBe(['importado'])
        ->and($plan->secuenciaSiguiente)->toBe(2004);
});

it('traduce estados y prioridades del MVP por nombre', function (): void {
    $t = array_column(soportePlan($this->estado)->tickets, null, 'numero');

    expect([$t['TK-2001']['estado'], $t['TK-2001']['prioridad']])->toBe(['cerrado', 'normal'])
        ->and([$t['TK-2002']['estado'], $t['TK-2002']['prioridad']])->toBe(['en_curso', 'alta'])
        ->and([$t['TK-2003']['estado'], $t['TK-2003']['prioridad']])->toBe(['nuevo', 'baja'])
        ->and(EstadoTicket::desdeMvp('Esperando cliente'))->toBe(EstadoTicket::EsperandoCliente)
        ->and(Prioridad::desdeMvp('Urgente'))->toBe(Prioridad::Urgente);
});

it('conserva el SLA continuo del MVP en objetivos y consumo', function (): void {
    $plan = soportePlan($this->estado);
    $t = array_column($plan->tickets, null, 'numero');
    $sla = fn (array $x): array => [
        $x['sla_respuesta_objetivo_min'], $x['sla_resolucion_objetivo_min'],
        $x['sla_respuesta_consumido_min'], $x['sla_resolucion_consumido_min'],
        $x['sla_respuesta_incumplido'], $x['sla_resolucion_incumplido'],
    ];

    expect($sla($t['TK-2001']))->toBe([480, 2880, 60, 1440, false, false])
        ->and($sla($t['TK-2002']))->toBe([240, 1440, 14580, 14580, true, true])
        ->and($sla($t['TK-2003']))->toBe([1440, 7200, 3060, 3060, true, false])
        ->and($plan->politicas)->toBe([
            ['prioridad' => 'baja', 'respuesta_min' => 1440, 'resolucion_min' => 7200, 'calendario' => 'continuo'],
            ['prioridad' => 'normal', 'respuesta_min' => 480, 'resolucion_min' => 2880, 'calendario' => 'continuo'],
            ['prioridad' => 'alta', 'respuesta_min' => 240, 'resolucion_min' => 1440, 'calendario' => 'continuo'],
            ['prioridad' => 'urgente', 'respuesta_min' => 60, 'resolucion_min' => 480, 'calendario' => 'continuo'],
        ]);
});

it('separa las notas internas de los mensajes por construcción', function (): void {
    $plan = soportePlan($this->estado);

    expect($plan->mensajes)->toHaveCount(2)
        ->and($plan->notasInternas)->toHaveCount(1)
        ->and($plan->notasInternas[0]['cuerpo'])->toContain('CANARIO-NOTA-7f3a')
        ->and((string) json_encode($plan->mensajes))->not->toContain('CANARIO-NOTA-7f3a')
        ->and(array_column($plan->mensajes, 'autor_tipo'))->toBe(['solicitante', 'agente'])
        ->and($plan->mensajes[1]['referencia'])->toBe('Llamada 1')
        ->and(array_key_exists('actor', $plan->mensajes[0]))->toBeFalse();
});

it('recupera los minutos que el MVP borró al anular', function (): void {
    $registros = array_column(soportePlan($this->estado)->registrosTiempo, null, 'origen');
    $e2 = $registros['e2'];

    expect([$e2['minutos'], $e2['facturable'], $e2['anulado'], $e2['motivo_anulacion'], $e2['periodo']])
        ->toBe([45, true, true, 'Registro duplicado', '2026-10'])
        ->and($registros['e3']['periodo'])->toBeNull()
        ->and($registros['e4']['periodo'])->toBe('2026-11');
});

it('crea un período por contrato y mes con tiempo facturable', function (): void {
    expect(soportePlan($this->estado)->periodos)->toBe([
        ['contrato_origen' => 'k1', 'periodo' => '2026-10', 'estado' => 'cerrado', 'minutos_incluidos' => 300],
        ['contrato_origen' => 'k1', 'periodo' => '2026-11', 'estado' => 'abierto', 'minutos_incluidos' => 300],
    ]);
});

it('deja a los agentes sin cuenta y los contratos sin arrastre', function (): void {
    $plan = soportePlan($this->estado);

    expect(array_map(fn (array $a): mixed => $a['user_id'], $plan->agentes))->toBe([null, null])
        ->and(array_column($plan->agentes, 'nombre_visible'))->toBe(['Agente Ficticio A', 'Agente Ficticio B'])
        ->and([$plan->contratos[0]['arrastre'], $plan->contratos[0]['cuota_mensual_clp'], $plan->contratos[0]['tarifa_hora_extra_clp']])
        ->toBe([false, 90000, 25000]);
});

it('descarta la PII de la bitácora y del historial del MVP', function (): void {
    $plan = soportePlan($this->estado);

    expect((string) json_encode($plan))->not->toContain('operador@demo.invalid')
        ->not->toContain('DETALLE-SECRETO')
        ->not->toContain('HISTORIA-SECRETA')
        ->not->toContain('"actor"')
        ->and($plan->auditoria)->toBe([['accion' => 'status', 'fecha' => '2026-10-07T12:00:00Z']])
        ->and($plan->descartados)->toBe(['historial' => 1, 'auditoria' => 1]);
});

it('no trae tenant: lo fija quien importa, nunca el archivo', function (): void {
    expect((string) json_encode(soportePlan($this->estado)))->not->toContain('tenant');
});

it('cuadra los minutos por contrato y mes', function (): void {
    $plan = soportePlan($this->estado);

    expect(fn () => (new Cuadratura)->verificar($this->estado, $plan))->not->toThrow(Throwable::class);
});

it('rechaza un plan que no cuadra con el origen', function (string $ruta, mixed $valor): void {
    $plan = soportePlan($this->estado);
    $alterado = $this->estado;
    Arr::set($alterado, $ruta, $valor);

    (new Cuadratura)->verificar($alterado, $plan);
})->throws(CuadraturaFallida::class)->with([
    'minutos facturables distintos' => ['tickets.0.timeEntries.0.minutes', 95],
    'minutos originales de un anulado distintos' => ['tickets.0.timeEntries.1.originalMinutes', 50],
    'un registro que deja de ser facturable' => ['tickets.1.timeEntries.0.billable', false],
]);

it('las excepciones del mapeador, los enums y la cuadratura no repiten textos libres', function (): void {
    $alterado = $this->estado;
    Arr::set($alterado, 'tickets.0.timeEntries.0.minutes', 95);
    $plan = soportePlan($this->estado);
    $mensajes = [];
    foreach ([
        fn () => Prioridad::desdeMvp('CANARIO-DESC-9c1e'),
        fn () => EstadoTicket::desdeMvp('CANARIO-MSG-52bd'),
        fn () => (new Cuadratura)->verificar($alterado, $plan),
    ] as $accion) {
        try {
            $accion();
            $mensajes[] = '';
        } catch (Throwable $capturado) {
            $mensajes[] = $capturado->getMessage();
        }
    }

    foreach ($mensajes as $mensaje) {
        expect($mensaje)->not->toBe('')
            ->and($mensaje)->not->toContain('CANARIO-');
    }
});

it('pone los datos de contacto en la persona de contacto cuando la hay', function (): void {
    $clientes = soportePlan($this->estado)->clientes;

    expect($clientes[0]['contacto'])->toBe(['nombre' => 'Contacto Ficticio Uno', 'correo' => 'contacto.uno@demo.invalid', 'telefono' => '+56 2 0000 0001'])
        ->and([$clientes[0]['correo'], $clientes[0]['telefono']])->toBe([null, null])
        ->and($clientes[1]['contacto'])->toBeNull()
        ->and([$clientes[1]['correo'], $clientes[1]['telefono']])->toBe(['mesa.dos@demo.invalid', null]);
});
```

**Rojo esperado:** `Class "Hefesto\Modulos\Soporte\Importador\MapeadorSoporteV1" not found`.

**Verificación local** (sin base ni servicios; PHPStan, Pint y la suite completa los corre el CI del PR):
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 6 --rojo 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/MapeadorSoporteV1Test.php'`
- Sin `--rojo` → `Tests:    15 passed`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 6 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && ./vendor/bin/pest tests/Generador/Modulos/Soporte/DominioSinFrenteTest.php'` → `Tests:    8 passed`.
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte 6 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && find presets/modulos/soporte tests/Generador/Modulos/Soporte -name "*.php" -print0 | xargs -0 -n1 php -l'` → sale 0.

**Commit:** `feat(soporte): mapeador del MVP a un plan de importación con cuadratura`.

## Cierre (tarea final) — sin carga en el Xeon

1. El constructor termina con `git status --short` limpio salvo `.superpowers/`, un commit por tarea (`git log --oneline origin/develop..HEAD`), **sin `git push` y sin suites**: no corre PHPStan, Pint, la suite completa, `red-team-fuzzer` ni `universal-pattern-detector`.
2. Local, solo lectura: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte final 'cd /home/cesar/ai-worktrees/hefesto-scaffold-modulo-soporte && test -z "$(git diff --stat origin/develop -- app config database routes resources composer.json composer.lock package.json phpstan.neon phpunit.xml)"'` → sale 0 (nada fuera del alcance).
3. Luego el coordinador hace push, abre el PR a `develop` y registra: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh modulo-soporte final 'gh pr checks <N> --watch --fail-fast -R buguenocesar92/hefesto-scaffold'`, con todos los checks `pass`/`skipping` y `headRefOid` = HEAD local.
4. Lo que verifica el CI del PR (`ci.yml`): Pint (`pint --test`), PHPStan nivel 8 completo sin baseline ni `@phpstan-ignore`, `composer audit`, migraciones sobre MariaDB, la suite Pest completa (incluye `tests/Generador/Modulos/Soporte`: `Tests:    154 passed` = 26 + 16 + 21 + 19 + 4 + 53 + 15, con `MigracionesDelModuloTest` incluido; y los candados `RegistroTest`, `ContratosDePresetsTest` y `NingunCandadoUsaToContainConMensajeTest`, que confirman que `presets/modulos/` no se toma como preset y que ningún `not->toContain` lleva mensaje), Trivy y gitleaks.

Además:
- Una entrada en `CHANGELOG.md`, en el formato de las existentes: «Módulo soporte, ola 1: calendario hábil, reloj de SLA, bolsa de horas, migraciones de catálogo e importador puro del MVP; sin pantallas ni escritura en base».
- Completar el `README.md` del módulo con lo que falta para la ola 2 (la lista de Fuera de alcance), con las decisiones PROVISIONALES (`Calendario::porOmision`, `max(0)` de la bolsa) y con la nota de la carrera residual del lector de respaldos.

**Commit:** `docs(soporte): cierre de la ola 1 del módulo`.

## Regla de seguridad del constructor (1-dic noche, obligatoria; incidente de lectura de claves ajenas)

- **Prohibido** ejecutar `docker`, `docker compose`, `podman` o `nerdctl` directamente, e inspeccionar contenedores, procesos o servicios ajenos (`docker inspect`, `docker exec`, `docker ps`, `ps e`, `/proc/*/environ`, `systemctl show`).
- **Prohibido** leer el entorno, las variables o las credenciales de otros procesos, contenedores, usuarios o repos: `.env*`, `printenv` de terceros, cualquier variable `*_PASSWORD`, `*_TOKEN`, `*_KEY`, `*_SECRET`.
- **Prohibido** editar a mano `verificacion.txt` o cualquier archivo bajo `.superpowers/` o `~/.local/state/`. Ese registro solo lo escribe `verificar.sh`.
- **Motor de pruebas fijo:** solo los comandos de verificación literales de este plan, sin cambiar argumentos ni variables. No se definen `TEST_AISLADO_DB`, `TEST_AISLADO_IMAGEN` ni otra variable que elija contenedor, imagen o base. Si el script del plan usa docker por dentro, se llama tal cual; el constructor no replica ni depura esos pasos a mano.
- Si un comando del plan falla por algo que exigiría romper una de estas reglas (stack caído, contenedor que no existe, credencial que falta), **no se improvisa**: se escribe `.superpowers/minimax/modulo-soporte/bloqueo.md` (única excepción a no escribir bajo `.superpowers/`) con el error literal y se para.

## Fuera de alcance

- **Pantallas de cualquier tipo**: el panel Filament de agentes tras VPN, el portal y la consola Inertia + React, Blade, rutas y controladores. Pasan antes por César. El preset `inertia-react` hoy solo monta `/consola` (revisión §1).
- **Dependencias de piezas comunes que no existen en el código** (grep vacío en el worktree):
  - `comun`: `PerteneceATenant`, `TenantScope`, `Dinero`, `com_transiciones`, `com_solicitudes`, `com_outbox`, y `Secuencia`/`com_secuencias` (PCS-2).
  - `clientes`: `cli_clientes`, `cli_contactos`, `FuenteDeDatosDelCliente` (PC `:430`), el veto `puedeSuprimir` y `Contacto` como titular.
  - `documentos`: `doc_archivos` con `titular_tipo/titular_id`, `ArchivoEmitido::delTitular()` (PC `:461-462`) e `Impresor::pdf`.
  - `importador` (PC §7, sin plan): `imp_origenes`, `FilaSupabase`, `FilaD1Sites`.
  - El orden de construcción sigue siendo comun → clientes → importador.
- **Tablas que esperan a `clientes`** (y modelos Eloquent con `CifradoCast`): `sop_contratos`, `sop_periodos_bolsa`, `sop_tickets`, `sop_mensajes`, `sop_notas_internas`, `sop_adjuntos`, `sop_registros_tiempo`, `sop_sla_tramos`, `sop_politicas_sla`, `sop_accesos_portal`.
  - `sop_agentes` espera además la decisión sobre cifrar el nombre del trabajador (revisión §6.2-1).
  - `sop_articulos` espera a `DetectorDeSecretos` (revisión §6.2-6).
- **Máquina `ticket.machine.json`, Actions y Policies.** La raíz no autoloadea `hefesto/php` (`phpstan.neon:92-97`). Entran con el `scanDirectories` que agrega el plan `nucleo-comun`.
- **Piezas puras para la ola 2**: `DetectorDeSecretos`, `Actor` y `AlcanceDelSolicitante`.
- **Escritura del importador en la base**:
  - el comando `soporte:importar --tenant` (el tenant lo elige el operador);
  - la idempotencia;
  - el destino de `history[]` (PC Anexo D P-7 prohíbe `com_transiciones`);
  - qué pasa con la fila de origen y con `sessions` tras migrar.
- **Decisiones pendientes de César**:
  - D-3: objetivos por prioridad en horas hábiles. `Calendario::porOmision` es PROVISIONAL (solo una propuesta) y no bloquea la ola.
  - D-4, D-7, D-8, D-9, D-10, D-11, D-12, D-14, D-18, D-19 y D-20.
  - El `max(0)` de «disponible» frente a la fórmula de la spec §4.7: PROVISIONAL, no bloquea la ola.
- **Textos libres del respaldo.** La ola 2 decide, antes de escribir en la base, el tratamiento de secretos en descripciones, mensajes, notas internas y artículos con `DetectorDeSecretos` (importar íntegro, revisar o redactar). Esta ola solo garantiza que ningún texto libre aparece en excepciones (tests con canarios) y que el plan de importación no escribe nada.
- **Escrituras de `sop_feriados` y del lector.** La ola 2 debe resolver el calendario dentro del tenant autenticado (la FK compuesta solo es la última defensa) y el comando de importación recibe el directorio permitido del operador, nunca de una petición.
- **Datos y pruebas que esta ola no cubre**:
  - El archivo de feriados reales (R-3, lo revisa una persona contra la fuente oficial).
  - Las pruebas en Postgres (la regla de seguridad impide cambiar `TEST_AISLADO_MOTOR`; las cubre el CI) y el índice único parcial de `es_omision`.
- **Integraciones y cumplimiento posteriores**: avisos U1, cuenta U7 (PCS-3), U2, Derechos, outbox hacia R1/R2, adjuntos (PCS-5), la entrada del RAT y la conservación (`soporte:conservacion`).
- Cambiar dependencias, `.env*`, `.githooks`, el CI, `phpstan.neon` o cualquier archivo fuera de los que lista este plan.
- **Pendiente anotado, no se agrega al Xeon:** `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` no corren en el CI del repo (`ci.yml` tiene Trivy y gitleaks). Quien fusiona decide si hace falta correrlos en otro lugar o agregarlos al CI en otro plan.

## Crítica Copilot ronda 1

1. **Aislamiento por tenant (aceptada).** `sop_calendarios` con `unique(['tenant_id','id'])` y FK compuesta de `sop_feriados` hacia él; test que rechaza el feriado del tenant B sobre el calendario del tenant A. Tarea 4 pasa de 17 a 19 tests.
2. **Lector del respaldo (aceptada).** Constructor con directorio permitido; ruta canónica dentro del directorio; un solo `fopen`, `fstat` sobre el descriptor y lectura de a lo más `maxBytes+1`. Tests de ruta fuera, `../`, padre enlazado, enlace dentro, sobredimensionado y límite exacto. El lector pasa de 6 a 12 tests. Carrera residual documentada.
3. **`migrate:fresh` (aceptada).** `Arranque::migrarModulo()` exige `^sistema(_def_[a-z0-9_]{1,32})?_test$` (`sistema_test` del CI de GitHub o la base de test-aislado) y lanza `RuntimeException` antes de migrar; docblock corregido; test de la guarda.
4. **Validador (aceptada).** Tipo y presencia de cada campo que lee el mapeador, instantes ISO 8601 estrictos, días con `checkdate`, ids de ticket `^[1-9]\d{0,8}$`. 16 casos nuevos en el dataset (ausentes, mal tipados, fecha relativa, ids `01` y `1000000000`). El validador pasa de 21 a 41 tests.
5. **Dominio sin frente (aceptada).** `DominioSinFrenteTest` analiza con `PhpToken::tokenize` (nombres cualificados, `use`, llamadas y `Log::`) y demuestra con 5 ejemplos negativos y 1 limpio que el detector funciona. Pasa de 2 a 8 tests.
6. **Decisiones pendientes y reproducibilidad (aceptada).** `Calendario::porOmision` (D-3) y el `max(0)` de la bolsa quedan marcados PROVISIONALES en el plan, los docblocks y el README, sin bloquear la ola. La ruta de PHPStan ya no es absoluta: el worktree tiene `vendor/` propio de `develop` y se usa `./vendor/bin/phpstan`.
7. **Secretos en textos libres (aceptada como alcance).** La decisión de tratamiento pasa a la ola 2 (Fuera de alcance). En esta ola, canarios en descripción, cuerpo de mensaje y nota interna del fixture, y tests de que ninguna excepción del validador, los enums, la cuadratura ni el lector los repite (+4 en el validador y +1 en el mapeador).

Total del cierre recalculado: 26 + 16 + 21 + 19 + 53 + 15 = **150** (antes 115). Con el test estático de migraciones de la regla del Xeon (2-dic): **154** en el CI.

PLAN_LISTO
