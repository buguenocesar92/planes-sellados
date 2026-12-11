# Plan registro-tls-r4: re-evidencia de r3 (OpenSSL 3.0 y yamllint) con el verde de ansible-lint sin `--offline`

> **r4 (4-dic): solo re-evidencia, ningún commit.** La construcción de `registro-tls-r3`
> (`.superpowers/minimax/registro-tls-r3/construccion-b.log`) hizo sus dos commits (Tarea 2 `3c62c8a`, Tarea 3 `d6ad396`)
> y paró en el **bloque 8** (Tarea 3, verdes del resto del job Lint): `ansible-lint --offline` salió 2 con 7
> `syntax-check[unknown-module]` (`community.general.timezone`, `community.general.ufw`,
> `community.docker.docker_image`, `community.crypto.openssh_keypair`, `ansible.posix.mount`,
> `community.docker.docker_compose_v2`, `ansible.posix.authorized_key`) en archivos que el carril no toca
> (`roles/base`, `roles/firewall`, `roles/hefesto-pos`, `roles/islas-hermes`, `roles/montajes`, `roles/n8n`, `roles/ssh`).
> **Causa: defecto del plan r3, no del código.** `--offline` hace que ansible-lint no cargue las colecciones de
> `.ansible/collections` del worktree («Skipped installing collection dependencies due to running in offline mode»).
> El job Lint de `.github/workflows/ci.yml:165-166` corre `ansible-lint` a secas, igual que los planes r2; el arquitecto
> comprobó sobre el mismo HEAD (`d6ad396`) que `ansible-lint` a secas da `Passed: 0 failure(s), 0 warning(s) in 273
> files`. No hace falta tocar código.
> - **r4 rehace con `verificar.sh`, sobre HEAD y con el slug `registro-tls-r4`, toda la evidencia de r3:** la Tarea 1
>   (re-evidencia de r2: dos rojos y cinco verdes), la Tarea 2 (rojo del test estático de OpenSSL 3.4 y dos verdes) y la
>   Tarea 3 (rojo y verde de `yamllint -s .`, y los verdes `ansible-lint` **a secas** y `make shellcheck`), más el final
>   local. No se toca nada de `registro-tls`, `registro-tls-r2` ni `registro-tls-r3` (`verificacion.txt`, espejos,
>   reportes, revisiones, `bloqueo.md`).
> - **Rojos reconstruidos sin commit:** con los tests en HEAD, los archivos de la tarea vuelven a la versión del padre
>   de su commit (`git checkout <padre> -- <archivos>`, o un bloque python determinista que revierte el texto exacto),
>   `verificar.sh … N --rojo` y `git checkout HEAD -- <archivos>` en el mismo bloque, también por `trap`. Árbol limpio
>   antes y después de cada bloque. Nunca se commitea un estado viejo.
>   - Tarea 1: `d0bc7b7` (el carril antes del merge de r2), como en r3.
>   - Tarea 2: padre `a07a00b`. `tests/registro-tls-islas.bats` vuelve a `a07a00b`; en
>     `tests/registro-tls-revisar.bats` se queda el test estático de HEAD y solo `cert()` vuelve a `openssl x509 -req`
>     (el estado exacto en que r3 corrió su rojo: test nuevo, ayudantes viejos).
>   - Tarea 3: padre `3c62c8a`. `.yamllint` y `.ansible-lint` vuelven a `3c62c8a` (iguales a `a07a00b`).
> - **HEAD esperado: `d6ad396`** (`d6ad396633a1aaaef21a2098e706d719a9882e50`, el commit de la Tarea 3 de r3; padre
>   `3c62c8a` = Tarea 2 de r3; abuelo `a07a00b` = merge de r2), rama `feature/registro-tls`, árbol limpio salvo
>   `.superpowers`. Si al empezar HEAD no es ese: `git log --oneline -5` y salida 1 (bloqueo.md, PARA). Al cerrar, HEAD
>   sigue en `d6ad396` (`git rev-list --count d6ad396..HEAD` = 0).
> - Commits del carril sobre la base `637d5b2` (`git log --oneline 637d5b2..HEAD`, ya hechos, ninguno se repite):
>   `d3be221` plan · `0be329f` Tarea 1 · `bf2c7dc` Tarea 2 · `1ab99fd` Tarea 3 · `260440c` Tarea 4 (de `registro-tls`) ·
>   `d0bc7b7` (retira los planes del índice) · `a07a00b` merge de r2 · `3c62c8a` Tarea 2 de r3 · `d6ad396` Tarea 3 de r3.
> - **Sellado antes de construir; base de la revisión = la de r2/r3: `637d5b2299fb758d2dc0228ee310818e0aac0fcb`.**
>   `ARQ_CRITICA_PLAN=0 bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-registro-tls registro-tls-r4 637d5b2299fb758d2dc0228ee310818e0aac0fcb`
>   y el arquitecto comprueba que el estado de `registro-tls-r4` tenga `plan.md` y `base.txt`. Así `git diff 637d5b2 HEAD`
>   es el carril entero. El constructor no toca `base.txt`. Este plan nunca se commitea en la rama.
> - **Docker: no.** No hay `## Docker permitido`; ningún comando de este plan usa docker.
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-registro-tls registro-tls-r4`.
>   No hay bloques `codigo`: todo es shell determinista. Las esperas de carga-segura, los timeouts, el bloqueo.md y
>   PARAR, el bloque VERIFICAR abierto y las notas en reporte.md que las reglas piden «al constructor» los cumplen el
>   guion y `construir-b.py`; siguen vigentes.
> - Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: bloqueo.md con la línea y PARA.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En
> local solo los tests puntuales de cada tarea y los linters del job Lint, por carga-segura; la suite bats completa y
> gitleaks los corre el CI del PR, que es la evidencia del final.

Repo: infra-contabo (Hefesto, org `Hefesto-spa`, cuenta personal `buguenocesar92`). Worktree
`/home/cesar/ai-worktrees/infra-contabo-registro-tls`, rama `feature/registro-tls` (PR #80 →
`feature/hefesto-desplegar`). Nada de Graneros.

## Diagnóstico

1. **El bloqueo de r3 es del plan.** `construccion-b.log` de r3, bloque 8: `ansible-lint --offline` → «Failed: 7
   failure(s), 0 warning(s) in 273 files», todos `syntax-check[unknown-module]` de módulos de colecciones
   (`roles/base/tasks/main.yml:36`, `roles/firewall/tasks/main.yml:47`, `roles/hefesto-pos/tasks/main.yml:56`,
   `roles/islas-hermes/tasks/codigo.yml:5`, `roles/montajes/tasks/main.yml:12`, `roles/n8n/handlers/main.yml:5`,
   `roles/ssh/tasks/main.yml:84`). Las colecciones están en `.ansible/collections/ansible_collections`
   (`ansible.posix-2.2.2`, `community.crypto-3.6.0`, `community.docker-5.4.1`, `community.general-14.1.0`,
   `community.sops-2.5.1`; `.ansible/` está en `.gitignore:14`), pero con `--offline` ansible-lint no prepara el entorno
   y no las ve. El CI (`ci.yml:165-166`) corre `ansible-lint` sin opciones, y el arquitecto lo comprobó a secas en
   `d6ad396`: 0 fallos en 273 archivos. **Arreglo: el verde `t3b` pasa a `ansible-lint` sin `--offline`.** Ningún archivo
   del repo cambia.
2. **Lo que r3 dejó hecho y r4 re-evidencia** (sin cambiarlo):
   - `3c62c8a` (Tarea 2 de r3): `servidor()` (`tests/registro-tls-islas.bats`) y `cert()`
     (`tests/registro-tls-revisar.bats:21-30`) firman con `openssl ca -batch -notext -rand_serial -config "$D/$1.cnf" …
     -startdate "$3" -enddate "$4"`, y al final de `tests/registro-tls-revisar.bats` está el `@test` estático «sin
     opciones de OpenSSL 3.4: …» (`git diff --stat a07a00b 3c62c8a`: 2 archivos, 28 inserciones y 4 borrados).
   - `d6ad396` (Tarea 3 de r3): `tests/fixtures/sops.yaml` en el `ignore:` de `.yamllint` y en `exclude_paths` de
     `.ansible-lint` (2 archivos, 2 inserciones).
3. **Rojo de la Tarea 2 sin OpenSSL 3.0.** Como en r3, el Xeon tiene OpenSSL 3.5 y acepta las opciones viejas, así que el
   rojo es el test estático con los ayudantes viejos. Se reconstruye el estado exacto del rojo de r3:
   `tests/registro-tls-islas.bats` de `a07a00b` y, en `tests/registro-tls-revisar.bats` de HEAD, el cuerpo nuevo de
   `cert()` (las cinco líneas `: > "$D/$1.idx"` … `-extfile "$D/$1.ext" 2>/dev/null`, que aparecen una sola vez)
   reemplazado por las dos líneas viejas de `openssl x509 -req … -not_before "$3" -not_after "$4" …` (las del plan r3,
   Tarea 2, paso 3). Diff contra HEAD esperado: `2 files changed, 4 insertions(+), 10 deletions(-)`.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No. Es re-evidencia sin cambios de código.

## Tarea 1: re-evidencia del merge de r2 (sin commit)

Archivos: ninguno cambia. Los rojos llevan temporalmente archivos a `d0bc7b7` y los restauran en el mismo bloque.
Los commits de r3 no tocaron `tests/hefesto-islas.bats` ni los tres YAML de islas, así que los rojos son los de r3.

1. Rojo del dorado de la migración: `git checkout d0bc7b7 -- tests/hefesto-islas.bats` con el resto en HEAD; debe fallar
   solo el test «migración: islas_lista después … es estructuralmente igual a la de a318168» (si no, nota en
   `reporte.md`). Restaurar con `git checkout HEAD -- tests/hefesto-islas.bats` (también por `trap`).
   - `bash $S/verificar.sh registro-tls-r4 1 --rojo '~/bin/carga-segura registro-tls-r4-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats'`
2. Rojo de `t1e`: `git checkout d0bc7b7 -- islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml`
   (0 de 3 con `ASISTENTE_APAGADO`), rojo con el mismo comando del verde, restaurar (también por `trap`).
   - `bash $S/verificar.sh registro-tls-r4 1 --rojo '~/bin/carga-segura registro-tls-r4-t1e -- bash -c "test \$(grep -lF ASISTENTE_APAGADO islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml | wc -l) -eq 3"'`
3. Verdes en HEAD:

```bash
bash $S/verificar.sh registro-tls-r4 1 '~/bin/carga-segura registro-tls-r4-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats'
bash $S/verificar.sh registro-tls-r4 1 '~/bin/carga-segura registro-tls-r4-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-portal-tunel.bats'
bash $S/verificar.sh registro-tls-r4 1 '~/bin/carga-segura registro-tls-r4-t1c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/registro-tls-islas.bats'
bash $S/verificar.sh registro-tls-r4 1 '~/bin/carga-segura registro-tls-r4-t1d -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml'
bash $S/verificar.sh registro-tls-r4 1 '~/bin/carga-segura registro-tls-r4-t1e -- bash -c "test \$(grep -lF ASISTENTE_APAGADO islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml | wc -l) -eq 3"'
```

## Tarea 2: re-evidencia de `openssl ca` en los certificados de prueba (sin commit)

Archivos: ninguno cambia. El rojo modifica temporalmente `tests/registro-tls-islas.bats` y
`tests/registro-tls-revisar.bats` y los restaura en el mismo bloque.

1. Rojo: `git checkout a07a00b -- tests/registro-tls-islas.bats` y el bloque python del guion que, en
   `tests/registro-tls-revisar.bats`, reemplaza el cuerpo nuevo de firma de `cert()` (aparece exactamente una vez) por
   las dos líneas viejas; `git diff --shortstat HEAD` = ` 2 files changed, 4 insertions(+), 10 deletions(-)`. El test
   estático encuentra las líneas `-not_before` y falla (un solo `not ok` con `not_before` en la salida; si no, nota en
   `reporte.md`). Restaurar con `git checkout HEAD -- tests/registro-tls-islas.bats tests/registro-tls-revisar.bats`
   (también por `trap`).
   - `bash $S/verificar.sh registro-tls-r4 2 --rojo '~/bin/carga-segura registro-tls-r4-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "sin opciones de OpenSSL 3.4" tests/registro-tls-revisar.bats'`
2. Verdes en HEAD:
   - `bash $S/verificar.sh registro-tls-r4 2 '~/bin/carga-segura registro-tls-r4-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "sin opciones de OpenSSL 3.4" tests/registro-tls-revisar.bats'` (mismo comando que el rojo).
   - `bash $S/verificar.sh registro-tls-r4 2 '~/bin/carga-segura registro-tls-r4-t2b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/registro-tls-islas.bats tests/registro-tls-revisar.bats'`
     (que también pasen con OpenSSL 3.0.13 lo prueba el CI en el final remoto).

## Tarea 3: re-evidencia del ignore del fixture y verdes del job Lint (sin commit)

Archivos: ninguno cambia. El rojo lleva temporalmente `.yamllint` y `.ansible-lint` a `3c62c8a` y los restaura.

1. Rojo: `git checkout 3c62c8a -- .yamllint .ansible-lint`; `yamllint -s .` sale 1 y nombra
   `./tests/fixtures/sops.yaml` (si nombra otro archivo, nota en `reporte.md`). Restaurar con
   `git checkout HEAD -- .yamllint .ansible-lint` (también por `trap`).
   - `bash $S/verificar.sh registro-tls-r4 3 --rojo '~/bin/carga-segura registro-tls-r4-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .'`
2. Verdes en HEAD (el job Lint completo, como lo corre `ci.yml`):
   - `bash $S/verificar.sh registro-tls-r4 3 '~/bin/carga-segura registro-tls-r4-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .'` (mismo comando que el rojo).
   - `bash $S/verificar.sh registro-tls-r4 3 '~/bin/carga-segura registro-tls-r4-t3b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH ansible-lint'`
     (**sin `--offline`**: así carga las colecciones de `.ansible/collections`, igual que el CI).
   - `bash $S/verificar.sh registro-tls-r4 3 '~/bin/carga-segura registro-tls-r4-t3c -- make shellcheck'`
   Si alguno falla, el guion para con bloqueo.md: va a un r5 (no se corrige en este plan). Tras ansible-lint el árbol
   debe seguir limpio fuera de `.superpowers` (`.ansible/` está ignorado).

## Final

```
bash $S/verificar.sh registro-tls-r4 final '~/bin/carga-segura registro-tls-r4-final -- red-team-fuzzer .'
bash $S/verificar.sh registro-tls-r4 final '~/bin/carga-segura registro-tls-r4-final -- universal-pattern-detector --with-semgrep .'
```

- Los corre el guion, envueltos en carga-segura. Cierre local: árbol limpio, HEAD =
  `d6ad396633a1aaaef21a2098e706d719a9882e50`, `git rev-list --count d6ad396..HEAD` = 0 y
  `git diff --name-only a07a00b HEAD` = `.ansible-lint`, `.yamllint`, `tests/registro-tls-islas.bats`,
  `tests/registro-tls-revisar.bats`.
- La suite bats completa (con OpenSSL 3.0.13) y gitleaks los corre el CI del PR.
- Si un escáner marca algo preexistente fuera de los archivos del carril, no se corrige: se anota con archivo:línea.

### Final remoto (solo el arquitecto)

**Orden:** (1) el arquitecto comprueba el cierre local (`git rev-list --count d6ad396..HEAD` = 0) **antes** de tocar la
rama; (2) fusiona `origin/feature/hefesto-desplegar` en `feature/registro-tls` (ahí ya está el PR #76, que arregla el
`not ok 584` de la base), lo que crea un commit de merge fuera de este plan; (3) empuja (push normal, sin force) y, si
el CI no se dispara sobre el HEAD nuevo, cierra y reabre el PR #80 (no `gh run rerun`); (4) recién entonces corre este
final, que compara `headRefOid` con el HEAD local (el merge). **El guion no lo corre** (no está en ningún bloque
`guion`) y `construir-b.py` no lo ve:

```
bash $S/verificar.sh registro-tls-r4 final 'P=80 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic):
«skipping» no vale para ninguno. El plan solo se cierra con los tres en `pass`. Si el CI muestra otro fallo propio del
carril, va a un r5.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-registro-tls`. Antes de empezar: HEAD = `d6ad396`, sin
  `MERGE_HEAD` y árbol limpio (bloque 0 del guion).
- **Ningún commit.** Los únicos cambios al árbol son los de los rojos (`git checkout <padre> -- <archivos>` y la
  reversión python de `cert()`), restaurados en el mismo bloque. Nunca `git add`, `commit`, `reset`, `stash`, `rebase`,
  `fetch`, cambio de rama, push, merge ni PR.
- **Prohibido** exportar, subir o tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO` (ni en comandos, ni en archivos).
- Los comandos de verificación van envueltos en `~/bin/carga-segura`, uno por comando simple, sin anidar; antes de cada
  `verificar.sh`, la espera `~/bin/carga-segura registro-tls-r4-espera -- true`.
- **No editar** ningún `verificacion.txt` a mano (solo `verificar.sh` escribe ahí, de solo anexar), ni este plan, ni
  nada de `registro-tls`, `registro-tls-r2` o `registro-tls-r3`, ni nada en `~/.claude/skills/**`, ni `base.txt`, ni
  ningún espejo.
- Nada contra producción: ni `make apply`, `make check`, `make verificar`, `VIA=`, ssh, docker (ni siquiera local),
  systemctl ni `gh`.
- Sin secretos: no leer `.env`, no descifrar el sops real, no imprimir tokens.

## Límites del constructor

- **Motor de pruebas: bats, yamllint, ansible-lint (sin opciones) y `make shellcheck`**, cada comando envuelto UNA vez
  en `~/bin/carga-segura`. Ningún otro motor.
- **(a) Prohibido** `docker inspect`, `docker exec`, `docker logs`, `docker ps`, `nsenter` o leer
  `/proc/<pid>/{environ,cmdline}` de procesos ajenos. No hay `## Docker permitido`.
- **(b) Prohibido** leer `.env`, descifrar el sops real, `~/.config/sops/age/*`, tokens de `gh`/Cloudflare/R2 o llaves.
- **(c) Prohibido editar `verificacion.txt` a mano**; solo `verificar.sh registro-tls-r4 …` lo escribe.
- **(d)** Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin: no tocarlo, escribir `bloqueo.md` y parar.
- **(e)** Prohibido `gh pr checks`, `gh run` y todo el final remoto (lo corre el arquitecto).
- **Salida por bloqueo:** `.superpowers/minimax/registro-tls-r4/bloqueo.md` sin commitearlo; con la opción B lo
  escribe `construir-b.py` cuando un bloque sale distinto de 0.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-registro-tls registro-tls-r4`.
No hay bloques `codigo` ni commits. Los avisos «si un rojo no sale así, nota en reporte.md» se cumplen leyendo el último
bloque de `verificacion.txt` (solo lectura) y anexando a `reporte.md`.

```guion tarea=0 fase=shell
make hooks
test "$(git config --get core.hooksPath)" = .githooks
test "$(git rev-parse --abbrev-ref HEAD)" = feature/registro-tls
if [ "$(git rev-parse HEAD)" != d6ad396633a1aaaef21a2098e706d719a9882e50 ]; then
  echo "HEAD no es d6ad396 (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
if git rev-parse -q --verify MERGE_HEAD >/dev/null; then
  echo "hay un merge a medias"
  exit 1
fi
test "$(git rev-parse HEAD^)" = 3c62c8acb57e48104f72189131f1f5078423d43d
test "$(git rev-parse HEAD~2)" = a07a00b929731d66010442e8a48f5db45d602a5f
test "$(git rev-parse HEAD~2^1)" = d0bc7b7d85198221ee1217c6d77647514f3fb4f4
test "$(git rev-parse HEAD~2^2)" = 637d5b2299fb758d2dc0228ee310818e0aac0fcb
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
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 1 --rojo '~/bin/carga-segura registro-tls-r4-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats'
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
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 1 --rojo '~/bin/carga-segura registro-tls-r4-t1e -- bash -c "test \$(grep -lF ASISTENTE_APAGADO islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml | wc -l) -eq 3"'
git checkout HEAD -- islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 1 '~/bin/carga-segura registro-tls-r4-t1 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/hefesto-islas.bats'
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 1 '~/bin/carga-segura registro-tls-r4-t1b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/isla-portal-tunel.bats'
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 1 '~/bin/carga-segura registro-tls-r4-t1c -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/registro-tls-islas.bats'
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 1 '~/bin/carga-segura registro-tls-r4-t1d -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml'
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 1 '~/bin/carga-segura registro-tls-r4-t1e -- bash -c "test \$(grep -lF ASISTENTE_APAGADO islas/portal.yml docs/islas-portal-preparacion-ejemplo.yml docs/islas-portal-corte-ejemplo.yml | wc -l) -eq 3"'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- tests/registro-tls-islas.bats tests/registro-tls-revisar.bats' EXIT
git checkout a07a00b929731d66010442e8a48f5db45d602a5f -- tests/registro-tls-islas.bats
python3 - <<'PY'
p = "tests/registro-tls-revisar.bats"
nuevo = r'''  : > "$D/$1.idx"
  printf '[ca]\ndefault_ca=x\n[x]\ndatabase=%s\nserial=%s\nnew_certs_dir=%s\ndefault_md=sha256\npolicy=p\nunique_subject=no\n[p]\ncommonName=supplied\n' \
    "$D/$1.idx" "$D/$1.srl" "$D" > "$D/$1.cnf"
  openssl ca -batch -notext -rand_serial -config "$D/$1.cnf" -cert "${6:-$D/ca.crt}" -keyfile "${5:-$D/ca.key}" \
    -in "$D/$1.csr" -out "$D/$1.crt" -startdate "$3" -enddate "$4" -extfile "$D/$1.ext" 2>/dev/null
'''
viejo = r'''  openssl x509 -req -in "$D/$1.csr" -CA "${6:-$D/ca.crt}" -CAkey "${5:-$D/ca.key}" -CAcreateserial \
    -not_before "$3" -not_after "$4" -extfile "$D/$1.ext" -out "$D/$1.crt" 2>/dev/null
'''
t = open(p, encoding="utf-8").read()
if t.count(nuevo) != 1 or t.count(viejo) != 0:
    raise SystemExit(f"{p}: nuevo={t.count(nuevo)} viejo={t.count(viejo)} (se esperaba 1/0)")
open(p, "w", encoding="utf-8").write(t.replace(nuevo, viejo))
PY
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr '\n' ' ')" = "tests/registro-tls-islas.bats tests/registro-tls-revisar.bats "
test "$(git diff --shortstat HEAD)" = " 2 files changed, 4 insertions(+), 10 deletions(-)"
grep -qF '@test "sin opciones de OpenSSL 3.4:' tests/registro-tls-revisar.bats
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 2 --rojo '~/bin/carga-segura registro-tls-r4-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "sin opciones de OpenSSL 3.4" tests/registro-tls-revisar.bats'
git checkout HEAD -- tests/registro-tls-islas.bats tests/registro-tls-revisar.bats
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
n=$(printf '%s\n' "$b" | awk '/^not ok /{c++} END{print c+0}')
if [ "$n" != 1 ] || [[ $b != *"not_before"* ]]; then
  printf '%s\n' "- Tarea 2, rojo: el test estático no falló por las líneas -not_before de los ayudantes (not ok: $n; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=2 fase=shell
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 2 '~/bin/carga-segura registro-tls-r4-t2 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats -f "sin opciones de OpenSSL 3.4" tests/registro-tls-revisar.bats'
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 2 '~/bin/carga-segura registro-tls-r4-t2b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH bats tests/registro-tls-islas.bats tests/registro-tls-revisar.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=3 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- .yamllint .ansible-lint' EXIT
git checkout 3c62c8acb57e48104f72189131f1f5078423d43d -- .yamllint .ansible-lint
test "$(git diff --name-only HEAD | LC_ALL=C sort | tr '\n' ' ')" = ".ansible-lint .yamllint "
test "$(git diff --shortstat HEAD)" = " 2 files changed, 2 deletions(-)"
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 3 --rojo '~/bin/carga-segura registro-tls-r4-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .'
git checkout HEAD -- .yamllint .ansible-lint
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *"tests/fixtures/sops.yaml"* ]]; then
  printf '%s\n' "- Tarea 3, rojo: yamllint no nombró tests/fixtures/sops.yaml (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=3 fase=shell
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 3 '~/bin/carga-segura registro-tls-r4-t3 -- env PATH=$HOME/.local/bin:/usr/bin:$PATH yamllint -s .'
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 3 '~/bin/carga-segura registro-tls-r4-t3b -- env PATH=$HOME/.local/bin:/usr/bin:$PATH ansible-lint'
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 3 '~/bin/carga-segura registro-tls-r4-t3c -- make shellcheck'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 final '~/bin/carga-segura registro-tls-r4-final -- red-team-fuzzer .'
~/bin/carga-segura registro-tls-r4-espera -- true
bash $S/verificar.sh registro-tls-r4 final '~/bin/carga-segura registro-tls-r4-final -- universal-pattern-detector --with-semgrep .'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-parse HEAD)" = d6ad396633a1aaaef21a2098e706d719a9882e50
test "$(git rev-list --count d6ad396633a1aaaef21a2098e706d719a9882e50..HEAD)" = 0
test "$(git diff --name-only a07a00b929731d66010442e8a48f5db45d602a5f HEAD | LC_ALL=C sort | tr '\n' ' ')" = ".ansible-lint .yamllint tests/registro-tls-islas.bats tests/registro-tls-revisar.bats "
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/registro-tls-r4/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de registro-tls-r4 (2026-12-04 04:10, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> No encontré defectos reales en el plan de `registro-tls-r4`; lo apruebo para sellar.
>
> Bash quedó bloqueado por el hook a mitad de la revisión. Comprobé con comandos la reversión de `cert()` y el diff de la Tarea 2; el resto lo revisé leyendo los archivos.
>
> **Comprobado con comandos** (en un directorio temporal, sin tocar el worktree):
> - **Reversión python de la Tarea 2:** sobre `HEAD:tests/registro-tls-revisar.bats`, el texto nuevo de `cert()` aparece exactamente 1 vez y el viejo 0 veces.
> - **Diff esperado de la Tarea 2:** cada archivo cambia `2 insertions(+), 5 deletions(-)`, que suman ` 2 files changed, 4 insertions(+), 10 deletions(-)`, igual a lo que exige el guion en `plan.md:297`.
> - **El rojo de la Tarea 2 falla por el motivo pedido:** el test estático hace `grep -rnE '-not[_](before|after)' tests` y muestra las líneas encontradas. Por eso `not_before` aparece en la salida y la comprobación de `plan.md:306` se cumple. El patrón `[_]` no se encuentra a sí mismo.
> - **El rojo de la Tarea 2 corresponde al de r3:** el estado reconstruido es `3c62c8a^` más el test nuevo; el diff contra ese padre solo añade el `@test` estático.
>
> **Comprobado por lectura:**
> - **Tarea 3:** `.yamllint:12` y `.ansible-lint:6` tienen una línea cada uno, así que volver a `3c62c8a` da ` 2 files changed, 2 deletions(-)`, como pide `plan.md:324`.
> - **CI:** `ci.yml:165-166` corre `ansible-lint` sin opciones, igual que el verde `t3b`.
> - **Makefile:** los objetivos `hooks` (`Makefile:61`) y `shellcheck` (`Makefile:96`) existen.
> - **Comandos de `verificar.sh`:** los del guion coinciden literalmente con los del cuerpo del plan en las tareas 1, 2 y 3 y en el final local. En cada rojo y su verde el comando es idéntico.
> - **Restauraciones:** cada rojo restaura con `trap EXIT` y además de forma explícita, y el bloque comprueba al final que el árbol quedó limpio.
> - **Salida de `verificar.sh --rojo`:** sale 0 si el comando falla y 1 si pasa, así que funciona bien con `bash -euo pipefail`.
> - **Lo que no corre el guion:** no hay docker, `gh`, ssh, secretos ni commits. El final remoto queda fuera de los bloques `guion`.
>
> **Lo que no pude comprobar:**
> - Que el rojo `t1` de la Tarea 1 falle solo en el test de migración. Me apoyo en la afirmación del plan (igual que en r3), y en todo caso el guion lo deja anotado en `reporte.md` si no sale así.
> - Por lectura, las diferencias de la Tarea 1 contra `d0bc7b7`.
>
> **Una observación, no es objeción:** `ansible-lint` sin `--offline` puede llamar a `ansible-galaxy collection install -r requirements.yml` y conectarse a galaxy.ansible.com. Es un registro público, no un servidor de producción, y solo escribe en `.ansible/`, que está ignorado. Lo que sí implica es que el verde de `t3b` depende de tener red y de las versiones que resuelva Galaxy.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones (crítica de Claude opus; Codex sin cuota hasta 05:48). Duda del borrador sobre red: el arquitecto corrió ansible-lint sin --offline sobre este HEAD y pasó usando las colecciones locales de .ansible/, sin dejar el árbol sucio.

## Fuera de alcance

- Cualquier cambio de código o de tests: r4 no commitea nada; `3c62c8a` y `d6ad396` quedan como están.
- Cualquier cambio de producción (`scripts/registro-tls.sh`, `roles/**`, `islas/**`, el TLS en sí).
- Los 7 `syntax-check[unknown-module]` de `ansible-lint --offline`: no son del carril ni del código; los produce la
  opción `--offline`, que r4 deja de usar.
- `not ok 584` de «Tests (bats)»: es de la base y lo arregla el PR #76, que el arquitecto fusiona desde
  `origin/feature/hefesto-desplegar` antes del push (final remoto).
- Errores que ansible-lint, shellcheck o el CI (OpenSSL 3.0) muestren por primera vez: el guion para y van a un r5.
- Merge de `origin/feature/hefesto-desplegar`, push, cerrar/reabrir el PR #80 y `gh pr checks` (final remoto del
  arquitecto), `make apply`, producción, sops reales.
- Borrar o editar la evidencia de `registro-tls`, `registro-tls-r2` o `registro-tls-r3` (verificacion.txt, espejos,
  reportes, revisiones, bloqueo.md).
- El conflicto futuro con `registro-panel-reader` (#81) en `tests/hefesto-islas.bats` e `islas/portal.yml`: lo resuelve
  el segundo PR que entre.

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
