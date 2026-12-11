# PWA del vecino: seguimiento, avisos con sonido, llegada de la patrulla y cierre con doble check

- **Estado:** DECISIONES CERRADAS por César el 2026-09-24 (§9). Plan:
  `docs/superpowers/plans/2026-09-24-pwa-del-vecino-v1.md`. Ninguna pantalla React se escribe en el
  repo sin pasar antes por el flujo v0 y el OK de César (§1.3); la librería de Web Push es una
  dependencia nueva y también espera su OK (§4.1).
- **Fecha:** 2026-09-24
- **Repo:** `seguridad-nivelar` (sistema de Seguridad Pública, Municipalidad de Graneros).
- **Origen:** backlog `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md`, ítems 7,
  8, 11 y 13, secciones «PWA del vecino» y «Territorio, identidad y fotos del vecino».
- **Lo que pidió César, con sus palabras:**
  - «la pwa sería suficiente para el vecino con alertas, sonido, ubicación y ver la patrulla en
    vivo acercándose»;
  - «que se muestre alerta visual y sonido cuando una persona apriete el botón de pánico que
    necesita ayuda»;
  - que el vecino confirme si se resolvió, califique y felicite a la(s) patrulla(s) («doble
    check»);
  - sólo incidentes dentro de la comuna de Graneros;
  - «validar que sea una persona con un rut válido»;
  - PWA y no APK, porque no hay licencia de tienda para publicar una app ciudadana.

> Este spec **no sigue al pie de la letra** dos de esas frases, y lo dice de frente: «ver la
> patrulla en vivo» (§3) y «validar que sea una persona» (§2.3). En los dos casos lo que se hace
> es lo que ya quedó decidido en este proyecto por seguridad del funcionario y por la Ley 21.719, y
> César lo confirmó el 2026-09-24 (§9, decisiones 1 y 3).

---

## 1. Objetivo y alcance

### 1.1 Objetivo

Que el vecino que hizo un aviso pueda, desde su teléfono y **sin crear una cuenta**:

1. instalar una app liviana (PWA) sin pasar por una tienda;
2. ver en qué va su aviso, contado en lenguaje de vecino (`EstadoParaElVecino`);
3. saber **cuándo** llega la patrulla (rango de minutos), nunca **dónde** está;
4. recibir un aviso (notificación y, con la app abierta, sonido) cuando su caso cambia;
5. al cerrarse el caso, confirmar si se resolvió, calificar la atención y felicitar a la patrulla;
6. hacer una denuncia nueva desde la misma app, con el mismo formulario y las mismas reglas que
   `/denuncia`.

### 1.2 Qué SÍ entra en la v1 y qué NO

| Entra en la v1 | Queda fuera de la v1 |
|---|---|
| PWA instalable en `/vecino/` (manifiesto + service worker propio, scope aislado) | Botón de ayuda/pánico ciudadano: **v2** con enrolamiento, evaluación de impacto y protocolo de la central (§5, decisión 2) |
| «Mis avisos en este teléfono»: vincular un aviso con folio + RUT, o automáticamente al denunciar desde la PWA | ClaveÚnica: **no en la v1**; el convenio se tramita en paralelo y sólo será requisito del botón de ayuda (§2.4, decisión 1) |
| Estado del aviso + llegada estimada en rango de 5 min, **sin mapa** | Cualquier posición del móvil, en mapa o en texto, y el móvil en vivo: **nunca** (§3, decisión 3) |
| Web Push autohospedado con VAPID, payload cifrado y mínimo | Tramos de distancia (≥ 500 m): candidato **v2** (§3.3) |
| Sonido dentro de la página mientras está abierta, tras un toque del vecino | Alertas por sector (cortes, operativos), suscripción por zona |
| Respaldo por correo (el de F4-52, con su consentimiento) y por `/consultar` | Fotos del vecino en la denuncia (feature aparte, ver backlog) |
| Enlace mágico al correo para recuperar «mis avisos» en otro teléfono | Cuenta de vecino con contraseña: **no** (decisión 4) |
| Confirmación de cierre + calificación + felicitación, con moderación y destino Jefatura | Publicar felicitaciones en cualquier lugar (sitio, landing): **no en la v1** (decisión 8) |
| Indicador agregado de satisfacción para Jefatura | Usar las calificaciones para evaluar funcionarios: **no** sin Jurídica (decisión 7) |
| Denuncia desde la PWA reutilizando componente, Form Request y limitador de `/denuncia` | Denuncia anónima sin RUT (backlog, «Web del vecino») |
| Sección «Instala la app del vecino» en la landing Blade `/` | Criollo haitiano: **v2**, con traducción humana, sólo si la Municipalidad lo pide (decisión 5) |
| Interruptor Pennant `pwa-del-vecino` (nace apagado) y worker con desinstalación preparada desde el día 1 | Tiempo real por WebSocket (Reverb) hacia el vecino |
| Español en lectura fácil | Confirmación del cierre por el operador en la sala («check 2», ítem 11): va en el plan de la sala, no en éste (§6.1) |

### 1.3 Arquitectura obligatoria del ecosistema

- **Landing pública para SEO: Blade.** La portada `/` (módulo `sitio`, sin sesión, cacheable) gana
  una sección que explica la PWA y enlaza a `/vecino/`. No lleva React ni registra el worker.
- **App pública: Inertia + React + TypeScript** (`resources/js/vecino/**`, o una carpeta hermana de
  `resources/js/publico/**` que compila en su propia entrada de Vite). Manda la skill
  `inertia-react-design`.
  - Eloquent **nunca** llega a `Inertia::render`: todo pasa por Data classes en `app/Data/Vecino/*`
    (por ejemplo `MisAvisosData`, `AvisoDelVecinoData`, `ConfirmacionDeCierreData`,
    `ConfiguracionDePushData`). El candado `PropsDeLaConsolaSonDataTest` se extiende a esa carpeta.
  - Los tipos TS **no se escriben a mano**: `npm run types:generate` / `npm run types:check`, y
    `TiposGeneradosAlDiaTest` los cubre.
  - Middleware propio `HandleInertiaRequestsVecino` que comparte lo mismo que
    `HandleInertiaRequestsPublico` (`errors`, `app.nombre`, `flash`) **y nada más**. Ni `auth`, ni
    `ziggy`, ni el token de dispositivo (§2.2). Es otro middleware, no un `if` en uno compartido, por
    la misma razón que ya dejó escrita la Fase 2.
  - El candado `InertiaVaSoloDondeCorrespondeTest` pasa de dos a tres superficies enumeradas:
    `/consola`, la denuncia y `/vecino`.
  - Sin `ziggy-js` en el bundle; las URLs llegan como props calculadas con `route()`.
- **Cada pantalla nueva pasa por el flujo v0** (skill `v0-a-inertia`): generar en v0 con las
  restricciones del ecosistema (TS estricto, Tailwind con tokens, sin hex, WCAG 2.2 AA, sin
  librerías nuevas) → **PARAR y mostrar a César** preview, qué se reutiliza, qué se descarta y qué
  dependencias pide → con su OK, adaptar. Pantallas de la v1 que pasan por v0: inicio de la PWA
  (con las instrucciones de instalación en iOS), «Mis avisos», detalle de un aviso, vincular un
  aviso, pedir y abrir el enlace mágico, ajustes de avisos (push/sonido/olvidar este teléfono),
  confirmar el cierre y calificar. La denuncia **no** pasa por v0: se reutiliza la pantalla que ya
  existe. **«Sin conexión» tampoco**: tiene que dibujarse sin red, sin sesión y sin JavaScript
  (§7.3), así que no puede ser una visita de Inertia; es una página Blade estática, sin datos, con
  su CSS en línea, y la precachea el worker.
- **Los paneles privados siguen en Filament**: la bandeja de moderación de calificaciones y
  felicitaciones (§6) es un recurso Filament para Jefatura, no una pantalla React.

### 1.4 Qué no se toca

- `public/sw.js` (la lápida de la PWA de terreno). Ni su nombre, ni su scope, ni su contenido
  (decisión 6: la lápida no se toca; §7.2).
- `/consultar` en Blade: sigue siendo el camino sin instalar nada y sin JavaScript. La PWA es una
  capa más cómoda sobre el mismo servidor, no su reemplazo.
- `EstadoParaElVecino` y `LlegadaParaElVecino`: son **la única redacción pública**. La PWA, el
  correo y `/consultar` dicen exactamente lo mismo porque llaman a lo mismo.
- La sala: no cambia en la v1. Sólo cambiará con la ayuda ciudadana de la v2 (§5.5).

---

## 2. Identidad del vecino, sin cuenta obligatoria

### 2.1 Lo que ya existe y por qué alcanza como base

`ConsultaDeFolioController` ya resolvió el problema difícil: el folio es **correlativo y
predecible** (`2026-000118`, `000119`…) y el RUT **no es secreto** (va impreso en la cédula y en el
QR). Por eso se exige el RUT **completo**, todos los fallos responden lo mismo y el limitador
`consulta-folio` es estrecho (10/min por IP). La PWA no inventa otra credencial para *encontrar* el
aviso: usa esa, una vez, y la cambia por algo mejor para *seguirlo*.

### 2.2 El token de dispositivo (la propuesta de la v1)

1. **Vincular un aviso** (una vez por aviso y por teléfono): folio + RUT completo por el mismo
   `buscarAviso()` de `/consultar`, mismo limitador, misma respuesta idéntica ante cualquier fallo.
   Si la denuncia se hizo **desde la PWA**, el aviso se vincula solo al recibir el folio.
2. Al vincular, el servidor emite (o reutiliza) un **token de dispositivo**: 256 bits aleatorios,
   guardado **sólo como hash** (HMAC-SHA256, como `ip_hash`), asociado a una tabla
   `vecino_dispositivos` y a la relación dispositivo ↔ incidente.
3. El token viaja en una **cookie propia**, `HttpOnly`, `Secure`, `SameSite=Strict`,
   `Path=/vecino`, con vencimiento de 90 días renovable por uso. **No es la sesión de Laravel**
   (su cookie es `Path=/` y es la del funcionario en un equipo compartido de la central) y **no va
   en `localStorage`/IndexedDB** (lo leería cualquier script del origen, incluida una extensión o un
   XSS en otra superficie del mismo dominio).
4. «Mis avisos» lista los incidentes vinculados a ese token. Los datos de cada uno son los de
   `/consultar` y nada más (§8.3).
5. **«Olvidar este teléfono»**: borra el dispositivo en el servidor (y con él, en cascada, sus
   vínculos y su suscripción push), vence la cookie, y el cliente purga **sus** cachés
   (`vecino-*`), da de baja la suscripción en el navegador y desregistra **su** worker.
   **No se usa `Clear-Site-Data`**: la cabecera no se puede acotar a una ruta; es por origen, así que
   `"storage"` borraría también lo que guarda la consola del operador y los registros de worker de
   todo el sitio en un navegador compartido. La purga dirigida en cliente cubre además a Safari, que
   ignora la cabecera (lección de `incidente_sw_cachea_autenticado`).

Lo que eso cubre: el folio deja de ser la llave. Quien adivine un folio no llega a nada sin el RUT
completo, y el seguimiento diario no vuelve a pedir el RUT ni lo guarda en el teléfono.

### 2.3 «Validar que sea una persona con un RUT válido»: lo que se puede y lo que no

- **Se puede, y ya se hace:** que el RUT sea **válido** (dígito verificador, regla `RutValido`) y
  que sea el mismo con el que se hizo la denuncia.
- **No se puede sin un tercero:** que el RUT sea **de quien escribe**. Un RUT válido se copia de
  cualquier boleta. Ninguna validación local (módulo 11, formato, lista negra) prueba identidad.
  Lo único que lo prueba en Chile, para un sistema del Estado, es **ClaveÚnica** (§2.4).
- **No se valida la residencia** (ya decidido en el backlog, «Territorio»): se valida el **lugar del
  hecho** con `LimiteComunal`, no el de quien avisa. Un visitante o quien avisa por un familiar debe
  poder hacerlo; el GPS no prueba residencia, se falsifica, y pedirlo sin necesidad choca con la
  minimización.

### 2.4 ClaveÚnica — CERRADA: no en la v1 (decisión 1)

ClaveÚnica es el proveedor de identidad del Estado (OpenID Connect). Para usarlo, la Municipalidad
necesita un **convenio/habilitación con la División de Gobierno Digital** (credenciales de cliente
por institución, URLs de retorno registradas). Este spec no afirma plazos ni requisitos del
trámite: hay que consultarlos con Gobierno Digital.

| A favor | En contra |
|---|---|
| Prueba que el RUT es de quien escribe: responde exactamente lo que César pidió | Depende de un convenio y de un servicio externo; si ClaveÚnica cae, la PWA no puede exigirla |
| Sube el costo de una falsa alarma: habría identidad verificada detrás | Excluye a quien no tiene ClaveÚnica: parte de los adultos mayores, extranjeros sin RUN definitivo, personas sin correo o sin haberla activado |
| Mismo proveedor que otros trámites del Estado: el vecino ya lo conoce | Fricción en el peor momento: en una emergencia nadie recuerda su clave |
| Evita inventar un sistema de cuentas propio | Devuelve más datos de los necesarios (nombre completo además del RUN): minimización (Ley 21.719) obliga a descartar lo que no se usa |
| | El redirect OIDC dentro de una PWA instalada en iOS abre fuera del modo standalone y puede perder el hilo; hay que probarlo en teléfono real |

**Decisión (César, 2026-09-24):** **no** se exige ni se ofrece en la v1. El seguimiento de un
aviso ya propio no la necesita (folio + RUT completo + token de dispositivo bastan para lo que se
muestra, que es poco). El trámite del convenio se inicia **en paralelo**, porque es una de las dos
piezas que habilitan el botón de ayuda de la v2 (§5): ahí ClaveÚnica (o un enrolamiento
presencial) es **requisito para activar ese botón**, nunca para seguir un aviso. La v1 no escribe
código de OIDC.

**Consecuencia técnica del enlace mágico (§2.5).** El correo del denunciante se guarda cifrado con
vector aleatorio (`EncryptedSeguro`), así que no se puede buscar por SQL. Para encontrar los avisos
de un correo sin descifrar la tabla entera se agrega un **índice ciego**:
`incidentes.reportante_correo_indice = HMAC-SHA256(correo normalizado, app.key)`, que se escribe
junto al correo, se borra junto al correo (anonimización y supresión) y nunca sale del servidor.

### 2.5 Enlace mágico para otro teléfono

Sólo para quien dio su correo con la casilla de consentimiento de F4-52 (decisión 8 de
`docs/privacidad/decisiones-del-municipio.md`). Nunca se pide el correo sólo para esto.

- Token de un solo uso, 256 bits, guardado como hash, **vence a los 15 minutos**, se invalida al
  usarse y al emitir otro.
- **El GET no consume el enlace.** Los filtros de correo corporativos y los antivirus abren los
  enlaces para escanearlos; si el GET vinculara el teléfono, el escáner se quedaría con el acceso.
  El GET muestra un botón «Abrir mis avisos en este teléfono» y el **POST** (con CSRF) lo consume.
- El pedido del enlace responde siempre lo mismo («Si el correo está asociado a un aviso, te
  llegará un enlace»), con limitador propio por IP y por correo.
- El correo **no** lleva folio, tipo de incidente ni dirección: sólo el enlace y el aviso de que
  vence.

---

## 3. «Ver la patrulla acercándose»

### 3.1 La recomendación

**Nunca la posición exacta ni en vivo del móvil, ni su código, patente, número de móvil o quién va
adentro.** Lo que el vecino ve:

1. **El estado** (`EstadoParaElVecino::estado()`): «Una patrulla va en camino», «Una patrulla está
   en el lugar».
2. **La llegada estimada en rango** (`LlegadaParaElVecino::texto()` sobre
   `EstimadorDeLlegada::paraIncidente()`): «Llegada estimada: entre 5 y 10 min», con «(aproximado)»
   cuando la estimación no salió de OSRM. Sólo en `asignado`/`aceptado`, como ya filtra el
   estimador.
3. **Nada más en la v1, y sin mapa** (decisión 3, cerrada). Los tramos de distancia son
   candidatos para la v2 (§3.3). El móvil en vivo no se muestra **nunca**, ni en la v2.

Actualización: la PWA vuelve a pedir el estado **cada 30 s mientras la pestaña está visible**
(Page Visibility), que es el mismo TTL de la caché del estimador: pedir más seguido no da datos más
frescos, sólo carga. Los cambios de estado llegan además por push (§4). **No** se abre un canal de
Reverb hacia el público en la v1: un WebSocket público es superficie nueva (autorización por token
de dispositivo, conexiones abiertas de toda la comuna contra el mismo Reverb que usa la sala) a
cambio de ganar, como mucho, 30 segundos.

### 3.2 Por qué no la posición

- **Seguridad del funcionario.** Una posición en vivo le sirve a quien quiere **evitar** la
  patrulla (para terminar lo que está haciendo) o **esperarla** (una emboscada, o simplemente
  identificar el vehículo y a sus ocupantes). Basta una denuncia falsa para recibir, en tiempo
  real, dónde está un móvil municipal. El rango de minutos ya existe en `/consultar` y es el máximo
  que se le entrega hoy a un desconocido que acierta folio + RUT.
- **Ley 21.719.** La posición de un vehículo asignado a un turno es dato personal de los
  funcionarios que van en él (se asocia a personas identificables por turno). Publicarla a un
  tercero necesita base de licitud, y «le da tranquilidad al vecino» no es necesidad: el rango de
  minutos cumple la misma finalidad con mucho menos dato (minimización).
- **La tarea 6 ya lo dejó escrito** en `LlegadaParaElVecino`: consume `TurnoCercano` y nunca el
  turno, el vehículo ni la posición.

### 3.3 Tramos de distancia (candidato v2)

Si César quiere algo más que minutos: tramos gruesos, redondeados en el servidor y sin
dirección, por ejemplo «a más de 2 km», «entre 1 y 2 km», «a menos de 1 km». Reglas si se hace:

- se calculan desde la distancia de ruta del estimador (no línea recta), en el servidor;
- **nunca un tramo menor a 500 m** («llegando» se dice con el estado `en_sitio`, no con metros):
  un tramo muy fino alrededor de un punto conocido —el del propio aviso— ya es casi una posición;
- no más frecuentes que el TTL de 30 s;
- no se muestran si la estimación es en línea recta (no se sabría qué significa el número).

### 3.4 Un mapa — CERRADA: sin mapa (decisión 3)

César eligió la opción A el 2026-09-24. La tabla queda como registro de por qué:

| Opción | Qué se ve | Juicio |
|---|---|---|
| **A. Sin mapa (elegida)** | Texto: estado + rango | Cero riesgo; liviano (sin MapLibre en el bundle) |
| B. Mapa sólo con el punto del aviso y la línea roja de la comuna | Lo que el vecino ya marcó al denunciar | Aporta poco; suma ~200 KB de MapLibre en un teléfono viejo. Aceptable si se carga diferido |
| C. Mapa con el móvil «difuminado» (círculo grande, posición retrasada) | Una mancha que se acerca | **No recomendado.** Con varias muestras en el tiempo, un círculo que se mueve hacia un punto conocido se triangula; es la posición con pasos extra |
| D. Mapa con la posición en vivo | Lo literal de lo pedido | **No.** Ver §3.2 |

---

## 4. Notificaciones

### 4.1 Web Push autohospedado

- Protocolo estándar Web Push (RFC 8030) con **VAPID** (RFC 8292) y **payload cifrado**
  (RFC 8291, `aes128gcm`). El servidor que firma y envía es el nuestro; no hay un servicio de push
  contratado (OneSignal, Firebase SDK en la página, etc.).
- Librería PHP candidata: `minishlink/web-push`. **Hoy no está en `composer.json` ni en
  `composer.lock`** (verificado 2026-09-24): es una dependencia nueva y **espera el OK de César**
  (decisión D-1 del plan). Versión, licencia, dependencias transitivas y compatibilidad con PHP 8.5
  / Laravel 13 se verifican en Packagist antes de instalarla; este spec no las fija. Se audita
  como código de terceros. Todo el resto del servidor se construye contra una interfaz propia
  (`EmisorDePush`) y un emisor nulo, así que nada espera a esa decisión salvo el envío real.
- **Claves VAPID en `.env`** (la privada nunca en código, commits, logs ni `.env.example` con
  valor). La pública llega a la PWA como prop dentro de `ConfiguracionDePushData`.
- El envío es un **Job en cola** (`ShouldQueue`, Horizon), disparado por un listener de
  `IncidenteCambioEstado`. **No** dentro de la petición del operador: un push lento no puede frenar
  la sala.

### 4.2 El endpoint de push SÍ es un tercero

Web Push sin terceros **no existe**: la suscripción la entrega el navegador y apunta al servicio de
push de **su fabricante**, que es quien mantiene la conexión con el teléfono:

| Navegador | Servicio de push (tercero) |
|---|---|
| Chrome, Edge Android, Samsung Internet, la mayoría de los Chromium | Firebase Cloud Messaging (Google) |
| Firefox | Mozilla Push Service (autopush) |
| Safari macOS / iOS / iPadOS | Apple Push Notification service (Web Push de Apple) |
| Edge escritorio (Windows) | Windows Push Notification Services (Microsoft) |

**Qué ve ese tercero**, con payload cifrado:

- que el servidor municipal le mandó un mensaje a una suscripción concreta, a qué hora, con qué
  tamaño y TTL, y desde qué IP (la del VPS);
- ya sabía qué dispositivo corresponde a esa suscripción (es su servicio);
- **no ve el contenido**: el cifrado es de extremo a extremo entre nuestro servidor y el navegador.

**Qué se deduce:** «este teléfono tiene relación con el sistema de seguridad de la Municipalidad de
Graneros y recibió 3 mensajes el martes a las 23:40». Es metadato, no contenido, pero en un canal
de denuncias es un metadato sensible. Por eso:

1. **Payload siempre cifrado** y **mínimo**: un tipo y una versión (`{"t":"novedad","v":1}`), sin
   folio, tipo de incidente, dirección ni texto del caso. El texto visible de la notificación lo
   arma el service worker con frases fijas.
2. **TTL corto** (p. ej. 1 h) y cabecera `Urgency` acorde: un «tu aviso cambió» de ayer no sirve.
3. **Push es opcional y se explica** en el aviso de privacidad, nombrando que pasa por el servicio
   del fabricante del navegador. Quien no quiera, tiene correo o `/consultar`.
4. El `endpoint` de la suscripción se guarda cifrado (`EncryptedSeguro`): es un identificador
   estable del navegador.

### 4.3 La pantalla de bloqueo: lo que se ve sin desbloquear

Una notificación la lee cualquiera que tenga el teléfono cerca. En un sistema de seguridad eso
importa de verdad: «Tu denuncia por violencia intrafamiliar: patrulla en camino» en la pantalla
de bloqueo, con el agresor en la misma casa, es un riesgo físico. Regla fija:

- **Texto genérico siempre**: «Seguridad Municipal: tu aviso tiene novedades». Sin folio, sin tipo,
  sin dirección, sin minutos.
- El detalle se ve **sólo al abrir la PWA**, que lo pide al servidor con la cookie del dispositivo.
- Ícono neutro (escudo municipal), no una sirena.

### 4.4 Riesgo SSRF: la URL la manda el cliente

La suscripción trae un `endpoint` que el **navegador** escribe y el **servidor** va a llamar con un
POST. Es exactamente el patrón «el cliente decide a qué host se conecta el servidor» que las reglas
del ecosistema prohíben. Controles obligatorios:

- **Lista blanca de hosts** de servicios de push en configuración de servidor
  (`config/vecino.php`, por ejemplo `fcm.googleapis.com`, `updates.push.services.mozilla.com`,
  `web.push.apple.com`, `*.notify.windows.com`); se verifica cada host con la documentación de cada
  fabricante antes de fijarla. Cualquier otro host se rechaza al suscribir.
- Sólo `https`, sin credenciales en la URL, sin IP literal, sin puertos raros; **sin seguir
  redirecciones**; timeout corto.
- Si el servicio responde 404/410, la suscripción se borra. `pushsubscriptionchange` en el worker
  renueva la suscripción contra el endpoint de la PWA.

### 4.5 Permisos

- El permiso de notificaciones se pide **sólo tras un toque explícito** («Avisarme cuando cambie»),
  nunca al cargar. Chrome ya degrada los sitios que lo piden de entrada, y en iOS es obligatorio
  que salga de un gesto.
- Denegado no bloquea nada: la PWA sigue funcionando y ofrece el correo.
- La suscripción se asocia al **token de dispositivo**, no a un aviso: un solo permiso sirve para
  todos los avisos de ese teléfono.

### 4.6 Sonido: lo que el navegador deja y lo que no

- **Con la app cerrada** (push): el sonido lo pone el **sistema operativo**, según la
  configuración del teléfono para ese sitio/app. Un service worker no puede reproducir audio propio
  (no hay `Audio` ni `AudioContext` en el worker). Se puede pedir `silent: false`,
  `requireInteraction` y, en Android, `vibrate`; iOS ignora la vibración personalizada. No hay
  forma honesta de prometer «suena una sirena con el teléfono bloqueado».
- **Con la app abierta**: se puede reproducir un sonido propio, **pero sólo después de que el
  vecino haya tocado la página** (política de reproducción automática). El control «Activar
  sonido» desbloquea el `AudioContext` en ese gesto; desde ahí, un cambio de estado suena mientras
  la pestaña esté abierta.
- El sonido **nunca es el único canal**: cada cambio también se anuncia en texto (región
  `aria-live="polite"`) y visualmente (WCAG 1.3.3 / 1.4.1). Respeta un interruptor «Sin sonido» y
  `prefers-reduced-motion` para la animación que acompaña.

### 4.7 iOS / iPadOS

- Web Push en iOS sólo funciona si la PWA está **agregada a la pantalla de inicio** (iOS/iPadOS
  16.4 en adelante). En Safari sin instalar no hay push.
- iOS no tiene `beforeinstallprompt`: la PWA detecta Safari de iOS y muestra instrucciones
  («Compartir → Agregar a inicio»), accesibles y con capturas.
- Los navegadores de terceros en iOS usan WebKit: el comportamiento es el de Safari.
- Hay que verificarlo **en un iPhone real**; ni Playwright ni el emulador lo prueban.

### 4.8 Respaldo por correo

El correo de F4-52 (consentimiento explícito, mismo plazo de conservación que RUT y teléfono,
contenido mínimo) sigue siendo el respaldo para quien no instaló la PWA, está en iOS sin instalar
o negó el permiso. Push **no** reemplaza al correo: si hay suscripción activa y correo, se manda
push; el correo sale sólo en los hitos que ya envía hoy.

---

## 5. Botón de ayuda / pánico ciudadano — CERRADA: v2 (decisión 2)

> **Fuera de la v1.** César decidió el 2026-09-24 que va en la **v2**, con enrolamiento
> (presencial o ClaveÚnica), evaluación de impacto en protección de datos y protocolo escrito de la
> central, y que el sonido y la alerta visual suenan **sólo en la sala**, nunca en teléfonos de
> otros vecinos. Esta sección queda como insumo del spec de la v2; la v1 no escribe nada de ella
> (ni el tipo `ayuda_ciudadana`, ni la bandera en la Data de la sala, ni el botón oculto).

### 5.1 Antes de diseñarlo: qué es y qué no es

- **Seguridad Municipal no es Carabineros.** Una emergencia con riesgo para la vida va al **133**
  (Carabineros), **131** (SAMU) o **132** (Bomberos). Un botón municipal que prometa rescate crea
  una expectativa que el servicio no puede cumplir a toda hora, y puede **retrasar** la llamada que
  sí correspondía. Eso es un riesgo legal y humano, no sólo operativo.
- **Dónde suena: resuelto.** «Que se muestre alerta visual y sonido cuando una persona apriete el
  botón» significa **en la sala** (César, 2026-09-24). Que suene en los teléfonos de otros vecinos
  (alarma comunitaria) queda descartado: difunde la ubicación de una víctima a terceros no
  identificados y empuja a vecinos a acudir por su cuenta (riesgo de agresión y de justicia por
  mano propia).

### 5.2 Riesgos

- **Falsas alarmas y abuso:** un botón en una PWA pública es un generador de despachos. Un script o
  una persona con rabia puede mover la flota de noche. Con un RUT válido copiado de cualquier lado,
  el RUT no frena nada (§2.3).
- **Emboscada:** el mismo riesgo del §3.2, ahora con urgencia: un pánico falso trae una patrulla a
  un punto elegido por quien lo aprieta.
- **Pulsación accidental** en el bolsillo.
- **Saturación de la sala** si coincide con varios avisos reales.

### 5.3 Diseño propuesto para la v2 (insumo de su spec, no de este plan)

1. **Activación previa, no anónima.** El botón no aparece en un teléfono recién instalado. Se
   habilita tras **ClaveÚnica** (§2.4) o tras un **enrolamiento presencial** en la Municipalidad
   (programa focalizado: adultos mayores que viven solos, mujeres con medida de protección,
   comerciantes). Recomendación: el enrolamiento focalizado primero; es como funcionan los botones
   de alerta comunitaria y deja una persona identificada y un teléfono de contacto verificado.
2. **Primera pantalla, siempre: el 133.** Enlace `tel:133` grande, primero en el orden de foco:
   «¿Hay riesgo para tu vida ahora? Llama al 133». El botón municipal va debajo.
3. **Confirmación en dos pasos** con dos toques separados (abrir → «Sí, necesito ayuda
   municipal»), con 5 s para cancelar visibles y anunciados. **No «mantener presionado»**: es
   difícil con temblor o con lector de pantalla, y los dos toques cumplen lo mismo (WCAG 2.5.1 y
   2.5.7 como referencia de alternativas de gesto simple).
4. **Geolocalización con consentimiento**, pedida en el gesto; se envía **una** posición en el
   momento del aviso (y, a lo sumo, una actualización si el vecino lo pide), nunca seguimiento
   continuo. Si falla o la niega, puede escribir la dirección.
5. **Límite comunal.** `LimiteComunal::contiene()` en el servidor. Fuera de Graneros: no se crea el
   aviso y se muestra el 133 (no un error seco).
6. **Antiabuso sin CAPTCHA de terceros** (mismo criterio que la denuncia): limitador por
   dispositivo (p. ej. 1 cada 30 min), por persona enrolada y por IP; testigo firmado de tiempo;
   todo en el servidor. Un pánico que la central califica como falso queda registrado y, al
   segundo, suspende el botón de ese enrolado hasta revisión humana (con aviso y derecho a
   explicarse).
7. **Entra a la sala como `pendiente` con prioridad alta**, nunca como despacho automático: el
   operador decide y, si puede, llama de vuelta al teléfono enrolado antes de mover una patrulla.

### 5.4 El vecino que apretó el botón

Ve el mismo seguimiento del §3 (estado + rango), con el 133 siempre visible. No ve la posición de
la patrulla, por lo mismo del §3.2, reforzado.

### 5.5 Cómo aparece en la sala: distinto del pánico de patrulla

Hoy `IncidenteDeSalaData::es_panico` es verdadero **sólo** para `TipoIncidente::CODIGO_PANICO_PATRULLA`
y dispara la franja roja fija y la sirena repetida hasta «Enterado». Ese es el aviso de «un
funcionario está en peligro» y **no se diluye**:

- tipo nuevo `ayuda_ciudadana` (código propio, fuera de `paraCiudadano()` para que nadie lo elija
  desde el formulario de denuncia, igual que hoy se protege el de pánico de patrulla);
- bandera separada en la Data de la sala (p. ej. `es_ayuda_ciudadana`), no reutilizar `es_panico`;
- aviso **visual distinto** (otro color de token, otro ícono y la palabra «Ayuda ciudadana» en
  texto: el color nunca es el único portador) y **sonido distinto** de la sirena de patrulla, que
  suena una vez y se repite a intervalo largo, no en bucle continuo;
- si llegan los dos a la vez, el pánico de patrulla va arriba siempre.

### 5.6 Decisión

**v2, no v1**, y sólo con: enrolamiento (presencial o ClaveÚnica), evaluación de impacto en
protección de datos, protocolo escrito de la central para atenderlo (qué hace el operador en los
primeros 60 s) y el visto bueno de la Dirección de Seguridad y de Asesoría Jurídica. La v1 deja
hecho lo común (token de dispositivo, push, límite comunal en la denuncia) sin exponer ni esconder
ningún botón.

---

## 6. Confirmación del cierre, calificación y felicitación («doble check»)

### 6.1 El recorrido

1. El patrullero marca «resuelto» en el APK (check 1, ya existe).
2. El operador lo confirma en la sala (check 2, ítem 11 del backlog). **No es parte de este plan**:
   toca la sala (`app/Data/Consola/Sala/*`, `AccionesDeSalaController`), que tiene su propio plan
   en curso. La PWA se engancha al estado `Resuelto`, llegue como llegue; cuando exista el check 2,
   el incidente llegará a `Resuelto` después de él y la PWA no cambia.
3. Al pasar a `Resuelto`, la PWA (push genérico + tarjeta en «Mis avisos») invita al vecino:
   «¿Se resolvió tu aviso?» **Sí / No / Prefiero no responder**. El correo de F4-52 no cambia en la
   v1 (ya avisa el cierre y enlaza a `/consultar`); responder desde `/consultar` queda fuera de la
   v1.
4. Con «Sí»: calificación de 1 a 5 (radio accesible, con texto en cada valor, no sólo estrellas),
   comentario opcional (máx. 500 caracteres) y una casilla «Quiero felicitar a la patrulla».
5. Con «No»: un texto corto opcional. **No reabre el caso solo**: queda marcado para que el
   supervisor lo revise, y el vecino ve «Lo revisará un supervisor».

### 6.2 Reglas

- **Una respuesta por aviso**, editable durante 7 días y cerrada después. Sólo desde un dispositivo
  vinculado al aviso (token); nunca por un enlace abierto.
- **Sin nombres del patrullero al vecino**, ni código de móvil, ni turno. El vecino felicita «a la
  patrulla que atendió tu aviso».
- **A quién llega:** a **Jefatura**, en un recurso Filament con permiso propio
  (Shield: `ViewAny` de la bandeja reservado a Jefatura), asociada al incidente → turno. Jefatura
  decide si la transmite al equipo. El patrullero no recibe comentarios crudos.
- **Moderación antes de salir de la bandeja.** En la v1 las felicitaciones **no se publican en
  ningún lugar** (decisión 8): el comentario libre trae nombres de terceros, datos de salud,
  insultos. Jefatura modera (aprobar para transmitir al equipo / descartar) y la moderación queda
  en la bitácora. Si algún día se publican, será otro spec, con un agregado o un texto moderado y
  anonimizado, nunca el original.
- **Un «No» lo ve el supervisor**, no sólo Jefatura: la bandeja muestra al supervisor únicamente
  las respuestas «No se resolvió» (para revisar el cierre); Jefatura ve todas.
- **Datos mínimos:** incidente, calificación, bandera de felicitación, comentario (cifrado con
  `EncryptedSeguro` porque es texto libre del vecino), fecha. Sin IP en claro (si hace falta para
  antiabuso, `ip_hash`), sin posición.
- **Antiabuso:** mismo señuelo y testigo de tiempo que la denuncia, y un limitador **propio**
  (`vecino-escritura`, por IP y por token de dispositivo). No `denuncia-ciudadana`: ése limita por
  `input('rut')`, y una respuesta al cierre no lleva RUT, así que todos los vecinos compartirían la
  misma llave `rut:` y el tercero del minuto en toda la comuna recibiría un 429.

### 6.3 Aviso sobre los funcionarios

Una calificación asociada a un turno es, de hecho, **dato sobre el desempeño de funcionarios
identificables**. Antes de usarla para algo más que felicitar (evaluaciones, anotaciones) hay que
informarlo a los funcionarios y revisarlo con Jurídica y, si corresponde, con la asociación de
funcionarios. **Decisión (César, 2026-09-24):** la v1 la usa sólo para felicitación y para un
indicador agregado de satisfacción (promedio y conteo del período, sin desagregar por turno ni por
funcionario); cualquier otro uso espera a Jurídica.

---

## 7. Service worker

### 7.1 Scope y archivos

- Archivo: **`/vecino/sw.js`**, servido por Laravel o como estático bajo `public/vecino/`. Scope
  **`/vecino/`**. Manifiesto en `/vecino/manifest.webmanifest` con `id`, `start_url` y `scope` en
  `/vecino/`.
- **Nunca** el nombre `sw.js` en la raíz ni el scope `/`: son los de la lápida.
- Con dos registros en el mismo origen, el navegador asigna cada página al registro de **scope más
  largo que la contiene**: `/vecino/*` queda con el worker nuevo y el resto del sitio con la lápida
  (que no intercepta nada). Ninguna página del panel, de la consola ni de `/consultar` queda bajo el
  worker del vecino.
- Se registra **sólo** desde las páginas de `/vecino/`, con `scope: '/vecino/'` explícito. La
  landing no lo registra.

### 7.2 El choque con la lápida `public/sw.js` — CERRADA: opción B (decisión 6)

César eligió la opción B el 2026-09-24: el worker del vecino tolera perder su caché y la lápida
**no se toca** (ni su contenido, ni su nombre, ni sus candados).

Además, `/vecino/sw.js` y `/vecino/manifest.webmanifest` **no son archivos de `public/`**: los sirve
Laravel (la lista de precache sale del manifiesto de Vite y el contenido cambia a lápida propia con
el interruptor apagado). Así no los recorre el candado `PwaSinRestosDelScaffold` (que mira
`public/sw*.js` y `public/manifest*.webmanifest`) ni rompe el caso «no se sirve ningún manifest que
nadie enlace» de `CandadosDelEcosistemaTest`. El registro del worker se hace desde TypeScript, no
desde una vista Blade, así que «ninguna vista registra un service worker» sigue siendo verdad; un
candado propio (`PwaDelVecinoAcotadaTest`) cobra que el único `serviceWorker.register` del repo sea
el del vecino y con `scope: '/vecino/'`.

La lápida, en su `activate`, hace `caches.keys()` y **borra todas las cachés del origen**. Las
cachés de Cache Storage son **por origen, no por registro**: si un teléfono todavía tiene el worker
viejo de terreno y la lápida se activa **después** de que ese teléfono instaló la PWA del vecino,
la lápida borra también la caché del vecino. Caso real: el teléfono personal de un patrullero que
además es vecino.

Opciones:

| Opción | Juicio |
|---|---|
| A. No publicar la PWA hasta que la lápida cumpla sus ≥ 30 días y se retire | Lo más limpio, pero ata la fecha de la PWA a la del retiro |
| B. Que el worker del vecino **tolere perder su caché**: el shell se vuelve a pedir a la red si falta, y la página sin conexión se recrea en el siguiente arranque | **Recomendada.** No toca la lápida y es bueno de todas formas (el navegador también puede desalojar la caché) |
| C. Cambiar la lápida para que borre sólo las cachés que no empiecen por `vecino-` | Funciona, pero toca una pieza cuyo único trabajo es no fallar, reinicia su cuenta de días en los teléfonos que la reinstalen y obliga a actualizar `CandadosDelEcosistemaTest` y `RetiroDeLaPwaDeTerrenoTest` |

**Elegida: B**, con nombres de caché con prefijo y versión (`vecino-shell-v<hash>`) y un test
que simule el borrado total y compruebe que la PWA vuelve a funcionar.

### 7.3 Qué se cachea: lista blanca, nunca lista negra

Lección directa de `incidente_sw_cachea_autenticado` (personas-graneros cacheaba toda página
autenticada y sobrevivía al logout):

- **Sólo GET del propio origen.**
- **Se cachea únicamente el shell estático versionado**: los archivos con hash de Vite que usa la
  entrada del vecino (`/build/assets/…`), los íconos del manifiesto y **una** página
  `/vecino/sin-conexion` estática, **sin datos**, generada sin sesión. Todo se precachea en
  `install` con una lista cerrada que sale del build (no un comodín).
- **Navegaciones: siempre a la red.** Si falla, se responde la página `sin-conexion`. **Nunca**
  `caches.match(request)` para una navegación.
- **Las respuestas con datos no se tocan**: `/vecino/api/*`, las visitas Inertia (`X-Inertia`) y
  cualquier cosa con `Set-Cookie` o `Cache-Control: private/no-store` hacen `return` **sin
  `respondWith`**. Nunca `cache.put` de algo que no esté en la lista cerrada.
- **Las respuestas del servidor refuerzan**: todo `/vecino/*` dinámico sale
  `Cache-Control: private, no-store` (mismo motivo de nonce que la denuncia); el shell, con caché
  larga porque su nombre lleva hash.
- En la v1 **no hay cola sin conexión** para la denuncia: una denuncia que se queda horas en un
  teléfono sin avisar no es mejor que un error honesto con el 133 al lado. Si más adelante se quiere
  Background Sync, es otro spec.

### 7.4 CSP

- `worker-src` hoy es `'self' blob:` (`PoliticaBase`) y el comentario dice que no sirve a ningún
  worker propio: hay que **actualizar ese comentario** cuando exista `/vecino/sw.js` (queda en el
  plan). El script del worker es de `'self'`, sin inline: no necesita nonce (y no podría usarlo).
- `manifest-src 'self'` explícito si la política no lo cubre por `default-src`.
- `connect-src` no cambia para push: la suscripción la gestiona el navegador. Sí cambia para
  nada más: la PWA sólo habla con el propio origen.
- La superficie `/vecino/*` usa `PoliticaDelSitio` (sin `unsafe-eval`), como la denuncia en React.
- El worker se sirve con `Content-Type: text/javascript` y `Cache-Control: no-cache` (el navegador
  ya salta la caché HTTP para el script del worker, pero un proxy intermedio no debe retenerlo).

### 7.5 Actualización

- Versión del worker = hash del build. Al detectar uno nuevo, la PWA muestra «Hay una versión
  nueva, actualizar» (sin recargar sola: perder una denuncia a medias es peor, mismo criterio que
  la lápida).
- `activate` borra sólo sus propias cachés viejas (`vecino-shell-*` distintas de la actual). Nunca
  las de otro prefijo.

### 7.6 Desinstalación preparada desde el día 1

- Con el interruptor `pwa-del-vecino` apagado, `/vecino/sw.js` se sirve como **lápida propia**
  (borra sus cachés, se da de baja, no intercepta). Así apagar la PWA en producción no deja workers
  vivos, que es justo el problema que obligó a escribir la lápida de terreno.
- «Olvidar este teléfono» (§2.2) desuscribe push, purga cachés en cliente y da de baja el worker.
- Un test fija que con el interruptor apagado el contenido servido es la lápida.

---

## 8. Accesibilidad, rendimiento, privacidad, seguridad y pruebas

### 8.1 Accesibilidad (WCAG 2.2 AA; Decreto N.º 1/2015 SEGPRES)

- Contraste 4,5:1 en texto y 3:1 en controles, **medido en claro y oscuro** (`contraste.ts`,
  `publico-accesibilidad.spec.ts` extendidos a `/vecino`).
- Nada depende sólo del color ni sólo del sonido: estado en texto, anuncios en `aria-live="polite"`
  para cambios de estado (la v1 no usa `assertive`).
- Foco visible y no tapado por barras fijas; orden de foco que empiece por lo importante (en el
  aviso: el estado).
- Áreas táctiles de 44×44 px (es una interfaz de uso en la calle, no de escritorio).
- Diálogos (confirmar cierre, instrucciones de iOS) atrapan el foco y cierran con `Esc`.
- Sin límites de tiempo en formularios (el enlace mágico vence a los 15 min, pero eso es la
  vigencia de un correo, no un formulario con reloj).
- Lectura fácil en español (decisión 5): frases cortas, sin jerga («Una patrulla va en camino», no
  «Asignado»). Ningún texto de la PWA se traduce automáticamente.
- `prefers-reduced-motion: reduce` respetado en toda animación.
- Instalación: el enlace a `/consultar` y a `/denuncia` sigue visible para quien no puede o no
  quiere instalar nada; la PWA nunca es el único camino.

### 8.2 Rendimiento

- LCP < 2,5 s e INP < 200 ms (apuntar a 150) **en un teléfono de gama baja con 4G mala**; CLS < 0,1.
- Presupuesto para la entrada del vecino: la misma base que el bundle público (React + Inertia)
  sin MapLibre; cualquier mapa, diferido.
- El sondeo de 30 s se detiene con la pestaña oculta.
- El shell precacheado hace que la segunda apertura no dependa de la red para pintar.
- Íconos y cualquier imagen con dimensiones desde el primer render.

### 8.3 Privacidad (Ley 21.719)

- **Base de licitud:** el seguimiento del propio aviso se apoya en la misma base que la denuncia
  (hoy en borrador jurídico, `config/privacidad.php`); **push, sonido y enlace mágico son
  consentimiento explícito, separado y revocable**, cada uno por su lado (la geolocalización de la
  denuncia ya tiene el suyo). El consentimiento de push queda registrado (fecha y versión del texto
  aceptado) en la suscripción.
- **Minimización:** la PWA ve lo mismo que `/consultar` (estado, fecha de actualización, motivo
  publicable, rango de llegada). Ni descripción, ni dirección, ni patrulla, ni nota de cierre, ni lo
  que el vecino agregó.
- **Nada del vecino viaja a la sala** más allá de lo que ya viaja: la sala no ve si el vecino
  instaló la PWA ni sus suscripciones.
- **Retención:** vínculo dispositivo ↔ aviso y suscripción push se borran al vencer el plazo de
  conservación de los datos del denunciante (decisión 1 del documento del municipio) o antes si el
  vecino olvida el teléfono; token de dispositivo sin uso por 90 días, borrado; enlaces mágicos,
  al vencer; calificaciones y comentarios, plazo a fijar por el municipio (propuesta: el mismo de la
  denuncia: vencido, se borra el comentario y el `ip_hash` y se conserva sólo la calificación
  anónima para el indicador agregado). El índice ciego del correo (§2.4) se borra con el correo.
- **Trazabilidad:** vincular, olvidar, consumir un enlace mágico, responder el cierre y moderar
  quedan en `activity_log` (canal `vecino`) con `ip_hash`, nunca con RUT, correo ni IP en claro.
- **Registro de Actividades de Tratamiento:** agregar las actividades nuevas (seguimiento por
  dispositivo, notificaciones push con su encargado de hecho —el servicio del navegador—,
  calificaciones).
- **Aviso de privacidad:** los textos nuevos se leen de `config('privacidad.*')` y llegan como
  props; nunca escritos en un `.tsx`. Quedan en borrador para Jurídica, como los de la denuncia.
- **Evaluación de impacto**: obligatoria antes de la ayuda ciudadana de la v2 (decisión 2).

### 8.4 Seguridad

Vectores y su control:

| Vector | Control |
|---|---|
| **IDOR por folio**: pedir `/vecino/api/avisos/2026-000119` sin ser su dueño | Toda lectura se resuelve **desde el token de dispositivo** (el aviso tiene que estar vinculado a ese token); el folio en la URL es sólo un selector dentro de ese conjunto. Aviso ajeno o inexistente: misma respuesta 404 |
| Enumerar folios al vincular | Mismo `buscarAviso()`, RUT completo, respuesta idéntica ante cualquier fallo, limitador `consulta-folio` |
| Robo del token de dispositivo | Cookie `HttpOnly` + `Secure` + `SameSite=Strict` + `Path=/vecino`; guardado como hash; rotación al vincular un aviso nuevo; «olvidar este teléfono» |
| Enlace mágico interceptado o reutilizado | Un solo uso, 15 min, hash, consumo por POST con CSRF, pedido con respuesta constante y limitado |
| **SSRF** por el endpoint de push | Lista blanca de hosts en configuración, https, sin redirecciones, timeout (§4.4) |
| Fuga en la pantalla de bloqueo | Texto genérico fijo (§4.3) |
| Worker que cachea datos | Lista blanca estricta (§7.3) y candado de test |
| CSRF en las acciones JSON | Mismo origen, `X-XSRF-TOKEN`, `Sec-Fetch-Site` |
| Abuso de calificaciones y denuncias | Señuelo + testigo de tiempo; `denuncia-ciudadana` (IP y RUT) en la denuncia y `vecino-escritura` (IP y dispositivo) en la respuesta al cierre |
| Funcionario con sesión abierta en el mismo navegador | `/vecino` no comparte nada de `auth`; E2E `publico-sin-filtracion` extendido a `/vecino` |
| Jobs de push | `ShouldQueue`, reintentos acotados, sin datos personales en el payload del job más que el id de la suscripción |

### 8.5 Pruebas

- **Pest (Feature):** vinculación (éxito, cada fallo con respuesta idéntica, limitador); IDOR
  (token A no ve avisos de B); cookie con sus atributos; enlace mágico (un uso, vencimiento, el GET
  no consume); suscripción push con host fuera de la lista rechazada; listener que encola el Job
  sólo en cambios de estado; payload sin folio ni texto; calificación una por aviso, ventana de 7
  días, cifrado del comentario; `LimiteComunal` en la denuncia desde la PWA; paridad de campos de la
  denuncia extendida a la ruta de la PWA; con el interruptor apagado `/vecino/sw.js` es la lápida.
- **Candados de archivo** (como los que ya leen `public/sw.js`): `/vecino/sw.js` sólo hace
  `cache.put`/`addAll` sobre la lista cerrada, no tiene `caches.match` en la rama de navegación,
  registra con scope `/vecino/`; ninguna vista registra un worker con scope `/`.
- **Vitest:** reductor del estado de la PWA, sondeo que se detiene oculto, desbloqueo de audio sólo
  tras gesto, anuncios `aria-live`.
- **Playwright (E2E):** instalar/abrir, vincular, ver estado y rango; sin conexión se muestra
  `sin-conexion` y **ningún dato**; tras «olvidar este teléfono» no queda nada en Cache Storage ni
  en el almacenamiento; worker sobrevive a un borrado total de cachés (simula la lápida); push
  simulado disparando el evento en el worker; accesibilidad y contraste en claro/oscuro; 4 capturas
  (escritorio/móvil × claro/oscuro).
- **Teléfono real (no automatizable):** Android con Chrome (push, vibración, sonido del sistema),
  **iPhone con la PWA agregada a inicio** (push iOS), un teléfono de gama baja para medir LCP/INP
  en campo.

---

## 9. Decisiones de César (2026-09-24)

Las ocho quedaron **cerradas**. Lo que sigue manda sobre cualquier frase anterior de este spec
que diga otra cosa.

1. **ClaveÚnica: NO en la v1.** El convenio con Gobierno Digital se tramita en paralelo. Más
   adelante será requisito **sólo para activar el botón de ayuda** (v2), nunca para seguir un
   aviso.
2. **Botón de ayuda/pánico ciudadano: v2.** Con enrolamiento (presencial o ClaveÚnica), evaluación
   de impacto en protección de datos y protocolo escrito de la central. La alerta visual y el
   sonido suenan **sólo en la sala**, nunca en teléfonos de otros vecinos.
3. **Lo que ve el vecino: estado + RANGO de minutos, sin mapa.** Los tramos de distancia
   (mínimo 500 m) son candidatos para la v2. El móvil en vivo, **nunca**.
4. **Sin cuenta.** Token de dispositivo en una cookie propia + enlace mágico por correo. Nada de
   contraseñas de vecino.
5. **Idiomas: español en lectura fácil en la v1.** Criollo haitiano con traducción humana en la v2,
   sólo si la Municipalidad lo pide. Traducción automática, nunca.
6. **`/vecino/sw.js` tolera perder su caché** por culpa de la lápida `public/sw.js`. La lápida no
   se toca.
7. **Calificaciones: sólo para felicitar y para un indicador agregado.** No para evaluar
   funcionarios sin pasar por Jurídica.
8. **Felicitaciones: no se publican en la v1.**

Decisión que **queda abierta** y la toma el plan, no este spec: **D-1, la dependencia nueva para
Web Push** (`minishlink/web-push` u otra). César aprueba cada dependencia nueva (§4.1).

---

## 10. Entregas

El orden de trabajo, las olas en paralelo y el código están en el plan
`docs/superpowers/plans/2026-09-24-pwa-del-vecino-v1.md`. En resumen:

**Antes de escribir código (en paralelo con el servidor).** Pedir a Jurídica los textos de
privacidad nuevos (quedan en borrador en `config/privacidad.php`). Iniciar el trámite de
ClaveÚnica con Gobierno Digital (sólo para la v2). Generar en v0 las pantallas de la v1 y
**mostrarlas a César** antes de escribir en el repo. Decidir la dependencia de Web Push (D-1).

**v1a — servidor sin pantallas.** Interruptor `pwa-del-vecino` (apagado), `/vecino/` con su
middleware, token de dispositivo en cookie propia, vincular por folio + RUT, «Mis avisos», estado +
rango, «olvidar este teléfono», worker y manifiesto servidos por Laravel (lista blanca, página sin
conexión, lápida propia con el interruptor apagado, tolerancia a la lápida de terreno), CSP,
suscripción push con lista blanca de hosts, envío en cola con payload genérico, enlace mágico,
respuesta al cierre con su bandeja de Jefatura en Filament, denuncia desde la PWA, purga y
retención, sección de la landing Blade.

**v1b — pantallas.** Adaptar las pantallas aprobadas en v0 a los contratos de Data de la v1a,
con Vitest, a11y y capturas.

**v1c — encendido.** E2E (incluido el borrado total de cachés que simula la lápida), prueba en
Android e iPhone reales, runbook en `docs/DESPLIEGUE.md` («Encender la PWA del vecino»),
actualización del RAT, medición de LCP/INP en campo, y recién entonces el interruptor.

**v2 (cada una con su spec).**
Ayuda ciudadana con enrolamiento (presencial o ClaveÚnica), evaluación de impacto, protocolo de la
central y tipo propio en la sala; tramos de distancia (≥ 500 m); alertas por sector con
suscripción por zona; criollo haitiano con traducción humana si la Municipalidad lo pide; fotos del
vecino en la denuncia; evaluar Reverb hacia el vecino sólo si el sondeo resulta insuficiente medido
en campo.
