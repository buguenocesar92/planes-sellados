# Plan: contrato IR de `scaffold import` (carril 1)

Repo: worktree `/home/cesar/ai-worktrees/hefesto-import`, rama `feature/scaffold-import`.
Diseño completo (LEERLO ANTES DE EMPEZAR): `docs/superpowers/specs/2026-11-26-scaffold-import-design.md`,
secciones 2, 3 y 4. Este carril es la base de otros cuatro que corren después en paralelo: el contrato tiene que
quedar **exacto** al diseño, sin agregar ni quitar propiedades.

## Diagnóstico

- No existe ningún contrato de módulo ni comando `module` (`grep -ri "modulo-ir\|ComandoModule" .` vacío).
- `generador/Consola/Aplicacion.php` registra cada comando con `$this->addCommand(new ComandoX($this))`
  (constructor de la clase); los comandos extienden `Symfony\Component\Console\Command\Command` con
  `#[AsCommand(name:, description:)]` y `declare(strict_types=1)`. Ejemplo corto a imitar:
  `generador/Consola/ComandoExplicar.php`.
- Salida JSON del repo: `json_encode($x, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR)`.
  Errores de uso: `Generador\Consola\ErrorDeUso` → mensaje `<error>✘ …</error>` a **stderr**
  (`$output instanceof ConsoleOutputInterface ? $output->getErrorOutput() : $output`), salida 1 (ver
  `generador/Consola/ComandoNew.php:145-152`).
- Validación existente escrita a mano que junta errores: `generador/Manifiesto/Manifiesto.php:44-118`. El repo
  **no** tiene librería JSON Schema y no se debe agregar ninguna dependencia composer.
- Tests del generador: Pest en `tests/Generador/**` (suite `Generador`), invocan el binario real con
  `Symfony\Component\Process\Process([PHP_BINARY, base_path('bin/scaffold'), ...])` (patrón
  `tests/Generador/Nucleo/InfoYAddTest.php:57-64`). Directorio de presets de prueba por env
  `SCAFFOLD_PRESETS_DIR` (`Aplicacion::registro()`).
- `phpstan.neon` analiza `generador` y **todo** `presets/` a nivel 8. Los tests Pest que se emitan dentro de
  `presets/modulos/*/tests` no son analizables (no hay app): hay que excluirlos.
- Drift lock de referencia: `core-rs/crates/hefesto-bom/tests/contrato_tsp.rs` (nombres de campos y valores de enum
  en ambos sentidos) y `tests/Generador/Nucleo/EsquemaTest.php:16-20`.
- TypeSpec: `schemas/typespec/package.json` fija `@typespec/compiler` `1.18.0`, script `compilar`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un validador con una lista fija de reglas y dos acciones de
  un comando; un `match` sobre la acción y funciones privadas por regla bastan. Menos de tres variantes reales.

## Tarea 1: los dos JSON Schema y el corpus de fixtures

Archivos:
- `schemas/ir/modulo-ir-v1.schema.json` — exactamente la sección 3 del diseño. Draft 2020-12 (`"$schema": "https://json-schema.org/draft/2020-12/schema"`),
  `"$id": "https://hefesto.cl/schemas/modulo-ir-v1.json"`, `$defs` para `module`, `entity`, `field`, `security`,
  `relation`, `state_machine`, `business_rule`, `source`. `additionalProperties: false` en todos. Las reglas
  condicionales van con `allOf` + `if`/`then` dentro de `$defs/field`.
- `schemas/ir/resumen-estructural-v1.schema.json` — exactamente la sección 4 del diseño (`"$id": "https://hefesto.cl/schemas/resumen-estructural-v1.json"`).
  Todas las propiedades del ejemplo son requeridas; `enum_values`, `length`, `precision`, `scale`, `default`,
  `on_delete`, `source.line` admiten `null`.
- `schemas/ir/manifiesto-modulo-v1.schema.json` — el `manifest.json` de un módulo:
  ```json
  {"slug":"veterinaria","version":"1.0.0","ir_sha256":"<64 hex>","generador":"scaffold-import/1",
   "requires_presets":[],"arcop":{"Paciente":{"tutor_rut":{"exportable":true,"erasable":"anonymize"}}},
   "archivos":{"database/migrations/0001_create_vet_pacientes_table.php":"<64 hex>"}}
  ```
  Todas requeridas; `generador` const `"scaffold-import/1"`; claves de `archivos` con patrón
  `^(?!/)(?!.*\.\.)[A-Za-z0-9_./-]+$`; valores `^[0-9a-f]{64}$`.
- `tests/Generador/fixtures/ir/validos/`:
  - `minimo.json`: una entidad `Nota`, tabla `notas`, campos `id` (uuid, primary) y `texto` (text), todo `public`/`plain`,
    sin relaciones, `state_machine: null`, `business_rules: []`, `multi_tenant_key: null`.
  - `veterinaria.json`: el ejemplo de la sección 3.1 del documento de arquitectura
    (`~/Dev/proyectos/arquitectura_migrador_universal_scaffold_import.md`) **completado para que sea válido**:
    `ir_version`, `nullable` y `security` en todos los campos, campo `estado` enum `activo|hospitalizado|alta`,
    campo `tenant_id` uuid, `multi_tenant_key: "tenant_id"`, segunda entidad `AtencionClinica` (tabla
    `vet_atenciones`, campos `id`, `paciente_id` uuid, `tenant_id`, `dosis_mg_por_kg` decimal 8,3, `diagnostico`
    text `health`) con `belongsTo Paciente` por `paciente_id`; la regla `calculo_dosis_mg` con `entity: "AtencionClinica"`
    e `inputs` que existan en esa entidad (mover `peso_kg` o cambiar la expresión para que sea coherente).
  - `multitenant_sin_rls.json`: dos entidades, `belongsToMany` con `pivot_table`, `multi_tenant_key: null`.
- `tests/Generador/fixtures/ir/invalidos/`: un archivo por caso, derivado de `minimo.json` o `veterinaria.json`
  con **un solo** defecto. Mínimo estos (nombre → código esperado):
  `pii_plano.json`→`esquema`, `enum_sin_values.json`→`esquema`, `propiedad_extra.json`→`esquema`,
  `version_mala.json`→`esquema`, `hash_sin_cifrado.json`→`esquema`, `cifrado_unique.json`→`esquema`,
  `ir_version_2.json`→`esquema`, `campo_duplicado.json`→`campo_duplicado`, `sin_primaria.json`→`primaria`,
  `dos_primarias.json`→`primaria`, `entidad_duplicada.json`→`entidad_duplicada`, `tabla_duplicada.json`→`tabla_duplicada`,
  `relacion_destino.json`→`relacion_destino`, `relacion_fk.json`→`relacion_fk`, `decimal_escala.json`→`decimal_escala`,
  `maquina_estado_valor.json`→`maquina_estado`, `maquina_estado_campo.json`→`maquina_estado`, `tenant.json`→`tenant`,
  `regla_entrada.json`→`regla_entrada`, `regla_expresion_funcion.json`→`regla_expresion` (usa `exec(x)`),
  `regla_expresion_parentesis.json`→`regla_expresion`, `regla_expresion_identificador.json`→`regla_expresion`
  (identificador que no está en `inputs`), `headless_pii.json`→`headless_pii`.
- `tests/Generador/fixtures/ir/esperados.json`: `{"<archivo>.json": "<código>", ...}` con **todos** los inválidos.
  Este archivo lo leerá también el validador Python (carril 3): es el contrato de paridad.

Test primero — `tests/Generador/Importador/EsquemasIrTest.php`:

```php
<?php

declare(strict_types=1);

$esquemas = [
    'schemas/ir/modulo-ir-v1.schema.json' => 'https://hefesto.cl/schemas/modulo-ir-v1.json',
    'schemas/ir/resumen-estructural-v1.schema.json' => 'https://hefesto.cl/schemas/resumen-estructural-v1.json',
    'schemas/ir/manifiesto-modulo-v1.schema.json' => 'https://hefesto.cl/schemas/manifiesto-modulo-v1.json',
];

it('cada esquema es JSON 2020-12 con su $id y sin propiedades abiertas en la raíz', function (string $ruta, string $id) {
    $esquema = json_decode((string) file_get_contents(base_path($ruta)), true, flags: JSON_THROW_ON_ERROR);

    expect($esquema['$schema'])->toBe('https://json-schema.org/draft/2020-12/schema')
        ->and($esquema['$id'])->toBe($id)
        ->and($esquema['type'])->toBe('object')
        ->and($esquema['additionalProperties'])->toBeFalse();
})->with(array_map(null, array_keys($esquemas), array_values($esquemas)));

it('el IR declara exactamente las propiedades del diseño', function () {
    $e = json_decode((string) file_get_contents(base_path('schemas/ir/modulo-ir-v1.schema.json')), true, flags: JSON_THROW_ON_ERROR);
    $d = $e['$defs'];

    expect(array_keys($e['properties']))->toEqualCanonicalizing(['$schema', 'ir_version', 'module', 'entities', 'business_rules'])
        ->and(array_keys($d['module']['properties']))->toEqualCanonicalizing(['slug', 'name', 'version', 'source_stack', 'requires_presets', 'multi_tenant_key'])
        ->and(array_keys($d['entity']['properties']))->toEqualCanonicalizing(['name', 'table', 'soft_deletes', 'auditable', 'rls_isolated', 'expose_headless', 'fields', 'relations', 'state_machine', 'source'])
        ->and(array_keys($d['field']['properties']))->toEqualCanonicalizing(['name', 'type', 'nullable', 'security', 'primary', 'unique', 'length', 'precision', 'scale', 'values', 'default'])
        ->and(array_keys($d['security']['properties']))->toEqualCanonicalizing(['classification', 'storage', 'searchable_hash', 'arcop_exportable', 'arcop_erasable'])
        ->and($d['field']['properties']['type']['enum'])->toEqualCanonicalizing(['uuid', 'string', 'text', 'int', 'bigint', 'decimal', 'boolean', 'date', 'datetime', 'enum', 'json', 'rut_cl', 'phone_cl', 'email', 'lat_lng'])
        ->and($d['security']['properties']['classification']['enum'])->toEqualCanonicalizing(['public', 'internal', 'pii_identifier', 'pii_contact', 'pii_sensitive', 'financial', 'health'])
        ->and($d['security']['properties']['arcop_erasable']['enum'])->toEqualCanonicalizing(['purge', 'anonymize', 'retain_legal', 'not_applicable']);
});

it('el corpus tiene un esperado por cada inválido y nada más', function () {
    $esperados = json_decode((string) file_get_contents(base_path('tests/Generador/fixtures/ir/esperados.json')), true, flags: JSON_THROW_ON_ERROR);
    $archivos = array_map('basename', glob(base_path('tests/Generador/fixtures/ir/invalidos/*.json')) ?: []);

    expect(array_keys($esperados))->toEqualCanonicalizing($archivos)
        ->and(count($archivos))->toBeGreaterThanOrEqual(23)
        ->and(glob(base_path('tests/Generador/fixtures/ir/validos/*.json')))->toHaveCount(3);
});
```

Verificación:
`php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/EsquemasIrTest.php` → todo verde.

Criterios: los tres esquemas existen; el corpus cubre todos los códigos de la tabla de la sección 3.

## Tarea 2: espejo TypeSpec y candado de deriva

Archivos:
- `schemas/ir/modulo-ir.tsp` — `namespace Hefesto.ModuloIr;` con un `model` por `$def` (`ModuloIr`, `Module`,
  `Entity`, `Field`, `Security`, `Relation`, `StateMachine`, `Transition`, `BusinessRule`, `Source`) y un `enum` por
  enumeración (`SourceStack`, `FieldType`, `Classification`, `Storage`, `ArcopErasable`, `RelationType`,
  `OnDelete`, `TargetRuntime`). Los nombres de propiedad en snake_case idénticos al JSON Schema; las que tienen
  `$` o `-` en el nombre se escriben entre backticks (`` `$schema`?: string ``); los valores de enum con guion se
  declaran con valor string (`nodejsPrisma: "nodejs-prisma"`). Cabecera de comentario: «Espejo del JSON Schema;
  la fuente de verdad es modulo-ir-v1.schema.json. ContratoIrTspTest compara nombres y valores.»
- `schemas/typespec/package.json`: agregar el script `"compilar:ir": "tsp compile ../ir/modulo-ir.tsp --no-emit"`
  (sin tocar la versión del compilador ni `compilar`). Si `--no-emit` no existe en 1.18.0, usar el mismo
  comando que `compilar` con `../ir/modulo-ir.tsp`.
- `tests/Generador/Importador/ContratoIrTspTest.php`:
  - Lee el `.tsp` con regex: bloques `model (\w+) \{ … \}` y `enum (\w+) \{ … \}`; de cada propiedad toma el
    nombre (sin backticks ni `?`); de cada miembro de enum toma el valor string si tiene `: "x"` o el nombre si no.
  - Lee el JSON Schema y exige, **en los dos sentidos**:
    1. propiedades de la raíz == propiedades de `model ModuloIr`;
    2. para cada par (`module`→`Module`, `entity`→`Entity`, `field`→`Field`, `security`→`Security`,
       `relation`→`Relation`, `state_machine`→`StateMachine`, `business_rule`→`BusinessRule`, `source`→`Source`)
       el mismo conjunto de nombres de propiedad;
    3. para cada enum del esquema (`source_stack`, `field.type`, `classification`, `storage`, `arcop_erasable`,
       `relation.type`, `on_delete`, `target_runtime`) el mismo conjunto de valores que el enum TypeSpec mapeado.
  - Mensaje de falla con el nombre faltante y de qué lado falta (sin `toContain` con mensaje: ver
    `tests/Generador/NingunCandadoUsaToContainConMensajeTest.php`).
  - Un test adicional que muta en memoria el texto del `.tsp` (quita una propiedad) y comprueba que la función de
    comparación devuelve al menos una diferencia (el candado detecta la deriva).

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/ContratoIrTspTest.php` → verde.
2. `cd schemas/typespec && npm ci --no-audit --no-fund && npm run compilar:ir` → salida 0 sin errores de
   compilación.

## Tarea 3: `ValidadorIr` en PHP

Archivos:
- `generador/Importador/Ir/ErrorDeIr.php` — `final class ErrorDeIr extends \RuntimeException`; constructor
  `public function __construct(public readonly array $errores)` con `@param list<array{codigo: string, ruta: string, mensaje: string}> $errores`;
  mensaje = errores unidos por `"\n"` como `"{ruta}: {mensaje} [{codigo}]"`.
- `generador/Importador/Ir/ValidadorIr.php` — `final class ValidadorIr`:
  - `public function errores(mixed $ir): array` → `list<array{codigo,ruta,mensaje}>` (vacía si es válido).
  - `public function validar(mixed $ir): void` → lanza `ErrorDeIr` si hay errores.
  - Primero las reglas del esquema (tipos, requeridos, `additionalProperties`, patrones, enums, rangos y las
    cuatro reglas condicionales) con código `esquema` y `ruta` en JSON Pointer (`/entities/0/fields/2/security/storage`).
    Si hay errores de esquema, **no** corre las semánticas (evita cascadas) y los devuelve.
  - Después los chequeos semánticos de la tabla de la sección 3, con sus códigos exactos.
  - La validación de `regla_expresion`: tokenizador con la regex
    `/\s*(?:(?<num>\d+(?:\.\d+)?)|(?<id>[a-z_][a-z0-9_]*)|(?<op>[-+*\/(),]))/A` sobre toda la expresión; cualquier
    resto no consumido, identificador que no sea `round|min|max|abs` ni esté en `inputs`, o paréntesis
    desbalanceados ⇒ error. Una función solo es válida si va seguida de `(`.
  - Los patrones, enums y límites **se leen** de `schemas/ir/modulo-ir-v1.schema.json` en el constructor
    (`ValidadorIr::desdeArchivo(string $rutaEsquema)` y `ValidadorIr::delScaffold(string $raiz)`), no se copian a
    mano: así un cambio del esquema llega al validador. Las reglas condicionales y semánticas sí van en código.
- `generador/Importador/Ir/ModuloIr.php` — `final class ModuloIr`:
  `public static function desdeArchivo(string $ruta, ValidadorIr $validador): self` (lee, `json_decode` con
  `JSON_THROW_ON_ERROR` → si falla, `ErrorDeIr([['codigo'=>'json','ruta'=>'','mensaje'=>…]])`; valida);
  `public static function desdeArray(array $ir, ValidadorIr $validador): self`;
  `public function slug(): string`, `public function version(): string`, `public function nombre(): string`,
  `public function sourceStack(): string`, `/** @return list<array<string,mixed>> */ public function entidades(): array`,
  `/** @return array<string,mixed> */ public function aArray(): array`.

Test primero — `tests/Generador/Importador/ValidadorIrTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Importador\Ir\ErrorDeIr;
use Generador\Importador\Ir\ModuloIr;
use Generador\Importador\Ir\ValidadorIr;

function irDelCorpus(string $ruta): mixed
{
    return json_decode((string) file_get_contents($ruta), true, flags: JSON_THROW_ON_ERROR);
}

it('acepta cada IR válido del corpus', function (string $ruta) {
    expect(ValidadorIr::delScaffold(base_path())->errores(irDelCorpus($ruta)))->toBe([]);
})->with(fn () => glob(base_path('tests/Generador/fixtures/ir/validos/*.json')) ?: []);

it('rechaza cada IR inválido con el código esperado', function (string $archivo, string $codigo) {
    $errores = ValidadorIr::delScaffold(base_path())->errores(irDelCorpus(base_path("tests/Generador/fixtures/ir/invalidos/{$archivo}")));

    expect($errores)->not->toBe([])
        ->and(array_column($errores, 'codigo'))->toContain($codigo);
    foreach ($errores as $error) {
        expect($error['ruta'] === '' || str_starts_with($error['ruta'], '/'))->toBeTrue();
    }
})->with(function () {
    $esperados = json_decode((string) file_get_contents(base_path('tests/Generador/fixtures/ir/esperados.json')), true, flags: JSON_THROW_ON_ERROR);

    return array_map(null, array_keys($esperados), array_values($esperados));
});

it('rechaza lo que no es objeto', function (mixed $ir) {
    expect(array_column(ValidadorIr::delScaffold(base_path())->errores($ir), 'codigo'))->toContain('esquema');
})->with([[null], ['texto'], [[1, 2]]]);

it('los errores de esquema cortan antes de los semánticos', function () {
    $ir = irDelCorpus(base_path('tests/Generador/fixtures/ir/validos/minimo.json'));
    $ir['entities'][0]['fields'][] = $ir['entities'][0]['fields'][0];   // duplicado (semántico)
    $ir['module']['version'] = 'uno';                                    // esquema

    expect(array_unique(array_column(ValidadorIr::delScaffold(base_path())->errores($ir), 'codigo')))->toBe(['esquema']);
});

it('ModuloIr lanza ErrorDeIr con JSON roto y expone el slug de uno válido', function () {
    $roto = tempnam(sys_get_temp_dir(), 'ir');
    file_put_contents($roto, '{');
    $validador = ValidadorIr::delScaffold(base_path());

    expect(fn () => ModuloIr::desdeArchivo($roto, $validador))->toThrow(ErrorDeIr::class)
        ->and(ModuloIr::desdeArchivo(base_path('tests/Generador/fixtures/ir/validos/veterinaria.json'), $validador)->slug())->toBe('veterinaria');
    unlink($roto);
});
```

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador` → verde.
2. `./vendor/bin/phpstan analyse --memory-limit=2G generador/Importador` → `[OK] No errors`.

## Tarea 4: comando `module` (`list` y `verify`)

Archivos:
- `generador/Importador/DirectorioDeModulos.php` — `final class DirectorioDeModulos`:
  `public static function raiz(string $raizScaffold): string` = `getenv('SCAFFOLD_MODULOS_DIR')` si no está vacío,
  si no `{$raizScaffold}/presets/modulos`. `public static function deModulo(string $raizScaffold, string $slug): string`
  (valida `$slug` con `^[a-z][a-z0-9_]{1,39}$` o lanza `ErrorDeUso`; impide `..` y rutas absolutas).
- `generador/Importador/VerificadorDeModulo.php` — `final class VerificadorDeModulo`:
  `public function verificar(string $dirModulo, ValidadorIr $validador): array` → lista de errores
  `{codigo, ruta, mensaje}`. Códigos: `ir_ausente`, los del validador (con `ruta` prefijada `modulo.ir.json#`),
  `manifiesto_ausente`, `manifiesto_invalido` (no cumple `manifiesto-modulo-v1.schema.json`: validar a mano las
  claves requeridas, `generador` const, patrones de `archivos`), `slug_distinto` (dir ≠ manifest.slug ≠ ir slug),
  `version_distinta`, `ir_alterado` (sha256 del archivo `modulo.ir.json` ≠ `ir_sha256`), `archivo_ausente`,
  `archivo_alterado` (sha256 distinto), `archivo_no_declarado` (archivo regular dentro del módulo que no es
  `manifest.json`, `modulo.ir.json` ni está en `archivos`), `enlace_simbolico` (cualquier symlink dentro del
  módulo es error; no se siguen).
- `generador/Consola/ComandoModule.php` — `#[AsCommand(name: 'module', description: 'Lista y verifica los módulos de presets/modulos')]`,
  argumentos `accion` (requerido) y `slug` (opcional), opción `--json`.
  - `list`: `{"ok":true,"command":"module list","modulos":[{"slug","version","name","source_stack","entidades"}]}`
    ordenado por slug; sin directorio de módulos ⇒ lista vacía. Un módulo con IR inválido aparece con
    `"valido": false` en vez de romper la lista (todas las entradas llevan `valido`). Sin `--json`: tabla Symfony.
  - `verify <slug>`: `{"ok":bool,"command":"module verify","slug":"…","errores":[…]}` en stdout **también cuando
    falla**, y salida 1 si hay errores (como `ComandoAegis::render`). Sin `--json`: `✔`/`✘` por línea.
  - Acción desconocida o `verify` sin slug ⇒ `ErrorDeUso` a stderr, salida 1, nada en stdout. El mensaje de acción
    desconocida lista las acciones válidas.
- `generador/Consola/Aplicacion.php`: registrar `new ComandoModule($this)`.
- `phpstan.neon`: agregar a `excludePaths.analyse` la entrada `presets/modulos/*/tests` y
  `presets/modulos/*/data-py` (comentario: «tests y Python emitidos por scaffold import; no hay app que los resuelva»).

Test primero — `tests/Generador/Importador/ComandoModuleTest.php` (patrón `InfoYAddTest`):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;

function binarioDeModule(string $modulos, string ...$args): Process
{
    $proceso = new Process([PHP_BINARY, base_path('bin/scaffold'), 'module', ...$args], base_path(), ['SCAFFOLD_MODULOS_DIR' => $modulos]);
    $proceso->run();

    return $proceso;
}

/** Arma presets/modulos/<slug> válido con un archivo declarado. */
function moduloDePrueba(string $raiz, string $slug = 'veterinaria'): string
{
    $dir = "{$raiz}/{$slug}";
    mkdir("{$dir}/database/migrations", 0777, true);
    copy(base_path('tests/Generador/fixtures/ir/validos/veterinaria.json'), "{$dir}/modulo.ir.json");
    file_put_contents("{$dir}/database/migrations/0001_create_vet_pacientes_table.php", "<?php\n");
    file_put_contents("{$dir}/manifest.json", json_encode([
        'slug' => $slug, 'version' => '1.0.0',
        'ir_sha256' => hash_file('sha256', "{$dir}/modulo.ir.json"),
        'generador' => 'scaffold-import/1', 'requires_presets' => [], 'arcop' => (object) [],
        'archivos' => ['database/migrations/0001_create_vet_pacientes_table.php' => hash('sha256', "<?php\n")],
    ], JSON_THROW_ON_ERROR));

    return $dir;
}

beforeEach(function () {
    $this->modulos = sys_get_temp_dir().'/modulos-'.bin2hex(random_bytes(4));
    mkdir($this->modulos);
});

afterEach(function () {
    (new Symfony\Component\Filesystem\Filesystem)->remove($this->modulos);
});

it('list --json vacío cuando no hay módulos', function () {
    $p = binarioDeModule($this->modulos, 'list', '--json');

    expect($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and(json_decode($p->getOutput(), true))->toBe(['ok' => true, 'command' => 'module list', 'modulos' => []]);
});

it('list --json describe un módulo válido', function () {
    moduloDePrueba($this->modulos);
    $salida = json_decode(binarioDeModule($this->modulos, 'list', '--json')->getOutput(), true);

    expect($salida['modulos'])->toHaveCount(1)
        ->and($salida['modulos'][0])->toMatchArray(['slug' => 'veterinaria', 'version' => '1.0.0', 'valido' => true, 'entidades' => 2]);
});

it('verify --json aprueba un módulo íntegro', function () {
    moduloDePrueba($this->modulos);
    $p = binarioDeModule($this->modulos, 'verify', 'veterinaria', '--json');

    expect($p->getExitCode())->toBe(0, $p->getOutput())
        ->and(json_decode($p->getOutput(), true))->toBe(['ok' => true, 'command' => 'module verify', 'slug' => 'veterinaria', 'errores' => []]);
});

it('verify detecta archivo alterado, no declarado, IR alterado y symlink', function (Closure $romper, string $codigo) {
    $dir = moduloDePrueba($this->modulos);
    $romper($dir);
    $p = binarioDeModule($this->modulos, 'verify', 'veterinaria', '--json');
    $salida = json_decode($p->getOutput(), true);

    expect($p->getExitCode())->toBe(1)
        ->and($salida['ok'])->toBeFalse()
        ->and(array_column($salida['errores'], 'codigo'))->toContain($codigo);
})->with([
    'alterado' => [fn (string $d) => file_put_contents("{$d}/database/migrations/0001_create_vet_pacientes_table.php", "<?php // x\n"), 'archivo_alterado'],
    'ausente' => [fn (string $d) => unlink("{$d}/database/migrations/0001_create_vet_pacientes_table.php"), 'archivo_ausente'],
    'no declarado' => [fn (string $d) => file_put_contents("{$d}/extra.php", '<?php'), 'archivo_no_declarado'],
    'ir alterado' => [fn (string $d) => file_put_contents("{$d}/modulo.ir.json", file_get_contents("{$d}/modulo.ir.json").' '), 'ir_alterado'],
    'symlink' => [fn (string $d) => symlink('/etc/passwd', "{$d}/enlace"), 'enlace_simbolico'],
    'sin manifiesto' => [fn (string $d) => unlink("{$d}/manifest.json"), 'manifiesto_ausente'],
]);

it('acción desconocida, slug inválido o verify sin slug van a stderr con salida 1', function (array $args) {
    $p = binarioDeModule($this->modulos, ...$args);

    expect($p->getExitCode())->toBe(1)
        ->and($p->getOutput())->toBe('')
        ->and($p->getErrorOutput())->not->toBe('');
})->with([[['bailar', '--json']], [['verify', '--json']], [['verify', '../etc', '--json']]]);
```

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador` → verde.
2. `php -d memory_limit=1G vendor/bin/pest --testsuite=Generador` → verde (nada existente se rompe).
3. `./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors`.
4. `./vendor/bin/pint --test generador tests/Generador/Importador` → sin cambios pendientes.

## Tarea 5: escáneres y cierre

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-ir-contrato final 'red-team-fuzzer .'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-ir-contrato final 'universal-pattern-detector --with-semgrep .'`
- Corregir cualquier hallazgo alto (salida 1) que toque archivos de este carril.

## Reglas para el constructor

- Registrar **cada** verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-ir-contrato <N|final> [--rojo] '<comando>'`
  (no con `tee`); el test de cada tarea se registra primero con `--rojo` antes de escribir el código.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- No agregar dependencias composer. No tocar `presets/esquema.json` ni nada fuera de los archivos listados.

## Fuera de alcance

- Emisores, `scaffold import`, `module add`, parsers Python, harness `cli-anything-hefesto` (carriles 2-6).
- Validación del IR en Python (carril 3).

PLAN_LISTO
