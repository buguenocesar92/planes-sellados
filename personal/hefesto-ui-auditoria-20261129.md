# Auditoría hefesto-laravel-ui — 2026-11-29

Solo lectura. Repo `~/Dev/personal/hefesto-laravel-ui`, rama `plan/hefesto-laravel-ui` (1 commit adelante de origin;
`.githooks/pre-push` modificado y `strix-guard.sha256` sin seguimiento, ajenos a esta auditoría). Convenciones contrastadas
con la skill `blade-livewire-design` (SKILL.md + references).

**Leyenda:** **[V]** verificado en el código o en una ejecución · **[I]** inferencia (no medida en navegador).

## 0. Estado general

- [V] 90 componentes anónimos `<x-hefesto::*>`, ~16.100 líneas Blade, tema Filament (731 líneas, 75 `!important`),
  plugin `HefestoPanel` y panel ARCOP.
- [V] Suite: `vendor/bin/pest --compact` → **1403 passed, 28 skipped (7134 aserciones), 126 s**. Hay además bancos de
  navegador en `tests/navegador/*.py` y reja axe (`npm run a11y:vitrina`), que no ejecuté.
- [V] Nivel de accesibilidad alto para un kit propio: regiones vivas persistentes (toast-host, input, busy-region),
  `alertdialog`, foco devuelto, tiempo ajustable 2.2.1, `forced-colors`, `pointer: coarse` en tablas, impresión que gana al
  tema, modo vacío `no-data`/`no-matches`. Comparado con Gov.uk (error-summary, asistente un-paso-por-pantalla), está a la
  par; frente a Polaris/Primer/shadcn le falta **ergonomía y patrones de producto SaaS**, no rigor de accesibilidad.
- [V] Sin `x-html`, `innerHTML` ni `insertAdjacentHTML` en vistas o JS. Los `{!! !!}` son el nonce de `<style>` y props
  de icono (ver H-03).

## (a) Hallazgos

| # | Archivo:línea | Sev. | Problema | Arreglo propuesto | |
|---|---|---|---|---|---|
| H-01 | `resources/views/components/button.blade.php:49` | **alta** | `.hf-btn--danger:hover` pinta `color:#fff` sobre `--hf-danger-fg`. En oscuro `--hf-danger-fg` es `#ef4444` (`hefesto-ui.css:200`): blanco sobre `#ef4444` ≈ **3,76:1**, bajo 4,5:1 para un texto de 13,5 px. Además es un hex literal, contra DESIGN §1. Ningún test cubre `hf-btn--danger` (grep en `tests/` vacío). | Token `--hf-on-danger` (claro `#fff`, oscuro `#0b0f14`), o hover con `--hf-danger-bg` más un borde más fuerte. Test de contraste del estado hover en los dos temas. | [V] cálculo a mano |
| H-02 | `button.blade.php:1-7` | **alta** (simplicidad) | El botón no tiene `disabled`, `loading` ni `aria-busy`, y no trae estilo `:disabled`. En Livewire cada sistema arma su propio `wire:loading` y doble clic = doble envío (la causa típica de registros duplicados en pymes). Polaris (`loading`), Primer (`inactive`/`loading`) y Filament (`wire:loading.attr="disabled"` + spinner) lo traen por defecto. | Props `loading`, `disabled` y `target` (wire:target): spinner y `aria-disabled`, `wire:loading.attr="disabled"` automático cuando el botón es `type=submit` dentro de un form Livewire. Estilo `:disabled`/`[aria-disabled=true]` con contraste 3:1. | [V] |
| H-03 | `button.blade.php:27`, `input.blade.php:110`, `nav-item.blade.php:15`, `dropdown-item.blade.php:36`, `nav-grupo.blade.php:78`, `empty-state.blade.php:52` | media | Las props `icon`/`icono` se imprimen con `{!! !!}`. Hoy las llena el desarrollador, pero la API invita a pasar SVG desde la base o desde la configuración: es un XSS a una prop de distancia. `alert` ya resolvió esto con un catálogo por nombre. | Catálogo de iconos por nombre (`icon="search"`), como en `alert`. El SVG propio va por **ranura** (`<x-slot:icon>`), nunca por prop string. Test que falle si una prop string llega a `{!! !!}`. | [V] |
| H-04 | 243 atributos `style="…"` en `components/*.blade.php`; `src/Support/Nonce.php` | media | El diseño depende de `style="…"` en línea (DESIGN §1). Un anfitrión que ponga nonce en `style-src` (lo que sugiere `Nonce::attr()` y el comentario de `NonceCspEnLineaTest`) hace que el navegador **ignore `'unsafe-inline'`** y bloquee los 243 atributos: el kit queda sin maquetación. El scaffold de Hefesto evita el problema usando `style-src 'self' 'unsafe-inline'` sin nonce (`hefesto-scaffold/tests/Feature/PoliticaDeContenidoTest.php:109`, `app/Support/Csp/PoliticaBase.php:34`). Además, el estilo en línea impide que el anfitrión sobrescriba con clases (la especificidad del inline gana). | Documentar en README/DESIGN la CSP exigida (`style-src-attr 'unsafe-inline'` o `style-src` sin nonce). A mediano plazo, mover el estilo base a clases `hf-*` en `hefesto-ui.css` y dejar el inline solo para valores dinámicos. | [V] código / [I] efecto en el navegador |
| H-05 | `input.blade.php:120`, `select.blade.php:98` (y textarea) | media | `font-size:13.5px` en los controles. iOS Safari hace zoom al enfocar todo campo con fuente menor de 16 px: en el teléfono el formulario salta y obliga a pellizcar. Ayuda y error van a 11,5 px. | `font-size:max(16px,…)` bajo `@media (pointer:coarse)`, o 16 px en móvil por token (`--hf-field-font`). Ayuda/error a 12,5–13 px como mínimo. | [V] tamaño / [I] zoom |
| H-06 | `button.blade.php:11-15`, `pagination.blade.php:129` | media | Área táctil: botón `md` ≈ 35 px de alto, `sm` ≈ 25 px y página de paginación 32 px. Cumple el 24×24 de WCAG 2.5.8, pero no el 44×44 que pide la skill para uso en terreno/móvil. Solo `data-table` y `sortable-table` tienen regla `@media (pointer: coarse)`. | Regla `@media (pointer: coarse)` común: `min-height:44px` en botón, paginación, dropdown-item, nav-item, chips. | [V] CSS / [I] medida exacta |
| H-07 | `input.blade.php:1-11` (y select, textarea, checkbox) | media (simplicidad) | `error` hay que pasarlo a mano (`:error="$errors->first('x')"`); `label` admite `null` y el campo queda sin nombre accesible. Filament, Flux y Gov.uk (`govukInput` con `errorMessage` del bag) lo resuelven solos. | Si hay `name` y no `error`, leer `$errors->first(dot(name))` del bag compartido. Exigir `label` o `aria-label`/`aria-labelledby`; si falta, error al renderizar en `local`. | [V] |
| H-08 | `command-palette.blade.php:40-46` | media | Filtro por `includes()` en minúsculas, **sin normalizar tildes**: «credito» no encuentra «Crédito». El comentario de la línea 33 dice «búsqueda difusa» y no lo es. `go()` usa `window.location.href`: en paneles con `->spa()` o `wire:navigate` recarga la página entera (peor INP, pierde estado). Solo navega: no hay acciones, recientes ni ayuda de atajos. | `normalize('NFD').replace(/\p{Diacritic}/gu,'')` en las dos puntas; orden por coincidencia de prefijo. `Livewire.navigate(url)` si existe. Ítems `action` (evento) y grupo «Recientes» guardado en `localStorage` con try/catch. | [V] |
| H-09 | `topbar.blade.php:12`, `dashboard-shell.blade.php:104` | media (lenguaje) | El estado de conexión lo dicta el servidor (`online/degraded/offline`) con textos de jerga técnica: «Degradado», «Caído». No refleja la conexión real del navegador. | Textos de usuario: «Conectado», «Lento: algunos datos pueden tardar», «Sin conexión: tus cambios se guardarán al volver». Indicador propio que escuche `online`/`offline` del navegador y la desconexión de Livewire (ver P1-6). | [V] |
| H-10 | `filter-bar.blade.php:44-46` | media | El botón «Aplicar» es un `<button>` con estilo propio en línea, sin `:hover` ni `:focus-visible` del kit (el componente no tiene bloque `@once`), y no usa `<x-hefesto::button>`. No hay «Limpiar filtros» por defecto ni resumen de filtros activos. | Usar `x-hefesto::button`. Ranura `chips` con los filtros activos, cada uno con su ×, y «Limpiar todo» (Polaris `Filters`, Primer `FilterBar`). | [V] |
| H-11 | `file-dropzone.blade.php:1-8, 76, 109` | media | Sin barra de progreso, sin cancelar y sin error por archivo desde el servidor. Con `wire:model` Livewire emite `livewire-upload-progress`/`-error`/`-cancel` y el componente no los escucha: en 4G un PDF de 10 MB parece congelado. Tamaños con punto decimal (`toFixed(2)` → «2.35 MB»), contra el formato chileno que el kit aplica en otros sitios. | Escuchar los eventos de upload de Livewire: `<progress>` por archivo con texto «45 %», botón Cancelar (`$cancelUpload`) y error por archivo. `toLocaleString('es-CL')`. | [V] |
| H-12 | `toast-host.blade.php:40-45` | media | El aviso no admite acción («Deshacer», «Ver»). Sin eso, el patrón «eliminar con deshacer» (más simple para el usuario que un modal de confirmación) no es posible. | `action: {label, event, payload}` en el detalle de `hf-toast`; un aviso con acción no se autocierra antes de 10 s y la acción queda en el orden de tabulación (Polaris `Toast action`, Gov.uk evita toasts y usa banner: ofrecer las dos). | [V] |
| H-13 | `README.md:165-189` vs `:243-253` | baja | El README repite filas (`stat`, `modal`, `toast-host`, `data-table`, `command-palette`, `alert`) con props distintas: la primera versión quedó vieja. | Una sola tabla, generada desde `registry.json` (`npm run registro` ya existe). | [V] |
| H-14 | `README.md:276`, `modal.blade.php:5`, `pii.blade.php:52` | baja | Citan `docs/GAP-ANALYSIS.md` (qué componentes no cumplen reduced-motion/foco), pero el archivo **no existe** en `docs/`. La deuda declarada queda sin fuente. | Restaurarlo desde la historia o reemplazarlo por un test que liste las excepciones. | [V] |
| H-15 | `nav-grupo.blade.php:4-10`; `data-table.blade.php:24,32`; nombres de archivo | baja (API) | Nombres mezclados: `titulo/abierto/icono` frente a `title/open/icon` en el resto; `density` y `densidad` en la misma tabla; componentes en inglés y en español (`stepper`/`asistente`, `toast-host`/`sesion-guardia`, `nav-section`/`nav-grupo`). Pares que se pisan: `kpi`/`stat`, `data-table`/`sortable-table`, tres armazones (`app-shell`, `dashboard-shell`, `plantilla-pantalla`). | Elegir un idioma para las props (inglés, como Blade y Filament) y dejar alias deprecados con aviso en `local`. Marcar en el registro cuál componente es el canónico de cada par. | [V] |
| H-16 | `README.md:18-20, 280` | baja | El README pide Tailwind v4 para compilar el CSS del paquete; la skill fija Tailwind 3.4 en el ecosistema. También recomienda `npm i alpinejs` en apps sin Filament, y la regla dice que Alpine viene con Livewire y nunca se instala aparte. | Aclarar «v4 solo si el anfitrión ya está en v4; la hoja de tokens funciona sin Tailwind». Quitar `npm i alpinejs`: en una app sin Livewire, el kit no aplica. | [V] |
| H-17 | 39 de 40 componentes con texto por defecto; sin `lang/` | baja | i18n: solo `toast-host` usa `__()`. Los textos por defecto en español están en las props (se pueden sobrescribir), pero no hay archivo de traducción. Es aceptable mientras el mercado sea solo Chile. | Si se apunta a otros mercados: `lang/es/hefesto-ui.php` + `__('hefesto-ui::…')` y `loadTranslationsFrom`. | [V] |
| H-18 | 40 archivos, 116 menciones de «vecino», «funcionario», «mesón», «municipal»; `asistente.blade.php:20` («Enviar solicitud»), `formulario-tramite.blade.php:28` («Ingresar solicitud») | baja (lenguaje) | El kit viene del municipal y conserva el vocabulario: textos por defecto y ejemplos hablan de trámites y vecinos. Para una pyme, la palabra es «cliente/pedido/documento». Casi todo está en comentarios; algunos valores por defecto llegan al usuario. | Valores por defecto neutros («Enviar», «Guardar»). Ejemplos de pyme en la vitrina. | [V] |
| H-19 | `skeleton.blade.php:11`, `button.blade.php:24`, `nav-item.blade.php:9`, `command-palette.blade.php:46` | baja | `width/height/rounded` del skeleton se interpolan en `style` (inyección CSS si alguien los liga a datos). `href`/`url` no filtran `javascript:`. Hoy las llena el desarrollador. | Validar las dimensiones con una expresión regular y rechazar los esquemas que no sean `http(s)`, relativos, `mailto:` o `tel:` en los `href` (helper `Hefesto\Ui\Support\SafeUrl`). | [V] / [I] explotabilidad |
| H-20 | `button.blade.php:42-49` | baja | El `:hover` no va dentro de `@media (hover: hover)` (regla 8 de la skill): en táctil queda «pegado» tras tocar. | Envolver los `:hover` del kit en `@media (hover:hover)`. | [V] |

## (b) Componentes faltantes o incompletos, priorizados

Estado actual: E = existe completo · P = existe parcial · F = falta.

| Pri | Componente | Estado | Qué falta | Referencia de un kit líder |
|---|---|---|---|---|
| **P1-1** | Botón con carga y anti-doble envío | P | `loading`, `disabled`, integración `wire:loading` (H-02) | Polaris `Button loading`; Filament `<x-filament::button>` con `wire:target` |
| **P1-2** | Tabla responsive con vista de tarjetas | P | `data-table` hace scroll horizontal; `record-list` es otro componente que el anfitrión pinta dos veces. Falta conmutación automática por container query | Polaris `IndexTable` (`condensed` en móvil); Filament `Split`/`Stack` en tablas; Gov.uk «summary card» |
| **P1-3** | Filtros con chips, limpiar y vistas guardadas | P/F | `filter-bar` es un form GET sin resumen. No hay «vistas guardadas» (Pendientes, Míos, Vencidos) | Polaris `Filters` + `IndexFilters` (vistas en pestañas); Primer `SavedReplies`/`FilterBar`; Filament `->filters()` con indicadores y `persistFiltersInSession()` |
| **P1-4** | Eliminar con deshacer | F | Toast con acción (H-12) + patrón documentado de borrado diferido; hoy solo hay modal `alertdialog` | Gmail/Polaris `Toast action="Deshacer"`; Primer `ConfirmationDialog` para lo irreversible |
| **P1-5** | Carga de archivos con progreso | P | Progreso, cancelar, error por archivo, vista previa de imagen (H-11) | Filament `FileUpload` (FilePond); Uppy; Gov.uk «multi-file upload» |
| **P1-6** | Indicador de conexión/sincronización | P | Estado real del navegador + `livewire:offline`, «Guardando…/Guardado hace 1 min» | Linear y Notion (indicador de sync); Primer `Banner` en sin conexión; Livewire `wire:offline` |
| **P2-1** | Onboarding / checklist de primeros pasos | F | Lista de tareas con avance (`ring`/`progress` existen), descartable, persistida en servidor | Polaris `SetupGuide`; Shopify admin «Setup guide» |
| **P2-2** | Banner de plan/límites y medidor de uso | F | Banner de página (no `alert` de contenido) con «Usaste 80 de 100 documentos» y CTA | Polaris `Banner` (página) + `ProgressBar`; Primer `Banner`; Stripe/Vercel usage meter |
| **P2-3** | Combobox multiselección / etiquetas | P | `combobox` es solo de una opción | shadcn `Combobox` multi; Ark `Combobox multiple`; Primer `Autocomplete` con tokens |
| **P2-4** | Selector de rango con atajos | P | `date-input range` es nativo; faltan presets («Hoy», «Este mes», «Últimos 30 días», «Mes anterior») | Polaris `DatePicker allowRange` + presets; shadcn `Calendar mode="range"` |
| **P2-5** | Paleta ⌘K con acciones y recientes | P | Tildes, acciones, recientes, `wire:navigate` (H-08) | Primer `CommandPalette`; shadcn `Command` (cmdk); Filament global search |
| **P2-6** | Campo de monto (CLP) y de número | F | Formato `$ 1.234.567` al escribir, valor crudo en el input oculto, sin decimales en CLP | Polaris `TextField prefix="$"`; Ark `NumberInput` con `formatOptions` |
| **P2-7** | Skeletons compuestos | P | Solo hay la primitiva: faltan `skeleton-table`, `skeleton-card` y `skeleton-stat` con la altura final (regla 4 de la skill) | Polaris `SkeletonPage/SkeletonBodyText`; shadcn `Skeleton` en recetas |
| **P3-1** | Centro de notificaciones (bandeja) | F | Campana con lista leída/no leída; hoy solo hay toasts efímeros | Filament `databaseNotifications()`; Primer `Notifications` |
| **P3-2** | Ayuda contextual | P | `tooltip`/`popover` existen; falta el patrón «¿Qué es esto?» junto al rótulo y un panel lateral de ayuda | Gov.uk `Details`; Polaris `Popover` + «Learn more» |
| **P3-3** | Edición en línea | F | Editar una celda o un campo sin abrir el formulario | Filament `TextInputColumn`; Primer `InlineEdit` |
| **P3-4** | Gráfico de línea/área para tendencias | P | Solo hay barras, dona y sparkline | Polaris Viz `LineChart`; Filament `ChartWidget` |
| **P3-5** | Atajos de teclado visibles (`?`) | F | Diálogo con la lista de atajos | GitHub `?`; Primer `KeybindingHint` |
| **P3-6** | Tablero kanban con `wire:sort` | F | Columnas de estado, con alternativa por menú «Mover a…» (WCAG 2.5.7) | Linear y GitHub Projects |

Ya existen y están bien: estado vacío con acción (`empty-state` con `no-data`/`no-matches`), toasts accesibles,
confirmación destructiva (`modal role=alertdialog dismissable=false`), combobox de búsqueda, asistente por pasos con
`stepper`, `error-summary`, `pagination` con `LengthAwarePaginator`, `bulk-bar`, `busy-region`, `sesion-guardia`, `pii`,
`timeline` auditable y `diff-campos`.

## (c) 8 carriles listos para planificar

| # | Carril (slug) | Objetivo en una línea | Tamaño |
|---|---|---|---|
| 1 | `ui-boton-estados` | Botón con `loading`/`disabled`/anti-doble envío, `:disabled`, hover del peligro con contraste en oscuro (H-01, H-02, H-20) | S |
| 2 | `ui-tacto-y-movil` | 44 px en `pointer:coarse` en todo lo interactivo y 16 px en los campos en móvil, con medición en navegador (H-05, H-06) | S |
| 3 | `ui-iconos-y-urls-seguras` | Catálogo de iconos por nombre + ranura para SVG propio, `SafeUrl` para `href`/`url` y validación de dimensiones CSS (H-03, H-19) | M |
| 4 | `ui-campos-sin-ceremonia` | Error automático desde el bag de `$errors`, label exigido, campo de monto CLP (H-07, P2-6) | M |
| 5 | `ui-tabla-tarjetas-y-filtros` | `data-table` que se vuelve tarjetas por container query, chips de filtros activos con «Limpiar» y vistas guardadas (P1-2, P1-3, H-10) | L |
| 6 | `ui-deshacer-y-subidas` | Toast con acción «Deshacer» + receta de borrado diferido, y `file-dropzone` con progreso, cancelar y error por archivo (P1-4, P1-5, H-11, H-12) | M |
| 7 | `ui-estado-y-onboarding` | Indicador de conexión/guardado real, banner de plan con medidor y checklist de primeros pasos (P1-6, P2-1, P2-2, H-09) | M |
| 8 | `ui-api-y-docs-coherentes` | Props en un solo idioma con alias deprecados, README generado desde `registry.json`, `GAP-ANALYSIS` restaurado, CSP documentada, vocabulario de pyme en defaults y vitrina (H-04, H-13 a H-18) | M |

Orden sugerido: 1 → 2 → 4 → 6 → 5 → 7 → 3 → 8. Los carriles 1 y 2 son baratos y tocan cada pantalla. El carril 5 es el de
mayor impacto para el usuario de pyme, que trabaja con el celular.

## Qué no verifiqué

- No abrí la vitrina en navegador (sin servidores pesados, por instrucción). Contraste del hover del peligro calculado a
  mano; alturas de botón deducidas del CSS; el zoom de iOS es comportamiento conocido de Safari, no medido.
- No corrí `npm run a11y:vitrina`, PHPStan ni Pint.
- No revisé a fondo `agenda-horas`, `ajustes-cuenta`, `pantalla-bloqueo`, `sesion-guardia`, `hoja` ni el panel ARCOP
  (`src/Filament/Privacidad`). Los hallazgos de esos componentes, si los hay, no están en esta tabla.
- Las referencias a Polaris, Primer, shadcn, Filament, Ark y Gov.uk son de conocimiento general de esos kits; no consulté
  su documentación en esta sesión.
