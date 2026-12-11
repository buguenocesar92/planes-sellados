# De `SecurityHeaders` artesanal a `spatie/laravel-csp`

Fecha: 2026-09-10 · Rama: `fix/aflojar-candados-de-acceso`

## El problema

`app/Http/Middleware/SecurityHeaders.php` (149 líneas) arma la política de contenido
concatenando cadenas dentro de un `implode('; ', [...])`, con tres variantes elegidas por
`$request->is(...)` en el mismo método que fija las otras nueve cabeceras. Es una de las
copias divergentes del ecosistema: `licencias-graneros`, `control-acceso-graneros` y el
scaffold ya migraron a `spatie/laravel-csp` con presets tipados.

Lo que la copia artesanal cuesta acá:

- Una directiva mal escrita (`worker-src` con guion de más) no la detecta nada: el
  navegador la descarta en silencio y el síntoma aparece semanas después, en terreno.
- La política solo se escribe si el `Content-Type` ya dice `text/html` cuando le toca
  correr al middleware. Una respuesta HTML que fije el tipo más tarde sale **sin
  política** y nadie se entera.
- El nonce se reparte en tres sitios (`View::share`, `Vite::useCspNonce`, la cadena de la
  cabecera) desde una variable local: si alguien mueve una línea, el HTML lleva un nonce y
  la cabecera otro, y los guiones dejan de correr sin un solo error de servidor.

## Estado verificado HOY, en este repositorio (no heredado de otro)

Inventario con `curl` real contra `seguridad-graneros-app-frankenphp` (puerto 8000 dentro
del contenedor, 8071 fuera). Ver la tabla completa en el plan.

| Comprobación | Resultado en ESTE repo |
|---|---|
| ¿La rama `/admin` del middleware es código muerto? | **NO.** `SecurityHeaders::class` está registrado en `AdminPanelProvider::middleware()` y `curl /admin/login` devuelve la política del panel (`script-src 'self' 'unsafe-eval' 'unsafe-inline'`) más `X-Robots-Tag`. Igual que en `control-acceso`. |
| ¿Filament etiqueta sus guiones en línea? | **NO.** `grep -rln nonce vendor/filament/*/resources/views/` → cero. `vendor/filament/filament/resources/views/components/layout/base.blade.php` (v5.7.6) escribe cinco `<script>` sin `nonce` en las líneas 96, 100, 104, 148 y 156. → El panel NO puede llevar nonce en `script-src`. |
| ¿Hay caché de páginas enteras? | **NO.** `grep -c responsecache composer.lock` → `0`; no hay middleware de caché de respuestas. → Va **nonce real**, no marcador HMAC. |
| ¿FilePond está publicado? | **SÍ.** `public/js/filament/forms/components/file-upload.js` (rastreado por git). → `worker-src 'self' blob:` se queda. |
| ¿Vive la PWA de terreno? | **A MEDIAS, a propósito.** `public/sw.js` y `public/manifest.webmanifest` existen y están rastreados (commit `ff6422d`), `terreno/index.blade.php` enlaza el manifiesto, pero **ninguna vista ni script llama a `navigator.serviceWorker.register`**: el worker está construido y sin activar, exento con motivo en `CandadosDelEcosistemaTest`. → No se inventan directivas nuevas; `worker-src 'self' blob:` ya autorizaría `/sw.js` el día que se registre. |
| ¿Hay nonce real en uso fuera del panel? | **SÍ.** `ubicacion/solicitar.blade.php`, `profile.blade.php` y `onboarding/scripts.blade.php` escriben `<script nonce="{{ $cspNonce }}">`. → La variable `$cspNonce` tiene que seguir existiendo. |

**Diferencia de fondo con `control-acceso`**: allí toda la política es una sola porque
todo es panel. Acá hay **tres superficies con tres `script-src` distintos** y la más
estricta (`'self'` + nonce, sin `unsafe-*`) cubre el ingreso, la landing, la consulta de
folio y el enlace público de ubicación. Colapsarlas en una sola política sería aflojar
`'unsafe-inline'` en la superficie pública del vecino: no se hace.

## Lo que se construye

Cuatro clases de política, el patrón del scaffold (`PoliticaBase` + hijas), más el
generador de nonce y los dos middleware:

| Pieza | Trabajo |
|---|---|
| `App\Support\Csp\PoliticaBase` | Todo lo que NO cambia entre superficies: `default-src`, `style-src`, `img-src` (+ `tile.openstreetmap.org`), `font-src`, `worker-src`, `media-src`, `connect-src` (+ tile + el origen concreto de Reverb), `object-src 'none'`, `base-uri`, `form-action`, `frame-src`. |
| `App\Support\Csp\PoliticaDelSitio` | `script-src 'self'` + nonce. Preset por omisión en `config/csp.php`. |
| `App\Support\Csp\PoliticaConAlpine` | `script-src 'self' 'unsafe-eval'` + nonce. Solo `/terreno` y `/denuncia`. |
| `App\Support\Csp\PoliticaDelPanel` | `script-src 'self' 'unsafe-eval' 'unsafe-inline'`, **sin** nonce. Solo `/admin/*` y `/verificar-mfa`. |
| `App\Support\Csp\NonceParaVite` | Genera el nonce y lo reparte en el mismo acto: `Vite::useCspNonce()` y `View::share('cspNonce')`. |
| `App\Http\Middleware\NoncePorPeticion` | Olvida el nonce de la petición anterior y lo resuelve ANTES de dibujar. |
| `App\Http\Middleware\CabecerasDeEndurecimiento` | Las nueve cabeceras que no son CSP, con los MISMOS valores exactos, incluida la retirada de `X-Powered-By` y la lista blanca de indexables. |

`SecurityHeaders.php` se borra, con dos candados que fallan si vuelve o si alguien escribe
`'Content-Security-Policy'` a mano en `app/`.

## Cómo se elige la política por superficie

`Spatie\Csp\AddCspHeaders::handle()` v3.29 tiene esta guarda:

```php
// Ensure custom CSP middleware registered later in the stack gets precedence
if ($this->hasCspHeader($response)) {
    return $response;
}
```

El middleware de ruta corre **por dentro** del grupo `web`, así que su post-proceso
escribe primero y el `AddCspHeaders` del grupo se calla. Por eso:

- grupo `web` → `AddCspHeaders::class` sin parámetro (lee `config('csp.presets')` =
  `PoliticaDelSitio`), y así una ruta nueva **nace con la política estricta**;
- `/terreno` y `/denuncia` (GET y POST) → `AddCspHeaders::class.':'.PoliticaConAlpine::class`;
- `/verificar-mfa` → `AddCspHeaders::class.':'.PoliticaDelPanel::class`;
- panel (`AdminPanelProvider`) → `AddCspHeaders::class.':'.PoliticaDelPanel::class`, más
  `CabecerasDeEndurecimiento` y `NoncePorPeticion`, porque el panel arma su propia pila y
  NO hereda el grupo `web`;
- `/salud` (fuera de `web`, en `bootstrap/app.php`) → las tres piezas explícitas, como
  hoy lleva `SecurityHeaders` explícito.

## Dos cambios de conducta, los dos deliberados

1. **La política se emite en TODA respuesta**, no solo si el `Content-Type` ya decía
   `text/html`. En un JSON o en una descarga la cabecera no gobierna nada —es inocua— y a
   cambio ninguna página se queda sin ella por el orden en que se fija el tipo.
2. **El separador entre directivas pasa de `"; "` a `";"`** (así lo arma
   `Policy::getContents()`). La gramática de CSP lo admite igual; lo que hay que tocar son
   los tests que partían la cabecera con `explode('; ', ...)`.

Un tercero, más chico: `/admin/reporte-operacion/exportar` es una ruta del grupo `web` que
casa con `admin/*` y hoy recibe la política del panel. Es una **descarga CSV**: la CSP no
gobierna nada ahí, así que pasa a la política estricta del sitio en vez de arrastrar
`'unsafe-inline'` a una respuesta que no ejecuta JavaScript. Es endurecer, no aflojar.

## Lo que NO se toca

- El trabajo reciente de la rama (`fix/aflojar-candados-de-acceso`): límites de login/MFA,
  el CI de Chrome, el service worker de terreno.
- Los 4 errores de tipo preexistentes de `e2e/tests/presupuesto.spec.ts` (`Page`,
  `Culpable`): no son de este cambio.
- El valor de reserva de `connect-src` cuando falta la configuración del cliente de Reverb
  (`wss://127.0.0.1:8080`): lo fija un test existente y se conserva idéntico. Cambiarlo por
  la cadena vacía —como hizo `control-acceso`— sería otra decisión, con su propio test.

## Riesgos

| Riesgo | Contención |
|---|---|
| Colapsar las tres políticas en una y aflojar `'unsafe-inline'` en la superficie pública | Test parametrizado sobre `/terreno`, `/denuncia`, `/login`: `script-src` sin `unsafe-inline`. |
| Declarar el nonce en la política del panel y dejar Filament sin JS, sin error de servidor | Test: `/admin` no contiene `nonce-` y sí `'unsafe-inline'`. |
| Perder una cabecera al reescribir | Test que compara las once cabeceras en las dos superficies, más el `curl` de antes/después. |
| Registrar las piezas solo en `web` y dejar `/admin` desnudo | Test que lee el código de `bootstrap/app.php` y de `AdminPanelProvider` y exige las tres en las dos. |
| `connect-src` con `ws:`/`wss:` sueltos | `CspConnectSrcAcotadoTest`: falla si aparece un esquema suelto. |
| El classmap optimizado sigue cargando la clase borrada | `composer dump-autoload` después de borrar, y el candado comprueba `class_exists` además de `file_exists`. |
