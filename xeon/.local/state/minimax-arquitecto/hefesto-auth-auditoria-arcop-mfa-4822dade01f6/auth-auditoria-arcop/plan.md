# Plan `auth-auditoria-arcop` (mfa): exportar y olvidar factores, retención 12/24 de la bitácora y purga (mfa 0.3.1)

Spec: `docs/superpowers/specs/2026-12-01-auth-auditoria-arcop-design.md` (copia de la del worktree de acceso).
Origen: carril 15 de `~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md` (MFA-W10).
Worktree `~/ai-worktrees/hefesto-auth-auditoria-arcop-mfa`, rama `feature/auth-auditoria-arcop`. El plan gemelo de
acceso vive en `~/ai-worktrees/hefesto-auth-auditoria-arcop`. Son independientes: ninguno requiere el otro paquete.

## Prerrequisitos (NO sellar ni construir antes)

1. mfa 0.3.0 completa en `origin/develop` (los seis slugs de `mfa-todos-los-canales`, en especial `mfa-dueno-polimorfico`
   y `mfa-canales-debiles`).
2. Pausa de carga terminada (PR #407 de seguridad-graneros).
3. Si `mfa-aal-reautenticacion` ya está en develop, rebasar encima (toca config y provider).
4. Revalidar contra develop: `Support\DuenoDeCredencial` (`tipo`, `id`, `clave`), `Concerns\TieneCredencialesMfa`,
   `Models\Passkey`, tablas `mfa_recovery_codes` (con `identificador`, `used_at`), `mfa_dispositivos_confiables`
   (`expira_en`), `mfa_canales_confirmados` (`canal`, `base_licitud`, `version_consentimiento`, `huella_destino`),
   columna `app_authentication_secret`, `Support\Auditoria` (`disponible`, `registrarDesdeConsola`, `PROPIEDADES`),
   config `auditoria.canal`, `Notifications\MetodoMfaCambiado`. Si las tablas usan dueño polimórfico
   (`authenticatable_type`/`authenticatable_id`), las consultas de abajo filtran por esas dos columnas.

## Valores (definitivos, decisión de César del 1-dic)

Bitácora completa 12 meses; agregada y seudonimizada hasta 24; después, borrada. La bitácora de mfa ya no guarda IP
(`Auditoria::PROPIEDADES` sin IP) y debe seguir así.

## Restricciones del constructor

- **Prohibido docker** y toda inspección de contenedores o procesos ajenos.
- **Prohibido leer el entorno o las credenciales** de otros procesos o contenedores; prohibido leer `.env`.
- **Prohibido editar `verificacion.txt` a mano.**
- **Motor de pruebas fijo:** Pest 4 sobre Testbench con SQLite en memoria (`./vendor/bin/pest`), con
  `spatie/laravel-activitylog` de `require-dev`.
- Todo lo pesado por `~/bin/carga-segura auth-auditoria-arcop-mfa -- …`; prohibido subir o exportar `CARGA_MAX_*`.
- Commits en español con `git -c core.fsmonitor=false commit --only -- <rutas>`, sin atribución a IA. Sin `stash`,
  sin push. No tocar este plan, la spec ni los tests de aceptación. No tocar `~/.claude/skills/**`.

## Diagnóstico

1. No hay exportación ni olvido (grep `export` en `src` y planes 0.3.0 sin resultados; spec 0.3.0 línea 83 lo difiere).
2. Los códigos de recuperación usados quedan para siempre (`used_at` sin purga); los dispositivos vencidos solo se
   recortan en `TrustedDevice::purgarLosVencidos` (privado, `TrustedDevice.php:198`) cuando la cuenta vuelve a entrar.
3. `activity_log` con `log_name = mfa` no tiene purga ni agregación.
4. El borrado lógico (`SoftDeletes`) de la cuenta no dispara la cascada: los factores quedan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son tres comandos de consola y una tabla de agregados sobre modelos
  y tablas que ya existen; no hay variantes ni acoplamiento que resolver.

## Tarea 1: exportar los datos de MFA de una cuenta

**Archivos:** `src/Support/DatosMfa.php` (`exportar(Authenticatable): array`), `src/Console/ExportarDatosMfa.php`
(`hefesto-mfa:exportar {modelo} {id}`), provider, `tests/Feature/ExportarDatosMfaTest.php`.

**Forma exacta del JSON:** `{"metodos": [{"tipo": "passkey|totp|email|telegram|whatsapp|recuperacion", "alta": ISO8601|null, "ultimo_uso": ISO8601|null, "etiqueta": string|null}], "dispositivos": [{"etiqueta": string, "ultimo_uso": ISO8601, "vence": ISO8601}], "canales_confirmados": [{"canal": string, "base_licitud": string, "version_consentimiento": string, "confirmado": ISO8601}], "codigos_de_recuperacion": {"vigentes": int, "usados": int}, "bitacora": [{"evento": string, "cuando": ISO8601, "propiedades": object}]}`.
**Lista negra** (nunca en la salida, ni como llave ni como valor): `credential_id`, `public_key`, `secret`,
`app_authentication_secret`, `code_hash`, `identificador`, `hash`, `huella_destino`, `chat_id`, `telefono`,
`two_factor_code`. `{modelo}` debe existir e implementar `Authenticatable`.

**Test (escrito primero):**
```php
<?php
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Artisan;

const LISTA_NEGRA = ['credential_id', 'public_key', 'secret', 'app_authentication_secret', 'code_hash', 'identificador', 'hash', 'huella_destino', 'chat_id', 'telefono', 'two_factor_code'];

function llaves(array $a): array {
    $out = [];
    array_walk_recursive($a, function ($v, $k) use (&$out) { $out[] = (string) $k; });
    foreach ($a as $k => $v) { $out[] = (string) $k; if (is_array($v)) { $out = array_merge($out, llaves($v)); } }
    return $out;
}

it('exporta sin ningún campo de la lista negra', function () {
    // El constructor usa los estados/fixtures de 0.3.0 para dar a la cuenta TOTP, passkey, códigos y un dispositivo.
    $u = Usuario::factory()->conTotp()->conPasskey()->conCodigosDeRecuperacion()->conDispositivoConfiable()->create();
    Artisan::call('hefesto-mfa:exportar', ['modelo' => Usuario::class, 'id' => $u->id]);
    $json = json_decode(Artisan::output(), true, flags: JSON_THROW_ON_ERROR);
    expect(array_intersect(llaves($json), LISTA_NEGRA))->toBe([])
        ->and(collect($json['metodos'])->pluck('tipo')->all())->toContain('totp', 'passkey')
        ->and($json['codigos_de_recuperacion']['vigentes'])->toBeGreaterThan(0);
});

it('no mezcla cuentas', function () {
    $a = Usuario::factory()->conTotp()->create();
    $b = Usuario::factory()->conPasskey()->create();
    Artisan::call('hefesto-mfa:exportar', ['modelo' => Usuario::class, 'id' => $a->id]);
    $json = json_decode(Artisan::output(), true);
    expect(collect($json['metodos'])->pluck('tipo')->all())->not->toContain('passkey');
});

it('rechaza un modelo que no es Authenticatable', function () {
    $this->artisan('hefesto-mfa:exportar', ['modelo' => \stdClass::class, 'id' => 1])->assertFailed();
});
```
Los estados de factory (`conTotp`, `conPasskey`, `conCodigosDeRecuperacion`, `conDispositivoConfiable`) los agrega el
constructor a la factory de fixtures si 0.3.0 no los trae, sin cambiar estos tests.
**Verificación:** `bash $S/verificar.sh auth-auditoria-arcop 1 '~/bin/carga-segura auth-auditoria-arcop-mfa -- ./vendor/bin/pest tests/Feature/ExportarDatosMfaTest.php'` → 3 passed.

## Tarea 2: olvidar los factores de una cuenta (olvidar = seudonimizar, decisión de César, 1-dic)

El seudónimo es el mismo que usa acceso: `hash_hmac('sha256', DuenoDeCredencial::clave($u), config('app.key'))`
(`clave` = `tipo|id`), nunca el id crudo. La cuenta no se borra: nombre, correo y teléfono los anonimiza acceso
(`acceso:olvidar`); este comando solo borra factores y seudonimiza la bitácora, y las facturas siguen enlazadas.

**Archivos:** `src/Support/DatosMfa.php` (`olvidar(Authenticatable): string`, devuelve el seudónimo),
`src/Console/OlvidarDatosMfa.php` (`hefesto-mfa:olvidar {modelo} {id} {--confirmar}`),
`tests/Fixtures/migrations/*_crear_facturas_de_prueba.php` (tabla `facturas` con `user_id` y `total`, solo tests),
`tests/Feature/OlvidarDatosMfaTest.php`.

**Reglas:** sin `--confirmar` → falla y no toca nada. Con él, en una transacción: notifica
`MetodoMfaCambiado(accion: 'quitado')` (encolada) **antes** de borrar, borra passkeys, códigos de recuperación,
dispositivos de confianza y canales confirmados de la cuenta (por `DuenoDeCredencial`), anula
`app_authentication_secret`, `two_factor_code`, `two_factor_expires_at` si existen, y en `activity_log` (solo
`log_name` de mfa) pone `causer_id`/`causer_type`/`subject_id`/`subject_type` a null y guarda
`properties->seudonimo = hash_hmac('sha256', DuenoDeCredencial::clave($u), config('app.key'))`. Registra
`mfa.datos_olvidados` con `Auditoria::registrarDesdeConsola` sin datos de la cuenta más allá del seudónimo.

**Test (escrito primero):**
```php
<?php
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;

it('sin confirmar no borra nada', function () {
    $u = Usuario::factory()->conTotp()->conCodigosDeRecuperacion()->create();
    $this->artisan('hefesto-mfa:olvidar', ['modelo' => Usuario::class, 'id' => $u->id])->assertFailed();
    expect(DB::table('mfa_recovery_codes')->count())->toBeGreaterThan(0);
});

it('con confirmar deja la cuenta sin factores y avisa antes', function () {
    Notification::fake();
    $u = Usuario::factory()->conTotp()->conPasskey()->conCodigosDeRecuperacion()->conDispositivoConfiable()->create();
    activity('mfa')->causedBy($u)->performedOn($u)->log('mfa.verificado');
    $this->artisan('hefesto-mfa:olvidar', ['modelo' => Usuario::class, 'id' => $u->id, '--confirmar' => true])->assertSuccessful();
    expect(DB::table('mfa_recovery_codes')->count())->toBe(0)
        ->and(DB::table('passkeys')->count())->toBe(0)
        ->and(DB::table('mfa_dispositivos_confiables')->count())->toBe(0)
        ->and($u->fresh()->app_authentication_secret)->toBeNull()
        ->and(DB::table('activity_log')->where('log_name', 'mfa')->where('causer_id', $u->id)->count())->toBe(0);
    Notification::assertSentTo($u, \Hefesto\Mfa\Notifications\MetodoMfaCambiado::class);
});

it('no toca la bitácora de otros log_name', function () {
    $u = Usuario::factory()->create();
    activity('ventas')->causedBy($u)->log('venta');
    $this->artisan('hefesto-mfa:olvidar', ['modelo' => Usuario::class, 'id' => $u->id, '--confirmar' => true])->assertSuccessful();
    expect(DB::table('activity_log')->where('log_name', 'ventas')->where('causer_id', $u->id)->count())->toBe(1);
});

it('la bitácora de la cuenta queda bajo el mismo seudónimo y sin correo ni nombre', function () {
    $u = Usuario::factory()->create(['name' => 'Rosa Fuentes Pérez', 'email' => 'rosa.fuentes@ejemplo.cl']);
    activity('mfa')->causedBy($u)->performedOn($u)->log('mfa.verificado');
    activity('mfa')->causedBy($u)->performedOn($u)->log('mfa.fallido');
    $esperado = hash_hmac('sha256', \Hefesto\Mfa\Support\DuenoDeCredencial::clave($u), config('app.key'));
    $this->artisan('hefesto-mfa:olvidar', ['modelo' => Usuario::class, 'id' => $u->id, '--confirmar' => true])->assertSuccessful();
    $filas = DB::table('activity_log')->where('log_name', 'mfa')->whereIn('description', ['mfa.verificado', 'mfa.fallido'])->get();
    expect($filas)->toHaveCount(2)
        ->and($filas->map(fn ($f) => json_decode($f->properties, true)['seudonimo'] ?? null)->unique()->values()->all())->toBe([$esperado])
        ->and(json_encode($filas))->not->toContain('rosa.fuentes@ejemplo.cl')->not->toContain('Rosa Fuentes')
        ->and($esperado)->not->toContain((string) $u->id);
});

it('las facturas siguen enlazadas a la cuenta', function () {
    $u = Usuario::factory()->conTotp()->create();
    DB::table('facturas')->insert(['user_id' => $u->id, 'total' => 11900]);
    $this->artisan('hefesto-mfa:olvidar', ['modelo' => Usuario::class, 'id' => $u->id, '--confirmar' => true])->assertSuccessful();
    expect(DB::table('facturas')->where('user_id', $u->id)->count())->toBe(1)->and(Usuario::find($u->id))->not->toBeNull();
});
```
**Verificación:** `bash $S/verificar.sh auth-auditoria-arcop 2 '~/bin/carga-segura auth-auditoria-arcop-mfa -- ./vendor/bin/pest tests/Feature/OlvidarDatosMfaTest.php'` → 5 passed.

## Tarea 3: retención 12/24 de la bitácora y purga de códigos y dispositivos

**Archivos:** migración `crear_mfa_bitacora_agregada` (`id`, `mes` char(7), `evento` string(64), `cuenta_seudonimo`
char(64) nullable, `cantidad` unsignedInteger; único `(mes, evento, cuenta_seudonimo)`),
`src/Console/DepurarMfa.php` (`hefesto-mfa:depurar {--simular}`), provider (registra y, si `retencion.programar`,
programa a diario a las 03:40 con `onOneServer()->withoutOverlapping()`), config `retencion => ['meses_completo' => 12,
'meses_agregado' => 24, 'dias_codigos_usados' => 30, 'programar' => true]`, `tests/Feature/DepurarMfaTest.php`.

**Reglas:** (a) `activity_log` con `log_name = config('hefesto-mfa.auditoria.canal') ?? 'mfa'` y `created_at` de hace
más de 12 meses → agregado por mes, `description` como evento y seudónimo `hash_hmac('sha256', causer_type.'|'.causer_id, config('app.key'))` (o el `properties->seudonimo` si la fila ya fue seudonimizada), luego borrado,
en lotes de 1000; (b) agregados de más de 24 meses → borrados; (c) códigos de recuperación con `used_at` de hace más de
30 días → borrados; (d) dispositivos de confianza con `expira_en < now()` → borrados. Si 0.3.0 publica modelos Eloquent
para (c) y (d), se hacen `MassPrunable` y el comando llama a `model:prune` sobre ellos; si no, consulta directa. Nunca
toca filas de otro `log_name`. `--simular` no cambia nada.

**Test (escrito primero):**
```php
<?php
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\DB;

it('agrega y borra la bitácora de más de 12 meses sin tocar otros log_name', function () {
    $this->freezeTime();
    $u = Usuario::factory()->create();
    foreach (['mfa', 'mfa', 'ventas'] as $log) {
        activity($log)->causedBy($u)->log('mfa.verificado');
    }
    DB::table('activity_log')->update(['created_at' => now()->subMonths(13)]);
    activity('mfa')->causedBy($u)->log('mfa.verificado');
    $this->artisan('hefesto-mfa:depurar')->assertSuccessful();
    expect(DB::table('activity_log')->where('log_name', 'mfa')->count())->toBe(1)
        ->and(DB::table('activity_log')->where('log_name', 'ventas')->count())->toBe(1)
        ->and(DB::table('mfa_bitacora_agregada')->sum('cantidad'))->toBe(2);
});

it('borra agregados de más de 24 meses', function () {
    $this->freezeTime();
    DB::table('mfa_bitacora_agregada')->insert(['mes' => now()->subMonths(25)->format('Y-m'), 'evento' => 'mfa.verificado', 'cuenta_seudonimo' => str_repeat('a', 64), 'cantidad' => 4]);
    $this->artisan('hefesto-mfa:depurar')->assertSuccessful();
    expect(DB::table('mfa_bitacora_agregada')->count())->toBe(0);
});

it('purga códigos usados hace más de 30 días y dispositivos vencidos', function () {
    $this->freezeTime();
    $u = Usuario::factory()->conCodigosDeRecuperacion()->conDispositivoConfiable()->create();
    DB::table('mfa_recovery_codes')->limit(1)->update(['used_at' => now()->subDays(31)]);
    DB::table('mfa_dispositivos_confiables')->update(['expira_en' => now()->subMinute()]);
    $vigentesAntes = DB::table('mfa_recovery_codes')->whereNull('used_at')->count();
    $this->artisan('hefesto-mfa:depurar')->assertSuccessful();
    expect(DB::table('mfa_recovery_codes')->whereNotNull('used_at')->count())->toBe(0)
        ->and(DB::table('mfa_recovery_codes')->whereNull('used_at')->count())->toBe($vigentesAntes)
        ->and(DB::table('mfa_dispositivos_confiables')->count())->toBe(0);
});

it('simular no cambia nada', function () {
    $u = Usuario::factory()->create();
    activity('mfa')->causedBy($u)->log('mfa.verificado');
    DB::table('activity_log')->update(['created_at' => now()->subMonths(13)]);
    $this->artisan('hefesto-mfa:depurar --simular')->assertSuccessful();
    expect(DB::table('activity_log')->count())->toBe(1);
});
```
**Verificación:** `bash $S/verificar.sh auth-auditoria-arcop 3 '~/bin/carga-segura auth-auditoria-arcop-mfa -- ./vendor/bin/pest tests/Feature/DepurarMfaTest.php'` → 4 passed.

## Tarea 4: documentación y cierre

**Archivos:** `README.md` (sección «Datos personales y retención»: comandos, qué exporta y qué no, retención 12/24
decidida por César, que la bitácora no guarda IP; «hoy rige la Ley 19.628; la 21.719 entra en vigencia el 15-oct-2027»),
`CHANGELOG.md` (0.3.1).
**Verificación final:**
- `bash $S/verificar.sh auth-auditoria-arcop final '~/bin/carga-segura auth-auditoria-arcop-mfa -- ./vendor/bin/pest'` → verde.
- `bash $S/verificar.sh auth-auditoria-arcop final '~/bin/carga-segura auth-auditoria-arcop-mfa -- ./vendor/bin/phpstan analyse --memory-limit=2G'` → sin errores.
- `bash $S/verificar.sh auth-auditoria-arcop final './vendor/bin/pint --test'` → ok.
- `bash $S/verificar.sh auth-auditoria-arcop final 'red-team-fuzzer .'` y `'universal-pattern-detector --with-semgrep .'` → 0.
- `bash $S/verificar.sh auth-auditoria-arcop final '! grep -rniE "21\.719[^\n]*(ya rige|vigente)" README.md CHANGELOG.md src'` → sin coincidencias.

## Al sellar, construir y revisar (reglas de César, 1-dic noche: `~/Dev/reports/personal/dev-8c-reglas-vigentes.md`)

- **Zona sensible (auth y datos personales): la crítica previa al sellado la hace Copilot**, con
  `COPILOT_CUENTA=buguenocesar92` y `copilot-worker` sobre una copia de este plan y de los archivos que cita en un
  directorio temporal (comando exacto en el archivo de reglas). La crítica y su veredicto (`CRITICA: SIN_OBJECIONES` u
  `OBJECIONES`) se anotan aquí abajo; con objeciones se corrige y se vuelve a criticar. Opus de solo lectura solo si
  Copilot falla.
- **Construcción:** primero `bash $S/minimax-construye.sh auth-auditoria-arcop` (envuelto en el envoltorio de carga de la sesión
  que construya). Si falla, se reporta el mensaje exacto al coordinador y solo entonces sonnet o haiku headless. Nunca fable.
- **Revisión:** `ARQ_REPLAN_AUTO=0 ARQUITECTO_CADENA=codex,gemini,copilot,claude
  GEMINI_ARQUITECTO_MODELOS=gemini-4-neon-high,gemini-4-carbon-high COPILOT_CUENTA=buguenocesar92
  COPILOT_ARQUITECTO_MODEL=auto bash $S/claude-arquitecto.sh revisar auth-auditoria-arcop`.
- Un solo trabajo pesado a la vez; nada nuevo con carga de 1 min > 40; sin `nice`/`ionice`.
- PR a develop de a uno, sin tags, sin `--delete-branch`; las pantallas paran antes de main.

### Crítica de Copilot

(pendiente: se corre al sellar)

## Antes de `revisar` (arquitecto)

`grep -nE 'docker|inspect|_PASSWORD'` sobre el diff contra la base, los logs del constructor y `verificacion.txt`. Si
aparece algo, no se revisa: se reporta al coordinador.

## Fuera de alcance

La parte de acceso (plan gemelo), panel ARCOP, streaming a SIEM, recuperación asistida, step-up (carril
`mfa-aal-reautenticacion`).

PLAN_LISTO
