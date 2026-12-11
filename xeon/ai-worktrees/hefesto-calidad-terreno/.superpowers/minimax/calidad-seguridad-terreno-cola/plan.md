# calidad-seguridad-terreno-cola: la cola offline del cascarón terreno deja la clave común y usa una clave por dispositivo

**Lugar de trabajo (1-dic, al levantarse la pausa):** worktree propio `~/ai-worktrees/hefesto-calidad-terreno`, rama `feature/calidad-terreno-cola-20261201`, ramificada desde `feature/calidad-barrido-20261201` @ 4ae6c3ef. Se integra después en la rama del barrido. MariaDB propia del carril: la que indica `_base/env-tests.sh`. Donde este plan diga `hefesto-calidad-barrido` o `feature/calidad-barrido-20261201` como lugar de trabajo, vale este worktree.


Anexo de `calidad-seguridad`, sellado aparte. Mismo worktree `~/ai-worktrees/hefesto-calidad-barrido`, misma rama
`feature/calidad-barrido-20261201`. Se construye en paralelo a los demás anexos (B1 quedó cancelado: lo lleva dev-a3).

Origen: hallazgo de dev-f7 (vía dev-8a), 1-dic. La clave de cifrado de la cola offline es la MISMA para todos y viaja en
el HTML.

## Decisión de diseño (arquitecto) y su porqué

El encargo admite dos vías:
- (a) clave derivada en el servidor (HKDF del secreto de la app más el id de usuario o dispositivo), entregada por un
  endpoint autenticado con `no-store` y throttle;
- (b) clave no extraíble de WebCrypto generada en el dispositivo.

**Este anexo implementa (b). La vía (a) queda como fase 2 para que la decida César.** El motivo está verificado en el
código y en la auditoría de `auditor-seguridad`:
- `terreno` requiere `aegis-control-plane`, que requiere `completo`. El proyecto generado **sí** tiene backend Laravel y
  usuarios.
- Lo que falta es una **ruta autenticada hacia fuera de la VPN**. El backend escucha en `127.0.0.1` y en Tailscale
  (`archivos/docker-compose.tunnel.yml:10-13`). El túnel de Cloudflare es para el builder. La PWA vive en otro origen
  (Cloudflare Pages, `archivos/.github/workflows/terreno-cloudflare-pages.yml`).
- Entregar una clave por usuario a un trabajador de terreno exige decidir cómo se autentica la PWA desde Internet:
  exposición del backend, CORS entre orígenes, sesión o token del trabajador, inscripción y revocación de dispositivos.
  Son decisiones de producto y de exposición, no un arreglo de calidad.

Lo que (b) cierra ya:
- ninguna clave en el HTML, en el bundle ni en el repositorio;
- cada dispositivo tiene la suya: dos usuarios en dos equipos no comparten clave;
- el JavaScript de la página, incluido un XSS, no puede **exportarla** (`extractable: false`), así que no se puede
  sacar la clave y descifrar en otro lado;
- `olvidarDispositivo()` borra la clave y la cola. Es el gancho para cerrar sesión o revocar.

Lo que (b) **no** cubre, y el README lo dice tal cual:
- **una copia del perfil del navegador en disco**: Chromium serializa el `CryptoKey` con sus bytes en el mismo
  IndexedDB que la cola, así que quien copie el perfil se lleva clave y cifrado juntos. `extractable:false` es una
  garantía de la API de JavaScript, no del disco;
- un XSS o el dispositivo desbloqueado con el navegador abierto, que pueden **usar** la clave sin exportarla;
- un dispositivo compartido entre usuarios: la clave no está atada a la persona;
- la revocación remota de un dispositivo que no vuelve a conectarse.

Eso exige la fase 2 y, para el disco, cifrado del dispositivo gestionado por la organización (MDM).

**Colas v1 ya cifradas con la clave común.** La clave común se da por **comprometida**: esos registros equivalen a
texto plano.
- **No** se descifran con el código nuevo. Descifrar una última vez y volver a cifrar obligaría a que la clave común
  siguiera llegando al navegador en la versión nueva, y esa clave es justamente la filtración.
- La pantalla avisa cuántos quedan y permite descartarlos ya.
- **Se purgan solos** a los `PLAZO_HEREDADOS_DIAS = 30` días de su `createdAt`, con aviso. Conservar sin plazo datos
  personales con protección nula choca con la minimización de la Ley 21.719.
- El README indica **vaciar la cola (sincronizar) con la versión anterior antes de actualizar**. El preset no trae
  sincronización: cada proyecto que la escribió conoce su cola.

## Reglas para el constructor (obligatorias)

- **Prohibido** usar `docker` o inspeccionar contenedores o procesos ajenos (`docker inspect`, `/proc/<pid>/environ`,
  `ps e`). **Prohibido** leer el entorno o las credenciales de otros procesos o contenedores. La base de pruebas la
  levanta el arquitecto; el constructor solo hace `source` de `env-tests.sh`.
- **Prohibido** editar `verificacion.txt` a mano. Solo escribe ahí `verificar.sh`.
- El motor de pruebas queda fijo, el que dice el plan: Pest con `php artisan test`, Playwright con `a11y-base.sh` y
  `node --test` donde corresponda. No se cambia ni se agrega otro.
- **Prohibido** exportar, modificar o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` o cualquier `CARGA_MAX*`, y
  editar `~/bin/carga-segura` o `~/.config/carga-segura.max`. La revisión busca `CARGA_MAX` en `verificacion.txt` y, si
  aparece, rechaza.
- Todo lo pesado (suites, PHPStan, `npm install`) va por `~/bin/carga-segura <nombre> -- <comando>`.
- Para Pest: `source .superpowers/minimax/_base/env-tests.sh` antes. No crear ni leer `.env`.
- Tests de aceptación en `.superpowers/minimax/calidad-seguridad-terreno-cola/aceptacion/`, copiados **literales**:
  - `crypto.test.mjs` va a `presets/terreno/archivos/frontend-terreno/src/lib/crypto.test.mjs`;
  - `ColaDeTerrenoSinClaveComunTest.php` va a `tests/Generador/ColaDeTerrenoSinClaveComunTest.php`.
  Si uno no se puede cumplir, se escribe `bloqueo.md` con la salida exacta, sin editar el test.
- Node: `~/.nvm/versions/node/v22.23.4/bin/node` (Node 22, el mismo del workflow del preset). Verificar con
  `node --version`.
- **No** instalar dependencias nuevas en el preset (`package.json` solo cambia en `scripts`). No crear
  `package-lock.json` en el preset ni commitear `node_modules`.
- Commits en español, sin `Co-Authored-By` ni atribución a IA, con `git -c core.fsmonitor=false commit --only -- <rutas>`.
  Nunca `git stash`, nunca `git add -A`, nunca push.
- No tocar `.githooks`, `.github/` (el de la raíz), `composer.*`, `phpstan.neon` ni `phpunit.xml`.
- Cada verificación se registra con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-seguridad-terreno-cola <N|final> [--rojo] '<comando>'`.

## Diagnóstico

Todas las rutas son relativas a `presets/terreno/archivos/frontend-terreno/`.
- `src/main.ts:11-12`: `const rawKey = (window as …).TERRENO_QUEUE_KEY;`, que se importa con `importQueueKey(rawKey)`.
- `src/lib/crypto.ts:16-20`: `importQueueKey()` hace `importKey("raw", …)` de una clave Base64 común.
- `README.md`: «Define `TERRENO_QUEUE_KEY` como una clave AES-256 en Base64». Es decir, en la página que se sirve a
  todos.
- `src/lib/queue.ts`: IndexedDB `aegis-terreno` v1, store `outbox`. `enqueue(payload, key)`, `pending()` y `remove()`.
- `src/lib/crypto.ts`: `EncryptedPayload = { version: 1; … }`.
- `package.json`: scripts `check` (tsc) y `build`. Sin runner de tests y sin `@types/node`, así que el test va en `.mjs`,
  fuera de `tsc`.
- `tests/Generador/CascaronesDETest.php:22-36` exige que `crypto.ts` contenga `AES-GCM` y `getRandomValues`, que
  `queue.ts` contenga `indexedDB` y `crypto.randomUUID`, y lo del Service Worker. Se mantiene.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **No**. Es una función que crea la clave y un almacén «obtener o crear» en IndexedDB.

## Tarea 1: clave por dispositivo, no extraíble, y nada de clave en la página

Archivos (rutas relativas a `presets/terreno/archivos/frontend-terreno/`):

1. **`src/lib/crypto.ts`**
   - Quitar `importQueueKey`.
   - Agregar `export async function crearClaveDelDispositivo(): Promise<CryptoKey>`, que devuelve
     `crypto.subtle.generateKey({ name: "AES-GCM", length: 256 }, false, ["encrypt", "decrypt"])`, con un comentario
     del porqué. La forma literal `generateKey({ … AES-GCM … }, false,` la exige el candado PHP.
   - `EncryptedPayload` pasa a `{ version: 2; iv: string; ciphertext: string }`. Agregar
     `export type LegacyPayload = { version: 1; iv: string; ciphertext: string }` y
     `export function esHeredado(p: { version: number }): boolean` (`p.version === 1`).
   - `encryptPayload` emite `version: 2`. Conserva `getRandomValues` para el IV de 12 bytes.
   - `decryptPayload(payload: { version: number; iv: string; ciphertext: string }, key)`: si `payload.version !== 2`,
     lanza `new Error("Registro de la versión 1 (clave común): no se descifra; ver README.")` o uno equivalente que
     contenga «versión 1». Si no, descifra como hoy.
2. **`src/lib/heredados.ts`** (nuevo, **sin imports**, para que Node lo cargue solo):
   - `export const PLAZO_HEREDADOS_DIAS = 30;`
   - `export function heredadosVencidos<T extends { createdAt: string; encrypted: { version: number } }>(entradas: T[], ahora: Date = new Date()): T[]`
     devuelve las de `version === 1` cuyo `createdAt` tenga más de `PLAZO_HEREDADOS_DIAS` días respecto de `ahora`.
     Nunca devuelve una de la versión 2.
   - Docblock: la clave común se da por comprometida y la purga responde a la Ley 21.719 (minimización).
3. **`src/lib/queue.ts`**
   - La base `aegis-terreno` pasa a la versión **2**. En `onupgradeneeded` se crea `outbox` solo si no existe y se agrega
     el store `claves`. No se borra `outbox`: conserva los registros v1.
   - Se manejan `request.onblocked` (rechaza con un error claro: «Cierre las otras pestañas de la aplicación») y
     `db.onversionchange = () => db.close()`.
   - `export async function obtenerClaveDelDispositivo(): Promise<CryptoKey>`:
     - lee la clave `cola` del store `claves`;
     - si no existe, la crea con `crearClaveDelDispositivo()` y la guarda con **`add()`**, no con `put()`;
     - si `add()` falla con `ConstraintError` (otra pestaña la creó primero), **vuelve a leer** y usa la guardada. Así
       dos pestañas nunca terminan con claves distintas, que dejarían registros irrecuperables;
     - el `CryptoKey` se guarda tal cual (clon estructurado; sigue sin poder exportarse).
   - `export async function purgarHeredadosVencidos(): Promise<number>` borra lo que devuelve `heredadosVencidos()` y
     devuelve cuántos.
   - `export async function olvidarDispositivo(): Promise<void>` vacía `claves` y `outbox` en una transacción. Docblock:
     se llama al cerrar sesión o revocar el dispositivo; lo pendiente sin sincronizar se pierde, así que quien la llame
     tiene que avisarlo.
   - `export async function heredados(): Promise<number>` cuenta las entradas de `outbox` con `esHeredado(e.encrypted)`.
   - `export async function descartarHeredados(): Promise<number>` borra solo esas entradas y devuelve cuántas.
   - `QueueEntry.encrypted` pasa a `EncryptedPayload | LegacyPayload`.
   - `enqueue`, `pending` y `remove` conservan su firma.
4. **`src/main.ts`**
   - Sin ninguna clave leída de fuera. Al enviar, `enqueue(…, await obtenerClaveDelDispositivo())`.
   - Al cargar:
     - `void navigator.storage?.persist?.()`: pide almacenamiento persistente, porque Safari borra IndexedDB tras 7
       días sin uso si la PWA no está instalada, y con él la clave y la cola;
     - después `purgarHeredadosVencidos()`; si purgó N > 0, `#estado` lo dice («Se descartaron N registros de la
       versión anterior por antigüedad.»);
     - si quedan `heredados() > 0`, `#estado` dice: «Hay N registros guardados con la versión anterior. Sincronícelos
       con la versión anterior o descártelos; se descartan solos a los 30 días.».
   - Junto a ese aviso, un botón «Descartar registros anteriores» que llama a `descartarHeredados()` tras `confirm()`.
     El botón está en `index.html` con el atributo `hidden` y solo se muestra si hay heredados. Es un `<button>` nativo,
     con texto visible y accesible por teclado.
   - Los mensajes de error no cambian de tono.
5. **`index.html`**: solo agrega ese botón (`<button type="button" id="descartar-heredados" hidden>…</button>`). Nada de
   claves ni scripts en línea.
6. **`package.json`**: `"scripts"` suma `"test": "node --experimental-strip-types --test src/lib/*.test.mjs"`. Las
   dependencias no cambian.
7. **`tsconfig.json`**: hoy incluye solo `src/**/*.ts`, así que no se toca.
8. **`README.md`**: se reescriben la sección «Ejecutar» y el párrafo de la cola, y se quita toda mención al nombre viejo
   de la variable. Contenido:
   - clave por dispositivo **no extraíble**, generada con WebCrypto y guardada en IndexedDB;
   - qué cubre y qué **no** cubre, como en «Decisión de diseño». Literal: «no protege una **copia del perfil** del
     navegador en disco»; tampoco XSS, el dispositivo desbloqueado, el dispositivo compartido ni la revocación remota
     sin conexión;
   - `navigator.storage.persist` y el borrado de Safari a los 7 días;
   - `olvidarDispositivo()`: llamarla al cerrar sesión o revocar, y avisar antes de que se pierde lo no sincronizado;
   - registros de la **versión 1**: la clave común se da por comprometida; vaciar la cola con la versión anterior antes
     de actualizar; si no, la pantalla avisa, permite descartarlos y los purga a los 30 días;
   - fase 2 pendiente: clave derivada en el servidor (HKDF) con endpoint autenticado y revocación, cuando el proyecto
     tenga una ruta autenticada fuera de la VPN;
   - `npm test` corre el cifrado y la purga con Node 22.

**Candado de texto** (`ColaDeTerrenoSinClaveComunTest`): recorre todo `presets/terreno/archivos`, README incluido.
Ninguna línea puede tener `window`, `globalThis` o `self` y, en la misma línea, un acceso `.xxxKEY`, `.xxxSECRET` o
`.xxxClave` (sin distinguir mayúsculas). Por ejemplo, no escribir `window.confirm(…); x.obtenerClave…` en una sola línea.
Tampoco pueden aparecer `importKey(` ni `import.meta.env.*KEY`.

**Alcance de los tests**: `crypto.test.mjs` prueba el cifrado y la regla de purga (funciones puras). El pegamento con
IndexedDB (`obtenerClaveDelDispositivo`, `olvidarDispositivo`, `descartarHeredados` y `purgarHeredadosVencidos`) no
tiene test automático: Node no trae IndexedDB y el preset no admite dependencias nuevas. Lo revisa el revisor leyendo
el código (que `add()` maneje `ConstraintError`, que `olvidarDispositivo` vacíe los dos stores en una transacción, que
el descarte y la purga solo toquen la versión 1). Queda anotado como deuda.

Verificación, primero en rojo (con los dos tests copiados y antes del cambio) y después en verde:
- `bash -c 'cd presets/terreno/archivos/frontend-terreno && ~/.nvm/versions/node/v22.23.4/bin/node --experimental-strip-types --test src/lib/*.test.mjs'`
- `bash -c 'source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cst-t1 -- php artisan test --compact tests/Generador/ColaDeTerrenoSinClaveComunTest.php tests/Generador/CascaronesDETest.php'`

Y en verde, el `tsc` del preset en un directorio temporal, sin dejar `node_modules` en el repo:
- `bash -c 'T=$(mktemp -d ~/ai-worktrees/.tsc-terreno-XXXX) && cp -a presets/terreno/archivos/frontend-terreno/. "$T"/ && cd "$T" && PATH=~/.nvm/versions/node/v22.23.4/bin:$PATH ~/bin/carga-segura cst-tsc -- npm install --no-audit --no-fund && PATH=~/.nvm/versions/node/v22.23.4/bin:$PATH npm run check; r=$?; rm -rf "$T"; exit $r'`

## Tarea final: verificación completa

Registrar con `verificar.sh calidad-seguridad-terreno-cola final`:
1. `bash -c 'diff -q .superpowers/minimax/calidad-seguridad-terreno-cola/aceptacion/crypto.test.mjs presets/terreno/archivos/frontend-terreno/src/lib/crypto.test.mjs && diff -q .superpowers/minimax/calidad-seguridad-terreno-cola/aceptacion/ColaDeTerrenoSinClaveComunTest.php tests/Generador/ColaDeTerrenoSinClaveComunTest.php'` (exit 0).
2. El comando `node --test` de la Tarea 1 (exit 0).
3. El comando `tsc` de la Tarea 1 (exit 0).
4. `~/bin/carga-segura cst-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (exit 0).
5. `bash -c 'source .superpowers/minimax/_base/env-tests.sh && ~/bin/carga-segura cst-suite -- php artisan test --compact'` (exit 0).
6. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (exit 0).
7. `bash -c 'test -z "$(git -c core.fsmonitor=false status --porcelain -- presets tests)"'` (exit 0).

## Fuera de alcance

- **Fase 2 (decisión de César)**:
  - identidad de los usuarios del frontend terreno;
  - endpoint autenticado que entregue una clave derivada con HKDF del secreto de la app más el id de usuario o
    dispositivo, con `no-store` y throttle;
  - registro y revocación de dispositivos, con tests de 401/403, de claves distintas por usuario y de revocación.
  Sin backend ni identidad en el preset, esos tests no tienen contra qué correr.
- La sincronización de la cola (el preset no la trae).
- Push y PR.

PLAN_LISTO
