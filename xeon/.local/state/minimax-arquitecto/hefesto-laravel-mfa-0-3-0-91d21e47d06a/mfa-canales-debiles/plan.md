# Plan `mfa-canales-debiles`: Telegram y WhatsApp de la 0.3.0 (portado de muni v1.26.3 + correcciones)

Spec: `docs/superpowers/specs/2026-12-01-mfa-todos-los-canales-design.md`. Va **después de
`mfa-valores-cesar` aprobado** (orden: `mfa-canales` → `mfa-recuperacion-64bits` → `mfa-totp-passkeys` →
`mfa-dueno-polimorfico` → `mfa-valores-cesar` → este → `mfa-ui-metodos`). Así ya existen métodos fuertes antes de que se pueda activar un canal débil.
Mismo worktree y misma rama.

## Reglas para el constructor

**Restricciones del constructor (regla de dev-8a, 1-dic, tras un incidente con `docker inspect`):**
- **prohibido** usar `docker` y examinar contenedores o procesos ajenos (`docker inspect`, `ps e`,
  `/proc/<pid>/environ` y similares);
- **prohibido** leer el entorno o las credenciales de otros procesos o contenedores;
- **prohibido** editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`;
- el motor de pruebas es el que dice el plan (Pest con `./vendor/bin/pest`, por `~/bin/carga-segura`) y no se
  cambia.

Rigen todas las reglas de `.superpowers/minimax/mfa-canales/plan.md`:
- fuente muni **4bc09b0** solo por `git show`/`git archive`, sin escribir en el repo muni;
- prefijos y marca;
- **prohibido subir o exportar `CARGA_MAX_*`**;
- `~/bin/carga-segura mfa-canales-debiles -- …` para lo pesado;
- commits en español con `--only`, sin atribución a IA;
- sin `stash`, sin leer `.env`, sin tocar planes ni tests de aceptación.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- La suite completa, PHPStan completo y los pasos `final` no se corren en el Xeon: los cubre el CI del PR. Cada «suite completa» de una tarea se verifica localmente con los tests puntuales de esa tarea y los adaptados que nombra el plan.
- MiniMax no construye este slug (zona MFA): solo Claude.
- Todo comando Pest de verificación lleva `--fail-on-incomplete --fail-on-skipped` (dev-86, 3-dic). Este plan no declara saltos esperados. Un bloque verde con «(0 assertions)» no cuenta como verde.

Además:
- **Telegram y WhatsApp siguen apagados por omisión.** No cambies `canales.{telegram,whatsapp}.enabled`.
  `CanalesDebilesApagadosPorOmisionTest` (slug 1) debe seguir en verde.
- **Ninguna llamada real a Telegram ni a Meta** en los tests: todo con `Http::fake()`. Ningún token, número ni
  chat real en el repo (los de prueba se generan, como `secretoDelWebhookDePrueba()`).

v2 (2026-12-01): incorpora la crítica de Opus (agy sin sesión): objeciones 2-6, 8, 11, 19-22, 27 y 29.

**Dueño polimórfico (B1).** `mfa_canales_confirmados` nace con `authenticatable_type` +
`authenticatable_id` (sin `user_id` ni FK a `users`), con único `(authenticatable_type, authenticatable_id,
canal)`. Toda consulta filtra por tipo e id, y toda llave de caché, cerrojo o sesión de Telegram y WhatsApp
(pendientes, topes por cuenta, OTP) usa `DuenoDeCredencial::clave($u)`. El helper `confirmarWhatsAppDePrueba`
de muni se adapta a esas columnas. Si el slug 1 portó la migración `crear_canales_mfa_confirmados`, se corrige
aquí.

**Ruta del webhook en los tests.** Muni declara `hefesto-mfa.telegram.webhook` solo si hay credenciales **al
cargar las rutas** (al arrancar la app). Por eso todo archivo de test que use esa ruta pone las variables en
`beforeAll` con `putenv`/`$_ENV`/`$_SERVER` y las quita en `afterAll`, como `TelegramEnabledTest` de muni. Un
`config()->set` en `beforeEach` **no** crea la ruta.

## Diagnóstico

Las rutas son de muni 4bc09b0.

1. **No hay canales débiles en Hefesto** tras el slug 1, que los retiró. Muni los tiene en:
   - `src/Canales/{Telegram,WhatsApp}.php`;
   - `src/Support/{TelegramLinking,TelegramOtp,TelegramChatIdCipher,ChannelOtp,EnvioPorTelegramFallido}.php`;
   - `src/Http/Controllers/TelegramWebhookController.php`;
   - las migraciones `agregar_telegram_chat_id_a_users` y `crear_canales_mfa_confirmados`;
   - el registro del proveedor (`src/MuniMfaServiceProvider.php:127-150`) y los limitadores (`:228-239`).
2. **Telegram, sin dedupe.** `TelegramWebhookController.php:44-112` no mira `update_id`. Telegram reintenta
   las entregas.
3. **Telegram, pendiente atado solo a la cuenta.** `Canales/Telegram.php:229-232,286-316`
   (`mfa.telegram.pendiente:{id}`) no está atado a la sesión que pidió el enlace. Atarlo al id de sesión no
   sirve: el id cambia con `regenerate(true)` (S6) y otras rutas del anfitrión.
4. **Telegram, sin tope de enlaces ni tope global.** `Livewire/MetodosDeVerificacion.php:416-447` y
   `Canales/Telegram.php` permiten pedir enlaces sin límite y enviar sin tope diario global, a diferencia de
   WhatsApp (`Canales/WhatsApp.php:435-466`).
5. **Telegram no cumple su contrato** y `VerificarMfa` lo envía desde `updatedMetodo` (`:232-250`). No implementa `MfaChannelConCodigo`, y su
   `enviarCodigo(Model&Authenticatable $usuario): void` (`Canales/Telegram.php:323`) tiene otra firma. Por eso
   `VerificarMfa` lo trata con ramas especiales (`:184-187,235-250,608-612`).
6. **Telegram, sin aviso de la Ley 21.719.** No hay consentimiento ni base de licitud
   (`resources/views/metodos-de-verificacion.blade.php:308-337`), y Telegram es un tercero extranjero.
7. **WhatsApp, huella con llave vacía.** `Canales/WhatsApp.php:489-492` calcula
   `hash_hmac('sha256', e164, APP_KEY)` sin validar que la llave exista. Con la llave vacía, el número se
   revierte por fuerza bruta, y comparte llave con otros usos.
8. **WhatsApp, la baja se salta la política.** `Canales/WhatsApp.php:325-335` no pasa por
   `SelectorDeMetodos::quitar`.
9. **WhatsApp, generación fuera del cerrojo.** `Livewire/MetodosDeVerificacion.php:599` llama
   `ChannelOtp::generar` fuera de `CerrojoDeCuenta`.
10. **WhatsApp, país fijo.** `CODIGO_DE_PAIS = '56'` es constante (`Canales/WhatsApp.php:61`) y no sale de
    `paises_permitidos`; `normalizar` es privado (`:666`), así que no se puede probar directo.
11. **Consentimiento de WhatsApp incompleto.** El texto (`config/muni-mfa.php:154`) no menciona la
    transferencia internacional a Meta como tercero extranjero.
12. **Lo que se conserva tal cual:**
    - el secreto del webhook de 32 caracteres o más con `hash_equals` (`TelegramWebhookController.php:62-74`);
    - solo chat privado (`:136-165`);
    - token hasheado de un solo uso (`TelegramLinking.php:73-114`);
    - chat_id con AES-256-GCM vía HKDF (`TelegramChatIdCipher.php:27-52`);
    - el OTP HMAC con `hash_equals` y anulación (`TelegramOtp.php:78-119`, `ChannelOtp.php:77-101`);
    - host fijo y token fuera de los eventos HTTP (`ClienteHttpSinEventos.php:58-65`);
    - número E.164, consentimiento versionado y topes de WhatsApp.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: **Strategy** (el mismo de los slugs 1 y 2). Telegram y
  WhatsApp son dos estrategias más de `MfaChannelInterface`/`MfaChannelConCodigo`. Con correo, recuperación,
  TOTP y passkey hay más de 3 casos. No se introduce ninguno nuevo. La corrección 5 hace que Telegram cumpla
  el contrato de la estrategia y elimina las ramas especiales en el contexto.
- Regla de conveniencia: «Usa el patrón Strategy cuando quieras utilizar distintas variantes de un algoritmo
  dentro de un objeto y poder cambiar de un algoritmo a otro durante el tiempo de ejecución», y «para aislar la
  lógica de negocio de una clase de los detalles de implementación de algoritmos». Enlace:
  https://refactoring.guru/es/design-patterns/strategy

## Tarea 1: Telegram (portado + dedupe + sesión + topes + contrato + consentimiento)

**Archivos:** los del diagnóstico 1 para Telegram, más:
- config `canales.telegram.*` de muni con las mismas variables `MFA_TELEGRAM_*`;
- limitador `hefesto-mfa-telegram-webhook`;
- ruta `hefesto-mfa.telegram.webhook` en `/mfa/telegram/webhook`;
- `Telegram` en el registro, en la posición de muni;
- `src/Support/HuellaDeDestino.php` (nuevo, compartido con WhatsApp en la T2):
  `public static function calcular(string $canal, #[\SensitiveParameter] string $destino): string` =
  `hash_hmac('sha256', $destino, hash_hkdf('sha256', <APP_KEY decodificada>, 32, 'hefesto-mfa.huella:'.$canal))`.
  Sin APP_KEY lanza `RuntimeException`.

**Correcciones:**
1. **Dedupe, después del secreto y los filtros.** El orden en el controlador es: tamaño, `hash_equals` del
   secreto (403 si falla), forma del cuerpo y chat privado. **Recién entonces** se lee `update_id` (entero
   positivo): si `Cache::add('hefesto-mfa.telegram.update:'.$updateId, 1, 86400)` devuelve `false`, responde 200
   sin procesar. Un cuerpo sin `update_id` válido se ignora (200). Así un tercero sin el secreto no puede
   «quemar» un `update_id` legítimo.
2. **Sesión, con nonce.**
   - `TelegramLinking::crear` genera `bin2hex(random_bytes(16))`, lo guarda en la sesión bajo
     `Telegram::CLAVE_NONCE = 'hefesto-mfa.telegram.nonce'` y su `hash('sha256', …)` junto a la cuenta.
   - `consumir` devuelve el hash. `proponerVinculacion` lo copia al pendiente cifrado.
   - `confirmarVinculacion` exige `hash_equals($guardado, hash('sha256', (string) session(Telegram::CLAVE_NONCE)))`
     y, al confirmar, borra el nonce de la sesión.
   - El nonce sobrevive a `session()->regenerate(true)` (los datos de sesión se conservan); otra sesión no lo
     tiene.
3. **Topes.**
   - Crear enlaces: `canales.telegram.topes.enlaces = ['maximo' => 3, 'segundos' => 3600]` por cuenta.
   - Envíos de código: `canales.telegram.topes.global = ['maximo' => VariableDeEntorno::entero(env('MFA_TELEGRAM_TOPE_GLOBAL'), 500), 'segundos' => 86400]`.
   - Se cuentan con `ContadorDeIntentos` **antes** de enviar. Al pasarse, `enlaceDeVinculacion` devuelve
     `null` y el envío lanza `TopeDeEnviosAgotado`. Se audita `mfa.tope_de_envios` con `metodo=telegram`.
4. **Contrato.** `Telegram implements MfaChannelConCodigo` con
   `enviarCodigo(Authenticatable $usuario, #[\SensitiveParameter] string $codigo): void`. Se quitan las ramas
   especiales de Telegram en `VerificarMfa`: el flujo usa el contrato igual que WhatsApp.
5. **Consentimiento.**
   - Config `canales.telegram.consentimiento.version = '2026-12-01'`.
   - `canales.telegram.consentimiento.texto`: «Autorizo a {titulo} a guardar cifrado el identificador de mi
     chat de Telegram y a enviarme por Telegram (Telegram FZ-LLC, empresa extranjera; los mensajes se procesan
     fuera de Chile) los códigos de verificación de mi cuenta. Puedo desvincularlo cuando quiera.»
     `{titulo}` se reemplaza por `config('hefesto-mfa.titulo') ?: config('app.name')`.
   - `enlaceDeVinculacion` exige `consentimiento = true` en los datos. Al confirmar, se guarda en
     `mfa_canales_confirmados` (`canal='telegram'`, `base_licitud='consentimiento'`, `version_consentimiento`,
     `consentido_en`, `huella_destino` = `HuellaDeDestino::calcular('telegram', $chatId)`).
   - Desvincular borra la fila y el chat_id (minimización).
6. **Pantalla (lógica de servidor).** `MetodosDeVerificacion` (portada en el slug 1 sin Telegram ni WhatsApp)
   gana las secciones de servidor de muni: `vincularTelegram`, `confirmarTelegram`, `desvincularTelegram`,
   `enlaceTelegram` y `codigoTelegram`, más la prop nueva **`public bool $aceptaTelegram = false`** (coherente
   con `aceptaWhatsApp`). `vincularTelegram` sin `aceptaTelegram` agrega el error `aceptaTelegram` y no crea
   enlace; con él, llama `enlaceDeVinculacion($u, ['consentimiento' => true])`. El marcado de la vista llega en
   el slug 4.
7. **Avisos.** `MetodoMfaCambiado('telegram','agregado'|'quitado')`.
8. **`#[\SensitiveParameter]`** en todo parámetro con chat_id, token o código.

**Test de aceptación** `tests/Feature/TelegramAbusoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Canales\Telegram;
use Hefesto\Mfa\Notifications\MetodoMfaCambiado;
use Hefesto\Mfa\Support\HuellaDeDestino;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Support\TelegramChatIdCipher;
use Hefesto\Mfa\Support\TopeDeEnviosAgotado;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Notification;
use Illuminate\Testing\TestResponse;

/* La ruta del webhook se declara al arrancar si hay credenciales: van antes del primer test. */
const TGA_VARIABLES = [
    'MFA_TELEGRAM_ENABLED' => 'true',
    'MFA_TELEGRAM_BOT_USERNAME' => 'bot_de_prueba',
    'MFA_TELEGRAM_BOT_TOKEN' => '123456:tttttttttttttttttttttttttttttttttttt',
];

beforeAll(function (): void {
    foreach (TGA_VARIABLES + ['MFA_TELEGRAM_WEBHOOK_SECRET' => secretoDelWebhookDePrueba()] as $clave => $valor) {
        putenv("{$clave}={$valor}");
        $_ENV[$clave] = $valor;
        $_SERVER[$clave] = $valor;
    }
});

afterAll(function (): void {
    foreach (array_keys(TGA_VARIABLES + ['MFA_TELEGRAM_WEBHOOK_SECRET' => '']) as $clave) {
        putenv($clave);
        unset($_ENV[$clave], $_SERVER[$clave]);
    }
});

beforeEach(function (): void {
    Notification::fake();
    Http::fake(['https://api.telegram.org/*' => Http::response(['ok' => true])]);
    $this->cuenta = Usuario::factory()->create();
    $this->actingAs($this->cuenta);
    MarcaDeVerificacion::marcar('email');
    $this->telegram = app(Telegram::class);
});

function tgaToken(?string $enlace): string
{
    parse_str((string) parse_url((string) $enlace, PHP_URL_QUERY), $q);

    return (string) ($q['start'] ?? '');
}

function tgaWebhook(array $cuerpo, ?string $secreto = null): TestResponse
{
    return test()->withHeader('X-Telegram-Bot-Api-Secret-Token', $secreto ?? secretoDelWebhookDePrueba())
        ->postJson(route('hefesto-mfa.telegram.webhook'), $cuerpo);
}

function tgaActualizacion(int $updateId, string $texto, int $chat = 555001, string $tipo = 'private'): array
{
    return ['update_id' => $updateId, 'message' => [
        'text' => $texto, 'chat' => ['id' => $chat, 'type' => $tipo], 'from' => ['id' => $chat],
    ]];
}

function tgaUltimoCodigo(): string
{
    $codigo = '';
    foreach (Http::recorded() as [$peticion]) {
        if (preg_match('/\b(\d{6})\b/', (string) ($peticion['text'] ?? ''), $m) === 1) {
            $codigo = $m[1];
        }
    }

    return $codigo;
}

/** Deja Telegram vinculado y confirmado, como tras una vinculación completa. */
function tgaConfirmar(Model $cuenta, string $chatId = '555001'): void
{
    $cuenta->forceFill(['telegram_chat_id' => app(TelegramChatIdCipher::class)->cifrar($chatId)])->save();
    DB::table('mfa_canales_confirmados')->upsert([[
        'authenticatable_type' => $cuenta->getMorphClass(), 'authenticatable_id' => $cuenta->getKey(), 'canal' => 'telegram',
        'huella_destino' => HuellaDeDestino::calcular('telegram', $chatId),
        'base_licitud' => 'consentimiento', 'version_consentimiento' => 'prueba',
        'consentido_en' => now(), 'created_at' => now(), 'updated_at' => now(),
    ]], ['authenticatable_type', 'authenticatable_id', 'canal'], ['huella_destino', 'updated_at']);
}

it('vincula solo con el código enviado al chat y avisa por correo', function (): void {
    $enlace = $this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => true]);
    tgaWebhook(tgaActualizacion(1, '/start '.tgaToken($enlace)))->assertOk();

    expect($this->telegram->confirmarVinculacion($this->cuenta, tgaUltimoCodigo()))->toBeTrue()
        ->and($this->telegram->registrado($this->cuenta->fresh()))->toBeTrue()
        ->and(DB::table('mfa_canales_confirmados')->where('canal', 'telegram')->value('version_consentimiento'))->toBe('2026-12-01');
    Notification::assertSentTo($this->cuenta, MetodoMfaCambiado::class);
});

it('la vinculación sobrevive a regenerate(true) de la misma sesión', function (): void {
    $enlace = $this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => true]);
    tgaWebhook(tgaActualizacion(2, '/start '.tgaToken($enlace)))->assertOk();
    session()->regenerate(true);

    expect($this->telegram->confirmarVinculacion($this->cuenta, tgaUltimoCodigo()))->toBeTrue();
});

it('webhook falsificado: sin el secreto correcto responde 403 y no envía nada', function (): void {
    $enlace = $this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => true]);
    tgaWebhook(tgaActualizacion(3, '/start '.tgaToken($enlace)), str_repeat('x', 43))->assertForbidden();

    Http::assertNothingSent();
});

it('dedupe: un update_id repetido no se procesa aunque traiga otro token', function (): void {
    $primero = $this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => true]);
    $otra = Usuario::factory()->create();
    $segundo = $this->telegram->enlaceDeVinculacion($otra, ['consentimiento' => true]);

    tgaWebhook(tgaActualizacion(4, '/start '.tgaToken($primero)))->assertOk();
    tgaWebhook(tgaActualizacion(4, '/start '.tgaToken($segundo), 555002))->assertOk();

    expect(Http::recorded())->toHaveCount(1);
});

it('dedupe después del secreto: un update_id con secreto malo no bloquea el legítimo', function (): void {
    $enlace = $this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => true]);
    $cuerpo = tgaActualizacion(5, '/start '.tgaToken($enlace));

    tgaWebhook($cuerpo, str_repeat('x', 43))->assertForbidden();
    tgaWebhook($cuerpo)->assertOk();

    expect(Http::recorded())->toHaveCount(1);
});

it('un grupo no puede vincular', function (): void {
    $enlace = $this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => true]);
    tgaWebhook(tgaActualizacion(6, '/start '.tgaToken($enlace), -100200300, 'group'))->assertOk();

    Http::assertNothingSent();
});

it('vinculación ajena: otra cuenta no confirma con el código, ni la misma cuenta sin el nonce de su sesión', function (): void {
    $enlace = $this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => true]);
    tgaWebhook(tgaActualizacion(7, '/start '.tgaToken($enlace)))->assertOk();
    $codigo = tgaUltimoCodigo();

    $otra = Usuario::factory()->create();
    expect($this->telegram->confirmarVinculacion($otra, $codigo))->toBeFalse();

    session()->forget(Telegram::CLAVE_NONCE);
    expect($this->telegram->confirmarVinculacion($this->cuenta, $codigo))->toBeFalse()
        ->and($this->telegram->registrado($this->cuenta->fresh()))->toBeFalse();
});

it('fuerza bruta: tras fallos_por_codigo códigos errados el de vinculación queda anulado', function (): void {
    config()->set('hefesto-mfa.fallos_por_codigo', 3);
    $enlace = $this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => true]);
    tgaWebhook(tgaActualizacion(8, '/start '.tgaToken($enlace)))->assertOk();
    $codigo = tgaUltimoCodigo();

    foreach (['000001', '000002', '000003'] as $malo) {
        $this->telegram->confirmarVinculacion($this->cuenta, $malo);
    }

    expect($this->telegram->confirmarVinculacion($this->cuenta, $codigo))->toBeFalse();
});

it('reuso y vencimiento: el token del enlace sirve una vez y el código vence', function (): void {
    $token = tgaToken($this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => true]));
    tgaWebhook(tgaActualizacion(9, '/start '.$token))->assertOk();
    tgaWebhook(tgaActualizacion(10, '/start '.$token, 555999))->assertOk();
    expect(Http::recorded())->toHaveCount(1);

    $codigo = tgaUltimoCodigo();
    $this->travel((int) config('hefesto-mfa.canales.telegram.otp_ttl_seconds', 300) + 1)->seconds();
    expect($this->telegram->confirmarVinculacion($this->cuenta, $codigo))->toBeFalse();
});

it('sin consentimiento no hay enlace', function (): void {
    expect($this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => false]))->toBeNull()
        ->and($this->telegram->enlaceDeVinculacion($this->cuenta))->toBeNull();
});

it('tope de enlaces: el cuarto enlace en una hora no se crea', function (): void {
    foreach (range(1, 3) as $vez) {
        expect($this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => true]))->not->toBeNull();
    }

    expect($this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => true]))->toBeNull();
});

it('tope global de envíos: pasado el máximo, el envío falla cerrado y no llama a Telegram', function (): void {
    config()->set('hefesto-mfa.canales.telegram.topes.global', ['maximo' => 1, 'segundos' => 86400]);
    tgaConfirmar($this->cuenta);
    $otra = Usuario::factory()->create();
    tgaConfirmar($otra, '555002');

    $this->telegram->enviarCodigo($this->cuenta, '111111');
    expect(fn () => $this->telegram->enviarCodigo($otra, '222222'))->toThrow(TopeDeEnviosAgotado::class);
    expect(Http::recorded())->toHaveCount(1);
});

it('el chat_id queda cifrado en la base y la huella no es el chat en claro', function (): void {
    $enlace = $this->telegram->enlaceDeVinculacion($this->cuenta, ['consentimiento' => true]);
    tgaWebhook(tgaActualizacion(11, '/start '.tgaToken($enlace), 777123456))->assertOk();
    $this->telegram->confirmarVinculacion($this->cuenta, tgaUltimoCodigo());

    expect((string) DB::table('users')->where('id', $this->cuenta->id)->value('telegram_chat_id'))
        ->not->toBe('')->not->toContain('777123456')
        ->and((string) DB::table('mfa_canales_confirmados')->where('canal', 'telegram')->value('huella_destino'))
        ->toMatch('/\A[0-9a-f]{64}\z/');
});
```

`enlaceDeVinculacion` gana un segundo parámetro, `array $datos = []`. Es un cambio de firma frente a muni,
justificado por el consentimiento; queda anotado en la tabla de compatibilidad (T4). Si al portar un nombre de
muni no coincide con el test, usa el de muni en el código; si el test no
puede pasar por eso, escribe `bloqueo.md`. No edites el test.

**Tests portados:** `TelegramDisabledTest`, `TelegramEnabledTest`, `TelegramOtpConCerrojoTomadoTest`,
`TelegramWebhookNoDelataElCanalTest`, `TelegramWebhookSinCredencialesTest` y `Unit/OtpDeCanalesSeparadosTest`.
No se porta `Unit/TapadorDeTelegramTest` (clase sin uso).

**Verificación:** `bash $S/verificar.sh mfa-canales-debiles 1 '~/bin/carga-segura mfa-canales-debiles -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/TelegramAbusoTest.php'`.
Primero `--rojo` y después verde, más la suite.

## Tarea 2: WhatsApp (portado + huella con llave + baja con política + cerrojo + país + consentimiento)

**Archivos:** los del diagnóstico 1 para WhatsApp, más:
- config `canales.whatsapp.*` de muni con las mismas variables `MFA_WHATSAPP_*`;
- `WhatsApp` en el registro, en la posición de muni;
- el binding de `PhoneNumberResolverInterface`.

**Correcciones:**
1. `WhatsApp::huellaDelNumero(#[\SensitiveParameter] string $e164): string` delega en
   `HuellaDeDestino::calcular('whatsapp', $e164)` (T1). Sin APP_KEY lanza `RuntimeException`. Nunca calcula con
   una llave vacía.
2. `quitar` pasa por `SelectorDeMetodos::quitar`, igual que TOTP: respeta el mínimo y la política, y avisa.
3. `ChannelOtp::generar` del alta corre dentro de `CerrojoDeCuenta`.
4. Se borra `CODIGO_DE_PAIS`. `normalizar` pasa a ser
   `public function normalizarE164(#[\SensitiveParameter] string $numero): ?string`: usa `paises_permitidos` (el
   primero es el país por omisión para números locales) y devuelve `null` si el país no está permitido o el
   número no es válido.
5. El texto por omisión de `canales.whatsapp.consentimiento.texto` dice: «Autorizo a {titulo} a usar mi
   número de teléfono para enviarme por WhatsApp (Meta Platforms, empresa extranjera; los mensajes se procesan
   fuera de Chile) los códigos de verificación de mi cuenta. {titulo} guarda solo una huella cifrada del
   número. Puedo quitarlo cuando quiera.» `version = '2026-12-01'`.
6. `MetodoMfaCambiado('whatsapp', …)` al agregar y al quitar.

**Test de aceptación** `tests/Feature/WhatsAppAbusoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Canales\WhatsApp;
use Hefesto\Mfa\Livewire\MetodosDeVerificacion;
use Hefesto\Mfa\Notifications\MetodoMfaCambiado;
use Hefesto\Mfa\Support\BajaDeMetodoRechazada;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\NumeroDePrueba;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Notification;

use function Pest\Livewire\livewire;

beforeEach(function (): void {
    Notification::fake();
    Http::fake(['https://graph.facebook.com/*' => Http::response(['messages' => [['id' => 'x']]])]);
    config()->set('hefesto-mfa.canales.whatsapp.enabled', true);
    config()->set('hefesto-mfa.canales.whatsapp.phone_number_id', '1234567890');
    config()->set('hefesto-mfa.canales.whatsapp.access_token', str_repeat('a', 40));
    config()->set('hefesto-mfa.canales.whatsapp.template_name', 'codigo_de_acceso');
    config()->set('hefesto-mfa.canales.whatsapp.template_language', 'es');
    config()->set('hefesto-mfa.canales.whatsapp.phone_resolver', NumeroDePrueba::class);
    $this->cuenta = Usuario::factory()->create();
    $this->actingAs($this->cuenta);
    MarcaDeVerificacion::marcar('email');
});

function wsaCodigoEnviado(): string
{
    $codigo = '';
    foreach (Http::recorded() as [$peticion]) {
        $codigo = (string) ($peticion->data()['template']['components'][0]['parameters'][0]['text'] ?? $codigo);
    }

    return $codigo;
}

it('alta real por la pantalla: consentimiento, código errado rechazado, código correcto registra y avisa', function (): void {
    $pagina = livewire(MetodosDeVerificacion::class)->set('aceptaWhatsApp', true)->call('iniciarWhatsApp');
    $codigo = wsaCodigoEnviado();
    expect($codigo)->toMatch('/\A\d{6}\z/');

    $pagina->set('codigoWhatsApp', $codigo === '000000' ? '000001' : '000000')->call('confirmarWhatsApp')
        ->assertHasErrors('codigoWhatsApp');
    $pagina->set('codigoWhatsApp', $codigo)->call('confirmarWhatsApp')->assertHasNoErrors();

    expect(app(WhatsApp::class)->registrado($this->cuenta->fresh()))->toBeTrue();
    $fila = (array) DB::table('mfa_canales_confirmados')->where('authenticatable_type', $this->cuenta->getMorphClass())
        ->where('authenticatable_id', $this->cuenta->id)->first();
    expect(json_encode($fila))->not->toContain('912345678');
    Notification::assertSentTo($this->cuenta, MetodoMfaCambiado::class,
        fn (MetodoMfaCambiado $aviso) => $aviso->toArray($this->cuenta) === ['metodo' => 'whatsapp', 'accion' => 'agregado']);
});

it('sin aceptar el consentimiento no se envía nada', function (): void {
    livewire(MetodosDeVerificacion::class)->call('iniciarWhatsApp')->assertHasErrors('aceptaWhatsApp');

    Http::assertNothingSent();
});

it('con el cerrojo de la cuenta tomado por otra petición, el alta no genera ni envía código', function (): void {
    $cerrojo = cerrojoDeLaCuenta($this->cuenta, 10);
    expect($cerrojo->get())->toBeTrue();

    try {
        livewire(MetodosDeVerificacion::class)->set('aceptaWhatsApp', true)->call('iniciarWhatsApp');
    } finally {
        $cerrojo->release();
    }

    Http::assertNothingSent();
});

it('la huella del número no se puede calcular sin APP_KEY', function (): void {
    config()->set('app.key', '');

    expect(fn () => WhatsApp::huellaDelNumero('+56912345678'))->toThrow(RuntimeException::class);
});

it('la huella no es el HMAC directo con APP_KEY (llave derivada con dominio propio)', function (): void {
    $directo = hash_hmac('sha256', '+56912345678', (string) config('app.key'));

    expect(WhatsApp::huellaDelNumero('+56912345678'))->not->toBe($directo)
        ->toMatch('/\A[0-9a-f]{64}\z/');
});

it('quitar WhatsApp pasa por la política: no deja la cuenta bajo el mínimo', function (): void {
    config()->set('hefesto-mfa.metodos_permitidos', ['whatsapp', 'recuperacion']);
    config()->set('hefesto-mfa.metodo_minimo', 'whatsapp');
    confirmarWhatsAppDePrueba($this->cuenta);

    expect(fn () => app(WhatsApp::class)->quitar($this->cuenta))->toThrow(BajaDeMetodoRechazada::class);
    expect(app(WhatsApp::class)->registrado($this->cuenta->fresh()))->toBeTrue();
});

it('el consentimiento por omisión nombra a Meta como tercero extranjero', function (): void {
    $texto = (string) config('hefesto-mfa.canales.whatsapp.consentimiento.texto');

    expect($texto)->toContain('Meta')->toContain('fuera de Chile')
        ->and(config('hefesto-mfa.canales.whatsapp.consentimiento.version'))->toBe('2026-12-01');
});

it('el país sale de paises_permitidos, no de una constante', function (): void {
    $whatsapp = app(WhatsApp::class);

    config()->set('hefesto-mfa.canales.whatsapp.paises_permitidos', ['56']);
    expect($whatsapp->normalizarE164('912345678'))->toBe('+56912345678')
        ->and($whatsapp->normalizarE164('+5491123456789'))->toBeNull();

    config()->set('hefesto-mfa.canales.whatsapp.paises_permitidos', ['54', '56']);
    expect($whatsapp->normalizarE164('+5491123456789'))->toBe('+5491123456789')
        ->and($whatsapp->normalizarE164('+56912345678'))->toBe('+56912345678');

    expect(file_get_contents(dirname(__DIR__, 2).'/src/Canales/WhatsApp.php'))->not->toContain('CODIGO_DE_PAIS');
});

it('el envío va solo al host fijo de Meta y nunca lleva el token en el cuerpo', function (): void {
    confirmarWhatsAppDePrueba($this->cuenta);
    app(WhatsApp::class)->enviarCodigo($this->cuenta, '123456');

    Http::assertSent(fn ($r) => str_starts_with($r->url(), 'https://graph.facebook.com/')
        && ! str_contains(json_encode($r->data()), str_repeat('a', 40)));
});
```

**Tests portados:** `WhatsAppAltaTest`, `WhatsAppChannelTest`, `WhatsAppNumeroE164Test`,
`WhatsAppSinEventosYPaisesTest` y `WhatsAppTopesDeEnvioTest`, con sus fixtures (`NumeroDePrueba`,
`SinNumeroDePrueba` y `create_mfa_canales_confirmados_table`).

**Verificación:** `bash $S/verificar.sh mfa-canales-debiles 2 '~/bin/carga-segura mfa-canales-debiles -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/WhatsAppAbusoTest.php'`.

## Tarea 3: step-up con correo y Telegram, y bitácora sin secretos

**Test de aceptación** `tests/Feature/StepUpCorreoYTelegramTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Support\HuellaDeDestino;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Support\StepUp;
use Hefesto\Mfa\Support\TelegramChatIdCipher;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Notification;

use function Pest\Livewire\livewire;

it('step-up con dos canales reales: correo y Telegram marcan la sesión; uno solo no', function (): void {
    Notification::fake();
    Http::fake(['https://api.telegram.org/*' => Http::response(['ok' => true])]);
    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.step_up.enabled', true);
    config()->set('hefesto-mfa.canales.telegram.enabled', true);
    config()->set('hefesto-mfa.canales.telegram.bot_username', 'bot_de_prueba');
    config()->set('hefesto-mfa.canales.telegram.bot_token', '123456:'.str_repeat('t', 35));
    config()->set('hefesto-mfa.canales.telegram.webhook_secret', secretoDelWebhookDePrueba());

    $cuenta = Usuario::factory()->create();
    $cuenta->forceFill([
        'telegram_chat_id' => app(TelegramChatIdCipher::class)->cifrar('555001'),
        'two_factor_code' => huellaDe($cuenta, '123456'),
        'two_factor_expires_at' => now()->addMinutes(5),
    ])->save();
    DB::table('mfa_canales_confirmados')->insert([
        'authenticatable_type' => $cuenta->getMorphClass(), 'authenticatable_id' => $cuenta->getKey(), 'canal' => 'telegram',
        'huella_destino' => HuellaDeDestino::calcular('telegram', '555001'),
        'base_licitud' => 'consentimiento', 'version_consentimiento' => 'prueba',
        'consentido_en' => now(), 'created_at' => now(), 'updated_at' => now(),
    ]);
    $this->actingAs($cuenta);

    expect(StepUp::exigido($cuenta->fresh()))->toBeTrue();

    livewire(VerificarMfa::class)->set('metodo', 'email')->set('code', '123456')->call('verificar');
    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();

    // Elegir Telegram envía el código (updatedMetodo, como en muni).
    $pagina = livewire(VerificarMfa::class)->set('metodo', 'telegram');
    $codigo = '';
    foreach (Http::recorded() as [$peticion]) {
        if (preg_match('/\b(\d{6})\b/', (string) ($peticion['text'] ?? ''), $m) === 1) {
            $codigo = $m[1];
        }
    }
    expect($codigo)->toMatch('/\A\d{6}\z/');
    $pagina->set('code', $codigo)->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue()
        ->and(StepUp::sesionConDosFactores())->toBeTrue();
});
```

Esta ruta no usa el webhook, así que no necesita `beforeAll`.

**Test de aceptación** `tests/Feature/BitacoraSinSecretosTest.php` (los flujos están escritos aquí mismo; no
hay clases de barrido aparte):

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Canales\Telegram;
use Hefesto\Mfa\Canales\WhatsApp;
use Hefesto\Mfa\Livewire\MetodosDeVerificacion;
use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Metodos\Totp;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\NumeroDePrueba;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Notification;
use PragmaRX\Google2FA\Google2FA;

use function Pest\Livewire\livewire;

const BSS_VARIABLES = [
    'MFA_TELEGRAM_ENABLED' => 'true',
    'MFA_TELEGRAM_BOT_USERNAME' => 'bot_de_prueba',
    'MFA_TELEGRAM_BOT_TOKEN' => '123456:tttttttttttttttttttttttttttttttttttt',
];

beforeAll(function (): void {
    foreach (BSS_VARIABLES + ['MFA_TELEGRAM_WEBHOOK_SECRET' => secretoDelWebhookDePrueba()] as $clave => $valor) {
        putenv("{$clave}={$valor}");
        $_ENV[$clave] = $valor;
        $_SERVER[$clave] = $valor;
    }
});

afterAll(function (): void {
    foreach (array_keys(BSS_VARIABLES + ['MFA_TELEGRAM_WEBHOOK_SECRET' => '']) as $clave) {
        putenv($clave);
        unset($_ENV[$clave], $_SERVER[$clave]);
    }
});

it('activity_log no contiene códigos, secretos, teléfonos, chat_id ni tokens', function (): void {
    Notification::fake();
    Http::fake([
        'https://api.telegram.org/*' => Http::response(['ok' => true]),
        'https://graph.facebook.com/*' => Http::response(['messages' => [['id' => 'x']]]),
    ]);
    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.canales.whatsapp.enabled', true);
    config()->set('hefesto-mfa.canales.whatsapp.phone_number_id', '1234567890');
    config()->set('hefesto-mfa.canales.whatsapp.access_token', str_repeat('a', 40));
    config()->set('hefesto-mfa.canales.whatsapp.template_name', 'codigo_de_acceso');
    config()->set('hefesto-mfa.canales.whatsapp.template_language', 'es');
    config()->set('hefesto-mfa.canales.whatsapp.phone_resolver', NumeroDePrueba::class);

    $cuenta = Usuario::factory()->create();
    $this->actingAs($cuenta);
    $secretoTotp = app(Totp::class)->nuevoSecreto();
    $g2fa = new Google2FA;
    $codigosVistos = ['123456'];

    // 1. Correo: un fallo y un acierto.
    $cuenta->forceFill(['two_factor_code' => huellaDe($cuenta, '123456'), 'two_factor_expires_at' => now()->addMinutes(5)])->save();
    livewire(VerificarMfa::class)->set('code', '654321')->call('verificar');
    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar');
    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue();

    // 2. TOTP: alta y baja.
    $codigoTotp = $g2fa->oathTotp($secretoTotp, $g2fa->getTimestamp() - 1);
    $codigosVistos[] = $codigoTotp;
    app(Totp::class)->registrar($cuenta, ['secret' => $secretoTotp, 'code' => $codigoTotp]);
    app(Totp::class)->quitar($cuenta->fresh());

    // 3. Telegram: vinculación completa e intento ajeno.
    $telegram = app(Telegram::class);
    $enlace = (string) $telegram->enlaceDeVinculacion($cuenta, ['consentimiento' => true]);
    parse_str((string) parse_url($enlace, PHP_URL_QUERY), $q);
    $token = (string) $q['start'];
    $this->withHeader('X-Telegram-Bot-Api-Secret-Token', secretoDelWebhookDePrueba())
        ->postJson(route('hefesto-mfa.telegram.webhook'), ['update_id' => 1, 'message' => [
            'text' => '/start '.$token, 'chat' => ['id' => 555001, 'type' => 'private'], 'from' => ['id' => 555001],
        ]])->assertOk();
    $codigoTelegram = '';
    foreach (Http::recorded() as [$peticion]) {
        if (preg_match('/\b(\d{6})\b/', (string) ($peticion['text'] ?? ''), $m) === 1) {
            $codigoTelegram = $m[1];
        }
    }
    $codigosVistos[] = $codigoTelegram;
    expect($telegram->confirmarVinculacion(Usuario::factory()->create(), $codigoTelegram))->toBeFalse();
    expect($telegram->confirmarVinculacion($cuenta, $codigoTelegram))->toBeTrue();

    // 4. WhatsApp: alta con un código errado y uno correcto.
    $pagina = livewire(MetodosDeVerificacion::class)->set('aceptaWhatsApp', true)->call('iniciarWhatsApp');
    $codigoWhatsApp = '';
    foreach (Http::recorded() as [$peticion]) {
        $codigoWhatsApp = (string) ($peticion->data()['template']['components'][0]['parameters'][0]['text'] ?? $codigoWhatsApp);
    }
    $codigosVistos[] = $codigoWhatsApp;
    $pagina->set('codigoWhatsApp', $codigoWhatsApp === '000000' ? '000001' : '000000')->call('confirmarWhatsApp');
    $pagina->set('codigoWhatsApp', $codigoWhatsApp)->call('confirmarWhatsApp');
    expect(app(WhatsApp::class)->registrado($cuenta->fresh()))->toBeTrue();

    // 5. Webhook con secreto incorrecto.
    $this->withHeader('X-Telegram-Bot-Api-Secret-Token', str_repeat('x', 43))
        ->postJson(route('hefesto-mfa.telegram.webhook'), ['update_id' => 2])->assertForbidden();

    // Barrido.
    $sensibles = array_merge(array_filter($codigosVistos), [
        $secretoTotp, $token, '555001', '+56912345678', '912345678',
        secretoDelWebhookDePrueba(), str_repeat('a', 40), str_repeat('t', 35),
    ]);
    $filas = DB::table('activity_log')->get();
    $todo = (string) json_encode($filas->all());

    expect($filas->count())->toBeGreaterThanOrEqual(8)
        ->and($filas->pluck('event')->all())->toContain('mfa.fallido', 'mfa.verificado', 'mfa.codigo_enviado');
    foreach ($sensibles as $valor) {
        expect(str_contains($todo, (string) $valor))->toBeFalse('activity_log contiene un valor sensible');
    }

    $permitidas = ['metodo', 'motivo', 'via', 'cuando', 'clave', 'valor_anterior', 'valor_nuevo', 'origen', 'ejecutado_por', 'sudo_por', 'ip_truncada', 'ip_hash'];
    foreach ($filas->pluck('properties') as $propiedades) {
        foreach (array_keys((array) json_decode((string) $propiedades, true)) as $clave) {
            expect(in_array($clave, $permitidas, true))->toBeTrue("propiedad no permitida: {$clave}");
        }
    }
});
```

Si la columna del evento en `activity_log` no se llama `event` en el arnés, o falta alguna de las tres
claves de evento, escribe `bloqueo.md`: el arquitecto ajusta el test.

**Verificación:** `bash $S/verificar.sh mfa-canales-debiles 3 '~/bin/carga-segura mfa-canales-debiles -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/StepUpCorreoYTelegramTest.php tests/Feature/BitacoraSinSecretosTest.php'`.

## Tarea 4: compatibilidad y documentación

- Escribir el archivo **nuevo** `tests/Unit/CompatibilidadCanalesDebilesTest.php` (no se edita
  `CompatibilidadConMuniTest`).
  Debe afirmar que existen las claves `canales.telegram.{enabled,priority,bot_username,bot_token,webhook_secret,chat_key,link_ttl_seconds,otp_ttl_seconds,timeout_seconds,webhook_por_minuto,webhook_max_bytes,consentimiento.version,consentimiento.texto,topes.enlaces,topes.global}`
  y `canales.whatsapp.{enabled,priority,phone_number_id,access_token,template_name,template_language,template_category,boton_copiar,phone_resolver,paises_permitidos,timeout_seconds,consentimiento.version,consentimiento.texto,topes.por_cuenta,topes.por_numero,topes.global}`,
  y las variables `MFA_TELEGRAM_{ENABLED,BOT_USERNAME,BOT_TOKEN,WEBHOOK_SECRET,CHAT_KEY,TOPE_GLOBAL}` y
  `MFA_WHATSAPP_{ENABLED,PHONE_NUMBER_ID,ACCESS_TOKEN,TEMPLATE_NAME,TEMPLATE_LANGUAGE,COPY_BUTTON,PHONE_RESOLVER,TOPE_GLOBAL}`.
- README:
  - cómo registrar el webhook con `secret_token` (32 caracteres o más);
  - que hace falta una plantilla de categoría AUTHENTICATION;
  - que los canales vienen apagados;
  - los riesgos de cada canal (tabla de amenazas de la spec);
  - la obligación del anfitrión de cifrar el teléfono de su `User`.
- CHANGELOG, más una línea en la spec («Correcciones que muni debe recibir»): el cambio de firma de
  `enlaceDeVinculacion`, `normalizarE164` público, `HuellaDeDestino` (cambia la huella frente a muni: al portar
  hace falta recalcular o doble cálculo) y las claves nuevas `canales.telegram.{consentimiento,topes}`.
- La Tarea 4 se verifica con `bash $S/verificar.sh mfa-canales-debiles 4 '~/bin/carga-segura mfa-canales-debiles -- ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Feature/DocumentacionTest.php'`.

**Verificación final.** PHPStan y Pest completos en CI del PR por régimen del 2-dic (César); evidencia remota
decidida por Brain/dev-1f y validada por dev-74. Los corre el job `pruebas` del PR #14
(`.github/workflows/ci.yml:28-69`: PHPStan `:62`, nivel 8 sin baseline; Pest `:69`). El `final` lo registra el arquitecto.
- Remoto, con el comando nuevo de dev-86, que falla cerrado sin checks:
  `bash $S/verificar.sh mfa-canales-debiles final 'gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --watch --interval 300 && test "$(gh pr view 14 -R buguenocesar92/hefesto-laravel-mfa --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping"'`
- Local, liviano: Pint `--test`, `composer audit`, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`
  (salida distinta de 1), por `~/bin/carga-segura`.

## Fuera de alcance

- La pantalla `MetodosDeVerificacion` con el kit, sus textos de riesgo y las capturas (slug 4).
- SMS. Crear bots o plantillas reales. Registrar el webhook en Telegram.
- Encender canales en algún sistema. Portar de vuelta a muni; escribir en el repo muni.
- Lo marcado 0.3.1 en la spec. PR, merge y etiqueta.
- **Subir `CARGA_MAX_*`**: prohibido.

PLAN_LISTO
