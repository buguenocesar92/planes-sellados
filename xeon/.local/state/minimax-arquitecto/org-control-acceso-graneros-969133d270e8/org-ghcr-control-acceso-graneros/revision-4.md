No hay ítems pendientes de la revisión 3, que había aprobado sin observaciones. Revisé el diff completo desde `1df6e93` contra el plan y no encontré incumplimientos.

**Tarea 1 (nombre de imagen en minúsculas y referencias a la organización): cumple.**
- Se quitó `IMAGEN` del `env:` del workflow y del `env:` del job `desplegar`.
- `construir` y `desplegar` definen ahora `IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}` antes de cualquier uso.
- En `construir`, ese paso va justo después de «Exigir CI verde» (`imagen.yml:72-89`), que sigue siendo el primero, como pide `DespliegueEsperaAlCiTest`.
- `docker-compose.prod.yml:26,89` apunta ahora a `graneros-municipalidad`.
- `limpieza-ghcr.yml:58-79`:
  - `OWNER` va en minúsculas.
  - Elige `/orgs` o `/users` según `.type`.
  - Falla con `::error::` y `exit 1` si no puede consultar el tipo, o si llega un tipo inesperado.
  - El listado y el borrado usan el mismo `$PREFIJO`.
- No se tocaron `muni-php-runtime` ni las URLs de composer.

**Tarea 2 (`environment: produccion`): cumple.**
- `desplegar` corre en el runner `municipal` y `verificar_configuracion` usa `RUTA_DESPLIEGUE`; los dos declaran `environment: produccion`.
- El test siempre hace `assertSame([], …)` y no se salta.
- No se tocaron los jobs de CI, de build ni de limpieza.

**Tarea 3 (Dependabot fuera del Xeon): cumple.**
- Se quitó exactamente el fragmento ` || github.actor == 'dependabot[bot]'` de los 3 `runs-on` de `ci.yml` y del de `secretos.yml`.
- Las condiciones `!= 'dependabot[bot]'` del `if:` de `construir` siguen intactas.

**Tests.** `tests/Unit/ImagenOrganizacionTest.php` solo lee archivos, salvo una expansión con bash local. Esa expansión va por `Process` con un arreglo de argumentos, `env -i`, `set -f` y una lista blanca que excluye comillas, paréntesis, `;` y `|`. Los valores salen de archivos del repo, no de entrada del usuario, así que no hay vector de inyección. Los casos prueban comportamiento real: la definición va antes del primer uso, la expansión sale en minúsculas y la excepción de la imagen base compara el nombre exacto (`muni-php-runtime-malicioso` no pasa).

**Evidencia (`verificacion.txt`).** Coincide con el diff:
- Los rojos fallan antes del cambio y los verdes pasan después.
- El hallazgo ALTO de `red-team-fuzzer` sobre `exec` se corrigió en `4c10d6a`; la pasada siguiente sale limpia.
- `gh pr checks 191` termina con todo en pass, y `evidencia-pr.sh` confirma que el head del PR es igual a HEAD (`28b5e64`).
- `lint-workflows` sale con rc=1 por dos cosas que ya existían fuera del diff: la etiqueta `municipal` de actionlint y el aviso SC2016 en `imagen.yml:517`. Son intencionales.

**Seguridad.** Sin secretos, SSRF ni IDOR, y sin cambios fuera de alcance.

Tres observaciones que no bloquean:
- El docblock del test dice «El repositorio corre PHPUnit 13 (no Pest)», pero existe `tests/Pest.php` y Pest ejecuta la clase igual; es un comentario inexacto, no un fallo.
- Con `environment: produccion` en `verificar_configuracion` y también en `desplegar`, César tendrá que aprobar dos veces cada despliegue. Lo exige el criterio del plan (`RUTA_DESPLIEGUE`), pero conviene que lo sepa.
- El job `limpiar` recién se va a probar en su corrida semanal o en un `workflow_dispatch` en modo simulación: el CI del PR no lo ejecuta.

VEREDICTO: APROBADO
