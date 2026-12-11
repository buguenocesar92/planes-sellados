# Plan: inscripción pública solo para personas fuera de Graneros

## Diagnóstico

- `sesion` no está instalado. Git confirma worktree limpio en `feature/claude-api-forasteros-20261106`.
- El proyecto usa PHP `^8.5`, Laravel `^13.0`, Pest `^4.7` y PHPStan nivel 8 (`composer.json:15-22,35-49`, `phpstan.neon:4-21`).
- Las tareas funcionales 1–3 ya están implementadas:
  - Lista oficial y normalización: `app/Ferias/ComunasChile.php:29-34,106-154,191-230`.
  - Validación de comuna y procedencia: `app/Ferias/NormalizadorInscripcion.php:141-160`.
  - Endpoint público: `routes/ferias.php:102-104`.
  - Respuesta `comuna_no_permitida`: `app/Http/Controllers/Ferias/InscripcionController.php:175-190`.
  - Escritura Firestore sin cambios contractuales: `app/Ferias/Firebase/FirestoreRest.php:274-286`.
- `resources/data/comunas-chile.json:1-5` contiene 346 comunas. `tests/Unit/Ferias/ComunasChileTest.php:70-95` ya verifica igualdad byte a byte y huella semántica con el frontend.
- `tests/Feature/Ferias/InscripcionForasterosApiTest.php:26-92` ya cubre comuna oficial, Graneros, campos ignorados, dirección y errores.
- El único defecto pendiente está en `app/Ferias/UsuarioOperativo.php:94-102`. Actualmente el docblock está así:

```php
    /**
     * @param  string  ...$roles
     *
     * Roles permitidos.
     */
```

Debe quedar exactamente en el orden exigido por la revisión:

```php
    /**
     * Roles permitidos.
     *
     * @param  string  ...$roles
     */
```

- `.superpowers/minimax/api-forasteros/verificacion.txt:1-8` registra una verificación fallida histórica y `:984-986` no contiene el HEAD exigido. La evidencia final debe registrar `HEAD=9f66b8d`, obtenido mediante `git rev-parse --short HEAD`.

## Patrones de diseño (Refactoring Guru)

**No**. La solución pendiente es una corrección literal de documentación y regeneración de evidencia; no introduce comportamiento, variación algorítmica ni una colaboración entre objetos que justifique un patrón.

## Tarea 1: conservar la lista oficial de comunas

Estado: cumplida. No modificar:

- `resources/data/comunas-chile.json`
- `app/Ferias/ComunasChile.php`
- `tests/Unit/Ferias/ComunasChileTest.php`

Contrato obligatorio:

```php
public const CUT_GRANEROS = '06106';

public static function todas(): array;
public static function metadatos(): array;
public static function normalizar(string $texto): string;
public static function buscar(string $texto): ?array;
public static function esGraneros(array $comuna): bool;
public static function huella(): string;
```

Fragmentos críticos:

```php
$texto = mb_strtolower(trim(Str::ascii($texto)));
$texto = preg_replace('/\s+/u', ' ', $texto) ?? $texto;
```

```php
return hash('sha256', implode("\n", $lineas));
```

Test completo ya versionado:

```php
<?php

use App\Ferias\ComunasChile;

it('trae las 346 comunas oficiales con CUT y nombre únicos, ordenadas por CUT', function () {
    $todas = ComunasChile::todas();

    expect($todas)->toHaveCount(346);

    $cuts = array_column($todas, 'cut');
    $nombres = array_map(fn (array $c): string => ComunasChile::normalizar($c['nombre']), $todas);

    expect(array_unique($cuts))->toHaveCount(346)
        ->and(array_unique($nombres))->toHaveCount(346);

    foreach ($todas as $comuna) {
        expect(array_keys($comuna))->toBe(['cut', 'nombre'])
            ->and($comuna['cut'])->toMatch('/^\d{5}$/')
            ->and(trim($comuna['nombre']))->toBe($comuna['nombre'])
            ->and($comuna['nombre'])->not->toBe('');
    }

    $ordenados = $cuts;
    sort($ordenados, SORT_STRING);

    expect($cuts)->toBe($ordenados);
});

it('Graneros es la comuna 06106 y Doñihue la 06105', function () {
    expect(ComunasChile::buscar('Graneros'))->toBe(['cut' => '06106', 'nombre' => 'Graneros'])
        ->and(ComunasChile::buscar('Doñihue'))->toBe(['cut' => '06105', 'nombre' => 'Doñihue'])
        ->and(ComunasChile::buscar('Rancagua'))->toBe(['cut' => '06101', 'nombre' => 'Rancagua']);
});

it('busca sin tildes, sin mayúsculas y con espacios de más', function () {
    expect(ComunasChile::buscar('  GRANEROS '))->toBe(['cut' => '06106', 'nombre' => 'Graneros'])
        ->and(ComunasChile::buscar('nunoa'))->toBe(['cut' => '13120', 'nombre' => 'Ñuñoa'])
        ->and(ComunasChile::buscar('ÑUÑOA'))->toBe(['cut' => '13120', 'nombre' => 'Ñuñoa'])
        ->and(ComunasChile::buscar('donihue'))->toBe(['cut' => '06105', 'nombre' => 'Doñihue'])
        ->and(ComunasChile::normalizar('  San   José de  Maipo '))->toBe('san jose de maipo');
});

it('lo que no es una comuna no se encuentra', function () {
    expect(ComunasChile::buscar(''))->toBeNull()
        ->and(ComunasChile::buscar('   '))->toBeNull()
        ->and(ComunasChile::buscar('Springfield'))->toBeNull()
        ->and(ComunasChile::buscar('Granero'))->toBeNull();
});

it('esGraneros solo es verdadero para el CUT 06106', function () {
    expect(ComunasChile::esGraneros(['cut' => '06106', 'nombre' => 'Graneros']))->toBeTrue()
        ->and(ComunasChile::esGraneros(['cut' => '06101', 'nombre' => 'Rancagua']))->toBeFalse();
});

it('declara la fuente oficial', function () {
    $meta = ComunasChile::metadatos();

    expect($meta['fuente'])->toContain('SUBDERE')
        ->and($meta['url'])->toStartWith('https://')
        ->and($meta['obtenidoEn'])->toMatch('/^\d{4}-\d{2}-\d{2}$/');
});

it('la huella es sha256 de las líneas cut|nombre', function () {
    $lineas = array_map(fn (array $c): string => $c['cut'].'|'.$c['nombre'], ComunasChile::todas());

    expect(ComunasChile::huella())->toBe(hash('sha256', implode("\n", $lineas)))
        ->and(ComunasChile::huella())->toMatch('/^[0-9a-f]{64}$/');
});

it('el front tiene exactamente la misma lista', function () {
    $ruta = (string) getenv('COMUNAS_CONTRATO_PAR');
    $bytesFront = is_file($ruta) ? file_get_contents($ruta) : false;
    $bytesApi = file_get_contents(__DIR__.'/../../../resources/data/comunas-chile.json');

    expect($bytesFront)->toBeString()
        ->and($bytesApi)->toBeString()
        ->and($bytesFront)->toBe($bytesApi);

    $par = json_decode((string) $bytesFront, true, flags: JSON_THROW_ON_ERROR);
    $lineas = array_map(fn (array $c): string => $c['cut'].'|'.$c['nombre'], $par['comunas']);

    expect(hash('sha256', implode("\n", $lineas)))->toBe(ComunasChile::huella());
})->skip(getenv('COMUNAS_CONTRATO_PAR') === false || getenv('COMUNAS_CONTRATO_PAR') === '', 'sin COMUNAS_CONTRATO_PAR');
```

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros 1 \
'bash tools/dev/test-aislado.sh forasteros tests/Unit/Ferias/ComunasChileTest.php'
```

Salida esperada: `7 passed, 1 skipped`.

Contrato frontend:

```bash
CONTRATO=/home/cesar/Dev/muni/.worktrees/vp-form-forasteros-20261106/app/src/data/comunas-chile.json \
bash /tmp/cut-tools/test-contrato.sh forasteros_contrato tests/Unit/Ferias/ComunasChileTest.php
```

Salida esperada: `8 passed`.

Criterios:

- 346 comunas.
- CUT y nombres únicos.
- Graneros `06106`, Doñihue `06105`, Rancagua `06101`, Ñuñoa `13120`.
- JSON API y frontend idénticos byte a byte.
- No copiar datos ni modificar el catálogo.

## Tarea 2: conservar la validación de comuna y procedencia fija

Estado: cumplida. No modificar:

- `app/Ferias/NormalizadorInscripcion.php`
- `tests/Unit/Ferias/NormalizadorInscripcionTest.php`

Fragmento crítico obligatorio:

```php
$comunaTexto = self::recortar(self::texto($datos, 'comunaOrigen'), self::LARGO_COMUNA);
$comuna = $comunaTexto === '' ? null : ComunasChile::buscar($comunaTexto);

if ($comunaTexto === '') {
    $errores['comunaOrigen'] = self::MENSAJE_COMUNA_FALTA;
} elseif ($comuna === null) {
    $errores['comunaOrigen'] = self::MENSAJE_COMUNA_DESCONOCIDA;
} elseif (ComunasChile::esGraneros($comuna)) {
    $errores['comunaOrigen'] = self::MENSAJE_COMUNA_NO_PERMITIDA;
} else {
    $doc['comunaOrigen'] = $comuna['nombre'];
}

$doc['tipoProcedencia'] = self::PROCEDENCIA_FORASTERO;
```

Constantes obligatorias:

```php
public const PROCEDENCIA_FORASTERO = 'Otra Comuna';
public const MENSAJE_COMUNA_FALTA = 'Indica la comuna donde vives.';
public const MENSAJE_COMUNA_DESCONOCIDA = 'Elige tu comuna de la lista.';
public const MENSAJE_COMUNA_NO_PERMITIDA = 'La inscripción es solo para personas que no viven en Graneros.';
```

Test completo ya versionado:

```php
<?php

use App\Ferias\NormalizadorInscripcion;

$base = [
    'nombrePersona' => '  Ana Prueba Soto ',
    'rut' => '12.345.678-5',
    'telefono' => '9 1234 5678',
    'email' => ' Ana@Correo.CL ',
    'edad' => '34',
    'genero' => 'Femenino',
    'giro' => 'Repostería',
    'comunaOrigen' => ' rancagua ',
    'consentimiento' => true,
];

it('normaliza a un doc listo para Firestore', function () use ($base) {
    [$doc, $errores] = NormalizadorInscripcion::procesar($base);

    expect($errores)->toBe([])
        ->and($doc)->toBe([
            'nombrePersona' => 'Ana Prueba Soto',
            'rut' => '12.345.678-5',
            'rutId' => '123456785',
            'telefono' => '+56 9 1234 5678',
            'email' => 'ana@correo.cl',
            'edad' => 34,
            'genero' => 'Femenino',
            'giro' => 'Repostería',
            'comunaOrigen' => 'Rancagua',
            'tipoProcedencia' => 'Otra Comuna',
            'consentimiento' => true,
            'consentimientoVersion' => 'v1',
            'estado' => 'pendiente',
        ]);
});

it('guarda el nombre oficial aunque venga sin tildes', function () use ($base) {
    [$doc] = NormalizadorInscripcion::procesar([
        ...$base,
        'comunaOrigen' => 'NUNOA',
        'edad' => '',
        'genero' => '',
    ]);

    expect($doc)->toHaveKey('comunaOrigen', 'Ñuñoa')
        ->and($doc)->not->toHaveKeys(['direccion', 'edad', 'genero']);
});

it('ignora Local, dirección y categorías del cliente', function () use ($base) {
    [$doc, $errores] = NormalizadorInscripcion::procesar([
        ...$base,
        'tipoProcedencia' => 'Local',
        'direccion' => 'Calle 1 #23',
        'residencia' => 'Residentes Compañía',
        'categoriaCliente' => 'Residentes Graneros',
        'categoria' => 'Local',
    ], ['tiposProcedencia' => ['Local']]);

    expect($errores)->toBe([])
        ->and($doc['tipoProcedencia'])->toBe('Otra Comuna')
        ->and($doc)->not->toHaveKeys(['direccion', 'residencia', 'categoriaCliente', 'categoria']);
});

it('rechaza comuna ausente, desconocida y Graneros', function () use ($base) {
    foreach ([null, 'Springfield', 'Graneros'] as $comuna) {
        $datos = $base;

        if ($comuna === null) {
            unset($datos['comunaOrigen']);
        } else {
            $datos['comunaOrigen'] = $comuna;
        }

        [$doc, $errores] = NormalizadorInscripcion::procesar($datos);

        expect($doc)->toBeNull()
            ->and($errores)->toHaveKey('comunaOrigen');
    }
});

it('mantiene errores y descarta campos desconocidos', function () use ($base) {
    [$doc, $errores] = NormalizadorInscripcion::procesar([
        ...$base,
        'nombrePersona' => 'A',
        'rut' => '12.345.678-9',
        'telefono' => '123',
        'email' => 'x',
        'edad' => '15',
        'giro' => '',
        'consentimiento' => false,
        'estado' => 'asignado',
        'rol' => 'admin',
    ]);

    expect($doc)->toBeNull()
        ->and($errores)->toHaveKeys([
            'nombrePersona', 'rut', 'telefono', 'email',
            'edad', 'giro', 'consentimiento',
        ]);
});
```

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros 2 \
'bash tools/dev/test-aislado.sh forasteros tests/Unit/Ferias/NormalizadorInscripcionTest.php tests/Unit/Ferias/ComunasChileTest.php'
```

Salida esperada: `17 passed, 1 skipped`.

Criterios:

- `comunaOrigen` es obligatorio.
- Se guarda solo el nombre oficial.
- Graneros siempre se rechaza.
- `tipoProcedencia` siempre es `Otra Comuna`.
- Dirección, residencia y categorías del cliente nunca se guardan.
- La agenda de pagos continúa recibiendo `$feria`.

## Tarea 3: conservar el contrato HTTP y las pruebas de inscripción

Estado: cumplida. No modificar:

- `routes/ferias.php`
- `app/Http/Controllers/Ferias/InscripcionController.php`
- `tests/Feature/Ferias/InscripcionForasterosApiTest.php`
- `tests/Support/PruebaDeFerias.php`
- `tests/Feature/Ferias/AgendaInscripcionApiTest.php`
- `tests/Feature/Ferias/InscripcionesApiTest.php`
- `tests/Feature/Ferias/HuellaDelAvisoTest.php`
- `tests/Feature/Ferias/SoloCuerpoJsonTest.php`
- `tests/Feature/Ferias/RepositorioFirestoreTest.php`

Fragmento obligatorio:

```php
if ($doc === null) {
    $this->registrar('rechazada', 'validacion', $feriaId);

    $codigo = ($errores['comunaOrigen'] ?? null) === NormalizadorInscripcion::MENSAJE_COMUNA_NO_PERMITIDA
        ? 'comuna_no_permitida'
        : 'validacion';

    return response()->json([
        'ok' => false,
        'codigo' => $codigo,
        'errores' => $errores,
    ], 422);
}
```

Test completo ya versionado:

```php
<?php

use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorAppCheck;
use App\Notifications\ConfirmarInscripcion;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\AppCheckFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;
use Tests\Support\PruebaDeFerias;

beforeEach(function () {
    Cache::flush();

    $repo = new RepositorioFeriasEnMemoria;
    $repo->definirFeria('f1', [
        'activa' => true,
        'tiposProcedencia' => [
            'Residentes Compañía',
            'Residentes Graneros',
            'Otra Comuna',
            'Local',
        ],
    ]);
    $repo->espejos = [
        'f1' => ['nombre' => 'Feria 1', 'abierta' => true, 'rubros' => []],
    ];

    app()->instance(RepositorioFerias::class, $repo);
    app()->instance(VerificadorAppCheck::class, new AppCheckFalso(validos: ['token-ok']));
    Notification::fake();
});

it('normaliza una inscripción forastera y fija la categoría', function () {
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion([
        'comunaOrigen' => 'nunoa',
        'tipoProcedencia' => 'Residentes Graneros',
        'residencia' => 'Residentes Compañía',
        'categoriaCliente' => 'Residentes Graneros',
        'direccion' => 'Calle 2',
    ]))->assertCreated()->assertJsonPath('ok', true);

    $doc = array_values(PruebaDeFerias::repo()->inscripciones['f1'])[0];

    expect($doc['comunaOrigen'])->toBe('Ñuñoa')
        ->and($doc['tipoProcedencia'])->toBe('Otra Comuna')
        ->and($doc)->not->toHaveKeys(['residencia', 'categoriaCliente', 'direccion']);
});

it('acepta Local sin guardar dirección ni procedencia del cliente', function () {
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion([
        'comunaOrigen' => 'nunoa',
        'tipoProcedencia' => 'Local',
        'direccion' => 'Calle 1 #23',
    ]))->assertCreated()
        ->assertJsonPath('ok', true)
        ->assertJsonMissingPath('direccion');

    $doc = array_values(PruebaDeFerias::repo()->inscripciones['f1'])[0];

    expect($doc['tipoProcedencia'])->toBe('Otra Comuna')
        ->and($doc)->not->toHaveKey('direccion');
});

it('devuelve comuna_no_permitida para Graneros sin escribir ni notificar', function () {
    PruebaDeFerias::enviarLaInscripcion(
        PruebaDeFerias::datosDeLaInscripcion(['comunaOrigen' => 'GRANEROS'])
    )->assertStatus(422)
        ->assertJsonPath('ok', false)
        ->assertJsonPath('codigo', 'comuna_no_permitida')
        ->assertJsonPath('errores.comunaOrigen', 'La inscripción es solo para personas que no viven en Graneros.');

    expect(PruebaDeFerias::repo()->inscripciones)->toBe([]);
    Notification::assertNotSentOnDemand(ConfirmarInscripcion::class);
});

it('devuelve validacion para comuna ausente o inexistente', function () {
    $datos = PruebaDeFerias::datosDeLaInscripcion();
    unset($datos['comunaOrigen']);

    PruebaDeFerias::enviarLaInscripcion($datos)
        ->assertStatus(422)
        ->assertJsonPath('codigo', 'validacion')
        ->assertJsonPath('errores.comunaOrigen', 'Indica la comuna donde vives.');

    PruebaDeFerias::enviarLaInscripcion(
        PruebaDeFerias::datosDeLaInscripcion(['comunaOrigen' => 'Springfield'])
    )->assertStatus(422)
        ->assertJsonPath('codigo', 'validacion')
        ->assertJsonPath('errores.comunaOrigen', 'Elige tu comuna de la lista.');

    expect(PruebaDeFerias::repo()->inscripciones)->toBe([]);
});

it('mantiene comuna_no_permitida cuando existen otros errores', function () {
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion([
        'comunaOrigen' => 'Graneros',
        'telefono' => '123',
    ]))->assertStatus(422)
        ->assertJsonPath('codigo', 'comuna_no_permitida')
        ->assertJsonPath('errores.telefono', 'Teléfono inválido. Usa un celular: 9 1234 5678.');
});
```

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros 3 \
'bash tools/dev/test-aislado.sh forasteros tests/Feature/Ferias tests/Unit/Ferias'
```

Salida esperada: `229 passed, 7 skipped, 0 failures`.

Comprobación adicional:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros 3 \
'if grep -rn "'\''direccion'\'' => '\''Calle 1'\''" tests; then exit 1; else echo SIN_DIRECCION_CALLE_1; fi'
```

Salida esperada:

```text
SIN_DIRECCION_CALLE_1
```

Criterios:

- Graneros devuelve HTTP 422 y `codigo: comuna_no_permitida`.
- Comunas ausentes o desconocidas devuelven `codigo: validacion`.
- La procedencia enviada por el cliente nunca controla la categoría.
- La dirección enviada por el cliente nunca se persiste.
- La agenda ignora la procedencia del cliente.

## Tarea 4: corregir el docblock exacto de `UsuarioOperativo` [REPETIDO]

Archivo exacto a modificar:

- `app/Ferias/UsuarioOperativo.php`

No modificar ningún otro archivo de aplicación ni prueba.

El criterio anterior de hacer `git diff --quiet 742987a -- app/Ferias/UsuarioOperativo.php` es imposible: `742987a` contiene el docblock antiguo `@param list<string>`, mientras que PHPStan exige el variádico `string ...$roles` y la revisión exige además el orden exacto. Se sustituye por una comparación literal contra el bloque aprobado.

Pasos:

1. Confirmar el estado actual:

```bash
sed -n '94,102p' app/Ferias/UsuarioOperativo.php
```

2. Aplicar exactamente este cambio:

```diff
     /**
-     * @param  string  ...$roles
-     *
-     * Roles permitidos.
+     * Roles permitidos.
+     *
+     * @param  string  ...$roles
     */
     public function puede(string ...$roles): bool
```

3. Verificar carácter por carácter:

```bash
sed -n '94,99p' app/Ferias/UsuarioOperativo.php | diff -u - <(printf '%s\n' \
'    /**' \
'     * Roles permitidos.' \
'     *' \
'     * @param  string  ...$roles' \
'     */' \
'    public function puede(string ...$roles): bool')
```

Salida esperada: ninguna; código `0`.

4. Confirmar que el diff solo contiene el docblock:

```bash
git diff -- app/Ferias/UsuarioOperativo.php
```

Salida esperada: únicamente la sustitución de esas tres líneas por las tres líneas aprobadas.

Test funcional completo ya versionado:

```php
<?php

declare(strict_types=1);

use App\Ferias\UsuarioOperativo;

it('acepta un perfil canónico y conserva UID, tenant y asignaciones', function () {
    $usuario = UsuarioOperativo::desdeFirebase('uid-a', [
        'uid' => 'uid-a',
        'rol' => 'operador',
        'activo' => true,
        'feriasAsignadas' => ['feria-a', 'feria-a'],
        'puedeAutorizar' => false,
        'tenantId' => 'municipio-a',
    ], 'municipio-a');

    expect($usuario)->not->toBeNull()
        ->and($usuario->feriasAsignadas)->toBe(['feria-a'])
        ->and($usuario->puede('operador'))->toBeTrue();
});

it('rechaza UID desalineado, perfil incompleto y tenant distinto', function (array $documento, ?string $tenant) {
    expect(UsuarioOperativo::desdeFirebase('uid-a', $documento, $tenant))->toBeNull();
})->with([
    [['uid' => 'uid-b', 'rol' => 'admin', 'activo' => true], null],
    [['uid' => 'uid-a', 'rol' => 'admin'], null],
    [['uid' => 'uid-a', 'rol' => 'admin', 'activo' => true, 'tenantId' => 'municipio-b'], 'municipio-a'],
]);

it('no autoriza un usuario inactivo aunque tenga el rol configurado', function () {
    $usuario = UsuarioOperativo::desdeFirebase('uid-a', [
        'uid' => 'uid-a',
        'rol' => 'admin',
        'activo' => false,
    ]);

    expect($usuario)->not->toBeNull()
        ->and($usuario->puede('admin'))->toBeFalse();
});
```

Verificación de formato:

```bash
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD":/app -w /app --entrypoint "" \
  ferias-api-graneros-app ./vendor/bin/pint --test app/Ferias/UsuarioOperativo.php
```

Salida esperada:

```text
PASS ... 1 file
```

Verificación funcional:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros 4 \
'bash tools/dev/test-aislado.sh forasteros tests/Unit/Ferias/UsuarioOperativoTest.php'
```

Salida esperada: `5 passed`.

Criterios:

- El bloque coincide exactamente con el formato aprobado.
- PHPStan acepta `@param string ...$roles`.
- Pint no modifica el bloque.
- El único diff de aplicación está en `app/Ferias/UsuarioOperativo.php` y solo afecta al docblock.
- No usar `@param list<string>`, `ignoreErrors` ni modificar `phpstan.neon`.

## Tarea 5: regenerar la evidencia final

Único archivo generado permitido:

- `.superpowers/minimax/api-forasteros/verificacion.txt`

No modificar archivos de aplicación.

Registrar el HEAD explícitamente:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'printf "HEAD=%s\n" "$(git rev-parse --short HEAD)"'
```

Salida esperada:

```text
HEAD=9f66b8d
```

Suite final:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'bash tools/dev/test-aislado.sh forasteros tests/Feature/Ferias tests/Unit/Ferias tests/Feature/Sanctum'
```

Salida esperada: `0 failures`.

Igualdad byte a byte:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'front=/home/cesar/Dev/muni/.worktrees/vp-form-forasteros-20261106/app/src/data/comunas-chile.json; cmp -s resources/data/comunas-chile.json "$front" && echo JSON_BYTE_A_BYTE_OK'
```

Salida esperada:

```text
JSON_BYTE_A_BYTE_OK
```

Huellas:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'front=/home/cesar/Dev/muni/.worktrees/vp-form-forasteros-20261106/app/src/data/comunas-chile.json; php -r '"'"'$a=json_decode(file_get_contents("resources/data/comunas-chile.json"),true,flags:JSON_THROW_ON_ERROR);$f=json_decode(file_get_contents(getenv("FRONT")),true,flags:JSON_THROW_ON_ERROR);foreach(["api"=>$a,"front"=>$f] as $n=>$d){$l=array_map(static fn(array $c):string=>$c["cut"]."|".$c["nombre"],$d["comunas"]);echo $n."=".hash("sha256",implode("\n",$l)).PHP_EOL;}'"'"''
```

Ejecutar definiendo `FRONT` únicamente como ruta del archivo, sin imprimir ningún valor sensible. Salida esperada:

```text
api=bfa7eee16047f87c686a95e1a904039ce9cfb132a979155d986b498921cbbde4
front=bfa7eee16047f87c686a95e1a904039ce9cfb132a979155d986b498921cbbde4
```

PHP:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'imagen=$(docker inspect ferias-api-graneros-app-frankenphp --format "{{.Config.Image}}"); docker run --rm --entrypoint php "$imagen" -v'
```

Salida esperada: `PHP 8.5.x`.

PHPStan completo:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'imagen=$(docker inspect ferias-api-graneros-app-frankenphp --format "{{.Config.Image}}"); docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/var/www/html -v /home/cesar/Dev/muni/ferias-api-graneros/vendor:/var/www/html/vendor:ro -w /var/www/html --entrypoint php "$imagen" -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G'
```

Salida esperada:

```text
[OK] No errors
```

Pint:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'bash tools/dev/test-aislado.sh forasteros --pint'
```

Salida esperada: ningún archivo pendiente de formato.

Pruebas de seguridad:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'red-team-fuzzer .'
```

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'universal-pattern-detector --with-semgrep .'
```

Salida esperada: ningún hallazgo alto en el diff.

Test completo de evidencia:

```bash
set -euo pipefail

head_actual="$(git rev-parse --short HEAD)"
grep -Fx "HEAD=$head_actual" .superpowers/minimax/api-forasteros/verificacion.txt
grep -Fx "JSON_BYTE_A_BYTE_OK" .superpowers/minimax/api-forasteros/verificacion.txt
grep -F "api=bfa7eee16047f87c686a95e1a904039ce9cfb132a979155d986b498921cbbde4" .superpowers/minimax/api-forasteros/verificacion.txt
grep -F "front=bfa7eee16047f87c686a95e1a904039ce9cfb132a979155d986b498921cbbde4" .superpowers/minimax/api-forasteros/verificacion.txt
test -z "$(git status --short)"
```

Salida esperada: ninguna; código `0`.

Criterios:

- Suite final verde.
- PHP 8.5.x confirmado antes de PHPStan.
- PHPStan completo sin errores.
- Pint sin cambios pendientes.
- JSON idéntico byte a byte.
- Ambas huellas coinciden.
- La evidencia contiene `HEAD=9f66b8d`.
- `git status --short` vacío.
- No se modifican archivos fuera del docblock y la evidencia ignorada.

## Cambios al plan

- Se corrige la tarea repetida para exigir el orden exacto aprobado:

```php
/**
 * Roles permitidos.
 *
 * @param  string  ...$roles
 */
```

- Se elimina el criterio imposible `git diff --quiet 742987a -- app/Ferias/UsuarioOperativo.php`, porque la base contiene un docblock distinto.
- Se sustituye por una comparación literal contra el bloque aprobado y una comprobación de que el diff solo afecta al docblock.
- Se añade explícitamente la línea `HEAD=$(git rev-parse --short HEAD)` a la evidencia final.
- Se conservan sin cambios las tareas funcionales ya cumplidas y sus criterios.

## Fuera de alcance

- Formulario y panel del frontend.
- Migraciones o reescritura de inscripciones existentes.
- Catálogo `tiposProcedencia` y matriz de precios.
- Aviso de privacidad.
- Rutas operativas del panel.
- Geocodificación, Google Maps y `app/Support/Geocoder.php`.
- Refactorización de métodos extensos del controlador.
- Cambios en `UsuarioOperativo.php` distintos del docblock indicado.
- Archivos de credenciales, variables sensibles, llaves, certificados o secretos.
- `.env` y archivos sops.
- Push, merge, despliegue y configuración de Coolify.

PLAN_LISTO
# Plan: inscripción pública solo para personas fuera de Graneros

## Diagnóstico

- `sesion` no está instalado. Git confirma worktree limpio en `feature/claude-api-forasteros-20261106`.
- El proyecto usa PHP `^8.5`, Laravel `^13.0`, Pest `^4.7` y PHPStan nivel 8 (`composer.json:15-22,35-49`, `phpstan.neon:4-21`).
- Las tareas funcionales 1–3 ya están implementadas:
  - Lista oficial y normalización: `app/Ferias/ComunasChile.php:29-34,106-154,191-230`.
  - Validación de comuna y procedencia: `app/Ferias/NormalizadorInscripcion.php:141-160`.
  - Endpoint público: `routes/ferias.php:102-104`.
  - Respuesta `comuna_no_permitida`: `app/Http/Controllers/Ferias/InscripcionController.php:175-190`.
  - Escritura Firestore sin cambios contractuales: `app/Ferias/Firebase/FirestoreRest.php:274-286`.
- `resources/data/comunas-chile.json:1-5` contiene 346 comunas. `tests/Unit/Ferias/ComunasChileTest.php:70-95` ya verifica igualdad byte a byte y huella semántica con el frontend.
- `tests/Feature/Ferias/InscripcionForasterosApiTest.php:26-92` ya cubre comuna oficial, Graneros, campos ignorados, dirección y errores.
- El único defecto pendiente está en `app/Ferias/UsuarioOperativo.php:94-102`. Actualmente el docblock está así:

```php
    /**
     * @param  string  ...$roles
     *
     * Roles permitidos.
     */
```

Debe quedar exactamente en el orden exigido por la revisión:

```php
    /**
     * Roles permitidos.
     *
     * @param  string  ...$roles
     */
```

- `.superpowers/minimax/api-forasteros/verificacion.txt:1-8` registra una verificación fallida histórica y `:984-986` no contiene el HEAD exigido. La evidencia final debe registrar `HEAD=9f66b8d`, obtenido mediante `git rev-parse --short HEAD`.

## Patrones de diseño (Refactoring Guru)

**No**. La solución pendiente es una corrección literal de documentación y regeneración de evidencia; no introduce comportamiento, variación algorítmica ni una colaboración entre objetos que justifique un patrón.

## Tarea 1: conservar la lista oficial de comunas

Estado: cumplida. No modificar:

- `resources/data/comunas-chile.json`
- `app/Ferias/ComunasChile.php`
- `tests/Unit/Ferias/ComunasChileTest.php`

Contrato obligatorio:

```php
public const CUT_GRANEROS = '06106';

public static function todas(): array;
public static function metadatos(): array;
public static function normalizar(string $texto): string;
public static function buscar(string $texto): ?array;
public static function esGraneros(array $comuna): bool;
public static function huella(): string;
```

Fragmentos críticos:

```php
$texto = mb_strtolower(trim(Str::ascii($texto)));
$texto = preg_replace('/\s+/u', ' ', $texto) ?? $texto;
```

```php
return hash('sha256', implode("\n", $lineas));
```

Test completo ya versionado:

```php
<?php

use App\Ferias\ComunasChile;

it('trae las 346 comunas oficiales con CUT y nombre únicos, ordenadas por CUT', function () {
    $todas = ComunasChile::todas();

    expect($todas)->toHaveCount(346);

    $cuts = array_column($todas, 'cut');
    $nombres = array_map(fn (array $c): string => ComunasChile::normalizar($c['nombre']), $todas);

    expect(array_unique($cuts))->toHaveCount(346)
        ->and(array_unique($nombres))->toHaveCount(346);

    foreach ($todas as $comuna) {
        expect(array_keys($comuna))->toBe(['cut', 'nombre'])
            ->and($comuna['cut'])->toMatch('/^\d{5}$/')
            ->and(trim($comuna['nombre']))->toBe($comuna['nombre'])
            ->and($comuna['nombre'])->not->toBe('');
    }

    $ordenados = $cuts;
    sort($ordenados, SORT_STRING);

    expect($cuts)->toBe($ordenados);
});

it('Graneros es la comuna 06106 y Doñihue la 06105', function () {
    expect(ComunasChile::buscar('Graneros'))->toBe(['cut' => '06106', 'nombre' => 'Graneros'])
        ->and(ComunasChile::buscar('Doñihue'))->toBe(['cut' => '06105', 'nombre' => 'Doñihue'])
        ->and(ComunasChile::buscar('Rancagua'))->toBe(['cut' => '06101', 'nombre' => 'Rancagua']);
});

it('busca sin tildes, sin mayúsculas y con espacios de más', function () {
    expect(ComunasChile::buscar('  GRANEROS '))->toBe(['cut' => '06106', 'nombre' => 'Graneros'])
        ->and(ComunasChile::buscar('nunoa'))->toBe(['cut' => '13120', 'nombre' => 'Ñuñoa'])
        ->and(ComunasChile::buscar('ÑUÑOA'))->toBe(['cut' => '13120', 'nombre' => 'Ñuñoa'])
        ->and(ComunasChile::buscar('donihue'))->toBe(['cut' => '06105', 'nombre' => 'Doñihue'])
        ->and(ComunasChile::normalizar('  San   José de  Maipo '))->toBe('san jose de maipo');
});

it('lo que no es una comuna no se encuentra', function () {
    expect(ComunasChile::buscar(''))->toBeNull()
        ->and(ComunasChile::buscar('   '))->toBeNull()
        ->and(ComunasChile::buscar('Springfield'))->toBeNull()
        ->and(ComunasChile::buscar('Granero'))->toBeNull();
});

it('esGraneros solo es verdadero para el CUT 06106', function () {
    expect(ComunasChile::esGraneros(['cut' => '06106', 'nombre' => 'Graneros']))->toBeTrue()
        ->and(ComunasChile::esGraneros(['cut' => '06101', 'nombre' => 'Rancagua']))->toBeFalse();
});

it('declara la fuente oficial', function () {
    $meta = ComunasChile::metadatos();

    expect($meta['fuente'])->toContain('SUBDERE')
        ->and($meta['url'])->toStartWith('https://')
        ->and($meta['obtenidoEn'])->toMatch('/^\d{4}-\d{2}-\d{2}$/');
});

it('la huella es sha256 de las líneas cut|nombre', function () {
    $lineas = array_map(fn (array $c): string => $c['cut'].'|'.$c['nombre'], ComunasChile::todas());

    expect(ComunasChile::huella())->toBe(hash('sha256', implode("\n", $lineas)))
        ->and(ComunasChile::huella())->toMatch('/^[0-9a-f]{64}$/');
});

it('el front tiene exactamente la misma lista', function () {
    $ruta = (string) getenv('COMUNAS_CONTRATO_PAR');
    $bytesFront = is_file($ruta) ? file_get_contents($ruta) : false;
    $bytesApi = file_get_contents(__DIR__.'/../../../resources/data/comunas-chile.json');

    expect($bytesFront)->toBeString()
        ->and($bytesApi)->toBeString()
        ->and($bytesFront)->toBe($bytesApi);

    $par = json_decode((string) $bytesFront, true, flags: JSON_THROW_ON_ERROR);
    $lineas = array_map(fn (array $c): string => $c['cut'].'|'.$c['nombre'], $par['comunas']);

    expect(hash('sha256', implode("\n", $lineas)))->toBe(ComunasChile::huella());
})->skip(getenv('COMUNAS_CONTRATO_PAR') === false || getenv('COMUNAS_CONTRATO_PAR') === '', 'sin COMUNAS_CONTRATO_PAR');
```

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros 1 \
'bash tools/dev/test-aislado.sh forasteros tests/Unit/Ferias/ComunasChileTest.php'
```

Salida esperada: `7 passed, 1 skipped`.

Contrato frontend:

```bash
CONTRATO=/home/cesar/Dev/muni/.worktrees/vp-form-forasteros-20261106/app/src/data/comunas-chile.json \
bash /tmp/cut-tools/test-contrato.sh forasteros_contrato tests/Unit/Ferias/ComunasChileTest.php
```

Salida esperada: `8 passed`.

Criterios:

- 346 comunas.
- CUT y nombres únicos.
- Graneros `06106`, Doñihue `06105`, Rancagua `06101`, Ñuñoa `13120`.
- JSON API y frontend idénticos byte a byte.
- No copiar datos ni modificar el catálogo.

## Tarea 2: conservar la validación de comuna y procedencia fija

Estado: cumplida. No modificar:

- `app/Ferias/NormalizadorInscripcion.php`
- `tests/Unit/Ferias/NormalizadorInscripcionTest.php`

Fragmento crítico obligatorio:

```php
$comunaTexto = self::recortar(self::texto($datos, 'comunaOrigen'), self::LARGO_COMUNA);
$comuna = $comunaTexto === '' ? null : ComunasChile::buscar($comunaTexto);

if ($comunaTexto === '') {
    $errores['comunaOrigen'] = self::MENSAJE_COMUNA_FALTA;
} elseif ($comuna === null) {
    $errores['comunaOrigen'] = self::MENSAJE_COMUNA_DESCONOCIDA;
} elseif (ComunasChile::esGraneros($comuna)) {
    $errores['comunaOrigen'] = self::MENSAJE_COMUNA_NO_PERMITIDA;
} else {
    $doc['comunaOrigen'] = $comuna['nombre'];
}

$doc['tipoProcedencia'] = self::PROCEDENCIA_FORASTERO;
```

Constantes obligatorias:

```php
public const PROCEDENCIA_FORASTERO = 'Otra Comuna';
public const MENSAJE_COMUNA_FALTA = 'Indica la comuna donde vives.';
public const MENSAJE_COMUNA_DESCONOCIDA = 'Elige tu comuna de la lista.';
public const MENSAJE_COMUNA_NO_PERMITIDA = 'La inscripción es solo para personas que no viven en Graneros.';
```

Test completo ya versionado:

```php
<?php

use App\Ferias\NormalizadorInscripcion;

$base = [
    'nombrePersona' => '  Ana Prueba Soto ',
    'rut' => '12.345.678-5',
    'telefono' => '9 1234 5678',
    'email' => ' Ana@Correo.CL ',
    'edad' => '34',
    'genero' => 'Femenino',
    'giro' => 'Repostería',
    'comunaOrigen' => ' rancagua ',
    'consentimiento' => true,
];

it('normaliza a un doc listo para Firestore', function () use ($base) {
    [$doc, $errores] = NormalizadorInscripcion::procesar($base);

    expect($errores)->toBe([])
        ->and($doc)->toBe([
            'nombrePersona' => 'Ana Prueba Soto',
            'rut' => '12.345.678-5',
            'rutId' => '123456785',
            'telefono' => '+56 9 1234 5678',
            'email' => 'ana@correo.cl',
            'edad' => 34,
            'genero' => 'Femenino',
            'giro' => 'Repostería',
            'comunaOrigen' => 'Rancagua',
            'tipoProcedencia' => 'Otra Comuna',
            'consentimiento' => true,
            'consentimientoVersion' => 'v1',
            'estado' => 'pendiente',
        ]);
});

it('guarda el nombre oficial aunque venga sin tildes', function () use ($base) {
    [$doc] = NormalizadorInscripcion::procesar([
        ...$base,
        'comunaOrigen' => 'NUNOA',
        'edad' => '',
        'genero' => '',
    ]);

    expect($doc)->toHaveKey('comunaOrigen', 'Ñuñoa')
        ->and($doc)->not->toHaveKeys(['direccion', 'edad', 'genero']);
});

it('ignora Local, dirección y categorías del cliente', function () use ($base) {
    [$doc, $errores] = NormalizadorInscripcion::procesar([
        ...$base,
        'tipoProcedencia' => 'Local',
        'direccion' => 'Calle 1 #23',
        'residencia' => 'Residentes Compañía',
        'categoriaCliente' => 'Residentes Graneros',
        'categoria' => 'Local',
    ], ['tiposProcedencia' => ['Local']]);

    expect($errores)->toBe([])
        ->and($doc['tipoProcedencia'])->toBe('Otra Comuna')
        ->and($doc)->not->toHaveKeys(['direccion', 'residencia', 'categoriaCliente', 'categoria']);
});

it('rechaza comuna ausente, desconocida y Graneros', function () use ($base) {
    foreach ([null, 'Springfield', 'Graneros'] as $comuna) {
        $datos = $base;

        if ($comuna === null) {
            unset($datos['comunaOrigen']);
        } else {
            $datos['comunaOrigen'] = $comuna;
        }

        [$doc, $errores] = NormalizadorInscripcion::procesar($datos);

        expect($doc)->toBeNull()
            ->and($errores)->toHaveKey('comunaOrigen');
    }
});

it('mantiene errores y descarta campos desconocidos', function () use ($base) {
    [$doc, $errores] = NormalizadorInscripcion::procesar([
        ...$base,
        'nombrePersona' => 'A',
        'rut' => '12.345.678-9',
        'telefono' => '123',
        'email' => 'x',
        'edad' => '15',
        'giro' => '',
        'consentimiento' => false,
        'estado' => 'asignado',
        'rol' => 'admin',
    ]);

    expect($doc)->toBeNull()
        ->and($errores)->toHaveKeys([
            'nombrePersona', 'rut', 'telefono', 'email',
            'edad', 'giro', 'consentimiento',
        ]);
});
```

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros 2 \
'bash tools/dev/test-aislado.sh forasteros tests/Unit/Ferias/NormalizadorInscripcionTest.php tests/Unit/Ferias/ComunasChileTest.php'
```

Salida esperada: `17 passed, 1 skipped`.

Criterios:

- `comunaOrigen` es obligatorio.
- Se guarda solo el nombre oficial.
- Graneros siempre se rechaza.
- `tipoProcedencia` siempre es `Otra Comuna`.
- Dirección, residencia y categorías del cliente nunca se guardan.
- La agenda de pagos continúa recibiendo `$feria`.

## Tarea 3: conservar el contrato HTTP y las pruebas de inscripción

Estado: cumplida. No modificar:

- `routes/ferias.php`
- `app/Http/Controllers/Ferias/InscripcionController.php`
- `tests/Feature/Ferias/InscripcionForasterosApiTest.php`
- `tests/Support/PruebaDeFerias.php`
- `tests/Feature/Ferias/AgendaInscripcionApiTest.php`
- `tests/Feature/Ferias/InscripcionesApiTest.php`
- `tests/Feature/Ferias/HuellaDelAvisoTest.php`
- `tests/Feature/Ferias/SoloCuerpoJsonTest.php`
- `tests/Feature/Ferias/RepositorioFirestoreTest.php`

Fragmento obligatorio:

```php
if ($doc === null) {
    $this->registrar('rechazada', 'validacion', $feriaId);

    $codigo = ($errores['comunaOrigen'] ?? null) === NormalizadorInscripcion::MENSAJE_COMUNA_NO_PERMITIDA
        ? 'comuna_no_permitida'
        : 'validacion';

    return response()->json([
        'ok' => false,
        'codigo' => $codigo,
        'errores' => $errores,
    ], 422);
}
```

Test completo ya versionado:

```php
<?php

use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorAppCheck;
use App\Notifications\ConfirmarInscripcion;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\AppCheckFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;
use Tests\Support\PruebaDeFerias;

beforeEach(function () {
    Cache::flush();

    $repo = new RepositorioFeriasEnMemoria;
    $repo->definirFeria('f1', [
        'activa' => true,
        'tiposProcedencia' => [
            'Residentes Compañía',
            'Residentes Graneros',
            'Otra Comuna',
            'Local',
        ],
    ]);
    $repo->espejos = [
        'f1' => ['nombre' => 'Feria 1', 'abierta' => true, 'rubros' => []],
    ];

    app()->instance(RepositorioFerias::class, $repo);
    app()->instance(VerificadorAppCheck::class, new AppCheckFalso(validos: ['token-ok']));
    Notification::fake();
});

it('normaliza una inscripción forastera y fija la categoría', function () {
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion([
        'comunaOrigen' => 'nunoa',
        'tipoProcedencia' => 'Residentes Graneros',
        'residencia' => 'Residentes Compañía',
        'categoriaCliente' => 'Residentes Graneros',
        'direccion' => 'Calle 2',
    ]))->assertCreated()->assertJsonPath('ok', true);

    $doc = array_values(PruebaDeFerias::repo()->inscripciones['f1'])[0];

    expect($doc['comunaOrigen'])->toBe('Ñuñoa')
        ->and($doc['tipoProcedencia'])->toBe('Otra Comuna')
        ->and($doc)->not->toHaveKeys(['residencia', 'categoriaCliente', 'direccion']);
});

it('acepta Local sin guardar dirección ni procedencia del cliente', function () {
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion([
        'comunaOrigen' => 'nunoa',
        'tipoProcedencia' => 'Local',
        'direccion' => 'Calle 1 #23',
    ]))->assertCreated()
        ->assertJsonPath('ok', true)
        ->assertJsonMissingPath('direccion');

    $doc = array_values(PruebaDeFerias::repo()->inscripciones['f1'])[0];

    expect($doc['tipoProcedencia'])->toBe('Otra Comuna')
        ->and($doc)->not->toHaveKey('direccion');
});

it('devuelve comuna_no_permitida para Graneros sin escribir ni notificar', function () {
    PruebaDeFerias::enviarLaInscripcion(
        PruebaDeFerias::datosDeLaInscripcion(['comunaOrigen' => 'GRANEROS'])
    )->assertStatus(422)
        ->assertJsonPath('ok', false)
        ->assertJsonPath('codigo', 'comuna_no_permitida')
        ->assertJsonPath('errores.comunaOrigen', 'La inscripción es solo para personas que no viven en Graneros.');

    expect(PruebaDeFerias::repo()->inscripciones)->toBe([]);
    Notification::assertNotSentOnDemand(ConfirmarInscripcion::class);
});

it('devuelve validacion para comuna ausente o inexistente', function () {
    $datos = PruebaDeFerias::datosDeLaInscripcion();
    unset($datos['comunaOrigen']);

    PruebaDeFerias::enviarLaInscripcion($datos)
        ->assertStatus(422)
        ->assertJsonPath('codigo', 'validacion')
        ->assertJsonPath('errores.comunaOrigen', 'Indica la comuna donde vives.');

    PruebaDeFerias::enviarLaInscripcion(
        PruebaDeFerias::datosDeLaInscripcion(['comunaOrigen' => 'Springfield'])
    )->assertStatus(422)
        ->assertJsonPath('codigo', 'validacion')
        ->assertJsonPath('errores.comunaOrigen', 'Elige tu comuna de la lista.');

    expect(PruebaDeFerias::repo()->inscripciones)->toBe([]);
});

it('mantiene comuna_no_permitida cuando existen otros errores', function () {
    PruebaDeFerias::enviarLaInscripcion(PruebaDeFerias::datosDeLaInscripcion([
        'comunaOrigen' => 'Graneros',
        'telefono' => '123',
    ]))->assertStatus(422)
        ->assertJsonPath('codigo', 'comuna_no_permitida')
        ->assertJsonPath('errores.telefono', 'Teléfono inválido. Usa un celular: 9 1234 5678.');
});
```

Verificación:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros 3 \
'bash tools/dev/test-aislado.sh forasteros tests/Feature/Ferias tests/Unit/Ferias'
```

Salida esperada: `229 passed, 7 skipped, 0 failures`.

Comprobación adicional:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros 3 \
'if grep -rn "'\''direccion'\'' => '\''Calle 1'\''" tests; then exit 1; else echo SIN_DIRECCION_CALLE_1; fi'
```

Salida esperada:

```text
SIN_DIRECCION_CALLE_1
```

Criterios:

- Graneros devuelve HTTP 422 y `codigo: comuna_no_permitida`.
- Comunas ausentes o desconocidas devuelven `codigo: validacion`.
- La procedencia enviada por el cliente nunca controla la categoría.
- La dirección enviada por el cliente nunca se persiste.
- La agenda ignora la procedencia del cliente.

## Tarea 4: corregir el docblock exacto de `UsuarioOperativo` [REPETIDO]

Archivo exacto a modificar:

- `app/Ferias/UsuarioOperativo.php`

No modificar ningún otro archivo de aplicación ni prueba.

El criterio anterior de hacer `git diff --quiet 742987a -- app/Ferias/UsuarioOperativo.php` es imposible: `742987a` contiene el docblock antiguo `@param list<string>`, mientras que PHPStan exige el variádico `string ...$roles` y la revisión exige además el orden exacto. Se sustituye por una comparación literal contra el bloque aprobado.

Pasos:

1. Confirmar el estado actual:

```bash
sed -n '94,102p' app/Ferias/UsuarioOperativo.php
```

2. Aplicar exactamente este cambio:

```diff
     /**
-     * @param  string  ...$roles
-     *
-     * Roles permitidos.
+     * Roles permitidos.
+     *
+     * @param  string  ...$roles
     */
     public function puede(string ...$roles): bool
```

3. Verificar carácter por carácter:

```bash
sed -n '94,99p' app/Ferias/UsuarioOperativo.php | diff -u - <(printf '%s\n' \
'    /**' \
'     * Roles permitidos.' \
'     *' \
'     * @param  string  ...$roles' \
'     */' \
'    public function puede(string ...$roles): bool')
```

Salida esperada: ninguna; código `0`.

4. Confirmar que el diff solo contiene el docblock:

```bash
git diff -- app/Ferias/UsuarioOperativo.php
```

Salida esperada: únicamente la sustitución de esas tres líneas por las tres líneas aprobadas.

Test funcional completo ya versionado:

```php
<?php

declare(strict_types=1);

use App\Ferias\UsuarioOperativo;

it('acepta un perfil canónico y conserva UID, tenant y asignaciones', function () {
    $usuario = UsuarioOperativo::desdeFirebase('uid-a', [
        'uid' => 'uid-a',
        'rol' => 'operador',
        'activo' => true,
        'feriasAsignadas' => ['feria-a', 'feria-a'],
        'puedeAutorizar' => false,
        'tenantId' => 'municipio-a',
    ], 'municipio-a');

    expect($usuario)->not->toBeNull()
        ->and($usuario->feriasAsignadas)->toBe(['feria-a'])
        ->and($usuario->puede('operador'))->toBeTrue();
});

it('rechaza UID desalineado, perfil incompleto y tenant distinto', function (array $documento, ?string $tenant) {
    expect(UsuarioOperativo::desdeFirebase('uid-a', $documento, $tenant))->toBeNull();
})->with([
    [['uid' => 'uid-b', 'rol' => 'admin', 'activo' => true], null],
    [['uid' => 'uid-a', 'rol' => 'admin'], null],
    [['uid' => 'uid-a', 'rol' => 'admin', 'activo' => true, 'tenantId' => 'municipio-b'], 'municipio-a'],
]);

it('no autoriza un usuario inactivo aunque tenga el rol configurado', function () {
    $usuario = UsuarioOperativo::desdeFirebase('uid-a', [
        'uid' => 'uid-a',
        'rol' => 'admin',
        'activo' => false,
    ]);

    expect($usuario)->not->toBeNull()
        ->and($usuario->puede('admin'))->toBeFalse();
});
```

Verificación de formato:

```bash
docker run --rm --user "$(id -u):$(id -g)" \
  -v "$PWD":/app -w /app --entrypoint "" \
  ferias-api-graneros-app ./vendor/bin/pint --test app/Ferias/UsuarioOperativo.php
```

Salida esperada:

```text
PASS ... 1 file
```

Verificación funcional:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros 4 \
'bash tools/dev/test-aislado.sh forasteros tests/Unit/Ferias/UsuarioOperativoTest.php'
```

Salida esperada: `5 passed`.

Criterios:

- El bloque coincide exactamente con el formato aprobado.
- PHPStan acepta `@param string ...$roles`.
- Pint no modifica el bloque.
- El único diff de aplicación está en `app/Ferias/UsuarioOperativo.php` y solo afecta al docblock.
- No usar `@param list<string>`, `ignoreErrors` ni modificar `phpstan.neon`.

## Tarea 5: regenerar la evidencia final

Único archivo generado permitido:

- `.superpowers/minimax/api-forasteros/verificacion.txt`

No modificar archivos de aplicación.

Registrar el HEAD explícitamente:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'printf "HEAD=%s\n" "$(git rev-parse --short HEAD)"'
```

Salida esperada:

```text
HEAD=9f66b8d
```

Suite final:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'bash tools/dev/test-aislado.sh forasteros tests/Feature/Ferias tests/Unit/Ferias tests/Feature/Sanctum'
```

Salida esperada: `0 failures`.

Igualdad byte a byte:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'front=/home/cesar/Dev/muni/.worktrees/vp-form-forasteros-20261106/app/src/data/comunas-chile.json; cmp -s resources/data/comunas-chile.json "$front" && echo JSON_BYTE_A_BYTE_OK'
```

Salida esperada:

```text
JSON_BYTE_A_BYTE_OK
```

Huellas:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'front=/home/cesar/Dev/muni/.worktrees/vp-form-forasteros-20261106/app/src/data/comunas-chile.json; php -r '"'"'$a=json_decode(file_get_contents("resources/data/comunas-chile.json"),true,flags:JSON_THROW_ON_ERROR);$f=json_decode(file_get_contents(getenv("FRONT")),true,flags:JSON_THROW_ON_ERROR);foreach(["api"=>$a,"front"=>$f] as $n=>$d){$l=array_map(static fn(array $c):string=>$c["cut"]."|".$c["nombre"],$d["comunas"]);echo $n."=".hash("sha256",implode("\n",$l)).PHP_EOL;}'"'"''
```

Ejecutar definiendo `FRONT` únicamente como ruta del archivo, sin imprimir ningún valor sensible. Salida esperada:

```text
api=bfa7eee16047f87c686a95e1a904039ce9cfb132a979155d986b498921cbbde4
front=bfa7eee16047f87c686a95e1a904039ce9cfb132a979155d986b498921cbbde4
```

PHP:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'imagen=$(docker inspect ferias-api-graneros-app-frankenphp --format "{{.Config.Image}}"); docker run --rm --entrypoint php "$imagen" -v'
```

Salida esperada: `PHP 8.5.x`.

PHPStan completo:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'imagen=$(docker inspect ferias-api-graneros-app-frankenphp --format "{{.Config.Image}}"); docker run --rm --user "$(id -u):$(id -g)" -v "$PWD":/var/www/html -v /home/cesar/Dev/muni/ferias-api-graneros/vendor:/var/www/html/vendor:ro -w /var/www/html --entrypoint php "$imagen" -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G'
```

Salida esperada:

```text
[OK] No errors
```

Pint:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'bash tools/dev/test-aislado.sh forasteros --pint'
```

Salida esperada: ningún archivo pendiente de formato.

Pruebas de seguridad:

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'red-team-fuzzer .'
```

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-forasteros final \
'universal-pattern-detector --with-semgrep .'
```

Salida esperada: ningún hallazgo alto en el diff.

Test completo de evidencia:

```bash
set -euo pipefail

head_actual="$(git rev-parse --short HEAD)"
grep -Fx "HEAD=$head_actual" .superpowers/minimax/api-forasteros/verificacion.txt
grep -Fx "JSON_BYTE_A_BYTE_OK" .superpowers/minimax/api-forasteros/verificacion.txt
grep -F "api=bfa7eee16047f87c686a95e1a904039ce9cfb132a979155d986b498921cbbde4" .superpowers/minimax/api-forasteros/verificacion.txt
grep -F "front=bfa7eee16047f87c686a95e1a904039ce9cfb132a979155d986b498921cbbde4" .superpowers/minimax/api-forasteros/verificacion.txt
test -z "$(git status --short)"
```

Salida esperada: ninguna; código `0`.

Criterios:

- Suite final verde.
- PHP 8.5.x confirmado antes de PHPStan.
- PHPStan completo sin errores.
- Pint sin cambios pendientes.
- JSON idéntico byte a byte.
- Ambas huellas coinciden.
- La evidencia contiene `HEAD=9f66b8d`.
- `git status --short` vacío.
- No se modifican archivos fuera del docblock y la evidencia ignorada.

## Cambios al plan

- Se corrige la tarea repetida para exigir el orden exacto aprobado:

```php
/**
 * Roles permitidos.
 *
 * @param  string  ...$roles
 */
```

- Se elimina el criterio imposible `git diff --quiet 742987a -- app/Ferias/UsuarioOperativo.php`, porque la base contiene un docblock distinto.
- Se sustituye por una comparación literal contra el bloque aprobado y una comprobación de que el diff solo afecta al docblock.
- Se añade explícitamente la línea `HEAD=$(git rev-parse --short HEAD)` a la evidencia final.
- Se conservan sin cambios las tareas funcionales ya cumplidas y sus criterios.

## Fuera de alcance

- Formulario y panel del frontend.
- Migraciones o reescritura de inscripciones existentes.
- Catálogo `tiposProcedencia` y matriz de precios.
- Aviso de privacidad.
- Rutas operativas del panel.
- Geocodificación, Google Maps y `app/Support/Geocoder.php`.
- Refactorización de métodos extensos del controlador.
- Cambios en `UsuarioOperativo.php` distintos del docblock indicado.
- Archivos de credenciales, variables sensibles, llaves, certificados o secretos.
- `.env` y archivos sops.
- Push, merge, despliegue y configuración de Coolify.

PLAN_LISTO
