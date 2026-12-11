# Plan `legal-vigencia-2027`: el sitio dice que la Ley 21.719 entra en vigencia el 15 de octubre de 2027

Repo `hefesto-studio-docker` (Hefesto, sitio público hefesto-studio.cl), worktree
`/home/cesar/ai-worktrees/studio-legal-neutro`, rama `bugfix/claude-legal-texto-neutro` desde `origin/main` (f0e9596).
Prioridad alta. Es solo texto: no hay build, ni `npm ci`, ni navegador.

Reglas para quien construye: un commit local con `git commit --only -- <rutas>`, mensaje en español con el porqué y
sin ninguna atribución a IA. Nada de push, PR ni merge. No leer `.env`. No tocar nada fuera de este worktree.
Prohibido definir o exportar `CARGA_MAX*`; aquí no hay nada pesado que correr. Evidencia con
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh legal-vigencia-2027 <1|final> [--rojo] '<comando>'`,
con el comando literal. El archivo de test se crea tal cual; si una aserción parece equivocada, detente y escríbelo
en `reporte.md`.

## Diagnóstico

La Ley N° 21.855 (Diario Oficial, 23-nov-2026) postergó la entrada en vigencia de la Ley N° 21.719 del 1 de
diciembre de 2026 al 15 de octubre de 2027. El sitio todavía publica la fecha antigua como hecho:

- `src/data/legal/privacidad.html:1` (archivo de una sola línea), sección «Marco y futuras funciones»:
  «Las modificaciones generales de la Ley N° 21.719 entran en vigor el 1 de diciembre de 2026.» y su versión en
  inglés «The general amendments under Law No. 21,719 take effect on December 1, 2026.»
- `src/data/legal/proteccion-datos.html:1`, sección «Fecha y alcance de la ley»: «La entrada en vigor general de las
  modificaciones de la Ley N° 21.719 está prevista para el 1 de diciembre de 2026.» y «The general amendments under
  Law No. 21,719 are scheduled to take effect on December 1, 2026.»
- `src/data/studio-fragments.json` (portada, 1,9 MB): «Entrada en vigor general: 1 de diciembre de 2026.» aparece
  tres veces (texto de la portada, clave del diccionario de traducción) y «General effective date: December 1, 2026.»
  una vez (valor en inglés).
- Copias generadas y versionadas: `dist/legal/privacidad/index.html` y `dist/legal/proteccion-datos/index.html` son
  idénticas byte a byte a su fuente (comprobado con `cmp`); `dist/index.html` incrusta las mismas cadenas de
  `studio-fragments.json`.

Decisión de César (1-dic-2026): la mención de la Ley 21.719 se mantiene; solo cambia la fecha y se agrega que ya
estamos preparados. No se puede decir que «ya rige» ni presentar obligaciones de la ley nueva como actuales.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de texto con una prueba guardiana.

## Tarea 1: fecha nueva en las fuentes, en `dist/` y prueba guardiana

**Archivos.** Modificar `src/data/legal/privacidad.html`, `src/data/legal/proteccion-datos.html`,
`src/data/studio-fragments.json`, `dist/legal/privacidad/index.html`, `dist/legal/proteccion-datos/index.html`,
`dist/index.html`. Crear `portable/tests/legal-vigencia.test.mjs`. Ningún otro archivo.

**Contrato: reemplazos exactos de cadena** (hazlos con un script de una sola pasada que reemplace todas las
apariciones, no a mano: los archivos son de una línea y `dist/index.html` pesa 1,9 MB; no reformatees ni
reserialices el JSON: reemplazo de texto sobre el archivo tal cual).

En `privacidad.html` (y después se copia a `dist/legal/privacidad/index.html`):

| Antes | Después |
|---|---|
| `Las modificaciones generales de la Ley N° 21.719 entran en vigor el 1 de diciembre de 2026.` | `Estamos preparados para la Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027 según la Ley N° 21.855.` |
| `The general amendments under Law No. 21,719 take effect on December 1, 2026.` | `We are prepared for Law No. 21,719, which takes effect on October 15, 2027 under Law No. 21,855.` |

En `proteccion-datos.html` (y después se copia a `dist/legal/proteccion-datos/index.html`):

| Antes | Después |
|---|---|
| `La entrada en vigor general de las modificaciones de la Ley N° 21.719 está prevista para el 1 de diciembre de 2026.` | `Estamos preparados para la Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027 según la Ley N° 21.855.` |
| `The general amendments under Law No. 21,719 are scheduled to take effect on December 1, 2026.` | `We are prepared for Law No. 21,719, which takes effect on October 15, 2027 under Law No. 21,855.` |

En los dos archivos legales, además, la línea de fecha:

| Antes | Después |
|---|---|
| `Actualizado: 4 de octubre de 2026` | `Actualizado: 1 de diciembre de 2026` |
| `Updated: October 4, 2026` | `Updated: December 1, 2026` |

En `src/data/studio-fragments.json` y en `dist/index.html` (todas las apariciones, las mismas en los dos):

| Antes | Después |
|---|---|
| `Entrada en vigor general: 1 de diciembre de 2026.` | `Estamos preparados para la Ley N° 21.719, que entra en vigencia el 15 de octubre de 2027.` |
| `General effective date: December 1, 2026.` | `We are prepared for Law No. 21,719, which takes effect on October 15, 2027.` |

Después de reemplazar: `cp src/data/legal/privacidad.html dist/legal/privacidad/index.html` y lo mismo con
`proteccion-datos`. El resto de cada frase («Trabajar en su preparación no equivale a una certificación…»,
«Experiencia técnica, sin certificación ni garantía…») no cambia. No se agrega ningún enlace nuevo.

**Test de aceptación (escribirlo primero, tal cual, en `portable/tests/legal-vigencia.test.mjs`).**

```js
// El sitio no puede publicar como hecho la fecha antigua de la Ley 21.719 ni decir
// que ya rige: la Ley 21.855 la postergó al 15 de octubre de 2027.

import test from "node:test";
import assert from "node:assert/strict";
import { readFileSync, readdirSync } from "node:fs";
import path from "node:path";
import { fileURLToPath } from "node:url";

const raiz = path.resolve(path.dirname(fileURLToPath(import.meta.url)), "..", "..");
const leer = (rel) => readFileSync(path.join(raiz, rel), "utf8");
const slugs = readdirSync(path.join(raiz, "src/data/legal"))
  .filter((f) => f.endsWith(".html"))
  .map((f) => f.slice(0, -5));

const PUBLICADOS = [
  ...slugs.map((s) => `src/data/legal/${s}.html`),
  ...slugs.map((s) => `dist/legal/${s}/index.html`),
  "src/data/studio-fragments.json",
  "dist/index.html",
];

/** Frases de texto visible: sin etiquetas, cortadas en punto seguido, «·» o comillas de JSON. */
function frases(texto) {
  return texto
    .replace(/<(script|style)\b[\s\S]*?<\/\1>/gi, " ")
    .replace(/<[^>]+>/g, " ")
    .split(/\.(?=\s|\\|"|$)|·|\\"|"/)
    .map((f) => f.trim())
    .filter(Boolean);
}

const FECHA_VIEJA = /1 de diciembre de 2026|1-dic-2026|December 1,? 2026|1 December 2026/i;
const VIGENCIA = /vigor|vigencia|vigente|rige|rigen|effect|in force/i;
const YA_RIGE = /\bya rige\b|\brige desde\b|\bvigente desde\b|\balready in force\b|\bin force since\b/i;
const AGENCIA = /notific\w+[^.]{0,60}\ba la Agencia\b|notif\w+[^.]{0,60}\bthe Agency\b/i;
const CONDICION = /cuando entre en vigencia|once (it|the law) takes effect/i;

test("hay seis páginas legales y cada una tiene su copia en dist", () => {
  assert.equal(slugs.length, 6);
  for (const s of slugs)
    assert.equal(
      leer(`dist/legal/${s}/index.html`),
      leer(`src/data/legal/${s}.html`),
      `dist/legal/${s} no coincide con su fuente`,
    );
});

for (const archivo of PUBLICADOS) {
  test(`${archivo}: no presenta la fecha antigua como vigencia ni dice que la ley ya rige`, () => {
    for (const f of frases(leer(archivo))) {
      assert.ok(!(FECHA_VIEJA.test(f) && VIGENCIA.test(f)), `fecha antigua como vigencia: «${f.slice(0, 160)}»`);
      if (/21[.,]719/.test(f)) assert.doesNotMatch(f, YA_RIGE, `dice que ya rige: «${f.slice(0, 160)}»`);
      if (AGENCIA.test(f))
        assert.match(f, CONDICION, `notificación a la Agencia como obligación actual: «${f.slice(0, 160)}»`);
    }
  });
}

test("las páginas de privacidad y de protección de datos dicen la fecha nueva en los dos idiomas", () => {
  for (const s of ["privacidad", "proteccion-datos"]) {
    const html = leer(`src/data/legal/${s}.html`);
    assert.match(html, /Estamos preparados para la Ley N° 21\.719, que entra en vigencia el 15 de octubre de 2027/, s);
    assert.match(html, /We are prepared for Law No\. 21,719, which takes effect on October 15, 2027/, s);
    assert.match(html, /Ley N° 21\.855/, s);
  }
});

test("la portada dice la fecha nueva en la fuente y en dist, y el JSON sigue siendo válido", () => {
  const fuente = leer("src/data/studio-fragments.json");
  assert.doesNotThrow(() => JSON.parse(fuente));
  for (const archivo of ["src/data/studio-fragments.json", "dist/index.html"]) {
    const t = leer(archivo);
    assert.match(t, /Estamos preparados para la Ley N° 21\.719, que entra en vigencia el 15 de octubre de 2027\./, archivo);
    assert.match(t, /We are prepared for Law No\. 21,719, which takes effect on October 15, 2027\./, archivo);
    assert.doesNotMatch(t, /Entrada en vigor general|General effective date/, archivo);
  }
});

test("la mención de la Ley 21.719 se mantiene en todas las páginas legales", () => {
  for (const s of slugs) assert.match(leer(`src/data/legal/${s}.html`), /21\.719/, s);
});
```

**Verificación.**
- Rojo (antes de cambiar nada): `node --test portable/tests/legal-vigencia.test.mjs` → sale ≠0; fallan al menos los
  tests de `privacidad`, `proteccion-datos`, `studio-fragments.json`, `dist/index.html` y los dos de «fecha nueva».
- Verde: `node --test portable/tests/legal-vigencia.test.mjs` → `# fail 0`, salida 0.
- Alcance: `test "$(git diff --name-only origin/main | sort | paste -sd,)" = "dist/index.html,dist/legal/privacidad/index.html,dist/legal/proteccion-datos/index.html,portable/tests/legal-vigencia.test.mjs,src/data/legal/privacidad.html,src/data/legal/proteccion-datos.html,src/data/studio-fragments.json"` → salida 0 (después del commit).
- Tamaño: `git diff --stat origin/main -- dist/index.html src/data/studio-fragments.json` muestra solo las líneas
  que contienen las cadenas (los archivos no se reformatearon).

**Criterios de aceptación.**
1. Ningún archivo publicado presenta el 1 de diciembre de 2026 como fecha de vigencia ni dice que la ley ya rige.
2. Privacidad, protección de datos y portada dicen «Estamos preparados para la Ley N° 21.719, que entra en vigencia
   el 15 de octubre de 2027», en español y en inglés.
3. `dist/legal/*` es idéntico a su fuente; `studio-fragments.json` sigue siendo JSON válido.
4. El diff toca solo los siete archivos listados.

## Verificación final

Con `verificar.sh legal-vigencia-2027 final '<comando>'`, cada uno por separado:

1. `node --test portable/tests/legal-vigencia.test.mjs` → `# fail 0`.
2. `red-team-fuzzer .` → 0.
3. `universal-pattern-detector --with-semgrep .` → 0.

## Fuera de alcance

- Cualquier otro texto de las páginas legales (proveedor de alojamiento, correo de contacto, descripción de qué datos
  se guardan): si algo ahí ya no es cierto, se anota en `reporte.md`, no se cambia.
- `npm ci`, `npm run build`, `npm test` completo, navegador: no se corren en este plan.
- Las copias de `~/Dev/personal/mvp/` (no son repos): las actualiza el arquitecto después de aprobar.
- Enlaces nuevos a fuentes, diseño, estilos, scripts, `portable/` salvo el test nuevo.
- `.env`, dependencias, CI, push, PR, merge y despliegue.

PLAN_LISTO
