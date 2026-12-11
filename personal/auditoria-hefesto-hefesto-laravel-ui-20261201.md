# Auditoría hefesto-laravel-ui (1-dic-2026)
Rama y commit auditados: origin/develop @ 3100f62 (worktree `~/ai-worktrees/auditoria-20261201/hefesto-laravel-ui`) · Stack: paquete Laravel 13 / PHP 8.4, 90 componentes Blade + Alpine (el de Livewire), tema Filament 5.12, recurso Filament ARCOP · Qué hace: kit de componentes y tokens de diseño de Hefesto, más el panel ARCOP (Ley 21.719) · Toca: auth no (sí pantallas de bloqueo y sesión) / cobro no / datos personales sí (`pii`, `rut-input`, recurso ARCOP)

Alcance leído: `resources/css/hefesto-ui.css` completo, tokens de `hefesto-ui-filament.css` (l. 1-230 y la entrada escalonada), `src/Support/Nonce.php`, los 5 JS de `resources/js`; grep transversal de los 90 componentes (`{!! !!}`, `x-html`, `@js`, `json_encode`, `href`, outline/foco, animaciones, reduced-motion, colores de estado); lectura completa de button, calendar, drawer, popover (markup), command-palette, tabs, tab-panel, nav-item, otp-input, rating, filter-bar, avatar, pii (cabecera), y partes de segmented, modal, tooltip, toast-host, rut-input, date-input, file-dropzone, alert, select, switch, sortable-table, data-table y selector-tema. El recurso `src/Filament/Privacidad/*` (más `HefestoPanel` y el service provider) lo revisó un subagente de seguridad, que siguió las cadenas hasta `~/Dev/personal/hefesto-laravel-shared` @ 828b9c7; el hallazgo S3 lo confirmé yo en el código.
No se leyó: las implementaciones de `BuscaTitulares`, `VerificadorIdentidad` y `PropagaSupresion` de cada adoptante; el cuerpo completo de agenda-horas, asistente, ajustes-cuenta, formulario-tramite, sesion-guardia, pantalla-bloqueo, pantalla-resultado, sidebar, nav-menu, combobox, diff-campos ni el resto de `hefesto-ui-filament.css` (l. 230-734); `tests/` y `workbench/` solo por grep.

Nada se verificó en navegador: todo sale de leer CSS y Blade. El contraste lo calculé con un script propio (fórmula de luminancia relativa W3C) sobre los hex de las dos hojas, en claro y oscuro (`/tmp/claude-1000/-home-cesar-Dev/aafb4642-6391-4756-a30f-d79ccc26284c/scratchpad/ui/contraste.py` y `fil.py`).

## Hallazgos

### [MEDIA] A1 El error de `rut-input` y `date-input` queda en 4,17:1 en oscuro (sin fondo propio)
- Categoría: accesibilidad (1.4.3)
- Dónde: `resources/views/components/rut-input.blade.php:241` (veredicto del dígito verificador) y `resources/views/components/date-input.blade.php:221` (aviso «el hasta es anterior al desde» en modo `range`). Pintan `color:var(--hf-danger-fg)` sobre lo que haya detrás, sin `--hf-danger-bg`. Medido en oscuro: `#ef4444` da 4,17:1 sobre `--hf-surface-3`/`--hf-panel` `#1c2333` y 4,44:1 sobre `--hf-surface-2`. Con 11,5 px el mínimo es 4,5:1. El repo ya detectó y corrigió este mismo defecto en `file-dropzone.blade.php:226-233`, y en input, select, textarea, checkbox, switch y combobox el error ya lleva `background:var(--hf-danger-bg)`. A estos dos no les llegó la corrección.
- Vector: una persona con baja visión, con el tema oscuro, valida un RUT dentro de un panel o una tarjeta `surface-3` y no puede leer «El dígito verificador no corresponde».
- Test que lo reproduce (Pest):
```php
it('el veredicto de rut-input y date-input lleva el fondo de error, como file-dropzone', function (string $tag) {
    $html = Blade::render($tag);
    expect($html)->toMatch('/color:var\(--hf-danger-fg\);[^"]*background:var\(--hf-danger-bg\)|background:var\(--hf-danger-bg\)[^"]*color:var\(--hf-danger-fg\)/');
})->with(['<x-hefesto::rut-input name="rut" label="RUT" />', '<x-hefesto::date-input name="d" label="Desde" range />']);
```
- Arreglo sugerido: añadir `background:var(--hf-danger-bg);border-radius:var(--hf-radius-sm);padding:2px 6px;` a los dos veredictos, igual que en `input.blade.php:141`.

### [MEDIA] A2 `rating`: la estrella llena y la vacía solo se distinguen por el tono (1,01 a 1,76:1)
- Categoría: accesibilidad (1.4.1 y 1.4.11, estado)
- Dónde: `resources/views/components/rating.blade.php:47-58,64-71`. Llena y vacía usan el mismo glifo `★`. Solo cambia el color: `--hf-hint` contra `--star`. Diferencia de luminancia calculada: claro, accent 1,04:1, warn 1,12:1, ok 1,01:1; oscuro, accent 1,57:1; Filament claro 1,41:1, oscuro 1,76:1. El comentario de la l. 64 cuidó el contraste de la vacía contra el fondo, pero no la diferencia entre los dos estados.
- Vector: una persona con daltonismo o baja visión ve cinco estrellas iguales y no sabe qué calificación hay (en lectura o tras elegir). El lector de pantalla sí lo anuncia; la vista, no.
- Test que lo reproduce (Pest, sobre los tokens):
```php
it('estrella marcada y sin marcar difieren en algo más que el tono (≥3:1 o distinta forma)', function () {
    $claro = bloqueTrasAncla(cssHefestoUi(), 'Valores LIGHT (default)');
    $html = Blade::render('<x-hefesto::rating :value="3" />');
    $mismaForma = substr_count($html, '>★<') === 5;
    expect($mismaForma && ratioContraste(tokenHex($claro, 'accent'), tokenHex($claro, 'hint')) < 3)->toBeFalse();
});
```
- Arreglo sugerido: la vacía como contorno (`☆` o un SVG con `fill:none; stroke`) y la llena rellena, para que la forma también lleve el estado.

### [MEDIA] A3 `segmented` (y `selector-tema`): la opción elegida difiere menos de 3:1 de las demás
- Categoría: accesibilidad (1.4.11, estado; 1.4.1)
- Dónde: `resources/views/components/segmented.blade.php:136,189-191,213-218`. La píldora elegida se marca con fondo `--hf-surface` sobre el contenedor `--hf-surface-2` (1,08:1 en los dos temas), texto `--hf-text` contra `--hf-muted` (2,68:1 en claro, 2,81:1 en oscuro) y `--hf-shadow`, que en oscuro es negra sobre casi negro y desaparece con colores forzados o sombras anuladas. Ninguna señal llega a 3:1 ni cambia de forma. `selector-tema` lo reutiliza.
- Vector: con baja visión, o en un monitor de mesón con poco contraste, no se distingue qué filtro o tema está activo.
- Test que lo reproduce (Pest):
```php
it('la píldora elegida de segmented se distingue a ≥3:1 de la no elegida', function () {
    $c = bloqueTrasAncla(cssHefestoUi(), 'Valores LIGHT (default)');
    $fondo = ratioContraste(tokenHex($c, 'surface'), tokenHex($c, 'surface-2'));
    $texto = ratioContraste(tokenHex($c, 'text'), tokenHex($c, 'muted'));
    expect(max($fondo, $texto))->toBeGreaterThanOrEqual(3.0);
});
```
- Arreglo sugerido: a la opción elegida, un borde de 1-2 px en `--hf-field-border` o `--hf-accent`, o un subrayado o una marca ✓, que cumple 3:1 contra el contenedor.

### [MEDIA] A4 `otp-input` (pantalla de MFA) no tiene etiqueta de grupo, ni error, ni `aria-invalid`
- Categoría: accesibilidad (1.3.1, 3.3.1, 3.3.2, 4.1.2)
- Dónde: `resources/views/components/otp-input.blade.php:1-44`. Sus únicas props son `length` y `name`. Las casillas se llaman «Dígito 1…6» y no hay `role="group"` con nombre, ni prop `label`, `error` o `hint`, ni `aria-describedby`/`aria-invalid`. Los atributos del consumidor se fusionan sobre un `<div>` sin rol, así que un `aria-label` ahí se ignora. Todos los demás campos del paquete (input, select, rut-input…) sí traen label, error en texto y región viva.
- Vector: un usuario de lector de pantalla en el segundo factor oye «Dígito 1, edición» sin saber qué código pide. Cuando el código falla, el error que pinte el anfitrión no queda asociado ni se anuncia.
- Test que lo reproduce (Pest):
```php
it('otp-input expone un grupo con nombre y asocia el error', function () {
    $html = Blade::render('<x-hefesto::otp-input name="code" label="Código de verificación" error="Código incorrecto" />');
    expect($html)->toContain('role="group"')
        ->and($html)->toContain('Código de verificación')
        ->and($html)->toContain('aria-invalid="true"')
        ->and($html)->toContain('Código incorrecto');
});
```
- Arreglo sugerido: un `<fieldset>`/`role="group"` con `aria-labelledby` a un `label` obligatorio, y props `hint`/`error` con la región `role="status"` y `aria-describedby`/`aria-invalid` en cada casilla, como en `input.blade.php`.

### [BAJA] A5 Escape cierra el modal o el cajón entero cuando el foco está en un `popover` o `tooltip` interno
- Categoría: accesibilidad (2.1.1, 1.4.13 «descartable»)
- Dónde: `popover.blade.php:172-216` deja Escape al `popover="auto"` nativo sin detener la propagación (y `tests/PanelFlotanteTest.php:497` prohíbe a propósito un `keydown.escape`). `tooltip.blade.php:158` escucha `@keydown.window.escape` sin `.stop`. Del otro lado, `modal.blade.php:159` (`@keydown.escape.stop` en el diálogo) y `drawer.blade.php:26` (`@keydown.escape.window`) reciben ese mismo Escape. `dropdown` y `combobox` sí lo detienen (`dropdown.blade.php:78-80`, `combobox.blade.php:318`).
- Vector: dentro de un modal o cajón, quien pulsa Escape para cerrar un panel de filtros o una ayuda cierra también el diálogo y pierde el contexto. Con un tooltip dentro de un modal, Escape nunca llega al tooltip: cierra el modal (1.4.13 pide poder descartarlo sin mover el foco).
- Test que lo reproduce (Playwright, `tests/navegador/`):
```python
pagina.goto(url_vitrina_modal_con_popover)
pagina.click("text=Abrir modal"); pagina.click(".hf-pop__disparador")
pagina.keyboard.press("Escape")
assert pagina.locator("[role=dialog][aria-modal=true]").is_visible(), "Escape del popover cerró también el modal"
```
- Arreglo sugerido: en el panel del popover, `x-on:keydown.escape.stop` sin `preventDefault` (el cierre nativo sigue funcionando). En el tooltip, el listener en el propio componente con `.stop` cuando `show` es verdadero.
- Nota: no se verificó en navegador. El orden «el keydown burbujea y después actúa el close watcher» es el comportamiento documentado de Chromium; hay que confirmarlo con el test.

### [BAJA] A6 `calendar`: el día elegido y enfocado casi no muestra el foco (anillo del color del relleno)
- Categoría: accesibilidad (2.4.7 y 1.4.11)
- Dónde: `calendar.blade.php:160,168`. `.hf-cal__day:focus-visible` usa un `outline` de 3 px en `--hf-focus` con `outline-offset:-2px`, y `.hf-cal__day--on` tiene fondo `--hf-accent`. En los dos temas `--hf-focus` es igual a `--hf-accent` (1,00:1), así que de los 3 px del anillo solo 1 px queda fuera del relleno. Dentro de Filament el halo `box-shadow` se pierde (lo dice `hefesto-ui.css:118-127`). Al abrir, el foco suele caer justo en el día elegido.
- Vector: un usuario de teclado no distingue si el foco está en el día elegido.
- Test que lo reproduce (Pest, CSS):
```php
it('el foco de un día elegido no se dibuja hacia dentro del relleno de acento', function () {
    $css = Blade::render('<x-hefesto::calendar />');
    expect($css)->not->toMatch('/\.hf-cal__day:focus-visible\s*\{[^}]*outline-offset:\s*-/');
});
```
- Arreglo sugerido: `outline-offset:2px`, como en `.hf-ag__dia` (`agenda-horas.blade.php:627`), o un anillo interior en `--hf-on-accent` para `.hf-cal__day--on:focus-visible`.

### [BAJA] A7 El botón «Aplicar» de `filter-bar` no tiene un indicador de foco propio
- Categoría: accesibilidad (2.4.7)
- Dónde: `filter-bar.blade.php:45`. Es un `<button>` con estilos en línea, sin clase y sin regla `:focus-visible`. Todo el paquete fija `outline` en `--hf-focus` porque las hojas del anfitrión anulan el foco (`hefesto-ui.css:118-127`); este botón depende del indicador por defecto del navegador, y el candado de foco visible no lo alcanza porque busca clases.
- Vector: dentro de un panel o layout que haga `outline:none` en los botones, quien navega con teclado pierde el foco en el filtro.
- Test que lo reproduce (Pest): `expect(Blade::render('<x-hefesto::filter-bar />'))->toMatch('/<button[^>]*class="[^"]*hf-/');`
- Arreglo sugerido: usar `<x-hefesto::button type="submit">`, que ya trae outline, hover y bloqueo de doble envío.

### [BAJA] A8 Tokens oscuros `--hf-danger-fg` e `--hf-info-fg` bajo 4,5:1 sobre `surface-2`/`surface-3` (y en el hover de la fila)
- Categoría: accesibilidad (1.4.3)
- Dónde: `hefesto-ui.css:201,205` (y su copia en l. 265,269). Medido: `#ef4444` da 4,44:1 sobre `#181e2a` y 4,17:1 sobre `#1c2333`; `#3b82f6` da 4,27:1 sobre `#1c2333`. Casos concretos: la primera celda de una fila `danger` en `data-table.blade.php:330-333` y `sortable-table.blade.php:465,479` al pasar el puntero (fondo `surface-2`), `stat` y `record-item` en tono `info`/`danger` dentro de una tarjeta `surface-3` (`dropdown-item` danger no: el menú es `--hf-surface`, 4,81:1). `ContrasteTokensTest.php` solo mide `warn-fg` en claro y `hint`. La hoja de Filament no tiene este problema.
- Test que lo reproduce (Pest, mismo patrón que `ContrasteTokensTest`):
```php
it('danger-fg e info-fg oscuros pasan 4,5:1 sobre las superficies del panel', function () {
    $o = bloqueTrasAncla(cssHefestoUi(), 'Regla 2: activadores EXPLÍCITOS de dark');
    foreach (['danger-fg', 'info-fg'] as $fg) foreach (['surface', 'surface-2', 'surface-3'] as $s)
        expect(ratioContraste(tokenHex($o, $fg), tokenHex($o, $s)))->toBeGreaterThanOrEqual(4.5, "$fg/$s");
});
```
- Arreglo sugerido: aclarar un punto los dos tokens oscuros (p. ej. `#f26b6b` y `#5b9bf8`) y comprobar que sus pares sobre `*-bg` y `--hf-on-danger` sigan pasando; o dar fondo propio a esos textos.

### [BAJA] S1 Los `href` y las URL de navegación no filtran el esquema `javascript:` (salvo `stepper`)
- Categoría: seguridad (XSS por esquema)
- Dónde: `stepper.blade.php:103-106` ya descarta los esquemas ejecutables; el resto escribe la URL tal cual (escapada en HTML, que no frena `javascript:`): `button.blade.php:59`, `nav-item.blade.php:9`, `breadcrumb.blade.php:131`, `record-item.blade.php:148`, `tabs-ruta.blade.php:220`, `pantalla-resultado.blade.php:231,237` (`print-href`, `exit-href`), `pantalla-bloqueo.blade.php:415` (`otroUrl`), `nav-menu.blade.php:192`, y en JS `command-palette.blade.php:46,121` (`window.location.href = r.url` y `:href="item.url"`).
- Vector: si un anfitrión pasa una URL que viene del usuario o de la petición (típico en `exit-href`/«volver a» tomado de `?return=`, o en ítems de paleta creados desde datos), un `javascript:fetch(...)` se ejecuta al pulsar, en la sesión del funcionario. Requiere un anfitrión descuidado, por eso es BAJA.
- Test que lo reproduce (Pest):
```php
it('ningún componente con URL emite un href javascript:', function (string $tag) {
    expect(Blade::render($tag))->not->toContain('href="javascript:');
})->with([
    '<x-hefesto::button href="javascript:alert(1)">x</x-hefesto::button>',
    '<x-hefesto::pantalla-resultado tone="ok" title="t" exit-href="javascript:alert(1)" />',
    '<x-hefesto::breadcrumb :items="[[\'label\'=>\'a\',\'url\'=>\'javascript:alert(1)\']]" />',
]);
```
- Arreglo sugerido: extraer a `src/Support` el filtro de esquemas de `stepper` (solo `http`, `https`, `mailto`, `tel`, relativas) y aplicarlo a todas las props de URL y a los ítems de la paleta.

### [BAJA] S2 Props de ícono que aceptan HTML crudo (`{!! $icon !!}`)
- Categoría: seguridad (XSS por diseño de API)
- Dónde: `button.blade.php:63`, `nav-item.blade.php:15`, `dropdown-item.blade.php:36`, `nav-grupo.blade.php:78`, `input.blade.php:110`, `empty-state.blade.php:52`. `alert` ya se endureció: su prop `icon` es un nombre del catálogo y el SVG propio va por slot (`alert.blade.php:88`, README l. 258). Estas seis todavía aceptan una cadena que se imprime sin escapar.
- Vector: un anfitrión que arme el ícono con un dato (p. ej. un emoji o una abreviatura que vienen de la base) abre XSS almacenado. Solo el código del anfitrión controla la prop, por eso es BAJA.
- Test que lo reproduce (Pest): `expect(Blade::render('<x-hefesto::button icon="<img src=x onerror=alert(1)>">x</x-hefesto::button>'))->not->toContain('onerror=');`
- Arreglo sugerido: igual que en `alert`: la prop admite solo `Htmlable` (o un nombre del catálogo) y el HTML libre va por slot.

### [BAJA] R1 `mapa-personas.js` mete Leaflet, sus plugins y su CSS en el bundle global
- Categoría: rendimiento
- Dónde: `resources/js/mapa-personas.js:1-10` y `resources/js/README.md` («Uso»), que indica importarlo en `resources/js/app.js`. Son imports estáticos de `leaflet`, `leaflet.markercluster`, `leaflet.heat` y tres hojas CSS. Esa receta los carga en todas las páginas del sistema, aunque solo una tiene mapa.
- Vector: más JS y CSS en la ruta crítica de cada pantalla; empeora el LCP y el INP en equipos municipales modestos.
- Test que lo reproduce (vitest o script sobre el manifest de Vite): `expect(manifest['resources/js/app.js'].css ?? []).not.toContain(expect.stringMatching(/leaflet/))`.
- Arreglo sugerido: documentar `import('…/mapa-personas.js')` dinámico solo en la página del mapa (o una entrada de Vite aparte).

### [MEDIA] S3 ARCOP: `acreditacion_path` acepta una ruta inyectada y la supresión borra después ese archivo ajeno
- Categoría: seguridad (subida de archivos / integridad de evidencia, Ley 21.719)
- Dónde: `src/Filament/Privacidad/SolicitudResource.php:199-218`. El `FileUpload` no llama a `->preventFilePathTampering()`, que en Filament v5 viene apagado por omisión (`BaseFileUpload.php:71` en el vendor 5.11 de otro repo; en 5.12 hay que confirmarlo). La ruta sigue por `SolicitudResource/Pages/CreateSolicitud.php:84,109-114` hasta `hefesto-laravel-shared` `Privacidad/Solicitudes.php:229-246` (`acreditacionDe()`, que solo comprueba que no venga vacía), se guarda (`Solicitudes.php:110`) y `Bitacora::suprimirArchivos()` (`Bitacora.php:597-618`) la borra al suprimir o al anonimizar por retención.
- Vector: un funcionario con `create_solicitud` elige «apoderado» y, en lugar de subir un archivo, fija `data.acreditacion_path` en el estado de Livewire con la ruta de un documento que ya existe en el disco de evidencia (el consentimiento o el poder de otro vecino; el módulo advierte que esas rutas suelen llevar el RUT). Filament solo valida tipo y tamaño de los `TemporaryUploadedFile`, así que un texto pasa sin revisión. Cuando se suprime la solicitud, se destruye evidencia legal de un tercero. Flysystem bloquea `../`, así que el daño queda dentro del disco de evidencia.
- Test que lo reproduce (Pest + Livewire):
```php
it('no acepta una ruta de acreditación que no se subió en este formulario', function () {
    config(['privacidad.disco_evidencia' => 'evidencia']);
    Storage::fake('evidencia')->put('consentimientos/ajeno.pdf', 'firmado');
    $this->actingAs(usuarioConPermisos(['view_any_solicitud', 'create_solicitud']));
    $titular = titularDePrueba();
    livewire(CreateSolicitud::class)
        ->fillForm(['titular_id' => $titular->getKey(), 'credencial' => credencialValidaPara($titular),
            'solicitante' => Solicitante::Apoderado->value, 'tipo' => 'supresion', 'detalle' => 'x'])
        ->set('data.acreditacion_path', ['inyectada' => 'consentimientos/ajeno.pdf'])
        ->call('create')
        ->assertHasFormErrors(['acreditacion_path']);
    expect(Solicitud::query()->where('acreditacion_path', 'consentimientos/ajeno.pdf')->exists())->toBeFalse();
});
```
- Arreglo sugerido: `->preventFilePathTampering()` en el `FileUpload`, y que `acreditacionDe()` (en shared) exija el prefijo `acreditaciones/` y rechace rutas que ya use otra fila.

### [BAJA] S4 ARCOP: el buscador de titulares y la etiqueta por id no limitan la frecuencia ni dejan rastro
- Categoría: seguridad (enumeración de datos personales, trazabilidad Ley 21.719)
- Dónde: `src/Filament/Privacidad/SolicitudResource.php:174-178` (`getSearchResultsUsing` → `buscarTitulares()` en `:286-289`; `getOptionLabelUsing` → `buscador()->encontrar($value)`).
- Vector: un funcionario de mesón con `create_solicitud` automatiza búsquedas por prefijo, o recorre `data.titular_id` con ids correlativos, y obtiene nombre y documento de todo el padrón sin crear ninguna solicitud. No hay limitador ni registro en el panel. No es escalada: el permiso ya lo tiene.
- Test que lo reproduce (Pest):
```php
it('limita la frecuencia del buscador de titulares', function () {
    $this->actingAs(usuarioConPermisos(['view_any_solicitud', 'create_solicitud']));
    $pagina = livewire(CreateSolicitud::class);
    foreach (range(1, 200) as $i) { $pagina->set('data.titular_id', $i); }
    expect(RateLimiter::tooManyAttempts('arcop-buscar:'.auth()->id(), 60))->toBeTrue();
});
```
- Arreglo sugerido: `RateLimiter::attempt()` por usuario en la búsqueda y en la etiqueta (o exigirlo en el contrato `BuscaTitulares`), y registrar en la bitácora las búsquedas que devuelven resultados.


## Por confirmar
- ARCOP, separación de funciones: `SeparacionDeFunciones::advertencia()` (`SolicitudResource.php:1020-1023`) solo avisa, así que quien recibe una solicitud puede resolverla si tiene los dos permisos. Es una decisión documentada; falta resolver si debe ser una prohibición configurable.
- ARCOP, `privacidad.sistema` vacío: `getEloquentQuery()` (`:98-103`) filtra con `where('sistema', '')`. Si dos adoptantes comparten la tabla sin declarar esa variable, verían las solicitudes del otro.
- ARCOP: el `motivo` del propagador aparece en la notificación (`:771-775`) y termina en `privacidad_bitacora.datos` sin cifrar; lo controla el adoptante.
- S3 se comprobó contra Filament 5.11 (el worktree no tiene `vendor/`). Si 5.12 activó la protección por omisión, baja de severidad.
- A5 depende del orden de eventos de Escape con `popover` nativo dentro de un diálogo: confirmarlo con Playwright en Chromium y Firefox.
- `switch` sin etiqueta visible mide 38×22 (`switch.blade.php:92`). Con etiqueta todo el `<label>` es objetivo y pasa; sin ella depende de la excepción por espaciado de 2.5.8.
- `avatar.blade.php:25-28`: con foto, `aria-label` en un `<span>` sin rol (ARIA 1.2 lo prohíbe en `generic`) y además `alt`; posible doble anuncio. No afecta a AA si el `alt` está.
- Los bordes de estado oscuros (`--hf-ok-border` `#166534`, `--hf-warn-border`, `--hf-danger-border`, `--hf-info-border`) quedan entre 1,36 y 2,7:1 contra las superficies. Hoy no fallan porque el estado lo dicen el texto y el glifo, pero fallarían si algún componente usara solo el borde.
- Parte del tema Filament (`hefesto-ui-filament.css` l. 230-734) quedó sin medir.

## Lo que está bien (breve)
- Los tokens de contraste están medidos y comentados con sus cifras, y hay pruebas (`ContrasteTokensTest`, `ContrasteAlertaTest`, `ContrasteMensajeErrorTest`). Mis cálculos coinciden con sus comentarios: texto, muted, hint, campos (3,22:1 como peor caso) y foco (≥4,71:1) pasan en claro, oscuro y Filament.
- El foco se dibuja con `outline` sobre `--hf-focus` y no con `box-shadow`. `prefers-reduced-motion` está cubierto en las dos hojas (`--hf-dur` a 0) y cada animación infinita (spinner, combobox, skeleton, botón) está condicionada.
- Modal, drawer y paleta usan `x-trap.inert.noscroll` y devuelven el foco. Dropdown sigue el patrón menu button de la APG con roving tabindex, y lo mismo tabs (APG con activación manual opcional) y rating (radiogroup).
- Sin `x-html` en todo el paquete. Los datos del anfitrión entran a Alpine por `@js()`, `Js::from()` o `data-*` (calendar, modal, bulk-bar), y el JSON de las tablas va escapado en el atributo. El nonce de CSP está en todos los `<style>`.
- `pii` documenta con claridad el modo diferido (minimización, Ley 21.719) frente al modo con valor oculto en el HTML.
- ARCOP: cada acción está autorizada del lado del servidor (`->visible(canResolver() …)`, y Filament 5 corta las acciones ocultas); no hay páginas de editar ni borrar, ni acciones masivas; la subida usa disco privado, lista cerrada de tipos sin SVG, 10 MB y solo descarga; la entrega de copia sale por `streamDownload`, sin URL persistente; no hay SQL crudo ni `HtmlString`.
- Impresión: paleta clara forzada y medida, sin `print-color-adjust: exact`.
