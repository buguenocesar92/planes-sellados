# Navegación al incidente y cola visible en la app de terreno · Spec corto

Fecha: **2026-09-27** · Repo `seguridad-nivelar` (checkout `fase4-completar`) · Backlog:
`docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md` líneas 115 y 118.

Dos funcionalidades P2 del APK de terreno (`resources/app-terreno/`).

## 1. Navegación hasta el incidente

**Qué.** El botón «Cómo llegar» de la tarjeta del incidente asignado abre la app de mapas del
teléfono con el destino ya cargado.

**Por qué.** El patrullero hoy copia o memoriza la dirección para navegar por su cuenta; son
coordenadas que el servidor ya le mandó con el incidente (`incidente.latitud`/`longitud`), así
que compartir un enlace `geo:` con esas mismas coordenadas no expone nada nuevo.

**Estado real al empezar esta tarea.** El botón, su visibilidad condicionada a que el incidente
tenga coordenadas y el cableado `alIrAlLugar` → `accionesDelTurno.comoLlegar()` ya existen
(commit `1dad320`, 2026-09-21) y están cubiertos por `IncidenteAsignado.test.tsx`. Lo que falta:

1. `comoLlegar()` (`resources/app-terreno/turno.ts`) arma el enlace `geo:lat,lng?q=lat,lng` **sin
   etiqueta**. Se le agrega `(Incidente)`, la etiqueta genérica que pide el encargo — nunca el
   folio, el tipo ni ningún dato del reportante, que sí viajan en la tarjeta pero no tienen por
   qué viajar en la URL que abre otra app.
2. `comoLlegar()` no tiene ningún test propio: `Terreno.test.tsx`/`PantallaDeTurno.test.tsx` la
   mockean y `IncidenteAsignado.test.tsx` sólo prueba que el botón llama a `alIrAlLugar`. Se
   agrega `turno-como-llegar.test.ts` (mismo patrón que `turno-central.test.ts`, que ya prueba
   `llamarALaCentral()` con la misma técnica `window.open(..., '_system')`).

**Datos.** Sólo `latitud`/`longitud` del incidente, que el teléfono ya tiene en pantalla. Ningún
dato del reportante viaja en la URL.

**Permisos.** Ninguno nuevo: el botón vive dentro de la tarjeta del incidente asignado, que ya
sólo ve el patrullero titular o de apoyo de ese turno.

**Privacidad (Ley 21.719).** No hay tratamiento nuevo de datos personales: no se manda nada al
servidor, sólo se abre un enlace local del teléfono. La etiqueta del punto es genérica
(«Incidente»), nunca el nombre de un ocupante ni una descripción libre que pudiera contener datos
de terceros.

**Accesibilidad.** El botón ya existe con `Boton` (variante `contorno`, ícono `IconoNavegar`) y
hereda el área táctil mínima de 44×44 del componente compartido; su nombre accesible es el texto
visible «Cómo llegar», sin cambios.

**Sin dependencias nuevas.** `window.open(url, '_system')` es la misma técnica que ya usa
«Llamar a la central»; no hace falta ningún plugin de Capacitor.

## 2. La cola visible

**Qué.** El patrullero ve, en la pantalla del turno, «Después de este tienes N en cola» cuando su
móvil tiene incidentes esperando en `cola_de_turno` (Task 5 de `sala-mejoras`,
`app/Services/Despacho/ColaDeDespacho.php`).

**Por qué.** La cola por patrulla ya existe para la sala (el operador ve «Ocupadas» con
`en_cola` por móvil, `AccionesDeSalaController::ocupadas()`), pero el patrullero no tiene forma
de saber si detrás del incidente que atiende hoy vienen más. Es el mismo dato, visto desde el
otro lado.

**Datos y cómo se calcula.** `PatrulleroController::turnoComoArray()` agrega la clave `en_cola`:
cuántas filas de `cola_de_turno` del turno resuelto por el middleware (`SoloPatrulleroConTurno`,
el turno del PROPIO patrullero autenticado — nunca un `turno_id` que mande el cliente) siguen
esperando un incidente `pendiente`. Mismo criterio que `AccionesDeSalaController::ocupadas()`
(sólo cuenta pendientes: una fila vieja de un incidente que ya tomó otra patrulla no cuenta).

**Permisos / IDOR.** El turno viene del middleware, resuelto a partir del usuario autenticado por
Sanctum con la habilidad `terreno`: un patrullero jamás puede pedir la cola de otro turno. El test
Pest lo cobra con dos turnos y dos colas distintas.

**Contrato de tipos.** `en_cola: number` se agrega a la interfaz `Patrulla` de
`resources/app-terreno/tipos.ts` (a mano, como el resto del contrato del terreno: §3.6 de la Fase
3 — el terreno no consume Data classes) y queda cubierto por el candado existente
`ContratoDeTiposDeTerrenoTest`, sin que haga falta tocarlo: compara las claves de la respuesta
real contra las declaradas en la interfaz.

**UI.** Bajo la tarjeta del incidente asignado (`IncidenteAsignado.tsx`), un texto claro:
«Después de este tienes {N} en cola.» sólo cuando `en_cola > 0` — sin cola no hay nada que decir,
y menos aún un «0» que obligue a leer para descartarlo.

**Accesibilidad.** Texto plano dentro de la sección existente (hereda su contraste y tipografía);
no es información sólo de color ni de ícono.

**Privacidad.** El número no dice qué incidentes son ni de quién: sólo un conteo.
