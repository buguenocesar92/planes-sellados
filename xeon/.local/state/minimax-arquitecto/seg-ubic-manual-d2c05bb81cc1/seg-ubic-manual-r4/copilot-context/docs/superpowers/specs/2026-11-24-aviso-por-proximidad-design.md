# Aviso por proximidad: la patrulla libre que pasa cerca de un incidente pendiente se entera

- **Fecha:** 2026-11-24. César decidió la opción A ese mismo día (encargo recibido a través de la sesión coordinadora dev-b4).
- **Repo y rama:** `muni-graneros/seguridad-graneros`, rama `feature/claude-aviso-proximidad-20261124`.
- **Base de diseño:** `origin/develop` en `ef1f1e7f`. Todos los archivo:línea de este documento se refieren a ese commit.
- **Plan:** `.superpowers/minimax/aviso-proximidad/plan.md`.
- **Dependencia:** `Turno::despachables()` llega con el #305 (dev-26), que todavía no está en `develop`. El plan parte de
  `develop` con #305 ya mergeado. Si al construir no ha entrado, se hace merge de `develop` primero (ver §9).

## 1. El problema y por qué

Una patrulla sin asignación que hace su ronda puede pasar a 100 m de un incidente pendiente que nadie ha tomado, y ni
ella ni la central se enteran. El incidente espera en la cola mientras la ayuda pasa al lado. Lo que se quiere es que el
servidor, que ya recibe el rastro de cada móvil, se dé cuenta y le ofrezca el incidente a esa patrulla. Si lo toma, el
incidente queda asignado al tiro y la central lo sabe en el acto.

**Qué cuenta como éxito:**

- un pendiente sin asignar se le ofrece a la patrulla libre que pasa cerca;
- tomarlo cuesta un toque;
- dos patrullas nunca quedan con el mismo incidente;
- la central conserva el control: ve quién lo tomó y puede reasignar o anular.

**Qué sería un fracaso, aunque técnicamente funcione:**

- Ruido: que los patrulleros dejen de mirar los avisos.
- Gasto de batería en el teléfono.
- Exponer datos del denunciante a una patrulla que no tomó el incidente.
- Degradar la ingesta del rastro con 100 o más vehículos.
- Saltarse alguna regla del Despachador, por ejemplo la del pánico o la de la dotación.

## 2. Cómo funciona hoy (lo que toca el cambio)

- **El rastro no trae velocidad.**
  - Llega por `POST /api/patrullero/ubicacion` y `/ubicacion/lote` (`routes/api.php:161-167`, `PatrulleroController@ubicacion`).
  - Trae solo `latitud`, `longitud`, `capturado_en` y `bateria` (`PatrulleroController.php:873-882`). No trae velocidad,
    rumbo ni precisión.
  - El teléfono manda un punto cada 25 m de movimiento, como máximo uno directo cada 12 s (`terreno-nativo.js:144`, `:554`).
    No es cada 15 s.
- **Cuándo avanza la posición en vivo.**
  - `Vehiculo::registrarRastro()` (`Vehiculo.php:387`) guarda el punto, bloquea el vehículo y avanza la posición en vivo
    (`:496`).
  - Solo si avanzó difunde con `AvisoEnVivo::intentar(...)` (`:447`).
  - El molde más parecido es la geocerca comunal, `avisarSiCruzoElLimiteComunal()` (`:545-591`): avisa solo en el cambio
    y registra en `activity('territorio')`.
- **Turno.**
  - `estado` abierto o cerrado; `estado_despacho` Disponible, EnCamino, EnSitio o FueraServicio. `puedeRecibirDespacho()`
    solo es verdadero en Disponible.
  - `atiendeUnIncidente()` (`Turno.php:367`) cubre titular, apoyo y pánico propio.
  - `OpcionesDeDespacho::turnosDisponibles()` (~`:165`) es el filtro de «a quién se le puede despachar» que ya usa la sala.
- **Incidente.**
  - Pendiente solo puede pasar a Asignado o Cancelado.
  - `Prioridad` es baja, media o alta.
  - El pánico es `ReglaDelPanico::esPanico()` (código `panico_patrulla`).
  - La ubicación es `decimal(10,7)` y puede ser nula, con un índice `[latitud, longitud]`. No hay tipo espacial.
  - PII: `reportado_por`, `reportante_*` (cifrados), `persona_id`, `direccion` y `descripcion`. Estos dos últimos son
    texto libre que puede llevar datos personales; la dirección puede ser el domicilio del denunciante.
  - Puede estar en la cola de un turno concreto (`cola_de_turno`).
- **Despachador** (`app/Services/Despacho/Despachador.php`).
  - `asignar()` (`:80`) entra en `despacharA()` (`:165`), que corre en una transacción con `attempts: 3`. Bloquea primero
    el turno y después el incidente. Valida:
    - que el turno esté abierto y Disponible;
    - la dotación y el vehículo activo (`exigirQuePuedaRecibir`, `:920`);
    - la regla del pánico.
  - Con eso pasa el incidente a Asignado y el turno a EnCamino.
  - Si el incidente ya no está Pendiente, lanza `TransicionInvalida`.
  - Emite `IncidenteAsignado` a `central` y a `turno.{id}`.
  - No revisa permisos: eso es responsabilidad de quien lo llama.
- **API de terreno.**
  - Pila de middleware: versión mínima, `auth:sanctum`, throttle, 2FA, habilidad `terreno` y `SoloPatrulleroConTurno`. El
    turno sale del token, nunca del cuerpo.
  - Las acciones usan `throttle:terreno-acciones` y `AccionIdempotente`.
  - `aceptar` exige `turno_id === turno`, así que no sirve para tomar un incidente sin asignar.
- **Tiempo real.**
  - Reverb, canal `turno.{turno}` (`routes/channels.php:90-104`).
  - La app escucha `turno.{id}` en `tiempo-real.js:249-261` (`escucharTurno`) y los avisos al usuario en `:280-300`.
  - Contrato de `AvisoDeTerreno` (`app/Events/Terreno/AvisoDeTerreno.php`): `{tipo, id, version: 1, emitido_en, ...}`, sin PII.
- **App de terreno** (React 19 + TS, sin Tailwind).
  - El molde de aviso con acción es `ui/AvisosDeLaCentral.tsx`: región `role="alert"`, botones `Boton` y CSS propio en
    `terreno.css:619-652`.
  - El store es `turno.ts` y la API, `api.js` (`pedir()`). Un 409 o un 422 son definitivos: no se reintentan
    (`reintentos.js:46-58`).
- **Distancia:** `App\Support\Geo::distanciaEnMetros()` (haversine). La configuración va en `config/despacho.php` con
  `VariableDeEntorno`. Los interruptores van en Pennant (`config/features.php`).

## 3. Objetivos, no objetivos y anti-objetivos

**Objetivos:**

- Detección en el servidor con el rastro que ya llega, sin pedirle nada nuevo al teléfono.
- Aviso en la APK con tipo, prioridad y distancia, y los botones «Tomarlo» y «Seguir».
- «Tomarlo» asigna al tiro pasando por el Despachador, y la central queda avisada en la sala.
- Anti-ruido, concurrencia segura, privacidad, trazabilidad y escala para 100 o más vehículos.

**No objetivos (fuera de alcance):**

- Tocar la captura de GPS del teléfono, ya sea la frecuencia o mandar velocidad.
- Cambiar el evento `.vehiculo.posicion` o el mapa de la sala. Eso lo lleva dev-26.
- Despacho automático sin consentimiento de la patrulla.
- Rutas por calle (OSRM) para la distancia del aviso.
- Avisar a patrullas ocupadas.
- Permitir que una patrulla **tome** un pánico o una emergencia ciudadana: de esos solo se avisa para informar (§5.2).
- Notificaciones push con la app cerrada (FCM).

**Anti-objetivos:**

- Avisar dos veces por el mismo auto, una por cada teléfono de la dotación.
- Que el aviso incluya la dirección textual o la descripción antes de tomar el incidente.
- Que un patrullero pueda autoasignarse cualquier incidente conociendo su id.

## 4. Enfoques considerados

1. **Revisión sincrónica en la petición del rastro**, como la geocerca comunal.
   - A favor: es simple y el aviso es inmediato.
   - En contra: agrega una consulta espacial a cada punto, dentro de la transacción con el vehículo bloqueado, y con
     100 o más vehículos alarga la ingesta. Se descarta.
2. **Un job en cola por vehículo**, disparado cuando la posición en vivo avanza, con un antirrebote por vehículo.
   **(Elegido.)**
   - La ingesta solo hace un `Cache::add` y un `dispatch` después del commit.
   - El cálculo corre en la cola `posiciones`, que ya tiene su supervisor en Horizon (`config/horizon.php:349`) y no le
     quita cupo a `avisos`.
   - Como se engancha en el avance de la posición en vivo del **vehículo**, no en el punto de cada teléfono, no avisa
     dos veces por el mismo auto. Además encaja con la fusión de teléfonos que prepara dev-26.
3. **Un barrido periódico** (scheduler cada N s) que cruza todos los móviles libres contra todos los pendientes.
   - A favor: está desacoplado del rastro.
   - En contra: suma una latencia de hasta N s, trabaja aunque nadie se mueva y concentra la carga en picos. Se descarta.

## 5. Diseño

### 5.1 Datos

Tabla nueva **`avisos_de_proximidad`**, con migración aditiva:

| Columna | Tipo | Nota |
|---|---|---|
| `id` | bigint | |
| `turno_id` | FK → turnos | |
| `incidente_id` | FK → incidentes | |
| `distancia_m` | unsigned int | Distancia al momento del aviso |
| `estado` | string (enum `EstadoAvisoDeProximidad`) | `avisado`, `tomado`, `dejado_pasar`, `retirado` |
| `avisado_en` | timestamp | |
| `resuelto_en` | timestamp, null | |

- Índices: `[turno_id, incidente_id, avisado_en]` (enfriamiento y validación de la toma) e `[incidente_id, estado]`
  (retiro).
- La tabla no guarda coordenadas del móvil ni PII.
- Es la fuente de verdad del enfriamiento y la prueba de que hubo aviso. Para tomar un incidente se exige un aviso
  vigente, lo que cierra el IDOR de «autoasignarse cualquier id».

### 5.2 Configuración

En `config/despacho.php`, en una clave nueva `proximidad`, con `VariableDeEntorno`:

| Clave | Por defecto | Para qué |
|---|---|---|
| `radio_m` | 300 | Radio del aviso |
| `enfriamiento_s` | 600 | No repetir el mismo par móvil e incidente |
| `enfriamiento_dejado_pasar_s` | 1800 | Después de «Seguir», un silencio más largo para ese par |
| `vigencia_s` | 300 | Hasta cuándo se puede tomar un aviso |
| `velocidad_maxima_kmh` | 60 | Por encima de esto no se avisa (velocidad de carretera) |
| `antirrebote_s` | 10 | Como máximo una revisión por vehículo en ese lapso |
| `prioridad_minima` | `baja` | Avisar desde esta prioridad hacia arriba |
| `frescura_s` | 60 | No avisar con una posición en vivo más vieja que esto (un lote atrasado tras un túnel), como hace `CRUCE_EN_VIVO_HASTA_S` |
| `tipos_solo_informativos` | `['panico_patrulla', 'emergencia_ciudadana']` | Códigos de `TipoIncidente` que se avisan **solo para informar**: sin botón «Tomarlo», porque los despacha la central |

Interruptor Pennant **`aviso-por-proximidad`**, administrable desde el panel con `InterruptoresAdministrables`.
**Decisión mía:** nace **apagado**. Las APK anteriores no escuchan `incidente.cercano`, así que con el interruptor
encendido el servidor registraría avisos que nadie ve y gastaría el enfriamiento de cada par. Se enciende recién cuando
la APK nueva esté publicada. Si el uso real muestra ruido, la central lo apaga sin desplegar.

**Decisión de César (24-nov, vía dev-b4), aviso informativo.** Los pánicos de patrulla y las `emergencia_ciudadana` no
se pueden **tomar** desde el aviso, porque esos los despacha la central. Aun así, una patrulla que está cerca tiene que
enterarse.

- Para esos tipos se emite el mismo evento `incidente.cercano` con `modo: 'informativo'`. Los demás tipos llevan
  `modo: 'tomable'`.
- En la app se muestra como «Emergencia a {N} m. La central despacha.», sin botón «Tomarlo». Solo tiene «Entendido».
  «Entendido» usa el endpoint `dejar-pasar`.
- Se aplica la misma regla de privacidad. El enfriamiento, la frescura, la velocidad y la regla de un móvil ocupado son
  los mismos.
- No se avisa al turno que pidió ese mismo pánico (`turno_origen_id`).
- La central ve en la sala qué patrullas lo recibieron. Por cada aviso informativo se emite por `central` el evento
  `IncidenteCercanoInformado` (`broadcastAs('incidente.cercano_informado')`), con el payload
  `{incidente_id, folio, turno_id, patrulla, distancia_m}`. La sala lo muestra en el incidente como «Avisadas por
  cercanía: {patrulla} ({N} m), …».
- Intentar tomar un aviso informativo responde 422 con `motivo: 'solo_informativo'`.
- La lista es configurable.
- Un aviso informativo no compite con uno tomable: cada uno ocupa su propio lugar. A lo más se muestra uno vigente de
  cada modo por móvil, y entre los informativos gana el de mayor prioridad y después el más cercano.

### 5.3 Detección (servidor)

1. **Gancho de la ingesta.** En `Vehiculo::registrarRastro()`, junto a la difusión, cuando la posición en vivo avanzó:
   - si el interruptor está encendido y `Cache::add("proximidad:revisar:{vehiculo}", 1, antirrebote_s)` gana, se hace
     `RevisarProximidad::dispatch($vehiculoId)->afterCommit()` en una **cola propia, `proximidad`**;
   - **Decisión mía:** esa cola lleva su propio supervisor en `config/horizon.php`, con 1 proceso, `tries` 1 y
     `timeout` 30. La cola `posiciones` tiene un solo proceso y ya lleva la difusión al mapa; si la compartiera, el mapa
     de la sala se atrasaría con 100 o más vehículos;
   - la llamada va envuelta para que un fallo nunca rompa el rastro, igual que `AvisoEnVivo::intentar`.

   Es una línea de enganche. dev-26 está tocando esa zona para fusionar los teléfonos: hay que coordinar el hunk, y la
   regla es engancharse donde se decide que **avanza la posición del vehículo**.
2. **Job `RevisarProximidad`** (`ShouldQueue`). Revisa primero el turno; si no cumple todo, sale sin avisar:
   - Lee la posición en vivo del vehículo y su turno vigente. El turno debe:
     - estar abierto;
     - estar `Disponible`;
     - no atender ningún incidente (`! atiendeUnIncidente()`);
     - ser despachable (`Turno::despachables()`, que excluye `DEMO-CARGA-*`);
     - pasar `ReglaDelPanico::soloOfrecibles`;
     - tener el vehículo activo y la dotación válida (los mismos criterios que `OpcionesDeDespacho::turnosDisponibles()`).
   - **Frescura:** si la posición en vivo (`ultima_*`) es más vieja que `frescura_s`, sale sin avisar.
   - **Velocidad:** se calcula entre **avances de la posición en vivo del vehículo**, que ya está fusionada, y no entre
     filas de `posiciones_vehiculo`. Si dos teléfonos van en el mismo auto, dos filas seguidas pueden venir de teléfonos
     distintos: 20 m de diferencia en 1 s parecerían 72 km/h.
     - El job guarda en caché la posición en vivo anterior del vehículo (`proximidad:previa:{vehiculo}` = lat, lng y la
       marca de tiempo de esa posición, con TTL de 300 s) y calcula distancia / Δt contra la actual.
     - Si Δt es mayor que 0 y menor o igual a 120 s, y la velocidad supera `velocidad_maxima_kmh`, sale sin avisar.
     - Si Δt no sirve (un solo punto o un hueco de más de 120 s), no hay información de velocidad y **sí avisa**.
       **Decisión mía:** más vale un aviso de más a quien está detenido que perder uno.
   - **Candidatos, en una sola consulta:**
     - Incidentes en `Pendiente`, con `turno_id` nulo, sin borrar, con latitud y longitud no nulas.
     - Los de `tipos_solo_informativos` entran igual, pero marcados como `informativo` (§5.2), y se excluye el pánico pedido por el propio turno (`turno_origen_id`).
     - Con prioridad mayor o igual a `prioridad_minima`.
     - Que no estén en la cola reservada para **otro** turno.
     - Dentro de una caja delimitadora: `whereBetween latitud` y `whereBetween longitud`, con el radio convertido a
       grados (Δlat = r/111 320 y Δlng = r/(111 320·cos lat)), para que la consulta use el índice `[latitud, longitud]`.
     - Con `with('tipo')`, limitado a 50.
   - **Filtro fino en PHP:** `Geo::distanciaEnMetros` y quedarse con los que están a ≤ `radio_m`.
   - **Enfriamiento:** se descartan los pares con un aviso en los últimos `enfriamiento_s`, o en los últimos
     `enfriamiento_dejado_pasar_s` si fue `dejado_pasar`. Se revisa con una sola consulta a `avisos_de_proximidad` por
     `turno_id` e `incidente_id IN (...)`.
   - **Prioridades:** de los que quedan se elige **uno**, el de mayor prioridad y, a igual prioridad, el más cercano.
     - Si el móvil ya tiene un aviso vigente sin resolver, solo se le avisa de otro si es de prioridad estrictamente
       mayor; el anterior pasa a `retirado`.
     - **Decisión mía:** un solo aviso en pantalla a la vez, para no saturar.
   - **AlcanceDeIncidentes:** el job no tiene usuario autenticado y un turno tiene varios ocupantes. **Decisión mía:** si
     **algún** ocupante cumple `AlcanceDeIncidentes::soloEmergencias()`, los candidatos se restringen como lo haría
     `aplicar()` (solo el grupo `Emergencias`), porque todos los ocupantes ven el aviso. Hoy ningún patrullero cae en esa
     regla, así que en la práctica no filtra.
   - **Registro:**
     - crear la fila `avisado`;
     - `activity('despacho')->performedOn($incidente)->causedBy(null)->withProperties(['turno_id', 'distancia_m'])->log('proximidad_avisado')`;
     - `AvisoEnVivo::intentar(fn () => IncidenteCercano::dispatch(...))`.
3. **Evento `IncidenteCercano`.**
   - Es `ShouldBroadcastNow`, `ShouldDispatchAfterCommit` y `ShouldRescue`, igual que `IncidenteAsignado`. Va por el
     canal privado `turno.{id}`, con `broadcastAs('incidente.cercano')`.
   - **No hereda de `AvisoDeTerreno`.** Ese contrato prohíbe las coordenadas (`AvisoDeTerreno.php:14-17`), y este evento
     las lleva porque César permitió la ubicación. La excepción se documenta en el docblock del evento, con la decisión y
     la fecha. El formato de los campos comunes es el mismo.
   - Payload:
     `{tipo: 'incidente.cercano', id: <incidente_id>, aviso_id, version: 1, emitido_en, tipo_incidente: <nombre>, prioridad, distancia_m, latitud, longitud, vence_en}`.
   - **Sin** folio, dirección, descripción, persona, reportante ni datos de contacto.
   - La ubicación del incidente sí va, porque César la permitió: sirve para orientarse.
4. **Retiro.**
   - Cuando un incidente deja `Pendiente`, sea por asignación, cancelación o borrado, sus avisos `avisado` pasan a
     `retirado`. El borrado (`SoftDeletes`, desde la acción del panel) no pasa por el Despachador, así que también se
     engancha en el evento `deleted` del modelo `Incidente`. Al retirarse, a cada turno avisado se le emite `IncidenteCercanoRetirado` por `turno.{id}`, con
     `broadcastAs('incidente.cercano.retirado')` y payload `{tipo, id, aviso_id, version: 1, emitido_en, motivo: 'tomado'|'cancelado'}`.
   - El gancho va en `Despachador::transicionar()`, donde ya se llama a `ColaDeDespacho::sacarAlDejarDePendiente`,
     siguiendo el mismo patrón después del commit.
   - El turno que tomó el incidente no recibe ese retiro.
   - Los avisos vencidos (`vigencia_s`) los retira la app sola con `vence_en`. Para la base no hace falta un job, porque
     la validación de la toma ya mira `avisado_en`.

### 5.4 Tomar y seguir (API)

Rutas nuevas en el grupo de acciones de terreno, con la misma pila de middleware, `throttle:terreno-acciones` y
`AccionIdempotente`:

- **`POST /api/patrullero/avisos-de-proximidad/{aviso}/tomar`**
  1. El aviso tiene que ser del turno del token (`turno_del_patrullero`). Si no lo es, 404, sin revelar si el aviso
     existe.
  2. El interruptor tiene que estar encendido y el aviso en estado `avisado`, con `avisado_en` dentro de `vigencia_s`.
     Si no, 409 con `motivo: 'aviso_vencido'`.
  3. Se llama a `Despachador::asignar($incidente, $turno, $patrullero)`. Su transacción ya bloquea el turno y el
     incidente (`lockForUpdate`) y aplica todas sus validaciones.
     - **Decisión mía:** en la misma transacción se marca además `Aceptado`, usando el mismo camino de transición del
       Despachador que usa `aceptar`. La patrulla ya dijo que sí, y pedirle un segundo toque sería ruido.
     - Si el builder encuentra que eso viola una regla del Despachador (por ejemplo, que la sala espere ver el estado
       Asignado), se queda en Asignado y la app muestra la tarjeta normal con su botón «Aceptar».
  4. **Concurrencia:** que el Despachador lance `TransicionInvalida` no basta para saber que otra patrulla lo tomó. La
     misma excepción sale cuando el turno no está disponible (`Despachador.php:179`) y por la regla del pánico
     (`ReglaDelPanico.php:53-55`).
     - Por eso, ante `TransicionInvalida` o `TurnoInvalido`, se relee el incidente.
     - Si ya no está `Pendiente` o ya tiene `turno_id`, se responde 409 con
       `{message: 'Ya lo tomó otra patrulla.', motivo: 'ya_tomado'}` y el aviso pasa a `retirado`.
     - En cualquier otro caso, 422 con el mensaje de la excepción.
  5. Si sale bien:
     - el aviso pasa a `tomado`;
     - se registra `activity('despacho')->performedOn($incidente)->causedBy($patrullero)->withProperties(['turno_id','distancia_m'])->log('proximidad_tomado')`;
     - el retiro de los demás avisos sale por §5.3.4;
     - se emite el evento a la sala, `IncidenteTomadoPorProximidad`, por el canal `central` con
       `broadcastAs('incidente.tomado_proximidad')` y payload `{incidente_id, folio, turno_id, patrulla, distancia_m}`.
       `central` ya recibe `IncidenteAsignado`, con el mismo nivel de datos.
     - La respuesta es `{incidente: incidenteComoArray(...)}`, el mismo formato que `aceptar`. Recién ahí la patrulla
       recibe los datos completos, PII incluida, porque ya es la titular.
- **`POST /api/patrullero/avisos-de-proximidad/{aviso}/dejar-pasar`**
  - Tiene la misma validación de pertenencia que la toma.
  - Es idempotente: si el aviso ya estaba resuelto, responde 200 sin hacer nada.
  - El aviso pasa a `dejado_pasar` y se registra `activity('despacho')...->log('proximidad_dejado_pasar')`.

**La sala.** El evento `incidente.tomado_proximidad` muestra en la sala un aviso visible del tipo «Móvil {patrulla} tomó
el #{folio} por proximidad». Lleva enlace al incidente, donde ya están las acciones de reasignar y anular que hoy usa la
sala. El componente de la sala que escucha `central` lo elige el builder; no se tocan los marcadores ni
`useSalaEnVivo.ts` (eso es de dev-26). Si el único punto de escucha es `useSalaEnVivo.ts`, se agrega un manejador
aparte en un archivo nuevo y se coordina con dev-26.

### 5.5 App de terreno (APK)

- **Módulo nuevo** `resources/app-terreno/aviso-proximidad.ts`. Lleva el estado del aviso vigente, la expiración con
  `vence_en` y las acciones `tomar` y `seguir`. Se apoya en el store de `turno.ts` (`escribir`, `cargarTurno`,
  `vibrar`) por medio de un enganche mínimo.
- **`api.js`:** se agregan al final solo `tomarAvisoDeProximidad(avisoId)` y `dejarPasarAvisoDeProximidad(avisoId)`,
  sobre `pedir()`. dev-23 toca otros hunks de `api.js` y `turno.ts` (odómetro): hay que coordinar las líneas.
- **`tiempo-real.js`:** en `escucharTurno` (`:249-261`) se agregan `.listen('.incidente.cercano', ...)` y
  `.listen('.incidente.cercano.retirado', ...)`, con el mismo estilo que los existentes. No se abre otro canal.
- **UI:** componente `ui/AvisoDeProximidad.tsx`, montado en la zona de avisos de la central (`ui/Terreno.tsx:161-195`).
  - Texto: «{Tipo} · prioridad {alta|media|baja} · a {N} m». La prioridad va en texto, no solo con color, usando
    `InsigniaDePrioridad`.
  - Botones «Tomarlo» y «Seguir», con área táctil de 44×44 o más.
  - Región `role="alert"`. El foco no se roba: el aviso aparece sin mover el foco de la persona.
  - Vibra con `vibrarAviso()`. Si la app está en segundo plano, se programa **una** notificación local (no tres) y se
    cancela al resolverse.
  - Sin cierre por tiempo mientras siga vigente: se quita al vencer `vence_en`, con un texto «El aviso venció».
- **Qué hace cada resultado:**
  - **«Tomarlo» bien:** quita el aviso, hace `cargarTurno()` y se ve la tarjeta normal `IncidenteAsignado`.
  - **409 `ya_tomado`:** el aviso se reemplaza por «Ya lo tomó otra patrulla.» con «Entendido».
  - **409 `aviso_vencido`:** «El aviso venció.»
  - **422:** el mensaje del servidor.
  - **Retiro en vivo:** quita el aviso. Si la persona estaba a punto de tocar el botón, el 409 cubre el resto.
- **Accesibilidad y redacción:** se aplican los tests de paleta, «sin color solo», sin voseo y sin guion que ya tiene la
  app. Modo claro y oscuro.

## 6. Privacidad (Ley 21.719)

- **Minimización:**
  - Mientras no se toma, el aviso y su evento llevan solo tipo, prioridad, distancia, la ubicación del incidente y los ids.
  - No llevan la dirección textual, aunque es «ubicación»: puede ser el domicilio del denunciante y las coordenadas ya
    bastan para orientarse.
  - Tampoco llevan descripción, folio ni datos del reportante.
- **Base de licitud:** la misma del despacho, la función pública de seguridad municipal. Los datos completos llegan
  recién cuando la patrulla es la titular, por el `incidenteComoArray` que ya existe.
- **Trazabilidad:** `activity_log` (`proximidad_avisado`, `proximidad_tomado`, `proximidad_dejado_pasar`) y la tabla
  `avisos_de_proximidad`. Ninguna guarda la posición del móvil; esa ya vive en `posiciones_vehiculo`.
- **Test explícito:** el payload de `IncidenteCercano` no contiene ninguna clave de PII. Se arma una lista negra y además
  se compara con el valor exacto de la dirección y del nombre del reportante de la factory.

## 7. Seguridad

- **IDOR:** se toma un **aviso**, no un incidente. El aviso tiene que pertenecer al turno del token y estar vigente.
  Si no pertenece, se responde 404.
- **Autorización:** `SoloPatrulleroConTurno` y la habilidad `terreno`. El Despachador no revisa permisos, pero la
  pertenencia del aviso más sus validaciones de turno y dotación cubren a quien lo llama.
- **Abuso:** se aplican `throttle:terreno-acciones` y `AccionIdempotente`. El canal `turno.{id}` ya autoriza solo a los
  ocupantes.
- **Fallo del broadcaster:** todo pasa por `AvisoEnVivo::intentar`. Si Reverb cae, el rastro y la toma siguen funcionando.

## 8. Rendimiento

- La ingesta solo suma un `Cache::add` y un dispatch después del commit cuando la posición avanza.
- **Costo por job:** constante, sin N+1 y sin crecer con la cantidad de incidentes ni de vehículos.
  - Elegibilidad del turno: las consultas de los criterios que ya existen (`turnosDisponibles()`, `atiendeUnIncidente()`).
  - 1 consulta de candidatos con caja delimitadora y `with('tipo')`.
  - 1 consulta de enfriamiento.
  - La velocidad sale de la caché.
  - Solo escribe cuando avisa.
- **Test de carga en Pest:** 150 turnos libres y 500 pendientes repartidos en la comuna.
  - El número de consultas de un job es **el mismo** con 5 pendientes que con 500, y con 1 turno que con 150. Se mide con
    `DB::getQueryLog`.
  - Cuando el job no avisa, no pasa de **15 consultas**. El builder anota el número medido.
  - Las 150 revisiones terminan en menos de **N s** en CI. El builder fija N según una medición en el Xeon y lo anota.
- **Prueba de carga real:** dev-26 la corre en producción con #305 desplegado. Se repite con el interruptor encendido
  cuando esto esté desplegado.

## 9. Coordinación

- **dev-26:**
  - `Turno::despachables` llega con el #305; hay que esperarlo o hacer merge de `develop`.
  - dev-26 tiene en curso la fusión de teléfonos en la ingesta y en el mapa de la sala. Mi enganche va en el punto
    donde avanza la posición del vehículo. No se tocan `.vehiculo.posicion`, `useSalaEnVivo.ts` ni los marcadores.
- **dev-23:** tiene en curso el odómetro en `api.js` y `turno.ts`, en otros hunks. Se coordinan las líneas antes de
  construir.
- **dev-10:** escucha el canal `turno.{id}` en `tiempo-real.js`. Ahí se agrega el listener.

## 10. Tests de aceptación

**Servidor (Pest)**

1. Un móvil libre a 200 m de un pendiente sin asignar recibe `IncidenteCercano` y queda una fila `avisado`.
2. A 400 m no recibe aviso. Con `radio_m=500`, sí.
3. Si el mismo par se revisa dentro de `enfriamiento_s`, no se repite el aviso. Pasado el plazo, se repite. Después de
   «Seguir» hace falta `enfriamiento_dejado_pasar_s`.
4. Si dos avances de la posición en vivo dan más de 60 km/h, no avisa. Si no hay un avance previo en caché, avisa. Si
   la posición en vivo es más vieja que `frescura_s`, no avisa.
5. No avisa si el móvil:
   - está ocupado, con un incidente titular, un apoyo vivo o su propio pánico;
   - no está Disponible;
   - tiene el turno cerrado.
6. Los avisos de un pánico (`panico_patrulla`) y de una `emergencia_ciudadana` llegan con `modo: 'informativo'`. La
   central recibe `incidente.cercano_informado`. Intentar tomarlos da 422 con `solo_informativo`. El turno que pidió el
   pánico no recibe el aviso.
7. No avisa a un vehículo `DEMO-CARGA-*`.
8. No avisa de un incidente en la cola reservada para otro turno.
9. Con dos candidatos, avisa el de mayor prioridad. A igual prioridad, el más cercano.
10. El payload no lleva PII: ni dirección, ni descripción, ni folio, ni datos del reportante.
11. Tomar funciona: el incidente queda asignado al turno (y Aceptado, si se mantiene esa decisión), el aviso pasa a
    `tomado`, la sala recibe `incidente.tomado_proximidad`, los demás avisos pasan a `retirado` y sus turnos reciben
    `incidente.cercano.retirado`. Se registra `proximidad_tomado`.
12. **Dos tomas simultáneas** del mismo incidente desde dos turnos (patrón de `DespachoConcurrenteTest`): exactamente una
    da 200 y la otra 409 con `ya_tomado`. El incidente queda con un solo `turno_id`.
13. Tomar el aviso de otro turno da 404. Tomar un aviso vencido da 409 con `aviso_vencido`.
14. Seguir marca `dejado_pasar` y registra `proximidad_dejado_pasar`. Repetirlo es idempotente.
15. Con el interruptor apagado, que es el valor por defecto, no se despacha el job y tomar da 409.
16. Borrar un incidente pendiente retira sus avisos y avisa a los turnos.
17. Un rechazo del Despachador que no es «ya tomado», como la regla del pánico, da 422 y no 409.
18. Si el broadcaster cae, el rastro y la toma siguen funcionando (`AvisoEnVivoConBroadcasterCaidoTest`).
19. El test de carga de §8, con su tope de consultas.

**App (Vitest y Playwright)**

20. Vitest: `incidente.cercano` muestra el aviso con tipo, prioridad en texto y distancia. `incidente.cercano.retirado`
    lo quita, y `vence_en` también.
21. Vitest: «Tomarlo» llama a `tomarAvisoDeProximidad` y después a `cargarTurno`. Un 409 `ya_tomado` muestra «Ya lo tomó
    otra patrulla.». «Seguir» llama a `dejarPasarAvisoDeProximidad` y quita el aviso.
22. Playwright bundle: un spec `terreno-aviso-proximidad.spec.ts`, agregado en `playwright.bundle.config.ts` y excluido
    en `playwright.config.ts`. Recorre el aviso, tomar, el 409 y seguir.
    - Se toman capturas a 390 px en claro y oscuro con `CAPTURAS_TERRENO`, y también con teclado completo.

**Verificación:** PHPStan nivel 8, Pest, `tsc --noEmit`, `npm run test:js`, el spec bundle, `red-team-fuzzer .` y
`universal-pattern-detector --with-semgrep .`.

## 11. Lo que queda al builder

- Los nombres exactos de las clases de soporte (por ejemplo, `DetectorDeProximidad` entre el job y las consultas).
- Dónde se monta exactamente el aviso en la sala.
- El valor N del test de carga.
- La forma exacta del enganche en `registrarRastro()`, siempre que respete §5.3.1.
- La redacción final de los textos, en español neutro, sin voseo, sin guiones largos y sin jerga.
