Terminé de contrastar el plan con el repo. Encontré un riesgo serio (el hook en el commit de merge) y varios defectos menores.

## Crítica del plan `ci-generado-en-pr-r3`

Lo verifiqué contra el repo y es correcto en esto:
- Los helpers `generadoEnPrJob()` y `generadoEnPrPasoPorPrefijo()` existen (`tests/Generador/GeneradoEnPullRequestTest.php:45` y `:60`). El archivo tiene 7 casos (`:96-288`).
- En la rama, `runs-on` es el conmutador (`generador.yml:41`) y el `diff -r` de data-py no excluye nada (`:255`).
- El paso «Llegó el núcleo políglota…» existe (`:249`).
- `ci-github.sh` acepta `--repo` y `--sha` (`ci-github.sh:20-29`), `red-team-fuzzer --base` existe (`/usr/local/bin/red-team-fuzzer:11`) y `.superpowers/` está ignorado (`.gitignore:54`).
- `filament:upgrade` está en `post-autoload-dump` (`composer.json:64`).

### Objeciones

1. **El commit de merge pasa por el hook con cientos de PHP de develop, y si algo falla ya no hay salida (Tarea 2, pasos 7-8).**
   - `.githooks/pre-commit:35` toma `git diff --cached --diff-filter=ACMR -- '*.php'` contra HEAD. En un merge eso incluye todos los `.php` que develop cambió, no solo los 3 de la rama.
   - Pint los formatea y los vuelve a agregar en silencio (`:43-51`). PHPStan los analiza fuera de `carga-segura`, con `--memory-limit=1G` (`:132`).
   - El paso 8 detecta el daño solo **después** del commit y ordena «parar, sin tocar nada». Como `reset` está prohibido, queda en la rama un merge contaminado sin forma de recuperarlo.
   - **Corrección:** agregar un paso 6b antes del commit:
     `mapfile -t P < <(git diff --cached --name-only --diff-filter=ACMR -- '*.php'); ./vendor/bin/pint --test "${P[@]}"`.
     Si sale distinto de 0: `git merge --abort`, `bloqueo.md` y parar. Hay que dejar escrito que el hook corre PHPStan sobre esos N archivos y que una salida 1 del hook se trata igual: abort y `bloqueo.md`. El paso 7 ya lo hace; el problema es que el paso 8 no tiene vuelta atrás.

2. **Una de las premisas de la evidencia del rojo es falsa (Tarea 1, paso 2).**
   - El plan dice que `fromJSON(` «no aparece en `tests/Generador/*.php`». Pero en la rama aparece en `tests/Generador/CiDelNucleoTest.php:26` (`RUNS_ON_CONMUTABLE`), junto con `RUNNER_CI` y `xeon-ci`.
   - La evidencia funciona igual, porque Pest solo corre `GeneradoEnPullRequestTest.php`. Lo que está mal es el razonamiento.
   - **Corrección:** cambiar la frase por «esa cadena no aparece en `GeneradoEnPullRequestTest.php` (el único archivo que corre)».

3. **No se comprueba que `CiDelNucleoTest.php` siga existiendo en develop (aceptación de la Tarea 2, regresión).**
   - Develop reemplazó el conmutador por `CiHospedadoSinXeonTest`, que prohíbe `RUNNER_CI` en `tests/Generador/*.php`.
   - El `CiDelNucleoTest.php` de la rama está lleno de `RUNNER_CI` (`:16-26`, `:76-80`). O develop lo reescribió o lo borró. Si lo borró, el comando de regresión falla con «file not found» y parece un fallo del cambio.
   - **Corrección:** en el Diagnóstico, medir `git cat-file -e f61ce626:tests/Generador/CiDelNucleoTest.php && git cat-file -e f61ce626:tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php` y dejar escrito el resultado. Si alguno no existe, sacarlo del comando.

4. **El paso 5 de la Tarea 2 solo cubre el fallo de auth.**
   - `composer install` también puede fallar por red, por `package:discover` sin `.env` o por `filament:upgrade`.
   - **Corrección:** «Si sale distinto de 0, por cualquier causa: `git merge --abort`, `bloqueo.md` con la salida literal (sin valores de `COMPOSER_AUTH`) y parar».

5. **El script de la Publicación pisa su propio registro (paso 3).**
   - El aviso de `ci-github.sh` se agrega con `>> "$B"`. Los fallos posteriores escriben con `> "$B"` y borran ese aviso.
   - **Corrección:** usar `>> "$B"` en las dos líneas de fallo, `test -n "$RUN"` y la de `gh run view`.

6. **El paso del detector de patrones no produce evidencia útil (Tarea final).**
   - `universal-pattern-detector --with-semgrep .` no mira `tests/` ni YAML ni Markdown. Va a informar «0 archivos analizados» y no aporta nada.
   - **Corrección:** decirlo así: la marca se registra solo para cumplir con la compuerta, y `reporte.md` aclara que no hubo código analizable. O sacar el paso y justificarlo en «Fuera de alcance».

CRITICA: OBJECIONES
