# Fase 3: el terreno en React dentro del mismo Capacitor

Fecha: 2026-09-16 · Estado: aprobado en brainstorming, pendiente de plan · Decide: César

**Dependencia:** este documento es sólo diseño. Su implementación **no empieza hasta que la Fase 1
(`feat/nivelar-con-scaffold`, PR #29) esté mergeada en `develop`**: React 19, TypeScript sobre el
frontend, `npm run types:generate` / `types:check` y el `vite.config.js` fusionado a mano llegan con
esa rama. La Fase 2 (`feat/denuncia-en-react`) es hermana, no prerrequisito: las dos traen React al
mismo repo y §3.6 explica cómo conviven. Esta rama (`feat/terreno-en-react`) sale de
`origin/develop` por el mismo motivo que la de la Fase 2: hoy no comparte código con ninguna de las
dos, sólo las sigue.

## 1. Qué se construye

La app que el patrullero lleva en el teléfono —`resources/app-terreno/`, 2.060 líneas de código en
nueve archivos más un logo, empaquetada con Capacitor 8 en `android/`— cambia de interfaz y de nada
más. **Alpine y el `index.html` escrito a mano se van; React + TypeScript los reemplazan dentro del
MISMO proyecto Capacitor**, con el mismo `appId` (`cl.graneros.seguridad.terreno`), el mismo puente
nativo, la misma cola sin conexión y el mismo plugin Java propio.

Al mismo tiempo **se retira la PWA hermana** (`/terreno`): queda un solo cliente de la API de
terreno.

### Entra en la Fase 3

1. La interfaz del APK reescrita en React 19 + TypeScript, compilada por el mismo
   `vite.app-terreno.config.js` a `capacitor-www/`.
2. El retiro completo de la PWA: ruta, vista, entrypoints, service worker, manifiesto y el
   emisor de tokens de `TerrenoController` (§3.3).
3. La secuencia de borrado de la Ley 21.719 portada **literalmente**, con candado propio (§3.4).
4. La cola sin conexión conservada intacta y con su cobertura mejorada, no perdida (§3.5).
5. **E2E en emulador Android dentro de CI**, cubriendo entrar, recibir un incidente, resolverlo sin
   señal y sincronizar al volver la red (§5).
6. La batería de accesibilidad de terreno **re-apuntada al APK**, que hoy no mide nadie (§4).
7. El botón de infracción, que existe en la API desde el primer día y nunca tuvo interfaz (§3.8).
8. Firma de release y versionado automático del APK (§3.9).

### Queda fuera, explícitamente

**La API de terreno no cambia de contrato.** Los 18 endpoints de `routes/api.php` se quedan como
están: mismos verbos, mismos cuerpos, mismas validaciones, mismo `SoloPatrulleroConTurno`, mismo
`throttle:120,1`. La reescritura es de cliente. La única excepción, acotada y aditiva, se argumenta
en §3.8 y César la puede vetar sin que se caiga nada más.

Tampoco entra: el panel Filament, sus Resources, Pages y Widgets. Los modelos, las migraciones y los
permisos de Shield. `FotoDeTerreno` y sus topes. El evento de Reverb y su canal. La denuncia
ciudadana y la consola (eso es Fase 2 y Fase 1). El plazo de retención del rastro GPS. Migrar el
proyecto a iOS. Reemplazar Capacitor por otro puente. Notificación push con la app cerrada (sigue
necesitando FCM y una cuenta de Firebase municipal, ver `docs/PENDIENTE.md`).

## 2. Decisiones tomadas

1. **Se reescribe la interfaz, no la app.** No se cambia de puente nativo, no se migra a React
   Native, no se prueba otro plugin de geolocalización. `terreno-nativo.js`, la cola de `api.js`,
   la política de `reintentos.js` y `UbicacionDeFondoPlugin.java` **son la razón de ser del APK** y
   sobreviven sin tocarse. React reemplaza a Alpine y al HTML: eso es todo el cambio. §3.1 enumera
   el contrato de cada pieza que sobrevive, porque un React que la use mal la rompe igual que un
   reemplazo.
2. **Se retira la PWA.** Dos clientes del mismo API con la misma lógica de cola es cómo se llega a
   lo que ya pasó: los arreglos de red se hicieron en la app de Capacitor y la PWA se quedó atrás
   sin que nada lo detectara —es la motivación declarada de `e2e/tests/terreno-pwa.spec.ts`—.
   Verificado hoy, la divergencia es mucho mayor que «manejo de red»: la PWA **no sabe cerrar el
   turno, no adjunta fotos, no tiene GPS de fondo, no pide permisos, no tiene `salir()` y su cola
   descarta todo salvo los últimos 20 pendientes** (`resources/js/terreno-cola.js:20-27`, contra la
   cola completa de `resources/app-terreno/api.js`). No se pierde ninguna función al retirarla: se
   retira un cliente incompleto.
3. **El terreno es React SIN Inertia.** Es la diferencia estructural con las Fases 1 y 2 y hay que
   decirla, porque la regla del repo no la contempla. La consola y la denuncia son Inertia porque
   Laravel las sirve; el APK **no lo sirve nadie** —`capacitor.config.json` declara
   `webDir: capacitor-www` y los assets viajan dentro del binario—, así que no hay respuesta de
   servidor donde colgar props, ni sesión, ni CSRF, ni Ziggy. El terreno es una SPA de cliente puro
   que habla con la API por Bearer. Consecuencia práctica: nada de `@inertiajs/*` en ese bundle, y
   los tipos no se generan desde Data classes sino que se escriben a mano contra la API (§3.6).
4. **No hay interruptor de Pennant para el terreno.** En la Fase 2 el flag es el plan de
   contingencia porque el servidor decide en cada petición qué sirve. Acá el código está dentro de
   un APK ya instalado: apagar un flag en el servidor no cambia una línea de lo que corre en el
   teléfono. **La vuelta atrás es la versión anterior del APK**, que queda colgada de su release y
   se reinstala. Por eso §3.9 hace del versionado un requisito y no una prolijidad.
5. **El emulador entra a CI y bloquea.** Hoy no hay ninguna prueba de lo que se instala en el
   teléfono: la única de terreno corre contra la PWA que se retira. Un APK sin cobertura ya dio un
   punto ciego real —Capacitor 7→8 dejó AGP y `compileSdk` desalineados porque el workflow del APK
   nunca se había ejecutado y nadie lo notó—. El job nuevo **no** lleva `continue-on-error`.
6. **El APK deja de arrastrar `@ionic/core`.** Verificado: `app.js:2` importa
   `defineCustomElements` y `app.js:26` lo ejecuta, y `resources/app-terreno/index.html` no contiene
   **ni un solo** elemento `ion-*`. Es peso muerto dentro del binario que las patrullas llevan
   encima, y su presencia obliga además a mantener dos dobles de prueba
   (`tests/js/dobles/ionic-falso.js` y el enganche de resolución que lo necesita).

## 3. Cómo queda cada pieza

### 3.1 Lo que se conserva intacto, y el contrato de cada pieza

Estos cinco archivos **no se reescriben**. Lo que sigue no es descripción: es el contrato que el
React nuevo tiene que respetar, porque cada uno se puede romper desde afuera sin tocarlo.

| Pieza | Qué es | Qué no puede hacer el React nuevo |
|---|---|---|
| `resources/app-terreno/terreno-nativo.js` | 15 funciones exportadas: GPS de fondo, permisos, avisos locales, hápticos, cámara, red, ciclo de vida | Llamar `sincronizarCuandoSePueda()` o `alVolverAlPrimerPlano()` más de una vez por vida de la app |
| `resources/app-terreno/api.js` | Token, servidor, cola FIFO, `pedir()` autenticado | Enviar a la API por su cuenta; encolar sin pasar por `encolar()`; leer o escribir `terreno.cola` a mano |
| `resources/app-terreno/reintentos.js` | `esFalloDeRed()` y `sePuedeReintentar()`, sin dependencias | Decidir por su cuenta qué se reintenta |
| `resources/app-terreno/tiempo-real.js` | Echo sobre Reverb con `authorizer` por Bearer | Suscribirse sin `dejarTurno()` del anterior |
| `android/app/src/main/java/cl/graneros/seguridad/terreno/UbicacionDeFondoPlugin.java` | Plugin propio: lee y pide `ACCESS_BACKGROUND_LOCATION` | Asumir que `pedir` concede: devuelve el estado que quedó |

Los cuatro contratos que más fácil se rompen, con su motivo:

- **`sincronizarCuandoSePueda(alSincronizar)` se registra UNA vez y se auto-reprograma.**
  (`terreno-nativo.js:300-335`.) Engancha dos listeners permanentes —`networkStatusChange` y
  `appStateChange`— y, si al vaciar la cola quedan pendientes, se vuelve a llamar sola a los 60 s
  (`ESPERA_ENTRE_REINTENTOS`, `:287`). Hoy se llama desde `init()` (`app.js:85`). En React, el lugar
  natural para «enganchar al montar» es un `useEffect`, y con `StrictMode` en desarrollo un
  `useEffect` **se ejecuta dos veces**: dos juegos de listeners y dos temporizadores vaciando la
  misma cola. El propio `terreno-nativo.js` documenta que esa fuga «ya se vivió». Criterio: el
  arranque nativo se hace **una vez por vida del módulo**, fuera del ciclo de vida de React (un
  módulo de arranque importado por el punto de entrada, no un efecto de componente), y hay test que
  lo afirma contando listeners.
- **`alVolverAlPrimerPlano(callback)`** (`:344`) tiene el mismo problema y la misma solución.
- **`vaciarCola()` es FIFO estricta y se detiene en el primer fallo reintentable**
  (`api.js:186-216`). Enviar lo que viene después alteraría el orden de los hechos: el servidor
  rechaza «resuelto» antes que «en sitio». Un React que lance acciones en paralelo —dos `Promise`
  simultáneas desde dos componentes— rompe ese orden **sin tocar `api.js`**. Criterio: una sola
  acción en vuelo a la vez, con el estado `ocupado` que hoy ya existe (`app.js:43`) como candado, y
  el test de §3.5 afirmándolo.
- **`pedir()` lanza un error con `error.estado` numérico** (`api.js:123-129`) y eso es lo que la
  cola mira para decidir. Un `catch` que convierta el error a texto antes de llegar a
  `sePuedeReintentar()` hace que todo se descarte: un 429 pasaría por rechazo definitivo y la
  patrulla perdería lo que registró sin cobertura. Criterio: el error se propaga tal cual; el texto
  para la pantalla sale de `mensajeDeError()`, que ya existe.

También se conservan sin cambios, aunque sí se reescriba quien los consume: `gps-estado.js`,
`estado-conexion.js`, `avisos-estado.js` y `mensajes-de-error.js`. Son funciones puras que traducen
estado a texto en español, ya tienen tests propios (`tests/js/gps-estado.test.js`,
`estado-conexion.test.js`, `avisos-estado.test.js`, `mensajes-de-error.test.js`) y no hay ninguna
razón para reescribirlas en TypeScript de golpe: se les agrega un archivo de declaración y siguen
igual.

Y del lado Android no se toca nada: `AndroidManifest.xml` con sus nueve permisos, `allowBackup="false"`,
el GPS declarado obligatorio, `minSdkVersion 24` / `compileSdkVersion 36` de `android/variables.gradle`,
`MainActivity.java` y la configuración de `capacitor.config.json` (incluida
`allowMixedContent: false` y el texto de la notificación de primer plano).

### 3.2 Lo que se reescribe

Dos archivos, y sólo dos:

- **`resources/app-terreno/index.html`** (370 líneas: shell, CSS a mano en un `<style>` y todo el
  marcado con directivas de Alpine) pasa a ser un `index.html` mínimo —`<div id="terreno">` y el
  módulo— más componentes React.
- **`resources/app-terreno/app.js`** (718 líneas, el componente Alpine entero) se parte en dos:
  - **`resources/app-terreno/turno.ts`**: la máquina de estado del turno. Todo lo que hoy es lógica
    dentro del objeto de Alpine —`cargarTurno`, `accionDelIncidente`, `aceptar`, `enSitio`,
    `resolver`, `panico`, `alternarRonda`, `abrirProcedimiento`, `cumplirPaso`, `derivarProcedimiento`,
    `cerrarProcedimiento`, `cerrarTurno`, `salir`— sin una línea de React. Se suscribe y se lee;
    no importa `react` ni toca el DOM.
  - **`resources/app-terreno/ui/`**: los componentes React, que leen ese store y disparan sus
    acciones. Nada de lógica de negocio acá.

**Por qué se parte, y qué se pierde al partirlo.** Hoy `tests/js/terreno-cierre-de-turno.test.js`
(315 líneas) importa `app.js` **tal como corre en el teléfono** y lo maneja con un Alpine falso
(`tests/js/dobles/alpine-falso.js` + el enganche de resolución de `dobles/enganches-app-terreno.js`),
con `api.js` de verdad, la cola de verdad y un servidor falso que además modela
`SoloPatrulleroConTurno` cortando con 403 en cuanto el turno se cierra. Es el mejor test del repo en
esta capa y la razón por la que el borrado de la Ley 21.719 al cerrar turno está cubierto. Con React
ese truco no se puede repetir: un doble de `react-dom` no es un objeto plano con métodos, es un
renderizador. La alternativa sería meter una librería de renderizado de componentes en Node sólo
para volver a llegar a `salir()`.

Se elige partir, y el costo se dice: **la prueba deja de cubrir el cableado entre el botón y la
acción**. Lo que lo cubre en su lugar es el E2E en emulador de §5, que lo prueba donde importa —en
un Android de verdad, tocando el botón de verdad—. A cambio, la máquina de estado queda probable en
milisegundos, sin navegador y sin Capacitor, que es lo que hace que estos tests se corran de verdad.

### 3.3 El retiro de la PWA, archivo por archivo

| Qué | Qué pasa |
|---|---|
| `routes/web.php:225-227` (`/terreno`) | Se borra la ruta y su nombre |
| `app/Http/Controllers/TerrenoController.php` | Se borra entero. Sólo lo usaba esa ruta |
| `resources/views/terreno/index.blade.php` | Se borra |
| `resources/js/terreno.js`, `terreno-red.js`, `terreno-cola.js` | Se borran |
| `vite.config.js:22` (`resources/js/terreno.js`) | Sale de `input` |
| `public/sw.js` | Se borra, **pero en dos pasos** (abajo) |
| `public/manifest.webmanifest` | Se borra: sólo lo enlaza `terreno/index.blade.php:10` |
| `public/js/offline-reintentar.js` y `resources/views/terreno/offline.blade.php` | Se borran con `/offline` |
| `routes/web.php:231` (`/offline`) | Se borra |
| `e2e/tests/terreno-pwa.spec.ts` | Se borra: su sujeto deja de existir |
| `e2e/tests/terreno-accesibilidad.spec.ts` | **No se borra**: se re-apunta al APK (§4) |
| `e2e/tests/terreno-acceso.ts` | Se conserva: `sembrarPatrullero()` es lo que siembra al patrullero, el móvil y el turno abierto, y el E2E del emulador lo reutiliza |
| `tests/js/terreno-cola.test.js`, `terreno-red.test.js` | Se borran con los módulos que prueban |

**El service worker se retira en dos pasos, y esto no es prolijidad.** `public/sw.js` es de la PWA,
no del APK —Capacitor no usa service worker— y lo registra `resources/views/terreno/index.blade.php`.
Borrar el archivo y la vista en el mismo commit **no desinstala** los service workers que ya están
vivos en el navegador de cada patrullero que abrió `/terreno` alguna vez: siguen ahí, con
`terreno-graneros-v2` en caché, sirviendo `/offline` desde el disco. Que el navegador los dé de baja
al ver que el script responde 404 depende de que haya una comprobación de actualización, y ésa sólo
ocurre si alguien navega dentro del alcance. Criterio: **primero** una versión lápida de `sw.js`
—sin `fetch`, que en `activate` borra todas las cachés y llama a `self.registration.unregister()`—
desplegada y verificada; **después**, en un cambio posterior, el borrado del archivo.

**Y el commit del borrado tiene que decirlo.** `CLAUDE.md:6` deja constancia de que el service worker
de terreno se borró dos veces por error en sesiones paralelas, sin que el mensaje del commit lo
mencionara. Éste es el borrado deliberado, y si el mensaje no lo explica, la próxima sesión lo va a
restaurar creyendo que es el mismo accidente.

**Sobre los tokens de la PWA.** `TerrenoController::tokenFresco()` (`:57-77`) emite en cada carga de
página un token Sanctum llamado `terreno`, distinto del `app-terreno` que emite la API. Al borrar el
controlador dejan de emitirse, pero **los ya emitidos siguen vivos hasta 30 días**
(`config/sanctum.php:50`). Se revocan de una vez, con la palanca de §3.9.

**Dos efectos operativos que conviene tener a la vista:**

- La PWA está detrás de `auth` + `mfa` (`routes/web.php:225`); el ingreso del APK **no exige MFA a
  propósito** (`TokenTerrenoController.php:25-28`). Hoy, con las credenciales de Microsoft Graph
  pendientes (`docs/PENDIENTE.md` §1), el código del segundo factor no sale a ninguna parte: en
  producción la PWA es inusable de todas formas. Retirarla quita una dependencia que no está
  resuelta.
- A cambio, **desde el retiro no hay plan B sin instalar el APK**. Por eso el retiro y la
  distribución del APK firmado son el mismo hito, no dos: la rama puede prepararlo todo, pero la
  ruta no se apaga en producción antes de que el APK esté en los teléfonos. Es una restricción para
  el plan, no sólo para el código.

`tests/js/entrypoints-vite.test.js` ya vigila la mitad de esto: si `resources/js/terreno.js` se
queda en `vite.config.js` después de borrar la vista, el candado lo marca como entrypoint huérfano.
No hay que escribirlo: hay que no romperlo.

### 3.4 Los borrados de la Ley 21.719

**El teléfono rota entre patrulleros.** Ésta es la parte del código donde un error no se ve y sí
tiene consecuencias: si la reescritura no porta la secuencia exacta, un patrullero toma su incidente,
pulsa «Resolver» y le adjunta la foto y la nota del anterior. Está documentado en el propio código
(`app.js:228-243`) porque ya se razonó una vez.

`salir()` (`app.js:210-261`) hace, **en este orden**:

1. `detenerGpsDeFondo()`.
2. `olvidarCola()` **antes** que el token: sin token la cola ya no se puede vaciar sola, así que
   conservarla sólo deja fotos y posiciones del turno anterior en el aparato.
3. `olvidarToken()`.
4. `dejarTurno(this.turnoEscuchado)` **antes** de soltar `turnoEscuchado`, o la suscripción al canal
   del turno anterior queda viva sin nadie que sepa su número.
5. El vaciado en memoria: `dotacion`, `ronda`, `incidente`, `procedimiento`, `tipoElegido`,
   `relatoProcedimiento`, `derivandoA`, `motivoDerivacion`, `nota`, `foto`, `cerrandoTurno`,
   `odometroFinal`, `fotoOdometro`, `turnoEscuchado`, **`email`** (dejarlo le dice a quien recibe el
   teléfono quién lo usaba antes) y `pendientes`.
6. `pantalla = 'ingreso'`.

Y `cerrarTurno()` (`app.js:570-638`) llama a `salir()` **después** de que el servidor confirmó el
cierre: si `pedir()` falla, el turno sigue abierto y hacen falta el token, el odómetro y la cola para
poder cerrarlo cuando vuelva la señal.

**Criterio de la Fase 3:** `salir()` se porta a `turno.ts` como **una sola función**, con el mismo
orden y la misma lista completa, y `cerrarTurno()` la sigue llamando en el mismo punto. No se parte
en «limpiar sesión» y «limpiar pantalla», no se delega a que React desmonte los componentes —el
estado vive en el store, no en los componentes, y desmontar no lo borra—, y no se agrega ningún
campo nuevo al store sin agregarlo a la lista. Tiene test propio y criterio de aceptación propio
(§8), y el test **enumera los campos**: uno nuevo que no se limpie tiene que hacerlo fallar.

Para eso el store expone su estado como un objeto plano con una forma tipada, y el test compara el
estado posterior a `salir()` contra el estado inicial campo por campo. Es la única forma de que
agregar `ultimaFirma` dentro de un año no pase inadvertido.

### 3.5 La cola sin conexión: cómo se prueba desde React sin Capacitor real

La cola no cambia. Lo que cambia es quién la llama, así que lo que hay que volver a probar es el
llamador.

**Lo que se conserva sin tocar:**

- `tests/js/reintentos.test.js` — prueba `reintentos.js`, que no se modifica. Sigue igual.
- `tests/js/api-cola.test.js` — prueba `api.js` con un `window.localStorage` en memoria, porque la
  implementación web de `@capacitor/preferences` escribe ahí. Sigue igual. Su truco (`:10-27`) es
  la técnica que hace innecesario Capacitor en estos tests y se reutiliza abajo.

**Lo que se rehace:** `tests/js/terreno-cierre-de-turno.test.js` pasa a importar `turno.ts` en vez
de `app.js`, y con eso pierde los dos dobles que hoy necesita (`alpine-falso.js`, `ionic-falso.js`)
y el enganche de resolución de módulos. Conserva lo que de verdad lo hace valioso y que **no se
puede perder**: `api.js` de verdad, la cola de verdad sobre el mismo almacén, y el servidor falso
que modela `SoloPatrulleroConTurno` cortando con 403 en cuanto el turno se cierra —sin eso la prueba
certificaría entregas que en producción nunca ocurren, porque un 403 no es reintentable y
`vaciarCola()` lo toma por rechazo definitivo—.

**Lo que se agrega**, tres casos que hoy no existen y que son los que la reescritura pone en riesgo:

1. **Orden bajo React.** Dos acciones disparadas «a la vez» (dos toques rápidos, o dos componentes)
   producen una sola petición en vuelo y la cola conserva el orden. Sin esto, el riesgo de §3.1 no
   está medido.
2. **Un solo juego de listeners.** Tras arrancar el módulo nativo dos veces —simulando el doble
   montaje de `StrictMode`—, `Network.addListener` y `App.addListener` se registraron una sola vez.
3. **El escenario completo sin señal**: se resuelve un incidente con foto y nota sin red, la acción
   queda encolada con su cuerpo entero, vuelve la red, `vaciarCola()` la entrega y el contador de
   pendientes baja a cero. Es el caso de la calle y hoy sólo está cubierto de a pedazos.

Todo esto sigue corriendo con `node --test tests/js/*.test.js` —el mismo mecanismo del `Makefile:111`
y de `.github/workflows/ci.yml:156`, sin vitest ni jsdom—, porque `turno.ts` no importa React. Los
componentes React no se prueban en Node: se prueban en el emulador (§5), que es donde se instalan.

### 3.6 Tres bundles React en el mismo repo, y qué se comparte de verdad

Al terminar la Fase 3 el repo compila tres superficies React con tres builds distintos:

| Superficie | Entra por | Servida por | Inertia | Tipos |
|---|---|---|---|---|
| Consola (Fase 1) | `resources/js/consola/` en `vite.config.js` | Laravel, manifiesto de Vite | Sí | Generados desde Data classes |
| Denuncia (Fase 2) | `resources/js/publico/app.tsx` en `vite.config.js` | Laravel, manifiesto de Vite | Sí | Generados desde Data classes |
| **Terreno (esta fase)** | `resources/app-terreno/index.html` en `vite.app-terreno.config.js` | **Nadie**: viaja dentro del APK | **No** | Escritos a mano contra la API |

**`vite.app-terreno.config.js` no se toca más que para agregar el plugin de React.** Sigue con
`root: resources/app-terreno`, `base: './'` y sin `laravel-vite-plugin`: dentro del APK el origen es
`file://` y no hay servidor que lea un manifiesto. Intentar unificarlo con `vite.config.js` es
exactamente el error que el archivo ya documenta.

**Qué se comparte de verdad:**

- **Las convenciones**: la skill `inertia-react-design` manda en cómo se escribe un componente, cómo
  se maneja el foco y el teclado, y qué librería se elige. Donde esa skill habla de Inertia
  (`router`, `useForm`, `usePage`, props compartidas), **no aplica acá**: no hay Inertia.
- **Las versiones**: React 19 y TypeScript salen del mismo `package.json`. El terreno no instala una
  copia propia de nada, y **no agrega ninguna dependencia nueva** —el binario que las patrullas
  llevan encima es el peor sitio del ecosistema para sumar una cadena de suministro, y
  `tests/js/cadena-de-build-sin-avisos.test.js` ya existe justamente porque esa cadena firma y
  entrega ese binario—.
- **El `npm run types:check`** de la Fase 1 cubre también los `.ts`/`.tsx` del terreno.

**Qué no se comparte, y por qué no conviene forzarlo:**

- **Los componentes.** La consola es una interfaz de escritorio para un operador sentado; el terreno
  es una interfaz de campo con mínimo táctil de 44×44, paleta propia de alto contraste y una sola
  acción principal a la vista. Un componente que sirva a las dos termina con un parámetro `variante`
  y sirviendo mal a ambas. Si aparece uno que de verdad coincida —no antes—, su lugar es
  `muni-graneros/laravel-muni-ui`, no una carpeta compartida improvisada en este repo.
- **Los tipos.** La consola genera sus tipos desde Data classes de PHP y eso es lo correcto para
  ella. El terreno no consume Data classes: consume el JSON que arman a mano
  `PatrulleroController::turnoComoArray()` y sus hermanos. Generar tipos para él exigiría reescribir
  esos métodos como Data classes, o sea tocar la API, que es justo lo que esta fase no hace. Se
  escriben a mano, en `resources/app-terreno/tipos.ts`, con un test de contrato en PHP que compara
  las claves que el controlador devuelve contra las que el archivo declara: es más barato que
  reescribir la API y falla igual cuando se desalinean.
- **El CSS.** El terreno no usa Tailwind ni `app.css`: su hoja es propia y viaja dentro del APK.
  Enchufarle Tailwind significaría meter su cadena de build en el binario a cambio de nada.

### 3.7 La política de contenido al salir Alpine

`PoliticaConAlpine` (`app/Support/Csp/PoliticaConAlpine.php`) concede `'unsafe-eval'` a exactamente
dos rutas: `/terreno` y `/denuncia` (el comentario de la clase las nombra). La Fase 2 le quita
`/denuncia`. La Fase 3 le quita `/terreno` **borrando la ruta entera**.

Resultado: cuando las dos fases estén en `develop`, **`PoliticaConAlpine` no tiene ni un consumidor
y se borra**, junto con el caso de `tests/Feature/CabecerasDeSeguridadTest.php:167-171` que hoy
**exige** `unsafe-eval` en `/terreno`. No queda ninguna ruta del sistema con `'unsafe-eval'`.

Dos precisiones que evitan un error de capa:

- **Esto no endurece el APK.** La CSP es una cabecera HTTP y al APK no lo sirve ningún servidor: sus
  assets salen de `file://` dentro del binario. La ganancia es del sitio, no del teléfono.
- **El orden importa.** Si la Fase 3 llega antes que la Fase 2, `PoliticaConAlpine` se queda con un
  consumidor (`/denuncia`) y **no se borra**: sólo se le quita `/terreno` del comentario y de
  `CabecerasDeSeguridadTest`. El plan tiene que resolver cuál rama entra primero y ajustar. Quien
  borre la clase con `/denuncia` todavía en Alpine deja el canal público de denuncia sin poder
  enviar nada, en silencio, que es exactamente el modo de fallar que la clase documenta.

Lo que sí protege al APK de verdad ya está y no se toca: `allowMixedContent: false` en
`capacitor.config.json`, `allowBackup="false"` en el manifiesto de Android, y la reja de dominio del
workflow que valida el servidor horneado.

### 3.8 `cursarInfraccion`: se construye

`POST /api/patrullero/procedimientos/{p}/infracciones` existe (`routes/api.php:78`) y ninguna
interfaz lo llama. Las tres salidas eran portar a ciegas, retirar o construir. Verificado el resto
del recorrido, **se construye**, y por una razón que no es «ya que está»: el endpoint es lo único
que falta de una función que está completa en todas las demás capas.

- Tabla `infracciones` (`database/migrations/2026_07_31_100000_crear_procedimientos.php:112`) y
  modelo `App\Models\Infraccion`.
- Regla de dominio en `Procedimiento::cursarInfraccion()` (`:233-253`): exige
  `tipo->permite_infraccion` y **turno mixto**, porque «una patrulla municipal sola no tiene la
  facultad de cursar».
- Interruptor por tipo en el panel (`TipoProcedimientoForm.php:21`, `TipoProcedimientosTable.php:24`).
- Vista en el panel: sección «Infracciones cursadas» (`ProcedimientoInfolist.php:109-112`), columna
  de conteo y filtro «con infracción» (`ProcedimientosTable.php:58-82`).
- **Métrica de gestión**: `Services/Reportes/Tendencias.php:55,69` compara infracciones cursadas
  entre períodos.

O sea: el panel tiene un tablero que informa una cifra que, hoy, **siempre es cero**, porque nadie
puede cursar una infracción desde ningún lado. Retirar el endpoint significaría borrar también la
tabla, el modelo, la sección del infolist, la columna, el filtro y la métrica. Construir el botón
cuesta una pantalla.

**La excepción a «la API no cambia», dicha de frente.** El cliente tiene que saber si el turno es
mixto para no mostrar un botón que siempre va a fallar con 422. Hoy `turnoComoArray()`
(`PatrulleroController.php:502-514`) devuelve `id`, `codigo`, `nombre`, `estado`, `estado_label` y
`disponible`: **`es_mixto` no viaja**. `permite_infraccion` sí viaja, por tipo de procedimiento
(`ProcedimientoController.php:46,246`). Hace falta agregar **un campo booleano** al GET de `turno`.

Es aditivo —ningún cliente existente se rompe, y el único cliente existente es el que se está
reescribiendo—, no expone ningún dato personal (es una propiedad del turno, no de una persona) y no
cambia ninguna validación ni ninguna regla de acceso. Aun así **es un cambio a la API y por eso está
escrito acá y no enterrado en el plan**: si César prefiere que la API quede intacta en esta fase, la
alternativa es no construir el botón y dejar el endpoint anotado como pendiente. No hay una tercera
que funcione: sin el campo, el botón o se muestra siempre (y falla en cada patrulla no mixta) o
nunca (y equivale a no construirlo).

El botón queda visible sólo si `permite_infraccion && es_mixto`; cuando el tipo lo permite pero el
turno no es mixto, en su lugar va el texto que explica por qué no está —no un botón deshabilitado
sin motivo—. Los tres campos que el endpoint valida (`norma` obligatoria, `detalle` y `numero_parte`
opcionales) son los tres del formulario, sin agregar ninguno.

### 3.9 Empaquetado: firma, versionado y los tokens ya emitidos

**Lo que hay hoy, verificado en el repo.** `.github/workflows/apk.yml` firma en release **sólo si**
existe el secreto `ANDROID_KEYSTORE_BASE64`; si no existe, corre `./gradlew assembleDebug` y publica
ese artefacto igual. César comprobó que el único secreto cargado en el repositorio es
`COMPOSER_GH_TOKEN` y que no hay ninguna release publicada. **Conclusión: todo APK que haya salido
de ese workflow es un build de depuración.**

**Qué significa un APK debug en un teléfono municipal.** Un build de depuración lleva
`android:debuggable="true"`, y eso habilita `adb run-as <paquete>`: con un cable y cualquier PC, sin
root y sin desbloquear nada, se lee el directorio privado de la app. Ahí están, en
`SharedPreferences`, `terreno.token` y `terreno.cola` —el token de sesión del patrullero y las
acciones sin enviar, que pueden incluir fotos en base64 y coordenadas—. El propio
`tools/instalar-app-terreno.sh:11-14` lo advierte. `allowBackup="false"` no protege de esto: cierra
el respaldo automático a Drive, no el acceso por depuración.

**Qué se puede hacer con ese token, con precisión.** Vive 30 días (`config/sanctum.php:50`) y lleva
la habilidad `terreno`. Pero `SoloPatrulleroConTurno` exige rol `PATRULLERO` **y turno abierto**, y
cada acción sobre un procedimiento comprueba además que sea del turno de quien la pide
(`ProcedimientoController::verificarQueEsDeSuTurno()`). O sea: fuera del turno el token no sirve
para casi nada; **dentro** del turno sirve para falsear la posición de la patrulla en el tablero de
la central y para **disparar un pánico**, que crea un incidente de prioridad máxima ya asignado.
Para un sistema de despacho, eso es suficiente daño.

**Lo que entra en el alcance de la Fase 3:**

1. **Versionado automático del APK.** `android/app/build.gradle:10-11` tiene `versionCode 1` y
   `versionName "1.0"` fijos. Regla: la etiqueta manda. `versionName` = la etiqueta sin la `v`;
   `versionCode` = `mayor*10000 + menor*100 + parche`, monótono por construcción. Los dos se
   inyectan en el build desde el workflow —no se commitean a mano— y un candado afirma que
   `build.gradle` los lee de una propiedad y no de un literal. Un `workflow_dispatch` sin etiqueta
   (el camino de prueba en terreno) compila con `versionCode 0` y un `versionName` que dice que es
   una prueba: así nunca se puede instalar encima de una release por accidente, y un APK de prueba
   se distingue del bueno mirando Ajustes.

   **Desviación (commit `d46e91c`, 2026-09-21):** en la implementación, `versionCode 0` resultó
   inválido para Gradle («it should be a positive integer»). El mínimo válido pasó a ser
   `versionCode 1`, que sigue sin confundirse con una release (que arranca en 10000) y sigue
   distinguiéndose por el nombre PRUEBA. La decisión de este spec —código bajo y fijo para el
   camino de prueba— se mantiene; sólo cambió el valor concreto.
2. **El workflow deja de publicar builds de depuración como si fueran entregables.** En una
   etiqueta, si no hay keystore, el job **falla**: hoy adjunta a la release un APK debug y nada
   avisa. `workflow_dispatch` sigue pudiendo compilar en debug para pruebas de campo, y el artefacto
   se llama de forma que lo diga.
3. **Una palanca de revocación.** Un comando de artisan que revoque los tokens de terreno —todos,
   los de un patrullero, o los de un nombre de dispositivo—. Hoy **no existe ninguna forma de
   revocar un token desde el panel**: verificado, los únicos dos sitios del sistema que borran
   tokens son `TokenTerrenoController.php:72` y `TerrenoController.php:65`, y los dos borran sólo el
   token del mismo dispositivo, del mismo usuario, en el momento de ingresar. No hay acción de
   Filament, no hay comando, y rotar la contraseña tampoco los cierra. El comentario que dice «el
   token se revoca en un clic» (`TokenTerrenoController.php:28`) **no es cierto hoy**.
   Esto **amplía el alcance** respecto de lo que César pidió, y se propone igual: la respuesta a la
   pregunta «¿qué hacemos con los tokens ya emitidos?» no puede ser «se editan a mano en la base de
   datos por túnel SSH y VPN».

**Qué hacer con los tokens ya emitidos.** Como todo APK instalado es debug y no hay forma de saber
en qué teléfonos quedó, se asume comprometido todo lo emitido antes del primer APK firmado:

- Se revocan de una vez **todos** los tokens de terreno —los de nombre `app-terreno` y los de
  nombre `terreno` de la PWA retirada— con el comando de arriba, en la ventana del despliegue.
- Eso **no agrega fricción**, y por un motivo que conviene aprovechar: Android **se niega a
  instalar** una actualización firmada con un certificado distinto del instalado. Pasar del APK
  debug al firmado obliga a desinstalar el anterior, lo que borra `SharedPreferences` y por tanto el
  token y la cola. El patrullero va a tener que volver a ingresar de todas formas: la revocación
  sólo cierra los que quedaron en teléfonos que ya no se usan.
- Los teléfonos que conserven el APK debug **dejan de funcionar** tras la revocación, lo cual es el
  comportamiento correcto: un build de depuración no debería seguir operando contra producción.
  Hay que avisarlo antes, no descubrirlo en un turno.
- Mientras tanto y hasta que exista el keystore, `tools/instalar-app-terreno.sh` sigue siendo el
  único camino, con su advertencia ya escrita.

**Lo que NO hace esta fase: generar el keystore.** Es acción de César / la Muni y queda en §9 con
dueño, como ya está en `docs/PENDIENTE.md:265-275`. Si el keystore se pierde, la app no se puede
volver a actualizar y hay que republicarla con otro `appId`: no es un archivo que genere un agente.

## 4. Accesibilidad y usabilidad en terreno

**El listón acá es más alto que en el resto del sistema y no por gusto.** Quien usa esta pantalla
está de pie en la calle, con una mano en el teléfono, muchas veces con guantes, con sol encima y en
medio de algo que pasa. El mínimo táctil es **44×44**, no los 24×24 de WCAG, como ya fija
`e2e/tests/terreno-accesibilidad.spec.ts`.

**El hallazgo que ordena esta sección: lo que se instala en el teléfono no lo mide nadie.** Las
cuatro pruebas de `terreno-accesibilidad.spec.ts` apuntan a `/terreno`, o sea a la PWA. Verificado
sobre `resources/app-terreno/index.html`:

- **Cero reglas de `:focus` o `:focus-visible`.** El anillo reforzado de 3 px vive en
  `resources/css/app.css:41-45`, acotado con `[data-terreno]`, y el APK **no carga `app.css`**:
  tiene su propia hoja en un `<style>` de 60 líneas. La única pantalla del sistema que se usa a
  teclado sobre fondo oscuro propio es, en el APK, la única que no tiene el anillo.
- **Cero `role="status"`, `role="alert"` o `aria-live`.** El aviso (`index.html:109` y `:245`) es un
  `<p class="aviso">` que aparece por JS: quien no ve la pantalla no se entera de que se encoló una
  acción, ni de que se enviaron las que esperaban señal, ni de que falló algo.
- **Sin `prefers-reduced-motion` y sin modo claro**: la paleta está fijada en `:root` con
  `--fondo:#0f172a`. Bajo sol directo, un tema oscuro es la peor elección posible, y no hay forma de
  cambiarlo.
- **El botón de pánico no tiene texto en el marcado.** `index.html:366-367` es
  `<button class="panico" x-text="...">` con el contenido vacío: si el guion no arranca, el botón
  más importante de la app **no dice nada**. Es el mismo defecto que la Fase 2 corrige en el botón
  de ubicación de la denuncia, con el mismo argumento.

Lo que la Fase 3 exige, entonces:

1. **La batería se re-apunta al APK.** `terreno-accesibilidad.spec.ts` deja de ir a `/terreno` y
   pasa a medir el bundle compilado: `npm run app:build` genera `capacitor-www/`, un servidor
   estático lo sirve y Playwright lo abre a 390×844. Las cuatro pruebas se conservan tal cual
   —44×44, contraste con el sol encima, separación entre controles de acción, anillo de foco de
   3:1 y 2 px—. Se les suman el modo claro y un recorrido completo por teclado. **Esto no es una
   migración de la prueba: es la primera vez que estas cuatro miden lo que se instala.**
2. **El anillo de foco viaja dentro del APK**, en su propia hoja. No se importa `app.css`.
3. **Cada aviso va en una región `aria-live="polite"`**, y los que cortan una acción (fallo no
   encolable) en `role="alert"`.
4. **El texto de cada botón se rinde desde el estado inicial**, nunca desde un atributo que rellena
   el guion. Vale para el pánico, para «Aceptar», «Llegué» y «Resolver».
5. **El pánico conserva su diseño exacto**: botón fijo al pie mientras haya turno, **doble toque**,
   háptico en el primero, ventana de 4 s (`app.js:678-691`) y **sin modal, a propósito** —«quien lo
   usa está en una situación en que no va a leer nada»—. El segundo toque no puede quedar detrás de
   un diálogo, un `confirm()` ni una animación que haya que esperar. En su estado «¿SEGURO? TOCÁ DE
   NUEVO» el cambio no puede ser sólo de color: el texto cambia, que es lo que ya hace.
6. **Nada depende sólo del color.** Los tres estados de conexión y el del GPS ya se dibujan con un
   punto de color **y** un texto (`.estado` + `.punto`, `index.html:43-45`): esa pareja se conserva,
   incluida la prioridad del incidente, que hoy es una etiqueta con texto y no sólo un color.
7. **Contraste medido por píxel en el bundle del APK**, claro y oscuro, a 390 px. La paleta actual
   nunca se midió; lo que salga rojo se corrige en esta fase.
8. **`prefers-reduced-motion: reduce` respetado** desde el primer render.

## 5. E2E en emulador Android dentro de CI

Un job nuevo en `.github/workflows/ci.yml`, con el emulador de `reactivecircus/android-emulator-runner`
sobre `ubuntu-latest`, `timeout-minutes` propio y **sin `continue-on-error`**. Corre después del job
de Pest —necesita la aplicación levantada y la base sembrada— y compila e instala el APK de
depuración, que para esto es lo correcto: `adb install` y las herramientas de depuración son
justamente lo que hace falta.

El flujo crítico, en un solo recorrido, que es como pasa en la calle:

1. **Entrar.** La app apunta al Laravel del runner. Se siembra al patrullero, el móvil y el turno
   abierto con `sembrarPatrullero()` de `e2e/tests/terreno-acceso.ts`, que ya hace exactamente eso y
   se conserva por esto. El ingreso por la API **no pide MFA**, así que el paso de segundo factor de
   ese archivo no hace falta acá.
2. **Recibir un incidente.** Se despacha desde el servidor y tiene que aparecer en la pantalla. Si
   el WebSocket no llega a estabilizarse en el emulador, vale el camino de respaldo que la app ya
   tiene —`cargarTurno()`— y la prueba lo dice explícitamente en vez de esperar en silencio.
3. **Resolverlo sin señal.** Se corta la red del emulador (`adb shell svc data disable` / modo
   avión), se resuelve el incidente con nota y foto, y la pantalla tiene que **decir que quedó
   pendiente**, en español y sin jerga —el mismo criterio que hoy exige `terreno-pwa.spec.ts`: no un
   «Failed to fetch» ni, peor, un silencio que se parece a que salió bien—.
4. **Sincronizar al volver la red.** Se restablece, y sin tocar nada la acción tiene que salir: el
   contador de pendientes baja a cero y el incidente queda resuelto **en la base de datos del
   servidor**, comprobado ahí y no en la pantalla.

Dos casos más, baratos porque el emulador ya está arriba:

- **`salir()` deja el teléfono limpio**: tras salir, `terreno.token` y `terreno.cola` no existen en
  las preferencias, comprobado con `adb`. Es el criterio de la Ley 21.719 medido en el aparato.
- **Arranca sin errores de JavaScript**, leídos de `logcat`. Es el equivalente del caso que hoy
  tiene la PWA, y es el que habría detectado el desalineamiento de AGP y `compileSdk` de Capacitor
  7→8 antes de que nadie lo mirara.

La cámara se resuelve con una imagen fija; el GPS, con coordenadas inyectadas por `adb emu geo fix`
dentro del bbox de Graneros —fuera de él el servidor responde 422 a propósito—.

**Lo que este job no prueba, dicho para que nadie se confíe:** el GPS de fondo real con la pantalla
apagada durante ocho horas, el consumo de batería, y el comportamiento del permiso «todo el tiempo»
en las capas de fabricante. Eso sigue siendo prueba en terreno con un teléfono de verdad, y el
emulador no la reemplaza.

## 6. Lo que no se toca

El panel Filament, sus Resources, Pages, Widgets y el `PanelProvider`. Los modelos
(`Turno`, `Incidente`, `Procedimiento`, `Infraccion`, `User`) y sus casts. Las migraciones. Los
permisos y roles de Shield. `SoloPatrulleroConTurno`, `TokenTerrenoController` y su `Timebox`.
`App\Services\Terreno\FotoDeTerreno` con sus topes, su lista blanca y su verificación por
`finfo_buffer`. Los limitadores. El evento de Reverb, su canal `private-turno.{id}` y sus dos
eventos. `PurgarRastroVehiculos` y los plazos de retención. La denuncia ciudadana, `/consultar`,
`/ubicacion/{token}` y la portada. `.env` y `.env.example`. El `AndroidManifest.xml`, los permisos
declarados, `allowBackup="false"` y `capacitor.config.json`.

Y **el contrato de los 18 endpoints de terreno**, con la única excepción aditiva de §3.8.

## 7. Riesgos

| Riesgo | Cómo se cubre |
|---|---|
| La secuencia de borrado de la Ley 21.719 se porta incompleta y un patrullero hereda la foto del anterior | `salir()` se porta como una sola función con el mismo orden; test que compara el estado posterior contra el inicial **campo por campo**; criterio de aceptación propio; comprobado además en el emulador con `adb` |
| Un campo nuevo del store se agrega y nadie lo suma a `salir()` | El test enumera los campos y falla ante uno nuevo sin limpiar |
| `StrictMode` o un `useEffect` duplican los listeners nativos y los temporizadores de la cola | El arranque nativo ocurre una vez por vida del módulo, fuera del ciclo de vida de React; test que cuenta listeners tras dos arranques |
| Dos acciones en paralelo desde React rompen el orden FIFO y el servidor rechaza «resuelto» antes que «en sitio» | Una sola acción en vuelo, con `ocupado` como candado; test de orden en §3.5 |
| Un `catch` intermedio pierde `error.estado` y la cola descarta lo que debía reintentar | El error se propaga tal cual; el texto sale de `mensajeDeError()`; los casos de 429 y 5xx quedan en el test de la cola |
| Se pierde el mejor test de esta capa al partir `app.js` | El test se re-apunta a `turno.ts` conservando `api.js` real, la cola real y el servidor falso con 403; el cableado botón→acción lo cubre el emulador |
| Se borra `public/sw.js` y los service workers ya instalados siguen vivos sirviendo el shell viejo | Primero una versión lápida que se desregistra y borra cachés; el borrado del archivo va en un cambio posterior |
| El borrado deliberado del service worker se confunde con el accidente que ya pasó dos veces | El mensaje del commit lo dice explícitamente; queda escrito en este spec y en `CLAUDE.md` |
| Se retira `/terreno` antes de que el APK firmado esté en los teléfonos y las patrullas se quedan sin cliente | El retiro y la distribución son el mismo hito; la ruta no se apaga en producción antes |
| Se borra `PoliticaConAlpine` con `/denuncia` todavía en Alpine y el canal de denuncia deja de enviar, sin error visible | La clase sólo se borra cuando no le quede ningún consumidor; el plan fija el orden entre las dos ramas |
| La accesibilidad del APK se da por buena porque «las pruebas de terreno están en verde», cuando miden la PWA | La batería se re-apunta al bundle compilado **en esta fase**; los cuatro casos existentes más modo claro y recorrido por teclado |
| El botón de pánico queda sin texto si el guion no arranca, o el segundo toque queda detrás de algo | El texto se rinde desde el estado inicial; sin modal ni confirmación; caso propio en la batería |
| Se publica otra release con un APK de depuración y nadie se entera | El job **falla** en una etiqueta sin keystore; el artefacto de `workflow_dispatch` se nombra de forma que diga que es de prueba |
| Dos APK distintos con el mismo `versionCode 1` conviven en el parque de teléfonos | `versionCode` derivado de la etiqueta, monótono, inyectado en el build, con candado sobre `build.gradle` |
| Los tokens de un APK debug volcado siguen vivos 30 días y no hay forma de cerrarlos | Comando de revocación en el alcance; revocación total en la ventana del despliegue; el cambio de firma obliga a desinstalar y reingresar igual |
| Se agrega una dependencia nueva al bundle que viaja dentro del APK | Cero dependencias nuevas; `cadena-de-build-sin-avisos.test.js` sigue fijando los pisos del `package-lock` y `npm audit` sigue en CI |
| Otra sesión trabajando el mismo repo | Worktree `seguridad-nivelar` con marcador de sesión tomado; commits con `git commit --only -- <rutas>` |

## 8. Criterios de aceptación

- La suite completa en verde, sin tests saltados nuevos. PHPStan nivel 8 sin baseline y Pint
  limpios. `npm run build` verde. `npm run app:build` verde. `npm run types:check` verde.
- `node --test tests/js/*.test.js` en verde, **con los tests de la cola conservados**:
  `reintentos.test.js` y `api-cola.test.js` sin cambios, y el de cierre de turno re-apuntado a
  `turno.ts` con sus casos actuales más los tres nuevos de §3.5.
- **El test de la Ley 21.719 falla si se le agrega un campo al store y no se limpia en `salir()`**,
  verificado revirtiendo.
- En el emulador: entrar, recibir el incidente, resolverlo sin señal y ver el aviso en español, y al
  volver la red el incidente queda resuelto **en la base de datos**, con el contador de pendientes
  en cero.
- En el emulador: tras `salir()`, ni `terreno.token` ni `terreno.cola` existen en las preferencias
  de la app, comprobado con `adb`.
- `logcat` sin errores de JavaScript en el arranque.
- `terreno-accesibilidad.spec.ts` verde **contra el bundle compilado del APK**: 44×44, contraste con
  el sol encima a 390 px, separación entre controles, anillo de foco 3:1 y 2 px, más modo claro y
  recorrido completo por teclado.
- El botón de pánico: presente mientras haya turno, con su texto en el marcado antes de que corra
  una línea de JavaScript, doble toque con la ventana de 4 s, sin modal, y alcanzable a teclado.
- `/terreno`, `/offline`, `public/sw.js`, `public/manifest.webmanifest` y
  `public/js/offline-reintentar.js` no existen; `resources/js/terreno*.js` no existen y
  `entrypoints-vite.test.js` sigue en verde.
- `grep` no encuentra `unsafe-eval` en ninguna política del sistema (con la Fase 2 dentro), y
  `CabecerasDeSeguridadTest` refleja eso en vez de exigirlo.
- `@ionic/core` no aparece en el bundle compilado ni en `package.json`.
- Con `permite_infraccion` y turno mixto, el botón de infracción cursa un parte que aparece en la
  sección «Infracciones cursadas» del panel y suma en la métrica de `Tendencias`. Sin turno mixto,
  el botón no está y hay un texto que explica por qué.
- Un build de etiqueta **sin** `ANDROID_KEYSTORE_BASE64` **falla**; uno **con** el secreto produce
  un APK firmado cuyo `versionCode` y `versionName` salen de la etiqueta, comprobado con `aapt`.
- El comando de revocación cierra los tokens de terreno y una petición con uno revocado responde
  401.
- `CLAUDE.md` actualizado, en el mismo commit que el cambio que lo hace cierto: React también vive
  en el terreno, **sin Inertia**, y `/terreno` ya no existe.

## 9. Pendientes con dueño (no bloquean el diseño, sí la distribución)

- **Generar el keystore de release y cargar los cuatro secretos.** Dueño: César / Municipalidad de
  Graneros. `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`,
  `ANDROID_KEY_PASSWORD`. El procedimiento ya está escrito en `docs/PENDIENTE.md:265-275`. El
  archivo original se guarda fuera del repositorio y fuera del servidor: si se pierde, la app no se
  puede volver a actualizar y hay que republicarla con otro `appId`. **Sin esto, la Fase 3 se puede
  implementar y probar entera, pero el APK no se puede distribuir**, porque el workflow pasa a
  fallar en una etiqueta sin keystore.
- **Decidir y comunicar la ventana de revocación de tokens.** Dueño: César, con la Dirección de
  Seguridad Pública. Hay que avisar a las patrullas antes: los teléfonos que conserven el APK de
  depuración dejan de funcionar al revocar.
- **Acción de revocación en el panel.** Dueño: frente propio, después de esta fase. El comando de
  artisan de §3.9 resuelve la emergencia; que un supervisor pueda revocar el teléfono perdido de un
  patrullero desde Filament, sin túnel SSH ni VPN, es lo que el código ya dice que se puede hacer y
  todavía no se puede.
- **Vida del token de terreno.** Dueño: César. Hoy son 30 días y el argumento de
  `config/sanctum.php:12` sigue en pie (un patrullero sin señal no puede reingresar cuando se le
  ocurra al sistema). Con la revocación resuelta, los 30 días dejan de ser el único límite y no hace
  falta tocarlos. Queda anotado para revisarlo con datos, no ahora.
- **Notificación push con la app cerrada del todo.** Dueño: Municipalidad (cuenta de Firebase).
  Sigue como está en `docs/PENDIENTE.md`: Reverb cubre el turno con el proceso vivo, que es lo
  habitual porque el GPS de fondo lo mantiene.
