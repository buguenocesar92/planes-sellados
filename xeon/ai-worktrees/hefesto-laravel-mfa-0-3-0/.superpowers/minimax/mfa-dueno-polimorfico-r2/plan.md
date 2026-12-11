Ya tengo lo que necesito: el comando de regresión de la Tarea 2 (`verificacion.txt:888`) y las versiones instaladas hoy (`vendor/composer/installed.php:6`, `:1555` y `:2008`). Abajo va el plan completo reescrito.

# Plan `mfa-dueno-polimorfico-r2` (ronda 3): terminar el anexo del dueño polimórfico y registrar el `vendor/` actualizado

Este plan continúa `mfa-dueno-polimorfico` (sellado) en el worktree `/home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0`, rama `feature/mfa-0-3-0` (PR #14, `Hefesto-spa/hefesto-laravel-mfa`). Es zona sensible: MFA, passkeys y migraciones. Sigue rigiendo la spec del plan original.

**Estado al 10-dic:**
- Las Tareas 1 a 4 están **CUMPLIDAS** y aprobadas en `revision-2.md`. Sus commits son `df6cecc`, `edb5b8f`, `bb595f1` y `b056e88`, más `6754ec5`, que se aceptó.
- **No se rehacen y no se tocan.** Su texto se conserva abajo solo como referencia para la revisión.
- **Lo único que falta es la Tarea 5**: el ítem [REPETIDO] de `revision-2.md`.

## Cambios al plan

- **Se agrega la Tarea 5** (registrar el `vendor/` actualizado y repetir las regresiones). Reemplaza las dos instrucciones anteriores que MiniMax no cumplió:
  - la de la ronda 1: «`composer audit` en verde»;
  - la de la ronda 2: «escribir una nota y repetir las regresiones».
- La Tarea 5 da los pasos uno por uno, con comandos exactos y con un archivo de nota que se comprueba con `grep`.
- **No cambia ningún criterio de aceptación** de las Tareas 1 a 4.
- **Regla nueva, solo para la Tarea 5:**
  - El único comando de `composer` permitido es `composer show` (solo lectura).
  - Siguen prohibidos `composer update`, `composer install`, `composer require`, `composer remove` y `composer dump-autoload`.
  - También está prohibido editar o borrar `composer.lock` o cualquier cosa bajo `vendor/`.
- **El `vendor/` actual NO se revierte.** Revertirlo exigiría otro `composer install` sin registro y volvería a instalar versiones con avisos de seguridad conocidos (webauthn-lib `<5.3.18`, pki-framework `<1.6.4`). Lo que se pide es dejar constancia y volver a probar contra él.

## Diagnóstico

1. **Tareas 1 a 4 cumplidas** (`revision-2.md:7-38`).
   - Hay verdes registrados en `.superpowers/minimax/mfa-dueno-polimorfico-r2/verificacion.txt`:
     - Tarea 1: rojo en `:1-104`, verde de 8 tests en `:224-239` y regresión de 212 tests en `:242-505`.
     - Tarea 2: regresión de 110 tests en `:888-1037`.
     - Tarea 3: desde `:1038`.
   - **Tarea final, registrada por MiniMax** aunque el plan la reservaba al arquitecto:
     - El primer `composer audit` dio 23 avisos, entre ellos `laravel/framework <12.76.0|>=13.0.0,<13.46.0`, `nesbot/carbon <=3.15.1`, `spomky-labs/cbor-php >=3.4.0,<3.4.3` y `spomky-labs/pki-framework >=1.0.0,<1.6.4` (`verificacion.txt:1150-1269`).
     - Un segundo `composer audit` dio verde.
2. **[REPETIDO] El `vendor/` cambió sin registro.**
   - Hoy `vendor/composer/installed.php:6` tiene `'reference' => 'b056e88…'`: Composer corrió cuando HEAD era el commit de la Tarea 4.
   - Versiones instaladas: `:1555` `spomky-labs/pki-framework` `1.6.4` y `:2008` `web-auth/webauthn-lib` `5.3.18`.
   - Ninguna entrada de `verificacion.txt` registra el `composer update`/`install`.
   - Las regresiones de las Tareas 1 (`:242`) y 2 (`:888`) corrieron contra el `vendor/` anterior.
   - B3 se engancha en `CounterChecker` de webauthn-lib (`src/Metodos/Passkey/ConfigurarCeremonia.php`), y esa librería cambió de versión. Por eso las dos regresiones **hay que repetirlas**.
   - La regresión de la Tarea 2 excluía `MfaOctaneSinEstadoResidualTest` (`:888`, `grep -vxE "…|tests/Feature/MfaOctaneSinEstadoResidualTest.php"`). Ese test ya está arreglado por la Tarea 3 (`bb595f1`), así que **ahora se incluye**.
3. **Por qué falló dos veces.** La instrucción decía «`composer audit` en verde» y después «escribir una nota», sin un formato ni un comando que lo comprobara. La Tarea 5 fija:
   - el nombre del archivo;
   - las líneas literales que debe tener;
   - un `grep` que las verifica;
   - una huella `sha256` que demuestra que `vendor/` no vuelve a cambiar.
4. **Carpeta del slug.** `.superpowers/` está en `.gitignore:7`. La nota y la huella viven ahí y **no se commitean**: la Tarea 5 no tiene commit.

## Patrones de diseño (Refactoring Guru)

**No.** La Tarea 5 solo registra evidencia y repite pruebas. No escribe código.

## Reglas para el constructor

- Rigen **todas** las «Reglas para el constructor» de `.superpowers/minimax/mfa-dueno-polimorfico/plan.md:13-58` y de `.superpowers/minimax/mfa-dueno-polimorfico/anexo-reglas-20261202.md`, con el slug `mfa-dueno-polimorfico-r2` en `verificar.sh` y en `~/bin/carga-segura mfa-dueno-polimorfico-r2 -- …`.
- **Excepciones a las reglas heredadas (solo estas)**, ya usadas en las Tareas 1 y 2:
  - `plan.md:28` y `plan.md:51` quedan sin efecto **únicamente** para `tests/Feature/PasskeyPosiblementeClonadaTest.php` (Tarea 1).
  - También para la lista esperada del test «se publica con la etiqueta hefesto-mfa-migrations…» de `PurgaDeCodigosEnClaroTest` (Tarea 2).
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Sin `cd`: usar `git -C <ruta>` y `env -C <ruta>`. Aquí `<ruta>` = `/home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0`.
- Toda evidencia se registra SOLO con `env -C <ruta> bash $S/verificar.sh mfa-dueno-polimorfico-r2 <N> [--rojo] '<cmd>'`.
- **Commits por tarea:**
  1. `git -C <ruta> add -- <rutas nuevas de la tarea>`.
  2. `git -C <ruta> -c core.fsmonitor=false commit --only -- <todas las rutas de la tarea>`, con el mensaje literal de la tarea.
  - Mensajes en español, sin atribución a IA, sin `--no-verify`, sin `*_OMITIR` y sin `SKIP_PREPUSH`.
  - Si el hook de pre-commit reformatea, repetir `git add` y el commit hasta que `git status --short` quede limpio.
  - Si un hook bloquea por otra razón: `bloqueo.md` y PARAR.
- **Prohibido:**
  - docker;
  - `git stash`, `git reset`, `git checkout --`, `git clean`;
  - editar `verificacion.txt` o planes;
  - `~/.local/state`, la skill, `phpstan.neon`, `.githooks`;
  - subir `CARGA_MAX_*`;
  - leer `.env` o entornos ajenos;
  - procesos ajenos, `pkill`, push, PR.
  - **Composer:** prohibido todo comando que escriba (`update`, `install`, `require`, `remove`, `dump-autoload`, `bump`) y tocar `composer.lock` o `vendor/`. Permitidos: `composer validate --strict --no-check-lock` (Tarea 2), `composer audit` (solo el arquitecto, en la tarea final) y `composer show` (Tarea 5).
- **Regresión por tarea:** además del comando de la tarea, un Pest por `carga-segura` con los tests de `tests/` que mencionen las clases tocadas (por `grep`), en exit 0.
  - Si un test existente falla por el cambio y arreglarlo exige cambiar aserciones que este plan no autoriza: `bloqueo.md` y PARAR.
  - Si un test es contradictorio: PARAR.
- **Rojos heredados que este plan arregla después** no bloquean en las tareas anteriores a su arreglo:
  - `MfaOctaneSinEstadoResidualTest` (lo arregla la Tarea 3);
  - el test de publicación de `PurgaDeCodigosEnClaroTest` (lo arregla la Tarea 2).
  - En la Tarea 5 **ninguno** se excluye.
- **PHPStan y Pint por tarea:**
  - PHPStan acotado a los archivos tocados de `src/`: `./vendor/bin/phpstan analyse <archivos> --memory-limit=1G`, nivel 8 por `phpstan.neon`.
  - `./vendor/bin/pint <archivos>`.

## Tarea 1: B3, contador de firmas que no avanza (corrige el test sellado). CUMPLIDA (`df6cecc`), no se rehace

**Especificación.** La de `.superpowers/minimax/mfa-dueno-polimorfico/plan.md:431-454`:
- política `webauthn.contador_invalido` = `env('MFA_PASSKEY_CONTADOR_INVALIDO', 'rechazar_y_suspender')`, que falla cerrado;
- auditoría `mfa.passkey_posiblemente_clonada` con `['metodo' => 'passkey', 'motivo' => 'contador_invalido']`;
- columna `suspendida_en`;
- notificación `MetodoMfaCambiado('passkey', 'suspendido')`;
- `Passkey::verificar` y `registrado()` ignoran las llaves suspendidas;
- `ConfigurarCeremonia` fija el checker;
- `ContadorDeFirmas` lanza solo `CounterException::create($actual, $guardado, 'Invalid counter.')`.

**Otros cambios de la tarea:**
- El docblock `src/Models/Passkey.php:15` pasa a `@property \Illuminate\Support\Carbon|null $suspendida_en`.
- Rojos de mutación (a) y (b) registrados: `verificacion.txt:172-223`.

**Test de aceptación** `tests/Feature/PasskeyPosiblementeClonadaTest.php`. Está en el commit con las importaciones que reescribió Pint; el comportamiento es idéntico:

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

**Verificación (ya registrada):** `bash $S/verificar.sh mfa-dueno-polimorfico-r2 1 '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest tests/Feature/PasskeyPosiblementeClonadaTest.php'` da `8 passed`.

## Tarea 2: instalación conjunta con hefesto-laravel-acceso 0.3.0. CUMPLIDA (`edb5b8f`), no se rehace

**Qué se cambió:**
- **Migración** `database/migrations/agregar_columnas_del_codigo_por_correo.php.stub`: usa `hasColumn` y su `down()` no borra nada.
- **Grupo `hefesto-mfa-migrations`**: la migración nueva se publica como última entrada, con destino `2026_12_02_000001_agregar_columnas_del_codigo_por_correo.php`.
- **Etiquetas propias** para quien actualiza: `hefesto-mfa-migracion-totp`, `-passkeys`, `-dueno` y `-codigo-por-correo`.
- **Llaves:**
  - `AjustesMfa::CERROJO = 'hefesto-mfa:ajustes'`, con su docblock de `:323`;
  - en `ContadorConCerrojo`, `'hefesto-mfa:cerrojo:'.$clave`.
- **`composer.json`:**
  - `"conflict": {"hefesto/laravel-acceso": "<0.3 || >=0.4"}`;
  - `"composer/semver": "^3.4"` en `require-dev`.
- **Lista de `PurgaDeCodigosEnClaroTest`**: suma las cuatro entradas, en el orden del proveedor.
- **Tests con llaves fijas**: `ContadorDeIntentosTest` y `MfaAjustesPanelTest` cambian solo la llave.

**Tests de aceptación** (están en el commit; el de `InstalacionConjuntaConAccesoTest` tiene el barrido en PHP de `6754ec5`, aceptado en `revision-2.md:35-38`):
- `tests/Feature/InstalacionConjuntaConAccesoTest.php`
- `tests/Unit/ConflictoConAccesoTest.php`
- `tests/Feature/PublicacionParaQuienActualizaTest.php`

**Verificación (ya registrada):**
- `verificacion.txt:877` (24 passed);
- `:881-885` (`composer validate --strict --no-check-lock`, exit 0);
- `:888-1037` (regresión de 110 passed, contra el `vendor/` anterior: se repite en la Tarea 5).

## Tarea 3: sin estado estático en el guion de passkeys. CUMPLIDA (`bb595f1`), no se rehace

**Qué se cambió:** en `src/Support/GuionDePasskeys.php` ya no está la propiedad `private static ?string $js` ni su `??=`. El guion se lee en cada llamada.

**Verificación (ya registrada):** `bash $S/verificar.sh mfa-dueno-polimorfico-r2 3 '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest tests/Feature/MfaOctaneSinEstadoResidualTest.php …'` en verde.

## Tarea 4: documentación. CUMPLIDA (`b056e88`), no se rehace

**Qué se cambió:**
- **README:**
  - `TieneCredencialesMfa`, `ResuelveRelyingParty` y `MFA_PASSKEY_CONTADOR_INVALIDO`;
  - las cuatro etiquetas `--tag=hefesto-mfa-migracion-*`;
  - convivencia con acceso: `acceso.mfa.activa=false`, `acceso.mfa.registrar_ruta=false`, `^0.3` y «no borra `two_factor_code`»;
  - la frase de Spatie, la frase de los dos segundos factores y el paso 8 completo;
  - la tabla de llaves `hefesto-mfa:*:{dueño}`.
- **CHANGELOG:** la línea literal de 0.2.0.

**Verificación (ya registrada):** las seis verificaciones con `grep` y `DocumentacionTest` salen en 0 (`revision-2.md:31-33`).

## Tarea 5: dejar constancia del `vendor/` actualizado y volver a probar contra él

Esta tarea **no** escribe código, **no** tiene commit y **no** toca `vendor/` ni `composer.lock`. Todos los comandos se corren tal cual, en este orden, desde `<ruta>` con `env -C <ruta>`.

**Paso 1. Congelar la huella del `vendor/` actual** (antes de cualquier otra cosa):

```
env -C /home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0 bash -c 'sha256sum vendor/composer/installed.php vendor/composer/installed.json composer.lock > .superpowers/minimax/mfa-dueno-polimorfico-r2/vendor.sha256'
```

Comprobación: `wc -l < .superpowers/minimax/mfa-dueno-polimorfico-r2/vendor.sha256` imprime `3`.

**Paso 2. Registrar las versiones instaladas hoy** con un comando de solo lectura:

```
env -C /home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0 bash $S/verificar.sh mfa-dueno-polimorfico-r2 5 'composer show --no-interaction | grep -E "^(web-auth/webauthn-lib|spomky-labs/pki-framework|spomky-labs/cbor-php|spatie/laravel-passkeys|laravel/framework|nesbot/carbon) "'
```

Salida esperada: seis líneas y exit 0. Entre ellas estarán `web-auth/webauthn-lib` con `5.3.18` y `spomky-labs/pki-framework` con `1.6.4`.

**Paso 3. Registrar la marca de tiempo del cambio:**

```
env -C /home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0 bash $S/verificar.sh mfa-dueno-polimorfico-r2 5 'stat -c "%y %n" vendor/composer/installed.php composer.lock && grep -m1 -o "b056e88[0-9a-f]*" vendor/composer/installed.php'
```

Exit 0. La última línea empieza por `b056e88`.

**Paso 4. Escribir la nota** `.superpowers/minimax/mfa-dueno-polimorfico-r2/nota-vendor.md` con la herramienta de escritura (no con `verificar.sh`), con **exactamente** estas secciones y líneas literales. Rellenar solo lo que va entre `<>`:

```markdown
# Nota: vendor/ actualizado sin registro (ítem [REPETIDO] de revision-2.md)

Comando: <el comando de composer que se ejecutó, literal; si no lo sabes con certeza, escribe exactamente: no consta>
Quién: <constructor MiniMax de la ronda 1 del slug mfa-dueno-polimorfico-r2, o: no consta>
Cuándo: <la fecha y hora de vendor/composer/installed.php que imprimió el paso 3>
HEAD al ejecutarlo: b056e88 (root.reference de vendor/composer/installed.php)

## Versiones antes (rangos del primer composer audit de la tarea final, verificacion.txt; la versión exacta no quedó registrada)
- web-auth/webauthn-lib: >=5.3.14,<5.3.18
- spomky-labs/pki-framework: <1.6.4
- spomky-labs/cbor-php: >=3.4.0,<3.4.3
- laravel/framework: <12.76.0 o >=13.0.0,<13.46.0
- nesbot/carbon: <=3.15.1
- spatie/laravel-passkeys: no consta

## Versiones después (paso 2 de la Tarea 5)
- web-auth/webauthn-lib: <versión del paso 2>
- spomky-labs/pki-framework: <versión del paso 2>
- spomky-labs/cbor-php: <versión del paso 2>
- spatie/laravel-passkeys: <versión del paso 2>
- laravel/framework: <versión del paso 2>
- nesbot/carbon: <versión del paso 2>

## Consecuencia
Las regresiones de las Tareas 1 y 2 se repiten contra este vendor/ (Tarea 5, pasos 6 y 7).
vendor/ y composer.lock no se vuelven a tocar en este slug; huella en vendor.sha256.
El piso seguro (webauthn-lib ^5.3.18, pki-framework >=1.6.4) va en un slug aparte.
```

- No inventes el comando. Si no aparece en tu contexto, escribe `no consta`.
- Las versiones «después» se copian **tal cual** de la salida del paso 2.

**Paso 5. Comprobar la nota:**

```
env -C /home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0 bash $S/verificar.sh mfa-dueno-polimorfico-r2 5 'f=.superpowers/minimax/mfa-dueno-polimorfico-r2/nota-vendor.md; grep -q "^Comando: ." $f && grep -q "^Quién: ." $f && grep -q "^Cuándo: ." $f && grep -q "^HEAD al ejecutarlo: b056e88" $f && grep -q "^- web-auth/webauthn-lib: 5\.3\.18" $f && grep -q "^- spomky-labs/pki-framework: 1\.6\.4" $f && grep -q "^- spatie/laravel-passkeys: [0-9]" $f && ! grep -q "<" $f'
```

Exit 0. El último `! grep -q "<"` garantiza que no quedó ningún hueco `<…>` sin rellenar.

**Paso 6. Regresión de la Tarea 1 contra el `vendor/` actual.** Es el comando de `verificacion.txt:242`, literal:

```
env -C /home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0 bash $S/verificar.sh mfa-dueno-polimorfico-r2 5 '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest $(git grep -lE "Metodos\\\\Passkey|ConfigurarCeremonia|MetodoMfaCambiado|ContadorDeFirmas|PasskeyPosiblementeClonada|Models\\\\Passkey" -- tests/ | grep -v "^tests/Pest.php$")'
```

Salida esperada: `Tests:` con al menos `212 passed`, ninguna línea `failed` y exit 0.

**Paso 7. Regresión de la Tarea 2 contra el `vendor/` actual, SIN excluir `MfaOctaneSinEstadoResidualTest`.** Es el comando de `verificacion.txt:888`, con la exclusión quitada y los archivos fijos unidos sin duplicados:

```
env -C /home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0 bash $S/verificar.sh mfa-dueno-polimorfico-r2 5 '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pest $( { git grep -lE "HefestoMfaServiceProvider|Support\\\\AjustesMfa|ContadorConCerrojo|mfa-ajustes|mfa-cerrojo" -- tests/; printf "%s\n" tests/Feature/InstalacionConjuntaConAccesoTest.php tests/Unit/ConflictoConAccesoTest.php tests/Feature/PublicacionParaQuienActualizaTest.php tests/Feature/MfaOctaneSinEstadoResidualTest.php; } | sort -u | grep -vxE "tests/(TestCase|Pest).php" )'
```

Salida esperada:
- `Tests:` con al menos `112 passed` (los 110 de antes más los 2 de `MfaOctaneSinEstadoResidualTest`), ninguna línea `failed` y exit 0;
- un bloque `PASS  Tests\Feature\MfaOctaneSinEstadoResidualTest` en la salida.

**Paso 8. Comprobar que `vendor/` y `composer.lock` no cambiaron durante la tarea:**

```
env -C /home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0 bash $S/verificar.sh mfa-dueno-polimorfico-r2 5 'sha256sum -c .superpowers/minimax/mfa-dueno-polimorfico-r2/vendor.sha256'
```

Salida esperada: tres líneas `…: OK` y exit 0.

**Paso 9. Comprobar que el árbol sigue limpio**, es decir, que la tarea no tocó nada versionado:

```
env -C /home/cesar/ai-worktrees/hefesto-laravel-mfa-0-3-0 bash $S/verificar.sh mfa-dueno-polimorfico-r2 5 'test -z "$(git status --short)" && test "$(git rev-parse --short HEAD)" = "6754ec5"'
```

Exit 0. Si HEAD no es `6754ec5` porque otra sesión movió la rama, **no** se corrige: `bloqueo.md` con `git log --oneline -3` y PARAR.

**Qué hacer si algo falla:**
- **El paso 6 o el 7 falla** (algún `failed`): NO tocar código, `vendor/` ni tests. Escribir `.superpowers/minimax/mfa-dueno-polimorfico-r2/bloqueo.md` con el nombre del test, el archivo:línea del fallo y la frase «falla contra el vendor/ actualizado», y PARAR.
- **El paso 8 falla:** `bloqueo.md` con la salida y PARAR.

**Criterios de aceptación** (comprobables en `verificacion.txt`):
1. Hay un bloque `tarea=5` con `composer show …` en exit 0, y en su salida aparecen `5.3.18` y `1.6.4`.
2. Existe `nota-vendor.md` y el bloque `tarea=5` del paso 5 sale en exit 0.
3. El bloque `tarea=5` del paso 6 sale en exit 0 con al menos 212 passed y 0 failed.
4. El bloque `tarea=5` del paso 7 sale en exit 0, incluye `MfaOctaneSinEstadoResidualTest` y tiene 0 failed.
5. El bloque `tarea=5` del paso 8 (`sha256sum -c`) sale en exit 0.
6. El bloque `tarea=5` del paso 9 sale en exit 0.
7. En `verificacion.txt` no aparece ningún `composer update`, `composer install` ni `composer require` posterior al inicio de la Tarea 5.

**Commit:** ninguno. La nota y la huella están en `.superpowers/`, que `.gitignore:7` ignora.

## Tarea final

La registra **el arquitecto**, no el constructor. La que dejó MiniMax se conserva como evidencia, pero el arquitecto la repite después de la Tarea 5.

**Local:**
- `bash $S/verificar.sh mfa-dueno-polimorfico-r2 final '~/bin/carga-segura mfa-dueno-polimorfico-r2 -- ./vendor/bin/pint --test'`
- `… final 'composer audit'`
- `… final 'red-team-fuzzer .; test $? -ne 1'`
- `… final 'universal-pattern-detector --with-semgrep .; test $? -ne 1'`
- `… final 'sha256sum -c .superpowers/minimax/mfa-dueno-polimorfico-r2/vendor.sha256'`

**Remoto:** después de `mfa-integrar-develop` y del push, el arquitecto registra:

```
bash $S/verificar.sh mfa-dueno-polimorfico-r2 final 'gh pr checks 14 -R Hefesto-spa/hefesto-laravel-mfa --watch --interval 120 && test "$(gh pr view 14 -R Hefesto-spa/hefesto-laravel-mfa --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 14 -R Hefesto-spa/hefesto-laravel-mfa --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

## Fuera de alcance

- Rehacer o modificar las Tareas 1 a 4, sus tests o sus commits. Tampoco reescribir la historia para la anotación «excluido…» de `edb5b8f` (`revision-2.md:64`).
- Revertir `vendor/` o `composer.lock` a las versiones anteriores, y cualquier `composer update`/`install`.
- **Subir el piso de seguridad** en `composer.json:29`: `web-auth/webauthn-lib` a `^5.3.18` y `spomky-labs/pki-framework` a `>=1.6.4`. Va en un slug aparte (`revision-2.md:61`).
- Integrar `origin/develop` (plan `mfa-integrar-develop`).
- B4 a B7 y el backlog 0.3.1 (`siguientes.md`). `mfa_canales_confirmados` (otro slug).
- PR ready, merge, release y tag. Portar a muni. Subir `CARGA_MAX_*`.
- El camino de actualización desde 0.2.0 con migraciones idempotentes: va en el slug `mfa-upgrade-idempotente`. La 0.3.0 no se etiqueta sin él.

PLAN_LISTO
