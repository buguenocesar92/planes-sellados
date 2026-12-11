# Bloqueo parcial (defecto del plan) — Tarea 2

`data-py/tests/traductor/test_lector_ensamblado.py::test_operaciones_del_ir` (líneas 63-76) fija la lista
exacta de claves de la operación `receive_order` de caja SIN `programa`:

    assert list(recibir) == ["id", "nombre_original", "entidad", "entrada", "precondiciones",
                             "efectos", "errores", "transicion", "actor"]

La decisión 1 del plan exige que `_CLAVES_DE_OPERACION` gane `"programa"` al final, y el test de la Tarea 2
(`test_caja_emite_el_programa_de_cada_operacion[receive_order]`) exige que `receive_order` tenga programa.
Las dos exigencias contradicen la aserción existente: la salida real es

    AssertionError: Left contains one more item: 'programa'

El plan autoriza editar solo `test_metrica_del_principio_rector`, `test_cli_json`, `test_cli_humano` y `MOTIVOS`
de `test_lector_reales.py`; este test no está en la lista, así que NO se editó. Es el único fallo de
`pytest tests/traductor` (1 failed, 595 passed, 19 skipped). Se sigue con todo lo que no depende de él. Corrección
propuesta (para el arquitecto): añadir `"programa"` al final de esa lista esperada.
