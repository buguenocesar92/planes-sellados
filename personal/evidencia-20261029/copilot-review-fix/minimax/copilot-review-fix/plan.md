# Plan: `copilot-review` con lista blanca, filtro de PII y manifiesto

## Reglas generales

- **Worktree**: `/home/cesar/Dev/worktrees/copilot-review-fix`, rama `fix/copilot-review-lista-blanca` desde `main` (76ee436) de `~/Dev/scripts`. Se crea en la Tarea 0. No se trabaja en `~/Dev/scripts` directamente: esa rama tiene trabajo ajeno sin commitear (`claude-switch`, `strix-guard/*`, `minimax-nocturno`, etc.).
- **Prohibido**: push, merge, `git stash`, `reset --hard`, `--no-verify`.
- **Hooks**: `~/Dev/scripts/.git/hooks` tiene `pre-commit` y `pre-push`, y `AI_GITFLOW_RULES.md` pide ramas `feature/` o `bugfix/`. La rama `fix/...` la fijó el coordinador. Si un hook rechaza el commit por el nombre de la rama, se detiene y se informa. No se evade el hook.
- **Commit por tarea**: `git add -- <rutas> && git commit --only -m "<mensaje>" -- <rutas>`. El `add` previo es necesario porque `--only` falla con rutas sin seguimiento. Mensajes en español, sin atribución a IA.
- **Dónde correr**: todo desde `/home/cesar/Dev/worktrees/copilot-review-fix`. Los tests no usan red, porque `preparar_entorno` ya pone un `gh` falso en `PATH`. No se toca `/usr/local/bin`.
- **Verificación**: `mkdir -p .superpowers/minimax/copilot-review-fix`. Cada comando de verificación termina en `2>&1 | tee -a .superpowers/minimax/copilot-review-fix/verificacion.txt`. Ese directorio no se commitea.
- **Estilo bats**: carga `load copilot-ayudante`, `bats_require_minimum_version 1.5.0`, `setup()` con `preparar_entorno` y `crear_repo`. Se usa `run --separate-stderr` cuando se necesita `$stderr`.

## Diagnóstico

### Qué sale hacia Copilot hoy

Referencias a `/home/cesar/Dev/scripts/copilot-review`, versión del repo.

| Qué sale | Dónde |
|---|---|
| Diff de archivos rastreados contra HEAD, completo por archivo. Incluye borrados (todo el contenido removido) y líneas de contexto | 59, 61, 129-131, 142, 146 |
| **Contenido íntegro de archivos nuevos sin seguimiento**, hasta 200 KB (`MAX_NUEVO_BYTES`, línea 17), como diff `--no-index` | 63, 118-127, 147 |
| Rutas omitidas, listadas por nombre dentro del prompt. Los nombres también son datos que salen | 109-111, 155-160 |
| Lockfiles: solo líneas de nombre/versión | 93-107, 133-140 |
| Prompt: texto fijo, el diff entre marcas con nonce y el formato de respuesta | 168-202 |
| Envío al worker por stdin | 207 |
| Nombre de repo y cuenta | No viajan en el prompt. `cd "$TOP"` (línea 47) fija el cwd, y el worker deriva la entidad de ahí (`copilot-worker` 32-63) y pide el token (línea 79). Las rutas del diff son relativas a la raíz del repo |

### Defecto central

Los archivos nuevos y los rastreados se filtran con una lista negra:

- `es_sensible` (69-79) cubre `.env`, `.sql`, `.csv`, `.xlsx`, `.dump`, `.sqlite`, `.pem`, `storage/` y pocos más.
- `es_generado` (86-91) cubre `vendor`, `node_modules`, `public/build` y `.min.*`.
- Todo lo demás sale. Ejemplos que hoy salen: `datos_vecinos.json`, `notas.txt` con RUT, `respaldo.db`, `listado.ndjson`, `.superpowers/**`, seeders y fixtures con datos reales, y `*.log`.
- `--exclude-standard` (línea 63) solo ayuda si el archivo está en `.gitignore`.
- No hay revisión de contenido (RUT o correo).
- No hay manifiesto de lo enviado.
- No se valida que la cabecera `diff --git a/P b/P` corresponda a la ruta filtrada. Con renombres (`rename from/to`), la detección por defecto de git puede dar cabeceras distintas.

### Hallazgos adicionales

1. **La copia instalada y la del repo divergen.** Ninguna es superconjunto de la otra respecto a `~/Dev/scripts/copilot-review`, pero `/usr/local/bin/copilot-review` sí es superconjunto de `copilot-review.bak-20261029`.
   - `copilot-review.bak-20261029` (23-oct) no tiene `GIT_CONFIG_*` ni `COPILOT_MODEL`.
   - La copia del repo (29-oct 15:07) añade solo la línea 13, `GIT_CONFIG_*` con fsmonitor.
   - La instalada añade la línea 13 y, además, `COPILOT_MODEL="${COPILOT_REVIEW_MODEL:-${COPILOT_MODEL:-gpt-6.1-sol}}"` en las líneas 205-211.
   - `/usr/local/bin/copilot-worker` tampoco es igual al del repo: añade `COPILOT_CONTEXT_DIR` (líneas 86-93).
   - Por eso la Tarea 0 versiona **las copias instaladas** (`copilot-review` y `copilot-worker`), no las del working tree.
2. **Estado de versionado**:
   - Sin seguimiento: `copilot-review`, `copilot-review.bak-20261029`, `copilot-worker`, `tests/copilot-ayudante.bash`, `tests/copilot-review.bats`, `tests/copilot-worker.bats` y `frontier-architect`.
   - Ya existe `tests/copilot-review.bats` con 15 tests, que pasan hoy contra la copia del repo.
   - Los tests de `copilot-review` dependen de `copilot-worker` (vía `COPILOT_WORKER_BIN`) y del ayudante, así que la Tarea 0 también versiona esos tres archivos.
3. **`frontier-architect` queda fuera**: solo lo usa su propio `.bats` (`FRONTIER` en el ayudante), y ese `.bats` no es necesario.
4. **El prompt dice algo que dejará de ser cierto.** La línea 182 afirma que los archivos "sin contenido" son "rutas sensibles o generadas". Con lista blanca, muchos archivos normales (`.json`, `.html`) caerán ahí, y habría rechazos falsos.
5. **El prompt del worker va como argumento `-p`** (`copilot-worker:93`), visible en `ps`. Es un riesgo local distinto, fuera de alcance.
6. **Los criterios "sin seeders/fixtures", `contiene-pii` y "cabeceras idénticas" no existen todavía en la skill.** `_copilot_permitido` en `proveedores.sh:169-183` solo tiene la lista blanca y el redactor. Este plan añade esos criterios a `copilot-review` (más estricto). Conviene portarlos después a la skill, pero eso es otra tarea.
7. **Quién invoca el script**: solo `/home/cesar/Dev/scripts/cve-watcher:134` (`if copilot-review; then`), que depende únicamente del código de salida; permiso en `~/.config-claude/settings.json:235-236`. El caso de `cve-watcher` solo envía `composer.json` (permitido) y `composer.lock` (resumen). Los consumidores leen stdout y el exit code, así que el manifiesto va a **stderr** y a un **log 0600**, sin tocar stdout.

### Diseño (cambio mínimo, en `copilot-review`)

1. **`es_permitido`**: copia de `_copilot_permitido` más `*/.claude/*` como negación extra.
2. **`es_datos_prueba`**: omite rutas con `seeders/`, `seeds/`, `fixtures/`, `__fixtures__/` y archivos `*seeder*.php` o `*fixture*`. No se incluye `factories/`, porque usan faker y son código revisable.
3. **Lockfiles**: se exceptúan de la lista blanca (siguen como resumen de nombre/versión). Sin esa excepción se rompería el test del lockfile y el caso de `cve-watcher`.
4. **Compuerta en `agregar`**, antes de leer contenido, tanto para rastreados como nuevos. Quien no pasa se anota solo con nombre y motivo.
5. **Tras generar `$out`**:
   - **Cabecera**: la primera línea debe ser exactamente `diff --git a/$f b/$f` y debe haber exactamente una línea `^diff --git `. Un `$out` vacío (archivo nuevo vacío) no se envía y no es error. Si no coincide: `(cabecera diff no coincide)`.
   - **PII**: si `$out` contiene RUT (`\b[0-9]{1,2}\.?[0-9]{3}\.?[0-9]{3}-[0-9kK]\b`) o correo, se omite con `(contiene-pii)`. Aplica a rastreados y nuevos: la fuga es igual y la regla única es más simple. Lo omitido solo cuesta que ese archivo no se revise.
   - Se agrega `--no-renames` a `GIT_DIFF`.
6. **Manifiesto**, TSV `ENVIADO\t<bytes>\t<ruta>` y `OMITIDO\t<motivo>\t<ruta>` con `%q`:
   - Se emite a stderr.
   - Se añade a `${COPILOT_REVIEW_LOG:-$HOME/.local/state/copilot-review/envios.log}`: directorio 0700, archivo 0600.
   - Va precedido de `# fecha repo=$TOP`.
   - Se escribe **antes** de llamar al worker (si Copilot falla a mitad, el envío pudo ocurrir).
   - No se escribe en rutas sin envío (`SIN_CAMBIOS`, "demasiado grande").
7. **Texto del prompt**: se reemplaza la línea 182 para que el rechazo solo aplique a archivos omitidos por `ruta sensible` o `contiene-pii`. Las demás omisiones se declaran como revisión parcial.

---

## Tarea 0: versionar el script tal como está instalado

No hay tests nuevos: se verifica que lo versionado pasa los tests existentes.

**Pasos** (el coordinador YA creó el worktree y la rama: OMITE los comandos `cd /home/cesar/Dev/scripts` y `git worktree add`; empieza en `cd /home/cesar/Dev/worktrees/copilot-review-fix`):

```bash
cd /home/cesar/Dev/scripts
git worktree add /home/cesar/Dev/worktrees/copilot-review-fix -b fix/copilot-review-lista-blanca main
cd /home/cesar/Dev/worktrees/copilot-review-fix
mkdir -p .superpowers/minimax/copilot-review-fix tests
git ls-tree --name-only HEAD tests/ | grep -E 'copilot' && echo "YA VERSIONADO: detener e informar" || echo "ok, no versionado en main"
cp -p /usr/local/bin/copilot-review ./copilot-review
cp -p /usr/local/bin/copilot-worker ./copilot-worker
cp -p /home/cesar/Dev/scripts/tests/copilot-ayudante.bash tests/
cp -p /home/cesar/Dev/scripts/tests/copilot-review.bats tests/
cp -p /home/cesar/Dev/scripts/tests/copilot-worker.bats tests/
```

Los `cp` copian los archivos de `/usr/local/bin` y de `~/Dev/scripts/tests` tal cual, sin editarlos.

**Verificación** (rojo no aplica: línea base):

```bash
{ diff copilot-review /usr/local/bin/copilot-review && echo "review IDENTICO a instalado";
  diff copilot-worker /usr/local/bin/copilot-worker && echo "worker IDENTICO a instalado";
  bash -n copilot-review && bash -n copilot-worker && echo "sintaxis ok";
  shellcheck copilot-review copilot-worker || true;
  bats tests/copilot-review.bats tests/copilot-worker.bats; } 2>&1 | tee -a .superpowers/minimax/copilot-review-fix/verificacion.txt
```

Esperado: 15 de `copilot-review` en verde. Si algún test de `copilot-worker.bats` falla por la divergencia con el worker instalado, no se arregla aquí: se anota en `verificacion.txt` y se informa. El worker queda como está.

**Commit**:

```bash
git add -- copilot-review copilot-worker tests/copilot-ayudante.bash tests/copilot-review.bats tests/copilot-worker.bats
git commit --only -m "copilot-review: versionar el script tal como está instalado" -- copilot-review copilot-worker tests/copilot-ayudante.bash tests/copilot-review.bats tests/copilot-worker.bats
```

El mensaje exacto lo fijó el coordinador. Se incluyen worker y tests porque los tests de `copilot-review` los necesitan.

---

## Tarea 1: lista blanca y exclusión de datos de prueba

**Archivos**: `copilot-review`, `tests/copilot-review.bats`, `tests/copilot-ayudante.bash`.

### Cambio en el ayudante

En `preparar_entorno()` añadir, junto a `STUB_LOG`:

```bash
export COPILOT_REVIEW_LOG="$BATS_TEST_TMPDIR/envios.log"
```

Así ningún test escribe en `$HOME`.

### Tests (en `tests/copilot-review.bats`)

Reemplazar el test existente `archivos nuevos sensibles ...` por la versión siguiente. Cambia solo la etiqueta esperada, que sigue siendo `(ruta sensible`, y se mantiene. Añadir estos tests:

```bash
@test "archivo nuevo fuera de lista blanca no sale: solo su nombre" {
  cd "$REPO"
  echo '{"vecino":"CANARIO-JSON-777"}' >datos_vecinos.json
  echo 'notas CANARIO-TXT-888' >notas.txt
  echo 'CANARIO-DB-999' >respaldo.db
  mkdir -p .superpowers/x; echo 'CANARIO-SP-111' >.superpowers/x/plan.md
  echo '<?php // ok-visible' >ok.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'CANARIO-' "$STUB_PROMPT"
  grep -q -- '- datos_vecinos.json (fuera de lista blanca' "$STUB_PROMPT"
  grep -q -- '- notas.txt (fuera de lista blanca' "$STUB_PROMPT"
  grep -q -- '- respaldo.db (fuera de lista blanca' "$STUB_PROMPT"
  grep -q -- '- .superpowers/x/plan.md (fuera de lista blanca' "$STUB_PROMPT"
  grep -q '+<?php // ok-visible' "$STUB_PROMPT"
}

@test "nombres en mayúsculas no esquivan la lista (DUMP.SQL, Datos.JSON)" {
  cd "$REPO"
  echo 'CANARIO-UP-222' >DUMP.SQL
  echo 'CANARIO-UP-333' >Datos.JSON
  echo 'echo "x";' >>app.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'CANARIO-UP' "$STUB_PROMPT"
}

@test "seeders y fixtures nuevos no salen aunque sean .php" {
  cd "$REPO"
  mkdir -p database/seeders tests/fixtures
  echo '<?php // CANARIO-SEED-444' >database/seeders/VecinoSeeder.php
  echo '<?php // CANARIO-FIX-555' >tests/fixtures/vecinos.php
  echo '<?php // CANARIO-FIX-666' >tests/Foo_fixture.php
  echo '<?php // visible' >ok.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'CANARIO-' "$STUB_PROMPT"
  grep -q -- '- database/seeders/VecinoSeeder.php (seeder/fixture' "$STUB_PROMPT"
  grep -q -- '- tests/fixtures/vecinos.php (seeder/fixture' "$STUB_PROMPT"
}

@test "archivo rastreado fuera de lista blanca modificado: solo su nombre" {
  cd "$REPO"
  echo '{"a":1}' >config.json; git add config.json; git commit -q -m cfg
  echo '{"a":"CANARIO-TRK-777"}' >config.json
  echo 'echo "x";' >>app.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'CANARIO-TRK' "$STUB_PROMPT"
  grep -q -- '- config.json (fuera de lista blanca' "$STUB_PROMPT"
}

@test "composer.json sí pasa la lista blanca" {
  cd "$REPO"
  echo '{"name":"x/y"}' >composer.json; git add composer.json; git commit -q -m c
  echo '{"name":"x/z"}' >composer.json
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -q '^+{"name":"x/z"}' "$STUB_PROMPT"
}

@test "el prompt ya no llama sensible a todo archivo omitido" {
  cd "$REPO"; echo 'x' >notas.txt; echo 'echo "x";' >>app.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -q 'revisión parcial' "$STUB_PROMPT"
}
```

### Rojo esperado

- Los tests de `datos_vecinos.json`, mayúsculas, seeders, rastreado y "revisión parcial" fallan (hoy esos contenidos sí salen).
- `composer.json` y el test existente de lockfile ya pasan: son controles de no regresión.

### Cambio exacto en `copilot-review`

**1. Después de `es_generado` (línea 91)** añadir:

```bash
# Lista BLANCA (misma que _copilot_permitido de la skill minimax-con-arquitecto-claude/scripts/proveedores.sh).
# Lo que no calza aquí no sale: solo se nombra. Los nombres de archivo son datos que sí salen.
es_permitido() {
  local r="${1,,}" b
  b="${r##*/}"
  case "/$r" in
    */.superpowers/*|*/.git/*|*/.worktrees/*|*/.claude/*|*/vendor/*|*/node_modules/*|*/storage/*|*/public/build/*) return 1 ;;
  esac
  case "$b" in
    .env|.env.*|*.env|.envrc|*.pem|*.key|*credencial*|*credential*|secrets.*|secretos*|auth.json|id_rsa*|id_ed25519*|*.min.*) return 1 ;;
    dockerfile|caddyfile|makefile|artisan|composer.json|package.json|tsconfig.json|tsconfig.*.json|jsconfig.json \
    |phpunit.xml|phpunit.xml.dist|phpunit.dist.xml|phpstan.neon.dist|.gitignore|.gitattributes|.editorconfig) return 0 ;;
    *.php|*.js|*.mjs|*.cjs|*.ts|*.tsx|*.jsx|*.vue|*.css|*.scss|*.sh|*.bash|*.bats|*.py|*.go|*.rs \
    |*.md|*.yml|*.yaml|*.toml|*.neon|*.service|*.timer) return 0 ;;
  esac
  return 1
}
# Datos de prueba: suelen traer datos reales de vecinos. No salen aunque sean .php.
es_datos_prueba() {
  local r="${1,,}"
  case "/$r" in */seeders/*|*/seeds/*|*/fixtures/*|*/__fixtures__/*) return 0 ;; esac
  case "${r##*/}" in *seeder*.php|*fixture*) return 0 ;; esac
  return 1
}
```

**2. En `agregar`, justo después de la línea 117** (`es_generado`), insertar:

```bash
  if ! es_lock "$f"; then   # los lockfiles solo salen como resumen de nombre/versión
    if es_datos_prueba "$f"; then OMITIDOS+=("$f (seeder/fixture: datos de prueba)"); return 0; fi
    if ! es_permitido "$f"; then OMITIDOS+=("$f (fuera de lista blanca)"); return 0; fi
  fi
```

Efecto lateral aceptado: una entrada de repo anidado (`dir/`) pasa a etiquetarse `fuera de lista blanca`. Ningún test depende de esa etiqueta (verificado con grep).

**3. Reemplazar la línea 182 del prompt** por:

```
Los archivos listados como "contenido no se envía" no se revisan: es una revisión parcial, no la apruebes por lo que no ves. Los omitidos por "ruta sensible" o "contiene-pii" son datos que no deben versionarse: si un secreto, dump o dato personal parece a punto de versionarse, es motivo de RECHAZADO. Los omitidos por "fuera de lista blanca" o "seeder/fixture" son archivos normales que simplemente no se envían.
```

La frase "revisión parcial" debe quedar literal.

### Verificación

```bash
{ bash -n copilot-review && shellcheck copilot-review; bats tests/copilot-review.bats; } 2>&1 | tee -a .superpowers/minimax/copilot-review-fix/verificacion.txt
```

Esperado: todos en verde, 15 previos más 6 nuevos.

### Commit

```bash
git add -- copilot-review tests/copilot-review.bats tests/copilot-ayudante.bash
git commit --only -m "copilot-review: lista blanca de rutas y exclusión de seeders/fixtures en vez de lista negra" -- copilot-review tests/copilot-review.bats tests/copilot-ayudante.bash
```

---

## Tarea 2: PII (`contiene-pii`), cabecera idéntica y sin renombres

**Archivos**: `copilot-review`, `tests/copilot-review.bats`.

### Tests

```bash
@test "archivo nuevo permitido con RUT: solo su nombre (contiene-pii)" {
  cd "$REPO"
  printf '<?php\n$rut = "12.345.678-5"; // CANARIO-RUT\n' >vecino.php
  printf '<?php\n$rut = "98765432-K"; // CANARIO-RUT2\n' >vecino2.php
  echo '<?php // visible' >ok.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'CANARIO-RUT' "$STUB_PROMPT"
  run ! grep -q '12.345.678-5' "$STUB_PROMPT"
  grep -q -- '- vecino.php (contiene-pii' "$STUB_PROMPT"
  grep -q -- '- vecino2.php (contiene-pii' "$STUB_PROMPT"
  grep -q '+<?php // visible' "$STUB_PROMPT"
}

@test "archivo nuevo permitido con correo: solo su nombre (contiene-pii)" {
  cd "$REPO"
  printf '<?php\n// juan.perez@municipio.cl CANARIO-MAIL\n' >contacto.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'CANARIO-MAIL' "$STUB_PROMPT"
  grep -q -- '- contacto.php (contiene-pii' "$STUB_PROMPT"
}

@test "diff rastreado con RUT en una línea: el archivo se omite con contiene-pii" {
  cd "$REPO"
  echo 'echo "x";' >>app.php
  printf '<?php\n$ok = 1;\n' >t.php; git add t.php; git commit -q -m t
  printf '<?php\n$rut = "11.111.111-1"; // CANARIO-TRK-PII\n' >t.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'CANARIO-TRK-PII' "$STUB_PROMPT"
  grep -q -- '- t.php (contiene-pii' "$STUB_PROMPT"
  grep -q '+echo "x";' "$STUB_PROMPT"
}

@test "un archivo borrado con PII tampoco filtra su contenido" {
  cd "$REPO"
  printf '<?php\n// 22.222.222-2 CANARIO-DEL\n' >b.php; git add b.php; git commit -q -m b
  git rm -q --cached b.php; rm b.php
  echo 'echo "x";' >>app.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'CANARIO-DEL' "$STUB_PROMPT"
}

@test "renombre: sin 'rename from/to'; cada ruta sale con su propia cabecera a/P b/P" {
  cd "$REPO"
  git mv app.php renombrado.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q '^rename ' "$STUB_PROMPT"
  grep -q '^diff --git a/renombrado.php b/renombrado.php$' "$STUB_PROMPT"
  grep -q '^diff --git a/app.php b/app.php$' "$STUB_PROMPT"
}

@test "cabecera distinta de a/P b/P: la sección se omite (git simulado)" {
  cat >"$B/git" <<'STUB'
#!/usr/bin/env bash
for a in "$@"; do
  case "$a" in --name-only|--numstat|ls-files|rev-parse|hash-object|-z) exec /usr/bin/git "$@" ;; esac
done
/usr/bin/git "$@" | sed '1s|^diff --git a/\(.*\) b/.*$|diff --git a/\1 b/OTRA-RUTA|'
STUB
  chmod +x "$B/git"
  cd "$REPO"; echo 'echo "CANARIO-HDR";' >>app.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'CANARIO-HDR' "$STUB_PROMPT"
  grep -q -- '- app.php (cabecera diff no coincide' "$STUB_PROMPT"
}

@test "archivo nuevo vacío: no es error y no se anota como omitido por cabecera" {
  cd "$REPO"; : >vacio.php; echo 'echo "x";' >>app.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  run ! grep -q 'vacio.php (cabecera' "$STUB_PROMPT"
}
```

### Rojo esperado

- RUT, correo, rastreado, borrado y cabecera: fallan (hoy el contenido sale).
- Renombre: el estado de partida depende de la config de git, pero con `--no-renames` explícito queda determinista.
- Archivo vacío: pasa de antemano. Es un control de no regresión de la implementación (el `if [[ -s "$out" ]]` evita falso omitido).

### Cambio exacto

**1.** Línea 59, añadir `--no-renames`:

```bash
GIT_DIFF=(git -c core.quotepath=off diff --no-color --no-ext-diff --no-textconv --no-renames)
```

**2.** Helper (junto a las otras `es_*`):

```bash
# RUT chileno o correo: el archivo no sale (Ley 21.719, minimización).
tiene_pii() {
  grep -Eq -e '\b[0-9]{1,2}\.?[0-9]{3}\.?[0-9]{3}-[0-9kK]\b' -e '[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}' -- "$1"
}
```

**3.** En `agregar`, tras el bloque `if/else` que genera `$out` y antes de `if es_lock "$f"` (línea 133), insertar:

```bash
  if ! es_lock "$f" && [[ -s "$out" ]]; then
    if [[ "$(head -n1 "$out")" != "diff --git a/$f b/$f" ]] || (( $(grep -c '^diff --git ' "$out") != 1 )); then
      OMITIDOS+=("$f (cabecera diff no coincide con la ruta)"); return 0
    fi
    if tiene_pii "$out"; then OMITIDOS+=("$f (contiene-pii: RUT o correo)"); return 0; fi
  fi
```

Notas para el implementador:
- Para archivos nuevos, la cabecera de `git diff --no-index -- /dev/null f` es `diff --git a/f b/f`. Si el rojo muestra otra forma, ajustar solo esa comparación y reportarlo.
- Un `$out` vacío (archivo nuevo vacío) no entra al bloque: no envía nada, `HAY_CAMBIOS` ya es 1.
- Falsos positivos conocidos, aceptados: correos en tests o ejemplos (`noreply@x.cl`) omiten ese archivo, que queda nombrado. No se añade lista de dominios exentos (se evita complejidad).

### Verificación

```bash
{ bash -n copilot-review && shellcheck copilot-review; bats tests/copilot-review.bats; } 2>&1 | tee -a .superpowers/minimax/copilot-review-fix/verificacion.txt
```

### Commit

```bash
git commit --only -m "copilot-review: omitir archivos con RUT/correo, exigir cabecera a/P b/P y desactivar renombres" -- copilot-review tests/copilot-review.bats
```

---

## Tarea 3: manifiesto de lo enviado (stderr y log 0600)

**Archivos**: `copilot-review`, `tests/copilot-review.bats`.

### Decisión

El script se usa de dos formas: interactiva (el humano ve stderr) y desde `cve-watcher` (que solo mira el exit code). Por eso hay dos salidas:

- **stderr**: manifiesto breve. No contamina el veredicto de stdout.
- **Log persistente**: `${COPILOT_REVIEW_LOG:-$HOME/.local/state/copilot-review/envios.log}`, directorio 0700 y archivo 0600. Es el registro de responsabilidad proactiva (Ley 21.719), mismo concepto que `copilot-envios.log` de la skill.

### Tests

```bash
@test "manifiesto en stderr: ENVIADO/OMITIDO por archivo; stdout solo el veredicto" {
  cd "$REPO"
  echo 'echo "cambio";' >>app.php
  echo '<?php // nuevo' >nuevo.php
  echo 'x' >notas.txt
  printf '<?php // 12.345.678-5\n' >pii.php
  run --separate-stderr "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$stderr" == *$'ENVIADO\t'*$'\tapp.php'* ]]
  [[ "$stderr" == *$'ENVIADO\t'*$'\tnuevo.php'* ]]
  [[ "$stderr" == *$'OMITIDO\tfuera de lista blanca\tnotas.txt'* ]]
  [[ "$stderr" == *$'OMITIDO\tcontiene-pii'*$'\tpii.php'* ]]
  [[ "$output" != *"ENVIADO"* ]]
}

@test "log de envíos: archivo 0600 en directorio 0700, con cabecera y mismas líneas" {
  cd "$REPO"; echo 'echo "cambio";' >>app.php
  export COPILOT_REVIEW_LOG="$BATS_TEST_TMPDIR/estado/sub/envios.log"
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$(stat -c %a "$COPILOT_REVIEW_LOG")" = "600" ]
  [ "$(stat -c %a "$(dirname "$COPILOT_REVIEW_LOG")")" = "700" ]
  head -n1 "$COPILOT_REVIEW_LOG" | grep -q "^# .* repo=$REPO"
  grep -q $'^ENVIADO\t[0-9]*\tapp.php$' "$COPILOT_REVIEW_LOG"
}

@test "el log se escribe antes de llamar a Copilot (aunque Copilot falle)" {
  cd "$REPO"; echo 'echo "cambio";' >>app.php
  export STUB_COPILOT_RC=1
  run "$REVIEW"
  [ "$status" -eq 3 ]
  grep -q $'^ENVIADO\t[0-9]*\tapp.php$' "$COPILOT_REVIEW_LOG"
}

@test "sin cambios o diff gigante: no hay envío, así que no se escribe log" {
  cd "$REPO"
  run "$REVIEW"; [ "$status" -eq 0 ]
  [ ! -e "$COPILOT_REVIEW_LOG" ]
  for i in $(seq 1 4000); do echo "echo \"linea $i con relleno para pasar el tope de 64KB\";"; done >>app.php
  run "$REVIEW"; [ "$status" -eq 2 ]
  [ ! -e "$COPILOT_REVIEW_LOG" ]
}

@test "lo anotado ENVIADO coincide con lo que realmente viajó" {
  cd "$REPO"; echo 'echo "cambio";' >>app.php; echo 'x' >notas.txt
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -q $'^ENVIADO\t[0-9]*\tapp.php$' "$COPILOT_REVIEW_LOG"
  run ! grep -q $'^ENVIADO.*notas.txt' "$COPILOT_REVIEW_LOG"
  run ! grep -q '^+x$' "$STUB_PROMPT"
}
```

### Rojo esperado

Todos fallan: no hay manifiesto ni log.

### Cambio exacto

**1.** Junto a las variables del inicio (tras línea 18), añadir:

```bash
LOG_ENVIOS="${COPILOT_REVIEW_LOG:-${XDG_STATE_HOME:-$HOME/.local/state}/copilot-review/envios.log}"
```

**2.** Tras `OMITIDOS=()` (línea 110), añadir `ENVIADOS=()`.

**3.** En `agregar`, donde hoy se hace `cat "$out" >>"$tmp/diff"` y también en la rama lockfile, registrar lo enviado. Solo si `$out` no está vacío:

```bash
  [[ -s "$out" ]] && ENVIADOS+=("$(stat -c %s -- "$out")"$'\t'"$f")
```

Para el lock el tamaño aproximado es el de `$out`: aceptable, se documenta como "bytes del diff original". Si se prefiere exactitud, medir el delta de `$tmp/diff` antes y después de cada archivo. Se acepta el tamaño del diff original.

**4.** Función nueva y llamada, justo antes de la sección 3 del prompt (después del chequeo de tamaño, línea 166):

```bash
emitir_manifiesto() {
  local m="$tmp/manifiesto" e o motivo ruta
  : >"$m"
  for e in "${ENVIADOS[@]}"; do
    printf 'ENVIADO\t%s\t%q\n' "${e%%$'\t'*}" "${e#*$'\t'}" >>"$m"
  done
  for o in "${OMITIDOS[@]}"; do
    ruta="${o% (*}"; motivo="${o#"$ruta" (}"; motivo="${motivo%)}"
    printf 'OMITIDO\t%s\t%q\n' "${motivo%%:*}" "$ruta" >>"$m"
  done
  cat "$m" >&2
  ( umask 077
    mkdir -p -m 700 -- "$(dirname "$LOG_ENVIOS")"
    { printf '# %s repo=%s\n' "$(date -Iseconds)" "$TOP"; cat "$m"; } >>"$LOG_ENVIOS" ) \
    || rechazar "no se pudo escribir el registro de envíos $LOG_ENVIOS (no se envía nada)"
}
emitir_manifiesto
```

Notas:
- `${motivo%%:*}` corta `contiene-pii: RUT o correo` a `contiene-pii` y `seeder/fixture: datos de prueba` a `seeder/fixture`. Las otras etiquetas (`fuera de lista blanca`, `ruta sensible`) quedan intactas, y `ruta sensible` deja de incluir el `: secreto o datos`.
- Falla cerrado: si el log no se puede escribir, no se envía nada.
- Si `mkdir -p -m 700` deja el directorio padre del XDG con permisos más amplios, no importa: solo se exige 0700 en el último nivel.
- Con `set -u`, expandir `"${ENVIADOS[@]}"` vacío es válido en bash ≥ 4.4. Si el entorno es anterior, protegerlo con `${ENVIADOS[@]+"${ENVIADOS[@]}"}`.

### Verificación

```bash
{ bash -n copilot-review && shellcheck copilot-review; bats tests/copilot-review.bats tests/copilot-worker.bats; } 2>&1 | tee -a .superpowers/minimax/copilot-review-fix/verificacion.txt
```

Comprobación manual sin red, para ver el manifiesto real:

```bash
COPILOT_REVIEW_LOG="$(mktemp -u)" bats tests/copilot-review.bats -f 'manifiesto' 2>&1 | tee -a .superpowers/minimax/copilot-review-fix/verificacion.txt
```

### Commit

```bash
git commit --only -m "copilot-review: manifiesto de lo enviado a Copilot en stderr y en un registro 0600" -- copilot-review tests/copilot-review.bats
```

---

## Tarea 4: prueba de contrato final (no sale nada fuera de la lista)

**Archivo**: `tests/copilot-review.bats`. Sin cambio de código; es un test de regresión integral.

```bash
@test "contrato: con un repo mixto, solo el código permitido y limpio llega a Copilot" {
  cd "$REPO"
  mkdir -p database/seeders storage/app .superpowers/m tests/fixtures
  echo '<?php // OK-VISIBLE' >lim.php
  echo 'CANARIO-A' >datos_vecinos.json
  echo 'CANARIO-B 11.111.111-1' >notas.txt
  echo 'CANARIO-C' >respaldo.db
  echo 'CANARIO-D' >DUMP.SQL
  echo 'CANARIO-E' >.env.local
  echo '<?php // CANARIO-F' >database/seeders/S.php
  echo 'CANARIO-G' >storage/app/x.txt
  echo 'CANARIO-H' >.superpowers/m/p.md
  echo '<?php // a@b.cl CANARIO-I' >pii.php
  run "$REVIEW"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  grep -q 'OK-VISIBLE' "$STUB_PROMPT"
  run ! grep -q 'CANARIO-' "$STUB_PROMPT"
  run ! grep -q '11.111.111-1' "$STUB_PROMPT"
  run ! grep -q 'a@b.cl' "$STUB_PROMPT"
}
```

**Rojo**: pasaría de entrada con las tareas 1-3 aplicadas. Para confirmar que detecta regresiones, el implementador la ejecuta una vez contra la copia de la Tarea 0 y comprueba que falla:

```bash
COPILOT_BIN_DIR=/usr/local/bin bats tests/copilot-review.bats -f contrato
```

Debe fallar (cuenta como rojo), salvo que ya esté el fix instalado.

**Verificación**: `bats tests/copilot-review.bats 2>&1 | tee -a .superpowers/minimax/copilot-review-fix/verificacion.txt`. Esperado: todo en verde, 15 + 6 + 7 + 5 + 1 = 34 tests.

**Commit**:

```bash
git commit --only -m "copilot-review: prueba de contrato de lo que sale hacia Copilot" -- tests/copilot-review.bats
```

---

## Fuera de alcance

- **Instalar en `/usr/local/bin`** lo hace el coordinador (`diff` previo recomendado; la instalada tiene `COPILOT_REVIEW_MODEL`, que este plan conserva).
- Portar a la skill `proveedores.sh` los criterios nuevos (seeders/fixtures, `contiene-pii`, cabecera idéntica). Ahí solo existen lista blanca y redactor.
- Prompt de Copilot como argumento `-p` visible en `ps` (`copilot-worker:93`).
- Reconciliar la copia de `~/Dev/scripts` (sin `COPILOT_MODEL`) con la instalada. Tras el merge quedará la versión de la rama.
- Versionar `frontier-architect`, `tests/frontier-architect.bats` y `copilot-review.bak-20261029`.
- Tocar `cve-watcher`, `settings.json`, push, PR o merge.
- El trabajo ajeno sin commitear en `~/Dev/scripts` (`claude-switch`, `strix-guard/*`, etc.).
- Redacción de RUT/correo dentro de archivos (en vez de omitirlos). Se decidió omitir, porque redactar en un diff altera hunks y números de línea.


- /home/cesar/Dev/scripts/copilot-review
- /usr/local/bin/copilot-review
- /home/cesar/Dev/scripts/tests/copilot-review.bats
- /home/cesar/Dev/scripts/tests/copilot-ayudante.bash
- /home/cesar/Dev/worktrees/config-claude-copilot/skills/minimax-con-arquitecto-claude/scripts/proveedores.sh

## Tarea 5 (v2): correcciones de la auditoría independiente (Codex)

Las tareas 0-4 ya están commiteadas; NO las rehagas. TDD (tests nuevos en `tests/copilot-review.bats`, rojo primero), un commit por punto con `git commit --only`:

1. **(ALTO) `tiene_pii` deja pasar RUT**: `123456789-5` y `12345678-5` (sin puntos), `RUT12345678-5` / `rut_12345678-5` (prefijo pegado: el `\b` inicial falla), guion largo `12.345.678–5`, espacios alrededor del guion `12.345.678 - 5`. Cambia el `\b` inicial por `(^|[^0-9])` y acepta `[-–]` con espacios opcionales. Un test por formato: el archivo nuevo se omite con `contiene-pii` y su contenido no aparece en `$STUB_PROMPT`.
2. **(MEDIO) Lockfiles sin filtro de PII**: el resumen de lockfile (líneas name/version) también debe pasar `tiene_pii`; si lo contiene, se omite con `contiene-pii`. Test con un `package-lock.json` cuyo `name` contiene un correo.
3. **(MEDIO) Manifiesto inexacto**: `ENVIADO` debe registrar los bytes de lo que REALMENTE se agregó al prompt (mide el tamaño de `$tmp/diff` antes y después de cada archivo) y un `sha256` corto (12 hex) de ese fragmento: formato `ENVIADO\t<bytes>\t<sha12>\t<ruta>`. Ajusta los tests existentes del manifiesto a 4 columnas. Test: para un lockfile, los bytes registrados = bytes del resumen enviado, no del diff original.
4. **(MEDIO) Directorio del log con permisos amplios**: si el directorio del log ya existe, verifica que su dueño es el usuario actual y que no es accesible por grupo/otros (`stat -c '%u %a'`); si es accesible, haz `chmod 700`; si el dueño es otro o el chmod falla, `rechazar` sin enviar nada. El archivo de log debe quedar 0600 aunque ya existiera con otros permisos (`chmod 600` tras escribir). Tests: directorio preexistente 0755 → queda 0700 y log 0600; log preexistente 0644 → queda 0600.
5. **Ataques que no se pudieron probar**, como tests de contrato: ruta con espacio y con salto de línea (no se cuela contenido ni rompe el manifiesto), borrado de un archivo NO permitido (su contenido borrado no sale: solo el nombre), cambio de modo sin cambio de contenido, symlink nuevo, y binario con extensión `.php` (sale como "Binary files differ" o se omite, nunca contenido).

Verificación final: `bats tests/copilot-review.bats tests/copilot-worker.bats 2>&1 | tee -a .superpowers/minimax/copilot-review-fix/verificacion.txt` (0 `not ok`), `bash -n copilot-review`.

## Tarea 6 (v3): revisión 1 del arquitecto + auditoría Opus

Tareas 0-5 ya están commiteadas (hasta e357bee); NO las rehagas. TDD en `tests/copilot-review.bats` (rojo primero, registrado en `verificacion.txt`), un commit por punto con `git commit --only`. RUT/correos ficticios en los tests.

1. **(revisión 1, ítem 1) Log ajeno o symlink.** Tras asegurar el directorio y ANTES de escribir en `$LOG_ENVIOS`:
   ```bash
   if [[ -e "$LOG_ENVIOS" || -L "$LOG_ENVIOS" ]]; then
     [[ ! -L "$LOG_ENVIOS" && -f "$LOG_ENVIOS" ]] || rechazar "registro de envíos no es un archivo regular propio"
     [[ "$(stat -c %u -- "$LOG_ENVIOS")" == "$(id -u)" ]] || rechazar "registro de envíos de otro usuario"
     chmod 600 -- "$LOG_ENVIOS" || rechazar "no se pudo asegurar el registro de envíos"
   fi
   ```
   (usa la función de rechazo que ya existe; status 2). Test: directorio 0700, `envios.log` symlink a `$BATS_TEST_TMPDIR/victima` → status 2, `victima` vacío, sin `$STUB_PROMPT`.
2. **(revisión 1, ítem 2) Lockfile con salto de línea en la ruta.** En la rama lockfile, escapa `\n`/`\r` de la ruta (igual que en OMITIDOS) en `=== LOCKFILE` y `=== FIN LOCKFILE`. Test: lockfile nuevo en directorio con `\n+++ INYECTADO` en el nombre → `run ! grep -q '^+++ INYECTADO' "$STUB_PROMPT"` y cada línea de stderr empieza con `ENVIADO\t` u `OMITIDO\t`.
3. **(ALTO, auditoría) RUT con clave y sin guion.** `tiene_pii` detecta también `(rut|run)[^0-9]{0,12}[0-9]{1,3}\.?[0-9]{3}\.?[0-9]{3}` (insensible a mayúsculas). Tests: `$rut = 181818188;` y `{"rut":15151515,"dv":"5"}` añadidos a `app.php` → no aparecen en el prompt y el archivo se omite con `contiene-pii`. Un número de 9 dígitos sin la palabra rut/run no se marca (documentado en comentario).
4. **(ALTO, auditoría) PII en nombres de archivo.** Toda ruta que vaya al prompt (OMITIDOS, cabeceras de lockfile) o al manifiesto/log se enmascara si `tiene_pii` la marca: el RUT/correo del nombre se reemplaza por `[RUT]`/`[EMAIL]` (función `enmascarar_ruta`). Tests: `vecino-12345678-5.php` y `carta_ana.perez@example.cl.pdf` nuevos → `run ! grep -E '12345678|ana.perez' "$STUB_PROMPT"` y lo mismo sobre stderr y el log.
5. **(MEDIO, auditoría) Bytes NUL.** Si la sección de diff de un archivo (o el resumen de lockfile) contiene un byte NUL, se omite entera con `OMITIDO\tno-texto` (nunca se envía con los NUL borrados: el worker los elimina y el RUT queda en claro). Test: `.php` commiteado de más de 8 KB al que se añade `printf '$r="12.345.678-5";\n' | iconv -t UTF-16LE` → el RUT no aparece en el prompt; el manifiesto marca `no-texto`.
6. **(MEDIO, auditoría) Factories.** Añade `*/factories/*` a `es_datos_prueba`. Test: `database/factories/VecinoFactory.php` con una MARCA → no sale.
7. **(MEDIO) Filtros e includes del repo.** Neutraliza los filtros igual que los detectores: antes de cualquier `git diff`/`ls-files`, lee `git -C "$repo" config -z --get-regexp '^filter\..+\.(clean|smudge|process|required)$'` (SIN `--local`, para que siga include.path/includeIf) y añade cada clave a `GIT_CONFIG_COUNT/KEY_n/VALUE_n` con valor vacío (o `false` para `.required`), sumándolas a la `core.fsmonitor=false` ya exportada; añade también `protocol.allow=never` y exporta `GIT_NO_LAZY_FETCH=1` (verificado por el arquitecto: corta la descarga perezosa en el git 2.43 instalado). Tests con marcador y control positivo (`git diff HEAD` sin protección crea MARCA): filtro `clean` en `.git/config`; mismo filtro vía `include.path`; partial clone (`extensions.partialClone=origin`, `remote.origin.promisor=true`, `remote.origin.url=ssh://ejemplo.invalid/r.git`, `core.sshCommand=<script>`, blob suelto borrado). En los tres, tras `copilot-review`, la MARCA no existe.

Verificación final: `bats tests/copilot-review.bats tests/copilot-worker.bats` (0 `not ok`), `bash -n copilot-review`, `shellcheck copilot-review` sin avisos nuevos; todo en `verificacion.txt`.

## Tarea 7 (v4): documentar que el prompt de `copilot-worker` es visible en `ps` (variante C)

Tareas 0-6 commiteadas (hasta 2067197); NO las rehagas. Solo documentación, sin cambio de comportamiento.

Sonda real del arquitecto (2026-10-29, texto inocuo, cuenta personal, sin repo), `copilot` 1.0.104 vía `gh copilot`:
- stdin canalizado + `-p "<instrucción>"`: la CLI responde `SIN-STDIN`, es decir, **ignora el stdin** cuando hay `-p`.
- `--attachment <archivo .txt>`: `--attachment file type not supported (must be an image or native document)`.
Conclusión: con esta CLI el prompt solo puede ir en argv; no hay arreglo en el script.

Cambio: en la cabecera de comentarios de `copilot-worker`, añade un bloque «Límite conocido» de 4-6 líneas que diga:
el prompt completo va en el argv de `gh copilot` y de `copilot` (visible en `ps` y `/proc/<pid>/cmdline` para cualquier uid local mientras corre); la CLI ignora stdin con `-p` y `--attachment` no acepta texto (sonda 2026-10-29, copilot 1.0.104); mitigación de sistema: montar `/proc` con `hidepid=invisible` (requiere root, fuera de este script); por eso `copilot-review` minimiza y enmascara antes de llamar.

Verificación: `bash -n copilot-worker`; `bats tests/copilot-review.bats tests/copilot-worker.bats </dev/null` (0 `not ok`); en `verificacion.txt`.

Commit: «copilot-worker: documenta que el prompt queda visible en ps (la CLI ignora stdin con -p y no acepta adjuntos de texto)» `-- copilot-worker`.

PLAN_LISTO
