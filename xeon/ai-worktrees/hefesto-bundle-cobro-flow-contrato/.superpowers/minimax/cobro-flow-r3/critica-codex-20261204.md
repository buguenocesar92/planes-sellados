# Crítica Codex (codex exec -s read-only), 4-dic — veredicto literal

No ejecuté tests, Docker ni red. Encontré estas objeciones:

1. El plan parte de un estado ya superado. `git ls-files .superpowers` está vacío, `.gitignore:22-23` ya ignora `.superpowers/`, y `HEAD` ya desciende de `d5e5ced`. Por tanto, el rojo de `.superpowers/minimax/cobro-flow-r3/plan.md:97-104` pasaría, y `git rm -r --cached .superpowers` en `:117` fallaría. Corrección: marcar Tareas 1–2 como satisfechas o hacerlas condicionales, sin exigir commits inexistentes.

2. Tarea 2 no indica registrar sus verificaciones con `verificar.sh`, pese a la regla global de `.superpowers/minimax/cobro-flow-r3/plan.md:75-78`. Corrección: añadir comandos rojo/verde registrados o eliminar la tarea ya completada.

3. El test de estado Flow desconocido no prueba lo que declara. El plan exige evento rechazado, motivo propio y alerta (`:216-240`), pero el test heredado solo verifica pago intacto, ausencia de `payment.verified` y que no sea `processed` (`tests/n8n/95_contrato_flow_hallazgos.bats:42-56`). Pasaría con `failed`, `processing` o sin alerta. Corrección: exigir exactamente `rejected|estado de Flow desconocido`, `payment.transition_ignored = 1`, alerta al admin y ausencia de `workflow.error`.

4. Los tests estáticos buscan cadenas en el SQL bruto (`.superpowers/minimax/cobro-flow-r3/plan.md:227-240`), incluso dentro de comentarios, y no verifican que `queryReplacement` permanezca intacto, aunque el plan lo exige en `:255-256`. El `numstat = 2` de `:300` tampoco lo detecta. Corrección: comparar con `git show d5e5ced` el `queryReplacement` del nodo y validar estructuralmente el SQL relevante.

5. La integridad de la fixture no queda anclada al origen. `SHA256SUMS` se valida contra sí mismo en `:171-177` y CI solo repite esa comprobación (`:390-391`); un cambio malicioso puede modificar fixture y sumas juntas. La comparación real queda manual (`:141-144`, `:203-205`). Corrección: verificar en CI contra el commit de origen mediante checkout/artefacto confiable, sin credenciales de escritura.

6. El estado no entero sigue siendo un hueco de pagos. El plan lo deja fuera (`:446-452`), pero `n8n/workflows/01-flow-procesar.json:209` aún usa `$4::int`; una respuesta malformada aborta la consulta antes de cerrar el evento, dejando `processing` y generando `workflow.error`. Corrección: validar el estado como texto antes de castear y cerrar con rechazo/alerta; añadir prueba obligatoria.

7. La verificación de Tarea 5 contradice sus propias restricciones: `.superpowers/minimax/cobro-flow-r3/plan.md:72-74` prohíbe `make lint` completo, pero `:418` y `:430` ejecutan `tests/estaticos/makefile.bats`, cuyo test `tests/estaticos/makefile.bats:11-13` llama `make lint`; `Makefile:36-44` ejecuta lint amplio. Corrección: quitar ese bats de esas verificaciones o declararlo explícitamente pesado y enviarlo por `carga-segura`.

8. El test de carrera se conserva con `sleep 1.5` (`tests/n8n/95_contrato_flow_hallazgos.bats:75-79`) y se promueve a workflow manual (`.superpowers/minimax/cobro-flow-r3/plan.md:285-290`), aunque el propio plan reconoce que debe reemplazarse por una señal (`:448-451`). Corrección: hacerlo determinista antes de incorporarlo al workflow.

9. El nuevo job de CI usa `actions/checkout@v7` sin SHA inmutable (`.superpowers/minimax/cobro-flow-r3/plan.md:380-388`), reproduciendo además el patrón existente de `.github/workflows/ci.yml:17`. En una zona sensible de pagos/CI, el tag mutable es riesgo de cadena de suministro. Corrección: fijar la acción a un commit y controlar también las dependencias instaladas.

CRITICA: OBJECIONES
