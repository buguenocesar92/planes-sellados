1. `src/xeon_rc/paneles.py:88-95` y `tests/test_paneles_raices.py:164-169`: `_gitdir_permitido` solo lee los primeros 4096 bytes; acepta un `.git` con una línea válida seguida de NUL o bytes inválidos después de ese límite, incumpliendo el rechazo de `.git` con NUL/ilegible. Corrección: rechazar archivos mayores que `LIMITE_GIT` antes de aceptarlos, validar el contenido completo leído y añadir una prueba con NUL posterior al límite.

La revisión anterior de Ruff quedó corregida; la verificación final reporta 422 tests, formato y ShellCheck en verde. No detecté otros problemas de seguridad, secretos ni cambios fuera de alcance.

VEREDICTO: CAMBIOS
1. `src/xeon_rc/paneles.py:88-95` y `tests/test_paneles_raices.py:164-169`: `_gitdir_permitido` solo lee los primeros 4096 bytes; acepta un `.git` con una línea válida seguida de NUL o bytes inválidos después de ese límite, incumpliendo el rechazo de `.git` con NUL/ilegible. Corrección: rechazar archivos mayores que `LIMITE_GIT` antes de aceptarlos, validar el contenido completo leído y añadir una prueba con NUL posterior al límite.

La revisión anterior de Ruff quedó corregida; la verificación final reporta 422 tests, formato y ShellCheck en verde. No detecté otros problemas de seguridad, secretos ni cambios fuera de alcance.

VEREDICTO: CAMBIOS
