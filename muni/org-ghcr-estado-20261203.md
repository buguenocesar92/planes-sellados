# org-ghcr: estado al pausar (3-dic)

Pausado por orden de César (vía Brain): de muni solo siguen seguridad-graneros e inventario-graneros.
No queda ningún constructor corriendo y ningún worktree tiene cambios sin commitear.

## Qué es org-ghcr
Arregla los workflows de los repos que pasaron a la organización `Graneros-Municipalidad`:
1. La imagen se publica en minúsculas (`ghcr.io/graneros-municipalidad/...`); Docker rechaza las mayúsculas.
2. Los jobs que instalan en el VPS declaran `environment: produccion`.
3. Los `runs-on` ya no mandan los PR de Dependabot al Xeon apagado.

Cada repo lleva el test `tests/Unit/ImagenOrganizacionTest.php`.
Worktrees en `~/ai-worktrees/org-<repo>`, rama `bugfix/ghcr-organizacion`.

## Fusionados a develop (CI estrictamente verde y revisión aprobada)
| Repo | PR | Merge |
|---|---|---|
| atencionvecino | #193 | 6030625 |
| control-acceso-graneros | #191 | a36f792 |
| dispositivos-graneros | #148 | a8bde66 |
| licencias-graneros | #186 | d6d374b |

## Pendientes: código terminado, bloqueados por causas ajenas
| Repo | PR | Bloqueo |
|---|---|---|
| rrhh-graneros | #139 | 404 de composer en `muni-graneros/laravel-muni-*`: el `COMPOSER_GH_TOKEN` del repo es del 28-nov y no ve la organización. César debe cargar el token nuevo, idealmente como secreto de organización. |
| discapacidad-graneros | #149 | Igual que rrhh; además cae Playwright E2E. |
| paginaweb-graneros | #198 | El job «Redis sobrevive al reinicio» también falla en develop. Según Brain es el `fs.protected_regular` de ubuntu-latest que seguridad resolvió en seg-ci-github; falta portarlo. |
| plataforma-graneros | #142 | Tres jobs rojos. Plan de ronda 2 escrito en `.superpowers/minimax/org-ghcr-plataforma-graneros-r2/plan.md`; la crítica de Opus lo objetó (`critica-plan.md`) y quedó **sin sellar**. Contenido: (1) el gh falso de `LimpiezaGhcrTest` no responde `.type` (defecto de este PR); (2) Filament 3.3.56 en `personas` → ≥3.3.59 por GHSA-f8rw/55rq/qv43; (3) la imagen Uptime Kuma no pasa Trivy (cross-spawn, engine.io, tar, ws y un quinto, CVE de diciembre). |
| credenciales-graneros | sin PR | 2 commits sin empujar: el pre-push exige `.githooks/strix-guard.sha256`, que no existe en el repo. No se saltó el gate. Agregar el pin toca `.githooks`, que César reservó: necesita su visto bueno. |
| ferias-api-graneros | sin PR | 1 commit sin empujar. Espera que el #135 de dev-86 (picomatch) entre a develop; luego rebase y PR. |

## Herramientas que quedaron
- `~/.local/share/arquitecto-carriles/lint-workflows.sh`: reemplazo de `actionlint` que no se cuelga. El usuario cesar supera
  `fs.pipe-user-pages-soft` por la cantidad de sesiones, y los pipes nuevos quedan de 8 KB; actionlint escribe el script en el stdin de
  shellcheck antes de arrancarlo y se bloquea. Solo falla por hallazgos nuevos respecto de la base.
- `~/.local/share/arquitecto-carriles/evidencia-pr.sh <N> <dueño/repo>`: prueba que el PR apunta a develop y que su head es HEAD.

## Al retomar
1. rrhh y discapacidad: tras cargar el token, `gh run rerun --failed`, verificar, revisar (Codex) y fusionar.
2. plataforma: corregir el plan r2 según `critica-plan.md`, sellar, construir (MiniMax), empujar al #142.
3. paginaweb: portar el arreglo de seg-ci-github al job Redis (y revisar los otros repos con ese job).
4. credenciales: pin de strix-guard con aprobación de César; luego push y PR.
5. ferias: rebase sobre develop cuando entre #135; luego PR.
