# Diagnóstico B2 — 5 repos MVP de Hefesto (solo lectura, 2026-12-06)

Método: `git -C`, `git archive origin/main` a scratchpad, `gh pr/run list`. Sin builds ni lectura de secretos.
Hallazgo transversal: **ninguno es Laravel** (0 `artisan`, 0 `composer.json`). El punto 1 (paquetes `hefesto/laravel-*`) y el
`BuscadorDePersonas` PHP de (2) no aplican tal cual; hay que decidir si se exige o se redefine para apps Node/Python.

## Las tres *-supabase-odoo (reservas, soporte, taller-v2.1)
(Solo existen 3 en el directorio y en la lista; no hay una cuarta en mvp/ con ese sufijo.)

- Copias casi idénticas de una plantilla (kit "taller"). En origin/main: 160/161/176 archivos; 158 rutas comunes entre reservas y soporte;
  129 de esas con blob idéntico y 29 distintas (taller vs reservas: 125 idénticos, 29 distintos).
  Lo idéntico: toda la infra (`ci.yml`, `components/ui` shadcn ~7.4k líneas, `next.config`, `vite.config`, `package.json`, `pnpm-lock`, Dockerfile portable,
  `scripts/*`, tests de CI/contraste/imagen/despliegue/portable).
- Lo que varía: `lib/domain.ts` (lógica de dominio: reservas 10.6 KB, soporte 12.6 KB; taller usa `lib/workshop*.ts` 7.7 KB + `app/api/workshop`),
  `app/page.tsx` (27/30/39 KB, la UI entera en un archivo), `app/api/service/route.ts`, `db/schema.ts` (solo cambia el nombre de tabla:
  `sqliteTable('reservas'|'soporte'...)`), `portable/*` (~9 KB, casi igual), migración drizzle, `catalogo.yaml`, README/docs, `tests/domain|zona-horaria|sla-bolsa|workshop`.
  Taller añade además un módulo Odoo (`odoo/hefesto_taller/` Python + XML), `tests/odoo-modulo`, `supabase.test`, `EMPEZAR-AQUI.txt`, `docs/API|TRASPASO`.
  Soporte añade `docs/ODOO-MIGRACION.md` y `tests/sla-bolsa`.
- Defecto de plantilla: el servicio Coolify, la migración Supabase (`202610130001_hefesto_taller.sql`) y `WORKSHOP_ID` se llaman "taller" en los tres
  ("en los cinco kits por compatibilidad del adaptador", catalogo.yaml:23). `package.json` name = `site-creator-vinext-starter`.
- Stack real (package.json origin/main): Next 16.3.4 sobre `vinext 1.0.0-beta.5` + Vite 8.0.13 + wrangler 4.92.0 (Cloudflare), React 19.2.6,
  Tailwind 4.2.1, TypeScript 5.9.3, drizzle-orm 0.45.2, zod 3.25.76, Node >=22.13, pnpm 11.25.0. En producción corre un servidor Node propio
  (`portable/server.mjs`, ~9 KB, `portable/Dockerfile`, `/health`) con Supabase PostgreSQL o SQLite en volumen. Odoo solo vía CSV/módulo de migración, no integración viva.
- Código propio (sin shadcn): ~2.75k líneas reservas, ~2.77k soporte, ~3.0k taller (ts/tsx/mjs/py/sh/sql; el TS está minificado en pocas líneas largas).
- Arranca: SÍ (no son esqueleto). Evidencia: CI en main verde (suite `node --test`, typecheck, lint, build portable, contrato Coolify, gitleaks),
  job "imagen" que construye y verifica el Dockerfile, run "Despliegue" success (47664418360 / 47664425638 / 47664432952, 2026-12-06 15:02Z). Pero
  `estado: imagen_verificada_sin_despliegue`, `url: null`, `coolify.estado_coolify: sin_alta` (GitHub App hefesto-coolify sin registrar, deploy keys
  desactivadas en la org): **no hay despliegue real**.
- Los 5 puntos (idénticos en los tres; archivo:línea en origin/main):
  1. Paquetes compartidos: FALTA. Catálogo: "acceso_hefesto: pendiente; no existe proveedor de identidad… laravel-acceso y laravel-mfa son paquetes de panel, sin OIDC" (catalogo.yaml:37). Auth actual = `ADMIN_PASSWORD` único.
  2. Privacidad / Ley 21.719: FALTA. catalogo.yaml:38 lo declara "no aplica" (búsqueda en navegador, sin servidor). Sin base legal, sin ARCOP, sin retención. Datos de clientes finales (RUT/contacto) sí se guardan.
  3. CI: HECHO. `.github/workflows/ci.yml:9-10` `permissions: contents: read`; `actions/checkout@3d3c42e5…ba90b1 # v7.0.1` y `setup-node@8fccf151…ce # v7.2.0` (SHA de 40). Verificar que `desplegar.yml` también (permissions en :36-37; 3 usos de checkout fijados).
  4. Despliegue: PARCIAL. Condición `github.repository == 'Hefesto-spa/<repo>' && ref == main` en `desplegar.yml:42` y `:100` (esta además exige `vars.COOLIFY_DESPLIEGUE=='true'`); la imagen se verifica, pero Coolify sin alta, sin URL.
  5. Interfaz: PARCIAL. Contraste 1.4.3/1.4.11 medido con test (`tests/contraste.test.mjs`), `lang="es"`, `focus-visible`. Marca: layout/brand dice "Hefesto" pero CSS propio minificado (`app/globals.css`, paleta verde propia, no la de Hefesto/Laravel); sin skip-link ni `prefers-reduced-motion`, sin auditoría de teclado/WCAG completa; UI en un `page.tsx` monolítico.
- PR y CI: sin PR abiertos. Reservas: #1-#4 mergeados; soporte: #1-#5; taller: #1-#4 (hoy 14:50-15:00Z "Transformación a Hefesto", "Interfaz AA", "Release"). Últimos runs en main: CI, Despliegue, CodeQL = success.
- Local vs origin: **las tres copias locales están desactualizadas**: reservas y taller en rama `plan/w3-kits-odoo-a-…` (1 adelante, 12 atrás de origin/main; diff 15-16 archivos, ~440 líneas);
  soporte en `feature/odoo-migracion-docs-clean-20261206` (0 adelante, 12 atrás; 30 archivos, 1070 líneas). Árbol limpio. Todo lo de transformación ya está en origin, no en el disco: trabajar sobre `origin/main`, no sobre estas copias. El commit local "publica cambios locales pendientes" (1 en reservas/taller) conviene verificar que ya está en origin antes de borrar.
- Recomendación: **UNIFICAR en un solo producto parametrizado** ("hefesto-kit-negocio" con dominio enchufable: taller/reservas/soporte). Porqué: ~80% idéntico, hoy cada arreglo (contraste, CI, imagen) se aplicó 3 veces (PR casi gemelos), y las diferencias reales son `lib/domain` + una UI + un módulo Odoo. No regenerar desde el scaffold Laravel: la lógica de dominio (reservas, SLA/bolsas de horas, taller) está probada en Node y no tiene equivalente PHP; reescribir en Laravel con `laravel-acceso/mfa/panel-base/ui` sería producto nuevo (~30+ tareas por app) y habría que decidirlo como estrategia, no como transformación.
  Estimación de tareas (unificación, ~10): 1) monorepo/plantilla con `dominio/<x>` y `catalogo.yaml` por kit; 2) extraer UI por dominio de los `page.tsx` monolíticos y separar de shadcn; 3) renombrar servicio/migración/WORKSHOP_ID genéricos; 4) corregir `package.json` name; 5) un solo CI/desplegar con matriz; 6) auth real (decidir OIDC/Authelia frente a ADMIN_PASSWORD único; también necesita MFA); 7) módulo de privacidad Node (base legal Ley 21.719, ARCOP, retención) + contrato `comoSeBusca()` HTTP; 8) tema Hefesto + WCAG completo (skip-link, reduced-motion, teclado, focus no tapado, 24x24); 9) alta en Coolify (desbloquear GitHub App) y despliegue verificado; 10) archivar los 2 repos sobrantes. Riesgo: Next 16 sobre `vinext` beta.5, base inestable; vigilar.

## hefesto-probanza
- Stack: Node >=20 puro, ESM `.mjs`, sin dependencias (`package.json` `dependencies: {}`), `node --test` propio (`tools/probar.mjs`). Ed25519 sobre manifiesto, cadena de recibos. `vendor/hefesto-anonimizador` (76 KB, manifest).
- "0 archivos de código en server/": **FALSO**. `server/index.mjs` existe (331 líneas, `createServer` de `node:http`, listen en `:312`). Quizá el contador no cuenta `.mjs`.
- Arranca: SÍ por diseño (cero deps, `npm start`). No lo ejecuté. Tests: 7 en `tests/`. Código propio ~(nucleo, mesa, puerta, panel, cli, config, tools, server) más 7 tests; sin framework ni build.
- Puntos: 1 FALTA (no es Laravel, y no tiene auth: sin guardas en server visibles); 2 PARCIAL-conceptual (es el eje de evidencia de consentimientos ARCOP; `docs/LIMITES.md` menciona Ley 19.800/19.628, no cita Ley 21.719 ni `BuscadorDePersonas`); 3 FALTA (`.github/` solo `copilot-instructions.md`; sin workflows ni runs); 4 FALTA (sin Dockerfile ni deploy); 5 FALTA (panel `panel/index.html`+`app.js`+`style.css` propios, sin marca ni auditoría WCAG).
- PR/CI: 1 PR mergeado (#1 anonimizar, a `develop`; `main` no lo tiene, `origin/develop` sí). Sin runs.
- Local vs origin: `main` = origin/main; origin/develop adelante (PR #1). Ramas locales sin publicar: `feature/ci-probanza`, `feature/transformacion-hefesto` (4 atrás), `plan/hefesto-probanza`; todas sin commits propios sobre el import. Solo `.gitignore` modificado (fin de línea, trivial).
- Recomendación: **TRANSFORMAR (no regenerar ni archivar)**. Es una librería/servicio sin deps, pequeña y de valor distintivo (evidencia de consentimientos); no encaja en scaffold Laravel. Tareas (~6): CI con SHA fijado y `contents: read`; Dockerfile + despliegue con condición `Hefesto-spa/*`; guarda de acceso al server (token/mTLS) antes de exponerlo; actualizar base legal a Ley 21.719 en LIMITES.md; tema Hefesto + WCAG del panel; mergear develop a main.

## hefesto-vault-onedrive-api-2fa-v3 (ZONA SENSIBLE)
- Stack: Python 3.13-slim (`api/Dockerfile`; `api/server.py` 202 líneas, `http.server` stdlib, sin framework), Authelia `authelia/authelia:4.39` (TOTP + WebAuthn, `default_policy: deny`, `two_factor`; configuration.yml.example:8,16,32,42), Caddy `caddy:2-alpine`, rclone `rclone/rclone:latest`, FileBrowser (UI), UI HTML/JS vanilla (43 líneas JS). Compose de 146 líneas. Código propio ~850 líneas (py/sh/js/html/yml) + 3 tests Python.
- Arranca: no verificable sin Docker (no corrido); es stack real, no esqueleto. Depende de montaje FUSE de OneDrive (`cap_add: SYS_ADMIN`, `/dev/fuse`, docker-compose.yml:11-12) y de un token de rclone.
- Puntos: 1 FALTA (Python; usa Authelia propio para 2FA, no `laravel-mfa`); 2 FALTA (sin módulo de privacidad ni Ley 21.719; guarda archivos de usuarios); 3 FALTA (sin workflows, sin runs; solo CodeQL "dynamic" default del 2026-12-04); 4 FALTA (compose local con Caddy; sin condición de repo ni Coolify); 5 PARCIAL (`ui/index.html:2-3` ya dice "Hefesto Vault", `lang="es"`, aria-label en brand; sin auditoría WCAG, iconos Unicode, sin verificación de contraste).
- Riesgos (sin leer valores): (a) `rclone/rclone:latest` sin fijar (docker-compose.yml:9,101) y FileBrowser por variable: supply chain, fijar por digest; (b) `SYS_ADMIN` + `/dev/fuse` en contenedor = amplia superficie de escape; aislar en host dedicado; (c) API con Bearer comparado por `hmac.compare_digest` sobre SHA-256 con longitud >=48 (server.py:61-68): bien, pero sin rate-limit ni rotación visibles; revisar si el token da escritura/borrado; (d) el repo tiene 5 `.env*.example`, `CREDENTIALS.md` y `check-secrets.sh`: asegurar que `.gitignore` excluye `.env*` reales (la copia local tiene `.gitignore` modificado, EOL; verificar que `!.env.*.example` no deje pasar reales) y escanear historial con gitleaks; (e) token OAuth de OneDrive de larga vida en `rclone.conf`: tratar como credencial de alto valor, cifrado en reposo y alertas; (f) sin trazabilidad/retención declaradas (Ley 21.719); (g) `replicate.sh` con replica a otro destino: confirmar cifrado en tránsito y minimización.
- PR/CI: 0 PR; un solo run (CodeQL). Local = origin/main; ramas locales `feature/transformacion-hefesto`, `feature/docs-dev-34…` sin publicar (la segunda es solo doc: "anota la versión fijada frente a upstream").
- Recomendación: **TRANSFORMAR con alcance acotado, en zona sensible (Codex/Opus, no MiniMax)**, o archivar si no hay cliente: es un conjunto de configuración sobre Authelia/rclone/FileBrowser, no un producto Laravel; "regenerar desde el scaffold" no aporta. Tareas (~8): CI con SHA/`contents: read` + gitleaks + `shellcheck` + los 3 tests; fijar imágenes por digest; hardening de contenedores (quitar `:latest`, `read_only`, `no-new-privileges`, mínimo de capabilities); auditoría de la API (rate-limit, scopes, logs sin tokens); política de datos Ley 21.719 + retención de respaldos; tema Hefesto + WCAG; despliegue Contabo con condición `Hefesto-spa/*` y verificación; decisión de César sobre si 2FA se queda en Authelia (probable) o se integra a un IdP común.

## Resumen de decisiones
| Repo | Veredicto | Tareas |
|---|---|---|
| probanza | transformar | ~6 |
| reservas+soporte+taller | unificar en un producto parametrizado y archivar 2 | ~10 (una vez) |
| vault | transformar acotado (sensible) o archivar | ~8 |
Pregunta abierta para César: ¿el criterio (1) y el `BuscadorDePersonas` se exigen a apps Node/Python, o se redefine el contrato (OIDC + contrato HTTP `comoSeBusca`)? Hoy ninguna cumple (1), y las supabase-odoo ya documentaron que no existe IdP al que conectarse.
