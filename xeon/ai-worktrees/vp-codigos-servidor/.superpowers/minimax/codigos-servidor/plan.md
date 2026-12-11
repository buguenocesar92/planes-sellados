# Plan: integrar graneros/develop en la rama del PR #119 (códigos de autorización emitidos por el servidor) y alinear la callable y el panel con la revocación de sesión

## Objetivo
La rama `feature/claude-codigos-servidor-develop-20261206` sale de `graneros/feature/claude-codigos-servidor-20261120`
(PR #119, commits `c1c3893d 9d0b2812 dfe78dbf aec74078`). #119 mueve la emisión del código de autorización al
servidor: callable `emitirCodigoAutorizacion` (App Check + MFA, 6 dígitos con `randomInt`, `create()` con 5
reintentos) y reglas con `codigos_autorizacion` `allow create: if false`. Cierra un oráculo: con `allow create` en el
cliente, crear un id inexistente se aceptaba y uno existente se rechazaba (era un update), así que un autorizador
sabía qué códigos ajenos existían.

`graneros/develop` (ref local `22480c280c469b6af5caad313c205610b32fad68`, ~240 commits adelante) añadió, mientras
tanto, la revocación de sesión en las callables (`exigirSesionVigente`) y una guardia que obliga a toda callable nueva a
usarla. Este plan hace tres cosas:
1. Fusionar `graneros/develop` y resolver los 5 conflictos (verificados con `git merge-tree`: solo estos 5).
2. Que `emitirCodigoAutorizacion` rechace la sesión revocada como las demás callables, con su test.
3. Que el panel muestre el mensaje del servidor cuando el rechazo trae un código del contrato con mensaje propio
   (`no_autorizado`, `sin_permiso`, `sin_nombre`, `validacion`), como el resto del panel, y deje el aviso genérico solo
   para `servicio` y los errores sin detalle (red, tiempo agotado), con su test.

Zona sensible: autenticación, revocación de sesión, reglas de Firestore y emisión de credenciales de un solo uso.

## Datos de cliente: no
Este plan no contiene datos personales: solo rutas, nombres de funciones y datos ficticios (`@prueba.invalid`, uids de prueba).

## Diagnóstico
Hallazgos medidos sobre `git merge-tree --write-tree HEAD graneros/develop` y un árbol de prueba fuera del repo
(el working tree de este worktree no se tocó).

Conflictos (los 5, ninguno más):
- `app/functions/scripts/copiarCompartido.mjs:12-18`: la constante `ENTRADAS` (lista de módulos compartidos). #119
  añade `operacionAutorizada.js` y `codigoAutorizacion.js`; develop añade `bloqueoPuestos.js` y `preciosBaseParaExtra.js`.
- `app/functions/tests/unit/guardiaEmulador.test.js:18-24`: lista `LLAMABLES` (en HEAD ocupa `:15-19`). El bloque
  conflictivo tiene UNA línea por lado: #119 añade `emitirCodigoAutorizacion`; develop añade `sesionPropia` y
  `adminEliminarFeria`. Unión medida: 14 nombres (los 13 de develop más `emitirCodigoAutorizacion`).
- `app/functions/tests/unit/reportes.test.js:166-174`: conteo de `enforceAppCheck: !enEmulador` en `src/index.js`.
  Base 10; #119 +1 = 11; develop deja 11 (con `sesionPropia`); la unión da 12 (medido: «got 12»).
- `app/tests/unit/compartidoFunciones.test.js:19-27`: largo del cierre de imports de `ENTRADAS`. Base 31; #119 33;
  develop 33; la unión da 35 (medido: «got 35»).
- `app/tests/unit/permisos.test.js:23-29`: `Object.keys(ACCIONES).length`. Base 25; #119 26 (`emitir_codigo`,
  `app/src/lib/permisos.js` +3 líneas); develop 27; la unión da 28 (medido: el test pasa con 28).

Auto-fusionados sin conflicto (se comprobaron, no hay que tocarlos):
- `app/firestore.rules`: el bloque `match /codigos_autorizacion/{codigo}` queda con `allow create: if false;`
  (línea 2064 del árbol fusionado, sangría de 6 espacios) y desaparecieron `esAutorizador`, `accionValida` y
  `vinculoEmitidoValido` (0 referencias restantes). La cabecera de reglas conserva el texto de #119.
- `app/src/lib/permisos.js` y `app/functions/compartido/permisos.js` quedan idénticos (`diff` sin diferencias);
  `npm --prefix app/functions run verificar-compartido` da «functions/compartido coincide con src/lib».
- `app/functions/src/index.js`: conserva el `import` y el `export const emitirCodigoAutorizacion` de #119
  (líneas 68 y 118-121 del árbol fusionado) junto a las callables nuevas de develop.
- `app/src/hooks/useFirestore.js`: `crearCodigoAutorizacion` (`:512`) pide el código al servidor
  (`emitirCodigoServidor`); no queda ningún `setDoc` de creación de `codigos_autorizacion` en `app/src`.

Premisas sobre `graneros/develop` (comprobadas con `git show graneros/develop:<ruta>`; el paso 1 de la Tarea 1 las
vuelve a comprobar y detiene el trabajo con `bloqueo.md` si alguna cambió):
- `app/functions/src/sesion.js:12` exporta `MENSAJE_SESION_REVOCADA = "Tu sesión se cerró. Vuelve a iniciar sesión."`.
- `app/functions/src/sesion.js:14-17` (`valorO0`: un campo ausente vale 0) y `:20-24`
  (`return typeof desde === "number" && typeof authTime === "number" && desde <= authTime;`): con `auth_time` ausente
  el token vale 0, así que una ficha con `sesion_valida_desde` > 0 se rechaza (falla cerrado). Con la marca ausente
  (0) un token sin `auth_time` NO se rechaza: por eso el tercer test de la Tarea 2 pone la marca en `T0`.
- `app/functions/tests/unit/sesionGuardia.test.js:10-11` (`archivos` recorre subcarpetas: `e.isDirectory() ? archivos(...)`)
  y `:37` (el filtro es `/export function crear[A-Z]\w*\s*\(/`): `codigos/` entra en la guardia.
- `app/functions/tests/unit/sesionGuardia.test.js:31` es literalmente
  `  "puestos/agregarPuestoExtra.js": 1, // dentro de la transacción, tras leer la ficha`.

Efecto de la fusión sobre la guardia de sesión (lo corrige la Tarea 2):
- `sesionGuardia.test.js:17-32` (`COMPROBACIONES`) lista cada manejador `crear*` de `src/` y el test de `:39-41`
  exige que la lista sea EXACTA. Tras la fusión aparece `codigos/emitirCodigoAutorizacion.js` (exporta
  `crearEmitirCodigoAutorizacion`, línea 143) y no está en la lista: falla «la lista de manejadores es exactamente la
  esperada más las excepciones» (medido: 1 test).
- `app/functions/src/codigos/emitirCodigoAutorizacion.js:148-181`: el manejador lee la ficha del emisor en `:154-155`
  (`db.getAll(...)`, `const perfil = snaps[0].exists ? snaps[0].data() : null;`) y llama a `verificarEmisor` en
  `:156`, sin `exigirSesionVigente`. Un ID token firmado antes de la revocación (`usuarios/{uid}.sesion_valida_desde`
  mayor que `auth_time`) sigue siendo válido hasta que vence: con el código actual un emisor con la sesión
  cerrada o desactivado podría pedir códigos de autorización hasta una hora más.

Patrón de develop que se sigue (citas en `graneros/develop`):
- `app/functions/src/sesion.js:27-31`: `exigirSesionVigente(perfil, request, ErrorDelModulo)` lanza
  `new ErrorDelModulo("no_autorizado", MENSAJE_SESION_REVOCADA)`.
- `app/functions/src/venta/registrarVenta.js:9` (import) y `:53`: `exigirSesionVigente(perfil, request, N.ErrorVenta);`
  justo después de leer la ficha (`const perfil = perfilSnap.exists ? perfilSnap.data() : null;`) y ANTES de
  verificar permisos (`:55`, `N.verificarPerfil`). Mismo orden en `app/functions/src/reportes/reportes.js:83` y
  `:148`, `app/functions/src/puestos/agregarPuestoExtra.js:170`, `app/functions/src/ferias/eliminarFeria.js:37,55`.
- La guardia exige la forma exacta `exigirSesionVigente(\w+, request, [\w.]+);` y el `import` desde `../sesion.js`
  (`sesionGuardia.test.js:43-53`).
- App Check: `app/functions/src/index.js:103-105` de develop (`registrarVenta`): `enforceAppCheck: !enEmulador`
  SIN `consumeAppCheckToken`. En el árbol fusionado `registrarVenta` queda en `:108-111` y la callable de #119 en
  `:118-121` con las mismas opciones (`enforceAppCheck: !enEmulador`, `cors: enEmulador ? true : [...ORIGENES]`),
  y NO consume el token: el panel pide un código nuevo cada 60 s y `consumeAppCheckToken` (usado por las callables
  de administración, p. ej. `index.js:127,136,145` fusionado) rechazaría las repeticiones legítimas. Decisión:
  no se toca App Check; `guardiaEmulador.test.js` ya cubre que exige App Check y limita CORS.

Tests de develop que exigen el árbol limpio (comprobado con `git grep` sobre `graneros/develop`):
- `app/tests/unit/publicacionArbolFinal.test.js:26-28` (`git status --porcelain --untracked-files=all` debe ser `""`):
  con cualquier archivo sin commitear (fuente modificada o test nuevo sin versionar), `npm --prefix app run test:unit`
  falla por eso y no por el código. `.superpowers/` está ignorado por `.gitignore:52`, así que los scripts del plan no cuentan.
- `app/functions/tests/unit/paramsVersionados.test.js:73` (`git check-ignore`): necesita ser un repositorio Git.
- Regla del plan: ANTES de cada commit solo se corren los tests focales; las suites COMPLETAS se corren DESPUÉS del
  commit de cada tarea, con `test -z "$(git status --short)"` comprobado justo antes.

Lectura del lado cliente (solo lectura; resultado):
- `app/src/lib/codigoServidorCliente.js:5,10-12`: `emitirCodigoServidor` llama a `llamarFuncion` de
  `ventaServidorCliente.js` (`graneros/develop:app/src/lib/ventaServidorCliente.js:24`), que usa `httpsCallable` y
  deja pasar el error del SDK tal cual (`error.code = "functions/unauthenticated"`, `error.message` = el del servidor,
  `error.details = { codigo: "no_autorizado" }`). No hay mapeo propio.
- `app/src/hooks/useFirestore.js:512-531` (`crearCodigoAutorizacion`; en HEAD el `catch` es `:527-531`): captura CUALQUIER error, hace
  `console.warn` solo de la clase (`:529`) y devuelve `{ codigo: "------", segundosRestantes: 0, error: ERROR_GENERACION_CODIGO }`
  (`:530`; el texto es `ERROR_GENERACION_CODIGO`, `:504`: «No se pudo generar el código. Revisa la conexión y recarga la página; si sigue, avisa al
  administrador.»). Así, una sesión revocada se ve como un fallo de red.
- Las demás callables del panel sí muestran el mensaje del contrato: `app/src/lib/funcionesCliente.js:10-31`
  (`llamarFuncion` copia `error.details.codigo` y el mensaje del servidor) y `:34-39` (`mensajeErrorFuncion`).
  Develop no tiene un manejador común de «sesión revocada» por callable: lo único que cierra la sesión es
  `app/src/components/AuthGuard.jsx:456-473` (la renovación del token detecta la revocación y cierra con «Tu sesión
  fue revocada. Inicia sesión nuevamente.»; `graneros/develop:app/src/components/AuthGuard.jsx:456,462,473`), y
  `useAuth.js:348`/`cierreSesion.js:51` solo ESCRIBEN la marca.
- El hook propaga el texto tal cual: `useFirestore.js:587-609` (`rotar` llama a `crearCodigoAutorizacion` y hace
  `setError(resultado.error || null)` en `:609`) y `:631` (devuelve `{ codigo, segundosRestantes, error }`).
- El panel lo pinta tal cual: `app/src/components/CodigoDinamicoDisplay.jsx:54` (`const { codigo, segundosRestantes, error } = useCodigoAutorizacion(...)`)
  y `:188-192` (`{error && (<p role="alert" ...>{error}</p>)}`): no compara contra `ERROR_GENERACION_CODIGO` ni
  tiene texto fijo. `GestionFerias.jsx:536` usa el mismo hook pero NO pinta `error` en ningún lugar (fuera de alcance).
- Refresco de 60 s: `useFirestore.js:615` (`setInterval(rotar, ROTACION_MS)`; `rotar()` se llama en `:614`; `ROTACION_MS` = 60 s en
  `app/src/lib/codigoAutorizacion.js`). Con la sesión revocada hace UNA llamada por minuto mientras el panel esté
  abierto: no es un bucle apretado. No hay retroceso exponencial; no se añade (fuera de alcance), porque el
  `AuthGuard` cierra la sesión por su cuenta.
- Conclusión: el cliente no sigue el patrón de `funcionesCliente.js:34-39` (`mensajeErrorFuncion`: mensaje del
  servidor si hay código del contrato). Hoy TODO fallo se ve como «Revisa la conexión y recarga la página», que es falso
  para una sesión revocada y para `sin_nombre` («pide a un administrador que lo complete») o `sin_permiso`
  (`emitirCodigoAutorizacion.js:32-38`). Se agrega la Tarea 3: se muestra `error.message` cuando
  `error.details.codigo` es `no_autorizado`, `sin_permiso`, `sin_nombre` o `validacion` (textos fijos en español, sin datos
  personales) y el mensaje es un texto no vacío; `servicio` y los errores sin `details` mantienen el aviso genérico.
  No hay bucle ni fuga de datos que corregir.
- Orden de los chequeos de la callable (`emitirCodigoAutorizacion.js:152-156`, tras la Tarea 2): sesión/App Check/MFA →
  `validarSolicitudCodigo` → lectura de la ficha → `exigirSesionVigente` → `verificarEmisor`. Una sesión revocada con
  datos inválidos recibe `validacion`: es el mismo orden de `registrarVenta` (`graneros/develop:app/functions/src/venta/registrarVenta.js:29`,
  `N.validarSolicitud`, antes de leer la ficha en `:53`, donde recién va `exigirSesionVigente`). La ficha hay que leerla
  para comprobar la revocación, así que la revocación no puede ir antes de la validación sin cambiar el diseño; un test
  de la Tarea 2 fija este orden.

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón nuevo? No: el cambio es una cláusula de guarda y un mensaje cerrado; basta con reutilizar lo existente.
- Replace Nested Conditional with Guard Clauses: `exigirSesionVigente` es una cláusula de guarda al inicio del
  manejador; falla rápido y sin efectos antes de las reglas de negocio (`verificarEmisor`). En el cliente, una
  cláusula de guarda en el `catch` elige el aviso.
- Dependency Injection (parámetros del constructor `crearEmitirCodigoAutorizacion({ db, HttpsError, log, opciones, ahora,
  nuevoCodigo })`): permite probar la callable con una base en memoria sin emulador. No se cambia.
- No se introduce ningún patrón nuevo: se reutiliza el helper puro `src/sesion.js`.

## Entorno
- Todo comando de `node`, `npm`, `npx`, `vitest` con `export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH`
  (verificado con Node v22.23.4). Java 25 está instalado.
- Sin Docker. Sin push ni PR. No tocar `.env*`, `.githooks` ni `~/.claude`. No escribir fuera del worktree.
- Base de la fusión: la ref local `graneros/develop` (`22480c280c469b6af5caad313c205610b32fad68`). NO hacer
  `git fetch`. Si el recuento de conflictos o alguna premisa cambió, `bloqueo.md` y detenerse.
- El worktree NO trae `node_modules` (ignorado por `.gitignore`). Se instalan en el paso 6 de la Tarea 1, DESPUÉS de
  fusionar: `npm ci` debe usar los `package-lock.json` del árbol fusionado, no los de la rama antigua.
- Commits: `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`, mensaje en español, sin atribución a
  IA, nunca `--no-verify`. La fusión (Tarea 1) NO usa `--only` (no vale en una fusión): se hace `git add` de los 5
  archivos resueltos y `git -c core.fsmonitor=false commit -m "<mensaje en español>"` (el mensaje por defecto de Git
  está en inglés y no se usa).
- Comandos de test. Las suites se corren DENTRO de cada paquete (algunos tests leen rutas relativas al `cwd`, p. ej.
  `../docs/PERMISOS-POR-ROL.md` en `app/tests/unit/rolFiscalizador.test.js:48`); para un archivo, `cd <paquete> && npx vitest run <archivo>`:
  - app (jsdom): `npm --prefix app run test:unit` (= `vitest run tests/unit`). Sin emulador. ~11 minutos con el equipo cargado.
  - functions (unitarios): `npm --prefix app/functions run test:unit`. Sin emulador.
  - Reglas Firestore: `npm --prefix app run test:reglas` (envuelve `firebase-tools@15.34.0 emulators:exec`; con
    `FILTROS="tests/reglas/<archivo>"`). NECESITA el emulador de Firestore; ~17 minutos la suite completa. Ver Tarea 4.
  - Integración de functions: `npm --prefix app run test:funciones` NECESITA los emuladores auth, firestore y functions:
    queda sin verificar en esta tarea (ver «Sin verificar» en la Verificación final).
- Timeouts y ejecución: las suites largas (app `test:unit`, reglas, escáneres) llevan el límite en el propio comando
  (`timeout 2400 <comando>` dentro del `bash -c`, ya escrito en cada una) y se lanzan con un límite de la herramienta de
  Bash de al menos 2400 s (el de 600 s por defecto dejaría un bloque «inicio» sin «fin» en `verificacion.txt` y
  bloquearía la compuerta). NUNCA dos `verificar.sh` en paralelo. No cortar una verificación a medias.
- REINTENTO ÚNICO ante un rojo ajeno al foco de una suite completa (aplica a toda suite completa de este plan: Tarea 1 paso 8,
  Tarea 2 paso 7, Tarea 3 paso 6 y Verificación final): (1) correr ESE archivo aislado una vez, con
  `cd <paquete> && npx vitest run <archivo>`; (2) si pasa aislado, repetir la suite con el MISMO texto literal registrado (el par
  tarea/comando es el mismo; el bloque anterior en rojo queda como evidencia del flake por carga, p. ej. `accionVentaAutorizada`,
  `inscritosPaginacion`, `ventaDireccionOtraComunaPanel`); (3) si vuelve a fallar, `bloqueo.md` con la salida. NUNCA editar ese test,
  ni las fuentes, ni los números 12/35/28. Un rojo en uno de los tests de foco de la tarea no entra aquí: es `bloqueo.md` directo.
- Toda verificación con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor <N|final> [--rojo] '<comando>'`.
  `verificacion.txt` es de solo anexar. Los comandos de abajo ya llevan el PATH.
- Scripts auxiliares del plan: se crean en `.superpowers/minimax/codigos-servidor/` (carpeta de planes, no versionada:
  NO se commitean). Contenido literal en cada tarea.
- `--rojo` solo acepta «salió distinto de 0»: un error de import o «No test files found» también cuenta, y el texto de
  Vitest (`1 failed`) no distingue uno de varios tests caídos ni resiste los colores. Por eso los rojos de este plan NO
  usan `--rojo`: usan `esperar-rojo.sh` (abajo), que lee el reporte JSON de Vitest y sale 0 solo si corrió ESE archivo,
  falló EXACTAMENTE la lista dada de tests (por nombre completo, sin más ni menos), pasaron exactamente N y no hay
  omitidos. Si la lista real difiere, `bloqueo.md` con la salida (no se ajusta la lista).

`.superpowers/minimax/codigos-servidor/esperar-rojo.sh` (crear en la Tarea 1, paso 1; probado contra un árbol de prueba):
```bash
#!/usr/bin/env bash
# uso: esperar-rojo.sh <paquete> <archivo-de-test> <cuántos-pasan> <nombre-completo-de-test-fallido>...
# Sale 0 solo si corrió ESE archivo, falló exactamente la lista dada (por nombre completo, sin más ni menos),
# pasaron exactamente <cuántos-pasan> y no hay tests omitidos. Lee el reporte JSON de vitest, no el texto.
set -uo pipefail
export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH
export NO_COLOR=1 FORCE_COLOR=0
paquete=$1; archivo=$2; pasan=$3; shift 3
aqui=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)
json="$aqui/resultado-rojo.json"
rm -f "$json"
(cd "$paquete" && npx vitest run "$archivo" --reporter=json --outputFile="$json" >/dev/null 2>"$aqui/resultado-rojo.err")
codigo=$?
[ "$codigo" -ne 0 ] || { echo "esperar-rojo: el test pasó y tenía que fallar" >&2; exit 1; }
[ -s "$json" ] || { echo "esperar-rojo: vitest no produjo reporte (¿no corrió?)" >&2; cat "$aqui/resultado-rojo.err" >&2; exit 1; }
node -e '
const [json, archivo, pasan, ...esperados] = process.argv.slice(1);
const r = JSON.parse(require("fs").readFileSync(json, "utf8"));
const falla = (m) => { console.error("esperar-rojo: " + m); process.exit(1); };
if (r.testResults.length !== 1 || !r.testResults[0].name.endsWith(archivo)) falla("no corrió exactamente " + archivo);
const casos = r.testResults[0].assertionResults;
const fallidos = casos.filter((c) => c.status === "failed").map((c) => c.fullName).sort();
console.log("fallidos:\n  " + fallidos.join("\n  ") + "\npasan: " + r.numPassedTests + "  total: " + r.numTotalTests);
if (JSON.stringify(fallidos) !== JSON.stringify([...esperados].sort())) falla("la lista de tests fallidos no es la esperada");
if (r.numPassedTests !== Number(pasan)) falla("pasaron " + r.numPassedTests + " y se esperaban " + pasan);
if (r.numTotalTests !== r.numPassedTests + r.numFailedTests) falla("hay tests omitidos o pendientes");
' "$json" "$archivo" "$pasan" "$@"
```
(`<archivo>` va como ruta relativa al paquete, p. ej. `tests/unit/sesionGuardia.test.js`; el nombre completo de un test es
«título del describe» + espacio + «título del it», tal como lo imprime `fullName` del reporte JSON.)

## Tarea 1: fusionar graneros/develop y resolver los 5 conflictos

### Pasos
1. Premisas y estado. Crear `esperar-rojo.sh` (arriba) y `comprobar-premisas.sh`:
   ```bash
   #!/usr/bin/env bash
   # Las premisas del plan sobre graneros/develop. Cualquier fallo: bloqueo.md y detenerse.
   set -euo pipefail
   D=graneros/develop
   S=app/functions/src/sesion.js
   G=app/functions/tests/unit/sesionGuardia.test.js
   test "$(git rev-parse $D)" = "22480c280c469b6af5caad313c205610b32fad68"
   git show "$D:$S" | grep -qxF 'export const MENSAJE_SESION_REVOCADA = "Tu sesión se cerró. Vuelve a iniciar sesión.";'
   git show "$D:$S" | grep -qF 'Object.hasOwn(objeto, clave) ? objeto[clave] : 0'
   git show "$D:$S" | grep -qF 'return typeof desde === "number" && typeof authTime === "number" && desde <= authTime;'
   git show "$D:$G" | grep -qF 'e.isDirectory() ? archivos(join(dir, e.name))'
   git show "$D:$G" | grep -qF '/export function crear[A-Z]\w*\s*\(/'
   git show "$D:$G" | grep -qxF '  "puestos/agregarPuestoExtra.js": 1, // dentro de la transacción, tras leer la ficha'
   test -z "$(git status --short)"
   echo premisas-ok
   ```
   `verificar.sh codigos-servidor 1 'bash .superpowers/minimax/codigos-servidor/comprobar-premisas.sh'` (salida 0).
   (El `test -z "$(git status --short)"` exige el árbol limpio: los scripts auxiliares viven en `.superpowers/`, que
   ya está ignorado/no versionado en este worktree; si `git status` los muestra, `bloqueo.md`.)
2. `git -c merge.conflictStyle=diff3 merge graneros/develop` (el estilo se fija en el comando: no depende de la configuración local; probado). Debe terminar con conflicto. Comprobar que son exactamente estos 5 y ningún otro:
   `git diff --name-only --diff-filter=U | sort` =
   ```
   app/functions/scripts/copiarCompartido.mjs
   app/functions/tests/unit/guardiaEmulador.test.js
   app/functions/tests/unit/reportes.test.js
   app/tests/unit/compartidoFunciones.test.js
   app/tests/unit/permisos.test.js
   ```
   Cualquier otro archivo en conflicto: `bloqueo.md` y detenerse. Los marcadores salen con el estilo diff3
   (`<<<<<<< HEAD`, `||||||| <base>`, `=======`, `>>>>>>> graneros/develop`): borrar los tres marcadores y la sección
   `|||||||` (la base) en cada bloque.
3. Resolver cada archivo (lado que gana y motivo). REGLA GENERAL: los números 12, 35 y 28 son criterios medidos; si el
   test no da el número esperado, NO se ajusta el número: se escribe `bloqueo.md` con la diferencia y se detiene el
   constructor (un valor distinto significa que la fusión perdió un `enforceAppCheck` o un módulo compartido).
   - `app/functions/scripts/copiarCompartido.mjs`: GANAN AMBOS (unión). Motivo: `ENTRADAS` es la lista de módulos que
     se copian de `app/src/lib` a `app/functions/compartido`; #119 necesita `operacionAutorizada.js` y
     `codigoAutorizacion.js` (los importa la callable), develop necesita `bloqueoPuestos.js` y `preciosBaseParaExtra.js`
     (los importan las callables de bloqueo y de puesto extra). Si falta uno, esas callables no encuentran su
     módulo en producción. Dejar UNA sola línea, la del lado develop con las dos de #119 al final:
     ```js
     export const ENTRADAS = Object.freeze(["topeVenta.js", "topePuestos.js", "ventaForm.js", "fichaRut.js", "precioVenta.js", "agendaPagos.js", "cupoDiario.js", "jornadaDia.js", "comprador.js", "grillaPuestos.js", "estadoPuesto.js", "nombreUsuario.js", "permisos.js", "usuarioAdmin.js", "equivalenciasProcedencia.js", "catalogoSectores.js", "plantillaFeria.js", "tarifas.js", "tiposEvento.js", "reporteVentas.js", "reporteExportacion.js", "inscritos.js", "resumenPublico.js", "bloqueoPuestos.js", "preciosBaseParaExtra.js", "operacionAutorizada.js", "codigoAutorizacion.js"]);
     ```
   - `app/functions/tests/unit/guardiaEmulador.test.js`: GANA LA UNIÓN DE TODOS LOS NOMBRES de ambos lados del bloque,
     sin duplicados. Motivo: `LLAMABLES` debe listar toda callable que el test comprueba (App Check estricto y CORS
     cerrado); perder un nombre no hace fallar nada, solo deja una callable sin comprobar. El bloque medido trae una
     línea por lado; el resultado es esta línea (y nada más dentro del bloque):
     ```js
       "reporteVentas", "reporteExportar", "verificarCorreoPropio", "sesionPropia", "adminEliminarFeria", "emitirCodigoAutorizacion",
     ```
     (`emitirCodigoAutorizacion` NO va en `CONSUMEN_TOKEN`: no consume el token, ver Diagnóstico.) La lista completa
     tiene que dar 14 nombres; el script `comprobar-llamables.sh` del paso 5 lo verifica contra los dos lados.
   - `app/functions/tests/unit/reportes.test.js`: GANA LA UNIÓN con el número medido. Motivo: la aserción cuenta
     apariciones de `enforceAppCheck: !enEmulador` en `src/index.js`; cada lado tenía 11 y el árbol fusionado tiene 12.
     Reemplazar el bloque conflictivo (comentario) por:
     ```js
         // Unión de ramas: develop (con sesionPropia) + emitirCodigoAutorizacion de #119 → 12 apariciones de enforceAppCheck: !enEmulador (medido).
     ```
     y cambiar la línea siguiente, que auto-fusionó con el valor viejo, a
     `expect(indice.match(/enforceAppCheck: !enEmulador/g)).toHaveLength(12);` (hoy `toHaveLength(11)`).
   - `app/tests/unit/compartidoFunciones.test.js`: GANA LA UNIÓN con el número medido. Motivo: el cierre de imports de
     `ENTRADAS` suma los módulos de ambos lados. Reemplazar el bloque conflictivo por el comentario:
     ```js
         // 35: con el precio base de los puestos extra (preciosBaseParaExtra.js), el núcleo del bloqueo administrativo (bloqueoPuestos.js) y los módulos del código de autorización (operacionAutorizada.js y codigoAutorizacion.js).
     ```
     y cambiar la aserción siguiente `expect(cierre).toHaveLength(33);` por `expect(cierre).toHaveLength(35);`.
   - `app/tests/unit/permisos.test.js`: GANA LA UNIÓN con el número medido. Motivo: develop añadió 2 acciones y #119
     añadió `emitir_codigo`; ningún lado conoce las del otro. Dejar una sola línea:
     `    expect(Object.keys(ACCIONES)).toHaveLength(28);`
   NO tocar `app/src/lib/permisos.js`, `app/functions/compartido/*` ni `app/firestore.rules` (auto-fusionaron bien).
   No editar ningún otro archivo.
4. `git add` de los 5 archivos resueltos.
5. Comprobaciones estáticas ANTES del commit (todas con `verificar.sh codigos-servidor 1 '<comando>'`, salida 0).
   a. Marcadores: crear `comprobar-marcadores.sh`:
      ```bash
      #!/usr/bin/env bash
      set -euo pipefail
      ARCHIVOS="app/functions/scripts/copiarCompartido.mjs app/functions/tests/unit/guardiaEmulador.test.js app/functions/tests/unit/reportes.test.js app/tests/unit/compartidoFunciones.test.js app/tests/unit/permisos.test.js"
      test -z "$(git ls-files -u)"
      if git grep -n -E '^(<<<<<<< |>>>>>>> |\|{7}( |$)|=======$)' -- $ARCHIVOS; then echo "quedan marcadores" >&2; exit 1; fi
      git -c core.whitespace=-trailing-space,-space-before-tab,-indent-with-non-tab,-tab-in-indent,-cr-at-eol diff --cached --check -- $ARCHIVOS
      echo marcadores-ok
      ```
      `verificar.sh codigos-servidor 1 'bash .superpowers/minimax/codigos-servidor/comprobar-marcadores.sh'`
   b. Unión de `LLAMABLES`: crear `comprobar-llamables.sh`:
      ```bash
      #!/usr/bin/env bash
      # Toda callable listada en LLAMABLES por HEAD (la rama antigua) o por MERGE_HEAD (develop) sigue en el archivo fusionado.
      set -euo pipefail
      T=app/functions/tests/unit/guardiaEmulador.test.js
      lista() { sed -n '/^const LLAMABLES/,/^];/p' | grep -oP '"\K\w+(?=")' | sort -u; }
      faltan=$( (git show "HEAD:$T" | lista; git show "MERGE_HEAD:$T" | lista) | sort -u | comm -23 - <(lista < "$T") )
      if [ -n "$faltan" ]; then echo "faltan en LLAMABLES: $faltan" >&2; exit 1; fi
      test "$(lista < "$T" | wc -l)" -eq 14
      echo llamables-ok
      ```
      `verificar.sh codigos-servidor 1 'bash .superpowers/minimax/codigos-servidor/comprobar-llamables.sh'`
      (corre antes del commit: usa `HEAD` y `MERGE_HEAD`). Si falta algún nombre, `bloqueo.md`.
   c. Copias compartidas coherentes:
      `verificar.sh codigos-servidor 1 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; npm --prefix app/functions run verificar-compartido"'`
      (esta no necesita `node_modules`: es un script de Node sin dependencias).
   d. Reglas: la creación sigue denegada y no quedan los helpers retirados. Crear `comprobar-reglas.sh`:
      ```bash
      #!/usr/bin/env bash
      set -euo pipefail
      R=${REGLAS:-app/firestore.rules}
      # El bloque abre con 4 espacios (`    match /codigos_autorizacion/{codigo} {`, confirmado en el árbol fusionado de prueba) y cierra con `    }`.
      test "$(grep -c '^    match /codigos_autorizacion/{codigo} {$' "$R")" -eq 1
      bloque=$(awk '/^    match \/codigos_autorizacion\/\{codigo\} \{/{f=1;next} f&&/^    }/{exit} f{print}' "$R")
      test -n "$bloque"
      test "$(printf '%s\n' "$bloque" | grep -c '^      allow create')" -eq 1
      printf '%s\n' "$bloque" | grep -qxF '      allow create: if false;'
      if printf '%s\n' "$bloque" | grep -nE 'allow[^:]*\bwrite\b'; then echo "allow write en codigos_autorizacion" >&2; exit 1; fi
      if grep -n -E 'esAutorizador|accionValida|vinculoEmitidoValido' "$R"; then echo "quedan helpers retirados" >&2; exit 1; fi
      echo reglas-ok
      ```
      `verificar.sh codigos-servidor 1 'bash .superpowers/minimax/codigos-servidor/comprobar-reglas.sh'`
      El script acota el bloque (no toma un `allow create` de otro bloque) y rechaza `allow write`. Probado en archivos temporales propios:
      sale 0 con las reglas del árbol fusionado de prueba y con las de HEAD; sale ≠ 0 con `allow create: if true;`, con el `allow create`
      quitado, con un `allow write` en el bloque y con otra sangría del `match`. Si la sangría del `match` o del cierre no es la esperada en
      el árbol real, el script falla y va `bloqueo.md` (no se adapta la regex).
6. Commit de la fusión (sin ejecutar suites antes: el hook del repo solo bloquea ramas protegidas y secretos, no corre
   tests): `git -c core.fsmonitor=false commit -m "Fusiona graneros/develop (revocación de sesión y guardias) en la rama de códigos emitidos por el servidor"`.
   Sin `--no-verify`. Si el hook lo rechaza, `bloqueo.md` con su salida (no rodearlo).
7. Instalar dependencias con los lockfiles del árbol fusionado (los `package-lock.json` no estaban en conflicto):
   `npm --prefix app ci` y `npm --prefix app/functions ci` (nunca `npm install` ni `npm update`). Si fallan por red o
   espacio, `bloqueo.md` con el error; no copiar `node_modules` de otro worktree. `git status --short` debe seguir limpio. Si no, `bloqueo.md`.
8. Suites sobre el árbol ya commiteado (timeouts del Entorno, una a la vez). Si falla cualquier test distinto de `rolFiscalizador.test.js`
   (en la suite de `app` o en la de functions): REINTENTO ÚNICO (Entorno); nunca editar el test, las fuentes ni los números 12/35/28.
   - Unitarios de functions SIN la guardia de sesión (esa falla a propósito hasta la Tarea 2):
     `verificar.sh codigos-servidor 1 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; cd app/functions && npx vitest run tests/unit --exclude tests/unit/sesionGuardia.test.js"'` (salida 0).
   - Unitarios de app completos:
     `verificar.sh codigos-servidor 1 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; timeout 2400 npm --prefix app run test:unit"'` (salida 0).
     Antes de lanzarla: `verificar.sh codigos-servidor 1 'test -z "$(git status --short)"'` (la suite completa incluye
     `publicacionArbolFinal.test.js`, que exige el árbol limpio).
     Si falla `rolFiscalizador.test.js` («la tabla de permisos generada y la del manual»), regenerar la tabla de
     `docs/PERMISOS-POR-ROL.md` (el generador es `tablaPermisosMarkdown()`, `app/src/lib/permisos.js:239`; el bloque a
     reemplazar es el que está entre `<!-- tabla-permisos:inicio -->` y `<!-- tabla-permisos:fin -->`, líneas 26 y 55).
     Desde la RAÍZ del repo, comando literal (idempotente; probado: sobre el árbol fusionado de prueba no cambia el archivo):
     ```bash
     export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH
     node --input-type=module -e '
     import { readFileSync, writeFileSync } from "node:fs";
     import { tablaPermisosMarkdown } from "./app/src/lib/permisos.js";
     const ruta = "docs/PERMISOS-POR-ROL.md";
     const ini = "<!-- tabla-permisos:inicio -->", fin = "<!-- tabla-permisos:fin -->";
     const t = readFileSync(ruta, "utf8");
     const a = t.indexOf(ini), b = t.indexOf(fin);
     if (a < 0 || b < a || t.indexOf(ini, a + 1) >= 0 || t.indexOf(fin, b + 1) >= 0) { console.error("marcadores no encontrados o repetidos"); process.exit(1); }
     writeFileSync(ruta, t.slice(0, a + ini.length) + "\n" + tablaPermisosMarkdown() + "\n" + t.slice(b));
     '
     ```
     Después: `verificar.sh codigos-servidor 1 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; cd app && npx vitest run tests/unit/rolFiscalizador.test.js"'`
     en verde, y commit: `git -c core.fsmonitor=false commit --only -m "docs(permisos): regenera la tabla tras la fusión" -- docs/PERMISOS-POR-ROL.md`.
     Si el diff toca algo fuera de las líneas de la tabla, o el test sigue rojo, `bloqueo.md` (no editar la tabla a mano ni el test).
     Tras ese commit se REPITE, en este orden y con el MISMO texto literal de arriba (ninguna variante focal repara el par
     que quedó en rojo en `verificacion.txt`): `verificar.sh codigos-servidor 1 'test -z "$(git status --short)"'` y luego
     `verificar.sh codigos-servidor 1 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; timeout 2400 npm --prefix app run test:unit"'`,
     que debe salir 0.
   - El rojo esperado de la guardia, como evidencia (en este punto `COMPROBACIONES` tiene 14 entradas: cada una genera 2 tests, más 1 de la lista exacta y 3 fijos = 32 tests; cae 1 y pasan 31; la fórmula se midió con 15 entradas: 34 tests):
     `verificar.sh codigos-servidor 1 'bash .superpowers/minimax/codigos-servidor/esperar-rojo.sh app/functions tests/unit/sesionGuardia.test.js 31 "toda callable comprueba la revocación de sesión la lista de manejadores es exactamente la esperada más las excepciones"'`
     Si cae otro test o cambia el conteo, el script no sale 0: `bloqueo.md`.

## Tarea 2: `emitirCodigoAutorizacion` rechaza la sesión revocada

### Pasos
1. Test nuevo (rojo primero). Crear `app/functions/tests/unit/emitirCodigoSesionRevocada.test.js` con EXACTAMENTE este
   contenido:
   ```js
   // Plan codigos-servidor, Tarea 2: la callable `emitirCodigoAutorizacion` rechaza la sesión revocada
   // (`usuarios/{uid}.sesion_valida_desde`, en segundos, contra `auth_time` del ID token), como las demás callables
   // sensibles (src/sesion.js). Sin emulador: la base y el logger son dobles en memoria. Datos ficticios.
   import { describe, it, expect } from "vitest";
   import { crearEmitirCodigoAutorizacion } from "../../src/codigos/emitirCodigoAutorizacion.js";
   import { MENSAJE_SESION_REVOCADA } from "../../src/sesion.js";

   const T0 = 1_800_000_000; // segundos
   const UID = "emisor";

   class HttpsErrorDoble extends Error {
     constructor(code, message, details) { super(message); this.code = code; this.details = details; }
   }

   function entorno(ficha) {
     const creados = [];
     const db = {
       doc: (path) => ({ path, create: async (datos) => { creados.push({ path, datos }); } }),
       getAll: async (...refs) => refs.map((r) => (r.path === `usuarios/${UID}` && ficha
         ? { exists: true, data: () => ficha }
         : { exists: false, data: () => undefined })),
     };
     const log = { info() {}, warn() {}, error() {} };
     const manejador = crearEmitirCodigoAutorizacion({
       db, HttpsError: HttpsErrorDoble, log,
       opciones: () => ({ exigirMfa: true, exigirAppCheck: true }),
       ahora: () => T0 * 1000,
       nuevoCodigo: () => "123456",
     });
     return { manejador, creados };
   }

   const peticion = (authTime) => ({
     auth: { uid: UID, token: { auth_time: authTime, firebase: { sign_in_second_factor: "phone" } } },
     app: { appId: "app-de-prueba" },
     data: undefined,
   });
   const ficha = (extra = {}) => ({
     activo: true, rol: "devs", nombre: "Emisor Prueba", email: "emisor@prueba.invalid", ...extra,
   });
   const rechazo = async (promesa) => {
     try { await promesa; } catch (e) { return e; }
     throw new Error("la callable no rechazó la petición");
   };

   describe("emitirCodigoAutorizacion con la sesión revocada", () => {
     it("rechaza el token anterior a la marca de revocación y no crea ningún código", async () => {
       const { manejador, creados } = entorno(ficha({ sesion_valida_desde: T0 + 60 }));
       const e = await rechazo(manejador(peticion(T0)));
       expect(e.code).toBe("unauthenticated");
       expect(e.message).toBe(MENSAJE_SESION_REVOCADA);
       expect(e.details).toEqual({ codigo: "no_autorizado" });
       expect(creados).toEqual([]);
     });

     it("rechaza por sesión revocada antes de evaluar permisos: no revela si el emisor tenía permiso", async () => {
       const { manejador, creados } = entorno(ficha({ rol: "vendedor", sesion_valida_desde: T0 + 60 }));
       const e = await rechazo(manejador(peticion(T0)));
       expect(e.details).toEqual({ codigo: "no_autorizado" });
       expect(creados).toEqual([]);
     });

     it("un token sin auth_time con la marca puesta también se rechaza (falla cerrado)", async () => {
       const { manejador, creados } = entorno(ficha({ sesion_valida_desde: T0 }));
       const peticionSinHora = peticion(T0);
       delete peticionSinHora.auth.token.auth_time;
       const e = await rechazo(manejador(peticionSinHora));
       expect(e.details).toEqual({ codigo: "no_autorizado" });
       expect(creados).toEqual([]);
     });

     it("orden de los chequeos: con datos inválidos gana `validacion` aunque la sesión esté revocada (igual que registrarVenta)", async () => {
       const { manejador, creados } = entorno(ficha({ sesion_valida_desde: T0 + 60 }));
       const e = await rechazo(manejador({ ...peticion(T0), data: { feriaId: "x/../y" } }));
       expect(e.details).toEqual({ codigo: "validacion" });
       expect(creados).toEqual([]);
     });

     it("control: con el token emitido en el mismo segundo de la marca (o después) emite el código", async () => {
       for (const authTime of [T0 + 60, T0 + 61]) {
         const { manejador, creados } = entorno(ficha({ sesion_valida_desde: T0 + 60 }));
         const r = await manejador(peticion(authTime));
         expect(r.codigo).toBe("123456");
         expect(creados).toHaveLength(1);
         expect(creados[0].path).toBe("codigos_autorizacion/123456");
       }
     });

     it("control: una ficha sin marca de revocación emite el código", async () => {
       const { manejador, creados } = entorno(ficha());
       expect((await manejador(peticion(T0))).codigo).toBe("123456");
       expect(creados).toHaveLength(1);
     });
   });
   ```
2. ROJO (antes de tocar la callable). Debe fallar exactamente estos 3 tests y pasar los otros 3 (el del orden de chequeos y los 2 controles; medido):
   `verificar.sh codigos-servidor 2 'bash .superpowers/minimax/codigos-servidor/esperar-rojo.sh app/functions tests/unit/emitirCodigoSesionRevocada.test.js 3 "emitirCodigoAutorizacion con la sesión revocada rechaza el token anterior a la marca de revocación y no crea ningún código" "emitirCodigoAutorizacion con la sesión revocada rechaza por sesión revocada antes de evaluar permisos: no revela si el emisor tenía permiso" "emitirCodigoAutorizacion con la sesión revocada un token sin auth_time con la marca puesta también se rechaza (falla cerrado)"'`
3. Guardia: en `app/functions/tests/unit/sesionGuardia.test.js`, dentro de `COMPROBACIONES`, tras la línea
   `"puestos/agregarPuestoExtra.js": 1, // dentro de la transacción, tras leer la ficha`, añadir:
   ```js
     "codigos/emitirCodigoAutorizacion.js": 1, // tras leer la ficha del emisor, antes de verificarEmisor
   ```
   ROJO (medido en un árbol de prueba: con 15 entradas la guardia tiene 34 tests; cae exactamente 1 y pasan 33):
   `verificar.sh codigos-servidor 2 'bash .superpowers/minimax/codigos-servidor/esperar-rojo.sh app/functions tests/unit/sesionGuardia.test.js 33 "toda callable comprueba la revocación de sesión codigos/emitirCodigoAutorizacion.js llama a exigirSesionVigente 1 vez/veces e importa src/sesion.js"'`
   Si la lista real difiere, `bloqueo.md` con la salida.
4. Implementación mínima en `app/functions/src/codigos/emitirCodigoAutorizacion.js`:
   a. Tras `import { VIGENCIA_MS } from "../../compartido/codigoAutorizacion.js";` (línea 13) añadir:
      `import { exigirSesionVigente } from "../sesion.js";`
   b. En el manejador, justo después de `const perfil = snaps[0].exists ? snaps[0].data() : null;` (línea 155) y
      ANTES de `verificarEmisor(...)` (línea 156), añadir exactamente:
      `      exigirSesionVigente(perfil, request, ErrorCodigo);`
      (`ErrorCodigo` está en la línea 41 del mismo archivo y su constructor acepta `("no_autorizado", mensaje)`;
      `aHttpsErrorCodigo` lo convierte en `unauthenticated` con `details: { codigo: "no_autorizado" }`.)
   c. No cambiar nada más (ni App Check, ni MFA, ni `index.js`).
5. VERDE focal, ANTES del commit (el árbol tiene cambios sin versionar: no se corre la suite completa todavía), salida 0:
   `verificar.sh codigos-servidor 2 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; cd app/functions && npx vitest run tests/unit/emitirCodigoSesionRevocada.test.js tests/unit/sesionGuardia.test.js tests/unit/emitirCodigoAutorizacion.test.js"'`
6. `git add app/functions/tests/unit/emitirCodigoSesionRevocada.test.js` (`commit --only` no acepta un archivo nuevo sin versionar) y commit: `git -c core.fsmonitor=false commit --only -m "fix(códigos): emitirCodigoAutorizacion rechaza la sesión revocada como el resto de callables" -- app/functions/src/codigos/emitirCodigoAutorizacion.js app/functions/tests/unit/sesionGuardia.test.js app/functions/tests/unit/emitirCodigoSesionRevocada.test.js`
7. VERDE completo, DESPUÉS del commit, con el árbol limpio (salida 0 en los tres):
   - `verificar.sh codigos-servidor 2 'test -z "$(git status --short)"'`
   - `verificar.sh codigos-servidor 2 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; npm --prefix app/functions run test:unit"'`
     Si falla un test distinto de los tres del foco del paso 5: REINTENTO ÚNICO (Entorno); si vuelve a fallar, `bloqueo.md` con la
     salida. NO editar ese test ni la callable para ponerlo en verde (un test ajeno que cambia de resultado es un hallazgo, no algo
     que arreglar en silencio).
   - `verificar.sh codigos-servidor 2 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; npm --prefix app/functions run verificar-compartido"'`

## Tarea 3: el panel muestra el motivo que da el servidor cuando la emisión se rechaza

### Pasos
1. Test nuevo (rojo primero). Crear `app/tests/unit/codigoSesionRevocadaCliente.test.js` con EXACTAMENTE (cubre la
   función, el hook real y el panel `CodigoDinamicoDisplay` en jsdom; probado contra un árbol de prueba; las esperas del panel llevan `timeout: 10000` por el equipo cargado):
   ```js
   // @vitest-environment jsdom
   // Plan codigos-servidor, Tarea 3: si el servidor rechaza la emisión con un código del contrato que trae mensaje propio
   // (`no_autorizado`, `sin_permiso`, `sin_nombre`, `validacion`), el panel muestra ese mensaje; `servicio`, un código
   // desconocido o un error sin `details` siguen con el aviso genérico.
   // Cubre la cadena completa: crearCodigoAutorizacion → hook useCodigoAutorizacion → CodigoDinamicoDisplay.
   import { describe, it, expect, vi, beforeEach, afterEach } from "vitest";
   import * as React from "react";
   import { render, cleanup, screen } from "@testing-library/react";

   globalThis.React = React;

   const { emitirMock } = vi.hoisted(() => ({ emitirMock: vi.fn() }));

   vi.mock("../../src/lib/firebase.js", () => ({
     db: { __db: true },
     auth: { __auth: true },
   }));

   vi.mock("firebase/firestore", () => ({
     collection: vi.fn(() => ({})),
     getDocs: vi.fn(async () => ({ docs: [] })),
     onSnapshot: vi.fn(() => () => {}),
     query: vi.fn(() => ({})),
     where: vi.fn(() => ({})),
     doc: vi.fn((...partes) => ({ path: partes.slice(1).join("/") })),
     setDoc: vi.fn(),
     deleteDoc: vi.fn(async () => undefined),
     getDoc: vi.fn(async () => ({ exists: () => false })),
     limit: vi.fn(() => ({})),
     orderBy: vi.fn(() => ({})),
     Timestamp: class {
       static fromMillis(milisegundos) {
         return { toMillis: () => milisegundos };
       }
     },
     serverTimestamp: vi.fn(),
     addDoc: vi.fn(async () => ({ id: "nuevo" })),
     runTransaction: vi.fn(),
   }));

   vi.mock("../../src/lib/codigoServidorCliente.js", () => ({ emitirCodigoServidor: emitirMock }));
   vi.mock("../../src/hooks/useAuth.js", () => ({
     useAuth: () => ({ user: { uid: "u1", email: "ana@prueba.invalid" }, nombre: "Ana Pérez" }),
   }));

   const { crearCodigoAutorizacion, ERROR_GENERACION_CODIGO } = await import("../../src/hooks/useFirestore.js");
   const { default: CodigoDinamicoDisplay } = await import("../../src/components/CodigoDinamicoDisplay.jsx");

   const MENSAJE_REVOCADA = "Tu sesión se cerró. Vuelve a iniciar sesión.";
   const falla = (code, codigo, message) => Object.assign(new Error(message), { code: `functions/${code}`, details: codigo ? { codigo } : undefined });
   const pedir = () => crearCodigoAutorizacion({ uid: "u1", email: "a@b.cl", nombre: "Ana Pérez" });

   beforeEach(() => {
     emitirMock.mockReset();
     vi.spyOn(console, "warn").mockImplementation(() => {});
   });
   afterEach(() => {
     cleanup();
     vi.restoreAllMocks();
   });

   describe("crearCodigoAutorizacion con el rechazo del servidor", () => {
     it("sesión revocada (no_autorizado): muestra el mensaje del servidor y no devuelve código", async () => {
       emitirMock.mockRejectedValue(falla("unauthenticated", "no_autorizado", MENSAJE_REVOCADA));
       expect(await pedir()).toEqual({ codigo: "------", segundosRestantes: 0, error: MENSAJE_REVOCADA });
     });

     it("sin permiso (sin_permiso): muestra el mensaje del servidor, que explica la causa real", async () => {
       const mensaje = "No tienes permiso para emitir códigos de autorización en esta feria.";
       emitirMock.mockRejectedValue(falla("permission-denied", "sin_permiso", mensaje));
       expect((await pedir()).error).toBe(mensaje);
     });

     it("sin nombre registrado (sin_nombre): muestra el mensaje del servidor, que dice qué hacer", async () => {
       const mensaje = "Tu usuario no tiene nombre registrado: pide a un administrador que lo complete.";
       emitirMock.mockRejectedValue(falla("failed-precondition", "sin_nombre", mensaje));
       expect((await pedir()).error).toBe(mensaje);
     });

     it("solicitud inválida (validacion): muestra el mensaje del servidor", async () => {
       const mensaje = "La solicitud del código no es válida.";
       emitirMock.mockRejectedValue(falla("invalid-argument", "validacion", mensaje));
       expect((await pedir()).error).toBe(mensaje);
     });

     it("un código desconocido del servidor sigue con el aviso genérico: la lista de códigos con mensaje es cerrada", async () => {
       emitirMock.mockRejectedValue(falla("internal", "otro_codigo", "detalle interno"));
       expect((await pedir()).error).toBe(ERROR_GENERACION_CODIGO);
     });

     it("fallo del servicio (servicio) sigue con el aviso genérico: el mensaje interno no se muestra", async () => {
       emitirMock.mockRejectedValue(falla("unavailable", "servicio", "No se pudo generar el código. Intenta de nuevo en unos segundos."));
       expect((await pedir()).error).toBe(ERROR_GENERACION_CODIGO);
     });

     it("un error sin detalles del contrato (red, tiempo agotado) sigue con el aviso genérico", async () => {
       emitirMock.mockRejectedValue(falla("unavailable", null, "internal detail"));
       expect((await pedir()).error).toBe(ERROR_GENERACION_CODIGO);
     });

     it("un código con mensaje propio pero sin mensaje usable sigue con el aviso genérico", async () => {
       emitirMock.mockRejectedValue(falla("unauthenticated", "no_autorizado", ""));
       expect((await pedir()).error).toBe(ERROR_GENERACION_CODIGO);
     });
   });

   describe("CodigoDinamicoDisplay con el hook real", () => {
     it("el panel pinta el mensaje del servidor en la alerta cuando el rechazo es no_autorizado", async () => {
       emitirMock.mockRejectedValue(falla("unauthenticated", "no_autorizado", MENSAJE_REVOCADA));
       render(React.createElement(CodigoDinamicoDisplay, {}));
       const alerta = await screen.findByText(MENSAJE_REVOCADA, {}, { timeout: 10000 });
       expect(alerta.getAttribute("role")).toBe("alert");
       expect(screen.queryByText(ERROR_GENERACION_CODIGO)).toBeNull();
     });

     it("control: con un fallo del servicio (servicio) el panel pinta el aviso genérico", async () => {
       emitirMock.mockRejectedValue(falla("unavailable", "servicio", "No se pudo generar el código. Intenta de nuevo en unos segundos."));
       render(React.createElement(CodigoDinamicoDisplay, {}));
       expect((await screen.findByText(ERROR_GENERACION_CODIGO, {}, { timeout: 10000 })).getAttribute("role")).toBe("alert");
     });
   });
   ```
2. ROJO. Deben caer exactamente 5 tests (la función con `no_autorizado`, `sin_permiso`, `sin_nombre` y `validacion`, y el panel) y
   pasar 5, entre ellos el del código desconocido (que fija que la lista de códigos con mensaje es cerrada) (medido):
   `verificar.sh codigos-servidor 3 'bash .superpowers/minimax/codigos-servidor/esperar-rojo.sh app tests/unit/codigoSesionRevocadaCliente.test.js 5 "CodigoDinamicoDisplay con el hook real el panel pinta el mensaje del servidor en la alerta cuando el rechazo es no_autorizado" "crearCodigoAutorizacion con el rechazo del servidor sesión revocada (no_autorizado): muestra el mensaje del servidor y no devuelve código" "crearCodigoAutorizacion con el rechazo del servidor sin permiso (sin_permiso): muestra el mensaje del servidor, que explica la causa real" "crearCodigoAutorizacion con el rechazo del servidor sin nombre registrado (sin_nombre): muestra el mensaje del servidor, que dice qué hacer" "crearCodigoAutorizacion con el rechazo del servidor solicitud inválida (validacion): muestra el mensaje del servidor"'`
3. Implementación mínima en `app/src/hooks/useFirestore.js`.
   a. Justo después de la línea que empieza con `export const ERROR_GENERACION_CODIGO =` (`:504` en HEAD; puede moverse tras la fusión; anclar por el texto, no por el número) añadir:
   ```js

   // Códigos del contrato de `emitirCodigoAutorizacion` cuyo mensaje (texto fijo en español, sin datos personales) le dice
   // al usuario qué pasó o qué hacer; `servicio` y los errores sin `details` (red, tiempo agotado) siguen con el aviso genérico.
   const CODIGOS_CON_MENSAJE = ["no_autorizado", "sin_permiso", "sin_nombre", "validacion"];
   ```
   b. En el `catch` de `crearCodigoAutorizacion` hoy (`:529-530`):
   ```js
       console.warn("[crearCodigoAutorizacion] El servidor no emitió el código:", error?.code ?? error?.details?.codigo ?? null);
       return { codigo: "------", segundosRestantes: 0, error: ERROR_GENERACION_CODIGO };
   ```
   dejar la línea del `console.warn` igual y reemplazar el `return` por:
   ```js
       // El servidor dice qué pasó con un mensaje en español del contrato (sesión revocada, sin permiso, sin nombre...);
       // cualquier otro fallo mantiene el aviso genérico.
       const aviso = CODIGOS_CON_MENSAJE.includes(error?.details?.codigo) && typeof error?.message === "string" && error.message !== ""
         ? error.message
         : ERROR_GENERACION_CODIGO;
       return { codigo: "------", segundosRestantes: 0, error: aviso };
   ```
   Nada más en ese archivo (el hook y el panel ya propagan y pintan `error` tal cual: Diagnóstico).
4. VERDE focal, ANTES del commit (probado: 20 tests en los 3 archivos), salida 0:
   `verificar.sh codigos-servidor 3 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; cd app && npx vitest run tests/unit/codigoSesionRevocadaCliente.test.js tests/unit/hookCodigoAutorizacion.test.js tests/unit/codigoServidorCliente.test.js"'`
5. `git add app/tests/unit/codigoSesionRevocadaCliente.test.js` (`commit --only` no acepta un archivo nuevo sin versionar) y commit: `git -c core.fsmonitor=false commit --only -m "fix(códigos): el panel muestra el motivo del servidor cuando rechaza la emisión (sesión revocada, sin permiso, sin nombre, solicitud inválida)" -- app/src/hooks/useFirestore.js app/tests/unit/codigoSesionRevocadaCliente.test.js`
6. VERDE completo, DESPUÉS del commit, con el árbol limpio (timeout del Entorno), salida 0 en ambos:
   - `verificar.sh codigos-servidor 3 'test -z "$(git status --short)"'`
   - `verificar.sh codigos-servidor 3 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; timeout 2400 npm --prefix app run test:unit"'`
   Si la suite completa falla por un test distinto de los tres archivos del foco (paso 4): REINTENTO ÚNICO (Entorno); si vuelve a fallar,
   `bloqueo.md` con la salida. NO editar ese test ni el código para ponerlo en verde.

## Tarea 4: reglas de `codigos_autorizacion` tras la fusión (solo comprobar; sin cambios de código)

### Pasos
1. Estática, SIEMPRE registrada con la etiqueta de la tarea (la compuerta exige al menos una verificación por `## Tarea N`;
   no necesita emulador), pase o no la sonda del paso 2:
   `verificar.sh codigos-servidor 4 'bash .superpowers/minimax/codigos-servidor/comprobar-reglas.sh'` (salida 0; el script se
   creó en la Tarea 1, paso 5d). Si falla, NO editar las reglas: `bloqueo.md` con `git diff graneros/develop -- app/firestore.rules`.
2. Sonda del entorno, FUERA de `verificar.sh` (un fallo aquí NO deja ningún bloque en `verificacion.txt`). Se corre UNA sola
   vez; no se reintenta en bucle. El repo no tiene un candado del emulador (se buscó: solo existe
   `scripts/ci/puertosLibres.mjs`, que reescribe `app/firebase.test.json` con puertos libres), así que la sonda lo usa para no
   chocar con otra sesión que tenga el puerto fijo 8385. Crear `.superpowers/minimax/codigos-servidor/sonda-emulador.sh`:
   ```bash
   #!/usr/bin/env bash
   # Sale 0 solo si el emulador de Firestore puede arrancar aquí. Se corre desde la raíz del repo, UNA vez.
   set -uo pipefail
   export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH
   command -v java >/dev/null || { echo "sonda: no hay java" >&2; exit 1; }
   ls "$HOME"/.cache/firebase/emulators/cloud-firestore-emulator-*.jar >/dev/null 2>&1 || { echo "sonda: no hay jar del emulador en caché" >&2; exit 1; }
   ls "$HOME"/.npm/_npx/*/node_modules/firebase-tools/package.json 2>/dev/null | xargs grep -l '"version": "15.34.0"' >/dev/null || { echo "sonda: firebase-tools 15.34.0 no está en caché" >&2; exit 1; }
   raiz=$(git rev-parse --show-toplevel); restaurar() { git -C "$raiz" checkout -- app/firebase.test.json; }
   trap restaurar EXIT
   node scripts/ci/puertosLibres.mjs || { echo "sonda: no hay puertos libres" >&2; exit 1; }
   (cd app && timeout 300 npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "true")
   ```
   (El `trap` usa `git -C "$raiz"` y el `cd` va en un subshell: con el `cd` a `app/` en el shell principal, `git checkout -- app/firebase.test.json`
   buscaría `app/app/firebase.test.json`, fallaría y dejaría el árbol sucio. Probado en un repo temporal: el archivo queda restaurado.)
   Correr `bash .superpowers/minimax/codigos-servidor/sonda-emulador.sh; echo "sonda=$?"` y dejar la salida y el código en
   `reporte.md` (sección «Sonda del emulador»), pase o no. El `trap` restaura `app/firebase.test.json` siempre. Condición para seguir:
   `git status --short -- app/firebase.test.json` debe salir vacío; si no, `bloqueo.md`.
   - Si el código es distinto de 0: NO correr el paso 3 con `verificar.sh` (el paso 1 ya dejó el registro de la tarea). Anotar en `reporte.md` «reglas: no ejecutadas en local
     (motivo de la sonda): NO verificado en esta tarea: requiere push/PR (fuera de alcance); pendiente antes de mergear» y pasar a la Verificación final. La falta del paso 3 NO es un bloqueo
     (la sonda puede fallar también por otra sesión que use el emulador; eso tampoco es un bloqueo).
   - Si es 0: seguir con el paso 3.
3. Solo con la sonda en 0. Los dos archivos que pinchan el contrato: `app/tests/reglas/codigosEmisionServidor.rules.test.js`
   (mismo `permission-denied` al crear un código existente y uno inexistente; ni devs ni un autorizador crean códigos) y
   `app/tests/reglas/codigosAlcalde.rules.test.js` (lectura y consumo; el alcalde queda fuera). La suite general `firestore.rules.test.js`
   NO entra en `FILTROS`: puede depender del reloj; NO verificado en esta tarea: requiere push/PR (fuera de alcance); pendiente antes de mergear (paso 4).
   Antes del comando registrado, FUERA de `verificar.sh`, esperar a que no sea la hora 03 UTC (el reloj de mediodía de `relojDeMediodia.mjs`):
   `if [ "$(date -u +%H)" = "03" ]; then until [ "$(date -u +%H)" != "03" ]; do sleep 60; done; sleep 120; fi` (probado: fuera de la hora 03 sale al instante).
   Una sola vez, con el timeout fijado en el propio comando (`timeout 2400`):
   `verificar.sh codigos-servidor 4 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; trap \"git checkout -- app/firebase.test.json\" EXIT; node scripts/ci/puertosLibres.mjs && FILTROS=\"tests/reglas/codigosEmisionServidor.rules.test.js tests/reglas/codigosAlcalde.rules.test.js\" timeout 2400 npm --prefix app run test:reglas"'`
   La reescritura de puertos (`puertosLibres.mjs`, por la misma razón de la sonda) y su restauración van DENTRO del mismo `bash -c`
   registrado: el `trap ... EXIT` restaura `app/firebase.test.json` aunque `test:reglas` agote los 2400 s o se interrumpa
   (probado en un repo temporal: con `timeout` el `trap` dejó `git status` limpio).
   Condiciones: `relojDeMediodia.mjs` usa `libfaketime` (`FAKETIME_LIB`, por defecto
   `/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1`, que en esta máquina NO existe): sin la librería corre con el reloj
   real y advierte. Con solo las dos suites del contrato no hay tests que dependan de la hora. Regla única: cualquier salida distinta de 0 de este
   comando → `bloqueo.md` con la salida. Al terminar `verificar.sh codigos-servidor 4 'test -z "$(git status --short)"'` debe salir 0.
4. La suite completa de reglas (`npm --prefix app run test:reglas`, ~50 archivos que siembran `codigos_autorizacion`
   con `sembrar`/`withSecurityRulesDisabled`) y la de integración de functions (`test:funciones`) quedan sin verificar en esta tarea: NO verificado en esta tarea: requiere push/PR (fuera de alcance); pendiente antes de mergear.

## Verificación final
Una a la vez, con timeout ≥ 2400 s cada una. Si una de las dos suites (`test:unit` de functions o de `app`) falla por un test distinto de los
tres del foco de la Tarea 2 o de los tres archivos del foco de la Tarea 3: REINTENTO ÚNICO (Entorno) y, si vuelve a fallar, `bloqueo.md` con la salida;
NO se edita ese test ni el código para ponerlo en verde (la suite de `app` ya incluye los tests de develop; un rojo ajeno es un hallazgo de la fusión, no algo que arreglar en silencio):
- `verificar.sh codigos-servidor final 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; npm --prefix app/functions run test:unit"'`
- `verificar.sh codigos-servidor final 'test -z "$(git status --short)"'` (la suite de `app` incluye `publicacionArbolFinal.test.js`)
- `verificar.sh codigos-servidor final 'bash -c "export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:\$PATH; timeout 2400 npm --prefix app run test:unit"'`
- `verificar.sh codigos-servidor final 'timeout 2400 red-team-fuzzer --base 22480c280c469b6af5caad313c205610b32fad68 .'`
- `verificar.sh codigos-servidor final 'HOME=/home/cesar timeout 2400 universal-pattern-detector --with-semgrep --base 22480c280c469b6af5caad313c205610b32fad68 .'`
  (salida 1 = hallazgo alto: se corrige; los escáneres no prueban ausencia de vulnerabilidades. Evidencia de que ambos aceptan `--base` (medida por el coordinador y repetida al redactar:
  `red-team-fuzzer --help` → «usage: red-team-fuzzer [-h] [--base BASE] [--todo] [--json] [--informe] [ruta]»;
  `universal-pattern-detector --help` → «usage: universal-pattern-detector [-h] [--base BASE] [--todo] [--json] [--with-semgrep] …».)
- `.superpowers/minimax/codigos-servidor/reporte.md`: `git log --oneline 22480c28..HEAD`,
  `git diff --stat 22480c28 HEAD` sin editar, qué comandos corrieron y una sección «Sin verificar» (obligatoria) con el comando EXACTO de
  cada suite que no corrió, cada una con la frase «NO verificado en esta tarea: requiere push/PR (fuera de alcance); pendiente antes de mergear»:
  - `npm --prefix app run test:reglas` (suite completa de reglas, incluida `firestore.rules.test.js`);
  - `npm --prefix app run test:funciones` (integración de functions con emuladores auth, firestore y functions);
  - solo si la sonda falló: el comando del paso 3 de la Tarea 4 (las dos suites del contrato,
    `FILTROS="tests/reglas/codigosEmisionServidor.rules.test.js tests/reglas/codigosAlcalde.rules.test.js" npm --prefix app run test:reglas`).
  Un reporte sin esta sección, o que diga «cubierto por el CI», no vale.

## Fuera de alcance
- Despliegue (functions, reglas, hosting), push, PR y cualquier merge hacia `develop` o `main`.
- PR #110 y cualquier otro PR o rama.
- Cambiar App Check (`consumeAppCheckToken`), MFA (`VENTAS_EXIGIR_MFA`), la vigencia (`VIGENCIA_MS`), el generador de
  códigos o el contrato de la callable.
- RIESGO RESIDUAL declarado: invalidar los códigos ya emitidos por un autorizador cuya sesión se revoca. La Tarea 2 solo
  impide emitir códigos NUEVOS. Un código creado justo antes de la revocación sigue en `codigos_autorizacion` y otro
  operador puede consumirlo hasta `VIGENCIA_MS` (75 000 ms = 75 s, `app/functions/compartido/codigoAutorizacion.js`),
  porque las reglas de consumo (`app/firestore.rules`, `match /codigos_autorizacion/{codigo}`, `allow update`) no
  comprueban `sesion_valida_desde` del autorizador. Mejora propuesta, aparte y NO implementada: que el consumo exija
  `sesionVigente` del autorizador (leyendo `usuarios/{autorizadorUid}`; ojo con el presupuesto de 1000 expresiones de las
  reglas, `docs/firestore-rules-budget-1000.md`) o, en servidor, que `sesionPropia`/desactivar un usuario marque como
  usados sus códigos vivos.
- Que `GestionFerias.jsx:536` pinte el `error` del hook (hoy no lo pinta en ningún lugar).
- Retroceso exponencial o corte de la rotación de 60 s del panel ante un rechazo; cerrar la sesión desde el panel
  (lo hace `AuthGuard`).
- Reescribir reglas de Firestore o tests de reglas ajenos; editar `app/src/lib/*` o `app/functions/compartido/*`.
- Corregir fallas previas de `graneros/develop` que no se deban a la fusión.
- `npm update`, cambios de `package.json` o `package-lock.json`.

## Crítica del plan
- Los números 12, 35 y 28 están medidos sobre un árbol de prueba equivalente al de la fusión (no era un repositorio
  Git). Son criterios: si no coinciden, `bloqueo.md` y detenerse; el constructor nunca ajusta el número.
- La suite jsdom completa de `app` no la pude terminar en el árbol de prueba (equipo cargado y `/tmp` sin inodos).
  Verificado de `app`: `permisos.test.js` pasa con 28 y `compartidoFunciones.test.js` da 35. Falta confirmar el resto
  tras la fusión; el paso 8 de la Tarea 1 lo hace, con un plan de regeneración de la tabla de
  `docs/PERMISOS-POR-ROL.md` si `rolFiscalizador.test.js` falla. Riesgo medio.
- En functions, el único fallo del árbol de prueba fuera de lo del plan fue `paramsVersionados.test.js (e)`, por no ser
  repositorio Git (`git check-ignore`); en el worktree real debe pasar.
- Entre el commit de fusión y la Tarea 2 la guardia de sesión está en rojo (inevitable: la lista exacta de manejadores
  no puede ir en la fusión sin la llamada). El hook del repo no corre tests, así que no frena el commit.
- `exigirSesionVigente` va ANTES de `verificarEmisor`: un emisor revocado recibe `no_autorizado` aunque ya no tuviera
  permiso, igual que `registrarVenta`. Un perfil inexistente (`perfil = null`) no se rechaza en ese punto (marca 0),
  pero lo rechaza `verificarEmisor` con `sin_permiso`; mismo comportamiento que las demás callables.
- La Tarea 3 muestra al usuario el mensaje del servidor para `no_autorizado`, `sin_permiso`, `sin_nombre` y `validacion`:
  son textos fijos en español definidos en `emitirCodigoAutorizacion.js:32-38,121-131` y `sesion.js:12`, sin datos del
  usuario. `servicio` y los errores sin detalle siguen con el aviso genérico (el mensaje de `servicio` es interno).
- Ventana de exposición del riesgo residual: un código emitido en el último instante antes de la revocación puede
  consumirse hasta 75 s después (`VIGENCIA_MS`); además, un token revocado sigue siendo válido hasta que vence solo para
  las rutas que no comprueban `sesion_valida_desde` (las callables sí lo comprueban tras este plan).
- Orden de chequeos: validación antes de sesión revocada, igual que `registrarVenta` (cita en el Diagnóstico); fijado
  con un test.
- No se pudieron correr las reglas ni la integración con emulador; el contrato «crear código desde el cliente = denegado»
  se apoya en `codigosEmisionServidor.rules.test.js` y en la comprobación estática. Los tests de reglas de develop que
  siembran códigos lo hacen con `withSecurityRulesDisabled`/`sembrar` (revisión por búsqueda de texto: ningún
  `assertSucceeds(setDoc(... "codigos_autorizacion" ...))` por cliente), pero solo el CI lo confirma.
- Primera ronda de Opus: aplicados los puntos 1 (`npm ci` tras fusionar, paso 7 de la Tarea 1), 2 (rojos con
  `esperar-rojo.sh` y `cd <paquete> && npx vitest`, ya no `--rojo` ni `npm --prefix … exec`), 3 (números como criterio,
  `bloqueo.md` si no coinciden), 4 (unión de todos los nombres de `LLAMABLES` y `comprobar-llamables.sh`), 5 (mensaje
  de fusión en español), 6 (commit de la fusión tras las comprobaciones estáticas, suites después, sin plan B),
  7 (`comprobar-marcadores.sh` anclado y `diff --cached --check` acotado), 8 (timeouts ≥ 2400 s, sin paralelo,
  `FAKETIME_LIB`, `puertosLibres.mjs` y restaurar `firebase.test.json`), 9 (lectura del cliente en el Diagnóstico y
  Tarea 3 con test), 10 (escáneres con `--base 22480c28…`, `HOME=/home/cesar` en el segundo, como indicó el
  coordinador), 11 (el plan ya no instruye a quien construye sobre quién construye, revisa o sella) y 12 (las cuatro
  premisas comprobadas con `git show` y citadas; `comprobar-premisas.sh` en el paso 1). Falso positivo parcial en el
  punto 4: la crítica sugería exigir que TODA `export const X = onCall(` esté en `LLAMABLES`; develop mismo no lo
  cumple (p. ej. las callables de bloqueo, grilla y puesto extra no están), así que el control es «no se pierde ningún
  nombre de ninguno de los dos lados».
- Segunda ronda de Opus: aplicados los puntos 1 y 2 (los rojos comparan la lista EXACTA de tests fallidos por nombre
  completo y la cantidad de pasados con el reporte `--reporter=json` de Vitest y `NO_COLOR=1 FORCE_COLOR=0`; ya no se
  busca texto como `1 failed`; el script se probó contra un árbol de prueba y rechaza una lista distinta); 3 (la Tarea 4
  tiene una sonda del entorno FUERA de `verificar.sh`: si falla, nada se registra, se anota «reglas al CI» en `reporte.md` y
  no es bloqueo; `timeout 2400` fijado en el comando; el puerto real del emulador es 8385, no 8380); 4 (comando literal
  `node --input-type=module -e` que reemplaza el bloque entre `<!-- tabla-permisos:inicio -->` y `<!-- tabla-permisos:fin -->`
  de `docs/PERMISOS-POR-ROL.md`, con comprobación en verde de `rolFiscalizador.test.js`; probado idempotente); 5 (verificado:
  `app/tests/unit/publicacionArbolFinal.test.js:26-28` exige el árbol limpio y `paramsVersionados.test.js:73` usa
  `git check-ignore`; las Tareas 2 y 3 corren solo tests focales antes del commit y la suite completa después, con
  `test -z "$(git status --short)"`); 6 (el test de la Tarea 3 renderiza `CodigoDinamicoDisplay` con el hook real y espera
  el texto en la alerta; citas corregidas: hook `:587-615`, panel `:54` y `:188-192`) y la sección «Datos de cliente: no».
  Ninguna objeción de esta ronda fue falso positivo. (Corregido en la tercera ronda: el rojo de la Tarea 1
  tiene 14 entradas = 32 tests y pasan 31.)
- Tercera ronda de Opus: aplicados los puntos 1 (la guardia de la Tarea 1 pasa a «31»: 1 + 14·2 + 3 = 32 tests, cae 1; la
  fórmula coincide con lo medido con 15 entradas: 34), 2 (tras regenerar la tabla se repiten el chequeo de árbol limpio y
  la suite completa de `app` con el MISMO texto literal), 3 (`findByText(..., {}, { timeout: 10000 })` y
  `afterEach` con `cleanup()` y `vi.restoreAllMocks()`), 4 (la Tarea 3 sigue el patrón de `mensajeErrorFuncion`: mensaje del
  servidor para `no_autorizado`, `sin_permiso`, `sin_nombre` y `validacion`; genérico solo para `servicio` y errores sin
  detalle; tests ajustados y rojo medido: 4 caen y 4 pasan; verde de 18 tests; ampliado en la cuarta ronda a 20), 5 (riesgo residual y mejora aparte en
  «Fuera de alcance», ventana de 75 s en esta Crítica), 6 (test que fija `validacion` antes de la sesión revocada, con cita a
  `registrarVenta.js:29` y `:53`; el rojo de la Tarea 2 pasa a «3 caen, 3 pasan», medido) y 7 (la sonda usa
  `puertosLibres.mjs` con `trap` que restaura `firebase.test.json`, corre una sola vez y deja su resultado en `reporte.md`;
  el repo no tiene otro candado del emulador). Ningún punto fue falso positivo.
- Cuarta ronda de Opus: aplicados los puntos 1 (`git add` del archivo de test nuevo antes de cada `commit --only`, Tareas 2
  y 3), 2 (la Tarea 3 suma el caso `validacion` y el del código desconocido que fija la lista cerrada: rojo medido 5 caen y 5
  pasan, verde de 20 tests), 3 (el paso 1 de la Tarea 4 registra siempre `comprobar-reglas.sh` con la etiqueta 4), 4 (el
  `trap` de restauración de `app/firebase.test.json` va dentro del mismo `bash -c` de `test:reglas`, probado en un repo temporal;
  chequeo de árbol limpio antes de `app test:unit` en la Verificación final) y 5 (`git -c merge.conflictStyle=diff3 merge`,
  probado: los marcadores salen como `||||||| <base>`). Ningún punto fue falso positivo.
- Quinta ronda de Opus: aplicados los puntos 1 (`sonda-emulador.sh` restaura con `git -C "$raiz" checkout -- app/firebase.test.json`
  y el `cd app` va en un subshell; probado en un repo temporal; la sonda exige además `git status --short -- app/firebase.test.json`
  vacío antes de seguir, si no `bloqueo.md`), 2 (la cita correcta es `useFirestore.js:504`; la Tarea 3 ancla por texto y se quitó
  «`:508`-ish» del Diagnóstico), 3 (se quitó «y con una sola llamada» del título y la aserción `toHaveBeenCalledTimes(1)`, que no detectaba nada;
  título actualizado a la vez en el test y en el comando de `esperar-rojo.sh`; verde focal de 20 tests re-medido) y 4 (regla de `bloqueo.md`
  si falla un test ajeno al foco en la Tarea 2 paso 7, la Tarea 3 paso 6 y la Verificación final, sin editar ese test ni la callable). Ningún
  punto fue falso positivo.
- Sexta ronda de Opus: aplicados los puntos 1 (cláusula de REINTENTO ÚNICO en el Entorno —ese archivo aislado, luego la misma suite con el
  mismo texto literal, luego `bloqueo.md`; nunca editar tests, fuentes ni 12/35/28— y referenciada en la Tarea 1 paso 8, la Tarea 2
  paso 7, la Tarea 3 paso 6 y la Verificación final), 2 (cabecera del test de la Tarea 3 corregida: los cuatro códigos con mensaje
  propio), 3 (mensaje de commit de la Tarea 3 exacto) y 4 (en vez de agregar un paso, el plan cita la línea de usage de
  `--help` de ambos escáneres con `--base`, medida por el coordinador y repetida al redactar). Ningún punto fue falso positivo.
- Séptima ronda de Opus: aplicados los puntos 1 (`FILTROS` solo con `codigosEmisionServidor` y `codigosAlcalde`; `firestore.rules.test.js` al CI;
  regla única «salida distinta de 0 → `bloqueo.md`», sin «se anota»; espera fuera de la hora 03 UTC antes del comando registrado, probada),
  2 (el comentario de `reportes.test.js` ya no fija una cifra de exports; el 12 sigue siendo el criterio) y 3 (`sonda-emulador.sh` comprueba que
  `firebase-tools` 15.34.0 está en la caché de npx antes de `emulators:exec`, para no confundir una descarga con «el emulador no arranca»;
  probado en esta máquina: la versión está en caché). Ningún punto fue falso positivo.
- Novena ronda de Opus: aplicados los puntos 1 (`comprobar-reglas.sh` acota el bloque `codigos_autorizacion` con el awk robusto, exige un único
  `allow create: if false;` y rechaza `allow write`; la sangría de 4 espacios del `match` y del cierre `    }` se confirmó en el árbol fusionado
  de prueba y el script falla si no la encuentra; probado en archivos temporales: 0 con reglas bien —fusionadas y de HEAD—, ≠ 0 con
  `create: if true`, con el `allow create` quitado, con `allow write` y con otra sangría) y 2 («quedan al CI» reemplazado en todos los lugares por
  «NO verificado en esta tarea: requiere push/PR (fuera de alcance); pendiente antes de mergear», y `reporte.md` exige una sección «Sin verificar» con los comandos exactos). Se conservaron «¿Amerita un patrón nuevo?» y el
  «Si no, `bloqueo.md`» del paso de `npm ci`. Ningún punto fue falso positivo.

PLAN_LISTO
