Revisé el diff completo de esta ronda contra el plan sellado y lo apruebo. No encontré nada que corregir. La revisión anterior no tenía ítems pendientes, así que no hay nada marcado como [REPETIDO].

- **Alcance:** desde `51046229` solo cambian `infra/asterisk/tests/ci-imagen-mutaciones.bats`, que es nuevo, e `infra/asterisk/tests/ci-imagen.bats`. El workflow quedó intacto: `git diff --quiet` da 0 y lo confirmé leyendo el archivo. Los dos commits están en español y sin atribución a la IA.
- **Tarea 1:** el archivo de mutaciones coincide línea por línea con el plan: 22 casos, `_muta` falla si la mutación no cambió nada y `_rompe` corre contra `WF_OVERRIDE`. El rojo registrado coincide con lo que el plan midió:
  - **sin `actionlint`:** fallan m01–m08, m17, m19, m20 y b01;
  - **con `actionlint`:** fallan los mismos, salvo m04 y m19, que salen `ok`.
- **Tarea 2, `ci-imagen.bats`:** cada criterio del plan quedó implementado.
  - **Comentarios fuera** (`:17-18`): `setup()` arma `$WFA` sin las líneas de comentario. Todo opera sobre `$WFA`, helpers incluidos; solo `c10` le pasa `$WF` a `actionlint`, como pide el plan.
  - **Anclas únicas** (`:49-55`): `_inicio` falla si un ancla aparece cero veces o más de una.
  - **c1 a c4:** c1 compara la primera línea exacta. c2 exige una sola línea `runs-on:` y que sea exacta. c4 compara el bloque `concurrency:` completo.
  - **c11 y c12:** c11 compara la cabecera del job y el checkout como bloques exactos. c12 compara el `run:` de los once pasos por igualdad de cadenas y cuenta 11 `run:`, 11 `run: |` y 11 `set -euo pipefail`.
  - **c8:** se quitaron los cuatro literales que pedía el plan.
- **Una diferencia con el plan, justificada:** el plan pide "12 líneas `^      - `" en todo el archivo, pero en el workflow real hay 13, porque la rama del disparador (`asterisk-imagen.yml:15`) también empieza así. MiniMax cuenta solo desde `steps:` (`ci-imagen.bats:303`) y lo explica en un comentario. Mantiene la intención del plan: m20 sigue detectándose y la lista de ramas la cubre c4 (m11).
- **Verificaciones finales:**
  - 22/22 `ok` con y sin `actionlint` (`PATH=/usr/bin:/bin`);
  - `ci-imagen.bats` 12/12;
  - la suite final, 120 `ok`;
  - `shellcheck` y la búsqueda de IP y hostnames reales, en 0;
  - escáneres sin hallazgos altos ni medios: los 4 bajos son de archivos de commits anteriores, fuera de este cambio.
- **Rastros en `verificacion.txt`:** la primera corrida del control de alcance salió en 1, pero las dos siguientes dan 0. Hay además un bloque verde etiquetado `tarea=1` después del final; es inocuo.
- **Seguridad:** son tests de shell sobre una copia temporal. No hay secretos, inyección ni red.

VEREDICTO: APROBADO
