# Plan: los gates de producción no dan verde con todo skipped

Slug: `gates-produccion-todo-skipped` · Rama: `bugfix/gates-produccion-todo-skipped` (desde `origin/main` @ 842bda8)
Repo: `buguenocesar92/scripts` (personal). Tres scripts manuales; ningún timer los invoca.

## Diagnóstico

Agujero confirmado el 30-nov y reproducido con `gh` simulado (21 tests rojos de 31, ver Tarea 1):

1. `produccion-2026-10-13.sh:175` y `:179`, `produccion-2026-10-14.sh:146` y `:150` deciden "verde" con
   `gh_for "$r" pr checks "$n" 2>/dev/null | awk -F'\t' '$2!="pass" && $2!="skipping" && $1!="Dependabot"' | wc -l || true`.
   Solo cuentan filas malas. Dan verde (0 malas) cuando:
   - todos los checks están en `skipping` (un CI saltado entero no valida nada);
   - `gh pr checks` no imprime nada;
   - `gh pr checks` falla (`2>/dev/null` y `|| true` se comen el rc);
   - solo aprobó Dependabot.
   Luego fusionan en `produccion-2026-10-13.sh:194` y `produccion-2026-10-14.sh:165`.
2. `produccion-2026-10-14.sh:187` cuenta igual los checks de los releases hacia `main`, solo informa, y
   `fase_alerta` (`produccion-2026-10-14.sh:200`) encola siempre la alerta «Listo para producción… en VERDE»,
   aunque el release tenga todo skipped, conflictos o no se haya podido leer.
3. `merge-4a.sh:20-24` cuenta los check-runs por su cuenta (`n>0`, `pend==0`, `bad==0`): con todos en `skipped`
   llega a `merge-4a.sh:36` y fusiona. No exige ningún `success`.
4. Los tres ya atan la fusión al head verificado con `--match-head-commit` (`produccion-2026-10-13.sh:194`,
   `produccion-2026-10-14.sh:165`, `merge-4a.sh:36`). **Eso no se toca.**

### Regla correcta y de dónde se reutiliza

La regla es `gate_pr_checks_verdes <repo> <pr>` del gate de ci-xeon: todos los checks en `pass|skipping`, al menos
un `pass` que no sea de Dependabot, `gh` sale 0, la salida es exactamente UNA lista bien formada, y el conteo se
hace dentro de `jq` (el nombre de un check es dato ajeno: un `|`, un tabulador o un salto de línea no fabrican
filas ni campos). Devuelve 0 = verde, 1 = hay rojos/pendientes, 2 = no verificable.

Hechos verificados el 30-nov (corrigen el encargo):

- `gate_pr_checks_verdes` **no está en `main` de ci-xeon**. El PR #34 (fusionado) solo arregló
  `gate_checks_verdes` (check-runs por sha). `gate_pr_checks_verdes` vive en la rama
  `bugfix/mergers-todo-skipped-main` (ci-xeon PR #35, abierto) y en el checkout instalado
  `/home/cesar/Dev/scripts/ci-xeon/gate-8a51.sh`, que hoy está en `feature/ci-prioridad-deploy-20261129` y la trae.
- El `gate-8a51.sh` propio de este repo **no la define**, ni en `main` ni en la rama del PR #21
  (`bugfix/gate-8a51-todo-skipped`), que solo arregla `gate_checks_verdes`.

Decisión: **source por ruta del gate de ci-xeon instalado**, sin copiar la función a este repo.

- No se duplica lógica: la regla queda en un solo archivo (el de ci-xeon); aquí solo se llama.
- No se toca `gate-8a51.sh` de este repo: el PR #21 edita ese archivo y no se pisa.
- Los tres scripts ya nombran `/home/cesar/Dev/scripts/ci-xeon/gate-8a51.sh` como «ruta canónica del host».
- Es fail-closed: si después de cargar los gates nadie define `gate_pr_checks_verdes` (por ejemplo, el checkout
  de ci-xeon pasa a `main` antes de fusionar el PR #35), el script **aborta con salida 1 antes de consultar o
  fusionar nada**. El día que la copia local traiga la función, se usa esa y no hace falta el segundo source.
- Se descartó `gate_checks_verdes <repo> <sha>` para `merge-4a.sh`: la copia local de `main` existe pero sin el
  arreglo, así que su presencia no prueba que exija un `success`. Con `gate_pr_checks_verdes`, existir = estar bien.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un arreglo de causa. Se cambia un conteo propio por la
  llamada a una función que ya existe; no hay tres casos nuevos ni acoplamiento que justifique una abstracción.

## Reglas para el constructor (valen en todas las tareas)

- **Prohibido** exportar, definir o pasar `CARGA_MAX_TRABAJOS`, `CARGA_MAX_HOLGADO` ni ninguna variable
  `CARGA_MAX_*`, y prohibido invocar `~/bin/carga-segura`: el constructor ya corre dentro de un cupo y anidarlo
  lo cuelga. Los comandos de este plan son livianos (`gh` simulado, sin red) y se corren tal cual están escritos.
- No editar nada fuera de este repo: ni `~/.claude/skills/**`, ni `~/.local/share/arquitecto-carriles/**`, ni
  `~/bin/carga-segura`, ni `/home/cesar/Dev/scripts/**` (es otro checkout, con cambios ajenos).
- No editar `gate-8a51.sh`, ni los cuatro archivos de test de la Tarea 1 después de copiarlos, ni los originales en
  `.superpowers/minimax/gates-produccion-todo-skipped/tests/`.
- No tocar `--match-head-commit` ni las llamadas `gate_base_desarrollada`, `gate_4a_condicion`, `gate_head_intacto`.
- Commits locales por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA. Sin push.
- No leer `.env`. No usar `HUMAN_OVERRIDE`. No usar `gh auth switch`.

## Tarea 1: tests de aceptación en su sitio, en rojo

Archivos (copia **byte a byte**, sin cambiar nada, desde `.superpowers/minimax/gates-produccion-todo-skipped/tests/`):

- `tests/gates-produccion-ayudante.bash`
- `tests/produccion-2026-10-13-checks.bats`
- `tests/produccion-2026-10-14-checks.bats`
- `tests/merge-4a-checks.bats`

Los escribió el arquitecto y están commiteados antes de sellar. Usan un `gh` simulado (y `git` y `sleep`
simulados para `merge-4a.sh`) y la función real `gate_pr_checks_verdes` del gate de ci-xeon instalado. Si ese gate
no existe o no trae la función, la suite falla: es correcto, no se arregla aquí (se escribe `bloqueo.md`).

Rojo esperado antes de tocar los scripts (31 tests, 21 fallan; los 10 que pasan son los controles y los de `|`):

```
bash $S/verificar.sh gates-produccion-todo-skipped 1 --rojo 'bats tests/produccion-2026-10-13-checks.bats tests/produccion-2026-10-14-checks.bats tests/merge-4a-checks.bats'
```

Verde de la tarea (las copias son idénticas y pasan shellcheck):

```
bash $S/verificar.sh gates-produccion-todo-skipped 1 'for f in gates-produccion-ayudante.bash produccion-2026-10-13-checks.bats produccion-2026-10-14-checks.bats merge-4a-checks.bats; do cmp ".superpowers/minimax/gates-produccion-todo-skipped/tests/$f" "tests/$f" || exit 1; done; shellcheck -x tests/gates-produccion-ayudante.bash tests/produccion-2026-10-13-checks.bats tests/produccion-2026-10-14-checks.bats tests/merge-4a-checks.bats'
```

Salida esperada: sin salida, código 0.

Criterios de aceptación: los cuatro archivos existen en `tests/`, idénticos a los originales; commit propio.

## Tarea 2: `produccion-2026-10-13.sh` usa la regla única

Archivo: `produccion-2026-10-13.sh` (solo ese).

a) Justo después de la línea `. "$GATE"` (`produccion-2026-10-13.sh:14`), este bloque exacto:

```bash
# gate_pr_checks_verdes (regla unica de "checks verdes") vive en el gate de ci-xeon: si el gate cargado
# no la trae, se carga el de ci-xeon; si aun asi falta, se ABORTA (fail-closed).
if ! declare -F gate_pr_checks_verdes >/dev/null; then
  GATE_CI="${MAVI_GATE_CI_XEON:-/home/cesar/Dev/scripts/ci-xeon/gate-8a51.sh}"
  # shellcheck source=/dev/null
  [ -r "$GATE_CI" ] && . "$GATE_CI"
fi
declare -F gate_pr_checks_verdes >/dev/null || { echo "ABORT: ningun gate cargado define gate_pr_checks_verdes (fail-closed)" >&2; exit 1; }
```

b) En `fase_merge`, el bloque que va desde `bad="$(gh_for "$r" pr checks ...` (`produccion-2026-10-13.sh:175`)
hasta el `fi` que cierra `if [[ "${bad:-0}" -gt 0 ]]` (justo antes de `say "  mergeando $r#$n -> develop"`) se
reemplaza por este, y se quita la línea `local bad` que queda sin uso:

```bash
      if ! GH_TOKEN="$(token_for "$ORG")" gate_pr_checks_verdes "$r" "$n"; then
        warn "  #${n} sin checks verdes verificables; intento update-branch"
        run gh_for "$r" pr update-branch "$n" || true
        if ! GH_TOKEN="$(token_for "$ORG")" gate_pr_checks_verdes "$r" "$n"; then
          warn "  #${n} sigue sin checks verdes verificables; no mergeo"
          skipped=$((skipped+1)); continue
        fi
      fi
```

El comentario de atomicidad, `head_sha=…`, su comprobación, y todo lo que sigue a `say "  mergeando…"` quedan
como están. `fase_pr` no se toca (su resumen es informativo).

Verificación:

```
bash $S/verificar.sh gates-produccion-todo-skipped 2 'bats tests/produccion-2026-10-13-checks.bats && test "$(shellcheck -x -f gcc produccion-2026-10-13.sh | grep -c .)" -le 1'
```

Salida esperada: `1..9` y nueve líneas `ok`; código 0. (El `-le 1` es la línea base de shellcheck de `main`: no
se agregan hallazgos.)

Criterios de aceptación: los 9 tests pasan; ya no queda ningún `pr checks … | awk … | wc -l` en `fase_merge`;
`--match-head-commit "$head_sha"` intacto; commit propio.

## Tarea 3: `produccion-2026-10-14.sh` usa la regla única y no avisa en falso

Archivo: `produccion-2026-10-14.sh` (solo ese).

a) El mismo bloque (a) de la Tarea 2, justo después de `. "$GATE"` (`produccion-2026-10-14.sh:14`).

b) En `fase_merge_desarroll`, el mismo reemplazo (b) de la Tarea 2 sobre `produccion-2026-10-14.sh:146-155`
(incluida la línea `local bad`).

c) En `fase_verificar`, el bloque `local pending` … `fi` (`produccion-2026-10-14.sh:186-190`) se reemplaza por:

```bash
        if ! GH_TOKEN="$(token_for "$ORG")" gate_pr_checks_verdes "$r" "$n"; then
          warn "    checks no verdes o no verificables: el release no esta listo"
          all_ok=false
        fi
```

y la última línea de la función (`produccion-2026-10-14.sh:197`) pasa a ser:

```bash
  if $all_ok; then RELEASES_VERDES=1; say "Todas las releases están listas"; fi
```

d) `fase_alerta` no encola nada si la verificación no dejó todo en verde. Antes de `fase_alerta() {` se declara
`RELEASES_VERDES=0` y la función empieza con:

```bash
  if [[ "$RELEASES_VERDES" != "1" ]]; then
    warn "No se encola la alerta: hay releases sin checks verdes verificables (o no se verificaron)"
    return 0
  fi
```

Verificación:

```
bash $S/verificar.sh gates-produccion-todo-skipped 3 'bats tests/produccion-2026-10-14-checks.bats && test "$(shellcheck -x -f gcc produccion-2026-10-14.sh | grep -c .)" -le 2'
```

Salida esperada: `1..13` y trece líneas `ok`; código 0.

Criterios de aceptación: los 13 tests pasan; no queda ningún `pr checks … | awk … | wc -l` en
`fase_merge_desarroll` ni en `fase_verificar`; `--match-head-commit "$head_sha"` intacto; commit propio.

## Tarea 4: `merge-4a.sh` exige la regla única antes de fusionar

Archivo: `merge-4a.sh` (solo ese).

a) El mismo bloque (a) de la Tarea 2, justo después de `. "$GATE"` (`merge-4a.sh:14`).

b) Inmediatamente antes de la línea `gate_4a_condicion "$r" "$pr" || …` (`merge-4a.sh:33`), con su misma sangría:

```bash
    gate_pr_checks_verdes "$r" "$pr" || { echo "NO se fusiona: checks no verdes o no verificables"; continue; }
```

La espera propia sobre los check-runs (líneas 20-24) se conserva: decide cuándo dejar de esperar y cuándo hay un
rojo; quien decide que está verde es el gate. `GH_TOKEN` ya está exportado en `merge-4a.sh:15`. No se corrige el
resto del script (comillas, rutas fijas).

Verificación:

```
bash $S/verificar.sh gates-produccion-todo-skipped 4 'bats tests/merge-4a-checks.bats && test "$(shellcheck -x -f gcc merge-4a.sh | grep -c .)" -le 17'
```

Salida esperada: `1..9` y nueve líneas `ok`; código 0.

Criterios de aceptación: los 9 tests pasan; `--match-head-commit $head` intacto; commit propio.

## Verificación final

```
bash $S/verificar.sh gates-produccion-todo-skipped final 'bats tests/produccion-2026-10-13-checks.bats tests/produccion-2026-10-14-checks.bats tests/merge-4a-checks.bats'
bash $S/verificar.sh gates-produccion-todo-skipped final 'shellcheck -x tests/gates-produccion-ayudante.bash tests/produccion-2026-10-13-checks.bats tests/produccion-2026-10-14-checks.bats tests/merge-4a-checks.bats && test "$(shellcheck -x -f gcc produccion-2026-10-13.sh | grep -c .)" -le 1 && test "$(shellcheck -x -f gcc produccion-2026-10-14.sh | grep -c .)" -le 2 && test "$(shellcheck -x -f gcc merge-4a.sh | grep -c .)" -le 17'
bash $S/verificar.sh gates-produccion-todo-skipped final 'git diff --quiet origin/main -- gate-8a51.sh && for f in gates-produccion-ayudante.bash produccion-2026-10-13-checks.bats produccion-2026-10-14-checks.bats merge-4a-checks.bats; do cmp ".superpowers/minimax/gates-produccion-todo-skipped/tests/$f" "tests/$f" || exit 1; done'
bash $S/verificar.sh gates-produccion-todo-skipped final 'red-team-fuzzer .'
bash $S/verificar.sh gates-produccion-todo-skipped final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada del primero: `1..31` y 31 líneas `ok`. Todos con código 0.

## Fuera de alcance

- `gate-8a51.sh` de este repo y los PR #14 a #29 (incluido el #21): no se tocan.
- ci-xeon: no se toca. Que `gate_pr_checks_verdes` llegue a su `main` depende del PR #35 de ci-xeon.
- `--match-head-commit` y los gates de 4a condición, base y head: sin cambios.
- Defectos previos que se vieron al escribir los tests y **no** se arreglan aquí (van al informe):
  - `fase_merge`/`fase_merge_desarroll`/`fase_verificar` leen `numero, cabeza, base` en `n base head` (orden
    cruzado): solo procesan PR cuya rama de cabeza se llama igual que la base esperada.
  - `SOLO_FASE` corta el script en la primera fase que no coincide (`run_fase` devuelve 1 bajo `set -e`).
  - `fase_pr` muere bajo `set -e` si `gh pr checks` sale distinto de 0 (checks rojos o pendientes).
  - `produccion-2026-10-14.sh` muere con «gh no autenticado» en modo dry-run.
  - Los gates fijan `muni-graneros/<repo>`: los paquetes `laravel-*` de la cuenta personal nunca pasan (fail-closed).
  - `release_en_curso` consulta `repos/<repo>/…` sin dueño.
  - La alerta dice «19 releases» fijo.
  - Comillas y rutas fijas de `merge-4a.sh` (17 hallazgos de shellcheck en `main`).
- Subir cupos de `carga-segura` (`CARGA_MAX_*`): prohibido.
- Push, PR y merge: los hace el arquitecto después de la revisión; el constructor no publica.

PLAN_LISTO
