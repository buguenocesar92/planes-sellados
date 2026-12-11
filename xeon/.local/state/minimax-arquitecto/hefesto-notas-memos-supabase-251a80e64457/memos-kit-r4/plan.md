# Plan: la CI de GitHub del kit `hefesto-notas-memos-supabase` corre de verdad (slug `memos-kit-r4`)

Repo: `/home/cesar/Dev/personal/mvp/hefesto-notas-memos-supabase`, rama `plan/w3-kits-odoo-b-2026-10-20`
(**no cambiar de rama**). El arquitecto publica el HEAD como `feature/memos-kit-r3` (PR #2 a `main`), porque un
hook del Xeon bloquea empujar ramas `plan/*`; el nombre de la rama remota no cambia con el slug.
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` → evidencia con
`env -C <repo> bash $S/verificar.sh memos-kit-r4 <N|final> [--rojo] '<comando>'`.

Objetivo: que `.github/workflows/ci.yml` sea YAML válido, que GitHub ejecute el job `pruebas` completo sobre el
PR #2, que ese job **no pueda salir verde saltándose tests** y que la prueba de secretos del historial vea el
historial completo.

## Datos de cliente: no

## Diagnóstico

Medido el 2026-12-10 sobre HEAD `031ab46`:

1. `taskset -c 0-3 actionlint .github/workflows/ci.yml` →
   `ci.yml:25:0: could not parse as YAML: yaml: line 25: could not find expected ':' [syntax-check]`.
   Causa: en `Composicion valida` (`ci.yml:21-40`) y `Composicion de la receta de deploy` (`ci.yml:41-58`) el
   cuerpo de `run: |` está a la **misma** sangría que la clave `run` (8 espacios): no es un escalar de bloque.
   Lo introdujo `30f808d` (Tarea 1 de memos-kit).
2. Efecto en GitHub: el run `48611443566` (push de `feature/memos-kit-r3`, sha `031ab46`) termina `failure`
   con «This run likely failed because of a workflow file issue»: **ningún job corre**; el PR #2 dice
   «no checks reported».
3. Falso verde latente: `tests/backup_restore.bats:15-16` hace `skip` sin `age-keygen`; `tests/secretos.bats:51,58`
   sin `gitleaks`; `tests/deploy.bats:80-81,91-92` sin `docker compose`. `ci.yml:15-16` no instala `age` ni
   `gitleaks`: en GitHub la suite de respaldo cifrado saldría verde sin correr.
4. `ci.yml:14` usa `actions/checkout@v4` con el `fetch-depth: 1` por omisión: `secretos.bats:57-62`
   (`git log --all -p | gitleaks stdin`) y `gitleaks detect` solo verían un commit.
5. `ci.yml:20` (`shellcheck -S style -x $files`) expande sin comillas: actionlint, que pasa shellcheck a cada
   `run:`, lo marcará (SC2086) en cuanto el YAML parsee.
6. `ci.yml:63` corre gitleaks por `docker run` sin `--config`. No es un fallo (gitleaks carga
   `<source>/.gitleaks.toml` por sí solo); se pasa `--config` explícito por robustez y se usa el binario
   instalado. El comentario de `.gitleaks.toml:13-15` dice «gitleaks 8.18.4 (la fijada en CI)», pero la CI usa
   8.21.2: el comentario está desfasado.

## Patrones de diseño (Refactoring Guru)

Amerita patrón de diseño: **No**.
Razón: es un arreglo de sintaxis y de dependencias de un workflow de CI; no hay estructura de código nueva.

## Docker permitido

Solo **render** de composición, sin daemon de contenedores: `docker compose ... config` (lo ejecutan
`tests/deploy.bats:79-103` y el paso `Composicion valida`), y las consultas de solo lectura del cliente
`command -v docker` y `docker compose version` (`tests/deploy.bats:81,92` las corren antes de renderizar; sin ellas
los dos casos quedarían en `# skip`). Prohibido `docker run`, `pull`, `up`, crear redes,
volúmenes o contenedores, y cualquier otro subcomando.

## Reglas para el constructor

0. Todos los comandos `bash $S/verificar.sh …` de este plan se ejecutan **desde la raíz del repo**, siempre como
   `env -C /home/cesar/Dev/personal/mvp/hefesto-notas-memos-supabase bash $S/verificar.sh …` (un hook bloquea `cd`).
1. TDD: primero el comando en rojo con `verificar.sh memos-kit-r4 <N> --rojo '<cmd>'`, luego el cambio, luego el
   **mismo** comando en verde sin `--rojo`.
2. `verificacion.txt` es de solo anexar y solo lo escribe `verificar.sh`. Si sale 65 (bloque abierto), parar y
   reportar. Nunca cortar una verificación a la mitad.
3. Commit con `git -C <repo> commit --only -m '<mensaje literal>' -- <rutas>`; español, **sin** `Co-Authored-By`
   ni atribución a IA, sin `--no-verify`, sin `*_OMITIR`, sin `SKIP_PREPUSH`.
4. Prohibido: push, PR, merge, Docker fuera de `## Docker permitido`, cambiar de rama, `stash`/`reset`/`rebase`,
   `git add -A`/`.`, tocar `.superpowers/` a mano, debilitar o borrar tests, tocar el worktree
   `/home/cesar/ai-worktrees/n8n-memos`.
5. `actionlint` se corre **siempre** con `taskset -c 0-3` (sin eso se cuelga en el Xeon de 72 núcleos).
   actionlint **no** entra en la suite bats (no está en `ubuntu-latest`): solo se corre en local, en la Tarea final.
6. Todo hallazgo de shellcheck que reporte actionlint en `ci.yml` se corrige en el script, **nunca** con
   `# shellcheck disable` ni `-ignore`.
7. Si un test o un paso resulta contradictorio con este plan, parar y reportar.

## Tarea 1 — Workflow válido, con dependencias verificadas y sin tests saltados

**Archivos exactos**: `.github/workflows/ci.yml`, `.gitleaks.toml` (solo el comentario), `tests/ci_workflow.bats`
(nuevo).

**Pasos**

1. `tests/ci_workflow.bats` (nuevo, escrito primero). **No** carga `ayudante.bash` (pone `tests/stubs` en el
   `PATH` y activa `set -uo pipefail`; ver `deploy.bats:8-10`): define `RUTA` como `tests/catalogo.bats:5`. Todos los casos
   leen el workflow con **PyYAML** (`python3 - <<'PY' ... import yaml ... yaml.safe_load(...)`, igual que
   `tests/catalogo.bats:8-12`); nada de `grep` sobre el YAML. Casos:
   - `@test "ci.yml es YAML valido con el job pruebas"`: `yaml.safe_load` no lanza y
     `jobs.pruebas.steps` es una lista no vacía. Rojo hoy (error de YAML).
   - `@test "checkout trae el historial completo"`: `steps[0].uses == "actions/checkout@v4"` y
     `steps[0].with["fetch-depth"] == 0`. Rojo hoy.
   - `@test "ci instala age y gitleaks verificados antes de la suite"`: localizar por `name` exacto los pasos
     `Instalar bats, shellcheck y age`, `Instalar gitleaks` y `Suite bats`; afirmar que existen, que sus índices
     de los dos primeros son menores que el de `Suite bats`, que `age` y `python3-yaml` aparecen como
     palabra (`re.search(r"\bage\b", run)`, `re.search(r"\bpython3-yaml\b", run)`) en el `apt-get install`, y que
     el `run` de `Instalar gitleaks` cumple: `run.count("sha256sum -c") == 1`, `re.search(r"\b[0-9a-f]{64}\b", run)`
     (hash **literal** en el YAML, y no trivial: `len(set(h)) > 4`), `"checksums" not in run`, `curl -fsSL` y la URL `https://github.com/gitleaks/gitleaks/releases/download/v8.21.2/gitleaks_8.21.2_linux_x64.tar.gz`.
     Rojo hoy.
   - `@test "gitleaks de ci usa el binario y la configuracion del repo"`: el `run` de `Buscar secretos` no
     contiene `docker`, empieza (tras `strip()`) por `gitleaks detect` y contiene `--config .gitleaks.toml`; además el índice de `Instalar gitleaks` es menor que el de
     `Buscar secretos` (depende del `GITHUB_PATH`). Rojo hoy.
   - Cuatro casos **de comportamiento** del paso `Suite bats` (rojos hoy porque el paso no tiene la lógica):
     extraer su `run` con PyYAML a `$BATS_TEST_TMPDIR/suite.sh`; crear `$BATS_TEST_TMPDIR/bin/bats` falso que guarda sus argumentos
     (`printf '%s\n' "$@" > "$BATS_TEST_TMPDIR/args"`);
     ejecutar `run env PATH="$BATS_TEST_TMPDIR/bin:$PATH" RUNNER_TEMP="$BATS_TEST_TMPDIR" bash "$BATS_TEST_TMPDIR/suite.sh"`:
     - `@test "suite de ci falla si bats informa un skip"`: el bats falso imprime `1..1` y
       `ok 1 x # skip (falta age)` y sale 0 → `[ "$status" -ne 0 ]` y `[[ "$output" == *"Hay pruebas saltadas"* ]]`.
     - `@test "suite de ci pasa sin skips"`: imprime `1..1` y `ok 1 x` y sale 0 → `[ "$status" -eq 0 ]`, y
       `$BATS_TEST_TMPDIR/args` contiene la línea `--tap` y la línea `tests/` (`grep -qx`).
     - `@test "suite de ci falla si bats falla"`: imprime `1..1` y `not ok 1 x` y sale 1 →
       `[ "$status" -ne 0 ]` y `[[ "$output" != *"Hay pruebas saltadas"* ]]` (comprueba que falla por `pipefail`).
     - `@test "suite de ci falla si bats no corre ninguna prueba"`: imprime solo `1..0` y sale 0 →
       `[ "$status" -ne 0 ]` y `[[ "$output" == *"No corrio ninguna prueba"* ]]`.
2. Rojo: `bash $S/verificar.sh memos-kit-r4 1 --rojo 'bats tests/ci_workflow.bats'`.
3. `ci.yml`:
   - `actions/checkout@v4` con `with: fetch-depth: 0`.
   - `Instalar bats y shellcheck` → `Instalar bats, shellcheck y age`, con `apt-get install -y --no-install-recommends bats shellcheck age python3-yaml`.
   - `Shellcheck limpio` (literal, **sin** `2>/dev/null`: las tres carpetas existen y un error de `find` debe verse): `mapfile -t files < <(find scripts ops tests -type f \( -name "*.sh" -o -name "*.bash" \))`
     y `if [ "${#files[@]}" -gt 0 ]; then shellcheck -S style -x "${files[@]}"; fi`.
   - Sangrar 2 espacios más el cuerpo de los bloques `run: |` de `ci.yml:24-40` y `ci.yml:42-58` (heredoc
     `ENVEOF` incluido: el escalar de bloque quita la sangría común, así que el heredoc sigue funcionando).
   - Paso nuevo `Instalar gitleaks`, antes de `Suite bats`: `set -euo pipefail`; `curl -fsSL -o
     "$RUNNER_TEMP/gitleaks.tar.gz" <URL de arriba>`; `echo "<sha256 literal>  $RUNNER_TEMP/gitleaks.tar.gz" |
     sha256sum -c -`; `tar -xzf ... -C "$RUNNER_TEMP/bin" gitleaks` (crear el directorio antes);
     `echo "$RUNNER_TEMP/bin" >> "$GITHUB_PATH"`. El sha256 literal se toma de
     `https://github.com/gitleaks/gitleaks/releases/download/v8.21.2/gitleaks_8.21.2_checksums.txt` (línea de
     `gitleaks_8.21.2_linux_x64.tar.gz`). Nunca `curl | sh`.
   - `Suite bats`: `set -euo pipefail`; `bats --tap tests/ | tee "$RUNNER_TEMP/bats.tap"`; luego
     `if grep -qE '^ok [0-9]+ .* # skip' "$RUNNER_TEMP/bats.tap"; then echo "Hay pruebas saltadas: la CI no las acepta" >&2; exit 1; fi`;
     y `if ! grep -qE '^ok [0-9]+ ' "$RUNNER_TEMP/bats.tap"; then echo "No corrio ninguna prueba" >&2; exit 1; fi`.
     (Solo líneas TAP: bats repite como diagnóstico `# …` la salida de un test que falla, y esa salida puede traer el
     texto `# skip`; crítica ronda extra, objeciones 3 y 4.)
   - `Buscar secretos`: literal, una sola línea y sin `set`:
     `run: gitleaks detect --source . --no-banner --redact --config .gitleaks.toml`.
4. `.gitleaks.toml:13-15`: el comentario queda como «gitleaks 8.18.x ignora en silencio la forma de array
   [[allowlists]]; la CI usa 8.21.2, que rechaza una configuración con las dos formas». Nada más cambia.
5. Verde: `bash $S/verificar.sh memos-kit-r4 1 'bats tests/ci_workflow.bats'` → exit 0.
6. Comprobación local del hash (con el mismo `<sha256 literal>` que quedó en el YAML):
   `bash $S/verificar.sh memos-kit-r4 1 'd=$(mktemp -d) && curl -fsSL -o "$d/g.tar.gz" https://github.com/gitleaks/gitleaks/releases/download/v8.21.2/gitleaks_8.21.2_linux_x64.tar.gz && h=$(python3 -c "import yaml,re;s=[x for x in yaml.safe_load(open(\".github/workflows/ci.yml\"))[\"jobs\"][\"pruebas\"][\"steps\"] if x.get(\"name\")==\"Instalar gitleaks\"][0][\"run\"];print(re.search(r\"\\b[0-9a-f]{64}\\b\",s).group(0))") && echo "$h  $d/g.tar.gz" | sha256sum -c - ; rc=$?; rm -rf "$d"; exit $rc'`
   → exit 0. (Si el escapado da problemas, el constructor puede poner el mismo código Python en
   `tests/ci_workflow.bats` como caso extra, sin quitar este bloque de evidencia.)

**Tests de aceptación**: los 8 casos de `tests/ci_workflow.bats` (todos rojos hoy, verdes después) y la
comprobación del hash del paso 6; regresión: el resto de `bats tests/` sigue verde **sin skips**.

**Verificación**

```
bash $S/verificar.sh memos-kit-r4 1 --rojo 'bats tests/ci_workflow.bats'
bash $S/verificar.sh memos-kit-r4 1 'bats tests/ci_workflow.bats'
(y el comando del paso 6)
```

**Commit**: `fix(ci): el workflow no era YAML valido y la suite podia saltarse las pruebas de respaldo cifrado`
— `git commit --only -- .github/workflows/ci.yml .gitleaks.toml tests/ci_workflow.bats`

## Tarea final

```
bash $S/verificar.sh memos-kit-r4 final 'set -o pipefail; t=$(mktemp) && bats --tap tests/ | tee "$t" && ! grep -qE "^ok [0-9]+ .* # skip" "$t" && grep -qE "^ok [0-9]+ " "$t" && taskset -c 0-3 actionlint .github/workflows/ci.yml && mapfile -t f < <(find scripts ops tests -type f \( -name "*.sh" -o -name "*.bash" \)) && shellcheck -S style -x "${f[@]}" && python3 -m compileall -q scripts && red-team-fuzzer . && universal-pattern-detector --with-semgrep . && gitleaks detect --source . --no-banner --redact --config .gitleaks.toml'
```

Antes, ejecución local de los cuerpos de los dos pasos de composición (cubierto por `## Docker permitido`):

```
bash $S/verificar.sh memos-kit-r4 final 'set -e; for n in "Composicion valida" "Composicion de la receta de deploy"; do t=$(mktemp); python3 -c "import yaml,sys;s={x.get(\"name\"):x for x in yaml.safe_load(open(\".github/workflows/ci.yml\"))[\"jobs\"][\"pruebas\"][\"steps\"]};open(sys.argv[1],\"w\").write(s[sys.argv[2]][\"run\"])" "$t" "$n"; bash "$t"; rm -f "$t"; done'
```

(si el escapado falla, el mismo código va a un script temporal fuera del repo; el bloque de evidencia es obligatorio).

Esperado: exit 0 y ninguna línea `# skip`. Si en local sale un `# skip`, el constructor para y lo reporta.
El ensayo real con Docker **no** se repite (no hay cambio en respaldo/restauración; su evidencia es la de
`memos-kit-r3`).

Antes del push, el **arquitecto** comprobó el historial completo de todas las ramas remotas (2026-12-10:
`git fetch origin --prune && git log --all -p | gitleaks stdin --no-banner --redact --exit-code 1 --config .gitleaks.toml`
→ `no leaks found`, rc=0), porque con `fetch-depth: 0` la CI escanea también ramas ajenas. Si gitleaks encuentra
algo en el historial remoto: parar y reportar a César; **nunca** tocar `.gitleaks.toml` para silenciarlo.

Después, el **arquitecto** (no el constructor) empuja `HEAD:feature/memos-kit-r3`, y registra
`bash $S/verificar.sh memos-kit-r4 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/hefesto-notas-memos-supabase'`
(ruta absoluta: `verificar.sh` ejecuta con `bash -c` y `$S` no está exportada)
(el script toma `git rev-parse HEAD` como sha, que es el commit empujado) → exit 0. Además comprueba en el
log del job que la suite corrió sin saltos:
`gh run view <id> -R Hefesto-spa/hefesto-notas-memos-supabase --log | grep -cE 'ok [0-9]+ .* # skip'` → `0`
con `id=$(gh run list -R Hefesto-spa/hefesto-notas-memos-supabase --commit "$(git rev-parse HEAD)" --workflow CI --json databaseId,event -q '[.[]|select(.event=="pull_request")][0].databaseId')`
(si sale vacío, el run `push`) (solo líneas TAP: el script del paso, que contiene el texto `# skip`, también aparece en el log; `grep -c` sale 1
cuando cuenta 0).

Si `ci-github.sh` sale ≠ 0 o el conteo de skips es > 0, el slug **no** se cierra: se descarga el log del job
fallido, se diagnostica y se abre un plan `memos-kit-r5` con la corrección y su test. Nunca se reintenta el run
sin cambio ni se marca aprobado.

## Fuera de alcance

- Cambios en `scripts/`, `deploy/`, `sql/`, `catalogo.yaml` o el ensayo (ya revisados en `memos-kit-r3`).
- `scripts/estado-coolify.sh:15,34` con la URL del panel por WireGuard como valor por omisión: anotado para
  César; cambiarlo altera el verificador de despliegue.
- Instalar actionlint en la CI de GitHub.
- Fijar `actions/checkout` por SHA de commit (hoy por etiqueta `@v4`: riesgo de cadena de suministro, anotado
  para César).
- Cambiar la versión de gitleaks obliga a repetir el paso 6 de la Tarea 1.
- `tests/deploy.bats:100` (`run python3 - "$render" "$RAIZ"` sin heredoc: Python recibe un programa vacío y sale 0,
  así que «los binds de la receta caen en la raíz del repositorio» no comprueba nada): falso verde **anotado para César**.
  Este plan solo arregla la CI (instrucción de César del 10-dic: «arregla solo el YAML inválido del CI según el plan»);
  va a un plan aparte con su rojo (render manipulado con un bind a `/etc`), con el criterio de `scripts/coolify-check.sh:212-215`.
- Crear `develop`, fusionar el PR #2 a `main` (es producción: lo decide César), tags y releases.

## Sellado forzado (César, 10-dic, ronda extra)

Crítica Opus de la ronda extra: 5 objeciones, todas menores (forma, permisos de solo lectura y comprobaciones
adicionales; ninguna cambia el diseño ni la seguridad). Cómo quedaron:

1. `docker compose version` y `command -v docker` sin cubrir por `## Docker permitido`: se añadieron como consultas de
   solo lectura del cliente (las corren `tests/deploy.bats:81,92`).
2. Falso verde en `tests/deploy.bats:100` (python sin heredoc): queda en `## Fuera de alcance` con su nombre y su línea,
   y anotado para César. Es la alternativa que la propia crítica admite, y respeta el alcance que fijó César (solo la CI).
3. Detección de skips anclada a líneas TAP (`^ok [0-9]+ .* # skip`) en el paso `Suite bats` y en la Tarea final.
4. Suite vacía: el paso exige al menos una línea `^ok [0-9]+ ` (`No corrio ninguna prueba`), con un octavo caso de
   comportamiento; la Tarea final exige lo mismo.
5. Forma de los comandos: la regla 0 fija `env -C <repo>` para todo `verificar.sh`.

PLAN_LISTO
