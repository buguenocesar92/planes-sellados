## Crítica del plan `asistente-minimizacion-r2`

La mayoría de las referencias del plan existen y coinciden con el repo:
- `phpstan.neon:5` está en nivel 8.
- `tests/Feature/Asistente/MinimizacionDeLaPreguntaTest.php` y `tests/Feature/ApiPublica/ChatTest.php` existen.
- La entrada de la rama está en `CHANGELOG.md:12-24`, bajo `## Sin publicar` (`:10`).
- `pest.sh` corre PHP en el host contra el `vendor/` del worktree (`~/.local/state/portal-asistente/pest.sh:23`).
- `verificar.sh` ya rechaza las corridas concurrentes del mismo slug (salida 75).

Hay seis objeciones concretas:

1. **`composer install` puede dejar archivos versionados modificados, y el plan no dice qué hacer.**
   - `composer.json:62-66` corre `php artisan filament:upgrade` en `post-autoload-dump`. Ese comando vuelve a publicar los assets de Filament en `public/js/filament/**` y `public/css/filament/**`.
   - Esos archivos están versionados (el `.gitignore` solo excluye `/public/build`, `/public/hot` y `/public/storage`).
   - Si los assets que trae develop no son idénticos a los que publica el `vendor/` sincronizado, fallan el primer comando de verificación de la Tarea 1 y el último de la final (`git status --porcelain` vacío). El constructor no tiene instrucción para ese caso y no puede commitear porque nada se lo autoriza.
   - **Corrección:** agregar en Tarea 1 un paso 6: «`git -C <wt> status --porcelain -- public/`. Si sale algo, escribe `bloqueo.md` con la lista y PARA (no se commitean ni se restauran assets)». La alternativa es autorizarlo explícitamente: «si solo cambian `public/js/filament/**` y `public/css/filament/**`, commitéalos con `git commit --only -- public/js/filament public/css/filament` y el mensaje "Republica assets de Filament del lock de develop"».

2. **El primer comando de verificación de la Tarea 1 pasa aunque se pierdan entradas de develop o la entrada de la rama.**
   - Solo comprueba que no queden marcadores de conflicto. Pasaría con un `CHANGELOG.md` sin las entradas de develop, sin la de la rama o con ellas en otro orden, y el paso 3 («completas y en su orden», «primero la de esta rama») quedaría sin verificar.
   - **Corrección:** agregar al mismo comando, encadenado con `&&`:
     - `test "$(git diff --numstat origin/develop HEAD -- CHANGELOG.md | cut -f2)" = 0`: no se borra ninguna línea de develop.
     - `git diff 0acabe7^ 0acabe7 -- CHANGELOG.md | grep '^+[^+]' | sed 's/^+//' > /tmp/r2-rama.txt && grep -vxFf <(cat CHANGELOG.md) /tmp/r2-rama.txt | wc -l | grep -qx 0`: la entrada de la rama está completa.
     - `awk '/^## Sin publicar/{f=1;next} f&&/^### /{print;exit}' CHANGELOG.md | grep -qF "El asistente rechaza RUT, correo y teléfono antes de llamar afuera"`: la entrada de la rama va primero.

3. **El patrón de marcadores puede dar un falso rojo.** `^=======( |$)` también reconoce el subrayado de un encabezado setext de Markdown, que es contenido legítimo.
   - **Corrección:** usar `! git grep -n -E "^(<<<<<<< |>>>>>>> )" -- CHANGELOG.md && ! git diff --check HEAD^1 HEAD -- CHANGELOG.md`, o dejar `=======` solo si el arquitecto confirmó antes con `git show origin/develop:CHANGELOG.md | grep -c '^=======$'` → 0. Ese dato no aparece en el diagnóstico.

4. **Las compuertas de la tarea final corren sobre todo el repo tras integrar 173 commits ajenos, y no hay regla para hallazgos que no son de esta rama.**
   - `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`, `phpstan analyse` (sobre `app` y `tools`) y `pint --test app tests` revisan código que entra por develop y que esta rama no toca.
   - Si alguno sale distinto de 0 por un archivo que no está en `git diff --name-only origin/develop...HEAD`, el constructor queda entre «arreglar» (fuera de alcance, cambia código de develop) y nada.
   - **Corrección:** agregar en Reglas: «Si una compuerta final falla por un archivo que no aparece en `git -C <wt> diff --name-only origin/develop...HEAD`, no lo arregles: escribe `bloqueo.md` con la salida literal y PARA».

5. **El diff que verá la revisión no está acotado.**
   - Tras la fusión, `git diff <base>` (la base del slug; `base.txt` todavía no existe en el estado de `asistente-minimizacion-r2`) incluye los 173 commits de develop. En zona sensible el revisor recibiría miles de líneas ajenas y podría marcarlas como cambios fuera de alcance.
   - **Corrección:** en el Diagnóstico o en Fuera de alcance, declarar que el diff a revisar es `git diff origin/develop...HEAD` (o `HEAD^1..HEAD` más `0acabe7`). Las rutas esperadas son exactamente las 14 de `0acabe7` más `CHANGELOG.md` resuelto, y la ronda debe asegurar que `revisar` use esa base y no el HEAD previo a la fusión.

6. **El paso 1 no fija el punto de comparación.**
   - `git fetch origin` puede mover `origin/develop` más allá de lo medido (173 commits, un solo conflicto). El plan ya aborta si aparecen otros conflictos, pero no registra contra qué se integró, y la revisión no puede reproducir la base.
   - **Corrección:** después del fetch, añadir `git -C <wt> rev-parse origin/develop > .superpowers/minimax/asistente-minimizacion-r2/develop.sha`. Usar ese SHA, y no `origin/develop`, en los comandos de verificación (`git merge-base --is-ancestor "$(cat .superpowers/minimax/asistente-minimizacion-r2/develop.sha)" HEAD`) y en las correcciones 2, 4 y 5.

CRITICA: OBJECIONES
