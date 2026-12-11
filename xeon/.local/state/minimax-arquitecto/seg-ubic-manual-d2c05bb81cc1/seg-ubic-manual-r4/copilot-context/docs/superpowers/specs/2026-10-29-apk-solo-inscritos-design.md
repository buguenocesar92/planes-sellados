# H1: el APK de la app de terreno solo lo baja un teléfono inscrito

- Fecha: 2026-10-29. Decisión de César del mismo día.
- Repo: `muni-graneros/seguridad-graneros`. Rama: `feature/apk-solo-inscritos`.
- Base de diseño: `origin/feature/enlace-temporal-firma-produccion` en `e5dc6e0a` (PR #226, aprobado y por mergear). Todos los archivo:línea de este documento se refieren a ese commit.
- Plan: `.superpowers/minimax/apk-solo-inscritos/plan.md`.

## 1. El problema

El PR #226 dejó la descarga del APK detrás de un enlace temporal firmado, pero ese enlace lo entrega un endpoint
anónimo. La firma limita cuánto dura un enlace. No limita quién puede pedirlo:

- `GET /api/terreno/version` es público (`routes/api.php:73-75`) y devuelve `version.url` con el enlace firmado
  (`VersionTerrenoController.php:72` y `:92-111`).
- `GET /api/terreno/descarga/{v}` también es público (`routes/api.php:91-93`). Con una firma válida sirve el binario a
  cualquiera (`DescargaApkTerrenoController.php:63-74`).
- Por lo tanto, cualquiera en internet obtiene el APK de producción con dos `curl`. Lo dice el propio PR:
  «La firma no es control de acceso» (`CHANGELOG.md:29`, `docs/seguridad/2026-10-27-enlace-temporal-y-permisos.md:91-99`).

El APK no guarda secretos, o no debería guardarlos. Aun así, entregarlo a anónimos expone el host del servidor, la
superficie de la API de terreno y el comportamiento del cliente. Además, facilita a quien quiera fabricar una app
parecida para engañar a un patrullero. César decidió que el APK solo lo baja un teléfono inscrito.

## 2. Qué significa hoy «inscrito»

Hay dos credenciales en el teléfono, y conviene no confundirlas:

| Credencial | De quién es | Dónde vive | Para qué sirve |
|---|---|---|---|
| Token del **catálogo** (`dispositivos-graneros`) | Del **aparato**. Se obtiene con un código de inscripción de un solo uso, entregado en persona | Keystore de Android (`TokenDelCatalogo.java`, `ActualizadorPlugin.java:132-155`) | Consultar y bajar versiones del catálogo, que es el canal principal (`catalogo.ts:239-314`, Bearer en `:255`) |
| Token de **terreno** (Sanctum, habilidad `terreno`) | De la **persona** (patrullero). Hay uno vivo por cada par persona y nombre fijo `app-terreno` (`TokenTerrenoController.php:102-108`) | `Preferences`, `terreno.token` (`api.js:141-153`) | Operar la API de terreno. Dura 30 días (`config/sanctum.php:53`) |

El respaldo `consultarAlServidor()` (`catalogo.ts:212-237`) consulta `/api/terreno/version` **sin token**. Se usa cuando
no hay catálogo, cuando el teléfono no está inscrito o cuando el catálogo falla. Ese respaldo es el que hoy le entrega
el APK a cualquiera.

## 3. La decisión

1. **El catálogo sigue siendo el canal principal, sin cambios.** La inscripción del aparato (código de un solo uso, en
   persona) es la forma fuerte de «inscrito».
2. **El respaldo del servidor de seguridad deja de servir el APK a anónimos.** Solo lo sirve a quien presenta un token
   de terreno válido de un patrullero.
3. **El cambio se despliega en dos fases**, para que ningún teléfono de la flota quede sin forma de actualizarse.
4. **Fuera de alcance:** ligar en el servidor de seguridad la descarga al aparato a través del catálogo (§9).

En el respaldo, «inscrito» pasa a significar «tiene la sesión de un patrullero». Es más débil que la inscripción del
aparato (§6). Es la mejor garantía disponible sin acoplar este servidor al catálogo.

## 4. Diseño

### 4.1 Servidor

**`GET /api/terreno/version` sigue público, pero sin URL en la fase 2.** Publica siempre `version_code`,
`version_name`, `sha256`, `tamano`, `notas`, `obligatoria` y `confirmacion`. La clave `url` solo aparece en la fase 1.
En la fase 2 la clave no existe: no va vacía ni en `null`, simplemente no está.

**Endpoint nuevo: `GET /api/terreno/apk/{version_code}`** (nombre `api.terreno.apk`).

- Middleware, en este orden: `auth:sanctum`, `SoloHabilidadDeTerreno` y `throttle:terreno-apk`.
- **Sin `ExigirVersionMinimaDeTerreno`**, a propósito. Una app por debajo de la versión mínima recibe 426 en toda la API,
  y justamente esa app es la que tiene que poder actualizarse. Si conserva un token vivo, lo usa acá.
- **Sin `SoloPatrulleroConTurno`**: la app se actualiza fuera del turno, nunca durante el turno
  (`catalogo.ts:360-367`).
- Comprueba a mano el rol `patrullero`, igual que `AudioController.php:53`. Una cuenta a la que le quitaron el rol
  recibe 403 aunque su token siga vivo.
- Sirve **solo la versión vigente** (`terreno_version_vigente`). Cualquier otro número, aunque su archivo esté en el
  disco, responde con el 404 de siempre. Así un token no sirve para bajar versiones viejas.
- Las cabeceras son las mismas que las de la descarga pública: `application/vnd.android.package-archive`, el
  `Content-Disposition` con comillas y `private, no-store`. Ambas rutas comparten una clase de apoyo,
  `App\Support\Terreno\ApkDeTerreno`, con el patrón `\z`, la ruta y la respuesta, extraída de
  `DescargaApkTerrenoController.php:45-175`.
- **Límite por usuario y no por IP**, porque media comuna sale por el mismo CGNAT (`AppServiceProvider.php:510-519`).
  Son 3 por minuto y 20 por día por usuario. Una descarga son unos 30 MB, se pide una vez por versión, y el tope
  deja margen para reintentar una descarga cortada.
- **Trazabilidad.** Cada descarga servida deja un registro con
  `activity('terreno')->causedBy($usuario)->event('apk-descargado')->withProperties(['version_code' => N])->log('Descarga del APK de terreno')`.
  No guarda IP, ni dispositivo, ni modelo, ni nada más que quién bajó qué versión (Ley 21.719, minimización). Un 401,
  un 403 o un 404 no dejan registro.

**La descarga pública `GET /api/terreno/descarga/{v}`.** En la fase 1 queda exactamente como la dejó el #226. En la fase
2 responde **403** a toda petición, firmada o no, vencida o no, antes de mirar la firma, con el mensaje fijo «La
descarga pública de la app está cerrada. Actualiza desde la app con tu sesión iniciada o desde el catálogo de
actualizaciones.». Se eligió 403 y no 404 porque al operador le sirve el mensaje explícito, y porque el workflow
verifica justo eso (§7).

**El interruptor: `config('despacho.terreno_descarga_solo_inscritos')`.**

- `TERRENO_DESCARGA_SOLO_INSCRITOS=true|false` explícito manda.
- Si la variable falta, está vacía o no es booleana, vale lo que dicta la versión mínima:
  `TERRENO_VERSION_MINIMA >= 10305` (constante `ApkDeTerreno::PRIMERA_VERSION_CON_DESCARGA_AUTENTICADA`).
- La lectura sigue el mismo patrón que `terreno_descarga_exigir_firma` (`config/despacho.php:169-180`).

**Por qué el defecto se deriva de la mínima, y no es simplemente `false`.** El diseño aprobado dice: «cuando la versión
mínima sea ≥ 10305, la vía pública se cierra». Derivarlo lo hace cumplir solo, aunque alguien olvide la variable o un
despliegue la pierda. `imagen.yml:357-384` conserva las `TERRENO_*`, pero el repo de secretos no trae esta variable.
Mientras la mínima esté por debajo de 10305, el defecto es `false` y la fase 1 es el estado natural. Quien necesite
reabrir la vía pública con la mínima ya alta (rollback) escribe `TERRENO_DESCARGA_SOLO_INSCRITOS=false`.

No conviene un defecto `true` en producción, como el de la firma. Cerraría la vía pública en el primer despliegue,
antes de que la flota tenga la 1.3.5, y dejaría sin respaldo a todos los teléfonos no inscritos.

### 4.2 Cliente (app de terreno 1.3.5)

**`catalogo.ts`**

- La versión que viene del servidor propio queda marcada con `origen: 'servidor'`. Su `url` puede faltar (fase 2), y en
  ese caso se normaliza a `''`. Si viene, tiene que seguir siendo del host del servidor.
- Las versiones del catálogo no cambian.
- `instalar(version)` arma una lista de caminos de descarga **antes** de tocar nada:
  1. Si la versión es del servidor y hay token de terreno con forma válida (`/^[\x21-\x7e]{1,512}$/`): primero
     `${servidor}/api/terreno/apk/${version_code}`, con el token.
  2. Si la versión es del servidor y trae `url` (fase 1): después, el enlace firmado sin token.
  3. Si la versión es del catálogo: su URL, sin token. El token de terreno **nunca** viaja al catálogo.
  4. Si la lista queda vacía (fase 2 sin sesión), lanza el error «Para descargar la actualización, ingresa con tu
     cuenta de patrullero o inscribe el teléfono en el catálogo de actualizaciones.», sin llamar al plugin y sin dejar
     la instalación pendiente anotada.
- Si el plugin rechaza con el código `NO_AUTORIZADO` (401/403) y queda otro camino, prueba el siguiente una sola vez.
  El 401 llega antes del cuerpo, así que no se bajan 30 MB dos veces. Cualquier otro error (huella, red, tamaño) se
  propaga sin reintentar.

**`ActualizadorPlugin.java`**

- Recibe un parámetro opcional `token`. Si viene, la conexión lleva `Authorization: Bearer <token>`
  (`setRequestProperty`).
- La regla vive en una clase pura, `ReglasDeDescarga`, que se prueba con JUnit:
  - Rechaza un token con espacios, caracteres de control o más de 512 caracteres, antes de abrir la red. Así se evita
    inyectar cabeceras.
  - `urlPermitida` se mueve a esa clase sin cambiar su comportamiento: solo `https://<host>/`, salvo `localhost` en un
    APK depurable. El token solo sale hacia una URL que ya pasó esa reja.
- Las redirecciones siguen apagadas (`ActualizadorPlugin.java:220`). Por eso el token no puede terminar en otro host.
- La huella y el tope de tamaño quedan igual.
- Un 401 o 403 rechaza la llamada con el código `NO_AUTORIZADO`.

### 4.3 Lo que no cambia

- El aviso por Reverb solo lleva el número de versión (`AppActualizacionPublicada.php:25-27`).
- El 426 de `ExigirVersionMinimaDeTerreno` sigue igual.
- `POST /api/terreno/token` sigue igual.
- El catálogo y la inscripción siguen igual.

## 5. Las dos fases

| | Fase 1 (desde el merge) | Fase 2 (cuando la mínima es ≥ 10305) |
|---|---|---|
| `/api/terreno/version` | Con `url` firmada | Sin `url` |
| `/api/terreno/descarga/{v}` | Como hoy: firma exigida en producción | 403 siempre |
| `/api/terreno/apk/{v}` | Activo (token de terreno) | Activo (token de terreno) |
| App ≤ 1.3.4 | Se actualiza por el enlace firmado | No se actualiza sola desde el servidor: catálogo o rescate manual |
| App ≥ 1.3.5 con sesión | Vía autenticada | Vía autenticada |
| App ≥ 1.3.5 sin sesión | Enlace firmado | Mensaje: ingresar o usar el catálogo |

**Orden de despliegue:**

1. Mergear el #226. Rebasar esta rama sobre develop.
2. Mergear esta rama y desplegar el servidor. Queda en fase 1, porque la mínima está por debajo de 10305.
3. Publicar la release `v1.3.5` del APK y correr `sincronizar-apk-vps.yml`, que verifica la fase 1.
4. Esperar a que toda la flota tenga la 1.3.5 o una posterior. Es el mismo criterio que ya rige para subir la mínima
   (`docs/DESPLIEGUE.md`, «Versión mínima de la app de terreno»).
5. Poner `TERRENO_VERSION_MINIMA=10305` o más en el `.env`, y luego `config:cache` y `octane:reload`. La fase 2 se
   activa sola. Para confirmarla, `php artisan terreno:verificar-apk <vigente>` imprime `FASE=2`.
6. Volver atrás: `TERRENO_DESCARGA_SOLO_INSCRITOS=false`, y los mismos dos comandos.

**El número 10305.** Es el versionCode de `v1.3.5` (`tools/version-apk.mjs`: mayor×10000 + menor×100 + parche). El
versionCode sale de la etiqueta: no hay ningún bump de versión en el código. Si esta rama terminara saliendo dentro de
`v1.3.4`, el umbral 10305 sigue siendo seguro: la fase 2 llegaría una versión más tarde, nunca antes. Si saliera en una
versión posterior a la 1.3.5, hay que subir la constante en el mismo PR de la release.

## 6. Amenazas

**Lo que cubre:**

- La descarga anónima del APK desde internet, tanto el enlace firmado obtenido de `/version` como el barrido de
  versiones.
- Un enlace firmado filtrado deja de servir en la fase 2: el cierre corre antes de mirar la firma.
- Bajar versiones viejas con un token válido: solo se sirve la vigente.
- Saber quién bajó qué versión: queda el registro de actividad.

**Lo que NO cubre, dicho sin rodeos:**

- **Un token de terreno robado sigue sirviendo** para bajar el APK mientras esté vivo, hasta 30 días
  (`config/sanctum.php:53`). El token vive en `Preferences` y no en el Keystore (`api.js:141-153`). Se revoca con
  `php artisan terreno:revocar-tokens --patrullero=<correo>` más la rotación de la contraseña (`docs/DESPLIEGUE.md`,
  «Revocar NO cierra la puerta»).
- **El token es de la persona, no del aparato.** Cualquier teléfono donde un patrullero inicie sesión puede bajar el
  APK, esté o no inscrito en el catálogo. Ligarlo al aparato es justamente lo que queda fuera de alcance (§9).
- **Un patrullero puede copiar el APK** que ya bajó, o sacarlo de su teléfono con `adb`. El APK no es un secreto: lo
  que protege la app es la firma de release, no que el binario sea privado. Por eso **el APK no debe contener
  secretos**, y esto no lo cambia.
- **Las sesiones de demostración** (`SesionesDeDemoController.php:65`, token `demo-espejo` de 30 minutos a un
  patrullero de demo) también pueden bajarlo. Las emite personal de la consola, que ya tiene acceso al APK. Se acepta.
- **`/api/terreno/version` sigue publicando** la versión, la huella y el tamaño. No dan acceso a nada, y la app los
  necesita para decidir antes de tener sesión.
- **El asset de la release en GitHub** sigue al alcance de quien tenga acceso al repo privado.

## 7. Verificación del despliegue (`sincronizar-apk-vps.yml`)

La verificación actual (`sincronizar-apk-vps.yml:306-452`) pide `/version`, toma `version.url`, la baja con firma y exige
403 sin firma. En la fase 2 no hay URL que tomar, así que se rediseña:

1. **El APK se comprueba desde el propio contenedor**, con un comando nuevo: `php artisan terreno:verificar-apk
   <version_code> --sha256=<sha de la release>`. Comprueba lo siguiente:
   - que la vigente configurada sea la pedida;
   - que exista `storage/app/apks/terreno-<v>.apk`;
   - que su sha256 coincida con la configuración y con la release;
   - que el tamaño coincida.

   Imprime `FASE=1` o `FASE=2`, leído de la configuración **efectiva**, la cacheada, y no del `.env`. Así el workflow
   verifica lo que de verdad está corriendo.
2. **`/api/terreno/version`**: 200, y además `version_code` y `sha256` son los de la release.
3. **`/api/terreno/apk/<v>` sin token: 401.** Prueba que la ruta existe y que no está abierta. Se pide con
   `Accept: application/json`; sin esa cabecera, Laravel redirigiría al login y respondería 302.
4. **Fase 1:** las mismas comprobaciones del #226 (URL pública, firmada, con expiración, 200, y 403 sin firma).
5. **Fase 2:** `/version` no trae `url`, y `/api/terreno/descarga/<v>` responde 403 con el mensaje del cierre.
6. «Avisar a la flota» sigue corriendo solo si todo lo anterior pasó.

**Se descarta un token de servicio para el workflow.** Sería una credencial de larga vida, guardada en el environment
de GitHub, capaz de bajar el APK: exactamente lo que H1 quiere eliminar. Habría que rotarla y no agrega nada que no
pruebe el sha256 calculado dentro del contenedor. La descarga autenticada con 200 la prueba Pest.

El workflow **no toca** `TERRENO_DESCARGA_SOLO_INSCRITOS`: decidir la fase 2 es de César, por la vía de la mínima o de
la variable explícita.

## 8. Rescate de un teléfono en la fase 2

| Situación | Cómo se rescata |
|---|---|
| App ≥ 1.3.5, con sesión viva, aunque esté por debajo de la mínima | Sola: la vía autenticada no exige la versión mínima |
| App ≥ 1.3.5, sin sesión y no bloqueada | Ingresar y luego «Actualizar ahora» |
| App por debajo de la mínima y sin token vivo (el login responde 426) | Catálogo: si está inscrito, se actualiza por ahí |
| Teléfono no inscrito en esa situación | Inscribirlo: código de un solo uso en persona y la página `/instalar` del catálogo, o reinstalación manual por informática con el APK de la release, por la VPN |
| App ≤ 1.3.4 | Igual que las dos filas anteriores |

Va escrito en el manual (`puesta-en-marcha-telefono.md`, `telefono-del-patrullero.md`) y en `docs/DESPLIEGUE.md`.

## 9. Lo que se descarta y por qué

- **Un enlace de un solo uso de 2 minutos, emitido por un endpoint autenticado.** La autenticación es la que protege;
  el enlace no agrega nada sobre un Bearer por TLS. A cambio exige guardar estado por enlace en caché o en la base. Una
  descarga de 30 MB por una red móvil mala se corta, y el reintento necesitaría otro enlace: con 2 minutos y un solo
  uso, la descarga falla justo donde la flota trabaja. Además, el plugin no hace descargas parciales.
- **`DownloadManager` de Android.** Acepta cabeceras, pero el token queda en la base del gestor de descargas del
  sistema y la descarga se escribe fuera del control de la app. Se pierde lo que el plugin propio garantiza hoy:
  nada de redirecciones, el tope de tamaño y la huella calculada mientras baja, antes de entregar el archivo a
  `PackageInstaller`.
- **El plugin `file-transfer` de Capacitor.** Sería una dependencia nueva, que hay que auditar, solo para mandar una
  cabecera. La huella y `PackageInstaller` seguirían en el plugin propio. El archivo pasaría por el sistema de archivos
  entre dos plugins, y eso abre una ventana entre verificar e instalar.
- **Ligar la descarga al aparato vía catálogo en este servidor** (fuera de alcance por decisión). Haría que el servidor
  de seguridad consultara al catálogo por cada descarga: un acoplamiento entre dos sistemas y un punto de falla más en
  el rescate. El catálogo ya resuelve el caso del aparato por su cuenta.
- **Patrones de diseño:** ninguno. La clase de apoyo `ApkDeTerreno` es una extracción para no duplicar código entre dos
  controladores, no un patrón. No hay tres casos que justifiquen uno.

## 10. Pruebas

- **Pest:**
  - el endpoint autenticado: 401, 403 por habilidad, comodín o rol, 200, solo la vigente, sin mínima ni turno, límite
    por usuario y registro de actividad;
  - `/version` en las dos fases;
  - la descarga pública cerrada en la fase 2;
  - el defecto derivado del interruptor;
  - el comando `terreno:verificar-apk`;
  - la forma del workflow.
- **Vitest:** las rutas de `instalar()`, el reintento solo por `NO_AUTORIZADO`, que el token nunca va al catálogo, y
  `consultar()` en la fase 2.
- **JUnit:** `ReglasDeDescargaTest`, con la cabecera, el rechazo de tokens malformados, `urlPermitida` y los códigos
  401/403.
- **Lo que solo se prueba en un teléfono real:** la descarga autenticada de punta a punta con `PackageInstaller`. El
  E2E del emulador (`tools/e2e-android/correr.sh`, `e2e/android/terreno-apk.spec.ts`) no cubre el actualizador, ni hoy
  ni con este cambio. Se prueba a mano al publicar la 1.3.5, y queda anotado en el plan.
