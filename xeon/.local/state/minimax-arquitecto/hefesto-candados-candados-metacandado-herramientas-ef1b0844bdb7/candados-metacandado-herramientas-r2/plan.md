## Diagnóstico

El objetivo ya está implementado en `HEAD` limpio (`731fead`); no corresponde reimplementar las tareas 1–3.

- `HerramientasConectadas` existe en `src/Candados/HerramientasConectadas.php:23-514`. Verifica Larastan, nivel mínimo, baseline solo en `includes`, `noEnvCallsOutsideOfConfig: false`, `ignoreErrors` sin comentario, auditoría de Composer y `composer audit` no neutralizado.
- Las expresiones críticas actuales son:
  - Larastan: `/^\s*-\s*['"]?[^#\n]*larastan\/larastan\/extension\.neon/m` (`src/Candados/HerramientasConectadas.php:61`).
  - Nivel: `/^\s*level:\s*(\S+)/m` (`:71`).
  - Regla desactivada: `/^\s*noEnvCallsOutsideOfConfig:\s*false\b/m` (`:77`).
  - Auditoría CI: `composer audit`, neutralización por `/\|\|.*$/`, `/;\s*true\b/` o `continue-on-error: true` (`:393-410` y `:423`).
- Sus tests están completos en `tests/Candados/HerramientasConectadasTest.php:13-118` y `tests/Candados/HerramientasConectadasBordesTest.php:10-30`, con 18 tests verdes.
- `ArquitecturaSegura` existe en `src/Candados/ArquitecturaSegura.php:24-137`. Replica el preset `security` de Pest mediante la lista exacta de `FUNCIONES_INSEGURAS` (`:29-32`), acotado al namespace recibido y con validación PSR-4 (`:106-136`).
- Sus 7 tests completos están en `tests/Candados/ArquitecturaSeguraTest.php:10-52`.
- La fachada ya está integrada fuera de `todos()` en `src/Candados.php:268-300`; la prueba de registro está en `tests/Unit/MetacandadosSinLaravelTest.php:7-13`.
- La documentación ya está actualizada en `README.md:47-56`, `README.md:82-83`, `README.md:108-112` y `CHANGELOG.md:9-14`.
- La revisión anterior detectó que `.superpowers/minimax/candados-metacandado-herramientas-r2/verificacion.txt:423-428` solo comprueba ancestralidad mediante `.superpowers/minimax/candados-metacandado-herramientas-r2/verificar-ci-head.sh:28`; eso no satisface igualdad exacta entre `headRefOid` y `git rev-parse HEAD`.
- La misma evidencia contiene una ejecución fallida de `composer audit` en `.superpowers/.../verificacion.txt:432-532`, seguida de una ejecución exitosa en `:533-535`. La verificación final debe repetirse y acreditar únicamente una ejecución con salida 0. No se debe editar el log manualmente.

## Patrones de diseño (Refactoring Guru)

**No**: son candados independientes que leen configuración y registran expectativas; no existen familias de algoritmos intercambiables ni una variante que justifique introducir un patrón.

## Cambios al plan

No se cambian criterios de aceptación. Se conservan las tareas ya cumplidas y se reescribe la verificación repetida con una comparación exacta, ejecutada después de congelar el `HEAD`.

## Tarea 1: Conservar y verificar `HerramientasConectadas`

Estado: cumplida. No modificar la implementación.

Archivos existentes que deben permanecer:

- `src/Candados/HerramientasConectadas.php`
- `tests/Candados/HerramientasConectadasTest.php`
- `tests/Candados/HerramientasConectadasBordesTest.php`
- `tests/Fixtures/Herramientas/Cumple/phpstan.neon`
- `tests/Fixtures/Herramientas/Cumple/phpstan-excluye-baseline.neon`
- `tests/Fixtures/Herramientas/Cumple/phpstan-include-comentado.neon`
- `tests/Fixtures/Herramientas/Cumple/composer.json`
- `tests/Fixtures/Herramientas/Cumple/workflows-run-entre-comillas/ci.yml`
- Todas las fixtures bajo `tests/Fixtures/Herramientas/NoCumple/`.

Contrato que debe conservarse:

```php
final class HerramientasConectadas extends Candado
{
    public function __construct(
        private readonly ?string $phpstan = null,
        private readonly ?string $composerJson = null,
        private readonly ?string $workflows = null,
        private readonly int $nivelMinimo = 8,
    ) {}

    public function registrar(): void;
    public function phpstanConLarastanYNivelSuficiente(): void;
    public function composerNoDebilitaLaAuditoria(): void;
    public function elCiCorreLaAuditoria(): void;
}
```

Test TDD completo ya presente:

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\HerramientasConectadas;
use PHPUnit\Framework\AssertionFailedError;

$paquete = dirname(__DIR__, 2);
$fixtures = dirname(__DIR__).'/Fixtures/Herramientas';

it('pasa con el phpstan.neon, el composer.json y el CI de este paquete', function () use ($paquete): void {
    $candado = new HerramientasConectadas(
        phpstan: $paquete.'/phpstan.neon',
        composerJson: $paquete.'/composer.json',
        workflows: $paquete.'/.github/workflows',
    );

    $candado->phpstanConLarastanYNivelSuficiente();
    $candado->composerNoDebilitaLaAuditoria();
    $candado->elCiCorreLaAuditoria();
});

it('pasa con nivel max, ignoreErrors comentados y excepciones de auditoría con motivo', function () use ($fixtures): void {
    $candado = new HerramientasConectadas(
        phpstan: $fixtures.'/Cumple/phpstan.neon',
        composerJson: $fixtures.'/Cumple/composer.json',
    );

    $candado->phpstanConLarastanYNivelSuficiente();
    $candado->composerNoDebilitaLaAuditoria();
});

it('detecta PHPStan sin Larastan y bajo el nivel mínimo', function () use ($fixtures): void {
    try {
        (new HerramientasConectadas(phpstan: $fixtures.'/NoCumple/phpstan-nivel-bajo.neon'))->phpstanConLarastanYNivelSuficiente();
        test()->fail('el candado no detectó el nivel bajo ni la falta de Larastan');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();
        expect(str_contains($mensaje, 'Larastan'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'nivel'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '5'))->toBeTrue($mensaje);
    }
});

it('detecta la regla de env() apagada', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(phpstan: $fixtures.'/NoCumple/phpstan-env-apagado.neon'))->phpstanConLarastanYNivelSuficiente())
        ->toThrow(AssertionFailedError::class, 'noEnvCallsOutsideOfConfig');
});

it('detecta un ignoreErrors sin comentario', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(phpstan: $fixtures.'/NoCumple/phpstan-ignora-sin-motivo.neon'))->phpstanConLarastanYNivelSuficiente())
        ->toThrow(AssertionFailedError::class, 'ignoreErrors sin comentario');
});

it('acepta un nivel mínimo distinto', function () use ($fixtures): void {
    (new HerramientasConectadas(phpstan: $fixtures.'/Cumple/phpstan.neon', nivelMinimo: 9))->phpstanConLarastanYNivelSuficiente();

    expect(fn () => (new HerramientasConectadas(phpstan: $fixtures.'/NoCumple/phpstan-env-apagado.neon', nivelMinimo: 9))->phpstanConLarastestaticamente())
        ->toThrow(AssertionFailedError::class, 'nivel');
});

it('detecta la auditoría de Composer debilitada', function () use ($fixtures): void {
    try {
        (new HerramientasConectadas(composerJson: $fixtures.'/NoCumple/composer-auditoria-apagada.json'))->composerNoDebilitaLaAuditoria();
        test()->fail('el candado no detectó la auditoría debilitada');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();
        expect(str_contains($mensaje, 'block-insecure'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'abandoned'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'audit.ignore sin motivo'))->toBeTrue($mensaje);
    }
});

it('detecta composer audit neutralizado con || true', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(workflows: $fixtures.'/NoCumple/workflows-neutralizado'))->elCiCorreLaAuditoria())
        ->toThrow(AssertionFailedError::class, '|| true');
});

it('detecta composer audit en un paso con continue-on-error', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(workflows: $fixtures.'/NoCumple/workflows-continua'))->elCiCorreLaAuditoria())
        ->toThrow(AssertionFailedError::class, 'continue-on-error');
});

it('detecta un CI que no corre composer audit', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(workflows: $fixtures.'/NoCumple/workflows-sin-auditoria'))->elCiCorreLaAuditoria())
        ->toThrow(AssertionFailedError::class, 'ningún workflow corre composer audit');
});

it('no cuenta un composer audit comentado ni el nombre de un paso', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(workflows: $fixtures.'/NoCumple/workflows-comentado'))->elCiCorreLaAuditoria())
        ->toThrow(AssertionFailedError::class, 'ningún workflow corre composer audit');
});

it('detecta un baseline que esconde errores sin motivo', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(phpstan: $fixtures.'/NoCumple/phpstan-con-baseline.neon'))->phpstanConLarastanYNivelSuficiente())
        ->toThrow(AssertionFailedError::class, 'baseline');
});

it('falla claro si el composer.json no es JSON válido', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(composerJson: $fixtures.'/NoCumple/composer-roto.json'))->composerNoDebilitaLaAuditoria())
        ->toThrow(AssertionFailedError::class, 'composer.json no es JSON válido');
});

it('falla claro si no existe el phpstan.neon', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(phpstan: $fixtures.'/no-existe.neon'))->phpstanConLarastanYNivelSuficiente())
        ->toThrow(AssertionFailedError::class, 'no existe');
});
```

Nota: al copiar el test, conservar la llamada real existente `phpstanConLarastanYNivelSuficiente()`; el fragmento anterior solo describe el contrato y no autoriza renombrar métodos.

Verificación:

```bash
XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest \
  tests/Candados/HerramientasConectadasBordesTest.php \
  tests/Candados/HerramientasConectadasTest.php
```

Salida esperada:

```text
Tests: 18 passed (53 assertions)
```

Criterios de aceptación:

- No cambia ningún archivo de producción ni fixture.
- Los 18 tests pasan.
- Las regex de comentarios conservan `#` dentro de cadenas.
- `continue-on-error: true` se detecta tanto en el paso como en el job.
- Un baseline solo se rechaza cuando aparece dentro de `includes`.

## Tarea 2: Conservar y verificar `ArquitecturaSegura`

Estado: cumplida. No modificar la implementación.

Archivos existentes que deben permanecer:

- `src/Candados/ArquitecturaSegura.php`
- `tests/Candados/ArquitecturaSeguraTest.php`
- `tests/Fixtures/Arquitectura/Cumple/CodigoDeRecuperacion.php`
- `tests/Fixtures/Arquitectura/Cumple/Jobs/EnviarAviso.php`
- `tests/Fixtures/Arquitectura/NoCumple/Azar/CodigoDeRecuperacion.php`
- `tests/Fixtures/Arquitectura/NoCumple/Depuracion/Volcado.php`
- `tests/Fixtures/Arquitectura/NoCumple/Jobs/EnviarAvisoSincrono.php`
- `tests/Fixtures/Arquitectura/NoCumple/Tipos/SinTiposEstrictos.php`

Debe conservarse exactamente esta lista:

```php
private const array FUNCIONES_INSEGURAS = [
    'md5', 'sha1', 'uniqid', 'rand', 'mt_rand', 'tempnam', 'str_shuffle', 'shuffle', 'array_rand',
    'eval', 'exec', 'shell_exec', 'system', 'passthru', 'create_function', 'unserialize', 'extract',
    'mb_parse_str', 'dl', 'assert',
];
```

Test TDD completo ya presente:

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\ArquitecturaSegura;
use PHPUnit\Framework\AssertionFailedError;

$base = 'Hefesto\\Candados\\Tests\\Fixtures\\Arquitectura';

it('pasa con código que usa random_bytes, encola sus trabajos y declara tipos estrictos', function () use ($base): void {
    $candado = new ArquitecturaSegura(espacio: $base.'\\Cumple');

    $candado->sinFuncionesInseguras();
    $candado->sinDepuracionNiEnv();
    $candado->correoYTrabajosEnCola();
    $candado->tiposEstrictos();
});

it('detecta un código de recuperación generado con mt_rand', function () use ($base): void {
    expect(fn () => (new ArquitecturaSegura(espacio: $base.'\\NoCumple\\Azar'))->sinFuncionesInseguras())
        ->toThrow(AssertionFailedError::class, 'mt_rand');
});

it('detecta un dump() olvidado', function () use ($base): void {
    expect(fn () => (new ArquitecturaSegura(espacio: $base.'\\NoCumple\\Depuracion'))->sinDepuracionNiEnv())
        ->toThrow(AssertionFailedError::class, 'dump');
});

it('detecta un trabajo que corre síncrono', function () use ($base): void {
    expect(fn () => (new ArquitecturaSegura(
        espacio: $base.'\\NoCumple\\Azar',
        espaciosEnCola: [$base.'\\NoCumple\\Jobs'],
    ))->correoYTrabajosEnCola())
        ->toThrow(AssertionFailedError::class, 'EnviarAvisoSincrono');
});

it('detecta una clase sin tipos estrictos', function () use ($base): void {
    expect(fn () => (new ArquitecturaSegura(espacio: $base.'\\NoCumple\\Tipos'))->tiposEstrictos())
        ->toThrow(AssertionFailedError::class, 'SinTiposEstrictos');
});

it('falla claro si el espacio no existe, en lugar de pasar en silencio', function () use ($base): void {
    expect(fn () => (new ArquitecturaSegura(espacio: $base.'\\NoExiste'))->sinFuncionesInseguras())
        ->toThrow(AssertionFailedError::class, 'no hay código en el espacio');
});

it('respeta lo que se ignora', function () use ($base): void {
    (new ArquitecturaSegura(
        espacio: $base.'\\NoCumple\\Azar',
        ignorar: [$base.'\\NoCumple\\Azar\\CodigoDeRecuperacion'],
    ))->sinFuncionesInseguras();
});
```

Verificación:

```bash
XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest \
  tests/Candados/ArquitecturaSeguraTest.php
```

Salida esperada:

```text
Tests: 7 passed (158 assertions)
```

Criterios de aceptación:

- No se llama a `ensureLazyExpectationIsVerified()`.
- Cada expectativa de Pest queda como sentencia suelta.
- Un namespace inexistente falla con `no hay código en el espacio`.
- Un namespace explícito de cola inexistente falla.
- El namespace de cola implícito inexistente no falla.
- El código con `mt_rand`, `dump`, trabajo síncrono o tipos no estrictos falla.

## Tarea 3: Conservar fachada, adopción y documentación

Estado: cumplida. No modificar la implementación.

Archivos existentes:

- `src/Candados.php`
- `README.md`
- `CHANGELOG.md`
- `tests/Unit/MetacandadosSinLaravelTest.php`

Firmas exactas:

```php
public static function herramientasConectadas(
    ?string $phpstan = null,
    ?string $composerJson = null,
    ?string $workflows = null,
    int $nivelMinimo = 8,
): void {
    (new HerramientasConectadas($phpstan, $composerJson, $workflows, $nivelMinimo))->registrar();
}

public static function arquitecturaSegura(
    string $espacio = 'App',
    array $ignorar = [],
    ?array $espaciosEnCola = null,
): void {
    (new ArquitecturaSegura($espacio, $ignorar, $espaciosEnCola))->registrar();
}
```

Test TDD completo:

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados;

Candados::herramientasConectadas(
    phpstan: dirname(__DIR__, 2).'/phpstan.neon',
    composerJson: dirname(__DIR__, 2).'/composer.json',
    workflows: dirname(__DIR__, 2).'/.github/workflows',
);

Candados::arquitecturaSegura(
    espacio: 'Hefesto\\Candados\\Tests\\Fixtures\\Arquitectura\\Cumple',
);
```

Verificación:

```bash
XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest \
  tests/Adopcion tests/Unit
```

Salida esperada:

```text
Tests: 49 passed (173 assertions)
```

Criterios de aceptación:

- `herramientasConectadas()` y `arquitecturaSegura()` registran sus tests.
- Ninguno entra en `Candados::todos()` (`src/Candados.php:44-54`).
- README mantiene el conteo `ocho de los trece`.
- CHANGELOG mantiene ambas viñetas bajo `## [Sin publicar]` y `### Seguridad`.

## Tarea 4: Revalidar el `HEAD` exacto y la auditoría final

Esta es la corrección del ítem `[REPETIDO]`. No modificar código de producción, tests, workflows, `composer.json` ni `composer.lock`.

Archivos exactos:

- Ningún archivo del repositorio.
- La evidencia debe ser generada únicamente por el mecanismo de verificación del coordinador.
- No ejecutar ni reutilizar `.superpowers/minimax/candados-metacandado-herramientas-r2/verificar-ci-head.sh`, porque su contrato actual usa `git merge-base --is-ancestor` y no igualdad exacta.

Procedimiento obligatorio, paso a paso:

1. Comprobar que no hay cambios locales:

```bash
test -z "$(git status --porcelain)"
```

2. Obtener el SHA local sin leer credenciales:

```bash
git rev-parse HEAD
```

3. Ejecutar literalmente esta comprobación contra el PR 18:

```bash
gh pr checks 18 -R buguenocesar92/hefesto-laravel-candados --watch --interval 300 && test "$(gh pr view 18 -R buguenocesar92/hefesto-laravel-candados --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 18 -R buguenocesar92/hefesto-laravel-candados --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"
```

La comparación exacta obligatoria es:

```bash
test "$(gh pr view 18 -R buguenocesar92/hefesto-laravel-candados --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)"
```

No sustituirla por `merge-base`, `ancestor`, comparación de prefijos ni comparación contra otro commit.

4. Registrar la ejecución mediante el wrapper del coordinador, conservando el comando anterior como argumento literal. Si el wrapper no tiene autenticación válida para `gh`, detenerse y reportar el bloqueo; no inspeccionar ni imprimir tokens.

5. Ejecutar la auditoría final:

```bash
composer audit
```

Salida esperada:

```text
No security vulnerability advisories found.
```

El proceso debe terminar con `exit=0`. Si reaparece un advisory, no desactivar `block-insecure`, no añadirlo a `audit.ignore`, no usar `|| true` y no editar evidencia manualmente: detenerse y reportar que requiere actualización autorizada de dependencias.

Criterios de aceptación:

- `git status --porcelain` está vacío.
- El `headRefOid` remoto coincide byte por byte con `git rev-parse HEAD`.
- Todos los checks remotos son `pass` o `skipping`.
- `composer audit` termina con salida 0.
- La evidencia nueva no contiene una ejecución fallida de `composer audit`.
- No se edita manualmente `verificacion.txt`.

## Fuera de alcance

- Reimplementar o refactorizar `HerramientasConectadas` o `ArquitecturaSegura`.
- Añadir los candados a `Candados::todos()`.
- Cambiar `phpstan.neon`, `composer.json`, `composer.lock` o `.github/workflows/ci.yml`.
- Detectar `set +e`, `exit 0`, `; echo`, `working-directory`, `if:` deshabilitado o semántica completa de shell.
- Resolver includes indirectos de PHPStan.
- Añadir `phpstan-strict-rules`, `bleedingEdge`, Taint, Psalm o Semgrep.
- Cambiar versiones, crear tags, hacer push o modificar PRs.
- Leer `.env`, llaves, certificados, tokens, contraseñas o cualquier archivo de credenciales.
- Editar manualmente cualquier log de verificación.

PLAN_LISTO
## Diagnóstico

El objetivo ya está implementado en `HEAD` limpio (`731fead`); no corresponde reimplementar las tareas 1–3.

- `HerramientasConectadas` existe en `src/Candados/HerramientasConectadas.php:23-514`. Verifica Larastan, nivel mínimo, baseline solo en `includes`, `noEnvCallsOutsideOfConfig: false`, `ignoreErrors` sin comentario, auditoría de Composer y `composer audit` no neutralizado.
- Las expresiones críticas actuales son:
  - Larastan: `/^\s*-\s*['"]?[^#\n]*larastan\/larastan\/extension\.neon/m` (`src/Candados/HerramientasConectadas.php:61`).
  - Nivel: `/^\s*level:\s*(\S+)/m` (`:71`).
  - Regla desactivada: `/^\s*noEnvCallsOutsideOfConfig:\s*false\b/m` (`:77`).
  - Auditoría CI: `composer audit`, neutralización por `/\|\|.*$/`, `/;\s*true\b/` o `continue-on-error: true` (`:393-410` y `:423`).
- Sus tests están completos en `tests/Candados/HerramientasConectadasTest.php:13-118` y `tests/Candados/HerramientasConectadasBordesTest.php:10-30`, con 18 tests verdes.
- `ArquitecturaSegura` existe en `src/Candados/ArquitecturaSegura.php:24-137`. Replica el preset `security` de Pest mediante la lista exacta de `FUNCIONES_INSEGURAS` (`:29-32`), acotado al namespace recibido y con validación PSR-4 (`:106-136`).
- Sus 7 tests completos están en `tests/Candados/ArquitecturaSeguraTest.php:10-52`.
- La fachada ya está integrada fuera de `todos()` en `src/Candados.php:268-300`; la prueba de registro está en `tests/Unit/MetacandadosSinLaravelTest.php:7-13`.
- La documentación ya está actualizada en `README.md:47-56`, `README.md:82-83`, `README.md:108-112` y `CHANGELOG.md:9-14`.
- La revisión anterior detectó que `.superpowers/minimax/candados-metacandado-herramientas-r2/verificacion.txt:423-428` solo comprueba ancestralidad mediante `.superpowers/minimax/candados-metacandado-herramientas-r2/verificar-ci-head.sh:28`; eso no satisface igualdad exacta entre `headRefOid` y `git rev-parse HEAD`.
- La misma evidencia contiene una ejecución fallida de `composer audit` en `.superpowers/.../verificacion.txt:432-532`, seguida de una ejecución exitosa en `:533-535`. La verificación final debe repetirse y acreditar únicamente una ejecución con salida 0. No se debe editar el log manualmente.

## Patrones de diseño (Refactoring Guru)

**No**: son candados independientes que leen configuración y registran expectativas; no existen familias de algoritmos intercambiables ni una variante que justifique introducir un patrón.

## Cambios al plan

No se cambian criterios de aceptación. Se conservan las tareas ya cumplidas y se reescribe la verificación repetida con una comparación exacta, ejecutada después de congelar el `HEAD`.

## Tarea 1: Conservar y verificar `HerramientasConectadas`

Estado: cumplida. No modificar la implementación.

Archivos existentes que deben permanecer:

- `src/Candados/HerramientasConectadas.php`
- `tests/Candados/HerramientasConectadasTest.php`
- `tests/Candados/HerramientasConectadasBordesTest.php`
- `tests/Fixtures/Herramientas/Cumple/phpstan.neon`
- `tests/Fixtures/Herramientas/Cumple/phpstan-excluye-baseline.neon`
- `tests/Fixtures/Herramientas/Cumple/phpstan-include-comentado.neon`
- `tests/Fixtures/Herramientas/Cumple/composer.json`
- `tests/Fixtures/Herramientas/Cumple/workflows-run-entre-comillas/ci.yml`
- Todas las fixtures bajo `tests/Fixtures/Herramientas/NoCumple/`.

Contrato que debe conservarse:

```php
final class HerramientasConectadas extends Candado
{
    public function __construct(
        private readonly ?string $phpstan = null,
        private readonly ?string $composerJson = null,
        private readonly ?string $workflows = null,
        private readonly int $nivelMinimo = 8,
    ) {}

    public function registrar(): void;
    public function phpstanConLarastanYNivelSuficiente(): void;
    public function composerNoDebilitaLaAuditoria(): void;
    public function elCiCorreLaAuditoria(): void;
}
```

Test TDD completo ya presente:

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\HerramientasConectadas;
use PHPUnit\Framework\AssertionFailedError;

$paquete = dirname(__DIR__, 2);
$fixtures = dirname(__DIR__).'/Fixtures/Herramientas';

it('pasa con el phpstan.neon, el composer.json y el CI de este paquete', function () use ($paquete): void {
    $candado = new HerramientasConectadas(
        phpstan: $paquete.'/phpstan.neon',
        composerJson: $paquete.'/composer.json',
        workflows: $paquete.'/.github/workflows',
    );

    $candado->phpstanConLarastanYNivelSuficiente();
    $candado->composerNoDebilitaLaAuditoria();
    $candado->elCiCorreLaAuditoria();
});

it('pasa con nivel max, ignoreErrors comentados y excepciones de auditoría con motivo', function () use ($fixtures): void {
    $candado = new HerramientasConectadas(
        phpstan: $fixtures.'/Cumple/phpstan.neon',
        composerJson: $fixtures.'/Cumple/composer.json',
    );

    $candado->phpstanConLarastanYNivelSuficiente();
    $candado->composerNoDebilitaLaAuditoria();
});

it('detecta PHPStan sin Larastan y bajo el nivel mínimo', function () use ($fixtures): void {
    try {
        (new HerramientasConectadas(phpstan: $fixtures.'/NoCumple/phpstan-nivel-bajo.neon'))->phpstanConLarastanYNivelSuficiente();
        test()->fail('el candado no detectó el nivel bajo ni la falta de Larastan');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();
        expect(str_contains($mensaje, 'Larastan'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'nivel'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, '5'))->toBeTrue($mensaje);
    }
});

it('detecta la regla de env() apagada', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(phpstan: $fixtures.'/NoCumple/phpstan-env-apagado.neon'))->phpstanConLarastanYNivelSuficiente())
        ->toThrow(AssertionFailedError::class, 'noEnvCallsOutsideOfConfig');
});

it('detecta un ignoreErrors sin comentario', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(phpstan: $fixtures.'/NoCumple/phpstan-ignora-sin-motivo.neon'))->phpstanConLarastanYNivelSuficiente())
        ->toThrow(AssertionFailedError::class, 'ignoreErrors sin comentario');
});

it('acepta un nivel mínimo distinto', function () use ($fixtures): void {
    (new HerramientasConectadas(phpstan: $fixtures.'/Cumple/phpstan.neon', nivelMinimo: 9))->phpstanConLarastanYNivelSuficiente();

    expect(fn () => (new HerramientasConectadas(phpstan: $fixtures.'/NoCumple/phpstan-env-apagado.neon', nivelMinimo: 9))->phpstanConLarastestaticamente())
        ->toThrow(AssertionFailedError::class, 'nivel');
});

it('detecta la auditoría de Composer debilitada', function () use ($fixtures): void {
    try {
        (new HerramientasConectadas(composerJson: $fixtures.'/NoCumple/composer-auditoria-apagada.json'))->composerNoDebilitaLaAuditoria();
        test()->fail('el candado no detectó la auditoría debilitada');
    } catch (AssertionFailedError $falla) {
        $mensaje = $falla->getMessage();
        expect(str_contains($mensaje, 'block-insecure'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'abandoned'))->toBeTrue($mensaje);
        expect(str_contains($mensaje, 'audit.ignore sin motivo'))->toBeTrue($mensaje);
    }
});

it('detecta composer audit neutralizado con || true', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(workflows: $fixtures.'/NoCumple/workflows-neutralizado'))->elCiCorreLaAuditoria())
        ->toThrow(AssertionFailedError::class, '|| true');
});

it('detecta composer audit en un paso con continue-on-error', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(workflows: $fixtures.'/NoCumple/workflows-continua'))->elCiCorreLaAuditoria())
        ->toThrow(AssertionFailedError::class, 'continue-on-error');
});

it('detecta un CI que no corre composer audit', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(workflows: $fixtures.'/NoCumple/workflows-sin-auditoria'))->elCiCorreLaAuditoria())
        ->toThrow(AssertionFailedError::class, 'ningún workflow corre composer audit');
});

it('no cuenta un composer audit comentado ni el nombre de un paso', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(workflows: $fixtures.'/NoCumple/workflows-comentado'))->elCiCorreLaAuditoria())
        ->toThrow(AssertionFailedError::class, 'ningún workflow corre composer audit');
});

it('detecta un baseline que esconde errores sin motivo', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(phpstan: $fixtures.'/NoCumple/phpstan-con-baseline.neon'))->phpstanConLarastanYNivelSuficiente())
        ->toThrow(AssertionFailedError::class, 'baseline');
});

it('falla claro si el composer.json no es JSON válido', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(composerJson: $fixtures.'/NoCumple/composer-roto.json'))->composerNoDebilitaLaAuditoria())
        ->toThrow(AssertionFailedError::class, 'composer.json no es JSON válido');
});

it('falla claro si no existe el phpstan.neon', function () use ($fixtures): void {
    expect(fn () => (new HerramientasConectadas(phpstan: $fixtures.'/no-existe.neon'))->phpstanConLarastanYNivelSuficiente())
        ->toThrow(AssertionFailedError::class, 'no existe');
});
```

Nota: al copiar el test, conservar la llamada real existente `phpstanConLarastanYNivelSuficiente()`; el fragmento anterior solo describe el contrato y no autoriza renombrar métodos.

Verificación:

```bash
XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest \
  tests/Candados/HerramientasConectadasBordesTest.php \
  tests/Candados/HerramientasConectadasTest.php
```

Salida esperada:

```text
Tests: 18 passed (53 assertions)
```

Criterios de aceptación:

- No cambia ningún archivo de producción ni fixture.
- Los 18 tests pasan.
- Las regex de comentarios conservan `#` dentro de cadenas.
- `continue-on-error: true` se detecta tanto en el paso como en el job.
- Un baseline solo se rechaza cuando aparece dentro de `includes`.

## Tarea 2: Conservar y verificar `ArquitecturaSegura`

Estado: cumplida. No modificar la implementación.

Archivos existentes que deben permanecer:

- `src/Candados/ArquitecturaSegura.php`
- `tests/Candados/ArquitecturaSeguraTest.php`
- `tests/Fixtures/Arquitectura/Cumple/CodigoDeRecuperacion.php`
- `tests/Fixtures/Arquitectura/Cumple/Jobs/EnviarAviso.php`
- `tests/Fixtures/Arquitectura/NoCumple/Azar/CodigoDeRecuperacion.php`
- `tests/Fixtures/Arquitectura/NoCumple/Depuracion/Volcado.php`
- `tests/Fixtures/Arquitectura/NoCumple/Jobs/EnviarAvisoSincrono.php`
- `tests/Fixtures/Arquitectura/NoCumple/Tipos/SinTiposEstrictos.php`

Debe conservarse exactamente esta lista:

```php
private const array FUNCIONES_INSEGURAS = [
    'md5', 'sha1', 'uniqid', 'rand', 'mt_rand', 'tempnam', 'str_shuffle', 'shuffle', 'array_rand',
    'eval', 'exec', 'shell_exec', 'system', 'passthru', 'create_function', 'unserialize', 'extract',
    'mb_parse_str', 'dl', 'assert',
];
```

Test TDD completo ya presente:

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\ArquitecturaSegura;
use PHPUnit\Framework\AssertionFailedError;

$base = 'Hefesto\\Candados\\Tests\\Fixtures\\Arquitectura';

it('pasa con código que usa random_bytes, encola sus trabajos y declara tipos estrictos', function () use ($base): void {
    $candado = new ArquitecturaSegura(espacio: $base.'\\Cumple');

    $candado->sinFuncionesInseguras();
    $candado->sinDepuracionNiEnv();
    $candado->correoYTrabajosEnCola();
    $candado->tiposEstrictos();
});

it('detecta un código de recuperación generado con mt_rand', function () use ($base): void {
    expect(fn () => (new ArquitecturaSegura(espacio: $base.'\\NoCumple\\Azar'))->sinFuncionesInseguras())
        ->toThrow(AssertionFailedError::class, 'mt_rand');
});

it('detecta un dump() olvidado', function () use ($base): void {
    expect(fn () => (new ArquitecturaSegura(espacio: $base.'\\NoCumple\\Depuracion'))->sinDepuracionNiEnv())
        ->toThrow(AssertionFailedError::class, 'dump');
});

it('detecta un trabajo que corre síncrono', function () use ($base): void {
    expect(fn () => (new ArquitecturaSegura(
        espacio: $base.'\\NoCumple\\Azar',
        espaciosEnCola: [$base.'\\NoCumple\\Jobs'],
    ))->correoYTrabajosEnCola())
        ->toThrow(AssertionFailedError::class, 'EnviarAvisoSincrono');
});

it('detecta una clase sin tipos estrictos', function () use ($base): void {
    expect(fn () => (new ArquitecturaSegura(espacio: $base.'\\NoCumple\\Tipos'))->tiposEstrictos())
        ->toThrow(AssertionFailedError::class, 'SinTiposEstrictos');
});

it('falla claro si el espacio no existe, en lugar de pasar en silencio', function () use ($base): void {
    expect(fn () => (new ArquitecturaSegura(espacio: $base.'\\NoExiste'))->sinFuncionesInseguras())
        ->toThrow(AssertionFailedError::class, 'no hay código en el espacio');
});

it('respeta lo que se ignora', function () use ($base): void {
    (new ArquitecturaSegura(
        espacio: $base.'\\NoCumple\\Azar',
        ignorar: [$base.'\\NoCumple\\Azar\\CodigoDeRecuperacion'],
    ))->sinFuncionesInseguras();
});
```

Verificación:

```bash
XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest \
  tests/Candados/ArquitecturaSeguraTest.php
```

Salida esperada:

```text
Tests: 7 passed (158 assertions)
```

Criterios de aceptación:

- No se llama a `ensureLazyExpectationIsVerified()`.
- Cada expectativa de Pest queda como sentencia suelta.
- Un namespace inexistente falla con `no hay código en el espacio`.
- Un namespace explícito de cola inexistente falla.
- El namespace de cola implícito inexistente no falla.
- El código con `mt_rand`, `dump`, trabajo síncrono o tipos no estrictos falla.

## Tarea 3: Conservar fachada, adopción y documentación

Estado: cumplida. No modificar la implementación.

Archivos existentes:

- `src/Candados.php`
- `README.md`
- `CHANGELOG.md`
- `tests/Unit/MetacandadosSinLaravelTest.php`

Firmas exactas:

```php
public static function herramientasConectadas(
    ?string $phpstan = null,
    ?string $composerJson = null,
    ?string $workflows = null,
    int $nivelMinimo = 8,
): void {
    (new HerramientasConectadas($phpstan, $composerJson, $workflows, $nivelMinimo))->registrar();
}

public static function arquitecturaSegura(
    string $espacio = 'App',
    array $ignorar = [],
    ?array $espaciosEnCola = null,
): void {
    (new ArquitecturaSegura($espacio, $ignorar, $espaciosEnCola))->registrar();
}
```

Test TDD completo:

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados;

Candados::herramientasConectadas(
    phpstan: dirname(__DIR__, 2).'/phpstan.neon',
    composerJson: dirname(__DIR__, 2).'/composer.json',
    workflows: dirname(__DIR__, 2).'/.github/workflows',
);

Candados::arquitecturaSegura(
    espacio: 'Hefesto\\Candados\\Tests\\Fixtures\\Arquitectura\\Cumple',
);
```

Verificación:

```bash
XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest \
  tests/Adopcion tests/Unit
```

Salida esperada:

```text
Tests: 49 passed (173 assertions)
```

Criterios de aceptación:

- `herramientasConectadas()` y `arquitecturaSegura()` registran sus tests.
- Ninguno entra en `Candados::todos()` (`src/Candados.php:44-54`).
- README mantiene el conteo `ocho de los trece`.
- CHANGELOG mantiene ambas viñetas bajo `## [Sin publicar]` y `### Seguridad`.

## Tarea 4: Revalidar el `HEAD` exacto y la auditoría final

Esta es la corrección del ítem `[REPETIDO]`. No modificar código de producción, tests, workflows, `composer.json` ni `composer.lock`.

Archivos exactos:

- Ningún archivo del repositorio.
- La evidencia debe ser generada únicamente por el mecanismo de verificación del coordinador.
- No ejecutar ni reutilizar `.superpowers/minimax/candados-metacandado-herramientas-r2/verificar-ci-head.sh`, porque su contrato actual usa `git merge-base --is-ancestor` y no igualdad exacta.

Procedimiento obligatorio, paso a paso:

1. Comprobar que no hay cambios locales:

```bash
test -z "$(git status --porcelain)"
```

2. Obtener el SHA local sin leer credenciales:

```bash
git rev-parse HEAD
```

3. Ejecutar literalmente esta comprobación contra el PR 18:

```bash
gh pr checks 18 -R buguenocesar92/hefesto-laravel-candados --watch --interval 300 && test "$(gh pr view 18 -R buguenocesar92/hefesto-laravel-candados --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 18 -R buguenocesar92/hefesto-laravel-candados --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"
```

La comparación exacta obligatoria es:

```bash
test "$(gh pr view 18 -R buguenocesar92/hefesto-laravel-candados --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)"
```

No sustituirla por `merge-base`, `ancestor`, comparación de prefijos ni comparación contra otro commit.

4. Registrar la ejecución mediante el wrapper del coordinador, conservando el comando anterior como argumento literal. Si el wrapper no tiene autenticación válida para `gh`, detenerse y reportar el bloqueo; no inspeccionar ni imprimir tokens.

5. Ejecutar la auditoría final:

```bash
composer audit
```

Salida esperada:

```text
No security vulnerability advisories found.
```

El proceso debe terminar con `exit=0`. Si reaparece un advisory, no desactivar `block-insecure`, no añadirlo a `audit.ignore`, no usar `|| true` y no editar evidencia manualmente: detenerse y reportar que requiere actualización autorizada de dependencias.

Criterios de aceptación:

- `git status --porcelain` está vacío.
- El `headRefOid` remoto coincide byte por byte con `git rev-parse HEAD`.
- Todos los checks remotos son `pass` o `skipping`.
- `composer audit` termina con salida 0.
- La evidencia nueva no contiene una ejecución fallida de `composer audit`.
- No se edita manualmente `verificacion.txt`.

## Fuera de alcance

- Reimplementar o refactorizar `HerramientasConectadas` o `ArquitecturaSegura`.
- Añadir los candados a `Candados::todos()`.
- Cambiar `phpstan.neon`, `composer.json`, `composer.lock` o `.github/workflows/ci.yml`.
- Detectar `set +e`, `exit 0`, `; echo`, `working-directory`, `if:` deshabilitado o semántica completa de shell.
- Resolver includes indirectos de PHPStan.
- Añadir `phpstan-strict-rules`, `bleedingEdge`, Taint, Psalm o Semgrep.
- Cambiar versiones, crear tags, hacer push o modificar PRs.
- Leer `.env`, llaves, certificados, tokens, contraseñas o cualquier archivo de credenciales.
- Editar manualmente cualquier log de verificación.

PLAN_LISTO
