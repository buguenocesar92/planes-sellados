# Plan: github-app-sin-muni

Rama `feature/github-app-tokens` (PR #25) de `buguenocesar92/scripts`, repo **personal**. Worktree
`/home/cesar/ai-worktrees/scripts-gh-app`. Base del PR: `origin/main`.

El PR trae, junto con las herramientas genéricas de tokens de GitHub App por entidad, material propio de un repo
**municipal** (un parche y dos workflows completos de ese repo, la lista de sus paquetes privados, nombres de sus
repos en los tests y detalles de su piloto en la guía). Eso mezcla entidades, cosa que César prohíbe: en este repo
personal solo puede quedar lo genérico. La entidad `muni-graneros` **sigue existiendo como nombre de configuración**
(lista blanca de entidades, `~/.config/gh-app/muni-graneros/`, App propia): eso es configuración por nombre de
entidad y se queda. Lo que sale es lo interno de la entidad municipal.

## Diagnóstico

`git diff origin/main...HEAD --stat` (22 archivos). Material municipal encontrado:

1. `docs/github-app/piloto-muni-graneros/ci.yml` (1616 líneas), `imagen.yml` (1247) y `piloto.patch` (268): copia
   de los workflows del repo piloto municipal y su parche. Se borran enteros.
2. `github-app/paquetes-muni-graneros.txt`: nombres de los paquetes privados de la entidad municipal, sacados del
   `composer.lock` de un repo municipal (`paquetes-muni-graneros.txt:2`). Se borra del repo. Lo lee
   `gha_paquetes` (`github-app/lib.sh:136-162`), que hoy solo busca `${GHA_PAQUETES_DIR:-$GHA_LIB_DIR}/paquetes-<e>.txt`
   (`lib.sh:138`). La lista municipal pasa a vivir en la configuración local de la entidad,
   `${GH_APP_DIR:-~/.config/gh-app}/muni-graneros/paquetes.txt`, junto a `client-id` y `clave.pem`
   (mismo directorio que valida `gha_dir_entidad`, `lib.sh:58-…`).
3. `github-app/paquetes-buguenocesar92.txt:2`: el comentario nombra un repo municipal como origen del lock. Se
   reescribe el comentario; la lista no cambia.
4. `docs/github-app/PASOS-CESAR.md`: lista de paquetes municipales (`:52-59`), `--solo <repo municipal>` (`:151`,
   `:161`), el párrafo «Municipal (…)» del piloto con la ruta de un worktree municipal, su rama y su base
   (`:175-181`), «ya tienen el parche listo (<repo municipal> y cotizador)» (`:218-219`) y dos menciones del repo
   municipal en «Riesgos y decisiones» (`:274-276`, `:280`).
5. `github-app/tests/piloto.bats`: la variable `M` (`:12`) y los tests «muni 1» a «muni 7» (`:108-146`) prueban los
   workflows municipales; el test «entidades» (`:177-181`) los lee.
6. `github-app/tests/pasos.bats:31-35` lee `paquetes-muni-graneros.txt`; `:42` exige `--solo <repo municipal>`.
7. `github-app/tests/token.bats` e `instalar.bats`: usan como fixtures los nombres reales de repos y paquetes
   municipales (ver mapa de la Tarea 2). `token.bats:221-224` (test 25) exige la lista municipal real.
8. `.superpowers/minimax/github-app-tokens/plan.md`: el plan del carril anterior, con 172 menciones del repo
   municipal y bloques de sus workflows. **Ya lo saca el arquitecto** en el commit que agrega este plan (no es
   trabajo del constructor). Queda en la historia de la rama; eso se reporta aparte.

Lo que se queda tal cual: `github-app/gh-app-token`, `github-app/instalar-gh-app-secretos` (la lista blanca
`muni-graneros|buguenocesar92`), `lib.sh` salvo `gha_paquetes`, los stubs, `pasos_workflow.py`,
`docs/github-app/piloto-buguenocesar92/*` y `.superpowers/minimax/github-app-tokens/critica-antigravity.md`.

### Decisión de diseño (lista de paquetes de una entidad)

Orden de búsqueda en `gha_paquetes <entidad>`:
1. si `GHA_PAQUETES_DIR` está definida y no vacía: `$GHA_PAQUETES_DIR/paquetes-<e>.txt` (como hoy);
2. si no, la lista versionada `github-app/paquetes-<e>.txt` si existe (la personal);
3. si no, `${GH_APP_DIR:-$HOME/.config/gh-app}/<e>/paquetes.txt`, que tiene que pasar `gha_seguro … f` (archivo
   regular, del usuario, sin bits de grupo/otros, no enlace): quien pueda escribirla ensancharía el alcance del
   token, así que se valida como la clave.

Mensajes: `paquete inválido en <nombre>` y `no hay paquetes en <nombre>`, con `<nombre>` = `paquetes-<e>.txt` en los
casos 1 y 2 y `<e>/paquetes.txt` en el 3. Los existentes no cambian para los casos 1 y 2.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita un patrón? **No**: es un `if/elif/else` de tres orígenes en una función; un Strategy sería patternitis.

## Tarea 1: la lista de paquetes de una entidad sin lista versionada sale de su configuración local

Archivos: `github-app/lib.sh` (solo `gha_paquetes` y su comentario), `github-app/tests/ayudante.bash`
(solo `crear_entidad`), `github-app/tests/token.bats` (tests nuevos 35, 36 y 37 al final), y borrar
`github-app/paquetes-muni-graneros.txt` (`git rm`).

### Paso 1 (rojo): tests nuevos

En `ayudante.bash`, `crear_entidad` agrega al final (después de la línea `openssl pkey … -out "$STUB_PUBKEY" …`):

```bash
  if [[ ! -e "$RAIZ/paquetes-$e.txt" ]]; then
    printf '%s\n' paquete-candados paquete-mfa paquete-shared paquete-ui > "$d/paquetes.txt"
    chmod 600 "$d/paquetes.txt"
  fi
```

y su comentario de cabecera pasa a decir: `# crear_entidad <entidad> [client-id]: dir 700, client-id y clave.pem 600
con una clave RSA nueva; si la entidad no tiene lista versionada, deja una lista de paquetes de prueba (600) en su
directorio.`

Al final de `token.bats`:

```bash
@test "35 sin lista versionada, la lista de paquetes sale de la configuración local de la entidad" {
  [ ! -e "$RAIZ/paquetes-muni-graneros.txt" ]
  run --separate-stderr "$T" muni-graneros --verificar
  [ "$status" -eq 0 ] || { echo "$stderr"; return 1; }
  run jq -c '.repositories' "$BATS_TEST_TMPDIR/cuerpo-token.json"
  [ "$output" = '["paquete-candados","paquete-mfa","paquete-shared","paquete-ui"]' ]
}

@test "36 una lista local con permisos de grupo u otros se rechaza antes de llamar a la API" {
  chmod 644 "$GH_APP_DIR/muni-graneros/paquetes.txt"
  run --separate-stderr "$T" muni-graneros --verificar
  [ "$status" -ne 0 ]
  [[ "$stderr" == *"paquetes.txt: permisos inseguros"* ]]
  [ ! -s "$STUB_LOG" ]
}

@test "37 una lista local que es un enlace simbólico se rechaza antes de llamar a la API" {
  mv "$GH_APP_DIR/muni-graneros/paquetes.txt" "$BATS_TEST_TMPDIR/lista.txt"
  ln -s "$BATS_TEST_TMPDIR/lista.txt" "$GH_APP_DIR/muni-graneros/paquetes.txt"
  run --separate-stderr "$T" muni-graneros --verificar
  [ "$status" -ne 0 ]
  [[ "$stderr" == *"no puede ser un enlace simbólico"* ]]
  [ ! -s "$STUB_LOG" ]
}
```

Y se borra `github-app/paquetes-muni-graneros.txt` (`git rm github-app/paquetes-muni-graneros.txt`).

Rojo esperado: con `gha_paquetes` sin cambiar, 35, 36 y 37 fallan (no encuentra la lista).

`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh github-app-sin-muni 1 --rojo 'bats -f "^3[567] " github-app/tests/token.bats'`

### Paso 2 (mínimo): `gha_paquetes`

Reemplazar el comentario y las líneas de `gha_paquetes` hasta el `if [[ ! -r "$f" ]]` (`lib.sh:135-142`) y los dos
mensajes de error, de modo que la función quede:

```bash
# gha_paquetes <entidad>: los repos de paquetes que el token puede leer, en el orden del archivo.
# Origen: $GHA_PAQUETES_DIR/paquetes-<e>.txt si GHA_PAQUETES_DIR está definida; si no, la lista versionada
# github-app/paquetes-<e>.txt; si no existe, la de la configuración local de la entidad
# (${GH_APP_DIR:-~/.config/gh-app}/<e>/paquetes.txt), validada como la clave: quien pueda escribirla ensancha el
# alcance del token. Las listas de una entidad que no es dueña de este repo no se versionan aquí.
gha_paquetes() {
  local e="${1:-}" linea limpia n=0 f nombre
  if [[ -n "${GHA_PAQUETES_DIR:-}" ]]; then
    f="$GHA_PAQUETES_DIR/paquetes-$e.txt"; nombre="paquetes-$e.txt"
  elif [[ -e "$GHA_LIB_DIR/paquetes-$e.txt" ]]; then
    f="$GHA_LIB_DIR/paquetes-$e.txt"; nombre="paquetes-$e.txt"
  else
    f="${GH_APP_DIR:-$HOME/.config/gh-app}/$e/paquetes.txt"; nombre="$e/paquetes.txt"
    gha_seguro "$f" f || return 1
  fi
  if [[ ! -r "$f" ]]; then
    error "no se puede leer $f"
    return 1
  fi
  # … el bucle while sin cambios, salvo el mensaje:
  #     error "paquete inválido en $nombre: $limpia"
  # … y al final:
  #     error "no hay paquetes en $nombre"
}
```

El bucle `while … done < "$f"` y el resto de la función no cambian.

### Verificación (verde)

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh github-app-sin-muni 1 'bats -f "^3[567] " github-app/tests/token.bats && shellcheck -x github-app/lib.sh github-app/tests/ayudante.bash'
```

(Los tests 9, 10 y 25 de `token.bats` quedan rojos hasta la Tarea 2: es esperado.)

### Commit

`git commit --only -m "fix(github-app): la lista de paquetes de una entidad sin lista versionada se lee de su configuración local" -- github-app/lib.sh github-app/tests/ayudante.bash github-app/tests/token.bats github-app/paquetes-muni-graneros.txt`

## Tarea 2: tests sin nombres de repos ni paquetes municipales

Archivos: `github-app/tests/token.bats`, `github-app/tests/instalar.bats`, `github-app/tests/piloto.bats`,
`github-app/tests/pasos.bats`, archivo nuevo `github-app/tests/entidades.bats`.

### Paso 1: fixtures neutras (mecánico)

En `token.bats` e `instalar.bats`, reemplazar en todo el archivo (este plan no repite los nombres reales a
propósito: también se versiona en el repo personal):

- todo prefijo `laravel-muni-` pasa a `paquete-` (p. ej. `laravel-muni-ui` → `paquete-ui`);
- los dos nombres de repo de la forma `<algo>-graneros` **distintos de `muni-graneros`** que aparecen en
  `instalar.bats:11` (`STUB_REPOS`): el primero de esa línea pasa a `app-uno` y el segundo a `app-dos`, en todas sus
  apariciones de los dos archivos (incluidos sufijos como `.actions`, `.dependabot`, `.actions.COMPOSER_APP_…`).

`muni-graneros` (el nombre de la entidad) **no** se toca. Tras el reemplazo,
`grep -ohE '[A-Za-z0-9._-]*(graneros|laravel-muni)[A-Za-z0-9._-]*' github-app/tests/token.bats github-app/tests/instalar.bats | sort -u`
solo puede listar `muni-graneros` y `paquetes-muni-graneros.txt`. Después del reemplazo, en `token.bats` el test 25 queda:

```bash
@test "25 la lista personal es la del lock y la municipal no se versiona en este repo" {
  [ "$(paquetes_csv buguenocesar92)" = "hefesto-laravel-candados,hefesto-laravel-shared,hefesto-laravel-ui" ]
  [ ! -e "$RAIZ/paquetes-muni-graneros.txt" ]
}
```

### Paso 2: `piloto.bats` solo con el piloto personal

- Borrar la línea `M="$REPO_RAIZ/docs/github-app/piloto-muni-graneros"` de `setup`.
- Borrar enteros los siete tests `muni 1` … `muni 7`.
- El comentario de cabecera (líneas 2-4) no cambia.
- Reemplazar el test final «entidades» por:

```bash
@test "entidades: el piloto personal no nombra la cuenta ni los paquetes municipales" {
  for f in "$P/ci.yml" "$P/piloto.patch"; do [ -f "$f" ]; done
  run ! grep -qi 'muni' "$P/ci.yml" "$P/piloto.patch"
}
```

- En «personal 2», la línea `run ! grep -q 'muni-graneros' "$P/ci.yml"` queda igual.

### Paso 3: `pasos.bats`

- Test 3 pasa a ser:

```bash
@test "3 nombra los paquetes personales y deja la lista municipal fuera del repo" {
  local p
  while IFS= read -r p; do grep -q "$p" "$D"; done < <(grep -vE '^[[:space:]]*(#|$)' "$RAIZ/paquetes-buguenocesar92.txt")
  grep -q '~/.config/gh-app/muni-graneros/paquetes.txt' "$D"
  run ! grep -q 'paquetes-muni-graneros.txt' "$D"
}
```

- En el test 4, la línea `grep -q 'instalar-gh-app-secretos muni-graneros --solo <repo municipal>' "$D"` (la que
  nombra un repo `<algo>-graneros` tras `--solo`) pasa a `grep -q 'instalar-gh-app-secretos muni-graneros --solo <repo>' "$D"`.
- El test 1 (las once secciones en orden) **no cambia**: los títulos de la guía se conservan.

### Paso 4: `entidades.bats` (nuevo, modo 644)

```bash
#!/usr/bin/env bats
# github-app/ y docs/github-app/ son de este repo personal: la entidad municipal solo aparece como nombre de
# configuración (muni-graneros), nunca con sus repos, paquetes, workflows ni rutas.
bats_require_minimum_version 1.5.0
load ayudante

@test "1 no hay pilotos ni listas de paquetes municipales versionados" {
  [ ! -e "$REPO_RAIZ/docs/github-app/piloto-muni-graneros" ]
  [ ! -e "$RAIZ/paquetes-muni-graneros.txt" ]
}

@test "2 lo municipal que se nombra es solo la entidad" {
  local hallados permitidos
  hallados="$(grep -rohE --exclude=entidades.bats '[A-Za-z0-9._-]*(graneros|laravel-muni)[A-Za-z0-9._-]*' \
    "$RAIZ" "$REPO_RAIZ/docs/github-app" | LC_ALL=C sort -u)"
  permitidos=$'muni-graneros\nmuni-graneros-composer-ci\npaquetes-muni-graneros.txt\ntok-muni-graneros'
  [ "$hallados" = "$permitidos" ] || { echo "nombres municipales de más:"; comm -23 <(echo "$hallados") <(echo "$permitidos"); return 1; }
}

@test "3 sin rutas de worktrees ni checkouts municipales" {
  run ! grep -rqE --exclude=entidades.bats 'ai-worktrees|Dev/muni' "$RAIZ" "$REPO_RAIZ/docs/github-app"
}
```

(El test 2 queda verde recién con la Tarea 3, que limpia la guía y el comentario de la lista personal.)

### Verificación

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh github-app-sin-muni 2 'bats github-app/tests/token.bats github-app/tests/instalar.bats github-app/tests/piloto.bats && shellcheck -x github-app/tests/ayudante.bash'
```

(`pasos.bats` y `entidades.bats` quedan rojos hasta la Tarea 3; `piloto.bats` debe dar verde ya, porque los tests
municipales se borraron y los personales no cambian.)

### Commit

`git commit --only -m "test(github-app): fixtures neutras y sin pilotos municipales; guarda de entidades" -- github-app/tests/token.bats github-app/tests/instalar.bats github-app/tests/piloto.bats github-app/tests/pasos.bats github-app/tests/entidades.bats`

## Tarea 3: guía genérica y fuera los pilotos municipales

Archivos: `docs/github-app/PASOS-CESAR.md`, `github-app/paquetes-buguenocesar92.txt` (solo la línea 2), y borrar
`docs/github-app/piloto-muni-graneros/` entero (`git rm -r`).

### Cambios en `PASOS-CESAR.md` (los títulos `## …` no cambian)

1. «Crear la App de muni-graneros», paso 10: reemplazar desde `10. Instalar:` hasta la línea
   `La lista completa y su origen está en `github-app/paquetes-muni-graneros.txt`.` (inclusive) por:

   ```
   10. Instalar: **Install App** → muni-graneros → **Only select repositories** → exactamente los repos de
       paquetes Composer de la entidad.

       Esa lista **no se versiona en este repo** (es de la entidad municipal): va en tu máquina, en
       `~/.config/gh-app/muni-graneros/paquetes.txt`, un nombre de repo por línea (ver «Guardar la clave»).
   ```

2. «Guardar la clave (600)»: dentro del bloque de código, antes de `# 4) borrar el archivo descargado`, agregar:

   ```
   # 3b) solo entidades sin lista versionada (muni-graneros): la lista de paquetes, un repo por línea
   install -m 600 /dev/null ~/.config/gh-app/muni-graneros/paquetes.txt
   ${EDITOR:-nano} ~/.config/gh-app/muni-graneros/paquetes.txt
   ```

   y la viñeta `- El directorio y los dos archivos deben quedar **700 / 600 / 600** …` pasa a decir
   `- El directorio y sus archivos (`client-id`, `clave.pem` y, si existe, `paquetes.txt`) deben quedar **700 / 600**:`
   seguido del resto de la frase original (`sin bits de grupo ni de otros, y sin enlaces simbólicos. Las dos
   herramientas lo rechazan si no es así.`).

3. «Cargar los secretos»: en los dos bloques, `instalar-gh-app-secretos muni-graneros --solo <repo municipal>`
   (el nombre real del repo tras `--solo`) pasa a `instalar-gh-app-secretos muni-graneros --solo <repo>` (con y sin `--ejecutar`). Las líneas de
   `buguenocesar92 --solo hefesto-cotizador` no cambian.

4. «Piloto»: borrar entero el párrafo que empieza en `**Municipal (` y termina en `que reconstruirlo.`, y poner en su
   lugar:

   ```
   **Municipal.** El piloto de la entidad municipal se hace y se guarda en sus propios repos, con su cuenta: este
   repo personal no lleva sus workflows, parches ni rutas. El cambio de workflow es el mismo que el del parche
   personal de abajo, con el `owner` y la lista de `repositories` de la entidad.
   ```

5. «Extender al resto de repos», paso 2: `ya tienen el parche listo (<repo municipal> y cotizador) y siguiendo por
   el resto.` (texto real con el nombre del repo) pasa a `ya tienen el parche listo (el piloto de cada entidad) y siguiendo por el resto.` En el párrafo
   siguiente, `(`github-app/paquetes-<entidad>.txt`)` pasa a
   `(`github-app/paquetes-<entidad>.txt` o `~/.config/gh-app/<entidad>/paquetes.txt`)`.

6. «Riesgos y decisiones», viñeta **PR.**: `En <repo municipal> se conserva el criterio del repo: las PR **del mismo
   repo** sí corren el CI con credenciales, como ya pasaba con el PAT.` pasa a `En los repos cuyo CI ya corría con
   credenciales en las PR **del mismo repo**, se conserva ese criterio, como ya pasaba con el PAT.` Y en la viñeta
   **Sin exagerar lo que mejora.**, `(incluida una rama de PR del mismo repo en <nombre corto del repo municipal>)` pasa a
   `(incluida una rama de PR del mismo repo, donde el CI de PR recibe credenciales)`.

### `paquetes-buguenocesar92.txt`

Línea 2 pasa a: `# Sale de los composer.lock de los repos de buguenocesar92 que los usan (28-nov).` El resto no cambia.

### Verificación

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh github-app-sin-muni 3 'bats github-app/tests/'
```

Aceptación: `bats github-app/tests/` todo verde (incluye `entidades.bats` y `pasos.bats`).

### Commit

`git commit --only -m "docs(github-app): la guía queda genérica y los pilotos municipales salen del repo personal" -- docs/github-app/PASOS-CESAR.md github-app/paquetes-buguenocesar92.txt docs/github-app/piloto-muni-graneros`

## Verificación final

Suite de `github-app/tests` entera, shellcheck de lo tocado y la suite bats del repo (`tests/`) igual que la línea
base (`.superpowers/minimax/github-app-sin-muni/linea-base-rojos.txt`: los 3 rojos de `tests/copilot-review.bats`):

```bash
bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh github-app-sin-muni final 'set -o pipefail; s="$(mktemp)"; trap "rm -f \"$s\"" EXIT; bats github-app/tests/ && shellcheck -x github-app/lib.sh github-app/gh-app-token github-app/instalar-gh-app-secretos github-app/tests/ayudante.bash && { ~/bin/carga-segura final-github-app-sin-muni -- bats tests/ > "$s" 2>&1 || true; } && grep -q "^1\.\." "$s" && { grep "^not ok" "$s" || true; } | sed -E "s/^not ok [0-9]+ //" | LC_ALL=C sort | diff - .superpowers/minimax/github-app-sin-muni/linea-base-rojos.txt && git diff --quiet origin/main...HEAD -- docs/github-app/piloto-muni-graneros github-app/paquetes-muni-graneros.txt'
```

## Fuera de alcance

- `github-app/gh-app-token`, `github-app/instalar-gh-app-secretos`, los stubs, `pasos_workflow.py`,
  `docs/github-app/piloto-buguenocesar92/*` y la lista blanca de entidades.
- Reescribir la historia de la rama (rebase, force-push, squash): el material municipal de commits anteriores
  queda en la historia; lo decide César.
- El worktree municipal del piloto y su commit local: no se lee, no se toca, no se integra.
- Push, PR, merge y tags (el push lo hace el arquitecto tras la revisión).
- Los archivos de la skill `minimax-con-arquitecto-claude` y de `~/.local/share/arquitecto-carriles`.
- `~/Dev/scripts` (checkout principal) y el repo anidado `~/Dev/scripts/ci-xeon`.
- Arreglar los rojos preexistentes de `tests/copilot-review.bats`.

PLAN_LISTO
