# Plan rl-l3-2: consentimientos y desvinculación del titular (reescritura limpia de hefesto/laravel-shared, carril L3, parte 2)

Objetivo: escribir desde cero el registro de **consentimientos** (otorgar, revocar, consultar) y la **desvinculación**
de un titular que se borra, del módulo de privacidad (Ley 21.719) de `hefesto/laravel-shared` 1.0.0. Lo que sigue es
el CONTRATO que usan los sistemas de Hefesto. No hay código previo que mirar ni copiar: no busques el paquete viejo, ni
otros repos, ni `vendor/hefesto`. Todo lo necesario está en este plan.

Prohibido escribir las palabras «muni», «municipal» o «Graneros» en código, comentarios, nombres o textos.

## Diagnóstico

Este plan se construye **después** de `rl-l3-1` (enums, `Finalidad`, `TextoInformativo`, `Textos`) y sobre el
esqueleto del carril L0, que aporta:
- `Hefesto\Shared\Privacidad\Contratos\RegistroDeEvidencia` con
  `registrar(string $evento, array $datos = [], ?Model $titular = null)`, enlazada por el provider a una
  implementación que inserta UNA fila en `privacidad_bitacora` (`sistema`, `evento`, `datos` JSON, `titular_type`,
  `titular_id` string, `user_id = auth()->id()`, `ocurrido_en = now()`), en la conexión por defecto.
- `Hefesto\Shared\Privacidad\Modelos\EntradaBitacora` (tabla `privacidad_bitacora`, `datos` casteado a array).
- `Hefesto\Shared\Privacidad\Contratos\TitularDeDatos`.
- `Hefesto\Shared\Privacidad\Bitacora` con `desvincular(Model $titular): void` **ya implementado** (L0, Tarea 5):
  en `privacidad_bitacora` pone `titular_id` y `user_id` en NULL en las filas del titular (conserva `titular_type`) y,
  si el titular es `Authenticatable`, `user_id` en NULL donde actuó como usuario; si existe
  `privacidad_consentimientos`, en las filas del titular pone `titular_id`, `user_id`, `ip_hash` y `vigente_clave` en
  NULL (y, si es usuario, `user_id` en NULL donde actuó); si afectó filas escribe una entrada
  `bitacora.desvinculada` con `datos = ['entradas' => n, 'consentimientos' => m]`, sin titular, con `user_id` del que
  está en sesión salvo que sea la propia persona (entonces NULL). Lo prueba contra una tabla mínima de prueba
  (`tests/Fixtures/migrations/2099_01_01_000000_crear_consentimientos_minimos_si_faltan.php`, que no hace nada si la
  tabla real ya existe). **Este plan no lo reimplementa ni lo modifica**: solo agrega su test contra la tabla real.
- La protección de `privacidad_bitacora` (L0) deja pasar el cambio a NULL de `titular_type`, `titular_id` y `user_id`.
- Fixtures de L0: `Hefesto\Shared\Tests\Fixtures\Usuario` (`extends Illuminate\Foundation\Auth\User`, tabla
  `usuarios_prueba`, columnas `name`, `email`) y `Hefesto\Shared\Tests\Fixtures\Persona` (`TitularDeDatos`, tabla
  `personas_prueba`, columnas `nombre`, `rut`, `fecha_nacimiento` con cast `date`). Se reutilizan.
- `tests/Pest.php` ya aplica `TestCase` + `RefreshDatabase` a todo `tests/`: los tests de este plan no declaran `uses(...)`.
- Reglas de L0: en `src/` y `database/` no se usan los helpers `config()`, `app()`, `auth()`, `now()`, `request()`;
  se usan facades (`Config`, `DB`, `Schema`), `Illuminate\Support\Carbon::now()` o contratos inyectados
  (`Illuminate\Contracts\Auth\Factory`). En `tests/` sí. `declare(strict_types=1);` en `src/`.
- El CI corre SQLite, MariaDB 11 y PostgreSQL 17. En PostgreSQL una transacción abortada no admite más consultas:
  todo test que espera un `QueryException` termina en la sentencia que falla.

Uso real en los consumidores (cada nombre es contrato):
- `calify-fit-api:app/Support/Calify/HealthConsent.php:32,56-69,108-120,132,145-154`:
  `app(Consentimientos::class)->otorgar($user, $finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $texto, 'ip' => $ipConSal])`
  dentro de `DB::transaction`, atrapando `Illuminate\Database\UniqueConstraintViolationException` (carrera);
  `->revocar($user, $finalidad)` (ignora el retorno); `Consentimiento::query()->where('titular_type', ...)->where('titular_id', ...)->where('finalidad_id', ...)->vigentes()`,
  `->where('texto_id', ...)`, `->with('texto')`, `->orderByDesc('id')->get()`. `$user` es `App\Models\User`
  (NO implementa `TitularDeDatos`): el parámetro titular es `Model`.
- `calify-fit-api:tests/Feature/Calify/HealthConsentServiceTest.php:75-161` y `tests/Feature/Calify/ConsentEndpointsTest.php:61-207`:
  la fila guarda `medio='firma_digital'`, `otorgado_por='titular'`, `ip_hash = hash('sha256', $ip)` exacto (sin sal
  propia) o `null` sin `ip`, `user_id = auth()->id()`, `texto_id`, `revocado_en` null; la IP en claro no aparece en la
  fila; la bitácora tiene `consentimiento.otorgado` **antes** que la entrada propia del consumidor y una aceptación deja
  exactamente esas 2 entradas; otorgar sobre v2 deja la fila de v1 con `revocado_en`; revocar dos veces deja una sola
  `consentimiento.revocado`; revocar sin consentimiento no deja rastro; revocar a A no toca a B; otorgar → revocar →
  otorgar crea 2 filas.
- `calify-fit-api:app/Data/Calify/ConsentRecordData.php:23-31`: `otorgado_en` (Carbon no nulo, `toIso8601String()` en la
  zona de la app), `revocado_en` (`?Carbon`), `$record->texto?->version`.
- `calify-fit-api:app/Http/Controllers/Api/V1/AccountController.php:35,136,171` y `tests/Feature/Calify/ConsentAccountRightsTest.php:64-110`:
  `app(Bitacora::class)->desvincular($user)` dentro de `DB::transaction` y antes de `$user->delete()`. Después no
  queda NINGUNA fila con `titular_id` o `user_id` de esa persona en `privacidad_consentimientos` ni en
  `privacidad_bitacora`; la fila de consentimiento conserva `texto_id` y `otorgado_en` y queda con `ip_hash` y
  `vigente_clave` en null; las filas de otra persona no cambian; queda exactamente una entrada
  `bitacora.desvinculada` con `titular_id` y `user_id` null; si no había nada que desvincular no se escribe nada.
- `calify-fit-api:app/Models/Persona.php:233-238` y `tests/Feature/PersonaTitularDeDatosTest.php:157-167`:
  `TitularDeDatos::fechaNacimientoTitular() === null` significa «edad no acreditada», **no** adulto.

## Decisiones

1. `otorgar` exige: finalidad `activa` y con `base_licitud = Consentimiento`; si no →
   `ConsentimientoNoAdmitido` (nueva, `extends \DomainException`). Exige `$opciones['texto']` instancia de
   `TextoInformativo` (el consentimiento se liga a la versión exacta mostrada); si falta → `\InvalidArgumentException`.
2. `otorgado_por`: opción `'otorgado_por'` con valores `'titular'` (por defecto) o `'representante'`; otro valor →
   `\InvalidArgumentException`.
3. Regla de niños, niñas y adolescentes, solo si el titular implementa `TitularDeDatos`: edad en años cumplidos a
   hoy; fecha `null` o futura = edad no acreditada. Si la edad no está acreditada o es menor de 18 y la finalidad no
   `admite_nna` → `ConsentimientoNoAdmitido`. Si la finalidad sí admite NNA y la edad no está acreditada o es menor de
   14, solo lo puede otorgar `'representante'`; si no → `ConsentimientoNoAdmitido`.
4. Si ya hay un consentimiento vigente del mismo (titular, finalidad): sobre el **mismo** texto, `otorgar` lo devuelve
   sin escribir nada; sobre **otro** texto, lo revoca (bitácora `consentimiento.revocado` con `motivo = 'reemplazado'`)
   y crea el nuevo.
5. `vigente_clave = hash('sha256', morph_class.'|'.clave.'|'.finalidad_id)` con índice único; se pone en `null` al
   revocar y al desvincular. La carrera de dos `otorgar` termina en `UniqueConstraintViolationException`, que el
   paquete **no** atrapa.
6. `revocar` devuelve `bool` (true si revocó algo).
7. Desvinculación: se usa tal cual la de L0 (conserva `titular_type`, que es el nombre de una clase y no identifica a
   nadie). La tabla real declara nullable `titular_type`, `titular_id`, `user_id`, `ip_hash` y `vigente_clave`, y su
   trigger deja pasar esos cambios a NULL.
8. Evidencia inmutable en la base (`privacidad_consentimientos`), con trigger en SQLite, MariaDB/MySQL y PostgreSQL:
   - no cambian `finalidad_id`, `texto_id`, `medio`, `otorgado_por`, `otorgado_en`;
   - `titular_type`, `titular_id`, `user_id`, `ip_hash` y `vigente_clave` solo pueden pasar a `NULL` (o quedar igual);
   - `revocado_en` solo puede pasar de `NULL` a una fecha (o quedar igual);
   - no se borra ninguna fila (`BEFORE DELETE`). Las FK a finalidades y textos son `restrictOnDelete`.
9. `Consentimiento::vigentes()` = `revocado_en IS NULL` **y** `vigente_clave IS NOT NULL`.

## Patrones de diseño (Refactoring Guru)

**No.** Un servicio de dominio con dos operaciones; ningún patrón aporta sobre eso.

## Tarea 1: tabla, modelo `Consentimiento` y fixtures de prueba

Archivos a crear:
- `database/migrations/2026_08_10_000003_create_privacidad_consentimientos_table.php`
- `src/Privacidad/Modelos/Consentimiento.php`
- `tests/Fixtures/Privacidad/Escenario.php`
- `tests/Privacidad/Consentimiento/ConsentimientoModeloTest.php`

Migración: `if (Schema::hasTable('privacidad_consentimientos')) { return; }` y

```php
Schema::create('privacidad_consentimientos', function (Blueprint $t) {
    $t->id();
    $t->string('titular_type')->nullable();
    $t->string('titular_id', 64)->nullable();
    $t->unsignedBigInteger('user_id')->nullable();
    $t->foreignId('finalidad_id')->constrained('privacidad_finalidades')->restrictOnDelete();
    $t->foreignId('texto_id')->constrained('privacidad_textos')->restrictOnDelete();
    $t->string('medio', 40);
    $t->string('otorgado_por', 20)->default('titular');
    $t->dateTime('otorgado_en');
    $t->dateTime('revocado_en')->nullable();
    $t->char('ip_hash', 64)->nullable();
    $t->char('vigente_clave', 64)->nullable()->unique();
    $t->timestamps();
    $t->index(['titular_type', 'titular_id', 'finalidad_id']);
    $t->index('user_id');
});
```

Triggers (según `DB::connection()->getDriverName()`):
- `'sqlite'`:
```sql
CREATE TRIGGER privacidad_consentimientos_inmutable BEFORE UPDATE ON privacidad_consentimientos
FOR EACH ROW WHEN
    NEW.finalidad_id IS NOT OLD.finalidad_id OR NEW.texto_id IS NOT OLD.texto_id
    OR NEW.medio IS NOT OLD.medio OR NEW.otorgado_por IS NOT OLD.otorgado_por
    OR NEW.otorgado_en IS NOT OLD.otorgado_en
    OR (NEW.titular_type IS NOT NULL AND NEW.titular_type IS NOT OLD.titular_type)
    OR (NEW.titular_id IS NOT NULL AND NEW.titular_id IS NOT OLD.titular_id)
    OR (NEW.user_id IS NOT NULL AND NEW.user_id IS NOT OLD.user_id)
    OR (NEW.ip_hash IS NOT NULL AND NEW.ip_hash IS NOT OLD.ip_hash)
    OR (NEW.vigente_clave IS NOT NULL AND NEW.vigente_clave IS NOT OLD.vigente_clave)
    OR (OLD.revocado_en IS NOT NULL AND NEW.revocado_en IS NOT OLD.revocado_en)
BEGIN SELECT RAISE(ABORT, 'privacidad_consentimientos es evidencia inmutable'); END;
```
  y `CREATE TRIGGER privacidad_consentimientos_sin_delete BEFORE DELETE ON privacidad_consentimientos BEGIN SELECT RAISE(ABORT, 'privacidad_consentimientos es evidencia inmutable'); END;`
- `'mysql'`, `'mariadb'`: la misma condición con `NOT (NEW.x <=> OLD.x)` en lugar de `IS NOT`:
```sql
CREATE TRIGGER privacidad_consentimientos_inmutable BEFORE UPDATE ON privacidad_consentimientos FOR EACH ROW
BEGIN
  IF NOT (NEW.finalidad_id <=> OLD.finalidad_id) OR NOT (NEW.texto_id <=> OLD.texto_id)
     OR NOT (NEW.medio <=> OLD.medio) OR NOT (NEW.otorgado_por <=> OLD.otorgado_por)
     OR NOT (NEW.otorgado_en <=> OLD.otorgado_en)
     OR (NEW.titular_type IS NOT NULL AND NOT (NEW.titular_type <=> OLD.titular_type))
     OR (NEW.titular_id IS NOT NULL AND NOT (NEW.titular_id <=> OLD.titular_id))
     OR (NEW.user_id IS NOT NULL AND NOT (NEW.user_id <=> OLD.user_id))
     OR (NEW.ip_hash IS NOT NULL AND NOT (NEW.ip_hash <=> OLD.ip_hash))
     OR (NEW.vigente_clave IS NOT NULL AND NOT (NEW.vigente_clave <=> OLD.vigente_clave))
     OR (OLD.revocado_en IS NOT NULL AND NOT (NEW.revocado_en <=> OLD.revocado_en))
  THEN SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'privacidad_consentimientos es evidencia inmutable';
  END IF;
END
```
  y `CREATE TRIGGER privacidad_consentimientos_sin_delete BEFORE DELETE ON privacidad_consentimientos FOR EACH ROW SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'privacidad_consentimientos es evidencia inmutable'`.
- `'pgsql'`: función plpgsql con la misma condición usando `IS DISTINCT FROM` en lugar de `IS NOT`:
```sql
CREATE OR REPLACE FUNCTION privacidad_consentimientos_inmutable() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF TG_OP = 'DELETE' THEN
    RAISE EXCEPTION 'privacidad_consentimientos es evidencia inmutable';
  END IF;
  IF NEW.finalidad_id IS DISTINCT FROM OLD.finalidad_id OR NEW.texto_id IS DISTINCT FROM OLD.texto_id
     OR NEW.medio IS DISTINCT FROM OLD.medio OR NEW.otorgado_por IS DISTINCT FROM OLD.otorgado_por
     OR NEW.otorgado_en IS DISTINCT FROM OLD.otorgado_en
     OR (NEW.titular_type IS NOT NULL AND NEW.titular_type IS DISTINCT FROM OLD.titular_type)
     OR (NEW.titular_id IS NOT NULL AND NEW.titular_id IS DISTINCT FROM OLD.titular_id)
     OR (NEW.user_id IS NOT NULL AND NEW.user_id IS DISTINCT FROM OLD.user_id)
     OR (NEW.ip_hash IS NOT NULL AND NEW.ip_hash IS DISTINCT FROM OLD.ip_hash)
     OR (NEW.vigente_clave IS NOT NULL AND NEW.vigente_clave IS DISTINCT FROM OLD.vigente_clave)
     OR (OLD.revocado_en IS NOT NULL AND NEW.revocado_en IS DISTINCT FROM OLD.revocado_en) THEN
    RAISE EXCEPTION 'privacidad_consentimientos es evidencia inmutable';
  END IF;
  RETURN NEW;
END;
$$;
```
  y `CREATE TRIGGER privacidad_consentimientos_inmutable BEFORE UPDATE OR DELETE ON privacidad_consentimientos FOR EACH ROW EXECUTE FUNCTION privacidad_consentimientos_inmutable();`
  (cada sentencia en su propio `DB::unprepared`).
- otro driver: nada. `down()`: borra triggers (y en pgsql la función) con `IF EXISTS`, y `dropIfExists`.

Modelo `Hefesto\Shared\Privacidad\Modelos\Consentimiento extends Model`:
- `$table = 'privacidad_consentimientos'`; `$fillable` con todas las columnas salvo `id` y timestamps.
- `casts()`: `medio` → `MedioDeConsentimiento::class`, `otorgado_en`/`revocado_en` → `'datetime'`,
  `finalidad_id`/`texto_id`/`user_id` → `'integer'`.
- `texto(): BelongsTo` → `TextoInformativo::class`, `'texto_id'`; `finalidad(): BelongsTo` → `Finalidad::class`, `'finalidad_id'`.
- `public function scopeVigentes(Builder $q): Builder` → `$q->whereNull('revocado_en')->whereNotNull('vigente_clave')`.
- `booted()`: `static::deleting(...)` lanza `\LogicException('Un consentimiento es evidencia: no se borra; se revoca.')`.

Fixture `Hefesto\Shared\Tests\Fixtures\Privacidad\Escenario` (clase final con métodos estáticos; usa los fixtures
`Usuario` y `Persona` de L0, cuyas tablas ya crean las migraciones de prueba de L0):
  - `finalidad(array $cambios = []): Finalidad` → `Finalidad::create(array_merge(['sistema' => config('privacidad.sistema'), 'codigo' => 'salud', 'nombre' => 'Salud', 'base_licitud' => BaseLicitud::Consentimiento, 'excepcion_dato_sensible' => ExcepcionDatoSensible::ConsentimientoExpreso, 'categorias_datos' => [CategoriaDato::Salud], 'es_accesoria' => true, 'admite_nna' => false], $cambios))`.
  - `texto(string $contenido = 'Texto uno'): TextoInformativo` → `app(Textos::class)->publicar('salud', $contenido)`.
  - `usuario(string $nombre = 'ana'): Usuario` → `Usuario::query()->create(['name' => $nombre, 'email' => $nombre.'@example.test'])`.
  - `persona(?string $nacimiento): Persona` → `Persona::query()->create(['nombre' => 'P', 'rut' => '11111111-1', 'fecha_nacimiento' => $nacimiento])`.

Test COMPLETO `tests/Privacidad/Consentimiento/ConsentimientoModeloTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\MedioDeConsentimiento;
use Hefesto\Shared\Privacidad\Modelos\Consentimiento;
use Hefesto\Shared\Tests\Fixtures\Privacidad\Escenario;
use Illuminate\Database\QueryException;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Support\Facades\DB;

beforeEach(function () {
    $this->finalidad = Escenario::finalidad();
    $this->texto = Escenario::texto();
});

function l3FilaDeConsentimiento(array $cambios = []): array
{
    return array_merge([
        'titular_type' => 'usuario',
        'titular_id' => '1',
        'user_id' => 1,
        'finalidad_id' => test()->finalidad->getKey(),
        'texto_id' => test()->texto->getKey(),
        'medio' => 'firma_digital',
        'otorgado_por' => 'titular',
        'otorgado_en' => now(),
        'revocado_en' => null,
        'ip_hash' => str_repeat('a', 64),
        'vigente_clave' => str_repeat('b', 64),
        'created_at' => now(),
        'updated_at' => now(),
    ], $cambios);
}

it('vigentes devuelve solo lo no revocado y con clave', function () {
    $vigente = Consentimiento::create(l3FilaDeConsentimiento());
    Consentimiento::create(l3FilaDeConsentimiento(['vigente_clave' => null, 'revocado_en' => now()]));

    expect(Consentimiento::query()->vigentes()->pluck('id')->all())->toBe([$vigente->getKey()]);
});

it('castea medio, fechas y la relación con el texto', function () {
    $c = Consentimiento::with('texto')->find(Consentimiento::create(l3FilaDeConsentimiento())->getKey());

    expect($c->medio)->toBe(MedioDeConsentimiento::FirmaDigital)
        ->and($c->otorgado_en)->toBeInstanceOf(Carbon\CarbonInterface::class)
        ->and($c->otorgado_en->getTimezone()->getName())->toBe(config('app.timezone'))
        ->and($c->revocado_en)->toBeNull()
        ->and($c->texto->version)->toBe(1);
});

it('impide dos consentimientos vigentes con la misma clave', function () {
    DB::table('privacidad_consentimientos')->insert(l3FilaDeConsentimiento());

    expect(fn () => DB::table('privacidad_consentimientos')->insert(l3FilaDeConsentimiento()))
        ->toThrow(UniqueConstraintViolationException::class);
});

it('deja revocar y soltar los datos personales', function () {
    $id = DB::table('privacidad_consentimientos')->insertGetId(l3FilaDeConsentimiento());
    $fila = fn () => DB::table('privacidad_consentimientos')->where('id', $id);

    $fila()->update(['revocado_en' => now(), 'vigente_clave' => null]);
    $fila()->update(['titular_type' => null, 'titular_id' => null, 'user_id' => null, 'ip_hash' => null]);

    expect($fila()->value('titular_id'))->toBeNull()->and($fila()->value('revocado_en'))->not->toBeNull();
});

// Cada caso termina en la sentencia que falla (en PostgreSQL la transacción queda abortada).
it('la base no deja reescribir la evidencia', function (string $columna, string $valor, bool $revocadaAntes) {
    $id = DB::table('privacidad_consentimientos')->insertGetId(l3FilaDeConsentimiento(
        $revocadaAntes ? ['revocado_en' => '2026-01-01 00:00:00', 'vigente_clave' => null] : []
    ));

    expect(fn () => DB::table('privacidad_consentimientos')->where('id', $id)->update([$columna => $valor]))
        ->toThrow(QueryException::class);
})->with([
    'medio' => ['medio', 'firma_papel', false],
    'otorgado_por' => ['otorgado_por', 'representante', false],
    'fecha de otorgamiento' => ['otorgado_en', '2020-01-01 00:00:00', false],
    'otro titular' => ['titular_id', '99', false],
    'otra ip' => ['ip_hash', str_repeat('c', 64), false],
    'cambiar la fecha de un retiro' => ['revocado_en', '2027-01-01 00:00:00', true],
]);

it('la base no deja apuntar a otro texto', function () {
    $otro = Escenario::texto('Texto dos');
    $id = DB::table('privacidad_consentimientos')->insertGetId(l3FilaDeConsentimiento());

    expect(fn () => DB::table('privacidad_consentimientos')->where('id', $id)->update(['texto_id' => $otro->getKey()]))
        ->toThrow(QueryException::class);
});

it('la base no deja borrar un consentimiento', function () {
    $id = DB::table('privacidad_consentimientos')->insertGetId(l3FilaDeConsentimiento());

    expect(fn () => DB::table('privacidad_consentimientos')->where('id', $id)->delete())
        ->toThrow(QueryException::class);
});

it('no se borra desde el modelo', function () {
    $c = Consentimiento::create(l3FilaDeConsentimiento());

    expect(fn () => $c->delete())->toThrow(LogicException::class);
});
```

Verificación:
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-2 1 --rojo 'vendor/bin/pest tests/Privacidad/Consentimiento/ConsentimientoModeloTest.php'` → distinto de 0.
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-2 1 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest tests/Privacidad/Consentimiento'` → 0.

Commit con `git commit --only -- <los 6 archivos>`, mensaje «Consentimientos como evidencia inmutable».

## Tarea 2: servicio `Consentimientos`

Archivos a crear:
- `src/Privacidad/ConsentimientoNoAdmitido.php` (`final class ConsentimientoNoAdmitido extends \DomainException {}`)
- `src/Privacidad/Consentimientos.php`
- `tests/Privacidad/Consentimiento/ConsentimientosTest.php`

`Hefesto\Shared\Privacidad\Consentimientos` (no final; resoluble por autowiring):
```php
public function __construct(
    private readonly RegistroDeEvidencia $evidencia,
    private readonly \Illuminate\Contracts\Auth\Factory $auth,
) {}

/** @param array{texto?: TextoInformativo, ip?: ?string, otorgado_por?: string} $opciones */
public function otorgar(Model $titular, Finalidad $finalidad, MedioDeConsentimiento $medio, array $opciones = []): Consentimiento;
public function revocar(Model $titular, Finalidad $finalidad): bool;
public function vigente(Model $titular, Finalidad $finalidad): ?Consentimiento;
```
- `vigente`: `Consentimiento::query()->where('titular_type', $titular->getMorphClass())->where('titular_id', (string) $titular->getKey())->where('finalidad_id', $finalidad->getKey())->vigentes()->first()`.
- `otorgar`, en este orden:
  1. Validaciones de «Decisiones» 1–3 (antes de abrir la transacción; ninguna escribe nada).
     Edad: `$hoy = new \DateTimeImmutable(Carbon::now()->toDateString());` (`Illuminate\Support\Carbon`) ` $nac = new \DateTimeImmutable($fecha->format('Y-m-d')); $edad = $nac > $hoy ? null : $nac->diff($hoy)->y;`
  2. `DB::transaction(function () { ... })`:
     a. `$actual = $this->vigente($titular, $finalidad)`.
     b. Si `$actual` y `(int) $actual->texto_id === (int) $texto->getKey()` → devolver `$actual`.
     c. Si `$actual` → `$actual->forceFill(['revocado_en' => Carbon::now(), 'vigente_clave' => null])->save();` y
        `$this->evidencia->registrar('consentimiento.revocado', ['finalidad' => $finalidad->codigo, 'consentimiento_id' => $actual->getKey(), 'motivo' => 'reemplazado'], $titular);`
     d. `Consentimiento::create([...])` con `titular_type`, `titular_id` (string), `user_id => $this->auth->guard()->id()`,
        `finalidad_id`, `texto_id`, `medio => $medio`, `otorgado_por`, `otorgado_en => Carbon::now()`, `revocado_en => null`,
        `ip_hash => isset($opciones['ip']) && $opciones['ip'] !== '' ? hash('sha256', $opciones['ip']) : null`,
        `vigente_clave` (Decisión 5).
     e. `$this->evidencia->registrar('consentimiento.otorgado', ['finalidad' => $finalidad->codigo, 'consentimiento_id' => $nuevo->getKey(), 'texto_id' => $texto->getKey(), 'version' => $texto->version, 'medio' => $medio->value, 'otorgado_por' => $otorgadoPor], $titular);`
     f. Devolver el nuevo. Ninguna excepción se atrapa ni se transforma.
- En `src/` ningún helper global (`now()`, `auth()`, `config()`, `app()`): `Carbon::now()`, `$this->auth`, facades.
- `revocar`: dentro de `DB::transaction`: sin vigente → `false` sin escribir nada; con vigente → `revocado_en = Carbon::now()`,
  `vigente_clave = null`, `registrar('consentimiento.revocado', ['finalidad' => codigo, 'consentimiento_id' => id], $titular)`, `true`.

Test COMPLETO `tests/Privacidad/Consentimiento/ConsentimientosTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\Consentimientos;
use Hefesto\Shared\Privacidad\ConsentimientoNoAdmitido;
use Hefesto\Shared\Privacidad\MedioDeConsentimiento;
use Hefesto\Shared\Privacidad\Modelos\Consentimiento;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Tests\Fixtures\Privacidad\Escenario;
use Illuminate\Support\Facades\DB;

beforeEach(function () {
    $this->finalidad = Escenario::finalidad();
    $this->texto = Escenario::texto();
    $this->ana = Escenario::usuario('ana');
    $this->servicio = app(Consentimientos::class);
});

function l3Eventos(): array
{
    return EntradaBitacora::query()->orderBy('id')->pluck('evento')->all();
}

it('otorga y deja la evidencia exacta', function () {
    $this->actingAs($this->ana);

    $c = $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, [
        'texto' => $this->texto,
        'ip' => 'sal|127.0.0.1',
    ]);

    $fila = (array) DB::table('privacidad_consentimientos')->where('id', $c->getKey())->first();
    expect($fila['medio'])->toBe('firma_digital')
        ->and($fila['otorgado_por'])->toBe('titular')
        ->and($fila['ip_hash'])->toBe(hash('sha256', 'sal|127.0.0.1'))
        ->and($fila['revocado_en'])->toBeNull()
        ->and((int) $fila['texto_id'])->toBe($this->texto->getKey())
        ->and((int) $fila['user_id'])->toBe($this->ana->getKey())
        ->and($fila['titular_type'])->toBe($this->ana->getMorphClass())
        ->and($fila['titular_id'])->toBe((string) $this->ana->getKey())
        ->and($fila['vigente_clave'])->not->toBeNull()
        ->and(json_encode($fila))->not->toContain('127.0.0.1')
        ->and(l3Eventos())->toBe(['consentimiento.otorgado']);
});

it('sin ip deja ip_hash nulo y sin sesión deja user_id nulo', function () {
    $c = $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto]);

    expect($c->refresh()->ip_hash)->toBeNull()->and($c->user_id)->toBeNull();
});

it('la entrada del paquete va antes que la del consumidor', function () {
    DB::transaction(function () {
        $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto]);
        app(Hefesto\Shared\Privacidad\Contratos\RegistroDeEvidencia::class)->registrar('consumidor.aceptado', [], $this->ana);
    });

    expect(l3Eventos())->toBe(['consentimiento.otorgado', 'consumidor.aceptado']);
});

it('revocar es idempotente y no deja rastro si no había consentimiento', function () {
    expect($this->servicio->revocar($this->ana, $this->finalidad))->toBeFalse()
        ->and(DB::table('privacidad_consentimientos')->count())->toBe(0)
        ->and(DB::table('privacidad_bitacora')->count())->toBe(0);

    $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto]);

    expect($this->servicio->revocar($this->ana, $this->finalidad))->toBeTrue()
        ->and($this->servicio->revocar($this->ana, $this->finalidad))->toBeFalse()
        ->and(array_count_values(l3Eventos())['consentimiento.revocado'])->toBe(1)
        ->and(DB::table('privacidad_consentimientos')->whereNotNull('revocado_en')->count())->toBe(1)
        ->and($this->servicio->vigente($this->ana, $this->finalidad))->toBeNull();
});

it('reemplaza el consentimiento sobre otro texto y conserva el anterior revocado', function () {
    $v1 = $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto]);
    $texto2 = Escenario::texto('Texto dos');
    $v2 = $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $texto2]);

    expect($v1->refresh()->revocado_en)->not->toBeNull()
        ->and($v2->refresh()->revocado_en)->toBeNull()
        ->and($this->servicio->vigente($this->ana, $this->finalidad)->getKey())->toBe($v2->getKey())
        ->and(l3Eventos())->toBe(['consentimiento.otorgado', 'consentimiento.revocado', 'consentimiento.otorgado'])
        ->and(EntradaBitacora::query()->where('evento', 'consentimiento.revocado')->sole()->datos['motivo'])->toBe('reemplazado');
});

it('otorgar dos veces sobre el mismo texto no duplica', function () {
    $a = $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto]);
    $b = $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto]);

    expect($b->getKey())->toBe($a->getKey())
        ->and(DB::table('privacidad_consentimientos')->count())->toBe(1)
        ->and(l3Eventos())->toBe(['consentimiento.otorgado']);
});

it('otorgar, revocar y otorgar deja dos filas y la última vigente', function () {
    $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto]);
    $this->servicio->revocar($this->ana, $this->finalidad);
    $ultima = $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto]);

    expect(Consentimiento::query()->orderByDesc('id')->pluck('id')->all())->toHaveCount(2)
        ->and($this->servicio->vigente($this->ana, $this->finalidad)->getKey())->toBe($ultima->getKey());
});

it('revocar a una persona no toca a otra', function () {
    $beto = Escenario::usuario('beto');
    $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto]);
    $this->servicio->otorgar($beto, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto]);

    $this->servicio->revocar($this->ana, $this->finalidad);

    expect($this->servicio->vigente($beto, $this->finalidad))->not->toBeNull();
});

it('rechaza finalidades que no se fundan en el consentimiento o inactivas', function (array $cambios) {
    $f = Escenario::finalidad(array_merge(['codigo' => 'otra'], $cambios));

    expect(fn () => $this->servicio->otorgar($this->ana, $f, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto]))
        ->toThrow(ConsentimientoNoAdmitido::class);
    expect(DB::table('privacidad_consentimientos')->count())->toBe(0);
})->with([
    'inactiva' => [['activa' => false]],
    'función legal' => [['base_licitud' => Hefesto\Shared\Privacidad\BaseLicitud::FuncionLegal, 'norma_habilitante' => 'Ley X', 'es_accesoria' => false, 'excepcion_dato_sensible' => Hefesto\Shared\Privacidad\ExcepcionDatoSensible::MandatoLegal]],
]);

it('exige el texto mostrado y un otorgante válido', function () {
    expect(fn () => $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital))
        ->toThrow(InvalidArgumentException::class)
        ->and(fn () => $this->servicio->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto, 'otorgado_por' => 'vecino']))
        ->toThrow(InvalidArgumentException::class);
});

it('aplica la regla de niños, niñas y adolescentes', function (?string $nacimiento, bool $admiteNna, string $otorgante, bool $procede) {
    $persona = Escenario::persona($nacimiento);
    $f = Escenario::finalidad(['codigo' => 'nna'.uniqid(), 'admite_nna' => $admiteNna]);
    $accion = fn () => $this->servicio->otorgar($persona, $f, MedioDeConsentimiento::FirmaPapel, ['texto' => $this->texto, 'otorgado_por' => $otorgante]);

    if ($procede) {
        expect($accion()->otorgado_por)->toBe($otorgante);
    } else {
        expect($accion)->toThrow(ConsentimientoNoAdmitido::class);
    }
})->with([
    // Los datasets se evalúan antes de que arranque Laravel: nada de now() aquí.
    'adulto' => [date('Y-m-d', strtotime('-30 years')), false, 'titular', true],
    'sin fecha no es adulto' => [null, false, 'titular', false],
    'menor sin admitir' => [date('Y-m-d', strtotime('-16 years')), false, 'titular', false],
    'adolescente admitido' => [date('Y-m-d', strtotime('-16 years')), true, 'titular', true],
    'niño por sí mismo' => [date('Y-m-d', strtotime('-10 years')), true, 'titular', false],
    'niño por representante' => [date('Y-m-d', strtotime('-10 years')), true, 'representante', true],
    'sin fecha por representante' => [null, true, 'representante', true],
    'fecha futura' => [date('Y-m-d', strtotime('+1 year')), true, 'titular', false],
]);
```

Verificación:
- Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-2 2 --rojo 'vendor/bin/pest tests/Privacidad/Consentimiento/ConsentimientosTest.php'` → distinto de 0.
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-2 2 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest tests/Privacidad/Consentimiento'` → 0.

Commit con `git commit --only -- <los 3 archivos>`, mensaje «Otorgar y revocar consentimientos con evidencia».

## Tarea 3: `Bitacora::desvincular` contra la tabla real de consentimientos

`Bitacora::desvincular` ya existe (L0). Esta tarea **no** toca `src/`: solo prueba que, con la tabla real de este
plan (y su trigger) en lugar de la tabla mínima de prueba de L0, la desvinculación cumple el contrato. Si este test
falla por el código de L0, detente y repórtalo en vez de cambiar `src/Privacidad/Bitacora.php`.

Archivo a crear: `tests/Privacidad/Consentimiento/DesvincularConConsentimientosTest.php`

Test COMPLETO:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\Bitacora;
use Hefesto\Shared\Privacidad\Consentimientos;
use Hefesto\Shared\Privacidad\Contratos\RegistroDeEvidencia;
use Hefesto\Shared\Privacidad\MedioDeConsentimiento;
use Hefesto\Shared\Tests\Fixtures\Privacidad\Escenario;
use Illuminate\Support\Facades\DB;

beforeEach(function () {
    $this->finalidad = Escenario::finalidad();
    $this->texto = Escenario::texto();
    $this->ana = Escenario::usuario('ana');
    $this->beto = Escenario::usuario('beto');
    $consentimientos = app(Consentimientos::class);

    $this->actingAs($this->ana);
    $consentimientos->otorgar($this->ana, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto, 'ip' => 'k|1']);
    app(RegistroDeEvidencia::class)->registrar('consumidor.aceptado', ['x' => 1], $this->ana);

    $this->actingAs($this->beto);
    $consentimientos->otorgar($this->beto, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto, 'ip' => 'k|2']);
});

function l3FilasDe(string $tabla, int $id): int
{
    return DB::table($tabla)
        ->where(fn ($q) => $q->where('titular_id', (string) $id)->orWhere('user_id', $id))
        ->count();
}

it('usa la tabla real y no la mínima de prueba', function () {
    expect(Illuminate\Support\Facades\Schema::hasColumns('privacidad_consentimientos', ['finalidad_id', 'medio', 'otorgado_por', 'revocado_en']))
        ->toBeTrue();
});

it('suelta a la persona de toda la evidencia y conserva el hecho', function () {
    $this->actingAs($this->ana);
    $antes = (array) DB::table('privacidad_consentimientos')->where('titular_id', (string) $this->ana->getKey())->first();

    DB::transaction(fn () => app(Bitacora::class)->desvincular($this->ana));

    $huerfana = (array) DB::table('privacidad_consentimientos')->where('id', $antes['id'])->first();
    expect(l3FilasDe('privacidad_consentimientos', $this->ana->getKey()))->toBe(0)
        ->and(l3FilasDe('privacidad_bitacora', $this->ana->getKey()))->toBe(0)
        ->and($huerfana['ip_hash'])->toBeNull()
        ->and($huerfana['vigente_clave'])->toBeNull()
        ->and($huerfana['texto_id'])->toEqual($antes['texto_id'])
        ->and($huerfana['otorgado_en'])->toEqual($antes['otorgado_en'])
        ->and($huerfana['medio'])->toBe('firma_digital')
        ->and(app(Consentimientos::class)->vigente($this->ana, $this->finalidad))->toBeNull();

    $entrada = DB::table('privacidad_bitacora')->where('evento', 'bitacora.desvinculada')->sole();
    expect($entrada->titular_id)->toBeNull()
        ->and($entrada->user_id)->toBeNull()
        ->and(json_decode($entrada->datos, true))->toBe(['entradas' => 2, 'consentimientos' => 1]);
});

it('no toca a otra persona y esa persona sigue operando', function () {
    $antes = (array) DB::table('privacidad_consentimientos')->where('titular_id', (string) $this->beto->getKey())->first();

    app(Bitacora::class)->desvincular($this->ana);

    $despues = (array) DB::table('privacidad_consentimientos')->where('id', $antes['id'])->first();
    expect($despues)->toEqual($antes)
        ->and(app(Consentimientos::class)->revocar($this->beto, $this->finalidad))->toBeTrue()
        ->and(app(Consentimientos::class)->otorgar($this->beto, $this->finalidad, MedioDeConsentimiento::FirmaDigital, ['texto' => $this->texto])->getKey())
        ->toBeInt();
});

it('no escribe nada si no había qué desvincular', function () {
    $carla = Escenario::usuario('carla');
    $antes = DB::table('privacidad_bitacora')->count();

    app(Bitacora::class)->desvincular($carla);

    expect(DB::table('privacidad_bitacora')->count())->toBe($antes)
        ->and(DB::table('privacidad_bitacora')->where('evento', 'bitacora.desvinculada')->count())->toBe(0);
});
```

Verificación:
- Rojo (antes de crear el archivo no hay test; el rojo se toma con el filtro): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-2 3 --rojo 'test -f tests/Privacidad/Consentimiento/DesvincularConConsentimientosTest.php'` → distinto de 0.
- Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-2 3 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && git diff --quiet HEAD -- src/Privacidad/Bitacora.php'` → 0, suite completa (incluido `tests/Feature/BitacoraTest.php` de L0, que ahora corre contra la tabla real) y `Bitacora.php` sin cambios.

Commit con `git commit --only -- tests/Privacidad/Consentimiento/DesvincularConConsentimientosTest.php`,
mensaje «Probar la desvinculación contra la tabla real de consentimientos».

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l3-2 final 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && ! git grep -n -i -E "(^|[^[:alpha:]])muni|graneros" -- src tests database && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
→ 0, sin hallazgos ALTO.

## Fuera de alcance

- Todo lo de `rl-l3-1` (no lo modifiques salvo que un test de este plan lo exija; si pasa, repórtalo).
- Bitácora (incluido `Bitacora::desvincular`), `RegistroDeEvidencia`, `TitularDeDatos`, `BuscaTitulares`, fixtures `Usuario`/`Persona`,
  provider, config y CI (carril L0): no se modifican.
- Solicitudes ARCOP, supresión, bloqueos y retención (carril L4).
- `composer.lock` y `.composer-home/` no se commitean.
- No leer ni buscar código fuera de este repo.

PLAN_LISTO
