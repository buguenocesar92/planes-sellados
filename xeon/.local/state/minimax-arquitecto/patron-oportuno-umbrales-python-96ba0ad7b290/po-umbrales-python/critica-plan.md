Hice cuatro rondas de lectura sobre la base `f2b7761`. Encontré una sola objeción. El resto del plan coincide con el código real.

**Lo que comprobé y está bien**
- `_unidad` (`src/patron_oportuno/python.py:864-905`) recorre un solo árbol con `_recorrido`. El contador va bien entre `_tiene_error` y `is_named`, porque todos los nodos de `_DECISIONES` tienen nombre. El cálculo cuadra con el oráculo `ast` en estos casos:
  - `elif` y `else`;
  - `if_clause` de las comprensiones y guardas de `case`, que no cuentan;
  - `a and b and c`: tree-sitter da 2 nodos y `BoolOp` da `len - 1` = 2;
  - el ternario, que tampoco cuenta.
- Lo que usa `_extract_method_por_tamano` existe: `_entero` (`src/patron_oportuno/reglas.py:366`), `_veredicto` (`:332`, `firma_extra` opcional), `_mensaje` (`:346`) y `_simbolo` (`:351`). El mensaje más largo, con un símbolo de 60 caracteres, mide unos 175 y queda bajo el tope de 200 (`:68`).
- El flanco funciona como dice el plan:
  - `rearma` va antes del caso PHP (`src/patron_oportuno/flanco.py:78-89`).
  - En `aplicar`, `m` se calcula con los mismos `limites` (`:134`) y se guarda en `:163`.
  - `test_flanco_python_avisa_una_vez_mientras_sigue_arriba` sigue bien el ciclo armado / arriba / resueltos de `:142-162`.
- El estado también cuadra:
  - `_es_simbolo` (`src/patron_oportuno/estado.py:237-249`) es el único lugar que valida las métricas.
  - `tests/test_estado.py:76-83` recalcula el catálogo con `UMBRALES_POR_LENGUAJE`, sin un hash fijo, así que no se rompe.
- `medir --sombra` no pasa umbrales explícitos (`src/patron_oportuno/medir.py:182`), así que la medición Python usa la regla nueva.
- `README.md:147-152` es exactamente el ítem que se reemplaza, y la frase «propuesta del 2026-11-23» no aparece en otra parte del README.

**Objeciones**

1. **La revisión de un PR nunca marca «empeorado» una función Python larga que sigue creciendo, y el plan no lo trata.**
   - **Causa:** `clasificar` (`src/patron_oportuno/revision.py:389-397`) da «existente» apenas coincide `hash_firma(firma_causa)` y solo llega a `_crecio` si la firma cambió. El veredicto `funcion_extensa` lleva `firma_causa = ["extract_method", simbolo]`, sin `firma_extra`, así que la firma nunca cambia.
   - **Efecto:** una función que pasa de 41 a 300 líneas, o de complejidad 11 a 40, entre la base y el PR queda siempre como «existente». En PHP, en cambio, `firma_extra` lleva los hashes de los fragmentos y cambia. Además `_crecio` (`:418-423`) solo compara `n_sent`, `n_nodos` y `bytes`, nunca `lineas` ni `complejidad`.
   - **Corrección exacta, en la Tarea 3** (agregar `src/patron_oportuno/revision.py` y `tests/test_revision_python.py`, nuevo, al Alcance y al `commit --only`):
     - En `clasificar`, cambiar la condición de `:392` a: `elif veredicto.get("motivo") != "funcion_extensa" and hash_firma(anterior.get("firma_causa", [])) == hash_firma(veredicto.get("firma_causa", [])):`.
     - En `_crecio`, para `extract_method`, comparar las claves `("n_sent", "n_nodos", "bytes")` más `("lineas", "complejidad")` cuando las dos métricas (`actuales` y `bases`) las traigan.
     - Test literal con `clasificar` directo (`Base` sale de `flanco`): una base con `u(lineas=41, complejidad=3)` y un actual con `u(lineas=60, complejidad=3)` y las mismas `n_sent`, `n_nodos` y `bytes` deben dar `estado == "empeorado"`. Con `u(lineas=41, complejidad=3)` en ambos lados debe dar `"existente"`. Un caso PHP con la misma firma debe seguir dando `"existente"`.
   - **Alternativa, si el dueño no quiere tocar la revisión:** anotarlo como limitación aceptada en «Fuera de alcance», citando `revision.py:392`, igual que la limitación de `firma_libre`. No puede quedar sin decidir, porque hoy es un hueco silencioso.

CRITICA: OBJECIONES
