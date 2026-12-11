# Plan: emisores PHP de UI, autorización, tests y Python de `scaffold import` (carril 5)

Repo: worktree `/home/cesar/ai-worktrees/hefesto-import`, rama del carril `import-emisores-ui` (desde la rama
integradora `feature/scaffold-import` con el carril 1 terminado). Diseño (LEERLO ANTES DE EMPEZAR):
`docs/superpowers/specs/2026-11-26-scaffold-import-design.md`, secciones 1, 2 y 3. Entrada: `ModuloIr` ya validado
(carril 1). Salida: `list<ArchivoEmitido>` con rutas relativas a `presets/modulos/<slug>/`. **Ningún emisor escribe
a disco, ejecuta procesos ni lee el repo origen**: reciben el IR y devuelven texto.

## Diagnóstico

- Carril 1 ya commiteado (e1b504e): `generador/Importador/Ir/ModuloIr.php:40` `desdeArray(array, ValidadorIr)`,
  `:48` `slug()`, `:58` `nombre()`, `:71` `entidades(): list<array<string,mixed>>`, `:82` `aArray()` (de ahí salen
  `module.requires_presets`, `module.multi_tenant_key` y `module.name`). `ValidadorIr::delScaffold(string $raiz)`
  en `generador/Importador/Ir/ValidadorIr.php:61`. Corpus: `tests/Generador/fixtures/ir/validos/{veterinaria,minimo,multitenant_sin_rls}.json`.
  `tests/Generador/Importador/ValidadorIrTest.php:12` ya declara la función global `irDelCorpus()`: los helpers de
  este carril llevan prefijo `ui` para no redeclarar.
- `tests/Pest.php:16-18`: la suite `Generador` corre con `Tests\TestCase` (la app Laravel del scaffold arranca en
  cada test, sin base de datos disponible). Eso hace viable la **carga real** del recurso emitido (Tarea 3): la
  probé desde `scratch/carga/cargar.php` arrancando `bootstrap/app.php` del worktree: `form(Schema::make())`,
  `table(Table::make(new ListPaciente))`, `getPages()`, `Gate::getPolicyFor()` y `ejecutarTransicion()` corren sin
  panel montado y sin base (con un usuario de prueba que no consulta roles). No hace falta el plan B de PHPStan
  con neon temporal; igual verifiqué los goldens con PHPStan nivel 8 + larastan (`[OK] No errors`).
- Filament **5.11.0**, Laravel **13.42.0**, Pest **4.7.8**, Shield **4.2.0**, PHP 8.4 (`composer.lock`). API
  verificada en `vendor/filament`: `Schema::make(?HasSchemas)` (`schemas/src/Schema.php:73`), `Table::make(HasTable)`
  (`tables/src/Table.php:86`), `TextInput::numeric/integer/tel/step`, `Select::relationship` (`forms/src/Components/Select.php:798`),
  `Action::authorize/visible/requiresConfirmation/modalDescription`, `TextColumn::toggleable(isToggledHiddenByDefault:)`,
  `IconColumn::boolean`, `Textarea`, `Toggle`, `DatePicker`, `DateTimePicker`, `KeyValue`.
  Patrón a imitar: `app/Filament/Resources/UserResource.php` (`form(Schema $schema): Schema`, `table(Table $table): Table`,
  `recordActions`, `getPages()` con `UserResource/Pages/{List,Create,Edit}*`).
- **Descubrimiento de recursos anidados:** `app/Providers/Filament/AdminPanelProvider.php:152`
  `discoverResources(in: app_path('Filament/Resources'), …)` → `vendor/filament/filament/src/Panel/Concerns/HasComponents.php:515`
  recorre `allFiles()` (recursivo): `app/Filament/Resources/Modulos/<S>/<E>Resource.php` aparece en el panel.
  En cambio `app/Services/HeadlessApi/FilamentResourceInspector.php:319` hace `glob($directory.'/*Resource.php')`
  (solo primer nivel): un recurso de módulo **nunca** se expone por la API headless aunque su slug se agregue a
  `config/headless.php:51` (`allowed_resources`). Es el fail-closed que pide el diseño; la Tarea 3 lo deja con
  candado. Consecuencia (contradicción con el diseño §2 «Headless»): `expose_headless=true` en el IR **no se puede
  honrar** con esta ubicación; el emisor no hace nada distinto y los tests de módulo solo se emiten para entidades
  con `expose_headless=false`. Salida propuesta: si algún día se quiere exponer un módulo, el inspector tendrá que
  recorrer `Modulos/` (decisión de César, fuera de este carril).
- **Policies autodescubiertas, sin ServiceProvider:** `vendor/laravel/framework/src/Illuminate/Auth/Access/Gate.php:724-744`
  (`guessPolicyName`) para `App\Modulos\Veterinaria\Models\Paciente` prueba, de más específico a menos,
  `App\Modulos\Veterinaria\Models\Policies\PacientePolicy`, **`App\Modulos\Veterinaria\Policies\PacientePolicy`**,
  `App\Modulos\Policies\…`, `App\Policies\…`. No hay `guessPolicyNamesUsing` en `app/` ni en Shield. Comprobado en
  la carga real: `Gate::getPolicyFor(Paciente::class)` devuelve la policy emitida. El carril 6 **no** necesita
  registrar nada.
- **Shield / nomenclatura:** `config/filament-shield.php:57-58` separador `_`, caso `snake`; el sujeto es
  `class_basename` del modelo (`vendor/bezhansalleh/filament-shield/src/FilamentShield.php` `resolveSubject` +
  `format('snake')`) ⇒ `view_any_paciente`, `update_atencion_clinica` (= `Nombres::snake`). Ejemplo de policy:
  `app/Policies/OnboardingProgressPolicy.php`. `CLAUDE.md:39`: un Resource sin policy permite TODO.
- **Contradicción con el diseño §2 «Step-up MFA» («sin gate definido, Laravel niega»):** en este repo es falso
  para `super_admin`. `vendor/bezhansalleh/filament-shield/src/FilamentShieldServiceProvider.php:54-59` registra
  `Gate::before` que devuelve `true` a `super_admin` para **cualquier** habilidad (con `define_via_gate=true` en la
  config), también una que nadie definió. Medido: `Gate::allows('step-up-mfa')` = `true` para super_admin sin
  definirla. Salida: el emisor exige `Gate::has('step-up-mfa') && Gate::allows('step-up-mfa')`. `Gate::has`
  (`Gate.php:123`) solo es true si alguien hizo `Gate::define`. Lo cubre la Tarea 3.
- `vendor/spatie/laravel-permission/src/PermissionRegistrar.php:116-121`: el `Gate::before` de spatie llama
  `checkPermissionTo()` (consulta la base). Por eso el usuario de prueba de la carga real sobrescribe
  `can`, `hasRole` y `checkPermissionTo`.
- `vendor/hefesto/laravel-shared/src/Casts/EncryptedSeguro.php:44-51`: si no puede descifrar devuelve el valor
  crudo, así que leer el atributo del modelo **no** prueba que se cifró. El test emitido mira la columna cruda con
  `DB::table()` y exige `Crypt::decryptString(crudo) === plano`.
- `vendor/laravel/framework/src/Illuminate/Foundation/Testing/DatabaseMigrations.php:17-26`: el test de
  migraciones emitido usa `DatabaseMigrations` (el `down()`/`up()` en MariaDB cierra la transacción de
  `RefreshDatabase`); al terminar deja `RefreshDatabaseState::$migrated = false`, así que no rompe a los demás.
- `phpstan.neon:35-36` analiza `generador` y todo `presets/`. Los goldens van en `tests/Generador/fixtures/…` (no
  analizado) con sufijo **`.golden`**: si no, Pest tomaría `MigracionesTest.php`/`ModuloTest.php` del fixture como
  tests de la suite `Generador` y fallarían. Cuando un módulo emitido se commitee a `presets/modulos/`, PHPStan
  analizará sus `app/` y los modelos no resolverán por PSR-4: lo resuelve el carril 6 (excluir o mapear), no este.
- PHPStan **no** se puede acotar a `generador/Importador`: `phpstan analyse … generador/Importador` sale 1 por
  «Ignored error pattern … was not matched» (`phpstan.neon`, `ignoreErrors` de `presets/inertia-react`), aunque
  el código esté limpio (medido hoy; el plan del carril 1 tiene el mismo problema). Todas las verificaciones usan
  `./vendor/bin/phpstan analyse --memory-limit=2G` sin ruta: hoy da `[OK] No errors`.
- Pint (preset laravel, sin `pint.json`) ordena `use` con `strcasecmp` tras cambiar `\` por espacio: `Textarea`
  va antes que `TextInput` (un `sort()` por bytes los invierte). Todos los goldens pasan `pint --test`.
- Python: versiones del preset `presets/python-fastapi/archivos/services/automation/uv.lock` (fastapi 0.162.0,
  pydantic 2.14.2) y `data-py/uv.lock` (polars 1.44.2). Los goldens Python se importaron de verdad con esas
  versiones (`uv run --with …`): sin proveedor responde 503, con proveedor devuelve conteos, `extra="forbid"`
  rechaza `tutor_rut`; `ruff check` y `ruff format --check` limpios.
- **Contratos con el carril 4** (confirmados por su planificador vía el coordinador):
  1. Modelo `App\Modulos\<S>\Models\<E>` con `puedeTransicionar(string $destino): bool` y `transicionExigeMfa()`
     cuando hay `state_machine`. El recurso usa `puedeTransicionar`; la exigencia de MFA la fija el emisor desde el IR
     (`requires_step_up_mfa`) en cada acción, así que no depende de la firma de `transicionExigeMfa()`.
  2. Relación `belongsTo` con método `lcfirst(<target>)` (p. ej. `paciente()`), usada por `Select::relationship`.
  3. Scope de tenant: lee la clave desde el usuario autenticado; sin usuario, cero filas; **rechaza** crear o guardar
     con un tenant distinto del del usuario y deja la clave fuera de `$fillable`. Por eso las fábricas del test
     emitido crean cada fila autenticadas como un usuario de ese tenant (`<slugCamel>ComoTenant`, que restaura la
     sesión anterior) y el test MFA da al usuario el tenant del registro. El formulario Filament nunca muestra la
     clave: el cliente no elige su tenant.
  4. Columna `<campo>_hash` (64 hex) para cada `searchable_hash=true`; cast `EncryptedSeguro` en los cifrados; cast
     `array` en `json`; la PK uuid admite que la fije quien crea.
  5. Migraciones instaladas como `*_<slug>_<NNNN>_create_<tabla>_table.php`, una por tabla (diseño §2), con default
     de la columna de estado = `initial` (el formulario no la muestra).

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **Sí.** **Strategy**: cuatro algoritmos de emisión intercambiables
(`FilamentResourceEmitter`, `PoliticaEmitter`, `TestModuloEmitter`, `FastApiModuleEmitter`, más los dos del
carril 4) detrás de la misma interfaz `Emisor::emitir(ModuloIr): list<ArchivoEmitido>`; el carril 6 (contexto)
los recorre sin saber cuál es cuál. Regla de conveniencia (`claude-arquitecto.sh patron strategy`): «Conveniente
cuando un switch/match evalúa tipos o estados con 3 o más ramas, o hay un mapa de reglas de negocio con 3+
entradas». Aquí hay 6 estrategias. Enlace: https://refactoring.guru/es/design-patterns/strategy

Dentro de cada emisor **no** se agregan más patrones: el mapeo tipo IR → componente es un `match` simple.

## Reglas comunes de emisión (valen para las Tareas 2-5)

- Todo nombre que termina en código se revalida antes de interpolarse aunque el IR ya venga validado (defensa en
  profundidad): entidades con `Nombres::snake()` (lanza si no es `^[A-Z][A-Za-z0-9]*$`), slug con
  `Nombres::studly()` (ambos lanzan `\InvalidArgumentException`), campos/tablas/FK con `ReglasUi::identificador()` (`^[a-z][a-z0-9_]*$`), valores de enum y
  estados con `ReglasUi::valorEnum()` (`^[a-z0-9_]{1,63}$`); `ReglasUi` lanza `ErrorDeEmision`. Texto libre (`module.name`) entra **solo** vía
  `ReglasUi::literalPhp()` (`var_export`) y nunca en comentarios ni en Python.
- Orden: entidades en el orden del IR; campos en el orden del IR; transiciones en el orden del IR. Mismo IR ⇒
  mismos bytes. Cada archivo termina con exactamente un `\n`. Sangría de 4 espacios. Sin marcas de tiempo.
- Importaciones PHP: exactamente las clases usadas, sin duplicados, ordenadas con `ReglasUi::lineasUse()`.
- Nombres derivados: `<S>` = `Nombres::studly(slug)`; `<E>` = nombre de entidad; `<m>` = `Nombres::snake(<E>)`;
  `<slugCamel>` = `lcfirst(<S>)`.

## Tarea 1: contrato compartido y `ReglasUi`

Archivos (los cuatro primeros **solo si no existen**; el carril 4 crea los mismos con contenido idéntico byte a
byte; si ya existen y difieren, detenerse y avisar, no sobrescribir). Texto final fijado por el carril 4 (copiado de
`_planes/import/import-emisores-datos/scratch/compartidos/`; sha256 ArchivoEmitido `d6e2b11c…a14e`, Emisor
`ceca28be…ed7e`, ErrorDeEmision `4bc3eec5…c773`, Nombres `95a6e4a9…2800`):

- `generador/Importador/Emisor/ArchivoEmitido.php`:
```php
<?php

declare(strict_types=1);

namespace Generador\Importador\Emisor;

/** Archivo que un emisor produce, relativo a la raíz del módulo (presets/modulos/<slug>/). */
final class ArchivoEmitido
{
    public function __construct(
        public readonly string $ruta,
        public readonly string $contenido,
    ) {
        if ($ruta === '' || str_starts_with($ruta, '/') || str_contains($ruta, '..') || preg_match('#^[A-Za-z0-9_./-]+$#D', $ruta) !== 1) {
            throw new \InvalidArgumentException("Ruta emitida inválida: {$ruta}");
        }
    }
}
```
- `generador/Importador/Emisor/Emisor.php`:
```php
<?php

declare(strict_types=1);

namespace Generador\Importador\Emisor;

use Generador\Importador\Ir\ModuloIr;

interface Emisor
{
    /** @return list<ArchivoEmitido> */
    public function emitir(ModuloIr $ir): array;
}
```
- `generador/Importador/Emisor/Nombres.php`:
```php
<?php

declare(strict_types=1);

namespace Generador\Importador\Emisor;

/** Conversión de nombres del IR a nombres PHP del módulo emitido. */
final class Nombres
{
    /** veterinaria_pro → VeterinariaPro */
    public static function studly(string $snake): string
    {
        if (preg_match('/^[a-z][a-z0-9_]*$/D', $snake) !== 1) {
            throw new \InvalidArgumentException("Nombre snake inválido: {$snake}");
        }

        return str_replace(' ', '', ucwords(str_replace('_', ' ', $snake)));
    }

    /** AtencionClinica → atencion_clinica */
    public static function snake(string $studly): string
    {
        if (preg_match('/^[A-Z][A-Za-z0-9]*$/D', $studly) !== 1) {
            throw new \InvalidArgumentException("Nombre studly inválido: {$studly}");
        }

        return strtolower((string) preg_replace('/(?<!^)[A-Z]/', '_$0', $studly));
    }

    /** veterinaria → App\Modulos\Veterinaria */
    public static function espacioDeModulo(string $slug): string
    {
        return 'App\\Modulos\\'.self::studly($slug);
    }
}
```
- `generador/Importador/Emisor/ErrorDeEmision.php`:
```php
<?php

declare(strict_types=1);

namespace Generador\Importador\Emisor;

final class ErrorDeEmision extends \RuntimeException {}
```
- `generador/Importador/Emisor/ReglasUi.php` — `final class ReglasUi` (solo métodos estáticos puros):
  - `identificador(string $s): string` — devuelve `$s` o lanza `ErrorDeEmision` si no cumple `/^[a-z][a-z0-9_]*$/D` (con `D`: sin `D`, `"ab\n"` pasaría).
  - `valorEnum(string $s): string` — ídem con `/^[a-z0-9_]{1,63}$/D`.
  - `literalPhp(string|int|float|bool $v): string` — `var_export($v, true)`.
  - `etiqueta(string $snake): string` — `ucfirst(str_replace('_', ' ', self::identificador-o-valorEnum))`:
    `'dosis_mg_por_kg'` → `'Dosis mg por kg'`, `'exotico'` → `'Exotico'` (acepta lo que acepta `valorEnum`).
  - `etiquetaDeEntidad(string $studly): string` — `ucfirst(str_replace('_', ' ', Nombres::snake($studly)))`:
    `'AtencionClinica'` → `'Atencion clinica'`.
  - `kebab(string $snake): string` — `str_replace('_', '-', self::identificador($snake))`.
  - `esCifrado(array $campo): bool` — `security.storage === 'encrypted_seguro'`.
  - `esPersonal(array $campo): bool` — `esCifrado` o `security.classification` ∉ {`public`, `internal`}.
  - `esHash(array $campo): bool` — `str_ends_with(name, '_hash')`.
  - `primaria(array $entidad): array` — el campo con `primary === true` (el validador garantiza uno).
  - `claveTenant(ModuloIr $ir): ?string` — `module.multi_tenant_key`.
  - `entidad(ModuloIr $ir, string $nombre): array` — lanza `ErrorDeEmision` si no existe.
  - `belongsToDe(array $entidad, string $campo): ?array` — la relación `belongsTo` cuya `foreign_key === $campo`, o null.
  - `campoTitulo(array $entidad): string` — primer campo (orden IR) no primario, `type === 'string'`,
    `storage === 'plain'` y clasificación `public|internal`; si no hay, el nombre de la primaria.
  - `ordenTopologico(ModuloIr $ir): list<array<string,mixed>>` — entidades con los destinos `belongsTo` antes que
    quien los referencia (Kahn; empate = orden del IR; auto-referencias ignoradas; si queda un ciclo, el resto va
    en orden del IR al final).
  - `lineasUse(list<string> $clases): string` — únicas, ordenadas con
    `strcasecmp(str_replace('\\', ' ', $a), str_replace('\\', ' ', $b))`, una línea `use X;` por clase, unidas
    con `"\n"` (sin `\n` final).
  - `@param array<string, mixed>` en todo `array $campo|$entidad`; PHPStan nivel 8 sin `@phpstan-ignore`.

Test primero — `tests/Generador/Importador/Emisores/ayuda-emisores-ui.php` (helpers, **no** es un test):

```php
<?php

declare(strict_types=1);

// Helpers de los tests de los emisores de UI (carril import-emisores-ui). No es un test:
// cada *Test.php de esta carpeta lo carga con require_once.

use Generador\Importador\Emisor\ArchivoEmitido;
use Generador\Importador\Ir\ModuloIr;
use Generador\Importador\Ir\ValidadorIr;
use Symfony\Component\Process\Process;

/**
 * IR del corpus (veterinaria por omisión), mutado en memoria antes de validarlo.
 *
 * @param  (Closure(array<string, mixed>): array<string, mixed>)|null  $mutar
 */
function uiIr(?Closure $mutar = null, string $archivo = 'veterinaria.json'): ModuloIr
{
    $ir = json_decode((string) file_get_contents(base_path("tests/Generador/fixtures/ir/validos/{$archivo}")), true, flags: JSON_THROW_ON_ERROR);

    if ($mutar !== null) {
        $ir = $mutar($ir);
    }

    return ModuloIr::desdeArray($ir, ValidadorIr::delScaffold(base_path()));
}

/**
 * Campo público y en claro para agregar en mutaciones.
 *
 * @param  array<string, mixed>  $extra
 * @return array<string, mixed>
 */
function uiCampo(string $nombre, string $tipo, array $extra = []): array
{
    return $extra + [
        'name' => $nombre,
        'type' => $tipo,
        'nullable' => true,
        'security' => [
            'classification' => 'public',
            'storage' => 'plain',
            'searchable_hash' => false,
            'arcop_exportable' => false,
            'arcop_erasable' => 'not_applicable',
        ],
    ];
}

/**
 * @param  list<ArchivoEmitido>  $archivos
 * @return array<string, string>
 */
function uiPorRuta(array $archivos): array
{
    $mapa = [];

    foreach ($archivos as $archivo) {
        $mapa[$archivo->ruta] = $archivo->contenido;
    }

    return $mapa;
}

function uiGolden(string $ruta): string
{
    return (string) file_get_contents(base_path("tests/Generador/fixtures/emisores-ui/veterinaria/{$ruta}.golden"));
}

/**
 * Escribe el contenido en un temporal con la extensión dada y corre el comando con la ruta al final.
 *
 * @param  list<string>  $comando
 */
function uiChequear(string $contenido, string $extension, array $comando): Process
{
    $tmp = sys_get_temp_dir().'/emisor-ui-'.bin2hex(random_bytes(6)).'.'.$extension;
    file_put_contents($tmp, $contenido);
    $proceso = new Process([...$comando, $tmp]);
    $proceso->run();
    unlink($tmp);

    return $proceso;
}

/** El cuerpo de un método emitido, desde su firma hasta la firma siguiente. */
function uiMetodo(string $codigo, string $metodo): string
{
    $inicio = strpos($codigo, "function {$metodo}(");
    expect($inicio)->not->toBeFalse();
    $fin = strpos($codigo, 'function ', (int) $inicio + 10);

    return substr($codigo, (int) $inicio, $fin === false ? null : $fin - (int) $inicio);
}
```

`tests/Generador/Importador/Emisores/ReglasUiTest.php`:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ayuda-emisores-ui.php';

use Generador\Importador\Emisor\ArchivoEmitido;
use Generador\Importador\Emisor\ErrorDeEmision;
use Generador\Importador\Emisor\Nombres;
use Generador\Importador\Emisor\ReglasUi;

it('ArchivoEmitido rechaza rutas vacías, absolutas, con .. o caracteres raros', function (string $ruta) {
    expect(fn () => new ArchivoEmitido($ruta, 'x'))->toThrow(InvalidArgumentException::class);
})->with(['', '/etc/passwd', '../fuera.php', 'a/../b.php', 'a b.php', "a\nb.php", "a.php\n", 'a;b.php']);

it('ArchivoEmitido acepta una ruta relativa normal', function () {
    expect((new ArchivoEmitido('app/Modulos/X/Policies/YPolicy.php', 'c'))->ruta)->toBe('app/Modulos/X/Policies/YPolicy.php');
});

it('Nombres convierte y rechaza lo que no es un nombre', function () {
    expect(Nombres::studly('atencion_clinica'))->toBe('AtencionClinica')
        ->and(Nombres::snake('AtencionClinica'))->toBe('atencion_clinica')
        ->and(Nombres::espacioDeModulo('veterinaria'))->toBe('App\\Modulos\\Veterinaria')
        ->and(fn () => Nombres::studly("x'); system('id"))->toThrow(InvalidArgumentException::class)
        ->and(fn () => Nombres::snake('A\\B'))->toThrow(InvalidArgumentException::class)
        ->and(fn () => Nombres::studly("ab\n"))->toThrow(InvalidArgumentException::class)
        ->and(fn () => Nombres::snake("Ab\n"))->toThrow(InvalidArgumentException::class);
});

it('identificador y valorEnum rechazan lo que podría romper el código emitido', function (string $malo) {
    expect(fn () => ReglasUi::identificador($malo))->toThrow(ErrorDeEmision::class)
        ->and(fn () => ReglasUi::valorEnum($malo))->toThrow(ErrorDeEmision::class);
})->with(["a'b", 'a b', 'a-b', 'A', '', "a\nb", "ab\n", 'a$b', str_repeat('a', 64).'\\']);

it('identificador y valorEnum aceptan lo válido', function () {
    expect(ReglasUi::identificador('tutor_rut'))->toBe('tutor_rut')
        ->and(ReglasUi::valorEnum('9_alta'))->toBe('9_alta');
});

it('literalPhp devuelve PHP válido que vuelve a ser el mismo texto aunque sea hostil', function () {
    $hostil = "Gestión ' \\ */ ?> \n {\$x} \"";
    $tmp = sys_get_temp_dir().'/literal-'.bin2hex(random_bytes(4)).'.php';
    file_put_contents($tmp, '<?php return '.ReglasUi::literalPhp($hostil).';');

    expect(require $tmp)->toBe($hostil)
        ->and(ReglasUi::literalPhp(true))->toBe('true')
        ->and(ReglasUi::literalPhp(42))->toBe('42');
    unlink($tmp);
});

it('etiquetas y kebab', function () {
    expect(ReglasUi::etiqueta('dosis_mg_por_kg'))->toBe('Dosis mg por kg')
        ->and(ReglasUi::etiqueta('exotico'))->toBe('Exotico')
        ->and(ReglasUi::etiquetaDeEntidad('AtencionClinica'))->toBe('Atencion clinica')
        ->and(ReglasUi::kebab('vet_pacientes'))->toBe('vet-pacientes');
});

it('clasifica campos cifrados, personales y hashes', function () {
    $paciente = ReglasUi::entidad(uiIr(), 'Paciente');
    $porNombre = array_column($paciente['fields'], null, 'name');

    expect(ReglasUi::esCifrado($porNombre['tutor_rut']))->toBeTrue()
        ->and(ReglasUi::esPersonal($porNombre['tutor_rut']))->toBeTrue()
        ->and(ReglasUi::esCifrado($porNombre['especie']))->toBeFalse()
        ->and(ReglasUi::esPersonal($porNombre['tenant_id']))->toBeFalse()
        ->and(ReglasUi::esHash(uiCampo('tutor_rut_hash', 'string')))->toBeTrue()
        ->and(ReglasUi::esHash($porNombre['tutor_rut']))->toBeFalse()
        ->and(ReglasUi::primaria($paciente)['name'])->toBe('id')
        ->and(ReglasUi::claveTenant(uiIr()))->toBe('tenant_id')
        ->and(fn () => ReglasUi::entidad(uiIr(), 'NoExiste'))->toThrow(ErrorDeEmision::class);
});

it('belongsToDe y campoTitulo', function () {
    $atencion = ReglasUi::entidad(uiIr(), 'AtencionClinica');
    $conNombre = uiIr(function (array $ir): array {
        $ir['entities'][0]['fields'][] = uiCampo('nombre', 'string');

        return $ir;
    });

    expect(ReglasUi::belongsToDe($atencion, 'paciente_id')['target'] ?? null)->toBe('Paciente')
        ->and(ReglasUi::belongsToDe($atencion, 'tenant_id'))->toBeNull()
        ->and(ReglasUi::campoTitulo(ReglasUi::entidad(uiIr(), 'Paciente')))->toBe('id')
        ->and(ReglasUi::campoTitulo(ReglasUi::entidad($conNombre, 'Paciente')))->toBe('nombre');
});

it('ordenTopologico pone primero el destino de cada belongsTo aunque el IR lo liste después', function () {
    $invertido = uiIr(function (array $ir): array {
        $ir['entities'] = array_reverse($ir['entities']);

        return $ir;
    });

    expect(array_column(ReglasUi::ordenTopologico($invertido), 'name'))->toBe(['Paciente', 'AtencionClinica'])
        ->and(array_column(ReglasUi::ordenTopologico(uiIr()), 'name'))->toBe(['Paciente', 'AtencionClinica']);
});

it('lineasUse ordena como Pint, sin duplicados', function () {
    expect(ReglasUi::lineasUse([
        'Filament\\Forms\\Components\\TextInput',
        'Filament\\Tables\\Table',
        'Filament\\Forms\\Components\\Textarea',
        'App\\X',
        'Filament\\Tables\\Columns\\TextColumn',
        'App\\X',
    ]))->toBe(implode("\n", [
        'use App\\X;',
        'use Filament\\Forms\\Components\\Textarea;',
        'use Filament\\Forms\\Components\\TextInput;',
        'use Filament\\Tables\\Columns\\TextColumn;',
        'use Filament\\Tables\\Table;',
    ]));
});
```

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores/ReglasUiTest.php` → verde.
2. `./vendor/bin/phpstan analyse --memory-limit=2G` (proyecto entero) → `[OK] No errors`.

Criterios: los cuatro archivos compartidos son byte a byte los fijados por el coordinador; `ReglasUi` sin efectos laterales.

## Tarea 2: `PoliticaEmitter`

Archivo: `generador/Importador/Emisor/PoliticaEmitter.php` — `final class PoliticaEmitter implements Emisor`.
Por entidad (orden IR) emite `app/Modulos/<S>/Policies/<E>Policy.php`, namespace `App\Modulos\<S>\Policies`,
imports `App\Modulos\<S>\Models\<E>` y `Illuminate\Foundation\Auth\User as AuthUser` (en ese orden, fijo).
Métodos: `viewAny`→`view_any_<m>`, `view`→`view_<m>`, `create`→`create_<m>`, `update`→`update_<m>`,
`delete`→`delete_<m>`, `deleteAny`→`delete_<m>`; y `transicionar`→`update_<m>` **solo** si `state_machine !== null`.
Los métodos con registro reciben `<E> $registro`. Docblock exacto de los goldens (cambiando slug/S/E).

Goldens (crear con este contenido exacto, sufijo `.golden`):

`tests/Generador/fixtures/emisores-ui/veterinaria/app/Modulos/Veterinaria/Policies/PacientePolicy.php.golden`:
```php
<?php

declare(strict_types=1);

namespace App\Modulos\Veterinaria\Policies;

use App\Modulos\Veterinaria\Models\Paciente;
use Illuminate\Foundation\Auth\User as AuthUser;

/**
 * Emitido por scaffold import desde modulo.ir.json (módulo veterinaria). No editar a mano.
 *
 * Nomenclatura Shield v4 del scaffold (separador «_», snake). Sin esta policy Filament
 * permitiría TODO sobre el recurso. Laravel la descubre sola: Gate::guessPolicyName prueba
 * App\Modulos\Veterinaria\Policies\PacientePolicy para App\Modulos\Veterinaria\Models\Paciente.
 */
class PacientePolicy
{
    public function viewAny(AuthUser $authUser): bool
    {
        return $authUser->can('view_any_paciente');
    }

    public function view(AuthUser $authUser, Paciente $registro): bool
    {
        return $authUser->can('view_paciente');
    }

    public function create(AuthUser $authUser): bool
    {
        return $authUser->can('create_paciente');
    }

    public function update(AuthUser $authUser, Paciente $registro): bool
    {
        return $authUser->can('update_paciente');
    }

    public function delete(AuthUser $authUser, Paciente $registro): bool
    {
        return $authUser->can('delete_paciente');
    }

    public function deleteAny(AuthUser $authUser): bool
    {
        return $authUser->can('delete_paciente');
    }

    public function transicionar(AuthUser $authUser, Paciente $registro): bool
    {
        return $authUser->can('update_paciente');
    }
}
```

`tests/Generador/fixtures/emisores-ui/veterinaria/app/Modulos/Veterinaria/Policies/AtencionClinicaPolicy.php.golden`:
```php
<?php

declare(strict_types=1);

namespace App\Modulos\Veterinaria\Policies;

use App\Modulos\Veterinaria\Models\AtencionClinica;
use Illuminate\Foundation\Auth\User as AuthUser;

/**
 * Emitido por scaffold import desde modulo.ir.json (módulo veterinaria). No editar a mano.
 *
 * Nomenclatura Shield v4 del scaffold (separador «_», snake). Sin esta policy Filament
 * permitiría TODO sobre el recurso. Laravel la descubre sola: Gate::guessPolicyName prueba
 * App\Modulos\Veterinaria\Policies\AtencionClinicaPolicy para App\Modulos\Veterinaria\Models\AtencionClinica.
 */
class AtencionClinicaPolicy
{
    public function viewAny(AuthUser $authUser): bool
    {
        return $authUser->can('view_any_atencion_clinica');
    }

    public function view(AuthUser $authUser, AtencionClinica $registro): bool
    {
        return $authUser->can('view_atencion_clinica');
    }

    public function create(AuthUser $authUser): bool
    {
        return $authUser->can('create_atencion_clinica');
    }

    public function update(AuthUser $authUser, AtencionClinica $registro): bool
    {
        return $authUser->can('update_atencion_clinica');
    }

    public function delete(AuthUser $authUser, AtencionClinica $registro): bool
    {
        return $authUser->can('delete_atencion_clinica');
    }

    public function deleteAny(AuthUser $authUser): bool
    {
        return $authUser->can('delete_atencion_clinica');
    }
}
```

Test primero — `tests/Generador/Importador/Emisores/PoliticaEmitterTest.php`:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ayuda-emisores-ui.php';

use Generador\Importador\Emisor\PoliticaEmitter;

it('emite una policy por entidad, igual al golden', function () {
    $archivos = uiPorRuta((new PoliticaEmitter)->emitir(uiIr()));

    expect(array_keys($archivos))->toBe([
        'app/Modulos/Veterinaria/Policies/PacientePolicy.php',
        'app/Modulos/Veterinaria/Policies/AtencionClinicaPolicy.php',
    ]);
    foreach ($archivos as $ruta => $contenido) {
        expect($contenido)->toBe(uiGolden($ruta));
    }
});

it('es determinista y cada policy compila', function () {
    $primera = uiPorRuta((new PoliticaEmitter)->emitir(uiIr()));

    expect(uiPorRuta((new PoliticaEmitter)->emitir(uiIr())))->toBe($primera);
    foreach ($primera as $ruta => $contenido) {
        $lint = uiChequear($contenido, 'php', [PHP_BINARY, '-l']);
        expect($lint->getExitCode())->toBe(0, $ruta.': '.$lint->getOutput());
    }
});

it('cada policy declara los cinco permisos Shield y transicionar solo con máquina de estados', function () {
    $archivos = uiPorRuta((new PoliticaEmitter)->emitir(uiIr()));
    $paciente = $archivos['app/Modulos/Veterinaria/Policies/PacientePolicy.php'];
    $atencion = $archivos['app/Modulos/Veterinaria/Policies/AtencionClinicaPolicy.php'];

    foreach (['view_any', 'view', 'create', 'update', 'delete'] as $accion) {
        expect(str_contains($paciente, "can('{$accion}_paciente')"))->toBeTrue($accion)
            ->and(str_contains($atencion, "can('{$accion}_atencion_clinica')"))->toBeTrue($accion);
    }
    expect(str_contains($paciente, 'function transicionar('))->toBeTrue()
        ->and(str_contains(uiMetodo($paciente, 'transicionar'), "can('update_paciente')"))->toBeTrue()
        ->and(str_contains($atencion, 'function transicionar('))->toBeFalse()
        ->and(str_contains(uiMetodo($paciente, 'deleteAny'), "can('delete_paciente')"))->toBeTrue();
});

it('el módulo mínimo produce una sola policy sin transicionar', function () {
    $archivos = uiPorRuta((new PoliticaEmitter)->emitir(uiIr(archivo: 'minimo.json')));

    expect(array_keys($archivos))->toBe(['app/Modulos/Notas/Policies/NotaPolicy.php'])
        ->and(str_contains($archivos['app/Modulos/Notas/Policies/NotaPolicy.php'], "can('view_any_nota')"))->toBeTrue()
        ->and(str_contains($archivos['app/Modulos/Notas/Policies/NotaPolicy.php'], 'transicionar'))->toBeFalse();
});
```

Verificación: `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores/PoliticaEmitterTest.php` → verde;
`./vendor/bin/phpstan analyse --memory-limit=2G` (proyecto entero) → `[OK] No errors`.

## Tarea 3: `FilamentResourceEmitter` + carga real en la app del scaffold

Archivo: `generador/Importador/Emisor/FilamentResourceEmitter.php` — `final class FilamentResourceEmitter implements Emisor`.
Por entidad (orden IR), cuatro archivos en este orden:
`app/Filament/Resources/Modulos/<S>/<E>Resource.php`, `…/<E>Resource/Pages/List<E>.php`, `…/Create<E>.php`, `…/Edit<E>.php`
(sin plurales: no depender del inflector). Las páginas son exactamente las de los goldens cambiando nombres.

Recurso — propiedades: `$model`, `$navigationIcon = 'heroicon-o-rectangle-stack'`, `$navigationGroup =
literalPhp(module.name)`, `$navigationLabel = literalPhp(etiquetaDeEntidad(E))`, `$modelLabel =
literalPhp(strtolower(etiquetaDeEntidad(E)))`, `$slug = 'modulos/<kebab(slug)>/<kebab(table)>'`.

Formulario — `$schema->columns(2)->components([...])`, un componente por línea, forma
`<Clase>::make('<campo>')->label(<lit etiqueta>)<tipo>[->default(<lit>)][->required()],`. Se **omiten**: la
primaria, `multi_tenant_key`, el campo de `state_machine` (solo cambia por transición), todo `esHash`.
`<tipo>` según `type`:

| type | componente y `<tipo>` |
|---|---|
| FK de un `belongsTo` (cualquier type) | `Select` · label = `etiquetaDeEntidad(target)` · `->relationship('<lcfirst(target)>', '<campoTitulo(target)>')` |
| `uuid` (no FK) | `TextInput` · `->uuid()` |
| `string` | `TextInput` · `->maxLength(<length ?? 255>)` |
| `email` | `TextInput` · `->email()->maxLength(<length ?? 255>)` |
| `rut_cl` | `TextInput` · `->maxLength(12)->regex('/^[0-9.]{1,11}-?[0-9kK]$/')` |
| `phone_cl` | `TextInput` · `->tel()->maxLength(20)` |
| `lat_lng` | `TextInput` · `->maxLength(64)` |
| `text` | `Textarea` · `->columnSpanFull()` |
| `int`, `bigint` | `TextInput` · `->numeric()->integer()` |
| `decimal` | `TextInput` · `->numeric()->step(0.<scale-1 ceros>1)`; con `scale === 0`: `->numeric()->integer()` |
| `boolean` | `Toggle` · (nada) |
| `date` / `datetime` | `DatePicker` / `DateTimePicker` · (nada) |
| `enum` | `Select` · `->options([` + una línea `'<v>' => '<etiqueta(v)>',` por valor (sangría 16) + `            ])` |
| `json` | `KeyValue` · `->columnSpanFull()` |

`->default(literalPhp(default))` si `default` no es null y `type !== 'json'`. `->required()` si `nullable === false`
y `type !== 'boolean'`.

Tabla — `->columns([...])` (omitir primaria, `multi_tenant_key`, `esHash`, `json`), una por línea
`<Clase>::make('<campo>')->label(<lit>)<mods>,`:
- campo cifrado: `TextColumn` + (`text` ⇒ `->limit(50)`) + `->toggleable(isToggledHiddenByDefault: true)` —
  **nunca** `searchable()`/`sortable()` (no se busca sobre texto cifrado y es PII oculta por defecto).
- FK `belongsTo`: `TextColumn`, label del destino, `->toggleable()`.
- plano: `uuid` ⇒ `->toggleable(isToggledHiddenByDefault: true)`; `string|email|rut_cl|phone_cl|lat_lng` ⇒
  `->searchable()->sortable()`; `text` ⇒ `->limit(50)`; `int|bigint|decimal` ⇒ `->numeric()->sortable()`;
  `boolean` ⇒ `IconColumn` `->boolean()`; `date` ⇒ `->date('d-m-Y')->sortable()`; `datetime` ⇒
  `->dateTime('d-m-Y H:i')->sortable()`; `enum` ⇒ `->badge()->searchable()->sortable()`.

`->recordActions([` `EditAction::make(),` + una línea `self::accionDeTransicion('<from>', '<to>', <true|false>),` por
transición + `DeleteAction::make(),` `])`.

Si la entidad tiene `state_machine`: además `ejecutarTransicion`, `accionDeTransicion`, `estadoDe`, `etiqueta`
exactamente como en el golden de `PacienteResource` (cambiando `Paciente` por `<E>` y `'estado'` por el campo
de la máquina). Sin máquina de estados no se emiten esos métodos ni `Action`/`Notification`/`Gate`.

Goldens (contenido exacto, sufijo `.golden`, bajo `tests/Generador/fixtures/emisores-ui/veterinaria/`):

`app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php.golden`:
```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Modulos\Veterinaria;

use App\Filament\Resources\Modulos\Veterinaria\PacienteResource\Pages\CreatePaciente;
use App\Filament\Resources\Modulos\Veterinaria\PacienteResource\Pages\EditPaciente;
use App\Filament\Resources\Modulos\Veterinaria\PacienteResource\Pages\ListPaciente;
use App\Modulos\Veterinaria\Models\Paciente;
use Filament\Actions\Action;
use Filament\Actions\DeleteAction;
use Filament\Actions\EditAction;
use Filament\Forms\Components\Select;
use Filament\Forms\Components\TextInput;
use Filament\Notifications\Notification;
use Filament\Resources\Resource;
use Filament\Schemas\Schema;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;
use Illuminate\Support\Facades\Gate;

/**
 * Emitido por scaffold import desde modulo.ir.json (módulo veterinaria). No editar a mano.
 *
 * Nace fuera de la API headless: vive en un subdirectorio de app/Filament/Resources
 * (FilamentResourceInspector solo mira el primer nivel) y su slug no está en
 * headless.allowed_resources. Los permisos los da su policy (Shield v4).
 */
class PacienteResource extends Resource
{
    protected static ?string $model = Paciente::class;

    protected static string|\BackedEnum|null $navigationIcon = 'heroicon-o-rectangle-stack';

    protected static string|\UnitEnum|null $navigationGroup = 'Gestión Veterinaria';

    protected static ?string $navigationLabel = 'Paciente';

    protected static ?string $modelLabel = 'paciente';

    protected static ?string $slug = 'modulos/veterinaria/vet-pacientes';

    public static function form(Schema $schema): Schema
    {
        return $schema->columns(2)->components([
            TextInput::make('tutor_rut')->label('Tutor rut')->maxLength(12)->regex('/^[0-9.]{1,11}-?[0-9kK]$/')->required(),
            TextInput::make('tutor_telefono')->label('Tutor telefono')->tel()->maxLength(20),
            Select::make('especie')->label('Especie')->options([
                'canino' => 'Canino',
                'felino' => 'Felino',
                'exotico' => 'Exotico',
            ])->default('canino')->required(),
        ]);
    }

    public static function table(Table $table): Table
    {
        return $table
            ->columns([
                TextColumn::make('tutor_rut')->label('Tutor rut')->toggleable(isToggledHiddenByDefault: true),
                TextColumn::make('tutor_telefono')->label('Tutor telefono')->toggleable(isToggledHiddenByDefault: true),
                TextColumn::make('especie')->label('Especie')->badge()->searchable()->sortable(),
                TextColumn::make('estado')->label('Estado')->badge()->searchable()->sortable(),
            ])
            ->recordActions([
                EditAction::make(),
                self::accionDeTransicion('activo', 'hospitalizado', false),
                self::accionDeTransicion('hospitalizado', 'alta', true),
                DeleteAction::make(),
            ]);
    }

    public static function getPages(): array
    {
        return [
            'index' => ListPaciente::route('/'),
            'create' => CreatePaciente::route('/create'),
            'edit' => EditPaciente::route('/{record}/edit'),
        ];
    }

    /**
     * Ejecuta una transición de «estado». Devuelve null si se hizo, o el motivo del rechazo.
     *
     * Orden: estado de origen, policy («transicionar»), step-up MFA, regla del modelo.
     * El step-up exige que el gate «step-up-mfa» esté DEFINIDO además de aprobado: el
     * Gate::before de Shield aprueba a super_admin cualquier habilidad, también una que
     * nadie definió, y eso no es una verificación reforzada (falla cerrada).
     */
    public static function ejecutarTransicion(Paciente $record, string $desde, string $hacia, bool $exigeMfa): ?string
    {
        if (self::estadoDe($record) !== $desde) {
            return 'El registro ya no está en «'.self::etiqueta($desde).'».';
        }

        if (! Gate::allows('transicionar', $record)) {
            return 'No tienes permiso para cambiar el estado.';
        }

        if ($exigeMfa && ! (Gate::has('step-up-mfa') && Gate::allows('step-up-mfa'))) {
            return 'Esta transición exige verificación reforzada (step-up MFA) y no se completó.';
        }

        if (! $record->puedeTransicionar($hacia)) {
            return 'La transición de «'.self::etiqueta($desde).'» a «'.self::etiqueta($hacia).'» no está permitida.';
        }

        $record->forceFill(['estado' => $hacia])->save();

        return null;
    }

    private static function accionDeTransicion(string $desde, string $hacia, bool $exigeMfa): Action
    {
        return Action::make("transicion_{$desde}_{$hacia}")
            ->label(self::etiqueta($desde).' → '.self::etiqueta($hacia))
            ->icon('heroicon-o-arrow-right-circle')
            ->requiresConfirmation()
            ->modalDescription($exigeMfa ? 'Esta transición exige verificación reforzada (step-up MFA).' : null)
            ->authorize('transicionar')
            ->visible(fn (Paciente $record): bool => self::estadoDe($record) === $desde)
            ->action(function (Paciente $record) use ($desde, $hacia, $exigeMfa): void {
                $rechazo = self::ejecutarTransicion($record, $desde, $hacia, $exigeMfa);

                if ($rechazo !== null) {
                    Notification::make()->title('No se pudo cambiar el estado')->body($rechazo)->danger()->send();

                    return;
                }

                Notification::make()
                    ->title('Estado cambiado a «'.self::etiqueta($hacia).'»')
                    ->body($exigeMfa ? 'Transición confirmada con verificación reforzada (step-up MFA).' : null)
                    ->success()
                    ->send();
            });
    }

    private static function estadoDe(Paciente $record): string
    {
        $valor = $record->getAttribute('estado');

        if ($valor instanceof \BackedEnum) {
            return (string) $valor->value;
        }

        return is_scalar($valor) ? (string) $valor : '';
    }

    private static function etiqueta(string $valor): string
    {
        return ucfirst(str_replace('_', ' ', $valor));
    }
}
```

`app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/ListPaciente.php.golden`:
```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Modulos\Veterinaria\PacienteResource\Pages;

use App\Filament\Resources\Modulos\Veterinaria\PacienteResource;
use Filament\Actions\CreateAction;
use Filament\Resources\Pages\ListRecords;

class ListPaciente extends ListRecords
{
    protected static string $resource = PacienteResource::class;

    protected function getHeaderActions(): array
    {
        return [
            CreateAction::make(),
        ];
    }
}
```

`app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/CreatePaciente.php.golden`:
```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Modulos\Veterinaria\PacienteResource\Pages;

use App\Filament\Resources\Modulos\Veterinaria\PacienteResource;
use Filament\Resources\Pages\CreateRecord;

class CreatePaciente extends CreateRecord
{
    protected static string $resource = PacienteResource::class;
}
```

`app/Filament/Resources/Modulos/Veterinaria/PacienteResource/Pages/EditPaciente.php.golden`:
```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Modulos\Veterinaria\PacienteResource\Pages;

use App\Filament\Resources\Modulos\Veterinaria\PacienteResource;
use Filament\Actions\DeleteAction;
use Filament\Resources\Pages\EditRecord;

class EditPaciente extends EditRecord
{
    protected static string $resource = PacienteResource::class;

    protected function getHeaderActions(): array
    {
        return [
            DeleteAction::make(),
        ];
    }
}
```

`app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource.php.golden`:
```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Modulos\Veterinaria;

use App\Filament\Resources\Modulos\Veterinaria\AtencionClinicaResource\Pages\CreateAtencionClinica;
use App\Filament\Resources\Modulos\Veterinaria\AtencionClinicaResource\Pages\EditAtencionClinica;
use App\Filament\Resources\Modulos\Veterinaria\AtencionClinicaResource\Pages\ListAtencionClinica;
use App\Modulos\Veterinaria\Models\AtencionClinica;
use Filament\Actions\DeleteAction;
use Filament\Actions\EditAction;
use Filament\Forms\Components\Select;
use Filament\Forms\Components\Textarea;
use Filament\Forms\Components\TextInput;
use Filament\Resources\Resource;
use Filament\Schemas\Schema;
use Filament\Tables\Columns\TextColumn;
use Filament\Tables\Table;

/**
 * Emitido por scaffold import desde modulo.ir.json (módulo veterinaria). No editar a mano.
 *
 * Nace fuera de la API headless: vive en un subdirectorio de app/Filament/Resources
 * (FilamentResourceInspector solo mira el primer nivel) y su slug no está en
 * headless.allowed_resources. Los permisos los da su policy (Shield v4).
 */
class AtencionClinicaResource extends Resource
{
    protected static ?string $model = AtencionClinica::class;

    protected static string|\BackedEnum|null $navigationIcon = 'heroicon-o-rectangle-stack';

    protected static string|\UnitEnum|null $navigationGroup = 'Gestión Veterinaria';

    protected static ?string $navigationLabel = 'Atencion clinica';

    protected static ?string $modelLabel = 'atencion clinica';

    protected static ?string $slug = 'modulos/veterinaria/vet-atenciones';

    public static function form(Schema $schema): Schema
    {
        return $schema->columns(2)->components([
            Select::make('paciente_id')->label('Paciente')->relationship('paciente', 'id')->required(),
            TextInput::make('peso_kg')->label('Peso kg')->numeric()->step(0.01)->required(),
            TextInput::make('dosis_mg_por_kg')->label('Dosis mg por kg')->numeric()->step(0.001)->required(),
            Textarea::make('diagnostico')->label('Diagnostico')->columnSpanFull(),
        ]);
    }

    public static function table(Table $table): Table
    {
        return $table
            ->columns([
                TextColumn::make('paciente_id')->label('Paciente')->toggleable(),
                TextColumn::make('peso_kg')->label('Peso kg')->numeric()->sortable(),
                TextColumn::make('dosis_mg_por_kg')->label('Dosis mg por kg')->numeric()->sortable(),
                TextColumn::make('diagnostico')->label('Diagnostico')->limit(50)->toggleable(isToggledHiddenByDefault: true),
            ])
            ->recordActions([
                EditAction::make(),
                DeleteAction::make(),
            ]);
    }

    public static function getPages(): array
    {
        return [
            'index' => ListAtencionClinica::route('/'),
            'create' => CreateAtencionClinica::route('/create'),
            'edit' => EditAtencionClinica::route('/{record}/edit'),
        ];
    }
}
```

`app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/ListAtencionClinica.php.golden`:
```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Modulos\Veterinaria\AtencionClinicaResource\Pages;

use App\Filament\Resources\Modulos\Veterinaria\AtencionClinicaResource;
use Filament\Actions\CreateAction;
use Filament\Resources\Pages\ListRecords;

class ListAtencionClinica extends ListRecords
{
    protected static string $resource = AtencionClinicaResource::class;

    protected function getHeaderActions(): array
    {
        return [
            CreateAction::make(),
        ];
    }
}
```

`app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/CreateAtencionClinica.php.golden`:
```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Modulos\Veterinaria\AtencionClinicaResource\Pages;

use App\Filament\Resources\Modulos\Veterinaria\AtencionClinicaResource;
use Filament\Resources\Pages\CreateRecord;

class CreateAtencionClinica extends CreateRecord
{
    protected static string $resource = AtencionClinicaResource::class;
}
```

`app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource/Pages/EditAtencionClinica.php.golden`:
```php
<?php

declare(strict_types=1);

namespace App\Filament\Resources\Modulos\Veterinaria\AtencionClinicaResource\Pages;

use App\Filament\Resources\Modulos\Veterinaria\AtencionClinicaResource;
use Filament\Actions\DeleteAction;
use Filament\Resources\Pages\EditRecord;

class EditAtencionClinica extends EditRecord
{
    protected static string $resource = AtencionClinicaResource::class;

    protected function getHeaderActions(): array
    {
        return [
            DeleteAction::make(),
        ];
    }
}
```

Fixture para la carga real — `tests/Generador/fixtures/emisores-ui/modelos-minimos.php` (modelos de mentira, sin
base: `save()` solo marca `$guardado`):

```php
<?php

declare(strict_types=1);

// Modelos mínimos SOLO para cargar el recurso emitido en la app del scaffold (sin base de
// datos). Los modelos reales los emite el carril import-emisores-datos.

namespace App\Modulos\Veterinaria\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Paciente extends Model
{
    protected $table = 'vet_pacientes';

    public bool $guardado = false;

    public function puedeTransicionar(string $destino): bool
    {
        return in_array([$this->getAttribute('estado'), $destino], [['activo', 'hospitalizado'], ['hospitalizado', 'alta']], true);
    }

    public function save(array $options = []): bool
    {
        $this->guardado = true;

        return true;
    }
}

class AtencionClinica extends Model
{
    protected $table = 'vet_atenciones';

    /** @return BelongsTo<Paciente, $this> */
    public function paciente(): BelongsTo
    {
        return $this->belongsTo(Paciente::class);
    }
}
```

Test primero — `tests/Generador/Importador/Emisores/FilamentResourceEmitterTest.php`:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ayuda-emisores-ui.php';

use Generador\Importador\Emisor\FilamentResourceEmitter;
use Generador\Importador\Emisor\ReglasUi;

const UI_RECURSO_PACIENTE = 'app/Filament/Resources/Modulos/Veterinaria/PacienteResource.php';

it('emite recurso y tres páginas por entidad, igual al golden', function () {
    $archivos = uiPorRuta((new FilamentResourceEmitter)->emitir(uiIr()));
    $base = 'app/Filament/Resources/Modulos/Veterinaria/';

    expect(array_keys($archivos))->toBe([
        "{$base}PacienteResource.php",
        "{$base}PacienteResource/Pages/ListPaciente.php",
        "{$base}PacienteResource/Pages/CreatePaciente.php",
        "{$base}PacienteResource/Pages/EditPaciente.php",
        "{$base}AtencionClinicaResource.php",
        "{$base}AtencionClinicaResource/Pages/ListAtencionClinica.php",
        "{$base}AtencionClinicaResource/Pages/CreateAtencionClinica.php",
        "{$base}AtencionClinicaResource/Pages/EditAtencionClinica.php",
    ]);
    foreach ($archivos as $ruta => $contenido) {
        expect($contenido)->toBe(uiGolden($ruta));
    }
});

it('es determinista y todo lo emitido compila', function () {
    $primera = uiPorRuta((new FilamentResourceEmitter)->emitir(uiIr()));

    expect(uiPorRuta((new FilamentResourceEmitter)->emitir(uiIr())))->toBe($primera);
    foreach ($primera as $ruta => $contenido) {
        $lint = uiChequear($contenido, 'php', [PHP_BINARY, '-l']);
        expect($lint->getExitCode())->toBe(0, $ruta.': '.$lint->getOutput());
    }
});

it('las columnas de campos cifrados no son searchable ni sortable', function () {
    $ir = uiIr();
    $recursos = uiPorRuta((new FilamentResourceEmitter)->emitir($ir));

    foreach ($ir->entidades() as $entidad) {
        $tabla = uiMetodo($recursos["app/Filament/Resources/Modulos/Veterinaria/{$entidad['name']}Resource.php"], 'table');
        foreach ($entidad['fields'] as $campo) {
            if (! ReglasUi::esCifrado($campo)) {
                continue;
            }
            $linea = (string) preg_replace('/^.*(TextColumn::make\(\''.$campo['name'].'\'\)[^\n]*).*$/s', '$1', $tabla);
            expect(str_starts_with($linea, "TextColumn::make('{$campo['name']}')"))->toBeTrue($campo['name'])
                ->and(str_contains($linea, 'searchable'))->toBeFalse($campo['name'])
                ->and(str_contains($linea, 'sortable'))->toBeFalse($campo['name'])
                ->and(str_contains($linea, 'isToggledHiddenByDefault: true'))->toBeTrue($campo['name']);
        }
    }
});

it('el formulario no muestra primaria, tenant, estado ni columnas _hash', function () {
    $ir = uiIr(function (array $ir): array {
        $ir['entities'][0]['fields'][] = uiCampo('tutor_rut_hash', 'string');

        return $ir;
    });
    $recurso = uiPorRuta((new FilamentResourceEmitter)->emitir($ir))[UI_RECURSO_PACIENTE];
    $formulario = uiMetodo($recurso, 'form');

    foreach (["'id'", "'tenant_id'", "'estado'", "'tutor_rut_hash'"] as $prohibido) {
        expect(str_contains($formulario, $prohibido))->toBeFalse($prohibido);
    }
    expect(str_contains($recurso, '_hash'))->toBeFalse();
});

it('cada tipo IR se mapea a su componente', function () {
    $ir = uiIr(function (array $ir): array {
        array_push(
            $ir['entities'][0]['fields'],
            uiCampo('activo', 'boolean', ['nullable' => false, 'default' => true]),
            uiCampo('nacimiento', 'date'),
            uiCampo('ingreso', 'datetime'),
            uiCampo('ficha', 'json'),
            uiCampo('visitas', 'int', ['nullable' => false]),
            uiCampo('nombre', 'string', ['length' => 80]),
            uiCampo('correo', 'email'),
            uiCampo('enteros', 'decimal', ['precision' => 5, 'scale' => 0]),
        );

        return $ir;
    });
    $recurso = uiPorRuta((new FilamentResourceEmitter)->emitir($ir))[UI_RECURSO_PACIENTE];
    $formulario = uiMetodo($recurso, 'form');
    $tabla = uiMetodo($recurso, 'table');

    foreach ([
        "Toggle::make('activo')->label('Activo')->default(true),",
        "DatePicker::make('nacimiento')->label('Nacimiento'),",
        "DateTimePicker::make('ingreso')->label('Ingreso'),",
        "KeyValue::make('ficha')->label('Ficha')->columnSpanFull(),",
        "TextInput::make('visitas')->label('Visitas')->numeric()->integer()->required(),",
        "TextInput::make('nombre')->label('Nombre')->maxLength(80),",
        "TextInput::make('correo')->label('Correo')->email()->maxLength(255),",
        "TextInput::make('enteros')->label('Enteros')->numeric()->integer(),",
    ] as $linea) {
        expect(str_contains($formulario, $linea))->toBeTrue($linea);
    }
    expect(str_contains($tabla, "IconColumn::make('activo')->label('Activo')->boolean(),"))->toBeTrue()
        ->and(str_contains($tabla, "TextColumn::make('nacimiento')->label('Nacimiento')->date('d-m-Y')->sortable(),"))->toBeTrue()
        ->and(str_contains($tabla, "TextColumn::make('nombre')->label('Nombre')->searchable()->sortable(),"))->toBeTrue()
        ->and(str_contains($tabla, "'ficha'"))->toBeFalse()
        ->and(uiChequear($recurso, 'php', [PHP_BINARY, '-l'])->getExitCode())->toBe(0);

    foreach (['Toggle', 'DatePicker', 'DateTimePicker', 'KeyValue', 'IconColumn'] as $clase) {
        expect(preg_match('/^use [A-Za-z\\\\]+\\\\'.$clase.';$/m', $recurso))->toBe(1, $clase);
    }
});

it('la acción con MFA exige el gate definido y aprobado, y la policy transicionar', function () {
    $recurso = uiPorRuta((new FilamentResourceEmitter)->emitir(uiIr()))[UI_RECURSO_PACIENTE];

    expect(str_contains($recurso, "self::accionDeTransicion('hospitalizado', 'alta', true),"))->toBeTrue()
        ->and(str_contains($recurso, "self::accionDeTransicion('activo', 'hospitalizado', false),"))->toBeTrue()
        ->and(str_contains($recurso, "Gate::has('step-up-mfa') && Gate::allows('step-up-mfa')"))->toBeTrue()
        ->and(str_contains($recurso, "->authorize('transicionar')"))->toBeTrue()
        ->and(str_contains($recurso, '->puedeTransicionar($hacia)'))->toBeTrue();
});

it('sin máquina de estados no emite acciones de transición ni Gate', function () {
    $atencion = uiPorRuta((new FilamentResourceEmitter)->emitir(uiIr()))['app/Filament/Resources/Modulos/Veterinaria/AtencionClinicaResource.php'];

    expect(str_contains($atencion, 'accionDeTransicion'))->toBeFalse()
        ->and(str_contains($atencion, 'Gate'))->toBeFalse()
        ->and(str_contains($atencion, 'use Filament\\Actions\\Action;'))->toBeFalse();
});

it('el nombre libre del módulo entra escapado y el PHP sigue compilando', function () {
    $hostil = "Vet ' \\ */ ?> {\$x}";
    $ir = uiIr(function (array $ir) use ($hostil): array {
        $ir['module']['name'] = $hostil;

        return $ir;
    });
    $recurso = uiPorRuta((new FilamentResourceEmitter)->emitir($ir))[UI_RECURSO_PACIENTE];

    expect(str_contains($recurso, 'protected static string|\\UnitEnum|null $navigationGroup = '.ReglasUi::literalPhp($hostil).';'))->toBeTrue()
        ->and(uiChequear($recurso, 'php', [PHP_BINARY, '-l'])->getExitCode())->toBe(0);
});
```

`tests/Generador/Importador/Emisores/CargaRealRecursoTest.php`:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ayuda-emisores-ui.php';

use App\Filament\Resources\Modulos\Veterinaria\AtencionClinicaResource;
use App\Filament\Resources\Modulos\Veterinaria\PacienteResource;
use App\Models\User;
use App\Modulos\Veterinaria\Models\AtencionClinica;
use App\Modulos\Veterinaria\Models\Paciente;
use App\Modulos\Veterinaria\Policies\AtencionClinicaPolicy;
use App\Modulos\Veterinaria\Policies\PacientePolicy;
use Filament\Schemas\Schema;
use Filament\Tables\Table;
use Generador\Importador\Emisor\FilamentResourceEmitter;
use Generador\Importador\Emisor\PoliticaEmitter;
use Illuminate\Support\Facades\Gate;

/**
 * Carga de verdad el recurso y la policy emitidos en la app del scaffold (Filament 5.11 real),
 * sin panel montado y sin base de datos: los modelos son los mínimos del fixture y el usuario
 * no consulta roles ni permisos. Las clases quedan declaradas para el resto del proceso, por
 * eso se cargan una sola vez.
 */
function uiCargarVeterinaria(): void
{
    if (class_exists(PacienteResource::class, false)) {
        return;
    }

    $dir = sys_get_temp_dir().'/emisores-ui-carga-'.getmypid();
    $archivos = [...(new PoliticaEmitter)->emitir(uiIr()), ...(new FilamentResourceEmitter)->emitir(uiIr())];

    foreach ($archivos as $archivo) {
        $destino = "{$dir}/{$archivo->ruta}";
        if (! is_dir(dirname($destino))) {
            mkdir(dirname($destino), 0777, true);
        }
        file_put_contents($destino, $archivo->contenido);
    }

    require_once base_path('tests/Generador/fixtures/emisores-ui/modelos-minimos.php');
    foreach ($archivos as $archivo) {
        require_once "{$dir}/{$archivo->ruta}";
    }
}

/** Usuario que no toca la base: Shield y spatie le preguntan por roles y permisos. */
function uiUsuario(bool $superAdmin, bool $puedeActualizar = true): User
{
    $usuario = new class extends User
    {
        public bool $superAdmin = false;

        public bool $puedeActualizar = true;

        public function can($abilities, $arguments = [])
        {
            return $this->puedeActualizar && $abilities === 'update_paciente';
        }

        public function hasRole($roles, ?string $guard = null): bool
        {
            return $this->superAdmin;
        }

        public function checkPermissionTo($permission, ?string $guardName = null): bool
        {
            return false;
        }
    };
    $usuario->superAdmin = $superAdmin;
    $usuario->puedeActualizar = $puedeActualizar;

    return $usuario;
}

beforeEach(fn () => uiCargarVeterinaria());

it('el formulario carga con los campos editables y sin estado, tenant, id ni hash', function () {
    $nombres = fn (string $recurso): array => array_map(
        fn ($componente) => $componente->getName(),
        $recurso::form(Schema::make())->getComponents(withHidden: true),
    );

    expect($nombres(PacienteResource::class))->toBe(['tutor_rut', 'tutor_telefono', 'especie'])
        ->and($nombres(AtencionClinicaResource::class))->toBe(['paciente_id', 'peso_kg', 'dosis_mg_por_kg', 'diagnostico']);
});

it('la tabla carga y las columnas cifradas no se buscan ni se ordenan', function () {
    $tabla = PacienteResource::table(Table::make(new (PacienteResource::getPages()['index']->getPage())));
    $columnas = $tabla->getColumns();

    expect(array_keys($columnas))->toBe(['tutor_rut', 'tutor_telefono', 'especie', 'estado'])
        ->and($columnas['tutor_rut']->isSearchable())->toBeFalse()
        ->and($columnas['tutor_rut']->isSortable())->toBeFalse()
        ->and($columnas['tutor_telefono']->isSearchable())->toBeFalse()
        ->and($columnas['especie']->isSearchable())->toBeTrue()
        ->and(array_map(fn ($accion) => $accion->getName(), $tabla->getRecordActions()))
        ->toBe(['edit', 'transicion_activo_hospitalizado', 'transicion_hospitalizado_alta', 'delete']);
});

it('las páginas cargan y Laravel descubre la policy sin registrarla', function () {
    expect(array_keys(PacienteResource::getPages()))->toBe(['index', 'create', 'edit'])
        ->and(array_keys(AtencionClinicaResource::getPages()))->toBe(['index', 'create', 'edit'])
        ->and(Gate::getPolicyFor(Paciente::class))->toBeInstanceOf(PacientePolicy::class)
        ->and(Gate::getPolicyFor(AtencionClinica::class))->toBeInstanceOf(AtencionClinicaPolicy::class);
});

it('la transición con MFA se niega sin el gate step-up-mfa, también a super_admin', function () {
    $usuario = uiUsuario(superAdmin: false);
    auth()->setUser($usuario);
    $registro = (new Paciente)->forceFill(['estado' => 'hospitalizado']);

    expect(Gate::has('step-up-mfa'))->toBeFalse()
        ->and(PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true))->toContain('step-up MFA')
        ->and($registro->guardado)->toBeFalse();

    // El Gate::before de Shield aprueba a super_admin una habilidad que nadie definió:
    // por eso el emisor exige Gate::has además de Gate::allows.
    $usuario->superAdmin = true;
    expect(Gate::allows('step-up-mfa'))->toBeTrue()
        ->and(PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true))->toContain('step-up MFA')
        ->and($registro->guardado)->toBeFalse();
});

it('la transición se hace con permiso, gate y regla del modelo; sin permiso o fuera de origen se niega', function () {
    auth()->setUser(uiUsuario(superAdmin: false, puedeActualizar: false));
    $registro = (new Paciente)->forceFill(['estado' => 'activo']);

    expect(PacienteResource::ejecutarTransicion($registro, 'activo', 'hospitalizado', false))->toBe('No tienes permiso para cambiar el estado.');

    auth()->setUser(uiUsuario(superAdmin: false));
    expect(PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true))->toBe('El registro ya no está en «Hospitalizado».')
        ->and(PacienteResource::ejecutarTransicion($registro, 'activo', 'hospitalizado', false))->toBeNull()
        ->and($registro->getAttribute('estado'))->toBe('hospitalizado')
        ->and($registro->guardado)->toBeTrue();

    Gate::define('step-up-mfa', fn (): bool => true);
    expect(PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true))->toBeNull()
        ->and($registro->getAttribute('estado'))->toBe('alta');
});

it('candado: el inspector headless solo mira el primer nivel, así que un recurso de módulo nunca se expone', function () {
    $fuente = (string) file_get_contents(base_path('app/Services/HeadlessApi/FilamentResourceInspector.php'));
    $rutas = array_map(fn ($archivo) => $archivo->ruta, (new FilamentResourceEmitter)->emitir(uiIr()));

    expect(str_contains($fuente, "glob(\$directory.'/*Resource.php')"))->toBeTrue(
        'El inspector headless ya no es de un solo nivel: los recursos de app/Filament/Resources/Modulos/ '
        .'podrían exponerse. Revisar expose_headless en los emisores antes de seguir.'
    )
        ->and($rutas[0])->toStartWith('app/Filament/Resources/Modulos/Veterinaria/')
        ->and(PacienteResource::getSlug())->toBe('modulos/veterinaria/vet-pacientes')
        ->and(config('headless.allowed_resources'))->not->toContain('modulos/veterinaria/vet-pacientes');
});
```

Verificación:
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores` → verde.
2. `./vendor/bin/phpstan analyse --memory-limit=2G` (proyecto entero) → `[OK] No errors`.

Criterios: golden exacto; la carga real pasa en la app del scaffold; la acción MFA se niega sin el gate también a
super_admin; ningún `_hash`, tenant, primaria ni campo de estado en el formulario.

## Tarea 4: `TestModuloEmitter`

Archivo: `generador/Importador/Emisor/TestModuloEmitter.php` — `final class TestModuloEmitter implements Emisor`.
Emite dos archivos, en este orden: `tests/Feature/Modulos/<S>/MigracionesTest.php` y
`tests/Feature/Modulos/<S>/ModuloTest.php`. Son tests Pest que corren **ya instalados** en un proyecto generado
(usan solo `RefreshDatabase`/`DatabaseMigrations`, `App\Models\User` con su factory, spatie `Permission`, `Crypt`,
`DB`, `Gate`, `Str`).

`MigracionesTest.php`: tablas = `table` de cada entidad (orden IR) + cada `pivot_table` distinta de relaciones
`belongsToMany` (orden de aparición); el glob usa `_<slug>_`. Forma exacta del golden.

`ModuloTest.php`, en este orden:
1. Cabecera y `uses(RefreshDatabase::class);` como el golden. Imports = solo los usados (ver lista abajo).
2. Si `multi_tenant_key !== null`: la función `<slugCamel>ComoTenant(string $tenant, Closure $hacer): mixed` tal
   cual el golden (la clave del `forceFill` del usuario es `multi_tenant_key`). Luego una fábrica por entidad, en
   `ReglasUi::ordenTopologico`: `function <slugCamel>Crear<E>(string $tenant, array $atributos = []): <E>` que hace
   `forceFill($atributos + [ … ])` y `save()`; con tenant, envuelta en `return <slugCamel>ComoTenant($tenant,
   function () use ($tenant, $atributos): <E> { … });` como el golden; sin tenant, el cuerpo directo (sin
   `ComoTenant`) con la misma firma. Valores, por campo en orden IR (se omiten `esHash` y una
   primaria `int|bigint`):
   - primaria o `uuid` no FK: `(string) Str::uuid()`; `multi_tenant_key`: `$tenant`;
   - FK `belongsTo` cuyo destino es otra entidad que va **antes** en el orden topológico:
     `$atributos['<fk>'] ?? <slugCamel>Crear<Target>($tenant)->getKey()`; si no (auto-referencia o ciclo): `null`;
   - campo de `state_machine`: `initial`; `enum`: `default` si está en `values`, si no `values[0]`;
   - `string` `'texto de prueba'`; `text` `'texto largo de prueba'`; `email` `'persona@example.com'`;
     `rut_cl` `'12345678-5'`; `phone_cl` `'+56912345678'`; `lat_lng` `'-34.0650,-70.7270'`; `int|bigint` `42`;
     `decimal` `'0.5'` (con `scale === 0`: `'1'`); `boolean` `true`; `date` `'2026-01-15'`;
     `datetime` `'2026-01-15 10:00:00'`; `json` `['clave' => 'valor']`.
3. Por entidad con ≥1 campo cifrado de type ∉ {uuid, boolean, json}: test «<E>: ningún dato personal queda en
   texto plano en la columna cruda» (mapa campo ⇒ valor de ejemplo **como string**; aserción de `_hash` 64 hex
   solo para los `searchable_hash`; el `where` usa el nombre de la primaria).
4. Si `multi_tenant_key !== null`, por entidad con `rls_isolated`: test de aislamiento (golden).
5. Por entidad: test de policy (golden); las tres líneas de `transicionar` solo con máquina de estados.
6. Por entidad con `expose_headless === false`: test headless (golden, slug igual al del recurso).
7. Por transición con `requires_step_up_mfa`: test «<E>: la transición «<from> → <to>» exige step-up MFA» (golden;
   sin tenant se omiten la variable `$tenant` y el `forceFill` del usuario, y la fábrica recibe `(string) Str::uuid()`).

Imports de `ModuloTest.php` y cuándo van: recurso `<E>Resource` (solo entidades con transición MFA), `App\Models\User`
(siempre), cada modelo (siempre), `FilamentResourceInspector` (si hay test headless), `RefreshDatabase` (siempre),
`Crypt` (si hay test de PII), `DB` (si hay test de PII o MFA), `Gate` (si hay test MFA), `Str` (siempre),
`Permission` (siempre). Ordenados con `ReglasUi::lineasUse()`.

Goldens (sufijo `.golden`, bajo `tests/Generador/fixtures/emisores-ui/veterinaria/`):

`tests/Feature/Modulos/Veterinaria/MigracionesTest.php.golden`:
```php
<?php

declare(strict_types=1);

// Emitido por scaffold import desde modulo.ir.json (módulo veterinaria). No editar a mano.
// DatabaseMigrations y no RefreshDatabase: en MariaDB el DDL cierra la transacción del test.

use Illuminate\Foundation\Testing\DatabaseMigrations;
use Illuminate\Support\Facades\Schema;

uses(DatabaseMigrations::class);

it('veterinaria: las migraciones del módulo suben y bajan sin dejar tablas', function () {
    $tablas = ['vet_pacientes', 'vet_atenciones'];
    $archivos = glob(database_path('migrations/*_veterinaria_[0-9][0-9][0-9][0-9]_create_*_table.php')) ?: [];
    sort($archivos);

    expect($archivos)->toHaveCount(count($tablas));
    foreach ($tablas as $tabla) {
        expect(Schema::hasTable($tabla))->toBeTrue();
    }

    foreach (array_reverse($archivos) as $archivo) {
        (require $archivo)->down();
    }
    foreach ($tablas as $tabla) {
        expect(Schema::hasTable($tabla))->toBeFalse();
    }

    foreach ($archivos as $archivo) {
        (require $archivo)->up();
    }
    foreach ($tablas as $tabla) {
        expect(Schema::hasTable($tabla))->toBeTrue();
    }
});
```

`tests/Feature/Modulos/Veterinaria/ModuloTest.php.golden`:
```php
<?php

declare(strict_types=1);

// Emitido por scaffold import desde modulo.ir.json (módulo veterinaria). No editar a mano.
// Corre ya instalado en un proyecto generado por el scaffold.

use App\Filament\Resources\Modulos\Veterinaria\PacienteResource;
use App\Models\User;
use App\Modulos\Veterinaria\Models\AtencionClinica;
use App\Modulos\Veterinaria\Models\Paciente;
use App\Services\HeadlessApi\FilamentResourceInspector;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Str;
use Spatie\Permission\Models\Permission;

uses(RefreshDatabase::class);

/**
 * Corre $hacer autenticado como un usuario del tenant dado y deja la sesión como estaba: el
 * scope de tenant del módulo rechaza crear filas de un tenant distinto del del usuario.
 *
 * @template T
 *
 * @param  Closure(): T  $hacer
 * @return T
 */
function veterinariaComoTenant(string $tenant, Closure $hacer): mixed
{
    $anterior = auth()->user();
    $usuario = User::factory()->make();
    $usuario->forceFill(['tenant_id' => $tenant]);
    auth()->setUser($usuario);

    try {
        return $hacer();
    } finally {
        if ($anterior === null) {
            auth()->forgetUser();
        } else {
            auth()->setUser($anterior);
        }
    }
}

/** @param  array<string, mixed>  $atributos */
function veterinariaCrearPaciente(string $tenant, array $atributos = []): Paciente
{
    return veterinariaComoTenant($tenant, function () use ($tenant, $atributos): Paciente {
        $registro = new Paciente;
        $registro->forceFill($atributos + [
            'id' => (string) Str::uuid(),
            'tenant_id' => $tenant,
            'tutor_rut' => '12345678-5',
            'tutor_telefono' => '+56912345678',
            'especie' => 'canino',
            'estado' => 'activo',
        ]);
        $registro->save();

        return $registro;
    });
}

/** @param  array<string, mixed>  $atributos */
function veterinariaCrearAtencionClinica(string $tenant, array $atributos = []): AtencionClinica
{
    return veterinariaComoTenant($tenant, function () use ($tenant, $atributos): AtencionClinica {
        $registro = new AtencionClinica;
        $registro->forceFill($atributos + [
            'id' => (string) Str::uuid(),
            'paciente_id' => $atributos['paciente_id'] ?? veterinariaCrearPaciente($tenant)->getKey(),
            'tenant_id' => $tenant,
            'peso_kg' => '0.5',
            'dosis_mg_por_kg' => '0.5',
            'diagnostico' => 'texto largo de prueba',
        ]);
        $registro->save();

        return $registro;
    });
}

it('Paciente: ningún dato personal queda en texto plano en la columna cruda', function () {
    $registro = veterinariaCrearPaciente((string) Str::uuid());
    $fila = (array) DB::table('vet_pacientes')->where('id', $registro->getKey())->first();

    foreach (['tutor_rut' => '12345678-5', 'tutor_telefono' => '+56912345678'] as $campo => $plano) {
        expect($fila[$campo])->toBeString()->not->toBe($plano)
            ->and(Crypt::decryptString((string) $fila[$campo]))->toBe($plano);
    }
    foreach (['tutor_rut', 'tutor_telefono'] as $campo) {
        expect((string) $fila["{$campo}_hash"])->toMatch('/^[0-9a-f]{64}$/');
    }
});

it('AtencionClinica: ningún dato personal queda en texto plano en la columna cruda', function () {
    $registro = veterinariaCrearAtencionClinica((string) Str::uuid());
    $fila = (array) DB::table('vet_atenciones')->where('id', $registro->getKey())->first();

    foreach (['diagnostico' => 'texto largo de prueba'] as $campo => $plano) {
        expect($fila[$campo])->toBeString()->not->toBe($plano)
            ->and(Crypt::decryptString((string) $fila[$campo]))->toBe($plano);
    }
});

it('Paciente: sin usuario no se ve ninguna fila y cada tenant ve solo las suyas', function () {
    $tenantA = (string) Str::uuid();
    $deA = veterinariaCrearPaciente($tenantA);
    veterinariaCrearPaciente((string) Str::uuid());

    expect(Paciente::query()->count())->toBe(0);

    $usuario = User::factory()->make();
    $usuario->forceFill(['tenant_id' => $tenantA]);
    $this->actingAs($usuario);

    expect(Paciente::query()->pluck('id')->all())->toBe([$deA->getKey()]);
});

it('AtencionClinica: sin usuario no se ve ninguna fila y cada tenant ve solo las suyas', function () {
    $tenantA = (string) Str::uuid();
    $deA = veterinariaCrearAtencionClinica($tenantA);
    veterinariaCrearAtencionClinica((string) Str::uuid());

    expect(AtencionClinica::query()->count())->toBe(0);

    $usuario = User::factory()->make();
    $usuario->forceFill(['tenant_id' => $tenantA]);
    $this->actingAs($usuario);

    expect(AtencionClinica::query()->pluck('id')->all())->toBe([$deA->getKey()]);
});

it('Paciente: la policy niega sin permiso y permite con permiso', function () {
    $usuario = User::factory()->create();
    $registro = veterinariaCrearPaciente((string) Str::uuid());

    expect($usuario->can('viewAny', Paciente::class))->toBeFalse()
        ->and($usuario->can('update', $registro))->toBeFalse()
        ->and($usuario->can('transicionar', $registro))->toBeFalse();

    foreach (['view_any_paciente', 'view_paciente', 'create_paciente', 'update_paciente', 'delete_paciente'] as $permiso) {
        Permission::findOrCreate($permiso, 'web');
    }
    $usuario->givePermissionTo(['view_any_paciente', 'update_paciente']);
    $usuario->refresh();

    expect($usuario->can('viewAny', Paciente::class))->toBeTrue()
        ->and($usuario->can('update', $registro))->toBeTrue()
        ->and($usuario->can('transicionar', $registro))->toBeTrue()
        ->and($usuario->can('create', Paciente::class))->toBeFalse()
        ->and($usuario->can('delete', $registro))->toBeFalse();
});

it('AtencionClinica: la policy niega sin permiso y permite con permiso', function () {
    $usuario = User::factory()->create();
    $registro = veterinariaCrearAtencionClinica((string) Str::uuid());

    expect($usuario->can('viewAny', AtencionClinica::class))->toBeFalse()
        ->and($usuario->can('update', $registro))->toBeFalse();

    foreach (['view_any_atencion_clinica', 'view_atencion_clinica', 'create_atencion_clinica', 'update_atencion_clinica', 'delete_atencion_clinica'] as $permiso) {
        Permission::findOrCreate($permiso, 'web');
    }
    $usuario->givePermissionTo(['view_any_atencion_clinica', 'update_atencion_clinica']);
    $usuario->refresh();

    expect($usuario->can('viewAny', AtencionClinica::class))->toBeTrue()
        ->and($usuario->can('update', $registro))->toBeTrue()
        ->and($usuario->can('create', AtencionClinica::class))->toBeFalse()
        ->and($usuario->can('delete', $registro))->toBeFalse();
});

it('Paciente: el recurso nace fuera de la API headless', function () {
    expect((array) config('headless.allowed_resources', []))->not->toContain('modulos/veterinaria/vet-pacientes');

    if (class_exists(FilamentResourceInspector::class)) {
        expect(app(FilamentResourceInspector::class)->findByModelClass(Paciente::class))->toBeNull();
    }
});

it('AtencionClinica: el recurso nace fuera de la API headless', function () {
    expect((array) config('headless.allowed_resources', []))->not->toContain('modulos/veterinaria/vet-atenciones');

    if (class_exists(FilamentResourceInspector::class)) {
        expect(app(FilamentResourceInspector::class)->findByModelClass(AtencionClinica::class))->toBeNull();
    }
});

it('Paciente: la transición «hospitalizado → alta» exige step-up MFA', function () {
    $tenant = (string) Str::uuid();
    $usuario = User::factory()->create();
    Permission::findOrCreate('update_paciente', 'web');
    $usuario->givePermissionTo('update_paciente');
    $usuario->forceFill(['tenant_id' => $tenant]);
    $this->actingAs($usuario);
    $registro = veterinariaCrearPaciente($tenant, ['estado' => 'hospitalizado']);

    if (! Gate::has('step-up-mfa')) {
        expect(PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true))->toContain('step-up MFA');
    }

    Gate::define('step-up-mfa', fn (): bool => false);
    expect(PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true))->toContain('step-up MFA')
        ->and(DB::table('vet_pacientes')->where('id', $registro->getKey())->value('estado'))->toBe('hospitalizado');

    Gate::define('step-up-mfa', fn (): bool => true);
    expect(PacienteResource::ejecutarTransicion($registro, 'hospitalizado', 'alta', true))->toBeNull()
        ->and(DB::table('vet_pacientes')->where('id', $registro->getKey())->value('estado'))->toBe('alta');
});
```

Test primero — `tests/Generador/Importador/Emisores/TestModuloEmitterTest.php`:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ayuda-emisores-ui.php';

use Generador\Importador\Emisor\Nombres;
use Generador\Importador\Emisor\TestModuloEmitter;

it('emite el test de migraciones y el de módulo, iguales al golden', function () {
    $archivos = uiPorRuta((new TestModuloEmitter)->emitir(uiIr()));

    expect(array_keys($archivos))->toBe([
        'tests/Feature/Modulos/Veterinaria/MigracionesTest.php',
        'tests/Feature/Modulos/Veterinaria/ModuloTest.php',
    ]);
    foreach ($archivos as $ruta => $contenido) {
        expect($contenido)->toBe(uiGolden($ruta));
    }
});

it('es determinista, compila y no deja importaciones sin usar', function (string $corpus) {
    $primera = uiPorRuta((new TestModuloEmitter)->emitir(uiIr(archivo: $corpus)));

    expect(uiPorRuta((new TestModuloEmitter)->emitir(uiIr(archivo: $corpus))))->toBe($primera);
    foreach ($primera as $ruta => $contenido) {
        $lint = uiChequear($contenido, 'php', [PHP_BINARY, '-l']);
        expect($lint->getExitCode())->toBe(0, $ruta.': '.$lint->getOutput());

        preg_match_all('/^use (?:[A-Za-z]+\\\\)*([A-Za-z]+);$/m', $contenido, $usos);
        foreach ($usos[1] as $corto) {
            expect(substr_count($contenido, $corto))->toBeGreaterThan(1, "{$ruta}: {$corto} importado y sin usar");
        }
    }
})->with(['veterinaria.json', 'minimo.json', 'multitenant_sin_rls.json']);

it('un módulo sin tenant, sin PII y sin MFA no emite esos tests', function () {
    $modulo = uiPorRuta((new TestModuloEmitter)->emitir(uiIr(archivo: 'minimo.json')))['tests/Feature/Modulos/Notas/ModuloTest.php'];

    expect(str_contains($modulo, 'function notasCrearNota(string $tenant, array $atributos = []): Nota'))->toBeTrue()
        ->and(str_contains($modulo, "'texto' => 'texto largo de prueba',"))->toBeTrue()
        ->and(str_contains($modulo, 'texto plano'))->toBeFalse()
        ->and(str_contains($modulo, 'sin usuario no se ve'))->toBeFalse()
        ->and(str_contains($modulo, 'step-up'))->toBeFalse()
        ->and(str_contains($modulo, 'ComoTenant'))->toBeFalse()
        ->and(str_contains($modulo, "it('Nota: la policy niega sin permiso y permite con permiso'"))->toBeTrue()
        ->and(str_contains($modulo, "it('Nota: el recurso nace fuera de la API headless'"))->toBeTrue();
});

it('emite un test de PII por entidad con campos cifrados y uno de MFA por transición que lo exige', function () {
    $modulo = uiPorRuta((new TestModuloEmitter)->emitir(uiIr()))['tests/Feature/Modulos/Veterinaria/ModuloTest.php'];

    expect(substr_count($modulo, 'ningún dato personal queda en texto plano'))->toBe(2)
        ->and(substr_count($modulo, 'exige step-up MFA'))->toBe(1)
        ->and(substr_count($modulo, 'return veterinariaComoTenant($tenant, function () use ($tenant, $atributos):'))->toBe(2)
        ->and(str_contains($modulo, "PacienteResource::ejecutarTransicion(\$registro, 'hospitalizado', 'alta', true)"))->toBeTrue()
        ->and(str_contains($modulo, 'Crypt::decryptString((string) $fila[$campo])'))->toBeTrue()
        ->and(str_contains($modulo, "\$atributos['paciente_id'] ?? veterinariaCrearPaciente(\$tenant)->getKey()"))->toBeTrue();
});

it('una entidad que se referencia a sí misma no se llama en bucle', function () {
    $ir = uiIr(function (array $ir): array {
        $ir['entities'][0]['fields'][] = uiCampo('padre_id', 'uuid', ['security' => [
            'classification' => 'internal', 'storage' => 'plain', 'searchable_hash' => false,
            'arcop_exportable' => false, 'arcop_erasable' => 'not_applicable',
        ]]);
        $ir['entities'][0]['relations'][] = ['type' => 'belongsTo', 'target' => 'Paciente', 'foreign_key' => 'padre_id'];

        return $ir;
    });
    $modulo = uiPorRuta((new TestModuloEmitter)->emitir($ir))['tests/Feature/Modulos/Veterinaria/ModuloTest.php'];

    expect(str_contains($modulo, "'padre_id' => null,"))->toBeTrue();
});

it('las migraciones esperadas incluyen las tablas pivote de belongsToMany', function () {
    $ir = uiIr(archivo: 'multitenant_sin_rls.json');
    $pivotes = [];
    foreach ($ir->entidades() as $entidad) {
        foreach ($entidad['relations'] as $relacion) {
            if ($relacion['type'] === 'belongsToMany') {
                $pivotes[] = $relacion['pivot_table'];
            }
        }
    }
    $slug = $ir->slug();
    $migraciones = uiPorRuta((new TestModuloEmitter)->emitir($ir))['tests/Feature/Modulos/'.Nombres::studly($slug).'/MigracionesTest.php'];

    expect($pivotes)->not->toBe([]);
    foreach (array_unique($pivotes) as $pivote) {
        expect(str_contains($migraciones, "'{$pivote}'"))->toBeTrue($pivote);
    }
    expect(str_contains($migraciones, "migrations/*_{$slug}_[0-9][0-9][0-9][0-9]_create_*_table.php"))->toBeTrue();
});
```

Verificación: `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores/TestModuloEmitterTest.php` → verde;
`./vendor/bin/phpstan analyse --memory-limit=2G` (proyecto entero) → `[OK] No errors`.

Nota: estos tests emitidos **no** corren en el scaffold (no hay tablas ni modelos del módulo); los ejecuta el e2e
del carril 6 tras `module add`. Aquí se comprueba golden, sintaxis, importaciones sin usar y la forma por caso.

## Tarea 5: `FastApiModuleEmitter`

Archivo: `generador/Importador/Emisor/FastApiModuleEmitter.php` — `final class FastApiModuleEmitter implements Emisor`.
Si `module.requires_presets` no contiene `python-fastapi` ni `polars` ⇒ `[]`. Si contiene alguno, cuatro
archivos en este orden: `data-py/<slug>/__init__.py`, `models.py`, `router.py`, `schema_polars.py`.

- Campos que entran a Python: los que **no** son `esPersonal` ni `esHash` (minimización, Ley 21.719).
- `models.py`: imports solo los usados en el orden `from datetime import <date, datetime usados>`,
  `from decimal import Decimal`, `from typing import Literal`, `from uuid import UUID`, línea en blanco,
  `from pydantic import BaseModel, ConfigDict`. Una clase por entidad (orden IR) con
  `model_config = ConfigDict(extra="forbid", frozen=True)`; tipos: `uuid`→`UUID`; `string|text|email|rut_cl|phone_cl|lat_lng`→`str`;
  `int|bigint`→`int`; `decimal`→`Decimal`; `boolean`→`bool`; `date`→`date`; `datetime`→`datetime`;
  `enum`→`Literal["a", "b"]`; `json`→`dict[str, object]`; `nullable` ⇒ ` | None`. Luego `ConteoEntidad` y
  `MetricasModulo` tal cual el golden. Strings Python con `json_encode(..., JSON_UNESCAPED_SLASHES|JSON_UNESCAPED_UNICODE|JSON_THROW_ON_ERROR)`.
- `router.py`: tal cual el golden; `ENTIDADES` con los nombres en orden IR (con una sola entidad: `("X",)`).
  Solo `@router.get("/metricas")`; nunca filas.
- `schema_polars.py`: dict por `table` (orden IR) con los mismos campos que `models.py`: `uuid|string|text|email|rut_cl|phone_cl|lat_lng|json`→`pl.String()`,
  `int`→`pl.Int32()`, `bigint`→`pl.Int64()`, `decimal`→`pl.Decimal(<precision>, <scale>)`, `boolean`→`pl.Boolean()`,
  `date`→`pl.Date()`, `datetime`→`pl.Datetime("us")`, `enum`→`pl.Enum([...])`.

Goldens (sufijo `.golden`, bajo `tests/Generador/fixtures/emisores-ui/veterinaria/`):

`data-py/veterinaria/__init__.py.golden`:
```python
"""Módulo veterinaria emitido por scaffold import desde modulo.ir.json. No editar a mano."""
```

`data-py/veterinaria/models.py.golden`:
```python
"""Modelos Pydantic del módulo veterinaria.

Sin campos personales ni cifrados (minimización, Ley 21.719). No editar a mano.
"""

from __future__ import annotations

from decimal import Decimal
from typing import Literal
from uuid import UUID

from pydantic import BaseModel, ConfigDict


class Paciente(BaseModel):
    model_config = ConfigDict(extra="forbid", frozen=True)

    id: UUID
    tenant_id: UUID
    especie: Literal["canino", "felino", "exotico"]
    estado: Literal["activo", "hospitalizado", "alta"]


class AtencionClinica(BaseModel):
    model_config = ConfigDict(extra="forbid", frozen=True)

    id: UUID
    paciente_id: UUID
    tenant_id: UUID
    peso_kg: Decimal
    dosis_mg_por_kg: Decimal


class ConteoEntidad(BaseModel):
    model_config = ConfigDict(extra="forbid", frozen=True)

    entidad: str
    total: int


class MetricasModulo(BaseModel):
    model_config = ConfigDict(extra="forbid", frozen=True)

    modulo: str
    conteos: list[ConteoEntidad]
```

`data-py/veterinaria/router.py.golden`:
```python
"""Router de solo lectura del módulo veterinaria.

Devuelve métricas agregadas; nunca filas ni datos personales. No editar a mano.
"""

from __future__ import annotations

from collections.abc import Mapping
from typing import Annotated

from fastapi import APIRouter, Depends, HTTPException

from .models import ConteoEntidad, MetricasModulo

ENTIDADES: tuple[str, ...] = ("Paciente", "AtencionClinica")

router = APIRouter(prefix="/modulos/veterinaria", tags=["veterinaria"])


def proveedor_de_conteos() -> Mapping[str, int]:
    """La aplicación que monta el router lo reemplaza con dependency_overrides.

    Sin proveedor configurado responde 503: falla cerrada, nunca inventa cifras.
    """
    raise HTTPException(status_code=503, detail="proveedor de conteos no configurado")


@router.get("/metricas", response_model=MetricasModulo)
def metricas(
    conteos: Annotated[Mapping[str, int], Depends(proveedor_de_conteos)],
) -> MetricasModulo:
    return MetricasModulo(
        modulo="veterinaria",
        conteos=[
            ConteoEntidad(entidad=nombre, total=max(0, int(conteos.get(nombre, 0))))
            for nombre in ENTIDADES
        ],
    )
```

`data-py/veterinaria/schema_polars.py.golden`:
```python
"""Esquema Polars del módulo veterinaria.

Sin columnas personales ni cifradas (minimización, Ley 21.719). No editar a mano.
"""

from __future__ import annotations

import polars as pl

ESQUEMAS: dict[str, dict[str, pl.DataType]] = {
    "vet_pacientes": {
        "id": pl.String(),
        "tenant_id": pl.String(),
        "especie": pl.Enum(["canino", "felino", "exotico"]),
        "estado": pl.Enum(["activo", "hospitalizado", "alta"]),
    },
    "vet_atenciones": {
        "id": pl.String(),
        "paciente_id": pl.String(),
        "tenant_id": pl.String(),
        "peso_kg": pl.Decimal(6, 2),
        "dosis_mg_por_kg": pl.Decimal(8, 3),
    },
}
```

Test primero — `tests/Generador/Importador/Emisores/FastApiModuleEmitterTest.php`:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ayuda-emisores-ui.php';

use Generador\Importador\Emisor\FastApiModuleEmitter;
use Generador\Importador\Emisor\ReglasUi;
use Symfony\Component\Process\ExecutableFinder;

const UI_PY_AST = 'import ast,sys; ast.parse(open(sys.argv[1]).read())';

it('emite los cuatro archivos Python, iguales al golden', function () {
    $archivos = uiPorRuta((new FastApiModuleEmitter)->emitir(uiIr()));

    expect(array_keys($archivos))->toBe([
        'data-py/veterinaria/__init__.py',
        'data-py/veterinaria/models.py',
        'data-py/veterinaria/router.py',
        'data-py/veterinaria/schema_polars.py',
    ]);
    foreach ($archivos as $ruta => $contenido) {
        expect($contenido)->toBe(uiGolden($ruta));
    }
});

it('sin python-fastapi ni polars no emite nada; con polars sí', function () {
    $sin = uiIr(function (array $ir): array {
        $ir['module']['requires_presets'] = [];

        return $ir;
    });
    $conPolars = uiIr(function (array $ir): array {
        $ir['module']['requires_presets'] = ['polars'];

        return $ir;
    });

    expect((new FastApiModuleEmitter)->emitir($sin))->toBe([])
        ->and((new FastApiModuleEmitter)->emitir($conPolars))->toHaveCount(4);
});

it('es determinista y todo el Python emitido es sintaxis válida', function () {
    $primera = uiPorRuta((new FastApiModuleEmitter)->emitir(uiIr()));

    expect(uiPorRuta((new FastApiModuleEmitter)->emitir(uiIr())))->toBe($primera);
    foreach ($primera as $ruta => $contenido) {
        $ast = uiChequear($contenido, 'py', ['python3', '-I', '-c', UI_PY_AST]);
        expect($ast->getExitCode())->toBe(0, $ruta.': '.$ast->getErrorOutput());
    }
})->skip(fn () => seOmitePorHerramientaAusente((new ExecutableFinder)->find('python3') === null ? 'python3' : null), 'falta python3');

it('ningún modelo Pydantic ni esquema Polars lleva campos personales, cifrados ni hashes', function () {
    $ir = uiIr(function (array $ir): array {
        $ir['entities'][0]['fields'][] = uiCampo('tutor_rut_hash', 'string');

        return $ir;
    });
    $archivos = uiPorRuta((new FastApiModuleEmitter)->emitir($ir));
    preg_match_all('/^    ([a-z_][a-z0-9_]*): /m', $archivos['data-py/veterinaria/models.py'], $anotados);
    preg_match_all('/^        "([a-z_][a-z0-9_]*)": pl\./m', $archivos['data-py/veterinaria/schema_polars.py'], $columnas);

    $prohibidos = ['tutor_rut_hash'];
    foreach ($ir->entidades() as $entidad) {
        foreach ($entidad['fields'] as $campo) {
            if (ReglasUi::esPersonal($campo)) {
                $prohibidos[] = $campo['name'];
            }
        }
    }

    expect($prohibidos)->toContain('tutor_rut', 'tutor_telefono', 'diagnostico')
        ->and(array_intersect($anotados[1], $prohibidos))->toBe([])
        ->and(array_intersect($columnas[1], $prohibidos))->toBe([])
        ->and(substr_count($archivos['data-py/veterinaria/models.py'], 'class '))
        ->toBe(substr_count($archivos['data-py/veterinaria/models.py'], 'extra="forbid"'));
});

it('el router solo tiene un GET de métricas y una sola entidad lleva coma final', function () {
    $minimo = uiIr(function (array $ir): array {
        $ir['module']['requires_presets'] = ['polars'];

        return $ir;
    }, 'minimo.json');
    $router = uiPorRuta((new FastApiModuleEmitter)->emitir($minimo))['data-py/notas/router.py'];

    expect(substr_count($router, '@router.'))->toBe(1)
        ->and(str_contains($router, '@router.get("/metricas", response_model=MetricasModulo)'))->toBeTrue()
        ->and(str_contains($router, 'ENTIDADES: tuple[str, ...] = ("Nota",)'))->toBeTrue()
        ->and(str_contains($router, 'APIRouter(prefix="/modulos/notas", tags=["notas"])'))->toBeTrue();
});
```

Verificación: `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador/Emisores/FastApiModuleEmitterTest.php` → verde;
`./vendor/bin/phpstan analyse --memory-limit=2G` (proyecto entero) → `[OK] No errors`.

## Tarea 6: cierre — ningún emisor toca disco, calidad y escáneres

Test — `tests/Generador/Importador/Emisores/EmisoresUiSinEfectosTest.php`:

```php
<?php

declare(strict_types=1);

require_once __DIR__.'/ayuda-emisores-ui.php';

use Generador\Importador\Emisor\Emisor;
use Generador\Importador\Emisor\FastApiModuleEmitter;
use Generador\Importador\Emisor\FilamentResourceEmitter;
use Generador\Importador\Emisor\PoliticaEmitter;
use Generador\Importador\Emisor\TestModuloEmitter;

$fuentes = [
    'generador/Importador/Emisor/FilamentResourceEmitter.php',
    'generador/Importador/Emisor/PoliticaEmitter.php',
    'generador/Importador/Emisor/TestModuloEmitter.php',
    'generador/Importador/Emisor/FastApiModuleEmitter.php',
    'generador/Importador/Emisor/ReglasUi.php',
];

it('ningún emisor de UI escribe a disco, ejecuta procesos ni lee archivos', function (string $fuente) {
    $codigo = (string) file_get_contents(base_path($fuente));

    foreach (['file_put_contents', 'fopen', 'mkdir', 'unlink', 'rename(', 'copy(', 'file_get_contents', 'exec(', 'shell_exec', 'proc_open', 'passthru', 'system(', 'Process', 'eval('] as $prohibido) {
        expect(str_contains($codigo, $prohibido))->toBeFalse("{$fuente} usa {$prohibido}");
    }
})->with($fuentes);

it('los cuatro emisores cumplen la interfaz Emisor', function () {
    foreach ([FilamentResourceEmitter::class, PoliticaEmitter::class, TestModuloEmitter::class, FastApiModuleEmitter::class] as $clase) {
        expect(new $clase)->toBeInstanceOf(Emisor::class);
    }
});

it('las rutas emitidas para veterinaria no se pisan entre emisores', function () {
    $rutas = [];
    foreach ([new FilamentResourceEmitter, new PoliticaEmitter, new TestModuloEmitter, new FastApiModuleEmitter] as $emisor) {
        foreach ($emisor->emitir(uiIr()) as $archivo) {
            $rutas[] = $archivo->ruta;
        }
    }

    expect($rutas)->toHaveCount(16)
        ->and(array_unique($rutas))->toHaveCount(16);
});
```

Verificación (cada una con `verificar.sh import-emisores-ui 6 '<comando>'`, salvo los escáneres con `final`):
1. `php -d memory_limit=1G vendor/bin/pest tests/Generador/Importador` → verde.
2. `php -d memory_limit=1G vendor/bin/pest --testsuite=Generador` → verde (nada existente se rompe; los
   `.golden` no se toman como tests).
3. `./vendor/bin/phpstan analyse --memory-limit=2G` → `[OK] No errors`.
4. `./vendor/bin/pint --test generador tests/Generador/Importador` → sin cambios pendientes.
5. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-emisores-ui final 'red-team-fuzzer .'`
6. `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-emisores-ui final 'universal-pattern-detector --with-semgrep .'`

Corregir cualquier hallazgo alto (salida 1) que toque archivos de este carril.

## Reglas para el constructor

- Registrar **cada** verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh import-emisores-ui <N|final> [--rojo] '<comando>'`
  (no con `tee`); el test de cada tarea se registra primero con `--rojo` antes de escribir el código.
- Commit por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- No agregar dependencias composer. No tocar `presets/esquema.json` ni nada fuera de los archivos listados.
- Los goldens se copian **del plan**, byte a byte; nunca se regeneran desde la salida del emisor para que el test
  pase. Si un golden parece mal, se avisa en el informe en vez de cambiarlo.
- Cada golden y cada archivo emitido termina con exactamente un `\n` (el bloque del plan lo omite por el
  cierre de la cerca: agregarlo).
- Los cuatro archivos compartidos (`ArchivoEmitido`, `Emisor`, `Nombres`, `ErrorDeEmision`) no se editan si ya existen.

## Fuera de alcance

- Migraciones, modelos, trait de hash, scopes de tenant, `puedeTransicionar` (carril 4: `import-emisores-datos`).
- Escribir a disco, `manifest.json`, `scaffold import`, `module add`, instalar ni registrar nada en el proyecto,
  e2e PG17/MariaDB que ejecuta los tests emitidos (carril 6: `import-cli-e2e`).
- Exponer módulos por la API headless (`expose_headless=true`) y paneles B2B.
- `business_rules` (no generan UI en esta entrega).

PLAN_LISTO
