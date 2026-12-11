**Revisión de aprobado-modelo, ronda 1: APROBADO**

La implementación cumple el plan.

**Tarea 1** (`claude-arquitecto.sh`, `respaldo.bats`)
- **Modo `revisar`** (`claude-arquitecto.sh:1233-1239`): si el APROBADO viene de `claude` o `claude-api` y `MODELO_USADO` no es `${CLAUDE_ARQUITECTO_MODEL:-opus}`, la tarea se encola como `$PROVEEDOR-$MODELO_USADO`, el mensaje a stderr es exactamente el del criterio 1 y sale 4. Si responde el arquitecto vigente, sigue como antes: `desencolar; exit 0`.
- **Modo `confirmar`** (`:1225-1231`): con `claude` o `claude-api` y un modelo que no es el vigente, sale 4 con `CONFIRMACIÓN NO VÁLIDA (…)` y no desencola. Los demás proveedores no cambian.
- **De dónde sale `MODELO_USADO`**: se asigna solo cuando la llamada tiene éxito, en `proveedores.sh:783` (`claude`) y `:834` (`claude-api`). Toma el alias que entregó `_claude_modelos`, así que se compara con la misma cadena que `arq_vigente`. Como cada ejecución es un proceso nuevo, no puede quedar un valor de una llamada anterior.
- **Tests**:
  - `respaldo.bats:335` pasa de `-eq 0` a `-eq 4`, como pide el criterio 3.
  - Los tests am1 a am5 son idénticos al texto del plan.
  - Prueban el comportamiento real: el modelo que se pasó a la CLI (`arg_tras --model`), el contenido de la cola, el código de salida y el mensaje.
- **Orden TDD**: el commit de tests rojos (`10cfe8f`) va antes que el del código (`767ff23`).
  - La corrida en rojo falla am1, am2 y am3 y deja pasar am4 y am5, que es lo esperado porque estos dos cubren lo que ya funcionaba.
  - La corrida en verde pasa los 89 de 89 tests, y shellcheck sale 0.

**Tarea 2** (`SKILL.md`)
- El párrafo de cuota y la tabla «Dos chats» quedan con el matiz pedido. El texto incluye «arquitecto vigente».
- `documentacion-patrones.bats` pasa en verde.

**Verificación final**
- Coincide con lo que pide el plan: `red-team-fuzzer` da 0 hallazgos y la comprobación de alcance sale 0.
- El diff solo toca los 3 archivos permitidos.
- `universal-pattern-detector` también se corrió aunque el plan lo había exceptuado; no tuvo hallazgos.

**Seguridad**: el cambio es una condición nueva en bash, sin entradas externas ni secretos.

**Detalles menores (no bloquean)**
- `claude-arquitecto.sh:1224`: `arq_vigente` se asigna sin `local`. No causa daño porque la rama siempre termina con `exit`, pero lo consistente sería `local arq_vigente=…`.
- `SKILL.md:10` y `:28`: el constructor también editó la frase sobre `claude-api` («definitivas … si las da el arquitecto vigente»), y en la línea 10 ahora queda dicho dos veces. Va algo más allá de «un párrafo», pero evita que el documento se contradiga, así que lo acepto.

VEREDICTO: APROBADO
