## [Sin publicar]

Se publicará como **0.23.2** (corrección). En el tema del panel, **los sistemas con `MuniPanel` deben volver a
publicar `muni-ui-filament.css`** (`php artisan vendor:publish --tag=muni-ui-filament --force`); subir el
`composer.json` no aplica nada por sí solo. Además enmascara el documento del titular en el panel ARCOP (PHP,
ver «Seguridad»): eso no exige republicar nada. No toca Blade ni dependencias.

### Corregido

- **El botón de color del panel no mostraba el foco del teclado** (WCAG 2.2 AA 2.4.7). Reportado en el
  `/admin/login` de un sistema: con Tab, «Entrar» no cambiaba un píxel. La sombra decorativa que el tema le pone
  al botón primario iba sin capa CSS y reemplazaba el anillo de foco de Filament, que también es una
  `box-shadow` (en `@layer components`). Pasaba desde 0.19 como mínimo; no es una regresión.
- El anillo de Filament de los demás botones de color (danger, success, warning, info) sí se dibujaba, pero a
  1,37–2,22:1 sobre el papel del panel, bajo el 3:1 de WCAG 1.4.11. Ahora todo `.fi-btn.fi-color` (y el
  `.fi-btn-color-primary` heredado) recibe un contorno propio de 3 px con `--muni-focus`, separado 2 px, sin capa
  y con `!important`: 6,35:1 o más en claro (petróleo) y 8,18:1 o más en oscuro (celeste). Los alternadores
  (`label.fi-btn` y `[aria-pressed]`) quedan como estaban. Candado: `FocoDelBotonDelPanelTest` (CSS, y banco
  por píxel en Chromium, Firefox y WebKit, en claro y en oscuro, sobre el componente de Filament con el tema).
- **El ítem de la barra lateral con foco de teclado no se leía en claro** (WCAG 1.4.3 y 1.4.11). Reportado en
  inventario-graneros: con `:focus-visible`, el rótulo quedaba a 1,21:1 (`#cfe3e1` sobre `#f4f4f5`) y el icono a
  2,50:1. Filament pinta el ítem enfocado igual que el del puntero (`focus-visible:bg-gray-100`), y el tema solo
  anulaba ese fondo claro en `:hover` y en el ítem activo. Ahora el foco toma lo mismo que el hover (fondo blanco
  al 6 % sobre la barra oscura, rótulo blanco, icono lima), en escritorio y en la barra móvil. En oscuro no
  fallaba. Candado: `ItemEnfocadoDeLaBarraLateralTest` (CSS, y banco por píxel en Chromium, Firefox y WebKit, en
  claro y en oscuro, a 1440 y a 390 px).

### Seguridad

- **El panel ARCOP mostraba el documento completo del titular** (Ley 21.719, minimización). La columna
  «Titular» del listado de solicitudes y la etiqueta del titular elegido en el alta armaban el texto con
  `titularDocumento()` entero, vía `EtiquetaDeTitular` de laravel-muni-shared. El alta verifica la identidad
  pidiendo la cédula en el mesón, así que quien tuviera `view_any_solicitud` podía copiar el RUN del listado al
  campo de la credencial sin tener la cédula delante. Medido en vivo en un sistema adoptante, que ya enmascaraba
  su buscador. Ahora el panel muestra lo justo para distinguir a dos vecinos: con un RUN, los últimos tres dígitos
  del cuerpo y el verificador (`•••678-5`); con otro documento, sus últimos tres caracteres solo si su último bloque
  tiene siete o más (con seis o menos, `•••`: un padrón de cinco dígitos dejaba cien combinaciones); con uno
  vacío, «sin documento». Los casos anonimizado y huérfano no cambian. `titularDocumento()` sigue completo para la
  exportación, la supresión y la retención del módulo. Clase nueva `DocumentoEnmascarado`. Candado:
  `DocumentoDelTitularEnmascaradoTest` (HTML y estado de Livewire del listado y del alta, y la búsqueda global
  apagada).
- **Las opciones del buscador del alta pasaban sin filtrar.** La etiqueta la escribe el sistema adoptante
  (`BuscaTitulares::buscar()`) y uno que la arme con el documento entero lo exponía en el selector, con el mismo
  efecto que el listado. Ahora el panel sanea cada opción antes de entregarla (clase nueva `EtiquetaSaneada`): el
  documento del propio titular, tal como lo devuelve `titularDocumento()`, se reemplaza por su versión
  enmascarada, y todo lo que tenga forma de RUN chileno (con o sin puntos, con o sin guion, verificador k o K) se
  enmascara igual. También se sanea el aviso del alta, que repite el motivo que escribe el verificador del
  adoptante. Límite: un documento extranjero que la etiqueta escriba de otra forma que `titularDocumento()` no se
  reconoce. Candado: `EtiquetasDelAltaSaneadasTest`, con el buscador de pruebas que entrega el documento completo.
- **La credencial del alta se podía probar sin límite.** Ahora, con 5 credenciales equivocadas en 15 minutos por
  funcionario o por titular, el alta deja de verificar hasta que pase la ventana (`RateLimiter`; un acierto limpia
  los fallos). El aviso es el mismo para los dos topes y no dice nada del titular. Cada fallo queda en la bitácora
  de privacidad como `identidad.verificacion_fallida` y cada intento por encima del tope como
  `identidad.verificacion_bloqueada`, sin lo tipeado. Candado: `IntentosDeCredencialDelAltaTest`.

### Qué hacer al subir

- `composer update muni-graneros/laravel-muni-ui` y `php artisan vendor:publish --tag=muni-ui-filament --force`.
  Comprobar con `diff public/vendor/muni-ui/filament.css vendor/muni-graneros/laravel-muni-ui/resources/css/muni-ui-filament.css`
  (sin salida = al día). Reiniciar Octane si el sistema lo usa.
- Panel ARCOP: `SolicitudResource::etiquetaDeTitular()` y `::etiquetaTitular()` ahora devuelven el documento
  enmascarado (antes, completo). Si el sistema las usa en su buscador o las aserta en sus pruebas, cambian al
  subir. Para enmascarar el buscador propio (`BuscaTitulares::buscar()`) con el mismo formato:
  `Muni\Ui\Filament\Privacidad\DocumentoEnmascarado::de($documento)`.
- Panel ARCOP, buscador del alta: el panel sanea las opciones, pero **el sistema debe entregar la etiqueta ya
  enmascarada** desde `BuscaTitulares::buscar()`. Es la única protección para un documento que no sea RUN y que la
  etiqueta escriba distinto de `titularDocumento()`. Con `DocumentoEnmascarado::de()` queda con el mismo formato.
- Panel ARCOP, alta: tras 5 credenciales equivocadas en 15 minutos (por funcionario o por titular) el alta muestra
  «Demasiados intentos de verificación». La caché tiene que ser la compartida entre procesos (Redis, base de datos)
  para que el tope valga entre los workers de Octane. Los fallos aparecen en la bitácora de privacidad.

