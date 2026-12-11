# recordatorios-mvp: vínculo de Telegram en dos pasos (2-dic)

- PR #7 https://github.com/buguenocesar92/recordatorios-mvp/pull/7 (bugfix/claude-auditoria-telegram → main), head 8818825.
- Qué: el bot ya no vincula al reclamar el token; entrega un código de un uso y la web lo confirma con aal2 (`confirm_telegram_link`); desvincular solo por RPC (`unlink_telegram`, se retira el `delete` directo y la política `tl_delete`); el alias del aviso sin enlaces, dominios ni @usuarios.
- Constructor sonnet (MiniMax sin cupo); evidencia remota por fases: rojo pgTAP (T1), rojo Deno con pgTAP y tipos al día (T2), verde de T1, T2 y final en el mismo run.
- Desvíos: tipos de `database.ts` transcritos a mano (dos entradas) porque gen-types exige docker; el CI los comparó byte a byte y pasaron. Enmienda del arquitecto: `tl_delete` queda anotada como retirada en graduacion.md (el candado exige toda política creada por alguna migración); el primer rojo de T2 no valía y se repitió.
- Cambios heredados del 1-dic apartados en `.superpowers/minimax/auditoria-telegram/heredado-20261201.patch` y `heredado-062.sql` (no reutilizados).
- Revisión: Codex APROBADO (provisional, zona sensible) y confirmación Claude APROBADO. Control manual OK. CI 3/3 pass, headRefOid = HEAD.
- Pendiente: merge (coordinador).
