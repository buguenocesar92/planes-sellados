# hefesto-pos: pos-paridad-nucleo-2 (2-dic)

- PR: buguenocesar92/hefesto-pos#5 → develop, HEAD 99abfd6. CI de GitHub (tests, tsc, build) en pass; evidencia estricta
  `pr-verde.sh` (headRefOid = HEAD, todos los buckets pass/skipping).
- Commits: af1b27f, d9da377, 5b0d768, f94371a (plan anterior) + f9e1fdb (costo ponderado con stock heredado negativo),
  99abfd6 (CI también en PR a develop).
- Revisión: Codex APROBADO-PROVISIONAL, confirmado por Claude (opus) APROBADO.
- Constructor: MiniMax (cuenta principal).
- Observación no bloqueante: comentario de `lib/money.ts:97` («u omisión», «nunca negativo» depende de `unitCost` validado).
- Reemplaza al slug `pos-paridad-nucleo` (bloque cortado en su verificacion.txt, no editado).
