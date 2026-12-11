# Plan `e2e-cobranza-r2` (hefesto-bundle): el workflow E2E n8n prueba su conducta y el token del registro solo corre bajo el environment e2e-n8n

Repo: `/home/cesar/ai-worktrees/hefesto-bundle-e2e-cobranza`, rama `feature/e2e-cobranza-r2`, creada desde `develop`
en `cc7dc859` (merge del #13, 4-dic). El #13 ya está fusionado y el #14 cerrado sin fusionar (4-dic). Rutas relativas a
ese worktree. Repo en GitHub: `Hefesto-spa/hefesto-bundle` (los repos pasaron a la org el 4-dic).
Bases: planes `e2e-cobranza-gha` y `e2e-borrador-cobranza`. Origen: crítica post hoc de Codex y su triage
(`/home/cesar/Dev/reports/personal/hefesto-critica-codex-posthoc-20261203.md`).

**Zona sensible: sí** (desde el 4-dic absorbe el carril `e2e-n8n-secreto-protegido`: secret de CI y cadena de
suministro de Actions). **Constructor: Codex** (`codex exec -s workspace-write … < /dev/null`, sin red); sonnet solo si
Codex no tiene cuota, declarado en el informe. Todo paso con `gh`, `push` o red lo ejecuta el coordinador. Revisa
Gemini (Copilot comparte proveedor con Codex). Re-plan automático apagado (`ARQ_REPLAN_AUTO=0`).

**Crítica (agy sin sesión, 4-dic).** Excepción de Brain: crítica de Codex registrada + `ARQ_CRITICA_PLAN=0`. Veredicto
literal en `~/.local/state/minimax-arquitecto/hefesto-bundle-e2e-cobranza-e1c37adb7847/e2e-cobranza-r2/critica-codex-20261204.txt`
(«CRITICA: OBJECIONES», 6 puntos); su incorporación va en la sección «Objeciones de la crítica (4-dic)», al final.

## Precondición (lo primero que corre el constructor)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 0 'test "$(git rev-parse HEAD)" = cc7dc859ca22b2b3f583fe43128a5cf40b4e3939 && test "$(git branch --show-current)" = feature/e2e-cobranza-r2 && test -z "$(git status --short)"'
```

Salida esperada: exit 0. Si falla, escribir `bloqueo.md` con la salida y PARAR (otra sesión movió la rama).

## Diagnóstico (verificado en 94a0a54; los archivos citados son idénticos en `cc7dc859`: `git diff --stat 94a0a54 cc7dc859 -- .github/workflows tests/estaticos tests/n8n/correr.sh` vacío)

1. `tests/estaticos/e2e-n8n-workflow.bats:102-110`: el test «falla claro si falta el secret» solo busca el texto
   `test -n "$REGISTRO_READ_TOKEN"` en el `run:` (línea 108). Un `echo`, un comentario o un `test` sin `exit 1`
   pasarían. El paso real está en `.github/workflows/e2e-n8n.yml:45-52`. Falta ejecutar el bloque con la variable
   vacía y exigir salida distinta de 0.
2. `.github/workflows/e2e-n8n.yml:70,78`: el paso `make test-n8n` confía en `shell: bash` (GitHub lo corre como
   `bash --noprofile --norc -eo pipefail {0}`) para que el `| tee` no esconda el fallo de `make`. Es cierto en GHA,
   pero el test (`bats:65-66`) solo mira la clave `shell`. Se agrega `set -o pipefail` explícito al `run:` y un test que
   lo ejecuta con un `make` falso que sale 3 bajo `bash -e` **sin** pipefail: tiene que salir 3.
3. No hay `actionlint` en ninguna verificación. Está instalado (`/home/cesar/.local/bin/actionlint`, 1.7.7).
   Corrido hoy: `e2e-n8n.yml` sale limpio; `ci.yml` sale 1 por `.github/workflows/ci.yml:48`
   (`bats --recursive $(ls -d tests/* | grep -v '^tests/n8n$')`: SC2046 y SC2010, vía shellcheck integrado).
   `ci.yml` es un workflow tocado por esta rama (`ci.yml:43`), así que la línea 48 se corrige: mismo conjunto de
   directorios con extglob (`tests/!(n8n)`) y `shell: bash -O extglob -eo pipefail {0}`. Probado con actionlint
   sobre un workflow mínimo: exit 0. **Cambio fuera del encargo original, declarado como necesario** (aceptado por el
   coordinador dev-8e, 3-dic): sin él, la verificación con actionlint de este plan no puede quedar verde; el PR lo
   declara igual. El `run:` sigue empezando por `bats ` (lo exigen
   `tests/estaticos/makefile.bats:69` y `tests/estaticos/e2e-n8n-workflow.bats:129`).
4. El filtro del borrador es `^b:` (`e2e-n8n.yml:77`) y `tests/n8n/correr.sh:29` lo pasa a `bats --filter` sobre
   `tests/n8n` (sin `--recursive`). Hoy: `grep -cE '^@test .b:' tests/n8n/*.bats` da 3 solo en
   `tests/n8n/82_cobranza_b.bats` (líneas 28, 68, 89) y no hay `.bats` en subdirectorios. Nada lo fija: se agrega un
   test con el conteo exacto.
5. Cierre anterior con carrera: `gh run list` justo después de abrir el PR puede volver vacío; no se exigía
   `conclusion == success` del run ni que el borrador quedara cerrado sin fusionar. Con el rediseño de Brain (el
   secret solo en push a `develop`/`main` bajo environment), la evidencia E2E deja de ser de este carril; el #14 ya está
   cerrado (4-dic) y se comprueba que no corre ningún E2E por PR. El run vigente del borrador
   (46837622196, sobre 94a0a54) falló en «Comprobar el secret del registro»: **el secret `REGISTRO_READ_TOKEN` no
   existe todavía**. (El secret ya existe en el environment `e2e-n8n`, pero el workflow no declara `environment:`.)
6. Jobs reales de hefesto-bundle (de `.github/workflows/*.yml` y `gh pr checks 13 --json name`):
   `Pruebas y lint (sin servicios externos)` (workflow CI) y `E2E de n8n (docker del runner)` (workflow E2E n8n,
   solo en PR a `main`). **No existe un job «Política de workflows» en este repo**; como actionlint está instalado,
   no hace falta.
7. Escáneres: `universal-pattern-detector` solo analiza `.php .ts .js .jsx .tsx .py .go .rs`
   (`EXTENSIONES_SOPORTADAS`, línea 1586 del script): sobre el diff de esta rama (yml y bats) siempre informa
   «0 archivos analizados» y sale 0. Se corre con `--todo` y se exige `archivos_analizados > 0`.
   `red-team-fuzzer --base cc7dc85…` sí analiza el diff (3 archivos hoy) y se exige `> 0`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son pasos de un workflow y tests bats que los ejecutan; no hay
  variantes de comportamiento ni acoplamiento que desacoplar.

## Datos de cliente: no

Solo workflows de CI y tests estáticos con valores ficticios (`valor-ficticio-de-prueba`); ningún dato de tenants,
ningún secret real.

## Tarea 1: pipefail explícito, el secret probado ejecutándolo, conteo de `^b:` y `ci.yml` limpio para actionlint

Archivos (solo estos tres):
- `tests/estaticos/e2e-n8n-workflow.bats` (primero; tras escribirlo no se edita).
- `.github/workflows/e2e-n8n.yml`.
- `.github/workflows/ci.yml`.

### Test de aceptación (escribir primero, tal cual)

En `tests/estaticos/e2e-n8n-workflow.bats`:

**(a)** Reemplazar la línea 65 (`assert s["run"].strip() == "make test-n8n 2>&1 | tee \"$RUNNER_TEMP/e2e-n8n.log\"", s["run"]`) por:

```python
assert s["run"] == "set -o pipefail\nmake test-n8n 2>&1 | tee \"$RUNNER_TEMP/e2e-n8n.log\"\n", repr(s["run"])
```

**(b)** Justo después de la función `py()` (tras la línea 22), agregar:

```bash

# paso_a_archivo <nombre exacto del paso> <archivo>: escribe en <archivo> el `run:` de ese paso del workflow,
# para ejecutarlo de verdad y no solo buscar texto.
paso_a_archivo() {
  run python3 -c '
import sys, yaml
w = yaml.safe_load(open(sys.argv[1]))
xs = [s for j in w["jobs"].values() for s in j["steps"] if s.get("name") == sys.argv[2]]
assert len(xs) == 1, (sys.argv[2], len(xs))
open(sys.argv[3], "w").write(xs[0]["run"])
' "$RAIZ/$WF" "$1" "$2"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}
```

**(c)** Al final del archivo, agregar estos cuatro tests:

```bash
@test "e2e-n8n: el paso del secret, ejecutado, falla sin REGISTRO_READ_TOKEN y pasa con un valor" {
  local f="$BATS_TEST_TMPDIR/secreto.sh"
  paso_a_archivo "Comprobar el secret del registro" "$f"
  # Shell por omisión de un run sin `shell:` en ubuntu-latest: bash -e.
  run env REGISTRO_READ_TOKEN= bash --noprofile --norc -e "$f"
  [ "$status" -ne 0 ] || { echo "con el secret vacío salió 0: $output"; return 1; }
  [[ "$output" == *"::error::falta el secret REGISTRO_READ_TOKEN"* ]] || { echo "$output"; return 1; }
  run env -u REGISTRO_READ_TOKEN bash --noprofile --norc -e "$f"
  [ "$status" -ne 0 ] || { echo "sin la variable salió 0: $output"; return 1; }
  run env REGISTRO_READ_TOKEN=valor-ficticio-de-prueba bash --noprofile --norc -e "$f"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" != *"valor-ficticio-de-prueba"* ]]
}

@test "e2e-n8n: el paso de make falla si make falla aunque tee salga 0 (pipefail explícito en el run)" {
  local f="$BATS_TEST_TMPDIR/make.sh" stub="$BATS_TEST_TMPDIR/stub"
  paso_a_archivo "make test-n8n" "$f"
  mkdir -p "$stub"
  printf '#!/usr/bin/env bash\necho "make falso: $*"\nexit 3\n' >"$stub/make"
  chmod +x "$stub/make"
  # bash -e SIN -o pipefail: el pipefail tiene que venir del propio run, no de `shell: bash`.
  run env PATH="$stub:$PATH" RUNNER_TEMP="$BATS_TEST_TMPDIR" bash --noprofile --norc -e "$f"
  [ "$status" -eq 3 ] || { echo "status=$status: $output"; return 1; }
  grep -q 'make falso: test-n8n' "$BATS_TEST_TMPDIR/e2e-n8n.log"
}

@test "e2e-n8n: el filtro ^b: de cobranza calza exactamente los 3 tests de tests/n8n/82_cobranza_b.bats" {
  run bash -c 'cd "$1" && grep -cE "^@test .b:" tests/n8n/*.bats | grep -v ":0$"' _ "$RAIZ"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$output" = "tests/n8n/82_cobranza_b.bats:3" ] || { echo "$output"; return 1; }
  # correr.sh corre bats sin --recursive: un .bats en un subdirectorio no correría y no se contaría.
  [ -z "$(find "$RAIZ/tests/n8n" -mindepth 2 -name '*.bats')" ]
  # Lo que corre de verdad: bats con el mismo --filter que tests/n8n/correr.sh:29 (cuenta sin ejecutar ni docker).
  run env LANG=C LC_ALL=C bats --count --filter '^b:' "$RAIZ/tests/n8n"
  [ "$status" -eq 0 ] && [ "$output" = 3 ] || { echo "status=$status: $output"; return 1; }
}

@test "CI: el paso de bats excluye tests/n8n con extglob, sin ls | grep (actionlint y shellcheck limpios)" {
  run python3 -c '
import sys, yaml
j = yaml.safe_load(open(sys.argv[1]))["jobs"]["pruebas"]
xs = [s for s in j["steps"] if (s.get("run") or "").startswith("bats ")]
assert len(xs) == 1, len(xs)
s = xs[0]
assert s["run"].strip() == "bats --recursive tests/!(n8n)", s["run"]
assert s.get("shell") == "bash -O extglob -eo pipefail {0}", s.get("shell")
' "$RAIZ/.github/workflows/ci.yml"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run bash -O extglob -c 'cd "$1" && printf "%s\n" tests/!(n8n)' _ "$RAIZ"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" != *"tests/n8n"* ]] || { echo "$output"; return 1; }
  [[ "$output" == *"tests/estaticos"* ]] || { echo "$output"; return 1; }
}
```

Total del archivo tras la tarea: 13 tests (9 previos + 4).

### Rojo

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 1 --rojo 'env LANG=C LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats'
```

Salida esperada: `1..13`; `not ok` en «un solo paso corre make test-n8n…» (falta `set -o pipefail` en el `run`),
en «el paso de make falla si make falla…» (`status=0`) y en «CI: el paso de bats excluye tests/n8n con extglob…».
Los tests del secret y del conteo `^b:` pasan ya (caracterizan conducta que hoy es correcta y la fijan).
`verificar.sh` sale 0.

### Implementación

`.github/workflows/e2e-n8n.yml`, paso `make test-n8n` (líneas 68-78): reemplazar la línea 78 por

```yaml
        # set -o pipefail explícito: sin él, el `| tee` devolvería 0 aunque make falle.
        run: |
          set -o pipefail
          make test-n8n 2>&1 | tee "$RUNNER_TEMP/e2e-n8n.log"
```

(el comentario va encima de `run:`; `shell: bash` se queda). Nada más en ese archivo.

`.github/workflows/ci.yml`, paso de bats (líneas 43-48): dejar `name` y `env` como están y reemplazar la línea 48 por

```yaml
        # extglob: tests/!(n8n) es todo tests/ menos tests/n8n, sin `ls | grep` (SC2010/SC2046 en actionlint).
        shell: bash -O extglob -eo pipefail {0}
        run: bats --recursive tests/!(n8n)
```

### Verde

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 1 'env LANG=C LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 1 "env LANG=C LC_ALL=C bats --filter '^CI' tests/estaticos/makefile.bats"
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 1 'out=$(actionlint .github/workflows/e2e-n8n.yml .github/workflows/ci.yml 2>&1); rc=$?; printf "%s\n" "$out"; test $rc -eq 0 && test -z "$out"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 1 'yamllint -c .yamllint .github/workflows/e2e-n8n.yml .github/workflows/ci.yml'
```

Salidas esperadas: `1..13` con 13 `ok`, exit 0; `1..1 ok 1 CI…`, exit 0; actionlint sin salida y exit 0; yamllint
exit 0.

### Commit

```bash
git -c core.fsmonitor=false commit --only -m "CI: el e2e de n8n declara pipefail y los tests ejecutan el paso del secret y el de make; ci.yml queda limpio para actionlint" -- tests/estaticos/e2e-n8n-workflow.bats .github/workflows/e2e-n8n.yml .github/workflows/ci.yml
```

Mensaje en español, sin atribución a IA ni `Co-Authored-By`. Nunca `core.hooksPath=/dev/null` ni `--no-verify`
(el `pre-commit` de `.githooks` corre gitleaks: si falla, `bloqueo.md`).

### Criterios de aceptación

- Los 13 tests en verde; actionlint vacío y exit 0 sobre los dos workflows; yamllint exit 0.
- El diff de la rama contra cc7dc859 toca exactamente los tres archivos de arriba (lo comprueba `final`).

## Tarea 2: el job del token solo a mano y en push a main, bajo `e2e-n8n`, con acciones fijadas por SHA

Parte de la cabeza de la Tarea 1 (13 tests en verde). Viene del plan `e2e-n8n-secreto-protegido` (3-dic, Brain), que
este carril absorbe por la crítica de Codex (objeciones 1, 2 y 6). Archivos (solo estos dos):
`tests/estaticos/e2e-n8n-workflow.bats` (primero) y `.github/workflows/e2e-n8n.yml`.

Diagnóstico (líneas según 94a0a54 = cc7dc859; la Tarea 1 suma 3 líneas en el paso `make test-n8n`):
1. `e2e-n8n.yml:19-22`: corre en `pull_request` a `main` con la definición **de la rama del PR**; `:47` y `:59` leen
   `secrets.REGISTRO_READ_TOKEN`. Quien empuje una rama puede editar el workflow en su PR y usar el token.
   `persist-credentials: false` (`:41`, `:61`) no lo impide.
2. Sin revisores (422 en plan gratis), el environment `e2e-n8n` protege por rama (`develop`, `main`). Lo que cierra el
   vector es no tener el disparador de PR: con `push` a `main` corre el workflow ya fusionado y `workflow_dispatch`
   solo elige ramas que la política limita.
3. `e2e-n8n.yml:77`: sin `pull_request`, la rama del borrador en `BATS_FILTRO` sobra: queda `${{ inputs.bats_filtro }}`.
4. `e2e-n8n.yml:38,55` (`actions/checkout@v7`) y `:84` (`actions/upload-artifact@v7`): tags mutables en un job con
   secret. Resueltos por el arquitecto el 4-dic con `gh api repos/actions/<acción>/git/ref/tags/<tag>` (tipo
   `commit`): `checkout` `v7` = `v7.0.1` = `3d3c42e5aac5ba805825da76410c181273ba90b1`; `upload-artifact` `v7` =
   `v7.0.2` = `cf430e030ddbb5b0abf93d22962f4752f3646cd9`. El constructor no tiene red: no los vuelve a resolver.
5. El registro pasó a la org: `e2e-n8n.yml:50,57` y el bats (`:84`, `:104`) dicen `buguenocesar92/hefesto-registro`;
   pasan a `Hefesto-spa/hefesto-registro` (GitHub redirige, pero el workflow no debe depender de eso).

### Test de aceptación (escribir primero, tal cual)

En `tests/estaticos/e2e-n8n-workflow.bats`:

1. Comentario de cabecera, línea 3: `# Solo en PR a main y a mano: …` → `# Solo a mano (develop o main) y en push a main, nunca en PR (usa el token del registro): gasta minutos de Actions.`
2. El test `"e2e-n8n: se dispara solo a mano y en PR a main (ni push ni PR a develop)"` pasa a llamarse
   `"e2e-n8n: se dispara a mano y en push a main, nunca en push a develop ni en un PR"` y sus dos primeras aserciones
   (`assert set(on) == {"workflow_dispatch", "pull_request"}, …` y `assert on["pull_request"] == {…}, …`) se
   reemplazan por:

```python
assert set(on) == {"workflow_dispatch", "push"}, sorted(map(str, on))
assert on["push"] == {"branches": ["main"]}, on["push"]
```

3. En el test del paso `make test-n8n`, la aserción de `BATS_FILTRO` pasa a:

```python
assert e.get("BATS_FILTRO") == "${{ inputs.bats_filtro }}", e
```

4. `assert s["uses"] == "actions/checkout@v7", s["uses"]` pasa a
   `assert s["uses"] == "actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1", s["uses"]`.
5. `assert u["uses"] == "actions/upload-artifact@v7", u["uses"]` pasa a
   `assert u["uses"] == "actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9", u["uses"]`.
6. Todo literal `buguenocesar92/hefesto-registro` del archivo pasa a `Hefesto-spa/hefesto-registro`.
7. Al final del archivo, agregar:

```bash
@test "aislamiento: todo job que lee REGISTRO_READ_TOKEN declara environment e2e-n8n y su workflow solo corre a mano o en push a main" {
  run python3 -c '
import glob, os, sys, yaml
malos, vistos = [], 0
def ref(x):
    return "secrets.REGISTRO_READ_TOKEN" in yaml.safe_dump(x, width=10**9)
for f in sorted(glob.glob(os.path.join(sys.argv[1], ".github/workflows/*.y*ml"))):
    w = yaml.safe_load(open(f))
    on = w.get("on", w.get(True))
    ev = {on} if isinstance(on, str) else set(on or [])
    nom = os.path.basename(f)
    if "buguenocesar92" in open(f).read():
        malos.append(nom + ": queda la cuenta vieja buguenocesar92")
    if ref(w.get("env") or {}):
        malos.append(nom + ": env a nivel de workflow lee el token")
    for nombre, job in (w.get("jobs") or {}).items():
        if not ref(job):
            continue
        vistos += 1
        env = job.get("environment")
        env = env.get("name") if isinstance(env, dict) else env
        otros = ev - {"workflow_dispatch", "push"}
        if otros:
            malos.append(nom + ":" + nombre + ": trigger no permitido " + str(sorted(map(str, otros))))
        if "push" in ev:
            pu = on.get("push") if isinstance(on, dict) else None
            if pu != {"branches": ["main"]}:
                malos.append(nom + ":" + nombre + ": push fuera de main " + repr(pu))
        if env != "e2e-n8n":
            malos.append(nom + ":" + nombre + ": environment " + repr(env))
assert vistos >= 1, "ningún job lee REGISTRO_READ_TOKEN: el test no probaría nada"
assert not malos, malos
' "$RAIZ"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "e2e-n8n: toda acción está fijada por SHA completo con su versión en comentario" {
  py '
import re
usos = [s["uses"] for s in steps if "uses" in s]
assert len(usos) == 3, usos
for u in usos:
    assert re.fullmatch(r"[a-z0-9-]+/[a-z0-9-]+@[0-9a-f]{40}", u), u
assert sorted(set(usos)) == ["actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1", "actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9"], usos
txt = open(sys.argv[1]).read()
assert txt.count("uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1\n") == 2, "falta el comentario # v7.0.1"
assert txt.count("uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2\n") == 1, "falta el comentario # v7.0.2"
'
}
```

Total: 15 tests (13 de la Tarea 1 + 2). `aislamiento:` recorre **todos** los workflows de `.github/workflows/`: si
mañana otro workflow lee el token desde un PR, o vuelve la cuenta vieja, falla.

### Rojo (contra el yml de la Tarea 1)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 2 --rojo 'env LANG=C LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 2 --rojo 'env LANG=C LC_ALL=C bats --filter "^aislamiento:" tests/estaticos/e2e-n8n-workflow.bats'
```

Salida esperada: el primero `1..15` con `not ok` en disparadores, paso de make (`BATS_FILTRO`), checkouts y registro,
artefacto, `aislamiento:` y SHA. El segundo: `not ok` con `trigger no permitido ['pull_request']`, `environment None`
y `queda la cuenta vieja`. `verificar.sh` sale 0 en los dos.

### Implementación: `.github/workflows/e2e-n8n.yml`

Cabecera y disparadores (reemplazan las líneas 3-22):

```yaml
# make test-n8n (n8n real + Postgres del registro + stubs) con el docker del runner. Usa el token de solo lectura
# de hefesto-registro, así que NUNCA corre en pull_request ni pull_request_target (un PR puede editar este archivo y
# usar el secret): solo a mano (develop o main) y en push a main (release), bajo el environment e2e-n8n, que entrega
# REGISTRO_READ_TOKEN solo a develop y main. No corre en cada merge a develop: gasta minutos de Actions.
on:
  workflow_dispatch:
    inputs:
      bats_filtro:
        description: "Regex de nombres de test (BATS_FILTRO); vacío = todos. Cobranza: ^b:"
        type: string
        required: false
        default: ""
      registro_ref:
        description: "Rama o tag de hefesto-registro (migraciones del registro)"
        type: string
        required: false
        default: main
  push:
    branches: [main]
```

En el job `e2e`, entre `runs-on: ubuntu-latest` y `timeout-minutes: 60`:

```yaml
    # REGISTRO_READ_TOKEN es secret del environment e2e-n8n (ramas develop y main), no del repositorio.
    environment: e2e-n8n
```

Acciones: las dos `uses: actions/checkout@v7` → `uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`;
`uses: actions/upload-artifact@v7` → `uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2`.
`buguenocesar92/hefesto-registro` → `Hefesto-spa/hefesto-registro` (`:50` y `:57`).

Paso `make test-n8n`: borrar el comentario «Sin input manual: PR en borrador = …» y dejar
`BATS_FILTRO: ${{ inputs.bats_filtro }}`. Comentario sobre «Comprobar el secret del registro»: «en el secret
REGISTRO_READ_TOKEN» → «en el secret REGISTRO_READ_TOKEN del environment e2e-n8n». Nada más cambia (concurrencia,
permisos, pasos, `set -o pipefail` de la Tarea 1, artefacto).

### Verde

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 2 'env LANG=C LC_ALL=C bats tests/estaticos/e2e-n8n-workflow.bats'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 2 'out=$(actionlint .github/workflows/e2e-n8n.yml .github/workflows/ci.yml 2>&1); rc=$?; printf "%s\n" "$out"; test $rc -eq 0 && test -z "$out"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 2 'yamllint -c .yamllint .github/workflows/e2e-n8n.yml'
```

Salidas esperadas: `1..15` todos `ok`; actionlint vacío y exit 0; yamllint exit 0.

### Commit

```bash
git -c core.fsmonitor=false commit --only -m "CI: el e2e de n8n lee el token del registro solo a mano y en push a main, bajo el environment e2e-n8n, nunca en un PR, y fija sus acciones por SHA" -- tests/estaticos/e2e-n8n-workflow.bats .github/workflows/e2e-n8n.yml
```

## Tarea final: alcance, escáneres y evidencia remota

### Local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 final 'test "$(git diff --name-only cc7dc859ca22b2b3f583fe43128a5cf40b4e3939 HEAD | sort | tr "\n" " ")" = ".github/workflows/ci.yml .github/workflows/e2e-n8n.yml tests/estaticos/e2e-n8n-workflow.bats " && test -z "$(git status --short)"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 final 'j=$(red-team-fuzzer --json --base cc7dc859ca22b2b3f583fe43128a5cf40b4e3939 .) || { printf "%s\n" "$j"; exit 1; }; printf "%s\n" "$j"; printf "%s" "$j" | python3 -c "import json,sys; d=json.load(sys.stdin); assert d[\"archivos_analizados\"] > 0, d; assert d[\"altos\"] == 0, d"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 final 'j=$(universal-pattern-detector --with-semgrep --todo --json .) || { printf "%s\n" "$j"; exit 1; }; printf "%s" "$j" | python3 -c "import json,sys; d=json.load(sys.stdin); print(d[\"alcance\"], d[\"archivos_analizados\"], d[\"por_severidad\"]); assert d[\"archivos_analizados\"] > 0, d; assert d[\"por_severidad\"][\"ALTO\"] == 0, d"'
```

Salidas esperadas: exit 0 en los tres. Hoy, como referencia: el fuzzer analiza 3 archivos; el detector con `--todo`
analiza 14 (0 ALTO). Si el detector informa un ALTO en un archivo que esta rama no toca, `bloqueo.md` con el
hallazgo (no se arregla aquí). **Límite declarado (objeción 4):** el detector no analiza `.yml` ni `.bats`; lo corre
igual por la regla general, pero la verificación de seguridad del workflow es el test `aislamiento:` (Tarea 2), que
recorre todos los workflows, más actionlint (incluye shellcheck de cada `run:`).

### Remoto (lo ejecuta el coordinador, nunca el constructor)

Tras la Tarea 2 el job del token ya no corre en ningún PR: el PR de esta rama no dispara E2E.

1. Push solo de la rama: `GIT_SSH_COMMAND='ssh -o ServerAliveInterval=15' git push -u origin feature/e2e-cobranza-r2`
   (nunca `--force`, `SKIP_PREPUSH` ni `--no-verify`) y PR a `develop`
   (`gh pr create -R Hefesto-spa/hefesto-bundle --base develop --head feature/e2e-cobranza-r2`). `N` = su número.
2. Checks del PR en verde con el único job obligatorio de un PR a `develop` y, cuando el CI terminó, ningún run de
   E2E sobre el SHA:

```bash
bash /home/cesar/ai-worktrees/_planes-respaldo/verde-pr3.sh e2e-cobranza-r2 final hefesto-bundle N "Pruebas y lint (sin servicios externos)"
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 final 'R=Hefesto-spa/hefesto-bundle; SHA=$(git rev-parse HEAD); n=$(gh run list -R $R --workflow e2e-n8n.yml --commit "$SHA" --json databaseId -q "length") || exit 1; echo "runs E2E en $SHA: $n"; test "$n" = 0'
```

(`verde-pr3.sh` antepone `Hefesto-spa/` al nombre corto del repo desde el 4-dic.) Si algo falla, `bloqueo.md` con
la salida; nunca reintentar a ciegas.

3. Prerrequisitos de Brain/César, por nombre (nunca valores). Hoy (4-dic) el environment y su secret existen y no hay
   secret de repositorio con ese nombre. Si falla, pendiente declarado; no bloquea el PR (sin disparador de PR no hay
   exposición):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh e2e-cobranza-r2 final 'R=Hefesto-spa/hefesto-bundle; test "$(gh api repos/$R/environments/e2e-n8n -q ".deployment_branch_policy.custom_branch_policies")" = true && test "$(gh api repos/$R/environments/e2e-n8n/deployment-branch-policies -q "[.branch_policies[].name] | sort | join(\" \")")" = "develop main" && gh api repos/$R/environments/e2e-n8n/secrets -q ".secrets[].name" | command grep -qx REGISTRO_READ_TOKEN && ! gh api repos/$R/actions/secrets -q ".secrets[].name" | command grep -qx REGISTRO_READ_TOKEN'
```

### Evidencia E2E real: pendiente declarado (objeción 5)

Ningún E2E real (docker, registro, harness, los 3 tests de cobranza) puede correr antes del merge. En el Xeon docker
está prohibido. En GitHub, tras la Tarea 2, el job corre solo a mano o en push a `main`, y `workflow_dispatch` solo
existe si el archivo está en `main` (hoy no; llega con el próximo release). El APROBADO de este plan cubre la conducta
del workflow probada por los tests, **no** un E2E verde. La evidencia la saca el coordinador cuando `e2e-n8n.yml` esté
en `main`: `gh workflow run e2e-n8n.yml -R Hefesto-spa/hefesto-bundle --ref develop -f bats_filtro='^b:'`, exigiendo
`success`, `headSha` = cabeza de `develop`, evento `workflow_dispatch` y `1..3` en el log; y la suite completa en el
push a `main` del release. Riesgo a vigilar: el token del environment es fine-grained con dueño `buguenocesar92`;
tras el paso del registro a la org Hefesto-spa puede haber perdido acceso (lo mostraría un 404 en «Clonar
hefesto-registro»).

## Objeciones de la crítica (4-dic, Codex)

1. Secreto expuesto a código del PR → resuelto en la Tarea 2 (sin disparador de PR, `environment: e2e-n8n`, test
   `aislamiento:` sobre todos los workflows).
2. Dependencia externa no garantizada → el carril `e2e-n8n-secreto-protegido` queda absorbido aquí: ya no hay
   dependencia.
3. El test del filtro no ejecutaba bats → el test ahora corre `bats --count --filter '^b:'` sobre `tests/n8n` y
   exige `3` (sin docker).
4. Detector ciego a `.yml`/`.bats` → límite declarado en la tarea final; la verificación de seguridad del workflow
   es `aislamiento:` + actionlint.
5. Sin E2E real → pendiente declarado (sección anterior), con la causa y el comando exacto del coordinador.
6. Tags mutables → la Tarea 2 fija `checkout` y `upload-artifact` por SHA completo, resueltos y comprobados el 4-dic.

## Reglas del constructor (Codex)

- TDD: test primero, rojo con `verificar.sh … --rojo`, implementación, verde. Todo comando de verificación pasa por
  `verificar.sh` con el comando literal del plan.
- Commits: `git -c core.fsmonitor=false commit --only -- <rutas>`, en español, sin atribución a IA. Nunca
  `core.hooksPath=/dev/null`, `--no-verify` ni `SKIP_PREPUSH`.
- Solo commits locales en `feature/e2e-cobranza-r2`. **Sin `gh`, `git push`, `git fetch` ni red**: el remoto lo hace
  el coordinador. Nada de merge ni otras ramas; nunca `gh workflow run`, ni crear o editar environments o secrets.
- **Docker prohibido.** Prohibido correr `make test-n8n`, `tests/n8n/correr.sh`, `tests/n8n/harness.sh`, `make test`
  o `make lint` (Xeon sin carga). Prohibido subir `CARGA_MAX_*`.
- Seguridad: prohibido leer `.env*`, valores de secrets o variables `*_PASSWORD`, `*_TOKEN`, `*_KEY`, `*_SECRET` (el
  test usa `REGISTRO_READ_TOKEN` con valores ficticios, eso sí); `gh secret list` solo por nombre. Prohibido
  inspeccionar procesos o contenedores ajenos.
- `verificacion.txt` es de solo anexar (solo lo escribe `verificar.sh`); prohibido editar `.superpowers/`, la skill o
  `~/.local/state`. Si `verificacion.txt` tiene un `### VERIFICAR inicio` sin su `fin`, `bloqueo.md` y PARAR.
- No editar el test de aceptación después de escribirlo; si parece mal, `bloqueo.md`.
- Planes y artefactos (`.superpowers/`) no entran al repo.

## Fuera de alcance

- Crear el environment, su política de ramas o el secret (Brain/César). Revisores requeridos (no disponibles: 422).
- Un job de PR separado para el e2e (sin el registro no hay nada útil; lo estático ya corre en `ci.yml`).
- Fijar por SHA las acciones de `ci.yml` y el checksum de gitleaks (carril `ci-gitleaks-checksum`).
- Correr el E2E en cada merge a `develop` (descartado por costo, dev-8e) o llevar `e2e-n8n.yml` a `main`.
- Crear el filtro `^b:`, cambiar `tests/n8n/*`, `harness.sh`, `correr.sh` o el `Makefile`.
- Correr la suite completa (228 tests).
- Reproducir el fallo real de un secret ausente en GitHub (ya lo muestra el run 46837622196).

PLAN_LISTO
