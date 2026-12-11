# Plan registro-tls-r3: re-evidencia del merge de r2 y los dos rojos del primer CI del PR #80 (OpenSSL 3.0 y yamllint)

> **r3 (4-dic): re-evidencia de la Tarea 1 de r2 (sin commit) y dos tareas nuevas, solo tests y configuración de lint:
> dos commits.** El primer CI del PR Hefesto-spa/infra-contabo#80 (run `47279388970`, sobre el merge de r2) falló en
> dos jobs por causas propias del carril (el aviso 1 del final remoto de r2 lo preveía: «si aparece un fallo propio del
> carril que hoy no se ve, va a un r3»). Se ignora el `not ok 584` de «Tests (bats)», que es de la base y lo arregla el
> PR #76.
> 1. **«Tests (bats)», 17 rojos** (1356–1365, 1373–1378 y 1381 según el log del run; números del coordinador, no
>    re-comprobados en local porque el guion no usa `gh`): los ayudantes `servidor()` de
>    `tests/registro-tls-islas.bats:33-34` y `cert()` de `tests/registro-tls-revisar.bats:25-26` firman con
>    `openssl x509 -req … -not_before "$3" -not_after "$4"`, opciones que llegaron en OpenSSL 3.4. El Xeon tiene 3.5.5
>    (por eso en local pasan) y el runner `ubuntu-24.04` trae 3.0.13. → **Tarea 2.**
> 2. **«Lint (yamllint, ansible-lint, shellcheck)»**: `yamllint -s .` falla con `line-length` en
>    `tests/fixtures/sops.yaml:2` (127 > 120) y `:4` (132 > 120) (reproducido en local el 4-dic, salida 1). El
>    `.sops.yaml` real queda fuera por el `*.sops.yaml` del `ignore:` de `.yamllint`; el fixture (de `0be329f`, Tarea 1
>    de `registro-tls`) no calza con ese patrón. Como yamllint cortó el job, **ansible-lint y shellcheck nunca corrieron
>    en el CI**: el verde de r3 los corre en local para que un error escondido aparezca ahora. → **Tarea 3.**
> - **HEAD esperado: `a07a00b`** (`a07a00b929731d66010442e8a48f5db45d602a5f`, el merge de r2; padres `d0bc7b7` y
>   `637d5b2`), rama `feature/registro-tls`. Si al empezar HEAD no es ese: `git log --oneline -5` y salida 1 (bloqueo.md,
>   PARA). Al cerrar, HEAD = `a07a00b` + 2 commits (`git rev-list --count a07a00b..HEAD` = 2: Tarea 2 y Tarea 3).
> - Commits del carril sobre la base `637d5b2` (`git log --oneline 637d5b2..HEAD`, ya hechos, ninguno se repite):
>   `d3be221` plan · `0be329f` Tarea 1 · `bf2c7dc` Tarea 2 · `1ab99fd` Tarea 3 · `260440c` Tarea 4 (de `registro-tls`) ·
>   `d0bc7b7` (retira los planes del índice) · `a07a00b` merge de r2 (Tarea 1 de `registro-tls-r2`).
> - **Sellado antes de construir; base de la revisión = la de r2: `637d5b2299fb758d2dc0228ee310818e0aac0fcb`.**
>   `ARQ_CRITICA_PLAN=0 bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-registro-tls registro-tls-r3 637d5b2299fb758d2dc0228ee310818e0aac0fcb`
>   y el arquitecto comprueba que el estado de `registro-tls-r3` tenga `plan.md` y `base.txt`. Así `git diff 637d5b2 HEAD`
>   es el carril entero (Tareas 1-4 de `registro-tls`, el merge de r2 y las Tareas 2-3 de r3). El constructor no toca
>   `base.txt`.
> - **Re-evidencia de r2 (Tarea 1):** con el slug `registro-tls-r3` se rehacen sobre HEAD el rojo y los verdes de r2.
>   El rojo de r2 era «el archivo en conflicto no corre»; un conflicto no se puede rehacer sin deshacer el merge, así que
>   los rojos se reconstruyen con `git checkout d0bc7b7 -- <archivos>` (la versión del carril antes del merge) y
>   `git checkout HEAD -- <archivos>` en el mismo bloque, con `trap`: el dorado de la migración de `d0bc7b7` contra el
>   árbol fusionado (falla: la lista de hoy trae `ASISTENTE_APAGADO` de la base) y `t1e` con los tres YAML de `d0bc7b7`
>   (0 de 3 archivos con `ASISTENTE_APAGADO`). Nunca se commitea el estado viejo. No se toca nada de r2 (`verificacion.txt`,
>   espejo, reporte, revisiones).
> - **Docker: no.** No hay `## Docker permitido`; ningún comando de este plan usa docker (los dos archivos bats de la
>   Tarea 2 usan openssl, sops con la clave age de prueba en un repo temporal y `ansible-playbook` local contra
>   `tests/render/`; sin red).
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-registro-tls registro-tls-r3`.
>   No hay bloques `codigo`: todas las ediciones son bloques python deterministas que comprueban que cada texto viejo
>   aparece exactamente las veces esperadas (si no, salen 1 y paran). Las esperas de carga-segura, los timeouts y el
>   bloqueo.md que las reglas piden «al constructor» los cumple el guion con `construir-b.py`; siguen vigentes.
> - Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: bloqueo.md con la línea y PARA.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En
> local solo los tests puntuales de cada tarea y los linters del job Lint, por carga-segura; la suite bats completa y
> gitleaks los corre el CI del PR, que es la evidencia del final.

Repo: infra-contabo (Hefesto, org `Hefesto-spa`, cuenta personal `buguenocesar92`). Worktree
`/home/cesar/ai-worktrees/infra-contabo-registro-tls`, rama `feature/registro-tls` (PR #80 →
`feature/hefesto-desplegar`). Nada de Graneros.

## Diagnóstico

1. **OpenSSL 3.4 en los ayudantes de prueba.** `servidor()` (`tests/registro-tls-islas.bats:28-35`) y `cert()`
   (`tests/registro-tls-revisar.bats:21-27`) crean clave y CSR y firman con
   `openssl x509 -req … -CAcreateserial -not_before "$3" -not_after "$4" -extfile … -out …`. Con OpenSSL 3.0 la firma
   falla («unknown option»), el `.crt` no existe y fallan los 10 tests de `registro-tls-islas.bats` que llaman a
   `servidor` (:94, :102, :109, :117, :124, :131, :149, :157, :177, :186) y los 7 de `registro-tls-revisar.bats` que
   llaman a `cert` (:32, :39, :46, :52, :59, :66, :96): 17, lo que reporta el CI. `grep -rn 'not_before\|not_after' tests/`
   no encuentra más usos (las dos cabeceras de comentario dicen `<not_before> <not_after>`, sin guion; quedan).
   **Arreglo (solo tests):** firmar con `openssl ca`, que tiene `-startdate`/`-enddate` en 3.0 (formato
   `YYYYMMDDHHMMSSZ`, el de `fecha()`: `date -u -d … +%Y%m%d%H%M%SZ`, y el de los literales `20250101000000Z`). Cada
   llamada crea su propia base (`$D/<nombre>.idx`, vaciada en cada llamada), config (`$D/<nombre>.cnf`) y serial
   (`$D/<nombre>.srl`; `-rand_serial` no la usa, pero sin la línea `serial=` `openssl ca` falla con «variable lookup
   failed for x::serial»), con `unique_subject=no`: el ayudante sirve varias veces en un test y con el mismo nombre.
   **Validado por el arquitecto el 4-dic en este host (OpenSSL 3.5) con la receta exacta de `servidor()`:** un
   vigente, un vencido (`20250101000000Z`–`20250201000000Z`, `openssl ca` lo firma igual) y el mismo nombre dos veces;
   salida 0 en los tres, fechas exactas, SAN IP y `authorityKeyIdentifier` presentes, `openssl verify` OK. La creación
   de clave, CSR y `.ext` no cambia. `openssl ca` deja además `<serial>.pem` en `$D` (`new_certs_dir`); ningún test lista
   `$D`. En `registro-tls-revisar.bats` las llamadas de `cert()` pasan por la envoltura de `openssl` de
   `preparar_registro_tls` (registra argv y el modo de cada `-out`); ningún test que llama a `cert` mira `ARGV_LOG` ni
   `MODOS_LOG` antes de vaciarlos (:75, :88), igual que hoy con `x509 -req`.
   **Rojo:** no se reproduce en local (el 3.5 del Xeon acepta las opciones viejas), así que se agrega un `@test`
   estático al final de `tests/registro-tls-revisar.bats` que exige que no quede `-not_before`/`-not_after` en `tests/`
   y que los dos ayudantes firmen con `openssl ca … -startdate "$3" -enddate "$4"` con `serial=` en su config. El rojo
   es ese test antes de tocar los ayudantes; el verde, ese test y los dos archivos enteros en el Xeon.
2. **yamllint del fixture.** `.yamllint:10-14` (`ignore: |` con `*.sops.yaml`, `.ansible/`, `collections/`,
   `.superpowers/`). `tests/fixtures/sops.yaml` tiene dos líneas cifradas de 127 y 132 caracteres. **Arreglo:** agregar
   `tests/fixtures/sops.yaml` al `ignore:` de `.yamllint`, justo después de `*.sops.yaml`. Además, `ansible-lint` aplica
   su regla `yaml[line-length]` al mismo archivo (`ansible-lint --offline tests/fixtures/sops.yaml` en local: 2 fallos)
   y `.ansible-lint` excluye `"*.sops.yaml"` (`exclude_paths`, :5) pero no el fixture; no está comprobado que
   ansible-lint respete el `ignore:` de `.yamllint`, así que el fixture se agrega también a `exclude_paths`, después de
   `"*.sops.yaml"`. Los dos cambios dejan al fixture igual que los `*.sops.yaml` reales. Rojo y verde: `yamllint -s .`
   (rojo: salida 1 nombrando el fixture; verde: 0); verdes además `ansible-lint --offline` (las colecciones ya están
   en `.ansible/collections` del worktree; `--offline` evita la red) y `make shellcheck`, lo que corre el job Lint.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Es cambiar el comando de firma de dos ayudantes de prueba y dos listas de exclusión de lint.

## Tarea 1: re-evidencia del merge de r2 (sin commit)

Archivos: ninguno cambia. Los rojos llevan temporalmente archivos a `d0bc7b7` y los restauran en el mismo bloque.

1. Rojo del dorado de la migración: `git checkout d0bc7b7 -- tests/hefesto-islas.bats` (el test del carril antes del
   merge: compara contra `a318168` sin `ASISTENTE_APAGADO`) con el resto en HEAD; debe fallar el test «migración:
   islas_lista después … es estructuralmente igual a la de a318168» (un solo `not ok`; si no, nota en `reporte.md`).
   Restaurar con `git checkout HEAD -- tests/hefesto-islas.bats` (también por `trap`).
   - `bash $S/verificar.sh registro-tls-r3 1 --rojo '~/bin/carga-segura registro-tls-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats'`
2. Rojo de `t1e`: `git checkout d0bc7b7 -- islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml`
   (0 de 3 con `ASISTENTE_APAGADO`), rojo con el mismo comando del verde, restaurar (también por `trap`).
   - `bash $S/verificar.sh registro-tls-r3 1 --rojo '~/bin/carga-segura registro-tls-r3-t1e -- bash -c "test \$(grep -lF ASISTENTE_APAGADO islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml | wc -l) -eq 3"'`
3. Verdes en HEAD (los de r2, literales, con el slug y los nombres de carga-segura de r3):

```bash
bash $S/verificar.sh registro-tls-r3 1 '~/bin/carga-segura registro-tls-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats'
bash $S/verificar.sh registro-tls-r3 1 '~/bin/carga-segura registro-tls-r3-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-portal-tunel.bats'
bash $S/verificar.sh registro-tls-r3 1 '~/bin/carga-segura registro-tls-r3-t1c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/registro-tls-islas.bats'
bash $S/verificar.sh registro-tls-r3 1 '~/bin/carga-segura registro-tls-r3-t1d -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml'
bash $S/verificar.sh registro-tls-r3 1 '~/bin/carga-segura registro-tls-r3-t1e -- bash -c "test \$(grep -lF ASISTENTE_APAGADO islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml | wc -l) -eq 3"'
```

4. Además, comprobación estructural (no es verde de `verificar.sh`): HEAD es el merge con padres `d0bc7b7` y `637d5b2`.

## Tarea 2: los certificados de prueba del registro se firman con `openssl ca` (OpenSSL 3.0 del runner)

Archivos: `tests/registro-tls-revisar.bats`, `tests/registro-tls-islas.bats`. Ningún archivo de producción.

1. Test primero. Agregar al final de `tests/registro-tls-revisar.bats` (tras la `}` final del último test, con una
   línea en blanco antes), exactamente:

```bash
@test "sin opciones de OpenSSL 3.4: los certificados de prueba se firman con openssl ca -startdate/-enddate" {
  # Las opciones de fechas de `openssl x509 -req` llegaron en OpenSSL 3.4; el runner ubuntu-24.04 del CI trae 3.0.13.
  # `openssl ca` tiene -startdate/-enddate desde antes de 3.0. El patrón lleva [_] para no calzar consigo mismo.
  run grep -rnE -e '-not[_](before|after)' "$RAIZ/tests"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  local par f fn cuerpo
  for par in registro-tls-islas.bats:servidor registro-tls-revisar.bats:cert; do
    f=${par%%:*}
    fn=${par#*:}
    cuerpo=$(sed -n "/^$fn() {/,/^}/p" "$RAIZ/tests/$f")
    [ -n "$cuerpo" ] || { echo "$f: no está $fn()"; false; }
    grep -qF 'openssl ca -batch -notext -rand_serial -config "$D/$1.cnf"' <<<"$cuerpo" || { echo "$f: $fn() no firma con openssl ca"; false; }
    grep -qF -e '-startdate "$3" -enddate "$4"' <<<"$cuerpo" || { echo "$f: $fn() sin -startdate/-enddate"; false; }
    grep -qF 'serial=%s' <<<"$cuerpo" || { echo "$f: $fn() sin serial= en la config de openssl ca"; false; }
    if grep -qF 'openssl x509 -req' <<<"$cuerpo"; then echo "$f: $fn() todavía firma con openssl x509 -req"; false; fi
  done
}
```

   Las comprobaciones 2-4 miran solo el cuerpo de cada función (`sed` de `<fn>() {` a la `}` de columna 0), así que el
   propio test no calza consigo mismo.
2. Rojo (ayudantes todavía con `x509 -req`; `git diff --name-only HEAD` = solo `tests/registro-tls-revisar.bats`): el
   `grep -rnE` encuentra las dos líneas `-not_before` y el test falla (un solo `not ok`; si no, nota en `reporte.md`).
   - `bash $S/verificar.sh registro-tls-r3 2 --rojo '~/bin/carga-segura registro-tls-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "sin opciones de OpenSSL 3.4" tests/registro-tls-revisar.bats'`
3. Cambio en `tests/registro-tls-islas.bats` (`servidor()`, líneas 33-34, una sola vez), de

```bash
  openssl x509 -req -in "$D/$1.csr" -CA "$D/$c.crt" -CAkey "$D/$c.key" -CAcreateserial \
    -not_before "$3" -not_after "$4" -extfile "$D/$1.ext" -out "$D/$1.crt" 2>/dev/null
```

   a

```bash
  : > "$D/$1.idx"
  printf '[ca]\ndefault_ca=x\n[x]\ndatabase=%s\nserial=%s\nnew_certs_dir=%s\ndefault_md=sha256\npolicy=p\nunique_subject=no\n[p]\ncommonName=supplied\n' \
    "$D/$1.idx" "$D/$1.srl" "$D" > "$D/$1.cnf"
  openssl ca -batch -notext -rand_serial -config "$D/$1.cnf" -cert "$D/$c.crt" -keyfile "$D/$c.key" \
    -in "$D/$1.csr" -out "$D/$1.crt" -startdate "$3" -enddate "$4" -extfile "$D/$1.ext" 2>/dev/null
```

   y en `tests/registro-tls-revisar.bats` (`cert()`, líneas 25-26, una sola vez), de

```bash
  openssl x509 -req -in "$D/$1.csr" -CA "${6:-$D/ca.crt}" -CAkey "${5:-$D/ca.key}" -CAcreateserial \
    -not_before "$3" -not_after "$4" -extfile "$D/$1.ext" -out "$D/$1.crt" 2>/dev/null
```

   a

```bash
  : > "$D/$1.idx"
  printf '[ca]\ndefault_ca=x\n[x]\ndatabase=%s\nserial=%s\nnew_certs_dir=%s\ndefault_md=sha256\npolicy=p\nunique_subject=no\n[p]\ncommonName=supplied\n' \
    "$D/$1.idx" "$D/$1.srl" "$D" > "$D/$1.cnf"
  openssl ca -batch -notext -rand_serial -config "$D/$1.cnf" -cert "${6:-$D/ca.crt}" -keyfile "${5:-$D/ca.key}" \
    -in "$D/$1.csr" -out "$D/$1.crt" -startdate "$3" -enddate "$4" -extfile "$D/$1.ext" 2>/dev/null
```

   Nada más cambia en los dos archivos (clave, CSR, `.ext`, `fecha()`, los tests y las cabeceras de comentario quedan).
4. Verdes:
   - `bash $S/verificar.sh registro-tls-r3 2 '~/bin/carga-segura registro-tls-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "sin opciones de OpenSSL 3.4" tests/registro-tls-revisar.bats'` (mismo comando que el rojo).
   - `bash $S/verificar.sh registro-tls-r3 2 '~/bin/carga-segura registro-tls-r3-t2b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/registro-tls-islas.bats tests/registro-tls-revisar.bats'`
     (los 17 tests que fallaban en el CI, firmados ahora con `openssl ca` en el Xeon; que también pasen con 3.0 lo
     prueba el CI en el final remoto).
5. Commit: `git -c core.fsmonitor=false commit --only -m "tests: los certificados de prueba del registro se firman con openssl ca, porque -not_before/-not_after de x509 no existen en el OpenSSL 3.0 del runner" -- tests/registro-tls-islas.bats tests/registro-tls-revisar.bats`.

## Tarea 3: yamllint y ansible-lint ignoran el fixture `tests/fixtures/sops.yaml`

Archivos: `.yamllint`, `.ansible-lint`.

1. Rojo (en HEAD tras la Tarea 2, sin tocar nada): `yamllint -s .` sale 1 y nombra `./tests/fixtures/sops.yaml`
   (si nombra otro archivo, nota en `reporte.md`).
   - `bash $S/verificar.sh registro-tls-r3 3 --rojo '~/bin/carga-segura registro-tls-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .'`
2. Cambios (cada texto viejo aparece exactamente una vez):
   - `.yamllint`: tras la línea `  *.sops.yaml` del bloque `ignore: |`, una línea `  tests/fixtures/sops.yaml`.
   - `.ansible-lint`: tras la línea `  - "*.sops.yaml"` de `exclude_paths`, una línea `  - tests/fixtures/sops.yaml`.
3. Verde: `bash $S/verificar.sh registro-tls-r3 3 '~/bin/carga-segura registro-tls-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .'` (mismo comando que el rojo).
4. Commit: `git -c core.fsmonitor=false commit --only -m "lint: yamllint y ansible-lint ignoran el fixture tests/fixtures/sops.yaml igual que los *.sops.yaml reales (sus líneas cifradas pasan de 120)" -- .yamllint .ansible-lint`.
5. Verdes del resto del job Lint, que en el CI nunca corrieron (después del commit, sobre HEAD):
   - `bash $S/verificar.sh registro-tls-r3 3 '~/bin/carga-segura registro-tls-r3-t3b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH ansible-lint --offline'`
   - `bash $S/verificar.sh registro-tls-r3 3 '~/bin/carga-segura registro-tls-r3-t3c -- make shellcheck'`
   Si alguno falla, el guion para con bloqueo.md: es un error de lint escondido del carril y va a un r4 (no se corrige
   en este plan).

## Final

```
bash $S/verificar.sh registro-tls-r3 final '~/bin/carga-segura registro-tls-r3-final -- red-team-fuzzer .'
bash $S/verificar.sh registro-tls-r3 final '~/bin/carga-segura registro-tls-r3-final -- universal-pattern-detector --with-semgrep .'
```

- Los corre el guion, envueltos en carga-segura. Cierre local: árbol limpio, `git rev-list --count a07a00b..HEAD` = 2 y
  `git diff --name-only a07a00b HEAD` = `.ansible-lint`, `.yamllint`, `tests/registro-tls-islas.bats`,
  `tests/registro-tls-revisar.bats`.
- La suite bats completa (con OpenSSL 3.0.13) y gitleaks los corre el CI del PR.
- Si un escáner marca algo preexistente fuera de los archivos del carril, no se corrige: se anota con archivo:línea.

### Final remoto (solo el arquitecto)

**Precondición:** el PR #76 fusionado en `feature/hefesto-desplegar` (arregla el `not ok 584` de la base). Después, el
arquitecto empuja los dos commits de r3 a `feature/registro-tls` (push normal, sin force) y **cierra y reabre el PR #80**
(no `gh run rerun`, que reusa la referencia de fusión vieja), y recién entonces corre este final. **El guion no lo corre**
(no está en ningún bloque `guion`) y `construir-b.py` no lo ve:

```
bash $S/verificar.sh registro-tls-r3 final 'P=80 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic):
«skipping» no vale para ninguno. El plan solo se cierra con los tres en `pass`. Si el CI muestra otro fallo propio del
carril (p. ej. ansible-lint con colecciones distintas a las locales), va a un r4.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-registro-tls`. Antes de empezar: HEAD = `a07a00b`, sin
  `MERGE_HEAD` y árbol limpio (bloque 0 del guion).
- **Dos commits** (Tareas 2 y 3), cada uno con `git -c core.fsmonitor=false commit --only -m "<msg>" -- <rutas>`, sin
  desactivar hooks, y antes un `test -z "$(git status --short …)"` que pruebe que no hay cambios fuera de esas rutas.
  Los demás cambios al árbol son los `git checkout d0bc7b7 -- <archivos>` de los rojos de la Tarea 1, restaurados en el
  mismo bloque. Nunca `git add`, `reset`, `stash`, `rebase`, `fetch`, cambio de rama, push, merge ni PR.
- **Prohibido** exportar, subir o tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO` (ni en comandos, ni en archivos).
- Los comandos de verificación van envueltos en `~/bin/carga-segura`, uno por comando simple, sin anidar; antes de cada
  `verificar.sh`, la espera `~/bin/carga-segura registro-tls-r3-espera -- true`.
- **No editar** ningún `verificacion.txt` a mano (solo `verificar.sh` escribe ahí, de solo anexar), ni este plan, ni
  nada de `registro-tls` o `registro-tls-r2`, ni nada en `~/.claude/skills/**`, ni `base.txt`, ni ningún espejo.
- Nada contra producción: ni `make apply`, `make check`, `make verificar`, `VIA=`, ssh, docker (ni siquiera local),
  systemctl ni `gh`.
- Sin secretos: no leer `.env`, no descifrar el sops real, no imprimir tokens. El sops de los tests es el del repo
  temporal con la clave age de prueba.

## Límites del constructor

- **Motor de pruebas: bats, yamllint, ansible-lint `--offline` y `make shellcheck`**, cada comando envuelto UNA vez en
  `~/bin/carga-segura`. Ningún otro motor.
- **(a) Prohibido** `docker inspect`, `docker exec`, `docker logs`, `docker ps`, `nsenter` o leer
  `/proc/<pid>/{environ,cmdline}` de procesos ajenos. No hay `## Docker permitido`.
- **(b) Prohibido** leer `.env`, descifrar el sops real, `~/.config/sops/age/*`, tokens de `gh`/Cloudflare/R2 o llaves.
- **(c) Prohibido editar `verificacion.txt` a mano**; solo `verificar.sh registro-tls-r3 …` lo escribe.
- **(d)** Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin: no tocarlo, escribir `bloqueo.md` y parar.
- **(e)** Prohibido `gh pr checks`, `gh run` y todo el final remoto (lo corre el arquitecto).
- **Salida por bloqueo:** `.superpowers/minimax/registro-tls-r3/bloqueo.md` sin commitearlo; con la opción B lo
  escribe `construir-b.py` cuando un bloque sale distinto de 0.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-registro-tls registro-tls-r3`.
No hay bloques `codigo`. Los avisos «si un rojo no sale así, nota en reporte.md» se cumplen leyendo el último bloque de
`verificacion.txt` (solo lectura) y anexando a `reporte.md`.

```guion tarea=0 fase=shell
make hooks
test "$(git config --get core.hooksPath)" = .githooks
test "$(git rev-parse --abbrev-ref HEAD)" = feature/registro-tls
if [ "$(git rev-parse HEAD)" != a07a00b929731d66010442e8a48f5db45d602a5f ]; then
  echo "HEAD no es a07a00b (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
if git rev-parse -q --verify MERGE_HEAD >/dev/null; then
  echo "hay un merge a medias"
  exit 1
fi
test "$(git rev-parse HEAD^1)" = d0bc7b7d85198221ee1217c6d77647514f3fb4f4
test "$(git rev-parse HEAD^2)" = 637d5b2299fb758d2dc0228ee310818e0aac0fcb
test -z "$(git status --short -- . ':!.superpowers')"
if [ -e ".superpowers/minimax/$SLUG/verificacion.txt" ]; then
  echo "ya existe verificacion.txt de $SLUG: no se toca (re-sellar con otro slug)"
  exit 1
fi
```

```guion tarea=1 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- tests/hefesto-islas.bats' EXIT
git checkout d0bc7b7d85198221ee1217c6d77647514f3fb4f4 -- tests/hefesto-islas.bats
test "$(git diff --name-only HEAD)" = tests/hefesto-islas.bats
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 1 --rojo '~/bin/carga-segura registro-tls-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats'
git checkout HEAD -- tests/hefesto-islas.bats
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
n=$(printf '%s\n' "$b" | awk '/^not ok /{c++} END{print c+0}')
if [ "$n" != 1 ] || [[ $b != *"es estructuralmente igual a la de a318168"* ]]; then
  printf '%s\n' "- Tarea 1, rojo t1: no falló exactamente el dorado de la migración (not ok: $n; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=1 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml' EXIT
git checkout d0bc7b7d85198221ee1217c6d77647514f3fb4f4 -- islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr '\n' ' ')" = "docs/islas-portal-corte-ejemplo.yml docs/islas-portal-preparacion-ejemplo.yml islas/portal.yml "
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 1 --rojo '~/bin/carga-segura registro-tls-r3-t1e -- bash -c "test \$(grep -lF ASISTENTE_APAGADO islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml | wc -l) -eq 3"'
git checkout HEAD -- islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 1 '~/bin/carga-segura registro-tls-r3-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats'
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 1 '~/bin/carga-segura registro-tls-r3-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-portal-tunel.bats'
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 1 '~/bin/carga-segura registro-tls-r3-t1c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/registro-tls-islas.bats'
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 1 '~/bin/carga-segura registro-tls-r3-t1d -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml'
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 1 '~/bin/carga-segura registro-tls-r3-t1e -- bash -c "test \$(grep -lF ASISTENTE_APAGADO islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml | wc -l) -eq 3"'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
python3 - <<'PY'
p = "tests/registro-tls-revisar.bats"
nuevo = r'''
@test "sin opciones de OpenSSL 3.4: los certificados de prueba se firman con openssl ca -startdate/-enddate" {
  # Las opciones de fechas de `openssl x509 -req` llegaron en OpenSSL 3.4; el runner ubuntu-24.04 del CI trae 3.0.13.
  # `openssl ca` tiene -startdate/-enddate desde antes de 3.0. El patrón lleva [_] para no calzar consigo mismo.
  run grep -rnE -e '-not[_](before|after)' "$RAIZ/tests"
  [ "$status" -eq 1 ] || { echo "$output"; false; }
  local par f fn cuerpo
  for par in registro-tls-islas.bats:servidor registro-tls-revisar.bats:cert; do
    f=${par%%:*}
    fn=${par#*:}
    cuerpo=$(sed -n "/^$fn() {/,/^}/p" "$RAIZ/tests/$f")
    [ -n "$cuerpo" ] || { echo "$f: no está $fn()"; false; }
    grep -qF 'openssl ca -batch -notext -rand_serial -config "$D/$1.cnf"' <<<"$cuerpo" || { echo "$f: $fn() no firma con openssl ca"; false; }
    grep -qF -e '-startdate "$3" -enddate "$4"' <<<"$cuerpo" || { echo "$f: $fn() sin -startdate/-enddate"; false; }
    grep -qF 'serial=%s' <<<"$cuerpo" || { echo "$f: $fn() sin serial= en la config de openssl ca"; false; }
    if grep -qF 'openssl x509 -req' <<<"$cuerpo"; then echo "$f: $fn() todavía firma con openssl x509 -req"; false; fi
  done
}
'''
t = open(p, encoding="utf-8").read()
n = t.count('@test "sin opciones de OpenSSL 3.4:')
if n == 0:
    if not t.endswith("}\n"):
        raise SystemExit(p + ": no termina en '}\\n'")
    open(p, "w", encoding="utf-8").write(t + nuevo)
elif n != 1 or not t.endswith(nuevo):
    raise SystemExit(p + ": el test estático ya existe pero no es el del plan")
PY
test "$(git diff --name-only HEAD)" = tests/registro-tls-revisar.bats
git diff --stat -- tests/registro-tls-revisar.bats | grep -qF '18 insertions(+)'
if git diff -- tests/registro-tls-revisar.bats | grep -q '^-[^-]'; then
  echo "el test estático borró líneas"
  exit 1
fi
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 2 --rojo '~/bin/carga-segura registro-tls-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "sin opciones de OpenSSL 3.4" tests/registro-tls-revisar.bats'
test "$(git diff --name-only HEAD)" = tests/registro-tls-revisar.bats
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
n=$(printf '%s\n' "$b" | awk '/^not ok /{c++} END{print c+0}')
if [ "$n" != 1 ] || [[ $b != *"not_before"* ]]; then
  printf '%s\n' "- Tarea 2, rojo: el test estático no falló por las líneas -not_before de los ayudantes (not ok: $n; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=2 fase=shell
python3 - <<'PY'
CONFIG = (
    r'''  : > "$D/$1.idx"
  printf '[ca]\ndefault_ca=x\n[x]\ndatabase=%s\nserial=%s\nnew_certs_dir=%s\ndefault_md=sha256\npolicy=p\nunique_subject=no\n[p]\ncommonName=supplied\n' \
    "$D/$1.idx" "$D/$1.srl" "$D" > "$D/$1.cnf"
'''
)
CAMBIOS = {
    "tests/registro-tls-islas.bats": (
        r'''  openssl x509 -req -in "$D/$1.csr" -CA "$D/$c.crt" -CAkey "$D/$c.key" -CAcreateserial \
    -not_before "$3" -not_after "$4" -extfile "$D/$1.ext" -out "$D/$1.crt" 2>/dev/null
''',
        CONFIG
        + r'''  openssl ca -batch -notext -rand_serial -config "$D/$1.cnf" -cert "$D/$c.crt" -keyfile "$D/$c.key" \
    -in "$D/$1.csr" -out "$D/$1.crt" -startdate "$3" -enddate "$4" -extfile "$D/$1.ext" 2>/dev/null
''',
    ),
    "tests/registro-tls-revisar.bats": (
        r'''  openssl x509 -req -in "$D/$1.csr" -CA "${6:-$D/ca.crt}" -CAkey "${5:-$D/ca.key}" -CAcreateserial \
    -not_before "$3" -not_after "$4" -extfile "$D/$1.ext" -out "$D/$1.crt" 2>/dev/null
''',
        CONFIG
        + r'''  openssl ca -batch -notext -rand_serial -config "$D/$1.cnf" -cert "${6:-$D/ca.crt}" -keyfile "${5:-$D/ca.key}" \
    -in "$D/$1.csr" -out "$D/$1.crt" -startdate "$3" -enddate "$4" -extfile "$D/$1.ext" 2>/dev/null
''',
    ),
}
for p, (viejo, nuevo) in CAMBIOS.items():
    t = open(p, encoding="utf-8").read()
    if t.count(viejo) == 1 and t.count(nuevo) == 0:
        open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo))
    elif not (t.count(viejo) == 0 and t.count(nuevo) == 1):
        raise SystemExit(f"{p}: viejo={t.count(viejo)} nuevo={t.count(nuevo)} (se esperaba 1/0 o 0/1)")
PY
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr '\n' ' ')" = "tests/registro-tls-islas.bats tests/registro-tls-revisar.bats "
git diff --stat -- tests/registro-tls-islas.bats | grep -qF '5 insertions(+), 2 deletions(-)'
if grep -rnE -e '-not[_](before|after)' tests/; then
  echo "quedan opciones de OpenSSL 3.4 en tests/"
  exit 1
fi
```

```guion tarea=2 fase=shell
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 2 '~/bin/carga-segura registro-tls-r3-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "sin opciones de OpenSSL 3.4" tests/registro-tls-revisar.bats'
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 2 '~/bin/carga-segura registro-tls-r3-t2b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/registro-tls-islas.bats tests/registro-tls-revisar.bats'
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr '\n' ' ')" = "tests/registro-tls-islas.bats tests/registro-tls-revisar.bats "
test -z "$(git status --short -- . ':!.superpowers' ':!tests/registro-tls-islas.bats' ':!tests/registro-tls-revisar.bats')"
git -c core.fsmonitor=false commit --only -m "tests: los certificados de prueba del registro se firman con openssl ca, porque -not_before/-not_after de x509 no existen en el OpenSSL 3.0 del runner" -- tests/registro-tls-islas.bats tests/registro-tls-revisar.bats
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=3 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 3 --rojo '~/bin/carga-segura registro-tls-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .'
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *"tests/fixtures/sops.yaml"* ]]; then
  printf '%s\n' "- Tarea 3, rojo: yamllint no nombró tests/fixtures/sops.yaml (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
python3 - <<'PY'
CAMBIOS = {
    ".yamllint": ("ignore: |\n  *.sops.yaml\n", "ignore: |\n  *.sops.yaml\n  tests/fixtures/sops.yaml\n"),
    ".ansible-lint": ('  - "*.sops.yaml"\n', '  - "*.sops.yaml"\n  - tests/fixtures/sops.yaml\n'),
}
for p, (viejo, nuevo) in CAMBIOS.items():
    t = open(p, encoding="utf-8").read()
    if t.count(nuevo) == 1:
        continue
    if t.count(viejo) != 1:
        raise SystemExit(f"{p}: el texto viejo aparece {t.count(viejo)} veces (se esperaba 1)")
    open(p, "w", encoding="utf-8").write(t.replace(viejo, nuevo))
PY
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr '\n' ' ')" = ".ansible-lint .yamllint "
git diff --stat -- .yamllint .ansible-lint | grep -qF '2 files changed, 2 insertions(+)'
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 3 '~/bin/carga-segura registro-tls-r3-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .'
test -z "$(git status --short -- . ':!.superpowers' ':!.yamllint' ':!.ansible-lint')"
git -c core.fsmonitor=false commit --only -m "lint: yamllint y ansible-lint ignoran el fixture tests/fixtures/sops.yaml igual que los *.sops.yaml reales (sus líneas cifradas pasan de 120)" -- .yamllint .ansible-lint
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=3 fase=shell
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 3 '~/bin/carga-segura registro-tls-r3-t3b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH ansible-lint --offline'
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 3 '~/bin/carga-segura registro-tls-r3-t3c -- make shellcheck'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 final '~/bin/carga-segura registro-tls-r3-final -- red-team-fuzzer .'
~/bin/carga-segura registro-tls-r3-espera -- true
bash $S/verificar.sh registro-tls-r3 final '~/bin/carga-segura registro-tls-r3-final -- universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count a07a00b929731d66010442e8a48f5db45d602a5f..HEAD)" = 2
test "$(git rev-parse HEAD~2)" = a07a00b929731d66010442e8a48f5db45d602a5f
test "$(git diff --name-only a07a00b929731d66010442e8a48f5db45d602a5f HEAD | LC_ALL=C sort | tr '\n' ' ')" = ".ansible-lint .yamllint tests/registro-tls-islas.bats tests/registro-tls-revisar.bats "
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/registro-tls-r3/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de registro-tls-r3 (2026-12-04 03:58, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> No encontré defectos reales en el plan. Revisé el plan completo, `construir-b.py` y los archivos que cita. El hook bloqueó `git`, así que no pude abrir objetos del historial.
>
> **Lo que comprobé**
> - **Comandos de verificación:** los diez comandos de `verificar.sh` del guion (rojos t1, t1e, t2 y t3; verdes t1 a t1e, t2, t2b, t3, t3b y t3c; los dos del final) son idénticos a los del cuerpo del plan.
> - **Texto que reemplazan los bloques python:** las líneas 33-34 de `tests/registro-tls-islas.bats` y 25-26 de `tests/registro-tls-revisar.bats` calzan carácter por carácter con lo que buscan los bloques. Lo mismo `ignore: |\n  *.sops.yaml\n` en `.yamllint:10-11` y `  - "*.sops.yaml"\n` en `.ansible-lint:5`. Cada texto aparece una sola vez.
> - **Conteos de `git diff --stat`:**
>   - Tarea 2: el test nuevo más su línea en blanco suman 18 inserciones, y el cambio en `servidor()` da 5 inserciones y 2 borrados.
>   - Tarea 3: el cambio da «2 files changed, 2 insertions(+)», sin borrados, así que la frase se imprime tal cual.
> - **Rojo de la Tarea 2:** en `tests/` solo hay dos líneas con `-not_before` (`:34` y `:26`); las cabeceras `<not_before>` no llevan guion. El patrón `-not[_](...)` no calza con su propio texto. Las tres comprobaciones con `grep -qF` miran solo el cuerpo extraído con `sed` y calzan con el texto nuevo. El rojo falla por el motivo pedido y el verde no pasa sin el cambio.
> - **Envoltura de `openssl`:** la de `registro-tls-ayudante.bash` solo registra los argumentos y el modo de los archivos `-out`; no filtra subcomandos, así que `openssl ca` pasa igual. `tests/stubs/openssl` no existe y `$RAIZ` sale de `ayudante.bash:2`.
> - **Restauraciones:** los rojos de la Tarea 1 restauran con `trap` y explícitamente, y comprueban el árbol limpio antes y después. Hay un `status --short` excluyente antes de cada commit con `--only`.
> - **Seguridad:** no hay docker, `gh`, ssh ni red en los bloques del guion, ni ningún secreto. El final remoto queda fuera del guion. `make shellcheck` existe (`Makefile:96`).
>
> **Lo que no comprobé** (el hook bloqueó `git`):
> - Que las versiones de `d0bc7b7` de `tests/hefesto-islas.bats` y de los tres YAML de islas difieran de HEAD. Si no difieren, el bloque falla cerrado en `test "$(git diff --name-only HEAD)" = …`; no es un falso verde.
> - Los SHA completos de los padres del merge que compara el bloque 0. Si no coinciden, el guion también para.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones (crítica de Claude opus; Codex sin cuota hasta 05:48). Lo que la crítica no pudo comprobar lo verificó el arquitecto: los archivos de d0bc7b7 difieren de HEAD (4 archivos, 14+/5-) y HEAD a07a00b es el merge de d0bc7b7 y 637d5b2.

## Fuera de alcance

- Cualquier cambio de código de producción (`scripts/registro-tls.sh`, `roles/**`, `islas/**`, el TLS en sí): r3 solo
  toca dos ayudantes y un test de `tests/`, `.yamllint` y `.ansible-lint`.
- Reescribir el fixture `tests/fixtures/sops.yaml` (cortar sus líneas cifradas lo invalidaría como sops).
- `not ok 584` de «Tests (bats)»: es de la base y lo arregla el PR #76 (precondición del final remoto).
- Errores que ansible-lint o shellcheck muestren por primera vez (Tarea 3, verdes t3b/t3c) o que el CI muestre con
  OpenSSL 3.0: el guion para y van a un r4.
- Push (normal, sin force), cerrar/reabrir el PR #80, `gh pr checks` (final remoto del arquitecto), `make apply`,
  producción, sops reales.
- Borrar o editar la evidencia de `registro-tls` o `registro-tls-r2` (verificacion.txt, espejos, reportes, revisiones).
- El conflicto futuro con `registro-panel-reader` (#81) en `tests/hefesto-islas.bats` e `islas/portal.yml`: lo resuelve
  el segundo PR que entre.

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
