# Plan

Tema oscuro para la denuncia ciudadana (`/denuncia` en React, su versión sin JavaScript y `/denuncia/emergencia`): sigue `prefers-color-scheme`, sin conmutador ni JavaScript, con contraste AA en los dos temas y sin tocar la apariencia en claro más allá de unificar colores fijos con los tokens que ya existen. Se construye DESPUÉS del plan `pulido-sala-y-denuncia` (comparte `formulario-sin-javascript.blade.php` y `Emergencia.tsx`).

## Diagnóstico

Comprobado leyendo el código de la rama `feature/claude-pulido-sala-y-denuncia-20261118` (HEAD `63c21b78`) y ejecutando los tests de este plan contra una copia del árbol fuera del repo (con el plan `pulido-sala-y-denuncia` ya aplicado). **No se midió en navegador**: el stack de `seg-e2e.sh` estaba ocupado por otro carril. Los pares de color se calcularon con la fórmula WCAG (el test `tests/js/contraste-de-la-denuncia.test.js` de este plan los vuelve a medir desde la hoja); el contraste PINTADO lo mide la batería de Playwright en la Tarea final.

- **La pantalla es sólo clara por decisión de diseño.** `resources/css/publico.css:44-49`: «Sólo modo claro…» y `.sp-scope { color-scheme: light; … }`. Todo el color de la denuncia sale de los tokens `--sp-*` de esa regla.
- **React ya pinta casi todo con tokens.** Los componentes de `resources/js/publico/components/denuncia/*.tsx` usan `text-[var(--sp-tinta)]`, `text-[var(--sp-gris)]`, `bg-[var(--sp-sup)]`, etc. en decenas de sitios. Las únicas clases de color fijo son `text-white` sobre fondo `--sp-err` en `Emergencia.tsx:31` y `AvisoDeDesvio.tsx:20` (en oscuro `--sp-err` pasa a ser un rojo CLARO y el blanco deja de leerse) y el velo `bg-black/60` del diálogo, que es correcto en los dos temas.
- **El camino sin JavaScript pinta con colores fijos de Tailwind.** `resources/views/denuncia/partials/formulario-sin-javascript.blade.php` (`bg-white`, `border-slate-300`, `text-red-600`, `bg-slate-900` en `:224`…), `resources/views/denuncia/sin-javascript.blade.php` (`:43` `border-emerald-500 bg-white`, aviso de error `:67-71`) y `resources/views/denuncia/emergencia.blade.php` (`:29`, `:116` `bg-red-700 text-white`). El marco (`components/denuncia/marco.blade.php`) ya usa tokens. Los campos de texto del Blade no declaran fondo ni color: en oscuro dependerían del color nativo de cada navegador.
- **Metadatos.** `publico.blade.php:16-17` anuncia `color-scheme: light dark` pero un solo `theme-color`; `sin-javascript.blade.php:6` y `emergencia.blade.php:6` no anuncian `color-scheme`.
- **Dos sitios donde el oscuro NO debe entrar:** (a) el comprobante impreso (`publico.css:149`, `@media print`): sus textos usan tokens, y con un teléfono en oscuro saldrían claros sobre papel blanco; el bloque oscuro va con `screen and`. (b) `resources/js/publico/ubicacion/UbicacionMapa.tsx:114` monta `.sp-scope` como una superficie CLARA dentro de la tarjeta oscura de `/ubicacion/{token}`: esa isla se excluye con una clase (`sp-solo-claro`) y queda como está.
- **La PWA del vecino** reexporta esta página (`resources/js/vecino/pages/Denuncia.tsx:6`) y carga `publico.css`; su propio tema ya sigue `prefers-color-scheme` (`resources/css/vecino.css:72`). Hoy, con el teléfono en oscuro, `/vecino/denuncia` es una isla clara dentro de una app oscura; con este plan queda coherente.
- **La batería de navegador ya corre en los dos modos** (`e2e/tests/publico-accesibilidad.spec.ts:27-65`: `/denuncia`, `/denuncia/sin-javascript`, 390 y 1440 px, claro y oscuro), pero una pantalla sin tema oscuro pasa igual porque mide dos veces los mismos colores. Falta un caso que afirme que en oscuro la página de verdad se pinta oscura. `/denuncia/emergencia` no está en esa batería.

**Paleta oscura propuesta y contraste calculado** (acento = celeste oficial `#7ccbe1`, el mismo del tema oscuro de la PWA del vecino; la barra de gobierno `--sp-gob*` y la franja `--sp-fr*` son marca y no cambian):

| Par (adelante / fondo) | Mínimo | Claro (hoy) | Oscuro |
|---|---|---|---|
| `--sp-tinta` / `--sp-bg` · `--sp-sup` · `--sp-acc-l` | 4,5 | 15,89 · 16,90 · 14,36 | 15,62 · 13,82 · 10,39 |
| `--sp-gris` / `--sp-bg` · `--sp-sup` | 4,5 | 4,64 · 4,94 | 8,24 · 7,29 |
| `--sp-acc-d` / `--sp-sup` · `--sp-bg` · `--sp-acc-l` | 4,5 | 10,78 · 10,13 · 9,16 | 10,78 · 12,18 · 8,10 |
| `--sp-err` / `--sp-sup` · `--sp-bg` | 4,5 | 5,21 · 4,90 | 7,97 · 9,00 |
| `--sp-sup` / `--sp-acc` · `--sp-acc-d` · `--sp-err` · `--sp-tinta` (texto de botones) | 4,5 | 7,52 · 10,78 · 5,21 · 16,90 | 8,79 · 10,78 · 7,97 · 13,82 |
| `--sp-linea2` / `--sp-sup` · `--sp-bg` (borde de controles) | 3 | 3,32 · 3,12 | 4,74 · 5,35 |
| `--sp-acc` / `--sp-sup` · `--sp-bg` · `--sp-acc-l` (anillo de foco) | 3 | 7,52 · 7,07 · 6,39 | 8,79 · 9,93 · 6,61 |

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es redefinir diez variables CSS dentro de una media query y reemplazar clases de color fijo por las variables que ya existen; no hay comportamiento que estructurar.

## Tarea 1

**Tokens oscuros en `publico.css`, y los componentes React sólo pintan con tokens.**

Archivos:

- Modificar `resources/css/publico.css`.
- Modificar `resources/js/publico/components/denuncia/Emergencia.tsx` y `AvisoDeDesvio.tsx` (una clase cada uno: `text-white` → `text-[var(--sp-sup)]`; en claro es el mismo blanco).
- Modificar `resources/js/publico/ubicacion/UbicacionMapa.tsx` (agregar la clase `sp-solo-claro` junto a `sp-scope`).
- Crear `tests/js/contraste-de-la-denuncia.test.js` (corre con `node --test tests/js/*.test.js`, como `contraste-de-los-accesos.test.js`).

Reglas:

- El bloque oscuro es exactamente `@media screen and (prefers-color-scheme: dark) { .sp-scope:not(.sp-solo-claro) { … } }`. Redefine SÓLO los diez tokens de tema (`--sp-bg`, `--sp-sup`, `--sp-tinta`, `--sp-gris`, `--sp-linea`, `--sp-linea2`, `--sp-acc`, `--sp-acc-d`, `--sp-acc-l`, `--sp-err`) más `color-scheme: dark`. No toca `--sp-gob*` ni `--sp-fr*`.
- Ningún `@media (prefers-color-scheme: dark)` sin `screen and` en esta hoja (el comprobante impreso).
- La regla clara `.sp-scope { color-scheme: light; … }` no cambia de valores; sólo se actualiza el comentario que decía «Sólo modo claro».
- Colores opacos de seis dígitos (el test los parsea así).
- No se agrega conmutador de tema, ni JavaScript, ni `dark:` de Tailwind en los componentes: todo sale de los tokens.

Cambios de referencia:

```diff
--- a/resources/css/publico.css
+++ b/resources/css/publico.css
@@ -41,9 +41,8 @@
  * de la Dirección de Seguridad Pública.
  *
  * Contraste medido en navegador (AA / WCAG 2.2), verificado en la auditoría
- * de 2026-09-17. Sólo modo claro: decisión de quien diseñó ESTA pantalla en
- * particular -no de publico.blade.php, que sigue anunciando
- * «color-scheme: light dark» para lo que venga después-.
+ * de 2026-09-17. Estos son los valores del tema CLARO; el oscuro los redefine
+ * más abajo, dentro de `@media screen and (prefers-color-scheme: dark)`.
  */
 .sp-scope {
     color-scheme: light;
@@ -72,6 +71,40 @@
     --sp-fr7: #9c9b9b;
 }
 
+/*
+ * Tema oscuro de la denuncia (2026-11): sigue `prefers-color-scheme`, sin
+ * conmutador ni JavaScript, así que vale igual para el camino sin JavaScript.
+ *
+ * - Sólo se redefinen los tokens de TEMA. La barra de gobierno (`--sp-gob*`)
+ *   y la franja de siete colores (`--sp-fr*`) son marca: van igual en los dos.
+ * - `screen and`: al imprimir el comprobante (`@media print`, más abajo) valen
+ *   siempre los tokens claros; con los oscuros el folio saldría en gris claro
+ *   sobre papel blanco.
+ * - `:not(.sp-solo-claro)`: la isla de `/ubicacion/{token}` (`UbicacionMapa`)
+ *   monta `.sp-scope` como una superficie clara dentro de una tarjeta oscura
+ *   propia; lleva esa clase y se queda como está.
+ * - El acento es el celeste oficial (#7ccbe1), el mismo del tema oscuro de la
+ *   PWA del vecino (`vecino.css`).
+ *
+ * Contraste de cada par texto/fondo y borde/fondo, en los dos temas:
+ * `tests/js/contraste-de-la-denuncia.test.js` (lee ESTA hoja).
+ */
+@media screen and (prefers-color-scheme: dark) {
+    .sp-scope:not(.sp-solo-claro) {
+        color-scheme: dark;
+        --sp-bg: #0f1719;
+        --sp-sup: #182326;
+        --sp-tinta: #e9eff0;
+        --sp-gris: #a4b1b5;
+        --sp-linea: #2c3a3e;
+        --sp-linea2: #7f8e93;
+        --sp-acc: #7ccbe1;
+        --sp-acc-d: #a8dcea;
+        --sp-acc-l: #1d3a43;
+        --sp-err: #ff9aa5;
+    }
+}
+
 /* Movimiento sobrio y con propósito. Duraciones cortas, sin rebotes. */
 @keyframes sp-fade-in {
     from { opacity: 0; }
--- a/resources/js/publico/components/denuncia/Emergencia.tsx
+++ b/resources/js/publico/components/denuncia/Emergencia.tsx
@@ -33,7 +33,7 @@
 const SESION_VENCIDA = 'La página estuvo abierta demasiado tiempo. Recarga la página y vuelve a intentarlo.';
 
 const botonPrincipal =
-    'inline-flex min-h-14 w-full items-center justify-center gap-2 rounded-lg bg-[var(--sp-err)] px-4 py-3 text-lg font-bold text-white transition-colors duration-150 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-err)] disabled:cursor-progress disabled:opacity-80';
+    'inline-flex min-h-14 w-full items-center justify-center gap-2 rounded-lg bg-[var(--sp-err)] px-4 py-3 text-lg font-bold text-[var(--sp-sup)] transition-colors duration-150 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-err)] disabled:cursor-progress disabled:opacity-80';
 const botonSecundario =
     'inline-flex min-h-11 w-full items-center justify-center rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] px-4 py-2 font-medium text-[var(--sp-tinta)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]';
 const control =
--- a/resources/js/publico/components/denuncia/AvisoDeDesvio.tsx
+++ b/resources/js/publico/components/denuncia/AvisoDeDesvio.tsx
@@ -17,7 +17,7 @@
                 <section role="region" aria-label="Ayuda inmediata" className="rounded-lg border-2 border-[var(--sp-err)] bg-[var(--sp-sup)] p-4">
                     <h2 className="font-semibold text-[var(--sp-tinta)]">Si es {nombreDelTipo.toLowerCase()} y está pasando ahora, llama primero</h2>
                     <p className="mt-1 text-sm text-[var(--sp-gris)]">Este aviso lo revisa la central municipal durante el día. La ayuda inmediata es:</p>
-                    <a href={`tel:${numero}`} aria-label={`Llamar al ${numero}`} className="mt-2 inline-flex min-h-11 items-center rounded-lg bg-[var(--sp-err)] px-5 text-2xl font-bold text-white focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]">
+                    <a href={`tel:${numero}`} aria-label={`Llamar al ${numero}`} className="mt-2 inline-flex min-h-11 items-center rounded-lg bg-[var(--sp-err)] px-5 text-2xl font-bold text-[var(--sp-sup)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]">
                         {numero}
                     </a>
                     <p className="mt-2 text-sm text-[var(--sp-gris)]">Puedes seguir con el aviso igual.</p>
--- a/resources/js/publico/ubicacion/UbicacionMapa.tsx
+++ b/resources/js/publico/ubicacion/UbicacionMapa.tsx
@@ -111,7 +111,7 @@
         // 2). `bg-[var(--sp-sup)]` + el padding le dan su propia superficie,
         // igual que el "card" (`Marco.tsx`) que envuelve al formulario React
         // de la denuncia.
-        <div className="sp-scope mt-6 rounded-lg bg-[var(--sp-sup)] p-4 text-left text-[var(--sp-tinta)] shadow-sm">
+        <div className="sp-scope sp-solo-claro mt-6 rounded-lg bg-[var(--sp-sup)] p-4 text-left text-[var(--sp-tinta)] shadow-sm">
             <Callejero id={`${idBase}-calle`} url={urlCalles} valor={busqueda} onCambiar={setBusqueda} onElegir={elegirCalle} />
 
             <div className="mt-4">
```

Test de aceptación, `tests/js/contraste-de-la-denuncia.test.js` (lee la hoja real; mide cada par en los dos temas; y revisa que ningún componente de `components/denuncia/` use un color fijo, salvo el velo `bg-black/60`):

```js
import assert from 'node:assert/strict';
import { readdirSync, readFileSync } from 'node:fs';
import { resolve } from 'node:path';
import { describe, it } from 'node:test';

/**
 * Los DOS temas de la denuncia ciudadana (`/denuncia`, con y sin JavaScript),
 * medidos con los tokens reales de `resources/css/publico.css`.
 *
 * La denuncia nació sólo en claro. El tema oscuro redefine los tokens
 * `--sp-*` dentro de `@media screen and (prefers-color-scheme: dark)`, y todo
 * lo que la pantalla pinta sale de esos tokens. Acá se mide, par por par, lo
 * que la pantalla combina de verdad: texto 4,5:1 (WCAG 1.4.3) y bordes de
 * control y anillos de foco 3:1 (1.4.11). Un token que el oscuro olvide
 * redefinir deja texto oscuro sobre fondo oscuro, y eso no lo ve nadie que
 * pruebe sólo en claro.
 *
 * Complementa a `e2e/tests/publico-accesibilidad.spec.ts`, que mide el
 * contraste pintado en el navegador en los dos modos: este corre sin
 * navegador y falla con el nombre del par.
 */

const RAIZ = resolve(import.meta.dirname, '../..');
const css = readFileSync(resolve(RAIZ, 'resources/css/publico.css'), 'utf8').replace(/\/\*[\s\S]*?\*\//g, '');

/** Los tokens `--sp-*` de un bloque de declaraciones. */
const tokensDe = (cuerpo) => {
    const mapa = {};

    for (const [, nombre, valor] of cuerpo.matchAll(/(--sp-[a-z0-9-]+)\s*:\s*([^;]+);/g)) {
        mapa[nombre] = valor.trim();
    }

    return mapa;
};

// La regla `.sp-scope { … }` a secas (no `.sp-scope * {` ni la del tema oscuro).
const reglaClara = css.match(/(?:^|[};])\s*\.sp-scope\s*\{([^}]*)\}/);
const bloqueOscuro = css.match(/@media\s+screen\s+and\s+\(prefers-color-scheme:\s*dark\)\s*\{\s*\.sp-scope:not\(\.sp-solo-claro\)\s*\{([^}]*)\}\s*\}/);

const luminancia = (hex) => {
    const [r, g, b] = [1, 3, 5].map((i) => parseInt(hex.slice(i, i + 2), 16) / 255);
    const canal = (c) => (c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4);

    return 0.2126 * canal(r) + 0.7152 * canal(g) + 0.0722 * canal(b);
};

const contraste = (a, b) => {
    const [claro, oscuro] = [luminancia(a), luminancia(b)].sort((x, y) => y - x);

    return (claro + 0.05) / (oscuro + 0.05);
};

const dosDecimales = (valor) => Math.round(valor * 100) / 100;

/** Los tokens que cambian con el tema. La barra de gobierno y la franja son marca y no cambian. */
const DE_TEMA = ['--sp-bg', '--sp-sup', '--sp-tinta', '--sp-gris', '--sp-linea', '--sp-linea2', '--sp-acc', '--sp-acc-d', '--sp-acc-l', '--sp-err'];

/**
 * Lo que la pantalla combina: [qué es, color de adelante, fondo, mínimo].
 * Cada fila existe en el marcado (React y Blade usan las mismas clases).
 */
const PARES = [
    ['el texto sobre la página', '--sp-tinta', '--sp-bg', 4.5],
    ['el texto sobre la tarjeta', '--sp-tinta', '--sp-sup', 4.5],
    ['el texto sobre la opción elegida', '--sp-tinta', '--sp-acc-l', 4.5],
    ['el texto secundario sobre la página', '--sp-gris', '--sp-bg', 4.5],
    ['el texto secundario sobre la tarjeta', '--sp-gris', '--sp-sup', 4.5],
    ['los enlaces y rótulos sobre la tarjeta', '--sp-acc-d', '--sp-sup', 4.5],
    ['los enlaces y rótulos sobre la página', '--sp-acc-d', '--sp-bg', 4.5],
    ['el rótulo de la opción elegida', '--sp-acc-d', '--sp-acc-l', 4.5],
    ['el mensaje de error sobre la tarjeta', '--sp-err', '--sp-sup', 4.5],
    ['el mensaje de error sobre la página', '--sp-err', '--sp-bg', 4.5],
    ['el texto del botón de acento', '--sp-sup', '--sp-acc', 4.5],
    ['el texto del botón de acento al pasar el puntero', '--sp-sup', '--sp-acc-d', 4.5],
    ['el texto del botón «Enviar aviso» y del 133', '--sp-sup', '--sp-err', 4.5],
    ['el texto del botón de envío sin JavaScript', '--sp-sup', '--sp-tinta', 4.5],
    ['el texto de la barra de gobierno', '--sp-gob-tinta', '--sp-gob', 4.5],
    ['el borde de los controles sobre la tarjeta', '--sp-linea2', '--sp-sup', 3],
    ['el borde de los controles sobre la página', '--sp-linea2', '--sp-bg', 3],
    ['el anillo de foco sobre la tarjeta', '--sp-acc', '--sp-sup', 3],
    ['el anillo de foco sobre la página', '--sp-acc', '--sp-bg', 3],
    ['el anillo de foco sobre la opción elegida', '--sp-acc', '--sp-acc-l', 3],
    ['el borde de un campo con error', '--sp-err', '--sp-sup', 3],
    ['el anillo de foco de los botones rojos sobre la página', '--sp-err', '--sp-bg', 3],
];

describe('la paleta de la denuncia en claro y en oscuro (WCAG 2.2, 1.4.3 y 1.4.11)', () => {
    it('la hoja declara el tema claro en .sp-scope y el oscuro en su media query de pantalla', () => {
        assert.ok(reglaClara, 'publico.css ya no declara la regla `.sp-scope { … }` con los tokens claros');
        assert.ok(
            bloqueOscuro,
            'publico.css no declara `@media screen and (prefers-color-scheme: dark) { .sp-scope:not(.sp-solo-claro) { … } }`',
        );
    });

    it('el oscuro redefine todos los tokens de tema, y sólo esos', () => {
        const claro = tokensDe(reglaClara[1]);
        const oscuro = tokensDe(bloqueOscuro[1]);

        for (const token of DE_TEMA) {
            assert.match(claro[token] ?? '', /^#[0-9a-f]{6}$/i, `el tema claro no declara ${token} como un color opaco de seis dígitos`);
            assert.match(oscuro[token] ?? '', /^#[0-9a-f]{6}$/i, `el tema oscuro no redefine ${token} como un color opaco de seis dígitos`);
            assert.notEqual(oscuro[token].toLowerCase(), claro[token].toLowerCase(), `el tema oscuro deja ${token} igual que en claro`);
        }

        // La marca no cambia con el tema: ni la barra de gobierno ni la franja.
        assert.deepEqual(Object.keys(oscuro).sort(), [...DE_TEMA].sort());
    });

    it('cada tema le dice al navegador cómo pintar los controles nativos', () => {
        assert.match(reglaClara[1], /color-scheme:\s*light\s*;/);
        assert.match(bloqueOscuro[1], /color-scheme:\s*dark\s*;/);
    });

    it('al imprimir el comprobante valen los tokens claros', () => {
        // Sin `screen`, un teléfono en modo oscuro imprimiría el folio en gris claro sobre papel blanco.
        assert.doesNotMatch(css, /@media\s*\(prefers-color-scheme:\s*dark\)/, 'hay un bloque oscuro sin `screen and`: también se aplicaría al imprimir');
    });

    for (const tema of ['claro', 'oscuro']) {
        describe(`tema ${tema}`, () => {
            const claro = tokensDe(reglaClara?.[1] ?? '');
            const mapa = tema === 'claro' ? claro : { ...claro, ...tokensDe(bloqueOscuro?.[1] ?? '') };

            for (const [nombre, adelante, fondo, minimo] of PARES) {
                it(`${nombre} llega a ${minimo}:1`, () => {
                    assert.ok(mapa[adelante] && mapa[fondo], `falta ${adelante} o ${fondo} en el tema ${tema}`);

                    const razon = contraste(mapa[adelante], mapa[fondo]);

                    assert.ok(razon >= minimo, `${nombre}: ${adelante} (${mapa[adelante]}) sobre ${fondo} (${mapa[fondo]}) mide ${dosDecimales(razon)}:1 y necesita ${minimo}:1`);
                });
            }
        });
    }
});

/*
 * Un color fijo de la paleta de Tailwind no cambia con el tema. Los
 * componentes de la denuncia sólo pintan con tokens `--sp-*`.
 */
describe('los componentes React de la denuncia sólo pintan con tokens', () => {
    const CARPETA = 'resources/js/publico/components/denuncia';
    const COLOR_FIJO = /\b(?:text|bg|border|outline|ring|accent|divide|placeholder|decoration)-(?:white|black|slate|gray|zinc|neutral|stone|red|rose|emerald|green|sky|blue|amber|yellow|orange)(?:-\d{2,3})?\b(?:\/\d+)?/g;
    // El velo detrás del diálogo de emergencia: negro translúcido en los dos temas, a propósito.
    const PERMITIDOS = new Set(['bg-black/60']);

    const componentes = readdirSync(resolve(RAIZ, CARPETA)).filter((archivo) => archivo.endsWith('.tsx') && !archivo.includes('.test.'));

    it('hay componentes que revisar', () => {
        assert.ok(componentes.length >= 10, `sólo se encontraron ${componentes.length} componentes en ${CARPETA}`);
    });

    for (const archivo of componentes) {
        it(`${archivo} no usa colores fijos`, () => {
            const fuente = readFileSync(resolve(RAIZ, CARPETA, archivo), 'utf8');
            const fijos = [...new Set(fuente.match(COLOR_FIJO) ?? [])].filter((clase) => !PERMITIDOS.has(clase));

            assert.deepEqual(fijos, [], `${archivo} usa colores que no cambian con el tema: ${fijos.join(', ')}`);
        });
    }

    it('la isla de ubicación del afectado se queda en claro', () => {
        const fuente = readFileSync(resolve(RAIZ, 'resources/js/publico/ubicacion/UbicacionMapa.tsx'), 'utf8');

        assert.match(fuente, /className="sp-scope sp-solo-claro /, 'UbicacionMapa perdió `sp-solo-claro`: su superficie clara dentro de la tarjeta oscura pasaría a oscura');
    });
});
```

Verificación:

```bash
bash "$S/verificar.sh" denuncia-tema-oscuro 1 --rojo 'node --test tests/js/contraste-de-la-denuncia.test.js'
bash "$S/verificar.sh" denuncia-tema-oscuro 1 'node --test tests/js/contraste-de-la-denuncia.test.js tests/js/contraste-de-los-accesos.test.js'
bash "$S/verificar.sh" denuncia-tema-oscuro 1 'npx vitest run resources/js/publico resources/js/vecino'
bash "$S/verificar.sh" denuncia-tema-oscuro 1 'npx tsc --noEmit'
```

Commit: `feat(denuncia): tema oscuro por prefers-color-scheme en los tokens de la pantalla`

## Tarea 2

**El camino sin JavaScript pinta sólo con tokens, y las páginas anuncian los dos esquemas.**

Archivos:

- Modificar `resources/views/denuncia/partials/formulario-sin-javascript.blade.php`, `resources/views/denuncia/sin-javascript.blade.php`, `resources/views/denuncia/emergencia.blade.php` y `resources/views/publico.blade.php` (sólo sus `<meta>`).
- Crear `tests/Feature/Publico/TemaOscuroDeLaDenunciaSinJavascriptTest.php`.

Reemplazo de clases en las tres vistas de `denuncia/` (cada clase fija por su token; en claro el resultado es prácticamente el mismo color):

| Clase fija | Token |
|---|---|
| `bg-white` | `bg-[var(--sp-sup)]` |
| `text-white` | `text-[var(--sp-sup)]` |
| `text-slate-900`, `text-slate-800` | `text-[var(--sp-tinta)]` |
| `text-slate-700`, `text-slate-600`, `text-slate-500` | `text-[var(--sp-gris)]` |
| `border-slate-300`, `border-slate-500` | `border-[var(--sp-linea2)]` |
| `bg-slate-900` | `bg-[var(--sp-tinta)]` |
| `outline-slate-900`, `outline-sky-500` | `outline-[var(--sp-acc)]` |
| `text-red-600`, `text-red-700` | `text-[var(--sp-err)]` |
| `border-red-700` | `border-[var(--sp-err)]` |
| `bg-red-700` | `bg-[var(--sp-err)]` |
| `outline-red-700` | `outline-[var(--sp-err)]` |
| `border-emerald-500`, `border-emerald-700` | `border-[var(--sp-acc)]` |

Reglas:

- Además del reemplazo, **cada campo de texto** (`<input>` de texto, teléfono, correo, fecha y archivo, `<select>`, `<textarea>`) lleva `bg-[var(--sp-sup)] text-[var(--sp-tinta)]` junto a su `border-[var(--sp-linea2)]`. Los radios, las casillas, los `hidden` y el señuelo no.
- Sólo cambian clases de color: ningún texto, `id`, `name`, tamaño ni estructura. Los comentarios Blade pueden seguir nombrando clases viejas (el test los ignora).
- En `sin-javascript.blade.php` y `emergencia.blade.php`, el `<meta name="theme-color" content="#355a63">` se reemplaza por tres líneas: `<meta name="color-scheme" content="light dark">`, `<meta name="theme-color" content="#355a63" media="(prefers-color-scheme: light)">` y `<meta name="theme-color" content="#0f1719" media="(prefers-color-scheme: dark)">`. En `publico.blade.php` (que ya anuncia `color-scheme`) sólo el `theme-color` pasa a esas dos líneas con `media`. El valor oscuro es el `--sp-bg` oscuro de la Tarea 1: el test lo lee de la hoja.
- Las tres vistas ya están en los `@source` de `publico.css`: las clases con tokens se generan sin tocar la hoja.

Cambios de referencia (la parte del formulario se muestra sobre el resultado del plan `pulido-sala-y-denuncia`):

```diff
--- a/resources/views/denuncia/partials/formulario-sin-javascript.blade.php
+++ b/resources/views/denuncia/partials/formulario-sin-javascript.blade.php
@@ -31,12 +31,12 @@
 @feature('boton-de-emergencia')
 <p class="mb-4">
     <a href="{{ route('denuncia.emergencia') }}"
-       class="flex min-h-14 w-full items-center justify-center rounded-lg bg-red-700 px-4 py-3 text-center text-lg font-bold text-white focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-700">
+       class="flex min-h-14 w-full items-center justify-center rounded-lg bg-[var(--sp-err)] px-4 py-3 text-center text-lg font-bold text-[var(--sp-sup)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-err)]">
         Emergencia: avisar ahora sin llenar el formulario
     </a>
 </p>
 @endfeature
-<form method="POST" action="{{ $formulario->urlRegistrar }}" enctype="multipart/form-data" class="space-y-4 rounded-xl bg-white p-4 shadow">
+<form method="POST" action="{{ $formulario->urlRegistrar }}" enctype="multipart/form-data" class="space-y-4 rounded-xl bg-[var(--sp-sup)] p-4 shadow">
     @csrf
 
     {{-- Al volver con errores (pulido del 18-nov-2026): un resumen con un
@@ -50,7 +50,7 @@
         $primerCampoConError = $erroresDeCampos[0]['id'] ?? null;
     @endphp
     @if ($erroresDeCampos !== [])
-        <section aria-labelledby="resumen-de-errores-titulo" class="rounded-lg border-2 border-red-700 bg-white p-4">
+        <section aria-labelledby="resumen-de-errores-titulo" class="rounded-lg border-2 border-[var(--sp-err)] bg-[var(--sp-sup)] p-4">
             <h2 id="resumen-de-errores-titulo" class="font-semibold">
                 {{ count($erroresDeCampos) === 1 ? 'Hay 1 dato por revisar' : 'Hay '.count($erroresDeCampos).' datos por revisar' }}
             </h2>
@@ -58,7 +58,7 @@
                 @foreach ($erroresDeCampos as $errorDeCampo)
                     <li>
                         <a href="#{{ $errorDeCampo['id'] }}"
-                           class="inline-flex min-h-11 items-center text-sm font-semibold text-red-700 underline focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-slate-900">{{ $errorDeCampo['etiqueta'] }}: {{ $errorDeCampo['mensaje'] }}</a>
+                           class="inline-flex min-h-11 items-center text-sm font-semibold text-[var(--sp-err)] underline focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]">{{ $errorDeCampo['etiqueta'] }}: {{ $errorDeCampo['mensaje'] }}</a>
                     </li>
                 @endforeach
             </ul>
@@ -69,7 +69,7 @@
         <label class="block text-sm font-semibold" for="tipo">¿Qué está pasando?</label>
         <select id="tipo" name="tipo_incidente_id" required @if ($primerCampoConError === 'tipo') autofocus @endif
                 @error('tipo_incidente_id') aria-invalid="true" aria-describedby="tipo-error" @enderror
-                class="mt-1 w-full rounded-lg border border-slate-300 p-3">
+                class="mt-1 w-full rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] text-[var(--sp-tinta)] p-3">
             <option value="">Elige una opción</option>
             @foreach (collect($formulario->tipos)->groupBy('grupo') as $grupo => $tipos)
                 <optgroup label="{{ $grupo }}">
@@ -80,7 +80,7 @@
             @endforeach
         </select>
         @error('tipo_incidente_id')
-            <p id="tipo-error" class="mt-1 text-xs text-red-600">{{ $message }}</p>
+            <p id="tipo-error" class="mt-1 text-xs text-[var(--sp-err)]">{{ $message }}</p>
         @enderror
     </div>
 
@@ -89,9 +89,9 @@
          Sin JavaScript no se puede mostrar sólo la del tipo elegido, así que
          la lista completa queda a un toque. <details> es nativo: se abre con
          el teclado y no necesita script. --}}
-    <details class="rounded-lg border border-slate-300 text-sm text-slate-700">
-        <summary class="flex min-h-11 cursor-pointer items-center px-3 py-2 font-semibold text-slate-900 underline focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-slate-900">Ver qué significa cada tipo de hecho</summary>
-        <dl class="space-y-2 border-t border-slate-300 px-3 py-3">
+    <details class="rounded-lg border border-[var(--sp-linea2)] text-sm text-[var(--sp-gris)]">
+        <summary class="flex min-h-11 cursor-pointer items-center px-3 py-2 font-semibold text-[var(--sp-tinta)] underline focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]">Ver qué significa cada tipo de hecho</summary>
+        <dl class="space-y-2 border-t border-[var(--sp-linea2)] px-3 py-3">
             @foreach ($formulario->tipos as $tipo)
                 @if ($tipo->ayuda)
                     <div>
@@ -103,19 +103,19 @@
         </dl>
     </details>
     @if (collect($formulario->tipos)->contains(fn ($tipo) => filled($tipo->desvioA)))
-        <section aria-label="Ayuda inmediata" class="rounded-lg border-2 border-red-700 bg-white p-4">
+        <section aria-label="Ayuda inmediata" class="rounded-lg border-2 border-[var(--sp-err)] bg-[var(--sp-sup)] p-4">
             <h2 class="font-semibold">Si está pasando ahora, llama primero</h2>
-            <p class="mt-1 text-sm text-slate-700">Este aviso lo revisa la central municipal durante el día. La ayuda inmediata es:</p>
+            <p class="mt-1 text-sm text-[var(--sp-gris)]">Este aviso lo revisa la central municipal durante el día. La ayuda inmediata es:</p>
             <ul class="mt-2 space-y-2">
                 @foreach ($formulario->tipos as $tipo)
                     @if ($tipo->desvioA)
                         <li>{{ $tipo->nombre }}:
-                            <a href="tel:{{ $tipo->desvioA }}" class="inline-flex min-h-11 items-center rounded-lg px-2 font-bold text-red-700 underline focus-visible:outline-2 focus-visible:outline-offset-2">llama al {{ $tipo->desvioA }}</a>
+                            <a href="tel:{{ $tipo->desvioA }}" class="inline-flex min-h-11 items-center rounded-lg px-2 font-bold text-[var(--sp-err)] underline focus-visible:outline-2 focus-visible:outline-offset-2">llama al {{ $tipo->desvioA }}</a>
                         </li>
                     @endif
                 @endforeach
             </ul>
-            <p class="mt-2 text-sm text-slate-700">Puedes seguir con el aviso igual.</p>
+            <p class="mt-2 text-sm text-[var(--sp-gris)]">Puedes seguir con el aviso igual.</p>
         </section>
     @endif
 
@@ -123,14 +123,14 @@
         <label class="block text-sm font-semibold" for="descripcion">Cuéntanos qué viste</label>
         <textarea id="descripcion" name="descripcion" rows="4" required minlength="10" @if ($primerCampoConError === 'descripcion') autofocus @endif
                   @error('descripcion') aria-invalid="true" aria-describedby="descripcion-error" @enderror
-                  class="mt-1 w-full rounded-lg border border-slate-300 p-3"
+                  class="mt-1 w-full rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] text-[var(--sp-tinta)] p-3"
                   placeholder="Qué pasó, cuántas personas, hace cuánto…">{{ old('descripcion') }}</textarea>
         @error('descripcion')
-            <p id="descripcion-error" class="mt-1 text-xs text-red-600">{{ $message }}</p>
-        @enderror
-    </div>
-
-    <fieldset class="min-w-0 rounded-lg border border-slate-300 p-3">
+            <p id="descripcion-error" class="mt-1 text-xs text-[var(--sp-err)]">{{ $message }}</p>
+        @enderror
+    </div>
+
+    <fieldset class="min-w-0 rounded-lg border border-[var(--sp-linea2)] p-3">
         <legend class="px-1 text-sm font-semibold">¿Cuándo ocurrió?</legend>
         @foreach (['ahora' => 'Está pasando ahora', 'hoy' => 'Hoy, más temprano', 'otro' => 'Otro día'] as $valor => $texto)
             <label class="mt-1 flex min-h-11 items-center gap-2" for="cuando-{{ $valor }}">
@@ -143,9 +143,9 @@
         <label class="mt-2 block text-sm" for="ocurrido_el">¿Qué día? (solo si fue otro día)</label>
         <input id="ocurrido_el" name="ocurrido_el" type="date" max="{{ now()->toDateString() }}" value="{{ old('ocurrido_el') }}" @if ($primerCampoConError === 'ocurrido_el') autofocus @endif
                @error('ocurrido_el') aria-invalid="true" aria-describedby="ocurrido-el-error" @enderror
-               class="mt-1 w-full rounded-lg border border-slate-300 p-3">
-        @error('cuando')<p id="cuando-error" class="mt-1 text-xs text-red-600">{{ $message }}</p>@enderror
-        @error('ocurrido_el')<p id="ocurrido-el-error" class="mt-1 text-xs text-red-600">{{ $message }}</p>@enderror
+               class="mt-1 w-full rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] text-[var(--sp-tinta)] p-3">
+        @error('cuando')<p id="cuando-error" class="mt-1 text-xs text-[var(--sp-err)]">{{ $message }}</p>@enderror
+        @error('ocurrido_el')<p id="ocurrido-el-error" class="mt-1 text-xs text-[var(--sp-err)]">{{ $message }}</p>@enderror
     </fieldset>
 
     <div>
@@ -156,10 +156,10 @@
         <label class="block text-sm font-semibold" for="direccion">Dirección o referencia</label>
         <input id="direccion" name="direccion" type="text" required value="{{ old('direccion') }}" @if ($primerCampoConError === 'direccion') autofocus @endif
                @error('direccion') aria-invalid="true" aria-describedby="direccion-error" @enderror
-               class="mt-1 w-full rounded-lg border border-slate-300 p-3"
+               class="mt-1 w-full rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] text-[var(--sp-tinta)] p-3"
                placeholder="Calle y número, o una referencia cercana">
         @error('direccion')
-            <p id="direccion-error" class="mt-1 text-xs text-red-600">{{ $message }}</p>
+            <p id="direccion-error" class="mt-1 text-xs text-[var(--sp-err)]">{{ $message }}</p>
         @enderror
     </div>
 
@@ -168,17 +168,17 @@
          servidor mira el CONTENIDO de cada archivo. El aviso va antes del
          envío, no después. --}}
     <div>
-        <label class="block text-sm font-semibold" for="fotos">Fotos del hecho <span class="font-normal text-slate-500">(opcional, hasta {{ $formulario->maximoFotos }}, {{ $formulario->maximoMbPorFoto }} MB cada una)</span></label>
+        <label class="block text-sm font-semibold" for="fotos">Fotos del hecho <span class="font-normal text-[var(--sp-gris)]">(opcional, hasta {{ $formulario->maximoFotos }}, {{ $formulario->maximoMbPorFoto }} MB cada una)</span></label>
         <input id="fotos" name="fotos[]" type="file" multiple accept="image/jpeg,image/png,image/webp" @if ($primerCampoConError === 'fotos') autofocus @endif
                aria-describedby="fotos-aviso @error('fotos') fotos-error @enderror @error('fotos.*') fotos-error-archivo @enderror"
                @if ($errors->has('fotos') || $errors->has('fotos.*')) aria-invalid="true" @endif
-               class="mt-1 block w-full min-h-11 rounded-lg border border-slate-300 p-2 text-sm">
-        <p id="fotos-aviso" class="mt-1 text-xs text-slate-600">{{ $formulario->avisoFotos }}</p>
+               class="mt-1 block w-full min-h-11 rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] text-[var(--sp-tinta)] p-2 text-sm">
+        <p id="fotos-aviso" class="mt-1 text-xs text-[var(--sp-gris)]">{{ $formulario->avisoFotos }}</p>
         @error('fotos')
-            <p id="fotos-error" class="mt-1 text-xs text-red-600">{{ $message }}</p>
+            <p id="fotos-error" class="mt-1 text-xs text-[var(--sp-err)]">{{ $message }}</p>
         @enderror
         @if ($errors->has('fotos.*'))
-            <p id="fotos-error-archivo" class="mt-1 text-xs text-red-600">{{ $errors->first('fotos.*') }}</p>
+            <p id="fotos-error-archivo" class="mt-1 text-xs text-[var(--sp-err)]">{{ $errors->first('fotos.*') }}</p>
         @endif
     </div>
 
@@ -187,18 +187,18 @@
             <label class="block text-sm font-semibold" for="rut">Tu RUT</label>
             <input id="rut" name="rut" type="text" required value="{{ old('rut') }}" inputmode="text" @if ($primerCampoConError === 'rut') autofocus @endif
                    @error('rut') aria-invalid="true" aria-describedby="rut-error" @enderror
-                   class="mt-1 w-full rounded-lg border border-slate-300 p-3" placeholder="12.345.678-5">
+                   class="mt-1 w-full rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] text-[var(--sp-tinta)] p-3" placeholder="12.345.678-5">
             @error('rut')
-                <p id="rut-error" class="mt-1 text-xs text-red-600">{{ $message }}</p>
+                <p id="rut-error" class="mt-1 text-xs text-[var(--sp-err)]">{{ $message }}</p>
             @enderror
         </div>
         <div>
             <label class="block text-sm font-semibold" for="telefono">Tu teléfono</label>
             <input id="telefono" name="telefono" type="tel" required value="{{ old('telefono') }}" @if ($primerCampoConError === 'telefono') autofocus @endif
                    @error('telefono') aria-invalid="true" aria-describedby="telefono-error" @enderror
-                   class="mt-1 w-full rounded-lg border border-slate-300 p-3" placeholder="+56 9 1234 5678">
+                   class="mt-1 w-full rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] text-[var(--sp-tinta)] p-3" placeholder="+56 9 1234 5678">
             @error('telefono')
-                <p id="telefono-error" class="mt-1 text-xs text-red-600">{{ $message }}</p>
+                <p id="telefono-error" class="mt-1 text-xs text-[var(--sp-err)]">{{ $message }}</p>
             @enderror
         </div>
     </div>
@@ -207,25 +207,25 @@
          y el correo su dato. Sin la casilla, el correo no se guarda aunque
          venga escrito (RegistrarDenunciaRequest / DenunciaCiudadanaController). --}}
     <div>
-        <label class="block text-sm font-semibold" for="correo">Tu correo <span class="font-normal text-slate-500">(opcional)</span></label>
+        <label class="block text-sm font-semibold" for="correo">Tu correo <span class="font-normal text-[var(--sp-gris)]">(opcional)</span></label>
         <input id="correo" name="correo" type="email" value="{{ old('correo') }}" inputmode="email" autocomplete="email" @if ($primerCampoConError === 'correo') autofocus @endif
                @error('correo') aria-invalid="true" aria-describedby="correo-error" @enderror
-               class="mt-1 w-full rounded-lg border border-slate-300 p-3" placeholder="nombre@ejemplo.cl">
+               class="mt-1 w-full rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] text-[var(--sp-tinta)] p-3" placeholder="nombre@ejemplo.cl">
         @error('correo')
-            <p id="correo-error" class="mt-1 text-xs text-red-600">{{ $message }}</p>
+            <p id="correo-error" class="mt-1 text-xs text-[var(--sp-err)]">{{ $message }}</p>
         @enderror
     </div>
 
     <div class="flex items-start gap-3">
         <input id="avisar_por_correo" name="avisar_por_correo" type="checkbox" value="1" @checked(old('avisar_por_correo'))
-               class="mt-0.5 size-6 shrink-0 rounded border-slate-300">
+               class="mt-0.5 size-6 shrink-0 rounded border-[var(--sp-linea2)] bg-[var(--sp-sup)] text-[var(--sp-tinta)]">
         <label for="avisar_por_correo" class="text-sm">
             Avísame por correo cuando la central confirme o cierre mi aviso.
             Solo el folio y el estado, nunca el relato.
         </label>
     </div>
 
-    <p class="text-xs text-slate-500">
+    <p class="text-xs text-[var(--sp-gris)]">
         {{ $formulario->avisoPrivacidad }}
         Se conservan {{ $formulario->conservacionDias }} días desde
         que el caso se cierra y después se anonimizan.
@@ -249,7 +249,7 @@
     <input type="hidden" name="formulario_emitido_en" value="{{ $formulario->testigo }}">
 
     <button type="submit"
-            class="w-full rounded-lg bg-slate-900 py-4 font-bold text-white focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-sky-500">
+            class="w-full rounded-lg bg-[var(--sp-tinta)] py-4 font-bold text-[var(--sp-sup)] focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]">
         Enviar aviso
     </button>
 </form>
--- a/resources/views/denuncia/sin-javascript.blade.php
+++ b/resources/views/denuncia/sin-javascript.blade.php
@@ -3,7 +3,9 @@
 <head>
     <meta charset="utf-8">
     <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
-    <meta name="theme-color" content="#355a63">
+    <meta name="color-scheme" content="light dark">
+    <meta name="theme-color" content="#355a63" media="(prefers-color-scheme: light)">
+    <meta name="theme-color" content="#0f1719" media="(prefers-color-scheme: dark)">
 
     {{-- PWA instalable también sin JavaScript (spec 2026-10-03 §3): un <link>
          no es un script, así que este camino se «agrega a inicio» igual. --}}
@@ -40,22 +42,22 @@
                  Sin JavaScript no hay botón que llame a window.print(): el vecino
                  imprime o guarda como PDF desde el navegador, y la hoja deja sólo
                  este bloque. Las líneas `print:block` sólo existen en el papel. --}}
-            <div class="sp-comprobante rounded-xl border-2 border-emerald-500 bg-white p-5 text-center">
+            <div class="sp-comprobante rounded-xl border-2 border-[var(--sp-acc)] bg-[var(--sp-sup)] p-5 text-center">
                 <p class="hidden text-sm font-semibold print:block">Comprobante de aviso · Municipalidad de Graneros, Seguridad Pública</p>
                 <p class="text-3xl print:hidden" aria-hidden="true">✅</p>
                 {{-- Sin el Hero (marco en modo confirmación), éste es el h1 de la página. --}}
                 <h1 class="mt-2 text-2xl font-semibold">Aviso recibido</h1>
-                <p class="mt-1 text-sm text-slate-600 print:hidden">{{ session('mensaje') }}</p>
-                <p class="mt-3 text-xs uppercase tracking-wide text-slate-500">Tu número de folio</p>
+                <p class="mt-1 text-sm text-[var(--sp-gris)] print:hidden">{{ session('mensaje') }}</p>
+                <p class="mt-3 text-xs uppercase tracking-wide text-[var(--sp-gris)]">Tu número de folio</p>
                 <p class="font-mono text-lg font-bold">{{ session('folio') }}</p>
                 <p class="hidden text-sm print:block">Fecha: {{ now()->translatedFormat('d/m/Y') }}</p>
                 <p class="hidden text-sm print:block">Estado: Recibido. La central lo está revisando.</p>
                 <p class="hidden text-sm print:block">Consulta en qué va con tu folio y tu RUT en: {{ route('consulta') }}</p>
-                <p class="mt-3 text-xs text-slate-500 print:hidden">
+                <p class="mt-3 text-xs text-[var(--sp-gris)] print:hidden">
                     Guárdalo: con él y tu RUT puedes
                     <a href="{{ route('consulta') }}" class="font-semibold underline">consultar en qué va tu aviso</a>.
                 </p>
-                <p class="mt-2 text-xs text-slate-500 print:hidden">
+                <p class="mt-2 text-xs text-[var(--sp-gris)] print:hidden">
                     Para guardar este comprobante, imprime la página o guárdala como PDF
                     (Ctrl+P, o «Compartir → Imprimir» en el teléfono).
                 </p>
@@ -65,7 +67,7 @@
                  el mensaje en `error`. Sin esto el vecino recibía el formulario
                  en silencio. --}}
             @if (session('error'))
-                <div role="alert" class="mb-4 rounded-xl border-2 border-red-700 bg-white p-4 text-sm text-slate-800">
+                <div role="alert" class="mb-4 rounded-xl border-2 border-[var(--sp-err)] bg-[var(--sp-sup)] p-4 text-sm text-[var(--sp-tinta)]">
                     <p class="font-semibold">No pudimos registrar tu denuncia</p>
                     <p class="mt-1">{{ session('error') }}</p>
                 </div>
--- a/resources/views/denuncia/emergencia.blade.php
+++ b/resources/views/denuncia/emergencia.blade.php
@@ -3,7 +3,9 @@
 <head>
     <meta charset="utf-8">
     <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
-    <meta name="theme-color" content="#355a63">
+    <meta name="color-scheme" content="light dark">
+    <meta name="theme-color" content="#355a63" media="(prefers-color-scheme: light)">
+    <meta name="theme-color" content="#0f1719" media="(prefers-color-scheme: dark)">
     {{-- No se indexa (App\Support\Indexacion: no está en config('sitio.rutas_indexables')). --}}
     <link rel="canonical" href="{{ route('denuncia') }}">
     <title>Aviso de emergencia — Municipalidad de Graneros</title>
@@ -26,29 +28,29 @@
         :confirmacion="session()->has('folio')"
     >
         @if (session('folio'))
-            <div class="rounded-xl border-2 border-emerald-700 bg-white p-5 text-center text-slate-900">
+            <div class="rounded-xl border-2 border-[var(--sp-acc)] bg-[var(--sp-sup)] p-5 text-center text-[var(--sp-tinta)]">
                 <h1 class="text-2xl font-semibold">Seguridad Municipal recibió tu aviso</h1>
-                <p class="mt-3 text-xs uppercase tracking-wide text-slate-600">Tu número de folio</p>
+                <p class="mt-3 text-xs uppercase tracking-wide text-[var(--sp-gris)]">Tu número de folio</p>
                 <p class="font-mono text-lg font-bold">{{ session('folio') }}</p>
-                <p class="mt-3 text-sm text-slate-700">La central lo revisa ahora. Si dejaste un teléfono, pueden llamarte.</p>
+                <p class="mt-3 text-sm text-[var(--sp-gris)]">La central lo revisa ahora. Si dejaste un teléfono, pueden llamarte.</p>
                 @if ($emergencia->telefonoEnlace)
                     <p class="mt-4">
                         <a href="{{ $emergencia->telefonoEnlace }}"
-                           class="inline-flex min-h-11 items-center justify-center rounded-lg border-2 border-red-700 bg-white px-4 font-bold text-red-700 underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-700">
+                           class="inline-flex min-h-11 items-center justify-center rounded-lg border-2 border-[var(--sp-err)] bg-[var(--sp-sup)] px-4 font-bold text-[var(--sp-err)] underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-err)]">
                             Llamar al {{ $emergencia->telefono }}
                         </a>
                     </p>
                 @endif
-                <p class="mt-4 text-sm text-slate-700">Si hay riesgo para la vida, llama también al 133.</p>
+                <p class="mt-4 text-sm text-[var(--sp-gris)]">Si hay riesgo para la vida, llama también al 133.</p>
             </div>
         @elseif (! $activo)
-            <div role="alert" class="rounded-xl border-2 border-red-700 bg-white p-5 text-slate-900">
+            <div role="alert" class="rounded-xl border-2 border-[var(--sp-err)] bg-[var(--sp-sup)] p-5 text-[var(--sp-tinta)]">
                 <h2 class="text-xl font-semibold">El aviso rápido de emergencia no está disponible ahora</h2>
-                <p class="mt-3 text-sm text-slate-700">{{ $avisoApagado }}</p>
+                <p class="mt-3 text-sm text-[var(--sp-gris)]">{{ $avisoApagado }}</p>
                 @if ($emergencia->telefonoEnlace)
                     <p class="mt-4">
                         <a href="{{ $emergencia->telefonoEnlace }}"
-                           class="inline-flex min-h-11 items-center justify-center rounded-lg border-2 border-red-700 bg-white px-4 font-bold text-red-700 underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-700">
+                           class="inline-flex min-h-11 items-center justify-center rounded-lg border-2 border-[var(--sp-err)] bg-[var(--sp-sup)] px-4 font-bold text-[var(--sp-err)] underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-err)]">
                             Llamar al {{ $emergencia->telefono }}
                         </a>
                     </p>
@@ -59,17 +61,17 @@
             </div>
         @else
             @if (session('error'))
-                <div role="alert" class="mb-4 rounded-xl border-2 border-red-700 bg-white p-4 text-sm text-slate-800">
+                <div role="alert" class="mb-4 rounded-xl border-2 border-[var(--sp-err)] bg-[var(--sp-sup)] p-4 text-sm text-[var(--sp-tinta)]">
                     <p class="font-semibold">No pudimos enviar tu aviso</p>
                     <p class="mt-1">{{ session('error') }}</p>
                 </div>
             @endif
 
-            <form method="POST" action="{{ $emergencia->urlEnviar }}" class="space-y-4 rounded-xl border-2 border-red-700 bg-white p-4 text-slate-900 shadow">
+            <form method="POST" action="{{ $emergencia->urlEnviar }}" class="space-y-4 rounded-xl border-2 border-[var(--sp-err)] bg-[var(--sp-sup)] p-4 text-[var(--sp-tinta)] shadow">
                 @csrf
 
                 <h2 class="text-xl font-semibold">Aviso de emergencia</h2>
-                <p class="text-sm text-slate-700">
+                <p class="text-sm text-[var(--sp-gris)]">
                     Dinos dónde estás y Seguridad Municipal recibe el aviso de inmediato. La dirección y el
                     teléfono se usan sólo para atender este aviso.
                 </p>
@@ -77,7 +79,7 @@
                 @if ($emergencia->telefonoEnlace)
                     <p>
                         <a href="{{ $emergencia->telefonoEnlace }}"
-                           class="inline-flex min-h-11 items-center rounded-lg px-2 font-bold text-red-700 underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-700">
+                           class="inline-flex min-h-11 items-center rounded-lg px-2 font-bold text-[var(--sp-err)] underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-err)]">
                             O llama ahora al {{ $emergencia->telefono }}
                         </a>
                     </p>
@@ -88,9 +90,9 @@
                     <input id="emergencia-direccion" name="direccion" type="text" required maxlength="255"
                            autocomplete="street-address" value="{{ old('direccion') }}"
                            @error('direccion') aria-invalid="true" aria-describedby="emergencia-direccion-error" @enderror
-                           class="mt-1 min-h-11 w-full rounded-lg border border-slate-500 p-3">
+                           class="mt-1 min-h-11 w-full rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] text-[var(--sp-tinta)] p-3">
                     @error('direccion')
-                        <p id="emergencia-direccion-error" class="mt-1 text-sm text-red-700">{{ $message }}</p>
+                        <p id="emergencia-direccion-error" class="mt-1 text-sm text-[var(--sp-err)]">{{ $message }}</p>
                     @enderror
                 </div>
 
@@ -99,9 +101,9 @@
                     <input id="emergencia-telefono" name="telefono" type="tel" maxlength="20"
                            autocomplete="tel" value="{{ old('telefono') }}"
                            @error('telefono') aria-invalid="true" aria-describedby="emergencia-telefono-error" @enderror
-                           class="mt-1 min-h-11 w-full rounded-lg border border-slate-500 p-3">
+                           class="mt-1 min-h-11 w-full rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] text-[var(--sp-tinta)] p-3">
                     @error('telefono')
-                        <p id="emergencia-telefono-error" class="mt-1 text-sm text-red-700">{{ $message }}</p>
+                        <p id="emergencia-telefono-error" class="mt-1 text-sm text-[var(--sp-err)]">{{ $message }}</p>
                     @enderror
                 </div>
 
@@ -113,7 +115,7 @@
                 <input type="hidden" name="formulario_emitido_en" value="{{ $emergencia->testigo }}">
 
                 <button type="submit"
-                        class="min-h-14 w-full rounded-lg bg-red-700 px-4 py-4 text-lg font-bold text-white focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-700">
+                        class="min-h-14 w-full rounded-lg bg-[var(--sp-err)] px-4 py-4 text-lg font-bold text-[var(--sp-sup)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-err)]">
                     Enviar aviso de emergencia
                 </button>
 
--- a/resources/views/publico.blade.php
+++ b/resources/views/publico.blade.php
@@ -14,7 +14,8 @@
     <meta charset="utf-8">
     <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
     <meta name="color-scheme" content="light dark">
-    <meta name="theme-color" content="#355a63">
+    <meta name="theme-color" content="#355a63" media="(prefers-color-scheme: light)">
+    <meta name="theme-color" content="#0f1719" media="(prefers-color-scheme: dark)">
 
     {{-- PWA instalable de la denuncia (spec 2026-10-03 §3): el manifiesto no
          depende del interruptor, y el worker lo registra el bundle, no esta vista. --}}
```

Test de aceptación, `tests/Feature/Publico/TemaOscuroDeLaDenunciaSinJavascriptTest.php` (los colores fijos se buscan en la FUENTE de las vistas, para cubrir también las ramas que no se dibujan; los campos se revisan en el HTML ya dibujado, donde las directivas Blade no confunden a la expresión regular):

```php
<?php

declare(strict_types=1);

use Database\Seeders\TiposIncidenteSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

/**
 * El camino SIN JavaScript de la denuncia sigue el tema del teléfono.
 *
 * El tema oscuro redefine los tokens `--sp-*` (`resources/css/publico.css`).
 * Un color fijo de la paleta de Tailwind (`bg-white`, `text-slate-700`,
 * `border-red-700`…) no cambia con el tema: en oscuro deja una tarjeta blanca
 * o un texto gris oscuro sobre fondo oscuro. Estas vistas sólo pueden pintar
 * con tokens.
 */
uses(RefreshDatabase::class);

const VISTAS_SIN_JAVASCRIPT = [
    'denuncia/partials/formulario-sin-javascript.blade.php',
    'denuncia/sin-javascript.blade.php',
    'denuncia/emergencia.blade.php',
];

const COLOR_FIJO = '/\b(?:text|bg|border|outline|ring|accent|divide|placeholder|decoration)-(?:white|black|slate|gray|zinc|neutral|stone|red|rose|emerald|green|sky|blue|amber|yellow|orange)(?:-\d{2,3})?\b/';

/** El HTML de una vista sin sus comentarios de Blade (pueden nombrar clases viejas). */
function fuenteSinComentarios(string $vista): string
{
    return (string) preg_replace('/\{\{--.*?--\}\}/s', '', (string) file_get_contents(resource_path('views/'.$vista)));
}

it('ninguna vista del camino sin JavaScript pinta con un color fijo de la paleta', function (string $vista) {
    preg_match_all(COLOR_FIJO, fuenteSinComentarios($vista), $fijos);

    expect(array_values(array_unique($fijos[0])))->toBe([], "{$vista} usa colores que no cambian con el tema");
})->with(VISTAS_SIN_JAVASCRIPT);

it('los campos de texto llevan su propia superficie y su propio color de texto', function (string $ruta) {
    $this->seed(TiposIncidenteSeeder::class);

    $html = (string) $this->get($ruta)->assertOk()->getContent();

    preg_match_all('/<(?:input|select|textarea)\b[^>]*>/i', $html, $controles);

    $deTexto = array_values(array_filter(
        $controles[0],
        fn (string $control): bool => preg_match('/\btype="(?:hidden|radio|checkbox)"/', $control) !== 1
            && ! str_contains($control, 'tabindex="-1"'),
    ));

    expect($deTexto)->not->toBe([]);

    foreach ($deTexto as $control) {
        expect($control)->toContain('bg-[var(--sp-sup)]')
            ->and($control)->toContain('text-[var(--sp-tinta)]')
            ->and($control)->toContain('border-[var(--sp-linea2)]');
    }
})->with(['/denuncia/sin-javascript', '/denuncia/emergencia']);

it('las dos páginas anuncian los dos esquemas y un color de barra por tema', function (string $ruta) {
    $this->seed(TiposIncidenteSeeder::class);

    $html = (string) $this->get($ruta)->assertOk()->getContent();
    $css = (string) file_get_contents(resource_path('css/publico.css'));

    // El color de la barra del navegador en oscuro es el fondo oscuro de la página: sale de la hoja, no se copia.
    preg_match('/@media\s+screen\s+and\s+\(prefers-color-scheme:\s*dark\)\s*\{\s*\.sp-scope:not\(\.sp-solo-claro\)\s*\{[^}]*--sp-bg:\s*(#[0-9a-f]{6})/i', $css, $fondoOscuro);

    expect($fondoOscuro)->not->toBe([], 'publico.css no declara --sp-bg en el tema oscuro');
    expect($html)->toContain('<meta name="color-scheme" content="light dark">')
        ->and($html)->toContain('<meta name="theme-color" content="#355a63" media="(prefers-color-scheme: light)">')
        ->and($html)->toContain('<meta name="theme-color" content="'.$fondoOscuro[1].'" media="(prefers-color-scheme: dark)">');
})->with(['/denuncia/sin-javascript', '/denuncia/emergencia']);

it('la vista raíz de la pantalla React anuncia los mismos colores de barra', function () {
    $vista = (string) file_get_contents(resource_path('views/publico.blade.php'));

    expect($vista)->toContain('<meta name="color-scheme" content="light dark">')
        ->and($vista)->toContain('<meta name="theme-color" content="#355a63" media="(prefers-color-scheme: light)">')
        ->and($vista)->toContain('<meta name="theme-color" content="#0f1719" media="(prefers-color-scheme: dark)">')
        ->and($vista)->not->toContain('<meta name="theme-color" content="#355a63">');
});
```

Verificación:

```bash
bash "$S/verificar.sh" denuncia-tema-oscuro 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/TemaOscuroDeLaDenunciaSinJavascriptTest.php'
bash "$S/verificar.sh" denuncia-tema-oscuro 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico tests/Feature/AccesibilidadFormularioSinJavascriptTest.php tests/Feature/AccesibilidadPublicaTest.php tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php tests/Feature/InterruptorDenunciaEnReactTest.php tests/Feature/CabecerasDeSeguridadTest.php'
```

Commit: `feat(denuncia): el camino sin JavaScript sigue el tema oscuro del teléfono`

## Tarea 3

**Prueba de navegador del tema oscuro, y documentación.**

Archivos:

- Crear `e2e/tests/publico-denuncia-tema-oscuro.spec.ts`.
- Modificar `CHANGELOG.md` y `CLAUDE.md`.

El spec afirma lo que la batería de contraste no puede: que en oscuro la página se pinta oscura (fondo, texto y campos), que en claro sigue clara, que al imprimir valen los tokens claros y que la barra del navegador toma un color por tema; y mide el contraste de `/denuncia/emergencia`, que no está en `publico-accesibilidad.spec.ts`. Usa `textosSinContraste` y `detallarContraste` de `e2e/tests/contraste.ts` (exportados, firmas `(page: Page): Promise<Hallazgo[]>` y `(hallazgos: Hallazgo[]): string`). Adjunta capturas en claro y en oscuro al informe. Se escribe acá y se ejecuta en la Tarea final.

```ts
import { expect, test, type Page } from '@playwright/test';

import { detallarContraste, textosSinContraste } from './contraste';

/**
 * La denuncia sigue el tema del teléfono (`prefers-color-scheme`), con y sin
 * JavaScript.
 *
 * La batería de `publico-accesibilidad.spec.ts` ya mide el contraste de estas
 * páginas en los dos modos, pero una pantalla que NO implementa el oscuro pasa
 * igual (mide los mismos colores dos veces). Esto afirma lo que falta: que en
 * oscuro la página de verdad se pinta oscura, que en claro sigue clara, que
 * los campos no quedan como rectángulos blancos y que el comprobante impreso
 * sale siempre con tinta oscura.
 */
test.use({ storageState: { cookies: [], origins: [] } });

const PAGINAS = ['/denuncia', '/denuncia/sin-javascript', '/denuncia/emergencia'];

/** Luminancia relativa (WCAG) de un color `rgb(...)` / `rgba(...)` calculado por el navegador. */
function luminancia(color: string): number {
  const partes = (color.match(/[\d.]+/g) ?? []).slice(0, 3).map(Number);

  if (partes.length !== 3) {
    throw new Error(`color que no entiendo: ${color}`);
  }

  const [r, g, b] = partes.map((valor) => {
    const c = valor / 255;

    return c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4;
  });

  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}

async function coloresDelMarco(page: Page): Promise<{ fondo: string; texto: string; campo: string | null }> {
  return page.evaluate(() => {
    const marco = document.querySelector('.sp-scope');

    if (marco === null) {
      throw new Error('la página no trae el marco .sp-scope');
    }

    const estilo = getComputedStyle(marco);
    const campo = marco.querySelector('main input[type="text"], main input[type="tel"], main textarea');

    return {
      fondo: estilo.backgroundColor,
      texto: estilo.color,
      campo: campo === null ? null : getComputedStyle(campo).backgroundColor,
    };
  });
}

for (const ruta of PAGINAS) {
  test(`${ruta}: en oscuro la página se pinta oscura, con el texto claro y los campos oscuros`, async ({ page }, informacion) => {
    await page.emulateMedia({ colorScheme: 'dark' });
    await page.setViewportSize({ width: 390, height: 844 });
    await page.goto(ruta);
    await page.waitForLoadState('networkidle');

    const colores = await coloresDelMarco(page);

    expect(luminancia(colores.fondo), `fondo ${colores.fondo}`).toBeLessThan(0.05);
    expect(luminancia(colores.texto), `texto ${colores.texto}`).toBeGreaterThan(0.6);
    expect(colores.campo, 'la página no tiene ningún campo de texto que medir').not.toBeNull();
    expect(luminancia(colores.campo as string), `campo ${colores.campo}`).toBeLessThan(0.1);

    await informacion.attach(`oscuro-telefono${ruta.replaceAll('/', '-')}.png`, {
      body: await page.screenshot({ fullPage: true }),
      contentType: 'image/png',
    });
  });

  test(`${ruta}: en claro sigue clara`, async ({ page }, informacion) => {
    await page.emulateMedia({ colorScheme: 'light' });
    await page.setViewportSize({ width: 390, height: 844 });
    await page.goto(ruta);
    await page.waitForLoadState('networkidle');

    const colores = await coloresDelMarco(page);

    expect(luminancia(colores.fondo), `fondo ${colores.fondo}`).toBeGreaterThan(0.8);
    expect(luminancia(colores.texto), `texto ${colores.texto}`).toBeLessThan(0.05);

    await informacion.attach(`claro-telefono${ruta.replaceAll('/', '-')}.png`, {
      body: await page.screenshot({ fullPage: true }),
      contentType: 'image/png',
    });
  });
}

/*
 * `/denuncia/emergencia` no está en la batería de `publico-accesibilidad.spec.ts`:
 * su contraste se mide acá, en los dos modos y al ancho del teléfono.
 */
for (const modo of ['light', 'dark'] as const) {
  test(`/denuncia/emergencia: todo el texto llega al contraste mínimo (${modo})`, async ({ page }) => {
    await page.emulateMedia({ colorScheme: modo });
    await page.setViewportSize({ width: 390, height: 844 });
    await page.goto('/denuncia/emergencia');
    await page.waitForLoadState('networkidle');

    const hallazgos = await textosSinContraste(page);

    expect(hallazgos, `Textos por debajo del mínimo en /denuncia/emergencia (${modo}):${detallarContraste(hallazgos)}`).toEqual([]);
  });
}

test('al imprimir con el teléfono en oscuro valen los colores claros', async ({ page }) => {
  await page.emulateMedia({ colorScheme: 'dark', media: 'print' });
  await page.goto('/denuncia/sin-javascript');

  const tinta = await page.evaluate(() => getComputedStyle(document.querySelector('.sp-scope') as Element).getPropertyValue('--sp-tinta').trim());

  expect(tinta.toLowerCase()).toBe('#161e22');
});

test('la barra del navegador toma un color por tema', async ({ page }) => {
  await page.goto('/denuncia');

  await expect(page.locator('meta[name="theme-color"][media="(prefers-color-scheme: light)"]')).toHaveAttribute('content', '#355a63');
  await expect(page.locator('meta[name="theme-color"][media="(prefers-color-scheme: dark)"]')).toHaveAttribute('content', '#0f1719');
});
```

`CHANGELOG.md`, bajo `## [Sin publicar]` → `### Agregado`, una entrada nueva: **«La denuncia ciudadana sigue el tema oscuro del teléfono.»** `/denuncia`, su versión sin JavaScript y el aviso de emergencia sin JavaScript se pintan en oscuro cuando el teléfono o el navegador están en oscuro; no hay conmutador ni cookie. El comprobante impreso sale siempre con tinta oscura. La barra de gobierno y la franja de colores no cambian. La página sin conexión de la PWA de la denuncia y la pantalla del enlace de ubicación quedan como estaban. **Al desplegar:** nada que configurar. Candados: `tests/js/contraste-de-la-denuncia.test.js`, `tests/Feature/Publico/TemaOscuroDeLaDenunciaSinJavascriptTest.php`, `e2e/tests/publico-denuncia-tema-oscuro.spec.ts`.

`CLAUDE.md`, en «La denuncia ciudadana en React», una subsección «Tema oscuro»: sigue `prefers-color-scheme`; los valores oscuros de `--sp-*` viven en `publico.css` dentro de `@media screen and (prefers-color-scheme: dark)` (con `screen` por el comprobante impreso) y sobre `.sp-scope:not(.sp-solo-claro)` (la isla de `/ubicacion/{token}` lleva `sp-solo-claro`); los componentes de `components/denuncia/` y las vistas Blade de `denuncia/` **no llevan colores fijos de Tailwind**, sólo tokens; quien agregue un par texto/fondo nuevo lo suma a `PARES` en `tests/js/contraste-de-la-denuncia.test.js`.

Verificación (instala las dependencias de `e2e/`, comprueba tipos y que Playwright carga el spec; no levanta el stack):

```bash
bash "$S/verificar.sh" denuncia-tema-oscuro 3 --rojo 'npm --prefix e2e ci --no-audit --no-fund >/dev/null 2>&1; env --chdir=e2e npx playwright test --list tests/publico-denuncia-tema-oscuro.spec.ts'
bash "$S/verificar.sh" denuncia-tema-oscuro 3 'npm --prefix e2e run typecheck && env --chdir=e2e npx playwright test --list tests/publico-denuncia-tema-oscuro.spec.ts'
bash "$S/verificar.sh" denuncia-tema-oscuro 3 'grep -q "sigue el tema oscuro del teléfono" CHANGELOG.md && grep -q "sp-solo-claro" CLAUDE.md'
```

Commit: `test(denuncia): prueba de navegador del tema oscuro y registro de cambios`

## Tarea final

Cada comando con `verificar.sh … final`. La suite Pest va en sus dos mitades, nunca en un solo proceso. No se toca `phpunit.xml`.

```bash
bash "$S/verificar.sh" denuncia-tema-oscuro final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" denuncia-tema-oscuro final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" denuncia-tema-oscuro final 'npm run test:js'
bash "$S/verificar.sh" denuncia-tema-oscuro final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" denuncia-tema-oscuro final 'npx tsc --noEmit'
bash "$S/verificar.sh" denuncia-tema-oscuro final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" denuncia-tema-oscuro final './vendor/bin/pint --test'
bash "$S/verificar.sh" denuncia-tema-oscuro final 'red-team-fuzzer .'
bash "$S/verificar.sh" denuncia-tema-oscuro final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" denuncia-tema-oscuro final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" preparar'
bash "$S/verificar.sh" denuncia-tema-oscuro final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" probar tests/publico-denuncia-tema-oscuro.spec.ts tests/publico-accesibilidad.spec.ts tests/publico-comprobante.spec.ts tests/publico-denuncia-pwa.spec.ts tests/publico-denuncia-errores.spec.ts'
bash "$S/verificar.sh" denuncia-tema-oscuro final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" bajar'
```

`publico-accesibilidad.spec.ts` es el candado que no se puede romper: mide contraste, foco visible, área táctil, axe y zoom de `/denuncia` y `/denuncia/sin-javascript` en claro y en oscuro, y ahora en oscuro mide colores distintos. Si denuncia un par por debajo del mínimo, se corrige el TOKEN en `publico.css` (y su fila en `PARES`), no el spec. Si el stack de `seg-e2e.sh` (contenedores `seg-e2e-*`, puerto 8097) está en uso por otro carril, no forzarlo: `subir` borra los contenedores que no son de este árbol.

Revisión visual obligatoria antes de dar por cerrado: abrir las capturas que adjunta `publico-denuncia-tema-oscuro.spec.ts` (claro y oscuro, a 390 px, de las tres páginas) y comprobar a ojo el escudo sobre la cabecera oscura, el mapa (sigue con teselas claras, a propósito) y el diálogo de emergencia.

## Fuera de alcance

- Conmutador manual de tema (claro/oscuro/automático), cookie o `localStorage`: el tema lo decide el sistema.
- La página sin conexión de la PWA de la denuncia (`denuncia/sin-conexion.blade.php`): es estática, va precacheada por el worker y cambiarla exige subir la versión de la caché (`resources/denuncia/sw.js:24`, `denuncia-v1`, fijada por `PwaDeLaDenunciaAcotadaTest` y `tests/js/sw-de-la-denuncia.test.js`). Queda en claro.
- Los colores del manifiesto de la PWA (`DenunciaPwaController`: `theme_color`, `background_color`).
- El estilo del mapa (teselas claras) y el color del pin (`MapaConPin.tsx`).
- `/ubicacion/{token}` (queda como está, con `sp-solo-claro`), `/consultar`, la portada, las pantallas de acceso, la consola y `vecino.css`.
- `marco.blade.php` y `Marco.tsx`: ya usan tokens; no se tocan (los cruza `ParidadDeMarcaDeLaDenunciaTest`).
- Cualquier cambio de texto, estructura, campos o tamaños; `phpunit.xml`, migraciones, variables de entorno, interruptores Pennant.

PLAN_LISTO
