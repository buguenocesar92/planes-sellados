Revisé el plan contra el repo; no edité nada.

1. **Contradicción entre “en segundo plano” y los comandos mostrados.**  
   El plan exige lanzar cada `verificar.sh` en background (`plan.md:106-110`), pero los comandos de `plan.md:47-48` no llevan `&`. Además, ambos escriben evidencia en el mismo slug y `verificacion.txt` es append-only (`plan.md:44-49,107-108`), por lo que ejecutarlos concurrentemente puede desordenar la evidencia.

   **Corrección:** usar `&` y esperar cada PID antes de lanzar el siguiente, o eliminar la regla de background. Ejemplo conceptual: `comando & pid=$!; wait "$pid"`.

2. **El test propuesto puede quedar verde sin ejecutar los comandos.**  
   Las condiciones de `plan.md:63-65` solo exigen que `run` “contenga” textos. Un comentario, `echo`, `set +e`, o un comando posterior puede satisfacerlas sin ejecutar Bats correctamente. El propio repositorio ya evita este patrón filtrando comentarios y comprobando líneas de shell (`tests/Feature/WorkflowDeDespliegueTest.php:63-75`, `tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php:17-31`). Además, no se exige que la instalación ocurra antes de Bats, aunque el script necesita `docker compose` y `jq` (`tests/scripts/compose-produccion.bats:17-36`).

   **Corrección:** identificar índices de pasos; exigir comandos reales, sin comentarios, que `Herramientas` preceda a Bats, y que el paso de Bats sea exactamente `bats tests/scripts/compose-produccion.bats`.

3. **No se protege contra `continue-on-error` a nivel de job.**  
   `plan.md:65` solo prohíbe `continue-on-error: true` en pasos. Un `continue-on-error: true` en el job haría que falle Bats pero el workflow siguiera verde. El repo demuestra que esta configuración existe a nivel de job (`.github/workflows/ci.yml:177-183`).

   **Corrección:** exigir que el job no tenga `continue-on-error` —ni booleano ni expresión— y que tampoco tenga un `if` que pueda omitirlo.

4. **La verificación final no demuestra “no skipping”.**  
   El comando de `plan.md:99-104` usa `gh pr checks --watch --fail-fast`, pero no comprueba explícitamente que exista el check `Compose de producción (bats)` con resultado exitoso. El propio CLI distingue estados `pass` y `skipping`, por lo que el texto esperado del plan no está respaldado por una aserción.

   **Corrección:** consultar `gh pr checks --json name,bucket` y usar `jq -e` para exigir exactamente un check con ese nombre y `bucket == "pass"`.

5. **La superficie de ejecución de código de la PR queda sin endurecimiento adicional.**  
   El job ejecutará un script Bats controlado por el contenido de la rama y hará checkout con el comportamiento predeterminado de persistir credenciales (`.github/workflows/ci.yml:81`; patrón repetido en el snippet de `plan.md:76`). Los valores ficticios del compose (`tests/scripts/compose-produccion.bats:18-31`) no prueban que no haya credenciales accesibles en el runner.

   **Corrección:** añadir `persist-credentials: false` al checkout del nuevo job y comprobar que el job no declara secretos ni variables sensibles.

CRITICA: OBJECIONES
