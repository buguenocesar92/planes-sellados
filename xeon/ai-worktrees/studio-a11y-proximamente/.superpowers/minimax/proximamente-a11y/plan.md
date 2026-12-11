# Plan: «Próximamente» enfocable y diálogos con foco correcto (WCAG 2.2 AA) — hefesto-studio-docker

Rama `bugfix/claude-proximamente-a11y` desde `origin/main` da66b27 (worktree
`~/ai-worktrees/studio-a11y-proximamente`). Sitio estático de hefesto-studio.cl: Cloudflare Pages publica `main`;
`dist/` está versionado. El workflow `.github/workflows/docker.yml` (job `validate`) corre `npm ci`, `npm run check`,
`npm run build` (regenera `dist/` desde la fuente), `npm test` (vitest + `scripts/test-*.cjs` contra ese `dist/`
recién construido), los tests de `portable/` y `docker build`. No despliega.

Restricción de César (2-dic): en el Xeon NO se corre Playwright, E2E, `npm run build`, `npm test` completo, `npm ci`
ni docker. En local solo tests puntuales de jsdom (`node scripts/test-<x>.cjs`, ~3 s cada uno). La evidencia completa
es el CI del PR (verificación final, la registra el arquitecto).

## Reglas de aislamiento (obligatorias)

- Prohibido docker/podman/compose, inspeccionar contenedores o procesos ajenos, leer `.env`, entornos o credenciales.
- Prohibido `npm ci`, `npm install`, `npm run build`, `npm test`, `npx playwright`, `astro`: el worktree no tiene
  `node_modules` y NO se instala. jsdom se toma por `NODE_PATH=/home/cesar/ai-worktrees/studio-portal-seo/node_modules`
  (mismo `package-lock.json`, verificado con `diff`, jsdom 26.1.0). Si esa ruta no existe: `bloqueo.md` y parar.
- Prohibido editar a mano `verificacion.txt` (es de solo anexar) o anteponer texto a una marca.
  Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Prohibido definir `CARGA_MAX*` y usar `nice`/`ionice`.
- Prohibido `git push`, `gh`, `revisar`/`confirmar`, `rebase`, `reset --hard`, `push --force` y commitear
  `.superpowers/`. Commits locales con `git commit --only -- <rutas>`, mensaje en español con el porqué, sin
  Co-Authored-By ni atribución a IA.
- Prohibido cambiar los tests de aceptación (`.superpowers/minimax/proximamente-a11y/aceptacion/*.cjs`) o sus copias
  en `scripts/` para que pasen, y tocar `tests/fixtures/portada-original.json` o `scripts/test-unified.cjs`.
- Prohibido tocar la sección `#kraftdo`, `kraftdo-feature.*`, `content/kraftdo.json` y `scripts/build-kraftdo.py`.
- Si algo es imposible: `.superpowers/minimax/proximamente-a11y/bloqueo.md` y parar.

## Diagnóstico (verificado leyendo el código en da66b27)

Cómo se genera `dist/index.html`: `src/pages/index.astro:13-14,38-54` inserta tal cual (`set:html`) los fragmentos HTML
de `src/data/studio-fragments.json` (claves `head_inner` línea 2, `header_html` línea 3, `sections` línea 4,
`after_main` línea 20). Es decir, la **fuente** de la portada (botones, CSS inline y scripts de diálogos) es ese JSON,
y `npm run build` la vuelca a `dist/index.html`. El patrón del repo para la portada es **editar a mano las dos copias
con el mismo cambio, sin build local** (commits 887df5a, 0811364, 6467d69: tocan `src/data/studio-fragments.json` y
`dist/index.html` a la vez). El JSON se reescribe byte a byte idéntico con
`json.dumps(d, ensure_ascii=False, indent=2)` sin salto final (verificado: round-trip exacto). En CI el build vuelve a
generar `dist/` desde el JSON, así que si solo se edita `dist/` el CI prueba el código viejo.

**1. «Próximamente» — ya cumple; la premisa «hoy `<button disabled>`» está desactualizada.** El commit 887df5a
(PR previo) ya los dejó como `<button type="button" class="… portal-soon" aria-disabled="true"
aria-label="Portal de clientes: próximamente">Próximamente</button>` sin `disabled`:
- escritorio: `dist/index.html:128` (dentro de `nav.desktop-nav`); fuente `src/data/studio-fragments.json:3` (`header_html`).
- móvil: `dist/index.html:132` (dentro de `nav#mobile-nav`); fuente `src/data/studio-fragments.json:3`.
- No tienen manejador de clic ni están en un `<form>`: activarlos (clic/Enter/Espacio) no hace nada.
- CSS `dist/index.html:59` `.portal-soon{background:transparent;border:0;min-height:42px;cursor:default}` (no baja
  color ni opacidad); foco visible global `dist/index.html:22` `:focus-visible{outline:3px solid var(--accent);
  outline-offset:5px}`; ninguna regla `outline:none|0` en el CSS inline ni en `dist/*.css`. Contraste del anillo:
  oscuro `#ff744b` sobre `#101110` = 7,08:1; claro `#b74322` sobre `#fff` = 5,47:1 (≥ 3:1).
- `scripts/test-portada-proximamente.cjs:24-34` ya prueba `aria-disabled` y que el clic no abre diálogos, pero NO
  prueba la ausencia de `disabled`, el foco, Enter/Espacio, la navegación ni el contraste del foco → Tarea 1 solo
  agrega la prueba guardiana (sin cambio de código). Su rojo se demuestra con un mutante (`disabled` en vez de
  `aria-disabled`).

**2. Diálogos.** Los 5 se abren con `showModal()` (modal nativo: el resto queda inerte, eso da la trampa de foco y
Esc), ningún script usa `show()` ni el atributo `open`, y nadie cancela `cancel` ni bloquea Esc (el único `keydown`
global de Esc, `dist/index.html:484`, solo cierra el menú móvil; el de `:638` es del panel del asistente):
- `#inquiry-dialog`: `dist/index.html:491-495` (`[data-inquiry]` → `opener=button; closeMenu(); dialog.showModal()`;
  `close` → `opener?.focus()`); también `dist/index.html:652` (`[data-integration]`, `opener=b`) y
  `prepareRequest` en `dist/index.html:581`.
- `#project-dialog`, `#config-dialog`, `#client-dialog`: `dist/index.html:573-575` (`open(id,from)` guarda el botón en
  `openings` y hace `showModal()`; `close` → `openings.get(id)?.focus()`).
- `#booking-dialog`: `dist/index.html:690-692` (`#project-try` del concepto agenda → `booking.showModal()`).

Fallas reales de devolución de foco (WCAG 2.4.3), reproducidas con el test de la Tarea 2 (3 de 12 casos en rojo):
- **B1** `dist/index.html:581`: `prepareRequest` fija `opener=document.querySelector('.configure-open')` siempre.
  Desde un concepto («Solicitar», `#project-request`, `:582`) el foco vuelve a «Forjar mi proyecto», no a la tarjeta
  del concepto que el usuario abrió. En navegador real también ocurre: el `close` explícito pisa la restauración
  nativa.
- **B2** `dist/index.html:692`: `#booking-dialog` no tiene manejador `close`; depende de la restauración nativa (no
  garantizada por el código y no comprobable). El botón que lo abrió (`#project-try`) queda dentro de un diálogo
  cerrado; el destino correcto es la tarjeta `.project-open[data-project="agenda"]`.
- **B3** `dist/index.html:492,495`: desde «Conversemos» de `nav#mobile-nav`, `closeMenu()` oculta el menú
  (`display:none`) y al cerrar el foco va a un botón oculto: el foco se pierde. Debe ir a `#menu-toggle`.
- Restricción: `scripts/test-unified.cjs:8` fija por SHA-256 el texto de `hefesto-interface`
  (`tests/fixtures/portada-original.json`); solo `hefesto-enhancements`, `hefesto-assistant` y `hefesto-bilingual`
  admiten cambios. Por eso B3 se corrige con un manejador nuevo en `hefesto-enhancements` (que comparte las
  variables globales `dialog`, `opener`, `menuButton`, `mobileNav` de `hefesto-interface`), sin tocar `hefesto-interface`.
  Verificado: con los 4 cambios no falta ningún hash de la fixture.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: son cuatro reemplazos de una línea en scripts inline existentes (un parámetro opcional y dos
manejadores `close`), siguiendo el mecanismo que el código ya usa (`openings`/`opener`); una abstracción nueva
(p. ej. un Mediator para los diálogos) obligaría a reescribir scripts fijados por la fixture.

## Tarea 1: guardiana de «Próximamente» (sin cambio de código)

Test de aceptación: `scripts/test-proximamente-a11y.cjs`, copia byte a byte de
`.superpowers/minimax/proximamente-a11y/aceptacion/test-proximamente-a11y.cjs`
(sha256 `b231a1c707cf533390f79923b2251c8fa7be31e7aed709da63b82883e591e438`). Contenido:

```js
// «Próximamente» (WCAG 2.2 AA): enfocable con Tab, anunciado como deshabilitado (aria-disabled, sin disabled),
// inerte al activarse (clic, Enter, Espacio) y con foco visible de contraste >= 3:1 en ambos temas.
const fs=require('fs'),path=require('path'),assert=require('assert/strict'),{JSDOM,VirtualConsole}=require('jsdom');
const raiz=path.resolve(__dirname,'..');
const archivo=process.env.PORTADA?path.resolve(process.env.PORTADA):path.join(raiz,'dist/index.html');
const html=fs.readFileSync(archivo,'utf8');
const errores=[],vc=new VirtualConsole();
vc.on('jsdomError',e=>errores.push(String((e&&e.message)||e)));
const dom=new JSDOM(html,{url:'https://example.test/',runScripts:'dangerously',pretendToBeVisual:true,virtualConsole:vc,beforeParse(w){
  w.matchMedia=()=>({matches:true,addEventListener(){},removeEventListener(){},addListener(){},removeListener(){}});
  w.IntersectionObserver=class{observe(){}unobserve(){}disconnect(){}};
  w.ResizeObserver=class{observe(){}unobserve(){}disconnect(){}};
  w.HTMLDialogElement.prototype.showModal=function(){this.open=true;};
  w.HTMLDialogElement.prototype.show=function(){this.open=true;};
  w.HTMLDialogElement.prototype.close=function(){this.open=false;this.dispatchEvent(new w.Event('close'));};
  w.HTMLCanvasElement.prototype.getContext=()=>null;
  w.scrollTo=()=>{};w.Element.prototype.scrollIntoView=function(){};
}});
const w=dom.window,d=w.document;
assert.deepEqual(errores,[],'errores al cargar la portada');
const abiertos=()=>[...d.querySelectorAll('dialog')].filter(x=>x.open).map(x=>x.id);

const pronto=[...d.querySelectorAll('.portal-soon')];
assert.equal(pronto.length,2,'dos botones Próximamente');
assert.ok(d.querySelector('.desktop-nav .portal-soon'),'Próximamente en la nav de escritorio');
assert.ok(d.querySelector('#mobile-nav .portal-soon'),'Próximamente en nav#mobile-nav');
for(const b of pronto){
  const donde=b.closest('#mobile-nav')?'móvil':'escritorio';
  assert.equal(b.tagName,'BUTTON',donde);assert.equal(b.getAttribute('type'),'button',donde);
  assert.equal(b.hasAttribute('disabled'),false,donde+': sin atributo disabled (si no, no recibe foco con Tab)');
  assert.equal(b.getAttribute('aria-disabled'),'true',donde+': se anuncia como deshabilitado');
  assert.equal(b.tabIndex,0,donde+': en el orden de tabulación');
  assert.equal(b.closest('a,[inert],[aria-hidden="true"]'),null,donde+': no queda oculto ni dentro de un enlace');
  assert.equal(b.form,null,donde+': fuera de un formulario (no envía nada)');
  assert.match(b.getAttribute('aria-label')||'',/próximamente/i,donde+': el nombre accesible contiene el texto visible');
  b.focus();assert.equal(d.activeElement,b,donde+': recibe foco');
  const antes=w.location.href;
  for(const key of ['Enter',' ']){
    const abajo=new w.KeyboardEvent('keydown',{key,bubbles:true,cancelable:true});b.dispatchEvent(abajo);
    b.dispatchEvent(new w.KeyboardEvent('keyup',{key,bubbles:true,cancelable:true}));
    b.click(); // en un <button> nativo, Enter y Espacio disparan click
    assert.equal(w.location.href,antes,donde+': «'+key+'» no navega');
    assert.deepEqual(abiertos(),[],donde+': «'+key+'» no abre ningún diálogo');
  }
}

// Foco visible: anillo global con el acento y ninguna regla que lo quite.
const linkeadas=[...d.querySelectorAll('link[rel="stylesheet"]')].map(l=>l.getAttribute('href').split('?')[0]).filter(h=>!/^https?:/.test(h));
const css=[...d.querySelectorAll('style')].map(s=>s.textContent).join('\n')+'\n'+linkeadas.map(h=>fs.readFileSync(path.join(raiz,'dist',h),'utf8')).join('\n');
assert.match(css,/:focus-visible\{outline:3px solid var\(--accent\)/,'anillo :focus-visible de 3px con el acento');
assert.doesNotMatch(css,/outline\s*:\s*(none|0)\b/,'ninguna regla quita el contorno de foco');
// Contraste del anillo contra el fondo (WCAG 1.4.11 y 2.4.13 orientativo): >= 3:1 en oscuro y en claro.
function lum(hex){let h=hex.replace('#','');if(h.length===3)h=[...h].map(c=>c+c).join('');const c=[0,2,4].map(i=>parseInt(h.slice(i,i+2),16)/255).map(x=>x<=0.04045?x/12.92:((x+0.055)/1.055)**2.4);return 0.2126*c[0]+0.7152*c[1]+0.0722*c[2];}
function contraste(a,b){const[x,y]=[lum(a),lum(b)].sort((m,n)=>n-m);return (x+0.05)/(y+0.05);}
function tokens(selector){const reglas=[...css.matchAll(new RegExp(selector.replace(/[[\]]/g,'\\$&')+'\\{([^}]*--accent:[^}]*)\\}','g'))];assert.ok(reglas.length,'tokens de '+selector);const r=reglas.at(-1)[1];const v=n=>(r.match(new RegExp('--'+n+':\\s*(#(?:[0-9a-fA-F]{6}|[0-9a-fA-F]{3}))(?![0-9a-fA-F])'))||[])[1];return {accent:v('accent'),bg:v('bg')};}
for(const [tema,sel] of [['oscuro',':root'],['claro','[data-theme=light]']]){
  const t=tokens(sel);assert.ok(t.accent&&t.bg,'acento y fondo hex en tema '+tema);
  assert.ok(contraste(t.accent,t.bg)>=3,'contraste del foco en tema '+tema+': '+contraste(t.accent,t.bg).toFixed(2));
}
w.close();
console.log('PASS: Próximamente enfocable, aria-disabled sin disabled, inerte con clic/Enter/Espacio y foco visible >= 3:1.');
```

Pasos:
1. `cp .superpowers/minimax/proximamente-a11y/aceptacion/test-proximamente-a11y.cjs scripts/` y comprobar el sha256.
2. Rojo con mutante (el código actual ya cumple, así que el rojo demuestra que la guardiana detecta la regresión a
   `disabled`; el mutante vive en `.superpowers/`, no se commitea). Debe fallar en «escritorio: sin atributo disabled»:
   `bash $S/verificar.sh proximamente-a11y 1 --rojo 'sed "s/ aria-disabled=\"true\" aria-label=\"Portal/ disabled aria-label=\"Portal/g" dist/index.html > .superpowers/minimax/proximamente-a11y/mutante-disabled.html && PORTADA=.superpowers/minimax/proximamente-a11y/mutante-disabled.html NODE_PATH=/home/cesar/ai-worktrees/studio-portal-seo/node_modules node scripts/test-proximamente-a11y.cjs'`
3. `package.json`: en los scripts `test:dom` y `test`, inmediatamente después de
   `node scripts/test-portada-proximamente.cjs` insertar ` && node scripts/test-proximamente-a11y.cjs` (nada más;
   la Tarea 2 agrega el suyo detrás).
4. Verdes (con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`):
   - `bash $S/verificar.sh proximamente-a11y 1 'NODE_PATH=/home/cesar/ai-worktrees/studio-portal-seo/node_modules node scripts/test-proximamente-a11y.cjs'`
   - `bash $S/verificar.sh proximamente-a11y 1 'NODE_PATH=/home/cesar/ai-worktrees/studio-portal-seo/node_modules node scripts/test-portada-proximamente.cjs'`
   - `bash $S/verificar.sh proximamente-a11y 1 'node -e "const s=require(\"./package.json\").scripts;for(const k of [\"test\",\"test:dom\"])if(!s[k].includes(\"node scripts/test-portada-proximamente.cjs && node scripts/test-proximamente-a11y.cjs\"))process.exit(1)"'`
5. Commit: `git commit --only -- scripts/test-proximamente-a11y.cjs package.json` con
   «test(portada): guardiana de accesibilidad de «Próximamente»» y en el cuerpo el porqué (el botón ya usa
   aria-disabled desde 887df5a; la prueba impide volver a disabled, que lo saca del Tab, y cubre teclado y foco visible).

## Tarea 2: los diálogos devuelven el foco al botón que los abrió

Test de aceptación: `scripts/test-dialogos-a11y.cjs`, copia byte a byte de
`.superpowers/minimax/proximamente-a11y/aceptacion/test-dialogos-a11y.cjs`
(sha256 `573d4e00f965895f9af2b9c4b4fbb9e599e5d8b7a70652b395fc00302ea703d9`). Contenido:

```js
// Diálogos de la portada (WCAG 2.2 AA, 2.4.3 y 2.1.2): se abren con showModal() (el navegador vuelve inerte el resto:
// trampa de foco nativa), el foco entra, Esc no está bloqueado y al cerrar el foco vuelve al botón que lo abrió.
// El stub de showModal imita al navegador moviendo el foco al primer control del diálogo; la prueba en un navegador
// real la hace el arquitecto en vivo.
const fs=require('fs'),path=require('path'),assert=require('assert/strict'),{test,after,afterEach}=require('node:test'),{JSDOM,VirtualConsole}=require('jsdom');
const raiz=path.resolve(__dirname,'..');
const archivo=process.env.PORTADA?path.resolve(process.env.PORTADA):path.join(raiz,'dist/index.html');
const html=fs.readFileSync(archivo,'utf8');
const modales=[];let usosShow=0;
const errores=[],vc=new VirtualConsole();
vc.on('jsdomError',e=>errores.push(String((e&&e.message)||e)));
const dom=new JSDOM(html,{url:'https://example.test/',runScripts:'dangerously',pretendToBeVisual:true,virtualConsole:vc,beforeParse(w){
  w.matchMedia=()=>({matches:true,addEventListener(){},removeEventListener(){},addListener(){},removeListener(){}});
  w.IntersectionObserver=class{observe(){}unobserve(){}disconnect(){}};
  w.ResizeObserver=class{observe(){}unobserve(){}disconnect(){}};
  w.HTMLDialogElement.prototype.showModal=function(){this.open=true;modales.push(this.id);const primero=this.querySelector('button:not([disabled]),[href],input:not([disabled]),select:not([disabled]),textarea:not([disabled]),[tabindex]:not([tabindex="-1"])');(primero||this).focus();};
  w.HTMLDialogElement.prototype.show=function(){usosShow++;this.open=true;};
  w.HTMLDialogElement.prototype.close=function(){this.open=false;this.dispatchEvent(new w.Event('close'));};
  w.HTMLCanvasElement.prototype.getContext=()=>null;
  w.scrollTo=()=>{};w.Element.prototype.scrollIntoView=function(){};
}});
const w=dom.window,d=w.document,$=s=>d.querySelector(s);
after(()=>w.close());
// Aislamiento entre casos: un fallo no deja un diálogo abierto que arrastre a los siguientes.
afterEach(()=>{for(const x of d.querySelectorAll('dialog'))if(x.open)x.close();d.getElementById('mobile-nav').classList.remove('open');});
const IDS=['booking-dialog','inquiry-dialog','project-dialog','config-dialog','client-dialog'];
const abiertos=()=>[...d.querySelectorAll('dialog')].filter(x=>x.open).map(x=>x.id);

function abrir(boton,id){
  assert.ok(boton,'existe el botón que abre '+id);
  assert.deepEqual(abiertos(),[],'ningún diálogo abierto antes de abrir '+id);
  boton.focus();
  const antes=modales.length;
  boton.click();
  return verificarAbierto(id,antes);
}
function verificarAbierto(id,antes){
  const dlg=d.getElementById(id);
  assert.equal(dlg.open,true,id+' abierto');
  assert.ok(modales.slice(antes).includes(id),id+' se abre con showModal() (modal: trampa de foco nativa)');
  assert.ok(dlg.contains(d.activeElement),'el foco entra a '+id);
  return dlg;
}
function cerrarConEsc(dlg){
  const tecla=new w.KeyboardEvent('keydown',{key:'Escape',bubbles:true,cancelable:true});
  d.activeElement.dispatchEvent(tecla);
  assert.equal(tecla.defaultPrevented,false,'nadie bloquea Esc en '+dlg.id);
  const cancelar=new w.Event('cancel',{cancelable:true});
  dlg.dispatchEvent(cancelar);
  assert.equal(cancelar.defaultPrevented,false,'nadie cancela el cierre por Esc de '+dlg.id);
  dlg.close(); // lo que hace el navegador tras un cancel no bloqueado
  assert.equal(dlg.open,false,dlg.id+' cerrado');
}

test('la portada carga sin errores y los cinco diálogos existen con un control enfocable',()=>{
  assert.deepEqual(errores,[],'errores al cargar la portada');
  for(const id of IDS){
    const dlg=d.getElementById(id);
    assert.equal(dlg?.tagName,'DIALOG',id);
    assert.ok(dlg.querySelector('button'),id+' tiene al menos un botón (cerrar)');
  }
});

test('ningún script abre un diálogo sin modal (show() o atributo open)',()=>{
  const propios=[...d.querySelectorAll('script[id^="hefesto-"]')].map(s=>s.textContent).join('\n');
  assert.doesNotMatch(propios,/\.show\(\)|setAttribute\(\s*['"]open['"]|\.open\s*=\s*(true|!0)/);
  assert.ok(!IDS.some(id=>d.getElementById(id).hasAttribute('open')),'ningún diálogo nace abierto');
});

test('inquiry-dialog desde el botón del encabezado: vuelve al botón',()=>{
  const boton=$('.header-cta[data-inquiry]');
  cerrarConEsc(abrir(boton,'inquiry-dialog'));
  assert.equal(d.activeElement,boton);
});

test('project-dialog desde su tarjeta: vuelve a la tarjeta',()=>{
  const boton=$('.project-open[data-project="pos"]');
  cerrarConEsc(abrir(boton,'project-dialog'));
  assert.equal(d.activeElement,boton);
});

test('config-dialog desde «Forjar mi proyecto»: vuelve al botón',()=>{
  const boton=$('.configure-open');
  cerrarConEsc(abrir(boton,'config-dialog'));
  assert.equal(d.activeElement,boton);
});

test('inquiry-dialog desde el configurador: vuelve a «Forjar mi proyecto»',()=>{
  const boton=$('.configure-open');
  abrir(boton,'config-dialog');
  const antes=modales.length;
  d.getElementById('config-form').dispatchEvent(new w.Event('submit',{bubbles:true,cancelable:true}));
  assert.equal(d.getElementById('config-dialog').open,false,'config-dialog se cierra');
  cerrarConEsc(verificarAbierto('inquiry-dialog',antes));
  assert.equal(d.activeElement,boton);
});

test('client-dialog desde el concepto portal: vuelve a la tarjeta',()=>{
  const boton=$('.project-open[data-project="portal"]');
  abrir(boton,'project-dialog');
  const antes=modales.length;
  d.getElementById('project-try').click();
  assert.equal(d.getElementById('project-dialog').open,false,'project-dialog se cierra');
  cerrarConEsc(verificarAbierto('client-dialog',antes));
  assert.equal(d.activeElement,boton);
});

test('inquiry-dialog desde «Conversemos» del menú móvil: vuelve al botón del menú (el original queda oculto)',()=>{
  const menu=d.getElementById('menu-toggle');
  menu.click();
  assert.ok(d.getElementById('mobile-nav').classList.contains('open'),'menú móvil abierto');
  const boton=$('#mobile-nav [data-inquiry]');
  const dlg=abrir(boton,'inquiry-dialog');
  assert.equal(d.getElementById('mobile-nav').classList.contains('open'),false,'abrir el diálogo cierra el menú');
  cerrarConEsc(dlg);
  assert.equal(d.activeElement,menu,'el foco no puede volver a un botón dentro del menú cerrado');
});

test('inquiry-dialog desde «Solicitar» de un concepto: vuelve a la tarjeta del concepto',()=>{
  const boton=$('.project-open[data-project="pos"]');
  abrir(boton,'project-dialog');
  const antes=modales.length;
  d.getElementById('project-request').click();
  assert.equal(d.getElementById('project-dialog').open,false,'project-dialog se cierra');
  cerrarConEsc(verificarAbierto('inquiry-dialog',antes));
  assert.equal(d.activeElement,boton,'vuelve a la tarjeta, no a «Forjar mi proyecto»');
});

test('booking-dialog desde el concepto agenda: vuelve a la tarjeta',()=>{
  const boton=$('.project-open[data-project="agenda"]');
  abrir(boton,'project-dialog');
  const antes=modales.length;
  d.getElementById('project-try').click();
  assert.equal(d.getElementById('project-dialog').open,false,'project-dialog se cierra');
  cerrarConEsc(verificarAbierto('booking-dialog',antes));
  assert.equal(d.activeElement,boton);
});

test('ningún diálogo se abrió con show()',()=>{
  assert.equal(usosShow,0);
  assert.deepEqual(abiertos(),[]);
});

test('la fuente (src/data/studio-fragments.json) y dist/index.html llevan los mismos scripts de diálogos',()=>{
  if(process.env.PORTADA)return; // con una portada alternativa no hay fuente que comparar
  const fuente=JSDOM.fragment(JSON.parse(fs.readFileSync(path.join(raiz,'src/data/studio-fragments.json'),'utf8')).after_main);
  for(const id of ['hefesto-interface','hefesto-enhancements','hefesto-bilingual']){
    assert.equal(fuente.getElementById(id)?.textContent,d.getElementById(id)?.textContent,'script '+id+' igual en fuente y dist');
  }
});
```

Pasos:
1. `cp .superpowers/minimax/proximamente-a11y/aceptacion/test-dialogos-a11y.cjs scripts/` y comprobar el sha256.
2. Rojo con el código actual (comprobado por el arquitecto: 9 ok, 3 fallan — casos «Conversemos» del menú móvil (B3),
   «Solicitar» de un concepto (B1) y booking (B2); la salida debe mostrar esos tres `not ok` y ningún otro):
   `bash $S/verificar.sh proximamente-a11y 2 --rojo 'NODE_PATH=/home/cesar/ai-worktrees/studio-portal-seo/node_modules node scripts/test-dialogos-a11y.cjs'`
3. Implementación mínima: aplicar los 4 reemplazos, idénticos en `dist/index.html` y en
   `src/data/studio-fragments.json` (`after_main`), con el script del plan (cada texto viejo debe aparecer exactamente
   una vez; si no, aborta sin escribir nada útil — en ese caso `bloqueo.md`):
   `python3 .superpowers/minimax/proximamente-a11y/aceptacion/aplicar.py .`
   (sha256 `0844e140f851e6dad27ab4af0feffba8bcad2923020f502da0486922674534b9`). Los reemplazos, para el revisor:
   - B3 (en `hefesto-enhancements`, `dist/index.html:581`): `function prepareRequest(interest,brief){` →
     `dialog.addEventListener('close',()=>{if(opener?.closest('#mobile-nav')&&!mobileNav.classList.contains('open'))menuButton.focus();});function prepareRequest(interest,brief,from){`
     (se registra después del `close` de `hefesto-interface`, así que corre último y gana).
   - B1 (`:581`): `opener=document.querySelector('.configure-open');dialog.showModal();}` →
     `opener=from||document.querySelector('.configure-open');dialog.showModal();}`
   - B1 (`:582`): `+activeProject.scope.join('\n'));});` → `+activeProject.scope.join('\n'),openings.get('project-dialog'));});`
   - B2 (`hefesto-bilingual`, `:692`): tras `document.getElementById('booking-close').addEventListener('click',()=>booking.close());`
     agregar `booking.addEventListener('close',()=>document.querySelector('.project-open[data-project=agenda]')?.focus());`
   No tocar `hefesto-interface` (fijado por SHA-256 en la fixture) ni ninguna otra parte del JSON o de `dist/`.
4. `package.json`: en `test:dom` y `test`, inmediatamente después de `node scripts/test-proximamente-a11y.cjs`
   insertar ` && node scripts/test-dialogos-a11y.cjs`.
5. Verdes (todos deben salir 0):
   - `bash $S/verificar.sh proximamente-a11y 2 'NODE_PATH=/home/cesar/ai-worktrees/studio-portal-seo/node_modules node scripts/test-dialogos-a11y.cjs'`
   - `bash $S/verificar.sh proximamente-a11y 2 'NODE_PATH=/home/cesar/ai-worktrees/studio-portal-seo/node_modules node scripts/test-proximamente-a11y.cjs'`
   - `bash $S/verificar.sh proximamente-a11y 2 'NODE_PATH=/home/cesar/ai-worktrees/studio-portal-seo/node_modules node scripts/test-portada-proximamente.cjs'`
   - `bash $S/verificar.sh proximamente-a11y 2 'NODE_PATH=/home/cesar/ai-worktrees/studio-portal-seo/node_modules node scripts/test-unified.cjs'`
   - `bash $S/verificar.sh proximamente-a11y 2 'python3 -c "import json;p=\"src/data/studio-fragments.json\";r=open(p,encoding=\"utf-8\").read();assert json.dumps(json.loads(r),ensure_ascii=False,indent=2)==r"'`
   - `bash $S/verificar.sh proximamente-a11y 2 'node -e "const s=require(\"./package.json\").scripts;for(const k of [\"test\",\"test:dom\"])if(!s[k].includes(\"node scripts/test-proximamente-a11y.cjs && node scripts/test-dialogos-a11y.cjs\"))process.exit(1)"'`
   - `bash $S/verificar.sh proximamente-a11y 2 'test -z "$(git status --porcelain -- dist src public tests | grep -v -e "^ M dist/index.html$" -e "^ M src/data/studio-fragments.json$")"'`
     (antes del commit: solo esos dos archivos modificados en `dist src public tests`).
6. Commit: `git commit --only -- scripts/test-dialogos-a11y.cjs package.json dist/index.html src/data/studio-fragments.json`
   con «fix(portada): los diálogos devuelven el foco al botón que los abrió» y en el cuerpo el porqué (WCAG 2.4.3:
   desde «Solicitar» volvía a «Forjar mi proyecto», la agenda dependía de la restauración nativa y desde el menú
   móvil el foco caía en un botón oculto; fuente y dist editadas igual, como en 887df5a, sin build local).

## Verificación final

Locales (las registra el constructor al terminar la Tarea 2, cada una debe salir 0):
- `bash $S/verificar.sh proximamente-a11y final 'red-team-fuzzer .'`
- `bash $S/verificar.sh proximamente-a11y final 'universal-pattern-detector --with-semgrep .'`

Remota (la registra el arquitecto tras `git push` y abrir el PR número P; el constructor NO hace push):
`verificar.sh proximamente-a11y final 'gh pr checks P -R buguenocesar92/hefesto-studio-docker --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-studio-docker --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-studio-docker --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'`
El job `validate` corre `npm run build` (regenera `dist/` desde el JSON) y `npm test` (incluye los dos tests nuevos
contra el `dist/` reconstruido): es la prueba de que la fuente quedó corregida, no solo la copia versionada.

## Fuera de alcance

- La sección `#kraftdo` y todo lo de kraftdo (salvo nueva orden de César).
- Comprobación en navegador real (Tab/Shift+Tab dentro de cada modal, foco inicial, Esc, foco de vuelta, anillo de
  foco de «Próximamente» en claro/oscuro, escritorio y móvil, lector de pantalla): la hace el arquitecto en vivo
  después, fuera del Xeon. jsdom no implementa `inert` ni la restauración nativa de foco: el test fija que se use
  `showModal()` y que el código devuelva el foco de forma explícita.
- Playwright/E2E, `npm run build`, `npm test` completo, `npm ci` y docker en el Xeon (van en el CI del PR).
- Cambiar el diseño visual de «Próximamente» o los textos; traducir `aria-label` al inglés; reescribir
  `hefesto-interface`, la fixture `tests/fixtures/portada-original.json` o `scripts/test-unified.cjs`.
- El foco inicial dentro de cada diálogo (hoy el primer botón, «Cerrar», es lo que elige el navegador): no se cambia.
- Deriva de `dist/rubros`, `dist/soluciones` u otros archivos que un build generaría: no se commitea.

PLAN_LISTO
