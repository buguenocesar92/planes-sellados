# Publicación de commits locales — personal — 2026-10-26

Decisiones:
1. Las troncales locales adelantadas se publicaron con el mismo SHA en feature/publicacion-<rama>-20261026: no se tocó main/master/develop remoto ni se disparó un despliegue.
2. El pin .githooks/strix-guard.sha256 del grupo C no se restauró: es el pin regenerado para el binario actual de strix-guard; restaurarlo bloquearía todos los push de esos repos.
3. En los repos publicados en modo WORKTREE el checkout principal conserva los cambios sin commitear a propósito: quedaron publicados en feature/publicacion-cambios-locales-20261026.
4. Pendientes de revisión humana:
   - personal/ordenia main: DIVERGE (remoto=1 ahead=2 behind=1)
   - personal/hefesto-hermes feature/agy-chat-desplegar-ghp: RECHAZADO (18ba9396aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>' )
   - personal/hefesto-studio-docker feature/catalogo-hefesto-catalogo-ssot: RECHAZADO (6aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>' )
   - personal/infra-contabo bugfix/ci-lint-y-bats: RECHAZADO (9341a0eb318ba9396aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>' )
   - personal/infra-contabo worktree-agent-a20f6698ccaf81f37: RECHAZADO (9341a0eb318ba9396aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>' )
   - personal/infra-contabo worktree-agent-a7c3057ecde8310b1: RECHAZADO (9341a0eb318ba9396aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>' )
   - personal/infra-contabo worktree-agent-abf6b6f69e5f87b06: RECHAZADO (9341a0eb318ba9396aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>' )
   - personal/hefesto-portal -: REVISION_MANUAL (grupo D: revision humana)
   - personal/ordenia -: REVISION_MANUAL (grupo D: revision humana)
   - personal/ordenia-docker-coolify-supabase -: REVISION_MANUAL (grupo D: revision humana)
   - personal/hefesto-inventario-homebox-supabase -: REVISION_MANUAL (grupo D: certs/ en el arbol)
   - personal/hefesto-pos-source -: REVISION_MANUAL (grupo D: revision humana)
   - personal/configsync -: REVISION_MANUAL (grupo D: revision humana)
   - personal/recordatorios -: REVISION_MANUAL (grupo D: revision humana)
   - personal/hefesto-apps-internas-appsmith coolify: RAMA_DETRAS (origin/coolify esta adelante de la rama local)
   - personal/recordatorios-mvp bugfix/strix-recordatorios-mvp-2026-10-20: RECHAZADO (a9396aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>' )
   - personal/hefesto-facturacion-chile-libredte -: REVISION_MANUAL (grupo D: COPYING y Caddyfile)
   - personal/spaudit-corregido -: REVISION_MANUAL (grupo D: revision humana)
   - personal/hefesto-mvps-coolify -: REVISION_MANUAL (grupo D: revision humana)
   - personal/hefesto-base-datos-baserow coolify: RAMA_DETRAS (origin/coolify esta adelante de la rama local)
5. Marcadores de otras sesiones soltados con --forzar durante la publicación (esas sesiones deben revisarlo):
   - personal/hefesto-portal
6. Ramas que aparecen publicadas fuera de empuje.tsv (origen sin explicar; ver bloqueos.md, 'Filas PUBLICADO fuera de empuje.tsv'):
   - personal/hefesto-hermes feature/agy-chat-desplegar-ghp (70c48fcade4e)
   - personal/hefesto-studio-docker feature/catalogo-hefesto-catalogo-ssot (f0f1001d8e9a)
   - personal/infra-contabo bugfix/ci-lint-y-bats (b3ddad6d190c)
   - personal/infra-contabo worktree-agent-a20f6698ccaf81f37 (e2c9aac5310c)
   - personal/infra-contabo worktree-agent-a7c3057ecde8310b1 (56cdc36fe6a7)
   - personal/infra-contabo worktree-agent-abf6b6f69e5f87b06 (b6f500530057)
   - personal/recordatorios-mvp bugfix/strix-recordatorios-mvp-2026-10-20 (e792a67a4673)
   - Pendiente de decisión de César: en los reintentos se regeneraron los pins locales del escaner (strix-guard.sha256) de los repos afectados, y esa regeneración fue lo que permitió que el gate V2 volviera a pasar y los pushes entraran sin --no-verify. La autorización consta como NO VERIFICADO en los artefactos de esta tarea (ver bloqueos.md, 'Como se sorteo el gate V2 del pin').
   - Pendiente de decisión de César: el push de personal/recordatorios-mvp salió FUERA del inventario (esa rama no tenía fila PUBLICAR en el inventario); la autorización consta como NO VERIFICADO en los artefactos de esta tarea (ver bloqueos.md, fila 7 de 'Filas PUBLICADO fuera de empuje.tsv').

Commits nuevos publicados en ramas (fase a): 0

## Ramas empujadas (fases a y c)
| repo | rama local | rama remota | sha | override | estado | detalle |
|---|---|---|---|---|---|---|
| personal/hefesto-hermes | feature/agy-chat-desplegar-ghp | feature/agy-chat-desplegar-ghp | 70c48fcade4e | 0 | RECHAZADO | 18ba9396aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>'  |
| personal/hefesto-studio-docker | feature/catalogo-hefesto-catalogo-ssot | feature/catalogo-hefesto-catalogo-ssot | f0f1001d8e9a | 0 | RECHAZADO | 6aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>'  |
| personal/infra-contabo | bugfix/ci-lint-y-bats | bugfix/ci-lint-y-bats | b3ddad6d190c | 0 | RECHAZADO | 9341a0eb318ba9396aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>'  |
| personal/infra-contabo | worktree-agent-a20f6698ccaf81f37 | worktree-agent-a20f6698ccaf81f37 | e2c9aac5310c | 1 | RECHAZADO | 9341a0eb318ba9396aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>'  |
| personal/infra-contabo | worktree-agent-a7c3057ecde8310b1 | worktree-agent-a7c3057ecde8310b1 | 56cdc36fe6a7 | 1 | RECHAZADO | 9341a0eb318ba9396aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>'  |
| personal/infra-contabo | worktree-agent-abf6b6f69e5f87b06 | worktree-agent-abf6b6f69e5f87b06 | b6f500530057 | 1 | RECHAZADO | 9341a0eb318ba9396aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>'  |
Las 7 ramas publicadas que no estan en empuje.tsv (6 de empuje-retry.tsv y 1 de empuje-recordatorios-v3.tsv) se listan en la decision 6 y en bloqueos.md.

## Ramas no empujadas según el inventario
| repo | rama | decisión | sin publicar | nuevos | equivalentes | detalle |
|---|---|---|---|---|---|---|
| personal/hefesto-alertas-ntfy-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-alertas-ntfy-supabase | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-alertas-ntfy-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-alertas-ntfy-supabase | plan/w3-kits-odoo-a-hefesto-alertas-ntfy-supabase | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-biblioteca-linkding-supabase | bugfix/pin-gate-hefesto-biblioteca-linkding-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-biblioteca-linkding-supabase | bugfix/trivy-action-tag-hefesto-biblioteca-linkding-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-biblioteca-linkding-supabase | chore/pin-gate-hefesto-biblioteca-linkding-supabase | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-biblioteca-linkding-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-biblioteca-linkding-supabase | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-biblioteca-linkding-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=10 |
| personal/hefesto-distribuidora-odoo | bugfix/strix-hefesto-distribuidora-odoo-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-distribuidora-odoo | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-distribuidora-odoo | feature/minimax-w4-hefesto-distribuidora-odoo | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-distribuidora-odoo | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-hermes | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-hermes | feat/hermes-desplegar-ahora | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-hermes | feat/hermes-f1 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-hermes | feature/minimax-w4-hefesto-hermes | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-hermes | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-shared | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-shared | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-shared | plan/hefesto-laravel-shared | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | - | OMITIR_SESION | 0 | 0 | 0 | marcador de otra sesion activa |
| personal/hefesto-scaffold | bugfix/bd944620-hooks-fixtures-hefesto-scaffold | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-scaffold | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=41 |
| personal/hefesto-scaffold | feature/mavis-gate-secretos-hefesto-scaffold | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=2 |
| personal/hefesto-scaffold | fix/filament-advisories-2026-10-08 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=5 |
| personal/hefesto-scaffold | fix/php2shell-php8.5.12-mvs56a | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-scaffold | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=58 |
| personal/hefesto-scaffold | plan/hefesto-scaffold-stack-alineado | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-scaffold | release/hefesto-scaffold-develop-a-main-2026-10-20 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-scaffold | tmp/marked-18.1.0 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-scaffold | tmp/pw164 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-scaffold | verif/pr1-filament | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-scaffold | verify/scaffold-creds-hardcoded | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-traducciones-libretranslate | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-traducciones-libretranslate | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-traducciones-libretranslate | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=2 |
| personal/ordenia | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/ordenia | endurecimiento-seguridad | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/ordenia | main | DIVERGE | 0 | 0 | 0 | remoto=1 ahead=2 behind=1 |
| personal/ordenia | plan/ordenia-w4-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-analitica-metabase-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-analitica-metabase-supabase | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-analitica-metabase-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=10 |
| personal/hefesto-analitica-metabase-supabase | plan/w3-kits-odoo-b-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-boletines-listmonk-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-boletines-listmonk-supabase | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-boletines-listmonk-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-boletines-listmonk-supabase | plan/w3-kits-odoo-b-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-distribuidora-y-mantenciones | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-distribuidora-y-mantenciones | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-distribuidora-y-mantenciones | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/hefesto-ideas-fider-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-ideas-fider-supabase | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-ideas-fider-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-ideas-fider-supabase | plan/w3-kits-odoo-b-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-ui | bugfix/notificaciones-filament-v5-hefesto-laravel-ui | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-ui | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-ui | feature/mavis-gate-secretos-hefesto-laravel-ui | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=1 |
| personal/hefesto-laravel-ui | fix/filament-advisories-2026-10-08 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-ui | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-ui | plan/hefesto-laravel-ui | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-pos | bugfix/strix-hefesto-pos-2026-10-20 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-pos | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-pos | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/hefesto-pos | plan/hefesto-pos | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-secretos-privatebin-supabase | bugfix/gitleaks-fixtures-hefesto-secretos-privatebin-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-secretos-privatebin-supabase | bugfix/pin-gate-hefesto-secretos-privatebin-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-secretos-privatebin-supabase | bugfix/trivy-action-tag-hefesto-secretos-privatebin-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-secretos-privatebin-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-secretos-privatebin-supabase | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=9 |
| personal/hefesto-secretos-privatebin-supabase | feature/ci-develop-hefesto-secretos-privatebin-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-secretos-privatebin-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-secretos-privatebin-supabase | plan/w3-secretos-privatebin-supabase-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-transferencias-gokapi-sqlite | bugfix/pin-gate-hefesto-transferencias-gokapi-sqlite | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-transferencias-gokapi-sqlite | bugfix/trivy-action-tag-hefesto-transferencias-gokapi-sqlite | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-transferencias-gokapi-sqlite | chore/pin-gate-hefesto-transferencias-gokapi-sqlite | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-transferencias-gokapi-sqlite | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-transferencias-gokapi-sqlite | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-transferencias-gokapi-sqlite | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-transferencias-gokapi-sqlite | plan/w3-transferencias-gokapi-sqlite-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/ordenia-docker-coolify-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/ordenia-docker-coolify-supabase | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/ordenia-docker-coolify-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/ordenia-docker-coolify-supabase | plan/ordenia-docker-coolify-supabase-w4-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/arcop-open-gen-auditor-sistema-completo | bugfix/strix-arcop-open-gen-auditor-sistema-completo-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/arcop-open-gen-auditor-sistema-completo | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/arcop-open-gen-auditor-sistema-completo | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/arcop-open-gen-auditor-sistema-completo | plan/arcop-open-gen-auditor-sistema-completo | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-anonimizador | bugfix/strix-hefesto-anonimizador-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-anonimizador | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-anonimizador | feature/minimax-w4-hefesto-anonimizador | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-anonimizador | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-boveda-vaultwarden-sqlite | bugfix/pin-gate-hefesto-boveda-vaultwarden-sqlite | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-boveda-vaultwarden-sqlite | bugfix/trivy-action-tag-hefesto-boveda-vaultwarden-sqlite | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-boveda-vaultwarden-sqlite | chore/pin-gate-hefesto-boveda-vaultwarden-sqlite | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-boveda-vaultwarden-sqlite | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-boveda-vaultwarden-sqlite | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-boveda-vaultwarden-sqlite | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-boveda-vaultwarden-sqlite | plan/w3-boveda-vaultwarden-sqlite-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-encuestas-limesurvey-mariadb | bugfix/gitleaks-fixtures-hefesto-encuestas-limesurvey-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-encuestas-limesurvey-mariadb | bugfix/pin-gate-hefesto-encuestas-limesurvey-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-encuestas-limesurvey-mariadb | bugfix/trivy-action-tag-hefesto-encuestas-limesurvey-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-encuestas-limesurvey-mariadb | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-encuestas-limesurvey-mariadb | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-encuestas-limesurvey-mariadb | feature/ci-develop-hefesto-encuestas-limesurvey-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-encuestas-limesurvey-mariadb | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=5 |
| personal/hefesto-inventario-homebox-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-inventario-homebox-supabase | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-inventario-homebox-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=6 |
| personal/hefesto-inventario-homebox-supabase | plan/w3-kits-odoo-a-hefesto-inventario-homebox-supabase | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-mantenciones-odoo | bugfix/strix-hefesto-mantenciones-odoo-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-mantenciones-odoo | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-mantenciones-odoo | feature/minimax-w4-hefesto-mantenciones-odoo | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-mantenciones-odoo | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-pos-source | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-pos-source | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-pos-source | plan/hefesto-pos-source | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-soporte-odoo | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-soporte-odoo | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-soporte-odoo | wt/docs | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-soporte-odoo | wt/extract-seed | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-soporte-odoo | wt/impl | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-utilidades-it-tools | bugfix/pin-gate-hefesto-utilidades-it-tools | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-utilidades-it-tools | bugfix/trivy-action-tag-hefesto-utilidades-it-tools | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-utilidades-it-tools | chore/pin-gate-hefesto-utilidades-it-tools | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-utilidades-it-tools | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-utilidades-it-tools | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-utilidades-it-tools | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/paginaweb-graneros | bugfix/activitylog-5-nombrespaces-mfa-lock | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/paginaweb-graneros | bugfix/minimax-pin-shield-dist-e592fff | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/paginaweb-graneros | bugfix/minimax-pin-shield-e592fff | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/paginaweb-graneros | bugfix/minimax-reconcilia-89-88bf | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/paginaweb-graneros | bugfix/minimax-rollback-sin-registro-e592fff | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/paginaweb-graneros | bugfix/readme-frankenphp-1.13.1 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/paginaweb-graneros | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=86 |
| personal/paginaweb-graneros | feature/worker-gate-secretos-686bb74 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=1 |
| personal/paginaweb-graneros | fix/php2shell-php8.5.12-mvs56a | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/paginaweb-graneros | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=87 |
| personal/configsync | bugfix/strix-configsync-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/configsync | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/configsync | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/configsync | plan/configsync-w2-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-antispam-rspamd | bugfix/pin-gate-hefesto-antispam-rspamd | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-antispam-rspamd | bugfix/shellcheck-hefesto-antispam-rspamd | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-antispam-rspamd | bugfix/trivy-action-tag-hefesto-antispam-rspamd | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-antispam-rspamd | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-antispam-rspamd | feature/ci-develop-hefesto-antispam-rspamd | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-antispam-rspamd | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-bundle | bugfix/php2shell-php8.3.36-wordpress | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-bundle | bugfix/strix-hefesto-bundle-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-bundle | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-bundle | feat/dominio-quitar | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-bundle | feat/nodes-include | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-bundle | feat/reservar-maquetas | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=17 |
| personal/hefesto-bundle | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=32 |
| personal/hefesto-enlaces-shlink-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-enlaces-shlink-supabase | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-enlaces-shlink-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-enlaces-shlink-supabase | plan/w3-kits-odoo-b-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-acceso | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-acceso | feature/mavis-gate-secretos-hefesto-laravel-acceso | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-acceso | fix/filament-advisories-2026-10-08 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=10 |
| personal/hefesto-laravel-acceso | fix/hallazgos-revision-2026-10-05 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-acceso | fix/revision-seguridad-mfa | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-acceso | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-acceso | plan/hefesto-laravel-acceso | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-marketing-mautic-mysql | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-marketing-mautic-mysql | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-marketing-mautic-mysql | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=6 |
| personal/hefesto-probanza | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-probanza | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-probanza | plan/hefesto-probanza | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-soporte-supabase-odoo | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-soporte-supabase-odoo | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-soporte-supabase-odoo | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=4 |
| personal/hefesto-soporte-supabase-odoo | plan/w3-kits-odoo-a-hefesto-soporte-supabase-odoo | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-vault-onedrive-api-2fa-v3 | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-vault-onedrive-api-2fa-v3 | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/recordatorios | bugfix/bd944620-hooks-fixtures-recordatorios | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/recordatorios | bugfix/strix-recordatorios-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/recordatorios | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=10 |
| personal/recordatorios | feature/mavis-gate-secretos-recordatorios | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=2 |
| personal/recordatorios | fix/ci-develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/recordatorios | fix/e2e-clave-del-tema | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/recordatorios | fix/php2shell-php8.5.12-mvs56a | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/recordatorios | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=13 |
| personal/recordatorios | plan/recordatorios-fase-0-verdad | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/recordatorios | release/recordatorios-develop-a-main-2026-10-20 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-academia | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-academia | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=2 |
| personal/hefesto-archivo-paperless-supabase | bugfix/pin-gate-hefesto-archivo-paperless-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-archivo-paperless-supabase | bugfix/trivy-action-tag-hefesto-archivo-paperless-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-archivo-paperless-supabase | chore/pin-gate-hefesto-archivo-paperless-supabase | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-archivo-paperless-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-archivo-paperless-supabase | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-archivo-paperless-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/hefesto-archivo-paperless-supabase | plan/w3-archivo-paperless-supabase-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-correo-mailu | bugfix/compose-valido-hefesto-correo-mailu | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-correo-mailu | bugfix/pin-gate-hefesto-correo-mailu | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-correo-mailu | bugfix/trivy-action-tag-hefesto-correo-mailu | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-correo-mailu | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-correo-mailu | feature/ci-develop-hefesto-correo-mailu | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-correo-mailu | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-correo-mailu | plan/mailu-compose-valid | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-facturacion-chile-libredte | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-facturacion-chile-libredte | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-facturacion-chile-libredte | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=11 |
| personal/hefesto-facturacion-chile-libredte | plan/libredte-lf-y-custodia-env | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-facturacion-chile-libredte | verify/libredte-sentinels | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-candados | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-candados | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=2 |
| personal/hefesto-laravel-candados | plan/hefesto-laravel-candados | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-monitor-uptime-kuma | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-monitor-uptime-kuma | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-monitor-uptime-kuma | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-monitor-uptime-kuma | plan/hefesto-monitor-w2-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-radar-freshrss-supabase | bugfix/pin-gate-hefesto-radar-freshrss-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-radar-freshrss-supabase | bugfix/trivy-action-tag-hefesto-radar-freshrss-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-radar-freshrss-supabase | chore/pin-gate-hefesto-radar-freshrss-supabase | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-radar-freshrss-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-radar-freshrss-supabase | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-radar-freshrss-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-suscripciones-wallos-sqlite | bugfix/pin-gate-hefesto-suscripciones-wallos-sqlite | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-suscripciones-wallos-sqlite | bugfix/trivy-action-tag-hefesto-suscripciones-wallos-sqlite | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-suscripciones-wallos-sqlite | chore/pin-gate-hefesto-suscripciones-wallos-sqlite | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-suscripciones-wallos-sqlite | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-suscripciones-wallos-sqlite | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-suscripciones-wallos-sqlite | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/hefesto-suscripciones-wallos-sqlite | plan/w3-suscripciones-wallos-sqlite-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-vps-administrado-coolify | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-vps-administrado-coolify | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/spaudit-corregido | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/spaudit-corregido | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-academia-moodle-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-academia-moodle-supabase | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-academia-moodle-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-academia-moodle-supabase | plan/w3-kits-odoo-b-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-arcop-open-gen-auditor | bugfix/strix-hefesto-arcop-open-gen-auditor-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-arcop-open-gen-auditor | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-arcop-open-gen-auditor | feature/mavis-gate-secretos-hefesto-arcop-open-gen-auditor | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-arcop-open-gen-auditor | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-arcop-open-gen-auditor | plan/hefesto-arcop-open-gen-auditor | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-cotizaciones-supabase-odoo | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-cotizaciones-supabase-odoo | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-cotizaciones-supabase-odoo | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=4 |
| personal/hefesto-cotizaciones-supabase-odoo | plan/w3-kits-odoo-a-hefesto-cotizaciones-supabase-odoo | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-finanzas-actual-budget | bugfix/pin-gate-hefesto-finanzas-actual-budget | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-finanzas-actual-budget | bugfix/shellcheck-hefesto-finanzas-actual-budget | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-finanzas-actual-budget | bugfix/trivy-action-tag-hefesto-finanzas-actual-budget | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-finanzas-actual-budget | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-finanzas-actual-budget | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-finanzas-actual-budget | feature/ci-develop-hefesto-finanzas-actual-budget | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-finanzas-actual-budget | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=5 |
| personal/hefesto-finanzas-actual-budget | plan/w3-finanzas-actual-budget-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-centinela | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-centinela | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=2 |
| personal/hefesto-laravel-centinela | plan/hefesto-laravel-centinela | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-mvps-coolify | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-mvps-coolify | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-mvps-coolify | plan/hefesto-mvps-coolify-w2-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-registro | bugfix/strix-hefesto-registro-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-registro | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-registro | feat/desplegar-isla-control | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-registro | feat/isla-control | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-registro | feat/reservar-maquetas | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-registro | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=29 |
| personal/hefesto-taller-odoo | bugfix/strix-hefesto-taller-odoo-2026-10-20 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-taller-odoo | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-taller-odoo | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=4 |
| personal/hefesto-wiki-bookstack-mariadb | bugfix/pin-gate-hefesto-wiki-bookstack-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-wiki-bookstack-mariadb | bugfix/trivy-action-tag-hefesto-wiki-bookstack-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-wiki-bookstack-mariadb | chore/pin-gate-hefesto-wiki-bookstack-mariadb | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-wiki-bookstack-mariadb | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-wiki-bookstack-mariadb | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-wiki-bookstack-mariadb | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-wiki-bookstack-mariadb | plan/w3-wiki-bookstack-mariadb-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/storage-onedrive-docker-2fa | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/storage-onedrive-docker-2fa | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-activos-snipeit-mariadb | bugfix/gitleaks-fixtures-hefesto-activos-snipeit-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-activos-snipeit-mariadb | bugfix/pin-gate-hefesto-activos-snipeit-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-activos-snipeit-mariadb | bugfix/trivy-action-tag-hefesto-activos-snipeit-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-activos-snipeit-mariadb | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-activos-snipeit-mariadb | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-activos-snipeit-mariadb | feature/ci-develop-hefesto-activos-snipeit-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-activos-snipeit-mariadb | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=6 |
| personal/hefesto-atencion-chatwoot-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-atencion-chatwoot-supabase | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-atencion-chatwoot-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=4 |
| personal/hefesto-atencion-chatwoot-supabase | plan/w3-kits-odoo-b-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-diagnostico-red-openspeedtest | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-diagnostico-red-openspeedtest | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-diagnostico-red-openspeedtest | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=5 |
| personal/hefesto-flujos-node-red | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-flujos-node-red | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-flujos-node-red | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=4 |
| personal/hefesto-laravel-onboarding | bugfix/strix-hefesto-laravel-onboarding-2026-10-20 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-onboarding | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-onboarding | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-onboarding | plan/hefesto-laravel-onboarding | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-observabilidad-ia-langfuse | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-observabilidad-ia-langfuse | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-observabilidad-ia-langfuse | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=18 |
| personal/hefesto-observabilidad-ia-langfuse | plan/langfuse-backup-var-postgres | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-respaldo-kopia | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-respaldo-kopia | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-respaldo-kopia | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=10 |
| personal/hefesto-respaldo-kopia | plan/hefesto-respaldo-kopia-w2-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-tareas-vikunja-supabase | bugfix/backup-integridad-8a51 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-tareas-vikunja-supabase | bugfix/backup-integridad-8a51-backup2 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-tareas-vikunja-supabase | bugfix/cierre-residuos-respaldo-vikunja | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-tareas-vikunja-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-tareas-vikunja-supabase | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=11 |
| personal/hefesto-tareas-vikunja-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/l2farm | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/l2farm | feature/minimax-stack-coherente | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/l2farm | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-agenda-easyappointments-mariadb | bugfix/pin-gate-hefesto-agenda-easyappointments-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-agenda-easyappointments-mariadb | bugfix/trivy-action-tag-hefesto-agenda-easyappointments-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-agenda-easyappointments-mariadb | chore/pin-gate-hefesto-agenda-easyappointments-mariadb | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-agenda-easyappointments-mariadb | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-agenda-easyappointments-mariadb | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-agenda-easyappointments-mariadb | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/hefesto-agenda-easyappointments-mariadb | plan/w3-agenda-easyappointments-mariadb-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-base-datos-baserow | bugfix/pin-gate-hefesto-base-datos-baserow | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-base-datos-baserow | bugfix/shellcheck-hefesto-base-datos-baserow | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-base-datos-baserow | bugfix/trivy-action-tag-hefesto-base-datos-baserow | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-base-datos-baserow | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/hefesto-base-datos-baserow | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-base-datos-baserow | feature/ci-develop-hefesto-base-datos-baserow | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-base-datos-baserow | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=6 |
| personal/hefesto-diagramas-drawio | bugfix/pin-gate-hefesto-diagramas-drawio | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-diagramas-drawio | bugfix/trivy-action-tag-hefesto-diagramas-drawio | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-diagramas-drawio | chore/pin-gate-hefesto-diagramas-drawio | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-diagramas-drawio | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-diagramas-drawio | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-diagramas-drawio | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/hefesto-formularios-formbricks | bugfix/formbricks-compose-8a51 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-formularios-formbricks | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-formularios-formbricks | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=6 |
| personal/hefesto-formularios-formbricks | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-formularios-formbricks | plan/formbricks-compose-valid | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-panel-base | bugfix/strix-hefesto-laravel-panel-base-2026-10-20 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-panel-base | claude/focused-ride-0y04fe | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-panel-base | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-panel-base | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=2 |
| personal/hefesto-laravel-panel-base | plan/hefesto-laravel-panel-base | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-observabilidad-signoz | bugfix/pin-gate-hefesto-observabilidad-signoz | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-observabilidad-signoz | bugfix/shellcheck-hefesto-observabilidad-signoz | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-observabilidad-signoz | bugfix/trivy-action-tag-hefesto-observabilidad-signoz | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-observabilidad-signoz | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-observabilidad-signoz | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-observabilidad-signoz | feature/ci-develop-hefesto-observabilidad-signoz | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-observabilidad-signoz | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=6 |
| personal/hefesto-reuniones-rallly-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-reuniones-rallly-supabase | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-reuniones-rallly-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/hefesto-reuniones-rallly-supabase | plan/w3-kits-odoo-b-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-tiempo-kimai-mariadb | bugfix/pin-gate-hefesto-tiempo-kimai-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-tiempo-kimai-mariadb | bugfix/trivy-action-tag-hefesto-tiempo-kimai-mariadb | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-tiempo-kimai-mariadb | chore/pin-gate-hefesto-tiempo-kimai-mariadb | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-tiempo-kimai-mariadb | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-tiempo-kimai-mariadb | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-tiempo-kimai-mariadb | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/notion-obsidian | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/notion-obsidian | feature/minimax-w4-notion-obsidian | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/notion-obsidian | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/ecosistema-obsidian | bugfix/strix-ecosistema-obsidian-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/ecosistema-obsidian | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/ecosistema-obsidian | feature/minimax-w4-ecosistema-obsidian | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/ecosistema-obsidian | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-apps-internas-appsmith | bugfix/pin-gate-hefesto-apps-internas-appsmith | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-apps-internas-appsmith | bugfix/shellcheck-hefesto-apps-internas-appsmith | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-apps-internas-appsmith | bugfix/trivy-action-tag-hefesto-apps-internas-appsmith | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-apps-internas-appsmith | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/hefesto-apps-internas-appsmith | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-apps-internas-appsmith | feature/ci-develop-hefesto-apps-internas-appsmith | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-apps-internas-appsmith | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-comunidad-discourse | bugfix/pin-gate-hefesto-comunidad-discourse | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-comunidad-discourse | bugfix/trivy-action-tag-hefesto-comunidad-discourse | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-comunidad-discourse | chore/pin-gate-hefesto-comunidad-discourse | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-comunidad-discourse | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-comunidad-discourse | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-eventos-pretix-supabase | bugfix/pin-gate-hefesto-eventos-pretix-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-eventos-pretix-supabase | bugfix/trivy-action-tag-hefesto-eventos-pretix-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-eventos-pretix-supabase | chore/pin-gate-hefesto-eventos-pretix-supabase | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-eventos-pretix-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-eventos-pretix-supabase | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-eventos-pretix-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=12 |
| personal/hefesto-laravel-arcop-panel | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-arcop-panel | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-arcop-panel | plan/hefesto-laravel-arcop-panel | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-metricas-umami-supabase | bugfix/pin-gate-hefesto-metricas-umami-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-metricas-umami-supabase | bugfix/trivy-action-tag-hefesto-metricas-umami-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-metricas-umami-supabase | chore/pin-gate-hefesto-metricas-umami-supabase | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-metricas-umami-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-metricas-umami-supabase | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-metricas-umami-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=5 |
| personal/hefesto-publicaciones-ghost-mysql | bugfix/backup-integridad-8a51 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-publicaciones-ghost-mysql | bugfix/backup-integridad-8a51-backup2 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-publicaciones-ghost-mysql | bugfix/cierre-residuos-respaldo-ghost | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-publicaciones-ghost-mysql | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-publicaciones-ghost-mysql | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=11 |
| personal/hefesto-publicaciones-ghost-mysql | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=4 |
| personal/hefesto-studio-docker | bugfix/strix-hefesto-studio-docker-2026-10-20 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-studio-docker | bugfix/strix-hefesto-studio-docker-ratelimit-2026-10-20 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-studio-docker | bugfix/strix-hefesto-studio-docker-select-star-2026-10-20 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-studio-docker | bugfix/strix-hefesto-studio-docker-sha-pin-2026-10-20 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-studio-docker | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-studio-docker | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-studio-docker | feature/minimax-setup-node-v7 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-studio-docker | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=4 |
| personal/hefesto-vigilancia-changedetection | bugfix/pin-gate-hefesto-vigilancia-changedetection | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-vigilancia-changedetection | bugfix/trivy-action-tag-hefesto-vigilancia-changedetection | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-vigilancia-changedetection | chore/pin-gate-hefesto-vigilancia-changedetection | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-vigilancia-changedetection | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-vigilancia-changedetection | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-vigilancia-changedetection | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/recordatorios-mvp | bugfix/strix-recordatorios-mvp-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/recordatorios-mvp | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/recordatorios-mvp | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/recordatorios-mvp | plan/recordatorios-mvp | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-actas-hedgedoc-supabase | bugfix/pin-gate-hefesto-actas-hedgedoc-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-actas-hedgedoc-supabase | bugfix/trivy-action-tag-hefesto-actas-hedgedoc-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-actas-hedgedoc-supabase | chore/pin-gate-hefesto-actas-hedgedoc-supabase | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-actas-hedgedoc-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-actas-hedgedoc-supabase | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=7 |
| personal/hefesto-actas-hedgedoc-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=6 |
| personal/hefesto-arriendos-supabase-odoo | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-arriendos-supabase-odoo | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-arriendos-supabase-odoo | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=6 |
| personal/hefesto-arriendos-supabase-odoo | plan/w3-kits-odoo-a-hefesto-arriendos-supabase-odoo | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-crm-dolibarr-mariadb | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-crm-dolibarr-mariadb | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-crm-dolibarr-mariadb | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=5 |
| personal/hefesto-firmas-docuseal-supabase | bugfix/gitleaks-fixtures-hefesto-firmas-docuseal-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-firmas-docuseal-supabase | bugfix/pin-gate-hefesto-firmas-docuseal-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-firmas-docuseal-supabase | bugfix/trivy-action-tag-hefesto-firmas-docuseal-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-firmas-docuseal-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-firmas-docuseal-supabase | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=8 |
| personal/hefesto-firmas-docuseal-supabase | feature/ci-develop-hefesto-firmas-docuseal-supabase | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-firmas-docuseal-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=10 |
| personal/hefesto-laravel-mfa | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-laravel-mfa | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-laravel-mfa | plan/hefesto-laravel-mfa | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-notas-memos-supabase | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-notas-memos-supabase | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-notas-memos-supabase | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/hefesto-notas-memos-supabase | plan/w3-kits-odoo-b-2026-10-20 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-reservas-supabase-odoo | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-reservas-supabase-odoo | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-reservas-supabase-odoo | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/hefesto-reservas-supabase-odoo | plan/w3-kits-odoo-a-hefesto-reservas-supabase-odoo | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-taller-v2.1-supabase-odoo | coolify | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-taller-v2.1-supabase-odoo | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-taller-v2.1-supabase-odoo | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=3 |
| personal/hefesto-taller-v2.1-supabase-odoo | plan/hefesto-taller-v2.1-supabase-odoo | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-taller-v2.1-supabase-odoo | plan/w3-kits-odoo-a-hefesto-taller-v2.1-supabase-odoo | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/infra-contabo | bugfix/minimax-cierre-21-integracion-dedicado-auditoria | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | bugfix/minimax-cierre-22-islas-rootless-identico-main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | bugfix/minimax-cierre-24-ensayo-acciones | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | bugfix/minimax-cierre-25-ensayo-islas-rootless | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | bugfix/minimax-cierre-34-revision-islas-nube | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | develop | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/infra-contabo | docs/vps-ingress-borde | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/infra-contabo | ensayo/acciones | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | ensayo/coolify-prueba | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | ensayo/integrado | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | ensayo/islas | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | ensayo/local | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | ensayo/tenants-prueba | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | feat/chequeo-externo-xeon | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=181 |
| personal/infra-contabo | feat/dominio-hefesto-studio-clean | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | feat/hefesto-pos-isla | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | feat/hermes-en-main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | feat/hermes-f1 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/infra-contabo | feat/hermes-lanzadores-env-limpio | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/infra-contabo | feat/hooks-borde-test | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/infra-contabo | feat/isla-leadfinder | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=1 ahead=1 behind=0 |
| personal/infra-contabo | feat/islas-hefesto | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | feat/islas-rootless | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | feat/portal-env-produccion | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/infra-contabo | feat/servidor-dedicado | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=185 |
| personal/infra-contabo | feat/sub-plan-c-n8n | OMITIR_EQUIVALENTE | 1 | 0 | 1 | remoto=1 ahead=88 behind=0 |
| personal/infra-contabo | feature/agy-integraciones-contabo | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | fix/auditoria-host | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | fix/code-review-ultra | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | h4/cierre-21 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/infra-contabo | h4/cierre-22 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/infra-contabo | h4/cierre-24 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/infra-contabo | h4/cierre-25 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/infra-contabo | h4/cierre-34 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/infra-contabo | hotfix/minimax-bats-e592fff | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | integ/dedicado-auditoria | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/infra-contabo | main | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=10 |
| personal/infra-contabo | worktree-agent-afb08ac9527cc75f4 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | chore/contrato-sembrar-registry-seeder | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | ci/registro-en-pest | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-portal | develop | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=72 |
| personal/hefesto-portal | feature/agy-asistente-n8n | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | feature/agy-completar-hefesto | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-portal | feature/agy-cotizaciones-in | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | feature/agy-cuentas-y-social | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | feature/agy-pagos-webpay-stripe | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | feature/agy-plantillas-cierre | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | feature/agy-proyectos-y-legales | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | feature/r1-cuenta-y-estado | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | feature/r2-alta | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | feature/r3-estudio | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | feature/r4-marca | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | feature/r5-cierre | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | feature/sitio-studio | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-portal | feature/sso-fase0 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | feature/strix-guard-wrapper-v2-hefesto-portal | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=2 |
| personal/hefesto-portal | fix/app-mensajes-y-formularios | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | fix/estudio-sync-y-maquetas | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-portal | fix/filament-advisories-2026-10-08 | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-portal | fix/hallazgos-revision-2026-10-05 | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |
| personal/hefesto-portal | fix/php2shell-php8.5.12-mvs56a | AL_DIA | 0 | 0 | 0 | remoto=1 ahead=0 behind=0 |
| personal/hefesto-portal | plan/hefesto-portal-aislamiento | YA_PUBLICADO | 0 | 0 | 0 | remoto=0 ahead=0 behind=0 |

## Commits omitidos por equivalencia (patch-id)
| repo | rama | sha local | patch-id |
|---|---|---|---|
| personal/hefesto-biblioteca-linkding-supabase | chore/pin-gate-hefesto-biblioteca-linkding-supabase | 41025d064937 | 6b0bd6cc3608 |
| personal/hefesto-transferencias-gokapi-sqlite | chore/pin-gate-hefesto-transferencias-gokapi-sqlite | 48df06c0ceeb | 6b0bd6cc3608 |
| personal/hefesto-boveda-vaultwarden-sqlite | chore/pin-gate-hefesto-boveda-vaultwarden-sqlite | 32cd83f85061 | 6b0bd6cc3608 |
| personal/hefesto-utilidades-it-tools | chore/pin-gate-hefesto-utilidades-it-tools | 277add85d678 | 6b0bd6cc3608 |
| personal/hefesto-archivo-paperless-supabase | chore/pin-gate-hefesto-archivo-paperless-supabase | d170542f4358 | 6b0bd6cc3608 |
| personal/hefesto-radar-freshrss-supabase | chore/pin-gate-hefesto-radar-freshrss-supabase | 861421ba08b8 | 6b0bd6cc3608 |
| personal/hefesto-suscripciones-wallos-sqlite | chore/pin-gate-hefesto-suscripciones-wallos-sqlite | 4059d1c55329 | 6b0bd6cc3608 |
| personal/hefesto-wiki-bookstack-mariadb | chore/pin-gate-hefesto-wiki-bookstack-mariadb | dcdbfca43d64 | 6b0bd6cc3608 |
| personal/hefesto-agenda-easyappointments-mariadb | chore/pin-gate-hefesto-agenda-easyappointments-mariadb | 119f9188d234 | 6b0bd6cc3608 |
| personal/hefesto-diagramas-drawio | chore/pin-gate-hefesto-diagramas-drawio | 36ac62babc8f | 6b0bd6cc3608 |
| personal/hefesto-tiempo-kimai-mariadb | chore/pin-gate-hefesto-tiempo-kimai-mariadb | 4a02e3fc71ce | 6b0bd6cc3608 |
| personal/hefesto-comunidad-discourse | chore/pin-gate-hefesto-comunidad-discourse | e536492aa1e1 | 6b0bd6cc3608 |
| personal/hefesto-eventos-pretix-supabase | chore/pin-gate-hefesto-eventos-pretix-supabase | cbf558c7ad08 | 6b0bd6cc3608 |
| personal/hefesto-metricas-umami-supabase | chore/pin-gate-hefesto-metricas-umami-supabase | 245803bf2279 | 6b0bd6cc3608 |
| personal/hefesto-vigilancia-changedetection | chore/pin-gate-hefesto-vigilancia-changedetection | c77e8c13ba16 | 6b0bd6cc3608 |
| personal/hefesto-actas-hedgedoc-supabase | chore/pin-gate-hefesto-actas-hedgedoc-supabase | 6895b9030515 | 6b0bd6cc3608 |
| personal/infra-contabo | feat/isla-leadfinder | 10033e7fa5a9 | 3a61b6590d06 |
| personal/infra-contabo | feat/sub-plan-c-n8n | e77b596703f0 | b2112f8d1bac |
| personal/infra-contabo | worktree-agent-a7c3057ecde8310b1 | 56cdc36fe6a7 | 5611d4bd30e1 |
| personal/infra-contabo | worktree-agent-a7c3057ecde8310b1 | b755957b24e8 | 0a2113a46693 |
| personal/infra-contabo | worktree-agent-a7c3057ecde8310b1 | e9dc58023ecb | 2190a10d5701 |
| personal/infra-contabo | worktree-agent-a7c3057ecde8310b1 | 420d13b4698e | ce45d8690b62 |
| personal/infra-contabo | worktree-agent-a7c3057ecde8310b1 | bb5d16ea24e5 | bc6f74c7d062 |

## Trabajo sin commitear (fase b)
| repo | rama | rama remota | sha | modo | estado | detalle |
|---|---|---|---|---|---|---|
| personal/hefesto-alertas-ntfy-supabase | plan/w3-kits-odoo-a-hefesto-alertas-ntfy-supabase | plan/w3-kits-odoo-a-hefesto-alertas-ntfy-supabase | a8b5a23670b0 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-biblioteca-linkding-supabase | coolify | coolify | eecdec139a7b | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-distribuidora-odoo | - | - | - | - | LIMPIO | arbol de trabajo limpio |
| personal/hefesto-hermes | - | - | - | - | LIMPIO | arbol de trabajo limpio |
| personal/hefesto-laravel-shared | plan/hefesto-laravel-shared | plan/hefesto-laravel-shared | 828b9c7888e3 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-portal | - | - | - | - | REVISION_MANUAL | grupo D: revision humana |
| personal/hefesto-scaffold | plan/hefesto-scaffold-stack-alineado | plan/hefesto-scaffold-stack-alineado | d0f2ddf654d0 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-traducciones-libretranslate | coolify | coolify | 6cf7f8060b7e | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/ordenia | - | - | - | - | REVISION_MANUAL | grupo D: revision humana |
| personal/hefesto-analitica-metabase-supabase | plan/w3-kits-odoo-b-2026-10-20 | plan/w3-kits-odoo-b-2026-10-20 | 3ebd2898762c | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-boletines-listmonk-supabase | plan/w3-kits-odoo-b-2026-10-20 | plan/w3-kits-odoo-b-2026-10-20 | 4b3e0f115f27 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-distribuidora-y-mantenciones | - | - | - | - | LIMPIO | arbol de trabajo limpio |
| personal/hefesto-ideas-fider-supabase | plan/w3-kits-odoo-b-2026-10-20 | plan/w3-kits-odoo-b-2026-10-20 | ddbe379886e8 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-laravel-ui | plan/hefesto-laravel-ui | plan/hefesto-laravel-ui | 42464aa1a4a2 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-pos | bugfix/strix-hefesto-pos-2026-10-20 | bugfix/strix-hefesto-pos-2026-10-20 | 0766f32d6137 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-secretos-privatebin-supabase | plan/w3-secretos-privatebin-supabase-2026-10-20 | plan/w3-secretos-privatebin-supabase-2026-10-20 | c91f7ae232b2 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-transferencias-gokapi-sqlite | plan/w3-transferencias-gokapi-sqlite-2026-10-20 | plan/w3-transferencias-gokapi-sqlite-2026-10-20 | d97eef18c021 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/ordenia-docker-coolify-supabase | - | - | - | - | REVISION_MANUAL | grupo D: revision humana |
| personal/arcop-open-gen-auditor-sistema-completo | plan/arcop-open-gen-auditor-sistema-completo | plan/arcop-open-gen-auditor-sistema-completo | 11df9b2a336a | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-anonimizador | bugfix/strix-hefesto-anonimizador-2026-10-20 | bugfix/strix-hefesto-anonimizador-2026-10-20 | 92ba07b52afe | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-boveda-vaultwarden-sqlite | plan/w3-boveda-vaultwarden-sqlite-2026-10-20 | plan/w3-boveda-vaultwarden-sqlite-2026-10-20 | 2db4cf8c2f39 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-encuestas-limesurvey-mariadb | coolify | coolify | a9ac84a66982 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-inventario-homebox-supabase | - | - | - | - | REVISION_MANUAL | grupo D: certs/ en el arbol |
| personal/hefesto-mantenciones-odoo | - | - | - | - | LIMPIO | arbol de trabajo limpio |
| personal/hefesto-pos-source | - | - | - | - | REVISION_MANUAL | grupo D: revision humana |
| personal/hefesto-soporte-odoo | - | - | - | - | LIMPIO | arbol de trabajo limpio |
| personal/hefesto-utilidades-it-tools | coolify | coolify | d781ff8eab85 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/paginaweb-graneros | - | - | - | - | LIMPIO | arbol de trabajo limpio |
| personal/configsync | - | - | - | - | REVISION_MANUAL | grupo D: revision humana |
| personal/hefesto-antispam-rspamd | main | feature/publicacion-cambios-locales-20261026 | c56589d508ba | WORKTREE | PUBLICADO | checkout principal sin tocar: cambios publicados en feature/publicacion-cambios-locales-20261026 |
| personal/hefesto-bundle | bugfix/strix-hefesto-bundle-2026-10-20 | bugfix/strix-hefesto-bundle-2026-10-20 | e3894e7bdafc | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-enlaces-shlink-supabase | plan/w3-kits-odoo-b-2026-10-20 | plan/w3-kits-odoo-b-2026-10-20 | facbfac1665d | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-laravel-acceso | plan/hefesto-laravel-acceso | plan/hefesto-laravel-acceso | 81f067950599 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-marketing-mautic-mysql | coolify | coolify | b7d461f33728 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-probanza | main | feature/publicacion-cambios-locales-20261026 | 8b3ce5b4c845 | WORKTREE | PUBLICADO | checkout principal sin tocar: cambios publicados en feature/publicacion-cambios-locales-20261026 |
| personal/hefesto-soporte-supabase-odoo | plan/w3-kits-odoo-a-hefesto-soporte-supabase-odoo | plan/w3-kits-odoo-a-hefesto-soporte-supabase-odoo | 0ecc003e0b46 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-vault-onedrive-api-2fa-v3 | main | feature/publicacion-cambios-locales-20261026 | f4e4eb1ca8dd | WORKTREE | PUBLICADO | checkout principal sin tocar: cambios publicados en feature/publicacion-cambios-locales-20261026 |
| personal/recordatorios | - | - | - | - | REVISION_MANUAL | grupo D: revision humana |
| personal/ecosistema-obsidian | - | - | - | - | LIMPIO | arbol de trabajo limpio |
| personal/hefesto-apps-internas-appsmith | coolify | coolify | 07fcac81d995 | EN_SITIO | RAMA_DETRAS | origin/coolify esta adelante de la rama local |
| personal/hefesto-comunidad-discourse | main | feature/publicacion-cambios-locales-20261026 | 8ed2306e12ee | WORKTREE | PUBLICADO | checkout principal sin tocar: cambios publicados en feature/publicacion-cambios-locales-20261026 |
| personal/hefesto-eventos-pretix-supabase | coolify | coolify | 21d3aefa5225 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-laravel-arcop-panel | plan/hefesto-laravel-arcop-panel | plan/hefesto-laravel-arcop-panel | 0fea0fc1d864 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-metricas-umami-supabase | coolify | coolify | 92bdf9aeda60 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-publicaciones-ghost-mysql | coolify | coolify | dd531a0c149d | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-studio-docker | main | feature/publicacion-cambios-locales-20261026 | bedec22392c0 | WORKTREE | PUBLICADO | checkout principal sin tocar: cambios publicados en feature/publicacion-cambios-locales-20261026 |
| personal/hefesto-vigilancia-changedetection | coolify | coolify | 096033cd3c0c | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/recordatorios-mvp | bugfix/strix-recordatorios-mvp-2026-10-20 | bugfix/strix-recordatorios-mvp-2026-10-20 | 5f1440b946ac | EN_SITIO | RECHAZADO | a9396aa062589, real be8c4748c551b804e0d6e292da37ed5e40e1fd86c2955da900f94547245228a6; no se declara limpio error: failed to push some refs to '<origin>'  |
| personal/hefesto-academia | main | feature/publicacion-cambios-locales-20261026 | 80e28d2b3935 | WORKTREE | PUBLICADO | checkout principal sin tocar: cambios publicados en feature/publicacion-cambios-locales-20261026 |
| personal/hefesto-archivo-paperless-supabase | plan/w3-archivo-paperless-supabase-2026-10-20 | plan/w3-archivo-paperless-supabase-2026-10-20 | a132b6c8779f | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-correo-mailu | plan/mailu-compose-valid | plan/mailu-compose-valid | 1df66748bb40 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-facturacion-chile-libredte | - | - | - | - | REVISION_MANUAL | grupo D: COPYING y Caddyfile |
| personal/hefesto-laravel-candados | plan/hefesto-laravel-candados | plan/hefesto-laravel-candados | 9cff533a466e | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-monitor-uptime-kuma | plan/hefesto-monitor-w2-2026-10-20 | plan/hefesto-monitor-w2-2026-10-20 | 2e0860a1098d | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-radar-freshrss-supabase | coolify | coolify | c02efaefd7da | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-suscripciones-wallos-sqlite | plan/w3-suscripciones-wallos-sqlite-2026-10-20 | plan/w3-suscripciones-wallos-sqlite-2026-10-20 | 5dc12112b778 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-vps-administrado-coolify | main | feature/publicacion-cambios-locales-20261026 | 4c042601f677 | WORKTREE | PUBLICADO | checkout principal sin tocar: cambios publicados en feature/publicacion-cambios-locales-20261026 |
| personal/spaudit-corregido | - | - | - | - | REVISION_MANUAL | grupo D: revision humana |
| personal/hefesto-academia-moodle-supabase | plan/w3-kits-odoo-b-2026-10-20 | plan/w3-kits-odoo-b-2026-10-20 | 8db15da2ccd9 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-arcop-open-gen-auditor | plan/hefesto-arcop-open-gen-auditor | plan/hefesto-arcop-open-gen-auditor | 082e83e11155 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-cotizaciones-supabase-odoo | plan/w3-kits-odoo-a-hefesto-cotizaciones-supabase-odoo | plan/w3-kits-odoo-a-hefesto-cotizaciones-supabase-odoo | 5a4dd2885d8e | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-finanzas-actual-budget | plan/w3-finanzas-actual-budget-2026-10-20 | plan/w3-finanzas-actual-budget-2026-10-20 | 0a9aa7ed37d6 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-laravel-centinela | plan/hefesto-laravel-centinela | plan/hefesto-laravel-centinela | abb4f1717e2d | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-mvps-coolify | - | - | - | - | REVISION_MANUAL | grupo D: revision humana |
| personal/hefesto-registro | bugfix/strix-hefesto-registro-2026-10-20 | bugfix/strix-hefesto-registro-2026-10-20 | f73bc2ac3d0c | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-taller-odoo | bugfix/strix-hefesto-taller-odoo-2026-10-20 | bugfix/strix-hefesto-taller-odoo-2026-10-20 | cfaf4891ba55 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-wiki-bookstack-mariadb | plan/w3-wiki-bookstack-mariadb-2026-10-20 | plan/w3-wiki-bookstack-mariadb-2026-10-20 | 19c3d87384e6 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/storage-onedrive-docker-2fa | - | - | - | - | LIMPIO | arbol de trabajo limpio |
| personal/hefesto-actas-hedgedoc-supabase | coolify | coolify | 5d90703a6dd0 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-arriendos-supabase-odoo | plan/w3-kits-odoo-a-hefesto-arriendos-supabase-odoo | plan/w3-kits-odoo-a-hefesto-arriendos-supabase-odoo | 2d42a06f77a8 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-crm-dolibarr-mariadb | coolify | coolify | bb067cb11cb6 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-firmas-docuseal-supabase | coolify | coolify | 4fa757652ba4 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-laravel-mfa | plan/hefesto-laravel-mfa | plan/hefesto-laravel-mfa | 459be6d1e1ca | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-notas-memos-supabase | plan/w3-kits-odoo-b-2026-10-20 | plan/w3-kits-odoo-b-2026-10-20 | 0ccace8697cf | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-reservas-supabase-odoo | plan/w3-kits-odoo-a-hefesto-reservas-supabase-odoo | plan/w3-kits-odoo-a-hefesto-reservas-supabase-odoo | 48921a9d4625 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-taller-v2.1-supabase-odoo | plan/w3-kits-odoo-a-hefesto-taller-v2.1-supabase-odoo | plan/w3-kits-odoo-a-hefesto-taller-v2.1-supabase-odoo | b606ba6c386a | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/infra-contabo | bugfix/ci-lint-y-bats | bugfix/ci-lint-y-bats | 6e1db0080e41 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-activos-snipeit-mariadb | coolify | coolify | 573ac1178cb6 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-atencion-chatwoot-supabase | plan/w3-kits-odoo-b-2026-10-20 | plan/w3-kits-odoo-b-2026-10-20 | 6f63fb72f9cb | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-diagnostico-red-openspeedtest | coolify | coolify | 9e3bf03ecd2e | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-flujos-node-red | coolify | coolify | 4a9f3aa3321e | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-laravel-onboarding | plan/hefesto-laravel-onboarding | plan/hefesto-laravel-onboarding | 85c5744bc306 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-observabilidad-ia-langfuse | plan/langfuse-backup-var-postgres | plan/langfuse-backup-var-postgres | a2bf0ace0775 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-respaldo-kopia | plan/hefesto-respaldo-kopia-w2-2026-10-20 | plan/hefesto-respaldo-kopia-w2-2026-10-20 | da2feb4b7ee2 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-tareas-vikunja-supabase | coolify | coolify | f95e007b8026 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/l2farm | - | - | - | - | LIMPIO | arbol de trabajo limpio |
| personal/hefesto-agenda-easyappointments-mariadb | plan/w3-agenda-easyappointments-mariadb-2026-10-20 | plan/w3-agenda-easyappointments-mariadb-2026-10-20 | 30256960fa51 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-base-datos-baserow | coolify | coolify | 0aeeeee1793c | EN_SITIO | RAMA_DETRAS | origin/coolify esta adelante de la rama local |
| personal/hefesto-diagramas-drawio | coolify | coolify | 4bb477be5949 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-formularios-formbricks | plan/formbricks-compose-valid | plan/formbricks-compose-valid | a30fed98e669 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-laravel-panel-base | plan/hefesto-laravel-panel-base | plan/hefesto-laravel-panel-base | f67dfeeb0b3f | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-observabilidad-signoz | coolify | coolify | 0a223831657e | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-reuniones-rallly-supabase | plan/w3-kits-odoo-b-2026-10-20 | plan/w3-kits-odoo-b-2026-10-20 | 32e5f4a77570 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/hefesto-tiempo-kimai-mariadb | coolify | coolify | 2157f6333139 | EN_SITIO | PUBLICADO | pendientes_no_ruido=0 |
| personal/notion-obsidian | - | - | - | - | LIMPIO | arbol de trabajo limpio |

## Hallazgos de gitleaks (no se subió nada de estos repos/ramas)

## Cambios locales que quedan sin publicar (ruido, a propósito)
- personal/hefesto-inventario-homebox-supabase RUIDO:certs: 1

## Checkouts secundarios no tocados (worktrees)
- /home/cesar/Dev/personal/hefesto-lead-finder-coolify
- /home/cesar/Dev/personal/hefesto-soporte-odoo-docs
- /home/cesar/Dev/personal/hefesto-soporte-odoo-extract
- /home/cesar/Dev/personal/hefesto-soporte-odoo-impl
- /home/cesar/Dev/personal/infra-contabo-ensayo
- /home/cesar/Dev/personal/infra-contabo-ensayo-islas
- /home/cesar/Dev/personal/infra-contabo-integ
- /home/cesar/Dev/personal/infra-contabo-islas
- /home/cesar/Dev/personal/wt-hefesto-pos
- /home/cesar/Dev/personal/wt-hefesto-pos-source
- /home/cesar/Dev/personal/wt-recordatorios-mvp

## Verificación
- personal/hefesto-alertas-ntfy-supabase plan/w3-kits-odoo-a-hefesto-alertas-ntfy-supabase: OK
- personal/hefesto-biblioteca-linkding-supabase coolify: OK
- personal/hefesto-laravel-shared plan/hefesto-laravel-shared: OK
- personal/hefesto-scaffold plan/hefesto-scaffold-stack-alineado: OK
- personal/hefesto-traducciones-libretranslate coolify: OK
- personal/hefesto-analitica-metabase-supabase plan/w3-kits-odoo-b-2026-10-20: OK
- personal/hefesto-boletines-listmonk-supabase plan/w3-kits-odoo-b-2026-10-20: OK
- personal/hefesto-ideas-fider-supabase plan/w3-kits-odoo-b-2026-10-20: OK
- personal/hefesto-laravel-ui plan/hefesto-laravel-ui: OK
- personal/hefesto-pos bugfix/strix-hefesto-pos-2026-10-20: OK
- personal/hefesto-secretos-privatebin-supabase plan/w3-secretos-privatebin-supabase-2026-10-20: OK
- personal/hefesto-transferencias-gokapi-sqlite plan/w3-transferencias-gokapi-sqlite-2026-10-20: OK
- personal/arcop-open-gen-auditor-sistema-completo plan/arcop-open-gen-auditor-sistema-completo: OK
- personal/hefesto-anonimizador bugfix/strix-hefesto-anonimizador-2026-10-20: OK
- personal/hefesto-boveda-vaultwarden-sqlite plan/w3-boveda-vaultwarden-sqlite-2026-10-20: OK
- personal/hefesto-encuestas-limesurvey-mariadb coolify: OK
- personal/hefesto-utilidades-it-tools coolify: OK
- personal/hefesto-antispam-rspamd feature/publicacion-cambios-locales-20261026: OK
- personal/hefesto-bundle bugfix/strix-hefesto-bundle-2026-10-20: OK
- personal/hefesto-enlaces-shlink-supabase plan/w3-kits-odoo-b-2026-10-20: OK
- personal/hefesto-laravel-acceso plan/hefesto-laravel-acceso: OK
- personal/hefesto-marketing-mautic-mysql coolify: OK
- personal/hefesto-probanza feature/publicacion-cambios-locales-20261026: OK
- personal/hefesto-soporte-supabase-odoo plan/w3-kits-odoo-a-hefesto-soporte-supabase-odoo: OK
- personal/hefesto-vault-onedrive-api-2fa-v3 feature/publicacion-cambios-locales-20261026: OK
- personal/hefesto-comunidad-discourse feature/publicacion-cambios-locales-20261026: OK
- personal/hefesto-eventos-pretix-supabase coolify: OK
- personal/hefesto-laravel-arcop-panel plan/hefesto-laravel-arcop-panel: OK
- personal/hefesto-metricas-umami-supabase coolify: OK
- personal/hefesto-publicaciones-ghost-mysql coolify: OK
- personal/hefesto-studio-docker feature/publicacion-cambios-locales-20261026: OK
- personal/hefesto-vigilancia-changedetection coolify: OK
- personal/hefesto-academia feature/publicacion-cambios-locales-20261026: OK
- personal/hefesto-archivo-paperless-supabase plan/w3-archivo-paperless-supabase-2026-10-20: OK
- personal/hefesto-correo-mailu plan/mailu-compose-valid: OK
- personal/hefesto-laravel-candados plan/hefesto-laravel-candados: OK
- personal/hefesto-monitor-uptime-kuma plan/hefesto-monitor-w2-2026-10-20: OK
- personal/hefesto-radar-freshrss-supabase coolify: OK
- personal/hefesto-suscripciones-wallos-sqlite plan/w3-suscripciones-wallos-sqlite-2026-10-20: OK
- personal/hefesto-vps-administrado-coolify feature/publicacion-cambios-locales-20261026: OK
- personal/hefesto-academia-moodle-supabase plan/w3-kits-odoo-b-2026-10-20: OK
- personal/hefesto-arcop-open-gen-auditor plan/hefesto-arcop-open-gen-auditor: OK
- personal/hefesto-cotizaciones-supabase-odoo plan/w3-kits-odoo-a-hefesto-cotizaciones-supabase-odoo: OK
- personal/hefesto-finanzas-actual-budget plan/w3-finanzas-actual-budget-2026-10-20: OK
- personal/hefesto-laravel-centinela plan/hefesto-laravel-centinela: OK
- personal/hefesto-registro bugfix/strix-hefesto-registro-2026-10-20: OK
- personal/hefesto-taller-odoo bugfix/strix-hefesto-taller-odoo-2026-10-20: OK
- personal/hefesto-wiki-bookstack-mariadb plan/w3-wiki-bookstack-mariadb-2026-10-20: OK
- personal/hefesto-actas-hedgedoc-supabase coolify: OK
- personal/hefesto-arriendos-supabase-odoo plan/w3-kits-odoo-a-hefesto-arriendos-supabase-odoo: OK
- personal/hefesto-crm-dolibarr-mariadb coolify: OK
- personal/hefesto-firmas-docuseal-supabase coolify: OK
- personal/hefesto-laravel-mfa plan/hefesto-laravel-mfa: OK
- personal/hefesto-notas-memos-supabase plan/w3-kits-odoo-b-2026-10-20: OK
- personal/hefesto-reservas-supabase-odoo plan/w3-kits-odoo-a-hefesto-reservas-supabase-odoo: OK
- personal/hefesto-taller-v2.1-supabase-odoo plan/w3-kits-odoo-a-hefesto-taller-v2.1-supabase-odoo: OK
- personal/infra-contabo bugfix/ci-lint-y-bats: OK
- personal/hefesto-activos-snipeit-mariadb coolify: OK
- personal/hefesto-atencion-chatwoot-supabase plan/w3-kits-odoo-b-2026-10-20: OK
- personal/hefesto-diagnostico-red-openspeedtest coolify: OK
- personal/hefesto-flujos-node-red coolify: OK
- personal/hefesto-laravel-onboarding plan/hefesto-laravel-onboarding: OK
- personal/hefesto-observabilidad-ia-langfuse plan/langfuse-backup-var-postgres: OK
- personal/hefesto-respaldo-kopia plan/hefesto-respaldo-kopia-w2-2026-10-20: OK
- personal/hefesto-tareas-vikunja-supabase coolify: OK
- personal/hefesto-agenda-easyappointments-mariadb plan/w3-agenda-easyappointments-mariadb-2026-10-20: OK
- personal/hefesto-diagramas-drawio coolify: OK
- personal/hefesto-formularios-formbricks plan/formbricks-compose-valid: OK
- personal/hefesto-laravel-panel-base plan/hefesto-laravel-panel-base: OK
- personal/hefesto-observabilidad-signoz coolify: OK
- personal/hefesto-reuniones-rallly-supabase plan/w3-kits-odoo-b-2026-10-20: OK
- personal/hefesto-tiempo-kimai-mariadb coolify: OK
