# inv-landing: portada pública de inventario según el diseño aprobado, con muni-ui 0.24

## Diagnóstico
- César aprobó el diseño del 4-dic (artifact «Inventario Graneros — landing pública (propuesta)»): barra con franja e
  escudo, hero con etiqueta QR ilustrativa, «Qué permite hacer» (6 tarjetas), «Cómo funciona» (3 pasos), bloque de
  acceso para el personal y pie con el aviso de la Ley 21.719. Escritorio y móvil, claro y oscuro.
- Hoy la portada (`resources/views/sitio/portada.blade.php`) muestra los textos de ejemplo del scaffold:
  `config/sitio.php:56-66` (`claim` «Trámites y consultas en línea, sin vueltas», servicios «Servicio 1/2/3»). En
  producción no hay ninguna variable `SITIO_*` definida, así que eso es lo que se ve.
- `composer.json:28` pide `muni-graneros/laravel-muni-ui` `^0.23.1` (lock v0.23.1). v0.24.0 no cambia componentes
  ni CSS respecto de 0.23.1 (solo ARCOP).
- El kit trae `x-muni::gob-stripe` (franja de 7 colores) y `x-muni::gob-escudo` (escudo oficial). `x-muni::gob-footer`
  NO sirve: sus props por defecto son datos reales (`Av. Bernardo O'Higgins 630…`, `+56 72 249 1000`,
  `contacto@municipalidadgraneros.cl`) y pinta enlaces `#`. César pidió expresamente que el contacto salga de la
  configuración y que esos defaults no se filtren. El pie queda en `x-sitio.pie`.
- Tipografía: la que define muni-ui, `--muni-font-sans: 'DM Sans'` (`resources/css/muni-ui.css:143`, tema claro por
  defecto). Si el kit no trae el archivo de la fuente, se autoaloja (la CSP de la landing no deja cargar Google Fonts).

## Datos de cliente: no

## Patrones de diseño (Refactoring Guru)
**No**: es maquetación Blade y configuración; los textos siguen saliendo de `config/sitio.php`, como hoy.

## Reglas del constructor
- Worktree `/home/cesar/ai-worktrees/inv-landing`, rama `feature/dev-2a-landing-muni-ui` (desde develop).
- Composer SOLO con el phar 2.11.3: `php /home/cesar/ai-worktrees/_planes/composer-2.11.3/composer.phar require
  muni-graneros/laravel-muni-ui:^0.24 --no-scripts -W` vía `~/bin/carga-segura inv-landing -- …`, y que el diff de
  `composer.lock` toque solo ese paquete (si arrastra otros, `--with` contra el lock actual o reportarlo en bloqueo.md).
  `npm ci` y `npm run build` solo vía `carga-segura`, uno a la vez.
- Prohibido: Docker, `CARGA_MAX*`, push, `claude-arquitecto.sh`, leer `.env`, editar `verificacion.txt` o el plan, y
  tocar el panel, `/consola`, `/terreno`, `.github/` o `desplegar.yml`.
- Nada de Vue, jQuery ni React en la landing; Alpine solo si hiciera falta (no hace falta). Sin estilos ni scripts en
  línea si la CSP de la landing los prohíbe (`tests/Feature/Sitio/PoliticaDeContenidoDeLaLandingTest.php` manda).
- Commits por tarea en español con el porqué, sin atribución a IA, `git -c core.fsmonitor=false commit --only -m '…' -- <rutas>`.
- Tests con `/home/cesar/ai-worktrees/.herramientas/inv-landing-pest.sh <args>` vía `~/bin/carga-segura inv-landing -- …`.

## Tarea 1: contenido y estructura de la portada
Archivos: `config/sitio.php` (bloque `portada`), `resources/views/sitio/portada.blade.php`,
`resources/views/components/sitio/{cabecera,pie}.blade.php`, `resources/css/sitio.css`, `composer.json`, `composer.lock`.
Contenido exacto (en `config/sitio.php`, no en la vista):
- `claim`: «Cada bien municipal, con su lugar y su responsable.»
- `bajada`: «Registro, etiquetado y auditoría de los bienes de la Municipalidad de Graneros, con historial de cada
  traslado y respaldo listo para Administración y Finanzas.»
- `antetitulo`: «Sistema interno municipal». `cta.texto`: «Ingresar al sistema».
- `servicios` (6, `titulo` / `descripcion`):
  1. «Registrar y etiquetar» / «Alta de cada bien con código único y etiqueta QR para identificarlo en segundos.»
  2. «Auditar en terreno» / «Recorrer dependencias con el teléfono y verificar bienes, aun sin señal: se sincroniza al volver.»
  3. «Actas de cargo» / «Generar el acta que deja cada bien a cargo de su responsable.»
  4. «Traslados con historial» / «Cada cambio de ubicación o responsable queda registrado y no se puede borrar.»
  5. «Lectura de placas» / «Leer la placa o el número de serie con la cámara y contrastarlo con el registro.»
  6. «Respaldo para Finanzas» / «Exportar el inventario en el formato que pide Administración y Finanzas.»
- `pasos` (3, `titulo` / `descripcion`): «Se registra y etiqueta» / «Cada bien recibe un código único y su etiqueta con
  QR.»; «Se asigna con acta de cargo» / «Queda en una dependencia, a cargo de una persona responsable.»; «Se verifica
  en terreno» / «Las auditorías recorren las dependencias y dejan constancia de lo encontrado.»
- `acceso`: título «Acceso para el personal municipal», texto «El sistema es de uso interno. Si necesitas una cuenta,
  pídela a Informática.», botón «Ingresar».
Estructura (en este orden, como el diseño): enlace «Saltar al contenido» → `x-muni::gob-stripe` → cabecera (escudo
`x-muni::gob-escudo`, «I. Municipalidad de Graneros», nombre del sistema, nav con anclas «Qué permite» `#que` y «Cómo
funciona» `#como`, botón «Ingresar» a la ruta de `config('sitio.ingreso')`) → `<main id="contenido">` con: hero (h1 =
`claim`, antetítulo, bajada, botón «Ingresar al sistema» y enlace «Cómo funciona», figura ilustrativa de la etiqueta con
un QR SVG decorativo y valores de EJEMPLO «INV-000000» / «Dependencia» / «Cargo responsable», con la nota
«Ilustración: la etiqueta real se imprime desde el sistema.») → `<section id="que">` h2 «Qué permite hacer» + 6
`<article>` con h3 → `<section id="como">` h2 «Cómo funciona» + `<ol>` de 3 `<li>` con h3 → `<section id="acceso">`
h2 + texto + botón → pie.
Pie (`x-sitio.pie`): escudo, «I. Municipalidad de Graneros» y SOLO los datos de `sitio.entidad.direccion`,
`.telefono` y `.correo` que no estén vacíos (cada uno se omite entero si está vacío; nunca un default del kit), el aviso
de Ley 21.719 actual, y los enlaces existentes (privacidad/accesibilidad si hay ruta; «Acceso para el personal» a `#acceso`).
Visual: paleta y radios del diseño sobre los tokens `--marca-*`/`--sitio-*` actuales (claro: fondo `#f8f5ec`, tinta
`#20302f`, atenuado `#5c6f6d`, acento `#355a63`, profundo `#0d3a44`, realce `#adcd60`, borde `#e2ddce`; oscuro por
`prefers-color-scheme`: lienzo `#081418`, superficie `#0f2025`, texto `#eaf5f3`, atenuado `#a9b8c6`, acento `#7ccbe1`,
borde `#1c343a`), botones de píldora ≥44 px de alto, foco visible de 3 px en `#adcd60`, tarjetas en grilla
`repeat(auto-fit, minmax(280px,1fr))`, todo fluido hasta 390 px. Fuente `var(--muni-font-sans)` / 'DM Sans'.
`prefers-reduced-motion`: sin transiciones.

Test nuevo `tests/Feature/Sitio/PortadaDisenoAprobadoTest.php` (escríbelo primero, en rojo):
```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\LazilyRefreshDatabase;

uses(LazilyRefreshDatabase::class);

function portadaHtml(): string
{
    return test()->get('/')->assertOk()->getContent();
}

it('no muestra los textos de ejemplo del scaffold', function () {
    $html = portadaHtml();
    expect($html)->not->toContain('Servicio 1')
        ->not->toContain('Trámites y consultas en línea, sin vueltas')
        ->not->toContain('Una o dos líneas que explican');
});

it('tiene el contenido aprobado, en orden, con un solo h1', function () {
    $html = portadaHtml();
    expect(substr_count($html, '<h1'))->toBe(1)
        ->and($html)->toContain('Cada bien municipal, con su lugar y su responsable.')
        ->and($html)->toContain('id="contenido"')
        ->and($html)->toContain('Saltar al contenido');
    $orden = ['Qué permite hacer', 'Registrar y etiquetar', 'Auditar en terreno', 'Actas de cargo',
        'Traslados con historial', 'Lectura de placas', 'Respaldo para Finanzas', 'Cómo funciona',
        'Se registra y etiqueta', 'Se asigna con acta de cargo', 'Se verifica en terreno',
        'Acceso para el personal municipal', 'pídela a Informática'];
    $pos = -1;
    foreach ($orden as $texto) {
        $p = strpos($html, $texto);
        expect($p)->not->toBeFalse("falta «{$texto}»")->toBeGreaterThan($pos);
        $pos = $p;
    }
    foreach (['id="que"', 'id="como"', 'id="acceso"', 'href="#que"', 'href="#como"'] as $ancla) {
        expect($html)->toContain($ancla);
    }
});

it('usa la franja y el escudo de muni-ui', function () {
    $html = portadaHtml();
    expect($html)->toContain('muni-gob-stripe')->and($html)->toMatch('/<img[^>]+alt="[^"]*[Ee]scudo/');
});

it('el pie no filtra los datos por defecto de gob-footer', function () {
    config()->set('sitio.entidad.direccion', '');
    config()->set('sitio.entidad.telefono', '');
    config()->set('sitio.entidad.correo', '');
    $html = portadaHtml();
    expect($html)->not->toContain("O'Higgins 630")->not->toContain('O&#039;Higgins 630')
        ->not->toContain('249 1000')->not->toContain('contacto@municipalidadgraneros.cl')
        ->not->toContain('mailto:"')->not->toContain('tel:"');
});

it('el pie muestra el contacto que viene de la configuración', function () {
    config()->set('sitio.entidad.direccion', 'Calle de Prueba 123');
    config()->set('sitio.entidad.telefono', '+56 9 0000 0000');
    config()->set('sitio.entidad.correo', 'prueba@example.test');
    $html = portadaHtml();
    expect($html)->toContain('Calle de Prueba 123')->toContain('+56 9 0000 0000')->toContain('mailto:prueba@example.test');
});

it('el lock usa laravel-muni-ui 0.24', function () {
    $lock = json_decode(file_get_contents(base_path('composer.lock')), true);
    $kit = collect($lock['packages'])->firstWhere('name', 'muni-graneros/laravel-muni-ui');
    expect($kit['version'])->toStartWith('v0.24.');
});
```
Los tests existentes de `tests/Feature/Sitio/` siguen en verde sin relajar aserciones; si `PortadaTest` fija textos del
scaffold que el diseño reemplaza, se ajusta SOLO el texto esperado al nuevo contenido, nunca la intención.

Verificación: `bash $S/verificar.sh inv-landing 1 --rojo '~/bin/carga-segura inv-landing -- /home/cesar/ai-worktrees/.herramientas/inv-landing-pest.sh tests/Feature/Sitio'`
y luego el mismo comando sin `--rojo`.

## Tarea 2: compilar los recursos
`~/bin/carga-segura inv-landing -- bash -c "npm ci && npm run build"` en el worktree. Si se agrega una fuente
autoalojada, va como dependencia npm `@fontsource-variable/dm-sans` (o el archivo del kit si lo trae), importada desde
`resources/css/sitio.css`. `public/build` no se commitea si está en `.gitignore`.
Verificación: `bash $S/verificar.sh inv-landing 2 '~/bin/carga-segura inv-landing -- bash -c "npm run build && ./vendor/bin/pint --test && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"'`.

## Verificación final (arquitecto)
Capturas en escritorio (1440) y móvil (390), claro y oscuro, recorrido por teclado y contraste, con la app levantada
sin Docker. La suite completa corre en el CI del PR en GitHub.

## Fuera de alcance
- Super administradores (otro carril). SEO/robots/sitemap (no cambian). Valores reales de contacto: salen de
  `SITIO_DIRECCION`, `SITIO_TELEFONO` y `SITIO_CORREO` en secretos-graneros, no del código.

## Crítica
ARQ_CRITICA_PLAN=0: diseño ya aprobado por César; gemini/agy suspendidos (rotación de token, aviso de dev-9e 4-dic) y
el cupo de Codex de inventario lo ocupa el carril de super administradores.

PLAN_LISTO
