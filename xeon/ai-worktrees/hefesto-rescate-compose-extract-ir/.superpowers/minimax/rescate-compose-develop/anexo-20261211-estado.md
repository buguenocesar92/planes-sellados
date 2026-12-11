# Anexo `rescate-compose-develop` (11-dic-2026): este slug no se puede revivir

Estado de este slug al cierre de la sesión del 11-dic. Nada de esto se editó a mano: el estado vive en
`~/.local/state/minimax-arquitecto/hefesto-rescate-compose-extract-ir-1a49f2b47f7c/rescate-compose-develop/`.

## Por qué no

1. **El plan es imposible de cumplir.** El verde `rescate-dev-req` corre
   `tests/Generador/Modulos/Requerimientos` con `DB_CONNECTION=sqlite`, y esa suite necesita MariaDB o
   PostgreSQL: la migración `database/migrations/2026_08_18_120000_create_personas_table.php:88` genera la
   columna `telefono_norm` con `REGEXP_REPLACE`, que no existe en SQLite. Lo detectó y decidió el propio
   arquitecto del carril (ver `decisiones.md`): esos tests corren en el CI de develop (job «Pint + Pest»).
2. **Los otros verdes fijan hashes de un HEAD que ya no existe.** `git rev-parse HEAD^1^2` no resuelve con
   `HEAD=e6e0549c` (el merge posterior de develop, 4-dic 09:15), así que el verde 1 y el verde 4 son rojos por
   forma, no por defecto del trabajo.
3. **La evidencia tiene un bloque abierto.** `verificacion.txt` termina en
   `### VERIFICAR inicio tarea=final rojo=0 cmd=vendor/bin/phpstan analyse ...` sin su `fin`: la verificación se
   cortó el 11-dic a las 04:06. `verificar.sh` no anexa nada sobre un bloque abierto (sale 65) y la regla es
   rehacer con un slug nuevo y evidencia desde cero.
4. **Su propio arquitecto lo superó**: `SUPERADO.md` dice que `rescate-compose-develop-r2` lo reemplaza.

## Revisión del 11-dic

`bash claude-arquitecto.sh revisar rescate-compose-develop` → salida 2, compuertas mecánicas (9 motivos, sin
gastar modelo): 1 verificación interrumpida, 4 verdes en rojo por los hashes fijados, 2 en rojo por el verde de
Requerimientos en sqlite (exit 2) y `composer audit` (exit 1).

## Dónde sigue el carril

- `rescate-compose-develop-r2`: ver su anexo.
- `rescate-compose-develop-r3`: ver su anexo.
