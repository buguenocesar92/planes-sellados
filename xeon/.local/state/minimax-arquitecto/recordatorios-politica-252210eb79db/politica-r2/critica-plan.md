**Crítica de `.superpowers/minimax/politica-r2/plan.md`**

En general el plan se sostiene:
- **El criterio de la Tarea 1 es fuerte.** Exige que el árbol sea idéntico a `5bacf5d` (`git diff --quiet 5bacf5d HEAD`). Así es difícil que un test pase con el código mal.
- **`.superpowers/` está ignorado**, como dice el plan (`.gitignore:61`).
- **El commit parcial durante el revert funciona.** `git commit --only` no se rechaza, porque Git solo prohíbe el commit parcial con `CHERRY_PICK_HEAD` o `MERGE_HEAD`. Además, el commit borra `REVERT_HEAD`.
- **El hook de pre-commit no estorba.** `.githooks/pre-commit:35` solo pasa Pint sobre los `.php` añadidos o modificados, y gitleaks `--staged` no marca los borrados.

Aun así hay cuatro objeciones concretas:

1. **La regla de salida del criterio 7 da por falsos positivos hallazgos que no se han mirado** (plan:134). El plan declara falso positivo cualquier hallazgo de gitleaks en `check-workflow-policy.test.sh` o `.canonico.test.sh` sin inspeccionarlo. Pero `71db0d9` y `0b82cac` **siguen en la historia** que se publica: el revert no los borra. Si esos fixtures traen un secreto real, el plan lo publica. Además, la excepción por ruta tapa cualquier secreto que se agregue después a esos archivos.
   **Corrección:** antes de usar la variante con `:(exclude)`, correr `gitleaks git --redact --report-format json --report-path <tmp fuera del repo> --log-opts="0e9f94bb…..HEAD" .`. Hay que anotar en `verificacion.txt` (con `verificar.sh`) el `RuleID`, el `File`, el `Commit` y la `StartLine` de cada hallazgo. Para cada uno se comprueba con `git show <commit>:<file>` que la línea sea un literal de prueba evidente (un token de ejemplo o un placeholder). Si un solo hallazgo no cumple, hay bloqueo. La exclusión se aplica solo a esos commits (`71db0d9`, `0b82cac`), no a la ruta en general.

2. **No se sabe qué hacer cuando el revert da conflicto** (plan:58, 61). La regla dice «parar y no resolver a mano», pero el worktree queda a medio revertir: con conflictos, `REVERT_HEAD`, el directorio `sequencer/` y el índice sucio. Como solo está permitido `git revert --no-commit` y `reset` está prohibido, el arquitecto hereda un árbol sucio, y cualquier `verificar.sh` posterior falla.
   **Corrección:** añadir a lo permitido `git -C <worktree> revert --abort`. Se ejecuta solo después de guardar en `bloqueo.md` la salida literal de `git status` y `git diff --name-only --diff-filter=U`. Después se comprueba `test -z "$(git status --porcelain)"`.

3. **Los SHA abreviados en los rojos pueden dar un rojo «válido» por error de git** (plan:68-69, 71, 86, 95). `git diff --quiet 5bacf5d HEAD` sale 128 si la referencia no resuelve, y `verificar.sh --rojo` lo acepta como rojo (`verificar.sh:183`: basta `rc != 0`).
   **Corrección:** usar los SHA completos de `5bacf5d`, `71db0d9` y `0b82cac` en todos los comandos. Además, en los dos rojos, exigir el código exacto: `git diff --quiet <sha40> HEAD -- . ":(exclude).superpowers"; test $? -eq 1 && exit 1 || exit 0`, invirtiendo la lógica para que solo cuente el 1 de «difiere». Si no, añadir un paso previo `git cat-file -e <sha40>^{commit}` para cada SHA, que debe salir 0.

4. **El paso remoto no tiene comando** (plan:132). El criterio 13 supone que existen el push y el PR, pero no dice con qué remoto, rama, cuenta ni base. El Diagnóstico usa el remoto `hefesto/` (plan:5), no `origin`. El criterio 12 además corre `git fetch` en otro repo (`/home/cesar/Dev/personal/hefesto-scaffold`) sin decir con qué cuenta.
   **Corrección:** escribir los comandos literales, después del criterio 12 y solo si los criterios 1 a 12 dieron 0:
   - `git -C <worktree> push -u hefesto bugfix/politica-workflows`
   - `GH_TOKEN="$(gh auth token --user buguenocesar92)" gh pr create -R Hefesto-spa/recordatorios --base develop --head bugfix/politica-workflows --title … --body-file …`

   El cuerpo del PR debe incluir el aviso obligatorio de Fuera de alcance: este PR revierte una mejora de seguridad que todavía no está publicada.

Dos observaciones menores, sin corrección obligatoria:
- **La regresión no se corre antes del cambio.** El tercer comando de la Tarea 1 (plan:97) dice «verdes hoy y después», pero no se pide correrlo antes. Conviene correrlo también antes del revert, para tener la línea base.
- **El riesgo de seguridad que queda abierto está bien documentado** (plan:138). Con `dd77136e`, el checker falla abierto y se ejecuta desde el checkout del PR. Debe quedar tal cual en el informe y en el aviso a César.

CRITICA: OBJECIONES
