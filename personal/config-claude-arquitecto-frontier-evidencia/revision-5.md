El ítem de la revisión anterior está corregido: `SKILL.md:31` ya describe `env -i` y la lista blanca. Las 16 pruebas de aceptación están presentes y las tareas 1 a 5 se cumplen contra el diff.

La evidencia final registra bats en 205/205, con el test de bwrap real como `ok` y no `skip`. ShellCheck solo muestra los 3 avisos de Copilot, ajenos a este cambio. Esa evidencia es de `53914ec`; después solo hay un commit de documentación (`8502f2d`). Queda un defecto en los tests:

1. `skills/minimax-con-arquitecto-claude/tests/respaldo.bats:666-673`: el test «Gemini no hereda las credenciales del entorno» no prueba lo que dice.
   - **Qué está mal:** las asignaciones `ANTHROPIC_BASE_URL=…`, `ANTHROPIC_AUTH_TOKEN=…`, `GH_TOKEN=…`, etc. terminan con continuación de línea en `mock_salida agy "$PLAN"` (línea 672), así que solo aplican a esa función. El `run bash "$ARQ" planificar demo "x"` de la línea 673 no recibe ninguna de esas variables.
   - **Consecuencia:** las comprobaciones negativas de credenciales pasan siempre. Si alguien añade `GH_TOKEN` o `ANTHROPIC_AUTH_TOKEN` a `_entorno_agy`, el test sigue en verde. La afirmación del commit `3c9f768` de que la lista blanca «se comprueba con más credenciales» no se cumple.
   - **Corrección exacta:**
     - Poner `mock_salida agy "$PLAN"` en su propia línea, antes.
     - Mover todas las variables de credenciales y `ANTHROPIC_BASE_URL` como prefijo de la misma orden que `ARQUITECTO_CADENA=gemini run bash "$ARQ" planificar demo "x"`.
     - Quitar `XDG_STATE_HOME=/estado-de-prueba` de ese prefijo, porque movería `STATE` fuera del árbol del test. Basta el `XDG_STATE_HOME` que ya exporta `setup()` para seguir afirmando que no llega a `agy`.
     - Para que no vuelva a quedar vacío, añadir un control positivo: en esa corrida, `grep -q '^HOME=' "$e"` no basta; hay que comprobar además que la cadena corrió como sesión MiniMax (`[ "$(llamadas claude)" -eq 0 ]`), y demostrar que el test falla al añadir `GH_TOKEN` a la lista de `_entorno_agy`.
     - Anotar ese rojo en `verificacion.txt` y repetir bats.

VEREDICTO: CAMBIOS
