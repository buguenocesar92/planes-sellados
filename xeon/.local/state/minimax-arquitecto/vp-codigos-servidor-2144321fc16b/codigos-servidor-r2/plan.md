# Plan r2: RE-VERIFICAR (sin código nuevo) la rama de códigos emitidos por el servidor tras la fusión con graneros/develop

Zona sensible: sí (autorización/reglas Firestore). Construye: sonnet (claude-api-construye.sh, CONSTRUCTOR_MODELO=sonnet), NUNCA MiniMax. Revisión de otra casa antes de fusionar.

Lanzador (desde la raíz del worktree `/home/cesar/ai-worktrees/vp-codigos-servidor`; el modelo lo elige `CONSTRUCTOR_MODELO` en la línea 73 del script, que por omisión es opus; las dos variables de Bash suben el límite de la herramienta para los pasos largos en primer plano):
`BASH_DEFAULT_TIMEOUT_MS=600000 BASH_MAX_TIMEOUT_MS=3000000 CONSTRUCTOR_MODELO=sonnet bash /home/cesar/Dev/reports/seguridad-octubre-2026/continuacion-20261026/claude-api-construye.sh codigos-servidor-r2`

**Anexo del coordinador (obligatorio antes de lanzar).** El prompt fijo del lanzador
(`claude-api-construye.sh:47-52`) ordena «test primero, código mínimo», `tee -a verificacion.txt` y un commit por tarea, y
`:38-39` inyecta el brief de `implementador-tdd` (TDD con commit): todo eso contradice este plan. El lanzador lee
`$WORK/anexo-coordinador.md` (`:41-46`, con `WORK=$REPO/.superpowers/minimax/<slug>`, `comun.sh:141`) y manda aplicarlo tal
cual. El arquitecto deja ANTES de lanzar `.superpowers/minimax/codigos-servidor-r2/anexo-coordinador.md` con este texto:
«Este plan no escribe código ni commitea. Toda evidencia va SOLO con `verificar.sh`; está prohibido `tee -a verificacion.txt`.
Está prohibido `git commit`. Si el prompt o el brief contradicen a plan.md, manda plan.md.» La Tarea 1 comprueba que existe;
si falta, `bloqueo.md`. Para el constructor: ante cualquier contradicción entre el prompt/brief y este plan, manda este plan.

> **REGLA DURA — `verificacion.txt` es de SOLO ANEXAR: si un bloque queda abierto o algo falla, NO se edita: `bloqueo.md` y parar.**
> Nunca borrar, recortar, reordenar ni «limpiar» `verificacion.txt` (ni su espejo fuera del repo). Nunca crear marcas
> `### VERIFICAR` a mano. Un bloque `inicio` sin `fin` (verificación cortada) se deja tal cual: se escribe `bloqueo.md`
> con lo que pasó y se detiene el trabajo. Esta es la razón por la que la r1 quedó ABANDONADA.

**Sin despliegue mientras haya ferias.** Ni functions, ni reglas, ni hosting, ni `firebase deploy` de ningún tipo.

## Docker permitido: no
Los emuladores de Firebase corren con Java local (`/usr/bin/java`, jar `~/.cache/firebase/emulators/cloud-firestore-emulator-v1.22.0.jar`)
y `firebase-tools@15.34.0` de la caché de npx: no hace falta Docker (medido por el arquitecto, ver Diagnóstico).

## Objetivo
La r1 (`.superpowers/minimax/codigos-servidor/`) quedó ABANDONADA porque el constructor editó `verificacion.txt`
(retiró un bloque abierto, ver `codigos-servidor/reporte.md`, hallazgo 2). Su evidencia no vale. Este plan NO escribe
código ni commitea: re-ejecuta, sobre HEAD `f8302b887b14eeac6f35f3493412d56eebe470cb`, los rojos y verdes de las Tareas 2,
3 y 4 de la r1 y la verificación final, y los registra con evidencia nueva en
`.superpowers/minimax/codigos-servidor-r2/verificacion.txt` (que hoy NO existe).

Commits que se verifican y NO se tocan (rama `feature/claude-codigos-servidor-develop-20261206`, worktree
`/home/cesar/ai-worktrees/vp-codigos-servidor`):
- `f5809d598f37a4967a00c79f4dd94014cb867d8d` fusión de `graneros/develop` (padres: `^1` = `aec7407838bad33dcc316b5e449e02450703c0af`, punta del PR #119; `^2` = `22480c280c469b6af5caad313c205610b32fad68`, `graneros/develop`).
- `96cbdb96793d02d155745dc23d35c69e972269f2` la callable `emitirCodigoAutorizacion` rechaza la sesión revocada.
- `f8302b887b14eeac6f35f3493412d56eebe470cb` el panel muestra el motivo del servidor.

## Base de revisión
Este plan no commitea, así que no tiene diff propio: lo que se revisa es lo que la rama aporta a `graneros/develop`.
**Base de revisión: `22480c280c469b6af5caad313c205610b32fad68`** (= `git rev-parse f5809d5^2`, la punta de `graneros/develop`
que se fusionó). Medido: `git merge-base --is-ancestor 22480c280c469b6af5caad313c205610b32fad68 HEAD` sale 0 (es ancestro de
HEAD); `git diff --shortstat 22480c28 f8302b88` = «34 files changed, 1140 insertions(+), 219 deletions(-)», 111 049 bytes de
parche, 7 commits en `22480c28..f8302b88` (los 4 de #119 `c1c3893d 9d0b2812 dfe78dbf aec74078`, la fusión `f5809d59` y los
fixes `96cbdb96` y `f8302b88`). Es la misma base que usan los escáneres de la Verificación final. Se descarta
`aec74078` (= `f5809d5^1`): contra esa base el diff es de 332 archivos (+24 116 −2 943) porque arrastra todo lo que trajo
develop, que no es de esta rama. Lo hecho después de fusionar se ve con `git diff f5809d59 f8302b88` (5 archivos, +228 −1).

Orden exacto para el arquitecto (el constructor no toca `base.txt`). `sellar` escribe en `base.txt` el HEAD del momento
(`claude-arquitecto.sh:712`, `git -C "$REPO" rev-parse HEAD > "$STATE/base.txt"`), que aquí es `f8302b88`: contra esa base el
diff queda vacío y `revisar` respondería «nada que revisar». Por eso, en este orden:
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh sellar codigos-servidor-r2`
   (desde la raíz del worktree).
2. DESPUÉS de sellar:
   `printf '%s\n' 22480c280c469b6af5caad313c205610b32fad68 > /home/cesar/.local/state/minimax-arquitecto/vp-codigos-servidor-2144321fc16b/codigos-servidor-r2/base.txt`
   (ruta de `STATE` calculada con `iniciar codigos-servidor-r2` de `comun.sh:135-145` desde la raíz del worktree, con
   `XDG_STATE_HOME` sin definir: `$HOME/.local/state/minimax-arquitecto/<basename del repo>-<12 hex del sha256 de su ruta real>/<slug>`).
3. Comprobarlo ANTES de `revisar`:
   `cat /home/cesar/.local/state/minimax-arquitecto/vp-codigos-servidor-2144321fc16b/codigos-servidor-r2/base.txt` debe
   imprimir exactamente `22480c280c469b6af5caad313c205610b32fad68`.
Si se vuelve a sellar (por un replan o por cualquier motivo), `sellar` pisa `base.txt` otra vez: hay que repetir los pasos 2 y 3.

## Datos de cliente: no
Solo rutas, nombres de funciones y datos ficticios (`@prueba.invalid`, uids de prueba).

## Diagnóstico
Medido por el arquitecto el 2026-12-06 sobre HEAD `f8302b88` con el árbol limpio, sin Docker y dejando el worktree igual:

- Estado: `git status --porcelain` vacío; `.superpowers/` ignorado (`.gitignore:52`, `git check-ignore -v` lo confirma);
  `node_modules` de `app` y `app/functions` ya instalados (no hace falta `npm ci`).
- Fix de la Tarea 2 en `app/functions/src/codigos/emitirCodigoAutorizacion.js:14` (`import { exigirSesionVigente } from "../sesion.js";`)
  y `:157` (`exigirSesionVigente(perfil, request, ErrorCodigo);`). Fix de la Tarea 3 en `app/src/hooks/useFirestore.js:512`
  (`CODIGOS_CON_MENSAJE`) y `:540` (elección del aviso en el `catch`).
- **Comando de reglas de la r1 (Tarea 4) no filtraba.** `app/package.json:13` define `test:reglas` como
  `node ../scripts/ci/relojDeMediodia.mjs '<emulators:exec … "vitest run ${FILTROS:-tests/reglas} --no-file-parallelism">'`.
  `scripts/ci/relojDeMediodia.mjs:145` toma los filtros SOLO de los argumentos (`const [comando, ...filtros] = argumentos;`),
  `:150` los valida (`filtrosValidos`: rutas simples) y `:125-128` (`entornoDelComando`) pone `env.FILTROS` desde esos
  argumentos o lo BORRA (`delete env.FILTROS`): un `FILTROS=…` del entorno nunca llega. Por eso la r1 corrió la suite
  completa (98 archivos, 1300 tests, ~33 min). El comando correcto pasa las rutas tras `--`
  (`npm --prefix app run test:reglas -- <ruta> <ruta>`; `npm` las agrega al final del script y llegan a `filtros`).
  Es lo mismo que hace el CI: `.github/workflows/ci-cd.yml:413` (`npm run test:reglas -- $ARCHIVOS_REGLAS`).
  **Medido** (23:34 UTC, sin libfaketime): `node scripts/ci/puertosLibres.mjs && timeout 2400 npm --prefix app run test:reglas -- tests/reglas/codigosEmisionServidor.rules.test.js tests/reglas/codigosAlcalde.rules.test.js`
  → la línea `Running script: vitest run tests/reglas/codigosEmisionServidor.rules.test.js tests/reglas/codigosAlcalde.rules.test.js --no-file-parallelism`,
  `Test Files  2 passed (2)`, `Tests  6 passed (6)`, `Script exited successfully (code 0)`, salida 0, 17 s; el `trap` restauró
  `app/firebase.test.json` y `git status --porcelain` quedó vacío.
- Decisión sobre la suite completa de reglas: NO se corre en local en este r2. El contrato de la rama
  (`codigos_autorizacion`: crear denegado al cliente; lectura/consumo) está en esos 2 archivos; la suite completa
  (98 archivos, ~33 min) la corre el job «Tests de reglas Firestore (emulador)» del CI de GitHub (`ci-cd.yml`, job
  `test-reglas`, fragmentado, con libfaketime) sobre el commit publicado, que es además el único entorno con el reloj
  fijo de `relojDeMediodia.mjs` (aquí no existe `/usr/lib/x86_64-linux-gnu/faketime/libfaketime.so.1`: corre con el
  reloj real y advierte).
- Integración de functions (`npm --prefix app run test:funciones`, `app/package.json:14`, emuladores auth+firestore+functions):
  SÍ corre en local sin Docker. **Medido** (23:40 UTC): `node scripts/ci/puertosLibres.mjs && timeout 1500 npm --prefix app run test:funciones`
  → primero los unitarios de functions (`Test Files  39 passed (39)`, `Tests  568 passed (568)`), luego
  `Running script: npm --prefix functions run test:integracion` con `Test Files  27 passed (27)`, `Tests  351 passed (351)`,
  `Script exited successfully (code 0)`; salida 0, 206 s; `app/firebase.test.json` restaurado por el `trap` y árbol limpio.
  Entra en la Verificación final (la r1 la había dejado sin verificar). El CI de GitHub la repite en el job
  «Tests de funciones (emuladores)» (`ci-cd.yml:281`) con libfaketime.
- **Puertos fijos de los emuladores.** `app/firebase.test.json:4-9` declara solo `firestore` (8385), `auth` (9380) y
  `functions` (5380), con `"ui": { "enabled": false }`; NO declara `hub` ni `logging`. `scripts/ci/puertosLibres.mjs:11`
  lista `["firestore", "auth", "functions", "hub", "logging"]` pero `:29-30` salta los que el archivo no declara, así que
  solo mueve los tres primeros (a 20000-39999). **Medido** con `ss -ltnp` durante `test:funciones`: además de los tres
  puertos movidos y puertos efímeros, escuchan fijos hub 4400 (127.0.0.1 y ::1), logging 4500, eventarc 9299 y tasks 9499
  (proceso node de firebase-tools) y el websocket del emulador de Firestore 9150 (java; se abre aunque la UI esté
  desactivada). `test:reglas` (solo firestore) usa 4400, 4500 y 9150. No hay otros puertos fijos. La guardia de puertos
  del Entorno cubre los cinco; medido: con el emulador arriba informa los cinco ocupados y espera, y al terminar sale 0.
- **Rojos.** Mismo criterio que la r1 (`esperar-rojo.sh`: reporte JSON de Vitest, lista EXACTA de tests fallidos por
  nombre completo, cantidad exacta de pasados, sin omitidos; nunca `--rojo`, que acepta cualquier salida ≠ 0). Como los
  fixes ya están commiteados, el rojo se reproduce SIN tocar el worktree de trabajo: `rojo-en-padre.sh` crea un worktree
  temporal en `/home/cesar/ai-worktrees/vp-codigos-r2-rojo` sobre el commit SIN el fix, trae SOLO el archivo de test desde
  el commit CON el fix (`git checkout <commit> -- <test>`), enlaza los `node_modules` del worktree principal, corre
  `esperar-rojo.sh` y, con un `trap`, borra los enlaces y el worktree temporal (`git worktree remove --force` + `prune`).
  No hay hook `post-checkout` en el repo (`.git/hooks`: `post-commit`, `pre-commit`, `pre-push`). **Medido**, los tres
  con salida 0, worktree temporal borrado y `git status` limpio (re-medidos tras mover el `trap`, ver abajo):
  - Tarea 2, callable: padre `f5809d5` + `emitirCodigoSesionRevocada.test.js` de `96cbdb9` → caen 3, pasan 3, total 6 (1,5 s).
  - Tarea 2, guardia: padre `f5809d5` + `sesionGuardia.test.js` de `96cbdb9` → cae 1, pasan 33, total 34.
  - Tarea 3, panel: padre `96cbdb9` + `codigoSesionRevocadaCliente.test.js` de `f8302b8` → caen 5, pasan 5, total 10 (13 s).
  - Tarea 4: el rojo NO aplica. La Tarea 4 no cambió código: las reglas de `codigos_autorizacion` vienen de #119
    (`aec74078`, fuera de esta rama) y la fusión las auto-fusionó sin conflicto. Un rojo exigiría reponer las reglas
    previas a #119, que es re-verificar #119 y no la fusión. Lo que la Tarea 4 sí prueba es que tras la fusión el bloque
    sigue con `allow create: if false;` (estático) y que los 2 archivos del contrato pasan contra el emulador.
- **Reloj y unitarios.** Los unitarios de `app/functions` no dependen de la hora. Evidencia: en `app/functions/tests/unit`
  hay 0 archivos con `useFakeTimers`/`setSystemTime` y 0 con `new Date()`/`Date.now()`; las fuentes usan el reloj real solo
  como valor por omisión inyectable (p. ej. `emitirCodigoAutorizacion.js:146` `ahora = () => Date.now()`,
  `registrarVenta.js:14`, `jornadaDia.js:53`) y los tests fijan la hora. **Medido**: con un preload que desplaza
  `Date`/`Date.now()` de cada proceso de Vitest a las 03:30 UTC (`NODE_OPTIONS=--import <shim>`, se comprobó que se cargó
  en cada worker) `npm --prefix app/functions run test:unit` dio 39 archivos / 568 tests en verde, y lo mismo a las 02:30
  UTC; los focales de `app` de la Tarea 3 (3 archivos, 20 tests) también pasaron a las 03:30 UTC. Por eso el final 1 y
  los rojos/verdes focales no llevan guardia de hora.
- Verdes focales medidos: functions (3 archivos) `Test Files 3 passed (3)`, `Tests 70 passed (70)`; app (3 archivos)
  `Test Files 3 passed (3)`, `Tests 20 passed (20)`. Suite unitaria de functions: 39 archivos, 568 tests, 11 s. La suite
  unitaria de `app` (jsdom) dio en la r1 573 archivos (+1 omitido), 6286 tests (+6 omitidos), ~636 s: no se re-midió.
- Herramientas del r2 (ya creadas por el arquitecto en `.superpowers/minimax/codigos-servidor-r2/`, no versionadas):
  `esperar-rojo.sh` y `comprobar-reglas.sh` (copias byte a byte de las de la r1), `rojo-en-padre.sh` y `guardias-emulador.sh` (nuevos). Sus sha256
  están fijados en `herramientas.sha256`; la Tarea 1 los comprueba. NO se editan: si el sha256 no coincide, `bloqueo.md`.

## Patrones de diseño (Refactoring Guru)
- ¿La solución amerita un patrón de diseño? **No**: el r2 no escribe código de la aplicación; solo re-ejecuta verificaciones sobre commits ya hechos.

## Entorno (vale para todas las tareas)
- Todo se corre desde la raíz del worktree `/home/cesar/ai-worktrees/vp-codigos-servidor` (ahí corre `verificar.sh`).
  `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación es
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 <N|final> '<comando>'`
  con el `<comando>` LITERAL de este plan (copiar y pegar; ni un espacio distinto). Ningún comando de este plan usa `--rojo`.
- Los hooks de la sesión bloquean `cd <relativo> && …`: los comandos de este plan usan rutas absolutas dentro de `bash -c '…'`,
  `npm --prefix` o `git -C`. No cambiarlos.
- Node: los comandos ya llevan `export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH`.
- UNA verificación a la vez (nunca dos `verificar.sh` en paralelo; sale 75 si se pisan).
- **PASOS LARGOS EN PRIMER PLANO CON `timeout: 2700000`, OBLIGATORIO.** La Tarea 4 paso 3 y la Verificación final pasos 1b,
  3, 4 y 5 se lanzan con la herramienta Bash en PRIMER PLANO y el parámetro `timeout: 2700000` (45 min, por encima del
  `timeout 2400` que lleva cada comando dentro). Sin ese parámetro la herramienta corta a los 120 s (su límite por omisión;
  el lanzador lo sube a 600 s con `BASH_DEFAULT_TIMEOUT_MS`, que tampoco alcanza: `app test:unit` dura ~636 s y el final 1b
  ~206 s), y una verificación cortada deja un bloque abierto, que es `bloqueo.md` (REGLA DURA). NO usar
  `run_in_background` para `verificar.sh`. Nunca matar un `verificar.sh` en curso. El resto de los pasos (todos < 60 s
  medidos) van también con `timeout: 2700000` para no depender del límite por omisión.
- PROHIBIDO: editar, crear, borrar o commitear cualquier archivo versionado; `git commit`, `git reset`, `git checkout <rama>`,
  `git stash`, `git merge`, `git rebase`, `git fetch`, `git push`; `npm install`/`npm ci`/`npm update`; Docker; `pkill -f`
  (si hay que matar algo, por PID); leer `.env*` o secretos; tocar `.githooks`, `~/.claude` o `verificacion.txt` a mano;
  editar los scripts de `herramientas.sha256` o este plan.
- Única excepción: `app/firebase.test.json` lo reescribe `puertosLibres.mjs` y lo restaura el `trap` (`git checkout -- app/firebase.test.json`) dentro del mismo `bash -c` de la Tarea 4 paso 3 y del final 1b. Fuera de esos dos comandos no se toca. Si queda modificado, es `bloqueo.md`; no se restaura a mano.
- Lo único que el constructor escribe: `verificacion.txt` (solo vía `verificar.sh`), `reporte.md` y, si hace falta,
  `bloqueo.md`, todos en `.superpowers/minimax/codigos-servidor-r2/`. Los scripts del r2 escriben `resultado-rojo.json` y
  `resultado-rojo.err` en esa misma carpeta (ignorada), y `rojo-en-padre.sh` crea y borra
  `/home/cesar/ai-worktrees/vp-codigos-r2-rojo`.
- REINTENTO ÚNICO ante un rojo en una suite completa (`app test:unit` o `app/functions test:unit`) por un archivo AJENO a los
  focos (focos: `emitirCodigoSesionRevocada.test.js`, `sesionGuardia.test.js`, `emitirCodigoAutorizacion.test.js`,
  `codigoSesionRevocadaCliente.test.js`, `hookCodigoAutorizacion.test.js`, `codigoServidorCliente.test.js`):
  (1) FUERA de `verificar.sh`, correr ese archivo aislado una vez
  (`bash -c 'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; cd /home/cesar/ai-worktrees/vp-codigos-servidor/<app|app/functions> && npx vitest run <archivo>'`)
  y anotar el resultado en `reporte.md`; (2) si pasa aislado, repetir la suite con `verificar.sh` y el MISMO texto literal
  (el bloque rojo anterior queda como evidencia; no se toca); (3) si vuelve a fallar, `bloqueo.md` y parar. Un rojo en un
  test de foco, en un rojo esperado o en el comando de reglas no tiene reintento: `bloqueo.md` y parar.
- GUARDIAS, FUERA de `verificar.sh`, justo antes (inmediatamente, sin otro paso en medio) de cada comando que las pide.
  Script `.superpowers/minimax/codigos-servidor-r2/guardias-emulador.sh` (fijado en `herramientas.sha256`):
  - Hora: `bash .superpowers/minimax/codigos-servidor-r2/guardias-emulador.sh hora` espera mientras la hora UTC esté en
    [02:20, 04:02) (`m=$((10#$(date -u +%H)*60+10#$(date -u +%M)))`, espera si `140 <= m < 242`). Sin libfaketime,
    entre las 03 y las 04 UTC no hay jornada válida y los tests de venta fallan por la hora; el margen cubre una suite
    que arranca antes y cruza esa franja. Va antes de: Tarea 4 paso 3, final 1b y final 3.
  - Hora y puertos: `bash .superpowers/minimax/codigos-servidor-r2/guardias-emulador.sh hora puertos` además comprueba con
    `ss -ltn | grep -E ':(4400|4500|9150|9299|9499)\b'` que estén libres los puertos fijos que `puertosLibres.mjs` NO mueve
    (ver Diagnóstico), espera hasta 30 min comprobando cada minuto y, si siguen ocupados, sale 1: entonces `bloqueo.md` con
    su salida y NO se lanza el comando. Va antes de: Tarea 4 paso 3 y final 1b (los que levantan emuladores).
  Las guardias van en primer plano con `timeout: 2700000`. La de hora puede esperar hasta 102 min (02:20–04:02): si la
  herramienta la corta, no pasa nada (está FUERA de `verificar.sh`, no deja bloque): se vuelve a correr la misma guardia
  hasta que salga 0, y recién entonces se lanza el comando.
  - No llevan guardia de hora el final 1 ni los rojos y verdes focales de las Tareas 2 y 3: no dependen del reloj
    (evidencia en el Diagnóstico). El final 1b la lleva por la integración con emuladores (siembra la jornada con el reloj
    real, `relojDeMediodia.mjs:4-10`) y el final 3 por la suite completa de `app`, que no se midió con reloj desplazado.
- Cualquier salida inesperada (código distinto del esperado, conteo distinto, archivo distinto, `git status` sucio,
  worktree temporal que ya existe): `bloqueo.md` con la salida y parar. NO ajustar números, listas ni comandos.

## Tarea 1: estado de partida y herramientas del r2

### Pasos
1. HEAD, padres de la fusión, árbol limpio y sin restos del worktree temporal (salida 0, imprime `estado-ok`):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 1 'test "$(git rev-parse HEAD)" = f8302b887b14eeac6f35f3493412d56eebe470cb && test "$(git rev-parse f5809d5^1)" = aec7407838bad33dcc316b5e449e02450703c0af && test "$(git rev-parse f5809d5^2)" = 22480c280c469b6af5caad313c205610b32fad68 && test "$(git rev-parse f8302b8^)" = 96cbdb96793d02d155745dc23d35c69e972269f2 && test "$(git rev-parse 96cbdb9^)" = f5809d598f37a4967a00c79f4dd94014cb867d8d && test -z "$(git status --short)" && test ! -e /home/cesar/ai-worktrees/vp-codigos-r2-rojo && echo estado-ok'`
1a. Anexo del coordinador presente (salida 0, `anexo-ok`; si falla, `bloqueo.md`: no lo crea el constructor):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 1 'test -s .superpowers/minimax/codigos-servidor-r2/anexo-coordinador.md && echo anexo-ok'`
2. Herramientas íntegras (salida 0; cuatro líneas `…: OK` — `esperar-rojo.sh`, `comprobar-reglas.sh`, `rojo-en-padre.sh`, `guardias-emulador.sh`):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 1 'sha256sum -c .superpowers/minimax/codigos-servidor-r2/herramientas.sha256'`
3. Copias compartidas coherentes (salida 0; imprime «functions/compartido coincide con src/lib»):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 1 'bash -c '"'"'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix app/functions run verificar-compartido'"'"''`

### Criterio de aceptación
Los cuatro bloques (pasos 1, 1a, 2 y 3) con `exit=0`. Si el paso 1 falla (HEAD movido por otra sesión, árbol sucio, resto de
`vp-codigos-r2-rojo`): `bloqueo.md` con `git log --oneline -5`, `git status --short` y `git worktree list`; no limpiar nada.

## Tarea 2: `emitirCodigoAutorizacion` rechaza la sesión revocada (re-verificación de `96cbdb9`)

### Pasos
1. ROJO de la callable sobre el commit sin el fix (`f5809d5`) con el test de `96cbdb9`. Salida 0; la salida muestra
   `A	app/functions/tests/unit/emitirCodigoSesionRevocada.test.js`, los 3 fallidos de abajo y `pasan: 3  total: 6`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 2 'bash .superpowers/minimax/codigos-servidor-r2/rojo-en-padre.sh f5809d598f37a4967a00c79f4dd94014cb867d8d 96cbdb96793d02d155745dc23d35c69e972269f2 app/functions tests/unit/emitirCodigoSesionRevocada.test.js 3 "emitirCodigoAutorizacion con la sesión revocada rechaza el token anterior a la marca de revocación y no crea ningún código" "emitirCodigoAutorizacion con la sesión revocada rechaza por sesión revocada antes de evaluar permisos: no revela si el emisor tenía permiso" "emitirCodigoAutorizacion con la sesión revocada un token sin auth_time con la marca puesta también se rechaza (falla cerrado)"'`
1a. Inmediatamente después del paso 1: el worktree temporal ya no existe y el árbol sigue limpio (salida 0, `limpio-ok`):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 2 'test ! -e /home/cesar/ai-worktrees/vp-codigos-r2-rojo && test -z "$(git worktree list | grep vp-codigos-r2-rojo)" && test -z "$(git status --short)" && echo limpio-ok'`
2. ROJO de la guardia de sesión sobre `f5809d5` con `sesionGuardia.test.js` de `96cbdb9`. Salida 0; la salida muestra
   `M	app/functions/tests/unit/sesionGuardia.test.js`, 1 fallido y `pasan: 33  total: 34`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 2 'bash .superpowers/minimax/codigos-servidor-r2/rojo-en-padre.sh f5809d598f37a4967a00c79f4dd94014cb867d8d 96cbdb96793d02d155745dc23d35c69e972269f2 app/functions tests/unit/sesionGuardia.test.js 33 "toda callable comprueba la revocación de sesión codigos/emitirCodigoAutorizacion.js llama a exigirSesionVigente 1 vez/veces e importa src/sesion.js"'`
2a. Inmediatamente después del paso 2, el MISMO comando literal del paso 1a (salida 0, `limpio-ok`):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 2 'test ! -e /home/cesar/ai-worktrees/vp-codigos-r2-rojo && test -z "$(git worktree list | grep vp-codigos-r2-rojo)" && test -z "$(git status --short)" && echo limpio-ok'`
3. VERDE focal sobre HEAD. Salida 0; `Test Files  3 passed (3)` y `Tests  70 passed (70)`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 2 'bash -c '"'"'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; cd /home/cesar/ai-worktrees/vp-codigos-servidor/app/functions && npx vitest run tests/unit/emitirCodigoSesionRevocada.test.js tests/unit/sesionGuardia.test.js tests/unit/emitirCodigoAutorizacion.test.js'"'"''`

### Criterio de aceptación
Los 5 bloques (pasos 1, 1a, 2, 2a y 3, en ese orden) con `exit=0`. Si `rojo-en-padre.sh` sale ≠ 0 (otra lista de fallidos, otro conteo, el test pasó, el
worktree temporal ya existía): `bloqueo.md` con la salida; NO borrar a mano `vp-codigos-r2-rojo` ni reintentar en bucle.

## Tarea 3: el panel muestra el motivo del servidor (re-verificación de `f8302b8`)

### Pasos
1. ROJO sobre el commit sin el fix (`96cbdb9`) con el test de `f8302b8`. Salida 0; la salida muestra
   `A	app/tests/unit/codigoSesionRevocadaCliente.test.js`, los 5 fallidos de abajo y `pasan: 5  total: 10`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 3 'bash .superpowers/minimax/codigos-servidor-r2/rojo-en-padre.sh 96cbdb96793d02d155745dc23d35c69e972269f2 f8302b887b14eeac6f35f3493412d56eebe470cb app tests/unit/codigoSesionRevocadaCliente.test.js 5 "CodigoDinamicoDisplay con el hook real el panel pinta el mensaje del servidor en la alerta cuando el rechazo es no_autorizado" "crearCodigoAutorizacion con el rechazo del servidor sesión revocada (no_autorizado): muestra el mensaje del servidor y no devuelve código" "crearCodigoAutorizacion con el rechazo del servidor sin permiso (sin_permiso): muestra el mensaje del servidor, que explica la causa real" "crearCodigoAutorizacion con el rechazo del servidor sin nombre registrado (sin_nombre): muestra el mensaje del servidor, que dice qué hacer" "crearCodigoAutorizacion con el rechazo del servidor solicitud inválida (validacion): muestra el mensaje del servidor"'`
2. VERDE focal sobre HEAD. Salida 0; `Test Files  3 passed (3)` y `Tests  20 passed (20)`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 3 'bash -c '"'"'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; cd /home/cesar/ai-worktrees/vp-codigos-servidor/app && npx vitest run tests/unit/codigoSesionRevocadaCliente.test.js tests/unit/hookCodigoAutorizacion.test.js tests/unit/codigoServidorCliente.test.js'"'"''`
3. Worktree temporal borrado y árbol limpio (salida 0):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 3 'test ! -e /home/cesar/ai-worktrees/vp-codigos-r2-rojo && test -z "$(git worktree list | grep vp-codigos-r2-rojo)" && test -z "$(git status --short)" && echo limpio-ok'`

### Criterio de aceptación
Los 3 bloques con `exit=0`. Las suites completas no se repiten aquí: entre tareas del r2 no cambia ningún archivo, así que
corren una sola vez en la Verificación final.

## Tarea 4: reglas de `codigos_autorizacion` tras la fusión (sin cambios de código; comando de reglas corregido)

### Pasos
1. Estática (salida 0; imprime `reglas-ok`): el bloque `match /codigos_autorizacion/{codigo}` tiene un único
   `allow create: if false;`, ningún `allow write` y no quedan `esAutorizador`, `accionValida` ni `vinculoEmitidoValido`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 4 'bash .superpowers/minimax/codigos-servidor-r2/comprobar-reglas.sh'`
2. FUERA de `verificar.sh`, inmediatamente antes del paso 3: `bash .superpowers/minimax/codigos-servidor-r2/guardias-emulador.sh hora puertos`
   (salida 0 con `guardia-hora: ok …` y `guardia-puertos: ok …`; salida 1 → `bloqueo.md`, no se lanza el paso 3).
3. Las dos suites del contrato contra el emulador de Firestore, FILTRADAS por argumento (corrige el `FILTROS=` de la r1;
   ver Diagnóstico). Puertos libres con `puertosLibres.mjs` y restauración de `app/firebase.test.json` con `trap` dentro del
   mismo `bash -c`. Una sola vez, en primer plano con el parámetro `timeout: 2700000` de la herramienta Bash (Entorno):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 4 'bash -c '"'"'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH NO_COLOR=1; trap "git checkout -- app/firebase.test.json" EXIT; node scripts/ci/puertosLibres.mjs && timeout 2400 npm --prefix app run test:reglas -- tests/reglas/codigosEmisionServidor.rules.test.js tests/reglas/codigosAlcalde.rules.test.js'"'"''`
   Salida esperada exacta: `exit=0`, y en la salida (además del aviso de libfaketime, que es esperado en esta máquina):
   - `Running script: vitest run tests/reglas/codigosEmisionServidor.rules.test.js tests/reglas/codigosAlcalde.rules.test.js --no-file-parallelism`
   - `Test Files  2 passed (2)`
   - `Tests  6 passed (6)`
   - `Script exited successfully (code 0)`
   Si la línea `Running script:` dice `vitest run tests/reglas --no-file-parallelism` (no filtró) o el conteo no es 2/6,
   es `bloqueo.md` aunque la salida sea 0. Si sale ≠ 0 (incluido «port taken» o «unexpected error» por otra sesión que
   ocupó uno de los puertos fijos 4400, 4500, 9150, 9299 o 9499 entre la guardia y el comando): `bloqueo.md` con la salida;
   NO reintentar en bucle.
4. Árbol limpio tras el emulador (salida 0; el `trap` restauró `app/firebase.test.json` y `firestore-debug.log` está ignorado):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 4 'test -z "$(git status --short)" && echo limpio-ok'`

### Criterio de aceptación
Los 3 bloques con `exit=0` y las 4 líneas del paso 3 presentes en `verificacion.txt`. La suite completa de reglas queda para
el CI de GitHub (ver «Sin verificar»).

## Verificación final
Una a la vez, en este orden. Guardias del Entorno: `guardias-emulador.sh hora puertos` inmediatamente antes de 1b y
`guardias-emulador.sh hora` inmediatamente antes de 3. Los pasos 1b, 3, 4 y 5 van en primer plano con el parámetro `timeout: 2700000` de la herramienta Bash (nunca `run_in_background`).
REINTENTO ÚNICO del Entorno solo para un archivo ajeno a los focos.
1. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 final 'bash -c '"'"'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; npm --prefix app/functions run test:unit'"'"''`
   (salida 0; medido: `Test Files  39 passed (39)`, `Tests  568 passed (568)`).
1b. (Antes: `bash .superpowers/minimax/codigos-servidor-r2/guardias-emulador.sh hora puertos`, salida 0; si no, `bloqueo.md`.)
   Integración de functions con emuladores (auth, firestore, functions), puertos libres y `trap` de restauración en el mismo `bash -c`:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 final 'bash -c '"'"'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH NO_COLOR=1; trap "git checkout -- app/firebase.test.json" EXIT; node scripts/ci/puertosLibres.mjs && timeout 2400 npm --prefix app run test:funciones'"'"''`
   Salida esperada exacta: `exit=0`, y en la salida `Running script: npm --prefix functions run test:integracion`,
   `Test Files  27 passed (27)`, `Tests  351 passed (351)` y `Script exited successfully (code 0)` (medido: 206 s).
   Sin reintento: cualquier salida ≠ 0 (incluido «port taken») o conteo distinto → `bloqueo.md` con la salida.
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 final 'test -z "$(git status --short)" && echo limpio-ok'`
   (salida 0; la suite de `app` incluye `publicacionArbolFinal.test.js`, que exige el árbol limpio; además confirma que el
   `trap` del paso 1b restauró `app/firebase.test.json`).
3. (Antes: `bash .superpowers/minimax/codigos-servidor-r2/guardias-emulador.sh hora`.)
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 final 'bash -c '"'"'export PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH; timeout 2400 npm --prefix app run test:unit'"'"''`
   (salida 0; ~11 min; referencia de la r1: 573 archivos +1 omitido, 6286 tests +6 omitidos. Si `rolFiscalizador.test.js`
   falla: `bloqueo.md`; en el r2 NO se regenera la tabla ni se commitea nada).
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 final 'timeout 2400 red-team-fuzzer --base 22480c280c469b6af5caad313c205610b32fad68 .'`
   (salida 0; la r1 dio 0 ALTO, 0 MEDIO).
5. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 final 'HOME=/home/cesar timeout 2400 universal-pattern-detector --with-semgrep --base 22480c280c469b6af5caad313c205610b32fad68 .'`
   (salida 0; la r1 dio 0 ALTO, 0 MEDIO, 13 BAJO preexistentes de `useFirestore.js`). Salida 1 = hallazgo alto: en el r2 NO
   se corrige código; `bloqueo.md` con el hallazgo. Los escáneres no prueban ausencia de vulnerabilidades.
6. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh codigos-servidor-r2 final 'test "$(git rev-parse HEAD)" = f8302b887b14eeac6f35f3493412d56eebe470cb && test -z "$(git status --short)" && test ! -e /home/cesar/ai-worktrees/vp-codigos-r2-rojo && echo cierre-ok'`
   (salida 0: HEAD intacto, árbol limpio, sin worktree temporal).
7. `.superpowers/minimax/codigos-servidor-r2/reporte.md` (no versionado), con:
   - `git log --oneline --graph -4` y `git diff --stat 22480c28 HEAD` sin editar;
   - la tabla de comandos registrados con su `exit` (copiada de `verificacion.txt`, no inventada), las 4 líneas del paso 3 de
     la Tarea 4 y los conteos de las suites;
   - cualquier REINTENTO ÚNICO usado, con su salida;
   - la sección obligatoria «Sin verificar», con el comando EXACTO y la frase «NO verificado en local en el r2: queda para el CI
     de GitHub sobre el commit publicado (lo dispara el coordinador al abrir el PR que reemplaza #119)»:
     - `npm --prefix app run test:reglas` (suite completa de reglas, 98 archivos; job «Tests de reglas Firestore (emulador)»);
     - la ejecución con libfaketime (reloj de mediodía) de `test:reglas` y `test:funciones`: en local corren con el reloj real.
   Un reporte sin «Sin verificar», o que diga que la suite completa de reglas está verificada, no vale.

## Fuera de alcance
- Escribir o cambiar código, tests, reglas, docs, `package.json`/lockfiles; commits de cualquier tipo; tocar los commits
  `f5809d5`, `96cbdb9`, `f8302b8`.
- Push, PR, merge (a `develop` o `main`), tags y despliegue (functions, reglas, hosting). **Sin despliegue mientras haya ferias.**
  El PR que reemplaza #119 lo abre el coordinador, que también corre `ci-github.sh` sobre el commit publicado.
- Correr en local la suite completa de reglas (queda al CI de GitHub, ver Verificación final 7).
- Tocar la carpeta de la r1 (`.superpowers/minimax/codigos-servidor/`), su `verificacion.txt` o su espejo.
- Escribir `base.txt` (lo pone el arquitecto) y sellar o revisar (lo hace el arquitecto).
- RIESGO RESIDUAL heredado de la r1, no se aborda aquí: un código emitido justo antes de revocar la sesión del autorizador
  se puede consumir hasta `VIGENCIA_MS` (75 s), porque el `allow update` de `codigos_autorizacion` no mira
  `sesion_valida_desde` del autorizador.

## Crítica del plan
- `rojo-en-padre.sh` instala el `trap` de limpieza SOLO después de un `git worktree add` exitoso: si otra sesión crea
  `vp-codigos-r2-rojo` entre la comprobación de existencia y el `add`, el `add` falla y el script sale 1 sin borrar nada.
  Medido con una copia del script sin la comprobación previa y un directorio ajeno con un archivo centinela: `add` falló
  («ya existe»), salida 1, el centinela quedó intacto. Con un commit inexistente: salida 1, sin worktree residual.
- El rojo de las Tareas 2 y 3 se reproduce en un worktree temporal con los `node_modules` del principal enlazados: Vite
  puede escribir su caché en `app/node_modules/.vite` del principal (ignorado; no ensucia `git status`, medido). Si dos
  sesiones corren `rojo-en-padre.sh` a la vez chocan en la ruta fija `vp-codigos-r2-rojo`: el script lo detecta y sale ≠ 0
  sin borrar nada ajeno (va a `bloqueo.md`).
- `git worktree add/remove` escribe en `.git/worktrees` del repositorio común (compartido con otras sesiones), no en el
  árbol de trabajo; el `trap` hace `prune`. Es el único efecto fuera de `.superpowers`, y es transitorio.
- La suite de `app` (jsdom) puede dar rojos ajenos por carga del equipo (r1: `accionVentaAutorizada`, `inscritosPaginacion`):
  para eso está el REINTENTO ÚNICO, sin tocar tests.
- Sin libfaketime local, las reglas y `test:funciones` corren con el reloj real; la guardia de hora (franja 02:20–04:02 UTC)
  se repite justo antes de cada comando que depende del reloj (Tarea 4 paso 3, final 1b y final 3).
- Cinco puertos fijos que `puertosLibres.mjs` no mueve: hub 4400, logging 4500, websocket de Firestore 9150, eventarc 9299 y
  tasks 9499 (medido con `ss -ltnp` durante `test:funciones`). Otra sesión con un emulador abierto los ocupa; la guardia de
  puertos espera hasta 30 min y si no, `bloqueo.md`. Queda una carrera corta entre la guardia y el arranque del emulador: si
  otra sesión toma un puerto en ese hueco, el comando sale ≠ 0 y va a `bloqueo.md` (no es un defecto de la rama).

PLAN_LISTO
