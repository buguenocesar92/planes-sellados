# Íconos de vehículos que giran según el rumbo — diseño

Fecha: 2026-11-19 · Sistema: seguridad-graneros · Slug: `iconos-de-vehiculos` · Interruptor Pennant `iconos-de-vehiculos` (nace apagado)

## Pedido

«Detectar cuando son autos o motos y mostrarlos en el mapa como Google Maps»: el móvil dibujado como vehículo visto desde arriba, girado hacia donde avanza.

## Lo que ya existe (y corrige la premisa)

- **El tipo no se detecta: se lee del registro.** `Vehiculo.tipo` (`App\Enums\TipoVehiculo`: `auto`, `moto`, `bicicleta`) ya viaja a la sala, al muro y por Reverb: `PatrullaDeSalaData::$tipo`/`$tipo_label` (`app/Data/Consola/Sala/PatrullaDeSalaData.php:17-19`, tipos generados en `resources/js/consola/types/generated.d.ts`) y `VehiculoActualizoPosicion::broadcastWith()` (`'tipo'`, `'tipo_label'`). `SalaDataTest.php:93-116` ya fija la lista cerrada de claves. **Detectarlo por velocidad u otra heurística queda descartado**: una moto en un taco anda como un auto, un auto en la avenida como una moto; sería un dato inventado que contradice el registro de flota que la Dirección mantiene, y el error se vería en la sala sin que nadie sepa por qué.
- **Los marcadores no son genéricos**: ya muestran la silueta *de lado* del tipo dentro de un círculo del color del estado (`resources/js/consola/sala/iconos.ts:59-73`, `marcadores.ts:552-561`; en el panel, `resources/js/mapa.js:83-93`). Lo nuevo es la vista **cenital** y el **giro**.
- **No hay rumbo en ninguna parte.** Ni el GPS de terreno lo manda, ni `posiciones_vehiculo` lo guarda (`PosicionVehiculo::$fillable`: `latitud`, `longitud`, `registrado_en`, `bateria`), ni el evento lo lleva.

## Dónde se dibujan patrullas

| Superficie | Archivo | ¿Entra? |
|---|---|---|
| Sala `/consola/sala` | `MapaDeLaSala.tsx` → `MapaVivo.tsx` + `sala/marcadores.ts` | Sí |
| Mapa en segunda pantalla `/consola/sala/mapa` | `SalaMapa.tsx` → `MapaDeLaSala` → `MapaVivo` | Sí |
| Muro `/consola/muro` | `Muro.tsx` → `MapaVivo` | Sí |
| «Mapa operativo» del panel `/admin/mapa` (oculto tras `mapas-del-panel`, apagado) | `resources/js/mapa.js` + `mapa-operativo.blade.php` | Sí, mínimo |
| Reproducción del recorrido (capa «recorrido» y `ReproduccionDeIncidente`) | `elementoDeMovilReproducido` | No (ver fuera de alcance) |
| App de terreno | `CroquisDelDestino.tsx`: flecha al destino y un punto «yo», sin mapa ni marcadores de patrulla | No |

## Decisiones

1. **Rumbo calculado en el navegador** (`resources/js/geo/rumbo.ts`, puro) entre la última posición desde la que se calculó (el *ancla*) y la nueva, sólo si están a ≥ **20 m**. Sin migración, sin APK, sin campo nuevo por el cable. Se descartó agregarlo al payload desde el servidor: obliga a leer la posición anterior en cada punto (justo lo que el plan `posiciones-en-vivo` está abaratando) y no mejora la precisión.
   - Umbral 20 m: el error de un GPS de teléfono en la calle anda en 5–10 m (dos lecturas de un móvil quieto pueden quedar a ~20 m); la app sólo manda un punto cada 25 m (`distanceFilter: 25`), así que en movimiento real no se nota.
   - El ancla no avanza mientras no se supere el umbral: el ruido no se acumula.
   - **Detenido no gira**: conserva el último rumbo (como Google Maps). Sin rumbo aún (recién cargado y sin rastro), el ícono queda de frente al norte de la pantalla y la ficha dice «sin rumbo todavía».
   - En la sala el rumbo de entrada sale del rastro que ya trae (`GET /consola/sala/mapa/rastros`); el muro no tiene rastro y gira desde la primera vez que el móvil se mueve.
   - Giro continuo por el lado corto (350° → 10° gira +20°).
2. **Ícono**: SVG propio, relleno blanco, frente hacia arriba, en el mismo círculo de color del estado con borde blanco (20 px de ícono en 32 px de círculo). El círculo no gira (es redondo); gira sólo el hijo del ícono. La raíz del marcador sigue sin transformación propia (regla de `marcadores.ts`). Auto: carrocería con parabrisas grande adelante y luneta chica atrás, espejos; moto: cuerpo ancho, manubrio adelante; bicicleta: cuadro fino, manubrio y hombros de quien pedalea. El frente se distingue del fondo en los tres.
3. **Contraste**: blanco sobre los colores de estado actuales — verde 700 5,0:1, ámbar 600 3,2:1, azul 700 6,7:1, gris 500 4,8:1 (≥ 3:1, 1.4.11) — y el borde blanco + sombra separa el círculo de las teselas claras y del modo noche, igual que hoy.
4. **El estado no depende del color** (1.4.1): se conservan intactos el nombre accesible («Patrulla M-07, Motocicleta, En camino»), la ficha y la leyenda. El giro es información visual nueva: la ficha la dice en palabras («avanza hacia el noreste»), 1.1.1.
5. **Mapa girado**: el operador puede girar el mapa de MapLibre; el ícono gira `rumbo − bearing` y, mientras el mapa gira (`rotate`), se reorienta sin animación. En el panel se usa `rotationAlignment: 'map'` de MapLibre (los marcadores del panel se recrean en cada repintado).
6. **Animación**: 600 ms `ease-out` por CSSOM (sin `style=` en el HTML, CSP). Sin animación con `prefers-reduced-motion`, con la pestaña oculta, en el primer giro de un elemento recién creado y al girar el mapa. El panel no anima (recrea marcadores).
7. **Rendimiento**: no se recrean marcadores por posición: el giro escribe un `transform` en el hijo existente y sólo si cambió. La clave del marcador suma `:c`/`:l` (interruptor) y nada más. El rastro se lee por ref, para no volver a meterlo en las dependencias del efecto de marcadores que el plan `rendimiento-consola` acaba de sacar.
8. **Interruptor** `iconos-de-vehiculos` (`config/features.php`, `false`). Viaja como booleano en la prop compartida `app.iconos_de_vehiculos` (sala, segunda pantalla y muro; closure, se evalúa por respuesta) y al panel por `@js(Feature::active(...))` en el Blade. Apagado: el marcador y la leyenda de siempre, byte a byte. Las pantallas lo toman al recargar (el muro, al recargarse).
9. **Base de rama**: `feature/claude-rendimiento-consola-20261119` (que ya contiene `posiciones-en-vivo` hasta `9744e62b`): reescribe el efecto de marcadores de `MapaVivo.tsx`, `store.ts`, `useSalaEnVivo.ts`, `mapa.js` y `VehiculoActualizoPosicion`. Construir sobre `develop` chocaría en las mismas líneas.

## Privacidad (Ley 21.719)

Ningún dato personal nuevo: el tipo ya viajaba; el rumbo se deriva en el navegador de coordenadas que la sala ya recibe y no se guarda, no se registra ni se envía. Nada en logs ni Telegram.

## Fuera de alcance

- Girar el móvil durante la reproducción del recorrido (sala capa «recorrido» y `ReproduccionDeIncidente`): el punto reproducido salta entre posiciones con huecos de tiempo; se ve con la silueta de lado como hoy.
- App de terreno: no dibuja patrullas; sumar un mapa con la posición propia es otra función, y terreno no tiene interruptor (el APK es la vuelta atrás).
- Rumbo del sensor (brújula/`heading` del GPS nativo): exigiría APK y campo nuevo.
- Mostrar el interruptor en «Interruptores del sistema» del panel (hoy sólo `php artisan feature`).
