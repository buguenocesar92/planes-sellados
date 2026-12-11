# Rescate de trabajo sin commitear - Hefesto/KraftDo (2026-11-14)

Instantánea local en `refs/rescate/20261114` de cada checkout (commit-tree con índice temporal; no se tocó working tree, índice real, rama ni stash; no se publicó nada). Verificado: rama, HEAD y `git status --short | wc -l` idénticos antes y después en los 16 checkouts.

"Sin publicar" = commits que no están en ningún remoto (`rev-list HEAD --not --remotes`); para ramas con upstream, `@{u}..HEAD`.

| Checkout | Rama | Sin commitear | Sin publicar | Ref rescate | Excluidos (parecen secretos) | Notas |
|---|---|---|---|---|---|---|
| calify-fit | main | 3 | 19 (adelante de origin/main) | 0f4f944 | - | 30 archivos, +8625 |
| ordenia | plan/ordenia-w4-2026-10-20 | 28 | 0 en remotos nuevos; sin upstream (rama no publicada) | 60b1d34 | supabase/migrations/002_ordenia_rls.sql | excluida por regla `.sql`; es migración, no dump: recomendable incluirla a mano |
| ordenia-docker-coolify-supabase | plan/ordenia-docker-coolify-supabase-w4-2026-10-20 | 42 | sin upstream | 7184b1c | supabase/migrations/002_ordenia_rls.sql | idem |
| hefesto-portal | plan/hefesto-portal-aislamiento | 23 | sin upstream | 710575c | database/registry/politicas-rls.sql | idem; parece fuente SQL de políticas RLS |
| hefesto-facturacion-chile-libredte | plan/libredte-lf-y-custodia-env | 24 | sin upstream | bc59b96 | - | 3051+/2038- |
| wt-hefesto-pos | plan/hefesto-pos | 17 | sin upstream | 5e65187 | - | |
| wt-hefesto-pos-source | plan/hefesto-pos-source | 16 | sin upstream | edd0696 | - | |
| recordatorios | plan/recordatorios-fase-0-verdad | 15 | sin upstream | f98a668 | - | `.worktrees/cve-20261029` entró como gitlink (repo embebido) |
| hefesto-pos-source | main | 3 | 0 | 1a32997 | - | `.worktrees/pii-fixture` gitlink |
| recordatorios-mvp | bugfix/strix-recordatorios-mvp-2026-10-20 | 2 | 0 (upstream origin/main) | a041a7c | - | |
| wt-recordatorios-mvp | wip/recordatorios-mvp-rescate-2026-10-20 | 2 | 1 (a33e04d) | 279566b | - | ver abajo; gitlinks `.worktrees/audit-pr-6-20261029` y `cve-develop` |
| hefesto-lead-finder | feat/frontend-caddy | 2 | 0 | 0d052db | - | upstream origin/feat/frontend-caddy |
| hefesto-anonimizador | bugfix/strix-hefesto-anonimizador-2026-10-20 | 1 | 0 | 4ba2e99 | - | gitlink `.worktrees/cve-20261029` |
| hefesto-probanza | main | 1 | 0 | 8d4ee24 | - | |
| calify-fit-api | feature/backend-api | 0 | 6 (sin upstream) | - (nada que rescatar) | - | sin cambios sin commitear, pero 6 commits solo locales |
| hefesto-hermes | feature/agy-chat-desplegar-ghp | 0 | 0 en remotos nuevos; sin upstream | - | - | limpio |

Nota: en ramas "sin upstream" con 0 commits fuera de remotos, la punta ya existe en algún remoto bajo otro nombre; lo no publicado es el nombre de rama, no los commits. En `calify-fit` la columna es commits sobre `origin/main`.

## wt-recordatorios-mvp: commit a33e04d
"WIP: rescate del endurecimiento del 2026-10-20". `git branch -r --contains a33e04d` no devuelve nada: NO está en ningún remoto. Solo vive en la rama local `wip/recordatorios-mvp-rescate-2026-10-20` (es su único commit no publicado). Publicar esa rama.

## Anomalías
- Los 3 `.sql` excluidos (ver tabla) cumplen la regla de exclusión pero parecen migraciones/políticas RLS legítimas, no dumps. No están en la instantánea; siguen intactos en el working tree. Revisar a mano (sin abrirlos aquí) y, si es fuente, añadirlos.
- Repos embebidos en `.worktrees/*` quedaron como gitlinks (solo el puntero, no su contenido) en recordatorios, hefesto-pos-source, wt-recordatorios-mvp y hefesto-anonimizador.
- calify-fit-api: 6 commits locales sin publicar, ninguna ref de rescate necesaria pero conviene push.
- Los avisos de "repositorio embebido" son esperables; no se alteró nada.

## Restaurar
- Un archivo: `git -C <ruta> checkout refs/rescate/20261114 -- <archivo>`
- Ver contenido: `git -C <ruta> diff --stat HEAD refs/rescate/20261114`
- Para guardar como rama: `git -C <ruta> branch rescate-20261114 refs/rescate/20261114`
Las refs `refs/rescate/*` no las recoge `gc` mientras existan; no se publican con push normal.

## Ramas que convendría publicar (con autorización)
1. `wip/recordatorios-mvp-rescate-2026-10-20` (wt-recordatorios-mvp): a33e04d solo existe local.
2. `calify-fit-api` `feature/backend-api`: 6 commits solo locales.
3. `calify-fit` `main`: 19 commits adelante de origin/main (revisar antes: es main).
4. Ramas `plan/*` sin upstream (ordenia, ordenia-docker-coolify-supabase, hefesto-portal, hefesto-facturacion-chile-libredte, wt-hefesto-pos, wt-hefesto-pos-source, recordatorios), solo tras commitear el trabajo pendiente; hoy solo lo respalda la ref local de rescate.
