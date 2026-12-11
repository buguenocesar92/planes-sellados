# Plan: la 0.2.0 de hefesto/laravel-mfa sale sin los canales de mensajería

Decisión de César (1-dic-2026): la release 0.2.0 sale **sin** los canales Telegram ni WhatsApp. Mismo criterio que
en muni (memoria `mfa-sin-telegram-ni-whatsapp`, 25-nov-2026). Se conservan: correo, códigos de recuperación,
step-up y dispositivos confiables. **No hay TOTP en este paquete** (`grep -ri totp` sin resultados en src/tests):
no se crea ni se toca nada de TOTP.

Repo: `~/ai-worktrees/hefesto-laravel-mfa-sin-telegram-whatsapp`, rama `feature/mfa-sin-telegram-whatsapp`
desde `origin/develop` (50c3fb7). Entidad: Hefesto (personal).

## Diagnóstico

Commits de canales que entraron en develop sin publicarse (`git log origin/main..origin/develop`): f9dc217 (canal
Telegram + vinculación), f5f8e58 (canal WhatsApp), 52587e1 (step-up y dispositivos), 037623d (panel de ajustes) y
sus correcciones (aabaeb2, b9da51c, cac281d, 9f24757, 8c9aa85, fbabcc7, 50aa737, 47c40a2, 148c4c1, bf815e6, c6d8fe6,
06b73b7, b905221). `main` y el tag `v0.1.0` solo traen `purgar_los_codigos_mfa_en_claro.php.stub`: **ninguna**
migración de canales salió publicada.

Archivos exclusivos de los canales (se borran enteros):
- `src/Channels/TelegramMfaChannel.php`, `src/Channels/WhatsAppMfaChannel.php`
- `src/Http/Controllers/TelegramLinkController.php`, `src/Http/Controllers/TelegramWebhookController.php`
  (el directorio `src/Http/Controllers/` queda vacío: se borra)
- `src/Models/MfaTelegramLink.php`
- `src/Support/TelegramBotClient.php`, `src/Support/TelegramLinkManager.php`
- `src/Support/OtpChallengeStore.php` (solo lo usan los dos canales; el correo usa `CodigoPendiente`)
- `src/Contracts/MfaPhoneNumberResolver.php`, `src/Support/DefaultMfaPhoneNumberResolver.php` (solo WhatsApp)
- `resources/views/telegram/vincular.blade.php` (y su directorio)
- `database/migrations/2026_11_17_000003_create_mfa_telegram_links_table.php.stub` (solo en develop: se BORRA, no
  se compensa con migración nueva; ningún repo de `~/Dev/personal` la publicó: `grep -rl mfa_telegram_links` vacío)
- `tests/Fixtures/migrations/2026_11_17_000003_create_mfa_telegram_links_table.php`
- `tests/Feature/TelegramMfaTest.php`, `tests/Feature/WhatsAppMfaTest.php`

Archivos compartidos con referencias (se editan):
- `config/hefesto-mfa.php:3` (`use DefaultMfaPhoneNumberResolver`), `:98-126` (bloques `telegram` y `whatsapp`),
  `:80` comentario «Hoy solo existe el correo» (queda, pero explicar que un sistema agrega canales por la etiqueta).
- `src/HefestoMfaServiceProvider.php:9-10,14,19` (imports), `:54` (docblock que nombra los canales), `:62-71`
  (singletons y tag: queda `$this->app->tag([CorreoMfaChannel::class], 'hefesto-mfa.channels');`), `:144` (stub
  de la migración en `hefesto-mfa-new-migrations`: quedan 3 entradas).
- `routes/web.php:5-6,22-28` (las dos rutas `mfa.telegram.*` y sus imports).
- `src/Filament/Pages/MfaSettings.php:8,24-28,40-47,57-58,63-64,70-71,80-81,93-105`: `canales` queda
  `['correo' => true]`; `mount` solo lee `step_up`; `guardar` solo escribe `step_up` y `correo` (antes/después de la
  auditoría con esas dos claves); se borran `telegramDisponible()` y `whatsappDisponible()`.
- `resources/views/filament/pages/mfa-settings.blade.php:11-20`: se quitan los dos `<div>` de canales. El texto de
  ayuda del step-up (`:26`) pasa a decir que exige un segundo canal registrado por el sistema (etiqueta
  `hefesto-mfa.channels`); sin un segundo canal, el step-up no se activa (`MfaStepUp::requiresTwoChannels` exige
  `>= 2` canales disponibles, `src/Support/MfaStepUp.php:23`): ese comportamiento NO cambia.
- `src/Contracts/MfaChannelInterface.php:17,25`, `src/Channels/CorreoMfaChannel.php:21`: comentarios que nombran
  los canales: reescribir en genérico («otro canal», ``correo``…).
- `composer.json:24`: `chillerlan/php-qrcode` solo lo usa `TelegramLinkManager.php:7-9`: se quita del `require`.
- Tests con claves de canal falsas llamadas como los canales (renombrar la clave a `secundario` y la etiqueta a
  `Secundario`; NO cambiar la lógica del test): `tests/Feature/MfaTrustedDevicesTest.php:98,116,125,134,142,186,217,
  225,242,247,286,301,314`, `tests/Feature/MfaRecoveryCodesTest.php:89`, `tests/Unit/MfaChannelRegistryTest.php:82,
  86,87` (la línea 87 usa una clave inexistente: `inexistente`).
- `tests/Feature/MfaSettingsPageTest.php:6,45-90`: el test «muestra los motivos de cada canal…» se borra entero
  (lo reemplaza el test de aceptación de la Tarea 1); quitar el import de `TelegramMfaChannel`.
- `tests/Feature/PublicacionTest.php:37-47`: «publica las cuatro migraciones…» pasa a «las tres», `toHaveCount(3)`
  y sin la línea del stub borrado.
- `README.md:64,94-95,116,151,203-206…` y `CHANGELOG.md:18,35,56-57,66,93-95` (todo en `## [Sin publicar]`;
  `## [0.1.0]` no los menciona y no se toca).

Datos personales (Ley 21.719, minimización): la única columna con dato personal era `mfa_telegram_links.chat_id`
(cifrado) y el teléfono lo resolvía `DefaultMfaPhoneNumberResolver` desde el modelo del usuario (no se guardaba en
tablas del paquete). Como la tabla nunca se publicó, no hay instalaciones con datos que limpiar; el CHANGELOG
documenta que quien haya instalado desde develop debe borrar `mfa_telegram_links` a mano. `mfa_settings` puede tener
filas `clave` = nombre de canal con valor booleano (no son datos personales): no se migran.

Línea base: `vendor/` copiado del worktree `hefesto-laravel-mfa-filament-5-12-2` (mismo commit 50c3fb7, mismo
`composer.json`); el `composer update -W` de la verificación lo regenera tras quitar la dependencia de QR.

Crítica del plan: Antigravity no disponible (`agy` 1-dic: «authentication required»); la hizo Opus contra el código
(VerificarMfa, vistas de verificación y dispositivos, MfaChallenge y MfaChannelConDesafio no dependen de los canales
quitados; el test de aceptación falla 6/6 en develop por la razón esperada). Sin objeciones.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una eliminación de dos estrategias de un Strategy que ya
  existe (`MfaChannelInterface` + `MfaChannelRegistry` + etiqueta `hefesto-mfa.channels`); el patrón se conserva
  tal cual y no se introduce ninguno nuevo.

## Tarea 1: quitar los canales de mensajería y dejar correo, recuperación, step-up y dispositivos

Archivos: los listados en el diagnóstico, más el test nuevo `tests/Feature/SoloCanalesConservadosTest.php`.

### Test de aceptación (ya commiteado por el arquitecto antes de sellar: NO modificarlo; verlo en rojo primero)

El arquitecto lo corrió sobre `origin/develop`: los 6 tests fallan por la razón esperada (canales en la etiqueta,
claves `telegram`/`whatsapp` en la config, rutas `mfa.telegram.*`, tabla `mfa_telegram_links`, dependencia de QR y
4 casillas en la página de ajustes).

`tests/Feature/SoloCanalesConservadosTest.php`, contenido exacto:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Channels\CorreoMfaChannel;
use Hefesto\Mfa\Contracts\MfaChannelInterface;
use Hefesto\Mfa\Filament\Pages\MfaSettings;
use Hefesto\Mfa\Models\MfaSetting;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Support\MfaChannelRegistry;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Facades\Schema;
use Livewire\Livewire;
use Spatie\Activitylog\Models\Activity;

/*
 * La 0.2.0 sale con el correo como único canal propio del segundo factor
 * (decisión del 1-dic-2026). Los canales de mensajería se quitaron enteros:
 * no se registran, no se configuran y no dejan rutas, vistas ni tablas. Los
 * códigos de recuperación, el step-up y los dispositivos confiables siguen.
 */

it('registra solo el canal de correo', function (): void {
    $etiquetados = [];
    foreach (app()->tagged('hefesto-mfa.channels') as $canal) {
        $etiquetados[] = $canal::class;
    }

    expect($etiquetados)->toBe([CorreoMfaChannel::class]);

    $usuario = Usuario::factory()->create();

    $claves = array_map(
        static fn (MfaChannelInterface $canal): string => $canal->clave(),
        app(MfaChannelRegistry::class)->disponiblesPara($usuario),
    );

    expect($claves)->toBe(['correo']);
});

it('la configuración no expone más canal que el correo', function (): void {
    $esperadas = [
        'enabled',
        'show_code',
        'vigencia_minutos',
        'intentos_por_minuto',
        'intentos_por_dia',
        'reenvios',
        'envios_por_ventana',
        'recovery',
        'canales',
        'step_up',
        'superadmin_gate',
        'auditoria',
        'titulo',
        'subtitulo',
        'marca',
        'exentas',
        'ruta_de_salida',
        'destino',
        'eximir_tokens_personales',
        'abilities_exentas',
        'middleware',
    ];

    $archivo = __DIR__.'/../../config/hefesto-mfa.php';
    $config = require $archivo;

    expect(array_keys($config))->toBe($esperadas)
        ->and(array_keys($config['canales']))->toBe(['correo'])
        ->and(array_keys($config['step_up']))->toBe(['habilitado', 'cookie', 'duracion_dias'])
        ->and(array_keys((array) config('hefesto-mfa')))->toEqualCanonicalizing($esperadas);

    // Ninguna variable de entorno de credenciales de terceros.
    preg_match_all("/env\(\s*'([A-Z0-9_]+)'/", (string) file_get_contents($archivo), $variables);

    expect(array_values(array_unique($variables[1])))
        ->toEqualCanonicalizing(['MFA_ENABLED', 'MFA_SHOW_CODE', 'HEFESTO_MFA_STEP_UP_ENABLED']);
});

it('el paquete solo registra la pantalla de verificación y la de dispositivos', function (): void {
    $nombres = [];
    foreach (Route::getRoutes()->getRoutes() as $ruta) {
        $nombre = $ruta->getName();
        if (is_string($nombre) && str_starts_with($nombre, 'mfa.')) {
            $nombres[] = $nombre;
        }
    }
    sort($nombres);

    expect($nombres)->toBe(['mfa.devices', 'mfa.verify']);
});

it('solo existen las tablas MFA que se conservan', function (): void {
    $tablas = array_values(array_filter(
        array_column(Schema::getTables(), 'name'),
        static fn (string $tabla): bool => str_starts_with($tabla, 'mfa_'),
    ));
    sort($tablas);

    expect($tablas)->toBe(['mfa_recovery_codes', 'mfa_settings', 'mfa_trusted_devices']);
});

it('ya no depende de la librería de QR que solo usaba la vinculación por mensajería', function (): void {
    $composer = json_decode((string) file_get_contents(__DIR__.'/../../composer.json'), true, 512, JSON_THROW_ON_ERROR);

    expect($composer['require'])->not->toHaveKey('chillerlan/php-qrcode');
});

it('la página de ajustes ofrece solo el correo y el step-up, y guarda solo esas claves', function (): void {
    Gate::define('hefesto-mfa.superadmin', fn ($user): bool => (bool) $user->getAttribute('is_superadmin'));

    $usuario = Usuario::factory()->create(['is_superadmin' => true]);

    $html = (string) Livewire::actingAs($usuario)
        ->test(MfaSettings::class)
        ->html();

    expect($html)
        ->toContain('for="canal-correo"')
        ->toContain('for="step-up"')
        ->toContain('El correo es obligatorio.')
        ->and(substr_count($html, 'type="checkbox"'))->toBe(2);

    $this->actingAs($usuario);
    session()->put(MarcaDeVerificacion::CLAVE, (string) $usuario->id);

    Livewire::actingAs($usuario)
        ->test(MfaSettings::class)
        ->set('stepUp', true)
        ->call('guardar')
        ->assertHasNoErrors();

    $claves = MfaSetting::query()->pluck('clave')->all();
    sort($claves);

    $actividad = Activity::query()->where('event', 'mfa.configuracion_cambiada')->latest('id')->first();
    $despues = array_keys((array) data_get($actividad?->properties, 'despues', []));
    sort($despues);

    expect($claves)->toBe(['correo', 'step_up'])
        ->and($despues)->toBe(['correo', 'step_up']);
});
```

Si un `expect` de este test falla por un detalle del arnés que no sea de canales (p. ej. la forma de
`Schema::getTables()` en SQLite), **no** debilites la aserción: anótalo en `verificacion.txt` con la salida y ajusta
solo la forma de obtener el dato, manteniendo la lista esperada idéntica.

### Implementación

1. Borrar con `git rm` todos los archivos «exclusivos de los canales» del diagnóstico.
2. Editar los archivos compartidos exactamente como dice el diagnóstico. En `config/hefesto-mfa.php` no queda
   ninguna clave ni comentario de los canales quitados; el orden de las claves restantes no cambia.
3. `composer.json`: quitar la línea `"chillerlan/php-qrcode": "^5.0",` del `require`. No tocar nada más del archivo.
4. Renombrar las claves de canal falsas en los tests (`secundario` / `Secundario` / `inexistente`) sin cambiar
   la lógica ni el número de tests de esos archivos.
5. `README.md`: quitar las filas `telegram.*`/`whatsapp.*` de la tabla de configuración, la sección
   «## Telegram, WhatsApp y dispositivos confiables» pasa a «## Dispositivos confiables y step-up» (sin los
   párrafos de los canales; explicar que el step-up exige un segundo canal que el sistema registra con la etiqueta
   `hefesto-mfa.channels`, y que sin él no se activa). En los ejemplos genéricos («un Telegram o un WhatsApp al
   lado», «Para agregar un canal (Telegram, WhatsApp…)») usar «otro canal» / «Para agregar un canal propio». La
   lista de tablas de la línea ~64 queda: códigos de recuperación, dispositivos confiables y ajustes.
   `DocumentacionTest` debe seguir en verde (no quitar ninguno de los nombres que exige).
6. `CHANGELOG.md`, solo dentro de `## [Sin publicar]`:
   - quitar `mfa_telegram_links` de la lista de tablas nuevas (quedan tres);
   - quitar todas las viñetas que describen los canales de mensajería (líneas ~35, ~56-57, ~66, ~93-95) o
     reescribirlas sin ellos si mencionan además otra cosa que sí se conserva;
   - agregar en `### Eliminado` (crear el encabezado si no existe) UNA sola viñeta, la única del archivo que nombre
     los canales:
     `- Los canales Telegram y WhatsApp no salen en esta versión (decisión del 1-dic-2026): se quitaron su código, configuración, rutas, vistas, migración y pruebas, y la dependencia \`chillerlan/php-qrcode\`. Nunca se publicaron; quien haya instalado el paquete desde develop y corrido sus migraciones debe borrar la tabla \`mfa_telegram_links\` (guardaba el \`chat_id\` cifrado) y las variables \`HEFESTO_MFA_TELEGRAM_*\` y \`HEFESTO_MFA_WHATSAPP_*\` de su \`.env\`.`
7. `./vendor/bin/pint` sobre los archivos tocados.

**Prohibido** (se revisa en el diff y en `verificacion.txt`):
- exportar, subir o redefinir `CARGA_MAX_TRABAJOS` o cualquier `CARGA_MAX_*`;
- `git stash`, `--no-verify`, `HUMAN_OVERRIDE`, editar `.githooks/`, `phpstan.neon` o la skill del arquitecto;
- agregar un baseline de PHPStan o `@phpstan-ignore`;
- leer `.env`;
- crear una migración nueva (la de canales nunca se publicó: se borra, no se compensa);
- tocar `## [0.1.0]` del CHANGELOG.

### Verificación (desde la raíz del worktree, en este orden)

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh mfa-sin-canales 1 --rojo '~/bin/carga-segura mfa-sc-rojo -- ./vendor/bin/pest tests/Feature/SoloCanalesConservadosTest.php'
# (implementación)
bash $S/verificar.sh mfa-sin-canales 1 '~/bin/carga-segura mfa-sc-composer -- composer update -W --no-interaction'
bash $S/verificar.sh mfa-sin-canales 1 '~/bin/carga-segura mfa-sc-acept -- ./vendor/bin/pest tests/Feature/SoloCanalesConservadosTest.php'
bash $S/verificar.sh mfa-sin-canales 1 '~/bin/carga-segura mfa-sc-pest -- ./vendor/bin/pest'
bash $S/verificar.sh mfa-sin-canales 1 '~/bin/carga-segura mfa-sc-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh mfa-sin-canales 1 './vendor/bin/pint --test'
bash $S/verificar.sh mfa-sin-canales 1 '~/bin/carga-segura mfa-sc-audit -- composer audit'
bash $S/verificar.sh mfa-sin-canales 1 '! grep -rniE "telegram|whatsapp" src config routes resources database tests README.md'
bash $S/verificar.sh mfa-sin-canales 1 'test "$(grep -ciE "telegram|whatsapp" CHANGELOG.md)" = 1'
bash $S/verificar.sh mfa-sin-canales 1 'test ! -e phpstan-baseline.neon && ! grep -rn "phpstan-ignore" src'
```

Salida esperada: el primer comando sale ≠ 0 (rojo: al menos «registra solo el canal de correo» falla); todos los
demás salen 0. Pest completo en verde, PHPStan nivel 8 «No errors» sin baseline, Pint sin cambios, `composer
audit` sin avisos.

Commit (uno solo, al quedar todo verde), en español, sin atribución a IA:
`git -c core.fsmonitor=false commit --only -- <rutas tocadas y borradas>` con el mensaje
`feat(mfa)!: la 0.2.0 sale sin los canales Telegram y WhatsApp` y un cuerpo con el porqué (decisión del 1-dic,
minimización de datos, ninguna migración publicada).

### Criterios de aceptación

- `tests/Feature/SoloCanalesConservadosTest.php` existe con el contenido exacto de arriba y pasa.
- Suite Pest completa en verde; los tests de correo, recuperación, step-up (con canal falso `secundario`) y
  dispositivos confiables conservan su lógica.
- PHPStan nivel 8 sin errores ni baseline; Pint limpio; `composer audit` 0.
- `grep -rniE "telegram|whatsapp"` vacío en src, config, routes, resources, database, tests y README; exactamente
  una línea en CHANGELOG.md.
- Ninguna migración nueva; el stub de la tabla de vinculación ya no existe ni se publica.

## Fuera de alcance

- TOTP (no existe en este paquete), cambios en la lógica de step-up, dispositivos confiables o códigos de
  recuperación.
- Bump de versión, tag o release 0.2.0 (lo hace dev-8d al fusionar).
- Repos consumidores y la versión municipal `laravel-muni-mfa`.
- Migraciones de datos sobre `mfa_settings`.

PLAN_LISTO
