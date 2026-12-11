El único ítem de la revisión anterior está corregido tal como se pidió. El diff incremental añade `horaAmbigua` y `it.skipIf(horaAmbigua)` en `hallazgosCodex.rules.test.js:117-126`. Es lo mismo que ya usa `residualesS1S2.rules.test.js`.

La verificación de la ronda 2 muestra 14 archivos y 193 tests en verde, con EXIT=0. La corrida fue a las 23:53 UTC, así que el skip no se ejerció. No hace falta: es una condición trivial y el test de la línea 130 solo usa `assertFails`. No hay cambios fuera de alcance ni problemas de seguridad en el diff incremental.

VEREDICTO: APROBADO
