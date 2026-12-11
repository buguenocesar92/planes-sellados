# Plan islas-aislamiento-vivo-r2: CI del PR #74 en verde (yamllint del rol y setup_file de la prueba en contenedor)

> **r2 (4-dic): arregla el CI del PR #74** (`feature/islas-aislamiento-vivo` → `feature/hefesto-desplegar`,
> `Hefesto-spa/infra-contabo`). El código del carril (`islas-aislamiento-vivo`, commits `c68ba61`, `d1e2325`, `206d07f`,
> `119e34f`, `9d29776`) no cambia salvo lo de abajo. Dos fallos del CI son del carril:
> - Job «Lint (yamllint, ansible-lint, shellcheck)», paso yamllint:
>   `./roles/islas/tasks/main.yml 325:121 line too long (121 > 120)` → Tarea 1.
> - Job «Tests (bats)», test 902: `setup_file failed` en `tests/islas-aislamiento-vivo-docker.bats:23-26`, con
>   `IMAGEN_NO_DISPONIBLE` → Tarea 2.
> - El test 584 del mismo job es de la base (`feature/hefesto-desplegar`) y lo arregla el PR #76: **fuera de alcance**.
>   Mientras #76 no esté en la base y la base no esté en esta rama, «Tests (bats)» sigue en rojo por 584 y el final
>   remoto no puede pasar (ver «Final remoto»).
> - **HEAD esperado al empezar: `9d29776`** (`9d297762acac9d76acb3588adb521410cdc51d4f`). Si es otro: `git log --oneline -5`
>   y salida 1 (bloqueo.md, PARA). Al cerrar: `9d29776` + 2 commits (Tarea 1 y Tarea 2).
> - **Base de la revisión = la del slug anterior: `64ef79dde74bc6fec395f41f6accff13c13f5bc3`** (copiada de
>   `~/.local/state/minimax-arquitecto/infra-contabo-islas-aislamiento-vivo-053d1296b785/islas-aislamiento-vivo/base.txt`).
>   El arquitecto sella y deja ese sha en el `base.txt` del estado de `islas-aislamiento-vivo-r2`
>   (`bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-islas-aislamiento-vivo islas-aislamiento-vivo-r2 64ef79d`,
>   o a mano tras `sellar`: `git rev-parse 64ef79d > "$STATE/base.txt"`), para que `revisar` vea el carril entero. El
>   constructor no toca `base.txt`. (Nota: `64ef79d` es el commit que agregó el plan bajo `.superpowers/` y `9d29776` lo
>   quitó del índice; el diff desde la base muestra ese borrado, que es correcto y no se toca.)
> - **Decisión que esta ronda revierte (H5 de `critica-opus.md`):** el crítico Opus pidió `docker images -q` en vez de
>   `docker image inspect`/`docker info`, leyendo la regla del anexo «prohibido `docker inspect` … de contenedores o
>   procesos que no haya creado este carril». Esa sustitución es justo lo que rompe el CI: una imagen bajada por
>   `tag@digest` queda sin tag y `docker images -q "redis:7@sha256:…"` no la lista. La vuelta a `docker image inspect
>   "$IMAGEN"` la ordena el coordinador (brief dev-78 del 4-dic) y se apoya en que (1) inspecciona una **imagen** fijada
>   por digest, no un contenedor ni un proceso ajeno, que es lo que prohíbe el anexo; (2) es la convención del repo
>   (`tests/islas-aislamiento-docker.bats:32`, `tests/borde.bats:60`, `tests/vpn-acceso-kernel.bats:25` y 8 archivos más);
>   (3) el archivo solo corre en el CI. No es una decisión de producto de César.
> - **Docker:** este plan no corre Docker en el Xeon (regla del 2-dic y anexo). El arreglo de la Tarea 2 es de un test que
>   usa Docker y solo corre en el CI: en local, el rojo y el verde son estáticos (un `@test` sin Docker que lee el archivo
>   y `bats --count`, que solo lo parsea); **la evidencia del arreglo es el job «Tests (bats)» del PR**. No hay
>   `## Docker permitido`.
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-islas-aislamiento-vivo islas-aislamiento-vivo-r2`
>   (el script corre los bloques de «Guion del ejecutor (opción B)»; no hay bloques `codigo`: todas las ediciones tienen
>   texto exacto y las hace python determinista; nunca MiniMax). Con la opción B, las reglas de abajo para el
>   «constructor» (esperas de carga-segura, timeouts de la herramienta, bloqueo.md y PARAR, bloque VERIFICAR abierto)
>   las cumplen el guion y `construir-b.py`; siguen vigentes.
> - Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: bloqueo.md con la línea y PARA.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: `infra-contabo` (Hefesto, org `Hefesto-spa`; nunca Graneros). Worktree:
`/home/cesar/ai-worktrees/infra-contabo-islas-aislamiento-vivo`, rama `feature/islas-aislamiento-vivo` desde
`origin/feature/hefesto-desplegar` @ `2c24f92`. Plan del carril: `.superpowers/minimax/islas-aislamiento-vivo/plan.md`.

## Diagnóstico

1. **yamllint (job Lint).** `roles/islas/tasks/main.yml:325` es el comentario que agregó la Tarea 3 (H4 de la crítica)
   sobre la tarea «Pruebas negativas de cada isla»:
   `    # Cada conf la lee solo su isla (0640 root:isla-<slug>): el mapa de puertos, uids y rutas de las demás no es público.`
   Mide 121 caracteres; `.yamllint:3` fija `line-length: {max: 120}` y el CI corre `yamllint -s .`
   (`.github/workflows/ci.yml:163`). Arreglo: partir el comentario en dos líneas con la misma sangría (4 espacios). Es
   la única línea de más de 120 del archivo (`grep -nE '^.{121,}' roles/islas/tasks/main.yml` solo da la 325).
2. **setup_file (job Tests, test 902).** `tests/islas-aislamiento-vivo-docker.bats:21-30`:
   ```bash
   setup_file() {
     # `docker images -q` sirve para las dos comprobaciones: sin dockerd o sin la imagen no imprime nada.
     [[ -n $(docker images -q "$IMAGEN" 2> /dev/null) ]] ||
       { [[ ${CI:-} == true ]] && docker pull -q "$IMAGEN" > /dev/null 2>&1 && [[ -n $(docker images -q "$IMAGEN" 2> /dev/null) ]]; } || {
       echo "IMAGEN_NO_DISPONIBLE: falta dockerd o $IMAGEN (en local no se descarga; con CI=true se baja por digest)" >&3
       return 1
     }
   ```
   `IMAGEN` es `redis:7@sha256:b6b6…` (`:13`). Al bajar por `tag@digest`, Docker ignora el tag y la imagen queda sin tag;
   `docker images -q "redis:7@sha256:…"` filtra por referencia y no la encuentra, así que tras un `pull` correcto la
   segunda comprobación da vacío y sale `IMAGEN_NO_DISPONIBLE`. Además `2>&1` tras el `pull` esconde su error si fallara,
   y el log del CI no dice cuál de los dos pasó. El archivo hermano `tests/islas-aislamiento-docker.bats:32-36` usa
   `docker image inspect "$IMAGEN"`, que resuelve el digest con o sin tag, y deja el stderr del `pull` a la vista.
   Arreglo: la comprobación del hermano (sin el `docker info` aparte: `image inspect` ya falla sin dockerd y el mensaje
   lo dice), sin redirigir el stderr del `pull`. Nada más del archivo cambia.

## Patrones de diseño (Refactoring Guru)

¿El cambio amerita un patrón? **No**: un comentario partido en dos líneas y tres líneas de `setup_file` copiadas del
archivo hermano. Cualquier patrón sería indirección sin beneficio.

## Tarea 1: partir el comentario de `roles/islas/tasks/main.yml:325`

Rojo (falla con `325:121 line too long`, como en el CI):

```
bash $S/verificar.sh islas-aislamiento-vivo-r2 1 --rojo '~/bin/carga-segura islas-aislamiento-vivo-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s roles/islas/tasks/main.yml'
```

Cambio (exacto; lo hace python en el guion; el reemplazo tiene que ocurrir exactamente una vez):

```yaml
    # Cada conf la lee solo su isla (0640 root:isla-<slug>): el mapa de puertos, uids y rutas
    # de las demás no es público.
```

en lugar de la línea 325. Verde (mismo comando, salida 0):

```
bash $S/verificar.sh islas-aislamiento-vivo-r2 1 '~/bin/carga-segura islas-aislamiento-vivo-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s roles/islas/tasks/main.yml'
```

Commit: `git -c core.fsmonitor=false commit --only -m "islas: el comentario de la conf de aislamiento se parte en dos líneas (yamllint line-length 120 en el CI del PR #74)" -- roles/islas/tasks/main.yml`

## Tarea 2: `setup_file` de la prueba en contenedor con `docker image inspect` y el stderr del pull a la vista

### Test estático (agregar al final de `tests/islas-aislamiento.bats`, sin Docker)

```bash

@test "prueba en contenedor: la imagen se busca con image inspect y el pull deja ver su stderr" {
  # Una imagen bajada por tag@digest queda sin tag: el listado por referencia no la encuentra (CI del PR #74).
  local f="$RAIZ/tests/islas-aislamiento-vivo-docker.bats"
  run grep -nF 'images -q' "$f"
  [ "$status" -eq 1 ]
  grep -qF 'image inspect "$IMAGEN" > /dev/null 2>&1 ||' "$f"
  run grep -nE 'docker pull .*2>' "$f"
  [ "$status" -eq 1 ]
}
```

Rojo (con el `setup_file` en HEAD, el test nuevo falla: el archivo usa `images -q`):

```
bash $S/verificar.sh islas-aislamiento-vivo-r2 2 --rojo '~/bin/carga-segura islas-aislamiento-vivo-r2-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor: la imagen" tests/islas-aislamiento.bats'
```

### Cambio en `tests/islas-aislamiento-vivo-docker.bats` (líneas 22-25, exacto)

Reemplaza

```bash
  # `docker images -q` sirve para las dos comprobaciones: sin dockerd o sin la imagen no imprime nada.
  [[ -n $(docker images -q "$IMAGEN" 2> /dev/null) ]] ||
    { [[ ${CI:-} == true ]] && docker pull -q "$IMAGEN" > /dev/null 2>&1 && [[ -n $(docker images -q "$IMAGEN" 2> /dev/null) ]]; } || {
    echo "IMAGEN_NO_DISPONIBLE: falta dockerd o $IMAGEN (en local no se descarga; con CI=true se baja por digest)" >&3
```

por (como `tests/islas-aislamiento-docker.bats:31-34`):

```bash
  # Sin dockerd o sin la imagen, `image inspect` falla. Bajada por tag@digest la imagen queda sin tag: el listado por
  # referencia no la ve, `image inspect` sí. En local nunca se descarga nada; en CI (CI=true) se baja por digest, con el
  # error del pull a la vista en el log.
  docker image inspect "$IMAGEN" > /dev/null 2>&1 ||
    { [[ ${CI:-} == true ]] && docker pull -q "$IMAGEN" > /dev/null; } || {
    echo "IMAGEN_NO_DISPONIBLE: falta dockerd o $IMAGEN (en local no se descarga; con CI=true se baja por digest)" >&3
```

El resto del archivo (incluida la línea 9 de la cabecera y `return 1`/`}` de las líneas 26-27) no cambia.

Verdes:

```
bash $S/verificar.sh islas-aislamiento-vivo-r2 2 '~/bin/carga-segura islas-aislamiento-vivo-r2-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor: la imagen" tests/islas-aislamiento.bats'
bash $S/verificar.sh islas-aislamiento-vivo-r2 2 '~/bin/carga-segura islas-aislamiento-vivo-r2-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --count tests/islas-aislamiento-vivo-docker.bats'
```

El segundo solo prueba que bats parsea el archivo (no corre `setup_file` ni Docker). Que el `setup_file` encuentra la
imagen y que los escenarios pasan lo prueba el job «Tests (bats)» del PR (test 902 y siguientes): **esa es la evidencia
del arreglo**, no el verde local.

Commit: `git -c core.fsmonitor=false commit --only -m "tests: la prueba en contenedor busca la imagen con image inspect, como su archivo hermano, y deja ver el error del pull (setup_file fallaba en el CI del PR #74: la imagen bajada por tag@digest queda sin tag)" -- tests/islas-aislamiento-vivo-docker.bats tests/islas-aislamiento.bats`

## Final

```
bash $S/verificar.sh islas-aislamiento-vivo-r2 final '~/bin/carga-segura islas-aislamiento-vivo-r2-final -- red-team-fuzzer .'
bash $S/verificar.sh islas-aislamiento-vivo-r2 final '~/bin/carga-segura islas-aislamiento-vivo-r2-final -- universal-pattern-detector --with-semgrep .'
```

- Los dos escáneres los exige el flujo (paso 4 del CLAUDE.md global); corren envueltos en carga-segura, uno a la vez.
  Si marcan algo preexistente fuera de los dos archivos de esta ronda, no se corrige: se anota en `reporte.md`.
- El guion solo corre estos dos comandos locales; nunca `gh pr checks`, `gh run` ni el final remoto.
- `yamllint -s .`, `ansible-lint`, `make shellcheck`, `make secretos` y la suite bats completa (incluida la prueba en
  contenedor) los corre el CI del PR.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto después de empujar la rama. **El guion del ejecutor no lo corre** (no está en ningún bloque
`guion`) y `construir-b.py` no lo ve. Precondición: el PR #76 (arreglo del test 584 de la base) mergeado en
`feature/hefesto-desplegar` y la base integrada en esta rama (lo decide y lo hace el arquitecto o el coordinador, fuera
del guion); sin eso «Tests (bats)» sigue en rojo por 584 y este comando falla por una causa ajena.

```
bash $S/verificar.sh islas-aislamiento-vivo-r2 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic):
«skipping» no vale para ninguno.

## Reglas para el constructor

Las de `islas-aislamiento-vivo` («Reglas para el constructor») y su `anexo-arquitecto.md`, con este slug, salvo H5 (ver
cabecera). Además:
- Solo se tocan `roles/islas/tasks/main.yml` (línea 325), `tests/islas-aislamiento-vivo-docker.bats` (líneas 22-25) y
  `tests/islas-aislamiento.bats` (un `@test` al final). Nada más.
- Nada de Docker en el Xeon: ni `docker`, ni `bats tests/islas-aislamiento-vivo-docker.bats` sin `--count`.
- Commits con `git -c core.fsmonitor=false commit --only -m "<msg>" -- <rutas>`, sin desactivar hooks. Nunca nada bajo
  `.superpowers/`. Prohibido `CARGA_MAX*`, anidar carga-segura, editar `verificacion.txt` o `base.txt`, push, PR, gh.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-islas-aislamiento-vivo islas-aislamiento-vivo-r2`.
No hay bloques `codigo`: las tres ediciones tienen texto exacto y las hace python (falla si el texto viejo no aparece
exactamente una vez, o si el test nuevo ya está).

```guion tarea=0 fase=shell
make hooks
test "$(git config --get core.hooksPath)" = .githooks || exit 1
if [ "$(git rev-parse HEAD)" != "9d297762acac9d76acb3588adb521410cdc51d4f" ]; then
  echo "HEAD no es 9d29776 (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
~/bin/carga-segura islas-aislamiento-vivo-r2-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r2 1 --rojo '~/bin/carga-segura islas-aislamiento-vivo-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s roles/islas/tasks/main.yml'
python3 - <<'PY'
p = "roles/islas/tasks/main.yml"
t = open(p, encoding="utf-8").read()
viejo = "    # Cada conf la lee solo su isla (0640 root:isla-<slug>): el mapa de puertos, uids y rutas de las demás no es público.\n"
nuevo = ("    # Cada conf la lee solo su isla (0640 root:isla-<slug>): el mapa de puertos, uids y rutas\n"
         "    # de las demás no es público.\n")
if t.count(viejo) != 1:
    raise SystemExit(p + ": el comentario de la línea 325 no aparece exactamente una vez")
open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo))
PY
test "$(git diff --name-only)" = roles/islas/tasks/main.yml
test -z "$(grep -nE '^.{121,}' roles/islas/tasks/main.yml)"
~/bin/carga-segura islas-aislamiento-vivo-r2-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r2 1 '~/bin/carga-segura islas-aislamiento-vivo-r2-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s roles/islas/tasks/main.yml'
test -z "$(git status --short -- . ':!.superpowers' ':!roles/islas/tasks/main.yml')"
git -c core.fsmonitor=false commit --only -m "islas: el comentario de la conf de aislamiento se parte en dos líneas (yamllint line-length 120 en el CI del PR #74)" -- roles/islas/tasks/main.yml
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
python3 - <<'PY'
p = "tests/islas-aislamiento.bats"
t = open(p, encoding="utf-8").read()
if '@test "prueba en contenedor: la imagen se busca con image inspect y el pull deja ver su stderr"' in t:
    raise SystemExit(p + ": el test ya está (reanudación): no se repite")
nuevo = '''
@test "prueba en contenedor: la imagen se busca con image inspect y el pull deja ver su stderr" {
  # Una imagen bajada por tag@digest queda sin tag: el listado por referencia no la encuentra (CI del PR #74).
  local f="$RAIZ/tests/islas-aislamiento-vivo-docker.bats"
  run grep -nF 'images -q' "$f"
  [ "$status" -eq 1 ]
  grep -qF 'image inspect "$IMAGEN" > /dev/null 2>&1 ||' "$f"
  run grep -nE 'docker pull .*2>' "$f"
  [ "$status" -eq 1 ]
}
'''
open(p, "w", encoding="utf-8").write(t + nuevo)
PY
test "$(git diff --name-only)" = tests/islas-aislamiento.bats
~/bin/carga-segura islas-aislamiento-vivo-r2-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r2 2 --rojo '~/bin/carga-segura islas-aislamiento-vivo-r2-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor: la imagen" tests/islas-aislamiento.bats'
python3 - <<'PY'
p = "tests/islas-aislamiento-vivo-docker.bats"
t = open(p, encoding="utf-8").read()
viejo = (
    "  # `docker images -q` sirve para las dos comprobaciones: sin dockerd o sin la imagen no imprime nada.\n"
    "  [[ -n $(docker images -q \"$IMAGEN\" 2> /dev/null) ]] ||\n"
    "    { [[ ${CI:-} == true ]] && docker pull -q \"$IMAGEN\" > /dev/null 2>&1 && [[ -n $(docker images -q \"$IMAGEN\" 2> /dev/null) ]]; } || {\n"
    "    echo \"IMAGEN_NO_DISPONIBLE: falta dockerd o $IMAGEN (en local no se descarga; con CI=true se baja por digest)\" >&3\n"
)
nuevo = (
    "  # Sin dockerd o sin la imagen, `image inspect` falla. Bajada por tag@digest la imagen queda sin tag: el listado por\n"
    "  # referencia no la ve, `image inspect` sí. En local nunca se descarga nada; en CI (CI=true) se baja por digest, con el\n"
    "  # error del pull a la vista en el log.\n"
    "  docker image inspect \"$IMAGEN\" > /dev/null 2>&1 ||\n"
    "    { [[ ${CI:-} == true ]] && docker pull -q \"$IMAGEN\" > /dev/null; } || {\n"
    "    echo \"IMAGEN_NO_DISPONIBLE: falta dockerd o $IMAGEN (en local no se descarga; con CI=true se baja por digest)\" >&3\n"
)
if t.count(viejo) != 1:
    raise SystemExit(p + ": el setup_file no tiene el texto esperado (líneas 22-25)")
open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo))
PY
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "tests/islas-aislamiento-vivo-docker.bats tests/islas-aislamiento.bats "
~/bin/carga-segura islas-aislamiento-vivo-r2-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r2 2 '~/bin/carga-segura islas-aislamiento-vivo-r2-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor: la imagen" tests/islas-aislamiento.bats'
~/bin/carga-segura islas-aislamiento-vivo-r2-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r2 2 '~/bin/carga-segura islas-aislamiento-vivo-r2-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --count tests/islas-aislamiento-vivo-docker.bats'
test -z "$(git status --short -- . ':!.superpowers' ':!tests/islas-aislamiento-vivo-docker.bats' ':!tests/islas-aislamiento.bats')"
git -c core.fsmonitor=false commit --only -m "tests: la prueba en contenedor busca la imagen con image inspect, como su archivo hermano, y deja ver el error del pull (setup_file fallaba en el CI del PR #74: la imagen bajada por tag@digest queda sin tag)" -- tests/islas-aislamiento-vivo-docker.bats tests/islas-aislamiento.bats
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura islas-aislamiento-vivo-r2-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r2 final '~/bin/carga-segura islas-aislamiento-vivo-r2-final -- red-team-fuzzer .'
~/bin/carga-segura islas-aislamiento-vivo-r2-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r2 final '~/bin/carga-segura islas-aislamiento-vivo-r2-final -- universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count 9d297762acac9d76acb3588adb521410cdc51d4f..HEAD)" = 2
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura en `minimax/islas-aislamiento-vivo-r2/critica-codex-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de islas-aislamiento-vivo-r2 (2026-12-04 02:14, codex exec read-only; excepción Brain 4-dic: agy sin sesión)
>
> 1. `.superpowers/minimax/islas-aislamiento-vivo-r2/plan.md:18-20,202` — `construir-b.py` exige un `plan.md` sellado en el estado externo, pero actualmente no existe ningún estado `islas-aislamiento-vivo-r2`; terminará antes del bloque 0. Corrección exacta: ejecutar antes del constructor `bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-islas-aislamiento-vivo islas-aislamiento-vivo-r2 64ef79d`.
>
> 2. `.superpowers/minimax/islas-aislamiento-vivo-r2/plan.md:203,239-251` — el plan afirma que no hay bloques `codigo` y que las tres ediciones las hace Python, pero la Tarea 2 modifica código con `cat >>`; además, al reanudar desde ese bloque duplica el test. Corrección exacta: reemplazar ese `cat >> ... <<'FIN'` por un `python3` que compruebe que el marcador no existe y escriba el literal una sola vez:
>
> ```bash
> python3 - <<'PY'
> p = "tests/islas-aislamiento.bats"
> t = open(p, encoding="utf-8").read()
> if '@test "prueba en contenedor: la imagen se busca con image inspect y el pull deja ver su stderr"' in t:
>     raise SystemExit(p + ": el test está repetido")
> nuevo = """
> @test "prueba en contenedor: la imagen se busca con image inspect y el pull deja ver su stderr" {
>   # Una imagen bajada por tag@digest queda sin tag: el listado por referencia no la encuentra (CI del PR #74).
>   local f="$RAIZ/tests/islas-aislamiento-vivo-docker.bats"
>   run grep -nF 'images -q' "$f"
>   [ "$status" -eq 1 ]
>   grep -qF 'image inspect "$IMAGEN" > /dev/null 2>&1 ||' "$f"
>   run grep -nE 'docker pull .*2>' "$f"
>   [ "$status" -eq 1 ]
> }
> """
> open(p, "w", encoding="utf-8").write(t + nuevo)
> PY
> ```
>
> VEREDICTO: OBJECIONES

Respuesta del arquitecto: 1 no aplica: el plan se critica antes de sellarse; se sella ahora con esta excepción y el constructor corre después. 2 incorporada: el test de la Tarea 2 lo agrega python, una sola vez, y falla si ya existe (reanudación).

## Fuera de alcance

- El test 584 de «Tests (bats)» (de la base `feature/hefesto-desplegar`; lo arregla el PR #76) e integrar la base en esta
  rama después de que #76 se mergee (lo hace el arquitecto o el coordinador, fuera del guion).
- Correr la prueba en contenedor en el Xeon (Docker prohibido en local): la corre el CI.
- `tests/islas-aislamiento-docker.bats` (preexistente; H1 de la crítica) y el resto de los archivos `docker image inspect`
  del repo.
- Todo lo de «Fuera de alcance» del plan `islas-aislamiento-vivo` (encender el timer, Telegram, tenants de Coolify,
  ISLAS-EGRESO en contenedor, carriles dependientes).
- Push, PR o merge.

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
