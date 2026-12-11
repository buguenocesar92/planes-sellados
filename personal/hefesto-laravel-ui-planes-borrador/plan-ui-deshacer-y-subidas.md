# ui-deshacer-y-subidas — aviso con «Deshacer», receta de borrado diferido y zona de archivos con avance, cancelar y error

Carril 6 de la auditoría `~/Dev/reports/personal/hefesto-ui-auditoria-20261129.md` (P1-4, P1-5, H-11, H-12).
Repo `hefesto-laravel-ui`, rama `feature/claude-ui-deshacer-y-subidas` (worktree propio, base `origin/develop`).
Convenciones: `DESIGN.md` (§1, §6, §7, §10) y la skill `blade-livewire-design`. Livewire del vendor: **v4.4.8**
(`vendor/livewire/livewire`, llega con `filament/filament`, dependencia de desarrollo); los componentes también corren en
Livewire 3 (DESIGN §10).

## Diagnóstico

Leído en `develop` (árbol `/tmp/ai-worktrees/hefesto-laravel-ui-claude-docs-al-dia-1796015042`).

**H-12 / P1-4: el aviso no admite acción.**

- `resources/views/components/toast-host.blade.php:43-44`: el contrato del evento `hf-toast` es `tone`, `title`,
  `message` y `duration`. No hay `action`.
- `toast-host.blade.php:176-201` (`push`): arma el ítem con `{ id, tone, title, message, vida, … }` y descarta
  cualquier otra clave del detalle. `:164-174` (`vidaDe(tone, texto, pedida)`): `ok`/`info` viven entre 5 y 20 s.
  Un aviso con «Deshacer» de 5 s no alcanza a usarse con el teclado.
- `toast-host.blade.php:352-362`: el aviso tiene texto y el botón × (`.hf-toast__x`); no hay un segundo control.
- `toast-host.blade.php:381-383`: `.hf-toast__x` mide 24×24 como mínimo y no hay ninguna regla `@media (pointer: coarse)`
  en el bloque `@once` (`:367-398`).
- La única salida para «eliminar» hoy es el modal con `role="alertdialog"` (`modal.blade.php:7,29`), que es más pesado
  para el usuario que eliminar y deshacer.

**H-11 / P1-5: la zona de archivos no muestra el avance, no deja cancelar y no avisa de un error del servidor.**

- `resources/views/components/file-dropzone.blade.php:156-160`: la raíz escucha solo `dragover`, `dragleave` y `drop`.
  Ningún `livewire-upload-*`.
- `file-dropzone.blade.php:75-77` (`repintar`) y `:108-109` (mensaje de rechazo): `toFixed(2)` → «2.35 MB», con punto.
  El resto del kit escribe los números en formato chileno (coma).
- `file-dropzone.blade.php:181-191`: la lista de archivos no tiene estado (subiendo, subido, falló).
- `file-dropzone.blade.php:220-225`: `.hf-dz__quitar` mide 24×24 y no hay regla para el dedo.
- `file-dropzone.blade.php:28-30`: `wire:model` va al `<input type="file">` real. Por eso los eventos de Livewire salen
  de ese input y suben por burbuja hasta la raíz del componente.

**Lo que Livewire ya emite (comprobado en `vendor/livewire/livewire/dist/livewire.js`, v4.4.8):**

- `:678-701` `handleFileUpload`: sobre el input (con `bubbles: true`) emite `livewire-upload-start`, `-finish`,
  `-error` y `-cancel` con `detail: { id, property }`, y `livewire-upload-progress` con `detail: { progress }` (0-100,
  **sin** `property`).
- `:694-698`: con `multiple`, **todos los archivos viajan en una sola petición** (`uploadMultiple`). Livewire informa
  un solo avance por lote, no uno por archivo. El componente no puede inventar un avance por archivo. **Decisión:** se
  muestra un avance por lote y el error marca cada archivo del lote.
- `:718`: al cancelar, Livewire vacía el input (`el.value = null`). `:852-863`: `cancelUpload(name)` aborta la petición
  y dispara `livewire-upload-cancel`. `:7253`: `cancelUpload` es alias de `$cancelUpload` en v4.
- La documentación de Livewire 3 (context7, `livewire/livewire` v3.8.11, `docs/uploads.md`) documenta los mismos cinco
  eventos, `event.detail.progress` y `$wire.cancelUpload('photo')` desde Alpine. **Se usa `$wire.cancelUpload(...)`**,
  que existe en las dos versiones.
- `:15715-15741` `registerListeners`: un `#[On('x')]` de Livewire escucha `x` **en `window`** y llama a la acción con
  `e.detail` como parámetros con nombre. Por eso un aviso que hace `window.dispatchEvent(new CustomEvent('restaurar-cliente',
  { detail: { id: 42 } }))` llega a `#[On('restaurar-cliente')] restaurar(int $id)` sin que el kit necesite código de
  Livewire.

**Consumidores internos (lección 3):**

- `workbench/resources/views/formulario.blade.php:11`: `<x-hefesto::file-dropzone name="archivo" wire:model="archivo" />`.
  `formulario-tramite.blade.php:100` lo nombra en un comentario. No hay ningún `<x-hefesto::toast-host` en
  `resources/views` ni en `src`. `README.md:202-203,217,266` documenta los dos componentes.
- Pruebas que leen la **fuente** con expresiones regulares:
  - `tests/AvisosFlotantesTest.php`: `:43-57` (fuente y CSS), `:87-92` (`aperturaDelAviso`: el primer `<div>` dentro de
    `<template x-for="item in items">` tiene que seguir siendo el aviso), `:117-122` (`aperturaDelBotonDeCerrar`, por
    `class="hf-toast__x"`), `:452` (sin colores literales) y `:616-632`. **Esta última contraprueba reescribe
    `vidaDe(tone, texto, pedida)` con una regex. La firma de `vidaDe` no se toca.** `:976-1008`: el banco de navegador
    existente exige exactamente 4 líneas `transición(reduce)=0s`. No se edita `tests/navegador/avisos-flotantes.py`.
  - `tests/ZonaArchivosAccesibleTest.php`: `:40-51` (fuente y CSS), `:66-120` (ningún texto del anfitrión dentro de una
    expresión de Alpine), `:148-171` (una sola región viva, fuera del `<label>`), `:247-262` (sin colores literales),
    `:268-303` (contraste del error), `:310-321` (props públicas sin cambios), `:332-357` (id estable).
  - `tests/ComponentesLivewireTest.php:27-28`, `tests/FormularioDeTramiteTest.php:144,790,879`,
    `tests/GeneraVitrinaTest.php:60,220,270`: renderizan los dos componentes y tienen que seguir en verde sin cambios.
- `tests/Pest.php` y `ArchivosDePruebaIndependientesTest.php:174`: **ningún archivo de prueba llama funciones de otro.**
  Las pruebas nuevas del aviso van **al final de `tests/AvisosFlotantesTest.php`**, porque usan sus ayudantes
  (`ejecutaEnElHost`, `xDataDeAvisos`, …). Las de la zona van a un archivo nuevo con ayudantes de nombre propio.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No.** Son dos componentes Alpine que ganan un campo de estado y tres o cuatro métodos. La acción
del aviso es un evento DOM con nombre y datos. Command (https://refactoring.guru/design-patterns/command) se aplica
cuando hay que «parametrizar objetos con operaciones, encolarlas o deshacerlas». Aquí el «deshacer» vive en el servidor
(la receta) y el cliente solo emite un evento. Meter un objeto comando en el navegador sería ceremonia sin beneficio y
abriría la puerta a ejecutar algo distinto de un evento con nombre fijo, que es justo lo que la seguridad prohíbe.

## Tarea 1: el aviso acepta una acción («Deshacer»)

**Archivos:** `resources/views/components/toast-host.blade.php`, `tests/AvisosFlotantesTest.php` (sección nueva al
final), `README.md` (fila de `toast-host`, `:203` y `:266`).

**Contrato:**

- El detalle de `hf-toast` acepta una clave opcional `action: { label, event, payload? }`. Desde Livewire:
  `$this->dispatch('hf-toast', tone: 'ok', message: 'Cliente eliminado.', action: ['label' => 'Deshacer', 'event' => 'restaurar-cliente', 'payload' => ['id' => 42]]);`.
  Sin `action` todo sigue exactamente igual (compatibilidad).
- Método nuevo `accionDe(a)` en el `x-data`. Devuelve `{ label, event, payload }` o `null`. **Si algo falla, se
  descarta la acción entera y el aviso sale sin botón:**
  - `a` tiene que ser un objeto plano (`Object.prototype.toString.call(a) === '[object Object]'`).
  - `label`: `String(...).trim()`, de 1 a 40 caracteres.
  - `event`: tipo `string` que cumpla `/^[a-z][a-z0-9._-]{0,63}$/`. Se rechazan los que empiezan por `hf-toast` (el
    aviso se dispararía a sí mismo en bucle) y por `livewire` (eventos internos). La regex ya excluye `:`, espacios y
    mayúsculas.
  - `payload`: si es `undefined` o `null` pasa a `{}`. Si no, tiene que ser un objeto plano con un máximo de 10 claves.
    Cada clave cumple `/^[A-Za-z_][A-Za-z0-9_]{0,63}$/` y no es `__proto__`, `constructor` ni `prototype`. Cada valor
    es `string` (≤ 200 caracteres), `number` finito, `boolean` o `null`. Nada anidado. Se copia a un objeto nuevo.
- `push()` guarda `action: this.accionDe(d.action)` en el ítem. **La firma de `vidaDe(tone, texto, pedida)` no
  cambia.** El piso se aplica después: `const base = this.vidaDe(tone, texto, pedida); const vida = accion && base > 0 ? Math.max(this.pisoAccion, base) : base;`,
  con `pisoAccion: 10000`. Un aviso con acción vive al menos 10 s. Sigue la pausa al puntero y al foco, y
  `duration: 0`, `danger` y `warn` siguen sin autocierre (WCAG 2.2.1).
- Anuncio: si hay acción, a la región va `texto + ' ' + avisoDeAccion + ' ' + label + '.'`. `avisoDeAccion` llega por
  `@js(__('Acción disponible en el aviso:'))`, igual que `rotulos`. Así quien usa lector de pantalla sabe que hay un
  botón que buscar.
- Marcado, entre el `<div style="min-width:0;flex:1;">` del texto y el botón ×:
  `<template x-if="item.action"><button type="button" class="hf-toast__accion" :aria-describedby="idMensaje(item.id)" @click="ejecutar(item.id)" x-text="item.action.label"></button></template>`.
  Va antes del ×, así que Tab llega primero a la acción. Sin `tabindex`. El primer elemento del `x-for` sigue siendo el
  `<div class="hf-toast">` (`aperturaDelAviso`).
- `ejecutar(id)`: busca el ítem. Si no existe o no tiene acción, no hace nada. Si existe, hace
  `window.dispatchEvent(new CustomEvent(it.action.event, { detail: Object.assign({}, it.action.payload) }))` y luego
  `descartar(id)`. El foco se devuelve con el mecanismo actual. Como el ítem ya no existe, un segundo clic no dispara
  nada.
- CSS en el `@once` (DESIGN §7, solo tokens):
  - `.hf-toast__accion`: `flex-shrink:0; min-height:24px; padding:3px 10px; font:inherit; font-size:12.5px; font-weight:700; color:var(--hf-text); background:var(--hf-surface-2); border:1px solid var(--hf-border-2); border-radius:var(--hf-radius-sm); cursor:pointer; transition:background var(--hf-dur) var(--hf-ease);`
  - `:hover` con `background:var(--hf-surface-3)`.
  - `:focus-visible` igual que `.hf-toast__x` (`outline:3px solid var(--hf-focus, var(--hf-accent, #767676)); outline-offset:2px`).
  - `@media (pointer: coarse) { .hf-toast__accion, .hf-toast__x { min-height:44px; min-width:44px; } }`. Las clases no
    llevan `style` en línea, así que no hace falta `!important` (lección 7).
  - Texto en `--hf-text`: el contraste lo da el par texto/superficie del tema y el estado no depende del color (el botón
    tiene texto).

**Seguridad: el vector y cómo se cierra.** El detalle de `hf-toast` lo puede emitir cualquier script de la página, y un
`message` o `label` puede traer datos de un usuario (por ejemplo, el nombre de un cliente). (1) Inyección de HTML: todo
se pinta con `x-text`. Ni `x-html` ni `innerHTML`. (2) Ejecución arbitraria: la acción **no** es una función, una URL
ni una expresión. Es el nombre de un evento validado por lista blanca más datos escalares, y se emite con
`dispatchEvent`. Nunca `eval`, `new Function`, `location` ni `href`. (3) Contaminación del prototipo: el payload se
copia clave por clave, rechazando `__proto__`, `constructor` y `prototype`. (4) Disparar eventos internos ajenos: se
rechazan `livewire*` y `hf-toast*`. (5) IDOR: el payload es dato del cliente. Quien lo reciba en el servidor tiene que
autorizar (lo exige la receta de la Tarea 3).

**Test (agregar al final de `tests/AvisosFlotantesTest.php`):**

```php
// ---------------------------------------------------------------------------
// 7. El aviso con acción («Deshacer»): H-12 / P1-4 de la auditoría del 2026-11-29
// ---------------------------------------------------------------------------

it('un aviso con acción la guarda saneada y la ejecuta como evento de ventana con su payload, una sola vez', function () {
    $r = ejecutaEnElHost(<<<'JS'
        const disparados = [];
        window.dispatchEvent = (e) => { disparados.push({ tipo: e.type, detalle: e.detail }); return true; };
        s.push({ tone: 'ok', message: 'Cliente eliminado.', action: { label: '  Deshacer ', event: 'restaurar-cliente', payload: { id: 42 } } });
        const it = s.items[0];
        const accion = it.action ? { label: it.action.label, event: it.action.event } : null;
        s.ejecutar(it.id);
        s.ejecutar(it.id);
        return { accion, disparados, quedan: s.items.length };
        JS, xDataDeAvisos());

    expect($r['accion'])->toBe(['label' => 'Deshacer', 'event' => 'restaurar-cliente']);
    expect($r['disparados'])->toBe([['tipo' => 'restaurar-cliente', 'detalle' => ['id' => 42]]],
        'La acción tiene que emitirse UNA vez, en window, con el payload como detalle: así la oye un #[On] de Livewire.');
    expect($r['quedan'])->toBe(0, 'Al ejecutar la acción el aviso se cierra.');
});

it('una acción mal formada o peligrosa se descarta entera y el aviso sale igual, sin botón', function () {
    $r = ejecutaEnElHost(<<<'JS'
        const casos = {
            sinEtiqueta: { event: 'restaurar-cliente' },
            etiquetaLarga: { label: 'x'.repeat(41), event: 'restaurar-cliente' },
            eventoConEspacios: { label: 'Deshacer', event: 'restaurar cliente' },
            eventoLivewire: { label: 'Deshacer', event: 'livewire:navigate' },
            eventoLivewireSinDosPuntos: { label: 'Deshacer', event: 'livewire-upload-cancel' },
            eventoDelPropioHost: { label: 'Deshacer', event: 'hf-toast' },
            eventoFuncion: { label: 'Deshacer', event: () => 1 },
            payloadAnidado: { label: 'Deshacer', event: 'restaurar-cliente', payload: { id: { x: 1 } } },
            payloadArreglo: { label: 'Deshacer', event: 'restaurar-cliente', payload: [1, 2] },
            payloadFuncion: { label: 'Deshacer', event: 'restaurar-cliente', payload: { f: () => 1 } },
            payloadProto: { label: 'Deshacer', event: 'restaurar-cliente', payload: JSON.parse('{"__proto__": {"x": 1}}') },
            payloadTexto: { label: 'Deshacer', event: 'restaurar-cliente', payload: 'id=42' },
            accionTexto: 'alert(1)',
        };
        return Object.fromEntries(Object.entries(casos).map(([k, a]) => {
            s.items = [];
            s.push({ tone: 'ok', message: 'Cliente eliminado.', action: a });
            return [k, s.items.length === 1 ? s.items[0].action : 'sin-aviso'];
        }));
        JS, xDataDeAvisos());

    foreach ($r as $caso => $accion) {
        expect($accion)->toBeNull("El caso `{$caso}` dejó una acción (o se perdió el aviso): la acción mal formada se descarta entera, el aviso no.");
    }
});

it('un aviso con acción no se autocierra antes de 10 s, ni aunque el emisor pida menos', function () {
    $r = ejecutaEnElHost(<<<'JS'
        const accion = { label: 'Deshacer', event: 'restaurar-cliente', payload: { id: 1 } };
        s.push({ tone: 'ok', message: 'Cliente eliminado.', action: accion });
        s.push({ tone: 'ok', message: 'Cliente eliminado.', duration: 5000, action: accion });
        s.push({ tone: 'ok', message: 'Guardado.' });
        avanzar(9999);
        const a = s.items.length;
        avanzar(2);
        const b = s.items.length;
        s.push({ tone: 'ok', message: 'Cliente eliminado.', duration: 0, action: accion });
        s.push({ tone: 'danger', message: 'No se pudo eliminar.', action: accion });
        avanzar(600000);
        return [a, b, s.items.length];
        JS, xDataDeAvisos());

    expect($r)->toBe([2, 0, 2],
        'Con acción: al menos 10 s (WCAG 2.2.1); el aviso sin acción sigue en su piso de 5 s; duration 0 y danger no se autocierran.');
});

it('el anuncio dice que el aviso trae una acción y cómo se llama', function () {
    $texto = ejecutaEnElHost(<<<'JS'
        s.push({ tone: 'ok', message: 'Cliente eliminado.', action: { label: 'Deshacer', event: 'restaurar-cliente' } });
        avanzar(100);
        return regiones.polite.textContent;
        JS, xDataDeAvisos());

    expect($texto)->toContain('Cliente eliminado.')
        ->and($texto)->toContain('Acción disponible en el aviso: Deshacer.');
});

it('el botón de la acción se pinta con x-text, entra al orden de Tab antes del cierre y mide 44 px con el dedo', function () {
    $html = avisosFlotantesRendidos();

    expect(preg_match('/<button\b(?=[^>]*\bclass="hf-toast__accion")(?=[^>]*\btype="button")(?=[^>]*\bx-text="item\.action\.label")[^>]*>/', $html))
        ->toBe(1, 'Falta el botón de la acción, o no es type="button", o no pinta su texto con x-text.');
    expect(preg_match('/<button\b[^>]*hf-toast__accion[^>]*tabindex/', $html))->toBe(0, 'La acción no saca su botón del orden de Tab.');
    expect(strpos($html, 'hf-toast__accion'))->toBeLessThan(strpos($html, 'class="hf-toast__x"'),
        'La acción va antes del ×: Tab llega primero a lo que el aviso ofrece.');

    $fuente = fuenteAvisosFlotantes();
    expect((bool) preg_match('/x-html|innerHTML|insertAdjacentHTML|new Function|\beval\s*\(/', $fuente))->toBeFalse(
        'El aviso no puede interpretar HTML ni ejecutar código venido del evento.');

    $css = cssAvisosFlotantes();
    expect((bool) preg_match('/\.hf-toast__accion:focus-visible\s*\{[^}]*outline\s*:\s*3px\s+solid/', $css))->toBeTrue(
        'La acción necesita el mismo foco visible que el ×.');
    expect((bool) preg_match('/@media\s*\(\s*pointer:\s*coarse\s*\)\s*\{[^@]*\.hf-toast__accion[^{]*\{[^}]*min-height\s*:\s*44px/s', $css))->toBeTrue(
        'Con puntero grueso la acción y el × miden 44 px.');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-deshacer-y-subidas 1 --rojo 'vendor/bin/pest tests/AvisosFlotantesTest.php --filter="acción|accion"'`
- Verde: `bash $S/verificar.sh ui-deshacer-y-subidas 1 'vendor/bin/pest tests/AvisosFlotantesTest.php tests/AnuncioYResumenTest.php tests/GeneraVitrinaTest.php'` → todo verde. Las pruebas previas del aviso
  (contraprueba de `vidaDe`, tope de cuatro, ráfaga, foco) siguen pasando sin tocarlas.

## Tarea 2: la zona de archivos muestra avance, deja cancelar, avisa del error y escribe los tamaños en formato chileno

**Archivos:** `resources/views/components/file-dropzone.blade.php`, `tests/ZonaArchivosSubidaTest.php` (nuevo),
`README.md` (fila `:202`).

**Contrato:**

- Las props no cambian (`name`, `accept`, `label`, `hint`, `multiple`, `maxMb`). Sin `wire:model` el componente se ve y
  se comporta como hoy: el bloque de avance nace oculto y solo se activa con los eventos de Livewire.
- Estado nuevo en el `x-data`: `subida: { estado: 'reposo', progreso: 0, propiedad: '', nombres: [] }`. Los estados
  son `reposo | subiendo | lista | error`.
- Formato: `tamano(bytes)` devuelve `new Intl.NumberFormat('es-CL', { maximumFractionDigits: 2 }).format(bytes / 1048576) + ' MB'`
  («2,35 MB»). `porcentaje()` devuelve `new Intl.NumberFormat('es-CL', { style: 'percent' }).format(this.subida.progreso / 100)`
  («45 %»). `repintar()` guarda `size: this.tamano(f.size)` y la plantilla deja de sumar `' MB'`. El rechazo por tamaño
  dice `pesa ' + this.tamano(f.size) + ' y el máximo es ' + this.tamano(this.maxMb * 1048576)`. No queda ningún
  `toFixed(` en el archivo.
- Oyentes en la raíz del componente:
  `@livewire-upload-start="alEmpezar($event)" @livewire-upload-progress="alAvanzar($event)" @livewire-upload-finish="alTerminar($event)" @livewire-upload-error="alFallar($event)" @livewire-upload-cancel="alCancelar($event)"`.
  **Cada método ignora el evento si `e.target !== this.$refs.input`** (una zona anidada o un input ajeno dentro del
  mismo bloque no la afecta).
  - `alEmpezar(e)`: `estado='subiendo'`, `progreso=0`, `propiedad=String(e.detail?.property ?? '')`,
    `nombres` = los nombres de `crudos()`, `error=''`, `anuncio='Subiendo ' + nombres.join(', ') + '.'`.
  - `alAvanzar(e)`: `progreso` = el número redondeado y acotado a 0..100. **No anuncia** (en una región viva serían
    decenas de mensajes; el `<progress>` ya expone su valor).
  - `alTerminar()`: `estado='lista'`, `progreso=100`. Anuncio: «Archivo subido: x.» o «N archivos subidos: x, y.».
  - `alFallar()`: `estado='error'`, `error='No se pudo subir ' + nombres + '. Revisa tu conexión y vuelve a intentar.'`
    (sale en la región viva existente, `:195-198`).
  - `alCancelar()`: `estado='reposo'`, `progreso=0`, `repintar()` (Livewire ya vació el input),
    `anuncio='Subida cancelada.'`. Si el foco estaba en el botón Cancelar, pasa al input (`$nextTick`).
- `cancelar()`: solo actúa si `estado === 'subiendo'`, hay `propiedad` y `this.$wire` existe. Entonces llama a
  `this.$wire.cancelUpload(this.subida.propiedad)`, que existe en Livewire 3 y 4 (ver Diagnóstico). No hace nada más:
  el resto llega con `livewire-upload-cancel`.
- `reintentar()`: solo si `estado === 'error'`. Llama a `this.sincronizar(this.crudos())`, que vuelve a emitir
  `change` sobre el input, y Livewire sube otra vez (vuelve a llegar `livewire-upload-start`).
- Marcado, después de la `<ul class="hf-dz__lista">` y **fuera** del `<label>` y de la región viva:
  ```blade
  <div class="hf-dz__subida" x-show="subida.estado === 'subiendo'" style="display:none;">
      <progress class="hf-dz__barra" max="100" :value="subida.progreso" aria-label="{{ __('Avance de la subida') }}"></progress>
      <span class="hf-dz__pct hf-num" x-text="porcentaje()"></span>
      <button type="button" class="hf-dz__cancelar" x-ref="cancelar" @click="cancelar()">{{ __('Cancelar') }}</button>
  </div>
  <button type="button" class="hf-dz__reintentar" x-show="subida.estado === 'error'" style="display:none;" @click="reintentar()">{{ __('Reintentar') }}</button>
  ```
  En cada `<li>` de la lista, después del tamaño:
  `<span class="hf-dz__estado" x-show="subida.estado === 'error'" style="display:none;">{{ __('No se subió') }}</span>`.
  El estado se dice en texto y no solo en color (WCAG 1.4.1). Los textos van como contenido Blade escapado y nunca
  dentro de una expresión de Alpine (`ZonaArchivosAccesibleTest.php:66-120`). Los nombres de archivo se pintan solo
  con `x-text` o con `:aria-label` (`setAttribute`, sin HTML).
- CSS en el `@once` (solo tokens, sin `style` en línea que pelee, así que sin `!important`):
  - `.hf-dz__subida`: `display:flex; align-items:center; gap:10px; margin-top:8px; font-size:12.5px; color:var(--hf-text);`
  - `.hf-dz__barra`: `flex:1; min-width:120px; height:8px; accent-color:var(--hf-accent);`
  - `.hf-dz__cancelar, .hf-dz__reintentar`: `min-height:24px; padding:3px 10px; font:inherit; font-size:12.5px; font-weight:600; color:var(--hf-text); background:var(--hf-surface); border:1px solid var(--hf-border-2); border-radius:var(--hf-radius-sm); cursor:pointer; transition:background var(--hf-dur) var(--hf-ease);`
  - `:hover` con `--hf-surface-2`; `:focus-visible` con el mismo outline de 3 px que `.hf-dz__quitar`.
  - `.hf-dz__reintentar` lleva `margin-top:8px`.
  - `.hf-dz__estado`: `font-size:12px; font-weight:600; color:var(--hf-danger-fg); background:var(--hf-danger-bg); padding:0 6px; border-radius:var(--hf-radius-sm);`.
    Es el mismo par de fondo y texto que `.hf-dz__error`, medido a ≥ 4,5:1 (`:226-233`).
  - `@media (pointer: coarse) { .hf-dz__cancelar, .hf-dz__reintentar, .hf-dz__quitar { min-height:44px; min-width:44px; } }`.
  - La guardia de movimiento de `:235` suma `.hf-dz__cancelar, .hf-dz__reintentar`.

**Test (escribirlo primero en `tests/ZonaArchivosSubidaTest.php`):**

```php
<?php

use Illuminate\Support\Facades\Blade;

/*
 * H-11 / P1-5 de la auditoría del 2026-11-29: con wire:model, Livewire emite
 * livewire-upload-start/-progress/-finish/-error/-cancel sobre el input
 * (vendor/livewire/livewire/dist/livewire.js:678-723, v4.4.8) y la zona no los
 * escuchaba. En 4G un PDF de 10 MB parecía congelado. Además «2.35 MB» con
 * punto, contra el formato chileno del resto del kit.
 *
 * El x-data REAL de la zona se ejecuta bajo node con un input de mentira.
 */

/** El fuente crudo de la zona, sin comentarios Blade ni de CSS. */
function fuenteDeLaZonaConSubida(): string
{
    $f = (string) file_get_contents(__DIR__.'/../resources/views/components/file-dropzone.blade.php');
    $f = (string) preg_replace('/\{\{--.*?--\}\}/s', '', $f);

    return (string) preg_replace('#/\*.*?\*/#s', '', $f);
}

/** El objeto x-data de la zona tal como lo recibe el navegador. */
function xDataDeLaZona(): string
{
    $html = Blade::render('<x-hefesto::file-dropzone name="informe" wire:model="informe" />');

    expect((bool) preg_match('/<div\s+x-data="(.*?)"\s*\n/s', $html, $m))->toBeTrue('No se encontró el x-data de la zona.');

    return html_entity_decode($m[1], ENT_QUOTES, 'UTF-8');
}

/**
 * Ejecuta $codigo con la zona viva en `s`. Hay además `input` (con `files`,
 * `eventos` y `foco`) y `wire` (con `cancelados`).
 */
function ejecutaEnLaZona(string $codigo): mixed
{
    $node = trim((string) shell_exec('command -v node 2>/dev/null'));
    expect($node)->not->toBe('', 'No hay node: el comportamiento de la zona es JavaScript y sin ejecutarlo no se mide nada.');

    $banco = <<<'JS'
    globalThis.DataTransfer = class { constructor() { this._f = []; this.items = { add: (f) => this._f.push(f) }; } get files() { return this._f; } };
    const input = { files: [], eventos: [], foco: 0, dispatchEvent(e) { this.eventos.push(e.type); return true; }, focus() { this.foco++; } };
    const wire = { cancelados: [], cancelUpload(p) { this.cancelados.push(p); } };
    JS;

    $script = $banco."\n"
        .'const s = '.xDataDeLaZona().";\n"
        ."s.\$refs = { input, lista: { querySelectorAll: () => [] }, cancelar: {} };\n"
        ."s.\$nextTick = (fn) => fn();\n"
        ."s.\$wire = wire;\n"
        ."s.init();\n"
        ."const out = (function () { {$codigo} })();\n"
        .'process.stdout.write(JSON.stringify(out === undefined ? null : out));';

    $archivo = tempnam(sys_get_temp_dir(), 'hf-dz-').'.js';
    file_put_contents($archivo, $script);
    $salida = [];
    $codigoSalida = 0;
    exec(escapeshellarg($node).' '.escapeshellarg($archivo).' 2>&1', $salida, $codigoSalida);
    @unlink($archivo);

    expect($codigoSalida)->toBe(0, "El x-data de la zona reventó:\n".implode("\n", $salida));

    return json_decode(implode("\n", $salida), true, 512, JSON_THROW_ON_ERROR);
}

it('los tamaños se escriben en formato chileno, en la lista y en el rechazo', function () {
    $r = ejecutaEnLaZona(<<<'JS'
        input.files = [{ name: 'informe.pdf', type: 'application/pdf', size: 2464153 }];
        s.repintar();
        const lista = s.files.map(f => f.size);
        s.pick([{ name: 'grande.pdf', type: 'application/pdf', size: 12 * 1048576 + 524288 }], true);
        return { lista, error: s.error, uno: s.tamano(1048576) };
        JS);

    expect($r['lista'])->toBe(['2,35 MB']);
    expect($r['uno'])->toBe('1 MB');
    expect($r['error'])->toBe('grande.pdf: pesa 12,5 MB y el máximo es 10 MB');
    expect(fuenteDeLaZonaConSubida())->not->toContain('toFixed(');
});

it('muestra el avance de la subida de Livewire y lo da por terminado', function () {
    $r = ejecutaEnLaZona(<<<'JS'
        input.files = [{ name: 'informe.pdf', type: 'application/pdf', size: 2464153 }];
        s.repintar();
        s.alEmpezar({ target: {}, detail: { id: 'c1', property: 'otra' } });
        const ajeno = s.subida.estado;
        s.alEmpezar({ target: input, detail: { id: 'c1', property: 'informe' } });
        const alEmpezar = [s.subida.estado, s.subida.propiedad, s.anuncio];
        s.alAvanzar({ target: input, detail: { progress: 45 } });
        const pct = s.porcentaje();
        s.alAvanzar({ target: input, detail: { progress: 250 } });
        const tope = s.subida.progreso;
        s.alTerminar({ target: input, detail: { id: 'c1', property: 'informe' } });
        return { ajeno, alEmpezar, pct, tope, fin: s.subida.estado, anuncio: s.anuncio };
        JS);

    expect($r['ajeno'])->toBe('reposo', 'Un evento de otro input no puede mover la zona.');
    expect($r['alEmpezar'][0])->toBe('subiendo');
    expect($r['alEmpezar'][1])->toBe('informe');
    expect($r['alEmpezar'][2])->toContain('informe.pdf');
    expect($r['pct'])->toMatch('/^45[\s\x{00A0}\x{202F}]%$/u');
    expect($r['tope'])->toBe(100);
    expect($r['fin'])->toBe('lista');
    expect($r['anuncio'])->toContain('informe.pdf');
});

it('Cancelar llama a cancelUpload de Livewire solo durante la subida y deja la zona vacía', function () {
    $r = ejecutaEnLaZona(<<<'JS'
        s.cancelar();
        const antes = wire.cancelados.length;
        input.files = [{ name: 'informe.pdf', type: 'application/pdf', size: 2464153 }];
        s.alEmpezar({ target: input, detail: { id: 'c1', property: 'informe' } });
        s.cancelar();
        input.files = [];
        s.alCancelar({ target: input, detail: { id: 'c1', property: 'informe' } });
        const sinWire = (() => { s.$wire = undefined; s.subida.estado = 'subiendo'; s.cancelar(); return 'sin error'; })();
        return { antes, cancelados: wire.cancelados, estado: s.subida.estado, archivos: s.files.length, anuncio: s.anuncio, sinWire };
        JS);

    expect($r['antes'])->toBe(0, 'Sin subida en curso, Cancelar no llama a Livewire.');
    expect($r['cancelados'])->toBe(['informe']);
    expect($r['archivos'])->toBe(0);
    expect($r['anuncio'])->toBe('Subida cancelada.');
    expect($r['sinWire'])->toBe('sin error', 'Fuera de un componente Livewire, cancelar no revienta.');
});

it('un error de subida se dice en texto, por archivo, y Reintentar vuelve a subir', function () {
    $r = ejecutaEnLaZona(<<<'JS'
        s.reintentar();
        const antes = input.eventos.length;
        input.files = [{ name: 'informe.pdf', type: 'application/pdf', size: 2464153 }];
        s.repintar();
        s.alEmpezar({ target: input, detail: { id: 'c1', property: 'informe' } });
        s.alFallar({ target: input, detail: { id: 'c1', property: 'informe' } });
        const estado = s.subida.estado;
        const error = s.error;
        s.reintentar();
        return { antes, estado, error, eventos: input.eventos };
        JS);

    expect($r['antes'])->toBe(0, 'Reintentar sin un error previo no hace nada.');
    expect($r['estado'])->toBe('error');
    expect($r['error'])->toContain('No se pudo subir informe.pdf');
    expect($r['eventos'])->toBe(['change'], 'Reintentar reemite change una vez para que Livewire suba de nuevo.');
});

it('el marcado trae barra, Cancelar, Reintentar y estado por archivo, con foco visible y 44 px con el dedo', function () {
    $html = Blade::render('<x-hefesto::file-dropzone name="informe" wire:model="informe" />');

    foreach (['@livewire-upload-start', '@livewire-upload-progress', '@livewire-upload-finish', '@livewire-upload-error', '@livewire-upload-cancel'] as $oyente) {
        expect($html)->toContain($oyente.'=');
    }
    expect(preg_match('/<progress\b(?=[^>]*\bmax="100")(?=[^>]*:value="subida\.progreso")(?=[^>]*\baria-label="[^"]+")[^>]*>/', $html))->toBe(1);
    expect(preg_match('/<button\b(?=[^>]*\btype="button")(?=[^>]*\bhf-dz__cancelar\b)[^>]*>\s*Cancelar\s*<\/button>/', $html))->toBe(1);
    expect(preg_match('/<button\b(?=[^>]*\btype="button")(?=[^>]*\bhf-dz__reintentar\b)[^>]*>\s*Reintentar\s*<\/button>/', $html))->toBe(1);
    expect(preg_match('/<span\b[^>]*hf-dz__estado[^>]*>\s*No se subió\s*<\/span>/u', $html))->toBe(1);

    $fuente = fuenteDeLaZonaConSubida();
    expect((bool) preg_match('/x-html|innerHTML|insertAdjacentHTML/', $fuente))->toBeFalse('Los nombres de archivo se pintan como texto, nunca como HTML.');

    preg_match_all('#<style\b[^>]*>(.*?)</style>#s', $fuente, $m);
    $css = implode("\n", $m[1]);
    expect((bool) preg_match('/\.hf-dz__cancelar[^{]*:focus-visible[^{]*\{[^}]*outline\s*:\s*3px\s+solid/', $css)
        || (bool) preg_match('/\.hf-dz__cancelar:focus-visible/', $css))->toBeTrue('Cancelar necesita foco visible.');
    expect((bool) preg_match('/@media\s*\(\s*pointer:\s*coarse\s*\)\s*\{[^@]*\.hf-dz__cancelar[^{]*\{[^}]*min-height\s*:\s*44px/s', $css))->toBeTrue();
    expect((bool) preg_match('/@media\s*\(\s*pointer:\s*coarse\s*\)\s*\{[^@]*\.hf-dz__quitar[^{]*\{[^}]*min-height\s*:\s*44px/s', $css))->toBeTrue();
});

it('sin wire:model la zona se rinde igual que antes y el avance nace oculto', function () {
    $html = Blade::render('<x-hefesto::file-dropzone name="informe" />');

    expect(preg_match('/<div\b[^>]*class="hf-dz__subida"[^>]*style="display:none;"/', $html))->toBe(1);
    expect(preg_match('/<button\b[^>]*hf-dz__reintentar[^>]*style="display:none;"/', $html))->toBe(1);
});
```

Nota para el constructor: las aserciones sobre `$html` buscan atributos y etiquetas concretas, nunca un `not->toContain`
sobre el HTML completo (lección 1: el `<style>` viaja en cada `Blade::render`).

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-deshacer-y-subidas 2 --rojo 'vendor/bin/pest tests/ZonaArchivosSubidaTest.php'`
- Verde: `bash $S/verificar.sh ui-deshacer-y-subidas 2 'vendor/bin/pest tests/ZonaArchivosSubidaTest.php tests/ZonaArchivosAccesibleTest.php tests/ComponentesLivewireTest.php tests/FormularioDeTramiteTest.php tests/GeneraVitrinaTest.php tests/ArchivosDePruebaIndependientesTest.php'` → todo verde.

## Tarea 3: receta de borrado con deshacer, documentada y con un ejemplo probado

**Archivos:** `docs/RECETA-BORRADO-CON-DESHACER.md` (nuevo), `tests/Fixtures/ListaConDeshacer.php` (nuevo, componente
Livewire en memoria, **sin base de datos ni modelos**), `tests/RecetaBorradoConDeshacerTest.php` (nuevo), `README.md`
(enlace en la fila de `toast-host`).

**Contenido de la receta** (español simple, para quien arma un sistema):

1. **Cuándo usarla.** Para lo que se puede recuperar (un cliente, una tarea, un adjunto), eliminar con «Deshacer» es
   más rápido que preguntar «¿Seguro?». Para lo irreversible (anular un folio, enviar un correo), se sigue usando
   `<x-hefesto::modal role="alertdialog">`.
2. **Servidor.** El modelo usa `SoftDeletes`. `eliminar()` hace `delete()` al tiro (borrado suave) y emite
   `$this->dispatch('hf-toast', tone: 'ok', message: 'Cliente eliminado.', action: ['label' => 'Deshacer', 'event' => 'restaurar-cliente', 'payload' => ['id' => $cliente->id]]);`.
   La restauración es `#[On('restaurar-cliente')] public function restaurar(int $id)`: busca con
   `Cliente::withTrashed()->findOrFail($id)`, llama a **`$this->authorize('restore', $cliente)`** y luego a
   `restore()`, y avisa «Cliente restaurado.».
3. **Purga.** El borrado definitivo **nunca** depende del temporizador del aviso (la persona puede cerrar la pestaña).
   Se programa: el modelo usa `Prunable` con `prunable()` = `static::onlyTrashed()->where('deleted_at', '<=', now()->subDays(30))`
   y el sistema agenda `model:prune`. El plazo lo fija cada sistema (Ley 21.719: no guardar más de lo necesario).
4. **Seguridad.** El `payload` viene del navegador: el servidor **siempre** autoriza (IDOR). El nombre del evento se
   escribe en el código, nunca a partir de datos del usuario. En el payload van solo identificadores, nunca datos
   personales: viajan por el DOM y los ve cualquier extensión del navegador.
5. **Alternativa sin tiempo (WCAG 2.2.1).** Además del aviso, la fila eliminada puede quedar en la lista como
   «Eliminado · Deshacer» hasta que la persona cambie de página. Es el banner de Gov.uk: no hay apuro y se llega con el
   teclado.
6. **Livewire 3 y 4.** El mismo código funciona en los dos: `dispatch` con parámetros con nombre y `#[On]` escuchando
   en `window`.
7. El ejemplo completo es `tests/Fixtures/ListaConDeshacer.php`, citado entero en el documento.

**Fixture (`tests/Fixtures/ListaConDeshacer.php`):**

```php
<?php

namespace Hefesto\Ui\Tests\Fixtures;

use Livewire\Attributes\On;
use Livewire\Component;

/** El ejemplo de docs/RECETA-BORRADO-CON-DESHACER.md, en memoria: la receta real usa SoftDeletes. */
final class ListaConDeshacer extends Component
{
    /** @var array<int, string> */
    public array $registros = [1 => 'Ana Pérez', 2 => 'Luis Soto'];

    /** @var array<int, string> */
    public array $papelera = [];

    public function eliminar(int $id): void
    {
        if (! isset($this->registros[$id])) {
            return;
        }

        $this->papelera[$id] = $this->registros[$id];
        unset($this->registros[$id]);

        $this->dispatch('hf-toast', tone: 'ok', message: 'Registro eliminado.', action: [
            'label' => 'Deshacer',
            'event' => 'restaurar-registro',
            'payload' => ['id' => $id],
        ]);
    }

    #[On('restaurar-registro')]
    public function restaurar(int $id): void
    {
        // En la receta real: withTrashed()->findOrFail($id) y $this->authorize('restore', $registro).
        if (! isset($this->papelera[$id])) {
            return;
        }

        $this->registros[$id] = $this->papelera[$id];
        unset($this->papelera[$id]);
        ksort($this->registros);

        $this->dispatch('hf-toast', tone: 'ok', message: 'Registro restaurado.');
    }

    public function render(): string
    {
        return <<<'BLADE'
        <ul>@foreach ($registros as $id => $nombre)<li wire:key="r-{{ $id }}">{{ $nombre }}</li>@endforeach</ul>
        BLADE;
    }
}
```

**Test (`tests/RecetaBorradoConDeshacerTest.php`):**

```php
<?php

use Hefesto\Ui\Tests\Fixtures\ListaConDeshacer;

use function Pest\Livewire\livewire;

/*
 * P1-4 de la auditoría del 2026-11-29: eliminar con deshacer. La receta vive en
 * docs/RECETA-BORRADO-CON-DESHACER.md y su ejemplo es el fixture: si la forma del
 * evento cambia, esta prueba lo ve.
 */

it('la receta elimina, ofrece Deshacer en el aviso y restaura con el evento de la acción', function () {
    livewire(ListaConDeshacer::class)
        ->call('eliminar', 2)
        ->assertSet('registros', [1 => 'Ana Pérez'])
        ->assertDispatched('hf-toast', fn (string $nombre, array $p) => ($p['action'] ?? null) === [
            'label' => 'Deshacer',
            'event' => 'restaurar-registro',
            'payload' => ['id' => 2],
        ])
        ->dispatch('restaurar-registro', id: 2)
        ->assertSet('registros', [1 => 'Ana Pérez', 2 => 'Luis Soto'])
        ->assertDispatched('hf-toast', tone: 'ok', message: 'Registro restaurado.');
});

it('restaurar algo que no está en la papelera no hace nada', function () {
    livewire(ListaConDeshacer::class)
        ->dispatch('restaurar-registro', id: 99)
        ->assertSet('registros', [1 => 'Ana Pérez', 2 => 'Luis Soto'])
        ->assertNotDispatched('hf-toast');
});

it('la receta documenta borrado suave, autorización al restaurar, purga programada y la alternativa sin tiempo', function () {
    $ruta = __DIR__.'/../docs/RECETA-BORRADO-CON-DESHACER.md';

    expect(is_file($ruta))->toBeTrue('Falta docs/RECETA-BORRADO-CON-DESHACER.md.');

    $texto = (string) file_get_contents($ruta);

    foreach (['SoftDeletes', 'restore()', '$this->authorize(', 'Prunable', 'model:prune', 'action:', "#[On('restaurar-", 'role="alertdialog"', 'ListaConDeshacer'] as $clave) {
        expect($texto)->toContain($clave);
    }

    expect((string) file_get_contents(__DIR__.'/../README.md'))->toContain('docs/RECETA-BORRADO-CON-DESHACER.md');
});
```

**Verificación:**

- Rojo: `bash $S/verificar.sh ui-deshacer-y-subidas 3 --rojo 'vendor/bin/pest tests/RecetaBorradoConDeshacerTest.php'`
- Verde: `bash $S/verificar.sh ui-deshacer-y-subidas 3 'vendor/bin/pest tests/RecetaBorradoConDeshacerTest.php tests/ArchivosDePruebaIndependientesTest.php'` → verde.
  PHPStan nivel 8 también pasa sobre el fixture (`array<int, string>` declarado).

## Tarea 4: medido en el navegador

**Archivos:** `tests/DeshacerYSubidasNavegadorTest.php` (nuevo), `tests/navegador/aviso-con-accion.py` (nuevo, banco
estático), `tests/navegador/subidas-livewire.php` y `tests/navegador/subidas-livewire.py` (nuevos, banco con Livewire
real), `CHANGELOG.md`, `docs/PENDIENTE.md` (fila `ui-deshacer-y-subidas` → «Hecho, falta revisión»).

Mismo patrón que `tests/BotonEstadosNavegadorTest.php` + `tests/navegador/boton-estados.py` y
`boton-estados-livewire.{php,py}` (lección 9). Los bancos se escriben en `build/deshacer-y-subidas/` (ignorado por git).
Se **saltan, sin fingirse**, si falta `.venv-a11y/bin/python` o `vendor/livewire/livewire`. Alpine para el banco
estático sale de `node_modules` o `scripts/.cache`, como en `AvisosFlotantesTest.php:906-916`, nunca de un CDN. Cada
contexto y cada navegador se cierran en un `finally`, y un `TimeoutError` cuenta como fallo.

**A. Banco estático del aviso (`aviso-con-accion.py`, Chromium y Firefox).** Cuatro páginas, dos hojas
(`hefesto-ui.css`, `hefesto-ui-filament.css`) × dos temas, generadas con `cssHefestoUi()`/`cssHefestoUiFilament()`.
Cada una tiene un `<input id="rut">`, un botón que dispara
`{ tone:'ok', message:'Cliente eliminado.', action:{ label:'Deshacer', event:'restaurar-cliente', payload:{ id: 42 } } }`,
un oyente `window.addEventListener('restaurar-cliente', e => window.__recibido = e.detail)` y el `toast-host`. Mide:

1. **Teclado:** foco explícito en `#rut` (lección 10: nada de salir del documento y volver). Se dispara el aviso por
   código, se tabula y se comprueba que la acción «Deshacer» recibe el foco antes que el ×. Enter sobre ella deja
   `window.__recibido` igual a `{ id: 42 }`, el aviso desaparece y el foco no cae en el vacío (no queda en un nodo
   desprendido).
2. **Tiempo (WCAG 2.2.1):** con el reloj real, el aviso con acción sigue visible a los 9,5 s
   (`page.wait_for_timeout`) y se va antes de los 12 s. Con el foco dentro, sigue visible a los 15 s.
3. **Anuncio:** la región `role="status"` / `aria-live="polite"` contiene «Cliente eliminado.» y «Acción disponible en
   el aviso: Deshacer.». La pila visual no tiene `role` ni `aria-live`.
4. **Foco visible:** la acción enfocada por teclado computa `outline-style: solid` y `outline-width: 3px`.
5. **Táctil:** contexto `has_touch=True, is_mobile=True`, 390×844. Primero comprueba que
   `matchMedia('(pointer: coarse)').matches` es verdadero; si no lo es, falla. La acción y el × miden ≥ 44×44
   (`getBoundingClientRect`). En escritorio (1440×900) la acción mide < 44 px de alto (la regla no se filtró).
6. **Contraste:** el texto de la acción sobre su fondo da ≥ 4,5:1 en las cuatro páginas (misma función `contraste()`
   que `avisos-flotantes.py:200-232`).
7. **Movimiento reducido:** con `reduced_motion="reduce"`, la `transition-duration` de `.hf-toast__accion` computa
   `0s`. Sin la preferencia, distinta de `0s` (para que la comprobación no sea vacía).
8. Sin desborde horizontal a 390 px, sin errores de consola, y capturas claro/oscuro × 1440/390 en `--capturas`.

**B. Banco Livewire de la zona (`subidas-livewire.{php,py}`, Chromium).** Una aplicación Testbench mínima como
`boton-estados-livewire.php:80-125`, con `LivewireServiceProvider` + `HefestoUiServiceProvider`. El componente
`BancoSubida` usa `WithFileUploads`, tiene `public $informe` y renderiza
`<x-hefesto::file-dropzone name="informe" wire:model="informe" />`. `?tema=oscuro` y `?hoja=filament` eligen tema y
hoja (cuatro páginas). El `.py` levanta y apaga `php -S` solo. Mide:

1. **Avance:** se emulan redes lentas por CDP (`context.new_cdp_session(page)` +
   `Network.emulateNetworkConditions` con `uploadThroughput` de unos 64 KB/s) y se sube un archivo de 2 MB generado en
   `build/` con `set_input_files`. Aparece `.hf-dz__subida`, el `<progress>` llega a un valor entre 1 y 99 y el texto
   `.hf-dz__pct` cumple `^\d{1,3}\s%$` (con espacio duro).
2. **Cancelar:** en ese estado, foco en «Cancelar» por teclado (foco explícito en el input y Tab) y Enter. La barra
   desaparece, `input.files.length === 0`, la región viva dice «Subida cancelada.» y el foco queda en el input. El
   servidor no recibe el archivo: `#servidor` sigue vacío.
3. **Error por archivo:** `page.route('**/upload-file**', lambda r: r.abort())`, se sube un archivo y se comprueba
   que el `<li>` muestra «No se subió», que el error visible dice «No se pudo subir …», que aparece «Reintentar», y
   que al quitar la ruta y pulsar «Reintentar» la subida termina (`estado` «lista» y el nombre llega a `#servidor`).
4. **Escape:** un archivo llamado `<img src=x onerror=alert(1)>.pdf` aparece como texto literal en la lista, sin
   ningún `<img>` dentro de `.hf-dz__lista` y sin diálogo (`page.on('dialog')` cuenta 0).
5. **Formato:** el tamaño de la lista usa coma («2 MB» o «2,xx MB»).
6. **Táctil y escritorio:** a 390 con touch, «Cancelar», «Reintentar» y «Quitar» miden ≥ 44×44. A 1440 la zona no
   desborda.
7. **Foco visible** en Cancelar y Reintentar (outline de 3 px), **contraste** ≥ 4,5:1 del texto de esos botones y de
   «No se subió» sobre su fondo, y ≥ 3:1 entre `--hf-accent` resuelto y la superficie de la barra. Todo en claro y
   oscuro, en las dos hojas.
8. **Movimiento reducido:** la transición de los botones computa `0s` con `reduce`.

Si la emulación de red por CDP no frena el evento de avance de la subida (no está medido), o si la subida temporal de
Livewire no funciona bajo `php -S` con Testbench, el constructor escribe `bloqueo.md` con la salida y **no** improvisa
otra técnica (lección 9).

**`tests/DeshacerYSubidasNavegadorTest.php`:** genera las cuatro páginas del banco A y ejecuta los dos scripts. Exige
código de salida 0 y cuenta líneas de resumen: el script A imprime `accion(reduce)=0s` por cada página × navegador y
la prueba exige exactamente 8. El script B imprime `subida(<página>)=ok` y la prueba exige 4.

**Verificación:**

- `bash $S/verificar.sh ui-deshacer-y-subidas 4 'vendor/bin/pest tests/DeshacerYSubidasNavegadorTest.php'` → verde,
  **sin saltados** en el Xeon (con `.venv-a11y` y vendor).
- `bash $S/verificar.sh ui-deshacer-y-subidas 4 'vendor/bin/pest tests/AvisosFlotantesTest.php'` → el banco previo de
  avisos sigue verde (las 4 líneas `transición(reduce)=0s`).
- `bash $S/verificar.sh ui-deshacer-y-subidas 4 'npm run a11y:vitrina'` → 0 infracciones nuevas.

## Verificación final

Por `bash $S/verificar.sh ui-deshacer-y-subidas final '<comando>'`, lo pesado con `~/bin/carga-segura <nombre> --`:

- `~/bin/carga-segura ui-deshacer-pest -- vendor/bin/pest --compact` → 0 fallos.
- `./vendor/bin/phpstan analyse --memory-limit=2G` → sin errores.
- `vendor/bin/pint --test` → limpio.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgo alto.

**Criterios de aceptación:** los usos actuales (`$dispatch('hf-toast', {tone, title, message, duration})` y
`<x-hefesto::file-dropzone name=… wire:model=…>`) siguen funcionando sin cambios. Las cuatro tareas tienen su prueba
roja antes y verde después. Los dos bancos pasan y quedan capturas. No queda ningún navegador ni `php -S` vivo.

## Fuera de alcance

- Avance **por archivo** dentro de un lote múltiple: Livewire sube el lote en una sola petición (`livewire.js:694-698`)
  y solo informa un avance. Hacerlo requeriría subir archivo por archivo con `$wire.upload`, lo que cambia el
  contrato de `wire:model`.
- Errores de **validación** del servidor por archivo (`$errors->get('informe.*')`). Los pinta el consumidor con su
  campo de error. Ver el carril 4 (`ui-campos-sin-ceremonia`), que trae el error automático desde `$errors`.
- Vista previa de imagen (P1-5 la menciona). Queda anotada para otro carril.
- Un atajo de teclado global para llegar al aviso (tipo F6). El aviso con acción se alcanza con Tab y no se cierra
  mientras tiene el foco.
- Backend real de la receta (modelos, migraciones, políticas): la receta es documentación más el fixture en memoria.
- `hf-dz__hint` (11,5 px) y `hf-dz__size` (11 px): tamaños de texto del carril 2, no de este.
- `tests/navegador/avisos-flotantes.py`, `.githooks/`: no se tocan. Sin push, sin PR, sin merge: commits locales por
  tarea, Conventional Commits en español y sin atribución a ninguna IA.

PLAN_LISTO
