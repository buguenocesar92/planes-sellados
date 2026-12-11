## Revisión ronda 2: plat-ci-sin-xeon

No encontré nada que corregir. La revisión anterior aprobó sin hallazgos, así que ningún ítem queda pendiente y no hay ítems [REPETIDO].

**Cumplimiento del plan, comprobado contra el diff:**
- **Cambio 1:** las 15 líneas `runs-on` que elegían el Xeon ahora dicen `runs-on: ubuntu-latest` con la misma sangría. Están en `ci.yml` (6), `imagen-escaneo-archivos.yml` (2), `imagen-monitoreo.yml` (3), `imagen-registro-accesos.yml` (2), `limpieza-ghcr.yml` (1) y `secretos.yml` (1). Esto incluye la variante con cláusula de fork de `imagen-monitoreo.yml:51`.
- **Cambio 2:** no había inputs `runner` en `workflow_dispatch`. En `ci.yml:4`, `workflow_dispatch:` no tiene inputs.
- **Cambio 3:** los bloques de comentario que hablaban del Xeon, `RUNNER_CI` y `docs/CI-RUNNERS-XEON.md` quedaron reemplazados por la línea exacta que pide el plan. También se reescribieron los comentarios sueltos de `secretos.yml` y `imagen-monitoreo.yml`.
- **Cambio 4:** en `ci.yml` no queda ningún paso condicionado a `runner.labels` ni a `RUNNER_CI`. Lo leí completo después del cambio.
- **Cambio 5:** los jobs `desplegar` (`[self-hosted, escaneo]` y `[self-hosted, accesos]`) no aparecen en el diff, así que no se tocaron.
- **Cambio 6:** solo cambian `.github/` y `deploy/tests/ci-sin-xeon.bats`. Coincide con `archivos.txt` y con el commit `2ed0be4`.
- **Test de candado:** `deploy/tests/ci-sin-xeon.bats` es idéntico, línea por línea, al contenido exacto del plan. Comprueba el contrato real: ninguna mención al Xeon, todo en `ubuntu-latest` y solo dos runners propios en los archivos correctos.

**`verificacion.txt`, contrastado con el diff:**
- **Rojo:** salida 1. Fallan los casos 1 y 2 y el 3 pasa, que es justo lo que el plan predice sobre la base. Como el rojo se corrió con `&&` en un comando de una sola línea, el comprobador python no llegó a ejecutarse en esa pasada; el plan no exigía otra cosa.
- **Verde de la tarea 1:** salida 0. Pasan los 51 tests bats, el comprobador imprime `SIN_XEON_OK` y `git grep` no devuelve nada.
  - Corrió con `set -e`, así que también pasaron el lint de actionlint y el chequeo de que nada cambió fuera de `.github/` y del test nuevo. Ninguno de los dos imprime nada cuando pasa.
- **Final:** salida 0, y los dos escáneres reportan 0 hallazgos.
- Todo esto es coherente con el diff.

**Seguridad:** no hay secretos ni expresiones nuevas que dependan de entradas externas. Lo único que cambia de verdad es que Dependabot y las PR de la propia organización vuelven a correr en runners efímeros de GitHub. Los permisos y el manejo de `COMPOSER_AUTH` quedan igual.

**Commit:** mensaje en español, explica el porqué y no tiene atribución a IA. No hay push.

VEREDICTO: APROBADO
