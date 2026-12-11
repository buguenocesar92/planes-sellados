# Bloqueo — Tarea 1: el comando de verificación del plan no puede correr

## Motivo exacto
El plan manda verificar con `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ... pest tests/Feature/HeadlessTokensPermisoPropioTest.php`.
Con SQLite en memoria `RefreshDatabase` revienta al migrar, antes de ejecutar ningún test:

    SQLSTATE[HY000]: General error: 1 no such function: REGEXP_REPLACE
    database/migrations/2026_08_18_120000_create_personas_table.php:58  (columna generada telefono_norm)

Resultado: `Tests: 6 failed (0 assertions)`, todos por `QueryException`, no por la ausencia del permiso.
Ese rojo no demuestra nada sobre el código y el verde nunca llegará por esa vía.
(Está anexado en `verificacion.txt` como marca `--rojo` de la tarea 1; es un rojo por motivo equivocado.)

## Alternativas descartadas
- MariaDB local: no hay `mariadbd`/`mysqld` en el host.
- Docker (levantar MariaDB aislada, como en la memoria `feature-suite-necesita-mariadb-aislada`): el plan no trae la línea `## Docker permitido`, y la regla de César (2026-12-01) prohíbe Docker al constructor sin ella.
- MariaDB de otras sesiones (puertos 3308, 18764-18766, etc.): son ajenas y no tengo credenciales legítimas.

## Qué se necesita
Una de estas dos, en el plan:
1. Añadir `## Docker permitido` (para levantar una MariaDB aislada y correr los tests con `DB_*` por entorno), o
2. Indicar una base MariaDB de pruebas ya disponible (host/puerto; las credenciales por entorno, no por el plan).
Y cambiar el prefijo `DB_CONNECTION=sqlite ...` de todos los comandos de verificación.

## Estado del trabajo
- Creado y SIN commit: `tests/Feature/HeadlessTokensPermisoPropioTest.php` (el test de aceptación del plan, literal).
- No se tocó código de aplicación, seeder, CHANGELOG ni nada más. Tareas 1-3 sin implementar.

## Reemplazado (2-dic, carril tokens-headless de dev-8c)
Este slug no se construye: lo reemplaza `tokens-headless-r2`, que suma la HeadlessApiTokenPolicy y una crítica real
de Copilot y Opus, y deja el rojo y el verde al CI del PR.
