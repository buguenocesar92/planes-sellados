
## Tarea 2: traer develop y portar el detector endurecido de calify-fit-api (enmienda del arquitecto, 2-dic)

**Contexto.** El PR #19 quedó en rojo solo por fallas que ya traía develop, y esas se arreglaron en el PR integrado #20
(fusionado en `c28596e4`). Además, la revisión del mismo cambio en calify-fit-api (#53, fusionado en `97b8276b`, tres
rondas) endureció el detector: lista permitida incondicional y fallo cerrado ante YAML multilínea o comillas sin cerrar.
La base de este carril pasa a ser `origin/develop` = `c28596e4`.

1. `git merge --no-edit origin/develop`: **merge, nunca rebase**, porque la rama ya está publicada. Si hay conflicto en
   `.github/workflows/*.yml`, conserva lo de develop (el paso de instalación con `COMPOSER_GH_TOKEN`) y quita el atajo
   de dependabot en `runs-on`. El commit de merge va solo, sin cambios propios.
2. **Rojo.** Copia a `tools/security/check-workflow-runners.test.sh` los casos del test de origen
   (`/home/cesar/ai-worktrees/calify-fit-api-dependabot-sin-xeon/tools/security/check-workflow-runners.test.sh`, solo
   lectura) y adapta la expresión canónica a la de este repo. Tienen que quedar los casos de `ubuntu-22.04`,
   `ubuntu-24.04-arm`, valor arbitrario, YAML multilínea (`>`, `|`, valor vacío), comilla sin cerrar y el atajo de
   dependabot. Commit del test solo y rojo con
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 2 --rojo 'bash tools/security/check-workflow-runners.test.sh'`.
3. **Verde.** Porta la lógica de `check-workflow-runners.sh` del origen. Acepta solo tres valores de `runs-on`: la
   expresión canónica de este repo, `ubuntu-24.04` exacto y `[self-hosted, isla-*]`. Cualquier otro valor es FALLO.
   Verifica con
   `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dependabot-sin-xeon 2 'bash tools/security/check-workflow-runners.test.sh && bash tools/security/check-workflow-policy.sh && shellcheck tools/security/check-workflow-runners.sh tools/security/check-workflow-runners.test.sh'`.
   Commit con `git commit --only -- tools/security/check-workflow-runners.sh` y mensaje en español con el porqué.
4. Después vuelve a correr los pasos 1 y 2 de «Verificación final». El paso 3 (evidencia remota de `gh pr checks 19`) lo
   corre el orquestador.

Fuera de alcance de la Tarea 2: cualquier cambio a workflows que no sea quitar el atajo de dependabot, y tocar el
repositorio calify-fit-api.
