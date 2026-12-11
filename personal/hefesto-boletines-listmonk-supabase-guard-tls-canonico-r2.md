# hefesto-boletines-listmonk-supabase — guard-tls-canonico-r2 (10-dic)

- Revisión: APROBADO (Opus, revision-1).
- Commits: `58a56a3` (README sin DB_SSL_PARAMS, ficheros canónicos), `9bb3435` (candados guard único + 11 mordidas).
- Verificación local: bats 1..173, shellcheck/bash -n/sh -n, coolify-check OK, gitleaks/red-team/UPD sin altos.
- PR #5 a develop, en BORRADOR, CI verde. Sin merge: César decide el re-alcance (verificador aparte, cableado compose/ops, commits de respaldo/restauración 457960c/57e7572/5200e9b — posible PR separada).
- Pendientes: ops/configure.sh no falla sin PGSSLMODE ni valida PGHOSTADDR; ops/tls_destino.sh sin rastrear en el checkout principal (idéntico, ajeno).
