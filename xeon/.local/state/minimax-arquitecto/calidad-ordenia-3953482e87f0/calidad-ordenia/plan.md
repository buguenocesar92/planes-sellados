# Plan `calidad-ordenia` — ORD-01, ORD-02, ORD-05 y textos de marca

Zona sensible (autenticación y límites de tasa): criticado antes de sellar por un subagente Opus de solo lectura
(1-dic), 6 objeciones incorporadas (orden IP/checkLogin, condición literal del freno, KraftDo en classify.ts, Esc
durante el guardado, fallar cerrado con el mapa lleno en login, rojo ya registrado). Sellado con ARQ_CRITICA_PLAN=0
porque la crítica de la skill es solo DeepSeek, sin saldo.
Segunda crítica: Copilot (orden de César); incorporados guard 401, prerrequisito de proxy, 'skip' en vez de 'reject'
(evita denegación global de login), imports del modal y punto de partida; descartados los de adjuntos.

Línea canónica confirmada por el coordinador (1-dic): `origin/main` (de ella desciende `origin/coolify`, lo que se
despliega). `origin/endurecimiento-seguridad` nunca se integró: de ella solo se toma la idea del limitador, reescrita
aquí con cubos separados para IP y correo.

Repo `ordenia` (GitHub `buguenocesar92/ordenia-docker-coolify-supabase`), worktree
`/home/cesar/ai-worktrees/calidad-ordenia`, rama `feature/claude-calidad-mundial` desde `origin/main` `8dd1810`.
Origen: `/home/cesar/Dev/reports/personal/auditoria-hefesto-ordenia-20261201.md`. Criterio de modales:
`/home/cesar/Dev/reports/personal/hefesto-laravel-ui-planes-borrador/diagnostico-modales-y-contraste.md` (§4 y «Qué
queda del lado de cada consumidor»): `<dialog>` nativo con `showModal()`. ORD-04 (contraste y foco) sale de este plan:
va en un plan aparte, porque la paleta completa cambia a la línea visual de Hefesto.


## Reglas de aislamiento (obligatorias, 1-dic-2026)

- Prohibido usar `docker`, `podman` o `docker compose` y prohibido inspeccionar contenedores, procesos o servicios
  ajenos (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`, etc.). Si este plan lo
  necesitara, NO se busca un atajo: se escribe `bloqueo.md` con el motivo y se detiene la tarea.
- Prohibido leer el entorno, los archivos de entorno, las llaves o las credenciales de otros repos, servicios o
  usuarios. Ningún valor de secreto se copia a archivos, logs ni mensajes.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`.
- El motor de pruebas es el que fija este plan (los comandos literales de cada tarea); no se cambia ni se agrega otro.
  Si un comando del plan no puede correr, `bloqueo.md` con la salida literal.

## Diagnóstico

Versiones reales (`package.json:21-38`): next 16.4.3, react/react-dom 19.2.6, `@supabase/ssr` ^0.8.0,
`@supabase/supabase-js` ^2.57.4, drizzle-orm 0.45.2, typescript 5.9.3, tailwind 4.2.1; Node local v22.23.4
(`engines` ≥22.13). Scripts: `npm run check` = `tsc --noEmit`, `npm test` = `node --test tests/*.test.mjs`,
`npm run build` = `next build`. No hay ESLint, Playwright, axe ni jsdom. El worktree **no tiene `node_modules`**.

Tests existentes: solo `tests/app.test.mjs:2-11` (levanta `.next/standalone/server.js`: exige un build previo) y
`tests/whatsapp.test.mjs:2-12` (gateway). Ninguno cubre login, límites, contraste ni modales. Patrón que este plan
sigue: `node:test` + `node:assert/strict` en `.mjs`. Node 22.23 importa `.ts` sin compilar (quita los tipos) **solo si
el módulo no tiene imports relativos sin extensión**; por eso la lógica nueva vive en módulos `lib/*.ts` sin imports
y los tests la importan como `../lib/x.ts`. Lo que depende de Next (rutas, server actions, TSX) se comprueba sobre el
código fuente, porque ejecutarlo exige build, sesión de Supabase y navegador.

**ORD-01 (vigente en `origin/main`).** Ninguna ruta limita el uso:
- `app/api/classify/route.ts:2` → `app/organizer.ts:12` (llamada a `N8N_CLASSIFY_URL`, hasta 20 s y un LLM por POST).
- `app/api/vault/route.ts:2` (cada POST lanza un alta en el bridge de Bitwarden, 15 s).
- `app/api/connections/route.ts:4` (cada POST genera código y escribe).
- `app/api/entries/route.ts:9` (30 filas por POST, sin tope).
- `proxy.ts:4-7` solo valida `Origin`; `proxy.ts:12` no incluye ningún freno. `app/login/actions.ts:5` registra sin freno.

**ORD-02 (vigente).** `app/login/actions.ts:4-8`: `signInWithPassword`, `signUp` y `resetPasswordForEmail` se llaman
desde el contenedor `web` con `lib/supabase/server.ts:5`. GoTrue ve siempre la IP del contenedor, así que su límite
por IP es un cubo único compartido por todos. La app no tiene freno propio ni lee la IP del cliente en ningún sitio.

**ORD-05 (vigente).** Tres diálogos hechos a mano con `<div className="overlay"><section role="dialog" aria-modal>`:
- `app/dashboard.tsx:31` «Démosle su lugar» (`review-title`) y «Reclasificar» (`move-title`): sin `Escape`, sin
  mover el foco al abrir, sin trampa, sin devolver el foco.
- `app/secure-capture.tsx:3`: tiene `Escape` en `window`, pero ni trampa ni foco inicial ni devolución.
El fondo no queda inerte: con Tab se recorre la página tapada.

**Trabajo ajeno relacionado (no se toca; decide César cómo converger).** `origin/endurecimiento-seguridad` (`16e4492`)
y el checkout principal `plan/ordenia-w4-2026-10-20` **no comparten ancestro con `origin/main`** (`git merge-base`
vacío). Esa línea ya trae `lib/rate-limit.ts` + `lib/limits.ts` (commit `4c393f8`: límite en `/api/classify` por
usuario, `/api/ingest` por IP y login por IP y correo) y documentación de variables (`2066530`). No resuelve
`/api/vault`, `/api/connections` ni `/api/entries`; su login usa un solo cubo para IP y correo, con lo que una sola
IP le bloquea el correo a la víctima; no toca `globals.css`, ni los modales (`git diff --stat origin/main
origin/endurecimiento-seguridad -- app/globals.css app/dashboard.tsx app/secure-capture.tsx` sale vacío). Los 12
archivos modificados y 16 sin seguimiento del checkout principal tampoco tocan contraste, modales ni límites (son
RLS, respaldo, CI, salud y logs). Para que una futura unión de las dos líneas no choque, este plan **reutiliza los
mismos nombres de archivo, funciones y variables** (`createLimiter`, `readLimitEnv`, `tooManyRequests`, `clientIp`,
`RATE_LIMIT_<NOMBRE>_MAX`/`_WINDOW_SECONDS`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa puntuales (un limitador de ventana fija, una función que lee la IP y un envoltorio de `<dialog>`), sin 3 casos de variación ni acoplamiento probado que justifiquen Strategy, Decorator o Facade.

## Tarea 1: ORD-01 — límite de uso por usuario en los POST que consumen IA o escriben

**Reglas para el constructor (valen para todas las tareas).** Prohibido definir, exportar o pasar cualquier variable
`CARGA_MAX*` (ni `CARGA_MAX_TRABAJOS` ni `CARGA_MAX_HOLGADO`). Todo lo pesado (`npm ci`, `npm run check`,
`npm run build`, `npm test`) se corre con `~/bin/carga-segura <nombre> -- <comando>`, un trabajo a la vez. Los tests
de aceptación de este plan son livianos (sin dependencias) y se corren directo con `node --test`. No tocar `.env*`,
no instalar paquetes, no abrir navegadores. Commit local por tarea con `git commit --only -- <rutas>`, mensaje en
español, sin atribución a IA.

**Archivos.** Crear `lib/rate-limit.ts`, `lib/limits.ts`, `tests/limite-uso.test.mjs`. Modificar
`app/api/classify/route.ts`, `app/api/vault/route.ts`, `app/api/connections/route.ts`, `app/api/entries/route.ts`
(solo su `POST`) y `README.md` (tabla de variables).

**Contrato.** `lib/rate-limit.ts` **sin ningún `import`**:

```ts
export type LimitConfig={max:number;windowMs:number};
export function createLimiter(o:{max:number;windowMs:number;now?:()=>number;maxKeys?:number}):{check(key:string):{ok:boolean;retryAfter:number};size():number};
export type Limiter=ReturnType<typeof createLimiter>;
export function readLimitEnv(env:Record<string,string|undefined>,prefix:string,defMax:number,defWindowSeconds:number):LimitConfig;
export function tooManyRequests(retryAfter:number):Response; // 429, cabecera Retry-After, cuerpo {error:string}
```

- Ventana fija en memoria por proceso. `check` cuenta la petición y devuelve `ok:false` desde la `max+1`;
  `retryAfter` = segundos que faltan (mínimo 1). `maxKeys` por omisión 10000: al llenarse se purgan las vencidas y,
  si aún no cabe, se descarta la más antigua (el mapa nunca supera `maxKeys`). Este es el comportamiento por omisión
  (`onFull:'evict'`) y el único que usan los cuatro limitadores de esta tarea; la Tarea 2 agrega `onFull:'skip'`
  para el login sin cambiar este por omisión.
- `readLimitEnv` lee `<prefix>_MAX` y `<prefix>_WINDOW_SECONDS`; ausente, no numérico, ≤0 o infinito → valor por omisión.

`lib/limits.ts` (fragmento exacto; el test lo comprueba literal):

```ts
import {createLimiter,readLimitEnv} from './rate-limit';
const g=globalThis as unknown as {__ordeniaLimiters?:Record<string,ReturnType<typeof createLimiter>>};
function limiter(name:string,defMax:number,defWindow:number){
 g.__ordeniaLimiters??={};
 return g.__ordeniaLimiters[name]??=createLimiter(readLimitEnv(process.env,'RATE_LIMIT_'+name.toUpperCase(),defMax,defWindow));
}
export const classifyLimiter=()=>limiter('classify',20,60);
export const vaultLimiter=()=>limiter('vault',10,60);
export const connectionsLimiter=()=>limiter('connections',10,600);
export const entriesLimiter=()=>limiter('entries',30,60);
```

En cada `POST`, inmediatamente después del guard de sesión, que hoy es literalmente igual en las cuatro rutas
(`app/api/classify/route.ts:2`, `app/api/vault/route.ts:2`, `app/api/connections/route.ts:4`,
`app/api/entries/route.ts:9`): `if(!u)return Response.json({error:'Inicia sesión'},{status:401});` (ese guard **no se
toca**; el test lo exige literal y antes del limitador, para que nadie sin sesión llegue al limitador ni gaste un
cubo), y **antes** de `req.json()` (en `vault`, el limitador puede ir antes o después del `503` de Bitwarden no
configurado, pero siempre entre el guard 401 y `req.json()`):

```ts
const rl=classifyLimiter().check(u.userId);if(!rl.ok)return tooManyRequests(rl.retryAfter);
```

(con `vaultLimiter`, `connectionsLimiter`, `entriesLimiter` en su ruta). Una sola llamada a `.check(` por `POST`.

**Seguridad.** La clave del limitador es `u.userId`, que sale de `client.auth.getUser()` en el servidor
(`app/auth.ts:3`, valida el JWT contra Supabase): nunca un campo del cuerpo, una cabecera ni una cookie que el
cliente pueda elegir. El límite va antes de leer el cuerpo, así que tampoco hay forma de influir en la clave ni de
gastar memoria con JSON grandes una vez superado. Límite honesto: es memoria de un proceso; con varias réplicas el
tope efectivo se multiplica y un reinicio lo borra. Hoy `docker-compose.yml:9-16` despliega una sola réplica `web`.

**Test de aceptación (escribirlo primero, tal cual, en `tests/limite-uso.test.mjs`).**

```js
import {test} from 'node:test';import assert from 'node:assert/strict';import {readFileSync} from 'node:fs';
import {createLimiter,tooManyRequests,readLimitEnv} from '../lib/rate-limit.ts';
// ORD-01. Sin red ni servicios: el limitador es puro y el cableado de las rutas se comprueba sobre el código fuente.
const leer=p=>readFileSync(new URL('../'+p,import.meta.url),'utf8');

test('ORD-01: 40 peticiones seguidas del mismo usuario → las 20 últimas se rechazan; otro usuario no se ve afectado',()=>{
 const l=createLimiter(readLimitEnv({},'RATE_LIMIT_CLASSIFY',20,60));
 const r=Array.from({length:40},()=>l.check('usuario-a'));
 assert.equal(r.filter(x=>x.ok).length,20);assert.equal(r.slice(20).every(x=>!x.ok&&x.retryAfter>=1),true);
 assert.equal(l.check('usuario-b').ok,true);
});
test('ORD-01: la ventana se reinicia al vencer y retryAfter cuenta los segundos que faltan',()=>{
 let t=1000;const l=createLimiter({max:2,windowMs:10000,now:()=>t});
 assert.equal(l.check('a').ok,true);assert.equal(l.check('a').ok,true);
 assert.deepEqual(l.check('a'),{ok:false,retryAfter:10});
 t+=4000;assert.equal(l.check('a').retryAfter,6);
 t+=6000;assert.deepEqual(l.check('a'),{ok:true,retryAfter:0});
});
test('ORD-01: el mapa de claves no crece sin tope (un atacante no agota la memoria creando claves)',()=>{
 let t=0;const l=createLimiter({max:1,windowMs:1000,now:()=>t,maxKeys:50});
 for(let i=0;i<500;i++)l.check('k'+i);assert.ok(l.size()<=50);
 t=5000;for(let i=0;i<40;i++)l.check('n'+i);assert.ok(l.size()<=50);
});
test('ORD-01: tooManyRequests responde 429 con Retry-After y un error legible',async()=>{
 const r=tooManyRequests(7);assert.equal(r.status,429);assert.equal(r.headers.get('retry-after'),'7');
 assert.equal(typeof (await r.json()).error,'string');
});
test('ORD-01: readLimitEnv usa el valor por omisión ante valores ausentes o inválidos',()=>{
 assert.deepEqual(readLimitEnv({},'X',5,60),{max:5,windowMs:60000});
 assert.deepEqual(readLimitEnv({X_MAX:'9',X_WINDOW_SECONDS:'30'},'X',5,60),{max:9,windowMs:30000});
 assert.deepEqual(readLimitEnv({X_MAX:'abc',X_WINDOW_SECONDS:'-1'},'X',5,60),{max:5,windowMs:60000});
 assert.deepEqual(readLimitEnv({X_MAX:'0',X_WINDOW_SECONDS:'Infinity'},'X',5,60),{max:5,windowMs:60000});
});
const RUTAS={classify:'classifyLimiter',vault:'vaultLimiter',connections:'connectionsLimiter',entries:'entriesLimiter'};
for(const [ruta,limitador] of Object.entries(RUTAS))test(`ORD-01: POST /api/${ruta} limita por el usuario de la sesión antes de leer el cuerpo`,()=>{
 const src=leer(`app/api/${ruta}/route.ts`);const ini=src.indexOf('export async function POST');assert.ok(ini>=0);
 const fin=src.indexOf('export async function',ini+10);const post=src.slice(ini,fin<0?undefined:fin);
 const GUARD="if(!u)return Response.json({error:'Inicia sesión'},{status:401});";
 const sesion=post.indexOf('getUser()'),guard=post.indexOf(GUARD),limite=post.indexOf(limitador+'().check(u.userId)'),cuerpo=post.indexOf('req.json()');
 assert.ok(sesion>=0&&cuerpo>=0,'la ruta debe seguir autenticando y leyendo JSON');
 assert.ok(guard>sesion,'el guard literal de 401 sigue justo después de getUser()');
 assert.ok(limite>guard,'el límite va después del guard 401: sin sesión no se llega al limitador; su clave es u.userId (la decide el servidor)');
 assert.ok(limite<cuerpo,'el límite va antes de leer el cuerpo: ningún dato del cliente puede elegir la clave');
 assert.match(post.slice(limite,cuerpo),/if\(!rl\.ok\)return tooManyRequests\(rl\.retryAfter\)/,'al superar el límite se corta la petición con tooManyRequests');
 assert.equal((post.match(/\.check\(/g)||[]).length,1,'una sola comprobación de límite por petición');
});
test('ORD-01: lib/limits.ts declara los limitadores con sus variables y valores por omisión',()=>{
 const src=leer('lib/limits.ts');
 for(const [nombre,max,ventana] of [['classify',20,60],['vault',10,60],['connections',10,600],['entries',30,60]])
  assert.match(src,new RegExp(`${nombre}Limiter=\\(\\)=>limiter\\('${nombre}',${max},${ventana}\\)`));
 assert.match(src,/globalThis/,'una sola instancia por proceso aunque Next empaquete las rutas por separado');
});
```

**Verificación.**
- Rojo (antes de implementar): `node --test tests/limite-uso.test.mjs` → sale ≠0 con
  `ERR_MODULE_NOT_FOUND … lib/rate-limit.ts`. **Ya consta en `verificacion.txt`**: no se vuelve a registrar.
- **Punto de partida (1-dic).** El constructor dejó la Tarea 1 a medias: `lib/rate-limit.ts` y
  `tests/limite-uso.test.mjs` existen sin seguimiento. Lo primero es revisarlos contra este plan: el test de
  aceptación de arriba **manda sobre lo que haya en disco** (si difiere en una sola línea, se reemplaza por el del
  plan), y `lib/rate-limit.ts` se reescribe en lo que no cuadre con el contrato. Regla: **se conserva lo que cumpla
  el plan y se reemplaza lo que no; ante cualquier diferencia, el bloque del plan manda** (contrato, fragmentos
  literales y tests). Nada de lo que haya en disco justifica cambiar un test o un contrato del plan. Luego se pasa al
  verde.
- Verde: `node --test tests/limite-uso.test.mjs` → `# tests 10`, `# pass 10`, `# fail 0`, salida 0.

**Criterios de aceptación.**
1. Los cuatro `POST` responden 429 con `Retry-After` al superar su tope y no ejecutan nada más (ni n8n, ni bridge, ni base).
2. La clave es siempre `u.userId`; el límite va después del guard literal de 401 (intacto) y precede a `req.json()`.
3. `GET`, `PATCH` y `DELETE` no cambian. `/api/ingest` y `/api/health` no se tocan.
4. `README.md` lista `RATE_LIMIT_{CLASSIFY,VAULT,CONNECTIONS,ENTRIES}_MAX` y `_WINDOW_SECONDS` con sus valores por
   omisión (20/60, 10/60, 10/600, 30/60) y la advertencia de «memoria por proceso, una réplica».
5. `lib/rate-limit.ts` no tiene imports.

## Tarea 2: ORD-02 — freno propio de login, registro y recuperación por IP real y por correo

Valen las reglas de la Tarea 1 (prohibido `CARGA_MAX*`; lo pesado con `~/bin/carga-segura`).

**Archivos.** Modificar `lib/rate-limit.ts` (agregar funciones, sin imports), `lib/limits.ts`, `app/login/actions.ts`
(solo `authenticate`), `README.md` y `VARIABLES-ENTORNO.env.example` (solo el bloque comentado del proxy). Crear
`tests/login-limite.test.mjs`.

**Vector.** Sin cuenta, un atacante prueba contraseñas contra `/login`. Como la llamada a GoTrue sale del contenedor,
(a) el límite por IP de GoTrue es un cubo común: al agotarlo deja sin login a todos (denegación), o (b) si se relaja,
no queda freno. Lo mismo vale para `signUp` (cuentas en masa, ORD-01) y `resetPasswordForEmail` (bombardeo de correo).

**Prerrequisito de despliegue (proxy de confianza).** El freno por IP solo es correcto si se cumplen las dos
condiciones siguientes; este plan no las puede comprobar en producción y no afirma más de lo que dice el repo:
1. *El servicio `web` no es alcanzable sin pasar por Traefik.* Verificado solo en el archivo:
   `docker-compose.yml:9-35` (servicio `web`) declara `expose: - "3000"` en las líneas 15-16 y **no tiene ninguna
   clave `ports:`** (tampoco el servicio `migrate`, líneas 2-8): el puerto no se publica en el host. No cubre lo que
   Coolify agregue por su cuenta (etiquetas, redes, puertos configurados en su panel) ni otros contenedores de la
   misma red Docker, que sí podrían hablarle directo a `web:3000` y escribir `X-Forwarded-For` a gusto.
2. *Traefik agrega al final de `X-Forwarded-For` la IP del par que se le conectó.* Es una suposición sobre la
   configuración de Coolify, no algo que el repo fije. Con `TRUSTED_PROXY_HOPS=1` (por omisión) se toma esa última
   entrada.
3. *Si delante de Traefik hay además un túnel de Cloudflare (cloudflared) o la CDN de Cloudflare*, el par que ve
   Traefik es Cloudflare y con `TRUSTED_PROXY_HOPS=1` todos los clientes caerían en el mismo cubo: en ese despliegue
   se configura `CLIENT_IP_HEADER=CF-Connecting-IP` (y el origen debe ser inalcanzable sin pasar por el túnel). Este
   plan no verifica si hoy hay túnel: lo confirma quien despliega.
Esto queda escrito como prerrequisito en `README.md` (sección propia, obligatoria) y como comentario en
`VARIABLES-ENTORNO.env.example` (solo líneas `#` y las dos variables con su valor por omisión `TRUSTED_PROXY_HOPS=1`
y `CLIENT_IP_HEADER=` vacío; ningún secreto ni valor real). El test de la Tarea 2 comprueba ambos textos.

**De dónde sale la IP real.** `authenticate` corre en el servidor y lee las cabeceras de la petición con `headers()`
de `next/headers`. Con el prerrequisito anterior, solo le habla el proxy de Coolify (Traefik), que **añade al final**
de `X-Forwarded-For` la IP del par que se le conectó. Por eso se toma la entrada contada **desde la derecha** (`TRUSTED_PROXY_HOPS`, por omisión 1 = la que añadió nuestro
proxy). Las entradas de la izquierda, `X-Real-IP`, `Forwarded` o cualquier otra cabecera las puede escribir el
cliente y **no se leen**. Si delante hay un túnel o CDN que entrega la IP en una cabecera propia, quien despliega la
nombra en `CLIENT_IP_HEADER` (p. ej. `cf-connecting-ip`); eso solo es seguro si el origen es inalcanzable sin pasar
por ese túnel. La elección es configuración del servidor: ningún dato de la petición decide qué cabecera se cree.
Si no se puede determinar la IP, la clave es `ip:desconocida` (cubo común, falla cerrado), nunca se omite el freno.

**Contrato** (agregar a `lib/rate-limit.ts`):

```ts
export const IP_DESCONOCIDA='desconocida';
export function normalizeIp(raw:string):string;
export function readProxyEnv(env:Record<string,string|undefined>):{hops:number;header:string};
export function clientIp(h:{get(name:string):string|null},o?:{hops?:number;header?:string}):string;
export function checkLogin(l:{ip:Limiter;email:Limiter},ip:string,email:string):{ok:boolean;retryAfter:number};
// y createLimiter acepta además onFull?:'evict'|'skip' (por omisión 'evict', el de la Tarea 1).
```

- `onFull:'skip'` (**no registrar claves nuevas con el mapa lleno, sin expulsar vigentes**): si llega una clave que
  no está en el mapa y el mapa tiene `maxKeys` entradas, primero se purgan las vencidas; si sigue lleno, la clave
  nueva **no se registra** y se devuelve `{ok:true,retryAfter:0}`. **Nunca se expulsa una clave vigente**: una clave
  ya frenada (p. ej. el correo de la víctima) sigue frenada hasta que venza su ventana. Las claves ya presentes siguen
  contando con normalidad. Con `'evict'` todo queda como en la Tarea 1. **No existe la opción `'reject'`** (la
  crítica anterior la proponía y se descarta).
- **Por qué `'skip'` y no `'reject'` ni `'evict'` en login.** Las claves de login las elige el atacante (correos
  inventados, IP y prefijos /64 baratos).
  - Con `'evict'` podría inundar el mapa para expulsar la clave frenada del correo de la víctima y reiniciarle el
    contador: un bypass del freno.
  - Con `'reject'` (fallar cerrado), llenar el mapa con 10000 correos inventados dejaría a **nadie nuevo** entrar
    durante la ventana: una denegación de login global, peor que lo que se quiere evitar.
  - Con `'skip'`, con el mapa lleno la clave nueva queda solo con el freno del **otro cubo**: un correo nuevo sigue
    frenado por IP (`checkLogin` consulta primero la IP) y una IP nueva sigue frenada por correo si ese correo ya
    está registrado.
- **Riesgo residual declarado (aceptado).** Con el mapa del cubo de correo lleno de claves vigentes, los correos
  **nuevos** solo quedan frenados por IP: un atacante con muchas IP (distribuido) podría probar contraseñas contra
  un correo que no alcanzó a registrarse, hasta que venzan las entradas (900 s). Llenarlo cuesta: el freno por IP
  corta a 10 intentos antes de tocar el cubo del correo, así que 10000 correos exigen ~1000 IP distintas, y GoTrue
  conserva su propio límite. Si el mapa de IP se llena, las IP nuevas solo quedan frenadas por correo. La mitigación
  de fondo (almacén compartido tipo Redis, alerta al llenarse) queda fuera de alcance.
- Los cuatro limitadores de la Tarea 1 se quedan en `'evict'`: su clave es `u.userId` validado por Supabase, crear
  claves nuevas exige cuentas reales (que este mismo freno limita en `signUp`).

- `normalizeIp`: recorta, pasa a minúsculas, quita corchetes y puerto; IPv4 válida (cada octeto ≤255) → tal cual;
  `::ffff:a.b.c.d` → la IPv4; IPv6 válida → sus cuatro primeros grupos sin ceros a la izquierda + `::/64` (un cliente
  con un /64 completo cuenta como uno); cualquier otra cosa o más de 64 caracteres → `IP_DESCONOCIDA`.
- `readProxyEnv`: `hops` = entero de `TRUSTED_PROXY_HOPS` entre 1 y 5, si no 1; `header` = `CLIENT_IP_HEADER` en
  minúsculas si cumple `/^[a-z0-9-]{1,40}$/`, si no `''`.
- `clientIp`: con `header`, `normalizeIp(h.get(header)||'')` y nada más; sin él, parte `x-forwarded-for` por comas,
  descarta vacíos y devuelve `normalizeIp` de la posición `longitud - hops`; si hay menos entradas que `hops` →
  `IP_DESCONOCIDA` (no se adivina con la entrada del cliente).
- `checkLogin`: primero `l.ip.check('ip:'+ip)`; si está frenada **devuelve sin tocar el cubo del correo** (así una
  sola IP no le bloquea la cuenta a la víctima). Si pasa y el correo normalizado (`trim().toLowerCase().slice(0,254)`)
  no es vacío, devuelve `l.email.check('email:'+correo)`.

`lib/limits.ts`: `limiter` recibe un cuarto parámetro
`onFull:'evict'|'skip'='evict'` que pasa a `createLimiter({...readLimitEnv(…),onFull})` (las cuatro líneas de la
Tarea 1 no cambian), y se agregan `export const loginLimiter=()=>limiter('login',10,900,'skip');` y
`export const loginEmailLimiter=()=>limiter('login_email',20,900,'skip');`.

`app/login/actions.ts`, dentro de `authenticate`: hoy la línea 4 declara `email`, `password` y `mode` y en la misma
línea hace `const client=await supabase()`. El freno va **entre** esas dos sentencias (después de declarar `email`,
antes de `await supabase()`); fragmento exacto que el test exige:

```ts
const ip=clientIp(await headers(),readProxyEnv(process.env));const rl=checkLogin({ip:loginLimiter(),email:loginEmailLimiter()},ip,email);
if(!rl.ok)redirect('/login?message='+encodeURIComponent('Demasiados intentos. Espera unos minutos antes de volver a intentarlo.'));
```

con `import {headers} from 'next/headers';` e imports de `clientIp`, `readProxyEnv`, `checkLogin` (de
`../../lib/rate-limit`) y `loginLimiter`, `loginEmailLimiter` (de `../../lib/limits`). Vale para los tres modos
(`login`, `signup`, `reset`).

**Test de aceptación (escribirlo primero, tal cual, en `tests/login-limite.test.mjs`).**

```js
import {test} from 'node:test';import assert from 'node:assert/strict';import {readFileSync} from 'node:fs';
import {createLimiter,clientIp,normalizeIp,readProxyEnv,checkLogin} from '../lib/rate-limit.ts';
// ORD-02. Sin red ni Supabase: la decisión de frenar es una función pura y el cableado se comprueba sobre el fuente.
const H=o=>new Headers(o);
const limitadores=()=>({ip:createLimiter({max:10,windowMs:900000,now:()=>0}),email:createLimiter({max:20,windowMs:900000,now:()=>0})});

test('ORD-02: clientIp toma la entrada que añadió el proxy de confianza, no la que manda el cliente',()=>{
 assert.equal(clientIp(H({'x-forwarded-for':'6.6.6.6, 203.0.113.9'})),'203.0.113.9','la primera entrada es falsificable');
 assert.equal(clientIp(H({'x-forwarded-for':'203.0.113.9','x-real-ip':'6.6.6.6','cf-connecting-ip':'6.6.6.6'})),'203.0.113.9','cabeceras no configuradas se ignoran');
 assert.equal(clientIp(H({'x-forwarded-for':'6.6.6.6, 203.0.113.9, 10.0.0.2'}),{hops:2}),'203.0.113.9','con dos proxies de confianza se cuenta desde la derecha');
 assert.equal(clientIp(H({'x-forwarded-for':'10.0.0.2'}),{hops:2}),'desconocida','cadena más corta que los proxies declarados: no se adivina');
 assert.equal(clientIp(H({})),'desconocida');
 assert.equal(clientIp(H({'x-forwarded-for':'<script>, no-es-ip'})),'desconocida');
});
test('ORD-02: con CLIENT_IP_HEADER el servidor elige una sola cabecera y X-Forwarded-For deja de contar',()=>{
 const o=readProxyEnv({CLIENT_IP_HEADER:'CF-Connecting-IP'});assert.deepEqual(o,{hops:1,header:'cf-connecting-ip'});
 assert.equal(clientIp(H({'cf-connecting-ip':'198.51.100.7','x-forwarded-for':'6.6.6.6'}),o),'198.51.100.7');
 assert.equal(clientIp(H({'x-forwarded-for':'6.6.6.6'}),o),'desconocida');
 assert.deepEqual(readProxyEnv({}),{hops:1,header:''});
 assert.deepEqual(readProxyEnv({TRUSTED_PROXY_HOPS:'2'}),{hops:2,header:''});
 assert.deepEqual(readProxyEnv({TRUSTED_PROXY_HOPS:'0',CLIENT_IP_HEADER:'x forwarded\nfor'}),{hops:1,header:''});
});
test('ORD-02: normalizeIp quita puerto y corchetes, agrupa IPv6 por /64 y rechaza basura',()=>{
 assert.equal(normalizeIp(' 203.0.113.9 '),'203.0.113.9');
 assert.equal(normalizeIp('203.0.113.9:51234'),'203.0.113.9');
 assert.equal(normalizeIp('::ffff:203.0.113.9'),'203.0.113.9');
 assert.equal(normalizeIp('2001:db8:1:2:aaaa:bbbb:cccc:dddd'),'2001:db8:1:2::/64');
 assert.equal(normalizeIp('2001:DB8:1:2::1'),'2001:db8:1:2::/64');
 assert.equal(normalizeIp('[2001:db8::1]:443'),'2001:db8:0:0::/64');
 for(const mala of ['','999.1.1.1','1.2.3','hola','1:2:3','::1::2','a'.repeat(200)])assert.equal(normalizeIp(mala),'desconocida',mala);
});
test('ORD-02: 20 intentos fallidos desde una IP la frenan a ella; otra IP con otro correo sigue entrando',()=>{
 const l=limitadores();const r=[];
 for(let i=0;i<20;i++)r.push(checkLogin(l,'203.0.113.9','v@x.cl'));
 assert.equal(r.filter(x=>x.ok).length,10);assert.equal(r[10].ok,false);assert.ok(r[10].retryAfter>=1);
 assert.equal(checkLogin(l,'198.51.100.7','ok@x.cl').ok,true,'el usuario legítimo no comparte cubo con el atacante');
});
test('ORD-02: una sola IP no puede bloquearle el correo a la víctima (una IP ya frenada no gasta el cubo del correo)',()=>{
 const l=limitadores();
 for(let i=0;i<500;i++)checkLogin(l,'203.0.113.9','Victima@x.cl');
 assert.equal(checkLogin(l,'198.51.100.7',' victima@X.cl ').ok,true);
});
test('ORD-02: fuerza bruta repartida en muchas IP contra un mismo correo también se frena',()=>{
 const l=limitadores();const r=[];
 for(let i=0;i<21;i++)r.push(checkLogin(l,'198.51.100.'+i,'victima@x.cl'));
 assert.equal(r.slice(0,20).every(x=>x.ok),true);assert.equal(r[20].ok,false);
});
test('ORD-02: sin correo solo cuenta la IP',()=>{
 const l=limitadores();for(let i=0;i<10;i++)assert.equal(checkLogin(l,'203.0.113.9','').ok,true);
 assert.equal(checkLogin(l,'203.0.113.9','').ok,false);assert.equal(l.email.size(),0);
});
test("ORD-02: con el mapa lleno (onFull:'skip') la clave nueva pasa sin registrarse y ninguna vigente se expulsa",()=>{
 let t=0;const l=createLimiter({max:1,windowMs:60000,now:()=>t,maxKeys:3,onFull:'skip'});
 assert.equal(l.check('email:a').ok,true);assert.equal(l.check('email:a').ok,false,'la primera clave queda frenada');
 t=10000;l.check('email:b');t=20000;l.check('email:c');assert.equal(l.size(),3,'tres claves vigentes');
 assert.deepEqual(l.check('email:d'),{ok:true,retryAfter:0},'cuarta clave con el mapa lleno: pasa (no deniega el login a todos)');
 assert.equal(l.size(),3,'la cuarta clave no aparece en el mapa');
 assert.equal(l.check('email:d').ok,true,'sigue sin registrarse: con max 1, si contara ya estaría frenada');
 assert.equal(l.check('email:a').ok,false,'la primera clave no fue expulsada: sigue frenada');
 t=60000;assert.equal(l.check('email:d').ok,true,'vencida la primera, la clave nueva sí se registra');
 assert.equal(l.size(),3);assert.equal(l.check('email:d').ok,false,'registrada: ahora cuenta y queda frenada');
 assert.equal(l.check('email:b').ok,false,'las vigentes siguen contando con normalidad');
});
test("ORD-02: lib/limits.ts declara los limitadores de login con 'skip' y el prerrequisito de proxy está documentado",()=>{
 const src=readFileSync(new URL('../lib/limits.ts',import.meta.url),'utf8');
 assert.match(src,/loginLimiter=\(\)=>limiter\('login',10,900,'skip'\)/);
 assert.match(src,/loginEmailLimiter=\(\)=>limiter\('login_email',20,900,'skip'\)/);
 assert.doesNotMatch(src,/'reject'/,'no existe la política reject');
 for(const archivo of ['README.md','VARIABLES-ENTORNO.env.example']){
  const doc=readFileSync(new URL('../'+archivo,import.meta.url),'utf8');
  assert.match(doc,/TRUSTED_PROXY_HOPS/,archivo);assert.match(doc,/Traefik/,archivo);
  assert.match(doc,/X-Forwarded-For/,archivo);assert.match(doc,/CF-Connecting-IP/,archivo);
 }
 assert.match(readFileSync(new URL('../README.md',import.meta.url),'utf8'),/ports:/,'README explica que web no publica ports:');
});
test('ORD-02: authenticate frena antes de llamar a Supabase y saca la IP de headers() en el servidor',()=>{
 const src=readFileSync(new URL('../app/login/actions.ts',import.meta.url),'utf8');
 const ini=src.indexOf('export async function authenticate'),fin=src.indexOf('export async function',ini+10);const fn=src.slice(ini,fin);
 const ip=fn.indexOf('const ip=clientIp('),freno=fn.indexOf('checkLogin('),supa=fn.indexOf('supabase()');
 assert.ok(freno>=0,'authenticate debe llamar a checkLogin');assert.ok(supa>freno,'el freno va antes de crear el cliente de Supabase');
 assert.ok(ip>=0&&ip<freno,'la IP se calcula en su propia sentencia, antes de checkLogin');
 assert.match(fn,/const ip=clientIp\(await headers\(\),readProxyEnv\(process\.env\)\);/,'la IP sale de las cabeceras de la petición según la configuración del servidor');
 assert.match(fn,/const rl=checkLogin\(\{ip:loginLimiter\(\),email:loginEmailLimiter\(\)\},ip,email\);/);
 assert.doesNotMatch(fn,/form\.get\(['"](ip|x-forwarded-for|x-real-ip)['"]\)/,'el formulario no puede aportar la IP');
 assert.match(fn.slice(freno,supa),/if\(!rl\.ok\)redirect\('\/login\?message='/,'al frenar se corta con un redirect a /login');
 assert.match(src,/from 'next\/headers'/);
});
```

**Verificación.**
- Rojo: `node --test tests/login-limite.test.mjs` → sale ≠0 (`does not provide an export named 'checkLogin'`).
- Verde: `node --test tests/login-limite.test.mjs` → `# tests 10`, `# pass 10`, `# fail 0`; y
  `node --test tests/limite-uso.test.mjs` sigue en `# pass 10`.

**Criterios de aceptación.**
1. Superado el tope, `authenticate` redirige a `/login` con el mensaje fijo y **no llama a Supabase**.
2. La IP sale solo de `headers()` según `readProxyEnv(process.env)`; el formulario no aporta IP.
3. 20 intentos desde una IP no impiden entrar a otra IP con otro correo; 500 intentos desde una IP no bloquean el
   correo de la víctima desde otra IP; 21 IP distintas contra un correo sí se frenan.
4. `README.md` documenta `RATE_LIMIT_LOGIN_*` (10/900), `RATE_LIMIT_LOGIN_EMAIL_*` (20/900), `TRUSTED_PROXY_HOPS`
   (1) y `CLIENT_IP_HEADER` (vacío), con la advertencia de cuándo es seguro cada uno, y tiene una sección propia
   «Prerrequisito de despliegue: proxy de confianza» con las tres condiciones del plan (Traefik agrega la IP real
   al final de `X-Forwarded-For`; `web` sin `ports:` publicados, solo `expose`; con túnel de Cloudflare delante,
   `CLIENT_IP_HEADER=CF-Connecting-IP`) y el riesgo residual de `'skip'`. `VARIABLES-ENTORNO.env.example` lleva el
   mismo aviso en comentarios junto a `TRUSTED_PROXY_HOPS=1` y `CLIENT_IP_HEADER=`.
5. `updatePassword` y `signout` no cambian; el mensaje reflejado por `?message=` (ORD-07) no se toca aquí.
6. Con el mapa de login lleno de claves vigentes, una clave nueva pasa (`ok:true`) sin registrarse y ninguna clave
   vigente (frenada o no) se expulsa; tras vencer una, la nueva sí se registra. Los cuatro limitadores de la Tarea 1
   conservan `'evict'`. No existe `'reject'`.

## Tarea 3: ORD-05 — los tres diálogos pasan a `<dialog>` nativo con `showModal()`

Valen las reglas de la Tarea 1 (prohibido `CARGA_MAX*`; lo pesado con `~/bin/carga-segura`).

**Archivos.** Crear `lib/dialogo.ts`, `app/modal.tsx`, `tests/modal.test.mjs`. Modificar `app/dashboard.tsx` (línea
31: los dos diálogos), `app/secure-capture.tsx` (línea 3) y `app/globals.css` (reglas del `<dialog>`).

**Criterio** (diagnóstico de referencia §4 y §«ordenia»): `showModal()` pone el diálogo en la capa superior; el
navegador da la trampa de foco, deja el resto de la página inerte de verdad, cierra con Esc y devuelve el foco al
disparador cuando se cierra con `close()`/Esc. React además **desmonta** el diálogo cuando el padre cambia su estado
(«Volver», «×», guardar): quitar un `<dialog>` del DOM no dispara la devolución nativa del foco, así que
`abrirDialogo` recuerda el disparador y lo vuelve a enfocar en la limpieza del efecto. Es respaldo de lo nativo, no
una trampa propia: no se escribe ningún manejador de Tab ni de Escape.

**Contrato.** `lib/dialogo.ts` **sin imports**:

```ts
export type DialogLike={open:boolean;showModal():void};
// Abre con showModal() si no está abierto y recuerda (WeakMap por diálogo) el elemento que tenía el foco.
// Devuelve la limpieza: enfoca ese elemento si sigue conectado. Con d===null devuelve una función vacía.
export function abrirDialogo(d:DialogLike|null,doc:{activeElement:unknown}):()=>void;
// Cierra solo si el clic cayó en el propio <dialog> (su fondo) y no está bloqueado.
export function cerrarSiFondo(e:{target:unknown;currentTarget:unknown},bloqueado:boolean,cerrar:()=>void):void;
```

Una segunda llamada con el diálogo ya abierto no vuelve a llamar a `showModal()` ni pisa el disparador recordado
(React ejecuta dos veces los efectos en desarrollo).

`app/modal.tsx` (`'use client'`), forma exacta de uso:

```tsx
'use client';
import {useRef,useEffect,type ReactNode} from 'react';
import {abrirDialogo,cerrarSiFondo} from '../lib/dialogo';
export default function Modal({titleId,className='',bloqueado=false,onClose,children}:{titleId:string;className?:string;bloqueado?:boolean;onClose:()=>void;children:ReactNode}){
 const ref=useRef<HTMLDialogElement>(null);
 useEffect(()=>abrirDialogo(ref.current,document),[]);
 return <dialog ref={ref} className="modal-shell" aria-labelledby={titleId} onCancel={e=>{if(bloqueado)e.preventDefault()}} onClose={onClose} onClick={e=>cerrarSiFondo(e,bloqueado,onClose)}><section className={'modal '+className}>{children}</section></dialog>;
}
```

- Sin atributo `open`. Esc dispara `cancel` y luego el `close` nativo, y `onClose` avisa al padre. Mientras se
  guarda (`bloqueado`), `onCancel` anula ese `cancel` para que Esc no cierre a mitad del guardado (hoy el clic en el
  fondo ya respeta `busy`; Esc debe hacer lo mismo). Es el **único** `preventDefault` del componente y va siempre
  condicionado a `bloqueado`: nunca se anula Esc de forma incondicional. Límite honesto: Chromium deja cerrar con un
  segundo Esc si no hubo interacción del usuario entre ambos (protección anti-abuso de `cancel`); en ese caso
  `onClose` avisa al padre igual que hoy al pulsar «Volver», y el guardado en curso termina por su cuenta.
- `dashboard.tsx`: `{draft&&<Modal titleId="review-title" bloqueado={busy} onClose={()=>setDraft(null)}>…</Modal>}` y
  `{moving&&<Modal titleId="move-title" onClose={()=>setMoving(null)}>…</Modal>}`; el contenido interior (botón
  «×» con su `aria-label`, `h2` con su `id`, campos y acciones) queda igual. Desaparecen `<div className="overlay">`,
  `role="dialog"`, `aria-modal` y el `onClick={e=>e.stopPropagation()}`.
- `secure-capture.tsx`: `<Modal titleId="secure-title" className="secure-modal" bloqueado={busy} onClose={onClose}>`;
  se elimina el `addEventListener('keydown',…)` y su limpieza (el `useEffect` conserva solo el `fetch`).
- `globals.css`: `dialog.modal-shell{border:0;padding:0;background:transparent;max-width:calc(100vw - 40px);overflow:visible}`
  y `dialog.modal-shell::backdrop{background:#21362e66;backdrop-filter:blur(4px)}`. El relleno es 0 para que todo
  clic sobre el `<dialog>` mismo sea clic en el fondo. `.modal` conserva su caja; se puede borrar `.overlay`.
  **No se fija ningún color nuevo:** la hoja no tiene variables CSS (0 `--*`), así que el `::backdrop` copia tal cual
  el fondo y el desenfoque que hoy tiene `.overlay` (`#21362e66`, `blur(4px)`) y `.modal` no cambia de color. El plan
  de contraste los convertirá en variables; aquí no se toca ninguna otra regla de color, foco ni tamaño.

**Test de aceptación (escribirlo primero, tal cual, en `tests/modal.test.mjs`).**

```js
import {test} from 'node:test';import assert from 'node:assert/strict';import {readFileSync} from 'node:fs';
import {abrirDialogo,cerrarSiFondo} from '../lib/dialogo.ts';
// ORD-05. Sin navegador: la lógica de apertura/foco se prueba con dobles y el uso de <dialog> sobre el código fuente.
const leer=p=>readFileSync(new URL('../'+p,import.meta.url),'utf8');
const dialogo=()=>({open:false,abierto:0,showModal(){this.open=true;this.abierto++}});
const boton=()=>({enfocado:0,isConnected:true,focus(){this.enfocado++}});

test('ORD-05: abrirDialogo abre con showModal() (trampa de foco y Esc nativos) una sola vez',()=>{
 const d=dialogo();abrirDialogo(d,{activeElement:boton()});assert.equal(d.abierto,1);assert.equal(d.open,true);
 abrirDialogo(d,{activeElement:boton()});assert.equal(d.abierto,1,'no reabre un diálogo ya abierto (doble efecto de React en desarrollo)');
 assert.doesNotThrow(()=>abrirDialogo(null,{activeElement:null})());
});
test('ORD-05: al cerrar, el foco vuelve al elemento que abrió el diálogo',()=>{
 const d=dialogo(),origen=boton();const limpiar=abrirDialogo(d,{activeElement:origen});
 assert.equal(origen.enfocado,0);limpiar();assert.equal(origen.enfocado,1);
});
test('ORD-05: el segundo montaje no pisa el origen del foco, y un origen ya desmontado no rompe',()=>{
 const d=dialogo(),origen=boton(),interno=boton();abrirDialogo(d,{activeElement:origen});
 const limpiar=abrirDialogo(d,{activeElement:interno});limpiar();
 assert.equal(origen.enfocado,1);assert.equal(interno.enfocado,0);
 const d2=dialogo(),ido=boton();ido.isConnected=false;abrirDialogo(d2,{activeElement:ido})();assert.equal(ido.enfocado,0);
 assert.doesNotThrow(()=>abrirDialogo(dialogo(),{activeElement:null})());
});
test('ORD-05: el clic cierra solo si cae en el fondo y el diálogo no está ocupado',()=>{
 const d={};let n=0;const cerrar=()=>n++;
 cerrarSiFondo({target:d,currentTarget:d},false,cerrar);assert.equal(n,1);
 cerrarSiFondo({target:{},currentTarget:d},false,cerrar);assert.equal(n,1,'clic dentro del contenido');
 cerrarSiFondo({target:d,currentTarget:d},true,cerrar);assert.equal(n,1,'ocupado guardando');
});
test('ORD-05: app/modal.tsx es un <dialog> nativo que avisa al cerrarse (Esc incluido)',()=>{
 const src=leer('app/modal.tsx');
 assert.match(src,/^'use client';/);assert.match(src,/import \{useRef,useEffect,type ReactNode\} from 'react';/,'imports explícitos de React');assert.match(src,/<dialog\b/);assert.match(src,/abrirDialogo\(/);assert.match(src,/useEffect\(/);
 assert.match(src,/onClose=\{/,'el evento close nativo (Esc) debe llegar al padre');
 assert.match(src,/aria-labelledby=\{/);assert.match(src,/cerrarSiFondo\(/);
 assert.match(src,/onCancel=\{e=>\{if\(bloqueado\)e\.preventDefault\(\)\}\}/,'Esc no cierra mientras se guarda');
 assert.equal((src.match(/preventDefault\(/g)||[]).length,1,'un solo preventDefault, el condicionado a bloqueado');
 assert.doesNotMatch(src,/onCancel=\{\s*(\(?\s*e\s*\)?)\s*=>\s*e\.preventDefault\(\)/,'nunca se anula Esc de forma incondicional');
 assert.doesNotMatch(src,/<dialog\b[^>]*\sopen[\s=>]/,'un <dialog open> no es modal: no atrapa el foco ni deja inerte el fondo');
 const lib=leer('lib/dialogo.ts');assert.match(lib,/\.showModal\(\)/);assert.doesNotMatch(lib,/\.show\(\)|setAttribute\(/);
 assert.doesNotMatch(lib,/^import /m,'sin imports: se prueba con node:test sin compilar');
});
test('ORD-05: los tres diálogos usan Modal; no queda ningún role="dialog" hecho a mano ni un Escape propio',()=>{
 const panel=leer('app/dashboard.tsx'),segura=leer('app/secure-capture.tsx');
 assert.equal((panel.match(/<Modal\b/g)||[]).length,2,'revisión y reclasificar');
 assert.equal((segura.match(/<Modal\b/g)||[]).length,1,'captura segura');
 for(const [nombre,src] of [['dashboard',panel],['secure-capture',segura]]){
  assert.doesNotMatch(src,/role="dialog"/,nombre);assert.doesNotMatch(src,/className="overlay"/,nombre);
 }
 assert.doesNotMatch(segura,/addEventListener\('keydown'/);
 for(const id of ['review-title','move-title'])assert.match(panel,new RegExp(`titleId="${id}"`));
 assert.match(segura,/titleId="secure-title"/);
});
test('ORD-05: el fondo del diálogo se pinta con ::backdrop y el <dialog> no trae borde ni relleno propios',()=>{
 const css=leer('app/globals.css');
 assert.match(css,/dialog\.modal-shell::backdrop\{[^}]*background:/);
 assert.match(css,/dialog\.modal-shell\{[^}]*padding:0[;}]/);
});
```

**Verificación.**
- Rojo: `node --test tests/modal.test.mjs` → sale ≠0 (`ERR_MODULE_NOT_FOUND … lib/dialogo.ts`).
- Verde: `node --test tests/modal.test.mjs` → `# tests 7`, `# pass 7`, `# fail 0`.

**Criterios de aceptación.**
1. Los tres diálogos se abren con `showModal()`; no queda ningún `role="dialog"` ni `.overlay` a mano.
2. Esc cierra los tres (hoy solo uno) salvo mientras se guarda (`busy`); el clic en el fondo cierra salvo mientras
   se guarda, como hoy.
3. Al cerrar por cualquier vía el foco vuelve al control que abrió el diálogo.
4. `aria-labelledby` apunta a `review-title`, `move-title` y `secure-title`.
5. **Comportamiento nativo en navegador: pendiente explícito, no bloqueante.** El repo **no tiene Playwright**
   (`package.json` sin `playwright`, sin `playwright.config.*`) y este plan prohíbe instalarlo, así que no se prueba
   en esta tarea: 30 Tab no sacan el foco del diálogo, el fondo no responde a clics ni a lectores, el foco inicial
   cae en «Cerrar», `onClose` de React 19.2 recibe el `close` nativo en Chromium y Esc con `busy` no cierra (salvo
   el segundo Esc sin interacción de Chromium, descrito arriba). El informe final lo lista como **pendiente** y
   **no afirma** ese comportamiento (solo lo que prueban los tests de fuente y de `lib/dialogo.ts`). Se confirmará con
   Playwright en Chromium y Firefox en un plan aparte, cerrando el navegador.

## Tarea 4: textos — fuera «KraftDo» y «tu cuenta de Supabase»

Valen las reglas de la Tarea 1 (prohibido `CARGA_MAX*`; lo pesado con `~/bin/carga-segura`).

**Diagnóstico.** «KraftDo» se ve en tres sitios, no en dos: `app/dashboard.tsx:26` (chip «Idea para promocionar
KraftDo» de «Prueba con»), `app/dashboard.tsx:31` (placeholder «ejercicio, Laravel, KraftDo…») y
`app/classify.ts:13`, que emite las categorías `'KraftDo / Marketing'` y `'KraftDo / Ideas'`; esas categorías se
muestran como carpetas en la etiqueta de cada fila (`app/dashboard.tsx:32`, `category-tag`), en «Mis categorías»
(`app/category-browser.tsx:6`: carpetas, título de la carpeta abierta y reglas aprendidas) y en el campo «Carpeta»
al reclasificar. La empresa es Hefesto y ese nombre no se usa en nada visible. `app/login/page.tsx` le dice al
usuario «tu cuenta de Supabase»: el proveedor de infraestructura no es el producto.

**Archivos.** Crear `lib/categoria.ts` y `tests/textos-marca.test.mjs`. Modificar `app/classify.ts` (solo la regla
de la línea 13), `app/dashboard.tsx` (los dos textos, la etiqueta de la fila y el valor inicial de `startMove`),
`app/category-browser.tsx` (solo lo que muestra categorías) y `app/login/page.tsx` (solo ese texto).

**Contrato.**
- `app/classify.ts:13`: la condición pasa a `/\b(hefesto|kraftdo|nfc)\b/` (la palabra antigua se sigue
  reconociendo dentro del literal de regex, que no es texto visible) y emite `'Hefesto / Marketing'` /
  `'Hefesto / Ideas'`. Así el chip «Idea para promocionar Hefesto» clasifica igual que antes el de KraftDo
  (`Hefesto / Marketing`). Nada más cambia en `classify`.
- `lib/categoria.ts`, **sin imports**: `export function mostrarCategoria(c:string):string` que devuelve
  `c.replace(/^kraft\s*do \/ /i,'Hefesto / ')`: solo cambia el prefijo, nunca el resto.
- Las categorías ya guardadas **no se migran** (fuera de alcance); al mostrarse pasan por `mostrarCategoria`:
  - `dashboard.tsx` fila: `{mostrarCategoria(x.category||'Personal / General')} ↗`; `startMove`:
    `setMoveCategory(mostrarCategoria(item.category||'Personal / General'))` (si el usuario guarda la
    reclasificación, la fila queda con el nombre nuevo; es su acción explícita, no una migración).
  - `category-browser.tsx`: una función local `const cat=(x:E)=>mostrarCategoria(x.category||'Personal / General');`
    usada para `groups` y para los dos filtros (así «KraftDo / Ideas» antiguo y «Hefesto / Ideas» nuevo caen en la
    misma carpeta y no aparecen dos carpetas con el mismo nombre), y `{mostrarCategoria(r.category)}` en las reglas.
  - Import con `import {mostrarCategoria} from '../lib/categoria';`.
- Placeholder y chip: «KraftDo» → «Hefesto» sin cambiar el resto de la frase. «tu cuenta de Supabase» → «tu cuenta
  de Ordenia». No se cambia ningún otro texto, clase ni estructura. Los nombres técnicos (`lib/supabase/**`,
  imports, variables de entorno) no se tocan: el test mira `app/**/*.tsx` completos y los literales de cadena de
  `app/**/*.ts`.

**Test de aceptación (escribirlo primero, tal cual, en `tests/textos-marca.test.mjs`).**

```js
import {test} from 'node:test';import assert from 'node:assert/strict';import {readFileSync,readdirSync} from 'node:fs';
import {classify} from '../app/classify.ts';import {mostrarCategoria} from '../lib/categoria.ts';
// Textos visibles: la marca antigua no aparece (ni en pantallas ni en las carpetas que emite classify) y el login no
// nombra al proveedor de infraestructura.
const raiz=new URL('../app/',import.meta.url);
const leer=p=>readFileSync(new URL(p,raiz),'utf8');
const fuentes=(dir,ext)=>readdirSync(dir,{withFileTypes:true}).flatMap(f=>f.isDirectory()?fuentes(new URL(f.name+'/',dir),ext):f.name.endsWith(ext)?[new URL(f.name,dir)]:[]);
const literales=src=>src.match(/'[^'\n]*'|"[^"\n]*"|`[^`]*`/g)||[];
const sinImports=src=>src.split('\n').filter(l=>!/^\s*import\s/.test(l)).join('\n');

test('ningún .tsx de app/ muestra la marca antigua',()=>{
 const archivos=fuentes(raiz,'.tsx');assert.ok(archivos.length>=5,'se encontraron las pantallas');
 for(const a of archivos)assert.doesNotMatch(readFileSync(a,'utf8'),/kraft\s*do/i,a.pathname);
});
test('ningún literal de cadena de app/**/*.ts trae la marca antigua (las categorías se ven como carpetas)',()=>{
 const archivos=fuentes(raiz,'.ts');assert.ok(archivos.some(a=>a.pathname.endsWith('/classify.ts')));
 for(const a of archivos)for(const l of literales(readFileSync(a,'utf8')))assert.doesNotMatch(l,/kraft\s*do/i,a.pathname+': '+l);
});
test('classify emite carpetas Hefesto y el chip de ejemplo sigue clasificando igual',()=>{
 const now=new Date('2026-12-01T15:00:00Z');
 assert.equal(classify('Idea para promocionar Hefesto',now)[0].category,'Hefesto / Marketing');
 assert.equal(classify('Idea para promocionar KraftDo',now)[0].category,'Hefesto / Marketing','la palabra antigua se sigue reconociendo');
 assert.equal(classify('nueva idea nfc para hefesto',now)[0].category,'Hefesto / Ideas');
});
test('mostrarCategoria cambia solo el prefijo antiguo de las categorías ya guardadas',()=>{
 assert.equal(mostrarCategoria('KraftDo / Ideas'),'Hefesto / Ideas');
 assert.equal(mostrarCategoria('KraftDo / Marketing'),'Hefesto / Marketing');
 assert.equal(mostrarCategoria('kraftdo / Ideas / NFC'),'Hefesto / Ideas / NFC');
 assert.equal(mostrarCategoria('Personal / General'),'Personal / General');
 assert.equal(mostrarCategoria('Trabajo / KraftDo'),'Trabajo / KraftDo','solo el prefijo');
 assert.equal(mostrarCategoria(''),'');
 assert.doesNotMatch(readFileSync(new URL('../lib/categoria.ts',import.meta.url),'utf8'),/^import /m,'sin imports');
});
test('las categorías guardadas se muestran con mostrarCategoria',()=>{
 const panel=leer('dashboard.tsx'),carpetas=leer('category-browser.tsx');
 assert.match(panel,/\{mostrarCategoria\(x\.category\|\|'Personal \/ General'\)\}/,'etiqueta de la fila');
 assert.match(panel,/setMoveCategory\(mostrarCategoria\(item\.category\|\|'Personal \/ General'\)\)/,'campo Carpeta al reclasificar');
 assert.match(carpetas,/mostrarCategoria\(x\.category\|\|'Personal \/ General'\)/,'carpetas');
 assert.match(carpetas,/mostrarCategoria\(r\.category\)/,'reglas aprendidas');
 assert.doesNotMatch(carpetas,/items\.map\(x=>x\.category\|\|/,'las carpetas se agrupan por el nombre mostrado');
 assert.doesNotMatch(carpetas,/\(x\.category\|\|'Personal \/ General'\)===/,'los filtros comparan el nombre mostrado');
});
test('el login habla de la cuenta de Ordenia, no del proveedor',()=>{
 const src=sinImports(leer('login/page.tsx'));
 assert.doesNotMatch(src,/cuenta de Supabase/i);
 assert.match(src,/tu cuenta de Ordenia/);
});
```

**Verificación.**
- Rojo: `node --test tests/textos-marca.test.mjs` → sale ≠0 (`ERR_MODULE_NOT_FOUND … lib/categoria.ts`).
- Verde: `node --test tests/textos-marca.test.mjs` → `# tests 6`, `# pass 6`, `# fail 0`.

**Criterios de aceptación.**
1. Los seis tests en verde.
2. «KraftDo» no aparece en ninguna pantalla ni en ninguna carpeta mostrada, tampoco en las guardadas antes del
   cambio (se muestran como «Hefesto / …» sin tocar la base).
3. El chip «Idea para promocionar Hefesto» clasifica en `Hefesto / Marketing`; mensajes con «kraftdo» también.
4. El diff de esta tarea solo cambia esas cadenas, la regla de `classify.ts:13`, los puntos de visualización de
   categorías listados y agrega `lib/categoria.ts` y el test.

## Nota del arquitecto (1-dic): dependencia del parche de next

La subida de next 16.4.3 → 16.4.6 va en el bugfix propio `bugfix/claude-next-16-4-6` (orden del coordinador). Este carril se rebasa sobre `main` cuando ese PR se fusione y recién entonces corre la verificación final; no toca `package.json` ni `package-lock.json`. El `bloqueo.md` de la ronda 1 (SecurityFatalError de next 16.4.3) queda resuelto por ese bugfix.

## Verificación final

Solo cuando las cuatro tareas estén en verde (y tras el rebase sobre el parche de next), una a la vez y siempre con `~/bin/carga-segura` (nunca `CARGA_MAX*`):

1. `~/bin/carga-segura ordenia-ci -- npm ci --no-audit --no-fund` → salida 0.
2. `~/bin/carga-segura ordenia-check -- npm run check` → salida 0, sin errores de `tsc`.
3. `~/bin/carga-segura ordenia-build -- npm run build` → salida 0 (genera `.next/standalone`, que `tests/app.test.mjs` necesita).
4. `~/bin/carga-segura ordenia-test -- npm test` → `# fail 0` (los 2 tests previos + los 33 nuevos: 10 + 10 + 7 + 6).
5. `red-team-fuzzer .` → 0 y `universal-pattern-detector --with-semgrep .` → 0.

Cada comando de este plan (rojos, verdes y verificación final) se registra con
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh calidad-ordenia <N|final> [--rojo] '<comando>'`,
con el comando literal.

## Fuera de alcance

- **ORD-03** (datos personales en claro, borrado y exportación de cuenta) y ORD-06 a ORD-13: no son de este plan.
- Cualquier archivo `.env*` y cualquier `*.env.example`, **salvo** el bloque comentado del proxy en
  `VARIABLES-ENTORNO.env.example` (Tarea 2: comentarios + `TRUSTED_PROXY_HOPS=1` y `CLIENT_IP_HEADER=` vacío). Los
  `.env` reales no se leen ni se tocan. Las demás variables nuevas se documentan solo en `README.md`.
- Almacén compartido de límites (Redis/Upstash) o alerta al llenarse el mapa: mitigación de fondo del riesgo
  residual de `'skip'`, plan aparte.
- Probar en navegador el comportamiento nativo de `<dialog>` (queda pendiente declarado en el informe).
- **ORD-04** (contraste, foco visible, tamaños de texto, movimiento reducido, tema oscuro): plan aparte con la paleta
  nueva. Aquí no se cambia ningún color, `outline` ni `font-size` de `app/globals.css`.
- Pantallas nuevas, rediseño, cambio de tipografías o de paleta.
- Migrar en la base las categorías o reglas ya guardadas con «KraftDo / …»: solo se cambian al mostrarse
  (`mostrarCategoria`).
- El trabajo local ajeno: el checkout `/home/cesar/Dev/personal/ordenia` (rama `plan/ordenia-w4-2026-10-20`, 28
  archivos sin commitear) y las ramas `endurecimiento-seguridad`, `feature/consolidacion-ordenia-20261030` y
  `coolify`. No se leen para copiar, no se fusionan ni se rebasan aquí.
- Límite en `/api/ingest`, cuota total de filas por usuario, confirmación de correo obligatoria, MFA, CSP y cabeceras.
- Instalar dependencias nuevas (Playwright, axe, jsdom, Redis/Upstash, ESLint) o cambiar `package.json`.
- `integrations/*.mjs`, `db/**`, `supabase/**`, `proxy.ts`, Dockerfiles y compose.
- Push, PR, merge y despliegue.

PLAN_LISTO
