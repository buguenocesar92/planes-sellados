# Sistemas React+Vite y casos borde frente a «Astro + React + TypeScript»

Fecha: 2026-11-14. Entidad: Hefesto / KraftDo SpA. Solo lectura: todo se leyó con `git show`/`ls-tree`/`grep` sobre las ramas indicadas, sin ejecutar scripts, instalar dependencias ni tocar checkouts.
Ramas leídas: lead-finder `origin/bugfix/coolify-supabase-integracion` (a7aa46ee); recordatorios-mvp, recordatorios, hefesto-portal, calify-fit-api, arcop (ambos), probanza, calify-fit, portafolio, studio-docker en su `HEAD` actual; scaffold `origin/develop` (e04b8f2).
Marca «no verificado» = no lo leí o no lo ejecuté.

## Resumen

| Sistema | Stack actual | Qué exigiría «cumplir» | Recomendación | Planes (≤6 tareas) |
|---|---|---|---|---|
| hefesto-lead-finder | React 19.3 + Vite 8 + react-router 8.4 + TS 6 (22 vistas, 19 componentes, 63 tests Vitest); FastAPI atrás; Caddy propio | (a) isla `client:only` en proyecto Astro; (b) no aplica (solo `/login` es pública) | **(c)** consola de operador tras login: cumple como React + TS | 0 (si el dueño insiste en (a): 1 plan de 5-6 tareas, riesgo medio-alto por el contrato Caddy/CSP) |
| recordatorios-mvp | React 19.3 + Vite 8 + react-router 8.4 + Supabase; 11 rutas, **todas marcadores `Pendiente`** (pantallas v0 sin integrar) | (a) shell Astro + isla; (b) solo valdría para auth/legal, que ya vive en la landing Laravel | **(c)**; si se quiere conforme, el momento barato es ahora, antes de integrar pantallas | 0 (o 1 plan de 4 tareas si el dueño exige Astro) |
| hefesto-arcop-open-gen-auditor | **JSX sin TS**, un solo `main.jsx` de 34 KB en 60 líneas, sin enrutador, Vite 8, servido por Express | El hueco real no es Astro: es TypeScript y estructura | **(c) para Astro; sí a JSX→TSX**. Primero resolver el duplicado: canónico probable = `arcop-open-gen-auditor-sistema-completo` | 1 plan de 6 tareas (TSX + componentes), no Astro |
| arcop-open-gen-auditor-sistema-completo | igual, `main.jsx` de 56 KB en 232 líneas; superconjunto (bridge, remediation, consents) | idem | idem; conservar este y archivar el otro (no verificado ejecutando) | el mismo plan, aplicado solo aquí |
| hefesto-probanza | JS vanilla (`panel/app.js` 293 líneas, `index.html`, `style.css`), `node:http` sin dependencias por diseño | Pasar a React+TS rompería «sin dependencias» | **(c) con excepción escrita**: no cumple y no debe | 0 (conversión: 1 plan de 6 tareas, no recomendada) |
| hefesto-portal | Laravel + Filament + landing Blade (con three.js) + Inertia 3/React 19/TS en `/consola` (15 páginas) | Ya cumple las tres capas; Astro solo si se saca la landing de Blade | **(c)**: no tocar | 0 |
| recordatorios (Laravel) | Filament + Blade (landing, legal, lista de espera) | Landing pública Blade sí tiene SEO real | **(c)**: no tocar | 0 |
| calify-fit-api | Filament + Blade (portada) + API Sanctum para la PWA | Sin frontend público propio relevante | **(c)** | 0 |
| calify-fit | Astro 7.4.4 + @astrojs/react 7.1.2 + React 19.3.1, TS 6, Vitest 5, Playwright | Referencia (patrón a: un `App` con `client:only="react"`) | ya conforme | — |
| portafolio | Astro 7.4.4 + @astrojs/react 7.1.0 + sitemap, islas `client:visible` (three.js) | Referencia (patrón c: islas) | ya conforme | — |
| hefesto-studio-docker | Astro 7.4.4 + @astrojs/react 7.1.2 + sitemap, 7 páginas, 2 islas `client:load`, Vitest 5 | Referencia (patrón b: páginas Astro + islas) | ya conforme | — |

## Recomendación para el dueño

La regla «todo Astro + React» **aporta** donde hay páginas públicas indexables: landings, catálogos, legales, casos. Ahí Astro da HTML estático, SEO y poco JS (portafolio y studio ya lo hacen).

**Solo cuesta** en consolas detrás de login. Con Vite, el enrutador y los tests ya funcionan, y Astro no mejora nada: la primera carga y el SEO no importan sin sesión, y el empaquetado cambia sin ganar nada. Calify-fit, la propia referencia «conforme» de una app, es exactamente una SPA envuelta en `client:only`: no tiene valor técnico, solo etiqueta.

Propuesta de redacción: «Superficies públicas e indexables: Astro + islas React + TS. Consolas autenticadas: React + TS (Vite SPA, Inertia o shell Astro `client:only`, los tres válidos). Paneles Filament: exentos. Excepciones escritas en el CLAUDE.md del repo (probanza: JS sin dependencias por diseño).»

Dos cosas que sí conviene hacer, ninguna es Astro:
1. **JSX→TSX y partir `main.jsx` en el auditor ARCOP.** Es el único sistema que ni siquiera cumple «React + TypeScript».
2. **Zanjar el duplicado ARCOP** y la regla de las tres capas del CLAUDE.md global (ver «Conflicto de política»).

## Conflicto de política (decidir antes de aplicar la regla)

El CLAUDE.md global dice: landing pública en **Blade**, app pública en Inertia + React, paneles en Filament; «Sistemas existentes siguen en Livewire salvo que César pida migrar». Aplicar «todo Astro» a hefesto-portal o recordatorios choca con eso: habría que sacar la landing de Blade. No lo recomiendo: el portal tiene asistente Livewire, Turnstile y CSP con nonce acoplados a Laravel. Hay que decidir si Inertia + React cuenta como «Astro + React» (el scaffold trata `inertia-react` y `astro-react` como presets distintos y excluyentes en sus docs).

## Forma de referencia (lo que genera el scaffold)

Fuente: `hefesto-scaffold` `origin/develop`, `presets/astro-react/`, `tools/aplicar-frontend-astro-react.php`, `tests/Generador/FrontendAstroReactTest.php`.

- **Qué es el preset.** `--frontend=astro-react` suma `frontend-astro/` (el aplicador copia ahí; `docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md` §5 dice `frontend/`: discrepancia de documentación) a un proyecto **Laravel + Filament**. Es un sitio estático (SSG) que en build consume `/api/v1/schema` y `/api/v1/resources/{resource}` de Filament, por VPN/Tailscale o Cloudflare Tunnel con Service Token + Bearer `read:ssg`. No existe presets `astro-*` plural: solo `astro-react` (`preset.json`, perfiles `institutional|commercial|premium|immersive`).
- **Estructura:** `astro.config.mjs` (`output: 'static'`, `trailingSlash: 'always'`, `@astrojs/react`, `@tailwindcss/vite`), `src/layouts/BaseLayout.astro`, `src/pages/index.astro`, `src/pages/[resource]/index.astro`, `src/pages/[resource]/[slug].astro`, `src/components/react/ResourceExplorer.tsx` (isla), `src/components/ui/{Button,Reveal}.tsx` (shadcn propio, Radix Slot, Lucide, Motion), `src/lib/{hefesto-api.ts,hefesto-api.generated.ts,route-contract.ts,cn.ts}`, `src/styles/{design-system,marca}.css` (marca con los 20 primitivos de la entidad), `openapi/headless-v1.json`, `frontend-profiles.json`, presupuestos (`performance-budget.json`, `lighthouse-budget.json`), `third-party-licenses.json`.
- **Gates (`npm run validate:frontend`):** `api:check`, contrato CMS, sistema de diseño, `tsc --noEmit`, build, perfil, a11y sobre el HTML generado, licencias, presupuesto (300 KiB JS, 75 KiB CSS, 700 KiB total iniciales).
- **Tests del preset:** dos con `node:test` (`cms-astro-contract.test.mjs`, `frontend-design-system.test.mjs`). **No trae Vitest ni Playwright.** Los repos de referencia sí (calify-fit: Vitest 5 + Playwright; studio: Vitest 5).
- **Despliegue:** workflow `astro-cloudflare-pages.yml` (push, PR, `workflow_dispatch`, `repository_dispatch: hefesto-scaffolding-updated`) más `docker-compose.tunnel.yml` y `cloudflared/` (túnel cero-exposición).
- **Deriva de versiones (verificar):** el lock del preset resuelve Astro 7.4.1, **@astrojs/react 5.0.7**, TS 5.9.3, Vite 7.3.7; los tres repos de referencia usan Astro ^7.4.4, **@astrojs/react ^7.1.x**, TS ^6.0.3, y las SPAs Vite 8. Que `@astrojs/react` 5 conviva con Astro 7 no lo comprobé.
- **No encaja con las SPAs de este informe:** el preset presupone Laravel como backend; lead-finder (FastAPI), recordatorios-mvp (Supabase) y el auditor (Express) no tienen un generador que las lleve a esta forma. `mvp-supabase` y `python-fastapi` no traen frontend.

Los tres repos ya conformes muestran tres formas válidas:
- **calify-fit** (`src/pages/index.astro` es `<AppLayout><App client:only="react" /></AppLayout>`; estado en `src/context/AppContext.tsx`, pestañas sin router; 16 tests; Cloudflare Pages + imagen nginx).
- **portafolio** (páginas `.astro` y `cases/[slug].astro`, islas `client:visible`, i18n es/en, sitemap; despliegue a Cloudflare/GitHub Pages; sin tests propios).
- **hefesto-studio-docker** (7 páginas Astro, `RubroExplorer` y `SolutionConfigurator` con `client:load`; build + servidor Node `portable/server.mjs` y Caddy propio; Vitest + 4 scripts DOM).

## hefesto-lead-finder (rama `origin/bugfix/coolify-supabase-integracion`)

**Radiografía.** `frontend/package.json`: React 19.3.0, react-router 8.4.0 (data router: `createBrowserRouter`, guardas en `loader`, `lazy`, `src/router.tsx`), Vite 8.3.5, TS 6.0.3, Tailwind 4.3.3, Vitest 5.0.3 + happy-dom + Testing Library, ESLint 10 + jsx-a11y. 22 vistas (`src/views/*.tsx`), 19 componentes, 63 archivos de test. Estado global: sin librería; `session.ts` y `announcer.ts` son stores propios con `useSyncExternalStore`. Backend: `fetch` a `/api` (`src/api.ts`, `API = '/api'`, cookie de sesión con `Path=/api`, manejador de 401). Pública solo `/login`. E2E: Python Playwright en `tests/e2e/` (no JS). Despliegue: `frontend/Dockerfile` (Node 22 build → Caddy 2.11 sin privilegios, 8080), `frontend/Caddyfile` en el mismo contenedor que proxy a `backend:8000` y a una lista blanca de rutas públicas de listmonk; workflow `desplegar.yml` manual a la isla rootless.

**Qué exigiría Astro.** (a) mantener la SPA como una isla `client:only` bajo `src/pages/[...slug].astro` y cambiar el empaquetado. (b) no aporta: no hay páginas públicas que renderizar en servidor.
**Por qué (a) no compensa aquí.** El Caddyfile es un contrato de seguridad probado por `tests/test_caddy.py` (CSP `script-src 'self'` sin `unsafe-inline`, caché inmutable de `/assets/*`, 404 real para archivos con extensión, compresión solo en estáticos). Astro emite sus assets en `/_astro/` por defecto y sus islas pueden inyectar scripts en línea; si eso choca con la CSP **no está verificado** (habría que leerlo en la documentación de Astro 7). Además el lock de Astro resuelve su propia versión de Vite (7.x en el preset) frente a Vite 8.3.5 y Vitest 5 de la SPA: compatibilidad no verificada.

**Recomendación: (c).** Consola de operador tras login, 22 vistas, 63 tests verdes en su stack: cumple como «React + TS».
**Si el dueño exige (a), plan de 6 tareas:**
1. Proyecto Astro 7 en `frontend/` con `@astrojs/react`, `build.assets` ajustado y `[...slug].astro` con `client:only`.
2. Mover `main.tsx` a la isla y el router a `basename` correcto.
3. Vitest vía `getViteConfig`, los 63 tests en verde.
4. Dockerfile + Caddyfile + `test_caddy.py` + verificar CSP real contra el HTML generado.
5. E2E Python y capturas (escritorio/móvil, claro/oscuro).
6. CI y documentación.
Riesgo medio-alto: toca la CSP y el contrato Caddy de una herramienta con datos personales. Valor: ninguno funcional.

**Lógica duplicada que reemplazaría el núcleo.** No hay RUT ni IVA. Hay hashes: `backend/app/core/crypto.py:28-35` (HMAC-SHA256 versionado del índice de supresión), `:91-101` (subclave HMAC por propósito, `ip_hash`), `:121` (clave de cubos de login) y `backend/app/services/auth/passwords.py` (argon2id, según el inventario; no leí líneas). Es Python: un núcleo Rust/Wasm solo lo reemplazaría con un binding Python, que no verifiqué que exista. Recomendación: no tocar.

## recordatorios-mvp (rama actual `bugfix/strix-recordatorios-mvp-2026-10-20`)

**Radiografía.** Monorepo npm workspaces: `apps/web` (React 19.3.0, react-router 8.4.0, Vite 8.3.2, Tailwind 4.3.3, supabase-js 2.117.2, zod 4.6.5, Vitest + jsdom + axe-core), `apps/worker` (Node, ticks y canales), `packages/core` (`@rmvp/core`: planificador, cripto, view-models, validadores). El web son 6 archivos `.tsx`; 11 rutas en `src/app/routes.tsx` y **todas pintan `<Pendiente>`**: las pantallas esperan a v0 (`docs/v0-pendiente.md`, parada obligatoria para mostrar a César). Estado: sin librería global; los accesos a Supabase están en `src/data/*.data.ts` (account, obligations, receipts, session) con un `fake-supabase` para tests. Despliegue: `deploy/web/Dockerfile` + `deploy/web/Caddyfile` (SPA con CSP `script-src 'self' https://challenges.cloudflare.com`, `try_files {path} /index.html`), compose con Supabase autohospedado, `check-dist.sh` vigila que ningún secreto entre al build. Sin Playwright; `e2e/externo/borde.sh` es de borde, no de UI.

**Relación con `recordatorios` (resuelve la duda del inventario).** No son duplicados: `recordatorios-mvp/CLAUDE.md` dice que la landing y la lista de espera siguen en la fase 0 Laravel (`~/Dev/recordatorios`) y que este repo es la app (SPA + Supabase + worker). `privacidad` y `terminos` existen como marcadores en la SPA (`routes.tsx:32-33`) y como páginas reales en Laravel (`recordatorios/routes/sitio.php:38-40`).

**Qué exigiría Astro.** (a) shell Astro con `client:only` para toda la SPA. (b) no hay páginas públicas indexables en este repo: `/registro`, `/ingresar`, `/auth/*` no deben indexarse y las legales ya están en la landing.
**Recomendación: (c).** Matiz de oportunidad: como no hay pantallas integradas, cambiar el empaquetado ahora cuesta mínimo; si el dueño quiere conformidad nominal, es el momento. Plan de 4 tareas: (1) Astro + `[...slug].astro` con `client:only`; (2) mover `main.tsx` y rutas; (3) Vitest + jsdom + axe bajo `getViteConfig`; (4) Dockerfile/Caddyfile (`/assets` vs `/_astro`), CSP con Turnstile y `check-dist.sh`. Riesgo bajo-medio; el único punto serio es de nuevo la CSP (scripts en línea de las islas, no verificado).

**Lógica duplicada.** RUT: no hay validador; `packages/core/src/validators.ts:3` es solo un detector por expresión regular (`RUT_RE`, sin dígito verificador) para rechazar RUT en alias, espejo de un CHECK de base de datos. Hashes: `apps/worker/src/ticks/receipts.ts:62` (sha256 de comprobante), `supabase/functions/_shared/http.ts:8-14` (`sha256Hex`, `hmacHex`), `supabase/functions/resend-webhook/handler.ts:19-20,50` (HMAC del webhook y sha256 del correo en minúsculas), `telegram-webhook/handler.ts:54`. Cripto de envoltura: `packages/core/src/crypto-box.ts`, `crypto-stream.ts` (no leídos). Conectar al núcleo es posible vía Wasm en Node/Deno, pero el MVP ya tiene vectores de prueba (`packages/core/fixtures/*-vector.json`); migrarlos tiene riesgo de formato de datos. No recomendado ahora.

## hefesto-arcop-open-gen-auditor y arcop-open-gen-auditor-sistema-completo

**Duplicado.** Ambos importaron un zip el 2026-10-17 (`ac3b348` y `162c79c`). `sistema-completo` tiene 134 archivos contra 125, más módulos: `server/bridge.js`, `scripts/openapi-remediation.mjs`, `sql/004_assets_remediation.sql`, `006a/006b_bridge_*.sql`, `tests/bridge.test.js`, `tests/remediation*.test.js`, `packages/arcop-open/src/consents.js` y su test; el otro solo tiene `tests/EntornoVerificableTest.php`. `main.jsx`: 232 líneas / 56 KB frente a 60 líneas / 34 KB. Último commit: 2026-10-29 (sistema-completo) frente a 2026-10-26. Conclusión: `sistema-completo` es el superconjunto y probable canónico; `hefesto-arcop-open-gen-auditor` parece una versión anterior. **No lo comprobé ejecutando ninguno** y hay una rama `feature/ci-node-20261030` solo en sistema-completo. Confirmar con el dueño antes de archivar uno.

**Radiografía (igual en ambos).** `apps/gen-auditor/web/main.jsx`: un único archivo **JSX** (no TS), componentes `App`, `AssetsPanel`, `FindingsPanel`, `Modal`, `Badge`, `SeverityBadge`, `SlaCountdown`, `HashProof`, etc.; unas 40 llamadas `useState`; navegación por estado `view` sin enrutador; `fetch`/`api()` a Express y `@supabase/supabase-js` (`createClient`) en el cliente. React 19.3.1, Vite 8.3.4, Tailwind 4.3.3. El código está minificado a mano (líneas de cientos de caracteres) y es prácticamente ilegible. Tests: `node --test tests/*.test.js` solo del servidor (api, security, database, arcop-integration); la UI se comprueba con scripts Playwright (`scripts/ui-check.mjs`, `arcop-ui-check.mjs`), sin Vitest ni tests de componentes. Despliegue: Express 5 sirve `dist/` (`Dockerfile` Node 24 multietapa, usuario `node`). Además trae un paquete Composer en la raíz (`composer.json`, `routes/arcop.php`) y `packages/arcop-open` con un panel vanilla (`web/index.html`, `panel.js`).

**Qué exigiría Astro.** (a) cambia empaquetado sin valor; (b) sin páginas públicas. Pero aquí el hueco real es otro: **no cumple «TypeScript»** y es un archivo monolítico.
**Recomendación: (c) para Astro; sí a TSX.** Plan de 6 tareas, solo en `sistema-completo`:
1. Renombrar a `main.tsx`, `tsconfig` estricto y `tsc --noEmit` en CI.
2. Tipos de la API desde `openapi.json` (ya existe) con generador, no a mano.
3. Partir `App` en vistas (`views/`) y componentes (`Modal`, `Badge`, etc.).
4. Extraer cliente de API y capa Supabase a módulos tipados.
5. Vitest + Testing Library sobre componentes y `HashProof`/`SlaCountdown`.
6. Ajustar `ui-check` y CI. Riesgo bajo-medio (refactor mecánico, pero sin tests de UI previos: verificar con las capturas Playwright antes y después).
Si además se quisiera Astro: 3 tareas extra que superan el límite de 6; no recomendado.

**Lógica duplicada** (`sistema-completo`): `apps/gen-auditor/server/domain.js:5` (`sha256`), `:65` (`subjectRef`, HMAC-SHA256 del titular normalizado en mayúsculas), `:67` (AES-256-GCM con AAD de tenant, `encrypt`), usados en `server/app.js:240-241` (consentimientos), `:57`, `:131`, `:172`, `:258` (reportes y hashes de evidencia). RUT/IVA: ninguno (solo aparecen en textos). `packages/arcop-open/src/crypto.js` es una segunda implementación cripto (no leída). Candidato razonable para el núcleo; el servidor es Node y podría usar Wasm, pero hay datos cifrados en producción (no verificado): compatibilidad de formato primero.

## hefesto-probanza (rama `main`)

**Radiografía.** `panel/index.html` (83 líneas), `panel/app.js` (293), `panel/style.css` (259): JS vanilla con `fetch`, `innerHTML` y una función `esc()` para escapar. Servidor `server/index.mjs` (331 líneas) con `node:http`; sirve `panel/` como estáticos con comprobación de ruta y `Cache-Control: no-store`. `package.json` con `dependencies: {}` y el README dice «Sin dependencias. Requiere Node 20 o superior». Tests propios con `node tools/probar.mjs` (6 archivos en `tests/`, entre ellos `higiene.test.mjs` y `integracion.test.mjs`). Sin enrutador ni estado global; una sola página.

**Qué exigiría Astro.** (a) y (b) obligan a introducir `node_modules`, un build y TypeScript en un proyecto cuya propiedad central es ser verificable sin cadena de suministro. Esa propiedad tiene valor propio (es un eje de evidencia).
**Recomendación: (c) con excepción escrita en su CLAUDE.md/README.** No cumple «React + TS» y no debe. Si se exigiera, plan de 6 tareas: Vite+React+TS en `panel/`, servidor estático sobre `dist/`, `tsc`, Vitest, adaptar `higiene.test.mjs` y la guarda, documentar. Riesgo medio por romper la «higiene» sin dependencias.

**Lógica duplicada.** Hashes: `nucleo/canonica.mjs:59-60` (`sha256`) y `:79` (hash encadenado del evento), `nucleo/recibo.mjs:73` (`texto_sha256`), `nucleo/ancla.mjs:57,75,103`, `nucleo/cadena.mjs:158`, `nucleo/salida-auditada.mjs:208` (HMAC del titular), `server/index.mjs:219`. RUT: `vendor/hefesto-anonimizador/core/detectores/estructurados.mjs:23-35` (módulo 11 con `RE_RUT` y `digitoVerificador`), copia vendorizada byte a byte (`vendor/.../manifest.json`). Alerta de entidades: el comentario de ese archivo (líneas 10-11) declara equivalencia con `muni-graneros/laravel-anonimizacion`; revisar que el vendor venga de `hefesto-anonimizador` y no de código municipal (no lo comparé, por la regla de no entrar en `muni`).

## hefesto-portal (rama `plan/hefesto-portal-aislamiento`)

**Radiografía.** Es la forma de las tres capas del CLAUDE.md. (1) Landing/sitio público en Blade: `resources/views/sitio/{portada,plataforma,precios,estudio,legal,asistente}` y `partials/*`, `cuenta/*`, JS aislado de mejora progresiva (`resources/js/sitio.js`, `sitio/forja.js` con three.js). (2) Inertia 3 + React 19 + TS en `resources/js/consola/` (15 páginas `.tsx`, de ellas `pages/App/*` para el área de clientes del tenant y `Escritorio`/`Eventos` del operador; rutas en `routes/consola.php`, `routes/app.php`, `routes/maquetas.php`). (3) Panel Filament. Estado: Inertia + hooks de sondeo (`usePollingDe*.ts`); tipos TS generados con `typescript:transform`. Build: `vite build` con `laravel-vite-plugin` y `@inertiajs/vite`; Vitest 4 + jsdom; Playwright en `e2e/` (portal, accesibilidad, rendimiento, móvil). Despliegue: Dockerfile + Caddy (`docker/caddy/estaticos.caddyfile`), CI y `desplegar.yml`.

**Qué exigiría Astro.** Solo sacar la landing de Blade. No tiene sentido: la landing comparte CSP con nonce, Turnstile y el asistente (Livewire/n8n) con Laravel. Las capas privadas (Filament, Inertia) no se convierten.
**Recomendación: (c)**, ya cumple «React + TS» donde corresponde. 0 planes.

**Lógica duplicada que reemplazaría el núcleo.** RUT módulo 11 en `app/Rules/Rut.php:29` (`normalizar`) y `:40-56` (`digitoVerificador`), usado en `app/Actions/Alta/EnviarRegistro.php:53`, `app/Http/Controllers/App/AltaController.php:99` y `app/Http/Requests/App/Alta/LegalRequest.php:38`; el docblock del archivo (líneas 13-17) declara que replica un CHECK/módulo 11 en SQL de la base (la migración no la ubiqué: no verificado). Hashes: `app/Asistente/CupoDeLaSesion.php:50` (HMAC de sesión), `app/Asistente/Indexador.php:37` (sha256 de fragmentos), `app/Filament/Resources/LegalDocumentResource.php:84,106` (sha256 de documentos legales). Es el mejor candidato real a «conectar al núcleo» de todo este informe (RUT con una sola fuente de verdad frente al SQL), pero vía PHP/FFI o servicio, no frontend.

## recordatorios (Laravel, rama `plan/recordatorios-fase-0-verdad`)

**Radiografía.** Laravel 13, Filament 5, Shield, Pest-Livewire. `package.json` mínimo (Vite 8, Tailwind 4, motion; sin React, sin Inertia). Público: landing Blade (`resources/views/sitio/portada.blade.php`, `routes/sitio.php:33-42`: portada, privacidad, términos, «qué no hacemos», robots, sitemap) y lista de espera con doble opt-in (`routes/lista-de-espera.php`: 6 rutas, vistas `resources/views/lista/*`). Privado: Filament (`app/Filament/*`: Escritorio, Métricas, Respaldos, Salud) y Livewire `VerificarMfa`. Despliegue: Dockerfile + Caddy + `desplegar.yml`.
**Qué exigiría Astro.** La landing es SEO real y podría ser Astro, pero la lista de espera usa CSRF, Turnstile, correo cifrado y tokens: acoplada a Laravel.
**Recomendación: (c).** Es una fase 0 con landing mínima; la app real es `recordatorios-mvp`. 0 planes.
**Lógica duplicada.** `app/Casts/EncryptedSeguro.php:29-64` (cifrado propio sobre `Crypt`), usado en `app/Models/WaitlistSignup.php:68`. Ya viene de Laravel; el núcleo no lo reemplaza.

## calify-fit-api (rama `feature/backend-api`)

**Radiografía.** Laravel 13, Filament 5, Sanctum, Shield. 44 rutas `Route::` en `routes/api.php`; Filament con `HeadlessApiTokenResource`, `OnboardingTourResource`, `ActivityResource`; portada Blade (`resources/views/sitio/portada.blade.php`). `package.json`: Vite 8, Tailwind 4, `driver.js`, `html5-qrcode` (sin React). Su frontend público es la PWA `calify-fit` (otro repo, ya Astro + React).
**Recomendación: (c).** Backend + paneles; nada que convertir. 0 planes.
**Lógica duplicada.** Casts `encrypted` en modelos (hallé `app/Models/WeightEntry.php:39`; el recuento de 7 modelos del inventario no lo verifiqué). Sin RUT ni hash propio. `app/Contracts/PersonaResolverInterface.php:16-23` declara `findByRut`/`existsByRut` solo como contrato. En el cliente, `calify-fit/src/services/photoVault.ts:17-18` (PBKDF2 310 000 iteraciones + AES-GCM 256) y `secureStore.ts` son la cripto del cliente: candidata a Wasm, con el mismo cuidado de compatibilidad de datos ya cifrados en dispositivos.

## Lo que no verifiqué

- No ejecuté builds, tests ni Caddy; todo es lectura estática.
- Comportamiento de Astro 7 frente a CSP estricta (`script-src 'self'` sin `unsafe-inline`), nombre del directorio de assets (`/_astro/` frente a `/assets/`) y compatibilidad de la Vite interna de Astro con Vite 8 + Vitest 5.
- Compatibilidad de `@astrojs/react` 5.0.7 (lock del preset) con Astro 7.4.x.
- Cuál de los dos repos ARCOP es canónico (inferido por tamaño, módulos y fecha, no por ejecución); `compose.yaml` y la CI de ambos no leídos.
- Diferencias entre la rama de integración y `main` en lead-finder, y entre `HEAD` y `develop` en los demás.
- El contenido de `packages/arcop-open/src/crypto.js`, `crypto-box.ts` y `crypto-stream.ts`, y de `passwords.py`.
- La API real del núcleo Rust/Wasm: el preset `rust-wasm` en `develop` solo trae `Preset.php` y `preset.json`; no pude leer sus funciones, así que «reemplazaría» es hipótesis.
- Los 27 sistemas Nuxt/Vue y los 8 Next del inventario: fuera del alcance de este informe.
