## Diagnóstico

- El merge ya está hecho en `44fbf864`, con padres `3fb1a2d0` y `c4830398`; el árbol está limpio.
- La resolución correcta ya existe:
  - `.github/workflows/data-py.yml:66-86`: instala `requerimientos` e `importer`, y ejecuta los seis comandos `uv run --no-sync`.
  - `tests/Generador/CiDelNucleoTest.php:189-206`: exige esos comandos.
  - `data-py/pyproject.toml:16-27`: contiene una sola tabla de extras.
  - `data-py/uv.lock:244-291`: declara ambos extras, dependencias y `provides-extras`.
- El plan aún contiene el comando inválido en `.superpowers/minimax/import-141-develop-r3/plan.md:93`:

```text
git grep -nx "======="
```

`git grep` devuelve `switch desconocido 'x'`; el operador `!` convierte ese error en falso éxito.

- `.superpowers/minimax/import-141-develop-r3/verificacion.txt:5-88` y `:753-836` contienen los bloques inválidos. Los bloques corregidos fueron anexados incorrectamente en `:1415-1418` con rutas absolutas.
- `.superpowers/minimax/import-141-develop-r3/verificar-r3.sh:29-40` extrae los 14 comandos desde `plan.md`; `.superpowers/minimax/import-141-develop-r3/verificar-r3.sh:49-51` los ejecuta para `1` y `final`.
- `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:64-69` escribe mediante `>>`; por eso no basta con ejecutar otra vez: hay que limpiar la evidencia generada y su espejo antes de regenerarla.

## Patrones de diseño (Refactoring Guru)

**No**. La solución corrige evidencia de verificación y comandos de shell; no introduce lógica de dominio ni una colaboración que justifique un patrón.

## Cambios al plan

No cambian los criterios funcionales del merge. Se corrige el procedimiento de regeneración porque el verificador solo anexa evidencia y, sin limpiar los artefactos generados, conservaría los bloques inválidos.

## Tarea 1: Conservar y validar el merge ya realizado

### Archivos exactos

Ya cumplidos; no volver a modificar ni fusionar:

- `.github/workflows/data-py.yml`
- `tests/Generador/CiDelNucleoTest.php`
- `data-py/pyproject.toml`
- `data-py/uv.lock`

### Qué debe permanecer

- En `.github/workflows/data-py.yml:67-86`:

```yaml
# requerimientos (develop) e importer (scaffold import): los tests de pytest usan los dos
run: uv sync --locked --extra requerimientos --extra importer
```

Seguido exactamente por:

```yaml
run: uv run --no-sync ruff check .
run: uv run --no-sync ruff format --check .
run: uv run --no-sync mypy
run: uv run --no-sync bandit -q -r src
run: uv run --no-sync pytest
run: uv run --no-sync pip-audit
```

- En `tests/Generador/CiDelNucleoTest.php:198-201`:

```php
$pasos = pasosDe($workflow, 'calidad');
expect(ordenesDe($pasos))->toContain('uv sync --locked --extra requerimientos --extra importer')
    ->toContain('uv run --no-sync mypy')
    ->toContain('uv run --no-sync pip-audit');
```

- En `data-py/pyproject.toml:16-27`, una sola tabla:

```toml
[project.optional-dependencies]
requerimientos = [
  "httpx>=0.27,<1",
  "uvicorn[standard]>=0.30,<1",
]
importer = [
  "anthropic>=2.14,<3",
  "fastapi>=0.165,<1",
  "jsonschema>=4.23,<5",
  "pyyaml>=6.0.2,<7",
  "sqlglot>=30.35,<31",
]
```

### Test completo

El test existente que prueba el contrato es:

```php
it('data-py corre al integrar en develop y por calendario, con uv de la imagen base y pip-audit', function (): void {
    $workflow = workflowDeCi('data-py');
    $on = disparadoresDe($workflow);

    expect($on['pull_request']['branches'])->toContain('develop')->toContain('main');
    expect($on['push']['branches'])->toContain('develop');
    expect($on)->toHaveKey('workflow_dispatch');
    expect($on['schedule'][0]['cron'] ?? '')->toMatch('/^\d+ \d+ \* \* 1$/');

    $pasos = pasosDe($workflow, 'calidad');
    expect(ordenesDe($pasos))->toContain('uv sync --locked --extra requerimientos --extra importer')
        ->toContain('uv run --no-sync mypy')
        ->toContain('uv run --no-sync pip-audit');

    $uv = array_values(array_filter($pasos, fn (array $p): bool => str_starts_with((string) ($p['uses'] ?? ''), 'astral-sh/setup-uv@')));
    expect($uv)->toHaveCount(1);
    expect((string) $uv[0]['with']['version'])->toBe('0.13.8');
});
```

### Verificación

Ejecutar desde la raíz:

```bash
test "$(git rev-parse HEAD^2)" = "$(git rev-parse origin/develop)" &&
git merge-base --is-ancestor 7c3f08b8 HEAD^1 &&
git diff --quiet 7c3f08b8 HEAD^1 -- . ":!.superpowers" &&
test -z "$(git rev-parse -q --verify HEAD^3)"
```

Salida esperada: sin salida, código `0`.

También deben pasar:

```bash
python3 .superpowers/minimax/import-141-develop/comprobar_pyproject.py
python3 .superpowers/minimax/import-141-develop/comprobar_workflow.py
actionlint .github/workflows/data-py.yml
uv --directory data-py lock --check --offline
```

Salidas esperadas:

```text
pyproject y uv.lock: OK
data-py.yml: OK
```

Los otros dos comandos deben terminar con código `0`.

### Criterios de aceptación

- `HEAD` es `44fbf8647995b5c09e6beb069a4bf0ee85ba0174`.
- `HEAD^1` es ancestro de `7c3f08b8` mediante la comprobación indicada.
- `HEAD^2` coincide con `origin/develop`.
- No existe `HEAD^3`.
- No hay conflictos ni marcadores en los cuatro archivos.
- No se modifica ningún archivo del merge.

## Tarea 2: Regenerar la evidencia eliminando los bloques inválidos

### Archivos exactos

Modificar:

- `.superpowers/minimax/import-141-develop-r3/plan.md:93`, sustituyendo únicamente el comando de marcadores.
- `.superpowers/minimax/import-141-develop-r3/verificacion.txt`, solo mediante `verificar.sh`.
- `/home/cesar/.local/state/minimax-arquitecto/hefesto-import-r2-bb1ed2d557b9/import-141-develop-r3/verificacion.espejo`, solo mediante `verificar.sh`.

No modificar:

- `.superpowers/minimax/import-141-develop-r3/verificar-r3.sh`
- `comprobar_pyproject.py`
- `comprobar_workflow.py`
- ningún archivo de producto.

### Test completo de la evidencia

Ejecutar después de regenerar:

```bash
set -eu

V=.superpowers/minimax/import-141-develop-r3/verificacion.txt
CORRECTA='git grep -nE "^=======$" -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml data-py/uv.lock'

test -f "$V"
test "$(rg -c '^### VERIFICAR inicio' "$V")" -eq 29
test "$(rg -c '^### VERIFICAR inicio tarea=1 rojo=0' "$V")" -eq 14
test "$(rg -c '^### VERIFICAR inicio tarea=final rojo=0' "$V")" -eq 14
test "$(rg -c '^### VERIFICAR fin .* exit=1$' "$V")" -eq 1
test "$(rg -c '^### VERIFICAR fin .* exit=0$' "$V")" -eq 28
test "$(rg -F -c "$CORRECTA" "$V")" -eq 2
! rg -Fq 'git grep -nx "======="' "$V"
! rg -Fq 'git grep -nE "^=======$" -- /home/cesar/ai-worktrees/hefesto-import-r2/' "$V"
! rg -Fq "error: switch desconocido \`x'" "$V"

printf '%s\n' 'verificacion.txt: OK'
```

Antes de corregir, este test debe fallar por los bloques antiguos; después debe imprimir exactamente:

```text
verificacion.txt: OK
```

### Cambios exactos

1. Verificar que no hay un bloque abierto:

```bash
V=.superpowers/minimax/import-141-develop-r3/verificacion.txt

awk '
/^### VERIFICAR inicio/ {
    if (abierto) {
        print "bloque abierto antes de línea " NR
        exit 1
    }
    abierto = 1
}
/^### VERIFICAR fin/ {
    if (!abierto) {
        print "fin sin inicio en línea " NR
        exit 1
    }
    abierto = 0
}
END {
    if (abierto) {
        print "último bloque abierto"
        exit 1
    }
}
' "$V"
```

Si falla, crear `bloqueo.md` con la línea indicada y detenerse. No ejecutar el verificador.

2. Cambiar la línea 93 de `plan.md` para que contenga exactamente este fragmento:

```text
test -z "$(git diff --name-only --diff-filter=U)" && ! git grep -nE "^(<<<<<<<|>>>>>>>|[|]{7})( |$)" && ! git grep -nE "^=======$" -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml data-py/uv.lock && git diff --check HEAD^1 HEAD -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml
```

No usar `git grep -nx`, rutas absolutas ni otros cambios en esa línea.

3. Como `verificar.sh` solo anexa, limpiar únicamente los dos artefactos generados obsoletos, después de comprobar que no hay bloque abierto:

```bash
V=/home/cesar/ai-worktrees/hefesto-import-r2/.superpowers/minimax/import-141-develop-r3/verificacion.txt
E=/home/cesar/.local/state/minimax-arquitecto/hefesto-import-r2-bb1ed2d557b9/import-141-develop-r3/verificacion.espejo

test -f "$V"
test -f "$E"
rm -- "$V" "$E"
test ! -e "$V"
test ! -e "$E"
```

No borrar ningún otro archivo.

4. Ejecutar la regeneración determinista:

```bash
bash /home/cesar/ai-worktrees/hefesto-import-r2/.superpowers/minimax/import-141-develop-r3/verificar-r3.sh
```

El script debe:

- registrar una sola vez el rojo inicial con `exit=1`;
- ejecutar los 14 comandos con `tarea=1`;
- ejecutar los mismos 14 comandos con `tarea=final`;
- ejecutar cada invocación de `verificar.sh` mediante `carga-segura`;
- terminar con:

```text
LISTO r3
```

### Los 14 comandos que deben quedar en `plan.md`

1.

```bash
test "$(git rev-parse HEAD^2)" = "$(git rev-parse origin/develop)" && git merge-base --is-ancestor 7c3f08b8 HEAD^1 && git diff --quiet 7c3f08b8 HEAD^1 -- . ":!.superpowers" && test -z "$(git rev-parse -q --verify HEAD^3)"
```

2.

```bash
test -z "$(git diff --name-only --diff-filter=U)" && ! git grep -nE "^(<<<<<<<|>>>>>>>|[|]{7})( |$)" && ! git grep -nE "^=======$" -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml data-py/uv.lock && git diff --check HEAD^1 HEAD -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml
```

3.

```bash
python3 .superpowers/minimax/import-141-develop/comprobar_pyproject.py
```

4.

```bash
python3 .superpowers/minimax/import-141-develop/comprobar_workflow.py
```

5.

```bash
actionlint .github/workflows/data-py.yml
```

6.

```bash
uv --directory data-py lock --check --offline
```

7.

```bash
UV_PROJECT_ENVIRONMENT=/tmp/venv-import-141-develop uv --directory data-py sync --locked --offline --extra requerimientos --extra importer
```

8.

```bash
UV_PROJECT_ENVIRONMENT=/tmp/venv-import-141-develop ~/bin/carga-segura import-141-pytest -- uv --directory data-py run --no-sync pytest
```

9.

```bash
DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/CiDelNucleoTest.php
```

10.

```bash
DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/PresetsModulosSinFixturesTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/PhpstanExcluyeLoEmitidoDeModulosTest.php
```

11.

```bash
./vendor/bin/pint --test
```

12.

```bash
~/bin/carga-segura import-141-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
```

13.

```bash
red-team-fuzzer .
```

14.

```bash
universal-pattern-detector --with-semgrep .
```

### Criterios de aceptación

- `verificacion.txt` contiene exactamente 29 bloques de inicio: uno rojo y 28 verdes.
- Solo existe un bloque rojo, con `exit=1`.
- Los otros 28 bloques tienen `exit=0`.
- El comando corregido aparece exactamente dos veces, una para `tarea=1` y otra para `tarea=final`.
- No aparece `git grep -nx`.
- No aparece el mensaje `switch desconocido 'x'`.
- No aparecen los bloques anexados con rutas absolutas.
- El espejo externo y `verificacion.txt` son byte a byte equivalentes.
- `bash .../verificar-r3.sh` termina con código `0` y salida final `LISTO r3`.
- No se crea `bloqueo.md`.

## Fuera de alcance

- No repetir el merge ni cambiar los cuatro archivos ya resueltos.
- No tocar código PHP, Python, el importador, fixtures ni `.github/workflows/ci.yml`.
- No modificar `verificar-r3.sh`, `verificar.sh` ni los scripts de aceptación.
- No usar `docker`, `podman`, `nerdctl`, `gh`, `git push`, red, E2E, builds ni suites completas.
- No regenerar `uv.lock` con red.
- No leer ni modificar `.env`, llaves, certificados, tokens, credenciales o archivos sops.
- No crear dependencias nuevas.
- No modificar ramas, hacer rebase ni alterar el merge remoto.

PLAN_LISTO
## Diagnóstico

- El merge ya está hecho en `44fbf864`, con padres `3fb1a2d0` y `c4830398`; el árbol está limpio.
- La resolución correcta ya existe:
  - `.github/workflows/data-py.yml:66-86`: instala `requerimientos` e `importer`, y ejecuta los seis comandos `uv run --no-sync`.
  - `tests/Generador/CiDelNucleoTest.php:189-206`: exige esos comandos.
  - `data-py/pyproject.toml:16-27`: contiene una sola tabla de extras.
  - `data-py/uv.lock:244-291`: declara ambos extras, dependencias y `provides-extras`.
- El plan aún contiene el comando inválido en `.superpowers/minimax/import-141-develop-r3/plan.md:93`:

```text
git grep -nx "======="
```

`git grep` devuelve `switch desconocido 'x'`; el operador `!` convierte ese error en falso éxito.

- `.superpowers/minimax/import-141-develop-r3/verificacion.txt:5-88` y `:753-836` contienen los bloques inválidos. Los bloques corregidos fueron anexados incorrectamente en `:1415-1418` con rutas absolutas.
- `.superpowers/minimax/import-141-develop-r3/verificar-r3.sh:29-40` extrae los 14 comandos desde `plan.md`; `.superpowers/minimax/import-141-develop-r3/verificar-r3.sh:49-51` los ejecuta para `1` y `final`.
- `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh:64-69` escribe mediante `>>`; por eso no basta con ejecutar otra vez: hay que limpiar la evidencia generada y su espejo antes de regenerarla.

## Patrones de diseño (Refactoring Guru)

**No**. La solución corrige evidencia de verificación y comandos de shell; no introduce lógica de dominio ni una colaboración que justifique un patrón.

## Cambios al plan

No cambian los criterios funcionales del merge. Se corrige el procedimiento de regeneración porque el verificador solo anexa evidencia y, sin limpiar los artefactos generados, conservaría los bloques inválidos.

## Tarea 1: Conservar y validar el merge ya realizado

### Archivos exactos

Ya cumplidos; no volver a modificar ni fusionar:

- `.github/workflows/data-py.yml`
- `tests/Generador/CiDelNucleoTest.php`
- `data-py/pyproject.toml`
- `data-py/uv.lock`

### Qué debe permanecer

- En `.github/workflows/data-py.yml:67-86`:

```yaml
# requerimientos (develop) e importer (scaffold import): los tests de pytest usan los dos
run: uv sync --locked --extra requerimientos --extra importer
```

Seguido exactamente por:

```yaml
run: uv run --no-sync ruff check .
run: uv run --no-sync ruff format --check .
run: uv run --no-sync mypy
run: uv run --no-sync bandit -q -r src
run: uv run --no-sync pytest
run: uv run --no-sync pip-audit
```

- En `tests/Generador/CiDelNucleoTest.php:198-201`:

```php
$pasos = pasosDe($workflow, 'calidad');
expect(ordenesDe($pasos))->toContain('uv sync --locked --extra requerimientos --extra importer')
    ->toContain('uv run --no-sync mypy')
    ->toContain('uv run --no-sync pip-audit');
```

- En `data-py/pyproject.toml:16-27`, una sola tabla:

```toml
[project.optional-dependencies]
requerimientos = [
  "httpx>=0.27,<1",
  "uvicorn[standard]>=0.30,<1",
]
importer = [
  "anthropic>=2.14,<3",
  "fastapi>=0.165,<1",
  "jsonschema>=4.23,<5",
  "pyyaml>=6.0.2,<7",
  "sqlglot>=30.35,<31",
]
```

### Test completo

El test existente que prueba el contrato es:

```php
it('data-py corre al integrar en develop y por calendario, con uv de la imagen base y pip-audit', function (): void {
    $workflow = workflowDeCi('data-py');
    $on = disparadoresDe($workflow);

    expect($on['pull_request']['branches'])->toContain('develop')->toContain('main');
    expect($on['push']['branches'])->toContain('develop');
    expect($on)->toHaveKey('workflow_dispatch');
    expect($on['schedule'][0]['cron'] ?? '')->toMatch('/^\d+ \d+ \* \* 1$/');

    $pasos = pasosDe($workflow, 'calidad');
    expect(ordenesDe($pasos))->toContain('uv sync --locked --extra requerimientos --extra importer')
        ->toContain('uv run --no-sync mypy')
        ->toContain('uv run --no-sync pip-audit');

    $uv = array_values(array_filter($pasos, fn (array $p): bool => str_starts_with((string) ($p['uses'] ?? ''), 'astral-sh/setup-uv@')));
    expect($uv)->toHaveCount(1);
    expect((string) $uv[0]['with']['version'])->toBe('0.13.8');
});
```

### Verificación

Ejecutar desde la raíz:

```bash
test "$(git rev-parse HEAD^2)" = "$(git rev-parse origin/develop)" &&
git merge-base --is-ancestor 7c3f08b8 HEAD^1 &&
git diff --quiet 7c3f08b8 HEAD^1 -- . ":!.superpowers" &&
test -z "$(git rev-parse -q --verify HEAD^3)"
```

Salida esperada: sin salida, código `0`.

También deben pasar:

```bash
python3 .superpowers/minimax/import-141-develop/comprobar_pyproject.py
python3 .superpowers/minimax/import-141-develop/comprobar_workflow.py
actionlint .github/workflows/data-py.yml
uv --directory data-py lock --check --offline
```

Salidas esperadas:

```text
pyproject y uv.lock: OK
data-py.yml: OK
```

Los otros dos comandos deben terminar con código `0`.

### Criterios de aceptación

- `HEAD` es `44fbf8647995b5c09e6beb069a4bf0ee85ba0174`.
- `HEAD^1` es ancestro de `7c3f08b8` mediante la comprobación indicada.
- `HEAD^2` coincide con `origin/develop`.
- No existe `HEAD^3`.
- No hay conflictos ni marcadores en los cuatro archivos.
- No se modifica ningún archivo del merge.

## Tarea 2: Regenerar la evidencia eliminando los bloques inválidos

### Archivos exactos

Modificar:

- `.superpowers/minimax/import-141-develop-r3/plan.md:93`, sustituyendo únicamente el comando de marcadores.
- `.superpowers/minimax/import-141-develop-r3/verificacion.txt`, solo mediante `verificar.sh`.
- `/home/cesar/.local/state/minimax-arquitecto/hefesto-import-r2-bb1ed2d557b9/import-141-develop-r3/verificacion.espejo`, solo mediante `verificar.sh`.

No modificar:

- `.superpowers/minimax/import-141-develop-r3/verificar-r3.sh`
- `comprobar_pyproject.py`
- `comprobar_workflow.py`
- ningún archivo de producto.

### Test completo de la evidencia

Ejecutar después de regenerar:

```bash
set -eu

V=.superpowers/minimax/import-141-develop-r3/verificacion.txt
CORRECTA='git grep -nE "^=======$" -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml data-py/uv.lock'

test -f "$V"
test "$(rg -c '^### VERIFICAR inicio' "$V")" -eq 29
test "$(rg -c '^### VERIFICAR inicio tarea=1 rojo=0' "$V")" -eq 14
test "$(rg -c '^### VERIFICAR inicio tarea=final rojo=0' "$V")" -eq 14
test "$(rg -c '^### VERIFICAR fin .* exit=1$' "$V")" -eq 1
test "$(rg -c '^### VERIFICAR fin .* exit=0$' "$V")" -eq 28
test "$(rg -F -c "$CORRECTA" "$V")" -eq 2
! rg -Fq 'git grep -nx "======="' "$V"
! rg -Fq 'git grep -nE "^=======$" -- /home/cesar/ai-worktrees/hefesto-import-r2/' "$V"
! rg -Fq "error: switch desconocido \`x'" "$V"

printf '%s\n' 'verificacion.txt: OK'
```

Antes de corregir, este test debe fallar por los bloques antiguos; después debe imprimir exactamente:

```text
verificacion.txt: OK
```

### Cambios exactos

1. Verificar que no hay un bloque abierto:

```bash
V=.superpowers/minimax/import-141-develop-r3/verificacion.txt

awk '
/^### VERIFICAR inicio/ {
    if (abierto) {
        print "bloque abierto antes de línea " NR
        exit 1
    }
    abierto = 1
}
/^### VERIFICAR fin/ {
    if (!abierto) {
        print "fin sin inicio en línea " NR
        exit 1
    }
    abierto = 0
}
END {
    if (abierto) {
        print "último bloque abierto"
        exit 1
    }
}
' "$V"
```

Si falla, crear `bloqueo.md` con la línea indicada y detenerse. No ejecutar el verificador.

2. Cambiar la línea 93 de `plan.md` para que contenga exactamente este fragmento:

```text
test -z "$(git diff --name-only --diff-filter=U)" && ! git grep -nE "^(<<<<<<<|>>>>>>>|[|]{7})( |$)" && ! git grep -nE "^=======$" -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml data-py/uv.lock && git diff --check HEAD^1 HEAD -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml
```

No usar `git grep -nx`, rutas absolutas ni otros cambios en esa línea.

3. Como `verificar.sh` solo anexa, limpiar únicamente los dos artefactos generados obsoletos, después de comprobar que no hay bloque abierto:

```bash
V=/home/cesar/ai-worktrees/hefesto-import-r2/.superpowers/minimax/import-141-develop-r3/verificacion.txt
E=/home/cesar/.local/state/minimax-arquitecto/hefesto-import-r2-bb1ed2d557b9/import-141-develop-r3/verificacion.espejo

test -f "$V"
test -f "$E"
rm -- "$V" "$E"
test ! -e "$V"
test ! -e "$E"
```

No borrar ningún otro archivo.

4. Ejecutar la regeneración determinista:

```bash
bash /home/cesar/ai-worktrees/hefesto-import-r2/.superpowers/minimax/import-141-develop-r3/verificar-r3.sh
```

El script debe:

- registrar una sola vez el rojo inicial con `exit=1`;
- ejecutar los 14 comandos con `tarea=1`;
- ejecutar los mismos 14 comandos con `tarea=final`;
- ejecutar cada invocación de `verificar.sh` mediante `carga-segura`;
- terminar con:

```text
LISTO r3
```

### Los 14 comandos que deben quedar en `plan.md`

1.

```bash
test "$(git rev-parse HEAD^2)" = "$(git rev-parse origin/develop)" && git merge-base --is-ancestor 7c3f08b8 HEAD^1 && git diff --quiet 7c3f08b8 HEAD^1 -- . ":!.superpowers" && test -z "$(git rev-parse -q --verify HEAD^3)"
```

2.

```bash
test -z "$(git diff --name-only --diff-filter=U)" && ! git grep -nE "^(<<<<<<<|>>>>>>>|[|]{7})( |$)" && ! git grep -nE "^=======$" -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml data-py/uv.lock && git diff --check HEAD^1 HEAD -- .github/workflows/data-py.yml tests/Generador/CiDelNucleoTest.php data-py/pyproject.toml
```

3.

```bash
python3 .superpowers/minimax/import-141-develop/comprobar_pyproject.py
```

4.

```bash
python3 .superpowers/minimax/import-141-develop/comprobar_workflow.py
```

5.

```bash
actionlint .github/workflows/data-py.yml
```

6.

```bash
uv --directory data-py lock --check --offline
```

7.

```bash
UV_PROJECT_ENVIRONMENT=/tmp/venv-import-141-develop uv --directory data-py sync --locked --offline --extra requerimientos --extra importer
```

8.

```bash
UV_PROJECT_ENVIRONMENT=/tmp/venv-import-141-develop ~/bin/carga-segura import-141-pytest -- uv --directory data-py run --no-sync pytest
```

9.

```bash
DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --fail-on-incomplete --fail-on-skipped tests/Generador/CiDelNucleoTest.php
```

10.

```bash
DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/PresetsModulosSinFixturesTest.php tests/Generador/ModuloVeterinariaVersionadoTest.php tests/Generador/PhpstanExcluyeLoEmitidoDeModulosTest.php
```

11.

```bash
./vendor/bin/pint --test
```

12.

```bash
~/bin/carga-segura import-141-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
```

13.

```bash
red-team-fuzzer .
```

14.

```bash
universal-pattern-detector --with-semgrep .
```

### Criterios de aceptación

- `verificacion.txt` contiene exactamente 29 bloques de inicio: uno rojo y 28 verdes.
- Solo existe un bloque rojo, con `exit=1`.
- Los otros 28 bloques tienen `exit=0`.
- El comando corregido aparece exactamente dos veces, una para `tarea=1` y otra para `tarea=final`.
- No aparece `git grep -nx`.
- No aparece el mensaje `switch desconocido 'x'`.
- No aparecen los bloques anexados con rutas absolutas.
- El espejo externo y `verificacion.txt` son byte a byte equivalentes.
- `bash .../verificar-r3.sh` termina con código `0` y salida final `LISTO r3`.
- No se crea `bloqueo.md`.

## Fuera de alcance

- No repetir el merge ni cambiar los cuatro archivos ya resueltos.
- No tocar código PHP, Python, el importador, fixtures ni `.github/workflows/ci.yml`.
- No modificar `verificar-r3.sh`, `verificar.sh` ni los scripts de aceptación.
- No usar `docker`, `podman`, `nerdctl`, `gh`, `git push`, red, E2E, builds ni suites completas.
- No regenerar `uv.lock` con red.
- No leer ni modificar `.env`, llaves, certificados, tokens, credenciales o archivos sops.
- No crear dependencias nuevas.
- No modificar ramas, hacer rebase ni alterar el merge remoto.

PLAN_LISTO
