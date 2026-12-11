# Crítica Codex (codex exec -s read-only), 4-dic, r8 — veredicto literal

1. El commit no puede incluir el archivo nuevo tal como está escrito. En `.superpowers/minimax/cobro-flow-r8/plan.md:105` se usa `git commit --only ...`, pero `tests/estaticos/harness-esperar.bats` es nuevo y no está indexado. Corrección: añadir explícitamente `git add -- tests/estaticos/harness-esperar.bats` antes del commit y verificar el índice.

2. Los tests no prueban el estado ni los logs de contenedores. `plan.md:51-52` hace `unset P`, por lo que `plan.md:89-93` nunca se ejecuta. Una implementación que elimine completamente `docker ps` y `docker logs` pasaría los tres tests. Corrección: añadir un test con un `docker` falso, `P` definido y aserciones sobre llamadas, nombres, estado y logs.

3. Los tests no prueban que se muestre el último intento. En `plan.md:56` y `:69` todos los intentos producen exactamente la misma salida. También solo se prueba stderr. Corrección: usar un comando con contador persistente que emita `intento-1`, `intento-2`, etc., y verificar que aparece únicamente la salida del último intento, incluyendo stdout y stderr.

4. La verificación roja está invertida. `plan.md:79` exige `test "$f" != "..."`, aunque el comentario dice que deben fallar exactamente los tests 1 y 3. Así, cualquier conjunto distinto de fallos puede validar el rojo. Corrección: exigir igualdad (`=`), código no cero de Bats y ausencia de fallos adicionales.

5. La nueva salida de `docker logs` puede filtrar secretos al log de GitHub Actions. La justificación de `plan.md:98-99` (“aleatorios” y “repo privado”) no evita que los logs de CI queden retenidos y accesibles. `harness.sh:99-100` crea credenciales y `harness.sh:282-310` las carga en n8n. Corrección: limitar el diagnóstico a contenedores permitidos y redactar tokens, contraseñas, claves, certificados y cuerpos sensibles antes de imprimirlos; añadir un test de redacción.

6. El filtro `name=^${P}-` de `plan.md:90` y `:93` interpreta `P` como expresión regular y puede seleccionar contenedores ajenos si el prefijo contiene metacaracteres. Corrección: usar nombres exactos conocidos o etiquetas de la corrida; como mínimo, escapar `P` antes de pasarlo al filtro y probar un prefijo adversarial.

7. El requisito del cuerpo del commit no está verificado. `plan.md:105-107` exige explicar el motivo, pero `plan.md:103` solo valida el asunto y las rutas. Corrección: comprobar también que el cuerpo contiene el diagnóstico de `tiempo agotado esperando despachador` y la razón del cambio.

8. Hay referencias incorrectas o colgantes. `plan.md:18-19` atribuye todo `harness.sh:216-226` a `$HOSTC`, pero `harness.sh:222-226` corresponde al host dedicado; `$HOSTC` está en `:214-220`. Además, `plan.md:98` cita secretos en `harness.sh:96-97`, pero se generan en `:99-100` y `:102`. Finalmente, el archivo citado en `plan.md:7`, `.superpowers/minimax/cobro-flow-r8/critica-codex-20261204.md`, no existe. Corrección: actualizar las referencias o eliminar la dependencia del archivo ausente.

9. El plan se contradice sobre `make lint`: `plan.md:31-33` lo prohíbe al constructor, pero `plan.md:115` lo prescribe en la verificación final sin aclarar el cambio de autoridad. Además, aunque `plan.md:112` dice que cada verificación pasa por `verificar.sh`, el punto 1 de `:113` aparece como comando directo. Corrección: separar explícitamente verificaciones del constructor y del arquitecto, y escribir el wrapper completo para cada comando.

10. `plan.md:122-123` exige después hacer push y leer el log del PR, pese a que `plan.md:31-33` prohíbe push y red. No hay comando, permiso ni salida esperada definidos. Corrección: dejarlo fuera del plan local o documentarlo como una acción posterior explícitamente autorizada, con propietario y criterio de resultado.

CRITICA: OBJECIONES
