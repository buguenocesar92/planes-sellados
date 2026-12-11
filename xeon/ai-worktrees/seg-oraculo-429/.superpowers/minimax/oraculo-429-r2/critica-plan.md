Contrasté el plan con `.githooks/pre-commit`, `CHANGELOG.md:118-124` y `ci-github.sh`. El planteamiento sirve: traslado byte a byte, el rojo y el verde de la Tarea 1 y la Tarea final con los escáneres. Antes de sellarlo hay que corregir lo siguiente.

1. **El diagnóstico se equivoca sobre el hook, y la Tarea 1 probablemente terminará en `bloqueo.md`.** La línea 43 dice que `cherry-pick --continue` «solo deja en stage `CHANGELOG.md` (sin `.php`)». No es así:
   - Cuando un cherry-pick queda en conflicto, lo que no chocó ya está en el índice. Ahí quedan los `.php` de `ed9e39a9` (los cambiados en `app/` y en `tests/`), junto al `CHANGELOG.md` resuelto.
   - Con un solo pick, `git cherry-pick --continue` ejecuta `git commit` sin `-n`, así que el pre-commit corre.
   - En ese caso `.githooks/pre-commit:35` recoge esos `.php`. `:43` les pasa Pint y los vuelve a agregar si cambian (`:47-51`). `:111` corre PHPStan sobre los de `app/` y `:121` cancela el commit si encuentra errores.
   - Todo eso se ejecuta con el `vendor/` del worktree, que el propio plan dice que no coincide con el `composer.lock` de develop (líneas 55-56). Si Pint cambia el formato o PHPStan falla por esa diferencia, la verificación verde (`git diff --quiet ed9e39a9 HEAD`) falla y el constructor tiene que detenerse por regla.

   **Corrección:**
   - Reescribir la línea 43 con el comportamiento real.
   - Antes de sellar, el arquitecto mide sobre `ed9e39a9` y con el `vendor/` actual dos cosas: `./vendor/bin/pint --test` sobre los 7 archivos y `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` sobre los 4 de `app/`. Las dos salidas, con su código, van al diagnóstico.
   - Si alguna falla, la solución es alinear `vendor/` con el lock de develop (`composer install`), sacándolo de «Fuera de alcance». No sirve dejar que el constructor choque con el hook.

2. **Si se acaba la cuota de Actions, la entrega queda bloqueada sin salida.** Todo el comportamiento se apoya en `ci-github.sh … exit=0` (líneas 57-59 y 188-191). El mismo `.githooks/pre-commit:58` recuerda que esa cuota se agota.
   **Corrección:** añadir un plan B para el arquitecto. Si `ci-github.sh` termina por cuota o por tiempo, corre en local los tres tests focales del arreglo con `verificar.sh oraculo-429-r2 final`:
   - `tests/Feature/Geocerca/IngresoEnLaZonaTest.php`
   - `tests/Feature/Huella/IngresoConHuellaGeocercaTest.php`
   - `tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php`

   Lo hace después de alinear `vendor/` como en el punto 1, y lo anota como evidencia parcial. Hay que decirlo explícitamente, porque hoy el plan prohíbe correr Pest en local (línea 238) y no ofrece ninguna salida.

3. **`--sha <HEAD empujado>` es ambiguo y puede fallar.** `ci-github.sh:64-67` exige 40 caracteres hexadecimales y responde con salida 64 a un SHA corto.
   **Corrección:** escribir `--sha "$(git rev-parse HEAD)"`, ejecutado justo después del push, en las líneas 189 y 232-233.

4. **El paso 3 tiene un caso sin cubrir.** «Si un hook cancela el commit … `git cherry-pick --abort`» deshace también el primer cherry-pick: no, `--abort` vuelve al estado previo a ese pick, que está bien. Pero si Pint ya reescribió archivos en el árbol (`:43`) y después PHPStan cancela, no hay ninguna instrucción para registrar qué tocó Pint.
   **Corrección:** antes del `--abort`, guardar en `bloqueo.md` la salida de `git diff --stat` y de `git diff --cached --stat`. Así el arquitecto sabe si el bloqueo fue por formato o por análisis.

5. **Al registro le falta la evidencia de Vitest.** Ninguno de los 11 archivos es `.ts`, así que la nota de memoria sobre Vitest no aplica. Esto se puede ignorar.

   El problema real está en la Tarea final: el bloque `test -z "$(git status --porcelain)"` se registra antes que los escáneres. Si un escáner deja algo escrito, el estado limpio ya quedó certificado antes y nadie lo detecta.
   **Corrección:** repetir `verificar.sh oraculo-429-r2 final 'test -z "$(git status --porcelain)"'` como último bloque, después de los dos escáneres. Si la compuerta no admite dos bloques con el mismo comando, cambiar el texto de este último, por ejemplo con `git status --porcelain --untracked-files=all`.

CRITICA: OBJECIONES
