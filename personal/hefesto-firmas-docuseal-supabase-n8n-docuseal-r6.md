# hefesto-firmas-docuseal-supabase — n8n-docuseal-r6 (10-dic)

- Kit n8n de DocuSeal (webhook autenticado → aviso por correo de firmas, rechazos y vencimientos), construido en
  38fd13d..690efa5 (20/20 tests). Estado del arnés perdido ~16:53: re-sellado con una ronda Opus (objeciones de plan
  ya ejecutado; ver «Sellado forzado» del plan), base.txt = 8d27d73.
- Revisión Opus: APROBADO (compuerta mecánica apagada, motivo en compuerta-apagada-20261210.md).
- PR #9 a develop, CI verde (2 jobs x 2 runs). Sin merge: toca .github/workflows/ci.yml.
- Pendiente César: validar id numérico del payload antes del correo (objeción menor, iría en -r7);
  setup-node@v4 sin fijar por SHA en este repo (mismo caso que n8n-paperless-ci-pin).
