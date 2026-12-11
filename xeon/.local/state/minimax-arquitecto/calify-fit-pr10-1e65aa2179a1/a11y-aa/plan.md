# Plan `a11y-aa` — corregir los 13 bloqueantes WCAG 2.2 AA de la PWA calify-fit

Rama `feature/claude-a11y-aa`, base `origin/main` (b9e6289). Stack leído de `package.json`: Astro 7.4, React 19.3,
recharts 3.10, lucide-react 1.64, Tailwind 4.3, Vitest 5 (entorno Node, sin jsdom: las pruebas unitarias prueban
funciones puras y leen el código fuente), Playwright 1.65 (contra `dist/` servido con `astro preview`).

**Node:** Astro 7 exige Node ≥ 22.23.4 y el Node por defecto de la máquina es 22.23.2. Todos los comandos llevan
`PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH` por delante (abreviado `N24` en este plan):

```
N24='PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH'
```

**Reglas del carril:** son correcciones sobre las pantallas existentes; no se rediseña ni se crean pantallas. La app
es solo de tema oscuro (`:root{color-scheme:dark}`): no se agrega tema claro. Código en inglés, textos de interfaz
y commits en español, sin atribución a IA. Un commit por tarea con `git commit --only -- <rutas>`. No hacer push.
No tocar `.github/`, `backend-kit/`, `vendor/`, `src/services/vault/**` ni la skill del arquitecto.

## Diagnóstico

Los 13 bloqueantes se reprodujeron sobre `origin/main` con la prueba de aceptación de la Tarea 1 (17 de 17 casos en
rojo contra el build actual) y con la lectura del código:

- **B1 (2.4.11)** `src/styles/global.css:3` `.audio-player{position:fixed;…bottom:18px;z-index:70}` y `:6`
  `.bottom-nav{position:fixed;bottom:0;height:calc(70px + …)}`; no existe `scroll-padding` en toda la hoja. Medido:
  1280×800 10 enfocados tapados, 390×844 13, 320×256 45 de 48 (lo fijo ocupa 157 de 256 px). El documento es el
  contenedor de scroll (`.app-shell{min-height:100vh}`), y `.app-top` no es fija.
- **B2 (2.4.7)** `global.css:3` `.file-input input{position:absolute;width:1px;height:1px;opacity:0}` y
  `.file-drop input{…}`: el anillo `input:focus-visible` cae sobre un control de 1×1 invisible. Etiquetas en
  `src/components/views/Today.tsx:24` («Adjuntar imagen») y `views/Nutrition.tsx:24` («Elegir una fotografía privada»).
- **B3 (1.4.11)** `global.css:3` `input:not([type=range],[type=checkbox],[type=file]),textarea,select{…border:1px solid #35404d}`
  sobre `#131923` = 1,67:1; igual en `global.css:158` `.restore-form input[type=file]`.
- **B4 (1.4.3)** `global.css:3` `input::placeholder,textarea::placeholder{color:#657386}` sobre `#131923` = 3,65:1.
- **B5 (3.3.2, 1.3.1)** `Today.tsx:24` `<textarea … placeholder="Ej.: ensalada…">` sin etiqueta; `Nutrition.tsx:24`
  `<input type="password" … placeholder="Contraseña del álbum">` sin etiqueta; `views/Mind.tsx:17`
  `<label className="field-title">Estado predominante</label>` y `<label className="field-title">Contexto…</label>`
  sin `for` ni control dentro (huérfanas), delante de grupos de botones sin nombre.
- **B6 (4.1.2, 1.4.1)** `src/components/App.tsx:40` (`.side-link`) y `:42` (`.bottom-nav button`): la actual solo lleva
  la clase `selected`; `global.css:6` `.bottom-nav button.selected{color:#55e1ad}` es solo color. Sin `aria-current`.
- **B7 (1.4.1)** `Today.tsx:23` el `<Check>` del hábito se dibuja siempre, elegido o no; `global.css:30`
  `.habit-button.active`, `:3` `.mood-option.selected` y `.chip.active` cambian solo color (bordes a 1,4–2,7:1).
- **B8 (4.1.3)** `Mind.tsx:13,17` «Guardado en el dispositivo» solo cambia el texto del botón 2,5 s; `Goals.tsx:31,53`
  igual con «Guardado»; comida (`Today.tsx:16`) y peso (`Goals.tsx:51`) no confirman nada. Ninguna región `role="status"`.
- **B9 (3.3.1)** `src/context/AppContext.tsx:182` `saveSettings` ante un rechazo hace `setError(resolved.refusal);return;`
  (error global, que solo se pinta en `Today.tsx:19`) y `Goals.tsx:31` pone `setSaved(true)` sin mirar el resultado:
  el botón dice «Guardado» y el error aparece al volver a Hoy.
- **B10 (2.2.1)** `App.tsx:16` `IDLE_LOCK_MS=10*60*1000` y `App.tsx:24-34`: bloquea sin aviso; `lockNow`
  (`AppContext.tsx:109`) desmonta las vistas y el texto a medio escribir (`Mind.tsx:12` `note`, `Today.tsx:14` `desc`) se pierde.
- **B11 (1.1.1, 4.1.2)** `Goals.tsx:50` `<LineChart data={graph} …>` sin `accessibilityLayer={false}` (recharts 3 lo deja
  enfocable con `tabindex="0"`) ni nombre ni tabla; `Nutrition.tsx:22` `.adherence-bars` son `<div>` con letras D/L/M/M/J/V/S
  sin equivalente en texto. El patrón correcto ya existe en `src/components/MindCharts.tsx:45-48`
  (`role="img"` + `aria-label` + `accessibilityLayer={false}` + `<details className="chart-data">` con tabla).
- **B12 (1.4.10)** `global.css:6` (dentro de `@media(max-width:680px)`) `.player-options label{display:none}` oculta el
  único control del temporizador de sueño (`src/components/AudioPlayer.tsx:12`).
- **B13 (1.3.4)** `public/manifest.webmanifest` trae `"orientation":"portrait-primary"`.
- **Áreas táctiles** (móvil 390×844, medido): «Cerrar alerta» 8×18 (`global.css:3` `.error-line button`), enlaces
  `.text-link` 17–18 px de alto, controles del reproductor 31×31 y 34×34, `.remove-photo` 27×27, «Mostrar contraseña»
  33×33, `.chip` 31 de alto, `.mood-option` 37, `.btn` 42–43, `.walk-actions .btn` 35, `.signout-button` 29,
  `.icon-button` 39×39, casillas de la bienvenida 32 de alto, `.file-input` 42, rangos 16.
- **Foco perdido tras un envío fallido:** `src/components/LockScreen.tsx:63,78,98` y `src/components/AuthGate.tsx:20,21`
  usan `disabled={busy}` sobre el botón que tiene el foco: al deshabilitarse, Chrome lleva el foco a `<body>`.

Otra sesión puede tener ocupado el puerto 4517 de `playwright.config.ts:5`: por eso la Tarea 1 lo hace configurable.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa sobre marcado, estilos y dos funciones puras nuevas; no hay tres casos de una misma variación ni un acoplamiento que un patrón resuelva.

## Decisiones de diseño que el constructor debe respetar

1. **Colores exactos** (medidos): borde de campos `#75839a` (4,59:1 sobre `#131923`, 4,82:1 sobre el panel `#11131c`);
   texto de ejemplo `#9aa7b8`; borde de «elegido» `#34d399` de 2 px sobre fondo **opaco** (hábito `#14342b`, ánimo
   `#193e32`, etiqueta `#18372d`). Los fondos de «elegido» no pueden ser `rgba()` translúcidos: la prueba mide contraste.
2. **Un solo anunciador.** `AppContext` expone `announce(message: string): void`; `Shell` pinta, dentro de `.app-shell`
   y siempre presente en el DOM, `<p className="visually-hidden" role="status" data-testid="live-status">{announcement}</p>`.
   El texto se borra a los 5 s (para que un mensaje repetido se vuelva a anunciar). Clase nueva en `global.css`:
   `.visually-hidden{position:absolute;width:1px;height:1px;margin:-1px;padding:0;overflow:hidden;clip-path:inset(50%);white-space:nowrap;border:0}`.
3. **Textos exactos** (las pruebas los comparan): «Describe tu comida», «Contraseña del álbum», «Estado predominante»,
   «Contexto», «Registro de comida guardado.», «Tu estado quedó guardado en este dispositivo.», «Peso registrado.»,
   «Conexión guardada.», «Tu espacio se bloqueará por inactividad en menos de un minuto.», «Seguir en mi espacio»,
   «Ver los datos en tabla», «Historial de peso», «Registros de comida por día (últimos 7 días)».
4. **Se conservan** los `placeholder` actuales («Contraseña del álbum», «Ej.: ensalada…»: `e2e/funciones.e2e.ts:128`
   usa `getByPlaceholder`), las clases `selected`/`active` y todos los `data-testid` existentes.
5. **El bloqueo no se relaja:** `IDLE_LOCK_MS` sigue en 10 minutos; el aviso solo se adelanta. El borrador se guarda
   **cifrado** por `healthStore` (registro `drafts`); nunca en `localStorage`/`sessionStorage` ni en memoria tras bloquear.

## Tarea 1 — Pruebas de aceptación en rojo y puerto de E2E configurable

**Archivos:** `e2e/wcag-aa.e2e.ts` (nuevo), `tests/wcag-aa.test.ts` (nuevo), `playwright.config.ts`.

1. `playwright.config.ts:5`: `const PORT = Number(process.env.E2E_PORT) || 4517;` (nada más cambia).
2. Crear los dos archivos de prueba **exactamente** como están abajo. No se modifican en las tareas siguientes: si una
   aserción parece equivocada, se escribe `.superpowers/minimax/a11y-aa/bloqueo.md` y se detiene; no se edita la prueba.

**Verificación (debe fallar: es la prueba roja):**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh a11y-aa 1 --rojo 'PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH npx vitest run tests/wcag-aa.test.ts'
```

Salida esperada: código distinto de 0 (`Cannot find module '../src/lib/idleLock'` o equivalente). Commit:
`test(a11y): pruebas de aceptación WCAG 2.2 AA en rojo`.

### `tests/wcag-aa.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { readFileSync } from 'node:fs';
import { IDLE_LOCK_MS, IDLE_WARNING_MS, idlePhase } from '../src/lib/idleLock';
import { hasDraft, parseDrafts } from '../src/lib/drafts';

const read = (path: string) => readFileSync(path, 'utf8');

describe('autobloqueo: el aviso previo no relaja el plazo', () => {
  it('el plazo sigue siendo de 10 minutos y el aviso da entre 20 segundos y 2 minutos', () => {
    expect(IDLE_LOCK_MS).toBe(10 * 60 * 1000);
    expect(IDLE_WARNING_MS).toBeGreaterThanOrEqual(20_000);
    expect(IDLE_WARNING_MS).toBeLessThanOrEqual(120_000);
  });

  it('pasa de activo a aviso y de aviso a bloqueado en los límites exactos', () => {
    expect(idlePhase(0)).toBe('active');
    expect(idlePhase(IDLE_LOCK_MS - IDLE_WARNING_MS - 1)).toBe('active');
    expect(idlePhase(IDLE_LOCK_MS - IDLE_WARNING_MS)).toBe('warning');
    expect(idlePhase(IDLE_LOCK_MS - 1)).toBe('warning');
    expect(idlePhase(IDLE_LOCK_MS)).toBe('locked');
    expect(idlePhase(IDLE_LOCK_MS * 50)).toBe('locked');
  });

  it('un reloj que retrocede no cuenta como inactividad', () => {
    expect(idlePhase(-5_000)).toBe('active');
    expect(idlePhase(Number.NaN)).toBe('locked');
  });
});

describe('borradores: lo que se conserva al bloquear', () => {
  const journal = { stress: 4, sleep: 2, energy: 3, cravings: 1, mood: 'Ansiedad', tags: ['#gratitud'], note: 'una nota' };

  it('acepta un borrador bien formado tal cual', () => {
    expect(parseDrafts({ journal, meal: 'ensalada' })).toEqual({ journal, meal: 'ensalada' });
  });

  it('sin datos, o con algo que no es un objeto, no hay borradores', () => {
    for (const raw of [null, undefined, 'texto', 7, [], { otro: 1 }]) expect(parseDrafts(raw)).toEqual({});
  });

  it('descarta un diario con valores fuera de rango, ánimo desconocido o tipos equivocados', () => {
    expect(parseDrafts({ journal: { ...journal, stress: 9 } })).toEqual({});
    expect(parseDrafts({ journal: { ...journal, sleep: 2.5 } })).toEqual({});
    expect(parseDrafts({ journal: { ...journal, mood: 'Euforia' } })).toEqual({});
    expect(parseDrafts({ journal: { ...journal, note: 5 } })).toEqual({});
    expect(parseDrafts({ journal: { ...journal, tags: 'no-lista' } })).toEqual({});
    expect(parseDrafts({ journal: { ...journal, tags: [1, 2] } })).toEqual({});
  });

  it('recorta los textos al largo de sus campos y conserva lo válido', () => {
    const parsed = parseDrafts({ journal: { ...journal, note: 'x'.repeat(900) }, meal: 'y'.repeat(5000) });
    expect(parsed.journal?.note).toHaveLength(600);
    expect(parsed.meal).toHaveLength(2000);
    expect(parseDrafts({ journal: { ...journal, stress: 0 }, meal: 'pan' })).toEqual({ meal: 'pan' });
    expect(parseDrafts({ meal: 12 })).toEqual({});
  });

  it('solo hay algo que conservar si se escribió texto', () => {
    expect(hasDraft({})).toBe(false);
    expect(hasDraft({ meal: '   ' })).toBe(false);
    expect(hasDraft({ journal: { ...journal, note: '  ', tags: [] } })).toBe(false);
    expect(hasDraft({ journal })).toBe(true);
    expect(hasDraft({ meal: 'ensalada' })).toBe(true);
  });
});

describe('cableado de accesibilidad en el código', () => {
  it('el manifiesto no fija la orientación (1.3.4)', () => {
    const manifest = JSON.parse(read('public/manifest.webmanifest')) as Record<string, unknown>;
    expect(manifest).not.toHaveProperty('orientation');
    expect(manifest.display).toBe('standalone');
  });

  it('los envíos no deshabilitan el botón enfocado: usan aria-disabled', () => {
    for (const file of ['src/components/LockScreen.tsx', 'src/components/AuthGate.tsx']) {
      const source = read(file);
      expect(source, file).not.toMatch(/\sdisabled=\{busy\}/);
      expect(source, file).toContain('aria-disabled={busy}');
    }
  });

  it('el plazo de bloqueo vive en un solo lugar', () => {
    const app = read('src/components/App.tsx');
    expect(app).toContain("from '../lib/idleLock'");
    expect(app).not.toMatch(/IDLE_LOCK_MS\s*=/);
  });

  it('la hoja de estilos reserva el espacio de lo fijo y no oculta el temporizador en móvil', () => {
    const css = read('src/styles/global.css');
    expect(css).toMatch(/scroll-padding-bottom:\s*var\(--fixed-bottom/);
    expect(css).not.toMatch(/\.player-options label\{display:none\}/);
  });
});
```

### `e2e/wcag-aa.e2e.ts`

```ts
import { test, expect, type Page } from '@playwright/test';
import { DISCLAIMER, NAME, NOTE, PASS, createSpace, goTo, lockButton, lockTitle, navButton, openFresh, passwordField, secureStoreDump, todayTitle } from './support/app';

/** Correcciones WCAG 2.2 AA medidas en el navegador: foco, contraste, nombres, regiones vivas y áreas táctiles.
 * axe no ve estos fallos; por eso cada prueba mide geometría, color calculado o el árbol de accesibilidad. */

const DESKTOP = { width: 1280, height: 800 };
const MOBILE = { width: 390, height: 844 };
const ZOOM400 = { width: 320, height: 256 };
const REFUSED_URL = 'https://api.otro-dominio.example';

/** Razón de contraste WCAG entre dos colores calculados (`rgb(r, g, b)`, opacos). */
function contrast(a: string, b: string): number {
  const lum = (css: string): number => {
    const parts = css.match(/[\d.]+/g);
    if (!parts || parts.length < 3) throw new Error(`color no reconocido: ${css}`);
    if (parts.length > 3 && Number(parts[3]) < 1) throw new Error(`color translúcido, no medible: ${css}`);
    const [r, g, b] = parts.slice(0, 3).map(v => { const c = Number(v) / 255; return c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4; }) as [number, number, number];
    return 0.2126 * r + 0.7152 * g + 0.0722 * b;
  };
  const [hi, lo] = [lum(a), lum(b)].sort((x, y) => y - x) as [number, number];
  return (hi + 0.05) / (lo + 0.05);
}

/** Deja sonando una pista para que el reproductor fijo esté en pantalla. */
async function startPlayer(page: Page): Promise<void> {
  await goTo(page, 'Mente');
  await page.locator('.sound-item').first().click();
  await expect(page.getByRole('region', { name: 'Reproductor de audio' })).toBeVisible();
}

/** Recorre con Tab el contenido de la vista actual y devuelve los enfocados que quedan tapados por lo fijo
 * (reproductor y barra inferior) o fuera de la pantalla. Un elemento más alto que el espacio libre cumple si
 * ocupa todo ese espacio. */
async function obscuredFocus(page: Page, view: string): Promise<string[]> {
  const found: string[] = [];
  await page.evaluate(() => { window.scrollTo(0, 0); document.querySelector<HTMLElement>('.main-content button')?.focus(); });
  for (let i = 0; i < 120; i++) {
    await page.waitForTimeout(60); // deja terminar el desplazamiento que provoca el foco
    const hit = await page.evaluate(() => {
      const el = document.activeElement as HTMLElement | null;
      if (!el || el === document.body) return 'end';
      const fixed = Array.from(document.querySelectorAll<HTMLElement>('.audio-player, .bottom-nav')).filter(f => getComputedStyle(f).display !== 'none');
      if (fixed.some(f => f.contains(el))) return 'end';
      const box = (el.matches('input[type=file]') ? el.closest('label') ?? el : el).getBoundingClientRect();
      const limit = Math.min(window.innerHeight, ...fixed.map(f => f.getBoundingClientRect().top));
      const visible = Math.min(box.bottom, limit) - Math.max(box.top, 0);
      if (visible >= Math.min(box.height, limit) - 2) return null;
      const name = (el.getAttribute('aria-label') || el.textContent || el.getAttribute('placeholder') || el.id || el.tagName).trim().replace(/\s+/g, ' ').slice(0, 40);
      return `${name} (${Math.round(box.top)}–${Math.round(box.bottom)}, libre hasta ${Math.round(limit)})`;
    });
    if (hit === 'end') break;
    if (hit) found.push(`${view}: ${hit}`);
    await page.keyboard.press('Tab');
  }
  return found;
}

/** Controles visibles con menos de 44×44 px. Casillas y archivos se miden por su etiqueta. */
async function smallTargets(page: Page, view: string): Promise<string[]> {
  const found = await page.evaluate(() => {
    const out: string[] = [];
    for (const el of Array.from(document.querySelectorAll<HTMLElement>('button, select, summary, input[type=range], input[type=checkbox], input[type=file]'))) {
      const host = el.matches('input[type=checkbox], input[type=file]') ? el.closest('label') ?? el : el;
      const style = getComputedStyle(host);
      const box = host.getBoundingClientRect();
      if (style.display === 'none' || style.visibility === 'hidden' || box.width === 0 || box.height === 0) continue;
      if (box.width >= 43.5 && box.height >= 43.5) continue;
      const name = (el.getAttribute('aria-label') || host.textContent || el.tagName).trim().replace(/\s+/g, ' ').slice(0, 40);
      out.push(`${name} ${Math.round(box.width)}×${Math.round(box.height)}`);
    }
    return out;
  });
  return found.map(f => `${view}: ${f}`);
}

test.describe('B1 · el foco no queda tapado por el reproductor ni la barra inferior (2.4.11)', () => {
  for (const viewport of [DESKTOP, MOBILE, ZOOM400]) {
    test.describe(`${viewport.width}×${viewport.height}`, () => {
      test.use({ viewport, reducedMotion: 'reduce' });
      test('ningún elemento enfocado con Tab queda oculto', async ({ page }) => {
        test.setTimeout(180_000);
        await openFresh(page);
        await startPlayer(page);
        const found: string[] = [];
        for (const view of ['Hoy', 'Nutrición', 'Mente', 'Mis metas'] as const) {
          await goTo(page, view);
          found.push(...await obscuredFocus(page, view));
        }
        expect(found, found.join('\n')).toEqual([]);
      });
    });
  }
});

test.describe('B2–B5 · formularios: foco visible, contraste y etiquetas', () => {
  test.use({ viewport: MOBILE, reducedMotion: 'reduce' });

  test('B2: el anillo de foco se ve en la etiqueta de los selectores de archivo', async ({ page }) => {
    await openFresh(page);
    await page.getByRole('button', { name: 'Nuevo registro' }).click();
    await page.getByLabel('Describe tu comida').focus();
    await page.keyboard.press('Tab');
    await expect(page.locator('.file-input input[type=file]')).toBeFocused();
    const ring = async (selector: string) => page.locator(selector).evaluate(el => { const s = getComputedStyle(el); return { style: s.outlineStyle, width: parseFloat(s.outlineWidth), color: s.outlineColor }; });
    const attach = await ring('.file-input');
    expect(attach.style).toBe('solid');
    expect(attach.width).toBeGreaterThanOrEqual(2);
    expect(contrast(attach.color, 'rgb(17, 19, 28)')).toBeGreaterThanOrEqual(3);

    await goTo(page, 'Nutrición');
    await page.getByLabel('Contraseña del álbum').fill('clave-del-album-1');
    await page.getByRole('button', { name: 'Desbloquear' }).click();
    const drop = page.locator('.file-drop input[type=file]');
    await expect(drop).toBeAttached();
    await page.getByLabel('Etiqueta de la foto').focus();
    await page.keyboard.press('Shift+Tab');
    await expect(drop).toBeFocused();
    const private_ = await ring('.file-drop');
    expect(private_.style).toBe('solid');
    expect(private_.width).toBeGreaterThanOrEqual(2);
    // Sin el foco de teclado, la etiqueta no lleva anillo.
    await page.getByLabel('Etiqueta de la foto').focus();
    expect((await ring('.file-drop')).style).toBe('none');
  });

  test('B3 y B4: borde de los campos ≥ 3:1 y texto de ejemplo ≥ 4,5:1', async ({ page }) => {
    await openFresh(page);
    const measure = async (label: string) => page.getByLabel(label).first().evaluate(el => {
      const s = getComputedStyle(el);
      return { border: s.borderTopColor, bg: s.backgroundColor, placeholder: getComputedStyle(el, '::placeholder').color };
    });
    const checked: { name: string; border: number; placeholder: number | null }[] = [];
    const add = async (name: string, label: string, hasPlaceholder: boolean) => {
      const m = await measure(label);
      checked.push({ name, border: contrast(m.border, m.bg), placeholder: hasPlaceholder ? contrast(m.placeholder, m.bg) : null });
      // El borde también se distingue del panel que rodea al campo.
      expect(contrast(m.border, 'rgb(17, 19, 28)'), `${name}: borde contra el panel`).toBeGreaterThanOrEqual(3);
    };
    await page.getByRole('button', { name: 'Nuevo registro' }).click();
    await add('descripción de comida', 'Describe tu comida', true);
    await goTo(page, 'Mente');
    await add('nota del diario', 'Una nota para ti (opcional)', true);
    await goTo(page, 'Nutrición');
    await add('contraseña del álbum', 'Contraseña del álbum', false);
    await goTo(page, 'Mis metas');
    await add('peso', 'Registrar peso (kg)', true);
    await add('modo de datos (select)', 'Modo de datos', false);
    await add('archivo de la copia', 'Archivo de la copia cifrada', false);
    for (const c of checked) {
      expect(c.border, `${c.name}: borde ${c.border.toFixed(2)}:1`).toBeGreaterThanOrEqual(3);
      if (c.placeholder !== null) expect(c.placeholder, `${c.name}: texto de ejemplo ${c.placeholder.toFixed(2)}:1`).toBeGreaterThanOrEqual(4.5);
    }
  });

  test('B5: los campos tienen etiqueta visible y los grupos de botones tienen nombre', async ({ page }) => {
    await openFresh(page);
    await page.getByRole('button', { name: 'Nuevo registro' }).click();
    await expect(page.locator('label', { hasText: 'Describe tu comida' })).toBeVisible();
    await expect(page.getByLabel('Describe tu comida')).toHaveJSProperty('tagName', 'TEXTAREA');

    await goTo(page, 'Nutrición');
    await expect(page.locator('label', { hasText: 'Contraseña del álbum' })).toBeVisible();
    await expect(page.getByLabel('Contraseña del álbum')).toHaveAttribute('type', 'password');

    await goTo(page, 'Mente');
    const mood = page.getByRole('group', { name: 'Estado predominante' });
    await expect(mood.getByRole('button')).toHaveCount(5);
    const context = page.getByRole('group', { name: /^Contexto/ });
    await expect(context.getByRole('button')).toHaveCount(6);
    // Ninguna etiqueta queda huérfana (sin `for` y sin control dentro).
    await expect(page.locator('label:not([for]):not(:has(input, textarea, select))')).toHaveCount(0);
  });
});

for (const viewport of [DESKTOP, MOBILE]) {
  test.describe(`B6 y B7 · estado actual sin depender del color · ${viewport.width}×${viewport.height}`, () => {
    test.use({ viewport, reducedMotion: 'reduce' });

    test('B6: la pestaña actual lleva aria-current y una marca que no es solo color', async ({ page }) => {
      await openFresh(page);
      for (const label of ['Hoy', 'Mente', 'Mis metas'] as const) {
        await goTo(page, label);
        const current = page.locator('nav button:visible[aria-current="page"]');
        await expect(current).toHaveCount(1);
        await expect(current).toContainText(label);
        const marks = await page.locator('nav button:visible').evaluateAll(buttons => buttons.map(b => ({ current: b.getAttribute('aria-current') === 'page', shadow: getComputedStyle(b).boxShadow })));
        for (const mark of marks) expect(mark.shadow !== 'none', `marca de la pestaña ${mark.current ? 'actual' : 'no actual'}: ${mark.shadow}`).toBe(mark.current);
      }
    });

    test('B7: hábitos, ánimo y etiquetas marcan lo elegido con un ícono y un borde con contraste', async ({ page }) => {
      await openFresh(page);
      const pressedLook = async (name: string) => page.getByRole('button', { name, exact: true }).evaluate(el => {
        const s = getComputedStyle(el);
        return { pressed: el.getAttribute('aria-pressed'), icons: el.querySelectorAll('svg').length, border: s.borderTopColor, bg: s.backgroundColor, width: parseFloat(s.borderTopWidth) };
      });
      const expectOff = async (name: string) => { const look = await pressedLook(name); expect(look.pressed, name).toBe('false'); expect(look.icons, `${name}: sin ícono si no está elegido`).toBe(0); };
      const expectOn = async (name: string) => {
        const look = await pressedLook(name);
        expect(look.pressed, name).toBe('true');
        expect(look.icons, `${name}: ícono de elegido`).toBe(1);
        expect(look.width, `${name}: grosor del borde`).toBeGreaterThanOrEqual(2);
        expect(contrast(look.border, look.bg), `${name}: borde contra su fondo`).toBeGreaterThanOrEqual(3);
      };
      await expectOff('Sin pan');
      await page.getByRole('button', { name: 'Sin pan', exact: true }).click();
      await expectOn('Sin pan');
      await expectOff('Sin alcohol');

      await goTo(page, 'Mente');
      await expectOn('Calma');
      await expectOff('Bien');
      await page.getByRole('button', { name: 'Bien', exact: true }).click();
      await expectOn('Bien');
      await expectOff('Calma');
      await expectOff('#gratitud');
      await page.getByRole('button', { name: '#gratitud', exact: true }).click();
      await expectOn('#gratitud');
    });
  });
}

test.describe('B8 y B9 · confirmaciones y errores anunciados', () => {
  test.use({ viewport: MOBILE, reducedMotion: 'reduce' });

  test('B8: guardar el diario, una comida, un peso y la conexión se anuncia en una región viva', async ({ page }) => {
    await openFresh(page);
    const status = page.getByTestId('live-status');
    await expect(status).toHaveAttribute('role', 'status');
    await expect(status).toHaveText('');

    await page.getByRole('button', { name: 'Nuevo registro' }).click();
    await page.getByLabel('Describe tu comida').fill('Ensalada con pollo');
    await page.getByRole('button', { name: 'Guardar registro' }).click();
    await expect(status).toHaveText('Registro de comida guardado.');

    await goTo(page, 'Mente');
    await page.getByLabel('Una nota para ti (opcional)').fill(NOTE);
    await page.getByRole('button', { name: 'Guardar mi estado' }).click();
    await expect(status).toHaveText('Tu estado quedó guardado en este dispositivo.');

    await goTo(page, 'Mis metas');
    await page.getByLabel('Registrar peso (kg)').fill('80');
    await page.getByRole('button', { name: 'Añadir registro' }).click();
    await expect(status).toHaveText('Peso registrado.');

    await page.getByRole('button', { name: 'Guardar conexión' }).click();
    await expect(status).toHaveText('Conexión guardada.');
  });

  test('B9: al rechazar la URL de la API el error queda en el formulario y no dice «Guardado»', async ({ page }) => {
    await openFresh(page);
    await goTo(page, 'Mis metas');
    await page.getByLabel('Modo de datos').selectOption('live');
    const url = page.getByLabel('URL HTTPS del backend');
    await url.fill(REFUSED_URL);
    const form = page.locator('.settings-form');
    await form.getByRole('button').click();
    const alert = form.getByRole('alert');
    await expect(alert).toContainText('Esta versión solo se conecta a la API con que se publicó');
    await expect(form.getByRole('button')).toHaveText(/Guardar conexión/);
    await expect(form.getByRole('button')).not.toHaveText(/Guardado/);
    await expect(url).toHaveAttribute('aria-invalid', 'true');
    await expect(url).toBeFocused();
    const describedBy = await url.getAttribute('aria-describedby');
    expect(describedBy).toBeTruthy();
    await expect(page.locator(`#${describedBy}`)).toContainText('Esta versión solo se conecta');
    await expect(page.locator('.mode-indicator')).toHaveText('DEMO LOCAL');
    await expect(page.getByTestId('live-status')).toHaveText('');
    // El error no reaparece en otra pantalla.
    await goTo(page, 'Hoy');
    await expect(todayTitle(page)).toBeVisible();
    await expect(page.locator('.error-line')).toHaveCount(0);
  });

  test('tras un desbloqueo fallido el foco no se pierde', async ({ page }) => {
    await openFresh(page);
    await lockButton(page).click();
    await expect(lockTitle(page)).toBeVisible();
    await passwordField(page).fill('clave-equivocada-9');
    const submit = page.getByRole('button', { name: 'Desbloquear', exact: true });
    await submit.focus();
    await page.keyboard.press('Enter');
    await expect(page.getByRole('alert')).not.toHaveText('');
    await expect(submit).toBeFocused();
  });
});

test.describe('B10 · autobloqueo con aviso previo (2.2.1)', () => {
  test.use({ viewport: MOBILE, reducedMotion: 'reduce' });

  test('avisa un minuto antes, permite seguir, bloquea igual y conserva el borrador cifrado', async ({ page }) => {
    test.setTimeout(120_000);
    await page.clock.install({ time: new Date('2026-11-09T10:00:00') });
    await openFresh(page);
    await goTo(page, 'Mente');
    const note = page.getByLabel('Una nota para ti (opcional)');
    await note.fill(NOTE);
    await page.getByRole('button', { name: 'Ansiedad', exact: true }).click();

    const warning = page.getByRole('alert').filter({ hasText: 'se bloqueará por inactividad' });
    await expect(warning).toHaveCount(0);
    await page.clock.fastForward('09:05');
    await expect(warning).toBeVisible();
    await expect(lockTitle(page)).toHaveCount(0);
    await warning.getByRole('button', { name: 'Seguir en mi espacio' }).click();
    await expect(warning).toHaveCount(0);

    // El plazo se reinició: a los 9 minutos vuelve a avisar, todavía sin bloquear.
    await page.clock.fastForward('09:05');
    await expect(warning).toBeVisible();
    await expect(lockTitle(page)).toHaveCount(0);

    // Sin respuesta, el bloqueo ocurre igual a los 10 minutos.
    await page.clock.fastForward('01:05');
    await expect(lockTitle(page)).toBeVisible();
    await expect(warning).toHaveCount(0);
    expect(await secureStoreDump(page), 'el borrador no queda en claro').not.toContain(NOTE);

    await passwordField(page).fill(PASS);
    await page.getByRole('button', { name: 'Desbloquear', exact: true }).click();
    // Tras desbloquear la app vuelve a Hoy; el borrador espera en su pantalla.
    await expect(todayTitle(page)).toBeVisible();
    await goTo(page, 'Mente');
    await expect(note).toHaveValue(NOTE);
    await expect(page.getByRole('button', { name: 'Ansiedad', exact: true })).toHaveAttribute('aria-pressed', 'true');
  });
});

test.describe('B11 · gráficos con nombre y alternativa en texto', () => {
  test.use({ viewport: DESKTOP, reducedMotion: 'reduce' });

  test('el historial de peso y las barras semanales tienen nombre accesible y tabla', async ({ page }) => {
    await openFresh(page);
    await goTo(page, 'Mis metas');
    for (const kg of ['80', '79.5']) {
      await page.getByLabel('Registrar peso (kg)').fill(kg);
      await page.getByRole('button', { name: 'Añadir registro' }).click();
      await expect(page.getByLabel('Registrar peso (kg)')).toHaveValue('');
    }
    const chartPanel = page.locator('.chart-panel');
    await expect(chartPanel.getByRole('img', { name: /Historial de peso: 2 registros/ })).toBeVisible();
    await expect(chartPanel.locator('.chart-wrap [tabindex="0"]')).toHaveCount(0);
    await chartPanel.getByText('Ver los datos en tabla').click();
    const weights = chartPanel.getByRole('table');
    await expect(weights.locator('caption')).toHaveText('Historial de peso');
    await expect(weights.locator('tbody tr')).toHaveCount(2);
    await expect(weights).toContainText('79,5');

    await goTo(page, 'Hoy');
    await page.getByRole('button', { name: 'Nuevo registro' }).click();
    await page.getByLabel('Describe tu comida').fill('Ensalada con pollo');
    await page.getByRole('button', { name: 'Guardar registro' }).click();
    await expect(page.getByTestId('live-status')).toHaveText('Registro de comida guardado.');
    await goTo(page, 'Nutrición');
    await expect(page.getByRole('img', { name: /Registros de comida por día en los últimos 7 días/ })).toBeVisible();
    await page.getByText('Ver los datos en tabla').click();
    const week = page.getByRole('table').filter({ has: page.locator('caption', { hasText: 'Registros de comida por día (últimos 7 días)' }) });
    await expect(week.locator('tbody tr')).toHaveCount(7);
    await expect(week.locator('tbody tr').last().locator('td').last()).toHaveText('1');
  });
});

test.describe('B12 y áreas táctiles · móvil', () => {
  test.use({ viewport: MOBILE, reducedMotion: 'reduce' });

  test('B12: el temporizador de sueño se puede usar en móvil y a 320 px sin desborde', async ({ page }) => {
    await openFresh(page);
    await startPlayer(page);
    const timer = page.getByLabel('Temporizador de sueño');
    await expect(timer).toBeVisible();
    await timer.selectOption('10');
    await expect(timer).toHaveValue('10');
    await page.setViewportSize({ width: 320, height: 640 });
    await expect(timer).toBeVisible();
    const [scroll, inner] = await page.evaluate(() => [document.documentElement.scrollWidth, window.innerWidth] as const);
    expect(scroll).toBeLessThanOrEqual(inner + 1);
  });

  test('las acciones miden al menos 44×44 px', async ({ page }) => {
    test.setTimeout(120_000);
    const found: string[] = [];
    const check = async (view: string) => { found.push(...await smallTargets(page, view)); };
    await page.goto('/');
    await check('bloqueo/crear');
    await createSpace(page);
    await page.getByLabel('Cómo quieres que te llamemos').fill(NAME);
    await page.getByRole('button', { name: 'Continuar' }).click();
    await expect(page.getByRole('heading', { name: 'La seguridad primero.' })).toBeVisible();
    await check('bienvenida/2');
    await page.getByRole('button', { name: 'Continuar' }).click();
    await page.getByLabel(DISCLAIMER).check();
    await page.getByRole('button', { name: 'Entrar a mi espacio' }).click();
    await expect(todayTitle(page)).toBeVisible();

    await startPlayer(page);
    await check('mente con reproductor');
    await goTo(page, 'Hoy');
    await page.getByRole('button', { name: 'Nuevo registro' }).click();
    await check('hoy con registro abierto');
    await page.getByRole('button', { name: 'Necesito una pausa' }).click();
    await expect(page.getByRole('dialog')).toBeVisible();
    await check('espacio de calma');
    await page.keyboard.press('Escape');
    await goTo(page, 'Nutrición');
    await page.getByRole('button', { name: 'Editar mi pauta' }).click();
    await check('nutrición');
    await goTo(page, 'Mis metas');
    await page.getByRole('button', { name: 'Editar mi perfil' }).click();
    await check('mis metas');
    await page.getByRole('button', { name: 'Iniciar sesión', exact: true }).click();
    await expect(page.getByRole('heading', { name: 'Bienvenido de nuevo.' })).toBeVisible();
    await check('puerta de acceso');
    expect(found, found.join('\n')).toEqual([]);
  });
});
```

## Tarea 2 — Estilos y manifiesto: B2, B3, B4, B12, B13 y áreas táctiles

**Archivos:** `src/styles/global.css`, `public/manifest.webmanifest`. Solo CSS y JSON: sin cambios de marcado.

- **B13:** quitar la clave `orientation` del manifiesto (el resto queda igual, en una línea).
- **B3:** en `global.css:3` y `:158`, el borde de `input:not([type=range],[type=checkbox],[type=file]),textarea,select` y de
  `.restore-form input[type=file]` pasa de `#35404d` a `#75839a`.
- **B4:** `input::placeholder,textarea::placeholder{color:#9aa7b8}`.
- **B2:** `.file-input:has(input:focus-visible),.file-drop:has(input:focus-visible){outline:2px solid #10b981;outline-offset:3px}`
  (`:has()` es Baseline ampliamente disponible: sin alternativa). Sin foco de teclado en el `input`, la etiqueta no lleva `outline`.
- **B12:** eliminar `.player-options label{display:none}` del bloque `@media(max-width:680px)`; el reproductor ya envuelve
  (`flex-wrap:wrap`). A 320 px de ancho no debe haber desborde horizontal.
- **Áreas táctiles:** un bloque nuevo `@media (max-width:680px),(pointer:coarse){…}` que deje en ≥ 44×44 px todo
  `button`, `select`, `summary`, `input[type=range]`, y la etiqueta de toda casilla y de todo selector de archivo
  (`label:has(input[type=checkbox])`, `.file-input`). Punto de partida:
  `button,select,summary,input[type=range],.file-input,label:has(input[type=checkbox]){min-height:44px}` ·
  `button{min-width:44px}` · `.player-controls button.player-play,.remove-photo,.icon-button{width:44px;height:44px}` ·
  `.text-link{display:inline-flex;align-items:center}`. Ajustar lo que la prueba siga marcando. No cambiar el aspecto en escritorio.
- Además, fuera del `@media`: `.btn{min-height:44px}` (hoy mide 42–43).

**Verificación:**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh a11y-aa 2 'PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH E2E_PORT=4527 npx playwright test e2e/wcag-aa.e2e.ts --grep "B12:|las acciones miden"'
```

Salida esperada: `2 passed`. (Los casos B2 y B3/B4 dependen de las etiquetas de la Tarea 3 y se verifican ahí.)
Commit: `fix(a11y): contraste de campos, foco en selectores de archivo, temporizador en móvil y áreas táctiles`.

## Tarea 3 — Foco no tapado, etiquetas y estado sin color: B1, B5, B6, B7

**Archivos:** `src/hooks/useFixedBottomInset.ts` (nuevo), `src/components/App.tsx`, `src/components/views/Today.tsx`,
`src/components/views/Nutrition.tsx`, `src/components/views/Mind.tsx`, `src/styles/global.css`.

- **B1.** CSS: `html{scroll-padding-bottom:var(--fixed-bottom,0px)}`. Hook `useFixedBottomInset(): void`, llamado en `Shell`:
  mide los elementos `.audio-player` y `.bottom-nav` visibles (`display` distinto de `none`) y escribe en
  `document.documentElement.style` la propiedad `--fixed-bottom` = `innerHeight − (menor top de los visibles) + 8` px
  (`0px` si no hay ninguno). Recalcula al montar, en `resize`, con un `ResizeObserver` sobre ambos y en cada `focusin`.
  Además, en `focusin` (dentro de `requestAnimationFrame`): si el objetivo no está dentro de lo fijo y su caja (la de su
  `<label>` si es `input[type=file]`) queda bajo ese límite, `window.scrollBy({top: Math.min(box.bottom − límite, box.top), behavior:'instant'})`;
  si queda por encima del borde superior (`box.top < 0`), `window.scrollBy({top: box.top, behavior:'instant'})`. Al desmontar
  quita los escuchas y la propiedad. (Prototipo medido en Chrome: con `scroll-padding` solo quedan 1–2 tapados; con el ajuste en `focusin`, 0 en 1280×800, 390×844 y 320×256.)
- **B5.** `Today.tsx:24`: `<label htmlFor="meal-desc">Describe tu comida</label>` visible sobre el `textarea id="meal-desc"`
  (ocupa toda la fila de `.quick-form`). `Nutrition.tsx:24`: `<label htmlFor="album-pass">Contraseña del álbum</label>` visible
  sobre el `input id="album-pass"`, sin romper la fila `.vault-unlock`. `Mind.tsx:17`: cada grupo pasa a
  `<fieldset className="choice-group"><legend className="field-title">Estado predominante</legend>…</fieldset>` (y «Contexto
  <span className="muted micro">(opcional)</span>»); `.choice-group{border:0;padding:0;margin:0;min-width:0}`. No queda ningún
  `<label>` sin `for` y sin control dentro.
- **B6.** `App.tsx:40,42`: `aria-current={tab===n.id?'page':undefined}` en los botones de ambas navegaciones (se conserva
  `selected`). Marca no cromática con `box-shadow` (la prueba exige `box-shadow` ≠ `none` en la actual y `none` en las demás):
  `.side-link[aria-current="page"]{box-shadow:inset 3px 0 0 #10b981}` y `.bottom-nav button[aria-current="page"]{box-shadow:inset 0 3px 0 #55e1ad;font-weight:800}`.
- **B7.** El ícono `Check` (lucide, `aria-hidden="true"`) se dibuja **solo** cuando el botón está elegido: en el hábito
  (`Today.tsx:23`, hoy se dibuja siempre), en el ánimo y en las etiquetas (`Mind.tsx:17`). Un botón no elegido no contiene
  ningún `<svg>`; uno elegido contiene exactamente uno. Estilo de elegido: `border:2px solid #34d399` y fondo opaco
  (`.habit-button.active{background:#14342b}`, `.mood-option.selected{background:#193e32}`, `.chip.active{background:#18372d}`),
  compensando 1 px de `padding` para que el botón no cambie de tamaño; `font-weight:800`.

**Verificación:**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh a11y-aa 3 'PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH E2E_PORT=4527 npx playwright test e2e/wcag-aa.e2e.ts --grep "B1 ·|B2:|B3 y B4|B5:|B6:|B7:|las acciones miden"'
```

Salida esperada: `11 passed`. Commit: `fix(a11y): foco no tapado por lo fijo, etiquetas visibles y estado sin depender del color`.

## Tarea 4 — Confirmaciones y errores anunciados, y foco tras un envío fallido: B8, B9

**Archivos:** `src/context/AppContext.tsx`, `src/components/App.tsx`, `src/components/views/Goals.tsx`,
`src/components/views/Mind.tsx`, `src/components/views/Today.tsx`, `src/components/LockScreen.tsx`,
`src/components/AuthGate.tsx`, `src/styles/global.css`.

- **B8.** Anunciador de la decisión 2. Se llama a `announce` cuando el guardado ocurrió: diario (`Mind.tsx:13`), comida
  (`Today.tsx:16`, en las dos ramas que llaman a `addFood`), peso y conexión. Para el peso, `addWeight` pasa a
  `(w:number)=>Promise<boolean>` (`true` si se guardó; el `catch` actual devuelve `false`) y `Goals.tsx:51` anuncia solo con `true`.
- **B9.** `saveSettings` pasa a `(s:AppSettings)=>string|null`: devuelve el texto del rechazo, o `null` si aplicó; ante un
  rechazo **ya no** llama a `setError` (el `useEffect` inicial de `AppContext.tsx:143` no cambia). `Goals.tsx:31`: con rechazo
  no pone «Guardado», guarda el texto en un estado local y lo pinta **dentro** de `.settings-form` como
  `<p id="conn-error" role="alert" className={connError?'error-line':'lock-alert'}>{connError}</p>` (siempre presente, patrón de
  `#pass-error` en `Goals.tsx:57`; ocupa toda la fila de la grilla); el campo URL recibe `aria-invalid="true"`,
  `aria-describedby="conn-error"` y el foco (ref). Sin rechazo: limpia el error, «Guardado» como hoy y `announce('Conexión guardada.')`.
  El error se limpia al volver a enviar. `setAudioEnabled` ignora el valor devuelto.
- **Foco.** En `LockScreen.tsx:63,78,98` y `AuthGate.tsx:20,21`, `disabled={busy}` se reemplaza por `aria-disabled={busy}` y
  cada manejador empieza con `if(busy)return;` (el botón sigue enfocable y no reenvía). CSS:
  `button[aria-disabled="true"]{opacity:.42;cursor:not-allowed}`. No tocar los demás `disabled` (los que dependen de datos, no de `busy`).

**Verificación:**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh a11y-aa 4 'PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH E2E_PORT=4527 npx playwright test e2e/wcag-aa.e2e.ts --grep "B8:|B9:|desbloqueo fallido"'
```

Salida esperada: `3 passed`. Commit: `fix(a11y): confirmaciones en región viva, error de conexión en su formulario y foco tras envíos fallidos`.

## Tarea 5 — Gráficos con nombre y alternativa en texto: B11

**Archivos:** `src/components/views/Goals.tsx`, `src/components/views/Nutrition.tsx`, `src/styles/global.css` (solo si hace falta).
Seguir el patrón de `src/components/MindCharts.tsx:45-48`.

- **Peso** (`Goals.tsx:50`): `<div className="chart-wrap" role="img" aria-label={…}>` con
  `Historial de peso: ${n} registros entre el ${fmtDate(primero.date)} y el ${fmtDate(último.date)}. Último registro: ${kg} kg. Los valores están en la tabla de datos.`;
  `<LineChart … accessibilityLayer={false}>`; debajo, dentro del mismo `Panel` `.chart-panel` y solo cuando hay gráfica,
  `<details className="chart-data"><summary>Ver los datos en tabla</summary><div className="table-scroll"><table className="data-table">`
  con `<caption>Historial de peso</caption>`, columnas «Fecha», «Peso (kg)», «Media móvil (3)» y una fila por registro; números con
  `toLocaleString('es-CL',{minimumFractionDigits:1,maximumFractionDigits:2})` (79.5 → «79,5»). Es la única tabla de `.chart-panel`.
- **Barras semanales** (`Nutrition.tsx:22`): `.adherence-bars` recibe `role="img"` y
  `aria-label="Registros de comida por día en los últimos 7 días: <día en palabras> <n>, …"` (día con
  `toLocaleDateString('es-CL',{weekday:'long'})`); debajo un `<details className="chart-data">` con «Ver los datos en tabla» y una tabla
  `<caption>Registros de comida por día (últimos 7 días)</caption>`, columnas «Día» y «Registros», 7 filas en orden cronológico
  (la última es hoy; su última celda es el número de registros de hoy). El cálculo de los 7 días se hace una sola vez y lo usan las barras y la tabla.

**Verificación:**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh a11y-aa 5 'PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH E2E_PORT=4527 npx playwright test e2e/wcag-aa.e2e.ts --grep "B11 ·"'
```

Salida esperada: `1 passed`. Commit: `fix(a11y): nombre accesible y tabla de datos para el historial de peso y las barras semanales`.

## Tarea 6 — Autobloqueo con aviso previo y borrador conservado: B10

**Archivos:** `src/lib/idleLock.ts` (nuevo), `src/lib/drafts.ts` (nuevo), `src/components/App.tsx`,
`src/context/AppContext.tsx`, `src/components/views/Mind.tsx`, `src/components/views/Today.tsx`, `src/styles/global.css`.

**Contratos exactos:**

```ts
// src/lib/idleLock.ts
export const IDLE_LOCK_MS = 10 * 60 * 1000;
export const IDLE_WARNING_MS = 60 * 1000;
export type IdlePhase = 'active' | 'warning' | 'locked';
/** Fase según los ms sin actividad. Negativo (reloj atrasado) = 'active'; NaN = 'locked' (ante la duda, bloquear). */
export function idlePhase(idleMs: number): IdlePhase;

// src/lib/drafts.ts
import type { Mood } from '../types/domain';
export interface JournalDraft { stress: number; sleep: number; energy: number; cravings: number; mood: Mood; tags: string[]; note: string }
export interface Drafts { journal?: JournalDraft; meal?: string }
/** Valida lo leído del almacén cifrado. Diario válido: los cuatro niveles enteros de 1 a 5, `mood` en MOODS
 * (src/lib/journal.ts), `tags` lista de textos y `note` texto (se recorta a 600). `meal`: texto (se recorta a 2000).
 * Lo inválido se descarta por separado; cualquier otra clave se ignora. */
export function parseDrafts(raw: unknown): Drafts;
/** Hay algo que conservar solo si se escribió texto: nota del diario o descripción de comida no vacías. */
export function hasDraft(drafts: Drafts): boolean;
```

**Comportamiento:**

- `App.tsx`: se elimina la constante local y se importa de `../lib/idleLock`. El efecto de `App.tsx:24-34` conserva el
  intervalo de 30 s y el `visibilitychange` (ahora deciden con `idlePhase(Date.now()-last)`: `'locked'` → `lockNow()`,
  `'warning'` → mostrar el aviso) y **agrega** dos `setTimeout` que se rearman en cada actividad (`pointerdown`/`keydown`):
  uno a `IDLE_LOCK_MS-IDLE_WARNING_MS` que muestra el aviso y otro a `IDLE_LOCK_MS` que vuelve a evaluar y bloquea.
  Cualquier actividad oculta el aviso y reinicia el plazo completo. No usar un sondeo más frecuente que el de 30 s.
- El aviso, mientras está visible, se pinta en toda pantalla desbloqueada (app, bienvenida y puerta de acceso):
  `<div className="idle-warning" role="alert"><p>Tu espacio se bloqueará por inactividad en menos de un minuto.</p><button type="button" className="btn btn-primary">Seguir en mi espacio</button></div>`.
  Sin cuenta regresiva dentro del `role="alert"` (se volvería a anunciar cada segundo). Estilo: banda fija arriba, centrada,
  `z-index` mayor que `.panic-overlay` (100), con los colores de `.panel`; botón ≥ 44 px. El botón solo necesita existir:
  su `pointerdown` ya cuenta como actividad. Al bloquear, el aviso desaparece.
- Borradores (cifrados): el contexto expone `getDraft<K extends keyof Drafts>(key:K):Drafts[K]|undefined` y
  `setDraft<K extends keyof Drafts>(key:K,value:Drafts[K]|undefined):void`, sobre una `ref` (sin re-render).
  - `Mind.tsx`: el estado inicial del formulario sale de `getDraft('journal')` si existe; en cada cambio,
    `setDraft('journal', nota no vacía ? {stress,sleep,energy,cravings,mood,tags:selected,note} : undefined)`; al guardar, `setDraft('journal',undefined)`.
  - `Today.tsx`: `desc` inicial = `getDraft('meal') ?? ''` y `showQuick` inicial = `Boolean(getDraft('meal'))`; en cada cambio
    `setDraft('meal', desc.trim()?desc:undefined)`; al guardar, `undefined`.
  - `lockNow` (`AppContext.tsx:109`): si `hasDraft(ref)`, primero `healthStore.set('drafts', ref)` y, termine bien o mal
    (`.catch(()=>{}).finally(...)`), ejecuta el bloqueo actual; después vacía la `ref`. Sin borrador, bloquea de inmediato como hoy.
    Un fallo al guardar el borrador nunca impide bloquear.
  - Al desbloquear (donde hoy se cargan los registros, antes de `setLocked(false)`): `parseDrafts(await healthStore.get<unknown>('drafts',null))`;
    si `hasDraft`, se copia a la `ref` y se borra del almacén (`healthStore.remove('drafts')`, sin bloquear la entrada si falla).
    Así el borrador solo existe guardado mientras el espacio está bloqueado. Al desbloquear la app vuelve a Hoy
    (`AppContext.tsx:148`, no se cambia): el borrador del diario espera en Mente y el de comida reabre el formulario en Hoy.

**Verificación:**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh a11y-aa 6 'PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH npx vitest run tests/wcag-aa.test.ts && PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH E2E_PORT=4527 npx playwright test e2e/wcag-aa.e2e.ts --grep "B10 ·"'
```

Salida esperada: vitest `Tests  12 passed (12)` y Playwright `1 passed`.
Commit: `fix(a11y): aviso previo al autobloqueo con opción de seguir y borrador conservado cifrado`.

## Verificación final (todas con `verificar.sh a11y-aa final '<comando>'`, una por vez, en este orden)

1. `PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH npm run check` → 0 errores (`astro check` y `tsc --noEmit`).
2. `PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH npm test` → todos los archivos en verde (50 existentes + `wcag-aa.test.ts`).
3. `PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v24.22.0/bin:$PATH E2E_PORT=4527 npx playwright test`
   → suite E2E completa en verde: las 17 pruebas de `e2e/wcag-aa.e2e.ts` y **todas las existentes** (axe sigue en 0;
   `e2e/accesibilidad.e2e.ts` no se modifica). Si una prueba existente falla por un cambio de este plan, se corrige el código, no la prueba;
   la única excepción admitida es un selector existente que apunte a marcado que este plan cambia a propósito, y se deja anotada en el mensaje del commit.
4. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgos altos.

Criterios de aceptación globales: nada de `localStorage`/`sessionStorage` nuevo; ningún texto de salud en claro fuera
del almacén cifrado (`tests/no-plaintext-health.test.ts` sigue verde); sin dependencias nuevas; sin desborde horizontal a 320 px.

## Fuera de alcance

- Tema claro, rediseño de pantallas o pantallas nuevas.
- Mantener el audio sonando con el espacio bloqueado (hoy el bloqueo desmonta el reproductor): cambia qué se ve en la
  pantalla de bloqueo y se decide aparte. Con el aviso y «Seguir en mi espacio» se cumple 2.2.1.
- `src/services/vault/**`, sincronización, `backend-kit/`, `.github/`, `vendor/`, CSP y cabeceras.
- `TimeLapse.tsx`, `Onboarding.tsx`, `ProfileEditor.tsx`, `ConsentPanel.tsx`, `RecoveryCheck.tsx`, `PanicOverlay.tsx`
  y `MindCharts.tsx` (solo los alcanzan las reglas CSS globales de áreas táctiles).
- Push, PR, merge y despliegue.

PLAN_LISTO
