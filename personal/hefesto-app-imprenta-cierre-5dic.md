# hefesto-app-imprenta: cierre (6-dic-2026)

Repo: Hefesto-spa/hefesto-app-imprenta
Estado inicial: rama `feature/cierre-api-ci-imprenta` ya publicada por una sesión anterior con la API construible (artisan, public/index.php, storage, tinker ^3.0, composer.lock con Composer 2.11.3, migraciones corregidas, 30 fallos conocidos documentados), sin PR. **No había CI** (no existía `.github/workflows`). Web: 6 errores TS, sin lockfile ni `@types/node`.
Qué hice:
- Web: corregí los 6 errores de tipo, que eran defectos reales: el enlace del panorama iba a `/pedidos/undefined` (la API no mandaba `id`; ahora sí), la columna cliente leía `cliente_nombre` (no existe), la lista de pedidos cargaba los items sin `cantidad_unidades` (suma de piezas `NaN`), producción leía `.aprobado` y `.cantidad` de un texto, y la clave de fila de merma podía ser `null`. Sin `any`, `!` ni `@ts-ignore`. Rojo: 6 TS; verde: `npm run typecheck` → 0.
- `@types/node` + `web/package-lock.json` (generado con npm 11; npm 10 cae con `Cannot read properties of null (reading 'edgesOut')` al resolver, pero `npm ci` con el lock funciona en Node 22).
- `scripts/install-ci.sh [api|web]` y `.github/workflows/ci.yml`: gitleaks 8.30.1 (binario verificado por sha256), API en PHP 8.4 (el lock lo exige) con PostgreSQL 18.6 pinneado por digest, rol creado con `deploy/postgres/inicializar-rol.sh`, migraciones y suite comparada con `api/tests/fallos-conocidos.txt`; web con `npm run typecheck`; agregador «CI listo». Acciones fijadas por sha de 40 caracteres, `permissions: contents: read`.
PR: #2 https://github.com/Hefesto-spa/hefesto-app-imprenta/pull/2   Merge develop: 7ce54896b2e4f773c27bc9ed98e3b92cf45f6a74   Release main: #3, 71231a745baf2dd79e02366cfbf6ee7ce8532e57
CI: verde en el PR #2 y en la release #3 (gitleaks, api, web, CI listo, CodeQL). En el log: `Laravel Framework 13.45.0`; `[comparar] pruebas: 50 | pasan: 20 | no pasan: 30 | conocidos: 30` → sin fallos nuevos.
Producción: no despliega desde GitHub (el único workflow es `ci.yml`).
Qué quedó a medias:
- 30 pruebas de la API en la lista de fallos conocidos (G1-G4 en docs/ESTADO-REAL.md): deuda de las pruebas (sin RefreshDatabase o sin contexto de empresa) y un defecto de tipo en CalculadoraDeMerma.
- `npm run build` falla con Nuxt 4.6.2 y las dependencias de hoy: `[INVALID_EXTERNAL_ID] "node_modules/unctx/dist/index.mjs" is imported as an external by "node_modules/nuxt/dist/app/internal/context.js", but is already an existing non-external module id.` La CI no construye la web y la imagen de `deploy/web/Dockerfile` no construye hasta resolverlo (probablemente subir Nuxt; no lo hice para no mover dependencias).
- La pantalla de producción nunca carga la lista de piezas desde la API (el selector queda vacío): producto pendiente.
- Aviso de `nuxt typecheck`: `vue-router 4` no trae `volar/sfc-route-blocks` (Nuxt 4.6 espera `vue-router 5`).
