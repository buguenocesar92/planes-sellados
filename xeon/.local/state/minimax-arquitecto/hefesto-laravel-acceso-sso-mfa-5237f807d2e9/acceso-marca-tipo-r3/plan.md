# Plan: la marca del segundo factor se ata al TIPO de cuenta además del id (acceso 0.2.1)

Segundo slug de la rama `feature/acceso-sso-exige-mfa`, sellado sobre los commits del
slug `acceso-sso-mfa` (4d6e498, 4f6557d): la revisión ve solo este diff.
Hallazgo del carril 0.3.0, confirmado por la sesión arquitecta y aprobado por el
coordinador y dev-8a. Zona sensible (auth): critica Copilot antes de sellar.

Crítica previa: Copilot (`copilot-worker`, cuenta buguenocesar92), ronda 1:
CRITICA: OBJECIONES (4 válidas: rojo aislado con arrays literales, test de id no
escalar sin excepción, formato contractual literal, `tipo` no string). Incorporadas
abajo. La 5 (archivos no adjuntos, `$S`) no aplica: los archivos existen en el repo y
`$S` es la carpeta de scripts de la skill que exporta el constructor.
Ronda 2: CRITICA: OBJECIONES (4: `use Cliente` en ExencionesTest, contrato de
excepción de `identidad()`/`marcar()` sin marcas parciales, tenant/conexión, README
explícito). Incorporadas; la de tenant queda declarada fuera de alcance.
Ronda 3: CRITICA: SIN_OBJECIONES. Se sella con ARQ_CRITICA_PLAN=0 porque la crítica de zona sensible ya la hizo Copilot (regla dev-8c).

## Estado al re-sellar (r2, 2-dic)

Este plan es el v1 original de `acceso-marca-tipo` (commit bfd906f), re-sellado como `-r2` con la verificación
final adaptada al régimen del 2-dic. El v2 que generó el replan automático de Codex queda descartado.
Las Tareas 1 y 2 ya están construidas en los commits 7741af0 y 375a571. Su rojo quedó registrado en
`acceso-marca-tipo/verificacion.txt`. En este slug se registran desde cero los verdes de cada tarea, que son tests
puntuales, y la verificación final.

## Estado al re-sellar (r3, 2-dic)

r2 tenía como base e89e4c0 (el commit de su propio plan), así que la compuerta mecánica no vio cambios. r3 es el mismo
plan sellado con base bfd906f, el commit anterior al código (7741af0 y 375a571), para que la revisión incluya el arreglo.

## Diagnóstico

- `src/Http/Middleware/TwoFactorAuthentication.php:46-49`: `marcar()` guarda en
  `auth.two_factor_verified` solo `$usuario->getAuthIdentifier()`.
- `src/Http/Middleware/TwoFactorAuthentication.php:55-67`: `estaVerificada()` compara
  solo `(string) marca === (string) id`. Dos modelos autenticables distintos con el
  mismo id (p. ej. `Usuario` #5 y `Cliente` #5, en dos guards de la misma sesión o en
  un guard cuyo provider cambia) comparten la verificación. Afecta a 0.2.0 publicado.
- `src/Exenciones/SesionSso.php` (`exime()` y `marcar()`, slug anterior):
  `MARCA_CUENTA = 'sso_mfa_cuenta'` guarda y compara solo el id: mismo defecto.
- `src/Candados/CandadosDeAcceso.php:456`: el candado que se distribuye a los sistemas
  arma la marca a mano con `$usuario->getAuthIdentifier()`.
- Tests que arman o leen la marca con el id: `tests/Http/TwoFactorAuthenticationTest.php:55`
  y `:169`, `tests/Http/AcotarVidaDeSesionTest.php:19`, `tests/Http/ExencionesTest.php:88`
  y el ayudante `sesionSsoConMfa` + la expectativa de `MARCA_CUENTA`,
  `tests/Livewire/VerificarMfaTest.php:63` y `:109`.
- Fixtures: `tests/Fixtures/Usuario.php` (tabla `users`); `UsuarioConTotp` y
  `UsuarioConToken` la extienden.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa (cambiar el
  valor de una marca y su comparación, con un ayudante estático); no hay tres casos ni
  acoplamiento probado que lo justifique.

## Contrato final

1. Nuevo método en `TwoFactorAuthentication`:
   ```php
   /**
    * La identidad que guarda una marca: la CLASE del modelo y su id. Con solo
    * el id, `Usuario` #5 y `Cliente` #5 compartían la verificación.
    *
    * @return array{tipo: class-string, cuenta: string}
    */
   public static function identidad(Authenticatable $usuario): array
   ```
   Devuelve `['tipo' => $usuario::class, 'cuenta' => (string) $usuario->getAuthIdentifier()]`.
   Si `getAuthIdentifier()` no es `int|string`, `identidad()` lanza
   `InvalidArgumentException` (así `marcar()` nunca escribe una marca vacía). El
   comparador (punto 4, `esLaMisma`) valida el id ANTES y devuelve `false` sin llamar
   a `identidad()`: `estaVerificada` y `SesionSso::exime` nunca propagan esa excepción.
2. `marcar($usuario)`: `session()->put(self::MARCA, self::identidad($usuario))`.
3. `estaVerificada(?Authenticatable $usuario)`: `false` sin usuario; `true` solo si la
   marca es un array con exactamente esas dos claves, ambas `string`, y
   `$marca['tipo'] === $usuario::class && $marca['cuenta'] === (string) id` (id
   `int|string`). **Una marca vieja (escalar: el id solo, o `true`) cuenta como NO
   verificada**: esa sesión vuelve a pedir el segundo factor una vez.
4. `SesionSso::marcar()`: calcula PRIMERO `$identidad = TwoFactorAuthentication::identidad($usuario)`
   (antes de escribir ninguna marca, para que una excepción no deje marcas parciales) y
   `MARCA_CUENTA` guarda esa identidad.
   `SesionSso::exime()`: exige además que `MARCA_CUENTA` cumpla la misma comparación
   que el punto 3 contra `$request->user()`. Reutilizar un comparador común (p. ej. un
   `public static function esLaMisma(mixed $marca, ?Authenticatable $usuario): bool` en
   `TwoFactorAuthentication`, usado por `estaVerificada` y por `SesionSso::exime`).
5. `src/Candados/CandadosDeAcceso.php:456`: usa `TwoFactorAuthentication::identidad($usuario)`.
6. Docblocks de `MARCA`, `marcar`, `estaVerificada` y de `SesionSso` dicen «clase y id».

## Tarea 1: tests (rojo) y arreglo

Archivos: `tests/Fixtures/Cliente.php` (nuevo), `tests/Http/TwoFactorAuthenticationTest.php`,
`tests/Http/ExencionesTest.php`, `tests/Http/AcotarVidaDeSesionTest.php`,
`tests/Livewire/VerificarMfaTest.php`, `src/Http/Middleware/TwoFactorAuthentication.php`,
`src/Exenciones/SesionSso.php`, `src/Candados/CandadosDeAcceso.php`.

a) Fixture nueva `tests/Fixtures/Cliente.php`:
```php
<?php

namespace Hefesto\Acceso\Tests\Fixtures;

/** Otro modelo autenticable sobre la misma tabla: mismo id, distinta clase. */
class Cliente extends Usuario
{
}
```

b) Los tests existentes que arman la marca con el id pasan a un **array literal**
`['tipo' => <Clase>::class, 'cuenta' => (string) $usuario->getAuthIdentifier()]`
(líneas del diagnóstico), y las expectativas `toBe($usuario->getAuthIdentifier())` /
`toBe($usuario->getKey())` sobre `MARCA` y `MARCA_CUENTA` pasan a
`toBe(['tipo' => <Clase>::class, 'cuenta' => (string) $id])` con la clase concreta
del usuario del test. Los tests NO llaman a `identidad()`: así el rojo falla por la
aserción y no por un método inexistente, y se comprueba el formato contractual y no
solo que dos llamadas coincidan. El ayudante `sesionSsoConMfa` usa
`'sso_mfa_cuenta' => ['tipo' => $usuario::class, 'cuenta' => (string) $usuario->getAuthIdentifier()]`.
El test `una marca booleana de versiones anteriores ya no vale` se conserva igual.
(`src/Candados/CandadosDeAcceso.php` sí usa `identidad()`; es código del paquete.)

c) Nuevos en `tests/Http/TwoFactorAuthenticationTest.php` (dentro del mismo
`describe` que contiene `la marca guarda el id de quien verificó`, que se renombra a
`la marca guarda la clase y el id de quien verificó`):

```php
    it('la marca de un modelo no verifica a otro modelo con el mismo id', function () {
        $usuario = administrador();
        $cliente = Cliente::query()->findOrFail($usuario->getKey());
        expect($cliente->getAuthIdentifier())->toBe($usuario->getAuthIdentifier());

        $this->actingAs($usuario);
        TwoFactorAuthentication::marcar($usuario);

        expect(TwoFactorAuthentication::estaVerificada($usuario))->toBeTrue()
            ->and(TwoFactorAuthentication::estaVerificada($cliente))->toBeFalse();
    });

    it('dos guards en la misma sesión con modelos distintos y el mismo id no comparten el segundo factor', function () {
        config()->set('auth.providers.clientes', ['driver' => 'eloquent', 'model' => Cliente::class]);
        config()->set('auth.guards.clientes', ['driver' => 'session', 'provider' => 'clientes']);
        Route::middleware(['web', 'auth:clientes', 'mfa'])->get('/portal-clientes', fn (): string => 'portal');

        $usuario = administrador();
        $cliente = Cliente::query()->findOrFail($usuario->getKey());

        $this->actingAs($usuario, 'web');
        TwoFactorAuthentication::marcar($usuario);
        $this->get('/algo-protegido')->assertOk();

        $this->actingAs($cliente, 'clientes')->get('/portal-clientes')->assertRedirect(route('mfa.verify'));
    });

    it('un mismo guard que cambia de provider entre peticiones no hereda la marca del otro modelo', function () {
        config()->set('auth.providers.clientes', ['driver' => 'eloquent', 'model' => Cliente::class]);
        $usuario = administrador();
        $this->actingAs($usuario);
        TwoFactorAuthentication::marcar($usuario);
        $this->get('/algo-protegido')->assertOk();

        // El guard `web` pasa del provider `users` (Usuario) a `clientes` (Cliente), mismo id.
        config()->set('auth.guards.web.provider', 'clientes');
        auth()->forgetGuards();
        $cliente = Cliente::query()->findOrFail($usuario->getKey());

        $this->actingAs($cliente)->get('/algo-protegido')->assertRedirect(route('mfa.verify'));
    });

    it('una sesión abierta con el formato viejo (solo el id) vuelve a pedir el segundo factor', function () {
        $usuario = administrador();

        $this->actingAs($usuario)
            ->withSession([TwoFactorAuthentication::MARCA => $usuario->getAuthIdentifier()])
            ->get('/algo-protegido')
            ->assertRedirect(route('mfa.verify'));

        $this->withSession([TwoFactorAuthentication::MARCA => (string) $usuario->getAuthIdentifier()])
            ->get('/algo-protegido')
            ->assertRedirect(route('mfa.verify'));
    });

    it('una marca con forma de identidad pero con valores no string o claves de más no vale', function () {
        $usuario = administrador();
        $this->actingAs($usuario);
        $id = $usuario->getAuthIdentifier();

        foreach ([
            ['tipo' => Usuario::class, 'cuenta' => $id],                       // cuenta int, no string
            ['tipo' => Usuario::class],                                         // falta cuenta
            ['tipo' => Cliente::class, 'cuenta' => (string) $id],               // otra clase
            ['tipo' => Usuario::class, 'cuenta' => (string) $id, 'x' => 1],     // clave de más
            ['tipo' => 1, 'cuenta' => (string) $id],                            // tipo no string
        ] as $marca) {
            $this->withSession([TwoFactorAuthentication::MARCA => $marca])
                ->get('/algo-protegido')
                ->assertRedirect(route('mfa.verify'));
        }
    });

    it('una cuenta con id no escalar nunca queda verificada ni exenta, y no revienta', function () {
        $raro = new class extends Usuario
        {
            public function getAuthIdentifier(): mixed
            {
                return ['no', 'escalar'];
            }
        };
        session()->put(TwoFactorAuthentication::MARCA, ['tipo' => $raro::class, 'cuenta' => '']);

        expect(TwoFactorAuthentication::estaVerificada($raro))->toBeFalse()
            ->and(fn () => TwoFactorAuthentication::identidad($raro))->toThrow(InvalidArgumentException::class);

        // marcar() no escribe nada si la identidad es inválida.
        session()->forget(TwoFactorAuthentication::MARCA);
        expect(fn () => TwoFactorAuthentication::marcar($raro))->toThrow(InvalidArgumentException::class)
            ->and(session()->has(TwoFactorAuthentication::MARCA))->toBeFalse();

        // SesionSso::marcar() tampoco deja marcas parciales.
        config()->set('acceso.sso.amr_aceptados', ['mfa']);
        session()->forget(['sso', 'sso_mfa', 'sso_mfa_cuenta']);
        expect(fn () => \Hefesto\Acceso\Exenciones\SesionSso::marcar($raro, ['amr' => ['mfa']]))->toThrow(InvalidArgumentException::class)
            ->and(session()->has('sso'))->toBeFalse()
            ->and(session()->has('sso_mfa'))->toBeFalse()
            ->and(session()->has('sso_mfa_cuenta'))->toBeFalse();

        config()->set('acceso.exenciones', [\Hefesto\Acceso\Exenciones\SesionSso::class]);
        $peticion = \Illuminate\Http\Request::create('/admin', 'GET');
        $peticion->setLaravelSession(app('session')->driver());
        $peticion->session()->put('sso', true);
        $peticion->session()->put('sso_mfa', true);
        $peticion->session()->put('sso_mfa_cuenta', ['tipo' => $raro::class, 'cuenta' => '']);
        $peticion->setUserResolver(fn () => $raro);

        expect(\Hefesto\Acceso\Support\Exenciones::aplica($peticion, TwoFactorAuthentication::class))->toBeFalse();
    });
```
(Agregar `use Hefesto\Acceso\Tests\Fixtures\Cliente;` arriba.)

d) Nuevo en `tests/Http/ExencionesTest.php` (agregar `use Hefesto\Acceso\Tests\Fixtures\Cliente;`
arriba), dentro de `describe('con SesionSso configurada', ...)`:
```php
    it('la MFA del IdP acreditada a un modelo no exime a otro modelo con el mismo id', function () {
        $usuario = administradorSinSegundoFactor();
        $cliente = Cliente::query()->findOrFail($usuario->getKey());

        $peticion = peticionDePanelConSesion(sesionSsoConMfa($usuario));
        $peticion->setUserResolver(fn () => $cliente);

        expect(Exenciones::aplica($peticion, TwoFactorAuthentication::class))->toBeFalse();

        $peticion->setUserResolver(fn () => $usuario);
        expect(Exenciones::aplica($peticion, TwoFactorAuthentication::class))->toBeTrue();
    });

    it('una marca de cuenta SSO con el formato viejo (solo el id) no exime', function () {
        $usuario = administradorSinSegundoFactor();

        $this->withSession(['sso' => true, 'sso_mfa' => true, 'sso_mfa_cuenta' => $usuario->getAuthIdentifier()])
            ->get('/admin')->assertRedirect(route('mfa.verify'));
    });
```

Verificación roja (antes del código):
```bash
bash $S/verificar.sh acceso-marca-tipo-r3 1 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http/TwoFactorAuthenticationTest.php tests/Http/ExencionesTest.php'
```
Salida esperada: fallan al menos `la marca de un modelo no verifica a otro...`,
`dos guards...`, `un mismo guard...`, `formato viejo...` (hoy pasan con el id solo).

Luego el código (Contrato final 1-6). Verificación verde:
```bash
bash $S/verificar.sh acceso-marca-tipo-r3 1 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http tests/Livewire'
```

Criterios de aceptación:
- Los tests nuevos fueron rojos antes y verdes después.
- Una marca vieja (escalar) nunca verifica ni exime.
- `CandadosDeAcceso` usa `identidad()`.

## Tarea 2: CHANGELOG y README

Archivos: `CHANGELOG.md`, `README.md`.
- CHANGELOG, bajo `## [Sin publicar]` → `### Seguridad` (la sección ya existe por el
  slug anterior: agregar una viñeta): «La marca del segundo factor
  (`auth.two_factor_verified`) y la de cuenta del SSO (`sso_mfa_cuenta`) guardan la
  clase del modelo además del id (`TwoFactorAuthentication::identidad()`). En **0.2.0**
  dos modelos autenticables distintos con el mismo id (dos guards en la misma sesión, o
  un guard que cambia de provider) compartían la verificación. **Al actualizar**, las
  sesiones abiertas con la marca vieja (solo el id) cuentan como no verificadas y
  vuelven a pedir el segundo factor una vez. Quien arme la marca a mano en sus pruebas
  debe usar `TwoFactorAuthentication::identidad($usuario)`.»
- README, sección «Exenciones por sesión (SSO propio)»: reemplazar toda descripción de
  `sso_mfa_cuenta` como «el id» / «la cuenta autenticada» por «la clase del modelo y el
  id de la cuenta a la que el IdP acreditó el segundo factor». Agregar en la sección del
  segundo factor una línea: la marca `auth.two_factor_verified` guarda clase e id; en
  pruebas se arma con `TwoFactorAuthentication::identidad($usuario)`. Ninguna frase del
  README puede seguir diciendo que alguna de las dos marcas guarda solo el id.

Verificación:
```bash
bash $S/verificar.sh acceso-marca-tipo-r3 2 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/ReadmeTest.php'
```

## Verificación final

Régimen del 2-dic: en el Xeon no se corren suites completas («nada de carga en este xeon nunca más», César,
2-dic 02:30). La evidencia remota la decidió el coordinador general (Brain/dev-1f) aplicando esa regla de César, y
tooling (dev-74) la validó. Pest y PHPStan completos se verifican en el CI del PR #14
(buguenocesar92/hefesto-laravel-acceso): sus jobs «Pint + PHPStan + Pest» y «Pest sobre MariaDB» corren
`./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` y `./vendor/bin/pest`.

Remoto (CI del PR en HEAD, todo pass/skipping, headRefOid = HEAD), con el comando literal del coordinador:
```bash
bash $S/verificar.sh acceso-marca-tipo-r3 final 'gh pr checks 14 -R buguenocesar92/hefesto-laravel-acceso --watch --interval 300 && test "$(gh pr view 14 -R buguenocesar92/hefesto-laravel-acceso --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 14 -R buguenocesar92/hefesto-laravel-acceso --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```
Local (livianos):
```bash
bash $S/verificar.sh acceso-marca-tipo-r3 final './vendor/bin/pint --test'
bash $S/verificar.sh acceso-marca-tipo-r3 final 'composer audit'
bash $S/verificar.sh acceso-marca-tipo-r3 final '~/bin/carga-segura acceso-rtf -- red-team-fuzzer .'
bash $S/verificar.sh acceso-marca-tipo-r3 final '~/bin/carga-segura acceso-upd -- universal-pattern-detector --with-semgrep .'
```
Todo exit 0.

## Restricciones del constructor

- Prohibido docker y la inspección de contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros procesos o contenedores.
- Prohibido editar `verificacion.txt` a mano (solo `verificar.sh`).
- El motor de pruebas queda fijo: Pest sobre Testbench + SQLite en memoria con los
  comandos de este plan.
- Prohibido subir o exportar `CARGA_MAX_*` o cualquier cupo de `carga-segura`, y usar
  `nice`/`ionice`.

## Fuera de alcance

- La «política» de la marca (es de 0.3.0) y los hallazgos ACC-01/02/03 (van a 0.2.2).
- Discriminar tenant o conexión en la identidad: el paquete no tiene multi-tenancy y
  supone una conexión por modelo; clase + id identifica una cuenta. Se anota para 0.3.0
  en `acceso-sso-mfa/siguientes.md`.
- Cambiar el nombre de la clave de sesión `auth.two_factor_verified`.
- Tocar `phpstan.neon`, `pint.json`, `.githooks/`, `composer.*`.
- Editar la skill del arquitecto o su estado. Push, PR, versión o tag.

PLAN_LISTO
