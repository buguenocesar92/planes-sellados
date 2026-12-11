**ANULADA (29-nov): Fable 5.2 restaurado. Vigente: orden-fable-restaurado-20261129.md**

# Orden de César (29-nov 18:33): relevo de Fable

- Fable 5.2 está agotado hasta el **3-dic a las 13:00**. Desde ahora arquitecta **Opus 5.5**: `CLAUDE_ARQUITECTO_MODEL=claude-opus-5-5`, y los subagentes se lanzan con `model: opus`.
- Codex vuelve a las **19:27**. Hasta entonces revisa Antigravity si está autenticado; si no, Opus. En muni no hay Copilot.
- Relanzar con Opus los subagentes que murieron por 429 (su trabajo queda en disco: retomarlo, no empezar de cero).
- Seguir con la parte de las órdenes vigentes que le toca a cada uno sin esperar confirmación: `orden-roles-20261129.md`, con la misma prioridad (seguridad-graneros → inventario → resto de muni → Hefesto → Xeon).
- Cuidar la carga del Xeon: todo lo pesado por `~/bin/carga-segura`; no lanzar más si `free -g` da menos de 8 GB disponibles o la carga pasa de 30. A las 18:33 había 16 GB disponibles y carga 16.
- El resto de la orden de roles sigue igual. Cuando vuelva Fable (3-dic 13:00), volver a `claude-fable-5-2`.
