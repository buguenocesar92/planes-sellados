# Plan `mfa-dueno-polimorfico-r2`: terminar el anexo del dueño polimórfico (B3, acceso 0.3.0, documentación) y dos rojos heredados

Continúa `mfa-dueno-polimorfico` (sellado, Copilot ronda 4) en el mismo worktree
`/home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0`, rama `feature/mfa-0-3-0` (PR #14, repo
`Hefesto-spa/hefesto-laravel-mfa`). Zona sensible (MFA, passkeys, migraciones). Rige la spec del plan original.
Dueño del repo confirmado el 10-dic: `gh repo view Hefesto-spa/hefesto-laravel-mfa --json nameWithOwner` →
`Hefesto-spa/hefesto-laravel-mfa` (transferido; `buguenocesar92/…` redirige). `composer.json` se alinea con
Hefesto-spa al integrar develop (plan `mfa-integrar-develop`), no aquí.
Este r2 existe por **un error del plan sellado** (Tarea 3) y porque `verificacion.txt` del slug original ya tiene un
verde fallido de esa tarea (solo anexar): la evidencia sigue aquí, desde cero.

## Estado (10-dic): segunda ronda extra de sellado autorizada por César

La primera ronda extra de crítica Opus trajo 6 objeciones (dos mayores: la 5, la suspensión de B3 no rige en el
login con passkey de Spatie y no estaba documentado; la 6, faltaba un rojo de mutación de la segunda barrera). Las
seis están aplicadas en este plan (diagnóstico 2, Tarea 1 pasos 2 y 4, Tarea 2 «Pasos», Tarea 4 tabla de llaves y
frase de Spatie). César autorizó el 10-dic UNA ronda más: sin objeciones mayores se sella y se construye (B3
incluido); con una objeción mayor nueva queda BLOQUEADO hasta el 11-dic.

## Sellado forzado (César, 10-dic)

La segunda ronda extra de crítica Opus (18:32) trajo solo tres objeciones **menores** (el crítico lo dice: no tocan
seguridad ni dejan pasar código malo): (1) Tarea 4 sin el paso 8 completo ni la advertencia de los dos segundos
factores; (2) el commit de la Tarea 2 no incluía los tests cambiados por la regla de llaves fijas; (3) el docblock de
`AjustesMfa.php:323`. Las tres están aplicadas abajo (Tarea 2: tabla de llaves y commit; Tarea 4: punto (iv), frase
de convivencia y su verificación). Sin objeción mayor nueva, por la decisión de César del 10-dic se sella con
`ARQ_CRITICA_PLAN=0`.

## Diagnóstico

Medido el 10-dic:

1. **Hecho y commiteado** en el slug original: Tarea 1 (B1, `96e4b83`) y Tarea 2 (B2, `44c1f5a`), con verde
   registrado en `.superpowers/minimax/mfa-dueno-polimorfico/verificacion.txt`. No se rehacen.
2. **Tarea 3 (B3) bloqueada por el test sellado.** `bloqueo.md` del slug original: los tests 2 y 3 de
   `PasskeyPosiblementeClonadaTest` usan `->toThrow(Throwable::class)`. En el Pest instalado
   (`vendor/pestphp/pest/src/Mixins/Expectation.php:965`) `toThrow(string)` usa `class_exists()`; `Throwable` es
   interfaz, así que Pest lo toma como **texto del mensaje** y exige que «Invalid counter.» contenga «Throwable».
   Corrección: `->toThrow(\Webauthn\Exception\CounterException::class)`
   (`vendor/web-auth/webauthn-lib/src/Exception/CounterException.php:9`, `final class CounterException extends
   WebauthnException`), que es la excepción del contrato de la librería que el plan ya pedía lanzar.
   La implementación de B3 está **en el working tree sin commitear** (es de este slug y se parte de ella):
   `config/hefesto-mfa.php`, `src/Metodos/Passkey.php`, `src/Metodos/Passkey/ConfigurarCeremonia.php`,
   `src/Notifications/MetodoMfaCambiado.php`, nuevos `src/Eventos/PasskeyPosiblementeClonada.php`,
   `src/Metodos/Passkey/ContadorDeFirmas.php` y `tests/Feature/PasskeyPosiblementeClonadaTest.php`. Con el test
   corregido pasan los 5 tests heredados (3/5 hoy, los 2 restantes solo por esto); el archivo final tiene 8. Firma del vendor verificada:
   `CounterChecker::check(CredentialRecord, int): void` y `CeremonyStepManagerFactory::setCounterChecker`.
3. **Rojo heredado A, `MfaOctaneSinEstadoResidualTest`** («no declara propiedades estáticas mutables en src»):
   falla por `src/Support/GuionDePasskeys.php:17` (`private static ?string $js = null;`, cacheado en `:21` con
   `??=`), que entró con `mfa-totp-passkeys`. El test (`tests/Feature/MfaOctaneSinEstadoResidualTest.php:29-35`)
   solo permite `$ultimoMotivo`, `$tieneColumna` y `$tieneTabla`. El CI de la PR lo daría rojo.
4. **Rojo heredado B, `PurgaDeCodigosEnClaroTest` «se publica con la etiqueta hefesto-mfa-migrations…»**
   (`tests/Feature/PurgaDeCodigosEnClaroTest.php:23-37`): el proveedor publica en ese grupo
   (`src/HefestoMfaServiceProvider.php:382-395`) también `agregar_totp_a_users.php.stub`, `crear_passkeys.php.stub`
   (de `mfa-totp-passkeys`) y `agregar_tipo_de_dueno_a_credenciales_mfa.php.stub` (Tarea 1), y la lista esperada no
   los tiene. El CI lo daría rojo.
5. **Desfase del plan original, Tarea 4:** manda publicar la migración nueva en el grupo
   `hefesto-mfa-new-migrations`, que **no existe** en el proveedor (grupos reales: `hefesto-mfa-config`,
   `-views`, `-migrations`, `-migracion-respaldo`, `-migracion-microsegundos`, `-migracion-dispositivos`,
   `-migracion-ajustes`). Las tablas nuevas de la 0.3.0 se publican en `hefesto-mfa-migrations`; ahí va también
   `agregar_columnas_del_codigo_por_correo`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: r2 no introduce ningún patrón nuevo; la política del contador
  ya se evaluó como Strategy en el plan original y aquí solo se termina, se corrige un test y se arreglan dos rojos de causa.

## Reglas para el constructor

- Rigen **todas** las «Reglas para el constructor» de `.superpowers/minimax/mfa-dueno-polimorfico/plan.md:13-58` y
  `.superpowers/minimax/mfa-dueno-polimorfico/anexo-reglas-20261202.md`, con el slug `mfa-dueno-polimorfico-r2`
  en `verificar.sh` y en `~/bin/carga-segura mfa-dueno-polimorfico-r2 -- …`.
- **Excepciones a las reglas heredadas (solo estas):** r2 deja sin efecto `plan.md:28` («sin tocar … tests de
  aceptación») y `plan.md:51` («`PurgaDeCodigosEnClaroTest` no se toca») **únicamente** para
  `tests/Feature/PasskeyPosiblementeClonadaTest.php` (Tarea 1, con el texto de abajo) y para la lista esperada del
  test «se publica con la etiqueta hefesto-mfa-migrations…» de `PurgaDeCodigosEnClaroTest` (Tarea 2). Nada más.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Sin `cd`: `git -C <ruta>`, `env -C <ruta>`.
- Toda evidencia SOLO con `env -C <ruta> bash $S/verificar.sh mfa-dueno-polimorfico-r2 <N> [--rojo] '<cmd>'`.
- Commit por tarea: primero `git -C <ruta> add -- <rutas nuevas (sin rastrear) de la tarea>`, después
  `git -C <ruta> -c core.fsmonitor=false commit --only -- <todas las rutas de la tarea>`, mensaje literal de cada
  tarea, en español, sin atribución a IA, sin `--no-verify`, sin `*_OMITIR`, sin SKIP_PREPUSH. Si el hook de
  pre-commit reformatea, se vuelve a `git add`/commit de esos mismos archivos hasta `git status --short` limpio; si
  un hook bloquea por otra razón, no se rodea: `bloqueo.md` y PARAR.
- Prohibido: docker, `git stash/reset/checkout -- ./clean`, editar `verificacion.txt` o planes, `~/.local/state`,
  la skill, `phpstan.neon`, `.githooks`, subir `CARGA_MAX_*`, leer `.env` o entornos ajenos, procesos ajenos,
  pkill, push, PR. `composer.json` solo en la Tarea 2.
- Regresión por tarea: además del comando de la tarea, un pest por carga-segura con los tests de `tests/` que
  mencionen las clases tocadas (grep), en exit 0. Si un test existente falla por el cambio y arreglarlo exige
  cambiar aserciones fuera de lo que este plan autoriza: `bloqueo.md` y PARAR. Si un test es contradictorio, PARAR.
- **Rojos heredados que este plan arregla después no bloquean:** `MfaOctaneSinEstadoResidualTest` (se arregla en
  la Tarea 3) y el test de publicación de `PurgaDeCodigosEnClaroTest` (Tarea 2) ya estaban rojos en el commit base
  `44c1f5a`. En la regresión de una tarea anterior a la que los arregla se excluyen por nombre del comando de
  regresión y se anota en el mensaje del commit «excluido: <test>, rojo heredado, lo arregla la Tarea N». Cualquier
  otro rojo sigue la regla de PARAR.
- PHPStan acotado a los archivos de `src/` tocados (`./vendor/bin/phpstan analyse <archivos> --memory-limit=1G`,
  nivel 8 por `phpstan.neon`) y `./vendor/bin/pint <archivos>` por tarea (incluye los tests nuevos o tocados),
  registrados con verificar.sh.

## Tarea 1: B3, contador de firmas que no avanza (corrige el test sellado)

**Pasos:**
1. La especificación de B3 es la de `.superpowers/minimax/mfa-dueno-polimorfico/plan.md:431-454` (archivos,
   reglas del contador, evento sin credencial ni clave pública, auditoría `mfa.passkey_posiblemente_clonada` con
   `['metodo' => 'passkey', 'motivo' => 'contador_invalido']`, política `webauthn.contador_invalido` =
   `env('MFA_PASSKEY_CONTADOR_INVALIDO', 'rechazar_y_suspender')` que falla cerrado ante un valor desconocido,
   `suspendida_en`, `MetodoMfaCambiado('passkey', 'suspendido')`, `Passkey::verificar` y `registrado()` ignoran
   las suspendidas, `ConfigurarCeremonia` fija el checker). Se parte de la implementación del working tree.
2. `tests/Feature/PasskeyPosiblementeClonadaTest.php` queda **exactamente** con el texto de abajo (el del plan
   original con los dos `toThrow` corregidos y **tres casos nuevos**: «una llave suspendida se rechaza antes de llegar
   a la ceremonia», «check() del contrato encuentra la llave por su id crudo…» y «el proveedor cablea la ceremonia…»).
   Qué barrera cubre cada caso de suspensión: el **cuarto** («ya no sirve para entrar ni cuenta como registrada») manda
   `'{"id":"cred-1"}'`, que `estaSuspendida` no decodifica a la fila, así que cubre la **segunda** barrera
   (`$encontrada->getAttribute('suspendida_en') !== null`, tras la acción de Spatie) y `registrado()`; el **sexto**
   cubre la revisión previa `estaSuspendida($credencial)`.
3. `src/Models/Passkey.php:15`: el docblock pasa de `@property int|null $suspendida_en` a
   `@property \Illuminate\Support\Carbon|null $suspendida_en` (el cast es `datetime`, `:29`); PHPStan acotado
   también sobre ese archivo.
4. **Rojos de mutación**, en este orden fijo: primero Pint y PHPStan de la tarea, después el verde completo del
   archivo, y recién después las dos mutaciones (así Pint no mueve las líneas entre medio). Antes de mutar, guardar
   `git diff -- src/Metodos/Passkey.php > .superpowers/minimax/mfa-dueno-polimorfico-r2/passkey-antes.diff`.
   Los bloques se identifican **por contenido**, no por número de línea:
   - (a) Revisión previa: comprobar que `grep -c 'estaSuspendida(\$credencial)' src/Metodos/Passkey.php` da `1`;
     comentar el `if ($this->estaSuspendida($credencial)) { return false; }` que precede al `try` de
     `FindPasskeyToAuthenticateAction`; registrar
     `bash $S/verificar.sh mfa-dueno-polimorfico-r2 1 --rojo '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest tests/Feature/PasskeyPosiblementeClonadaTest.php --filter="antes de llegar a la ceremonia"'`;
     restaurar y comprobar `git diff -- src/Metodos/Passkey.php | diff - .superpowers/minimax/mfa-dueno-polimorfico-r2/passkey-antes.diff` sin salida.
   - (b) Segunda barrera: comprobar que `grep -c "getAttribute('suspendida_en') !== null" src/Metodos/Passkey.php` da `1`;
     en la condición `if ($encontrada === null || $encontrada->getAttribute('suspendida_en') !== null)` quitar solo
     `|| $encontrada->getAttribute('suspendida_en') !== null`; registrar
     `bash $S/verificar.sh mfa-dueno-polimorfico-r2 1 --rojo '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest tests/Feature/PasskeyPosiblementeClonadaTest.php --filter="ya no sirve para entrar"'`;
     restaurar y la misma comprobación con `diff` sin salida.
   Si alguna mutación **no** da rojo, `bloqueo.md` y PARAR (el test no prueba esa barrera). Luego repetir el verde
   completo del archivo.
5. Verificar (sin cambiar) que `src/Metodos/Passkey/ContadorDeFirmas.php:44` lanza
   `CounterException::create($actual, $guardado, 'Invalid counter.')` y que no hay otro `throw` en la clase.

**Rojo (con el test corregido ya escrito, y sin la clase):** la clase está sin rastrear, así que antes se
respalda en una ruta conocida dentro del slug (si el comando muere sin ejecutar el `trap`, el respaldo sigue ahí):
1. `mkdir -p .superpowers/minimax/mfa-dueno-polimorfico-r2/respaldo && cp src/Metodos/Passkey/ContadorDeFirmas.php .superpowers/minimax/mfa-dueno-polimorfico-r2/respaldo/`
2. `bash $S/verificar.sh mfa-dueno-polimorfico-r2 1 --rojo 'cmp -s src/Metodos/Passkey/ContadorDeFirmas.php .superpowers/minimax/mfa-dueno-polimorfico-r2/respaldo/ContadorDeFirmas.php || exit 0; ~/bin/carga-segura mfa-dueno-polimorfico-r2 -- bash -c "rm src/Metodos/Passkey/ContadorDeFirmas.php || exit 0; trap \"cp .superpowers/minimax/mfa-dueno-polimorfico-r2/respaldo/ContadorDeFirmas.php src/Metodos/Passkey/\" EXIT; ./vendor/bin/pest tests/Feature/PasskeyPosiblementeClonadaTest.php"'`
   (cualquier fallo de preparación sale 0 y el rojo no vale). El borrado ocurre **dentro** del comando que ejecuta
   `carga-segura`, es decir, solo cuando ya dio el cupo: mientras el trabajo espera en la cola la clase sigue en su
   sitio y el worktree compila.
3. `cmp src/Metodos/Passkey/ContadorDeFirmas.php .superpowers/minimax/mfa-dueno-polimorfico-r2/respaldo/ContadorDeFirmas.php`;
   si falla, restaurar desde el respaldo y anotarlo; si el respaldo tampoco está, `bloqueo.md` y PARAR.
Por qué no un worktree desechable: sin `vendor/` propio no corre Pest, y un `vendor/` enlazado resuelve el
autoload contra el `src/` de este worktree (Composer calcula `$baseDir` desde la ruta real), así que cargaría
igual la clase; y el arquitecto no borra worktrees. El rojo de comportamiento (`toThrow`, 5 fallos) ya quedó en
el slug original; este demuestra que el test corregido falla sin la implementación. La ventana sin la clase queda
acotada a la ejecución de Pest (no a la espera en la cola), porque otro agente podría abrir este worktree.

**Test de aceptación** `tests/Feature/PasskeyPosiblementeClonadaTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Eventos\PasskeyPosiblementeClonada;
use Hefesto\Mfa\Metodos\Passkey;
use Hefesto\Mfa\Metodos\Passkey\ConfigurarCeremonia;
use Hefesto\Mfa\Metodos\Passkey\ContadorDeFirmas;
use Hefesto\Mfa\Notifications\MetodoMfaCambiado;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Notification;
use Spatie\LaravelPasskeys\Actions\FindPasskeyToAuthenticateAction;

beforeEach(function (): void {
    Notification::fake();
    $this->cuenta = Usuario::factory()->create();
    $id = DB::table('passkeys')->insertGetId([
        'authenticatable_type' => $this->cuenta->getMorphClass(), 'authenticatable_id' => $this->cuenta->getKey(),
        'name' => 'llave', 'credential_id' => 'cred-1', 'data' => '{}', 'created_at' => now(), 'updated_at' => now(),
    ]);
    $this->llave = Hefesto\Mfa\Models\Passkey::query()->findOrFail($id);
});

it('un contador que avanza, o 0 constante, no es un clon', function (): void {
    Event::fake([PasskeyPosiblementeClonada::class]);
    $contador = app(ContadorDeFirmas::class);

    $contador->evaluar('cred-1', 10, 11);
    $contador->evaluar('cred-1', 0, 0);

    Event::assertNotDispatched(PasskeyPosiblementeClonada::class);
});

it('un contador que no avanza rechaza, emite el evento, audita y suspende la llave', function (): void {
    Event::fake([PasskeyPosiblementeClonada::class]);

    expect(fn () => app(ContadorDeFirmas::class)->evaluar('cred-1', 10, 10))->toThrow(\Webauthn\Exception\CounterException::class);

    Event::assertDispatched(PasskeyPosiblementeClonada::class,
        fn (PasskeyPosiblementeClonada $e) => (string) $e->passkeyId === (string) $this->llave->getKey());
    expect(DB::table('activity_log')->where('event', 'mfa.passkey_posiblemente_clonada')->count())->toBe(1)
        ->and(json_encode(DB::table('activity_log')->get()->all()))->not->toContain('cred-1')
        ->and($this->llave->fresh()->suspendida_en)->not->toBeNull();
    Notification::assertSentTo($this->cuenta, MetodoMfaCambiado::class,
        fn (MetodoMfaCambiado $a) => $a->toArray($this->cuenta) === ['metodo' => 'passkey', 'accion' => 'suspendido']);
});

it('con la política «rechazar» rechaza y audita, pero no suspende', function (): void {
    config()->set('hefesto-mfa.webauthn.contador_invalido', 'rechazar');

    expect(fn () => app(ContadorDeFirmas::class)->evaluar('cred-1', 10, 3))->toThrow(\Webauthn\Exception\CounterException::class);

    expect($this->llave->fresh()->suspendida_en)->toBeNull()
        ->and(DB::table('activity_log')->where('event', 'mfa.passkey_posiblemente_clonada')->count())->toBe(1);
});

it('una llave suspendida ya no sirve para entrar ni cuenta como registrada', function (): void {
    $this->llave->forceFill(['suspendida_en' => now()])->save();
    $buscador = Mockery::mock(FindPasskeyToAuthenticateAction::class);
    $buscador->shouldReceive('execute')->andReturn($this->llave->fresh());
    app()->instance(FindPasskeyToAuthenticateAction::class, $buscador);
    $this->actingAs($this->cuenta);
    session()->put(Passkey::OPCIONES_DE_DESAFIO, '{"challenge":"x"}');

    expect(app(Passkey::class)->verificar($this->cuenta, '{"id":"cred-1"}'))->toBeFalse()
        ->and(app(Passkey::class)->registrado($this->cuenta->fresh()))->toBeFalse();
});

it('una llave suspendida se rechaza antes de llegar a la ceremonia', function (): void {
    $crudo = random_bytes(16);
    $this->llave->forceFill(['credential_id' => Hefesto\Mfa\Models\Passkey::encodeCredentialId($crudo), 'suspendida_en' => now()])->save();
    // Sin la revisión previa `estaSuspendida`, la acción devolvería una llave NO suspendida de esta cuenta y
    // `verificar` daría true: así el test detecta que se borre esa revisión.
    $sinSuspender = $this->llave->fresh();
    $sinSuspender->setAttribute('suspendida_en', null);
    $buscador = Mockery::mock(FindPasskeyToAuthenticateAction::class);
    $buscador->shouldReceive('execute')->andReturn($sinSuspender);
    app()->instance(FindPasskeyToAuthenticateAction::class, $buscador);
    $this->actingAs($this->cuenta);
    session()->put(Passkey::OPCIONES_DE_DESAFIO, '{"challenge":"x"}');
    $id = rtrim(strtr(base64_encode($crudo), '+/', '-_'), '=');

    expect(app(Passkey::class)->verificar($this->cuenta, '{"id":"'.$id.'"}'))->toBeFalse();
});

it('check() del contrato encuentra la llave por su id crudo y la suspende', function (): void {
    $crudo = random_bytes(16);
    $this->llave->forceFill(['credential_id' => Hefesto\Mfa\Models\Passkey::encodeCredentialId($crudo)])->save();
    $registro = Webauthn\CredentialRecord::create($crudo, 'public-key', [], 'none',
        Webauthn\TrustPath\EmptyTrustPath::create(), Symfony\Component\Uid\Uuid::v4(), 'k', 'u', 10);

    expect(fn () => app(ContadorDeFirmas::class)->check($registro, 10))->toThrow(\Webauthn\Exception\CounterException::class);
    expect($this->llave->fresh()->suspendida_en)->not->toBeNull();
});

it('el proveedor cablea la ceremonia de Spatie a ConfigurarCeremonia', function (): void {
    expect(config('passkeys.actions.configure_ceremony_step_manager_factory'))->toBe(ConfigurarCeremonia::class);
});

it('la ceremonia usa este contador', function (): void {
    $fabrica = app(ConfigurarCeremonia::class)->execute();
    $encontrado = false;
    foreach ((new ReflectionObject($fabrica))->getProperties() as $propiedad) {
        $propiedad->setAccessible(true);
        if ($propiedad->isInitialized($fabrica) && $propiedad->getValue($fabrica) instanceof ContadorDeFirmas) {
            $encontrado = true;
        }
    }

    expect($encontrado)->toBeTrue();
});
```

**Verificación (verde):**
`bash $S/verificar.sh mfa-dueno-polimorfico-r2 1 '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest tests/Feature/PasskeyPosiblementeClonadaTest.php'`
(8 passed: el sexto prueba que `Passkey::verificar` rechaza la suspendida con `estaSuspendida` **antes** de
llamar a la acción de Spatie (el mock devuelve la llave sin suspender: sin la revisión, daría true); el séptimo, que
`check()` —la entrada real de producción— encuentra la fila por el id crudo y la suspende; el octavo, el cableado del
proveedor (`HefestoMfaServiceProvider.php:155`)); `bash $S/verificar.sh mfa-dueno-polimorfico-r2 1 'test "$(grep -c "throw " src/Metodos/Passkey/ContadorDeFirmas.php)" = 1 && grep -q "throw CounterException::create(\$actual, \$guardado" src/Metodos/Passkey/ContadorDeFirmas.php'`;
más la regresión, PHPStan y Pint de las reglas.

**Commit:** `git -C <ruta> add -- src/Eventos/PasskeyPosiblementeClonada.php src/Metodos/Passkey/ContadorDeFirmas.php tests/Feature/PasskeyPosiblementeClonadaTest.php`
y `git -C <ruta> -c core.fsmonitor=false commit --only -- config/hefesto-mfa.php src/Metodos/Passkey.php src/Metodos/Passkey/ConfigurarCeremonia.php src/Notifications/MetodoMfaCambiado.php src/Eventos/PasskeyPosiblementeClonada.php src/Metodos/Passkey/ContadorDeFirmas.php src/Models/Passkey.php tests/Feature/PasskeyPosiblementeClonadaTest.php`
(más los que Pint o la regresión obliguen a tocar dentro de lo autorizado), mensaje
`feat(mfa): una passkey cuyo contador no avanza se rechaza, se audita y se suspende (B3)`

## Tarea 2: instalación conjunta con hefesto-laravel-acceso 0.3.0

**Pasos:** de `.superpowers/minimax/mfa-dueno-polimorfico/plan.md:553-566` y `:575-576`, **solo** la migración
`database/migrations/agregar_columnas_del_codigo_por_correo.php.stub` (con `hasColumn` y `down()` que no borra), las
llaves de caché, limitador y cerrojo con prefijo `hefesto-mfa:` combinadas con `DuenoDeCredencial::clave`
(`AjustesMfa::CERROJO` = `'hefesto-mfa:ajustes'`) y `composer.json` (`"conflict": {"hefesto/laravel-acceso": "<0.3 || >=0.4"}`
y `"composer/semver": "^3.4"` en `require-dev`). **Todo** el texto de README y CHANGELOG de ese rango (incluido
`:567-574`: pasos 3 y 8 del README, «un solo MFA por panel», compatibilidad `^0.3`) va en la Tarea 4. **con este cambio por el desfase 5 del diagnóstico:** la
migración nueva se publica en el grupo existente **`hefesto-mfa-migrations`** (no en `hefesto-mfa-new-migrations`,
que no existe), con destino `database_path('migrations/2026_12_02_000001_agregar_columnas_del_codigo_por_correo.php')`,
como **última entrada** del arreglo de `hefesto-mfa-migrations`, justo después de la de
`agregar_tipo_de_dueno_a_credenciales_mfa` (`src/HefestoMfaServiceProvider.php:394`), para instalaciones nuevas.
**Además**, como el propio proveedor explica (`:397-399`, `:415-417`: ese grupo recopia todo y duplica en sistemas
ya publicados) y como hacen `-respaldo`, `-dispositivos` y `-ajustes`, se registran cuatro etiquetas propias para
quien actualiza desde 0.2 (todas con el mismo destino que en el grupo general):
`hefesto-mfa-migracion-totp` (solo `agregar_totp_a_users.php.stub` → `2026_11_04_000001_agregar_totp_a_users.php`),
`hefesto-mfa-migracion-passkeys` (solo `crear_passkeys.php.stub` → `2026_11_04_000002_crear_passkeys.php`),
`hefesto-mfa-migracion-dueno` (solo `agregar_tipo_de_dueno_a_credenciales_mfa.php.stub` →
`2026_12_02_000002_…`) y `hefesto-mfa-migracion-codigo-por-correo` (solo
`agregar_columnas_del_codigo_por_correo.php.stub` → `2026_12_02_000001_…`). El README (Tarea 4) indica a quien
actualiza los cuatro `--tag` en ese orden y `php artisan migrate`. `tests/Feature/CoexistenciaConAccesoTest.php` no se edita.

En **esta misma tarea y commit** (no en la 3) se actualiza la lista esperada de
`tests/Feature/PurgaDeCodigosEnClaroTest.php` «se publica con la etiqueta hefesto-mfa-migrations…» (`:23-37`): se
agregan, sin quitar ninguna existente y en el orden en que las registra el proveedor (`toBe` compara orden), las
cuatro entradas `'agregar_totp_a_users.php.stub' => database_path('migrations/2026_11_04_000001_agregar_totp_a_users.php')`,
`'crear_passkeys.php.stub' => database_path('migrations/2026_11_04_000002_crear_passkeys.php')`,
`'agregar_tipo_de_dueno_a_credenciales_mfa.php.stub' => database_path('migrations/2026_12_02_000002_agregar_tipo_de_dueno_a_credenciales_mfa.php')`
y `'agregar_columnas_del_codigo_por_correo.php.stub' => database_path('migrations/2026_12_02_000001_agregar_columnas_del_codigo_por_correo.php')`
(adaptación autorizada: la aserción se completa con lo que la 0.3.0 publica de verdad; hoy ya falla por las dos
primeras, que entraron con `mfa-totp-passkeys`).

En esta tarea **no** se toca `README.md` ni `CHANGELOG.md`: todo el texto de documentación heredado de
`mfa-dueno-polimorfico/plan.md:567-572` va en la Tarea 4.

Adaptación autorizada y nombrada: `tests/Unit/ContadorDeIntentosTest.php:34` y `:42` prueban la llave literal
`'mfa-cerrojo:'.$clave`; pasan a `'hefesto-mfa:cerrojo:'.$clave`, sin tocar `toBeFalse()`/`toBeTrue()` ni los `$clave`
de prueba (`'mfa:cuenta'`, `'mfa-hora:actual'`, líneas 15, 31 y 55).

`composer.lock` está en `.gitignore:2` (no se versiona y el CI no lo ve): **no** se corre `composer update` ni
`composer install` (resolvería los VCS privados, cambiaría `vendor/` sin registro). La validación del manifiesto se
hace con `composer validate --strict --no-check-lock`. El lock no se toca ni se commitea.

**Tests de aceptación** (texto exacto, copiado del plan original, salvo el `use …\Facades\Cache` sin uso, que se
quita porque Pint `no_unused_imports` lo rechazaría):

**Test de aceptación** `tests/Feature/InstalacionConjuntaConAccesoTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/** Réplica de la migración de hefesto/laravel-acceso ^0.3 (no se agrega la dependencia): prueba el contrato supuesto, no la migración real. */
function icaMigracionDeAcceso(): Migration
{
    return new class extends Migration
    {
        public function up(): void
        {
            Schema::table('users', function (Blueprint $table): void {
                if (! Schema::hasColumn('users', 'two_factor_code')) {
                    $table->string('two_factor_code')->nullable();
                }
                if (! Schema::hasColumn('users', 'two_factor_expires_at')) {
                    $table->timestamp('two_factor_expires_at')->nullable();
                }
            });
        }

        public function down(): void {}
    };
}

function icaMigracionDeMfa(): Migration
{
    return require dirname(__DIR__, 2).'/database/migrations/agregar_columnas_del_codigo_por_correo.php.stub';
}

function icaUsersSinColumnas(): void
{
    Schema::table('users', function (Blueprint $table): void {
        foreach (['two_factor_code', 'two_factor_expires_at'] as $columna) {
            if (Schema::hasColumn('users', $columna)) {
                $table->dropColumn($columna);
            }
        }
    });
}

it('las dos migraciones corren en cualquier orden, dos veces, sin error', function (string $orden): void {
    icaUsersSinColumnas();
    $migraciones = $orden === 'mfa-primero'
        ? [icaMigracionDeMfa(), icaMigracionDeAcceso()]
        : [icaMigracionDeAcceso(), icaMigracionDeMfa()];

    foreach ([...$migraciones, ...$migraciones] as $migracion) {
        $migracion->up();
    }

    expect(Schema::hasColumn('users', 'two_factor_code'))->toBeTrue()
        ->and(Schema::hasColumn('users', 'two_factor_expires_at'))->toBeTrue();
})->with(['mfa-primero', 'acceso-primero']);

it('revertir la migración de mfa no borra las columnas que usa acceso', function (): void {
    icaUsersSinColumnas();
    icaMigracionDeAcceso()->up();
    icaMigracionDeMfa()->up();

    icaMigracionDeMfa()->down();

    expect(Schema::hasColumn('users', 'two_factor_code'))->toBeTrue()
        ->and(Schema::hasColumn('users', 'two_factor_expires_at'))->toBeTrue();
});

it('el paquete no registra nombres de acceso ni usa llaves de caché sin su prefijo', function (): void {
    $alias = array_keys(app('router')->getMiddleware());
    $rutas = array_filter(array_map(fn ($r) => $r->getName(), iterator_to_array(app('router')->getRoutes())));
    $nuestras = array_filter($rutas, fn (string $n) => str_contains($n, 'mfa'));

    expect(array_filter($alias, fn (string $a) => str_starts_with($a, 'hefesto-acceso')))->toBe([])
        ->and(array_filter($nuestras, fn (string $n) => ! str_starts_with($n, 'hefesto-mfa.')))->toBe([]);

    // Solo llaves con separador ('mfa:', 'mfa-hora:', 'mfa-canal-fallos:'…) y el cerrojo de ajustes. Los
    // eventos de Livewire ('mfa-fallido') y los ids del DOM ('mfa-foco') no son llaves y no caen.
    $fuente = shell_exec('grep -rnE "[\'\"]mfa(:|-[a-z-]*:)|[\'\"]mfa-ajustes[\'\"]" '.escapeshellarg(dirname(__DIR__, 2).'/src').' | grep -v hash_hmac');
    expect(trim((string) $fuente))->toBe('');
});
```

**Test de resolución del `conflict`** `tests/Unit/ConflictoConAccesoTest.php` (agrega `"composer/semver": "^3.4"` a
`require-dev`; hoy llega transitivo, 3.6.0 instalado):

```php
<?php

declare(strict_types=1);

use Composer\Semver\Semver;

it('el conflict con acceso rechaza 0.2.x y 0.4+ y deja instalar 0.3.x', function (string $version, bool $choca): void {
    $composer = json_decode((string) file_get_contents(dirname(__DIR__, 2).'/composer.json'), true, flags: JSON_THROW_ON_ERROR);
    $restriccion = $composer['conflict']['hefesto/laravel-acceso'] ?? null;

    expect($restriccion)->toBe('<0.3 || >=0.4')
        ->and(Semver::satisfies($version, $restriccion))->toBe($choca);
})->with([
    ['0.2.2', true],
    ['0.2.9', true],
    ['0.3.0', false],
    ['0.3.7', false],
    ['0.4.0', true],
    ['1.0.0', true],
]);
```

**Test de aceptación nuevo** `tests/Feature/PublicacionParaQuienActualizaTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\HefestoMfaServiceProvider;
use Illuminate\Support\ServiceProvider;

it('quien actualiza publica solo la migración que le falta, con su etiqueta propia', function (string $etiqueta, string $stub, string $destino): void {
    $rutas = ServiceProvider::pathsToPublish(HefestoMfaServiceProvider::class, $etiqueta);

    expect(array_map('basename', array_keys($rutas)))->toBe([$stub])
        ->and(array_values($rutas))->toBe([database_path('migrations/'.$destino)]);
})->with([
    ['hefesto-mfa-migracion-totp', 'agregar_totp_a_users.php.stub', '2026_11_04_000001_agregar_totp_a_users.php'],
    ['hefesto-mfa-migracion-passkeys', 'crear_passkeys.php.stub', '2026_11_04_000002_crear_passkeys.php'],
    ['hefesto-mfa-migracion-codigo-por-correo', 'agregar_columnas_del_codigo_por_correo.php.stub', '2026_12_02_000001_agregar_columnas_del_codigo_por_correo.php'],
    ['hefesto-mfa-migracion-dueno', 'agregar_tipo_de_dueno_a_credenciales_mfa.php.stub', '2026_12_02_000002_agregar_tipo_de_dueno_a_credenciales_mfa.php'],
]);
```

**Rojo:** `bash $S/verificar.sh mfa-dueno-polimorfico-r2 2 --rojo '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest tests/Feature/InstalacionConjuntaConAccesoTest.php tests/Unit/ConflictoConAccesoTest.php tests/Feature/PublicacionParaQuienActualizaTest.php'`
(solo los tres archivos nuevos, escritos antes de implementar). Aparte, «rojo heredado»:
`bash $S/verificar.sh mfa-dueno-polimorfico-r2 2 --rojo '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest tests/Feature/PurgaDeCodigosEnClaroTest.php --filter="se publica con la etiqueta"'`.

**Verificación:**
- `bash $S/verificar.sh mfa-dueno-polimorfico-r2 2 '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest tests/Feature/InstalacionConjuntaConAccesoTest.php tests/Unit/ConflictoConAccesoTest.php tests/Feature/PublicacionParaQuienActualizaTest.php tests/Feature/PurgaDeCodigosEnClaroTest.php tests/Feature/PublicacionTest.php'`
- `bash $S/verificar.sh mfa-dueno-polimorfico-r2 2 'composer validate --strict --no-check-lock'`
- regresión, PHPStan y Pint de las reglas.

**Llaves que hoy caen en el `grep` del tercer test** (medido en `HEAD` 44c1f5a con
`git grep -nE "['\"]mfa(:|-[a-z-]*:)|['\"]mfa-ajustes['\"]" -- src | grep -v hash_hmac`); son las únicas dos y
este es su cambio exacto:

| Archivo:línea | Hoy | Pasa a |
|---|---|---|
| `src/Support/AjustesMfa.php:39` | `CERROJO = 'mfa-ajustes'` | `CERROJO = 'hefesto-mfa:ajustes'` |
| `src/Support/Topes/ContadorConCerrojo.php:37` | `->lock('mfa-cerrojo:'.$clave, …)` | `->lock('hefesto-mfa:cerrojo:'.$clave, …)` |

Además, el docblock de `src/Support/AjustesMfa.php:323` («cerrojo global (`mfa-ajustes`)») pasa a «cerrojo global
(`hefesto-mfa:ajustes`)». Se comprueba con
`bash $S/verificar.sh mfa-dueno-polimorfico-r2 2 '! grep -n "mfa-ajustes" src/Support/AjustesMfa.php'`.

Tests con esas llaves fijas: si alguno de `tests/` usa `'mfa-ajustes'` o `'mfa-cerrojo:'` literal, se cambia a
la llave nueva sin tocar aserciones (misma autorización que `plan.md:40-45` del original para
`MfaFuerzaBrutaTest`, `MensajesDeTiempoTest` y los helpers de `tests/Pest.php`, que **sigue vigente** en r2; la
lista de «Excepciones… solo estas» se refiere solo a las reglas `:28` y `:51`). Si tras esto el `grep` da otra
línea, `bloqueo.md` con la línea y PARAR.

**Commit:** `git -C <ruta> add -- database/migrations/agregar_columnas_del_codigo_por_correo.php.stub tests/Feature/InstalacionConjuntaConAccesoTest.php tests/Unit/ConflictoConAccesoTest.php tests/Feature/PublicacionParaQuienActualizaTest.php`
y `git -C <ruta> -c core.fsmonitor=false commit --only -- database/migrations/agregar_columnas_del_codigo_por_correo.php.stub tests/Feature/InstalacionConjuntaConAccesoTest.php tests/Unit/ConflictoConAccesoTest.php tests/Feature/PublicacionParaQuienActualizaTest.php src/HefestoMfaServiceProvider.php src/Support/AjustesMfa.php src/Support/Topes/ContadorConCerrojo.php composer.json tests/Feature/PurgaDeCodigosEnClaroTest.php tests/Unit/ContadorDeIntentosTest.php`
**más** los archivos de `tests/` cambiados por la regla de llaves fijas (listarlos con `git -C <ruta> diff --name-only -- tests/` y agregarlos a la misma lista del `commit --only`),
mensaje `feat(mfa): convive con hefesto-laravel-acceso 0.3 y publica por etiqueta propia las migraciones de quien actualiza`

## Tarea 3: sin estado estático en el guion de passkeys

**Pasos:**
1. `src/Support/GuionDePasskeys.php`: quitar la propiedad estática `$js` y su `??=`; `enLinea()` lee el archivo en
   cada llamada (`file_get_contents(...) ?: ''`). Es estado de proceso que el test de Octane prohíbe; el archivo
   es pequeño. El docblock (`GuionDePasskeys.php:12-13`, «se lee una vez por proceso») pasa a «se lee en cada
   llamada: el paquete no guarda estado de proceso (Octane)». **No** se toca
   `tests/Feature/MfaOctaneSinEstadoResidualTest.php` ni se amplía su `$permitidos`: si después del cambio sigue
   rojo por otra propiedad, `bloqueo.md` con el archivo:línea que dio Pest y PARAR.
2. (La lista de `PurgaDeCodigosEnClaroTest` se actualiza en la Tarea 2.)

**Rojo:** `bash $S/verificar.sh mfa-dueno-polimorfico-r2 3 --rojo '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest tests/Feature/MfaOctaneSinEstadoResidualTest.php'`

**Verificación:**
- `bash $S/verificar.sh mfa-dueno-polimorfico-r2 3 '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest tests/Feature/MfaOctaneSinEstadoResidualTest.php tests/Feature/MfaPasskeyTest.php $(git grep -l GuionDePasskeys -- tests/ | grep -vxE "tests/Feature/(MfaOctaneSinEstadoResidualTest|MfaPasskeyTest).php")'`

**Commit:** `git -C <ruta> -c core.fsmonitor=false commit --only -- src/Support/GuionDePasskeys.php`, mensaje `fix(mfa): el guion de passkeys no guarda estado estático entre peticiones (Octane)`

## Tarea 4: documentación

Lo de `.superpowers/minimax/mfa-dueno-polimorfico/plan.md:699-709` (README: `TieneCredencialesMfa`, columnas que
necesita otro modelo, `ResuelveRelyingParty` por tenant sin mutar configuración ni confiar en `Host`,
`MFA_PASSKEY_CONTADOR_INVALIDO`, convivencia con acceso; CHANGELOG `[Sin publicar]`: B1, B2, B3 y las migraciones
`agregar_tipo_de_dueno_a_credenciales_mfa` y `agregar_columnas_del_codigo_por_correo`). Sin mencionar
`hefesto-mfa-new-migrations`. Además:
- README, sección «Actualizar una instalación de 0.3 en desarrollo que ya publicó `hefesto-mfa-migrations`»: los cuatro comandos
  `php artisan vendor:publish --tag=hefesto-mfa-migracion-totp`, `--tag=hefesto-mfa-migracion-passkeys`,
  `--tag=hefesto-mfa-migracion-dueno`, `--tag=hefesto-mfa-migracion-codigo-por-correo` (en ese orden) y
  `php artisan migrate`.
- **No** se agrega al README ninguna sección «Actualizar desde 0.2.0»: el camino de `CHANGELOG.md:48-50`
  (publicar `hefesto-mfa-migrations` completo) falla en `migrate` sobre una base de 0.2.0, porque
  `crear_codigos_mfa_recuperacion.php.stub:11` (publicado en ese grupo, `HefestoMfaServiceProvider.php:388`) hace
  `Schema::create` sin `hasTable` y `mfa_recovery_codes` ya existe desde la 0.2.0 (`crear_ajustes_mfa` no está en ese
  grupo: solo en `-migracion-ajustes`, `:418-420`). Ese camino queda **fuera de alcance** (ver abajo). El texto
  existente de `CHANGELOG.md:48-50` y `README.md:68`/`:258` (que habla de quien venía de `develop` sin etiqueta) no se
  toca en este plan.
- CHANGELOG `### Migración` de `[Sin publicar]` documenta solo el caso de una 0.3 en desarrollo ya publicada (las
  cuatro etiquetas) y agrega, literal: «Actualizar desde 0.2.0: pendiente; no publicar `hefesto-mfa-migrations`
  completo sobre una base de 0.2.0.»
- README, textos que hoy son falsos: (i) la columna «Qué hace» de las seis filas de `README.md:98-103` pasa de
  `mfa:{id}`, `mfa-hora:{id}`, `mfa-dia:{id}`, `mfa-recuperacion:{id}`, `mfa-reenvio:{id}`, `mfa-envio:{id}` a las llaves
  reales, con esta tabla exacta (fuentes: `src/Support/CodigoPendiente.php:60,65,71,76` y
  `src/Livewire/VerificarMfa.php:403,1174`):
  `mfa:{id}` → `hefesto-mfa:minuto:{dueño}`; `mfa-hora:{id}` → `hefesto-mfa:hora:{dueño}`;
  `mfa-dia:{id}` → `hefesto-mfa:dia:{dueño}`; `mfa-recuperacion:{id}` → `hefesto-mfa:recuperacion:{dueño}`;
  `mfa-reenvio:{id}` → `hefesto-mfa:reenvio:{dueño}`; `mfa-envio:{id}` → `hefesto-mfa:envio:{dueño}`.
  Si alguna de esas llaves ya no está en `src/` con ese texto, `bloqueo.md` y PARAR; (ii) el paso 3
  (`README.md:42-43`, «Las dos columnas deben existir…») pasa a «las agrega la migración
  `agregar_columnas_del_codigo_por_correo` si faltan»; (iii) la lista de etiquetas de `README.md:75-77` suma
  `hefesto-mfa-migracion-totp`, `-passkeys`, `-dueno` y `-codigo-por-correo`; (iv) el paso 8 (`README.md:66-78`)
  nombra también la columna `users.app_authentication_secret` (TOTP, `agregar_totp_a_users.php.stub:16`), la tabla
  `passkeys` (`crear_passkeys.php.stub:11`), la columna `authenticatable_type` (tipo de dueño,
  `agregar_tipo_de_dueno_a_credenciales_mfa.php.stub:50`) y `two_factor_code`/`two_factor_expires_at` (código por
  correo), además de lo que ya nombra.
- README, sección «Nombres con prefijo y convivencia con `hefesto-laravel-acceso`» (`README.md:225`), frase literal:
  «con los dos segundos factores activos se pisan los códigos: no es una integración soportada».
- README, sección de passkeys, frase literal (límite de seguridad de B3): «la suspensión por contador inválido rige
  en el segundo factor de `hefesto/laravel-mfa`; las rutas de login con passkey de `spatie/laravel-passkeys` no la
  consultan y no deben exponerse sin un filtro equivalente». (`FindPasskeyToAuthenticateAction::findPasskey` busca solo
  por `credential_id`, `vendor/spatie/laravel-passkeys/src/Actions/FindPasskeyToAuthenticateAction.php:70-75`.)
- README, convivencia con acceso, con estas frases literales: `acceso.mfa.activa=false`,
  `acceso.mfa.registrar_ruta=false`, «compatible con `hefesto/laravel-acceso` `^0.3`» y «revertir esta migración no
  borra `two_factor_code` ni `two_factor_expires_at`».

**Rojo:** `bash $S/verificar.sh mfa-dueno-polimorfico-r2 4 --rojo 'grep -q "MFA_PASSKEY_CONTADOR_INVALIDO" README.md && grep -q "ResuelveRelyingParty" README.md && grep -q "TieneCredencialesMfa" README.md && grep -q "agregar_columnas_del_codigo_por_correo" CHANGELOG.md && grep -q -- "--tag=hefesto-mfa-migracion-codigo-por-correo" README.md && grep -q -- "--tag=hefesto-mfa-migracion-dueno" README.md && grep -q "acceso.mfa.activa=false" README.md && grep -q "acceso.mfa.registrar_ruta=false" README.md && grep -q "hefesto/laravel-acceso\` \`^0.3" README.md && grep -q -- "--tag=hefesto-mfa-migracion-totp" README.md && grep -q -- "--tag=hefesto-mfa-migracion-passkeys" README.md && grep -q "no borra \`two_factor_code\`" README.md'`

**Verificación:**
- `bash $S/verificar.sh mfa-dueno-polimorfico-r2 4 'grep -q "MFA_PASSKEY_CONTADOR_INVALIDO" README.md && grep -q "ResuelveRelyingParty" README.md && grep -q "TieneCredencialesMfa" README.md && grep -q "agregar_tipo_de_dueno_a_credenciales_mfa" CHANGELOG.md && grep -q "agregar_columnas_del_codigo_por_correo" CHANGELOG.md && grep -q "agregar_columnas_del_codigo_por_correo" README.md && grep -q -- "--tag=hefesto-mfa-migracion-codigo-por-correo" README.md && grep -q -- "--tag=hefesto-mfa-migracion-dueno" README.md && ! grep -q "hefesto-mfa-new-migrations" README.md && grep -q "acceso.mfa.activa=false" README.md && grep -q "acceso.mfa.registrar_ruta=false" README.md && grep -q "hefesto/laravel-acceso\` \`^0.3" README.md && grep -q -- "--tag=hefesto-mfa-migracion-totp" README.md && grep -q -- "--tag=hefesto-mfa-migracion-passkeys" README.md && grep -q -- "--tag=hefesto-mfa-migracion-ajustes" README.md && grep -q "no borra \`two_factor_code\`" README.md'`
- `bash $S/verificar.sh mfa-dueno-polimorfico-r2 4 'grep -qF "Actualizar desde 0.2.0: pendiente; no publicar \`hefesto-mfa-migrations\` completo sobre una base de 0.2.0." CHANGELOG.md && ! grep -qi "^#.*actualizar desde 0\.2\.0" README.md'`
- `bash $S/verificar.sh mfa-dueno-polimorfico-r2 4 'if grep -qE "\(\`mfa(-[a-z]+)?:\{id\}\`\)|\`mfa(-[a-z]+)?:\{id\}\`" README.md; then exit 1; fi; grep -q "las agrega la migración \`agregar_columnas_del_codigo_por_correo\` si faltan" README.md'`
- `bash $S/verificar.sh mfa-dueno-polimorfico-r2 4 'grep -qF "las rutas de login con passkey de \`spatie/laravel-passkeys\` no la consultan y no deben exponerse sin un filtro equivalente" README.md && grep -q "hefesto-mfa:reenvio:{dueño}" README.md && grep -q "hefesto-mfa:minuto:{dueño}" README.md'`
- `bash $S/verificar.sh mfa-dueno-polimorfico-r2 4 'grep -qF "con los dos segundos factores activos se pisan los códigos: no es una integración soportada" README.md && sed -n "/^8\. \*\*Obligatorio antes de desplegar/,/^9\. /p" README.md | grep -q "passkeys" && sed -n "/^8\. \*\*Obligatorio antes de desplegar/,/^9\. /p" README.md | grep -q "app_authentication_secret" && sed -n "/^8\. \*\*Obligatorio antes de desplegar/,/^9\. /p" README.md | grep -q "authenticatable_type" && sed -n "/^8\. \*\*Obligatorio antes de desplegar/,/^9\. /p" README.md | grep -q "two_factor_expires_at"'`
- `bash $S/verificar.sh mfa-dueno-polimorfico-r2 4 '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest tests/Feature/DocumentacionTest.php'`

**Commit:** `git -C <ruta> -c core.fsmonitor=false commit --only -- README.md CHANGELOG.md`, mensaje `docs(mfa): dueño polimórfico, rpId por contrato, contador de firmas y convivencia con acceso`

## Tarea final

La registra el arquitecto, no el constructor:
- Local liviano: `bash $S/verificar.sh mfa-dueno-polimorfico-r2 final '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pint --test'`,
  `… final 'composer audit'`, `… final 'red-team-fuzzer .; test $? -ne 1'`,
  `… final 'universal-pattern-detector --with-semgrep .; test $? -ne 1'`.
- Remoto (suite Pest completa y PHPStan nivel 8 en el job `pruebas`): la PR #14 está `CONFLICTING` con `develop`
  y GitHub no dispara `pull_request` hasta integrar develop (plan aparte `mfa-integrar-develop`). Tras esa
  integración y el push, el arquitecto registra:
  `bash $S/verificar.sh mfa-dueno-polimorfico-r2 final 'gh pr checks 14 -R Hefesto-spa/hefesto-laravel-mfa --watch --interval 120 && test "$(gh pr view 14 -R Hefesto-spa/hefesto-laravel-mfa --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 14 -R Hefesto-spa/hefesto-laravel-mfa --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`

## Fuera de alcance

- Integrar `origin/develop` (plan `mfa-integrar-develop`).
- B4-B7 y backlog 0.3.1 (`siguientes.md`). `mfa_canales_confirmados` (otro slug).
- PR ready/merge, release, tag. Portar a muni. Subir `CARGA_MAX_*`.
- Camino de actualización desde 0.2.0: César decidió el 10-dic que las migraciones se vuelven idempotentes
  (`hasTable`/`hasColumn`) con un test que simula una instalación 0.2.0; va en el slug `mfa-upgrade-idempotente`,
  después de `mfa-integrar-develop`. La 0.3.0 no se etiqueta sin él.

PLAN_LISTO
