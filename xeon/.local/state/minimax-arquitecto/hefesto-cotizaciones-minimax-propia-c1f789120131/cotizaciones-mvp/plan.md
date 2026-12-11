# Transformación total a Hefesto — kit hefesto-cotizaciones-supabase-odoo

## Datos de cliente: no

> Plan provisional. Lo escribió el eslabón MiniMax de la cadena. **Sin crítica de otra casa**: la
> cadena de architects no tiene cuota en esta sesión (`claude-arquitecto.sh planificar` devolvió
> `rc=1`: «minimax-cuentas: ninguna cuenta MiniMax con saldo»; Codex, Gemini y Copilot no se
> consultan por indicación expresa de la sesión). El plan se sella con `ARQ_CRITICA_PLAN=0` y este
> párrafo es el porqué. **No hubo arquitecto independiente**: la misma sesión que construye el plan
> lo escribió y lo selló, así que el veredicto de la revisión arrastra ese límite.

## Diagnóstico

Estado real verificado en `origin/main` (171c304), que ya contiene la transformación del 6-dic:

- `.github/workflows/ci.yml` ya corre Node 22, la suite (`npm test`), `npm run typecheck`,
  `npm run lint`, `npm run build:portable`, `npm run check:coolify` y gitleaks con SHA256 fijado;
  todas las acciones van fijadas por SHA de 40 caracteres y el workflow declara
  `permissions: contents: read`. Base local verificada antes de este plan: `npm test` → 43 pruebas,
  0 fallos; `npm run typecheck` → 0; `npm run lint` → 0 (4 avisos).
- `.github/workflows/desplegar.yml` ya trae la condición de repositorio de la organización
  (`github.repository == 'Hefesto-spa/hefesto-cotizaciones-supabase-odoo'`), el job `imagen`
  construye la imagen y la comprueba sana, y el job `coolify` queda `skipped` a propósito
  (`vars.COOLIFY_DESPLIEGUE != 'true'`). `tests/despliegue.test.mjs:12` verifica que no sobreviva
  la condición vieja de la cuenta personal.
- `app/globals.css` y la pantalla de acceso de `portable/server.mjs` ya están medidos por
  `tests/contraste.test.mjs` (1.4.3 y 1.4.11), y el catálogo tiene su entrada (`catalogo.yaml`).

Lo que falta, verificado:

1. **La CI no corre la suite real completa.** `tests/backup_restore.bats` existe (6 pruebas) y
   `scripts/respaldar.sh`, `scripts/restaurar.sh`, `scripts/coolify-check.sh`,
   `scripts/build-verified.sh`, `scripts/install-ci.sh`, `scripts/install-pnpm.sh` y
   `scripts/sites-env.sh` existen, pero ningún job de `.github/workflows/ci.yml` los invoca:
   `npm test` es `node --test "tests/**/*.test.mjs"` (`package.json:15`) y solo ve los `.mjs`.
   Tampoco hay shellcheck: ningún script pasa por un analizador. Es el mismo verde falso que
   encontró el carril de `arriendos`.
2. **No existe el módulo de privacidad.** La app trata datos personales: `lib/domain.ts` declara
   `customers` con `name`, `contact`, `rut`, `email`, `phone`, `address` y `notes`;
   `quotes[].customerSnapshot` copia esos mismos campos; `quotes[].issuer` copia los del emisor
   (`name`, `rut`, `email`, `phone`, `address`); `quotes[].acceptance.receiver` es el nombre de
   quien acepta; `history` y `audit` registran quién hizo qué. No hay ninguna declaración de base
   legal por sistema (art. 12 de la Ley 21.719) ni el criterio con que el sistema encuentra a una
   persona. La búsqueda real está en `app/page.tsx:23` (`customerSnapshot.name + title + id`) y en
   `app/page.tsx:31` (`c.name.toLowerCase().includes(...)`): **no** hay búsqueda por RUT. En el
   ecosistema esto es `BuscadorDePersonas::comoSeBusca()`: **público y sin** la interfaz
   `DescribeComoSeBusca`, que no existe en ningún repo (no hay coincidencias de
   `DescribeComoSeBusca` en `~/Dev/personal/hefesto-laravel-shared` ni en
   `~/Dev/personal/hefesto-laravel-ui`). El vocabulario de base legal y de categorías de dato está
   en `~/Dev/personal/hefesto-laravel-shared/src/Privacidad/BaseLicitud.php`.
3. **El buscador no cumple las dos obligaciones de `BuscaTitulares`.** La interfaz municipal
   (`Muni\Shared\Privacidad\Contratos\BuscaTitulares`) dice textualmente: «Quien lo implemente
   tiene dos obligaciones que el módulo no puede imponer por código: exigir un mínimo de
   caracteres y acotar los resultados. Este buscador es la superficie por donde se puede ENUMERAR
   el padrón de un municipio.» Hoy `app/page.tsx:31` busca con un solo carácter y devuelve la
   lista entera; `app/page.tsx:23` idem. Ninguna de las dos obligaciones está implementada.
4. **La interfaz no lleva la marca Hefesto.** `app/globals.css` encadena tres paletas propias (la
   base verde, la «Identidad comercial: tinta azul y acentos cobre» que es la que gana, y las
   reglas de impresión) con hex sueltos: `#f7f7f4`, `#f6f7f9`, `#2f394d`, `#40577d`, `#334563`… El
   kit `hefesto-laravel-ui` publica los tokens de marca `--hf-*` en
   `~/Dev/personal/hefesto-laravel-ui/ds-bundle/.artifact/project/tokens.css`.
5. **Teclado y foco.** `app/page.tsx:34` pone `onClick` en un `<tr>` de la tabla de cobros sin
   `tabIndex` ni `onKeyDown` (la tabla de cotizaciones, `app/page.tsx:25`, sí los tiene). Ni el
   cajón de la propuesta (`<aside className="drawer quote-drawer">`) ni el formulario modal
   atrapan el foco ni se cierran con `Esc`: `app/page.tsx` no tiene ningún manejador de teclado.
   El `<aside>` del cajón tampoco declara `role="dialog"`.

Los paquetes `hefesto/laravel-acceso`, `hefesto/laravel-mfa`, `hefesto/laravel-shared`,
`hefesto/laravel-panel-base` y `hefesto/laravel-ui` **no son adoptables aquí**: este kit no tiene
PHP (es Next.js sobre Vinext, con Supabase y Drizzle, servido por `portable/server.mjs`), los
paquetes exigen `php ^8.4` y Filament 5, y **ninguno está publicado en Packagist** (404 en los
cinco). Lo trasladable a esta pila es el vocabulario de privacidad (`BaseLicitud`/`CategoriaDato`)
y los tokens de marca del `ds-bundle`.

## Patrones de diseño (Refactoring Guru)

**No.** Las cinco tareas son cambios de alcance acotado sobre un kit que ya tiene su forma: dos
reglas de CI (una puerta por herramienta), un registro declarativo de sistemas con sus bases
legales, una función pura de búsqueda con dos umbrales, una capa de tokens CSS (variables CSS
nativas) y un manejador de teclado en el componente. No hay jerarquía de clases que reorganizar,
ni una familia de objetos con el mismo tipo que unificar, ni un flujo de estados que encapsular:
son *datos declarados* más *comprobaciones*. Forzar un patrón (Strategy para las bases legales,
Adapter para los tokens, Observer para el teclado) añadiría indirección sin problema que resolver.

## Tarea 1: La CI corre la suite real completa (bats y shellcheck)

**Archivos**

- `.github/workflows/ci.yml` — modificar
- `package.json` — modificar (scripts nuevos)
- `tests/ci.test.mjs` — modificar (tres pruebas nuevas)
- `README.md` — modificar (la tabla de puertas)

**Qué cambiar**

1. `package.json`: dos scripts nuevos, después de `check:coolify`:
   - `"test:bats": "bats tests/backup_restore.bats"`
   - `"lint:shell": "shellcheck -S warning scripts/*.sh"`
   (La CI solo puede llamar scripts declarados: lo exige la prueba «la CI solo invoca scripts que
   el kit declara» de `tests/ci.test.mjs`.)
2. `.github/workflows/ci.yml`, en el job `suite`, después del paso «Suite de pruebas»:
   - paso «Ciclo de respaldo (bats)»: `npm install --global "bats@1.13.0"` (versión fijada, el
     patrón de `infra-contabo`), `bats --version` y `npm run test:bats`;
   - paso «Shellcheck de los scripts»: descargar
     `https://github.com/koalaman/shellcheck/releases/download/v0.11.0/shellcheck-v0.11.0.linux.x86_64.tar.xz`,
     verificar el SHA256 `8c3be12b05d5c177a04c29e3c78ce89ac86f1595681cab149b65b97c4e227198` con
     `sha256sum -c -`, extraer `shellcheck` a `/usr/local/bin` y correr `npm run lint:shell`.
   - Renombrar el job a «Suite, tipos, lint, bats, shellcheck y contrato de despliegue».
   Ningún paso pide permisos de escritura ni usa una acción sin SHA fijo.
3. `README.md`: la tabla de puertas pasa a `npm run test:bats` y `npm run lint:shell`.

**Test (rojo primero)** — `tests/ci.test.mjs`, tres pruebas al final:

```js
test('la CI corre el ciclo de respaldo con bats',()=>{
  assert.match(yaml,/bats/,'la CI debe instalar y correr bats');
  assert.match(yaml,/(npm run test:bats|tests\/backup_restore\.bats)/,'la CI debe correr la suite bats del kit');
});
test('la CI pasa los scripts por shellcheck',()=>{
  assert.match(yaml,/shellcheck/,'la CI debe correr shellcheck');
  assert.match(yaml,/npm run lint:shell/,'la CI debe correr el lint de shell');
});
test('las herramientas de la CI van fijadas: version y checksum',()=>{
  assert.match(yaml,/bats@[\d.]+/,'bats debe ir con la version fijada');
  assert.match(yaml,/SHA256:\s*[0-9a-f]{64}/,'shellcheck debe ir con su checksum');
});
```

**Comando de verificación**

- Rojo: `node --test tests/ci.test.mjs` → falla (las tres pruebas nuevas en rojo).
- Verde: `node --test tests/ci.test.mjs` → 0.
- Las dos puertas nuevas en local: `npm run test:bats` → 0 (6/6) y `npm run lint:shell` → 0.
- Suite completa: `npm test` → 0.

**Criterios de aceptación**

- `node --test tests/ci.test.mjs` sale 0 y las tres pruebas nuevas existen.
- `.github/workflows/ci.yml` menciona `bats` y `shellcheck`, con versión y checksum fijados.
- `npm run test:bats` sale 0 y `npm run lint:shell` sale 0.

## Tarea 2: Módulo de privacidad (Ley 21.719) con `comoSeBusca()` público

**Archivos**

- `lib/privacidad.ts` — nuevo
- `app/page.tsx` — modificar
- `docs/PRIVACIDAD.md` — nuevo
- `tests/privacidad.test.mjs` — nuevo
- `catalogo.yaml` — modificar (bloque `transformacion`)

**Qué cambiar**

`lib/privacidad.ts` (TypeScript, con el vocabulario de `hefesto/laravel-shared`):

- `BASES`: catálogo cerrado del art. 12 de la Ley 21.719 — `funcion_legal`, `consentimiento`,
  `contrato`, `obligacion_legal`, `interes_vital`, `interes_legitimo` — con su etiqueta y con
  `exigeNormaHabilitante(base)` (las dos bases que se apoyan en la ley obligan a decir en cuál).
- `CATEGORIAS`: catálogo cerrado de categorías de dato — `identificacion`, `contacto`, `salud`,
  `discapacidad`, `biometricos`, `perfil_biologico`, `origen_etnico`, `socioeconomico`,
  `vida_sexual`, `creencias`, `afiliacion`, `otro` — con `esSensible(categoria)` (todo menos
  `identificacion` y `contacto`).
- `SISTEMAS`: el registro de lo que el kit trata de verdad, cada sistema con `id`, `nombre`,
  `finalidad`, `base`, `categorias`, `campos` (los campos del modelo que guarda) y
  `normaHabilitante` cuando la base la exige: `clientes` (ficha de clientes), `cotizaciones`
  (propuesta comercial, su copia del cliente y la aceptación), `cobros` (cobros y devoluciones),
  `bitacora` (bitácora de administración) y `respaldo` (respaldo y exportación).
- `comoSeBusca(): string` — **función exportada y pública**, sin interfaz que la declare (no
  existe `DescribeComoSeBusca` en el ecosistema y no se crea aquí). Su texto tiene que ser
  cierto: el sistema busca por el **nombre del cliente**; **no** busca por RUT ni por correo, y
  el RUT solo aparece en la ficha del cliente.

`app/page.tsx`: en el campo de búsqueda de «Cotizaciones» (`app/page.tsx:30`) agregar
`aria-describedby="como-se-busca"` y debajo un `<small id="como-se-busca">` con `comoSeBusca()`; en
«Configuración» (`app/page.tsx:36`) agregar una sección «Privacidad y datos personales» que liste
los sistemas con su base legal (texto; ningún dato).

`docs/PRIVACIDAD.md`: la base legal por sistema, el criterio de búsqueda de personas y la
declaración de que el kit no exporta datos a terceros.

`catalogo.yaml`: en `transformacion`, cambiar `privacidad:` por el estado real.

**Test (rojo primero)** — `tests/privacidad.test.mjs`, nuevo:

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import {readFileSync} from 'node:fs';
import {SISTEMAS,comoSeBusca,BASES,CATEGORIAS} from '../lib/privacidad.ts';

test('cada campo de datos personales del modelo queda declarado en un sistema',()=>{
  const dominio=readFileSync(new URL('../lib/domain.ts',import.meta.url),'utf8');
  const cliente=(dominio.match(/customers:\[(\{[^}]*\}\})/s)||[,''])[1];
  const campos=[...cliente.matchAll(/([a-zA-Z]+):/g)].map(m=>m[1]).filter(c=>c!=='id');
  const declarados=new Set(SISTEMAS.flatMap(s=>s.campos));
  for(const campo of campos)
    assert.ok(declarados.has(campo),`el campo "${campo}" no esta declarado en ningun sistema de privacidad`);
});
test('las bases legales salen del catalogo cerrado del art. 12',()=>{
  for(const s of SISTEMAS){
    assert.ok(BASES.includes(s.base),`base invalida en ${s.id}`);
    if(s.base==='funcion_legal'||s.base==='obligacion_legal')
      assert.ok(s.normaHabilitante,`${s.id} se apoya en la ley y debe decir en cual`);
  }
});
test('las categorias de dato salen del catalogo cerrado',()=>{
  for(const s of SISTEMAS)for(const c of s.categorias)assert.ok(CATEGORIAS.includes(c),`categoria invalida: ${c}`);
});
test('comoSeBusca es publico, no vacio y dice la verdad',()=>{
  assert.equal(typeof comoSeBusca,'function');
  const texto=comoSeBusca();
  assert.ok(texto.length>20,'el texto de ayuda no puede estar vacio');
  assert.match(texto,/nombre del cliente/i);
  assert.match(texto,/no hay b[uú]squeda por RUT/i);
});
test('no existe la interfaz DescribeComoSeBusca en el kit',()=>{
  for(const f of ['lib/privacidad.ts','app/page.tsx','docs/PRIVACIDAD.md'])
    assert.equal(readFileSync(new URL('../'+f,import.meta.url),'utf8').includes('DescribeComoSeBusca'),false,f);
});
```

**Comando de verificación**

- Rojo: `node --test tests/privacidad.test.mjs` → falla (el módulo no existe).
- Verde: `node --test tests/privacidad.test.mjs` → 0.
- Suite completa: `npm test` → 0.

**Criterios de aceptación**

- `node --test tests/privacidad.test.mjs` sale 0.
- `lib/privacidad.ts` exporta `comoSeBusca` como función (no un método privado de una clase).
- Todo campo personal de `lib/domain.ts` aparece en el registro de sistemas.
- La sección de privacidad aparece en Configuración y el texto de búsqueda en «Cotizaciones».

## Tarea 3: El buscador cumple las dos obligaciones de `BuscaTitulares`

**Archivos**

- `lib/buscador.ts` — nuevo
- `app/page.tsx` — modificar
- `tests/buscador.test.mjs` — nuevo
- `docs/PRIVACIDAD.md` — modificar (la sección de búsqueda)

**Qué cambiar**

`lib/buscador.ts`, una función pura y testeable:

- `MINIMO_CARACTERES = 3` y `MAXIMO_RESULTADOS = 20`, las dos obligaciones de `BuscaTitulares`.
- `buscarTitulares<T>(titulares: T[], termino: string, campo: (t: T) => string)` devuelve
  `{resultados, total, truncado, suficiente, busqueda}`:
  - término vacío → `busqueda:false` y la lista completa: no se buscó nada, es la vista del
    propio libro del negocio, no un buscador;
  - término de 1 o 2 caracteres → `busqueda:true`, `suficiente:false`, `resultados:[]`: la
    búsqueda no se ejecuta y la interfaz dice por qué;
  - término de 3 caracteres o más → filtra por el campo (sin distinguir mayúsculas ni
    acentos) y devuelve **como máximo 20** resultados, con `total` = cuántos calzan y
    `truncado:true` cuando hay más de 20.
- Sin RUT: `campo` es el nombre del cliente; el RUT no entra en el índice de búsqueda.

`app/page.tsx`: las dos búsquedas (la de «Cotizaciones», `app/page.tsx:23` y `app/page.tsx:30`, y
la de «Clientes», `app/page.tsx:31`) pasan por `buscarTitulares`. La interfaz muestra el aviso
«Escriba al menos 3 caracteres para buscar» cuando el término es demasiado corto y «Se muestran
20 de N …» cuando el resultado está truncado, para que el tope sea visible y no silencioso.

`docs/PRIVACIDAD.md`: la sección «Cómo se encuentra a una persona» dice también el mínimo de
caracteres y el tope de resultados, y explica por qué la vista sin búsqueda no está acotada.

**Test (rojo primero)** — `tests/buscador.test.mjs`, nuevo:

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import {readFileSync} from 'node:fs';
import {buscarTitulares,MINIMO_CARACTERES,MAXIMO_RESULTADOS} from '../lib/buscador.ts';

const clientes=(n)=>Array.from({length:n},(_,i)=>({name:'Cliente '+String(i).padStart(2,'0')}));

test('el buscador exige un minimo de caracteres',()=>{
  assert.equal(MINIMO_CARACTERES,3);
  const r=buscarTitulares(clientes(30),'ab',c=>c.name);
  assert.equal(r.busqueda,true);
  assert.equal(r.suficiente,false);
  assert.deepEqual(r.resultados,[]);
});
test('el buscador acota los resultados a 20',()=>{
  assert.equal(MAXIMO_RESULTADOS,20);
  const r=buscarTitulares(clientes(30),'Cliente',c=>c.name);
  assert.equal(r.total,30);
  assert.equal(r.resultados.length,20);
  assert.equal(r.truncado,true);
});
test('sin termino no hay busqueda y se ve la lista completa',()=>{
  const r=buscarTitulares(clientes(30),'',c=>c.name);
  assert.equal(r.busqueda,false);
  assert.equal(r.resultados.length,30);
  assert.equal(r.truncado,false);
});
test('la busqueda no distingue acentos ni mayusculas',()=>{
  const r=buscarTitulares([{name:'Ñandú Ltda'},{name:'Ñandu Ltda'}],'nandu',c=>c.name);
  assert.equal(r.total,2);
});
test('el buscador no indexa el RUT',()=>{
  const fuente=readFileSync(new URL('../lib/buscador.ts',import.meta.url),'utf8');
  assert.equal(/rut/i.test(fuente),false,'el RUT no puede ser campo de busqueda');
});
test('la interfaz avisa del minimo y del tope',()=>{
  const tsx=readFileSync(new URL('../app/page.tsx',import.meta.url),'utf8');
  assert.match(tsx,/buscarTitulares/,'las busquedas deben pasar por el buscador con las dos obligaciones');
  assert.match(tsx,/MINIMO_CARACTERES|3 caracteres/,'la interfaz debe decir el minimo de caracteres');
  assert.match(tsx,/MAXIMO_RESULTADOS|20 de/,'la interfaz debe decir el tope de resultados');
});
```

**Comando de verificación**

- Rojo: `node --test tests/buscador.test.mjs` → falla (el módulo no existe).
- Verde: `node --test tests/buscador.test.mjs` → 0.
- Suite completa: `npm test` → 0.

**Criterios de aceptación**

- `node --test tests/buscador.test.mjs` sale 0.
- `lib/buscador.ts` no menciona `rut` en ninguna forma.
- `app/page.tsx` usa `buscarTitulares` en las dos búsquedas.

## Tarea 4: Interfaz con la marca Hefesto y las puertas de accesibilidad que faltan

**Archivos**

- `docs/marca-hefesto.json` — nuevo
- `app/globals.css` — modificar
- `app/page.tsx` — modificar
- `tests/marca.test.mjs` — nuevo
- `tests/teclado.test.mjs` — nuevo

**Qué cambiar**

1. **Tokens de marca.** `docs/marca-hefesto.json` guarda el contrato de tokens tomado de
   `hefesto-laravel-ui/ds-bundle/.artifact/project/tokens.css` (los pares `--hf-*` del tema claro,
   con la fuente). `app/globals.css` declara `:root{--hf-*:…}` con esos valores y mapea los roles
   del caparazón a ellos: fondo y texto del cuerpo, superficie, texto apagado, borde de campo,
   foco, acción principal y la placa de la marca. Las **dos** reglas `body` del archivo (la base y
   la de «Identidad comercial») tienen que salir del token, porque la segunda gana en la cascada.
   El acento propio del kit (la tinta azul y el cobre de la identidad comercial) se conserva en
   las superficies secundarias; la marca es el caparazón, el producto conserva su piel.
   Contraste medido de los tokens que se usan como texto: `--hf-text` 15,60:1, `--hf-muted`
   5,81:1 y `--hf-hint` 4,89:1 contra el peor fondo de la app (`#ffffff`); `--hf-field-border`
   3,73:1 contra `#ffffff` (WCAG 1.4.11) y `--hf-on-accent` sobre `--hf-accent` 5,06:1
   (WCAG 1.4.3).
2. **Teclado.** `app/page.tsx:34`: el `<tr>` de la tabla de cobros recibe `tabIndex={0}` y
   `onKeyDown` con Enter, como la tabla de cotizaciones (`app/page.tsx:25`);
   `app/globals.css` gana `tr:focus-visible{outline:2px solid var(--hf-focus);outline-offset:-2px}`
   para que el foco se vea en la fila.
3. **`Esc` cierra y el foco queda atrapado.** `app/page.tsx`: un `useEffect` (con `useRef`)
   que, mientras haya cajón o modal abiertos, mueve el foco al primer control focable del
   contenedor, atrapa el `Tab` dentro de él, cierra con `Esc` (`Sel('')` para el cajón, `M('')`
   para el modal) y devuelve el foco al elemento que lo tenía antes de abrir. El `<aside>` del
   cajón recibe `role="dialog"`, `aria-modal="true"` y `aria-label`.
4. **Tamaño de objetivo.** `tests/teclado.test.mjs` calcula, desde `app/globals.css`, el alto
   mínimo de los controles interactivos (`.icon`, `.textbutton`, `.primary`, `.secondary`,
   `.tabs button`, `.sidebar nav button`, `input,select,textarea`) a partir de `padding` y
   `font-size`, y exige ≥ 24 px.

**Test (rojo primero)**

`tests/marca.test.mjs`:

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import {readFileSync} from 'node:fs';
const css=readFileSync(new URL('../app/globals.css',import.meta.url),'utf8');
const contrato=JSON.parse(readFileSync(new URL('../docs/marca-hefesto.json',import.meta.url),'utf8'));

test('la hoja declara los tokens de marca de Hefesto',()=>{
  for(const [nombre,valor] of Object.entries(contrato.tokens))
    assert.match(css,new RegExp(`--${nombre}:\\s*${valor}`),`falta el token --${nombre}`);
});
test('el caparazon usa los tokens y no hex sueltos',()=>{
  assert.match(css,/body\{[^}]*background:var\(--hf-bg\)/,'el fondo del cuerpo debe salir del token');
  assert.match(css,/body\{[^}]*color:var\(--hf-text\)/,'el texto del cuerpo debe salir del token');
  assert.match(css,/focus-visible\{outline:2px solid var\(--hf-focus\)/,'el foco debe salir del token');
  assert.match(css,/\.primary\{[^}]*background:var\(--hf-accent\)/,'la accion principal debe salir del token');
});
```

`tests/teclado.test.mjs`:

```js
import test from 'node:test';
import assert from 'node:assert/strict';
import {readFileSync} from 'node:fs';
const tsx=readFileSync(new URL('../app/page.tsx',import.meta.url),'utf8');
const css=readFileSync(new URL('../app/globals.css',import.meta.url),'utf8');

// El `=>` de las funciones flecha se come el `>` del cierre de la etiqueta: sin
// este patron el recorrido de la etiqueta se corta en el primer `=>` y la
// prueba no ve lo que hay despues.
const etiquetaConClick=/<([a-z]+)\b(?:=>|[^>])*?onClick(?:=>|[^>])*?>/g;

test('ningun elemento con onClick fuera de button o a queda sin teclado',()=>{
  for(const m of tsx.matchAll(etiquetaConClick)){
    if(m[1]==='button'||m[1]==='a')continue;
    assert.match(m[0],/tabIndex=\{0\}/,`${m[1]} con onClick sin tabIndex`);
    assert.match(m[0],/onKeyDown/,`${m[1]} con onClick sin onKeyDown`);
  }
});
test('las filas que se abren con el teclado lo anuncian',()=>{
  const filas=[...tsx.matchAll(/<tr\b(?:=>|[^>])*?onClick(?:=>|[^>])*?>/g)].map(m=>m[0]);
  assert.ok(filas.length>0,'deberia haber al menos una fila que se abre');
  for(const fila of filas)assert.match(fila,/onKeyDown/,'una fila que se abre con Enter necesita onKeyDown');
});
test('el cajon y el modal se cierran con Esc y atrapan el foco',()=>{
  assert.match(tsx,/Escape/,'debe haber un manejador de la tecla Escape');
  assert.match(tsx,/role="dialog"/,'el cajon debe declararse como dialogo');
  assert.match(tsx,/aria-modal="true"/,'el cajon debe declarar el modo modal');
});
test('los controles interactivos alcanzan los 24 px de alto',()=>{
  const regla=sel=>{
    const m=css.match(new RegExp(`(?:^|[};])${sel.replace(/[.*+?^${}()|[\]\\]/g,'\\$&')}\\{([^}]*)\\}`));
    return m?m[1]:'';
  };
  const alto=sel=>{
    const d=regla(sel);
    if(!d)return Infinity;
    const fs=parseFloat((d.match(/font-size:([\d.]+)px/)||[,14])[1]);
    const pt=parseFloat((d.match(/padding:([\d.]+)px/)||[,0])[1]);
    const pb=parseFloat((d.match(/padding-bottom:([\d.]+)px/)||[,pt])[1]);
    return fs*1.2+pt+pb;
  };
  for(const sel of ['.icon','.textbutton','.primary','.secondary','.tabs button','.sidebar nav button','input,select,textarea']){
    const h=alto(sel);
    assert.ok(h>=24,`${sel} mide ${h.toFixed(1)} px y no llega a 24 px`);
  }
});
```

**Comando de verificación**

- Rojo: `node --test tests/marca.test.mjs tests/teclado.test.mjs` → falla.
- Verde: `node --test tests/marca.test.mjs tests/teclado.test.mjs` → 0.
- Contraste: `node --test tests/contraste.test.mjs` → 0 (el cambio de paleta no puede romper 1.4.3
  ni 1.4.11).
- Suite completa: `npm test` → 0.
- `npm run typecheck` → 0 y `npm run lint` → 0.

**Criterios de aceptación**

- Las pruebas nuevas pasan y el contraste sigue en verde.
- `docs/marca-hefesto.json` declara la fuente (kit `hefesto-laravel-ui`, bundle `ds-bundle`).
- Ningún `<tr>` con `onClick` queda sin `tabIndex` ni `onKeyDown`.
- El cajón se cierra con `Esc` y declara `role="dialog"`.

## Tarea 5: Despliegue — condición de la organización verificada y bloqueo documentado

**Archivos**

- `.github/workflows/desplegar.yml` — verificar (sin cambios previstos)
- `tests/despliegue.test.mjs` — verificar (sin cambios previstos)
- `catalogo.yaml` — modificar (bloque `transformacion`)
- `docs/DESPLIEGUE.md` — nuevo

**Qué cambiar**

El punto (d) del encargo —«despliegue con la condición de repo corregida a `Hefesto-spa/*`»— ya
está resuelto en `origin/main`: `.github/workflows/desplegar.yml` usa
`github.repository == 'Hefesto-spa/hefesto-cotizaciones-supabase-odoo'` en los dos jobs, y
`tests/despliegue.test.mjs:12` falla si vuelve la condición de la cuenta personal. **Esta tarea
no cambia el workflow**: lo verifica y lo deja escrito.

**Una sola fuente.** El repositorio vive en `catalogo.yaml` (`repositorio:`), que es lo que lee
el portal del ecosistema. La condición de los dos jobs del workflow tiene que salir de ahí, y
como GitHub no admite `env` en el `if` de un job (el contexto `env` no está disponible ahí), la
única forma honesta de tener una sola fuente es **fijarla con una prueba**: la condición del
workflow y el `repositorio` del catálogo tienen que ser el mismo string, y si divergen la
prueba falla. La duplicación queda escrita, pero no puede derivar.

`docs/DESPLIEGUE.md` (nuevo): cómo se despliega (el job `imagen` construye `portable/Dockerfile`
y la levanta con un healthcheck), por qué el job `coolify` está **apagado** (la GitHub App
`hefesto-coolify` no terminó su registro — sin `app_id` ni `installation_id` — y la organización
tiene desactivadas las deploy keys; además Coolify solo escucha en la VPN `10.77.0.1:8000` y
ningún runner de GitHub llega), y qué haría falta para encenderlo (`COOLIFY_DESPLIEGUE=true`,
`COOLIFY_URL`, `COOLIFY_APP_UUID`, el secreto `COOLIFY_TOKEN` y un runner con la etiqueta
`coolify`).

`catalogo.yaml`: en `transformacion`, dejar `despliegue:` con el estado real (condición de la
organización correcta, imagen verificada, Coolify apagado por el bloqueo documentado).

**Test (rojo primero)** — `tests/despliegue.test.mjs`, una prueba nueva:

```js
test('la condicion del despliegue sale de una sola fuente: el catalogo',()=>{
  const y=yaml();
  const condiciones=[...y.matchAll(/github\.repository == '([^']+)'/g)].map(m=>m[1]);
  assert.ok(condiciones.length>0,'el workflow debe condicionar por repositorio');
  const catalogo=readFileSync(new URL('../catalogo.yaml',import.meta.url),'utf8');
  const fuente=(catalogo.match(/^repositorio:\s*(.+)$/m)||[,''])[1].trim();
  assert.ok(fuente,'el catalogo debe declarar el repositorio');
  for(const c of new Set(condiciones))assert.equal(c,fuente,`la condicion "${c}" no sale del catalogo ("${fuente}")`);
});
```

Y en `tests/catalogo.test.mjs`:

```js
test('el catalogo declara el despliegue con la condicion de la organizacion',()=>{
  const catalogo=readFileSync(new URL('../catalogo.yaml',import.meta.url),'utf8');
  assert.match(catalogo,/Hefesto-spa\/hefesto-cotizaciones-supabase-odoo/,'el catalogo debe nombrar el repositorio de la organizacion');
  assert.match(catalogo,/coolify/i,'el catalogo debe decir el estado de Coolify');
});
```

**Comando de verificación**

- Rojo: `node --test tests/catalogo.test.mjs` → falla.
- Verde: `node --test tests/catalogo.test.mjs` → 0.
- Suite completa: `npm test` → 0.

**Criterios de aceptación**

- `node --test tests/despliegue.test.mjs tests/catalogo.test.mjs` sale 0.
- `docs/DESPLIEGUE.md` existe y nombra el bloqueo de Coolify.
- `.github/workflows/desplegar.yml` conserva la condición `Hefesto-spa/*` y el job `coolify`
  sigue apagado.

## Tarea 6: Guard de destino TLS aplicado y su puerta bloqueando

**Archivos**

- `scripts/tls_destino.sh` — nuevo (**copia byte a byte del guard canónico**, no una versión
  escrita aquí)
- `tests/tls_destino.bats` — nuevo (la puerta)
- `package.json` — modificar (`test:bats` corre todos los bats del kit)
- `docs/TLS.md` — nuevo

**Qué cambiar**

1. `scripts/tls_destino.sh` es el **guard canónico** aplicado byte a byte: se copia del que ya
   está en los kits donde se aplicó (`hefesto-boveda-vaultwarden-sqlite/scripts/tls_destino.sh`,
   sha256 `233cd373f5938fb28ddb72902d25473e84a2b1a2dfdf21e8d2b0ab770b05f219`, la versión que
   entregó el otro carril el 9-dic). **No se escribe una versión propia**: el guard canónico
   definitivo lo está rehaciendo ese mismo carril y se aplicará con su sha cuando se entregue
   (queda anotado en `docs/TLS.md`).
2. `tests/tls_destino.bats` es la **puerta**: declara `DB_DESTINO_SERVICIOS`, `PGHOST`,
   `PGSSLMODE` y `PGSSLROOTCERT` **literales** (nada de leer un `.env` ni de inventar valores en
   tiempo de ejecución: el objetivo es comprobar el guard, no una instalación) y comprueba que
   **la puerta BLOQUEA**, es decir, que el guard sale con **código distinto de cero**:
   - destino remoto con `sslmode=disable` → bloquea;
   - destino remoto con `sslmode=require` → bloquea (cifra pero no verifica la identidad);
   - destino remoto con `sslmode=verify-ca` → bloquea (verifica la cadena, no el nombre);
   - destino remoto con `sslmode=verify-full` y CA declarada → la **política** lo admite (la
     comprobación criptográfica del fichero de CA es de la forma completa, en el contenedor);
   - un servicio **declarado** en `DB_DESTINO_SERVICIOS` y el loopback → se admiten.
3. `package.json`: `"test:bats": "bats tests/*.bats"` (antes corría solo el archivo de respaldo),
   para que la puerta del guard entre en la CI con el mismo paso.
4. `docs/TLS.md`: el origen del guard y su sha, el criterio (destino local = loopback o servicio
   declarado; destino remoto = `verify-full` con CA dedicada), y **qué NO aplica a este kit**:
   este kit no habla libpq — su base es Supabase por la API REST sobre HTTPS, con verificación
   de servidor por el bundle del sistema, y `portable/storage.mjs` rechaza `SUPABASE_URL` que no
   sea `https:` (salvo loopback o `supabase-kong`/`kong`). No hay `PGHOST` que el guard pueda
   mirar en el compose, y por eso el guard entra como puerta de contrato y no encadenado al
   comprobador de Coolify.

**Test (rojo primero)** — `tests/tls_destino.bats`, nuevo. La primera prueba falla mientras no
exista `scripts/tls_destino.sh`:

```bats
#!/usr/bin/env bats
# La puerta del guard de destino TLS: el guard tiene que BLOQUEAR.
#
# Las cuatro variables se declaran LITERALES a proposito: nada de leer un .env
# ni de calcular valores en tiempo de ejecucion. Lo que se comprueba es el
# guard, no una instalacion.

setup(){
  kit="$(cd "$(dirname "${BATS_TEST_FILENAME}")/.." && pwd)"
  guard="${kit}/scripts/tls_destino.sh"
  # El destino declarado: una base remota de verdad, con su servicio local.
  PGHOST="db.ejemplo-remoto.cl"
  PGSSLMODE="disable"
  PGSSLROOTCERT="/run/supabase/ca.crt"
  DB_DESTINO_SERVICIOS="taller"
  export TLS_DESTINO_SERVICIOS="$DB_DESTINO_SERVICIOS"
}

@test "el guard canonico esta en el kit" {
  [ -f "$guard" ]
}

@test "la puerta BLOQUEA: destino remoto con TLS sin verificar" {
  run sh "$guard" "$PGHOST" "$PGSSLMODE" "$PGSSLROOTCERT" "$DB_DESTINO_SERVICIOS"
  [ "$status" -ne 0 ]
}

@test "la puerta BLOQUEA: require no se admite para un destino remoto" {
  run sh "$guard" "$PGHOST" "require" "$PGSSLROOTCERT" "$DB_DESTINO_SERVICIOS"
  [ "$status" -ne 0 ]
}

@test "la puerta BLOQUEA: verify-ca no se admite para un destino remoto" {
  run sh "$guard" "$PGHOST" "verify-ca" "$PGSSLROOTCERT" "$DB_DESTINO_SERVICIOS"
  [ "$status" -ne 0 ]
}

@test "la politica ADMITE: destino remoto con verify-full y CA declarada" {
  run sh "$guard" --politica "$PGHOST" "verify-full" "$DB_DESTINO_SERVICIOS" "$PGSSLROOTCERT"
  [ "$status" -eq 0 ]
}

@test "la puerta ADMITE: un servicio local declarado" {
  run sh "$guard" "taller" "disable" "" "$DB_DESTINO_SERVICIOS"
  [ "$status" -eq 0 ]
}

@test "la puerta ADMITE: el loopback" {
  run sh "$guard" "127.0.0.1" "disable" "" "$DB_DESTINO_SERVICIOS"
  [ "$status" -eq 0 ]
}
```

**Comando de verificación**

- Rojo: `bats tests/tls_destino.bats` → falla (el guard no está en el kit).
- Verde: `bats tests/tls_destino.bats` → 0 (7/7).
- `npm run test:bats` → 0 (las dos suites bats).
- Suite completa: `npm test` → 0.

**Criterios de aceptación**

- `bats tests/tls_destino.bats` sale 0 y la puerta demuestra que el guard bloquea (código ≠ 0).
- `scripts/tls_destino.sh` es byte a byte el guard canónico (sha256 comprobado).
- `npm run test:bats` corre los dos archivos bats.

## Fuera de alcance

- Push, pull request y merge: los hace el coordinador.
- El job `coolify` de `.github/workflows/desplegar.yml`: sigue apagado. Bloqueo documentado en
  `docs/DESPLIEGUE.md`: la GitHub App `hefesto-coolify` no terminó su registro (sin `app_id` ni
  `installation_id`) y la organización tiene desactivadas las deploy keys; además Coolify solo
  escucha en la VPN (10.77.0.1:8000) y ningún runner de GitHub llega. No se toca.
- La migración a Odoo (`docs/ODOO-MIGRACION.md`, `migration/`): ya está en `main` y no se toca.
- `hefesto/laravel-acceso`, `hefesto/laravel-mfa`, `hefesto/laravel-shared`,
  `hefesto/laravel-panel-base` y `hefesto/laravel-ui`: no son instalables aquí (este kit no tiene
  PHP) y no están publicados en Packagist (404). Lo que se traslada es su vocabulario y sus
  tokens, como dejan escritas las tareas 2 y 4.
- Modo oscuro: la app nunca lo tuvo y los tokens oscuros del kit no alcanzan 4,5:1 en todos los
  pares (`--hf-ok-fg` da 2,95:1 sobre `#0b0f14`). Adoptarlo exigiría rehacer la hoja entera; queda
  anotado como deuda, no como tarea de este plan.
- La pantalla de acceso del servidor portable (`portable/server.mjs`): ya está medida por
  `tests/contraste.test.mjs` y no cambia en este plan.
- La landing pública, la consola Inertia y el panel Filament: este kit es una app de una sola
  página con su propio servidor portable.
- El **guard canónico definitivo** de destino TLS: lo está rehaciendo otro carril. Aquí se aplica
  la versión que ya está en los kits (`sha256 d87d5bfd…`); cuando el canónico se entregue hay que
  reaplicarlo byte a byte y volver a correr `npm run test:bats`. Queda anotado en `docs/TLS.md`.
- El encadenamiento del guard al comprobador de Coolify (`scripts/coolify-check.sh`): este kit no
  habla libpq (su base es Supabase por la API REST sobre HTTPS), así que no hay `PGHOST` que el
  guard pueda leer en el compose. Encadenarlo ahí sería un verde falso: el guard no miraría nada.

## Verificación final

- `npm test` · `npm run typecheck` · `npm run lint` · `npm run build:portable` ·
  `npm run check:coolify` · `npm run test:bats` · `npm run lint:shell` — todos en 0.
- Los **tres escáneres** en 0: `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`
  y `gitleaks detect --source . --redact --no-banner` sobre el repo y su historial.
- **Verificación visual en vivo** con Playwright contra el servidor portable: la marca Hefesto
  aplicada, el texto de privacidad visible en el buscador, `Enter` que abre la propuesta y `Esc`
  que la cierra, el anillo de foco visible, y el contraste en claro y oscuro medido por píxel.
  Las capturas quedan en `~/Dev/reports/personal/capturas/`.

PLAN_LISTO
