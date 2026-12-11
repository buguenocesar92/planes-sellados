# ESTADO — dolibarr-kit-r3 (10-dic, carril c10b, arquitecto Opus)

- Origen: `revision-1.md` de `dolibarr-kit-r2` (Opus, hoy) = CAMBIOS con 6 objeciones. r3 las cubre en 6 tareas.
- Worktree propio (`~/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb`, rama `feature/minimax-integracion-grupo-a-dolibarr-r3`
  desde `514b8c6`) porque el checkout principal tiene cambios ajenos sin commitear (umask de la campaña de propagación
  de respaldo_firma en 16 kits). El nombre de carpeta lo exige `tests/catalogo.bats:31-38`.
- Crítica Opus vía `sellar`: ronda 1 = 10 objeciones, ronda 2 = 7, ronda 3 = 5 (ruff con hallazgos previos en archivos
  tocados, `skip` de bats no verificable, comentario `.gitleaks.toml:6-10`, `README.md:47-56` sin firma, aviso SIN FIRMA
  decidido por la variable y no por el resultado). Rondas 1-2 incorporadas; la 3 está en `critica-plan.md`.
- Tope de 3 rondas alcanzado: **sin sellar, sin construir, sin PR**. Siguiente paso: incorporar `critica-plan.md` y volver
  a `ARQ_CRITICOS=opus sellar dolibarr-kit-r3`.

## Actualización 10-dic (arquitecto Opus, carril de construcción)

- El plan **quedó sellado hoy a las 15:58** (`~/.local/state/minimax-arquitecto/hefesto-crm-dolibarr-mariadb-0fdb89abf360/dolibarr-kit-r3/{plan.md,base.txt}`).
  Lo de arriba («sin sellar, sin construir») queda superado: se construye con Sonnet headless, revisa Opus y se publica como PR sin merge (zona sensible: respaldo firmado).
