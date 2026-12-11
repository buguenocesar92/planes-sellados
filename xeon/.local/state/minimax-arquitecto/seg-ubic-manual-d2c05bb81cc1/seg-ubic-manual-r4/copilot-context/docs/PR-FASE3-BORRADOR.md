# Borrador del cuerpo del PR — Fase 3

Para abrir el PR de `fase3-t1-revocar` contra `develop`. **Es un borrador**: pégalo, recórtalo y
cámbiale lo que no te calce. No se publica solo.

> Título sugerido: **La app de terreno en React dentro de un APK firmado, y el retiro de la PWA (Fase 3)**

---

Tercera y última fase de la nivelación de `seguridad-graneros` con el stack del scaffold. Saca al
patrullero del navegador y lo mete en una **app instalada**: React sin Inertia dentro de un APK de
Capacitor, con la PWA de terreno retirada y una lápida que desinstala el service worker viejo de
los teléfonos que lo tengan.

**Esta rama no se despliega sola.** Trae 102 commits sobre `develop` y toda la Fase 3, pero el
merge a `main` está detrás de la puerta de `docs/PENDIENTE.md`: la lápida tiene que llevar 30 días
en producción, el APK firmado tiene que estar instalado en **todas** las patrullas y los tokens
viejos revocados. Lo que sí hay que desplegar **antes**, por cherry-pick, son los cambios de
servidor de `docs/DESPLIEGUE-POST-MAIN.md` §7 — y eso lo pides tú.

## Qué trae

- **`resources/app-terreno/`: la única superficie del patrullero.** React 19 + TypeScript **sin
  Inertia**, cliente puro con Bearer, sin props, sin sesión y sin Ziggy. Se compila aparte del
  build de Laravel (`npm run app:build` → `capacitor-www/`). Cero dependencias nuevas.
- **La PWA retirada con lápida.** `/terreno`, `/offline`, el manifiesto, `TerrenoController`,
  `resources/js/terreno*.js` y `PoliticaConAlpine` se borraron a propósito. `public/sw.js` **sigue
  existiendo** y ya no intercepta nada: borra las cachés y se da de baja. Se borra en un commit
  posterior, cuando lleve ≥30 días desplegada, y el mensaje de ese commit lo tiene que decir.
- **Revocación de tokens desde consola**: `terreno:revocar-tokens` con `--patrullero`,
  `--dispositivo`, `--seco`, `--motivo`, `--por` y `--forzar`. Revoca sólo los tokens con la
  habilidad `terreno` **escrita** (un comodín `['*']` de otro sistema no cae), no cierra turnos,
  y barre una segunda vez para cerrar la ventana entre el conteo y el borrado.
- **Versionado y firma del APK** (`.github/workflows/apk.yml`): `versionCode`/`versionName` salen
  de la etiqueta `vMAYOR.MENOR.PARCHE`; sin los cuatro secretos `ANDROID_*` la release **falla a
  propósito**; el propio workflow verifica firma, `versionCode` y que no sea depurable. El
  servidor de una release está **clavado** al host de producción, y en el APK firmado la
  dirección **ya no se puede editar desde el teléfono**.
- **E2E sobre el APK en un emulador Android** (`e2e/android/`, job `e2e-android`), más las pruebas
  del bundle que corren **sin Laravel ni base de datos** como paso propio del job `e2e`.
- **`es_mixto` en la API del turno**: la app sólo ofrece «Cursar infracción» con Carabineros a
  bordo, y sin ese dato no sabe si el intento va a fallar.
- Todo lo que salió de las revisiones (abajo), que terminó siendo la mitad del trabajo.

## Defectos encontrados y arreglados en el camino

Lo encontró la verificación, no el plan, y cada uno tiene su prueba en rojo primero.

**La cola sin conexión — los cinco hallazgos altos de la revisión del cliente:**

- `encolar()` no tenía exclusión mutua: dos acciones simultáneas (el vigilante GPS encola un punto
  cada 25 m mientras el patrullero toca «En sitio») dejaban **una sola** guardada.
- `vaciarCola()` no era reentrante: dos vaciados a la vez mandaban todo dos veces, y un `POST
  panico` **crea un incidente** — pánicos duplicados en el tablero de despacho.
- Lo que se encolaba **durante** un vaciado se destruía al terminar.
- El pánico no tenía prioridad: FIFO estricta, así que detrás de cientos de puntos de GPS de una
  hora sin cobertura podía tardar minutos en llegar a la central.
- Si el almacén fallaba (cuota llena, fotos de 300–550 kB), la acción se perdía **sin un aviso en
  pantalla**.

**El pánico, que es lo que no puede fallar:**

- Sin posición conocida, el pánico **se perdía**: el cliente mandaba el cuerpo vacío confiando en
  la última posición del vehículo, el servidor respondía 422 y —como un 422 no se reintenta— el
  aviso de emergencia se descartaba y no quedaba en ninguna parte. Arreglado en los dos lados: el
  cliente adjunta la posición con su propio tope de 3 s y, si la rechazan, **reencola sin
  coordenadas** en vez de repetir el mismo cuerpo; el servidor crea el incidente sin coordenadas y
  marcado `sin_precisar`, con «SIN POSICIÓN CONOCIDA: ubícala por radio» en la descripción.
- El incidente del pánico nacía `pendiente` con el `turno_id` escrito a mano, sin `asignado_en` y
  sin historial: la tarjeta aparecía en el teléfono **sin un solo botón** mientras el operador la
  veía en «Esperando patrulla». Ahora pasa por el `Despachador` y queda **asignado** a quien
  apretó. *Va en commit propio porque es una decisión de flujo: ver abajo.*
- `await vibrarToque()` estaba **antes** del `try`: si el plugin háptico no contestaba, el pánico
  no salía ni se encolaba.
- El pánico quedaba **bajo el velo** del diálogo de infracción.

**Seguridad:**

- `POST /api/terreno/token` **delataba credenciales válidas del panel**: comprobaba la contraseña
  antes que el rol y contestaba 403 con rol ajeno y 422 con credencial mala, así que el 403 sólo
  aparecía cuando la contraseña era la correcta — en un endpoint que a propósito no pide segundo
  factor. Ahora el rol se comprueba dentro del mismo `Timebox` y **todo rechazo responde el mismo
  422**.
- Un barrido de contraseñas contra esa ruta **no dejaba rastro**: no pasa por `Auth::attempt`, así
  que nunca disparaba el evento del que vive el listener de `/login`. Ahora se registra con
  `ip_hash` (HMAC), sin correo, sin contraseña y sin nombre de dispositivo.
- El `throttle:5,1` por IP daba **429 al sexto teléfono** que reingresara: todos salen por el
  mismo CGNAT de la operadora, y el peor momento para eso es justo la ventana de revocación.
  Reemplazado por un limitador nombrado de 30/min por IP **más 5/min por cuenta** — aflojar la IP
  no abre la fuerza bruta porque el tope por cuenta no cambia aunque el atacante rote de dirección.
- El campo «Servidor» del ingreso **deshacía en el teléfono** la reja de compilación del APK
  firmado: bastaba abrirlo y apuntar la app a otro sitio. En release ya no se ofrece, y la
  dirección guardada **se revalida al leerla**.
- Una foto de procedimiento con coordenadas de París se guardaba: era el único endpoint con
  coordenadas sin el bbox de la comuna, y esa foto es evidencia del expediente.
- El rastro GPS reenviado desde la cola se sellaba con **la hora del servidor**: hasta 500 puntos
  de horas atrás quedaban registrados «ahora» y el tablero dibujaba la patrulla donde ya no
  estaba. Ahora la ubicación acepta `capturado_en`, lo valida contra el reloj y contra el inicio
  del turno, y `ultima_*` **sólo avanza**.
- El `logcat` del emulador se publicaba 7 días como artefacto **con el Bearer del patrullero
  dentro**. Los cuatro secretos `ANDROID_*` los alcanzaba cualquiera con permiso de push. Un
  keystore dejado por un `assembleRelease` local no estaba ignorado. Una release aceptaba
  cualquier subdominio de la Muni, así que un despacho a mano producía un APK **firmado** mandando
  credenciales y GPS al servidor de pruebas.

**La revocación en pleno turno, que es literalmente lo que va a pasar el día del despliegue:**

- Con acciones encoladas, revocar hacía que los 401 **descartaran la cola en silencio**; la
  pantalla seguía medio minuto diciendo «Sin señal» y caía al ingreso con ese mismo aviso viejo,
  sin decir nunca que la sesión había sido revocada. Ahora el 401 detiene el vaciado **sin tocar
  la cola**, cierra la sesión en el acto y dice cuántas acciones se perdieron, para que se repitan
  por radio.
- Un `--dispositivo` mal escrito **revocaba cero y decía «listo»** — en una revocación de urgencia
  por teléfono perdido, el operador se iba tranquilo con el token vivo 30 días.
- Y al revés: revocaba **de más**, porque `can('terreno')` da `true` para un token comodín `['*']`
  de otro sistema.
- `--dispositivo` era insensible a mayúsculas por la colación de MariaDB: `PIXEL-PATRULLA-3`
  borraba el token de `pixel-patrulla-3`, que es **otro teléfono**.
- La traza no decía quién revocó; y cuando se añadió, decía `ejecutado_por: desconocido`
  **dentro del contenedor**, que es donde corre producción.
- Un token emitido entre el barrido y el borrado sobrevivía.

**Candados que estaban en verde sin comprobar nada** (la familia de defectos más cara de todas,
porque el CI decía que sí):

- Dos candados del ecosistema pasaron a recorrer **conjuntos vacíos** al retirar la PWA, y
  `phpunit.xml` no tiene `failOnRisky`, así que nadie lo veía.
- Los candados de canales de broadcasting cambiaban el driver **después** del boot: con el
  broadcaster `null` cualquier canal se firmaba y `assertForbidden` pasaba con cualquier cosa.
- Ocho aserciones de Pest con el mensaje puesto en un argumento que no es mensaje: `not->toContain`
  con un tercer argumento **pasa siempre, sin comprobar nada**.
- Las 22 pruebas E2E del bundle **no las corría nadie en CI**, y eran los candados de dos defectos
  reales de esta misma rama.
- El filtro `cambios-terreno` dejaba fuera el arnés del APK y fallaba hacia «no correr».
- El candado de tiempos del token de terreno era **flaky y hueco a la vez**: comparaba el promedio
  de 5 muestras contra una cota absoluta de 30 ms, y el defecto que existe para cazar produce una
  diferencia de ~1,3 ms. Reescrito como razón entre medianas (cota 1,05), comprobado en rojo
  quitando el `Timebox` del controlador — sin subir ningún timeout y sin tocar el controlador.

**Interfaz y accesibilidad:** desborde a 150 % y 200 % de texto en 390 px; `salir()` no borraba
nada si un paso lanzaba (Ley 21.719) y una cola o un GPS en vuelo podían resucitarla después; una
patrulla en bicicleta no podía cerrar turno porque el cliente exigía odómetro que el servidor tiene
`nullable`; la cabecera decía «EN LÍNEA» sin señal; con un incidente en curso la patrulla se
pintaba «Fuera de servicio»; los botones de foto se ofrecían fuera del APK y al tocarlos salía el
error crudo del plugin; el voseo del servidor salía tal cual en el teléfono; sin señal sólo se
podía avanzar un paso y cada toque repetido encolaba un duplicado; y el tipo «Pánico de patrulla»
**se le ofrecía al vecino** en el formulario de denuncia después del primer pánico.

## Verificación

Sobre `5d5a397`, árbol limpio:

- **Pest 1546 pasan · 8 saltadas · 0 fallos · 0 errores · 0 risky** (cuatro corridas; las tres
  previas al último commit, idénticas: `tests="1552" assertions="5197"`).
- **PHPStan** nivel 8: `[OK] No errors` sobre 232 archivos. **Pint**: `passed`.
- **Vitest**: 45 archivos, **431 tests**, 0 fallos. **`tsc --noEmit`**: sin salida, `EXIT=0`.
- **`node --test tests/js/*.test.js`**: 83 pass · 0 fail (15 suites).
- **E2E web**: 137 passed · 1 skipped · 1 flaky (`auth.setup`, el de la línea base).
  **E2E del bundle de terreno**: 25 passed.
- **`npm run app:build`**: 94 módulos → `capacitor-www/`. **`npm run build`**: 13 entradas.
- **gitleaks** sobre la rama: `no leaks found`. Autoría única, **cero atribución a IA**.
- `denuncia-en-react` y `consola-operador` quedan **apagadas**.

Y dos huecos de cruce cliente↔servidor que ninguna de las dos suites medía, con su test nuevo:
la marca `capturado_en` que manda el teléfono (`toISOString()`, UTC con milisegundos y `Z`) nunca
la había visto la suite de PHP, que la armaba con otro formato; y el pánico **sin coordenadas** —el
camino real de la emergencia con el GPS sin fijar— podía volver a nacer sin asignar con las dos
suites en verde, porque el test que lo cubría sólo miraba `turno_id`, que es justo el campo que el
defecto viejo también escribía.

## Lo que NO se ejecutó

Nada de esto se pudo hacer desde el entorno de desarrollo, y conviene decirlo entero:

- **El APK nunca se compiló ni se instaló**: sin emulador y sin teléfono en la máquina. El GPS de
  fondo con la pantalla apagada, la cámara real, las notificaciones y el háptico **no se midieron**.
- **`apk.yml` y el job `e2e-android` nunca han corrido.** Todo lo que se revisó del CI es lectura
  de YAML. Falta además **crear el environment `apk-firmado` en GitHub** con revisores
  obligatorios: mientras no exista, GitHub lo crea solo **sin reglas** y la reja no está aunque el
  YAML la nombre.
- **No se desplegó nada.** El comando de revocación, la lápida y `es_mixto` no han tocado
  producción; el dominio de producción **todavía no resuelve**, así que un APK de release
  compilado hoy no llega a ninguna parte.
- **Ningún lector de pantalla real** (sólo el árbol de accesibilidad), y los estados de interfaz
  nuevos de los últimos arreglos no tienen medición de contraste ni capturas.
- **El `REVERB_HOST` real del VPS sigue sin verificarse**: el candado de la rama corre contra el
  entorno de test, no contra el `.env` de producción.

**La secuencia completa de despliegue, con comandos, qué comprobar y cómo volver atrás en cada
paso, está en `docs/DESPLIEGUE-POST-MAIN.md`** (rama `fase3-comandos-post-main`). Ahí está también
por qué los cherry-picks de servidor van **antes** de repartir el APK, y los `<PENDIENTE>` que
faltan por completar.

## Decisiones que quedan abiertas

Ninguna es un defecto que se arregle solo; todas necesitan que decidas tú
(`docs/PENDIENTE.md` §j, más lo que salió después):

1. **El pánico deja el incidente ASIGNADO a la patrulla que lo dispara.** Es la única decisión de
   producto que viaja en esta rama y va en commit propio, `1164b90`, para que se revierta sola:
   `git revert 1164b90`. Si lo reviertes, el pánico vuelve a nacer `pendiente` **con `turno_id`
   escrito a mano**, sin `asignado_en` ni historial, y la tarjeta vuelve a quedarse sin botones en
   el teléfono. El revert aplica limpio, pero borra `PanicoQuedaAsignadoTest` y deja en rojo el
   test de cruce, que es posterior: hay que ajustarlo a mano.
2. **Confirmar una denuncia se hace con el botón «Desasignar»** (viene de la Fase 2). Un operador
   nuevo no lo descubre. Decidir si se agrega una acción «Confirmar el aviso» propia y si el
   Tablero lleva a ella. No se implementó a propósito: cambia el vocabulario del panel.
3. **El servidor no rechaza un APK viejo por versión.** Mientras no exista, revocar no impide que
   un APK de depuración vuelva a ingresar con la contraseña y obtenga otro token. Implica versionar
   la API.
4. **`file_paths.xml`** declara `external-path path="."` (plantilla de Capacitor; la app no usa el
   `FileProvider`). Acotarlo o quitarlo es cambio de APK, no de servidor.
5. **Sin pinning TLS** en la app. Hoy lo mitiga la ausencia de `network_security_config`: es
   endurecimiento, no un agujero abierto.
6. **Las fotos no se limpian de EXIF.** Hoy sólo las ven usuarios autorizados y la foto ya lleva
   sus coordenadas aparte; pero si se descargan o se adjuntan a un oficio, el EXIF viaja con ellas
   (Ley 21.719, minimización).
7. **`REVERB_HOST` en producción**: si devuelve el nombre interno de Docker, el teléfono nunca abre
   el WebSocket y la patrulla deja de recibir asignaciones **sin que nada falle a la vista**.
8. **`--dispositivo` no sirve para apuntar a un teléfono** mientras la app mande siempre el nombre
   `app-terreno`. Arreglarlo de raíz es tocar el cliente; por ahora el alcance de un teléfono es
   `--patrullero=<correo>`.
9. **`failOnRisky="true"` en `phpunit.xml`**: la suite está en 0 risky y es el momento exacto de
   añadirlo. Es una línea, y es la prevención durable de toda la familia «candado en verde que no
   comprueba nada».
10. **`Denuncia.test-*.js` de 454 kB en el bundle de producción**: el glob de páginas empaqueta un
    test (viene de la Fase 2).

> El ítem «avance optimista de la tarjeta sin señal» que `docs/PENDIENTE.md` §j.2 todavía lista
> como decisión **ya está implementado** (`902843c`): ese documento quedó escrito antes del
> arreglo. Conviene cerrarlo al mergear.
