# Plan: el sitio público no expone rutas locales, hosts ni topología; README de vitrina y licencia

Repo `portafolio` (público, Astro 7 + React 19), rama `bugfix/limpia-rutas-y-topologia` desde `origin/main` (d5b123c).
Origen: auditoría del 1-dic-2026 y decisión de César de dejar el repo público. Solo cambia texto y una guarda.

## Diagnóstico

- `docs/HANDOFF-MAESTRO-ECOSISTEMA.md` (541 líneas): documento interno de traspaso. Expone rutas locales
  (`/home/cesar/Dev/personal/...`, líneas 29-31 y 42), el nombre de host de la estación (`xeon`, líneas 27, 526-531),
  la ruta de los hooks locales (línea 538) y la relación entre proyectos de Cloudflare Pages, repos y dominios. No es
  contenido del sitio. Ya hay copia fuera del repo (`~/Dev/reports/personal/portafolio-docs-internos/`).
- `src/i18n/ui.ts:90-107` (es) y `:166-183` (en): la capa `compute` describe la topología real («Estación Dual-Xeon …
  conectada vía malla cifrada (Tailscale)», métricas `CPU: Dual-Xeon`, `MESH: Tailscale`).
- `src/content/cases/aislamiento-docker-rootless.md:8`: la etiqueta `Tailscale` en `stack` nombra la herramienta de
  red privada del entorno.
- `README.md`: es la plantilla de Astro sin tocar («Astro Starter Kit: Minimal»); el repo es la vitrina pública y no
  dice qué es ni de quién.
- No hay archivo de licencia en el repo.
- `scripts/check-dossier.mjs`: es la guarda de contenido que corre el CI (`.github/workflows/quality.yml:26-27`); no
  vigila rutas, hosts ni topología, así que nada impide que vuelvan. Además `quality.yml:3-8` filtra `pull_request`
  por `paths` (solo `src/**`, `scripts/**`, `package*.json` y el propio workflow): un PR que solo toque `docs/` o
  `README.md` ni siquiera corre la guarda.
- `.superpowers/` no está ignorado en este repo: el árbol nunca queda «limpio» con `git status --porcelain` a secas.
  No se agrega a `.gitignore` (no se nombra el arnés en el repo público); la comprobación lo excluye por pathspec.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: son textos y una aserción más en un script de guarda existente.

## Tarea 1 — Guarda contra rutas, hosts y topología, y limpieza del árbol

Archivos: `scripts/check-dossier.mjs` (agregar la guarda), `docs/HANDOFF-MAESTRO-ECOSISTEMA.md` (borrar con `git rm`),
`src/i18n/ui.ts`, `src/content/cases/aislamiento-docker-rootless.md`, `.github/workflows/quality.yml`.

1. En `scripts/check-dossier.mjs`: agregar a los imports `import {execFileSync} from 'node:child_process';`,
   `import {existsSync} from 'node:fs';` (o sumar `existsSync` al import de `node:fs` existente),
   `import {fileURLToPath} from 'node:url';` y `import {join} from 'node:path';`. ANTES del `console.log` final,
   agregar exactamente este bloque. Los patrones son genéricos de higiene de un repo público: no nombrar en el repo
   el host, la carpeta de trabajo ni la red concreta del autor (ni en el código, ni en comentarios, ni en mensajes).

```js
// Higiene de repo público: sin rutas absolutas de usuario, direcciones privadas ni nombres de redes internas.
const raiz = fileURLToPath(new URL('..', import.meta.url));
const binario = /\.(ico|png|jpe?g|webp|avif|gif|woff2?|ttf|otf|eot|pdf|zip|gz)$/i;
const revisados = execFileSync('git', ['ls-files', '-z', '--cached', '--others', '--exclude-standard'], {cwd: raiz, encoding: 'utf8'})
  .split('\0')
  .filter(f => f && !binario.test(f))
  .filter(f => !f.startsWith('.superpowers/') && !f.startsWith('node_modules/') && !f.startsWith('dist/'))
  .filter(f => f !== 'package-lock.json' && f !== 'scripts/check-dossier.mjs')
  .filter(f => existsSync(join(raiz, f)));
const vetados = [
  /\/home\/[a-z]/i,
  /\/Users\/[a-z]/i,
  /(^|[\s"'`(])~\/[A-Za-z.]/m,
  /\/tmp\/ai-worktrees\b/i,
  /\b(tailscale|zerotier|headscale|ngrok)\b/i,
  /\.ts\.net\b/i,
  /\b100\.(6[4-9]|[7-9]\d|1[01]\d|12[0-7])\.\d{1,3}\.\d{1,3}\b/,
  /\b192\.168\.\d{1,3}\.\d{1,3}\b/,
  /\b10\.\d{1,3}\.\d{1,3}\.\d{1,3}\b/,
  /\b172\.(1[6-9]|2\d|3[01])\.\d{1,3}\.\d{1,3}\b/,
];
const fugas = [];
for (const f of revisados) {
  const texto = readFileSync(join(raiz, f), 'utf8');
  for (const re of vetados) {
    const m = texto.match(re);
    if (m) fugas.push(`${f}: ${re} → «${m[0].trim()}»`);
  }
}
assert.deepEqual(fugas, [], 'Repo público: sin rutas de usuario, direcciones privadas ni redes internas.\n' + fugas.join('\n'));
```

   Además, el nombre propio del equipo de trabajo del autor (el que aparece hoy en `docs/HANDOFF-MAESTRO-ECOSISTEMA.md`
   y en `src/i18n/ui.ts`) debe desaparecer del árbol aunque la guarda no lo nombre: comprobarlo con
   `git grep -n -i -c xeon -- . ':!package-lock.json'`, que debe salir 1 (sin coincidencias).

2. `git rm docs/HANDOFF-MAESTRO-ECOSISTEMA.md`. Si algún otro archivo lo enlaza, quitar el enlace.
3. `src/i18n/ui.ts`, capa `compute`, en los dos idiomas (mismo significado, sin datos de hardware ni de red):
   - es `summary`: `'Estación de trabajo propia con Linux, runners dedicados de GitHub Actions y procesos permanentes de vigilancia de CVEs e ingesta open source.'`
   - es `details`: `['Runners self-hosted de GitHub Actions dedicados', 'Administración solo por red privada cifrada', 'Procesos 24/7: vigilancia de CVEs e ingesta open source']`
   - es `metrics`: `[{ k: 'OS', v: 'Linux' }, { k: 'CI', v: 'Self-hosted' }, { k: 'CVE', v: '24/7' }]`
   - en `summary`: `'Own Linux workstation running dedicated GitHub Actions runners and always-on processes for CVE watch and open-source ingestion.'`
   - en `details`: `['Dedicated self-hosted GitHub Actions runners', 'Administration only over an encrypted private network', '24/7 processes: CVE watch and open-source ingestion']`
   - en `metrics`: `[{ k: 'OS', v: 'Linux' }, { k: 'CI', v: 'Self-hosted' }, { k: 'CVE', v: '24/7' }]`
   No tocar `id`, `tag`, `title`, `accent` ni las otras capas.
4. `.github/workflows/quality.yml`: quitar el bloque `paths:` de `pull_request` (líneas 4-8), dejando
   `pull_request:` sin filtro, para que la guarda corra en todo PR. No tocar nada más del workflow.
5. `src/content/cases/aislamiento-docker-rootless.md:8`: reemplazar la etiqueta `Tailscale` por `VPN`. Si el cuerpo del
   caso nombra Tailscale, reemplazarlo por «red privada cifrada» sin cambiar el sentido.
6. Si la guarda encuentra otra coincidencia que no está en este diagnóstico, corregirla con el mismo criterio (texto
   genérico, mismo sentido) y listarla en `.superpowers/minimax/limpia-rutas-y-topologia/reporte.md`. No se agrega ninguna excepción a la guarda.

Verificación (rojo antes de limpiar, con la guarda ya escrita; verde después):
```
node scripts/check-dossier.mjs
```
Esperado: salida 0 y el mensaje «Engineering dossier: content, privacy and progressive UX guards passed.». Y
`git grep -n -i -c xeon -- . ':!package-lock.json'` con salida 1.

Commit: `fix(privacidad): el sitio público no nombra rutas locales, hosts ni la topología de la red propia`

## Tarea 2 — README de vitrina y licencia

Archivos: `README.md` (reescribir), `LICENSE` (crear).

1. `README.md` en español, con un resumen en inglés al final. Contenido, en este orden:
   - Título: «César Bugueño — portafolio» y una línea: qué es (sitio personal de ingeniería de software y DevSecOps)
     con enlace a `https://cesarbugueno.dev`.
   - «Qué muestra»: casos de recuperación de plataformas, seguridad defensiva y automatización; tomar frases solo de
     `heroCopy` y `projects` de `src/data/dossier.ts` (nunca de `experience`: nombra empleadores). No inventar logros
     ni cifras.
   - «Stack»: Astro 7 (salida estática), React 19 (`@astrojs/react`), Tailwind 4, animaciones progresivas con GSAP que
     respetan `prefers-reduced-motion`, y contenido desde Markdown local (`src/content/cases/`) o, en el build, desde
     la API REST de un CMS propio (`FILAMENT_API_URL`). Solo dependencias que estén en `package.json`.
   - «Privacidad»: el sitio no publica registros ni datos de sistemas de terceros; los casos usan datos de
     demostración; la guarda `scripts/check-dossier.mjs` impide rutas, hosts y topología en el repo.
   - «Desarrollo»: `npm ci`, `npm run dev`, `npm run build`, `node scripts/check-dossier.mjs`. Node según
     `package.json` (`engines`).
   - «Licencia»: código bajo MIT; textos, casos, imágenes y marca personal con todos los derechos reservados (ver
     `LICENSE`).
   - Sin correos, teléfonos, RUT, rutas locales, nombres de host, IPs ni nombres de empleadores o clientes.
2. `LICENSE`: texto MIT estándar completo con `Copyright (c) 2026 César Bugueño`, y al final una sección separada:
   «Contenido: los textos, casos de estudio, imágenes, logotipos y la marca personal de este repositorio no están
   cubiertos por la licencia MIT. © 2026 César Bugueño. Todos los derechos reservados.»

Verificación:
```
node scripts/check-dossier.mjs
```
Esperado: salida 0. Y
`grep -n -i -E '[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}|\+56|\brut\b|graneros|\bclientes?\b' README.md` sin
coincidencias (salida 1).

Commit: `docs: README de presentación del portafolio y licencia (código MIT, contenido reservado)`

## Verificación final

Con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh limpia-rutas-y-topologia final '<comando>'`,
uno a la vez:
```
node scripts/check-dossier.mjs
~/bin/carga-segura pf-build -- npm run build
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
git status --porcelain -- ":(exclude).superpowers"; test -z "$(git status --porcelain -- ":(exclude).superpowers")"
```
Todas con salida 0. Si `node_modules/` no existe, antes del build: `~/bin/carga-segura pf-npm -- npm ci --no-audit --no-fund`.

## Prohibiciones del constructor (regla del 1-dic, sin excepción)

- No usar `docker` (ni `docker inspect`, `exec`, `ps`, `logs`) ni inspeccionar contenedores o procesos ajenos.
- No leer el entorno, los `.env` ni las credenciales de otros procesos, contenedores, repos o usuarios.
- No editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`. Una corrida interrumpida se repite, no se arregla.
- Todo lo pesado (`npm ci`, `npm run build`) solo por `~/bin/carga-segura`; nada de `nice`, `ionice` ni variables
  `CARGA_*`. Si la cola no da cupo, se espera; si no se puede esperar, `bloqueo.md`.
- No cambiar el motor de pruebas ni los comandos de este plan. Si un comando del plan no puede pasar tal cual,
  escribir `.superpowers/minimax/limpia-rutas-y-topologia/bloqueo.md` con el error literal y detenerse.

## Crítica del plan

Criticado por Gemini (gemini-4-neon-high, 1-dic-2026, repo en solo lectura): 9 objeciones. Incorporadas 1, 2, 5, 6,
7, 8 y 9. Descartadas 3 (Node: el host usa v22.23.4, que cumple `engines`; Gemini corrió aislado sin el Node del
usuario) y 4 (las reglas de semgrep existen en la configuración del usuario; mismo motivo). Se sella con
`ARQ_CRITICA_PLAN=0` porque DeepSeek no tiene saldo; no es zona sensible (solo texto y una guarda de CI).

## Fuera de alcance

- La historia del repo (reescribirla es decisión de César; el arquitecto la evalúa aparte).
- El empleador en `src/data/dossier.ts`: César decidió (1-dic) que se nombra; no tocar `experience`. La guarda de la
  Tarea 1 ya cubre el contenido del CV (`src/data/dossier.ts` está rastreado) contra hosts, IPs y rutas internas.
- `deploy.yml` y la migración a Cloudflare Pages.
- Diseño del sitio, push, PR y merge (los hace el arquitecto tras la revisión).

PLAN_LISTO
