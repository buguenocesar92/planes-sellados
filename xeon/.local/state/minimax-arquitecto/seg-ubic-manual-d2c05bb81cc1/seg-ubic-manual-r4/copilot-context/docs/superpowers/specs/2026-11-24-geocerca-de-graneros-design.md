# Geocerca de Graneros en la app de terreno

- **Fecha:** 2026-11-24.
- **Decisión:** César eligió la opción A, con el agregado sobre la entrada a la zona. Llegó a través de la sesión
  coordinadora dev-b4.
- **Repo:** `muni-graneros/seguridad-graneros`.
- **Rama:** `feature/claude-geocerca-terreno-20261124`.
- **Base de diseño:** `origin/develop` en `ef1f1e7f`. Todos los archivo:línea de este documento se refieren a ese commit.
- **Orden:** se construye **después** del aviso por proximidad (`feature/claude-aviso-proximidad-20261124`), sobre esa
  rama o sobre `develop` una vez que entre, porque esta feature apaga ese aviso fuera de la zona. Trae además
  `Turno::despachables()` del #305.
- **Plan:** `.superpowers/minimax/geocerca/plan.md`.

## 1. El problema y por qué

La app de terreno funciona igual dentro o fuera de Graneros. Eso trae tres problemas:

- un patrullero puede iniciar sesión desde cualquier parte;
- una patrulla que sale de la comuna, sea para un traslado, cargar combustible o un error, sigue recibiendo despachos y
  gasta batería como si estuviera patrullando;
- la central no sabe con certeza quién está en la zona, y por lo tanto quién está realmente disponible.

César quiere tres cosas:

- que la sesión se inicie solo en la comuna;
- que fuera de ella la app siga viva, pero en modo reducido;
- que la central vea al tiro quién entra, quién sale y desde cuándo.

**Éxito:**

- nadie inicia sesión fuera de Graneros más el margen;
- un móvil fuera no recibe sugerencias de despacho ni avisos de cercanía, ahorra batería y lo ve la sala;
- al volver, todo se reactiva solo;
- el pánico funciona siempre, desde cualquier lugar.

**Anti-objetivos:**

- cortar la sesión a quien sale;
- bloquear o perder un pánico;
- que el estado oscile en el borde y llene la sala de avisos;
- decidir con un GPS impreciso;
- que la simulación (`DEMO-CARGA-*`) dispare alertas.

## 2. Cómo funciona hoy

- **`LimiteComunal`** (`app/Support/Territorio/LimiteComunal.php`):
  - lee el polígono OSM `resources/geo/graneros-limite.json`, de 1.173 vértices;
  - expone solo `contiene()`, sin distancia al borde ni margen;
  - la caja `config('despacho.bbox')` (`config/despacho.php:505-510`) mide unos 28×28 km e incluye Rancagua, Codegua y
    Mostazal.
- **Cruce del límite** (`Vehiculo::avisarSiCruzoElLimiteComunal()`, `Vehiculo.php:545-591`):
  - compara la posición anterior con la nueva y emite `vehiculo.cruce_limite` `{codigo, sentido}`;
  - **no tiene histéresis ni estado guardado**: la sala lo muestra como un aviso efímero de 20 s
    (`avisosDeTerritorio.ts:27-28`).
- **Login de terreno** (`TokenTerrenoController.php:68-83`):
  - recibe `email`, `password`, `dispositivo`, `instalacion` y `modelo`, **sin coordenadas**;
  - el corte por versión de la app se hace con `CapacidadDeLaApp` y 426.
- **La APK no abre turnos.** Los abre la central desde el panel (`CreateTurno.php:68`, `routes/api.php:282`). La puerta
  de entrada que controla la APK es el login.
- **Rastro y pánico:**
  - se validan contra la caja de la comuna (`PatrulleroController.php:873-893`);
  - fuera de ella, `/ubicacion` responde 422 y el punto se pierde, `/lote` lo cuenta como rechazado, y `/panico`
    responde 422;
  - ante ese 422, la app reintenta el pánico **sin ubicación** (`turno.ts:5045-5055`).
- **Precisión del GPS:** ninguna capa la envía (`tipos.ts:428-438`, `terreno-nativo.js:409-430`,
  `PuntoDeRastro.java:23-26`).
- **Frecuencia del rastro:**
  - nativo, `ReglasDeCaptura` 1 s / 25 m; web, `distanceFilter` 25;
  - el latido es global (`despacho.rastro_latido_s`);
  - la respuesta del rastro ya trae `reporta` y la app lo respeta: esa es la palanca que existe para controlarla desde
    el servidor.
- **Aviso diferido al supervisor:** patrón `AvisarPatrullaDetenida` (comando cada 5 minutos con
  `ConstanciaDeAviso::avisarUnaVez`) más una notificación `['database', 'broadcast']`.
- **Barreras de despacho:**
  - `Despachador::exigirQuePuedaRecibir()` (`:920-936`);
  - `OpcionesDeDespacho::turnosDisponibles()` (`:168`);
  - `ColaDeDespacho::despacharSiguiente()` (`:314`);
  - `Turno::despachables()` (#305).

## 3. Objetivos y no objetivos

**Objetivos:**

- geocerca en el login, validada en el servidor;
- estado de zona por turno, guardado y con histéresis;
- modo reducido fuera de la zona;
- entrada y salida visibles en la sala, con la hora de ingreso;
- aviso al supervisor;
- pánico siempre, marcado si viene de fuera.

**No objetivos:**

- bloquear al patrullero que ya inició sesión;
- geocercas por sector dentro de la comuna;
- coordinar automáticamente con el 133: solo se marca y se muestra la ubicación exacta para que la central coordine;
- tocar el mapa de la sala más allá del estado del móvil (los marcadores e iconos son de dev-26);
- validar la apertura del turno en el panel: la central no está donde está el patrullero.

## 4. Enfoques considerados

1. **Estado de zona calculado en cada lectura** (como hoy el cruce: anterior contra nuevo).
   - A favor: no lleva columnas nuevas.
   - En contra: sin histéresis el estado oscila; sin estado guardado no hay hora de ingreso, no se puede filtrar
     despachables en SQL y el supervisor no sabe desde cuándo está fuera. **Se descarta.**
2. **Máquina de estados por turno, guardada, con histéresis por distancia y precisión, actualizada en la ingesta.**
   **(Elegido.)**
   - Columnas en `turnos`.
   - El costo por punto es una comparación contra un polígono simplificado y, solo cerca del borde, un cálculo de
     distancia.
   - Los despachables filtran por columna, la sala la lee y el supervisor la consulta.
3. **Geocerca del lado del teléfono** (la app decide si está dentro).
   - A favor: cero costo en el servidor.
   - En contra: no se puede confiar en el cliente, porque César pidió validarlo en el servidor, y duplica la lógica.
     **Se descarta** como fuente de verdad. La app solo muestra lo que dice el servidor.

## 5. Diseño

### 5.1 Zona y distancia

Servicio nuevo **`ZonaDeOperacion`** (`app/Support/Territorio/`), sobre `LimiteComunal`:

- `distanciaFirmadaM(lat, lng): float`: negativa dentro del polígono y positiva fuera. Es la distancia mínima a los
  tramos del anillo, con una proyección equirectangular local, suficiente a escala comunal.
  - Para no recorrer los 1.173 vértices en cada punto, antes se descarta con una caja ampliada en `margen + histéresis`.
  - Lejos del borde no se calcula la distancia exacta.
- Si el GeoJSON no carga, cae a la caja `config('despacho.bbox')` como polígono rectangular. Así lo pidió César.

En `config/despacho.php`, clave nueva `geocerca`:

| Clave | Por defecto | Para qué |
|---|---|---|
| `margen_m` | 2000 | La zona es la comuna más este margen |
| `histeresis_m` | 150 | Banda alrededor del borde de la zona donde se conserva el estado |
| `precision_maxima_m` | 100 | Con una precisión peor que esto no se decide |
| `lecturas_para_salir` | 2 | Lecturas fuera consecutivas que confirman la salida |
| `rastro_reducido_s` | 240 | Intervalo del rastro fuera de la zona (dentro del rango de 3 a 5 minutos) |
| `aviso_supervisor_min` | 15 | Minutos fuera antes de avisar al supervisor |
| `caja_rastro` | lat −35.10 a −33.30, lng −72.10 a −69.90 | Caja regional del rastro y del pánico: solo descarta un GPS que delira |

Interruptor Pennant **`geocerca-de-terreno`**, administrable. **Decisión mía:** nace **apagado**, por la misma razón que
el aviso por proximidad. Las APK anteriores no mandan coordenadas en el login, así que encenderlo antes de publicar la
APK nueva dejaría a todos sin poder entrar. Se enciende cuando la APK nueva esté instalada en la flota.

### 5.2 Login dentro de la zona

- `TokenTerrenoController` acepta `latitud`, `longitud` y `precision_m`, que son opcionales en la validación. Con el
  interruptor encendido:
  - **sin coordenadas:** 422 con `{message: 'Activa la ubicación para iniciar sesión.', codigo_de_error: 'sin_ubicacion'}`;
  - **APK sin la capacidad nueva:** 426, vía `CapacidadDeLaApp` (`geocerca`), para que se actualice;
  - **`precision_m` mayor que `precision_maxima_m`:** 422 con `codigo_de_error: 'ubicacion_imprecisa'` y el mensaje
    «No pudimos confirmar tu ubicación. Espera unos segundos con buena señal de GPS.»;
  - **distancia firmada mayor que `margen_m`:** 422 con `codigo_de_error: 'fuera_de_comuna'` y el mensaje «Solo puedes
    iniciar turno dentro de Graneros.»;
  - en el login **no hay histéresis**: el límite es el margen exacto.
- Se valida solo en el primer paso, antes del segundo factor. El token queda emitido igual que hoy.
- Queda registrado `activity('terreno')->log('login_fuera_de_comuna')` con el usuario y la distancia, **sin las
  coordenadas**.
- dev-23 está tocando el login con passkeys (`apk-huella`): hay que coordinar el bloque.
- El ingreso con huella (`HuellaIngresoController`) pasa por la misma revisión: 426 de `huella_con_geocerca` (APK 1.3.10)
  sin `acepta_geocerca`, `sin_ubicacion` antes de consumir el reto, y `fuera_de_comuna` sólo tras una firma válida, con
  `login_fuera_de_comuna` (`distancia_m`, `metodo` `huella`).

### 5.3 Estado de zona del turno (máquina con histéresis)

Migración aditiva en `turnos`:

| Columna | Tipo | Para qué |
|---|---|---|
| `zona_estado` | string nullable (enum `EstadoDeZona`: `en_zona`, `fuera`) | `null` = sin determinar |
| `zona_desde` | timestamp nullable | Desde cuándo está en ese estado |
| `ingreso_zona_en` | timestamp nullable | Última hora de ingreso, para la ficha |
| `lecturas_fuera` | tinyint unsigned, 0 por defecto | Contador de lecturas fuera para confirmar la salida |

Se actualiza en la ingesta, en el mismo punto donde avanza la posición en vivo del vehículo (`Vehiculo.php:496-527`). El
lugar es el mismo que el del cruce actual, al que reemplaza, y usa la posición ya fusionada (coordinar el bloque con
dev-26). Con d = distancia firmada y M = `margen_m`, H = `histeresis_m`:

- si la precisión supera `precision_maxima_m`, no cambia nada;
- un punto **sin** precisión (APK vieja) sí decide. **Decisión mía:** no dejar ciega la geocerca mientras convive la
  flota vieja;
- **entrar:** si el estado es `fuera` o `null` y d ≤ M − H, pasa a `en_zona`:
  - `zona_desde` e `ingreso_zona_en` toman la marca de tiempo del punto y `lecturas_fuera` vuelve a 0;
  - `null` → `en_zona` es el primer punto del turno: también cuenta como ingreso.
- **salir:** si el estado es `en_zona` y d > M + H, se suma una lectura fuera. Al llegar a `lecturas_para_salir`, pasa
  a `fuera`, con `zona_desde`;
  - si el primer punto del turno ya está fuera, el turno parte en `fuera` de inmediato.
- **en la banda** (M − H < d ≤ M + H) se conserva el estado y `lecturas_fuera` vuelve a 0;
- un punto atrasado (`CRUCE_EN_VIVO_HASTA_S`) actualiza el estado pero no difunde.

**Eventos:**

- se reemplaza `PatrullaCruzoLimiteComunal` por **`PatrullaCambioDeZona`**, por los canales `central` y `central.muro`;
- conserva `broadcastAs('vehiculo.cruce_limite')` para que el front viejo siga funcionando, y suma campos;
- payload: `{codigo, sentido: 'salio'|'volvio', turno_id, zona_estado, desde}`, sin coordenadas;
- bitácora: `activity('territorio')->log('cruce_limite_comunal')`, con las mismas propiedades que hoy más `turno_id`;
- se emite solo cuando cambia el estado, no en cada punto;
- un móvil de simulación (`esDeSimulacion()`) actualiza su estado, pero no difunde ni registra.

### 5.4 Efectos de estar fuera

- **Despachables:**
  - `Turno::scopeDespachables()` excluye además los turnos con `zona_estado = 'fuera'`. `null` sigue siendo
    despachable;
  - así lo dejan de ver, sin cambiar a nadie más, `OpcionesDeDespacho` (sugerencias y selector), `ColaDeDespacho` y el
    aviso por proximidad.
  - **Decisión mía:** hay que coordinar con dev-26, que es dueño del scope. Si no conviene tocarlo, se agrega un scope
    hermano `enZonaOSinDeterminar()` y se aplica en esos tres lugares.
- **«Salvo que la central lo fuerce»:**
  - `Despachador::asignar(..., bool $forzarFueraDeZona = false)`, y `exigirQuePuedaRecibir()` lanza
    `TurnoInvalido::fueraDeComuna` si el turno está `fuera` y no se forzó;
  - la sala muestra los móviles fuera en un grupo aparte, «Fuera de comuna», con la acción «Asignar igual», que pide
    confirmación;
  - forzar queda en `activity('despacho')->log('asignacion_forzada_fuera_de_comuna')`.
- **Toma de incidentes:**
  - el aviso por proximidad no se emite, porque el turno no es despachable;
  - el endpoint `tomar` de esa feature responde 422 con `motivo: 'fuera_de_comuna'`;
  - `aceptar`, `en-sitio` y `resolver` de un incidente **ya asignado** siguen funcionando: no se le quita a nadie un
    caso en curso.
- **Rastro reducido:**
  - la respuesta de `/ubicacion` y `/ubicacion/lote`, y `turnoComoArray` (`GET /turno`), agregan
    `rastro: {modo: 'normal'|'reducido', intervalo_s}`;
  - la app, tanto en web como en Android nativo, respeta `reducido`: un punto cada `intervalo_s`, sin filtro por
    distancia, y vuelve a lo normal sola cuando el servidor dice `normal`;
  - en Android se aplica cambiando la `clave` de la sesión nativa (`terreno-nativo.js:263`), que reinicia la captura con
    el intervalo nuevo (`ReglasDeCaptura` y `ServicioDeRastro` reciben el intervalo);
  - el servidor no descarta puntos: la reducción es en el teléfono, que es donde se ahorra batería.
- **Sala:**
  - `PatrullaDeSalaData` suma `zona_estado` y `zona_desde`;
  - el móvil muestra «En zona · disponible» (en zona y Disponible), «En zona» (en zona y ocupado) o
    «Fuera de comuna · desde HH:MM», siempre en texto y no solo con color;
  - el aviso efímero actual sigue apareciendo en cada cambio;
  - en la ficha del turno (panel Filament) se muestra la hora de ingreso a la zona (`ingreso_zona_en`) y el estado.
  - El chip va en el componente de la tarjeta de patrulla de la sala, no en `useSalaEnVivo.ts`. Ahí solo se agrega el
    manejo de los campos nuevos del evento, en un bloque coordinado con dev-26.
- **Supervisor:**
  - comando programado `avisos:fuera-de-comuna`, cada 5 minutos, con el mismo patrón que `AvisarPatrullaDetenida`;
  - avisa con `ConstanciaDeAviso::avisarUnaVez` por episodio (`turno_id` + `zona_desde`) a los usuarios con rol
    supervisor o administrador, cuando un turno abierto lleva más de `aviso_supervisor_min` en `fuera`;
  - la notificación es `AvisoDePatrullaFueraDeComuna` (`['database', 'broadcast']`), con payload
    `{vehiculo_id, codigo, turno_id, minutos, episodio}`, sin coordenadas;
  - excluye la simulación;
  - la sala la muestra con `alRecibirNotificacion`.
- **App:** con `zona_estado = fuera`, un banner fijo dice «Estás fuera de Graneros. Tu ubicación se envía cada 4 min y
  no recibes avisos de cercanía. El botón de pánico funciona igual.» Al volver, el banner desaparece.

### 5.5 Pánico siempre

- `/panico` deja de validar contra la caja de la comuna y valida contra `geocerca.caja_rastro`.
- Si el punto del pánico, o la última posición si no trae punto, cae fuera de la zona (d > M), el incidente se crea
  con la columna nueva `incidentes.fuera_de_comuna = true` y la ubicación exacta.
  - La sala muestra la insignia «Fuera de comuna» y las coordenadas con un enlace al mapa, para coordinar con el 133 o
    con la comuna vecina.
  - La descripción automática suma «(fuera de comuna)».
- El pánico **nunca** se rechaza por la zona. La precisión mala tampoco lo bloquea; se muestra la precisión si llega.
- La app deja de caer al reintento sin ubicación por 422 de caja. El reintento se mantiene como red de seguridad.

### 5.6 Rastro fuera de la caja comunal

- `/ubicacion` y `/lote` validan contra `geocerca.caja_rastro` en vez de la caja de la comuna. Así el móvil fuera sigue
  apareciendo, a baja frecuencia, en vez de congelarse y dar «sin señal».
- Cambian los tests `ApiPatrulleroTest.php:163` y `:301`: Arica sigue rechazada, porque está fuera de la caja regional.
- Los puntos aceptan `precision_m` (opcional, de 0 a 5000). Se guarda en `posiciones_vehiculo.precision_m`, columna
  aditiva nullable, para auditar las decisiones de zona.

## 6. Privacidad y seguridad

- La zona y la distancia se calculan en el servidor. El cliente solo informa su posición, que ya se recibe hoy.
- Ninguna bitácora, aviso o notificación nueva guarda coordenadas del patrullero, salvo el pánico, que ya las guardaba y
  las necesita.
- La posición en el login se usa solo para decidir y no se guarda; solo se registra la distancia cuando se rechaza.
  Minimización, Ley 21.719.
- Forzar una asignación fuera de la zona requiere el permiso `DESPACHAR_INCIDENTE`, igual que asignar, y queda
  registrado.
- Un cliente que miente sobre su posición puede saltarse la geocerca del login. Es un límite conocido de toda geocerca
  basada en el GPS del teléfono. Lo mitigan:
  - el rastro, que la central ve;
  - el estado de zona, que se recalcula con cada punto.
  - No se promete más que eso.

## 7. Rendimiento

- El costo por punto es una comparación con una caja ampliada y, solo cerca del borde, la distancia a los tramos del
  anillo. Para que eso no sea lineal en los 1.173 vértices en cada punto, el builder:
  - precalcula en el singleton las cajas por tramo;
  - descarta los tramos cuya caja está a más de M + H del punto.
- El estado de zona se escribe en el mismo UPDATE que ya bloquea el vehículo y el turno, sin consultas extra cuando no
  hay cambio.
- Hay un test que mide la clasificación de 10.000 puntos aleatorios en la caja regional bajo un tope de tiempo que fija
  el builder en el Xeon.

## 8. Coordinación

- **dev-23:**
  - el login (`apk-huella`) es el bloque que comparte §5.2;
  - la reanudación de la APK (`apk-reanudacion`) toca `terreno-nativo.js` en el vaciado y en `intentar()`;
  - la frecuencia reducida va en `ReglasDeCaptura`, `ServicioDeRastro` y la clave de sesión: no choca, pero hay que
    pasarle los bloques.
- **dev-26:** el gancho de la ingesta está junto a su fusión de teléfonos, y también comparten `scopeDespachables` y
  `useSalaEnVivo.ts`.
- **Aviso por proximidad:** esta feature va encima de esa rama.

## 9. Tests de aceptación

**Servidor (Pest)**

1. **Login:** dentro de la comuna, OK; a 1.500 m fuera del límite (en el margen), OK; a 3 km, 422 `fuera_de_comuna`;
   sin coordenadas, 422 `sin_ubicacion`; con precisión de 300 m, 422 `ubicacion_imprecisa`; APK sin la capacidad, 426;
   con el interruptor apagado, todo como hoy.
2. **Histéresis:**
   - en zona, un punto en la banda no sale;
   - un punto a M + H + 50 suma una lectura fuera y el segundo consecutivo confirma la salida;
   - un punto en la banda entre los dos reinicia el contador;
   - volver a M − H − 50 entra, mientras que M − H + 50 no entra;
   - un punto con precisión de 300 m no cambia el estado;
   - un punto sin precisión sí decide.
3. **Salida en turno:** emite `vehiculo.cruce_limite` con `sentido: salio` y `zona_estado: fuera` una sola vez. La
   respuesta del rastro trae `rastro.modo = reducido` con `intervalo_s = 240`. `GET /turno` también lo trae.
4. **Entrada:** emite `sentido: volvio`, guarda `ingreso_zona_en`, el rastro vuelve a `normal` y el turno vuelve a ser
   despachable.
5. **Despachables:**
   - un turno `fuera` no sale en `Turno::despachables()`, en las opciones de despacho ni en la cola;
   - `asignar` sin forzar lanza `fueraDeComuna`; con forzar, asigna y deja registro;
   - `aceptar` de un incidente ya asignado funciona estando fuera.
6. **Supervisor:**
   - a los 16 minutos fuera, el comando notifica una vez a supervisores y administradores;
   - una segunda corrida no repite el aviso;
   - un nuevo episodio después de volver y salir sí vuelve a avisar;
   - la simulación no avisa;
   - el payload no lleva coordenadas.
7. **Pánico desde fuera:** desde Rancagua, que está fuera de la zona y dentro de la caja regional, responde 201. El
   incidente queda con `fuera_de_comuna = true`, la ubicación exacta y la descripción con «(fuera de comuna)». Desde
   fuera de la caja comunal pero dentro de la regional, también se acepta. Con el interruptor apagado, el pánico de
   fuera también se acepta.
8. **Rastro:** un punto fuera de la caja comunal y dentro de la regional se acepta; Arica sigue con 422; `precision_m`
   se guarda.
9. **Simulación:** un `DEMO-CARGA-*` que sale no difunde ni registra en la bitácora.
10. **La sala:** `PatrullaDeSalaData` lleva `zona_estado` y `zona_desde`.
11. **Rendimiento:** el tope de §7.

**App (Vitest y Playwright bundle)**

12. **Login:** manda `latitud`, `longitud` y `precision_m`, y muestra los mensajes de los tres 422.
13. **Rastro:** con `rastro.modo = reducido`, la capa web manda como mucho un punto por `intervalo_s`; la clave nativa
    cambia, y al volver `normal` se restablece.
14. **Banner:** el banner de fuera de zona aparece y desaparece, y el pánico sigue disponible.
15. **Sala** (Vitest del front de la consola): el chip «En zona · disponible» / «Fuera de comuna · desde HH:MM» y el
    grupo «Fuera de comuna» con «Asignar igual» y su confirmación.
16. **Playwright bundle:** login rechazado fuera de la zona, banner en modo reducido y pánico desde fuera. Capturas a
    390 px en claro y en oscuro.

**Verificación:**

- PHPStan nivel 8, Pest, `tsc --noEmit`, `npm run test:js` y el bundle;
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`;
- base de test propia, `sistema_test_geocerca`, sin commitear y borrada al terminar;
- sin tocar el CHANGELOG.

## 10. Lo que queda al builder

- el algoritmo exacto de la distancia al anillo y su índice por tramo;
- el componente exacto de la sala y de la ficha;
- los textos finales, en español neutro, sin voseo ni guiones largos;
- el tope del test de rendimiento.

## 11. Ajustes decididos el 24-nov por dev-b4 (coordinación de César)

1. **Versión:** la geocerca sale en la APK 1.3.10 o posterior. `CapacidadDeLaApp` usa 10310: la 1.3.9 trae la huella y no
   declara la geocerca.
2. **Destinatarios del aviso de 15 minutos fuera:** supervisor, administrador **y operador** de la central, como en el
   aviso de patrulla detenida.
3. **El login con mala precisión no se rechaza.** Si llega una precisión peor que `precision_maxima_m` (100 m):
   - se permite el ingreso y queda marcado «ubicación sin confirmar»;
   - la sala muestra ese estado en el móvil;
   - la geocerca se aplica apenas llegue una lectura precisa.
   El login se rechaza **solo** cuando una lectura precisa (≤ 100 m) cae claramente fuera de la comuna más el margen.
   Esto reemplaza el 422 `ubicacion_imprecisa` del §5.2. El estado de zona del turno arranca en `null` («sin
   confirmar»), y el primer punto preciso del rastro decide con las reglas del §5.3.
