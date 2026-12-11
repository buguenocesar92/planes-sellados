# Plan `mfa-canales`: núcleo de la 0.3.0 (portado de muni v1.26.3 + correcciones)

Spec: `docs/superpowers/specs/2026-12-01-mfa-todos-los-canales-design.md`. Repo: `hefesto/laravel-mfa`, rama
`feature/mfa-todos-los-canales`, worktree `~/ai-worktrees/hefesto-laravel-mfa-todos-los-canales`.

Es el slug 1 de 4. El orden es `mfa-canales` → `mfa-totp-passkeys` → `mfa-canales-debiles` → `mfa-ui-metodos`.
Este slug deja el núcleo con correo y recuperación, con la lógica de servidor de `MetodosDeVerificacion` y
la API `ChannelOtp`, y con **todos los canales débiles apagados y retirados**. TOTP, passkey, Telegram y
WhatsApp **no se registran** aquí.

v2 (2026-12-01): incorpora la crítica de Opus (agy sin sesión), con objeciones 7-10, 12, 14-18, 23-25 y 30, y
los hallazgos MFA-01, MFA-02, la coexistencia con acceso y la API del OTP.

## Reglas para el constructor (obligatorias)

**Restricciones del constructor (regla de dev-8a, 1-dic, tras un incidente con `docker inspect`):**
- **prohibido** usar `docker` y examinar contenedores o procesos ajenos (`docker inspect`, `ps e`,
  `/proc/<pid>/environ` y similares);
- **prohibido** leer el entorno o las credenciales de otros procesos o contenedores;
- **prohibido** editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`;
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- el motor de pruebas es el que dice el plan (Pest con `./vendor/bin/pest`, por `~/bin/carga-segura`) y no se
  cambia.

**Fuente del portado**
- Se porta `laravel-muni-mfa` en el commit **4bc09b0** (origin/develop), solo por
  `git -C ~/Dev/muni/laravel-muni-mfa show 4bc09b0:<ruta>` o por `git -C … archive 4bc09b0 <rutas> | tar -x -C <dir temporal fuera de ambos repos>`.
- **Prohibido** escribir en `~/Dev/muni/laravel-muni-mfa`: ni checkout, ni worktree, ni fetch, ni commit.
- Su checkout local (develop @ a067582) está desactualizado: **no** es fuente.

**Renombres y limpieza**
- Al portar se aplican estos reemplazos:
  - `Muni\Mfa` → `Hefesto\Mfa`;
  - `muni-mfa` → `hefesto-mfa` (config, vistas, sesión, caché, limitadores, tags de publicación, HKDF);
  - `MuniMfaServiceProvider` → `HefestoMfaServiceProvider`;
  - `x-muni::` → `x-hefesto::`;
  - `Muni\Ui`/`muni-ui` → `Hefesto\Ui`/`hefesto-laravel-ui`;
  - `Muni\Shared` → `Hefesto\Shared`.
- Se quita todo valor municipal: «Municipalidad», «Graneros», «municipio», `municipalidadgraneros.cl`,
  `gob-escudo`, `gob-stripe`, `web-graneros`, `seguridad-graneros` y `dispositivos-graneros`.
- Nunca se copian `.env`, credenciales ni datos de muni.

**Carga**
- **Prohibido subir o exportar `CARGA_MAX_*`** (`CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` ni ninguna otra).
- Todo lo pesado va por `~/bin/carga-segura mfa-canales -- <comando>`, un trabajo a la vez.

**Git**
- Commits en español, Conventional Commits, **sin** `Co-Authored-By` ni atribución a IA, con
  `git -c core.fsmonitor=false commit --only -- <rutas>`.
- Nunca `git stash`. No leer `.env`. Sin secretos.

**Lo que no se toca**
- No se editan `.superpowers/minimax/*/plan.md`, ni los tests de aceptación (los bloques de código de este
  plan), ni los scripts de la skill.
- Si un test de aceptación no puede pasar por un nombre de muni distinto, escribe `bloqueo.md` con el detalle:
  el arquitecto corrige el test.

**Tests portados de muni**
- Mismo nombre de archivo, con el namespace cambiado.
- Los **helpers globales** de los tests portados se conservan con su nombre. Los de aceptación ya usan prefijos
  propios para no chocar («Cannot redeclare»).
- Un test de muni que dependa de un método de otro slug se porta en ese slug: hay una lista exacta en cada
  tarea.

**Adaptaciones autorizadas** de las aserciones de muni (cualquier otra requiere `bloqueo.md`):

| Aserción de muni | Pasa a | Por qué |
|---|---|---|
| `getSameSite() === 'lax'` (`MfaTrustedDeviceTest.php:56`) | `'strict'` | T4 |
| Presencia de `ip_hash` o `dispositivo` en la auditoría (`MfaAuditoriaTest`, `MfaDispositivosAuditoriaTest`) | Ausencia | Decisión 5 de la spec |
| Vigencia de 10 minutos | 5 | T6 |
| Tope diario `{30, 86400}` contando todo intento | Topes de fallos por hora y por día de T6 | T6 |
| `route('mfa.…')`, alias `mfa`, `auth.two_factor_verified`, `/verificar-mfa` | Nombres con prefijo de T2b | Coexistencia con acceso |
| Exención de todo token personal (`MfaTokensPersonalesTest`) | Solo abilities explícitas | MFA-02 |
| Recuperación o rescate bloqueados por `mfa-dia` | No bloqueados | MFA-01 |

**Dependencias de composer**
- Antes de cualquier suite: `~/bin/carga-segura mfa-canales -- composer install --no-interaction`.
- Si los paquetes privados `hefesto/laravel-ui` y `hefesto/laravel-shared` fallan por autenticación, usa
  `COMPOSER_AUTH` con `gh auth token --user buguenocesar92` **solo en el entorno de ese comando**.

**Trabajo previo de un constructor que murió a mitad** (1-dic): está respaldado en
`/home/cesar/ai-worktrees/.respaldos-planes/mfa-canales-constructor-muerto-20261201-2027/`
(`cambios.patch` contra la base de `base.txt`, más `sin-seguimiento.tgz` con los archivos nuevos). Puedes
reutilizarlo con `git apply --3way <ruta>/cambios.patch` y `tar -xzf <ruta>/sin-seguimiento.tgz`, pero
**nada de eso cuenta como hecho**: cada tarea se verifica entera con `verificar.sh` (rojo incluido) y se
commitea por tarea. No edites ese directorio.

## Diagnóstico

Los números de línea de Hefesto son del commit 5f23d43; los de muni, de 4bc09b0.

1. **Canales débiles encendidos por omisión.**
   - `config/hefesto-mfa.php:98-102` enciende Telegram (`HEFESTO_MFA_TELEGRAM_ENABLED`, omisión `true`). Muni
     los apaga (`config/muni-mfa.php:83,141`).
   - Las variables `HEFESTO_MFA_*` (`config/hefesto-mfa.php:100-130`) no coinciden con las `MFA_*` de muni.
   - Las usan además `src/Filament/Pages/MfaSettings.php:37-105`, `src/HefestoMfaServiceProvider.php:62-71` y
     `tests/Feature/MfaSettingsPageTest.php`.
2. **API distinta de muni.**
   - Hefesto tiene `src/Contracts/MfaChannelInterface.php:23-53` (`iniciar(): MfaChallenge`) y
     `src/Contracts/MfaChannelConDesafio.php:19-31`.
   - Muni tiene `Contratos\MetodoMfa`, `MfaChannelInterface extends MetodoMfa` (`iniciar(): void`),
     `MfaChannelConCodigo`, `MetodoMfaConDesafio`, `MetodoMfaDeUltimoRecurso` y `PoliticaDeMfa`.
   - Nada de lo de Hefesto posterior a v0.1.0 tiene etiqueta (`git ls-tree v0.1.0 -- src`: solo correo).
3. **Sesión anterior viva (S6).** Hefesto `src/Livewire/VerificarMfa.php:399,422` y muni
   `src/Support/DesafioMfa.php:118` y `src/Livewire/VerificarMfa.php:873` llaman `session()->regenerate()` sin
   `true`. Laravel no destruye el registro del id anterior en el almacén.
4. **Topes de intentos.** Muni `src/Support/DesafioMfa.php:78-94` y `src/Livewire/VerificarMfa.php:807-821`
   cuentan `mfa-dia:{id}` (30 en 86400 s) **antes** de comprobar, y lo comparten todos los métodos, incluidos
   la recuperación y el rescate (MFA-01).
   - Quien tiene la contraseña deja fuera a la víctima 24 h sin salida.
   - Un usuario legítimo con más de 30 ingresos en un día queda bloqueado.
   - Pero bajar la ventana a 1 h sin un tope largo sube el presupuesto de fuerza bruta de TOTP (crítica 12).
5. **Correo no atómico en muni.** `src/Livewire/VerificarMfa.php:865-880` comprueba y después limpia sin
   condición. Hefesto ya usaba un UPDATE condicional (`src/Support/CodigoPendiente.php:134-156`).
6. **Cookie de confianza.** Muni `src/Support/TrustedDevice.php:122-132` usa `muni_mfa_trusted_device`, sin
   `__Host-`, con `SameSite=lax`.
7. **TTL del correo.** `vigencia_minutos` = 10 (muni `config/muni-mfa.php:283`).
8. **Secretos en trazas.** Muni `src/Livewire/VerificarMfa.php:505` hace `report($error)` en un envío.
9. **Sin avisos por correo.** Muni solo tiene `CodigoDeAcceso`.
10. **Auditoría.** Hefesto `src/Support/Auditoria.php:16-20` no guarda IP (0.2.0), mientras que muni
    `src/Support/Auditoria.php:60-64` sí. Se conserva la decisión de Hefesto.
11. **Exención de tokens (MFA-02).**
    - Hefesto `src/Http/Middleware/ExigirSegundoFactor.php:182` exime un token con abilities vacías.
    - Muni `src/Http/Middleware/ExigirSegundoFactor.php:72,179` exime **cualquier** token personal.
12. **Choque con `hefesto-laravel-acceso`** (origin/develop 93df29d). Acceso registra:
    - el alias `mfa` (`src/HefestoAccesoServiceProvider.php:56`);
    - `mfa.verify` en `/verificar-mfa` (`:125-133`);
    - la marca `auth.two_factor_verified` (`src/Http/Middleware/TwoFactorAuthentication.php:43`).

    Muni y Hefesto usan los mismos nombres: instalados juntos, se pisan.
13. **`VerificarMfa` de muni depende de clases de otros slugs.** Importa `Canales\Telegram`,
    `Support\ChannelOtp` y `HasPasskeys` (`src/Livewire/VerificarMfa.php:24,31,44`), con ramas especiales para
    Telegram (`:184-187,235-250,606-612`). `MetodosDeVerificacion` lo usan tests de los cuatro slugs. También
    importan `StepUp`, `RefuerzoDeSesion`, `TrustedDevice`, `OfertaDeRespaldo`, `RescateDeCuenta` (T3–T5) y
    `Metodos\{Totp,Passkey}` (slug 2): T2b los porta por anticipado (ver T2b).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: **Strategy** (ya presente en muni y en Hefesto) y
  **Adapter** para los métodos que no son canales. No se introduce ninguno nuevo: se porta el diseño de muni.
- Casos concretos (más de 3): correo, recuperación, TOTP, passkey, Telegram y WhatsApp verifican una
  credencial detrás de la misma `VerificarMfa`, que elige en tiempo de ejecución con `SelectorDeMetodos`.
- **Strategy.** Regla de conveniencia: «Usa el patrón Strategy cuando quieras utilizar distintas variantes de
  un algoritmo dentro de un objeto y poder cambiar de un algoritmo a otro durante el tiempo de ejecución», y
  «cuando tengas muchas clases similares que solo se diferencien en la forma en que ejecutan cierto
  comportamiento». Enlace: https://refactoring.guru/es/design-patterns/strategy
- **Adapter** (`AdaptadorDeMetodoMfa`, `AdaptadorConDesafio`, `AdaptadorDeUltimoRecurso`). Regla de
  conveniencia: «Utiliza la clase adaptadora cuando quieras usar una clase existente, pero cuya interfaz no sea
  compatible con el resto del código». Enlace: https://refactoring.guru/es/design-patterns/adapter

## Tarea 1: canales débiles apagados por omisión y retiro de lo reemplazado

Es el primer commit tras el revert.

**Archivos:**
- `config/hefesto-mfa.php`;
- se borran: `src/Channels/{Telegram,WhatsApp}MfaChannel.php`,
  `src/Support/{TelegramLinkManager,TelegramBotClient,OtpChallengeStore,DefaultMfaPhoneNumberResolver}.php`,
  `src/Contracts/MfaPhoneNumberResolver.php`, `src/Http/Controllers/Telegram{Link,Webhook}Controller.php`,
  `src/Models/MfaTelegramLink.php`, `database/migrations/2026_11_17_000003_*`,
  `tests/Fixtures/migrations/2026_11_17_000003_*`, `resources/views/telegram/`, y
  `tests/Feature/{Telegram,WhatsApp}MfaTest.php`;
- se ajustan: `routes/web.php` (sin rutas de Telegram), `src/HefestoMfaServiceProvider.php` (sin esos
  canales), `src/Filament/Pages/MfaSettings.php` y su vista y `tests/Feature/MfaSettingsPageTest.php` (sin
  Telegram ni WhatsApp; esta página se borra entera en T3), `tests/Unit/MfaChannelRegistryTest.php`;
- `composer.json` (quita `chillerlan/php-qrcode` si nada lo usa; vuelve en el slug 2 si TOTP lo necesita);
- `tests/Feature/CanalesDebilesApagadosPorOmisionTest.php` (nuevo).

**Config.** El bloque `telegram` pasa a `canales.telegram` y el bloque `whatsapp` a `canales.whatsapp`:
- `'enabled' => VariableDeEntorno::interruptor(env('MFA_TELEGRAM_ENABLED'), false)`;
- `'enabled' => VariableDeEntorno::interruptor(env('MFA_WHATSAPP_ENABLED'), false)`.

Se quitan todas las `HEFESTO_MFA_*`.

**Test (escribir primero):**

```php
<?php

declare(strict_types=1);

/*
 * Telegram y WhatsApp son canales débiles (SIM swap, nube de terceros extranjeros): un sistema que instala
 * el paquete no los ofrece hasta que los enciende a propósito. Igual que muni (config/muni-mfa.php:83,141).
 */

function cdapConfigCon(array $entorno): array
{
    $antes = [];
    foreach ($entorno as $clave => $valor) {
        $antes[$clave] = getenv($clave);
        $valor === null ? putenv($clave) : putenv("{$clave}={$valor}");
        $_ENV[$clave] = $valor;
        $_SERVER[$clave] = $valor;
    }

    try {
        return require dirname(__DIR__, 2).'/config/hefesto-mfa.php';
    } finally {
        foreach ($antes as $clave => $valor) {
            $valor === false ? putenv($clave) : putenv("{$clave}={$valor}");
            unset($_ENV[$clave], $_SERVER[$clave]);
        }
    }
}

it('Telegram y WhatsApp vienen apagados sin variables de entorno', function (): void {
    $config = cdapConfigCon(['MFA_TELEGRAM_ENABLED' => null, 'MFA_WHATSAPP_ENABLED' => null]);

    expect($config['canales']['telegram']['enabled'])->toBeFalse()
        ->and($config['canales']['whatsapp']['enabled'])->toBeFalse();
});

it('una variable vacía no los enciende', function (): void {
    $config = cdapConfigCon(['MFA_TELEGRAM_ENABLED' => '', 'MFA_WHATSAPP_ENABLED' => '']);

    expect($config['canales']['telegram']['enabled'])->toBeFalse()
        ->and($config['canales']['whatsapp']['enabled'])->toBeFalse();
});

it('solo un valor explícito los enciende', function (): void {
    $config = cdapConfigCon(['MFA_TELEGRAM_ENABLED' => 'true', 'MFA_WHATSAPP_ENABLED' => '1']);

    expect($config['canales']['telegram']['enabled'])->toBeTrue()
        ->and($config['canales']['whatsapp']['enabled'])->toBeTrue();
});

it('no quedan variables HEFESTO_MFA_ en el código del paquete', function (): void {
    $raiz = dirname(__DIR__, 2);
    $salida = shell_exec('grep -rn "HEFESTO_MFA_" '.implode(' ', array_map('escapeshellarg', [
        $raiz.'/src', $raiz.'/config', $raiz.'/resources', $raiz.'/routes', $raiz.'/README.md',
    ])).' 2>/dev/null');

    expect(trim((string) $salida))->toBe('');
});
```

**Verificación:** `bash $S/verificar.sh mfa-canales-r4 1 '~/bin/carga-segura mfa-canales -- ./vendor/bin/pest'`.
Salida esperada: suite verde, incluido `CanalesDebilesApagadosPorOmisionTest` (4 passed).

## Tarea 2a: contratos, métodos de correo y recuperación, registro, selector, `ChannelOtp` y dependencias

**Archivos:** portar de muni:
- `src/Contratos/{MetodoMfa,MetodoMfaConDesafio,MetodoMfaDeUltimoRecurso,MfaChannelInterface,MfaChannelConCodigo,PoliticaDeMfa,PhoneNumberResolverInterface}.php`;
- `src/Metodos/{Email,Recuperacion}.php`;
- `src/Canales/{AdaptadorDeMetodoMfa,AdaptadorConDesafio,AdaptadorDeUltimoRecurso}.php`;
- `src/Support/{MfaChannelRegistry,SelectorDeMetodos,DesafioMfa,CodigoPendiente,CodigosDeRecuperacion,CerrojoDeCuenta,BajaDeMetodoRechazada,TopeDeEnviosAgotado,ClienteHttpSinEventos,ChannelOtp,Texto,VariableDeEntorno,MarcaDeVerificacion,RegistroDeActividad,ContratoDeRegistro}.php`
  y `src/Support/Topes/*`;
- migraciones `crear_codigos_mfa_recuperacion` y `purgar_los_codigos_mfa_en_claro`.

Se borran `src/Contracts/` y `src/Support/{MfaStepUp,TrustedDeviceManager,MfaRecoveryCodeManager,MfaSettingsRepository,MfaChallenge}.php`,
con sus modelos y migraciones sin etiqueta (`mfa_trusted_devices`, `mfa_recovery_codes` de Hefesto). Los de
muni los reemplazan en esta tarea o en T3 y T4.

**Dependencias.** Para que `VerificarMfa` y `MetodosDeVerificacion` (T2b) compilen sin ramas condicionales, este
slug instala ya las dependencias de muni (versiones verificadas en Packagist el 2026-12-01;
`spatie/laravel-passkeys` 1.8.2 pide `web-auth/webauthn-lib ^5.3`):
- `"spatie/laravel-passkeys": "^1.8"`;
- `"web-auth/webauthn-lib": "^5.3.1"`;
- `"pragmarx/google2fa": "^9.1"`.

Auditar el diff de `composer.lock`: sin paquetes inesperados y `composer audit` limpio. **No** se registran
TOTP ni passkey en el registro hasta el slug 2.

**Correcciones al portar:**
- `purgar_los_codigos_mfa_en_claro` **no** borra las huellas HMAC válidas (`^[0-9a-f]{64}$`); muni las borraba
  (`:43`).
- `Auditoria` conserva la de Hefesto (sin `ip_hash` ni `dispositivo`), con la lista blanca de propiedades de
  muni menos esas dos.
- `Console/CodigosDeRecuperacion.php` de Hefesto se conserva, adaptado a `Support\CodigosDeRecuperacion`.
- `ChannelOtp` (es la API para propagar, sección homónima de la spec) tiene las firmas de la spec, con
  `#[\SensitiveParameter]` en `$codigo`.

**Registro.** `MfaChannelRegistry` scoped, solo con `AdaptadorDeMetodoMfa(Email)` y
`AdaptadorDeUltimoRecurso(Recuperacion)`. Los slugs 2 y 3 insertan los demás en el orden de muni
(`src/MuniMfaServiceProvider.php:151-162`).

**Config.** `config/hefesto-mfa.php` adopta **todas** las claves de `config/muni-mfa.php` (4bc09b0) con sus
mismas variables de entorno, **con los valores de muni** (los cambios de valor van en T6), salvo `webauthn.*`
(slug 2). Se conservan `canales.telegram` y `canales.whatsapp` de T1, `abilities_exentas` y `marca.*`.

**Test de aceptación** `tests/Unit/CompatibilidadConMuniTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Contratos\MetodoMfa;
use Hefesto\Mfa\Contratos\MetodoMfaConDesafio;
use Hefesto\Mfa\Contratos\MetodoMfaDeUltimoRecurso;
use Hefesto\Mfa\Contratos\MfaChannelConCodigo;
use Hefesto\Mfa\Contratos\MfaChannelInterface;
use Hefesto\Mfa\Contratos\PhoneNumberResolverInterface;
use Hefesto\Mfa\Contratos\PoliticaDeMfa;

function ccmFirmas(string $interfaz): array
{
    $salida = [];
    foreach ((new ReflectionClass($interfaz))->getMethods() as $m) {
        if ($m->getDeclaringClass()->getName() !== $interfaz) {
            continue;
        }
        $params = array_map(
            fn (ReflectionParameter $p) => ($p->getType()?->__toString() ?? 'mixed').' $'.$p->getName(),
            $m->getParameters(),
        );
        $salida[$m->getName()] = implode(', ', $params).' : '.($m->getReturnType()?->__toString() ?? 'mixed');
    }
    ksort($salida);

    return $salida;
}

it('los contratos tienen las mismas firmas que laravel-muni-mfa 4bc09b0', function (): void {
    $auth = 'Illuminate\Contracts\Auth\Authenticatable';

    expect(ccmFirmas(MetodoMfa::class))->toBe([
        'etiqueta' => ' : string',
        'fuerza' => ' : int',
        'id' => ' : string',
        'quitar' => "{$auth} \$usuario, ?string \$identificador : void",
        'registrado' => "{$auth} \$usuario : bool",
        'registrar' => "{$auth} \$usuario, array \$datos : void",
        'verificar' => "{$auth} \$usuario, string \$credencial : bool",
    ])->and(ccmFirmas(MfaChannelInterface::class))->toBe([
        'clave' => ' : string',
        'disponiblePara' => "{$auth} \$usuario : bool",
        'etiqueta' => ' : string',
        'habilitado' => ' : bool',
        'iniciar' => "{$auth} \$usuario : void",
        'prioridad' => ' : int',
    ])->and(ccmFirmas(MfaChannelConCodigo::class))->toBe([
        'enviarCodigo' => "{$auth} \$usuario, string \$codigo : void",
    ])->and(ccmFirmas(MetodoMfaConDesafio::class))->toBe([
        'descartarDesafio' => ' : void',
    ])->and(ccmFirmas(MetodoMfaDeUltimoRecurso::class))->toBe([
        'fuerzaPara' => "{$auth} \$usuario : int",
    ])->and(ccmFirmas(PoliticaDeMfa::class))->toBe([
        'metodoMinimo' => "{$auth} \$usuario : ?string",
        'metodosPermitidos' => "{$auth} \$usuario : array",
    ])->and(ccmFirmas(PhoneNumberResolverInterface::class))->toBe([
        'resolve' => "{$auth} \$usuario : ?string",
    ]);

    expect(is_subclass_of(MfaChannelInterface::class, MetodoMfa::class))->toBeTrue()
        ->and(interface_exists('Hefesto\Mfa\Contracts\MfaChannelInterface'))->toBeFalse();
});

it('las claves de configuración del núcleo son las de muni', function (): void {
    foreach ([
        'enabled', 'ofrecer_respaldo', 'metodos_permitidos', 'metodo_minimo', 'show_code', 'vigencia_minutos',
        'intentos_por_minuto', 'intentos_por_dia.maximo', 'intentos_por_dia.segundos', 'fallos_por_codigo',
        'reenvios.maximo', 'reenvios.segundos', 'envios_por_ventana.maximo', 'envios_por_ventana.segundos',
        'rescate.vigencia_minutos', 'rescate.fallos', 'auditoria.canal', 'titulo', 'subtitulo', 'exentas',
        'ruta_de_salida', 'destino', 'eximir_tokens_personales', 'middleware',
        'canales.email.enabled', 'canales.email.priority', 'canales.recuperacion.enabled',
        'canales.recuperacion.priority', 'canales.telegram.enabled', 'canales.whatsapp.enabled',
    ] as $clave) {
        expect(config()->has('hefesto-mfa.'.$clave))->toBeTrue("falta hefesto-mfa.{$clave}");
    }
});

it('las variables de entorno del núcleo se llaman igual que en muni', function (): void {
    $fuente = file_get_contents(dirname(__DIR__, 2).'/config/hefesto-mfa.php');

    foreach ([
        'MFA_ENABLED', 'MFA_OFRECER_RESPALDO', 'MFA_SHOW_CODE', 'MFA_VIGENCIA_MINUTOS', 'MFA_INTENTOS_POR_MINUTO',
        'MFA_TOPE_DIARIO', 'MFA_TOPE_DIARIO_SEGUNDOS', 'MFA_FALLOS_POR_CODIGO', 'MFA_REENVIOS_MAXIMO',
        'MFA_REENVIOS_SEGUNDOS', 'MFA_ENVIOS_POR_VENTANA_MAXIMO', 'MFA_ENVIOS_POR_VENTANA_SEGUNDOS',
        'MFA_RESCATE_VIGENCIA_MINUTOS', 'MFA_RESCATE_FALLOS', 'MFA_TELEGRAM_ENABLED', 'MFA_WHATSAPP_ENABLED',
    ] as $variable) {
        expect($fuente)->toContain("'{$variable}'");
    }
});

it('no quedan restos municipales en src, config, resources ni routes', function (): void {
    $raiz = dirname(__DIR__, 2);
    $salida = shell_exec('grep -rniE "municipal|graneros|municipio|x-muni::|Muni\\\\\\\\Mfa|muni-mfa|muni_mfa" '
        .implode(' ', array_map('escapeshellarg', [$raiz.'/src', $raiz.'/config', $raiz.'/resources', $raiz.'/routes']))
        .' 2>/dev/null');

    expect(trim((string) $salida))->toBe('');
});
```

**Tests portados en T2a:** `Unit/{CodigoPendienteTest,ContadorDeIntentosTest,ContratoDeAuditoriaTest,MetodoMfaTest,MfaChannelRegistryTest,VariableDeEntornoTest,CiSinTokenEnDiscoTest}`,
`ContadorAtomicoEnRedisTest`, `ContadorEnRedisConPredisTest`, `AuditoriaActivitylog5Test`,
`CodigoMfaHasheadoTest` y `PurgaDeCodigosEnClaroTest`, con sus fixtures.

**Verificación:** `bash $S/verificar.sh mfa-canales-r4 2 '~/bin/carga-segura mfa-canales -- ./vendor/bin/pest tests/Unit'`.
Salida esperada: verde.

## Tarea 2b: `VerificarMfa`, `MetodosDeVerificacion` (servidor), middlewares, rutas y nombres únicos

**Archivos:** portar:
- `src/Livewire/{VerificarMfa,MetodosDeVerificacion}.php`;
- `src/Http/Middleware/{ExigirSegundoFactor,ExigirMfaVerificado}.php`;
- `src/Notifications/CodigoDeAcceso.php` y `src/Console/CodigoDeRescate.php`;
- `resources/views/{layout,verificar-mfa,metodos-de-verificacion}.blade.php` (la vista de métodos con un
  marcado **mínimo y funcional**; el slug 4 la rehace con el kit);
- `routes/web.php` y `HefestoMfaServiceProvider.php`.

**Sin ramas de otros slugs.** `VerificarMfa` y `MetodosDeVerificacion` se portan **sin** las ramas especiales
de Telegram (`VerificarMfa.php:184-187,235-250,606-612`) ni sus secciones de Telegram y WhatsApp. El slug 3
hace que Telegram cumpla `MfaChannelConCodigo` y lo trata igual que a WhatsApp.
- Las secciones de TOTP y passkey de `MetodosDeVerificacion` **sí** se portan (dependencias ya instaladas),
  aunque esos métodos no estén registrados todavía.
- PHPStan nivel 8 sin baseline debe pasar en este estado.

**Portado anticipado (resuelve el bloqueo de T2b del 2-dic; crítica de Opus aplicada).** `VerificarMfa` y
`MetodosDeVerificacion` de muni 4bc09b0 importan clases que este plan asignaba a tareas o slugs posteriores. Para
que T2b compile **sin stubs ni ramas condicionales**, T2b porta además, desde 4bc09b0 y solo con los renombres de
este plan, **exactamente esta lista cerrada** (cualquier otra clase que falte va por `bloqueo.md` con la clase y la
línea):
- de T4: `src/Support/{StepUp,RefuerzoDeSesion,TrustedDevice,ConfianzaSinDosFactores,OfertaDeRespaldo}.php`;
- de T5: `src/Support/RescateDeCuenta.php` y `src/Http/Middleware/CerrarSesionesRevocadas.php` (la clase, sin
  registrarla);
- del slug 2: `src/Metodos/{Totp,Passkey}.php`, `src/Metodos/Passkey/{ConfigurarCeremonia,GenerarOpcionesDeDesafio,GenerarOpcionesDeRegistro}.php`
  y `src/Http/Middleware/GastarDesafioDePasskey.php` (la clase, sin registrarla);
- `src/Contratos/DestinoTrasVerificar.php`.

Lo de Telegram y WhatsApp sigue fuera (`Canales\{Telegram,WhatsApp}`, `Support\Telegram*`, `TapadorDeTelegram`,
`EnvioPorTelegramFallido`, `TelegramWebhookController`); `PasskeyMfaController` y `GuionDePasskeys` son del slug 2.

**Lo que T2b NO registra ni porta** (el `HefestoMfaServiceProvider` y `routes/web.php` de muni se portan
recortados):
- de T3: el componente `hefesto-mfa.ajustes`, la ruta `hefesto-mfa.ajustes`, `Livewire\AjustesMfa`,
  `ExigirAccesoAjustesMfa` y `ReforzarSesionParaAjustes` (los enlaces `PoliticaDeMfa→PoliticaMfa` y `AjustesMfa`
  ya los commiteó T2a y se quedan: `SelectorDeMetodos` los resuelve);
- de T4/T5: el middleware `CerrarSesionesRevocadas` en el grupo `web` ni su prioridad, ninguno de los listeners
  `Login`, `Attempting`, `PasswordReset` y `eloquent.updated`, y **ninguna** de las migraciones
  `crear_dispositivos_mfa_confiables`, `agregar_respaldo_ofrecido_a_users`, `agregar_sesiones_validas_desde_a_users`
  y `sesiones_validas_desde_en_microsegundos`;
- del slug 2: ni `Totp` ni `Passkey` en el registro ni en el contenedor, ni la prioridad de
  `GastarDesafioDePasskey`, ni las rutas `hefesto-mfa.passkey.*`, ni `PasskeyMfaController`;
- del slug 3: la ruta del webhook de Telegram.

**Adaptación autorizada para que la pantalla funcione sin TOTP ni passkey registrados.** `render()` de muni llama
`$this->canal('totp')` y `$this->canal('passkey')` (`MetodosDeVerificacion.php:949,955`) y
`MfaChannelRegistry::obtener()` lanza `InvalidArgumentException` si la clave no existe (`MfaChannelRegistry.php:83`).
Se agrega `MfaChannelRegistry::tiene(string $clave): bool` y, en `MetodosDeVerificacion`, un
`habilitado(string $clave): bool` que da `false` si `tiene()` es falso. **Regla:** toda llamada a
`$this->canal('totp')` o `$this->canal('passkey')` (o `obtener('totp'|'passkey')`) en `MetodosDeVerificacion` y
`VerificarMfa` va detrás de `habilitado()` (en muni hay, entre otras, `:358,942,949,950,955,1176,1181`). Se
comprueba con `grep -n "canal('\(totp\|passkey\)')\|obtener('\(totp\|passkey\)')" src/Livewire/`: cada resultado
tiene que estar dentro de un `habilitado()` y se anota en el mensaje del commit. Las vistas solo llaman `route('…passkey…')` dentro de los `@if` de passkey habilitado.

**Rojo real en las tareas dueñas.** T3, T4, T5 y el slug 2 corren su prueba de aceptación con `--rojo` antes de
implementar, y tiene que salir roja de verdad. Si sale verde, `bloqueo.md`.

**Inventario verificable.** T2b crea `.superpowers/minimax/mfa-canales-r4/portado-anticipado.txt` con una línea por
clase portada por anticipado y su dueño (`T3`, `T4`, `T5`, `slug2`), y la lista va también en el mensaje del commit.
Cada tarea dueña de este slug quita sus líneas cuando su `verificar.sh` pasa; las del slug 2 quedan para ese slug.
La Tarea 8 exige que solo queden líneas `slug2`.

**Test de aceptación adicional de T2b** `tests/Feature/PortadoAnticipadoInerteTest.php` (T4 y T5 lo actualizan
cuando agregan sus migraciones; el slug 2 cuando registra TOTP y passkey):

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Livewire\MetodosDeVerificacion;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Support\MfaChannelRegistry;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Facades\Schema;

use function Pest\Livewire\livewire;

it('solo correo y recuperación quedan registrados', function (): void {
    $claves = array_map(
        static fn ($canal): string => $canal->clave(),
        app(MfaChannelRegistry::class)->registrados(),
    );

    expect($claves)->toEqualCanonicalizing(['email', 'recuperacion']);
});

it('el registro distingue lo registrado', function (): void {
    $registro = app(MfaChannelRegistry::class);

    expect($registro->tiene('email'))->toBeTrue()
        ->and($registro->tiene('totp'))->toBeFalse()
        ->and($registro->tiene('passkey'))->toBeFalse();
});

it('no hay rutas de passkey, Telegram ni ajustes todavía', function (): void {
    expect(Route::has('hefesto-mfa.passkey.options'))->toBeFalse()
        ->and(Route::has('hefesto-mfa.telegram.webhook'))->toBeFalse()
        ->and(Route::has('hefesto-mfa.ajustes'))->toBeFalse();
});

it('el paquete no publica todavía las migraciones de T4 y T5', function (): void {
    $migraciones = implode("\n", array_filter(
        (array) scandir(dirname(__DIR__, 2).'/database/migrations'),
        static fn ($archivo): bool => is_string($archivo),
    ));

    expect($migraciones)
        ->not->toContain('dispositivos_mfa_confiables')
        ->not->toContain('respaldo_ofrecido')
        ->not->toContain('sesiones_validas_desde')
        ->and(Schema::hasColumn('users', 'sesiones_validas_desde'))->toBeFalse();
});

it('la pantalla de métodos se muestra sin TOTP ni passkey', function (): void {
    $this->actingAs(Usuario::factory()->create());
    MarcaDeVerificacion::marcar('email');

    livewire(MetodosDeVerificacion::class)
        ->assertOk()
        ->assertSeeHtml('id="mfa-recuperacion-titulo"')
        ->assertDontSeeHtml('id="mfa-totp-titulo"')
        ->assertDontSeeHtml('id="mfa-passkey-titulo"');
});
```

Los `id` de los encabezados son los de la vista de muni 4bc09b0 (`metodos-de-verificacion.blade.php`, `mfa-totp-titulo`
en `:76`); la vista mínima de T2b los conserva. Cualquier cambio a este test va por `bloqueo.md`.

**Verificación de la Tarea 2 (T2a + T2b).** `verificar.sh` solo acepta números, así que T2a y T2b comparten el `2`:
los **dos** comandos exactos (el de `tests/Unit` de T2a y el de T2b) son obligatorios para dar la Tarea 2 por
verificada, más estos dos:
- `bash $S/verificar.sh mfa-canales-r4 2 '~/bin/carga-segura mfa-canales -- ./vendor/bin/pest tests/Feature/PortadoAnticipadoInerteTest.php'`;
- `bash $S/verificar.sh mfa-canales-r4 2 'grep -nE "(canal|obtener)\(.(totp|passkey).\)" src/Livewire/MetodosDeVerificacion.php src/Livewire/VerificarMfa.php'`
  (la salida queda en `verificacion.txt` para que el revisor compruebe que cada línea está detrás de `habilitado()`).

**Desvíos de T2a aceptados por el arquitecto (2-dic):** `spatie/laravel-activitylog` pasa a `^4.12 || ^5.0`
(como muni; lo exige `AuditoriaActivitylog5Test`); la aserción de `PurgaDeCodigosEnClaroTest` pasa a
`LIKE '$2y$%'` (consecuencia de que la purga ya no borra las huellas HMAC válidas); T2a ya portó
`Support/{AjustesMfa,PoliticaMfa,MenuDeAjustesMfa}` y sus enlaces en el proveedor (van a `portado-anticipado.txt`
con dueño `T3`), y la tabla `mfa_dispositivos_confiables` en el fixture de `users` (T4 la usa).

**Trabajo parcial de T2b** del constructor anterior: `.superpowers/minimax/mfa-canales/mfa-canales-t2b-parcial.{patch,tgz}`
(renombres de rutas, variables CSS `--hf-`, `data-hf-theme`, clave de sesión y MFA-02). Reutilizable; no cuenta
como hecho hasta verificarlo con `verificar.sh`. **El `ExigirSegundoFactor` del parche se descarta:** MFA-02 se
aplica sobre el de Hefesto, como dice la sección MFA-02.

**Nombres únicos** para convivir con `hefesto-laravel-acceso` (diagnóstico 12; la regla «solo cambia el
prefijo»: muni pasará a `muni-mfa.*`):
- **Alias de middleware:** `hefesto-mfa` y `hefesto-mfa.verificado`. **No** se registra `mfa` ni
  `mfa.verificado`.
- **Nombres de ruta (T2b):** `hefesto-mfa.verify`, `hefesto-mfa.metodos` y `hefesto-mfa.respaldo`. Llegan después,
  con el mismo prefijo: `hefesto-mfa.ajustes` (T3), `hefesto-mfa.passkey.{options,verify,register.options,register}`
  (slug 2) y `hefesto-mfa.telegram.webhook` (slug 3).
- **Paths:** bajo `config('hefesto-mfa.prefijo_de_rutas', 'mfa')`. En T2b: `/mfa/verificar`, `/mfa/metodos` y
  `/mfa/respaldo`. Después: `/mfa/ajustes` (T3), `/mfa/verificar/passkey/{opciones,verificar}`,
  `/mfa/metodos/passkey/opciones` y `/mfa/metodos/passkey` (slug 2), y `/mfa/telegram/webhook` (slug 3). Ninguno
  es `/verificar-mfa`.
- **Sesión:** `MarcaDeVerificacion::CLAVE = 'hefesto-mfa.verificado'`, y toda llave de sesión del paquete
  empieza con `hefesto-mfa.`.
- **Componentes Livewire:** `hefesto-mfa.verificar` y `hefesto-mfa.metodos-de-verificacion` en T2b;
  `hefesto-mfa.ajustes` en T3.
- **`prefijo_de_rutas`:** clave nueva de config (`'mfa'`).

**MFA-02** en `ExigirSegundoFactor`.
- Se conserva la lógica de abilities de Hefesto (`src/Http/Middleware/ExigirSegundoFactor.php:141-195`), no la
  de muni, y se **quita** la rama de abilities vacías (`:182`).
- Un token personal se exime solo si:
  - `eximir_tokens_personales=true`;
  - sus abilities no están vacías;
  - no contienen `*`;
  - todas están en `abilities_exentas`, y esa lista tampoco está vacía.
- Se corrigen el docblock y el comentario de config.

**Tests de aceptación.**

`tests/Feature/CoexistenciaConAccesoTest.php` (el stub replica los nombres de acceso; no se agrega la
dependencia):

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\HefestoMfaServiceProvider;
use Hefesto\Mfa\Http\Middleware\ExigirSegundoFactor;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Illuminate\Routing\Router;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\ServiceProvider;

/** Replica lo que registra hefesto/laravel-acceso 93df29d: alias `mfa`, ruta `mfa.verify` en /verificar-mfa. */
final class CoexAccesoDePrueba extends ServiceProvider
{
    public function boot(): void
    {
        $this->app->make(Router::class)->aliasMiddleware('mfa', \stdClass::class);
        Route::middleware(['web'])->get('/verificar-mfa', fn () => 'pantalla de acceso')->name('mfa.verify');
    }
}

it('convive con hefesto-laravel-acceso registrado antes o después, sin pisarse', function (string $orden): void {
    if ($orden === 'acceso-despues') {
        $this->app->register(CoexAccesoDePrueba::class);
    } else {
        $this->app->register(CoexAccesoDePrueba::class, true);
        $this->app->register(HefestoMfaServiceProvider::class, true);
    }
    app('router')->getRoutes()->refreshNameLookups();

    $alias = app(Router::class)->getMiddleware();

    expect($alias['hefesto-mfa'] ?? null)->toBe(ExigirSegundoFactor::class)
        ->and(Route::has('hefesto-mfa.verify'))->toBeTrue()
        ->and(route('hefesto-mfa.verify', [], false))->toBe('/mfa/verificar')
        ->and(MarcaDeVerificacion::CLAVE)->toBe('hefesto-mfa.verificado');

    $this->get('/verificar-mfa')->assertOk()->assertSee('pantalla de acceso');
})->with(['acceso-despues', 'acceso-antes']);

it('el paquete no registra el alias genérico mfa ni la ruta /verificar-mfa', function (): void {
    $fuente = file_get_contents(dirname(__DIR__, 2).'/src/HefestoMfaServiceProvider.php')
        .file_get_contents(dirname(__DIR__, 2).'/routes/web.php');

    expect($fuente)->not->toMatch("/aliasMiddleware\\(\\s*'mfa'/")
        ->and($fuente)->not->toMatch("/aliasMiddleware\\(\\s*'mfa\\.verificado'/")
        ->and($fuente)->not->toContain("'/verificar-mfa'");
});
```

`tests/Feature/TokensPersonalesNoEximenPorOmisionTest.php` (MFA-02):

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Tests\Fixtures\UsuarioConTokens;

beforeEach(function (): void {
    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.eximir_tokens_personales', true);
});

function tpneExigeConToken(array $abilities): bool
{
    $cuenta = UsuarioConTokens::factory()->create();
    $token = $cuenta->createToken('prueba', $abilities);

    $respuesta = test()->withHeader('Authorization', 'Bearer '.$token->plainTextToken)->get('/admin');

    return $respuesta->isRedirect()
        && str_contains((string) $respuesta->headers->get('Location'), '/mfa/verificar');
}

it('un token con abilities vacías NO se exime', function (): void {
    expect(tpneExigeConToken([]))->toBeTrue();
});

it('un token con * nunca se exime, aunque * esté en la lista', function (): void {
    config()->set('hefesto-mfa.abilities_exentas', ['*']);

    expect(tpneExigeConToken(['*']))->toBeTrue();
});

it('con la lista de exentas vacía, ningún token se exime', function (): void {
    config()->set('hefesto-mfa.abilities_exentas', []);

    expect(tpneExigeConToken(['reportes:leer']))->toBeTrue();
});

it('solo se exime un token cuyas abilities están TODAS en la lista explícita', function (): void {
    config()->set('hefesto-mfa.abilities_exentas', ['reportes:leer']);

    expect(tpneExigeConToken(['reportes:leer']))->toBeFalse()
        ->and(tpneExigeConToken(['reportes:leer', 'usuarios:borrar']))->toBeTrue();
});
```

`UsuarioConTokens` y la autenticación por token del panel de prueba ya existen en Hefesto
(`tests/Fixtures/UsuarioConTokens.php`, `MfaTokensPersonalesTest`). Si `/admin` no autentica por bearer en el
arnés, se agrega **en `tests/Fixtures`** (no en estas aserciones) la ruta o el guard que usa
`MfaTokensPersonalesTest`, y se anota en `verificacion.txt`.

**Tests portados en T2b:** `CodigoDeAccesoCifradoEnColaTest`, `CodigoDeAccesoSeEnviaTest`,
`CodigoDeAccesoTest`, `MensajesDeTiempoTest`, `MfaApagadoNoMarcaTest`, `MfaAvisoDelSistemaTest`,
`MfaCanalDeAuditoriaTest`, `MfaCodigoAnuladoTest`, `MfaCodigoDeRecuperacionEnDesafioTest`,
`MfaCodigoDeRescateTest`, `MfaCodigoEnPantallaTest`, `MfaCodigoVisibleSoloEnDesarrolloTest`,
`MfaColaCaidaTest`, `MfaDescargasDelPanelTest`, `MfaDestinoDelSistemaTest`, `MfaDestinoTrasVerificarTest`,
`MfaExencionesMemoizadasTest`, `MfaExencionesTest`, `MfaFuerzaBrutaTest`, `MfaLivewireDePuntaAPuntaTest`,
`MfaMarcaPorCuentaTest`, `MfaPropiedadesBloqueadasTest`, `MfaProtegeAccionesTest`, `MfaRecuperacionTest`,
`MfaReenvioDeCodigoTest`, `MfaReenvioFallidoCarreraTest`, `MfaRegeneraSesionTest`, `MfaRutaDeSalidaTest`,
`MfaSeleccionTest`, `MfaSinAdopcionNoCambiaNadaTest`, `MfaSuperficieDelComponenteTest`,
`MfaTokensPersonalesTest` (adaptado a MFA-02), `MfaTopeAlRecargarTest`, `PantallaAccesibleTest`,
`PantallaTemaYContrasteTest`, `ProveedorTest`, `PublicacionTest`, `RescateDelPanelTest`,
`SegundoFactorEnProduccionTest`, `TopesPorVariableDeEntornoTest`, `MigracionesDe126Test` y `MfaAuditoriaTest`
(adaptado). También el fixture `UsuarioConCorteComoFecha`.

**Se difieren:**
- al slug 2: `MfaTopesTodosLosMetodosTest`, `MfaDesafioPorMetodoTest` (si usa TOTP o passkey) y los de
  `MetodosDeVerificacion` con TOTP o passkey;
- al slug 3: los de Telegram y WhatsApp.

**Hefesto que se conserva:** `DocumentacionTest`, `CiCorreEnElXeonTest`, **`MfaOctaneSinEstadoResidualTest`**
(adaptado a los estáticos `DesafioMfa::$ultimoMotivo` y `Auditoria`), y el código de `MfaTokensPersonalesTest`
que muni no cubre. Los demás de Hefesto huérfanos se borran, y la lista va en el mensaje del commit con el
motivo de cada uno. `MfaTopeDiarioTest` (de los dos) lo reemplaza `TopesDeFallosTest` (T6).

**Verificación:** `bash $S/verificar.sh mfa-canales-r4 2 '~/bin/carga-segura mfa-canales -- ./vendor/bin/pest'`.
Salida esperada: verde.

## Tarea 3: política y ajustes en caliente (portado)

**Archivos:** portar:
- `src/Support/{PoliticaMfa,AjustesMfa,AjusteMfaNoPermitido,MenuDeAjustesMfa}.php`;
- `src/Livewire/AjustesMfa.php` y `src/Http/Middleware/ExigirAccesoAjustesMfa.php`;
- `resources/views/ajustes-mfa.blade.php`;
- la migración `crear_ajustes_mfa` y la ruta `hefesto-mfa.ajustes`.

Más:
- binding `PoliticaDeMfa → PoliticaMfa`;
- se borran `src/Filament/Pages/MfaSettings.php`, su vista, `MfaSettingsPageTest.php`, la migración de
  Hefesto `2026_11_17_000005_*` (la reemplaza la de muni, misma tabla, sin etiqueta previa) y la clave
  `superadmin_gate` (la reemplazan `ajustes.rol`/`ajustes.autorizar`).

**Tests portados:** `AjustesGobiernanCanalesRealesTest`, `AjustesRespetanElMinimoTest`,
`AjustesRespetanLaPoliticaPropiaTest`, `MfaAjustesMigracionTest`, `MfaAjustesPanelTest`,
`MfaQuitarRespetaLaPoliticaTest`, `MfaBajaAtomicaTest`, `Unit/AjustesMfaTest` y `Unit/MenuDeAjustesMfaTest`.
`AjustesExigenFactorFuerteTest` y `AjustesPidenElFactorQueFaltaTest` van al slug 2, porque necesitan un factor
fuerte.

**Verificación:** `bash $S/verificar.sh mfa-canales-r4 3 '~/bin/carga-segura mfa-canales -- ./vendor/bin/pest'`.

## Tarea 4: step-up, refuerzo y dispositivos confiables (portado + cookie `__Host-` Strict)

**Archivos:** portar:
- `src/Support/{StepUp,RefuerzoDeSesion,TrustedDevice,ConfianzaSinDosFactores,OfertaDeRespaldo}.php`;
- `src/Http/Middleware/ReforzarSesionParaAjustes.php`;
- las migraciones `crear_dispositivos_mfa_confiables` y `agregar_respaldo_ofrecido_a_users`;
- `step_up.*`.

**Corrección:**
- `step_up.cookie` = `'__Host-hefesto_mfa_trusted_device'`.
- La cookie lleva `secure=true`, `httpOnly=true`, `path='/'`, `domain=null` y `sameSite='strict'`.
- `TrustedDevice::nombre()` antepone `__Host-` si la configuración no lo trae.

**Test de aceptación** `tests/Feature/CookieDeConfianzaHostStrictTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Support\TrustedDevice;
use Hefesto\Mfa\Tests\Fixtures\Usuario;

it('la cookie de dispositivo confiable lleva __Host-, Secure, HttpOnly, path / sin dominio y SameSite=Strict', function (): void {
    $this->actingAs(Usuario::factory()->create());

    $cookie = confiarDispositivoDePrueba('Navegador de prueba');

    expect($cookie->getName())->toStartWith('__Host-')
        ->and($cookie->isSecure())->toBeTrue()
        ->and($cookie->isHttpOnly())->toBeTrue()
        ->and($cookie->getPath())->toBe('/')
        ->and($cookie->getDomain())->toBeNull()
        ->and(strtolower((string) $cookie->getSameSite()))->toBe('strict');
});

it('una configuración sin el prefijo no lo quita', function (): void {
    config()->set('hefesto-mfa.step_up.cookie', 'mi_cookie');

    expect(TrustedDevice::nombre())->toBe('__Host-mi_cookie');
});
```

`confiarDispositivoDePrueba()` es el helper de muni (`tests/Pest.php:114`). Si `CookieDelNavegador` no expone
esos métodos, el **helper** devuelve la `Symfony\Component\HttpFoundation\Cookie` subyacente. No se debilitan
las aserciones.

**Tests portados:** `MfaStepUpTest`, `StepUpCaducaLasMarcasTest`, `StepUpNoCuentaLaRecuperacionTest`,
`MfaTrustedDeviceTest` (lax → strict), `MfaDispositivosAuditoriaTest` (sin `ip_hash` ni `dispositivo`),
`RefuerzoDeSesionTest`, `MfaRespaldoCuentaNuevaTest`, `MfaRespaldoMigracionTest` y `MfaCambioDeEntradaTest`.
Los que necesiten un segundo canal real se difieren al slug 2, anotados en `verificacion.txt`.

**Verificación:** `bash $S/verificar.sh mfa-canales-r4 4 '~/bin/carga-segura mfa-canales -- ./vendor/bin/pest'`.

## Tarea 5: corte de sesiones y rescate (portado)

**Archivos:** portar:
- `src/Http/Middleware/CerrarSesionesRevocadas.php` y `src/Support/RescateDeCuenta.php`;
- las migraciones `agregar_sesiones_validas_desde_a_users` y `sesiones_validas_desde_en_microsegundos`;
- los listeners de `Login`, `Attempting`, `PasswordReset` y `eloquent.updated` de la contraseña (muni
  `src/MuniMfaServiceProvider.php:295-366`).

**Tests portados:** `CerrarSesionesRevocadasTest`, `CorteDeSesionesPorGuardTest` y `CorteEnMicrosegundosTest`.

**Test de aceptación** `tests/Feature/CambioDeContrasenaCortaSesionesYDispositivosTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Support\TrustedDevice;
use Hefesto\Mfa\Tests\Fixtures\Usuario;

it('cambiar la contraseña revoca los dispositivos confiables y fija el corte de sesiones', function (): void {
    $cuenta = Usuario::factory()->create();
    $this->actingAs($cuenta);
    confiarDispositivoDePrueba('Navegador de prueba');

    expect(TrustedDevice::dispositivos($cuenta))->toHaveCount(1);

    $cuenta->forceFill(['password' => 'otra-clave-larga-123'])->save();

    expect(TrustedDevice::dispositivos($cuenta->fresh()))->toHaveCount(0)
        ->and($cuenta->fresh()->getAttribute('sesiones_validas_desde'))->not->toBeNull();
});
```

**Verificación:** `bash $S/verificar.sh mfa-canales-r4 5 '~/bin/carga-segura mfa-canales -- ./vendor/bin/pest'`.

## Tarea 6: correcciones de seguridad del núcleo

**Archivos:** `src/Support/DesafioMfa.php`, `src/Livewire/VerificarMfa.php`, `src/Support/CodigoPendiente.php`,
`src/Support/Topes/*`, `src/Http/Middleware/ExigirSegundoFactor.php` y `config/hefesto-mfa.php`.

1. **S6.** Toda llamada `->regenerate()` del flujo MFA pasa a `->regenerate(true)`.
2. **Topes de fallos (MFA-01 y crítica 12).**
   - `ContadorDeIntentos` gana `public function actual(string $clave): int;` en los dos contadores. Lee sin
     incrementar y devuelve 0 si la llave venció.
   - Para los métodos **adivinables** (correo, TOTP y, en el slug 3, Telegram y WhatsApp) hay **dos**
     ventanas de fallos por cuenta. Antes de comprobar se **consultan** (`actual(...) >= maximo` → rechazo) y
     se **incrementan solo si la credencial falla**. Un acierto no consume.
     - `intentos_por_hora = ['maximo' => VariableDeEntorno::entero(env('MFA_TOPE_HORA'), 30), 'segundos' => VariableDeEntorno::entero(env('MFA_TOPE_HORA_SEGUNDOS'), 3600)]`,
       llave `mfa-hora:{id}`, motivo `demasiados_intentos_hora`;
     - `intentos_por_dia = ['maximo' => VariableDeEntorno::entero(env('MFA_TOPE_DIARIO'), 100), 'segundos' => VariableDeEntorno::entero(env('MFA_TOPE_DIARIO_SEGUNDOS'), 86400)]`,
       llave `mfa-dia:{id}`, motivo `demasiados_intentos_hoy`.
   - Al cruzar cada umbral se audita **una vez** (`mfa.fallido` con el motivo).
   - El tope por minuto (`mfa:{id}`) sigue contando todo intento.
   - **Fuera de las dos ventanas:**
     - **la recuperación y el rescate** (MFA-01). Tienen su propio tope corto:
       `recuperacion.intentos = ['maximo' => VariableDeEntorno::entero(env('MFA_RECUPERACION_MAXIMO'), 5), 'segundos' => VariableDeEntorno::entero(env('MFA_RECUPERACION_SEGUNDOS'), 900)]`,
       llave `mfa-recuperacion:{id}`. Acertar la limpia.
     - **la passkey** (no adivinable). Conserva su limitador por minuto.
   - Con esto, quien tiene la contraseña no deja a la víctima sin salida: la recuperación, el rescate y la
     passkey siguen entrando.
3. **TTL.** `vigencia_minutos = VariableDeEntorno::entero(env('MFA_VIGENCIA_MINUTOS'), 5)`.
4. **Consumo atómico del correo.**
   - `CodigoPendiente::consumir(Model $usuario, string $huellaLeida): bool` hace un UPDATE condicional sobre
     `two_factor_code = $huellaLeida` y exige exactamente 1 fila afectada.
   - El camino del correo verifica con la huella **leída del modelo en memoria**:
     `comprobar(...) && consumir($usuario, $huellaLeida)`.
5. **Trazas.** `#[\SensitiveParameter]` en todo parámetro que reciba un código, secreto, credencial,
   teléfono, chat_id o token, en contratos **e** implementaciones.
6. **API del OTP.** `ChannelOtp::comprobar` anota `codigo_anulado` en `DesafioMfa::anotarMotivo` al anular.

**Tests de aceptación (escribir primero; correr `--rojo` antes del cambio).**

`tests/Feature/RegeneraSesionDestruyeLaAnteriorTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Support\CodigosDeRecuperacion;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Notification;

use function Pest\Livewire\livewire;

beforeEach(function (): void {
    config()->set('hefesto-mfa.enabled', true);
    Notification::fake();
    $this->cuenta = Usuario::factory()->create();
    $this->cuenta->forceFill([
        'two_factor_code' => huellaDe($this->cuenta, '123456'),
        'two_factor_expires_at' => now()->addMinutes(5),
    ])->save();
    $this->actingAs($this->cuenta);
});

it('tras el segundo factor, el id anterior ya no existe en el almacén de sesiones (S6)', function (): void {
    $almacen = session()->getHandler();
    $anterior = session()->getId();
    $almacen->write($anterior, serialize(['plantado' => 'por un atacante']));

    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar');

    expect(session()->getId())->not->toBe($anterior)
        ->and($almacen->read($anterior))->toBe('')
        ->and(MarcaDeVerificacion::estaVerificada())->toBeTrue();
})->group('seguridad');

it('el código de recuperación también destruye la sesión anterior', function (): void {
    $codigos = app(CodigosDeRecuperacion::class)->generar($this->cuenta);
    $almacen = session()->getHandler();
    $anterior = session()->getId();
    $almacen->write($anterior, serialize(['plantado' => 'x']));

    livewire(VerificarMfa::class)->set('metodo', 'recuperacion')->set('code', $codigos[0])->call('verificar');

    expect($almacen->read($anterior))->toBe('')
        ->and(MarcaDeVerificacion::estaVerificada())->toBeTrue();
})->group('seguridad');

it('no queda ninguna llamada ->regenerate() sin destruir en src', function (): void {
    $salida = shell_exec('grep -rnE "->regenerate\\(\\)" '.escapeshellarg(dirname(__DIR__, 2).'/src'));

    expect(trim((string) $salida))->toBe('');
});
```

`tests/Feature/TopesDeFallosTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;

use function Pest\Livewire\livewire;

beforeEach(function (): void {
    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.intentos_por_minuto', 1000);
    config()->set('hefesto-mfa.fallos_por_codigo', 1000);
    config()->set('hefesto-mfa.intentos_por_hora', ['maximo' => 3, 'segundos' => 3600]);
    config()->set('hefesto-mfa.intentos_por_dia', ['maximo' => 5, 'segundos' => 86400]);
    Notification::fake();
    $this->cuenta = Usuario::factory()->create();
    $this->actingAs($this->cuenta);
});

function tdfSembrar(Usuario $cuenta): void
{
    $cuenta->forceFill([
        'two_factor_code' => huellaDe($cuenta, '123456'),
        'two_factor_expires_at' => now()->addMinutes(5),
    ])->save();
}

function tdfFallar(int $veces): void
{
    foreach (range(1, $veces) as $vez) {
        livewire(VerificarMfa::class)->set('code', '000000')->call('verificar');
    }
}

it('acertar no consume cupo: cuatro ingresos correctos seguidos con tope de 3 por hora', function (): void {
    foreach (range(1, 4) as $vez) {
        session()->forget(MarcaDeVerificacion::CLAVE);
        tdfSembrar($this->cuenta);
        livewire(VerificarMfa::class)->set('code', '123456')->call('verificar');
        expect(MarcaDeVerificacion::estaVerificada())->toBeTrue("falló el ingreso {$vez}");
    }
});

it('tres fallos en la hora bloquean aunque después llegue el código correcto', function (): void {
    tdfSembrar($this->cuenta);
    tdfFallar(3);

    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar');
    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('pasada la hora se vuelve a poder, pero el tope de 24 h acumula y corta la fuerza bruta lenta', function (): void {
    tdfSembrar($this->cuenta);
    tdfFallar(3);
    $this->travel(3601)->seconds();
    tdfSembrar($this->cuenta);
    tdfFallar(2);                                  // 5 en el día: cruza el tope diario de 5
    $this->travel(3601)->seconds();
    tdfSembrar($this->cuenta);

    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar');
    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();

    $this->travel(86400)->seconds();
    tdfSembrar($this->cuenta);
    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar');
    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue();
});

it('cruzar cada umbral se audita una sola vez', function (): void {
    tdfSembrar($this->cuenta);
    tdfFallar(6);

    expect(DB::table('activity_log')->where('event', 'mfa.fallido')
        ->where('properties', 'like', '%demasiados_intentos_hora%')->count())->toBe(1);
});

it('los valores por omisión son 30 por hora y 100 por día, con TTL de 5 minutos', function (): void {
    $config = require dirname(__DIR__, 2).'/config/hefesto-mfa.php';

    expect($config['intentos_por_hora'])->toBe(['maximo' => 30, 'segundos' => 3600])
        ->and($config['intentos_por_dia'])->toBe(['maximo' => 100, 'segundos' => 86400])
        ->and($config['vigencia_minutos'])->toBe(5);
});
```

`tests/Feature/RecuperacionNoQuedaBloqueadaTest.php` (MFA-01):

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Support\CodigoPendiente;
use Hefesto\Mfa\Support\CodigosDeRecuperacion;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Notification;

use function Pest\Livewire\livewire;

beforeEach(function (): void {
    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.intentos_por_minuto', 3);
    config()->set('hefesto-mfa.intentos_por_hora', ['maximo' => 3, 'segundos' => 3600]);
    config()->set('hefesto-mfa.intentos_por_dia', ['maximo' => 3, 'segundos' => 86400]);
    config()->set('hefesto-mfa.fallos_por_codigo', 1000);
    Notification::fake();
    $this->cuenta = Usuario::factory()->create();
    $this->cuenta->forceFill([
        'two_factor_code' => huellaDe($this->cuenta, '123456'),
        'two_factor_expires_at' => now()->addMinutes(5),
    ])->save();
    $this->actingAs($this->cuenta);
});

function rnqbAgotarOtp(): void
{
    foreach (range(1, 6) as $vez) {
        livewire(VerificarMfa::class)->set('code', '000000')->call('verificar');
    }
    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar');
    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
}

it('con los topes de OTP agotados por un tercero, el código de recuperación sigue entrando', function (): void {
    $codigos = app(CodigosDeRecuperacion::class)->generar($this->cuenta);
    rnqbAgotarOtp();

    livewire(VerificarMfa::class)->set('metodo', 'recuperacion')->set('code', $codigos[0])->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue();
});

it('con los topes de OTP agotados, el código de rescate sigue entrando', function (): void {
    rnqbAgotarOtp();
    $rescate = CodigoPendiente::generarDeRescate($this->cuenta);

    livewire(VerificarMfa::class)->set('code', $rescate)->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue();
});

it('la recuperación tiene su propio tope corto: 5 fallos y espera 15 minutos', function (): void {
    $codigos = app(CodigosDeRecuperacion::class)->generar($this->cuenta);
    foreach (range(1, 5) as $vez) {
        livewire(VerificarMfa::class)->set('metodo', 'recuperacion')->set('code', 'AAAA-AAAA')->call('verificar');
    }

    livewire(VerificarMfa::class)->set('metodo', 'recuperacion')->set('code', $codigos[0])->call('verificar');
    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();

    $this->travel(901)->seconds();
    livewire(VerificarMfa::class)->set('metodo', 'recuperacion')->set('code', $codigos[1])->call('verificar');
    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue();
});
```

`tests/Feature/CorreoAbusoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Support\CodigoPendiente;
use Hefesto\Mfa\Support\MarcaDeVerificacion;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;

use function Pest\Livewire\livewire;

beforeEach(function (): void {
    config()->set('hefesto-mfa.enabled', true);
    config()->set('hefesto-mfa.intentos_por_minuto', 1000);
    Notification::fake();
    $this->cuenta = Usuario::factory()->create();
    $this->cuenta->forceFill([
        'two_factor_code' => huellaDe($this->cuenta, '123456'),
        'two_factor_expires_at' => now()->addMinutes(5),
    ])->save();
    $this->actingAs($this->cuenta);
});

it('fuerza bruta: tras fallos_por_codigo fallos el código se anula y el correcto ya no sirve', function (): void {
    config()->set('hefesto-mfa.fallos_por_codigo', 5);
    foreach (range(1, 5) as $vez) {
        livewire(VerificarMfa::class)->set('code', str_pad((string) $vez, 6, '0', STR_PAD_LEFT))->call('verificar');
    }

    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse()
        ->and($this->cuenta->fresh()->getAttribute('two_factor_code'))->toBeNull();
});

it('reuso: un código ya usado no vuelve a servir', function (): void {
    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar');
    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue();

    session()->forget(MarcaDeVerificacion::CLAVE);
    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('vencido: a los 5 minutos el código ya no sirve', function (): void {
    $this->travel(5 * 60 + 1)->seconds();

    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('carrera por la pantalla: si otra petición ya consumió el código, esta no marca la sesión', function (): void {
    // La cuenta en memoria (la del guard) todavía tiene la huella; en la base ya la consumió otra petición.
    DB::table('users')->where('id', $this->cuenta->id)->update(['two_factor_code' => null, 'two_factor_expires_at' => null]);

    livewire(VerificarMfa::class)->set('code', '123456')->call('verificar');

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
});

it('consumir es condicional: la misma huella solo se consume una vez', function (): void {
    $huella = (string) $this->cuenta->getAttribute('two_factor_code');

    expect(CodigoPendiente::consumir($this->cuenta, $huella))->toBeTrue()
        ->and(CodigoPendiente::consumir($this->cuenta, $huella))->toBeFalse();
});

it('la huella guardada nunca es el código en claro', function (): void {
    expect((string) $this->cuenta->getAttribute('two_factor_code'))->not->toContain('123456')
        ->toMatch('/\A[0-9a-f]{64}\z/');
});
```

`tests/Feature/ChannelOtpContratoTest.php` (la API para propagar):

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Support\ChannelOtp;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Cache;

beforeEach(function (): void {
    config()->set('hefesto-mfa.fallos_por_codigo', 3);
    $this->otp = app(ChannelOtp::class);
    $this->cuenta = Usuario::factory()->create();
});

it('genera seis dígitos y en la caché queda solo una huella, nunca el código', function (): void {
    $codigo = $this->otp->generar($this->cuenta, 'sms-de-prueba');

    expect($codigo)->toMatch('/\A\d{6}\z/')
        ->and(json_encode(Cache::get($this->otp->clave($this->cuenta, 'sms-de-prueba'))))->not->toContain($codigo);
});

it('un solo uso', function (): void {
    $codigo = $this->otp->generar($this->cuenta, 'c');

    expect($this->otp->comprobar($this->cuenta, 'c', $codigo))->toBeTrue()
        ->and($this->otp->comprobar($this->cuenta, 'c', $codigo))->toBeFalse();
});

it('vence a los vigencia_minutos (5 por omisión)', function (): void {
    expect($this->otp->minutosDeVigencia())->toBe(5);
    $codigo = $this->otp->generar($this->cuenta, 'c');
    $this->travel(5 * 60 + 1)->seconds();

    expect($this->otp->comprobar($this->cuenta, 'c', $codigo))->toBeFalse();
});

it('fuerza bruta: tras fallos_por_codigo fallos se anula y el correcto ya no sirve', function (): void {
    $codigo = $this->otp->generar($this->cuenta, 'c');
    foreach (['000001', '000002', '000003'] as $malo) {
        $this->otp->comprobar($this->cuenta, 'c', $malo);
    }

    expect($this->otp->comprobar($this->cuenta, 'c', $codigo))->toBeFalse()
        ->and($this->otp->estaVigente($this->cuenta, 'c'))->toBeFalse();
});

it('los canales no se mezclan y el código de una cuenta no sirve en otra', function (): void {
    $codigo = $this->otp->generar($this->cuenta, 'a');
    $otra = Usuario::factory()->create();

    expect($this->otp->comprobar($this->cuenta, 'b', $codigo))->toBeFalse()
        ->and($this->otp->comprobar($otra, 'a', $codigo))->toBeFalse()
        ->and($this->otp->comprobar($this->cuenta, 'a', $codigo))->toBeTrue();
});
```

`tests/Unit/ParametrosSensiblesTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Contratos\MetodoMfa;
use Hefesto\Mfa\Contratos\MfaChannelConCodigo;
use Hefesto\Mfa\Notifications\CodigoDeAcceso;
use Hefesto\Mfa\Support\ChannelOtp;
use Hefesto\Mfa\Support\CodigoPendiente;
use Hefesto\Mfa\Support\CodigosDeRecuperacion;

function psEsSensible(string $clase, string $metodo, string $parametro): bool
{
    foreach ((new ReflectionMethod($clase, $metodo))->getParameters() as $p) {
        if ($p->getName() === $parametro) {
            return $p->getAttributes(SensitiveParameter::class) !== [];
        }
    }

    throw new RuntimeException("{$clase}::{$metodo} no tiene \${$parametro}");
}

/** Todas las clases de src/, cargadas desde el disco (PSR-4), no solo las ya declaradas. */
function psClasesDelPaquete(): array
{
    $raiz = dirname(__DIR__, 2).'/src';
    $clases = [];
    foreach (new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz)) as $archivo) {
        if ($archivo->getExtension() !== 'php') {
            continue;
        }
        $relativa = substr($archivo->getPathname(), strlen($raiz) + 1, -4);
        $clase = 'Hefesto\\Mfa\\'.str_replace('/', '\\', $relativa);
        if (class_exists($clase) || interface_exists($clase)) {
            $clases[] = $clase;
        }
    }

    return $clases;
}

it('los parámetros que llevan secretos están marcados #[SensitiveParameter]', function (): void {
    expect(psEsSensible(MetodoMfa::class, 'verificar', 'credencial'))->toBeTrue()
        ->and(psEsSensible(MfaChannelConCodigo::class, 'enviarCodigo', 'codigo'))->toBeTrue()
        ->and(psEsSensible(CodigoPendiente::class, 'huella', 'codigo'))->toBeTrue()
        ->and(psEsSensible(CodigoPendiente::class, 'comprobar', 'codigo'))->toBeTrue()
        ->and(psEsSensible(CodigosDeRecuperacion::class, 'consumir', 'codigo'))->toBeTrue()
        ->and(psEsSensible(ChannelOtp::class, 'comprobar', 'codigo'))->toBeTrue()
        ->and(psEsSensible(CodigoDeAcceso::class, '__construct', 'codigo'))->toBeTrue();

    $revisadas = 0;
    foreach (psClasesDelPaquete() as $clase) {
        $r = new ReflectionClass($clase);
        if (! $r->isInterface() && ! $r->isAbstract() && $r->implementsInterface(MetodoMfa::class)) {
            expect(psEsSensible($clase, 'verificar', 'credencial'))->toBeTrue("{$clase}::verificar");
            $revisadas++;
        }
        if (! $r->isInterface() && $r->implementsInterface(MfaChannelConCodigo::class)) {
            expect(psEsSensible($clase, 'enviarCodigo', 'codigo'))->toBeTrue("{$clase}::enviarCodigo");
        }
    }
    expect($revisadas)->toBeGreaterThanOrEqual(2);
});
```

Si el parámetro del constructor de `CodigoDeAcceso` no se llama `codigo`, se renombra a `codigo`.

**Verificación:**
`bash $S/verificar.sh mfa-canales-r4 6 '~/bin/carga-segura mfa-canales -- ./vendor/bin/pest tests/Feature/RegeneraSesionDestruyeLaAnteriorTest.php tests/Feature/TopesDeFallosTest.php tests/Feature/RecuperacionNoQuedaBloqueadaTest.php tests/Feature/CorreoAbusoTest.php tests/Feature/ChannelOtpContratoTest.php tests/Unit/ParametrosSensiblesTest.php'`.
Primero con `--rojo`, después en verde, y luego la suite completa.

## Tarea 7: avisos por correo (método agregado o quitado, recuperación usada)

**Archivos:**
- `src/Notifications/MetodoMfaCambiado.php`:
  - `ShouldQueue` + `ShouldBeEncrypted`;
  - constructor `(string $metodo, string $accion)`, con `$accion` en `['agregado','quitado']` (si no, lanza
    `InvalidArgumentException`);
  - solo `mail`;
  - el texto dice el método (etiqueta) y qué pasó, y «si no fuiste tú, cambia tu contraseña y avisa al
    administrador»;
  - sin destino (ni número, ni chat, ni correo, ni nombre de la passkey);
  - `toArray` = `['metodo' => …, 'accion' => …]`.
- `src/Notifications/CodigoDeRecuperacionUsado.php`: igual, sin el código. Dice cuántos quedan.
- **Disparo:**
  - `SelectorDeMetodos::quitar` al quitar con éxito;
  - `CodigosDeRecuperacion::consumir` al consumir uno;
  - un evento `Hefesto\Mfa\Eventos\MetodoMfaAgregado` (con listener del paquete que manda el aviso). Los
    métodos de los slugs 2 y 3 lo disparan al registrar.

**Test de aceptación** `tests/Feature/AvisosPorCorreoDeMetodosTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Eventos\MetodoMfaAgregado;
use Hefesto\Mfa\Livewire\VerificarMfa;
use Hefesto\Mfa\Notifications\CodigoDeRecuperacionUsado;
use Hefesto\Mfa\Notifications\MetodoMfaCambiado;
use Hefesto\Mfa\Support\CodigosDeRecuperacion;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Support\Facades\Notification;

use function Pest\Livewire\livewire;

it('usar un código de recuperación avisa por correo sin incluir ningún código', function (): void {
    Notification::fake();
    $cuenta = Usuario::factory()->create();
    $this->actingAs($cuenta);
    $codigos = app(CodigosDeRecuperacion::class)->generar($cuenta);

    livewire(VerificarMfa::class)->set('metodo', 'recuperacion')->set('code', $codigos[0])->call('verificar');

    Notification::assertSentTo($cuenta, CodigoDeRecuperacionUsado::class, function ($aviso) use ($cuenta, $codigos): bool {
        $correo = $aviso->toMail($cuenta);
        $todo = (string) json_encode([$correo->subject, $correo->introLines, $correo->outroLines, $aviso->toArray($cuenta)]);
        foreach ($codigos as $codigo) {
            if (str_contains($todo, $codigo)) {
                return false;
            }
        }

        return $aviso instanceof ShouldQueue && $aviso instanceof ShouldBeEncrypted;
    });
});

it('el evento de método agregado manda el aviso a la cuenta', function (): void {
    Notification::fake();
    $cuenta = Usuario::factory()->create();

    event(new MetodoMfaAgregado($cuenta, 'totp'));

    Notification::assertSentTo($cuenta, MetodoMfaCambiado::class,
        fn (MetodoMfaCambiado $aviso) => $aviso->toArray($cuenta) === ['metodo' => 'totp', 'accion' => 'agregado']);
});

it('el aviso de método cambiado va en cola cifrada y solo dice método y acción', function (): void {
    $aviso = new MetodoMfaCambiado('totp', 'quitado');
    $cuenta = Usuario::factory()->create();

    expect($aviso)->toBeInstanceOf(ShouldQueue::class)
        ->and($aviso)->toBeInstanceOf(ShouldBeEncrypted::class)
        ->and($aviso->via($cuenta))->toBe(['mail'])
        ->and(array_keys($aviso->toArray($cuenta)))->toBe(['metodo', 'accion']);
});

it('rechaza una acción desconocida', function (): void {
    new MetodoMfaCambiado('totp', 'borrado-raro');
})->throws(InvalidArgumentException::class);
```

**Verificación:** `bash $S/verificar.sh mfa-canales-r4 7 '~/bin/carga-segura mfa-canales -- ./vendor/bin/pest tests/Feature/AvisosPorCorreoDeMetodosTest.php'`.

## Tarea 8: documentación y verificación final del slug

**Inventario del portado anticipado:** `.superpowers/minimax/mfa-canales-r4/portado-anticipado.txt` solo puede tener
líneas con dueño `slug2`; cualquier línea `T4` o `T5` es un bloqueo.

**README.md:**
- instalación, migraciones y variables `MFA_*`;
- la tabla de compatibilidad (resumen con enlace a la spec);
- los nombres con prefijo (`hefesto-mfa`, `/mfa/verificar`) y la convivencia con `hefesto-laravel-acceso`;
- la nota de que el **anfitrión** cifra el teléfono de su `User`;
- la cookie `__Host-` exige HTTPS (en HTTP local no se guarda), y `SameSite=Strict` pide el segundo factor
  al llegar desde un enlace externo.

**CHANGELOG.md**, en `[Sin publicar]`:
- incompatibles: la API de muni, la config, las variables, las tablas, los nombres de ruta, el alias y la
  marca;
- migración desde develop sin etiqueta: borrar a mano `mfa_telegram_links` y `mfa_trusted_devices`;
- **fusionar el PR con squash**, porque el commit del revert 5f23d43 tenía Telegram encendido.

**Además:**
- `composer.json` con la `description` al día;
- tags de publicación `hefesto-mfa-*`;
- `DocumentacionTest` y `PublicacionTest` al día.

**Verificación final (régimen del 2-dic).** En el Xeon no se corren suites completas ni PHPStan completo («nada de
carga en este xeon nunca más», César, 2-dic 02:30). PHPStan y Pest completos en CI del PR por régimen del 2-dic
(César); evidencia remota decidida por Brain/dev-1f y validada por dev-74. El CI del PR #14
(buguenocesar92/hefesto-laravel-mfa) los corre en el job `pruebas` («Pest + PHPStan + Pint + audit»,
`.github/workflows/ci.yml:28-69`): `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` (`:62`, nivel 8
de `phpstan.neon`, sin baseline) y `./vendor/bin/pest` (`:69`). Esto también cubre cada «suite completa» y cada
PHPStan que piden las tareas (T2b, T3, T4, T5, T6): localmente esas tareas se verifican con sus tests puntuales.

Remoto (CI del PR en HEAD, todo pass/skipping, headRefOid = HEAD), con el comando literal del coordinador:
```bash
bash $S/verificar.sh mfa-canales-r4 final 'gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --watch --interval 300 && test "$(gh pr view 14 -R buguenocesar92/hefesto-laravel-mfa --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 14 -R buguenocesar92/hefesto-laravel-mfa --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
Local (livianos, todo exit 0):
```bash
bash $S/verificar.sh mfa-canales-r4 final '~/bin/carga-segura mfa-canales-lint -- ./vendor/bin/pint --test'
bash $S/verificar.sh mfa-canales-r4 final 'composer audit'
bash $S/verificar.sh mfa-canales-r4 final '~/bin/carga-segura mfa-canales-scan -- red-team-fuzzer .'
bash $S/verificar.sh mfa-canales-r4 final '~/bin/carga-segura mfa-canales-scan -- universal-pattern-detector --with-semgrep .'
```

## Estado al re-sellar (2-dic, slug `mfa-canales-r4`)

Este slug reemplaza a `mfa-canales` (base e865693, la misma). Motivo: la revisión 1 de `mfa-canales` fue un rechazo
de compuertas (faltaban los escáneres); `red-team-fuzzer` dio 3 ALTO EXEC_VARIABLE en tests y el arreglo toca
tests de aceptación de este plan, que el plan sellado no permitía editar. Coordinador dev-8c: slug nuevo.

**Nota r4 (2-dic):** `mfa-canales-r3` recibió CAMBIOS en su ronda 1 (Opus) solo porque su verificación final
pedía Pest y PHPStan completos locales, imposibles en el Xeon por el régimen del 2-dic; el resto lo aprobó (ver
`~/.local/state/minimax-arquitecto/hefesto-laravel-mfa-0-3-0-*/mfa-canales-r3/revision-1.md`). r4 es el mismo plan
con la verificación final del régimen del 2-dic. **Commits posteriores a `59ba37c`** en la rama (desde `7ecc793`)
son de los slugs siguientes (`mfa-recuperacion-64bits`, …), con revisión propia: no son parte de este slug.

**Nota r3 (2-dic):** `mfa-canales-r2` se descartó antes de revisarlo: el comando de verificación de T1 nombraba
`tests/Feature/MfaSettingsPageTest.php`, que T3 borró al reemplazar la página de ajustes, y su último resultado quedó
en rojo (exit 2, «not found») sin forma de ponerlo verde. Además, al registrar la evidencia apareció
`tests/Feature/CodigoDeAccesoTest.php:33` esperando «10 minutos» (T6 bajó la vigencia a 5, adaptación autorizada);
lo corrigió `59ba37c`. Hechos además de lo de arriba: T9 `3b6ae67` y `59ba37c`. El verde de T1 en este slug usa los
archivos que siguen existiendo (`CanalesDebilesApagadosPorOmisionTest`, `PublicacionTest`, `MfaChannelRegistryTest`).

**Para la revisión y la confirmación de Opus (zona MFA): verificar contra `git diff e865693..HEAD`.**

1. **Borrado de `tests/Feature/MfaSettingsPageTest.php`.** Autorizado por este plan: `plan.md:166` (T1: «esta
   página se borra entera en T3») y `plan.md:718` (T3: «se borran `src/Filament/Pages/MfaSettings.php`, su vista,
   `MfaSettingsPageTest.php`…»). **Desvío de orden:** se borró en `05875c7` (T2a), una tarea antes de lo previsto,
   junto con la página `MfaSettings`. **No** era un test solo de Telegram/WhatsApp: probaba la página Filament de
   ajustes de Hefesto (5 casos, `git show e865693:tests/Feature/MfaSettingsPageTest.php`). Su cobertura pasa a la
   pantalla nueva `/mfa/ajustes` (T3):
   - «devuelve 403 a una cuenta que no es superadmin» → `tests/Feature/MfaAjustesPanelTest.php:90`;
   - «registra la página en el panel y no ofrece una ruta manual sin MFA» → `MfaAjustesPanelTest.php:67` (invitado)
     y `:99` (rol sin segundo factor: 403);
   - «muestra los motivos de cada canal y aplica los ajustes guardados sin reiniciar» → `MfaAjustesPanelTest.php:244`
     y `tests/Unit/AjustesMfaTest.php:50` (invalida la caché al guardar);
   - «exige MFA verificado, guarda configuración, invalida caché y audita sin secretos» → `MfaAjustesPanelTest.php:99`,
     `:132`, `:391` y `AjustesMfaTest.php:50`, `:87`;
   - «renderiza la página … mediante GET HTTP para un superadmin con MFA verificado» → `MfaAjustesPanelTest.php:74` y
     `:107` (la página Filament ya no existe; la pantalla es la ruta `hefesto-mfa.ajustes`).
   Aparte, **el que sí es solo de Telegram/WhatsApp** es `AjustesGobiernanCanalesRealesTest` de muni: `plan.md:722` lo
   pedía portar en T3, el constructor lo difirió (desvío 11 de `.superpowers/minimax/mfa-canales/t2b-desvios.md`) y
   su cobertura pasa al **slug 3** (`mfa-canales-debiles`). El revisor decide si ese diferimiento se acepta.
2. **`tests/Feature/CodigoDeAccesoTest.php:33`, «10 minutos» → «5 minutos» (`59ba37c`).** El TTL nuevo lo fija T6:
   `plan.md:845` («3. **TTL.** `vigencia_minutos = VariableDeEntorno::entero(env('MFA_VIGENCIA_MINUTOS'), 5)`»), con la
   adaptación autorizada `plan.md:71` («Vigencia de 10 minutos | 5 | T6») y el test de aceptación `plan.md:1191`.

**Hecho y commiteado** (no se rehace): T1 `8f39569`, T2a `05875c7`, enmienda del plan `0698d10`, T2b `ac2d5af`,
T3 `25138aa`, T4 `f09589d`, T5 `790c587`, T6 `dc36e76`, T7 `81121bf`, T8 `2ee1bd4`, y `ae4028d`. Los rojos
originales de cada tarea están en `.superpowers/minimax/mfa-canales/verificacion.txt`; la evidencia de este
slug se registra desde cero en `.superpowers/minimax/mfa-canales-r4/verificacion.txt`. Los desvíos del
constructor están en `.superpowers/minimax/mfa-canales/t2b-desvios.md`.

**Cambio autorizado a tests de aceptación (commit `ae4028d`), aserciones idénticas:** solo la llamada pasa de
`shell_exec(...)` a `Illuminate\Support\Facades\Process::run([...])->output()` con el comando como arreglo, más
el `use` correspondiente:
- `tests/Feature/CanalesDebilesApagadosPorOmisionTest.php:53` (antes `:51`);
- `tests/Feature/PantallaTemaYContrasteTest.php:54`;
- `tests/Feature/RegeneraSesionDestruyeLaAnteriorTest.php:49` (antes `:48`).
El `git diff 2ee1bd4 ae4028d` de esos tres archivos queda registrado en `verificacion.txt` (tarea 9) para que el
revisor compruebe que solo cambió la llamada.

**Defecto del plan detectado al re-sellar (lo corrige la Tarea 9):** el test de aceptación
«no queda ninguna llamada ->regenerate() sin destruir en src» pasa en vacío: el patrón `->regenerate\(\)` empieza
con `-` y `grep` lo toma como opción (`opción incorrecta -- «>»`, salida 2, stdout vacío).

## Tarea 9: el test de `->regenerate()` deja de pasar en vacío

**Archivo:** `tests/Feature/RegeneraSesionDestruyeLaAnteriorTest.php`, solo el caso
«no queda ninguna llamada ->regenerate() sin destruir en src». Queda así:

```php
it('no queda ninguna llamada ->regenerate() sin destruir en src', function (): void {
    $resultado = Process::run(['grep', '-rnE', '-e', '->regenerate\\(\\)', dirname(__DIR__, 2).'/src']);

    expect($resultado->exitCode())->toBe(1)
        ->and(trim($resultado->output()))->toBe('');
});
```

`grep` sale 1 cuando no hay coincidencias y 2 ante un error: exigir 1 impide que vuelva a pasar en vacío. Si
`src` tiene un `->regenerate()` real, el test falla: se corrige el código (`regenerate(true)` o
`invalidate()`), no el test. Commit propio: `test(mfa): el test de regenerate deja de pasar en vacío`.

**Verificación:**
- `bash $S/verificar.sh mfa-canales-r4 9 '~/bin/carga-segura mfa-canales -- ./vendor/bin/pest tests/Feature/RegeneraSesionDestruyeLaAnteriorTest.php'`;
- evidencia del cambio autorizado (la registra el arquitecto):
  `bash $S/verificar.sh mfa-canales-r4 9 'git diff 2ee1bd4 ae4028d -- tests/Feature/CanalesDebilesApagadosPorOmisionTest.php tests/Feature/PantallaTemaYContrasteTest.php tests/Feature/RegeneraSesionDestruyeLaAnteriorTest.php'`.

## Fuera de alcance

- Registrar TOTP, passkey, Telegram y WhatsApp (slugs 2 y 3).
- La vista de `MetodosDeVerificacion` con el kit (slug 4).
- Lo que la spec marca para 0.3.1.
- Portar de vuelta a muni. **No escribir en el repo muni.**
- PR, merge, etiqueta y push: los hace el arquitecto tras la revisión.
- **Subir `CARGA_MAX_*`**: prohibido.

## Enmienda del 2-dic (bloqueo de T2b)
Portado anticipado con lista cerrada, adaptación `tiene()`/`habilitado()`, `PortadoAnticipadoInerteTest` e inventario
`portado-anticipado.txt`. Crítica (Copilot sin créditos → Opus solo lectura): ronda 1 OBJECIONES (8), ronda 2
OBJECIONES (10), ronda 3 CRITICA: SIN_OBJECIONES. Archivos `critica-opus-enmienda-20261202*.md`.

PLAN_LISTO
## Datos de cliente: no
