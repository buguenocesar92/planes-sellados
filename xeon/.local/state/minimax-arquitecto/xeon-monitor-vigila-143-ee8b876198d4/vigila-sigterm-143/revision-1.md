1. `tests/test_vigila_servicios.py:56-57` — El stub evalúa el patrón de timers antes que el de `ExecMainStatus`. Una unidad de servicio cuyo nombre contenga `-cd.timer` recibiría la respuesta de timers y podría clasificarse mal. Mover `*"show"*"ExecMainStatus"*) cat {T}/cfg-RESULTADO ;;` antes de `*"show"*"-cd.timer"*`.

VEREDICTO: CAMBIOS
1. `tests/test_vigila_servicios.py:56-57` — El stub evalúa el patrón de timers antes que el de `ExecMainStatus`. Una unidad de servicio cuyo nombre contenga `-cd.timer` recibiría la respuesta de timers y podría clasificarse mal. Mover `*"show"*"ExecMainStatus"*) cat {T}/cfg-RESULTADO ;;` antes de `*"show"*"-cd.timer"*`.

VEREDICTO: CAMBIOS
