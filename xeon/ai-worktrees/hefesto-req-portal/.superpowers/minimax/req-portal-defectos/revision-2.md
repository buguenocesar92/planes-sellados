1. `presets/modulos/requerimientos/resources/openapi/requerimientos-v1.json:108`: el patrón de `sistema_destino` todavía rechaza `nuevo_modulo`, los guiones bajos y slugs de 64 caracteres que el servidor sí acepta. Cambiarlo exactamente a `^[a-z0-9][a-z0-9_-]{0,63}$`, regenerar/verificar los tipos y agregar una regresión en `ContratoOpenApiTest.php` que pruebe que el contrato admite `nuevo_modulo`.

2. `tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php:8`: el archivo figura `MM`; la versión staged usa el nombre totalmente calificado y el worktree importa `TestResponse`. Por tanto, el árbol verificado no coincide con los commits y se incumple el requisito final de estado limpio. Consolidar la versión final en un commit —o enmendar el de la tarea 4— y dejar `git status --short` vacío.

VEREDICTO: CAMBIOS
1. `presets/modulos/requerimientos/resources/openapi/requerimientos-v1.json:108`: el patrón de `sistema_destino` todavía rechaza `nuevo_modulo`, los guiones bajos y slugs de 64 caracteres que el servidor sí acepta. Cambiarlo exactamente a `^[a-z0-9][a-z0-9_-]{0,63}$`, regenerar/verificar los tipos y agregar una regresión en `ContratoOpenApiTest.php` que pruebe que el contrato admite `nuevo_modulo`.

2. `tests/Generador/Modulos/Requerimientos/Portal/PortalSistemasTest.php:8`: el archivo figura `MM`; la versión staged usa el nombre totalmente calificado y el worktree importa `TestResponse`. Por tanto, el árbol verificado no coincide con los commits y se incumple el requisito final de estado limpio. Consolidar la versión final en un commit —o enmendar el de la tarea 4— y dejar `git status --short` vacío.

VEREDICTO: CAMBIOS
