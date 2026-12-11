# Crítica de Codex (codex exec -s read-only), 4-dic-2026, plan sin-xeon de portafolio-backend

1. `.superpowers/minimax/sin-xeon/plan.md:316` introduce `for r in $RESULTADOS`; con `shellcheck` (exigido en `:494`) dispara SC2086 y puede hacer fallar `actionlint` (`:495`). Corrección: usar `read -r -a resultados <<< "$RESULTADOS"` y recorrer `"${resultados[@]}"`, o añadir una supresión justificada.

2. `.superpowers/minimax/sin-xeon/plan.md:508` usa `$S` dentro de un `bash -c`, pero `S` no se exporta; se expandirá vacío. Además, se espera una salida remota distinta de cero (`:505-507`), aunque `:492-493` exige código 0 y no se usa `--rojo`. Corrección: usar la ruta absoluta al script y envolverlo con `--rojo` más una aserción de que los únicos checks rojos son los documentados.

3. La huella de `.superpowers/minimax/sin-xeon/plan.md:214-224` parsea YAML y elimina comentarios, por lo que permite modificar cualquier comentario, dejar líneas en blanco o alterar explícitamente `.github/workflows/motor-declarativo.yml:124`, pese a que `:297` exige cambios textuales exactos. Corrección: validar el diff crudo contra una lista blanca de hunks; comprobar también el contenido exacto de `.github/actionlint.yaml` y que `ci-listo` sea el último job.

4. `.superpowers/minimax/sin-xeon/plan.md:57-62,517-518` deja fuera de `CI listo` los jobs de `supply-chain.yml`, `preview.yml`, `esquemas-ui.yml` y `motor-declarativo.yml`. Si uno falla, el único check requerido puede quedar verde. Corrección: agregar esos resultados a un agregador común, o mantenerlos explícitamente como checks obligatorios del ruleset y cambiar la aceptación para verificarlos.

5. `.superpowers/minimax/sin-xeon/plan.md:472` cita `tools/security/check-toolchain-pins.test.sh:319-321` como referencia, pero el archivo real de este worktree termina en la línea 80; esa referencia no es comprobable localmente. Corrección: citar el repositorio/commit externo de forma inequívoca o incluir el parche como fuente normativa, manteniendo la referencia local en `:75-77`.

6. La afirmación de que `CI listo` será el único check requerido depende de una modificación externa del ruleset, excluida en `.superpowers/minimax/sin-xeon/plan.md:520`, y no hay una verificación que confirme esa precondición. Corrección: añadir una comprobación remota posterior a la actualización del ruleset que confirme que solo exige `CI listo`.

CRITICA: OBJECIONES
