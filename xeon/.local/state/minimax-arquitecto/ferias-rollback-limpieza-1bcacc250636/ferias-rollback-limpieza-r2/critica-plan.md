## Crítica del plan r2: no encuentro objeciones bloqueantes

Comparé el plan con el código del worktree (HEAD `1d94bd8`) y con `rojo-esperado.py`.

**Lo que confirmé**

1. **Las líneas que cita el plan son correctas.**
   - `desplegar.yml:369`: es el `up` de `volver_atras`.
   - `:368`: el `export APP_IMAGE` que la acompaña.
   - `:500`: el `up` del despliegue normal, que el plan no toca.
   - `limpieza-ghcr.yml`: `:22-24` son el `schedule`, `:62-63` el comentario y la expresión de `SIMULAR`, y `:69`, `:73` y `:124` son las de `ACCEPT`, el listado y el borrado.
2. **El doble de `docker` funciona como dice el plan** (`tests/Feature/DespliegueVuelveAtrasTest.php:73-84`).
   - La línea nueva va después del `echo` a la bitácora, así que la llamada queda anotada.
   - `$*` empieza por `compose --env-file … up -d`, así que la condición `*" up -d"*` y el regex `compose .* up -d .*--pull missing` calzan.
   - El `up -d --wait db redis` (`:451`) corre con la imagen nueva, así que el doble no lo hace fallar.
   - Sobre la base, la vuelta atrás falla, el `curl` falso sale 7 doce veces y aparece «TAMPOCO responde». Después del cambio aparece `::warning::El sitio volvió a … y responde.` (`:375`). El caso nuevo está bien en rojo y en verde.
3. **No rompe la prueba del despliegue normal.** `WorkflowDeDespliegueTest.php:116` busca `"\n$COMPOSE up -d --wait --wait-timeout 240\n"`, que es la línea sin sangría del despliegue (`:500`). La de la vuelta atrás tiene sangría, así que el `--pull missing` no la afecta.
4. **El guion de limpieza recorre bien los casos con el `gh` y el `curl` falsos.**
   - La consulta del tipo es `api users/X`, sin barra inicial, y la primera rama del `case` la toma. El listado con `--paginate /users/...` no calza con esa rama.
   - Con los datos falsos, la versión 101 se conserva y la 202 se borra: tiene más de 2 días frente al `date` real, sin etiqueta y no es hija. `.manifests // []` devuelve `[]`.
   - Los casos 1 a 5 fallan sobre la base por el motivo que exige `MOTIVOS`, y el caso 2 (dueño usuario) pasa.
   - El caso 6 falla con un diff de `toBe` que muestra `'schedule,workflow_dispatch'`, así que contiene «schedule».
   - Ningún texto de fallo trae `Error:` con mayúscula, porque `::error::` va en minúscula. Son 6 casos, los que exige el script.
5. **Los `grep` de la verificación no chocan con el texto nuevo.** Los comentarios nuevos dicen «/orgs o /users.» y «pull missing», sin `/users/` ni `--pull missing`.
6. **`tests/Unit` no usa el TestCase de Laravel** (`tests/Pest.php:21-23`). Por eso hay que usar `dirname(__DIR__, 2)` y no `base_path()`.
7. **Ningún otro test lee `limpieza-ghcr.yml` y exija `schedule` o `/users/`.** El único que lo lee es `HigieneDeWorkflowsTest`, que está en la verificación.
8. **Seguridad:** no veo riesgos de inyección, IDOR, SSRF ni secretos. `OWNER` sale de `GITHUB_REPOSITORY_OWNER`, que da GitHub, y no de una entrada del usuario.

**Una observación menor, que no bloquea**

- El plan pide los dobles `gh` y `curl` del test de limpieza «en bash» pero no dice que se marquen como ejecutables (`chmod 0755`). La prueba existente sí lo hace (`DespliegueVuelveAtrasTest.php:90-92`).
  - Si el constructor lo olvida, el `PATH` resuelve al `gh` y al `curl` reales del host, que contactarían GitHub con `GH_TOKEN=token-falso`. Los tests fallarían de forma visible (no pasarían en falso) y sin daño, porque el token es falso.
  - Si se quiere cerrar: después de escribir los dobles, `chmod("$bin/gh", 0755); chmod("$bin/curl", 0755);`.

CRITICA: SIN_OBJECIONES
