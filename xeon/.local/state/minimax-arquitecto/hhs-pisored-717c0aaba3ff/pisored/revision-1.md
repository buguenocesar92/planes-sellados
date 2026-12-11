Revisé `diff.patch`, `log.txt`, `verificacion.txt` y la parte de `bus.py` que el plan cita. Encontré un solo problema, y es un test que no prueba lo que dice.

**Lo que cumple el plan:**
- `_candado` solo cubre validar, cambiar `_estado` y `_persistir()`. Ninguna llamada a la red ocurre con él tomado (`floor.py:57-163`).
- Existe el candado `_candado_publicacion`, y `_publicar_piso` lee `self.snapshot()` dentro de él (`floor.py:189-194`). Así, la última publicación siempre sale después del último cambio de estado.
- El `stop` se publica después del piso y lleva la generación del takeover que lo provocó (`floor.py:93-94`, `197-206`).
- `_aplicar_vencimiento` ya no publica y devuelve un `bool`.
- Las firmas, valores devueltos y excepciones de las cuatro operaciones públicas no cambiaron. En los caminos de conflicto, si el TTL venció, el vencimiento igual se publica antes de lanzar el error.
- En `Core.tick`, `relays.tick()` corre antes que `floor.vencer()` (`core.py:181-182`).
- No se tocaron `test_floor.py`, `test_v2_piso.py` ni `test_actions.py`, así que no se debilitó ninguna aserción.
- No hay cambios fuera de alcance: `bus.py` y los contratos MQTT siguen igual, y bot/voice/agent/web/deploy no aparecen en el diff.
- No veo temas de seguridad: el cambio es de concurrencia interna y no agrega entradas, hosts ni secretos.

**Lo que dice `verificacion.txt`, contrastado con el diff:**
- El rojo da 4 fallos y 1 éxito, y los fallos son los esperados: timeouts del candado con el código viejo y el orden del tick.
- El verde da 549 tests pasando, y ruff, format y mypy sin errores.
- La verificación final pasó: pytest y mypy limpios, red-team-fuzzer sin hallazgos y universal-pattern-detector con 2 avisos BAJO en `core.py` por código que ya existía.
- Cuadra con el diff.

**CAMBIOS:**

1. `services/core/tests/test_pisored.py:319-340` (`test_el_piso_publicado_nunca_retrocede`). Este test no distingue el código correcto del incorrecto. Se supone que vigila la propiedad más arriesgada del cambio: que el piso retenido nunca retroceda ahora que se publica fuera de `_candado`.
   - **Por qué no sirve:** pasó en el rojo con el código viejo (ese es el único éxito en `verificacion.txt:8`). Además seguiría pasando si se quitara `_candado_publicacion`, o si cada operación publicara su propio estado en vez de leer `snapshot()` dentro del candado. Como todas las publicaciones del piso tardan lo mismo (0,2 s), terminan siempre en el orden en que empezaron y las generaciones salen ordenadas igual.
   - **Corrección:** mantener ese test y agregar `test_el_piso_publicado_nunca_retrocede_con_demoras_distintas`, que use un `BusLento` cuya primera publicación del piso tarde más que las siguientes. Por ejemplo, un `demoras: list[float]` que consume `[0.3, 0.0, 0.0]` en orden.
   - Debe lanzar con `asyncio.gather` las mismas tres operaciones: `tomar("bot")`, `tomar("owner")` y `soltar("owner", g0 + 2)`.
   - Debe afirmar:
     - las generaciones de `bus.on(FLOOR)` no decrecen;
     - `bus.on(FLOOR)[-1] == piso.snapshot()`;
     - la última generación es `g0 + 3`.
   - Hay que confirmar que este test **falla** si se borra el `async with self._candado_publicacion:` de `floor.py:190`. Sin el candado, la publicación de `g0 + 1` aterriza después de la de `g0 + 3`. Ese fallo se registra con `verificar.sh pisored 1 --rojo` sobre ese cambio temporal, y después se repite el verde completo.

VEREDICTO: CAMBIOS
