**Revisión de seg-ghcr-org-r4 (ronda 2): aprobada.** La revisión anterior aprobó sin observaciones, así que no hay nada pendiente de ella.

**Tarea 1**
- **`imagen.yml`:** se quitó `IMAGEN: ghcr.io/${{ github.repository }}` del `env` del workflow y del job `desplegar`. Los jobs `construir` (`.github/workflows/imagen.yml:78-79`) y `desplegar` (`:326-327`) tienen como primer paso `echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY,,}" >> "$GITHUB_ENV"`. Ningún sitio usa `env.IMAGEN` a nivel de job (`if`, `outputs`, `services`), donde todavía no existiría.
- **`limpieza-ghcr.yml`:**
  - consulta `gh api "/users/$OWNER" --jq .type`;
  - si la consulta falla, el job termina con `::error::` y `exit 1`, sin asumir;
  - elige `PREFIJO=orgs` o `PREFIJO=users` según el tipo;
  - usa `/$PREFIJO/$OWNER/packages/...` en las dos llamadas, la de listar y la de borrar.
- **`DespliegueTrasElCiTest`:** la exigencia pasó de «el paso del CI verde es el primero» a «está entre los dos primeros y antes del checkout». El cambio es razonable: lo único que va antes es el paso del nombre, que no toca la red ni el commit.

**Tarea 2**
- Los cuatro valores por defecto de `docker-compose.prod.yml` apuntan a `ghcr.io/graneros-municipalidad/seguridad-graneros:latest`.
- `docs/DESPLIEGUE.md`, `DESPLIEGUE-POST-MAIN.md`, `CI-RUNNERS-XEON.md` y `PENDIENTE.md` quedan actualizados.
- `GH_TOKEN="$(gh auth token --user muni-graneros)"` se conservó, como pide el plan.
- `composer.json` no se tocó, y un test lo resguarda.

**Tests:** `tests/Unit/ImagenEnMinusculasTest.php` cubre todos los criterios del plan:
- lee el YAML con `Yaml::parseFile` y comprueba que el paso que define IMAGEN es el primero de cada job y va antes del primer uso;
- exige que se revisen al menos dos jobs;
- comprueba que ninguna referencia `ghcr.io/` lleve mayúsculas, incluidas las que traen `$NOMBRE`;
- comprueba el `::error::` de la limpieza.

**Evidencia (`verificacion.txt`):** coincide con el plan y cada bloque `inicio` tiene su `fin`.
- El rojo de la Tarea 1 sale con `exit=1`: fallan los 5 tests que dependen del cambio y pasan los 2 que ya se cumplían.
- Los verdes de la Tarea 1, la Tarea 2 y el final salen con `exit=0`: 42 tests pasan.
- `actionlint` sin shellcheck sale con 0, `red-team-fuzzer` reporta 0 ALTO y 0 MEDIO, y los dos `universal-pattern-detector --todo` salen sin hallazgos.
- Los 96 avisos (`file_get_contents(/app/.env)`) son ruido del worktree sin `.env`, no fallos.

**Seguridad y alcance:** no hay inyección, porque `GITHUB_REPOSITORY` lo pone el runner. No aparecen secretos, el token sigue entrando por `env:` y nada sale del alcance del plan.

**Riesgos menores, sin cambios exigidos:**
- `${VAR,,}` necesita bash. Si el runner del VPS ejecutara los pasos con `sh`, el paso fallaría con un error visible, no en silencio.
- Esta sesión no tiene Grep, así que no pude barrer `docs/` en busca de alguna otra referencia `muni-graneros/seguridad-graneros` fuera de los cuatro archivos del diagnóstico.

VEREDICTO: APROBADO
