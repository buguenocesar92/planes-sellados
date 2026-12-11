Revisé el plan, `diff.patch`, `log.txt` y `verificacion.txt`, y los contrasté entre sí. El cambio cumple el plan y lo apruebo.

**Lo que cumple el plan:**
- **Disparadores:** en `.github/workflows/limpieza-ghcr.yml` se quitaron `schedule` y `cron`. Queda solo `workflow_dispatch`, y sus `inputs` (`simular`, `default: true`) no cambiaron.
- **Comentarios:** los dos (`:3-5` y `:54`) quedaron con el texto exacto que pide el plan. La expresión de `SIMULAR` no cambió.
- **Test nuevo:** `tests/Unit/LimpiezaGhcrTest.php:22-31` comprueba lo que importa: que exista `workflow_dispatch`, que no haya `schedule`, que `workflow_dispatch` sea el único disparador y que `simular` sea `true` por omisión. Los casos que ya existían no se tocaron.
- **Forma de la clave `on`:** el plan pedía dejar solo la forma correcta, y quedó solo `$flujo['on']`. El rojo lo confirma: el test falló porque `schedule` todavía estaba, no porque no encontrara `workflow_dispatch`. Eso prueba que symfony/yaml lee `on` como texto `'on'`.
- **Rojo:** salida 1, y el fallo es el esperado (`not to have key 'schedule'`, línea 28).
- **Verde:** salida 0, con 9 tests aprobados (28 aserciones), actionlint sin errores y pint sin cambios pendientes.
- **Verificación final:** salida 0. `red-team-fuzzer` y `universal-pattern-detector` no encontraron nada y `estado-limpio.sh` reporta el árbol limpio.
- **Alcance:** solo se tocaron los dos archivos de la tarea, en un solo commit sin atribución a la IA. No hay secretos ni cambios en la lógica de borrado, en `KEEP` ni en otros workflows.
- **Seguridad:** el cambio solo quita un disparador automático, no agrega nada que se pueda atacar.

**Un detalle menor, que no bloquea:** el comentario de `tests/Unit/LimpiezaGhcrTest.php:24` sigue diciendo «symfony/yaml lee la clave `on` como el booleano true», pero el código usa `$flujo['on']` y el rojo demuestra lo contrario. Venía copiado del plan. Conviene cambiarlo en algún momento por «symfony/yaml (YAML 1.2) lee la clave `on` como el texto 'on', no como booleano». No afecta las aserciones.

VEREDICTO: APROBADO
