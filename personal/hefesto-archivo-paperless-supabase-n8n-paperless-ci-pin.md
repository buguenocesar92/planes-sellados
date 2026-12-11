# hefesto-archivo-paperless-supabase — n8n-paperless-ci-pin (10-dic)

- Fija actions/setup-node por SHA 49933ea5288caeca8642d1e84afbd3f7d6820020 (v4.4.0 = v4 hoy, gh api) y el test de
  contrato lo exige (5 mutaciones en rojo). Commit fd26a84. PR #10 (n8n-paperless-r7) no se revirtió.
- Revisión Opus: APROBADO. PR #11 a develop, CI 2/2 verde; el log descarga setup-node por ese SHA, sin aviso de Node 20.
  Sin merge (CI).
- Pendiente: fijar checkout/setup-python/trivy-action por SHA y migrar a setup-node v5/v6 (plan de endurecimiento CI).
