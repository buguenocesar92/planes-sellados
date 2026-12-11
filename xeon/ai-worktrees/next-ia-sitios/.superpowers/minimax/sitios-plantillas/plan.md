# Plan sitios-plantillas: galería de las 48 plantillas, filtro por plataforma y fichas

## Datos de cliente: no

## Contexto fijo (vale para todo el plan)

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` en todos los comandos.
- Estado sellado del plan: `$ST=/home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/<slug>`;
  la base real es `$(cat $ST/base.txt)`. Toda comprobación «no se tocó astro-front» usa esa base, nunca `HEAD~N`.
- Repo `next-ia`, worktree `~/ai-worktrees/next-ia-sitios`, rama `feature/next-ia-sitios`. Todas las rutas de
  este plan son relativas a la raíz del worktree. Los comandos de verificación corren desde esa raíz.
- Spec: `docs/superpowers/specs/2026-12-10-next-ia-sitios-design.md`. Catálogo fuente:
  `docs/superpowers/specs/2026-12-10-next-ia-sitios-catalogo.json`. Diseño aprobable (referencia visual, no
  código): https://claude.ai/artifact/EtCyHV33UNkXdedxQHTtUE
- Base acordada con César: `68fa4b71492a2600443559a1321a1284f63df146` más los commits de documentación de la
  spec. El estado sellado guarda la base real en `base.txt`.
- **El repo no tiene remoto ni CI de GitHub.** Toda la verificación es local con `verificar.sh`. No hay
  `ci-github.sh` para este plan. Prohibido `git push`, PR y merge.
- **Prohibido editar cualquier archivo bajo `astro-front/`.** La verificación final lo comprueba con
  `B=$(cat $ST/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"`.
- Marca: «Powered by Hefesto» (en el logo de Next-IA) y «Una plataforma de Hefesto» en el pie son las únicas
  menciones de Hefesto; no se agregan otras en el texto visible.
- Los tests TypeScript compilan con `noUncheckedIndexedAccess` (heredado de `astro-front/tsconfig.json`): usar
  guardas o `!` en accesos indexados.
- Commits: uno por tarea, `git commit --only -- <rutas>`, Conventional Commits en español, sin atribución a IA.
- Versiones reales (no asumir otras): Laravel `^13.17`, Filament `^5.12.2`, Pest `^4.7`, PHP `^8.4`, Astro
  `^7.4.14`, React `^19.3.1`, Tailwind `^4.3.5`, Vitest `^5.1.2`, TypeScript `^5.9.3`.

## Límites del constructor

- Sin Docker ni Podman; no inspecciones contenedores ajenos.
- No leas `.env` ni archivos de credenciales; los valores secretos viven en `.env` y en este plan solo aparecen
  como nombres de variable. Ningún secreto en código, tests, commits ni logs.
- `verificacion.txt` lo escribe solo `verificar.sh`; nunca lo edites a mano. Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- El motor de pruebas queda fijo: Pest para PHP (`filament-admin`, SQLite `:memory:` de `phpunit.xml`), Vitest
  para TypeScript (`astro-sitios`). No cambies `phpunit.xml` ni la configuración de Vitest salvo que la tarea lo
  diga.
- Comandos pesados (instalación de dependencias, build, suites) por `~/bin/carga-segura <nombre> -- <cmd>`.
- Dependencias: `~/bin/carga-segura composer -- composer install --no-interaction --working-dir=filament-admin`
  y `~/bin/carga-segura npm -- npm ci --prefix astro-sitios` (después de que exista su `package-lock.json`).
  No agregues paquetes que el plan no nombre.
- Si algo del plan resulta imposible o contradice el código real, escribe `bloqueo.md` con el motivo exacto y
  continúa con las tareas independientes.
- Un `verificar.sh <slug> N` por cada `## Tarea N`, más `verificar.sh <slug> final` con los escáneres.

## Hefesto UI: qué reutilizar y qué no inventar

- **Tokens:** solo las variables `--hf-*` de `astro-sitios/src/styles/global.css` (copiadas de Next-IA en
  `sitios-astro-scaffold`). Paleta Hefesto UI naranja/cian de Next-IA: acción `--hf-accent` (#f97316) con texto
  `--hf-on-accent`, información `--hf-ia`/`--hf-ia-strong`, estados `--hf-success|warning|danger`. Prohibido
  escribir un color hexadecimal nuevo en un componente o página: si falta un tono, `bloqueo.md`.
- **Primitivas React** (islas): `astro-sitios/src/components/ui/{button,input,label,select,textarea,accordion,dialog}.tsx`
  y `src/lib/utils.ts`, copiadas tal cual de `astro-front` en el commit base. No se crean primitivas nuevas ni se
  editan estas salvo para importar rutas.
- **Patrones visuales de Hefesto UI** (en `.astro`): tarjeta = `--hf-surface` + borde `--hf-border` + radio
  `--hf-radius-lg`; fila de estado = franja izquierda de 3 px con el color del estado **más** el texto del estado
  (el color nunca va solo); cifras y códigos en `--hf-font-mono` con `font-variant-numeric: tabular-nums`; foco
  `outline: 3px solid var(--hf-focus); outline-offset: 2px`.
- **Panel Filament:** recursos nuevos bajo el panel existente, con `hefesto/laravel-ui` ya instalado
  (`config/hefesto-ui.php`); no se cambia la marca ni el tema del panel.
- **No inventar:** precios, plazos, textos legales, datos de contacto, testimonios, cifras de clientes, logos o
  fotos. El copy sale del catálogo; lo que falte queda como `[PENDIENTE CÉSAR: …]` visible en el texto.


## Diagnóstico

- **Depende de `sitios-astro-scaffold` y `sitios-catalogo-y-paginas` construidos.** Si no existen
  `astro-sitios/src/lib/rutas.ts`, `astro-sitios/src/lib/catalogo.ts`, `astro-sitios/src/layouts/Base.astro`,
  `astro-sitios/src/pages/index.astro` con la sección `id="plantillas"` y `astro-sitios/src/pages/[servicio].astro`,
  escribir `bloqueo.md` y parar. El coordinador re-sella este plan antes de construir para que su base los
  incluya. Lo que esos planes crean se da por existente: `Base.astro` (título y descripción por props, canónica
  propia, Open Graph, prop `jsonLd?: object[]` impresa como `<script type="application/ld+json" …>` con
  `serializarJsonLd`; `set:html` solo ahí), `src/lib/jsonld.ts` (`serializarJsonLd`, regla: el `origen` llega
  siempre de `Astro.site!.origin`, nunca un literal), el script `test:dist` (`tests/redPublicada.dist.ts`),
  la sección «Next-IA Sitios» de `docs/ESTADO.md`, `rutasPublicas()` en
  `rutas.ts` (única fuente del sitemap), `sitemap.xml.ts`, la página `/demo/` (servicio `demo` del catálogo),
  `<main id="contenido">` en `Base` y las secciones `#plantillas` y `#contacto` del inicio.
- Datos ya versionados en el repo (commit `58c0a5f`): `docs/superpowers/specs/assets-sitios/plantillas.json`
  es un **objeto** `{ "version": "2026-12-10.1", "fuente": "…", "plantillas": [ … ] }` (no un arreglo). Cada
  entrada trae `id`, `nombre`, `rubro`, `plataformas` (arreglo de slugs), `layout`, `titular`, `estado` y
  `miniatura` (`plantillas/<id>.webp`). Las 48 miniaturas reales de 640×400 están en
  `docs/superpowers/specs/assets-sitios/plantillas/<id>.webp`. `THIRD-PARTY-NOTICES.md` (commit `40f5f1a`) trae en
  su línea 3 la frase «Las fotos son referencias visuales y no representan trabajos, instalaciones o productos
  reales del negocio.», pero el resto del archivo no corresponde a `astro-sitios` (instrucción interna, GSAP,
  Three.js, daisyUI y 8 fotos con nombres que no se pueden mapear a las 48 miniaturas): **no se publica** en
  este plan (ver Fuera de alcance).
- Conteos reales comprobados contra el JSON (10-dic): 48 plantillas; 8 rubros de 6 (Alimentos, Servicios
  profesionales, Comercio, Especializados, Turismo y eventos, Hogar y oficios, Educación y bienestar, Cuidado
  personal); por el campo `plataformas`: wordpress 16, woocommerce 14, reservas 12, moodle 6, odoo 14. Las 48
  tienen `estado: "draft"` y `titular: ""`. Todos los `id` cumplen `^[a-z0-9-]+$` y ninguno coincide con un slug
  de plataforma. Ningún `nombre` contiene `& < > " '`.
- **Fuente de verdad del reparto:** el campo `plataformas` del JSON. El reparto de la spec §12 se derivó del
  `layout` al generar el JSON, pero el código **nunca** vuelve a calcular plataformas desde `layout`
  (`layout` no informa `odoo`).
- El vocabulario de `estado` es inglés (`draft`; el publicado será `published`). La galería muestra la
  etiqueta visible «Vista previa» salvo que `estado === "published"`, sin prometer que ya estén a la venta.
- `/cotizar/` lo crea `sitios-cotizador` (Tarea 6). Lee solo `?servicio=` y no conoce plantillas. Por eso
  «Cotizar» de la ficha va a `/#contacto` (sección del inicio con el formulario de `sitios-contacto-seguro`).
- `[PENDIENTE CÉSAR]` **el flujo de demo no tiene dueño:** `sitios-contacto-seguro` (Obj. 6) lo delega en
  `sitios-cotizador`, y `sitios-cotizador` (diagnóstico, regla 1 y Fuera de alcance) lo delega de vuelta y
  responde 422 a `demo`. Nadie lee `?plantilla=`. La ficha conserva «Pedir demo con esta plantilla» →
  `/demo/?plantilla=<id>` (página que sí existe) como manda la spec; **bloquea el despliegue** hasta que César
  asigne el flujo, y el informe de cierre lo dice.
- Astro con estilos con alcance agrega atributos `data-astro-cid-*` a los elementos: los tests toleran atributos
  y clases extra con `[^>]*` / `[^"]*`.
- `seo.test.ts` (`sitios-catalogo-y-paginas`, Tarea 4) trae
  `expect(rutasPublicas()).toEqual(["/", ...servicios().map((s) => \`/${s.slug}/\`), "/estudio/", "/precios/",` + `"/legal/terminos/", "/legal/privacidad/"]);` (dos líneas, `sitios-catalogo-y-paginas/cuerpo.md:909-910`),
  igualdad exacta que este plan rompe al agregar 54 rutas: la Tarea 2 ajusta esa sola línea.
- `sitios-contacto-seguro` agrega islas React (formulario, asistente) que pueden quedar en el layout: la
  comprobación «sin JS» de este plan mira solo el `<main id="contenido">`.
- Diseño de referencia: artboard `Plantillas` del canvas; spec `design.md:161` (rutas), `:177` (6 miniaturas en
  el inicio), `:555` (`CollectionPage` con `ItemList`), `:598-610` (sin JS, `<details>` por rubro, frase
  «Fotos de referencia; tu sitio va con tus fotos»).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un listado estático con filtros por ruta; los filtros son
  datos, no comportamiento.

## Desviaciones de la spec ([DA], César revisa)

- **Ficha en `/plantillas/ficha/<id>/`** en vez de `/plantillas/<id>` (`design.md:161`): `/plantillas/<plataforma>/`
  y `/plantillas/<id>/` serían dos rutas dinámicas en el mismo nivel; el prefijo `ficha/` evita que un `id`
  futuro choque con una plataforma y deja una sola `getStaticPaths` por ruta.
- Todo lo demás sigue la spec: botón «Pedir demo con esta plantilla», `<details>` por rubro, frase «Fotos de
  referencia; tu sitio va con tus fotos», 6 miniaturas en el inicio y `CollectionPage` en `/plantillas/`.

## Tarea 1: datos e imágenes de las plantillas en el sitio

**Archivos:**

- `astro-sitios/src/data/plantillas.json`: copia byte a byte de `docs/superpowers/specs/assets-sitios/plantillas.json`.
- `astro-sitios/public/plantillas/<id>.webp`: copia byte a byte de las 48 miniaturas (`cp`, sin recomprimir).
  En `public/plantillas/` no hay ningún otro archivo.
- `astro-sitios/src/lib/plantillas.ts` (firmas exactas):

```ts
import data from "../data/plantillas.json";

export type Plataforma = "wordpress" | "woocommerce" | "reservas" | "moodle" | "odoo";
export type Plantilla = { id: string; nombre: string; rubro: string; plataformas: Plataforma[]; layout: string;
  titular: string; estado: string; miniatura: string };
export const PLATAFORMAS: readonly { slug: Plataforma; nombre: string }[] = [
  { slug: "wordpress", nombre: "WordPress" },
  { slug: "woocommerce", nombre: "WooCommerce" },
  { slug: "reservas", nombre: "Reservas (MVP Supabase)" },
  { slug: "moodle", nombre: "Moodle" },
  { slug: "odoo", nombre: "Odoo" },
];
// Lanza Error("plataforma desconocida: <x>") si algún valor no es un slug de PLATAFORMAS. Nunca castea sin comprobar.
export function validarPlataformas(xs: readonly string[]): Plataforma[];
export type PlantillaCruda = Omit<Plantilla, "plataformas"> & { plataformas: string[] };
// Mapea raw.plantillas aplicando validarPlataformas a cada `plataformas` (lanza si hay una desconocida).
// Además lanza Error("id inválido: <x>") si el id no cumple /^[a-z0-9-]+$/ y Error("miniatura inválida: <x>")
// si miniatura !== `plantillas/${id}.webp`.
export function normalizar(raw: { plantillas: PlantillaCruda[] }): Plantilla[];
// normalizar(data) calculado una sola vez (constante de módulo). Nunca castea `plataformas`.
export function plantillas(): Plantilla[];
// Filtra por el campo `plataformas` (p.plataformas.includes(slug)), en el orden del JSON; nunca por `layout`.
export function porPlataforma(p: Plataforma): Plantilla[];
export function nombrePlataforma(p: Plataforma): string;   // nombre de PLATAFORMAS
export function rubros(): string[];                       // 8, en orden de primera aparición
export function porRubro(): { rubro: string; plantillas: Plantilla[] }[]; // orden rubros(), dentro en orden del JSON
export function plantillaPorId(id: string): Plantilla | undefined;
// "Vista previa" salvo que estado === "published" (entonces null).
export function etiquetaEstado(estado: string): string | null;
```

**Test (primero):** `astro-sitios/tests/plantillas.test.ts`

```ts
import { describe, expect, it } from "vitest";
import { readFileSync, readdirSync } from "node:fs";
import {
  PLATAFORMAS, plantillas, porPlataforma, rubros, porRubro, plantillaPorId, validarPlataformas, etiquetaEstado, normalizar,
  nombrePlataforma,
} from "../src/lib/plantillas";

const pub = new URL("../public/", import.meta.url).pathname;
const assets = new URL("../../docs/superpowers/specs/assets-sitios/", import.meta.url).pathname;

describe("datos de plantillas", () => {
  it("son copia exacta de los datos versionados", () => {
    const a = readFileSync(new URL("../src/data/plantillas.json", import.meta.url));
    const b = readFileSync(assets + "plantillas.json");
    expect(a.equals(b)).toBe(true);
  });
  it("hay 48 en 8 rubros de 6", () => {
    expect(plantillas()).toHaveLength(48);
    expect(rubros()).toHaveLength(8);
    for (const r of rubros()) expect(plantillas().filter((p) => p.rubro === r), r).toHaveLength(6);
    expect(porRubro().map((g) => g.rubro)).toEqual(rubros());
    expect(porRubro().flatMap((g) => g.plantillas)).toHaveLength(48);
  });
  it("reparte por el campo plataformas del JSON (no por layout)", () => {
    expect(PLATAFORMAS.map((p) => p.slug)).toEqual(["wordpress", "woocommerce", "reservas", "moodle", "odoo"]);
    expect(porPlataforma("wordpress")).toHaveLength(16);
    expect(porPlataforma("woocommerce")).toHaveLength(14);
    expect(porPlataforma("reservas")).toHaveLength(12);
    expect(porPlataforma("moodle")).toHaveLength(6);
    expect(porPlataforma("odoo")).toHaveLength(14);
    for (const p of PLATAFORMAS) {
      expect(porPlataforma(p.slug).every((x) => x.plataformas.includes(p.slug)), p.slug).toBe(true);
    }
    expect(nombrePlataforma("reservas")).toBe("Reservas (MVP Supabase)");
  });
  it("valida las plataformas en tiempo de ejecución", () => {
    expect(validarPlataformas(["wordpress", "odoo"])).toEqual(["wordpress", "odoo"]);
    expect(() => validarPlataformas(["joomla"])).toThrow(/plataforma desconocida: joomla/);
    const base = plantillas()[0]!;
    expect(() => normalizar({ plantillas: [{ ...base, plataformas: ["joomla"] }] })).toThrow(/plataforma desconocida: joomla/);
    expect(normalizar({ plantillas: [{ ...base, plataformas: ["moodle"] }] })[0]?.plataformas).toEqual(["moodle"]);
    expect(() => normalizar({ plantillas: [{ ...base, plataformas: ["moodle"], id: "../x" }] })).toThrow(/id inválido/);
    expect(() => normalizar({ plantillas: [{ ...base, plataformas: ["moodle"], miniatura: "../../x.webp" }] })).toThrow(/miniatura inválida/);
    expect(plantillas().every((p) => p.plataformas.every((x) => PLATAFORMAS.some((q) => q.slug === x)))).toBe(true);
  });
  it("cada miniatura es copia byte a byte y no hay archivos de más", () => {
    for (const p of plantillas()) {
      const copia = readFileSync(pub + p.miniatura);
      const original = readFileSync(assets + p.miniatura);
      expect(copia.equals(original), p.id).toBe(true);
    }
    const archivos = readdirSync(pub + "plantillas").sort();
    const esperados = plantillas().map((p) => p.miniatura.replace("plantillas/", "")).sort();
    expect(archivos).toEqual(esperados);
    expect(archivos.filter((n) => n.endsWith(".webp"))).toHaveLength(48);
  });
  it("busca por id", () => {
    expect(plantillaPorId("cafeteria")?.nombre).toBe("Cafetería");
    expect(plantillaPorId("no-existe")).toBeUndefined();
  });
  it("etiqueta de estado: vista previa salvo published", () => {
    expect(etiquetaEstado("draft")).toBe("Vista previa");
    expect(etiquetaEstado("published")).toBeNull();
    expect(etiquetaEstado("")).toBe("Vista previa");
    expect(etiquetaEstado("publicada")).toBe("Vista previa");
  });
});
```

Si la comprobación de `.env*` falla: `bloqueo.md` (no leer ni borrar esos archivos). Los builds van sin
las variables `PUBLIC_*` (Precisión 3 de `sitios-catalogo-y-paginas`).

**Verificación** (el build va antes de la suite completa porque `paginas.test.ts`, `seo.test.ts` y
`puente.test.ts` leen `dist/`, que no se versiona):

```
bash $S/verificar.sh sitios-plantillas 1 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- plantillas'
bash $S/verificar.sh sitios-plantillas 1 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example" -print)"'
bash $S/verificar.sh sitios-plantillas 1 '~/bin/carga-segura astro -- env -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-plantillas 1 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-plantillas 1 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
```

**Commit:** `git commit --only -- astro-sitios/src/data/plantillas.json astro-sitios/public/plantillas astro-sitios/src/lib/plantillas.ts astro-sitios/tests/plantillas.test.ts`
(las 48 `.webp` son archivos nuevos: antes, `git add -- astro-sitios/public/plantillas astro-sitios/src/data/plantillas.json astro-sitios/src/lib/plantillas.ts astro-sitios/tests/plantillas.test.ts`, solo esas rutas).

## Tarea 2: páginas `/plantillas/`, `/plantillas/<plataforma>/` y `/plantillas/ficha/<id>/`

**Markup fijado** (los tests dependen de él; Astro puede añadir `data-astro-cid-*` y clases extra, que los
tests toleran):

- Filtro de plataforma, idéntico en el índice y en cada página de plataforma, como **enlaces** y sin JS:

```html
<nav aria-label="Plataforma"><ul>
  <li><a href="/plantillas/" aria-current="page">Todas <span class="conteo">48</span></a></li>
  <li><a href="/plantillas/wordpress/">WordPress <span class="conteo">16</span></a></li>
  … (una por PLATAFORMAS, en su orden, con porPlataforma(slug).length)
</ul></nav>
```

  En los `<a>`, `href` va **antes** de `aria-current`; `aria-current="page"` solo en el enlace activo («Todas»
  en el índice, la plataforma en su página). Se escribe `aria-current={activo ? "page" : undefined}`. La
  tipografía del conteo va en el `<style>` del componente
  (`.conteo { font-family: var(--hf-font-mono); font-variant-numeric: tabular-nums }`), no con utilidades.
- Aviso de fotos visible en `/plantillas/`, en cada página de plataforma y en cada ficha, como un solo párrafo:
  `<p class="aviso-fotos">Fotos de referencia; tu sitio va con tus fotos. Las fotos son referencias visuales y
  no representan trabajos, instalaciones o productos reales del negocio.</p>` (la primera frase es de
  `design.md:610`; la segunda, de `THIRD-PARTY-NOTICES.md:3`; nada más). Sin enlace a archivos de avisos.
- Área táctil y foco: en `FiltroPlataformas.astro` y `TarjetaPlantilla.astro`, `<style>` con
  `a { min-height: 44px; display: inline-flex; align-items: center }` y
  `a:focus-visible { outline: 3px solid var(--hf-focus); outline-offset: 2px }`.
- Estado: la etiqueta es `<span class="estado">Vista previa</span>` (el texto termina justo antes de `</`),
  con la franja izquierda de 3 px de `--hf-warning` del preámbulo **más** el texto.
- En todo `<img>` de miniatura los atributos van en este orden: `src`, `alt`, `width`, `height`, `loading`,
  (`fetchpriority`), `decoding`.
- Títulos y descripciones (props de `Base`), armados solo con datos:
  - Índice: título `Plantillas · Next-IA Sitios`; descripción `${plantillas().length} plantillas en ${rubros().length} rubros, filtrables por plataforma.`
  - Plataforma: título `Plantillas para <nombre> · Next-IA Sitios`; descripción
    `<n> plantillas para <nombre>.` (`n = porPlataforma(slug).length`).
  - Ficha: título `<nombre> · Plantillas · Next-IA Sitios`; descripción
    `Plantilla <nombre> del rubro <rubro> para <nombres de sus plataformas unidos por ", ">.`
- JSON-LD del índice: `jsonLd={jsonLdPlantillas(Astro.site!.origin)}`. En `astro-sitios/src/lib/jsonld.ts` se
  agrega `export function jsonLdPlantillas(origen: string): object[]`, con `lista = porRubro().flatMap((g) =>
  g.plantillas)`: `[{ "@context": "https://schema.org", "@type": "CollectionPage", name: "Plantillas", url:
  origen + "/plantillas/", mainEntity: { "@type": "ItemList", numberOfItems: lista.length, itemListElement:
  lista.map((p, i) => ({ "@type": "ListItem", position: i + 1, name: p.nombre, url:
  \`${origen}/plantillas/ficha/${p.id}/\` })) } }]`. Nunca un origen literal.

**Archivos:**

- `astro-sitios/src/components/TarjetaPlantilla.astro`: raíz `<article>`, sin ningún `<section>` dentro; props `plantilla: Plantilla`, `prioridad: boolean` y
  `nivel: 2 | 3` (nivel del encabezado del nombre). `<img src="/<miniatura>" alt="Vista previa de la plantilla
  <nombre>" width="640" height="400" loading={prioridad ? "eager" : "lazy"} decoding="async">`, nombre en
  `<h2>` o `<h3>` según `nivel`, rubro, etiquetas de plataforma con `nombrePlataforma` (texto, no solo color),
  etiqueta de `etiquetaEstado(estado)` si no es `null`, y **un solo** `<a>` por tarjeta:
  `<a href="/plantillas/ficha/<id>/">Ver plantilla <span class="sr-only"><nombre></span></a>` (la imagen no
  enlaza). `sr-only` es la utilidad de Tailwind 4 ya presente vía `global.css`.
- `astro-sitios/src/components/FiltroPlataformas.astro`: prop `activa: Plataforma | null`; emite el `<nav>` de
  arriba.
- `astro-sitios/src/pages/plantillas/index.astro`: usa `Base` (título, descripción y JSON-LD de arriba); h1
  `${plantillas().length} plantillas, ${rubros().length} rubros`, el filtro con `activa={null}`, el aviso de fotos y, por cada grupo de
  `porRubro()`, `<h2>Rubro</h2><details open><summary>Ver las 6 plantillas de Rubro</summary>…</details>` con sus 6 tarjetas (`nivel={3}`). Solo las 4
  primeras tarjetas de la página llevan `prioridad` (`loading="eager"`).
- `astro-sitios/src/pages/plantillas/[plataforma].astro`: `getStaticPaths` sobre `PLATAFORMAS`; h1
  «Plantillas para <nombre>», el filtro con `activa={slug}`, el aviso, solo `porPlataforma(slug)` (en el orden
  del JSON) con `nivel={2}`, y las 4 primeras con `prioridad`.
- `astro-sitios/src/pages/plantillas/ficha/[id].astro`: `getStaticPaths` sobre `plantillas()`. `<h1>` con
  `nombre`, miniatura grande `<img src="/<miniatura>" alt="Vista previa de la plantilla <nombre>" width="640"
  height="400" loading="eager" fetchpriority="high" decoding="async">`, rubro, plataformas con
  `nombrePlataforma` (solo las suyas), etiqueta de estado, `titular` **solo si no es `""`** (si está vacío no se
  emite el elemento ni texto sustituto), el aviso de fotos y dos acciones: «Pedir demo con esta plantilla»
  (`/demo/?plantilla=<id>`) y «Cotizar» (`/#contacto`).
- Ninguna de estas páginas usa `<script>` en el `<main>` (salvo el JSON-LD que imprime `Base`) ni islas React.
  Sin colores literales: solo variables `--hf-*` y los patrones de tarjeta del preámbulo (nada de hexadecimales,
  `rgb()`, `oklch()`, `color-mix()` ni utilidades de color de Tailwind como `bg-orange-500`).
- `astro-sitios/src/lib/rutas.ts`: agregar al final de `rutasPublicas()`, en este orden, `/plantillas/`, cada
  `/plantillas/<plataforma>/` (orden `PLATAFORMAS`) y cada `/plantillas/ficha/<id>/` (orden del JSON).
- `astro-sitios/src/lib/jsonld.ts`: agregar `jsonLdPlantillas` (arriba); no se cambia nada más del archivo.
- `astro-sitios/tests/seo.test.ts`: reemplazar **solo** esas dos líneas
  `expect(rutasPublicas()).toEqual(["/", ...servicios().map((s) => \`/${s.slug}/\`), "/estudio/", "/precios/",` + `"/legal/terminos/", "/legal/privacidad/"]);` (dos líneas, `sitios-catalogo-y-paginas/cuerpo.md:909-910`) por
  `expect(rutasPublicas().filter((r) => !r.startsWith("/plantillas/"))).toEqual(["/", ...servicios().map((s) => \`/${s.slug}/\`), "/estudio/", "/precios/", "/legal/terminos/", "/legal/privacidad/"]);`
  (si otro plan ya construido agregó rutas a esa lista base, se conservan las suyas al final del arreglo esperado).
  La lista completa y en orden de las 54 rutas nuevas la comprueba `galeria.test.ts`.
- `astro-sitios/tests/jsonld.test.ts`: agregar el bloque `describe("jsonLdPlantillas", …)` de abajo al final.

**Test (primero):** `astro-sitios/tests/galeria.test.ts`

```ts
import { describe, expect, it } from "vitest";
import { existsSync, readFileSync, readdirSync, statSync } from "node:fs";
import { join } from "node:path";
import { PLATAFORMAS, plantillas, porPlataforma, porRubro, rubros, nombrePlataforma } from "../src/lib/plantillas";
import { rutasPublicas } from "../src/lib/rutas";

const raiz = new URL("../", import.meta.url).pathname;
const dist = raiz + "dist/";
const html = (r: string) => readFileSync(dist + r, "utf8");
const tarjetas = (h: string) => (h.match(/href="\/plantillas\/ficha\/[a-z0-9-]+\/"/g) ?? []).length;
const ids = (h: string) => [...h.matchAll(/href="\/plantillas\/ficha\/([a-z0-9-]+)\/"/g)].map((m) => m[1] ?? "");
const AVISO = "Fotos de referencia; tu sitio va con tus fotos. Las fotos son referencias visuales y no representan trabajos, instalaciones o productos reales del negocio.";
const sinJs = /<script(?![^>]*application\/ld\+json)/;
const principal = (h: string) => h.match(/<main[^>]*id="contenido"[^>]*>[\s\S]*<\/main>/)?.[0] ?? "";
const miniaturas = (h: string, carga: string) =>
  (h.match(new RegExp(`<img[^>]*src="/plantillas/[^"]+"[^>]*loading="${carga}"`, "g")) ?? []).length;
const estados = (h: string) => (h.match(/Vista previa<\//g) ?? []).length;
const escaparRe = (s: string) => s.replace(/[.*+?^${}()|[\]\\]/g, "\\$&");

function cabeza(h: string, titulo: string, descripcion: string) {
  expect(h).toContain(`<title>${titulo}</title>`);
  expect(h).toMatch(new RegExp(`<meta[^>]*name="description"[^>]*content="${escaparRe(descripcion)}"|<meta[^>]*content="${escaparRe(descripcion)}"[^>]*name="description"`));
}

function filtroCorrecto(h: string, activa: string | null) {
  const nav = h.match(/<nav[^>]*aria-label="Plataforma"[^>]*>[\s\S]*?<\/nav>/)?.[0] ?? "";
  expect(nav).not.toBe("");
  expect(nav).toMatch(/href="\/plantillas\/"[^>]*>[^<]*<span class="conteo[^"]*"[^>]*>48<\/span>/);
  for (const p of PLATAFORMAS) {
    const n = porPlataforma(p.slug).length;
    expect(nav, p.slug).toMatch(new RegExp(`href="/plantillas/${p.slug}/"[^>]*>[^<]*<span class="conteo[^"]*"[^>]*>${n}</span>`));
  }
  expect(nav.match(/aria-current="page"/g) ?? []).toHaveLength(1);
  const destino = activa === null ? "/plantillas/" : `/plantillas/${activa}/`;
  expect(nav).toMatch(new RegExp(`href="${destino}"[^>]*aria-current="page"`));
}

describe("galería generada", () => {
  it("la portada de plantillas muestra las 48 agrupadas por rubro, con filtro, aviso y sin JS", () => {
    const h = html("plantillas/index.html");
    const m = principal(h);
    expect(m).not.toBe("");
    expect(tarjetas(m)).toBe(48);
    for (const p of plantillas()) expect(m).toContain(`src="/${p.miniatura}"`);
    expect(m).toMatch(/<img[^>]+width="640"[^>]+height="400"/);
    filtroCorrecto(m, null);
    expect(m).toContain(AVISO);
    expect(m).not.toMatch(sinJs);
    expect(miniaturas(m, "eager")).toBe(4);
    expect(miniaturas(m, "lazy")).toBe(44);
    const h2 = [...m.matchAll(/<h2[^>]*>\s*([^<]+?)\s*<\/h2>/g)].map((x) => x[1] ?? "");
    expect(h2).toEqual(rubros());
    expect((m.match(/<details[^>]*\bopen\b/g) ?? []).length).toBe(8);
    expect(m).not.toMatch(/<summary[^>]*>\s*<h2/);
    expect(ids(m)).toEqual(porRubro().flatMap((g) => g.plantillas.map((x) => x.id)));
    expect(estados(m)).toBe(48);
    cabeza(h, "Plantillas · Next-IA Sitios", `${plantillas().length} plantillas en ${rubros().length} rubros, filtrables por plataforma.`);
    expect(m).toMatch(new RegExp(`<h1[^>]*>\\s*${plantillas().length} plantillas, ${rubros().length} rubros\\s*</h1>`));
  });
  it("la portada de plantillas trae CollectionPage con ItemList de 48", () => {
    const h = html("plantillas/index.html");
    const bloques = [...h.matchAll(/<script type="application\/ld\+json"[^>]*>([\s\S]*?)<\/script>/g)].map((x) => JSON.parse(x[1] ?? "{}"));
    const col = bloques.find((b) => b["@type"] === "CollectionPage");
    expect(col).toBeDefined();
    expect(col?.mainEntity?.["@type"]).toBe("ItemList");
    expect(col?.mainEntity?.itemListElement).toHaveLength(48);
    expect(col?.mainEntity?.itemListElement?.[0]?.url).toBe(`https://sitios.next-ia.cl/plantillas/ficha/${porRubro()[0]?.plantillas[0]?.id}/`);
  });
  it("cada plataforma tiene su página con sus plantillas exactas, filtro activo y sin JS", () => {
    for (const p of PLATAFORMAS) {
      const ruta = `plantillas/${p.slug}/index.html`;
      expect(existsSync(dist + ruta), ruta).toBe(true);
      const h = html(ruta);
      const m = principal(h);
      const n = porPlataforma(p.slug).length;
      expect(ids(m), p.slug).toEqual(porPlataforma(p.slug).map((x) => x.id));
      filtroCorrecto(m, p.slug);
      expect(m, p.slug).toContain(AVISO);
      expect(m, p.slug).not.toMatch(sinJs);
      expect(m, p.slug).not.toMatch(/<h3/);
      expect(miniaturas(m, "eager"), p.slug).toBe(Math.min(4, n));
      expect(estados(m), p.slug).toBe(n);
      cabeza(h, `Plantillas para ${p.nombre} · Next-IA Sitios`, `${n} plantillas para ${p.nombre}.`);
    }
  });
  it("cada enlace a la ficha nombra su plantilla", () => {
    const m = principal(html("plantillas/index.html"));
    for (const p of plantillas()) {
      const a = m.match(new RegExp(`<a\\b[^>]*href="/plantillas/ficha/${p.id}/"[^>]*>([\\s\\S]*?)</a>`))?.[1] ?? "";
      expect(a, p.id).toContain(p.nombre);
      expect(a, p.id).toContain("Ver plantilla");
    }
  });
  it("cada plantilla tiene su ficha completa con acciones de demo y contacto", () => {
    for (const p of plantillas()) {
      const h = html(`plantillas/ficha/${p.id}/index.html`);
      const m = principal(h);
      expect(m, p.id).toMatch(new RegExp(`<h1[^>]*>\\s*${escaparRe(p.nombre)}\\s*</h1>`));
      expect(m, p.id).toContain(`src="/${p.miniatura}"`);
      expect(m, p.id).toMatch(/fetchpriority="high"/);
      expect(m, p.id).toContain(p.rubro);
      for (const x of p.plataformas) expect(m, `${p.id} ${x}`).toContain(nombrePlataforma(x));
      for (const q of PLATAFORMAS) if (!p.plataformas.includes(q.slug)) expect(m, `${p.id} ${q.slug}`).not.toContain(q.nombre);
      expect(m, p.id).toMatch(/Vista previa<\//);
      expect(m, p.id).toContain(`href="/demo/?plantilla=${p.id}"`);
      expect(m, p.id).toContain("Pedir demo con esta plantilla");
      expect(m, p.id).toContain('href="/#contacto"');
      expect(m, p.id).not.toContain("/cotizar/?plantilla=");
      expect(m, p.id).toContain(AVISO);
      expect(m, p.id).not.toMatch(sinJs);
      expect(m, p.id).not.toMatch(/<p[^>]*>\s*<\/p>/);
      expect(m, p.id).not.toMatch(/titular|lorem|\[PENDIENTE/i);
      const plats = p.plataformas.map((x) => nombrePlataforma(x)).join(", ");
      cabeza(h, `${p.nombre} · Plantillas · Next-IA Sitios`, `Plantilla ${p.nombre} del rubro ${p.rubro} para ${plats}.`);
    }
  });
  it("rutasPublicas agrega las 54 rutas de plantillas en orden", () => {
    expect(rutasPublicas().filter((r) => r.startsWith("/plantillas/"))).toEqual([
      "/plantillas/",
      ...PLATAFORMAS.map((p) => `/plantillas/${p.slug}/`),
      ...plantillas().map((p) => `/plantillas/ficha/${p.id}/`),
    ]);
  });
  it("el sitemap incluye la galería, las plataformas y las fichas", () => {
    const xml = html("sitemap.xml");
    expect(xml).toContain("<loc>https://sitios.next-ia.cl/plantillas/</loc>");
    for (const p of PLATAFORMAS) expect(xml).toContain(`<loc>https://sitios.next-ia.cl/plantillas/${p.slug}/</loc>`);
    for (const p of plantillas()) expect(xml).toContain(`<loc>https://sitios.next-ia.cl/plantillas/ficha/${p.id}/</loc>`);
    expect((xml.match(/\/plantillas\/ficha\//g) ?? []).length).toBe(48);
  });
  it("los archivos nuevos no inventan colores y fijan área táctil", () => {
    const componentes = [raiz + "src/components/TarjetaPlantilla.astro", raiz + "src/components/FiltroPlataformas.astro"];
    for (const f of componentes) expect(readFileSync(f, "utf8"), f).toMatch(/min-height:\s*44px/);
    expect(readFileSync(raiz + "src/components/TarjetaPlantilla.astro", "utf8")).not.toMatch(/<section/);
    const archivos: string[] = [...componentes];
    const recorrer = (d: string): void => {
      for (const n of readdirSync(d)) {
        const p = join(d, n);
        if (statSync(p).isDirectory()) recorrer(p);
        else if (p.endsWith(".astro")) archivos.push(p);
      }
    };
    recorrer(raiz + "src/pages/plantillas");
    expect(archivos.length).toBeGreaterThanOrEqual(5);
    for (const f of archivos) {
      const t = readFileSync(f, "utf8");
      expect(t, f).not.toMatch(/set:html|innerHTML/);
      expect(t, f).not.toMatch(/(?<!&)#[0-9a-fA-F]{3,8}\b/);
      expect(t, f).not.toMatch(/\b(?:rgba?|hsla?|oklch|oklab|lab|lch|color-mix)\(/);
      expect(t, f).not.toMatch(/\b(?:bg|text|border|ring|outline|fill|stroke|from|via|to|decoration|shadow)-(?:slate|gray|zinc|neutral|stone|red|orange|amber|yellow|lime|green|emerald|teal|cyan|sky|blue|indigo|violet|purple|fuchsia|pink|rose|white|black)(?:-\d{2,3})?\b/);
    }
  });
});
```

**Test (primero), unitario:** bloque agregado al final de `astro-sitios/tests/jsonld.test.ts` (los `import` de
`describe`, `expect`, `it` ya existen; se agregan los de abajo si faltan, junto a los demás `import`):

```ts
import { jsonLdPlantillas } from "../src/lib/jsonld";
import { porRubro } from "../src/lib/plantillas";

describe("jsonLdPlantillas", () => {
  it("arma CollectionPage con ItemList de 48 a partir del origen recibido", () => {
    const [col] = jsonLdPlantillas("https://ejemplo.test") as Array<{ "@type": string; url: string;
      mainEntity: { numberOfItems: number; itemListElement: Array<{ position: number; url: string }> } }>;
    expect(col?.["@type"]).toBe("CollectionPage");
    expect(col?.url).toBe("https://ejemplo.test/plantillas/");
    expect(col?.mainEntity.numberOfItems).toBe(48);
    expect(col?.mainEntity.itemListElement).toHaveLength(48);
    const primero = porRubro()[0]?.plantillas[0]?.id;
    expect(col?.mainEntity.itemListElement[0]).toMatchObject({ position: 1, url: `https://ejemplo.test/plantillas/ficha/${primero}/` });
    expect(JSON.stringify(col)).not.toContain("sitios.next-ia.cl");
  });
  it("su serialización no puede cerrar el script", () => {
    expect(serializarJsonLd(jsonLdPlantillas("https://ejemplo.test"))).not.toContain("<");
  });
});
```

(`serializarJsonLd` ya se importa en ese archivo desde `../src/lib/jsonld`.)

Notas para el test: el `alt` dice «Vista previa de la plantilla …» y no cumple `Vista previa<\/`, así que
`estados()` cuenta solo etiquetas de estado. La regex de colores excluye `&#…;` (entidades numéricas).

**Verificación:**

```
bash $S/verificar.sh sitios-plantillas 2 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- galeria jsonld'
bash $S/verificar.sh sitios-plantillas 2 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example" -print)"'
bash $S/verificar.sh sitios-plantillas 2 '~/bin/carga-segura astro -- env -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-plantillas 2 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-plantillas 2 '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
```

El rojo se corre antes de crear las páginas y `jsonLdPlantillas` (con o sin `dist/` previo, falla). Criterios:
`seo.test.ts`, con la única línea ajustada arriba, queda verde (canónica propia y Open Graph en las 48 fichas y
en las 5 plataformas; sitemap igual a `rutasPublicas()`).

**Verificación en vivo de la UI** (`CLAUDE.md` §2, captura → corregir → captura): con el build hecho,
`~/bin/carga-segura astro -- npm --prefix astro-sitios run preview` y, si el constructor tiene navegador (MCP
`playwright` o `chrome-devtools`), capturas de `/plantillas/`, `/plantillas/odoo/` y
`/plantillas/ficha/cafeteria/` a 360 px y a 1280 px guardadas en `.superpowers/minimax/sitios-plantillas/capturas/`
(no se commitean) y un recorrido con Tab por el filtro y por «Ver plantilla» con foco visible. Si no tiene
navegador, lo escribe en `bloqueo.md` como «verificación en vivo pendiente para el arquitecto»; nunca se da por
cubierta en silencio. Detener el `preview` por su PID al terminar (nunca `pkill -f`).

**Commit:** `git add -- astro-sitios/src/components/TarjetaPlantilla.astro astro-sitios/src/components/FiltroPlataformas.astro astro-sitios/src/pages/plantillas astro-sitios/src/lib/rutas.ts astro-sitios/src/lib/jsonld.ts astro-sitios/tests/galeria.test.ts astro-sitios/tests/seo.test.ts astro-sitios/tests/jsonld.test.ts && git commit --only -- astro-sitios/src/components/TarjetaPlantilla.astro astro-sitios/src/components/FiltroPlataformas.astro astro-sitios/src/pages/plantillas astro-sitios/src/lib/rutas.ts astro-sitios/src/lib/jsonld.ts astro-sitios/tests/galeria.test.ts astro-sitios/tests/seo.test.ts astro-sitios/tests/jsonld.test.ts`

## Tarea 3: 6 miniaturas reales en la sección `#plantillas` del inicio

**Archivos:**

- `astro-sitios/src/pages/index.astro` (solo la sección `id="plantillas"`, que hoy tiene el enlace a
`/plantillas/`): agregar antes de ese enlace las 6 primeras de `plantillas()` con `TarjetaPlantilla`
(`nivel={3}`, `prioridad={false}`, todas `loading="lazy"`) sin cambiar el enlace existente «Ver las 48 plantillas»
(`href="/plantillas/"`). No se toca ninguna otra sección.
- `docs/ESTADO.md`: agregar justo después de la línea que empieza con «- `astro-sitios/`: inicio, 11 servicios»
  (la deja `sitios-catalogo-y-paginas`; si no existe, `bloqueo.md` y agregar la viñeta al final del archivo) la
  viñeta literal
  «- `astro-sitios/`: galería de 48 plantillas (`/plantillas/`, 5 páginas por plataforma, 48 fichas en `/plantillas/ficha/<id>/`) y 6 miniaturas en el inicio; aviso de terceros pendiente de César.»

**Test (primero):** `astro-sitios/tests/inicio-plantillas.test.ts`

```ts
import { describe, expect, it } from "vitest";
import { readFileSync } from "node:fs";
import { plantillas } from "../src/lib/plantillas";

const h = () => readFileSync(new URL("../dist/index.html", import.meta.url), "utf8");
const seccion = (x: string) => x.match(/<section[^>]*id="plantillas"[^>]*>[\s\S]*?<\/section>/)?.[0] ?? "";

describe("plantillas en el inicio", () => {
  it("muestra las 6 primeras con miniatura real y enlace a las 48", () => {
    const s = seccion(h());
    expect(s).not.toBe("");
    const ids = [...s.matchAll(/href="\/plantillas\/ficha\/([a-z0-9-]+)\/"/g)].map((m) => m[1] ?? "");
    expect(ids).toEqual(plantillas().slice(0, 6).map((p) => p.id));
    for (const p of plantillas().slice(0, 6)) expect(s).toContain(`src="/${p.miniatura}"`);
    expect((s.match(/loading="lazy"/g) ?? []).length).toBe(6);
    expect(s).not.toMatch(/loading="eager"/);
    expect(s).toMatch(/<a\b[^>]*href="\/plantillas\/"[^>]*>\s*Ver las 48 plantillas\s*<\/a>/);
  });
  it("ESTADO.md registra la galería", () => {
    const e = readFileSync(new URL("../../docs/ESTADO.md", import.meta.url), "utf8");
    expect(e.indexOf("inicio, 11 servicios")).toBeGreaterThan(-1);
    expect(e.indexOf("galería de 48 plantillas")).toBeGreaterThan(e.indexOf("inicio, 11 servicios"));
  });
});
```

Si la sección `#plantillas` de `sitios-catalogo-y-paginas` no es un `<section id="plantillas">`, escribir
`bloqueo.md` con el markup real y parar esta tarea (no reescribir el inicio).

**Verificación:**

```
bash $S/verificar.sh sitios-plantillas 3 --rojo '~/bin/carga-segura vitest -- npm --prefix astro-sitios test -- inicio-plantillas'
bash $S/verificar.sh sitios-plantillas 3 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example" -print)"'
bash $S/verificar.sh sitios-plantillas 3 '~/bin/carga-segura astro -- env -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-plantillas 3 '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
```

Criterio: `paginas.test.ts` del plan anterior sigue verde.

**Commit:** `git add -- astro-sitios/src/pages/index.astro astro-sitios/tests/inicio-plantillas.test.ts docs/ESTADO.md && git commit --only -- astro-sitios/src/pages/index.astro astro-sitios/tests/inicio-plantillas.test.ts docs/ESTADO.md`

## Verificación final

```
bash $S/verificar.sh sitios-plantillas final 'test -z "$(find astro-sitios -maxdepth 1 -name ".env*" ! -name ".env.example" -print)"'
bash $S/verificar.sh sitios-plantillas final '~/bin/carga-segura astro -- env -u PUBLIC_WHATSAPP_NUMERO -u PUBLIC_TELEGRAM_USUARIO -u PUBLIC_PRECIOS_APROBADOS npm --prefix astro-sitios run build'
bash $S/verificar.sh sitios-plantillas final '~/bin/carga-segura vitest -- npm --prefix astro-sitios run test:dist'
bash $S/verificar.sh sitios-plantillas final '~/bin/carga-segura vitest -- npm --prefix astro-sitios test'
bash $S/verificar.sh sitios-plantillas final '~/bin/carga-segura tsc -- npm --prefix astro-sitios run typecheck'
bash $S/verificar.sh sitios-plantillas final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-plantillas/base.txt) && test -n "$B" && test -z "$(git diff --name-only "$B"..HEAD -- astro-front)"'
bash $S/verificar.sh sitios-plantillas final 'red-team-fuzzer .'
bash $S/verificar.sh sitios-plantillas final 'universal-pattern-detector --with-semgrep .'
```

La verificación en vivo de la UI se hace al cierre de la Tarea 2 (ver allí).

## Respuesta a la crítica

- Ronda 1, objeción 14: `/cotizar/` es de `sitios-cotizador` y no conoce plantillas; la ficha enlaza «Cotizar» a
  `/#contacto`.
- Ronda 4: aceptadas las 8 objeciones (demo sin consumidor declarada como deuda, `/cotizar/` atribuido a
  `sitios-cotizador`, `git add` previo en los commits, regex de enlaces sin orden de atributos, rutas filtradas
  por prefijo, verificación en vivo con dueño, `h2` fuera del `summary`, `normalizar` probado).
- Ronda 2, objeción 8: aceptada. `THIRD-PARTY-NOTICES.md` no se publica; queda solo la frase de su línea 3
  junto a la de `design.md:610`.
- Ronda 2, objeción 9: se sigue la spec salvo la ruta de la ficha, registrada en «Desviaciones de la spec».

## Fuera de alcance

- Publicar las plantillas (cambiar `estado`), editar sus fotos, regenerar miniaturas o redactar `titular`.
- `[PENDIENTE CÉSAR]` texto público del aviso de terceros (licencias de fotos y fuentes) y procedencia de las
  fotos de cada miniatura (Ley 17.336); hasta entonces no se publica `THIRD-PARTY-NOTICES.md`. **Bloqueante de
  despliegue:** la rama no se publica en producción hasta que César resuelva procedencia y licencia de las fotos
  de las 48 miniaturas; el informe de cierre lo dice explícitamente.
- Filtros con JavaScript (rubro + plataforma combinados) o búsqueda; demo funcionando (sin dueño, ver arriba).
- `[PENDIENTE CÉSAR]` flujo de demo sin dueño (ver Diagnóstico): nadie lee `?plantilla=`. Quien lo asuma debe
  validarlo con `plantillaPorId` en el cliente y con `in:` contra la lista de ids en el backend, y nunca
  insertarlo con `innerHTML` ni `set:html`. **Bloquea el despliegue**; el informe de cierre lo dice.
- Crear `/cotizar/` (plan `sitios-cotizador`).
- `filament-admin`, `astro-front/`, y de `docs/` todo salvo `docs/ESTADO.md` (Tarea 3).

## Sellado forzado (César, 10-dic)

Quinta ronda de sellado agotada. Las 8 objeciones de la ronda 5 se aplicaron en este cuerpo sin nueva crítica:
línea real de `seo.test.ts` (con las rutas legales), `/cotizar/` atribuido a `sitios-cotizador` (Tarea 6), builds
sin `PUBLIC_*` y sin `.env*`, ubicación exacta en `docs/ESTADO.md`, cifras del índice derivadas de los datos,
`normalizar` valida `id` y `miniatura`, y typecheck en las Tareas 1 y 2. Queda abierta, sin resolver en este plan
por no ser suya: el flujo de demo sin dueño entre `sitios-contacto-seguro` y `sitios-cotizador` (`[PENDIENTE
CÉSAR]`, bloquea el despliegue, no la construcción).

PLAN_LISTO
