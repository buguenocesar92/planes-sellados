# Plan: importar al backend los casos que hoy viven como Markdown en el sitio

Rama: `feature/importar-casos`, creada desde `feature/endurecimiento-fase1` (`47088dd`). Cubre el ítem «migración de
los casos actuales» de la fase 1 del spec. No crea pantallas.

## Diagnóstico

- El sitio guarda sus casos en `src/content/cases/*.md` (repo `portafolio`), un archivo por caso e idioma, con esta
  cabecera exacta y el cuerpo en Markdown debajo:

  ```
  ---
  slug: portable-migrations-gate
  lang: en
  category: Quality Gates
  criticality: medium
  title: "Portable migrations: one test, two database engines"
  summary: "How MigracionesPortablesTest validates the same schema."
  stack: [Pest 4, PHPStan, MariaDB 11, PostgreSQL 17]
  publishedAt: 2026-10-27
  ---
  ```

- El backend ya tiene el destino: `app/Models/Caso.php:36-38` (campos), `:41-56` (barreras en `saving`: campos
  bilingües `es`/`en`, slug estricto, publicable solo con fecha y un idioma completo) y los enums
  `app/Support/Contenido/Criticidad.php` y `EstadoDeContenido.php`.
- No hay forma de traer esos archivos salvo teclearlos en el panel. Comando de referencia para el estilo:
  `app/Console/Commands/ContenidoExportar.php:11-29`.
- `symfony/yaml` está instalado solo como dependencia transitiva de desarrollo (`composer why symfony/yaml`:
  `laravel/roster`, `laravel/sail`): **no se puede usar** en código de producción y no se añaden dependencias. La
  cabecera se lee con un lector propio y estricto, limitado a las ocho claves de arriba.

## Patrones de diseño (Refactoring Guru)

No. Un servicio con un método y un comando que lo llama; un lector de ocho claves fijas no amerita Strategy ni
Builder (https://refactoring.guru/es/design-patterns/strategy pide varias variantes intercambiables; aquí hay una).

## Tarea 1 — Servicio y comando `contenido:importar-casos`

Crear `App\Services\Contenido\ImportadorDeCasosMarkdown` (sin estado entre llamadas: corre bajo Octane) y el comando
`App\Console\Commands\ContenidoImportarCasos` con firma `contenido:importar-casos {directorio}`. Antes de escribir,
leer `.ai/rules/configuracion.md`, `.ai/rules/octane.md` y `.ai/rules/tests.md`.

Comportamiento exigido:

1. **Entrada.** `directorio` debe ser un directorio existente; si no, mensaje de error y `FAILURE`. Se leen solo los
   archivos regulares `*.md` de ese nivel (sin recorrer subcarpetas, sin seguir enlaces simbólicos), en orden
   alfabético. Más de 200 archivos `.md` → error y `FAILURE` sin importar nada. Un archivo de más de 262144 bytes se
   rechaza sin leerlo entero.
2. **Cabecera.** El archivo empieza con una línea `---`, sigue con líneas `clave: valor` y cierra con otra línea `---`.
   Claves admitidas y **todas obligatorias**: `slug`, `lang`, `category`, `criticality`, `title`, `summary`, `stack`,
   `publishedAt`. Una clave desconocida, repetida o faltante rechaza el archivo. Valores: texto plano o entre comillas
   dobles (se quitan las comillas; dentro puede haber `:`); `stack` es una lista en línea `[a, b, c]` (elementos
   recortados, ninguno vacío, al menos uno); `publishedAt` es `AAAA-MM-DD` y fecha real; `lang` es `es` o `en`;
   `criticality` es un valor de `Criticidad`. Cualquier otra forma rechaza el archivo.
3. **Cuerpo.** Todo lo que sigue al cierre de la cabecera, recortado. Vacío → rechazado.
4. **Destino.** Por cada archivo válido:
   - No existe un `Caso` con ese `slug` → se crea **en borrador** con `categoria`, `criticidad`, `stack`,
     `publicado_en` y los tres campos bilingües con solo el idioma del archivo. Resultado `creado`.
   - Existe, está en borrador y ese idioma no tiene título ni cuerpo → se completan `titulo`, `resumen` y `cuerpo` de
     ese idioma; nada más cambia. Resultado `completado`.
   - Cualquier otro caso (el idioma ya tiene contenido, o el caso no está en borrador) → no se toca. Resultado
     `omitido`.
   - El importador **nunca** publica, archiva ni sobrescribe texto existente.
5. **Salida.** Una línea por archivo: `<resultado> <nombre de archivo>` y, si fue rechazado, `: <motivo>`
   (`rechazado nombre.md: clave desconocida «foo»`). Nunca se imprime el cuerpo ni la ruta completa. Un archivo
   rechazado no detiene a los demás. Código de salida: `FAILURE` si hubo algún rechazado, `SUCCESS` si no.
   Un `CasoInvalido` al guardar (por ejemplo, slug no válido) cuenta como rechazado con su mensaje.

El directorio lo escribe el operador en la consola del servidor; no hay entrada web, así que no hay vector de recorrido
de rutas desde un cliente. Aun así el comando no sigue enlaces ni sale del nivel indicado.

Test de aceptación, archivo nuevo tal cual, `tests/Feature/Contenido/ImportarCasosMarkdownTest.php`:

```php
<?php

use App\Models\Caso;
use App\Support\Contenido\Criticidad;
use App\Support\Contenido\EstadoDeContenido;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\File;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->directorio = sys_get_temp_dir().'/casos-md-'.bin2hex(random_bytes(4));
    mkdir($this->directorio, 0700, true);
});

afterEach(function () {
    File::deleteDirectory($this->directorio);
});

/**
 * @param  array<string, string>  $cambios
 */
function casoMarkdownDePrueba(array $cambios = [], string $cuerpo = "## Contexto\n\nTexto del caso."): string
{
    $cabecera = array_merge([
        'slug' => 'islas-rootless',
        'lang' => 'es',
        'category' => 'Architecture',
        'criticality' => 'high',
        'title' => '"Islas: aislamiento sin privilegios"',
        'summary' => '"Por qué cada sistema vive en su isla."',
        'stack' => '[Docker Rootless, SOPS]',
        'publishedAt' => '2026-10-28',
    ], $cambios);

    $lineas = [];
    foreach ($cabecera as $clave => $valor) {
        $lineas[] = "{$clave}: {$valor}";
    }

    return "---\n".implode("\n", $lineas)."\n---\n\n".$cuerpo."\n";
}

it('crea el caso en borrador con el idioma del archivo', function () {
    file_put_contents($this->directorio.'/islas.md', casoMarkdownDePrueba());

    $this->artisan('contenido:importar-casos', ['directorio' => $this->directorio])
        ->expectsOutputToContain('creado islas.md')
        ->assertSuccessful();

    $caso = Caso::query()->where('slug', 'islas-rootless')->firstOrFail();

    expect($caso->estado)->toBe(EstadoDeContenido::Borrador)
        ->and($caso->categoria)->toBe('Architecture')
        ->and($caso->criticidad)->toBe(Criticidad::High)
        ->and($caso->stack)->toBe(['Docker Rootless', 'SOPS'])
        ->and($caso->publicado_en?->toDateString())->toBe('2026-10-28')
        ->and($caso->titulo)->toBe(['es' => 'Islas: aislamiento sin privilegios', 'en' => null])
        ->and($caso->resumen)->toBe(['es' => 'Por qué cada sistema vive en su isla.', 'en' => null])
        ->and($caso->cuerpo)->toBe(['es' => "## Contexto\n\nTexto del caso.", 'en' => null]);
});

it('completa el otro idioma de un borrador sin tocar el que ya estaba', function () {
    file_put_contents($this->directorio.'/a-es.md', casoMarkdownDePrueba());
    file_put_contents($this->directorio.'/b-en.md', casoMarkdownDePrueba([
        'lang' => 'en',
        'category' => 'Otra',
        'criticality' => 'low',
        'title' => '"Islands"',
        'summary' => '"Why."',
    ], 'English body.'));

    $this->artisan('contenido:importar-casos', ['directorio' => $this->directorio])
        ->expectsOutputToContain('creado a-es.md')
        ->expectsOutputToContain('completado b-en.md')
        ->assertSuccessful();

    $caso = Caso::query()->where('slug', 'islas-rootless')->firstOrFail();

    expect(Caso::query()->count())->toBe(1)
        ->and($caso->titulo)->toBe(['es' => 'Islas: aislamiento sin privilegios', 'en' => 'Islands'])
        ->and($caso->cuerpo)->toBe(['es' => "## Contexto\n\nTexto del caso.", 'en' => 'English body.'])
        ->and($caso->categoria)->toBe('Architecture')
        ->and($caso->criticidad)->toBe(Criticidad::High);
});

it('no sobrescribe: repetir la importación con el archivo cambiado deja el caso igual', function () {
    file_put_contents($this->directorio.'/islas.md', casoMarkdownDePrueba());
    $this->artisan('contenido:importar-casos', ['directorio' => $this->directorio])->assertSuccessful();

    file_put_contents($this->directorio.'/islas.md', casoMarkdownDePrueba(['title' => '"Otro título"'], 'Otro cuerpo.'));

    $this->artisan('contenido:importar-casos', ['directorio' => $this->directorio])
        ->expectsOutputToContain('omitido islas.md')
        ->assertSuccessful();

    $caso = Caso::query()->where('slug', 'islas-rootless')->firstOrFail();

    expect($caso->titulo['es'])->toBe('Islas: aislamiento sin privilegios')
        ->and($caso->cuerpo['es'])->toBe("## Contexto\n\nTexto del caso.");
});

it('no toca un caso publicado, ni siquiera para completarle el idioma que le falta', function () {
    $publicado = Caso::factory()->create([
        'slug' => 'islas-rootless',
        'estado' => EstadoDeContenido::Publicado,
        'publicado_en' => '2026-01-01',
        'titulo' => ['es' => 'Publicado', 'en' => null],
        'cuerpo' => ['es' => 'Cuerpo publicado', 'en' => null],
    ]);
    file_put_contents($this->directorio.'/en.md', casoMarkdownDePrueba(['lang' => 'en', 'title' => '"Islands"'], 'English.'));

    $this->artisan('contenido:importar-casos', ['directorio' => $this->directorio])
        ->expectsOutputToContain('omitido en.md')
        ->assertSuccessful();

    expect($publicado->fresh()->estado)->toBe(EstadoDeContenido::Publicado)
        ->and($publicado->fresh()->titulo)->toBe(['es' => 'Publicado', 'en' => null])
        ->and($publicado->fresh()->cuerpo)->toBe(['es' => 'Cuerpo publicado', 'en' => null]);
});

it('rechaza un archivo mal formado sin detener a los demás y sale con error', function (string $contenido, string $motivo) {
    file_put_contents($this->directorio.'/a-malo.md', $contenido);
    file_put_contents($this->directorio.'/b-bueno.md', casoMarkdownDePrueba(['slug' => 'caso-bueno']));

    $this->artisan('contenido:importar-casos', ['directorio' => $this->directorio])
        ->expectsOutputToContain('rechazado a-malo.md')
        ->expectsOutputToContain('creado b-bueno.md')
        ->assertFailed();

    expect(Caso::query()->pluck('slug')->all())->toBe(['caso-bueno']);
})->with([
    'sin cabecera' => ["## Solo cuerpo\n", 'cabecera'],
    'cabecera sin cierre' => ["---\nslug: x\n\nTexto\n", 'cabecera'],
    'clave desconocida' => [fn () => casoMarkdownDePrueba(['draft' => 'true']), 'clave'],
    'clave faltante' => [fn () => str_replace("summary: \"Por qué cada sistema vive en su isla.\"\n", '', casoMarkdownDePrueba()), 'clave'],
    'clave repetida' => [fn () => str_replace("lang: es\n", "lang: es\nlang: en\n", casoMarkdownDePrueba()), 'clave'],
    'idioma no admitido' => [fn () => casoMarkdownDePrueba(['lang' => 'fr']), 'lang'],
    'criticidad no admitida' => [fn () => casoMarkdownDePrueba(['criticality' => 'extrema']), 'criticality'],
    'fecha imposible' => [fn () => casoMarkdownDePrueba(['publishedAt' => '2026-02-31']), 'publishedAt'],
    'fecha con otro formato' => [fn () => casoMarkdownDePrueba(['publishedAt' => '28/10/2026']), 'publishedAt'],
    'stack que no es lista' => [fn () => casoMarkdownDePrueba(['stack' => 'Docker']), 'stack'],
    'stack con elemento vacío' => [fn () => casoMarkdownDePrueba(['stack' => '[Docker, , SOPS]']), 'stack'],
    'slug que no sirve de ruta' => [fn () => casoMarkdownDePrueba(['slug' => '../escape']), 'slug'],
    'cuerpo vacío' => [fn () => casoMarkdownDePrueba([], '   '), 'cuerpo'],
]);

it('la salida nombra el archivo pero nunca muestra el cuerpo ni la ruta completa', function () {
    file_put_contents($this->directorio.'/islas.md', casoMarkdownDePrueba([], 'TEXTO-QUE-NO-DEBE-SALIR'));

    $this->artisan('contenido:importar-casos', ['directorio' => $this->directorio])
        ->doesntExpectOutputToContain('TEXTO-QUE-NO-DEBE-SALIR')
        ->doesntExpectOutputToContain($this->directorio)
        ->assertSuccessful();
});

it('ignora lo que no es un .md de ese nivel: otras extensiones, subcarpetas y enlaces', function () {
    file_put_contents($this->directorio.'/nota.txt', casoMarkdownDePrueba(['slug' => 'desde-txt']));
    mkdir($this->directorio.'/sub');
    file_put_contents($this->directorio.'/sub/hondo.md', casoMarkdownDePrueba(['slug' => 'desde-sub']));
    $fuera = sys_get_temp_dir().'/fuera-'.bin2hex(random_bytes(4)).'.md';
    file_put_contents($fuera, casoMarkdownDePrueba(['slug' => 'desde-enlace']));
    symlink($fuera, $this->directorio.'/enlace.md');

    try {
        $this->artisan('contenido:importar-casos', ['directorio' => $this->directorio])->assertSuccessful();
    } finally {
        unlink($fuera);
    }

    expect(Caso::query()->count())->toBe(0);
});

it('falla si el directorio no existe', function () {
    $this->artisan('contenido:importar-casos', ['directorio' => $this->directorio.'/no-existe'])->assertFailed();

    expect(Caso::query()->count())->toBe(0);
});

it('se niega a importar más de 200 archivos de una vez', function () {
    foreach (range(1, 201) as $n) {
        file_put_contents($this->directorio."/caso-{$n}.md", casoMarkdownDePrueba(['slug' => "caso-{$n}"]));
    }

    $this->artisan('contenido:importar-casos', ['directorio' => $this->directorio])->assertFailed();

    expect(Caso::query()->count())->toBe(0);
});

it('rechaza un archivo de más de 262144 bytes', function () {
    file_put_contents($this->directorio.'/enorme.md', casoMarkdownDePrueba([], str_repeat('a', 262145)));

    $this->artisan('contenido:importar-casos', ['directorio' => $this->directorio])
        ->expectsOutputToContain('rechazado enorme.md')
        ->assertFailed();

    expect(Caso::query()->count())->toBe(0);
});
```

El segundo valor de cada caso del conjunto de datos (`$motivo`) es documentación del motivo esperado; el test no lo
compara para no atar el texto exacto del mensaje. Si el conjunto de datos con cierres (`fn () =>`) no resuelve en la
versión instalada de Pest, se permite reemplazar los cierres por las cadenas ya calculadas, sin quitar ningún caso, y
se anota en el reporte. Ninguna otra edición al test.

Rojo (con el test añadido y antes del código):
`docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Contenido/ImportarCasosMarkdownTest.php`
→ falla (el comando no existe).

Verde: el mismo comando → todo en verde.

Si una prueba candado existente falla por el comando nuevo (por ejemplo, una que exige documentar cada comando),
se cumple lo que el candado pide sin tocar sus aserciones y se anota en el reporte.

## Tarea final — Verificación completa

La registra el arquitecto con `verificar.sh importar-casos final '<comando>'`:

1. `~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest`
   → suite completa en verde.
2. `~/bin/carga-segura pb-stan -- docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G` → 0 errores.
3. `docker compose exec -T app ./vendor/bin/pint --test` → sin diferencias.
4. `red-team-fuzzer --base develop .` y `universal-pattern-detector --base develop --with-semgrep .` → sin hallazgos altos.
5. `test -z "$(git diff 47088dd --stat -- composer.json composer.lock)"` → código 0 (sin dependencias nuevas).
6. `git status --porcelain` vacío.

## Reglas para el constructor

- Commits en español, sin atribución a IA: `PHPSTAN_HOOK_OMITIR=1 git commit --only -- <rutas>` (archivos nuevos:
  `git add -N` antes). Sin push ni PR. No tocar `develop` ni las otras ramas.
- No leer ni modificar `.env` ni `auth.json`. **No añadir dependencias** ni usar `symfony/yaml`.
- No correr la suite completa, PHPStan sobre todo el árbol ni los escáneres. Las verificaciones de la Tarea 1 van en
  primer plano con `verificar.sh importar-casos 1 [--rojo] '<comando literal>'`.
- No borrar pruebas ni cambiar aserciones existentes. No tocar la skill, este plan ni `verificacion.txt`.
- No levantar, recrear ni borrar contenedores o volúmenes. No usar variables `CARGA_*`.
- Lo que no se pueda cumplir va a `.superpowers/minimax/importar-casos/reporte.md` con evidencia.

## Fuera de alcance

- Importar de verdad los dos casos del sitio a la base de desarrollo o de producción (lo hace el operador después).
- Pantallas del panel, otros modelos de contenido, push, PR, fusión a `develop` o `main`.

PLAN_LISTO
