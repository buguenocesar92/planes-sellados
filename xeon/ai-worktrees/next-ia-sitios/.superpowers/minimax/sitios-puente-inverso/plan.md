# Plan sitios-puente-inverso: llamado desde la landing de Next-IA hacia Next-IA Sitios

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

- Spec §19 (`docs/superpowers/specs/2026-12-10-next-ia-sitios-design.md:751-753`): «Puente Next-IA → Sitios:
  plan aparte `sitios-puente-inverso`, sobre `astro-front/`, que solo se construye cuando la sesión dueña de
  `astro-front` haya commiteado». El texto del llamado viene del encargo de César, literal: «¿Necesitas primero
  el sitio? Next-IA Sitios lo hace en días». El destino es `https://sitios.next-ia.cl/` (spec, encabezado).
- `astro-front/src/pages/index.astro:22-68`: la landing termina con la sección `#comparativa` (líneas 42-65) y
  `<CuposFundadores />` (línea 67). El llamado va entre las dos: después de comparar, antes de pedir el cupo, para
  quien todavía no tiene sitio.
- Patrones a copiar (Hefesto UI, sin tokens ni primitivas nuevas): la sección de `index.astro:42-43`
  (`relative border-b border-hf-border bg-hf-bg`, contenedor `mx-auto w-full max-w-6xl px-4 … sm:px-6`) y el
  botón secundario de `astro-front/src/components/Hero.astro:129` (`inline-flex min-h-[52px] items-center
  justify-center gap-2 rounded-[var(--hf-radius)] border border-hf-border-3 bg-hf-surface px-7 text-[15px]
  font-semibold text-hf-text transition-colors duration-[var(--hf-dur)] hover:border-hf-accent
  hover:bg-hf-surface-2`). El foco visible ya lo da `astro-front/src/styles/global.css:289`
  (`:focus-visible { outline: 3px solid var(--hf-focus) }`).
- Pruebas de `astro-front`: `vitest.config.ts` incluye `tests/**/*.test.ts` (entorno node); `package.json` trae
  `build` = `astro check && astro build`, `test` = `vitest run` y `typecheck` = `tsc --noEmit -p tsconfig.typecheck.json`
  (incluye `tests/**/*.ts`). Este worktree no tiene `astro-front/node_modules`; se instala con `npm ci` (usa el
  `package-lock.json` versionado, sin agregar paquetes).
- **Estado de las copias de trabajo (10-dic).** En este worktree, `git status --porcelain -- astro-front` está
  vacío. La copia dueña (`/home/cesar/Dev/personal/next-ia`, rama `feature/minimax-landing-visual`) tiene
  cambios sin commitear en `astro-front`: renombres de `public/brand` a `docs/marca`, `package.json` y tests
  nuevos. `src/pages/index.astro` no está entre ellos y es idéntico en las dos ramas. Por la spec §19, el plan
  **no se construye** mientras la copia dueña no haya commiteado (precondición de la Tarea 1).

## Precisiones a las reglas comunes

Prevalecen sobre el preámbulo común:

1. **`astro-front/` sí se toca, solo en tres archivos.** La regla común prohíbe editar `astro-front/`. En este
   plan se permite tocar exactamente `astro-front/src/components/PuenteSitios.astro` (nuevo),
   `astro-front/src/pages/index.astro` (dos líneas: el `import` y `<PuenteSitios />`) y
   `astro-front/tests/puenteSitios.test.ts` (nuevo). La comprobación final de `astro-front` cambia: el diff contra
   la base debe ser **exactamente** esos tres archivos, nada más.
2. **Precondición dura.** Antes de escribir nada se comprueba que (a) `git status --porcelain -- astro-front` esté
   vacío en este worktree y (b) también en `/home/cesar/Dev/personal/next-ia` (copia dueña, solo lectura). Si
   alguna falla, se escribe `.superpowers/minimax/sitios-puente-inverso/bloqueo.md` con la salida de los dos
   comandos y se para, sin tocar nada.
3. **Marca.** «Next-IA Sitios» es el nombre del producto hermano; este plan no agrega menciones de Hefesto.
4. **Commits.** Una línea `**Commit:**` con las rutas exactas.
5. **Instalación de `astro-front`.** Se permite `npm ci` en `astro-front` (la regla común solo lo nombra para
   `astro-sitios`), fuera de `verificar.sh` y sin cambiar `astro-front/package-lock.json`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: es un componente estático de presentación, con un
  texto y un enlace, sin variantes ni lógica.

## Tarea 1: componente `PuenteSitios` en la landing de Next-IA

**Precondición (antes del rojo), fuera de `verificar.sh`** (si falla no debe quedar en `verificacion.txt` como una
verificación rota de la Tarea 1, que además solo admite anexar). Se corren estos comandos directos, desde la raíz
del worktree:

```
test "$(git rev-parse --git-common-dir)" = "$(git -C /home/cesar/Dev/personal/next-ia rev-parse --path-format=absolute --git-common-dir)" || test "$(realpath "$(git rev-parse --git-common-dir)")" = "$(realpath /home/cesar/Dev/personal/next-ia/.git)"
test -z "$(git status --porcelain -- astro-front)"
test -z "$(git -C /home/cesar/Dev/personal/next-ia status --porcelain -- astro-front)"
test -z "$(git diff feature/next-ia-sitios feature/minimax-landing-visual -- astro-front/src/pages/index.astro)"
```

El primero confirma que las dos copias comparten repositorio (hoy sí: el worktree apunta a
`/home/cesar/Dev/personal/next-ia/.git`); el último, que `index.astro` sigue idéntico en las dos ramas en el momento
de construir (estar limpia no trae los commits de la copia dueña a esta rama). Si cualquiera sale distinto de 0:
`bloqueo.md` con la salida de los cuatro y **parar** sin tocar nada (no es un fallo del plan: la sesión dueña
todavía no commitea o cambió la página).

Si `astro-front/node_modules` no existe, **fuera de `verificar.sh`** (para no dejar un registro verde de la Tarea 1
antes del rojo): `~/bin/carga-segura npm -- npm --prefix astro-front ci`, y luego
`git diff --quiet -- astro-front/package-lock.json` (debe salir 0).

**Archivos:**

- `astro-front/src/components/PuenteSitios.astro` (nuevo), sin props ni script:

```astro
<section id="puente-sitios" aria-labelledby="puente-sitios-titulo" class="relative border-b border-hf-border bg-hf-bg">
  <div class="mx-auto flex w-full max-w-6xl flex-col items-start gap-5 px-4 py-14 sm:flex-row sm:items-center sm:justify-between sm:px-6">
    <h2 id="puente-sitios-titulo" class="text-[clamp(1.15rem,2.6vw,1.45rem)] leading-snug font-bold text-hf-text" data-reveal>
      ¿Necesitas primero el sitio? Next-IA Sitios lo hace en días.
    </h2>
    <a
      href="https://sitios.next-ia.cl/"
      class="inline-flex min-h-[52px] items-center justify-center gap-2 rounded-[var(--hf-radius)] border border-hf-border-3 bg-hf-surface px-7 text-[15px] font-semibold text-hf-text no-underline transition-colors duration-[var(--hf-dur)] hover:border-hf-accent hover:bg-hf-surface-2"
      data-reveal
    >
      Ir a Next-IA Sitios
    </a>
  </div>
</section>
```

  (Enlace normal en la misma pestaña, sin `target` ni `rel` extra: es un sitio propio. El texto del enlace dice
  a dónde va.)
- `astro-front/src/pages/index.astro`: exactamente dos líneas nuevas, sin líneas en blanco extra:
  `import PuenteSitios from "../components/PuenteSitios.astro";` (sin sangría) como línea nueva justo después de
  `index.astro:12` (`import CuposFundadores …`), y `  <PuenteSitios />` (**dos espacios** de sangría) como línea
  nueva entre `index.astro:66` (la línea en blanco tras `</section>`) y `:67` (`<CuposFundadores />`). Nada más
  cambia (la verificación final exige `2\t0` en el `numstat` y esas dos líneas exactas).

**Test (primero):** `astro-front/tests/puenteSitios.test.ts` (lee **solo fuentes**, como el resto de
`astro-front/tests/`: ningún test de la suite depende de un build previo, y este tampoco)

```ts
import { describe, expect, it } from "vitest";
import { readFileSync } from "node:fs";

const leer = (ruta: string): string => readFileSync(new URL(ruta, import.meta.url), "utf8");

describe("puente de Next-IA hacia Next-IA Sitios", () => {
  it("el componente trae el título, el texto exacto y el enlace a Sitios", () => {
    const fuente = leer("../src/components/PuenteSitios.astro");
    expect(fuente).toMatch(/<section id="puente-sitios" aria-labelledby="puente-sitios-titulo"/);
    expect(fuente).toMatch(/<h2 id="puente-sitios-titulo"/);
    expect(fuente).toContain("¿Necesitas primero el sitio? Next-IA Sitios lo hace en días.");
    expect(fuente).toMatch(/<a[^>]*href="https:\/\/sitios\.next-ia\.cl\/"[^>]*>\s*Ir a Next-IA Sitios\s*<\/a>/);
    expect(fuente).not.toContain("target=");
  });
  it("va en index.astro después de la comparativa y antes de los cupos, una sola vez", () => {
    const pagina = leer("../src/pages/index.astro");
    expect(pagina).toContain('import PuenteSitios from "../components/PuenteSitios.astro";');
    const comparativa = pagina.indexOf('<section id="comparativa"');
    const puente = pagina.indexOf("<PuenteSitios />");
    const cupos = pagina.indexOf("<CuposFundadores />");
    expect(comparativa).toBeGreaterThan(-1);
    const cierre = pagina.indexOf("</section>", comparativa);
    expect(cierre).toBeGreaterThan(comparativa);
    expect(puente).toBeGreaterThan(cierre); // fuera de la sección #comparativa, no dentro
    expect(cupos).toBeGreaterThan(puente);
    expect(pagina.split("<PuenteSitios />").length).toBe(2);
  });
  it("usa solo tokens de Hefesto UI, sin colores sueltos", () => {
    const fuente = leer("../src/components/PuenteSitios.astro");
    expect(fuente).not.toMatch(/#[0-9a-fA-F]{3,8}\b/);
    expect(fuente).not.toMatch(/\b(?:bg|text|border)-(?:red|blue|green|orange|cyan|gray|slate|zinc|neutral|white|black)\b/);
    expect(fuente).not.toMatch(/<script|style=/);
    expect(fuente).not.toContain("Hefesto");
  });
});
```

Si `index.astro` no abre la comparativa con `<section id="comparativa"` (hoy `index.astro:42`), el constructor
ajusta solo esa cadena del test a la apertura real y lo anota en el commit; no toca la página para que calce.

**Verificación:**

```
# 1) test escrito, SIN el componente ni el cambio en index.astro: rojo (no necesita build)
bash $S/verificar.sh sitios-puente-inverso 1 --rojo 'o=$(~/bin/carga-segura vitest -- npm --prefix astro-front test -- puenteSitios 2>&1); printf "%s\n" "$o"; printf "%s" "$o" | grep -qE "Tests +3 failed \(3\)" && exit 1; exit 0'
# 2) componente e index.astro: build, HTML publicado (fuera de Vitest) y verde
bash $S/verificar.sh sitios-puente-inverso 1 '~/bin/carga-segura astro -- npm --prefix astro-front run build'
bash $S/verificar.sh sitios-puente-inverso 1 'H=astro-front/dist/index.html && test "$(grep -o "id=\"puente-sitios\"" $H | wc -l)" -eq 1 && c=$(grep -bo "id=\"comparativa\"" $H | head -n1 | cut -d: -f1) && p=$(grep -bo "id=\"puente-sitios\"" $H | head -n1 | cut -d: -f1) && u=$(grep -bo "id=\"cupos\"" $H | head -n1 | cut -d: -f1) && test -n "$c" && test -n "$u" && test "$c" -lt "$p" && test "$p" -lt "$u" && f=$(grep -bo "</section>" $H | cut -d: -f1 | awk -v c="$c" "\$1>c{print;exit}") && test -n "$f" && test "$f" -lt "$p" && h=$(grep -boF "href=\"https://sitios.next-ia.cl/\"" $H | head -n1 | cut -d: -f1) && test -n "$h" && test "$p" -lt "$h" && test "$h" -lt "$u"'
bash $S/verificar.sh sitios-puente-inverso 1 '~/bin/carga-segura vitest -- npm --prefix astro-front test -- puenteSitios'
bash $S/verificar.sh sitios-puente-inverso 1 '~/bin/carga-segura tsc -- npm --prefix astro-front run typecheck'
```

Rojo (solo se registra como rojo si la salida dice exactamente `Tests  3 failed (3)`; un fallo de npm, de
`node_modules` o de `carga-segura` sale 0 y no cuenta): los 3 tests fallan (`PuenteSitios.astro` no existe e `index.astro` no tiene el import ni `<PuenteSitios />`).
El comando del HTML publicado comprueba, después del build, que `dist/index.html` trae `#puente-sitios` una sola vez,
entre `#comparativa` y `#cupos`, y el enlace a Sitios. Verde: build en 0, `3 passed` y
typecheck sin errores.

**Revisión en vivo (UI, después del verde):** lanzar el preview **en segundo plano y sin `carga-segura`**
(no es carga pesada, y `carga-segura` lo deja en un scope de systemd que sobrevive al `kill` del envoltorio):
`astro-front/node_modules/.bin/astro preview --root astro-front --port 4330 & P=$!`; antes de navegar,
`for i in $(seq 30); do curl -sf -o /dev/null http://localhost:4330/ && break; sleep 1; done`; al terminar,
`kill "$P"` (nunca `pkill -f`) y comprobar que el puerto quedó libre con `! ss -ltn 'sport = :4330' | grep -q LISTEN`. Capturar con el MCP `chrome-devtools` (no se agregan
paquetes: `playwright` no está en `package.json`), navegando a `http://localhost:4330/#puente-sitios`, haciendo
scroll hasta la sección y esperando 1 s (los `[data-reveal]` parten con `opacity:0`), en 1280×800 y 390×844, en
`.superpowers/minimax/sitios-puente-inverso/capturas/` (no se commitean). En `capturas/notas.md` se guarda la salida
**real** de `evaluate_script` de `chrome-devtools` con: `getBoundingClientRect().height` del enlace
`#puente-sitios a` (≥ 44); `getComputedStyle(a).outlineStyle` y `outlineWidth` (`solid` y `3px`) con el foco puesto **con `press_key` `Tab`
de `chrome-devtools`** (nunca `a.focus()`), partiendo de `http://localhost:4330/#puente-sitios`, y comprobando con
`document.activeElement` que es el enlace `#puente-sitios a` (si no, se repite `Tab` hasta llegar y se anota cuántas
veces hizo falta); y `getComputedStyle(h2).color` con `getComputedStyle(section).backgroundColor` más el cálculo del contraste
(≥ 4,5:1). Además, con el foco ya puesto por `Tab`, en 1280×800 y en 390×844, la salida de
`a.getBoundingClientRect().top >= document.querySelector('header').getBoundingClientRect().bottom` (debe dar `true`:
la cabecera `sticky` de `Encabezado.astro:15` no tapa el foco, WCAG 2.4.11). El borde (`--hf-border-3`, 3,79:1) ya
está documentado en `global.css:44`. Si `chrome-devtools` no está disponible: `bloqueo.md` y se sigue.

**Commit:** `git add -- astro-front/src/components/PuenteSitios.astro astro-front/tests/puenteSitios.test.ts` y
`git commit --only -m "feat(front): puente desde la landing hacia Next-IA Sitios" -- astro-front/src/components/PuenteSitios.astro astro-front/src/pages/index.astro astro-front/tests/puenteSitios.test.ts`
(`--only` falla con archivos que git aún no conoce: por eso el `add` acotado primero).

## Verificación final

```
bash $S/verificar.sh sitios-puente-inverso final '~/bin/carga-segura astro -- npm --prefix astro-front run build'
bash $S/verificar.sh sitios-puente-inverso final 'H=astro-front/dist/index.html && test "$(grep -o "id=\"puente-sitios\"" $H | wc -l)" -eq 1 && c=$(grep -bo "id=\"comparativa\"" $H | head -n1 | cut -d: -f1) && p=$(grep -bo "id=\"puente-sitios\"" $H | head -n1 | cut -d: -f1) && u=$(grep -bo "id=\"cupos\"" $H | head -n1 | cut -d: -f1) && test -n "$c" && test -n "$u" && test "$c" -lt "$p" && test "$p" -lt "$u" && f=$(grep -bo "</section>" $H | cut -d: -f1 | awk -v c="$c" "\$1>c{print;exit}") && test -n "$f" && test "$f" -lt "$p" && h=$(grep -boF "href=\"https://sitios.next-ia.cl/\"" $H | head -n1 | cut -d: -f1) && test -n "$h" && test "$p" -lt "$h" && test "$h" -lt "$u"'
bash $S/verificar.sh sitios-puente-inverso final '~/bin/carga-segura vitest -- npm --prefix astro-front test'   # solo si `command -v ffprobe` (comprobado antes, fuera de verificar.sh)
bash $S/verificar.sh sitios-puente-inverso final '~/bin/carga-segura vitest -- npm --prefix astro-front test -- --exclude tests/contratoVisual.test.ts'   # en su lugar, si NO hay ffprobe
bash $S/verificar.sh sitios-puente-inverso final '~/bin/carga-segura tsc -- npm --prefix astro-front run typecheck'
bash $S/verificar.sh sitios-puente-inverso final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-puente-inverso/base.txt) && test -n "$B" && test "$(git diff --name-only "$B"..HEAD -- astro-front | sort | tr "\n" " ")" = "astro-front/src/components/PuenteSitios.astro astro-front/src/pages/index.astro astro-front/tests/puenteSitios.test.ts "'
bash $S/verificar.sh sitios-puente-inverso final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-puente-inverso/base.txt) && test "$(git diff --numstat "$B"..HEAD -- astro-front/src/pages/index.astro)" = "$(printf "2\t0\tastro-front/src/pages/index.astro")"'
bash $S/verificar.sh sitios-puente-inverso final 'B=$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-puente-inverso/base.txt) && test "$(git diff "$B"..HEAD -- astro-front/src/pages/index.astro | grep "^+[^+]" | LC_ALL=C sort | tr "\n" "|")" = "+  <PuenteSitios />|+import PuenteSitios from \"../components/PuenteSitios.astro\";|"'
bash $S/verificar.sh sitios-puente-inverso final 'git diff --quiet -- astro-front/package-lock.json'
bash $S/verificar.sh sitios-puente-inverso final 'red-team-fuzzer --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-puente-inverso/base.txt)" .'
bash $S/verificar.sh sitios-puente-inverso final 'universal-pattern-detector --with-semgrep --base "$(cat /home/cesar/.local/state/minimax-arquitecto/next-ia-sitios-8829a72ff4a8/sitios-puente-inverso/base.txt)" .'
```

Antes de la suite, fuera de `verificar.sh`: `command -v ffprobe`. Si existe, se corre la suite completa; si no,
la variante que excluye `tests/contratoVisual.test.ts` (ese archivo ejecuta `ffprobe`, ajeno a este plan) y se
anota en `bloqueo.md` que se excluyó y por qué. La suite que se corra debe quedar en verde. Si un test que este plan no toca falla, se registra en
`bloqueo.md` con su nombre y salida, sin modificarlo (es de la sesión dueña).

## Respuesta a la crítica

Ronda 1 (opus, 9 objeciones):
- 1: (reemplazado por la Ronda 2, punto 1: el test lee solo fuentes y el rojo **no** construye `dist/`).
- 2: la verificación final exige `2\t0` en el `numstat` de `index.astro` y exactamente las dos líneas agregadas.
- 3: la precondición confirma el repositorio común y que `index.astro` sigue idéntico en las dos ramas.
- 4: el llamado es un `<h2>`; el test lo exige.
- 5: preview en segundo plano con PID y `kill`, captura con `chrome-devtools`, scroll y espera de 1 s.
- 6: **no se acepta**: `red-team-fuzzer` y `universal-pattern-detector` están en `/usr/local/bin` y su `--help`
  documenta `--base` (lo comprobé el 10-dic; los otros planes sellados de Sitios usan la misma forma).
- 7: prerrequisito de merge (`sitios.next-ia.cl` en 200) en Fuera de alcance.
- 8: el test 1 exige que `#cupos` exista después del puente antes de recortar.
- 9: la precondición corre fuera de `verificar.sh`.

Ronda 2 (opus, 3 objeciones). Se aceptaron todas:
- 1: `puenteSitios.test.ts` lee solo fuentes (no rompe `npm test` de la sesión dueña en una copia sin build); el
  HTML publicado se comprueba con un comando de shell después del build, también en la verificación final.
- 2: descripción exacta del rojo.
- 3: `notas.md` guarda mediciones reales de `evaluate_script` (alto, contorno de foco, contraste).

Ronda 3 (opus, 5 objeciones menores). Se aceptaron todas:
- 1: el test y el comando del HTML exigen que el puente quede después del cierre de `#comparativa`.
- 2: posición y sangría exactas de las dos líneas de `index.astro`.
- 3: el punto viejo de la Ronda 1 queda marcado como reemplazado.
- 4: la suite final excluye `contratoVisual.test.ts` solo si no hay `ffprobe`, con nota en `bloqueo.md`.
- 5: foco con `press_key` `Tab` y comprobación de `document.activeElement`.

Ronda 4 (opus, 5 objeciones). Se aceptaron todas:
- 1: el preview corre sin `carga-segura`, con espera del puerto, `kill "$P"` y comprobación de puerto libre.
- 2: el rojo solo cuenta si fallan exactamente los 3 tests del archivo.
- 3: medición de que la cabecera fija no tapa el foco (WCAG 2.4.11).
- 4: `npm ci` fuera de `verificar.sh`, permitido en las precisiones, con el lockfile sin cambios.
- 5: el enlace se busca con `grep -F` y anclado entre `#puente-sitios` y `#cupos`.

## Fuera de alcance

- Cualquier otro archivo de `astro-front/` (encabezado, pie, otras secciones, `public/`, paquetes, tests ajenos).
- Medición de clics del puente; textos distintos al del encargo; el puente Sitios → Next-IA (lo hace
  `sitios-catalogo-y-paginas`, Tarea 5).
- **Prerrequisito de merge (no de este plan):** el merge de este commit a `main` queda condicionado a que
  `https://sitios.next-ia.cl/` responda 200 en producción (comprobar con `curl -sI` en el momento del merge); si no,
  la landing comercial publicaría un enlace muerto.
- Commits, merges o cambios en la copia dueña `/home/cesar/Dev/personal/next-ia`; push, PR y merge.

PLAN_LISTO
