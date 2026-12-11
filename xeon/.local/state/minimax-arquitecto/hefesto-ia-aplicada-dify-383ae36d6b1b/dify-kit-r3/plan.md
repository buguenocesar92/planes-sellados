# Plan dify-kit-r3 — commitear la propagación de permisos explícitos, revisar y publicar

Repo: `/home/cesar/Dev/personal/mvp/hefesto-ia-aplicada-dify` (Hefesto-spa/hefesto-ia-aplicada-dify), rama
`feature/integracion-kit-20261209`. Entidad: Hefesto (personal). Stack del kit: bash + python3 + bats (sin PHP ni TS).

## Datos de cliente: no

## Diagnóstico

Medido hoy (10-dic-2026) en la rama:

- `git rev-list --left-right --count origin/develop...HEAD` → `2 10`: 10 commits propios del kit (slug `dify-kit-r2`,
  8 tareas con `VERIFICAR fin … exit=0` en `.superpowers/minimax/dify-kit-r2/verificacion.txt`, tarea final exit=0) y
  la rama está 2 commits detrás de `origin/develop`: `980c26b` «CI: actualiza la acción de Trivy verificable»
  (`.github/workflows/ci.yml`, 1 línea) y `b150381` «Merge pull request #1 from Hefesto-spa/feature/fix-ci-trivy» (merge
  de ese mismo commit, sin contenido propio). `git diff --name-only HEAD...origin/develop` → solo `.github/workflows/ci.yml`.
- `dify-kit-r2` nunca pasó por `revisar`: no hay `revision-*.md`. Este plan r3 es el que se revisa.
- Trabajo sin commitear (propagación de otra sesión, 10-dic 11:18–11:24, ningún proceso vivo; contexto en
  `/home/cesar/Dev/reports/clave-firma-permisos-10dic.md`):
  - `M scripts/respaldo_firma.py`: constantes `PERMISO_ENVOLTURA = 0o444` y `PERMISO_TEMPORAL = 0o600`
    (`scripts/respaldo_firma.py:51-52`), `os.chmod(..., PERMISO_TEMPORAL)` sobre los temporales de
    `firmar_bytes` (`:132`) y `verificar_bytes` (`:151`, `:153`, `:155`), y `os.fchmod(descriptor, PERMISO_ENVOLTURA)`
    en `guardar_envoltura_firmada` (`:218-230`). Motivo: `os.open(..., 0o444)` combina el modo con el umask del proceso;
    con `umask 077` la envoltura del almacén nacería `0400` y quien verifica no podría leerla.
  - `?? tests/firma_permisos.bats` (3 tests). Hoy: `bats tests/firma_permisos.bats` → `1..3`, ok 1 (skip: «este kit no
    documenta la generacion de la clave de firma»), ok 2, ok 3.
  - **Debilidad del test 3** (`tests/firma_permisos.bats:96-104`): solo cuenta con `grep -cE "os\.chmod\(|os\.fchmod\("`
    que el script contenga un chmod. Es rojo contra `HEAD` (`git show HEAD:scripts/respaldo_firma.py | grep -cE …` → `0`)
    pero no prueba el comportamiento: un `os.chmod` en cualquier otro sitio lo pondría verde. Se agrega un test de
    comportamiento (Tarea 1).
- `scripts/respaldo_firma.py` solo importa stdlib (`:30-39`): se puede importar en un test con `sys.path` apuntando a
  una carpeta sin ejecutar nada más. `guardar_envoltura_firmada(env: dict, firma: bytes, destino: Path) -> Path`
  (`:218`) no lee variables de entorno.
- CI (`.github/workflows/ci.yml:51-52`) corre `bats tests/`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es fijar el modo de dos archivos con permiso explícito y commitear trabajo ya hecho; un arreglo de causa no es un patrón.

## Reglas para el constructor

- TDD: el test nuevo primero, registrado en rojo con `bash $S/verificar.sh dify-kit-r3 <N> --rojo '<comando>'`; luego verde
  con `bash $S/verificar.sh dify-kit-r3 <N> '<comando>'`. `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.
  Todos los comandos se corren desde la raíz del repo (`env -C <repo>`; no uses `cd`).
- Un commit por tarea con `git commit --only -- <rutas>` y el mensaje literal del plan. Mensajes en español, sin
  atribución a IA, sin `--no-verify`, sin variables `*_OMITIR`, sin `SKIP_PREPUSH`.
- Prohibido: Docker, `git reset --hard`, `git stash`, `git checkout -- <archivo>`, borrar ramas o worktrees, force-push,
  editar `verificacion.txt` a mano, tocar `docs/CONTRATO-RESPALDO.md` (normativo), el compose de upstream u otros kits.
- No descartes ni reescribas el cambio de `scripts/respaldo_firma.py`: es trabajo ajeno ya hecho. Solo se commitea tal cual
  (salvo que el test de la Tarea 1 demuestre que está mal; entonces para y reporta).
- No push, PR ni merge hacia `develop`/`main`: lo hace el arquitecto. El único merge permitido es el de `origin/develop`
  dentro de la rama, en la Tarea 2.
- Si un test de aceptación es contradictorio con el código o con otro test, para y escribe `bloqueo.md` en el slug.
- Prohibido editar `.github/workflows/ci.yml`: solo cambia por el merge de la Tarea 2. Si `actionlint` sale distinto de 0
  (aunque sea por algo previo a este plan), escribir `bloqueo.md` con su salida y parar.

## Tarea 1 — test de comportamiento del modo de la envoltura y commit de la propagación

**Pasos**
0. Comprobar el trabajo ajeno antes de commitearlo:
   - `/home/cesar/Dev/scripts/sesion estado .` (el marcador esperado es el del arquitecto, «carril c15: plan dify-kit-r3 …»).
     Si **no hay** marcador: `/home/cesar/Dev/scripts/sesion tomar . "carril c15: plan dify-kit-r3 (constructor)"` y
     seguir. Con un marcador de otro texto: `bloqueo.md` y parar;
   - `git status --porcelain -- . ':(exclude).superpowers'` muestra exactamente `M scripts/respaldo_firma.py` y
     `?? tests/firma_permisos.bats`;
   - `git diff HEAD -- scripts/respaldo_firma.py | grep -E '^[-+][^-+]'` solo toca: las constantes `PERMISO_ENVOLTURA`/
     `PERMISO_TEMPORAL` y su comentario, los cuatro `os.chmod(..., PERMISO_TEMPORAL)`, el argumento de modo de `os.open`
     (`0o444` → `PERMISO_ENVOLTURA`), el comentario de tres líneas y el `os.fchmod(descriptor, PERMISO_ENVOLTURA)`.
   Si aparece cualquier otra cosa (otro archivo, otra línea, un marcador de otra sesión), escribir `bloqueo.md` y parar.
   Registrar esta comprobación antes del rojo (medido por el arquitecto el 10-dic: sale `OK` y `13	1	scripts/respaldo_firma.py`,
   es decir 13 líneas añadidas y 1 quitada):
   `bash $S/verificar.sh dify-kit-r3 1 'test "$(git status --porcelain -- . ":(exclude).superpowers" | sort)" = "$(printf " M scripts/respaldo_firma.py\n?? tests/firma_permisos.bats")" && test "$(git diff --numstat HEAD -- scripts/respaldo_firma.py | cut -f1,2)" = "$(printf "13\t1")" && git diff --numstat HEAD -- scripts/respaldo_firma.py && echo AJENO_ESPERADO'`
   Si no imprime `AJENO_ESPERADO`, escribir `bloqueo.md` y parar.
1. En `tests/firma_permisos.bats`, agregar al final un cuarto `@test` con este contenido. El bloque se copia **sin** la
   sangría de la lista markdown: la línea `@test` va en la columna 0 y el cuerpo con 2 espacios, igual que los otros tres
   tests (`tests/firma_permisos.bats:73-104`). No modificar los tres existentes. El Python va en una sola línea con
   `python3 -I -c` (sin heredoc) para que la sangría no pueda romperlo:

```bash
@test "la envoltura firmada queda en 0444 aunque el umask del proceso sea 077" {
  # Comportamiento, no texto: se importa el modulo desde FIRMA_DIR (por defecto
  # scripts/ del kit) y se guarda una envoltura con umask 077.
  dir_modulo="${FIRMA_DIR:-$RAIZ/scripts}"
  almacen="${base}/almacen"
  run bash -c 'umask 077; python3 -I -c "import os, sys; from pathlib import Path; sys.path.insert(0, sys.argv[1]); import respaldo_firma as rf; p = rf.guardar_envoltura_firmada({\"backup_id\": \"x\"}, b\"firma\", Path(sys.argv[2]) / \"x.envol.json\"); print(oct(os.stat(p).st_mode & 0o777))" "$1" "$2"' _ "$dir_modulo" "$almacen"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$output" = "0o444" ] \
    || { echo "la envoltura quedo en $output con umask 077: debe ser 0o444"; return 1; }
}
```

   Si el entrecomillado de esa línea da problemas en bats, se permite mover el Python a una función bash del mismo archivo
   con el mismo contenido y la misma salida; la aserción (`0o444` exacto y el mensaje `quedo en <modo>`) no cambia.

2. Rojo contra la versión commiteada del script (sin tocar el árbol de trabajo): el comando de rojo extrae
   `HEAD:scripts/respaldo_firma.py` a una carpeta temporal del scratch del sistema y apunta `FIRMA_DIR` a ella. Con la
   versión de `HEAD` la envoltura nace `0o400` → el test falla.
3. Verde contra el árbol de trabajo (`scripts/respaldo_firma.py` ya modificado por la propagación).
4. Correr la suite completa de bats para la regresión.
5a. `git add -- tests/firma_permisos.bats` (solo esa ruta, nunca `git add .`): el archivo está sin seguimiento (`??`) y
   `git commit --only` no admite rutas que git no conoce.
5. Commit de `scripts/respaldo_firma.py` y `tests/firma_permisos.bats` juntos.

**Tests de aceptación**
- `la envoltura firmada queda en 0444 aunque el umask del proceso sea 077` — entrada: umask 077, `env={"backup_id":"x"}`,
  `firma=b"firma"`; aserción: la salida es exactamente `0o444`. **Rojo hoy** contra `HEAD:scripts/respaldo_firma.py`
  (sale `0o400`); verde con el árbol de trabajo.
- El test nuevo mide `st_mode` y no la legibilidad efectiva, así que es independiente del uid (también como root).
- `el script no escribe ficheros con el modo heredado del umask` (test 3 existente) — regresión, verde. Es débil (solo
  cuenta un `chmod` en el texto); la garantía real la da el test nuevo, que prueba el comportamiento de la envoltura.
- `el script del kit no genera ninguna clave privada` (test 2) — regresión, verde.
- `el procedimiento del contrato deja la clave privada en 0600 desde el primer byte` (test 1) — sigue en skip en este kit
  (el contrato no documenta la generación); no es fallo.
- `bats tests/` completo: 0 fallos.

**Verificación**
- Rojo:
  `bash $S/verificar.sh dify-kit-r3 1 --rojo 't=$(mktemp -d) && trap "rm -rf \"$t\"" EXIT && git show HEAD:scripts/respaldo_firma.py > "$t/respaldo_firma.py" && FIRMA_DIR="$t" bats -f "envoltura firmada queda en 0444" tests/firma_permisos.bats > "$t/out" 2>&1; s=$?; cat "$t/out"; grep -q "^1\.\.1$" "$t/out" && grep -qx "# la envoltura quedo en 0o400 con umask 077: debe ser 0o444" "$t/out" && exit "$s" || exit 0'`
  Solo cuenta como rojo si bats corrió exactamente un test (`1..1`) y el fallo es la línea exacta
  `# la envoltura quedo en 0o400 con umask 077: debe ser 0o444` (medido por el arquitecto el 10-dic en una copia: bats
  escribe a archivo en formato TAP y esa es la línea que imprime con `HEAD:scripts/respaldo_firma.py`; con el script del
  árbol de trabajo el test sale `ok`); cualquier otro fallo (ImportError,
  sangría, firma distinta) sale 0 y `--rojo` lo rechaza. El rojo se registra **antes** del commit de la Tarea 1 (después,
  `HEAD` ya trae el arreglo).
- Verde:
  `bash $S/verificar.sh dify-kit-r3 1 'env -u FIRMA_DIR bats tests/firma_permisos.bats && env -u FIRMA_DIR bats tests/'`

**Commit**
`git commit --only -- scripts/respaldo_firma.py tests/firma_permisos.bats -m "fix(firma): la envoltura firmada del almacen lleva permiso explicito 0444, no el que deja el umask"`

## Tarea 2 — rama al día con develop

**Pasos**
0. Antes de nada: `/home/cesar/Dev/scripts/sesion estado .` y `git status --porcelain -- . ':(exclude).superpowers'`.
   El marcador esperado es el del arquitecto o el que tomó el constructor en la Tarea 1 («carril c15: plan dify-kit-r3 …»);
   no ejecutar `sesion soltar` al terminar (lo suelta el arquitecto). Si hay un marcador de otra sesión o
   cambios que no son de este plan, escribir `bloqueo.md` y parar. Nunca usar stash ni reset.
1. `git fetch origin`. Antes del merge, comprobar que `git rev-list HEAD..origin/develop` lista exactamente (SHA completos)
   `b150381` y `980c26b` (en cualquier orden) y que `git diff --name-only HEAD...origin/develop` imprime solo
   `.github/workflows/ci.yml`; si no, escribir `bloqueo.md` y parar (develop avanzó y hay que replanificar). Esa
   comprobación se **registra** antes del merge:
   `bash $S/verificar.sh dify-kit-r3 2 'git fetch origin && test "$(git rev-list HEAD..origin/develop | sort | tr "\n" " ")" = "$(git rev-parse 980c26b b150381 | sort | tr "\n" " ")" && test "$(git diff --name-only HEAD...origin/develop)" = ".github/workflows/ci.yml" && echo develop-esperado'`
   (medido el 10-dic: `git rev-list HEAD..origin/develop` = `b150381`, `980c26b`; diff de nombres = solo `ci.yml`).
   Luego `git merge --no-ff -m "merge: trae origin/develop (acción de Trivy verificable) a la rama del kit" origin/develop`
   (merge normal, nunca rebase ni squash). Si `git merge` sale distinto de 0 por cualquier motivo: `git merge --abort`,
   escribir `bloqueo.md` y parar; el conflicto no se resuelve a mano en este plan (lo esperable es un merge limpio: la rama
   no toca la línea de la acción de Trivy).
2. Comprobar que la rama queda 0 commits detrás de develop.

**Tests de aceptación**
- `git rev-list --count HEAD..origin/develop` imprime `0`.
- Cada línea que añadió `980c26b` a `.github/workflows/ci.yml` (hoy `ci.yml:64` tiene `aquasecurity/trivy-action@0.28.0`,
  que es lo que ese commit cambia) sigue presente en el archivo final: el bucle `grep -qxF` del comando de verificación
  no imprime «falta: …».
- Positivo: la acción queda exactamente en lo que trae `980c26b`, `uses: aquasecurity/trivy-action@v0.36.0` (medido el
  10-dic: `git diff 980c26b^ 980c26b` cambia `@0.28.0` por `@v0.36.0`). **No** es un SHA inmutable: fijarla a SHA es
  un cambio de `develop` que decide César (queda en `## Fuera de alcance` y en el informe); este plan no lo hace.
- `bats tests/` sigue con 0 fallos (regresión).
- `actionlint .github/workflows/ci.yml` sale 0 si `actionlint` está instalado; si no lo está, se imprime «actionlint no
  instalado» y no es fallo (forma `if … then … else … fi`, nunca `&& … || echo`, que ocultaría un fallo real).

**Verificación**
`bash $S/verificar.sh dify-kit-r3 2 'set -o pipefail; git cat-file -e "980c26b^{commit}" && test -n "$(git diff 980c26b^ 980c26b -- .github/workflows/ci.yml | sed -n "s/^+\([^+].*\)$/\1/p")" && ! grep -qF "aquasecurity/trivy-action@0.28.0" .github/workflows/ci.yml && grep -qE "^[[:space:]]+uses: aquasecurity/trivy-action@v0\.36\.0[[:space:]]*$" .github/workflows/ci.yml && test "$(git rev-list --count HEAD..origin/develop)" = 0 && git diff 980c26b^ 980c26b -- .github/workflows/ci.yml | sed -n "s/^+\([^+].*\)$/\1/p" | while IFS= read -r l; do grep -qxF -- "$l" .github/workflows/ci.yml || { echo "falta: $l"; exit 1; }; done && bats tests/ && if command -v actionlint >/dev/null; then actionlint .github/workflows/ci.yml; else echo "actionlint no instalado"; fi'`

**Commit**
El propio commit de merge, con el mensaje literal `merge: trae origin/develop (acción de Trivy verificable) a la rama del kit`. No hace falta otro.

## Tarea final

Desde la raíz del repo, cada uno con `verificar.sh dify-kit-r3 final`:
1. `bash $S/verificar.sh dify-kit-r3 final 'bats tests/'`
2. `bash $S/verificar.sh dify-kit-r3 final 'python3 -m py_compile scripts/*.py'`
3. `bash $S/verificar.sh dify-kit-r3 final 'if command -v ruff >/dev/null; then ruff check --extend-ignore E741 scripts/respaldo_firma.py; else echo "ruff no instalado"; fi'`
   (Solo el Python que toca el plan. E741 en `scripts/respaldo_firma.py:95`, `for l in texto.splitlines()`, es un
   hallazgo previo fuera de alcance; el repo no tiene `pyproject.toml` ni `ruff.toml`.)
4. `bash $S/verificar.sh dify-kit-r3 final 'red-team-fuzzer .'`
5. `bash $S/verificar.sh dify-kit-r3 final 'universal-pattern-detector --with-semgrep .'`
6. `bash $S/verificar.sh dify-kit-r3 final 'if command -v gitleaks >/dev/null; then gitleaks detect --source . --no-banner --redact; else echo "gitleaks no instalado: lo cubre CI (ci.yml)"; fi'`
7. `bash $S/verificar.sh dify-kit-r3 final 'test -z "$(git status --porcelain -- . ":(exclude).superpowers")"'`

Salida 1 de `red-team-fuzzer` o del detector = hallazgo alto: se corrige antes de entregar (si el hallazgo está en código
del kit que este plan no toca, se registra en `bloqueo.md` y se para).

## Crítica Opus ronda 4 (10-dic): resolución

(1) `git add -- tests/firma_permisos.bats` antes del `commit --only`; (2) qué hacer sin marcador (`sesion tomar`) y
no soltarlo; (3) rojo con `1..1` y la línea exacta `# la envoltura quedo en 0o400 …` (medida en copia); (4) chequeo
positivo de `@v0.36.0`; fijar a SHA no es posible en esta rama (develop trae una etiqueta): fuera de alcance y para
César; (5) independencia del uid anotada; (6) precondición del merge registrada con `verificar.sh`.

## Sellado forzado (César, 10-dic)

Ronda 5 de Opus (la última). Sus tres objeciones son menores (no bloquean la construcción, no son de seguridad y no
vuelven imposible ni trivial ningún test) y además quedaron **aplicadas** y medidas por el arquitecto:
1. `actionlint` con fallo previo: regla nueva que prohíbe editar `ci.yml` y obliga a `bloqueo.md`. Menor: solo precisa
   qué hacer ante un fallo; no cambia ningún test.
2. Comprobación registrada del trabajo ajeno (`AJENO_ESPERADO`, numstat `13 1`), medida hoy con salida correcta. Menor:
   la comprobación en prosa ya existía y paraba ante cualquier diferencia.
3. Precondición de la Tarea 2 con SHA completos (`git rev-parse`), medida hoy con salida correcta. Menor: la forma
   anterior fallaba del lado seguro.

## Fuera de alcance

- Fijar `aquasecurity/trivy-action` a un SHA de 40 caracteres (hoy `@v0.36.0`, una etiqueta mutable; las etiquetas de
  esa acción ya se reescribieron en un incidente de cadena de suministro): lo decide César en `develop`, fuera de esta rama.

- Cambiar `docs/CONTRATO-RESPALDO.md`, el compose de upstream, la receta `deploy/` o el catálogo (ya hechos en r2).
- Push, PR, merge, release a main, tag y despliegue (los hace el arquitecto).
- Probar los `os.chmod(..., PERMISO_TEMPORAL)` de los temporales de `firmar_bytes`/`verificar_bytes`
  (`scripts/respaldo_firma.py:132`, `:151-155`): viven dentro de un `TemporaryDirectory` con modo 0700, así que son
  defensa en profundidad y no se prueban; el mensaje de commit no los anuncia.
- Fortalecer o reescribir el test 3 existente (trabajo ajeno; queda como está).
- Otros kits con la misma propagación (openspeedtest, s3-gateway…): los llevan otros carriles.

PLAN_LISTO
