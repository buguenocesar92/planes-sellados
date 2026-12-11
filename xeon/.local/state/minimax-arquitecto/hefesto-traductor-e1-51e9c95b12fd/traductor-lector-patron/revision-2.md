Los seis ítems de la ronda 1 quedaron corregidos, cada uno con su commit y su test en `data-py/tests/traductor/test_lector_regresiones.py`. Revisé el diff incremental y `verificacion.txt` (cada rojo y cada verde). No ejecuté nada.

1. **Negación bajo `non_null_expression`:** corregido (`expresiones.py`, `_no_nulo`). El test rojo fallaba con la expresión falsa `algun(!estado.orders, …)` y ahora pasa. En el POS la cifra baja de 82 a 80 precondiciones con expresión, justo las dos que señalé.
2. **Escrituras por alias anidado o alias de alias:** corregido (`datos.py`, `_locales_de_estado` y `_escribe_por_local`). Los dos ejemplos del test dan `efecto_no_clasificado`. Reasignar el propio local (`x = …`, `x++`) no cuenta como escritura.
3. **`validar` en `_resolver`:** corregido. `a.año>2000` queda sin `expresion` y con hueco `no_traducible`.
4. **TypeScript válido que acababa en `lector_ir_invalido`:** corregido en las tres letras.
   - **a)** `nombre_original` solo se escribe si casa con `NOMBRE_ORIGINAL`; si no, se anota en `nombres_no_representables`, también para los elementos de lista.
   - **b)** el sufijo de `_ids_unicos` recorta la base (`"a"*61 + "_2"`).
   - **c)** mensaje vacío da `(sin mensaje)` y uno largo se corta a 500.
5. **Nombres que se confunden dentro de una lambda:**
   - **a)** una cuantificación con variable en `RAICES_DEL_IR` da `no_traducible`.
   - **b)** `_sin_captura` rechaza una sustitución cuyo valor nombra un identificador re-ligado en el punto de uso. `Contexto.religados` solo lo alimenta `.ligar()` de las lambdas de la propia traducción, así que no se rechaza la sustitución legítima de una variable de `for…of`.
6. **`const` homónimos en bloques hermanos:** corregido. El nombre repetido sale de `consts`, de `alias` y de la raíz `ahora`, y la precondición queda sin expresión.

**Verificación:** `verificacion.txt` trae los rojos y los verdes con su número de tarea.
- **Final tras las correcciones:** `pytest` completo da 1301 passed y 15 skipped. `ruff check`, `ruff format --check` y `mypy` pasan.
- **Orígenes reales:** 11 tests pasan.
- **Corridas reales:**
  - POS: 84,6 % sin IA (149 unidades, 23 para IA, 12 para el oráculo) y 80/103 precondiciones con expresión.
  - Reservas: 86,9 % sin IA (84 unidades).
- **README:** `docs/traductor/README.md` ya trae esas cifras y no se tocaron las metas.
- **Alcance:** `generador/` y el oráculo no cambian en el diff incremental. Las salidas sobre los MVP están en `.gitignore`.

Los tests nuevos de 2 y 6 solo comprueban que aparece el hueco o que falta la `expresion`, no el contenido exacto del hueco. Tampoco encontré dedupe en `no_representables` para los nodos de elementos de lista; no bloquea nada.

VEREDICTO: APROBADO
