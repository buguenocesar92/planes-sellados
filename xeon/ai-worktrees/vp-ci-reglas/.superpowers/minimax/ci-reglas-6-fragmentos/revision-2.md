1. **Falta `actionlint` en la verificación final.** `.superpowers/minimax/ci-reglas-6-fragmentos/verificacion.txt:100-586` no la incluye.
   - **Qué está mal:** la sección «Verificación final» del plan (`plan.md:58-63`) pide cuatro comandos bajo `final`: `env -C app npm run test:unit`, `actionlint .github/workflows/ci-cd.yml`, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`. Con `tarea=final` solo hay tres bloques; falta `actionlint`. Corrió dos veces, pero bajo `tarea=2` (líneas 85-86 y 98-99), y la compuerta empareja la tarea con el comando.
   - **Corrección exacta:** ejecutar `bash $S/verificar.sh ci-reglas-6-fragmentos final 'actionlint .github/workflows/ci-cd.yml'`, en serie y sin otra verificación en paralelo. Tiene que quedar un bloque `### VERIFICAR inicio tarea=final … cmd=actionlint .github/workflows/ci-cd.yml` con su `fin … exit=0`. No hace falta tocar código.

Lo demás cumple el plan:
- **Revisión 1 corregida:** ya hay verde de Tarea 1, en `verificacion.txt:587-597`, 49/49 pruebas.
- **Rojo de Tarea 1:** salió 1, con fallo en 7g (líneas 1-53). 7j no falló en rojo, contra lo que anticipaba `plan.md:39`. La causa está en el propio test del plan, que MiniMax transcribió literal: `archivosDelFragmento` toma por defecto el total de la constante del test, que ya vale 6 (`app/tests/unit/ciPoliticaRunners.test.js:175`), y no el `FRAGMENTOS` del workflow. El candado sigue cerrado igual:
  - 7g exige que el workflow tenga `FRAGMENTOS: "6"` y la matriz de 1 a 6 (`:144-157`).
  - 7j comprueba que con 6 los dos archivos lentos quedan separados.
  - Si alguien vuelve todo a 5, falla 7j. Si cambia solo el workflow, falla 7g.
- **Reparto contrastado con la lista ordenada de `tests/reglas`:** `grillaPresupuesto` tiene el índice 32 y `mutacionesPresupuesto` el 52. Con 6 fragmentos caen en el 2 y el 4; con 5, los dos caían en el 2. Coincide con el diagnóstico.
- **Tarea 2, workflow:** cambian la matriz `[1, 2, 3, 4, 5, 6]`, `FRAGMENTOS: "6"` y los comentarios, con la frase del motivo. No cambian el techo, el `awk` ni los otros jobs.
- **Tarea 2, documentación:** `docs/ci-y-despliegue.md` trae todos los reemplazos pedidos y el motivo.
- **Cambio en el test fuera de la lista del commit de Tarea 2:** las mutaciones `[1, 2, 3, 4, 5, 6]` y `FRAGMENTOS "6"→"5"` en `ciPoliticaRunners.test.js:486-489`. Era necesario, porque el fixture mutaba el literal viejo y fallaba (`verificacion.txt:54-84`). El cambio es correcto y no amplía el alcance.
- **Resto de la verificación final:** `test:unit` 560 archivos en verde; `red-team-fuzzer` sin hallazgos ALTOS ni MEDIOS; `universal-pattern-detector` con los 47 hallazgos BAJO de la línea base de siempre.
- **Seguridad:** sin hallazgos. Los cambios son de configuración de CI, y no aparecen secretos ni rutas nuevas.

VEREDICTO: CAMBIOS
