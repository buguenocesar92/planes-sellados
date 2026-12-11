# Crítica del plan cobro-flow-r11: Opus (subagente de solo lectura), 4-dic 08:3x

Relevo: agy sin sesión; Codex sin cuota hasta las 10:48 («You've hit your usage limit»).

Verificado contra el código en 4789fc1:
- `contrato_flow.bash:132` es literal a lo que cita el plan.
- `0001_esquema.sql:534` define la columna NOT NULL, con un UNIQUE en `:547`.
- El buzón inserta `'token:' || h.hash` y `token_hash = h.hash`, que es el mismo hash que `hash_de` (`:35`).
- El reenvío no cambia `external_event_id`.
- En `01-flow-procesar.json:899-910`, el nodo `¿Respuesta de Flow válida?` manda la salida true a «Clave canónica» y la false a «Rechazar respuesta de Flow».
- En Postgres, `||` tiene más precedencia que `=`.
- Los anclajes aparecen una sola vez y son 10 `ok`; el rojo invierte bien.
- `.superpowers/` está ignorado.

Objeciones:
1. En `plan.md:62` (bats nuevo), `! grep -qF 'external_event_id IS NULL'` no hace fallar el test, porque `set -e` ignora los comandos negados. Corrección: `run ! grep …` o `if grep …; then false; fi`. La misma clase está en `tests/estaticos/n8n.bats:28,34,54,514` y `n8n-nodos.bats:78`, para un r12.
2. `plan.md:26-27` exagera: en los 5 casos la clave canónica no podría escribirse de todos modos (k nulo frente a NOT NULL; `$2::bigint` falla con 123.5 o "abc"). La aserción no protege el orden, que ya cubren `:131` y `:140`. Corrección: jq sobre las conexiones, o reescribir la frase en el diagnóstico y el commit.
3. En `plan.md:94`, el alcance no verifica la línea añadida. Corrección: comprobar también la línea `+` del diff.

Sin riesgos de seguridad.

CRITICA: OBJECIONES
