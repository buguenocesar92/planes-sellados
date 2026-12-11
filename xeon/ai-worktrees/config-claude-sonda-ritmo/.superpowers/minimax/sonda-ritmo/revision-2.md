Revisé la ronda 2 de `sonda-ritmo` contra el plan sellado: falta corregir dos puntos de la vigilancia y del enfriamiento por cuenta, y uno menor de la sonda.

**Revisión anterior y verificaciones.** La revisión 1 solo traía compuertas mecánicas, y las tres están resueltas en `verificacion.txt`:
- La Tarea 1 corrió en verde (384 tests y shellcheck, exit 0).
- La verificación `final` tiene una corrida en verde (exit 0) después de una primera en rojo.
- `red-team-fuzzer` y `universal-pattern-detector` terminaron con exit 0.

La lista de tests que aparece en esa salida coincide con los archivos `.bats` del diff.

**Lo que está bien.**
- La sonda clasifica en el orden que pide el plan y no deja la key en argv ni en stderr.
- El ritmo nunca enfría una cuenta, y los códigos 7/8/6/1 tienen cada uno su mensaje.
- El constructor corre con `setsid`, corta solo su grupo (TERM y luego KILL) y deja la línea `fin rc= motivo= cuenta=`.
- El respaldo con sonnet/haiku está encendido por omisión, no se usa ante el 7 ni con el marcador de datos de cliente, y otro modelo da rc 2.
- En la cadena de revisores, el salto ante 7/8 se limita al caso `minimax`.
- No hay cambios fuera de alcance.

**Cambios pedidos:**

1. **`skills/minimax-con-arquitecto-claude/scripts/minimax-construye.sh:140-144`: la vigilancia confunde el texto del propio modelo con un error de la API.** El `case` corta ante cualquier línea de la salida que contenga `(2056)`, «usage limit reached», `(1008)` o «insufficient balance».
   - **Por qué falla:** con `claude -p` en modo texto, lo que sale por stdout es sobre todo el mensaje final del constructor. Basta que ese resumen mencione «(2056)», como pasará con casi cualquier tarea sobre esta misma skill.
   - **Qué pasa entonces:** el script marca `minimax-plan-<cuenta>`, un enfriamiento global de 30 min, y relanza la construcción entera con Claude sonnet. Esto ocurre aunque MiniMax ya haya terminado con rc 0. Con «insufficient balance» rota de cuenta y vuelve a construir todo.
   - **Corrección:**
     - Cortar solo ante líneas con forma de error de la API. Por ejemplo, exigir que la línea, en minúsculas, también coincida con `^[[:space:]]*(api error|error)[: ]` o contenga `429`/`402` junto al código.
     - Si el proceso ya terminó con rc 0 al momento del corte, ignorar `corte` y salir con `fin 0`.
     - Agregar un test bats: el stub imprime `Resumen: ahora se corta ante (2056) y (1008)` y sale 0. Debe quedar `status 0`, `fin rc=0`, ninguna marca `minimax-plan-principal`, `minimax-cuenta-principal` ausente y `$T/claude.args` inexistente.

2. **`skills/minimax-con-arquitecto-claude/scripts/proveedores.sh:517-527`: `minimax_lectura` registra un límite de plan como falta de saldo.** Cuando `es_error_cuota` se cumple y la sonda no da `limite_ritmo`, siempre marca `minimax-cuenta-$CUENTA_NOMBRE`, que es la clave de `sin_saldo`.
   - **Por qué importa:** un 2056 a mitad de una revisión queda guardado como falta de saldo. La próxima vez, `elegir_cuenta` devuelve 6 en vez de 8. Es justo la atribución errónea que este plan corrige, y contradice el criterio 2 (claves distintas según la causa).
   - **Corrección:** guardar la clase en una variable (`clase="$(sondear_cuenta "$CUENTA_RUTA" 2>/dev/null)"`) y elegir según ella:
     - `limite_ritmo`: `return 7`.
     - `limite_plan`: `marcar_agotado "minimax-plan-$CUENTA_NOMBRE"`.
     - cualquier otra: `marcar_agotado "minimax-cuenta-$CUENTA_NOMBRE"`.
     - Agregar un test en `respaldo.bats`: `claude-switch` falla con un texto de cuota, la sonda posterior responde 2056 y debe existir `cuota/minimax-plan-principal` sin `cuota/minimax-cuenta-principal`.

3. **`skills/minimax-con-arquitecto-claude/scripts/minimax-cuentas.sh:283`: la sonda solo reconoce el 1008 dentro de JSON.** `re_1008` solo coincide con `"status_code": 1008`. Un cuerpo con «… (1008)» en el texto, sin ese campo y con HTTP 429, se clasifica como `limite_ritmo`. En cambio, la vigilancia del constructor sí trata `(1008)` como `sin_saldo`. El criterio 1 dice «1008 → sin_saldo» sin restringirlo a JSON.
   - **Corrección:** `re_1008='"status_code"[[:space:]]*:[[:space:]]*1008([^0-9]|$)|\(1008\)'`, más un test de sonda: HTTP 429 con cuerpo `{"error":{"message":"quota (1008)"}}` debe dar `sin_saldo`.

VEREDICTO: CAMBIOS
