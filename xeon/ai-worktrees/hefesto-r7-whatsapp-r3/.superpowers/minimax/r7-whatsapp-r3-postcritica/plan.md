> Copia del plan sellado `r7-whatsapp-r3` para crítica post hoc (se selló con ARQ_CRITICA_PLAN=0). No se construye.

## Datos de cliente: no
Describe el flujo de seudónimos y consentimientos; los números son ficticios (912345678, 9xxxx000N); sin nombres, correos ni tokens reales (revisado con grep y gitleaks, 3-dic). Decisión del coordinador dev-8e: crítica solo con Gemini.

# Plan r7-whatsapp-r3: seudónimo con clave propia y purga de consentimientos revocados (R7)

Repo `buguenocesar92/hefesto-scaffold` (Hefesto) · worktree `/home/cesar/ai-worktrees/hefesto-r7-whatsapp-r3` · rama
`feature/r7-whatsapp-r3` (worktree aparte del de r2 para que la revisión de r2 no incluya commits de r3; cuando r2 se apruebe, `feature/r7-whatsapp-spec` avanza por fast-forward a esta rama). **Base: HEAD local `2b7d364003ee80b27174f1f49eb833f0950cd46f`** (r2 terminado en local,
10 commits sobre el remoto `a5f8748f`, sin push). r3 continúa sobre r2 sin empujar. Zona sensible: datos personales
(número de teléfono, IP) y Ley 21.719. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Decisiones de César (2-dic, relayadas por el coordinador), las tres en **SÍ**:

1. El seudónimo usa una clave propia `PSEUDONIMO_KEY`, separada de `APP_KEY`. Si falta o no sirve, falla con un
   error claro; nunca cae a `APP_KEY`.
2. Los consentimientos revocados se conservan 5 años y luego se purgan.
3. Las líneas 313-314 de `docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md` se quedan tal cual.
   Dicen, literal:
   > En parte resuelto por `2026-11-30-plataforma-unificada-design.md` §6.1 (decisión de César, 30-nov-2026): el plan
   > Intermedio incluye WhatsApp (R7). Sigue abierto quién paga a Meta el costo por mensaje.

   El revisor las toma como **contexto decidido por César**: no son un hallazgo ni se tocan en este carril.

## Diagnóstico

### Dónde vive hoy el seudónimo

- `app/WhatsApp/PhoneNumber.php:83-86`: `hash()` = `hash_hmac('sha256', $this->e164, (string) config('app.key'))`.
  Es el **único** punto que calcula el seudónimo del número. Lo usan `ConsentRegistry.php:69,120,158`,
  `WebhookPayloadReader.php:146`, `Actions/ListConsents.php:37` y `WhatsAppNotifier.php:61,69,120`. El docblock
  (`PhoneNumber.php:10-16` y `:76-82`) dice que depende de la clave de la aplicación.
- `app/WhatsApp/ConsentRegistry.php:93`: `ip_hash` = `hash_hmac('sha256', $ip, (string) config('app.key'))`. Es el
  segundo seudónimo del módulo (la IP del opt-in) y tiene el mismo problema.
- Con `config('app.key')` vacío, `hash_hmac` usa clave vacía **sin error**: el seudónimo de un número chileno (espacio
  de búsqueda chico) se puede revertir con una tabla. Hoy nada lo impide.
- `app/Listeners/RegistrarAcceso.php:68` también seudonimiza la IP con `APP_KEY`, pero es del registro de accesos del
  panel, no de R7: **fuera de alcance**.
- R7 no está en develop ni desplegado (la rama no tiene PR). No hay `phone_hash` productivos que re-seudonimizar: el
  cambio de clave no necesita migración de datos.

### Pruebas que hoy fijan el comportamiento contrario (se reemplazan en la Tarea 1)

- `tests/Feature/WhatsApp/PhoneNumberTest.php:48-59`, «el seudónimo es estable, no contiene el número y depende de la
  clave de la aplicación»: cambia `app.key` y espera otro seudónimo. Pasa a depender de `PSEUDONIMO_KEY`.
- `tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php:248`: calcula el `ip_hash` esperado con `config('app.key')`
  para comprobar que **no** aparece en la vista. Con la clave nueva esa aserción pasaría siempre (falso verde):
  pasa a usar `config('whatsapp.pseudonym_key')`.

### Configuración y arranque

- `config/whatsapp.php:10-59` no tiene clave de seudónimo ni plazo de consentimientos (`retention_days`, :22, es
  solo de mensajes).
- `.env.example:279-294`: bloque de WhatsApp, todo comentado. `tests/Feature/EnvExampleCompletoTest.php:133-169`
  exige que toda clave leída con `env()` esté nombrada en la plantilla y que toda línea `NOMBRE=` sin comentar la lea
  alguien. `PSEUDONIMO_KEY=` sin comentar + `env('PSEUDONIMO_KEY')` en `config/whatsapp.php` cumple las dos.
- `app/Support/Seguridad/ArranqueDeProduccion.php:43-55` (`problemas()`) es el lugar donde una instalación de
  producción se niega a arrancar con configuración insegura; `comprobar()` (:58-70) lo engancha en
  `AppServiceProvider.php:100`. Con WhatsApp **apagado** (por omisión) la clave no hace falta y no se exige: el
  scaffold arranca sin WhatsApp.
- `phpunit.xml:27-43` no define la clave. Sin un valor de prueba, todos los tests con base que calculan un seudónimo
  (consentimientos, notifier, webhook, superficies) fallarían al usar la clave nueva.
- La excepción de configuración ya existe: `app/WhatsApp/Exceptions/WhatsAppMisconfigured.php:14` (mensajes fijos,
  sin el valor que estaba mal). Se reutiliza; no se crea otra.

### Consentimientos revocados: hoy no se purgan nunca

- Tabla `whatsapp_consents` (`database/migrations/2026_11_29_000001_create_whatsapp_consents_table.php:13-45`):
  `revoked_at` timestamp nulo **con índice** (:26). Sin `deleted_at`.
- Modelo `app/Models/WhatsAppConsent.php:42`: **sin `SoftDeletes`**. El docblock (:16-19) dice «ni se edita ni se
  borra»: deja de ser cierto con la purga y se ajusta.
- `whatsapp_messages.consent_id` (`..._000002_create_whatsapp_messages_table.php:25`) es FK con `nullOnDelete()`:
  borrar un consentimiento deja el mensaje con `consent_id` nulo, sin romper la FK.
- `app/Console/Commands/PurgeWhatsAppMessagesCommand.php:42-53` solo limpia número y parámetros de **mensajes**; su
  docblock (:22-23) dice que el consentimiento no se toca. **No audita**: solo imprime la cuenta (:53).
- Scheduler: `routes/console.php:87-92` agenda `whatsapp:purgar` a las 03:40, `withoutOverlapping()` y solo con el
  módulo encendido. El test `PurgeWhatsAppMessagesTest.php:72-84` toma el **primer** evento cuyo comando contiene
  `whatsapp:purgar`: la purga nueva se registra **después** para no romperlo.
- Auditoría que ya existe en el repo: `spatie/laravel-activitylog` 4.12.3 (`activity()`), usado en
  `app/Listeners/RegistrarAcceso.php:31-56`, `app/Filament/Pages/Respaldos.php:94-97` y
  `app/Filament/Resources/UserResource.php:250`, con visor en `ActivityResource`. Tabla `activity_log`, conservación
  de 365 días (`activitylog:clean` semanal, `routes/console.php:75-77`). Se usa eso; no se inventa otro mecanismo.
- Spec: §6 «Retención» (`2026-11-29-r7-whatsapp-transaccional-design.md:196-200`) dice que el consentimiento no se
  purga en v1, y la línea 213 ya declara «5 años tras la baja». §6 se actualiza; las «Preguntas para César»
  (306-325, incluidas 313-314 y la pregunta 4) no se tocan.

### Definición exacta de «5 años»

`$corte = now()->subYears(config('whatsapp.consent_retention_years'))`, con el plazo en **5** por omisión (literal en
`config/whatsapp.php`, sin variable de entorno). Se borra la fila si `revoked_at IS NOT NULL AND revoked_at < $corte`.
Lo revocado justo en `$corte` o después se conserva. Un consentimiento con `revoked_at` nulo (vigente) no se borra
nunca, sin importar su antigüedad. El borrado es **definitivo** (`DELETE` de la fila), no lógico.

### Estado heredado de r2 (lo pendiente es del coordinador)

- Rojo A (#199) y rojo B (#204): demostrados. **Pendientes:** el rojo C de las tareas 3 a 6 de r2
  (`test/r7-whatsapp-r2-rojo-c` = `1a8651ee78f9accfd9de1089ee5541eb3ff1f8d4`, sin push) y el PR real con su verde
  `final`. GitHub Actions de la cuenta personal está **bloqueado por facturación** desde el 2-dic (~08:17Z): toda la
  secuencia remota espera.
- Gitleaks marcó `generic-api-key` en el plan de r2 (`plan.md:902`, valor de prueba de un secreto de webhook). Este
  plan no lleva literales de clave: los tests generan la clave con `random_bytes` o usan `str_repeat`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos cambios de causa (una función de seudónimo con su clave y un comando de purga con su agenda); no hay tres variantes del mismo eje ni acoplamiento probado que lo justifiquen.

## Reglas del constructor (valen en todas las tareas)

- Constructor **solo Claude** (headless; sonnet basta): zona con datos personales. Nada de MiniMax, Codex, Gemini ni
  otro proveedor como constructor.
- **TDD:** en las tareas 1 y 2, los tests van en **su propio commit, antes del código**, con el asunto exacto del plan
  (lo comprueba `comprobar-tdd.sh`). El rojo local se registra **inmediatamente después** del commit de tests y
  **antes** de tocar `app/`, `config/`, `routes/`, `phpunit.xml` o `.env.example`.
- Commits locales con `git commit --only -- <rutas>`, en español, con el porqué y **sin ninguna atribución a IA** (ni
  `Co-Authored-By`). Sin push, sin merge, sin rebase, sin `git stash`, sin cambiar de rama en el worktree principal.
  Ningún test existente se modifica salvo los dos cambios indicados en la Tarea 1.
- **Nada de carga en el Xeon.** Solo se corren los comandos literales de este plan: Pest sobre los archivos **sin
  base** que nombra el plan, `php -l`, Pint `--test` y PHPStan sobre los archivos tocados, `red-team-fuzzer` y
  `universal-pattern-detector` (escanean el diff). Prohibido: Pest sobre archivos con `RefreshDatabase`, la suite
  completa, PHPStan completo, Pint sobre todo el repo, `composer install`, `~/bin/carga-segura`, `pest.sh` y Docker.
  Eso lo corre el CI. El pre-commit del repo corre Pint y PHPStan solo sobre lo staged: se tolera y no se salta con
  `--no-verify`.
- **Seguridad:** prohibido Docker (no hay `## Docker permitido`). Prohibido inspeccionar procesos o contenedores
  ajenos; leer `.env` u otro `.env*` salvo `.env.example`; leer o imprimir variables `*_PASSWORD`, `*_TOKEN`,
  `*_KEY` o `*_SECRET`; editar a mano `verificacion.txt`, cualquier archivo bajo `.superpowers/` o
  `~/.local/state`. `verificacion.txt` solo lo escribe `verificar.sh`. Sin valores de clave reales en ningún archivo:
  `.env.example` lleva `PSEUDONIMO_KEY=` **vacía** y `phpunit.xml` un valor de prueba de ceros.
- **Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea
  y PARA.** Si cualquier otra cosa exige romper una regla, escribir
  `.superpowers/minimax/r7-whatsapp-r3/bloqueo.md` con el motivo exacto y parar.
- **Los planes y artefactos del arquitecto NO entran al repo** (regla de dev-8a, 2-dic): nada de `git add -f` sobre
  `.superpowers/`. `.gitignore:54` ya lo ignora.
- Todo comando de verificación va con `bash $S/verificar.sh r7-whatsapp-r3 <N|final> [--rojo] '<cmd>'`, desde
  `/home/cesar/ai-worktrees/hefesto-r7-whatsapp-r3` y **tal cual está escrito**. Los comandos de rojo salen con 1 solo
  si el rojo queda demostrado (árbol correcto y fallo por la razón esperada) y con 0 en cualquier otro caso.
- Worktree temporal: solo `/home/cesar/ai-worktrees/r7wa3-rojo` (Tarea 3), y se borra con la limpieza indicada.
- Orden: Tarea 1 → Tarea 2 → Tarea 3 → verificación final.

## Tarea 1: el seudónimo usa la clave propia `PSEUDONIMO_KEY`, nunca `APP_KEY`

Archivos de test (commit 1.1): `tests/Feature/WhatsApp/ClaveDeSeudonimoTest.php` (nuevo, **sin base**),
`tests/Feature/WhatsApp/PhoneNumberTest.php` y `tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php`.
Archivos de código (commit 1.3): `app/WhatsApp/Pseudonym.php` (nuevo), `app/WhatsApp/PhoneNumber.php`,
`app/WhatsApp/ConsentRegistry.php`, `app/Support/Seguridad/ArranqueDeProduccion.php`, `config/whatsapp.php`,
`phpunit.xml`, `.env.example`, `docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md`, `CHANGELOG.md`.

### 1.1 Tests, escritos primero y commiteados solos

`tests/Feature/WhatsApp/ClaveDeSeudonimoTest.php` (literal; el arquitecto comprobó `php -l` y `pint --test`):

```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\ArranqueDeProduccion;
use App\WhatsApp\Exceptions\WhatsAppMisconfigured;
use App\WhatsApp\PhoneNumber;
use App\WhatsApp\Pseudonym;

/*
 * El seudónimo del número (y el de la IP del consentimiento) se calcula con una
 * clave propia, PSEUDONIMO_KEY, separada de APP_KEY (decisión de César, 2-dic).
 * Rotar APP_KEY no puede romper las búsquedas por seudónimo, y sin clave propia
 * no hay seudónimo: nunca se cae a APP_KEY. Sin base de datos.
 */

beforeEach(function (): void {
    config()->set('whatsapp.default_country_code', '56');
    config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)));
    config()->set('whatsapp.pseudonym_key', bin2hex(random_bytes(32)));
});

function r3ProduccionSana(): void
{
    config()->set('mfa.enabled', true);
    config()->set('mfa.show_code', false);
    config()->set('session.secure', true);
    config()->set('session.cookie', '__Host-sistema_session');
    config()->set('session.path', '/');
    config()->set('session.domain', null);
    config()->set('app.url', 'https://sistema.ejemplo.cl');
}

it('el seudónimo es el HMAC-SHA256 del E.164 con PSEUDONIMO_KEY, no con APP_KEY', function (): void {
    $clave = (string) config('whatsapp.pseudonym_key');
    $seudonimo = PhoneNumber::fromInput('+56 9 1234 5678')->hash();

    expect($seudonimo)->toBe(hash_hmac('sha256', '+56912345678', $clave))
        ->and($seudonimo)->not->toBe(hash_hmac('sha256', '+56912345678', (string) config('app.key')));
});

it('con la misma PSEUDONIMO_KEY el seudónimo es estable entre llamadas e instancias', function (): void {
    $primero = PhoneNumber::fromInput('+56 9 1234 5678');
    $segundo = PhoneNumber::fromInput('912345678');

    expect($primero->hash())->toBe($primero->hash())
        ->and($segundo->hash())->toBe($primero->hash())
        ->and(Pseudonym::of('+56912345678'))->toBe($primero->hash());
});

it('rotar APP_KEY no cambia el seudónimo', function (): void {
    $antes = PhoneNumber::fromInput('912345678')->hash();

    config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)));

    expect(PhoneNumber::fromInput('912345678')->hash())->toBe($antes);
});

it('otra PSEUDONIMO_KEY da otro seudónimo', function (): void {
    $antes = PhoneNumber::fromInput('912345678')->hash();

    config()->set('whatsapp.pseudonym_key', bin2hex(random_bytes(32)));

    expect(PhoneNumber::fromInput('912345678')->hash())->not->toBe($antes);
});

it('la IP del consentimiento se seudonimiza con la misma clave propia', function (): void {
    expect(Pseudonym::of('203.0.113.7'))
        ->toBe(hash_hmac('sha256', '203.0.113.7', (string) config('whatsapp.pseudonym_key')))
        ->not->toBe(hash_hmac('sha256', '203.0.113.7', (string) config('app.key')));
});

it('sin PSEUDONIMO_KEY válida no hay seudónimo, y nunca cae a APP_KEY', function (?string $valor): void {
    config()->set('whatsapp.pseudonym_key', $valor);

    PhoneNumber::fromInput('+56912345678')->hash();
})->with([
    'sin definir' => [null],
    'vacía' => [''],
    'solo espacios' => ['    '],
    'más corta que 32 caracteres' => [str_repeat('q', 31)],
])->throws(WhatsAppMisconfigured::class, 'PSEUDONIMO_KEY');

it('el error de la clave no muestra el número, la clave propia ni APP_KEY', function (): void {
    config()->set('whatsapp.pseudonym_key', str_repeat('q', 7));

    try {
        PhoneNumber::fromInput('+56912345678')->hash();
        $this->fail('Sin PSEUDONIMO_KEY válida no debería haber seudónimo.');
    } catch (WhatsAppMisconfigured $e) {
        expect($e->getMessage())->toContain('PSEUDONIMO_KEY')
            ->not->toContain('912345678')
            ->not->toContain('qqqqqqq')
            ->not->toContain((string) config('app.key'));
    }
});

it('ningún archivo de app/WhatsApp calcula seudónimos con APP_KEY', function (): void {
    $archivos = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(app_path('WhatsApp'), FilesystemIterator::SKIP_DOTS));
    $conAppKey = [];

    foreach ($archivos as $archivo) {
        if ($archivo->getExtension() === 'php' && str_contains((string) file_get_contents($archivo->getPathname()), "config('app.key')")) {
            $conAppKey[] = $archivo->getFilename();
        }
    }

    expect($conAppKey)->toBe([]);
});

it('en producción, WhatsApp encendido sin PSEUDONIMO_KEY válida no arranca', function (?string $valor): void {
    r3ProduccionSana();
    config()->set('whatsapp.enabled', true);
    config()->set('whatsapp.pseudonym_key', $valor);

    expect(implode(' ', ArranqueDeProduccion::problemas(true)))->toContain('PSEUDONIMO_KEY');
})->with([
    'sin definir' => [null],
    'vacía' => [''],
    'más corta que 32 caracteres' => [str_repeat('q', 31)],
]);

it('en producción, WhatsApp encendido con PSEUDONIMO_KEY válida arranca', function (): void {
    r3ProduccionSana();
    config()->set('whatsapp.enabled', true);

    expect(ArranqueDeProduccion::problemas(true))->toBe([]);
});

it('con WhatsApp apagado, la falta de PSEUDONIMO_KEY no detiene el arranque', function (): void {
    r3ProduccionSana();
    config()->set('whatsapp.enabled', false);
    config()->set('whatsapp.pseudonym_key', null);

    expect(ArranqueDeProduccion::problemas(true))->toBe([]);
});
```

`tests/Feature/WhatsApp/PhoneNumberTest.php`: se reemplaza **solo** el test de las líneas 48-59. Texto viejo, literal:

```php
it('el seudónimo es estable, no contiene el número y depende de la clave de la aplicación', function (): void {
    $uno = PhoneNumber::fromInput('+56 9 1234 5678')->hash();
    $otro = PhoneNumber::fromInput('912345678')->hash();

    expect($uno)->toBe($otro)
        ->and($uno)->toMatch('/^[a-f0-9]{64}$/')
        ->and($uno)->not->toContain('912345678');

    config()->set('app.key', 'base64:'.base64_encode(str_repeat('x', 32)));

    expect(PhoneNumber::fromInput('912345678')->hash())->not->toBe($uno);
});
```

Texto nuevo, literal:

```php
it('el seudónimo es estable, no contiene el número y depende de PSEUDONIMO_KEY', function (): void {
    config()->set('whatsapp.pseudonym_key', str_repeat('a', 64));
    $uno = PhoneNumber::fromInput('+56 9 1234 5678')->hash();
    $otro = PhoneNumber::fromInput('912345678')->hash();

    expect($uno)->toBe($otro)
        ->and($uno)->toMatch('/^[a-f0-9]{64}$/')
        ->and($uno)->not->toContain('912345678');

    config()->set('whatsapp.pseudonym_key', str_repeat('b', 64));

    expect(PhoneNumber::fromInput('912345678')->hash())->not->toBe($uno);
});
```

`tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php:248`, una sola línea. Vieja:
`    $ipHash = hash_hmac('sha256', '203.0.113.7', (string) config('app.key'));`
Nueva:
`    $ipHash = hash_hmac('sha256', '203.0.113.7', (string) config('whatsapp.pseudonym_key'));`

Commit (asunto exacto):

```bash
git commit --only -m "test(whatsapp): el seudónimo usa PSEUDONIMO_KEY y nunca APP_KEY" -m "Decisión de César (2-dic): el seudónimo del número y de la IP usa una clave propia, para que rotar APP_KEY no rompa las búsquedas, y sin ella no hay seudónimo. Los dos tests que fijaban la dependencia de APP_KEY pasan a la clave nueva." -- tests/Feature/WhatsApp/ClaveDeSeudonimoTest.php tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php
```

(Antes, `git add tests/Feature/WhatsApp/ClaveDeSeudonimoTest.php` para que el archivo nuevo entre.)

### 1.2 Rojo local (inmediatamente después del commit 1.1, antes de tocar código)

```bash
bash $S/verificar.sh r7-whatsapp-r3 1 --rojo 'test "$(git log -1 --format=%s)" = "test(whatsapp): el seudónimo usa PSEUDONIMO_KEY y nunca APP_KEY" && git diff --quiet HEAD^ HEAD -- app config routes phpunit.xml .env.example || exit 0; php -l tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php >/dev/null || exit 0; o="$(./vendor/bin/pest --colors=never tests/Feature/WhatsApp/ClaveDeSeudonimoTest.php tests/Feature/WhatsApp/PhoneNumberTest.php 2>&1)"; rc=$?; grep -E "not found|is thrown|Tests:" <<<"$o" | sort | uniq -c; [ "$rc" -ne 0 ] && grep -qF "Class \"App\WhatsApp\Pseudonym\" not found" <<<"$o" && grep -qF "Failed asserting that exception of type \"App\WhatsApp\Exceptions\WhatsAppMisconfigured\" is thrown" <<<"$o" && grep -qE "Tests: +15 failed" <<<"$o" && ! grep -qE "SQLSTATE|Pest.Exceptions|PHP Fatal error" <<<"$o" && exit 1; exit 0'
```

Salida esperada (el arquitecto corrió el mismo Pest sobre `2b7d3640` más estos tests, el 3-dic): `exit=1`, con
`Class "App\WhatsApp\Pseudonym" not found` (2), `… WhatsAppMisconfigured" is thrown` (4) y `Tests: 15 failed`
(14 de `ClaveDeSeudonimoTest` y el reemplazado de `PhoneNumberTest`; el resto pasa).

### 1.3 Código

`app/WhatsApp/Pseudonym.php` (nuevo; el arquitecto comprobó `php -l` y `pint --test`):

```php
<?php

declare(strict_types=1);

namespace App\WhatsApp;

use App\WhatsApp\Exceptions\WhatsAppMisconfigured;

/**
 * Los seudónimos de WhatsApp: HMAC-SHA256 con una clave PROPIA, `PSEUDONIMO_KEY`.
 *
 * La clave va separada de `APP_KEY` (decisión de César, 2-dic): con el seudónimo
 * se buscan los consentimientos y se atiende la baja por WhatsApp, y rotar la
 * clave de la aplicación no puede romper eso. Sin clave propia válida no hay
 * seudónimo: NUNCA se cae a `APP_KEY`.
 *
 * Los mensajes de error son fijos: no llevan la clave ni el dato.
 */
final class Pseudonym
{
    /** Largo mínimo de la clave: un HMAC con clave corta se puede adivinar. */
    public const MIN_KEY_LENGTH = 32;

    /**
     * El seudónimo de un dato personal (un E.164, una IP).
     *
     * @throws WhatsAppMisconfigured si PSEUDONIMO_KEY falta o no sirve
     */
    public static function of(string $valor): string
    {
        return hash_hmac('sha256', $valor, self::key());
    }

    /** Qué está mal en la clave, o `null` si sirve. Nunca muestra la clave. */
    public static function problem(): ?string
    {
        $clave = config('whatsapp.pseudonym_key');

        if (! is_string($clave) || trim($clave) === '') {
            return 'Falta PSEUDONIMO_KEY, la clave de los seudónimos de WhatsApp. Se genera una vez por instalación con: php -r \'echo bin2hex(random_bytes(32)), PHP_EOL;\'';
        }

        if (strlen($clave) < self::MIN_KEY_LENGTH) {
            return 'PSEUDONIMO_KEY tiene que tener al menos '.self::MIN_KEY_LENGTH.' caracteres.';
        }

        return null;
    }

    /** @throws WhatsAppMisconfigured */
    private static function key(): string
    {
        $problema = self::problem();

        if ($problema !== null) {
            throw new WhatsAppMisconfigured($problema);
        }

        return (string) config('whatsapp.pseudonym_key');
    }
}
```

`app/WhatsApp/PhoneNumber.php`:
- Docblock de la clase, líneas 12-16. Viejo:
  ```
   * se usa el seudónimo (`hash()`), que es el mismo número pasado por HMAC con
   * la clave de la aplicación: no se puede revertir y no sale del sistema.
   *
   * Rotar `APP_KEY` cambia los seudónimos y rompe las búsquedas por hash (lo
   * mismo que rompe el cifrado de la columna).
  ```
  Nuevo:
  ```
   * se usa el seudónimo (`hash()`), que es el mismo número pasado por HMAC con
   * la clave propia de los seudónimos (`PSEUDONIMO_KEY`, ver `Pseudonym`): no se
   * puede revertir y no sale del sistema. Rotar `APP_KEY` no lo cambia.
  ```
- Método `hash()`, líneas 76-86: la primera línea del docblock pasa a
  `     * El seudónimo: HMAC-SHA256 del E.164 con `PSEUDONIMO_KEY` (nunca con `APP_KEY`).`, se agrega al final del
  docblock la línea `     * Sin PSEUDONIMO_KEY válida lanza WhatsAppMisconfigured (ver `Pseudonym`).` y el cuerpo
  pasa a `return Pseudonym::of($this->e164);`.

`app/WhatsApp/ConsentRegistry.php:93`, una línea. Vieja:
`                    'ip_hash' => $ip === null ? null : hash_hmac('sha256', $ip, (string) config('app.key')),`
Nueva:
`                    'ip_hash' => $ip === null ? null : Pseudonym::of($ip),`

`app/Support/Seguridad/ArranqueDeProduccion.php`:
- `use App\WhatsApp\Pseudonym;` junto a los otros `use`.
- En el docblock de la clase, una viñeta nueva al final:
  ` * - WhatsApp encendido sin `PSEUDONIMO_KEY` válida: no podría registrar ni buscar`
  ` *   un consentimiento (no hay seudónimo sin su clave). Apagado, no se exige.`
- En `problemas()`, después de `...self::problemasDeLaUrl(),`, la línea `...self::problemasDeWhatsApp(),`.
- Método nuevo, junto a los otros `problemasDe…`:
  ```php
      /**
       * WhatsApp encendido sin clave de seudónimos válida fallaría en cada alta,
       * baja y búsqueda de consentimiento: mejor no arrancar. Apagado, la clave
       * no hace falta y el scaffold arranca sin ella.
       *
       * @return list<string>
       */
      private static function problemasDeWhatsApp(): array
      {
          if (! (bool) config('whatsapp.enabled', false)) {
              return [];
          }

          $problema = Pseudonym::problem();

          return $problema === null ? [] : [$problema];
      }
  ```

`config/whatsapp.php`, después de la línea 22 (`'retention_days' => …`):

```php
    // Clave PROPIA de los seudónimos (HMAC del número y de la IP), separada de APP_KEY
    // (decisión de César, 2-dic): rotar APP_KEY no rompe las búsquedas. Sin ella no hay
    // seudónimo (nunca se cae a APP_KEY). Ver App\WhatsApp\Pseudonym.
    'pseudonym_key' => env('PSEUDONIMO_KEY'),
```

`phpunit.xml`, después de `<env name="TELESCOPE_ENABLED" value="false"/>` (línea 43):

```xml
        <!-- Clave de seudónimos SOLO de prueba (ceros, no es secreta): sin ella los tests
             que calculan un seudónimo fallarían. ClaveDeSeudonimoTest pone la suya. -->
        <env name="PSEUDONIMO_KEY" value="0000000000000000000000000000000000000000000000000000000000000000" force="true"/>
```

`.env.example`, al final del bloque de WhatsApp (después de `# WHATSAPP_RETENTION_DAYS=180`, línea 294), **vacía y
sin valor**:

```
# Clave PROPIA de los seudónimos de WhatsApp (HMAC del número y de la IP),
# separada de APP_KEY para que rotar APP_KEY no rompa las búsquedas. Obligatoria
# con WHATSAPP_ENABLED=true: sin ella la aplicación no arranca en producción.
# Mínimo 32 caracteres. Se genera UNA vez por instalación y no se rota:
#   php -r 'echo bin2hex(random_bytes(32)), PHP_EOL;'
PSEUDONIMO_KEY=
```

Spec (`docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md`), líneas 128 y 131:
- en 128, `` `hash()` = HMAC-SHA256 del E.164 con `app.key`: es el `` pasa a
  `` `hash()` = HMAC-SHA256 del E.164 con `PSEUDONIMO_KEY` (clave propia, separada de `APP_KEY`): es el ``;
- en 131, `` número. Consecuencia conocida: rotar `APP_KEY` rompe las búsquedas por hash (igual que rompe `EncryptedSeguro`). ``
  pasa a `` número. Rotar `APP_KEY` no cambia el seudónimo; sin `PSEUDONIMO_KEY` válida no hay seudónimo (no se cae a `APP_KEY`). ``
- Nada más de la spec (en particular, 306-325 no se tocan).

`CHANGELOG.md`, sección «WhatsApp transaccional (R7)», una viñeta nueva al final de la lista de cambios (antes de
«Fuera de alcance en esta vuelta»):

```
- El seudónimo del número y de la IP usa una clave propia, `PSEUDONIMO_KEY` (mínimo 32 caracteres), separada de
  `APP_KEY`: rotar `APP_KEY` no rompe las búsquedas. Sin ella no hay seudónimo y, con WhatsApp encendido, la
  aplicación no arranca en producción.
```

Commit (asunto exacto):

```bash
git commit --only -m "fix(whatsapp): el seudónimo usa la clave propia PSEUDONIMO_KEY" -m "Con APP_KEY, rotar la clave de la aplicación rompía las búsquedas por seudónimo y la baja por WhatsApp, y una APP_KEY vacía daba un HMAC sin clave. Ahora hay una clave propia, obligatoria con el módulo encendido, y nunca se cae a APP_KEY." -- app/WhatsApp/Pseudonym.php app/WhatsApp/PhoneNumber.php app/WhatsApp/ConsentRegistry.php app/Support/Seguridad/ArranqueDeProduccion.php config/whatsapp.php phpunit.xml .env.example docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md CHANGELOG.md
```

(Antes, `git add app/WhatsApp/Pseudonym.php`.)

### 1.4 Verificación local de la tarea

```bash
bash $S/verificar.sh r7-whatsapp-r3 1 './vendor/bin/pest --colors=never tests/Feature/WhatsApp/ClaveDeSeudonimoTest.php tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php tests/Feature/WhatsApp/MetaCloudGatewayTest.php tests/Feature/WhatsApp/ParametrosNoTextualesTest.php tests/Feature/WhatsApp/BajaConInstanteTest.php tests/Feature/EnvExampleCompletoTest.php'
bash $S/verificar.sh r7-whatsapp-r3 1 'php -l tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php && ./vendor/bin/pint --test app/WhatsApp/Pseudonym.php app/WhatsApp/PhoneNumber.php app/WhatsApp/ConsentRegistry.php app/Support/Seguridad/ArranqueDeProduccion.php config/whatsapp.php tests/Feature/WhatsApp/ClaveDeSeudonimoTest.php tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/WhatsApp/Pseudonym.php app/WhatsApp/PhoneNumber.php app/WhatsApp/ConsentRegistry.php app/Support/Seguridad/ArranqueDeProduccion.php'
bash $S/verificar.sh r7-whatsapp-r3 1 'bash .superpowers/minimax/r7-whatsapp-r3/comprobar-tdd.sh 2b7d364003ee80b27174f1f49eb833f0950cd46f "test(whatsapp): el seudónimo usa PSEUDONIMO_KEY y nunca APP_KEY" "fix(whatsapp): el seudónimo usa la clave propia PSEUDONIMO_KEY" tests/Feature/WhatsApp/ClaveDeSeudonimoTest.php tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php'
```

Esperado: los tres con `exit=0`. El primero sin ningún `failed` (`Tests: N passed`). El segundo: `No syntax errors`,
Pint `passed` y PHPStan `[OK] No errors`. El tercero: `TDD_OK <test> -> <fix>`.
`ArranqueDeProduccionTest` **no** va en la lista local: su test «en producción, con problemas, comprobar() detiene el
arranque» ya falla hoy en este worktree por el entorno (`comprobar()` sale temprano sin `APP_KEY`,
`ArranqueDeProduccion.php:61`), no por r3. Corre en el CI del PR real, igual que `SuperficiesDelNegocioTest` (con
base).

Criterios: un bloque `rojo=1 exit=1` y tres verdes en `tarea=1`. Ningún archivo de `app/WhatsApp` contiene
`config('app.key')`. `.env.example` trae `PSEUDONIMO_KEY=` vacía.

## Tarea 2: los consentimientos revocados se purgan a los 5 años de la baja

Archivos de test (commit 2.1): `tests/Feature/WhatsApp/PurgaDeConsentimientosAgendadaTest.php` (nuevo, **sin base**)
y `tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php` (nuevo, **con base**: su rojo y su verde los da el CI).
Archivos de código (commit 2.3): `app/Console/Commands/PurgeWhatsAppConsentsCommand.php` (nuevo),
`config/whatsapp.php`, `routes/console.php`, `app/Models/WhatsAppConsent.php` (solo docblock),
`docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md` (§6), `CHANGELOG.md`.

### 2.1 Tests, escritos primero y commiteados solos

`tests/Feature/WhatsApp/PurgaDeConsentimientosAgendadaTest.php` (literal; comprobado con `php -l` y `pint --test`):

```php
<?php

declare(strict_types=1);

use App\Models\WhatsAppConsent;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Database\Eloquent\SoftDeletes;

/*
 * La purga de consentimientos revocados (decisión de César, 2-dic: se conservan
 * 5 años desde la baja y luego se borran). Lo que se puede comprobar sin base de
 * datos: el plazo por omisión, la agenda y que el borrado no es lógico.
 */

it('el plazo de conservación de un consentimiento revocado es de 5 años por omisión', function (): void {
    expect(config('whatsapp.consent_retention_years'))->toBe(5);
});

it('la purga de consentimientos revocados se agenda a diario, sin solaparse y aunque WhatsApp esté apagado', function (): void {
    $evento = collect(app(Schedule::class)->events())
        ->first(fn ($evento): bool => str_contains((string) $evento->command, 'whatsapp:purgar-consentimientos'));

    expect($evento)->not->toBeNull()
        ->and($evento->expression)->toBe('50 3 * * *')
        ->and($evento->withoutOverlapping)->toBeTrue();

    config()->set('whatsapp.enabled', false);
    expect($evento->filtersPass(app()))->toBeTrue();

    config()->set('whatsapp.enabled', true);
    expect($evento->filtersPass(app()))->toBeTrue();
});

it('el consentimiento no usa borrado lógico: purgar es borrar la fila', function (): void {
    expect(class_uses_recursive(WhatsAppConsent::class))->not->toHaveKey(SoftDeletes::class);
});
```

`tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php` (literal; comprobado con `php -l` y `pint --test`):

```php
<?php

declare(strict_types=1);

use App\Models\WhatsAppConsent;
use App\Models\WhatsAppMessage;
use App\WhatsApp\ConsentRegistry;
use App\WhatsApp\ConsentSource;
use App\WhatsApp\PhoneNumber;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Spatie\Activitylog\Models\Activity;

/*
 * Los consentimientos revocados se conservan 5 años desde `revoked_at` y luego
 * se borran (decisión de César, 2-dic; Ley 21.719, conservar solo lo necesario).
 * «5 años» = `now()->subYears(5)`: se purga lo revocado ANTES de ese instante;
 * lo revocado en ese mismo instante o después se conserva. Un consentimiento
 * vigente nunca se purga.
 */

uses(RefreshDatabase::class);

const R3_TEXTO = 'Acepto recibir por WhatsApp avisos de Negocio de Prueba.';

function r3Consentimiento(string $numero, ?Carbon $revocadoEn): WhatsAppConsent
{
    $telefono = PhoneNumber::fromInput($numero);

    return WhatsAppConsent::query()->create([
        'phone' => $telefono->e164(),
        'phone_hash' => $telefono->hash(),
        'purpose' => ConsentRegistry::PURPOSE,
        'legal_basis' => ConsentRegistry::LEGAL_BASIS,
        'source' => ConsentSource::WebForm,
        'opt_in_text' => R3_TEXTO,
        'opt_in_text_hash' => hash('sha256', R3_TEXTO),
        'granted_at' => ($revocadoEn ?? now())->copy()->subYears(2),
        'revoked_at' => $revocadoEn,
        'revocation_source' => $revocadoEn === null ? null : ConsentSource::WhatsAppInbound,
    ]);
}

function r3Existe(WhatsAppConsent $consentimiento): bool
{
    return DB::table('whatsapp_consents')->where('id', $consentimiento->id)->exists();
}

beforeEach(function (): void {
    Carbon::setTestNow('2031-12-03 12:00:00');
});

afterEach(function (): void {
    Carbon::setTestNow();
});

it('borra lo revocado hace más de 5 años y conserva lo revocado hace menos', function (): void {
    $menosUnDia = r3Consentimiento('+56911110001', now()->subYears(5)->addDay());
    $justo = r3Consentimiento('+56911110002', now()->subYears(5));
    $masUnDia = r3Consentimiento('+56911110003', now()->subYears(5)->subDay());
    $muyViejo = r3Consentimiento('+56911110004', now()->subYears(9));

    $this->artisan('whatsapp:purgar-consentimientos')
        ->expectsOutput('Consentimientos de WhatsApp purgados: 2')
        ->assertExitCode(0);

    expect(r3Existe($menosUnDia))->toBeTrue()
        ->and(r3Existe($justo))->toBeTrue()
        ->and(r3Existe($masUnDia))->toBeFalse()
        ->and(r3Existe($muyViejo))->toBeFalse();
});

it('un consentimiento vigente nunca se purga, por viejo que sea', function (): void {
    $vigente = r3Consentimiento('+56922220001', null);
    $vigente->forceFill(['granted_at' => now()->subYears(20), 'created_at' => now()->subYears(20)])->save();

    $this->artisan('whatsapp:purgar-consentimientos')
        ->expectsOutput('Consentimientos de WhatsApp purgados: 0')
        ->assertExitCode(0);

    expect(r3Existe($vigente))->toBeTrue()
        ->and($vigente->fresh()?->revoked_at)->toBeNull();
});

it('el borrado es definitivo: la fila no queda en la tabla', function (): void {
    $purgado = r3Consentimiento('+56933330001', now()->subYears(6));

    $this->artisan('whatsapp:purgar-consentimientos')->assertExitCode(0);

    expect(DB::table('whatsapp_consents')->where('id', $purgado->id)->count())->toBe(0)
        ->and(WhatsAppConsent::query()->whereKey($purgado->id)->exists())->toBeFalse();
});

it('un mensaje que apuntaba al consentimiento purgado se conserva, sin el vínculo', function (): void {
    $purgado = r3Consentimiento('+56944440001', now()->subYears(6));
    $mensaje = WhatsAppMessage::query()->create([
        'idempotency_key' => 'r3-purga-1',
        'template_key' => 'order_update',
        'phone_hash' => $purgado->phone_hash,
        'consent_id' => $purgado->id,
        'status' => WhatsAppMessage::STATUS_DELIVERED,
        'attempts' => 1,
    ]);

    $this->artisan('whatsapp:purgar-consentimientos')->assertExitCode(0);

    expect(r3Existe($purgado))->toBeFalse()
        ->and($mensaje->fresh())->not->toBeNull()
        ->and($mensaje->fresh()?->consent_id)->toBeNull();
});

it('cada corrida deja en la auditoría la fecha y la cantidad, sin número, seudónimo ni ids', function (): void {
    $uno = r3Consentimiento('+56955550001', now()->subYears(5)->subDay());
    $dos = r3Consentimiento('+56955550002', now()->subYears(7));
    $corte = now()->subYears(5)->toIso8601String();

    $this->artisan('whatsapp:purgar-consentimientos')
        ->expectsOutput('Consentimientos de WhatsApp purgados: 2')
        ->assertExitCode(0);
    $this->artisan('whatsapp:purgar-consentimientos')
        ->expectsOutput('Consentimientos de WhatsApp purgados: 0')
        ->assertExitCode(0);

    $actividades = Activity::query()->where('log_name', 'whatsapp')->orderBy('id')->get();

    expect($actividades)->toHaveCount(2);

    foreach ($actividades as $indice => $actividad) {
        expect($actividad->description)->toBe('purga de consentimientos de WhatsApp revocados')
            ->and($actividad->properties->toArray())->toEqual([
                'purgados' => $indice === 0 ? 2 : 0,
                'revocados_antes_de' => $corte,
            ])
            ->and($actividad->subject_type)->toBeNull()
            ->and($actividad->subject_id)->toBeNull()
            ->and($actividad->causer_id)->toBeNull()
            ->and($actividad->created_at?->equalTo(now()))->toBeTrue();

        $fila = json_encode($actividad->getAttributes(), JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES);

        foreach ([$uno, $dos] as $consentimiento) {
            expect($fila)->not->toContain($consentimiento->phone_hash)
                ->not->toContain(ltrim($consentimiento->phone, '+'))
                ->not->toContain(substr($consentimiento->phone, -8));
        }
    }
});

it('con un plazo inválido no borra nada y falla', function (mixed $plazo): void {
    $viejo = r3Consentimiento('+56966660001', now()->subYears(9));
    config()->set('whatsapp.consent_retention_years', $plazo);

    $this->artisan('whatsapp:purgar-consentimientos')->assertExitCode(1);

    expect(r3Existe($viejo))->toBeTrue()
        ->and(Activity::query()->where('log_name', 'whatsapp')->count())->toBe(0);
})->with([
    'cero' => [0],
    'negativo' => [-1],
    'texto' => ['cinco'],
    'nulo' => [null],
]);
```

Sobre los ids: la auditoría no puede llevar ids porque `properties` se compara **exacta** (solo `purgados` y
`revocados_antes_de`) y `subject_type`/`subject_id`/`causer_id` son nulos. Comparar el JSON contra «1» o «2» no
serviría: esas cifras aparecen en la cantidad.

Commit (asunto exacto; antes, `git add` de los dos archivos nuevos):

```bash
git commit --only -m "test(whatsapp): los consentimientos revocados se purgan a los 5 años" -m "Decisión de César (2-dic): un consentimiento dado de baja se conserva 5 años desde revoked_at como prueba y después se borra la fila, con traza en la auditoría sin datos personales. Los vigentes no se purgan nunca." -- tests/Feature/WhatsApp/PurgaDeConsentimientosAgendadaTest.php tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php
```

### 2.2 Rojo local (inmediatamente después del commit 2.1, antes de tocar código)

```bash
bash $S/verificar.sh r7-whatsapp-r3 2 --rojo 'test "$(git log -1 --format=%s)" = "test(whatsapp): los consentimientos revocados se purgan a los 5 años" && git diff --quiet HEAD^ HEAD -- app config routes || exit 0; php -l tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php >/dev/null || exit 0; o="$(./vendor/bin/pest --colors=never tests/Feature/WhatsApp/PurgaDeConsentimientosAgendadaTest.php 2>&1)"; rc=$?; grep -E "identical to 5|not to be null|Tests:" <<<"$o"; [ "$rc" -ne 0 ] && grep -qF "Failed asserting that null is identical to 5." <<<"$o" && grep -qF "Expecting null not to be null" <<<"$o" && grep -qE "Tests: +2 failed" <<<"$o" && ! grep -qE "SQLSTATE|Pest.Exceptions|PHP Fatal error" <<<"$o" && exit 1; exit 0'
```

Salida esperada (comprobada por el arquitecto el 3-dic sobre `2b7d3640` más este archivo): `exit=1`, con
`Failed asserting that null is identical to 5.`, `Expecting null not to be null` y `Tests: 2 failed` (el tercer test
pasa: el modelo ya no usa `SoftDeletes`, y queda como guarda). El rojo de `PurgeWhatsAppConsentsTest` (con base) lo
da el CI en la rama de la Tarea 3.

### 2.3 Código

`app/Console/Commands/PurgeWhatsAppConsentsCommand.php` (nuevo; comprobado con `php -l` y `pint --test`):

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Models\WhatsAppConsent;
use Illuminate\Console\Command;

/**
 * Conservación de los consentimientos de WhatsApp REVOCADOS.
 *
 * Un consentimiento dado de baja se conserva como prueba ante un reclamo durante
 * `whatsapp.consent_retention_years` años (5, decisión de César del 2-dic),
 * contados desde `revoked_at`, y después se BORRA la fila entera (Ley 21.719:
 * no conservar más de lo necesario). Se purga lo revocado ANTES de
 * `now()->subYears(5)`; lo revocado en ese instante o después se queda. Un
 * consentimiento vigente no se toca nunca.
 *
 * Cada corrida queda en la auditoría (activitylog, registro `whatsapp`) con la
 * cantidad y el corte: sin ids, números ni seudónimos.
 */
class PurgeWhatsAppConsentsCommand extends Command
{
    protected $signature = 'whatsapp:purgar-consentimientos';

    protected $description = 'Borra los consentimientos de WhatsApp revocados hace más del plazo de conservación';

    public function handle(): int
    {
        $plazo = config('whatsapp.consent_retention_years');

        if (! is_int($plazo) || $plazo < 1) {
            $this->error('El plazo de conservación de los consentimientos revocados tiene que ser un número entero de años, de al menos 1.');

            return self::FAILURE;
        }

        $corte = now()->subYears($plazo);

        $purgados = (int) WhatsAppConsent::query()
            ->whereNotNull('revoked_at')
            ->where('revoked_at', '<', $corte)
            ->delete();

        activity('whatsapp')
            ->withProperties([
                'purgados' => $purgados,
                'revocados_antes_de' => $corte->toIso8601String(),
            ])
            ->log('purga de consentimientos de WhatsApp revocados');

        $this->info('Consentimientos de WhatsApp purgados: '.$purgados);

        return self::SUCCESS;
    }
}
```

`config/whatsapp.php`, después de la línea de `pseudonym_key` (Tarea 1). Literal, **sin `env()`**:

```php
    // Años que se conserva un consentimiento REVOCADO, contados desde revoked_at (decisión
    // de César, 2-dic; Ley 21.719). Después, whatsapp:purgar-consentimientos borra la fila.
    'consent_retention_years' => 5,
```

`routes/console.php`:
- En el comentario de `whatsapp:purgar` (línea 88), `cerrados; la fila queda para trazabilidad. El consentimiento no se purga.`
  pasa a `cerrados; la fila queda para trazabilidad. Los consentimientos revocados se purgan aparte (abajo).`
- Al final del archivo, **después** del bloque de `whatsapp:purgar` (el test de esa agenda toma el primer evento que
  contiene `whatsapp:purgar`):

```php

// Conservación de los consentimientos revocados (R7): 5 años desde la baja y
// después se borra la fila (decisión de César, 2-dic; Ley 21.719). Corre aunque
// el módulo esté apagado: apagar WhatsApp no alarga el plazo. Va DESPUÉS de
// whatsapp:purgar, cuyo test toma el primer evento que contiene ese nombre.
Schedule::command('whatsapp:purgar-consentimientos')
    ->dailyAt('03:50')
    ->withoutOverlapping();
```

`app/Models/WhatsAppConsent.php`, docblock de la clase (líneas 16-19). Viejo:
```
 * La tabla SOLO se agrega: ni se edita ni se borra. Cada alta es una fila
 * nueva y cada baja se anotó en la misma fila, así que el historial completo
 * demuestra qué aceptó cada persona, cuándo y por dónde. Volver a aceptar
 * crea otra fila, no revive la anterior.
```
Nuevo:
```
 * La tabla SOLO se agrega: no se edita. Cada alta es una fila nueva y cada
 * baja se anota en la misma fila, así que el historial demuestra qué aceptó
 * cada persona, cuándo y por dónde. Volver a aceptar crea otra fila, no revive
 * la anterior. Lo único que se borra es un consentimiento revocado hace más de
 * `whatsapp.consent_retention_years` años (`whatsapp:purgar-consentimientos`).
```

Spec §6 (`2026-11-29-r7-whatsapp-transaccional-design.md:199-200`): la oración que empieza al final de la 199 y
termina en la 200, `` El consentimiento **no** se⏎purga en v1 (es la prueba; ver preguntas). `` (⏎ = salto de línea real), pasa a
`` Un consentimiento **revocado** se conserva 5 años desde `revoked_at` (prueba ante reclamo; decisión de César, 2-dic) y después `whatsapp:purgar-consentimientos` (diario, aunque el módulo esté apagado) borra la fila y deja en la auditoría la fecha y la cantidad, sin datos personales. Los vigentes no se purgan. ``

`CHANGELOG.md`, viñeta de «Retención» (líneas 26-27): `y deja la fila para trazabilidad. El consentimiento no se purga.`
pasa a `y deja la fila para trazabilidad. Los consentimientos revocados se borran a los 5 años de la baja con`
`` `whatsapp:purgar-consentimientos` (diario, con traza en la auditoría sin datos personales); los vigentes no se purgan. ``

Commit (asunto exacto; antes, `git add` del comando nuevo):

```bash
git commit --only -m "fix(whatsapp): purga de los consentimientos revocados a los 5 años" -m "Hasta ahora un consentimiento dado de baja se guardaba para siempre, con el número cifrado. Se conserva 5 años desde revoked_at y después se borra la fila con un comando diario que deja traza en la auditoría sin ids, números ni seudónimos." -- app/Console/Commands/PurgeWhatsAppConsentsCommand.php config/whatsapp.php routes/console.php app/Models/WhatsAppConsent.php docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md CHANGELOG.md
```

### 2.4 Verificación local de la tarea

```bash
bash $S/verificar.sh r7-whatsapp-r3 2 './vendor/bin/pest --colors=never tests/Feature/WhatsApp/PurgaDeConsentimientosAgendadaTest.php tests/Feature/WhatsApp/ClaveDeSeudonimoTest.php tests/Feature/EnvExampleCompletoTest.php'
bash $S/verificar.sh r7-whatsapp-r3 2 'php -l tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php && ./vendor/bin/pint --test app/Console/Commands/PurgeWhatsAppConsentsCommand.php config/whatsapp.php routes/console.php app/Models/WhatsAppConsent.php tests/Feature/WhatsApp/PurgaDeConsentimientosAgendadaTest.php tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php && ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress app/Console/Commands/PurgeWhatsAppConsentsCommand.php app/Models/WhatsAppConsent.php'
bash $S/verificar.sh r7-whatsapp-r3 2 'bash .superpowers/minimax/r7-whatsapp-r3/comprobar-tdd.sh 2b7d364003ee80b27174f1f49eb833f0950cd46f "test(whatsapp): los consentimientos revocados se purgan a los 5 años" "fix(whatsapp): purga de los consentimientos revocados a los 5 años" tests/Feature/WhatsApp/PurgaDeConsentimientosAgendadaTest.php tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php'
```

Esperado: los tres con `exit=0` (sin `failed`; Pint `passed`; PHPStan `[OK] No errors`; `TDD_OK`). El verde de
`PurgeWhatsAppConsentsTest` (con base) y el de `PurgeWhatsAppMessagesTest` (que no cambia) los da el CI del PR real.

Criterios: un bloque `rojo=1 exit=1` y tres verdes en `tarea=2`. La purga no tiene `->when(...)`. El borrado es
`DELETE` de la fila (sin `SoftDeletes`).

## Tarea 3: rama de rojo remoto para el test con base de la Tarea 2 (sin push)

`test/r7-whatsapp-r3-rojo` = la base `2b7d3640` (sin **nada** del código de r3) más
`tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php` tal como quedó commiteado en 2.1. No lleva los tests sin base
(su rojo es local) ni los cambios de tests de la Tarea 1. La rama **nunca se fusiona**. El worktree es desechable y
no toca `feature/r7-whatsapp-spec`.

```bash
R=/home/cesar/ai-worktrees/hefesto-r7-whatsapp-r3; W=/home/cesar/ai-worktrees/r7wa3-rojo
git -C "$R" worktree add -b test/r7-whatsapp-r3-rojo "$W" 2b7d364003ee80b27174f1f49eb833f0950cd46f || exit 1
git -C "$W" checkout feature/r7-whatsapp-spec -- tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php
git -C "$W" commit -q -m "test(r7-r3): rama de rojo remoto, no se fusiona" -m "El test con base de la purga de consentimientos revocados (r7-whatsapp-r3, tarea 2) contra el código previo a r3 (2b7d3640)."
git -C "$R" worktree list --porcelain | grep -qx "worktree $W" && git -C "$R" worktree remove "$W"; git -C "$R" worktree prune
```

Si el pre-commit del worktree desechable falla por no tener `vendor/`, hardlinkearlo antes del commit con
`cmp -s "$R/composer.lock" "$W/composer.lock" && cp -al "$R/vendor" "$W/vendor"` (no `composer install`) y quitarlo
con el `worktree remove --force` de la limpieza.

```bash
bash $S/verificar.sh r7-whatsapp-r3 3 'test "$(git rev-parse test/r7-whatsapp-r3-rojo^)" = 2b7d364003ee80b27174f1f49eb833f0950cd46f && test "$(git diff --name-status test/r7-whatsapp-r3-rojo^ test/r7-whatsapp-r3-rojo)" = "$(printf "A\ttests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php")" && git diff --quiet HEAD test/r7-whatsapp-r3-rojo -- tests/Feature/WhatsApp/PurgeWhatsAppConsentsTest.php && ! git worktree list --porcelain | grep -q r7wa3-rojo && echo RAMA_ROJO_R3_OK'
```

Esperado: `RAMA_ROJO_R3_OK`, `exit=0`. El rojo remoto lo registra el coordinador (Cierre, C3) bajo `tarea=2`.

## Verificación final (constructor)

En este orden, cada uno con `bash $S/verificar.sh r7-whatsapp-r3 final '<cmd>'`:

1. `./vendor/bin/pest --colors=never tests/Feature/WhatsApp/ClaveDeSeudonimoTest.php tests/Feature/WhatsApp/PurgaDeConsentimientosAgendadaTest.php tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php tests/Feature/WhatsApp/MetaCloudGatewayTest.php tests/Feature/WhatsApp/ParametrosNoTextualesTest.php tests/Feature/WhatsApp/BajaConInstanteTest.php tests/Feature/EnvExampleCompletoTest.php` → sin `failed`, `exit=0`.
2. `red-team-fuzzer /home/cesar/ai-worktrees/hefesto-r7-whatsapp-r3` → `0 ALTO`, salida 0.
3. `universal-pattern-detector --with-semgrep /home/cesar/ai-worktrees/hefesto-r7-whatsapp-r3` → salida 0.

Después: `git status --short` limpio salvo `.superpowers/`, sin push. Reporte breve en
`.superpowers/minimax/r7-whatsapp-r3/reporte.md` (lo escribe el constructor; es artefacto, no entra al repo): los
cuatro commits con su sha y el sha de `test/r7-whatsapp-r3-rojo`.

## Cierre

**Constructor:** termina en la verificación final. Nada de push, PR ni cierre de PR.

**Coordinador** (desde `/home/cesar/ai-worktrees/hefesto-r7-whatsapp-r3`; CI de uno en uno; push con
`SKIP_PREPUSH_TESTS=1`; cuenta personal de `gh`, nunca `gh auth switch`):

- **C0. Antes de construir.** El plan, `rojo-pr.sh` y `comprobar-tdd.sh` de `r7-whatsapp-r3/` **no** se versionan.
  Sellar: `bash $S/claude-arquitecto.sh sellar r7-whatsapp-r3`. Constructor Claude (`CONSTRUCTOR_MODELO=sonnet`).
- **C1. Prerrequisitos de cualquier push** (hoy no se cumplen; la secuencia espera):
  - GitHub Actions de la cuenta personal desbloqueado (facturación).
  - #178 fusionado en develop (`gh pr view 178 -R buguenocesar92/hefesto-scaffold --json state -q .state` = `MERGED`)
    y los 3 hallazgos de gitleaks del historial resueltos, como pide el Cierre de r2.
  - Sin rebase ni merge de develop en la rama (el CI prueba el merge; los sha de los planes tienen que seguir
    existiendo). Anotar `SHA_R3=$(git rev-parse test/r7-whatsapp-r3-rojo)`.
- **C2. Lo pendiente de r2, primero:** el paso C4 del plan de r2 (rojo C de las tareas 3 a 6 de r2, rama
  `test/r7-whatsapp-r2-rojo-c` = `1a8651ee78f9accfd9de1089ee5541eb3ff1f8d4`), registrado en el `verificacion.txt` de
  **r2** con su propio `rojo-pr.sh`, tal como está escrito allí.
- **C3. Rojo remoto de r3 (Tarea 2, test con base):**
  - `SKIP_PREPUSH_TESTS=1 git push origin test/r7-whatsapp-r3-rojo`
  - `gh pr create -R buguenocesar92/hefesto-scaffold --draft --base develop --head test/r7-whatsapp-r3-rojo --title "NO FUSIONAR: rojo remoto r7-whatsapp-r3" --body "Solo evidencia TDD de r7-whatsapp-r3: se cierra sin fusionar."`
  - Con los checks terminados:
    `bash $S/verificar.sh r7-whatsapp-r3 2 --rojo 'bash .superpowers/minimax/r7-whatsapp-r3/rojo-pr.sh <PR_ROJO> <SHA_R3> PurgeWhatsAppConsentsTest -- "The command \"whatsapp:purgar-consentimientos\" does not exist."'`
  - Esperado: `ROJO DEMOSTRADO`, `exit=1`. `rojo-pr.sh` exige que el conjunto de clases en FAIL sea **exactamente**
    `{PurgeWhatsAppConsentsTest}`, la línea `Tests: N failed, … M passed`, el texto de la razón, y sale 0 (rojo
    inválido) si el log trae `Pest\Exceptions\` o `PHP Fatal error`. Si otra clase falla por develop, no es rojo
    demostrado: se diagnostica, no se edita el script.
- **C4. PR real y verde final.**
  - `SKIP_PREPUSH_TESTS=1 git push origin feature/r7-whatsapp-spec` (avance rápido desde `a5f8748f`, con r2 y r3).
  - `gh pr create -R buguenocesar92/hefesto-scaffold --draft --base develop --head feature/r7-whatsapp-spec --title "R7: WhatsApp transaccional con consentimiento" --body-file <cuerpo sin atribución a IA>`.
  - `bash /home/cesar/ai-worktrees/_planes-respaldo/verde-pr2.sh r7-whatsapp-r3 final hefesto-scaffold <PR>`
    (desde este worktree: compara la cabeza del PR con `git rev-parse HEAD`). Cubre la suite completa con base,
    incluidos `PurgeWhatsAppConsentsTest`, `SuperficiesDelNegocioTest`, `ArranqueDeProduccionTest`, PHPStan, Pint,
    gitleaks y E2E.
  - El verde `final` de r2 va en el mismo PR, con el `verde-pr.sh` que dice su plan sellado.
- **C5. Revisión:** `bash $S/claude-arquitecto.sh revisar r7-whatsapp-r3` con la cadena vigente; zona sensible:
  confirmar con otra casa. Las líneas 313-314 de la spec son contexto decidido por César (ver arriba). Ojo: si
  `revisar r7-whatsapp-r2` corre después de construir r3, su diff incluye los commits de r3.
- **C6. Limpieza tras el veredicto.** `gh pr close <PR_ROJO> -R buguenocesar92/hefesto-scaffold --delete-branch` y
  `git branch -D test/r7-whatsapp-r3-rojo`. El PR real sale de borrador solo con APROBADO de r2 y r3.

**Conteo de evidencia esperada en `verificacion.txt` de r7-whatsapp-r3:**

- Rojos locales: 2 (tarea 1 y tarea 2). Rojo remoto: 1 (`rojo-pr.sh`, tarea 2).
- Verdes locales: 3 en la tarea 1, 3 en la tarea 2, 1 en la tarea 3 y 3 en la final. Verde remoto: 1
  (`verde-pr2.sh`, final).

## Fuera de alcance

- Las líneas 313-314 de la spec y todo «Preguntas para César» (306-325): no se tocan.
- `app/Listeners/RegistrarAcceso.php:68` (IP del registro de accesos con `APP_KEY`): no es de R7.
- El comentario de la migración `2026_11_29_000001_…:16-17` («HMAC con la clave de la aplicación»): no se editan
  migraciones en este carril.
- Re-seudonimizar datos existentes: R7 no está desplegado.
- Purgar o seudonimizar los mensajes de WhatsApp de otra forma: `whatsapp:purgar` no cambia.
- La conservación de la auditoría (`activitylog:clean`, 365 días): queda como está.
- `Doctor` (`app/Console/Commands/Doctor.php`): no se le agrega la clave.
- Tocar `.superpowers/minimax/r7-whatsapp*` de otros carriles, archivar o editar cualquier `verificacion.txt`.
- Push, PR, cierre de PR, rebase o merge de develop por parte del constructor.

PLAN_LISTO
