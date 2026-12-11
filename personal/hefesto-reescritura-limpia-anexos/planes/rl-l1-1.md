# Plan `rl-l1-1`: RUT, coordenadas y cifrado tolerante (núcleo de hefesto/laravel-shared 1.0)

Repositorio: reescritura limpia de `hefesto/laravel-shared` (namespace `Hefesto\Shared\`, PSR-4 en `src/`, tests en
`tests/` con namespace `Hefesto\Shared\Tests\`). Este plan es AUTOCONTENIDO: no busques ni consultes otro código fuera de
este repo, ni en disco ni en la red; todo lo que necesitas está aquí. Prohibidas en código, comentarios y textos las
palabras «muni», «municipal» y «Graneros».

## Diagnóstico

**Reglas de L0 que valen aquí:** todo archivo de `src/` empieza con `<?php` + línea en blanco + `declare(strict_types=1);`. En `src/` y `config/` NO uses los helpers globales `config()`, `app()`, `now()`, `request()`: usa `Illuminate\Support\Facades\Config::get(...)`, `Illuminate\Support\Facades\App::environment(...)`, `Crypt`, `Mail`, `Carbon\CarbonImmutable` (en los tests sí puedes usarlos). El proveedor de L0 tiene los métodos privados vacíos `registrarNucleo()` (lo llama `register()`) y `arrancarNucleo()` (lo llama `boot()`): lo de este carril va SOLO dentro de esos dos métodos. `tests/Pest.php` ya aplica `TestCase` + `RefreshDatabase` a todo `tests/` y `phpunit.xml` ya fija `APP_KEY`: los tests no llevan `uses(...)`.


El carril L0 dejó el esqueleto del paquete: `composer.json` (PHP ^8.4, illuminate ^12|^13), el proveedor
`src/HefestoSharedServiceProvider.php` auto-descubierto, `tests/TestCase.php` (Orchestra Testbench, registra el
proveedor), `tests/Pest.php`, `phpstan.neon` (nivel 8, larastan), `pint.json` y el CI. Este plan agrega cuatro clases
que hoy usan los sistemas de Hefesto y que todavía no existen en este repo:

- `Hefesto\Shared\RutHelper` (estático): la usan `calify-fit-api:app/DTOs/PersonaDTO.php:5,34`
  (`RutHelper::normalize($data['nro_documento'] ?? '')`), los tests `tests/Unit/RutHelperTest.php:6-38` y
  `tests/Feature/PerformanceBenchmarkTest.php:40-42` de calify-fit-api, hefesto-scaffold, hefesto-cotizador y cas-graneros.
  El RUT normalizado alimenta un índice ciego compartido con el núcleo Rust de Hefesto
  (`hefesto-scaffold:core-rs/crates/hefesto-chile/src/rut.rs:3-5`), así que `clean`, `normalize`, `format` y `validate`
  deben coincidir byte a byte con los vectores oficiales `hefesto-scaffold:core-rs/vectores/v1/rut.json`, que este
  plan trae como fixture.
- `Hefesto\Shared\RutValido` (regla de validación): `tests/Unit/RutValidoTest.php:3,8,40-42` de las mismas apps.
- `Hefesto\Shared\Coordenadas` (estático): `tests/Unit/CoordenadasTest.php:13-79` de las mismas apps; interpreta lo que
  una persona pega desde un mapa.
- `Hefesto\Shared\Casts\EncryptedSeguro` (cast Eloquent): `tests/Feature/EncryptedSeguroTest.php:3,18,27-125` de las
  mismas apps. A diferencia del cast `encrypted` de Laravel, una fila antigua en texto plano se devuelve tal cual en
  vez de lanzar excepción.


## Patrones de diseño (Refactoring Guru)

**No.** Son utilidades sin estado (funciones puras estáticas), una regla de validación y un cast que implementan las
interfaces que ya define Laravel (`ValidationRule`, `CastsAttributes`); un patrón agregaría indirección sin beneficio.

## Tarea 1: `RutHelper` con paridad exacta con los vectores del núcleo

Archivos: crear `tests/fixtures/rut-vectores.json`, `tests/Nucleo/RutHelperTest.php`, `src/RutHelper.php`.

### Fixture (copiar EXACTO, ASCII puro; los `\uXXXX` son escapes JSON, no los conviertas)

`tests/fixtures/rut-vectores.json`:

```json
{
  "clean": [
    ["12.345.678-5", "123456785"],
    ["12345678-5", "123456785"],
    ["123456785", "123456785"],
    ["11.111.111-1", "111111111"],
    ["20.347.878-K", "20347878K"],
    ["20347878k", "20347878K"],
    ["20.347.878-k", "20347878K"],
    ["999999-K", "999999K"],
    ["5.126.663-3", "51266633"],
    ["99.999.999-9", "999999999"],
    ["10.000.004-0", "100000040"],
    ["76.086.428-5", "760864285"],
    ["1.234.567-4", "12345674"],
    ["66.666.666-6", "666666666"],
    ["55.555.555-5", "555555555"],
    [" 20.347.878-k ", "20347878K"],
    ["RUT: 11.111.111-1", "111111111"],
    ["12,345,678-5", "123456785"],
    ["12.345.678-5\ud83d\ude00", "123456785"],
    ["", ""],
    ["5", "5"],
    ["K", "K"],
    ["k", "K"],
    ["-", ""],
    [".", ""],
    ["1-9", "19"],
    ["0-0", "00"],
    ["K-K", "KK"],
    ["12345-5", "123455"],
    ["12.345.678-6", "123456786"],
    ["12.345.678-K", "12345678K"],
    ["12.345.678-0", "123456780"],
    ["123456789012", "123456789012"],
    ["1234567890123456789012345", "1234567890123456789012345"],
    ["12.345.67K-5", "1234567K5"],
    ["kkkkkkkk", "KKKKKKKK"],
    ["12K45", "12K45"],
    ["999999K", "999999K"],
    ["012345674", "012345674"],
    ["01.234.567-4", "012345674"],
    ["0000123-K", "0000123K"],
    ["00000000-0", "000000000"],
    ["000000000", "000000000"],
    ["0005", "0005"],
    ["1000-1", "10001"],
    ["12.345.678--5", "123456785"],
    ["12.345.678-5-", "123456785"],
    ["-12345678-5", "123456785"],
    ["12.345.678-55", "1234567855"],
    ["12345678 - 5", "123456785"],
    ["12\u00a0345\u00a0678-5", "123456785"],
    ["12\u3000345678-5", "123456785"],
    ["12\t345\n678-5", "123456785"],
    ["12.345.678-5\n", "123456785"],
    ["\u008512345678-5", "123456785"],
    ["12\u2028345678-5", "123456785"],
    ["12\u1680345\u205f678-5", "123456785"],
    ["12\u200b345678-5", "123456785"],
    ["\u001c12345678-5", "123456785"],
    ["12\ufeff345678-5", "123456785"],
    ["12.345.678-5\u0000", "123456785"],
    ["\u000012.345.678-5", "123456785"],
    ["\uff11\uff12\uff13\uff14\uff15\uff16\uff17\uff18-5", "5"],
    ["\uff11\uff12.345.678-5", "3456785"],
    ["\u0661\u0662\u0663\u0664\u0665\u0666\u0667\u0668-5", "5"],
    ["20347878-\u212a", "20347878"],
    ["20347878-\uff4b", "20347878"],
    ["20347878-\u043a", "20347878"],
    ["12.345.678\u20105", "123456785"],
    ["12.345.678\u20135", "123456785"],
    ["12.345.678\u22125", "123456785"],
    ["+12345678-5", "123456785"],
    ["1.2345678e7-5", "1234567875"]
  ],
  "normalize": [
    ["12.345.678-5", "12345678-5"],
    ["12345678-5", "12345678-5"],
    ["123456785", "12345678-5"],
    ["11.111.111-1", "11111111-1"],
    ["20.347.878-K", "20347878-K"],
    ["20347878k", "20347878-K"],
    ["20.347.878-k", "20347878-K"],
    ["999999-K", "999999-K"],
    ["5.126.663-3", "5126663-3"],
    ["99.999.999-9", "99999999-9"],
    ["10.000.004-0", "10000004-0"],
    ["76.086.428-5", "76086428-5"],
    ["1.234.567-4", "1234567-4"],
    ["66.666.666-6", "66666666-6"],
    ["55.555.555-5", "55555555-5"],
    [" 20.347.878-k ", "20347878-K"],
    ["RUT: 11.111.111-1", "11111111-1"],
    ["12,345,678-5", "12345678-5"],
    ["12.345.678-5\ud83d\ude00", "12345678-5"],
    ["", ""],
    ["5", "5"],
    ["K", "K"],
    ["k", "K"],
    ["-", ""],
    [".", ""],
    ["1-9", "1-9"],
    ["0-0", "0-0"],
    ["K-K", "K-K"],
    ["12345-5", "12345-5"],
    ["12.345.678-6", "12345678-6"],
    ["12.345.678-K", "12345678-K"],
    ["12.345.678-0", "12345678-0"],
    ["123456789012", "12345678901-2"],
    ["1234567890123456789012345", "123456789012345678901234-5"],
    ["12.345.67K-5", "1234567K-5"],
    ["kkkkkkkk", "KKKKKKK-K"],
    ["12K45", "12K4-5"],
    ["999999K", "999999-K"],
    ["012345674", "01234567-4"],
    ["01.234.567-4", "01234567-4"],
    ["0000123-K", "0000123-K"],
    ["00000000-0", "00000000-0"],
    ["000000000", "00000000-0"],
    ["0005", "000-5"],
    ["1000-1", "1000-1"],
    ["12.345.678--5", "12345678-5"],
    ["12.345.678-5-", "12345678-5"],
    ["-12345678-5", "12345678-5"],
    ["12.345.678-55", "123456785-5"],
    ["12345678 - 5", "12345678-5"],
    ["12\u00a0345\u00a0678-5", "12345678-5"],
    ["12\u3000345678-5", "12345678-5"],
    ["12\t345\n678-5", "12345678-5"],
    ["12.345.678-5\n", "12345678-5"],
    ["\u008512345678-5", "12345678-5"],
    ["12\u2028345678-5", "12345678-5"],
    ["12\u1680345\u205f678-5", "12345678-5"],
    ["12\u200b345678-5", "12345678-5"],
    ["\u001c12345678-5", "12345678-5"],
    ["12\ufeff345678-5", "12345678-5"],
    ["12.345.678-5\u0000", "12345678-5"],
    ["\u000012.345.678-5", "12345678-5"],
    ["\uff11\uff12\uff13\uff14\uff15\uff16\uff17\uff18-5", "5"],
    ["\uff11\uff12.345.678-5", "345678-5"],
    ["\u0661\u0662\u0663\u0664\u0665\u0666\u0667\u0668-5", "5"],
    ["20347878-\u212a", "2034787-8"],
    ["20347878-\uff4b", "2034787-8"],
    ["20347878-\u043a", "2034787-8"],
    ["12.345.678\u20105", "12345678-5"],
    ["12.345.678\u20135", "12345678-5"],
    ["12.345.678\u22125", "12345678-5"],
    ["+12345678-5", "12345678-5"],
    ["1.2345678e7-5", "123456787-5"]
  ],
  "format": [
    ["12.345.678-5", "12.345.678-5"],
    ["12345678-5", "12.345.678-5"],
    ["123456785", "12.345.678-5"],
    ["11.111.111-1", "11.111.111-1"],
    ["20.347.878-K", "20.347.878-K"],
    ["20347878k", "20.347.878-K"],
    ["20.347.878-k", "20.347.878-K"],
    ["999999-K", "999.999-K"],
    ["5.126.663-3", "5.126.663-3"],
    ["99.999.999-9", "99.999.999-9"],
    ["10.000.004-0", "10.000.004-0"],
    ["76.086.428-5", "76.086.428-5"],
    ["1.234.567-4", "1.234.567-4"],
    ["66.666.666-6", "66.666.666-6"],
    ["55.555.555-5", "55.555.555-5"],
    [" 20.347.878-k ", "20.347.878-K"],
    ["RUT: 11.111.111-1", "11.111.111-1"],
    ["12,345,678-5", "12.345.678-5"],
    ["12.345.678-5\ud83d\ude00", "12.345.678-5"],
    ["", ""],
    ["5", "5"],
    ["K", "K"],
    ["k", "K"],
    ["-", ""],
    [".", ""],
    ["1-9", "1-9"],
    ["0-0", "0-0"],
    ["K-K", "KK"],
    ["12345-5", "12.345-5"],
    ["12.345.678-6", "12.345.678-6"],
    ["12.345.678-K", "12.345.678-K"],
    ["12.345.678-0", "12.345.678-0"],
    ["123456789012", "12.345.678.901-2"],
    ["1234567890123456789012345", "123.456.789.012.345.678.901.234-5"],
    ["12.345.67K-5", "1234567K5"],
    ["kkkkkkkk", "KKKKKKKK"],
    ["12K45", "12K45"],
    ["999999K", "999.999-K"],
    ["012345674", "1.234.567-4"],
    ["01.234.567-4", "1.234.567-4"],
    ["0000123-K", "123-K"],
    ["00000000-0", "0-0"],
    ["000000000", "0-0"],
    ["0005", "0-5"],
    ["1000-1", "1.000-1"],
    ["12.345.678--5", "12.345.678-5"],
    ["12.345.678-5-", "12.345.678-5"],
    ["-12345678-5", "12.345.678-5"],
    ["12.345.678-55", "123.456.785-5"],
    ["12345678 - 5", "12.345.678-5"],
    ["12\u00a0345\u00a0678-5", "12.345.678-5"],
    ["12\u3000345678-5", "12.345.678-5"],
    ["12\t345\n678-5", "12.345.678-5"],
    ["12.345.678-5\n", "12.345.678-5"],
    ["\u008512345678-5", "12.345.678-5"],
    ["12\u2028345678-5", "12.345.678-5"],
    ["12\u1680345\u205f678-5", "12.345.678-5"],
    ["12\u200b345678-5", "12.345.678-5"],
    ["\u001c12345678-5", "12.345.678-5"],
    ["12\ufeff345678-5", "12.345.678-5"],
    ["12.345.678-5\u0000", "12.345.678-5"],
    ["\u000012.345.678-5", "12.345.678-5"],
    ["\uff11\uff12\uff13\uff14\uff15\uff16\uff17\uff18-5", "5"],
    ["\uff11\uff12.345.678-5", "345.678-5"],
    ["\u0661\u0662\u0663\u0664\u0665\u0666\u0667\u0668-5", "5"],
    ["20347878-\u212a", "2.034.787-8"],
    ["20347878-\uff4b", "2.034.787-8"],
    ["20347878-\u043a", "2.034.787-8"],
    ["12.345.678\u20105", "12.345.678-5"],
    ["12.345.678\u20135", "12.345.678-5"],
    ["12.345.678\u22125", "12.345.678-5"],
    ["+12345678-5", "12.345.678-5"],
    ["1.2345678e7-5", "123.456.787-5"]
  ],
  "validate": [
    ["12.345.678-5", true],
    ["12345678-5", true],
    ["123456785", true],
    ["11.111.111-1", true],
    ["20.347.878-K", true],
    ["20347878k", true],
    ["20.347.878-k", true],
    ["999999-K", true],
    ["5.126.663-3", true],
    ["99.999.999-9", true],
    ["10.000.004-0", true],
    ["76.086.428-5", true],
    ["1.234.567-4", true],
    ["66.666.666-6", true],
    ["55.555.555-5", true],
    [" 20.347.878-k ", true],
    ["RUT: 11.111.111-1", true],
    ["12,345,678-5", true],
    ["12.345.678-5\ud83d\ude00", true],
    ["", false],
    ["5", false],
    ["K", false],
    ["k", false],
    ["-", false],
    [".", false],
    ["1-9", false],
    ["0-0", false],
    ["K-K", false],
    ["12345-5", false],
    ["12.345.678-6", false],
    ["12.345.678-K", false],
    ["12.345.678-0", false],
    ["123456789012", false],
    ["1234567890123456789012345", false],
    ["12.345.67K-5", false],
    ["kkkkkkkk", false],
    ["12K45", false],
    ["999999K", true],
    ["012345674", true],
    ["01.234.567-4", true],
    ["0000123-K", false],
    ["00000000-0", true],
    ["000000000", true],
    ["0005", false],
    ["1000-1", false],
    ["12.345.678--5", true],
    ["12.345.678-5-", true],
    ["-12345678-5", true],
    ["12.345.678-55", false],
    ["12345678 - 5", true],
    ["12\u00a0345\u00a0678-5", true],
    ["12\u3000345678-5", true],
    ["12\t345\n678-5", true],
    ["12.345.678-5\n", true],
    ["\u008512345678-5", true],
    ["12\u2028345678-5", true],
    ["12\u1680345\u205f678-5", true],
    ["12\u200b345678-5", true],
    ["\u001c12345678-5", true],
    ["12\ufeff345678-5", true],
    ["12.345.678-5\u0000", true],
    ["\u000012.345.678-5", true],
    ["\uff11\uff12\uff13\uff14\uff15\uff16\uff17\uff18-5", false],
    ["\uff11\uff12.345.678-5", false],
    ["\u0661\u0662\u0663\u0664\u0665\u0666\u0667\u0668-5", false],
    ["20347878-\u212a", false],
    ["20347878-\uff4b", false],
    ["20347878-\u043a", false],
    ["12.345.678\u20105", true],
    ["12.345.678\u20135", true],
    ["12.345.678\u22125", true],
    ["+12345678-5", true],
    ["1.2345678e7-5", false]
  ],
  "compute_dv": [
    ["11111111", "1"],
    ["12345678", "5"],
    ["76086428", "5"],
    ["5126663", "3"],
    ["1", "9"],
    ["6", "K"],
    ["999999", "K"],
    ["100000", "4"],
    ["99999999", "9"],
    ["20347878", "K"],
    ["10000013", "K"],
    ["10000027", "K"],
    ["10000004", "0"],
    ["10000018", "0"],
    ["0", "0"],
    ["00", "0"],
    ["0000000000", "0"],
    ["01234567", "4"],
    ["1234567890", "3"],
    ["4294967295", "0"],
    ["9999999999", "5"],
    ["12345678901", null],
    ["99999999999999999999", null],
    ["", null],
    ["12a4", null],
    ["12K4", null],
    ["K", null],
    [" 1", null],
    ["1 ", null],
    ["+1", null],
    ["-1", null],
    ["1.0", null],
    ["1\n", null],
    ["\u0661\u0662\u0663", null],
    ["\uff11\uff12\uff13", null],
    ["1\u00002", null]
  ]
}
```

Comprobación del fixture: `sha256sum tests/fixtures/rut-vectores.json` debe dar
`90024900167e945f4cd27b749fc482fed62ef3f40eb31ba6f88cc5c414aeb2c4`. Si no coincide, lo copiaste mal: vuelve a copiarlo.

### Firmas (clase `final`, todos los métodos `public static`)

```php
namespace Hefesto\Shared;

final class RutHelper
{
    public static function clean(string $rut): string;
    public static function normalize(string $rut): string;
    public static function format(string $rut): string;
    public static function validate(string $rut): bool;
    public static function calcularDv(string $cuerpo): ?string;
}
```

### Reglas (son la especificación; los vectores las fijan caso por caso)

- `clean`: conserva SOLO los bytes ASCII `0-9`, `K` y `k`, y pasa `k` a `K`. Todo lo demás se descarta, incluidos los
  dígitos de ancho completo, los dígitos arábigos, la «K» del signo Kelvin (U+212A), la `ｋ` de ancho completo y la `к`
  cirílica. Trabaja por bytes: `strtoupper(preg_replace('/[^0-9Kk]/', '', $rut))` SIN el modificador `u` (con `u` un
  byte UTF-8 inválido como `\x85` haría fallar la regex). Si `preg_replace` devuelve `null`, devuelve `''`.
- `normalize`: `$c = clean($rut)`; si `strlen($c) < 2` devuelve `$c`; si no, `substr($c, 0, -1).'-'.substr($c, -1)`.
  No valida ni quita ceros a la izquierda (`'0005'` → `'000-5'`, `'12K45'` → `'12K4-5'`).
- `format`: `$c = clean($rut)`; si `strlen($c) < 2` devuelve `$c`. Cuerpo = `substr($c, 0, -1)`, DV = último carácter.
  Si el cuerpo tiene algo que no sea dígito (`ctype_digit` falso), devuelve `$c` sin formatear (`'K-K'` → `'KK'`).
  Si no: quita los ceros a la izquierda del cuerpo como TEXTO (`ltrim($cuerpo, '0')`, y si queda `''` usa `'0'`),
  nunca con `(int)`, porque hay cuerpos de 24 dígitos; agrupa de a tres desde la derecha con `.` y agrega `'-'.$dv`.
  Ejemplos: `'0000123-K'` → `'123-K'`, `'1234567890123456789012345'` → `'123.456.789.012.345.678.901.234-5'`.
- `validate`: `$c = clean($rut)`; falso si `strlen($c)` no está entre 7 y 9 (inclusive); falso si el cuerpo
  (`substr($c, 0, -1)`) no es solo dígitos; verdadero solo si `calcularDv($cuerpo) === substr($c, -1)`.
- `calcularDv`: devuelve `null` si `$cuerpo` es vacío, tiene algo que no sea un dígito ASCII (sin `trim`: `' 1'`,
  `'1\n'`, `'+1'`, `'1.0'` dan `null`) o mide más de 10 caracteres. Si no, módulo 11: recorre los dígitos de derecha a
  izquierda multiplicando por 2, 3, 4, 5, 6, 7 y vuelve a 2; `$r = 11 - ($suma % 11)`; `11` → `'0'`, `10` → `'K'`, otro
  → `(string) $r`.
- Sin E/S y sin regex con retroceso: el benchmark exige < 0,05 ms por iteración.

### Test completo `tests/Nucleo/RutHelperTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\RutHelper;

/**
 * @return array<string, array{0: string, 1: string|bool|null}>
 */
function vectoresDeRut(string $funcion): array
{
    /** @var array<string, list<array{0: string, 1: string|bool|null}>> $todos */
    $todos = json_decode(
        (string) file_get_contents(__DIR__.'/../fixtures/rut-vectores.json'),
        true,
        flags: JSON_THROW_ON_ERROR,
    );

    $casos = [];
    foreach ($todos[$funcion] as $i => [$entrada, $esperado]) {
        $casos[sprintf('%s %02d', $funcion, $i + 1)] = [$entrada, $esperado];
    }

    return $casos;
}

it('limpia igual que el núcleo', function (string $entrada, string $esperado): void {
    expect(RutHelper::clean($entrada))->toBe($esperado);
})->with(vectoresDeRut('clean'));

it('normaliza igual que el núcleo', function (string $entrada, string $esperado): void {
    expect(RutHelper::normalize($entrada))->toBe($esperado);
})->with(vectoresDeRut('normalize'));

it('formatea igual que el núcleo', function (string $entrada, string $esperado): void {
    expect(RutHelper::format($entrada))->toBe($esperado);
})->with(vectoresDeRut('format'));

it('valida igual que el núcleo', function (string $entrada, bool $esperado): void {
    expect(RutHelper::validate($entrada))->toBe($esperado);
})->with(vectoresDeRut('validate'));

it('calcula el dígito verificador igual que el núcleo', function (string $cuerpo, ?string $esperado): void {
    expect(RutHelper::calcularDv($cuerpo))->toBe($esperado);
})->with(vectoresDeRut('compute_dv'));

it('trae los cinco grupos de vectores completos', function (): void {
    expect(vectoresDeRut('clean'))->toHaveCount(73)
        ->and(vectoresDeRut('normalize'))->toHaveCount(73)
        ->and(vectoresDeRut('format'))->toHaveCount(73)
        ->and(vectoresDeRut('validate'))->toHaveCount(73)
        ->and(vectoresDeRut('compute_dv'))->toHaveCount(36);
});

it('normaliza el vacío y lo demasiado corto sin guion', function (): void {
    expect(RutHelper::normalize(''))->toBe('')
        ->and(RutHelper::normalize('1'))->toBe('1')
        ->and(RutHelper::format('5'))->toBe('5');
});

it('formatear es idempotente', function (): void {
    $una = RutHelper::format('123456785');

    expect(RutHelper::format($una))->toBe($una)->and($una)->toBe('12.345.678-5');
});

it('valida, normaliza y limpia en menos de 0,05 ms por RUT', function (): void {
    $ronda = function (): float {
        $inicio = hrtime(true);
        for ($i = 0; $i < 1000; $i++) {
            RutHelper::validate('12.345.678-5');
            RutHelper::normalize('12.345.678-5');
            RutHelper::clean('12.345.678-5');
        }

        return (hrtime(true) - $inicio) / 1_000_000 / 1000;
    };

    $ronda(); // calentamiento
    $mejorMs = min($ronda(), $ronda(), $ronda(), $ronda(), $ronda());

    expect($mejorMs)->toBeLessThan(0.05);
});
```

### Verificación

1. Rojo, antes de crear `src/RutHelper.php`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-1 1 --rojo 'vendor/bin/pest tests/Nucleo/RutHelperTest.php'` (sale distinto de 0).
2. Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-1 1 'sha256sum -c <<< "90024900167e945f4cd27b749fc482fed62ef3f40eb31ba6f88cc5c414aeb2c4  tests/fixtures/rut-vectores.json" && vendor/bin/pest tests/Nucleo/RutHelperTest.php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`
   Salida esperada: 332 tests pasados (328 de los datasets más los 4 sueltos), 0 fallos, PHPStan sin errores.

Criterios: los 328 vectores pasan; ningún `(int)` sobre el cuerpo; `calcularDv` devuelve `?string`.
Commit: `git commit --only -- tests/fixtures/rut-vectores.json tests/Nucleo/RutHelperTest.php src/RutHelper.php -m "Agregar RutHelper con paridad exacta con los vectores del núcleo"`.

## Tarea 2: regla `RutValido`

Archivos: crear `tests/Nucleo/RutValidoTest.php`, `src/RutValido.php`.

Firma:

```php
namespace Hefesto\Shared;

use Closure;
use Illuminate\Contracts\Validation\ValidationRule;

final class RutValido implements ValidationRule
{
    public function validate(string $attribute, mixed $value, Closure $fail): void;
    public static function formatear(string $rut): string; // = RutHelper::format($rut)
}
```

Comportamiento: si `$value` es `int`, conviértelo a string. Si no es string (null, array, float, bool, objeto), llama
`$fail(...)`. Si es string, `trim` y, si `RutHelper::validate` es falso, llama
`$fail('El :attribute no es un RUT válido.')`. No uses el valor de retorno de `$fail`. Nunca lanza excepción.

Test completo `tests/Nucleo/RutValidoTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\RutValido;
use Illuminate\Support\Facades\Validator;

function rutFalla(mixed $valor): bool
{
    $fallo = false;
    (new RutValido)->validate('rut', $valor, function () use (&$fallo): void {
        $fallo = true;
    });

    return $fallo;
}

it('acepta RUT válidos en cualquier formato', function (string $valor): void {
    expect(rutFalla($valor))->toBeFalse();
})->with(['12.345.678-5', '12345678-5', '123456785', '  12345678-5  ', '12.345.670-K', '12345670-k']);

it('rechaza RUT inválidos', function (mixed $valor): void {
    expect(rutFalla($valor))->toBeTrue();
})->with(['12.345.678-9', '12.345.678-K', '', 'hola123', '1-9', '123456789012-3', null, [['x']], 12.5, true]);

it('acepta un entero con dígito verificador numérico', function (): void {
    expect(rutFalla(123456785))->toBeFalse();
});

it('entrega un mensaje en castellano con el nombre del campo', function (): void {
    $errores = Validator::make(['rut' => '12.345.678-9'], ['rut' => [new RutValido]])->errors();

    expect($errores->first('rut'))->toBe('El rut no es un RUT válido.');
});

it('formatea igual que RutHelper', function (string $entrada): void {
    expect(RutValido::formatear($entrada))->toBe('12.345.678-5');
})->with(['123456785', '12345678-5', '12.345.678-5']);
```

Nota: en el dataset de rechazos, `[['x']]` pasa el array `['x']` como un solo argumento.

Verificación: rojo `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-1 2 --rojo 'vendor/bin/pest tests/Nucleo/RutValidoTest.php'`; verde
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-1 2 'vendor/bin/pest tests/Nucleo/RutValidoTest.php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'` → todos pasan.
Commit: `git commit --only -- tests/Nucleo/RutValidoTest.php src/RutValido.php -m "Agregar la regla RutValido"`.

## Tarea 3: `Coordenadas::parse`

Archivos: crear `tests/Nucleo/CoordenadasTest.php`, `src/Coordenadas.php`.

Firma: `final class Coordenadas { /** @return array{lat: float, lng: float}|null */ public static function parse(?string $entrada): ?array; }`

Algoritmo (en este orden; el primer patrón que calce gana):
1. `null`, `''` o solo espacios → `null`.
2. Reemplaza el signo menos tipográfico U+2212 (`"\u{2212}"`) por `-`.
3. Número = `-?\d+(?:\.\d+)?`. Patrones, en orden de prioridad:
   a. `@(NUM),(NUM)` en cualquier parte (URL con `@lat,lng[,zoom]`);
   b. `!3d(NUM)!4d(NUM)` en cualquier parte;
   c. `[?&](?:q|query|ll|destination)=(NUM)(?:,|%2C)\s*(NUM)` en cualquier parte;
   d. el texto COMPLETO `^\s*(NUM)\s*,\s*(NUM)\s*$`.
   Si ninguno calza → `null` (texto mixto como `'Villa X -33.1, -70.2'` → `null`).
4. Convierte con `(float)`; si `lat ∉ [-90, 90]` o `lng ∉ [-180, 180]` (bordes inclusivos) → `null`.
5. Devuelve `['lat' => $lat, 'lng' => $lng]` en ese orden. Nunca lanza excepción; si `preg_match` falla, `null`.

Test completo `tests/Nucleo/CoordenadasTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Coordenadas;

it('devuelve null cuando no hay un par de coordenadas', function (?string $entrada): void {
    expect(Coordenadas::parse($entrada))->toBeNull();
})->with([
    'nulo' => [null],
    'vacío' => [''],
    'espacios' => ['   '],
    'texto' => ['Villa Ejemplo'],
    'un número' => ['-33.4372'],
    'letras' => ['@abc,def'],
    'coma sola' => [','],
    'media coordenada' => ['-33.4372,'],
    'texto mixto' => ['Villa X -33.1, -70.2'],
    'latitud fuera' => ['91, 0'],
    'latitud fuera negativa' => ['-91, 0'],
    'longitud fuera' => ['0, 181'],
    'longitud fuera negativa' => ['0, -181'],
]);

it('lee el par desde texto y enlaces de mapas', function (string $entrada): void {
    expect(Coordenadas::parse($entrada))->toBe(['lat' => -33.4372, 'lng' => -70.6506]);
})->with([
    '-33.4372, -70.6506',
    '-33.4372,-70.6506',
    '  -33.4372 , -70.6506  ',
    'https://www.google.com/maps/@-33.4372,-70.6506,17z',
    'https://www.google.com/maps/?q=-33.4372,-70.6506',
    'https://www.google.com/maps/search/?api=1&query=-33.4372,-70.6506',
    'https://maps.google.com/?ll=-33.4372,-70.6506',
    'https://www.google.com/maps/dir/?api=1&destination=-33.4372,-70.6506',
    'https://www.google.com/maps/search/?api=1&query=-33.4372%2C-70.6506',
    'https://www.google.com/maps/place/x/data=!3d-33.4372!4d-70.6506',
    'https://www.google.com/maps/@-33.4372,-70.6506,17z/data=!3m1!1e3',
    "\u{2212}33.4372, \u{2212}70.6506",
]);

it('da prioridad a la arroba sobre los otros números del enlace', function (): void {
    expect(Coordenadas::parse('https://www.google.com/maps/place/x/@-33.1,-70.2,17z/data=!3d-34.5!4d-71.5'))
        ->toBe(['lat' => -33.1, 'lng' => -70.2]);
});

it('acepta coordenadas positivas y enteras como float', function (): void {
    expect(Coordenadas::parse('48.8584, 2.2945'))->toBe(['lat' => 48.8584, 'lng' => 2.2945])
        ->and(Coordenadas::parse('0, 0'))->toBe(['lat' => 0.0, 'lng' => 0.0]);
});

it('acepta los bordes del rango', function (string $entrada, float $lat, float $lng): void {
    expect(Coordenadas::parse($entrada))->toBe(['lat' => $lat, 'lng' => $lng]);
})->with([
    ['90, 0', 90.0, 0.0],
    ['-90, 0', -90.0, 0.0],
    ['0, 180', 0.0, 180.0],
    ['0, -180', 0.0, -180.0],
]);
```

Verificación: rojo `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-1 3 --rojo 'vendor/bin/pest tests/Nucleo/CoordenadasTest.php'`; verde
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-1 3 'vendor/bin/pest tests/Nucleo/CoordenadasTest.php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`.
Commit: `git commit --only -- tests/Nucleo/CoordenadasTest.php src/Coordenadas.php -m "Agregar Coordenadas para leer pares pegados desde mapas"`.

## Tarea 4: cast `EncryptedSeguro`

Archivos: crear `tests/Nucleo/EncryptedSeguroTest.php`, `src/Casts/EncryptedSeguro.php`.

Firma:

```php
namespace Hefesto\Shared\Casts;

use Illuminate\Contracts\Database\Eloquent\CastsAttributes;
use Illuminate\Database\Eloquent\Model;

/** @implements CastsAttributes<mixed, mixed> */
final class EncryptedSeguro implements CastsAttributes
{
    /** @param array<string, mixed> $attributes */
    public function get(Model $model, string $key, mixed $value, array $attributes): mixed;
    /** @param array<string, mixed> $attributes */
    public function set(Model $model, string $key, mixed $value, array $attributes): mixed;
}
```

Comportamiento:
- `set`: `null` o `''` → el mismo valor. `bool` → `'1'`/`'0'`; `int`/`float`/`Stringable` → `(string)`. Array u otro
  objeto → `InvalidArgumentException('EncryptedSeguro solo cifra texto.')` (el mensaje NO incluye el valor). Luego
  `Illuminate\Support\Facades\Crypt::encryptString(...)`.
- `get`: `null` o `''` → el mismo valor; si no es string, devuélvelo tal cual. Si es string:
  `try { return Crypt::decryptString($value); } catch (\Illuminate\Contracts\Encryption\DecryptException) { return $value; }`.
  No registres en logs ni el valor plano ni el cifrado. No detectes «parece cifrado»: cifrar dos veces es intencional.

Test completo `tests/Nucleo/EncryptedSeguroTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Casts\EncryptedSeguro;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\Crypt;

function modeloDePrueba(): Model
{
    return new class extends Model {};
}

it('cifra de modo que el texto no se lee', function (): void {
    $cifrado = (new EncryptedSeguro)->set(modeloDePrueba(), 'dato', 'Diagnóstico: hipertensión arterial', []);

    expect($cifrado)->toBeString()
        ->not->toBe('Diagnóstico: hipertensión arterial')
        ->not->toContain('hipertensión')
        ->not->toContain('Diagnóstico');
});

it('descifra exactamente lo que cifró', function (string $valor): void {
    $cast = new EncryptedSeguro;
    $m = modeloDePrueba();

    expect($cast->get($m, 'dato', $cast->set($m, 'dato', $valor, []), []))->toBe($valor);
})->with([
    'Calle Larga 123',
    'Añoranza, Peñaflor, José Muñoz',
    'RUT 11.111.111-1 · tel +56 9 1234 5678',
    "línea uno\nlínea dos",
    'Dijo "hola" y \'chao\'',
    'Emoji 😀 incluido',
    str_repeat('Observación clínica extensa. ', 200),
]);

it('deja pasar null y vacío sin cifrar', function (?string $valor): void {
    $cast = new EncryptedSeguro;
    $m = modeloDePrueba();

    expect($cast->set($m, 'dato', $valor, []))->toBe($valor)
        ->and($cast->get($m, 'dato', $valor, []))->toBe($valor);
})->with([[null], ['']]);

it('no es determinista', function (): void {
    $cast = new EncryptedSeguro;
    $m = modeloDePrueba();
    $a = $cast->set($m, 'dato', 'Mismo dato', []);
    $b = $cast->set($m, 'dato', 'Mismo dato', []);

    expect($a)->not->toBe($b)
        ->and($cast->get($m, 'dato', $a, []))->toBe('Mismo dato')
        ->and($cast->get($m, 'dato', $b, []))->toBe('Mismo dato');
});

it('devuelve tal cual una fila antigua sin cifrar', function (): void {
    expect((new EncryptedSeguro)->get(modeloDePrueba(), 'dato', 'dato viejo sin cifrar', []))
        ->toBe('dato viejo sin cifrar');
});

it('no detecta el doble cifrado', function (): void {
    $cast = new EncryptedSeguro;
    $m = modeloDePrueba();
    $doble = $cast->set($m, 'dato', $cast->set($m, 'dato', 'Dato sensible', []), []);
    $interior = $cast->get($m, 'dato', $doble, []);

    expect($interior)->not->toBe('Dato sensible')
        ->and($cast->get($m, 'dato', $interior, []))->toBe('Dato sensible');
});

it('usa el cifrador de la aplicación', function (): void {
    expect(Crypt::decryptString((new EncryptedSeguro)->set(modeloDePrueba(), 'dato', 'Comprobación', [])))
        ->toBe('Comprobación');
});

it('convierte escalares a texto y rechaza arreglos sin mostrar el valor', function (): void {
    $cast = new EncryptedSeguro;
    $m = modeloDePrueba();

    expect($cast->get($m, 'dato', $cast->set($m, 'dato', 42, []), []))->toBe('42')
        ->and($cast->get($m, 'dato', $cast->set($m, 'dato', true, []), []))->toBe('1')
        ->and(fn () => $cast->set($m, 'dato', ['secreto-x'], []))
        ->toThrow(InvalidArgumentException::class, 'EncryptedSeguro solo cifra texto.');
});
```

La clave de cifrado la fija `phpunit.xml` de L0 (`APP_KEY`); no toques `tests/TestCase.php`.

Verificación: rojo `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-1 4 --rojo 'vendor/bin/pest tests/Nucleo/EncryptedSeguroTest.php'`; verde
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-1 4 'vendor/bin/pest tests/Nucleo/EncryptedSeguroTest.php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pint --test'`.
Commit: `git commit --only -- tests/Nucleo/EncryptedSeguroTest.php src/Casts/EncryptedSeguro.php -m "Agregar el cast EncryptedSeguro, tolerante a filas antiguas en claro"`.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l1-1 final 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && ! grep -rniE "(^|[^[:alpha:]])muni|municipal|graneros" src tests && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`
Salida 0, sin hallazgos ALTO. Si `.composer-home/` no está en `.gitignore`, agrégalo y commitéalo
(`git commit --only -- .gitignore -m "Ignorar la caché local de composer"`).

## Fuera de alcance

- Todo lo que no sea estas cuatro clases, sus tests y el fixture: el proveedor, la configuración, correo, seguridad,
  errores, auditoría, onboarding y privacidad (otros planes).
- `composer.json`: no cambia (no hay dependencias nuevas).
- Buscar implementaciones de referencia en internet, en otros repos o en `vendor/`: prohibido. Escribe desde estas reglas.
- Push, PR y etiquetas (los hace el arquitecto).

PLAN_LISTO
