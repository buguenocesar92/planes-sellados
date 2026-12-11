# Bloqueo — Tarea 1, paso «Rojo»

El plan fija como entorno de verificación `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`. Con ese entorno
los 4 tests de `tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php` fallan **antes de ejecutar su cuerpo**,
en el `RefreshDatabase`, no por el motivo esperado (solo «tres lecturas seguidas…»):

    SQLSTATE[HY000]: General error: 1 no such function: REGEXP_REPLACE
    (SQL: create table "personas" (... "telefono_norm" varchar as (NULLIF(REGEXP_REPLACE(telefono,'[^0-9]',''),'')) stored ...))
    en database/migrations/2026_08_18_120000_create_personas_table.php:58
    Tests: 4 failed (0 assertions)

Las migraciones del repo usan columnas generadas con `REGEXP_REPLACE` (MariaDB), que SQLite no tiene: la suite
Feature no puede correr en SQLite en memoria. El plan lo anticipaba («si el rojo sale distinto de lo descrito,
va a bloqueo.md y no se sigue»).

Alternativas descartadas por estar fuera de lo que el plan permite:
- MariaDB aislada: el plan prohíbe docker; no hay `mariadbd`/`mysqld` en el host; el único puerto de BD en
  escucha (127.0.0.1:3308) es de otro proyecto y no tengo sus credenciales.
- Registrar `REGEXP_REPLACE` en SQLite o tocar migraciones/`tests/TestCase.php`: cambia infraestructura fuera de alcance.

Estado: solo existe el test de la Tarea 1 sin commitear (`tests/Feature/Rendimiento/UltimoUsoDelTokenTest.php`,
copiado literal del plan). No se implementó nada. La marca `--rojo` quedó en `verificacion.txt` con la salida real.

Se necesita de César/arquitecto: un entorno de BD válido (MariaDB aislada permitida, o autorizar docker para
`## Docker permitido`) y reemplazar el prefijo `DB_CONNECTION=sqlite …` de los comandos del plan.
