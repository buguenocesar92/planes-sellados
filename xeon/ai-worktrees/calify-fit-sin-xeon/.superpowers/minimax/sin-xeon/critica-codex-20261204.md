codex
Revisión estática completada; no ejecuté tests ni red.

1. **La prueba acepta pasar sin el cambio.**  
   `tests/ci/ci-sin-xeon.bats:112-116` y `:144-148` pasan en la base, como reconoce el plan en `.superpowers/minimax/sin-xeon/plan.md:198-200`.  
   **Corrección:** conservarlas como invariantes, pero añadir aserciones explícitas que fallen con los `runs-on` originales; no contarlas como evidencia del cambio.

2. **«CI listo» queda parcialmente especificado.**  
   `tests/ci/ci-sin-xeon.bats:150-167` no comprueba `timeout-minutes`, el nombre del paso, el cuerpo exacto ni `continue-on-error`. Un constructor podría añadir `continue-on-error: true` y el check podría resultar verde aunque falle.  
   **Corrección:** validar esos campos y rechazar explícitamente `continue-on-error`, o comparar la estructura completa del job.

3. **La verificación remota no demuestra que existan los checks requeridos.**  
   `.superpowers/minimax/sin-xeon/plan.md:337-339` solo espera código 0 de `ci-github.sh`; `ci-github.sh:164-197` agrupa checks y `:225-230` solo falla ante conclusiones no verdes. Podría pasar sin `CI listo` o sin comprobar los checks esperados.  
   **Corrección:** validar en la salida los nombres y conclusiones exactos (`build` y `CI listo`) y documentar/verificar aparte el ruleset requerido.

4. **El comando remoto falla tal como está escrito.**  
   `.superpowers/minimax/sin-xeon/plan.md:339` pasa `'bash $S/ci-github.sh ...'` dentro de `verificar.sh`; `verificar.sh:175` ejecuta ese texto en un nuevo `bash -c`, pero `S` no se exporta. Se intentará abrir `/ci-github.sh`.  
   **Corrección:** usar la ruta absoluta dentro del comando o hacer `export S=...` antes de invocar `verificar.sh`.

5. **La política de runners no es una barrera de seguridad contra cambios del workflow.**  
   `.github/workflows/ci.yml:9,14-15` selecciona el runner antes de ejecutar `scripts/check-workflow-runners.sh:88-127`. Un PR que modifique `runs-on` podría ejecutar el job en un self-hosted antes de que el script lo rechace.  
   **Corrección:** añadir una protección independiente (CODEOWNERS/ruleset para workflows o política organizacional que prohíba self-hosted en PRs no confiables).

6. **El mensaje promete una restricción que el código no impone.**  
   `scripts/check-workflow-runners.sh:31,115-116,134` permite `[self-hosted, isla-*]` en cualquier workflow, aunque el plan afirma que son solo para despliegue (`.superpowers/minimax/sin-xeon/plan.md:307-310`).  
   **Corrección:** limitar esa excepción a los jobs/workflows de despliegue y añadir un caso que rechace una isla en `ci.yml`, o declarar explícitamente ese riesgo aceptado.

7. **La restricción “todo comando lleva `S=...`” se contradice.**  
   `.superpowers/minimax/sin-xeon/plan.md:62` lo exige, pero los comandos de commit en `:247` y `:318` no incluyen `S`.  
   **Corrección:** anteponer la asignación a esos comandos o retirar/modificar la restricción.

CRITICA: OBJECIONES
