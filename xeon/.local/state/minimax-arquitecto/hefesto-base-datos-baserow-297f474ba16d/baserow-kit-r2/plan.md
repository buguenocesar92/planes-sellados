# Plan r2: cerrar el kit `hefesto-base-datos-baserow` (slug `baserow-kit-r2`)

Repo: `/home/cesar/Dev/personal/mvp/hefesto-base-datos-baserow` (checkout principal, NO worktree), rama `coolify`.
No cambiar de rama. Continúa el plan sellado `baserow-kit` (no se reescribe): de ese plan quedaron sin
verificar la Tarea 3 (ensayo real de restauración) y la Tarea 7 (verificación final), y la rama no está
al día con `develop`.

## Datos de cliente: no

## Diagnóstico (medido el 2026-12-10)

1. `.superpowers/minimax/baserow-kit/verificacion.txt`: tiene bloques `exit=0` para las tareas 1, 2, 4, 5
   y 6 (líneas 1-80) y **ninguno** para la tarea 3 ni para `final`. Comando:
   `grep -n VERIFICAR .superpowers/minimax/baserow-kit/verificacion.txt`.
2. Después de la última verificación registrada entraron cuatro commits que tocan la lógica del respaldo,
   así que la evidencia de la tarea 2 ya no cubre HEAD:
   `958cc74` (volcado `--format=plain` y descompresión por tubería en `scripts/restore.py`/`scripts/backup.py`),
   `ce9afb2` (`tests/ensayo-restauracion.sh` espera backend healthy, presupuesto 20 min),
   `bc602d1` (`scripts/restore.py`: la puerta de destino vacío exige rc 0 y respuesta numérica; nuevo
   `tests/destino_vacio.bats`), `5c44aa4` (`docs/CONTRATO-RESPALDO.md`).
3. `bats tests/` hoy en HEAD (`5c44aa4`): 66 pruebas, todas `ok` (medido a mano, sin `verificar.sh`).
4. `tests/ensayo-restauracion.sh` (334 líneas) existe y nunca se registró con `verificar.sh`.
   Usa Docker: proyecto compose propio `ensayo-baserow-$$` (`tests/ensayo-restauracion.sh:33`), sandbox
   en `${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-baserow-ensayos` (líneas 20-21), sale 77 si no hay Docker
   (líneas 52-57). En la caché quedan restos de corridas anteriores: `ensayo/`, `depuracion/`, `depuracion2/`.
5. Rama vs `develop`: `git rev-list --left-right --count origin/develop...HEAD` → `22 9`.
   Los 9 commits no están en `origin/coolify` (nunca se empujaron). PR #1 (`coolify→main`, MERGED) es de
   trabajo previo. `git merge-tree --write-tree HEAD origin/develop` da **dos conflictos**:
   - `.github/workflows/ci.yml` (agregar/agregar). HEAD: el render del compose lo hace
     `bash scripts/coolify-check.sh deploy compose.yaml` (el compose y el `.env.example` viven en
     `deploy/`, y `.env.example` solo trae nombres), instala `bats jq age`, trivy-action `@v0.28.0`,
     `push.branches` sin `develop`. `origin/develop`: render inline desde `compose.yaml`/`.env.example`
     de la raíz (que en HEAD ya no existen), instala `bats shellcheck age`, trivy-action `@v0.36.0`
     (commit `4a738b9`: la etiqueta anterior no resolvía), `push.branches` con `develop` (`981ac49`),
     y pasos que se omiten con `::notice::` si falta lo que necesitan.
   - `scripts/restore-baserow.sh`: HEAD lo reescribió como adaptador de 53 líneas que hace
     `exec python3 scripts/restore.py` (línea 53); develop solo borró dos líneas del script viejo
     (`*"/../")` inalcanzable y la variable `SERVICIOS` sin uso, `c64214a`). Las dos líneas no existen en
     la versión de HEAD: el cambio de develop ya está absorbido.
   - Lo demás de develop (n8n/, `.github/workflows/n8n.yml`, `.githooks/strix-guard`, docs) fusiona sin
     conflicto.

6. Medido hoy por el arquitecto: `origin/develop` = `fa79d3dde48723b9ef22ca8e1136cb4672c0a0ec`.
   `docker ps -a`, `docker volume ls` y `docker network ls` con `--filter name=ensayo-baserow-` → **0 / 0 / 0**:
   no quedan restos Docker de las corridas de `baserow-kit` (solo quedan directorios en la caché, punto 4).
   `actionlint .github/workflows/ci.yml` sobre HEAD → rc 0.
   `origin/develop:.github/workflows/ci.yml` tiene 117 líneas: `:1-4` y `:6-24` (name, on.pull_request,
   permissions, job `validacion`, checkout y setup-python) son idénticas a `HEAD:1-4,6-24`; `:29-31` (curl de
   gitleaks v8.18.4) idénticas a `HEAD:29-31`; `:102-117` (job `trivy`: needs validacion, checkout,
   scan-type repo, format table, exit-code 1, severity CRITICAL,HIGH, ignore-unfixed) idénticas a
   `HEAD:48-63` salvo la versión de trivy-action (`:110`). No hay más jobs ni claves.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No.** Es una fusión de ramas y una verificación pendiente; no se agrega
  código nuevo (el Adapter ya lo introdujo el plan `baserow-kit`).

## Docker permitido

Solo lo que ejecute `tests/ensayo-restauracion.sh` (Tarea 2), sin excepción de sus pasos internos:
crear y destruir su proyecto compose `ensayo-baserow-<pid>`, `docker pull`/`docker image inspect` de las
imágenes del kit fijadas por digest (`tests/ensayo-restauracion.sh:69-71`), el `docker run --rm --network none`
efímero de la línea base (:102) y la lectura de redes del host para elegir subred
(`docker network ls -q | xargs docker network inspect`, :122-123). A mano, el constructor solo puede:
`docker info`, `docker ps -a --filter name=ensayo-baserow-`, `docker volume ls --filter name=ensayo-baserow-`,
`docker network ls --filter name=ensayo-baserow-`
y `docker compose --env-file ~/.cache/hefesto-baserow-ensayos/r2-tarea2/.env -f deploy/compose.yaml -f ~/.cache/hefesto-baserow-ensayos/r2-tarea2/compose.override.yaml -p ensayo-baserow-NNN down -v` sobre un proyecto que **su propia** corrida dejó
(NNN leído del log, ver Tarea 2 paso 6). Solo si falta `r2-tarea2/.env` o `r2-tarea2/compose.override.yaml` (timeout:
la trampa `limpiar` borra el sandbox, `tests/ensayo-restauracion.sh:174-175`; o fallo antes de `preparar_red`, :130),
la alternativa permitida es `docker compose -p ensayo-baserow-NNN down -v`, sin `--env-file` ni `-f` (crítica ronda 4,
objeción 4); después los tres `ls --filter name=ensayo-baserow-` deben salir vacíos, y si no, `bloqueo.md` y parar.
Prohibido todo lo demás: tocar o inspeccionar contenedores,
volúmenes, redes o imágenes ajenos, `docker system|volume|image prune`, `docker rm` sueltos.
La Tarea final solo usa Docker mediante `bash scripts/coolify-check.sh deploy compose.yaml`, que corre
`docker compose config --format json` (solo render, sin crear recursos; `scripts/coolify-check.sh:22-25`): permitido
(crítica ronda 5, objeción 1).

## Reglas para el constructor

- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (crítica ronda 4, objeción 1): definirla antes de cualquier comando; en el lanzamiento
  desacoplado de la Tarea 2 la ruta va escrita entera.

- TDD: si una tarea cambia comportamiento, primero `bash $S/verificar.sh baserow-kit-r2 <N> --rojo '<test>'`
  y después la verificación verde. Toda evidencia pasa por `verificar.sh`; `verificacion.txt` no se edita.
- Commits en español con Conventional Commits, uno por tarea, con `git commit --only -- <rutas>` salvo el
  commit de merge de la Tarea 1 (sus pasos dicen exactamente cómo). Nunca `git add -A`/`.`, `stash`,
  `reset`, `rebase`, `--no-verify`, `*_OMITIR`, `SKIP_PREPUSH`, subir `CARGA_MAX`, push, PR ni merge a develop.
- Es el checkout principal. Por qué no worktree pese al §3 del `CLAUDE.md` del repo: decisión del
  coordinador del carril c08 (2026-12-10). La rama `coolify` ya vive en este checkout, ninguna otra sesión
  de la tanda toca este repo, y un worktree nuevo no puede sacar la misma rama sin moverla de aquí.
  Para avisar a otras sesiones: al empezar `bash /home/cesar/Dev/scripts/sesion estado .` (si hay marcador
  ajeno de hoy con PID vivo, parar y reportar), luego `bash /home/cesar/Dev/scripts/sesion tomar . "baserow-kit-r2: merge develop + ensayo"`,
  `git status --short` y `git branch --show-current` (debe ser `coolify`); al terminar (o al parar por
  bloqueo) `bash /home/cesar/Dev/scripts/sesion soltar .`. Si hay cambios ajenos en el árbol, no se tocan y se reporta.
- Herramientas: antes de empezar, `command -v gitleaks red-team-fuzzer universal-pattern-detector shellcheck bats docker python3 actionlint timeout jq && python3 -c 'import yaml'`.
  Si falta alguna, `bloqueo.md` con cuál falta y parar esa tarea: no se instala ni se omite.
- Ninguna verificación larga se corre en primer plano (la herramienta Bash corta a los 10 min y un bloque
  `inicio` sin `fin` inutiliza el slug, `verificar.sh` sale 65). Las de más de 5 min se lanzan desacopladas
  como indica la Tarea 2.
- Si un test es contradictorio o el ensayo falla por algo fuera de este plan, parar y reportar
  (escribir `bloqueo.md` en este directorio), sin «arreglar» el test.

## Tarea 1 — Poner `coolify` al día con `develop` (merge, no rebase)

Líneas de origen (medidas hoy):
- `origin/develop:.github/workflows/ci.yml:5` → `branches: [main, develop, coolify, 'plan/**', 'feature/**', 'bugfix/**']`;
  `:25-28` → paso `Instalar bats, shellcheck, age y gitleaks` con `sudo apt-get install -y bats shellcheck age`;
  `:110` → `uses: aquasecurity/trivy-action@v0.36.0`.
- `HEAD:.github/workflows/ci.yml:5` → `branches: [main, coolify, ...]`; `:25-28` → `Instalar bats, jq, age y gitleaks`
  / `apt-get install -y bats jq age`; `:32-35` → `bash scripts/coolify-check.sh deploy compose.yaml`; `:56` → `trivy-action@v0.28.0`.

Pasos de develop que se **descartan**, con motivo:
- `origin/develop:ci.yml:32-68` («El compose renderiza con el .env de ejemplo», render inline): lee
  `compose.yaml` y `.env.example` de la raíz, que en HEAD viven en `deploy/`; con `::notice::` se omitiría
  siempre y la validación real quedaría muda. La reemplaza `HEAD:ci.yml:32-35` (coolify-check.sh, que
  además valida el contrato de Coolify).
- `origin/develop:ci.yml:70-89` («Sintaxis de los scripts» con omisiones): HEAD `:37-41` hace lo mismo sin
  omisiones y además cubre `tests/*.sh`. Se queda el de HEAD.
- `origin/develop:ci.yml:91-98` («Suite bats» con omisión si falta `tests/`): HEAD `:43-44` corre `bats tests/`
  directo; `tests/` existe y es obligatoria. Se queda el de HEAD.
- `origin/develop:ci.yml:100-101` (gitleaks) es idéntico a `HEAD:46-47`.

**Pasos**

1. `git fetch origin`; comprobar `test "$(git rev-parse HEAD)" = "$(git rev-parse '5c44aa4^{commit}')"` (crítica ronda 4, objeción 8) y
   `test "$(git rev-parse origin/develop)" = fa79d3dde48723b9ef22ca8e1136cb4672c0a0ec`. Si cualquiera no coincide, `bloqueo.md` y parar
   (develop avanzó o la rama cambió: el arquitecto re-mide).
   Comprobar `actionlint .github/workflows/ci.yml` sobre HEAD → rc 0 (medido hoy); si falla, `bloqueo.md` y no hacer el merge.
   Árbol limpio antes del merge (crítica ronda 5, objeción 4: el commit de merge usa el índice completo):
   `test -z "$(git status --porcelain --untracked-files=no)"`; si falla, `bloqueo.md` con la salida y parar sin
   hacer el merge.
2. `git merge --no-ff --no-commit origin/develop`. Su rc 1 es el esperado (hay conflictos; crítica ronda 5,
   objeción 5): no es fallo; lo que decide es el `test` de `--diff-filter=U`. Deben quedar exactamente dos conflictos; comprobarlo con
   `test "$(git diff --name-only --diff-filter=U | sort | tr '\n' ' ')" = ".github/workflows/ci.yml scripts/restore-baserow.sh "`.
   Si falla, la **única** salida permitida es `git merge --abort`, escribir `bloqueo.md` y parar
   (no dejar el checkout compartido en MERGING).
3. `git checkout --ours -- scripts/restore-baserow.sh` (develop solo borró dos líneas del script viejo,
   `c64214a`, que el adaptador de HEAD ya no tiene).
4. `git checkout --ours -- .github/workflows/ci.yml` y editar solo:
   a. línea 5 → `    branches: [main, develop, coolify, 'plan/**', 'feature/**', 'bugfix/**']`;
   b. línea 25 → `      - name: Instalar bats, jq, shellcheck, age y gitleaks` y línea 28 →
      `          sudo apt-get install -y bats jq shellcheck age`;
   c. línea 56 → `        uses: aquasecurity/trivy-action@v0.36.0`.
5. `python3 -c 'import sys,yaml; yaml.safe_load(open(sys.argv[1]))' .github/workflows/ci.yml && actionlint .github/workflows/ci.yml`
   (PyYAML y actionlint existen hoy y HEAD pasa actionlint). Si falla, el fallo es de la edición del paso 4:
   `git merge --abort`, `bloqueo.md` con la salida, parar. Sin intentar corregirla.
   `git add -- .github/workflows/ci.yml scripts/restore-baserow.sh`. Comprobar con el comando exacto (crítica
   ronda 4, objeción 3; tres puntos: solo lo que cambió en develop)
   `test -z "$(comm -23 <(git diff --cached --name-only | sort) <(git diff --name-only HEAD...origin/develop | sort) | grep -vxF '.github/workflows/ci.yml')"`;
   si sale distinto de 0 → `git merge --abort`, `bloqueo.md`, parar.
   Luego `git commit -m "<mensaje de abajo>"` (sin `--no-edit`). Si `git commit` sale distinto de 0 (por ejemplo, el
   `.git/hooks/pre-commit`, `:21-45`, rechaza un archivo con forma de secreto que trae develop): `git merge --abort`,
   `bloqueo.md` con la salida del hook, parar. No se reintenta ni se edita ningún archivo de develop (crítica ronda 4,
   objeción 2).
6. Recién después del commit, la verificación.

**Tests de aceptación** (regresión; no hay rojo porque no cambia comportamiento)

- HEAD es un merge con dos padres: `git rev-list --parents -n1 HEAD | wc -w` → `3`.
- `git merge-base --is-ancestor origin/develop HEAD` → rc 0; `git rev-list --count HEAD..origin/develop` → `0`.
- Sin marcadores: `grep -n '^<<<<<<<\|^>>>>>>>' .github/workflows/ci.yml scripts/restore-baserow.sh` → sin salida.
- `ci.yml` contiene `branches: [main, develop, coolify`, `apt-get install -y bats jq shellcheck age`,
  `trivy-action@v0.36.0` y `coolify-check.sh deploy compose.yaml`.
- `test -f n8n/kit.json && test -f .github/workflows/n8n.yml`.
- `ci.yml` es YAML válido (PyYAML) y pasa `actionlint`.
- `scripts/restore-baserow.sh` es idéntico al de `5c44aa4` y termina en `exec python3 scripts/restore.py`.
- `git diff 5c44aa4 HEAD -- .github/workflows/ci.yml` tiene como mucho 8 líneas `+`/`-` de contenido (las tres ediciones).
- `bats tests/` (66 o más, todas ok), `shellcheck -S warning -x scripts/*.sh tests/*.sh`, `python3 -m py_compile scripts/*.py` → rc 0.

**Verificación**

```
bash $S/verificar.sh baserow-kit-r2 1 'test "$(git rev-list --parents -n1 HEAD | wc -w)" = 3 && git merge-base --is-ancestor origin/develop HEAD && test "$(git rev-list --count HEAD..origin/develop)" = 0 && ! grep -n "^<<<<<<<\|^>>>>>>>" .github/workflows/ci.yml scripts/restore-baserow.sh && grep -q "branches: \[main, develop, coolify" .github/workflows/ci.yml && grep -q "apt-get install -y bats jq shellcheck age" .github/workflows/ci.yml && grep -q "trivy-action@v0.36.0" .github/workflows/ci.yml && grep -q "coolify-check.sh deploy compose.yaml" .github/workflows/ci.yml && python3 -c "import sys,yaml; yaml.safe_load(open(sys.argv[1]))" .github/workflows/ci.yml && actionlint .github/workflows/ci.yml && git diff --quiet 5c44aa4 HEAD -- scripts/restore-baserow.sh && grep -q "^exec python3 scripts/restore.py" scripts/restore-baserow.sh && test "$(git diff 5c44aa4 HEAD -- .github/workflows/ci.yml | grep -c "^[-+][^-+]")" -le 8 && test -f n8n/kit.json && test -f .github/workflows/n8n.yml && bats tests/ && test "$(bats --count tests/)" -ge 66 && shellcheck -S warning -x scripts/*.sh tests/*.sh && python3 -m py_compile scripts/*.py'
```

**Commit** (mensaje literal): `chore(merge): trae develop a coolify; ci conserva la receta en deploy/ y suma develop, shellcheck y trivy v0.36.0`

## Tarea 2 — Ensayo REAL de restauración (Tarea 3 pendiente de `baserow-kit`)

El script imprime sus hitos como `[ensayo] <texto>` y los errores como `[ensayo] ERROR: <texto>`
(`tests/ensayo-restauracion.sh:35-36`). Hitos que debe mostrar una corrida buena (líneas medidas hoy):
`:270` `el volcado es SQL plano (restaurable con psql)`, `:273` `el respaldo es integro y el .env no viaja en claro`,
`:300` `filas restauradas: <n>`, `:314` `el backend de Baserow esta sano con la base restaurada`
(tras `manage.py check` y `migrate --check`, :309-313), `:330` `el destino ocupado se rechazo con codigo 5`,
`:332` `OK: el respaldo se restaura sobre una base vacia y el servicio vuelve con el contenido`.
Con fallo, `limpiar` conserva sandbox y volúmenes (:166-168).

**Sandbox propio.** Sin argumentos el script usa `~/.cache/hefesto-baserow-ensayos/ensayo` y lo borra
(`:32`, `:145`), y ese directorio es un resto que no se toca. Por eso se lanza siempre como
`bash tests/ensayo-restauracion.sh "" r2-tarea2` (`$1` vacío no activa `--conservar`; sandbox
`~/.cache/hefesto-baserow-ensayos/r2-tarea2`).

Comando de evidencia (`CMD2`; sin tuberías contra `grep -q`, propaga el 77):

```
echo "HEAD=$(git rev-parse HEAD)"; test "$(git rev-list --parents -n1 HEAD | wc -w)" = 3 || git log --format=%s -1 | grep -q "^fix(respaldo)" || exit 1; L="$HOME/.cache/hefesto-baserow-ensayos/r2-tarea2.log"; timeout --signal=TERM 45m bash tests/ensayo-restauracion.sh "" r2-tarea2 > "$L" 2>&1; rc=$?; cat "$L"; [ "$rc" -eq 77 ] && exit 77; test "$rc" -eq 0 && grep -qF "el volcado es SQL plano (restaurable con psql)" "$L" && grep -qF "el respaldo es integro y el .env no viaja en claro" "$L" && grep -qE "filas restauradas: [1-9]" "$L" && grep -qF "el backend de Baserow esta sano con la base restaurada" "$L" && grep -qF "el destino ocupado se rechazo con codigo 5" "$L" && grep -qF "OK: el respaldo se restaura sobre una base vacia" "$L" && test -z "$(docker ps -a --filter name=ensayo-baserow- -q)" && test -z "$(docker volume ls --filter name=ensayo-baserow- -q)" && test -z "$(docker network ls --filter name=ensayo-baserow- -q)"
```

**Pasos**

1. Precondición: `docker ps -a --filter name=ensayo-baserow- -q`, `docker volume ls --filter name=ensayo-baserow- -q`
   y `docker network ls --filter name=ensayo-baserow- -q` vacíos. Si no, `bloqueo.md` con los nombres y
   parar (pueden ser de otra sesión).
2. `mkdir -p "$HOME/.cache/hefesto-baserow-ensayos"` y lanzar desacoplado (dura ~25 min), con `CMD2` literal
   entre comillas simples (`CMD2` no tiene comillas simples internas):
   ```
   setsid nohup bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh baserow-kit-r2 2 '<CMD2>' > "$HOME/.cache/hefesto-baserow-ensayos/r2-tarea2.out" 2>&1 < /dev/null & echo $! > "$HOME/.cache/hefesto-baserow-ensayos/r2-tarea2.pid"
   ```
3. Sondear cada ~4 min con `tail -3 .superpowers/minimax/baserow-kit-r2/verificacion.txt` hasta ver
   `### VERIFICAR fin tarea=2`. No lanzar otra verificación del slug mientras tanto (saldría 75).
   Límite (crítica ronda 4, objeción 6): si pasan 60 minutos desde el lanzamiento, o si
   `kill -0 "$(cat $HOME/.cache/hefesto-baserow-ensayos/r2-tarea2.pid)"` falla (el proceso lanzado ya no existe; crítica ronda 5, objeción 3: un
   `pgrep -f` se encuentra a sí mismo) y aún no aparece `### VERIFICAR fin tarea=2`,
   escribir `bloqueo.md` con `tail -40` de `r2-tarea2.out` y de `r2-tarea2.log`, y parar. En ese caso el slug queda
   inutilizado (`verificar.sh` sale 65 por el bloque abierto) y el arquitecto abre un r3; el constructor no lo
   arregla.
4. Si `exit=0`: listo, sin código que cambiar y sin commit.
5. Si `verificacion.txt` muestra `exit=77` y el log contiene `[ensayo] OMITIDO:` (falta docker, demonio caído,
   falla el `docker pull` :71 o falta el compose :59): tarea BLOQUEADA por entorno; `bloqueo.md` con esa línea y
   seguir con la Tarea final. No es verde.
6. Si el ensayo salió **124** (timeout de 45 min: algo se colgó), es fallo de entorno: limpiar como abajo, parar y reportar.
   Si falla con otro código: leer la línea `[ensayo] ERROR:` del log. Anotar el proyecto (`proyecto ensayo-baserow-NNN`,
   :238) y limpiar **solo ese**, primero `docker compose --env-file ~/.cache/hefesto-baserow-ensayos/r2-tarea2/.env -f deploy/compose.yaml -f ~/.cache/hefesto-baserow-ensayos/r2-tarea2/compose.override.yaml -p ensayo-baserow-NNN down -v`
   (si falta `.env` u override, la alternativa `docker compose -p ensayo-baserow-NNN down -v` de «Docker permitido»)
   y **después** `rm -rf ~/.cache/hefesto-baserow-ensayos/r2-tarea2` (es del propio ensayo); luego los tres
   `ls --filter name=ensayo-baserow-` deben salir vacíos. Si el fallo nace en `tests/ensayo-restauracion.sh` (por
   ejemplo, la carrera de `dc up -d backend` :309 seguido sin espera de `dc exec … manage.py check` :310), es
   **bloqueo**: `bloqueo.md` y parar; ese script no se toca en este plan y lo decide el arquitecto (crítica ronda 4,
   objeción 5, opción a). Si el fallo es del kit (`scripts/backup.py` o `scripts/restore.py`), secuencia exacta:
   a. test bats nuevo o ampliado que reproduzca el fallo sin Docker (con `tests/stubs/docker`);
   b. `bash $S/verificar.sh baserow-kit-r2 2 --rojo 'bats tests/<archivo>.bats'` (debe fallar);
   c. arreglo mínimo;
   d. `bash $S/verificar.sh baserow-kit-r2 2 'bats tests/<archivo>.bats'` verde;
   e. `bash $S/verificar.sh baserow-kit-r2 2 'bats tests/'` verde;
   f. `git commit --only -m "fix(respaldo): <qué fallaba en el ensayo real y por qué>" -- <rutas tocadas>`;
   g. volver al paso 1.
   Si el fallo es del entorno (disco, red, registro), parar y reportar.

**Tests de aceptación**

- `CMD2` sale 0: ensayo rc 0, los seis hitos de :270, :273, :300, :314, :330, :332 presentes en el log y sin
  contenedores, volúmenes ni redes `ensayo-baserow-*` al terminar.

**Verificación**: `CMD2` vía `verificar.sh baserow-kit-r2 2`, desacoplado (paso 2).

**Commit**: solo si hubo arreglo (paso 6f). Si no hubo cambios, no hay commit.

## Tarea final

Si la Tarea 2 tuvo commit de arreglo, el ensayo ya se repitió verde dentro de la Tarea 2 (paso 6 → paso 2)
después de ese commit; la Tarea final no vuelve a correr el ensayo (solo el render de `coolify-check.sh`). Cada comando por separado:

```
bash $S/verificar.sh baserow-kit-r2 final 'command -v gitleaks red-team-fuzzer universal-pattern-detector shellcheck bats jq docker'
bash $S/verificar.sh baserow-kit-r2 final 'bats tests/'
bash $S/verificar.sh baserow-kit-r2 final 'bash scripts/coolify-check.sh deploy compose.yaml'
bash $S/verificar.sh baserow-kit-r2 final 'shellcheck -S warning -x scripts/*.sh tests/*.sh && python3 -m py_compile scripts/*.py'
bash $S/verificar.sh baserow-kit-r2 final 'gitleaks detect --source . --no-banner --redact'
bash $S/verificar.sh baserow-kit-r2 final 'red-team-fuzzer .'
bash $S/verificar.sh baserow-kit-r2 final 'universal-pattern-detector --with-semgrep .'
```

Todos deben salir 0 (salida 1 de un escáner = hallazgo alto: se corrige con test antes de revisar).
No hay PHP ni TypeScript en este repo: PHPStan y tsc no aplican. La CI de GitHub (`ci.yml`) la verifica
el coordinador sobre el commit publicado con `ci-github.sh`.

## Fuera de alcance

- **Limitación declarada:** el hito `:314` («el backend de Baserow esta sano con la base restaurada») se apoya
  en `manage.py check` y `migrate --check` (:309-313), no en el healthcheck del contenedor (`esperar_backend_sano`,
  :79-96). Lo que se prueba es que el esquema restaurado es completo y utilizable por el backend, no el
  arranque HTTP. Cambiarlo queda para otro plan.

- Push, PR, merge (los hace el coordinador tras `revisar`).
- Cambiar de rama, crear worktrees, tocar `main`/`develop`.
- Desplegar en Coolify o cambiar su configuración.
- Cambiar versiones o digests de Baserow, PostgreSQL, Redis, Caddy.
- Cambios a `n8n/` (vienen de develop tal cual).
- Borrar los restos `~/.cache/hefesto-baserow-ensayos/{ensayo,depuracion,depuracion2}` de corridas
  anteriores (se informan, no se borran; el ensayo usa su propio sandbox `r2-tarea2`).

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (1-3 en el carril c12, 4 y 5 en esta tanda). La ronda 5 dejó seis objeciones; todas se
corrigieron aquí sin otra ronda (`ARQ_CRITICA_PLAN=0`, decisión de César del 10-dic):

1. Contradicción sobre Docker en la Tarea final: `coolify-check.sh` (solo `docker compose config`) queda permitido
   por escrito. Menor: solo render, no crea recursos.
2. `jq` faltaba en los `command -v`: agregado. Menor.
3. `pgrep -f` se encontraba a sí mismo: se guarda el PID al lanzar y se sondea con `kill -0`. Menor: el límite de 60
   minutos ya cortaba.
4. Cambios ajenos en staging podían colarse en el commit de merge: árbol limpio obligatorio antes del merge.
   Resuelta.
5. rc 1 del merge con conflictos: aclarado que es lo esperado. Menor.
6. El ensayo no registraba su commit: `CMD2` imprime `HEAD=` y exige que HEAD sea el merge o un `fix(respaldo)`.
   Resuelta.

Ninguna queda abierta ni es de seguridad; el revisor Opus comprueba en `verificacion.txt` el `HEAD=` del ensayo contra
el HEAD final.

PLAN_LISTO
