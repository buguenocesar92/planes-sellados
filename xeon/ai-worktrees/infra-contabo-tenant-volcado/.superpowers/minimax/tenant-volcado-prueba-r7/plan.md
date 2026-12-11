# Plan tenant-volcado-prueba-r7: re-evidencia de r6 sobre el HEAD con main mezclado (sin cambios de código)

## Diagnóstico


> **r7 (4-dic): solo re-evidencia de r6. Cero commits, cero cambios de código, tests o documentación.**
> Por qué existe: el `verificacion.txt` de `tenant-volcado-prueba-r6` termina en un bloque VERIFICAR abierto (línea 394, el
> final remoto, cortado por un arquitecto), así que `verificar.sh` se niega a anexar («rehaz con un slug r2 y evidencia
> desde cero»; `.superpowers/minimax/tenant-volcado-prueba-r6/bloqueo.md`). r7 rehace toda la evidencia de r6 con slug
> nuevo, sobre el HEAD actual. No se toca nada de r6 ni de slugs anteriores.
>
> **Qué cambió desde r6:** dos merges de `origin/main` en la rama, sin rebase:
> `b511572` (padres `114453e` y `b18bb4f`, trae #73) y `17d078c` (padres `b511572` y `0f91deb`, trae #86). **HEAD esperado:
> `17d078c`** (rama `feature/tenant-volcado-retiro`, PR Hefesto-spa/infra-contabo#83 contra `main`).
> Comprobado al redactar (4-dic) sobre `17d078c`:
> - Los merges cambian 45 archivos de otros PRs (`git diff --name-only 114453e HEAD`: wireguard, alertas, islas, CI…) y,
>   del carril, **solo `README.md`** (el párrafo del retiro se movió: la línea de la Tarea 5 pasó de la 1087 a la **1150**;
>   `#### Prueba de descifrado y restauración (VPS desechable)` pasó de la 1108 a la **1171**).
>   `git diff --quiet 114453e HEAD --` sobre `scripts/retiro-prueba.sh`, `tests/retiro-prueba{,-muestra,-aislamiento}.bats`,
>   `tests/retiro-prueba-ayudante.bash`, `tests/stubs/retiro-rclone` y sobre todos los `.bats`/ayudantes que corren los
>   verdes (`retiro-no-interferencia`, `documentacion-desfasada`, `gitignore`, `tenants-host`, `separacion-entidades`,
>   `respaldos-rol`, `acciones-retiro-{volcado,verificar,borrar,lib}`, `tests/retiro-ayudante.bash`): sale 0.
> - Por eso: (1) todo conteo o lista de commits sobre un rango `base..HEAD` se adapta a los **commits propios del carril**
>   con `git rev-list --first-parent --no-merges 911067d..HEAD`, que da exactamente
>   `114453e 4800e4f ca4d775 36b72dc b7a753f 59801b0 2aef3c1` (7); (2) los rojos por `git checkout <padre> -- <archivos>`
>   de las Tareas 1–4 siguen valiendo tal cual (esos archivos no cambiaron en los merges); (3) **el rojo de la Tarea 5 ya
>   no puede usar `git checkout 4800e4f -- README.md`** (revertiría también el README de #73/#86): lo reconstruye un bloque
>   python que deshace solo la línea de la Tarea 5 (nueva → vieja, exactamente una vez) y se restaura con
>   `git checkout HEAD -- README.md`.
> - Commits del carril y su tarea (todos ya hechos; r7 no commitea): `2aef3c1` Tarea 1 · `59801b0` Tarea 2 · `b7a753f`
>   Tarea 3 · `36b72dc` Tarea 0b · `ca4d775` Tarea 3 (título) · `4800e4f` Tarea 4 · `114453e` Tarea 5 (línea del README).
> - **Rojo t4 de r6, expectativa corregida:** r6 esperaba que con `scripts/retiro-prueba.sh` en `ca4d775` fallaran exactamente
>   4 `@test`; fallaron 5 (también `prueba: un volcado alterado en R2 → huella_distinta; …`, en
>   `tests/retiro-prueba.bats:93`, `status` ≠ 1), y su guion lo anotó en `reporte.md`. Lo mismo quedó registrado en r5
>   (`tenant-volcado-prueba-r5/verificacion.txt:233`): es estable, no intermitente. r7 espera esos **5** (los cuatro de r6 más
>   ese) y que «la orden existe» pase. La causa exacta de ese quinto fallo con el script del padre no se diagnosticó (no
>   afecta al verde: con HEAD los 20 pasan en r5 y r6).
> - **Tarea 0b:** la compuerta de entrega toma el primer número del encabezado (`## Tarea 0b` cuenta como tarea 0) y r6 no
>   tenía verde con tarea 0. r7 lo registra con `verificar.sh … 0` (bloque 0 del guion).
> - **Base de la revisión: `0f91deb2577b05f4838f70744c796d367fce0c9c`** (`HEAD^2`, la punta de `main` que entró en
>   `17d078c`). Motivo: con base = HEAD, `revisar` corta en la compuerta mecánica («No hay cambios desde la base: nada que
>   revisar», `claude-arquitecto.sh:1098-1100`), porque r7 no commitea; con base `911067d`, el diff mete los 45 archivos de
>   #73/#86, ajenos al carril. `git diff 0f91deb HEAD` es exactamente lo que el PR #83 lleva a `main` (sin archivos de otros
>   PRs): los 7 archivos de este carril más los de los carriles anteriores del mismo PR (`tenant-volcado-retiro*`: rol
>   `tenants_host`, `retiro-llavero`, sus tests), ya revisados en sus slugs y Fuera de alcance aquí. Como hay código en ese
>   diff, la compuerta exige los dos escáneres con salida 0: los corre el guion (tarea final).
>   El arquitecto sella con
>   `ARQ_CRITICA_PLAN=0 bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-tenant-volcado tenant-volcado-prueba-r7 0f91deb2577b05f4838f70744c796d367fce0c9c`
>   (el sha completo: `revisar` exige 40 hex en `base.txt`). El constructor no toca `base.txt`.
> - **Constructor (opción B):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-tenant-volcado tenant-volcado-prueba-r7`.
>   Solo bloques `guion … fase=shell`; no hay bloques `codigo`; nunca MiniMax. Un bloque que sale ≠ 0 escribe `bloqueo.md`
>   y para; el registro y la reanudación los hace el arquitecto.
> - Antes de cada `verificar.sh` pesado, fuera de él: `~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true`.
> - Si `verificacion.txt` de r7 tiene un bloque VERIFICAR inicio sin su fin, NO se toca: `bloqueo.md` y PARA.
> - No se borra ni se toca ningún `verificacion.txt`, espejo, `reporte.md`, `bloqueo.md` ni `revision-*.md` de r6 ni de
>   los slugs anteriores.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local
> solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los
> builds los corre el CI del PR, que es la evidencia del final.

Repo: `infra-contabo` (Hefesto, cuenta personal; nunca Graneros). Worktree:
`/home/cesar/ai-worktrees/infra-contabo-tenant-volcado`, rama `feature/tenant-volcado-retiro`.

El diseño del carril (pedido, Diagnóstico, Decisiones del arquitecto, Contrato de salida y regla de los simulados) es el
de r5/r6 sin cambios: `.superpowers/minimax/tenant-volcado-prueba-r6/plan.md` (secciones «Diagnóstico» a «Regla para
todo simulado que registre argv») y el texto completo de tests y código en HEAD y en el plan de r5. r7 no lo reescribe.
En resumen: `scripts/retiro-prueba.sh {probar <id> <fecha>|muestra [N]}` prueba, solo en el VPS desechable de
restauración, que los volcados de retiro en R2 (`hefesto-retiro`) tienen la huella del manifiesto, se descifran con la
identidad dedicada `prueba-retiro` en streaming (nunca a disco) y su contenido coincide con el manifiesto; avisa solo el
estado.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No.** r7 es solo re-evidencia: no escribe código. (El script del carril, ya hecho, es un script
lineal de comprobaciones con un motivo de salida por comprobación; un Chain of Responsibility formal no agrega nada en bash.)

## Tarea 0b: `bloqueo.md` de r2 fuera del índice (r7: re-evidencia, ahora con verde de tarea 0)

Ya commiteada en `36b72dc` (solo borra del índice `.superpowers/minimax/tenant-volcado-prueba-r2/bloqueo.md`). Verde
(bloque 0 del guion; comando liviano de git, sin carga-segura):
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-prueba-r7 0 'test -z "$(git -c core.excludesFile=/dev/null ls-files -ci --exclude-standard)" && test -z "$(git ls-files -- .superpowers)" && ! git cat-file -e HEAD:.superpowers/minimax/tenant-volcado-prueba-r2/bloqueo.md 2> /dev/null'` → 0.
El verde `t3b` de la Tarea 3 corre además `tests/gitignore.bats` completo (3 tests).

## Tarea 1: `scripts/retiro-prueba.sh probar`, ayudante de tests y descarga en el stub (r7: re-evidencia)

Implementada en `2aef3c1`. Sin cambios ni commit en r7. `tests/retiro-prueba.bats`: 12 tests (`bats --count`).

Verificación:
- Rojo (script fuera del árbol y el stub en `911067d`, padre de `2aef3c1`; tests en HEAD; restaurar en el mismo bloque):
  `bash $S/verificar.sh tenant-volcado-prueba-r7 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'`
- Rojo del stub (script en HEAD, SOLO el stub en `911067d`), debe salir `descarga_fallida` (si no, reporte.md):
  `bash $S/verificar.sh tenant-volcado-prueba-r7 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t1d -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'`
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r7 1 '~/bin/carga-segura tenant-volcado-prueba-r7-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'` → 0.
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r7 1 '~/bin/carga-segura tenant-volcado-prueba-r7-t1 -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'` → 0.
- Verde, regresión del stub: `bash $S/verificar.sh tenant-volcado-prueba-r7 1 '~/bin/carga-segura tenant-volcado-prueba-r7-t1b -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-volcado.bats'` → 0.
- Comprobación previa a `t1c`: los usuarios de `preparar_retiro` fuera de `retiro-prueba*` son exactamente
  `acciones-retiro-{borrar,lib,verificar,volcado}.bats` (comprobado en `17d078c` con `git grep -l`).
- Verde, resto de usuarios del stub: `bash $S/verificar.sh tenant-volcado-prueba-r7 1 '~/bin/carga-segura tenant-volcado-prueba-r7-t1c -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats'` → 0.

## Tarea 2: `muestra`, resumen y aviso de estado (r7: re-evidencia)

Implementada en `59801b0`. Sin cambios ni commit en r7. `tests/retiro-prueba-muestra.bats`: 8 tests.

Verificación:
- Rojo (`scripts/retiro-prueba.sh` en `2aef3c1`, padre de `59801b0`; tests en HEAD):
  `bash $S/verificar.sh tenant-volcado-prueba-r7 2 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'`
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r7 2 '~/bin/carga-segura tenant-volcado-prueba-r7-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'` → 0.
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r7 2 '~/bin/carga-segura tenant-volcado-prueba-r7-t2 -- shellcheck -x scripts/retiro-prueba.sh'` → 0.

## Tarea 3: aislamiento del carril y README (r7: re-evidencia)

Implementada en `b7a753f` y `ca4d775`. Sin cambios ni commit en r7. `tests/retiro-prueba-aislamiento.bats`: 4 tests.

Verificación:
- Rojo (el test en `36b72dc`, padre de `ca4d775`, con el título viejo; `git diff --stat` contra HEAD:
  `1 insertion(+), 1 deletion(-)`, comprobado), debe fallar solo la prueba 1:
  `bash $S/verificar.sh tenant-volcado-prueba-r7 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'`
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r7 3 '~/bin/carga-segura tenant-volcado-prueba-r7-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'` → 0.
- Verde, README e índice: `bash $S/verificar.sh tenant-volcado-prueba-r7 3 '~/bin/carga-segura tenant-volcado-prueba-r7-t3b -- env PATH=/usr/bin:$PATH bats tests/documentacion-desfasada.bats tests/gitignore.bats'` → 0.
- Rojo de mutación (después de los verdes; `printf '# %s\n' "carga-""segura" >> tests/retiro-prueba-ayudante.bash`, restaurado
  en el mismo bloque), debe fallar solo la prueba 1:
  `bash $S/verificar.sh tenant-volcado-prueba-r7 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t3c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'`

## Tarea 4: endurecimiento tras la crítica de Codex (r7: re-evidencia)

Implementada en `4800e4f`. Sin cambios ni commit en r7.

Verificación:
- Rojo (`scripts/retiro-prueba.sh` en `ca4d775`, padre de `4800e4f`; tests en HEAD). Deben fallar exactamente 5 `@test`:
  `el bucket de la credencial es exactamente`, `las bases son exactamente wordpress y odoo`,
  `se borran aunque la prueba se omita`, `se borran aunque la muestra se omita` y `un volcado alterado en R2` (ver la nota
  de arriba); «la orden existe» pasa. Si no, reporte.md:
  `bash $S/verificar.sh tenant-volcado-prueba-r7 4 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t4 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats'`
- Rojo de mutación (script en `2aef3c1`, sin `muestra`), debe fallar `not ok 1` (`bats --count -f "orden existe"` = 1):
  `bash $S/verificar.sh tenant-volcado-prueba-r7 4 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t4b -- env PATH=/usr/bin:$PATH bats -f "orden existe" tests/retiro-prueba-muestra.bats'`
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r7 4 '~/bin/carga-segura tenant-volcado-prueba-r7-t4 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats'` → 0.
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r7 4 '~/bin/carga-segura tenant-volcado-prueba-r7-t4 -- shellcheck -x scripts/retiro-prueba.sh'` → 0.
- Verde, aislamiento: `bash $S/verificar.sh tenant-volcado-prueba-r7 4 '~/bin/carga-segura tenant-volcado-prueba-r7-t4c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'` → 0.

## Tarea 5: el README nombra el plan de la prueba de descifrado (r7: re-evidencia)

Implementada en `114453e` (una línea de `README.md`). Sin cambios ni commit en r7. En HEAD la línea es la **1150**:

```
  solo en el VPS desechable de restauración (plan `tenant-volcado-prueba`; ver «Prueba de descifrado y restauración (VPS desechable)»).
```

y `grep -cF tenant-volcado-prueba README.md` = 1 (comprobado). Queda fuera de `seccion_readme` de
`tests/retiro-prueba-aislamiento.bats` (empieza en la 1171).

Verificación:
- Rojo: un bloque python deshace solo esa línea (nueva → `  solo en el VPS desechable de restauración (ver «Prueba de
  descifrado y restauración (VPS desechable)»).`, exige la nueva exactamente una vez y la vieja ausente); después
  `git diff --stat HEAD -- README.md` = `1 insertion(+), 1 deletion(-)` y `grep -cF tenant-volcado-prueba README.md` = 0.
  Debe fallar con `falta en README: tenant-volcado-prueba` (si no, reporte.md). Se restaura con `git checkout HEAD -- README.md`
  en el mismo bloque (también por `trap`). No se usa `git checkout 4800e4f -- README.md`: revertiría el README de #73/#86.
  `bash $S/verificar.sh tenant-volcado-prueba-r7 5 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t5 -- env PATH=/usr/bin:$PATH bats -f "README: contrato del retiro" tests/retiro-no-interferencia.bats'`
- Verdes, con HEAD intacto:
  - `bash $S/verificar.sh tenant-volcado-prueba-r7 5 '~/bin/carga-segura tenant-volcado-prueba-r7-t5 -- env PATH=/usr/bin:$PATH bats -f "README: contrato del retiro" tests/retiro-no-interferencia.bats'` → 0 (mismo comando que el rojo).
  - `bash $S/verificar.sh tenant-volcado-prueba-r7 5 '~/bin/carga-segura tenant-volcado-prueba-r7-t5b -- env PATH=/usr/bin:$PATH bats tests/retiro-no-interferencia.bats tests/retiro-prueba-aislamiento.bats tests/documentacion-desfasada.bats'` → 0.
  - `bash $S/verificar.sh tenant-volcado-prueba-r7 5 '~/bin/carga-segura tenant-volcado-prueba-r7-t5c -- env PATH=/usr/bin:$PATH bats -f "^README: " tests/tenants-host.bats tests/separacion-entidades.bats tests/respaldos-rol.bats'` → 0 (9 tests con ese filtro).
  Ninguno usa docker ni red (mismo análisis que r6, Tarea 5; esos archivos no cambiaron en los merges).

## Final

```
bash $S/verificar.sh tenant-volcado-prueba-r7 final '~/bin/carga-segura tenant-volcado-prueba-r7-final -- red-team-fuzzer .'
bash $S/verificar.sh tenant-volcado-prueba-r7 final '~/bin/carga-segura tenant-volcado-prueba-r7-final -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh tenant-volcado-prueba-r7 final '~/bin/carga-segura tenant-volcado-prueba-r7-final -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'
```

- Los corre el guion, envueltos en carga-segura, uno a la vez. universal-pattern-detector no analiza nada aquí y su verde
  no cuenta como evidencia (la evidencia es el shellcheck). Un hallazgo preexistente fuera de los 7 archivos del carril
  (incluidos los que trajeron #73/#86) no se corrige: se anota con archivo:línea en reporte.md.
- Cierre del guion: árbol limpio, HEAD sigue en `17d078c` (`git rev-list --count 17d078c..HEAD` = 0) y los commits propios
  del carril siguen siendo los 7 de arriba (`git rev-list --first-parent --no-merges 911067d..HEAD`).
- La suite bats completa, `make shellcheck` y `make secretos` del repo entero los corre el CI del PR.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto, fuera del guion (no está en ningún bloque `guion`; `construir-b.py` no lo ve). Requisito: el HEAD
local (`17d078c`) tiene que estar empujado en `feature/tenant-volcado-retiro` (al redactar, la referencia local
`origin/feature/tenant-volcado-retiro` apuntaba a `b511572`; sin red no se comprobó el remoto). El comando exige
`headRefOid` = HEAD local:

```
bash $S/verificar.sh tenant-volcado-prueba-r7 final 'P=83 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic):
«skipping» no vale para ninguno. No cortar este comando a mitad (eso dejó abierto el bloque de r6); si hay que
interrumpirlo, se rehace con otro slug.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-tenant-volcado`. Antes de empezar: HEAD = `17d078c` y árbol
  limpio (bloque 0 del guion).
- **Sin commits y sin cambios.** Los únicos cambios al árbol son los `git checkout <padre> -- <archivos>` de los rojos de
  las Tareas 1–4, el `mv` del rojo de la Tarea 1, la mutación del ayudante (Tarea 3) y la línea deshecha del README
  (Tarea 5), todos restaurados en el mismo bloque. Nunca `git add`, `commit`, `reset`, `stash`, cambio de rama, merge,
  rebase, push ni PR.
- **Prohibido** exportar, subir o tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO`.
- Los comandos pesados van envueltos en `~/bin/carga-segura`, uno por comando simple, sin anidar; antes de cada
  `verificar.sh` pesado, la espera `~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true`.
- **No editar** ningún `verificacion.txt` a mano, ni este plan, ni nada de r6 o slugs anteriores, ni `~/.claude/skills/**`,
  ni `base.txt`, ni ningún espejo.
- Nada contra producción ni el host: ni `make apply`, `make check`, ssh, docker (ni local), systemctl; nada bajo
  `/etc/hefesto`, `/run/retiro-prueba` ni `~/.config/hefesto`.
- Sin secretos: no leer `.env`, no descifrar sops, no imprimir tokens.

## Límites del constructor

- **Motor de pruebas: bats** (`env PATH=/usr/bin:$PATH bats <archivo>`, envuelto en `~/bin/carga-segura`).
- **(a)** Prohibido `docker` contra el daemon real, `nsenter` o leer `/proc/<pid>/{environ,cmdline}` ajenos. El `docker`
  de los tests es un stub. No hay `## Docker permitido`.
- **(b)** Prohibido leer entornos de otros procesos, `.env`, sops, `~/.config/hefesto/**`, `/etc/respaldos/**`,
  `/etc/hefesto/**`, tokens de `gh`/Cloudflare/R2 o llaves SSH.
- **(c)** Solo `verificar.sh tenant-volcado-prueba-r7 …` escribe `verificacion.txt` (de solo anexar).
- **(d)** Bloque VERIFICAR abierto en `verificacion.txt`: no tocarlo, `bloqueo.md` y parar.
- **(e)** Prohibido `gh`, `gh pr checks`, `gh run` y todo el final remoto (lo corre el arquitecto).
- **Salida por bloqueo:** `.superpowers/minimax/tenant-volcado-prueba-r7/bloqueo.md` (tarea, comando, salida exacta,
  regla), sin commitearlo (`.superpowers/` está ignorado; nunca `git add -f`).

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-tenant-volcado tenant-volcado-prueba-r7`
(cada bloque con `bash -euo pipefail` en el worktree; `$S` y `$SLUG` vienen en el entorno). Cada rojo: `set +e`, la línea
literal `verificar.sh … --rojo`, `rc=$?`, `set -e`, restauración y recién ahí `test "$rc" = 0` (así un rojo que no sale
rojo, o un `verificar.sh` que se niega, nunca deja el árbol sucio; el `trap` cubre el corte del bloque). Los avisos «si
no sale así, reporte.md» leen el último bloque de `verificacion.txt` (solo lectura) y anexan a `reporte.md`.
Reanudación: `--desde K` con el índice del registro; los bloques de rojos no son reanudables a medias (ver sus notas).

```guion tarea=0 fase=shell
# no reanudable: si ya existe verificacion.txt de r7, este bloque para (re-sellar con otro slug o --desde 1).
if [ -e ".superpowers/minimax/$SLUG/verificacion.txt" ]; then
  echo "ya existe verificacion.txt de $SLUG: no se toca (re-sellar con otro slug)"
  exit 1
fi
make hooks
test "$(git config --get core.hooksPath)" = .githooks
if [ "$(git rev-parse HEAD)" != "$(git rev-parse 17d078c)" ]; then
  echo "HEAD no es 17d078c (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
git cat-file -e '911067d^{commit}'
test "$(git rev-parse HEAD^1)" = "$(git rev-parse b511572)"
test "$(git rev-parse HEAD^2)" = "$(git rev-parse 0f91deb)"
test "$(git rev-parse b511572^1)" = "$(git rev-parse 114453e)"
test "$(git rev-parse 114453e^)" = "$(git rev-parse 4800e4f)"
test "$(git rev-parse 4800e4f^)" = "$(git rev-parse ca4d775)"
test "$(git rev-parse ca4d775^)" = "$(git rev-parse 36b72dc)"
test "$(git rev-parse 36b72dc^)" = "$(git rev-parse b7a753f)"
test "$(git rev-parse 59801b0^)" = "$(git rev-parse 2aef3c1)"
test "$(git rev-parse 2aef3c1^)" = "$(git rev-parse 911067d)"
propios=$(git rev-list --first-parent --no-merges 911067d..HEAD | git log --no-walk=unsorted --stdin --format=%h --abbrev=7 | tr '\n' ' ')
test "$propios" = "114453e 4800e4f ca4d775 36b72dc b7a753f 59801b0 2aef3c1 "
git diff --quiet 114453e HEAD -- scripts/retiro-prueba.sh tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats tests/retiro-prueba-aislamiento.bats tests/retiro-prueba-ayudante.bash tests/stubs/retiro-rclone
git diff --quiet 114453e HEAD -- tests/retiro-no-interferencia.bats tests/documentacion-desfasada.bats tests/gitignore.bats tests/tenants-host.bats tests/separacion-entidades.bats tests/respaldos-rol.bats tests/retiro-ayudante.bash
git diff --quiet 114453e HEAD -- tests/acciones-retiro-volcado.bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats
test -z "$(git status --short -- . ':!.superpowers')"
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-prueba-r7 0 'test -z "$(git -c core.excludesFile=/dev/null ls-files -ci --exclude-standard)" && test -z "$(git ls-files -- .superpowers)" && ! git cat-file -e HEAD:.superpowers/minimax/tenant-volcado-prueba-r2/bloqueo.md 2> /dev/null'
```

```guion tarea=1 fase=shell
# no reanudable a medias: si se cortó, comprobar que scripts/retiro-prueba.sh.fuera no existe y el árbol está limpio.
test -z "$(git status --short -- . ':!.superpowers')"
restaurar_t1() {
  if [ -e scripts/retiro-prueba.sh.fuera ]; then mv scripts/retiro-prueba.sh.fuera scripts/retiro-prueba.sh; fi
  git checkout HEAD -- tests/stubs/retiro-rclone
}
trap restaurar_t1 EXIT
mv scripts/retiro-prueba.sh scripts/retiro-prueba.sh.fuera
git checkout 911067d -- tests/stubs/retiro-rclone
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
set +e
bash $S/verificar.sh tenant-volcado-prueba-r7 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'
rc=$?
set -e
restaurar_t1
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
test "$rc" = 0
```

```guion tarea=1 fase=shell
# no reanudable a medias: si se cortó, git checkout HEAD -- tests/stubs/retiro-rclone y árbol limpio antes de --desde.
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- tests/stubs/retiro-rclone' EXIT
git checkout 911067d -- tests/stubs/retiro-rclone
test "$(git diff --name-only HEAD)" = tests/stubs/retiro-rclone
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
set +e
bash $S/verificar.sh tenant-volcado-prueba-r7 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t1d -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'
rc=$?
set -e
git checkout HEAD -- tests/stubs/retiro-rclone
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
test "$rc" = 0
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *descarga_fallida* ]]; then
  printf '%s\n' "- Tarea 1, rojo t1d: la salida no contiene descarga_fallida (falló por otra causa; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=1 fase=shell
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 1 '~/bin/carga-segura tenant-volcado-prueba-r7-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 1 '~/bin/carga-segura tenant-volcado-prueba-r7-t1 -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 1 '~/bin/carga-segura tenant-volcado-prueba-r7-t1b -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-volcado.bats'
usuarios=$(git grep -l 'preparar_retiro' -- 'tests/*.bats' | grep -v '^tests/retiro-prueba' | LC_ALL=C sort | tr '\n' ' ')
if [ "$usuarios" != "tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats " ]; then
  echo "usuarios de preparar_retiro distintos de t1b+t1c (hay que sumarlos a t1c y re-sellar): $usuarios"
  exit 1
fi
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 1 '~/bin/carga-segura tenant-volcado-prueba-r7-t1c -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
# no reanudable a medias: si se cortó, git checkout HEAD -- scripts/retiro-prueba.sh y árbol limpio antes de --desde.
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- scripts/retiro-prueba.sh' EXIT
git checkout 2aef3c1 -- scripts/retiro-prueba.sh
test "$(git diff --name-only HEAD)" = scripts/retiro-prueba.sh
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
set +e
bash $S/verificar.sh tenant-volcado-prueba-r7 2 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'
rc=$?
set -e
git checkout HEAD -- scripts/retiro-prueba.sh
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
test "$rc" = 0
```

```guion tarea=2 fase=shell
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 2 '~/bin/carga-segura tenant-volcado-prueba-r7-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 2 '~/bin/carga-segura tenant-volcado-prueba-r7-t2 -- shellcheck -x scripts/retiro-prueba.sh'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=3 fase=shell
# no reanudable a medias: si se cortó, git checkout HEAD -- tests/retiro-prueba-aislamiento.bats antes de --desde.
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- tests/retiro-prueba-aislamiento.bats' EXIT
git checkout 36b72dc -- tests/retiro-prueba-aislamiento.bats
test "$(git diff --name-only HEAD)" = tests/retiro-prueba-aislamiento.bats
git diff --stat HEAD -- tests/retiro-prueba-aislamiento.bats | grep -qF '1 insertion(+), 1 deletion(-)'
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
set +e
bash $S/verificar.sh tenant-volcado-prueba-r7 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'
rc=$?
set -e
git checkout HEAD -- tests/retiro-prueba-aislamiento.bats
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
test "$rc" = 0
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
otras=$(printf '%s\n' "$b" | awk '/^not ok [2-9]/{c++} END{print c+0}')
if [[ $b != *"not ok 1 "* || $otras != 0 ]]; then
  printf '%s\n' "- Tarea 3, rojo t3: no falló solo la prueba 1 (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=3 fase=shell
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 3 '~/bin/carga-segura tenant-volcado-prueba-r7-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 3 '~/bin/carga-segura tenant-volcado-prueba-r7-t3b -- env PATH=/usr/bin:$PATH bats tests/documentacion-desfasada.bats tests/gitignore.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=3 fase=shell
# no reanudable a medias: si se cortó, git checkout -- tests/retiro-prueba-ayudante.bash antes de --desde.
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout -- tests/retiro-prueba-ayudante.bash' EXIT
printf '# %s\n' "carga-""segura" >> tests/retiro-prueba-ayudante.bash
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
set +e
bash $S/verificar.sh tenant-volcado-prueba-r7 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t3c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'
rc=$?
set -e
git checkout -- tests/retiro-prueba-ayudante.bash
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
test "$rc" = 0
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
otras=$(printf '%s\n' "$b" | awk '/^not ok [2-9]/{c++} END{print c+0}')
if [[ $b != *"not ok 1 "* || $otras != 0 ]]; then
  printf '%s\n' "- Tarea 3, rojo de mutación t3c: no falló solo la prueba 1 (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=4 fase=shell
# no reanudable a medias: si se cortó, git checkout HEAD -- scripts/retiro-prueba.sh antes de --desde.
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- scripts/retiro-prueba.sh' EXIT
git checkout ca4d775 -- scripts/retiro-prueba.sh
test "$(git diff --name-only HEAD)" = scripts/retiro-prueba.sh
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
set +e
bash $S/verificar.sh tenant-volcado-prueba-r7 4 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t4 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats'
rc=$?
set -e
git checkout HEAD -- scripts/retiro-prueba.sh
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
test "$rc" = 0
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
fallas=$(printf '%s\n' "$b" | awk '/^not ok /')
nf=$(printf '%s\n' "$fallas" | awk 'NF{c++} END{print c+0}')
esperado=1
for t in 'el bucket de la credencial es exactamente' 'las bases son exactamente wordpress y odoo' \
  'se borran aunque la prueba se omita' 'se borran aunque la muestra se omita' 'un volcado alterado en R2'; do
  if [[ $fallas != *"$t"* ]]; then esperado=0; fi
done
if [[ $fallas == *'orden existe'* || $nf != 5 ]]; then esperado=0; fi
if [[ $esperado != 1 ]]; then
  printf '%s\n' "- Tarea 4, rojo t4: no fallaron exactamente los cinco @test esperados (bucket, bases, restos ×2 y volcado alterado; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=4 fase=shell
# no reanudable a medias: si se cortó, git checkout HEAD -- scripts/retiro-prueba.sh antes de --desde.
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- scripts/retiro-prueba.sh' EXIT
git checkout 2aef3c1 -- scripts/retiro-prueba.sh
test "$(git diff --name-only HEAD)" = scripts/retiro-prueba.sh
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
set +e
bash $S/verificar.sh tenant-volcado-prueba-r7 4 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t4b -- env PATH=/usr/bin:$PATH bats -f "orden existe" tests/retiro-prueba-muestra.bats'
rc=$?
set -e
git checkout HEAD -- scripts/retiro-prueba.sh
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
test "$rc" = 0
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *"not ok 1 "* ]]; then
  printf '%s\n' "- Tarea 4, rojo de mutación t4b: «la orden existe» no falló con el script de 2aef3c1 (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=4 fase=shell
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 4 '~/bin/carga-segura tenant-volcado-prueba-r7-t4 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats'
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 4 '~/bin/carga-segura tenant-volcado-prueba-r7-t4 -- shellcheck -x scripts/retiro-prueba.sh'
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 4 '~/bin/carga-segura tenant-volcado-prueba-r7-t4c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=5 fase=shell
# no reanudable a medias: si se cortó, git checkout HEAD -- README.md y árbol limpio antes de --desde.
test -z "$(git status --short -- . ':!.superpowers')"
test "$(grep -cF 'tenant-volcado-prueba' README.md)" = 1
trap 'git checkout HEAD -- README.md' EXIT
python3 - <<'PY'
p = "README.md"
t = open(p, encoding="utf-8").read()
vieja = "  solo en el VPS desechable de restauración (ver «Prueba de descifrado y restauración (VPS desechable)»).\n"
nueva = "  solo en el VPS desechable de restauración (plan `tenant-volcado-prueba`; ver «Prueba de descifrado y restauración (VPS desechable)»).\n"
if t.count(nueva) != 1 or vieja in t:
    raise SystemExit("README.md no tiene la línea de la Tarea 5 exactamente una vez (o ya tiene la vieja)")
open(p, "w", encoding="utf-8").write(t.replace(nueva, vieja))
PY
test "$(git diff --name-only HEAD)" = README.md
git diff --stat HEAD -- README.md | grep -qF '1 insertion(+), 1 deletion(-)'
test "$(grep -cF 'tenant-volcado-prueba' README.md)" = 0
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
set +e
bash $S/verificar.sh tenant-volcado-prueba-r7 5 --rojo '~/bin/carga-segura tenant-volcado-prueba-r7-t5 -- env PATH=/usr/bin:$PATH bats -f "README: contrato del retiro" tests/retiro-no-interferencia.bats'
rc=$?
set -e
git checkout HEAD -- README.md
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
test "$rc" = 0
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *"not ok 1 "* || $b != *'falta en README: tenant-volcado-prueba'* ]]; then
  printf '%s\n' "- Tarea 5, rojo t5: no falló con «falta en README: tenant-volcado-prueba» (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=5 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 5 '~/bin/carga-segura tenant-volcado-prueba-r7-t5 -- env PATH=/usr/bin:$PATH bats -f "README: contrato del retiro" tests/retiro-no-interferencia.bats'
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 5 '~/bin/carga-segura tenant-volcado-prueba-r7-t5b -- env PATH=/usr/bin:$PATH bats tests/retiro-no-interferencia.bats tests/retiro-prueba-aislamiento.bats tests/documentacion-desfasada.bats'
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 5 '~/bin/carga-segura tenant-volcado-prueba-r7-t5c -- env PATH=/usr/bin:$PATH bats -f "^README: " tests/tenants-host.bats tests/separacion-entidades.bats tests/respaldos-rol.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 final '~/bin/carga-segura tenant-volcado-prueba-r7-final -- red-team-fuzzer .'
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 final '~/bin/carga-segura tenant-volcado-prueba-r7-final -- universal-pattern-detector --with-semgrep .'
~/bin/carga-segura tenant-volcado-prueba-r7-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r7 final '~/bin/carga-segura tenant-volcado-prueba-r7-final -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-parse HEAD)" = "$(git rev-parse 17d078c)"
test "$(git rev-list --count 17d078c..HEAD)" = 0
propios=$(git rev-list --first-parent --no-merges 911067d..HEAD | git log --no-walk=unsorted --stdin --format=%h --abbrev=7 | tr '\n' ' ')
test "$propios" = "114453e 4800e4f ca4d775 36b72dc b7a753f 59801b0 2aef3c1 "
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/tenant-volcado-prueba-r7/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de tenant-volcado-prueba-r7 (2026-12-04 06:06, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> Sin objeciones. Revisé el plan completo, `construir-b.py`, `verificar.sh`, el `Makefile`, `README.md` y los `.bats` que cita.
>
> - **Comandos del guion:** los que pasan por `verificar.sh` en los bloques 0–5 y en el final son idénticos, byte a byte, a los del cuerpo del plan (tareas 0b y 1–5, y la sección Final). El final remoto no aparece en ningún bloque `guion`.
> - **Rojos:**
>   - `--rojo` invierte la salida (`verificar.sh:181-185`), así que `test "$rc" = 0` después de restaurar es correcto.
>   - En la Tarea 5, `tests/retiro-no-interferencia.bats:82-83` busca la cadena literal `tenant-volcado-prueba` y emite `falta en README: tenant-volcado-prueba`. En el README esa cadena aparece una sola vez, en la línea 1150, y el bloque python la quita sin tocar lo que trajeron #73 y #86.
>   - Los cinco `@test` esperados en t4 y «orden existe» de t4b existen con esos títulos (`tests/retiro-prueba.bats:88,252,260,301` y `tests/retiro-prueba-muestra.bats:142,148`). Con `-f`, t4b corre un solo test, numerado 1.
> - **Restauraciones:** cada bloque que modifica el árbol tiene `trap` y una restauración explícita antes de `test "$rc"`. La mutación de la Tarea 3 se restaura desde el índice, que está limpio porque el bloque lo exige al empezar.
> - **Final:** en r6 los escáneres analizaron el diff contra el merge-base. Con `main` mezclado, ese diff es el contenido del PR #83 (inferencia: no lo comprobé contra el código de los escáneres).
> - **Docker, red, secretos y servidores reales:** ningún comando del guion los usa. El final remoto lo corre el arquitecto, fuera del guion. `make hooks` solo hace `git config core.hooksPath .githooks` (`Makefile:60-61`).
> - **Lo que no pude comprobar con solo lectura:** ascendencia de commits, `tests/stubs/retiro-rclone` en `911067d` y el remoto. El bloque 0 comprueba lo primero con `git rev-parse` y se detiene si falla. Lo segundo ya funcionó así en r6, y esos archivos no cambiaron.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones. Base 0f91deb (main que entró en el merge 17d078c): el diff es lo que #83 lleva a main; con base HEAD no habría nada que revisar.

## Fuera de alcance

- Cualquier cambio de código, stubs, tests, README u otra documentación, y cualquier commit: r7 solo re-evidencia.
- Diagnosticar por qué `prueba: un volcado alterado en R2 …` falla con el script de `ca4d775` (rojo t4): se registra, no
  se investiga.
- Los archivos que trajeron #73 y #86 (`git diff --name-only 114453e HEAD`, salvo la línea de la Tarea 5 del README) y los
  de los carriles anteriores del PR #83 que aparecen en `git diff 0f91deb HEAD` fuera de los 7 archivos de este carril.
- Mezclar `main` otra vez, rebasar, resolver conflictos del PR #83, push, PR o merge desde el guion (el push de `17d078c`,
  si falta, lo hace el arquitecto antes del final remoto).
- Pendientes conocidos de r5/r6, sin cambios: nombres de primer nivel de `archivos/` que escapen
  `tar -tv --quoting-style=escape` (slug `tenant-volcado-prueba-tar-nombres`) y el `*.partial` del `rclone` real en `trabajo/`.
- La tarea que invoca el script desde `make restauracion-vps` (carril `restauracion-app-viva`); unidades, timer, usuario,
  rol o tarea en Contabo o en el Xeon; identidad persistente; token R2 de solo lectura, identidad `prueba-retiro` y
  `make retiro-reenvolver` (runbook de César).
- Borrar o editar la evidencia de r6 o de slugs anteriores (verificacion.txt, espejos, reportes, bloqueos, revisiones).

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
