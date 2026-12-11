# (r2, autorizado por el coordinador dev-8a el 2-dic: auditoria-rut-bitacora quedó con una verificación interrumpida; mismo plan, reconstruido desde la base 9681df1 con evidencia nueva; el verificacion.txt viejo no se toca ni se copia. Las Tareas 1 y 2 se rehacen completas)
# Auditoría hefesto-laravel-shared: RUT canónico, RUT estricto, RUT desde SSO y bitácora (H1–H4)

- **Verificación ajustada 2-dic: sin Xeon (tests puntuales locales; evidencia final gh pr checks).**
  Las Tareas 1 y 2 conservan su comando literal (ya eran Pest puntual): la 1 ya está registrada en
  `verificacion.txt` y la 2 tiene un `### VERIFICAR inicio` abierto. Cambian la 3, la 4 y el final.
- Repo: `hefesto-laravel-shared` (paquete `hefesto/laravel-shared`, consumido por calify-fit-api, hefesto-cotizador,
  hefesto-laravel-arcop-panel, hefesto-laravel-mfa, hefesto-laravel-ui, hefesto-scaffold, portafolio-backend).
- Rama: `fix/auditoria-rut-bitacora`
- Base: `origin/develop` @ `9681df1b6bd88fa5b0b3b55b8608e1d55c32ee1c` (= `origin/main`; último tag `v0.2.0`).
- Worktree: `/home/cesar/ai-worktrees/hefesto-laravel-shared-auditoria-rut-bitacora`
- Slug: `auditoria-rut-bitacora`
- Informe: `~/Dev/reports/personal/auditoria-hefesto-hefesto-laravel-shared-20261201.md`
- Hallazgos que cubre: **H1, H2, H3, H4**. H5 (`ip_hash` sin sal) lo lleva otra sesión; H6–H9 (bajas) fuera.
- Versiones (leídas de `composer.json`): PHP `^8.4` (local 8.4.28), Illuminate `^11|^12|^13`, Pest `^4.0`,
  Larastan `^3.11` (nivel 8, `phpstan.neon`), Pint `^1.18`, Testbench `^9|^10|^11`.
- Salto de versión que corresponde: **0.2.0 → 0.3.0** (minor). Hay cambios incompatibles (H3 seguro; H1 y H2 cambian
  qué entradas validan y qué devuelve `normalize`/`clean`). En 0.x SemVer los admite en la minor, y es el mismo
  criterio que usó 0.2.0 con su cambio que rompía `BuscaTitulares`. El plan solo escribe el CHANGELOG bajo
  `[Sin publicar]`; el tag lo pone César (ver «Decisiones del dueño»).

## Diagnóstico

Verificado sobre la base `9681df1`, no copiado del informe (el informe tiene números de línea desfasados en H3 y un
ejemplo de H2 que no reproduce; se corrige abajo).

### H1 — confirmado. Ceros a la izquierda: varias formas «canónicas» del mismo RUT

- `src/RutHelper.php:15-18` `clean()` solo quita lo que no es `[0-9kK]`; los ceros iniciales se conservan.
- `src/RutHelper.php:21-30` `normalize()` los arrastra: `normalize('01234567-4')` devuelve `'01234567-4'`.
- `src/RutHelper.php:48-64` `validate()` los acepta: el 0 no suma en el módulo 11 (`calcularDv`, `:67-84`). Comprobado
  ejecutando la clase de la base: `validate('01234567-4') === true`, `validate('000000-0') === true`,
  `validate('0000001-9') === true` (cuerpo «1» rellenado hasta pasar el mínimo de largo).
- `src/RutHelper.php:44` `format()` sí los pierde por el `(int)`: `format` y `normalize` del mismo valor no coinciden.
- Consumidores dentro del paquete: `src/RutValido.php:18`, `src/Sso/SsoClaims.php:49-50`.
- **Forma canónica obligatoria:** la spec del núcleo,
  `/home/cesar/ai-worktrees/hefesto-piezas-comunes/docs/superpowers/specs/2026-12-01-nucleo-piezas-comunes-design.md`
  §6.1 punto 2 (línea 172), fija «el RUT canónico sin ceros a la izquierda», que es la entrada de `IndiceDeBusqueda`
  para el índice ciego (`cli.rut`); la tabla de la línea 186 la cita como el arreglo de H1. La forma de este paquete
  queda: sin puntos, con guion, DV en mayúscula, **sin ceros a la izquierda** (`1234567-4`, `12345670-K`).

### H2 — confirmado (con otro ejemplo). `RutValido` valida una cadena con basura si el RUT va dentro

- `src/RutValido.php:18` → `RutHelper::validate()` → `clean()` (`src/RutHelper.php:17`) descarta todo lo que no sea
  dígito o `k` **antes** de validar.
- El ejemplo del informe (`=HYPERLINK("http://x")12.345.678-5`) **no** reproduce: HYPERLINK lleva una `K`, `clean`
  deja `K123456785` y `ctype_digit` lo rechaza. El hallazgo sí se confirma con cargas sin `k` ni dígitos, ejecutadas
  sobre la base: `<script>alert()</script>12.345.678-5` → `true`; `=SUMA()+12.345.678-5` → `true`;
  `12.345.678-5 OR TRUE` → `true`; `RUT 12.345.678-5` → `true`; `12,345,678-5` → `true`.
- Lo valida igual `SsoClaims::rutDeClaims` (`src/Sso/SsoClaims.php:49`), así que el arreglo va en
  `RutHelper::validate()` (fuente única), no solo en la regla.

### H3 — confirmado. `SsoClaims::rutDeClaims` toma el RUT de `preferred_username`

- `src/Sso/SsoClaims.php:40-55` (el informe dice 205-220: desfasado). Recorre `['rut', 'RUT', 'run',
  'preferred_username']` y devuelve el primero que valide. Además, si `rut` viene pero no valida, **cae** al siguiente
  claim (un `rut` inválido + `preferred_username` con un RUT ajeno → devuelve el ajeno).
- `tests/SsoClaimsTest.php:17-21` fija hoy el comportamiento inseguro («cae a preferred_username…»): ese test se
  reemplaza en la Tarea 3 (autorizado por este plan).
- Uso en adoptantes: en `~/Dev/personal/*` no hay llamadas a `SsoClaims::` fuera del propio paquete (grep del 1-dic),
  así que el cambio no rompe código conocido; sí puede romper a un adoptante externo que dependa del fallback.

### H4 — confirmado. Bitácora: `titular_type` y `created_at` reescribibles bajo el trigger

- `src/Privacidad/InmutabilidadEnBaseDeDatos.php:86-89` `COLUMNAS['privacidad_bitacora'] = ['sistema', 'evento',
  'datos', 'ocurrido_en']`; `:118-120` `COLUMNAS_SOLO_HACIA_NULL = ['user_id', 'titular_id']`; `:151-154`
  `COLUMNAS_UNA_SOLA_VEZ = ['titular_ref']`. `titular_type` y `created_at` no están en ninguna lista; el docblock
  `:72-74` deja `titular_type` libre a propósito.
- Escritores legítimos revisados: `Bitacora::desvincular()` (`src/Privacidad/Bitacora.php:281-332`) **filtra** por
  `titular_type` y `created_at` pero **no los escribe** (solo `titular_id`, `titular_ref` y `user_id` → null);
  `registrarConstancia()` (`Bitacora.php:547-549`) solo pone `user_id` en null. `EntradaBitacora` rechaza `updating`.
  Ningún test actualiza `titular_type` ni `created_at` de la bitácora. Congelarlos no rompe ningún flujo del módulo.
- Motores soportados (`InmutabilidadEnBaseDeDatos::soporta()`, `:212-215`): sqlite, mysql/mariadb, pgsql. El SQL de
  condición por columna ya existe para los tres (`condiciones()`, `:303-333`), así que agregar columnas a las
  constantes no requiere SQL nuevo.
- Patrón de migración a seguir: `database/migrations/2026_08_16_000002_endurecer_inmutabilidad_de_la_autoria.php` y
  `2026_08_16_000003_congelar_la_vigencia_ya_cerrada_de_un_texto.php`: migración nueva cuyo `up()` y `down()` llaman a
  `InmutabilidadEnBaseDeDatos::proteger(DB::connection())` (borra y recrea; idempotente). El service provider carga
  las migraciones del paquete (`src/HefestoSharedServiceProvider.php:90`), así que el adoptante solo corre `migrate`.
- Tests por motor: `tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php` corre en el motor que elija `TestCase`
  (SQLite por omisión; MariaDB con `tools/pest-mariadb.sh`; PostgreSQL con `tools/pest-pgsql.sh`/CI). Las escrituras
  que se esperan rechazadas van envueltas en `intento()` (`tests/Pest.php`) por PostgreSQL. El DDL dentro de un test se
  salta en MariaDB (commit implícito), como hace el test «el down de la migración…» (`:274-292`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son cuatro arreglos de causa en funciones estáticas puras y en
  dos constantes del trigger: una regex de formato, un `ltrim`, un claim explícito y dos columnas más en listas que ya
  existen. No hay tres variantes concretas ni acoplamiento probado que justifique un patrón.

## Paso previo (una vez, antes de la Tarea 1)

El worktree no tiene `vendor/` (y `composer.lock` no se versiona). Instalar:

```
cd /home/cesar/ai-worktrees/hefesto-laravel-shared-auditoria-rut-bitacora
~/bin/carga-segura rb-composer -- composer install --no-progress --prefer-dist
```

Todas las dependencias son públicas (Packagist); no hace falta token.

## Tarea 1: RUT canónico sin ceros a la izquierda (H1)

**Archivos:** `src/RutHelper.php`, `tests/RutHelperTest.php` (solo se agregan tests al final; los tres existentes no
se tocan).

**Comportamiento exacto:**
- `clean()` quita además los ceros a la izquierda del resultado:
  ```php
  public static function clean(string $rut): string
  {
      $limpio = strtoupper(preg_replace('/[^0-9kK]/', '', $rut) ?? '');

      return ltrim($limpio, '0');
  }
  ```
  Con eso `normalize`, `format` y `validate` heredan la forma canónica sin cambiar más código. `validate()` conserva
  el chequeo de largo 7–9 **sobre el valor ya sin ceros**, así que un cuerpo cero (`000000-0` → `''`) o un cuerpo
  rellenado (`0000001-9` → `19`) deja de validar.
- Docblock de la clase y de `clean()`/`normalize()`: dejar escrito que la forma canónica es la de la spec del núcleo
  §6.1 punto 2 (sin puntos, con guion, K mayúscula, sin ceros a la izquierda) y que es la entrada del índice ciego.

**Test de aceptación (agregar al final de `tests/RutHelperTest.php`, mismo estilo que sus tests actuales):**

```php
it('normaliza un RUT con ceros a la izquierda a la forma canónica sin ceros (spec núcleo §6.1.2)', function () {
    expect(RutHelper::validate('01234567-4'))->toBeTrue()
        ->and(RutHelper::normalize('01234567-4'))->toBe('1234567-4')
        ->and(RutHelper::normalize('01.234.567-4'))->toBe('1234567-4')
        ->and(RutHelper::normalize('001234567-4'))->toBe('1234567-4')
        ->and(RutHelper::clean('012345674'))->toBe('12345674')
        ->and(RutHelper::normalize('12345670-k'))->toBe('12345670-K');
});

it('normalize y format describen el mismo RUT aunque venga con ceros', function () {
    foreach (['01234567-4', '1234567-4', '0012.345.678-5', '12345678-5'] as $rut) {
        expect(str_replace('.', '', RutHelper::format($rut)))->toBe(RutHelper::normalize($rut))
            ->and(RutHelper::normalize(RutHelper::normalize($rut)))->toBe(RutHelper::normalize($rut));
    }
});

it('rechaza un RUT de cuerpo cero o rellenado con ceros hasta el largo mínimo', function () {
    expect(RutHelper::validate('000000-0'))->toBeFalse()
        ->and(RutHelper::validate('0000001-9'))->toBeFalse()
        ->and(RutHelper::validate('0'))->toBeFalse();
});
```

(DV comprobados con `calcularDv` de la base: `1234567` → `4`, `12345670` → `K`, `12345678` → `5`, `1` → `9`.)

**Verificación:**
```
bash $S/verificar.sh auditoria-rut-bitacora-r2 1 --rojo '~/bin/carga-segura rb-pest -- ./vendor/bin/pest tests/RutHelperTest.php'
bash $S/verificar.sh auditoria-rut-bitacora-r2 1 '~/bin/carga-segura rb-pest -- ./vendor/bin/pest tests/RutHelperTest.php tests/SsoClaimsTest.php'
```
Rojo: los tres tests nuevos fallan. Verde: salida 0, los 6 tests de `RutHelperTest` y los de `SsoClaimsTest` pasan.

**Commit:** `git commit --only -- src/RutHelper.php tests/RutHelperTest.php -m "fix(rut): forma canónica sin ceros a la izquierda; el mismo RUT ya no tiene dos formas válidas"`

## Tarea 2: formato estricto antes de limpiar (H2)

**Archivos:** `src/RutHelper.php`, `src/RutValido.php` (solo docblock), `tests/RutValidoTest.php` (nuevo).

**Comportamiento exacto:** `RutHelper::validate()` comprueba primero el formato sobre `trim($rut)` y solo después
limpia y calcula el DV:

```php
/**
 * Forma admitida, después de trim(): cuerpo con puntos de miles bien puestos o sin
 * puntos, guion opcional y DV. Nada más: ni espacios internos, ni comas, ni texto.
 */
private const FORMATO = '/^(?:\d{1,3}(?:\.\d{3})+|\d+)-?[0-9kK]\z/';

public static function validate(string $rut): bool
{
    if (preg_match(self::FORMATO, trim($rut)) !== 1) {
        return false;
    }

    $clean = self::clean($rut);
    // … resto igual que hoy (largo 7–9, ctype_digit, DV)
}
```

- `\z` y no `$`: `$` acepta un salto de línea final.
- `clean()`/`normalize()`/`format()` siguen siendo tolerantes (transforman, no validan). En el docblock de
  `RutValido` y de `normalize()` dejar escrito: «persistir `RutHelper::normalize($valor)`, nunca el valor crudo del
  request». Corregir de paso en los docblocks las referencias a `App\Helpers\RutHelper`/`App\Rules\RutValido` por
  `Hefesto\Shared\RutHelper`/`Hefesto\Shared\RutValido`.

**Test de aceptación (archivo nuevo `tests/RutValidoTest.php`; modelo: `tests/RutHelperTest.php`):**

```php
<?php

use Hefesto\Shared\RutHelper;
use Hefesto\Shared\RutValido;

function rutValidoAcepta(mixed $valor): bool
{
    $fallo = false;
    (new RutValido)->validate('rut', $valor, function () use (&$fallo): void {
        $fallo = true;
    });

    return ! $fallo;
}

it('acepta los formatos habituales de un RUT válido', function (string $rut) {
    expect(rutValidoAcepta($rut))->toBeTrue()
        ->and(RutHelper::validate($rut))->toBeTrue();
})->with([
    '12.345.678-5',
    '12345678-5',
    '123456785',
    ' 12.345.678-5 ',
    '12.345.670-k',
    '12.345.670-K',
    '1.234.567-4',
    '01234567-4',
]);

it('rechaza una cadena con caracteres ajenos al formato aunque lleve un RUT válido dentro', function (string $carga) {
    expect(rutValidoAcepta($carga))->toBeFalse()
        ->and(RutHelper::validate($carga))->toBeFalse();
})->with([
    '<script>alert()</script>12.345.678-5',
    '=SUMA()+12.345.678-5',
    '12.345.678-5 OR TRUE',
    'RUT 12.345.678-5',
    '12,345,678-5',
    '12 345 678-5',
    "12.345.678-5\nx",
    '12.34.5678-5',
]);

it('rechaza lo que no es texto', function () {
    expect(rutValidoAcepta(123456785))->toBeFalse()
        ->and(rutValidoAcepta(null))->toBeFalse();
});

it('rechaza un RUT bien formado con dígito verificador incorrecto', function () {
    expect(rutValidoAcepta('12.345.678-9'))->toBeFalse();
});
```

**Verificación:**
```
bash $S/verificar.sh auditoria-rut-bitacora-r2 2 --rojo '~/bin/carga-segura rb-pest -- ./vendor/bin/pest tests/RutValidoTest.php'
bash $S/verificar.sh auditoria-rut-bitacora-r2 2 '~/bin/carga-segura rb-pest -- ./vendor/bin/pest tests/RutValidoTest.php tests/RutHelperTest.php tests/SsoClaimsTest.php'
```
Rojo: al menos los casos `<script>…`, `=SUMA()…`, `… OR TRUE`, `RUT …`, `12,345,678-5`, `12 345 678-5` y
`12.34.5678-5` fallan. Verde: salida 0.

**Commit:** `git commit --only -- src/RutHelper.php src/RutValido.php tests/RutValidoTest.php -m "fix(rut): validar el formato antes de limpiar; una cadena con texto alrededor del RUT ya no pasa la regla"`

## Tarea 3: el RUT del SSO sale de un solo claim dedicado, con fallo cerrado (H3)

**Archivos:** `src/Sso/SsoClaims.php`, `tests/SsoClaimsTest.php`.

**Contrato nuevo (exacto):**

```php
/**
 * RUT canónico (RutHelper::normalize) tomado de UN claim dedicado, o null.
 *
 * Solo se lee `$claim` (por omisión `rut`). No hay fallback a otros claims, y
 * menos a `preferred_username`: en Keycloak el username y los atributos de
 * perfil pueden ser editables por el propio usuario (autorregistro, «editar
 * username», user profile), y quien elige su RUT elige con qué cuenta entra.
 * El realm debe emitir el claim desde un atributo de solo administrador o desde
 * el IdP que lo acredita (ClaveÚnica); este helper no puede comprobarlo.
 *
 * Fallo cerrado: si el claim falta, no es texto o no valida como RUT, devuelve
 * null y el controlador no debe vincular ni crear la cuenta por RUT.
 *
 * @param  array<string, mixed>  $claims
 * @param  non-empty-string  $claim  nombre del claim que el realm marca como RUT acreditado
 */
public static function rutDeClaims(array $claims, string $claim = 'rut'): ?string
{
    $valor = $claims[$claim] ?? null;

    if (! is_string($valor) || ! RutHelper::validate($valor)) {
        return null;
    }

    return RutHelper::normalize($valor);
}
```

- Quien ya configuró el claim `rut` (el caso documentado y el que prueba el test existente) no cambia nada: misma
  llamada, mismo resultado.
- Quien usaba `RUT` o `run` pasa el nombre: `SsoClaims::rutDeClaims($claims, 'run')`.
- `preferred_username` solo se usa si el adoptante lo pide explícitamente con el segundo argumento, asumiendo el riesgo
  descrito en el docblock (equivale al `confiarEnUsername` que sugería el informe, sin un booleano extra).
- Actualizar también el docblock de la clase (`:7-15`) si menciona el username como fuente.

**Cambio en `tests/SsoClaimsTest.php` (autorizado por el plan):** reemplazar el test de las líneas 17-21
(«cae a preferred_username solo si es un RUT válido») por los siguientes; el resto del archivo no se toca.

```php
it('no toma el RUT de preferred_username', function () {
    expect(SsoClaims::rutDeClaims(['preferred_username' => '6.111.222-7']))->toBeNull()
        ->and(SsoClaims::rutDeClaims(['preferred_username' => 'jperez']))->toBeNull();
});

it('no cae a otro claim cuando el claim dedicado es inválido o falta', function () {
    expect(SsoClaims::rutDeClaims(['rut' => '6.111.222-0', 'preferred_username' => '6.111.222-7']))->toBeNull()
        ->and(SsoClaims::rutDeClaims(['RUT' => '6.111.222-7']))->toBeNull()
        ->and(SsoClaims::rutDeClaims(['run' => '6.111.222-7']))->toBeNull();
});

it('lee el claim que el sistema declara como RUT acreditado', function () {
    expect(SsoClaims::rutDeClaims(['run' => '6.111.222-7'], 'run'))->toBe('6111222-7')
        ->and(SsoClaims::rutDeClaims(['rut' => '6.111.222-7', 'run' => '9.999.999-9'], 'run'))->toBeNull();
});

it('el claim rut que no es texto no se acepta', function () {
    expect(SsoClaims::rutDeClaims(['rut' => 61112227]))->toBeNull()
        ->and(SsoClaims::rutDeClaims(['rut' => ['6.111.222-7']]))->toBeNull();
});

it('el RUT del claim sale en la forma canónica sin ceros a la izquierda', function () {
    expect(SsoClaims::rutDeClaims(['rut' => '06.111.222-7']))->toBe('6111222-7');
});
```

(`9.999.999-9`: DV de `9999999` es `3`, así que `-9` es inválido a propósito.)

**Verificación:**
```
bash $S/verificar.sh auditoria-rut-bitacora-r2 3 --rojo './vendor/bin/pest tests/SsoClaimsTest.php'
bash $S/verificar.sh auditoria-rut-bitacora-r2 3 './vendor/bin/pest tests/SsoClaimsTest.php tests/RutHelperTest.php tests/RutValidoTest.php'
```
Rojo: «no toma el RUT de preferred_username», «no cae a otro claim…» y «lee el claim que el sistema declara…» fallan.
Verde: salida 0.

**Commit:** `git commit --only -- src/Sso/SsoClaims.php tests/SsoClaimsTest.php -m "fix(sso): el RUT sale solo del claim dedicado, sin caer a preferred_username; un username editable ya no elige la cuenta"`

## Tarea 4: congelar `titular_type` y `created_at` de la bitácora en el motor (H4)

**Archivos:** `src/Privacidad/InmutabilidadEnBaseDeDatos.php`,
`database/migrations/2026_12_01_000001_congelar_tipo_de_titular_y_fecha_de_la_bitacora.php` (nuevo),
`tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php` (solo se agregan tests al final; los existentes no se tocan).

**Comportamiento exacto:**
- `COLUMNAS['privacidad_bitacora']` pasa a `['sistema', 'evento', 'datos', 'ocurrido_en', 'created_at']`: la fecha
  decide de qué lado de la `$ventana` de `desvincular()` cae una fila y si recibe `titular_ref`; moverla altera la
  agrupación de la evidencia. Ningún flujo del módulo la escribe por UPDATE.
- `COLUMNAS_SOLO_HACIA_NULL['privacidad_bitacora']` pasa a `['user_id', 'titular_id', 'titular_type']`: igual que
  `titular_id`, solo puede soltarse (→ NULL), nunca reasignarse ni inventarse. Se elige «solo hacia null» y no
  congelarla para conservar la opción que el docblock actual quería dejar abierta (que un barrido futuro la limpie),
  sin dejar abierta la reasignación a otro morph.
- Reescribir el bullet del docblock `:72-74` («`titular_type` no se protege…») con lo anterior y agregar el porqué de
  `created_at`. `updated_at` sigue libre (ese bullet se conserva).
- No se escribe SQL nuevo: `condiciones()` ya genera la comparación segura con NULL para los tres motores.
- Migración nueva, copia del patrón de `2026_08_16_000003_congelar_la_vigencia_ya_cerrada_de_un_texto.php`:

```php
<?php

use Hefesto\Shared\Privacidad\InmutabilidadEnBaseDeDatos;
use Illuminate\Database\Migrations\Migration;
use Illuminate\Support\Facades\DB;

/**
 * Reinstala el guardia con `titular_type` (solo hacia null) y `created_at`
 * (congelada) en `privacidad_bitacora`.
 *
 * Con `titular_id` intacto, cambiar `titular_type` volvía a colgar la entrada de
 * otro sujeto (otro morph con el mismo id), que es justo lo que
 * COLUMNAS_SOLO_HACIA_NULL impide para `titular_id`. `created_at` decide de qué
 * lado de la ventana de `desvincular()` cae una fila y si recibe `titular_ref`.
 * Ningún flujo del módulo escribe ninguna de las dos por UPDATE.
 *
 * Migración aparte por lo mismo que 2026_08_16_000002: los adoptantes ya
 * corrieron las anteriores. proteger() borra y recrea, así que es idempotente en
 * sqlite, mysql/mariadb y pgsql, y no hace nada (avisa por log) en otro driver.
 */
return new class extends Migration
{
    public function up(): void
    {
        InmutabilidadEnBaseDeDatos::proteger(DB::connection());
    }

    /** Reinstala el mismo guardia; ver el `down()` de 2026_08_16_000002. */
    public function down(): void
    {
        InmutabilidadEnBaseDeDatos::proteger(DB::connection());
    }
};
```

**Test de aceptación (agregar al final de `tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php`; usa la función
`entradaConAutor()` y `intento()` que ya existen; corre en SQLite, MariaDB y PostgreSQL):**

```php
// --- H4: tipo de titular y fecha de creación ---

it('el motor rechaza mudar la entrada a otro tipo de titular', function () {
    entradaConAutor();

    expect(intento(fn () => DB::table('privacidad_bitacora')->update(['titular_type' => 'usuario'])))
        ->toThrow(QueryException::class)
        ->and(EntradaBitacora::sole()->titular_type)->toBe('persona');
});

it('el motor rechaza inventarle un tipo de titular a una fila que no lo tenía', function () {
    DB::table('privacidad_bitacora')->insert([
        'sistema' => 'clientes',
        'evento' => 'prueba.evento',
        'datos' => '{"campo":"valor"}',
        'ocurrido_en' => now(),
        'titular_type' => null,
        'titular_id' => null,
        'created_at' => now(),
        'updated_at' => now(),
    ]);

    expect(intento(fn () => DB::table('privacidad_bitacora')->update(['titular_type' => 'persona'])))
        ->toThrow(QueryException::class)
        ->and(EntradaBitacora::sole()->titular_type)->toBeNull();
});

it('soltar el tipo de titular hacia null sigue permitido', function () {
    entradaConAutor();

    DB::table('privacidad_bitacora')->update(['titular_type' => null]);

    expect(EntradaBitacora::sole()->titular_type)->toBeNull();
});

it('el motor rechaza mover o vaciar la fecha de creación de una entrada', function (?string $valor) {
    entradaConAutor();
    $antes = EntradaBitacora::sole()->getAttributes()['created_at'];

    expect(intento(fn () => DB::table('privacidad_bitacora')->update(['created_at' => $valor])))
        ->toThrow(QueryException::class)
        ->and(EntradaBitacora::sole()->getAttributes()['created_at'])->toBe($antes);
})->with([
    'a otra fecha' => ['2000-01-01 00:00:00'],
    'a null' => [null],
]);

it('la migración de diciembre reinstala el guardia con tipo de titular y fecha congelados', function () {
    InmutabilidadEnBaseDeDatos::desproteger(DB::connection());

    $migracion = require dirname(__DIR__, 2)
        .'/database/migrations/2026_12_01_000001_congelar_tipo_de_titular_y_fecha_de_la_bitacora.php';
    $migracion->up();

    entradaConAutor();

    expect(intento(fn () => DB::table('privacidad_bitacora')->update(['titular_type' => 'usuario'])))
        ->toThrow(QueryException::class)
        ->and(intento(fn () => DB::table('privacidad_bitacora')->update(['created_at' => '2000-01-01 00:00:00'])))
        ->toThrow(QueryException::class);
})->skip(
    fn () => TestCase::hayMariaDb(),
    'El DDL dentro del test solo se prueba en SQLite y PostgreSQL: en MariaDB hace commit implícito y rompe la transacción de la suite.',
);
```

Regresión que debe seguir verde sin tocarla: «desvincular sigue pudiendo cortar el vínculo…», «el barrido de la
anonimización sigue pudiendo soltar autor y titular de una vez», «anular el user_id de una constancia sigue
permitido» (mismo archivo) y `tests/Privacidad/AnonimizacionDelGrafoTest.php`, `BitacoraDesvincularTest.php`.

**Verificación:**
```
bash $S/verificar.sh auditoria-rut-bitacora-r2 4 --rojo './vendor/bin/pest tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php'
bash $S/verificar.sh auditoria-rut-bitacora-r2 4 './vendor/bin/pest tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/BitacoraDesvincularTest.php'
```
Rojo: «mudar… otro tipo», «inventarle un tipo», los dos casos de «fecha de creación» y «la migración de diciembre»
fallan («soltar… hacia null» ya pasa: es guardia de regresión). Verde: salida 0 en SQLite.
MariaDB y PostgreSQL no se corren en local: el trigger de MySQL/MariaDB y el de PostgreSQL solo los ejecuta el CI, en
los jobs «Pest sobre MariaDB» (`ci.yml:44-48`, `:66-70`) y «Pest sobre PostgreSQL» (`ci.yml:105-109`, `:128-132`).
En MariaDB el caso del DDL se salta por diseño. No se anota nada a mano en `verificacion.txt`: esa evidencia es el
`gh pr checks` de la verificación final.

**Commit:** `git commit --only -- src/Privacidad/InmutabilidadEnBaseDeDatos.php database/migrations/2026_12_01_000001_congelar_tipo_de_titular_y_fecha_de_la_bitacora.php tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php -m "fix(privacidad): el trigger de la bitácora congela created_at y solo deja soltar titular_type; ya no se puede colgar una entrada de otro sujeto"`

## Tarea 5: nota de versión (0.3.0) en el CHANGELOG

**Archivo:** `CHANGELOG.md`. Bajo `## [Sin publicar]` (hoy vacío), agregar exactamente estas secciones (Keep a
Changelog, como 0.2.0). No crear la sección `[0.3.0]` ni tag: eso es del release.

```markdown
> Próxima versión: **0.3.0**. Trae cambios incompatibles (marcados **Rompe**); en 0.x van en la minor.

### Seguridad

- `RutHelper`: la forma canónica ya no admite ceros a la izquierda (`01234567-4` → `1234567-4`), la misma que usa
  el índice ciego del núcleo (spec núcleo §6.1 punto 2). Antes el mismo RUT tenía dos formas válidas y un índice
  único o una búsqueda por RUT normalizado no detectaba el duplicado. **Rompe:** `clean()` y `normalize()` devuelven
  otra cadena para entradas con ceros a la izquierda, y dejan de validar los RUT de cuerpo cero (`000000-0`) o
  rellenados con ceros hasta el largo mínimo (`0000001-9`). Si un sistema guardó RUT normalizados con ceros, debe
  re-normalizarlos (o buscar por ambas formas) antes de actualizar.
- `RutHelper::validate()` y `RutValido` comprueban el formato antes de limpiar: cuerpo con puntos de miles bien
  puestos o sin puntos, guion opcional y DV, con espacios solo alrededor. Antes una cadena con texto alrededor de un
  RUT válido (`<script>…</script>12.345.678-5`, `=SUMA()+12.345.678-5`) pasaba la regla y podía persistirse tal cual.
  **Rompe:** dejan de validar entradas con espacios internos, comas o texto (`12 345 678-5`, `RUT 12.345.678-5`).
  Persistir siempre `RutHelper::normalize($valor)`, nunca el valor crudo.
- `SsoClaims::rutDeClaims($claims, $claim = 'rut')` lee solo el claim dedicado y falla cerrado (null) si falta o no
  valida. Antes recorría `rut`, `RUT`, `run` y `preferred_username` y devolvía el primero válido, así que en un
  realm con username o atributo editable por el usuario cualquiera podía declararse el RUT de otro. **Rompe:** quien
  dependía de `RUT`, `run` o `preferred_username` debe pasar el nombre del claim como segundo argumento, y solo si
  el realm lo emite desde un atributo de solo administrador o del IdP que lo acredita. Quien usa `rut` no cambia nada.
- Bitácora de privacidad: el trigger de inmutabilidad congela `created_at` y deja `titular_type` solo hacia null.
  Antes un `UPDATE` podía volver a colgar una entrada de otro sujeto (otro tipo con el mismo id) o moverla de lado
  de la ventana de anonimización. Requiere `php artisan migrate` (migración
  `2026_12_01_000001_congelar_tipo_de_titular_y_fecha_de_la_bitacora`, para SQLite, MySQL/MariaDB y PostgreSQL).
  No cambia ningún flujo del módulo: ninguno escribe esas columnas por UPDATE.
```

**Verificación:**
```
bash $S/verificar.sh auditoria-rut-bitacora-r2 5 'grep -q "Próxima versión: \*\*0.3.0\*\*" CHANGELOG.md && grep -q "2026_12_01_000001_congelar_tipo_de_titular_y_fecha_de_la_bitacora" CHANGELOG.md && grep -q "rutDeClaims(\$claims, \$claim = '"'"'rut'"'"')" CHANGELOG.md'
```
Salida 0.

**Commit:** `git commit --only -- CHANGELOG.md -m "docs(changelog): nota de 0.3.0 con los arreglos de RUT, SSO y bitácora y lo que rompe a los adoptantes"`

## Reglas para el constructor

- TDD por tarea: escribir el test del plan tal cual → correrlo en rojo con `verificar.sh … --rojo` → cambio mínimo →
  verde con `verificar.sh`. Un commit por tarea con `git commit --only -- <rutas>`, mensaje en español, **sin
  `Co-Authored-By` ni ninguna atribución a IA**.
- Solo `composer install` va por `~/bin/carga-segura <nombre> -- <comando>`. Los Pest puntuales y Pint por
  archivo se corren directo, con el texto exacto del plan (las Tareas 1 y 2 conservan su `carga-segura` literal). **Prohibido en local**: la suite completa de Pest,
  `tests/Privacidad` completo, `tools/pest-mariadb.sh`, `tools/pest-pgsql.sh`, PHPStan, docker y builds (eso es del
  CI). No exportar `CARGA_*` ni subir cupos.
- No tocar `.env*`, `.githooks/`, `.github/`, `composer.json`, `phpstan.neon`, `phpunit.xml`, `tests/Pest.php`,
  `tests/TestCase.php`, las migraciones existentes ni la skill `minimax-con-arquitecto-claude` y sus scripts.
- No editar este `plan.md`, `base.txt` ni `cambiados.txt`; no cambiar los tests de aceptación para que pasen. El único
  test existente que se reemplaza es el de `tests/SsoClaimsTest.php:17-21` (Tarea 3). Si un test del plan es
  imposible, escribir `bloqueo.md` con el error literal.
- No push, merge, rebase, cherry-pick, tag ni cambio de rama. No `composer update` fuera del `composer install` del
  paso previo.
- Nada de credenciales en código, tests o logs. Los RUT del plan son de ejemplo (calculados), no de personas.
- No tocar `ip_hash` (`Consentimientos.php`, `Informaciones.php`): es H5, de otra sesión.

## Verificación final

Local, en el worktree, con `bash $S/verificar.sh auditoria-rut-bitacora-r2 final '<comando>'`, cada uno por separado y uno a la vez:

- `./vendor/bin/pest tests/RutHelperTest.php tests/RutValidoTest.php tests/SsoClaimsTest.php tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php tests/Privacidad/AnonimizacionDelGrafoTest.php tests/Privacidad/BitacoraDesvincularTest.php` → salida 0 (Pest puntual sobre SQLite: los tests nuevos y los que el plan toca o lista
  como regresión; ningún test existente se modifica).
- `./vendor/bin/pint --test src/RutHelper.php src/RutValido.php src/Sso/SsoClaims.php src/Privacidad/InmutabilidadEnBaseDeDatos.php database/migrations/2026_12_01_000001_congelar_tipo_de_titular_y_fecha_de_la_bitacora.php tests/RutHelperTest.php tests/RutValidoTest.php tests/SsoClaimsTest.php tests/Privacidad/InmutabilidadEnBaseDeDatosTest.php` → salida 0 (si falla, `./vendor/bin/pint` sobre esas mismas rutas y commitear el
  formato junto a la tarea que corresponda).
- `red-team-fuzzer .` → salida 0.
- `universal-pattern-detector .` → salida 0 (sin `--with-semgrep`: nada de semgrep remoto).

No se corre en local (regla del 2-dic: en el Xeon solo el test puntual; nada de docker, suite completa, E2E ni builds
pesados). Su evidencia es el CI hospedado en GitHub (`.github/workflows/ci.yml`, `runs-on: ubuntu-latest`):

- Suite completa de Pest en SQLite, Pint completo y PHPStan nivel 8: job «Pint + PHPStan + Pest» (`ci.yml:14-28`).
  PHPStan no se corre sobre archivos sueltos: `phpstan.neon` tiene `reportUnmatchedIgnoredErrors: true` y sus
  `ignoreErrors` apuntan a archivos fuera de este plan, así que un análisis parcial falla por ignores sin usar.
- MariaDB: job «Pest sobre MariaDB» (`ci.yml:44-48`, `services:` `mariadb:11`; Pest en `:66-70`). Reemplaza a
  `tools/pest-mariadb.sh`, que no se corre en local.
- PostgreSQL: job «Pest sobre PostgreSQL» (`ci.yml:105-109`, `services:` `postgres:17-alpine`; Pest en `:128-132`).

Solo el CI puede probar, en este plan: que la migración `2026_12_01_000001` crea y revierte los triggers en MariaDB
y PostgreSQL, y que esos triggers rechazan mudar `titular_type` y tocar `created_at` en cada motor (en local solo
corre el trigger de SQLite).

Evidencia final (último punto). La corre el orquestador después de publicar el PR; **el constructor no publica ni la
corre**:

```
bash $S/verificar.sh auditoria-rut-bitacora-r2 final 'gh pr checks 14 -R buguenocesar92/hefesto-laravel-shared --watch --interval 300 && test "$(gh pr view 14 -R buguenocesar92/hefesto-laravel-shared --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks 14 -R buguenocesar92/hefesto-laravel-shared --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

`14` (las tres apariciones) lo completa el orquestador con el número del PR. Es el comando compuesto de verde y
final de la coordinación (`~/Dev/reports/personal/dev64-herramientas/evidencia-remota.md`): espera los checks, exige
`headRefOid` = `HEAD` del worktree y que todos los checks queden en `pass` o `skipping` (ningún `fail` ni `cancelled`).
El `-q` y el `grep` van con comillas dobles para no romper las simples de `verificar.sh`. Antes de correrlo, el
HEAD tiene que estar empujado y los checks registrados: «no checks reported» justo tras el push no vale como resultado. La entrega no se aprueba hasta
que esta evidencia quede en verde.

## Decisiones del dueño (César), no del plan

1. Publicar 0.3.0 (tag) y cuándo; y avisar a los adoptantes de los cambios **Rompe**.
2. Datos ya guardados: si algún adoptante tiene RUT normalizados con ceros a la izquierda (p. ej. calify-fit-api
   `PersonaDTO` usa `RutHelper::normalize`), hace falta una re-normalización en ese sistema; no es de este paquete.
3. Keycloak: que el atributo `rut` sea de solo administrador (o venga de ClaveÚnica) en cada realm es configuración de
   infraestructura; el paquete solo puede documentarlo.
4. `titular_type` «solo hacia null» en vez de congelado del todo: elegido para no cerrar un barrido futuro; si César
   prefiere congelarlo, basta moverlo de `COLUMNAS_SOLO_HACIA_NULL` a `COLUMNAS`.

## Fuera de alcance

- H5 (`ip_hash` sin sal; otra sesión), H6–H9 (bajas) y los «Por confirmar» del informe (índice ciego de RUT en el
  paquete, `noCorrespondia($motivo)`, GRANT sin DELETE, mailer `log` con MFA).
- Re-normalizar RUT guardados en los adoptantes; cambios en los repos consumidores.
- Proteger `updated_at` o cualquier columna de otras tablas del módulo.
- Publicar la versión (tag, release, push).

## Aislamiento del constructor (regla obligatoria, 1-dic)

- **Prohibido** ejecutar `docker` o `podman` directamente (ni `inspect`, `exec`, `ps`, `logs`, `run`, `compose`), y
  también inspeccionar contenedores o procesos ajenos (`ps e`, `/proc/*/environ`, `systemctl show-environment`).
  Tampoco se leen el entorno, los `.env`, los secretos ni las credenciales de otros repos, contenedores o sesiones.
- **El motor de pruebas está fijado** en los comandos de verificación de este plan. Si el script de pruebas del repo
  usa contenedores por dentro, eso es parte del motor: se invoca solo con el comando exacto del plan, por
  `~/bin/carga-segura`, y nunca se reemplaza por llamadas propias a docker. Si el motor no arranca, falta un servicio o
  se necesita algo fuera de lo escrito: **`bloqueo.md`** con el error literal, sin buscar rodeos, y se sigue con las
  tareas que no lo necesitan.
- **`verificacion.txt` no se edita a mano nunca.** Lo escribe solo `bash $S/verificar.sh`. Una entrada manual, borrada
  o retocada rechaza la entrega completa.
- La revisión busca `docker`, `inspect`, `_PASSWORD`, `environ` y `CARGA_` en el diff, en los logs y en
  `verificacion.txt`. Cualquier aparición sin justificación en el plan rechaza la entrega.



## Tarea 6: traer develop con merge (enmienda del arquitecto, 2-dic)

El PR #14 quedó en conflicto con develop después de fusionarse #12 (rutas de evidencia, d96d4ca4), que toca la bitácora y el CHANGELOG. La base de este carril pasa a ser `origin/develop` = `d96d4ca474`.

1. `git merge --no-edit origin/develop`: **merge, nunca rebase**, porque la rama ya está publicada (PR #14). Resuelve
   cada conflicto conservando los dos lados: lo de develop más lo de este carril. En `CHANGELOG.md` quedan las dos
   entradas. Si el conflicto es de código y no basta con conservar ambos lados, escribe bloqueo.md y PARA.
2. Verifica con los mismos comandos locales de «Verificación final», registrados con
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh auditoria-rut-bitacora-r2 6 '<comando literal>'`, y después
   con `final`.
3. El commit de merge va solo. La evidencia remota (`gh pr checks 14`) la corre el orquestador.

PLAN_LISTO
