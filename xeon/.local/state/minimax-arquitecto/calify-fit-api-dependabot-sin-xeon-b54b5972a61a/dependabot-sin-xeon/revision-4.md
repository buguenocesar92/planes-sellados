**Revisión ronda 4: `dependabot-sin-xeon`**

Revisé el diff completo desde `c8fa5bf` contra el plan y no encontré incumplimientos.

**Tarea 1: atajo de Dependabot y política de runners**
- Los diez `runs-on` usan la expresión canónica. Ya no aparece `github.actor == 'dependabot[bot]'`. Están en `ci.yml` (4), `imagen.yml`, `preview.yml` y `supply-chain.yml` (4).
- Los comentarios de esos jobs ahora dicen que Dependabot va a GitHub.
- `check-workflow-policy.sh:174-177` llama a `check-workflow-runners.sh` y suma su fallo al contador.
- El validador `check-workflow-runners.sh:234` solo acepta tres valores: la expresión canónica, `ubuntu-24.04` exacto y `[self-hosted, isla-*]`.
- Rechaza el YAML multilínea (`>`, `|`, valor vacío), el atajo de Dependabot y cualquier otro valor.
- También revisa las claves escritas con comillas o con un espacio antes de los dos puntos.
- Los comentarios del workflow se excluyen sin abrir un hueco: un comentario al final de la línea de `runs-on` queda dentro del valor y se rechaza (caso `comentario_final`).
- Los workflows de despliegue (`[self-hosted, isla-calify]`) siguen permitidos.

**Tarea 2: candado Pest**
- `tests/Pest.php:72` coincide byte por byte con la expresión canónica de los workflows.
- La documentación de `CiInstalaConTokenAcotadoTest.php` está actualizada.
- Ya ningún test menciona `dependabot[bot]`.

**Tarea 3: solo `ubuntu-24.04`** (lo que pedía la revisión anterior; está corregido)
- `hospedado='ubuntu-24.04'` se compara de forma literal, no como expresión regular.
- El comentario de las líneas 5-6 y el mensaje de error dicen `ubuntu-24.04`.
- El test tiene los casos negativos `ubuntu-22.04`, `ubuntu-24.04-arm` y `ubuntu-latest`, colocados justo después del caso `hospedado`, como pedía el plan.

**Tests**
Los tests prueban comportamiento real: arman workflows mínimos en un directorio temporal y comprueban tanto el código de salida como el motivo del fallo. Hay casos positivos (canónica, hospedado, isla) y una veintena de negativos, incluidas las expresiones indirectas, las comillas sin cerrar y los grupos de runners.

**`verificacion.txt` contrastado con el diff**
- Cada tarea tiene su paso en rojo antes del verde. El rojo de la Tarea 3 es justo el que esperaba el plan: `ubuntu_2204: se esperaba salida 1 y fue 0`.
- El cierre muestra las tres líneas de salida esperadas, con `shellcheck`, `actionlint` y `git diff --check` en código 0.
- Los checks del PR #53 pasan sobre el mismo commit que HEAD; Pint + Pest incluido.
- El aviso MEDIO de `red-team-fuzzer` (`tests/Pest.php:378`, `DB::statement`) está fuera del diff: el diff solo toca la línea 72 de ese archivo.

**Seguridad y alcance**
- No hay riesgo de inyección: el valor de `runs-on` solo se compara, nunca se ejecuta.
- No aplican IDOR ni SSRF, y no hay secretos en el código.
- No hay cambios fuera de alcance: solo los 9 archivos previstos, sin Docker, sin dependencias ni locks.

Es un aprobado de solo lectura: no ejecuté nada; las salidas citadas son las que registró MiniMax en `verificacion.txt`, contrastadas con el diff.

VEREDICTO: APROBADO
