# Mapa de la sala: paridad con el mapa de Filament

Fecha: 2026-09-23 · Pedido de César: «que el mapa quede como el de Filament, con recorrido en tiempo
real y reproducción de recorrido, datos flotantes, íconos animados, tipos».

## Qué tiene Filament y la consola no

`resources/js/mapa.js` + `app/Filament/Pages/MapaOperativo.php`:

1. Recorrido de un turno (línea), con **reproducción** punto a punto, hora, inicio/fin y los
   «Llegó al lugar» apareciendo cuando ocurrieron, más la línea de tiempo de eventos del turno.
2. Capa de **calor** de incidentes (filtros: tipo, meses, franja horaria, días) y de **cobertura**
   (dónde pasaron las patrullas, agregada por celda de ~110 m).
3. **Eventos en vivo** (últimas 12 h, lo último arriba).
4. **Seguir a un móvil** (el mapa lo persigue) y «sólo este».
5. Bandeja de incidentes **sin ubicar** y leyenda con conteos que no mienten.
6. Posición vieja (> 5 min) **translúcida**.

Y se agrega lo que Filament tampoco tiene: el **rastro en vivo** de cada móvil (la línea de sus
últimos 30 minutos, que se alarga con cada posición que llega por Reverb).

## Decisiones

- **Una sola lógica de servidor.** Se extrae de `MapaOperativo` a `App\Support\Mapa\DatosDelMapa`
  (métodos con parámetros explícitos, sin estado de Livewire). La página Filament delega en ella y
  sus tests actuales tienen que seguir verdes sin tocarlos: son el candado de la extracción.
- **Endpoints JSON de la consola** bajo `/consola/sala/mapa/…` (GET, mismo middleware de la
  consola), cada respuesta por una Data class de `app/Data/Consola/Sala/Mapa`, tipos generados.
  Permiso: `page_mapa_operativo`, el mismo que abre el mapa de Filament. Rutas en la lista blanca
  de Ziggy, una por una.
- **Ley 21.719.**
  - Ver el recorrido de un turno sigue dejando `activity('personas')` «consultó el recorrido GPS
    de un turno», venga de Filament o de la consola (un evento por consulta).
  - Los eventos del turno en la consola **no llevan los nombres** de los ocupantes (Filament los
    pone en «Comenzó el turno»): la sala identifica al MÓVIL, no a la persona. La ficha del turno
    en el panel sigue siendo el lugar para ver quién iba.
  - El rastro en vivo es la misma posición que la sala ya muestra, acotada a 30 minutos y sólo de
    turnos abiertos: no se audita por consulta, igual que el marcador en vivo.
  - Calor y cobertura: sólo coordenadas y peso, como en Filament.
- **Cliente.** Una barra de capas sobre el mapa (En vivo · Recorrido · Calor · Cobertura) y un
  panel inferior plegable con los controles y la línea de tiempo de la capa elegida (la zona del
  mapa en la sala mide ~400 px de ancho: un panel lateral no cabe). Las líneas y manchas son capas
  GeoJSON de MapLibre (no marcadores DOM). La lógica pura (armar GeoJSON, recortar el rastro,
  avanzar la reproducción, filtrar eventos por instante) vive en `sala/capasDelMapa.ts`, con
  tests; el componente sólo la conecta.
- **Reproducción:** ▶/⏸, deslizador para ir a cualquier instante, velocidad 1×/4×/16×, el móvil
  dibujado en el punto reproducido y los eventos que ya ocurrieron resaltados. Con
  `prefers-reduced-motion` la reproducción sigue funcionando (es el contenido, no decoración),
  pero sin el deslizamiento suave del marcador.
- **Accesibilidad.** Las capas son botones con `aria-pressed`; el deslizador es un `input range`
  con etiqueta y `aria-valuetext` con la hora; el calor y la cobertura dicen en texto qué muestran
  (la leyenda), no sólo con color.

## Fuera de alcance

- Asignar/reasignar desde la ficha del mapa: ya existe en la tarjeta (modal de asignación); se
  agrega un botón «Asignar» en la ficha que abre ESE mismo modal, sin lógica nueva.
- Rutas por calle (OSRM) para la cercanía: la línea recta basta para decidir en el mapa.
- Filtros y búsqueda del tablero: pedido aparte, va después.
