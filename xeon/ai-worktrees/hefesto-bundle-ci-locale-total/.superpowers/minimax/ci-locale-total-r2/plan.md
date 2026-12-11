# Plan `ci-locale-total-r2` (hefesto-bundle): el test de lint exige yamllint y la evidencia final no es vacía

Repo: `/home/cesar/ai-worktrees/hefesto-bundle-ci-locale-total` (rama `revision/ci-locale-total`, HEAD `c914a8f` =
cabeza del PR #10, ya fusionado en `develop` por 9c865bd). Rutas relativas a ese worktree. Base: plan
`ci-locale-total`. Origen: crítica post hoc de Codex y su triage
(`/home/cesar/Dev/reports/personal/hefesto-critica-codex-posthoc-20261203.md`).

**Constructor: sonnet.** Regla transitoria de Brain: el plan usa `gh` y `push`, así que MiniMax no lo construye.

**Actualización 3-dic (orden de César vía Brain): construye MiniMax** (no es zona sensible). Por la regla transitoria, MiniMax no usa docker, `gh`, `push` ni red: esos pasos los ejecuta el coordinador, no el constructor. Revisa Codex, Gemini o Copilot.

## Precondición y Tarea 0 (rama propia)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total-r2 0 'test "$(git rev-parse HEAD)" = c914a8fc3f0ce8458638534989bfb629ca0e5150 && test -z "$(git status --short)" && ! git ls-remote --exit-code --heads origin bugfix/ci-locale-r2 >/dev/null'
git switch -c bugfix/ci-locale-r2
```

Salida esperada: exit 0 (HEAD exacto, árbol limpio, la rama remota `bugfix/ci-locale-r2` no existe). Si falla,
`bloqueo.md` con la salida y PARAR. `revision/ci-locale-total` no se toca ni se publica.

## Diagnóstico (verificado en c914a8f)

1. `tests/estaticos/makefile.bats:11-14`: el test «make lint pasa (shellcheck y yamllint)» solo corre `make lint`, y
   `Makefile:39-43` omite yamllint con un aviso si no está instalado (`aviso: yamllint no está instalado, se omite`):
   el test pasa sin yamllint. En este host yamllint está solo en `/home/cesar/.local/bin`; con
   `PATH=/usr/bin:/bin` no existe, lo que permite probar que el test nuevo falla sin él (comprobado en una copia).
   `yamllint -c .yamllint planes plantilla packs` desde la raíz sale 0 hoy.
2. `tests/estaticos/makefile.bats:55-74`: el test «CI: lint corre en C.UTF-8 y bats en C (…)» solo inspecciona el
   YAML de `.github/workflows/ci.yml:43-58`; no reproduce el `unknown test name`. Se renombra como test de
   configuración (reproducir el fallo UTF-8 queda fuera de alcance).
3. Cierre anterior (`.superpowers/minimax/ci-locale-total/plan.md`, Cierre 3) usó `verde-pr.sh`, cuyo literal puede
   pasar si el segundo `gh` falla. Se usa `verde-pr3.sh` (falla cerrado si la consulta vuelve vacía y exige cada job
   por nombre).
4. Evidencia vacía del detector: `universal-pattern-detector` solo analiza `.php .ts .js .jsx .tsx .py .go .rs`
   (`EXTENSIONES_SOPORTADAS`, línea 1586 de `/usr/local/bin/universal-pattern-detector`). El diff
   `08045b9..HEAD` (`ci.yml`, tres `.sh`, un `.bats`) no tiene ninguno: corrido hoy con
   `--base 08045b9541e7feec88d0e5414c11d5766d93eddb` informa «0 archivos analizados» y sale 0, **y lo seguirá haciendo
   con cualquier base** porque esta rama no toca extensiones soportadas. Exigir `> 0` con `--base` haría el cierre
   imposible por diseño de la herramienta. Por eso el cierre hace tres cosas: (a) `--base 08045b9…` y exige que
   `archivos_analizados` sea igual al número de archivos del diff con extensión soportada (hoy 0: la evidencia dice
   explícitamente que no hubo nada que analizar, en vez de pasar por verde); (b) `--todo --with-semgrep` y exige
   `> 0` (hoy 14, 0 ALTO); (c) `red-team-fuzzer --base 08045b9…`, que sí analiza el diff (hoy 5 archivos), y exige
   `> 0` y 0 altos.
5. Jobs reales del repo (`.github/workflows/ci.yml:13` y `gh pr checks 13 --json name`): en un PR a `develop` solo
   corre `Pruebas y lint (sin servicios externos)`; `E2E de n8n (docker del runner)` solo corre en PR a `main`.
6. Ningún otro archivo referencia el nombre viejo del test de locale (`--filter '^CI'` del plan `e2e-cobranza-r2`
   calza el nombre nuevo).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos tests bats (uno nuevo, uno renombrado); no hay
  comportamiento que encapsular.

## Datos de cliente: no

Solo tests estáticos del repo y su CI; ningún dato de tenants ni credencial.

## Tarea 1: test de yamllint directo y test de locale renombrado

Archivo (solo este): `tests/estaticos/makefile.bats`.

### Rojo (antes de editar)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total-r2 1 --rojo 'test "$(env LANG=C LC_ALL=C bats --filter "^(yamllint:|CI config:)" tests/estaticos/makefile.bats | command grep -c "^ok ")" = 2'
```

Salida esperada: el comando falla (hoy ningún test calza el filtro: 0 `ok`); `verificar.sh` sale 0.

### Test de aceptación (escribir tal cual)

1. Reemplazar las líneas 11-14 por:

```bash
@test "make lint pasa (shellcheck, node --check, gitleaks y clave age; yamllint lo exige el test yamllint:)" {
  run make -s -C "$RAIZ" lint
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "yamllint: está instalado y pasa con .yamllint sobre planes, plantilla y packs" {
  # make lint omite yamllint en silencio si no está: este test no.
  command -v yamllint >/dev/null || { echo "falta yamllint en el PATH: make lint lo omitiría"; return 1; }
  run bash -c 'cd "$1" && yamllint -c .yamllint planes plantilla packs' _ "$RAIZ"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}
```

2. Cambiar solo el nombre del test de la línea 55 (el cuerpo, líneas 56-73, no se toca):

```bash
@test "CI config: el workflow declara LANG/LC_ALL=C.UTF-8 en el paso de lint y C en el de bats (solo configuración, no reproduce el fallo de bats)" {
```

No hay implementación aparte: el cambio es de tests.

### Verde

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total-r2 1 'test "$(env LANG=C LC_ALL=C bats --filter "^(yamllint:|CI config:)" tests/estaticos/makefile.bats | command grep -c "^ok ")" = 2'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total-r2 1 'out=$(env PATH=/usr/bin:/bin LANG=C LC_ALL=C bats --filter "^yamllint:" tests/estaticos/makefile.bats); rc=$?; printf "%s\n" "$out"; test $rc -ne 0 && printf "%s" "$out" | command grep -q "falta yamllint"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total-r2 1 'env LANG=C LC_ALL=C bats tests/estaticos/makefile.bats'
```

Salidas esperadas: exit 0 (2 `ok`); exit 0 (sin yamllint en el PATH el test nuevo sale `not ok` con «falta
yamllint»); `1..11` con 11 `ok`, exit 0 (este archivo corre `make lint`, `make validar` y `make render`: es estático,
sin docker, y ya lo corría el plan anterior).

### Commit

```bash
git -c core.fsmonitor=false commit --only -m "tests: yamllint se exige y se corre directo (make lint lo omitía sin avisar) y el test de locale se nombra como de configuración" -- tests/estaticos/makefile.bats
```

En español, sin atribución a IA. Nunca `core.hooksPath=/dev/null` ni `--no-verify`.

### Criterios de aceptación

- 11 tests en verde; el test `yamllint:` falla sin yamllint en el PATH.
- El diff `c914a8f..HEAD` toca solo `tests/estaticos/makefile.bats` (lo comprueba `final`).

## Tarea final

### Local

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total-r2 final 'test "$(git diff --name-only c914a8fc3f0ce8458638534989bfb629ca0e5150 HEAD)" = tests/estaticos/makefile.bats && test -z "$(git status --short)"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total-r2 final 'j=$(red-team-fuzzer --json --base 08045b9541e7feec88d0e5414c11d5766d93eddb .) || { printf "%s\n" "$j"; exit 1; }; printf "%s\n" "$j"; printf "%s" "$j" | python3 -c "import json,sys; d=json.load(sys.stdin); assert d[\"archivos_analizados\"] > 0, d; assert d[\"altos\"] == 0, d"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total-r2 final 'n=$(git diff --name-only 08045b9541e7feec88d0e5414c11d5766d93eddb HEAD | command grep -cE "\.(php|ts|js|jsx|tsx|py|go|rs)$"); j=$(universal-pattern-detector --with-semgrep --json --base 08045b9541e7feec88d0e5414c11d5766d93eddb .) || { printf "%s\n" "$j"; exit 1; }; printf "%s" "$j" | python3 -c "import json,sys; d=json.load(sys.stdin); n=int(sys.argv[1]); print(\"soportados en el diff:\", n, \"analizados:\", d[\"archivos_analizados\"], d[\"por_severidad\"]); assert d[\"archivos_analizados\"] == n, d" "$n"'
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh ci-locale-total-r2 final 'j=$(universal-pattern-detector --with-semgrep --todo --json .) || { printf "%s\n" "$j"; exit 1; }; printf "%s" "$j" | python3 -c "import json,sys; d=json.load(sys.stdin); print(d[\"alcance\"], d[\"archivos_analizados\"], d[\"por_severidad\"]); assert d[\"archivos_analizados\"] > 0, d; assert d[\"por_severidad\"][\"ALTO\"] == 0, d"'
```

Salidas esperadas: exit 0 en los cuatro. Referencia de hoy: fuzzer 5 archivos y 0 altos; detector con `--base`
«soportados en el diff: 0 analizados: 0»; detector con `--todo` 14 archivos, 0 ALTO. Si el detector informa un ALTO
en un archivo que esta rama no toca, `bloqueo.md` con el hallazgo (no se arregla aquí).

### Remoto (constructor; puede quedar pendiente por facturación de Actions)

1. Push solo de su rama: `GIT_SSH_COMMAND='ssh -o ServerAliveInterval=15' git push -u origin bugfix/ci-locale-r2`
   (nunca `--force`, `SKIP_PREPUSH` ni `--no-verify`).
2. PR a `develop` y su número:

```bash
gh pr create -R buguenocesar92/hefesto-bundle --base develop --head bugfix/ci-locale-r2 --title "tests: yamllint se exige y el test de locale se nombra como de configuración" --body "Seguimiento del PR #10 tras la crítica post hoc: el test de lint exigía yamllint pero make lint lo omitía en silencio; el test de locale solo inspecciona el YAML y ahora lo dice en su nombre."
PR=$(gh pr view bugfix/ci-locale-r2 -R buguenocesar92/hefesto-bundle --json number -q .number); test -n "$PR" && echo "PR=$PR"
```

(sin ninguna atribución a IA en el cuerpo).

3. Evidencia:

```bash
bash /home/cesar/ai-worktrees/_planes-respaldo/verde-pr3.sh ci-locale-total-r2 final hefesto-bundle "$PR" "Pruebas y lint (sin servicios externos)"
```

(el tercer argumento es el nombre corto del repo: el script antepone `buguenocesar92/`; con `VERDE_PR3_ECO=1` muestra
el literal). Si Actions sigue bloqueado por facturación, el final remoto queda **pendiente declarado**: se reporta
con la salida de `gh pr checks`, no se rodea. Nunca `gh pr merge`.

## Reglas del constructor (sonnet)

- TDD: rojo con `verificar.sh … --rojo`, test, verde. Todo comando de verificación por `verificar.sh` con el literal
  del plan.
- Commits: `git -c core.fsmonitor=false commit --only -- <rutas>`, en español, sin atribución a IA. Nunca
  `core.hooksPath=/dev/null`, `--no-verify` ni `SKIP_PREPUSH`.
- Solo su rama `bugfix/ci-locale-r2`: nada de push a `develop`/`main`, merge ni `--force`.
- **Docker prohibido.** Nada de carga en el Xeon: solo los comandos de este plan; prohibido `make test` completo,
  `make test-n8n` y subir `CARGA_MAX_*`.
- Seguridad: prohibido leer `.env*`, secrets o variables `*_PASSWORD`, `*_TOKEN`, `*_KEY`, `*_SECRET`; prohibido
  inspeccionar procesos o contenedores ajenos.
- `verificacion.txt` es de solo anexar (solo `verificar.sh`); prohibido editar `.superpowers/`, la skill o
  `~/.local/state`. Si hay un `### VERIFICAR inicio` sin `fin`, `bloqueo.md` y PARAR.
- No editar el test de aceptación tras escribirlo; si parece mal, `bloqueo.md`.
- Planes y artefactos no entran al repo.

## Fuera de alcance

- **Checksum SHA-256 del tarball de gitleaks en `ci.yml`** (y `curl --fail --proto '=https'`, `gitleaks version`):
  escalado al coordinador, carril aparte `ci-gitleaks-checksum`.
- Fijar `actions/checkout` y `actions/setup-node` de `ci.yml` por SHA.
- Reproducir el `unknown test name` de bats bajo UTF-8 con un fixture.
- Cambiar el `Makefile` para que `make lint` falle sin yamllint (cambiaría el uso local de todos).
- Replicar el CI completo en local (Xeon sin carga): lo cubre el job remoto.

PLAN_LISTO
