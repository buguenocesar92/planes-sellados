# Bloqueo — Tarea 1

11 de las 12 pruebas del archivo pasan con el código del plan. La prueba
«la consola con --json devuelve un error estructurado y ningún token»
(`tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php:82-86`) no puede pasar tal cual con lo que
el plan pide a la consola (una sola línea `{"status":"error","message":"…"}`).

Error literal:

    Output does not contain "Habilidad no permitida: *".

Causa: en `Illuminate\Testing\PendingCommand` (vendor/laravel/framework/src/Illuminate/Testing/PendingCommand.php:615-623),
cada `expectsOutputToContain` es una expectativa Mockery de `doWrite` con `atLeast()->times(0)`; cuando una línea
escrita coincide con varias, solo la primera expectativa la consume. La línea JSON única contiene
`"status":"error"` (primera expectativa) y también `Habilidad no permitida: *`, pero la segunda expectativa nunca
se dispara y queda sin cumplir. Para satisfacer ambas hacen falta DOS escrituras distintas: una con
`"status":"error"` y otra, separada, que contenga el mensaje sin esa subcadena (p. ej. además de la línea JSON,
imprimir el mensaje por `$this->error()`), lo que ensucia la salida JSON que consumen los agentes y no está en el plan.

Estado: el código de la Tarea 1 (modelo, pantalla, consola) está escrito en el working tree, sin commit. No improvisé
un segundo mensaje fuera del contrato. Opciones para el arquitecto: (a) cambiar la prueba para que solo exija
`'"status":"error","message":"Habilidad no permitida: *"'` en una expectativa, o (b) aceptar la doble salida.

Nota aparte: las pruebas emiten 11 «warnings» por `file_get_contents(/app/.env)` (el worktree no tiene `.env`, el
plan lo anticipa); no son fallos.
