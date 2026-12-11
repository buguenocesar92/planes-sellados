# Bloqueo: Tareas 2 y 3 (tests Feature) no se pueden verificar con el comando del plan

El plan manda correr los tests Feature con `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`.
Con ese prefijo **cualquier** test con `RefreshDatabase` falla antes de ejecutarse: la migración
`database/migrations/2026_08_18_120000_create_personas_table.php:88-89` usa `REGEXP_REPLACE` en una
columna generada y SQLite responde `no such function: REGEXP_REPLACE`. Lo reproduje también con el
test existente `tests/Feature/WidgetActividadTest.php` (mismo error), así que no depende de los tests nuevos.

Alternativas descartadas: MariaDB por Docker (prohibido: el plan no trae `## Docker permitido`);
no hay `mariadbd` local instalado. Los `mariadbd` que corren en el host son de otros stacks.

Se hizo el rojo de la Tarea 2 (archivo inexistente) y se escribió el test tal cual el plan, pero no se
pudo llegar al verde, ni al «romper `revoke()` y verlo caer»; el archivo se retiró del árbol para no
dejar un test sin verificar en el worktree compartido. Tareas 2 y 3 quedan pendientes: necesitan una
MariaDB aislada (ver la nota de memoria `feature-suite-necesita-mariadb-aislada`) o permitir Docker en el plan.
La Tarea 1 está hecha y commiteada (0e11f15). Se continúa con la Tarea 4, que no usa base de datos.
