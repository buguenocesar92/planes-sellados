# Plan: la exención SesionSso exige MFA acreditada por el IdP (acceso 0.2.1)

Rama `feature/acceso-sso-exige-mfa` desde `origin/develop` @ 93df29d (el PR #13 de
reintegración main→develop ya está fusionado).

v2: incorpora la crítica de Opus (Antigravity sin autenticar): marca atada a la
cuenta, PHPDoc de `marcar`, líneas corregidas, ReadmeTest en rojo, docs
completas, test de punta a punta de fábrica y la decisión de versión.

## Diagnóstico

- `src/Exenciones/SesionSso.php:26-29`: `exime()` devuelve `true` con solo
  `session('sso') === true`. Ningún dato dice que el proveedor de identidad (IdP)
  haya impuesto un segundo factor: un SSO que autenticó solo con contraseña
  queda eximido de la MFA local. Es un bypass de MFA (opt-in: `acceso.exenciones`
  vacío por omisión en `config/acceso.php:108`; ningún repo de `~/Dev/personal`
  la activa hoy).
- `src/Exenciones/SesionSso.php:8-21`: el docblock afirma «el proveedor ya
  impuso el suyo» sin comprobarlo.
- `src/Contratos/EximeDeControles.php:10-14` y `config/acceso.php:94-107`:
  documentan el contrato con `session(['sso' => true])` como única condición.
- `src/Http/Middleware/TwoFactorAuthentication.php:32-34` y `:87-88`: comentarios
  que repiten la suposición.
- `src/Http/Middleware/TwoFactorAuthentication.php:39-42` y `:55-67`: la marca
  del segundo factor local ya se ató a la cuenta (`estaVerificada`) porque un
  booleano lo heredaba otra cuenta autenticada en la misma sesión. La marca de
  MFA del SSO tiene el mismo riesgo y se resuelve igual.
- `README.md:157-180` (sección «Exenciones por sesión (SSO propio)») y la tabla
  de configuración `README.md:141-155`: mismo contrato, sin las claves nuevas.
- `tests/Http/ExencionesTest.php:16-23`: docblock con el contrato viejo.
- El paquete **no** tiene controlador de SSO ni lee `amr`/`acr` (grep de
  `amr|acr|oidc|socialite|id_token` en `src/`, `config/`, `README.md`: sin
  resultados), y ningún consumidor de `~/Dev/personal` usa `SesionSso`. El
  contrato lo implementa el sistema que tenga el SSO; el paquete le da el
  ayudante que valida los claims y escribe las marcas.
- Patrón a seguir: `TwoFactorAuthentication::marcar()` / `estaVerificada()`
  (`src/Http/Middleware/TwoFactorAuthentication.php:46-67`).
- La ruta `/` existe en las pruebas (`tests/TestCase.php:132`, `portada`, middleware `web`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa (una
  condición más y un ayudante estático que sigue `TwoFactorAuthentication::marcar`);
  no hay tres casos ni acoplamiento probado que lo justifique.

## Contrato final (lo que implementa el constructor)

1. Constantes en `SesionSso`: se conserva `MARCA = 'sso'`; nuevas
   `MARCA_MFA = 'sso_mfa'` y `MARCA_CUENTA = 'sso_mfa_cuenta'`.
2. `SesionSso::exime()` devuelve `true` solo si la petición tiene sesión **y**:
   - `session('sso') === true`, **y**
   - `session('sso_mfa') === true` (estricto: `'1'`, `1`, `'true'`, arrays no valen), **y**
   - `session('sso_mfa_cuenta')` es `int|string` y `(string)` igual al
     `getAuthIdentifier()` (también `int|string`) de `$request->user()`; sin
     usuario, `false`. Misma forma que `estaVerificada`.
   Vale igual para los tres controles (`TwoFactorAuthentication`,
   `RechazarSesionRecordada`, `AcotarVidaDeSesion`): una sesión SSO sin MFA
   acreditada para ESA cuenta se trata como una sesión normal.
3. Config nueva en `config/acceso.php`, justo después de `'exenciones' => [],`,
   con su bloque de comentario `/* | ... */` como el resto del archivo
   (qué son, que vacías = nunca se exime, ejemplos `mfa`/`otp`/`hwk`/`swk` de
   RFC 8176 y que `mfa` es el único que declara explícitamente varios factores):
   ```php
   'sso' => [
       'amr_aceptados' => [],
       'acr_aceptados' => [],
   ],
   ```
   Sin variables de entorno.
4. `public static function acreditaMfa(array $claims): bool`, PHPDoc
   `@param array<string, mixed> $claims` (claims de un ID token **ya validado**
   por el sistema: firma, `iss`, `aud`, `exp`, `nonce`):
   - Listas de config leídas con `(array) config(...)` y filtradas a strings
     (`array_filter(..., 'is_string')`).
   - `amr`: si `$claims['amr']` es array, `true` si algún elemento es `string`
     y está con `in_array(..., true)` en `acceso.sso.amr_aceptados`. Un `amr`
     no array no acredita.
   - `acr`: `true` si `$claims['acr']` es `string` y está con `in_array(..., true)`
     en `acceso.sso.acr_aceptados`.
   - En cualquier otro caso `false`.
5. `public static function marcar(Authenticatable $usuario, array $claims): void`,
   PHPDoc `@param array<string, mixed> $claims`. Escribe siempre
   `session()->put(self::MARCA, true)`. Si `acreditaMfa($claims)`:
   `put(self::MARCA_MFA, true)` y `put(self::MARCA_CUENTA, $usuario->getAuthIdentifier())`.
   Si no: `session()->forget([self::MARCA_MFA, self::MARCA_CUENTA])` (pisa
   cualquier marca anterior). El controlador de SSO lo llama después de validar
   el token, `Auth::login($usuario)` y `session()->regenerate()`.
6. Docblocks/comentarios a actualizar: `SesionSso`, `EximeDeControles`,
   bloque de exenciones de `config/acceso.php`, `TwoFactorAuthentication.php:32-34`
   y `:87-88`, `tests/Http/ExencionesTest.php:16-23`.

## Tarea 1: tests de aceptación (rojo) y arreglo de SesionSso

Archivos: `tests/Http/ExencionesTest.php`, `src/Exenciones/SesionSso.php`,
`config/acceso.php`, `src/Contratos/EximeDeControles.php`,
`src/Http/Middleware/TwoFactorAuthentication.php` (solo comentarios).

Primero los tests. Cambios en `tests/Http/ExencionesTest.php`:

a) Ayudante nuevo junto a los existentes:

```php
/** Las tres marcas que deja SesionSso::marcar cuando el IdP acreditó MFA para esa cuenta. */
function sesionSsoConMfa(Usuario $usuario): array
{
    return ['sso' => true, 'sso_mfa' => true, 'sso_mfa_cuenta' => $usuario->getAuthIdentifier()];
}
```

b) Los tests existentes que esperan que el SSO **exima** pasan a usar
`sesionSsoConMfa($usuario)` en vez de `['sso' => true]`, sin cambiar sus
expectativas:
- 57-61: `$usuario = administradorSinSegundoFactor(); $this->withSession(sesionSsoConMfa($usuario))->get('/admin')->assertOk();`
- 79-97: `$this->withSession(sesionSsoConMfa($sso));`
- 99-108 (`RechazarSesionRecordada`/`AcotarVidaDeSesion` directos): crear un
  usuario con `administradorSinSegundoFactor()` antes de `guardQueRecordoSinCerrar()`
  y pasar `$peticion->setUserResolver(fn () => $usuario)` a la petición
  (y `peticionDePanelConSesion(sesionSsoConMfa($usuario))`). Si el mock de
  `Auth` impide `actingAs`, crear el usuario con `Usuario::factory()->create()`
  sin `actingAs`; la exención mira `$request->user()`.
- 161-168, segunda expectativa: misma técnica (usuario + `setUserResolver`
  + `sesionSsoConMfa`).
Los que esperan que **no** exima (63-68, 70-77, 110-118, 121-137) se quedan como están.

c) Nuevos dentro de `describe('con SesionSso configurada', ...)`:

```php
    it('BYPASS: la marca sso sola, sin MFA acreditada por el IdP, no exime del segundo factor', function () {
        // El hallazgo: un SSO que autenticó solo con contraseña se saltaba la MFA local.
        administradorSinSegundoFactor();

        $this->withSession(['sso' => true])->get('/admin')->assertRedirect(route('mfa.verify'));
    });

    it('la marca sso sin sso_mfa no exime de ningún control', function () {
        $peticion = peticionDePanelConSesion(['sso' => true]);
        $usuario = administradorSinSegundoFactor();
        $peticion->setUserResolver(fn () => $usuario);

        foreach ([TwoFactorAuthentication::class, AcotarVidaDeSesion::class, RechazarSesionRecordada::class] as $control) {
            expect(Exenciones::aplica($peticion, $control))->toBeFalse();
        }
    });

    it('con sso, sso_mfa === true y la cuenta correcta se exime', function () {
        $usuario = administradorSinSegundoFactor();

        $this->withSession(sesionSsoConMfa($usuario))->get('/admin')->assertOk();
    });

    it('un sso_mfa truthy que no es true no exime', function (mixed $valor) {
        $usuario = administradorSinSegundoFactor();

        $this->withSession(['sso' => true, 'sso_mfa' => $valor, 'sso_mfa_cuenta' => $usuario->getAuthIdentifier()])
            ->get('/admin')->assertRedirect(route('mfa.verify'));
    })->with([
        'texto 1' => ['1'],
        'entero 1' => [1],
        'texto true' => ['true'],
        'arreglo' => [['mfa']],
    ]);

    it('sso_mfa sin la marca sso no exime', function () {
        $usuario = administradorSinSegundoFactor();

        $this->withSession(['sso_mfa' => true, 'sso_mfa_cuenta' => $usuario->getAuthIdentifier()])
            ->get('/admin')->assertRedirect(route('mfa.verify'));
    });

    it('sso_mfa sin la cuenta no exime', function () {
        administradorSinSegundoFactor();

        $this->withSession(['sso' => true, 'sso_mfa' => true])->get('/admin')->assertRedirect(route('mfa.verify'));
    });

    it('la MFA que el IdP acreditó para una cuenta no exime a otra cuenta de la misma sesión', function () {
        $a = administradorSinSegundoFactor();
        $b = administradorSinSegundoFactor(); // queda autenticada B

        $this->withSession(sesionSsoConMfa($a))->get('/admin')->assertRedirect(route('mfa.verify'));
        expect($b->getAuthIdentifier())->not->toBe($a->getAuthIdentifier());
    });
```

d) Nuevo `describe` (al final del archivo):

```php
describe('SesionSso::marcar con los claims del IdP', function () {
    beforeEach(fn () => config()->set('acceso.exenciones', [SesionSso::class]));

    it('de fábrica no acepta ningún amr ni acr: nunca acredita MFA', function () {
        expect(config('acceso.sso.amr_aceptados'))->toBe([])
            ->and(config('acceso.sso.acr_aceptados'))->toBe([])
            ->and(SesionSso::acreditaMfa(['amr' => ['mfa', 'otp', 'hwk', 'swk'], 'acr' => 'urn:mfa']))->toBeFalse();
    });

    it('de fábrica, marcar con amr mfa deja la sesión exigiendo el segundo factor', function () {
        $usuario = administradorSinSegundoFactor();
        $this->get('/'); // abre la sesión de la prueba (ruta `portada`)

        SesionSso::marcar($usuario, ['amr' => ['mfa'], 'acr' => 'x']);

        expect(session(SesionSso::MARCA))->toBeTrue()
            ->and(session()->has(SesionSso::MARCA_MFA))->toBeFalse();
        $this->get('/admin')->assertRedirect(route('mfa.verify'));
    });

    it('con un amr aceptado marca la sesión para esa cuenta y exime del segundo factor', function () {
        config()->set('acceso.sso.amr_aceptados', ['mfa', 'otp', 'hwk', 'swk']);
        $usuario = administradorSinSegundoFactor();
        $this->get('/');

        SesionSso::marcar($usuario, ['amr' => ['pwd', 'mfa']]);

        expect(session(SesionSso::MARCA))->toBeTrue()
            ->and(session(SesionSso::MARCA_MFA))->toBeTrue()
            ->and(session(SesionSso::MARCA_CUENTA))->toBe($usuario->getAuthIdentifier());
        $this->get('/admin')->assertOk();
    });

    it('sin amr aceptado la sesión queda marcada como SSO sin MFA y el segundo factor se exige', function () {
        config()->set('acceso.sso.amr_aceptados', ['mfa']);
        $usuario = administradorSinSegundoFactor();
        $this->get('/');

        SesionSso::marcar($usuario, ['amr' => ['pwd']]);

        expect(session(SesionSso::MARCA))->toBeTrue()
            ->and(session()->has(SesionSso::MARCA_MFA))->toBeFalse();
        $this->get('/admin')->assertRedirect(route('mfa.verify'));
    });

    it('marcar sin MFA borra un sso_mfa anterior', function () {
        config()->set('acceso.sso.amr_aceptados', ['mfa']);
        $usuario = administradorSinSegundoFactor();
        $this->withSession(sesionSsoConMfa($usuario));
        $this->get('/');

        SesionSso::marcar($usuario, ['amr' => ['pwd']]);

        expect(session()->has(SesionSso::MARCA_MFA))->toBeFalse()
            ->and(session()->has(SesionSso::MARCA_CUENTA))->toBeFalse();
        $this->get('/admin')->assertRedirect(route('mfa.verify'));
    });

    it('acepta un acr de la lista configurada y rechaza el resto', function () {
        config()->set('acceso.sso.acr_aceptados', ['urn:hefesto:acr:mfa']);

        expect(SesionSso::acreditaMfa(['acr' => 'urn:hefesto:acr:mfa']))->toBeTrue()
            ->and(SesionSso::acreditaMfa(['acr' => 'urn:hefesto:acr:pwd']))->toBeFalse()
            ->and(SesionSso::acreditaMfa(['acr' => ['urn:hefesto:acr:mfa']]))->toBeFalse()
            ->and(SesionSso::acreditaMfa([]))->toBeFalse();
    });

    it('un amr que no es lista o trae valores no string no acredita', function () {
        config()->set('acceso.sso.amr_aceptados', ['mfa', 1, true]);

        expect(SesionSso::acreditaMfa(['amr' => 'mfa']))->toBeFalse()
            ->and(SesionSso::acreditaMfa(['amr' => [1]]))->toBeFalse()
            ->and(SesionSso::acreditaMfa(['amr' => [true]]))->toBeFalse()
            ->and(SesionSso::acreditaMfa(['amr' => ['MFA']]))->toBeFalse()
            ->and(SesionSso::acreditaMfa(['amr' => ['mfa']]))->toBeTrue();
    });
});
```

Verificación roja (antes del código), registrada con verificar.sh:
```bash
bash $S/verificar.sh acceso-sso-mfa 1 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http/ExencionesTest.php'
```
Salida esperada: falla, entre otros, `BYPASS: la marca sso sola...` (hoy da 200).

Luego el código del contrato (sección «Contrato final», puntos 1-6).

Verificación verde:
```bash
bash $S/verificar.sh acceso-sso-mfa 1 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http/ExencionesTest.php'
```
Salida esperada: todos pasan, exit 0.

Criterios de aceptación:
- `BYPASS` rojo antes del código y verde después.
- `SesionSso::exime` exige las tres condiciones del punto 2, con comparaciones estrictas.
- Config por omisión: listas vacías; con ellas `acreditaMfa` siempre es `false`.
- Ningún otro test del paquete cambia de resultado.

## Tarea 2: README y CHANGELOG

Archivos: `tests/ReadmeTest.php`, `README.md`, `CHANGELOG.md`.

Primero el test: en `tests/ReadmeTest.php:13-21` agregar a la lista
`'SesionSso::marcar'` y `'acceso.sso.amr_aceptados'`.

Verificación roja:
```bash
bash $S/verificar.sh acceso-sso-mfa 2 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/ReadmeTest.php'
```

Luego:
- README, tabla `README.md:141-155`: fila «MFA del IdP que exime al SSO |
  `sso.amr_aceptados`, `sso.acr_aceptados` (vacías = el SSO nunca exime)».
- README, sección «Exenciones por sesión (SSO propio)» (`README.md:157-180`), reescrita:
  - La exención exige `sso === true`, `sso_mfa === true` y `sso_mfa_cuenta`
    igual a la cuenta autenticada; las tres las escribe `SesionSso::marcar()`.
  - El controlador de SSO, tras validar el ID token (firma, `iss`, `aud`,
    `exp`, `nonce`), `Auth::login($usuario)` y `session()->regenerate()`, llama
    `SesionSso::marcar($usuario, $claims)`; nunca escribe las marcas a mano ni
    desde la petición.
  - Configurar `acceso.sso.amr_aceptados` (valores `amr` de RFC 8176, p. ej.
    `['mfa', 'otp', 'hwk', 'swk']`) y/o `acceso.sso.acr_aceptados`. Vacías por
    omisión: sin configurarlas el SSO nunca exime y la MFA local se pide.
  - Advertencia: `otp`, `hwk`, `swk` nombran un método y no garantizan solos
    dos factores; `mfa` es el valor explícito. Elegir según lo que emita el IdP.
  - Ejemplo:
    ```php
    // tras validar el ID token, Auth::login($usuario) y session()->regenerate():
    \Hefesto\Acceso\Exenciones\SesionSso::marcar($usuario, $claimsDelIdToken);
    ```
  - Se conserva la mención a `acceso.exenciones` y el resto de viñetas.
- CHANGELOG: bajo `## [Sin publicar]` agregar `### Seguridad` (el encabezado
  `## [0.2.1] — 2026-12-01` lo pone el commit de release, como hizo `e6d58fe`):
  «`SesionSso` ya no exime con solo `session('sso') === true`: exige además
  `sso_mfa === true` atado a la cuenta (`sso_mfa_cuenta`), que escribe
  `SesionSso::marcar($usuario, $claims)` solo si el `amr` o el `acr` del IdP
  están en `acceso.sso.amr_aceptados` / `acceso.sso.acr_aceptados` (vacías por
  omisión: no exime). **Cambio incompatible** para quien tuviera la exención
  activa (opt-in; ningún sistema conocido la usa): debe llamar
  `SesionSso::marcar()` y configurar las listas.»

Verificación:
```bash
bash $S/verificar.sh acceso-sso-mfa 2 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/ReadmeTest.php'
```
Salida esperada: verde, exit 0.

## Versión

0.2.1 por decisión de César: es un arreglo de seguridad de una exención opt-in
que ningún sistema activa; la ruptura solo afecta a quien hubiera activado el
bypass, y se documenta como incompatible en el CHANGELOG. La sesión arquitecta
pone el encabezado en el commit de release.

## Verificación final

```bash
bash $S/verificar.sh acceso-sso-mfa final '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest'
bash $S/verificar.sh acceso-sso-mfa final '~/bin/carga-segura acceso-stan -- ./vendor/bin/phpstan analyse --memory-limit=1G'
bash $S/verificar.sh acceso-sso-mfa final './vendor/bin/pint --test'
bash $S/verificar.sh acceso-sso-mfa final 'composer audit'
```
PHPStan nivel 8 sin baseline (`phpstan.neon` no se toca). Todo exit 0.

## Fuera de alcance

- Implementar un controlador de SSO/OIDC en el paquete o validar tokens.
- Cambiar `Exenciones`, los middlewares (salvo los dos comentarios) o la marca
  `auth.two_factor_verified`.
- `composer test:mariadb` (Docker), navegador o E2E: no se corren en este carril.
- Tocar `phpstan.neon`, `pint.json`, `.githooks/`, `composer.json`/`composer.lock`.
- Subir o exportar `CARGA_MAX_*` / `CARGA_MAX_TRABAJOS` o cualquier cupo de
  `carga-segura`: **prohibido**. Lo pesado va por `~/bin/carga-segura` con sus
  valores por omisión.
- Editar archivos de la skill del arquitecto o su estado.
- Push, PR, merge, versión o tag (los hace la sesión arquitecta).

PLAN_LISTO
