# Aviso a la central: patrulla en turno cruza el límite comunal (solo servidor)

Fecha: 2026-09-27 · Backlog: `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md:103-104`
(«Geocercas: aviso si una patrulla sale de la comuna…»). **Esta tarea es solo la parte de
SERVIDOR**: deja el payload y la bitácora listos; la pantalla de la consola no se toca (otros
agentes trabajan en `resources/js/consola` en paralelo) y queda anotada en `docs/PENDIENTE.md`.

## 1. Qué y por qué

Cuando una patrulla EN TURNO ABIERTO manda una posición, el servidor ya sabe si cae dentro o
fuera de la comuna real (`App\Support\Territorio\LimiteComunal::contiene()`, el mismo polígono
OSM que valida la denuncia ciudadana). Hoy ese dato se calcula para la denuncia pero no para el
propio móvil: la central no se entera cuando una patrulla sale de Graneros. Avisar solo en el
CAMBIO de estado (no en cada posición) es lo que lo hace útil: una patrulla que patrulla el borde
de la comuna reporta cada 15-20 s y no puede generar un aviso por punto.

## 2. Dónde se detecta

Único punto de escritura de la posición: `Vehiculo::registrarPosicion()` (ya lo dice su propio
docblock: «único punto por donde se actualiza la posición»). Justo antes de sobrescribir
`ultima_lat`/`ultima_lng`, ese método todavía tiene la posición ANTERIOR en memoria. El cruce se
detecta comparando `LimiteComunal::contiene()` sobre la posición anterior contra la nueva, **sin
tabla ni columna nueva**: no hace falta persistir un booleano «¿está dentro?», porque `ultima_lat`/
`ultima_lng` YA son ese estado. Consecuencias de este diseño:

- Un punto que llega tarde (la cola sin conexión) y que `registrarPosicion()` descarta por viejo
  (no pisa `ultima_*`) tampoco dispara un cruce: es coherente con «esto no es la posición actual».
- La primera posición que reporta un móvil (`ultima_lat`/`ultima_lng` todavía `null`) no tiene un
  «antes» con el que comparar: no es un cruce, es el primer dato. No avisa.
- Solo aplica con `$turno` no nulo y `$turno->estado->estaAbierto()`: sin turno abierto no hay
  «patrulla en turno» de la que avisar (la app de terreno solo llama con un turno ya abierto,
  `SoloPatrulleroConTurno`, pero el modelo lo vuelve a comprobar porque otros llamadores, como
  `SimuladorDeTurno`, no pasan por ese middleware).

## 3. Mecanismo de aviso: evento broadcast nuevo, no `PoliticaDeAvisos`

`PoliticaDeAvisos`/`Aviso` (avisos que escalan a correo con SLA en minutos) están construidos
sobre `EstadoIncidente`: cada «hecho» tiene un incidente detrás y un ciclo `yaFueAtendido()`. Un
cruce de límite no es un incidente y no tiene ese ciclo de vida -no hay nada que «atender» ni que
escalar a la hora-, así que forzarlo ahí sería el defecto que esa clase existe para evitar (un
hecho sin encaje real en la política). Se usa en cambio el mismo patrón que
`VehiculoActualizoPosicion`: evento `ShouldBroadcast` nuevo (`PatrullaCruzoLimiteComunal`) en el
canal `central` -la misma audiencia ya suscrita, gobernada por el mismo permiso
`view_any_incidente`-, emitido con `AvisoEnVivo::intentar()` para que un Reverb caído no le
impida a la central seguir despachando.

## 4. Datos y privacidad (Ley 21.719)

El payload (`broadcastWith()`) lleva **solo** `codigo` (del móvil) y `sentido` (`salio`/`volvio`).
Nunca la posición ni quién conduce: la ubicación de un funcionario es dato personal y ya hay un
evento aparte (`VehiculoActualizoPosicion`) que la lleva, acotado a quien despacha. El constructor
del evento recibe primitivos, no el modelo `Vehiculo`, para que una columna nueva en `vehiculos`
el día de mañana no amplíe este payload sin que alguien lo note.

La bitácora (`activity('territorio')`, sobre el `Turno`) registra el cruce -`vehiculo_id`,
`codigo`, `sentido`- **sin coordenadas**: es lo mismo que exige la cadena de custodia de fotos y
el canal de cámaras, aplicado acá.

## 5. Lo que falta (interfaz, otra tarea)

La sala (`resources/js/consola/sala`) no se toca en esta tarea. Falta, cuando corresponda:
suscribir `useSalaEnVivo.ts` al evento `vehiculo.cruce_limite` del canal `central`, declarar su
tipo en `sala/tipos.ts` (mismo criterio que `vehiculo.posicion`: los payloads de Reverb se
declaran a mano porque son el contrato de `app/Events/*`), y decidir cómo se muestra (¿toast?,
¿ícono en la tarjeta de la patrulla?, ¿lista de cruces recientes?). Anotado en `docs/PENDIENTE.md`.

## 6. Accesibilidad

No aplica todavía: esta tarea no agrega ninguna pieza visual. La futura pantalla de la consola
tendrá que anunciar el cruce sin depender solo de color (WCAG 2.2 AA), igual que el resto de la
sala.
