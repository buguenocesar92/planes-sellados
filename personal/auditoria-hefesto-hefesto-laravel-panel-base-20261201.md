# Auditoría hefesto-laravel-panel-base (1-dic-2026)
Rama y commit auditados: `origin/main` (no hay `origin/develop`) · `2f3ab92` (2026-11-30, «Merge pull request #4 … filament-5-12-2-seguridad») · Stack: paquete Laravel (PHP ^8.3, Filament ^5.12.2, Filament Shield ~4.2.0, spatie/laravel-activitylog ^4.12), vistas Blade + CSS propio · Qué hace: escritorio Filament con tres widgets (avisos accionables, estado del sistema, movimiento reciente) y parches de accesibilidad del panel · Toca: auth (permisos Shield por widget) sí / cobro no / datos personales sí (nombres en la bitácora de actividad)
Alcance leído: todo `src/` (10 archivos), las 3 vistas, `resources/css/panel-base.css`, `composer.json`, CI. Búsqueda de secretos en el historial: sin coincidencias.
No se leyó: `tests/` (solo nombres). Nada se verificó en navegador: los contrastes se calcularon por lectura asumiendo la paleta por omisión de Filament 5 (gray = zinc, success = green, warning = amber, danger = red); si el paquete de UI de la organización cambia la paleta, hay que recalcular.

## Hallazgos

### [MEDIA] P1 Texto secundario con contraste insuficiente en modo oscuro (3,7:1)
- Categoría: accesibilidad (WCAG 1.4.3)
- Dónde: `resources/css/panel-base.css:62-66` (`.pb-detalle`), `:89` (`.pb-cifra`), `:99` (`.pb-pie`): `color: var(--gray-500)` sin regla `.dark`. Lo usan el detalle de cada aviso (`requiere-tu-atencion.blade.php:48-50`), los milisegundos (`estado-del-sistema.blade.php:31-33`), la hora de cada cambio (`movimiento-reciente.blade.php:35-38`) y «y N más» (`requiere-tu-atencion.blade.php:73-75`).
- Vector: usuario con baja visión en modo oscuro. zinc-500 (#71717a) sobre el fondo de sección oscuro (gray-900, #18181b) da 3,67:1; texto de 12px exige 4,5:1. En claro pasa (4,83:1).
- Test que lo reproduce (Playwright + axe, en un sistema que monte el panel):
  ```ts
  test('escritorio oscuro sin fallas de contraste', async ({ page }) => {
    await page.emulateMedia({ colorScheme: 'dark' });
    await loginComoAdmin(page);
    await page.goto('/admin');
    const r = await new AxeBuilder({ page }).include('.fi-wi').withRules(['color-contrast']).analyze();
    expect(r.violations).toEqual([]);   // hoy: .pb-detalle, .pb-cifra, .pb-pie
  });
  ```
- Arreglo sugerido: `.dark .pb-detalle, .dark .pb-cifra, .dark .pb-pie { color: var(--gray-400); }` (zinc-400 sobre gray-900 ≈ 6,9:1).

### [MEDIA] P2 Palabras de estado «bien» y «lento» bajo 4,5:1 en modo claro
- Categoría: accesibilidad (WCAG 1.4.3)
- Dónde: `resources/css/panel-base.css:80-83` (`.pb-palabra--bien` → `--success-600`, `.pb-palabra--lento` → `--warning-600`, 12px, peso 500).
- Vector: green-600 sobre blanco ≈ 3,3:1 y amber-600 ≈ 3,2:1; es justamente el texto que lleva el dato (el punto es decorativo), así que quien no distingue el tono pierde el estado.
- Test que lo reproduce: el mismo de P1 con `colorScheme: 'light'` y `EstadoDelSistema` en estado `lento` (simular latencia > 500 ms con un `DB::listen` que duerma, o sembrando el caché `panel-base:estado` con `estado => 'lento'`). Unitario sin navegador:
  ```php
  it('las palabras de estado usan el tono 700 en claro', function () {
      $css = file_get_contents(__DIR__.'/../resources/css/panel-base.css');
      expect($css)->not->toMatch('/\.pb-palabra--(bien|lento)\s*\{\s*color:\s*var\(--(success|warning)-600\)/');
  });
  ```
- Arreglo sugerido: `--success-700` y `--warning-700` (≈ 5,0:1 ambos en la paleta por omisión) en claro; `danger-600` ya pasa (4,8:1).

### [BAJA] P3 La urgencia de un aviso solo la transmite un punto rojo oculto a lectores de pantalla
- Categoría: accesibilidad (WCAG 1.3.1 / 1.4.1)
- Dónde: `resources/views/widgets/requiere-tu-atencion.blade.php:40-43` (`pb-punto--urgente` con `aria-hidden="true"`; el comentario dice «junto al punto va la palabra», pero la palabra es el título, no «urgente»).
- Vector: un usuario de lector de pantalla (o con daltonismo, que solo ve un punto) no distingue un aviso urgente de uno normal; los urgentes tampoco se ordenan aparte (el orden lo da `orden` de cada fuente).
- Test que lo reproduce (Pest + Livewire):
  ```php
  it('anuncia en texto que un aviso es urgente', function () {
      // FuenteDePrueba devolviendo un Aviso con urgente: true y titulo 'Licencia vencida'
      Livewire::actingAs($admin)->test(RequiereTuAtencion::class)
          ->assertSeeHtml('Urgente');   // hoy falla: solo hay <span class="pb-punto pb-punto--urgente" aria-hidden="true">
  });
  ```
- Arreglo sugerido: añadir `<span class="pb-palabra pb-palabra--caido">Urgente</span>` (o `<span class="sr-only">Urgente:</span>` + forma distinta del punto).

### [BAJA] P4 Títulos truncados con elipsis sin forma de leerlos completos
- Categoría: accesibilidad (WCAG 1.4.10 / 1.4.4)
- Dónde: `resources/css/panel-base.css:51-59` (`.pb-titulo` con `white-space: nowrap; text-overflow: ellipsis`), usado en avisos y en movimiento reciente.
- Vector: con zoom al 200 % o a 320 px de ancho, el nombre del trámite/persona queda cortado y no hay `title` ni enlace alternativo para el texto entero; quien amplía pierde información.
- Test que lo reproduce (Playwright): `page.setViewportSize({ width: 320, height: 800 })`, sembrar un aviso con título de 80 caracteres y `expect(await el.evaluate(e => e.scrollWidth > e.clientWidth)).toBe(false)`.
- Arreglo sugerido: permitir dos líneas (`-webkit-line-clamp: 2` con `white-space: normal`) o `overflow-wrap: anywhere`.

### [BAJA] P5 Filtro por registro hecho en PHP: hasta 30 llamadas a policy por render y feed vacío si lo reciente es ajeno
- Categoría: rendimiento
- Dónde: `src/Widgets/MovimientoReciente.php:65-93` (`limit(30)` y luego `$recurso::canView($sujeto)` por fila).
- Vector: cada `canView` ejecuta la policy del sistema, que suele consultar la oficina/organización del registro: hasta 30 consultas extra por render del escritorio (N+1 dentro de la policy). Además, si las 30 actividades más recientes son de otras oficinas, el usuario ve «Todavía no hay movimiento en lo que administras» aunque tenga cambios propios más antiguos (falso vacío).
- Test que lo reproduce (Pest):
  ```php
  it('muestra cambios propios aunque haya 30 ajenos más recientes', function () {
      $propio = Tramite::factory()->for($oficinaA)->create();   // genera 1 actividad visible
      Tramite::factory()->count(30)->for($oficinaB)->create();  // 30 actividades no visibles, más nuevas
      Livewire::actingAs($usuarioOficinaA)->test(MovimientoReciente::class)
          ->assertSee($propio->titulo);   // hoy falla: el margen de 30 se llena con ajenos
  });
  ```
- Arreglo sugerido: ofrecer en la interfaz del recurso un `scopeVisiblePara($usuario)` (o usar `getEloquentQuery()` del recurso) y filtrar en SQL con `whereHasMorph('subject', …)`, dejando `canView` solo como segunda llave.

### [BAJA] P6 «Reintentar» del estado del sistema borra el caché sin límite
- Categoría: rendimiento (endurecimiento)
- Dónde: `src/Widgets/EstadoDelSistema.php:106-114` + `WidgetDePanel.php:97-102`.
- Vector: cualquier usuario con el widget puede llamar `reintentar` en bucle (Livewire) y forzar `select 1` + escritura de caché por petición, anulando el caché de 30 s pensado para eso. Impacto acotado (consultas triviales).
- Test que lo reproduce (Pest): llamar `->call('reintentar')` 20 veces y contar con `DB::listen` que se ejecutan 20 `select 1`; esperado ≤ 1 por ventana.
- Arreglo sugerido: `RateLimiter::attempt('panel-base:estado:'.auth()->id(), 3, …, 30)` antes de olvidar el caché.

## Por confirmar
- `MovimientoReciente` compara `subject_type` con nombres de clase (`src/Widgets/MovimientoReciente.php:71`). Si el sistema usa `Relation::enforceMorphMap()`, `subject_type` guarda el alias y el widget queda siempre vacío. No es de seguridad, pero rompe la función en silencio.
- El filtro por registro es tan bueno como la policy del sistema: si un modelo no tiene policy y Filament no está en modo `strictAuthorization()`, `canView()` devuelve `true` y una oficina vuelve a ver los nombres de lo que tocaron las demás. Comprobar en cada sistema que use el paquete.
- `Filament::getCurrentOrDefaultPanel()` dentro de una petición de actualización de Livewire: debería resolverse por el middleware persistente de Filament; no verificado.

## Lo que está bien (breve)
- `resolver()` valida el id contra los avisos vigentes de quien hace clic y del mismo request (sin IDOR por id manipulado); `@js()` en `wire:click` escapa bien.
- Excepciones al log solo con el tipo, nunca el mensaje (evita filtrar cadenas de conexión); el detalle del chequeo tampoco expone el mensaje.
- `canView()` propio que niega ante la duda y `getWidgetPermission()` sin caché estática (cierra la fuga de permiso entre usuarios bajo Octane).
- Todo el texto pasa por `{{ }}`; no hay `{!! !!}`. Foco visible añadido al menú, migas y `.fi-link`; animación de entrada dentro de `prefers-reduced-motion: no-preference`; hora exacta también como texto para lectores; estado de error con texto y botón de reintento; eager loading de `causer`/`subject`; widgets no diferidos (evita CLS medido).
