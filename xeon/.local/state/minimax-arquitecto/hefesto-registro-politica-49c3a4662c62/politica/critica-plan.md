No encontré objeciones que bloqueen el plan. Revisé su contenido contra el repo, el checker canónico, `verificar.sh`, `ci-github.sh` y el hook pre-commit.

**Lo que comprobé y está bien:**
- El bloque «Antes» corresponde exactamente a `.github/workflows/ci.yml:8-17`. El checker canónico explica los 3 FALLO del diagnóstico: el SHA en `:30-36`, el timeout en `:74-91` y la concurrencia con `pull_request` en `:129-134`.
- Con `cancel-in-progress: ${{ github.event_name == 'pull_request' }}` el checker da por buena la concurrencia, gracias a `es_expresion_pr` en `:108-112`. Los dos `timeout-minutes` (5 y 20) caben en el rango `1..60` de `:89`.
- `desplegar.yml` ya cumple: concurrencia en `:36-38`, permisos en `:40-41` y `timeout-minutes: 20` en `:49`. Además, `tests/isla/30_workflow_desplegar.bats` solo lee `desplegar.yml`, así que tocar `ci.yml` no lo rompe.
- El test 2 le pasa `"$RAIZ"` al checker y la lectura `root="${1:-…}"` de `:5` lo acepta. Así el test no depende de git. El job de CI lo llama sin argumentos y ahí `git rev-parse` funciona dentro del checkout.
- El `awk` del test 3 funciona con la sangría del bloque «Después»: el job a 2 espacios, `name` a 4 y el `run` del paso a 8. Las líneas de 4 espacios no cierran el bloque por error.
- `tests/correr.sh:48` corre `bats "$RAIZ/tests"`, así que el test nuevo entra en la CI. Como no hace `load helpers`, no depende de Postgres.
- La semántica de `--rojo` coincide con `verificar.sh:181-185`: el comando del plan sale 1 cuando fallan los tres tests, y entonces `verificar.sh` da el rojo por válido (sale 0). Si `bats` no está instalado, el rojo no cuenta.
- `/.superpowers/` está excluido en `.git/info/exclude:9`, así que el criterio final 8 (`git status --porcelain` vacío) se puede cumplir. El hook pre-commit solo bloquea HEAD separado, las ramas protegidas y los archivos con secretos: no levanta Docker.
- `ci-github.sh` acepta `--repo` e `--intervalo` (`:18-45`), compara el dueño sin distinguir mayúsculas (`:80-82`) y toma el SHA del HEAD del worktree.
- El paso 1.3a no instala el checker si su sha256 no coincide.

**Mejoras opcionales (no bloquean):**
1. **SHA de `actions/checkout` sin comprobar en local.** No pude validar `3d3c42e5…`; el plan se apoya en una consulta a `gh api` que no ve el constructor. El checker acepta cualquier cadena de 40 caracteres hexadecimales, así que un error al copiar el SHA pasa todas las pruebas locales y solo falla en la CI remota. Corrección: añadir en la verificación final, la que corre el arquitecto, este comando: `test "$(gh api repos/actions/checkout/commits/v7.0.1 --jq .sha)" = 3d3c42e5aac5ba805825da76410c181273ba90b1 && test "$(grep -c 'actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1' .github/workflows/ci.yml)" -eq 2`.
2. **Endurecimiento del job `pruebas`.** Su paso «Clonar el registro» deja el token guardado por defecto (`persist-credentials` en true), aunque el job no hace push. Corrección: añadir `with: persist-credentials: false` a ese paso, igual que en el job `politica`. Encaja en el alcance, porque es el mismo archivo.
3. **Test 3.** El test no detectaría un `if:` que desactive el job `politica`. Corrección: añadir al `awk` la condición `j&&/^    if:/{f=1}` y exigir `!f` en el `END`.

CRITICA: SIN_OBJECIONES
