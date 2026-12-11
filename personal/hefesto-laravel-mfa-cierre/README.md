# hefesto/laravel-mfa

Segundo factor por correo para paneles Laravel de Hefesto (namespace
`Hefesto\Mfa\`): pantalla de verificación, middleware persistente en Livewire,
notificación en cola, código de rescate, tope al recargar y auditoría. Escrito
una sola vez para todos los sistemas.

**No une los sistemas ni es un ingreso único:** cada sistema conserva sus
usuarios, su base, su sesión y su correo. Lo compartido es el código.

Paquete privado de Hefesto: licencia propietaria, ver `LICENSE`.

## Requisitos

PHP ^8.4, Laravel 13, Livewire 4, Filament 5, `hefesto/laravel-ui` y
`hefesto/laravel-shared` **^0.2**, y `spatie/laravel-activitylog` **^4.12**
(obligatoria: el segundo factor es un acceso y sin ella no hay trazabilidad).
`SegundoFactorEnProduccion`, de
`laravel-shared`, lee `hefesto-mfa.enabled` y `hefesto-mfa.show_code` para
objetar un segundo factor apagado en producción.

Este repo declara `ui` y `shared` como repositorios `vcs` (GitHub privado, tags
`v0.1.0` y `v0.2.0`; `ui` además tiene `v0.2.1`). La `v0.2` ya está publicada:
es la que resuelve `^0.2`.
Para desarrollar contra copias locales sin commitear nada:
`composer config repositories.local-ui path ../hefesto-laravel-ui` y
`composer config repositories.local-shared path ../hefesto-laravel-shared`
(revertir con `git checkout composer.json`).

## Instalar en un sistema

1. `composer require hefesto/laravel-mfa` (con los repositorios de arriba
   declarados en el `composer.json` raíz: Composer no hereda los de un paquete).
2. En el `AdminPanelProvider`:

   ```php
   use Hefesto\Mfa\Http\Middleware\ExigirSegundoFactor;

   ->authMiddleware([
       Authenticate::class,
       // 'sesion.acotada' si el sistema lo tiene
       ExigirSegundoFactor::class,
   ])
   ```

3. El modelo `User` oculta `two_factor_code` (`$hidden`) y castea
   `two_factor_expires_at` a `datetime`. Las dos columnas deben existir en la tabla de usuarios.
4. Si el sistema ya tenía un segundo factor propio, borrar lo local equivalente: `App\Livewire\VerificarMfa` y su vista, el
   middleware de segundo factor, la notificación del código, el comando de
   rescate, `config/mfa.php`, la ruta `/verificar-mfa`, el alias `mfa` de
   `bootstrap/app.php` y el `Livewire::addPersistentMiddleware` /
   `temporary_file_upload` / `FilePreviewController::$middleware` del
   `AppServiceProvider` (el paquete los hace; si el sistema los sigue fijando,
   **pisa** el `auth` y el `mfa` que agrega el paquete). Si queda una ruta local
   con nombre `mfa.verify`, choca con la del paquete.
5. Revisar que el sistema no tenga formularios **públicos** con subida de
   archivos de Livewire (`WithFileUploads` sin sesión): el paquete exige `auth`
   en la subida temporal de toda la aplicación.
6. Marca de la pantalla (opcional): sin configurar, muestra una insignia con la
   inicial del título. Para un logo, `php artisan vendor:publish
   --tag=hefesto-ui-images` (o cualquier imagen propia) y apuntar
   `hefesto-mfa.marca.logo` a su ruta.
7. Si el sistema guardaba el código en claro:
   `php artisan vendor:publish --tag=hefesto-mfa-migrations && php artisan migrate`.
   Publica la migración
   y su SQL en `docs/migraciones/`; el SQL se revisa antes de producción. Solo
   limpia los códigos que no son un hash bcrypt. La migración es **irreversible**
   a propósito (restituir un código en claro sería devolver un secreto), así que
   la base se revisa antes de correrla.
8. **Obligatorio antes de desplegar**: para crear las tablas de códigos de
   recuperación, dispositivos confiables y ajustes, `php artisan vendor:publish
   --tag=hefesto-mfa-new-migrations` y después `php artisan migrate`. Sin esas
   tablas, la pantalla del segundo factor da error 500 y nadie entra al panel.
9. `queue:prune-failed` en el schedule: el trabajo en cola del correo queda en
   `failed_jobs` si el envío falla. Va cifrado con la `APP_KEY`
   (`ShouldBeEncrypted`), así que el código no queda en claro, pero no hay por
   qué acumular filas. Rotar la `APP_KEY` deja ilegibles los trabajos pendientes.
10. Un invitado que abre `/verificar-mfa` pasa primero por `auth`, que lo manda
    a la ruta llamada `login`. Un panel Filament no la tiene (la suya es
    `filament.admin.auth.login`): el sistema necesita una ruta llamada `login` o
    `->redirectGuestsTo(fn () => '/admin/login')` en `bootstrap/app.php`; si no,
    el invitado ve un 500 (`Route [login] not defined`).

## Configuración

`php artisan vendor:publish --tag=hefesto-mfa-config` → `config/hefesto-mfa.php`.

| Clave | Por omisión | Qué hace |
|---|---|---|
| `enabled` | `MFA_ENABLED`, true | Interruptor maestro. Vacío = true. En producción, siempre true. Apagado no marca la sesión. |
| `show_code` | `MFA_SHOW_CODE`, false | Pinta el código en pantalla (solo pruebas de navegador). Vacío = false. Prohibido en producción. Solo tiene efecto con `APP_ENV` `local` o `testing`. |
| `vigencia_minutos` | 10 | Vida del código. |
| `intentos_por_minuto` | 5 | Códigos que se pueden probar por cuenta cada 60 s (`mfa:{id}`). |
| `intentos_por_dia` | 30 cada 86400 s | Códigos que se pueden probar por cuenta al día (`mfa-dia:{id}`), contra la fuerza bruta lenta. Acertar no lo reinicia; quien lo agote espera o usa `panel:codigo-de-rescate`. |
| `reenvios` | 3 cada 300 s | «Enviar otro código» por cuenta (`mfa-reenvio:{id}`). |
| `envios_por_ventana` | 5 cada 1800 s | Correos que puede provocar recargar con el código vencido (`mfa-envio:{id}`). |
| `recovery.por_minuto` / `recovery.por_dia` | 5/60 s y 30/86400 s | Topes de códigos de recuperación. |
| `canales.correo.etiqueta` | «Correo» | El nombre que se le muestra a la persona. |
| `canales.correo.habilitado` | true | Si el canal está en servicio. El correo es obligatorio y **no se puede apagar** (es el canal de última instancia). |
| `canales.correo.prioridad` | 100 | A mayor número, antes se elige el canal. Desempata la clave. |
| `step_up.*` | apagado | Dos canales en dispositivos desconocidos; cookie confiable de 30 días. |
| `superadmin_gate` | `hefesto-mfa.superadmin` | Gate de la página Filament de configuración. |
| `titulo` | `config('app.name')` | Nombre del sistema en la cabecera, el `<title>` y el correo. |
| `subtitulo` | «Panel de administración» | Línea bajo el nombre. |
| `marca.logo` | `null` | Ruta o URL del logo (se resuelve con `asset()`, 44×44). `null` = insignia con la inicial del título. |
| `marca.pie` | `null` | Texto tras «© año» al pie. `null` = el título. |
| `exentas` | `[]` | Nombres de ruta exentos (admiten comodines de `routeIs`), además de `mfa.verify` y las salidas. Se ignora todo patrón que alcance una ruta del panel (`filament.`…): `'*'`, `'filament*'`, `'*admin*'`, `'f*'`. |
| `ruta_de_salida` | `null` | Nombre de la ruta POST de «Cerrar sesión» de la pantalla del código. `null` = la de Filament (exige acceso al panel). Si existe, queda exenta del segundo factor aunque lleve `mfa`. Tiene que ser el nombre exacto de una ruta: un comodín (`filament.*`, `*`) o una ruta del panel no exime nada. Un nombre inexistente cae a la de Filament. Si hay cuentas sin acceso al panel, configura tu ruta de salida. |
| `eximir_tokens_personales` | false | Una petición con token personal de Sanctum (`PersonalAccessToken`) no pide segundo factor. Solo para el sistema que emite esos tokens (una app móvil o de terreno). Un `TransientToken` nunca se exime. |
| `destino` | `User::homePath()` o `/admin` | Nombre de ruta, dirección o clase que implemente `Hefesto\Mfa\Contratos\DestinoTrasVerificar` (el sistema decide; p. ej. volver a `url.intended`, que el middleware guarda en cada navegación). No admite `Closure` (rompería `config:cache`). |
| `auditoria.canal` | `null` | Nombre del log (`log_name`) de spatie/laravel-activitylog donde quedan todos los eventos MFA (`activity($canal)`). `null` = el log por omisión de activitylog. Ej.: `'mfa'` para filtrar el segundo factor aparte. |
| `'middleware'` | `['web', 'auth']` | Middleware de `/verificar-mfa`. Cada sistema agrega su CSP del panel y `sesion.acotada`. |

Para cambiar más que eso: `php artisan vendor:publish --tag=hefesto-mfa-views`
(quedan en `resources/views/vendor/hefesto-mfa`).

## Los canales del segundo factor

Cada canal es una **estrategia** detrás de la misma pantalla: la pantalla no
sabe por dónde llega el código, solo pide un desafío y lo verifica. Hoy hay un
canal solo, el correo; un sistema puede registrar su propio canal al lado,
sin tocar la pantalla ni el middleware.

El registro (`Hefesto\Mfa\Support\MfaChannelRegistry`) elige el canal: filtra
los que están apagados o a los que la cuenta no puede llegar, y entre los que
quedan manda el de mayor `prioridad` (desempata la clave).

El contrato de un canal es `Hefesto\Mfa\Contracts\MfaChannelInterface`:

```php
interface MfaChannelInterface
{
    public function clave(): string;
    public function etiqueta(): string;
    public function habilitado(): bool;
    public function prioridad(): int;
    public function disponiblePara(Model $usuario): bool;
    public function iniciar(Model $usuario): MfaChallenge;
    public function verificar(Model $usuario, string $codigo): bool;
}
```

- `iniciar()` deja un desafío vigente para la cuenta: si ya hay uno, lo
  **reutiliza** en vez de mandar otro (recargar la pantalla no puede ser una
  manguera de correos contra la casilla de la víctima). Un canal que administre
  el desafío declara además `Hefesto\Mfa\Contracts\MfaChannelConDesafio`
  (`desafioVigente()` y `reemplazar()`), que es lo que usa el botón «Enviar
  otro código» para reemplazar el vigente.
- `verificar()` comprueba el código y lo consume: un código sirve una sola vez
  (el consumo es un `UPDATE` condicional: dos sesiones con el mismo código no
  quedan ambas verificadas).
- `MfaChallenge` es el resumen que el canal devuelve. **Nunca lleva el código
  en claro**: solo si hay un desafío vivo, si se reutilizó, si el anterior se
  restauró y los minutos que quedan.

Para agregar un canal propio en un sistema:

1. La clase implementa `MfaChannelInterface` (y `MfaChannelConDesafio` si
   reutiliza o reemplaza desafíos).
2. Se registra con la etiqueta `hefesto-mfa.channels` en el `AppServiceProvider`
   del sistema:

   ```php
   $this->app->singleton(MiCanal::class);
   $this->app->tag([MiCanal::class], 'hefesto-mfa.channels');
   ```

3. Se le da su entrada en `hefesto-mfa.canales` (`etiqueta`, `habilitado`,
   `prioridad`).

El canal nunca guarda estado entre peticiones (nada de cuentas, códigos ni
sesiones): el registro es un singleton porque sus canales son sin estado. Eso es
lo que hace que el paquete sirva bajo Octane.

## La marca de sesión

Pasar el segundo factor deja en la sesión `auth.two_factor_verified` con el
**id de la cuenta** (como texto, `(string) Auth::id()`), no `true`. El
middleware deja pasar solo si coincide estrictamente con la cuenta actual: otra
cuenta que entre en la misma sesión no hereda el segundo factor.

Un sistema que marque la sesión por su cuenta (p. ej. tras un ingreso por SSO)
**tiene que guardar el id**, mejor con `Hefesto\Mfa\Support\MarcaDeVerificacion::marcar()`
después de `Auth::login()`. Un `true` ya no vale: esa sesión vuelve a la
pantalla de código. Al desplegar, las sesiones vivas con `true` piden el código una vez.

## Rescate

Si el correo deja de salir y nadie puede entrar:

```bash
php artisan panel:codigo-de-rescate persona@example.com
```

Muestra un código nuevo solo en la consola (en la base queda hasheado), invalida
el anterior y deja constancia en la auditoría (`mfa.rescate_emitido`, con
`ejecutado_por` = el usuario del sistema operativo que corrió el comando y
`sudo_por` si fue con `sudo`; nunca el código). Después: `php artisan correo:probar`.

## Códigos de recuperación

`php artisan panel:codigos-de-recuperacion persona@example.com` regenera
exactamente ocho códigos de un solo uso. En la base queda únicamente el
identificador público y un hash Argon2id; regenerar invalida los anteriores.
La pantalla acepta el formato completo además del OTP de seis dígitos y aplica
topes por minuto y por día.

## Dispositivos confiables y step-up

`HEFESTO_MFA_STEP_UP_ENABLED` exige dos canales distintos en un dispositivo sin
la cookie confiable. El segundo canal lo registra el sistema con la etiqueta
`hefesto-mfa.channels`: sin él, el step-up no se activa (el paquete trae solo el
correo).

El step-up **no se degrada en silencio**: si está habilitado, el dispositivo no
es de confianza y la cuenta no tiene un segundo canal utilizable, la
verificación **no se da por cumplida**. La pantalla lo dice y el segundo factor
queda sin marcar: el error es
`Hefesto\Mfa\Errores\StepUpSinSegundoCanal`, y quien lo captura lo convierte en
un mensaje. Un código de recuperación tampoco sirve para cerrarlo: es un solo
factor.

La página Filament `/admin/mfa-settings` exige el Gate configurado en
`superadmin_gate` y una sesión MFA verificada. Sus ajustes son flags
persistidos, nunca secretos, códigos ni datos personales.

## Seguridad

- El código se guarda como `Hash::make`; la vigencia se mira antes del hash. Un
  valor heredado que no es bcrypt se rechaza (no da 500).
- Topes por cuenta que cuentan **antes** de decidir (peticiones en paralelo no
  los superan), también para códigos mal formados.
- `ExigirSegundoFactor` es persistente en Livewire (cubre las acciones del
  panel) y se agrega a la subida temporal y a la previsualización de archivos.
  Nunca agregar una exención para Livewire.
- La auditoría es **obligatoria** (`spatie/laravel-activitylog`): `mfa.fallido`,
  `mfa.verificado`, `mfa.rescate_emitido`, con quién intentó y cuándo, y nunca
  el código, la IP ni el user-agent (Ley 21.719, minimización). Sin la
  dependencia, el paquete no arranca.
- Cola caída: el código va en cola. Si no se puede encolar (Redis caído),
  `/verificar-mfa` NO da 500: reporta la excepción (`report()`), muestra el
  aviso «No pudimos enviarte el código…» y, si había un código vigente, lo
  restaura (sigue valiendo). El intento cuenta contra el tope como cualquier
  otro, para que la cola caída no se vuelva una manguera de trabajo o de correos.
- La pantalla muestra, escapado y con `role="alert"`, el mensaje que el sistema
  deje en `session('error')` antes de redirigir a `mfa.verify`.
- `Hefesto\Shared\Seguridad\SegundoFactorEnProduccion` (`hefesto/laravel-shared`)
  objeta `hefesto-mfa.enabled = false` y `hefesto-mfa.show_code = true` en producción;
  cada sistema lo usa con `assertSegundoFactorNoSeRegala(enProduccion: true)`.
- CSP: los `<style>` y `<script>` propios llevan el nonce de `Vite::cspNonce()`.
  Pendiente en `hefesto/laravel-ui`: `button` y `otp-input` emiten su `<style>`
  sin nonce; con un `style-src` por nonce esos dos pierden su estilo.

## Desarrollo

`composer install` y `make check` (Pint, PHPStan nivel 8 sin baseline, Pest
sobre Testbench). Corre en el PHP del host; `hefesto/laravel-ui` y
`hefesto/laravel-shared` se resuelven como enlaces a los repos hermanos.
