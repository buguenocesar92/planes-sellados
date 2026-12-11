---
paths:
  - 'resources/js/echo.js'
  - 'resources/views/partials/reverb-meta.blade.php'
  - 'config/broadcasting.php'
  - 'app/Events/**'
  - 'routes/channels.php'
---

# Tiempo real: la clave de Reverb NO puede venir de Vite

`import.meta.env.VITE_REVERB_*` lo **hornea Vite al construir**, y la imagen se construye
sin `.env` (lo excluye `.dockerignore`): el bundle sale con la clave vacía y
`wsHost:"localhost"`. En producción eso es el tablero congelado, el mapa sin posiciones y el
aviso de denuncia mudo — **con todo respondiendo *healthy***. Es el defecto más caro que ha
tenido este repo.

La clave viaja en `<meta name="reverb-key">` (`partials/reverb-meta.blade.php`), incluido en
panel y terreno. Si agregas una superficie nueva con tiempo real, incluye el partial o
llegará muda.

## El host sale de `broadcasting.connections.reverb.cliente`, NO de `options`

Son dos hosts distintos: `options` es el interno de Docker y el navegador termina
intentando `ws://reverb:8080`, que fuera del contenedor no existe. Lo detectó la CSP al
bloquearlo. Y es **la misma clave de la que sale `connect-src`**: hay una prueba que falla
si se separan. Candados: `ConfiguracionDeReverbEnElHtmlTest`, `CorsAppTest`.

## `wire:ignore` congela todo lo que envuelve

Meter un contador del servidor dentro del bloque que protege a Alpine lo deja pegado en el
número de la carga inicial. El patrón correcto: Echo se suscribe **una vez por página** y
reemite como evento de `window`; Alpine escucha con `x-on:…window` y se da de baja solo.
Suscribirse desde `x-init` duplica la alarma; una guardia a secas deja al componente nuevo
sin recibir nada.

## Si agregas un evento, engancha TODAS las superficies

El tablero no escuchaba `incidente.creado`: la denuncia entraba, quedaba «por confirmar» y
—sin confirmar no se despacha— el vecino avisaba y no pasaba nada. El widget del resumen
igual. Al emitir un evento nuevo, revisa tablero, widget y mapa, no solo el que motivó el
cambio.

## Los canales de difusión son privados y no llevan PII

Un canal de tiempo real es una copia del dato en el navegador de cualquiera que se
suscriba. Nada de nombres, RUT ni descripción del incidente en la carga útil.
