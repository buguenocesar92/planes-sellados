Las referencias de línea del plan sí coinciden con el código actual (`ci.yml:89,248`, `consola.yml:88`, test `:96-103`, lock `:7`). Objeciones:

1. La verificación `git diff --numstat ... | grep "1 1 composer.lock"` no demuestra que solo cambió `content-hash`; cualquier sustitución de una línea pasaría. El plan lo exige en `.superpowers/minimax/inv-composer-org-r3/plan.md:82-85`. Corrección: comparar el diff exacto de `composer.lock` o verificar que la única línea modificada sea `composer.lock:7`.

2. El nuevo test de `RepositoriosDeComposerTest` probaría la declaración YAML, no que CI ejecute realmente Composer 2.11.3. Un paso posterior podría ejecutar `composer self-update`, anteponer otro binario al `PATH` o usar otro workflow y el test seguiría verde. La configuración actual usa Composer posteriormente en `.github/workflows/ci.yml:111-132` y `:158-159`. Corrección: comprobar explícitamente `composer --version` en cada job, prohibir sobrescrituras posteriores y cubrir también `.yaml` si se pretende vigilar todos los workflows.

3. La verificación local no reproduce el entorno declarado: `$C/composer` es un wrapper que ejecuta `php`, y aquí `php` es 8.4.28, mientras CI instala PHP 8.5 (`.github/workflows/ci.yml:86,245`, `.github/workflows/consola.yml:85`). El plan afirma equivalencia en `.superpowers/minimax/inv-composer-org-r3/plan.md:47-49`. Corrección: ejecutar el phar con `/usr/bin/php8.5` o verificar y fijar también la versión de PHP.

4. Hay riesgo de cadena de suministro sin cerrar: el preflight solo comprueba existencia y texto de versión (`plan.md:41-49`), no el SHA-256 del binario que ejecutará Composer con credenciales (`.github/workflows/ci.yml:111-132`, `.github/workflows/consola.yml:100-113`). Corrección: registrar el digest esperado y verificarlo antes de usar el binario; idealmente añadir la comprobación al entorno de CI.

5. `PHPSTAN_HOOK_OMITIR=1` no garantiza omitir PHPStan. El hook solo consulta esa variable cuando no encuentra ni `vendor/bin/phpstan` ni un contenedor (`.githooks/pre-commit:88-108`); este worktree sí tiene `vendor/bin/phpstan`. Además, `tests/` está fuera de los paths analizados (`phpstan.neon:19-21`), por lo que la variable resulta inoperante. Corrección: declarar correctamente que PHPStan no se ejecuta por el alcance del archivo, o ejecutar la comprobación directa; no presentar esa variable como mecanismo efectivo aquí.

6. `./vendor/bin/pint --dirty --format agent` puede modificar cualquier PHP sucio del worktree, contradiciendo la restricción de tocar solo las rutas previstas (`plan.md:94-106`). Corrección: exigir worktree limpio antes de ejecutar Pint o pasarle exclusivamente `tests/Feature/RepositoriosDeComposerTest.php`.

7. Los comandos dependen de que `$S` siga definido en una shell anterior (`plan.md:42`, usado en `:72`, `:90` y `:100`). Copiados individualmente fallan porque `bash $S/verificar.sh` recibe una ruta vacía. Corrección: usar la ruta absoluta o definir `S=...` dentro de cada comando.

CRITICA: OBJECIONES
