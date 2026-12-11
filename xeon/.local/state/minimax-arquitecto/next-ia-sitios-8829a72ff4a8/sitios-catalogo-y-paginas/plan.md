# Plan sitios-catalogo-y-paginas: catálogo único, inicio, 11 servicios, Estudio, Precios y SEO

## Datos de cliente: no

## Contexto fijo (vale para todo el plan)

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` en todos los comandos.
- Estado sellado del plan: `$ST=/home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/<slug>`;
  la base real es `$(cat $ST/base.txt)`. Toda comprobación «no se tocó astro-front» usa esa base, nunca `HEAD~N`.
- Repo `next-ia`, worktree `~/ai-worktrees/next-ia-sitios`, rama `feature/next-ia-sitios`. Todas las rutas de
  este plan son relativas a la raíz del worktree. Los comandos de verificación corren desde esa raíz.
- Spec: `docs/superpowers/specs/2026-12-10-next-ia-sitios-design.md`. Catálogo fuente:
  `docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json`. Diseño aprobable (referencia visual, no
  código): https://claude.ai/artifact/EtCyHV33UNkXdedxQHTtUE
- Base acordada con César: `68fa4b71492a2600443559a1321a1284f63df146` más los commits de documentación de la
  spec. El estado sellado guarda la base real en `base.txt`.
- **El repo no tiene remoto ni CI de GitHub.** Toda la verificación es local con `verificar.sh`. No hay
  `ci-github.sh` para este plan. Prohibido `git push`, PR y merge.
- **Prohibido editar cualquier archivo bajo `astro-front/`.** La verificación final lo comprueba con
  `B=$(cat $ST/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"`.
- Marca: «Powered by Hefesto» (en el logo de Next-IA) y «Una plataforma de Hefesto» en el pie son las únicas
  menciones de Hefesto; no se agregan otras en el texto visible.
- Los tests TypeScript compilan con `noUncheckedIndexedAccess` (heredado de `astro-front/tsconfig.json`): usar
  guardas o `!` en accesos indexados.
- Commits: uno por tarea, `git commit --only -- <rutas>`, Conventional Commits en español, sin atribución a IA.
- Versiones reales (no asumir otras): Laravel `^13.17`, Filament `^5.12.2`, Pest `^4.7`, PHP `^8.4`, Astro
  `^7.4.14`, React `^19.3.1`, Tailwind `^4.3.5`, Vitest `^5.1.2`, TypeScript `^5.9.3`.

## Límites del constructor

- Sin Docker ni Podman; no inspecciones contenedores ajenos.
- No leas `.env` ni archivos de credenciales; los valores secretos viven en `.env` y en este plan solo aparecen
  como nombres de variable. Ningún secreto en código, tests, commits ni logs.
- `verificacion.txt` lo escribe solo `verificar.sh`; nunca lo edites a mano. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- El motor de pruebas queda fijo: Pest para PHP (`filament-admin`, SQLite `:memory:` de `phpunit.xml`), Vitest
  para TypeScript (`astro-sitios`). No cambies `phpunit.xml` ni la configuración de Vitest salvo que la tarea lo
  diga.
- Comandos pesados (instalación de dependencias, build, suites) por `~/bin/carga-segura <nombre> -- <cmd>`.
- Dependencias: `~/bin/carga-segura composer -- composer install --no-interaction --working-dir=filament-admin`
  y `~/bin/carga-segura npm -- npm ci --prefix astro-sitios` (después de que exista su `package-lock.json`).
  No agregues paquetes que el plan no nombre.
- Si algo del plan resulta imposible o contradice el código real, escribe `bloqueo.md` con el motivo exacto y
  continúa con las tareas independientes.
- Un `verificar.sh <slug> N` por cada `## Tarea N`, más `verificar.sh <slug> final` con los escáneres.

## Hefesto UI: qué reutilizar y qué no inventar

- **Tokens:** solo las variables `--hf-*` de `astro-sitios/src/styles/global.css` (copiadas de Next-IA en
  `sitios-astro-scaffold`). Paleta Hefesto UI naranja/cian de Next-IA: acción `--hf-accent` (#f97316) con texto
  `--hf-on-accent`, información `--hf-ia`/`--hf-ia-strong`, estados `--hf-success|warning|danger`. Prohibido
  escribir un color hexadecimal nuevo en un componente o página: si falta un tono, `bloqueo.md`.
- **Primitivas React** (islas): `astro-sitios/src/components/ui/{button,input,label,select,textarea,accordion,dialog}.tsx`
  y `src/lib/utils.ts`, copiadas tal cual de `astro-front` en el commit base. No se crean primitivas nuevas ni se
  editan estas salvo para importar rutas.
- **Patrones visuales de Hefesto UI** (en `.astro`): tarjeta = `--hf-surface` + borde `--hf-border` + radio
  `--hf-radius-lg`; fila de estado = franja izquierda de 3 px con el color del estado **más** el texto del estado
  (el color nunca va solo); cifras y códigos en `--hf-font-mono` con `font-variant-numeric: tabular-nums`; foco
  `outline: 3px solid var(--hf-focus); outline-offset: 2px`.
- **Panel Filament:** recursos nuevos bajo el panel existente, con `hefesto/laravel-ui` ya instalado
  (`config/hefesto-ui.php`); no se cambia la marca ni el tema del panel.
- **No inventar:** precios, plazos, textos legales, datos de contacto, testimonios, cifras de clientes, logos o
  fotos. El copy sale del catálogo; lo que falte queda como `[PENDIENTE CÉSAR: …]` visible en el texto.


## Diagnóstico

- El catálogo vive solo en la spec (`docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json`): 11
  servicios, `aprobado_por_cesar: false` (línea 4), bloques `landing` (h1, bajada, pasos, por qué barato,
  infraestructura, FAQ, contacto), `estudio` (4 ítems referenciales) y `plan_cuidado`. Ni `filament-admin` ni
  `astro-sitios` lo tienen todavía. `filament-admin/resources/` no existe (se crea).
- **Depende de `sitios-astro-scaffold` construido y aprobado.** Ese plan crea `astro-sitios/` (con
  `package.json` de scripts `build` = `astro check && astro build`, `test` = `vitest run`, `typecheck`),
  `test:dist` = `vitest run --config vitest.dist.config.ts`), `astro.config.mjs` con
  `site: process.env.PUBLIC_SITE_URL || 'https://sitios.next-ia.cl'` y `trailingSlash: 'always'`,
  `astro-sitios/.env.example` con `PUBLIC_SITE_URL=` (y `identidad.test.ts` exige esa línea), `Base.astro` (props `title` y `description`;
  ya emite `<link rel="canonical">`), `Cabecera.astro` (logo con `alt="Next-IA, Powered by Hefesto"`),
  `Pie.astro` («Una plataforma de Hefesto»), un `index.astro` provisional, **sin vídeos** (`identidad.test.ts`
  exige que `public/video` no exista; la antimeta A4 de la spec prohíbe tomar los vídeos de Next-IA), los tests
  `identidad.test.ts` (Hefesto solo en `Cabecera.astro`, una vez, y en `Pie.astro`), `politicaRed.test.ts`
  (hosts en `src/**/*.{astro,ts,tsx,css,mjs,json}` contra `HOSTS_PERMITIDOS`) y `redPublicada.dist.ts` (la misma
  lista sobre el HTML, CSS y JS de `dist/`; corre con `test:dist`, no con `test`), una línea en
  `docs/ESTADO.md` («`astro-sitios/`: andamiaje listo …; páginas pendientes del plan
  `sitios-catalogo-y-paginas`.») y `filament-admin/config/sitios.php` con `precios_aprobados`. **Si `astro-sitios/package.json` o
  `filament-admin/config/sitios.php` no existen, escribir `bloqueo.md` y parar.**
- `filament-admin/phpstan.neon`: nivel 8 sobre `app`, `config`, `database`, `routes` (los tests quedan fuera);
  `composer.json:68` define `"stan"`.
- `filament-admin/app/Providers/AppServiceProvider.php:15-18`: `register()` vacío.
- Spec §8 (línea 430): mientras `aprobado_por_cesar` sea `false`, las páginas salen con «Precio de lanzamiento
  por confirmar». Spec §11: canonical, Open Graph, JSON-LD (`Organization` con `parentOrganization` Hefesto SpA
  y `ProfessionalService` con `areaServed: CL` en `/`; `Service` + `Offer` con
  `valueAddedTaxIncluded: true`, `FAQPage` y `BreadcrumbList` en cada servicio), sitemap, `robots.txt` con
  `Disallow: /cotizacion` y `/pago/`, `llms.txt` con FAQ, y la frase GEO de respuesta directa.
- Requisitos del ecosistema (César, 10-dic, spec §19): canonical y sitemap en cada página; las rutas antiguas de
  hefesto-studio.cl `/estudio`, `/en/studio`, `/precios` y `/en/pricing` llegan por 301 a páginas
  **equivalentes exactas** de Sitios (`/estudio/` y `/precios/`); puente contextual hacia
  `https://next-ia.cl/`.
- Copy de `/estudio/` (spec §18): la spec solo nombra las claves de `hefesto-portal/lang/es/sitio.php`. Los
  textos exactos se tomaron de `hefesto-portal` `origin/develop` (`a65ab18`), claves `estudio`, `camino`,
  `experiencia.oficio`, `experiencia.stacks` (sin «IA, bots y automatización») y `experiencia.privacidad_*`, y
  van **pegados en este plan** (Tarea 3, `src/data/estudio.ts`), sin la palabra «Hefesto».

## Precisiones a las reglas comunes

Prevalecen sobre el preámbulo común:

1. **Marca.** Este plan **no** agrega ninguna mención de Hefesto en `.astro` ni en texto visible. Las únicas
   siguen siendo las del scaffold: el `alt="Next-IA, Powered by Hefesto"` del logo en `Cabecera.astro` y «Una
   plataforma de Hefesto» en `Pie.astro` (lo exige `identidad.test.ts`). El nombre legal «Hefesto SpA» aparece solo en el JSON-LD (`<head>`, no es texto visible) y vive en
   `astro-sitios/src/lib/jsonld.ts`, nunca en un `.astro`.
2. **Precios sin aprobar.** Los precios cuentan como aprobados solo si `aprobado_por_cesar` es `true` **y** el
   build recibe `PUBLIC_PRECIOS_APROBADOS=true` (la misma regla doble que `Catalogo::aprobado()` en PHP con
   `SITIOS_PRECIOS_APROBADOS`). Mientras no, todo precio visible mayor que 0 lleva al lado
   «Precio de lanzamiento por confirmar»; el JSON-LD no lleva `offers`; `llms.txt` no lleva montos; la
   `meta description` de las páginas con precio termina en «Precio de lanzamiento por confirmar.».
3. **Builds de verificación.** Todos corren con
   `env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS`
   (así `site` es `https://sitios.next-ia.cl`, el origen que fijan los tests) y, antes, se comprueba
   que no hay archivos `astro-sitios/.env*` distintos de `.env.example` (Vite los cargaría; se comprueba que
   existan, no se leen). Por eso los tests de `dist/` afirman siempre el estado «sin aprobar» y «sin botones de
   contacto».
4. **Commits.** Cada tarea trae su línea `**Commit:**` con la lista exacta de rutas: primero
   `git add -- <rutas>` y luego `git commit --only -m "…" -- <rutas>` (`--only` falla con archivos que git aún no
   conoce). Antes del `git add`, `git status --porcelain --untracked-files=all astro-sitios` no debe listar nada
   bajo `dist/`, `.astro/` ni `node_modules/`; si lo hace, `bloqueo.md`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: el catálogo es un objeto de datos validado y las páginas se
  generan con `getStaticPaths` y funciones puras de formato; no hay familias de comportamiento que justifiquen un
  patrón.

## Tarea 1: catálogo en `filament-admin` con validación

**Archivos:**

- `filament-admin/resources/catalog/sitios.json`: copia byte a byte de
  `docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json`.
- `filament-admin/app/Sitios/Catalogo/CatalogoInvalido.php`: `final class CatalogoInvalido extends \RuntimeException {}`.
- `filament-admin/app/Sitios/Catalogo/Catalogo.php` (nuevo), `final class Catalogo` con constructor privado que
  recibe `array<string, mixed> $datos` y:
  - `public static function desdeArchivo(?string $ruta = null): self` (por omisión
    `resource_path('catalog/sitios.json')`). Si el archivo no existe o `file_get_contents` devuelve `false`,
    lanza `CatalogoInvalido("no se puede leer el catálogo: {$ruta}")`. Decodifica con
    `json_decode($texto, true, 512, JSON_THROW_ON_ERROR)` dentro de `try`; un `\JsonException` se relanza como
    `new CatalogoInvalido('JSON inválido: '.$e->getMessage(), 0, $e)`. Si el resultado no es array, también
    `CatalogoInvalido`. Luego valida las reglas y lanza `CatalogoInvalido` con el motivo en la primera que falle.
  - `public function version(): string`;
  - `public function aprobado(): bool` = `$datos['aprobado_por_cesar'] === true && config('sitios.precios_aprobados') === true`
    (la config se lee en cada llamada, no al construir);
  - `/** @return list<array<string, mixed>> */ public function servicios(): array`;
  - `/** @return array<string, mixed>|null */ public function servicio(string $code): ?array`;
  - `/** @return array<string, mixed>|null */ public function porSlug(string $slug): ?array`.
  - Reglas (cada una con su test): exactamente 11 servicios; `code` único; `slug` único y con `^[a-z0-9-]+$`;
    `precio.monto` entero (`is_int`) y ≥ 0; `plazo_dias_habiles.min` y `max` enteros ≥ 1 con `min ≤ max`;
    `pago.modo ∈ {total, mitad, sin_pago}`; cada opción con `tipo ∈ {cantidad, si_no, lista}`; `cantidad`
    exige `min ≤ max` y `monto_unitario` entero; `iva_tasa === 0.19`.
  - PHPDoc de tipos completos para que PHPStan nivel 8 pase; sin `@phpstan-ignore`.
- `filament-admin/app/Providers/AppServiceProvider.php`: en `register()`, reemplazar el `//` por
  `$this->app->singleton(Catalogo::class, fn (): Catalogo => Catalogo::desdeArchivo());` y el `use
  App\Sitios\Catalogo\Catalogo;`. Nada más cambia.

**Paso 0:** `git rev-parse HEAD > .superpowers/minimax/sitios-catalogo-y-paginas/inicio.txt` (no se commitea; la verificación final de alcance la
usa). Si no se puede escribir, `bloqueo.md`.

**Test (primero):** `filament-admin/tests/Feature/Sitios/CatalogoTest.php` (con `namespace` propio, para que sus
funciones y su clase auxiliares no choquen con las de otros tests de `tests/Feature/Sitios/`)

```php
<?php

namespace Tests\Feature\Sitios\CatalogoTest;

use App\Sitios\Catalogo\Catalogo;
use App\Sitios\Catalogo\CatalogoInvalido;

final class TemporalesDelCatalogo
{
    /** @var list<string> */
    public static array $rutas = [];
}

function catalogoRutaTemporal(): string
{
    $ruta = (string) tempnam(sys_get_temp_dir(), 'cat');
    TemporalesDelCatalogo::$rutas[] = $ruta;

    return $ruta;
}

function catalogoTemporal(callable $cambiar): string
{
    $datos = json_decode((string) file_get_contents(resource_path('catalog/sitios.json')), true, 512, JSON_THROW_ON_ERROR);
    $cambiar($datos);
    $ruta = catalogoRutaTemporal();
    file_put_contents($ruta, json_encode($datos, JSON_THROW_ON_ERROR));

    return $ruta;
}

afterEach(function (): void {
    foreach (TemporalesDelCatalogo::$rutas as $ruta) {
        @unlink($ruta);
    }
    TemporalesDelCatalogo::$rutas = [];
});

it('carga los 11 servicios del catálogo', function (): void {
    $c = Catalogo::desdeArchivo();
    expect($c->servicios())->toHaveCount(11)
        ->and($c->servicio('landing')['precio']['monto'] ?? null)->toBe(79990)
        ->and($c->porSlug('google-maps')['code'] ?? null)->toBe('google_maps')
        ->and($c->porSlug('no-existe'))->toBeNull()
        ->and($c->version())->toBe('2026-12-10.1');
});

it('registra el catálogo como singleton', function (): void {
    expect(app(Catalogo::class))->toBe(app(Catalogo::class))
        ->and(app(Catalogo::class)->servicios())->toHaveCount(11);
});

it('es idéntico al catálogo de la spec', function (): void {
    expect(file_get_contents(resource_path('catalog/sitios.json')))
        ->toBe(file_get_contents(base_path('../docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json')));
});

it('no está aprobado mientras el JSON diga false, aunque la config diga true', function (): void {
    config(['sitios.precios_aprobados' => false]);
    expect(Catalogo::desdeArchivo()->aprobado())->toBeFalse();
    config(['sitios.precios_aprobados' => true]);
    expect(Catalogo::desdeArchivo()->aprobado())->toBeFalse();
});

it('exige la aprobación del JSON y de la config a la vez', function (): void {
    $ruta = catalogoTemporal(function (array &$d): void { $d['aprobado_por_cesar'] = true; });
    config(['sitios.precios_aprobados' => false]);
    expect(Catalogo::desdeArchivo($ruta)->aprobado())->toBeFalse();
    config(['sitios.precios_aprobados' => true]);
    expect(Catalogo::desdeArchivo($ruta)->aprobado())->toBeTrue();
});

it('rechaza slugs repetidos', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { $d['servicios'][1]['slug'] = $d['servicios'][0]['slug']; }));
})->throws(CatalogoInvalido::class);

it('rechaza codes repetidos', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { $d['servicios'][1]['code'] = $d['servicios'][0]['code']; }));
})->throws(CatalogoInvalido::class);

it('rechaza un slug con mayúsculas o barra', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { $d['servicios'][0]['slug'] = 'Landing/x'; }));
})->throws(CatalogoInvalido::class);

it('rechaza plazos invertidos', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { $d['servicios'][0]['plazo_dias_habiles'] = ['min' => 5, 'max' => 3]; }));
})->throws(CatalogoInvalido::class);

it('rechaza un plazo mínimo 0', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { $d['servicios'][0]['plazo_dias_habiles'] = ['min' => 0, 'max' => 3]; }));
})->throws(CatalogoInvalido::class);

it('rechaza un modo de pago desconocido', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { $d['servicios'][0]['pago']['modo'] = 'cuotas'; }));
})->throws(CatalogoInvalido::class);

it('rechaza un precio decimal', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { $d['servicios'][0]['precio']['monto'] = 79990.5; }));
})->throws(CatalogoInvalido::class);

it('rechaza un precio negativo', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { $d['servicios'][0]['precio']['monto'] = -1; }));
})->throws(CatalogoInvalido::class);

it('rechaza un tipo de opción desconocido', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { $d['servicios'][0]['opciones'][0]['tipo'] = 'rango'; }));
})->throws(CatalogoInvalido::class);

it('rechaza una opción de cantidad con min mayor que max', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { $d['servicios'][0]['opciones'][0]['min'] = 4; }));
})->throws(CatalogoInvalido::class);

it('rechaza un monto_unitario decimal', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { $d['servicios'][0]['opciones'][0]['monto_unitario'] = 14990.5; }));
})->throws(CatalogoInvalido::class);

it('rechaza una tasa de IVA distinta de 0.19', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { $d['iva_tasa'] = 0.2; }));
})->throws(CatalogoInvalido::class);

it('rechaza un catálogo sin los 11 servicios', function (): void {
    Catalogo::desdeArchivo(catalogoTemporal(function (array &$d): void { array_pop($d['servicios']); }));
})->throws(CatalogoInvalido::class);

it('rechaza JSON inválido', function (): void {
    $ruta = catalogoRutaTemporal();
    file_put_contents($ruta, '{');
    Catalogo::desdeArchivo($ruta);
})->throws(CatalogoInvalido::class);

it('rechaza un archivo inexistente', function (): void {
    Catalogo::desdeArchivo(sys_get_temp_dir().'/no-existe-'.bin2hex(random_bytes(4)).'.json');
})->throws(CatalogoInvalido::class);
```

(La opción 0 del servicio 0 es `seccion_extra`, `tipo: cantidad`, `min: 0`, `max: 3`: con `min = 4` queda
invertida.) El test «es idéntico al catálogo de la spec» es una alarma a propósito: si la spec se movió o cambió
de nombre, no se ajusta el test; se escribe `bloqueo.md` con la ruta nueva y se sigue con las tareas
independientes.

**Verificación:**

```
bash $S/verificar.sh sitios-catalogo-y-paginas 1 --rojo '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/CatalogoTest.php"'
bash $S/verificar.sh sitios-catalogo-y-paginas 1 '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest tests/Feature/Sitios/CatalogoTest.php"'
bash $S/verificar.sh sitios-catalogo-y-paginas 1 '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'
```

→ el rojo falla (la clase no existe); el verde muestra `20 passed`; PHPStan termina en 0.

**Commit:** `git add -- filament-admin/resources/catalog/sitios.json filament-admin/app/Sitios/Catalogo filament-admin/app/Providers/AppServiceProvider.php filament-admin/tests/Feature/Sitios/CatalogoTest.php` y luego `git commit --only -m "…" -- filament-admin/resources/catalog/sitios.json filament-admin/app/Sitios/Catalogo filament-admin/app/Providers/AppServiceProvider.php filament-admin/tests/Feature/Sitios/CatalogoTest.php`.

## Tarea 2: datos del sitio y funciones de formato

**Archivos:**

- `astro-sitios/scripts/sincronizar-catalogo.mjs`: script **manual** (no corre en `build` ni en `test`). Resuelve
  sus rutas relativas a su propio archivo (`new URL("..", import.meta.url)`), no al directorio actual. Lee la
  fuente (`../filament-admin/resources/catalog/sitios.json` relativo a `astro-sitios/`, o la ruta dada con
  `--fuente <ruta>`), comprueba que parsea y trae 11 servicios, y:
  - sin flags: escribe `src/data/catalogo.json` con **los mismos bytes** de la fuente (`copyFileSync` o
    `writeFileSync` del `Buffer` leído; nunca re-serializar);
  - con `--comprobar`: no escribe nada; sale 0 si los bytes son iguales y 1 (mensaje a stderr) si difieren o la
    fuente no parsea.
- `astro-sitios/package.json`: agregar solo `"catalogo:sincronizar": "node scripts/sincronizar-catalogo.mjs"`.
  **Sin** `prebuild` ni `pretest`: el build del estático no depende de `filament-admin`.
- `astro-sitios/src/data/catalogo.json`: generado con el script y **commiteado**.
- `astro-sitios/src/lib/catalogo.ts` con estas firmas exactas. Importa `import datos from "../data/catalogo.json";`
  y hace la conversión **en un solo lugar**:
  `const CAT = datos as unknown as { aprobado_por_cesar: boolean; landing: Landing; servicios: Servicio[]; estudio: Estudio };`
  (la validación real la hace `Catalogo` en PHP; sin `any`):

```ts
export type OpcionCantidad = { code: string; etiqueta: string; tipo: "cantidad"; min: number; max: number; monto_unitario: number };
export type OpcionSiNo = { code: string; etiqueta: string; tipo: "si_no"; monto: number };
export type OpcionLista = { code: string; etiqueta: string; tipo: "lista"; valores: Record<string, string>;
  monto_por_valor?: number; multiple: boolean; max?: number };
export type Opcion = OpcionCantidad | OpcionSiNo | OpcionLista;
export type Servicio = { code: string; slug: string; nombre: string; resumen: string; h1: string; problema: string;
  incluye: string[]; no_incluye: string[]; plazo_dias_habiles: { min: number; max: number };
  precio: { desde: boolean; monto: number; mas_costo?: boolean; nota?: string };
  pago: { modo: "total" | "mitad" | "sin_pago" }; opciones: Opcion[]; faq: { p: string; r: string }[];
  meta_title: string; meta_description: string; cta: string };
export type Landing = { meta_title: string; meta_description: string; h1: string; bajada: string;
  cta_principal: string; cta_secundario: string; pasos: { titulo: string; texto: string }[];
  por_que_barato: { titulo: string; texto: string };
  infraestructura: { titulo: string; items: { titulo: string; texto: string }[] };
  faq: { p: string; r: string }[]; contacto: { titulo: string; texto: string; mensaje_whatsapp: string } };
export type ItemEstudio = { code: string; nombre: string; descripcion: string; is_placeholder: boolean } & (
  | { precio_referencial: number; plazo_dias_habiles: { min: number; max: number } }
  | { estimacion: { min: number; max: number }; plazo_dias: { min: number; max: number } });
export type Estudio = { items: ItemEstudio[]; nota: string };

export const MARCA_POR_CONFIRMAR = "Precio de lanzamiento por confirmar";
export function aprobadoEnCatalogo(): boolean;           // aprobado_por_cesar === true del JSON
export function precioAprobado(enCatalogo: boolean, variable: string | undefined): boolean; // enCatalogo && variable === "true"
export function servicios(): Servicio[];
export function servicioPorSlug(slug: string): Servicio | undefined;
export function landing(): Landing;
export function estudio(): Estudio;
export function clp(monto: number): string;              // 79990 -> "$79.990" (separador de miles ".", sin decimales)
export function precioTexto(s: Servicio): string;
export function marcaPrecio(s: Servicio, aprobado: boolean): string | null;
export function plazoTexto(s: Servicio): string;
export function pagoTexto(s: Servicio): string;
export function opcionTexto(o: Opcion): string;
export function respuestaDirecta(s: Servicio, aprobado: boolean): string;
export function netoIva(total: number): { neto: number; iva: number };
export function estudioPrecioTexto(i: ItemEstudio): string;
export function estudioPlazoTexto(i: ItemEstudio): string;
```

  Reglas exactas:
  - Las funciones de `src/lib/` son puras y **no leen `import.meta.env`** (así el `tsc` de la Tarea 2 no depende
    de los tipos que genera `astro check`). Las páginas y endpoints calculan
    `const aprobado = precioAprobado(aprobadoEnCatalogo(), import.meta.env.PUBLIC_PRECIOS_APROBADOS)` y lo pasan.
  - `clp`: `"$" + monto` con `.` cada tres cifras, **a mano** (por ejemplo
    `String(monto).replace(/\B(?=(\d{3})+(?!\d))/g, ".")`); no `Intl.NumberFormat`, que en `es` no agrupa los
    números de 4 cifras.
  - `precioTexto`, en este orden: 1) `monto === 0` → «Gratis»; 2) `mas_costo` → «Costo + {clp}»;
    3) `code === "pagos_online"` → «{clp} por pasarela» (spec §6.2, regla 4); 4) `desde` → «Desde {clp}»;
    5) en otro caso «{clp}».
  - `marcaPrecio`: `null` si `aprobado` o `monto === 0`; si no, `MARCA_POR_CONFIRMAR`.
  - `plazoTexto`: `min === max` → «{min} días hábiles»; si no «{min} a {max} días hábiles».
  - `pagoTexto`: `total` → «Pago total al aceptar»; `mitad` → «50 % al aceptar y 50 % a la entrega» (FAQ del
    catálogo); `sin_pago` → «Sin pago».
  - `opcionTexto`: `cantidad` → «+{clp(monto_unitario)} c/u, hasta {max}»; `si_no` → «+{clp(monto)}»; `lista` →
    los valores del mapa en orden, unidos con «, » y el último con « o »; si `monto_por_valor > 0` agrega
    «: {clp} c/u»; si `multiple` y hay `max`, agrega «, hasta {max}».
  - `respuestaDirecta` (frase GEO, spec §11): `monto === 0` → «{nombre} en Next-IA Sitios: sin costo. Plazo:
    {plazoTexto}.»; si no «{nombre} en Next-IA Sitios: {precioTexto}, IVA incluido. Plazo: {plazoTexto}.» y, si
    `marcaPrecio` no es `null`, « {MARCA_POR_CONFIRMAR}.» al final.
  - `netoIva`: `neto = Math.round(total / 1.19)`, `iva = total - neto`.
  - `estudioPrecioTexto`: con `precio_referencial` → «{clp} referencial»; con `estimacion` → «{clp(min)} a
    {clp(max)}, estimación preliminar».
  - `estudioPlazoTexto`: con `plazo_dias_habiles` → «{min} a {max} días hábiles»; con `plazo_dias` → «{min} a
    {max} días».
- `astro-sitios/.env.example` (**ya existe**, lo crea el scaffold con `PUBLIC_SITE_URL=`): **agregar al final**,
  sin tocar ninguna línea existente, estas tres líneas exactas: `PUBLIC_PRECIOS_APROBADOS=false`,
  `PUBLIC_WHATSAPP_NUMERO=` y `PUBLIC_TELEGRAM_USUARIO=`. (No son secretos: documentan variables públicas del
  build.)
- `astro-sitios/src/lib/contacto.ts` (**única fuente** de los enlaces públicos de WhatsApp y Telegram, con su
  validación; `sitios-contacto-seguro` y `sitios-cotizador` deben importarla, no reescribirla):

```ts
export function enlaceWhatsapp(numero: string | undefined, plantilla: string, servicio: string): string | null;
export function enlaceTelegram(usuario: string | undefined): string | null;
```

  `enlaceWhatsapp`: `null` salvo que `numero` cumpla `/^\d{8,15}$/`; si cumple,
  `https://wa.me/<numero>?text=<encodeURIComponent(mensaje)>`, con `mensaje` = `plantilla` reemplazando
  `{servicio}` por `servicio` y `{codigo}` por `""`. `enlaceTelegram`: `null` salvo que `usuario` cumpla
  `/^[A-Za-z0-9_]{5,32}$/`; si cumple, `https://t.me/<usuario>`. (Un valor con `/`, `?` o `@` cambiaría el destino
  del enlace.) Los valores salen de `import.meta.env.PUBLIC_WHATSAPP_NUMERO` y
  `import.meta.env.PUBLIC_TELEGRAM_USUARIO` en las páginas (spec §6.7); nunca un número escrito en el código.

**Test (primero):** `astro-sitios/tests/catalogo.test.ts`

```ts
import { describe, expect, it } from "vitest";
import { execFileSync } from "node:child_process";
import { mkdtempSync, readFileSync, rmSync, writeFileSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import {
  MARCA_POR_CONFIRMAR, aprobadoEnCatalogo, clp, estudio, estudioPlazoTexto, estudioPrecioTexto, landing, marcaPrecio,
  netoIva, opcionTexto, pagoTexto, plazoTexto, precioAprobado, precioTexto, respuestaDirecta, servicioPorSlug, servicios,
} from "../src/lib/catalogo";
import { enlaceTelegram, enlaceWhatsapp } from "../src/lib/contacto";

const raiz = new URL("..", import.meta.url).pathname;
const s = (slug: string) => servicioPorSlug(slug)!;
const opcion = (slug: string, code: string) => s(slug).opciones.find((o) => o.code === code)!;
const item = (code: string) => estudio().items.find((i) => i.code === code)!;

describe("catálogo del sitio", () => {
  it("es copia byte a byte del catálogo de filament-admin", () => {
    const sitio = readFileSync(join(raiz, "src/data/catalogo.json"), "utf8");
    const fuente = readFileSync(join(raiz, "../filament-admin/resources/catalog/sitios.json"), "utf8");
    expect(sitio).toBe(fuente);
  });
  it("el script de sincronización comprueba sin escribir y detecta diferencias", () => {
    execFileSync(process.execPath, ["scripts/sincronizar-catalogo.mjs", "--comprobar"], { cwd: raiz });
    const dir = mkdtempSync(join(tmpdir(), "cat-"));
    try {
      const otra = join(dir, "sitios.json");
      writeFileSync(otra, readFileSync(join(raiz, "src/data/catalogo.json"), "utf8").replace('"2026-12-10.1"', '"x"'));
      expect(() => execFileSync(process.execPath, ["scripts/sincronizar-catalogo.mjs", "--comprobar", "--fuente", otra],
        { cwd: raiz, stdio: "pipe" })).toThrow();
    } finally {
      rmSync(dir, { recursive: true, force: true });
    }
  });
  it("trae los 11 servicios en orden", () => {
    expect(servicios().map((x) => x.slug)).toEqual(["landing", "sitio-web", "tienda-online", "mvp", "pagos-online",
      "correo-profesional", "dominio", "google-maps", "firma-digital", "plataformas", "demo"]);
  });
  it("cada servicio trae los campos que se publican", () => {
    for (const x of servicios()) {
      for (const c of ["nombre", "resumen", "h1", "problema", "meta_title", "meta_description", "cta"] as const) {
        expect(typeof x[c] === "string" && x[c].length > 0, `${x.slug}.${c}`).toBe(true);
      }
      for (const c of ["incluye", "no_incluye", "faq", "opciones"] as const) expect(Array.isArray(x[c]), `${x.slug}.${c}`).toBe(true);
      expect(x.incluye.length > 0 && x.faq.length > 0, x.slug).toBe(true);
    }
  });
  it("formatea pesos chilenos", () => {
    expect(clp(79990)).toBe("$79.990");
    expect(clp(1234567)).toBe("$1.234.567");
    expect(clp(9990)).toBe("$9.990");
    expect(clp(0)).toBe("$0");
  });
  it("arma el texto de precio con la regla en orden", () => {
    expect(precioTexto(s("landing"))).toBe("Desde $79.990");
    expect(precioTexto(s("google-maps"))).toBe("$49.990");
    expect(precioTexto(s("demo"))).toBe("Gratis");
    expect(precioTexto(s("dominio"))).toBe("Costo + $9.990");
    expect(precioTexto(s("pagos-online"))).toBe("$89.990 por pasarela");
  });
  it("aprueba precios solo con el catálogo y la variable del build a la vez", () => {
    expect(aprobadoEnCatalogo()).toBe(false);
    expect(precioAprobado(true, undefined)).toBe(false);
    expect(precioAprobado(true, "1")).toBe(false);
    expect(precioAprobado(false, "true")).toBe(false);
    expect(precioAprobado(true, "true")).toBe(true);
  });
  it("marca los precios sin aprobar y no la demo", () => {
    expect(marcaPrecio(s("landing"), false)).toBe(MARCA_POR_CONFIRMAR);
    expect(marcaPrecio(s("landing"), true)).toBeNull();
    expect(marcaPrecio(s("demo"), false)).toBeNull();
  });
  it("arma el texto de plazo y de pago", () => {
    expect(plazoTexto(s("landing"))).toBe("3 a 5 días hábiles");
    expect(plazoTexto(s("demo"))).toBe("2 días hábiles");
    expect(pagoTexto(s("landing"))).toBe("Pago total al aceptar");
    expect(pagoTexto(s("mvp"))).toBe("50 % al aceptar y 50 % a la entrega");
    expect(pagoTexto(s("demo"))).toBe("Sin pago");
  });
  it("describe cada tipo de opción", () => {
    expect(opcionTexto(opcion("landing", "seccion_extra"))).toBe("+$14.990 c/u, hasta 3");
    expect(opcionTexto(opcion("landing", "redaccion"))).toBe("+$19.990");
    expect(opcionTexto(opcion("pagos-online", "pasarela"))).toBe("Flow, Webpay (Transbank) o Stripe: $89.990 c/u, hasta 3");
    expect(opcionTexto(opcion("correo-profesional", "proveedor"))).toBe("Google Workspace, Microsoft 365, Zoho Mail o Cloudflare + Resend");
    expect(opcionTexto(opcion("dominio", "tld"))).toBe(".cl, .com, .net o .org");
  });
  it("arma la respuesta directa para buscadores", () => {
    expect(respuestaDirecta(s("landing"), true)).toBe("Landing en Next-IA Sitios: Desde $79.990, IVA incluido. Plazo: 3 a 5 días hábiles.");
    expect(respuestaDirecta(s("landing"), false)).toBe(
      "Landing en Next-IA Sitios: Desde $79.990, IVA incluido. Plazo: 3 a 5 días hábiles. Precio de lanzamiento por confirmar.");
    expect(respuestaDirecta(s("demo"), false)).toBe("Demo gratis en Next-IA Sitios: sin costo. Plazo: 2 días hábiles.");
  });
  it("desglosa neto e IVA como el cotizador", () => {
    expect(netoIva(129960)).toEqual({ neto: 109210, iva: 20750 });
    expect(netoIva(79990)).toEqual({ neto: 67218, iva: 12772 });
  });
  it("expone el bloque landing del catálogo", () => {
    const l = landing();
    expect(l.h1).toBe("Tu web lista en días, con precio cerrado.");
    expect(l.pasos).toHaveLength(4);
    expect(l.infraestructura.items).toHaveLength(4);
    expect(l.contacto.titulo).toBe("¿Prefieres conversarlo?");
  });
  it("formatea los ítems del Estudio en sus dos formas", () => {
    expect(estudio().items).toHaveLength(4);
    expect(estudioPrecioTexto(item("branding_basico"))).toBe("$120.000 referencial");
    expect(estudioPlazoTexto(item("branding_basico"))).toBe("5 a 10 días hábiles");
    expect(estudioPrecioTexto(item("mvp_a_medida"))).toBe("$2.500.000 a $6.000.000, estimación preliminar");
    expect(estudioPlazoTexto(item("mvp_a_medida"))).toBe("30 a 75 días");
  });
  it("arma los enlaces de contacto solo si hay dato", () => {
    const plantilla = landing().contacto.mensaje_whatsapp;
    expect(enlaceWhatsapp(undefined, plantilla, "Landing")).toBeNull();
    expect(enlaceWhatsapp("", plantilla, "Landing")).toBeNull();
    expect(enlaceWhatsapp("10000000000", plantilla, "Landing")).toBe(
      "https://wa.me/10000000000?text=" + encodeURIComponent("Hola Next-IA Sitios, quiero cotizar Landing."));
    expect(enlaceTelegram(undefined)).toBeNull();
    expect(enlaceTelegram("ejemplo")).toBe("https://t.me/ejemplo");
    expect(enlaceWhatsapp("1/../x", plantilla, "Landing")).toBeNull();
    expect(enlaceWhatsapp("123", plantilla, "Landing")).toBeNull();
    expect(enlaceTelegram("a/b")).toBeNull();
    expect(enlaceTelegram("x@y.cl")).toBeNull();
  });
});
```

**Verificación:**

```
bash $S/verificar.sh sitios-catalogo-y-paginas 2 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- catalogo'
bash $S/verificar.sh sitios-catalogo-y-paginas 2 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- catalogo'
bash $S/verificar.sh sitios-catalogo-y-paginas 2 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
```

→ el rojo falla (no existe `src/lib/catalogo.ts`); el verde muestra `15 passed`; el typecheck termina en 0.

**Commit:** `git add -- astro-sitios/scripts/sincronizar-catalogo.mjs astro-sitios/package.json astro-sitios/src/data/catalogo.json astro-sitios/src/lib/catalogo.ts astro-sitios/src/lib/contacto.ts astro-sitios/.env.example astro-sitios/tests/catalogo.test.ts` y luego `git commit --only -m "…" -- astro-sitios/scripts/sincronizar-catalogo.mjs astro-sitios/package.json astro-sitios/src/data/catalogo.json astro-sitios/src/lib/catalogo.ts astro-sitios/src/lib/contacto.ts astro-sitios/.env.example astro-sitios/tests/catalogo.test.ts`.

## Tarea 3: páginas (inicio, 11 servicios, Estudio, Precios, legales, 404)

Todas las páginas usan `Base.astro`. Las secciones con `id` llevan esos `id` una sola vez por página
(`Cabecera` y `Pie` no usan ninguno de ellos). En cada página y endpoint que muestra precios,
`const aprobado = precioAprobado(aprobadoEnCatalogo(), import.meta.env.PUBLIC_PRECIOS_APROBADOS)`. Precio
visible = `precioTexto(s)` y, si `marcaPrecio(s, aprobado)` no es `null`, la marca en un `<span>` al lado. La
`meta description` de las páginas con precio (inicio y servicios con `monto > 0`) es la del catálogo más, si
`!aprobado`, « Precio de lanzamiento por confirmar.». El `<title>` (y por tanto `og:title`) de los servicios con
`monto > 0` es, si `!aprobado`, `s.meta_title` + « (precio por confirmar)»; si no, `s.meta_title` tal cual.
**Excepción del inicio:** si `!aprobado`, su `meta description` es `landing().bajada` + « Precio de lanzamiento por
confirmar.» (la del catálogo enumera montos); si está aprobado, la del catálogo.

Títulos `<h2>` exactos de las secciones (rótulos estructurales, no afirmaciones; un solo `<h1>` por página):
inicio: `pasos` «Cómo funciona», `servicios` «Servicios», `por-que` = `landing().por_que_barato.titulo`,
`plantillas` «Plantillas», `infraestructura` = `landing().infraestructura.titulo`, `faq` «Preguntas frecuentes»,
`contacto` = `landing().contacto.titulo`; servicio: `respuesta` sin título, `problema` «El problema»,
`incluye` «Qué incluye», `no-incluye` «Qué no incluye», `plazo` «Plazo», `precio` «Precio», `opciones`
«Opciones», `faq` «Preguntas frecuentes», `cta` «Cotizar»; Estudio: `estudio-servicios` «Qué hacemos»,
`a-medida` «Qué cotizamos a medida», `camino` = `ESTUDIO.camino.titulo`, `existe` = `ESTUDIO.camino.existeTitulo`,
`oficio` «Cómo trabajamos», `stacks` = `ESTUDIO.herramientasTitulo`, `privacidad` = `ESTUDIO.privacidad.titulo`,
`alcance` «Cuéntanos tu proyecto»; Precios: «Servicios con precio cerrado» y «Proyectos a medida».

Tablas (Precios y Estudio): `<caption>` con texto («Precios de los servicios» en `#tabla-servicios`,
«Proyectos a medida, montos referenciales» en `#tabla-estudio` y en la de `a-medida`) y `<th scope="col">` en
cada encabezado. Sin colores nuevos: patrones de tarjeta y foco del preámbulo.

**Archivos (nuevos salvo `index.astro`, que se reemplaza):**

- `astro-sitios/src/data/estudio.ts` con este contenido exacto (textos de `hefesto-portal` `origin/develop`
  `a65ab18`, `lang/es/sitio.php`; se quitó «Hefesto Estudio» y el stack de IA):

```ts
export const ESTUDIO = {
  titulo: "Tu idea no viene en una plantilla. Su solución tampoco.",
  intro: "Diseño y desarrollo para resolver algo concreto. Desde tu primera página hasta el sistema que tu operación necesita.",
  directo: "Trato directo con el equipo que construye tu solución. Sin intermediarios.",
  servicios: [
    { titulo: "Webs que te representan", texto: "Landings, sitios corporativos y tiendas online con una experiencia pensada para tus clientes." },
    { titulo: "De idea a primera versión", texto: "Un MVP con lo esencial para probar tu propuesta y aprender con usuarios reales." },
    { titulo: "Sistemas a tu medida", texto: "Procesos, integraciones y herramientas internas que se adaptan a tu forma de trabajar." },
    { titulo: "Una identidad coherente", texto: "Identidad visual para darle dirección a tu marca y consistencia a sus puntos de contacto." },
  ],
  camino: {
    etiqueta: "De la idea a producción",
    titulo: "Un camino con etapas. Cada una se puede revisar.",
    bajada: "Así pasa una idea a ser un sistema en uso. No empezamos la etapa siguiente sin cerrar la anterior contigo.",
    etapas: [
      { titulo: "Requerimientos", texto: "Escribimos qué se va a construir, para quién y con qué reglas. Lo validas antes de que se programe algo." },
      { titulo: "MVP", texto: "Una primera versión con lo esencial, en un entorno de prueba, para usarla y corregir el rumbo a tiempo." },
      { titulo: "Graduación a producción", texto: "El sistema pasa a operar con tus datos reales, con respaldo, monitoreo y su dominio." },
    ],
    existeTitulo: "Lo que ya existe para sostenerlo",
    existe: [
      { titulo: "Plantilla de sistemas", texto: "Cada sistema nace de una base común, con estructura y prácticas de seguridad ya resueltas." },
      { titulo: "Studio", texto: "Un espacio para armar y revisar el MVP antes de llevarlo a producción." },
      { titulo: "CI/CD propio", texto: "Pruebas e integración automáticas en infraestructura propia antes de publicar un cambio." },
      { titulo: "Revisiones de seguridad automáticas", texto: "Escáneres que revisan dependencias y código en cada cambio. Ayudan a encontrar problemas; no reemplazan una auditoría." },
      { titulo: "Accesibilidad", texto: "Interfaces trabajadas con referencia a WCAG 2.2 AA: contraste, teclado y lectores de pantalla." },
      { titulo: "Respaldos cifrados", texto: "Copias cifradas de los datos, con procedimiento de restauración." },
      { titulo: "Monitoreo", texto: "Disponibilidad y errores bajo observación, para enterarnos antes que tú." },
    ],
    nota: "Qué piezas aplican y en qué plazo depende del alcance de cada proyecto y se define en la cotización.",
  },
  oficio: [
    { titulo: "Arquitectura que puede crecer", texto: "SaaS multi-tenant, APIs, tiempo real, paquetes compartidos e inicio de sesión único." },
    { titulo: "Operación de principio a fin", texto: "Desarrollo, servidores Linux, CI/CD, respaldos cifrados, monitoreo y procedimientos de restauración." },
    { titulo: "Calidad que puedes revisar", texto: "Pruebas E2E, análisis estático, seguridad y trabajo de accesibilidad con referencia WCAG 2.2 AA." },
    { titulo: "Entrega con continuidad", texto: "Documentación técnica, manuales y capacitación para que entiendas y puedas operar tu solución." },
  ],
  herramientasTitulo: "Las herramientas detrás de tus soluciones.",
  herramientasTexto: "La elección depende de lo que necesita cada proyecto.",
  stacks: [
    { titulo: "Sistemas y productos web", texto: "MVP y plataformas multi-tenant. Reverb para tiempo real; Octane y FrankenPHP para proyectos que requieren afinar su rendimiento.",
      herramientas: ["Laravel", "PHP", "Filament", "Livewire", "React", "Inertia", "TypeScript", "Tailwind CSS", "Laravel Reverb", "Laravel Octane", "FrankenPHP"] },
    { titulo: "Comercio y gestión", texto: "Conectamos catálogo, ventas, pagos y atención en un flujo de trabajo.",
      herramientas: ["Odoo", "WordPress", "WooCommerce", "Flow", "Chatwoot", "Webpay · Transbank"] },
    { titulo: "Aplicaciones móviles", texto: "Android y aplicaciones web instalables, con trabajo sin conexión según el alcance.",
      herramientas: ["Capacitor", "Android", "Gradle", "PWA"] },
    { titulo: "Infraestructura y CI/CD", texto: "Entornos reproducibles, despliegues automatizados y una operación observable.",
      herramientas: ["Docker", "GitHub Actions", "Ansible", "Linux", "Cloudflare", "Nginx", "Caddy"] },
    { titulo: "Seguridad y privacidad", texto: "Identidad, permisos, trazabilidad y protección de secretos desde la arquitectura.",
      herramientas: ["Keycloak", "WireGuard", "OWASP", "Trivy"] },
    { titulo: "Datos y rendimiento", texto: "Consultas optimizadas, caché, colas y respaldos para sostener el crecimiento.",
      herramientas: ["PostgreSQL", "MySQL", "MariaDB", "Redis", "Supabase"] },
    { titulo: "Pruebas E2E y observabilidad", texto: "Pest y PHPUnit para probar la lógica; Playwright para recorrer flujos completos de extremo a extremo (E2E). Errores, disponibilidad y métricas bajo observación.",
      herramientas: ["Pest", "PHPUnit", "Playwright", "Uptime Kuma", "Netdata"] },
  ],
  privacidad: {
    etiqueta: "Protección de datos desde el diseño",
    titulo: "La privacidad también se construye.",
    texto: "Ya trabajamos en medidas técnicas orientadas a la Ley N° 21.719: controles de acceso, trazabilidad, minimización y atención de solicitudes de titulares. La ingeniería acompaña las decisiones legales y organizativas de cada proyecto.",
    enlace: "Leer la política de privacidad",
    nota: "Entrada en vigencia de la Ley N° 21.719: 15 de octubre de 2027 (Ley N° 21.855). Ya estamos preparados. Experiencia técnica, sin certificación ni garantía de cumplimiento integral.",
  },
} as const;
```

- `astro-sitios/src/pages/index.astro`: título y descripción de `landing().meta_title`/`meta_description`.
  Secciones en este orden, cada una con su `id`:
  1. `hero`: `<h1>` = `landing().h1`, bajada, botón `landing().cta_principal` → `/cotizar/` y, solo si
     `enlaceWhatsapp(import.meta.env.PUBLIC_WHATSAPP_NUMERO, landing().contacto.mensaje_whatsapp, "un sitio")`
     no es `null`, el botón `cta_secundario` con ese enlace. **Sin vídeo ni imagen** (antimeta A4; el
     scaffold no trae vídeos): al lado del texto, el «ticket de taller» de la spec §5.1 hecho en HTML, una
     `<ul aria-label="Ejemplos de pedidos">` con 3 tarjetas (patrón tarjeta del preámbulo) para `landing`,
     `tienda-online` y `google-maps`: nombre, `plazoTexto` y precio visible (con su marca) en
     `--hf-font-mono` + `tabular-nums`, cada una enlazada a `/<slug>/`. Sin animación.
  2. `pasos`: `<ol>` con los 4 `landing().pasos`.
  3. `servicios`: 11 `TarjetaServicio` (nombre, `resumen`, `plazoTexto` y precio visible en
     `--hf-font-mono` con `tabular-nums`), cada una enlazada a `/<slug>/`.
  4. `por-que`: `landing().por_que_barato`.
  5. `plantillas`: título «Plantillas» y enlace «Ver las 48 plantillas» → `/plantillas/` (la galería es otro
     plan).
  6. `infraestructura`: `landing().infraestructura` (4 ítems).
  7. `faq`: un `<details>`/`<summary>` por `landing().faq`.
  8. `puente-next-ia`: `<section id="puente-next-ia"></section>` vacía (la llena la Tarea 5).
  9. `contacto`: `landing().contacto.titulo` y `texto`; los botones WhatsApp y Telegram solo si `enlaceWhatsapp`
     / `enlaceTelegram` devuelven un enlace (si faltan las variables, no se dibuja botón). Si **los dos** dan
     `null`, debajo del texto va `<p>[PENDIENTE CÉSAR: número de WhatsApp y usuario de Telegram]</p>` (el texto
     del catálogo nombra esos canales y no se inventan).
- `astro-sitios/src/pages/[servicio].astro`: `getStaticPaths` sobre `servicios()`. Título según la regla de arriba (con « (precio por confirmar)» si
  corresponde).
  Migas visibles `<nav aria-label="Migas">` «Inicio › {nombre}» y `<h1>` = `s.h1`. Secciones en este orden, con
  `id`: `respuesta` (`<p>` con `respuestaDirecta(s, aprobado)`), `problema`, (solo en `dominio`,
  `<div id="consulta-dominio"></div>` vacío que llena `sitios-dominio`), `incluye`, `no-incluye`, `plazo`
  («{plazoTexto} desde el pago y el material»), `precio` (precio visible y, solo si `monto > 0`, «IVA incluido» y
  «Neto {clp(neto)} + IVA {clp(iva)}» de `netoIva`, con el prefijo «Gestión: » cuando `mas_costo` (en
  `dominio` el monto es solo la gestión, spec §8.1); `precio.nota` si existe y `pagoTexto`), `opciones` (lista
  «{etiqueta}: {opcionTexto}»; si no hay opciones, el texto «Este servicio no tiene opciones adicionales»),
  `faq` (`<details>`), `puente-next-ia` (sección vacía, la llena la Tarea 5), `cta` (enlace `s.cta` →
  `/cotizar/?servicio=<slug>`, **salvo en `demo`**, cuyo enlace va a `/#contacto`: los planes del cotizador y
  de contacto no se ponen de acuerdo sobre quién atiende la demo, ver Fuera de alcance; y, solo si
  `enlaceWhatsapp(import.meta.env.PUBLIC_WHATSAPP_NUMERO, landing().contacto.mensaje_whatsapp, s.nombre)` no es
  `null`, el botón de WhatsApp con ese enlace).
- `astro-sitios/src/components/TarjetaServicio.astro`, `Seccion.astro`, `ListaIncluye.astro` (patrones de
  Hefesto UI del preámbulo; sin colores nuevos; ✓ y – en SVG `aria-hidden` más texto).
- `astro-sitios/src/pages/estudio.astro`: título «Estudio: proyectos a medida | Next-IA Sitios», descripción
  `ESTUDIO.intro`. Secciones con `id`, en orden: `estudio-hero` (`<h1>` = `ESTUDIO.titulo`, `intro`,
  `directo`), `estudio-servicios` (los 4 de `ESTUDIO.servicios`), `a-medida` (título «Qué cotizamos a medida»,
  tabla con `estudio().items`: nombre, descripción, `estudioPrecioTexto`, `estudioPlazoTexto`; debajo
  `estudio().nota`), `camino` (etiqueta, título, bajada y `<ol>` con las 3 etapas), `existe` (título y los 7
  ítems, y `camino.nota`), `oficio` (4 ítems), `stacks` (`herramientasTitulo`, `herramientasTexto` y los 7
  stacks con sus herramientas), `privacidad` (etiqueta, título, texto, enlace `privacidad.enlace` →
  `/legal/privacidad/`, nota), `puente-next-ia` (vacía, Tarea 5), `alcance` (título «Cuéntanos tu proyecto» y
  `<div id="formulario-alcance"></div>` vacío que llena `sitios-contacto-seguro`).
- `astro-sitios/src/pages/precios.astro`: título «Precios | Next-IA Sitios», descripción «Precios de Next-IA
  Sitios con IVA incluido.» (+ la marca si `!aprobado`). `<h1>` «Precios». Tabla `id="tabla-servicios"` de
  los 11 servicios (nombre enlazado a `/<slug>/`, precio visible, `plazoTexto`, `pagoTexto`), el texto «Todos
  los precios incluyen IVA», y la tabla `id="tabla-estudio"` con `estudio().items` (como en Estudio) más
  `estudio().nota` y enlace a `/estudio/`. Es el destino de `/precios` y `/en/pricing` de hefesto-studio.cl.
- `astro-sitios/src/pages/legal/terminos.astro` y `legal/privacidad.astro`: título, versión `sitios-v1` y el
  texto `[PENDIENTE CÉSAR: texto revisado por abogado]`. No se redacta texto legal.
- `astro-sitios/src/pages/404.astro`: «No encontramos esa página» y enlaces a `/`, `/precios/` y `/estudio/`;
  usa `Base` con `indexable={false}` (ver Tarea 4; hasta entonces, sin esa prop).

**Test (primero):** `astro-sitios/tests/paginas.dist.ts` (lee `dist/`: sufijo `.dist.ts`, lo corre `npm run test:dist` y no `npm test`, convención del scaffold)

```ts
import { describe, expect, it } from "vitest";
import { existsSync, readFileSync, readdirSync, statSync } from "node:fs";
import { join } from "node:path";
import {
  MARCA_POR_CONFIRMAR, clp, landing, netoIva, pagoTexto, plazoTexto, precioTexto, respuestaDirecta, servicioPorSlug, servicios,
} from "../src/lib/catalogo";
import { ESTUDIO } from "../src/data/estudio";

const dist = new URL("../dist/", import.meta.url).pathname;
const html = (ruta: string) => readFileSync(dist + ruta, "utf8");
const textoPlano = (h: string) => h.replace(/<script[\s\S]*?<\/script>/g, " ").replace(/<style[\s\S]*?<\/style>/g, " ")
  .replace(/<[^>]+>/g, " ").replace(/&quot;/g, '"').replace(/&#39;/g, "'").replace(/&lt;/g, "<").replace(/&gt;/g, ">")
  .replace(/&amp;/g, "&").replace(/\s+/g, " ");
const veces = (texto: string, aguja: string) => texto.split(aguja).length - 1;
function archivos(dir: string, fin: string): string[] {
  return readdirSync(dir).flatMap((n) => {
    const p = join(dir, n);
    return statSync(p).isDirectory() ? archivos(p, fin) : p.endsWith(fin) ? [p] : [];
  });
}
// El build de verificación corre sin PUBLIC_PRECIOS_APROBADOS ni variables de contacto (Precisiones, punto 3).
const APROBADO = false;
const ORDEN_SERVICIO = ["respuesta", "problema", "incluye", "no-incluye", "plazo", "precio", "opciones", "faq", "puente-next-ia", "cta"];

describe("páginas generadas", () => {
  it("genera una página por servicio con su h1, precio, plazo, IVA y marca de precio", () => {
    for (const s of servicios()) {
      const ruta = `${s.slug}/index.html`;
      expect(existsSync(dist + ruta), ruta).toBe(true);
      const h = html(ruta);
      expect(textoPlano(h), s.slug).toContain(s.h1);
      const seccion = (id: string, siguiente: string) => textoPlano(h.slice(h.indexOf(`id="${id}"`), h.indexOf(`id="${siguiente}"`)));
      const plazo = seccion("plazo", "precio");
      const precio = seccion("precio", "opciones");
      expect(plazo, s.slug).toContain(plazoTexto(s));
      expect(precio, s.slug).toContain(precioTexto(s));
      expect(precio, s.slug).toContain(pagoTexto(s));
      if (s.precio.monto > 0) {
        const n = netoIva(s.precio.monto);
        expect(precio, s.slug).toContain("IVA incluido");
        expect(precio, s.slug).toContain(MARCA_POR_CONFIRMAR);
        expect(precio, s.slug).toContain(`${s.precio.mas_costo ? "Gestión: " : ""}Neto ${clp(n.neto)} + IVA ${clp(n.iva)}`);
      } else {
        expect(precio, s.slug).not.toContain("IVA incluido");
      }
    }
  });
  it("respeta el orden fijo de secciones de servicio", () => {
    for (const s of servicios()) {
      const h = html(`${s.slug}/index.html`);
      const pos = ORDEN_SERVICIO.map((id) => h.indexOf(`id="${id}"`));
      expect(pos.every((p) => p > 0), s.slug).toBe(true);
      expect([...pos].sort((a, b) => a - b), s.slug).toEqual(pos);
    }
  });
  it("no repite ningún id en ninguna página", () => {
    for (const p of archivos(dist, ".html")) {
      const ids = [...readFileSync(p, "utf8").matchAll(/\sid="([^"]+)"/g)].map((m) => m[1] ?? "");
      expect(ids.length - new Set(ids).size, p).toBe(0);
    }
  });
  it("abre cada servicio con la respuesta directa", () => {
    for (const s of servicios()) expect(textoPlano(html(`${s.slug}/index.html`)), s.slug).toContain(respuestaDirecta(s, APROBADO));
  });
  it("la demo dice que no tiene opciones y no manda al cotizador; dominio deja el hueco de la consulta", () => {
    const demo = html("demo/index.html");
    expect(textoPlano(demo)).toContain("Este servicio no tiene opciones adicionales");
    expect(demo).not.toContain('href="/cotizar/?servicio=demo"');
    expect(demo.slice(demo.indexOf('id="cta"'))).toContain('href="/#contacto"');
    expect(html("landing/index.html")).toContain('href="/cotizar/?servicio=landing"');
    const d = html("dominio/index.html");
    const hueco = d.indexOf('id="consulta-dominio"');
    expect(hueco).toBeGreaterThan(d.indexOf('id="problema"'));
    expect(hueco).toBeLessThan(d.indexOf('id="incluye"'));
  });
  it("el inicio trae sus secciones en orden y los 11 servicios con enlace y marca", () => {
    const h = html("index.html");
    const pos = ["hero", "pasos", "servicios", "por-que", "plantillas", "infraestructura", "faq", "puente-next-ia", "contacto"]
      .map((id) => h.indexOf(`id="${id}"`));
    expect(pos.every((p) => p > 0)).toBe(true);
    expect([...pos].sort((a, b) => a - b)).toEqual(pos);
    for (const s of servicios()) expect(h).toContain(`href="/${s.slug}/"`);
    expect(textoPlano(h)).toContain(landing().h1);
    expect(veces(textoPlano(h), MARCA_POR_CONFIRMAR)).toBeGreaterThanOrEqual(10);
    expect(textoPlano(h.slice(h.indexOf('id="contacto"')))).toContain("[PENDIENTE CÉSAR: número de WhatsApp y usuario de Telegram]");
  });
  it("Estudio trae el copy rescatado del portal y deja el ancla del formulario", () => {
    const e = textoPlano(html("estudio/index.html"));
    expect(e).toContain(ESTUDIO.titulo);
    for (const x of [...ESTUDIO.camino.etapas, ...ESTUDIO.camino.existe, ...ESTUDIO.oficio, ...ESTUDIO.stacks]) expect(e).toContain(x.titulo);
    expect(e).toContain(ESTUDIO.privacidad.titulo);
    expect(e).toContain("Branding básico");
    expect(e).toContain("$120.000 referencial");
    expect(e).toContain("estimación preliminar");
    expect(e).not.toMatch(/Ollama|RAG|n8n|IA, bots y automatización/);
    const h = html("estudio/index.html");
    expect(h).toContain('id="alcance"');
    expect(h).toContain('id="formulario-alcance"');
  });
  it("Precios lista los 11 servicios con IVA, marca y la tabla del Estudio", () => {
    const p = textoPlano(html("precios/index.html"));
    for (const s of servicios()) expect(p).toContain(s.nombre);
    expect(p).toContain("Todos los precios incluyen IVA");
    expect(p).toContain("Branding básico");
    expect(veces(p, MARCA_POR_CONFIRMAR)).toBeGreaterThanOrEqual(10);
  });
  it("cada página tiene exactamente un h1", () => {
    for (const p of archivos(dist, ".html")) expect((readFileSync(p, "utf8").match(/<h1[\s>]/g) ?? []).length, p).toBe(1);
  });
  it("las tablas de Precios y Estudio tienen caption y encabezados con scope", () => {
    for (const r of ["precios/index.html", "estudio/index.html"]) {
      const tablas = html(r).match(/<table[\s\S]*?<\/table>/g) ?? [];
      expect(tablas.length, r).toBeGreaterThan(0);
      for (const tb of tablas) {
        expect(tb, r).toMatch(/<caption[^>]*>[^<\s][^<]*<\/caption>/);
        expect(tb, r).toContain('scope="col"');
      }
    }
  });
  it("el contenido principal no nombra a Hefesto (solo el pie)", () => {
    for (const p of archivos(dist, ".html")) {
      const main = readFileSync(p, "utf8").match(/<main[\s\S]*?<\/main>/)?.[0] ?? "";
      expect(main, p).not.toMatch(/hefesto/i);
    }
  });
  it("no inventa textos legales", () => {
    expect(textoPlano(html("legal/terminos/index.html"))).toContain("[PENDIENTE CÉSAR");
    expect(textoPlano(html("legal/privacidad/index.html"))).toContain("[PENDIENTE CÉSAR");
  });
  it("el hero muestra los tres tickets del catálogo, sin vídeo", () => {
    const h = html("index.html");
    const hero = h.slice(h.indexOf('id="hero"'), h.indexOf('id="pasos"'));
    for (const slug of ["landing", "tienda-online", "google-maps"]) {
      const s = servicioPorSlug(slug)!;
      expect(hero, slug).toContain(`href="/${slug}/"`);
      expect(textoPlano(hero), slug).toContain(precioTexto(s));
    }
    expect(h).not.toMatch(/<video|\/video\//);
  });
  it("sin variables de contacto no dibuja botones de WhatsApp ni Telegram", () => {
    for (const p of archivos(dist, ".html")) {
      const h = readFileSync(p, "utf8");
      expect(h, p).not.toContain("wa.me/");
      expect(h, p).not.toContain("t.me/");
    }
  });
  it("los enlaces y recursos internos existen, salvo las páginas de otros planes", () => {
    const deOtrosPlanes = ["/cotizar/", "/plantillas/"];
    for (const p of archivos(dist, ".html")) {
      for (const m of readFileSync(p, "utf8").matchAll(/(?:href|src|poster)="(\/(?!\/)[^"#?]*)/g)) {
        const ruta = m[1] ?? "/";
        if (deOtrosPlanes.some((x) => ruta.startsWith(x))) continue;
        const destino = ruta.endsWith("/") ? join(dist, ruta, "index.html") : join(dist, ruta);
        expect(existsSync(destino), `${ruta} en ${p}`).toBe(true);
      }
    }
  });
});
```

**Verificación** (el build corre sin las variables de contacto, para que el test de botones sea real):

```
bash $S/verificar.sh sitios-catalogo-y-paginas 3 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist -- paginas'
bash $S/verificar.sh sitios-catalogo-y-paginas 3 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example" -print)"'
bash $S/verificar.sh sitios-catalogo-y-paginas 3 'rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-catalogo-y-paginas 3 '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist -- paginas'
bash $S/verificar.sh sitios-catalogo-y-paginas 3 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-catalogo-y-paginas 3 '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
```

→ el rojo falla (faltan las páginas en `dist/`); cada build parte de un `dist/` borrado para que un build
fallido no deje pasar tests sobre archivos viejos; si la comprobación de `.env*` falla, `bloqueo.md` (no leer ni
borrar esos archivos); el focal muestra `15 passed`; la suite completa (`npm test`: `identidad`, `politicaRed`,
`catalogo`) y `test:dist` completo (incluye `redPublicada` del scaffold) terminan en 0.

**Commit:** `git add -- astro-sitios/src/data/estudio.ts astro-sitios/src/pages astro-sitios/src/components/TarjetaServicio.astro astro-sitios/src/components/Seccion.astro astro-sitios/src/components/ListaIncluye.astro astro-sitios/tests/paginas.dist.ts` y luego `git commit --only -m "…" -- astro-sitios/src/data/estudio.ts astro-sitios/src/pages astro-sitios/src/components/TarjetaServicio.astro astro-sitios/src/components/Seccion.astro astro-sitios/src/components/ListaIncluye.astro astro-sitios/tests/paginas.dist.ts`.

## Tarea 4: canonical, Open Graph, sitemap, robots, `llms.txt` y JSON-LD

**Archivos:**

- `astro-sitios/src/lib/jsonld.ts` (nuevo):

```ts
import type { Servicio } from "./catalogo";
export function serializarJsonLd(obj: unknown): string; // JSON.stringify(obj).replace(/</g, "\\u003c")
export function jsonLdInicio(origen: string): object[];
export function jsonLdServicio(s: Servicio, aprobado: boolean, origen: string): object[];
```

  - `jsonLdInicio`: `[{ "@context": "https://schema.org", "@type": "Organization", name: "Next-IA Sitios", url:
    origen + "/", parentOrganization: { "@type": "Organization", name: "Hefesto SpA" } }, { "@context": …,
    "@type": "ProfessionalService", name: "Next-IA Sitios", url: origen + "/", areaServed: "CL" }]`. Sin
    dirección postal (spec §11).
  - `jsonLdServicio`: `[Service, FAQPage, BreadcrumbList]`. `Service` = `{ "@context", "@type": "Service", name:
    s.nombre, serviceType: s.nombre, description: s.resumen, url: origen + "/" + s.slug + "/", areaServed: "CL",
    provider: { "@type": "Organization", name: "Next-IA Sitios", url: origen + "/" } }` y, **solo si
    `aprobado`**, `offers: { "@type": "Offer", price: s.precio.monto, priceCurrency: "CLP", priceSpecification:
    { "@type": "PriceSpecification", price: s.precio.monto, priceCurrency: "CLP", valueAddedTaxIncluded: true } }`.
    `FAQPage` = `mainEntity` con un `Question` (`name` = `p`, `acceptedAnswer: { "@type": "Answer", text: r }`)
    por FAQ. `BreadcrumbList` = `{ "@context", "@type": "BreadcrumbList", itemListElement: [{ "@type": "ListItem",
    position: 1, name: "Inicio", item: origen + "/" }, { "@type": "ListItem", position: 2, name: s.nombre, item:
    origen + "/" + s.slug + "/" }] }`.
  - `origen` siempre llega desde `Astro.site` (sin barra final: `Astro.site.origin`), que a su vez sale de
    `PUBLIC_SITE_URL` o del valor por omisión de `astro.config.mjs`; nunca un literal en `src/`.
- `astro-sitios/src/layouts/Base.astro`: conservar las props que dejó el scaffold y agregar
  `jsonLd?: object[]` e `indexable?: boolean` (por omisión `true`). **Reemplazar** la línea canónica existente
  (no agregar una segunda) por: si `indexable`, `<link rel="canonical" href={canonica}>` con
  `const canonica = new URL(Astro.url.pathname, Astro.site).href` (con `trailingSlash: "always"` termina en
  `/`); si no, `<meta name="robots" content="noindex">` y sin canónica. En el `<head>`, además:
  `og:title` (= título), `og:description` (= descripción), `og:url` (= `canonica`, solo si `indexable`),
  `og:type` `website`, `og:locale` `es_CL`, `og:site_name` `Next-IA Sitios`, `twitter:card` `summary`. Formato
  exacto (los tests lo leen así): `<meta property="og:…" content="…">`, `<meta name="twitter:card" content="…">`
  y `<meta name="description" content="…">`, con los atributos en ese orden y una sola etiqueta de cada una. Y por
  cada objeto de `jsonLd`, exactamente:
  `<script type="application/ld+json" is:inline set:html={serializarJsonLd(obj)} />`.
  `set:html` se permite **solo aquí**: el contenido es `JSON.stringify` con `<` escapado como `\u003c`, así que no
  puede cerrar el `</script>` aunque el catálogo cambie. (`{JSON.stringify(x)}` como hijo se escaparía como HTML
  y rompería el JSON.)
- `index.astro` pasa `jsonLd={jsonLdInicio(Astro.site!.origin)}`; `[servicio].astro` pasa
  `jsonLd={jsonLdServicio(s, aprobado, Astro.site!.origin)}`; `404.astro` pasa `indexable={false}`.
- `astro-sitios/src/lib/rutas.ts`: `export function rutasPublicas(): string[]` = `/`, cada `/<slug>/` en el
  orden del catálogo, `/estudio/`, `/precios/`, `/legal/terminos/`, `/legal/privacidad/` (todas las páginas
  indexables: canonical y sitemap en cada página, requisito de César). Es la **única** fuente del sitemap: el
  plan `sitios-plantillas` agrega ahí sus rutas. Solo `404` es `noindex` y queda fuera.
- En los tres endpoints (`sitemap.xml.ts`, `robots.txt.ts`, `llms.txt.ts`), la primera línea del `GET` es
  `if (!site) throw new Error("astro.config.mjs sin site");` (`site` es `URL | undefined`; el origen nunca es un
  literal).
- `astro-sitios/src/pages/sitemap.xml.ts`: `export const GET: APIRoute = ({ site }) => …` que imprime un
  `<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">` con un `<url><loc>` por
  `new URL(ruta, site).href` de `rutasPublicas()`. `Content-Type: application/xml`. Agregar
  `www.sitemaps.org` a `HOSTS_PERMITIDOS` de `src/lib/politicaRed.ts` (es un espacio de nombres XML, no se
  descarga nada; mismo caso que `www.w3.org`).
- `astro-sitios/src/pages/robots.txt.ts`: `GET` con `site`; texto exacto, una directiva por línea:
  `User-agent: *`, `Allow: /`, `Disallow: /cotizacion`, `Disallow: /pago/`, `Sitemap: {new URL("/sitemap.xml", site).href}`.
- `astro-sitios/src/pages/llms.txt.ts`: `GET` con `site`. Contenido: `# Next-IA Sitios`, línea en blanco,
  `> {landing().bajada}`, línea en blanco, `## Servicios`, una línea por servicio
  `- {nombre}: {precio}, {plazoTexto}. {url}` donde `{precio}` es `precioTexto(s)` si `aprobado` o
  `monto === 0`, y si no «precio de lanzamiento por confirmar»; luego `- Estudio (proyectos a medida): {url
  /estudio/}` y `- Precios: {url /precios/}`; luego `## Preguntas frecuentes` con cada `landing().faq` como
  `### {p}` + línea `{r}`.

**Test (primero):** `astro-sitios/tests/jsonld.test.ts` (unitario, sin build)

```ts
import { describe, expect, it } from "vitest";
import { servicioPorSlug } from "../src/lib/catalogo";
import { jsonLdServicio, serializarJsonLd } from "../src/lib/jsonld";
import { readFileSync, readdirSync, statSync } from "node:fs";
import { join } from "node:path";

const raiz = new URL("..", import.meta.url).pathname;
function fuentes(dir: string): string[] {
  return readdirSync(dir).flatMap((n) => {
    const p = join(dir, n);
    return statSync(p).isDirectory() ? fuentes(p) : /\.(astro|tsx)$/.test(p) ? [p] : [];
  });
}

const landing = servicioPorSlug("landing")!;
const O = "https://sitios.next-ia.cl";
type Nodo = Record<string, any>;
const tipo = (bloques: object[], t: string) => (bloques as Nodo[]).find((b) => b["@type"] === t);

describe("JSON-LD", () => {
  it("con precios aprobados el servicio trae Offer en CLP con IVA incluido", () => {
    const svc = tipo(jsonLdServicio(landing, true, O), "Service");
    expect(svc?.offers?.price).toBe(79990);
    expect(svc?.offers?.priceCurrency).toBe("CLP");
    expect(svc?.offers?.priceSpecification?.valueAddedTaxIncluded).toBe(true);
  });
  it("sin aprobar no publica la oferta", () => {
    expect(tipo(jsonLdServicio(landing, false, O), "Service")?.offers).toBeUndefined();
  });
  it("trae FAQPage y migas de dos niveles", () => {
    const b = jsonLdServicio(landing, false, O);
    expect(tipo(b, "FAQPage")?.mainEntity).toHaveLength(landing.faq.length);
    const migas = tipo(b, "BreadcrumbList")?.itemListElement as Nodo[];
    expect(migas).toEqual([
      { "@type": "ListItem", position: 1, name: "Inicio", item: `${O}/` },
      { "@type": "ListItem", position: 2, name: "Landing", item: `${O}/landing/` },
    ]);
  });
  it("solo Base.astro usa set:html y nadie usa dangerouslySetInnerHTML", () => {
    const con = fuentes(join(raiz, "src")).filter((f) => /set:html|dangerouslySetInnerHTML/.test(readFileSync(f, "utf8")));
    expect(con.map((f) => f.replace(raiz, ""))).toEqual(["src/layouts/Base.astro"]);
    expect(readFileSync(join(raiz, "src/layouts/Base.astro"), "utf8")).not.toContain("dangerouslySetInnerHTML");
  });
  it("escapa < para no cerrar el script", () => {
    expect(serializarJsonLd({ a: "</script><b>" })).toBe('{"a":"\\u003c/script>\\u003cb>"}');
  });
});
```

**Test (primero):** `astro-sitios/tests/seo.dist.ts` (lee `dist/`; corre con `test:dist`)

```ts
import { describe, expect, it } from "vitest";
import { readFileSync, readdirSync, statSync } from "node:fs";
import { join } from "node:path";
import { MARCA_POR_CONFIRMAR, servicios } from "../src/lib/catalogo";
import { rutasPublicas } from "../src/lib/rutas";

const dist = new URL("../dist/", import.meta.url).pathname;
const O = "https://sitios.next-ia.cl";
function paginas(dir: string): string[] {
  return readdirSync(dir).flatMap((n) => {
    const p = join(dir, n);
    return statSync(p).isDirectory() ? paginas(p) : p.endsWith("index.html") ? [p] : [];
  });
}
const meta = (h: string, attr: string, nombre: string) =>
  [...h.matchAll(new RegExp(`<meta ${attr}="${nombre}" content="([^"]*)"`, "g"))].map((m) => m[1] ?? "");
const bloquesJsonLd = (h: string) =>
  [...h.matchAll(/<script[^>]*type="application\/ld\+json"[^>]*>([\s\S]*?)<\/script>/g)].map((m) => m[1] ?? "");

describe("SEO", () => {
  it("cada página tiene una sola canónica a sí misma con / final", () => {
    for (const p of paginas(dist)) {
      const h = readFileSync(p, "utf8");
      const canon = [...h.matchAll(/<link rel="canonical" href="([^"]+)"/g)].map((m) => m[1] ?? "");
      const ruta = "/" + p.slice(dist.length).replace(/index\.html$/, "");
      expect(canon, p).toEqual([`${O}${ruta}`]);
    }
  });
  it("cada página trae Open Graph coherente con la canónica", () => {
    for (const p of paginas(dist)) {
      const h = readFileSync(p, "utf8");
      const ruta = "/" + p.slice(dist.length).replace(/index\.html$/, "");
      expect(meta(h, "property", "og:url"), p).toEqual([`${O}${ruta}`]);
      expect(meta(h, "property", "og:locale"), p).toEqual(["es_CL"]);
      expect(meta(h, "property", "og:description"), p).toHaveLength(1);
      expect(meta(h, "property", "og:type"), p).toEqual(["website"]);
      expect(meta(h, "property", "og:title")[0], p).toBeTruthy();
      expect(meta(h, "name", "twitter:card"), p).toEqual(["summary"]);
    }
  });
  it("sin aprobar, el título de los servicios con precio lo advierte", () => {
    for (const s of servicios().filter((x) => x.precio.monto > 0)) {
      const h = readFileSync(dist + `${s.slug}/index.html`, "utf8");
      const titulo = (h.match(/<title>([^<]*)<\/title>/)?.[1] ?? "").replace(/&amp;/g, "&");
      expect(titulo, s.slug).toBe(`${s.meta_title} (precio por confirmar)`);
    }
  });
  it("sin aprobar, la meta description del inicio no enumera montos", () => {
    expect(meta(readFileSync(dist + "index.html", "utf8"), "name", "description")[0]).not.toContain("$");
  });
  it("sin aprobar, la meta description de las páginas con precio lo advierte", () => {
    for (const r of ["index.html", ...servicios().filter((s) => s.precio.monto > 0).map((s) => `${s.slug}/index.html`)]) {
      expect(meta(readFileSync(dist + r, "utf8"), "name", "description")[0], r).toContain(MARCA_POR_CONFIRMAR);
    }
  });
  it("el sitemap lista exactamente las rutas públicas", () => {
    const xml = readFileSync(dist + "sitemap.xml", "utf8");
    const locs = [...xml.matchAll(/<loc>([^<]+)<\/loc>/g)].map((m) => m[1] ?? "");
    expect(locs).toEqual(rutasPublicas().map((r) => O + r));
    expect(rutasPublicas()).toEqual(["/", ...servicios().map((s) => `/${s.slug}/`), "/estudio/", "/precios/",
      "/legal/terminos/", "/legal/privacidad/"]);
  });
  it("toda página publicada sin noindex está en el sitemap, y la 404 es noindex", () => {
    const publicas = new Set(rutasPublicas());
    for (const p of paginas(dist)) {
      const h = readFileSync(p, "utf8");
      if (/<meta name="robots" content="noindex"/.test(h)) continue;
      const ruta = "/" + p.slice(dist.length).replace(/index\.html$/, "");
      expect(publicas.has(ruta), ruta).toBe(true);
    }
    const nf = readFileSync(dist + "404.html", "utf8");
    expect(nf).toMatch(/<meta name="robots" content="noindex"/);
    expect(nf).not.toContain('rel="canonical"');
  });
  it("robots permite, excluye cotización y pago, y apunta al sitemap", () => {
    const lineas = readFileSync(dist + "robots.txt", "utf8").split("\n").map((l) => l.trim());
    for (const l of ["User-agent: *", "Allow: /", "Disallow: /cotizacion", "Disallow: /pago/", `Sitemap: ${O}/sitemap.xml`]) {
      expect(lineas).toContain(l);
    }
  });
  it("llms.txt resume servicios sin montos sin aprobar y trae las preguntas frecuentes", () => {
    const t = readFileSync(dist + "llms.txt", "utf8");
    expect(t).toContain(`- Landing: precio de lanzamiento por confirmar, 3 a 5 días hábiles. ${O}/landing/`);
    expect(t).not.toContain("$79.990");
    expect(t).toContain("## Preguntas frecuentes");
    expect(t).toContain("### ¿Los precios incluyen IVA?");
  });
  it("cada servicio trae Service, FAQPage y BreadcrumbList válidos y sin oferta mientras no se apruebe", () => {
    for (const s of servicios()) {
      const crudos = bloquesJsonLd(readFileSync(dist + `${s.slug}/index.html`, "utf8"));
      for (const c of crudos) expect(c, s.slug).not.toContain("<");
      const bloques = crudos.map((c) => JSON.parse(c) as Record<string, any>);
      const svc = bloques.find((b) => b["@type"] === "Service");
      expect(svc?.name, s.slug).toBe(s.nombre);
      expect(svc?.offers, s.slug).toBeUndefined();
      expect(bloques.some((b) => b["@type"] === "FAQPage"), s.slug).toBe(true);
      expect(bloques.some((b) => b["@type"] === "BreadcrumbList"), s.slug).toBe(true);
    }
  });
  it("el inicio declara la organización con Hefesto SpA y el servicio profesional en Chile", () => {
    const bloques = bloquesJsonLd(readFileSync(dist + "index.html", "utf8")).map((c) => JSON.parse(c) as Record<string, any>);
    expect(bloques.find((b) => b["@type"] === "Organization")?.parentOrganization?.name).toBe("Hefesto SpA");
    expect(bloques.find((b) => b["@type"] === "ProfessionalService")?.areaServed).toBe("CL");
  });
});
```

Nota: el test de Tarea 3 «el contenido principal no nombra a Hefesto» solo mira `<main>`; el JSON-LD va en
`<head>`.

**Verificación:**

```
bash $S/verificar.sh sitios-catalogo-y-paginas 4 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- jsonld'
bash $S/verificar.sh sitios-catalogo-y-paginas 4 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist -- seo'
bash $S/verificar.sh sitios-catalogo-y-paginas 4 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example" -print)"'
bash $S/verificar.sh sitios-catalogo-y-paginas 4 'rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-catalogo-y-paginas 4 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- jsonld'
bash $S/verificar.sh sitios-catalogo-y-paginas 4 '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist -- seo'
bash $S/verificar.sh sitios-catalogo-y-paginas 4 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-catalogo-y-paginas 4 '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-catalogo-y-paginas 4 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
```

→ los dos rojos fallan (no existen `jsonld.ts`, `rutas.ts` ni los archivos en `dist/`); los focales muestran
`5 passed` (`jsonld`, con `test`) y `11 passed` (`seo`, con `test:dist`); la suite completa, `test:dist` (el JSON-LD mete `schema.org` y el
`og:url` mete `sitios.next-ia.cl` en el HTML publicado, ambos en `HOSTS_PERMITIDOS`) y el typecheck terminan
en 0.

**Commit:** `git add -- astro-sitios/src/lib/jsonld.ts astro-sitios/src/lib/rutas.ts astro-sitios/src/lib/politicaRed.ts astro-sitios/src/layouts/Base.astro astro-sitios/src/pages astro-sitios/tests/jsonld.test.ts astro-sitios/tests/seo.dist.ts` y luego `git commit --only -m "…" -- astro-sitios/src/lib/jsonld.ts astro-sitios/src/lib/rutas.ts astro-sitios/src/lib/politicaRed.ts astro-sitios/src/layouts/Base.astro astro-sitios/src/pages astro-sitios/tests/jsonld.test.ts astro-sitios/tests/seo.dist.ts`.

## Tarea 5: puente contextual hacia Next-IA

**Archivos:** `astro-sitios/src/components/PuenteNextIa.astro` (nuevo) con prop
`contexto: "inicio" | "servicio" | "estudio"`. Reemplaza las tres `<section id="puente-next-ia"></section>`
vacías de la Tarea 3 (inicio, `[servicio].astro` entre `faq` y `cta`, y `estudio.astro`); el componente
renderiza él mismo `<section id="puente-next-ia" aria-labelledby="puente-next-ia-titulo">`. Textos exactos:

- inicio: título «¿Y lo que pasa después del formulario?» / texto «Responder consultas, agendar, ordenar
  pedidos o seguir a cada cliente se puede automatizar con agentes e integraciones. Eso lo hace Next-IA, sobre
  el mismo sitio que te entregamos.»
- servicio: «Cuando tu sitio esté andando, Next-IA puede atender y ordenar lo que llegue por él.»
- estudio: «¿Tu proyecto necesita agentes o automatización? Eso lo construye Next-IA.»

En inicio, el título va en `<h2 id="puente-next-ia-titulo">` y el texto en `<p>`. En servicio y estudio, la
frase única es el `<h2 id="puente-next-ia-titulo">` y no hay párrafo.

Enlace exacto: `<a href="https://next-ia.cl/">Conocer Next-IA</a>`, sin `target`, sin `rel="nofollow"`, sin
parámetros de seguimiento. Estilo: borde `--hf-ia`, texto `--hf-ia-strong`, foco del preámbulo; área táctil
≥ 44 px.

`docs/ESTADO.md`: reemplazar la viñeta que dejó el scaffold,
«- `astro-sitios/`: andamiaje listo (tokens, layout, cabecera, pie, política de red); páginas pendientes del plan `sitios-catalogo-y-paginas`.»,
por exactamente estas dos (sin tocar ninguna otra línea):

```
- `astro-sitios/`: inicio, 11 servicios, Estudio, Precios, legales (texto pendiente de abogado), 404, SEO (canonical, sitemap, robots, llms.txt, JSON-LD) y puente a Next-IA listos; galería, cotizador, contacto y dominio pendientes de sus planes. Precios publicados como «por confirmar» hasta que César los apruebe.
- `filament-admin/resources/catalog/sitios.json` + `App\Sitios\Catalogo\Catalogo`: catálogo único validado; aprobación de precios = JSON y `SITIOS_PRECIOS_APROBADOS`.
```

Si esa viñeta del scaffold no está, escribir `bloqueo.md` y agregar las dos líneas al final del archivo.

**Test (primero):** `astro-sitios/tests/puente.dist.ts` (lee `dist/`; corre con `test:dist`)

```ts
import { describe, expect, it } from "vitest";
import { readFileSync } from "node:fs";
import { servicios } from "../src/lib/catalogo";

const dist = new URL("../dist/", import.meta.url).pathname;
const tiene = (ruta: string) => readFileSync(dist + ruta, "utf8");
const rutas = ["index.html", "estudio/index.html", ...servicios().map((s) => `${s.slug}/index.html`)];

describe("puente hacia Next-IA", () => {
  it("aparece en inicio, en cada servicio y en Estudio, como enlace limpio", () => {
    for (const r of rutas) {
      const h = tiene(r);
      expect(h, r).toMatch(/<h2[^>]*id="puente-next-ia-titulo"[^>]*>\s*[^<\s]/);
      const etiquetas = [...h.matchAll(/<a\b[^>]*href="https:\/\/next-ia\.cl\/[^"]*"[^>]*>/g)].map((m) => m[0]);
      expect(etiquetas.length, r).toBeGreaterThan(0);
      for (const a of etiquetas) {
        expect(a, r).toContain('href="https://next-ia.cl/"');
        expect(a, r).not.toMatch(/nofollow/);
        expect(a, r).not.toMatch(/target=/);
      }
    }
  });
  it("usa el texto de su contexto", () => {
    expect(tiene("index.html")).toContain("¿Y lo que pasa después del formulario?");
    expect(tiene("estudio/index.html")).toContain("Eso lo construye Next-IA.");
    for (const s of servicios()) expect(tiene(`${s.slug}/index.html`), s.slug).toContain("Next-IA puede atender y ordenar lo que llegue por él.");
  });
  it("en cada servicio va entre las preguntas y la llamada a la acción", () => {
    for (const s of servicios()) {
      const h = tiene(`${s.slug}/index.html`);
      const faq = h.indexOf('id="faq"');
      const puente = h.indexOf("Conocer Next-IA");
      const cta = h.indexOf('id="cta"');
      expect(faq, s.slug).toBeGreaterThan(0);
      expect(faq < puente && puente < cta, s.slug).toBe(true);
    }
  });
});
```

**Verificación:**

```
bash $S/verificar.sh sitios-catalogo-y-paginas 5 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist -- puente'
bash $S/verificar.sh sitios-catalogo-y-paginas 5 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example" -print)"'
bash $S/verificar.sh sitios-catalogo-y-paginas 5 'rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-catalogo-y-paginas 5 '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist -- puente'
bash $S/verificar.sh sitios-catalogo-y-paginas 5 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-catalogo-y-paginas 5 '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-catalogo-y-paginas 5 'grep -qF "inicio, 11 servicios, Estudio, Precios" docs/ESTADO.md && ! grep -qF "páginas pendientes del plan" docs/ESTADO.md'
```

→ el rojo falla (el `dist/` de la Tarea 4 no tiene el enlace); el focal muestra `3 passed`; la suite completa,
`test:dist` y la comprobación de `docs/ESTADO.md` terminan en 0.

**Verificación en vivo de la UI** (`CLAUDE.md` §2 y §3; mismo bloque que el scaffold): con el build hecho,
`setsid npx --prefix astro-sitios astro preview --host 127.0.0.1 --port 4330 >/tmp/sitios-paginas-preview.log 2>&1 & echo $! >/tmp/sitios-paginas-preview.pid`
(en segundo plano, puerto propio distinto del 4329 del scaffold) y, si el constructor tiene navegador (MCP
`playwright` o `chrome-devtools`), capturas de `/`, `/landing/`, `/dominio/`, `/demo/`, `/estudio/`,
`/precios/` y `/404/` a 360 px y a 1280 px, guardadas en `.superpowers/minimax/sitios-catalogo-y-paginas/capturas/`
(no se commitean), y un recorrido con Tab por el hero (tickets), las tarjetas de servicios, un `<details>` de
FAQ (abre con Enter/Espacio), la tabla de Precios y «Conocer Next-IA»: foco visible en cada parada, nada
tapado por la cabecera, áreas táctiles de 44 px, un solo `<h1>` por página. Lo que no cumpla se corrige dentro
de la tarea (sin colores nuevos). Si no tiene navegador, lo escribe en `bloqueo.md` como «verificación en vivo
pendiente para el arquitecto»; nunca se da por cubierta en silencio. Al terminar,
`kill -- -"$(cat /tmp/sitios-paginas-preview.pid)"` (el grupo de ese PID; nunca `pkill -f`).

**Commit:** `git add -- astro-sitios/src/components/PuenteNextIa.astro astro-sitios/src/pages/index.astro "astro-sitios/src/pages/[servicio].astro" astro-sitios/src/pages/estudio.astro astro-sitios/tests/puente.dist.ts docs/ESTADO.md` y luego `git commit --only -m "…" -- astro-sitios/src/components/PuenteNextIa.astro astro-sitios/src/pages/index.astro "astro-sitios/src/pages/[servicio].astro" astro-sitios/src/pages/estudio.astro astro-sitios/tests/puente.dist.ts docs/ESTADO.md`.

## Verificación final

```
bash $S/verificar.sh sitios-catalogo-y-paginas final '~/bin/carga-segura pest -- bash -c "cd filament-admin && vendor/bin/pest"'
# Criterio heredado del scaffold: si .superpowers/minimax/sitios-astro-scaffold/bloqueo.md lista fallos previos de
# la suite de filament-admin, se acepta que fallen exactamente esos y ningún otro; el constructor copia la lista y
# la salida a bloqueo.md de este plan. Sin esa lista, la suite debe terminar en 0.
bash $S/verificar.sh sitios-catalogo-y-paginas final '~/bin/carga-segura stan -- composer --working-dir=filament-admin stan'
bash $S/verificar.sh sitios-catalogo-y-paginas final 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example" -print)"'
bash $S/verificar.sh sitios-catalogo-y-paginas final 'rm -rf astro-sitios/dist && ~/bin/carga-segura astro -- env -u PUBLIC_SITE_URL -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-catalogo-y-paginas final '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-catalogo-y-paginas final '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-catalogo-y-paginas final '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
bash $S/verificar.sh sitios-catalogo-y-paginas final 'node astro-sitios/scripts/sincronizar-catalogo.mjs --comprobar'
bash $S/verificar.sh sitios-catalogo-y-paginas final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-catalogo-y-paginas/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"'
bash $S/verificar.sh sitios-catalogo-y-paginas final 'I=$(cat .superpowers/minimax/sitios-catalogo-y-paginas/inicio.txt) && test -n "$I" && test -z "$(git diff --name-only "$I"..HEAD | grep -vE "^(astro-sitios/|filament-admin/resources/catalog/sitios\.json$|filament-admin/app/Sitios/|filament-admin/app/Providers/AppServiceProvider\.php$|filament-admin/tests/Feature/Sitios/|filament-admin/config/sitios\.php$|filament-admin/\.env\.example$|\.env\.example$|docs/ESTADO\.md$|\.superpowers/)")"'
bash $S/verificar.sh sitios-catalogo-y-paginas final 'red-team-fuzzer --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-catalogo-y-paginas/base.txt)" .'
bash $S/verificar.sh sitios-catalogo-y-paginas final 'universal-pattern-detector --with-semgrep --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-catalogo-y-paginas/base.txt)" .'
```

La comprobación de alcance parte de `inicio.txt` (HEAD al empezar la Tarea 1), no de la base sellada. Si
falla solo por archivos de commits de otros planes (`sitios-plantillas` o `sitios-contacto-seguro` pueden
commitear en paralelo), el constructor lista esos commits y archivos en `bloqueo.md` y no toca nada; si falla
por archivos de este plan fuera de la lista, es un error a corregir. La lista admite también los archivos que crea el scaffold
(`filament-admin/config/sitios.php`, `filament-admin/.env.example`, `.env.example`, además de `astro-sitios/`,
`filament-admin/tests/Feature/Sitios/` y `docs/ESTADO.md`). Los escáneres usan `--base` explícito porque el
repo no tiene remoto del que inferirla; analizan solo el diff. Un hallazgo que señale código de terceros va a
`bloqueo.md`, no se «corrige» tocando dependencias.

(El comando `node astro-sitios/scripts/sincronizar-catalogo.mjs --comprobar` corre desde la raíz: el script
resuelve sus rutas relativas a su propio archivo con `import.meta.url`, no al directorio actual.)

## Respuesta a la crítica

Ronda 1:

- **1 (precios sin aprobar):** aceptada. `aprobadoEnCatalogo()`/`precioAprobado()`, `MARCA_POR_CONFIRMAR` y `marcaPrecio` (Tarea 2); marca
  visible en servicios, inicio y Precios, y en la `meta description` (Tarea 3); sin `offers` en el JSON-LD y sin
  montos en `llms.txt` (Tarea 4), con caso aprobado en `jsonld.test.ts`. No hay decisión de César distinta de la
  spec §8.
- **2 (copy de `/estudio/`):** aceptada. Los textos exactos están pegados en `src/data/estudio.ts`, tomados de
  `hefesto-portal` `origin/develop` `a65ab18`, sin «Hefesto» (la etiqueta «Hefesto Estudio» se quitó). Se
  incluyen los 7 stacks que no son de IA (la spec §18 los agrupa como 6, «datos/pruebas»; en el portal son dos
  stacks separados y se respetan tal cual). `privacidad_nota` usa la fecha de la Ley 21.855, como pide la spec
  §18.
- **3 (preámbulo y marca):** aceptada en `## Precisiones a las reglas comunes`, punto 1 (`_comun.md` no se edita
  porque lo comparten otros planes).
- **4 (JSON-LD, robots, OG, GEO, FAQ en `llms.txt`):** aceptada salvo `og:image` 1200×630 generada en el build,
  que pasa a `## Fuera de alcance` (hace falta una dependencia de render de imágenes que el plan no nombra); por
  eso `twitter:card` es `summary` y no `summary_large_image`. `parentOrganization` = «Hefesto SpA» (spec §11),
  en `jsonld.ts`.
- **5 a 13, 15 a 20:** aceptadas tal cual (tests y reglas en las Tareas 1 a 5).
- **14 (canónica duplicada):** aceptada: la Tarea 4 reemplaza la línea existente; el test exige una sola.
- **21 (`_comentario` del catálogo):** el catálogo de la spec dice `express.json` y
  `2026-12-10-hefesto-express-design.md`. Este plan no lo corrige porque la copia es byte a byte y cambiar la
  spec es decisión del coordinador; queda como deuda en `## Fuera de alcance`. Ese texto no rompe ningún test
  (no tiene hosts ni está en un `.astro`).

Ronda 2 (todas aceptadas):

1. Sin vídeo (antimeta A4; el scaffold ya no copia vídeos). El hero usa el «ticket de taller» de la spec §5.1
   en HTML con datos del catálogo. El test del vídeo se reemplaza por uno de los tickets y el de enlaces internos
   recorre también `src=` y `poster=`. La decisión de un vídeo propio queda para César (Fuera de alcance).
2. `/legal/terminos/` y `/legal/privacidad/` entran al sitemap; test de que toda página sin `noindex` está en
   `rutasPublicas()` y de que la 404 es `noindex` sin canónica.
3. `test:dist` después de cada build (Tareas 3, 4, 5 y final).
4. Tests de plazo mínimo 0 y `monto_unitario` decimal: `19 passed`.
5. Test de campos publicados en `catalogo.test.ts`.
6. Forma exacta de `BreadcrumbList` y test con `toEqual`.
7. Regla doble también en Astro: `precioAprobado(aprobadoEnCatalogo(), PUBLIC_PRECIOS_APROBADOS)`, con test de la
   variable ausente; `astro-sitios/.env.example` documenta la variable. Se calcula en las páginas porque
   `src/lib/` no lee `import.meta.env` (el `tsc` de la Tarea 2 corre antes de que `astro check` genere tipos).
8. Línea `**Commit:**` con rutas exactas en cada tarea.
9. Comprobación de que no hay archivos `astro-sitios/.env*` (salvo `.env.example`) antes de cada build, sin
   leerlos; los builds también quitan `PUBLIC_PRECIOS_APROBADOS`.
10. `enlaceWhatsapp` exige `^\d{8,15}$` y `enlaceTelegram` `^[A-Za-z0-9_]{5,32}$`, con tests.
11. `docs/ESTADO.md` actualizado en la Tarea 5, con comprobación.
12. Argumentos de `enlaceWhatsapp` escritos completos en el hero y en el CTA.
13. «IVA incluido» solo con `monto > 0`; la demo no lo muestra y el test lo afirma.
14. `afterEach` borra los temporales; si la spec se mueve, `bloqueo.md`.

Ronda 3 (todas aceptadas):

1. `paginas`, `seo` y `puente` pasan a `*.dist.ts` y corren con `test:dist`; cada build parte de
   `rm -rf astro-sitios/dist`.
2. Verificación en vivo al cierre de la Tarea 5, como en el scaffold.
3. CTA de la demo a `/#contacto`, con test; la contradicción entre cotizador y contacto queda en Fuera de alcance.
4. `src/lib/contacto.ts` declarado única fuente; requisito de re-sellado de los otros dos planes.
5. Opción (a): título con « (precio por confirmar)» si no hay aprobación, con test.
6. Guarda `if (!site) throw` en los tres endpoints.
7. `catalogoRutaTemporal()` y `rmSync` en `finally`.

Ronda 4 (todas aceptadas):

1. `astro-sitios/.env.example` existe (scaffold): se agregan tres líneas al final; nota en Fuera de alcance.
2. `site` desde `PUBLIC_SITE_URL`; los builds agregan `-u PUBLIC_SITE_URL`.
3. `git add -- <rutas>` antes de cada `git commit --only`, con la comprobación de `git status`.
4. La comprobación de alcance admite los archivos del scaffold (la base sellada es anterior a él).
5. Los tests de precio y plazo miran su propia sección, con el desglose neto + IVA y el modo de pago
   (sin tests nuevos: `13 passed`).
6. Test del singleton: `20 passed`.
7. Escáneres con `--base` y regla de terceros.
8. Preview en segundo plano con `setsid`, puerto 4330, `kill` al grupo.
9. `clp` a mano y caso `9990`.
10. Conversión única del JSON con `as unknown as`, sin `any`.
11. `[PENDIENTE CÉSAR: número de WhatsApp y usuario de Telegram]` cuando no hay canales, con test.

## Fuera de alcance

- Las 301 en hefesto-studio.cl (las hace el plan del portal); aquí solo existen sus destinos.
- Galería de plantillas (`/plantillas/`, plan `sitios-plantillas`), cotizador (`/cotizar/`, plan
  `sitios-cotizador`), formulario de alcance (`#formulario-alcance`, plan `sitios-contacto-seguro`) y consulta
  de dominio (`#consulta-dominio`, plan `sitios-dominio`). Los enlaces a `/cotizar/` y `/plantillas/` dan 404
  hasta que esos planes se construyan; el test de enlaces internos los excluye explícitamente.
- Demo: `sitios-cotizador` dice que cotizar `demo` da 422 y `sitios-contacto-seguro` dice que la demo la
  resuelve el cotizador. Mientras el coordinador no re-selle esos dos planes con una sola respuesta, el CTA de
  `/demo/` lleva a `/#contacto`.
- `PUBLIC_WHATSAPP_NUMERO` y `PUBLIC_TELEGRAM_USUARIO` ya quedan en `astro-sitios/.env.example` con este plan;
  `sitios-contacto-seguro` (al que el scaffold se las asignaba) no debe volver a agregarlas.
- Re-sellado de `sitios-contacto-seguro` y `sitios-cotizador`: deben importar `src/lib/contacto.ts` (única
  fuente de los enlaces de WhatsApp y Telegram y de su validación) en vez de crear `canales.ts` propio.
- Vídeo o imagen del hero: la antimeta A4 prohíbe tomar los de Next-IA; uno propio lo decide César.
- `og:image` generada en el build (1200×630), `twitter:card=summary_large_image`, el contador de cupos de
  portafolio, las 6 miniaturas destacadas del inicio y el bloque «Google Maps» del inicio (spec §5.1): no hay
  datos en el catálogo para dibujarlos sin inventar.
- **Decisión de César antes de publicar (Ley 19.496, arts. 12 y 30):** mostrar los montos con la marca «por
  confirmar» (lo que hace este plan) u ocultarlos hasta aprobar. `llms.txt` y la `meta description` del inicio
  ya los omiten; las páginas y los títulos de servicio los muestran con la marca.
- Plan Cuidado: es una propuesta no aprobada (`plan_cuidado.propuesta`); no se publica.
- Texto legal definitivo, precios definitivos y aprobación de precios (César), cualquier archivo de
  `astro-front/`.
- Deuda: corregir en la spec el `_comentario` del catálogo y la referencia de la spec §8 a
  `2026-12-10-hefesto-express-catalogo.json`; después, `npm --prefix astro-sitios run catalogo:sincronizar` y la
  copia en `filament-admin`.

## Sellado forzado (César, 10-dic)

Ronda 5 de 5. Las 11 objeciones de la última crítica son menores (copy estructural, tests adicionales, nombres
de helpers, criterios de verificación) y se incorporaron en este cuerpo sin una sexta ronda de crítica:

1. Títulos del puente por contexto, con test (sin cambio de conteo).
2. Títulos `<h2>` exactos de cada sección (rótulos estructurales; no son afirmaciones sobre el negocio).
3. Test de un solo `<h1>` por página (`paginas`: 15 passed).
4. «Gestión: Neto … + IVA …» en `dominio` (`mas_costo`), con test.
5. `<caption>` y `scope="col"` en las tablas, con test.
6. Test de que solo `Base.astro` usa `set:html` (`jsonld`: 5 passed).
7. Alcance final desde `inicio.txt`, con salida a `bloqueo.md` si lo rompen commits de otros planes.
8. Criterio de la suite de Pest heredado del `bloqueo.md` del scaffold.
9. Meta description del inicio sin montos sin aprobar, con test (`seo`: 11 passed); decisión de mostrar u
   ocultar montos anotada para César.
10. Test de `og:description` y `og:type`.
11. `namespace` propio en `CatalogoTest.php`.

Ninguna quedó sin resolver; lo que no tuvo revisión independiente es la redacción de estas correcciones.

PLAN_LISTO
