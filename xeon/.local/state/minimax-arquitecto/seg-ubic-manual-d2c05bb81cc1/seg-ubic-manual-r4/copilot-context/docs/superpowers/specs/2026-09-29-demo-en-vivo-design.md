# Demo en vivo de Seguridad Graneros: ¿extender demo-engine o hacer otro sistema?

Para: César · Municipalidad de Graneros
Fecha: 29-09-2026
Base revisada: `demo-engine` en el tag **v1.14.0** (el que fija `package.json` del sistema: `archive/refs/tags/v1.14.0.tar.gz`) y `origin/develop` (1.14.1 sin tag: 3 commits, solo `camara.mjs` —`acercarA` centra en layouts reales—, `auditoria.mjs` y `configurar.mjs`; ninguno cambia la arquitectura). Del sistema: `/home/user/sg-develop/demo.config.mjs`, `demo/guiones/*.mjs` (23 capítulos + 5 helpers, unas 6.200 líneas), `tools/demo/*` y `docs/manual/guion-tutorial.md`.

Lo que no confirmé en el código va marcado **(verificar)**.

---

## (a) Veredicto: extender demo-engine con un modo `demo vivo`, no hacer un sistema aparte

**Lo más sensato es extender demo-engine.** Hoy grabar y montar ya son dos etapas separadas. Lo que falta es un segundo **ejecutor** de los mismos guiones: uno que no grabe y que avance cuando lo indique el presentador. Un sistema aparte tendría que copiar la carga de config, las sesiones, los contextos por actor y el guardián de entorno, y además obligaría a mantener otra versión de los 23 guiones.

### Por qué: casi todo lo que se ve ya ocurre en el navegador y no en ffmpeg

El motor lo dice en su cabecera (`src/camara.mjs`): *«Todo lo visual de la grabación ocurre DENTRO de la página, no en post-proceso»*. En concreto:

| Pieza | Dónde vive | ¿Sirve en vivo tal cual? |
|---|---|---|
| Guion: `escenas[].pasos[] = { actor, narrar, hacer(page, { config }), dividir?, variasPersonas? }` | datos puros, en el sistema | **Sí.** Es el «programa» de la demo |
| Cursor falso y halo del clic (`instalarCursor`, `moverCursorA`, `pulsar`) | `src/camara.mjs`, DOM inyectado | **Sí** (en headed también se ve el cursor falso; conviene esconder el real) |
| Zoom (`acercarA`/`alejar`) | `camara.mjs`, CDP `Emulation.setPageScaleFactor` animado en 20 pasos | **Sí** (verificar en headed de escritorio; en headless funciona) |
| Zoom de la sala (`enfocar`/`desenfocar`) y anillo (`resaltar`/`quitarResalte`) | `_sala.mjs` del sistema, `transform` y overlay en el DOM | **Sí** |
| Lower-third del personaje (`presentar`, `quitarPresentacion`) y anotaciones (`anotar`) | `src/explainer.mjs`, DOM | **Sí** |
| Portadas y cierres (`portada`, `cierre`; en el sistema `portadaDelCapitulo`, `cierreDelCapitulo`) | `src/rotulos.mjs`, dibujan sobre `about:blank` | **Sí** |
| Contexto por actor: sesión, dispositivo Pixel 7, `baseURL` propia, permisos, GPS | `src/contexto-actor.mjs` → `opcionesDeContexto()` | **Sí**, sin cambios |
| Sesiones con MFA ya pasada | `src/sesiones.mjs` (`prepararSesionesParaGuion`, `sesionSigueViva`) + `tools/demo/sesiones-web.mjs` | **Sí** |
| Guardián de entorno (`exigirEntornoDeDesarrollo`) | `src/privacidad.mjs`, llamado en `grabar()` y por actor en `opcionesDeContexto` | **Sí**, y hay que mantenerlo |
| Siembra (`config.sembrar` → `demo:preparar-contexto --interruptores --escena=…` + `sesiones-web.mjs`) | config del sistema, la ejecuta `cli.mjs` con `execSync` | **Sí**, pero ver el problema de `DEMO_ESCENA` en (b.7) |
| Tarjeta de superficies y «usted está aquí» | `src/mapa-superficies.mjs` (`renderizarMapa`, HTML en `src/escenario/superficies.html`) | Hoy produce un MP4. En vivo se reutiliza el **HTML** o el MP4 ya generado |
| Marcos y lienzo de la pantalla dividida | `src/lienzo.mjs` (`geometriaLienzo`, `renderizarLienzo` → PNG) y `src/composicion.mjs` (ffmpeg) | La **geometría** sirve para un escenario compuesto (fase 2). El ffmpeg no |

Lo que **sí** es propio de la grabación y no pasa al modo en vivo:

- `src/pantalla.mjs` (`iniciarGrabacion`): screencast CDP a JPEG en disco y luego a MP4.
- El doble reloj de `grabar()` (`t0`, `tLocal`, `tGlobal`, `origenes`), los `clics` para el sonido y las `capturas/` del manual.
- La síntesis previa de todas las locuciones y la espera de cada paso, `waitForTimeout(Math.max(pausaMinima, msVoz - consumido))`. En vivo esa espera la reemplaza el presentador o el audio.
- Todo `montaje.mjs`, `composicion.mjs`, `curso.mjs` (`pegarCapitulos`), `mezcla.mjs`, `escenario3d.mjs`, `subtitulos.mjs` y `formatos.mjs`.

### El cambio de fondo: sacar el bucle de pasos de `grabar()`

El bucle de `src/grabador.mjs` (unas 120 líneas) hace hoy dos cosas mezcladas:

1. Semántica del guion: `actorDe()` crea el contexto perezosamente, `validarDividir()`, el `dividirVigente` no cruza de escena, abre los dos contextos de un tramo dividido antes de actuar, repone el cursor antes y después de `hacer`, llama a `exigirUnaSolaPersona` sobre el actor y sobre el otro panel, y envuelve el error con guion, escena y paso.
2. Grabación: screencast, relojes, captura y espera por la voz.

Propuesta: extraer (1) a `src/ejecutor.mjs` con una función `ejecutarGuion(guion, { config, sesiones, navegador, ganchos })`. Los ganchos serían `alAbrirActor`, `antesDePaso`, `despuesDePaso` y `alFallar`. Así `grabar()` queda como un cliente que conecta la grabación en esos ganchos, y `vivo()` es otro cliente. `npm test` (grabador, extremo a extremo, juguete) cuida que la grabación no cambie. Un sistema aparte tendría que copiar justamente esas 120 líneas, y la primera corrección de `dividir` o del portero ya no llegaría a las dos copias.

---

## (b) Cómo se vería el modo en vivo

### b.1 Dos formas de mostrarlo (una en el MVP y otra en la fase 2)

**A. Ventanas reales de Chromium (headed), ordenadas por el motor. Entra en el MVP.**
- `chromium.launch({ headless: false, args: ['--lang=es-CL', '--window-position=…'] })`. `grabar.sh` ya anticipa el `--lang=es-CL` por los `<input type="date">`.
- Un contexto por actor, como hoy: cada `newContext()` abre su propia ventana.
- El motor ubica las ventanas por CDP (`Browser.getWindowForTarget` + `Browser.setWindowBounds`) (verificar en la versión de Playwright del lockfile):
  - un paso sin `dividir`: la ventana del actor a pantalla completa en el proyector, o centrada con el tamaño de su superficie (teléfono 412×839, escritorio 1600×1000); las demás minimizadas;
  - un tramo con `dividir: ['patrullero', 'operador']`: las dos ventanas lado a lado, con los mismos anchos relativos que calcula `geometriaLienzo`;
  - con dos monitores, el proyector muestra las superficies y la laptop, la consola del presentador.
- A favor: es el sistema real, en vivo, con Reverb empujando la sala; si alguien del público pregunta, se puede tomar el mouse y hacer clic a mano.
- En contra: se ven los bordes de la ventana; el teléfono es una ventana angosta sin el marco de Pixel que tiene el video; el foco del teclado lo puede tomar cualquier ventana (ver b.2).

**B. Un «escenario» en una sola ventana que compone las superficies como el video. Fase 2.**
- Los actores corren **headless**, igual que al grabar. Por cada página se abre el mismo screencast CDP de `pantalla.mjs` (`Page.startScreencast`), pero los cuadros no van a disco: se envían por un socket local a una página `escenario.html`.
- `escenario.html` usa la geometría de `geometriaLienzo()` y el fondo, los marcos y los chips de `renderizarLienzo`, que ya se dibujan con HTML en `src/escenario/lienzo.html`. Los huecos se llenan con `<canvas>`. Queda idéntico al video: marco de navegador con la URL pública `https://seguridad.municipalidadgraneros.cl` (`video.presentacion.url`), teléfono con marco y chip de superficie.
- La tarjeta «usted está aquí» se muestra en vivo con el mismo `src/escenario/superficies.html` de `renderizarMapa`, y la transición 3D sale opcionalmente de `escenario3d.mjs`.
- **No sirven los iframes.** Cada actor necesita su propio `storageState`, `isMobile`/`hasTouch`/userAgent de Pixel 7, geolocalización y permisos, y todo eso es por contexto de Playwright, no por iframe. Además los orígenes cruzados (8071 y 8073) y las cabeceras `frame-ancestors`/`X-Frame-Options` de Laravel y Filament (verificar) lo impedirían.
- A favor: se ve profesional y cabe en un solo proyector; los subtítulos y el lower-third del presentador se dibujan en el escenario sin tocar la app; y se puede **filtrar cuadro a cuadro** (ver c.1).
- En contra: más código, unos 100–200 ms de latencia en JPEG local, y el público ve una imagen del sistema, no ventanas que se puedan tocar. El reenvío de clics del escenario a la página es posible (`Input.dispatchMouseEvent`) pero queda fuera de alcance.

### b.2 Controles del presentador

Un servidor local sin dependencias nuevas (`node:http` + Server-Sent Events para empujar el estado + `fetch` POST para las órdenes) sirve `consola.html` en `http://127.0.0.1:<puerto>`:

- **Teleprompter**: capítulo y paso actuales, el texto de `narrar` del paso actual (grande) y del siguiente (chico), el actor, la superficie, un indicador de «el paso está actuando o está listo», y el tiempo transcurrido comparado con la duración del capítulo grabado.
- **Teclas**, las mismas que mandan los presentadores inalámbricos:

| Tecla | Acción |
|---|---|
| `→` / `PageDown` / `Espacio` | siguiente paso (ejecuta su `hacer`) |
| `←` / `PageUp` | repetir la narración del paso; con Shift, **rebobinar** (ver abajo) |
| `P` | pausa: congela el avance automático |
| `B` / `.` | pantalla negra o portada (tapa el proyector) |
| `R` | reintentar el paso fallido |
| `S` | saltar el paso |
| `C` | modo seguro: reproducir el clip grabado del capítulo |
| `1`…`9` o un menú | saltar a un capítulo |

- **El foco**: en el modo A el clicker escribe en la ventana que tenga el foco, que puede ser la del sistema (un `PageDown` bajaría el panel de Filament). El motor debe volver a poner el foco en la consola después de cada paso, o bien la consola va en el segundo monitor y solo el proyector muestra Chromium (verificar el comportamiento en el escritorio de César). En el modo B esto no pasa: el escenario y la consola son páginas del motor.
- **«Anterior» no puede deshacer**: un paso cambia la base de datos (asignar, confirmar, cerrar el caso). Retroceder de verdad significa volver a sembrar la escena del capítulo y ejecutar en modo rápido, con la ventana tapada, los pasos 1…N-1. Queda para la fase 2, como «rebobinar».

### b.3 Avance: manual o automático

- **Manual** (por defecto en vivo): cada `→` ejecuta el `hacer` del paso siguiente, y el paso queda quieto hasta la próxima tecla. Así el presentador lleva el ritmo y puede responder preguntas.
- **Automático**: reproduce la regla de `grabar()`, es decir, el paso dura `max(pausaMinima, msVoz - consumido)` desde que empezó a actuar. Sirve para un tótem o una sala de espera, o para dejar corriendo un capítulo.
- Un paso ya es la unidad correcta: los guiones están cortados en frases con acción (c06 tiene 10 pasos de una o dos frases cada uno).

### b.4 Narración y subtítulos

- **Opción 1, recomendada para un público en vivo: narra el presentador**, leyendo `narrar` en el teleprompter. Ese texto es exactamente la voz en off que está en `docs/manual/guion-tutorial.md`, así que no hay que escribir nada nuevo.
- **Opción 2: audio pregenerado.** La síntesis en vivo no sirve: el propio `grabador.mjs` dice que en CPU *«cada locución tarda decenas de segundos»*. Hay que agregar `demo vivo --preparar`, que sintetiza todo con `crearVoz(config.voz)` (Kokoro `ef_dora`, con Piper de respaldo) y deja un **caché persistente** por hash de `motor|voz|velocidad|texto`. Hoy `src/voz/proceso.mjs` usa un `mkdtemp` por corrida que `voz.limpiar()` borra al terminar, así que no sirve como caché. En vivo la consola reproduce el `.wav` con `<audio>` al empezar cada paso.
- **Subtítulos**: en el modo B, un overlay del escenario con el `narrar` del paso. En el modo A, solo el teleprompter; no conviene inyectarlos en la página del sistema porque se mezclarían con la UI y con el lower-third.
- Idea para evaluar: sacar el audio de cada paso del MP4 ya grabado, cortándolo por las cues del `.vtt` del capítulo. Así sería exactamente la voz publicada y no habría que sintetizar nada. El problema es que ese audio trae mezclados los clics de `mezcla.mjs` (verificar si las cues corresponden 1:1 con los pasos).

### b.5 Pantalla dividida, acercamientos y resaltados

- `dividir` sigue siendo un dato del paso. El ejecutor ya abre los dos contextos antes de actuar y avisa si el otro está en `about:blank`, y el modo en vivo reutiliza eso sin cambios. Lo nuevo es solo el **diseño de pantalla**: dos ventanas lado a lado en el modo A, o dos huecos del lienzo en el modo B.
- Los tramos divididos que hay: c03, c04, c07, c09, c10, c11, c14, c17a, c17b (patrullero/operador, vecina/operador, afectado/operador, operador/supervisor).
- `acercarA`, `enfocar`, `resaltar`, `anotar` y `presentar` no cambian: actúan dentro de la página.

### b.6 Velocidad humana

- Ya está en los valores: `msCursor` 260 ms (valor del motor en `configurar.mjs`), el `tipear` de los helpers con 45 ms por tecla (`pressSequentially`) y las pausas cortas de los helpers.
- Propuesta: un bloque `vivo: { velocidad: 1 }` en la config que multiplique `msCursor` (`configurarCamara`) y un `slowMo` de Playwright solo en vivo, para ensayar más lento sin tocar los guiones.

### b.7 Siembra entre corridas y por capítulo

- Cada capítulo declara su escena (`export const escena = 'inicio' | 'apertura' | 'asignado' | 'en-sitio' | 'resuelto' | 'respondido'`), y `grabar.sh` la pasa como `DEMO_ESCENA`. **No es monótona**: c03 y c04 usan `apertura`, c05 y c06 `inicio`, c07 y c08 `asignado`, c09 de nuevo `inicio`, y así. Por eso el modo en vivo **siembra antes de cada capítulo** con su escena, igual que las grabaciones que armaron `tutorial-completo.mp4`.
- **Problema concreto**: `demo.config.mjs` calcula `sembrar` **al cargarse**, leyendo `process.env.DEMO_ESCENA`. Cambiar la variable a mitad de la corrida no sirve. Hay dos soluciones:
  - (i) en el motor, aceptar `sembrar` como función, `sembrar: ({ escena }) => \`… --escena=${escena} …\``, sin romper el string actual;
  - (ii) que el runner vuelva a importar la config con un parámetro que evite el caché del import.

  Recomiendo (i).
- `cargarGuion` del CLI solo toma el `default` del módulo. El runner tiene que leer también `escena` del namespace, o el maestro (ver d) la declara por capítulo.
- **Lo que la siembra no deshace**: `restaurarPanel()` en c01 y c19 (*«Lo que se crea o cambia acá el sembrado no lo borra»*) y `borrarIncidenteDelCapitulo()` en c10, que se ejecuta en el **último paso**. Si en vivo se salta o se aborta ese capítulo, la limpieza no ocurre. Propuesta: que el guion exporte un `limpiar()` opcional y que el runner lo llame siempre, en un `finally` por capítulo.
- El tiempo de siembra (docker exec artisan + `sesiones-web.mjs`, que no reloguea si `sesionSigueViva`) se tapa con la portada o la tarjeta «usted está aquí» mientras el presentador introduce el capítulo. Hay que medir cuánto tarda (verificar; estimo entre 10 y 40 s).
- Existe la opción de «corrida continua» sin volver a sembrar (el caso avanza con las acciones reales, como dice el comentario de `sembrar`). Solo sirve para tramos seguidos con la misma escena, y el orden c09 → `inicio` la rompe. No la recomiendo como modo por defecto.

### b.8 Si un paso falla en vivo

El ejecutor ya lanza `guion "…", escena "…", paso N (actor "…"): …` con `{ cause }`. En vivo, `alFallar` no debe cerrar el navegador (hoy el `finally` de `grabar()` hace `navegador.close()`). Lo que debe hacer:

1. **Tapar** en el acto el panel afectado con `cubrir(page)` de `privacidad.mjs` o con la portada, y mostrar el error solo en la consola.
2. Ofrecer tres opciones:
   - **Reintentar (`R`)**: vuelve a ejecutar el `hacer`. Es seguro porque los helpers esperan estados (`exigir`, `exigirEnPantalla`, `waitFor`), aunque un `pulsar` que sí alcanzó a enviar podría duplicar una acción (verificar caso por caso: `enviarModal`, asignar, pánico).
   - **Saltar (`S`)**.
   - **Reiniciar capítulo**: siembra de nuevo y parte del paso 1.
3. **Modo seguro (`C`)**: reproduce el MP4 grabado de ese capítulo (`demo/salida/final/<guion>/<guion>.mp4`, lo que usa `montar-curso.mjs`). Si se puede, arranca en el paso que falló usando la cue correspondiente del `.vtt` (verificar la correspondencia entre cues y pasos). En el modo B se reproduce dentro del mismo escenario; en el modo A, en una ventana a pantalla completa. Al terminar el clip, el runner siembra el capítulo siguiente y sigue en vivo.
4. Timeouts: los helpers esperan hasta 20 s (`exigir`, `mostrar`, `enfocar`). En vivo son largos. Propuesta: `vivo.timeoutPaso` (por ejemplo 8 s) que, al vencerse, pasa a la consola con la opción de ir al clip. Esto sin cambiar los guiones: se usa `page.setDefaultTimeout` por contexto, pero **los timeouts explícitos de los helpers lo ignoran** (verificar cuáles pesan).

---

## (c) Requisitos y riesgos

### c.1 Datos y entorno (Ley 21.719)

- **Nunca en producción.** El modo en vivo pasa por el mismo `exigirEntornoDeDesarrollo()`, que exige `DEMO_ENTORNO` o `APP_ENV` declarados como desarrollo y **niega** cualquier host público. `DEMO_FORZAR=1` no debe usarse nunca en una presentación.
- **Recomendado: el stack local en la laptop del presentador**, con app en 8071, Reverb en 8080, worker, MariaDB en 8072 y el bundle del APK en 8073, sembrado con `demo:preparar-contexto` (datos 100 % ficticios: RUT inventados, `@seguridad.test`, patentes «ZZ»).
- Un «servidor de demo» en la red municipal también pasaría el filtro de host, porque sus rangos privados no son públicos. Pero el propio motor advierte que *«la VPN y los sistemas en producción usan los mismos rangos privados»*: un error en `BASE_URL` apuntaría a producción y solo lo frenaría la declaración de entorno. Si se hace, que sea en una VM aislada con su propio `APP_ENV=local` y sin ninguna ruta a la isla de producción.
- **El portero en vivo no previene, solo avisa.** Al grabar, `exigirUnaSolaPersona` aborta y el video no sale, así que protege el resultado. En vivo, cuando se ejecuta al final del paso, **el público ya vio la pantalla**. La protección real en vivo es que los datos sean ficticios y que el entorno sea local. Igual conviene conservar el chequeo: si falla, tapa el panel y avisa en la consola. En el modo B se puede adelantar y revisar **antes de reenviar los cuadros**. La lectura del DOM toma 4–6 ms según `grabador.mjs`, así que cabe algunas veces por segundo (verificar el costo real con la sala abierta).
- Los interruptores (`--interruptores`) quedan encendidos solo en local. En una presentación hay que decir lo que ya dice el guion: la grabación de audio en terreno (c14) y `difuminado-de-caras` siguen apagados en producción hasta que Jurídica los apruebe.

### c.2 Red y Reverb

- Todo corre en loopback. `servir-terreno.mjs` reenvía `/api` y `/broadcasting` al 8071 desde el mismo origen, pero **el WebSocket de Reverb no pasa por el proxy** (lo dice su cabecera). Si Reverb o el worker se caen, la sala no se entera del aviso ni del pánico. El runner debe comprobar 8071, 8080 y 8073 antes de empezar (lo mismo que hace `grabar.sh` con 8073 usando `/dev/tcp`).
- **El mapa de la sala**: si sus teselas vienen de internet (OSM u otro), en un auditorio sin red el mapa sale gris (verificar qué proveedor de teselas usa la sala y si existe un caché local).
- La voz pregenerada y el motor funcionan sin red: `HF_HUB_OFFLINE=1`, los pesos están en `~/.cache/demo-engine`.

### c.3 APK: navegador o emulador

- Lo que ya funciona: el bundle `capacitor-www/` en Chromium con Pixel 7 y el puente simulado `telefonoSimulado()` (GPS, cámara sintética, grabación con tono de 3 s). Se reutiliza tal cual.
- Lo que no se ve en el navegador: `guion-tutorial.md` §5 lista la notificación con el teléfono bloqueado, «Cómo llegar», el permiso «Permitir todo el tiempo», la vibración del pánico, el bip de grabación, el dictado real y la patente por visión.
- En vivo hay dos caminos: (a) intercalar esos clips de teléfono real como pasos de tipo «clip», que ya existen como capítulos `fuente: 'video'` en `grabarCurso`; o (b) un teléfono Android real o un emulador con el APK, reflejado con `scrcpy` como otra ventana. La opción (b) es más vistosa pero frágil, porque el APK de verdad tendría que llegar al backend local. **Para el MVP: navegador y clips.**

### c.4 El reloj real

- La siembra es relativa a «ahora» (turnos de tres horas, avisos de hace minutos) y la voz cuenta un día de trabajo. Por eso `grabar.sh` se niega a correr fuera de 09:00–19:00. En vivo aplica lo mismo, con un matiz: si la presentación es a las 18:30, a mitad del curso la sala va a mostrar una hora de tarde mientras la voz habla de la mañana. El runner debe repetir el aviso de `grabar.sh` (con `DEMO_HORA_LIBRE=1` como escape) y mostrar en la consola la hora que va a verse.
- Congelar el reloj exige mover el del navegador (`page.clock`) **y** el del servidor, lo mismo que ya descartó `grabar.sh`. Fuera de alcance.
- El pánico sembrado ya está resuelto. c10 igual comprueba al empezar que no haya otro pánico abierto y, si lo hay, lanza el error *«volver a sembrar»*; en vivo eso se muestra como la opción «Reiniciar capítulo».
- `folio()` usa el año en curso: sin riesgo.

### c.5 Consumo

- Hasta 5 contextos de Chromium a la vez: en c07 están el patrullero, el operador y la vecina, y la sala es React con mapa y tiempo real. A eso se suma el stack Docker. **No hace falta TTS en vivo** si se pregenera. Mínimo razonable: 16 GB de RAM y 4 núcleos (verificar en la laptop de César).
- Las llamadas `docker compose exec … tinker` dentro de `hacer`, como `reportarPosicion()` en c06 o `artisan()` en `_comun.mjs`, tardan 1–3 s cada una (verificar). Al grabar quedan escondidas por la voz; en vivo se notan como una pausa.

### c.6 Otros riesgos

- **Límite de ingresos**: 50 por cuenta al día (limitador `credenciales`). Si se ensaya muchas veces con `--forzar`, se bloquea el login unas 21 h, como ya pasó según `sesiones-web.mjs`. El runner **nunca** debe forzar el relogueo.
- **Foco y clicker** en el modo A (ver b.2).
- **Resolución del proyector**: el viewport de escritorio está fijado en 1600×1000 (`video.ancho/alto`). En un proyector de 1280×720 hay que escalar la ventana (`--force-device-scale-factor`) o usar el modo B, que escala el lienzo.
- **Linux con escritorio**: el modo headed necesita un display. Hoy todo corre headless, incluso fuera del sandbox (verificar en qué máquina se va a presentar).

---

## (d) Plan por fases

### Fase 0 · hoy (0–½ día): ver (e)

### Fase 1 · MVP «demo vivo» con ventanas reales: **4–5 días**

Qué entra:

1. `src/ejecutor.mjs`: `ejecutarGuion()` extraído del bucle de `grabar()`, con los ganchos, sin cambiar lo que se graba. `grabador.mjs` pasa a usarlo. Pruebas: `npm test` completo, más una prueba nueva del ejecutor contra `pruebas/juguete/servidor.mjs`. *(1–1,5 días)*
2. `src/vivo/index.mjs` → `vivo({ config, maestro, desde })`:
   - Chromium headed con `--lang=es-CL`, un contexto por actor mediante `opcionesDeContexto`.
   - `src/vivo/ventanas.mjs` ordena las ventanas (una, o dos con `dividir`) por CDP `Browser.setWindowBounds`.
   - Avance manual o automático; siembra por capítulo con `sembrar({ escena })`; `limpiar()` en `finally`.
   - Comprobación previa: `exigirEntornoDeDesarrollo`, los puertos 8071, 8080 y 8073, la hora, y que existan las sesiones (sin forzar).

   *(1,5 días)*
3. `src/vivo/control.mjs` + `src/vivo/consola.html`: servidor en `127.0.0.1` con SSE y POST, teleprompter, teclas y clicker, menú de capítulos, pantalla negra, reintentar, saltar, reiniciar capítulo y **clip de respaldo** (reproduce `<guion>.mp4` en una ventana a pantalla completa). *(1–1,5 días)*
4. `cli.mjs`: orden `demo vivo [maestro] [--desde=07] [--auto] [--velocidad=0.8]`. `src/configurar.mjs` acepta `sembrar` como función y un bloque `vivo` opcional. `docs/VIVO.md`. *(½ día)*

Queda fuera del MVP: la voz pregenerada (el presentador narra), el escenario compuesto, rebobinar y el filtro de privacidad por cuadro.

**Cambios en el sistema (Seguridad Graneros), en el MVP:**

- `demo/guiones/curso.mjs` **(nuevo)**: el maestro, con `capitulos: [{ id, guion, titulo, superficie, escena }]`. Hoy esa lista está hardcodeada en `tools/demo/montar-curso.mjs` (`CAPITULOS` y `CURSOS`). Hay que moverla al maestro para que la importen `montar-curso.mjs` y `demo vivo`, y así una sola lista sirva a los dos. Los cursos por rol (`curso-operador`, etc.) quedan como presentaciones en vivo por rol: `demo vivo curso --rol=operador` (verificar la sintaxis final).
- `demo.config.mjs`: `sembrar: ({ escena = 'inicio' } = {}) => \`${DOCKER} demo:preparar-contexto --interruptores --escena=${escena} && node tools/demo/sesiones-web.mjs\``, conservando `DEMO_SEMBRAR` como override, más un bloque `vivo` con velocidad y timeout.
- `export function limpiar()` en c01 y c19 (`restaurarPanel`) y en c10 (`borrarIncidenteDelCapitulo` del folio creado). Es mover código que ya existe.
- `tools/demo/vivo.sh` **(nuevo)**, hermano de `grabar.sh`: mismo `flock` (en vivo y grabando se pisarían la base), levanta `servir-terreno.mjs`, exporta `LANGUAGE`/`DEMO_ENTORNO=local` y hace la comprobación de hora.
- **Los 23 guiones no se tocan.** `hacer(page, { config })` ya es agnóstico. Los `waitForTimeout` (unos 130, casi todos pausas de 250–1.500 ms para el ritmo del video) y los `.catch(() => {})` (unos 60, casi todos en esperas «suaves» como `networkidle`, `waitFor hidden` o cerrar avisos, seguidos de un `exigir` que sí falla) funcionan igual en vivo. Si se quiere, `hacer` puede recibir `{ config, vivo: true }` para acortar algunas pausas en vivo, sin obligación.

### Fase 2 · escenario compuesto y respaldo fino: **4–6 días**

- `src/vivo/escenario.mjs` + `src/escenario/vivo.html`: actores headless, screencast CDP en streaming (reutilizando `pantalla.mjs` con un destino distinto al disco), lienzo con `geometriaLienzo` y marcos o chips, tarjeta «usted está aquí» en vivo (`superficies.html`), subtítulos en overlay y portada. *(2–3 días)*
- Voz pregenerada: `demo vivo --preparar` con caché persistente en `src/voz/` y reproducción sincronizada con el paso. *(1 día)*
- Filtro de privacidad por cuadro en el escenario, y clip de respaldo que empieza en el paso que falló (por cue del `.vtt`). *(1 día)*
- Rebobinar: siembra el capítulo y ejecuta los pasos 1…N-1 en modo rápido con el escenario tapado. *(½–1 día)*

### Fase 3 · opcional: **2–3 días**

- `demo vivo --ensayo`: corre todos los capítulos headless, sin pausas, y deja un informe de qué paso falló y cuánto tardó cada siembra. Conviene hacerlo el día anterior a cualquier presentación.
- Clips nativos (`guion-tutorial.md` §5) como pasos `{ clip: 'demo/clips/…mp4' }` intercalados, o `scrcpy` de un teléfono real como otra superficie.
- Control desde el teléfono del presentador. Ojo: exponer la consola fuera de loopback exige un token; en el MVP queda solo en `127.0.0.1`.

**Total realista**: MVP presentable en una semana; versión «igual al video» en dos a dos semanas y media.

**Versión del motor**: publicar como **v1.15.0** (una orden nueva y `sembrar` como función, compatible hacia atrás). Antes, cerrar y taggear la 1.14.1 de develop, y actualizar la URL del tag en el `package.json` del sistema.

---

## (e) Si necesitas presentar ya

**1. Reproducir los clips con control manual. Cero código, sirve hoy.**
- `tutorial-completo.mp4` y los cursos por rol (`curso-operador.mp4`, etc.) que genera `node tools/demo/montar-curso.mjs` ya traen **marcadores de capítulo**: `pegarCapitulos` los incrusta con `ffmetadata` + `-map_metadata`, en `src/curso.mjs`. También traen el `.vtt` combinado y el índice `.md`.
- Con **mpv**: `mpv --fs --sub-file=tutorial-completo.vtt tutorial-completo.mp4`. `PageUp`/`PageDown` saltan de capítulo (son las mismas teclas que manda un clicker), `Espacio` pausa y `v` muestra u oculta los subtítulos. VLC también navega por capítulos desde el menú.
- Para una audiencia por rol, se usa el curso de ese rol.
- Para preguntas en vivo: pausa en mpv, se cambia a un Chromium con la sesión del actor en el stack local ya sembrado, se muestra a mano y se vuelve al video.
- Requisito: tener los MP4 en `demo/salida/final/` de tu máquina. En esta copia no hay `demo/salida/` (está en el `.gitignore`), así que no pude confirmar qué capítulos están grabados (verificar).

**2. Ensayo «a ciegas» con `grabar.sh` en headed. Un cambio de una línea, no es una presentación.**
- `grabador.mjs` lanza `chromium.launch()` fijo en headless. Con una variable, `chromium.launch({ headless: process.env.DEMO_HEADED !== '1', args: ['--lang=es-CL'] })` (como parche local en `node_modules` o como parte de la 1.14.2), `DEMO_HEADED=1 tools/demo/grabar.sh c06-asignar inicio` muestra las ventanas mientras graba.
- Limitaciones: igual sintetiza todas las voces **antes** de empezar (minutos en CPU), igual graba y monta el MP4, las ventanas se abren una encima de otra sin ordenar, no hay controles ni audio en vivo, y un error cierra todo.
- Sirve para ensayar o mostrar a una persona «esto lo hace solo», no para un auditorio.

**Recomendación inmediata**: para una presentación esta semana, usar la opción 1 (mpv + los cursos por rol + el stack local listo para preguntas). En paralelo, arrancar la fase 1. El `demo vivo` del MVP pasa a ser el camino principal, con el clip de la opción 1 como respaldo dentro de la misma herramienta.
