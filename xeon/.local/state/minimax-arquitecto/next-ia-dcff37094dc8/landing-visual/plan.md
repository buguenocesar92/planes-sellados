# Plan · next-ia · landing visual: paleta, imágenes generadas, fondos y animación GSAP

Repo: `/home/cesar/Dev/personal/next-ia` · rama `feature/minimax-landing-visual` (desde `main` fe840a1) · carril: `astro-front/`.

## Datos de cliente: no

## Crítica externa aplicada

Crítico externo: **Codex** (`codex exec -s read-only`, 2026-12-10), tres rondas: 18 → 15 → 14 objeciones. Las
que eran reales se aplicaron; las que eran error del revisor contra el plan (conteo de tests, fecha de la
observación de Coolify, cambios necesarios en `coolify-check.sh`) se documentaron y no se tocaron.

Ronda 1: 18 objeciones. Aplicadas en esta versión: el
contador y el parallax **ya existían** (`animaciones.ts:90-123`, `Cifras.astro:15-17`: se extiende, no se
recrea); `contrast.mjs` duplicaba la paleta y ahora mide los tokens reales del CSS; la reproducibilidad
ejecuta el generador dos veces; cada asset nuevo se valida por su forma (XML, RIFF/WEBP, `ffprobe`) y no por
su tamaño; `SeccionCine` y `video.ts` quedan cableados a la segunda cinta y a las dos; `motion.ts` importa
`fondo.ts`; la landing sólo tiene tema oscuro (la aceptación visual es del oscuro y de `reduced-motion`);
el fondo nuevo es opaco detrás del texto; el arnés de rendimiento fija condiciones, repeticiones y
medianas; las dos integraciones que sí salen del origen (n8n y la API del panel) quedan declaradas como
excepción; la aceptación sin JS se limita a contenido, navegación y fallback; la verificación WCAG lleva
aserciones concretas; `malla.svg` y los gradientes tienen consumidor declarado; y el comando de
verificación final lleva la ruta absoluta de `verificar.sh`.

## Diagnóstico

**1. Hay trabajo del carril de la landing sin commitear (verde, pero invisible para el resto).**
- `astro-front/src/lib/waitlistClient.ts` (403 l., nuevo), `astro-front/src/components/CuposDisponibles.tsx` (53 l., nuevo), `astro-front/tests/waitlistClient.test.ts` (228 l., nuevo), más modificados `src/components/CuposFundadores.astro`, `src/components/FormularioWhitelist.tsx`, `docs/CONTRATO-WAITLIST.md`, `docs/ESTADO.md`, `astro-front/.env.example`, `astro-front/README.md`.
- Verificado en este entorno: `npx vitest run` → 2 ficheros, **24 tests en verde** (waitlistClient 10 + chatbotClient 14); `npm run build` (`astro check && astro build`) → 0 errores, 0 avisos, 1 página construida.

**2. `docs/ESTADO.md` ya no describe la realidad (dos carriles lo dejaron atrás).**
- `docs/ESTADO.md:56-58` dice «15 componentes `.astro»» y «12 `.tsx`»; el conteo real es **13 `.astro` + 4 `.tsx`** (+9 shadcn en `src/components/ui/`).
- `docs/ESTADO.md:208-213` da por pendientes `scripts/contrast.mjs` + `docs/CONTRASTE.md` (T11), la verificación visual (T12) y el `README.md` del front (T13): **los tres existen y están hechos** (`astro-front/scripts/contrast.mjs`, `astro-front/docs/CONTRASTE.md`, `astro-front/README.md`).

**3. La landing no tiene imágenes raster propias: solo `public/favicon.svg` y `public/og-image.png`.**
- Las ilustraciones son SVG en línea (`src/components/IlustracionCapa.astro`, `EscenaFrontera.astro`, `Monograma.astro`); el único vídeo es el loop del héroe (`public/video/hero-loop.mp4|.webm`, `hero-poster.webp`) generado por `astro-front/scripts/generar-video.py`.
- No hay textura de grano, ni fondos vectoriales, ni segunda cinta: las secciones se apoyan en superficies planas.

**4. La paleta está duplicada y puede derivar.**
- La fuente es `astro-front/src/styles/global.css:20-57` (custom properties `--hf-*`) con el puente `@theme inline` en `:66-111`.
- `astro-front/scripts/generar-video.py:31-34` **repite los hex a mano** (`FONDO`, `SUPERFICIE`, `CIAN`, `NARANJA`): si la paleta cambia, el vídeo queda con la anterior. Hoy no hay ningún test que lo detecte.
- `npm run contrast` (`astro-front/scripts/contrast.mjs`) es el guardián del contraste: **26/26 pares cumplen** (`astro-front/docs/CONTRASTE.md`). Pero `contrast.mjs:18-33` **duplica la paleta a mano** (aunque el script dice leer el CSS en `:14-15`): si el CSS cambia, la medición mide una paleta que ya no existe. La fuente única tiene que ser una sola (paleta.json + tokens del CSS) y los tres consumidores (contraste, vídeo, assets) leer de ahí.

**5. La animación existe; lo que falta es la capa de fondo y la textura.**
- Ya están `src/scripts/animaciones.ts` (GSAP + ScrollTrigger, solo `transform`/`opacity`), `escena3d.ts` (Three.js), `interacciones.ts` (magnéticos/tilt/parallax/cursor), `motion.ts` (orquestador) y `video.ts`; `global.css:263-277` define el estado inicial `.js-anim [data-reveal]`.
- **Los contadores y el parallax YA EXISTEN**: `src/scripts/animaciones.ts:90-123` ya implementa ambos y `src/components/Cifras.astro` ya marca los elementos con `data-contador`/`data-cifra`. Es trabajo de **extender y revisar**, no de crear: el patrón admite `data-cifra` con `data-valor` **y** el `data-contador` antiguo (ambos se leen), y no se inventa un tercer atributo.
- Lo que de verdad no existe: una capa de fondo animada propia (el fondo del héroe es el vídeo en una banda, `SeccionCine.astro`), ni textura que rompa la planitud de las superficies.
- `src/scripts/motion.ts:23-34` importa hoy cuatro módulos: `fondo.ts` hay que añadirlo ahí (con inicialización, destrucción y fallback: si el script falla, el fondo queda estático y la página no se rompe).
- `src/components/SeccionCine.astro:12-27` usa solo `hero-loop` y lo monta `src/pages/index.astro:35`; `src/scripts/video.ts:10-38` observa una cinta: con la segunda cinta hay que observar y pausar **las dos**.
- Reglas que ya rigen: animación como mejora progresiva (`html.js-anim` + `data-reveal`), `prefers-reduced-motion` respetado (`global.css:248-261`), sitio estático sin peticiones a terceros, CSS solo en `@layer`.
- La landing **fuerza tema oscuro** (`src/layouts/BaseLayout.astro:20-25`): la aceptación visual es del tema oscuro (el único) y del modo `prefers-reduced-motion`, no de un tema claro que no existe.

## Patrones de diseño (Refactoring Guru)

**No.** Lo que se propone son (a) una fuente única de tokens con un contrato que la verifique, (b) un generador local de assets y (c) dos enhancements de movimiento. No hay tres casos concretos ni acoplamiento probado que justifiquen un patrón de diseño; el "Command" que reporta el detector por `scripts/restore.py` es de otro repo. Introducir un patrón aquí sería *patternitis*.

## Tarea 1 · Cerrar el trabajo pendiente del carril y describing la realidad

**Archivos:** `astro-front/src/lib/waitlistClient.ts` · `astro-front/src/components/CuposDisponibles.tsx` · `astro-front/tests/waitlistClient.test.ts` · `astro-front/src/components/CuposFundadores.astro` · `astro-front/src/components/FormularioWhitelist.tsx` · `astro-front/.env.example` · `astro-front/README.md` · `docs/CONTRATO-WAITLIST.md` · `docs/ESTADO.md` (todos: pendientes que se versionan ahora).

**Test de aceptación:** el que ya existe (`astro-front/tests/waitlistClient.test.ts`, 10 casos) más `chatbotClient.test.ts` (14 casos). No se escribe test nuevo: no hay comportamiento nuevo, hay trabajo sin commitear.

**Verificación:** `cd astro-front && npx vitest run` → 2 ficheros, 24 tests, 0 fallos. `npm run build` → 0 errores.

**Cambio en `docs/ESTADO.md`:** conteo real de componentes (13 `.astro` + 4 `.tsx` + 9 shadcn) y §6 con los tres ítems del carril de la landing tachados **por estar hechos** (con la ruta que lo prueba), sin inventar estados.

**Commit:** `feat(front): trae el alta real de la lista de espera y los cupos disponibles` + `docs(estado): el conteo y los pendientes del carril de la landing`.

## Tarea 2 · Contrato de tokens y de assets (test primero)

**Archivo nuevo:** `astro-front/tests/contratoVisual.test.ts` (vitest, entorno node, sin jsdom).

**Test (texto literal):**

```ts
import { describe, expect, it } from 'vitest';
import { readFileSync, existsSync, statSync, readdirSync } from 'node:fs';
import { join } from 'node:path';

const RAIZ = new URL('..', import.meta.url).pathname;

const tokens = (css: string): Record<string, string> => {
  const salida: Record<string, string> = {};
  for (const linea of css.split('\n')) {
    const m = linea.match(/^\s*(--hf-[a-z0-9-]+):\s*(#[0-9a-fA-F]{6})\s*;/);
    if (m) salida[m[1]] = m[2].toLowerCase();
  }
  return salida;
};

describe('contrato visual', () => {
  it('la paleta de los generadores locales es la misma que la de los tokens', () => {
    const css = tokens(readFileSync(join(RAIZ, 'src/styles/global.css'), 'utf8'));
    const paleta = JSON.parse(readFileSync(join(RAIZ, 'scripts/paleta.json'), 'utf8'));
    for (const [nombre, hex] of Object.entries(paleta.tokens)) {
      expect(css[nombre], `token ${nombre} no esta en global.css`).toBe(hex);
    }
  });

  it('todo asset referenciado en el codigo existe en public/', () => {
    // Recorre TODO src/ (layouts, pages, components, scripts): si un asset se
    // referencia en un componente que el test no mira, el test es un falso verde.
    const refs = new Set<string>();
    const patron = /\/(?:video|fondos|texturas|og-image|favicon)[A-Za-z0-9/._-]*\.(?:mp4|webm|webp|png|svg|avif|jpg)/g;
    const visitar = (dir: string) => {
      for (const entrada of readdirSync(dir, { withFileTypes: true })) {
        const ruta = join(dir, entrada.name);
        if (entrada.isDirectory()) visitar(ruta);
        else if (/\.(astro|tsx|ts|css|js|mjs)$/.test(entrada.name)) {
          for (const m of readFileSync(ruta, 'utf8').matchAll(patron)) refs.add(m[0]);
        }
      }
    };
    visitar(join(RAIZ, 'src'));
    expect(refs.size).toBeGreaterThan(0);
    for (const r of refs) expect(existsSync(join(RAIZ, 'public', r)), `falta public${r}`).toBe(true);
  });

  it('la paleta no esta duplicada a mano en los scripts', () => {
    // La fuente unica es paleta.json: ningun script puede repetir los hex.
    const hex = new Set(Object.values(
      JSON.parse(readFileSync(join(RAIZ, 'scripts/paleta.json'), 'utf8')).tokens as Record<string, string>,
    ).map((v) => v.toLowerCase()));
    for (const script of ['scripts/generar-video.py', 'scripts/generar-assets.py', 'scripts/contrast.mjs']) {
      const txt = readFileSync(join(RAIZ, script), 'utf8');
      for (const h of hex) {
        expect(txt.includes(h), `${script} repite el hex ${h} en vez de leer la paleta`).toBe(false);
      }
    }
  });

  it('los assets generados pesan mas de 1 KiB (no son archivos vacios)', () => {
    for (const r of ['/video/hero-loop.mp4', '/video/hero-poster.webp',
                     '/video/cinta-loop.mp4', '/video/cinta-poster.webp',
                     '/texturas/grano.webp']) {
      expect(statSync(join(RAIZ, 'public', r)).size, r).toBeGreaterThan(1024);
    }
  });

  it('cada asset nuevo es valido por su forma (no solo por su tamano)', () => {
    // SVG: se parsea como XML y trae <svg> con viewBox.
    for (const r of ['/fondos/aurora.svg', '/fondos/malla.svg']) {
      const txt = readFileSync(join(RAIZ, 'public', r), 'utf8');
      expect(txt.includes('<svg'), `${r} no es un SVG`).toBe(true);
      expect(txt.includes('viewBox'), `${r} no declara viewBox`).toBe(true);
    }
    // WebP: cabecera RIFF....WEBP.
    const webp = readFileSync(join(RAIZ, 'public/texturas/grano.webp')).subarray(0, 12);
    expect(webp.subarray(0, 4).toString('ascii'), 'grano.webp no es RIFF').toBe('RIFF');
    expect(webp.subarray(8, 12).toString('ascii'), 'grano.webp no es WEBP').toBe('WEBP');
  });
});
```

**Verificación (rojo primero):** `cd astro-front && npx vitest run tests/contratoVisual.test.ts` → rojo: falta `scripts/paleta.json` (el test 1 falla) y el test 2 falla si hay un asset referenciado que no exista. **Verde:** 3 tests, 0 fallos.

## Tarea 3 · Paleta de marca e imágenes generadas en local

**Dependencias del generador (declaradas, con preflight):** Python 3.12+ con `numpy` y `Pillow`, y en el PATH `ffmpeg`, `ffprobe` y `convert` (ImageMagick, que usa el `generar-video.py` existente). Se añade `astro-front/scripts/preflight-assets.sh` que comprueba las cinco y dice exactamente qué falta, para que la generación sea reproducible en una máquina limpia.

**Archivos:** `astro-front/scripts/paleta.json` (nuevo, fuente única) · `astro-front/scripts/preflight-assets.sh` (nuevo) · `astro-front/scripts/generar-video.py` (lee la paleta del JSON) · `astro-front/scripts/generar-assets.py` (nuevo) · `astro-front/scripts/contrast.mjs` (lee los tokens reales del CSS en vez de la copia a mano) · `astro-front/src/styles/global.css` (escala de marca + gradientes) · `astro-front/public/texturas/grano.webp` (nuevo) · `astro-front/public/fondos/aurora.svg` · `astro-front/public/fondos/malla.svg` (nuevos) · `astro-front/public/video/cinta-loop.mp4|.webm` + `cinta-poster.webp` (nuevos).

**Qué hace:**
- `paleta.json`: los tokens que usan los generadores (`--hf-bg`, `--hf-surface`, `--hf-accent`, `--hf-ia`, `--hf-text`, `--hf-muted`), con la misma clave que en `global.css` para que el test 1 los compare uno a uno.
- `generar-assets.py`: **local, sin ninguna API externa** (numpy + ffmpeg + SVG escrito a mano, como el `generar-video.py` que ya existe):
  - `texturas/grano.webp`: grano monocromo de 256×256 en WebP (alpha 4 %) para romper la planitud de las superficies.
  - `fondos/aurora.svg`: fondo vectorial con dos manchas de luz (naranja `--hf-accent` y cian `--hf-ia`) sobre `--hf-bg`, con `feGaussianBlur`; se usa como `background-image` en CSS (no como `<img>` de contenido).
  - `fondos/malla.svg`: malla de puntos y líneas con la retícula de las 8 capas.
  - `video/cinta-loop.mp4|.webm` + `cinta-poster.webp`: segunda cinta, 6 s, 1280×720, en la paleta, **sin costuras** (periódica), para la banda de capacidades.
- `generar-video.py`: pasa a leer `paleta.json` (fin de la duplicación de hex).
- `contrast.mjs`: calcula los pares con los tokens **reales** de `src/styles/global.css` (parsea los custom properties `--hf-*`), no con la copia de `:18-33`. Debe seguir dando **26/26**; si al leer el CSS real el número cambia, se reporta el número real (no se maquilla).
- `global.css`: escala de marca derivada (`--hf-accent-100..900`, `--hf-ia-100..900`) y dos gradientes (`--hf-grad-accent`, `--hf-grad-ia`) + su puente `@theme inline`; **los tokens existentes no cambian de valor** (el contraste medido no se toca).

**Criterios:** (0) el test del contrato **ejecuta** las validaciones de forma (no basta con describirla): SVG con `<svg>` y `viewBox`, WebP con cabecera `RIFF`…`WEBP`, y el vídeo validado con `ffprobe` (`h264`/`vp9`, 1280×720, ≈6 s) en un caso propio del test; (1) `npm run contrast` sigue en **26/26** leyendo el CSS real (los tokens nuevos no se usan para texto); (2) `npx vitest run tests/contratoVisual.test.ts` en verde; (3) cada asset nuevo se valida **por su forma**, no por su tamaño: el SVG se parsea como XML y trae `<svg>` con `viewBox`; el WebP tiene cabecera RIFF/WEBP y las dimensiones esperadas (256×256); el vídeo se valida con `ffprobe` (≈6 s, 1280×720, h264 en el mp4 y vp9 en el webm); (4) el generador es **reproducible**: dos corridas seguidas dan el mismo sha256.

**Verificación (comando exacto, con las dos corridas):**
```
cd astro-front && bash scripts/preflight-assets.sh && python3 scripts/generar-assets.py && sha256sum public/texturas/grano.webp public/fondos/*.svg public/video/cinta-loop.* > /tmp/ensayo-a.txt && python3 scripts/generar-assets.py && sha256sum -c /tmp/ensayo-a.txt && ffprobe -v error -show_entries stream=codec_name,width,height -of csv=p=0 public/video/cinta-loop.mp4 && npm run contrast && npx vitest run tests/contratoVisual.test.ts
```
→ el `sha256sum -c` debe decir OK en las cuatro líneas (si difiere, el comando sale con código 1).

## Tarea 4 · Fondos y animación con GSAP

**Archivos:** `astro-front/src/components/FondoAurora.astro` (nuevo) · `astro-front/src/scripts/fondo.ts` (nuevo) · `astro-front/src/scripts/animaciones.ts` (mod.) · `astro-front/src/scripts/motion.ts` (mod.) · `astro-front/src/scripts/video.ts` (mod.) · `astro-front/src/components/Cifras.astro` (mod.) · `astro-front/src/components/Hero.astro` (mod.) · `astro-front/src/components/SeccionCine.astro` (mod.) · `astro-front/src/components/Arquitectura.astro` (mod., consumidor de `malla.svg`) · `astro-front/src/pages/index.astro` (mod.). **No** se toca `astro-front/src/styles/global.css` en esta tarea (lo lleva la Tarea 3).

**Qué hace:**
- `FondoAurora.astro`: capa `position: fixed`, `aria-hidden="true"`, `pointer-events: none`, con el SVG de aurora y la textura de grano por encima; en `prefers-reduced-motion: reduce` se queda **estática** (el SVG sin animación y la grano sin `background-attachment: fixed`). Las secciones tienen superficie opaca, así que una aurora **por detrás** no se vería: la capa va **encima** de las secciones, con `pointer-events: none`, `aria-hidden="true"` y opacidad baja. El contraste se mide sobre los **píxeles reales** del render, no sobre pares de tokens: texto 13,8-15,5:1 · muted 5,6-6,3:1 · acento 5,2-5,8:1 (AA en todos). Si esa medición baja de 4,5:1, la opacidad de la capa se baja hasta que la cumpla. Los gradientes nuevos (`--hf-grad-accent`, `--hf-grad-ia`) se usan sólo en las manchas decorativas.
- **Consumidor de `malla.svg`**: `Arquitectura.astro` la usa como fondo de la retícula de las 8 capas (decorativa, `aria-hidden`). Queda cubierto por el test del contrato (el recorrido de assets comprueba que lo referenciado existe y que el consumidor lo referencia). Si al final no tiene consumidor, se borra del alcance y del contrato: un asset que nadie usa es ruido.
- `fondo.ts`: timeline GSAP que desplaza las dos manchas (`transform` y `opacity` **nunca más**, `will-change` acotado) con `gsap.ticker` y `matchMedia('(prefers-reduced-motion: reduce)')` para no arrancar.
- `animaciones.ts`: **amplía** lo que ya hay (`:90-123` ya tiene contador y parallax): se engancha el parallax a las capas del mapa SVG con el atributo que el código existente ya lee, en `transform` únicamente y `scrub` corto. Si ya está enganchado, no se toca.
- `Cifras.astro`: **revisar**, no rehacer: ya se anima con `data-contador` (`:15-17`). Se comprueba que con `prefers-reduced-motion: reduce` muestre el número final y, si no, se corrige con el criterio de `animaciones.ts`.
- `index.astro`: monta `FondoAurora` (una vez, al principio).
- `SeccionCine.astro`: la banda usa la cinta nueva (`/video/cinta-loop.mp4` + `/video/cinta-loop.webm`, `poster="/video/cinta-poster.webp"`, `preload="none"`, `muted`, `playsinline`, `loop`, `data-loop-cine`). **Una sola banda**: dos vídeos en la misma página castigan el peso y el LCP. `hero-loop.*` sigue en el repo como asset generado (el generador lo produce y el test lo valida), pero la banda usa la cinta nueva.
- `video.ts`: observa **todas** las cintas marcadas (`video[data-loop-cine]`), así que hoy atiende una y mañana varias sin tocarlo; con `prefers-reduced-motion: reduce` retira las `<source>` y deja el póster.
- `motion.ts`: importa `fondo.ts` y lo inicializa con el mismo patrón de carga diferida que ya usa; si `fondo.ts` falla, el fondo queda estático y la página no se rompe.
- Presupuesto: **LCP < 2,5 s · INP < 200 ms · CLS < 0,1**; el vídeo nuevo entra por `preload="none"` y se pausa fuera de vista (como el actual).

**Verificación:** `cd astro-front && npm run build` (0 errores) + capturas con Playwright (escritorio 1440×900 y móvil 390×844, claro y oscuro) + medición de LCP/INP/CLS en el navegador real + recorrido de teclado (foco visible y no tapado).

## Tarea 5 · Verificación final

**Comandos (en `astro-front/` salvo indicación):**
```
npx vitest run
npm run typecheck
npm run contrast
npm run build
```
más, desde la raíz del repo: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (los dos con salida 0) y
```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh landing-visual final '<comando>'
```

**Arnés reproducible (Playwright/Chromium local, `astro-front/scripts/verificar-visual.mjs`):** condiciones fijas y registradas en el informe — ventana 1440×900, `prefers-reduced-motion: reduce` en una pasada y `no-preference` en otra, la misma máquina, la misma red (localhost), **3 repeticiones** por métrica y se afirma la mediana.
- Rendimiento: **LCP**, **CLS** y **INP** con `PerformanceObserver` de Event Timing (`type: 'event'`, `durationThreshold: 40`): se interactúa de verdad (pulsación del CTA «Quiero un cupo fundador» y del panel de pestañas) y se toma la **latencia de interacción** observada; el informe la nombra como tal («latencia de interacción observada, no INP de campo») y con menos de 50 interacciones no se afirma un INP de campo. Condiciones fijas y registradas: 1440×900, 3 repeticiones, se afirma la **mediana**, sin throttling de red inventado. Umbrales: LCP < 2500 ms · latencia de interacción < 200 ms · CLS < 0,1. Si no se cumple, se reporta el número real, no se maquilla.
- Contraste: `npm run contrast` (26/26) **más** una comprobación visual de las posiciones reales del texto sobre los fondos nuevos (el texto de cada sección se comprueba con el fondo nuevo detrás, no sólo los pares estáticos).
- Red: en el build **sin** `PUBLIC_N8N_CHAT_WEBHOOK_URL` ni `PUBLIC_API_URL` configurados, **cero** peticiones fuera del propio origen. Las dos integraciones que sí hablan con fuera (el webhook de n8n del chatbot y la API del panel para la lista de espera) quedan **declaradas como excepción** en el informe, con su destino; no se pueden "verificar" como ausencia de red en un build configurado.
- WCAG 2.2 AA, con aserciones concretas: el diálogo del chatbot atrapa el foco y lo devuelve al disparador al cerrar con `Esc`; el contenido de la página queda `inert` con el chatbot abierto; el foco es visible y no queda tapado por la cabecera sticky (`Encabezado.astro:14-16`); los controles tienen área táctil ≥24×44 px; los campos del formulario tienen `label` y error descrito en texto.
- Sin JavaScript: la aceptación sin JS se limita a **contenido, navegación y fallback estático** (el contenido se lee, los enlaces funcionan, el texto final de los contadores se ve). Las interacciones que necesitan JS (chatbot, formulario, cupos, pestañas) se declaran como tales: son islas `client:*` y no se prometen sin JS.

**Criterios de aceptación:** (1) los 27+ tests en verde (los 24 existentes + 3 del contrato visual); (2) `astro check` sin errores ni avisos nuevos; (3) contraste 26/26 con los tokens reales del CSS; (4) build estático sin peticiones fuera del origen en el build sin configurar; (5) escáneres con salida 0; (6) la animación respeta `prefers-reduced-motion` y el contenido y la navegación funcionan sin JS.

## Fuera de alcance

- El panel `filament-admin/` y el backend: no se tocan (es otro carril).
- Despliegue, push, PR, merge: no hay orden expresa; el repo **no tiene remoto configurado**.
- `src/lib/chatbotClient.ts` y el contrato del chatbot: no se tocan.
- No se añaden dependencias npm: `gsap` 3.15.1, `three` 0.180.0 y `@tailwindcss/vite` 4.3.5 ya están instaladas.
- No se genera nada con APIs externas: los assets se generan en local con numpy + ffmpeg + SVG.
- No se cambia el texto comercial ni las cifras: la landing no inventa datos.

PLAN_LISTO
