Revisé el plan, el diff, el commit y `verificacion.txt` contra el código real. Las tres tareas están hechas:

- **Tarea 1:** `cd.yml:183-199` arma `IMAGEN` en minúsculas en un paso propio, antes de que `metadata-action` la use. El compose apunta a `graneros-municipalidad`. `muni-php-runtime` y las URLs de composer quedan como estaban. `limpieza-ghcr.yml` elige `/orgs` o `/users` según el tipo de dueño y falla con `::error::` si no logra consultarlo.
- **Tarea 2:** el único job de despliegue (`cd.yml:220`) solo imprime los pasos. No corre en el runner del VPS, no usa `RUTA_DESPLIEGUE` y no hace `docker compose up`, así que no corresponde agregarle `environment: produccion`. El test lo comprueba con `assertSame([], …)` y no se salta.
- **Tarea 3:** el fragmento de Dependabot salió de los cinco `runs-on`. Los `if:` con `!= 'dependabot[bot]'` siguen intactos.
- **Evidencia:** está la corrida `--rojo` de la tarea 1 (salida 1) y después la verde. YAML, lint de workflows y los dos escáneres dan salida 0. En el PR #186 los cuatro checks pasan y el `head` coincide con HEAD (`a1c58c8`).
- **Seguridad:** el test ejecuta bash, pero sin shell intermedia, con `env -i`, `set -f` y un regex que solo deja pasar expansiones de variables. No encontré inyección ni secretos.

Quedan tres cosas por corregir:

1. `tests/Unit/ImagenOrganizacionTest.php:26-28`: el docblock dice «El repositorio corre PHPUnit 13 (no Pest)». Es falso: `composer.json:51,53` declara `pestphp/pest ^4.7` y `phpunit/phpunit ^12.0`, y el plan pedía el test «(Pest)». Hay que borrar ese párrafo del docblock. Lo ideal es pasar el archivo a la sintaxis Pest del repo (`it()`/`expect()`, como `tests/Unit/LimpiezaGhcrTest.php`). Si se deja como clase, hay que poner en su lugar algo cierto: «Clase PHPUnit ejecutada por Pest 4», sin la versión inventada.
2. `.github/workflows/cd.yml:3-4`: el comentario sigue diciendo que la imagen se publica «bajo el dueño del repo (muni-graneros)». El plan lista esa zona como ocurrencia, y el comentario ahora es falso. Debe quedar «bajo la organización dueña del repo (ghcr.io/graneros-municipalidad)».
3. `tests/Unit/LimpiezaGhcrTest.php:157`: el `gh` falso responde `Organization` aunque el dueño del entorno es `muni-graneros` (línea 197), y nunca revisa a qué ruta llaman el listado y el borrado. Hoy el cambio a `/$PREFIJO/` solo lo vigila un regex en el test nuevo. Hay que hacer dos cosas:
   - Que el falso registre los argumentos de cada `gh api` (por ejemplo en un `$FAKE_LLAMADAS`) y que un caso exija que el listado y el borrado vayan a `/orgs/muni-graneros/packages/` cuando el tipo es `Organization`.
   - Agregar otro caso donde el falso falle en `--jq .type`. Ahí el script tiene que salir con código distinto de 0, mostrar `::error::` en la salida y no dejar ningún borrado anotado.

VEREDICTO: CAMBIOS
