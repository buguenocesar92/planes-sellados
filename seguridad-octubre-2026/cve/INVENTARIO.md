# Inventario de CVE: Municipalidad de Graneros (fase 2b, paso 0)

Fecha: 2026-10-26. Solo lectura. Medido sobre **origin/develop** (o **origin/main** si el repo no tiene develop), extrayendo
los manifiestos con `git show origin/<rama>:<ruta>` a `/tmp/claude-1000/cve-work` (no se tocaron checkouts ni se crearon
worktrees). Commits medidos: `/tmp/claude-1000/cve-work/branches.txt` (copiado abajo).

Herramientas: Composer 2.8.9 (`composer audit --locked [--no-dev]`), npm 10 / Node 22.23.2 (`npm audit --package-lock-only
[--omit=dev]`), pip-audit 2.10.1 vía `uvx` (PyPI). Salidas crudas en este directorio:
`<repo>[_<subdir>]-php.json` / `-php-nodev.json`, `-node.json` / `-node-omitdev.json`, `-python*.json`.

## Hallazgos

Orden: severidad y después si llega a producción. "Prod" = aparece con `--no-dev` / `--omit=dev` o en el lock de runtime.

| Repo (rama) | Ecosistema | Paquete | Versión actual | Advisory | Severidad | ¿Llega a producción? | Versión que lo corrige |
|---|---|---|---|---|---|---|---|
| venta-puestos/app (main) | Node | jspdf | 3.0.3 | GHSA-wfv2-pwc8-crg5 (HTML injection en ventana nueva), GHSA-f8cm-6447-x5h2 (LFI, solo Node) + 8 altos/moderados (PDF/Object injection, DoS) | **crítica** | **sí, bundle del navegador** (Firebase Hosting, deploy en push a main) | > 4.2.0 (mayor) |
| venta-puestos/app (main) | Node | astro | 5.15.3 | GHSA-26w7-cxv4-gfx2 (RCE en optimización AVIF) + 17 más (XSS, SSRF Host header, bypass de auth en middleware) | **crítica** | dependencies, pero `output: "static"`: corre solo en el build (runner self-hosted del Xeon); los XSS/SSRF de server islands/middleware no aplican a un sitio estático | ≥ 7.3.2 (mayor; 7.2.8 cierra el crítico) |
| venta-puestos/app (main) | Node | dompurify (override fijo) | 3.3.0 | GHSA-mrv2-3pqr-j5jr (alta) + ~20 bypass del sanitizador (moderadas/bajas) | alta | **sí, navegador** (vía jspdf) | ≥ 3.4.17 |
| venta-puestos/app (main) | Node | @grpc/grpc-js (vía firebase/firestore) | 1.9.16 | GHSA-m9gg-hp2v-232j, GHSA-f596-whhp-79r4 | alta | dependencies; en el navegador Firestore no usa gRPC (afecta a usos server-side) | ≥ 1.13.6 (sube con firebase) |
| venta-puestos/app (main) | Node | rollup (override fijo) | 4.52.5 | GHSA-mw96-cpmx-2vgc (escritura arbitraria por path traversal) | alta | solo build | ≥ 4.59.0 |
| venta-puestos/app (main) | Node | sharp | 0.34.5 | GHSA-f88m-g3jw-g9cj, GHSA-rgj7-g3m4-5g8c, GHSA-wq5f-xc86-pv6w (libvips/libheif/librsvg) | alta | solo build | ≥ 0.35.5 |
| venta-puestos/app (main) | Node | zod (vía astro) | 3.25.76 | GHSA-mrhx-c7xc-m3w5 (agotamiento de memoria) | alta | solo build | ≥ 4.6.6 (mayor, viene con astro) |
| venta-puestos/app (main) | Node | vite, @vitejs/plugin-react, @astrojs/react, vitefu, @rollup/pluginutils, zod-to-* | varias | transitivas de rollup/zod | alta | solo build | suben con astro/rollup |
| venta-puestos/app (main) | Node | postcss-selector-parser (vía tailwindcss 3) | 6.1.4 | GHSA-rj75-hqrm-r3gf (complejidad cuadrática) | moderada | solo build | ≥ 6.1.5 |
| seguridad-graneros (feature/mfa-unificado, worktree `seguridad-graneros-mfa`; **no es develop**) | Node | follow-redirects (vía axios) | 1.16.0 | GHSA-q3jh-wrc6-jgq8, GHSA-8r9p-f939-6h3c (fuga de credenciales cross-origin) | alta | `--omit=dev` sí, pero en el navegador axios usa XHR (follow-redirects es solo Node); rama no desplegada | ≥ 1.16.1 |
| seguridad-graneros (feature/mfa-unificado) | Node | vite (+ @inertiajs/vite, @tailwindcss/vite, laravel-vite-plugin, @vitejs/plugin-react) | 7.3.6 | GHSA-587h-7wmj-h5pm (alta, launch-editor), GHSA-rq7h-c2jc-7f22, GHSA-r825-w8mm-5pxw, GHSA-698v-4r3x-3vcv, GHSA-9jrq-w75r-8gcw | alta | solo build/dev server | > 7.3.6 |
| seguridad-graneros (feature/mfa-unificado) | Node | undici (vía jsdom) | 7.29.1 | GHSA-xjj6-f33q-929c (alta), GHSA-4qv8-2p9j-2685, GHSA-f72v-6w45-q472 | alta | no (dev) | ≥ 7.30.1 |
| seguridad-graneros (feature/mfa-unificado) | Node | @vitest/mocker / vitest | 4.1.11 | GHSA-qxg6-89mg-rqv8, GHSA-xp26-3454-mjgp | moderada | no (dev) | ≥ 4.1.12 |
| seguridad-graneros (feature/mfa-unificado) | PHP | livewire/livewire | v4.4.7 | PKSA-xhv3-nr94-h8db (salto de autorización en `#[Authorize]`) | moderada | sí en esa rama (`--no-dev`); develop ya tiene v4.4.8 | ≥ 4.4.8 |
| seguridad-graneros (feature/mfa-unificado) | PHP | symfony/yaml | v8.1.1 | PKSA-xz3r-9gp4-4m1z / CVE-2026-109413 (recursión sin límite) | sin severidad | no (dev) | ≥ 8.1.6 |
| laravel-muni-mfa (lock local, paquete) | PHP | livewire/livewire | v4.4.7 | PKSA-xhv3-nr94-h8db | moderada | **no por sí mismo**: el lock de un paquete no se despliega; `require` es `^4.0` y todos los sistemas consumidores auditan limpio | ≥ 4.4.8 |
| laravel-muni-shared (lock local, paquete) | PHP | livewire/livewire | v4.4.7 (require-dev) | PKSA-xhv3-nr94-h8db | moderada | no (dev del paquete) | ≥ 4.4.8 |
| laravel-centinela (lock local, paquete) | PHP | livewire/livewire | v4.4.7 (require-dev) | PKSA-xhv3-nr94-h8db | moderada | no (dev del paquete) | ≥ 4.4.8 |
| network_discovery (develop) | Python | paramiko | 4.0.0 | PYSEC-2026-2858 / GHSA-r374-rxx8-8654 / CVE-2026-44405 (rsakey.py acepta SHA-1) | sin severidad en PyPI | **sí** (runtime del `uv.lock`, `uv sync --no-dev`) | sin release corregida (arreglado en commit a448945 de paramiko) |

### Limpios (0 advisories)

- **PHP** (`composer audit --locked`, con y sin dev): atencionvecino, control-acceso-graneros, credenciales-graneros,
  discapacidad-graneros, dispositivos-graneros, feria-graneros, ferias-api-graneros, licencias-graneros, rrhh-graneros,
  scaffold-laravel-filament-pwa, seguridad-graneros (develop, livewire 4.4.8, filament 5.10.2), web-graneros,
  plataforma-graneros/{escaneo-archivos, firma, mensajeria, personas, registro-accesos}-graneros; paquetes
  laravel-anonimizacion, laravel-arcop-panel, laravel-muni-acceso, laravel-muni-candados, laravel-muni-onboarding,
  laravel-muni-ui, laravel-panel-base, laravel-rag.
- **Node** (`npm audit`, con y sin dev): alerta-graneros (main ya trae maplibre-gl 6.15.0, hono 4.13.13, undici 7.30.1,
  vite 8.3.5: el pendiente de maplibre está cerrado), y todos los `package-lock.json` raíz y `e2e/` de los sistemas Laravel,
  plataforma-graneros/*, laravel-arcop-panel (gen-auditor, arcop-open), laravel-muni-ui (+ demo/catalogo),
  web-graneros/.paquetes-locales/filament-upload, venta-puestos/seed, demo-engine.
- **Python** (pip-audit): dahua-bridge y dahua-reports (lock de runtime y con dev; también sus `requirements.txt` resueltos),
  SIGDOM (resuelto hoy, ver limitaciones), plataforma-graneros/{analytics, ocr, tts, deploy/vault/relay},
  seguridad-graneros/{transcriptor, vision}, alerta-graneros/tools/afinar-lexico.

### Pendientes del plan que ya no aparecen

- `filament/filament` CVE-2026-104181: la rama mfa ya está en 5.9.0 (≥ 5.8.3) y develop en 5.10.2.
- `livewire/livewire` en sistemas: todos los locks de sistemas desplegables están en ≥ 4.4.8; solo quedan los locks locales
  de paquetes y la rama mfa.
- `maplibre-gl`, `hono`, `undici`, `nanoid`, `zod`, `sharp` en alerta-graneros: corregidos en main (PR #1, `bugfix/minimax-cve-npm`).

## Runtimes

Versión real de cada tag consultada en el registro de Docker Hub (variable `PHP_VERSION`/`NODE_VERSION`/`PYTHON_VERSION` de la
imagen amd64, hoy). Los tags son flotantes: lo que corre en cada isla depende de cuándo se construyó la imagen; **no se verificó
la imagen desplegada** (requiere `ssh graneros` por VPN).

| Imagen (tag) | Versión hoy | ¿Parchada? | Repos |
|---|---|---|---|
| dunglas/frankenphp:1.13.1-php8.5-alpine | PHP 8.5.12 | sí | seguridad-graneros, web-graneros, discapacidad-graneros, feria-graneros |
| dunglas/frankenphp:1.13.2-php8.5-alpine | PHP 8.5.12 | sí | rrhh-graneros (fijada por digest), licencias-graneros, control-acceso-graneros, credenciales-graneros, dispositivos-graneros, scaffold-laravel-filament-pwa |
| dunglas/frankenphp:1.13.3-php8.5-alpine | PHP 8.5.12 | sí | ferias-api-graneros |
| dunglas/frankenphp:1.13.1-php8.4-alpine | PHP 8.4.27 | sí | atencionvecino |
| dunglas/frankenphp:1.13.2-php8.4-alpine | PHP 8.4.27 | sí | plataforma-graneros/{firma, escaneo-archivos, personas, registro-accesos, mensajeria}-graneros |
| composer:2 (etapa vendor) | PHP 8.5.12 | sí | ferias-api, dispositivos, scaffold |
| node:24-alpine (etapa assets) | Node 24.22.1 | sí | seguridad, rrhh, licencias, web, control-acceso, atencionvecino, credenciales, discapacidad, feria |
| node:26-alpine (etapa assets) | Node 26.12.1 | sí | ferias-api, dispositivos, scaffold, plataforma-graneros/personas |
| node:24.22.1-bookworm-slim@sha256 | Node 24.22.1 | sí | laravel-arcop-panel (gen-auditor, arcop-open) |
| node:22-slim | Node 22.23.4 | sí | venta-puestos/emuladores (solo local) |
| python:3.12.15-slim-bookworm@sha256 | Python 3.12.15 | fijada (#211) | seguridad-graneros/{transcriptor, vision} |
| python:3.12-slim | Python 3.12.16 | flotante | dahua-bridge, dahua-reports, network_discovery |
| python:3.14-slim | Python 3.14.10 | flotante | plataforma-graneros/{ocr, analytics, tts, deploy/vault/relay} |

Sin Dockerfile: **SIGDOM** (Windows, `iniciar_produccion.bat`, `requirements.txt` sin versiones fijas: versión de Python y de
paquetes en producción desconocidas), **alerta-graneros** (Cloudflare Workers, runtime gestionado), **venta-puestos/app**
(Firebase Hosting, sitio estático; el CI usa `node-version: 22` en el runner self-hosted).

### Node del host (Xeon)

| Binario | Versión | ¿Parchada? |
|---|---|---|
| `/usr/bin/node` (sistema) | v20.19.5 | **no** (la rama 20.x no recibe parche) |
| nvm `default` → `~/.nvm/versions/node/v22.23.2` | v22.23.2 | **no** (el parche es 22.23.4) |

## Limitaciones

- Paquetes `laravel-*`: no versionan `composer.lock`; se auditó el lock local (gitignorado) del checkout. Refleja el entorno de
  desarrollo del paquete, no producción; lo que llega a producción es el lock de cada sistema (todos limpios).
- `seguridad-graneros-mfa` es un worktree de seguridad-graneros en `feature/mfa-unificado`; se auditó esa rama (origin) por
  separado de develop. Sus Dockerfile/Python son los de develop y no se repitieron.
- SIGDOM y los `requirements.txt` sin pin de dahua-*: pip-audit resolvió las versiones que se instalarían **hoy**; no prueba
  qué hay instalado en producción. Para dahua-* manda el `uv.lock` (el Dockerfile instala `requirements.lock` exportado de él).
- plataforma-graneros/{analytics, ocr, tts}: auditados con `--no-deps` asumiendo que el requirements es un freeze completo
  (todas las líneas con `==`).
- La severidad de paramiko no viene en la base PyPI y la consulta a OSV fue denegada por permisos.
- npm audit y composer audit solo ven advisories publicados en GitHub Advisory DB / Packagist; no prueban ausencia de
  vulnerabilidades.

## Commits medidos

```
alerta-graneros main 81407db          licencias-graneros develop b2089e6
atencionvecino develop 8ea4d54        network_discovery develop 2a5cc75
control-acceso-graneros develop 8ebd4fd   plataforma-graneros develop 36f32d8
credenciales-graneros develop 194a6fb rrhh-graneros develop 43619b9
dahua-bridge develop 1578e01          scaffold-laravel-filament-pwa develop 3ad0293
dahua-reports develop af981ed         seguridad-graneros develop dfd458b7
demo-engine develop da8ce72           seguridad-graneros origin/feature/mfa-unificado be0b77cb
discapacidad-graneros develop de1dad2 SIGDOM main 303d9cf
dispositivos-graneros develop 6425e25 venta-puestos main e8f5947
feria-graneros develop 2a1fbb2        web-graneros develop b7abb6b
ferias-api-graneros develop 239ff93
paquetes laravel-* develop (lock local): anonimizacion c384045, arcop-panel 8489f63, centinela 139b7a4, muni-acceso f4bdad3,
muni-candados c06a87f, muni-mfa a067582, muni-onboarding b6add44, muni-shared 21fd521, muni-ui d913d74, panel-base adddf83,
rag a710777
```
