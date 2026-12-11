# Calify & Fit: estado real y ruta (2026-11-14, solo lectura)

Entidad Hefesto, cuenta `buguenocesar92`. Hechos verificados con `gh`, `git ls-remote`/`git` local y un `curl -sI` a la raíz pública. No se abrió `.env`, llaves ni sops, no se tocó ningún PR ni servidor.

## Correcciones al contexto recibido (importante)

- **PWA: el rescate YA se fusionó y publicó.** PR #1, #2 y #3 figuran MERGED. `origin/main` = `4e86a97` ("Merge pull request #3 ... rescate/main-local-20261114"). El `main` local (`5fa4c6d`) está **detrás 10, adelante 0** de `origin/main`: el checkout local está desactualizado, no el remoto.
- El único PR abierto de la PWA es el #4 (borrador); su base es `bugfix/claude-promesa-boveda` (la rama del PR #1, ya fusionada), no `rescate/...`.
- **API: el PR #7 está mal encadenado** (ver sección 1).

## 1. Ramas y PR

### PWA `buguenocesar92/calify-fit` (rama por defecto `main`)

| Rama remota | Último commit |
|---|---|
| `main` | `4e86a97` merge del PR #3 |
| `rescate/main-local-20261114` | `96ea4e9` merge del PR #2 |
| `bugfix/claude-promesa-boveda` | `161a2d1` |
| `feature/codex-boveda-nucleo` | `e13f0ce` (docs: diseño de la bóveda) |
| `bugfix/claude-cve1114-astro` | `84143b8` (ya fusionada vía #2; rama sin borrar) |

| PR | Estado | Ruta | Checks |
|---|---|---|---|
| #1 avisos veraces, KDF 600 000, restauración copia cifrada | MERGED | `bugfix/claude-promesa-boveda` -> `rescate/...` | build OK, Cloudflare Pages OK |
| #2 astro 7.4.12 (2 GHSA) | MERGED | `bugfix/claude-cve1114-astro` -> `rescate/...` | OK |
| #3 release rescate | MERGED | `rescate/...` -> `main` | build OK, Cloudflare Pages OK |
| #4 cifrado en dispositivo con núcleo Wasm | **OPEN, borrador**, MERGEABLE | `feature/codex-boveda-nucleo` -> `bugfix/claude-promesa-boveda` | build OK, Cloudflare Pages OK |

Sin protección de ramas en `main`.

### API `buguenocesar92/calify-fit-api` (rama por defecto `main`)

`main` = `develop` = `7fc0f88` (esqueleto del scaffold). `feature/backend-api` (`f3ba15b`) está 9 commits por delante de `develop` (73 archivos: tablas, rutas `/api`, Sanctum, CORS, tipos generados, tests). Local sin publicar: `feature/codex-sync-opaco` (`ffe3128`, 5 commits propios sobre `feature/codex-consentimiento-salud`).

| PR | Estado | Ruta | Checks |
|---|---|---|---|
| #5 promesa de conocimiento cero | MERGED | `bugfix/claude-promesa-api` -> `feature/backend-api` | sin checks |
| #7 consentimiento de salud | **OPEN, borrador**, MERGEABLE | `feature/codex-consentimiento-salud` -> `bugfix/claude-promesa-api` | sin checks |
| #6 laravel 13.42.0 (CVE-2026-128083) | OPEN | `bugfix/claude-cve1114-laravel` -> `develop` | Pint+Pest FAIL, Playwright E2E FAIL; Trivy, gitleaks, SBOM, política OK |
| #1 a #4 dependabot (acciones) | OPEN | -> `develop` | mismos dos FAIL que #6 |

Hallazgo: `bugfix/claude-promesa-api` ya está dentro de `feature/backend-api` (PR #5). Como el #7 apunta a esa rama vieja, **fusionar #7 no lleva el consentimiento a `feature/backend-api`**: hay que cambiarle la base a `feature/backend-api`. Los fallos Pint+Pest y E2E aparecen también en los PR de dependabot sobre `develop` (esqueleto), así que son del esqueleto y no del cambio de Laravel (no se investigó la causa).

### Árbol

```mermaid
flowchart TD
  subgraph PWA[calify-fit]
    M[main 4e86a97 PRODUCCION?] --- R[rescate/main-local 96ea4e9 fusionada #3]
    R --- A[bugfix/claude-cve1114-astro fusionada #2]
    R --- B[bugfix/claude-promesa-boveda 161a2d1 fusionada #1]
    B --> C[feature/codex-boveda-nucleo e13f0ce PR #4 borrador]
  end
  subgraph API[calify-fit-api]
    D[main = develop 7fc0f88 esqueleto] -.9 commits.-> E[feature/backend-api f3ba15b]
    E --- F[bugfix/claude-promesa-api fusionada #5]
    F --> G[feature/codex-consentimiento-salud PR #7 borrador, base equivocada]
    G --> H[feature/codex-sync-opaco local sin publicar]
    D --> I[bugfix/claude-cve1114-laravel PR #6 CI rojo]
  end
```

## 2. Qué despliega qué

### PWA

- **Despliegue real: integración Git nativa de Cloudflare Pages** (proyecto `calify-fit`). Evidencia: cada PR y cada push muestran el check "Cloudflare Pages" con "Deployed successfully" y URL `*.calify-fit.pages.dev`; el commit `4e86a97` de `main` tiene su despliegue. No hay `wrangler.toml` versionado (solo `.wrangler/` local, ignorado).
- **Cada rama y PR genera una vista previa pública**, con URL por rama (alias) y por commit:
  - PR #1: `https://bugfix-claude-promesa-boveda.calify-fit.pages.dev`, `https://b1d2d120.calify-fit.pages.dev`
  - PR #4: `https://feature-codex-boveda-nucleo.calify-fit.pages.dev`, `https://d4f1dc72.calify-fit.pages.dev`
  - `main` 4e86a97: `https://4774d628.calify-fit.pages.dev`
  Las vistas previas son públicas salvo que Cloudflare Access las proteja (no verificable desde el repo).
- **Rama de producción en Pages: no figura en el repo ni en la API de GitHub.** Lo que lo indica: `.github/workflows/pages.yml` ordena `pages deploy ./dist --project-name=calify-fit --branch=main`, el dominio `https://calify.hefesto-studio.cl` y `https://calify-fit.pages.dev` responden 200, y el bundle servido contiene los 600 000 iteraciones PBKDF2 del rescate (se confirmó con el JS público). Conclusión: producción = `main`, ya con el rescate. Confirmación definitiva requiere mirar Settings > Builds del panel de Cloudflare (lo debe hacer el dueño).
- **`pages.yml` está roto**: usa `secrets.CLOUDFLARE_API_TOKEN` en un `if` de job, que Actions no permite; todos sus runs fallan en 0 s con "workflow file issue". No es lo que despliega. Tampoco hay secretos ni variables de Actions definidos en el repo. `ci.yml` (check + vitest + build) corre en push y PR y está verde.
- Hay conflicto de intención: el workflow dice construir con `PUBLIC_*` de Actions, pero la compilación real la hace Cloudflare con las variables de entorno de su propio panel (no visibles).

### API

- Workflows: `ci.yml`, `supply-chain.yml`, `preview.yml` (PR, build de verificación), `desplegar.yml`, `migrar.yml`.
- `desplegar.yml` se dispara con push a `main` (ignora `docs/**` y `*.md`) o a mano, y construye/levanta en la **isla Docker rootless `isla-califyfitapi` de Contabo**, con runner self-hosted `[self-hosted, isla-califyfitapi]`, environment `produccion`. Solo corre si la variable de repo `DESPLIEGUE_ISLA == 'true'`. **No hay variables de Actions ni environments en el repo** => hoy fusionar a `main` no despliega nada. Las migraciones nunca son automáticas: `migrar.yml` es manual y exige escribir MIGRAR.
- Fusionar a `feature/backend-api` o `develop` no despliega nada.

## 3. Modo actual de la PWA en producción

- Código (`src/services/api.ts`): modo `mock` salvo que `PUBLIC_API_MODE === 'live'`; la URL sale de `PUBLIC_API_BASE_URL`.
- **Evidencia en el bundle publicado en `calify.hefesto-studio.cl`:** `apiUrl=""` y ninguna aparición de `api-calify`. Es decir, se compiló sin URL de API: **funciona solo en local, sin servidor** (datos en el navegador). El selector mock/live de "Mis metas" permite a una persona apuntar manualmente a un API; el CSP es `connect-src 'self' https:` (permite cualquier https).
- El API prevista, `https://api-calify.hefesto-studio.cl` (valor por defecto del workflow), responde **404** (`curl -sI`): no hay API desplegada.

## 4. Qué pasaría al fusionar

(a) `rescate/main-local-20261114` -> `main`: **ya ocurrió** (PR #3, 11:34 UTC). Cloudflare desplegó `4e86a97`. Trajo 10 commits al remoto desde el local anterior: PBKDF2 a 600 000 y re-cifrado al desbloquear, copia cifrada v2 con integridad y restauración, aviso veraz de qué viaja al servidor, bloqueo del álbum antes de validar parámetros, astro 7.4.12. Ya está en producción (se verificó en el bundle). Nada pendiente en este paso.

(b) PR #1: ya fusionado, solo hacia `rescate`.

(c) **PR #4** (hoy): al fusionarse a `bugfix/claude-promesa-boveda` solo mueve esa rama (ya fusionada; el cambio **no llega a `main`**) y genera una vista previa, sin tocar producción. Para llegar a `main` hay que **retargetearlo a `main`**; entonces despliega a producción el cifrado con núcleo Wasm. Es borrador y falta revisión criptográfica humana.

API: PR #5 ya fusionado. Fusionar `feature/backend-api` a `develop` no despliega nada; llevarlo a `main` activaría `desplegar.yml` solo si existe `DESPLIEGUE_ISLA=true` (hoy no existe, y la isla/runner no existen según el contexto).

## 5. Lista «listo para usuarios reales»

| Punto | Estado | Evidencia |
|---|---|---|
| Cifrado en el dispositivo | **En curso** | Álbum de fotos AES-GCM + PBKDF2 600 000 en producción; PR #4 (bóveda con núcleo Wasm) abierto en borrador |
| Corrección de generación al cambiar contraseña | En curso | dato del contexto; sin rama ni PR propio visible |
| Sincronización servidor que no puede leer | Servidor: en revisión local, sin publicar (`feature/codex-sync-opaco`); cliente: planificación | rama local `ffe3128`; `docs/superpowers` en PWA sin rastrear |
| Consentimiento | Servidor: PR #7 borrador con base equivocada; cliente: planificación | PR #7 |
| Pagos | Falta (en diseño) | sin código ni rama |
| Despliegue del API | **Falta** | `api-calify.hefesto-studio.cl` 404; `DESPLIEGUE_ISLA` sin definir |
| Base de datos | Falta en producción | el esquema existe en `feature/backend-api` (migración `create_calify_tables`); no hay instancia |
| Respaldos | Documentados, sin activar | `docs/RESPALDOS-RECUPERACION.md`; el respaldo lo hace el host de la isla, que no existe |
| Dominio | Hecho (PWA) / Falta (API) | `calify.hefesto-studio.cl` 200; `api-calify...` 404 |
| Política de privacidad y términos | **Falta** | `src/pages` solo tiene `index.astro`; mencionados solo en docs como pendiente; `VALIDACION-Y-PENDIENTES.md`: "legal pendiente" |
| Revisión criptográfica humana | Falta | no hecha |
| Pruebas en teléfono real | Falta | no hechas |
| Accesibilidad | Hecho (automatizado) | e2e con axe pasa; falta auditoría humana/lector de pantalla |
| Lighthouse | Hecho (medido) | `docs/lighthouse`, commit "Medir Lighthouse con compuerta" |

## Orden de fusión recomendado

1. **API (PWA no depende de esto todavía).** Cambiar la base del PR #7 a `feature/backend-api` y esperar revisión; sin efecto en producción.
2. **PWA PR #4**: sacar de borrador tras revisión criptográfica humana; retargetear a `main`. **Toca producción** (Cloudflare Pages -> `calify.hefesto-studio.cl`): requiere al dueño. Antes, probar la vista previa `feature-codex-boveda-nucleo.calify-fit.pages.dev` en un teléfono real.
3. **API: `feature/backend-api` -> `develop`**, tras dejar verde el CI del esqueleto (Pint+Pest y E2E fallan hoy también en dependabot) y fusionar PR #6 (CVE de Laravel). Sin efecto en producción.
4. **Publicar `feature/codex-sync-opaco`** como PR sobre el #7 y fusionar en cadena.
5. **Crear la isla `isla-califyfitapi`** (infra-contabo, `make apply TAGS=islas`), definir `DESPLIEGUE_ISLA=true` y entorno `produccion`: **toca producción, requiere al dueño** (VPN/WireGuard, secretos en sops).
6. **API: `develop` -> `main`** dispara `desplegar.yml` (construye y levanta en la isla); migraciones con `migrar.yml` manual y respaldo previo. **Toca producción, requiere al dueño.**
7. **PWA: poner `PUBLIC_API_MODE=live` y `PUBLIC_API_BASE_URL`** en las variables de Cloudflare Pages y relanzar. Es lo único que conecta la PWA al servidor. **Toca producción, requiere al dueño.** Solo después de consentimiento en cliente, sincronización cliente, política de privacidad y términos.
8. Borrar o arreglar `pages.yml` (deploy duplicado y roto) y sincronizar el `main` local de la PWA (`git pull`).
