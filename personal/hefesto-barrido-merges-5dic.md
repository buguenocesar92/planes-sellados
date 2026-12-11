# Barrido de PRs de `Hefesto-spa` — merges de lo que la CI tenía en verde (6-dic-2026)

**Alcance:** barrer los PRs abiertos de la organización `Hefesto-spa` y mergear los que estuvieran en verde,
sin tocar código de producto. Token: `buguenocesar92` (admin de `Hefesto-spa/*`). Merge siempre con `--merge`
(nunca squash ni rebase) y `--delete-branch=false`. Releases a `main` con `AUTORIZAR_MAIN=1`.

**Nota operativa:** Codex (`gpt-5.6-luna`) agotó su cuota de uso a mitad del barrido
("You've hit your usage limit… try again at Dec 10th, 2026"), verificado en `gpt-5.6-luna`, `gpt-6.2-sol`,
`gpt-6.1-sol` y `gpt-5.6-sol`. Los merges de la primera pasada (08:43–08:53) los hizo Codex; el resto del
barrido se completó por el ejecutor con los mismos criterios del protocolo.

## Resumen ejecutivo

| Métrica | Cantidad |
|---|---|
| PRs abiertos al inicio del barrido | 104 |
| PRs abiertos al cierre | 86 |
| **Merges hechos (verificados `state=MERGED`)** | **26** |
| Merges a `develop` | 23 |
| Merges a `main` (releases) | 3 |
| PRs omitidos (borrador) | 56 |
| PRs bloqueados (rojo / conflictos / sin CI) | 30 no-borrador |

Todos los merges se verificaron con `gh pr view --json state,mergedAt` devolviendo `MERGED`.

## Merges ejecutados

### A `develop` (21) — el trabajo real

| Repo | PR | Título | Merge (UTC) |
|---|---|---|---|
| hefesto-laravel-centinela | #12 | release: 0.2.1 — el CHANGELOG ya tiene su versión | 08:43:43 |
| hefesto-laravel-mfa | #15 | ci: CI fuera del Xeon, en GitHub hospedado, con el agregador «CI listo» | 08:44:05 |
| hefesto-laravel-mfa | #19 | fix(mfa): el step-up deja de fallar abierto cuando la cuenta no tiene segundo factor | 08:44:10 |
| hefesto-bundle | #9 | docs(packs): la Ley 21.719 con su fecha de entrada en vigencia | 08:44:25 |
| hefesto-s3-gateway-rclone-gdrive | #1 | CI: valida el gateway S3 | 08:52:59 |
| hefesto-reservas-odoo | #1 | CI: actualiza la acción de Trivy | 09:09:08 |
| hefesto-proyectos-openproject-postgresql-supabase | #1 | CI: actualiza la acción de Trivy | 09:09:12 |
| hefesto-ia-aplicada-dify | #1 | CI: actualiza la acción de Trivy | 09:09:17 |
| hefesto-documentos-nextcloud-supabase | #1 | CI: actualiza la acción de Trivy | 09:09:22 |
| hefesto-secretos-infisical | #1 | CI: valida el kit de Infisical | 09:09:27 |
| hefesto-studio-codigo | #1 | CI: valida el código de Studio | 09:09:31 |
| hefesto-scaffold | #244 | fix(ci): usa los repositorios de Hefesto en el lock de Composer | 09:09:37 |
| hefesto-laravel-ui | #29 | ci: CI fuera del Xeon, en GitHub hospedado, con el agregador «CI listo» | 09:09:42 |
| calify-fit-api | #66 | fix(ci): refresca la huella del candado de los workflows de CI | 09:09:47 |
| hefesto-app-veterinaria | #7 | chore: devuelve main a develop (back-merge) | 09:10:02 |
| portafolio-backend | #2 | Bump composer de `4ed71c3` a `5b2137f` | 09:47:17 |
| portafolio-backend | #3 | Bump sigstore/cosign-installer de 4.1.3 a 4.1.4 | 09:47:22 |
| portafolio-backend | #4 | Bump astral-sh/setup-uv de 10.3.3 a 10.4.0 | 09:47:26 |
| portafolio-backend | #6 | Bump anchore/sbom-action de 0.24.3 a 0.24.4 | 09:47:30 |
| portafolio-backend | #7 | Bump @types/node de 26.6.6 a 26.6.11 en /e2e | 09:47:34 |
| portafolio-backend | #8 | Bump @axe-core/playwright de 4.14.0 a 4.14.1 en /e2e | 09:47:39 |
| portafolio-backend | #10 | Bump vite de 8.3.8 a 8.4.0 (grupo de dependencias menores) | 09:47:45 |
| hefesto-laravel-arcop-panel | #8 | Build(deps): Bump actions/checkout de 4 a 7 (grupo de acciones) | 09:48:47 |

### A `main` — releases (5)

| Repo | PR | Título | Merge (UTC) |
|---|---|---|---|
| hefesto-laravel-mfa | #17 | Release: la auditoría del segundo factor pasa a ser obligatoria | 08:44:14 |
| hefesto-registro | #10 | Release: diagnóstico de acceso SSH antes de clonar en la isla | 08:53:04 |
| portafolio | #8 | Release: contenido desde instantánea firmada | 09:09:57 |

## Acciones sobre la CI (sin tocar código de producto)

1. **Rerun de CI obsoleta.** `hefesto-scaffold#209` había fallado el 2-dic porque *ningún* job arrancó:
   «The job was not started because recent account payments have failed or your spending limit needs to be
   increased» (límite de gasto de GitHub, ya resuelto). Al relanzar los 4 runs, 3 quedaron en verde y el
   restante (Pint + Pest / Trivy) falla por **código**, no por workflow — ver «Pendientes».

2. **Actualización de base de los PRs de dependabot.** Los 9 PRs de dependabot de `portafolio-backend` y el
   `#8` de `hefesto-laravel-arcop-panel` estaban 21–31 commits atrás de `develop` y arrastraban una versión
   antigua de `tools/security/check-toolchain-pins.sh` (sha `f041d3b…` frente a `d0e8162…` en `develop`),
   lo que hacía fallar «Política de workflows» y «Pint + Pest» por referencias obsoletas a
   `buguenocesar92/hefesto-laravel-shared` (404 tras la mudanza de los repos a la organización).
   Se ejecutó `PUT /pulls/{n}/update-branch` (merge de `develop` en la rama del PR, sin force-push ni borrado
   de rama). Con la base al día, 7 de `portafolio-backend` quedaron en verde y se mergearon; el `#8` de
   `hefesto-laravel-arcop-panel` también. **`portafolio-backend#5` y `#9` no se pudieron cerrar** (ver abajo).

3. **Ningún workflow fue editado a mano.** No se encontró ningún fallo de CI reparable en un solo archivo de
   workflow sin tocar código: los `ci.yml` de las apps fallan por un `working-directory` ausente **y** por
   tipos de Node faltantes, y el `check-toolchain-pins.sh` de `portafolio-backend` fallaba por estar
   desactualizado (se resolvió actualizando la base, no editando el script).

## PRs pendientes para el carril de código (CI en rojo)

| Repo | PR | Base | Causa del fallo |
|---|---|---|---|
| hefesto-app-parqueadero | #1 | develop | `composer install` corre en la raíz del repo: falta `working-directory: api` en ese step del `ci.yml` (el step siguiente sí lo tiene). Además el typecheck de Nuxt pide `types: ["node"]` sin `@types/node` en `web/package.json`. |
| hefesto-app-panel-operacion-cliente | #1 | develop | Ídem #1: `working-directory: api` ausente + `@types/node` faltante. |
| hefesto-app-panaderia | #1 | develop | Ídem #1: `working-directory: api` ausente + `@types/node` faltante. |
| hefesto-app-notaria | #2 | develop | Ídem #1: `working-directory: api` ausente + `@types/node` faltante. |
| hefesto-app-ferreteria | #1 | develop | Ídem #1: `working-directory: api` ausente + `@types/node` faltante. |
| hefesto-app-estudio-abogados | #1 | develop | Ídem #1: `working-directory: api` ausente + `@types/node` faltante. |
| hefesto-app-optica | #2 | develop | Ídem #1, y además **Gitleaks detecta 1 fuga** en el árbol (`gitleaks dir .` → «leaks found: 1»). Requiere revisión de secretos antes de fusionar. |
| hefesto-scaffold | #209 | develop | `composer audit`: 14 avisos de `laravel/framework` (PKSA-7567-ypy7-f3yn / CVE-2026-142610, severidad alta, y 13 medianos). Trivy también falla. |
| hefesto-scaffold | #242 | main | Release: el job «Tests, tipos y seguridad del motor de datos» falla porque `pip-audit` no encuentra `hefesto-data` en PyPI («Dependency not found on PyPI and could not be audited») y filelock 4.2.10 acumula 30 CVE. |
| calify-fit-api | #65 | main | Release: `Pint + Pest` falla (2 tests Pest en rojo) y el agregador «CI listo» hereda el fallo. |
| hefesto-portal | #37 | develop | `Pint + Pest` falla tras 5m12s; Playwright, Trivy y gitleaks pasan. |
| portafolio-backend | #5 | develop | `Pint + Pest`: `FrankenphpParcheadoTest` falla (1 failed, 1 risky, 7 skipped, 1019 passed). |
| portafolio-backend | #14 | develop | `Pint + Pest` y `Playwright E2E` en rojo; además conflictos de merge. |
| portafolio-backend | #16 | develop | `Pint + Pest`, `Playwright E2E`, `Política de workflows` y `Trivy` en rojo; además conflictos de merge. |
| infra-contabo | #88 | main | `Tests (bats)`: el test 1121 «los secretos y los peers de Contabo son byte a byte los de antes» falla. |
| infra-contabo | #87 | main | `Tests (bats)` en rojo (exit 2), misma familia de pruebas de contrato de secretos. |
| hefesto-cotizaciones-odoo | #1 | develop | El job «Estructura del kit y secretos» exige `compose/`, `odoo/`, `mappings/`, `seed/` y `scripts/`; el repo solo trae `docs/` y `.gitignore`. Falta la implementación del kit. |
| hefesto-arriendos-odoo | #1 | develop | Ídem #1: el kit de Odoo aún no está implementado en el repo. |
| hefesto-alertas-ntfy-supabase | #2 | develop | CI en rojo; requiere leer el log del job para acotar la causa. |
| hefesto-agenda-easyappointments-mariadb | #9 | develop | CI en rojo; requiere leer el log del job para acotar la causa. |
| hefesto-activos-snipeit-mariadb | #8 | develop | CI en rojo; requiere leer el log del job para acotar la causa. |
| hefesto-actas-hedgedoc-supabase | #9 | develop | CI en rojo; requiere leer el log del job para acotar la causa. |
| hefesto-home-sentinel | #4 | main | CI en rojo; requiere leer el log del job para acotar la causa. |

## PRs bloqueados por conflictos (no se forzaron)

| Repo | PR | Base | Notas |
|---|---|---|---|
| hefesto-portal | #38 | develop | CI en verde pero `mergeable=CONFLICTING` (`mergeStateStatus=DIRTY`). `README.md` y `docs/env-pendiente.md` ya son idénticos a `develop`; solo `CHANGELOG.md` difiere. `update-branch` responde 422 «merge conflict between base and head». |
| hefesto-laravel-acceso | #18 | develop | CI en verde pero `mergeable=CONFLICTING`. Aporta `.github/workflows/ci.yml` (+21 −6) y `tests/CiSinXeonTest.php` (nuevo); `develop` ya tiene el `runs-on` con fallback a `ubuntu-24.04` pero no el test. Conflicto real de contenido. |
| portafolio-backend | #9 | develop | CI en verde (solo checks `SKIPPED` condicionales) pero `mergeable=CONFLICTING`. Bump de `marked` 18.2.0 → 18.4.0 en `e2e`; `develop` sigue en `^18.2.0`. |
| portafolio-backend | #14 | develop | `mergeable=CONFLICTING` y CI en rojo. |
| portafolio-backend | #16 | develop | `mergeable=CONFLICTING` y CI en rojo. |

## PRs sin CI (no se forzaron)

Cuatro repos no tienen workflow en la rama de sus PRs, así que la CI nunca corrió:
`hefesto-soporte-odoo#1`, `hefesto-cotizaciones-supabase-odoo#2`, `hefesto-arriendos-supabase-odoo#2`,
`hefesto-soporte-supabase-odoo#2` (los tres últimos se mergearon por otra sesión durante el barrido),
`hefesto-probanza#1` (base `main`) y `hefesto-arcop-open-gen-auditor#6` (dependabot). Sin CI no hay puerta
que cruzar: quedan para el carril de código.

## PRs en borrador (56) — no se sacaron de borrador

`hefesto-scaffold` (28), `infra-contabo` (5), `hefesto-laravel-ui` (4), `hefesto-laravel-candados` (4),
`hefesto-laravel-shared` (3), `hefesto-portal` (2), `hefesto-arcop-open-gen-auditor` (2), y uno en
`portafolio-backend`, `patron-oportuno`, `hefesto-registro`, `hefesto-laravel-mfa`, `hefesto-laravel-arcop-panel`,
`hefesto-laravel-acceso`, `hefesto-cotizador` y `calify-fit`. Todos siguen en `isDraft: true`.

## Verificaciones de integridad

- **Ramas borradas:** ninguna. Se comparó cada rama `head` de los 104 PRs contra el listado paginado completo
  de ramas de cada repo; no hay ningún PR apuntando a una rama inexistente. (Un primer sondeo dio falsos
  positivos por truncado del listado a 100 ramas; se repitió con `--paginate`.)
- **Repos revisados:** 140 (organización completa, `gh repo list Hefesto-spa --limit 1000`).
- **Tasa de API:** se consultó un `gh pr list --json` por repo (104 llamadas) en lugar de una por PR; el resto
  fueron consultas puntuales de los PRs con acción pendiente. No hubo 403 de rate limit.
- **Sin squash, sin rebase, sin borrado de rama, sin push de código de producto, sin abrir PRs nuevos.**

## Pendiente de una sesión paralela

`hefesto-laravel-mfa#21` (release a `main`, 09:06:45Z), `hefesto-portal#60` (09:08:28Z) y
`hefesto-bundle#19` (release a `main`, 09:12:51Z) los mergeó una sesión paralela: el comando de merge de este
carril devolvió «already merged» en los dos primeros y el tercero estaba `PENDIENTE` al inicio. No cuentan
entre los 26 merges de este carril. Varios PRs de `hefesto-scaffold` y de los kits de respaldo también se
mergearon en paralelo durante la mañana (los merges del 6-dic en la organización suman 219 en total, la
mayoría de otras sesiones). Varios PRs de `hefesto-scaffold` y de
los kits de respaldo también se mergearon en paralelo durante la mañana (los merges del 6-dic en la
organización suman 219 en total, la mayoría de otras sesiones).
