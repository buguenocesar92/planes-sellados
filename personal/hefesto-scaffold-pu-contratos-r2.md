# hefesto-scaffold · pu-contratos-r2 (carril abierto: T7–T8 esperan #155)

## Auditoría de procesos MiniMax (3-dic, regla de César)
Constructor: MiniMax-M3 construyó las Tareas 1–5 (6bad57dc…8ea1db7a, 2-dic 02:53–03:07); su log se sobrescribió con un
reintento de 04:10 que solo dio 429. La Tarea 6 (7a3431ba, `Entitlements`) la construyó el constructor Claude. Zona
sensible (derechos, MFA y aceptaciones en los esquemas): **T7–T8 van con `CONSTRUCTOR_MODELO=sonnet`, nunca MiniMax**.
- a) Push: 0 en los logs; el reflog no registra push de la rama. Cumple.
- b) Docker: 0 apariciones; sin «## Docker permitido». Cumple.
- c) Evidencia: inicio=fin (12/12); 0 `CARGA_MAX`, `SKIP_PREPUSH` o `--no-verify`. Cumple.
- d) Ramas: el reflog de HEAD no muestra cambios de rama; el diff solo toca `schemas/*` y
  `packages/hefesto-php/src/Core/Entitlements/*` con sus tests, lo que fija el plan. Cumple.
- e) Arnés: sin cambios atribuibles al constructor. `~/.config-claude/hooks/guard-bash.sh` tiene mtime 2026-12-01 20:26, antes de cualquier corrida de MiniMax de estos carriles (la primera, 2-dic 02:4x). Los commits de la skill posteriores (2-dic 05:58 y 3-dic 13:53, «zonas sensibles…» e integración de compuertas) son de otras sesiones y posteriores a las corridas. Ningún log del constructor menciona la skill ni los hooks.
