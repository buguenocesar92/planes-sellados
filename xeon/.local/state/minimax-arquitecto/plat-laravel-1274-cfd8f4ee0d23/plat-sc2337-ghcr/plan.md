# plat-sc2337-ghcr — grep sin tubería (SC2337) e imagen en minúsculas

Rama `bugfix/laravel-12-74-cve` (PR #143 a develop, sube Laravel a 12.75 por CVE-2026-142610). Base: 7bf7699.

## Diagnóstico

### SC2337 (rompe el job «Shell — shellcheck + bats» del CI)

El CI corre `make shell-lint` (`Makefile:111-116`): `koalaman/shellcheck:stable` sobre todo `*.sh` versionado,
`--shell=bash --severity=warning`. `stable` pasó a v0.12.0 (publicada el 3-dic), que trae SC2337: «In pipefail mode,
the exit code of grep -q/-m/-L is subject to a race. Use a non-pipe input like '< <(cmd)' or '<<<' instead.»

No es solo estilo. Con `pipefail`, en `cmd | grep -q x`, grep sale apenas encuentra `x`. Si `cmd` sigue escribiendo,
recibe SIGPIPE (141) y la tubería entera da «falla» aunque grep encontró `x`: un acierto se lee como fallo. Los 11
guiones tienen `set -o pipefail` (o `-euo pipefail`).

Con shellcheck 0.12.0 en local (`$HOME/.local/opt/shellcheck-0.12.0/shellcheck`, binario oficial de
koalaman/shellcheck v0.12.0, comprobado por el arquitecto), la corrida de `make shell-lint` sobre la base da
exactamente 16 avisos, todos SC2337, y nada más:

| # | Archivo:línea | Línea actual (sin sangría) |
|---|---|---|
| 1 | `deploy/instalar.sh:216` | `if ! docker ps --format '{{.Names}}' \| grep -q "^${cont}$"; then` |
| 2 | `deploy/monitoreo/isla-monitoreo.sh:187` | `if $ISLA docker ps --format '{{.Names}}' 2>/dev/null \| grep -qx "$CONTENEDOR"; then` |
| 3 | `deploy/respaldos/notebook/enviar-informe.sh:31` | `if lsblk -nso TYPE "$dispositivo" 2>/dev/null \| grep -qx 'crypt'; then` |
| 4 | `deploy/respaldos/notebook/instalar-notebook.sh:78` | igual que 3 |
| 5 | `deploy/respaldos/notebook/instalar-notebook.sh:124` | `tailscale status --json 2>/dev/null \| grep -q "$TAG" \` |
| 6 | `deploy/respaldos/notebook/respaldo-pull.sh:14` | `if ! lsblk -nso TYPE "$dispositivo" 2>/dev/null \| grep -qx 'crypt'; then` |
| 7 | `deploy/respaldos/notebook/restaurar-desde-notebook.sh:37` | `head -c 21 "$archivo" \| grep -q 'age-encryption.org' \` |
| 8 | `deploy/respaldos/notebook/verificar-respaldo-local.sh:29` | igual que 3 |
| 9 | `deploy/respaldos/notebook/verificar-respaldo-local.sh:68` | `if ! head -c 21 "$ultimo" \| grep -q 'age-encryption.org'; then` |
| 10 | `deploy/respaldos/restaurar-graneros.sh:146` | `if ! tail -c 300 "$TMP/dump.sql" \| grep -qF -- "$(marca_de_cierre "$MOTOR")"; then` |
| 11 | `deploy/tests/restore-ensayo-integracion.sh:76` | `"$(ensayar "$TMP/bueno" feria 'la-que-no-es' \| grep -qv '^0$' && echo sí \|\| echo no)" "sí"` |
| 12 | `deploy/tests/restore-ensayo-integracion.sh:82` | `comprobar "sale distinto de 0" "$(ensayar "$TMP/incompleto" feria "$CLAVE" \| grep -qv '^0$' && echo sí \|\| echo no)" "sí"` |
| 13 | `deploy/tests/restore-ensayo-integracion.sh:87` | `comprobar "sale distinto de 0" "$(ensayar "$TMP/bueno" licencias "$CLAVE" \| grep -qv '^0$' && echo sí \|\| echo no)" "sí"` |
| 14 | `deploy/vault/poner-credenciales.sh:90` | `if printf '%s' "$SECRETO" \| grep -qiE '^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'; then` |
| 15 | `tools/auditar.sh:172` | `if grep -A2 -E '^HEALTHCHECK' Dockerfile \| grep -qE 'CMD[[:space:]]*\['; then` |
| 16 | `tools/auditar.sh:180` | `elif grep -A2 -E '^HEALTHCHECK' Dockerfile \| grep -q ':2019'; then` |

(En la tabla, `\|` es el `|` de shell, escapado por Markdown.)

### Imagen con mayúsculas (rompería el despliegue de registro-accesos al llegar a main)

Desde la transferencia a la organización `Graneros-Municipalidad`, `github.repository_owner` trae mayúsculas y
buildx rechaza `ghcr.io/Graneros-Municipalidad/...` («repository name must be lowercase»). Así murió el despliegue
de rrhh-graneros el 4-dic. Aquí:

- `.github/workflows/imagen-registro-accesos.yml:45` (`env:` del workflow) y `:308` (`env:` del job `desplegar`):
  `IMAGEN: ghcr.io/${{ github.repository_owner }}/registro-accesos-graneros-app`.
- `.github/workflows/imagen-escaneo-archivos.yml:46` y `:312`: lo mismo con `escaneo-archivos-graneros-app`.

En ambos, los únicos jobs que usan la imagen son `construir` (`${{ env.IMAGEN }}`) y `desplegar` (`${IMAGEN}`);
`vigencia` no la usa. `desplegar` tiene «Aislar la sesión de Docker de este job» seguido de «Entrar al registro de
GitHub» (`imagen-registro-accesos.yml:323,326`; `imagen-escaneo-archivos.yml:327,330`).

## Patrones de diseño (Refactoring Guru)

No amerita patrón: son reemplazos mecánicos de una línea en guiones de shell y un paso de configuración en dos
workflows, más tests de contrato. No hay clases ni comportamiento de aplicación que modelar.

## Tarea 1 — grep sin tubería en los 16 sitios

### Cambio

Reemplazar cada una de las 16 líneas por la de esta tabla, **conservando exactamente la sangría original** de la
línea y sin tocar ninguna otra línea (las continuaciones `\` siguen igual en la línea siguiente):

| # | Línea nueva (sin sangría) |
|---|---|
| 1 | `if ! grep -q "^${cont}$" < <(docker ps --format '{{.Names}}'); then` |
| 2 | `if grep -qx "$CONTENEDOR" < <($ISLA docker ps --format '{{.Names}}' 2>/dev/null); then` |
| 3, 4, 8 | `if grep -qx 'crypt' < <(lsblk -nso TYPE "$dispositivo" 2>/dev/null); then` |
| 5 | `grep -q "$TAG" < <(tailscale status --json 2>/dev/null) \` |
| 6 | `if ! grep -qx 'crypt' < <(lsblk -nso TYPE "$dispositivo" 2>/dev/null); then` |
| 7 | `grep -q 'age-encryption.org' < <(head -c 21 "$archivo") \` |
| 9 | `if ! grep -q 'age-encryption.org' < <(head -c 21 "$ultimo"); then` |
| 10 | `if ! grep -qF -- "$(marca_de_cierre "$MOTOR")" < <(tail -c 300 "$TMP/dump.sql"); then` |
| 11 | `"$(grep -qv '^0$' < <(ensayar "$TMP/bueno" feria 'la-que-no-es') && echo sí \|\| echo no)" "sí"` |
| 12 | `comprobar "sale distinto de 0" "$(grep -qv '^0$' < <(ensayar "$TMP/incompleto" feria "$CLAVE") && echo sí \|\| echo no)" "sí"` |
| 13 | `comprobar "sale distinto de 0" "$(grep -qv '^0$' < <(ensayar "$TMP/bueno" licencias "$CLAVE") && echo sí \|\| echo no)" "sí"` |
| 14 | `if grep -qiE '^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$' < <(printf '%s' "$SECRETO"); then` |
| 15 | `if grep -qE 'CMD[[:space:]]*\[' < <(grep -A2 -E '^HEALTHCHECK' Dockerfile); then` |
| 16 | `elif grep -q ':2019' < <(grep -A2 -E '^HEALTHCHECK' Dockerfile); then` |

El sitio 14 usa `< <(printf …)` y **no** `<<< "$SECRETO"`: según la versión de bash, `<<<` puede escribir el
secreto en un archivo temporal; `printf` es un builtin y no deja el secreto en disco ni en `argv`.

Diferencia de comportamiento aceptada: con la tubería y `pipefail`, si el comando de la izquierda fallaba la
condición daba falso aunque su salida tuviera el texto buscado; con `< <(…)` solo cuenta lo que grep lee. En los
16 sitios el comando de la izquierda es de solo lectura (`docker ps`, `lsblk`, `tailscale status`, `head`, `tail`,
`grep`, `printf`, `ensayar`) y lo que importa es su salida. A cambio desaparece el falso negativo por SIGPIPE.

### Test de aceptación — `deploy/tests/grep-sin-tuberia.bats` (nuevo)

Lo recoge `make deploy-test` (CI, imagen `bats/bats:1.11.0`, sin red, repo montado en solo lectura). Estilo de
`deploy/tests/monitoreo.bats`: `setup()` define `RAIZ="$(cd "${BATS_TEST_DIRNAME}/../.." && pwd)"`. Sin git, sin
Python, sin jq, sin red: solo bash, grep y coreutils/busybox. Los `@test`, con estas descripciones literales:

1. `@test "ningún guion de la lista pasa una tubería a grep -q, -m o -L"`: para cada uno de los 11 archivos de la
   tabla del diagnóstico (lista literal en el test),
   `awk '!/^[[:space:]]*#/ && /\|[[:space:]]*grep[[:space:]]+-[A-Za-z]*[qmL]/ { print FILENAME ":" FNR ": " $0 }' "$RAIZ/$f"`
   no devuelve nada. Se ignoran las líneas de comentario: `deploy/respaldos/restaurar-graneros.sh:244` es un
   comentario que menciona «grep | grep -q» y no se toca. Si devuelve, el test imprime archivo y líneas y falla.
2. `@test "cada sitio quedó escrito sin tubería, con el mismo comando y los mismos argumentos de grep"`: tabla
   literal en el test de 16 pares `archivo|línea nueva sin sangría` (la tabla de «Cambio»; los sitios 3, 4 y 8 son
   tres pares, uno por archivo). Para cada par, la línea nueva aparece en el archivo exactamente una vez, comparando
   línea completa sin la sangría: `[ "$(sed -E 's/^[[:space:]]+//' "$RAIZ/$archivo" | grep -cxF -- "$linea")" -eq 1 ]`.
   Los pares se leen línea a línea con `while IFS= read -r par` desde un heredoc con comillas (`<<'PARES'`), para
   que `$`, comillas y `\` queden literales, y se separan solo por el **primer** `|`
   (`archivo="${par%%|*}"; linea="${par#*|}"`), porque las líneas 11-13 contienen `||`.
3. `@test "con pipefail la tubería pierde un acierto y la redirección no"`:
   `run bash -c 'set -o pipefail; seq 1 500000 | grep -q "^1$"'` → `[ "$status" -ne 0 ]`;
   `run bash -c 'set -o pipefail; grep -q "^1$" < <(seq 1 500000)'` → `[ "$status" -eq 0 ]`.
   (Documenta el defecto; pasa antes y después del cambio.)
4. `@test "la forma nueva detecta lo mismo que la vieja en cada sitio"`: con este ayudante, literal:
   ```bash
   mismo_resultado() {  # mismo_resultado <entrada> <args de grep…>
     local entrada="$1"; shift
     local viejo nuevo
     bash -c 'printf "%s" "$1" | grep "${@:2}"' _ "$entrada" "$@"; viejo=$?
     bash -c 'grep "${@:2}" < <(printf "%s" "$1")' _ "$entrada" "$@"; nuevo=$?
     [ "$viejo" -eq "$nuevo" ] || { echo "distinto: viejo=$viejo nuevo=$nuevo args=$*" >&2; return 1; }
     return "$nuevo"
   }
   ```
   (`shift` antes de pasar `"$@"`: dentro de `bash -c`, `$1` es la entrada y `${@:2}` son solo los argumentos de grep)
   y exige el mismo código de salida (0 o 1) en ambos, comprobar con un caso que coincide y uno que no:
   - `-q '^app-x$'`: `$'app-x\notro'` / `$'app-xy\notro'`;
   - `-qx 'kuma'`: `$'kuma\nreceptor'` / `$'kuma-2'`;
   - `-qx 'crypt'`: `$'disk\ncrypt'` / `$'disk\npart'`;
   - `-q 'tag:respaldo'`: `'{"Tags":["tag:respaldo"]}'` / `'{}'`;
   - `-q 'age-encryption.org'`: `'age-encryption.org/v1'` / `'PK'`;
   - `-qF -- '-- Dump completed'`: `$'x\n-- Dump completed on'` / `'x'`;
   - `-qv '^0$'`: `'1'` / `'0'`;
   - `-qiE '^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$'`: `'123E4567-e89b-12d3-a456-426614174000'` / `'no-es-uuid'`;
   - `-qE 'CMD[[:space:]]*\['`: `$'HEALTHCHECK --interval=30s \\\n  CMD ["curl"]'` / `'HEALTHCHECK CMD curl'`;
   - `-q ':2019'`: `'HEALTHCHECK CMD curl -f http://localhost:2019/metrics'` / `'HEALTHCHECK CMD true'`.
   Cada caso se llama con `run`: `run mismo_resultado <entrada que coincide> <args>` y `[ "$status" -eq 0 ]`;
   `run mismo_resultado <entrada que no> <args>` y `[ "$status" -eq 1 ]`. Así, para cada fila, el caso que coincide da 0 y el que no da 1
   (el test no pasa con un ayudante roto que siempre devuelva lo mismo).

Rojo esperado sobre la base 7bf7699: los tests 1 y 2 fallan; 3 y 4 pasan (son candados que no dependen del cambio).

### Cierre de la tarea 1 (en este orden)

0. Escrito el test y ANTES de tocar los guiones:
   a. Los candados pasan sobre la base (cuenta 2 `ok`, así un filtro sin coincidencias no pasa):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-sc2337-ghcr 1 'test "$(bats -f "pipefail la tubería|detecta lo mismo" deploy/tests/grep-sin-tuberia.bats | grep -c "^ok ")" -eq 2'`
   b. Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-sc2337-ghcr 1 --rojo 'bats deploy/tests/grep-sin-tuberia.bats'`
   c. El rojo es el correcto (fallan exactamente 1 y 2, pasan 3 y 4):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-sc2337-ghcr 1 'test "$(bats deploy/tests/grep-sin-tuberia.bats | grep -cE "^(not ok [12]|ok [34]) ")" -eq 4'`
1. Aplicar los 16 reemplazos.
2. Verificación de la tarea 1 (abajo), tal cual, hasta que salga 0. Incluye
   `.superpowers/minimax/plat-sc2337-ghcr/solo-16-lineas.sh` (lo escribió el arquitecto; no se edita): exige exactamente
   16 líneas quitadas y 16 agregadas en los 11 guiones frente a 7bf7699, una a una, con la misma sangría. Así se
   comprueba que las continuaciones (`|| aviso …`, `&& echo …`) y el resto de cada archivo quedaron intactos.
3. Commit: `git -c core.fsmonitor=false add -- deploy/tests/grep-sin-tuberia.bats` y luego
   `git -c core.fsmonitor=false commit --only -- deploy/tests/grep-sin-tuberia.bats deploy/instalar.sh deploy/monitoreo/isla-monitoreo.sh deploy/respaldos/notebook/enviar-informe.sh deploy/respaldos/notebook/instalar-notebook.sh deploy/respaldos/notebook/respaldo-pull.sh deploy/respaldos/notebook/restaurar-desde-notebook.sh deploy/respaldos/notebook/verificar-respaldo-local.sh deploy/respaldos/restaurar-graneros.sh deploy/tests/restore-ensayo-integracion.sh deploy/vault/poner-credenciales.sh tools/auditar.sh`,
   mensaje en español sin atribución a IA.

### Verificación de la tarea 1

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-sc2337-ghcr 1 'set -e; bash .superpowers/minimax/plat-sc2337-ghcr/solo-16-lineas.sh; bats deploy/tests; bats deploy/respaldos/tests; git ls-files -z "*.sh" | xargs -0 "$HOME/.local/opt/shellcheck-0.12.0/shellcheck" --shell=bash --severity=warning'
```

(Sobre la base, `bats deploy/tests` da 44 ok y `bats deploy/respaldos/tests` 84 ok, comprobado por el arquitecto;
la última parte es `make shell-lint` sin Docker, con la misma versión que el CI.)

## Tarea 2 — IMAGEN en minúsculas en `imagen-registro-accesos.yml` e `imagen-escaneo-archivos.yml`

### Cambio (idéntico en los dos workflows, cambiando solo el nombre del paquete)

1. Borrar la línea `IMAGEN: ghcr.io/${{ github.repository_owner }}/<paquete>` del `env:` del workflow y la del
   `env:` del job `desplegar`. El resto de cada bloque `env:` queda intacto.
2. En el job `construir`, agregar como PRIMER paso (antes del `actions/checkout`):
   ```yaml
      # Docker rechaza mayúsculas en el nombre de una imagen. Desde el paso a la
      # organización Graneros-Municipalidad, el dueño del repo las trae.
      - name: Nombre de la imagen en minúsculas
        shell: bash
        run: echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/<paquete>" >> "$GITHUB_ENV"
   ```
   con `<paquete>` = `registro-accesos-graneros-app` o `escaneo-archivos-graneros-app`.
3. En el job `desplegar`, el mismo paso (mismo `name`, `shell` y `run`) inmediatamente DESPUÉS de «Aislar la sesión
   de Docker de este job» y antes de «Entrar al registro de GitHub».
4. Nada más. Si aparece otro uso de `IMAGEN` en un job sin el paso, escribir `bloqueo.md` y detenerse.

### Test de aceptación — `deploy/tests/imagen-en-minusculas.bats` (nuevo)

Mismo estilo y restricciones que el de la tarea 1 (sin YAML parser: texto con grep/awk). Para cada workflow
`W ∈ {imagen-registro-accesos.yml: registro-accesos-graneros-app, imagen-escaneo-archivos.yml: escaneo-archivos-graneros-app}`:

1. `@test "ningún workflow arma la imagen con github.repository_owner"`: `grep -n 'github.repository_owner' "$RAIZ/.github/workflows/$W"` no devuelve nada, y ninguna línea que contenga `IMAGEN:` existe en el archivo (`grep -cE '^[[:space:]]+IMAGEN:'` da 0).
2. `@test "construir y desplegar fijan la imagen en minúsculas antes de usarla"`: con awk, separar los jobs por las
   líneas `^  [a-z-]+:$` bajo `jobs:`. En `construir` y en `desplegar` la línea
   `        run: echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY_OWNER,,}/<paquete>" >> "$GITHUB_ENV"` aparece exactamente una
   vez, precedida en las dos líneas anteriores por `      - name: Nombre de la imagen en minúsculas` y
   `        shell: bash`, y su número de línea es menor que el de toda línea del job que contenga `env.IMAGEN` o
   `${IMAGEN}`. En `vigencia` no aparece. En todo el archivo aparece exactamente 2 veces.
3. `@test "en construir el fijador es el primer paso y en desplegar va entre aislar docker y el login"`: en
   `construir`, la primera línea `      - ` del bloque `steps:` es `      - name: Nombre de la imagen en minúsculas`;
   en `desplegar`, los tres primeros `      - name:` del bloque `steps:` son, en orden, «Aislar la sesión de Docker
   de este job», «Nombre de la imagen en minúsculas» y «Entrar al registro de GitHub».
4. `@test "el comando del fijador produce un nombre válido"`: extraer el `run:` del fijador de `construir` del
   propio archivo (quitando el prefijo `        run: `), ejecutarlo con
   `GITHUB_REPOSITORY_OWNER=Graneros-Municipalidad GITHUB_ENV="$BATS_TEST_TMPDIR/genv" bash -c "$run"`, exigir salida 0
   y que el archivo contenga exactamente `IMAGEN=ghcr.io/graneros-municipalidad/<paquete>` y una línea.
   Si la extracción da vacío, el test falla (no se salta).
5. `@test "un fijador sin minúsculas produciría un nombre inválido"` (candado del verificador):
   `echo "IMAGEN=ghcr.io/${GITHUB_REPOSITORY_OWNER}/x" >> "$GITHUB_ENV"` con el mismo entorno da una referencia que
   no cumple `^[a-z0-9./_-]+$` (`[[ ! $ref =~ ^[a-z0-9./_-]+$ ]]`).

Rojo esperado sobre la base: 1, 2, 3 y 4 fallan; 5 pasa.

### Cierre de la tarea 2 (en este orden)

0. Escrito el test y ANTES de tocar los workflows:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-sc2337-ghcr 2 --rojo 'bats deploy/tests/imagen-en-minusculas.bats'` y, para comprobar que el
   rojo es el correcto (fallan 1 a 4, pasa 5):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-sc2337-ghcr 2 'test "$(bats deploy/tests/imagen-en-minusculas.bats | grep -cE "^(not ok [1-4]|ok 5) ")" -eq 5'`
1. Cambiar los dos workflows.
2. Verificación de la tarea 2 (abajo), tal cual, hasta que salga 0.
3. Commit: `git -c core.fsmonitor=false add -- deploy/tests/imagen-en-minusculas.bats` y luego
   `git -c core.fsmonitor=false commit --only -- deploy/tests/imagen-en-minusculas.bats .github/workflows/imagen-registro-accesos.yml .github/workflows/imagen-escaneo-archivos.yml`.

### Verificación de la tarea 2

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-sc2337-ghcr 2 'set -e; bats deploy/tests; "$HOME/.local/bin/actionlint" -ignore "label \"accesos\" is unknown" .github/workflows/imagen-registro-accesos.yml; "$HOME/.local/bin/actionlint" -ignore "label \"escaneo\" is unknown" .github/workflows/imagen-escaneo-archivos.yml'
```

Sobre la base, actionlint da en cada workflow un único hallazgo, la etiqueta del runner propio (`accesos` en
`imagen-registro-accesos.yml:282`, `escaneo` en `imagen-escaneo-archivos.yml:284`), comprobado por el arquitecto.

Los tests PHP de `registro-accesos-graneros/tests/Unit/Workflow*Test.php` leen este workflow pero no hay `vendor/`
en local (y `composer install` está prohibido en el Xeon): corren en el CI de GitHub del PR. El arquitecto comprobó
que ninguno exige el texto `github.repository_owner` (los que necesitan `IMAGEN` la inyectan ellos mismos:
`WorkflowEsperaAlCiTest.php:165`, `WorkflowVuelveAtrasTest.php:68`).

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-sc2337-ghcr final 'set -e; bash .superpowers/minimax/plat-sc2337-ghcr/solo-16-lineas.sh; bats deploy/tests; bats deploy/respaldos/tests; git ls-files -z "*.sh" | xargs -0 "$HOME/.local/opt/shellcheck-0.12.0/shellcheck" --shell=bash --severity=warning; "$HOME/.local/bin/actionlint" -ignore "label \"accesos\" is unknown" .github/workflows/imagen-registro-accesos.yml; "$HOME/.local/bin/actionlint" -ignore "label \"escaneo\" is unknown" .github/workflows/imagen-escaneo-archivos.yml'
```

## Reglas

- Sin Docker, sin `composer install`/`npm`, sin `carga-segura` anidado ni `CARGA_MAX_*`.
- No tocar `.githooks`, `vendor/`, ni otros archivos fuera de los nombrados. No editar `verificacion.txt`.
- No relajar aserciones ni cambiar la lista de sitios. Si un reemplazo no calza con la línea actual, escribir
  `bloqueo.md` y detenerse.
- Commits locales como dicen los cierres, en español, sin atribución a IA. Sin push.

## Fuera de alcance

- `imagen-monitoreo.yml:42` escribe a mano `ghcr.io/muni-graneros/uptime-kuma-graneros` (organización vieja): otro carril.
- `limpieza-ghcr.yml` y la organización de los paquetes en GHCR: otro carril.
- Los Laravel de la plataforma y sus `composer.lock` (ya cambiados en esta rama).
- A cargo del arquitecto, antes del merge a main: la vuelta atrás de los dos workflows baja `${IMAGEN}:${SHA_ANTERIOR}`
  (`imagen-registro-accesos.yml:514-515` y su par en escaneo), es decir el SHA anterior bajo el nombre nuevo, que solo
  existe si GHCR movió los paquetes con la organización. Para registro-accesos (`app-accesos`, desplegado) el arquitecto
  comprueba en el VPS si esa imagen se puede bajar y, si no, anota el despliegue como sin vuelta atrás automática y lo
  vigila (vuelta manual con la imagen en caché). escaneo-archivos no tiene contenedores en el VPS: sin vuelta atrás que
  cuidar.
- A cargo del arquitecto: PR #143 en verde, merge a develop, release y despliegue de registro-accesos; antes del
  despliegue, comprobar en el VPS (`app-accesos`) si la imagen de `.ultimo-sha-desplegado` se puede bajar (vuelta atrás).

PLAN_LISTO
