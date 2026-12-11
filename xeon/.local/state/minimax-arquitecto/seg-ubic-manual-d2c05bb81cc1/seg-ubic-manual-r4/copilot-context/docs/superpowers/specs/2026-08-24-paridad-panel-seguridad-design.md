# Paridad del panel de seguridad con web-graneros

Fecha: 2026-08-24 · Rama: `develop` · Estado: aprobado, pendiente de implementar

## Por qué

`web-graneros` está en producción y pasó por una auditoría de seguridad; su panel
acumuló decisiones que `seguridad-graneros` no tiene. La comparación de los dos
repos deja tres diferencias medibles:

| | web-graneros | seguridad-graneros |
|---|---|---|
| `AdminPanelProvider` | 274 líneas: `->spa()`, `globalSearchKeyBindings()`, `unsavedChangesAlerts()` | 98 líneas, sin SPA (tiene `viteTheme` propio, que allá no existe) |
| `SecurityHeaders` | 156 líneas: CSP con nonce, COOP, `X-Robots-Tag` + las 6 básicas | 31 líneas: solo las 6 básicas, **sin CSP** |

El sistema **no se publica** en esta ronda: sigue detrás del túnel SSH. El
objetivo es igualar la calidad, no habilitar el dominio. Eso ordena las
prioridades —lo visual y el rendimiento primero, el CSP como higiene— pero no
saca al CSP del alcance: hoy el panel no tiene ninguna política de contenido, y
es lo primero que marca una auditoría.

## Qué queda fuera, y por qué

- **No se sube `muni-graneros/laravel-muni-ui` de 0.11 a 0.12.** El único cambio
  entre ambas es infraestructura JS compartida (Echo + **Leaflet**), y el mapa de
  este sistema es MapLibre: no aplica. Además la 0.12 arrastra dos defectos
  conocidos —rompe el `<title>` con `reverb-meta` y su ámbar de *warn* no alcanza
  contraste AA en modo claro—. Sería riesgo sin premio. El frente visual se
  resuelve en el `theme.css` propio del panel.
- **No se toca el despliegue.** Todo queda en `develop`; cuándo va al VPS lo
  decide César.
- **No se sube `SecurityHeaders` a `muni-shared`.** Es la evolución natural del
  CSP —lo heredarían los 8 sistemas en vez de copiarlo— pero convierte una mejora
  de un repo en un cambio de ecosistema con 8 despliegues detrás. Se anota para
  después de que la política esté probada acá.

## Tanda 1 · Higiene de seguridad (CSP y cabeceras)

Portar `SecurityHeaders` desde `web-graneros`, incluido su mecanismo del
marcador: las vistas escriben `__NONCE_DE_LA_POLITICA__` y el middleware lo
sustituye por el nonce real al final de la respuesta. Sin eso, una página servida
desde la caché queda con el nonce de la primera visita mientras la cabecera trae
otro, y el navegador bloquea todos los guiones.

Lo que cambia respecto del original, porque este sistema es distinto:

- **Panel** (`admin`, `admin/*`, `verificar-mfa`): `script-src 'self'
  'unsafe-eval' 'unsafe-inline'`. Filament y Alpine construyen funciones en
  tiempo de ejecución, y además el `renderHook` del botón «Ayuda» es un `onclick`
  inline. Sin esas dos excepciones el panel deja de responder.
- **Rutas públicas** (landing, denuncia ciudadana, la PWA de terreno):
  `script-src 'self' 'nonce-…'`, sin `unsafe-*`.
- `img-src 'self' data: blob: https://tile.openstreetmap.org` — los tiles del
  mapa. Sin esto el mapa queda en blanco.
- `worker-src 'self' blob:` — MapLibre descarga y dibuja en *workers*.
- `connect-src` con el origen del WebSocket de Reverb **derivado de
  `config('broadcasting.connections.reverb')`**, no escrito a mano: el host y el
  puerto cambian entre local, túnel y producción.
- `frame-src 'self'` — acá no hay YouTube ni Google Maps incrustados.
- `Cross-Origin-Opener-Policy: same-origin`.
- `X-Robots-Tag: noindex, nofollow` **siempre**: a diferencia de web-graneros,
  este sistema no tiene ninguna página que deba indexarse. Se resuelve con una
  cabecera fija, sin portar `App\Support\Indexacion`.

Sin `frame-ancestors`: manda `X-Frame-Options`. Incluir esa directiva desactiva
la cabecera por especificación, y aflojaría la protección contra el enmarcado sin
que nada falle a la vista.

**Verificación:** tests de Feature que afirmen la cabecera en `/admin` y en una
ruta pública (y que la pública NO traiga `unsafe-inline`); en navegador, consola
sin violaciones de CSP, tiles cargando y WebSocket conectado.

## Tanda 2 · SPA y acabado del panel

Activar `->spa()`, `->globalSearchKeyBindings()` y `->unsavedChangesAlerts()`.

`->spa()` es el punto delicado y entra **condicionado**: está documentado en el
ecosistema que al activarlo los scripts del cuerpo se duplican y quedan
observadores huérfanos, y acá el mapa vive dentro de un `wire:ignore` con su
propia instancia de MapLibre y suscripciones a Reverb —exactamente lo que se
rompe al navegar sin recargar—.

Criterio de aceptación, no opinión: un E2E navega Despacho → Mapa → Despacho →
Mapa y verifica que (a) el mapa sigue teniendo su instancia viva y sus
marcadores, (b) `Echo.connector.pusher.connection.state === 'connected'`, (c) la
consola no acumula errores y (d) no hay listeners duplicados. **Si no pasa, el
SPA no entra** y queda registrado por qué.

Acabado del `theme.css`: revisar foco visible —el selector `:focus-visible` de
Filament 5.7.1 viene con un paréntesis de más y deja el foco invisible—, densidad
y contraste en claro y oscuro, verificado por `getComputedStyle` y no por
captura.

## Tanda 3 · Tablero de despacho y mapa

Sin cambiar qué muestran; solo cómo se ven y se comportan:

- **Encuadre del mapa**: hoy el centro sale de `centroDelMapa()` y no considera a
  las patrullas. Medido: con un solo móvil en turno, el marcador cae en `x = 690`
  dentro de un mapa de 569 px de ancho —fuera de cuadro—, y la única forma de
  verlo es pulsar el botón con su código. El encuadre inicial debe incluir a los
  móviles activos.
- **Tres estados** diseñados en el tablero y en el mapa: carga (skeleton con la
  altura final, no spinner), vacío y error. Nunca una tarjeta en blanco.
- **Densidad**: la central mira estas dos pantallas todo el turno; prima ver más
  de un vistazo sobre el aire.

## Tanda 4 · Rendimiento medido

Presupuesto: **LCP < 2,5 s · INP < 200 ms (objetivo 150) · CLS < 0,1**.

- Trace real con Chrome DevTools sobre Despacho y Mapa, antes y después.
- Revisar N+1 en las consultas del tablero; agregaciones pesadas a Redis.
- **Carga diferida de MapLibre**: hoy entra en el bundle del panel completo, no
  solo en la página que lo usa.
- Cierra con un E2E de presupuesto, como el que ya vigila el escritorio de
  web-graneros.

## Orden y aislamiento

Las cuatro tandas son independientes y entran en este orden: 1 → 2 → 3 → 4. Cada
una se puede detener sin dejar el sistema a medias, y ninguna depende de que la
siguiente exista. Los checks del repo (`make test`, PHPStan nivel 8 sin baseline,
Pint) quedan en verde al cerrar cada tanda.
