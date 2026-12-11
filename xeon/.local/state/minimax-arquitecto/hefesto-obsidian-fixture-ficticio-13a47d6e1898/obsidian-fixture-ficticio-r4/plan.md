# Plan: obsidian-fixture-ficticio-r4 (solo evidencia; sin cambios de código; r3 con el rojo corregido)

Repo `Hefesto-spa/hefesto-scaffold`, worktree `~/ai-worktrees/hefesto-obsidian-fixture-ficticio`, rama
`fix/obsidian-fixture-ficticio`, base `c4830398` (origin/develop).

## Crítica del plan: Codex (agy sin sesión, 4-dic); ARQ_CRITICA_PLAN=0 por excepción de Brain. Veredicto literal de r3 en `.superpowers/minimax/obsidian-fixture-ficticio-r3/critica-codex-20261204-r3.md` (respuesta abajo); el de r4, en `.superpowers/minimax/obsidian-fixture-ficticio-r4/critica-codex-20261204-r4.md`.

## Respuesta a la crítica de Codex de r4 (4-dic, una pasada, `CRITICA: OBJECIONES`, 10 puntos)

1. Archivo de crítica r4 ausente: INCORPORADA (existe, con el veredicto literal).
2. T1.2 cita evidencia de r1 en `.superpowers/` (ignorado por git): INCORPORADA. Retirado; el rojo es T1.3, reproducido ahora.
3, 4, 5 y 6. Guardián por blobs/symlinks/multilínea, caso sin `duenos`, expectativas derivadas de `Dominio`, diff exacto:
   RECHAZADAS (las mismas que r3 4–7). Son cambios de código o de diseño y no caben en un plan solo de evidencia.
   El contenido lo juzga `revisar`.
7. gitleaks: INCORPORADA en parte. El segundo escaneo usa una configuración explícita que solo extiende las reglas por
   defecto. Ensayado: «2 commits scanned… no leaks found», salida 0. `gitleaks dir .` local queda RECHAZADO porque
   recorrería `vendor/` y archivos sin versionar que el CI no tiene. El job remoto «Secretos (gitleaks)», que corre
   `dir .` y `git`, es parte del final remoto.
8. Flaky: RECHAZADA. Se corre una vez; si falla, es bloqueo y va a un r5 que vuelve determinista el temporal.
9. Exigir cero warnings y el resumen exacto: RECHAZADA. Los warnings ya están en la base: los 3 tests del guardián
   salen como warnings en la sonda. El contrato del CI es la salida de Pest con `--fail-on-incomplete --fail-on-skipped`.
10. Remoto: INCORPORADA. Se comprueban como precondiciones el PR único abierto y `headRefOid` = HEAD antes de esperar,
   y la espera queda acotada a `timeout 7200`.

## Por qué r4 (4-dic)

r3 quedó sellado y corrió sus 14 comandos: 13 en verde y uno mal, el rojo de T1.3. En el worktree temporal, `vendor/`
enlazado por symlink hace que Pest tome como raíz el worktree original (la ruta real de `vendor/bin/pest`). El test
temporal queda fuera de `tests/` para `Pest.php` y corre sin `TestCase`. Por eso fallaron 3 tests con
`Call to undefined method Illuminate\Container\Container::basePath()`, el comando interno salió 0 y el bloque registró
`exit=0` (r3 `verificacion.txt:5-69`). r4 copia `vendor/` por hardlinks (`cp -al`) en un directorio temporal bajo
`/home/cesar/ai-worktrees`, el mismo sistema de archivos, y corre sin `cd` ni borrado recursivo.
Sonda previa, fuera de la evidencia: `Tests: 1 failed, 3 warnings (68 assertions)` y una sola línea `⨯`, la del
test «ningún archivo versionado de Hefesto…». Pest muestra los otros 3 como warnings y no como passed, y recorta el
nombre a 80 columnas. El control exige `1 failed`, una sola línea `⨯` y que sea la del test, por su prefijo.
El resto del plan es el de r3, con las evidencias repetidas bajo el slug r4.

## Respuesta a la crítica de Codex (4-dic, una pasada, `CRITICA: OBJECIONES`, 11 puntos)

1. Archivo de crítica ausente: INCORPORADA (ya existe, con el veredicto literal).
2. `--rojo` sale 0 cuando el comando interno falla (`verificar.sh:181-184`): INCORPORADA (T1.3 espera 0 y el bloque
   registra `exit=1`).
3. El rojo no identifica el test: INCORPORADA (exige `1 failed, 3 passed` y el nombre del test que falla).
4. Alcance dentro de los archivos (diff esperado exacto): RECHAZADA aquí. r3 es solo evidencia; el contenido de los
   hunks lo juzga `revisar` contra los planes r1/r2.
5, 6 y 7. Expectativas derivadas de `Dominio`, falta un caso sin `duenos` explícitos, guardián por blobs/symlinks/multilínea:
   RECHAZADAS aquí. Son cambios de código o de diseño (ya rechazados en r1/r2); van a otro rN si el coordinador lo pide.
8. gitleaks inefectivo (`.gitleaks.toml` allowlistea `tests/`): INCORPORADA. Final 1 corre el escaneo del historial de la
   rama con la configuración del CI y además con las reglas por defecto, sin la allowlist del repo.
9. Flaky aceptado con repetición: INCORPORADA. Se corre una sola vez; si falla, es bloqueo y va a un r4.
10. PHPStan de los cuatro archivos: RECHAZADA y declarada. `phpstan.neon` deja `tests/` fuera de la cobertura a propósito
   (comentario «Fuera de la cobertura, y sabido: `tests/`»). Los errores de `ObsidianSyncEscritorTest.php` son previos.
   Solo se analiza el guardián nuevo (T1.4).
11. Bloque remoto con marcador `P`: INCORPORADA. El PR se busca por rama (exactamente uno abierto) y `GH_TOKEN` va
   exportado en el entorno del shell, nunca en el texto del comando.

## Datos de cliente: no

## Diagnóstico (por qué r3)

- El código está completo: Tarea 1 (guardián) en `b80a4c88` y Tarea 2 (fixtures ficticios) en `3d3fb7e8`, según los
  planes sellados `obsidian-fixture-ficticio` (r1) y `obsidian-fixture-ficticio-r2`. El contenido (tabla de reemplazo,
  reglas, guardián) es el de esos planes; este no lo cambia.
- La evidencia de r2 no vale: el constructor recreó `verificacion.txt` (nació a las 03:44, en plena construcción), movió
  la rama con `git update-ref` (`a1521d87` → `3d3fb7e8`, mismo contenido) y registró un comando distinto del literal.
- Además, dos controles de r2 eran defectuosos: el 0b prohibía `file_get_contents` en el diff, pero el reemplazo obliga
  a tocar 4 líneas que lo contienen; y el paso 4 de la Tarea 1 y el 0b solo valían antes del commit. r3 los reescribe
  para que valgan sobre los commits.
- r3 la ejecuta el ARQUITECTO, de a un comando y en orden, desde un shell de fondo sin tope de tiempo. No hay
  constructor. Si una verificación falla por el código, se abre un r4 con constructor; no se arregla aquí.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: no hay código nuevo.

## Restricciones

- Nadie edita archivos versionados. `verificacion.txt` solo lo anexa `verificar.sh`. Prohibido `gh pr merge`, ni
  merge/push a develop o main; sin tags, Docker, `CARGA_MAX_*` ni `SKIP_PREPUSH_TESTS`.
- Todo comando con `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts;` en la misma línea.
- Saltos declarados: ninguno (se corre con uid distinto de 0).

## Tarea 1: el guardián es el de `b80a4c88` y está en verde de forma aislada

1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 1 'test "$(id -u)" -ne 0 && test "$(git -c core.fsmonitor=false rev-parse HEAD)" = "$(git -c core.fsmonitor=false rev-parse 3d3fb7e8)" && test "$(git -c core.fsmonitor=false rev-list --count c4830398..HEAD)" = 2 && test "$(git -c core.fsmonitor=false show --name-only --format= b80a4c88)" = "tests/Generador/SinNombresDeOtraEntidadTest.php" && test "$(git -c core.fsmonitor=false rev-parse HEAD:tests/Generador/SinNombresDeOtraEntidadTest.php)" = "$(git -c core.fsmonitor=false rev-parse b80a4c88:tests/Generador/SinNombresDeOtraEntidadTest.php)" && test -z "$(git -c core.fsmonitor=false status --porcelain --untracked-files=all)"'` → 0.
2. (Retirado en r4 por la objeción 2 de Codex: la evidencia de r1 vive en `.superpowers/`, ignorado por git, y no es verificable. El rojo vale por el paso 3, reproducido ahora.)
3. Rojo reproducido ahora, sobre `b80a4c88` (guardián con los fixtures viejos), en un worktree temporal desechable con
   el `vendor/` actual copiado por hardlinks (ver «Por qué r4»). El comando interno sale 1 SOLO si Pest falla con
   `1 failed`, hay una sola línea `⨯` y es la del test «ningún archivo versionado de Hefesto…». Con `--rojo`,
   `verificar.sh` sale 0 y el bloque registra `exit=1`:
   `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 1 --rojo 'd="$(mktemp -d -p /home/cesar/ai-worktrees .obsfix-rojo.XXXXXX)"; git -c core.fsmonitor=false worktree add -q --detach "$d/w" b80a4c88 && cp -al "$PWD/vendor" "$d/w/vendor" && o="$(env -C "$d/w" ~/bin/carga-segura obsfix-r4-rojo -- php -d memory_limit=1G vendor/bin/pest tests/Generador/SinNombresDeOtraEntidadTest.php --fail-on-incomplete --fail-on-skipped 2>&1)"; r=$?; printf "%s\n" "$o"; git -c core.fsmonitor=false worktree remove --force "$d/w"; rmdir "$d"; c="$(printf "%s\n" "$o" | sed "s/\x1b\[[0-9;]*m//g")"; if [ $r -ne 0 ] && printf "%s\n" "$c" | grep -qE "Tests: +1 failed," && test "$(printf "%s\n" "$c" | grep -c "⨯")" = 1 && printf "%s\n" "$c" | grep -qF "⨯ it ningún archivo versionado de Hefesto"; then exit 1; else exit 0; fi'` → 0 (rojo: el bloque registra `exit=1`).
4. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 1 '~/bin/carga-segura obsfix-r4-t1-stan -- vendor/bin/phpstan analyse --memory-limit=1G --no-progress tests/Generador/SinNombresDeOtraEntidadTest.php'` → 0.
5. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 1 'vendor/bin/pint --test tests/Generador/SinNombresDeOtraEntidadTest.php'` → 0.

## Tarea 2: los fixtures ficticios (`3d3fb7e8`) cumplen el alcance y la suite está verde

1. Alcance de archivos del commit: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 2 'test "$(git -c core.fsmonitor=false diff --name-only b80a4c88 3d3fb7e8 | LC_ALL=C sort | tr "\n" " ")" = "tests/Generador/AegisFactoryTest.php tests/Generador/ObsidianSyncClasificadorTest.php tests/Generador/ObsidianSyncEscritorTest.php tests/Generador/ObsidianSyncTest.php "'` → 0.
2. Alcance dentro de los archivos (sobre el commit, no sobre el árbol): ninguna línea tocada agrega o quita
   `JSON_THROW_ON_ERROR`, `obsContenido`, `@param` ni `@var`; `file_get_contents` está balanceado (mismas líneas
   quitadas que agregadas: el reemplazo de carpeta/MOC solo cambia su argumento); las únicas `@return` nuevas son las de
   los helpers de dueños:
   `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 2 'd="$(git -c core.fsmonitor=false diff -U0 b80a4c88 3d3fb7e8 | grep -E "^[-+][^-+]")"; test -n "$d" && ! printf "%s\n" "$d" | grep -qE "JSON_THROW_ON_ERROR|obsContenido|@param|@var" && test "$(printf "%s\n" "$d" | grep "^-" | grep -c file_get_contents)" = "$(printf "%s\n" "$d" | grep "^+" | grep -c file_get_contents)" && test "$(printf "%s\n" "$d" | grep "^-" | grep -c "@return")" = 0 && test "$(printf "%s\n" "$d" | grep "^+" | grep -c "@return")" = "$(printf "%s\n" "$d" | grep "^+" | grep "@return" | grep -cE "Dueños|duenos|Duenos")"'` → 0.
3. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 2 '~/bin/carga-segura obsfix-r4-guardian -- php -d memory_limit=1G vendor/bin/pest tests/Generador/SinNombresDeOtraEntidadTest.php --fail-on-incomplete --fail-on-skipped'` → 0.
4. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 2 '~/bin/carga-segura obsfix-r4-obsidian -- php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncEscritorTest.php tests/Generador/ObsidianSyncClasificadorTest.php tests/Generador/AegisFactoryTest.php --fail-on-incomplete --fail-on-skipped'` → 0.
5. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 2 '~/bin/carga-segura obsfix-r4-resto -- php -d memory_limit=1G vendor/bin/pest tests/Generador/ObsidianSyncAvisosTest.php tests/Generador/ObsidianSyncRestosTest.php tests/Generador/ObsidianSyncSeguridadTest.php tests/Generador/ObsidianSyncOcultosTest.php tests/Generador/ObsidianSyncAjustesTest.php --fail-on-incomplete --fail-on-skipped'` → 0.
   (`ObsidianSyncRestosTest` tiene un flaky preexistente: el temporal `obsidian-rst-<12 hex>` a veces casa con el regex de
   teléfono de `Sanitizador.php:27`. Se corre UNA vez. Si falla, no se repite: es bloqueo y va a un r4 que hace
   determinista el nombre temporal.)
6. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 2 '! git -c core.fsmonitor=false grep -inIE "gran[e]ros|gra[^a-z]{1,12}neros|gran[^a-z]{1,12}eros|grane[^a-z]{1,12}ros" -- tests'` → 0.
7. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 2 'vendor/bin/pint --test tests/Generador/ObsidianSyncTest.php tests/Generador/ObsidianSyncEscritorTest.php tests/Generador/ObsidianSyncClasificadorTest.php tests/Generador/AegisFactoryTest.php'` → 0.

## Verificación final

1. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 final 'gitleaks git . --no-banner --redact --config .gitleaks.toml --log-opts=c4830398..HEAD && c="$(mktemp)" && printf "[extend]\nuseDefault = true\n" > "$c" && gitleaks git . --no-banner --redact --config "$c" --log-opts=c4830398..HEAD; r=$?; rm -f "$c"; exit $r'` → 0 (historial de la rama: primero con la configuración del CI y después con una configuración explícita que solo extiende las reglas por defecto. Sin `--config`, gitleaks carga `.gitleaks.toml` solo y con él la allowlist de `tests/`).
2. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 final 'test -z "$(git -c core.fsmonitor=false status --porcelain --untracked-files=all)" && test "$(git -c core.fsmonitor=false log --format=%B c4830398..HEAD | grep -ciE "co-authored|claude|anthropic|no-verify")" = 0'` → 0.

Remoto (tras el push y el PR). `GH_TOKEN` de buguenocesar92 va exportado en el entorno del shell que llama a
`verificar.sh`; nunca aparece en el comando ni se imprime. Salida esperada: 0.
```
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" obsidian-fixture-ficticio-r4 final 'R=Hefesto-spa/hefesto-scaffold; p="$(gh pr list -R $R --head fix/obsidian-fixture-ficticio --state open --json number -q ".[].number")" && test "$(printf "%s\n" "$p" | grep -c .)" = 1 && test "$(gh pr view "$p" -R $R --json headRefOid -q .headRefOid)" = "$(git -c core.fsmonitor=false rev-parse HEAD)" && timeout 7200 gh pr checks "$p" -R $R --watch --interval 300 && test "$(gh pr view "$p" -R $R --json headRefOid -q .headRefOid)" = "$(git -c core.fsmonitor=false rev-parse HEAD)" && b="$(gh pr checks "$p" -R $R --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | grep -vqxE "pass|skipping" && for j in "Pint + Pest" "Secretos (gitleaks)"; do test "$(gh pr checks "$p" -R $R --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

## Fuera de alcance

- Cambios de código (r4 con constructor si algo falla).
- Las objeciones de diseño rechazadas en r1/r2 (guardián por rutas y multilínea, carpeta/MOC desde `Dominio`,
  allowlist de gitleaks): otro rN si el coordinador lo pide.
- El flaky de `ObsidianSyncRestosTest` (anotado; otro rN).

PLAN_LISTO
