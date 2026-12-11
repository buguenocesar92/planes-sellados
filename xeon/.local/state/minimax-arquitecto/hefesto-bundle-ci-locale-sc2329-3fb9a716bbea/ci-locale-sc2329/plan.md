# Plan `ci-locale-sc2329`

## Diagnóstico

- `Makefile:5-6,36-37` ejecuta `shellcheck -x` sobre scripts con funciones `plan_*`/`hacer_*` invocadas indirectamente.
- La corrección de `SC2329` ya está aplicada en:
  - `scripts/ciclo/alta.sh:12`
  - `scripts/ciclo/eliminar.sh:2`
  - `scripts/ciclo/lib/pausa.sh:2`
- `tests/estaticos/makefile.bats:16-24` ya verifica que `SC2317,SC2329` estén juntos y que no exista una supresión global.
- `.github/workflows/ci.yml:12-18` ya fija el locale del job completo:
  ```yaml
  env:
    LANG: C.UTF-8
    LC_ALL: C.UTF-8
  ```
- `tests/estaticos/makefile.bats:55-68` ya prueba el locale del job y que ShellCheck pueda imprimir `→` sin `commitBuffer`.
- `tests/lib/comun.bash:1-4` está restaurado al contrato original, incluyendo `export LC_ALL=C`. No debe volver a eliminarse: la revisión anterior comprobó que hacerlo omite tests con nombres no ASCII.
- `git rev-list --count 08045b9..HEAD` devuelve `2`. La rama ya contiene exactamente los dos commits de tarea esperados.
- `git diff --check 08045b9..HEAD` detecta una línea vacía final en `tests/estaticos/makefile.bats:69`; debe eliminarse y enmendarse el segundo commit.
- `origin/main` avanzó hasta `2892754` y ya no es la base de este carril. La base estable e inmutable de la tarea es `08045b9`.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección localizada de configuración de CI, supresiones de lint y pruebas estáticas; no hay comportamiento ni responsabilidades que encapsular mediante un patrón.

## Cambios al plan

Se mantiene el criterio funcional original: corregir `SC2329` y garantizar UTF-8 para ShellCheck.

Se cambia únicamente el ancla de verificación de commits de `origin/main` a `08045b9`, porque la referencia remota avanzó con cambios ajenos a este carril. Rebasar contra el `origin/main` actual ampliaría el diff y violaría el alcance.

## Tarea 1: SC2329 en los despachadores — cumplida

**Archivos exactos:** ninguno adicional. Conservar sin cambios:

- `scripts/ciclo/alta.sh`
- `scripts/ciclo/eliminar.sh`
- `scripts/ciclo/lib/pausa.sh`
- `tests/estaticos/makefile.bats`

Las directivas deben permanecer exactamente así:

```bash
# shellcheck disable=SC2317,SC2329,SC2016
```

El comentario existente después de la directiva debe conservarse.

**Test TDD completo:**

```bash
@test "shellcheck: los scripts que despachan plan_*/hacer_* por nombre desactivan SC2317 y SC2329 juntos" {
  local f
  for f in scripts/ciclo/alta.sh scripts/ciclo/eliminar.sh scripts/ciclo/lib/pausa.sh; do
    grep -Eq '^# shellcheck disable=([A-Z0-9,]*,)?SC2317,SC2329(,[A-Z0-9]+)* ' "$RAIZ/$f" \
      || { echo "falta SC2329 junto a SC2317 en $f"; return 1; }
  done
  [ ! -e "$RAIZ/.shellcheckrc" ] || ! grep -q 'SC2329' "$RAIZ/.shellcheckrc"
}
```

Rojo histórico: el test fallaba en `scripts/ciclo/alta.sh` y ShellCheck 0.11 informaba `SC2329`.

**Verificación exacta:**

```bash
bats --filter 'shellcheck: los scripts que despachan' tests/estaticos/makefile.bats
```

Salida esperada:

```text
1..1
ok 1 shellcheck: los scripts que despachan plan_*/hacer_* por nombre desactivan SC2317 y SC2329 juntos
```

**Criterios de aceptación:**

- Las tres directivas contienen `SC2317,SC2329`.
- No existe `.shellcheckrc` con `SC2329`.
- No se modifican otros scripts ni se añade una supresión global.
- La tarea permanece en el primer commit desde `08045b9`.

## Tarea 2: Locale UTF-8 y preservación del locale de Bats

**Archivos exactos:**

- `.github/workflows/ci.yml`
- `tests/estaticos/makefile.bats`
- `tests/lib/comun.bash`

**Qué cambiar:**

1. Mantener en `.github/workflows/ci.yml`, inmediatamente después de `runs-on`, este bloque exacto:

   ```yaml
       # shellcheck (Haskell) revienta al citar «→» si el runner no tiene locale UTF-8.
       env:
         LANG: C.UTF-8
         LC_ALL: C.UTF-8
   ```

2. Mantener en `tests/estaticos/makefile.bats` exactamente estos dos tests, sin agregar pruebas alternativas:

   ```bash
   @test "CI: el job de pruebas corre con LANG y LC_ALL en C.UTF-8" {
     run python3 -c 'import sys, yaml; j = yaml.safe_load(open(sys.argv[1]))["jobs"]["pruebas"].get("env") or {}; sys.exit(0 if j.get("LANG") == "C.UTF-8" and j.get("LC_ALL") == "C.UTF-8" else 1)' "$RAIZ/.github/workflows/ci.yml"
     [ "$status" -eq 0 ] || { echo "falta env LANG/LC_ALL=C.UTF-8 en jobs.pruebas de ci.yml"; return 1; }
   }

   @test "shellcheck con C.UTF-8 informa un aviso sobre una línea con «→» en vez de reventar" {
     local f="$BATS_TEST_TMPDIR/flecha.sh"
     printf '#!/usr/bin/env bash\nsin_uso="→ flecha"\n' >"$f"
     LANG=C.UTF-8 LC_ALL=C.UTF-8 run shellcheck "$f"
     [ "$status" -eq 1 ]
     [[ "$output" == *"SC2034"* ]]
     [[ "$output" == *"→"* ]]
     [[ "$output" != *"commitBuffer"* ]]
   }
   ```

3. `tests/lib/comun.bash` debe conservar exactamente estas cuatro líneas:

   ```bash
   # Utilidades compartidas por los tests bats.
   RAIZ="$(cd "$(dirname "${BATS_TEST_FILENAME}")/../.." && pwd)"
   export RAIZ
   export LC_ALL=C
   ```

   No añadir comentarios sobre UTF-8 ni quitar `export LC_ALL=C`.

4. Eliminar solamente la línea vacía final de `tests/estaticos/makefile.bats`, para que `git diff --check` sea limpio.

**Test TDD completo:**

```bash
@test "CI: el job de pruebas corre con LANG y LC_ALL en C.UTF-8" {
  run python3 -c 'import sys, yaml; j = yaml.safe_load(open(sys.argv[1]))["jobs"]["pruebas"].get("env") or {}; sys.exit(0 if j.get("LANG") == "C.UTF-8" and j.get("LC_ALL") == "C.UTF-8" else 1)' "$RAIZ/.github/workflows/ci.yml"
  [ "$status" -eq 0 ] || { echo "falta env LANG/LC_ALL=C.UTF-8 en jobs.pruebas de ci.yml"; return 1; }
}

@test "shellcheck con C.UTF-8 informa un aviso sobre una línea con «→» en vez de reventar" {
  local f="$BATS_TEST_TMPDIR/flecha.sh"
  printf '#!/usr/bin/env bash\nsin_uso="→ flecha"\n' >"$f"
  LANG=C.UTF-8 LC_ALL=C.UTF-8 run shellcheck "$f"
  [ "$status" -eq 1 ]
  [[ "$output" == *"SC2034"* ]]
  [[ "$output" == *"→"* ]]
  [[ "$output" != *"commitBuffer"* ]]
}
```

**Verificación exacta:**

```bash
bats --filter 'CI: el job de pruebas corre con LANG' tests/estaticos/makefile.bats
bats --filter 'shellcheck con C.UTF-8 informa' tests/estaticos/makefile.bats
yamllint -d relaxed .github/workflows/ci.yml
cmp <(git show 08045b9:tests/lib/comun.bash) tests/lib/comun.bash
git diff --check 08045b9..HEAD
```

Salidas esperadas:

```text
1..1
ok 1 CI: el job de pruebas corre con LANG y LC_ALL en C.UTF-8
```

```text
1..1
ok 1 shellcheck con C.UTF-8 informa un aviso sobre una línea con «→» en vez de reventar
```

`yamllint` puede emitir advertencias de longitud ya existentes, pero debe terminar con código `0`. `cmp` y `git diff --check` no deben producir salida ni errores.

**Criterios de aceptación:**

- `LANG` y `LC_ALL` están en `jobs.pruebas.env`, no en pasos individuales.
- `tests/lib/comun.bash` coincide byte a byte con `08045b9`.
- No se modifican `Makefile`, versiones de Actions, permisos ni otros pasos del workflow.
- No se agregan tests fuera de los dos bloques especificados.
- El segundo commit se enmienda; no se crea un tercer commit.

## Tarea 3: Historia de commits — cumplida, conservar

**Archivos exactos:** ninguno. Es una verificación de historia local.

No ejecutar rebase contra el `origin/main` actual ni crear commits adicionales. Si la Tarea 2 requiere eliminar la línea vacía final, debe hacerse mediante `git commit --amend --no-edit` sobre el segundo commit.

**Test completo:**

```bash
#!/usr/bin/env bash
set -euo pipefail

base=08045b9
mapfile -t commits < <(git rev-list --reverse "$base..HEAD")

test "${#commits[@]}" -eq 2

test "$(git diff-tree --no-commit-id --name-only -r "${commits[0]}" | sort | paste -sd, -)" = \
  "scripts/ciclo/alta.sh,scripts/ciclo/eliminar.sh,scripts/ciclo/lib/pausa.sh,tests/estaticos/makefile.bats"

test "$(git diff-tree --no-commit-id --name-only -r "${commits[1]}" | sort | paste -sd, -)" = \
  ".github/workflows/ci.yml,tests/estaticos/makefile.bats"

test -z "$(git diff --name-only "$base..HEAD" | grep -x 'tests/lib/comun.bash' || true)"
test -z "$(git status --porcelain)"
git diff --check "$base..HEAD"

printf '%s\n' 'historia: ok'
```

**Verificación exacta:**

```bash
git rev-list --count 08045b9..HEAD
git log --oneline --reverse 08045b9..HEAD
git status --short
git diff --check 08045b9..HEAD
```

Salida esperada:

```text
2
268cde1 fix(lint): desactiva SC2329 junto a SC2317 en los despachadores
1780229 ci: fija C.UTF-8 en el job de pruebas para shellcheck
```

`git status --short`, `git diff --check` y la prueba completa no deben producir errores.

**Criterios de aceptación:**

- Exactamente dos commits desde `08045b9`.
- El primer commit contiene solo la Tarea 1.
- El segundo commit contiene `.github/workflows/ci.yml` y `tests/estaticos/makefile.bats`.
- `tests/lib/comun.bash` no aparece en el diff de la tarea.
- El árbol queda limpio.
- No se crea ni modifica `log.txt`.

## Fuera de alcance

- No tocar `Makefile`.
- No cambiar versiones o hashes de Actions.
- No cambiar otros pasos, jobs, permisos ni comandos del workflow.
- No crear `.shellcheckrc`.
- No añadir supresiones de otros códigos ShellCheck.
- No tocar `.githooks/`, `.env`, archivos de credenciales, llaves, certificados ni archivos sops.
- No ejecutar ni inspeccionar Docker, contenedores, procesos o servicios.
- No modificar la lógica de `tests/lib/comun.bash` fuera de conservar exactamente `export LC_ALL=C`.
- No ejecutar `make test-n8n` ni pruebas e2e de n8n.
- No rebasar contra el `origin/main` actual.
- No ampliar el diff más allá de los cinco archivos funcionales y la corrección de la línea vacía final.

PLAN_LISTO
# Plan `ci-locale-sc2329`

## Diagnóstico

- `Makefile:5-6,36-37` ejecuta `shellcheck -x` sobre scripts con funciones `plan_*`/`hacer_*` invocadas indirectamente.
- La corrección de `SC2329` ya está aplicada en:
  - `scripts/ciclo/alta.sh:12`
  - `scripts/ciclo/eliminar.sh:2`
  - `scripts/ciclo/lib/pausa.sh:2`
- `tests/estaticos/makefile.bats:16-24` ya verifica que `SC2317,SC2329` estén juntos y que no exista una supresión global.
- `.github/workflows/ci.yml:12-18` ya fija el locale del job completo:
  ```yaml
  env:
    LANG: C.UTF-8
    LC_ALL: C.UTF-8
  ```
- `tests/estaticos/makefile.bats:55-68` ya prueba el locale del job y que ShellCheck pueda imprimir `→` sin `commitBuffer`.
- `tests/lib/comun.bash:1-4` está restaurado al contrato original, incluyendo `export LC_ALL=C`. No debe volver a eliminarse: la revisión anterior comprobó que hacerlo omite tests con nombres no ASCII.
- `git rev-list --count 08045b9..HEAD` devuelve `2`. La rama ya contiene exactamente los dos commits de tarea esperados.
- `git diff --check 08045b9..HEAD` detecta una línea vacía final en `tests/estaticos/makefile.bats:69`; debe eliminarse y enmendarse el segundo commit.
- `origin/main` avanzó hasta `2892754` y ya no es la base de este carril. La base estable e inmutable de la tarea es `08045b9`.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección localizada de configuración de CI, supresiones de lint y pruebas estáticas; no hay comportamiento ni responsabilidades que encapsular mediante un patrón.

## Cambios al plan

Se mantiene el criterio funcional original: corregir `SC2329` y garantizar UTF-8 para ShellCheck.

Se cambia únicamente el ancla de verificación de commits de `origin/main` a `08045b9`, porque la referencia remota avanzó con cambios ajenos a este carril. Rebasar contra el `origin/main` actual ampliaría el diff y violaría el alcance.

## Tarea 1: SC2329 en los despachadores — cumplida

**Archivos exactos:** ninguno adicional. Conservar sin cambios:

- `scripts/ciclo/alta.sh`
- `scripts/ciclo/eliminar.sh`
- `scripts/ciclo/lib/pausa.sh`
- `tests/estaticos/makefile.bats`

Las directivas deben permanecer exactamente así:

```bash
# shellcheck disable=SC2317,SC2329,SC2016
```

El comentario existente después de la directiva debe conservarse.

**Test TDD completo:**

```bash
@test "shellcheck: los scripts que despachan plan_*/hacer_* por nombre desactivan SC2317 y SC2329 juntos" {
  local f
  for f in scripts/ciclo/alta.sh scripts/ciclo/eliminar.sh scripts/ciclo/lib/pausa.sh; do
    grep -Eq '^# shellcheck disable=([A-Z0-9,]*,)?SC2317,SC2329(,[A-Z0-9]+)* ' "$RAIZ/$f" \
      || { echo "falta SC2329 junto a SC2317 en $f"; return 1; }
  done
  [ ! -e "$RAIZ/.shellcheckrc" ] || ! grep -q 'SC2329' "$RAIZ/.shellcheckrc"
}
```

Rojo histórico: el test fallaba en `scripts/ciclo/alta.sh` y ShellCheck 0.11 informaba `SC2329`.

**Verificación exacta:**

```bash
bats --filter 'shellcheck: los scripts que despachan' tests/estaticos/makefile.bats
```

Salida esperada:

```text
1..1
ok 1 shellcheck: los scripts que despachan plan_*/hacer_* por nombre desactivan SC2317 y SC2329 juntos
```

**Criterios de aceptación:**

- Las tres directivas contienen `SC2317,SC2329`.
- No existe `.shellcheckrc` con `SC2329`.
- No se modifican otros scripts ni se añade una supresión global.
- La tarea permanece en el primer commit desde `08045b9`.

## Tarea 2: Locale UTF-8 y preservación del locale de Bats

**Archivos exactos:**

- `.github/workflows/ci.yml`
- `tests/estaticos/makefile.bats`
- `tests/lib/comun.bash`

**Qué cambiar:**

1. Mantener en `.github/workflows/ci.yml`, inmediatamente después de `runs-on`, este bloque exacto:

   ```yaml
       # shellcheck (Haskell) revienta al citar «→» si el runner no tiene locale UTF-8.
       env:
         LANG: C.UTF-8
         LC_ALL: C.UTF-8
   ```

2. Mantener en `tests/estaticos/makefile.bats` exactamente estos dos tests, sin agregar pruebas alternativas:

   ```bash
   @test "CI: el job de pruebas corre con LANG y LC_ALL en C.UTF-8" {
     run python3 -c 'import sys, yaml; j = yaml.safe_load(open(sys.argv[1]))["jobs"]["pruebas"].get("env") or {}; sys.exit(0 if j.get("LANG") == "C.UTF-8" and j.get("LC_ALL") == "C.UTF-8" else 1)' "$RAIZ/.github/workflows/ci.yml"
     [ "$status" -eq 0 ] || { echo "falta env LANG/LC_ALL=C.UTF-8 en jobs.pruebas de ci.yml"; return 1; }
   }

   @test "shellcheck con C.UTF-8 informa un aviso sobre una línea con «→» en vez de reventar" {
     local f="$BATS_TEST_TMPDIR/flecha.sh"
     printf '#!/usr/bin/env bash\nsin_uso="→ flecha"\n' >"$f"
     LANG=C.UTF-8 LC_ALL=C.UTF-8 run shellcheck "$f"
     [ "$status" -eq 1 ]
     [[ "$output" == *"SC2034"* ]]
     [[ "$output" == *"→"* ]]
     [[ "$output" != *"commitBuffer"* ]]
   }
   ```

3. `tests/lib/comun.bash` debe conservar exactamente estas cuatro líneas:

   ```bash
   # Utilidades compartidas por los tests bats.
   RAIZ="$(cd "$(dirname "${BATS_TEST_FILENAME}")/../.." && pwd)"
   export RAIZ
   export LC_ALL=C
   ```

   No añadir comentarios sobre UTF-8 ni quitar `export LC_ALL=C`.

4. Eliminar solamente la línea vacía final de `tests/estaticos/makefile.bats`, para que `git diff --check` sea limpio.

**Test TDD completo:**

```bash
@test "CI: el job de pruebas corre con LANG y LC_ALL en C.UTF-8" {
  run python3 -c 'import sys, yaml; j = yaml.safe_load(open(sys.argv[1]))["jobs"]["pruebas"].get("env") or {}; sys.exit(0 if j.get("LANG") == "C.UTF-8" and j.get("LC_ALL") == "C.UTF-8" else 1)' "$RAIZ/.github/workflows/ci.yml"
  [ "$status" -eq 0 ] || { echo "falta env LANG/LC_ALL=C.UTF-8 en jobs.pruebas de ci.yml"; return 1; }
}

@test "shellcheck con C.UTF-8 informa un aviso sobre una línea con «→» en vez de reventar" {
  local f="$BATS_TEST_TMPDIR/flecha.sh"
  printf '#!/usr/bin/env bash\nsin_uso="→ flecha"\n' >"$f"
  LANG=C.UTF-8 LC_ALL=C.UTF-8 run shellcheck "$f"
  [ "$status" -eq 1 ]
  [[ "$output" == *"SC2034"* ]]
  [[ "$output" == *"→"* ]]
  [[ "$output" != *"commitBuffer"* ]]
}
```

**Verificación exacta:**

```bash
bats --filter 'CI: el job de pruebas corre con LANG' tests/estaticos/makefile.bats
bats --filter 'shellcheck con C.UTF-8 informa' tests/estaticos/makefile.bats
yamllint -d relaxed .github/workflows/ci.yml
cmp <(git show 08045b9:tests/lib/comun.bash) tests/lib/comun.bash
git diff --check 08045b9..HEAD
```

Salidas esperadas:

```text
1..1
ok 1 CI: el job de pruebas corre con LANG y LC_ALL en C.UTF-8
```

```text
1..1
ok 1 shellcheck con C.UTF-8 informa un aviso sobre una línea con «→» en vez de reventar
```

`yamllint` puede emitir advertencias de longitud ya existentes, pero debe terminar con código `0`. `cmp` y `git diff --check` no deben producir salida ni errores.

**Criterios de aceptación:**

- `LANG` y `LC_ALL` están en `jobs.pruebas.env`, no en pasos individuales.
- `tests/lib/comun.bash` coincide byte a byte con `08045b9`.
- No se modifican `Makefile`, versiones de Actions, permisos ni otros pasos del workflow.
- No se agregan tests fuera de los dos bloques especificados.
- El segundo commit se enmienda; no se crea un tercer commit.

## Tarea 3: Historia de commits — cumplida, conservar

**Archivos exactos:** ninguno. Es una verificación de historia local.

No ejecutar rebase contra el `origin/main` actual ni crear commits adicionales. Si la Tarea 2 requiere eliminar la línea vacía final, debe hacerse mediante `git commit --amend --no-edit` sobre el segundo commit.

**Test completo:**

```bash
#!/usr/bin/env bash
set -euo pipefail

base=08045b9
mapfile -t commits < <(git rev-list --reverse "$base..HEAD")

test "${#commits[@]}" -eq 2

test "$(git diff-tree --no-commit-id --name-only -r "${commits[0]}" | sort | paste -sd, -)" = \
  "scripts/ciclo/alta.sh,scripts/ciclo/eliminar.sh,scripts/ciclo/lib/pausa.sh,tests/estaticos/makefile.bats"

test "$(git diff-tree --no-commit-id --name-only -r "${commits[1]}" | sort | paste -sd, -)" = \
  ".github/workflows/ci.yml,tests/estaticos/makefile.bats"

test -z "$(git diff --name-only "$base..HEAD" | grep -x 'tests/lib/comun.bash' || true)"
test -z "$(git status --porcelain)"
git diff --check "$base..HEAD"

printf '%s\n' 'historia: ok'
```

**Verificación exacta:**

```bash
git rev-list --count 08045b9..HEAD
git log --oneline --reverse 08045b9..HEAD
git status --short
git diff --check 08045b9..HEAD
```

Salida esperada:

```text
2
268cde1 fix(lint): desactiva SC2329 junto a SC2317 en los despachadores
1780229 ci: fija C.UTF-8 en el job de pruebas para shellcheck
```

`git status --short`, `git diff --check` y la prueba completa no deben producir errores.

**Criterios de aceptación:**

- Exactamente dos commits desde `08045b9`.
- El primer commit contiene solo la Tarea 1.
- El segundo commit contiene `.github/workflows/ci.yml` y `tests/estaticos/makefile.bats`.
- `tests/lib/comun.bash` no aparece en el diff de la tarea.
- El árbol queda limpio.
- No se crea ni modifica `log.txt`.

## Fuera de alcance

- No tocar `Makefile`.
- No cambiar versiones o hashes de Actions.
- No cambiar otros pasos, jobs, permisos ni comandos del workflow.
- No crear `.shellcheckrc`.
- No añadir supresiones de otros códigos ShellCheck.
- No tocar `.githooks/`, `.env`, archivos de credenciales, llaves, certificados ni archivos sops.
- No ejecutar ni inspeccionar Docker, contenedores, procesos o servicios.
- No modificar la lógica de `tests/lib/comun.bash` fuera de conservar exactamente `export LC_ALL=C`.
- No ejecutar `make test-n8n` ni pruebas e2e de n8n.
- No rebasar contra el `origin/main` actual.
- No ampliar el diff más allá de los cinco archivos funcionales y la corrección de la línea vacía final.

PLAN_LISTO
