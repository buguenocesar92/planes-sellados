# Bloqueo r6 — Tarea 1a, tercer comando (2026-12-10)

Comando (literal del plan):

    bash $S/verificar.sh calidad-sin-herencia-muni-r6 1 'out=$(timeout 1800 ~/bin/carga-segura sinmuni-r6-rojo-neg -- ./vendor/bin/pest tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php --exclude-group lento --filter "solo se parece" --colors=never 2>&1); printf "%s\n" "$out" | tail -5; grep -qE "Tests: +4 passed" <<<"$out" && ! grep -q "failed" <<<"$out"'

Salida (exit 1):

      ! it el detector no marca lo que solo se parece a una clase gob-* wit… 0.03s
      ! it el detector no marca lo que solo se parece a una clase gob-* wit… 0.03s

      Tests:    4 warnings (4 assertions)
      Duration: 0.48s

Causa (medida con `--display-warnings`; pest sale 0 y las 4 aserciones pasan):

    file_get_contents(/home/cesar/ai-worktrees/hefesto-calidad-sinmuni/.env): Failed to open stream: No such file or directory
    at vendor/vlucas/phpdotenv/src/Store/File/Reader.php:73 … tests/TestCase.php:11

El worktree no tiene el archivo de entorno; Pest 4 cuenta cada caso con ese warning como "warning", no como
"passed", así que `grep "Tests: +4 passed"` nunca casa. No es un falso positivo del patrón: es el mismo aviso
que r5 anotó para el caso lento (Diagnóstico del plan), y el plan no lo trasladó al conteo de 1a.

Estado:
- Tarea 0: los dos comandos exit 0.
- 1a: comando 1 (rojo) exit≠0 OK; comando 2 ("5 failed", sin "passed") exit 0; comando 3 exit 1 (este bloqueo).
- Inserción de los casos nuevos hecha en `tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php`
  (sin commit; difiere de la copia de aceptación solo en `:28`). CHANGELOG sin tocar. 1b no iniciada.

Opciones para el arquitecto (resellar):
- crear el archivo de entorno desde `.env.example` (ignorado por git) antes de 1a y repetir el mismo comando
  (su bloque rojo solo se limpia repitiendo exactamente la misma cadena en verde), o
- cambiar el grep a `Tests: +4 (passed|warnings)` sin `failed`, o comprobar el código de salida de pest.
- Revisar también los demás comandos que lean el conteo de `Tests:`.
