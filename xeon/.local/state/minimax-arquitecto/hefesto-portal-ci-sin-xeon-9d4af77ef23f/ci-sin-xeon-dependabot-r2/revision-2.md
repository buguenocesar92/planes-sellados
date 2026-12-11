**Revisión de la ronda r2 de `ci-sin-xeon-dependabot`: aprobada, sin ítems de CAMBIOS.** La revisión anterior aprobaba y no dejó ítems pendientes, así que no hay nada marcado como [REPETIDO]. No ejecuté comandos: revisé el plan, el diff, el log y `verificacion.txt`.

**Plan contra diff**
- **Cláusula de Dependabot:** `|| github.actor == 'dependabot[bot]'` desapareció de los cinco `runs-on`: `ci.yml:29`, `:260`, `:298`, `:501` y `consola.yml:67`. El resto de la expresión quedó igual carácter por carácter: la comprobación de mismo repositorio, que mantiene a los forks fuera del Xeon, el `fromJSON('["self-hosted","xeon-ci"]')` y los respaldos (`ubuntu-24.04` en el job `tests`, `ubuntu-latest` en los demás). Solo se quitaron los paréntesis que sobraban.
- **Comentarios:** los cuatro comentarios con la frase falsa ahora dicen «Las PR de Dependabot van a GitHub como las demás (orden de César, 2-dic: CI/CD fuera del Xeon).» Solo cambió el salto de línea. El comentario del job `tests` (`ci.yml:25-28`) no hablaba de Dependabot y no se tocó, como pide el plan.
- **Fuera de alcance:** está intacto. Los comentarios de secrets (`ci.yml:125`, `:174` y `:368`, que en el plan figura como `:366`), `desplegar.yml` y `migrar.yml` (que corren en `isla-portal`, no en el Xeon) y `dependabot.yml` no cambiaron. No queda ninguna cláusula `dependabot[bot]` en ningún `runs-on` de `.github/`.

**Tests**
- `RunnerDeCiSegunCuotaTest.php` compara la expresión nueva exacta en los cinco jobs. Agrega una prueba propia para `ci.yml/tests` con el respaldo `ubuntu-24.04`, que antes ninguna aserción cubría. La expresión regular del comentario quedó ajustada a `runs-on: ${{ vars.RUNNER_CI`.
- Si alguien volviera a meter la cláusula de Dependabot, la comparación exacta fallaría. El test prueba el comportamiento de verdad.
- 9 pruebas y 28 aserciones: cuadra con los casos del archivo.

**Evidencia en `verificacion.txt`**
- **Tarea 1:** los cuatro comandos de la lista «Verde» terminaron con salida 0, igual que Pest con `carga-segura` y `pint --test`.
- **Final:** los cinco checks del PR #45 pasaron, y el comando comprueba que `headRefOid` es igual a HEAD. `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` terminaron en 0, sin hallazgos.
- **Diferencia con el plan:** el comando del PR no lleva el `--fail-fast` del texto del plan. Lo acepto porque es más estricto, no más laxo: además de la salida de `--watch`, comprueba que cada check esté en `pass` o `skipping`.
- **Rojo:** no hay bloque `--rojo`. La sección r2 no lo exige, porque en esta ronda no se construyó nada.

**Seguridad:** el cambio reduce lo que corre en hardware propio, porque Dependabot deja de usar el runner self-hosted. La guarda contra forks se mantiene y el diff no trae secretos.

**Commits:** los tres (`dcc2eab`, `4cd7504`, `a8d89a7`) están en español, explican el porqué y no traen atribución a IA. Que sean tres y no uno lo admite la sección r2 del plan, porque se integran con squash merge.

VEREDICTO: APROBADO
