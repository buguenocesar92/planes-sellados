Revisé el diff, el log, el estado del árbol y `verificacion.txt` contra el plan. No hay correcciones que pedir.

**Tarea 1 (traer `e8dc60a` con cherry-pick):**
- El commit `3b0c1f1` trae la línea `(cherry picked from commit e8dc60a…)`.
- Toca solo `docker-compose.prod.yml` y `tests/Unit/ImagenOrganizacionTest.php`. Las líneas 15 y 44 del compose pasan a `ghcr.io/graneros-municipalidad/credenciales-graneros:latest`.
- No hay cambios en `.github/`.
- Los seis casos `it(...)` están presentes.
- `verificacion.txt` trae los dos rojos (el comando interno sale 1) y los dos verdes. El verde del patch-id se registró antes de la Tarea 2, como pedía el plan.

**Tarea 2 (el test localiza los archivos desde la raíz):**
- El diff muestra los tres cambios exactos:
  - `dirname(__DIR__, 2).'/'.$patron` en `imagenOrgArchivos()`, en `tests/Unit/ImagenOrganizacionTest.php:16`.
  - `dirname(__DIR__, 2).'/.github/workflows/*.yml'` en `imagenOrgJobs()`, en `tests/Unit/ImagenOrganizacionTest.php:27`.
  - La guardia `expect(imagenOrgArchivos('docker-compose*.yml'))->not->toBeEmpty();`, insertada justo después de la unión en `tests/Unit/ImagenOrganizacionTest.php:69`.
- Es el mismo patrón que `tests/Unit/CiSinXeonTest.php:14`.
- El commit `be56006` tiene el mensaje y el cuerpo literales del plan: un archivo, 3 líneas agregadas y 2 quitadas.
- El rojo y el verde del SHA-256 quedan registrados. El hash no lo recalculé (no corrí comandos), pero el contenido del diff coincide línea a línea con la especificación.

**Tarea final:**
- Los pasos 0 a 5 salen todos con exit 0: PyYAML, la carga YAML con cargador tolerante, `lint-workflows`, `php -l`, `red-team-fuzzer` y `universal-pattern-detector`.
- Las comprobaciones posteriores (push, PR, `ci-github.sh`, revisar el log de Pest y el cuerpo del PR) le corresponden al arquitecto, no al constructor.

**Seguridad y alcance:**
- Sin secretos en el diff. No hay superficie de inyección, IDOR ni SSRF: el test solo lee archivos locales.
- No hay cambios fuera de alcance ni archivos sin rastrear.
- La rama vieja no aparece tocada.

**Qué falta, y es del arquitecto:**
- Que los tests todavía no corrieron en CI (Pest y PHPStan van en GitHub, no en local).
- Que el merge a main queda frenado hasta confirmar que la imagen nueva existe en ghcr y que el VPS la puede bajar.

VEREDICTO: APROBADO
