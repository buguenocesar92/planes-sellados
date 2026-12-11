# Diseño: pruebas de escenario de terreno, actualización de la app, monitoreo e indicador honesto

Fecha: 2026-11-17. Sistema: `seguridad-graneros` (y `dispositivos-graneros` para el catálogo). Documento de diseño, sin código.
Fuente: worktree `/tmp/ai-worktrees/seguridad-integracion` (punta `8bb19b5d`), `origin/main` de Dispositivos (`2675d40`), lecturas del VPS y de GitHub hechas hoy.
Marcas: **[V]** verificado hoy leyendo el código, el servidor o GitHub · **[I]** inferido, sin comprobar. Las rutas son relativas al repo de Seguridad salvo indicación.

## Resumen

- Los cuatro defectos de hoy tienen la misma raíz: **ninguna prueba junta la app real con la API real**. El cliente se prueba con `fetch` falso y el servidor con Pest; el único cruce real es el emulador, con 4 pruebas.
- La app **ya sabe actualizarse sola** (consulta cada 6 h, aviso en vivo, descarga con huella, 426 que bloquea). Lo que es manual es **publicar**: dos caminos sin conectar, y los dos `environment` de GitHub no tienen revisor.
- El servidor **ya mide casi todo** (Spatie Health cada minuto, 12 revisiones) pero avisa solo por correo y nada cuenta los 429. Los 360 de hoy están en el log de Caddy y nadie los leyó.
- El chip de conexión dice «En línea» en verde ante un 429, un 5xx o un 426. Las fotos pendientes viven en claro en el teléfono; el audio ya va cifrado con clave por sesión.

---

## A. Pruebas de escenario de terreno

### Estado real

- **[V]** Cliente: Vitest carga `api.js` / `cola.ts` / `turno.ts` de verdad, con almacén en memoria y **`fetch` falso** (`resources/app-terreno/rastro-por-lotes.test.ts:12-40`; 21, 16 y 25 casos en `rastro-por-lotes`, `cola-concurrencia` y `cola`). Corre en `vitest.config.ts` (`include` de `resources/app-terreno/**`) y en el job `tests` (`.github/workflows/ci.yml:440-441`).
- **[V]** Interfaz: Playwright sobre el bundle como se instala, **API simulada con `page.route`** (`e2e/tests/terreno-apk.ts:9-17`, `e2e/playwright.bundle.config.ts`, paso `ci.yml:719`).
- **[V]** Único cruce real: `e2e/android/terreno-apk.spec.ts` (emulador + Laravel + Reverb), **4 pruebas** (`:281`, `:288`, `:344`, `:364`), job `e2e-android` (`ci.yml:1020`, ~20 min en frío, solo si cambió lo que instala el teléfono). Sus ayudantes ya leen la verdad en la base por Tinker (`e2e/android/servidor.ts:5-30`).
- **[V]** `tests/Feature/CruceClienteServidorTerrenoTest.php:20-40` reconoce el hueco («cada lado cumple su mitad y nadie comprueba que encajen») pero lo cubre en Pest, sin ejecutar el JS.
- **[V]** `SimuladorDeTurno` (`demo:turno`) y `DemoMoverFlota` escriben por `Vehiculo::registrarPosicion()` dentro del servidor: **no pasan por HTTP, ni por el cupo, ni por la cola del teléfono**. Sirven para sembrar, no como arnés.
- **[V]** Lo de hoy ya está parcialmente corregido en la rama: dos cupos por usuario (`routes/api.php:129` y `:137`; `app/Providers/AppServiceProvider.php:554-564`), rastro por lotes de 100 y acciones antes que el rastro (`resources/app-terreno/api.js:693-727`), pánico a la cabeza (`api.js:428-441`).

### Propuesta mínima: «escenarios de terreno» en Vitest contra un Laravel de verdad

Un directorio nuevo `resources/app-terreno/escenarios/*.escenario.ts` con su propia configuración de Vitest (entorno `node`, un solo hilo), y tres piezas:

1. **Teléfono simulado.** Importa los módulos reales de la app con el mismo almacén en memoria que ya usan las pruebas. «Cerrar la app» es `vi.resetModules()` y volver a importar con el mismo almacén: lo que no estaba persistido se pierde, igual que cuando Android mata el proceso. Dos teléfonos son dos almacenes.
2. **Red programable.** Un envoltorio de `fetch` que habla con el servidor real y obedece un guion determinista: sin red (lanza «Failed to fetch»), respuesta perdida después de que el servidor procesó (la que destapa duplicados), demora, corte a mitad. **Los 429 no se simulan: los da el limitador real.** Los 5xx se inyectan en el envoltorio.
3. **Servidor real.** `php artisan serve` con MariaDB y Redis, como ya lo levanta el job de Playwright. Se siembra y se afirma por Tinker (`e2e/tests/tinker.ts`), nunca por la pantalla.

Lo que no cubre este nivel (y queda donde está): el plugin nativo, el GPS en segundo plano y la muerte real del proceso siguen en el emulador. Dos escenarios de pantalla (cierre con pendientes, indicador) van en Playwright del bundle contra el servidor real.

### Escenarios y qué afirma cada uno

| # | Escenario | Afirma (leído en la base del servidor) | Hoy |
|---|---|---|---|
| 1 | Vuelve tras 40 min con 500 puntos y 3 acciones en cola | Los 500 puntos están una vez cada uno y en orden de captura; las 3 acciones entraron **antes** que el primer lote; «cerrar turno» responde 200 durante el vaciado | Debería pasar |
| 2 | Red intermitente: cae cada 3 peticiones, con respuestas perdidas | Nada falta y nada se repite (puntos, pasos de procedimiento, fotos) | Rojo hasta `rastro-seguimiento` T1 (clave única) y `evidencia-sin-senal` |
| 3 | 429 y 503 a mitad del vaciado | La cola queda entera, la app no vuelve antes del `Retry-After`, al reanudar termina sin huecos | Debería pasar |
| 4 | App cerrada a mitad de envío (lote en vuelo, foto tomada sin enviar) | Tras reabrir, lo pendiente sale; el lote reenviado no duplica; la foto sigue ahí | Rojo hasta los dos planes |
| 5 | Reloj del teléfono desfasado (+2 h, −1 día) | El servidor acepta o rechaza según su regla, **la app cuenta y avisa lo rechazado** y no traba la cola; la posición en vivo no retrocede | Rojo hasta `rastro-seguimiento` T4 |
| 6 | Dos teléfonos en el mismo móvil vaciando a la vez | Se conservan las lecturas de ambos; un lote atrasado no pisa la posición en vivo del otro; cada uno gasta su propio cupo | Rojo hasta `rastro-seguimiento` T1-T2 |
| 7 | Pánico durante el vaciado de 500 puntos, y con la versión bajo el mínimo | El pánico es la **siguiente** petición que sale y crea el incidente en menos de 2 s de reloj del arnés; un solo incidente aunque se reintente | Debería pasar |
| 8 | Cierre de turno con pendientes (con y sin señal) | Sin confirmación no se borra nada; con «cerrar igual» queda registrado cuánto se perdió; el audio queda en custodia | Rojo hasta `evidencia-sin-senal` T4-T5 |

Los escenarios en rojo son, de hecho, la prueba de aceptación de los dos planes en cola: conviene que el arnés exista antes de darlos por cerrados.

### Dónde corre y cuánto tarda

- Job nuevo `escenarios-terreno` en `ci.yml`, en el Xeon, con los mismos servicios que `e2e`. Se dispara si cambia `resources/app-terreno/**`, `routes/api.php`, los controladores de `Api/`, los middleware de terreno o `AppServiceProvider.php`. **Obligatorio para etiquetar una versión del APK.**
- Objetivo: **menos de 5 minutos** (arranque ~1 min, 8 escenarios de 10 a 25 s). **[I]** hasta medirlo.

### Cómo se evita que sea frágil

- **Sin esperas de reloj.** Del lado del teléfono, temporizadores falsos. La ventana de un minuto del limitador no se espera: el arnés la vence borrando la llave de ese usuario por Tinker, **después** de comprobar que la app respetó el 429.
- **Un usuario, un turno y un móvil por escenario.** Los cupos son por usuario, así que los escenarios no se contaminan.
- **Guion de red fijo**, nunca aleatorio. La variante aleatoria (semilla impresa) corre solo de noche y no bloquea.
- **Afirmar invariantes, no tiempos**: conteos, unicidad y orden en la base.
- **Cero reintentos de la prueba.** Si falla, deja como artefacto la secuencia de peticiones (método, ruta normalizada, estado), sin cuerpos ni coordenadas.
- **Cada escenario se ve fallar una vez** revirtiendo el arreglo que protege, y eso queda anotado en el plan.

### Etapas y esfuerzo

| Etapa | Contenido | Esfuerzo |
|---|---|---|
| A1 | Arnés (teléfono, red, servidor, job) + escenarios 1, 3 y 7 | 2-3 días de carril |
| A2 | Escenarios 2, 4, 5, 6 y 8 (a medida que entran los dos planes) | 2 días |
| A3 | Dos escenarios de pantalla en Playwright + corrida nocturna aleatoria | 1 día |

---

## B. Actualización de la app

### Estado real

- **[V]** Compilar: `apk.yml` se dispara con una etiqueta `v*` (`:45`), firma con el keystore tras el `environment: apk-firmado` (`:82`), verifica firma, versión y que no sea depurable (`:230`), y adjunta el APK y su `.sha256` a la release (`:316`).
- **[V]** Hay **dos caminos de publicación, sin conectar**:
  - **Canal propio del servidor de Seguridad.** `sincronizar-apk-vps.yml`: manual (`workflow_dispatch`, `:30-31`), en el runner de la isla (`:48-49`), baja el APK de la release, compara la huella, lo deja en `storage/app/apks/`, edita `TERRENO_VERSION_*`, verifica por la ruta del proxy, vuelve atrás si falla (`:511`) y avisa a la flota (`:565`). Lo sirve `GET /api/terreno/version` (`routes/api.php:76`) y la descarga firmada o con sesión (`:93`, `:102`). **No tiene canales**: publica a todos a la vez.
  - **Catálogo de Dispositivos.** Solo por el panel: acción «subir» con `FileUpload` (`ListVersionesDeAplicacion.php:28-49`). `PublicadorDeVersiones::publicar()` repite la reja (paquete, huella del certificado, no depurable, `versionCode` creciente) y deja la versión en **piloto**; `promover()` exige otra persona si `catalogo-cuatro-ojos` está encendido (nace encendido, `config/features.php:37`) y ambos pasos quedan en la bitácora. No existe comando ni API de publicación.
- **[V]** El APK se compila apuntando al catálogo (`CATALOGO_TERRENO = https://dispositivos.municipalidadgraneros.cl`, variable del repo). La app pregunta primero al catálogo y cae al servidor propio si no está inscrita o el catálogo no responde (`resources/app-terreno/catalogo.ts:256-285`).
- **[V]** La app ya avisa e instala: consulta al abrir y cada 6 h (`ui/useActualizacion.ts:7`, `:37`), recibe el aviso en vivo (`terreno:avisar-actualizacion`), muestra `AvisoDeActualizacion`, y `ActualizadorPlugin.java` descarga, comprueba el SHA-256 antes de entregar a Android (`:252-271`) y pide instalación sin confirmación en Android 12+ (`:290-292`; permiso en `AndroidManifest.xml:134`).
- **[V]** Forzar ya existe: `ExigirVersionMinimaDeTerreno` responde 426 bajo `despacho.terreno_version_minima` (`config/despacho.php:109`), exime al pánico (`:29`), la app bloquea con un diálogo y **conserva la cola** (`reintentos.js:57`). El mínimo es una variable de entorno: subirlo es editar y redesplegar **[I]**.
- **[V]** Dispositivos **no es un MDM**: no hay modo propietario del dispositivo ni política de equipo en ninguno de los dos repos. No puede instalar con la app cerrada ni hacer la primera instalación.
- **[V]** `apk-firmado` y `produccion` existen en GitHub **sin ninguna regla de protección** (API de environments, hoy). El propio `apk.yml:68-80` advierte que sin revisor «la reja no existe»: cualquiera con permiso de push que empuje una etiqueta `v*` obtiene un APK firmado.
- **[V]** Síntoma del paso manual: producción ofrece la **1.3.5** en `/api/terreno/version`; la release **v1.3.6** tiene su APK desde el 6-nov; la última sincronización fue el 30-oct. **[I]** Puede ser deliberado (flota retenida en 1.3.5), pero nada lo registra.

### Propuesta mínima

**1. Publicar en un solo paso, auditable, sin subir archivos por VPN**

- Comando nuevo en Dispositivos, `catalogo:publicar {paquete} {archivo} --sha256=`, que llama al mismo `PublicadorDeVersiones::publicar()`. Misma reja, misma bitácora, entra **siempre en piloto**. El autor es un usuario de servicio «publicación automática», que por la regla de cuatro ojos nunca puede promover.
- Workflow nuevo en Dispositivos (`publicar-apk.yml`), en el runner de su isla: recibe la etiqueta, baja el APK y el `.sha256` de la release de Seguridad con un token de solo lectura de ese repo, compara la huella y ejecuta el comando dentro del contenedor. Lo dispara el último job de `apk.yml`.
- **Piloto → estable sigue siendo humano**: una segunda persona promueve en el panel. Es el control que ya existe y no depende del plan de GitHub.
- El canal propio de Seguridad pasa a **seguir a estable**: al promover, Dispositivos deja un evento; un paso programado de la isla de Seguridad ejecuta la sincronización para esa versión. Alternativa más barata: quien promueve dispara `sincronizar-apk-vps.yml` con un clic (queda un paso manual, pero ya no se sube nada).
- Resultado auditable de punta a punta: etiqueta → corrida de `apk.yml` → huella → fila en piloto (bitácora) → promoción (bitácora, otra persona) → sincronización (corrida).

**2. Que la app avise e instale**: ya está. Faltan tres cosas chicas:

- Consultar también **al abrir turno y al volver del segundo plano**, no solo cada 6 h **[I]** (hoy se ve el intervalo y la consulta inicial).
- **Saber qué versión tiene cada teléfono.** La app ya manda `X-Terreno-Version` en cada petición; falta guardarla por token y mostrarla en el panel. Sin eso, subir el mínimo es a ciegas.
- Empujar con la app cerrada exige un MDM real (propietario del dispositivo, reinstalando de fábrica los teléfonos municipales). No lo recomiendo ahora: el aviso en vivo más la instalación sin confirmación cubre los teléfonos que abren turno.

**3. Forzar la actualización ante un defecto grave**

- Mover el mínimo de la variable de entorno a un ajuste del panel, con dos personas y bitácora. Antes de aplicar, la pantalla muestra **cuántos teléfonos activos quedarían bloqueados** y se niega durante un cambio de turno.
- Runbook de emergencia: publicar → piloto → estable → subir mínimo. El pánico sigue pasando y la cola no se pierde.
- Volver atrás no existe (Android no instala un `versionCode` menor): siempre se corrige hacia adelante.

### Riesgos de seguridad

| Riesgo | Estado | Mitigación |
|---|---|---|
| Firmar sin aprobación | **[V]** `apk-firmado` sin revisor | Revisores obligatorios. **[I]** En repos privados de una cuenta personal puede exigir plan de pago: comprobarlo; si no se puede, restringir quién crea etiquetas `v*` (regla de etiquetas) |
| Publicar un APK ajeno o alterado | **[V]** Cubierto tres veces: huella del certificado en el catálogo, SHA-256 en el plugin, y Android rechaza otra firma sobre la app instalada | Mantener; el comando nuevo no puede saltarse `PublicadorDeVersiones` |
| Runner de producción ejecuta lo que traiga la rama | **[V]** `produccion` sin revisor | Revisor o, al menos, limitar el environment a `main` y a etiquetas |
| Token que cruza repos | Nuevo | Solo lectura de releases de un repo; vive en el repo de secretos de la isla |
| Pérdida del keystore | **[I]** respaldo no comprobado | Verificar que existe copia fuera de GitHub; sin ella no hay más actualizaciones, solo reinstalar |
| Forzar por error deja la flota fuera | Diseño | Dos personas, conteo previo, pánico exento |

### Etapas y esfuerzo

| Etapa | Contenido | Esfuerzo |
|---|---|---|
| B1 | Revisores en los dos environments (o regla de etiquetas); verificar respaldo del keystore | Medio día, sin código |
| B2 | `catalogo:publicar` + `publicar-apk.yml` + disparo desde `apk.yml` | 2 días |
| B3 | Canal propio sigue a estable | 1-2 días |
| B4 | Versión por teléfono en el panel + mínimo desde el panel con dos personas | 2-3 días |

---

## C. Monitoreo y alertas

### Estado real

- **[V]** Spatie Health corre **cada minuto** (`routes/console.php:262`) con 12 revisiones (`AppServiceProvider.php:940-984`): base, Redis, caché, disco (80 % / 90 %), Horizon, planificador, modo depuración, migraciones, OSRM, transcriptor y visión.
- **[V]** Avisa **solo por correo**, con un tope de un aviso por hora (`config/health.php:43-63`). El destinatario es una variable de entorno; **no verifiqué** que esté puesta ni que el correo llegue.
- **[V]** La página `SaludDelSistema` del panel muestra base, entrega de avisos, tareas, `failed_jobs` de 24 h (`:181`), correo, memoria y disco. Hay que abrirla. Su revisión de «Tiempo real» solo mira que esté **configurado** (`:210-233`), no que Reverb responda.
- **[V]** `avisos:sin-senal` cada 5 min avisa **a la sala** cuando un móvil en turno lleva 20 min sin reportar (`routes/console.php:235`, `config/avisos.php:83`). No hay vista técnica («varios móviles callados a la vez»).
- **[V]** Respaldos: `backup:monitor` 08:30 por correo; en el host, `respaldo-graneros`, `verificar-respaldos` (09:00) e `informe-respaldos` (08:00, correo). Respaldo de hoy presente (03:23).
- **[V]** `/usr/local/sbin/latido.sh` (latido hacia un vigilante externo) existe, pero **no aparece en ningún timer ni cron** del host.
- **[V]** Caddy escribe un log de acceso JSON por sitio (`/var/log/caddy/seguridad.log`, con estado y ruta). Nada lo lee para alertar.
- **[V]** Hoy en ese log: **354** respuestas 429 en `/api/patrullero/ubicacion`, 3 en `turno` y 3 en `turno/cerrar` (360), y un 500 en `/app/.env` (un sondeo que debería dar 404: revisar aparte).
- **[V]** En la app no hay contador de 429: el único código que los toca arma la respuesta (`AppServiceProvider.php:550`, `bootstrap/app.php:497-591`).
- **[V]** `avisar-telegram` vive en el Xeon (`~/.local/bin`), con el bot personal de César. En el VPS no hay Telegram.

### Diseño mínimo: tres vigías, un solo avisador

| Señal | Dónde se calcula | Umbral inicial |
|---|---|---|
| 429 por ruta | **Host**: timer cada minuto que lee lo nuevo del log de Caddy y agrupa por ruta normalizada | ≥ 20 en 5 min en cualquier ruta; **1 solo** en `turno/cerrar` o `panico` |
| 5xx por ruta, 502/503 | Host, mismo lector | ≥ 5 en 5 min, o ≥ 2 % de las peticiones |
| Móviles callados a la vez | App (revisión nueva de Health) | ≥ 2 móviles en turno abierto sin reportar ≥ 5 min **a la vez** (apunta al servidor, no a una patrulla) |
| Cola atascada / trabajos fallidos | App: revisión de Horizon existente + revisión nueva | Espera > 60 s en la cola por defecto; cualquier `failed_jobs` nuevo en 15 min |
| Reverb caído | App: revisión nueva que **pregunta** a Reverb por su API | 2 fallos seguidos |
| OSRM, visión, transcriptor | App: ya existen | Como hoy, pero enrutadas al avisador |
| Disco | App: ya existe; host: `proyeccion-espacio.sh` | 80 % aviso, 90 % falla |
| Certificado | **Fuera** (Xeon), sondeo cada hora | Menos de 14 días |
| Respaldo no hecho | Host: `verificar-respaldos` ya lo sabe | Sin respaldo de hoy a las 09:00 |
| Sitio o VPS caído | **Fuera** (Xeon cada 2 min a `/up`) y activar `latido.sh` | 2 fallos seguidos |

- **Por qué dos lugares.** El log de Caddy ve lo que la app no puede ver de sí misma (Octane caído, 502, el 429 que hoy nadie contó) y sirve igual para las demás islas. La app sabe lo que Caddy no (móviles, colas, Reverb). El sondeo externo es el único que detecta «no hay servidor».
- **A dónde avisa.**
  - **Sala** (panel): una franja para supervisores cuando algo que afecta la operación está en falla, con el patrón que ya existe (`AvisoDeColaCaidaTest`). Texto operativo: «La central está rechazando posiciones de las patrullas».
  - **Telegram técnico**: solo estado, nombre de la revisión, ruta normalizada y conteos. Ejemplo: `seguridad: 429 en patrullero/ubicacion, 354 en 5 min (ABIERTA)`. **Nunca** patente, nombre, usuario, IP, coordenadas ni cuerpo de respuesta. El lector del host descarta esos campos antes de agregar.
- **Cómo se evita el ruido.**
  - Dos ventanas seguidas sobre el umbral antes de avisar.
  - Un mensaje al abrir, uno al cerrar, y un recordatorio por hora mientras siga abierta.
  - Silencio de 10 minutos durante un despliegue (marca que deja el workflow de despliegue).
  - Varias revisiones caídas a la vez se agrupan en un mensaje.
  - Un aviso de prueba semanal para saber que el canal sigue vivo.
  - Umbrales en configuración, revisados a las dos semanas con los datos reales.

### Etapas y esfuerzo

| Etapa | Contenido | Esfuerzo |
|---|---|---|
| C1 | Lector del log de Caddy (429 y 5xx) + avisador + sondeo externo de `/up` y certificado + activar el latido | 1-2 días (scripts de host con sus pruebas) |
| C2 | Revisiones nuevas en la app (Reverb real, móviles callados, trabajos fallidos) y canal de Health hacia el avisador | 2 días |
| C3 | Franja en la sala y ajuste de umbrales | 1 día + revisión a 2 semanas |

C1 sola habría avisado lo de hoy en menos de diez minutos, sin tocar la app.

---

## D. Indicador honesto y cifrado de la evidencia pendiente

### Estado real: qué dice la app cuando no puede enviar

- **[V]** Chip de la cabecera, tres estados (`resources/app-terreno/estado-conexion.js:27-43`): «Sin señal» (rojo), «La central no responde» (ámbar, solo ante fallo de red o tiempo agotado) y «En línea» (verde). **Un 429, un 5xx, un 426 o un 401 caen en «En línea»**: para el chip, que el servidor conteste cualquier cosa es estar en línea.
- **[V]** Tarjeta de la cola (`ui/ColaPendiente.tsx:10-38`): sin red, «N acciones esperando señal · Se envían solas cuando vuelva la señal». Con red, «Enviando N acciones pendientes» o «Enviando recorrido pendiente» (corregido hoy en `11f6597f`). Con red dice «Enviando» **aunque el servidor esté limitando o caído y no esté saliendo nada**.
- **[V]** Al vaciar: «Se enviaron N acciones que estaban esperando señal» (`turno.ts:4172`), sea cual sea la causa de la espera.
- **[V]** Ante un 429 en una acción manual: «La central está recibiendo tu recorrido pendiente. Reintentando en N s.» (`mensajes-de-error.js:187-198`). Es el único texto que distingue el caso.
- **[V]** La cola solo muestra un número. El desglose por tipo no existe, aunque el store ya tiene las rutas encoladas (`turno.ts:1326`).

### Propuesta: un motivo de espera y un desglose

Una función pura nueva (como `estado-conexion.js`, probada sola) que recibe la red del sistema y **cómo terminó la última petición** (tipo, estado HTTP, espera pedida) y devuelve uno de seis motivos. El chip y la tarjeta salen de la misma función, como ya hace `senal-en-pantalla.ts`.

| Motivo | Cuándo | Chip | Tarjeta de la cola |
|---|---|---|---|
| Sin señal | El teléfono no tiene red | Rojo «Sin señal» | «Guardado en el teléfono. Sale solo cuando vuelva la señal.» |
| Central no responde | Hay red; fallo de red o tiempo agotado | Ámbar «La central no responde» | «Guardado. Se reintenta solo; si es urgente, avisa por radio.» |
| Central ocupada | 429 | Ámbar «Central ocupada» | «La central pidió esperar. Reintenta en N s.» (cuenta regresiva) |
| Falla en la central | 5xx | Ámbar «Falla en la central» | «Guardado. Se reintenta solo.» |
| Sesión vencida | 401 | Rojo «Sesión vencida» | «Vuelve a ingresar para enviar lo pendiente.» |
| App desactualizada | 426 | Rojo «Actualiza la app» | «Lo pendiente sale después de actualizar. El pánico funciona igual.» |

- **Desglose**: «2 acciones · 1 foto · 3 audios · 180 puntos de recorrido», y la antigüedad de lo más viejo («desde hace 12 min»). Sale de las rutas encoladas y de la cola de audio.
- **«Enviando» solo cuando de verdad sale algo**: se muestra mientras la última petición del vaciado terminó bien.
- Cada estado lleva texto e ícono, no solo color. Va en la región `status` que ya existe.

### Cifrado en reposo: estado real

- **[V]** Audio: cifrado AES-256-GCM con una clave del Android Keystore **por sesión**, en almacenamiento interno; al salir se destruye primero la clave (`TramosCifrados.java:1-54`, `:263`). Excepción decidida: custodia de 24 h si quedaron tramos sin subir (`custodia-de-audio.ts:1-16`).
- **[V]** Fotos: viajan **en base64 dentro de `terreno.cola`**, en Preferences (`api.js:15`, `:534`): texto en claro, protegido solo por el aislamiento de la app, el cifrado del teléfono y `allowBackup="false"` (`AndroidManifest.xml:24`).
- **[V]** El plan `evidencia-sin-senal` agrega dos almacenes más de fotos en Preferences (`terreno.foto-por-enviar`, `terreno.evidencia-retenida`; decisiones 4 y 6), borrados al salir. Deja más fotos en claro que hoy, durante el turno.
- **[V]** El token de sesión también vive en claro en Preferences (`api.js:13`, `:149`); el del catálogo ya va cifrado con Keystore (`TokenDelCatalogo.java`).

### Propuesta: una bóveda de evidencia con la misma clave por sesión

- Generalizar el plugin del audio a «evidencia»: la foto se escribe cifrada en un archivo interno y **la cola guarda solo una referencia**. Al enviar, el plugin descifra en memoria.
- La clave nace al ingresar y se destruye en `salir()` (cierre de turno, botón «Salir» y 401), antes de borrar los archivos. Se mantiene la decisión vigente: la foto pendiente no sobrevive al cierre de sesión.
- Efecto lateral bueno: la cola deja de reescribir megabytes de base64 en cada acción **[I]**.
- De paso, mover el token de sesión a Keystore con el patrón que ya existe.

**Costo**: 3-5 días (Java nativo, puente, migración de la cola en vuelo, pruebas en emulador). Exige APK nuevo.

**Límites, sin adornos**

- No protege con el teléfono desbloqueado y la sesión abierta: la clave se usa sin pedir huella, porque tiene que cifrar con la pantalla apagada.
- No protege contra un teléfono con root y la app viva.
- Si el Keystore pierde la clave (pasa en algunas actualizaciones de fabricante), lo pendiente es irrecuperable. Es el mismo riesgo que ya se aceptó para el audio.
- No sustituye a revocar el token desde el panel cuando un teléfono se pierde.
- Lo ya enviado está en el servidor y lo que el patrullero guarde con otra app queda fuera.

### Etapas y esfuerzo

| Etapa | Contenido | Esfuerzo |
|---|---|---|
| D1 | Motivo de espera + desglose + textos (solo JS, con tabla de pruebas) | 1-2 días |
| D2 | Bóveda de evidencia para fotos + token en Keystore | 3-5 días, APK nuevo |

---

## Orden recomendado

1. **Cerrar los dos planes en cola** (`rastro-seguimiento`, `evidencia-sin-senal`). Son los arreglos de fondo de hoy.
2. **C1** (lector de Caddy, avisador, sondeo externo). Lo más barato, no depende de ningún teléfono, y es lo único que hoy habría avisado antes que el usuario.
3. **A1** (arnés + escenarios 1, 3 y 7). Tiene que existir antes de etiquetar el APK que lleva los dos planes; si no, se repite la prueba en producción.
4. **B1 y B2** (revisores; publicación automática a piloto). Ese APK ya sale sin subir archivos por VPN. B1 es medio día y cierra el riesgo más serio del bloque.
5. **D1** (indicador honesto). Solo JS: conviene que viaje en el mismo APK.
6. **A2, C2, B3, B4.** Completar escenarios, revisiones dentro de la app, canal propio siguiendo a estable, mínimo desde el panel.
7. **D2** (cifrado de fotos). Al final: es lo más caro, exige APK y nativo, y el riesgo que cubre (teléfono perdido con fotos pendientes) es menos frecuente que perder evidencia, que es lo que arreglan los pasos 1 a 5.

## Decisiones del dueño

1. **¿Dónde vive la aprobación de la segunda persona para publicar la app?**
   (a) Revisores obligatorios en los environments de GitHub · (b) la promoción piloto → estable en el panel de Dispositivos, que ya exige otra persona · (c) ambas.
   **Recomiendo (c)**: (b) como control del producto y (a) para proteger la firma. Si el plan de GitHub no permite (a), regla sobre las etiquetas `v*`.
2. **¿Una sola fuente de verdad para la versión vigente?**
   (a) El catálogo de Dispositivos manda y el canal propio de Seguridad sigue a «estable» · (b) seguir con los dos canales independientes.
   **Recomiendo (a)**: hoy pueden ofrecer versiones distintas y el canal propio no tiene piloto.
3. **¿Por dónde llegan las alertas técnicas?**
   (a) Un bot y grupo de Telegram propios de la Municipalidad, con la credencial en el repo de secretos municipal · (b) el bot personal que ya usa el CI · (c) solo correo.
   **Recomiendo (a)**: separa entidades y permite sumar a otra persona del equipo. Solo estados y conteos en cualquier caso.
4. **¿Quién puede forzar una actualización y cuándo?**
   (a) Desde el panel, con dos personas, conteo de teléfonos afectados y bloqueo en cambio de turno · (b) como hoy, variable de entorno y redespliegue.
   **Recomiendo (a)**, con el pánico siempre exento.
5. **¿Qué pasa con las fotos pendientes al cerrar sesión, una vez cifradas?**
   (a) Se destruyen con la clave, como hoy · (b) custodia de 24 h como el audio, para no perder evidencia.
   **Recomiendo (a) ahora**; (b) cambia cuánto tiempo quedan imágenes de terceros en un teléfono que rota de manos y conviene que lo vea Jurídica antes.
