cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:57:29-03:00 contexto: git archive HEAD 1b7157c + .superpowers/minimax/bitacora-cadena/plan.md
---
- **[FONDO] Líneas 449–457 y criterio T1.27 (líneas 739–776):** el `down()` restaura en `sistema` la colación actual de `evento`, suponiendo que era la colación original de `sistema`. Si un adoptante tenía esas columnas con colaciones distintas antes de la migración, el rollback cambia la de `sistema` y no recupera el esquema previo. **Corrección exacta:** guardar durante `up()` la colación original de `sistema` en un lugar persistente que sobreviva al proceso y usarla en `down()`; alternativamente, comprobar antes del cambio que `sistema` y `evento` tienen la misma colación y abortar con un error claro si no. Añadir un criterio que cubra esa diferencia.

CRITICA: OBJECIONES
--- rc=0
