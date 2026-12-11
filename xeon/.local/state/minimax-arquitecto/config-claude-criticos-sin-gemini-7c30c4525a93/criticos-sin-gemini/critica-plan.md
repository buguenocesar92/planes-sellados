Contrasté el plan con el código del commit 743259e. Todas las rutas y líneas que cita existen y coinciden con lo que dice:

- **`criticos.sh`:** la línea 2 (cabecera), la 37 (`CRITICOS_DEFECTO`) y la 42 (`CRITICO_GEMINI_MODELOS_DEFECTO`, cuyo primer modelo es `gemini-4-neon-high`).
- **`claude-arquitecto.sh`:** las líneas 10 y 40.
- **`SKILL.md`:**
  - 58, 60, 143, 260 y 300 tienen exactamente el texto que el plan reemplaza.
  - 70 y 72 dicen «primer eslabón».
  - 28 es la cadena de revisores de la sesión MiniMax.
- **`comun.sh:18`:** es `codex,gemini,copilot,minimax`, que no coincide con ninguno de los dos `grep` de verificación.
- **Helpers de `criticos.bats`:** `responder`, `ds_clave`, `llamadas`, `orden` y `estado` (líneas 37-44 y 54-57) tienen la firma que el plan usa.
- **El simulador de `curl` (`criticos.bats:94`)** anota `deepseek` en el orden de llamadas, así que `orden` puede dar `copilot-worker deepseek claude`.

**Los tests detectan el cambio.** csg1 y csg2 fallan con el código actual:
- csg1 lee hoy `gemini,copilot,deepseek,opus`.
- En csg2, agy responde `$OK_TXT`, así que gemini sella y sale 0. Eso rompe tanto la aserción de estado (`1` o `6`) como `llamadas agy -eq 0`.

Después del cambio pasan: copilot sale 3 y la cadena lo trata como 6 (`criticos.sh:373-377`), deepseek no tiene saldo y da 6, y opus falla con 1, así que `criticar_plan` sale 1 (`criticos.sh:733`). csg3 está verde antes y después, y el plan lo declara.

**Los siete tests que dependen del defecto están bien identificados.** Solo `:207` (`criticar gemini sin-entidad`), `:223` y `:233` (`agy -eq 1`), `:255` y `:435` (el bucle con `gemini`), y `:556` y `:569` (orden y crítico gemini) dependen del orden por defecto. Los demás sin `ARQ_CRITICOS` siguen verdes con el orden nuevo:
- `:149`: copilot pasa a ser el primero.
- `:285` y `:296`: solo opus.
- `:449`: plan inválido.
- `:484`: los tres no disponibles dan 6.
- `:498`: crítica omitida.
- `:578`: sale 1.
- `:591`: sin crítica.

**Las aserciones negativas nuevas sí fallan cuando deben.** Usan `if grep …; then false; fi`, que sí corta el test. En cambio, un `! grep` a mitad de un test de bats no hace fallar nada; los `! grep` que ya existen en `criticos.bats:165` y `:542` tienen ese problema, pero no son de este plan.

Tres observaciones que no bloquean el plan:

1. **csg2, último `grep`:** si `estado` no encuentra el directorio, el `grep` busca en `/consultas.log`, falla y la aserción pasa sin comprobar nada. Las aserciones `llamadas agy -eq 0` y `orden` ya cubren lo mismo, así que no afecta al resultado. Para que sea una prueba real, agregar antes `[ -n "$(estado)" ]` y `grep -q 'criticar copilot cuota' "$(estado)/consultas.log"`. Ese es el registro que deja copilot cuando sale 3 (`criticos.sh:375`).
2. **Plan:37, la frase «Si los helpers … tienen otra firma … se usan con su firma real»:** deja margen de criterio al constructor sin necesidad, porque las firmas coinciden. Se puede borrar.
3. **Datos (para César, no es un defecto del plan):** con el orden nuevo, Copilot recibe el plan y el código de la lista blanca en cada sellado, no solo cuando gemini falla. El plan lo declara y lo apoya en una decisión del 4-dic que no pude verificar. Hoy Copilot está sin cuota, así que en la práctica la crítica cae en opus.

CRITICA: SIN_OBJECIONES
