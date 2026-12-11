Revisé el plan contra `tests/Generador/CiDelNucleoTest.php`, `.github/workflows/dte-spike-d0.yml`, `clasificacion.php`, `verificar.sh`, `check-workflow-policy.sh` y el config de gitleaks. Lo central está bien:

- **Conteo de líneas:** cuadra. El workflow da `3 3`, porque `on:` no cambia. El test da `6 2`.
- **Las reglas de las constantes:** las líneas `:76-104` y `:373-376` existen y la nueva clave `dte-spike-d0/spike` las cumple.
- **El test nuevo:** `disparadoresDe` (`CiDelNucleoTest.php:50-57`) ya maneja que `on` llegue como `true` o como `1`. Con `workflow_dispatch:` sin valor, el test pasa.
- **Las verificaciones:** `verificar.sh` corre con `bash -c` (L175), así que el `<(...)` de la verificación de Pint funciona.
- **Otros tests:** ningún otro test impone reglas a todos los workflows de la raíz que este cambio rompa. `WorkflowGeneraUnProyectoTest.php:126-138` solo prohíbe `bin/scaffold`.

Quedan estas objeciones concretas:

1. **No dice dónde va `bloqueo.md`, y eso choca con otra regla.** Los pasos 4 y 5 y las reglas (`plan.md:113,118,132,136`) piden escribir `bloqueo.md`, pero `plan.md:134` dice «No toca ningún archivo fuera de los dos de la tarea». Si el constructor lo crea en la raíz del worktree, deja un archivo sin rastrear en el repo.
   **Corrección:** fijar la ruta absoluta `/home/cesar/.local/state/minimax-arquitecto/hefesto-dte-d0-r2-797ca36b829d/dte-d0-ci/bloqueo.md` y agregarla como excepción explícita en la regla de `:134`.

2. **El paso 4 da un rojo falso si el constructor hace `git add`.** `git diff --numstat -- <ruta>` (`plan.md:112`) solo compara el árbol de trabajo con el índice. Si el constructor hace `git add` en el paso 2 o 3, el numstat sale vacío, la comprobación falla y escribe un bloqueo que no existe.
   **Corrección:** cambiar los dos `git diff --numstat --` del paso 4 por `git diff HEAD --numstat --`, o agregar al paso 2 «no hacer `git add`; el commit usa `--only`».

3. **La versión de Pint se comprueba después de usarlo.** El paso 3 corre `/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint`, que es el `vendor` de otro worktree, y su versión recién se verifica después del commit (`plan.md:126`). Si ese worktree cambió o lo podaron, Pint ya formateó y el commit ya quedó hecho.
   **Corrección:** mover la verificación `test "$(/home/cesar/ai-worktrees/hefesto-pos-endurecer/vendor/bin/pint --version)" = "Pint 1.30.5"` a un paso 2.5, antes del paso 3. Si falla, va a `bloqueo.md` y PARA.

4. **El Cierre 2 no se puede verificar como está escrito.** «Push fast-forward» no trae el comando ni la comprobación previa, y «si aparece un run de "DTE spike D0"» no dice cómo se comprueba.
   **Corrección:**
   - Antes del push: `test "$(git ls-remote origin refs/heads/spike/dte-d0 | cut -f1)" = 3f9835da67aa3268ad77e34e016612a046ebbdfb`.
   - El push: `git push origin HEAD:refs/heads/spike/dte-d0`, sin `--force`.
   - Después del push, con criterio verificable: `test "$(gh run list -R Hefesto-spa/hefesto-scaffold --workflow dte-spike-d0.yml --commit <head> --json databaseId --jq length)" = 0`.

5. **El Cierre 1 remite a «ver Roles», pero no hay sección «Roles».** Los roles solo aparecen en `plan.md:4` («Copilot cuenta 2 si construyó sonnet…»). Además no se nombra el comando para lanzar el constructor sonnet o Codex, y `minimax-construye.sh` lanza MiniMax, que el plan excluye.
   **Corrección:** crear una sección `## Roles` con el comando de construcción exacto para sonnet y para Codex, y con el revisor y el confirmador que corresponden a cada caso.

6. **Falta registrar una advertencia de seguridad en Fuera de alcance.** El workflow queda solo con `workflow_dispatch`. Si algún día llega a `develop` o `main`, cualquier persona con permiso de escritura podrá dispararlo con los secretos de `dte-sandbox`.
   **Corrección:** agregar en Fuera de alcance: «Antes de que este workflow llegue a la rama por defecto, el environment `dte-sandbox` debe tener revisores obligatorios (required reviewers) o una regla de ramas de despliegue». Así queda constancia para el slug que lo traiga.

CRITICA: OBJECIONES
