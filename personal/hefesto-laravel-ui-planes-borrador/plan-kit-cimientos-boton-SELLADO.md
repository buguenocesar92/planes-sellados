# kit-cimientos-boton — una hoja por componente y el botón en Blade, Livewire, React y Astro

Carril 1 («Cimientos» + piloto del botón) de la spec aprobada
`docs/superpowers/specs/2026-12-01-kit-multistack-design.md` (la sección «Precisiones tras la lectura de constructor»
manda sobre el resto; hoy vive en la rama `feature/docs-claude-kit-multistack-spec`, no en `develop`).
Repo `hefesto-laravel-ui`, rama `feature/claude-kit-cimientos-boton`, worktree propio, base `origin/develop`
(`3a36de6`, que ya trae el carril del botón `ui-boton-estados`).
Convenciones: `DESIGN.md` (§1, §5, §6, §7, §8, §10), `LECCIONES.md` (las 13), skills `blade-livewire-design` e
`inertia-react-design`. `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

**Preparación (ya hecha por el arquitecto):** el worktree existe; `vendor/` y `.venv-a11y/` son copias prestadas de
otro worktree (no se actualizan ni se commitean; no correr `composer install` ni `npm run a11y:instalar`). Falta solo
`~/bin/carga-segura kit-npm -- npm ci` cuando la Tarea 5 lo pida. Nada de `CARGA_MAX_*` más alto, y nada pesado si
`free -g` muestra menos de 8 GB disponibles o la carga pasa de 30: esperar y reintentar.

## Diagnóstico

- **El CSS del botón está repartido en tres lugares de la vista.**
  `resources/views/components/button.blade.php:14-18` (tamaños como texto en línea), `:51-55` (`$base`: display, gap,
  fuente, `cursor:pointer`, `border:1px solid transparent`, transición…), `:60` (`->merge(['style' => $base])`) y
  `:67-103` (el bloque `@once` con nonce: foco, variantes, hover, inactivo, indicador, colores forzados, movimiento
  reducido). React y Astro no pueden leer un `$base` de PHP: con este reparto habría dos fuentes, que es el fracaso
  número uno de la spec.
- **Hay reglas del botón que hoy no se ven.** El `border` en línea (`:53`) gana a `.hf-btn--ghost { border-color }`
  (`:76`), `.hf-btn--danger { border-color }` (`:78`) y `.hf-btn--ghost:hover { border-color }` (`:83`). Está medido y
  escrito: `input-password.blade.php:199-213` y `tests/CampoDeClaveTest.php:321-345`. Si la base pasa a una clase,
  esas tres declaraciones **reviven** y el botón fantasma y el de peligro cambian de aspecto. Este carril no rediseña:
  se quitan (ver Tarea 3) y revivirlas queda como decisión de diseño aparte.
- **Escapes de Blade en el CSS:** `:81,96,99` escriben `@@media`/`@@keyframes` (`:95`). En un `.css` leído por
  `Estilos::de()` e impreso con `{!! !!}` van sin escapar (precisión de la spec).
- **Comportamiento Alpine del botón:** no hay archivo JS. El candado de doble envío es un atributo
  `x-on:click.capture` en línea (`:42-49`), emitido solo con `wire:click`/`loading-target`. Se queda así: moverlo a
  `Alpine.data()` obligaría a cada anfitrión a registrar un script (DESIGN §10, lección 11). No se crea
  `resources/js/alpine/`. En React no hay Livewire: el contrato marca `loadingTarget` como prop solo de Blade.
- **Patrón a seguir para el nonce:** `src/Support/Nonce.php:15-23` (clase `final`, método estático, cadena vacía sin
  nonce). `src/HefestoUiServiceProvider.php:26` registra los componentes anónimos; no hace falta tocarlo.
- **Distribución JS inexistente:** `package.json:2-5` se llama `@hefesto/laravel-ui`, es `private`, dice que no publica
  bundle y no tiene `exports`, React, Vitest ni TypeScript. `.github/workflows/ci.yml:45-53` instala Node 22 y corre
  `npm ci`, y nada más de JS. `.gitignore:19` ignora `/build/`; no ignora `/dist/`.
- **Pruebas que leen el FUENTE del botón (lección 3) y hay que ajustar:**
  - `tests/BotonEstadosTest.php:12-28` (`fuenteDelBoton()`/`estiloDelBoton()` leen el `<style>` de la vista),
    `:171` (exige `cursor: not-allowed !important` «para ganarle al style en línea»: sigue siendo cierto, se conserva),
    `:187-196` (exige `cursor:pointer` en el `style` en línea: cambia en la Tarea 3).
  - `tests/AjustesDeCuentaTest.php:602-672` lee el `$base` de `button.blade.php` con una regex para saber qué
    propiedades hay que pisar con `!important`. Cambia de fuente en la Tarea 3 (la regla base `.hf-btn` del `.css`).
    Comentarios que pasan a ser falsos: `:439`, `:493`, `:744`.
  - Leen el HTML rendido y siguen valiendo si se conserva el texto del CSS y el orden de clases:
    `tests/CampoDeClaveTest.php:299-305` (busca `outline:\s*3px solid var(--hf-focus, var(--hf-accent, #767676))` en el
    HTML rendido: el texto del `.css` no cambia), `:308-317` y `:321-345` (el `style` del consumidor sigue llegando),
    `tests/VitrinaNavegableTest.php:113` (busca `class="hf-btn hf-btn--`: la variante va antes que el tamaño),
    `tests/ComponentesRenderTest.php:75-80`, `tests/DialogoDeConfirmacionTest.php:188`, `tests/DatoSensibleTest.php:444`,
    `tests/NonceCspEnLineaTest.php:50` (renderiza `button` con nonce).
  - **Barridos que leen el CSS desde los `*.blade.php` y dejarían de ver el botón en silencio:**
    `tests/FocoVisibleTest.php:30`, `tests/TemaFilamentTest.php:163`, `tests/BordeDeSuperficieTest.php:489`,
    `tests/HojaImprimibleTest.php:438`, `tests/ImpresionGanaAlTemaTest.php:286`. Se pasan a un helper en la Tarea 4.
    Barridos de MARCADO que no cambian: `DensidadDeTablaTest.php:455`, `MenuDesplegableAccesibleTest.php:181`,
    `NonceCspEnLineaTest.php:63`, `VitrinaNavegableTest.php:47`, `CamposConErrorTest.php:377`.
- **Consumidores internos de `<x-hefesto::button>`** (`grep -rn '<x-hefesto::button' resources/views src workbench`):
  `ajustes-cuenta.blade.php:278,302,379` (sus reglas `:429-474` ya llevan `!important`), `input-password.blade.php:218`
  y `pii.blade.php:215` (pasan `style="min-height…;gap:6px;border-color:var(--hf-field-border);"`: el `style` del
  consumidor sigue en línea y sigue ganando), `modal.blade.php:216`, `error-page.blade.php:41`,
  `plantilla-pantalla.blade.php:39`, `record-list.blade.php:59`, `workbench/ejemplos.php:28,51,101`,
  `workbench/resources/views/formulario.blade.php:12`. Ninguno escribe reglas de clase que hoy estén muertas por el
  `style` del botón y fueran a revivir (revisado: `.hf-pw__ojo { cursor:pointer }`, `.hf-pii__boton { cursor:pointer }`,
  `.hf-ajc__*` con `!important`). Prosa que queda falsa: `input-password.blade.php:199-213` y `pii.blade.php:211`
  (comentarios `{{-- --}}`; se corrige solo el texto).
- **La spec habla de «generador de tipos»** en el carril 1; las precisiones lo reemplazan: los tipos se escriben a mano
  en el `.tsx` y una prueba los compara contra el contrato. No se escribe generador.
- **Vite y `server.fs.allow`:** con Composer en modo `dist` el paquete queda **copiado** dentro de `vendor/`, que está
  bajo la raíz de Vite: ahí `fs.allow` no hace falta. Hace falta con un repositorio `path` de Composer (enlace
  simbólico: Vite resuelve la ruta real, fuera de la raíz) y entonces también `resolve.dedupe: ['react','react-dom']`.
  La Tarea 6 prueba los dos modos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** `Estilos` es una función con lista blanca y caché estática, y los
  envoltorios por stack son marcado escrito a mano contra un contrato de datos. Un Adapter
  (https://refactoring.guru/es/design-patterns/adapter) o un Bridge (https://refactoring.guru/es/design-patterns/bridge)
  agregarían clases sin un segundo llamador ni una variación que hoy exista en código; la regla de conveniencia (usar
  un patrón solo cuando resuelve un problema presente y concreto) no se cumple.

## El contrato del botón (lo fija la Tarea 1; lo usan las Tareas 3, 5, 7 y 8)

`contracts/button.json`, con estas claves y estos valores (el constructor puede agregar notas, no cambiar valores):

```json
{
  "component": "button",
  "css": "resources/css/components/button.css",
  "props": {
    "variant": { "type": "enum", "values": ["primary", "ghost", "subtle", "danger"], "default": "primary", "stacks": ["blade", "react", "astro"] },
    "size": { "type": "enum", "values": ["sm", "md", "lg"], "default": "md", "stacks": ["blade", "react", "astro"] },
    "href": { "type": "string", "default": null, "stacks": ["blade", "react", "astro"], "note": "con URL se rinde <a>" },
    "icon": { "type": "markup", "default": null, "stacks": ["blade", "react", "astro"], "translations": { "blade": "prop con HTML de confianza ({!! !!}); nunca entrada del usuario", "react": "ReactNode", "astro": "slot con nombre icon" } },
    "type": { "type": "enum", "values": ["button", "submit", "reset"], "default": "button", "stacks": ["blade", "react", "astro"] },
    "disabled": { "type": "boolean", "default": false, "stacks": ["blade", "react", "astro"] },
    "loading": { "type": "boolean", "default": false, "stacks": ["blade", "react", "astro"] },
    "loadingTarget": { "type": "string", "default": null, "stacks": ["blade"], "note": "Livewire: wire:target; en Blade se escribe loading-target" }
  },
  "legacy_html_props": ["href", "type", "disabled"],
  "slots": { "default": { "blade": "$slot", "react": "children", "astro": "<slot />" }, "icon": { "astro": "<slot name=\"icon\" />" } },
  "events": { "click": { "blade": "wire:click / x-on:click", "react": "onClick", "astro": "isla React (client:visible)" } },
  "passthrough": { "blade": "class y demás atributos por $attributes", "react": "className y demás props del elemento", "astro": "class y demás atributos" },
  "classes": { "base": "hf-btn", "variant": "hf-btn--{variant}", "size": "hf-btn--{size}", "inactive": "hf-btn--inactivo", "order": "hf-btn hf-btn--{variant} hf-btn--{size} [hf-btn--inactivo] [clases del consumidor]" },
  "aria": { "inactive_button": "disabled + aria-disabled=\"true\"", "inactive_link": "sin href, role=\"link\", aria-disabled=\"true\"", "loading": "aria-busy=\"true\" + indicador .hf-btn__spinner con aria-hidden", "icon": ".hf-btn__icon con aria-hidden" },
  "keyboard": ["Enter y Espacio activan el <button>", "Enter activa el <a>", "un inactivo no entra en el orden de Tab", "foco visible: outline de 3 px (DESIGN §5)"],
  "fixtures": { "icon": "<svg viewBox=\"0 0 24 24\" focusable=\"false\"><path d=\"M5 12h14M12 5l7 7-7 7\" fill=\"none\" stroke=\"currentColor\" stroke-width=\"1.5\"/></svg>" },
  "cases": [
    { "name": "primario", "props": {}, "text": "Guardar",
      "expect": { "tag": "button", "classes": ["hf-btn", "hf-btn--primary", "hf-btn--md"], "attrs": { "type": "button" }, "present": [], "absent": ["disabled", "aria-disabled", "aria-busy", "role", "href", "style"], "spinner": false, "icon": false } },
    { "name": "fantasma", "props": { "variant": "ghost" }, "text": "Cancelar",
      "expect": { "tag": "button", "classes": ["hf-btn", "hf-btn--ghost", "hf-btn--md"], "attrs": { "type": "button" }, "present": [], "absent": ["disabled", "aria-disabled", "aria-busy", "style"], "spinner": false, "icon": false } },
    { "name": "sutil", "props": { "variant": "subtle" }, "text": "Ver detalle",
      "expect": { "tag": "button", "classes": ["hf-btn", "hf-btn--subtle", "hf-btn--md"], "attrs": { "type": "button" }, "present": [], "absent": ["disabled", "aria-disabled", "style"], "spinner": false, "icon": false } },
    { "name": "peligro", "props": { "variant": "danger" }, "text": "Anular solicitud",
      "expect": { "tag": "button", "classes": ["hf-btn", "hf-btn--danger", "hf-btn--md"], "attrs": { "type": "button" }, "present": [], "absent": ["disabled", "aria-disabled", "style"], "spinner": false, "icon": false } },
    { "name": "chico", "props": { "size": "sm" }, "text": "Filtrar",
      "expect": { "tag": "button", "classes": ["hf-btn", "hf-btn--primary", "hf-btn--sm"], "attrs": { "type": "button" }, "present": [], "absent": ["style"], "spinner": false, "icon": false } },
    { "name": "grande", "props": { "size": "lg" }, "text": "Continuar",
      "expect": { "tag": "button", "classes": ["hf-btn", "hf-btn--primary", "hf-btn--lg"], "attrs": { "type": "button" }, "present": [], "absent": ["style"], "spinner": false, "icon": false } },
    { "name": "con-icono", "props": { "variant": "ghost", "icon": "fixture:icon" }, "text": "Exportar",
      "expect": { "tag": "button", "classes": ["hf-btn", "hf-btn--ghost", "hf-btn--md"], "attrs": { "type": "button" }, "present": [], "absent": ["style"], "spinner": false, "icon": true } },
    { "name": "enviar", "props": { "type": "submit" }, "text": "Enviar",
      "expect": { "tag": "button", "classes": ["hf-btn", "hf-btn--primary", "hf-btn--md"], "attrs": { "type": "submit" }, "present": [], "absent": ["disabled", "style"], "spinner": false, "icon": false } },
    { "name": "deshabilitado", "props": { "variant": "ghost", "disabled": true }, "text": "Guardar",
      "expect": { "tag": "button", "classes": ["hf-btn", "hf-btn--ghost", "hf-btn--md", "hf-btn--inactivo"], "attrs": { "type": "button", "aria-disabled": "true" }, "present": ["disabled"], "absent": ["aria-busy", "role", "href", "style"], "spinner": false, "icon": false } },
    { "name": "peligro-deshabilitado", "props": { "variant": "danger", "disabled": true }, "text": "Eliminar",
      "expect": { "tag": "button", "classes": ["hf-btn", "hf-btn--danger", "hf-btn--md", "hf-btn--inactivo"], "attrs": { "aria-disabled": "true" }, "present": ["disabled"], "absent": ["aria-busy", "style"], "spinner": false, "icon": false } },
    { "name": "cargando", "props": { "loading": true }, "text": "Guardando",
      "expect": { "tag": "button", "classes": ["hf-btn", "hf-btn--primary", "hf-btn--md", "hf-btn--inactivo"], "attrs": { "type": "button", "aria-disabled": "true", "aria-busy": "true" }, "present": ["disabled"], "absent": ["style"], "spinner": true, "icon": false } },
    { "name": "enlace", "props": { "href": "/clientes" }, "text": "Ver clientes",
      "expect": { "tag": "a", "classes": ["hf-btn", "hf-btn--primary", "hf-btn--md"], "attrs": { "href": "/clientes" }, "present": [], "absent": ["type", "disabled", "aria-disabled", "role", "style"], "spinner": false, "icon": false } },
    { "name": "enlace-deshabilitado", "props": { "href": "/clientes", "disabled": true }, "text": "Ver clientes",
      "expect": { "tag": "a", "classes": ["hf-btn", "hf-btn--primary", "hf-btn--md", "hf-btn--inactivo"], "attrs": { "role": "link", "aria-disabled": "true" }, "present": [], "absent": ["href", "type", "disabled", "style"], "spinner": false, "icon": false } }
  ]
}
```

`"fixture:icon"` significa «el SVG de `fixtures.icon`»: Blade lo pasa como cadena en `:icon`, React lo escribe en JSX
idéntico y Astro lo pone en el slot `icon`. Los atributos booleanos se comparan por presencia (`present`/`absent`),
nunca por valor: Blade emite `disabled="disabled"` y React `disabled=""`.

## Tarea 1 — Contrato del botón y caracterización del HTML de hoy

**Archivos:** `contracts/button.json` (nuevo, el de arriba), `tests/Helpers/Contratos.php` (nuevo),
`tests/ContratoBotonTest.php` (nuevo), `tests/BotonCompatibleTest.php` (nuevo),
`tests/Fixtures/boton/caracterizacion.json` (nuevo, generado por la prueba con el código ACTUAL).

**Contrato:**

- Ningún archivo de producción cambia en esta tarea. Es la red de seguridad de las Tareas 2 y 3.
- `tests/Helpers/Contratos.php` declara `contratoDe(string $componente): array` y
  `bladeDeCaso(array $caso, array $fixtures, string $componente = 'button'): array` (devuelve `[$blade, $vars]`; prop
  camelCase → atributo kebab-case; `true` → atributo sin valor; `"fixture:x"` → `:atributo="$fixture_x"`). Los usan
  varios archivos de prueba: por eso viven en `tests/Helpers/` (regla de `tests/Pest.php:7-16`).
- La caracterización se escribe **una sola vez, antes de migrar**: con `HF_CARACTERIZAR=1` y solo si
  `button.blade.php` todavía no contiene `Estilos::de(`. Se commitea el JSON generado.

**Test (escribir primero):**

`tests/Helpers/Contratos.php`:

```php
<?php

use Illuminate\Support\Str;

/*
| Contratos por componente (`contracts/<nombre>.json`, spec del kit multistack
| 2026-12-01): props, clases, atributos y casos que Blade, React y Astro cumplen
| por igual. Los leen varios archivos de prueba, por eso viven acá.
*/

/** @return array<string, mixed> */
function contratoDe(string $componente): array
{
    $ruta = __DIR__.'/../../contracts/'.$componente.'.json';
    expect(is_file($ruta))->toBeTrue("Falta contracts/{$componente}.json.");

    return json_decode((string) file_get_contents($ruta), true, 512, JSON_THROW_ON_ERROR);
}

/**
 * El Blade de un caso del contrato y las variables que necesita.
 *
 * @param  array<string, mixed>  $caso
 * @param  array<string, string>  $fixtures
 * @return array{0: string, 1: array<string, string>}
 */
function bladeDeCaso(array $caso, array $fixtures, string $componente = 'button'): array
{
    $atributos = '';
    $vars = [];

    foreach ($caso['props'] as $prop => $valor) {
        $kebab = Str::kebab($prop);

        if (is_string($valor) && str_starts_with($valor, 'fixture:')) {
            $clave = substr($valor, strlen('fixture:'));
            $atributos .= ' :'.$kebab.'="$fixture_'.$clave.'"';
            $vars['fixture_'.$clave] = $fixtures[$clave];

            continue;
        }

        $atributos .= match (true) {
            $valor === true => ' '.$kebab,
            $valor === false => ' :'.$kebab.'="false"',
            default => ' '.$kebab.'="'.e((string) $valor).'"',
        };
    }

    return ['<x-hefesto::'.$componente.$atributos.'>'.e($caso['text']).'</x-hefesto::'.$componente.'>', $vars];
}
```

`tests/ContratoBotonTest.php`:

```php
<?php

/*
 * Kit multistack, carril de cimientos: el contrato del botón es la única fuente
 * de props, clases, atributos y casos para Blade, React y Astro.
 */

it('el contrato del botón tiene la forma acordada', function () {
    $c = contratoDe('button');

    expect($c)->toHaveKeys(['component', 'css', 'props', 'slots', 'events', 'classes', 'aria', 'keyboard', 'fixtures', 'cases']);
    expect($c['component'])->toBe('button');
    expect($c['css'])->toBe('resources/css/components/button.css');

    foreach ($c['props'] as $nombre => $p) {
        expect($p)->toHaveKeys(['type', 'default', 'stacks']);
        expect(array_values(array_diff($p['stacks'], ['blade', 'react', 'astro'])))->toBe([], "La prop {$nombre} nombra un stack desconocido.");
    }
});

it('ninguna prop se llama como un atributo HTML que Blade se tragaría (lección 2)', function () {
    $prohibidos = ['target', 'name', 'title', 'value', 'label', 'id', 'class', 'style', 'form', 'role', 'tabindex', 'lang', 'dir', 'hidden', 'rel'];

    expect(array_values(array_intersect(array_keys(contratoDe('button')['props']), $prohibidos)))->toBe([]);
    expect(contratoDe('button')['legacy_html_props'])->toBe(['href', 'type', 'disabled']);
});

it('cada caso usa solo props de los tres stacks, con valores válidos y nombre único', function () {
    $c = contratoDe('button');
    $nombres = array_column($c['cases'], 'name');

    expect(count($nombres))->toBeGreaterThanOrEqual(13);
    expect(count(array_unique($nombres)))->toBe(count($nombres));

    foreach ($c['cases'] as $caso) {
        expect($caso)->toHaveKeys(['name', 'props', 'text', 'expect']);
        expect($caso['expect'])->toHaveKeys(['tag', 'classes', 'attrs', 'present', 'absent', 'spinner', 'icon']);
        expect(in_array('hf-btn', $caso['expect']['classes'], true))->toBeTrue("{$caso['name']} no espera la clase base.");

        foreach ($caso['props'] as $prop => $valor) {
            expect(array_key_exists($prop, $c['props']))->toBeTrue("{$caso['name']}: la prop {$prop} no está declarada.");
            expect(array_values(array_diff(['blade', 'react', 'astro'], $c['props'][$prop]['stacks'])))
                ->toBe([], "{$caso['name']}: un caso de paridad no puede usar una prop que falta en algún stack.");

            if (isset($c['props'][$prop]['values'])) {
                expect(in_array($valor, $c['props'][$prop]['values'], true))->toBeTrue("{$caso['name']}: {$prop}={$valor} no es un valor del contrato.");
            }
        }
    }
});
```

`tests/BotonCompatibleTest.php` (versión de esta tarea; la Tarea 3 cambia solo la comparación):

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * Compatibilidad del kit multistack: las vistas que hoy usan <x-hefesto::button>
 * tienen que rendir el mismo HTML después de sacar el CSS a su archivo. La
 * caracterización se tomó con el código ANTERIOR a la migración.
 */

/** @return array<string, array{0: string, 1: array<string, string>}> */
function casosDeCompatibilidad(): array
{
    $c = contratoDe('button');
    $casos = [];

    foreach ($c['cases'] as $caso) {
        $casos[$caso['name']] = bladeDeCaso($caso, $c['fixtures']);
    }

    return $casos + [
        'wire-click' => ['<x-hefesto::button wire:click="guardar">Guardar</x-hefesto::button>', []],
        'loading-target' => ['<x-hefesto::button wire:click="guardar" loading-target="exportar">Exportar</x-hefesto::button>', []],
        'wire-target-del-consumidor' => ['<x-hefesto::button wire:click="guardar" loading-target="exportar" wire:target="guardar,subir">Guardar</x-hefesto::button>', []],
        'style-del-consumidor' => ['<x-hefesto::button variant="ghost" size="sm" class="hf-pw__ojo" style="min-height:32px;gap:6px;border-color:var(--hf-field-border);">Mostrar</x-hefesto::button>', []],
        'aria-disabled-del-consumidor' => ['<x-hefesto::button variant="danger" aria-disabled="true">Eliminar</x-hefesto::button>', []],
        'enlace-blank' => ['<x-hefesto::button href="/doc.pdf" target="_blank" rel="noopener">Ver</x-hefesto::button>', []],
        'tamano-desconocido' => ['<x-hefesto::button size="xl">Guardar</x-hefesto::button>', []],
    ];
}

/** El HTML sin bloques <style> (Blade::render reinicia @once, lección 1) y con el espacio colapsado. */
function htmlDeCompatibilidad(string $html): string
{
    return trim((string) preg_replace('/\s+/', ' ', (string) preg_replace('#<style\b.*?</style>#s', '', $html)));
}

function rutaCaracterizacion(): string
{
    return __DIR__.'/Fixtures/boton/caracterizacion.json';
}

it('la caracterización del botón existe y se tomó antes de migrar', function () {
    $vista = (string) file_get_contents(__DIR__.'/../resources/views/components/button.blade.php');

    if (! is_file(rutaCaracterizacion()) && getenv('HF_CARACTERIZAR') === '1' && ! str_contains($vista, 'Estilos::de(')) {
        $salida = [];
        foreach (casosDeCompatibilidad() as $nombre => [$blade, $vars]) {
            $salida[$nombre] = htmlDeCompatibilidad(Blade::render($blade, $vars));
        }
        @mkdir(dirname(rutaCaracterizacion()), 0775, true);
        file_put_contents(rutaCaracterizacion(), json_encode($salida, JSON_PRETTY_PRINT | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE)."\n");
    }

    expect(is_file(rutaCaracterizacion()))->toBeTrue(
        'Falta tests/Fixtures/boton/caracterizacion.json: córrela UNA vez con HF_CARACTERIZAR=1 antes de migrar el botón.'
    );
    expect(array_keys(json_decode((string) file_get_contents(rutaCaracterizacion()), true)))->toBe(array_keys(casosDeCompatibilidad()));
});

it('el botón rinde el mismo HTML que en la caracterización', function (string $nombre) {
    $antes = json_decode((string) file_get_contents(rutaCaracterizacion()), true)[$nombre];
    [$blade, $vars] = casosDeCompatibilidad()[$nombre];

    expect(htmlDeCompatibilidad(Blade::render($blade, $vars)))->toBe($antes);
})->with(fn () => array_keys(casosDeCompatibilidad()));
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-cimientos-boton 1 --rojo 'vendor/bin/pest tests/ContratoBotonTest.php tests/BotonCompatibleTest.php'`
  (falta el contrato y la caracterización).
- Generar: `HF_CARACTERIZAR=1 vendor/bin/pest tests/BotonCompatibleTest.php` (una vez; revisar el JSON a ojo: tiene
  que traer `style="display:inline-flex;…"` y nada de `<style>`).
- Verde: `bash $S/verificar.sh kit-cimientos-boton 1 'vendor/bin/pest tests/ContratoBotonTest.php tests/BotonCompatibleTest.php tests/BotonEstadosTest.php'`.

**Criterios de aceptación:** contrato y caracterización commiteados; ningún archivo bajo `resources/` ni `src/` cambió.

## Tarea 2 — `Estilos` y el CSS del botón en su archivo, sin cambiar el HTML

**Archivos:** `src/Support/Estilos.php` (nuevo), `resources/css/components/button.css` (nuevo),
`resources/views/components/button.blade.php` (solo el bloque `@once`), `tests/EstilosTest.php` (nuevo),
`tests/BotonEstadosTest.php` (helpers `:12-28`).

**Contrato:**

- `Hefesto\Ui\Support\Estilos`, `final`, al estilo de `Nonce`:
  - `private const COMPONENTES = ['button'];` — la lista blanca. Agregar un componente es agregarlo acá.
  - `public static function de(string $nombre): string` — si `$nombre` no está en la lista (comparación estricta) o
    no cumple `^[a-z][a-z0-9-]*$`, lanza `InvalidArgumentException` con el nombre recibido codificado con
    `json_encode` y la lista aceptada. La ruta se arma SOLO desde una constante:
    `dirname(__DIR__, 2).'/resources/css/components/'.$nombre.'.css'`. Si el archivo no existe o no se puede leer,
    `RuntimeException`. Si el contenido trae `<`, `RuntimeException` (podría cerrar el `<style>` que lo envuelve).
    Devuelve el archivo **tal cual** y lo guarda en `private static array $cache` (válido bajo Octane: el CSS del
    paquete no cambia entre peticiones).
  - `public static function componentes(): array` (`list<string>`) y `public static function concatenada(): string`
    (la usa la Tarea 4; puede llegar en esta tarea o en esa).
  - PHPDoc con tipos para PHPStan nivel 8. Nunca recibe entrada del usuario: los nombres los escribe el paquete.
- `button.css` = el contenido actual de `button.blade.php:69-101`, **sin cambiar el texto** salvo `@@media` → `@media`
  y `@@keyframes` → `@keyframes`, con una línea de cabecera
  `/* <x-hefesto::button>: lo entregan Blade (@once con nonce), React y Astro. Fuente única: no copiar a otra hoja. */`.
  Solo `var(--hf-*)`; el único literal es el respaldo `#767676` del foco, que ya estaba.
- `button.blade.php:67-103` queda exactamente:
  ```blade
  @once
      <style{!! \Hefesto\Ui\Support\Nonce::attr() !!}>{!! \Hefesto\Ui\Support\Estilos::de('button') !!}</style>
  @endonce
  ```
  `$base`, `$sizes` y el resto de la vista NO cambian en esta tarea: el HTML sigue idéntico (lo vigila la Tarea 1).
- `BotonEstadosTest.php`: `estiloDelBoton()` devuelve el contenido de `resources/css/components/button.css` sin
  comentarios; `fuenteDelBoton()` concatena la vista y el `.css` (sin comentarios de Blade ni CSS), así el candado de
  colores literales sigue viendo todo. Las regex existentes ya aceptan `@@?media`.

**Vector que cierra la lista blanca:** si algún día un nombre llegara desde fuera (una prop, un parámetro de ruta, una
vista del anfitrión que haga `Estilos::de($request->c)`), un `de('../../.env')` o `de('php://filter/…')` leería un
archivo arbitrario del servidor y lo imprimiría en la página sin escapar: lectura de archivos locales y exfiltración
de secretos. Con lista blanca estricta, regex de nombre y ruta armada solo desde una constante, no hay nombre que
salga de `resources/css/components/`. Y como el contenido se imprime con `{!! !!}` dentro de un `<style>`, un `<` en el
archivo podría cerrar el bloque e inyectar marcado: se prohíbe en el disco (test) y en tiempo de ejecución (excepción).

**Test (escribir primero en `tests/EstilosTest.php`):**

```php
<?php

use Hefesto\Ui\Support\Estilos;
use Illuminate\Support\Facades\Blade;
use Illuminate\Support\Facades\Vite;

/*
 * Kit multistack: el CSS de cada componente vive en resources/css/components/
 * y Blade lo entrega en su @once con nonce (DESIGN §7). Estilos::de() es la única
 * puerta, con lista blanca: nunca una ruta.
 */

it('entrega el archivo del componente tal cual, sin escapes de Blade', function () {
    $css = Estilos::de('button');

    expect($css)->toBe((string) file_get_contents(__DIR__.'/../resources/css/components/button.css'));
    expect($css)->toContain('@media (hover: hover)')->toContain('@keyframes hf-btn-giro');
    expect(str_contains($css, '@@'))->toBeFalse('Quedó un escape de Blade (@@) en el .css.');
});

it('rechaza ruidosamente cualquier nombre fuera de la lista blanca', function (string $nombre) {
    expect(fn () => Estilos::de($nombre))->toThrow(InvalidArgumentException::class);
})->with([
    '../../.env', '../button', 'button.css', '/etc/passwd', 'Button', 'button/../button',
    '', ' button', "button\0", 'php://filter/resource=button', 'boton', 'components/button',
]);

it('la lista blanca y los archivos de resources/css/components coinciden uno a uno', function () {
    $archivos = array_map(fn (string $r) => basename($r, '.css'), glob(__DIR__.'/../resources/css/components/*.css') ?: []);
    sort($archivos);
    $lista = Estilos::componentes();
    sort($lista);

    expect($lista)->toBe($archivos);
});

it('ningún archivo de componente puede cerrar el <style> que lo envuelve', function (string $nombre) {
    expect(str_contains((string) file_get_contents(__DIR__."/../resources/css/components/{$nombre}.css"), '<'))->toBeFalse();
})->with(fn () => Estilos::componentes());

it('la vista entrega ese CSS una sola vez, dentro de un <style> con el nonce del anfitrión', function () {
    Vite::useCspNonce('nonce-de-prueba');

    $html = Blade::render('<x-hefesto::button>Uno</x-hefesto::button><x-hefesto::button>Dos</x-hefesto::button>');

    expect(substr_count($html, '<style'))->toBe(1);
    expect(str_contains($html, '<style nonce="nonce-de-prueba">'.Estilos::de('button').'</style>'))->toBeTrue();
});

it('la vista del botón ya no escribe CSS propio', function () {
    $vista = (string) file_get_contents(__DIR__.'/../resources/views/components/button.blade.php');

    expect(preg_match_all('#<style\b[^>]*>(.*?)</style>#s', $vista, $m))->toBe(1);
    expect(trim($m[1][0]))->toBe("{!! \\Hefesto\\Ui\\Support\\Estilos::de('button') !!}");
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-cimientos-boton 2 --rojo 'vendor/bin/pest tests/EstilosTest.php'`
- Verde: `bash $S/verificar.sh kit-cimientos-boton 2 'vendor/bin/pest tests/EstilosTest.php tests/BotonEstadosTest.php tests/BotonCompatibleTest.php tests/NonceCspEnLineaTest.php tests/CampoDeClaveTest.php tests/AjustesDeCuentaTest.php tests/ComponentesRenderTest.php'`
- `bash $S/verificar.sh kit-cimientos-boton 2 './vendor/bin/phpstan analyse --memory-limit=2G'`

**Criterios de aceptación:** la caracterización de la Tarea 1 sigue verde sin regenerarla; PHPStan limpio.

## Tarea 3 — La base y los tamaños pasan a clases; el Blade cumple el contrato

**Archivos:** `resources/views/components/button.blade.php`, `resources/css/components/button.css`,
`tests/Helpers/Contratos.php` (agrega `raizDeCaso()`), `tests/ContratoBotonTest.php`, `tests/BotonCompatibleTest.php`,
`tests/BotonEstadosTest.php` (`:187-196`), `tests/AjustesDeCuentaTest.php` (`:602-672` y comentarios `:439`, `:493`,
`:744`), `resources/views/components/input-password.blade.php` y `pii.blade.php` (solo la prosa de los comentarios
`{{-- --}}`: `:199-213` y `:211`).

**Contrato:**

- Vista: se borran `$sizes` y `$base`. `$size = in_array($size, ['sm', 'md', 'lg'], true) ? $size : 'md';`. La clase
  queda `'hf-btn hf-btn--'.$variant.' hf-btn--'.$size.($inactivo ? ' hf-btn--inactivo' : '')` (variante ANTES del
  tamaño: `VitrinaNavegableTest.php:113`). La etiqueta derrama `{{ $attributes->merge($extra) }}`: sin `style` por
  omisión; el `style` del consumidor llega tal cual. Todo lo demás (Livewire, candado Alpine, `disabled`, `role`,
  `aria-*`, indicador, ícono) no cambia.
- `button.css`: la **primera regla** después de la cabecera es `.hf-btn { … }` con exactamente las declaraciones de
  `$base` (`display:inline-flex; align-items:center; justify-content:center; gap:7px; font-family:var(--hf-font-sans);
  font-weight:600; line-height:1; cursor:pointer; border-radius:var(--hf-radius-sm); border:1px solid transparent;
  text-decoration:none; transition:…` con la misma lista de `var(--hf-dur) var(--hf-ease)`), y luego
  `.hf-btn--sm { padding: 6px 12px; font-size: 12.5px; }`, `.hf-btn--md { padding: 9px 16px; font-size: 13.5px; }`,
  `.hf-btn--lg { padding: 11px 20px; font-size: 15px; }`. Las variantes y estados van después (ganan por orden con la
  misma especificidad).
- **Mismo aspecto que hoy (lección 7):** las tres declaraciones `border-color` que el `style` en línea dejaba inertes
  (`.hf-btn--ghost`, `.hf-btn--danger`, `.hf-btn--ghost:hover`) se QUITAN. Se conservan todos los `!important`
  existentes (`cursor` de inactivo y de cargando): ya no hacen falta contra un `style` en línea, pero el orden de los
  bloques `@once` en una página no está garantizado y quitarlos no es tarea de este carril. Efecto nuevo aceptado: en
  colores forzados el borde del inactivo pasa a `GrayText` (antes lo pisaba el `border` en línea).
- `BotonCompatibleTest`: la comparación pasa a `botonComparable()` en los dos lados (quita bloques `<style>`, el
  atributo `style` y la clase de tamaño), más un test que exige el `style` del consumidor intacto y ningún `style` en
  los demás casos. El test de generación ya no escribe (la vista contiene `Estilos::de(`).
- `AjustesDeCuentaTest:602`: la lista de propiedades se lee de la regla base `.hf-btn` de `Estilos::de('button')` en
  vez del `$base`; el resto de la prueba (las reglas `hf-ajc__*` que pisan esas propiedades llevan `!important`) no
  cambia. Comentario nuevo: ya no es el `style` en línea sino una regla de la misma especificidad cuyo orden en la
  página no se controla; por eso el `!important` sigue.

**Test (agregar; escribir primero):**

En `tests/Helpers/Contratos.php`:

```php
/** El elemento raíz que rinde un caso, sin los bloques <style> (lección 1). */
function raizDeCaso(string $html): \Dom\Element
{
    $html = (string) preg_replace('#<style\b.*?</style>#s', '', $html);
    $doc = \Dom\HTMLDocument::createFromString('<!doctype html><html><body>'.$html.'</body></html>', LIBXML_NOERROR);
    $raiz = $doc->body?->firstElementChild;

    expect($raiz)->not->toBeNull('El caso no rindió ningún elemento.');

    return $raiz;
}
```

En `tests/ContratoBotonTest.php`:

```php
use Hefesto\Ui\Support\Estilos;
use Illuminate\Support\Facades\Blade;

it('cada caso del contrato rinde en Blade la etiqueta, las clases y los atributos del contrato', function (string $nombre) {
    $c = contratoDe('button');
    $caso = collect($c['cases'])->firstWhere('name', $nombre);
    [$blade, $vars] = bladeDeCaso($caso, $c['fixtures']);
    $el = raizDeCaso(Blade::render($blade, $vars));
    $e = $caso['expect'];

    expect($el->localName)->toBe($e['tag']);

    $clases = preg_split('/\s+/', trim((string) $el->getAttribute('class'))) ?: [];
    $esperadas = $e['classes'];
    sort($clases);
    sort($esperadas);
    expect($clases)->toBe($esperadas);
    expect(str_starts_with((string) $el->getAttribute('class'), 'hf-btn hf-btn--'.($caso['props']['variant'] ?? 'primary').' '))
        ->toBeTrue('La variante va justo después de hf-btn (VitrinaNavegableTest la busca así).');

    foreach ($e['attrs'] as $k => $v) {
        expect($el->getAttribute($k))->toBe($v, "{$nombre}: {$k}");
    }
    foreach ($e['present'] as $k) {
        expect($el->hasAttribute($k))->toBeTrue("{$nombre}: falta {$k}");
    }
    foreach ($e['absent'] as $k) {
        expect($el->hasAttribute($k))->toBeFalse("{$nombre}: sobra {$k}");
    }

    expect(trim((string) preg_replace('/\s+/', ' ', (string) $el->textContent)))->toBe($caso['text']);
    expect($el->querySelector('.hf-btn__spinner[aria-hidden="true"]') !== null)->toBe($e['spinner']);
    expect($el->querySelector('.hf-btn__icon[aria-hidden="true"] svg') !== null)->toBe($e['icon']);
})->with(fn () => array_column(json_decode((string) file_get_contents(__DIR__.'/../contracts/button.json'), true)['cases'], 'name'));

it('las props del Blade son las del contrato para Blade', function () {
    $vista = (string) file_get_contents(__DIR__.'/../resources/views/components/button.blade.php');
    preg_match('/@props\(\[(.*?)\]\)/s', $vista, $m);
    preg_match_all("/^\s*'([A-Za-z]+)'\s*=>/m", $m[1] ?? '', $p);
    $delBlade = $p[1];
    $delContrato = array_keys(array_filter(contratoDe('button')['props'], fn (array $d) => in_array('blade', $d['stacks'], true)));
    sort($delBlade);
    sort($delContrato);

    expect($delBlade)->toBe($delContrato);
});

it('la base y los tamaños viven en button.css y la base es la primera regla', function () {
    $css = (string) preg_replace('#/\*.*?\*/#s', '', Estilos::de('button'));

    expect((bool) preg_match('/^\s*\.hf-btn\s*\{[^}]*cursor:\s*pointer[^}]*border:\s*1px solid transparent/', $css))
        ->toBeTrue('La primera regla de button.css tiene que ser la base .hf-btn: las variantes van después y la pisan por orden.');

    foreach (['sm' => ['6px 12px', '12.5px'], 'md' => ['9px 16px', '13.5px'], 'lg' => ['11px 20px', '15px']] as $t => [$relleno, $fuente]) {
        expect((bool) preg_match('/\.hf-btn--'.$t.'\s*\{[^}]*padding:\s*'.preg_quote($relleno, '/').'[^}]*font-size:\s*'.preg_quote($fuente, '/').'/', $css))
            ->toBeTrue("Falta el tamaño {$t} con sus medidas de siempre.");
    }

    $vista = (string) file_get_contents(__DIR__.'/../resources/views/components/button.blade.php');
    expect(str_contains($vista, '$base'))->toBeFalse('La vista sigue armando un style en línea.');
});

it('las variantes no declaran el border-color que hoy no se ve: el aspecto no cambia', function () {
    $css = (string) preg_replace('#/\*.*?\*/#s', '', Estilos::de('button'));

    expect((bool) preg_match('/\.hf-btn--(?:ghost|danger)(?::hover)?\s*\{[^}]*border-color/', $css))->toBeFalse(
        'Revivir el borde de ghost/danger es una decisión de diseño aparte (input-password.blade.php lo documenta).'
    );
});

it('un tamaño desconocido cae en md, como antes', function () {
    $el = raizDeCaso(Blade::render('<x-hefesto::button size="xl">Guardar</x-hefesto::button>'));

    expect($el->getAttribute('class'))->toBe('hf-btn hf-btn--primary hf-btn--md');
});
```

En `tests/BotonCompatibleTest.php`, la función y la comparación nuevas (el test de existencia se queda; el de
comparación se reemplaza por estos dos):

```php
/** Comparable entre antes y después: sin <style>, sin atributo style y sin la clase de tamaño. */
function botonComparable(string $html): string
{
    $html = (string) preg_replace('#<style\b.*?</style>#s', '', $html);
    $html = (string) preg_replace('/\sstyle="[^"]*"/', '', $html);
    $html = (string) preg_replace('/ hf-btn--(?:sm|md|lg)(?=[" ])/', '', $html);

    return trim((string) preg_replace('/\s+/', ' ', $html));
}

it('el botón rinde el mismo HTML que antes, salvo el origen del CSS', function (string $nombre) {
    $antes = json_decode((string) file_get_contents(rutaCaracterizacion()), true)[$nombre];
    [$blade, $vars] = casosDeCompatibilidad()[$nombre];

    expect(botonComparable(Blade::render($blade, $vars)))->toBe(botonComparable($antes));
})->with(fn () => array_keys(casosDeCompatibilidad()));

it('solo el style del consumidor queda en línea, intacto', function (string $nombre) {
    [$blade, $vars] = casosDeCompatibilidad()[$nombre];
    $html = htmlDeCompatibilidad(Blade::render($blade, $vars));

    if ($nombre === 'style-del-consumidor') {
        expect($html)->toContain('style="min-height:32px;gap:6px;border-color:var(--hf-field-border);"');
        expect(substr_count($html, 'style='))->toBe(1);
    } else {
        expect(str_contains($html, 'style='))->toBeFalse("{$nombre} todavía escribe un style en línea.");
    }
})->with(fn () => array_keys(casosDeCompatibilidad()));
```

En `tests/BotonEstadosTest.php`, `:187-196` pasa a:

```php
it('el indicador de carga respeta el movimiento reducido y el cursor vive en la regla base, no en línea', function () {
    $estilo = estiloDelBoton();

    expect((bool) preg_match('/prefers-reduced-motion:\s*reduce\s*\)\s*\{[^}]*\.hf-btn__spinner[^}]*animation:\s*none/s', $estilo))
        ->toBeTrue('El indicador no se detiene con prefers-reduced-motion.');
    expect($estilo)->toContain('var(--hf-dur-slow');

    $html = (string) preg_replace('#<style\b.*?</style>#s', '', Blade::render('<x-hefesto::button>Guardar</x-hefesto::button>'));
    expect(str_contains($html, 'style='))->toBeFalse('El botón volvió a escribir estilos en línea.');
    expect((bool) preg_match('/^\s*\.hf-btn\s*\{[^}]*cursor:\s*pointer/', $estilo))
        ->toBeTrue('El cursor salió de la regla base: el candado de ajustes-cuenta lee de ahí qué propiedades pisar.');
});
```

En `tests/AjustesDeCuentaTest.php:617-628`, las líneas que leen `$base` pasan a:

```php
    $cssBoton = (string) preg_replace('#/\*.*?\*/#s', '', \Hefesto\Ui\Support\Estilos::de('button'));

    preg_match('/^\s*\.hf-btn\s*\{([^}]*)\}/', $cssBoton, $mb);

    expect($mb[1] ?? '')->not->toBe('', 'No se pudo leer la regla base .hf-btn de button.css: la comprobación sería vacía.');
```

(el `preg_match_all` de propiedades, el candado de `border`/`cursor` y el barrido de `hf-ajc__*` siguen igual).

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-cimientos-boton 3 --rojo 'vendor/bin/pest tests/ContratoBotonTest.php tests/BotonCompatibleTest.php'`
- Verde: `bash $S/verificar.sh kit-cimientos-boton 3 'vendor/bin/pest tests/ContratoBotonTest.php tests/BotonCompatibleTest.php tests/BotonEstadosTest.php tests/AjustesDeCuentaTest.php tests/CampoDeClaveTest.php tests/DatoSensibleTest.php tests/DialogoDeConfirmacionTest.php tests/VitrinaNavegableTest.php tests/ComponentesRenderTest.php tests/MenuDesplegableAccesibleTest.php tests/NonceCspEnLineaTest.php tests/EstilosTest.php'`
- El banco existente, que mide el aspecto real (si hay `.venv-a11y`):
  `bash $S/verificar.sh kit-cimientos-boton 3 '~/bin/carga-segura kit-nav -- vendor/bin/pest tests/BotonEstadosNavegadorTest.php'` → verde, sin saltados.

**Criterios de aceptación:** los casos del contrato pasan en Blade; la caracterización coincide; el banco
`boton-estados` sigue en verde en las cuatro páginas (dos hojas × dos temas), incluido el panel.

## Tarea 4 — Los barridos ven el CSS movido y la hoja concatenada derivada

**Archivos:** `tests/Helpers/FuenteDeComponente.php` (nuevo), `tests/FocoVisibleTest.php:30`,
`tests/TemaFilamentTest.php:163`, `tests/BordeDeSuperficieTest.php:489`, `tests/HojaImprimibleTest.php:438`,
`tests/ImpresionGanaAlTemaTest.php:286`, `src/Support/Estilos.php` (`concatenada()` si no llegó en la Tarea 2),
`scripts/hoja-componentes.php` (nuevo), `resources/css/hefesto-ui-components.css` (nuevo, generado, versionado),
`package.json` (solo el script `css:componentes`), `tests/HojaDeComponentesTest.php` (nuevo).

**Contrato:**

- `fuenteDeComponente(string $ruta): string` devuelve la vista con cada `{!! \Hefesto\Ui\Support\Estilos::de('x') !!}`
  reemplazado por `Estilos::de('x')`. En los cinco barridos, `file_get_contents($ruta|$vista)` pasa a
  `fuenteDeComponente(…)`; nada más cambia en ellos.
- `Estilos::concatenada()`: cabecera
  `/* Generado por scripts/hoja-componentes.php desde resources/css/components/. No se edita a mano. */`, y por cada
  componente de la lista, en su orden, `"\n/* --- {nombre} --- */\n"` + el archivo. `scripts/hoja-componentes.php`
  carga `vendor/autoload.php` y escribe el resultado; `npm run css:componentes` lo llama.
- La hoja concatenada es un artefacto **derivado** para Astro estático, `/design-sync` y quien no quiera imports por
  componente. No la carga el panel ni la vista Blade (DESIGN §7 nuevo, Tarea 9).

**Test (escribir primero en `tests/HojaDeComponentesTest.php`):**

```php
<?php

use Hefesto\Ui\Support\Estilos;

/*
 * Kit multistack: la hoja concatenada es derivada y versionada; si un archivo por
 * componente cambia y nadie la regenera, esta prueba lo dice. Y los barridos de
 * la suite que leen CSS desde las vistas tienen que ver el CSS movido.
 */

it('la hoja concatenada está al día con los archivos por componente', function () {
    $ruta = __DIR__.'/../resources/css/hefesto-ui-components.css';

    expect(is_file($ruta))->toBeTrue('Falta la hoja: corre `npm run css:componentes`.');
    expect((string) file_get_contents($ruta))->toBe(Estilos::concatenada(), 'La hoja concatenada quedó vieja: corre `npm run css:componentes` y commitea el resultado.');
});

it('la hoja trae cada componente una vez y dice que es derivada', function () {
    $hoja = Estilos::concatenada();

    expect(str_starts_with($hoja, '/* Generado por scripts/hoja-componentes.php'))->toBeTrue();
    foreach (Estilos::componentes() as $nombre) {
        expect(substr_count($hoja, "/* --- {$nombre} --- */"))->toBe(1);
        expect(str_contains($hoja, Estilos::de($nombre)))->toBeTrue("Falta el CSS de {$nombre}.");
    }
});

it('cada archivo de componente lo entrega una sola vista, en su bloque con nonce', function (string $nombre) {
    $esperado = '<style{!! \Hefesto\Ui\Support\Nonce::attr() !!}>{!! \Hefesto\Ui\Support\Estilos::de(\''.$nombre.'\') !!}</style>';
    $propia = (string) file_get_contents(__DIR__."/../resources/views/components/{$nombre}.blade.php");

    expect(substr_count($propia, $esperado))->toBe(1);
    expect((bool) preg_match('/@once\s*'.preg_quote($esperado, '/').'\s*@endonce/', $propia))->toBeTrue();

    $otras = array_filter(
        glob(__DIR__.'/../resources/views/components/*.blade.php') ?: [],
        fn (string $r) => basename($r) !== "{$nombre}.blade.php" && str_contains((string) file_get_contents($r), "Estilos::de('{$nombre}')"),
    );
    expect(array_values($otras))->toBe([]);
})->with(fn () => Estilos::componentes());

it('los barridos de CSS de la suite leen también los archivos por componente', function () {
    expect(fuenteDeComponente(__DIR__.'/../resources/views/components/button.blade.php'))
        ->toContain('.hf-btn:focus-visible')->toContain('var(--hf-on-danger)');

    foreach (['FocoVisibleTest', 'TemaFilamentTest', 'BordeDeSuperficieTest', 'HojaImprimibleTest', 'ImpresionGanaAlTemaTest'] as $archivo) {
        expect(str_contains((string) file_get_contents(__DIR__."/{$archivo}.php"), 'fuenteDeComponente('))
            ->toBeTrue("{$archivo} barre los componentes sin ver el CSS movido a resources/css/components/.");
    }
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-cimientos-boton 4 --rojo 'vendor/bin/pest tests/HojaDeComponentesTest.php'`
- Verde: `bash $S/verificar.sh kit-cimientos-boton 4 'vendor/bin/pest tests/HojaDeComponentesTest.php tests/FocoVisibleTest.php tests/TemaFilamentTest.php tests/BordeDeSuperficieTest.php tests/HojaImprimibleTest.php tests/ImpresionGanaAlTemaTest.php tests/EstilosTest.php'`

**Criterios de aceptación:** los cinco barridos siguen verdes viendo el CSS del botón (si alguno se pone rojo, es un
hallazgo real: se reporta y se arregla en `button.css`, no en la prueba).

## Tarea 5 — Herramientas de Node y `<Button>` de React, probado contra el contrato

**Versiones elegidas** (fuente: `npm view <paquete> time/peerDependencies`, consultado el 2026-12-01; la más alta
estable con al menos 14 días publicada; fijadas exactas con `--save-exact`):

| Paquete | Versión | Nota |
|---|---|---|
| `react`, `react-dom` | 19.3.1 | también `peerDependencies` `^19.0.0` (opcionales: quien solo usa Astro estático no los necesita) |
| `@types/react`, `@types/react-dom` | 19.3.0 | |
| `typescript` | 7.0.2 | compilador nativo; **por verificar** que `tsc --noEmit` respete `moduleResolution: bundler` y la importación de CSS |
| `vite` | 8.3.8 | rolldown: `build.rolldownOptions` (context7, docs Vite 8.3.5) |
| `@vitejs/plugin-react` | 6.3.0 | peer `vite ^8` |
| `vitest` | 5.1.0 | peer `vite ^6.4 \|\| ^7 \|\| ^8`; Node `^22.12` |
| `jsdom` | 31.0.1 | entorno de Vitest |
| `@testing-library/react` | 16.3.3 | peer `@testing-library/dom ^10` |
| `@testing-library/dom` | 10.4.2 | |
| axe | `axe-core` 4.10.2 | **ya está** en `devDependencies`; se usa directo (`axe.run`). Se descartan `vitest-axe` (0.1.0, sin mantenimiento) y `jest-axe` 11 (trae su propio axe 4.12.1: dos versiones de axe en el repo) |

**Archivos:** `package.json`, `package-lock.json`, `tsconfig.json` (nuevo), `vitest.config.ts` (nuevo),
`vite.react.config.ts` (nuevo), `.gitignore` (`/dist/`), `resources/js/react/Button.tsx`, `resources/js/react/index.ts`,
`resources/js/react/css.d.ts` (nuevo, `declare module '*.css';`), `tests/js/react/Button.test.tsx` (nuevo).

**Contrato:**

- Instalación: `~/bin/carga-segura kit-npm -- npm install --save-dev --save-exact react@19.3.1 react-dom@19.3.1
  @types/react@19.3.0 @types/react-dom@19.3.0 typescript@7.0.2 vite@8.3.8 @vitejs/plugin-react@6.3.0 vitest@5.1.0
  jsdom@31.0.1 @testing-library/react@16.3.3 @testing-library/dom@10.4.2`. Sin `npm audit fix`, sin otras dependencias.
- `package.json`: `"name": "@hefesto/ui"`, sigue `"private": true` (solo impide `npm publish`), descripción nueva
  (componentes React y Astro del sistema de diseño, más la reja de accesibilidad), **sin** script `prepare`, y:
  ```json
  "exports": {
    ".": "./resources/js/react/index.ts",
    "./react": "./resources/js/react/index.ts",
    "./astro/*": "./resources/js/astro/*",
    "./css/*": "./resources/css/components/*",
    "./tokens.css": "./resources/css/hefesto-ui.css",
    "./components.css": "./resources/css/hefesto-ui-components.css",
    "./contracts/*": "./contracts/*"
  },
  "files": ["resources/js/react", "resources/js/astro", "resources/css", "contracts"],
  "peerDependencies": { "react": "^19.0.0", "react-dom": "^19.0.0" },
  "peerDependenciesMeta": { "react": { "optional": true }, "react-dom": { "optional": true } }
  ```
  Scripts nuevos: `"typecheck": "tsc --noEmit"`, `"test:js": "vitest run"`,
  `"build:react": "vite build --config vite.react.config.ts"`. `files` es también una lista blanca de seguridad: lo que
  no está ahí no viaja en una instalación por git (ni `tests/`, ni `src/`, ni un `.env` olvidado).
- `tsconfig.json`: `strict`, `jsx: react-jsx`, `module: ESNext`, `moduleResolution: bundler`, `resolveJsonModule`,
  `noEmit`, `skipLibCheck`, `lib: ["ES2022","DOM","DOM.Iterable"]`, `include: ["resources/js/react", "tests/js/react",
  "vitest.config.ts", "vite.react.config.ts"]`.
- `vitest.config.ts`: `plugins: [react()]`, `test.environment: 'jsdom'`, `test.include: ['tests/js/**/*.test.{ts,tsx}']`.
- `vite.react.config.ts`: modo librería, entrada `resources/js/react/index.ts`, formato `es`, `fileName: 'hefesto-ui'`,
  `outDir: 'dist'`, `build.rolldownOptions.external: ['react', 'react-dom', 'react/jsx-runtime']`. `dist/` solo
  alimenta `/design-sync` y está en `.gitignore`.
- `Button.tsx` (marcado y comportamiento; el CSS no se escribe: `import '../../css/components/button.css';` relativo,
  que funciona igual con alias, copia en `vendor/` o paquete en `node_modules`):
  - Exporta `BUTTON_VARIANTS`, `BUTTON_SIZES`, `BUTTON_TYPES` y `BUTTON_PROPS =
    ['variant','size','href','icon','type','disabled','loading'] as const`; los tipos `ButtonVariant`, `ButtonSize`,
    `ButtonType` salen de esas constantes (`(typeof X)[number]`) y `ButtonProps` = props propias + atributos HTML del
    elemento sin las propias. Una comprobación de tipos en el archivo falla `tsc` si las claves de las props propias
    no son exactamente `BUTTON_PROPS` (p. ej. `type Igual<A,B>=…; export const PROPS_AL_DIA: Igual<keyof Propias,
    (typeof BUTTON_PROPS)[number]> = true;`).
  - Rinde `<a>` con `href` y `<button type={type}>` sin él. Clases en el orden del contrato; `className` del consumidor
    al final. Tamaño desconocido → `md`. Inactivo (`disabled || loading`): `<button disabled aria-disabled="true">`, o
    `<a role="link" aria-disabled="true">` **sin** `href`; además `onClick` no se llama (guarda propia: `pointer-events`
    no protege de un clic sintético). `loading`: `aria-busy="true"` y `<span className="hf-btn__spinner"
    aria-hidden="true" />` antes del ícono. Ícono: `<span className="hf-btn__icon" aria-hidden="true">{icon}</span>`.
    Un `aria-disabled` del consumidor pasa tal cual, sin `hf-btn--inactivo`. Nunca `style` propio. Sin `useEffect`.
  - `index.ts` reexporta `Button`, los tipos y las constantes.

**Test (escribir primero en `tests/js/react/Button.test.tsx`):**

```tsx
import { afterEach, describe, expect, it, vi } from 'vitest';
import { cleanup, fireEvent, render } from '@testing-library/react';
import axe from 'axe-core';
import contrato from '../../../contracts/button.json';
import {
  BUTTON_PROPS,
  BUTTON_SIZES,
  BUTTON_TYPES,
  BUTTON_VARIANTS,
  Button,
  type ButtonProps,
} from '../../../resources/js/react';

type Esperado = {
  tag: 'button' | 'a';
  classes: string[];
  attrs: Record<string, string>;
  present: string[];
  absent: string[];
  spinner: boolean;
  icon: boolean;
};
type Caso = { name: string; props: Record<string, string | boolean>; text: string; expect: Esperado };
type Prop = { stacks: string[]; values?: string[] };

const casos = contrato.cases as Caso[];
const props = contrato.props as Record<string, Prop>;

/** El mismo SVG que `contrato.fixtures.icon`, escrito en JSX. */
const Icono = () => (
  <svg viewBox="0 0 24 24" focusable="false">
    <path d="M5 12h14M12 5l7 7-7 7" fill="none" stroke="currentColor" strokeWidth="1.5" />
  </svg>
);

function propsDe(caso: Caso): ButtonProps {
  const { icon, ...resto } = caso.props;
  return { ...(resto as ButtonProps), ...(icon ? { icon: <Icono /> } : {}) };
}

afterEach(cleanup);

describe('<Button> contra contracts/button.json', () => {
  it.each(casos.map((c) => [c.name, c] as const))('caso %s', (_nombre, caso) => {
    const { container } = render(<Button {...propsDe(caso)}>{caso.text}</Button>);
    const el = container.firstElementChild as HTMLElement;
    const e = caso.expect;

    expect(el.localName).toBe(e.tag);
    expect([...el.classList].sort()).toEqual([...e.classes].sort());
    expect(el.getAttribute('class')?.startsWith(`hf-btn hf-btn--${(caso.props.variant as string) ?? 'primary'} `)).toBe(true);
    for (const [k, v] of Object.entries(e.attrs)) expect(el.getAttribute(k), k).toBe(v);
    for (const k of e.present) expect(el.hasAttribute(k), `falta ${k}`).toBe(true);
    for (const k of e.absent) expect(el.hasAttribute(k), `sobra ${k}`).toBe(false);
    expect(el.textContent?.replace(/\s+/g, ' ').trim()).toBe(caso.text);
    expect(el.querySelector('.hf-btn__spinner[aria-hidden="true"]') !== null).toBe(e.spinner);
    expect(el.querySelector('.hf-btn__icon[aria-hidden="true"] svg') !== null).toBe(e.icon);
  });

  it('las props y sus valores son los del contrato para React', () => {
    const delContrato = Object.entries(props)
      .filter(([, p]) => p.stacks.includes('react'))
      .map(([n]) => n)
      .sort();

    expect([...BUTTON_PROPS].sort()).toEqual(delContrato);
    expect([...BUTTON_VARIANTS]).toEqual(props.variant.values);
    expect([...BUTTON_SIZES]).toEqual(props.size.values);
    expect([...BUTTON_TYPES]).toEqual(props.type.values);
  });

  it('un inactivo no llama a onClick, tampoco el enlace', () => {
    const alClic = vi.fn();
    const { getByText } = render(
      <>
        <Button disabled onClick={alClic}>Guardar</Button>
        <Button loading onClick={alClic}>Guardando</Button>
        <Button href="/clientes" disabled onClick={alClic}>Ver clientes</Button>
      </>,
    );

    for (const texto of ['Guardar', 'Guardando', 'Ver clientes']) fireEvent.click(getByText(texto));
    expect(alClic).not.toHaveBeenCalled();
  });

  it('activo llama a onClick una vez y deja pasar lo del consumidor', () => {
    const alClic = vi.fn();
    const { getByRole } = render(
      <Button onClick={alClic} className="extra" data-prueba="x" aria-describedby="ayuda">Guardar</Button>,
    );
    const boton = getByRole('button', { name: 'Guardar' });

    fireEvent.click(boton);
    expect(alClic).toHaveBeenCalledTimes(1);
    expect(boton.className).toBe('hf-btn hf-btn--primary hf-btn--md extra');
    expect(boton.getAttribute('data-prueba')).toBe('x');
    expect(boton.getAttribute('aria-describedby')).toBe('ayuda');
  });

  it('un aria-disabled del consumidor no cambia de clase ni pierde la variante', () => {
    const { container } = render(<Button variant="danger" aria-disabled="true">Eliminar</Button>);
    const el = container.firstElementChild as HTMLElement;

    expect(el.classList.contains('hf-btn--danger')).toBe(true);
    expect(el.classList.contains('hf-btn--inactivo')).toBe(false);
    expect(el.hasAttribute('disabled')).toBe(false);
  });

  it('axe no encuentra infracciones en ningún caso (el contraste se mide en el navegador, Tarea 8)', async () => {
    const { container } = render(
      <main>
        {casos.map((c) => (
          <p key={c.name}>
            <Button {...propsDe(c)}>{c.text}</Button>
          </p>
        ))}
      </main>,
    );
    const resultado = await axe.run(container, { rules: { 'color-contrast': { enabled: false } } });

    expect(resultado.violations.map((v) => `${v.id}: ${v.nodes.length}`)).toEqual([]);
  });
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-cimientos-boton 5 --rojo '~/bin/carga-segura kit-vitest -- npm run test:js'`
- Verde: `bash $S/verificar.sh kit-cimientos-boton 5 '~/bin/carga-segura kit-vitest -- npm run test:js'`
- `bash $S/verificar.sh kit-cimientos-boton 5 'npm run typecheck'`
- `bash $S/verificar.sh kit-cimientos-boton 5 '~/bin/carga-segura kit-build -- npm run build:react && grep -q "hf-btn--danger" dist/*.css && test -s dist/hefesto-ui.js'`
- `bash $S/verificar.sh kit-cimientos-boton 5 'vendor/bin/pest tests/ContratoBotonTest.php tests/EstilosTest.php'` (Pest no se rompió por el `package.json`).

**Criterios de aceptación:** 13 casos verdes en React; `tsc` limpio; `dist/` generado y no versionado;
`git diff package.json` sin dependencias fuera de la tabla.

## Tarea 6 — El alias de Vite de una app Laravel, probado, y la página React del banco

**Archivos:** `tests/js/vite-alias/{vite.config.ts,tsconfig.json,claro.html,oscuro.html,main.tsx,probar-dev.mjs}`
(nuevos), `tests/navegador/paridad-armazon.css` (nuevo), `scripts/probar-alias-vite.sh` (nuevo), `package.json`
(script `"test:alias": "bash scripts/probar-alias-vite.sh"`).

**Contrato:**

- Se prueba con una **configuración Vite de prueba**, no con una app Inertia completa: lo que la spec pide verificar
  (alias, `tsconfig paths`, `server.fs.allow`, una sola copia de React) vive en Vite; Inertia no participa en la
  resolución de módulos. Si el arquitecto exige Inertia real, se anota en el informe.
- `scripts/probar-alias-vite.sh` (`set -euo pipefail`): arma `build/vite-alias/` con los archivos de
  `tests/js/vite-alias/` y una **copia** `vendor/hefesto/laravel-ui/{resources/js,resources/css,contracts,package.json}`
  (simula `composer install` en modo `dist`); corre `npx tsc -p build/vite-alias/tsconfig.json --noEmit` (los `paths`
  resuelven tipos) y `npx vite build --config build/vite-alias/vite.config.ts` con salida en
  `build/paridad-boton/react/` y `base: '/react/'`; comprueba que existan `claro.html` y `oscuro.html` y que el CSS
  emitido contenga `.hf-btn--danger` y `--hf-accent`; y al final corre
  `node build/vite-alias/probar-dev.mjs build/vite-alias`. Las dependencias salen del `node_modules` del repo (lo
  encuentra subiendo desde `build/`): no instala nada.
- `vite.config.ts` es **la configuración que el README documentará** para las apps: alias
  `@hefesto/ui/css` → `<kit>/resources/css/components`, `@hefesto/ui/tokens.css` → `<kit>/resources/css/hefesto-ui.css`,
  `/^@hefesto\/ui$/` → `<kit>/resources/js/react/index.ts` (los específicos primero), `resolve.dedupe: ['react',
  'react-dom']`, `server.fs.allow: ['.', realpathSync(kit)]`, `plugins: [react()]`, entradas `claro.html` y
  `oscuro.html`. `tsconfig.json` con `paths` `"@hefesto/ui": ["vendor/hefesto/laravel-ui/resources/js/react/index.ts"]`.
- `claro.html`/`oscuro.html` y `main.tsx` rinden **el esqueleto común del banco** (idéntico en Blade, React y Astro):
  `<html lang="es" data-hf-theme="light|dark" class="dark (solo oscuro)">`, `<main id="hf-contenido"><section
  data-banco="button">` y por cada caso del contrato `<p data-caso="{name}"><span id="antes-{name}"
  tabindex="-1">·</span> {botón}</p>`. Importan `@hefesto/ui/tokens.css` y `paridad-armazon.css`
  (`body{margin:0;padding:24px;background:var(--hf-bg);color:var(--hf-text);font-family:var(--hf-font-sans)}
  [data-caso]{margin:0 0 16px} [data-caso]>span{display:inline-block;width:8px}`); los casos salen del JSON del
  contrato, con el ícono en JSX igual al de la Tarea 5.
- `probar-dev.mjs` prueba el modo **enlace simbólico** (repositorio `path` de Composer): crea
  `vendor-enlace/hefesto/laravel-ui` → raíz del repo, levanta dos servidores de desarrollo de Vite con la API
  (`createServer`, `configFile: false`, `root` = la app, puerto libre pedido a `net`) y pide
  `/@fs<ruta real>/resources/css/components/button.css`: con `fs.allow: [app, rutaReal]` tiene que dar **200**; con
  `fs.allow: [app]`, **403** (prueba que la línea de `fs.allow` hace falta). Imprime
  `dev con fs.allow=200 sin fs.allow=403`, sale con 1 si no; cierra cada servidor en `finally`.

**Test:** el propio script es la prueba (contrato punto por punto arriba). Su salida esperada, en este orden:
`tsc ok`, `build ok: claro.html oscuro.html`, `css ok`, `dev con fs.allow=200 sin fs.allow=403`.

**Verificación:**

- Rojo (sin los archivos): `bash $S/verificar.sh kit-cimientos-boton 6 --rojo '~/bin/carga-segura kit-alias -- npm run test:alias'`
- Verde: `bash $S/verificar.sh kit-cimientos-boton 6 '~/bin/carga-segura kit-alias -- npm run test:alias'`

**Criterios de aceptación:** los dos modos funcionan; si alguno no funciona tal cual (por ejemplo, React duplicado o
el 403 no aparece), el constructor escribe `bloqueo.md` con la salida y **no** cambia la técnica: la spec dice que
se vuelve a ella.

## Tarea 7 — `Button.astro` y un proyecto Astro mínimo que instala el paquete como lo haría git

**Versiones** (misma fuente y regla que la Tarea 5): `astro` 7.4.12 (Node `>=22.23.4`; el local es 22.23.4),
`@astrojs/react` 7.1.9 (peer `react ^19`; trae `@vitejs/plugin-react ^6.2.1`), `react`/`react-dom` 19.3.1. Solo
dentro del proyecto de prueba, **no** en el `package.json` del repo.

**Archivos:** `resources/js/astro/Button.astro` (nuevo), `tests/js/astro-minimo/{package.json,astro.config.mjs,
src/layouts/Banco.astro,src/pages/claro.astro,src/pages/oscuro.astro,verificar.mjs}` (nuevos),
`scripts/probar-astro.sh` (nuevo), `package.json` (script `"test:astro": "bash scripts/probar-astro.sh"`).

**Contrato:**

- `Button.astro`: mismas props que React salvo `icon`, que es el slot con nombre `icon` (sin `set:html`: un `set:html`
  con entrada ajena es XSS); `class` del consumidor al final; resto de atributos con `{...rest}`. Marcado, clases,
  ARIA e indicador idénticos al contrato. `import '../../css/components/button.css';` relativo. Sin `<script>` ni
  `<style>` propios (no hay JS en el cliente; nada de `data-astro-cid-*`).
- `tests/js/astro-minimo/package.json`: `"@hefesto/ui": "file:./hefesto-ui.tgz"` y las versiones de arriba, exactas.
  `astro.config.mjs`: `integrations: [react()]`, `base: '/astro'`, `vite: { ssr: { noExternal: ['@hefesto/ui'] } }`,
  salida estática. `Banco.astro` importa `@hefesto/ui/tokens.css` y el armazón, y escribe el esqueleto común
  (Tarea 6). Las páginas recorren los casos de `@hefesto/ui/contracts/button.json` con
  `@hefesto/ui/astro/Button.astro`, y agregan un caso extra `<p data-caso="isla">` con el `Button` de React importado de
  `@hefesto/ui` como isla `client:visible` (prueba `@astrojs/react` y la hidratación).
- `scripts/probar-astro.sh` (`set -euo pipefail`): copia el proyecto a `build/astro-minimo/`; `npm pack` del repo a
  esa carpeta como `hefesto-ui.tgz` (es lo que hace npm con una dependencia git); **comprueba que el tarball no traiga
  nada fuera de `files`** (`tar -tzf … | grep -E '^package/(tests|src|vendor|workbench|\.env|scripts)'` vacío);
  `npm install --no-audit --no-fund --no-package-lock`; `npx astro build`;
  `node tests/js/astro-minimo/verificar.mjs build/astro-minimo/dist contracts/button.json`; copia `dist/` a
  `build/paridad-boton/astro/`.

**Test (`tests/js/astro-minimo/verificar.mjs`, escribirlo primero):**

```js
// Verifica el HTML estático que construyó Astro contra el contrato del botón.
import { readFileSync, readdirSync, statSync } from 'node:fs';
import { join } from 'node:path';
import { JSDOM } from 'jsdom';

const [, , dist, rutaContrato] = process.argv;
const contrato = JSON.parse(readFileSync(rutaContrato, 'utf8'));
const fallos = [];

function archivos(dir) {
  return readdirSync(dir).flatMap((n) => {
    const r = join(dir, n);
    return statSync(r).isDirectory() ? archivos(r) : [r];
  });
}

const todos = archivos(dist);
const cssDelBuild = todos.filter((r) => r.endsWith('.css')).map((r) => readFileSync(r, 'utf8')).join('\n');

for (const pagina of ['claro', 'oscuro']) {
  const ruta = todos.find((r) => r.endsWith(join(pagina, 'index.html')) || r.endsWith(`${pagina}.html`));
  if (!ruta) {
    fallos.push(`${pagina}: no hay HTML`);
    continue;
  }
  const doc = new JSDOM(readFileSync(ruta, 'utf8')).window.document;
  const css = cssDelBuild + [...doc.querySelectorAll('style')].map((s) => s.textContent).join('\n');
  if (!css.includes('.hf-btn--danger')) fallos.push(`${pagina}: el CSS del botón no llegó al build`);
  if (!css.includes('--hf-accent')) fallos.push(`${pagina}: los tokens no llegaron al build`);
  if (!doc.querySelector('[data-caso="isla"] astro-island')) fallos.push(`${pagina}: falta la isla de React`);

  for (const caso of contrato.cases) {
    const nodos = doc.querySelectorAll(`[data-caso="${caso.name}"] > .hf-btn`);
    if (nodos.length !== 1) {
      fallos.push(`${pagina}/${caso.name}: ${nodos.length} botones`);
      continue;
    }
    const el = nodos[0];
    const e = caso.expect;
    const variante = caso.props.variant ?? 'primary';
    if (el.localName !== e.tag) fallos.push(`${pagina}/${caso.name}: etiqueta ${el.localName}`);
    if ([...el.classList].sort().join(' ') !== [...e.classes].sort().join(' ')) fallos.push(`${pagina}/${caso.name}: clases «${el.className}»`);
    if (!el.getAttribute('class').startsWith(`hf-btn hf-btn--${variante} `)) fallos.push(`${pagina}/${caso.name}: orden de clases`);
    for (const [k, v] of Object.entries(e.attrs)) if (el.getAttribute(k) !== v) fallos.push(`${pagina}/${caso.name}: ${k}=${el.getAttribute(k)}`);
    for (const k of e.present) if (!el.hasAttribute(k)) fallos.push(`${pagina}/${caso.name}: falta ${k}`);
    for (const k of e.absent) if (el.hasAttribute(k)) fallos.push(`${pagina}/${caso.name}: sobra ${k}`);
    if (el.textContent.replace(/\s+/g, ' ').trim() !== caso.text) fallos.push(`${pagina}/${caso.name}: texto`);
    if ((el.querySelector('.hf-btn__spinner[aria-hidden="true"]') !== null) !== e.spinner) fallos.push(`${pagina}/${caso.name}: indicador`);
    if ((el.querySelector('.hf-btn__icon[aria-hidden="true"] svg') !== null) !== e.icon) fallos.push(`${pagina}/${caso.name}: ícono`);
    if ([...el.attributes].some((a) => a.name.startsWith('data-astro-cid'))) fallos.push(`${pagina}/${caso.name}: CSS con alcance de Astro`);
  }
}

if (fallos.length) {
  console.error(fallos.join('\n'));
  process.exit(1);
}
console.log(`astro: ${contrato.cases.length} casos ok en claro y oscuro, isla presente`);
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-cimientos-boton 7 --rojo '~/bin/carga-segura kit-astro -- npm run test:astro'`
- Verde: `bash $S/verificar.sh kit-cimientos-boton 7 '~/bin/carga-segura kit-astro -- npm run test:astro'`
  (necesita red para `npm install`).

**Criterios de aceptación:** `astro build` pasa con el paquete instalado desde el tarball, `ssr.noExternal` y
`@astrojs/react`; el tarball solo trae lo de `files`. Si no funciona tal cual: `bloqueo.md`, sin otra técnica.

## Tarea 8 — Banco de paridad visual: Blade es la referencia, React y Astro se comparan

**Archivos:** `tests/Helpers/BancoDeParidad.php` (nuevo), `tests/ParidadBotonNavegadorTest.php` (nuevo),
`tests/navegador/paridad.py` (nuevo, genérico por componente: `--componente button`), `package.json`
(`"banco:paridad": "npm run test:alias && npm run test:astro && vendor/bin/pest tests/ParidadBotonNavegadorTest.php"`).

Mismo patrón que `tests/navegador/boton-estados.py` + `tests/BotonEstadosNavegadorTest.php` (lección 9).

**`ParidadBotonNavegadorTest.php`:**

1. `genera la referencia Blade en build/paridad-boton/blade/`: con `bladeDeCaso()` escribe `claro.html` y `oscuro.html`
   con el esqueleto común (Tarea 6), los tokens de `cssHefestoUi()` y `paridad-armazon.css` en `<style>`, y el
   `<style>` del componente que emite el `@once`. Corre siempre (no necesita navegador).
2. `en Chromium, React y Astro rinden el botón igual que Blade`: se salta sin `.venv-a11y/bin/python` (mensaje como el
   del banco del botón). Con Python presente, si falta `build/paridad-boton/react/claro.html` o
   `build/paridad-boton/astro/` **falla** («corre `npm run test:alias` y `npm run test:astro`»): no se salta.
   Corre `paridad.py build/paridad-boton --componente button --capturas build/paridad-boton/capturas`; exige código 0,
   **8** líneas `paridad ` (2 stacks × 2 temas × 2 anchos) y **12** capturas (3 stacks × 2 temas × 2 anchos).

**`paridad.py` mide en Chromium, para cada stack × tema (claro, oscuro) × ancho (1440×900 y 390×844):**

1. Sirve `build/paridad-boton/` con `http.server` en `127.0.0.1` y puerto libre, en un hilo que se apaga en `finally`.
   Rutas: `/blade/claro.html`, `/react/claro.html`, `/astro/claro/` (y oscuro). Sale con 2 si falta algún stack.
2. Contexto con `reduced_motion="reduce"` (el indicador no gira y la transición dura `0s`); capturas con
   `animations="disabled"`. En Astro espera a que la isla esté hidratada (sin atributo `ssr` en `astro-island`).
3. Cada caso del contrato aparece **una vez** como `[data-caso=<nombre>] > .hf-btn` en los tres stacks.
4. **Estilos computados** del `.hf-btn` de cada caso, comparados con Blade como cadena exacta: `display`,
   `align-items`, `justify-content`, `gap`, `padding-top/right/bottom/left`, `font-family`, `font-size`, `font-weight`,
   `line-height`, `color`, `background-color`, `border-top-width`, `border-top-style`, `border-top-color` (y los otros
   tres lados), `border-radius`, `cursor`, `text-decoration-line`, `transition-property`, `transition-duration`,
   `box-shadow`, `transform`, `pointer-events`, `width`, `height`; del `.hf-btn__spinner` (si existe) `display`,
   `width`, `height`, `animation-name`; del `.hf-btn__icon svg` (si existe) `width`, `height`. En los estados:
   **reposo**; **hover** (`mouse.move` al centro; solo los activos); **foco** (foco explícito en `#antes-<caso>` y
   `Tab`, lección 10; solo los activos) agregando `outline-style`, `outline-width`, `outline-color`, `outline-offset`;
   **presionado** (`mouse.down` sobre los activos, medir `transform`, `mouse.up`).
5. **Imagen:** recorte del rectángulo del botón ampliado 8 px por lado (para incluir el `outline`) en reposo, hover y
   foco. Las dos imágenes se comparan **dentro del navegador** (dos `<img>` con data URL a un `<canvas>`,
   `getImageData`), sin dependencias nuevas de Python. **Umbral inicial:** mismo tamaño de recorte (tolerancia 0 px
   tras redondear) y como máximo **0,5 %** de los píxeles con alguna diferencia de canal **> 24/255**. Imprime el peor
   porcentaje por página.
6. Los inactivos no reciben el foco con `Tab` desde su centinela (en los tres stacks).
7. axe-core 4.10.2 (el de `node_modules`, inyectado como en `scripts/a11y-check.py`) sobre cada página: 0 infracciones
   (aquí sí con `color-contrast`).
8. Sin desborde horizontal a 390 px, sin errores de consola, sin respuestas 4xx/5xx.
9. Captura de página completa por stack/tema/ancho en `--capturas` (`paridad-<stack>-<tema>-<ancho>.png`).
10. Una línea por comparación: `paridad <react|astro> <claro|oscuro> <1440|390>: casos=13 estilos=ok max_px=0.0012`.
    Sale con 1 y la lista de fallos si algo no cumple. Cada contexto y cada navegador se cierran en `finally`; un
    `TimeoutError` cuenta como fallo.

**Si el piloto no logra paridad** con este umbral y esta lista de propiedades: el constructor escribe `bloqueo.md`
con la salida, las capturas y el caso peor, y **no** sube el umbral, no saca propiedades de la lista ni cambia de
técnica. La spec dice que en ese caso se vuelve a ella antes de seguir.

**Verificación:**

- `bash $S/verificar.sh kit-cimientos-boton 8 'vendor/bin/pest tests/ParidadBotonNavegadorTest.php --filter=genera'` → verde.
- `bash $S/verificar.sh kit-cimientos-boton 8 '~/bin/carga-segura kit-paridad -- npm run banco:paridad'` → verde, **sin saltados**.
- `bash $S/verificar.sh kit-cimientos-boton 8 '~/bin/carga-segura kit-nav -- vendor/bin/pest tests/BotonEstadosNavegadorTest.php'` → verde.

**Criterios de aceptación:** 8 comparaciones en verde, 12 capturas, ningún navegador vivo al terminar
(`pgrep -f chrom` vacío).

## Tarea 9 — CI, `DESIGN.md` §7, README y CHANGELOG

**Archivos:** `.github/workflows/ci.yml`, `DESIGN.md` (§7 reescrita), `README.md`, `CHANGELOG.md`,
`tests/DocumentacionKitTest.php` (nuevo).

**Contrato:**

- `ci.yml`: después de `npm ci` y antes de `Pest`, pasos con nombre: `Tipos (tsc)` → `npm run typecheck`;
  `Vitest (React)` → `npm run test:js`; `Build de React` → `npm run build:react`; `Alias de Vite` →
  `npm run test:alias`; `Astro mínimo` → `npm run test:astro`. Se mantiene `node-version: '22'` (Astro pide
  `>=22.23.4`). El CI no instala navegadores: la paridad visual no bloquea ahí; bloquea en la revisión del arquitecto
  con la evidencia de la Tarea 8. Se escribe como deuda en el CHANGELOG. Permisos (`contents: read`) sin cambios.
- `DESIGN.md` §7, título nuevo «Lo que el componente necesita viaja con él». Conserva la historia del panel sin tokens
  (`:179-182`) y la regla. Dice: el CSS de un componente migrado vive en `resources/css/components/<nombre>.css` (solo
  `var(--hf-*)`, estado por atributo o clase); Blade lo entrega en su bloque `@once` con
  `<style{!! Nonce::attr() !!}>{!! Estilos::de('<nombre>') !!}</style>` (lista blanca, sin rutas), React y Astro lo
  importan desde el componente; ninguna clase de un componente vive solo en una hoja global; `hefesto-ui-components.css`
  es derivada (`npm run css:componentes`) y no se edita; `filament.css` sigue llevando solo tokens; los componentes no
  migrados siguen con su `@once` en la vista (y su utilidad repetida sigue siendo correcta); en un `.css` no hay
  escapes `@@` ni la trampa de §8 de directivas en comentarios.
- `README.md`: fila del botón con la nota del contrato; sección «React (Inertia)» con la configuración de Vite de la
  Tarea 6 (alias, `dedupe`, `server.fs.allow` y cuándo hace falta: repositorio `path`) y el `paths` de `tsconfig`;
  sección «Astro» con `"@hefesto/ui": "github:buguenocesar92/hefesto-laravel-ui#vX.Y.Z"`, que el repo es privado y el
  build necesita lectura en GitHub (decisión de César), `vite.ssr.noExternal: ['@hefesto/ui']` y `@astrojs/react`
  para islas; en «Desarrollo», los scripts `typecheck`, `test:js`, `build:react`, `test:alias`, `test:astro`,
  `banco:paridad`, `css:componentes`.
- `CHANGELOG.md`, en «Sin publicar» (la versión 0.3.0 NO se publica en este carril):
  **Cambiado** — el CSS del botón vive en `resources/css/components/button.css`; el botón ya no escribe `style` en línea
  y agrega la clase de tamaño `hf-btn--sm|md|lg`; **notas de actualización**: una regla del anfitrión sobre un
  `<x-hefesto::button>` que antes perdía contra el `style` en línea ahora puede aplicarse (revisar reglas de clase sobre
  botones del kit); el `style` del consumidor sigue llegando; `package.json` se llama `@hefesto/ui`.
  **Agregado** — `Hefesto\Ui\Support\Estilos`, `contracts/button.json`, `<Button>` de React, `Button.astro`, hoja
  `hefesto-ui-components.css`, pasos de Node en el CI. **Corregido** — en colores forzados el borde del inactivo usa
  `GrayText`. **Deuda** — paridad visual fuera del CI hasta que el runner tenga navegadores; el borde de ghost/danger
  sigue sin verse (decisión de diseño pendiente).

**Test (escribir primero en `tests/DocumentacionKitTest.php`):**

```php
<?php

/*
 * Kit multistack: la regla nueva de DESIGN §7 y el camino de instalación para
 * React y Astro tienen que estar escritos, o el próximo componente vuelve a
 * copiar su CSS a otra hoja.
 */

it('DESIGN §7 describe la hoja por componente y cómo la entrega cada stack', function () {
    preg_match('/^## 7\..*?(?=^## 8\.)/ms', (string) file_get_contents(__DIR__.'/../DESIGN.md'), $m);
    $seccion = $m[0] ?? '';

    expect($seccion)->not->toBe('', 'No se encontró la §7.');
    foreach (['resources/css/components/', 'Estilos::de(', '@once', 'Nonce', 'hefesto-ui-components.css', 'filament.css'] as $aguja) {
        expect(str_contains($seccion, $aguja))->toBeTrue("La §7 no menciona {$aguja}.");
    }
    expect(str_contains($seccion, 'no hay que «arreglarlo»'))->toBeFalse('La §7 conserva el título viejo.');
});

it('el README documenta el alias de Vite y la instalación en Astro', function () {
    $readme = (string) file_get_contents(__DIR__.'/../README.md');

    foreach (['@hefesto/ui', 'fs:', 'allow', 'dedupe', 'noExternal', '@astrojs/react', 'github:buguenocesar92/hefesto-laravel-ui#v', 'npm run test:js'] as $aguja) {
        expect(str_contains($readme, $aguja))->toBeTrue("El README no menciona {$aguja}.");
    }
});

it('el CHANGELOG avisa el cambio de marcado del botón con su camino de actualización', function () {
    preg_match('/## \[Sin publicar\](.*?)(?=\n## \[)/s', (string) file_get_contents(__DIR__.'/../CHANGELOG.md'), $m);
    $sinPublicar = $m[1] ?? '';

    foreach (['button.css', 'hf-btn--md', 'style', '@hefesto/ui', 'Estilos'] as $aguja) {
        expect(str_contains($sinPublicar, $aguja))->toBeTrue("«Sin publicar» no menciona {$aguja}.");
    }
});

it('el CI corre las pruebas de JavaScript antes de Pest', function () {
    $ci = (string) file_get_contents(__DIR__.'/../.github/workflows/ci.yml');

    foreach (['npm run typecheck', 'npm run test:js', 'npm run build:react', 'npm run test:alias', 'npm run test:astro'] as $paso) {
        expect(str_contains($ci, $paso))->toBeTrue("El CI no corre {$paso}.");
        expect(strpos($ci, $paso) < strpos($ci, './vendor/bin/pest'))->toBeTrue("{$paso} va antes de Pest.");
    }
    expect($ci)->toContain('contents: read');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh kit-cimientos-boton 9 --rojo 'vendor/bin/pest tests/DocumentacionKitTest.php'`
- Verde: `bash $S/verificar.sh kit-cimientos-boton 9 'vendor/bin/pest tests/DocumentacionKitTest.php'`

**Verificación final (todo por `verificar.sh kit-cimientos-boton final`; lo pesado con `~/bin/carga-segura`):**

- `~/bin/carga-segura kit-pest -- vendor/bin/pest --compact` → 0 fallos.
- `./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores. `vendor/bin/pint --test` → limpio.
- `npm run typecheck` → limpio. `~/bin/carga-segura kit-vitest -- npm run test:js` → verde.
- `~/bin/carga-segura kit-build -- npm run build:react` → `dist/` generado, `git status` no lo muestra.
- `~/bin/carga-segura kit-paridad -- npm run banco:paridad` → verde, sin saltados (incluye `test:alias` y `test:astro`).
- `~/bin/carga-segura kit-nav -- vendor/bin/pest tests/BotonEstadosNavegadorTest.php` → verde, sin saltados.
- `~/bin/carga-segura kit-a11y -- npm run a11y:vitrina` → 0 infracciones nuevas.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto.
- `npm run css:componentes && git diff --exit-code resources/css/hefesto-ui-components.css` → sin diferencias.

**Criterios de aceptación:** todo lo anterior en verde; capturas de los tres stacks en claro y oscuro, a 1440 y 390,
en `build/paridad-boton/capturas`; ningún navegador ni servidor de Vite vivo al terminar.

## Fuera de alcance

- Los otros 13 componentes de la primera ola (Icon, BrandLogo, Badge, Card, AppShell, Sidebar, NavItem, Topbar,
  PageHeader, Stat, Alert, Skeleton, EmptyState) y los 16 íconos (diseño nuevo con parada propia ante César).
- Revivir el borde de ghost/danger, quitar `!important` del botón, reglas táctiles de 44 px (carril
  `ui-tacto-y-movil`, cuyo borrador habrá que ajustar para editar `button.css` y no el `@once`).
- `resources/js/alpine/` (el botón no lo necesita), Inertia real, `/design-sync` (lo corre César), publicación de la
  0.3.0 y su etiqueta, la llave de despliegue o token de lectura para el build de Astro y la elección entre
  dependencia git y GitHub Packages (decisión de César).
- Navegadores en el runner de CI. Cambios en `hefesto-ui.css`, `hefesto-ui-filament.css` o tokens.
- `.githooks/` y `.env`: no se tocan. Sin push, sin PR, sin merge: commits locales por tarea
  (`git commit --only -- <rutas>`), Conventional Commits en español, sin atribución a ninguna IA.

PLAN_LISTO
