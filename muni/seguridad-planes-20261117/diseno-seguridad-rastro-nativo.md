# Diseño: subida nativa del rastro del GPS (app de terreno, Android)

Fecha: 2026-11-18. Repo: seguridad-graneros. Slug del plan: `rastro-nativo`.
Borrador del plan: `borrador-plan-rastro-nativo.md` (misma carpeta). Código de referencia ya compilado y probado: carpeta `referencia-rastro-nativo/` (misma carpeta).

## 1. Qué se resuelve

La patrulla lleva el teléfono bloqueado casi todo el turno. La captura del GPS ya es nativa y funciona en reposo; el **envío** vuelve al WebView, que con la pantalla apagada frena temporizadores y peticiones. En el piloto, 469 de 517 puntos llegaron con más de 2 minutos de atraso.

El plan intermedio `posiciones-por-lote` (en construcción en otra rama) lo ataca desde la capa web: lotes cada 12 s movidos por el punto que llega y `CapacitorHttp` para el rastro. Sigue dependiendo de que el JavaScript **se ejecute** con la app en segundo plano: el plugin del GPS entrega cada punto al WebView por el puente, y el propio README del plugin pide `android.useLegacyBridge` para que esas entregas no se detengan a los 5 minutos. Mientras el envío dependa del WebView, el mejor caso es «casi siempre».

Este diseño saca el WebView del camino: el punto se guarda y se sube dentro del lado nativo. **Va después del plan intermedio y lo asume fusionado.** El camino web (el del plan intermedio) queda completo como respaldo.

## 2. Lo que hay hoy (leído en el código)

**Plugin del GPS** `@capacitor-community/background-geolocation` 1.2.26:
- `BackgroundGeolocationService.java:83-87`: pide lecturas cada 1 s con `PRIORITY_HIGH_ACCURACY` y el filtro de distancia que pasa la app (25 m, `terreno-nativo.js:105`).
- `BackgroundGeolocationService.java:89-99`: **cada lectura se reparte por `LocalBroadcastManager`** (acción `com.equimaps.capacitor_background_geolocation.broadcast`, extra `location` con el objeto `Location`). Recién después `BackgroundGeolocation.java:248-263` la convierte a JSON y la manda al JavaScript. **Un componente nativo del mismo proceso puede recibir el punto sin pasar por JS**: es un receptor más de esa emisión.
- `BackgroundGeolocationService.java:54-62` y `BackgroundGeolocation.java:341-346`: el servicio está *ligado* a la actividad. Si Android destruye la actividad, el servicio detiene los vigilantes y se termina. La captura muere con la actividad: es así hoy y este plan no lo cambia.
- Su manifiesto declara el servicio con `foregroundServiceType="location"` y **`android:exported="true"`** (hallazgo menor, ver §9).

**Envío**: `terreno-nativo.js:262-314` (un POST en vuelo, resto a la cola en Preferences) y `:591-700` (vaciado por temporizador). `api.js:358-425` (`pedir`, con `fetch`).

**Token**: vive **en claro** en `@capacitor/preferences` (`api.js:13,142-154`), que en Android es el `SharedPreferences` `CapacitorStorage` (`PreferencesConfiguration.java:9`), clave `terreno.token`. Lo dice el propio repo: `TramosCifrados.java:39-41` y el comentario de `AndroidManifest.xml:4-10`. `allowBackup=false`.

**Contrato del servidor** (no cambia):
- `POST /api/patrullero/ubicacion/lote` (`routes/api.php:152-158`): pila `ExigirVersionMinimaDeTerreno` → `auth:sanctum` → `throttle:terreno-rastro` → `SoloHabilidadDeTerreno` → `SoloPatrulleroConTurno`.
- Cuerpo `{"puntos":[{latitud, longitud, capturado_en?, bateria?}]}`; 1 a 100 puntos (`PatrulleroController.php:66,716`); tope 65.536 bytes → 413 (`:69,711`). Un punto inválido no tumba el lote: responde `200 {"aceptados":n,"rechazados":m}` (`:729-780`). Todo o nada dentro de una transacción con reintento de concurrencia.
- `capturado_en`: exactamente `Y-m-d\TH:i:s.v\Z` o `Y-m-d\TH:i:sP` (`SelloDeCaptura.php:52-55`); no más de 2 minutos en el futuro ni anterior al inicio del turno (si no, ese punto cuenta como rechazado).
- **Idempotencia**: clave única `turno_id, vehiculo_id, registrado_en, latitud, longitud` (`PosicionVehiculo.php:39`, migración `2026_11_17_120000`), con `upsert` (`Vehiculo.php:436`). Reenviar un lote no duplica. Comprobado además con un test: la misma lectura enviada suelta (`ubicacion`) y dentro de un lote queda en **una** fila.
- Límite: 30 lotes por minuto **por usuario** (`AppServiceProvider.php:584-590`); el 429 trae `Retry-After`.
- Respuestas: **401** token inválido o revocado; **403** sin la habilidad `terreno` o **sin turno abierto** (`SoloPatrulleroConTurno.php`); **413** lote demasiado grande; **422** forma del lote; **426** versión de la app bajo el mínimo (`X-Terreno-Version`); **429** cupo. **409 no existe** en las rutas del rastro (`AccionIdempotente` no las cubre).

**CI**: el job «E2E del APK en emulador Android» (`ci.yml:1028`) compila con `./gradlew assembleDebug` (`:1222`) y corre Playwright contra el APK instalado. **Ningún workflow corre `testDebugUnitTest`**: los tests JVM que ya existen (`ReglasDeDescargaTest`, `ReglasDePreparacionTest`) no los ejecuta nadie. Tampoco `connectedDebugAndroidTest`.

## 3. Decisión 1 — dónde viven la captura y la subida

| Alternativa | Qué es | A favor | En contra |
|---|---|---|---|
| **(a) Plugin de terceros captura + subida nativa propia en el mismo proceso** | Un plugin propio escucha la emisión local del plugin del GPS, guarda en cola cifrada y sube por HTTP nativo | No toca la captura, que hoy funciona. Sin servicio ni permiso de ubicación nuevos. Quita el WebView del envío, que es lo medido. Se prueba casi todo en la JVM | Depende de un detalle interno del plugin (mitigado: candado de test + la web sólo cede el envío cuando el nativo confirma que recibe). No sobrevive a la muerte de la actividad (igual que hoy) |
| (b) Servicio propio en primer plano con FusedLocationProvider (reemplaza al plugin) | Captura y subida propias, servicio iniciado (no ligado), `START_STICKY` | Sobrevive a la destrucción de la actividad; permite latido, intervalos propios y menos batería que 1 Hz | Reescribe lo que funciona: permisos, notificación, reglas de Android 14/15 para iniciar un servicio `location` desde segundo plano, fabricantes. Nada de eso se prueba sin teléfono. Dos caminos de captura que mantener |
| (c) WorkManager para la subida | Trabajo periódico o encadenado | Sobrevive a la muerte del proceso, respeta red | Periodicidad mínima 15 min; los trabajos se difieren en Doze; dependencia nueva. No sirve para «menos de 30 s» |

**Se elige (a) ahora.** El problema medido es el envío, no la captura. (a) lo resuelve con el menor riesgo y deja la base (cola, subida, contrato, interruptor) que (b) reutilizaría tal cual: en (b) sólo cambia quién llama a `recibir(punto)`.

**(b) queda como fase 2, condicionada a la medición en terreno**: se justifica si aparecen *huecos de captura* (tramos sin puntos con el vehículo en movimiento), no atraso. **(c) se descarta** como motor; a lo sumo, red de seguridad futura para vaciar la cola si el proceso murió.

Qué pasa en cada escenario con (a):
- **Pantalla apagada, app en segundo plano**: el servicio en primer plano del plugin mantiene el proceso en estado «foreground service». En ese estado Android no aplica al proceso las restricciones de red de Doze ni de App Standby, y un teléfono en movimiento no entra en Doze profundo. La subida corre en hilos nativos del proceso, sin WebView. *(Conocimiento de la plataforma; no medido en teléfono.)*
- **Vehículo detenido**: no llegan puntos (filtro de 25 m). El último lote lo saca un reloj con un `WakeLock` parcial de segundos (§5).
- **Android destruye la actividad o el fabricante mata la app**: la captura se detiene (hoy también). Lo que estaba en la cola nativa queda cifrado en disco y sale al volver a abrir la app en el mismo turno. No se captura nada mientras la app está muerta: eso sólo lo resuelve (b).
- **Optimización de batería del fabricante**: es la misma exposición de hoy; la mitiga «Preparar este teléfono» (`PreparacionPlugin`), que ya pide la excepción.

## 4. Decisión 2 — token y seguridad

**Token.** El lado nativo **no recibe ni guarda el token**: lo lee del almacén de la app (`CapacitorStorage` / `terreno.token`) en cada envío. No hay segunda copia que cifrar ni que borrar, y el cierre de sesión de la capa web (`olvidarToken`) lo deja sin credencial en el acto.
- Alternativa descartada: pasarlo por `iniciar()` y guardarlo cifrado con Keystore (como `TokenDelCatalogo`). Sería una segunda copia con vida propia: si la web cierra sesión sin alcanzar a avisar, el nativo seguiría enviando con un token que la app ya soltó.
- Costo aceptado: acoplamiento al nombre del almacén de `@capacitor/preferences`. Lo fija un candado de test.
- **Preexistente y fuera de alcance**: el token está en claro en ese almacén. Moverlo a Keystore toca todo `api.js`. Queda como decisión (§10).

**Dos ataduras** que se guardan al iniciar (en un `SharedPreferences` propio, sin secretos):
- *Ámbito* = id del turno. Si `iniciar()` llega con otro turno, la cola anterior se **destruye** antes de aceptar nada: los puntos de un turno no salen con la sesión de otro.
- *Huella* = SHA-256 del token con que se inició. En cada envío, si el token del almacén no da esa huella (otra persona ingresó sin que la web avisara), no se envía: se trata como 401.

**Cierre de sesión** (`salir()` → `detenerGpsDeFondo()`): `detener({borrar:true})` destruye primero la clave del Keystore y después los archivos (mismo orden que `TramosCifrados.borrarTodo`). Se hace siempre, haya o no vigilante vivo.

**Cambio de patrullero en el mismo teléfono**: `salir()` borra; y aunque no corriera, el turno distinto borra en el `iniciar()` siguiente y la huella impide enviar entretanto.

**401 (token revocado)**: el nativo pasa a `sesion_vencida`, deja de enviar **y de guardar**, conserva lo ya guardado y avisa a la web (evento `cambio`). La web relee el turno; esa petición recibe su propio 401 y sigue el camino ya probado (`olvidarToken` + `salir()`, que borra la cola nativa). Si la misma persona vuelve a ingresar en el mismo turno, lo guardado sale.

**403 (sin turno o sin habilidad)**: `sin_turno`. El servidor no va a aceptar esos puntos nunca: se borra la cola y se deja de guardar. Es lo que hace hoy la cola web (descarta todo 4xx que no sea «ahora no»).

**Host**: lo pasa la web (el mismo `servidor()` ya validado) y el lado nativo lo **vuelve a validar**: https, sólo dominio, sin ruta, credenciales ni parámetros. En un APK no depurable, además, sólo `*.municipalidadgraneros.cl`: aunque la capa web quedara comprometida, el token y el rastro no salen a otro host. En depurable también `http://localhost:<puerto>` (E2E). Sin redirecciones.

**TLS**: `HttpURLConnection` con la validación del sistema y la política de `network_security_config.xml` (sin tráfico en claro, sólo anclas del sistema). Ningún gestor de confianza propio. Candado de test.

**Datos en reposo**: coordenadas = dato personal del funcionario. Cola en `getFilesDir()/rastro`, un archivo por lote, **AES-256-GCM con clave no exportable del Android Keystore**. Sin StrongBox a propósito: se cifra en cada punto y el StrongBox tarda décimas de segundo por operación. Tope 10.000 puntos (un turno entero sin cobertura); lleno, se pierde lo más viejo y se cuenta. Lo que no descifra se borra (falla cerrado).

**Logs**: ninguna clase del rastro usa `Log`, `printStackTrace` ni `System.out` (candado). Hacia el JavaScript sólo cruzan contadores y el estado.

## 5. Decisión 3 — frecuencia y batería

- **25 m entre puntos: no se toca.** El rastro de evidencia conserva su resolución.
- **Lote cada 5 s**, disparado por el punto que llega (un temporizador no despierta al teléfono en reposo). El primer punto del turno sale en el acto. Son como mucho 12 lotes por minuto, lejos de los 30 del servidor. Con un atraso acumulado salen 2 lotes por pasada (24 por minuto).
  - Por qué 5 s y no los 12 s del plan web: en nativo cada petición cuesta menos y la decisión del dueño es el mejor rendimiento. La radio del teléfono queda activa unos 10 s tras cada envío, así que entre 5 y 12 s la diferencia de batería es chica. **No medido**: es una constante (`ReglasDeSubida.ESPERA_ENTRE_LOTES_MS`) y una decisión para César (§10).
  - No hay regla «o M puntos»: con atraso acumulado dispararía un lote por punto y chocaría con el cupo.
- **Envío inmediato** ante pánico o acción: la web llama `enviarYa()` cuando una acción llega a la central (el enganche `alAccionEntregada` del plan intermedio). Respeta siempre la espera pedida por el servidor.
- **Tramo final** (el móvil se detiene con puntos de menos de 5 s): reloj nativo más `WakeLock` parcial con tope de 30 s, que se suelta al vaciar. Nunca se sostiene durante un tramo sin cobertura. Permiso `WAKE_LOCK` (normal, no pide nada a la persona).
- **Reintentos**: sin red o 5xx → 5, 10, 20, 40 y 60 s (tope). 429 → `Retry-After` (entre 1 s y 5 min; sin cabecera, 60 s). 426 → cada 5 min. Al volver la red se reintenta en el acto (salvo espera pedida por el servidor).
- **Vehículo detenido (latido)**: hoy no se envía nada con el móvil quieto y la sala lo ve envejecer. Es un hueco **preexistente**, no lo crea este plan. Propuesta para la fase 2: cada 60 s sin puntos, tomar la última lectura real del sistema (con su hora real) y encolarla; nunca reenviar un punto viejo con hora nueva, que falsearía la evidencia. Requiere teléfono para validarse.
- **Batería**: cada punto ya viaja con el nivel de batería (ahora leído con `BatteryManager`, sin WebView). La medición sale de la misma tabla (§8). Comparar un turno con el interruptor apagado y otro encendido.

## 6. Decisión 4 — contrato con la capa web

**Plugin Capacitor propio `RastroNativo`** (`RastroNativoPlugin.java`), envuelto por `rastro-nativo.js`:

| Método | Entrada | Devuelve |
|---|---|---|
| `iniciar` | `{ servidor, version, ambito }` (sin token) | informe; rechaza con `servidor_no_permitido`, `sin_ambito`, `sin_token` |
| `detener` | `{ borrar }` | informe |
| `estado` | — | informe |
| `enviarYa` | — | informe |
| evento `cambio` | — | informe, cuando cambia el estado |

Informe: `{ estado: 'activo'|'detenido'|'sesion_vencida'|'sin_turno', pendientes, recibidos, entregados, rechazados, descartados, ultimoEnvioEn }`. Sólo números y el estado.

**Un solo dueño del envío, con traspaso confirmado:**
1. Interruptor apagado, navegador o APK sin el plugin → la web, como siempre.
2. Interruptor encendido → la web llama `iniciar()`. **Sigue enviando** hasta que `estado().recibidos > 0` confirma que el lado nativo recibe lecturas. Desde ahí la web no envía ni encola posiciones.
3. Durante el traspaso un punto puede salir por los dos caminos: el servidor lo guarda una vez (idempotencia, §2). No se pierde ni se duplica nada.
4. Si tras 10 lecturas el nativo no confirma (el plugin del GPS cambió por dentro), la web desiste, detiene el nativo sin borrar y sigue de dueña. Aviso en consola sin coordenadas.
5. La web conserva la cola de **acciones** (pánico, cierres, fotos) y lo que tuviera de rastro de antes: eso lo sigue vaciando ella.

**Interruptor de servidor**: feature Pennant `rastro-nativo-de-terreno`, **apagada por defecto**, expuesta como `patrulla.rastro_nativo` en `GET /api/patrullero/turno` (mismo patrón que `grabacion_habilitada`). Se cambia con `php artisan feature rastro-nativo-de-terreno encendida|apagada`; el evento `interruptor.cambio` que ya existe hace que los teléfonos relean el turno. No se agrega al panel «Interruptores del sistema» (decisión técnica de despliegue; la lista del panel tiene su propio candado).
- Apagarlo con turnos abiertos: en la relectura siguiente la web llama `enviarYa()` + `detener({borrar:false})` y vuelve a enviar ella. **Vuelta atrás sin publicar APK.**
- Límite conocido: si se apaga con mucho atraso acumulado y sin red, esos puntos quedan cifrados en el teléfono hasta el cierre de sesión, donde se borran.

**UI «N puntos pendientes»**: el reporte del GPS trae `rastroPendiente`; va al store (`rastroNativoPendiente`) y la tarjeta que ya existe (`ColaPendiente`: «Enviando recorrido pendiente — Quedan N puntos por enviar») lo suma. También cuenta en «N cosas sin enviar» al salir. Sin componente nuevo: misma región `role="status"`, mismos textos, mismo contraste.

## 7. Decisión 5 — pruebas

**Comprobado ejecutando en este entorno:** `./gradlew` compila y corre JUnit sin red (Gradle 8.14.6, JDK 21, SDK en `~/Android/Sdk`, `--offline` con la caché local). Se hizo en una copia del proyecto Android fuera del repo.

| Capa | Qué prueba | Dónde corre |
|---|---|---|
| JUnit en JVM (42 tests nuevos) | Formato del punto; cola: orden, lotes de 100, sellado, reinicio del proceso con lote en viaje, tope, cifrado en disco, archivo alterado, borrado; reglas: veredicto por código HTTP, esperas, `Retry-After`, host permitido; subida: ventana de 5 s, urgencia, 429, sin red, 401, 403, 422, atraso, reenvío idéntico; transporte HTTP contra un servidor local: cabeceras, cuerpo, sin token, sin redirecciones | Local y, con este plan, **en el CI** (paso nuevo `testDebugUnitTest`) |
| Vitest (43 tests nuevos) | Contrato del envoltorio; un solo dueño del envío; apagado en caliente; cierre de sesión; contador en el store y en la tarjeta; candado de los internos del plugin, de TLS y de logs | Local y CI |
| Pest (6 tests) | Interruptor apagado por defecto, `patrulla.rastro_nativo`, comando, fuera del panel, **misma lectura por los dos caminos = una fila** | Local y CI |
| Instrumentado (`CifradoConKeystoreTest`, 3 tests) | Keystore real: cifra, no deja coordenadas en claro, destruida la clave no se lee | **Sólo compila** aquí y en el CI; se ejecuta a mano en emulador o teléfono |
| Emulador del CI | Hoy: que el APK con el plugin arranca y el flujo de siempre sigue (interruptor apagado). Un spec nuevo del camino nativo queda para la fase 2 | CI |
| **Sólo teléfono real** | Reposo real, Doze, fabricante, `WakeLock`, entrega de la emisión con el WebView congelado, batería | Prueba de terreno (§8) |

**No comprobado**: nada del lado Android se ejecutó en un dispositivo (no hay emulador encendido en esta sesión). El comportamiento en reposo es deducción del código y de la plataforma.

## 8. Decisión 6 — prueba en terreno y criterio de aceptación

Preparación: APK con este plan instalado en un teléfono de patrulla; «Preparar este teléfono» en verde (ubicación «todo el tiempo», sin optimización de batería); turno abierto.

1. **Vuelta de control (15 min, interruptor apagado)**: pantalla apagada, teléfono en el bolsillo o soporte, recorrido en vehículo con señal. Anotar hora de inicio y fin.
2. `php artisan feature rastro-nativo-de-terreno encendida`. Abrir la app una vez (relee el turno) y esperar a ver pasar un punto.
3. **Vuelta nativa (15–30 min)**: mismo recorrido, pantalla apagada todo el tiempo. Incluir una detención de 2 minutos y, si se puede, un tramo sin cobertura.
4. Al terminar, encender la pantalla: la tarjeta de la cola debe decir «Todo enviado».

Consulta de sólo lectura (una por vuelta; `:turno`, `:desde`, `:hasta`):

```sql
SELECT COUNT(*)                                                                    AS puntos,
       SUM(TIMESTAMPDIFF(SECOND, registrado_en, created_at) <= 30)                 AS hasta_30_s,
       ROUND(100 * SUM(TIMESTAMPDIFF(SECOND, registrado_en, created_at) <= 30) / COUNT(*), 1) AS pct_hasta_30_s,
       SUM(TIMESTAMPDIFF(SECOND, registrado_en, created_at) > 120)                 AS mas_de_2_min,
       MAX(TIMESTAMPDIFF(SECOND, registrado_en, created_at))                       AS peor_atraso_s,
       MAX(TIMESTAMPDIFF(SECOND, registrado_en, created_at)) - MIN(TIMESTAMPDIFF(SECOND, registrado_en, created_at)) AS dispersion_s,
       MIN(bateria) AS bateria_min, MAX(bateria) AS bateria_max
FROM posiciones_vehiculo
WHERE turno_id = :turno
  AND registrado_en BETWEEN :desde AND :hasta;
```

Para los huecos de captura (tramos sin puntos en movimiento):

```sql
SELECT registrado_en, TIMESTAMPDIFF(SECOND, LAG(registrado_en) OVER (ORDER BY registrado_en), registrado_en) AS segundos_desde_el_anterior
FROM posiciones_vehiculo
WHERE turno_id = :turno AND registrado_en BETWEEN :desde AND :hasta
ORDER BY segundos_desde_el_anterior DESC
LIMIT 10;
```

**Criterio de aceptación** (vuelta nativa, tramos con señal):
- **95 % o más de los puntos con 30 s o menos de atraso** (`pct_hasta_30_s >= 95`).
- Ningún punto con más de 2 minutos, salvo los del tramo sin cobertura, que deben llegar todos al recuperar señal.
- Sin puntos duplicados (lo garantiza la clave única) y sin huecos de más de 60 s en movimiento.
- Batería: la caída por hora no supera en más de 2 puntos porcentuales a la vuelta de control.

Si no se cumple: `php artisan feature rastro-nativo-de-terreno apagada` y se vuelve al camino web sin tocar los teléfonos. Si lo que falla son huecos de captura y no atraso, es el caso para la fase 2 (servicio propio).

Nota de reloj: `created_at - registrado_en` mezcla el reloj del servidor con el del teléfono. Un teléfono desfasado corre todos sus atrasos por igual; por eso la consulta trae la dispersión.

## 9. Riesgos

| Riesgo | Efecto | Mitigación |
|---|---|---|
| El plugin del GPS cambia su emisión interna en una actualización | El nativo deja de recibir | Candado de test sobre el fuente del plugin; la web no cede el envío sin confirmación y desiste a las 10 lecturas |
| El comportamiento en reposo no es el deducido (fabricante, Doze) | No mejora el atraso | Interruptor apagado por defecto; prueba de terreno con criterio; vuelta atrás por comando |
| `WakeLock` mal soltado | Batería | Tope de 30 s por adquisición, sin conteo de referencias, se suelta al vaciar; sólo para la ventana final |
| Muerte de la actividad o del proceso | Se detiene la captura (hoy también); la cola nativa sobrevive | Fase 2 (servicio propio) si la medición lo pide |
| Acoplamiento al almacén de `@capacitor/preferences` | Sin token → `iniciar()` rechaza y la web sigue de dueña | Candado de test; falla hacia el camino web |
| Reloj del teléfono adelantado más de 2 min | El servidor rechaza esos puntos (igual que hoy) | Se cuentan en `rechazados` |
| Dos teléfonos por turno | Rastro duplicado en zigzag (preexistente) | Fuera de alcance; decisión heredada del plan intermedio |
| Servicio del plugin de terceros con `android:exported="true"` | Otra app del teléfono puede ligarse al servicio y mantenerlo creado (no obtiene posiciones: la emisión es local al proceso) | Hallazgo menor preexistente. Corregirlo es sobreescribir el atributo en el manifiesto de la app; requiere prueba en teléfono. Fuera de alcance, listado en §10 |
| Interruptor apagado con atraso acumulado y sin red | Esos puntos no salen y se borran al cerrar sesión | Documentado; apagar con las patrullas con señal |

## 10. Decisiones que necesita César

1. **Ventana del lote nativo: 5 s** (propuesta) o los 12 s del plan web.
2. **Fase 2 — servicio propio de captura** (alternativa b): ¿se hace sólo si la prueba de terreno muestra huecos de captura, o se quiere igual por la supervivencia a la muerte de la app?
3. **Latido con el vehículo detenido**: ¿cada 60 s con la última lectura real? Cambia lo que la sala ve de una patrulla estacionada y suma filas al rastro.
4. **Telemetría del rastro nativo hacia el servidor** (contadores de entregados, descartados y rechazados por teléfono): requiere endpoint y posiblemente una tabla. ¿Se quiere, o basta la consulta sobre `posiciones_vehiculo`?
5. **El token de Sanctum en claro en el almacén de la app** (preexistente): ¿plan aparte para moverlo a Keystore?
6. **El interruptor sólo por comando**, fuera del panel «Interruptores del sistema»: ¿de acuerdo?
7. **`android:exported="true"` del servicio del plugin de terceros**: ¿se corrige en un cambio aparte con prueba en teléfono?
8. Heredadas del plan intermedio y sin resolver: un solo teléfono por turno reportando; `android.useLegacyBridge` (con el camino nativo deja de importar para el envío, sigue importando para el respaldo web).

## 11. Reparto en planes (actualizado tras la decisión del arquitecto)

Tres planes, en este orden:

1. **`rastro-nativo-subida`** — cola cifrada, subida y plugin `RastroNativo`; sólo `android/`, un candado y el CI. No depende de `posiciones-por-lote`. Queda instalado e inactivo.
2. **`rastro-nativo-traspaso`** — interruptor `rastro-nativo-de-terreno`, traspaso confirmado del envío, contador en pantalla y documentación de la prueba en terreno. Va después de `posiciones-por-lote` y del anterior.
3. **`rastro-nativo-captura`** — servicio propio de captura (§12). Va después de los dos.

El borrador único `borrador-plan-rastro-nativo.md` queda reemplazado por los dos primeros (mismo contenido técnico).

No redactado y pendiente de decisión: telemetría hacia el servidor; spec del camino nativo en el emulador del CI y ejecución de los tests instrumentados; retirar el plugin de terceros.

## 12. Etapa 3 — captura propia (`rastro-nativo-captura`)

### 12.1 Por qué sí vale la pena (y con qué reservas)

La etapa 2 saca el WebView del **envío**, pero la **captura** sigue en un servicio que sólo existe ligado a la actividad (`BackgroundGeolocation.java:303-316`; `BackgroundGeolocationService.java:54-62`). Tres casos que la etapa 2 no cubre y un servicio iniciado sí:

- La persona cierra la app desde las recientes (plausible en un turno de ocho horas): hoy el reporte se corta sin aviso.
- Android o el fabricante destruyen la actividad o matan el proceso: con `START_STICKY` el sistema vuelve a levantar el servicio sin actividad, y el token está donde el lado nativo lo puede leer.
- El móvil detenido: con captura propia el latido es una segunda petición de lecturas; con el plugin no hay cómo.

Además deja de depender, en el camino principal, de un detalle interno de un plugin de terceros.

**Reservas, dichas sin vueltas:** no hay ninguna medición de cuántas veces ocurre lo primero o lo segundo en la flota, así que el beneficio es real pero no está cuantificado; y casi todo lo que hace valiosa a esta etapa (reinicio por el sistema, reglas de Android 14/15, fabricantes) **sólo se valida en teléfono**. Por eso: nace apagada, con interruptor propio, con el plugin de respaldo, y con una lista explícita de validaciones en teléfono antes de encender. Si la prueba de terreno de la etapa 2 da 95 % sin huecos y la flota no cierra la app, la etapa 3 aporta poco hasta que se quiera el latido. Mi recomendación: construirla (el riesgo de construirla apagada es bajo y reutiliza todo lo anterior), encenderla sólo tras la validación en teléfono.

### 12.2 Diseño

- **`CanalDelRastro`** (uno por proceso): la cola, la subida, los hilos y la sesión salen del plugin. Lo alimentan dos fuentes, nunca a la vez: la emisión del plugin del GPS o el servicio propio.
- **`ServicioDeRastro`**: servicio INICIADO (no ligado), tipo `location`, `exported=false`, mismo molde que `ServicioDeGrabacion`. `FusedLocationProviderClient` con prioridad alta, 1 s y 25 m: **lo mismo que pedía el plugin**, para que los dos caminos sean comparables. Entrega todas las lecturas de cada lote (el plugin sólo la última).
- **Arranque**: sólo si `ReglasDeCaptura.puedeArrancar(appALaVista, permisoDeUbicacion, permisoDeFondo)`; cualquier excepción al iniciar deja la captura en el plugin. El permiso lo sigue pidiendo el vigilante del plugin del GPS; cuando entrega su primer punto se hace un intento más de pasar a la captura propia.
- **Notificación fija**: «Turno activo» / «Reportando tu posición a la central mientras dure el turno.» — los textos que ya existen. Ningún texto nuevo.
- **`WakeLock`**: parcial, con tope de 30 s, desde que llega una lectura hasta que se guarda y, si toca, se envía. Nunca durante una espera por falta de red.
- **Si el sistema mata el proceso**: `START_STICKY`. Al volver sin `Intent`, retoma sólo si hay sesión activa con captura pedida, el token del almacén de la app da la misma huella con que se inició, hay ubicación «todo el tiempo» y no pasaron más de 12 horas desde que la app lo inició. Si no, se detiene sin pedir ninguna lectura. La credencial es la de siempre: el token en el almacén de la app, que se lee sin WebView.
- **Se detiene solo** cuando la subida deja de estar activa (401 o 403): sin sesión o sin turno no se captura la posición de nadie. Mejora respecto de hoy, donde el GPS sigue andando tras el cierre del turno hasta que alguien abra la app.
- **Posición para la interfaz**: evento `posicion` del plugin propio (`latitude`, `longitude`, `time`), que la web convierte en el mismo reporte que antes venía del plugin del GPS (mapa, ruta, permisos, contador). Con el WebView congelado el evento se pierde, y no importa: nadie mira la pantalla.
- **Latido**: configurable desde el servidor (`RASTRO_LATIDO_S`, expuesto como `patrulla.rastro_latido_s`), **en 0**. Encendido, una segunda petición de lecturas con ese intervalo; el filtro la deja pasar sólo si en ese lapso no entró otra lectura. Siempre lecturas reales con su hora real.
- **Pánico**: no cambia de camino (acción de la web). Al llegar a la central, `enviarYa()` pide además una lectura fresca (`getCurrentLocation`) y la envía sin esperar los 25 m.
- **Interruptor**: `rastro-nativo-captura`, apagado; sólo cuenta junto con `rastro-nativo-de-terreno` (`patrulla.rastro_captura_nativa`). Apagarlo devuelve la captura al plugin sin tocar la subida nativa.

### 12.3 Cambio de comportamiento que el dueño debe conocer

Con la captura propia, **cerrar la app desde las recientes ya no detiene el reporte de posición**. Se detiene al cerrar sesión, al cerrarse el turno (primer envío rechazado) o al apagar el interruptor. La notificación fija sigue a la vista. Si un turno queda abierto por olvido y sin red, el teléfono sigue guardando posiciones cifradas hasta el tope de la cola; al recuperar red el servidor las rechaza y se borran. Hoy pasa lo mismo mientras la app siga abierta; lo nuevo es que ya no basta con cerrarla.

### 12.4 Pruebas

| Capa | Qué | Estado |
|---|---|---|
| JUnit JVM | `ReglasDeCapturaTest` (8): cuándo arranca, cuándo retoma, tope de 12 h, latido acotado, filtro de lecturas | Ejecutado, verde |
| Compilación | `CanalDelRastro`, `ServicioDeRastro`, plugin; `assembleDebug`, `lintVitalRelease`, tests instrumentados; manifiesto fusionado leído con `aapt2` (tipo `location`, sin exportar) | Ejecutado, verde |
| Vitest | `terreno-nativo-captura-nativa.test.ts` (17), un caso más del arranque, candado ampliado (11) | Ejecutado, verde; los nuevos, rojos sin la implementación |
| Pest | `InterruptorDeCapturaNativaTest` (10 casos) | Ejecutado sólo en ROJO: en verde necesita la etapa 2 en la rama |
| **Sólo teléfono** | Arranque real y una sola notificación; pantalla apagada; cierre desde recientes; muerte del proceso y reinicio por el sistema; permiso sólo «mientras se usa»; revocar el permiso; cierre del turno desde la sala; cada marca de la flota; batería | **No comprobado** |

## 13. Discrepancias con la segunda opinión (Antigravity)

Coincido en lo central: el diagnóstico del atraso, que un receptor nativo puede tomar la lectura sin JS, que el servicio del plugin muere con la actividad, que WorkManager no sirve, y el interruptor con deduplicación por la clave única. También acepto dos observaciones que yo no había destacado: la espera de `nivelDeBateria()` con un `setTimeout` de 500 ms dentro del camino web (`terreno-nativo.js:223-228, 280`) y la falta de `WakeLock` al entregar la lectura. La segunda la incorporé: el canal ahora sostiene el teléfono despierto, con tope, desde que llega la lectura.

Donde discrepo, con fundamento:

1. **Guardar el token cifrado en Keystore dentro del componente nativo.** No. El token seguiría en claro en `CapacitorStorage` (lo escribe `api.js`), así que cifrar una segunda copia no protege nada y agrega un problema: una copia con vida propia que hay que borrar en cada cierre de sesión, y que serviría para seguir enviando si la web cerró sesión sin alcanzar a avisar. Leerlo del almacén en cada envío, atado a una huella, no deja copia y se corta solo cuando la web suelta el token. Mover el token a Keystore es válido, pero es un cambio de `api.js` completo y va aparte.
2. **Ante un 401, destruir clave, cola y token.** El token es de la capa web: lo borra ella por su camino ya probado (`pedir()` → `olvidarToken` → `salir()`), que además borra la cola nativa. El lado nativo deja de enviar y de guardar, y avisa. Conservar lo ya guardado hasta ese `salir()` permite que la misma persona, al reingresar en el mismo turno, no pierda el tramo.
3. **Tope de 500 puntos.** 500 puntos a 25 m son unos 12 km: se llena en menos de media hora sin cobertura, que es justo cuando el rastro vale. La cola nativa guarda 10.000 (un turno) en archivos de un lote, sin el costo que obligaba al tope en Preferences.
4. **«Degradación a envío unitario ante 422».** No hace falta: el servidor no responde 422 por un punto malo, lo cuenta en `rechazados` y guarda el resto (`PatrulleroController.php:729-780`). El 422 es sólo por la forma del lote, y ahí reenviar de a uno no arregla nada.
5. **Intervalo de 10 a 15 s con 25 m.** A 50 km/h, 15 s son más de 200 m entre puntos: se pierde la resolución de 25 m del rastro de evidencia, que el encargo pide conservar. La captura propia pide lo mismo que el plugin (1 s, 25 m). Ahorrar batería ahí es una decisión con medición, no un valor por defecto.
6. **`startForeground` sin tipo en el plugin como defecto.** Con un solo tipo declarado en el manifiesto, Android usa ese; no es la causa de nada. Sí es un defecto real el `exported="true"`, en lo que coincidimos.
7. **Recomendar (b) como primer paso.** Coincido en que (b) es el destino si se quiere el mejor rendimiento. Discrepo en el orden: la subida y la cola se prueban en la JVM y resuelven lo medido; la captura propia sólo se valida en teléfono. Por eso (b) va tercera, apagada, y reutiliza las dos anteriores sin reescribirlas.
8. **Clave `rastro_nativo_habilitado`.** Detalle: la clave quedó `rastro_nativo` (y `rastro_captura_nativa`, `rastro_latido_s`).
