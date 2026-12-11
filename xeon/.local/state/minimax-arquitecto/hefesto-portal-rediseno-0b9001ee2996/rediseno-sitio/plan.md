# Plan: rediseño del sitio público (productos, ARCOP, camino a producción)

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-rediseno` · rama `feature/rediseno-sitio`.
Spec: `docs/superpowers/specs/2026-11-29-rediseno-sitio-design.md` (léela antes de empezar).
Reglas que mandan: `.ai/rules/sitio-publico.md` y la skill `blade-livewire-design`.

Reglas de trabajo para quien construye:
- Commits locales por tarea, mensaje en español con el porqué, **sin ninguna atribución a IA**, siempre con
  `git commit --only -- <rutas>`. No hacer push, PR ni merge.
- No instalar ni actualizar dependencias (`composer`, `npm install`): `vendor/` y `node_modules/` ya están.
- No leer `.env`. No tocar nada fuera de este worktree (ni la skill del arquitecto ni sus scripts).
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`; puede tardar en arrancar porque hace fila.
- El contenedor `app` del stack no está corriendo: **no uses `make test` ni `tools/dev/test-aislado.sh`**. Los tests se
  corren con `~/.local/state/portal-rediseno/pest.sh [args de pest]` (Pest en el host con base propia).

## Diagnóstico

- La portada es `resources/views/sitio/portada.blade.php:8-17`: diez `@include('sitio.partials.*')`, uno por sección.
- Textos en `lang/es/sitio.php` y `lang/en/sitio.php`, con las mismas claves (`tests/Feature/Sitio/SitioStudioTest.php:181-198`).
- La entrada por scroll deja atenuado todo lo que aún no entra al visor: `.reveal` usa `animation-timeline: view()`
  (`resources/css/sitio/studio.css:1462-1469`) con un keyframe que parte de `opacity: 0.2`
  (`resources/css/sitio/studio.css:1501-1504`). Medido: 31 de 31 `.reveal` atenuados sin recorrer la página.
- Las etiquetas numeradas de sección están escritas a mano y se repiten por prefijo: «04» en
  `resources/views/sitio/partials/experience.blade.php:11`, «04.1» y «04.2» en
  `resources/views/sitio/partials/integrations.blade.php:10` y `:49`, «06» en
  `resources/views/sitio/partials/faq.blade.php:15`.
- La cabecera arma sus enlaces en `resources/views/components/sitio/cabecera.blade.php:22-27`.
- Las llamadas a la acción usan `<x-sitio.consulta>` (`resources/views/components/sitio/consulta.blade.php:17`), que
  recibe `:abierto="$registroAbierto"` (lo entrega `app/Http/Controllers/Sitio/PortadaController.php:31`).
- `config/sitio.php:60` tiene la clave `portada`; ahí al lado va la nueva `productos`.
- El sitio no menciona ninguno de los sistemas que Hefesto ya construyó, ni el camino de requerimientos a producción, ni
  el panel ARCOP.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son tres parciales Blade nuevos con textos de `lang`, un mapa en
  `config` y un cambio de keyframe; no hay variantes de comportamiento ni acoplamiento que un patrón resuelva.

## Tarea 1: entradas por scroll sin atenuar y test de aceptación

Archivos: `tests/Feature/Sitio/SitioRedisenoTest.php` (nuevo), `resources/css/sitio/studio.css`,
`e2e/tests/sitio.spec.ts` (solo el comentario de `recorrer`), `.ai/rules/sitio-publico.md` (la frase «tras recorrer la
página: las entradas por scroll dejan opacidad parcial»).

1. Crea `tests/Feature/Sitio/SitioRedisenoTest.php` **exactamente** con este contenido (cubre todas las tareas; no lo
   cambies después salvo re-plan):

```php
<?php

use App\Registry\FakeRegistryReader;
use App\Registry\RegistryReader;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\File;
use Livewire\Livewire;

/**
 * Rediseño del sitio (2026-11-29): lo que Hefesto ya construye, dicho sin inflar.
 *  - productos reales con su estado en TEXTO (no solo color), tomado de config,
 *  - el camino de la idea a producción, sin cifras ni promesas,
 *  - ARCOP / Ley 21.719 como oferta destacada, sin prometer cumplimiento,
 *  - nada se ve atenuado por estar fuera del visor.
 */
uses(RefreshDatabase::class);

const PRODUCTOS_DEL_SITIO = ['calify', 'ordenia', 'recordatorios', 'signudoc', 'arcop', 'pos', 'cotizador', 'leadfinder'];
const ESTADOS_DE_PRODUCTO = ['produccion', 'piloto', 'desarrollo'];

beforeEach(function () {
    Livewire::flushState();
    $this->app->instance(RegistryReader::class, new FakeRegistryReader(planes: [[
        'plan_uuid' => '7b000000-0000-4000-8000-000000000001',
        'code' => 'basico',
        'name' => 'Básico',
        'tier' => 'basico',
        'price_monthly' => 31337,
        'currency' => 'CLP',
        'trial_days' => 30,
        'features' => ['odoo_users' => 3, 'chatwoot' => false],
    ]]));
});

/** El HTML de una sección de la portada, desde su <section id="…"> hasta su cierre. */
function seccionDelSitio(string $html, string $id): string
{
    $inicio = strpos($html, '<section id="'.$id.'"');
    expect($inicio)->not->toBeFalse();
    $fin = strpos($html, '</section>', (int) $inicio);
    expect($fin)->not->toBeFalse();

    return substr($html, (int) $inicio, (int) $fin - (int) $inicio);
}

it('la entrada por scroll no atenúa: el keyframe solo desplaza', function () {
    $css = File::get(resource_path('css/sitio/studio.css'));

    expect(preg_match('/@keyframes hs-aparecer\s*\{(.*?)\n    \}/s', $css, $m))->toBe(1)
        ->and($m[1])->not->toContain('opacity')
        ->and($m[1])->toContain('translateY');
});

it('la configuración declara los ocho productos, cada uno con un estado válido', function () {
    $productos = (array) config('sitio.productos');

    expect(array_keys($productos))->toBe(PRODUCTOS_DEL_SITIO);
    foreach ($productos as $estado) {
        expect($estado)->toBeIn(ESTADOS_DE_PRODUCTO);
    }
});

it('la portada muestra los ocho productos con su estado escrito', function () {
    $html = (string) $this->get('/')->assertOk()->getContent();
    $seccion = seccionDelSitio($html, 'productos');

    expect(substr_count($seccion, 'data-producto="'))->toBe(8)
        ->and(substr_count($seccion, e(__('sitio.productos.estado_prefijo'))))->toBeGreaterThanOrEqual(8);

    foreach ((array) config('sitio.productos') as $clave => $estado) {
        expect($seccion)->toMatch('/<li[^>]*data-producto="'.$clave.'"[^>]*data-estado="'.$estado.'"/')
            ->and($seccion)->toContain(e(__('sitio.productos.items.'.$clave.'.nombre')))
            ->and($seccion)->toContain(e(__('sitio.productos.estados.'.$estado)));
    }
});

it('el estado de un producto sale de la configuración, y uno desconocido cae al más conservador', function () {
    config()->set('sitio.productos.calify', 'produccion');
    config()->set('sitio.productos.pos', 'inventado');

    $seccion = seccionDelSitio((string) $this->get('/')->getContent(), 'productos');

    expect($seccion)->toMatch('/<li[^>]*data-producto="calify"[^>]*data-estado="produccion"/')
        ->and($seccion)->toMatch('/<li[^>]*data-producto="pos"[^>]*data-estado="desarrollo"/')
        ->and($seccion)->not->toContain('inventado');
});

it('ARCOP es una oferta destacada que no promete cumplimiento', function () {
    $seccion = seccionDelSitio((string) $this->get('/')->getContent(), 'arcop');

    expect($seccion)->toContain('Ley N° 21.719')
        ->and($seccion)->toContain('1 de diciembre de 2026')
        ->and($seccion)->toContain('href="'.route('sitio.legal.privacidad', [], false).'"')
        ->and($seccion)->toContain(e(__('sitio.arcop.nota')))
        ->and($seccion)->toContain('data-consulta-cerrada')
        ->and($seccion)->not->toMatch('/garantizamos|certificamos|te deja en regla|cumplimiento garantizado|cumplimiento asegurado/iu');

    expect(__('sitio.arcop.nota'))->toMatch('/no (certifica|garantiza)/iu');
});

it('con los textos legales aprobados, ARCOP enlaza al pedido real del Estudio', function () {
    aprobarTextosLegales();

    $seccion = seccionDelSitio((string) $this->get('/')->getContent(), 'arcop');

    expect($seccion)->not->toContain('data-consulta-cerrada')
        ->and($seccion)->toContain('href="'.route('app.estudio.nuevo', [], false));
});

it('el camino de la idea a producción tiene tres etapas, siete piezas y ninguna cifra ni promesa', function () {
    $seccion = seccionDelSitio((string) $this->get('/')->getContent(), 'camino');

    expect(substr_count($seccion, 'data-etapa'))->toBe(3)
        ->and(substr_count($seccion, 'data-pieza'))->toBe(7)
        ->and($seccion)->toContain('<ol')
        ->and(strip_tags($seccion))->not->toMatch('/\d+\s?%|\d+\s?x\b|garantiz|sin errores|100\s?%/iu');
});

it('las secciones nuevas van en su lugar', function () {
    $html = (string) $this->get('/')->getContent();
    $pos = fn (string $id): int => (int) strpos($html, '<section id="'.$id.'"');

    expect($pos('plataforma'))->toBeLessThan($pos('productos'))
        ->and($pos('productos'))->toBeLessThan($pos('arcop'))
        ->and($pos('arcop'))->toBeLessThan($pos('proyectos'))
        ->and($pos('proceso'))->toBeLessThan($pos('camino'))
        ->and($pos('camino'))->toBeLessThan($pos('experiencia'));
});

it('las etiquetas numeradas de sección son correlativas y no se repiten', function () {
    $html = (string) $this->get('/')->getContent();

    preg_match_all('/<div class="section-label mono"><span>([^<]+)<\/span>/', $html, $m);
    $esperadas = array_map(fn (int $i): string => str_pad((string) $i, 2, '0', STR_PAD_LEFT), range(1, count($m[1])));

    expect(count($m[1]))->toBeGreaterThanOrEqual(12)
        ->and($m[1])->toBe($esperadas);
});

it('la cabecera enlaza a Productos en los dos idiomas', function () {
    expect((string) $this->get('/')->getContent())->toContain('href="/#productos"')
        ->and((string) $this->get('/en')->getContent())->toContain('href="/en#productos"');
});

it('en inglés las secciones nuevas salen traducidas', function () {
    $html = (string) $this->get('/en')->assertOk()->getContent();
    $seccion = seccionDelSitio($html, 'productos');

    expect($seccion)->toContain(e(trans('sitio.productos.estados.piloto', [], 'en')))
        ->and($seccion)->not->toContain(e(trans('sitio.productos.estado_prefijo', [], 'es')))
        ->and(trans('sitio.productos.titulo_1', [], 'en'))->not->toBe(trans('sitio.productos.titulo_1', [], 'es'))
        ->and(trans('sitio.arcop.nota', [], 'en'))->not->toBe(trans('sitio.arcop.nota', [], 'es'))
        ->and(trans('sitio.camino.titulo_1', [], 'en'))->not->toBe(trans('sitio.camino.titulo_1', [], 'es'));
});

it('los textos del sitio no nombran a KraftDo', function () {
    expect(File::get(lang_path('es/sitio.php')))->not->toContain('KraftDo')
        ->and(File::get(lang_path('en/sitio.php')))->not->toContain('KraftDo');
});
```

2. Regístralo en rojo:
   `bash $S/verificar.sh rediseno-sitio 1 --rojo '~/bin/carga-segura portal-rediseno-pest -- ~/.local/state/portal-rediseno/pest.sh tests/Feature/Sitio/SitioRedisenoTest.php'`
   (`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`).
3. En `resources/css/sitio/studio.css`, el keyframe queda **exactamente** así (misma sangría de cuatro espacios):

```css
    @keyframes hs-aparecer {
        from { transform: translateY(32px); }
        to { transform: translateY(0); }
    }
```

   Actualiza el comentario del encabezado del archivo si menciona opacidad, el comentario de `recorrer()` en
   `e2e/tests/sitio.spec.ts` (ya no hay opacidad parcial; se sigue recorriendo para que las entradas terminen de
   desplazarse) y la frase equivalente de `.ai/rules/sitio-publico.md`.

Verificación:
`bash $S/verificar.sh rediseno-sitio 1 '~/bin/carga-segura portal-rediseno-pest -- ~/.local/state/portal-rediseno/pest.sh tests/Feature/Sitio/SitioRedisenoTest.php --filter="no atenúa"'`
→ 1 test pasa.

Criterios: el keyframe no contiene `opacity`; ningún otro `@keyframes` cambia.

## Tarea 2: sección Productos y enlace en la cabecera

Archivos: `config/sitio.php`, `lang/es/sitio.php`, `lang/en/sitio.php`,
`resources/views/sitio/partials/products.blade.php` (nuevo), `resources/views/sitio/portada.blade.php`,
`resources/views/components/sitio/cabecera.blade.php`, `resources/css/sitio/studio.css`.

1. `config/sitio.php`, junto a `portada`, con un comentario que diga que el estado es una afirmación pública y que solo se
   sube a `produccion` con un despliegue verificado:

```php
    'productos' => [
        'calify' => 'desarrollo',
        'ordenia' => 'piloto',
        'recordatorios' => 'desarrollo',
        'signudoc' => 'piloto',
        'arcop' => 'piloto',
        'pos' => 'piloto',
        'cotizador' => 'desarrollo',
        'leadfinder' => 'piloto',
    ],
```

2. `lang/es/sitio.php`: agrega `nav.productos => 'Productos'` y el bloque (textos exactos):

```php
    'productos' => [
        'etiqueta' => 'Lo que ya construimos',
        'titulo_1' => 'Sistemas reales.',
        'titulo_2' => 'Cada uno en su etapa.',
        'bajada' => 'Estos son los sistemas en los que trabaja Hefesto hoy. Junto a cada uno va su estado, sin adornos.',
        'estado_prefijo' => 'Estado:',
        'estados' => [
            'produccion' => 'En producción',
            'piloto' => 'Piloto',
            'desarrollo' => 'En desarrollo',
        ],
        'nota' => '«Piloto» es en uso con un primer grupo acotado. «En desarrollo» todavía no está abierto al público.',
        'items' => [
            'calify' => ['nombre' => 'Calify', 'rubro' => 'Bienestar personal', 'texto' => 'Aplicación instalable para registrar hábitos, guardar un álbum cifrado y acompañar pausas de respiración. No es un sistema clínico.'],
            'ordenia' => ['nombre' => 'Ordenia', 'rubro' => 'Organización diaria', 'texto' => 'Notas, tareas, eventos y compras en un mismo panel. También se pueden anotar por WhatsApp.'],
            'recordatorios' => ['nombre' => 'Recordatorios', 'rubro' => 'Obligaciones periódicas', 'texto' => 'Avisa con anticipación cuándo vence una obligación: contribuciones, permiso de circulación, SOAP o patente. No es un servicio del Estado.'],
            'signudoc' => ['nombre' => 'Signudoc', 'rubro' => 'Firma de documentos', 'texto' => 'Envía un documento a firmar y conserva la copia sellada con su certificado de auditoría. Basado en SignuDoc, de código abierto.'],
            'arcop' => ['nombre' => 'Panel ARCOP', 'rubro' => 'Ley N° 21.719', 'texto' => 'Recibe las solicitudes de derechos de las personas sobre sus datos y permite resolverlas con fundamento y registro.'],
            'pos' => ['nombre' => 'POS', 'rubro' => 'Comercio', 'texto' => 'Punto de venta para almacenes, con productos, caja e inventario sincronizados con Odoo.'],
            'cotizador' => ['nombre' => 'Cotizador', 'rubro' => 'Proyectos a medida', 'texto' => 'Arma una cotización con alcance y precio antes de empezar un proyecto.'],
            'leadfinder' => ['nombre' => 'Public Lead Finder', 'rubro' => 'Prospección', 'texto' => 'Encuentra negocios y reúne sus datos comerciales publicados, cada dato con su fuente.'],
        ],
    ],
```

   `lang/en/sitio.php`: las mismas claves, traducidas (nombres de producto sin traducir; `estado_prefijo` = `Status:`;
   estados `In production`, `Pilot`, `In development`).

3. `resources/views/sitio/partials/products.blade.php`: `<section id="productos" class="section-space products-section"
   aria-labelledby="productos-titulo">` con la misma estructura que las demás (`.wrap`, `.section-label mono` con dos
   `<span>`, `.plans-heading` con `<h2 id="productos-titulo" class="section-title">` y la bajada). Luego
   `<ul class="product-grid">` recorriendo `config('sitio.productos')`. Cada tarjeta es exactamente
   `<li class="product-card reveal" data-producto="{clave}" data-estado="{estado}">` (en ese orden de atributos) con:
   el rubro (`<p class="mono">`), `<h3>` con el nombre, `<p>` con el texto y
   `<p class="product-status"><span aria-hidden="true">{signo}</span> {estado_prefijo} {etiqueta del estado}</p>`.
   - Un estado que no sea uno de los tres se trata como `desarrollo` (el más conservador) y el valor desconocido no se
     imprime en ningún lado.
   - Signo distinto por estado (por ejemplo `●` producción, `◐` piloto, `○` desarrollo): el estado no depende del color.
   - Al final, `<p class="inline-note">` con `sitio.productos.nota`.
4. `portada.blade.php`: `@include('sitio.partials.products')` justo después de `platform`.
5. `cabecera.blade.php`: en `$enlaces`, después de `estudio`, `'productos' => [$ruta('portada').'#productos', __('sitio.nav.productos')]`.
   Comprueba a 1440 px que la navegación de escritorio no se desborda con el enlace nuevo.
6. `studio.css`: `.product-grid` (grid de 4 columnas en escritorio, 2 en tablet, 1 en móvil), `.product-card` y
   `.product-status`, con el mismo lenguaje de `.stack-card` (borde `--hs-linea`, radio 8 px, fondo `--hs-panel`).
   Solo tokens `--hs-*`; texto del estado en `--hs-tinta` o `--hs-atenuado` (ambos ya miden ≥ 4,5:1 sobre panel).
   Ningún hex.

Verificación:
`bash $S/verificar.sh rediseno-sitio 2 '~/bin/carga-segura portal-rediseno-pest -- ~/.local/state/portal-rediseno/pest.sh tests/Feature/Sitio --filter="productos|Productos|configuración declara|estado de un producto|KraftDo|mismas claves"'`
→ todos pasan.

Criterios: 8 tarjetas; estado escrito en cada una; `lang/es` y `lang/en` con las mismas claves; sin `<form>`, sin
JavaScript nuevo.

## Tarea 3: ARCOP / Ley 21.719 como oferta destacada

Archivos: `lang/es/sitio.php`, `lang/en/sitio.php`, `resources/views/sitio/partials/arcop.blade.php` (nuevo),
`resources/views/sitio/portada.blade.php`, `resources/css/sitio/studio.css`.

1. `lang/es/sitio.php` (textos exactos; en inglés, las mismas claves traducidas, conservando «Ley N° 21.719» como
   `Law No. 21,719` y la fecha `December 1, 2026`):

```php
    'arcop' => [
        'etiqueta' => 'Protección de datos personales',
        'titulo_1' => 'Cuando alguien pregunta por sus datos,',
        'titulo_2' => 'tener cómo responder.',
        'texto' => 'La Ley N° 21.719 rige desde el 1 de diciembre de 2026 y da a las personas derecho a acceder, rectificar, suprimir, oponerse y pedir la portabilidad de sus datos. El Panel ARCOP ordena ese trabajo dentro de tu sistema.',
        'puntos' => [
            ['Recibir la solicitud', 'Un canal propio para que las personas ejerzan sus derechos, sin depender de un correo suelto.'],
            ['Verificar a quien pide', 'Comprobación de identidad antes de entregar o cambiar un dato.'],
            ['Responder con fundamento', 'Cada resolución queda con su motivo y su fecha, dentro del plazo que definas.'],
            ['Dejar registro', 'Trazabilidad de quién hizo qué, para poder demostrarlo después.'],
        ],
        'privacidad_enlace' => 'Leer la política de privacidad',
        'cta' => 'Quiero evaluar el Panel ARCOP',
        'nota' => 'Es una herramienta técnica en etapa piloto. Cumplir la ley depende también de decisiones legales y organizativas de cada empresa: Hefesto no certifica ni garantiza el cumplimiento.',
    ],
```

2. `arcop.blade.php`: `<section id="arcop" class="section-space arcop-section" aria-labelledby="arcop-titulo">`, con
   `.section-label mono`, `<h2 id="arcop-titulo" class="section-title">`, el texto, `<ul class="arcop-points">` con los
   cuatro puntos (`<h3>` + `<p>`), el enlace a `route('sitio.legal.privacidad', [], false)` con `hreflang="es"` (como en
   `experience.blade.php:68`), `<x-sitio.consulta :abierto="$registroAbierto" :texto="__('sitio.arcop.cta')" />` y la nota
   en `<p class="inline-note">`.
3. `portada.blade.php`: `@include('sitio.partials.arcop')` justo después de `products`.
4. `studio.css`: `.arcop-section` destacada con `--hs-tarjeta-destacada` y borde `--hs-linea`; `.arcop-points` en dos
   columnas (una en móvil). Solo tokens.

Verificación:
`bash $S/verificar.sh rediseno-sitio 3 '~/bin/carga-segura portal-rediseno-pest -- ~/.local/state/portal-rediseno/pest.sh tests/Feature/Sitio --filter="ARCOP|candado L19|textos aprobados|no hay formularios|mismas claves"'`
→ todos pasan.

Criterios: ninguna frase promete cumplimiento; con el candado L19 cerrado sale el aviso y no un enlace.

## Tarea 4: «De la idea a producción», orden y numeración

Archivos: `lang/es/sitio.php`, `lang/en/sitio.php`, `resources/views/sitio/partials/path.blade.php` (nuevo),
`resources/views/sitio/portada.blade.php`, todos los parciales con `section-label` (y `components/sitio/planes.blade.php`
si la lleva), `resources/css/sitio/studio.css`.

1. `lang/es/sitio.php` (textos exactos; en inglés, las mismas claves traducidas):

```php
    'camino' => [
        'etiqueta' => 'De la idea a producción',
        'titulo_1' => 'Un camino con etapas.',
        'titulo_2' => 'Cada una se puede revisar.',
        'bajada' => 'Así pasa una idea a ser un sistema en uso. No empezamos la etapa siguiente sin cerrar la anterior contigo.',
        'etapas' => [
            ['Requerimientos', 'Escribimos qué se va a construir, para quién y con qué reglas. Lo validas antes de que se programe algo.'],
            ['MVP', 'Una primera versión con lo esencial, en un entorno de prueba, para usarla y corregir el rumbo a tiempo.'],
            ['Graduación a producción', 'El sistema pasa a operar con tus datos reales, con respaldo, monitoreo y su dominio.'],
        ],
        'existe_titulo' => 'Lo que ya existe para sostenerlo',
        'existe' => [
            ['Plantilla de sistemas', 'Cada sistema nace de una base común, con estructura y prácticas de seguridad ya resueltas.'],
            ['Studio', 'Un espacio para armar y revisar el MVP antes de llevarlo a producción.'],
            ['CI/CD propio', 'Pruebas e integración automáticas en infraestructura propia antes de publicar un cambio.'],
            ['Revisiones de seguridad automáticas', 'Escáneres que revisan dependencias y código en cada cambio. Ayudan a encontrar problemas; no reemplazan una auditoría.'],
            ['Accesibilidad', 'Interfaces trabajadas con referencia a WCAG 2.2 AA: contraste, teclado y lectores de pantalla.'],
            ['Respaldos cifrados', 'Copias cifradas de los datos, con procedimiento de restauración.'],
            ['Monitoreo', 'Disponibilidad y errores bajo observación, para enterarnos antes que tú.'],
        ],
        'nota' => 'Qué piezas aplican y en qué plazo depende del alcance de cada proyecto y se define en la cotización.',
    ],
```

2. `path.blade.php`: `<section id="camino" class="section-space path-section" aria-labelledby="camino-titulo">`;
   `<ol class="path-steps">` con tres `<li data-etapa>` (número decorativo `aria-hidden`, `<h3>`, `<p>`);
   `<h3>` con `existe_titulo` y `<ul class="path-existing">` con siete `<li data-pieza>` (`<h4>` + `<p>`);
   la nota en `<p class="inline-note">`. Sin cifras.
3. `portada.blade.php`: `@include('sitio.partials.path')` justo después de `process`. Orden final de la portada:
   hero, platform, products, arcop, projects, studio, process, path, experience, integrations (que incluye novedades),
   plans, faq, contact.
4. Renumera el primer `<span>` de cada `.section-label` para que, en el HTML final de la portada, sean `01`, `02`, `03`…
   correlativos en orden de aparición, de dos dígitos, sin puntos ni repetidos. No cambies la estructura
   `<div class="section-label mono"><span>NN</span><span>…</span></div>`. Revisa que `/plataforma`, `/estudio` y
   `/precios` no muestren una numeración rota si reutilizan algún parcial.
5. `studio.css`: `.path-steps` (tres columnas en escritorio, una en móvil), `.path-existing` (grid `auto-fill` con mínimo
   260 px). Solo tokens.
6. `npm run build` (por `carga-segura`) y commit.

Verificación:
`bash $S/verificar.sh rediseno-sitio 4 '~/bin/carga-segura portal-rediseno-pest -- ~/.local/state/portal-rediseno/pest.sh tests/Feature/Sitio'`
→ toda la carpeta en verde (los tests anteriores del sitio incluidos).

Verificación final (todas por `verificar.sh rediseno-sitio final '<comando>'`):
- `~/bin/carga-segura portal-rediseno-pest -- ~/.local/state/portal-rediseno/pest.sh tests/Feature/Sitio` → verde.
- `~/bin/carga-segura portal-rediseno-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores.
- `./vendor/bin/pint --dirty` → sin cambios pendientes (si formatea algo, se commitea).
- `~/bin/carga-segura portal-rediseno-build -- npm run build` → compila.
- `~/bin/carga-segura portal-rediseno-fuzz -- red-team-fuzzer .` y
  `~/bin/carga-segura portal-rediseno-upd -- universal-pattern-detector --with-semgrep .` → salida 0.

Criterios: tres etapas, siete piezas, ninguna cifra; numeración correlativa; un solo `<h1>`; `lang/es` y `lang/en` con
las mismas claves; la política de contenido y el ETag de la portada sin cambios.

## Fuera de alcance

- `hefesto-studio-docker` (el sitio hoy publicado) y cualquier otro repo.
- La mención de KraftDo en `config/asistente/faq.yml`, `resources/asistente/sistema.md` y los borradores legales: es una
  pregunta abierta para César, no se toca.
- Planes, precios, registro, textos legales, rutas, sitemap, JavaScript del sitio, dependencias.
- Push, PR, merge y despliegue. Las capturas y la medición de contraste en el navegador las hace el arquitecto.

PLAN_LISTO
