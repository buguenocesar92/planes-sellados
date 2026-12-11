Revisé el diff contra las tres tareas del plan sellado. No pude correr un barrido de texto completo de los `docker-compose*.yml`, porque esta sesión no tiene shell y el subagente tampoco tenía. Para eso me apoyo en la verificación de la tarea 1, que primero falló con `--rojo` (exit=1) y después pasó (exit=0), y en que la suite de Pest pasó en el CI del PR, incluido el caso 3 del test nuevo.

**Tarea 1 — nombre de imagen en minúsculas: cumple.**
- En `.github/workflows/desplegar.yml` se quitó `IMAGEN` del `env:` del workflow y del `env:` del job `desplegar`.
- Cada job que usa la imagen (`construir` y `desplegar`) tiene el paso `echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"` antes de cualquier uso: en `construir` va después del checkout y antes de `docker/build-push-action`, y en `desplegar` es el primer paso.
- `limpieza-ghcr.yml` pregunta el tipo del dueño con `gh api users/$OWNER --jq .type`. Si es `Organization` usa `/orgs`, si es `User` usa `/users`, y si no logra saberlo falla con `::error::` y `exit 1`. El prefijo se aplica tanto al listado como al borrado.
- `tests/Unit/ImagenOrganizacionTest.php` cubre los cuatro criterios del plan, y además verifica que `IMAGEN` no quede en ningún `env:` del workflow ni de los jobs. `LimpiezaGhcrTest` ejecuta el script real con un `gh` falso para los dos tipos de dueño, así que prueba el comportamiento y no solo el texto.
- Los cambios en `VersionDeFrankenphpTest` son necesarios. Esa comprobación de FrankenPHP solo entendía las expresiones `${{ github.repository }}`; sin el cambio no sabría qué imagen se despliega y fallaría. Se agregó un caso que confirma que sigue detectando una versión vieja declarada vía `$GITHUB_ENV`.

**Tarea 2 — `environment: produccion`: cumple.**
- Los dos jobs que instalan en el VPS, `desplegar` (`desplegar.yml:222`) y `publicar` (`publicar-apk.yml:46`), ya lo declaraban.
- El test los detecta porque ambos usan `RUTA_DESPLIEGUE`. Su runner tiene la etiqueta `despliegue`, no `municipal`, así que sin esa variable el test no los vería. No se agregó environment a jobs de CI ni de limpieza.

**Tarea 3 — Dependabot fuera del Xeon: cumple.**
- Se quitó exactamente ` || github.actor == 'dependabot[bot]'` de los 4 `runs-on`: 3 en `ci.yml` y 1 en `secretos.yml`.
- Las condiciones `!= 'dependabot[bot]'` de `desplegar.yml:58` no se tocaron.
- La verificación falló primero con `--rojo` y después pasó.

**Verificación final: cumple.**
- El YAML es válido y `php -l` pasa.
- `lint-workflows` falló dos veces (exit=1) por las etiquetas `despliegue` en `desplegar.yml:192` y `publicar-apk.yml:44`. Esas líneas no están en el diff, y las dos corridas posteriores muestran `base=2 head=2 nuevos=0` con exit=0, así que el cambio no agrega nada nuevo.
- `red-team-fuzzer` y `universal-pattern-detector` no reportan hallazgos.
- En el PR #148, `gh pr checks` terminó con los 4 checks en pass, y `evidencia-pr.sh` confirma que el head del PR es `e3fe9db`, igual a HEAD.

**Seguridad y alcance:** no encontré inyección, secretos en el código ni cambios en la lógica de despliegue, rollback o migraciones. `muni-php-runtime` y las URLs de composer quedaron intactas. El cambio en `README-despliegue.md` solo actualiza los nombres de imagen.

**Una observación que no bloquea, fuera del alcance del plan:** `publicar-apk.yml:64` sigue fijando `REPO_ORIGEN: muni-graneros/seguridad-graneros`. Si ese repo también pasó a la organización, la comprobación de `publicar-apk.yml:132-135` rechazaría las URLs de los adjuntos, porque la API las devolvería con el dueño nuevo. Conviene un plan aparte cuando se traspase `seguridad-graneros`.

VEREDICTO: APROBADO
