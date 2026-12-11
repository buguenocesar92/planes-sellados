La revisión de la ronda 6 está terminada y no encontré nada que bloquee. Contrasté todo el diff desde la base con el plan sellado, `verificacion.txt` y la revisión 5. No ejecuté comandos.

**Tarea 1 (workflow de CI):**
- `.github/workflows/ci.yml` cumple todo lo que pide el plan:
  - Eventos sobre `main` y `permissions: contents: read`.
  - Un `runs-on` con `&&` literal que solo envía al Xeon los pull requests del propio repo; los forks caen en `ubuntu-latest`.
  - Checkout fijado a `3d3c42e…`, con `.venv`, pytest, `bash -n` y `docker build`.
  - Sin `secrets.` ni `pull_request_target`, y sin `${{ }}` dentro de los pasos `run:`.
- `requirements-dev.txt:3` añade `PyYAML==6.0.2`.
- `tests/test_cicd.py:218-242` es una copia literal del test del plan. En el registro falla primero por falta de `yaml` y después pasa.

**Tarea 2 (CD y sus pruebas):**
- `scripts/cd-desplegar.sh` coincide con los tres fragmentos del plan: la consulta con `gh auth token`, el `sleep` solo si quedan intentos y el `docker compose` con `--project-directory`.
- La fixture (`tests/test_cicd.py:21-64`) ya no fija `CD_REPO`, así que se prueba el valor por defecto. Tiene stubs configurables para `fetch`, la autenticación de `gh`, la consulta a la API y `sleep`, y todos usan `>>` real. El token de prueba se genera con `uuid`.
- La comprobación de que el token no se filtra sirve de verdad: el token solo viaja en la variable de entorno `GH_TOKEN`, nunca como argumento, y el test lo busca en el log, en stdout y en stderr.
- Están los tests nuevos de fallo de `fetch`, fallo de `gh` (dos casos) y que no se duerme tras el último intento. `test_despliega_si_ci_verde` ahora comprueba también `fetch` y `compose`.
- Las unidades systemd no cambiaron.
- Las cuentas cuadran: 21 tests pasan antes de la Tarea 3 y 22 en `tests/test_cicd.py` al final (1 pasado y 21 deseleccionados). La suite completa pasa de 95 a 100, justo los 5 tests nuevos. `shellcheck` termina con código 0.

**Tarea 3 (README):**
- `README.md:65-71` coincide palabra por palabra con el bloque del plan: 6 líneas de contenido y ninguna otra sección tocada.
- El test falló antes del cambio y pasó después.

**Seguridad y alcance:** no hay cambios en `app/`, `docker-compose.yml`, `Dockerfile`, `scripts/generar-env.sh` ni en credenciales. No hay secretos en el código. Los avisos llevan solo el estado y el SHA corto. No hay inyección ni SSRF: el servidor solo conecta a URLs fijadas en su configuración.

Las tres observaciones de la revisión 5 siguen resueltas.

Hay dos detalles menores que no justifican pedir cambios:
- `bash -n scripts/cd-desplegar.sh` no se registró como comando suelto en la verificación final. Igual queda cubierto, porque `test_script_ejecutable_y_sintaxis` lo ejecuta dentro de la suite, y esa suite pasó.
- Los dos escáneres finales sin `--base` solo miraron el diff contra `ce2000c` (el último commit). Las corridas anteriores con `--base 88e037b`, sobre el diff completo, ya habían dado 0 hallazgos.

VEREDICTO: APROBADO
