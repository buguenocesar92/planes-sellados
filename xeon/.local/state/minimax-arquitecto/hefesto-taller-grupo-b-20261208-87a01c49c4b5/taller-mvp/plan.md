# Transformación total a Hefesto — hefesto-taller-v2.1-supabase-odoo (Grupo B)

Rama: `feature/minimax-transformacion-grupo-b-taller-20261208` (desde `origin/main`
`3715f69`). Worktree: `/home/cesar/ai-worktrees/hefesto-taller-grupo-b-20261208`.
Sin push, PR ni merge: solo commits locales por tarea.

> **PLAN PROVISIONAL.** Ninguna otra casa de la cadena tiene cuota (Claude, Copilot,
> Codex, Gemini y DeepSeek no responden), así que este plan lo redactó y revisó el
> constructor MiniMax con su propio criterio y quedó **provisional**: ninguna revisión de
> otra casa lo respalda todavía. Se sella con `ARQ_CRITICA_PLAN=0` y el porqué queda
> escrito aquí.

## Datos de cliente: no

## Diagnóstico

El kit es una app propia (Grupo B) de Hefesto: Next.js/React 19 + Node 22 + TypeScript,
con Supabase o SQLite, `portable/` para la distribución Docker y un módulo Odoo de CSV.
No es Laravel: los cinco paquetes compartidos que pide el plan general
(`hefesto/laravel-acceso`, `laravel-mfa`, `laravel-shared`, `laravel-panel-base`,
`laravel-ui`) **dan 404 en Packagist** (verificado: `repo.packagist.org/p2/hefesto/
laravel-{acceso,mfa,shared,panel-base,ui}.json` → 404 en los cinco) y solo existen como
repos locales bajo `~/Dev/personal/`. No son adoptables tal cual; lo trasladable de esa
pila son dos cosas, y son las que este plan trabaja:

1. **El vocabulario de privacidad** de `hefesto/laravel-shared` (catálogos cerrados de base
   de licitud y de categoría de dato del art. 12 de la Ley 21.719, y el contrato
   `BuscaTitulares` con sus dos obligaciones: mínimo de caracteres y cota de resultados),
   replicados en TypeScript para que el kit declare lo mismo que el resto del ecosistema.
2. **Los tokens de marca** de `hefesto/laravel-ui` (`ds-bundle/.artifact/project/tokens.css`,
   los `--hf-*`), para que el caparazón de la app sea el de Hefesto.

Qué había hoy, con archivo:línea (estado de partida, `origin/main`):

- **Privacidad: nada declarado.** `lib/workshop-v1.ts:16` siembra clientes con `name`,
  `email`, `phone`, `rut` y `notes`; `:21` y `:22` los escriben; `:24` agenda citas con
  `customer` (nombre de persona) y `technician`; `lib/workshop.ts:14` guarda proveedores con
  `name`, `rut`, `email`, `phone` y `notes`; `:33` escribe la bitácora (`audit` con `actor`
  y `detail`); `:18`-`:19` caja, `:20` gastos, `:21` garantías. No había ninguna declaración
  de base legal ni criterio de búsqueda: `catalogo.yaml:38` decía que la búsqueda ocurre en
  el navegador y que no había contrato que implementar.
- **La búsqueda real no incluía el RUT.** `app/page.tsx:25` filtraba órdenes por `[o.id,
  o.device, customer(o).name, o.technician]`; `app/page.tsx:37` filtraba clientes por
  `c.name + ' ' + c.email`; el RUT solo se mostraba en la ficha (`app/page.tsx:65`). Por eso
  `comoSeBusca()` podía decir la verdad y decir que **no hay búsqueda por RUT**.
- **CI: verde falso.** `.github/workflows/ci.yml` corría `npm test`, que es `node --test
  "tests/**/*.test.mjs"` (`package.json:14`): solo ve los `.mjs`. `tests/backup_restore.bats`
  (6 pruebas del ciclo de respaldo) no lo ejecutaba **ningún** job, y ningún script de
  `scripts/` pasaba por shellcheck, aunque `README.md:76` los declaraba como puerta de
  calidad.
- **Despliegue: la condición ya estaba correcta.** `.github/workflows/desplegar.yml:42` y
  `:100` pedían `github.repository == 'Hefesto-spa/hefesto-taller-v2.1-supabase-odoo'`, y el
  remoto del repo es `git@github.com:Hefesto-spa/hefesto-taller-v2.1-supabase-odoo.git`
  (comprobado contra GitHub: `origin/main` = `3715f69` = `main` de GitHub). Lo que faltaba
  era que la condición no pudiera quedarse atrás: estaba escrita a mano y en otro sitio del
  catálogo, y nada fallaba si una de las dos se desfasaba.
- **El job `coolify` estaba apagado y es correcto que lo esté.** `desplegar.yml:100` exige
  `vars.COOLIFY_DESPLIEGUE == 'true'` y `runs-on: [self-hosted, coolify]`;
  `.github/actionlint.yaml:2` dice que ese runner no existe. La razón de la organización
  (GitHub App `hefesto-coolify` sin registrar y deploy keys desactivadas) solo vivía en
  `catalogo.yaml:22`, no en el workflow.
- **Interfaz: paleta propia, sin la marca Hefesto.** `app/globals.css:2` declaraba `--bg:
  #f6f7f9`, `--ink: #202b3c`, `--muted: #67707f`, `--border: #e9ecf0`, `--orange: #c44611`,
  `--navy: #172538`, `--green: #269b77` y encadenaba hex sueltos en cada regla; no había ni
  un token `--hf-*`. El contraste ya estaba medido (`tests/contraste.test.mjs`, 1.4.3 y
  1.4.11), pero el teclado tenía huecos: `app/page.tsx:40` (tabla de pagos) abría la orden
  con `<tr onClick>` sin `tabIndex` ni `onKeyDown` (la tabla de órdenes sí los tenía), el
  cajón y el formulario cerraban solo con clic (sin `Esc`), y los botones de texto
  (`.text-button`, `.help-box button`) medían 12 px de alto real, por debajo de los 24 px que
  pide WCAG 2.5.8.

## Patrones de diseño (Refactoring Guru)

**No.** El trabajo es de adopción (vocabulario de privacidad, tokens de marca), de cierre de
puertas de calidad y de documentación: no hay jerarquía nueva, ni se introduce abstracción
repetida, ni se cambia un algoritmo. Los cinco cambios son un módulo de datos declarativo,
una hoja de estilo, un workflow, dos pantallas y un catálogo; encajar un patrón aquí sería
ceremonia sin problema que resolver.

## Tarea 1: el módulo de privacidad (base legal por sistema y cómo se busca a una persona)

**Archivos:** crear `lib/privacidad.ts`, `docs/PRIVACIDAD.md`, `tests/privacidad.test.mjs`;
modificar `app/page.tsx`, `app/globals.css`.

**Qué cambia:** `lib/privacidad.ts` replica el vocabulario de `hefesto/laravel-shared`: los
catálogos cerrados `BASES` (art. 12) y `CATEGORIAS`, `esSensible()` y
`exigeNormaHabilitante()`, y diez sistemas (`clientes`, `proveedores`, `ordenes`, `agenda`,
`equipo`, `cobros_caja`, `garantias`, `taller`, `bitacora`, `respaldo`) con su base legal y
sus categorías. `comoSeBusca()` es **una función pública, sin interfaz**: no hay contrato
`DescribeComoSeBusca` en este kit ni en el ecosistema (la municipal 1.24 no tiene esa clase)
y el kit no depende de ningún paquete de panel. En la interfaz, las dos pantallas de
búsqueda muestran el texto como ayuda (`aria-describedby="como-se-busca"`) y Configuración
lista las bases legales por sistema.

**Test (completo), `tests/privacidad.test.mjs`:** nueve pruebas — todo campo personal del
modelo queda declarado en un sistema (vocabulario de claves personales contra los campos
declarados, en las dos fuentes del modelo); ningún campo declarado se ha perdido del modelo;
las bases salen del catálogo cerrado del art. 12; las categorías salen del catálogo
cerrado; cada sistema declara su finalidad; `comoSeBusca()` es público, no vacío y dice la
verdad; no existe la interfaz `DescribeComoSeBusca`; la búsqueda real no filtra por RUT; y
la pantalla de búsqueda y la de configuración muestran la declaración.

**Verificación:** `bash $S/verificar.sh taller-mvp 1 --rojo 'node --test tests/privacidad.test.mjs'`
(rojo: el módulo todavía no existe) y después sin `--rojo` (verde: 9 pruebas).
**Criterios:** `lib/privacidad.ts` exporta `SISTEMAS`, `comoSeBusca`, `BASES` y `CATEGORIAS`;
`docs/PRIVACIDAD.md` declara los diez sistemas; las dos pantallas enlazan el texto con
`aria-describedby`; Configuración lista las bases; ninguna búsqueda filtra por RUT.

## Tarea 2: la CI corre la suite real (bats y shellcheck)

**Archivos:** modificar `.github/workflows/ci.yml`, `package.json`, `tests/ci.test.mjs`,
`README.md`.

**Qué cambia:** en `.github/workflows/ci.yml`, después del paso `Suite de pruebas`, dos pasos
nuevos: el ciclo de respaldo con `npm install --global "bats@1.13.0"` (versión fijada: una
etiqueta movible puede cambiar el binario entre una corrida y otra) y el shellcheck con
`SHELLCHECK_VERSION: 0.11.0` y su `SHA256` (shellcheck no publica sumas en su release).
En `package.json`, dos scripts más: `"test:bats": "bats tests/backup_restore.bats"` y
`"lint:shell": "shellcheck -S warning scripts/*.sh"`. En `tests/ci.test.mjs`, tres pruebas
nuevas: que la CI corre bats, que la CI corre shellcheck y que las herramientas van
fijadas (versión de bats y checksum de shellcheck). En `README.md`, la tabla de puertas de
calidad pasa a nombrar los dos scripts que la CI corre en cada push.

**Test (completo), el bloque agregado a `tests/ci.test.mjs`:**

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

**Verificación:** `bash $S/verificar.sh taller-mvp 2 --rojo 'node --test tests/ci.test.mjs'` y
después `'node --test tests/ci.test.mjs && npm run test:bats && npm run lint:shell'`.
**Criterios:** la CI ejecuta la suite `.mjs`, la suite `bats` y el lint de shell; bats con
versión fijada y shellcheck con checksum; `permissions: contents: read` intacto y todas las
acciones con SHA de 40 caracteres.

## Tarea 3: la marca Hefesto y el teclado cerrado (WCAG 2.2 AA)

**Archivos:** modificar `app/globals.css`, `app/page.tsx`; crear `docs/marca-hefesto.json`,
`tests/marca.test.mjs`, `tests/teclado.test.mjs`.

**Qué cambia:** `app/globals.css:2` declara el juego de tokens del kit
(`hefesto-laravel-ui/ds-bundle/.artifact/project/tokens.css`) en `:root` y el caparazón sale
de ahí: `body{background:var(--hf-bg);color:var(--hf-text)}`, bordes `var(--hf-border)`,
campos `var(--hf-field-border)`, foco `outline:3px solid var(--hf-focus)`, `.primary
{background:var(--hf-accent)}` con hover `var(--hf-accent-strong)` y la placa de la marca
`.brand-icon{background:var(--hf-brand-dark);color:var(--hf-logo-plate)}`. El acento propio
del taller (el naranja de la barra de la sección activa y el punto de notificación) se
conserva. `docs/marca-hefesto.json` es el contrato de esos tokens y `tests/marca.test.mjs`
falla si la hoja se aparta de él. Teclado: la tabla de pagos recibe `tabIndex={0}` y
`onKeyDown` para Enter, `tr:focus-visible` trae anillo de foco visible, el cajón y el
formulario cierran con `Esc`, y `.text-button` y `.help-box button` crecen a los 24 px de
WCAG 2.5.8.

**Test (completo), `tests/marca.test.mjs`:** cuatro pruebas — la hoja declara los tokens de
marca de Hefesto (valor por valor contra el contrato); el caparazón usa los tokens y no hex
sueltos; los bordes y los textos secundarios salen del token y no queda ninguna variable
propia sin token de marca; el contrato viene del kit `hefesto-laravel-ui` (ds-bundle, tema
light).

**Test (completo), `tests/teclado.test.mjs`:** cinco pruebas — las filas que se abren con el
clic se abren con el teclado (`tabIndex`, `onKeyDown` y `Enter`); el anillo de foco de la
fila es visible; ningún elemento con `onClick` fuera de `button`, `a` y `tr` es una acción
(solo quedan el fondo que cierra y los que frenan la propagación, con su alternativa de
teclado); el panel que se abre se cierra con el teclado (`Escape` y botón de cierre con
nombre accesible); y los controles interactivos alcanzan los 24 px de alto (`.icon`,
`.text-button`, `.help-box button`, `.primary`, `.secondary`, `.tabs button`, `.nav`,
`.segmented button`, `select`, `input`, `textarea`, `.client-order`, `.kanban-card`,
`.customer-card`), medidos con las reglas de la hoja expandidas por coma.

**Verificación:** `bash $S/verificar.sh taller-mvp 3 --rojo 'node --test tests/marca.test.mjs
tests/teclado.test.mjs'` y después sin `--rojo`, más `'node --test tests/contraste.test.mjs'`
(el contraste ya medido no puede bajar de 4,5:1 ni de 3:1).
**Criterios:** los tokens `--hf-*` del kit están declarados y son los que usa el caparazón;
las filas que se abren con el clic se abren con Enter y tienen foco visible; ningún control
interactivo baja de 24 px; el contraste sigue en 4,5:1 y 3:1.

## Tarea 4: el despliegue, con una sola fuente y el estado real

**Archivos:** modificar `tests/despliegue.test.mjs`, `catalogo.yaml`.

**Qué cambia:** la condición de repo de `desplegar.yml:42` y `:100` **ya** nombra
`Hefesto-spa/hefesto-taller-v2.1-supabase-odoo`; lo que se agrega es que no pueda quedar
atrás: el test compara la condición del workflow con el campo `repositorio` de
`catalogo.yaml` (una sola fuente). En `catalogo.yaml`, el bloque `transformacion` registra el
estado real: la condición verde y apuntando a la organización, la suite verde con bats y
shellcheck, la marca Hefesto verde, la privacidad verde y el job `coolify` **apagado** con el
motivo (GitHub App sin registrar, deploy keys desactivadas, Coolify solo en la VPN).

**Test (completo), el bloque agregado a `tests/despliegue.test.mjs`:**

```js
test('la condicion del despliegue sale de la misma fuente que el catalogo',()=>{
  const y=yaml();
  const catalogo=readFileSync(new URL('../catalogo.yaml',import.meta.url),'utf8');
  const repositorio=(catalogo.match(/^repositorio:\s*(.+)$/m)||[])[1];
  assert.ok(repositorio,'el catalogo debe declarar el repositorio');
  const condiciones=[...y.matchAll(/github\.repository == '([^']+)'/g)].map(m=>m[1]);
  assert.ok(condiciones.length>0,'el workflow debe comparar el repositorio');
  for(const c of condiciones)
    assert.equal(c,repositorio.trim(),`la condicion "${c}" no coincide con el catalogo ("${repositorio.trim()}")`);
});
test('el catalogo registra el estado real del despliegue',()=>{
  const catalogo=readFileSync(new URL('../catalogo.yaml',import.meta.url),'utf8');
  const bloque=(catalogo.match(/^transformacion:\n((?:  .*\n)+)/m)||[])[1]||'';
  assert.match(bloque,/^  despliegue:/m,'el catalogo debe registrar el estado del despliegue');
  assert.match(bloque,/coolify/i,'el estado del despliegue debe nombrar el job coolify');
  assert.match(bloque,/apagado/i,'el job coolify esta apagado y el catalogo debe decirlo');
});
```

**Verificación:** `bash $S/verificar.sh taller-mvp 4 --rojo 'node --test tests/despliegue.test.mjs'`
y después `'node --test tests/despliegue.test.mjs tests/catalogo.test.mjs'`.
**Criterios:** la condición del workflow y la del catálogo no pueden divergir; el catálogo
declara el estado real del job apagado y no promete URL pública (`url: null`).

## Tarea 5: el buscador cumple las dos obligaciones del contrato compartido

**Archivos:** modificar `lib/privacidad.ts`, `app/page.tsx`, `tests/privacidad.test.mjs`,
`tests/catalogo.test.mjs`, `catalogo.yaml`, `README.md`, `docs/PRIVACIDAD.md`,
`.github/workflows/desplegar.yml`.

**Qué cambia:** el contrato `BuscaTitulares` de `hefesto/laravel-shared` le deja al que
implementa dos obligaciones que el módulo no puede imponer por código: **exigir un mínimo de
caracteres y acotar los resultados**, porque el buscador es la superficie por donde se puede
enumerar el padrón. `lib/privacidad.ts` declara `MINIMO_BUSQUEDA = 3`, `TOPE_BUSQUEDA = 20`,
`busquedaActiva()` y `acota()`, y `comoSeBusca()` lo dice en el texto de ayuda. Las tres
pantallas de búsqueda (`app/page.tsx:25`, `:37`, `:38`) exigen el mínimo y la ficha de
clientes y la tabla de órdenes quedan acotadas. Además, el workflow de despliegue nombra las
dos razones de la organización que dejan el job de Coolify apagado, el catálogo registra que
los cinco paquetes `hefesto/*` no son instalables, el README dice dónde vive la declaración
de privacidad, y una prueba nueva impide que el kit declare dependencias de PHP (ni
`composer.json`).

**Test (completo), el bloque agregado a `tests/privacidad.test.mjs`:**

```js
test('el buscador exige un minimo de caracteres y acota los resultados',()=>{
  assert.ok(MINIMO_BUSQUEDA>=3,`el minimo es ${MINIMO_BUSQUEDA} y debe ser al menos 3`);
  assert.ok(TOPE_BUSQUEDA>0&&TOPE_BUSQUEDA<=50,`el tope es ${TOPE_BUSQUEDA} y debe estar acotado`);
  assert.equal(busquedaActiva('ab'),false,'con dos caracteres no se busca');
  assert.equal(busquedaActiva('abc'),true,'con tres caracteres si se busca');
  assert.equal(busquedaActiva('  ab  '),false,'los espacios no cuentan como caracteres');
  assert.equal(acota([1,2,3]).length,3,'la cota no altera lo que cabe');
  assert.equal(acota(Array.from({length:50},(_,i)=>i)).length,TOPE_BUSQUEDA,'la cota recorta lo que sobra');
});
test('las pantallas usan el minimo y la cota del buscador',()=>{
  const tsx=readFileSync(new URL('../app/page.tsx',import.meta.url),'utf8');
  assert.match(tsx,/busquedaActiva\(search\)/,'los buscadores deben exigir el minimo de caracteres');
  assert.match(tsx,/acota\(lista\)/,'los resultados deben quedar acotados');
  assert.match(tsx,/limita\(/,'las pantallas deben pasar sus resultados por la cota');
});
```

**Test (completo), el bloque agregado a `tests/catalogo.test.mjs`:**

```js
test('el kit no declara los paquetes compartidos de Hefesto como dependencia',()=>{
  const pkg=JSON.parse(readFileSync(new URL('../package.json',import.meta.url),'utf8'));
  const deps={...(pkg.dependencies||{}),...(pkg.devDependencies||{})};
  for(const nombre of Object.keys(deps))assert.equal(/hefesto[/-]laravel/i.test(nombre),false,`dependencia no permitida: ${nombre}`);
  assert.equal(existsSync(new URL('../composer.json',import.meta.url)),false,'un kit de Node no declara composer.json');
});
```

**Verificación:** `bash $S/verificar.sh taller-mvp 5 --rojo 'node --test tests/privacidad.test.mjs'`
y después `'node --test tests/privacidad.test.mjs tests/catalogo.test.mjs tests/despliegue.test.mjs'`.
**Criterios:** el buscador exige tres caracteres y devuelve a lo veinte resultados; las tres
pantallas lo usan; el catálogo y el workflow nombran las razones del apagado; el kit no
declara dependencias de PHP.

## Verificación final

Con las cinco tareas en verde, la verificación de cierre corre la suite completa del kit y
los dos escáneres estáticos sobre el diff:

```
bash $S/verificar.sh taller-mvp final 'npm test && npm run typecheck && npm run lint && npm run test:bats && npm run lint:shell && npm run build:portable && npm run check:coolify'
bash $S/verificar.sh taller-mvp final 'red-team-fuzzer .'
bash $S/verificar.sh taller-mvp final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: los tres comandos con código 0 (la suite completa en verde, las seis
pruebas de bats, shellcheck sin avisos y el contrato de Coolify); los dos escáneres con 0
hallazgos. Los escáneres no prueban ausencia de vulnerabilidades: prueban que el diff no
tiene los patrones que ellos buscan.

## Fuera de alcance

- **No se publica nada**: sin push, sin PR, sin merge, sin tag. La rama queda local.
- **No se arregla el job `coolify`**: no se registra la GitHub App, no se reactivan las deploy
  keys de la organización, no se enciende el runner con la etiqueta `coolify` ni se levanta
  `vars.COOLIFY_DESPLIEGUE`. Se documenta el bloqueo, que es lo que el plan general pide.
- **No se ejecuta Docker**: el job `imagen` construye y arranca la imagen en GitHub; aquí no
  se verifica la imagen y el plan no lo dice. El estado de despliegue que se reporta es el de
  la configuración, no el de un contenedor sano.
- **No se adoptan los paquetes `hefesto/laravel-*`**: dan 404 en Packagist y, además, este kit
  no es Laravel. No se crea `composer.json` ni estructura PHP, y no se inventa un proveedor
  de identidad: `acceso_hefesto` queda **pendiente** en el catálogo, con el motivo.
- **No se cambia el modelo de datos ni la API**: `lib/workshop-v1.ts`, `lib/workshop.ts`,
  `lib/transfer.ts`, `app/api/workshop/route.ts` y `docs/API.md` quedan como están. La
  privacidad **declara** lo que ya se guarda; no cambia lo que se guarda.
- **No se toca el módulo Odoo**, ni `migration/`, ni `supabase/`, ni `portable/`.
- **No se reescribe la hoja de estilo**: se remapan las variables del caparazón y se ajustan
  los tamaños de objetivo; las demás reglas (los colores de series y estados) se quedan.
- **Tema oscuro**: el ds-bundle trae preset oscuro, pero el kit no tiene tema oscuro; copiarlo
  dejaría dos paletas mezcladas. Solo se adopta el preset light.
- **Trampa de foco completa** dentro del cajón y del formulario: esta tarea cierra la fila,
  el `Esc` y el anillo de foco, pero no rota el foco entre elementos (eso pide E2E y el kit
  no declara `playwright` ni `axe-core`; `tests/ci.test.mjs` lo prohíbe).

PLAN_LISTO
