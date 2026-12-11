# Plan — muni-p0-perfil-institucion-gh (paso 0 de la línea de productos municipales, primera ola)

- Repo: hefesto-scaffold (Hefesto, cuenta personal). Worktree `~/ai-worktrees/hefesto-scaffold-muni-p0`, rama
  `feature/muni-p0-perfil-institucion`, desde `origin/develop a62d497a`.
- Spec: `docs/superpowers/specs/2026-12-01-muni-producto-paso0-aislamiento-design.md` de la rama local
  `feature/docs-muni-producto-specs` (commit `ef3c2b7f`), en especial §5.1, P0-3, P0-4 y la enmienda P0-1b.
  **Esta rama no contiene la spec**: lo que importa de ella está copiado aquí.
- Autorización: César autorizó sellar y construir el paso 0 el 1-dic (marca blanca con «Hecho con Hefesto»
  discreto, isla propia por municipio con país declarado). Zona sensible (migración): Copilot critica y revisa.
- Alcance de esta ola: solo lo que se puede construir **sin** las piezas que todavía no están en `develop`
  (`nucleo-piezas-comunes`, `plataforma-unificada`, `hefesto-desplegar`, `islas-aislamiento-vivo`). Quedan
  fuera P0-2 completo, P0-5 a P0-11.

## Diagnóstico

1. **No hay identidad de cliente como dato.** La identidad visible sale de `config/sitio.php:45-53`
   (`sitio.entidad`: tipo, nombre, url, dirección, teléfono, correo) y de `AdminPanelProvider.php:72`
   (`->brandName('Administración')`, fijo). No existe modelo ni tabla de ajustes, ni `spatie/laravel-settings`.
   La spec exige un **perfil de institución** editable por el administrador del cliente, nunca en el repo (O2).
2. **El pie de la landing afirma algo falso.** `resources/views/components/sitio/pie.blade.php:25` dice «se tratan
   según la Ley 21.719». La 21.719 entra en vigencia el 15-10-2027 (Ley 21.855, que posterga su entrada en
   vigencia; fuente: Biblioteca del Congreso Nacional, bcn.cl/leychile, verificada por el coordinador de Hefesto
   el 1-dic y fijada como redacción obligatoria por César); hoy rige la Ley 19.628.
3. **No hay atribución** «Hecho con Hefesto» (decisión de César: marca blanca con atribución discreta en el pie).
4. **La cuenta de contraste solo existe en tests.** `tests/Feature/Sitio/PaletaDelSitioSigueLaEntidadTest.php:40-45`
   define una función global `razonDeContraste()` y `tests/Generador/PaletaDeLaConsolaSigueLaEntidadTest.php:123-132`
   repite la cuenta en closures locales (no hay redeclaración hoy). P0-4 necesita la misma cuenta en código de
   producción (validar el color del cliente), y no se puede depender de un archivo de test. Fórmula: WCAG 2.2,
   definición de «relative luminance» y «contrast ratio» (w3.org/TR/WCAG22, sección de definiciones). WCAG 2.2
   todavía publica el umbral de canal 0.03928 (el valor 0.04045 de sRGB no cambia ningún resultado en 8 bits).
5. **Nada impide que la identidad de un cliente real entre al árbol** (P0-3). Hoy hay un rastro:
   `tests/Generador/AegisFactoryTest.php:10` (`'nombre' => 'Automatización Graneros'`).
6. **Tenant**: en una isla el tenant es fijo y lo fija la configuración de arranque, nunca la petición (P0-1b).
   `TenantScope`/`TenantFijo` de `nucleo-piezas-comunes` no están en `develop`: esta ola guarda `tenant_id` en la
   tabla y filtra por el valor de configuración, con una costura documentada para reemplazarlo por `comun` después.
7. Reglas que aplican (`.ai/rules/index.md`): `configuracion.md` (cada variable del `.env` con su `config/*.php`,
   vacíos con `?:`), `policies.md` (la barrera de negocio va en el modelo, no en la policy), `sitio-publico.md`
   (landing sin JS ni sesión ni hex en vistas, solo `--marca-*`), `tests.md` (`livewire()` desactiva middleware;
   probar el efecto). Migraciones portables: `tests/Feature/MigracionesPortablesTest.php` las corre en MariaDB y
   PostgreSQL.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un modelo de configuración con validación, una utilidad
  pura de color y un test de candado; no hay tres variantes ni acoplamiento probado que justifique un patrón. La
  extracción de `razonDeContraste` es un arreglo de duplicación (Extract Function), no un patrón.

## Reglas para el constructor

- **Re-plan por cambio de entorno (2-dic).** César apagó la carga del Xeon: «nada de carga en este xeon nunca
  más, todo por github, solo construcción de código». En este worktree **no hay Docker, ni suite, ni PHPStan,
  ni Pint locales**: el PHP del host es 8.4 (el proyecto exige 8.5) y no hay `vendor/`. Todo eso corre en el CI
  del PR en GitHub. El slug anterior (`muni-p0-perfil-institucion`) quedó con una verificación interrumpida
  por la pausa y no se reusa.
- **Estado de partida:** la Tarea 1 está en el commit `aaba685a`. De la Tarea 2 hay trabajo **sin commitear**
  en el worktree (`config/institucion.php`, migración, modelo, fábrica, `app/Exceptions/`, test,
  `.env.example`): revisarlo contra este plan, completarlo o corregirlo, y commitearlo. No descartarlo a ciegas.
- **Orden TDD**: escribir el test de aceptación tal cual antes del código. El rojo y el verde los da el CI del PR:
  en local no se ejecutan tests.
- En todos los comandos de este plan, `$S` significa `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`:
  antes de correr cualquiera, `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **Prohibido en local:** `docker` (cualquier forma), `tools/dev/test-aislado.sh`, `pest`, `phpstan`, `pint`,
  `composer install`/`update`, `npm`, `~/bin/carga-segura` y cualquier build. Solo editar código, `php -l`,
  `bash -n`, `git` y los dos escáneres estáticos de la verificación final. No agregar dependencias.
- Sintaxis compatible con `php -l` de PHP 8.4 en los archivos tocados (sin construcciones exclusivas de 8.5),
  porque esa es la única comprobación local.
- Repo con sesiones paralelas: commitear siempre con `git commit --only -- <rutas>`, un commit por tarea. Mensajes
  en español, sin `Co-Authored-By` ni atribución a una IA. **Nada de push** (el PR lo abre el arquitecto).
- Registrar cada verificación con `bash $S/verificar.sh muni-p0-perfil-institucion-gh <N|final> '<comando literal>'`.
  Prohibido editar `verificacion.txt` a mano.
- Antes de usar una API de Laravel 13 / Filament 5 / Livewire 4 que no hayas visto en este repo, búscala en el
  `vendor/` del checkout principal (`/home/cesar/Dev/personal/hefesto-scaffold/vendor`, solo lectura) o con context7.
- Datos de ejemplo: siempre el municipio ficticio «Municipalidad de Valle Claro». Prohibido cualquier nombre,
  dominio, emblema o texto de una municipalidad real.

## Tarea 1 — `App\Support\Contraste`: cuenta de contraste WCAG en código de producción
**HECHA** en el commit `aaba685a` (rama de este worktree), con rojo y verde registrados en el
slug anterior `muni-p0-perfil-institucion`. No se toca; el revisor la mira en el diff.


Archivos: `app/Support/Contraste.php` (nuevo), `tests/Unit/ContrasteTest.php` (nuevo),
`tests/Feature/Sitio/PaletaDelSitioSigueLaEntidadTest.php` (usar la clase y **borrar** la función global
`razonDeContraste`).

Contrato (final class, métodos estáticos, `declare(strict_types=1)`):

```php
final class Contraste
{
    /** Acepta '#RRGGBB' en mayúsculas o minúsculas; cualquier otra forma lanza InvalidArgumentException. */
    public static function luminancia(string $hex): float;

    /** Razón WCAG 2.x: (L1 + 0.05) / (L2 + 0.05), con L1 la mayor. Umbral del canal: 0.03928. */
    public static function razon(string $a, string $b): float;

    /** true si razon >= 4.5 (texto normal) o >= 3.0 cuando $grande es true. */
    public static function cumpleAA(string $texto, string $fondo, bool $grande = false): bool;

    /**
     * El color más parecido a $color que alcanza $minimo contra $fondo.
     * Si ya lo alcanza, lo devuelve normalizado ('#RRGGBB' en mayúsculas).
     * Si no, lo mezcla con `mezclar()` en pasos de 1 % hacia negro o hacia blanco: el que logre el mínimo con
     * menos pasos (empate: hacia negro). Si ninguno lo logra con 100 pasos, lanza InvalidArgumentException.
     */
    public static function corregirHacia(string $color, string $fondo, float $minimo): string;

    /**
     * Mezcla lineal por canal en sRGB: canal = round(a + (b - a) * porcentaje / 100). $porcentaje en 0..100
     * (fuera de rango: InvalidArgumentException). Devuelve '#RRGGBB' en mayúsculas.
     */
    public static function mezclar(string $color, string $hacia, int $porcentaje): string;
}
```

Test de aceptación (copiar tal cual):

```php
<?php

declare(strict_types=1);

use App\Support\Contraste;

it('calcula la razón WCAG de negro sobre blanco y es simétrica', function () {
    expect(Contraste::razon('#000000', '#FFFFFF'))->toEqualWithDelta(21.0, 0.001)
        ->and(Contraste::razon('#ffffff', '#000000'))->toEqualWithDelta(21.0, 0.001)
        ->and(Contraste::razon('#777777', '#777777'))->toEqualWithDelta(1.0, 0.001);
});

it('coincide con valores de referencia conocidos', function () {
    // #767676 sobre blanco es el gris más claro que cumple 4.5:1.
    expect(Contraste::razon('#767676', '#FFFFFF'))->toBeGreaterThanOrEqual(4.5)
        ->and(Contraste::razon('#777777', '#FFFFFF'))->toBeLessThan(4.5);
});

it('coincide con un oráculo independiente (valores del verificador de contraste de WebAIM)', function (string $a, string $b, float $esperado) {
    // Valores publicados por webaim.org/resources/contrastchecker, redondeados a dos decimales.
    expect(round(Contraste::razon($a, $b), 2))->toBe($esperado);
})->with([
    ['#767676', '#FFFFFF', 4.54],
    ['#0000FF', '#FFFFFF', 8.59],
    ['#FF0000', '#FFFFFF', 4.0],
    ['#1A4D8F', '#FFFFFF', 8.39],
]);

it('distingue texto normal de texto grande', function () {
    // ~3.95:1: no basta para texto normal, sí para grande.
    expect(Contraste::cumpleAA('#888888', '#FFFFFF'))->toBeFalse()
        ->and(Contraste::cumpleAA('#888888', '#FFFFFF', grande: true))->toBeTrue();
});

it('rechaza colores mal formados', function (string $malo) {
    Contraste::luminancia($malo);
})->with(['#FFF', 'FFFFFF', '#GGGGGG', '', 'red', '#1234567'])->throws(InvalidArgumentException::class);

it('corrige hacia el color más cercano que cumple, sin tocar el que ya cumple', function () {
    expect(Contraste::corregirHacia('#1a4d8f', '#FFFFFF', 4.5))->toBe('#1A4D8F');

    $corregido = Contraste::corregirHacia('#66AAFF', '#FFFFFF', 4.5);
    expect($corregido)->toMatch('/^#[0-9A-F]{6}$/')
        ->and(Contraste::razon($corregido, '#FFFFFF'))->toBeGreaterThanOrEqual(4.5)
        ->and(Contraste::razon($corregido, '#FFFFFF'))->toBeLessThan(5.0);

    $sobreOscuro = Contraste::corregirHacia('#1A4D8F', '#1C2333', 4.5);
    expect(Contraste::razon($sobreOscuro, '#1C2333'))->toBeGreaterThanOrEqual(4.5);
});

it('la corrección es la más cercana: un paso menos no cumple', function (string $color, string $fondo) {
    $corregido = Contraste::corregirHacia($color, $fondo, 4.5);

    $pasosNegro = null;
    $pasosBlanco = null;
    foreach (range(1, 100) as $p) {
        if ($pasosNegro === null && Contraste::razon(Contraste::mezclar($color, '#000000', $p), $fondo) >= 4.5) {
            $pasosNegro = $p;
        }
        if ($pasosBlanco === null && Contraste::razon(Contraste::mezclar($color, '#FFFFFF', $p), $fondo) >= 4.5) {
            $pasosBlanco = $p;
        }
    }
    $esperado = ($pasosBlanco !== null && ($pasosNegro === null || $pasosBlanco < $pasosNegro))
        ? Contraste::mezclar($color, '#FFFFFF', $pasosBlanco)
        : Contraste::mezclar($color, '#000000', (int) $pasosNegro);

    expect($corregido)->toBe($esperado);
})->with([
    ['#66AAFF', '#FFFFFF'],
    ['#1A4D8F', '#1C2333'],
    ['#808080', '#808080'],
]);

it('mezclar respeta los extremos y rechaza porcentajes fuera de rango', function () {
    expect(Contraste::mezclar('#1a4d8f', '#000000', 0))->toBe('#1A4D8F')
        ->and(Contraste::mezclar('#1A4D8F', '#000000', 100))->toBe('#000000')
        ->and(Contraste::mezclar('#000000', '#FFFFFF', 50))->toBe('#808080')
        ->and(Contraste::mezclar('#66AAFF', '#000000', 30))->toBe('#4777B3');

    expect(fn () => Contraste::mezclar('#000000', '#FFFFFF', 101))->toThrow(InvalidArgumentException::class)
        ->and(fn () => Contraste::mezclar('#000000', '#FFFFFF', -1))->toThrow(InvalidArgumentException::class);
});

it('corrige a valores esperados calculados fuera del código bajo prueba', function () {
    // Calculados por el arquitecto con una implementación independiente de la fórmula WCAG.
    expect(Contraste::corregirHacia('#66AAFF', '#FFFFFF', 4.5))->toBe('#4777B3')   // 30 % hacia negro
        ->and(Contraste::corregirHacia('#1A4D8F', '#1C2333', 4.5))->toBe('#6C8DB7'); // 36 % hacia blanco
});

it('un mínimo imposible lanza excepción', function () {
    Contraste::corregirHacia('#808080', '#FFFFFF', 21.5);
})->throws(InvalidArgumentException::class);
```

Además, en `PaletaDelSitioSigueLaEntidadTest.php`, cada llamada a `razonDeContraste($a, $b)` pasa a
`Contraste::razon($a, $b)` y la función global desaparece; el resto del archivo no cambia y debe seguir en verde.
`PaletaDeLaConsolaSigueLaEntidadTest.php` no se toca.

## Tarea 2 — Perfil de institución: configuración, migración y modelo

Archivos: `config/institucion.php` (nuevo), `.env.example` (agregar las variables), migración nueva
`database/migrations/2026_12_02_000001_create_perfiles_institucion_table.php`, `app/Models/PerfilInstitucion.php`,
`database/factories/PerfilInstitucionFactory.php`, `tests/Feature/PerfilInstitucionTest.php`.

`config/institucion.php` (leer con `?:` para que un vacío en `.env` caiga al defecto, según `configuracion.md`):

```php
return [
    // Identificador fijo de la isla. Lo fija el despliegue; nunca sale de la petición (spec P0-1b).
    // Sin valor queda null: fuera de producción el modelo usa 'local'; en producción falla cerrado.
    'tenant_id' => env('INSTITUCION_TENANT_ID') ?: null,
    // Superficie más clara del tema oscuro del kit (--hf-panel / --hf-surface-3 = #1c2333, peor caso):
    // la variante oscura del color primario se deriva contra ella para cumplir 4,5:1 en todo el tema.
    'fondo_oscuro' => env('INSTITUCION_FONDO_OSCURO') ?: '#1C2333',
];
```

Tabla `perfiles_institucion` (portable MariaDB y PostgreSQL: sin tipos ni SQL de un solo motor):
`id`; `tenant_id` string(64) **único**; `nombre_oficial` string(160); `nombre_corto` string(60);
`tipo_organizacion` string(20); `dominio_publico` string(190) nullable; `correo_contacto` string(190) nullable;
`telefono_contacto` string(40) nullable; `direccion` string(190) nullable; `pais_alojamiento` char(2);
`color_primario` string(7); `emblema_ruta` string(255) nullable; `aviso_privacidad_url` string(255) nullable;
`canal_derechos` string(255) nullable; `zona_horaria` string(64) default `America/Santiago`; timestamps.

`.env.example`: agregar `INSTITUCION_TENANT_ID=` y `INSTITUCION_FONDO_OSCURO=` con un comentario de una línea cada
una (la primera: «obligatoria en producción: identificador único de la isla»). Se comprueba con
`grep -n '^INSTITUCION_TENANT_ID=' .env.example` (el arquitecto lo revisa en el diff; no hay test para eso).

Modelo `PerfilInstitucion` (`$table = 'perfiles_institucion'`, `$fillable` explícito sin `tenant_id`):
- `public const PAISES = ['CL', 'US', 'BR', 'DE', 'FR', 'ES'];` — países de alojamiento admitidos en esta ola (la
  misma lista que ofrece el formulario; ampliarla es una decisión, no una validación de formato).
- `public static function tenantId(): string` — devuelve `config('institucion.tenant_id')` si es una cadena no
  vacía; si no, `'local'` fuera de producción y, en producción (`app()->isProduction()`), lanza
  `RuntimeException('INSTITUCION_TENANT_ID es obligatoria en producción')`. Falla cerrado: dos islas en producción
  nunca comparten el tenant por omisión.
- `tenantId()` lanza una excepción propia, `App\Exceptions\TenantNoConfigurado extends RuntimeException`.
- **Tenant fijo e inmutable:** global scope que filtra `tenant_id = self::tenantId()`; en `creating` asigna ese
  valor (lo que traiga el atributo se ignora); en `updating`, si `tenant_id` cambió (`isDirty('tenant_id')`) o la
  fila no es del tenant actual (`getOriginal('tenant_id') !== self::tenantId()`), lanza `LogicException` y no se
  escribe nada. Un comentario PHPDoc dice que se reemplaza por el `TenantScope` de
  `nucleo-piezas-comunes` cuando llegue a `develop`.
- `public static function actual(): ?self` — el perfil de la isla, cacheado con
  `Cache::rememberForever('perfil-institucion:'.self::tenantId(), …)`; `saved` y `deleted` olvidan esa clave. Sin
  propiedades estáticas con estado (Octane).
- **Validación en `saving`** (barrera de negocio en el modelo, según `policies.md`), lanza
  `Illuminate\Validation\ValidationException::withMessages([...])` con la clave **del atributo del modelo**
  (`color_primario`, no `data.color_primario`; la página traduce la clave, ver Tarea 3):
  - Obligatorios, no vacíos tras `trim`: `nombre_oficial` (máx. 160), `nombre_corto` (máx. 60),
    `tipo_organizacion`, `pais_alojamiento`, `color_primario`. Los opcionales respetan el largo de su columna
    (`telefono_contacto` 40, `direccion` 190, `canal_derechos` 255, `aviso_privacidad_url` 255). Se valida con
    `mb_strlen`.
  - `tipo_organizacion` ∈ `['gobierno', 'empresa', 'otra']`.
  - `pais_alojamiento` ∈ `self::PAISES` (mayúsculas exactas).
  - `color_primario`: `/^#[0-9A-Fa-f]{6}$/`, se guarda en mayúsculas, y **debe cumplir**
    `Contraste::cumpleAA('#FFFFFF', $color_primario)` (texto blanco sobre el color, tema claro). Si no cumple, el
    mensaje dice en texto la razón obtenida con un decimal y sugiere `Contraste::corregirHacia($color, '#FFFFFF', 4.5)`,
    por ejemplo: «El color #66AAFF tiene contraste 2,4:1 con texto blanco y se necesita 4,5:1. Sugerencia: #4777B3.»
  - `dominio_publico`: si viene, host sin esquema ni ruta (`/^(?=.{1,190}$)([a-z0-9-]+\.)+[a-z]{2,}$/`).
  - `correo_contacto`: si viene, `filter_var(FILTER_VALIDATE_EMAIL)`.
  - `aviso_privacidad_url`: si viene, URL `https://`.
- `public function colorPrimarioOscuro(): string` → `Contraste::corregirHacia($this->color_primario, config('institucion.fondo_oscuro'), 4.5)`.
- Factory: municipio ficticio «Municipalidad de Valle Claro», nombre corto «Valle Claro», `tipo_organizacion`
  `gobierno`, `pais_alojamiento` `CL`, `color_primario` `#1A4D8F`, dominio `valleclaro.example` y correo
  `contacto` arroba `valleclaro.example` (dominio reservado para ejemplos por el RFC 2606; ambos pasan la
  validación de arriba). Si una herramienta de crítica muestra el correo como `[EMAIL]`, es una redacción de esa
  herramienta: el valor real es la dirección indicada.

Test de aceptación (copiar tal cual):

```php
<?php

declare(strict_types=1);

use App\Models\PerfilInstitucion;
use App\Support\Contraste;
use Illuminate\Support\Facades\Cache;
use Illuminate\Validation\ValidationException;

uses(Illuminate\Foundation\Testing\RefreshDatabase::class);

it('fija el tenant desde la configuración aunque el atributo venga asignado a mano', function () {
    config(['institucion.tenant_id' => 'isla-a']);
    $perfil = PerfilInstitucion::factory()->make();
    $perfil->tenant_id = 'isla-intrusa';
    $perfil->save();

    expect($perfil->fresh()->tenant_id)->toBe('isla-a');
});

it('un perfil ya guardado no se puede mover a otra isla', function () {
    config(['institucion.tenant_id' => 'isla-a']);
    $perfil = PerfilInstitucion::factory()->create(['nombre_corto' => 'Valle Claro']);

    $perfil->tenant_id = 'isla-b';
    expect(fn () => $perfil->save())->toThrow(LogicException::class);

    expect(PerfilInstitucion::query()->count())->toBe(1);
    config(['institucion.tenant_id' => 'isla-b']);
    expect(PerfilInstitucion::query()->count())->toBe(0);
});

it('tenant_id no se asigna en masa', function () {
    expect((new PerfilInstitucion)->isFillable('tenant_id'))->toBeFalse();
});

it('una isla no ve el perfil de otra', function () {
    config(['institucion.tenant_id' => 'isla-a']);
    PerfilInstitucion::factory()->create(['nombre_corto' => 'Valle Claro']);

    config(['institucion.tenant_id' => 'isla-b']);
    Cache::flush();

    expect(PerfilInstitucion::actual())->toBeNull()
        ->and(PerfilInstitucion::query()->count())->toBe(0);
});

it('actual() devuelve el perfil y se refresca al guardar', function () {
    config(['institucion.tenant_id' => 'isla-a']);
    $perfil = PerfilInstitucion::factory()->create(['nombre_corto' => 'Valle Claro']);
    expect(PerfilInstitucion::actual()?->nombre_corto)->toBe('Valle Claro');

    $perfil->update(['nombre_corto' => 'V. Claro']);
    expect(PerfilInstitucion::actual()?->nombre_corto)->toBe('V. Claro');
});

it('rechaza un color primario sin contraste AA con texto blanco y sugiere uno en texto', function () {
    try {
        PerfilInstitucion::factory()->create(['color_primario' => '#66AAFF']);
        $this->fail('Debió rechazar el color.');
    } catch (ValidationException $e) {
        $mensaje = $e->errors()['color_primario'][0];
        $sugerido = Contraste::corregirHacia('#66AAFF', '#FFFFFF', 4.5);
        expect($mensaje)->toContain('#66AAFF')->toContain('4,5:1')->toContain($sugerido);
    }
});

it('guarda el color en mayúsculas y deriva una variante oscura que cumple', function () {
    config(['institucion.fondo_oscuro' => '#1C2333']);
    $perfil = PerfilInstitucion::factory()->create(['color_primario' => '#1a4d8f']);

    expect($perfil->color_primario)->toBe('#1A4D8F')
        ->and(Contraste::razon($perfil->colorPrimarioOscuro(), '#1C2333'))->toBeGreaterThanOrEqual(4.5);
});

it('valida obligatorios, largos, país, tipo, dominio, correo y aviso de privacidad', function (string $campo, string $valor) {
    PerfilInstitucion::factory()->create([$campo => $valor]);
})->with([
    ['pais_alojamiento', 'cl'],
    ['pais_alojamiento', 'CHL'],
    ['pais_alojamiento', 'ZZ'],
    ['pais_alojamiento', 'AR'],
    ['tipo_organizacion', 'municipio-x'],
    ['dominio_publico', 'https://valleclaro.example/'],
    ['correo_contacto', 'no-es-correo'],
    ['aviso_privacidad_url', 'http://valleclaro.example/privacidad'],
    ['nombre_oficial', '   '],
    ['nombre_corto', ''],
    ['nombre_corto', str_repeat('a', 61)],
    ['telefono_contacto', str_repeat('9', 41)],
])->throws(ValidationException::class);

it('la fábrica produce un perfil válido con correo y dominio de ejemplo', function () {
    $perfil = PerfilInstitucion::factory()->create();

    expect($perfil->correo_contacto)->toEndWith('@valleclaro.example')
        ->and($perfil->dominio_publico)->toBe('valleclaro.example');
});

it('en producción, sin tenant configurado, falla cerrado', function () {
    config(['institucion.tenant_id' => null]);
    app()->detectEnvironment(fn () => 'production');

    try {
        expect(fn () => PerfilInstitucion::tenantId())->toThrow(RuntimeException::class);
    } finally {
        app()->detectEnvironment(fn () => 'testing');
    }
});

it('fuera de producción, sin tenant configurado, usa local', function () {
    config(['institucion.tenant_id' => null]);

    expect(PerfilInstitucion::tenantId())->toBe('local');
});

it('el tenant es único: no hay dos perfiles en la misma isla', function () {
    config(['institucion.tenant_id' => 'isla-a']);
    PerfilInstitucion::factory()->create();
    PerfilInstitucion::factory()->create();
})->throws(Illuminate\Database\QueryException::class);
```

Verificación (local, sin Docker ni suite: solo sintaxis de lo tocado; los tests corren en el CI del PR):
1. `bash $S/verificar.sh muni-p0-perfil-institucion-gh 2 'for f in app/Models/PerfilInstitucion.php app/Exceptions/TenantNoConfigurado.php config/institucion.php database/factories/PerfilInstitucionFactory.php database/migrations/2026_12_02_000001_create_perfiles_institucion_table.php tests/Feature/PerfilInstitucionTest.php; do php -l "$f" || exit 1; done && git diff --check HEAD'`

Aceptación local: esa verificación en verde y el test de aceptación copiado tal cual. La prueba de que el
test pasa es el CI del PR (ver «Verificación final»).

## Tarea 3 — Página del panel «Perfil de la institución»

Archivos: `app/Filament/Pages/PerfilDeInstitucion.php`, `resources/views/filament/pages/perfil-de-institucion.blade.php`,
`tests/Feature/PerfilDeInstitucionTest.php`. Seguir `app/Filament/Pages/Respaldos.php` y `tests/Feature/RespaldosTest.php`.

Contrato:
- `use HasPageShield;` (obligatorio, `CLAUDE.md` del repo). Navegación: grupo de configuración si existe, ícono
  `heroicon-o-building-library`, título «Perfil de la institución».
- Formulario Filament con `statePath('data')`, propiedad `public ?array $data = []`, método
  `public function guardar(): void`. Carga con `PerfilInstitucion::actual()` (o vacío) en `mount()`.
- Campos: todos los editables del modelo **menos `emblema_ruta`** (la subida pública del emblema queda fuera de esta
  ola: sin limpieza de metadatos no se publica una imagen; ver Fuera de alcance). Obligatorios con `required()` y
  `maxLength()` según la columna. `pais_alojamiento` como select con `PerfilInstitucion::PAISES` y etiqueta en
  español (Chile, Estados Unidos, Brasil, Alemania, Francia, España). `color_primario` con `ColorPicker`.
- `guardar()` **empieza por** `abort_unless(static::canAccess(), 403);` — la autorización va en la acción, no solo
  en el GET: una llamada Livewire directa a `guardar()` sin permiso no escribe nada. Luego valida el formulario
  (`$this->form->getState()`), hace `actual()?->update(...)` o `create(...)` dentro
  del tenant y, si el modelo lanza `ValidationException`, la **vuelve a lanzar con cada clave prefijada por
  `data.`** (`ValidationException::withMessages(collect($e->errors())->mapWithKeys(fn ($m, $k) => ['data.'.$k => $m])->all())`),
  para que el error aparezca en el campo del formulario. No se guarda nada en ese caso.
- Al guardar con éxito: notificación «Perfil guardado».
- Debajo del color, texto que muestra la variante para tema oscuro (`colorPrimarioOscuro()`) en hex, con una
  muestra visual que **no** sea el único portador de la información (el hex va escrito).

Test de aceptación (copiar tal cual):

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\PerfilDeInstitucion;
use App\Models\PerfilInstitucion;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Illuminate\Support\Facades\Artisan;
use Spatie\Permission\Models\Role;
use Spatie\Permission\PermissionRegistrar;

use function Pest\Livewire\livewire;

uses(Illuminate\Foundation\Testing\RefreshDatabase::class);

beforeEach(function () {
    config(['institucion.tenant_id' => 'isla-a']);
});

it('el rol administrator (no super_admin) entra a la página y guarda', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    // Mismo orden que el entrypoint y NingunPermisoHuerfanoTest: permisos de Shield y después roles.
    Artisan::call('shield:generate', ['--all' => true, '--option' => 'permissions', '--panel' => 'admin', '--no-interaction' => true]);
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();

    $admin = User::factory()->create();
    $admin->assignRole('administrator');
    expect($admin->hasRole('super_admin'))->toBeFalse();
    $this->actingAs($admin);

    $this->get(PerfilDeInstitucion::getUrl())->assertOk();

    livewire(PerfilDeInstitucion::class)
        ->set('data.nombre_oficial', 'Municipalidad de Valle Claro')
        ->set('data.nombre_corto', 'Valle Claro')
        ->set('data.tipo_organizacion', 'gobierno')
        ->set('data.pais_alojamiento', 'CL')
        ->set('data.color_primario', '#1A4D8F')
        ->call('guardar')
        ->assertHasNoErrors();

    expect(PerfilInstitucion::actual()?->nombre_corto)->toBe('Valle Claro');
});

it('sin permiso no se ve ni en el menú ni por URL', function () {
    $sinPermiso = User::factory()->create();
    $this->actingAs($sinPermiso);

    $this->get(PerfilDeInstitucion::getUrl())->assertForbidden();
    expect(PerfilDeInstitucion::shouldRegisterNavigation())->toBeFalse();
});

it('guardar() sin permiso responde 403 y no escribe, aunque el componente ya esté montado', function () {
    $admin = User::factory()->create();
    $admin->assignRole(Role::findOrCreate('super_admin', 'web'));
    $this->actingAs($admin);

    $pagina = livewire(PerfilDeInstitucion::class)
        ->set('data.nombre_oficial', 'Municipalidad de Valle Claro')
        ->set('data.nombre_corto', 'Valle Claro')
        ->set('data.tipo_organizacion', 'gobierno')
        ->set('data.pais_alojamiento', 'CL')
        ->set('data.color_primario', '#1A4D8F');

    // Pierde el permiso entre el montaje y la acción (p. ej., otra persona le quitó el rol).
    $admin->removeRole('super_admin');
    app(PermissionRegistrar::class)->forgetCachedPermissions();
    $admin->refresh();

    $pagina->call('guardar')->assertForbidden();

    expect(PerfilInstitucion::query()->count())->toBe(0);
});

it('el administrador guarda el perfil de su isla', function () {
    $admin = User::factory()->create();
    $admin->assignRole(Role::findOrCreate('super_admin', 'web'));
    $this->actingAs($admin);

    livewire(PerfilDeInstitucion::class)
        ->set('data.nombre_oficial', 'Municipalidad de Valle Claro')
        ->set('data.nombre_corto', 'Valle Claro')
        ->set('data.tipo_organizacion', 'gobierno')
        ->set('data.pais_alojamiento', 'CL')
        ->set('data.color_primario', '#1A4D8F')
        ->call('guardar')
        ->assertHasNoErrors();

    expect(PerfilInstitucion::actual()?->nombre_corto)->toBe('Valle Claro')
        ->and(PerfilInstitucion::actual()?->tenant_id)->toBe('isla-a');
});

it('un color sin contraste deja el error en el campo y no guarda', function () {
    $admin = User::factory()->create();
    $admin->assignRole(Role::findOrCreate('super_admin', 'web'));
    $this->actingAs($admin);

    livewire(PerfilDeInstitucion::class)
        ->set('data.nombre_oficial', 'Municipalidad de Valle Claro')
        ->set('data.nombre_corto', 'Valle Claro')
        ->set('data.tipo_organizacion', 'gobierno')
        ->set('data.pais_alojamiento', 'CL')
        ->set('data.color_primario', '#66AAFF')
        ->call('guardar')
        ->assertHasErrors(['data.color_primario']);

    expect(PerfilInstitucion::query()->count())->toBe(0);
});
```

Si `shouldRegisterNavigation()` necesita un panel actual, fijarlo en el test con
`Filament::setCurrentPanel(Filament::getPanel('admin'))` como en `PermisosPorWidgetTest.php:15`; no cambiar la
intención del test. `NingunPermisoHuerfanoTest` debe seguir en verde (el permiso nuevo tiene dueño por `RolesSeeder`).

Verificación (local, sin Docker ni suite: solo sintaxis de lo tocado; los tests corren en el CI del PR):
1. `bash $S/verificar.sh muni-p0-perfil-institucion-gh 3 'for f in app/Filament/Pages/PerfilDeInstitucion.php tests/Feature/PerfilDeInstitucionTest.php; do php -l "$f" || exit 1; done && git diff --check HEAD'`

Aceptación local: esa verificación en verde y el test de aceptación copiado tal cual. La prueba de que el
test pasa es el CI del PR (ver «Verificación final»).

## Tarea 4 — La identidad visible sale del perfil; pie con atribución discreta y ley correcta

Archivos: `app/Support/Sitio/IdentidadVisible.php` (nuevo), `resources/views/components/sitio/pie.blade.php`,
`resources/views/components/sitio/cabecera.blade.php` (línea 15), `resources/views/components/sitio/seo.blade.php`
(líneas 21-32, el JSON-LD), `app/Providers/Filament/AdminPanelProvider.php`, `app/Http/Controllers/Sitio/PortadaController.php`
(solo el comentario de la línea 10), `tests/Feature/Sitio/PieDelSitioTest.php` (nuevo).

Toda la identidad pública de la landing sale de `IdentidadVisible`: pie, cabecera y JSON-LD. Ningún componente de
`resources/views/components/sitio/` vuelve a leer `config('sitio.entidad…')` directamente (se comprueba con
`grep -rn "sitio.entidad" resources/views/` sin resultados).

Contrato de `IdentidadVisible` (final, sin estado estático):

```php
/** @return array{tipo: string, nombre: string, direccion: ?string, telefono: ?string, correo: ?string} */
public static function datos(): array;
```

Devuelve los datos de `PerfilInstitucion::actual()` cuando existe (`tipo_organizacion`, `nombre_oficial`,
`direccion`, `telefono_contacto`, `correo_contacto`) y, si no, los de `config('sitio.entidad')` con el mismo
respaldo de nombre que hoy (`config('sitio.nombre')`). La `url` del JSON-LD sigue saliendo de la configuración
(`sitio.entidad.url` o `app.url`), nunca del perfil ni de la petición, y `addressCountry` no cambia.

**Dependencia de base de datos (decisión):** hoy la portada no consulta la BD
(`app/Http/Controllers/Sitio/PortadaController.php:10`). Leer el perfil la agrega, solo en un fallo de caché
(`rememberForever`). Es intencional, pero **la lectura pública no falla cerrado ante fallos esperados**: `datos()`
envuelve `PerfilInstitucion::actual()` en
`try { … } catch (\Illuminate\Database\QueryException|\PDOException|\RedisException|\Predis\Connection\ConnectionException|\App\Exceptions\TenantNoConfigurado $e)`,
registra `report($e)` y devuelve los datos de configuración (BD caída, caché Redis caída, tenant ausente en
producción). Cualquier otro error (un `TypeError`, un defecto de programación) **se propaga**. La escritura
(modelo y página del panel) sigue fallando cerrado.

**Alcance de «identidad»:** es la de la institución (nombre oficial, tipo, contacto, dirección). El **nombre del
sitio** (`config('sitio.nombre')`: `<title>`, `og:site_name`) es el nombre del producto o portal y sigue en la
configuración a propósito; el test de abajo comprueba esa distinción. El comentario de `PortadaController.php:10` se actualiza para decirlo. Tolerancia de
contenido obsoleto: un cambio del perfil olvida su caché al guardar, pero la portada sigue cacheada hasta 300 s
(`tests/Feature/Sitio/CacheDeLaPortadaTest.php:13-21`); eso se acepta y se escribe en el PHPDoc de `datos()`.

Pie (`pie.blade.php`):
- Usa `IdentidadVisible::datos()` en vez de `config('sitio.entidad')`. Mantener `min-h-11`, las clases de token
  existentes y la ausencia de rótulos huérfanos. **Sin hex** en la vista (`sitio-publico.md`).
- Reemplazar la frase de la línea 25 por: «Los datos personales que se entregan en este sistema se tratan según la
  Ley 19.628, solo para el trámite que los pide. El sistema está preparado para la Ley 21.719, que entra en
  vigencia el 15 de octubre de 2027.» Si algún test existente fija el texto anterior, actualizarlo a este.
- Agregar al final del pie, en su propia línea, el texto **«Hecho con Hefesto»**: tamaño `text-xs`, clase de color
  atenuada existente (`text-atenuado`), sin logo, sin color propio de Hefesto, sin enlace, con contraste AA (el
  token atenuado ya lo cumple según `PaletaDelSitioSigueLaEntidadTest`). No es configurable desde el perfil.

Panel (`AdminPanelProvider.php:72`): la firma instalada es
`brandName(string | Htmlable | Closure | null $name)` (`vendor/filament/filament/src/Panel/Concerns/HasBrandName.php:12`,
comprobado por el arquitecto). Usar `->brandName(fn (): string => PerfilInstitucion::actual()?->nombre_corto ?? 'Administración')`:
el `Closure` se evalúa en cada petición, así que no queda congelado en un worker de Octane. Lo prueba el test
«el nombre del panel sigue al perfil» de abajo, contra la versión instalada.

Test de aceptación (copiar tal cual):

```php
<?php

declare(strict_types=1);

use App\Models\PerfilInstitucion;

uses(Illuminate\Foundation\Testing\RefreshDatabase::class);

beforeEach(function () {
    config(['institucion.tenant_id' => 'isla-a']);
});

it('pie, cabecera y JSON-LD muestran la institución del perfil y no la de la configuración', function () {
    config(['sitio.entidad.nombre' => 'Nombre De Configuracion']);
    $perfil = PerfilInstitucion::factory()->create(['nombre_oficial' => 'Municipalidad de Valle Claro']);

    $html = $this->get('/')->assertOk()->getContent();

    expect($html)->not->toContain('Nombre De Configuracion')
        ->and(substr_count($html, 'Municipalidad de Valle Claro'))->toBeGreaterThanOrEqual(2)
        ->and($html)->toContain($perfil->correo_contacto);

    preg_match('#<script type="application/ld\+json"[^>]*>(.*?)</script>#s', $html, $m);
    $jsonLd = json_decode($m[1] ?? '', true);
    expect($jsonLd['name'] ?? null)->toBe('Municipalidad de Valle Claro')
        ->and($jsonLd['@type'] ?? null)->toBe('GovernmentOrganization')
        ->and($jsonLd['email'] ?? null)->toBe($perfil->correo_contacto);
});

it('el nombre del panel sigue al perfil entre peticiones', function () {
    $panel = Filament\Facades\Filament::getPanel('admin');
    expect($panel->getBrandName())->toBe('Administración');

    $perfil = PerfilInstitucion::factory()->create(['nombre_corto' => 'Valle Claro']);
    expect($panel->getBrandName())->toBe('Valle Claro');

    $perfil->update(['nombre_corto' => 'V. Claro']);
    expect($panel->getBrandName())->toBe('V. Claro');
});

it('GET / no se cae si la base no responde: usa la configuración', function () {
    config(['sitio.entidad.nombre' => 'Organización de Ejemplo']);
    Illuminate\Support\Facades\Cache::flush();
    config([
        'database.connections.base-caida' => [
            'driver' => 'mysql', 'host' => '127.0.0.1', 'port' => 1, 'database' => 'nada',
            'username' => 'nadie', 'password' => '', 'options' => [PDO::ATTR_TIMEOUT => 1],
        ],
        'database.default' => 'base-caida',
    ]);

    $this->get('/')->assertOk()->assertSee('Organización de Ejemplo');
});

it('la lectura pública no falla cerrado en producción sin tenant', function () {
    config(['sitio.entidad.nombre' => 'Organización de Ejemplo', 'institucion.tenant_id' => null]);
    app()->detectEnvironment(fn () => 'production');

    try {
        expect(App\Support\Sitio\IdentidadVisible::datos()['nombre'])->toBe('Organización de Ejemplo');
    } finally {
        app()->detectEnvironment(fn () => 'testing');
    }
});

it('si la caché Redis falla, la identidad cae a la configuración', function () {
    config(['sitio.entidad.nombre' => 'Organización de Ejemplo']);
    Illuminate\Support\Facades\Cache::shouldReceive('rememberForever')->andThrow(new RedisException('caché caída'));

    expect(App\Support\Sitio\IdentidadVisible::datos()['nombre'])->toBe('Organización de Ejemplo');
});

it('un error que no es de BD, caché ni tenant se propaga', function () {
    Illuminate\Support\Facades\Cache::shouldReceive('rememberForever')->andThrow(new TypeError('defecto'));

    expect(fn () => App\Support\Sitio\IdentidadVisible::datos())->toThrow(TypeError::class);
});

it('el nombre del sitio sigue en la configuración: es el portal, no la institución', function () {
    config(['sitio.nombre' => 'Portal de Trámites']);
    PerfilInstitucion::factory()->create(['nombre_oficial' => 'Municipalidad de Valle Claro']);

    $this->get('/')->assertOk()->assertSee('<meta property="og:site_name" content="Portal de Trámites">', false);
});

it('si la base no responde, la identidad cae a la configuración sin romper', function () {
    config(['sitio.entidad.nombre' => 'Organización de Ejemplo']);
    Illuminate\Support\Facades\Cache::flush();
    config([
        'database.connections.base-caida' => [
            'driver' => 'mysql', 'host' => '127.0.0.1', 'port' => 1, 'database' => 'nada',
            'username' => 'nadie', 'password' => '', 'options' => [PDO::ATTR_TIMEOUT => 1],
        ],
        'database.default' => 'base-caida',
    ]);

    expect(App\Support\Sitio\IdentidadVisible::datos()['nombre'])->toBe('Organización de Ejemplo');
});

it('sin perfil, el pie sigue usando la configuración', function () {
    config(['sitio.entidad.nombre' => 'Organización de Ejemplo']);

    $this->get('/')->assertOk()->assertSee('Organización de Ejemplo');
});

it('el pie lleva la atribución discreta y cita la ley vigente sin afirmar que la 21.719 ya rige', function () {
    $html = $this->get('/')->assertOk()->getContent();

    // Redacción aprobada, completa y en una sola línea de la vista (sin saltos dentro de la frase).
    expect($html)->toContain('Hecho con Hefesto')
        ->toContain('Los datos personales que se entregan en este sistema se tratan según la Ley 19.628, solo para el trámite que los pide. El sistema está preparado para la Ley 21.719, que entra en vigencia el 15 de octubre de 2027.')
        ->not->toContain('se tratan según la Ley 21.719');
});
```

Verificación (local, sin Docker ni suite: solo sintaxis de lo tocado; los tests corren en el CI del PR):
1. `bash $S/verificar.sh muni-p0-perfil-institucion-gh 4 'for f in app/Support/Sitio/IdentidadVisible.php app/Providers/Filament/AdminPanelProvider.php app/Http/Controllers/Sitio/PortadaController.php tests/Feature/Sitio/PieDelSitioTest.php; do php -l "$f" || exit 1; done && git diff --check HEAD'`

Aceptación local: esa verificación en verde y el test de aceptación copiado tal cual. La prueba de que el
test pasa es el CI del PR (ver «Verificación final»).

## Tarea 5 — Candado: la identidad de un cliente real no entra al árbol (P0-3)

Archivos: `tests/Feature/IdentidadDeClientesFueraDelArbolTest.php` (nuevo), `tests/Generador/AegisFactoryTest.php`
(cambiar `'Automatización Graneros'` por `'Automatización Valle Claro'` y lo que dependa de ese texto en el mismo
archivo), `tools/dev/test-aislado.sh` y `.github/workflows/ci.yml` (solo lo descrito abajo para la sal).

Diseño del candado (el archivo **no** puede contener nombres reales: por eso compara huellas):
- **Conjunto que cubre: todo el árbol del repo menos una lista de exclusión cerrada.** Con
  `Symfony\Component\Finder\Finder` (patrón de `GridsDeLasVistasTienenColumnaMovilTest.php:15`) desde la raíz del
  proyecto (`base_path()`), con `ignoreDotFiles(false)` e `ignoreVCS(true)`. `git ls-files` no sirve: dentro del
  contenedor de `test-aislado.sh` el `.git` de un worktree apunta fuera de `/app`. Excluir **solo** estos
  directorios, en cualquier profundidad: `vendor`, `node_modules`, `storage`, `.git`, `.superpowers`, `.architect-state`,
  `bootstrap/cache`, `public/build`, `public/vendor`, `target` (Rust) y `dist`. Incluye así `core-rs/`,
  `agent-harness/`, `packages/`, `.ai/`, `.github/` y los archivos de la raíz. Solo archivos de texto por
  extensión: `php`, `blade.php`, `js`, `ts`, `tsx`, `json`, `md`, `css`, `yml`, `yaml`, `txt`, `neon`, `xml`,
  `html`, `rs`, `toml`, `go`, `py`, `sh`, `bats`. El propio archivo del test se excluye. Si el barrido supera
  60 s en el CI, el arquitecto decide; no recortar la lista por cuenta propia.
- **Regla 1 — huellas HMAC con sal fuera del repo** (un SHA-256 simple de un nombre de comuna se revierte con un
  diccionario de ~350 palabras: el candado publicaría lo que quiere bloquear). Normaliza cada archivo (minúsculas,
  sin tildes con `Str::ascii`), lo parte en palabras por `/[^a-z0-9]+/` y calcula
  `hash_hmac('sha256', $palabra, $sal)` de cada una. Falla si alguna está en la lista de huellas prohibidas.
  - La sal se lee de la variable de entorno `IDENTIDAD_CANDADO_SAL` (y, si no está, del archivo que indique
    `IDENTIDAD_CANDADO_SAL_ARCHIVO`). **Nunca** se escribe en el repo, en logs ni en mensajes de fallo.
  - Sin sal: fuera de CI el barrido se **omite** con un mensaje que lo dice; en CI (`CI` definida) **falla**, con
    el mismo criterio que `seOmitePorHerramientaAusente()` de `tests/Pest.php:50`.
  - **Local (`tools/dev/test-aislado.sh`, este plan lo modifica):** hoy el script no propaga ninguna de las dos
    variables al contenedor (`tools/dev/test-aislado.sh:213-221`), y una ruta del host no sirve adentro. Cambio:
    antes del `docker run` de Pest, si `IDENTIDAD_CANDADO_SAL` está vacía y `IDENTIDAD_CANDADO_SAL_ARCHIVO` apunta a
    un archivo legible, el script hace `IDENTIDAD_CANDADO_SAL="$(cat -- "$IDENTIDAD_CANDADO_SAL_ARCHIVO")"; export IDENTIDAD_CANDADO_SAL`
    y, solo si quedó no vacía, agrega `-e IDENTIDAD_CANDADO_SAL` **por nombre** (sin `=valor`: nunca en `argv` ni
    en `ps`), igual que hoy pasa `-e DB_USERNAME -e DB_PASSWORD`. También propaga `-e CI` por nombre si `CI` está
    definida. Nunca imprime la sal. Un test bats no se exige; el arquitecto revisa el diff.
  - En local no se corren tests (re-plan del 2-dic); el cambio a `test-aislado.sh` sirve para quien lo use después.
  - **CI (`.github/workflows/ci.yml`, paso «Pest», líneas 181-189, este plan lo modifica):** con el mismo criterio
    que el token de Composer (`ci.yml:115-120`: las PR ejecutan código de la rama y no reciben secretos), la sal
    **nunca llega a una PR**, ni de fork ni del propio repo. Agregar al `env:` del paso
    `IDENTIDAD_CANDADO_PASO_DEDICADO: '1'`: en el paso general el barrido se omite con mensaje, porque corre en
    un paso propio. Agregar después del paso «Pest» estos tres pasos:
    1. **«Candado de identidad (barrido)»**, `if: github.event_name != 'pull_request'`, con
       `env: IDENTIDAD_CANDADO_SAL: ${{ secrets.IDENTIDAD_CANDADO_SAL }}` y
       `run: php -d memory_limit=1G ./vendor/bin/pest tests/Feature/IdentidadDeClientesFueraDelArbolTest.php`.
       Aquí, sin sal, falla. Corre en los push, después de integrar a `develop`/`main`, donde el código ya pasó por
       revisión.
    2. **«Aviso: barrido omitido en PR»**, `if: github.event_name == 'pull_request'`:
       `run: echo "::warning title=Candado de identidad::Barrido omitido en PR (la sal no llega a código de PR). Corre con sal en el push tras integrar."`.
       Es un aviso visible en el resumen del run y no cuenta como control satisfecho.
    3. **«Avisar a Telegram si el barrido falla»**, `if: failure() && steps.<id del paso 1>.outcome == 'failure'`
       (darle `id: candado` al paso 1). Usa
       `env: TELEGRAM_AVISOS_TOKEN: ${{ secrets.TELEGRAM_AVISOS_TOKEN }}` y `TELEGRAM_AVISOS_CHAT: ${{ secrets.TELEGRAM_AVISOS_CHAT }}`.
       Si alguno está vacío: `::warning::` diciendo que falta el secreto, y sale 0. Si no:
       `curl -fsS --max-time 15 -X POST "https://api.telegram.org/bot${TELEGRAM_AVISOS_TOKEN}/sendMessage" --form-string "chat_id=${TELEGRAM_AVISOS_CHAT}" --form-string "text=hefesto-scaffold: falló el candado de identidad en ${GITHUB_REF_NAME} (${GITHUB_SERVER_URL}/${GITHUB_REPOSITORY}/actions/runs/${GITHUB_RUN_ID})" > /dev/null`.
       El texto lleva **solo repo, rama y enlace al run**: nunca el archivo ni el nombre detectado (el mensaje del
       test ya los redacta). El host está fijo en el workflow. Registrar esos dos secretos queda fuera de este
       plan.
    Los tests unitarios de las funciones auxiliares (sal de prueba) corren siempre, también en PR. El control previo
    a la integración lo da la verificación local de este plan, con sal.
    Para que el test sepa dónde está, en PR (`GITHUB_EVENT_NAME=pull_request`) o con
    `IDENTIDAD_CANDADO_PASO_DEDICADO=1`, el barrido se omite con un mensaje que dice el motivo. Fuera de esos dos
    casos, en CI sin sal falla.
  - Lista inicial (una sola huella; se agregan más calculándolas con la misma sal, sin escribir el nombre):
    `930e9b308e1e37aa2e677127fb073ab6a9ad738f6104ca3d565f22a8801d94a7`
- **Regla 2 — patrón genérico:** `/\b(?:ilustre\s+)?municipalidad\s+de\s+((?-i:\p{Lu}[\p{L}]+)(?:\s+(?-i:\p{Lu}[\p{L}]+))*)/iu`:
  «municipalidad de» sin importar mayúsculas (cubre `MUNICIPALIDAD DE …` y `municipalidad de …`), seguido de un
  nombre cuyas palabras empiezan en mayúscula (título o todo mayúsculas). Pasa si el nombre capturado, normalizado
  con `Str::ascii` + `mb_strtolower`, es `valle claro` o `ejemplo`. **Límite declarado:** un nombre escrito todo en
  minúsculas no lo toma la regla 2 (se confundiría con prosa como «la municipalidad de origen»); para nombres
  conocidos lo cubre la regla 1. Ninguna de las dos protege contra un nombre nuevo que no esté en la lista de
  huellas ni siga el patrón: el PHPDoc lo dice.
- El mensaje de fallo dice archivo y número de línea, y **nunca el texto detectado** (quedaría en los logs del CI):
  «huella n.º k» en la regla 1 y, en la regla 2, los primeros 12 caracteres hexadecimales de
  `hash('sha256', <nombre capturado normalizado>)`. Las funciones auxiliares `palabrasProhibidasEn` y
  `municipiosRealesEn` sí devuelven el texto (lo necesitan sus tests unitarios); solo `barrerArbol()` y el
  mensaje del barrido lo redactan.
- Como en local no hay tests, antes de commitear la Tarea 5 buscar a mano los candidatos de la regla 2 con
  `grep -rniE 'municipalidad de [A-ZÁÉÍÓÚÑ]' --exclude-dir=vendor --exclude-dir=node_modules --exclude-dir=storage --exclude-dir=.git --exclude-dir=.superpowers .`
  (y `grep -rni graneros` con las mismas exclusiones).
- Si la regla 2 encuentra usos legítimos en `docs/` (por ejemplo, specs que nombran municipios reales), **no**
  ampliar la lista de permitidos: reemplazar el nombre por «Municipalidad de Valle Claro» si es un ejemplo, o
  escribir `bloqueo.md` si es un documento que no te corresponde cambiar.

Test de aceptación mínimo que el archivo debe incluir además del barrido (copiar tal cual, adaptando solo el
nombre de las funciones auxiliares que escribas):

```php
it('las huellas HMAC detectan la palabra prohibida aunque cambie mayúsculas o tildes', function () {
    $sal = 'sal-solo-para-este-test';
    $huellas = [hash_hmac('sha256', 'palabravetada', $sal)];

    expect(palabrasProhibidasEn('Texto con PalabraVetada y otra cosa', $huellas, $sal))->toHaveCount(1)
        ->and(palabrasProhibidasEn('Texto con Pálabravetada', $huellas, $sal))->toHaveCount(1)
        ->and(palabrasProhibidasEn('Municipalidad de Valle Claro', $huellas, $sal))->toBe([])
        ->and(palabrasProhibidasEn('Texto con PalabraVetada', $huellas, 'otra-sal'))->toBe([]);
});

it('el patrón genérico deja pasar solo los municipios ficticios', function () {
    expect(municipiosRealesEn('la Municipalidad de Valle Claro informa'))->toBe([])
        ->and(municipiosRealesEn('Ilustre Municipalidad de Ejemplo'))->toBe([])
        ->and(municipiosRealesEn('Municipalidad de Otro Lugar'))->toBe(['Otro Lugar'])
        ->and(municipiosRealesEn('MUNICIPALIDAD DE OTRO LUGAR'))->toBe(['OTRO LUGAR'])
        ->and(municipiosRealesEn('municipalidad de Otro Lugar'))->toBe(['Otro Lugar'])
        ->and(municipiosRealesEn('MUNICIPALIDAD DE VALLE CLARO'))->toBe([])
        ->and(municipiosRealesEn('la municipalidad de origen del trámite'))->toBe([]);
});

it('ningún archivo de texto del árbol (fuera de la lista de exclusión) lleva la identidad de un cliente real', function () {
    expect(barrerArbol())->toBe([]);
});
```

`palabrasProhibidasEn(string $texto, array $huellas, string $sal): array`, `municipiosRealesEn(string $texto): array` y
`barrerArbol(): array` son funciones del propio archivo de test, con nombres únicos en la suite (comprobar con
`grep -rn 'function palabrasProhibidasEn\|function municipiosRealesEn\|function barrerArbol' tests/` que no existan).

Verificación (local, sin Docker ni suite: solo sintaxis de lo tocado; los tests corren en el CI del PR):
1. `bash $S/verificar.sh muni-p0-perfil-institucion-gh 5 'for f in tests/Feature/IdentidadDeClientesFueraDelArbolTest.php tests/Generador/AegisFactoryTest.php; do php -l "$f" || exit 1; done && git diff --check HEAD && bash -n tools/dev/test-aislado.sh && python3 -c "import yaml,sys; yaml.safe_load(open('.github/workflows/ci.yml'))"'`

Aceptación local: esa verificación en verde y el test de aceptación copiado tal cual. La prueba de que el
test pasa es el CI del PR (ver «Verificación final»).

## Verificación final

En local, cada una con `bash $S/verificar.sh muni-p0-perfil-institucion-gh final '<cmd>'`, salida 0:
1. `red-team-fuzzer .` — salida 1 es hallazgo alto y se corrige.
2. `universal-pattern-detector --with-semgrep .` — mismo criterio.

Después, **el arquitecto** (no el constructor) empuja la rama, abre el PR a `develop` en
`buguenocesar92/hefesto-scaffold` y registra la evidencia que manda:
3. `gh pr checks <N> --watch --fail-fast -R buguenocesar92/hefesto-scaffold`, con todo en pass o skipping y
   `headRefOid` igual al HEAD local. El job Pest de ese CI corre la suite completa: los tests de aceptación de
   este plan, PHPStan nivel 8, Pint y `MigracionesPortablesTest` en MariaDB y PostgreSQL (el arquitecto comprueba
   en el log que esta última no se omitió). Si falla, el constructor corrige en otra ronda y se vuelve a empujar.
El candado con sal **no** corre en el PR (la sal no llega a código de PR): corre en el push posterior a la
integración, con aviso a Telegram si falla. El secreto `IDENTIDAD_CANDADO_SAL` ya está registrado (confirmado el
1-dic por la sesión de herramientas, sin exponer el valor).

## Fuera de alcance

- `TenantScope`/`TenantFijo`/RLS de `nucleo-piezas-comunes`, pruebas de IDOR por recurso de cada producto (P0-2),
  dominio por municipio (P0-5), medición de la isla (P0-6), alta y despliegue en lote (P0-7, P0-8), sonda entre
  islas (P0-9), exportación y supresión con acta (P0-10), acceso de soporte (P0-11).
- Pie del panel Filament: lo dibuja el plugin `HefestoPanel` del paquete `hefesto/laravel-ui`, fuera de este repo.
  La atribución en el panel va en ese paquete, en otro plan.
- Paleta completa del cliente (más allá del color primario) y aplicación de tokens `--marca-*` desde el perfil.
- **Subida del emblema** (`emblema_ruta` queda en la tabla, sin campo en el formulario): publicar una imagen sin
  quitarle metadatos expone datos personales, y no hay librería de imagen instalada ni se agregan dependencias.
  Vuelve como tarea de la ola siguiente, con una librería de imagen auditada antes de integrarla y una derivada
  saneada (decisión del coordinador de Hefesto, 1-dic).
- Cambiar el motor de base por omisión a PostgreSQL.
- Push, PR y merge. El pie de la landing y la página del panel son cambios visibles: **paran con César antes de
  `main`**, con capturas en escritorio y móvil, claro y oscuro (las toma el arquitecto después de la revisión).
- Registrar el secreto `IDENTIDAD_CANDADO_SAL` en el CI: ya hecho fuera de este plan (ver Verificación final).
  Sin él, el candado falla en CI a propósito.
- Registrar los secretos `TELEGRAM_AVISOS_TOKEN` y `TELEGRAM_AVISOS_CHAT` en el CI de hefesto-scaffold: lo hace la
  sesión de herramientas. Mientras falten, el paso de aviso deja un `::warning::` y no rompe el run.
- **Objeciones de la crítica que no se acogen** (Copilot, tres rondas: `critica-plan-ronda1.md`,
  `critica-plan-ronda2.md` y `critica-plan.md`; se acogieron 29 de 31):
- **Ronda 3, n.º 7 (binarios «no verificados»):** el arquitecto comprobó `verificar.sh`, `carga-segura`,
  `red-team-fuzzer` y `universal-pattern-detector` en el Xeon el 1-dic. Copilot corre en un directorio aislado sin
  acceso a ellos y no puede verlos. `$S` ahora se exporta explícitamente.
- **Ronda 3, n.º 8 (base normativa):** la redacción legal la aprobaron César y el coordinador de Hefesto el 1-dic
  («entra en vigencia el 15 de octubre de 2027», por la Ley 21.855 que posterga la Ley 21.719; BCN), y el test
  exige esa redacción completa. La spec no está en esta rama a propósito: este plan copia lo necesario.
- Además, la sal tiene poco valor si se filtra: permite revertir con un diccionario las huellas de la lista. Por
  eso se trata como un secreto, pero el control decisivo es que no llegue a código de PR.

PLAN_LISTO
