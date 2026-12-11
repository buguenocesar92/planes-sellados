---
paths:
  - 'app/Support/Csp/**'
  - 'app/Http/Middleware/CabecerasDeEndurecimiento.php'
  - 'app/Http/Middleware/NoncePorPeticion.php'
  - 'config/csp.php'
---

# Cabeceras de seguridad y política de contenido

## Quién escribe qué

| Pieza | Trabajo | Dónde se monta |
|---|---|---|
| `Spatie\Csp\AddCspHeaders` | Escribe `Content-Security-Policy` desde los presets | grupo `web` y ruta `/salud` (`bootstrap/app.php`), panel (`AdminPanelProvider`), y la ruta `/verificar-mfa` (`routes/web.php`) |
| `App\Support\Csp\PoliticaBase` | Todo lo que NO cambia entre superficies | clase abstracta, la heredan las dos |
| `App\Support\Csp\PoliticaDelSitio` | La estricta: `script-src 'self'` + nonce | `config/csp.php` → `presets` (es la de por omisión) |
| `App\Support\Csp\PoliticaDelPanel` | La excepción de Filament: `'unsafe-eval' 'unsafe-inline'`, sin nonce | parámetro del middleware en el panel y en `/verificar-mfa` |
| `App\Support\Csp\NonceParaVite` | Genera el nonce y lo reparte a Vite, a las vistas (`$cspNonce`) y a Horizon | `config/csp.php` → `nonce_generator` |
| `App\Http\Middleware\NoncePorPeticion` | Resuelve el nonce ANTES de dibujar y olvida el de la petición anterior | junto a `AddCspHeaders`, en las tres superficies |
| `App\Http\Middleware\CabecerasDeEndurecimiento` | Todo lo que no es CSP: nosniff, X-Frame-Options, Referrer, Permissions, COOP, HSTS, X-Robots-Tag, y quitar `X-Powered-By` | ídem |

**No se vuelve al middleware artesanal.** `SecurityHeaders.php` (149 líneas) armaba la
política concatenando cadenas: una directiva mal escrita no la detectaba nada, la política
solo se emitía si el `Content-Type` ya decía `text/html`, y el nonce se repartía desde una
variable local a tres sitios que tenían que coincidir. `SinCabecerasArtesanalesTest` falla
si la clase reaparece —comprueba `class_exists` además de `file_exists`, porque el classmap
optimizado la sigue resolviendo hasta que se corre `composer dump-autoload`— o si algún
archivo de `app/` escribe `'Content-Security-Policy'` a mano.

## Dos políticas, no una: lo estricto se hereda, lo flojo se escribe

El grupo `web` aplica `AddCspHeaders` **sin parámetro**, así que una ruta nueva nace con
`PoliticaDelSitio`. Aflojarla exige nombrar el preset en la ruta:

```php
Route::middleware(['auth', 'mfa', AddCspHeaders::class.':'.PoliticaDelPanel::class])
```

Funciona porque `AddCspHeaders::handle()` empieza con
`if ($this->hasCspHeader($response)) { return $response; }`: el middleware de ruta corre
por dentro del grupo, escribe primero, y el del grupo se calla. **No conviertas esto en una
sola política «para simplificar»**: la estricta cubre la landing, el ingreso, la consulta
de folio del vecino y el enlace público de ubicación, y colapsarlas significa `'unsafe-inline'`
en la superficie pública. Candados: `PoliticaDeSpatieTest` y `CabecerasDeSeguridadTest`.

## El panel NO lleva nonce en `script-src`

Por especificación, cuando la directiva declara un nonce el navegador **ignora
`'unsafe-inline'`**. `filament/filament` v5.7.6 escribe cinco `<script>` en línea sin
atributo en
`vendor/filament/filament/resources/views/components/layout/base.blade.php` (líneas 96,
100, 104, 148 y 156), y `grep -rln nonce vendor/filament/*/resources/views/` devuelve cero:
no hay forma de etiquetarlos. Con un nonce en `PoliticaDelPanel` esos guiones dejan de
correr **sin un solo error de servidor**.

Cuando Filament etiquete los suyos, endurecer es quitar `UNSAFE_INLINE` de
`PoliticaDelPanel::guiones()` y añadir `->addNonce(Directive::SCRIPT)`, **comprobando el
panel en el navegador**, que es donde se ve el daño.

## Un nonce vive exactamente una petición

Spatie lo guarda como binding `scoped`. Octane los vacía en cada operación, pero el proceso
de pruebas no, y un binding convertido en singleton tampoco. `NoncePorPeticion` hace
`forgetInstance('csp-nonce')` y lo resuelve de nuevo; `NoncePorPeticionTest` exige nonces
distintos en dos visitas seguidas del mismo proceso.

Acá va el nonce **real** y no el marcador derivado de `APP_KEY` que usa `web-graneros`:
este repositorio no cachea páginas ya renderizadas (`grep -c responsecache composer.lock` →
`0`). Si algún día se añade una caché de páginas, la salida **no** es el marcador —el
`str_replace` recorre todo el cuerpo, incluido lo que sale de la base de datos, y convierte
en nonce válido cualquier literal inyectado—: es dejar fuera de la caché las respuestas con
nonce, o autorizar esos guiones por hash.

## Las directivas que fallan EN SILENCIO

Van en `PoliticaBase`, o sea en las tres superficies:

| Directiva | Quién la pide | Síntoma si falta |
|---|---|---|
| `worker-src 'self' blob:` | MapLibre (mapa operativo) y FilePond (`public/js/filament/forms/components/file-upload.js`) | recuadro **gris** para siempre; `new Worker()` no lanza |
| `media-src 'self' blob:` | el reproductor de los archivos subidos | rectángulo **negro** con los controles puestos, en 0:00 |
| `connect-src … <origen de Reverb>` | el tablero y el mapa en vivo | el tiempo real deja de llegar, sin error en la página |
| `img-src … https://tile.openstreetmap.org` | los tiles del mapa | mapa en blanco |

`connect-src` lleva el **origen concreto**, nunca `ws:`/`wss:` sueltos: `ws:` vale para
`ws://lo-que-sea`, y por esta central pasan direcciones, coordenadas y la posición de todos
los móviles. Sale de `broadcasting.connections.reverb.cliente`, la MISMA clave que le
entrega el host al navegador (`partials/reverb-meta.blade.php`); ojo con `options.host`,
que es el que usa el servidor para publicar y en Docker es otro. Candado:
`CspConnectSrcAcotadoTest`.

## `frame-ancestors` no se declara

Desactiva por completo `X-Frame-Options`, por especificación. Manda la cabecera de
`CabecerasDeEndurecimiento` con `SAMEORIGIN`. Candado en `PoliticaDeSpatieTest`.

## Las rutas que no están en `routes/web.php`

- **`/salud`** (registrada en `bootstrap/app.php`, fuera de `web` para no abrir una sesión
  por cada consulta del monitor): lleva las tres piezas explícitas. Si se agrega una pieza
  al grupo `web`, se agrega también acá.
- **`/horizon`**: SÍ pasa por `web` (`config/horizon.php`), así que recibe la política
  estricta. Horizon dibuja su tablero desde un `<script type="module">` en línea, así que
  `NonceParaVite` le entrega el nonce con `Horizon::cspNonce()` en cada petición —es una
  propiedad estática y esto corre sobre Octane—. Sin eso, pantalla en blanco sin error.
  Candado: `HorizonBajoLaPoliticaTest`.
- **El panel**: arma su propia pila y NO hereda `web`. Lo que se agregue a una superficie
  hay que agregarlo a la otra; `SinCabecerasArtesanalesTest` lo comprueba sobre el código,
  no sobre la respuesta, para que el olvido se vea al leer el diff.

## Al escribir un test sobre la cabecera

Spatie arma la política con `implode(';', …)`, **sin espacio**. Un `explode('; ', $csp)`
—como el que traía el helper de `CabecerasDeSeguridadTest` de la época del middleware
artesanal— devuelve la política entera en un solo trozo, `str_starts_with('script-src')`
falla, la función devuelve cadena vacía y todos los `not->toContain(...)` pasan sin
comprobar nada. Falso verde silencioso.
