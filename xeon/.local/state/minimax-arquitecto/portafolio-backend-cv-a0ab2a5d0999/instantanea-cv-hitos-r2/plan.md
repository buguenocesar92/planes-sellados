# Plan: proyectos y entradas en la instantánea, CV (`CvSeccion` + `CvItem`) e `Hito`

Rama: `feature/instantanea-cv-hitos`, desde `fix/proyectos-y-entradas-r5` (`1db32da`), que es `feature/proyectos-y-entradas` (`acd9575`) más el arreglo de r5. Worktree `~/ai-worktrees/portafolio-backend-cv`. Spec: diseño del backend del portafolio
(2026-11-29) §6.2 (instantánea), §6.3 (lista cerrada del exportador), §7 (contenido), §9 (bloqueo de Graneros),
§13 (fase 1 y 3). `Medio` queda fuera (plan aparte). Las pantallas nuevas del panel las ve César antes de integrar.

**Reglas para el constructor** (valen para todas las tareas):

- Un commit por tarea, en español, sin atribución a IA: `git commit --only -- <rutas>`
  (archivos nuevos: `git add -N` antes). Sin push ni PR. No cambiar de rama ni tocar otras ramas.
- No leer ni modificar `.env` ni `auth.json`. No añadir dependencias.
- Comandos PHP con el `vendor/` local, sin Docker; lo pesado por `~/bin/carga-segura <nombre> -- <comando>`. `artisan make:*` con `--no-interaction` solo si no toca la base (si la necesita, escribe el archivo a mano). Mirar la API real de
  Filament 5.12 en `vendor/filament` antes de escribirla. Formato con `./vendor/bin/pint --dirty`.
- **No correr `shield:generate` contra la base de desarrollo ni commitear lo que regenere** (borra métodos propios de
  las policies, `.ai/rules/policies.md`): las policies se escriben a mano; las pruebas lo corren en el CI.
- No correr la suite completa ni los escáneres. Las verificaciones van solas y en primer plano con
  `verificar.sh instantanea-cv-hitos-r2 <N> '<comando literal de este plan>'`: nada de `run_in_background`, de dos a la vez ni de Monitor.
- No borrar pruebas. Las aserciones existentes solo cambian donde este plan lo dice, con el texto exacto que da. Las
  pruebas nuevas se escriben tal cual; si una aserción resulta incumplible, se reporta con la salida literal y no se
  debilita.
- No levantar, recrear ni borrar contenedores o volúmenes. No usar variables `CARGA_*`. Un solo trabajo pesado a la vez.
- No tocar la skill, este plan ni `verificacion.txt`. Lo que no se pueda cumplir va a
  `.superpowers/minimax/instantanea-cv-hitos/reporte.md` con evidencia.

## Diagnóstico

- **Exportador.** `app/Services/Contenido/ExportadorDeInstantanea.php:17` fija la lista cerrada
  `RECURSOS = ['casos' => Caso::class]`; `:29-34` arma `contenido.json` con `esquema` 1, `generado_en`, `casos` y
  `medios`; `:38-43` el manifiesto con `conteo` solo de casos; `:71-92` el único mapeo (`casos()`), con campos
  elegidos uno a uno (nada de `toArray()`). La firma (`:50-52`) se hace sobre los bytes exactos del manifiesto y del
  puntero: agregar claves no la toca mientras se siga firmando lo que se escribe.
- **Pruebas del exportador.** `tests/Feature/Contenido/ExportadorDeInstantaneaTest.php:49-63` compara el contenido
  completo con `toBe` (orden de claves incluido), `:65-70` el manifiesto completo, `:116` la lista cerrada y
  `:122-123` las claves de primer nivel. Las cuatro cambian al agregar recursos. `leerJson()` (`:24`) es global en Pest:
  las pruebas nuevas del exportador van en este mismo archivo y la reutilizan.
- **Lector del sitio** (`~/ai-worktrees/portafolio-contenido-instantanea`, solo lectura):
  `src/lib/contenido/esquema.ts:10` declara «las claves desconocidas se ignoran: el contrato crece sin romper» y usa
  `z.object` (que descarta claves desconocidas); `:17` `VERSION_ESQUEMA = 1`; `:80-96` `EsquemaContenido` solo conoce
  `casos` y `medios`; `:104` `conteo` es `z.object({ casos }).partial()`. `src/lib/contenido/verificar.ts:149` rechaza
  cualquier `esquema` distinto de 1 (`esquema_incompatible`) y `instantanea.ts:51` solo cruza `conteo.casos`.
  **Consecuencia:** subir a `esquema: 2` rompería el build del sitio hasta desplegar un lector nuevo; claves nuevas en
  `esquema: 1` las ignora el lector actual. Se queda en 1 con claves aditivas (Tarea 1).
- **Modelos y patrón a reutilizar.** `app/Models/Concerns/EsContenidoBilingue.php:20` (slug), `:27-38`
  (`normalizarBilingue`), `:51-74` (`listaDeTextos`), `:82-85` (`scopePublicados`). `app/Models/Proyecto.php:34`
  guarda privado `PATRON_REPO` y `:133-148` `normalizarRepoFuente`; `Hito` necesita la misma validación, y §9 exige
  rechazar repos de `muni-graneros` «al ingresar», cosa que hoy `Proyecto` no hace. `app/Models/Entrada.php:38-55`
  es el patrón de barreras en `saving` con `ContenidoInvalido` (`app/Support/Contenido/ContenidoInvalido.php:11-17`).
- **Panel.** `app/Filament/Resources/ProyectoResource.php:31-148` y sus páginas (`Pages/CreateProyecto.php:16-19`,
  `Pages/EditProyecto.php:22-25`) envuelven el guardado con `traducirErrores`
  (`app/Filament/Concerns/TraduceErroresDeContenido.php:21-28`, clave `data.<campo>`). Policies de una línea por
  permiso: `app/Policies/ProyectoPolicy.php:13-41`.
- **Permisos.** `database/seeders/RolesSeeder.php:116-139` declara `PERMISOS_DE_CASO/PROYECTO/ENTRADA` y `:168` los
  suma. Shield 4.2 forma la clave con `snake(affix)_snake(Modelo)` (`vendor/bezhansalleh/filament-shield/src/FilamentShield.php:53-56,121-130`,
  `config/filament-shield.php:57-58`, `resources.subject = model`): `CvSeccion` → `view_any_cv_seccion`,
  `CvItem` → `view_any_cv_item`, `Hito` → `view_any_hito`.
- **Candados que cambian.** `tests/Feature/PoliciesCubrenTodoTest.php:106` exige 7 policies (8 archivos menos
  `RolePolicy`): pasa a 9 en la Tarea 2 y a 10 en la Tarea 5. `tests/Feature/EsquemaDiagramaTest.php:10-15` (columnas),
  `:18-20` (`LLAVES_FORANEAS` vacía: hoy el test de FK se salta) y `:23-28` (claves únicas).
- **Trampas verificadas.** `app/Providers/AppServiceProvider.php:290` activa `preventLazyLoading` fuera de
  producción: la tabla de ítems y el exportador del CV deben cargar la relación con `with()`. Laravel pluraliza
  `CvSeccion` como `cv_seccions`: el modelo declara `$table = 'cv_secciones'`. `config/headless.php:51` deja
  `allowed_resources` vacío. `conAppDeAutenticacion()` está en `tests/Pest.php:82`. Ya existen como funciones
  globales de prueba `usuarioDeContenidoCon`, `usuarioDeCasos`, `usuarioDeProyectosCon`, `usuarioDeEntradasCon` y
  `leerJson`: no se redeclaran.
- **Postgres y RefreshDatabase.** Una violación de unicidad aborta la transacción de la prueba; por eso en las pruebas
  de abajo la aserción de unicidad es siempre la última sentencia.
- **Ley 21.719.** El CV es dato personal del propio titular (César), que lo publica él mismo; el modelo no tiene
  campos para datos de terceros (referencias, contactos, teléfonos, correos) y el exportador elige campo por campo.

## Patrones de diseño (Refactoring Guru)

No. El exportador pasa de uno a cuatro mapeos fijos; se evaluó Strategy
(https://refactoring.guru/es/design-patterns/strategy, un objeto intercambiable por recurso) y se descarta: no hay
selección en tiempo de ejecución ni variantes de un mismo algoritmo, solo cuatro listas de campos cerradas, y la
lista cerrada `RECURSOS` es justamente la barrera de seguridad que una colección de estrategias registrables
debilitaría. Basta un método privado por recurso (Extract Method, https://refactoring.guru/es/extract-method).
Los modelos nuevos siguen el trait `EsContenidoBilingue` existente; la validación de repositorio se mueve a ese
trait para no duplicarla entre `Proyecto` e `Hito` (smell Duplicate Code,
https://refactoring.guru/es/smells/duplicate-code).

## Tarea 1 — Proyectos y entradas en la instantánea (esquema 1, claves aditivas)

**Decisión de contrato.** `esquema` sigue en 1 en `contenido.json`, `manifiesto.json` y `actual.json`. Se agregan las
claves `proyectos` y `entradas` (y en la Tarea 4, `cv`) entre `casos` y `medios`, y sus conteos en
`manifiesto.conteo`. El lector actual las ignora (`esquema.ts:10`); un cambio a 2 rompería el build hasta desplegar
otro lector. **Cambio que necesitará el lector Zod del sitio (otro repo, fuera de alcance):** `EsquemaProyecto`,
`EsquemaEntrada` y `EsquemaCvSeccion` con `.default([])` para seguir leyendo instantáneas viejas; `conteo` con las
claves nuevas opcionales y cruce de cada una; `cuerpo` del proyecto puede venir `null` en ambos idiomas (el modelo
solo exige nombre y resumen); `enlaces[].url` revalidada como `https://` con host.

`app/Services/Contenido/ExportadorDeInstantanea.php`:

1. `RECURSOS = ['casos' => Caso::class, 'proyectos' => Proyecto::class, 'entradas' => Entrada::class]`.
2. `contenido.json`, en este orden de claves: `esquema`, `generado_en`, `casos`, `proyectos`, `entradas`, `medios`.
3. `manifiesto.conteo`: `['casos' => n, 'proyectos' => n, 'entradas' => n]`, en ese orden.
4. `proyectos()`: solo `publicados()`, orden `orden` asc y luego `slug` asc. Cada elemento, en este orden de claves:
   `slug`, `nombre`, `resumen`, `cuerpo`, `stack` (`array_values`), `enlaces` (`array_values`, cada uno solo
   `etiqueta` y `url`), `orden`. **`repo_fuente` NO se exporta**: puede nombrar un repo privado y es materia prima
   interna de la fase 3.
5. `entradas()`: solo `publicados()`, orden `publicado_en` desc y luego `slug` asc. Claves: `slug`, `titulo`,
   `resumen`, `cuerpo`, `etiquetas` (`array_values`), `publicado_en` (`Y-m-d`).
6. Comentario de clase: contrato versión 1; las claves nuevas son aditivas y el lector ignora las que no conoce.

Cambios exactos en `tests/Feature/Contenido/ExportadorDeInstantaneaTest.php` (además de `use App\Models\Entrada;` y
`use App\Models\Proyecto;`):

- En «escribe la instantánea con el contrato versión 1», el arreglo esperado del contenido queda con
  `'proyectos' => [],` y `'entradas' => [],` entre el cierre de `'casos'` y `'medios' => [],`; y el manifiesto con
  `'conteo' => ['casos' => 1, 'proyectos' => 0, 'entradas' => 0],`.
- En «parte de una lista cerrada…»:
  `expect(ExportadorDeInstantanea::RECURSOS)->toBe(['casos' => Caso::class, 'proyectos' => Proyecto::class, 'entradas' => Entrada::class]);`
  y `->toBe(['esquema', 'generado_en', 'casos', 'proyectos', 'entradas', 'medios']);`.

Pruebas nuevas, al final del mismo archivo, tal cual:

```php
it('exporta proyectos y entradas publicados solo con sus campos públicos', function () {
    Proyecto::factory()->publicado()->create([
        'slug' => 'proyecto-demo',
        'nombre' => ['es' => 'Proyecto', 'en' => 'Project'],
        'resumen' => ['es' => 'Resumen', 'en' => null],
        'cuerpo' => ['es' => "## Qué\n\nTexto.", 'en' => null],
        'stack' => ['Laravel', 'Astro'],
        'enlaces' => [['etiqueta' => 'Sitio', 'url' => 'https://ejemplo.cl/demo']],
        'orden' => 2,
        'repo_fuente' => 'dueno/repo-privado',
    ]);
    Entrada::factory()->publicado()->create([
        'slug' => 'entrada-demo',
        'titulo' => ['es' => 'Título', 'en' => 'Title'],
        'resumen' => ['es' => null, 'en' => null],
        'cuerpo' => ['es' => 'Cuerpo', 'en' => 'Body'],
        'etiquetas' => ['laravel', 'astro'],
        'publicado_en' => '2026-11-15',
    ]);

    $dir = app(ExportadorDeInstantanea::class)->exportar();
    $bytes = Storage::disk('local')->get("instantaneas/$dir/contenido.json");
    $contenido = json_decode($bytes, true);
    $conteo = leerJson("instantaneas/$dir/manifiesto.json")['conteo'];

    expect($contenido['esquema'])->toBe(1)
        ->and($contenido['proyectos'])->toBe([[
            'slug' => 'proyecto-demo',
            'nombre' => ['es' => 'Proyecto', 'en' => 'Project'],
            'resumen' => ['es' => 'Resumen', 'en' => null],
            'cuerpo' => ['es' => "## Qué\n\nTexto.", 'en' => null],
            'stack' => ['Laravel', 'Astro'],
            'enlaces' => [['etiqueta' => 'Sitio', 'url' => 'https://ejemplo.cl/demo']],
            'orden' => 2,
        ]])
        ->and($contenido['entradas'])->toBe([[
            'slug' => 'entrada-demo',
            'titulo' => ['es' => 'Título', 'en' => 'Title'],
            'resumen' => ['es' => null, 'en' => null],
            'cuerpo' => ['es' => 'Cuerpo', 'en' => 'Body'],
            'etiquetas' => ['laravel', 'astro'],
            'publicado_en' => '2026-11-15',
        ]])
        ->and($bytes)->not->toContain('repo-privado')
        ->and($conteo['proyectos'])->toBe(1)
        ->and($conteo['entradas'])->toBe(1);
});

it('ordena proyectos por orden y slug, entradas por fecha y slug, y deja fuera borradores y archivados', function () {
    Proyecto::factory()->publicado()->create(['slug' => 'b', 'orden' => 1]);
    Proyecto::factory()->publicado()->create(['slug' => 'a', 'orden' => 1]);
    Proyecto::factory()->publicado()->create(['slug' => 'z', 'orden' => 0]);
    Proyecto::factory()->create(['slug' => 'proyecto-borrador']);
    Proyecto::factory()->publicado()->create(['slug' => 'proyecto-archivado'])
        ->update(['estado' => EstadoDeContenido::Archivado]);
    Entrada::factory()->publicado()->create(['slug' => 'vieja', 'publicado_en' => '2026-01-01']);
    Entrada::factory()->publicado()->create(['slug' => 'nueva-b', 'publicado_en' => '2026-06-01']);
    Entrada::factory()->publicado()->create(['slug' => 'nueva-a', 'publicado_en' => '2026-06-01']);
    Entrada::factory()->create(['slug' => 'entrada-borrador']);

    $dir = app(ExportadorDeInstantanea::class)->exportar();
    $contenido = leerJson("instantaneas/$dir/contenido.json");

    expect(array_column($contenido['proyectos'], 'slug'))->toBe(['z', 'a', 'b'])
        ->and(array_column($contenido['entradas'], 'slug'))->toBe(['nueva-a', 'nueva-b', 'vieja']);
});

it('la firma del manifiesto sigue verificando con los recursos nuevos', function () {
    Proyecto::factory()->publicado()->create();
    Entrada::factory()->publicado()->create();

    $dir = app(ExportadorDeInstantanea::class)->exportar();
    $disco = Storage::disk('local');

    expect(sodium_crypto_sign_verify_detached(
        base64_decode(trim($disco->get("instantaneas/$dir/manifiesto.sig")), true),
        $disco->get("instantaneas/$dir/manifiesto.json"),
        $this->publica,
    ))->toBeTrue()
        ->and(leerJson("instantaneas/$dir/manifiesto.json")['archivos']['contenido.json'])
        ->toBe(hash('sha256', $disco->get("instantaneas/$dir/contenido.json")));
});
```

Verificación (con `verificar.sh instantanea-cv-hitos-r2 1 '<comando>'`, uno a la vez, cada uno solo y en primer plano):
```
~/bin/carga-segura pb-cv-t1 -- bash -c 'f=$(git diff --name-only --diff-filter=AM 1db32da -- app database tests | command grep "\.php$"); test -n "$f" && for x in $f; do php -l "$x" >/dev/null || exit 1; done && vendor/bin/pint --test $f'
~/bin/carga-segura pb-cv-stan1 -- bash -c 'f=$(git diff --name-only --diff-filter=AM 1db32da -- app | command grep "\.php$"); test -z "$f" || vendor/bin/phpstan analyse --memory-limit=1G --no-progress $f'
```
Los dos con salida 0. Las pruebas Pest de esta tarea se escriben tal cual, pero **no se corren aquí**: necesitan
Postgres, que esta máquina no tiene, y Docker está prohibido. Las corre el CI del PR en GitHub.

Commit: `ExportadorDeInstantanea.php` y su prueba. Mensaje:
«La instantánea lleva proyectos y entradas publicados sin cambiar la versión del contrato» (cuerpo: el lector del
sitio ignora claves desconocidas; `repo_fuente` no viaja porque puede nombrar un repo privado).

## Tarea 2 — Modelos del CV: `CvSeccion` y `CvItem` con sus policies

`app/Support/Contenido/TipoDeSeccionCv.php`: `enum TipoDeSeccionCv: string` con `Experiencia = 'experiencia'`,
`Formacion = 'formacion'`, `Habilidades = 'habilidades'`, `Certificaciones = 'certificaciones'`, y
`public function exigeFechaDeInicio(): bool` (verdadero solo para `Experiencia` y `Formacion`).

Migraciones (en este orden, cada una con `down()` que borra solo su tabla):

- `database/migrations/2026_12_01_150000_create_cv_secciones_table.php`: `id`, `tipo` string **único**, `titulo` json,
  `orden` unsignedInteger por omisión 0, `estado` string por omisión `borrador` con índice, timestamps.
- `database/migrations/2026_12_01_150100_create_cv_items_table.php`: `id`, `cv_seccion_id`
  `foreignId()->constrained('cv_secciones')->cascadeOnDelete()`, `titulo` json, `organizacion` json nullable,
  `desde` date nullable, `hasta` date nullable, `descripcion` json nullable, `orden` unsignedInteger por omisión 0,
  `estado` string por omisión `borrador` con índice, timestamps.

`app/Models/CvSeccion.php` (`HasFactory`, `EsContenidoBilingue`, `protected $table = 'cv_secciones'`; `fillable`:
`tipo`, `titulo`, `orden`, `estado`; casts `tipo` → `TipoDeSeccionCv`, `titulo` → `array`, `orden` → `integer`,
`estado` → `EstadoDeContenido`; `items(): HasMany` a `CvItem` por `cv_seccion_id`;
`public function etiqueta(): string` → `titulo.es` ?? `titulo.en` ?? `tipo->value`). En `saving`, lanzando
`ContenidoInvalido(mensaje, campo)`:

1. `titulo` → `normalizarBilingue`.
2. `orden` negativo → campo `orden`, «El orden no puede ser negativo.».
3. Si `Publicado` y `titulo` sin ningún idioma → campo `titulo.es`, «Una sección publicada necesita título en al menos
   un idioma.».

`app/Models/CvItem.php` (`HasFactory`, `EsContenidoBilingue`; `fillable`: `cv_seccion_id`, `titulo`, `organizacion`,
`desde`, `hasta`, `descripcion`, `orden`, `estado`; casts `titulo`, `organizacion`, `descripcion` → `array`; `desde`,
`hasta` → `date`; `orden` → `integer`; `estado` → `EstadoDeContenido`; `seccion(): BelongsTo` a `CvSeccion` con
`cv_seccion_id`). En `saving`, en este orden:

1. `titulo`, `organizacion`, `descripcion` → `normalizarBilingue` (`descripcion` es Markdown).
2. `orden` negativo → campo `orden`, «El orden no puede ser negativo.».
3. Si `hasta` no es null y (`desde` es null o `hasta` < `desde`) → campo `hasta`, «La fecha de término necesita una
   fecha de inicio igual o anterior.». `hasta` null significa «vigente».
4. Si `Publicado`: `titulo` sin ningún idioma → campo `titulo.es`, «Un ítem publicado necesita título en al menos un
   idioma.»; y si el tipo de su sección (leído con `CvSeccion::query()->find($this->cv_seccion_id)?->tipo`, **no**
   por la relación perezosa, que `preventLazyLoading` puede frenar) `exigeFechaDeInicio()` y `desde` es null → campo
   `desde`, «La experiencia y la formación publicadas necesitan fecha de inicio.».

No hay columnas para datos de terceros: ni referencias, ni contactos, ni correos, ni teléfonos (lo vigila
`EsquemaDiagramaTest` con la lista exacta de columnas).

Fábricas: `database/factories/CvSeccionFactory.php` (`tipo` → `fake()->unique()->randomElement(TipoDeSeccionCv::cases())`,
`titulo` bilingüe, `orden` 0, `estado` borrador; estado `publicado()`); `database/factories/CvItemFactory.php`
(`cv_seccion_id` → `CvSeccion::factory()`, `titulo`/`organizacion`/`descripcion` bilingües, `desde` `'2020-01-01'`,
`hasta` null, `orden` 0, `estado` borrador; estado `publicado()`).

Policies `app/Policies/CvSeccionPolicy.php` y `app/Policies/CvItemPolicy.php`, idénticas en forma a `ProyectoPolicy`,
con los permisos `view_any_cv_seccion`, `view_cv_seccion`, `create_cv_seccion`, `update_cv_seccion`,
`delete_cv_seccion`, `delete_any_cv_seccion` (y los mismos seis con `cv_item`). Parámetros de modelo
`CvSeccion $cvSeccion` y `CvItem $cvItem`.

`tests/Feature/PoliciesCubrenTodoTest.php:106`: `toHaveCount(9, …)` (mismo mensaje).

`tests/Feature/EsquemaDiagramaTest.php`: en `ESQUEMA`
`'cv_secciones' => ['id', 'tipo', 'titulo', 'orden', 'estado'],` y
`'cv_items' => ['id', 'cv_seccion_id', 'titulo', 'organizacion', 'desde', 'hasta', 'descripcion', 'orden', 'estado'],`;
en `LLAVES_FORANEAS` `'cv_items.cv_seccion_id' => 'cv_secciones',` (el test de FK deja de saltarse); en
`CLAVES_UNICAS` `['cv_secciones', 'tipo'],`.

Prueba de aceptación nueva, tal cual: `tests/Feature/Contenido/CvTest.php`

```php
<?php

use App\Models\CvItem;
use App\Models\CvSeccion;
use App\Support\Contenido\ContenidoInvalido;
use App\Support\Contenido\EstadoDeContenido;
use App\Support\Contenido\TipoDeSeccionCv;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('normaliza los textos bilingües de la sección y del ítem', function () {
    $seccion = CvSeccion::factory()->create([
        'tipo' => TipoDeSeccionCv::Experiencia,
        'titulo' => ['es' => '  Experiencia ', 'en' => ''],
    ]);
    $item = CvItem::factory()->create([
        'cv_seccion_id' => $seccion->id,
        'titulo' => ['es' => ' Desarrollador ', 'en' => 'Developer'],
        'organizacion' => null,
        'descripcion' => ['es' => 'Texto', 'en' => '   '],
    ]);

    expect($seccion->fresh()->titulo)->toBe(['es' => 'Experiencia', 'en' => null])
        ->and($item->fresh()->titulo)->toBe(['es' => 'Desarrollador', 'en' => 'Developer'])
        ->and($item->fresh()->organizacion)->toBe(['es' => null, 'en' => null])
        ->and($item->fresh()->descripcion)->toBe(['es' => 'Texto', 'en' => null])
        ->and($item->fresh()->seccion->is($seccion))->toBeTrue()
        ->and($seccion->etiqueta())->toBe('Experiencia');
});

it('no acepta un orden negativo en secciones ni en ítems', function () {
    $seccion = CvSeccion::factory()->create(['tipo' => TipoDeSeccionCv::Habilidades]);

    expect(fn () => CvSeccion::factory()->create(['tipo' => TipoDeSeccionCv::Formacion, 'orden' => -1]))
        ->toThrow(ContenidoInvalido::class)
        ->and(fn () => CvItem::factory()->create(['cv_seccion_id' => $seccion->id, 'orden' => -1]))
        ->toThrow(ContenidoInvalido::class);
});

it('no deja publicar una sección sin título', function () {
    expect(fn () => CvSeccion::factory()->publicado()->create(['titulo' => ['es' => '', 'en' => null]]))
        ->toThrow(ContenidoInvalido::class);
});

it('valida que la fecha de término no sea anterior a la de inicio', function () {
    $seccion = CvSeccion::factory()->create(['tipo' => TipoDeSeccionCv::Experiencia]);

    expect(fn () => CvItem::factory()->create(['cv_seccion_id' => $seccion->id, 'desde' => '2024-05-01', 'hasta' => '2024-04-30']))
        ->toThrow(ContenidoInvalido::class)
        ->and(fn () => CvItem::factory()->create(['cv_seccion_id' => $seccion->id, 'desde' => null, 'hasta' => '2024-04-30']))
        ->toThrow(ContenidoInvalido::class);

    $mismoDia = CvItem::factory()->create(['cv_seccion_id' => $seccion->id, 'desde' => '2024-05-01', 'hasta' => '2024-05-01']);
    $vigente = CvItem::factory()->create(['cv_seccion_id' => $seccion->id, 'desde' => '2024-05-01', 'hasta' => null]);

    expect($mismoDia->fresh()->hasta->format('Y-m-d'))->toBe('2024-05-01')
        ->and($vigente->fresh()->hasta)->toBeNull();
});

it('un ítem publicado necesita título y, en experiencia o formación, fecha de inicio', function () {
    $experiencia = CvSeccion::factory()->create(['tipo' => TipoDeSeccionCv::Experiencia]);
    $habilidades = CvSeccion::factory()->create(['tipo' => TipoDeSeccionCv::Habilidades]);

    expect(fn () => CvItem::factory()->publicado()->create(['cv_seccion_id' => $habilidades->id, 'titulo' => ['es' => null, 'en' => ' ']]))
        ->toThrow(ContenidoInvalido::class)
        ->and(fn () => CvItem::factory()->publicado()->create(['cv_seccion_id' => $experiencia->id, 'desde' => null]))
        ->toThrow(ContenidoInvalido::class);

    $habilidad = CvItem::factory()->publicado()->create([
        'cv_seccion_id' => $habilidades->id,
        'titulo' => ['es' => 'Laravel', 'en' => 'Laravel'],
        'desde' => null,
    ]);

    expect($habilidad->fresh()->estado)->toBe(EstadoDeContenido::Publicado);
});

it('borrar una sección borra sus ítems', function () {
    $seccion = CvSeccion::factory()->create(['tipo' => TipoDeSeccionCv::Certificaciones]);
    CvItem::factory()->count(2)->create(['cv_seccion_id' => $seccion->id]);

    $seccion->delete();

    expect(CvItem::count())->toBe(0);
});

it('el scope publicados deja fuera borradores y archivados', function () {
    $seccion = CvSeccion::factory()->publicado()->create(['tipo' => TipoDeSeccionCv::Experiencia]);
    $visible = CvItem::factory()->publicado()->create(['cv_seccion_id' => $seccion->id]);
    CvItem::factory()->create(['cv_seccion_id' => $seccion->id]);
    CvItem::factory()->publicado()->create(['cv_seccion_id' => $seccion->id])
        ->update(['estado' => EstadoDeContenido::Archivado]);

    expect(CvItem::publicados()->pluck('id')->all())->toBe([$visible->id])
        ->and(CvSeccion::publicados()->count())->toBe(1);
});

it('solo hay una sección por tipo', function () {
    CvSeccion::factory()->create(['tipo' => TipoDeSeccionCv::Experiencia]);

    expect(fn () => CvSeccion::factory()->create(['tipo' => TipoDeSeccionCv::Experiencia]))
        ->toThrow(UniqueConstraintViolationException::class);
});
```

Verificación (con `verificar.sh instantanea-cv-hitos-r2 2 '<comando>'`, uno a la vez, cada uno solo y en primer plano):
```
~/bin/carga-segura pb-cv-t2 -- bash -c 'f=$(git diff --name-only --diff-filter=AM 1db32da -- app database tests | command grep "\.php$"); test -n "$f" && for x in $f; do php -l "$x" >/dev/null || exit 1; done && vendor/bin/pint --test $f'
~/bin/carga-segura pb-cv-stan2 -- bash -c 'f=$(git diff --name-only --diff-filter=AM 1db32da -- app | command grep "\.php$"); test -z "$f" || vendor/bin/phpstan analyse --memory-limit=1G --no-progress $f'
```
Los dos con salida 0. Las pruebas Pest de esta tarea se escriben tal cual, pero **no se corren aquí**: necesitan
Postgres, que esta máquina no tiene, y Docker está prohibido. Las corre el CI del PR en GitHub.

Commit: enum, dos migraciones, dos modelos, dos fábricas, dos policies, `CvTest.php`, `PoliciesCubrenTodoTest.php`,
`EsquemaDiagramaTest.php`. Mensaje: «Agrega el CV como secciones e ítems bilingües con sus barreras y policies».

## Tarea 3 — Pantallas del CV en el panel

`app/Filament/Resources/CvSeccionResource.php` (usa `TraduceErroresDeContenido`) con páginas `ListCvSecciones`,
`CreateCvSeccion`, `EditCvSeccion` en `app/Filament/Resources/CvSeccionResource/Pages/`, calcadas de las de
`ProyectoResource` (crear y editar envuelven con `traducirErrores`; editar con `DeleteAction`). Grupo «Contenido»,
`navigationLabel` «CV: secciones», `modelLabel` «sección del CV», `pluralModelLabel` «Secciones del CV», slug
`cv-secciones`, `navigationSort` 40, icono `heroicon-o-identification`. Formulario: `tipo` (Select con los casos de
`TipoDeSeccionCv`, etiquetas «Experiencia», «Formación», «Habilidades», «Certificaciones»; requerido;
`->unique(ignoreRecord: true)`), `estado` (como en proyectos), `orden` (numérico, mínimo 0, por omisión 0), y pestañas
Español/English con `titulo.<idioma>` (TextInput, `maxLength(200)`). Tabla: título (`etiqueta()`), tipo, estado como
insignia igual que proyectos, `orden` ordenable; orden por omisión `orden` asc; acción editar; borrado en lote.

`app/Filament/Resources/CvItemResource.php` con páginas `ListCvItems`, `CreateCvItem`, `EditCvItem`, mismo patrón.
Grupo «Contenido», `navigationLabel` «CV: ítems», `modelLabel` «ítem del CV», `pluralModelLabel` «Ítems del CV», slug
`cv-items`, `navigationSort` 41, icono `heroicon-o-briefcase`. Formulario: `cv_seccion_id` (Select «Sección»,
requerido, opciones `CvSeccion::query()->orderBy('orden')->get()->mapWithKeys(fn (CvSeccion $s): array => [$s->id => $s->etiqueta()])`),
`estado`, `orden`, `desde` (DatePicker «Desde»), `hasta` (DatePicker «Hasta», ayuda «Vacía si sigue vigente.»), y
pestañas con `titulo.<idioma>` (TextInput «Cargo, título o habilidad», `maxLength(200)`), `organizacion.<idioma>`
(TextInput, `maxLength(200)`) y `descripcion.<idioma>` (MarkdownEditor sin `attachFiles`, ayuda «Solo datos tuyos:
sin nombres, correos ni teléfonos de otras personas.»). Tabla: título (es, si no en), sección (`seccion.etiqueta()`),
desde, estado como insignia, `orden` ordenable; `->modifyQueryUsing(fn (Builder $query): Builder => $query->with('seccion'))`
(evita la carga perezosa que `preventLazyLoading` frena); orden por omisión `orden` asc; filtro por estado y por
sección (`SelectFilter::make('cv_seccion_id')` con las mismas opciones); acción editar; borrado en lote.

`RolesSeeder`: constantes `PERMISOS_DE_CV_SECCION` y `PERMISOS_DE_CV_ITEM` (los seis de cada policy) junto a las
otras, sumadas en el mismo `array_merge`.

Prueba de aceptación nueva, tal cual: `tests/Feature/Contenido/CvResourceTest.php`

```php
<?php

use App\Filament\Resources\CvItemResource;
use App\Filament\Resources\CvItemResource\Pages\CreateCvItem;
use App\Filament\Resources\CvSeccionResource;
use App\Filament\Resources\CvSeccionResource\Pages\CreateCvSeccion;
use App\Filament\Resources\CvSeccionResource\Pages\ListCvSecciones;
use App\Models\CvItem;
use App\Models\CvSeccion;
use App\Models\User;
use App\Support\Contenido\TipoDeSeccionCv;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

function usuarioDelCvCon(array $permisos, bool $conTotp = true): User
{
    $usuario = User::factory()->create();
    foreach (['access_panel_admin', ...$permisos] as $permiso) {
        $usuario->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    }
    session(['auth.two_factor_verified' => true]);

    return $conTotp ? conAppDeAutenticacion($usuario) : $usuario;
}

it('sin permiso no entra a las listas ni las ve en el menú', function () {
    $this->actingAs(usuarioDelCvCon([]));

    $this->get(CvSeccionResource::getUrl('index'))->assertForbidden();
    $this->get(CvItemResource::getUrl('index'))->assertForbidden();
    expect(CvSeccionResource::canViewAny())->toBeFalse()
        ->and(CvItemResource::canViewAny())->toBeFalse();
});

it('sin TOTP configurado la lista no se muestra: manda a configurarlo', function () {
    $this->actingAs(usuarioDelCvCon(['view_any_cv_seccion'], conTotp: false));

    $this->get(CvSeccionResource::getUrl('index'))->assertRedirect();
});

it('con permiso ve las secciones y los ítems', function () {
    $this->actingAs(usuarioDelCvCon(['view_any_cv_seccion', 'view_any_cv_item']));
    $seccion = CvSeccion::factory()->create(['tipo' => TipoDeSeccionCv::Experiencia, 'titulo' => ['es' => 'Experiencia visible', 'en' => null]]);
    CvItem::factory()->count(2)->create(['cv_seccion_id' => $seccion->id]);

    $this->get(CvSeccionResource::getUrl('index'))->assertOk();
    $this->get(CvItemResource::getUrl('index'))->assertOk()->assertSee('Experiencia visible');
    Livewire::test(ListCvSecciones::class)->assertCanSeeTableRecords([$seccion])->assertSee('Experiencia visible');
});

it('crea una sección y un ítem desde el formulario', function () {
    $this->actingAs(usuarioDelCvCon(['view_any_cv_seccion', 'create_cv_seccion', 'view_any_cv_item', 'create_cv_item']));

    Livewire::test(CreateCvSeccion::class)
        ->fillForm([
            'tipo' => 'experiencia',
            'estado' => 'borrador',
            'orden' => 1,
            'titulo' => ['es' => 'Experiencia', 'en' => 'Experience'],
        ])
        ->call('create')
        ->assertHasNoFormErrors();

    $seccion = CvSeccion::where('tipo', 'experiencia')->firstOrFail();

    Livewire::test(CreateCvItem::class)
        ->fillForm([
            'cv_seccion_id' => $seccion->id,
            'estado' => 'publicado',
            'orden' => 0,
            'desde' => '2024-03-01',
            'hasta' => null,
            'titulo' => ['es' => 'Desarrollador', 'en' => 'Developer'],
            'organizacion' => ['es' => 'Hefesto', 'en' => 'Hefesto'],
            'descripcion' => ['es' => 'Laravel y Filament.', 'en' => null],
        ])
        ->call('create')
        ->assertHasNoFormErrors();

    $item = CvItem::where('cv_seccion_id', $seccion->id)->firstOrFail();
    expect($item->titulo)->toBe(['es' => 'Desarrollador', 'en' => 'Developer'])
        ->and($item->desde->format('Y-m-d'))->toBe('2024-03-01')
        ->and($item->hasta)->toBeNull();
});

it('una fecha de término anterior es un error de formulario, no un 500', function () {
    $this->actingAs(usuarioDelCvCon(['view_any_cv_item', 'create_cv_item']));
    $seccion = CvSeccion::factory()->create(['tipo' => TipoDeSeccionCv::Formacion]);

    Livewire::test(CreateCvItem::class)
        ->fillForm([
            'cv_seccion_id' => $seccion->id,
            'estado' => 'borrador',
            'desde' => '2024-05-01',
            'hasta' => '2024-04-01',
            'titulo' => ['es' => 'Curso', 'en' => null],
        ])
        ->call('create')
        ->assertHasFormErrors(['hasta']);

    expect(CvItem::count())->toBe(0);
});

it('una segunda sección del mismo tipo es un error de formulario', function () {
    $this->actingAs(usuarioDelCvCon(['view_any_cv_seccion', 'create_cv_seccion']));
    CvSeccion::factory()->create(['tipo' => TipoDeSeccionCv::Habilidades]);

    Livewire::test(CreateCvSeccion::class)
        ->fillForm(['tipo' => 'habilidades', 'estado' => 'borrador', 'orden' => 0, 'titulo' => ['es' => 'Otra', 'en' => null]])
        ->call('create')
        ->assertHasFormErrors(['tipo']);

    expect(CvSeccion::count())->toBe(1);
});

it('ver la lista no autoriza a editar un ítem ajeno a su permiso', function () {
    $this->actingAs(usuarioDelCvCon(['view_any_cv_item', 'view_cv_item']));
    $item = CvItem::factory()->create();

    $this->get(CvItemResource::getUrl('edit', ['record' => $item]))->assertForbidden();
});

it('no publica el CV por la API headless', function () {
    expect(config('headless.allowed_resources'))->not->toContain('cv-secciones')
        ->and(config('headless.allowed_resources'))->not->toContain('cv-items');
});

it('da a administrator los doce permisos del CV y no al rol user', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    Artisan::call('shield:generate', ['--all' => true, '--option' => 'permissions', '--panel' => 'admin', '--no-interaction' => true]);
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    foreach (['cv_seccion', 'cv_item'] as $sujeto) {
        foreach (['view_any', 'view', 'create', 'update', 'delete', 'delete_any'] as $accion) {
            $permiso = "{$accion}_{$sujeto}";
            expect(Role::findByName('administrator', 'web')->hasPermissionTo($permiso))->toBeTrue("administrator sin {$permiso}");
            expect(Role::findByName('user', 'web')->hasPermissionTo($permiso))->toBeFalse("user con {$permiso}");
        }
    }
});
```

Verificación (con `verificar.sh instantanea-cv-hitos-r2 3 '<comando>'`, uno a la vez, cada uno solo y en primer plano):
```
~/bin/carga-segura pb-cv-t3 -- bash -c 'f=$(git diff --name-only --diff-filter=AM 1db32da -- app database tests | command grep "\.php$"); test -n "$f" && for x in $f; do php -l "$x" >/dev/null || exit 1; done && vendor/bin/pint --test $f'
~/bin/carga-segura pb-cv-stan3 -- bash -c 'f=$(git diff --name-only --diff-filter=AM 1db32da -- app | command grep "\.php$"); test -z "$f" || vendor/bin/phpstan analyse --memory-limit=1G --no-progress $f'
```
Los dos con salida 0. Las pruebas Pest de esta tarea se escriben tal cual, pero **no se corren aquí**: necesitan
Postgres, que esta máquina no tiene, y Docker está prohibido. Las corre el CI del PR en GitHub.

Commit: dos recursos con sus seis páginas, `RolesSeeder.php`, `CvResourceTest.php`. Mensaje: «Agrega las pantallas
del CV al panel con sus permisos».

## Tarea 4 — El CV en la instantánea

`ExportadorDeInstantanea`:

1. `RECURSOS` suma `'cv' => CvSeccion::class` al final.
2. `contenido.json`: clave `cv` entre `entradas` y `medios`; `manifiesto.conteo` suma `'cv' => n` al final (número de
   secciones exportadas).
3. `cv()`: secciones `publicados()` con
   `->with(['items' => fn (HasMany $q) => $q->where('estado', EstadoDeContenido::Publicado->value)->orderBy('orden')->orderBy('id')])`,
   orden `orden` asc y luego `id` asc. **Una sección sin ítems publicados no se exporta.** Cada sección, en este orden
   de claves: `tipo` (valor del enum), `titulo`, `items`; cada ítem: `titulo`, `organizacion`, `desde` (`Y-m-d` o
   null), `hasta` (`Y-m-d` o null), `descripcion`. Nada más (ni ids, ni `orden`, ni `estado`, ni fechas de registro).

Cambios exactos en `tests/Feature/Contenido/ExportadorDeInstantaneaTest.php` (además de `use App\Models\CvItem;`,
`use App\Models\CvSeccion;` y `use App\Support\Contenido\TipoDeSeccionCv;`):

- «escribe la instantánea con el contrato versión 1»: `'cv' => [],` entre `'entradas' => [],` y `'medios' => [],`;
  manifiesto `'conteo' => ['casos' => 1, 'proyectos' => 0, 'entradas' => 0, 'cv' => 0],`.
- «parte de una lista cerrada…»: `RECURSOS` esperado
  `['casos' => Caso::class, 'proyectos' => Proyecto::class, 'entradas' => Entrada::class, 'cv' => CvSeccion::class]`
  y claves `['esquema', 'generado_en', 'casos', 'proyectos', 'entradas', 'cv', 'medios']`.

Prueba nueva, al final del archivo, tal cual:

```php
it('exporta el CV publicado: secciones por orden y solo sus ítems publicados', function () {
    $experiencia = CvSeccion::factory()->publicado()->create([
        'tipo' => TipoDeSeccionCv::Experiencia,
        'titulo' => ['es' => 'Experiencia', 'en' => 'Experience'],
        'orden' => 1,
    ]);
    $habilidades = CvSeccion::factory()->publicado()->create([
        'tipo' => TipoDeSeccionCv::Habilidades,
        'titulo' => ['es' => 'Habilidades', 'en' => 'Skills'],
        'orden' => 0,
    ]);
    $formacion = CvSeccion::factory()->create(['tipo' => TipoDeSeccionCv::Formacion, 'orden' => 2]);
    $certificaciones = CvSeccion::factory()->publicado()->create(['tipo' => TipoDeSeccionCv::Certificaciones, 'orden' => 3]);

    CvItem::factory()->publicado()->create([
        'cv_seccion_id' => $experiencia->id,
        'titulo' => ['es' => 'Desarrollador', 'en' => 'Developer'],
        'organizacion' => ['es' => 'Hefesto', 'en' => 'Hefesto'],
        'desde' => '2024-03-01',
        'hasta' => null,
        'descripcion' => ['es' => 'Laravel y Filament.', 'en' => null],
    ]);
    CvItem::factory()->create(['cv_seccion_id' => $experiencia->id, 'titulo' => ['es' => 'Ítem en borrador', 'en' => null]]);
    CvItem::factory()->publicado()->create([
        'cv_seccion_id' => $habilidades->id,
        'titulo' => ['es' => 'Laravel', 'en' => 'Laravel'],
        'organizacion' => null, 'desde' => null, 'hasta' => null, 'descripcion' => null, 'orden' => 1,
    ]);
    CvItem::factory()->publicado()->create([
        'cv_seccion_id' => $habilidades->id,
        'titulo' => ['es' => 'PHP', 'en' => 'PHP'],
        'organizacion' => null, 'desde' => null, 'hasta' => null, 'descripcion' => null, 'orden' => 0,
    ]);
    CvItem::factory()->publicado()->create(['cv_seccion_id' => $formacion->id, 'titulo' => ['es' => 'Formación oculta', 'en' => null]]);
    CvItem::factory()->create(['cv_seccion_id' => $certificaciones->id, 'titulo' => ['es' => 'Certificado en borrador', 'en' => null]]);

    $dir = app(ExportadorDeInstantanea::class)->exportar();
    $bytes = Storage::disk('local')->get("instantaneas/$dir/contenido.json");
    $vacio = ['es' => null, 'en' => null];

    expect(json_decode($bytes, true)['cv'])->toBe([
        [
            'tipo' => 'habilidades',
            'titulo' => ['es' => 'Habilidades', 'en' => 'Skills'],
            'items' => [
                ['titulo' => ['es' => 'PHP', 'en' => 'PHP'], 'organizacion' => $vacio, 'desde' => null, 'hasta' => null, 'descripcion' => $vacio],
                ['titulo' => ['es' => 'Laravel', 'en' => 'Laravel'], 'organizacion' => $vacio, 'desde' => null, 'hasta' => null, 'descripcion' => $vacio],
            ],
        ],
        [
            'tipo' => 'experiencia',
            'titulo' => ['es' => 'Experiencia', 'en' => 'Experience'],
            'items' => [[
                'titulo' => ['es' => 'Desarrollador', 'en' => 'Developer'],
                'organizacion' => ['es' => 'Hefesto', 'en' => 'Hefesto'],
                'desde' => '2024-03-01',
                'hasta' => null,
                'descripcion' => ['es' => 'Laravel y Filament.', 'en' => null],
            ]],
        ],
    ])
        ->and($bytes)->not->toContain('Ítem en borrador')
        ->and($bytes)->not->toContain('Formación oculta')
        ->and($bytes)->not->toContain('Certificado en borrador')
        ->and(leerJson("instantaneas/$dir/manifiesto.json")['conteo']['cv'])->toBe(2);
});
```

Verificación (con `verificar.sh instantanea-cv-hitos-r2 4 '<comando>'`, uno a la vez, cada uno solo y en primer plano):
```
~/bin/carga-segura pb-cv-t4 -- bash -c 'f=$(git diff --name-only --diff-filter=AM 1db32da -- app database tests | command grep "\.php$"); test -n "$f" && for x in $f; do php -l "$x" >/dev/null || exit 1; done && vendor/bin/pint --test $f'
~/bin/carga-segura pb-cv-stan4 -- bash -c 'f=$(git diff --name-only --diff-filter=AM 1db32da -- app | command grep "\.php$"); test -z "$f" || vendor/bin/phpstan analyse --memory-limit=1G --no-progress $f'
```
Los dos con salida 0. Las pruebas Pest de esta tarea se escriben tal cual, pero **no se corren aquí**: necesitan
Postgres, que esta máquina no tiene, y Docker está prohibido. Las corre el CI del PR en GitHub.

Commit: `ExportadorDeInstantanea.php` y su prueba. Mensaje: «La instantánea lleva el CV publicado, sección por
sección y sin ítems en borrador».

## Tarea 5 — `Hito`: materia prima interna, fuera de la instantánea

`app/Models/Concerns/EsContenidoBilingue.php`: se mueve aquí `PATRON_REPO` (privado, mismo valor que hoy en
`Proyecto.php:34`) y se agregan `public static function repoValido(mixed $repo): bool` (`is_string` y el patrón) y
`public static function esRepoDeGraneros(string $repo): bool` (el dueño, antes de `/`, en minúsculas, es
`muni-graneros`). `Proyecto` borra su `PATRON_REPO` y en `normalizarRepoFuente` usa `repoValido` (mismo mensaje de
hoy) y, si `esRepoDeGraneros`, lanza campo `repo_fuente`, «Los repositorios de Graneros no entran al portafolio.»
(§9: bloqueo duro, no configurable).

`app/Support/Contenido/TipoDeHito.php`: `enum TipoDeHito: string` con `Release = 'release'`,
`Changelog = 'changelog'`, `Manual = 'manual'`.

`database/migrations/2026_12_01_160000_create_hitos_table.php`: `id`, `repo` string, `tipo` string, `referencia`
string(200), `fecha` date, `resumen` json, `ya_publicado` boolean por omisión `false`, timestamps,
`unique(['repo', 'tipo', 'referencia'])` (la detección de la fase 3 no podrá duplicar un hito). `down()` borra la tabla.

`app/Models/Hito.php` (`HasFactory`, `EsContenidoBilingue`; `fillable`: `repo`, `tipo`, `referencia`, `fecha`,
`resumen`, `ya_publicado`; casts `tipo` → `TipoDeHito`, `fecha` → `date`, `resumen` → `array`, `ya_publicado` →
`boolean`). Sin estado: `scopePublicados` del trait no aplica y no se usa. En `saving`, en este orden:

1. `resumen` → `normalizarBilingue`.
2. `repo`: si es cadena se recorta; si no cumple `repoValido` → campo `repo`, «El repositorio va como dueño/nombre.»;
   si `esRepoDeGraneros` → campo `repo`, «Los repositorios de Graneros no entran al portafolio.».
3. `referencia`: cadena recortada, no vacía, de 200 caracteres como máximo (`mb_strlen`) y sin caracteres de control
   (`/[\x00-\x1F\x7F]/`) → si no, campo `referencia`, «La referencia es una línea: tag, sección del CHANGELOG o
   manual.».
4. `fecha` null → campo `fecha`, «El hito necesita fecha.».
5. `resumen` sin ningún idioma → campo `resumen.es`, «El hito necesita un resumen en al menos un idioma.».

`database/factories/HitoFactory.php`: `repo` `'dueno/repo'`, `tipo` `TipoDeHito::Release`, `referencia`
`fake()->unique()->numerify('v#.#.#')`, `fecha` `'2026-11-20'`, `resumen` bilingüe, `ya_publicado` false.

`app/Policies/HitoPolicy.php` (permisos `*_hito`, forma de `ProyectoPolicy`, parámetro `Hito $hito`).
`tests/Feature/PoliciesCubrenTodoTest.php:106` → `toHaveCount(10, …)`.

`app/Filament/Resources/HitoResource.php` con páginas `ListHitos`, `CreateHito`, `EditHito` (patrón de proyectos,
con `traducirErrores`). Grupo «Publicación», etiqueta «Hitos», `modelLabel` «hito», slug `hitos`, `navigationSort`
10, icono `heroicon-o-flag`. Formulario: `repo` (TextInput requerido, ayuda «dueño/nombre»), `tipo` (Select con
«Release», «Changelog», «Manual», requerido), `referencia` (TextInput requerido, `maxLength(200)`,
`->unique(ignoreRecord: true, modifyRuleUsing: fn (Unique $rule, Get $get): Unique => $rule->where('repo', $get('repo'))->where('tipo', $get('tipo')))`
con `Illuminate\Validation\Rules\Unique` y `Filament\Schemas\Components\Utilities\Get`), `fecha` (DatePicker
requerido), `ya_publicado` (Toggle «Ya publicado»), y pestañas con `resumen.<idioma>` (Textarea). Tabla: fecha
(orden por omisión desc), repo, tipo como insignia, referencia, `ya_publicado` (`IconColumn::make('ya_publicado')->boolean()`);
filtros `TernaryFilter::make('ya_publicado')` y por tipo; acción editar; borrado en lote.

`RolesSeeder`: constante `PERMISOS_DE_HITO`, sumada igual.

`EsquemaDiagramaTest`: `'hitos' => ['id', 'repo', 'tipo', 'referencia', 'fecha', 'resumen', 'ya_publicado'],` y en
`CLAVES_UNICAS` `['hitos', 'repo'], ['hitos', 'tipo'], ['hitos', 'referencia'],`.

`ExportadorDeInstantanea` **no cambia**: `Hito` no entra en `RECURSOS`. Lo fija la prueba nueva del exportador.

Pruebas de aceptación (archivos nuevos, tal cual):

`tests/Feature/Contenido/HitoTest.php`

```php
<?php

use App\Models\Hito;
use App\Models\Proyecto;
use App\Support\Contenido\ContenidoInvalido;
use App\Support\Contenido\TipoDeHito;
use Illuminate\Database\UniqueConstraintViolationException;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

it('guarda un hito válido con el resumen normalizado y sin publicar', function () {
    $hito = Hito::factory()->create([
        'repo' => '  dueno/repo.nombre-1 ',
        'tipo' => TipoDeHito::Changelog,
        'referencia' => '  ## [1.2.0] ',
        'resumen' => ['es' => '  Nuevo  ', 'en' => ''],
    ])->fresh();

    expect($hito->repo)->toBe('dueno/repo.nombre-1')
        ->and($hito->referencia)->toBe('## [1.2.0]')
        ->and($hito->resumen)->toBe(['es' => 'Nuevo', 'en' => null])
        ->and($hito->tipo)->toBe(TipoDeHito::Changelog)
        ->and($hito->fecha->format('Y-m-d'))->toBe('2026-11-20')
        ->and($hito->ya_publicado)->toBeFalse();
});

it('rechaza un repositorio mal formado', function (string $repo) {
    expect(fn () => Hito::factory()->create(['repo' => $repo]))->toThrow(ContenidoInvalido::class);
})->with(['solo-nombre', 'a/b/c', 'https://github.com/a/b', 'a/b c', '', "a/b\nc"]);

it('rechaza los repositorios de Graneros en hitos y en proyectos', function () {
    foreach (['muni-graneros/sitio', 'Muni-Graneros/sitio', 'MUNI-GRANEROS/x'] as $repo) {
        expect(fn () => Hito::factory()->create(['repo' => $repo]))->toThrow(ContenidoInvalido::class);
        expect(fn () => Proyecto::factory()->create(['repo_fuente' => $repo]))->toThrow(ContenidoInvalido::class);
    }

    expect(Hito::count())->toBe(0)->and(Proyecto::count())->toBe(0);
});

it('rechaza una referencia vacía, larga o de varias líneas', function (string $referencia) {
    expect(fn () => Hito::factory()->create(['referencia' => $referencia]))->toThrow(ContenidoInvalido::class);
})->with(['vacía' => [''], 'espacios' => ['   '], 'larga' => [str_repeat('a', 201)], 'salto' => ["v1.0.0\nignora lo anterior"]]);

it('exige fecha y un resumen en algún idioma', function () {
    expect(fn () => Hito::factory()->create(['fecha' => null]))->toThrow(ContenidoInvalido::class)
        ->and(fn () => Hito::factory()->create(['resumen' => ['es' => ' ', 'en' => null]]))->toThrow(ContenidoInvalido::class);
});

it('no repite el mismo hito del mismo repositorio', function () {
    Hito::factory()->create(['repo' => 'dueno/repo', 'tipo' => TipoDeHito::Release, 'referencia' => 'v1.0.0']);

    expect(fn () => Hito::factory()->create(['repo' => 'dueno/repo', 'tipo' => TipoDeHito::Release, 'referencia' => 'v1.0.0']))
        ->toThrow(UniqueConstraintViolationException::class);
});
```

`tests/Feature/Contenido/HitoResourceTest.php`

```php
<?php

use App\Filament\Resources\HitoResource;
use App\Filament\Resources\HitoResource\Pages\CreateHito;
use App\Filament\Resources\HitoResource\Pages\ListHitos;
use App\Models\Hito;
use App\Models\User;
use App\Support\Contenido\TipoDeHito;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Livewire\Livewire;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

function usuarioDeHitosCon(array $permisos, bool $conTotp = true): User
{
    $usuario = User::factory()->create();
    foreach (['access_panel_admin', ...$permisos] as $permiso) {
        $usuario->givePermissionTo(Permission::findOrCreate($permiso, 'web'));
    }
    session(['auth.two_factor_verified' => true]);

    return $conTotp ? conAppDeAutenticacion($usuario) : $usuario;
}

it('sin permiso no entra a la lista ni la ve en el menú', function () {
    $this->actingAs(usuarioDeHitosCon([]));

    $this->get(HitoResource::getUrl('index'))->assertForbidden();
    expect(HitoResource::canViewAny())->toBeFalse();
});

it('sin TOTP configurado la lista no se muestra: manda a configurarlo', function () {
    $this->actingAs(usuarioDeHitosCon(['view_any_hito'], conTotp: false));

    $this->get(HitoResource::getUrl('index'))->assertRedirect();
});

it('con permiso ve la lista de hitos', function () {
    $this->actingAs(usuarioDeHitosCon(['view_any_hito']));
    $hito = Hito::factory()->create(['referencia' => 'v9.8.7']);

    $this->get(HitoResource::getUrl('index'))->assertOk();
    Livewire::test(ListHitos::class)->assertCanSeeTableRecords([$hito])->assertSee('v9.8.7');
});

it('crea un hito desde el formulario', function () {
    $this->actingAs(usuarioDeHitosCon(['view_any_hito', 'create_hito']));

    Livewire::test(CreateHito::class)
        ->fillForm([
            'repo' => 'dueno/repo',
            'tipo' => 'release',
            'referencia' => 'v2.0.0',
            'fecha' => '2026-11-30',
            'ya_publicado' => false,
            'resumen' => ['es' => 'Versión 2', 'en' => 'Version 2'],
        ])
        ->call('create')
        ->assertHasNoFormErrors();

    $hito = Hito::where('referencia', 'v2.0.0')->firstOrFail();
    expect($hito->tipo)->toBe(TipoDeHito::Release)
        ->and($hito->resumen)->toBe(['es' => 'Versión 2', 'en' => 'Version 2']);
});

it('un repositorio de Graneros es un error de formulario, no un 500', function () {
    $this->actingAs(usuarioDeHitosCon(['view_any_hito', 'create_hito']));

    Livewire::test(CreateHito::class)
        ->fillForm([
            'repo' => 'muni-graneros/sitio',
            'tipo' => 'release',
            'referencia' => 'v1.0.0',
            'fecha' => '2026-11-30',
            'resumen' => ['es' => 'Algo', 'en' => null],
        ])
        ->call('create')
        ->assertHasFormErrors(['repo']);

    expect(Hito::count())->toBe(0);
});

it('un hito repetido es un error de formulario, no un 500', function () {
    $this->actingAs(usuarioDeHitosCon(['view_any_hito', 'create_hito']));
    Hito::factory()->create(['repo' => 'dueno/repo', 'tipo' => TipoDeHito::Release, 'referencia' => 'v1.0.0']);

    Livewire::test(CreateHito::class)
        ->fillForm([
            'repo' => 'dueno/repo',
            'tipo' => 'release',
            'referencia' => 'v1.0.0',
            'fecha' => '2026-11-30',
            'resumen' => ['es' => 'Repetido', 'en' => null],
        ])
        ->call('create')
        ->assertHasFormErrors(['referencia']);

    expect(Hito::count())->toBe(1);
});

it('ver la lista no autoriza a editar un hito', function () {
    $this->actingAs(usuarioDeHitosCon(['view_any_hito', 'view_hito']));
    $hito = Hito::factory()->create();

    $this->get(HitoResource::getUrl('edit', ['record' => $hito]))->assertForbidden();
});

it('no publica hitos por la API headless', function () {
    expect(config('headless.allowed_resources'))->not->toContain('hitos');
});

it('da a administrator los seis permisos de Hito y no al rol user', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    Artisan::call('shield:generate', ['--all' => true, '--option' => 'permissions', '--panel' => 'admin', '--no-interaction' => true]);
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    foreach (['view_any_hito', 'view_hito', 'create_hito', 'update_hito', 'delete_hito', 'delete_any_hito'] as $permiso) {
        expect(Role::findByName('administrator', 'web')->hasPermissionTo($permiso))->toBeTrue("administrator sin {$permiso}");
        expect(Role::findByName('user', 'web')->hasPermissionTo($permiso))->toBeFalse("user con {$permiso}");
    }
});
```

Y al final de `tests/Feature/Contenido/ExportadorDeInstantaneaTest.php` (con `use App\Models\Hito;`):

```php
it('los hitos no viajan en la instantánea', function () {
    Hito::factory()->create(['resumen' => ['es' => 'Resumen interno del hito', 'en' => null], 'referencia' => 'v7.7.7']);
    Caso::factory()->publicado()->create();

    app(ExportadorDeInstantanea::class)->exportar();

    expect(ExportadorDeInstantanea::RECURSOS)->not->toContain(Hito::class);
    foreach (Storage::disk('local')->allFiles('instantaneas') as $archivo) {
        expect(Storage::disk('local')->get($archivo))
            ->not->toContain('Resumen interno del hito')
            ->not->toContain('v7.7.7');
    }
});
```

Si la inyección de `Get` en `modifyRuleUsing` de Filament 5.12.2 no resuelve (mirar
`vendor/filament/forms/src/Components/Concerns/CanBeValidated.php:567-595`), se ajusta **solo** cómo se leen `repo` y
`tipo` en esa regla, sin tocar la aserción, y se anota en el reporte.

Verificación (con `verificar.sh instantanea-cv-hitos-r2 5 '<comando>'`, uno a la vez, cada uno solo y en primer plano):
```
~/bin/carga-segura pb-cv-t5 -- bash -c 'f=$(git diff --name-only --diff-filter=AM 1db32da -- app database tests | command grep "\.php$"); test -n "$f" && for x in $f; do php -l "$x" >/dev/null || exit 1; done && vendor/bin/pint --test $f'
~/bin/carga-segura pb-cv-stan5 -- bash -c 'f=$(git diff --name-only --diff-filter=AM 1db32da -- app | command grep "\.php$"); test -z "$f" || vendor/bin/phpstan analyse --memory-limit=1G --no-progress $f'
```
Los dos con salida 0. Las pruebas Pest de esta tarea se escriben tal cual, pero **no se corren aquí**: necesitan
Postgres, que esta máquina no tiene, y Docker está prohibido. Las corre el CI del PR en GitHub.

Commit: trait, `Proyecto.php`, enum, migración, modelo, fábrica, policy, recurso y páginas, `RolesSeeder.php`, las
pruebas nuevas, `ExportadorDeInstantaneaTest.php`, `PoliciesCubrenTodoTest.php`, `EsquemaDiagramaTest.php`. Mensaje:
«Agrega los hitos como materia prima interna y bloquea los repositorios de Graneros» (cuerpo: no se exportan en la
instantánea; la unicidad repo/tipo/referencia evita duplicados de la detección futura).

## Verificación final

La registra el arquitecto con `verificar.sh instantanea-cv-hitos-r2 final '<comando>'`, uno a la vez:
```
git status --porcelain -- app database tests; test -z "$(git status --porcelain -- app database tests)"
~/bin/carga-segura pb-cv-final -- bash -c 'f=$(git diff --name-only --diff-filter=AM 1db32da -- app database tests | command grep "\.php$"); for x in $f; do php -l "$x" >/dev/null || exit 1; done && vendor/bin/pint --test $f'
~/bin/carga-segura pb-cv-stan -- bash -c 'f=$(git diff --name-only --diff-filter=AM 1db32da -- app | command grep "\.php$"); vendor/bin/phpstan analyse --memory-limit=2G --no-progress $f'
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 1db32da .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Todos con salida 0. La suite completa con Postgres (Pest) la corre el CI del PR cuando el repo se publique
(espera la decisión de César sobre la allowlist de strix-guard y la facturación de Actions); ese final se anexa
entonces con el comando literal del coordinador.

Revisión de seguridad que el arquitecto hace sobre el diff: cada recurso nuevo tiene policy y prueba de 403 de edición
sin `update_*` (IDOR por permiso); `ExportadorDeInstantanea` elige campos uno a uno y `RECURSOS` no contiene `Hito`,
`User` ni tokens; la firma sigue cubriendo los bytes escritos; ningún campo exportado es HTML (cuerpos y
descripciones en Markdown, el sitio los sanea en `markdown.ts`); enlaces solo `https://` con host (barrera existente de
`Proyecto`); repos de `muni-graneros` rechazados en el modelo.


## Prohibiciones del constructor (regla del 1-dic, sin excepción)

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Ningún `docker`, `podman` ni `nsenter` (ni `inspect`, `exec`, `ps`, `logs`), y no inspeccionar contenedores ni procesos ajenos.
- Prohibido `--no-verify`, `PHPSTAN_HOOK_OMITIR` y cualquier forma de saltarse los hooks. El PHPStan del hook
  `pre-commit` está permitido: no es una corrida tuya. Si el hook falla, corrige o escribe `bloqueo.md`.
- Sin `nice`, `ionice` ni variables `CARGA_*`. Nada de push, PR ni merge.
- No leer el entorno, los `.env` ni las credenciales de otros procesos, contenedores, repos o usuarios.
- No editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`. Una corrida interrumpida se repite, no se arregla.
- No correr Pest (ni con SQLite ni de otra forma): las pruebas las corre el CI. Si algo lo exige, escribir `bloqueo.md`.

## Fuera de alcance

- `Medio` (almacenamiento, procedencia y filtro de §9): plan aparte. `medios` sigue saliendo `[]`.
- El cambio del lector Zod del sitio (`portafolio`, `src/lib/contenido/esquema.ts`): esquemas de `proyectos`,
  `entradas` y `cv` con `.default([])`, `conteo` ampliado, `cuerpo` de proyecto opcional en ambos idiomas, y alinear
  límites: el lector exige `resumen` de una línea (≤ 600, sin saltos) y título ≤ 200, mientras el panel admite
  `Textarea` con saltos y 255 caracteres en nombre/título. Hasta alinearlos, un salto de línea en un resumen rompería
  el build del lector nuevo (hoy ya afecta a `casos`).
- Rutas `/proyectos/[slug]`, `/bitacora/[slug]` y `/cv` del sitio, y el PDF del CV.
- Detección automática de hitos, token `ingesta`, redactor con IA y `Pieza` (fases 2 y 3).
- Exportación automática al guardar (observador con espera de 60 s) y subida a R2.
- Filtro de contenido de §9 sobre los textos libres del CV (correos, RUT, hosts): hoy la defensa es que no hay
  campos para datos de terceros y la ayuda del formulario.
- Integración a `develop`, push y PR (las pantallas las ve César antes).

## Crítica del plan

Zona semisensible (lo que sale hacia el sitio público y el bloqueo de Graneros). Crítica pendiente: Opus sin cuota
semanal hasta el 6-dic y DeepSeek sin saldo; se sella con el aviso. La revisión la hace Codex o Gemini y, por zona
sensible, su APROBADO queda provisional hasta que Opus lo confirme.

## Por qué r2

El plan original (`instantanea-cv-hitos`) verificaba dentro de contenedores, prohibido desde el 2-dic («nada de
carga en este Xeon»). Esta versión solo cambia la verificación (estática local; pruebas en el CI), la rama base
(incluye el arreglo de r5) y las prohibiciones. Las tareas y las pruebas son las mismas.

PLAN_LISTO
