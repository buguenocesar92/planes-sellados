# Plan copilot-contexto: solo código rastreado de lista blanca hacia Copilot

## Reglas del entorno (prevalecen sobre cualquier ruta del texto)
- Directorio de trabajo: `/home/cesar/Dev/worktrees/config-claude-copilot` (rama `fix/copilot-contexto-lista-blanca`, base main de `~/.config-claude`). Donde el plan diga `/home/cesar/.config-claude/...`, usa la MISMA ruta relativa dentro de este worktree. NUNCA edites `/home/cesar/.config-claude` directamente.
- Un commit por tarea: `git commit --only -m "<mensaje en español>" -- <rutas>`, sin atribución a IA. No push, merge, stash, reset --hard ni checkout --.
- Evidencia: `.superpowers/minimax/copilot-contexto/verificacion.txt`, todo con `2>&1 | tee -a`.
- Si `shellcheck` no está instalado, anótalo y sigue.

## Resumen

No creé el repo de prueba en el scratchpad porque esta sesión es de solo lectura y no permite crear archivos. Hice dos cosas en su lugar. Pasé una lista de nombres por el mismo filtro de `proveedores.sh:171-176`, en memoria y sin escribir nada. Y revisé los repos municipales reales, también en solo lectura.

**Lo que se filtra hoy:** se copian `datos_vecinos.json`, `notas.txt` (con RUT), `export_ciudadanos.json`, `respaldo.db`, `DUMP.SQL` (el filtro distingue mayúsculas), `datos.txt`, `padron.parquet`, `vecinos.tsv`, `backup.tar.gz`, `storage.zip` y `.superpowers/minimax/x/verificacion.txt`. Solo se bloquean `respaldo.sqlite` y `dump.sql.gz`. En 3 de 4 repos municipales revisados (control-acceso-graneros, SIGDOM, web-graneros) `.superpowers/` no está ignorado, así que todo lo que MiniMax deja en `$WORK` también sale.

**Dos fallos más que no venían en el reporte:**
- Hoy Copilot recibe el `plan.md` de `$WORK`, que MiniMax puede reescribir, y no el plan sellado de `$STATE`. MiniMax puede cambiar el plan que Copilot revisa.
- Copilot casi nunca recibe las revisiones anteriores: el comodín `revision-*.md` se expande sobre el directorio actual y no sobre `$STATE`.

**Decisión de diseño:** solo archivos rastreados (`git ls-files -z`, sin `-o`) que pasen una lista blanca de código y configuración, con un tope de 256 KB por archivo. `.superpowers/` queda fuera. El estado se toma solo de `$STATE`; de `$WORK` solo `verificacion.txt`. Las salidas de ejecución van con RUT y correos redactados, y el diff se filtra con la misma lista blanca. Se registra un manifiesto de cada envío. Copilot no pierde nada para revisar: `diff.patch`, el único cambio que revisa, ya cubre solo archivos rastreados (`claude-arquitecto.sh:1106`).

---

Reglas generales
- Solo se tocan `scripts/proveedores.sh`, el test nuevo `tests/copilot-contexto.bats` y una línea de `SKILL.md` de la skill `minimax-con-arquitecto-claude`. No se toca `copilot-worker` ni `copilot-review`.
- Primero TDD: el test nuevo se escribe y se corre **antes** de cambiar el código, y tiene que fallar (en rojo) con el código actual.
- Ningún test llama a Copilot, a `gh` ni a la red: el worker es un mock.
- No se ejecuta nada en los repos reales. Todo corre en `$BATS_TEST_TMPDIR`.
- Se mantienen el estilo bash del resto del archivo (`local`, `[[ ]]`, rutas entre comillas) y los comentarios en español que explican el porqué.

## Diagnóstico

Qué recibe Copilot:
- `proveedores.sh:219-221`: el texto de `sistema` + `REGLA_SECRETOS` + `prompt`, más el directorio `COPILOT_CONTEXT_DIR`.
- `/usr/local/bin/copilot-worker:88-92`: copia ese directorio completo con `cp -a` a su carpeta privada y desde ahí ejecuta `gh copilot -p` (línea 101), con la cuenta de la entidad (líneas 38-63, más `_copilot_cuenta` en `proveedores.sh:193-209`).
- En resumen: todo lo que haya en `$STATE/copilot-context` sale hacia el tercero.

Problemas en `copilot_context`:
1. `proveedores.sh:180`: usa `git ls-files -co --exclude-standard`, así que copia también los archivos **sin seguimiento** que no están ignorados (volcados locales).
2. `proveedores.sh:174-176`: es una lista negra:
   - distingue mayúsculas (`DUMP.SQL` pasa);
   - no cubre `.db`, `.json`, `.txt`, `.tsv`, `.parquet`, `.zip`, `.tar.gz`, entre otros;
   - y aunque se completara, un `export_ciudadanos.json` **rastreado** igual saldría.
3. `proveedores.sh:172`: no excluye `.superpowers/`. Ahí vive `WORK` (`comun.sh:121`), con `verificacion.txt` y los logs de MiniMax. Varios repos municipales no lo ignoran.
4. `proveedores.sh:183-188`:
   - Copia `$STATE/x` y **después** `$WORK/x` sobre el mismo destino. `plan.md` existe en los dos lados, así que gana la copia de `WORK`, que MiniMax puede escribir. Copilot no ve el plan sellado.
   - `revision-*.md` se expande contra el directorio actual y no contra `$STATE`, así que las revisiones previas casi nunca llegan.
   - `verificacion.txt` y `log.txt` (este último con los correos de los autores) salen sin redactar.
5. No hay tope de tamaño ni registro de lo enviado. Además `proveedores.sh:218` no revisa si `copilot_context` falló.
6. `diff.patch` (`claude-arquitecto.sh:1106`) incluye entero cualquier archivo rastreado de datos que haya cambiado. Copilot lo recibe en `.architect-state/`.
7. Hay otra variante del mismo problema, fuera de alcance: `/home/cesar/Dev/scripts/copilot-review:63,147` envía el contenido de archivos **nuevos sin seguimiento** de hasta 200 KB, y usa la misma lista negra (`copilot-review:69-79`).

## Tarea 1: test bats en rojo

Crear `/home/cesar/.config-claude/skills/minimax-con-arquitecto-claude/tests/copilot-contexto.bats`:

```bash
#!/usr/bin/env bats
# copilot_context / copilot_lectura: lo que sale hacia Copilot (tercero, cuenta de la entidad) es SOLO
# código RASTREADO de una lista blanca, bajo un tope por archivo; .superpowers/ nunca; el plan es el
# sellado de $STATE (no el de $WORK, que MiniMax puede escribir); verificacion/log/revisiones con RUT y
# correos redactados; diff filtrado por la misma lista; y un manifiesto de cada envío (Ley 21.719).
# Ningún test llama a Copilot ni a la red: el worker es un mock.

bats_require_minimum_version 1.5.0

load aislar

setup() {
  aislar_entorno
  unset COPILOT_MAX_BYTES COPILOT_MAX_ESTADO_BYTES COPILOT_CUENTA COPILOT_WORKER_BIN
  export REPO="$BATS_TEST_TMPDIR/repo"
  export STATE="$BATS_TEST_TMPDIR/state/demo"
  export WORK="$REPO/.superpowers/minimax/demo"
  git init -q "$REPO"
  git -C "$REPO" config user.email t@t; git -C "$REPO" config user.name t
  mkdir -p "$REPO/app/Models" "$REPO/tests" "$REPO/resources/views" "$REPO/datos" "$STATE"
  # Código rastreado: debe viajar.
  echo '<?php class Vecino {}' > "$REPO/app/Models/Vecino.php"
  echo '<div>{{ $vecino }}</div>' > "$REPO/resources/views/vecino.blade.php"
  echo '<?php test("x", fn () => true);' > "$REPO/tests/VecinoTest.php"
  echo '@test "x" { true; }' > "$REPO/tests/unit.bats"
  echo '{"name":"muni/demo"}' > "$REPO/composer.json"
  echo 'FROM php:8.4' > "$REPO/Dockerfile"
  printf 'ignorado.log\n' > "$REPO/.gitignore"
  # Rastreado pero fuera de la lista blanca, sobre el tope o enlace: no debe viajar.
  echo '[{"rut":"12.345.678-5","nombre":"Vecina Prueba"}]' > "$REPO/datos/export_ciudadanos.json"
  echo 'RUT 12.345.678-5' > "$REPO/padron.txt"
  echo 'INSERT INTO vecinos VALUES (1);' > "$REPO/DUMP.SQL"
  head -c 300000 /dev/zero | tr '\0' a > "$REPO/app/Grande.php"
  ln -s /etc/passwd "$REPO/app/enlace.php"
  git -C "$REPO" add -A
  git -C "$REPO" commit -qm base
  # Cambios de trabajo; el diff toca código y un archivo de datos rastreado.
  echo '// cambio' >> "$REPO/app/Models/Vecino.php"
  echo '[{"rut":"9.876.543-2"}]' >> "$REPO/datos/export_ciudadanos.json"
  git -C "$REPO" diff --no-ext-diff > "$STATE/diff.patch"
  # Volcados locales SIN seguimiento: nada de esto debe viajar.
  echo '[{"rut":"12.345.678-5"}]' > "$REPO/datos_vecinos.json"
  echo 'SQLite format 3' > "$REPO/respaldo.sqlite"
  echo 'gz' > "$REPO/dump.sql.gz"
  echo 'Vecina RUT 12.345.678-5' > "$REPO/notas.txt"
  echo 'db' > "$REPO/respaldo.db"
  echo '<?php // nuevo sin rastrear' > "$REPO/app/Nuevo.php"
  echo 'log' > "$REPO/ignorado.log"
  # Estado: plan sellado en STATE; WORK (dentro del repo) lo escribe MiniMax.
  mkdir -p "$WORK/x"
  printf '## Tarea 1\nPLAN SELLADO\nPLAN_LISTO\n' > "$STATE/plan.md"
  printf 'PLAN FALSO DE MINIMAX\n' > "$WORK/plan.md"
  printf 'ok 1 vecino 12.345.678-5 vecina@example.cl\n' > "$WORK/verificacion.txt"
  printf 'salida con 12.345.678-5\n' > "$WORK/x/verificacion.txt"
  printf '# Revisión 1\nRUT visto 12.345.678-5\nVEREDICTO: CAMBIOS\n' > "$STATE/revision-1.md"
  # shellcheck source=../scripts/proveedores.sh disable=SC1091
  source "$BATS_TEST_DIRNAME/../scripts/proveedores.sh"
  CTX="$STATE/copilot-context"
}

arbol() { ( cd "$CTX" && find . -type f ! -path './.architect-state/*' | sed 's|^\./||' | LC_ALL=C sort ); }

@test "copilot_context: solo viaja el código rastreado de la lista blanca" {
  run copilot_context
  [ "$status" -eq 0 ]
  [ "$output" = "$CTX" ]
  esperado="$(printf '%s\n' .gitignore Dockerfile app/Models/Vecino.php composer.json \
    resources/views/vecino.blade.php tests/VecinoTest.php tests/unit.bats | LC_ALL=C sort)"
  [ "$(arbol)" = "$esperado" ]
}

@test "copilot_context: volcados sin seguimiento, datos rastreados, enlaces y archivos grandes no salen" {
  copilot_context >/dev/null
  for f in datos_vecinos.json respaldo.sqlite dump.sql.gz notas.txt respaldo.db app/Nuevo.php ignorado.log \
           datos/export_ciudadanos.json padron.txt DUMP.SQL app/Grande.php app/enlace.php .superpowers; do
    [ ! -e "$CTX/$f" ] || { echo "se filtró $f"; return 1; }
  done
  run -1 grep -rlE '12\.345\.678-5|9\.876\.543-2|vecina@example\.cl' "$CTX"
}

@test "copilot_context: el plan es el sellado y la verificación y revisiones van redactadas" {
  copilot_context >/dev/null
  grep -qx 'PLAN SELLADO' "$CTX/.architect-state/plan.md"
  run -1 grep -q 'PLAN FALSO' "$CTX/.architect-state/plan.md"
  grep -qx 'ok 1 vecino \[RUT\] \[EMAIL\]' "$CTX/.architect-state/verificacion.txt"
  grep -qx 'RUT visto \[RUT\]' "$CTX/.architect-state/revision-1.md"
}

@test "copilot_context: el diff para Copilot omite los archivos fuera de la lista blanca" {
  copilot_context >/dev/null
  d="$CTX/.architect-state/diff.patch"
  grep -q '^diff --git a/app/Models/Vecino.php ' "$d"
  grep -q '^+// cambio$' "$d"
  run -1 grep -q '^diff --git a/datos/export_ciudadanos.json' "$d"
  grep -qxF '# Copilot: contenido omitido (fuera de lista blanca): datos/export_ciudadanos.json' "$d"
}

@test "copilot_context: el tope por archivo se respeta y es configurable" {
  copilot_context >/dev/null
  [ ! -e "$CTX/app/Grande.php" ]
  grep -qP '^OMITIDO\tsupera-262144-bytes\tapp/Grande\.php$' "$STATE/copilot-manifiesto.tsv"
  COPILOT_MAX_BYTES=400000 copilot_context >/dev/null
  [ -f "$CTX/app/Grande.php" ]
}

@test "copilot_context: el manifiesto registra exactamente lo enviado y es 0600" {
  copilot_context >/dev/null
  m="$STATE/copilot-manifiesto.tsv"
  enviados="$(awk -F'\t' '$1=="ENVIADO" && $3 !~ /^\.architect-state\// {print $3}' "$m" | LC_ALL=C sort)"
  [ "$enviados" = "$(arbol)" ]
  grep -qP '^OMITIDO\tfuera-de-lista-blanca\tdatos/export_ciudadanos\.json$' "$m"
  grep -qP '^OMITIDO\tno-regular\tapp/enlace\.php$' "$m"
  grep -qP '^OMITIDO\tdiff\tdatos/export_ciudadanos\.json$' "$m"
  grep -qP '^ENVIADO\t[0-9]+\t\.architect-state/plan\.md$' "$m"
  [ "$(stat -c %a "$m")" = 600 ]
  [ -f "$CTX/.architect-state/copilot-manifiesto.tsv" ]
}

@test "copilot_context: un estado sobre el tope falla cerrado" {
  COPILOT_MAX_ESTADO_BYTES=10 run copilot_context
  [ "$status" -ne 0 ]
  [ ! -e "$CTX" ]
}

crear_worker() {
  cat > "$BATS_TEST_TMPDIR/worker" <<EOF
#!/usr/bin/env bash
( cd "\$COPILOT_CONTEXT_DIR" && find . -type f | sed 's|^\./||' | LC_ALL=C sort ) > "$BATS_TEST_TMPDIR/worker.vio"
printf '%s\n' "\$COPILOT_CUENTA" > "$BATS_TEST_TMPDIR/worker.cuenta"
echo 'VEREDICTO: APROBADO'
EOF
  chmod +x "$BATS_TEST_TMPDIR/worker"
  export COPILOT_WORKER_BIN="$BATS_TEST_TMPDIR/worker" COPILOT_CUENTA=buguenocesar92
}

@test "copilot_lectura: el worker recibe solo el contexto saneado y queda registro del envío" {
  crear_worker
  run copilot_lectura "sistema" "prompt"
  [ "$status" -eq 0 ]
  [ "$output" = 'VEREDICTO: APROBADO' ]
  run -1 grep -E 'datos_vecinos|respaldo|dump|notas|export_ciudadanos|padron|DUMP|Grande|\.superpowers' \
    "$BATS_TEST_TMPDIR/worker.vio"
  grep -qx 'app/Models/Vecino.php' "$BATS_TEST_TMPDIR/worker.vio"
  grep -qx '.architect-state/copilot-manifiesto.tsv' "$BATS_TEST_TMPDIR/worker.vio"
  [ "$(cat "$BATS_TEST_TMPDIR/worker.cuenta")" = buguenocesar92 ]
  grep -qE '^# [0-9T:+-]+ cuenta=buguenocesar92 modelo=' "$STATE/copilot-envios.log"
  grep -qP '^ENVIADO\t[0-9]+\tapp/Models/Vecino\.php$' "$STATE/copilot-envios.log"
}

@test "copilot_lectura: si el contexto falla no se llama al worker" {
  crear_worker
  COPILOT_MAX_ESTADO_BYTES=10 run copilot_lectura "sistema" "prompt"
  [ "$status" -ne 0 ]
  [ ! -e "$BATS_TEST_TMPDIR/worker.vio" ]
  [ ! -e "$STATE/copilot-envios.log" ]
}
```

Comprobar que está en rojo: `cd skills/minimax-con-arquitecto-claude && bats tests/copilot-contexto.bats`. Con el código actual tienen que fallar como mínimo los tests 1, 2, 3, 4, 5, 6, 7 y 9; el 8 pasa en parte.

## Tarea 2: lista blanca, redacción, diff filtrado y manifiesto en `scripts/proveedores.sh`

Reemplazar el bloque de las líneas 164-191 (comentario y `copilot_context`) por lo siguiente:

```bash
# Qué puede salir hacia Copilot (servicio de un TERCERO, con la cuenta de la entidad del repo).
# Por qué (revisión 2026-10-29): la versión anterior copiaba `git ls-files -co` (incluía archivos SIN
# SEGUIMIENTO) filtrando con una lista negra sensible a mayúsculas; un volcado local (datos_vecinos.json,
# respaldo.db, DUMP.SQL, notas.txt con RUT) o .superpowers/ salían al tercero. Ley 21.719: minimización.
# Regla: solo RASTREADO + lista BLANCA de código/config + tope por archivo + manifiesto de lo enviado.
_copilot_permitido() {
  local r="${1,,}" b
  b="${r##*/}"
  case "/$r" in
    */.superpowers/*|*/.git/*|*/.worktrees/*|*/vendor/*|*/node_modules/*|*/storage/*|*/public/build/*) return 1 ;;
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

# _copilot_redactar: stdin -> stdout con RUT y correos reemplazados (salidas de ejecución que pueden traer datos).
_copilot_redactar() {
  sed -E -e 's/\b[0-9]{1,2}\.?[0-9]{3}\.?[0-9]{3}-[0-9kK]\b/[RUT]/g' \
         -e 's/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}/[EMAIL]/g'
}

# _copilot_filtrar_diff <origen> <destino>: deja solo las secciones `diff --git` de rutas de la lista blanca;
# las demás se reemplazan por una línea que las nombra. Rutas citadas por git (espacios, no ASCII) no calzan
# con a/<ruta> y se omiten: falla cerrado.
_copilot_filtrar_diff() {
  local origen="$1" destino="$2" permitidos p
  permitidos="$(mktemp "$STATE/.copilot-permitidos.XXXXXX")"
  while IFS= read -r p; do
    if _copilot_permitido "$p"; then printf '%s\n' "$p"; fi
  done < <(sed -n 's|^diff --git a/\([^ ]*\) b/.*$|\1|p' "$origen") > "$permitidos"
  awk -v lista="$permitidos" '
    BEGIN { while ((getline l < lista) > 0) ok[l] = 1 }
    /^diff --git / { p = $3; sub(/^a\//, "", p); dentro = (p in ok)
                     if (!dentro) print "# Copilot: contenido omitido (fuera de lista blanca): " p }
    dentro' "$origen" > "$destino"
  rm -f -- "$permitidos"
}

# copilot_context: arma en $STATE/copilot-context EXACTAMENTE lo que verá Copilot (el worker lo copia
# entero con cp -a) y deja en $STATE/copilot-manifiesto.tsv una línea ENVIADO/OMITIDO por archivo.
# Topes: COPILOT_MAX_BYTES por archivo de código (se omite y se anota) y COPILOT_MAX_ESTADO_BYTES por
# archivo de estado (falla cerrado: nunca se envía un contexto incompleto).
copilot_context() {
  local contexto="$STATE/copilot-context" manifiesto="$STATE/copilot-manifiesto.tsv"
  local max="${COPILOT_MAX_BYTES:-262144}" max_estado="${COPILOT_MAX_ESTADO_BYTES:-2097152}"
  local ruta bytes origen destino nombre
  [[ "$max" =~ ^[0-9]+$ && "$max_estado" =~ ^[0-9]+$ ]] || { echo "copilot: topes inválidos" >&2; return 1; }
  git -C "$REPO" rev-parse --git-dir >/dev/null 2>&1 || { echo "copilot: $REPO no es un repo git" >&2; return 1; }
  rm -rf -- "$contexto"
  mkdir -m 700 -p "$contexto/.architect-state"
  ( umask 077; : > "$manifiesto" )
  # 1. Código: solo RASTREADO (sin -o), de la lista blanca, archivo regular y bajo el tope.
  while IFS= read -r -d '' ruta; do
    if ! _copilot_permitido "$ruta"; then
      printf 'OMITIDO\tfuera-de-lista-blanca\t%q\n' "$ruta" >> "$manifiesto"; continue
    fi
    if [[ ! -f "$REPO/$ruta" || -L "$REPO/$ruta" ]]; then
      printf 'OMITIDO\tno-regular\t%q\n' "$ruta" >> "$manifiesto"; continue
    fi
    bytes="$(stat -c %s -- "$REPO/$ruta")"
    if (( bytes > max )); then
      printf 'OMITIDO\tsupera-%s-bytes\t%q\n' "$max" "$ruta" >> "$manifiesto"; continue
    fi
    mkdir -p "$contexto/$(dirname "$ruta")"
    cp -- "$REPO/$ruta" "$contexto/$ruta"
    printf 'ENVIADO\t%s\t%q\n' "$bytes" "$ruta" >> "$manifiesto"
  done < <(git -C "$REPO" ls-files -z)

  # 2. Estado: lo sellado sale SOLO de $STATE (MiniMax no lo toca); de $WORK solo verificacion.txt.
  #    Diffs filtrados por la lista blanca; salidas de ejecución y revisiones con RUT/correos redactados.
  local -a origenes=("$STATE/plan.md" "$STATE/diff.patch" "$STATE/diff-incremental.patch" "$STATE/log.txt" \
    "$STATE/archivos.txt" "$STATE/cambiados.txt" "$WORK/verificacion.txt")
  origenes+=("$STATE"/revision-*.md)
  for origen in "${origenes[@]}"; do
    [[ -f "$origen" && ! -L "$origen" ]] || continue
    nombre="${origen##*/}"
    destino="$contexto/.architect-state/$nombre"
    bytes="$(stat -c %s -- "$origen")"
    if (( bytes > max_estado )); then
      echo "copilot: $nombre supera $max_estado bytes; no se envía un contexto incompleto" >&2
      rm -rf -- "$contexto"
      return 1
    fi
    case "$nombre" in
      diff.patch|diff-incremental.patch)
        _copilot_filtrar_diff "$origen" "$destino"
        sed -n 's|^# Copilot: contenido omitido (fuera de lista blanca): \(.*\)$|OMITIDO\tdiff\t\1|p' "$destino" >> "$manifiesto" ;;
      verificacion.txt|log.txt|revision-*.md) _copilot_redactar < "$origen" > "$destino" ;;
      *) cp -- "$origen" "$destino" ;;
    esac
    printf 'ENVIADO\t%s\t.architect-state/%q\n' "$(stat -c %s -- "$destino")" "$nombre" >> "$manifiesto"
  done
  cp -- "$manifiesto" "$contexto/.architect-state/copilot-manifiesto.tsv"
  printf '%s\n' "$contexto"
}
```

En `copilot_lectura` (líneas 213-222), cambiar `contexto="$(copilot_context)"` y la llamada al worker por:

```bash
  local modelo="${COPILOT_ARQUITECTO_MODEL:-${COPILOT_REVIEW_MODEL:-gpt-6.1-sol}}"
  contexto="$(copilot_context)" || { echo "copilot: no se pudo preparar el contexto saneado" >&2; return 1; }
  # Registro de envíos al tercero (Ley 21.719: responsabilidad proactiva). Se escribe ANTES de llamar al
  # worker: si Copilot falla a mitad, el envío pudo ocurrir igual.
  ( umask 077
    { printf '# %s cuenta=%s modelo=%s\n' "$(date -Iseconds)" "$cuenta" "$modelo"
      cat -- "$STATE/copilot-manifiesto.tsv"; } >> "$STATE/copilot-envios.log" )
  COPILOT_CONTEXT_DIR="$contexto" COPILOT_CUENTA="$cuenta" COPILOT_MODEL="$modelo" \
    "$worker" "$sistema"$'\n\n'"$REGLA_SECRETOS"$'\n\n'"$prompt"$'\n\n'"El contexto saneado está en el directorio actual. El estado auxiliar está en .architect-state/. Solo viaja código rastreado de una lista blanca; lo omitido está listado en .architect-state/copilot-manifiesto.tsv (no lo pidas ni lo busques). Lee esos archivos y no busques fuera del directorio actual."
```

`copilot_lectura` devuelve 1 (y no 3) cuando falla el contexto. Así `consultar` lo trata como un error visible (`hubo_error`, `proveedores.sh:429-431`) y no como un enfriamiento silencioso de cuota.

Verificación de la tarea 2:
- `bats tests/copilot-contexto.bats`: los 9 tests en verde.
- `shellcheck scripts/proveedores.sh`: sin avisos nuevos.

## Tarea 3: documentación y regresión

- En `SKILL.md`, junto a la fila de `COPILOT_ARQUITECTO_MODEL` (línea ~159), agregar las filas `COPILOT_MAX_BYTES` (`262144`, tope por archivo de código enviado a Copilot) y `COPILOT_MAX_ESTADO_BYTES` (`2097152`, tope por archivo de estado; si se pasa, la consulta a Copilot falla). Agregar también una línea: "A Copilot solo sale código rastreado de una lista blanca; registro en `$STATE/copilot-envios.log`."
- Opcional: en `tests/aislar.bash`, agregar `COPILOT_MAX_BYTES COPILOT_MAX_ESTADO_BYTES COPILOT_CUENTA COPILOT_WORKER_BIN` al `unset`.

Verificación de la tarea 3:
- `cd skills/minimax-con-arquitecto-claude && bats tests/`: toda la suite en verde, incluidos `respaldo.bats` y `claude-arquitecto-patron.bats`.
- `shellcheck scripts/*.sh`.
- Pegar las salidas en `verificacion.txt`.

## Fuera de alcance
- `/home/cesar/Dev/scripts/copilot-review`: tiene la misma fuga (envía archivos nuevos sin seguimiento con lista negra, líneas 63, 69-79 y 147). Conviene una tarea aparte en ese repo que reutilice esta lista blanca. Para los archivos nuevos que no estén en la lista blanca, mandar solo el nombre.
- Redactar RUT o correos dentro de `diff.patch`: rompería la revisión de validadores de RUT y de los datos de prueba. El diff ya va filtrado por la lista blanca.
- Los nombres de archivos rastreados en `archivos.txt` y en el manifiesto salen igual, porque ya son públicos dentro del repo.
- Limitar las herramientas o rutas que Copilot CLI puede leer fuera de su carpeta (`copilot-worker:101` no le pasa restricciones de herramientas).
- Ignorar `.superpowers/` de forma global (`~/.gitignore_global`) o en cada repo. Sería una buena defensa adicional, pero es otra tarea.

## Tarea 4 (v2): correcciones de la auditoría de seguridad independiente

Las tareas 1-3 ya están commiteadas y aprobadas; NO las rehagas. Implementa lo siguiente con TDD (tests nuevos en `tests/copilot-contexto.bats`, rojo primero), un commit por punto:

La ronda 1 fue aprobada por el arquitecto, pero una auditoría independiente encontró fugas. Corrige, con TDD (añade los tests a `tests/copilot-contexto.bats`, rojo primero) y un commit por punto (`git commit --only -m "..." -- <rutas>`, español, sin atribución a IA). NO rebases ni merges: `main` avanzó con otro frente y la integración la hace el coordinador.

1. **(MEDIO) El filtro del diff deja pasar contenido no permitido** (`proveedores.sh`, `_copilot_filtrar_diff`). Solo mira `a/<ruta>` y corta en el primer espacio:
   - renombre `git mv app/export.php vecinos_export.csv` + una línea con RUT → la sección y su `+RUT` llegan a Copilot;
   - ruta con espacio `app/a.php y.csv` cambiada junto a `app/a.php` → su contenido llega.
   Fix: aceptar una sección SOLO si su cabecera es exactamente `diff --git a/P b/P` (mismo P a ambos lados, sin comillas) y P pasa `_copilot_permitido`; todo lo demás (renombres, copias, rutas citadas, ambiguas) se omite y se anota `OMITIDO\tdiff\t<cabecera>` en el manifiesto. Tests: los dos repros anteriores (el RUT no aparece en `$CTX`), más un renombre permitido→permitido que también se omite (lado seguro).
2. **(MEDIO) Código rastreado con datos personales sale tal cual** (`app/datos.php` con RUT y correo en mayúsculas). Fix: (a) excluir rutas `*/seeders/*`, `*/fixtures/*`, `*/factories/*` y `database/data/*` en `_copilot_permitido`; (b) un archivo de la lista blanca cuyo contenido contiene un RUT o un correo (misma regex de `_copilot_redactar`, insensible a mayúsculas) NO se envía y se anota `OMITIDO\tcontiene-pii\t<ruta>`; (c) el `plan.md` sellado también pasa por `_copilot_redactar`. Tests: `app/datos.php` con `12.345.678-5` y con `VECINA@EXAMPLE.CL` → omitido con `contiene-pii`; un seeder → `fuera-de-lista-blanca`; un plan con un RUT → redactado en `.architect-state/plan.md`.
3. **(BAJO) Huecos de la redacción de RUT**: no reemplaza `RUT12345678-5`, `rut_12345678-5`, el guion largo `–`, ni espacios alrededor del guion. Fix: cambia el `\b` inicial por `(^|[^0-9])` (conservando el prefijo en el reemplazo) y acepta `[-–]` con espacios opcionales. Tests de cada caso. (No intentes cubrir `123456785` sin guion ni `"rut":12345678,"dv":"5"`: anótalo en Fuera de alcance de verificacion.txt.)
4. **(BAJO, defensa en profundidad)** En `copilot_context`, además de `-f`/`! -L`, verifica que `realpath -e -- "$REPO/$ruta"` queda dentro de `realpath -e -- "$REPO"`; si no, `OMITIDO\tfuera-del-repo\t<ruta>`. Test: un directorio rastreado reemplazado por un symlink a un directorio externo con un `.php`.

Verificación final con `tee -a` en verificacion.txt: `cd skills/minimax-con-arquitecto-claude/tests && bats *.bats` (todo ok) y los conteos `grep -c '^not ok'` = 0.

5. **(ALTO, auditoría Codex) La regex de RUT de `_copilot_redactar` y la detección `contiene-pii` deben cubrir también**: `123456789-5` y `12345678-5` (sin puntos), `RUT12345678-5` / `rut_12345678-5` (prefijo pegado), guion largo `12.345.678–5`, y espacios alrededor del guion `12.345.678 - 5`. Usa UNA sola definición de la regex (variable o función) para redactar y para detectar. Test con cada formato: redactado en verificacion/revisiones, y archivo omitido `contiene-pii` en el código.

Verificación final: `cd skills/minimax-con-arquitecto-claude/tests && bats *.bats 2>&1 | tee -a ../../../.superpowers/minimax/copilot-contexto/verificacion.txt` (0 `not ok`).

## Tarea 5 (v3): correcciones de la auditoría Opus (todas comprobadas con repo temporal)

Tareas 1-4 ya están commiteadas; NO las rehagas. Archivo: `skills/minimax-con-arquitecto-claude/scripts/proveedores.sh`; tests nuevos en `skills/minimax-con-arquitecto-claude/tests/copilot-contexto.bats` con el estilo existente (rojo primero). Un commit por punto con `git commit --only`. Usa RUT ficticios en los tests (p. ej. `14.141.414-1`, `ana@ejemplo.cl`).

1. **(ALTO) El diff saca PII de archivos permitidos.** Hoy `_copilot_filtrar_diff` deja pasar la sección `a/P b/P` de un P permitido aunque sus líneas añadidas/quitadas traigan un RUT o un correo (el archivo se omite por `contiene-pii`, pero su diff sale íntegro). Regla: una sección cuyo contenido coincide con la definición única de PII (las mismas ERE, `grep -iE` semántica) se reemplaza ENTERA por la línea `# Copilot: contenido omitido (contiene-pii): P` y el manifiesto anota `OMITIDO\tcontiene-pii-diff\tP`. Falla cerrado: no se redacta parcialmente. Tests: (a) un `app/A.php` rastreado al que se añade `"14.141.414-1"` y `ana@ejemplo.cl` → ni el RUT ni el correo aparecen en ningún archivo de `copilot-context/`, y la sección figura como omitida; (b) un cambio sin PII en otro `.php` sigue saliendo completo.
2. **(MEDIO) Nombres de archivo con PII.** `archivos.txt`, `cambiados.txt`, el manifiesto copiado a `.architect-state/copilot-manifiesto.tsv` y las líneas `# Copilot: contenido omitido ...` del diff pasan por `_copilot_redactar` antes de quedar en `copilot-context/`. El manifiesto local `$STATE/copilot-manifiesto.tsv` (no enviado) puede quedar sin redactar. Test: archivo rastreado `app/export_13.131.313-1_juan@ejemplo.cl.csv` (modificado en el rango) → `grep -r '13.131.313-1\|juan@ejemplo.cl' copilot-context/` vacío.
3. **(MEDIO) RUT con clave y sin guion.** Añade a la definición única una tercera ERE `_COPILOT_RE_RUT_CLAVE='(rut|run)[^0-9]{0,12}[0-9]{1,3}\.?[0-9]{3}\.?[0-9]{3}'` (insensible a mayúsculas), usada en la detección `contiene-pii`, en el punto 1 y en `_copilot_redactar` (reemplaza el número por `[RUT]` conservando la clave). Tests: `{"rut":15151515,"dv":"5"}` en un diff y `$rut = 181818188;` en código → no salen. Un número suelto de 9 dígitos SIN la palabra rut/run no se toca (falsos positivos: teléfonos, ids): documéntalo en el comentario de la definición.
4. **(MEDIO) Seeders de Laravel ≤7.** Añade `*/seeds/*|*/seed/*` a las exclusiones de `_copilot_permitido`. Test: `database/seeds/Otro.php` sin PII → `OMITIDO\tfuera-de-lista-blanca`.
5. **(BAJO) Texto no UTF-8/ASCII.** Un archivo permitido que contenga un byte NUL (p. ej. `.md` en UTF-16) se omite con `OMITIDO\tno-texto` antes del grep de PII (comprobación: `LC_ALL=C grep -qaP '\x00'` o equivalente sin `-P` si no está disponible: `tr -d '\000' <f | cmp -s - f`). Test: `docs/notas.md` en UTF-16 (`printf 'Vecina 12.345.678-5' | iconv -t UTF-16`) → no sale.
6. **(BAJO) git del contexto sin neutralizar.** En `copilot_context`, las llamadas `git -C "$REPO" rev-parse ...` y `ls-files -z` van con `GIT_NO_LAZY_FETCH=1 git -C "$REPO" -c core.fsmonitor=false ...`. Test: repo con `core.fsmonitor` = script que crea MARK → tras `copilot_context`, MARK no existe (control positivo: `git status` sin wrapper sí lo crea).

Fuera de alcance de esta tarea: TOCTOU entre comprobación y `cp` (BAJO, inferido; sesión local de un usuario).

Verificación final: la misma de la Tarea 4 (suite completa, 0 `not ok`), y `shellcheck` sin avisos nuevos.

PLAN_LISTO
