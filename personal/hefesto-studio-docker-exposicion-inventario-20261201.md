# Inventario de exposición interna en `hefesto-studio-docker` (árbol de `origin/main` f0e9596)

Revisé solo los archivos versionados. No existe el informe de auditoría del 2026-12-01, así que no pude leer su sección de infraestructura. Excluí los falsos positivos de base64 en `fonts.css`, `studio-fragments.json` y los zips.

**Resultado principal:** no hay ninguna mención a la Municipalidad de Graneros, a hosts internos, a IPs privadas o de Tailscale, ni a Contabo o AncondaWeb. Casi todo lo grave está en `docs/HANDOFF-MAESTRO-ECOSISTEMA.md`.

## Hallazgos por archivo

Categorías: 1 rutas locales, 2 hosts y cuentas, 3 topología, 4 correos o datos personales.

| Archivo:línea | Cadena exacta | Cat. | Tratamiento y reemplazo |
|---|---|---|---|
| `docs/HANDOFF-MAESTRO-ECOSISTEMA.md:10` | cuenta Cloudflare `buguenocesar92@gmail.com` | 4 y 2 | Quitar el archivo entero. |
| `docs/HANDOFF-MAESTRO-ECOSISTEMA.md:11` | Account ID de Cloudflare (hex de 32 caracteres) | 2 | Quitar el archivo. Es un identificador de cuenta. |
| `docs/HANDOFF-MAESTRO-ECOSISTEMA.md:12-14` | nameservers `elijah.ns…` y `kenia.ns…` de Cloudflare | 2 | Quitar el archivo. |
| `docs/HANDOFF-MAESTRO-ECOSISTEMA.md:20,21` | Zone ID de `hefesto-studio.cl` y de `cesarbugueno.dev` (hex) | 2 | Quitar el archivo. |
| `docs/HANDOFF-MAESTRO-ECOSISTEMA.md:20,35,46` | `panel.hefesto-studio.cl` (panel/API) y `calify.hefesto-studio.cl` | 2 y 3 | Quitar el archivo. |
| `docs/HANDOFF-MAESTRO-ECOSISTEMA.md:27-31` | proyectos Cloudflare Pages `hefesto-studio`, `cesarbugueno-dev`, `calify-fit`, repos `buguenocesar92/portafolio` y `calify-fit`, y el host `xeon` | 1, 2 y 3 | Quitar el archivo. |
| `docs/HANDOFF-MAESTRO-ECOSISTEMA.md:29,30,31,42` | `/home/cesar/Dev/personal/<repo>` (tres repos) | 1 | Quitar el archivo. |
| `docs/HANDOFF-MAESTRO-ECOSISTEMA.md:67-82,97-98` | procedimiento del deploy hook `api.cloudflare.com/.../deploy_hooks/<HOOK_ID>` y `GITHUB_DISPATCH_REPO` | 2 y 3 | Quitar el archivo. Los valores son marcadores, no secretos reales. |
| `docs/HANDOFF-MAESTRO-ECOSISTEMA.md:94-95` | `HEFESTO_SCAFFOLDING_API_TOKEN="hefesto_live_token_reemplazar_por_secreto_seguro"` | 2 | Marcador, no secreto real. Sale con el archivo. |
| `docs/HANDOFF-MAESTRO-ECOSISTEMA.md:526-540` | sección «Entorno Local (`xeon`)»: Node de `xeon`, `core.hooksPath = /home/cesar/.local/share/strix-guard/hooks`, `AI_GITFLOW_RULES.md`, `/tmp/ai-worktrees/<id>` | 1 y 3 | Quitar el archivo. |
| `src/lib/hefesto-scaffolding.ts:6` | comentario `https://panel.hefesto-studio.cl/api/v1` | 2 | Reemplazar por `https://panel.example.com/api/v1`. |
| `tests/hefesto-scaffolding.test.ts:54,91` | `apiUrl: 'https://panel.hefesto-studio.cl/api/v1'` | 2 | Reemplazar por `https://panel.example.test/api/v1`. Es solo un literal en un mock. Revisar que ninguna aserción compare el host. |
| `scaffolding-kit/app/Services/CloudflarePagesRebuilder.php:70` | default `'buguenocesar92/hefesto-studio-docker'` | 2 | Reemplazar por `''` o `env('GITHUB_DISPATCH_REPO')`. |
| `scaffolding-kit/**` (4 archivos) | backend Laravel «Hefesto Scaffolding», Cloudflare Pages rebuilder, `ScaffoldingCmsController`, `RebuildsAstroPages` | 3 | Son código del backend privado fuera del sitio. Conviene quitar la carpeta entera. |
| `scripts/coolify-check.sh` y `README.md:37-59` | despliegue en Coolify con Traefik, «MVP Hefesto» | 3 | Revisar. Es genérico, pero nombra la plataforma y la topología. |
| `portable/README.md:38-40,58`, `portable/auditoria.mjs:59` | «Coolify», «Traefik», «VPS» | 3 | Basta suavizar a «proxy inverso». |
| `portable/INTEGRACIONES.md:12-22,47-60` | variables de n8n, Supabase, R2 e Instagram | 2 | Solo nombres de variables genéricos. Sin acción. |
| `content/products.json:80`, `content/additional-projects.json:7`, `scripts/build-products.py:10`, `dist/proyectos/ordenia/index.html`, `dist/casos/ordenia/index.html` | `https://ordenia-asistente-personal.cbm3lla.chatgpt.site` | 2 | Subdominio de preview de ChatGPT con ID de cuenta (`cbm3lla`). Tiene enlace público en el sitio, así que decidir si se mantiene. Si no, reemplazar por la URL final de Ordenia. |
| `modules/plantillas/scripts/package.py:31-32` | `https://hefesto-studio.cbm3lla.chatgpt.site/plantillas/downloads/` | 2 | Reemplazar por `https://hefesto-studio.cl/plantillas/downloads/`. Solo se usa al empaquetar. |
| `src/components/react/SolutionConfigurator.tsx:19-22` y `dist/soluciones/*/index.html:47`, `dist/_astro/SolutionConfigurator.*.js` | «Cloudflare Tunnel + Tailscale», «Coolify / VPS Administrado» | 3 | Texto comercial público a propósito. Es topología, pero genérica. Opcional. |
| `content/kraftdo.json:131` | `"source_reviewed": "kraftdo-studio: README.md, docs/INTEGRACIONES.md, docs/VPS.md…"` | 3 | Nombra un repo privado. Reemplazar por «documentación del proyecto». |
| `astro.config.mjs:6`, canonicals en `src/pages/*` y `ProductPage.astro:54` | `https://hefesto-studio.cl` | 2 | Dominio público. Sin acción. |
| `dist/index.html:194`, `studio-fragments.json:11` | enlace a `github.com/buguenocesar92` | 4 | Enlace público intencional. |

## Datos personales en las páginas legales (intencional, no es hallazgo)

`buguenocesar92@gmail.com` aparece en `src/data/legal/{privacidad,terminos,aviso-legal,accesibilidad,proteccion-datos,cookies}.html` y en los `dist/legal/*/index.html` equivalentes. Si el repo pasa a privado, el correo seguirá visible en el sitio publicado.

## Archivos que conviene quitar enteros

1. `docs/HANDOFF-MAESTRO-ECOSISTEMA.md`.
   - **Uso:** `git grep` no lo encuentra referenciado desde `package.json`, `Dockerfile`, los tests ni los scripts. No tiene dependencias.
   - **Contenido:** casi todo lo grave: Account ID, Zone IDs, rutas locales, host `xeon`, panel y los otros repos.
2. `scaffolding-kit/` (4 archivos).
   - **Uso:** ninguna referencia desde `tsconfig`, `vitest`, `Dockerfile`, `package.json` ni `scripts/`. El código de `src/lib/hefesto-scaffolding.ts` es independiente y solo habla HTTP con la API.
   - **Duplicado:** su contenido ya está duplicado en el handoff.
3. `docs/OPERACIONES.md` y `docs/KRAFTDO-CONTENT.md`: no tienen datos sensibles. `AGENTS.md:9` cita `docs/OPERACIONES.md`, así que no borrarlos sin ajustar `AGENTS.md`.
4. `scripts/coolify-check.sh`: solo se cita en `README.md:53`. Puede quedarse si se acepta nombrar Coolify.

## Cruce con el PR #12 (`bugfix/claude-legal-texto-neutro`)

Archivos que toca el PR:
- `dist/index.html`
- `dist/legal/privacidad/index.html`
- `dist/legal/proteccion-datos/index.html`
- `portable/tests/legal-vigencia.test.mjs` (nuevo)
- `src/data/legal/privacidad.html`
- `src/data/legal/proteccion-datos.html`
- `src/data/studio-fragments.json`

Ningún hallazgo real cae en esos archivos. Las coincidencias son solo el correo de las páginas legales (intencional), el enlace a GitHub en `dist/index.html` y `studio-fragments.json`, y falsos positivos de base64. La limpieza de `HANDOFF`, `scaffolding-kit`, `src/lib`, `tests/` y `content/` no genera conflicto con el PR.

Aviso: el historial de git conserva todo esto (IDs de Cloudflare, rutas, correo, handoff) aunque se limpie el árbol; para borrarlo del historial hace falta reescribirlo (`filter-repo`) o publicar desde un repo nuevo, y rotar o ignorar los IDs de Cloudflare ya expuestos.