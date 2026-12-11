# Crítica del plan parches-agrupados (28-nov)

## Antigravity: sin cuota
`gemini_lectura` (bwrap, solo lectura) con los tres modelos del orden autorizado devolvió 429 RESOURCE_EXHAUSTED:
- `gemini-4-argon-high`: «Individual quota reached», se repone en ~1h16m.
- `claude-opus-5-5-low` (en agy): «Third-party quota reached», se repone en ~96h47m.
- `gemini-3.8-flash-high`: «Individual quota reached», se repone en ~1h16m.

Para no frenar el carril, la crítica la hizo un subagente Claude independiente (solo lectura, sin ver mi
razonamiento, con el plan y el plan hermano automerge-parches como única entrada). `sellar` corre además la crítica de
DeepSeek de siempre.

## Veredicto del crítico: CRITICA: OBJECIONES (7). Todas resueltas en plan.md antes de sellar
1. **Byte a byte sin comprobar**: yq re-sangra secuencias sin sangría y colapsa espacios antes de un comentario, y el
   estado salía `cambia`. Resuelto: comprobación línea a línea (solo se quitan `interval:` y solo se agregan las líneas
   de la regla) → `manual` «yq reformatea…». Test nuevo con los dos fixtures. Al correrlo sobre los repos reales
   salió un tercer caso que el crítico no vio: al agregar `groups` a una entrada que termina en línea vacía + comentario,
   yq deja la vacía antes del grupo y a veces la duplica (6 repos de personal: ahora `manual`, antes se habrían
   aplicado mal). Además el reordenamiento de un `parches` que no es primero pasó a ser `manual` (no se puede
   verificar línea a línea).
2. **`.git` enlace cruzaba entidades**: `es_repo` exige `.git` directorio no enlace y `--git-common-dir` = `<repo>/.git`.
   Test con `muni/git-ajeno/.git -> personal/p/.git`.
3. **GIT_DIR/GIT_INDEX_FILE heredados**: `unset` al inicio. Test que corre `--aplicar` con el entorno de otro repo y
   comprueba que el otro repo no cambia.
4. **Fallo de `git worktree add` dejaba restos**: `limpiar_wt` se define antes, `worktree add --no-track … || { limpiar;
   exit 1 }`. Test con hook post-checkout que falla y corrida siguiente que no da 3; test de «sin upstream».
5. **Archivos generados con solo `parches` abrían un PR por cada minor**: se agrega `menores` (`update-types:
   ["minor"]`) después de `parches`, como en los repos existentes; las mayores quedan sueltas. Test actualizado.
6. **C1/C3 más laxos que el gate hermano**: C1 agrega altas/bajas del lock y «sin lockfile validado» → humano; C3 exige
   al menos un check-run en success. La brecha de C3 en el plan automerge-parches (todo `skipped` = verde) queda
   anotada en el contrato.
7. **Línea base inexistente y nombre inconsistente**: unificado en `linea-base.txt` + `linea-base-rojos.txt`,
   generados antes de sellar.

Lo que el crítico revisó sin objeciones: nombres de repo validados por regex, programas yq/jq fijos (el YAML no se
evalúa), `set -e` con process substitution (una evaluación interrumpida queda `error`), la regla de «primer grupo»,
C4–C6.

Comprobado después de las correcciones: 21/21 ok, `shellcheck -x` 0, `red-team-fuzzer --todo` 0 ALTO / 0 MEDIO, y los
bloques del plan transcritos reproducen el prototipo byte a byte.
