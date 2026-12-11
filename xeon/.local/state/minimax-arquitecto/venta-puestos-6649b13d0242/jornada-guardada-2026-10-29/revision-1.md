Revisé el plan, el diff (4 archivos, nada fuera de alcance), el commit `f7dd858` y `verificacion.txt`.

**Lo que cumple el plan:**
- **Regla:** `app/firestore.rules:130-131` reutiliza `enElDia` sobre `desde` y `hasta - 1 s` del `config/dia` guardado, sin duplicar lógica. Así se cierra el caso Y5.
- **Tests:** el rojo falla en los dos ataques nuevos (`verificacion.txt:13-16`) y después la suite pasa (`:118-119`, 196/196). `test:unit` y `build` dan `EXIT=0`.
- **Documentación:** la viñeta en `docs/hardening-2026-10-27.md:563` dice lo que pide el plan.
- **Commit:** en español, PROVISIONAL y sin atribución a IA.
- **Seguridad:** no veo inyección, IDOR, SSRF ni secretos.
- **Ajuste en `hallazgosCodex.rules.test.js:107`:** es aceptable. El primer `assertFails` (`:104`) sigue probando por sí solo la comparación de `fecha` guardada contra `cupoFecha` (`firestore.rules:123`), porque `enElDia` se evalúa con la fecha de la venta y esa parte se cumple.

**CAMBIOS**

1. **`app/tests/helpers/cierre.js:10-16` (`jornadaAbierta`): la regla nueva hace que toda la suite de reglas falle según la hora.** El fixture que siembran todas las suites guarda `desde = ahora - 60 s` y `hasta = ahora + 1 h`, sin acotarlos al día local. Antes la venta no revalidaba el documento guardado, así que daba igual. Con `firestore.rules:130-131`, cada `assertSucceeds` de venta de la suite (por ejemplo `cuposCodigos.rules.test.js:60,67,87` y `hallazgosCodex.rules.test.js:87`) falla en dos casos:
   - De 02:00 a 03:00 UTC: `hasta - 1 s` pasa de las 03:00 UTC del día siguiente a `FECHA`.
   - De 03:00 a ~04:01 UTC: `desde` cae en la hora ambigua o antes de las 04:00 UTC de `FECHA`.

   Son unas dos horas diarias, entre las 23:00 y la 01:00 de Chile. La corrida de MiniMax fue a las 00:37 UTC (`verificacion.txt:73`), fuera de esa franja, y por eso salió verde. El plan pide "suite de reglas completa en verde", y el commit `fdef715` ya corrigió este mismo tipo de dependencia de la hora para la escritura.

   **Corrección esperada:**
   - En `jornadaAbierta(fecha)`, calcular a partir de `fecha` `[a, m, d]`:
     - `desde = Math.max(Date.now() - 60000, Date.UTC(a, m-1, d, 4))`
     - `hasta = Math.min(Date.now() + 3600000, Date.UTC(a, m-1, d+1, 3))`
   - Exportar desde `cierre.js` una bandera, por ejemplo `sinJornadaPosible`, que valga `true` cuando `desde >= hasta` o `desde > Date.now()`. En ese caso las reglas no admiten ninguna jornada válida para el momento actual.
   - Marcar con `it.skipIf(sinJornadaPosible)` los tests que esperan éxito en una venta o en el cupo del día, en todas las suites de `app/tests/reglas`.
   - Volver a correr la suite completa y adjuntarla en `verificacion.txt`.

VEREDICTO: CAMBIOS
