cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:31:41-03:00 contexto: git archive HEAD 1b7157c + .superpowers/minimax/bitacora-cadena/plan.md
---
- **[FONDO] Líneas 57, 139 y 145–146:** el plan hashea solo los primeros 19 caracteres de `ocurrido_en` y `created_at`, suponiendo que la base siempre guarda precisión de segundos. SQLite no impone ese formato: acepta texto con fracciones o sufijos. Como la cadena también contempla sustituciones mediante `DELETE` + `INSERT`, cambiar una fecha de `2026-01-01 10:00:00` a `2026-01-01 10:00:00.123456` conservando el hash podría pasar la verificación. **Corrección:** validar que ambas fechas crudas tengan exactamente el formato de 19 caracteres antes de hashear; marcar como alteración —y hacer que el backfill falle indicando el `id`— si no lo cumplen. Añadir una prueba que sustituya cada fecha por un valor con el mismo prefijo y una fracción, y exija que se detecte.

CRITICA: OBJECIONES
--- rc=0
