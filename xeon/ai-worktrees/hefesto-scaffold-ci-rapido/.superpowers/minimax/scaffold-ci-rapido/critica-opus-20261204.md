# Crítica del plan scaffold-ci-rapido: Opus (subagente de solo lectura, con ejecución de comandos de lectura), 4-dic ~09:00

Relevo: agy sin sesión, Codex sin cuota hasta las 10:48.

1. El test nuevo de la Tarea 1 pide `$revisados >= 27`, pero hay 24 jobs fuera de la isla (25 tras la Tarea 2). Corrección: `>= 24` y arreglar el diagnóstico.
2. `tests/Generador/Nucleo/WorkflowGeneraUnProyectoTest.php:103` exige `on(generador) == on(ci)`, y `workflow_call` lo rompe. Corrección: autorizarlo, comparar sin `workflow_call` y sumarlo al Verde 2.
3. `MotorPostgresTest.php:109-150` cuenta `PORTABILIDAD_MARIADB_HOST` igual a 1 en `ci.yml`. Si `estatico` copia el `env:`, la cuenta da 2. Corrección: `estatico` sin `env:` y el test en el Verde 2.
4. `CiDelNucleoTest.php:83-89` usa `JOBS_SOLO_EN_GITHUB`, que el plan borra, y el plan prohíbe borrar aserciones. Corrección: autorizar el borrado explícito.
5. `tools/ci/probar-guardia-token.sh` (espera 2/4) y `tools/ci/probar-auth-composer.sh` (el punto 5 exige el token en el Pest) quedan desfasados. Corrección: autorizarlos, ajustarlos (3 1 1 con total 5; el punto 5 invertido) y correrlos en el Verde 2.
6. `->not->toHaveKey($k, $msg)` usa `$msg` como valor, así que pasa aunque la clave exista. Corrección: `array_key_exists(...)->toBeFalse`.
7. `cache: npm` en `tests` sin `npm ci`: el post-paso de setup-node podría fallar (no verificado). Corrección: quitarlo de `tests`.
8. La seguridad es aceptable, pero falta escribir el porqué. La guardia solo busca en `vendor`; falta el cache-dir y el `COMPOSER_HOME` de Composer. `--no-plugins` tras el argumento es válido, y `dump-autoload` corre `post-autoload-dump`, que basta.
9. El sondeo de vcs del Pest se salta sin token: hay que declarar dónde queda esa cobertura (`generador.yml`).
10. Menores: correr actionlint sobre todo el directorio; contar `persist-credentials` vía YAML, no con grep; la caché compartida y la concurrencia están bien; avisar al coordinador del cambio de política.

Verificado por el crítico: Rojo, Verde y comillas correctos; los 6 tests de la Tarea 2 fallan en la base; el nowdoc coincide con el bloque `|` usando `rtrim`; no hay choques de globales.

CRITICA: OBJECIONES
