# Modo demostración (guiones que se reproducen solos en la sala) — diseño

Fecha: 2026-09-30 · Rama: `feat/modo-demostracion` · Estado: MVP

## 1. El pedido

> «hay muchas funcionalidades que no sé si las recordaré cuando deba mostrar el sistema, así que me
> gustaría tener demorunners como ejemplos en tiempo real que vayan mostrando flujos en la pantalla
> de punta a punta, como en los videos pero en las aplicaciones reales, que ponga reproducir y se
> llenen los datos solos, sería como un botón de modo demostración». — César

Lo que se construye: un botón **«Modo demostración»** en la sala (`/consola/sala`) que ofrece
guiones; al elegir uno, el sistema ejecuta el flujo de punta a punta sobre la aplicación REAL, con
datos ficticios, pausado como un video y con un rótulo que explica cada paso
(«Paso 4/9 · La central despacha la patrulla más cercana»).

## 2. Decisiones (tomadas por defecto; revisables por César)

| # | Decisión | Por qué |
|---|---|---|
| D1 | Sólo en entornos `local`, `testing` y `demo`, **y** con el interruptor Pennant `modo-demostracion` encendido (nace **apagado**). Fuera de eso, las rutas responden **404** (no 403: no se anuncia que existe). | Los datos de demo llegan a la sala real y los listeners avisan a supervisores reales: nunca en producción. Doble llave: entorno (código) + interruptor (operación). |
| D2 | Sólo `administrador` y `supervisor` (por rol, `hasAnyRole`). Operador, jefatura y patrullero: 403. | Quien presenta el sistema; un operador en turno no debe poder llenar la sala de avisos ficticios. Permiso Shield propio queda fuera del MVP (§8). |
| D3 | Los datos llevan la marca de `demo:turno` (usuarios `demo+…@seguridad.test`, móviles `DEMO-N`, avisos `[DEMO] …` registrados por un usuario de demo) y se limpian con **el mismo código** que `demo:turno --limpiar`, extraído a `App\Support\Demo\DatosDeDemo`. | Un solo mecanismo de limpieza; `demo:turno --limpiar` borra también lo que dejó el modo demostración. |
| D4 | La app de terreno se simula **del lado servidor**: aceptar, llegar, cerrar y las posiciones las ejecuta el guion con los mismos servicios que usa la API (`Despachador`, `Vehiculo::registrarPosicion`). | No depender de un teléfono en la presentación. |
| D5 | Todo pasa por los servicios de dominio y `AvisoEnVivo` (ningún `dispatch()` a pelo), igual que `demo:turno`. | La sala, el mapa y el panel reciben los mismos eventos Reverb que en un turno real: la demo muestra el sistema, no una maqueta. |
| D6 | La patrulla maneja **por las calles**: la ruta sale de `OsrmRuta` (servicio `osrm` del stack), se decodifica la polilínea y se muestrea a ≤ 12 puntos. Si OSRM no responde, línea recta interpolada (la demo no se cae por eso). | Realismo; misma degradación que `ProximidadResiliente`. |
| D7 | «La más cercana» la decide `CalculadorProximidad::masCercanas()` (el mismo que ordena el selector de la sala), **restringido a los turnos de demo**. | Nunca asignar un aviso de demo a una patrulla real que esté en la calle en ese entorno. |
| D8 | Avanza solo con pausas; se puede pausar, reanudar, avanzar paso a paso y detener (detener = limpiar). | Pedido explícito. |

## 3. Arquitectura

### 3.1 Dónde viven los guiones

`app/Support/Demo/`:

- `Guion` (abstracta): `clave()`, `titulo()`, `descripcion()`, `pasos(): list<PasoDeDemo>`.
- `PasoDeDemo` (readonly): `rotulo`, `pausaMs` (espera sugerida antes del paso siguiente) y
  `ejecutar: Closure(ContextoDeDemo): bool` — devuelve `true` si el paso terminó y `false` si
  necesita otra vuelta (el manejo por calles es un paso de varias vueltas: una posición por
  vuelta).
- `ContextoDeDemo`: bolsa serializable (ids de turnos, incidente, puntos de la ruta pendiente).
  Guarda **ids**, nunca modelos: se persiste entre peticiones.
- `Guiones\DenunciaDePuntaAPunta` y `Guiones\PanicoDePatrulla`.
- `CatalogoDeGuiones`: lista cerrada `clave → clase`. El cliente elige por clave; una clave
  desconocida es 422. (El cliente nunca manda coordenadas, ids ni URLs.)
- `RecorridoPorCalles`: pide la ruta a `OsrmRuta`, decodifica (`Polilinea::decodificar`,
  algoritmo de Google, precisión 5) y muestrea; con OSRM caído, interpola en línea recta.
- `DatosDeDemo`: marca y limpieza compartidas con `demo:turno` (D3), más `abrirTurno(n, lat, lng)`.
- `EntornoDeDemo::permite()`: entorno ∈ {local, testing, demo} **y** `Feature::active('modo-demostracion')`.
- `DirectorDeDemo`: el ejecutor (§3.2).

### 3.2 Cómo se ejecutan: el navegador marca el ritmo, el servidor ejecuta

**Descartado: job en cola que se re-encola con retardo.** Exige Horizon vivo en el entorno de
demo, complica pausar (hay que cancelar jobs en vuelo) y un job huérfano seguiría llenando la sala
con la pestaña cerrada. **Descartado: comando artisan** — no lo dispara un botón.

**Elegido: «ticks» desde el navegador de quien presenta.** El servidor guarda la ejecución en
caché (`modo-demostracion:ejecucion`, TTL 2 h): guion, índice de paso, contexto, id del
presentador. `POST …/avanzar` ejecuta **un** paso (o una vuelta de un paso largo) bajo
`Cache::lock` y devuelve el rótulo, el número de paso, el total, la pausa sugerida y si terminó.
El navegador espera `pausa_ms` y vuelve a llamar. Por eso:

- **Pausar** = el navegador deja de llamar. No hay nada que cancelar en el servidor.
- **Paso a paso** = en pausa, el botón «Siguiente paso» llama una vez.
- **Cerrar la pestaña** detiene la demo (nada corre sin nadie mirando); al volver, `GET estado`
  devuelve el paso en curso y se reanuda desde ahí.
- **Una sola demo a la vez** en todo el sistema (los móviles `DEMO-N` son compartidos): otro
  presentador recibe 409 en palabras. El mismo presentador puede retomarla desde otra pestaña.
- Octane: ningún `sleep` en la petición; el estado vive en caché, no en propiedades estáticas.
- Presupuesto del limitador `throttle:consola` (120/min por usuario): la vuelta más rápida es de
  1,5 s (≈ 40/min), dejando margen para el sondeo propio de la sala.

### 3.3 Cómo llega el rótulo a la sala

**En la respuesta HTTP del tick, no por Reverb.** El rótulo sólo lo necesita quien presenta; un
evento nuevo por `central` lo pintaría en las salas de todos (y en el muro) y sería un contrato más
en `sala/tipos.ts`. Lo que ven los demás son los eventos reales de dominio (D5). Se descartó también
el sondeo: el navegador ya sabe cuándo pedir.

### 3.4 Interfaz (consola, Inertia + React)

`components/sala/ModoDemostracion.tsx`, montado al final de `Sala.tsx` (una línea; no toca
`BarraDeSala`, que otra rama está cambiando). Al montar pide `GET consola.sala.demostracion`; con
404/403 no dibuja nada. Es una pestaña flotante abajo a la izquierda («Modo demostración») que abre
un panel (disclosure, no modal: la sala sigue operable detrás y se ve moverse; `Esc` lo pliega y el
foco vuelve al botón). Adentro: los guiones con «Reproducir», y durante la ejecución el rótulo en
una región `aria-live="polite"`, con «Pausar/Reanudar», «Siguiente paso» y «Detener y limpiar».
El ritmo lo lleva `sala/demostracion.ts` (`Reproductor`, sin React, probado con temporizadores
falsos de Vitest). Respuesta tipada con Data classes (`app/Data/Consola/Demostracion/*`), tipos
generados.

El panel Filament no lleva botón en el MVP: los avisos de demo aparecen solos en su listado e
historial (son incidentes reales del sistema).

## 4. Guiones MVP

**(a) Denuncia de un vecino de punta a punta** — 9 pasos:
1. Dos patrullas de prueba salen a la calle (DEMO-1 cerca, DEMO-2 lejos).
2. Un vecino denuncia por la web: el aviso entra a «Por confirmar» (`SinConfirmar`, origen ciudadano, `IncidenteCreado`).
3. La central confirma el aviso (`Despachador::confirmar`).
4. La central despacha la patrulla más cercana (`masCercanas` + `asignar`).
5. La patrulla acepta desde la app de terreno (`aceptar`, autor = el patrullero de demo).
6. La patrulla va en camino por las calles (varias vueltas, `registrarPosicion`).
7. La patrulla llega al lugar (`marcarEnSitio`).
8. La patrulla cierra con desenlace y nota (`resolver`, `Desenlace::Resuelto`, nota `[DEMO] …`).
9. El caso queda en el historial con toda su traza (sin efecto; rótulo final).

**(b) Pánico de patrulla** — 7 pasos: patrullas a la calle → DEMO-1 aprieta el pánico
(`asignarPanicoDeLaPatrulla`, el banner rojo de la sala) → la central suma a DEMO-2 de apoyo
(`sumarApoyo`) → el apoyo va en camino por las calles → la patrulla en pánico queda en sitio
(`aceptar` + `marcarEnSitio`) → cierre con desenlace y nota → rótulo final.

## 5. Seguridad

- **Nunca en producción** (D1): 404 salvo entorno permitido e interruptor encendido; la guarda está
  en el controlador y la repite `DirectorDeDemo` (defensa en profundidad si alguien lo llama de otro
  lado).
- Rutas dentro del grupo de la consola: sesión, MFA, `throttle:consola`, CSRF por `X-XSRF-TOKEN`,
  CSP de la consola. Roles: D2.
- **Entrada del cliente mínima**: sólo la clave del guion, validada contra la lista cerrada. El
  servidor decide coordenadas, patrullas y host de OSRM (`config('despacho.osrm_url')`): sin SSRF.
- Concurrencia: `Cache::lock` por ejecución; dos pestañas no ejecutan el mismo paso dos veces.
- Al iniciar, se limpian primero los datos de demo previos. Si la limpieza se niega (un aviso real
  colgado de un móvil de demo), la demo no arranca y lo dice (409).
- Efecto lateral aceptado (el mismo de `demo:turno`): el pánico de demo notifica a los supervisores
  reales del entorno. En `local`/`demo` no hay supervisores reales; por eso el entorno es la llave.

## 6. Ley 21.719

Datos 100 % ficticios: sin nombre, RUT, teléfono ni correo de reportante; dirección «Calle de
ejemplo …»; usuarios con dominio reservado RFC 2606 (`seguridad.test`) y contraseña al azar que
nadie conoce. Nada del presentador se guarda en el contexto salvo su id (para el 409). Los datos se
borran con «Detener y limpiar» o con `demo:turno --limpiar`, incluida la bitácora (`activity_log`)
que causaron.

## 7. Pruebas

Pest: guardas (entorno, interruptor, rol → 404/403), guion (a) de punta a punta por la API con
`Http::fake` para OSRM (estados, nota, desenlace, posiciones, eventos por `AvisoEnVivo`), caída de
OSRM (llega igual), 409 con otro presentador, detener limpia, guion (b), y la suite de `demo:turno`
intacta tras extraer `DatosDeDemo`. Vitest: el `Reproductor` (ritmo, pausa, paso a paso, error
pausa) y el componente (no dibuja sin permiso, reproduce y muestra el rótulo, Esc pliega).

## 8. Fuera del MVP

- Botón o rótulo dentro del panel Filament; guiones que naveguen solos entre sala y panel.
- Permiso Shield propio (`usar_modo_demostracion`) en vez de roles.
- Más guiones (derivación, traspaso de turno, cola por patrulla, audio, cámaras, vecino).
- Mostrar la app de terreno en pantalla (espejo del APK); hoy sólo se simula en servidor.
- Resaltar en la sala la tarjeta afectada por cada paso (foco visual guiado).
- `demo:turno` sigue aceptando sólo `local`/`testing`; en un entorno `demo` la limpieza es por el
  botón «Detener y limpiar».
