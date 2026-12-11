# Plan r2: ¿el gate de strix-guard sigue bloqueando una clave AWS real con gitleaks 8.30.1? Y, si sí, fixture al día

Repo `scripts` (personal). Worktree `~/ai-worktrees/scripts-allowlist-portafolio`, rama
`bugfix/claude-allowlist-portafolio-backend`, sobre `4073674` (Tarea 1 del carril `allowlist-portafolio-backend`).
**Zona sensible (gate de secretos): construye Codex; revisa Gemini (o Codex en solo lectura con la excepción del
4-dic). Nunca MiniMax.**

## Datos de cliente: no

Solo claves sintéticas generadas en tiempo de ejecución; ningún dato de clientes ni de Graneros.

## Diagnóstico

- Carril r1: la Tarea 2 quedó bloqueada (`../allowlist-portafolio-backend/bloqueo.md`). En el Xeon, con gitleaks
  **8.30.1**, fallan `preflight (c)`, `(d)`, `(e)`, `(i)` y la no-regresión de `(k)`, todos en `[ "$status" -eq 3 ]`.
  El arquitecto lo midió en un worktree de la base `5d9961e` **sin ninguna allowlist**: (c) e (i) fallan igual. El
  gate informa «0 hallazgo(s)». No lo causa la allowlist nueva.
- Todos usan `clave_aws` (`strix-guard/tests/preflight-allowlist.bats:34`), una clave FIJA `AKIA` + 16 caracteres.
  La cabecera del archivo (`:6-15`) dice que la semántica se midió con gitleaks 8.18.4.
- **Hipótesis (a confirmar, no a suponer):** la regla `aws-access-token` de gitleaks reciente exige los 16
  caracteres en el alfabeto base32 `[A-Z2-7]` (y una entropía mínima), y el fixture tiene un carácter fuera de ese
  alfabeto, así que ya no casa con la regla. Si es así, el gate está bien y el fixture está viejo. Si una clave con
  la forma real tampoco bloquea, el gate tiene un agujero que afecta a todos los repos.
- Decisión del coordinador (dev-8e, 4-dic): primero se prueba con una clave de forma real y alta entropía; el
  fixture solo se cambia si esa clave bloquea.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es un test y un helper de test.

## Tarea 1 — Diagnóstico: una clave AWS aleatoria, con la forma real, tiene que bloquear

Agrega a `strix-guard/tests/preflight-allowlist.bats`, justo después de `clave_aws()` (línea 34), este helper tal
cual:

```bash
# Clave con la FORMA de una AWS real (AKIA + 16 de base32 [A-Z2-7]), aleatoria en cada corrida y nunca real:
# 16 caracteres DISTINTOS sacados de /dev/urandom, así la entropía es siempre alta (log2(16) = 4 en el sufijo).
clave_aws_aleatoria() {
  local s
  s="$(head -c 8192 /dev/urandom | LC_ALL=C tr -dc 'A-Z2-7' | fold -w1 | awk '!v[$0]++' | head -n 16 | tr -d '\n')"
  [ "${#s}" -eq 16 ] || { echo "no se pudieron generar 16 caracteres distintos" >&2; return 1; }
  printf 'AKIA%s' "$s"
}
```

Y al final del archivo, este caso tal cual:

```bash
@test "preflight (l): NO-REGRESION · una clave AWS aleatoria con forma real (base32, alta entropia) bloquea" {
  # Diagnostico del 4-dic: separa "fixture viejo" de "agujero del gate". La clave se genera aqui y no se imprime.
  local d k
  k="$(clave_aws_aleatoria)"
  [[ "$k" =~ ^AKIA[A-Z2-7]{16}$ ]]
  d="$(repo_dev repo-nr-l)"
  mkdir -p "$d/tests/Feature"
  printf 'AWS_ACCESS_KEY_ID = "%s"\n' "$k" > "$d/tests/Feature/AccesoTest.php"
  git -C "$d" add -A; git -C "$d" commit -qm "clave aleatoria de prueba"
  run --separate-stderr "$SCRIPT" repo "$d"
  pre="$INF/.repo-nr-l-secretos-preflight.txt"
  # Diagnostico sin valores (el informe va redactado): bats lo muestra solo si el caso falla.
  echo "diagnostico: status=$status"
  if [ -f "$pre" ]; then
    grep -E '^(FUGA en |preflight |  \[)' "$pre" || echo "diagnostico: informe sin lineas de FUGA ni de preflight"
  else
    echo "diagnostico: sin informe de preflight"
  fi
  # El status 3 tambien sale por errores de copia o de preflight: se exige que el bloqueo sea
  # por la FUGA de esta clave, con la regla aws-access-token, en la ruta sembrada.
  [ "$status" -eq 3 ]
  [ -f "$pre" ]
  ! grep -q '^preflight incompleto' "$pre"
  grep -q '^FUGA en ' "$pre"
  grep -qE '^  \[aws-access-token\] .*tests/Feature/AccesoTest\.php:1$' "$pre"
}
```

Verificación, con `verificar.sh allowlist-portafolio-backend-r2 1 '<comando>'` (sin `--rojo`: es el diagnóstico), sola
y en primer plano:
```
~/bin/carga-segura sg-l -- bash -c 'v=$(gitleaks version) || exit 1; echo "gitleaks $v"; test "$v" = "8.30.1" || exit 1; o=$(bats -f "preflight \(l\)" strix-guard/tests/preflight-allowlist.bats); r=$?; printf "%s\n" "$o"; test $r -eq 0 && printf "%s\n" "$o" | command grep -qE "^ok [0-9]+ preflight \(l\)" && ! printf "%s\n" "$o" | command grep -q "# skip"'
```
Exige gitleaks exactamente 8.30.1 (la versión instalada en el Xeon; con otra, la salida no vale como diagnóstico).

**Bifurcación (obligatoria), leyendo las líneas `# diagnostico:` del bloque en `verificacion.txt`:**
- **Salida 0** (la clave con forma real bloquea por `aws-access-token`): commit del test
  (`git -c core.fsmonitor=false commit --only -m 'test(strix-guard): no-regresion con clave AWS aleatoria de forma real (gitleaks 8.30.1)' -- strix-guard/tests/preflight-allowlist.bats`)
  y sigue a la Tarea 2.
- **Fallo del arnés, NO del gate**: la versión no es 8.30.1, el caso se saltó, el helper no generó la clave, no hay
  informe de preflight, o el informe dice `preflight incompleto`. Escribe `bloqueo.md` con el título
  `FALLO DEL ARNES (no es un agujero del gate)`, la causa y las líneas `# diagnostico:`/`not ok`/`#`. PARA.
- **Posible agujero del gate**: gitleaks 8.30.1 corrió (hay informe y no dice `preflight incompleto`) y aun así no hay
  `FUGA en` con `[aws-access-token]` en `tests/Feature/AccesoTest.php`. Commit del test igual (deja la evidencia),
  escribe `bloqueo.md` con el título `POSIBLE AGUJERO DEL GATE`, el nombre exacto del caso (`preflight (l)`), la
  versión `8.30.1` y las líneas `# diagnostico:`/`not ok`/`#`. PARA. No toques `strix-guard`, `lib/`, las defaults ni
  ninguna allowlist para hacerlo pasar.

Si se llega a escribir `bloqueo.md`, regístralo con `verificar.sh allowlist-portafolio-backend-r2 1 '<comando>'`:
```
bash -c 'b=.superpowers/minimax/allowlist-portafolio-backend-r2/bloqueo.md; command grep -qE "^# (FALLO DEL ARNES|POSIBLE AGUJERO DEL GATE)" "$b" && command grep -qF "preflight (l)" "$b" && command grep -qF "8.30.1" "$b" && ! command grep -qE "AKIA[A-Z0-9]{16}" "$b"'
```

En los dos casos, escribe en `reporte.md` por qué el fixture fijo de `clave_aws` ya no lo detecta gitleaks 8.30.1:
qué regla debía casar, con qué expresión y qué carácter o umbral lo deja fuera. Para eso lee la definición de la
regla (la de gitleaks embebida en el binario no se lee: usa la documentación o el código fuente público de la versión
8.30.1, por ejemplo `config/gitleaks.toml` del tag `v8.30.1` en el repo público de gitleaks, y cita la URL). No
invoques `gitleaks` directo sobre archivos con claves: toda ejecución de gitleaks con una clave va dentro del bats,
a través del script. Regístralo con `verificar.sh allowlist-portafolio-backend-r2 1 '<comando>'`:
```
bash -c 'r=.superpowers/minimax/allowlist-portafolio-backend-r2/reporte.md; command grep -qF "aws-access-token" "$r" && command grep -qF "8.30.1" "$r" && command grep -qF "[A-Z2-7]" "$r" && command grep -qF "https://github.com/gitleaks/gitleaks" "$r" && ! command grep -qE "AKIA[A-Z0-9]{16}" "$r"'
```
(nombra la regla, la versión, la expresión y la fuente, y no copia ninguna clave, tampoco la del fixture fijo).

## Tarea 2 — El fixture de la no-regresión pasa a la clave de forma real (solo si la Tarea 1 dio 0)

Rojo primero, con `verificar.sh allowlist-portafolio-backend-r2 2 --rojo '<comando>'`:
```
~/bin/carga-segura sg-c-rojo -- bats -f 'preflight \(c\)' strix-guard/tests/preflight-allowlist.bats
```
→ falla (el fixture fijo no bloquea).

Código: en `strix-guard/tests/preflight-allowlist.bats`, `clave_aws()` pasa a ser exactamente:
```bash
clave_aws() { clave_aws_aleatoria; }
```
y su comentario explica en una línea que la clave fija dejó de casar con la regla de gitleaks 8.30.1 (con la causa
que encontraste en la Tarea 1). Nada más cambia: ni los casos, ni `repo_con_clave`, ni `strix-guard`, ni `lib/`.

Verificación, con `verificar.sh allowlist-portafolio-backend-r2 2 '<comando>'`, una a la vez:
```
~/bin/carga-segura sg-c -- bash -c 'test "$(gitleaks version)" = "8.30.1" || exit 1; o=$(bats -f "preflight \((c|d|e|i)\)" strix-guard/tests/preflight-allowlist.bats); r=$?; printf "%s\n" "$o"; test $r -eq 0 && printf "%s\n" "$o" | command grep -qx "1\.\.4" && test "$(printf "%s\n" "$o" | command grep -c "^ok ")" -eq 4 && ! printf "%s\n" "$o" | command grep -q "# skip"'
bash -c 'd=$(git diff --name-only 4073674 -- strix-guard) || exit 1; u=$(git ls-files --others --exclude-standard -- strix-guard) || exit 1; test -z "$u" && test "$d" = "strix-guard/tests/preflight-allowlist.bats"'
```
Las dos con salida 0: los 4 casos en `ok` sin ningún salto y con gitleaks 8.30.1; y en `strix-guard/` solo cambió el
archivo de tests, sin archivos sin rastrear (cada `git` con su código de salida comprobado). Commit:
`test(strix-guard): el fixture de no-regresion usa la clave aleatoria de forma real; la fija ya no casaba con gitleaks 8.30.1`.

## Tarea 3 — Re-correr la Tarea 2 del carril original

La allowlist `/home/cesar/Dev/scripts/strix-guard/allowlist/portafolio-backend.toml` ya existe (la creó el r1); no la
toques. Con `verificar.sh allowlist-portafolio-backend-r2 3 '<comando>'`, una a la vez:
```
~/bin/carga-segura sg-k -- bash -c 'o=$(env STRIX_GUARD_ALLOWLIST_DIR_REAL=/home/cesar/Dev/scripts/strix-guard/allowlist bats -f "preflight \(k\)" strix-guard/tests/preflight-allowlist.bats); r=$?; printf "%s\n" "$o"; test $r -eq 0 && printf "%s\n" "$o" | command grep -qE "^ok [0-9]+ preflight \(k\)" && ! printf "%s\n" "$o" | command grep -q "# skip"'
~/bin/carga-segura sg-preflight -- bash -c 't=$(mktemp -d) && trap "rm -rf $t" EXIT && install -m 600 /home/cesar/Dev/scripts/strix-guard/allowlist/portafolio-backend.toml "$t/portafolio-backend.toml" && o=$(env STRIX_GUARD_ALLOWLIST_DIR_REAL="$t" bats strix-guard/tests/preflight-allowlist.bats); r=$?; printf "%s\n" "$o"; test $r -eq 0 && printf "%s\n" "$o" | command grep -qx "1\.\.12" && test "$(printf "%s\n" "$o" | command grep -c "^ok ")" -eq 12 && test "$(printf "%s\n" "$o" | command grep -c "# skip")" -eq 1 && printf "%s\n" "$o" | command grep -qE "^ok [0-9]+ preflight \(j\).*# skip"'
cmp strix-guard/strix-guard /home/cesar/Dev/scripts/strix-guard/strix-guard
```
Las tres con salida 0: (k) sin salto contra el directorio real; el archivo completo (12 casos) contra un directorio
temporal con solo esa allowlist, con un único salto, el de (j); y el script probado igual al instalado. Sin commit
(no cambia nada versionado).

## Verificación final

La registra el arquitecto con `verificar.sh allowlist-portafolio-backend-r2 final '<comando>'`, uno a la vez:
```
bash -c 's=$(git status --porcelain -- strix-guard) || exit 1; test -z "$s"'
test "$(gitleaks version)" = "8.30.1"
~/bin/carga-segura sg-pb-todo -- bash -c 'cd /home/cesar/Dev/personal/portafolio-backend && /home/cesar/Dev/scripts/strix-guard/strix-guard secreto --all .'
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 4073674 .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```

## Prohibiciones del constructor

- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Cada `verificar.sh` va solo y en primer plano: nada de `run_in_background`, de dos a la vez ni de Monitor.
- No toques `strix-guard/strix-guard`, `strix-guard/lib/`, ninguna allowlist (tampoco la de portafolio-backend), los
  hooks, `.githooks/`, `STRIX_GUARD_HOOK_ACTIVADO` ni el pin `strix-guard.sha256`. Si el gate no bloquea, PARA.
- No invoques `gitleaks` directamente sobre archivos con claves; no imprimas claves generadas ni valores de allowlists.
- No leas ni imprimas otras allowlists. Ningún `docker`, `podman`, `nsenter`, `gh`, push, PR ni merge.
- Commit con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español, sin atribución a IA. Prohibido
  `--no-verify`, `-c core.hooksPath=…`, `SKIP=…`, `HUMAN_OVERRIDE`, `CARGA_MAX_*`, `nice`, `ionice`.
- No toques el checkout `~/Dev/scripts` (tiene cambios de otra sesión).
- No tocar la skill, este plan ni `verificacion.txt`. Lo que no se pueda cumplir va a `reporte.md`.

## Crítica del plan

**agy sin sesión, 4-dic.** Excepción de Brain para hoy (Gemini sin sesión, Copilot sin respuesta, DeepSeek 402):
crítica de Codex en solo lectura (`critica-codex.md` de esta carpeta), veredicto literal anexado abajo, objeciones
incorporadas antes de sellar con `ARQ_CRITICA_PLAN=0`:

1. `status=3` también sale por errores de copia o de preflight → incorporada: (l) exige además el informe de
   preflight sin `preflight incompleto`, con `FUGA en` y `[aws-access-token]` en la ruta sembrada.
2. Versión de gitleaks sin fijar → incorporada: `test "$(gitleaks version)" = "8.30.1"` en las Tareas 1 y 2 y en el
   final.
3. La Tarea 2 no rechazaba saltos → incorporada: `1..4`, 4 `ok` y ningún `# skip`.
4. `git diff`/`git status` dentro de `$(…)` ocultaban su fallo y no veían archivos sin rastrear → incorporada: cada
   `git` comprueba su salida y se agrega `git ls-files --others`.
5. `secreto --all .` no es una opción documentada → no se cambia: es intencional. `--all` no resuelve a un commit,
   así que `cmd_secreto` lo trata como rango y lo pasa a `--log-opts` (`strix-guard:1173-1182`): gitleaks recorre
   el historial de TODAS las ramas locales, más que `secreto "" .` (solo el historial de HEAD). Es el alcance que
   quiere el primer push del backend, que tiene 19 ramas locales.
6. Cualquier fallo de bats se leía como agujero → incorporada: la bifurcación separa «fallo del arnés» de «posible
   agujero» con las líneas `# diagnostico:` que imprime el caso.
7. `reporte.md` y `bloqueo.md` sin comprobación → incorporada: verificaciones de contenido mínimo (regla, versión,
   expresión, fuente o título y caso) que además exigen que no haya ninguna clave copiada.

Veredicto literal de la crítica (última línea de `critica-codex.md`):

```
CRITICA: OBJECIONES
```

## Fuera de alcance

- Arreglar `strix-guard` o sus defaults si la Tarea 1 encuentra un agujero: lo escala el coordinador a Brain.
- El push de portafolio-backend (lo hace el arquitecto después).

PLAN_LISTO
