Revisé el plan contra `.githooks/pre-commit`, `ci-github.sh` y `.gitleaksignore`. Hay tres fallos que, ejecutados al pie de la letra, dejan la compuerta en rojo o no detectan lo que dicen detectar.

1. **Bloques de código mal cerrados en la «Verificación» de la Tarea 1 (`plan.md:167-188`).** El bloque `bash` abierto en la línea 167 se cierra en la 174. Las líneas 175-176 (los comandos de A8 y A9) quedan fuera de todo bloque. Después, el ``` de la 177 abre un bloque nuevo que se cierra en la 181. Desde ahí, el mensaje de commit (182-187) queda fuera de bloque y el ``` de la 188 abre otro que se traga «## Tarea final». Quien extraiga los comandos por bloques (con `sed`, como dice la memoria) obtiene 6 comandos y no 8. El «mensaje literal» del commit ya no está dentro de un bloque, y los comandos finales cambian de bloque.
   **Corrección:** borrar el ``` de la línea 174 y dejar uno solo después de la 176, de modo que los 8 comandos queden en un único bloque `bash`. Así la línea 177 deja de abrir un bloque y el mensaje de commit (181-188) vuelve a quedar dentro de su propio bloque.

2. **A9 falla siempre, aunque `vendor/` esté alineado (`plan.md:161` y `:176`).** `composer install --dry-run` imprime siempre la cabecera «Installing dependencies from lock file (including require-dev)». Por eso `grep -c -E 'Installing|…'` devuelve ≥1 también cuando no hay nada que instalar. El comando final de A9 nunca da `exit=0`, y por la regla de «la compuerta exige el último verde», el slug queda bloqueado.
   **Corrección:** contar solo las líneas de operación, `grep -c -E '^\s*- (Installing|Upgrading|Downgrading|Removing) '`. Otra opción es exigir `grep -q 'Nothing to install, update or remove'`. Hay que cambiarlo en A9 y en el comando de la línea 176.

3. **El chequeo de «Pint reformateó algo» del paso 5 no puede detectarlo (`plan.md:141-143`).** El hook vuelve a agregar al índice lo que Pint tocó (`.githooks/pre-commit:47-53`) y el commit sigue adelante. Al terminar, `git diff --name-only` queda vacío aunque Pint haya reformateado archivos de develop. Además, si el commit sí se hizo, `git merge --abort` ya no aplica: no hay fusión en curso.
   **Corrección:** quitar la condición `git diff --name-only` del paso 5 y escribir dos casos:
   - (a) si el commit falla (hook rojo), la fusión sigue abierta: `git merge --abort`, `bloqueo.md` y PARAR;
   - (b) si el commit se hizo, el detector de reformateo es A6 (`HEAD^2..HEAD` fuera de la lista de la rama). Si A6 sale distinto de 0, `bloqueo.md` y PARAR, sin abortar ni hacer reset (ambos prohibidos). Hay que anotarlo junto a A6.

4. **`vendor/` queda desalineado si se aborta después del paso 4b (`plan.md:133-143`).** Si el commit falla y se ejecuta `git merge --abort`, `vendor/` queda instalado con el lock de develop (filament 5.12.4) mientras la rama vuelve a tener 5.11.0. La siguiente ronda (r5) arrancaría con Pint, PHPStan y Pest sobre un `vendor/` que no corresponde al lock de la rama.
   **Corrección:** añadir al procedimiento de aborto de los pasos 4b y 5: «tras `git merge --abort`, `~/bin/carga-segura u3r4-composer-back -- composer install --no-interaction --no-scripts` para devolver `vendor/` al lock de la rama, y anotarlo en `bloqueo.md`».

5. **El hook va a correr Pint y PHPStan sobre todos los `.php` de 653 commits (`plan.md:137-141`).** `git diff --cached --diff-filter=ACMR -- '*.php'` (`.githooks/pre-commit:35`) incluye todo lo que trae develop. Eso es en la práctica un PHPStan casi completo en local, justo lo que prohíbe el anexo de r3. El plan lo ampara con carga-segura, pero no lo declara como excepción.
   **Corrección:** añadir una excepción (d) explícita en «Reglas» (`plan.md:85-90`): «el hook pre-commit del commit de fusión corre PHPStan sobre los PHP de develop; permitido solo por carga-segura `u3r4-commit`». Hay que agregar también qué hacer si carga-segura no da cupo en un tiempo razonable: esperar, no cortar y no reintentar en paralelo, como ya dice la regla general.

6. **A7 ignora las líneas vacías agregadas o quitadas (`plan.md:173`).** El filtro `grep -E "^[+-][^+-]"` descarta un `+` o `-` solo (línea en blanco) y también las líneas de código que empiezan por `-` o `+`. Una resolución que se coma o duplique una línea en blanco entre los bloques `use` pasa A7. A5 (Pint) cubre solo una parte de eso.
   **Corrección:** usar `grep -E '^[+-]' | grep -vE '^(\+\+\+|---) '`. Así se excluyen solo las cabeceras de archivo y se comparan todas las líneas cambiadas, incluidas las vacías.

7. **Rutas abreviadas con «…» (`plan.md:118`).** El comando dice `git -C … merge …`, y un constructor sin criterio no puede ejecutarlo tal cual.
   **Corrección:** escribir la ruta completa: `git -C /home/cesar/ai-worktrees/hefesto-u3-primer-uso merge --no-ff --no-commit 8b0321ca655caa2be13d2ec341715f1e7d660e09`. Lo mismo vale para la mención «`>>>>>>> 8b0321ca…`» del paso 4: aclarar que es texto ilustrativo y no un comando.

CRITICA: OBJECIONES
