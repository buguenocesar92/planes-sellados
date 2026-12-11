# Diagnóstico D: 6 repos Hefesto (grupo A de mvp-transformacion)

Fecha: 2026-12-06. Solo lectura. Medido sobre `origin` (GitHub API y `gh`, cuenta buguenocesar92, org Hefesto-spa). No se leyó ningún `.env`, no se corrió Docker ni builds, no se hizo `gh auth switch`, no se tocó ningún repo.

Nota de medición: `hefesto-studio` y `hefesto-studio-codigo` no son repos git en `~/Dev/personal/mvp/` (no tienen `.git`), así que todo se midió por API. Los otros cuatro locales están en ramas `bugfix/` o `coolify` distintas de `main`; por eso también se midió sobre `origin/main`.

## Tabla resumen

| Repo | Qué es | Stack (versiones) | Código propio | CI (acciones por SHA / permissions / último run) | Deploy | PR abiertos | Recomendación |
|---|---|---|---|---|---|---|---|
| hefesto-studio | Sitio web unificado de Hefesto Studio + biblioteca de 48 plantillas + servidor portable | Node 24 (Dockerfile `node:24-alpine`); portable: Node ESM, `pg` 8.16.3; plantillas: Tailwind 4.1.14, daisyUI 5.7.47, gsap 3.13.0, three 0.180.0, esbuild 0.25.10; compose: Postgres 17, Caddy 2 | ~127 KB, 22 archivos fuente (sin `dist/` ni `modules/plantillas/`, que suman ~2.050 archivos generados) | `docker.yml`: `actions/checkout@v4`, `setup-node@v4` (tag, no SHA). `permissions: contents: read` sí. Último run: 2 de 2 OK ("Validate portable Hefesto") | Dockerfile + compose.yaml. Sin condición `github.repository` | 0 | **TRANSFORMAR** |
| hefesto-studio-codigo | Copia parcial de hefesto-studio (solo `dist/` y `modules/plantillas/`, sin Docker ni portable) | Igual que studio (solo `modules/plantillas/package.json`) | ~7 KB, 2 archivos fuente | Sin workflows en `main`. Los 3 runs "CI" OK están en ramas `develop` (push) y `feature/ci-kit` (PR y push). Sin SHA ni permissions verificables en `main` | Ninguno | 0 | **FUSIONAR-EN** hefesto-studio |
| hefesto-distribuidora-odoo | Tenant Odoo 19 CE de la distribuidora B2B: seed + importador + compose | Python >=3.11 (solo stdlib, `pyproject.toml`); Odoo `19.0`; Postgres 16 | ~96 KB, 7 archivos fuente | `tests.yml`: `checkout@v4`, `setup-python@v5`, `cache@v4`, `upload-artifact@v4` (tags). **Sin bloque `permissions`**. Último run: 1, OK (`tests`) | `compose/docker-compose.yaml` (Odoo 19.0 + Postgres 16). Sin Dockerfile. Sin condición `github.repository` | 0 | **TRANSFORMAR** |
| hefesto-mantenciones-odoo | Tenant Odoo 19 CE de mantenciones (módulo maintenance): seed + importador + compose | Igual que distribuidora-odoo | ~86 KB, 7 archivos fuente | Igual que distribuidora-odoo (tags, sin `permissions`). Último run: 1, OK | Igual que distribuidora-odoo | 0 | **TRANSFORMAR** |
| hefesto-distribuidora-y-mantenciones | Dos apps Next 16 / vinext para distribuidora y mantenciones (fuente del dataset de los dos repos Odoo) | Node >=22.13; next 16.3.4; react 19.2.6; vinext 1.0.0-beta.5; drizzle-orm 0.45.2; Tailwind 4.2.1; TypeScript 5.9.3; @cloudflare/vite-plugin 1.37.1; SQL Supabase | ~2,8 MB sin generados (incluye lockfiles), 228 archivos fuente, 281 archivos en total | **Sin workflows en `main`**; solo CodeQL default setup (1 run OK). No hay SHA pinning ni permissions propios | `compose.yaml` y `compose.supabase.yaml` por proyecto, `portable/Dockerfile` (node:24-bookworm-slim). Sin condición `github.repository` | 0 (1 PR cerrado y mergeado, #1) | **ARCHIVAR** |
| hefesto-taller-odoo | Addon Odoo 18 CE del taller mecánico (`hefesto_taller_core`) + compose; port del ZIP v2.1 | Odoo `18.0` (manifest `18.0.1.0.0`; depends mrp_repair, fleet, product, l10n_cl, etc.); Postgres 16; OCA 18.0 con SHA lock | ~108 KB, 19 archivos fuente | `ci.yml`: **`permissions: contents: read` sí**. `checkout@v4`, `upload-artifact@v4` (tags). `actionlint` corre con `rhysd/actionlint:1.7.7` (tag de imagen, sin digest). Último run: 3 de 3 OK | `docker-compose.yml` (build + `docker/Dockerfile.custom`, `odoo:18.0`). Sin condición `github.repository` | 0 (2 cerrados, ambos mergeados) | **FUSIONAR-EN** hefesto-taller-v2.1-supabase-odoo |

Ningún repo tiene las acciones fijadas por SHA de 40 caracteres. Ningún workflow tiene la condición `github.repository == 'Hefesto-spa/...'`.

## Solapamiento

- **hefesto-taller-odoo vs hefesto-taller-v2.1-supabase-odoo: mismo producto, dos implementaciones.** El ZIP `hefesto-taller-v2.1-supabase-odoo` es el origen de ambos. v2.1 es Next + Supabase y ya trae su propio addon Odoo (`odoo/hefesto_taller`, `18.0.2.0.0`, depends base y product). Tiene además `desplegar.yml` activo, y su último push fue hoy. taller-odoo tiene un módulo Odoo más completo (`hefesto_taller_core`), pero su README dice "Plan de implementación: pendiente" y "Pendiente: primero hay que implementar el plan y desplegar". Sin push desde 2026-10-27.
- **hefesto-distribuidora-odoo y hefesto-mantenciones-odoo vs hefesto-distribuidora-y-mantenciones:** son la migración de esa app Next. Los READMEs dicen que la lógica Next se descarta y solo se usa el dataset (`seed/`). Cada repo Odoo tiene su propio seed, así que no dependen del código Next en runtime.
- **distribuidora-odoo, mantenciones-odoo, reservas-odoo y soporte-odoo: el mismo kit, distintos dominios.** Los cuatro tienen la misma forma: `compose/`, `mappings/` con importador idempotente, `seed/`, `odoo/` y `tests`, todos con Odoo 19 CE y Postgres 16. No son el mismo producto; son el mismo andamiaje repetido. Con soporte-odoo hay un caso aparte: en GitHub solo hay 5 archivos (`HANDOFF.md`, `docs/`, `requirements-dev.txt`), y el HANDOFF dice que el código vive en el sandbox local. El remoto está incompleto.
- **hefesto-studio vs hefesto-studio-codigo: mismo producto.** 1.931 blobs idénticos. studio-codigo es un subconjunto sin Docker ni `portable/`.
- **hefesto-taller-odoo vs hefesto-distribuidora-odoo (versiones de Odoo):** taller usa Odoo 18 y los otros tres usan Odoo 19. Hay que decidir la línea de versión.

## Notas por repo

- **hefesto-studio**: el repo tiene referencias al nombre anterior: `content/kraftdo.json`, `content/products.json` y `docs/KRAFTDO-CONTENT.md`. César pidió no usar KraftDo en nada nuevo; esto es contenido existente, así que queda como decisión suya. Las acciones van por tag (`@v4`), no por SHA.
- **hefesto-studio-codigo**: su descripción es idéntica a la de studio y también a la de hefesto-reservas-odoo ("Kit Hefesto para despliegue en Coolify"), lo que sugiere copia de plantilla. Ninguno de sus runs corre en `main`.
- **hefesto-distribuidora-y-mantenciones**: `EMPEZAR-AQUI.txt` dice "No se probó Docker ni conexión a un Supabase real. QA visual pendiente". Las URLs de demo están en subdominios `*.cbm3lla.chatgpt.site`, que es hosting externo y no infraestructura Hefesto/Contabo. Revisar antes de archivar si alguien las usa.
- **hefesto-distribuidora-odoo y hefesto-mantenciones-odoo**: `tests.yml` no declara `permissions`, así que el token de Actions hereda el default del repo. Las imágenes `odoo:19.0` y `postgres:16` van por tag, sin digest.
- **hefesto-taller-odoo**: el PR #2 mergeado corrige la fuga de RUT en texto libre (Ley 21.719). Antes de fusionar con v2.1 hay que verificar que v2.1 tenga el mismo fix; no lo verifiqué.
- **Copias locales**: `~/Dev/personal/mvp/` tiene ramas `bugfix/strix-*` y `coolify` que no están en `origin/main`. No se tocaron.

## Recomendaciones con tareas (no sensibles primero)

1. **hefesto-studio: TRANSFORMAR.** Pin de acciones a SHA; `docker.yml` ya tiene `contents: read`. Después decidir el destino de las referencias KraftDo. Dejar `dist/` como artefacto generado y documentarlo. No toca datos ni despliegue.
2. **hefesto-studio-codigo: FUSIONAR-EN hefesto-studio.** Pasar a studio lo que falte (CI de `feature/ci-kit`, si aporta algo) y archivar el repo. Es un subconjunto.
3. **hefesto-distribuidora-odoo y hefesto-mantenciones-odoo: TRANSFORMAR.** Primero: `permissions: contents: read` en `tests.yml` y pin de SHA. Después: digest de `odoo:19.0` y `postgres:16`. Consolidar el andamiaje común con reservas-odoo y soporte-odoo es un paso posterior; no hacerlo ahora.
4. **hefesto-distribuidora-y-mantenciones: ARCHIVAR.** Motivo: el Odoo lo reemplaza, sus repos derivados tienen seed propio, no tiene CI en `main`, la QA está pendiente y el hosting es externo. Antes de archivar: confirmar que nadie usa las URLs `chatgpt.site` y que la decisión la toma César.
5. **hefesto-taller-odoo: FUSIONAR-EN hefesto-taller-v2.1-supabase-odoo.** Un solo repo para el taller. Antes de fusionar: confirmar que v2.1 tiene el fix de RUT, decidir Odoo 18 vs 19 y portar `hefesto_taller_core` dentro de `odoo/` de v2.1 solo si el plan lo justifica. Ese repo ya tiene el deploy activo.

## Pendientes y verificaciones

- No verifiqué si v2.1 incluye el fix de RUT de taller-odoo PR #2.
- No verifiqué el contenido de `hefesto-reservas-odoo` ni su CI; solo lo usé como referencia de solapamiento.
- No ejecuté tests, Docker ni builds, así que la calidad de los módulos Odoo y de la app Next queda sin verificar.
