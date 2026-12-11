Reviso la ronda 3 contra el plan y contra los tres ítems de la revisión 2.

**Cómo quedaron los ítems de la revisión 2**

1. **`tests/Unit/CiSinXeonTest.php` está en PHPUnit y no en Pest.** Retiro el ítem: era un error del plan, no de la implementación.
   - `composer.json` no instala Pest. Solo tiene `phpunit/phpunit ^13.4.8` y `symfony/yaml`; `pestphp/pest-plugin` aparece únicamente en `allow-plugins`.
   - Con el contenido Pest que pedía el plan (`it(...)`, `expect(...)`), la suite fallaría al cargar el archivo porque esas funciones no existen.
   - `CLAUDE.md` del repo exige PHPUnit con métodos `test_…` en español.
   - La versión PHPUnit (`tests/Unit/CiSinXeonTest.php:40-67`) comprueba lo mismo que pedía el plan: las dos reglas, con el mismo glob, la misma regex `RUNNER_CI|xeon` sin distinguir mayúsculas, la misma excepción para jobs con `uses` y la misma lista esperada `['imagen.yml:desplegar']`.

2. **`.github/workflows/imagen.yml:47-48` tiene un comentario de dos líneas en vez de la línea fija del plan.** Lo acepto, aunque no sea literal.
   - El texto actual dice que `construir` corre en `ubuntu-latest` y que `desplegar` es la excepción en el runner del VPS municipal.
   - La línea fija del plan («los jobs de prueba y de construcción corren en runners hospedados por GitHub») sería incompleta en este archivo, porque aquí convive `desplegar`, que corre en el runner propio.
   - El cambio lo hizo el commit `b7eaa35`, firmado con la identidad de César, y su mensaje explica la intención. No menciona el Xeon ni `RUNNER_CI`, así que cumple el criterio que importa: el comprobador da `menciones=0`.

3. **`composer.lock` modificado.** Retiro el ítem: el cambio no viene de esta tarea.
   - Llega de `5e6a14a`/`858c0d8` (PR #209, ya fusionada en `develop`, que sube Laravel a 13.46, Guzzle y Carbon por avisos de seguridad), traída con el merge `6ea5d92`.
   - Aparece solo porque `diff.patch` se calcula desde `d3cb3ab`, un `develop` anterior a esa fusión. Contra `develop` actual, la PR no lo incluye.
   - Los escáneres finales se volvieron a correr contra `858c0d8` y analizaron 5 archivos, que son los de esta tarea.

**Revisión contra el plan**

- **`runs-on`:** las 6 líneas que elegían el Xeon (`ci.yml` pruebas/seguridad/scripts, `imagen.yml:construir`, `limpieza-ghcr.yml:limpiar`, `secretos.yml:secretos`) pasaron a `runs-on: ubuntu-latest`. `imagen.yml:desplegar` (`[self-hosted, municipal]`) quedó intacto.
- **Input `runner` de `workflow_dispatch`:** no existía, así que no había nada que quitar.
- **Comentarios:** el bloque de `ci.yml:36-42` quedó en la línea exacta del plan. Los de `:32`, `:222` y `:230-232` se reescribieron sin el Xeon, y el paso «Instalar shellcheck y bats» se conservó tal cual.
- **Tests existentes:** siguen intactos y coherentes con el cambio (`DespliegueTrasCiTest.php:104-110`, `ImagenOrganizacionTest.php:659-678`).
- **Evidencia de `verificacion.txt`:**
  - El rojo da `exit=1` con 21 menciones.
  - La tarea 1 da `SIN_XEON_OK` y `exit=0`, incluida la pasada de actionlint por los workflows y la comprobación de que no hay cambios fuera de alcance.
  - En la verificación final, los escáneres dan 0 ALTO y 0 MEDIO.
  - Todo esto concuerda con el diff.
- **Seguridad:** no hay inyección, IDOR, SSRF ni secretos. El cambio solo reduce superficie: ningún PR, ni de forks ni de Dependabot, puede ir a un runner autoalojado.

**Observación sin bloqueo:** en `.github/workflows/ci.yml:49-50` dice «que `ubuntu-latest` ya traen»; el plan sugería «ya trae». Es una errata de concordancia en un comentario y no hace falta otra ronda por ella.

VEREDICTO: APROBADO
