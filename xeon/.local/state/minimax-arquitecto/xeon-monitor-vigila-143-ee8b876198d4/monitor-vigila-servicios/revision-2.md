**Revisión ronda 2: `monitor-vigila-servicios`**

Los cuatro ítems de la ronda 1 quedaron corregidos. Lo comprobé contra `diff-incremental.patch` y `verificacion.txt`.

1. **`parse_servicios` ya no lanza con valores no hashables.** `app/collect.py:331-335` y `app/collect.py:347` comprueban `isinstance(..., str)` antes de la pertenencia en `tipo`, `ambito` y `estado`. El test de regresión nuevo, `tests/test_collect.py::test_parse_servicios_descarta_tipos_no_hashables_sin_lanzar`, pasa `[]` y `{}` en esos tres campos. Falló con el `TypeError` esperado antes del fix y pasa después (11 aprobados).
2. **Un error de escritura ya no imprime traza.** `scripts/vigila-servicios.py:422-428` captura `OSError`, imprime una línea fija en stderr y sale con 1. `test_error_de_escritura_sale_en_una_linea_sin_traza` exige exactamente esa línea, sin `Traceback` y sin la ruta temporal. Falló en rojo y pasa en verde.
3. **Se restauró el nombre del test del plan.** `tests/test_vigila_servicios.py` vuelve a `test_recuperacion_se_avisa_una_vez_y_permite_un_incidente_nuevo`. Es el único cambio en ese archivo y no toca el cuerpo del test.
4. **`_avisar` ya no usa `shlex`.** Se quitó el import y ahora invoca `[comando, texto]`, como dice el contrato. `test_el_aviso_usa_la_ruta_literal_del_comando` usa un ejecutable en un directorio con espacio. Falló en rojo y pasa en verde.

**Verificaciones.** Los rojos son genuinos (los tests fallan por el motivo correcto). Los verdes dan 14 aprobados en el vigilante y 11 en `test_collect`. La suite completa da 128 aprobados.

**Alcance.** Los tests de regresión del vigilante están en un archivo nuevo, `tests/test_vigila_servicios_regresion.py`, para no modificar el del plan. El diff incremental no tiene secretos ni cambios fuera de alcance.

**Escáneres.** `red-team-fuzzer` y `universal-pattern-detector` no se volvieron a correr tras estos cambios. Su última salida es de antes (0 hallazgos altos o medios). Los cambios son pequeños y no añaden shell, red ni lectura de secretos, así que no lo pido como cambio.

**Para el arquitecto, sin cambio.** Sigue abierta la decisión de la ronda 1: si `systemctl` falla de forma permanente, el recolector publica `error="systemctl no respondió"` y nadie recibe un Telegram mientras dure la falla.

VEREDICTO: APROBADO
