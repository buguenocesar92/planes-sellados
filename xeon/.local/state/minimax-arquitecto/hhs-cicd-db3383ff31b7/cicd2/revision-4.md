Revisé el diff completo desde `2936e27` contra el plan sellado de `cicd2`. Leí también el estado actual de `.github/workflows/ci.yml` y `scripts/tests/ci_workflow.bats` y comparé `verificacion.txt` con ambos.

**El único ítem de la revisión 2 está corregido.** No hay nada [REPETIDO].
- Las tres aserciones negativas de `scripts/tests/ci_workflow.bats` usan ahora `run ! grep`: la búsqueda de `feature/**` (`:57`), la de `ubuntu-latest` (`:82`) y la de `RUNNER_CI` (`:83`). Con esa forma, el test falla si el texto aparece en el workflow, aunque la línea no sea la última del test.
- `verificacion.txt` trae dos corridas en rojo con el workflow alterado a mano para probarlo:
  - test 9 en rojo en `:82` (`expected nonzero exit code!`), en las líneas 175-192 de `verificacion.txt`;
  - test 6 en rojo en `:57`, en las líneas 193-210.

  Los números de línea coinciden con el archivo actual, y el workflow quedó revertido: el contenido de `ci.yml` coincide con el diff de `808e5dd`.

**Criterios de aceptación del plan:**
- **Disparo:** `ci.yml:6` deja `branches: [main, develop]`. `pull_request` y `workflow_dispatch` siguen igual y no aparece `pull_request_target`.
- **Runner y forks:** los 5 jobs tienen exactamente la línea `    runs-on: [self-hosted, xeon-ci]` (`:33, :74, :101, :122, :144`). Justo antes va el `if` que salta las PR de forks (`:32, :73, :100, :121`). En `gate` (`:143`) ese `if` va combinado con `!cancelled()` en una sola línea, como pide el plan.
- **Texto prohibido:** el archivo ya no contiene `ubuntu-latest` ni `RUNNER_CI`, y la cabecera reproduce el texto del plan (`:18-20`).
- **Tests:** coinciden con los del plan. Se mantuvo el conteo `n` del original (`jobs_del_workflow`), como el plan permite, y los tres conteos están anclados a `n`.
- **Verificaciones según `verificacion.txt`:**
  - el rojo se corrió antes de tocar `ci.yml`;
  - las corridas en verde y la final de bats + actionlint + shellcheck salen con 0 (35 tests);
  - `red-team-fuzzer` y `universal-pattern-detector` salen con 0 sin hallazgos. `universal-pattern-detector` analizó 0 archivos porque no cubre shell ni YAML: es una limitación conocida, no un fallo.

**Desviaciones justificadas:**
- **`.github/actionlint.yaml` nuevo:** solo declara la etiqueta `xeon-ci`. Sin él, `actionlint` falla (líneas 42-64 de `verificacion.txt`) y no se cumpliría el criterio de `actionlint` limpio.
- **Aserción de `gate` en `ci_workflow.bats:112`:** cambió porque es consecuencia directa de combinar el `if`.

No hay más cambios fuera de alcance. Los jobs, las acciones fijadas por SHA y el CD no se tocaron.

**Seguridad:**
- `permissions: contents: read` y `persist-credentials: false` en cada checkout.
- El workflow no usa secretos ni `pull_request_target`.
- El código de una PR de fork no llega al runner propio.

**Riesgo pendiente que decides tú:** en una PR desde un fork, todos los jobs se saltan, `gate` incluido, y GitHub cuenta un job saltado como aprobado en los checks obligatorios. MiniMax dice haberlo comprobado así:
- `main` no tiene protección de rama, así que hoy no hay ningún check obligatorio que un job saltado pueda dar por cumplido;
- el tren de merge descarta las PR de forks en `~/Dev/scripts/ci-xeon-personal/tren.sh:111`;
- el CD solo despliega commits cuya corrida de push en `main` terminó en verde, y en un push los jobs nunca se saltan.

Yo no verifiqué esas tres afirmaciones porque `tren.sh` y la configuración de GitHub quedan fuera de lo que puedo leer. Hoy el riesgo no bloquea. Si algún día exiges `gate` como check obligatorio en `main`, esa regla tiene que exigir además que la PR venga del propio repositorio.

VEREDICTO: APROBADO
