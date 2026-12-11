Revisé el plan, el diff, el commit y `verificacion.txt`. No hay correcciones que pedir para esta ronda.

- **Cambio en los workflows:** los 5 `runs-on` que podían elegir el Xeon (`test`, `seguridad`, `e2e` e `imagen` en `ci.yml`; `secretos` en `secretos.yml`) ahora dicen `runs-on: ubuntu-latest`, con la misma sangría. Así lo pide el punto 1 del plan.
- **Comentarios:** el bloque que explicaba la elección por `RUNNER_CI` y citaba `docs/CI-RUNNERS-XEON.md` quedó reducido a la línea exacta que fija el plan. La mención suelta de la línea 155 se reescribió sin el Xeon y conserva el sentido. Ambos cumplen el punto 3.
- **Input `runner` y pasos exclusivos del Xeon:** el diagnóstico de la base no muestra ningún input `runner` ni ningún `if:` sobre `runner.labels` o `RUNNER_CI`, así que los puntos 2 y 4 no tenían nada que quitar. El paso «Clientes de MariaDB y Redis» decide en el propio shell si instala algo, no con un `if:`, y en GitHub no hace daño.
- **Test:** `tests/Unit/CiSinXeonTest.php` es idéntico al contenido exacto del plan. Prueba dos cosas: que ningún workflow mencione `RUNNER_CI` ni el Xeon, y que no haya runners propios ni expresiones que no sean `ubuntu-latest`. Los jobs con `uses` y sin `runs-on` se excluyen.
- **Alcance:** el diff solo toca `.github/workflows/ci.yml`, `.github/workflows/secretos.yml` y el test nuevo. No hay jobs de despliegue en este repo, así que no había ninguno que preservar.
- **Evidencia:** el rojo, registrado una sola vez antes del cambio, sale con `exit=1` y `SIN_XEON_FALLA`. El verde de la tarea 1 tiene `exit=0` y corrió el comando completo del plan (comprobador, `git grep` negado, `actionlint` por archivo y control de alcance), con `set -e`. Contrastado con el diff, cuadra con lo pedido. Las tres verificaciones finales tienen `exit=0`, y los dos escáneres reportan 0 hallazgos altos o medios.
- **Commit:** mensaje en español, explica el porqué (los PR quedaban en cola en un runner apagado) y no lleva atribución a IA.
- **Seguridad:** no hay secretos, ni inyección, ni cambios de permisos. Que nada salga ya hacia un runner propio reduce la superficie de ataque.

Un detalle para leer bien la evidencia: `universal-pattern-detector` dice «0 archivos analizados», o sea, no revisó ninguno de los tres archivos. Su «sin hallazgos» no aporta nada, pero no contradice el plan.

VEREDICTO: APROBADO
