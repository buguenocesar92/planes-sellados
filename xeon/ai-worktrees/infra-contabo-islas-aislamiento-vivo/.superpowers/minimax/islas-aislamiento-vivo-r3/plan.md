# Plan islas-aislamiento-vivo-r3: re-evidencia de r2 y la sonda en contenedor lee la conf con dueño y modo de producción

> **r3 (4-dic): re-evidencia de las Tareas 1 y 2 de r2 (ya commiteadas, no se repiten) y una tarea nueva, la Tarea 3
> (solo tests, ningún archivo de producción): un solo commit.**
> - El CI del PR #74 (`Hefesto-spa/infra-contabo`, `feature/islas-aislamiento-vivo` → `feature/hefesto-desplegar`), run
>   `47278232902`, corrió por primera vez de verdad `tests/islas-aislamiento-vivo-docker.bats` (el `setup_file` de r2 ya
>   encuentra la imagen). Fallan los tests 902-907: la sonda imprime `AISLAMIENTO_CONF_INVALIDA linea=0` y `RC=3` en
>   todos los escenarios → Tarea 3. Es un defecto del arnés de la prueba, no del producto (ver «Diagnóstico»).
> - **HEAD esperado: `1423bcb`** (`1423bcb26fbaf04d90e0e41f6913fab67d193588`, Tarea 2 de r2; `0da05fb` es la Tarea 1 de
>   r2). Si al empezar HEAD es otro: `git log --oneline -5` y salida 1 (bloqueo.md, PARA). Al cerrar: HEAD = `1423bcb`
>   + 1 commit (`git rev-list --count 1423bcb..HEAD` = 1, el de la Tarea 3, que solo toca
>   `tests/islas-aislamiento-vivo-docker.bats` y `tests/islas-aislamiento.bats`).
> - **Base de la revisión = la del carril: `64ef79dde74bc6fec395f41f6accff13c13f5bc3`.** El arquitecto sella antes de
>   construir y deja ese sha en el `base.txt` del estado de `islas-aislamiento-vivo-r3`
>   (`ARQ_CRITICA_PLAN=0 bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-islas-aislamiento-vivo islas-aislamiento-vivo-r3 64ef79d`,
>   o a mano tras `sellar`: `git rev-parse 64ef79d > "$STATE/base.txt"`), y comprueba que el estado tenga `plan.md` y
>   `base.txt`. El constructor no toca `base.txt`.
> - **Rojos de re-evidencia:** con los tests en HEAD, SOLO el archivo que arregló cada tarea de r2 vuelve a la versión
>   inmediatamente anterior a su commit (`git checkout <sha> -- <archivo>`), `verificar.sh … N --rojo`, y
>   `git checkout HEAD -- <archivo>` en el mismo bloque, con `trap`. Árbol limpio después de cada bloque. Nunca se
>   commitea ese estado. Tarea 1: `roles/islas/tasks/main.yml` desde `9d29776` (= `0da05fb^`; la versión de `64ef79d`
>   ni siquiera tiene la tarea de la conf, así que yamllint pasaría y el rojo no probaría nada). Tarea 2:
>   `tests/islas-aislamiento-vivo-docker.bats` desde `0da05fb` (= `1423bcb^`), con `tests/islas-aislamiento.bats` en HEAD
>   (trae el test estático de r2).
> - Verdes: los mismos comandos de r2, literales, con el slug `islas-aislamiento-vivo-r3` y los nombres de carga-segura
>   con `-r3-`. No se borra ni se toca nada de `islas-aislamiento-vivo` ni de `islas-aislamiento-vivo-r2`
>   (verificacion.txt, espejos, reporte.md, revision-*.md).
> - **Docker:** no se corre Docker en el Xeon (regla del 2-dic y anexo del carril). No hay `## Docker permitido`. Nunca
>   `bats tests/islas-aislamiento-vivo-docker.bats` sin `--count`. El rojo y el verde locales de la Tarea 3 son
>   estáticos; **la evidencia del arreglo es el job «Tests (bats)» del PR** (final remoto).
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-islas-aislamiento-vivo islas-aislamiento-vivo-r3`
>   (corre los bloques de «Guion del ejecutor (opción B)»; no hay bloques `codigo`: todas las ediciones tienen texto
>   exacto y las hace python determinista; nunca MiniMax). Con la opción B, las reglas de abajo para el «constructor»
>   (esperas de carga-segura, timeouts, bloqueo.md y PARAR, bloque VERIFICAR abierto, anotar en reporte.md los rojos que
>   no salen así) las cumplen el guion y `construir-b.py`; siguen vigentes.
> - Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: bloqueo.md con la línea y PARA.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: `infra-contabo` (Hefesto, org `Hefesto-spa`; nunca Graneros). Worktree:
`/home/cesar/ai-worktrees/infra-contabo-islas-aislamiento-vivo`, rama `feature/islas-aislamiento-vivo`. Planes previos:
`.superpowers/minimax/islas-aislamiento-vivo/plan.md` y `.superpowers/minimax/islas-aislamiento-vivo-r2/plan.md`.

## Diagnóstico (Tarea 3)

- La sonda exige poder leer la conf antes de leer una sola línea: `roles/islas/files/islas-aislamiento:31`
  `[[ $# -eq 1 && -f $conf && -r $conf ]] || invalida 0` → `AISLAMIENTO_CONF_INVALIDA linea=0`, salida 3.
- `tests/islas-aislamiento-vivo-docker.bats:51-52` renderiza `$p/portal.conf` con `renderizar`, que usa
  `tests/render/render.yml:11` (`mode: "0600"`): el archivo queda 0600 del usuario del runner (uid 1001 en el CI).
- `:107` monta ese directorio como `/p:ro` y `:90` corre la sonda como portal:
  `setpriv --reuid 2101 --regid 2101 --clear-groups bash /p/islas-aislamiento /p/portal.conf`. El uid 2101 no puede leer
  un 0600 de 1001:1001 → `-r` falla → `linea=0`, RC=3, en los seis escenarios (902-907; el 908 no corre la sonda).
- En producción la conf se instala `root:isla-<slug>` `0640` (`roles/islas/tasks/main.yml:328-333`: `dest:
  /etc/islas/aislamiento/<slug>.conf`, `owner: root`, `group: "isla-{{ isla.slug }}"`, `mode: "0640"`), así que el
  producto está bien: la prueba no reproduce el dueño y el modo del rol.
- Usos de la conf en el archivo (`grep -n portal.conf`): `:51` (render, en el host), `:90` (la sonda, en el contenedor),
  `:110` y `:124` (`negativas` y el `grep 18004`, leen `$BATS_TEST_TMPDIR/p/portal.conf` en el host como el usuario del
  runner, que es su dueño: no cambian). Ningún escenario (`firewall`, `home`, `preparado`, `socket`, `control`) pasa otra
  ruta de conf: todos llaman a la misma función `sonda` de `:90`.
- Arreglo (solo test, igual que producción): en el `escenario.sh` del heredoc, ya como root dentro del contenedor y antes
  de que corra la sonda, `install -o 0 -g 2101 -m 0640 /p/portal.conf /etc/islas-portal.conf` (root lee el 0600 con
  `CAP_DAC_OVERRIDE`; `/p` es de solo lectura, `/etc` del contenedor no), y la sonda lee `/etc/islas-portal.conf`. No se
  cambia el modo del archivo renderizado (nada de `chmod 0644`) ni `render.yml`.
- **Aviso:** 902-907 nunca habían corrido de verdad antes del run `47278232902`. Con este arreglo la sonda empieza a
  probar; pueden aparecer más fallos ocultos en los escenarios. Cada uno va a una ronda nueva (`r4`, `r5`…), con su
  diagnóstico; esta ronda no los anticipa.

## Patrones de diseño (Refactoring Guru)

¿El cambio amerita un patrón? **No**: una línea `install` y un argumento en un guion de prueba. Cualquier patrón sería
indirección sin beneficio.

## Tarea 1 (r2, re-evidencia): el comentario de `roles/islas/tasks/main.yml:325` partido en dos líneas

Ya commiteada en `0da05fb`; NO se repite. Rojo con `git checkout 9d29776 -- roles/islas/tasks/main.yml` (la versión
anterior a `0da05fb`, con la línea de 121 caracteres), restaurado con `git checkout HEAD -- roles/islas/tasks/main.yml`
en el mismo bloque (con `trap`). Esperado del rojo: `325:121 line too long (121 > 120)`.

```
bash $S/verificar.sh islas-aislamiento-vivo-r3 1 --rojo '~/bin/carga-segura islas-aislamiento-vivo-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s roles/islas/tasks/main.yml'
```

Verde, con todo en HEAD (salida 0):

```
bash $S/verificar.sh islas-aislamiento-vivo-r3 1 '~/bin/carga-segura islas-aislamiento-vivo-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s roles/islas/tasks/main.yml'
```

## Tarea 2 (r2, re-evidencia): `setup_file` de la prueba en contenedor con `docker image inspect`

Ya commiteada en `1423bcb`; NO se repite. Rojo con los tests de `tests/islas-aislamiento.bats` en HEAD y
`git checkout 0da05fb -- tests/islas-aislamiento-vivo-docker.bats` (el `setup_file` con `images -q`), restaurado con
`git checkout HEAD -- tests/islas-aislamiento-vivo-docker.bats` en el mismo bloque (con `trap`). Esperado del rojo:
`not ok 1 prueba en contenedor: la imagen se busca con image inspect y el pull deja ver su stderr`.

```
bash $S/verificar.sh islas-aislamiento-vivo-r3 2 --rojo '~/bin/carga-segura islas-aislamiento-vivo-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor: la imagen" tests/islas-aislamiento.bats'
```

Verdes, con todo en HEAD (el segundo solo parsea el archivo: no corre `setup_file` ni Docker):

```
bash $S/verificar.sh islas-aislamiento-vivo-r3 2 '~/bin/carga-segura islas-aislamiento-vivo-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor: la imagen" tests/islas-aislamiento.bats'
bash $S/verificar.sh islas-aislamiento-vivo-r3 2 '~/bin/carga-segura islas-aislamiento-vivo-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --count tests/islas-aislamiento-vivo-docker.bats'
```

## Tarea 3: la sonda de la prueba en contenedor lee una copia de la conf con dueño y modo de producción

Archivos: `tests/islas-aislamiento-vivo-docker.bats` (dos cambios exactos) y `tests/islas-aislamiento.bats` (un
`@test` al final). Ningún archivo de producción.

### Test estático (agregar al final de `tests/islas-aislamiento.bats`, sin Docker)

```bash

@test "prueba en contenedor: la sonda lee la conf instalada como en producción (root:isla 0640)" {
  # La renderizada es 0600 del usuario del runner y el uid de la isla no la lee: AISLAMIENTO_CONF_INVALIDA linea=0
  # en el CI del PR #74. El rol la instala root:isla-<slug> 0640 (roles/islas/tasks/main.yml).
  local f="$RAIZ/tests/islas-aislamiento-vivo-docker.bats" i s
  grep -qxF 'install -o 0 -g 2101 -m 0640 /p/portal.conf /etc/islas-portal.conf' "$f"
  grep -qF -- '--clear-groups bash /p/islas-aislamiento /etc/islas-portal.conf;' "$f"
  # /p/portal.conf solo aparece en el install: ninguna sonda lo lee directo.
  run grep -nE '(^|[[:space:]])/p/portal\.conf' "$f"
  [ "${#lines[@]}" -eq 1 ]
  [[ ${lines[0]} == *':install -o 0 -g 2101 -m 0640 /p/portal.conf /etc/islas-portal.conf' ]]
  # El install va antes de la función sonda (dentro de escenario.sh).
  i=$(grep -nxF 'install -o 0 -g 2101 -m 0640 /p/portal.conf /etc/islas-portal.conf' "$f" | cut -d: -f1)
  s=$(grep -n '^sonda() {' "$f" | cut -d: -f1)
  [ -n "$i" ]
  [ -n "$s" ]
  [ "$i" -lt "$s" ]
  # El archivo renderizado no se abre a todos.
  run grep -nE 'chmod.*portal\.conf' "$f"
  [ "$status" -eq 1 ]
}
```

Rojo (con `tests/islas-aislamiento-vivo-docker.bats` en HEAD, el test nuevo falla: no hay `install` y la sonda lee
`/p/portal.conf`):

```
bash $S/verificar.sh islas-aislamiento-vivo-r3 3 --rojo '~/bin/carga-segura islas-aislamiento-vivo-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor: la sonda lee" tests/islas-aislamiento.bats'
```

### Cambios en `tests/islas-aislamiento-vivo-docker.bats` (exactos; cada texto viejo aparece exactamente una vez)

1. Líneas 88-89 del heredoc de `escenario.sh`: entre `chmod 0660 /run/user/2102/docker.sock` y `sleep 1` se agregan

```bash
# La conf como la instala el rol (root:isla-portal 0640, roles/islas/tasks/main.yml): la renderizada es 0600 del
# usuario del runner y el uid de portal no la lee (AISLAMIENTO_CONF_INVALIDA linea=0 en el CI del PR #74).
install -o 0 -g 2101 -m 0640 /p/portal.conf /etc/islas-portal.conf
```

2. Línea 90: `--clear-groups bash /p/islas-aislamiento /p/portal.conf; echo` pasa a
   `--clear-groups bash /p/islas-aislamiento /etc/islas-portal.conf; echo`.

Nada más del archivo cambia: `:51` (render), `:110` (`negativas`) y `:124` siguen leyendo
`$BATS_TEST_TMPDIR/p/portal.conf` en el host, donde el runner es el dueño. El número de `@test` no cambia (7, contado con
`grep -c '^@test '` antes y después, y `bats --count` debe dar lo mismo).

Verdes:

```
bash $S/verificar.sh islas-aislamiento-vivo-r3 3 '~/bin/carga-segura islas-aislamiento-vivo-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor: la sonda lee" tests/islas-aislamiento.bats'
bash $S/verificar.sh islas-aislamiento-vivo-r3 3 '~/bin/carga-segura islas-aislamiento-vivo-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor:" tests/islas-aislamiento.bats'
bash $S/verificar.sh islas-aislamiento-vivo-r3 3 '~/bin/carga-segura islas-aislamiento-vivo-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --count tests/islas-aislamiento-vivo-docker.bats'
```

El segundo corre los dos tests estáticos de la prueba en contenedor (el de r2 tiene que seguir en verde); el tercero solo
parsea el archivo. Que la sonda lea la conf y los escenarios pasen lo prueba el job «Tests (bats)» del PR (902-907):
**esa es la evidencia del arreglo**, no el verde local.

Commit: `git -c core.fsmonitor=false commit --only -m "tests: la sonda de la prueba en contenedor lee una copia de la conf con dueño y modo de producción (root:isla 0640); la renderizada es 0600 del runner y el uid de la isla no la leía (CI del PR #74)" -- tests/islas-aislamiento-vivo-docker.bats tests/islas-aislamiento.bats`

## Final

```
bash $S/verificar.sh islas-aislamiento-vivo-r3 final '~/bin/carga-segura islas-aislamiento-vivo-r3-final -- red-team-fuzzer .'
bash $S/verificar.sh islas-aislamiento-vivo-r3 final '~/bin/carga-segura islas-aislamiento-vivo-r3-final -- universal-pattern-detector --with-semgrep .'
```

- Los corre el guion, envueltos en carga-segura, uno a la vez. Si marcan algo preexistente fuera de los dos archivos de
  esta ronda, no se corrige: se anota en `reporte.md` con archivo:línea.
- El guion nunca corre `gh pr checks`, `gh run` ni el final remoto.
- `yamllint -s .`, `ansible-lint`, `make shellcheck`, `make secretos` y la suite bats completa (incluida la prueba en
  contenedor) los corre el CI del PR.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto después de empujar el commit de la Tarea 3 a `feature/islas-aislamiento-vivo` (PR #74). **El
guion del ejecutor no lo corre** (no está en ningún bloque `guion`) y `construir-b.py` no lo ve.

**Precondición:** el PR #76 (arreglo del test `ISLAS_SMOKE` de `tests/hefesto-desplegar.bats`, de la base) mergeado en
`feature/hefesto-desplegar`. Después, **cerrar y reabrir el PR #74** (no «re-run»: el re-run repite el mismo merge ref
con la base vieja) para que el CI corra sobre la base nueva. Sin eso «Tests (bats)» sigue en rojo por una causa ajena y
este comando falla.

```
bash $S/verificar.sh islas-aislamiento-vivo-r3 final 'P=74 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic):
«skipping» no vale para ninguno. Si «Tests (bats)» falla en otro punto de 902-908 (fallos ocultos que recién ahora
salen), no se arregla aquí: diagnóstico y ronda nueva.

## Reglas para el constructor

Las de `islas-aislamiento-vivo` («Reglas para el constructor») y su `anexo-arquitecto.md`, con este slug, salvo H5 (ver
r2). Además:
- Solo se tocan `tests/islas-aislamiento-vivo-docker.bats` (las líneas 88-90 de arriba) y `tests/islas-aislamiento.bats`
  (un `@test` al final), y de forma temporal, restaurados en el mismo bloque, `roles/islas/tasks/main.yml` (rojo de la
  Tarea 1) y `tests/islas-aislamiento-vivo-docker.bats` (rojo de la Tarea 2). Nada más.
- Nada de Docker en el Xeon: ni `docker`, ni `bats tests/islas-aislamiento-vivo-docker.bats` sin `--count`.
- Un solo commit, con `git -c core.fsmonitor=false commit --only -m "<msg>" -- <rutas>`, sin desactivar hooks. Nunca
  nada bajo `.superpowers/`. Nunca `git add`, `reset`, `stash`, cambio de rama, push, merge, PR ni gh.
- Prohibido exportar, subir o tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO`; no anidar carga-segura; antes de cada
  `verificar.sh`, la espera `~/bin/carga-segura islas-aislamiento-vivo-r3-espera -- true`.
- No editar ningún `verificacion.txt` a mano (solo `verificar.sh` lo escribe, de solo anexar), ni este plan, ni nada de
  `islas-aislamiento-vivo` o `islas-aislamiento-vivo-r2`, ni `base.txt`, ni ningún espejo, ni `~/.claude/skills/**`.
- Sin secretos: no leer `.env`, no descifrar sops, no imprimir tokens.
- **Salida por bloqueo:** si algo exige romper una regla, parar y escribir
  `.superpowers/minimax/islas-aislamiento-vivo-r3/bloqueo.md` (tarea, comando, salida exacta, regla) sin commitearlo.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-islas-aislamiento-vivo islas-aislamiento-vivo-r3`.
No hay bloques `codigo`: las ediciones de la Tarea 3 tienen texto exacto y las hace python (falla si un texto viejo no
aparece exactamente una vez, o si el test nuevo ya está). Los rojos de re-evidencia llevan un solo archivo a su versión
anterior y lo restauran en el mismo bloque (también por `trap`). Los avisos «si un rojo no sale así, anótalo en
reporte.md» se cumplen leyendo el último bloque de `verificacion.txt` (solo lectura) y anexando a `reporte.md`.

```guion tarea=0 fase=shell
make hooks
test "$(git config --get core.hooksPath)" = .githooks
if [ "$(git rev-parse HEAD)" != "1423bcb26fbaf04d90e0e41f6913fab67d193588" ]; then
  echo "HEAD no es 1423bcb (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
git cat-file -e '9d29776^{commit}'
git cat-file -e '0da05fb^{commit}'
test -z "$(git status --short -- . ':!.superpowers')"
if [ -e ".superpowers/minimax/$SLUG/verificacion.txt" ]; then
  echo "ya existe verificacion.txt de $SLUG: no se toca (re-sellar con otro slug)"
  exit 1
fi
```

```guion tarea=1 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- roles/islas/tasks/main.yml' EXIT
git checkout 9d29776 -- roles/islas/tasks/main.yml
test "$(git diff --name-only HEAD)" = roles/islas/tasks/main.yml
~/bin/carga-segura islas-aislamiento-vivo-r3-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r3 1 --rojo '~/bin/carga-segura islas-aislamiento-vivo-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s roles/islas/tasks/main.yml'
git checkout HEAD -- roles/islas/tasks/main.yml
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *'325:121'*'line too long'* ]]; then
  printf '%s\n' "- Tarea 1, rojo: yamllint no marcó 325:121 line too long (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=1 fase=shell
~/bin/carga-segura islas-aislamiento-vivo-r3-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r3 1 '~/bin/carga-segura islas-aislamiento-vivo-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s roles/islas/tasks/main.yml'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- tests/islas-aislamiento-vivo-docker.bats' EXIT
git checkout 0da05fb -- tests/islas-aislamiento-vivo-docker.bats
test "$(git diff --name-only HEAD)" = tests/islas-aislamiento-vivo-docker.bats
~/bin/carga-segura islas-aislamiento-vivo-r3-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r3 2 --rojo '~/bin/carga-segura islas-aislamiento-vivo-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor: la imagen" tests/islas-aislamiento.bats'
git checkout HEAD -- tests/islas-aislamiento-vivo-docker.bats
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *'not ok 1 prueba en contenedor: la imagen'* ]]; then
  printf '%s\n' "- Tarea 2, rojo: no falló el test «prueba en contenedor: la imagen…» (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=2 fase=shell
~/bin/carga-segura islas-aislamiento-vivo-r3-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r3 2 '~/bin/carga-segura islas-aislamiento-vivo-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor: la imagen" tests/islas-aislamiento.bats'
~/bin/carga-segura islas-aislamiento-vivo-r3-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r3 2 '~/bin/carga-segura islas-aislamiento-vivo-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --count tests/islas-aislamiento-vivo-docker.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=3 fase=shell
# no reanudable a medias: si este bloque se corta tras la primera edición, `git checkout HEAD -- tests/islas-aislamiento.bats tests/islas-aislamiento-vivo-docker.bats` y reanudar desde este bloque.
test -z "$(git status --short -- . ':!.superpowers')"
n0=$(grep -c '^@test ' tests/islas-aislamiento-vivo-docker.bats)
test "$n0" = 7
python3 - <<'PY'
p = "tests/islas-aislamiento.bats"
t = open(p, encoding="utf-8").read()
if '@test "prueba en contenedor: la sonda lee la conf instalada como en producción (root:isla 0640)"' in t:
    raise SystemExit(p + ": el test ya está (reanudación): no se repite")
nuevo = r'''
@test "prueba en contenedor: la sonda lee la conf instalada como en producción (root:isla 0640)" {
  # La renderizada es 0600 del usuario del runner y el uid de la isla no la lee: AISLAMIENTO_CONF_INVALIDA linea=0
  # en el CI del PR #74. El rol la instala root:isla-<slug> 0640 (roles/islas/tasks/main.yml).
  local f="$RAIZ/tests/islas-aislamiento-vivo-docker.bats" i s
  grep -qxF 'install -o 0 -g 2101 -m 0640 /p/portal.conf /etc/islas-portal.conf' "$f"
  grep -qF -- '--clear-groups bash /p/islas-aislamiento /etc/islas-portal.conf;' "$f"
  # /p/portal.conf solo aparece en el install: ninguna sonda lo lee directo.
  run grep -nE '(^|[[:space:]])/p/portal\.conf' "$f"
  [ "${#lines[@]}" -eq 1 ]
  [[ ${lines[0]} == *':install -o 0 -g 2101 -m 0640 /p/portal.conf /etc/islas-portal.conf' ]]
  # El install va antes de la función sonda (dentro de escenario.sh).
  i=$(grep -nxF 'install -o 0 -g 2101 -m 0640 /p/portal.conf /etc/islas-portal.conf' "$f" | cut -d: -f1)
  s=$(grep -n '^sonda() {' "$f" | cut -d: -f1)
  [ -n "$i" ]
  [ -n "$s" ]
  [ "$i" -lt "$s" ]
  # El archivo renderizado no se abre a todos.
  run grep -nE 'chmod.*portal\.conf' "$f"
  [ "$status" -eq 1 ]
}
'''
open(p, "w", encoding="utf-8").write(t + nuevo)
PY
test "$(git diff --name-only)" = tests/islas-aislamiento.bats
~/bin/carga-segura islas-aislamiento-vivo-r3-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r3 3 --rojo '~/bin/carga-segura islas-aislamiento-vivo-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor: la sonda lee" tests/islas-aislamiento.bats'
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *'not ok 1 prueba en contenedor: la sonda lee'* ]]; then
  printf '%s\n' "- Tarea 3, rojo: no falló el test «prueba en contenedor: la sonda lee…» (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
python3 - <<'PY'
p = "tests/islas-aislamiento-vivo-docker.bats"
t = open(p, encoding="utf-8").read()
cambios = [
    (
        "chmod 0660 /run/user/2102/docker.sock\nsleep 1\n",
        "chmod 0660 /run/user/2102/docker.sock\n"
        "# La conf como la instala el rol (root:isla-portal 0640, roles/islas/tasks/main.yml): la renderizada es 0600 del\n"
        "# usuario del runner y el uid de portal no la lee (AISLAMIENTO_CONF_INVALIDA linea=0 en el CI del PR #74).\n"
        "install -o 0 -g 2101 -m 0640 /p/portal.conf /etc/islas-portal.conf\n"
        "sleep 1\n",
    ),
    (
        "--clear-groups bash /p/islas-aislamiento /p/portal.conf; echo",
        "--clear-groups bash /p/islas-aislamiento /etc/islas-portal.conf; echo",
    ),
]
for viejo, nuevo in cambios:
    if t.count(viejo) != 1:
        raise SystemExit(p + ": el texto viejo no aparece exactamente una vez: " + viejo.splitlines()[0])
    t = t.replace(viejo, nuevo)
open(p, "w", encoding="utf-8").write(t)
PY
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "tests/islas-aislamiento-vivo-docker.bats tests/islas-aislamiento.bats "
git diff --numstat -- tests/islas-aislamiento-vivo-docker.bats | grep -qxP '4\t1\ttests/islas-aislamiento-vivo-docker.bats'
test "$(grep -c '^@test ' tests/islas-aislamiento-vivo-docker.bats)" = "$n0"
test "$(env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --count tests/islas-aislamiento-vivo-docker.bats)" = "$n0"
~/bin/carga-segura islas-aislamiento-vivo-r3-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r3 3 '~/bin/carga-segura islas-aislamiento-vivo-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor: la sonda lee" tests/islas-aislamiento.bats'
~/bin/carga-segura islas-aislamiento-vivo-r3-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r3 3 '~/bin/carga-segura islas-aislamiento-vivo-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "prueba en contenedor:" tests/islas-aislamiento.bats'
~/bin/carga-segura islas-aislamiento-vivo-r3-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r3 3 '~/bin/carga-segura islas-aislamiento-vivo-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats --count tests/islas-aislamiento-vivo-docker.bats'
test -z "$(git status --short -- . ':!.superpowers' ':!tests/islas-aislamiento-vivo-docker.bats' ':!tests/islas-aislamiento.bats')"
git -c core.fsmonitor=false commit --only -m "tests: la sonda de la prueba en contenedor lee una copia de la conf con dueño y modo de producción (root:isla 0640); la renderizada es 0600 del runner y el uid de la isla no la leía (CI del PR #74)" -- tests/islas-aislamiento-vivo-docker.bats tests/islas-aislamiento.bats
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura islas-aislamiento-vivo-r3-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r3 final '~/bin/carga-segura islas-aislamiento-vivo-r3-final -- red-team-fuzzer .'
~/bin/carga-segura islas-aislamiento-vivo-r3-espera -- true
bash $S/verificar.sh islas-aislamiento-vivo-r3 final '~/bin/carga-segura islas-aislamiento-vivo-r3-final -- universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count 1423bcb..HEAD)" = 1
test "$(git rev-parse HEAD^)" = "1423bcb26fbaf04d90e0e41f6913fab67d193588"
test "$(git diff --name-only 1423bcb HEAD | LC_ALL=C sort | tr '\n' ' ')" = "tests/islas-aislamiento-vivo-docker.bats tests/islas-aislamiento.bats "
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/islas-aislamiento-vivo-r3/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de islas-aislamiento-vivo-r3 (2026-12-04 03:43, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> No encontré defectos reales en el plan. Revisé el plan, `construir-b.py`, `tests/islas-aislamiento-vivo-docker.bats`, el comienzo de `tests/islas-aislamiento.bats`, el arranque de la sonda, `verificar.sh` y la evidencia de r2.
>
> - **El arreglo de la Tarea 3 funciona.** La sonda corta antes de leer una línea si no puede leer la conf (`islas-aislamiento:31`). Root dentro del contenedor puede copiarla aunque esté en `/p:ro`. Con la copia `0:2101 0640` en `/etc` del contenedor, la sonda corre con `setpriv --regid 2101` y lee la conf por el grupo. `install` sale del `/usr` del host, que el contenedor monta.
> - **El test estático pasa por el motivo correcto.**
>   - Con el archivo en HEAD, el primer `grep -qxF` falla, así que el rojo sale y se imprime como `not ok 1 …`, el texto que espera el guion.
>   - Después del cambio, el patrón `(^|[[:space:]])/p/portal\.conf` encuentra solo la línea del `install`. Las líneas 51, 110 y 124 no coinciden porque antes de `/p` llevan `$p` o `TMPDIR`.
>   - `install` queda en la línea 91 y `sonda() {` en la 92, así que «antes de la sonda» se cumple. Ninguna línea tiene `chmod` sobre `portal.conf`.
> - **Los chequeos del guion cuadran.**
>   - `numstat 4\t1` es correcto: 3 líneas nuevas y 1 cambiada.
>   - Con `LC_ALL=C`, `-` va antes que `.`, así que el orden de rutas de las líneas 362 y 388 es el correcto.
>   - `n0=7` coincide con los 7 `@test` del archivo.
>   - El texto que reemplaza python aparece una sola vez en el archivo (`chmod 0660 …\nsleep 1\n` y `--clear-groups … /p/portal.conf; echo`).
> - **Rojos y restauraciones.** Los dos rojos de re-evidencia restauran el archivo en el mismo bloque, con `trap`, y vuelven a exigir árbol limpio. `verificar.sh --rojo` sale 1 si el comando pasa, y con `-e` eso termina en `bloqueo.md`, que es lo que se busca. Si el bloque de la Tarea 3 se corta a medias, su comentario explica cómo recuperarlo.
> - **Coherencia con el cuerpo del plan.** Los comandos de `verificar.sh` del guion son los mismos, letra por letra, que los del cuerpo para las tareas 1, 2, 3 y final. El mensaje de commit también coincide.
> - **Docker, servidores y secretos.** Ningún bloque `guion` corre `docker`, `gh` ni push. Solo usa `bats --count` sobre el archivo de Docker, que únicamente lo parsea. No hay `## Docker permitido`, y no hace falta. No lee secretos ni toca servidores reales.
> - **Escáneres finales.** En r2, `red-team-fuzzer` y `universal-pattern-detector` salieron con código 0, así que no deberían frenar el bloque final.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones (crítica de Claude opus; Codex sin cuota hasta 05:48); se sella tal cual.

## Fuera de alcance

- Cualquier cambio de producción: `roles/islas/files/islas-aislamiento`, `roles/islas/tasks/main.yml`,
  `roles/islas/templates/aislamiento.conf.j2` y `tests/render/render.yml` no se tocan (la sonda y el rol están bien; el
  `0600` de `render.yml` lo usan todos los tests de render).
- Abrir el archivo renderizado (`chmod 0644` o similar): la prueba copia la conf con el dueño y el modo de producción.
- Fallos de 902-908 que aparezcan en el CI una vez que la sonda lea la conf (los escenarios nunca corrieron de verdad):
  cada uno va a una ronda nueva con su diagnóstico.
- El test `ISLAS_SMOKE` de `tests/hefesto-desplegar.bats` (base; lo arregla el PR #76), el merge de #76 y el cerrar y
  reabrir el PR #74 (lo hace el arquitecto o el coordinador, fuera del guion).
- Correr la prueba en contenedor en el Xeon (Docker prohibido en local): la corre el CI.
- `tests/islas-aislamiento-docker.bats` (preexistente) y lo de «Fuera de alcance» de los planes `islas-aislamiento-vivo`
  y `-r2` (timer, Telegram, tenants de Coolify, ISLAS-EGRESO en contenedor, carriles dependientes).
- Push, PR o merge desde el guion (el push del commit de la Tarea 3 lo hace el arquitecto antes del final remoto).
- Borrar o editar la evidencia de `islas-aislamiento-vivo` o `-r2` (verificacion.txt, espejos, reportes, revisiones).

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
