cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T18:41:56-03:00 contexto: git archive HEAD 1a7e9b3 + .superpowers/minimax/sin-xeon-r2/plan.md
---
1. **[FONDO]** La política acepta etiquetas como `isla-a` o `isla-foo--bar`: `tests/runners-ci.bats:24` usa `isla-[a-z0-9][a-z0-9-]*`, pero el rol solo admite slugs `^[a-z][a-z0-9]{2,19}$` (`roles/islas/tasks/validar.yml:11`) y forma la etiqueta a partir de ese slug (`roles/islas/tasks/isla.yml:461`). La respuesta de rondas 4/5 lo deja como deuda porque hoy no hay jobs de despliegue (`plan.md:483-485, 494`), pero eso hace que la prueba de política permita configuraciones inválidas justo cuando se agregue uno; si existe un runner propio con esa etiqueta, podría seleccionarse. Cambia la regex a `r"isla-[a-z][a-z0-9]{2,19}"` y añade al fixture una isla inválida que deba rechazarse.

CRITICA: OBJECIONES
--- rc=0
