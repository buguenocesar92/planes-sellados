# Bloqueo — traductor-lector-ajustes-2, tarea 4 (cierre)

## Qué falla

`bash $S/verificar.sh traductor-lector-ajustes-2 4 '~/bin/carga-segura tr-aj2-4 -- env -C data-py uv run --locked --all-extras pytest'`
sale con 1: `1 failed, 1371 passed, 19 skipped`.

```
FAILED tests/traductor/test_observar_reales.py::test_el_pos_resuelve_tipos_que_el_lector_dejo_al_oraculo
tests/traductor/test_observar_reales.py:63
>       assert antes == 38
E       assert 37 == 38
```

## Causa

El test fija el número de huecos de oráculo que el lector deja en el POS (`huecos_por_destino.antes.oraculo`).
Eran 38 porque uno era `operaciones/receive_purchase/efectos` `transicion_dinamica`, que existía solo porque la
operación quedaba con la entidad `Movements` (causa C del diagnóstico). La tarea 2 corrige la entidad a
`Purchases` y el propio plan exige que ese hueco desaparezca
(`test_pos_recibir_una_compra_es_de_la_compra_y_tiene_transicion`: `"transicion_dinamica" not in motivos`).
Con las salidas regeneradas en la tarea 4 el lector deja 37; observar los baja a 1.

No apareció antes porque `test_observar_reales.py` lee `traducciones/pos/lector/salida`, y el plan lo corre en el
paso 1 de la tarea 4, **antes** de regenerar esa salida (paso 2): en ese momento todavía pasaba (16 passed).

## Por qué no lo toqué

El plan solo autoriza actualizar un test existente que falla porque fija literalmente una expresión antigua de A o
B o la entidad antigua de una operación con transición. Este fija un conteo de huecos que es consecuencia de la
entidad antigua, no la entidad misma; por la regla «cualquier otro fallo de un test existente no se toca» queda
aquí para decisión del arquitecto.

## Cambio propuesto (una línea, no aplicado)

`data-py/tests/traductor/test_observar_reales.py:63`: `assert antes == 38` → `assert antes == 37`.
Después hay que repetir, letra por letra y con la tarea 4, el comando `pytest` completo de arriba.

## Estado del resto del cierre

Todos los demás comandos del cierre de la tarea 4 salieron con 0: `ruff check .`, `ruff format --check .`,
`mypy`, `bandit -q -r src`, `pest --testsuite=Generador`, `red-team-fuzzer .` (0 ALTO, 0 MEDIO),
`universal-pattern-detector --with-semgrep .` (solo BAJO, preexistentes), sin `CARGA_*`, `sin-atribucion`,
`dentro-del-alcance`, orígenes sin cambios nuevos (reservas conserva sus cambios ajenos previos) y
`git status --porcelain -- data-py docs generador tests traducciones` vacío. Las tareas 1 a 4 están commiteadas.
