# mfa-oss-fase1: base del paquete `hefesto/laravel-two-factor` en sala limpia (TOTP, codificaciones, enums)

> Fase 1 de 4 de la reescritura en sala limpia aprobada por César (6-dic). La spec es
> `docs/superpowers/specs/2026-12-06-mfa-sala-limpia.md` (en el repo, commit 89a8375). Esta fase NO toca nada que
> dependa de las preguntas abiertas de la spec §16 (auditoría fail-closed, integraciones), ni sesiones, rutas, vistas,
> base de datos, correo ni WebAuthn: eso va en las fases 2-4, que se planifican después de que César responda.
> Si `verificacion.txt` tiene un bloque `### VERIFICAR inicio` sin su fin, NO lo toques: escribe `bloqueo.md` y PARA.

Repo `Hefesto-spa/hefesto-laravel-mfa-oss` (privado), checkout `~/Dev/personal/hefesto-laravel-mfa-oss`, rama `feature/fase1` en el worktree aislado (ver abajo),
base `89a8375` (solo docs). Sin remoto todavía: **nada de push**; lo publica Brain con historial nuevo.

## Quién construye y dónde (CLEANROOM.md, «Implementation»)

- **Desde el 2026-12-10.** Construye **Codex** (`codex exec -s workspace-write`) o **Claude Sonnet headless**; no
  MiniMax ni otro modelo, salvo que César enmiende antes `CLEANROOM.md` con una sección fechada. Revisa otra casa, que
  tampoco tiene acceso al original.
- **Entorno:** un worktree que contiene solo este repo, creado por el arquitecto:
  `git -C ~/Dev/personal/hefesto-laravel-mfa-oss worktree add ~/ai-worktrees/mfa-oss-fase1 -b feature/fase1 main` (ya creado el 2026-12-06; el plan se sella ahí).
  El constructor corre con ese directorio como raíz y no lee nada de `~/Dev/personal/hefesto-laravel-mfa*` ni de
  `~/ai-worktrees/hefesto-laravel-mfa*`.
- **Red:** solo para instalar paquetes desde el mirror aprobado `https://repo.packagist.org` (Packagist oficial).
- **Rama:** el constructor commitea en `feature/fase1` del worktree; la integración a `main` la hace el arquitecto.
- **Lanzamiento (arquitecto, no antes del 2026-12-10; antes de esa fecha no se lanza nada):** nunca
  `minimax-construye.sh`. Una de dos:
  - Claude Sonnet headless: `bash ~/Dev/reports/personal/herramientas/construye-claude.sh ~/ai-worktrees/mfa-oss-fase1 mfa-oss-fase1 sonnet`.
    Revisa **Copilot cuenta 2** (otra casa) con `bash ~/Dev/reports/personal/herramientas/copilot2.sh ~/ai-worktrees/mfa-oss-fase1 <prompt de revisión> <estado del slug>/revision-copilot2-N.md .superpowers/minimax/mfa-oss-fase1/plan.md .superpowers/minimax/mfa-oss-fase1/verificacion.txt`.
    Se aprueba si la última línea es `VEREDICTO: APROBADO`.
  - Codex: `codex exec -s workspace-write -C ~/ai-worktrees/mfa-oss-fase1 "<el mismo prompt de constructor que arma construye-claude.sh>" < /dev/null`.
    Revisa **Claude**, que es otra casa respecto de Codex; Copilot no, porque comparte proveedor GPT:
    `ARQUITECTO_CADENA=claude bash $S/claude-arquitecto.sh revisar mfa-oss-fase1`.

## Sala limpia (regla dura)

- Excepción de ejecución, no de lectura: el constructor ejecuta `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh` (y `carga-segura`) para registrar la evidencia, pero no lee su código ni nada de ese árbol. Esos scripts no contienen nada del paquete original.
- El constructor trabaja **solo** con este repo, la spec y los estándares públicos de §17. **No abre, no lee, no busca**
  en ningún otro repo de `~/Dev`, `~/ai-worktrees`, `vendor/` de otros proyectos ni en GitHub, en particular nada que se
  llame `*mfa*`, `laravel-shared`, `laravel-ui` ni `muni-*`. La única ruta externa permitida es la de la Tarea 1
  (`~/Dev/reports/personal/mfa-oss-cleanroom-tools/`, herramientas escritas por el arquitecto, no por el original).
- Si para decidir algo haría falta mirar cómo lo hacía "el original": no se mira; se elige lo que recomienda el estándar
  de §17 y se anota en `README.md` (sección «Design decisions»).
- El chequeo de contaminación contra el paquete original lo corre el **arquitecto** después (paso «Remoto»), nunca el
  constructor.
- **Este plan es un artefacto del lado sucio.** El arquitecto lo chequeó el 2026-12-06 con
  `tools/cleanroom/check-contamination.sh <original> <copia de docs/ + CLEANROOM.md + este plan>`, que salió con
  código 1. Los únicos aciertos fueron `verificar` y `comprobar`, que son palabras del arnés de verificación
  (`verificar.sh`, «comprobar»), no identificadores de código del paquete. Ningún nombre de clase, método, archivo ni
  carpeta del plan (`Otp\Hotp`, `Otp\Totp`, `Encoding\Base32`, `Encoding\Crockford`, `FactorType`,
  `AssuranceLevel`, `Outcome` ni sus métodos) apareció en el original. El resultado se anota en `CLEANROOM.md` en la
  Tarea 6.

## Datos de cliente: no

## Diagnóstico

- El repo tiene solo docs (`git ls-files`: `CLEANROOM.md`, la spec y `tools/cleanroom/generic-identifiers.txt`). No hay
  `composer.json`, código ni tests.
- Versiones (Packagist, consultado por el arquitecto el 2026-12-06): `laravel/framework` v13.45.0 (php ^8.3),
  `orchestra/testbench` v11.3.1 (requiere `laravel/framework ^13.35`), `phpstan/phpstan` 2.4.0. La spec §13 fija
  PHP `^8.4`, `illuminate/*` `^13.0`, Pest `^4.0`, PHPStan `^2.0` nivel 8 sin baseline, y Testbench «la línea que
  soporta Laravel 13» = `^11.0`. PHP local: 8.4.28.
- Vectores de prueba: RFC 4226 apéndice D (HOTP) y RFC 6238 apéndice B (TOTP, SHA1); RFC 4648 §10 (Base32). Crockford
  según §7.2 de la spec.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No.** Son funciones puras (HMAC, truncado, codificación) y enums; una clase con métodos estáticos
  o un objeto inmutable con configuración por constructor bastan. Un Strategy para el algoritmo de hash sería
  *patternitis*: la spec fija HMAC-SHA1 (§4).

## Restricciones del constructor

- Permitido: `composer install` / `composer update` **solo** con las dependencias de la Tarea 2 (red solo para Packagist).
- Prohibido: push, PR, merge, `stash`, `reset`, `rebase`, `checkout` de otra rama, `commit --amend`, Docker, `pkill`
  (detener solo por PID propio), saltar hooks, `core.hooksPath`, `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `CARGA_MAX_*`.
- No se edita la spec, `CLEANROOM.md` ni nada bajo `.superpowers/minimax/` salvo `verificacion.txt` (solo vía
  `verificar.sh`), `bloqueo.md` y `reporte.md`.
- Commits en español, **sin** atribución a IA (nada de `Co-Authored-By`, «Claude», «Generated with», etc.), con
  `git add -- <rutas> && git -c core.fsmonitor=false commit --only -m '<mensaje>' -- <rutas>` (los archivos nuevos
  necesitan el `git add`). Código, nombres y comentarios en inglés.
- `composer` tiene que estar en el PATH (`command -v composer`); si no, `bloqueo.md`.
- Todo parámetro que reciba un secreto o código lleva `#[\SensitiveParameter]` (spec §7.4).
- `declare(strict_types=1);` en todo archivo PHP; clases `final` salvo que el plan diga otra cosa.
- Si algo del plan no se puede cumplir: `bloqueo.md` con el motivo literal y PARA.

Todas las verificaciones: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" mfa-oss-fase1 <N|final> [--rojo] '<comando>'`, en la raíz del repo, en **primer plano**.

## Tarea 1: herramientas de sala limpia en el repo

**Archivos:** `tools/cleanroom/check-contamination.sh` y `tools/cleanroom/tests/check-contamination.bats` (copias
exactas, byte a byte, de `~/Dev/reports/personal/mfa-oss-cleanroom-tools/tools/cleanroom/`), modo 755 el `.sh`.
`tools/cleanroom/generic-identifiers.txt` ya está versionado: comprobar que es idéntico al de esa carpeta; si difiere,
`bloqueo.md` y PARA (no se sobrescribe).

1. `cp` de los dos archivos; `chmod 755 tools/cleanroom/check-contamination.sh`.
2. Verde: `bash "$S/verificar.sh" mfa-oss-fase1 1 'cmp tools/cleanroom/generic-identifiers.txt ~/Dev/reports/personal/mfa-oss-cleanroom-tools/tools/cleanroom/generic-identifiers.txt && cmp tools/cleanroom/check-contamination.sh ~/Dev/reports/personal/mfa-oss-cleanroom-tools/tools/cleanroom/check-contamination.sh && cmp tools/cleanroom/tests/check-contamination.bats ~/Dev/reports/personal/mfa-oss-cleanroom-tools/tools/cleanroom/tests/check-contamination.bats && test -x tools/cleanroom/check-contamination.sh && bats tools/cleanroom/tests/check-contamination.bats'` → 6 tests `ok`, sale 0.
   Después del commit: `bash "$S/verificar.sh" mfa-oss-fase1 1 'test "$(git ls-files -s tools/cleanroom/check-contamination.sh | cut -c1-6)" = 100755'`.
3. Commit: `chore: herramientas del chequeo de contaminación de sala limpia` con las dos rutas.

**Aceptación:** los dos archivos son idénticos a la fuente; los 6 tests bats pasan.

## Tarea 2: esqueleto del paquete (Composer, Testbench, Pest, PHPStan, licencia)

**Archivos nuevos:** `composer.json`, `LICENSE` (copia byte a byte de `/usr/share/common-licenses/Apache-2.0`, que es el texto oficial de
https://www.apache.org/licenses/LICENSE-2.0.txt: SHA-256 `cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30`; sin red), `phpunit.xml.dist`, `phpstan.neon.dist`, `.gitignore`, `src/TwoFactorServiceProvider.php`,
`tests/Pest.php`, `tests/TestCase.php`, `tests/Feature/ServiceProviderTest.php`,
`README.md` (título, una línea de propósito, «License: Apache-2.0», y la sección vacía «Design decisions»).

`composer.json` exacto en lo que importa:

```json
{
    "name": "hefesto/laravel-two-factor",
    "description": "Second-factor authentication for Laravel: TOTP, passkeys, email codes and recovery codes.",
    "type": "library",
    "license": "Apache-2.0",
    "require": {
        "php": "^8.4",
        "illuminate/support": "^13.0",
        "illuminate/contracts": "^13.0"
    },
    "require-dev": {
        "orchestra/testbench": "^11.0",
        "pestphp/pest": "^4.0",
        "phpstan/phpstan": "^2.0"
    },
    "autoload": { "psr-4": { "Hefesto\\TwoFactor\\": "src/" } },
    "autoload-dev": { "psr-4": { "Hefesto\\TwoFactor\\Tests\\": "tests/" } },
    "extra": { "laravel": { "providers": ["Hefesto\\TwoFactor\\TwoFactorServiceProvider"] } },
    "config": { "sort-packages": true, "allow-plugins": { "pestphp/pest-plugin": true } },
    "minimum-stability": "stable",
    "prefer-stable": true
}
```

Sin `repositories`, sin `hefesto/laravel-ui`, sin `hefesto/laravel-shared` (spec §3). `composer.lock` **no** se versiona
(es una librería): va en `.gitignore` junto con `vendor/`, `.phpunit.cache/` y `.superpowers/`.

`phpstan.neon.dist`: `level: 8`, `paths: [src]` (los tests de Pest no se analizan), sin `baseline`, sin `ignoreErrors`.

`phpunit.xml.dist` (exacto en lo que importa): `bootstrap="vendor/autoload.php"`, `cacheDirectory=".phpunit.cache"`,
`colors="true"`; suites `Unit` (`tests/Unit`) y `Feature` (`tests/Feature`);
`<source><include><directory>src</directory></include></source>`.

`.gitignore` con exactamente estas cuatro líneas: `/vendor/`, `/composer.lock`, `/.phpunit.cache/`, `/.superpowers/`.

`tests/Pest.php` con exactamente:

```php
<?php

declare(strict_types=1);

use Hefesto\TwoFactor\Tests\TestCase;

pest()->extend(TestCase::class)->in('Feature');
```

`TwoFactorServiceProvider` (`final`, extiende `Illuminate\Support\ServiceProvider`): en esta fase `register()` y
`boot()` vacíos. `tests/TestCase.php` extiende `Orchestra\Testbench\TestCase` y declara el provider en
`getPackageProviders()`.

**Test primero** — `tests/Feature/ServiceProviderTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\TwoFactor\TwoFactorServiceProvider;

it('registers the service provider in the application', function (): void {
    expect(app()->getProvider(TwoFactorServiceProvider::class))->toBeInstanceOf(TwoFactorServiceProvider::class);
});

it('declares the provider for package discovery', function (): void {
    $composer = json_decode((string) file_get_contents(dirname(__DIR__, 2) . '/composer.json'), true, flags: JSON_THROW_ON_ERROR);
    expect($composer['extra']['laravel']['providers'] ?? null)->toBe([TwoFactorServiceProvider::class])
        ->and(class_exists(TwoFactorServiceProvider::class))->toBeTrue();
});
```

Licencias de runtime (spec §3), sin `shell_exec` en tests: es una verificación por comando, y en la fase 2 pasa al
CI. Una dependencia con varias licencias pasa si **alguna** está permitida; una sin licencia, no:

`bash "$S/verificar.sh" mfa-oss-fase1 2 'composer licenses --no-dev --format=json | python3 -I -c "import sys,json; ok={\"Apache-2.0\",\"MIT\",\"BSD-2-Clause\",\"BSD-3-Clause\",\"ISC\"}; d=json.load(sys.stdin)[\"dependencies\"]; assert d, \"sin dependencias\"; malas=[n for n,i in d.items() if not ok & set(i.get(\"license\") or [])]; print(*malas, sep=chr(10)); sys.exit(1 if malas else 0)"'`

Pasos:
1. Escribir `composer.json`, `phpunit.xml.dist`, `.gitignore`, `tests/Pest.php`, `tests/TestCase.php` y los dos tests,
   **sin** `src/TwoFactorServiceProvider.php`; `composer install` (red solo al mirror aprobado).
2. Rojo: `bash "$S/verificar.sh" mfa-oss-fase1 2 --rojo 'vendor/bin/pest tests/Feature/ServiceProviderTest.php'` (falla
   porque la clase no existe).
3. Escribir el provider, `LICENSE` y `README.md`.
4. Verde:
   - `bash "$S/verificar.sh" mfa-oss-fase1 2 'vendor/bin/pest tests/Feature/ServiceProviderTest.php'` → 2 passed.
   - El comando de licencias de arriba → sale 0.
   - `bash "$S/verificar.sh" mfa-oss-fase1 2 'cmp LICENSE /usr/share/common-licenses/Apache-2.0 && test "$(sha256sum LICENSE | cut -c1-64)" = cfc7749b96f63bd31c3c42b5c471bf756814053e847c10f3eb003417bc523d30'`.
   - `bash "$S/verificar.sh" mfa-oss-fase1 2 'composer validate --strict'` → sale 0.
   - `bash "$S/verificar.sh" mfa-oss-fase1 2 '! grep -rIl -E "laravel-ui|laravel-shared|muni-graneros" composer.json src tests'` → sale 0.
5. Commit: `feat: esqueleto del paquete con Testbench, Pest, PHPStan nivel 8 y licencia Apache-2.0` con todas las rutas de
   la tarea.

**Aceptación:** `composer validate --strict` limpio; el provider arranca en Testbench; licencias runtime permitidas;
`LICENSE` es el texto oficial; ninguna referencia a paquetes privados.

## Tarea 3: enums del contrato público (spec §4 y §11)

**Archivos:** `src/FactorType.php`, `src/AssuranceLevel.php`, `src/Outcome.php`, `tests/Unit/EnumsTest.php`.

- `enum FactorType: string` con `AuthenticatorApp = 'authenticator_app'`, `Passkey = 'passkey'`,
  `EmailCode = 'email_code'`, `RecoveryCode = 'recovery_code'`; métodos `level(): AssuranceLevel`,
  `isGuessable(): bool`, `countsAsDistinctFactor(): bool`, según la tabla de §4.
- `enum AssuranceLevel: string` con `Fallback = 'fallback'`, `Aal2 = 'aal2'`, `PhishingResistant = 'phishing_resistant'`
  y `atLeast(AssuranceLevel $min): bool` (orden total `Fallback < Aal2 < PhishingResistant`).
- `enum Outcome` (puro, sin backing): `Accepted`, `Rejected`, `Expired`, `Throttled`, `NotAvailable`,
  `SecondFactorUnavailable`, `NeedsAnotherFactor`.
- Nada de SMS/voz/Telegram/WhatsApp, ni siquiera comentado (§2).

**Test primero** — `tests/Unit/EnumsTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\TwoFactor\AssuranceLevel;
use Hefesto\TwoFactor\FactorType;
use Hefesto\TwoFactor\Outcome;

it('backs factor types with the factor keys of the specification', function (): void {
    expect(array_map(fn (FactorType $f) => $f->value, FactorType::cases()))
        ->toBe(['authenticator_app', 'passkey', 'email_code', 'recovery_code']);
});

it('maps each factor to its assurance level, guessability and distinctness', function (FactorType $f, AssuranceLevel $level, bool $guessable, bool $distinct): void {
    expect($f->level())->toBe($level)
        ->and($f->isGuessable())->toBe($guessable)
        ->and($f->countsAsDistinctFactor())->toBe($distinct);
})->with([
    [FactorType::AuthenticatorApp, AssuranceLevel::Aal2, true, true],
    [FactorType::Passkey, AssuranceLevel::PhishingResistant, false, true],
    [FactorType::EmailCode, AssuranceLevel::Fallback, true, true],
    [FactorType::RecoveryCode, AssuranceLevel::Fallback, false, false],
]);

it('orders assurance levels totally', function (AssuranceLevel $a, AssuranceLevel $min, bool $expected): void {
    expect($a->atLeast($min))->toBe($expected);
})->with([
    [AssuranceLevel::Fallback, AssuranceLevel::Fallback, true],
    [AssuranceLevel::Fallback, AssuranceLevel::Aal2, false],
    [AssuranceLevel::Aal2, AssuranceLevel::Fallback, true],
    [AssuranceLevel::Aal2, AssuranceLevel::PhishingResistant, false],
    [AssuranceLevel::PhishingResistant, AssuranceLevel::Aal2, true],
    [AssuranceLevel::PhishingResistant, AssuranceLevel::PhishingResistant, true],
]);

it('exposes exactly the outcomes of the contract', function (): void {
    expect(array_map(fn (Outcome $o) => $o->name, Outcome::cases()))
        ->toBe(['Accepted', 'Rejected', 'Expired', 'Throttled', 'NotAvailable', 'SecondFactorUnavailable', 'NeedsAnotherFactor']);
});

it('ships no messaging channel factor', function (): void {
    $root = dirname(__DIR__, 2);
    $files = [$root . '/README.md'];
    foreach (new RecursiveIteratorIterator(new RecursiveDirectoryIterator($root . '/src', FilesystemIterator::SKIP_DOTS)) as $f) {
        if ($f instanceof SplFileInfo && $f->getExtension() === 'php') {
            $files[] = $f->getPathname();
        }
    }
    expect(count($files))->toBeGreaterThan(1);
    $src = implode("\n", array_map(fn (string $p): string => (string) file_get_contents($p), $files));
    expect(preg_match('/\b(sms|voice|telegram|whatsapp)\b/i', $src))->toBe(0);
});
```

Pasos: rojo `bash "$S/verificar.sh" mfa-oss-fase1 3 --rojo 'vendor/bin/pest tests/Unit/EnumsTest.php'`; código; verde
`bash "$S/verificar.sh" mfa-oss-fase1 3 'vendor/bin/pest tests/Unit/EnumsTest.php'` → 13 passed (1 + 4 + 6 + 1 + 1, con
los datasets expandidos; si Pest cuenta distinto, lo que vale es 0 fallos y ningún test omitido).
Commit: `feat: enums de factores, niveles de garantía y resultados del contrato público`.

## Tarea 4: HOTP y TOTP propios (RFC 4226 / RFC 6238), con ventana y anti-replay

**Archivos:** `src/Otp/Hotp.php`, `src/Otp/Totp.php`, `tests/Unit/HotpTest.php`, `tests/Unit/TotpTest.php`.

Contrato (clases internas, `final`):

- `Hotp::generate(#[\SensitiveParameter] string $key, int $counter, int $digits = 6): string` — HMAC-SHA1 sobre el
  contador de 8 bytes big-endian, truncado dinámico de RFC 4226 §5.3, `str_pad` a `$digits` con ceros. `$key` son los
  bytes crudos (no Base32). `$digits` entre 6 y 8, si no `InvalidArgumentException`; `$counter` negativo, también; `$key` vacía, también
  (spec §7.1: un secreto vacío nunca es válido).
- `new Totp(int $period = 30, int $digits = 6, int $driftSteps = 1)`: `InvalidArgumentException` si `$digits` no está entre 6 y 8, si `$period < 1` o
  `$driftSteps < 0` (`$digits` lo valida `Hotp`).
  - `step(int $timestamp): int` = `intdiv($timestamp, $period)` (T0 = 0).
  - `at(#[\SensitiveParameter] string $key, int $timestamp): string` = `Hotp::generate($key, step, digits)`.
  - `match(#[\SensitiveParameter] string $key, #[\SensitiveParameter] string $code, int $timestamp, ?int $lastStep): ?int`:
    devuelve el paso aceptado o `null`. Solo acepta `$code` de exactamente `$digits` dígitos ASCII (si no, `null` sin
    calcular nada). Recorre los pasos `step-drift .. step+drift`, omite los pasos `< 0`, descarta los `<= $lastStep` (spec §8: estrictamente
    mayor), compara con `hash_equals` y devuelve el **primer** paso que coincide. Recorre siempre la ventana completa
    (sin salir antes) para no filtrar por tiempo cuál paso coincidió.

**Test primero** — `tests/Unit/HotpTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\TwoFactor\Otp\Hotp;

// RFC 4226, Appendix D: secret = ASCII "12345678901234567890".
it('matches the RFC 4226 test vectors', function (int $counter, string $expected): void {
    expect(Hotp::generate('12345678901234567890', $counter))->toBe($expected);
})->with([
    [0, '755224'], [1, '287082'], [2, '359152'], [3, '969429'], [4, '338314'],
    [5, '254676'], [6, '287922'], [7, '162583'], [8, '399871'], [9, '520489'],
]);

it('rejects digit counts outside 6..8 and negative counters', function (int $counter, int $digits): void {
    Hotp::generate('12345678901234567890', $counter, $digits);
})->with([[0, 5], [0, 9], [-1, 6]])->throws(InvalidArgumentException::class);

it('rejects an empty key', function (): void {
    Hotp::generate('', 0);
})->throws(InvalidArgumentException::class);
```

`tests/Unit/TotpTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\TwoFactor\Otp\Totp;

const RFC_KEY = '12345678901234567890';

// RFC 6238, Appendix B (SHA1, 8 digits, 30-second step).
it('matches the RFC 6238 SHA1 test vectors', function (int $time, string $expected): void {
    expect((new Totp(30, 8))->at(RFC_KEY, $time))->toBe($expected);
})->with([
    [59, '94287082'], [1111111109, '07081804'], [1111111111, '14050471'],
    [1234567890, '89005924'], [2000000000, '69279037'], [20000000000, '65353130'],
]);

it('produces the last six digits with the default configuration', function (): void {
    expect((new Totp())->at(RFC_KEY, 59))->toBe('287082');
});

it('accepts the current step and one step of drift on each side', function (): void {
    $totp = new Totp();
    $t = 1111111111;
    $step = $totp->step($t);
    expect($totp->match(RFC_KEY, $totp->at(RFC_KEY, $t), $t, null))->toBe($step)
        ->and($totp->match(RFC_KEY, $totp->at(RFC_KEY, $t - 30), $t, null))->toBe($step - 1)
        ->and($totp->match(RFC_KEY, $totp->at(RFC_KEY, $t + 30), $t, null))->toBe($step + 1)
        ->and($totp->match(RFC_KEY, $totp->at(RFC_KEY, $t - 60), $t, null))->toBeNull()
        ->and($totp->match(RFC_KEY, $totp->at(RFC_KEY, $t + 60), $t, null))->toBeNull();
});

it('never accepts a step equal to or older than the last accepted one', function (): void {
    $totp = new Totp();
    $t = 1111111111;
    $step = $totp->step($t);
    $code = $totp->at(RFC_KEY, $t);
    expect($totp->match(RFC_KEY, $code, $t, $step))->toBeNull()
        ->and($totp->match(RFC_KEY, $code, $t, $step + 1))->toBeNull()
        ->and($totp->match(RFC_KEY, $code, $t, $step - 1))->toBe($step);
});

it('rejects malformed codes without matching', function (string $code): void {
    expect((new Totp())->match(RFC_KEY, $code, 1111111111, null))->toBeNull();
})->with(['', '12345', '1234567', '05047a', ' 050471', '050471 ', '٠٥٠٤٧١', '05O471']);

// '050471' is the valid 6-digit code at 1111111111 (last six digits of the RFC 8-digit vector 14050471).
it('accepts the exact valid code that the malformed cases are derived from', function (): void {
    expect((new Totp())->match(RFC_KEY, '050471', 1111111111, null))->toBe((new Totp())->step(1111111111));
});

it('validates its configuration', function (int $period, int $drift): void {
    new Totp($period, 6, $drift);
})->with([[0, 1], [-30, 1], [30, -1]])->throws(InvalidArgumentException::class);

it('validates the digit count at construction', function (int $digits): void {
    new Totp(30, $digits);
})->with([5, 9])->throws(InvalidArgumentException::class);

it('skips negative steps near the epoch', function (): void {
    $totp = new Totp();
    expect($totp->match(RFC_KEY, $totp->at(RFC_KEY, 10), 10, null))->toBe(0);
});

it('marks every secret-bearing parameter as sensitive', function (string $class, string $method, string $param): void {
    $p = array_values(array_filter((new ReflectionMethod($class, $method))->getParameters(), fn (ReflectionParameter $x) => $x->getName() === $param));
    expect($p)->toHaveCount(1)
        ->and($p[0]->getAttributes(SensitiveParameter::class))->toHaveCount(1);
})->with([
    [Hefesto\TwoFactor\Otp\Hotp::class, 'generate', 'key'],
    [Totp::class, 'at', 'key'],
    [Totp::class, 'match', 'key'],
    [Totp::class, 'match', 'code'],
]);

it('honours a drift of zero', function (): void {
    $totp = new Totp(30, 6, 0);
    $t = 1111111111;
    expect($totp->match(RFC_KEY, $totp->at(RFC_KEY, $t - 30), $t, null))->toBeNull();
});
```

Pasos: rojo de los dos archivos (`--rojo 'vendor/bin/pest tests/Unit/HotpTest.php tests/Unit/TotpTest.php'`), código,
verde con el mismo comando sin `--rojo` → 0 fallos. Además:
`bash "$S/verificar.sh" mfa-oss-fase1 4 'grep -q hash_equals src/Otp/Totp.php && ! grep -nE "===?[[:space:]]*[$]code|[$]code[[:space:]]*===?" src/Otp/Totp.php'` (`[$]` es un `$` literal).
En `README.md`, sección «Design decisions», una línea por decisión con su referencia: T0 = 0 (RFC 6238 §4.1); se
acepta el primer paso que coincide dentro de la ventana (RFC 6238 §5.2); dígitos 6..8 (RFC 4226 §5.3); se omiten los
pasos negativos.
Commit: `feat: HOTP y TOTP propios contra los vectores de RFC 4226 y RFC 6238` (incluye `README.md`).

**Aceptación** (cada punto con su test o comando): todos los vectores RFC pasan; ventana ±drift; nunca un paso `<=` al
último aceptado; código mal formado → `null`; configuración inválida y clave vacía → excepción; `hash_equals` y ninguna
comparación directa de `$code` (grep); `#[\SensitiveParameter]` en `$key` y `$code` (reflexión). Recorrer la ventana
completa y devolver el primer paso que coincide son indicaciones de implementación, no criterios de aceptación: no se
pueden probar de forma fiable.

## Tarea 5: Base32 (RFC 4648) y normalización Crockford de códigos de recuperación (spec §7.2)

**Archivos:** `src/Encoding/Base32.php`, `src/Encoding/Crockford.php`, `tests/Unit/Base32Test.php`,
`tests/Unit/CrockfordTest.php`.

- `Base32::encode(#[\SensitiveParameter] string $bytes, bool $pad = false): string` (alfabeto RFC 4648 §6, mayúsculas).
- `Base32::decode(#[\SensitiveParameter] string $text): string`: ignora mayúsculas/minúsculas y espacios; `=` solo se acepta al final
  (relleno); un `=` en medio, cualquier otro carácter fuera del alfabeto, o un largo sin relleno con resto 1, 3 o 6
  módulo 8 (largos que RFC 4648 nunca produce) → `InvalidArgumentException`. Con relleno, el largo total es múltiplo de 8 y
  la cantidad de `=` es 6, 4, 3 o 1 (RFC 4648 §6); los bits sobrantes del último símbolo tienen que ser 0 (si no, no es
  canónico → `InvalidArgumentException`). Para secretos TOTP en la URI `otpauth` (sin relleno).
- `Crockford::ALPHABET = '0123456789ABCDEFGHJKMNPQRSTVWXYZ'`.
- `Crockford::normalize(#[\SensitiveParameter] string $input): ?string`: mayúsculas; quita espacios y guiones; `O`→`0`;
  `I` y `L`→`1`; si queda algún carácter fuera del alfabeto (por ejemplo `U`), `null`.
- `Crockford::random(int $symbols): string`: `$symbols` símbolos del alfabeto con `random_int` (CSPRNG). Lo comprueba un comando: `grep -q random_int src/Encoding/Crockford.php && ! grep -nE "mt_rand|[^_]rand[(]|array_rand|shuffle|uniqid" src/Encoding/Crockford.php`, con `verificar.sh` en la Tarea 5. Que aparezcan los 32 símbolos en 4000 sorteos falla con probabilidad menor que 32·(31/32)^4000 ≈ 1e-53: no es un test inestable. `$symbols < 1`
  → `InvalidArgumentException`.

**Test primero** — `tests/Unit/Base32Test.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\TwoFactor\Encoding\Base32;

// RFC 4648, section 10.
it('encodes the RFC 4648 test vectors with padding', function (string $in, string $out): void {
    expect(Base32::encode($in, pad: true))->toBe($out);
})->with([
    ['', ''], ['f', 'MY======'], ['fo', 'MZXQ===='], ['foo', 'MZXW6==='],
    ['foob', 'MZXW6YQ='], ['fooba', 'MZXW6YTB'], ['foobar', 'MZXW6YTBOI======'],
]);

it('omits padding by default and round-trips', function (): void {
    expect(Base32::encode('foobar'))->toBe('MZXW6YTBOI')
        ->and(Base32::decode('MZXW6YTBOI'))->toBe('foobar')
        ->and(Base32::decode('mzxw 6ytb oi======'))->toBe('foobar')
        ->and(Base32::decode(Base32::encode('12345678901234567890')))->toBe('12345678901234567890');
});

it('rejects characters outside the alphabet', function (string $bad): void {
    Base32::decode($bad);
})->with(['MZXW1', 'MZXW8', 'MZ-XW', 'MZ=XW', 'A', 'MZXW6Y', 'MY=====', 'MY=======', 'MZ======', 'MZ'])->throws(InvalidArgumentException::class);

it('marks secret-bearing parameters as sensitive', function (string $class, string $method, string $param): void {
    $p = array_values(array_filter((new ReflectionMethod($class, $method))->getParameters(), fn (ReflectionParameter $x) => $x->getName() === $param));
    expect($p)->toHaveCount(1)
        ->and($p[0]->getAttributes(SensitiveParameter::class))->toHaveCount(1);
})->with([
    [Base32::class, 'encode', 'bytes'],
    [Base32::class, 'decode', 'text'],
    [Hefesto\TwoFactor\Encoding\Crockford::class, 'normalize', 'input'],
]);
```

`tests/Unit/CrockfordTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\TwoFactor\Encoding\Crockford;

it('normalizes case, separators and look-alike symbols', function (string $in, string $out): void {
    expect(Crockford::normalize($in))->toBe($out);
})->with([
    ['abcdef-0123-4567-89ab-cdef', 'ABCDEF0123456789ABCDEF'],
    ['ABCDEF 0123 4567 89AB CDEF', 'ABCDEF0123456789ABCDEF'],
    ['oOiIlL', '001111'],
]);

it('rejects symbols outside the Crockford alphabet', function (string $in): void {
    expect(Crockford::normalize($in))->toBeNull();
})->with(['ABCU', 'AB_C', 'ÁBC', '']);

it('draws random symbols only from the alphabet', function (): void {
    $s = Crockford::random(4000);
    expect(strlen($s))->toBe(4000)
        ->and(strspn($s, Crockford::ALPHABET))->toBe(4000)
        ->and(count(count_chars($s, 1)))->toBe(32);
});

it('refuses a non-positive length', function (): void {
    Crockford::random(0);
})->throws(InvalidArgumentException::class);
```

(La cadena vacía normaliza a `null`: un código vacío nunca es válido.)

Pasos: rojo (`--rojo 'vendor/bin/pest tests/Unit/Base32Test.php tests/Unit/CrockfordTest.php'`), código, verde con el
mismo comando → 0 fallos. En `README.md` («Design decisions»): Base32 sin relleno por defecto (formato de URI de
claves); el texto vacío normaliza a `null`; `I`/`L`→`1` y `O`→`0` (Crockford, spec §7.2).
Commit: `feat: Base32 RFC 4648 y normalización Crockford de códigos de recuperación` (incluye `README.md`).

## Verificación final

1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" mfa-oss-fase1 final '~/bin/carga-segura mfaoss-pest -- vendor/bin/pest'`
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" mfa-oss-fase1 final '~/bin/carga-segura mfaoss-stan -- vendor/bin/phpstan analyse --no-progress --memory-limit=1G'`
3. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" mfa-oss-fase1 final 'bats tools/cleanroom/tests/check-contamination.bats && composer validate --strict'`
4. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" mfa-oss-fase1 final '~/bin/carga-segura mfaoss-rtf -- red-team-fuzzer .'`
5. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" mfa-oss-fase1 final '~/bin/carga-segura mfaoss-upd -- universal-pattern-detector --with-semgrep .'`
6. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" mfa-oss-fase1 final 'gitleaks git --log-opts="89a8375..HEAD" --redact --no-banner .'`
7. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" mfa-oss-fase1 final 'test "$(git branch --show-current)" = feature/fase1 && test "$(git rev-list --count 89a8375..HEAD)" -ge 5 && test "$(git log --format=%s 89a8375..HEAD | grep -cE "^(feat|chore): ")" -ge 5 && ! git log --format=%B 89a8375..HEAD | grep -i -E "co-authored-by|generated with|claude|anthropic|minimax|sonnet|haiku|copilot|openai|codex" && ! git ls-files | grep -E "^(vendor/|composer\.lock|\.superpowers/)" && test -z "$(git status --porcelain)"'`

**Tarea 6 (arquitecto, después de la revisión):** completar en `CLEANROOM.md`, sección «Implementation»: el
implementador usado, el mirror (`https://repo.packagist.org`), el revisor, el commit de la spec (`89a8375`), el commit
de la implementación, y la salida y el código de salida del chequeo de contaminación en ese commit. Agregar también la
nota del chequeo de este plan como artefacto del lado sucio.

**Remoto (lo corre el arquitecto, no el constructor):** el chequeo de contaminación contra el paquete original
(sobre un export limpio del commit, sin `.superpowers/`, `vendor/` ni cachés: `d=$(mktemp -d) && git archive HEAD | tar -x -C "$d" && tools/cleanroom/check-contamination.sh ~/Dev/personal/hefesto-laravel-mfa "$d"` → sale 0) y la anotación del resultado en
`CLEANROOM.md` (sección de constancia). No hay CI remoto en esta fase: el repo no tiene workflows (van en la fase 2, con
la política de workflows de Hefesto: SHA fijados, permisos, timeout, concurrency y «CI listo»).

## Respuesta a la crítica, ronda 3 (6-dic)

1. Grep de `$code`: **corregido** (`[$]` literal).
2. Contaminación: **corregido**; se corre sobre `git archive HEAD`.
3. Lanzamiento: **incorporado**, con comando exacto, fecha mínima y nunca MiniMax.
4. Revisor de otra casa: **incorporado** (sonnet → Copilot 2; Codex → Claude).
5. `LICENSE` sin red: **corregido** con copia local verificada por SHA-256.
6. `shell_exec`: **eliminado**; las licencias son un comando de verificación.
7. `#[\SensitiveParameter]` en Base32 y Crockford: **incorporado**, con test de reflexión.
8. Clave vacía: **incorporado**, con test.
9. `$digits` en el constructor de `Totp`: **incorporado**, con test.
10. Criterios no comprobables: **reformulados**; lo que no se puede probar queda como indicación.
11. Ambigüedades menores: sin detalle concreto que corregir.

## Respuesta a la crítica de otra casa, ronda 4 (Copilot 2, 9-dic)

1. `050471` era el código **válido** a ese instante: **corregido**. Sale de los mal formados y entra como caso positivo;
   en su lugar va `05O471`, con una letra O.
2. `verificar.sh`: **incorporado** como excepción de ejecución, no de lectura.
3. Interfaz del chequeo: el script acepta `<original> [repo-root]` (`check-contamination.sh:11`); `CLEANROOM.md`
   describe el uso con un solo argumento, sobre la raíz del repo. El plan usa la forma de dos argumentos, que es la del
   script; la Tarea 6 alinea `CLEANROOM.md`.
4. Autodescubrimiento: el test de `extra.laravel.providers` comprueba los metadatos, y el del provider, que arranca.
   El descubrimiento real de Composer lo hace la aplicación anfitriona y se prueba en la fase 4, con una app de
   ejemplo. Testbench registra providers a mano por diseño.
5. CSPRNG: **incorporado** como comando con grep. La condición de los 32 símbolos no es inestable (≈1e-53).
6. Base32 canónico: **incorporado**. Largo con relleno, cantidad de `=` y bits sobrantes en 0, con 4 casos nuevos.

## Fuera de alcance (fases siguientes)

- Fase 2: configuración `config/two-factor.php` con validación de arranque (§10), migraciones (§11), `HasTwoFactor`,
  consumo atómico (§8), códigos de recuperación con Argon2id y búsqueda de tiempo constante (§7.2), código por correo con
  HMAC/HKDF (§7.3), CI de GitHub con la política de Hefesto. **Espera la respuesta de César a §16.1 (auditoría
  fail-closed).**
- Fase 3: el gate, sesiones, reautenticación, step-up, dispositivos recordados, corte de sesiones, break-glass (§5),
  throttling (§6), auditoría y eventos (§9).
- Fase 4: WebAuthn (§8 passkeys), endpoints y vistas Blade WCAG 2.2 AA (§12), README completo.
- Publicación en GitHub (la hace Brain con historial nuevo) y la decisión de abrirlo (César).

PLAN_LISTO
