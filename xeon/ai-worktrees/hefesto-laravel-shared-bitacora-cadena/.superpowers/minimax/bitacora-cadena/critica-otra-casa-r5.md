cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:02:02-03:00 contexto: git archive HEAD 1b7157c + .superpowers/minimax/bitacora-cadena/plan.md
---
- **[FONDO] Líneas 182–184 y 691–703:** T1.20 exige que el `SELECT ... FOR UPDATE` sea la única consulta a `privacidad_bitacora_cabezas` antes del INSERT, pero `tomarCabeza()` siempre ejecuta antes un `exists()` sin candado. El test prescrito fallaría incluso con la implementación que el plan exige. **Corrección exacta:** permitir explícitamente ese `exists()` y, cuando corresponda, el `insertOrIgnore`; comprobar que la lectura de `secuencia` y `hash` se hace únicamente con `FOR UPDATE` y que esa lectura, el INSERT y el UPDATE ocurren dentro de la misma transacción.

CRITICA: OBJECIONES
--- rc=0
