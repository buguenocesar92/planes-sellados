# hefesto-wiki-bookstack-mariadb — n8n-bookstack-r5 (10-dic)

- Revisión: APROBADO (Opus, revision-2; revision-1 fue compuerta mecánica por el espejo perdido).
- Commits: 510ecdb (contrato), fa855d6 (workflow, README mínimo, CI), e87ae53 (README completo).
- Desviación autorizada del literal: parametros.py usa itertools.pairwise (el literal no pasaba ruff RUF007). Ajustar la plantilla.
- Incidente: el directorio de estado del arquitecto se borró tras el sellado (también en guard-tls-canonico-r2, n8n-libretranslate-r6, n8n-snipeit-r7). Restaurado desde el worktree con base 29dbddd. Causa sin identificar.
- PR #12 a develop, CI 2/2 verde. Sin merge: toca ci.yml. Validación solo estructural (sin n8n/BookStack reales).
