# Plan: el sitio Astro (PR #31) sigue la línea original de Hefesto (AL-01)

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-astro-linea` · rama
`feature/astro-linea-original`, creada desde `origin/feature/claude-sitio-astro` (PR #31, borrador), HEAD
`3f8340af70226cf2f947344c5b58b42cccdad0e4`. Viene de la orden de César (1-dic): «deben seguir todas las plataformas
la línea original de Hefesto». La línea es la de `https://hefesto-studio.cl/` (captura del 1-dic).

## DEPENDENCIAS (leer primero)

1. **Tarea 1 BLOQUEADA hasta que dev-2c entregue los tokens del kit `hefesto-laravel-ui`.** Decisión de César
   (1-dic): la **marca** (paleta, tema oscuro y tipografía) es la del sitio, con la **estructura y las animaciones**
   del artifact. Los tokens los publica el kit (dev-2c) y el portal **solo consume `var(--hf-*)`**. **No se
   vendoriza el `hefesto.css` del artifact ni se prueba su sha256**: su paleta (verde azulado y ámbar) no es la que se
   eligió. La fuente de tokens es el archivo que publique el kit; ningún valor de color se escribe ni se fija en un
   test: los tests lo leen del archivo del kit. Quien construye no inventa ni «aproxima» tokens: si el archivo no
   está, para en la Tarea 1 y lo reporta (el test de la Tarea 1 falla con ese mensaje a propósito). Las Tareas 2, 3 y
   5 dependen de 1 (contraste y estructura se miden con los valores del kit); la 4 depende además del punto 2.
2. **Tarea 4 BLOQUEADA hasta que se fusione el carril `textos-sin-fecha-21719`** (cambia los textos de origen en
   `lang/`; es de otra sesión). Este plan **no edita `lang/`**.

Todo el trabajo es dentro de `frontend-astro/`.

La línea, en una frase: fondo casi negro como tema principal y tema claro derivado de la sección crema; coral en
botones primarios, en la palabra destacada del titular y en las cifras; titulares en dos líneas con la segunda gris;
etiquetas «eyebrow» en mono mayúsculas; tarjetas oscuras con borde fino; pie con la marca gigante. **Sin paleta,
tipografía ni componentes propios**: lo que el kit no tenga se le pide a dev-2c (lista en «Fuera de alcance»), no
se inventa.

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>` (con `git add -f` para lo que esté bajo `.superpowers/`). Nada de push, PR ni merge.
- No leer `.env`. No tocar nada fuera de este worktree ni de las rutas que nombra cada tarea: ni la skill del
  arquitecto, ni sus scripts, ni `~/.local/state/`, ni `resources/` ni `lang/` (son del sitio Blade, de la consola y
  de otro carril).
- Todo lo pesado (`npm run build`, `npm run check`, vitest, Playwright, escáneres) va por
  `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`** ni ninguna otra variable de carga-segura:
  si la cola no avanza, espera. Un trabajo pesado a la vez.
- No agregues dependencias (ninguna). No toques `package-lock.json`.
- No edites `src/styles/hefesto-tokens.css` después de copiarlo del kit. Si hace falta otro token, es una petición a
  dev-2c, no una edición.
- No cambies ninguna aserción de los tests de aceptación; si crees que una está mal, para y repórtalo. Lo único que
  se ajusta, en un solo lugar y cuando dev-2c entregue, son las dos constantes marcadas `CONFIRMAR-CON-DEV-2C` de
  `tests/ayuda-linea.ts`.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.

## Diagnóstico

Estado medido en `3f8340a`. Lo bueno primero: el Astro es un port del diseño aprobado del sitio Blade, así que la
estructura visual (portada, secciones numeradas, planes, pie con marca) ya se parece a la captura. Lo que falla es
**de dónde salen los valores** y unas cuantas reglas de la línea.

Desviaciones (archivo:línea, valor actual, destino):

1. **La paleta no es la del kit.** `src/styles/sitio.css:31` importa `../../../resources/css/hefesto-identidad.css`
   (tokens `--hs-*`, 60+ colores literales propios: `#101110`, `#ff744b`, `#f0f0e8`…, `hefesto-identidad.css:32-180`)
   y `:34-51` los reexporta como `--sitio-*`. Destino: los tokens `--hf-*` que publica el kit `hefesto-laravel-ui`
   (dev-2c); el portal solo consume `var(--hf-*)`. El sitio quedó acoplado a un
   archivo de la consola y del sitio Blade; si ese cambia, el Astro cambia sin que nadie lo vea.
2. **La hoja de componentes también es ajena.** `sitio.css:28` importa `../../../resources/css/sitio/studio.css`
   (1.450 líneas de componentes propios: `.btn`, `.hero`, `.plan-card`, `.section-label`…). Hoy no tiene colores
   literales (todo `--hs-*`), así que se conserva como **capa provisional** apuntando a tokens del kit, hasta que
   dev-2c entregue equivalentes. No se edita (es de `resources/`).
3. **El tema por omisión es el claro.** `src/layouts/Base.astro:37` pone `<html lang>` sin atributo de tema;
   `Base.astro:41` declara `color-scheme: light dark`; `public/tema.js:16-19` solo escribe `data-tema` si hay
   elección guardada; `src/scripts/sitio.ts:20-26` cae en `'sistema'`; `hefesto-identidad.css:133` sigue
   `prefers-color-scheme`. Un visitante con el sistema en claro ve el sitio claro. La línea es **oscuro por omisión**
   (la captura es oscura de punta a punta salvo la sección crema). Destino: `<html data-hf-theme="dark">` fijo en el
   HTML, claro solo por elección explícita (`data-hf-theme="light"`).
4. **Tres opciones de tema.** `src/components/Cabecera.astro:89` y `:105` ofrecen «Sistema». Con oscuro por
   omisión sobra: quedan Claro y Oscuro. El atributo es el que fije el kit (provisional `data-hf-theme`, constante `CONFIRMAR-CON-DEV-2C`), no
   `data-tema` (`sitio.ts:32-34`, `e2e/sitio.e2e.ts:44,101-113`).
5. **Tipografía propia.** `sitio.css:59-60`: `--font-sans: Arial, Helvetica…`, `--font-mono: 'Courier New'…`.
   Destino: las fuentes `var(--hf-…)` del kit (sans y mono). Si el kit no trae los archivos de
   fuente, se piden a dev-2c.
6. **Titulares sin segunda línea gris.** Todos los `h2.section-title` se escriben `{titulo_1}<br />{titulo_2}` sin
   marcar la segunda línea: `components/secciones/Plataforma.astro:37-40`, y el mismo patrón en `Estudio.astro:30`,
   `Proyectos.astro:30`, `Experiencia.astro:51`, `Proceso.astro:18`, `SeccionPlanes.astro:31`, `Preguntas.astro:43`,
   `Integraciones.astro:29`. El kit no trae una clase de titular; `.section-title` (`studio.css:62-67`) no pinta la
   segunda línea. Destino: `<span class="titular-2">` con el gris atenuado del kit (`--sitio-atenuado`); el contraste ≥ 4,5 se mide en el test con los
   valores del kit, en los dos temas.
7. **Cierre sin palabra coral dentro de la segunda línea.** `secciones/Contacto.astro:33-36`: `titulo_2` y un `<span>`
   suelto que `studio.css:1167` pinta con `--hs-acento-texto`. Destino: la segunda línea es `titular-2` y la palabra
   destacada `class="coral"` dentro de ella.
8. **CTA de la cabecera blanco, no coral.** `Cabecera.astro:92`: `btn btn-light header-cta` (`studio.css:93-97`,
   fondo `--hs-pestana`, casi blanco). En el menú móvil el mismo CTA sí es `btn-primary` (`Cabecera.astro:101`):
   inconsistente. Destino: `btn btn-primary` en los dos, coral.
9. **El botón primario pierde el coral en tema claro.** `studio.css:85-91` pinta `.btn-primary` con
   `--hs-acento-texto`, un tono propio que cambia por tema. Destino: relleno coral y su texto oscuro, ambos
   tokens del kit (`--sitio-coral` / `--sitio-sobre-coral`), con contraste ≥ 4,5 calculado en el test. Se
   sobrescribe `.btn-primary` en `sitio.css`.
10. **Coral como texto en tema claro.** El kit puede no entregar un coral que contraste ≥ 3:1 (grande) sobre el fondo
    claro. Si no lo trae, en claro la palabra destacada y las cifras usan el color de texto principal, con la
    marca `FALTA-KIT`, y se pide a dev-2c (el test de contraste lo detecta).
11. **La sección crema no existe en el kit.** `--hs-papel*` (`hefesto-identidad.css:48-52`, `Estudio` en
    `studio.css:764`) puede no tener token equivalente en el kit (la línea pide el claro derivado de la crema). Se
    alinea al token más cercano con la marca `FALTA-KIT` y se pide el crema.
12. **Mocks de producto y de proyectos con paleta propia.** `--hs-vista*`, `--hs-maqueta*`, `--hs-barra*`
    (`hefesto-identidad.css:53-74`) pintan la vista ilustrativa de la Plataforma y las tres maquetas de Proyectos.
    Si el kit no tiene ese vocabulario, se mapean a sus superficies y bordes con `FALTA-KIT` y se pide a
    dev-2c el componente «vitrina de producto».
13. **Pie.** `components/Pie.astro:56` ya tiene la marca gigante (`.footer-word`, `studio.css:1213-1224`, texto por
    `::before`, decorativa y `aria-hidden`): cumple la línea. Solo cambia su color a tokens del kit (`--hs-pie-firma`
    → el token de superficie del kit).
14. **Eyebrow mono mayúsculas.** `Hero.astro:28` y `Contacto.astro:32` usan `mono eyebrow` y `section-label mono`
    (`studio.css:19-34`): cumple. Se agrega un test para que no se pierda.
15. **Copia sobre la Ley 21.719.** Decisión de César (1-dic): la ley se **mantiene** en el texto con «entra en vigencia
    el 15 de octubre de 2027» y «ya estamos preparados»; se bloquea «rige desde 2026», «ya rige» y la Agencia como
    obligación actual. Hallazgos en `3f8340a`:
    - `src/fixtures/contenido-es.json:4277` y `contenido-en.json:4277` (`pie.ley`, **sale en el pie de todas las
      páginas**, `Pie.astro:34`): dicen «se tratan según la Ley 21.719» / «processed under Chilean Law 21,719», sin la
      fecha de entrada en vigencia ni la Ley 19.628. Quedan desactualizados frente al texto aprobado.
    - `contenido-es.json:2396` y `contenido-en.json:2396` (`experiencia.privacidad_texto`): «orientadas a la Ley N°
      21.719». El texto aprobado vive en la clave `experiencia.privacidad_nota`.
    - No hay textos que digan «rige», «ya rige», «vigente» con esa ley, fecha de 2026 ni la Agencia como obligación
      (revisado en `src/`, `fixtures/*.json`, `public/`). Estos textos vienen de `lang/`, que cambia el carril
      `textos-sin-fecha-21719`; aquí solo se regeneran los fixtures y se agrega una guardia (Tarea 4).

Tests que ya existen y se ven afectados: `tests/legal-y-tema.test.ts:14-56` lee `hefesto-identidad.css` (se
reemplaza por los tests nuevos, Tarea 5); `e2e/sitio.e2e.ts:44,98-121` usa `data-tema` y «Sistema» (se reescribe,
Tarea 2; no se corre en esta pausa de la máquina, pero debe quedar correcto).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón? **Adapter**, en pequeño: la capa `--hs-*` y `--sitio-*` de `sitio.css` adapta
  los tokens del kit (`--hf-*`) a lo que ya consumen `studio.css` y los componentes, sin tocar a ninguno de los dos.
  Es lo que permite cambiar la fuente de los tokens sin reescribir 1.450 líneas ajenas. Nada más: sin fábricas ni
  jerarquías.

## Tarea 1 (BLOQUEADA hasta dev-2c): los tokens del kit y la hoja del sitio apuntando a ellos

### Test de aceptación (archivos nuevos `frontend-astro/tests/ayuda-linea.ts` y `frontend-astro/tests/linea-original-tokens.test.ts`, crearlos tal cual y sin cambiarles ninguna aserción)

`tests/ayuda-linea.ts`:

```ts
import { existsSync, readdirSync, readFileSync, statSync } from 'node:fs';
import { join } from 'node:path';
import { fileURLToPath } from 'node:url';

export const SITIO = fileURLToPath(new URL('../', import.meta.url));
export const REPO = fileURLToPath(new URL('../../', import.meta.url));
/** Copia, byte a byte, de la hoja de tokens que publica el kit hefesto-laravel-ui (dev-2c). */
export const TOKENS = join(SITIO, 'src/styles/hefesto-tokens.css');
export const SITIO_CSS = join(SITIO, 'src/styles/sitio.css');
export const STUDIO_CSS = join(REPO, 'resources/css/sitio/studio.css');
export const DIST = join(SITIO, 'dist');
/** CONFIRMAR-CON-DEV-2C: atributo de <html> con el que el kit elige el tema. */
export const ATRIBUTO_TEMA = 'data-hf-theme';
/** CONFIRMAR-CON-DEV-2C: valores de ese atributo para oscuro y claro. */
export const VALOR_OSCURO = 'dark';
export const VALOR_CLARO = 'light';

export const leer = (ruta: string): string => readFileSync(ruta, 'utf8');

export function exigirKit(): void {
    if (!existsSync(TOKENS)) {
        throw new Error('BLOQUEADO: falta src/styles/hefesto-tokens.css; lo entrega dev-2c (kit hefesto-laravel-ui). No se inventa.');
    }
}

export function listar(ruta: string, patron: RegExp): string[] {
    if (!existsSync(ruta)) return [];
    if (statSync(ruta).isFile()) return patron.test(ruta) ? [ruta] : [];
    return readdirSync(ruta).flatMap((nombre) => listar(join(ruta, nombre), patron));
}

type Regla = { selector: string; props: Record<string, string> };

/** Las reglas «selector { --x: valor; }» sin anidar de una hoja (también las de dentro de @media). */
export function reglas(css: string): Regla[] {
    const sinComentarios = css.replace(/\/\*[\s\S]*?\*\//g, '');
    return [...sinComentarios.matchAll(/([^{}]+)\{([^{}]*)\}/g)].map(([, selector = '', cuerpo = '']) => ({
        selector: selector.trim(),
        props: Object.fromEntries([...cuerpo.matchAll(/(--[a-z0-9-]+)\s*:\s*([^;}]+)/gi)].map(([, k = '', v = '']) => [k, v.trim()])),
    }));
}

const atributo = (valor: string): RegExp => new RegExp(`\\[\\s*${ATRIBUTO_TEMA}\\s*=\\s*["']${valor}["']\\s*\\]`);
const esRaiz = (s: string): boolean => s === ':root';
const esTema = (s: string, valor: string): boolean => atributo(valor).test(s) && !/:not\(/.test(s);

/** Las propiedades personalizadas de una hoja para un tema: `:root` y, en oscuro, el selector del atributo. */
export function propsDe(css: string, tema: 'light' | 'dark'): Record<string, string> {
    const salida: Record<string, string> = {};
    for (const r of reglas(css)) {
        if (esRaiz(r.selector) || (tema === 'dark' && esTema(r.selector, VALOR_OSCURO)) || (tema === 'light' && esTema(r.selector, VALOR_CLARO))) {
            Object.assign(salida, r.props);
        }
    }
    return salida;
}

/** Los tokens que ve la página en un tema: el kit y, encima, la capa de adaptación de sitio.css. */
export function mapaDeTema(tema: 'light' | 'dark'): Record<string, string> {
    exigirKit();
    return { ...propsDe(leer(TOKENS), tema), ...propsDe(leer(SITIO_CSS), tema) };
}

const ALIAS = /^var\((--[a-z0-9-]+)\)$/;

export function resolver(nombre: string, mapa: Record<string, string>, nivel = 0): string {
    const valor = mapa[nombre];
    if (valor === undefined) throw new Error(`token ${nombre} sin definir`);
    if (nivel > 12) throw new Error(`ciclo en ${nombre}`);
    const alias = ALIAS.exec(valor);
    return alias ? resolver(alias[1] ?? '', mapa, nivel + 1) : valor;
}

/** El último token de la cadena de alias (el que tiene el valor). */
export function origen(nombre: string, mapa: Record<string, string>, nivel = 0): string {
    const alias = ALIAS.exec(mapa[nombre] ?? '');
    if (nivel > 12) throw new Error(`ciclo en ${nombre}`);
    return alias ? origen(alias[1] ?? '', mapa, nivel + 1) : nombre;
}

function luminancia(hex: string): number {
    if (!/^#[0-9a-f]{6}$/i.test(hex)) throw new Error(`el kit debe dar #rrggbb para medir contraste, dio: ${hex}`);
    const [r = 0, g = 0, b = 0] = [1, 3, 5]
        .map((i) => parseInt(hex.slice(i, i + 2), 16) / 255)
        .map((c) => (c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4));
    return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}

/** Razón de contraste WCAG 2.x. */
export function contraste(a: string, b: string): number {
    const [x = 0, y = 0] = [luminancia(a), luminancia(b)].sort((m, n) => n - m);
    return (x + 0.05) / (y + 0.05);
}
```

`tests/linea-original-tokens.test.ts`:

```ts
import { readFileSync } from 'node:fs';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import {
    ATRIBUTO_TEMA, contraste, exigirKit, leer, listar, mapaDeTema, origen, propsDe, resolver, SITIO, SITIO_CSS, STUDIO_CSS, TOKENS,
} from './ayuda-linea';

const COLOR_LITERAL = /#[0-9a-fA-F]{3,8}\b|\brgba?\(|\bhsla?\(/;

describe('la fuente de los tokens es la hoja que publica el kit', () => {
    it('la hoja del kit está en el portal y define tokens --hf-* para los dos temas', () => {
        exigirKit();
        const css = leer(TOKENS);
        const claro = propsDe(css, 'light');
        const oscuro = propsDe(css, 'dark');
        expect(Object.keys(claro).filter((k) => k.startsWith('--hf-')).length).toBeGreaterThanOrEqual(15);
        expect(Object.keys(oscuro).filter((k) => k.startsWith('--hf-')).length).toBeGreaterThanOrEqual(5);
    });

    it('sitio.css importa la hoja de tokens del kit y ya no la identidad propia de resources/', () => {
        const css = leer(SITIO_CSS);
        expect(css).toMatch(/@import\s+['"]\.\/hefesto-tokens\.css['"]/);
        expect(css).not.toMatch(/hefesto-identidad/);
        expect(css).not.toMatch(/prefers-color-scheme/);
    });

    it('no hay colores literales fuera de la hoja de tokens del kit (css, js públicos y studio.css)', () => {
        const rutas = [...listar(join(SITIO, 'src'), /\.(css|js)$/), join(SITIO, 'public/tema.js'), STUDIO_CSS].filter((r) => r !== TOKENS);
        expect(rutas.length).toBeGreaterThanOrEqual(3);
        expect(rutas.filter((ruta) => COLOR_LITERAL.test(leer(ruta)))).toEqual([]);
    });

    it('los .astro y .tsx no pintan con colores literales ni con valores arbitrarios de Tailwind', () => {
        const pinta = /(?:color|background|fill|stroke|border|outline)[^;\n]{0,40}(?:#[0-9a-fA-F]{3,8}\b|rgba?\(|hsla?\()|\[#[0-9a-fA-F]{3,8}\]/i;
        const rutas = listar(join(SITIO, 'src'), /\.(astro|tsx)$/);
        expect(rutas.length).toBeGreaterThan(20);
        expect(rutas.filter((ruta) => pinta.test(leer(ruta)))).toEqual([]);
    });

    it('la tipografía viene del kit', () => {
        const css = leer(SITIO_CSS);
        expect(css).toMatch(/--font-sans:\s*var\(--hf-[a-z0-9-]+\)/);
        expect(css).toMatch(/--font-mono:\s*var\(--hf-[a-z0-9-]+\)/);
        expect(css).not.toMatch(/Arial|Courier/);
    });
});

describe('la capa de adaptación solo apunta a tokens', () => {
    const sitio = leer(SITIO_CSS);
    const adaptados = Object.entries(propsDe(sitio, 'light')).filter(([k]) => /^--(hs|sitio)-/.test(k));
    const delKit = new Set([...Object.keys(propsDe(leer(TOKENS), 'light')), ...Object.keys(propsDe(leer(TOKENS), 'dark'))]);

    it('hay una capa --hs-* y --sitio-*', () => {
        expect(adaptados.length).toBeGreaterThan(40);
    });

    it.each(adaptados)('%s no trae un valor propio (%s)', (nombre, valor) => {
        const esAlias = /^var\(--(hf|hs|sitio)-[a-z0-9-]+\)$/.test(valor);
        const esMezcla = /^color-mix\(/.test(valor) && !COLOR_LITERAL.test(valor) && /var\(--hf-/.test(valor);
        expect(esAlias || esMezcla, `${nombre}: ${valor}`).toBe(true);
    });

    it('todo var(--hf-*) que usa sitio.css existe en la hoja del kit (no se inventan tokens)', () => {
        const usados = new Set([...sitio.matchAll(/var\((--hf-[a-z0-9-]+)\)/g)].map((m) => m[1] ?? ''));
        expect(usados.size).toBeGreaterThan(10);
        expect([...usados].filter((u) => !delKit.has(u))).toEqual([]);
    });

    it('todo --hs-* que usa studio.css está definido (ningún token queda sin valor)', () => {
        const usados = new Set([...leer(STUDIO_CSS).matchAll(/var\((--hs-[a-z0-9-]+)\)/g)].map((m) => m[1] ?? ''));
        const definidos = new Set(adaptados.map(([k]) => k));
        expect(usados.size).toBeGreaterThan(20);
        expect([...usados].filter((u) => !definidos.has(u))).toEqual([]);
    });

    it('cada token adaptado se resuelve hasta un valor del kit en los dos temas', () => {
        for (const tema of ['light', 'dark'] as const) {
            const mapa = mapaDeTema(tema);
            for (const [nombre] of adaptados) {
                expect(resolver(nombre, mapa), `${tema} ${nombre}`).toMatch(/^#[0-9a-f]{6}$|^color-mix\(|^rgba?\(/i);
            }
        }
    });

    it('.btn-primary se sobrescribe con los tokens del coral y .titular-2 con el gris', () => {
        expect(sitio).toMatch(/\.btn-primary\s*\{[^}]*background:\s*var\(--sitio-coral\)/);
        expect(sitio).toMatch(/\.btn-primary\s*\{[^}]*color:\s*var\(--sitio-sobre-coral\)/);
        expect(sitio).toMatch(/\.titular-2\s*\{[^}]*color:\s*var\(--sitio-atenuado\)/);
        expect(sitio).toMatch(/\.coral\s*,[^{]*\{[^}]*color:\s*var\(--sitio-coral-texto\)/s);
    });
});

describe.each(['dark', 'light'] as const)('contraste WCAG en tema %s, con los valores que da el kit', (tema) => {
    const mapa = mapaDeTema(tema);
    const v = (nombre: string): string => resolver(nombre, mapa);
    const FONDOS = ['--sitio-lienzo', '--sitio-superficie', '--sitio-superficie-2'];

    it('texto atenuado y segunda línea gris: ≥ 4,5 sobre lienzo y superficies', () => {
        for (const fondo of FONDOS) {
            expect(contraste(v('--sitio-atenuado'), v(fondo)), `atenuado sobre ${fondo}`).toBeGreaterThanOrEqual(4.5);
        }
    });

    it('texto principal ≥ 7 sobre lienzo y superficie', () => {
        expect(contraste(v('--sitio-texto'), v('--sitio-lienzo'))).toBeGreaterThanOrEqual(7);
        expect(contraste(v('--sitio-texto'), v('--sitio-superficie'))).toBeGreaterThanOrEqual(7);
    });

    it('botón primario: texto sobre el relleno coral ≥ 4,5', () => {
        expect(contraste(v('--sitio-sobre-coral'), v('--sitio-coral'))).toBeGreaterThanOrEqual(4.5);
    });

    it('palabra destacada y cifras (texto grande): coral ≥ 3 sobre el lienzo', () => {
        expect(contraste(v('--sitio-coral-texto'), v('--sitio-lienzo'))).toBeGreaterThanOrEqual(3);
    });

    it('la sección «papel» (Estudio): su texto, su gris y su acento ≥ 4,5 sobre el papel', () => {
        for (const texto of ['--hs-papel-tinta', '--hs-papel-atenuado', '--hs-papel-acento']) {
            expect(contraste(v(texto), v('--hs-papel')), texto).toBeGreaterThanOrEqual(4.5);
        }
    });
});

describe('el coral sale de la paleta del kit', () => {
    it('en oscuro el texto coral se lee ≥ 4,5 sobre lienzo y superficies (cuerpo)', () => {
        const mapa = mapaDeTema('dark');
        for (const fondo of ['--sitio-lienzo', '--sitio-superficie', '--sitio-superficie-2']) {
            expect(contraste(resolver('--sitio-coral-texto', mapa), resolver(fondo, mapa)), fondo).toBeGreaterThanOrEqual(4.5);
        }
    });

    it('--sitio-coral, --sitio-coral-texto y su par del botón terminan en un token --hf-* del kit, en los dos temas', () => {
        for (const tema of ['light', 'dark'] as const) {
            const mapa = mapaDeTema(tema);
            for (const nombre of ['--sitio-coral', '--sitio-coral-texto', '--sitio-sobre-coral']) {
                expect(origen(nombre, mapa), `${tema} ${nombre}`).toMatch(/^--hf-/);
            }
        }
    });
});

export const _usado = { readFileSync, ATRIBUTO_TEMA };
```

(La última línea solo evita avisos de importaciones sin uso en `tsc`; si el `check` no se queja, se puede quitar
junto con los dos nombres de la importación, sin tocar ninguna aserción.)

Rojo:
`bash $S/verificar.sh astro-linea-original 1 --rojo '~/bin/carga-segura astro-linea-test -- npm --prefix frontend-astro run test -- tests/linea-original-tokens.test.ts'`

### Cambio

0. **Prerrequisito (dev-2c).** Que el kit entregue su hoja de tokens y los archivos de fuente. Copiar la hoja
   **byte a byte** a `frontend-astro/src/styles/hefesto-tokens.css` (solo tokens: si el kit publica también
   componentes, no se importan; los nombres de clase como `.btn`, `.hero`, `.card` pisarían a los de `studio.css`).
   Anotar en `frontend-astro/README.md` la versión o el commit del kit de donde salió. Si el kit nombra el atributo
   de tema o sus valores distinto de `data-hf-theme` / `dark` / `light`, ajustar las tres constantes
   `CONFIRMAR-CON-DEV-2C` de `tests/ayuda-linea.ts` y los mismos nombres en `Base.astro`, `tema.js` y `sitio.ts`
   (Tarea 2).
1. Reescribir la cabecera y los bloques de `src/styles/sitio.css` (conservar `@import 'tailwindcss' source(none);`,
   `@source '../';`, el `@layer base` y el `@layer components` de `.legal-texto`):
   - Reemplazar el import de `hefesto-identidad.css` por `@import './hefesto-tokens.css';` y mantener el de
     `studio.css` (provisional). Quitar del comentario de cabecera lo de «fuente única `--hs-*`» y la regla de
     `prefers-color-scheme`.
   - `:root { … }` con la capa de adaptación: cada `--sitio-*` y `--hs-*` es un `var(--hf-…)` del kit (o un
     `color-mix()` de ellos), **nunca un literal**. La tabla da el **rol**; el token del kit que lo cumple lo elige
     quien construye leyendo la hoja del kit (`todo var(--hf-*) … existe` lo comprueba). Los nombres `--hf-*` de la
     tabla son una referencia provisional por rol y se corrigen contra el kit publicado:
     ```
     --sitio-texto: texto principal          (var(--hf-text))
     --sitio-atenuado: texto atenuado        (var(--hf-muted))
     --sitio-lienzo: fondo de página         (var(--hf-bg))
     --sitio-superficie / -2: tarjetas       (var(--hf-surface) / var(--hf-surface-2))
     --sitio-borde / -2: bordes finos        (var(--hf-border) / var(--hf-field-border))
     --sitio-foco: anillo de foco            (var(--hf-focus))
     --sitio-peligro                         (var(--hf-danger-fg))
     --sitio-coral: relleno del botón primario        (el token de acento claro del kit)
     --sitio-sobre-coral: texto sobre ese relleno     (el token oscuro de marca del kit)
     --sitio-coral-texto: coral usado como TEXTO (palabra destacada, cifras)
     --sitio-acento: var(--sitio-coral-texto)   --sitio-acento-profundo: var(--sitio-lienzo)
     --sitio-acento-fuerte: var(--sitio-coral)  --sitio-sobre-acento: var(--sitio-sobre-coral)
     --sitio-barra-texto: var(--sitio-texto)    --sitio-barra-texto-suave: var(--sitio-atenuado)
     ```
     y los `--hs-*` que usa `studio.css` (`fondo`, `panel`, `panel-2`, `tarjeta`, `tarjeta-destacada`, `tinta`,
     `atenuado`, `linea`, `linea-control`, `acento`, `acento-hover`, `acento-texto`, `sobre-acento`, `papel*`,
     `vista*`, `barra*`, `pestana`, `sobre-pestana`, `maqueta*`, `pie-firma`, `pie-texto`, `portada-brillo`,
     `cabecera`, `sombra`, `peligro`) apuntando al `--sitio-*` o `--hf-*` equivalente. `portada-brillo`, `cabecera`
     y `sombra` usan `color-mix(in srgb, var(--hf-…) N%, transparent)`.
   - Donde el kit no tenga un token para el rol (papel/crema, vista, maquetas, coral de texto en claro), usar el
     token más cercano **y dejar el comentario `/* FALTA-KIT */`** en esa línea; no escribir un valor.
   - El selector del tema oscuro de `sitio.css` es `:root[data-hf-theme='dark']` (con el atributo y valor del kit) y
     solo redefine lo que cambie entre temas (p. ej. `--sitio-coral-texto`).
   - `@theme inline`: `--font-sans` y `--font-mono` como `var(--hf-…)` de las fuentes del kit; los `--color-*` como
     están (apuntan a `--sitio-*`); agregar `--color-coral: var(--sitio-coral-texto);`.
   - Dentro de `@layer components`, después del import de `studio.css` (gana por orden):
     ```
     .btn-primary { background: var(--sitio-coral); border-color: var(--sitio-coral); color: var(--sitio-sobre-coral); }
     @media (hover: hover) { .btn-primary:hover { background: var(--sitio-coral); border-color: var(--sitio-coral-texto); } }
     .titular-2 { color: var(--sitio-atenuado); }
     .coral, .section-title em, .hero h1 em { color: var(--sitio-coral-texto); font-style: normal; }
     ```
2. Si un token que `studio.css` usa no queda definido, el test «todo --hs-* … está definido» lo dice: se define con
   el token del kit más cercano y la marca `/* FALTA-KIT */`.

Verificación (cada una por `verificar.sh astro-linea-original 1 '<comando>'`):
- `~/bin/carga-segura astro-linea-test -- npm --prefix frontend-astro run test -- tests/linea-original-tokens.test.ts` → 0.
- `~/bin/carga-segura astro-linea-check -- npm --prefix frontend-astro run check` → 0.

## Tarea 2: oscuro por omisión, atributo del kit y solo Claro / Oscuro

### Test de aceptación (se agregan al final de `tests/linea-original-tokens.test.ts`, sin tocar lo anterior)

```ts
// `readFileSync` y `ATRIBUTO_TEMA` ya están importados arriba en este mismo archivo.
describe('el oscuro es el tema por omisión', () => {
    const base = readFileSync(join(SITIO, 'src/layouts/Base.astro'), 'utf8');
    const tema = readFileSync(join(SITIO, 'public/tema.js'), 'utf8');
    const sitio = readFileSync(join(SITIO, 'src/scripts/sitio.ts'), 'utf8');
    const cabecera = readFileSync(join(SITIO, 'src/components/Cabecera.astro'), 'utf8');

    it('Base.astro marca <html> con el atributo de tema en oscuro y declara color-scheme oscuro primero', () => {
        expect(base).toMatch(new RegExp(`<html[^>]*\\s${ATRIBUTO_TEMA}="dark"`));
        expect(base).toMatch(/<meta name="color-scheme" content="dark light"/);
    });

    it('tema.js solo pasa a claro por elección guardada y no mira prefers-color-scheme', () => {
        expect(tema).toMatch(/getItem\('hefesto-tema'\)/);
        expect(tema).toMatch(/===\s*'claro'/);
        expect(tema).toMatch(new RegExp(`setAttribute\\('${ATRIBUTO_TEMA}',\\s*'light'\\)`));
        expect(tema).not.toMatch(/prefers-color-scheme|matchMedia/);
        expect(tema).not.toMatch(/data-tema\b/);
    });

    it('sitio.ts usa el atributo del kit y ya no tiene la opción «sistema»', () => {
        expect(sitio).toMatch(new RegExp(ATRIBUTO_TEMA));
        expect(sitio).not.toMatch(/data-tema['"]\s*[,)]/);
        expect(sitio).not.toMatch(/sistema/);
    });

    it('la cabecera ofrece solo Claro y Oscuro, en la barra y en el menú móvil', () => {
        expect(cabecera).not.toMatch(/data-tema-opcion="sistema"/);
        expect(cabecera.match(/data-tema-opcion="claro"/g)?.length).toBe(2);
        expect(cabecera.match(/data-tema-opcion="oscuro"/g)?.length).toBe(2);
    });
});
```

Y la prueba de navegador (se reescribe en `e2e/sitio.e2e.ts`; **no se corre en esta pausa**, pero queda lista para
la ventana con navegador):
- `:44`: `toHaveAttribute('data-hf-theme', tema === 'claro' ? 'light' : 'dark')`.
- Reemplazar los tests de `:98-121` por:
  1. «sin preferencia guardada el sitio es oscuro aunque el sistema sea claro»:
     `emulateMedia({ colorScheme: 'light' })`, `goto('/')`, `html` tiene `data-hf-theme="dark"` y el fondo del
     `body` no es `rgb(255, 255, 255)`.
  2. «el selector cambia a claro, lo recuerda y vuelve a oscuro»: clic en «Claro» → `data-hf-theme="light"`,
     `localStorage['hefesto-tema'] === 'claro'`, navegar a `/precios` conserva `light`; clic en «Oscuro» →
     `dark` y `localStorage['hefesto-tema'] === 'oscuro'`.

Rojo:
`bash $S/verificar.sh astro-linea-original 2 --rojo '~/bin/carga-segura astro-linea-test -- npm --prefix frontend-astro run test -- tests/linea-original-tokens.test.ts'`

### Cambio

1. `src/layouts/Base.astro`: `<html lang={idioma} data-hf-theme="dark">` y
   `<meta name="color-scheme" content="dark light" />`. Actualizar el comentario de cabecera (ya no «modo oscuro por
   `prefers-color-scheme`»).
2. `public/tema.js`: si `localStorage['hefesto-tema'] === 'claro'`, `setAttribute('data-hf-theme', 'light')`; en
   cualquier otro caso no hace nada (el HTML ya trae `dark`). Quitar toda mención a `data-tema` y al sistema.
3. `src/scripts/sitio.ts:20-72`: tipo `'claro' | 'oscuro'`; `leerTema()` devuelve `'oscuro'` por omisión;
   `aplicarTema(t)` escribe `data-hf-theme` = `'light' | 'dark'` y guarda `'claro' | 'oscuro'` en
   `hefesto-tema` (para el oscuro basta con `removeItem`, es el valor por omisión); marca `aria-pressed`.
4. `src/components/Cabecera.astro:89` y `:105`: borrar el botón «Sistema» (los dos grupos); el que corresponde al
   tema por omisión nace con `aria-pressed="true"` en «Oscuro». La clave de contenido `nav.sistema` queda sin uso
   (no se borra del fixture: lo genera el backend).
5. `scripts/capturas.mjs:126`: ajustar el comentario («sin almacenamiento: tema oscuro por omisión»).

Verificación (cada una por `verificar.sh astro-linea-original 2 '<comando>'`):
- `~/bin/carga-segura astro-linea-test -- npm --prefix frontend-astro run test -- tests/linea-original-tokens.test.ts` → 0.
- `~/bin/carga-segura astro-linea-check -- npm --prefix frontend-astro run check` → 0.

## Tarea 3: titulares con segunda línea gris, palabra coral y CTA primario coral

### Test de aceptación (archivo nuevo `frontend-astro/tests/linea-original-marcado.test.ts`, crearlo tal cual y sin cambiarle ninguna aserción; lee el build, que se genera antes)

```ts
import { existsSync, readdirSync, readFileSync } from 'node:fs';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import { html } from './ayuda-dist';
import { DIST, leer, STUDIO_CSS } from './ayuda-linea';

const PAGINAS = ['/', '/precios', '/estudio', '/plataforma', '/preguntas', '/como-trabajamos', '/en', '/en/pricing'];

function cssConstruido(): string {
    const carpeta = join(DIST, '_astro');
    expect(existsSync(carpeta)).toBe(true);
    return readdirSync(carpeta)
        .filter((n) => n.endsWith('.css'))
        .map((n) => readFileSync(join(carpeta, n), 'utf8'))
        .join('\n');
}

describe('titulares: dos líneas, la segunda gris, la palabra destacada en coral', () => {
    it('cada h2.section-title con salto de línea marca su segunda línea con .titular-2', () => {
        for (const ruta of ['/', '/en']) {
            const pagina = html(ruta);
            const titulos = [...pagina.matchAll(/<h2[^>]*class="[^"]*\bsection-title\b[^"]*"[^>]*>([\s\S]*?)<\/h2>/g)].map((m) => m[1] ?? '');
            expect(titulos.length, ruta).toBeGreaterThanOrEqual(5);
            const conSalto = titulos.filter((t) => /<br\s*\/?>/.test(t));
            expect(conSalto.length, ruta).toBeGreaterThanOrEqual(5);
            for (const t of conSalto) expect(t, `${ruta}: ${t.slice(0, 80)}`).toMatch(/<span class="titular-2">/);
        }
    });

    it('el cierre de la portada: segunda línea gris con la palabra destacada coral dentro', () => {
        const pagina = html('/');
        const cierre = /<h2 id="contacto-titulo"[^>]*>([\s\S]*?)<\/h2>/.exec(pagina)?.[1] ?? '';
        expect(cierre).toMatch(/<span class="titular-2">[\s\S]*<span class="coral">[^<]+<\/span>[\s\S]*<\/span>/);
    });

    it('el h1 de la portada lleva una sola palabra destacada (<em>) y ningún color en línea', () => {
        const h1 = /<h1 id="hero-titulo"[^>]*>([\s\S]*?)<\/h1>/.exec(html('/'))?.[1] ?? '';
        expect(h1.match(/<em>/g)?.length).toBe(1);
        expect(h1).not.toMatch(/style=/);
    });

    it('el css construido define .titular-2 con el gris del kit y .coral con el coral', () => {
        const css = cssConstruido();
        expect(css).toMatch(/\.titular-2\s*\{[^}]*color:\s*var\(--sitio-atenuado\)/);
        expect(css).toMatch(/\.coral[^{]*\{[^}]*color:\s*var\(--sitio-coral-texto\)/);
    });
});

describe('botones primarios coral', () => {
    it.each(PAGINAS)('%s: el CTA de la cabecera es primario y no hay btn-light', (ruta) => {
        const pagina = html(ruta);
        expect(pagina).toMatch(/class="btn btn-primary header-cta"/);
        expect(pagina).not.toMatch(/btn-light/);
    });

    it('el css construido pinta .btn-primary con el relleno coral y su texto oscuro', () => {
        const css = cssConstruido();
        expect(css).toMatch(/\.btn-primary\s*\{[^}]*background:\s*var\(--sitio-coral\)/);
        expect(css).toMatch(/\.btn-primary\s*\{[^}]*color:\s*var\(--sitio-sobre-coral\)/);
    });
});

describe('eyebrow mono en mayúsculas', () => {
    it('la portada trae al menos dos eyebrow (portada y cierre) y cabeceras de sección .mono', () => {
        const pagina = html('/');
        expect(pagina.match(/<p class="mono eyebrow">/g)?.length ?? 0).toBeGreaterThanOrEqual(2);
        expect(pagina.match(/class="section-label mono"/g)?.length ?? 0).toBeGreaterThanOrEqual(4);
    });

    it('.mono es la fuente mono del kit, en mayúsculas y con tracking', () => {
        const css = leer(STUDIO_CSS);
        const regla = /\.mono\s*\{([^}]*)\}/.exec(css)?.[1] ?? '';
        expect(regla).toMatch(/font-family:\s*var\(--font-mono\)/);
        expect(regla).toMatch(/text-transform:\s*uppercase/);
        expect(regla).toMatch(/letter-spacing:\s*0\.12em/);
    });
});

describe('pie con la marca gigante', () => {
    it.each(PAGINAS)('%s: el pie lleva la marca decorativa', (ruta) => {
        expect(html(ruta).match(/<div class="footer-word" aria-hidden="true">/g)?.length).toBe(1);
    });

    it('la marca dice «hefesto.», es enorme y toma su color de un token', () => {
        const css = cssConstruido();
        expect(css).toMatch(/\.footer-word:{1,2}before\s*\{[^}]*content:\s*["']hefesto\.["']/);
        expect(css).toMatch(/\.footer-word\s*\{[^}]*font-size:\s*clamp\(70px,\s*17\.8vw,\s*265px\)/);
        expect(css).toMatch(/\.footer-word\s*\{[^}]*color:\s*var\(--hs-pie-firma\)/);
    });
});

describe('tarjetas oscuras con borde fino', () => {
    it('plan-card, project-card y catalog-card usan superficie y borde por token', () => {
        const css = leer(STUDIO_CSS);
        for (const clase of ['plan-card', 'project-card', 'catalog-card']) {
            const regla = new RegExp(`\\.${clase}\\s*\\{([^}]*)\\}`).exec(css)?.[1] ?? '';
            expect(regla, clase).toMatch(/border:\s*1px solid var\(--hs-linea\)/);
            expect(regla, clase).toMatch(/background:\s*var\(--hs-tarjeta\)/);
        }
    });
});
```

Rojo (requiere `dist/`; si no existe, generarlo antes por carga-segura y repetir):
`bash $S/verificar.sh astro-linea-original 3 --rojo '~/bin/carga-segura astro-linea-build -- npm --prefix frontend-astro run build && ~/bin/carga-segura astro-linea-test -- npm --prefix frontend-astro run test -- tests/linea-original-marcado.test.ts'`

### Cambio

1. Envolver la segunda línea de cada titular de sección en `<span class="titular-2">…</span>` **dentro del
   `<h2>`, después del `<br />`**, en: `Plataforma.astro:37-40`, `Estudio.astro:30`, `Proyectos.astro:30`,
   `Experiencia.astro:51`, `Proceso.astro:18`, `SeccionPlanes.astro:31`, `Preguntas.astro:43`,
   `Integraciones.astro:29`. `Novedades.astro:19` es de una línea: no se toca. No cambiar las claves de contenido ni
   el orden del texto (la voz la fija el fixture).
2. `secciones/Contacto.astro:33-36`: `<h2 …>{titulo_1}<br /><span class="titular-2">{titulo_2} <span class="coral">{titulo_3}</span></span></h2>`.
   Quitar la regla suelta de `<span>` de `studio.css:1167` no se puede (es de `resources/`): `.coral` y
   `.titular-2` de `sitio.css` ya la superan por orden.
3. `Cabecera.astro:92`: `class="btn btn-primary header-cta"`.
4. Sin otros cambios de marcado: la portada (`Hero.astro`) ya cumple (tres líneas como en la captura, una `<em>`
   coral), el pie ya trae la marca (`Pie.astro:56`) y los eyebrow ya existen; los tests los fijan.

Verificación (cada una por `verificar.sh astro-linea-original 3 '<comando>'`):
- `~/bin/carga-segura astro-linea-build -- npm --prefix frontend-astro run build` → 0.
- `~/bin/carga-segura astro-linea-test -- npm --prefix frontend-astro run test -- tests/linea-original-marcado.test.ts tests/linea-original-tokens.test.ts` → 0.

## Tarea 4 (BLOQUEADA hasta fusionar `textos-sin-fecha-21719`): fixtures regenerados y guardia de la Ley 21.719

Decisión de César (1-dic): la 21.719 **se mantiene en el texto**, con «entra en vigencia el 15 de octubre de 2027» y
«ya estamos preparados». Se bloquea «rige desde 2026», «ya rige» y la Agencia como obligación actual. Los textos de
origen en `lang/` los cambia otro carril (`textos-sin-fecha-21719`); **esta tarea no edita `lang/` ni los fixtures a
mano**: los regenera.

### Test de aceptación (archivo nuevo `frontend-astro/tests/linea-original-copia.test.ts`, crearlo tal cual y sin cambiarle ninguna aserción)

```ts
import { existsSync } from 'node:fs';
import { join } from 'node:path';
import { describe, expect, it } from 'vitest';
import { archivos } from './ayuda-contenido';
import { DIST, leer, listar, SITIO } from './ayuda-linea';

/** Toda la copia pública del sitio Astro: fuentes, fixtures y archivos públicos. (`lang/` es de otro carril.) */
const FUENTES = [...listar(join(SITIO, 'src'), /\.(astro|tsx?|json|md)$/), ...listar(join(SITIO, 'public'), /\.(js|json|txt|xml)$/)];

/** Lo mismo que bloquea la guardia del carril Laravel. */
const PROHIBIDOS: [string, RegExp][] = [
    ['rige desde 2026', /\brige\s+desde[^.\n]{0,40}2026/iu],
    ['1 de diciembre de 2026', /1\s+de\s+diciembre\s+de\s+2026/iu],
    ['December 1, 2026', /December\s+1(st)?,?\s+2026/iu],
    ['ya rige', /\bya\s+rige\b/iu],
    ['is in force', /\bis\s+(already\s+)?in\s+force\b/iu],
    ['la Agencia como obligación (es)', /agencia[^.\n]{0,80}(notific|avis|reclam)|(notific|avis|reclam)[^.\n]{0,80}agencia/iu],
    ['la Agencia como obligación (en)', /agency[^.\n]{0,80}(notif|inform|complain)|(notif|inform|complain)[^.\n]{0,80}agency/iu],
];

function hallazgos(rutas: string[]): string[] {
    const salida: string[] = [];
    for (const ruta of rutas) {
        const contenido = leer(ruta);
        for (const [motivo, patron] of PROHIBIDOS) {
            const encontrado = patron.exec(contenido);
            if (encontrado) salida.push(`${ruta}: ${motivo} («${encontrado[0].slice(0, 80)}»)`);
        }
    }
    return salida;
}

const valor = (archivo: string, clave: string): string | undefined => {
    const arbol = JSON.parse(leer(join(SITIO, 'src/fixtures', archivo))) as { data: { attributes: { clave: string; texto: string } }[] };
    return arbol.data.find((f) => f.attributes.clave === clave)?.attributes.texto;
};

describe('la guardia sabe lo que bloquea', () => {
    it.each([
        'La ley rige desde 2026 y ya rige para todos.',
        'Vigente desde el 1 de diciembre de 2026.',
        'It takes effect December 1, 2026.',
        'The law is in force.',
        'Debes notificar a la Agencia de Protección de Datos.',
        'Puedes reclamar ante la Agencia.',
        'You must notify the Agency.',
    ])('rechaza: %s', (texto) => {
        expect(PROHIBIDOS.some(([, patron]) => patron.test(texto))).toBe(true);
    });

    it.each([
        'Ya estamos preparados para la Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027.',
        'Entrada en vigencia de la Ley N° 21.719: 15 de octubre de 2027 (Ley N° 21.855).',
        'Los datos personales que entregas se usan solo para la finalidad que se indica en cada formulario, conforme a la Ley N° 19.628.',
    ])('deja pasar: %s', (texto) => {
        expect(PROHIBIDOS.some(([, patron]) => patron.test(texto))).toBe(false);
    });
});

describe('copia pública del sitio Astro', () => {
    it('hay fuentes que revisar', () => {
        expect(FUENTES.length).toBeGreaterThan(40);
    });

    it('las fuentes no dicen que la ley rige, ni su fecha de 2026, ni la Agencia como obligación', () => {
        expect(hallazgos(FUENTES)).toEqual([]);
    });

    it('el build publicado tampoco', () => {
        expect(existsSync(DIST)).toBe(true);
        const paginas = archivos(DIST).filter((r) => /\.(html|txt|xml)$/.test(r));
        expect(paginas.length).toBeGreaterThan(10);
        expect(hallazgos(paginas)).toEqual([]);
    });

    it('los fixtures en español traen los textos aprobados', () => {
        expect(valor('contenido-es.json', 'pie.ley')).toBe(
            'Los datos personales que entregas se usan solo para la finalidad que se indica en cada formulario, conforme a la Ley N° 19.628. Ya estamos preparados para la Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027.',
        );
        expect(valor('contenido-es.json', 'experiencia.privacidad_nota')).toBe(
            'Entrada en vigencia de la Ley N° 21.719: 15 de octubre de 2027 (Ley N° 21.855). Ya estamos preparados. Experiencia técnica, sin certificación ni garantía de cumplimiento integral.',
        );
    });

    it('los fixtures en inglés existen y mencionan la ley y 2027 (su texto sale del fixture regenerado, no se fija aquí)', () => {
        for (const clave of ['pie.ley', 'experiencia.privacidad_nota']) {
            const texto = valor('contenido-en.json', clave) ?? '';
            expect(texto, clave).toMatch(/21[.,]719/);
            expect(texto, clave).toMatch(/2027/);
        }
    });
});
```

(Usa `archivos` de `tests/ayuda-contenido.ts`, que ya existe.)

Rojo (con los fixtures viejos; ya con el carril fusionado y antes de regenerar):
`bash $S/verificar.sh astro-linea-original 4 --rojo '~/bin/carga-segura astro-linea-test -- npm --prefix frontend-astro run test -- tests/linea-original-copia.test.ts'`

### Cambio

1. Comprobar que el carril `textos-sin-fecha-21719` está fusionado en la base de trabajo
   (`git fetch -q origin develop` y confirmar que `lang/es/sitio.php` ya trae «15 de octubre de 2027»). Si no, **parar
   y reportar**: no se edita `lang/`.
2. Traer ese carril a esta rama de forma local (merge o rebase, sin push) y **regenerar los fixtures una vez** con
   `~/bin/carga-segura astro-linea-fixtures -- npm --prefix frontend-astro run fixtures` (corre
   `php scripts/generar-fixtures.php`). No editar los JSON a mano. Commitear solo `src/fixtures/*.json`.
3. Si el generador necesita base de datos o algo que la máquina no tiene, reportarlo con el error; no sustituirlo por
   ediciones manuales.
4. Reconstruir `dist/` (por carga-segura) antes del test, para que el build quede sin los textos viejos.
5. Si un test existente (`tests/contenido.test.ts`, `tests/sin-datos-personales.test.ts`, etc.) compara los textos
   viejos de `pie.ley` o `experiencia.privacidad_texto`, ajustar solo esa comparación literal.

Verificación (cada una por `verificar.sh astro-linea-original 4 '<comando>'`):
- `~/bin/carga-segura astro-linea-build -- npm --prefix frontend-astro run build` → 0.
- `~/bin/carga-segura astro-linea-test -- npm --prefix frontend-astro run test -- tests/linea-original-copia.test.ts tests/sin-datos-personales.test.ts tests/contenido.test.ts` → 0.

## Tarea 5: retirar lo que ya no aplica y dejar la guía

### Test de aceptación

No hay test nuevo: la regresión la dan los de las tareas 1 a 4. Esta tarea se verifica con la suite completa.

### Cambio

1. `tests/legal-y-tema.test.ts`: conservar solo el primer `describe` («versión de los legales», líneas 6-12) y borrar
   desde la línea 14 (lectura de `hefesto-identidad.css`, `bloque`, `luminancia`, `contraste` y el `describe` del
   Estudio): su contenido pasó a `linea-original-tokens.test.ts` (sección «papel» incluida) y apuntaba a un archivo
   que el sitio ya no importa.
2. `frontend-astro/README.md`: agregar una sección corta «Línea visual» con: la fuente es `src/styles/hefesto-tokens.css`
   (copia byte a byte de la hoja que publica el kit de dev-2c, con la versión del kit anotada), el portal solo
   consume `var(--hf-*)`, el oscuro es el tema por omisión (atributo de tema del kit), y la lista `FALTA-KIT` de `sitio.css` es lo pendiente con dev-2c.
3. `grep -n FALTA-KIT src/styles/sitio.css` debe listar al menos las líneas de papel, vista, maqueta y `--sitio-coral-texto`.

Verificación (cada una por `verificar.sh astro-linea-original 5 '<comando>'`):
- `~/bin/carga-segura astro-linea-test -- npm --prefix frontend-astro run test` → 0 (suite completa de vitest).

## Verificación final

Por `verificar.sh astro-linea-original final '<comando>'`:
- `~/bin/carga-segura astro-linea-check -- npm --prefix frontend-astro run check` → 0 (`astro check` y `tsc --noEmit`).
- `~/bin/carga-segura astro-linea-build -- npm --prefix frontend-astro run build` → 0.
- `~/bin/carga-segura astro-linea-test -- npm --prefix frontend-astro run test` → 0.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.
- Pendiente para la ventana con navegador (no se corre ahora): `npm --prefix frontend-astro run test:e2e` (axe en
  claro y oscuro, desborde, selector de tema) y capturas escritorio y móvil, oscuro y claro, con los cuatro estados
  interactivos y teclado, comparadas con la captura de `hefesto-studio.cl`.

## Fuera de alcance

- El lado Laravel (rutas, controladores, API, tests de PHP) y el sitio Blade: no se toca `resources/css/`,
  `resources/views/`, `lang/` ni `tests/` de PHP. Los textos de origen de la Ley 21.719 (`lang/`) los cambia el
  carril `textos-sin-fecha-21719`.
- Vendorizar o probar el sha256 del `hefesto.css` del artifact: su paleta no es la elegida.
- **Componentes y tokens que el kit no trae: se piden a dev-2c, no se inventan.** Lista para la petición:
  1. Todo el conjunto de **tokens** `--hf-*` con la marca del sitio (paleta, oscuro y tipografía): es la Tarea 1.
  2. Coral de **texto** que contraste ≥ 3:1 (grande) y ≥ 4,5:1 (cuerpo) sobre el fondo **claro**, y cuál es el coral
     canónico para la palabra destacada y las cifras.
  3. Tema claro derivado de la sección **crema** y token de «papel» para la sección del Estudio.
  4. Tema **oscuro por omisión** como modo soportado, con el nombre del atributo y sus valores; y componentes
     **sin choques de nombre** (capa o prefijo): `.btn`, `.hero`, `.tabs`, `.card`, `.nav` pisarían a los del sitio.
  5. Clases de **titular** (dos líneas, segunda gris, palabra coral), **eyebrow** (mono mayúsculas con marca) y
     **etiqueta de sección numerada** (`01 / PLATAFORMA` con filete).
  6. **Marca gigante del pie** (`footer wordmark`) como componente.
  7. **Portada** de marketing (titular grande, bajada, dos CTA, escena) y **tarjeta de plan** con variante destacada.
  8. **Vitrina de producto** (ventana con pestañas y KPI) y **maquetas** de proyecto; hoy usan una paleta propia
     (`--hs-vista*`, `--hs-maqueta*`, `--hs-barra*`) mapeada a superficies del kit.
  9. **Archivos de fuente** del sitio.
  10. Coral de **foco** y de **sombra** del tema oscuro.
- Habilitar o encender cualquier feature, publicar, desplegar o abrir el PR #31 (sigue en borrador).
- Reescribir `studio.css` (1.450 líneas): se conserva como capa provisional hasta que dev-2c entregue los
  componentes de arriba.

PLAN_LISTO
