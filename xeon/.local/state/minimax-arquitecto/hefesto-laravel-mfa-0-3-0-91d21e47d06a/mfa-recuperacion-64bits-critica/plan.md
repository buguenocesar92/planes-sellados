# Plan `mfa-recuperacion-64bits`: códigos de recuperación de 80 bits con una sola comprobación (MFA-W01)

Spec: `docs/superpowers/specs/2026-12-01-mfa-todos-los-canales-design.md` (corrección 4.14). Origen: análisis de
brecha `~/Dev/reports/personal/hefesto-paquetes-seguridad-brecha-20261201.md`, fila MFA-W01.

Es una **enmienda sellada aparte** al slug `mfa-canales`: su T2a ya se estaba construyendo con el formato de muni
cuando llegó el hallazgo. Orden: `mfa-canales` → **`mfa-recuperacion-64bits`** → `mfa-totp-passkeys` →
`mfa-dueno-polimorfico` → `mfa-valores-cesar` → `mfa-canales-debiles` → `mfa-ui-metodos`. Mismo worktree y misma rama.

## Reglas para el constructor

**Restricciones del constructor (regla de dev-8a, 1-dic, tras un incidente con `docker inspect`):**
- **prohibido** usar `docker` y examinar contenedores o procesos ajenos (`docker inspect`, `ps e`,
  `/proc/<pid>/environ` y similares);
- **prohibido** leer el entorno o las credenciales de otros procesos o contenedores;
- **prohibido** editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`;
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- La suite completa, PHPStan completo y los pasos `final` no se corren en el Xeon: los cubre el CI del PR.
- el motor de pruebas es el que dice el plan (Pest con `./vendor/bin/pest`, por `~/bin/carga-segura`) y no se
  cambia.

Rigen todas las reglas de `.superpowers/minimax/mfa-canales/plan.md` («Reglas para el constructor»):
- **prohibido subir o exportar `CARGA_MAX_*`**;
- todo lo pesado por `~/bin/carga-segura mfa-recuperacion-64bits -- …`;
- commits en español con `git -c core.fsmonitor=false commit --only`, sin atribución a IA;
- sin `stash`, sin leer `.env`, sin tocar planes ni tests de aceptación.

**Adaptación autorizada** de los tests portados de muni que fijan el formato `XXXX-XXXX` o la columna sin
identificador (`MfaRecuperacionTest`, `MfaCodigoDeRecuperacionEnDesafioTest`, `PurgaDeCodigosEnClaroTest`,
`CodigoMfaHasheadoTest` y los que generen códigos a mano): pasan al formato nuevo. Ninguna aserción de seguridad
se debilita.

v2 (1-dic): incorpora la crítica de Opus (agy sin sesión), objeciones 1-3.

## Diagnóstico

1. **Regresión de entropía.** Muni `src/Support/CodigosDeRecuperacion.php:19` genera
   `Str::upper(Str::random(4).'-'.Str::random(4))`: 36^8, unos **41 bits**. La 0.2.0 de Hefesto
   (`src/Support/MfaRecoveryCodeManager.php:48` en 5f23d43) usaba `random_bytes(32)`, que son 256 bits. NIST SP
   800-63B-4 §4.2 exige **≥64 bits** para secretos de recuperación guardados.
2. **Costo por intento sin cota.** Muni `:36-52` recorre todas las filas sin usar y llama `Hash::check` en cada
   una: hasta 8 bcrypt por intento. Es CPU por intento para quien ataca, y un oráculo de tiempo según cuántos
   códigos quedan. La 0.2.0 hacía **una** búsqueda por identificador (`MfaRecoveryCodeManager.php:86`).
3. **Lo que ya está bien en muni y se conserva:** uso único (`used_at`), invalidación al regenerar en la misma
   transacción (`:64-77`), la API `generar`/`consumir`/`regenerar` y la tabla `mfa_recovery_codes`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es cambiar el formato y la búsqueda dentro de una clase
  existente (`Support\CodigosDeRecuperacion`), con la misma API. No hay variantes intercambiables ni
  acoplamiento nuevo que resolver.

## Tarea 1: formato `identificador-secreto` de 80 bits, una sola comprobación

**Archivos:**
- `src/Support/CodigosDeRecuperacion.php` (misma API pública que muni: `generar`, `consumir`, `regenerar`);
- el stub `crear_codigos_mfa_recuperacion` (la tabla es nueva en la 0.3.0, sin etiqueta): columna
  `identificador` (`string(8)`), índice `(user_id, identificador)`. Se conservan `code_hash`, `used_at` y los
  timestamps. Si el anexo `mfa-dueno-polimorfico` ya corrió, el índice usa `authenticatable_type` y
  `authenticatable_id`;
- **la pantalla y el método** (crítica de Opus, objeción 1): `resources/views/verificar-mfa.blade.php` pasa el
  campo del código de recuperación a `maxlength="32"` con la ayuda «22 letras y números; los guiones y espacios
  son opcionales»; `src/Metodos/Recuperacion.php` (`normalizar`) deja la regla de 8 caracteres y delega la
  normalización en `CodigosDeRecuperacion`; los textos de `src/Console/CodigosDeRecuperacion.php` describen el
  formato nuevo;
- la migración de fixture de `mfa_recovery_codes` en `tests/Fixtures/migrations` (la que carga el
  `TestCase`), con la columna `identificador`;
- la migración `purgar_los_codigos_mfa_en_claro`, para que no trate como «en claro» una fila con
  `identificador` y huella de hash.

**Formato:**
- Alfabeto **Base32 de Crockford** (`0123456789ABCDEFGHJKMNPQRSTVWXYZ`, 32 símbolos, sin I, L, O ni U).
- **Identificador:** 6 símbolos (30 bits), único entre los códigos sin usar de la misma cuenta. Se guarda en
  claro: no es secreto.
- **Secreto:** 16 símbolos, **80 bits**, sacados con `random_int` sobre el alfabeto (CSPRNG). Se guarda solo
  como `Hash::make($secreto)`.
- **Se muestra** como `IIIIII-SSSS-SSSS-SSSS-SSSS`.
- **Al leer:** se quitan espacios y guiones, se pasa a mayúsculas y se aplican las equivalencias de Crockford
  (`O`→`0`, `I` y `L`→`1`). Un largo distinto de 22 o un símbolo fuera del alfabeto es un fallo sin consulta
  a la base.
- Constantes públicas: `ALFABETO`, `LARGO_IDENTIFICADOR = 6` y `LARGO_SECRETO = 16`.

**Comprobación (`consumir`):** usa la fachada `Hash::make`/`Hash::check` en el momento de la llamada, **nunca**
un `Hasher` inyectado en el constructor (el test de costo cambia el hasher del contenedor).

1. Busca **una** fila por cuenta + identificador + `used_at IS NULL`.
2. Hace **exactamente un** `Hash::check`: contra la huella de esa fila o, si no hay fila, contra una huella
   fija de relleno (`Hash::make` de un valor constante, calculada una vez por proceso). Así el tiempo no revela
   si el identificador existe.
3. Si acierta, consume con un UPDATE condicional (`where id = ? and used_at is null`) y exige 1 fila
   afectada. Dos peticiones paralelas no consumen el mismo código.
4. `#[\SensitiveParameter]` en `$codigo`.

**`regenerar`:** marca como usadas todas las filas sin usar de la cuenta y emite la tanda nueva en la misma
transacción (como muni).

**Test de aceptación** `tests/Feature/CodigosDeRecuperacionFuertesTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Mfa\Support\CodigosDeRecuperacion;
use Hefesto\Mfa\Tests\Fixtures\Usuario;
use Illuminate\Contracts\Hashing\Hasher;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;

/** Cuenta cuántas comprobaciones de hash hace un intento. */
final class RcfHasherQueCuenta implements Hasher
{
    public int $comprobaciones = 0;

    public function __construct(private readonly Hasher $real) {}

    public function info($hashedValue): array
    {
        return $this->real->info($hashedValue);
    }

    public function make($value, array $options = []): string
    {
        return $this->real->make($value, $options);
    }

    public function check($value, $hashedValue, array $options = []): bool
    {
        $this->comprobaciones++;

        return $this->real->check($value, $hashedValue, $options);
    }

    public function needsRehash($hashedValue, array $options = []): bool
    {
        return $this->real->needsRehash($hashedValue, $options);
    }
}

function rcfContarComprobaciones(callable $intento): int
{
    $contador = new RcfHasherQueCuenta(Hash::driver());
    app()->instance('hash', $contador);
    Hash::clearResolvedInstance('hash');

    try {
        $intento();

        return $contador->comprobaciones;
    } finally {
        app()->forgetInstance('hash');
        Hash::clearResolvedInstance('hash');
    }
}

beforeEach(function (): void {
    $this->codigos = app(CodigosDeRecuperacion::class);
    $this->cuenta = Usuario::factory()->create();
});

it('la entropía del secreto es de al menos 64 bits (80 con el formato por omisión)', function (): void {
    $bits = CodigosDeRecuperacion::LARGO_SECRETO * log(strlen(CodigosDeRecuperacion::ALFABETO), 2);

    expect(strlen(CodigosDeRecuperacion::ALFABETO))->toBe(32)
        ->and(count(array_unique(str_split(CodigosDeRecuperacion::ALFABETO))))->toBe(32)
        ->and($bits)->toBeGreaterThanOrEqual(64.0)
        ->and($bits)->toBeGreaterThanOrEqual(80.0);
});

it('cada código generado tiene el formato y los símbolos del alfabeto, sin repetirse', function (): void {
    $vistos = [];
    foreach (range(1, 5) as $tanda) {
        foreach ($this->codigos->regenerar($this->cuenta) as $codigo) {
            expect($codigo)->toMatch('/\A[0-9A-HJKMNP-TV-Z]{6}(-[0-9A-HJKMNP-TV-Z]{4}){4}\z/');
            $vistos[] = substr(str_replace('-', '', $codigo), 6);
        }
    }

    expect(count(array_unique($vistos)))->toBe(count($vistos));
});

it('en la base no queda el secreto en claro, solo el identificador y una huella', function (): void {
    $codigo = $this->codigos->generar($this->cuenta)[0];
    $secreto = substr(str_replace('-', '', $codigo), 6);

    expect(json_encode(DB::table('mfa_recovery_codes')->get()->all()))->not->toContain($secreto);
});

it('un código sirve una sola vez', function (): void {
    $codigo = $this->codigos->generar($this->cuenta)[0];

    expect($this->codigos->consumir($this->cuenta, $codigo))->toBeTrue()
        ->and($this->codigos->consumir($this->cuenta, $codigo))->toBeFalse();
});

it('se acepta escrito en minúsculas, con espacios o con O en vez de 0', function (): void {
    $codigo = $this->codigos->generar($this->cuenta)[0];
    $escrito = strtolower(str_replace(['-', '0'], [' ', 'O'], $codigo));

    expect($this->codigos->consumir($this->cuenta, $escrito))->toBeTrue();
});

it('regenerar invalida todos los códigos anteriores', function (): void {
    $viejos = $this->codigos->generar($this->cuenta);
    $nuevos = $this->codigos->regenerar($this->cuenta);

    foreach ($viejos as $viejo) {
        expect($this->codigos->consumir($this->cuenta, $viejo))->toBeFalse();
    }
    expect($this->codigos->consumir($this->cuenta, $nuevos[0]))->toBeTrue();
});

it('costo acotado: cada intento hace exactamente una comprobación de hash, exista o no el identificador', function (): void {
    $codigos = $this->codigos->generar($this->cuenta, 8);
    $identificadorReal = substr($codigos[0], 0, 6);

    $conIdentificadorReal = rcfContarComprobaciones(
        fn () => $this->codigos->consumir($this->cuenta, $identificadorReal.'-0000-0000-0000-0000'));
    $conIdentificadorFalso = rcfContarComprobaciones(
        fn () => $this->codigos->consumir($this->cuenta, 'ZZZZZZ-0000-0000-0000-0000'));
    $malFormado = rcfContarComprobaciones(fn () => $this->codigos->consumir($this->cuenta, 'AAAA-AAAA'));

    expect($conIdentificadorReal)->toBe(1)
        ->and($conIdentificadorFalso)->toBe(1)
        ->and($malFormado)->toBe(0);
});

it('el código de una cuenta no sirve en otra', function (): void {
    $codigo = $this->codigos->generar($this->cuenta)[0];

    expect($this->codigos->consumir(Usuario::factory()->create(), $codigo))->toBeFalse()
        ->and($this->codigos->consumir($this->cuenta, $codigo))->toBeTrue();
});

it('el parámetro del código está marcado como sensible', function (): void {
    $parametro = (new ReflectionMethod(CodigosDeRecuperacion::class, 'consumir'))->getParameters()[1];

    expect($parametro->getAttributes(SensitiveParameter::class))->not->toBe([]);
});
```

**Verificación:** `bash $S/verificar.sh mfa-recuperacion-64bits 1 '~/bin/carga-segura mfa-recuperacion-64bits -- ./vendor/bin/pest tests/Feature/CodigosDeRecuperacionFuertesTest.php'`.
Primero con `--rojo` y después en verde; luego la suite completa.

## Tarea 2: documentación y verificación final de la enmienda

- README: el formato de los códigos, que se aceptan sin guiones y en minúsculas, y que tienen 80 bits.
- CHANGELOG `[Sin publicar]`: «Códigos de recuperación de 80 bits con una sola comprobación (NIST SP
  800-63B-4 §4.2)».
- Verificación final con `verificar.sh mfa-recuperacion-64bits final`:
  - Pest completo;
  - PHPStan nivel 8 sin baseline;
  - Pint `--test`;
  - `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.

## Fuera de alcance

- MFA-W11 (suspender el método tras 100 fallos seguidos) y MFA-W16 (anti-reuso de TOTP en base de datos):
  quedan para 0.3.1 (`.superpowers/minimax/siguientes.md`).
- El dueño polimórfico (anexo `mfa-dueno-polimorfico`).
- Portar a muni. PR, merge y etiqueta.
- **Subir `CARGA_MAX_*`**: prohibido.

PLAN_LISTO
## Datos de cliente: no
