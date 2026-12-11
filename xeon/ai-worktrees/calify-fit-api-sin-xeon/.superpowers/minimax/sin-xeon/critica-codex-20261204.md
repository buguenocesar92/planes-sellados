codex
1. El checker seguiría aceptando runners propios de la isla en cualquier workflow: `tools/security/check-workflow-runners.sh:24,47-49`; el test incluso valida `[self-hosted, isla-calify]` en un workflow arbitrario (`tools/security/check-workflow-runners.test.sh:51-52`). Esto contradice “solo despliegue” (`plan.md:400-416`). Corrección: permitir `isla-*` únicamente en `desplegar.yml`/`migrar.yml` y añadir un caso CI con runner de isla que falle.

2. La verificación remota falla por expansión de variable: `plan.md:455` pasa `'bash $S/ci-github.sh ...'` dentro de otro `bash -c`; `S` no está exportada y queda vacío. Corrección: incluir `S=/home/.../scripts; bash "$S/ci-github.sh ..."` dentro del comando interno o usar la ruta absoluta.

3. El comando ilustrativo de `plan.md:314` devuelve código 1 cuando el cambio es correcto: `grep -c` imprime cero, pero `grep` sale con “sin coincidencias”. Además, con varios archivos prefija cada resultado. Corrección: usar `grep -c ... || true` y comparar explícitamente cada archivo con cero.

4. La condición central del cambio —que el ruleset de la organización exija únicamente `CI listo`— no se verifica. El plan la declara (`plan.md:1-2`) pero excluye el ruleset (`plan.md:453-464`); la comprobación remota solo consulta checks (`plan.md:455`). Corrección: añadir una verificación explícita del ruleset mediante `gh api`, o declarar esa comprobación como precondición externa bloqueante con salida esperada.

5. La precondición final no comprueba dependencias que luego usa: `bats` en `plan.md:446`, ni `gh`/`jq` para `ci-github.sh` (el script exige `jq` en `ci-github.sh:8-10`). Corrección: incluirlas en la precondición correspondiente o separar claramente las verificaciones locales y remotas con sus dependencias.

CRITICA: OBJECIONES
