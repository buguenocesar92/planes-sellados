# Bloqueo — Tarea 1 (import-fixture-veterinaria)

La verificación final `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador` sale con
10 fallos, y el plan no lo prevé.

Causa: al mudar los 25 archivos a `tests/Generador/fixtures/modulos/veterinaria/`, Pest recolecta los tests que el
módulo emitió (`.../veterinaria/tests/Feature/Modulos/Veterinaria/{ModuloTest,MigracionesTest}.php`, 10 casos), porque
la ruta pasa a estar bajo `tests/Generador`. Antes, en `presets/modulos/`, nadie los recolectaba. Esos tests migran
`personas`, cuya migración usa `REGEXP_REPLACE` en una columna generada: SQLite no tiene esa función
(`no such function: REGEXP_REPLACE`). Necesitan MariaDB, y el plan prohíbe otro motor, contenedores o bases externas.

Lo verde: los 4 archivos de la verificación «Verde» del plan (exit 0), PHPStan (`[OK] No errors`), Pint (passed) y el
rojo registrado.

Probé `<exclude>tests/Generador/fixtures</exclude>` en el testsuite «Generador» de `phpunit.xml`. No sirve para el
comando del plan: al pasar `tests/Generador` por línea de comandos, Pest escanea el directorio y se salta el
testsuite. Lo revertí (`phpunit.xml` está fuera de alcance).

Opciones para el arquitecto (ninguna es del plan):
1. El comando final pasa a `--testsuite=Generador` y se añade el `<exclude>` a `phpunit.xml`.
2. Un `pest.php`/`TestCase` que ignore `fixtures/`, o `#[Group]`/skip por motor en esos 2 tests (cambia bytes del fixture: rompe el sha256 y el «100 % renombrado»).
3. Mover el fixture a un directorio que no sea `tests/Generador` (p. ej. `tests/Fixtures/modulos/veterinaria`), lo que altera las rutas del plan.

No hice commit. Árbol: mudanza ya en el índice, 3 tests editados y el test nuevo sin seguimiento, `phpunit.xml` limpio.
Pendientes sin correr: `git grep`, `red-team-fuzzer`, `universal-pattern-detector`. `phpstan.neon` no se tocó:
`paths` no incluye `tests/`, así que la entrada nueva no hace falta (anotado aquí, porque `verificacion.txt` no se edita a mano).
