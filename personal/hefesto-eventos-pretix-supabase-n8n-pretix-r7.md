# hefesto-eventos-pretix-supabase — n8n-pretix-r7 (10-dic) — ZONA SENSIBLE (cobros, solo lectura)

- Rama feature/n8n-workflows: f8ca606 (merge de develop, Paso 1.0), fdfbc63 (contrato), 315886f (workflows pedido-nuevo y
  resumen-checkin, mutar.sh, paso CI), 5c073e6 (README), + commit del arquitecto que saca el plan versionado por error.
- Verificación: node --test 35/35; seis mutaciones en rojo por el motivo esperado (hubo una primera tanda inválida exit 127,
  repetida bien); typeVersion contra n8n-nodes-base@1.64.0; red-team-fuzzer sin hallazgos; universal-pattern-detector 0 archivos.
- Revisión: Claude Opus APROBADO (revision-2; revision-1 compuerta mecánica, apagada con motivo).
- PR #9 a develop, CI verde. Sin merge: zona sensible (cobros).
