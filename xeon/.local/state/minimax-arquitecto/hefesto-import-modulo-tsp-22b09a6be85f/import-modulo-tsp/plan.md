# Plan: `modulo.tsp` por módulo (carril `import-modulo-tsp`)

Repo: `hefesto-scaffold` (Hefesto, cuenta personal). Base: rama `feature/scaffold-import`, commit `8b19ff4`. Todas las
rutas son relativas a la raíz del worktree del carril (creado desde `8b19ff4`).
Diseño (leerlo antes de empezar): `docs/superpowers/specs/2026-11-26-scaffold-import-design.md` y la sección 2 de
`~/Dev/proyectos/arquitectura_migrador_universal_scaffold_import.md` (anatomía del módulo: `modulo.tsp` en la raíz).

Objetivo: `scaffold import` emite, además de lo que ya emite, un `modulo.tsp` en la raíz de
`presets/modulos/<slug>/` que describe las entidades del IR en TypeSpec. Es determinista (mismo IR ⇒ mismos bytes),
entra al manifiesto y `module verify` lo vigila como a cualquier otro archivo emitido.

Copias de referencia, ya ejecutadas en verde por el arquitecto sobre una copia del worktree:
`/home/cesar/ai-worktrees/_planes/mejoras/import-modulo-tsp/referencia/` (mismas rutas relativas que el repo). El
texto de este plan y esas copias son idénticos; el dorado se copia **byte a byte** desde ahí (sha256 en la Tarea 2).

## Diagnóstico

- `generador/Importador/Compilador.php:32-41` — `EMISORES` es la lista fija de ocho emisores; ninguno emite
  `modulo.tsp`. `:84` rechaza rutas fuera del patrón del manifiesto y las dos reservadas (`manifest.json`,
  `modulo.ir.json`); `modulo.tsp` cumple el patrón. `:179-204` (`diferencias`) re-emite en memoria y compara con
  disco: un emisor registrado queda cubierto por `module verify` sin tocar nada más.
- `generador/Importador/Emisor/Emisor.php` — contrato: `emitir(ModuloIr $ir): list<ArchivoEmitido>`.
  `generador/Importador/Emisor/ArchivoEmitido.php:15` valida la ruta (relativa, sin `..`).
- `generador/Importador/Emisor/Datos/Esquema.php` es «el único punto que lee `ModuloIr::aArray()`» y re-valida cada
  identificador con `Guardia`. Pero `entidadDe()` (`:121-135`) no lee `auditable` ni `expose_headless`, y `campoDe()`
  (`:137-166`) no lee `security.classification`: `Campo` y `Entidad` no los tienen. El `.tsp` los necesita. `Campo` y
  `Entidad` solo se construyen en `Esquema.php:126` y `:149` (`grep -rn "new Campo(\|new Entidad(" generador tests`).
- `generador/Consola/ComandoModule.php:224-238` — `module add` arma el plan de copia desde `manifest.archivos` y
  lanza `Ruta no permitida en el módulo` para todo lo que no sea migración, `data-py/<slug>/`, `app/` o `tests/`.
  **Registrar el emisor sin tocar esto rompe `module add`** (`tests/Generador/Importador/ModuleAddTest.php:68`
  compila el módulo de prueba con el `import` real en su `beforeEach`). Y `ModuleAddTest.php:107` exige
  `omitidos === []` con `data-py` presente: `modulo.tsp` no puede aparecer como omitido.
- `tests/Generador/Importador/Emisores/EmisoresDeDatosTest.php:55-56` compara el árbol **completo** de
  `tests/Generador/fixtures/emisores/<modulo>/` con lo que emiten los emisores de datos: el dorado del `.tsp` no
  puede vivir ahí. Va en `tests/Generador/fixtures/emisores-tsp/veterinaria/` (precedente: `fixtures/emisores-ui/`).
- `tests/Generador/Importador/ValidadorIrTest.php:12` ya define la función global `irDelCorpus`: los tests nuevos no
  pueden reusar ese nombre (Pest carga todos los archivos en un proceso).
- `schemas/typespec/package.json` fija `@typespec/compiler` `1.18.0`; `schemas/typespec/.gitignore` deja fuera
  `node_modules/`. Ningún test PHP compila TypeSpec hoy (`ContratoIrTspTest` solo compara nombres con regex).
- `npx tsp` **sin** `node_modules` no falla: resuelve al paquete `tsp@0.0.1` de npm, que no es el compilador de
  TypeSpec (comprobado: `npx --no-install tsp --version` en un directorio vacío → `npx canceled due to missing
  packages … ["tsp@0.0.1"]`). El test usa `npx --no-install` y la sonda exige el binario local.
- `tests/Pest.php:58` — `seOmitePorHerramientaAusente()` omite en local y **lanza en CI**. `.github/workflows/ci.yml`
  instala Node 26 (`:97-100`) y corre Pest (`:151-152`) pero no instala `schemas/typespec`: sin un paso nuevo, el test
  de compilación fallaría en CI. `ci.yml` viaja al proyecto generado (no está en la lista de excluidos de
  `tests/Generador/LosCandadosDelNucleoNoViajanTest.php:20`) y `schemas/typespec` puede no viajar: el paso va
  condicionado a que exista el lock.
- Hechos de TypeSpec 1.18.0 comprobados compilando en scratch: un identificador entre acentos graves admite palabras
  reservadas (`model`, `enum`, `op`, `namespace`, `is`, `extends`…) y nombres que empiezan con dígito (`3d`); una
  propiedad requerida admite valor por defecto; `@key`, `@secret`, `@format` y `@maxLength` son del compilador (no
  hace falta ninguna librería más); los escapes válidos de un literal son `\\ \" \$ \n \r \t` (`\u{…}` da
  `invalid-escape-sequence`); un `model Record` o `model TypeSpec` propio dentro del namespace compila; con
  `--warn-as-error` el `.tsp` de este plan no da advertencias.
- Contradicción de diseño: el documento de arquitectura (sección 2, línea 49) llama a `modulo.tsp` «fuente de verdad
  declarativa», y el spec (`docs/superpowers/specs/2026-11-26-scaffold-import-design.md:25`) decidió que la fuente de
  verdad es el IR validado por JSON Schema. Salida: el `.tsp` **se deriva del IR** (no al revés), lo dice en su
  cabecera, y `module verify` impide editarlo a mano. No se reabre la decisión del spec.
- Un módulo compilado antes de este carril no trae `modulo.tsp`: al registrar el emisor, `module verify` le da
  `no_determinista modulo.tsp`. El único módulo versionado es `presets/modulos/veterinaria`: se regenera en la
  Tarea 3. `Compilador::GENERADOR` sigue en `scaffold-import/1` (lo fijan el esquema del manifiesto y
  `VerificadorDeModulo.php:147`).
- Seguridad: el IR es no confiable. El `.tsp` solo interpola valores que `Esquema` re-valida con regex o lista
  cerrada (nombres, tipos, enums, booleanos, enteros). El único texto libre que entra es el `default` de un campo
  de texto, que sale como literal TypeSpec escapado y nunca dentro de un comentario. No se emiten `module.name`,
  `source.file` ni `business_rules[].expression` (texto libre; ver «Fuera de alcance»).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un emisor más detrás de la interfaz `Emisor` que ya existe y
  una entrada más en la lista fija `Compilador::EMISORES`; el archivo se arma concatenando bloques en un solo método
  con funciones privadas. No hay tres variantes nuevas de nada: no se agrega jerarquía ni fábrica.

## Formato del `modulo.tsp` (contrato; lo fijan el dorado y los tests)

1. Cabecera de comentarios `//`: dos líneas fijas y, solo si el módulo tiene `multi_tenant_key`, una tercera
   `// multi_tenant_key: <clave>`.
2. `namespace Hefesto.Modulos.<Studly del slug>;` (`Nombres::studly`).
3. Bloque fijo de escalares (`uuid`, `text`, `rut_cl`, `phone_cl`, `email`, `lat_lng`), siempre completo.
4. Por cada entidad, en el orden del IR: un `enum <Entidad>_<campo>` por cada campo `enum` (en el orden de los
   campos) y después el `model <Entidad>`.
5. Comentario de documentación del `model`, una línea por dato, con el vocabulario del IR: `table`, `soft_deletes`,
   `auditable`, `rls_isolated`, `expose_headless`, una `relation:` por relación, y si hay máquina de estados
   `state_machine:` más una `transition:` por transición.
6. Por cada campo: comentario con `type:` (tipo lógico del IR y `length`/`precision`/`scale`/`unique=true` si
   existen) y `security:` (los cinco datos de seguridad); decoradores `@key` (primaria), `@secret`
   (`encrypted_seguro`) y `@maxLength(n)` (si hay `length` y el tipo es de texto), en ese orden; y **una sola línea**
   `` `nombre`: <tipo>[ | null][ = <default>]; ``.
7. Todo nombre de propiedad y todo valor de enum va entre acentos graves, siempre (no hay lista de palabras
   reservadas que mantener). Bloques separados por una línea en blanco; el archivo termina en `}\n`; solo `\n`.

Tabla de tipos (`TypeSpecModuloEmitter::TIPOS`): `uuid→uuid`, `string→string`, `text→text`, `int→int32`,
`bigint→int64`, `decimal→decimal`, `boolean→boolean`, `date→plainDate`, `datetime→utcDateTime`, `json→unknown`,
`rut_cl→rut_cl`, `phone_cl→phone_cl`, `email→email`, `lat_lng→lat_lng`; `enum` usa el enum propio del campo.

## Tarea 1: `Esquema` lee la clasificación y los flags de entidad

Archivos:
- `generador/Importador/Emisor/Datos/Campo.php` — agregar **al final** del constructor
  `public readonly string $clasificacion,`.
- `generador/Importador/Emisor/Datos/Entidad.php` — agregar **al final** del constructor
  `public readonly bool $auditable,` y `public readonly bool $exposeHeadless,` (en ese orden).
- `generador/Importador/Emisor/Datos/Esquema.php`:
  - constante nueva, junto a `TIPOS`:
    ```php
    /** @var list<string> */
    public const CLASIFICACIONES = ['public', 'internal', 'pii_identifier', 'pii_contact', 'pii_sensitive', 'financial', 'health'];
    ```
  - en `entidadDe()`, después de `$maquina,`:
    ```php
    Guardia::booleano($e['auditable'] ?? null, 'auditable'),
    Guardia::booleano($e['expose_headless'] ?? null, 'expose_headless'),
    ```
  - en `campoDe()`, después de la línea de `arcop_erasable`:
    ```php
    Guardia::enLista($seguridad['classification'] ?? null, self::CLASIFICACIONES, 'classification'),
    ```
- `tests/Generador/Importador/Emisores/NombresYEsquemaTest.php` — agregar al final.

Test primero — agregar **al final** de `tests/Generador/Importador/Emisores/NombresYEsquemaTest.php`:

```php
it('Esquema lee la clasificación de cada campo y los flags auditable y expose_headless de cada entidad', function () {
    $e = Esquema::desdeModulo(emisoresIr('veterinaria'));
    $notas = Esquema::desdeModulo(emisoresIrModificado('minimo', function (array $ir) {
        $ir['entities'][0]['expose_headless'] = true;

        return $ir;
    }));
    $delEsquema = json_decode((string) file_get_contents(base_path('schemas/ir/modulo-ir-v1.schema.json')), true, flags: JSON_THROW_ON_ERROR)['$defs']['security']['properties']['classification']['enum'];

    expect($e->entidad('Paciente')->campo('id')?->clasificacion)->toBe('public')
        ->and($e->entidad('Paciente')->campo('tenant_id')?->clasificacion)->toBe('internal')
        ->and($e->entidad('Paciente')->campo('tutor_rut')?->clasificacion)->toBe('pii_sensitive')
        ->and($e->entidad('Paciente')->campo('tutor_telefono')?->clasificacion)->toBe('pii_contact')
        ->and($e->entidad('AtencionClinica')->campo('diagnostico')?->clasificacion)->toBe('health')
        ->and($e->entidad('Paciente')->auditable)->toBeTrue()
        ->and($e->entidad('Paciente')->exposeHeadless)->toBeFalse()
        ->and($notas->entidad('Nota')->auditable)->toBeFalse()
        ->and($notas->entidad('Nota')->exposeHeadless)->toBeTrue()
        ->and(Esquema::CLASIFICACIONES)->toBe($delEsquema);
});

it('Esquema rechaza una clasificación o un flag de entidad manipulados después del validador', function (Closure $mutar) {
    expect(fn () => Esquema::desdeModulo(emisoresIrManipulado('veterinaria', $mutar)))->toThrow(ErrorDeEmision::class);
})->with([
    'clasificación desconocida' => [function (array $ir) {
        $ir['entities'][0]['fields'][2]['security']['classification'] = 'reservado';

        return $ir;
    }],
    'clasificación con código' => [function (array $ir) {
        $ir['entities'][0]['fields'][2]['security']['classification'] = "public */ model X {}\n/**";

        return $ir;
    }],
    'clasificación ausente' => [function (array $ir) {
        unset($ir['entities'][0]['fields'][2]['security']['classification']);

        return $ir;
    }],
    'auditable que no es bool' => [function (array $ir) {
        $ir['entities'][0]['auditable'] = 'true';

        return $ir;
    }],
    'expose_headless ausente' => [function (array $ir) {
        unset($ir['entities'][1]['expose_headless']);

        return $ir;
    }],
]);
```

Verificación:
1. Rojo antes de tocar `generador/`: `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores/NombresYEsquemaTest.php`
   → falla (propiedad `clasificacion` inexistente / constante `CLASIFICACIONES` inexistente).
2. Verde después: mismo comando → `Tests: … 0 failed` (salida 0).
3. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores` → salida 0 (ningún emisor existente
   se rompe por los parámetros nuevos).
4. `php vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors`.

Criterios de aceptación: `Campo::$clasificacion`, `Entidad::$auditable` y `Entidad::$exposeHeadless` salen del IR
re-validados; un IR manipulado después del validador (clasificación fuera de lista o ausente, flag que no es bool o
ausente) lanza `ErrorDeEmision`; `Esquema::CLASIFICACIONES` es idéntica al `enum` del JSON Schema.

## Tarea 2: `TypeSpecModuloEmitter`, su dorado, la compilación real y el candado de deriva

Archivos nuevos (el emisor todavía **no** se registra en `Compilador`: eso es la Tarea 3):
- `generador/Importador/Emisor/TypeSpecModuloEmitter.php`
- `tests/Generador/fixtures/emisores-tsp/veterinaria/modulo.tsp` (dorado)
- `tests/Generador/Importador/Emisores/ApoyoTypeSpec.php` (apoyo de tests)
- `tests/Generador/Importador/Emisores/TypeSpecModuloEmitterTest.php`
- `tests/Generador/Importador/ModuloTspCompilaTest.php`
- `tests/Generador/Importador/ModuloTspDerivaTest.php`

Contrato del emisor:
- `final class TypeSpecModuloEmitter implements Emisor`, namespace `Generador\Importador\Emisor`.
- `public const string RUTA = 'modulo.tsp';`
- `public const array TIPOS` — la tabla de arriba (`array<string, string>`, 14 entradas, sin `enum`).
- `public function emitir(ModuloIr $ir): array` — devuelve **exactamente un** `ArchivoEmitido(self::RUTA, …)`. Lee el
  IR solo a través de `Esquema::desdeModulo($ir)`.
- `public static function nombreDeEnum(string $entidad, string $campo): string` → `"{$entidad}_{$campo}"`.
- `public static function literal(string $texto): string` — literal de texto TypeSpec: escapa `\`, `"`, `$`, `\n`,
  `\r`, `\t`; nada más.
- Un `default` entero de un campo `int` fuera de `[-2147483648, 2147483647]` lanza `ErrorDeEmision` (no cabe en
  `int32` y el `.tsp` no compilaría).

Implementación de referencia (verificada: produce el dorado y pasa todos los tests de esta tarea):

```php
<?php

declare(strict_types=1);

namespace Generador\Importador\Emisor;

use Generador\Importador\Emisor\Datos\Campo;
use Generador\Importador\Emisor\Datos\Entidad;
use Generador\Importador\Emisor\Datos\Esquema;
use Generador\Importador\Ir\ModuloIr;

/**
 * `modulo.tsp` en la raíz del módulo: la vista declarativa en TypeSpec de las entidades del IR.
 *
 * Un `model` por entidad y un `enum` por campo enum, en el namespace `Hefesto.Modulos.<Studly>`. Lo que TypeSpec
 * no expresa (tabla, clasificación de seguridad, relaciones, máquina de estados) va en el comentario de
 * documentación con el vocabulario del IR, una línea por dato. La fuente de verdad sigue siendo `modulo.ir.json`.
 *
 * Solo se interpolan identificadores re-validados por `Esquema`. El único texto libre es el `default` de un campo
 * de texto, que sale como literal TypeSpec escapado (`literal()`), nunca dentro de un comentario.
 */
final class TypeSpecModuloEmitter implements Emisor
{
    public const string RUTA = 'modulo.tsp';

    /**
     * Tipo lógico del IR → tipo TypeSpec. `enum` no está: usa el enum propio del campo.
     *
     * @var array<string, string>
     */
    public const array TIPOS = [
        'uuid' => 'uuid',
        'string' => 'string',
        'text' => 'text',
        'int' => 'int32',
        'bigint' => 'int64',
        'decimal' => 'decimal',
        'boolean' => 'boolean',
        'date' => 'plainDate',
        'datetime' => 'utcDateTime',
        'json' => 'unknown',
        'rut_cl' => 'rut_cl',
        'phone_cl' => 'phone_cl',
        'email' => 'email',
        'lat_lng' => 'lat_lng',
    ];

    /**
     * Tipos del IR cuyo tipo TypeSpec es texto: los únicos que admiten `@maxLength`.
     *
     * @var list<string>
     */
    private const array TIPOS_CON_LARGO = ['string', 'text', 'rut_cl', 'phone_cl', 'email'];

    private const int INT32_MINIMO = -2147483648;

    private const int INT32_MAXIMO = 2147483647;

    private const string ESCALARES = <<<'TSP'
/** Tipos lógicos del IR sin equivalente directo en TypeSpec. */
@format("uuid")
scalar uuid extends string;

scalar text extends string;

scalar rut_cl extends string;

scalar phone_cl extends string;

@format("email")
scalar email extends string;

scalar lat_lng extends string;
TSP;

    /** @return list<ArchivoEmitido> */
    public function emitir(ModuloIr $ir): array
    {
        $esquema = Esquema::desdeModulo($ir);

        $bloques = [
            '// Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).'."\n"
            .'// Vista declarativa del módulo; la fuente de verdad es modulo.ir.json.'
            .($esquema->claveTenant === null ? '' : "\n// multi_tenant_key: {$esquema->claveTenant}"),
            'namespace Hefesto.Modulos.'.Nombres::studly($esquema->slug).';',
            self::ESCALARES,
        ];
        foreach ($esquema->entidades as $entidad) {
            foreach ($entidad->campos as $campo) {
                if ($campo->tipo === 'enum') {
                    $bloques[] = self::enum($entidad, $campo);
                }
            }
            $bloques[] = self::modelo($entidad);
        }

        return [new ArchivoEmitido(self::RUTA, implode("\n\n", $bloques)."\n")];
    }

    /** Paciente + especie → Paciente_especie: una entidad no lleva `_`, así que no choca con ningún `model`. */
    public static function nombreDeEnum(string $entidad, string $campo): string
    {
        return "{$entidad}_{$campo}";
    }

    /** Literal de texto TypeSpec: escapa `\`, `"`, `$` (interpolación) y los saltos; lo demás va tal cual. */
    public static function literal(string $texto): string
    {
        return '"'.strtr($texto, ['\\' => '\\\\', '"' => '\\"', '$' => '\\$', "\n" => '\\n', "\r" => '\\r', "\t" => '\\t']).'"';
    }

    private static function enum(Entidad $entidad, Campo $campo): string
    {
        $miembros = implode('', array_map(static fn (string $valor): string => "  `{$valor}`,\n", $campo->valores));

        return 'enum '.self::nombreDeEnum($entidad->nombre, $campo->nombre)." {\n{$miembros}}";
    }

    private static function modelo(Entidad $entidad): string
    {
        $doc = [
            "table: {$entidad->tabla}",
            'soft_deletes: '.self::booleano($entidad->softDeletes),
            'auditable: '.self::booleano($entidad->auditable),
            'rls_isolated: '.self::booleano($entidad->rlsIsolated),
            'expose_headless: '.self::booleano($entidad->exposeHeadless),
        ];
        foreach ($entidad->relaciones as $relacion) {
            $doc[] = "relation: {$relacion->tipo} {$relacion->destino} foreign_key={$relacion->claveForanea}"
                .($relacion->pivote === null ? '' : " pivot_table={$relacion->pivote}")
                ." on_delete={$relacion->alBorrar}";
        }
        if ($entidad->maquina !== null) {
            $doc[] = "state_machine: field={$entidad->maquina->campo} initial={$entidad->maquina->inicial}";
            foreach ($entidad->maquina->transiciones as $transicion) {
                $doc[] = "transition: from={$transicion['desde']} to={$transicion['hacia']} requires_step_up_mfa=".self::booleano($transicion['mfa']);
            }
        }
        $campos = implode("\n", array_map(static fn (Campo $campo): string => self::propiedad($entidad, $campo), $entidad->campos));

        return self::comentario($doc, '')."model {$entidad->nombre} {\n{$campos}}";
    }

    private static function propiedad(Entidad $entidad, Campo $campo): string
    {
        $tipo = "type: {$campo->tipo}"
            .($campo->longitud === null ? '' : " length={$campo->longitud}")
            .($campo->precision === null ? '' : " precision={$campo->precision}")
            .($campo->escala === null ? '' : " scale={$campo->escala}")
            .($campo->unico ? ' unique=true' : '');
        $seguridad = "security: classification={$campo->clasificacion} storage=".($campo->cifrado ? 'encrypted_seguro' : 'plain')
            .' searchable_hash='.self::booleano($campo->hashBusqueda)
            .' arcop_exportable='.self::booleano($campo->arcopExportable)
            ." arcop_erasable={$campo->arcopErasable}";

        $lineas = self::comentario([$tipo, $seguridad], '  ');
        if ($campo->primaria) {
            $lineas .= "  @key\n";
        }
        if ($campo->cifrado) {
            $lineas .= "  @secret\n";
        }
        if ($campo->longitud !== null && in_array($campo->tipo, self::TIPOS_CON_LARGO, true)) {
            $lineas .= "  @maxLength({$campo->longitud})\n";
        }
        $tipoTsp = $campo->tipo === 'enum' ? self::nombreDeEnum($entidad->nombre, $campo->nombre) : self::TIPOS[$campo->tipo];

        return $lineas."  `{$campo->nombre}`: {$tipoTsp}".($campo->nullable ? ' | null' : '').self::porDefecto($entidad, $campo).";\n";
    }

    private static function porDefecto(Entidad $entidad, Campo $campo): string
    {
        if (! $campo->tieneDefault) {
            return '';
        }
        $valor = $campo->valorDefault;
        if ($campo->tipo === 'int' && is_int($valor) && ($valor < self::INT32_MINIMO || $valor > self::INT32_MAXIMO)) {
            throw new ErrorDeEmision("El default de {$campo->nombre} no cabe en un int de 32 bits.");
        }

        return ' = '.match (true) {
            $campo->tipo === 'enum' && is_string($valor) => self::nombreDeEnum($entidad->nombre, $campo->nombre).".`{$valor}`",
            is_string($valor) => self::literal($valor),
            is_bool($valor) => self::booleano($valor),
            is_int($valor), is_float($valor) => json_encode($valor, JSON_PRESERVE_ZERO_FRACTION | JSON_THROW_ON_ERROR),
            default => throw new ErrorDeEmision("El default de {$campo->nombre} no se puede emitir en TypeSpec."),
        };
    }

    /**
     * @param  list<string>  $lineas
     */
    private static function comentario(array $lineas, string $sangria): string
    {
        return "{$sangria}/**\n".implode('', array_map(static fn (string $linea): string => "{$sangria} * {$linea}\n", $lineas))."{$sangria} */\n";
    }

    private static function booleano(bool $valor): string
    {
        return $valor ? 'true' : 'false';
    }
}
```

Dorado — `tests/Generador/fixtures/emisores-tsp/veterinaria/modulo.tsp`. Copiarlo byte a byte desde
`/home/cesar/ai-worktrees/_planes/mejoras/import-modulo-tsp/referencia/tests/Generador/fixtures/emisores-tsp/veterinaria/modulo.tsp`
(`sha256sum` → `5e1b69683f0da0cd8269778f4f7ce26f5b8dc6f9b4023d2ed5158c935e5fd745`). Contenido:

```typespec
// Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).
// Vista declarativa del módulo; la fuente de verdad es modulo.ir.json.
// multi_tenant_key: tenant_id

namespace Hefesto.Modulos.Veterinaria;

/** Tipos lógicos del IR sin equivalente directo en TypeSpec. */
@format("uuid")
scalar uuid extends string;

scalar text extends string;

scalar rut_cl extends string;

scalar phone_cl extends string;

@format("email")
scalar email extends string;

scalar lat_lng extends string;

enum Paciente_especie {
  `canino`,
  `felino`,
  `exotico`,
}

enum Paciente_estado {
  `activo`,
  `hospitalizado`,
  `alta`,
}

/**
 * table: vet_pacientes
 * soft_deletes: true
 * auditable: true
 * rls_isolated: true
 * expose_headless: false
 * relation: hasMany AtencionClinica foreign_key=paciente_id on_delete=restrict
 * state_machine: field=estado initial=activo
 * transition: from=activo to=hospitalizado requires_step_up_mfa=false
 * transition: from=hospitalizado to=alta requires_step_up_mfa=true
 */
model Paciente {
  /**
   * type: uuid
   * security: classification=public storage=plain searchable_hash=false arcop_exportable=false arcop_erasable=not_applicable
   */
  @key
  `id`: uuid;

  /**
   * type: uuid
   * security: classification=internal storage=plain searchable_hash=false arcop_exportable=false arcop_erasable=not_applicable
   */
  `tenant_id`: uuid;

  /**
   * type: rut_cl
   * security: classification=pii_sensitive storage=encrypted_seguro searchable_hash=true arcop_exportable=true arcop_erasable=anonymize
   */
  @secret
  `tutor_rut`: rut_cl;

  /**
   * type: phone_cl
   * security: classification=pii_contact storage=encrypted_seguro searchable_hash=true arcop_exportable=true arcop_erasable=purge
   */
  @secret
  `tutor_telefono`: phone_cl | null;

  /**
   * type: enum
   * security: classification=public storage=plain searchable_hash=false arcop_exportable=false arcop_erasable=not_applicable
   */
  `especie`: Paciente_especie = Paciente_especie.`canino`;

  /**
   * type: enum
   * security: classification=public storage=plain searchable_hash=false arcop_exportable=false arcop_erasable=not_applicable
   */
  `estado`: Paciente_estado = Paciente_estado.`activo`;
}

/**
 * table: vet_atenciones
 * soft_deletes: true
 * auditable: true
 * rls_isolated: true
 * expose_headless: false
 * relation: belongsTo Paciente foreign_key=paciente_id on_delete=restrict
 */
model AtencionClinica {
  /**
   * type: uuid
   * security: classification=public storage=plain searchable_hash=false arcop_exportable=false arcop_erasable=not_applicable
   */
  @key
  `id`: uuid;

  /**
   * type: uuid
   * security: classification=internal storage=plain searchable_hash=false arcop_exportable=false arcop_erasable=not_applicable
   */
  `paciente_id`: uuid;

  /**
   * type: uuid
   * security: classification=internal storage=plain searchable_hash=false arcop_exportable=false arcop_erasable=not_applicable
   */
  `tenant_id`: uuid;

  /**
   * type: decimal precision=6 scale=2
   * security: classification=public storage=plain searchable_hash=false arcop_exportable=false arcop_erasable=not_applicable
   */
  `peso_kg`: decimal;

  /**
   * type: decimal precision=8 scale=3
   * security: classification=public storage=plain searchable_hash=false arcop_exportable=false arcop_erasable=not_applicable
   */
  `dosis_mg_por_kg`: decimal;

  /**
   * type: text
   * security: classification=health storage=encrypted_seguro searchable_hash=false arcop_exportable=true arcop_erasable=retain_legal
   */
  @secret
  `diagnostico`: text | null;
}
```

Tests primero.

`tests/Generador/Importador/Emisores/ApoyoTypeSpec.php`:

```php
<?php

declare(strict_types=1);

use Generador\Importador\Emisor\TypeSpecModuloEmitter;
use Generador\Importador\Ir\ModuloIr;

require_once __DIR__.'/ApoyoEmisores.php';

/** El `modulo.tsp` que el emisor produce para un IR. */
function tspDe(ModuloIr $ir): string
{
    $archivos = (new TypeSpecModuloEmitter)->emitir($ir);

    expect($archivos)->toHaveCount(1)
        ->and($archivos[0]->ruta)->toBe('modulo.tsp');

    return $archivos[0]->contenido;
}

/** El default de texto más incómodo: comillas, barra, interpolación, saltos, cierre de comentario y de bloque. */
const TSP_DEFAULT_HOSTIL = "a\"b\\c\${d}\n\r\t*/ // }\n  `x`: string;";

/**
 * IR VÁLIDO (pasa el ValidadorIr real) con todo lo que puede romper un `.tsp`: palabras reservadas de TypeSpec como
 * nombres de campo y de valor, valores que empiezan con dígito, entidades que se llaman como tipos del lenguaje, los
 * quince tipos lógicos, defaults de cada clase y una máquina de estados.
 *
 * @return array<string, mixed>
 */
function tspIrHostil(): array
{
    $cifrado = ['security' => ['classification' => 'pii_contact', 'storage' => 'encrypted_seguro', 'searchable_hash' => true, 'arcop_exportable' => true, 'arcop_erasable' => 'purge']];
    $ir = emisoresIrBase([
        array_merge(emisoresEntidad('Record', 'records', [
            emisoresCampo('id', 'uuid', ['primary' => true]),
            emisoresCampo('model', 'string', ['length' => 80, 'default' => TSP_DEFAULT_HOSTIL]),
            emisoresCampo('enum', 'enum', ['values' => ['3d', 'model', 'op', 'true', 'null'], 'default' => '3d']),
            emisoresCampo('op', 'int', ['default' => -5]),
            emisoresCampo('namespace', 'bigint', ['default' => 3000000000]),
            emisoresCampo('interface', 'decimal', ['precision' => 10, 'scale' => 2, 'default' => 1.5]),
            emisoresCampo('union', 'boolean', ['default' => true]),
            emisoresCampo('is', 'date'),
            emisoresCampo('extends', 'datetime', ['nullable' => true]),
            emisoresCampo('using', 'json'),
            emisoresCampo('import', 'rut_cl', $cifrado),
            emisoresCampo('alias', 'phone_cl', ['nullable' => true] + $cifrado),
            emisoresCampo('scalar', 'email', ['length' => 190] + $cifrado),
            emisoresCampo('dec', 'lat_lng'),
            emisoresCampo('fn', 'text', ['default' => '']),
        ], [['type' => 'hasMany', 'target' => 'TypeSpec', 'foreign_key' => 'record_id']]), [
            'state_machine' => ['field' => 'enum', 'initial' => '3d', 'transitions' => [['from' => '3d', 'to' => 'model', 'requires_step_up_mfa' => true]]],
        ]),
        emisoresEntidad('TypeSpec', 'type_specs', [
            emisoresCampo('id', 'bigint', ['primary' => true]),
            emisoresCampo('record_id', 'uuid'),
        ], [['type' => 'belongsTo', 'target' => 'Record', 'foreign_key' => 'record_id', 'on_delete' => 'cascade']]),
    ]);
    $ir['module']['slug'] = 'type_spec';

    return $ir;
}

/**
 * Lee el `.tsp` por líneas. El emisor escribe una declaración por línea y escapa los saltos de los literales, así
 * que ningún `default` puede abrir una línea que parezca una propiedad.
 *
 * @return array{modelos: array<string, list<string>>, enums: array<string, list<string>>}
 */
function leerModuloTsp(string $tsp): array
{
    $leido = ['modelos' => [], 'enums' => []];
    $clase = null;
    $nombre = '';
    foreach (explode("\n", $tsp) as $linea) {
        if (preg_match('/^(model|enum) (\w+) \{$/D', $linea, $m) === 1) {
            $clase = $m[1] === 'model' ? 'modelos' : 'enums';
            $nombre = $m[2];
            $leido[$clase][$nombre] = [];
        } elseif ($linea === '}') {
            $clase = null;
        } elseif ($clase === 'modelos' && preg_match('/^  `([^`]+)`: /', $linea, $m) === 1) {
            $leido['modelos'][$nombre][] = $m[1];
        } elseif ($clase === 'enums' && preg_match('/^  `([^`]+)`,$/D', $linea, $m) === 1) {
            $leido['enums'][$nombre][] = $m[1];
        }
    }

    return $leido;
}

/**
 * @param  list<string>  $ir
 * @param  list<string>  $typespec
 * @return list<string>
 */
function compararNombresModuloTsp(string $donde, array $ir, array $typespec): array
{
    $diferencias = [];
    foreach (array_diff($ir, $typespec) as $falta) {
        $diferencias[] = "{$donde}: «{$falta}» está en el IR y falta en el TypeSpec";
    }
    foreach (array_diff($typespec, $ir) as $sobra) {
        $diferencias[] = "{$donde}: «{$sobra}» está en el TypeSpec y falta en el IR";
    }

    return $diferencias;
}

/**
 * @param  array<string, mixed>  $ir
 * @return list<string>
 */
function diferenciasModuloTsp(string $tsp, array $ir): array
{
    $leido = leerModuloTsp($tsp);
    $enums = [];
    $diferencias = compararNombresModuloTsp('entidades', array_column($ir['entities'], 'name'), array_keys($leido['modelos']));

    foreach ($ir['entities'] as $entidad) {
        $diferencias = [...$diferencias, ...compararNombresModuloTsp("campos de {$entidad['name']}", array_column($entidad['fields'], 'name'), $leido['modelos'][$entidad['name']] ?? [])];
        foreach ($entidad['fields'] as $campo) {
            if ($campo['type'] === 'enum') {
                $enums["{$entidad['name']}_{$campo['name']}"] = array_map('strval', $campo['values']);
            }
        }
    }
    $diferencias = [...$diferencias, ...compararNombresModuloTsp('enums', array_keys($enums), array_keys($leido['enums']))];
    foreach ($enums as $enum => $valores) {
        $diferencias = [...$diferencias, ...compararNombresModuloTsp("valores de {$enum}", $valores, $leido['enums'][$enum] ?? [])];
    }

    return $diferencias;
}
```

`tests/Generador/Importador/Emisores/TypeSpecModuloEmitterTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Importador\Emisor\Datos\Esquema;
use Generador\Importador\Emisor\ErrorDeEmision;
use Generador\Importador\Emisor\TypeSpecModuloEmitter;

require_once __DIR__.'/ApoyoTypeSpec.php';

it('emite el modulo.tsp dorado de veterinaria', function () {
    expect(tspDe(emisoresIr('veterinaria')))->toBe((string) file_get_contents(base_path('tests/Generador/fixtures/emisores-tsp/veterinaria/modulo.tsp')));
});

it('emite los mismos bytes dos veces, con el namespace del módulo y sin retornos de carro', function (string $ir, string $espacio) {
    $tsp = tspDe(emisoresIr($ir));

    expect(tspDe(emisoresIr($ir)))->toBe($tsp)
        ->and($tsp)->toStartWith("// Generado por scaffold import desde modulo.ir.json: no editar a mano (module verify compara cada byte).\n")
        ->and(substr_count($tsp, "\nnamespace Hefesto.Modulos.{$espacio};\n"))->toBe(1)
        ->and($tsp)->toEndWith("}\n")
        ->and($tsp)->not->toContain("\r");
})->with([['veterinaria', 'Veterinaria'], ['minimo', 'Notas'], ['multitenant_sin_rls', 'Academia']]);

it('la clave de tenant sale en la cabecera solo si el módulo la tiene', function () {
    expect(tspDe(emisoresIr('veterinaria')))->toContain("\n// multi_tenant_key: tenant_id\n")
        ->and(tspDe(emisoresIr('multitenant_sin_rls')))->not->toContain('multi_tenant_key');
});

it('la tabla de tipos cubre los quince tipos lógicos del IR', function () {
    $tipos = array_keys(TypeSpecModuloEmitter::TIPOS);
    $tipos[] = 'enum';

    expect($tipos)->toEqualCanonicalizing(Esquema::TIPOS);
});

it('describe largo, unicidad, default numérico y tabla pivote de academia', function () {
    $tsp = tspDe(emisoresIr('multitenant_sin_rls'));

    expect($tsp)->toContain("   * type: string length=120 unique=true\n")
        ->and($tsp)->toContain("  @maxLength(120)\n  `nombre`: string;\n")
        ->and($tsp)->toContain("  `cupo`: int32 | null = 30;\n")
        ->and($tsp)->toContain(" * relation: belongsToMany Alumno foreign_key=curso_id pivot_table=alumno_curso on_delete=cascade\n")
        ->and($tsp)->toContain(" * relation: belongsToMany Curso foreign_key=alumno_id pivot_table=alumno_curso on_delete=restrict\n")
        ->and($tsp)->toContain("   * security: classification=pii_contact storage=encrypted_seguro searchable_hash=true arcop_exportable=true arcop_erasable=purge\n   */\n  @secret\n  `email`: email;\n");
});

it('el literal de texto escapa barra, comillas, interpolación y saltos', function (string $texto, string $literal) {
    expect(TypeSpecModuloEmitter::literal($texto))->toBe($literal);
})->with([
    'vacío' => ['', '""'],
    'simple' => ['canino', '"canino"'],
    'comillas' => ['a"b', '"a\\"b"'],
    'barra' => ['a\\b', '"a\\\\b"'],
    'barra antes de comilla' => ['a\\"', '"a\\\\\\""'],
    'interpolación' => ['${x}', '"\\${x}"'],
    'saltos' => ["a\nb\rc\td", '"a\\nb\\rc\\td"'],
    'cierre de comentario' => ['*/ //', '"*/ //"'],
]);

it('un IR con palabras reservadas, dígitos y defaults hostiles sale con una línea por propiedad', function () {
    $ir = tspIrHostil();
    $tsp = tspDe(emisoresIrDe($ir));
    $propiedades = (int) preg_match_all('/^  `[a-z0-9_]+`: /m', $tsp);

    expect($propiedades)->toBe(count($ir['entities'][0]['fields']) + count($ir['entities'][1]['fields']))
        ->and($tsp)->toContain("\nnamespace Hefesto.Modulos.TypeSpec;\n")
        ->and($tsp)->toContain("enum Record_enum {\n  `3d`,\n  `model`,\n  `op`,\n  `true`,\n  `null`,\n}\n")
        ->and($tsp)->toContain('  `model`: string = "a\\"b\\\\c\\${d}\\n\\r\\t*/ // }\\n  `x`: string;";'."\n")
        ->and($tsp)->toContain("  `enum`: Record_enum = Record_enum.`3d`;\n")
        ->and($tsp)->toContain("  `op`: int32 = -5;\n")
        ->and($tsp)->toContain("  `namespace`: int64 = 3000000000;\n")
        ->and($tsp)->toContain("  `interface`: decimal = 1.5;\n")
        ->and($tsp)->toContain("  `union`: boolean = true;\n")
        ->and($tsp)->toContain("  `is`: plainDate;\n")
        ->and($tsp)->toContain("  `extends`: utcDateTime | null;\n")
        ->and($tsp)->toContain("  `using`: unknown;\n")
        ->and($tsp)->toContain("  @secret\n  `alias`: phone_cl | null;\n")
        ->and($tsp)->toContain("  @secret\n  @maxLength(190)\n  `scalar`: email;\n")
        ->and($tsp)->toContain("  `dec`: lat_lng;\n")
        ->and($tsp)->toContain("  `fn`: text = \"\";\n")
        ->and($tsp)->toContain(" * state_machine: field=enum initial=3d\n * transition: from=3d to=model requires_step_up_mfa=true\n")
        ->and($tsp)->toContain(" * relation: belongsTo Record foreign_key=record_id on_delete=cascade\n")
        ->and($tsp)->toContain("model TypeSpec {\n");
});

it('un default entero que no cabe en int32 no se emite', function () {
    $ir = emisoresIrModificado('multitenant_sin_rls', function (array $ir) {
        $ir['entities'][0]['fields'][2]['default'] = 2147483648;

        return $ir;
    });

    expect(fn () => (new TypeSpecModuloEmitter)->emitir($ir))->toThrow(ErrorDeEmision::class, 'cupo');
});

it('un IR manipulado después del validador no llega al .tsp', function (Closure $mutar) {
    expect(fn () => (new TypeSpecModuloEmitter)->emitir(emisoresIrManipulado('veterinaria', $mutar)))->toThrow(ErrorDeEmision::class);
})->with([
    'clasificación que cierra el comentario' => [function (array $ir) {
        $ir['entities'][0]['fields'][0]['security']['classification'] = "public */ model X {}\n/**";

        return $ir;
    }],
    'auditable que no es bool' => [function (array $ir) {
        $ir['entities'][0]['auditable'] = "true */ model X {}\n/**";

        return $ir;
    }],
    'expose_headless que no es bool' => [function (array $ir) {
        $ir['entities'][0]['expose_headless'] = 'false';

        return $ir;
    }],
    'valor enum con acento grave' => [function (array $ir) {
        $ir['entities'][0]['fields'][4]['values'][0] = 'canino`, `x';

        return $ir;
    }],
    'destino de relación con código' => [function (array $ir) {
        $ir['entities'][0]['relations'][0]['target'] = "AtencionClinica */ model X {}\n/**";

        return $ir;
    }],
    'estado inicial con salto' => [function (array $ir) {
        $ir['entities'][0]['state_machine']['initial'] = "activo\n */ model X {}";

        return $ir;
    }],
    'slug con punto' => [function (array $ir) {
        $ir['module']['slug'] = 'vet.x';

        return $ir;
    }],
]);
```

`tests/Generador/Importador/ModuloTspCompilaTest.php`:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;

require_once __DIR__.'/Emisores/ApoyoTypeSpec.php';

/**
 * El `modulo.tsp` emitido tiene que compilar con el compilador fijado en `schemas/typespec/package.json`.
 *
 * `npx --no-install`: sin `node_modules` un `npx tsp` a secas bajaría de npm el paquete `tsp`, que NO es el
 * compilador de TypeSpec. Por eso la sonda exige también el binario local.
 */
function faltaParaCompilarTypeSpec(): ?string
{
    $buscador = new ExecutableFinder;
    foreach (['node', 'npx'] as $herramienta) {
        if ($buscador->find($herramienta) === null) {
            return $herramienta;
        }
    }

    return is_file(base_path('schemas/typespec/node_modules/.bin/tsp')) ? null : '@typespec/compiler (npm ci --ignore-scripts en schemas/typespec)';
}

function compilarTypeSpec(string $tsp): Process
{
    $dir = sys_get_temp_dir().'/modulo-tsp-'.bin2hex(random_bytes(6));
    mkdir($dir, 0o700);
    file_put_contents("{$dir}/modulo.tsp", $tsp);
    $proceso = new Process(['npx', '--no-install', 'tsp', 'compile', "{$dir}/modulo.tsp", '--no-emit', '--warn-as-error'], base_path('schemas/typespec'));
    $proceso->setTimeout(120);
    $proceso->run();
    (new Filesystem)->remove($dir);

    return $proceso;
}

it('el compilador local es el que fija schemas/typespec/package.json', function () {
    $fijada = json_decode((string) file_get_contents(base_path('schemas/typespec/package.json')), true, flags: JSON_THROW_ON_ERROR)['devDependencies']['@typespec/compiler'];
    $proceso = new Process(['npx', '--no-install', 'tsp', '--version'], base_path('schemas/typespec'));
    $proceso->run();

    expect($fijada)->toMatch('/^\d+\.\d+\.\d+$/D')
        ->and($proceso->getExitCode())->toBe(0, $proceso->getErrorOutput())
        ->and(trim($proceso->getOutput()))->toBe($fijada);
})->skip(fn (): bool => seOmitePorHerramientaAusente(faltaParaCompilarTypeSpec()), 'compilar TypeSpec necesita node y el compilador instalado en schemas/typespec; en CI no se omite: falla');

it('el modulo.tsp de cada IR del corpus compila sin errores ni advertencias', function (string $ir) {
    $proceso = compilarTypeSpec(tspDe(emisoresIr($ir)));

    expect($proceso->getExitCode())->toBe(0, $proceso->getOutput().$proceso->getErrorOutput());
})->with(['veterinaria', 'minimo', 'multitenant_sin_rls'])
    ->skip(fn (): bool => seOmitePorHerramientaAusente(faltaParaCompilarTypeSpec()), 'compilar TypeSpec necesita node y el compilador instalado en schemas/typespec; en CI no se omite: falla');

it('compila un IR con palabras reservadas, valores que empiezan con dígito y defaults hostiles', function () {
    $proceso = compilarTypeSpec(tspDe(emisoresIrDe(tspIrHostil())));

    expect($proceso->getExitCode())->toBe(0, $proceso->getOutput().$proceso->getErrorOutput());
})->skip(fn (): bool => seOmitePorHerramientaAusente(faltaParaCompilarTypeSpec()), 'compilar TypeSpec necesita node y el compilador instalado en schemas/typespec; en CI no se omite: falla');

it('la compilación detecta un modulo.tsp roto (el test no pasa en vacío)', function () {
    $tsp = tspDe(emisoresIr('veterinaria'));
    $roto = str_replace('= Paciente_especie.`canino`;', '= Paciente_especie.`perro`;', $tsp, $reemplazos);
    $proceso = compilarTypeSpec($roto);

    expect($reemplazos)->toBe(1)
        ->and($proceso->getExitCode())->not->toBe(0)
        ->and($proceso->getOutput().$proceso->getErrorOutput())->toContain('perro');
})->skip(fn (): bool => seOmitePorHerramientaAusente(faltaParaCompilarTypeSpec()), 'compilar TypeSpec necesita node y el compilador instalado en schemas/typespec; en CI no se omite: falla');
```

`tests/Generador/Importador/ModuloTspDerivaTest.php`:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/Emisores/ApoyoTypeSpec.php';

/**
 * Candado de deriva entre el `modulo.tsp` emitido y el IR del que sale (patrón de `ContratoIrTspTest`).
 *
 * Compara NOMBRES de entidades, de campos y VALORES de enum, en los dos sentidos. `module verify` ya compara los
 * bytes contra lo que el emisor produce; este candado vigila al emisor mismo: que no se coma ni invente nada.
 */

/** @return array<string, mixed> */
function tspIrDelCorpus(string $nombre): array
{
    return json_decode((string) file_get_contents(base_path("tests/Generador/fixtures/ir/validos/{$nombre}.json")), true, flags: JSON_THROW_ON_ERROR);
}

it('el modulo.tsp emitido declara las mismas entidades, campos y valores de enum que su IR', function (string $nombre) {
    $ir = tspIrDelCorpus($nombre);
    $leido = leerModuloTsp(tspDe(emisoresIrDe($ir)));
    $diferencias = diferenciasModuloTsp(tspDe(emisoresIrDe($ir)), $ir);

    expect($diferencias)->toBe([], implode("\n", $diferencias))
        ->and(array_keys($leido['modelos']))->toBe(array_column($ir['entities'], 'name'));
})->with(['veterinaria', 'minimo', 'multitenant_sin_rls']);

it('el candado lee bien un IR con palabras reservadas y un default que imita una propiedad', function () {
    $ir = tspIrHostil();
    $tsp = tspDe(emisoresIrDe($ir));

    expect(diferenciasModuloTsp($tsp, $ir))->toBe([])
        ->and(leerModuloTsp($tsp)['modelos']['Record'])->toBe(array_column($ir['entities'][0]['fields'], 'name'))
        ->and(leerModuloTsp($tsp)['enums'])->toBe(['Record_enum' => ['3d', 'model', 'op', 'true', 'null']]);
});

it('el candado detecta lo que sobra o falta en el TypeSpec', function (Closure $mutar, array $esperado) {
    $ir = tspIrDelCorpus('veterinaria');
    $mutado = $mutar(tspDe(emisoresIrDe($ir)));

    expect(diferenciasModuloTsp($mutado, $ir))->toBe($esperado);
})->with([
    'propiedad quitada' => [
        fn (string $tsp) => str_replace("  `tutor_rut`: rut_cl;\n", '', $tsp),
        ['campos de Paciente: «tutor_rut» está en el IR y falta en el TypeSpec'],
    ],
    'propiedad agregada' => [
        fn (string $tsp) => str_replace("  `peso_kg`: decimal;\n", "  `peso_kg`: decimal;\n  `talla_cm`: decimal;\n", $tsp),
        ['campos de AtencionClinica: «talla_cm» está en el TypeSpec y falta en el IR'],
    ],
    'valor de enum agregado' => [
        fn (string $tsp) => str_replace("  `exotico`,\n", "  `exotico`,\n  `equino`,\n", $tsp),
        ['valores de Paciente_especie: «equino» está en el TypeSpec y falta en el IR'],
    ],
    'valor de enum quitado' => [
        fn (string $tsp) => str_replace("  `alta`,\n", '', $tsp),
        ['valores de Paciente_estado: «alta» está en el IR y falta en el TypeSpec'],
    ],
    'modelo renombrado' => [
        fn (string $tsp) => str_replace('model AtencionClinica {', 'model Atencion {', $tsp),
        [
            'entidades: «AtencionClinica» está en el IR y falta en el TypeSpec',
            'entidades: «Atencion» está en el TypeSpec y falta en el IR',
            'campos de AtencionClinica: «id» está en el IR y falta en el TypeSpec',
            'campos de AtencionClinica: «paciente_id» está en el IR y falta en el TypeSpec',
            'campos de AtencionClinica: «tenant_id» está en el IR y falta en el TypeSpec',
            'campos de AtencionClinica: «peso_kg» está en el IR y falta en el TypeSpec',
            'campos de AtencionClinica: «dosis_mg_por_kg» está en el IR y falta en el TypeSpec',
            'campos de AtencionClinica: «diagnostico» está en el IR y falta en el TypeSpec',
        ],
    ],
    'enum de más' => [
        fn (string $tsp) => $tsp."\nenum Paciente_sexo {\n  `macho`,\n}\n",
        ['enums: «Paciente_sexo» está en el TypeSpec y falta en el IR'],
    ],
]);

it('el candado detecta lo que el IR tiene y el TypeSpec no', function (Closure $mutar, array $esperado) {
    $ir = tspIrDelCorpus('veterinaria');
    $tsp = tspDe(emisoresIrDe($ir));

    expect(diferenciasModuloTsp($tsp, $mutar($ir)))->toBe($esperado);
})->with([
    'campo nuevo en el IR' => [
        function (array $ir) {
            $ir['entities'][1]['fields'][] = ['name' => 'talla_cm', 'type' => 'int'];

            return $ir;
        },
        ['campos de AtencionClinica: «talla_cm» está en el IR y falta en el TypeSpec'],
    ],
    'valor de enum nuevo en el IR' => [
        function (array $ir) {
            $ir['entities'][0]['fields'][4]['values'][] = 'equino';

            return $ir;
        },
        ['valores de Paciente_especie: «equino» está en el IR y falta en el TypeSpec'],
    ],
    'entidad nueva en el IR' => [
        function (array $ir) {
            $ir['entities'][] = ['name' => 'Vacuna', 'fields' => [['name' => 'id', 'type' => 'uuid']]];

            return $ir;
        },
        [
            'entidades: «Vacuna» está en el IR y falta en el TypeSpec',
            'campos de Vacuna: «id» está en el IR y falta en el TypeSpec',
        ],
    ],
    'campo que deja de ser enum en el IR' => [
        function (array $ir) {
            $ir['entities'][0]['fields'][4]['type'] = 'string';

            return $ir;
        },
        ['enums: «Paciente_especie» está en el TypeSpec y falta en el IR'],
    ],
]);
```

Antes de empezar, comprobar la herramienta (si falta `node_modules`, instalarla; no se versiona):
`test -x schemas/typespec/node_modules/.bin/tsp || npm ci --ignore-scripts --no-audit --no-fund --prefix schemas/typespec`
y `(cd schemas/typespec && npx --no-install tsp --version)` → `1.18.0`.

Verificación:
1. Rojo antes de crear el emisor (con los cuatro archivos de test y el dorado ya escritos):
   `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores/TypeSpecModuloEmitterTest.php tests/Generador/Importador/ModuloTspCompilaTest.php tests/Generador/Importador/ModuloTspDerivaTest.php`
   → falla (`Class "Generador\Importador\Emisor\TypeSpecModuloEmitter" not found`).
2. Verde después: mismo comando → salida 0, **ningún test omitido** (`skipped` no aparece en el resumen: si aparece,
   falta el compilador y hay que instalarlo con el `npm ci` de arriba).
3. `sha256sum tests/Generador/fixtures/emisores-tsp/veterinaria/modulo.tsp` → el hash de arriba.
4. `php vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors`.
5. `php vendor/bin/pint --test generador tests/Generador/Importador` → `{"tool":"pint","result":"passed"}`.

Criterios de aceptación: el emisor produce el dorado de `veterinaria` byte a byte; los tres IR del corpus y el IR
hostil (palabras reservadas, valores que empiezan con dígito, default con comillas/`$`/saltos/`*/`) compilan con
`npx --no-install tsp compile <archivo> --no-emit --warn-as-error` y el compilador fijado; la compilación de control
(default que apunta a un valor de enum inexistente) falla; el candado no encuentra diferencias entre cada `.tsp`
emitido y su IR y detecta cada mutación en los dos sentidos; un IR manipulado después del validador no llega al
`.tsp`. Ningún archivo de `generador/Importador/Compilador.php` ni de `presets/` cambia en esta tarea.

## Tarea 3: registrar el emisor, `module add` no copia el `.tsp` y regenerar `veterinaria`

Las tres cosas van en el mismo commit: por separado dejan la suite en rojo.

Archivos:
- `generador/Importador/Compilador.php` — `use Generador\Importador\Emisor\TypeSpecModuloEmitter;` y
  `TypeSpecModuloEmitter::class,` como **última** entrada de `EMISORES` (después de `FastApiModuleEmitter::class`).
  Actualizar el docblock de la clase si enumera lo que se emite. `GENERADOR` no cambia.
- `generador/Consola/ComandoModule.php` — `use Generador\Importador\Emisor\TypeSpecModuloEmitter;` y, dentro del
  `foreach (array_keys($manifiesto['archivos']) as $ruta)` (`:224`), justo después de `$ruta = (string) $ruta;`:
  ```php
  if ($ruta === TypeSpecModuloEmitter::RUTA) {
      continue; // describe el módulo: se queda en presets/modulos/<slug>, igual que modulo.ir.json
  }
  ```
  No entra en `$copias` ni en `$omitidos`.
- `presets/modulos/veterinaria/` — regenerar con el comando real (abajo). Solo deben cambiar `manifest.json` (una
  entrada nueva `"modulo.tsp": "<sha256>"` en `archivos`) y aparecer `modulo.tsp`.
- `docs/superpowers/specs/2026-11-26-scaffold-import-design.md` — en «6. Fuera de alcance de esta entrega», cambiar la
  línea ``- `modulo.tsp` por módulo y `frontend/` (Inertia/Astro/Tauri) dentro del módulo.`` por
  ``- `frontend/` (Inertia/Astro/Tauri) dentro del módulo. (`modulo.tsp` por módulo: hecho en el carril `import-modulo-tsp`; se deriva del IR, que sigue siendo la fuente de verdad.)``
  No tocar nada más del spec.
- Tests: agregar a `tests/Generador/Importador/CompiladorTest.php`, `tests/Generador/Importador/ModuleAddTest.php` y
  `tests/Generador/ModuloVeterinariaVersionadoTest.php`.

Tests primero.

`tests/Generador/Importador/CompiladorTest.php` — agregar `use Generador\Importador\Emisor\TypeSpecModuloEmitter;`
(orden alfabético, después de `use Generador\Importador\Emisor\Emisor;`) y, al final del archivo:

```php
it('el compilador emite modulo.tsp al final del orden fijo y lo declara en el manifiesto', function (string $nombre) {
    $emitidos = (new Compilador)->emitirEnMemoria(irParaCompilar($nombre));
    $manifiesto = json_decode($emitidos['manifest.json'], true, flags: JSON_THROW_ON_ERROR);
    $delEmisor = (new TypeSpecModuloEmitter)->emitir(irParaCompilar($nombre))[0];

    expect(Compilador::EMISORES[array_key_last(Compilador::EMISORES)])->toBe(TypeSpecModuloEmitter::class)
        ->and($delEmisor->ruta)->toBe('modulo.tsp')
        ->and($emitidos['modulo.tsp'])->toBe($delEmisor->contenido)
        ->and($manifiesto['archivos']['modulo.tsp'])->toBe(hash('sha256', $delEmisor->contenido));
})->with(['veterinaria', 'minimo', 'multitenant_sin_rls']);

it('module verify detecta un modulo.tsp editado, borrado o editado con el hash del manifiesto al día', function (Closure $alterar, string $codigo) {
    (new Compilador)->compilar(irParaCompilar(), $this->raiz, false);
    $alterar("{$this->raiz}/veterinaria");

    $p = new Process([PHP_BINARY, base_path('bin/scaffold'), 'module', 'verify', 'veterinaria', '--json'], base_path(), ['SCAFFOLD_MODULOS_DIR' => $this->raiz]);
    $p->run();
    $errores = json_decode($p->getOutput(), true)['errores'];

    expect($p->getExitCode())->toBe(1)
        ->and($errores)->toHaveCount(1)
        ->and($errores[0]['ruta'])->toBe('modulo.tsp')
        ->and($errores[0]['codigo'])->toBe($codigo);
})->with([
    'editado' => [fn (string $dir) => file_put_contents("{$dir}/modulo.tsp", "\nmodel Colado {}\n", FILE_APPEND), 'archivo_alterado'],
    'borrado' => [fn (string $dir) => unlink("{$dir}/modulo.tsp"), 'archivo_ausente'],
    'editado y con el hash al día' => [function (string $dir) {
        file_put_contents("{$dir}/modulo.tsp", "\nmodel Colado {}\n", FILE_APPEND);
        $manifiesto = json_decode((string) file_get_contents("{$dir}/manifest.json"), true, flags: JSON_THROW_ON_ERROR);
        $manifiesto['archivos']['modulo.tsp'] = hash_file('sha256', "{$dir}/modulo.tsp");
        file_put_contents("{$dir}/manifest.json", json_encode($manifiesto, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_THROW_ON_ERROR)."\n");
    }, 'no_determinista'],
]);
```

`tests/Generador/Importador/ModuleAddTest.php` — agregar al final:

```php
it('modulo.tsp describe el módulo: no se copia al proyecto ni figura como omitido', function () {
    $conPy = proyectoParaModuleAdd(true);
    $p = scaffoldDeModuleAdd($this->modulos, 'module', 'add', 'veterinaria', '--proyecto='.$conPy, '--json');
    $salida = json_decode($p->getOutput(), true);

    expect(archivosDelModuloVeterinaria($this->modulos))->toHaveKey('modulo.tsp')
        ->and($p->getExitCode())->toBe(0, $p->getErrorOutput())
        ->and($salida['archivos'])->not->toContain('modulo.tsp')
        ->and($salida['omitidos'])->toBe([])
        ->and(file_exists("{$conPy}/modulo.tsp"))->toBeFalse()
        ->and(Meta::leer($conPy)['modulos']['veterinaria']['archivos'])->not->toContain('modulo.tsp')
        ->and(trim(gitDeModuleAdd($conPy, 'ls-files', '--others', '--exclude-standard', '--', '*.tsp')->getOutput()))->toBe('');
    (new Filesystem)->remove($conPy);
})->skip(fn (): bool => seOmitePorHerramientaAusente((new ExecutableFinder)->find('git') === null ? 'git' : null), 'module add exige git');
```

`tests/Generador/ModuloVeterinariaVersionadoTest.php` — agregar `require_once __DIR__.'/Importador/Emisores/ApoyoTypeSpec.php';`
después del bloque `use` y, al final del archivo:

```php
it('el módulo versionado trae su modulo.tsp: declarado en el manifiesto, igual al dorado y sin deriva contra su IR', function () {
    $dir = base_path('presets/modulos/veterinaria');
    $manifiesto = json_decode((string) file_get_contents("{$dir}/manifest.json"), true, flags: JSON_THROW_ON_ERROR);
    $ir = json_decode((string) file_get_contents("{$dir}/modulo.ir.json"), true, flags: JSON_THROW_ON_ERROR);
    $tsp = (string) file_get_contents("{$dir}/modulo.tsp");

    expect($manifiesto['archivos']['modulo.tsp'] ?? null)->toBe(hash('sha256', $tsp))
        ->and($tsp)->toBe((string) file_get_contents(base_path('tests/Generador/fixtures/emisores-tsp/veterinaria/modulo.tsp')))
        ->and(diferenciasModuloTsp($tsp, $ir))->toBe([]);
});
```

Regeneración (comando real, después de registrar el emisor):

```bash
php bin/scaffold import --desde-ir=tests/Generador/fixtures/ir/validos/veterinaria.json --reemplazar --json
php bin/scaffold module verify veterinaria --json
git status --short presets/modulos/veterinaria
```

Salida esperada: el `import` sale 0 con `"ok": true` y `modulo.tsp` en `archivos`; `module verify` imprime
`{"ok": true, "command": "module verify", "slug": "veterinaria", "errores": []}` (salida 0); `git status` lista
**solo** ` M presets/modulos/veterinaria/manifest.json` y `?? presets/modulos/veterinaria/modulo.tsp`. Si aparece
cualquier otro archivo, parar: el emisor nuevo no puede cambiar lo que emiten los demás.
`sha256sum presets/modulos/veterinaria/modulo.tsp` → `5e1b69683f0da0cd8269778f4f7ce26f5b8dc6f9b4023d2ed5158c935e5fd745`.

Verificación:
1. Rojo, con los tests agregados y antes de tocar `generador/` y `presets/`:
   `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/CompiladorTest.php tests/Generador/Importador/ModuleAddTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php`
   → falla (no hay `modulo.tsp` en lo emitido ni en el preset).
2. Verde después de los tres cambios y la regeneración: mismo comando → salida 0.
3. `php bin/scaffold module verify veterinaria --json` → `"ok": true`, `"errores": []`, salida 0.
4. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/PhpstanExcluyeLoEmitidoDeModulosTest.php tests/Generador/ModulosPortablesTest.php`
   → salida 0.
5. `php vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors`.
6. `php vendor/bin/pint --test generador tests/Generador` → `passed`.

Criterios de aceptación: `Compilador::EMISORES` termina en `TypeSpecModuloEmitter::class`; `modulo.tsp` figura en
`manifest.archivos` con su sha256; `module verify` da `archivo_alterado` si se edita, `archivo_ausente` si se borra
y `no_determinista` si se edita y se actualiza el hash; `module add` no copia `modulo.tsp` al proyecto, no lo lista
en `archivos` ni en `omitidos` y sigue pasando sus tests de antes; `presets/modulos/veterinaria` verifica y su
`modulo.tsp` es el dorado.

## Tarea 4: el CI instala el compilador TypeSpec fijado

`ModuloTspCompilaTest` no se omite en CI: sin este paso el job «tests» quedaría en rojo en el primer push.

Archivos:
- `.github/workflows/ci.yml` — en el job `tests`, justo **antes** del paso `- name: Pest` (`:151`), agregar:
  ```yaml
      # ModuloTspCompilaTest compila el modulo.tsp que emite `scaffold import` con el compilador
      # fijado en schemas/typespec/package.json; sin node_modules ese test falla en CI (no se
      # omite). `--ignore-scripts`: ningún paquete ejecuta código al instalarse. El `if` es
      # porque ci.yml viaja al proyecto generado, que no trae schemas/typespec.
      - name: Compilador TypeSpec fijado (lo usa ModuloTspCompilaTest)
        run: |
          if [ -f schemas/typespec/package-lock.json ]; then
              npm ci --ignore-scripts --no-audit --no-fund --prefix schemas/typespec
          fi
  ```
  (misma sangría que los demás pasos del job; no tocar ningún otro paso ni job).
- `tests/Generador/CiInstalaElCompiladorTypeSpecTest.php` (nuevo; en `tests/Generador` porque nombra `schemas/`, que
  es del scaffold).

Test primero — `tests/Generador/CiInstalaElCompiladorTypeSpecTest.php`:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * `ModuloTspCompilaTest` compila el `modulo.tsp` emitido con el compilador de `schemas/typespec`. En CI ese test
 * no se omite (ver `seOmitePorHerramientaAusente`): si el job no instala el compilador, falla. Y la instalación
 * tiene que ser la del lock, sin scripts de paquetes, y no romper el CI del proyecto generado (ci.yml viaja; el
 * directorio `schemas/typespec` no).
 */
it('el job «tests» de ci.yml instala el compilador TypeSpec del lock, sin scripts, entre Node y Pest', function () {
    $pasos = array_values(Yaml::parseFile(base_path('.github/workflows/ci.yml'))['jobs']['tests']['steps']);
    $primero = function (Closure $es) use ($pasos): ?int {
        foreach ($pasos as $indice => $paso) {
            if ($es($paso)) {
                return $indice;
            }
        }

        return null;
    };
    $node = $primero(fn (array $paso): bool => str_starts_with((string) ($paso['uses'] ?? ''), 'actions/setup-node@'));
    $tsp = $primero(fn (array $paso): bool => str_contains((string) ($paso['run'] ?? ''), 'schemas/typespec'));
    $pest = $primero(fn (array $paso): bool => str_contains((string) ($paso['run'] ?? ''), 'vendor/bin/pest'));

    expect($node)->not->toBeNull()
        ->and($pest)->not->toBeNull()
        ->and($tsp)->not->toBeNull('el job «tests» no instala el compilador de schemas/typespec: ModuloTspCompilaTest fallaría en CI')
        ->and($tsp)->toBeGreaterThan((int) $node)
        ->and($tsp)->toBeLessThan((int) $pest);

    $orden = (string) $pasos[(int) $tsp]['run'];

    expect($orden)->toContain('npm ci --ignore-scripts')
        ->and($orden)->toContain('--prefix schemas/typespec')
        ->and($orden)->toContain('if [ -f schemas/typespec/package-lock.json ]; then')
        ->and($orden)->not->toContain('npm install')
        ->and($orden)->not->toContain('npx');
});

it('el lock de schemas/typespec fija la misma versión del compilador que package.json', function () {
    $paquete = json_decode((string) file_get_contents(base_path('schemas/typespec/package.json')), true, flags: JSON_THROW_ON_ERROR);
    $lock = json_decode((string) file_get_contents(base_path('schemas/typespec/package-lock.json')), true, flags: JSON_THROW_ON_ERROR);
    $fijada = $paquete['devDependencies']['@typespec/compiler'];

    expect($fijada)->toMatch('/^\d+\.\d+\.\d+$/D')
        ->and($lock['packages']['node_modules/@typespec/compiler']['version'] ?? null)->toBe($fijada);
});
```

Verificación:
1. Rojo antes de editar `ci.yml`: `php -d memory_limit=1G vendor/bin/pest tests/Generador/CiInstalaElCompiladorTypeSpecTest.php`
   → falla («el job «tests» no instala el compilador de schemas/typespec»).
2. Verde después: mismo comando → salida 0.
3. Los candados existentes del CI siguen en verde:
   `php -d memory_limit=1G vendor/bin/pest tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Generador/LosCandadosDelNucleoNoViajanTest.php tests/Generador/CiDelNucleoTest.php`
   → salida 0.
4. El comando del paso funciona tal cual (en un directorio temporal, no en el worktree):
   `d=$(mktemp -d) && mkdir -p "$d/schemas/typespec" && cp schemas/typespec/package.json schemas/typespec/package-lock.json "$d/schemas/typespec/" && (cd "$d" && npm ci --ignore-scripts --no-audit --no-fund --prefix schemas/typespec && test -x schemas/typespec/node_modules/.bin/tsp); echo $?; rm -rf "$d"`
   → `added 61 packages` y `0`.

Criterios de aceptación: el paso existe en el job `tests`, después de `actions/setup-node` y antes de Pest; instala
con `npm ci --ignore-scripts --prefix schemas/typespec` (nunca `npm install` ni `npx`); no hace nada si
`schemas/typespec/package-lock.json` no existe; el lock fija la misma versión que `package.json`.

## Tarea 5: suite completa, escáneres y cierre

1. `php -d memory_limit=1G vendor/bin/pest --testsuite=Generador` → salida 0 (una sola suite pesada a la vez).
2. `php vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors`.
3. `php vendor/bin/pint --test generador tests` → `{"tool":"pint","result":"passed"}`.
4. `php bin/scaffold module verify veterinaria --json` → `"ok": true`.
5. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-modulo-tsp final 'red-team-fuzzer .'`
6. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-modulo-tsp final 'universal-pattern-detector --with-semgrep .'`
7. Corregir cualquier hallazgo alto (salida 1) que toque archivos de este carril y repetir 1-4.
8. `git status --short` no muestra `schemas/typespec/node_modules`, `tsp-output` ni nada fuera de los archivos de
   las Tareas 1-4.

## Reglas para el constructor

- Registrar **cada** verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-modulo-tsp <N|final> [--rojo] '<comando>'`
  (no con `tee`); el test de cada tarea se registra primero con `--rojo` antes de escribir el código.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- No agregar dependencias composer ni npm; no tocar `schemas/typespec/package.json` ni su lock; no versionar
  `node_modules`. No tocar `presets/esquema.json`, `schemas/ir/*`, los demás emisores ni nada fuera de los archivos
  listados.
- El `.tsp` solo interpola valores que salen de `Esquema` (ya re-validados). No leer `ModuloIr::aArray()` desde el
  emisor. No interpolar `module.name`, `source.file` ni expresiones de reglas.
- `presets/modulos/veterinaria` se regenera **solo** con `php bin/scaffold import --desde-ir=… --reemplazar`; nunca a
  mano. Si el dorado y lo emitido difieren, se corrige el emisor, no el dorado.
- Los tests que ejecutan `npx` llevan `--no-install` y su `->skip(fn (): bool => seOmitePorHerramientaAusente(faltaParaCompilarTypeSpec()), …)`;
  nunca `exec`/`shell_exec` ni órdenes como cadena de shell (Symfony `Process` con arreglo).
- Sin push, sin CI remoto, sin servidores ni bases de datos: todo se verifica en local.
- Español en mensajes, comentarios y nombres de test.

## Fuera de alcance

- `business_rules` dentro del `.tsp` (la expresión es texto libre; hoy vive solo en el IR y en el servicio PHP).
- `module.name`, `module.version`, `source_stack`, `requires_presets` y `source` (procedencia) dentro del `.tsp`.
- Tomar el `.tsp` como entrada (`scaffold import --desde-tsp`), emisores `@typespec/json-schema`/OpenAPI, o cualquier
  dependencia npm nueva.
- Decoradores propios de Hefesto (`@clasificacion(…)`): exigirían una librería JS junto al módulo; la clasificación
  va en el comentario de documentación con el vocabulario del IR.
- Subir `Compilador::GENERADOR` a `scaffold-import/2` o migrar módulos viejos (solo existe `veterinaria`, que se
  regenera aquí).
- `frontend/` dentro del módulo, emisión Rust, parser OpenAPI, paneles B2B (siguen fuera, como en el spec).
- `CHANGELOG.md` (la rama `feature/scaffold-import` todavía no anota la feature ahí; lo hace el cierre de la rama).

PLAN_LISTO
