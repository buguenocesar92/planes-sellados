# Sistemas Next.js de Hefesto: estado, radiografía y veredicto (2026-11-14)

Entidad: Hefesto / KraftDo SpA. Análisis de solo lectura sobre los checkouts de `~/Dev/personal` (rutas `archivo:línea`
relativas a cada repo) y la API de GitHub con la cuenta `buguenocesar92`. No se ejecutó ningún test, build ni script, no se
abrió ningún `.env`, y no se leyó `~/Dev/muni`. Método de referencia: `hefesto-pos`
(`/tmp/ai-worktrees/hefesto-pos-claude-migracion-astro/docs/superpowers/specs/2026-11-14-migracion-astro-react-design.md`):
opción (a), Astro SSR con adaptador Node y la interfaz como isla React solo-cliente.
«No verificado» marca lo que no se leyó o no se ejecutó.

## Hallazgo principal

Los cinco repos `*-supabase-odoo` son **la misma aplicación** con distinto dominio (`lib/domain.ts` y `app/page.tsx`).
Lo mismo vale para las dos apps de `hefesto-distribuidora-y-mantenciones` (misma plantilla, sin `portable` distinto).
Todas tienen Next 16.3.4, React 19.2.6, Vite 8.0.13 y Drizzle 0.45.2; **una sola página (`app/page.tsx`, `'use client'`
en la línea 1) y una sola ruta de API (`app/api/service/route.ts`)**. No hay server actions, `after()`, `next/image` ni
middleware (la excepción es `hefesto-pos-source`, con `middleware.js`).

Lo que se despliega de verdad (Coolify, `compose.supabase.yaml` y `portable/Dockerfile`) **no ejecuta Next**: el
Dockerfile solo copia `app/page.tsx`, `app/globals.css` y `lib/` (`portable/Dockerfile:5-6`), compila una SPA con Vite
(`portable/frontend/main.tsx:3` importa `../../app/page`) y la sirve con `portable/server.mjs`, un servidor Node de 9 KB
con login, sesiones, CSP, rate limit y `/health`. La capa Next (`app/layout.tsx`, `app/api/service/route.ts`,
`app/chatgpt-auth.ts`, `next.config.ts`) existe solo para la publicación en ChatGPT Sites / Cloudflare, que el dueño
descartó. Migrar a Astro aquí es, en la práctica, **reemplazar `server.mjs` + Vite por un proyecto Astro SSR** y borrar
la capa Next. Es mucho más barato que el POS, y se hace una vez para toda la plantilla.

## Tabla resumen

| Repo | Último push (GitHub) | Estado | Veredicto | Planes estimados |
|---|---|---|---|---|
| `hefesto-arriendos-supabase-odoo` | 2026-10-27 | MVP vivo en forma de kit; el «port a Odoo» (`hefesto-arriendos-odoo`) es solo carpeta con docs y plan, sin código ni repo | **Migrar** (plantilla K) | 1 (tras K1) |
| `hefesto-cotizaciones-supabase-odoo` | 2026-10-27 | Igual; `hefesto-cotizaciones-odoo` es solo docs y plan | **Migrar** (plantilla K, con IVA al núcleo) | 1 (tras K1) |
| `hefesto-reservas-supabase-odoo` | 2026-10-27 | `hefesto-reservas-odoo` v0.1.0 existe con módulo Odoo 19, tests y CI (solo local, 404 en GitHub); sin desplegar | **Retirar** cuando el Odoo despliegue; congelar mientras | 0 (1 si se mantiene) |
| `hefesto-soporte-supabase-odoo` | 2026-10-27 | `hefesto-soporte-odoo`: en `main` solo docs/plan; el código está en ramas `wt/impl`, `wt/docs`, `wt/extract-seed` sin fusionar | **Retirar** tras fusionar y desplegar el port; congelar mientras | 0 (1 si se mantiene) |
| `hefesto-taller-v2.1-supabase-odoo` | 2026-10-27 | `hefesto-taller-odoo` tiene módulo y CI, pero su README dice «plan pendiente», «cómo usar: pendiente»; sin desplegar | **Retirar** tras desplegar `taller.hefesto.cl`; congelar mientras | 0 (2 si se mantiene) |
| `hefesto-distribuidora-y-mantenciones` (2 apps) | 2026-10-20 | `-distribuidora-odoo` y `-mantenciones-odoo` con importador, tests y CI; deploy «lo ejecuta César», sin verificar | **Retirar** tras desplegar los Odoo | 0 (2 si se mantiene) |
| `ordenia-docker-coolify-supabase` (+ `ordenia`) | 2026-11-01 | MVP activo (Coolify + Supabase); 8 rutas de API y auth real | **Migrar**; y **consolidar** los dos checkouts | 4 |
| `hefesto-pos-source` | 2026-10-17 | Variante antigua del POS 2.1 (Vinext + D1), sin CI, `.openai/hosting.json` de Sites | **Archivar** (superado por `hefesto-pos`) | 0 |

**Total a migrar hoy: 7 planes sellados** (K1 de plantilla más 1 para arriendos y 1 para cotizaciones, más 4 de Ordenia),
cada uno de ≤6 tareas. Si el dueño decide **no** completar los ports Odoo de reservas, soporte, taller, distribuidora y
mantenciones, se suman 1 + 1 + 2 + 2 = 6 planes más (ya con la plantilla hecha, cada app es un plan de copia y
adaptación; estimación, no verificada).

## ¿Cuáles están realmente reemplazados por Odoo?

El inventario dice que cuatro (taller, distribuidora, mantenciones, soporte) ya tienen un port cuyo README descarta la
lógica Next. Lo leído:

| Port | README dice | Evidencia en el repo | Conclusión |
|---|---|---|---|
| `hefesto-distribuidora-odoo` (privado, push 2026-10-17) | «La lógica de la Next.js (`hefesto-distribuidora/lib/domain.ts`) se descarta» (`README.md:4-5`); «este sandbox no tiene acceso a Coolify ni a Odoo live. El deploy lo ejecuta César» (`:15-16`) | 2 commits, 28 archivos, importador XML-RPC + tests + CI | Reemplazo **escrito pero no desplegado** (no verificado si hoy está vivo) |
| `hefesto-mantenciones-odoo` (privado, 2026-10-17) | Mismo texto (`README.md:5-6`, `:16-17`) | 2 commits, 28 archivos, tests, CI | Igual |
| `hefesto-taller-odoo` (privado, 2026-10-27) | «Port del taller… desde el ZIP»; «Plan de implementación: pendiente»; «Cómo usar: pendiente» (`README.md:14`, `:30`); demo con vida útil hasta abril de 2027 (`:8`) | 7 commits, módulo `hefesto_taller_core` (16 `.py/.xml`), CI | **Parcial**; el propio README admite que falta desplegar |
| `hefesto-soporte-odoo` (privado, 2026-10-17) | Sin README en `main` | `main` tiene solo `HANDOFF.md`, `docs/SPEC.md`, el plan y `requirements-dev.txt` (`git ls-tree`); el addon, importador y seed están en las ramas `wt/impl`, `wt/extract-seed`, `wt/docs` (publicadas en `origin`, sin fusionar). `HANDOFF.md` dice que Coolify «NO está instalado» al 2026-10-14 | **No reemplazado en `main`**; el supuesto del inventario solo se cumple en ramas |
| `hefesto-arriendos-odoo`, `hefesto-cotizaciones-odoo` | No existen como repos (404 en GitHub) | Carpetas locales con `docs/SPEC.md`, `MAPPING.md`, un plan y directorios vacíos | **No hay port**: no retirar la Next |
| `hefesto-reservas-odoo` (no estaba en el inventario como port) | «Kit self-hosted de agenda privada» v0.1.0 | 7 modelos, bats + unittest, CI; 404 en GitHub (solo local) | Reemplazo escrito; sin repo remoto |

Ningún port está confirmado en producción. «Reemplazado» significa hoy «hay código en otro repo que lo cubre», no «ya
corre». Retirar las Next solo cuando el Odoo correspondiente esté desplegado y verificado.

## Plantilla K: los repos `*-supabase-odoo`

### Radiografía común (leída en arriendos; cotizaciones, reservas, soporte y taller son estructuralmente idénticos)

- Next 16.3.4, React 19.2.6, App Router, `drizzle-orm` 0.45.2, Vite 8.0.13. Sin `@supabase/supabase-js`: Supabase se
  usa por REST con `fetch` y la clave de servicio (`portable/storage.mjs:3-6`).
- 1 página, 1 API, 8 a 10 archivos de test (arriendos 8, cotizaciones 8, reservas 9, soporte 9, taller 10; **no
  ejecutados**), CI con tests, `tsc`, lint, build portable, `coolify-check` y gitleaks (`.github/workflows/ci.yml:8-38`).
- Tamaño de código vivo: `app/page.tsx` 25-39 KB, `lib/domain.ts` 10-12 KB, `portable/server.mjs` 8,9-9,0 KB (en
  líneas larguísimas). `portable/dist/` está versionado (artefacto de build).
- Backend real: `portable/server.mjs` + SQLite (`node:sqlite`) o Supabase (tabla `jsonb` de un solo registro por
  instancia, `supabase/migrations/202610130001_hefesto_taller.sql`, RLS activa y sin políticas públicas).
- Auth: contraseña única de administrador (`ADMIN_PASSWORD`, mínimo 16 caracteres) con scrypt y sal aleatoria por
  arranque (`portable/server.mjs:16`), sesión por cookie con sha256 del token (`:9`, `:27`). La capa Next usa las
  cabeceras `oai-authenticated-user-*` de ChatGPT Sites (`app/chatgpt-auth.ts:11-25`).
- Lógica en el servidor: casi toda. `mutate(state, action, actor)` en `lib/domain.ts` (cotizaciones `:12-31`) valida y
  aplica cada acción sobre el JSON completo; el cliente solo envía acciones. Eso es lo que hay que conservar, y es TypeScript
  puro que importan tanto `server.mjs` (`:8`) como la ruta Next.
- Lo que se usa de Next: `next/headers` y `next/navigation` en `app/chatgpt-auth.ts:1-2`, `NextConfig` vacío
  (`next.config.ts`), `app/layout.tsx` (metadatos). Nada más.

### Lógica duplicada que el núcleo reemplazaría

| Qué | Dónde |
|---|---|
| IVA y totales, tasa variable con redondeo por línea | `hefesto-cotizaciones-supabase-odoo/lib/domain.ts:6` (`totals`), `:8` y `:15` (`taxRate` 19), `:16` y `:30` (editable 0-100) |
| IVA fijo a mano | `hefesto-taller-v2.1-supabase-odoo/lib/workshop-v1.ts:3` (`*1.19`) |
| RUT: es texto libre, sin validación en ningún repo | `lib/domain.ts:13` (cotizaciones), `:13` (arriendos), `workshop-v1.ts:10-11`, `workshop.ts:14`. El núcleo **agregaría** validación, no reemplaza código existente |
| Hash de contraseña propio | `portable/server.mjs:16, 27` en los cinco repos (scrypt de `node:crypto`, comparación con `timingSafeEqual`) |
| sha256 de tokens de sesión | `portable/server.mjs:9`; es de tokens de 256 bits, no de datos personales: **no es el patrón a reemplazar** |

El hash no es «casero» en el mal sentido: usa primitivas estándar de Node (scrypt + `timingSafeEqual`). El problema es de
modelo (una contraseña compartida, sin usuarios), no de criptografía. Si se migra, la autenticación de la plantilla pasa
a ser la decisión de fondo (ver abajo). No verificado: si el binding del núcleo soporta tasa variable y redondeo por
línea (el diseño del POS dice que solo expone RUT e IVA).

### Hallazgos de seguridad (comunes a los cinco)

1. `app/chatgpt-auth.ts:21-25` y `app/api/service/route.ts:9-10`: la identidad sale de cabeceras `oai-authenticated-user-*`
   sin verificar. Solo es seguro detrás del proxy de Sites; si esa capa Next se sirviera en otro host, cualquiera podría
   falsificar la cabecera y leer o modificar el estado de cualquier «owner». Hoy no se despliega así (el Dockerfile no la
   incluye), pero el código sigue ahí.
2. `portable/server.mjs:27` y `:39`: el límite de intentos de login se indexa por `req.socket.remoteAddress`. Detrás del
   proxy de Coolify todas las peticiones comparten IP, así que 10 intentos fallidos de cualquiera bloquean el login 15
   minutos a todos (denegación de servicio) y no hay límite por cliente real.
3. `portable/server.mjs:32`: el actor de toda acción es el texto fijo `'Administrador local'`. La auditoría
   (`audit` en `lib/domain.ts`) no distingue personas: choca con la exigencia de trazabilidad de la Ley 21.719 si hay
   más de un operador.
4. `portable/server.mjs:32` y `app/api/service/route.ts:10`: el mensaje de excepción se devuelve al cliente en las
   respuestas 400 (fuga menor de detalles internos).
5. `app/api/service/route.ts:10`: la comprobación de `Origin` solo se aplica si la cabecera viene (CSRF desde
   no-navegadores; el servidor portable sí la exige en `server.mjs:26`).
6. Copy-paste con riesgo de colisión: `compose.supabase.yaml:2` de arriendos llama `taller` al servicio, y la migración
   se llama `202610130001_hefesto_taller.sql` en todas las apps (misma versión en una base Supabase compartida; el README
   del taller dice que se aplica a mano por eso).
7. Secretos: no hay `.env`, llaves ni tokens en los archivos versionados de ninguno de los 8 repos (barrido con
   expresiones regulares; solo coinciden contraseñas de fixture en `tests/portable.test.mjs:2` y
   `tests/supabase.test.mjs:9`). gitleaks está en el CI.

### Veredicto y planes (plantilla K)

**Migrar arriendos y cotizaciones** (no tienen port Odoo real). Cotizaciones es el repo piloto por tener IVA.

- **K1, plantilla Astro del kit portable** (compartida por todos): proyecto Astro SSR (`@astrojs/node`, modo
  standalone) que importa `lib/domain.ts` sin cambios; endpoints `/api/login`, `/api/logout`, `/api/service`, `/health`
  portados de `server.mjs` (las funciones ya reciben `Request` y devuelven `Response`); middleware con la CSP con nonce y
  la comprobación de `Origin`; `portable/storage.mjs` intacto; `app/page.tsx` como isla `client:only="react"`. Incluye
  la corrección del límite de intentos (cabecera de proxy confiable configurada) y los tests de contrato `portable.test.mjs`
  corridos contra el servidor nuevo. Estimación 5-6 tareas (no verificado contra la versión de Astro que se fije).
- **Plan por app** (arriendos, cotizaciones): copiar la plantilla, ajustar el dominio, mover `Dockerfile` y compose,
  borrar `app/`, `next.config.ts`, `chatgpt-auth.ts`, `drizzle`/`db` de Sites, y `portable/dist`. 3-4 tareas cada uno.
  En cotizaciones, sustituir `totals` y el IVA por el núcleo solo si el binding lo permite (si no, queda en TS con test).
- Decisión previa pendiente del dueño: la autenticación. La opción conservadora es mantener la contraseña única con
  `scrypt` (como hoy); la «correcta» (usuarios y trazabilidad) no existe en Node y habría que construirla o llevar el
  producto a Laravel (fuera de esta estimación).

## `hefesto-reservas-supabase-odoo`

Estado: último push 2026-10-27, 369 KB, rama local `plan/w3-kits-odoo-a-…`, CI sí, 9 archivos de test. Radiografía y
hallazgos: los de la plantilla K (`lib/domain.ts` 10,7 KB). IVA y RUT: no se hallaron (RUT no aparece en el dominio).
Veredicto: **retirar**, cuando `hefesto-reservas-odoo` (v0.1.0, módulo Odoo 19 con tests y CI, solo local) se publique y
despliegue. Mientras, congelar. Si se mantiene: 1 plan con la plantilla.

## `hefesto-soporte-supabase-odoo`

Estado: último push 2026-10-27, 375 KB, CI sí, 9 tests. Radiografía: plantilla K (`lib/domain.ts` 12,6 KB, `page.tsx` 30
KB). Veredicto: **retirar tras** fusionar `wt/impl` (addon `hefesto_soporte`) en `main` de `hefesto-soporte-odoo` y
desplegarlo; el supuesto del inventario no se cumple todavía en `main`. Si se mantiene: 1 plan.

## `hefesto-taller-v2.1-supabase-odoo`

Estado: último push 2026-10-27, 399 KB, CI sí, 10 tests. Radiografía: plantilla K más `app/advanced.tsx` (`'use client'`,
`:1`) y dos módulos de dominio (`lib/workshop.ts`, `lib/workshop-v1.ts`), `page.tsx` 38,6 KB. IVA a mano en
`lib/workshop-v1.ts:3` (`total = round(suma*1.19)`). El repo incluye también un módulo `odoo/hefesto_taller`
y `migration/prepare_odoo.py` (CSV): su README admite que no hay conexión activa a Odoo ni instalación real verificada.
Veredicto: **retirar** cuando `taller.hefesto.cl` (Odoo 18, `hefesto-taller-odoo`) esté desplegado; hoy este repo es
la única versión ejecutable. Si se mantiene: 2 planes (por `advanced.tsx` y los dos dominios).

## `hefesto-distribuidora-y-mantenciones`

Estado: último push 2026-10-20, 401 KB, **sin workflow de CI** (solo `scripts/coolify-check.sh` y hooks), 2 archivos de
test por app (`domain.test.mjs`, `portable.test.mjs`). Dos apps con la misma plantilla K: distribuidora (`page.tsx` 40 KB,
`domain.ts` 14 KB) y mantenciones (36 KB, 12 KB). IVA a mano: `hefesto-distribuidora/lib/domain.ts:5`
(`total = Math.round(net(o)*1.19)`), usado en `:7` para la deuda del cliente; en mantenciones no hay IVA. RUT: texto
libre (`:18`). Hallazgos: los de la plantilla (`portable/server.mjs:20` es el límite por IP; `:12` el scrypt).
Veredicto: **retirar** tras desplegar `hefesto-distribuidora-odoo` y `hefesto-mantenciones-odoo` (ambos con README que
descarta explícitamente la lógica Next; deploy pendiente). Si se mantienen: 2 planes (uno por app).

## `ordenia-docker-coolify-supabase` (y su par `ordenia`)

Estado: último push 2026-11-01, 137 KB en GitHub, CI sí (`.github/workflows/ci.yml`, con `.gitleaks.toml`), 13 archivos
de test (RLS, seguridad, WhatsApp, respaldo, accesibilidad; **no ejecutados**). README: «versión portable del panel de
Ordenia», Next en Node con Supabase Auth y Postgres; MVP en Coolify con Supabase.

Radiografía: Next 16.3.4, React 19.2.6, App Router, 3 páginas (`app/page.tsx`, `app/login/page.tsx`,
`app/reset-password/page.tsx`), **8 rutas de API** (`entries`, `classify`, `rules`, `connections`, `vault`, `ingest`,
`health`, más `auth/confirm`), ~81 KB de código vivo. Usos de Next que cuestan migrar:

- `proxy.ts` (middleware de Next 16): CSP con nonce por petición, comprobación de `Origin` (`:17-20`), refresco de
  sesión de Supabase (`:22-25`) y matcher con `missing` de prefetch (`:29`).
- Server action de login: `app/login/actions.ts:1` (`'use server'`; `authenticate`, `updatePassword`, `signout`) con
  `next/headers`, `next/navigation`, rate limit y redirecciones con mensajes.
- Sesión Supabase por cookies con `@supabase/ssr` sobre `next/headers`: `lib/supabase/server.ts:2-9`, `app/auth.ts`.
- `app/auth/confirm/route.ts` (`NextResponse`), `app/layout.tsx:2` (`next/headers`, nonce).
- 4 componentes cliente (`dashboard.tsx` 16 KB, `connections-panel.tsx`, `secure-capture.tsx`, `category-browser.tsx`).
- Datos: `pg` + Drizzle con RLS por usuario (`withUser`, `db/index.ts`); el webhook resuelve titulares por funciones
  `SECURITY DEFINER` (`app/api/ingest/route.ts:2-7`). Sin `after()` ni `next/image`.
- Lo que más cuesta: la **sesión de Supabase y el nonce de CSP** repartidos entre proxy, layout, acciones y rutas.
  Las rutas de API ya usan `Request`/`Response` estándar y se portan casi mecánicamente.

Lógica duplicada: `lib/hash.ts:1` (sha256 por WebCrypto) hashea el bearer de n8n (`app/api/ingest/route.ts:8`, comparando
dos hashes) y el código de vinculación de WhatsApp (`:8`). No hay RUT ni IVA (RUT/IVA no hallados). El sha256 no se
aplica a datos personales: no es un reemplazo para el núcleo.

Hallazgos de seguridad: ninguno grave. El rate limit es en memoria por proceso, documentado
(`lib/rate-limit.ts:1-3`; no escala a réplicas). `clientIp` toma la última entrada de `X-Forwarded-For`
(`lib/rate-limit.ts:20`), correcto detrás de un solo proxy. `/api/ingest` queda fuera de la comprobación de `Origin`
(`proxy.ts:17`) pero exige el bearer y límite de tasa. Sin secretos versionados. Ordenia trata mensajes y teléfonos:
la pseudonimización antes de n8n/IA y la base de licitud (Ley 21.719) no se revisaron aquí (no verificado).

Estado local: `ordenia` y `ordenia-docker-coolify-supabase` apuntan al **mismo remoto**
(`buguenocesar92/ordenia-docker-coolify-supabase`) y están en ramas distintas (`plan/ordenia-w4-2026-10-20` en 229 MB con
`node_modules`; `plan/ordenia-docker-coolify-supabase-w4-2026-10-20`), ambos con archivos modificados sin commitear por
otra sesión (no se tocaron). Veredicto de consolidación: dejar un único checkout; no verificado cuál contiene trabajo
no publicado.

Veredicto: **migrar**. Estimación en 4 planes sellados:

1. Proyecto Astro SSR Node con layout, CSP con nonce y comprobación de `Origin` en middleware; `/health`; contrato de
   cabeceras con los tests existentes (`security-headers`, `app`).
2. Sesión Supabase con `@supabase/ssr` en middleware y helpers de Astro; login, recuperación y `auth/confirm` como
   endpoints/formularios (sin server action); tests de `login-mensajes` y límites.
3. Portar las 7 rutas de API (`Request`/`Response`, casi mecánico) con RLS y `ingest`; tests `rls`, `whatsapp`, `rol-aplicacion`.
4. Las 4 islas React (`client:load`/`client:only`), páginas, accesibilidad (`accesibilidad.test.mjs`) y corte del Dockerfile y
   compose de Coolify.

## `hefesto-pos-source`

Estado: último push 2026-10-17, 228 KB, **sin CI**, 4 archivos de test. README: «Hefesto POS 2.1… aplicación privada de
demostración»; usa el runtime de Sites y el starter Vinext/Workers con D1 (`.openai/hosting.json` identifica el Site de
origen). Es el antecesor de `hefesto-pos`; estructura casi idéntica (`app/page.tsx` 38,8 KB, `components/operations.tsx`
18 KB, `lib/pos.ts` 9,5 KB, `lib/advanced.ts` 8 KB, `app/api/pos/route.ts`). IVA: no hallado (el POS nuevo lo maneja en
otra parte). RUT: libre (`lib/pos.ts:3`, `:20`; `lib/advanced.ts:15`).

Hallazgos: `middleware.js:36-47` compara el token con un bucle manual que sale antes si las longitudes difieren (filtra la
longitud), contra lo que dice el comentario de `:12-15`; protege solo `/api/pos` con un bearer único. Con
`app/chatgpt-auth.ts` el resto del sitio confía en cabeceras de Sites (hallazgo 1 de la plantilla K).

Veredicto: **archivar** (superado por `hefesto-pos`, que ya tiene su propio diseño de migración). No migrar.

## Planes y orden sugerido

1. K1 (plantilla Astro del kit portable), con la decisión de autenticación tomada antes.
2. Plan arriendos y plan cotizaciones (sobre K1).
3. Ordenia: 4 planes, independiente de K1 y puede ir en paralelo.
4. Cuando los Odoo estén desplegados y verificados: archivar reservas, soporte, taller, distribuidora y mantenciones
   y `hefesto-pos-source`. Hasta entonces, sin trabajo nuevo en esas Next.

Pendiente de verificar (no leído o no ejecutado): suites de test y CI (ninguno se corrió), estado vivo de Coolify y de los
Odoo desplegados, que el binding del núcleo admita tasa de IVA variable, quién tiene el trabajo sin publicar en los dos
checkouts de Ordenia, y el repo remoto de `hefesto-reservas-odoo`.
