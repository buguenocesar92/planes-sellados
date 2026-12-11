## Revisión ronda 2: ca-ci-sin-xeon

Comparé el diff completo desde `1a9a300` con el plan sellado y los archivos actuales. La ronda 1 no dejó ítems pendientes, así que no hay nada marcado como [REPETIDO].

**Criterios del plan:**
- **Cambio 1:** las 7 líneas `runs-on` con `RUNNER_CI`/Xeon pasaron a `runs-on: ubuntu-latest` con la misma sangría. Son las de `ci.yml` (tests, seguridad, e2e), `imagen.yml` (construir y verificar_configuracion), `limpieza-ghcr.yml` (limpiar) y `secretos.yml` (secretos).
- **Cambio 2:** no había ningún input `runner`, como ya mostraba el diagnóstico. No había nada que quitar.
- **Cambio 3:** los dos bloques de comentario de `ci.yml` e `imagen.yml` quedaron reemplazados por la línea exacta del plan, sin rastros de «Xeon» en `.github/`.
- **Cambio 4:** en `imagen.yml` no hay pasos condicionados por `runner.labels` ni por `RUNNER_CI`. Las menciones de `vars.*` que quedan son `RUTA_DESPLIEGUE` y `URL_SALUD`, que no dependen del runner.
- **Cambio 5:** `imagen.yml:desplegar` sigue intacto (`imagen.yml:288`, `[self-hosted, municipal]`), con sus pasos sin cambios.
- **Cambio 6:** el diff solo toca `.github/workflows/*`, `tests/Unit/CiSinXeonTest.php` (nuevo) y `tests/Unit/ImagenCorreEnElXeonTest.php` (borrado, como pide el plan).

**Test:** `tests/Unit/CiSinXeonTest.php` es idéntico, carácter por carácter, al contenido exigido en el plan. Las dos reglas que impone no se pueden cumplir sin el cambio:
- ningún workflow menciona `RUNNER_CI` ni Xeon;
- todo job corre en `ubuntu-latest`, y el único runner propio permitido es el despliegue.

**Evidencia en `verificacion.txt`:** concuerda con el diff.
- El rojo inicial da `exit=1` y lista los 7 jobs del diagnóstico.
- La verificación de la tarea 1 y la final dan `exit=0`.
- Los escáneres no reportan hallazgos.
- El arnés de Pest muestra verde en el estado actual y rojo sobre la base.
- La batería final está duplicada al final del archivo. Es solo un reintento y no indica ningún problema.

**Commit `75823e2`:** el mensaje está en español, explica el porqué y no atribuye nada a la IA.

**Seguridad:** el cambio no añade secretos, entradas controladas por el usuario, inyección ni SSRF. Pasar a `ubuntu-latest` deja de mandar los PR de forks y de dependabot a un runner propio, así que la superficie de ataque se reduce.

VEREDICTO: APROBADO
