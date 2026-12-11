# hefesto-studio-docker — cierre 5-dic-2026

## Estado inicial
- `Hefesto-spa/hefesto-studio-docker` (privado). `origin/main` = `origin/develop` = `45c0b1b` («Merge pull request #17»).
- **PR #18** «CMS: HTML saneado y CSP sin unsafe-inline (cms-html-saneado-r2)» (`feature/cms-html-saneado` → `develop`): **en borrador** y **en conflicto** (`CONFLICTING` / `DIRTY`), con 8 commits del carril `cms-html-saneado-r2`. El plan sellado está fuera del repo (`.superpowers/minimax/cms-html-saneado-r2/plan.md`, en el worktree) y la evidencia local en `verificacion.txt`. El propio PR decía: «la verificación pesada es el CI de este PR (pendiente: Actions sin billing)».
- La CI del repositorio sí corría (corridas verdes del 2-dic): `Validate portable Hefesto & Astro SSG`.
- El checkout principal (`~/Dev/personal/hefesto-studio-docker`) está 21 commits atrás y con `docs/HANDOFF-MAESTRO-ECOSISTEMA.md` modificado sin commitear (resto de otra sesión): **no se tocó**.

## Qué hice
1. **Resolví el conflicto** con `develop`: el script `build` de `package.json` lleva ahora los dos postprocesos encadenados (`node scripts/seo-postbuild.mjs` y `node scripts/csp-hashes.mjs`), en ese orden porque los hashes de CSP se calculan sobre el HTML final. Merge normal de `develop` en la rama (commit `b8d62a0`); la rama no se borró.
2. **Arreglé lo que hacía caer la CI**: `develop` trae dos guardas que prohíben que un archivo versionado mencione hosts internos reales (`portable/tests/sin-enlace-ordenia.test.mjs` y `portable/tests/sin-exposicion-interna.test.mjs`). Los fixtures de esta rama usaban `panel.hefesto-studio.cl` y `ordenia-asistente-personal.cbm3lla.chatgpt.site`, así que las guardas los marcaban y el CI caía en 2 pruebas. Los pasé a hosts de ejemplo (`panel.example.com`, `ordenia-ejemplo.example`), sin tocar ninguna aserción (commit `3a75de6`).
3. **Verificación local completa**, por `~/bin/carga-segura` y sin Docker (como manda el plan): `npm run check` (tsc --noEmit) → 0; `npm run build` → 0 (14 hashes); `npm test` → 0 (68 pruebas de vitest + los tests DOM); `CSP_EXIGIR_DIST=1 npm test --prefix portable` → 0 (100 pruebas, 0 fallos, **ninguna saltada**); `node --check portable/server.mjs` → 0. Escáneres estáticos re-ejecutados sobre el diff completo del PR (55 archivos, base `f0e9596`): **0 hallazgos altos, 0 medios** (2 bajos, los mismos de siempre: un archivo de 539 líneas y un método de 61 líneas en `src/lib/hefesto-scaffolding.ts`).
4. Marqué el PR #18 como listo, esperé la CI verde, merge `--merge` a `develop`; después PR `develop` → `main` («Release: CMS con HTML saneado y CSP sin 'unsafe-inline'»), CI verde, merge con `AUTORIZAR_MAIN=1`.
5. **Regeneré el `dist/` versionado** (PR #20 → `develop`, PR #21 → `main`). El `Dockerfile` de la imagen del compose **copia el `dist/` del repo sin compilar**, y la CSP nueva **falla cerrado**: sin `dist/csp-hashes.json` el servidor portable sirve `script-src 'self'` sin hashes y el sitio rompe. Con el `dist/` viejo, la imagen del compose habría servido el sitio roto. El `dist/` regenerado cambia solo el hash del chunk del cliente en 59 HTML (el contenido de las páginas del CMS queda idéntico) y añade `dist/_headers` con la CSP sin `'unsafe-inline'` (14 hashes) y `dist/csp-hashes.json`.

## Resultado
- **PR a develop**: #18 «CMS: HTML saneado y CSP sin unsafe-inline (cms-html-saneado-r2)» — https://github.com/Hefesto-spa/hefesto-studio-docker/pull/18 — **MERGED**, merge `a49c7b212e5798080abd8bccf1770b275e2b9763`.
- **PR a develop**: #20 «build: regenera el dist con los hashes de CSP» — https://github.com/Hefesto-spa/hefesto-studio-docker/pull/20 — **MERGED**, merge `b56af34b2994403770e6e4f6d56186b9c8f8dc14`.
- **Release a main**: PR #19 «Release: CMS con HTML saneado y CSP sin 'unsafe-inline'» — https://github.com/Hefesto-spa/hefesto-studio-docker/pull/19 — **MERGED**, merge `7f5a36d8e660738d116bbf6eeb11b7bfbda11574`.
- **Release a main**: PR #21 «Release: dist regenerado con los hashes de CSP» — https://github.com/Hefesto-spa/hefesto-studio-docker/pull/21 — **MERGED**, merge `a496676e6682f714c3a20523007a006a8348af33`.
- `main` = `a496676e`, `develop` = `b56af34b`. **Sin PRs abiertos** en el repositorio. Sin tags (el remoto no usa tags: no hay nada que etiquetar).

## CI (evidencia)
- PR #18, commit `3a75de6`: «Validate portable Hefesto & Astro SSG» **success** — `npm ci`, `npm run check`, `npm run build`, `npm test`, `npm ci --prefix portable`, `CSP_EXIGIR_DIST=1 npm test --prefix portable`, `node --check portable/server.mjs` y `docker build -t hefesto:test .`.
- PR #19 (release), commit `a49c7b21`: **pass (52s)**.
- PR #20, commit `e4bc437`: **success**. PR #21 (release), commit `b56af34b`: **pass (46s)**.
- Push a `main` (`7f5a36d8`): **success** (corrida `47629772758`, incluye `docker build`). Push a `main` (`a496676e`, con el `dist/` regenerado): **success** (corrida `47631200691`).
- Local: los cinco comandos del punto 3 en verde, con salida real registrada.

## Producción
- **El sitio público es el proyecto de Cloudflare Pages `hefesto-studio`**: `hefesto-studio.pages.dev` y el dominio personalizado `hefesto-studio.cl` sirven el mismo build, **byte a byte idéntico al `dist/` versionado que había en `45c0b1b`** (`https://hefesto-studio.cl/` → md5 `be38c7cd28b0a901705c5521915603a4` = `dist/index.html` de ese commit), el `robots.txt` vivo es el `public/robots.txt` del repo y `/_astro/*` recibe la regla `immutable` de `public/_headers`. Tras los merges de este cierre, el sitio vivo sigue sirviendo **ese build viejo** (el md5 no cambió): es la prueba de que el `main` nuevo no llegó al dominio.
- **La fusión a `main` no publicó un build nuevo.** Después del merge a `main` (`7f5a36d8`, 08:48 UTC) se esperó 10 minutos, y tras el segundo merge (`a496676e`, 09:04 UTC) se esperaron otros 13, hasta las 09:17 UTC: la respuesta del sitio vivo **siguió sin `Content-Security-Policy`** ni `Strict-Transport-Security` (tampoco en `hefesto-studio.pages.dev`) y el md5 de la portada siguió siendo el del build viejo (`be38c7cd…`). En el repositorio **no hay ningún deployment ni commit status de Cloudflare** (`GET /repos/Hefesto-spa/hefesto-studio-docker/deployments` → vacío; `GET /repos/.../commits/7f5a36d8/status` → sin estados), o sea que **la integración de Pages no está conectada a este repositorio** (o está en modo «sin build», con subida manual). `docs/despliegue.md` afirma que «cada fusión a `main` despliega de forma continua»: **eso no se cumple hoy**.
- **El compose sí existe y cumple el contrato de Coolify**: `compose.yaml` (servicio `app` = servidor portable Node sobre Node 24 + `db` = Postgres 17) preparado para Traefik (sin `ports` publicados, sin Caddy, `read_only`, `cap_drop: ALL`), con `scripts/coolify-check.sh` como verificador del contrato. Ejecutado en local: `OK: compose cumple contrato Coolify`.
- **Ese compose no está desplegado en ninguna isla verificable**: en `infra-contabo` las islas son `portal`, `control` y `leadfinder`; no hay isla para el compose del studio. Y la decisión del 9-oct-2026 que consta en `group_vars/contabo/vars.yml` deja el apex servido por el sitio de ChatGPT Sites y pone el cambio de DNS del apex como **último paso manual**. O sea: la vía del compose está documentada y verificada, pero es alternativa, no la que sirve el dominio.
- **La CI no despliega**: `docker.yml` valida y construye la imagen (`docker build -t hefesto:test .`), no la publica ni la despliega. `docs/OPERACIONES.md`: «CI ... valida conectores y construye imagen; no despliega automáticamente».

## Qué quedó a medias
- **La CSP sin `'unsafe-inline'` no está en el sitio público**: el código y el `dist/` ya están en `main`, pero hace falta publicar el build en el proyecto de Pages (subida manual o conectar la integración de GitHub al repositorio con la rama de producción `main`) y corregir `docs/despliegue.md`, que hoy describe un despliegue continuo que no ocurre.
- **La CSP no está comprobada en un navegador**: el plan lo deja expresamente fuera del alcance del constructor («Probar en un navegador que no haya violaciones de CSP en la consola: portada, `/legal/privacidad/`, `/plantillas/demo.html?…`, `/rubros/<id>/` y `/soluciones/<id>/`. Lo hace César, o el arquitecto con chrome-devtools, antes de desplegar»). Es el punto que hay que mirar en el sitio vivo: si algún script en línea quedó sin hash, la consola lo bloquea y la página pierde funcionalidad.
- **La imagen del compose sigue copiando el `dist/` en vez de compilar**: con el `dist/` regenerado ya es coherente, pero un cambio futuro en `src/` que no regenere el `dist/` volvería a dejar la imagen sin `dist/csp-hashes.json` (y el sitio, roto). La solución de fondo es un build en dos etapas en el `Dockerfile`; queda fuera del alcance de este cierre.
- **Rama remota sin trabajo real**: `feature/publicacion-cambios-locales-20261026` solo quita el salto de línea final del `.gitignore` («chore: publica cambios locales pendientes»). No se publica: no es trabajo, es ruido, y dejar el `.gitignore` sin salto de línea final es un empeoramiento.
- **La rama `coolify`** (PR #1, fusionada el 20-oct) quedó atrás respecto de `main`; no se borró ni se integró (regla: no borrar ramas).

## Notas
- El carril anterior dejó el PR en borrador porque Actions no corría («pendiente: Actions sin billing»); en este cierre Actions sí funcionó y el trabajo se verificó y se publicó completo.
- Se respetaron las reglas: sin squash, sin borrar ramas, sin `push --force`, `main` solo con PR, push por SSH y sin atribución a IA en los mensajes.

---

## Segundo pase, 6-dic-2026 (15:38 UTC): verificación del sitio vivo

Repo: Hefesto-spa/hefesto-studio-docker
Estado inicial: `main` = `a496676` (PR #21), `develop` = `b56af34` (PR #20); `develop` no tiene nada pendiente de `main`. **Sin PRs abiertos.** Sin tags.
Qué hice: solo verificación; nada que publicar ni mergear. **No se lanzó ningún despliegue**: no hay `wrangler` en esta máquina, no se instaló ni se autenticó.
PR: — (los #18, #19, #20 y #21 ya estaban mergeados)   Merge develop: `b56af34`   Release main: `a496676`
CI: sin corridas nuevas (las de `main` del pase anterior están en verde: 47629772758 y 47631200691).
Producción: **el sitio público NO sirve el `main` actual.** Evidencia:
- **Corrección a la evidencia del pase anterior**: el md5 de la portada no sirve como prueba. `dist/index.html` es **idéntico** en `45c0b1b` y en `main` (`be38c7cd28b0a901705c5521915603a4`), así que el md5 vivo de la portada no distingue un build del otro. Además, el sitio responde **200 con la portada para cualquier ruta inexistente** (`/no-existe-xyz/` → 200 y el mismo md5): fallback de SPA, sin `404.html`.
- **Prueba que sí distingue — cabeceras**: `curl -I https://hefesto-studio.cl/` y `https://hefesto-studio.pages.dev/` devuelven `x-frame-options`, `referrer-policy`, `permissions-policy` y `x-content-type-options`, exactamente lo del `dist/_headers` viejo (`45c0b1b`), y **no** devuelven `Content-Security-Policy` ni `Strict-Transport-Security`. El `dist/_headers` de `main` declara las dos (CSP con 14 hashes `sha256-…`).
- **`/csp-hashes.json`**: el 200 vivo es el fallback (md5 de la portada, `be38c7cd…`), no el archivo de `main` (`f349551b…`): el archivo no está publicado.
- **Páginas de rubros y soluciones** (56 de las 58 que cambió la regeneración): no coinciden byte a byte ni con `main` ni con `45c0b1b`. La única diferencia es el `uid` aleatorio de `<astro-island>`, distinto en cada compilación. O sea, lo publicado salió de **una compilación propia** (Pages compilando desde el código o una subida manual de otro build), no de una subida del `dist/` versionado. Las otras 2 (`/casos/ordenia/`, `/proyectos/ordenia/`) no tienen islas y coinciden con `main`.
- Conclusión: lo publicado es un build **sin** la CSP sin `'unsafe-inline'`. La fusión a `main` no lo actualizó. En el repo siguen sin existir deployments ni commit statuses de Cloudflare.
Qué quedó a medias (acción humana):
1. Publicar en el proyecto de Cloudflare Pages `hefesto-studio`: subida manual del `dist/` de `main` (`wrangler pages deploy dist --project-name hefesto-studio --branch main`), o reconectar la integración de GitHub a `Hefesto-spa/hefesto-studio-docker` con rama de producción `main`. El repo pasó de `buguenocesar92/` a `Hefesto-spa/` (la URL vieja redirige), y una integración atada a la cuenta personal puede haber quedado colgada. Hay que mirarlo en el panel de Cloudflare.
2. Al publicar, comprobar que `curl -sI https://hefesto-studio.cl/ | grep -i content-security-policy` devuelve la CSP con los 14 hashes y revisar en un navegador que la consola no muestre violaciones de CSP (portada, `/legal/privacidad/`, `/plantillas/demo.html?…`, `/rubros/<id>/`, `/soluciones/<id>/`).
3. Siguen vigentes los pendientes del pase anterior: `docs/despliegue.md` describe un despliegue continuo que no ocurre, y el `Dockerfile` copia el `dist/` en vez de compilarlo.
