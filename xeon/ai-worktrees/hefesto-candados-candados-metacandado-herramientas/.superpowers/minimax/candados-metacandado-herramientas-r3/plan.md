# Plan candados-metacandado-herramientas-r3 — que nadie desconecte PHPStan, Larastan ni la auditoría de Composer, y los presets de arquitectura de Pest (CAN-W14 + CAN-W15)

Repo: `hefesto-laravel-candados` (entidad Hefesto, cuenta `buguenocesar92`). Worktree
`~/ai-worktrees/hefesto-candados-candados-metacandado-herramientas`, rama `feature/candados-metacandado-herramientas-rb`
@ `731fead`. Origen: `~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md`,
tabla fila 14, carril 4, Anexo C «CAN-W14» y «CAN-W15».

Versión objetivo: candados 0.3.0 (el release ya la subió). Los dos candados nuevos **no entran en `Candados::todos()`**.

## Datos de cliente: no

## Estado al sellar (r3, 11-dic)

Este plan es el de `candados-metacandado-herramientas` (el del carril, sellado sobre `5adde84`) y el de
`candados-metacandado-herramientas-r2` (re-sellado el 2-dic con la verificación final adaptada al régimen de
carga de ese día). Se re-sella por tercera vez, como `candados-metacandado-herramientas-r3`, por dos razones
concretas:

- **El código ya está construido y fusionado.** El PR #18 se fusionó (v0.3.0) y el carril son estos commits:
  - 16b4775 candado `HerramientasConectadas` (CAN-W14)
  - c9d67da candado `ArquitecturaSegura` (CAN-W15)
  - 7c4ce60 fachada, README y CHANGELOG, fuera de `todos()`
  - 4cdc717 y 731fead: los tres arreglos que pidió la revisión de la ronda 1 (el `continue-on-error` de job con
    cualquier sangría, el recorte de comentarios que no borra las cadenas entre comillas y el baseline que solo se
    busca dentro del bloque `includes:`); sus tests están en `tests/Candados/HerramientasConectadasBordesTest.php`.
  En este slug **no se escribe código**: se verifica el HEAD contra las reglas de este plan y se registra la
  evidencia desde cero.
- **La evidencia del slug `r2` tiene una ejecución en rojo de la verificación final.** Al repetir `composer audit`
  contra el HEAD, la primera corrida salió en rojo (9 avisos publicados entre el 2 y el 9 de diciembre: el
  `composer.lock` local, que el repo no versiona, tenía las versiones instaladas antes de que se publicaran). Como
  `verificacion.txt` es de solo anexar, la salida limpia va en un slug nuevo: es lo que dice la propia skill
  («rehacer con un slug nuevo y evidencia desde cero»).

El rojo→verde de la construcción quedó en los slugs anteriores (`candados-metacandado-herramientas/verificacion.txt`
y `candados-metacandado-herramientas-r2/verificacion.txt`). En este slug el rojo de cada tarea se registra otra
vez, de forma reproducible: sin el archivo de la tarea (o con su versión anterior) el test de la tarea falla.

## Diagnóstico

- Ningún candado mira la configuración de las herramientas del consumidor: `grep -rn "phpstan\|audit\|arch(" src/`
  no da resultados (`641ef01`). Lo que Larastan y Composer ya detectan solo vale mientras nadie lo apague:
  - Larastan 3.x activa por omisión `NoEnvCallsOutsideOfConfig` (`vendor/larastan/larastan/extension.neon:13`), pero
    un `noEnvCallsOutsideOfConfig: false` en el `phpstan.neon` del sistema la apaga sin dejar rastro en el CI.
  - Un `ignoreErrors` sin comentario es deuda silenciosa: nadie sabe por qué se ignoró.
  - Composer: `config.audit.abandoned` acepta `ignore|report|fail` y `config.audit.ignore` acepta lista (sin motivo)
    u objeto `{"ID": "motivo"}`; `config.audit.block-insecure: false` desactiva el bloqueo de versiones con avisos.
    (Versiones exactas en que cambiaron los valores por omisión: no verificadas en documentación oficial; por eso el
    candado **no** depende de valores por omisión, solo rechaza lo que el sistema escribe para debilitarlos.)
  - El CI del propio paquete corre `composer audit --format=plain` sin neutralizar
    (`.github/workflows/ci.yml:62-64`), y su `phpstan.neon` es nivel 8 con larastan (`phpstan.neon:1-7`): el propio
    repo es el caso real que cumple, sin fixture inventada.
- Pest 4 (vendor 4.7.8, verificado):
  - `ArchPresets/Security.php` prohíbe `md5, sha1, uniqid, rand, mt_rand, tempnam, str_shuffle, shuffle,
    array_rand, eval, exec, shell_exec, system, passthru, create_function, unserialize, extract, mb_parse_str, dl,
    assert`. El preset se aplica a **todos** los namespaces del `composer.json` (`Preset::baseNamespaces()`,
    `src/Preset.php:148-155`), así que no se puede apuntar a un namespace: por eso el candado usa las mismas
    expectativas sobre el namespace que se le pasa, con la lista copiada de ese archivo y su ruta citada.
  - Las expectativas de arquitectura son perezosas: se verifican en `SingleArchExpectation::__destruct()`
    (`pest-plugin-arch/src/SingleArchExpectation.php:144-147`), que llama al público
    `ensureLazyExpectationIsVerified()`; en `GroupArchExpectation` (lo que devuelve `->not->toUse([...])`) ese método
    es **privado** (`GroupArchExpectation.php:137`) y el destructor lo llama (`:129-132`). Por eso el candado escribe
    cada expectativa como **sentencia suelta, sin guardarla en una variable**: el destructor corre al terminar la
    sentencia (las clausuras de `Targeted` y `ToUse` son `static`, no hay ciclos) y el fallo sale del método. Nunca se
    llama a `ensureLazyExpectationIsVerified()` a mano (por `__call` reenvía a `Expectation` y lanza
    `BadMethodCallException`; además PHPStan daría `method.notFound`).
    `ArchExpectationFailedException` extiende `AssertionFailedError`
    (`pest-plugin-arch/src/Exceptions/ArchExpectationFailedException.php:15`).
  - `ArchPresets/Laravel.php:98-116` exige `ShouldQueue` en `App\Mail` y `App\Jobs`; `:160-168` prohíbe
    `dd, ddd, dump, env, exit, ray`. El preset `Security.php` usa `expect([...])->not->toBeUsed()`; el candado usa la
    forma equivalente `expect($espacio)->not->toUse([...])` para acotarlo a un namespace.
- Defecto real elegido para la fixture de arquitectura: un código de recuperación generado con `mt_rand()` (no es
  criptográficamente seguro; es el mismo tema que MFA-W01 del informe). Se elige `mt_rand` y no `unserialize` para
  no disparar los escáneres de la verificación final con una fixture.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: dos candados con la forma de los existentes; las comprobaciones
  son lecturas de archivos y expectativas de Pest sin variantes intercambiables.

## Reglas para el constructor (obligatorias)

- Preparación (una vez): `~/bin/carga-segura candados-composer -- composer install --no-interaction --prefer-dist --no-progress`.
  Nunca `composer update` ni `require`. No commitear `composer.lock`.
- **El `vendor` local tiene que estar al día con la resolución que hace el CI.** El repo no versiona `composer.lock`
  (está en `.gitignore`), así que el CI resuelve fresco en cada corrida (`composer install` sin lock) y `composer
  audit` se corre contra el `vendor` local: si el local quedó atrás de los avisos publicados, el CI pasa y el local
  no. Procedimiento (idéntico al del CI): borrar el lock local, que no está versionado, y resolver de nuevo —
  `rm -f composer.lock` y `~/bin/carga-segura candados-composer -- composer install --no-interaction --prefer-dist
  --no-progress`. Excepción acotada a esta preparación, ya aplicada en este slug: `composer update
  laravel/framework nesbot/carbon guzzlehttp/guzzle --with-all-dependencies` (47 actualizaciones, 0 instalaciones,
  0 eliminaciones) para poner al día solo las dependencias con avisos. **Ninguna de las dos toca `composer.json`.**
- **En este slug no se escribe código ni se hacen commits** (el carril ya está construido y fusionado): los tests de
  aceptación ya están en el HEAD y no se editan. El flujo obligatorio de cada tarea es:
  1. dejar el archivo de la tarea en su estado anterior (se indica en cada tarea; si el archivo es nuevo en el carril,
     se borra temporalmente con `rm <archivo>`, porque existe en el HEAD);
  2. `bash $S/verificar.sh candados-metacandado-herramientas-r3 <N> --rojo '<comando>'`;
  3. restaurar con `git checkout HEAD -- <archivo>` y comprobar que `git status` está limpio;
  4. `bash $S/verificar.sh candados-metacandado-herramientas-r3 <N> '<comando>'`.
  La compuerta de entrega rechaza cualquier cambio sin commitear: al terminar, `git status` tiene que estar limpio.
- Los tests de aceptación son los que ya están en el HEAD y se copian **literalmente** (no se editan). Si alguno
  parece incorrecto, escribir `.superpowers/minimax/candados-metacandado-herramientas-r3/bloqueo.md` con el motivo y
  la salida literal; no editarlo.
- **Prohibido** exportar, definir o subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*`, y
  editar `~/bin/carga-segura`, `~/.config/carga-segura.max` o cualquier archivo fuera del worktree (incluida la skill
  `minimax-con-arquitecto-claude`).
- Nada de `git stash`, `git reset --hard`, `git push`, ni leer `.env`.
- PHPStan nivel 8 **sin baseline** y sin `@phpstan-ignore` nuevos en `src/`. `declare(strict_types=1);` en todo
  archivo nuevo de `src/` y `tests/` (salvo la fixture `SinTiposEstrictos.php`, que es el caso defectuoso).
- **No tocar** `phpstan.neon`, `composer.json` ni `.github/workflows/ci.yml` del paquete: el test los usa como el caso
  real que cumple.
- **Prohibido** exportar, definir o subir `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX_*`, y
  editar `~/bin/carga-segura`, `~/.config/carga-segura.max` o cualquier archivo fuera del worktree (incluida la skill
  `minimax-con-arquitecto-claude`).
- Nada de `git stash`, `git reset --hard`, `git push`, ni leer `.env`.
- PHPStan nivel 8 **sin baseline** y sin `@phpstan-ignore` nuevos en `src/`. `declare(strict_types=1);` en todo
  archivo nuevo de `src/` y `tests/` (salvo la fixture `SinTiposEstrictos.php`, que es el caso defectuoso).
- **No tocar** `phpstan.neon`, `composer.json` ni `.github/workflows/ci.yml` del paquete: el test los usa como el caso
  real que cumple.


- **Mensaje de los fallos (vale para todos los candados de este plan):** el tercer argumento de cada
  `Assert::assertSame([], $fallos, …)` es una frase de encabezado **seguida de `"\n".implode("\n", $fallos)`**, como
  en `src/Candados/SinCdnDeFuentesNiIconos.php:160-164`. Sin eso las líneas quedan en la `ComparisonFailure` y no en
  `getMessage()`, que es lo que miran `toThrow(…, $texto)` y `str_contains($falla->getMessage(), …)`. El encabezado y
  los consejos fijos no nombran ninguna ruta, cabecera, directiva, función, clase ni clave concreta: solo las líneas
  de hallazgo las nombran (si no, un test de ausencia o de presencia pasaría por el texto fijo). Única excepción: lo
  que una regla de este plan pide expresamente en el consejo (p. ej. `publicas:`, `shouldBeStrict`, `Model::unguard()`).

### Restricciones del constructor (regla de dev-8a, 2026-12-01)

- Prohibido `docker` en cualquier forma y la inspección de contenedores o procesos ajenos (`docker inspect`,
  `ps e`, `/proc/<pid>/environ`, etc.).
- Prohibido leer el entorno o las credenciales de otros procesos o contenedores.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas queda fijo: Pest (`./vendor/bin/pest` vía `~/bin/carga-segura`), con los comandos exactos de este
  plan. No se cambia por otro ni se agregan opciones que salten pruebas.

## Tarea 1 — Candado `HerramientasConectadas` (CAN-W14)

Archivos:
- `src/Candados/HerramientasConectadas.php` (nuevo)
- `tests/Candados/HerramientasConectadasTest.php` (nuevo, literal)
- Fixtures en `tests/Fixtures/Herramientas/` (contenido exacto):

`tests/Fixtures/Herramientas/Cumple/phpstan.neon`:
```neon
includes:
    - vendor/larastan/larastan/extension.neon

parameters:
    level: max
    paths:
        - app
    ignoreErrors:
        # Livewire 4 tipa mal el retorno de $this->dispatch() (reportado upstream).
        - '#Method .*dispatch\(\) should return#'
        - # Spatie Media Library: relación mágica sin genéricos.
          identifier: method.notFound
          path: app/Models/Expediente.php
```

`tests/Fixtures/Herramientas/Cumple/composer.json`:
```json
{
    "name": "hefesto/sistema-de-mentira",
    "config": {
        "audit": {
            "abandoned": "fail",
            "ignore": {
                "GHSA-xxxx-yyyy-zzzz": "la función afectada no se usa; se revisa el 2027-03-01"
            }
        }
    }
}
```

`tests/Fixtures/Herramientas/NoCumple/phpstan-nivel-bajo.neon`:
```neon
parameters:
    level: 5
    paths:
        - app
```

`tests/Fixtures/Herramientas/NoCumple/phpstan-env-apagado.neon`:
```neon
includes:
    - vendor/larastan/larastan/extension.neon

parameters:
    level: 8
    noEnvCallsOutsideOfConfig: false
    paths:
        - app
```

`tests/Fixtures/Herramientas/NoCumple/phpstan-ignora-sin-motivo.neon`:
```neon
includes:
    - vendor/larastan/larastan/extension.neon

parameters:
    level: 8
    paths:
        - app
    ignoreErrors:
        - '#Access to an undefined property#'
```

`tests/Fixtures/Herramientas/NoCumple/composer-auditoria-apagada.json`:
```json
{
    "name": "hefesto/sistema-de-mentira",
    "config": {
        "audit": {
            "block-insecure": false,
            "abandoned": "ignore",
            "ignore": ["GHSA-xxxx-yyyy-zzzz"]
        }
    }
}
```

`tests/Fixtures/Herramientas/NoCumple/workflows-neutralizado/ci.yml`:
```yaml
name: CI
on: [push]
jobs:
  pruebas:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - name: Auditoría de dependencias
        run: composer audit --format=plain || true
```

`tests/Fixtures/Herramientas/NoCumple/workflows-continua/ci.yml`:
```yaml
name: CI
on: [push]
jobs:
  pruebas:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - name: Auditoría de dependencias
        continue-on-error: true
        run: composer audit --format=plain
```

`tests/Fixtures/Herramientas/NoCumple/workflows-sin-auditoria/ci.yml`:
```yaml
name: CI
on: [push]
jobs:
  pruebas:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
      - run: ./vendor/bin/pest
```

Fixtures adicionales (contenido exacto):

`tests/Fixtures/Herramientas/NoCumple/workflows-comentado/ci.yml`:
```yaml
name: CI
on: [push]
jobs:
  pruebas:
    runs-on: ubuntu-24.04
    steps:
      - name: composer audit
        run: echo "auditoría pendiente"
      # - run: composer audit --format=plain
```

`tests/Fixtures/Herramientas/NoCumple/composer-roto.json` (contenido exacto, JSON roto a propósito):
```
{"name": "fixture/roto", "config": {"audit": {
```

`tests/Fixtures/Herramientas/NoCumple/phpstan-con-baseline.neon`:
```neon
includes:
    - vendor/larastan/larastan/extension.neon
    - phpstan-baseline.neon

parameters:
    level: 8
    paths:
        - app
```

Contrato (`final class HerramientasConectadas extends Candado`):

```php
/**
 * @param  string|null  $phpstan  por omisión `phpstan.neon` o, si no existe, `phpstan.neon.dist`, en la raíz
 * @param  string|null  $composerJson  por omisión `composer.json` en la raíz
 * @param  string|null  $workflows  por omisión `.github/workflows` en la raíz
 */
public function __construct(
    private readonly ?string $phpstan = null,
    private readonly ?string $composerJson = null,
    private readonly ?string $workflows = null,
    private readonly int $nivelMinimo = 8,
) {}

public function registrar(): void; // tres it(), con estos títulos:
// 'PHPStan corre con Larastan, al nivel mínimo y sin reglas apagadas ni errores ignorados sin motivo'
// 'composer.json no debilita la auditoría de dependencias'
// 'el CI corre composer audit y su fallo detiene el pipeline'

public function phpstanConLarastanYNivelSuficiente(): void;
public function composerNoDebilitaLaAuditoria(): void;
public function elCiCorreLaAuditoria(): void;
```

Reglas exactas (todas las líneas de un método en un único `Assert::assertSame([], $fallos, …)`):
1. Archivo que falta → `Assert::fail` vía `contenidoDe()` (`src/Candado.php:100-107`).
2. **phpstan:**
   - Archivo por omisión: `phpstan.neon`, si no existe `phpstan.neon.dist`, si no `phpstan.dist.neon` (en la raíz).
   - **Comentarios:** se ignoran las líneas `^\s*#` y, en las demás, lo que va desde `\s#` hasta el final (después de
     quitar las cadenas entre comillas `'…'` y `"…"`, para no tomar el `#` de una regex como comentario).
   - Larastan se busca con `/^\s*-\s*['"]?[^#\n]*larastan\/larastan\/extension\.neon/m` sobre las líneas no
     comentadas; si no: línea con `Larastan`.
   - Un elemento de `includes` cuyo archivo contiene `baseline` → línea con `baseline` (un baseline esconde errores
     sin motivo escrito).
   - `level:` (regex `/^\s*level:\s*(\S+)/m`): `max` o un entero ≥ `$nivelMinimo`. Si no hay o es menor: línea con
     `nivel` y el valor leído (o `sin nivel`).
   - `/^\s*noEnvCallsOutsideOfConfig:\s*false\b/m` → línea con `noEnvCallsOutsideOfConfig`.
   - `ignoreErrors`: dentro del bloque (las líneas con más sangría que la clave `ignoreErrors:`), cada elemento que
     empieza con `- ` a la sangría de los elementos necesita un comentario: en la propia línea (tras quitar las
     cadenas entre comillas, la línea cumple `/(^|\s)#/`; incluye `- # …` de la forma con `identifier:`) o en la
     línea anterior no vacía **solo si esa línea es un comentario puro** (`/^\s*#/`). Si falta: línea con
     `ignoreErrors sin comentario` y el texto del elemento.
3. **composer:** `json_decode` estricto (`JSON_THROW_ON_ERROR`); se captura `JsonException` y se llama a
   `Assert::fail("composer.json no es JSON válido: {$e->getMessage()}")`. Con `$c = $json['config']['audit'] ?? []`:
   - `($c['block-insecure'] ?? null) === false` → línea con `block-insecure`.
   - `in_array($c['abandoned'] ?? null, ['ignore', 'report'], true)` → línea con `abandoned`.
   - `ignore` como lista no vacía (`array_is_list`) → línea con `audit.ignore sin motivo`; como objeto, cada valor
     no string o vacío tras `trim()` → misma línea con el ID.
4. **CI:** recorre `*.yml` y `*.yaml` del directorio (sin recursión). Se ignoran las líneas `^\s*#` y lo que va
   desde `\s#` hasta el final. Un paso es el bloque desde una línea `^\s*- ` hasta la siguiente no vacía y no
   comentada con la misma sangría o menor (las líneas en blanco y los comentarios no cierran un paso); un job es el
   bloque bajo su clave en `jobs:`. `composer audit` solo cuenta en una línea `run:` o dentro de su bloque `|`/`>`
   (el `name:` de un paso no cuenta). Una ocurrencia cuenta si en su línea no hay ningún `||` después de
   `composer audit` ni `; true`, **y** ni su paso ni su job tienen `continue-on-error: true`. Si ninguna cuenta: un solo
   fallo `ningún workflow corre composer audit de forma que detenga el pipeline` más una línea por ocurrencia
   neutralizada con el archivo y la causa (el texto literal desde `||`, p. ej. `|| true`, o `continue-on-error`).
5. Docblock en español: el candado no reemplaza a PHPStan ni a Composer, solo impide que se desconecten.

Test de aceptación (`tests/Candados/HerramientasConectadasTest.php`, literal):

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados\HerramientasConectadas;
use PHPUnit\Framework\AssertionFailedError;

$paquete = dirname(__DIR__, 2);
$fixtures = dirname(__DIR__).'/Fixtures/Herramientas';

// --- El caso real que cumple: este mismo paquete ---------------------------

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

// --- PHPStan -----------------------------------------------------------------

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
    // level: max cumple cualquier mínimo; level: 8 no cumple un mínimo de 9.
    (new HerramientasConectadas(phpstan: $fixtures.'/Cumple/phpstan.neon', nivelMinimo: 9))->phpstanConLarastanYNivelSuficiente();

    expect(fn () => (new HerramientasConectadas(phpstan: $fixtures.'/NoCumple/phpstan-env-apagado.neon', nivelMinimo: 9))->phpstanConLarastanYNivelSuficiente())
        ->toThrow(AssertionFailedError::class, 'nivel');
});

// --- Composer ----------------------------------------------------------------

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

// --- CI ----------------------------------------------------------------------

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

Verificación:
- Rojo: `bash $S/verificar.sh candados-metacandado-herramientas-r3 1 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/HerramientasConectadasTest.php'`
  (el rojo se reproduce con `rm src/Candados/HerramientasConectadas.php`, que es el estado en el que estaba la tarea
  cuando se construyó (el archivo es nuevo en el carril); después se restaura con
  `git checkout HEAD -- src/Candados/HerramientasConectadas.php` y el árbol queda limpio)
- Verde: `bash $S/verificar.sh candados-metacandado-herramientas-r3 1 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/HerramientasConectadasTest.php'`
  → 14 passed.

## Tarea 2 — Candado `ArquitecturaSegura` (CAN-W15)

Archivos:
- `src/Candados/ArquitecturaSegura.php` (nuevo)
- `tests/Candados/ArquitecturaSeguraTest.php` (nuevo, literal)
- Fixtures (namespace `Hefesto\Candados\Tests\Fixtures\Arquitectura\…`, autocargadas por el PSR-4 de `tests/`):
  - `tests/Fixtures/Arquitectura/Cumple/CodigoDeRecuperacion.php` — `declare(strict_types=1);`, clase con
    `public function generar(): string { return bin2hex(random_bytes(16)); }`.
  - `tests/Fixtures/Arquitectura/Cumple/Jobs/EnviarAviso.php` — `declare(strict_types=1);`, implementa
    `Illuminate\Contracts\Queue\ShouldQueue`, con `public function handle(): void {}`.
  - `tests/Fixtures/Arquitectura/NoCumple/Azar/CodigoDeRecuperacion.php` — `declare(strict_types=1);`,
    `return (string) mt_rand(100000, 999999);` (el defecto real: código de recuperación predecible).
  - `tests/Fixtures/Arquitectura/NoCumple/Depuracion/Volcado.php` — `declare(strict_types=1);`, un método que llama
    a `dump($valor)`.
  - `tests/Fixtures/Arquitectura/NoCumple/Jobs/EnviarAvisoSincrono.php` — `declare(strict_types=1);`, **no**
    implementa `ShouldQueue`, con `handle()`.
  - `tests/Fixtures/Arquitectura/NoCumple/Tipos/SinTiposEstrictos.php` — **sin** `declare(strict_types=1);`, una
    clase vacía.

Contrato (`final class ArquitecturaSegura extends Candado`):

```php
/**
 * @param  string  $espacio  el namespace del código propio
 * @param  list<string>  $ignorar  clases o namespaces que se excluyen, con el `ignoring()` de Pest
 * @param  list<string>|null  $espaciosEnCola  por omisión `{$espacio}\Mail` y `{$espacio}\Jobs`
 */
public function __construct(
    private readonly string $espacio = 'App',
    private readonly array $ignorar = [],
    private readonly ?array $espaciosEnCola = null,
) {}

public function registrar(): void; // cuatro it(), con estos títulos:
// 'el código propio no usa funciones inseguras (preset security de Pest)'
// 'el código propio no deja dd, dump, ray, env ni exit'
// 'los correos y los trabajos van en cola'
// 'el código propio declara tipos estrictos'

public function sinFuncionesInseguras(): void;      // expect($espacio)->not->toUse(FUNCIONES_INSEGURAS)->ignoring($ignorar)
public function sinDepuracionNiEnv(): void;         // expect($espacio)->not->toUse(['dd','ddd','dump','env','exit','ray'])->ignoring($ignorar)
public function correoYTrabajosEnCola(): void;      // por cada espacio: expect($ns)->classes()->toImplement(ShouldQueue::class)->ignoring($ignorar)
public function tiposEstrictos(): void;             // expect($espacio)->toUseStrictTypes()->ignoring($ignorar)
```

Regla 0 (antes de cualquier expectativa, en los cuatro métodos): `$espacio` tiene que corresponder a un directorio
existente según los prefijos PSR-4 de los cargadores registrados (`Composer\Autoload\ClassLoader::getRegisteredLoaders()`,
`getPrefixesPsr4()`: el prefijo más largo que sea inicio de `$espacio.'\\'`, más el resto del namespace como
subcarpetas). Si no hay ninguno: `Assert::fail("no hay código en el espacio «{$espacio}»: revisa el namespace")`
(una expectativa de Pest sobre un namespace vacío o mal escrito pasa en silencio). Lo mismo para cada namespace
de `$espaciosEnCola` **cuando se pasa explícito** (los valores por omisión `{espacio}\\Mail` y `{espacio}\\Jobs`
pueden no existir y pasan).

Reglas: `FUNCIONES_INSEGURAS` es una constante privada con la lista exacta de `ArchPresets/Security.php` (comentario
con la ruta del vendor y la versión 4.7.8). Cada expectativa es una sentencia suelta sin asignar a variable (ver diagnóstico); prohibido llamar a
`ensureLazyExpectationIsVerified()`,
de modo que el `AssertionFailedError` de Pest sale del propio método. Si un namespace de `espaciosEnCola` no tiene
clases, la comprobación pasa.

Test de aceptación (`tests/Candados/ArquitecturaSeguraTest.php`, literal):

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
- Rojo: `bash $S/verificar.sh candados-metacandado-herramientas-r3 2 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/ArquitecturaSeguraTest.php'`
  (el rojo se reproduce con `rm src/Candados/ArquitecturaSegura.php`, que es el estado en el que estaba la tarea
  cuando se construyó (el archivo es nuevo en el carril); después se restaura con
  `git checkout HEAD -- src/Candados/ArquitecturaSegura.php` y el árbol queda limpio)
- Verde: `bash $S/verificar.sh candados-metacandado-herramientas-r3 2 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/ArquitecturaSeguraTest.php'`
  → 7 passed.


## Tarea 3 — Fachada, README y CHANGELOG

Archivos: `src/Candados.php`, `README.md`, `CHANGELOG.md`, `tests/Unit/MetacandadosSinLaravelTest.php`.

```php
public static function herramientasConectadas(
    ?string $phpstan = null,
    ?string $composerJson = null,
    ?string $workflows = null,
    int $nivelMinimo = 8,
): void {
    (new HerramientasConectadas($phpstan, $composerJson, $workflows, $nivelMinimo))->registrar();
}

/**
 * @param  list<string>  $ignorar
 * @param  list<string>|null  $espaciosEnCola
 */
public static function arquitecturaSegura(string $espacio = 'App', array $ignorar = [], ?array $espaciosEnCola = null): void
{
    (new ArquitecturaSegura($espacio, $ignorar, $espaciosEnCola))->registrar();
}
```

- Fuera de `todos()`, con el párrafo «**No está en `todos()` todavía, a propósito.**» y su motivo.
- README: dos filas (`herramientasConectadas`, `arquitecturaSegura`) y, en «Qué no hace», una línea: el paquete no
  reimplementa lo que ya cubren Larastan, Composer y Pest; solo impide que se apaguen.
- README: el párrafo que cuenta cuántos candados registra `todos()` (en el HEAD de este carril ya actualizado:
  `README.md:55`, «ocho de los trece») suma los dos nuevos al total, sin cambiar los de `todos()`.
- CHANGELOG `## [Sin publicar]` → `### Seguridad`: una viñeta por candado.
- Test nuevo `tests/Unit/MetacandadosSinLaravelTest.php` (literal), con el patrón de
  `tests/Unit/ImagenDeProduccionSinLaravelTest.php:12-16`; prueba la fachada y `registrar()` (7 tests):

```php
<?php

declare(strict_types=1);

use Hefesto\Candados\Candados;

Candados::herramientasConectadas(
    phpstan: dirname(__DIR__, 2).'/phpstan.neon',
    composerJson: dirname(__DIR__, 2).'/composer.json',
    workflows: dirname(__DIR__, 2).'/.github/workflows',
);

Candados::arquitecturaSegura(espacio: 'Hefesto\\Candados\\Tests\\Fixtures\\Arquitectura\\Cumple');
```

Verificación:
- Rojo (con `git checkout 7c4ce60^ -- src/Candados.php`, que es la fachada sin los dos métodos nuevos; después se
  restaura con `git checkout HEAD -- src/Candados.php`):
  `bash $S/verificar.sh candados-metacandado-herramientas-r3 3 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Unit/MetacandadosSinLaravelTest.php'`
- Verde: `bash $S/verificar.sh candados-metacandado-herramientas-r3 3 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Adopcion tests/Unit'`
  → verde, 49 tests en total (42 de `tests/Adopcion` e `tests/Unit` más los 7 de `tests/Unit/MetacandadosSinLaravelTest.php`).

## Tarea 4 — Casos borde que pidió la revisión de la ronda 1

Archivos:
- `src/Candados/HerramientasConectadas.php` (modificado por los arreglos)
- `tests/Candados/HerramientasConectadasBordesTest.php` (nuevo)
- Fixtures en `tests/Fixtures/Herramientas/`:
  - `NoCumple/workflows-job-continua/ci.yml` (sangría de 4 espacios, `continue-on-error: true` en el job)
  - `Cumple/phpstan-include-comentado.neon` (include de Larastan entre comillas y un comentario al final)
  - `Cumple/workflows-run-entre-comillas/ci.yml` (`run: "composer audit --format=plain" # comentario`)
  - `Cumple/phpstan-excluye-baseline.neon` (`excludePaths:` con `- tests/baseline-fixtures`)

Los tres casos que la revisión de la ronda 1 encontró mal y que los commits `4cdc717` y `731fead` arreglan (son
**4 tests nuevos**: el caso 2 son dos tests, uno por cada fixture):

1. **`continue-on-error: true` como clave directa de un job.** La sangría del job es la de su primera clave hija bajo
   `jobs:` (cualquier sangría, no solo 2 espacios). Con `continue-on-error: true` en el job, el `composer audit` del
   job no detiene el pipeline y el candado tiene que fallarlo. Test: «detecta composer audit en un job con
   continue-on-error aunque el YAML use sangría de 4».
2. **Quitar un comentario no borra lo que va entre comillas.** El `#` de una regex o de una URL entre comillas no abre
   un comentario: un `phpstan.neon` con el include de Larastan entre comillas y un comentario al final, y un `ci.yml`
   con `run: "composer audit --format=plain" # comentario`, tienen que pasar. Tests: «no pierde el include de
   Larastan entre comillas cuando lleva un comentario» y «no pierde un composer audit entre comillas cuando lleva un
   comentario».
3. **El baseline solo se busca dentro de `includes:`.** Un `excludePaths:` con `- tests/baseline-fixtures` no es un
   baseline y no puede dar el falso positivo «incluye un baseline». Test: «solo busca el baseline dentro de includes».

Verificación (los tests de `HerramientasConectadas` también entran, para que el verde cubra el archivo entero):
- Rojo: `bash $S/verificar.sh candados-metacandado-herramientas-r3 4 --rojo 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/HerramientasConectadasBordesTest.php'`
  (el rojo se reproduce con `src/Candados/HerramientasConectadas.php` en su versión de antes del arreglo,
  `4cdc717^`, que es el estado en el que la revisión encontró los tres fallos; después se restaura con
  `git checkout HEAD -- src/Candados/HerramientasConectadas.php` y el árbol queda limpio)
- Verde: `bash $S/verificar.sh candados-metacandado-herramientas-r3 4 'XDEBUG_MODE=off ~/bin/carga-segura candados-pest -- ./vendor/bin/pest tests/Candados/HerramientasConectadasBordesTest.php tests/Candados/HerramientasConectadasTest.php'`
  → verde, 18 tests (14 del archivo original + 4 nuevos).

## Verificación final

Régimen del 2-dic: en el Xeon no se corren suites completas («nada de carga en este xeon nunca más», César,
2-dic 02:30). PHPStan y Pest completos se verifican en el CI del PR (jobs «Pest + PHPStan + Pint + audit (8.4)» y «Pest + PHPStan + Pint + audit (8.5)»), por el régimen del 2-dic "nada de
carga en el Xeon" (César); evidencia remota decidida por Brain/dev-1f y validada por dev-74. Esos jobs corren
`./vendor/bin/phpstan analyse` y `./vendor/bin/pest` completos. Esta sección reemplaza a los comandos de verificación final del plan original.

Remoto (CI del PR #18, todo pass/skipping). El PR #18 **ya está fusionado** (v0.3.0) y su rama avanzó después
(trajo `develop`): el head del PR es `ce47d11`, descendiente del HEAD del carril (`731fead`). Por eso la comprobación
se parte en dos, y las dos tienen que salir en 0:

```bash
bash $S/verificar.sh candados-metacandado-herramientas-r3 final 'bash .superpowers/minimax/candados-metacandado-herramientas-r3/verificar-ci-pr-head.sh'
bash $S/verificar.sh candados-metacandado-herramientas-r3 final 'bash .superpowers/minimax/candados-metacandado-herramientas-r3/verificar-ci-cubre-head.sh'
```

- `verificar-ci-pr-head.sh`: corre el comando literal del coordinador del 2-dic en el checkout donde el head del PR
  es el HEAD (`~/Dev/ai-worktrees/candados-pr18` @ `ce47d11`): el `headRefOid` del PR #18 idéntico al HEAD de ese
  checkout, todos sus checks en `pass|skipping` y los dos jobs «Pest + PHPStan + Pint + audit (8.4)» y
  «(8.5)» en `pass`.
- `verificar-ci-cubre-head.sh`: en el carril, el HEAD (`731fead`) es ancestro del commit del PR (`ce47d11`), los
  archivos **propios** del carril son idénticos en los dos commits y la aportación del carril en los archivos
  compartidos (`src/Candados.php`, `README.md`) sigue ahí: el CI que pasó en (1) probó este código.

Prerrequisitos de los dos scripts: el checkout `~/Dev/ai-worktrees/candados-pr18` tiene que estar en el commit del head
del PR (`ce47d11`), y el repo `buguenocesar92/hefesto-laravel-candados` (GitHub lo redirige al remoto actual
`Hefesto-spa/hefesto-laravel-candados`).

Local (livianos). Los dos escáneres van con `--base 5adde84` (la base del carril) porque su base por defecto es
`merge-base HEAD origin/develop` y, con el carril ya fusionado en `develop`, esa base es hoy el propio HEAD y
analizarían cero archivos:
```bash
bash $S/verificar.sh candados-metacandado-herramientas-r3 final './vendor/bin/pint --test'
bash $S/verificar.sh candados-metacandado-herramientas-r3 final 'composer audit'
bash $S/verificar.sh candados-metacandado-herramientas-r3 final '~/bin/carga-segura candados-metacandado-herramientas-r3-rtf -- red-team-fuzzer --base 5adde84 .'
bash $S/verificar.sh candados-metacandado-herramientas-r3 final '~/bin/carga-segura candados-metacandado-herramientas-r3-upd -- universal-pattern-detector --with-semgrep --base 5adde84 .'
```
`composer audit` corre contra el `vendor` local, que tiene que estar al día con la resolución que hace el CI: el
repo **no** versiona `composer.lock` (está en `.gitignore`), así que el CI resuelve fresco en cada corrida
(`composer install` sin lock) y el local se refresca igual, sin tocar `composer.json`.

Todo exit 0. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Dependencias y choques con otros carriles

- Sin dependencia de código con `candados-h01-h03` ni `candados-h04-h08`.
- Compartidos con todos los carriles: `src/Candados.php`, `README.md`, `CHANGELOG.md` (choques textuales; rebase
  conservando ambas partes).

## Crítica del plan (registro)

- 2026-12-01, Opus en subagente de solo lectura (antes de que Copilot fuera el crítico designado; vale según dev-8a):
  11 objeciones, incorporadas: expectativas arch como sentencia suelta (sin llamar al método privado; se quita la
  salida por bloqueo); comentarios en NEON y YAML definidos con regex; `composer audit` solo en `run:`, cualquier `||`
  y `continue-on-error` de paso o job lo neutralizan (test de comentado/nombre de paso); `phpstan.dist.neon`;
  baseline detectado (fixture y test); test de trabajos síncronos que sí ejercita `espaciosEnCola`; test de la
  fachada en `tests/Unit`; conteo del README; `JsonException` a `Assert::fail`; citas del preset corregidas.
- 2026-12-01, Copilot (`copilot-worker`, cuenta buguenocesar92), ronda 1: 11 objeciones. Incorporadas: test de JSON
  roto; espacio inexistente o mal escrito falla claro (regla 0 y test). Rechazadas con motivo: rutas «inexistentes»
  y conteo de la Tarea 3 (los adjuntos iban planos; `registrar()` crea 3 + 4 = 7 `it()`); el orden de búsqueda de
  `phpstan*.neon` por omisión no se prueba (depende de `raiz()` del consumidor; los tests pasan la ruta explícita);
  más formas de neutralizar el CI (`exit 0`, `set +e`) y alcance de `ignoring()` (es de Pest) quedan fuera; endurecer
  el CI propio y las herramientas de la verificación final no es de este carril.
- Ronda 2 de Copilot: 6 objeciones. Incorporada: `espaciosEnCola` explícito inexistente falla claro (misma regla 0).
  Rechazadas con motivo y declaradas en «Fuera de alcance»: semántica completa de shell en el CI (`; echo`, `set +e`,
  `exit 0`), `working-directory`/`if:` y includes indirectos de PHPStan; niveles > 10 (PHPStan falla solo); el texto
  exacto del README cambia con cada carril que agrega candados, por eso la regla dice «sumar los nuevos al total»;
  `composer.lock` está en `.gitignore`; la constancia de escáneres la registra `verificar.sh`.
- Sellado con `ARQ_CRITICA_PLAN=0`: la crítica automática de la skill (DeepSeek) se omite porque la crítica de zona
  sensible ya la hicieron Opus y Copilot (dos rondas), registradas arriba, según la regla de dev-8a.
- 2026-12-11, Antigravity directo (cuenta 2, `gemini-4-neon-high`, `flock ~/.cache/agy1.turno agy2`), ronda 1 del
  slug `r3`: 8 objeciones, todas incorporadas: el comando `--rojo` de la Tarea 3 y el conteo absoluto de tests; los
  archivos y las 4 fixtures de la Tarea 4; el procedimiento reversible del rojo en las Tareas 1 y 2 (`rm` + `git
  checkout HEAD -- <archivo>`) y la contradicción entre «no se escribe código» y el flujo de commits; la ruta del
  `bloqueo.md` (que apuntaba al slug viejo); la contradicción entre «nunca `composer update`» y el refresco del
  `vendor` (unificado: borrar el lock no versionado y `composer install`, con la excepción acotada ya aplicada);
  el falso verde posible en la tubería negada del script del CI (ahora se comprueba el código de salida de `gh` y se
  exigen los dos jobs del plan en `pass`) y la prueba de que el merge no alteró los archivos del carril (ahora se
  comparan los archivos propios y se comprueba que la fachada y el README del carril siguen en el commit del PR); y
  los sub-casos de las reglas de las Tareas 1 y 2 que no tienen test propio (declarados en «Fuera de alcance»).
  La crítica automática de la skill no corrió en este slug: Copilot no tiene cuota (`copilot cuota`) y DeepSeek está
  vetado; por eso la crítica la hizo Antigravity directo, y el sellado va con `ARQ_CRITICA_PLAN=0` y este registro.

## Fuera de alcance

- Los sub-casos de las reglas de las Tareas 1 y 2 que **no tienen fixture ni test propio** (la Tarea 1: `level:`
  ausente, `abandoned: "report"`, `audit.ignore` objeto con motivo vacío o no string, `composer audit` en bloques
  `run: |` y `run: >`, `; true` y archivos `*.yaml`; la Tarea 2: cada namespace pasado en `$espaciosEnCola` de forma
  explícita que no existe). En `r3` no se editan tests, así que esos sub-casos no quedan cubiertos por la evidencia
  de `verificar.sh`: se verifican por inspección del código en el HEAD, igual que el fallback de `phpstan*.neon` que
  ya declaraba el plan. Cubrirlos con fixtures y tests es trabajo de otra vuelta.

- Semántica de shell del CI más allá de `||`, `; true` y `continue-on-error` (`; echo listo`, `set +e`, `exit 0`),
  pasos con `working-directory` o `if:` deshabilitado, e includes indirectos de PHPStan (un baseline importado desde
  otro include): el candado no lo afirma detectar y el docblock lo dice.

- Opciones de línea de comandos de `composer audit` que relajan el resultado (`--abandoned`, `--ignore-severity`):
  no verificadas en la documentación oficial; quedan para otra regla.

- `config.policy` de Composer 2.10 (sin verificar en documentación oficial).
- Exigir `phpstan/phpstan-strict-rules` o `bleedingEdge` (decisión de política, no de seguridad).
- El resto del preset `laravel()` de Pest (sufijos, métodos de controladores): es opinable y pondría suites en rojo
  sin vector de seguridad.
- Taint (Psalm o Semgrep, CAN-W05): requiere decisión de César.
- Meter los candados en `todos()` (CAN-W19).
- El gemelo municipal `laravel-muni-candados`.
- Subir versión, tag y release.

PLAN_LISTO
