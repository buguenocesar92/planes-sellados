# openproject-kit-ci / -r2 — CI de la PR #3 en verde (2026-12-10)

- PR Hefesto-spa/hefesto-proyectos-openproject-postgresql-supabase#3 (rama feature/minimax-kit-contrato-ensayo), NO fusionada (zona sensible).
- db5f5cd: `scripts/preflight.sh:101` `-nt` (SC3013 con shellcheck 0.9.0 del runner) -> `find -H ... -prune -newer`; test bats nuevo de la rama "CA no mas nueva".
- 2fc40ce: `.gitleaksignore` con las 10 huellas exactas de valores de prueba del historico (el paso gitleaks nunca habia corrido: shellcheck cortaba el job).
- gh pr checks 3: 4/4 pass (rc=0). Revision r2: APROBADO (opus).
- Pendientes: fusionar con merge commit (no squash: rompe huellas); fijar trivy-action por SHA; test intermitente "el cliente usa la CA saneada" (mtime de grano grueso; fallo 1 vez en CI, verde al relanzar); slug openproject-kit-ci sin revision de codigo (estado sellado perdido tras revision-1 mecanica).
