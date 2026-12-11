Revisé el plan contra el código real. La lógica central de la Tarea 1 se sostiene:

- `.gitignore:2` ignora `/.superpowers/`, así que el archivo seguirá en disco sin aparecer en el diff.
- El hook `.githooks/pre-commit` no estorba un commit que solo borra. Solo formatea y analiza los `.php` que se agregan o modifican (`--diff-filter=ACMR`, `:35-36`), y con un borrado esa lista queda vacía y el hook termina en `exit 0`.
- La advertencia de no usar `--only` con pathspec es correcta: con pathspec, git volvería a agregar el archivo.
- La prueba con `origin/develop...HEAD` compara contra el punto donde la rama se separó de develop. Así detecta de verdad que el commit existe, no solo que se ejecutó `git rm --cached`.

Quedan estas objeciones:

1. **La Tarea final depende de un archivo en `vendor/` que el plan no comprueba.** Las Reglas (`plan.md:66-71`) reconocen que un archivo de entorno colado en `vendor/orchestra/testbench-core/laravel/` causó los 103 fallos `no such table: cache` de la ronda 3. El commit `60b499a` dice lo mismo. Pero el Diagnóstico (`plan.md:12-44`) no dice si ese archivo ya se borró, y el constructor tiene prohibido tocar `vendor/`. Si sigue ahí, `vendor/bin/pest` de `plan.md:99` fallará igual, y la ronda terminará en `bloqueo.md` sin que el constructor pueda arreglarlo. No pude confirmarlo: el hook de entorno bloquea Glob sobre esa ruta.
   **Corrección:** agregar al Diagnóstico algo como «Verificado (fecha): `test ! -e vendor/orchestra/testbench-core/laravel/.env` → éxito; lo borró César/el arquitecto». Agregarlo también como paso 0 de la Tarea final: `test ! -e vendor/orchestra/testbench-core/laravel/.env || { escribir bloqueo.md; parar; }`. Así se para antes de gastar la suite completa.

2. **La comprobación del paso 3 no basta para el paso 4.** El paso 3 (`plan.md:78`) revisa el índice antes del commit, pero el paso 4 lo ejecuta el hook y el commit queda sin revisar. Si el hook o alguna sesión paralela que comparta el índice mete algo entre los pasos 3 y 4, el commit sin pathspec lo incluye. Esto contradice «tocar cualquier archivo versionado salvo…» (`plan.md:62-63`), y nada lo detectaría.
   **Corrección:** después del paso 4, agregar `test "$(git show --name-status --format= HEAD)" = "$(printf 'D\t.superpowers/minimax/privacidad-registro/plan.md')"`. Si falla, escribir `bloqueo.md` y parar, sin hacer reset.

3. **La prueba de aceptación no prueba que el archivo siga en disco.** `plan.md:87-90` quitó `plan-sigue-en-disco`, pero el paso 2 promete que el archivo «queda en disco». Si el constructor usa `git rm` sin `--cached`, la verificación de `plan.md:93` pasa igual y el archivo desaparece del worktree. Es la copia de trabajo que leen los revisores, aunque exista otra sellada.
   **Corrección:** agregar al comando de Verificación `&& test -f .superpowers/minimax/privacidad-registro/plan.md && git check-ignore -q .superpowers/minimax/privacidad-registro/plan.md`. Así no contradice `revision-3.md`, que pide sacarlo del diff, no del disco.

4. **El límite de memoria de PHPStan no coincide con el repo.** La Tarea final (`plan.md:99`) usa `--memory-limit=2G`. El `CLAUDE.md` del repo y el hook (`.githooks/pre-commit:97`) usan `1G`. Es un detalle menor: si pasa con 2G y no con 1G, el hook o el CI podrían fallar después.
   **Corrección:** usar `--memory-limit=1G` igual que el CI, o justificar los 2G en el Diagnóstico.

CRITICA: OBJECIONES
