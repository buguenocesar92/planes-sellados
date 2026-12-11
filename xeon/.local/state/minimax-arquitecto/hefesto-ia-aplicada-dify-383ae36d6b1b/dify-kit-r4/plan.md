# Plan dify-kit-r4 (r3 + ensayo real diagnosticado aparte y omitido en la suite) — commitear la propagación de permisos explícitos, revisar y publicar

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
- `dify-kit-r2` nunca pasó por `revisar`: no hay `revision-*.md`. Este plan r4 es el que se revisa (r3 quedó bloqueado; ver `dify-kit-r3/bloqueo-resuelto-r4-20261210.md`).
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

- TDD: el test nuevo primero, registrado en rojo con `bash $S/verificar.sh dify-kit-r4 <N> --rojo '<comando>'`; luego verde
  con `bash $S/verificar.sh dify-kit-r4 <N> '<comando>'`. `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`.
  Todos los comandos se corren desde la raíz del repo (`env -C <repo>`; no uses `cd`).
- Un commit por tarea con `git commit --only -m "<mensaje>" -- <rutas>` (opciones siempre antes de `--`) y el mensaje literal del plan. Mensajes en español, sin
  atribución a IA, sin `--no-verify`, sin variables `*_OMITIR`, sin `SKIP_PREPUSH`.
- Prohibido: Docker (salvo la Tarea 0, ver `## Docker permitido`), `git reset --hard`, `git stash`, `git checkout -- <archivo>`, borrar ramas o worktrees, force-push,
  editar `verificacion.txt` a mano, tocar `docs/CONTRATO-RESPALDO.md` (normativo), el compose de upstream u otros kits.
- No descartes ni reescribas el cambio de `scripts/respaldo_firma.py`: es trabajo ajeno ya hecho. Solo se commitea tal cual
  (salvo que el test de la Tarea 1 demuestre que está mal; entonces para y reporta).
- No push, PR ni merge hacia `develop`/`main`: lo hace el arquitecto. El único merge permitido es el de `origin/develop`
  dentro de la rama, en la Tarea 2.
- Si un test de aceptación es contradictorio con el código o con otro test, para y escribe `bloqueo.md` en el slug.
- Prohibido editar `.github/workflows/ci.yml`: solo cambia por el merge de la Tarea 2. Si `actionlint` sale distinto de 0
  (aunque sea por algo previo a este plan), escribir `bloqueo.md` con su salida y parar.

## Tarea 0 — Diagnóstico del ensayo real (antes de la Tarea 1; no tiene commit)

El ensayo (`scripts/ensayo_respaldo.sh`) firma y verifica con `scripts/respaldo_firma.py` (exporta
`RESPALDO_FIRMA_DIR`, `:86`), así que hay que saber si su fallo de r3 lo causa la propagación o es previo. Alcance
honesto: el ensayo corre con el umask por defecto; si pasa, solo prueba que la propagación **no rompe el ensayo con el
umask por defecto**. La garantía con umask 077 la da el test 4 de la Tarea 1.

Entorno de los pasos 3 y 4 (nunca la clave del operador): `HOME` temporal y sin `RESPALDO_FIRMA_LLAVE` ni
`RESPALDO_FIRMA_CLAVE_PUBLICA`, así `scripts/ensayo_respaldo.sh:70-77` cae en la clave de prueba.

**Pasos**
1. Base intacta (todavía sin la Tarea 1):
   `bash $S/verificar.sh dify-kit-r4 0 'test "$(git rev-parse HEAD)" = "eb9e1d23adacdd1c5795302da94162fcce3ad8bc"'`
   Si sale distinto de 0: `bloqueo.md` y parar.
2. Restos del intento r3 (medido por el arquitecto el 10-dic: 0 contenedores, 0 volúmenes, 0 redes):
   `bash $S/verificar.sh dify-kit-r4 0 'test -z "$(docker ps -aq --filter name=hefesto-dify-ensayo)$(docker volume ls -q --filter name=hefesto-dify-ensayo)$(docker network ls -q --filter name=hefesto-dify-ensayo)"'`
   Si sale distinto de 0: `bloqueo.md` con la lista y parar (no se limpia nada ajeno).
2b. Sin solape entre los segmentos del ensayo (`10.250.240.0/20`) y las rutas o direcciones del host
   (`elegir_subred` no lee bien las rutas del kernel, ver `## Fuera de alcance`; medido por el arquitecto el 10-dic:
   `SIN_SOLAPE`). Si sale distinto de 0: `bloqueo.md` y parar.
   `bash $S/verificar.sh dify-kit-r4 0 'ip -o route; ip -o addr; python3 -I -c "import ipaddress,subprocess,sys; r=ipaddress.ip_network(\"10.250.240.0/20\"); s=[ipaddress.ip_network(p,strict=False) for c in ([\"ip\",\"-o\",\"route\"],[\"ip\",\"-o\",\"addr\"]) for l in subprocess.run(c,capture_output=True,text=True).stdout.splitlines() for p in l.split() if \"/\" in p and p[0].isdigit() and \":\" not in p]; o=[str(x) for x in s if x.overlaps(r)]; print(\"SOLAPE:\",o) if o else print(\"SIN_SOLAPE\"); sys.exit(1 if o else 0)"'`
3. Ensayo con el árbol de trabajo (la propagación aplicada); el comando guarda el código del ensayo como dato y solo
   falla si el ensayo se omitió (3):
   `bash $S/verificar.sh dify-kit-r4 0 'h=$(mktemp -d); dc="${DOCKER_CONFIG:-$HOME/.docker}"; xc="${XDG_CACHE_HOME:-$HOME/.cache}"; env -u RESPALDO_FIRMA_LLAVE -u RESPALDO_FIRMA_CLAVE_PUBLICA HOME="$h" DOCKER_CONFIG="$dc" XDG_CACHE_HOME="$xc" timeout -s INT 1200 bash scripts/ensayo_respaldo.sh 2>&1; rc=$?; rm -rf "$h"; echo "ENSAYO_RC=$rc"; [ "$rc" -ne 3 ]'`
4. Ensayo con la base `eb9e1d23adacdd1c5795302da94162fcce3ad8bc` (sin la propagación), en una copia exportada, sin worktree:
   `bash $S/verificar.sh dify-kit-r4 0 't=$(mktemp -d); h=$(mktemp -d); dc="${DOCKER_CONFIG:-$HOME/.docker}"; xc="${XDG_CACHE_HOME:-$HOME/.cache}"; git archive eb9e1d23adacdd1c5795302da94162fcce3ad8bc | tar -x -C "$t"; env -u RESPALDO_FIRMA_LLAVE -u RESPALDO_FIRMA_CLAVE_PUBLICA HOME="$h" DOCKER_CONFIG="$dc" XDG_CACHE_HOME="$xc" timeout -s INT 1200 bash "$t/scripts/ensayo_respaldo.sh" 2>&1; rc=$?; rm -rf "$t" "$h"; echo "ENSAYO_RC=$rc"; [ "$rc" -ne 3 ]'`
5. Restos otra vez: el comando del paso 2 (tiene que salir 0; el ensayo limpia con su `trap`).

**Decisión (literal; se lee `ENSAYO_RC=` en `verificacion.txt`, no el `exit=` del bloque):**
- En los pasos 3 y 4 la salida tiene que contener `Firma: clave de prueba (la del operador no esta en este host).`;
  si falta en alguno → `bloqueo.md` y parar.
- Paso 3 con `ENSAYO_RC=0` → la propagación no rompe el ensayo con el umask por defecto; seguir con la Tarea 1.
- Paso 3 con `ENSAYO_RC≠0` y paso 4 con `ENSAYO_RC=0` → la propagación rompe el ensayo: `bloqueo.md` con las dos
  salidas y parar.
- Pasos 3 y 4 «fallan igual»: los dos con `ENSAYO_RC=1` **y** la misma última línea `[ensayo] ERROR: …` → fallo
  previo, no lo causa este plan: anotarlo en `ensayo-previo.md` del slug (las dos salidas y la causa) y seguir con
  la Tarea 1.
- Cualquier otra combinación (códigos distintos, otra última línea, un `verificar.sh` que sale distinto de 0 por
  `ENSAYO_RC=3`) → `bloqueo.md` y parar.
- `ENSAYO_RC=124` (tiempo agotado, 1200 s) en el paso 3 o 4 → `bloqueo.md` y parar.
- Paso 5 distinto de 0 → `bloqueo.md` y parar.

## Tarea 1 — test de comportamiento del modo de la envoltura y commit de la propagación

**Pasos**
0. Comprobar el trabajo ajeno antes de commitearlo:
   - `/home/cesar/Dev/scripts/sesion estado .`. Marcador aceptado: el texto empieza por `carril c15: plan dify-kit-r3`
     o `carril c15: plan dify-kit-r4` (hoy está «carril c15: plan dify-kit-r3 (constructor)», del intento r3). Sin
     marcador: `/home/cesar/Dev/scripts/sesion tomar . "carril c15: plan dify-kit-r4 (constructor)"` y seguir. Con un
     marcador de cualquier otro texto: `bloqueo.md` y parar;
   - `git status --porcelain -- . ':(exclude).superpowers'` muestra exactamente `M scripts/respaldo_firma.py` y
     `?? tests/firma_permisos.bats`;
   - `git diff HEAD -- scripts/respaldo_firma.py | grep -E '^[-+][^-+]'` solo toca: las constantes `PERMISO_ENVOLTURA`/
     `PERMISO_TEMPORAL` y su comentario, los cuatro `os.chmod(..., PERMISO_TEMPORAL)`, el argumento de modo de `os.open`
     (`0o444` → `PERMISO_ENVOLTURA`), el comentario de tres líneas y el `os.fchmod(descriptor, PERMISO_ENVOLTURA)`.
   Si aparece cualquier otra cosa (otro archivo, otra línea, un marcador de otra sesión), escribir `bloqueo.md` y parar.
   Registrar esta comprobación antes del rojo (medido por el arquitecto el 10-dic: sale `OK` y `13	1	scripts/respaldo_firma.py`,
   es decir 13 líneas añadidas y 1 quitada):
   `bash $S/verificar.sh dify-kit-r4 1 'test "$(git status --porcelain -- . ":(exclude).superpowers" | sort)" = "$(printf " M scripts/respaldo_firma.py\n?? tests/firma_permisos.bats")" && test "$(git diff --numstat HEAD -- scripts/respaldo_firma.py | cut -f1,2)" = "$(printf "13\t1")" && git diff --numstat HEAD -- scripts/respaldo_firma.py && echo AJENO_ESPERADO'`
   Si no imprime `AJENO_ESPERADO`, escribir `bloqueo.md` y parar.
1. **No editar `tests/firma_permisos.bats`.** El cuarto `@test` ya está en el árbol (`tests/firma_permisos.bats:106-115`,
   lo agregó el intento r3). Comprobar que existe una sola vez y registrarlo:
   `bash $S/verificar.sh dify-kit-r4 1 'test "$(grep -c "la envoltura firmada queda en 0444" tests/firma_permisos.bats)" = 1'`
   Si no sale 0, `bloqueo.md` y parar. Contenido esperado del test (solo referencia, no se copia):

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

   En `verificacion.txt` de la Tarea 1 van solo, en este orden: 0) `AJENO_ESPERADO`, 1) `grep -c` = 1, 2) rojo,
   3) verde. `git add` y el commit (pasos 4 y 5) se hacen fuera de `verificar.sh`. La Tarea 1 no tiene pasos de edición.

2. Rojo contra la versión commiteada del script (sin tocar el árbol de trabajo): el comando de rojo extrae
   `HEAD:scripts/respaldo_firma.py` a una carpeta temporal del scratch del sistema y apunta `FIRMA_DIR` a ella. Con la
   versión de `HEAD` la envoltura nace `0o400` → el test falla.
3. Verde contra el árbol de trabajo (`scripts/respaldo_firma.py` ya modificado por la propagación), con la suite
   completa de bats para la regresión (un solo comando, el de «Verificación»).
4. Fuera de `verificar.sh`: `git add -- tests/firma_permisos.bats` (solo esa ruta, nunca `git add .`): el archivo está
   sin seguimiento (`??`) y `git commit --only` no admite rutas que git no conoce.
5. Fuera de `verificar.sh`: commit de `scripts/respaldo_firma.py` y `tests/firma_permisos.bats` juntos.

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
  `bash $S/verificar.sh dify-kit-r4 1 --rojo 't=$(mktemp -d) && trap "rm -rf \"$t\"" EXIT && git show HEAD:scripts/respaldo_firma.py > "$t/respaldo_firma.py" && FIRMA_DIR="$t" bats -f "envoltura firmada queda en 0444" tests/firma_permisos.bats > "$t/out" 2>&1; s=$?; cat "$t/out"; grep -q "^1\.\.1$" "$t/out" && grep -qx "# la envoltura quedo en 0o400 con umask 077: debe ser 0o444" "$t/out" && exit "$s" || exit 0'`
  Solo cuenta como rojo si bats corrió exactamente un test (`1..1`) y el fallo es la línea exacta
  `# la envoltura quedo en 0o400 con umask 077: debe ser 0o444` (medido por el arquitecto el 10-dic en una copia: bats
  escribe a archivo en formato TAP y esa es la línea que imprime con `HEAD:scripts/respaldo_firma.py`; con el script del
  árbol de trabajo el test sale `ok`); cualquier otro fallo (ImportError,
  sangría, firma distinta) sale 0 y `--rojo` lo rechaza. El rojo se registra **antes** del commit de la Tarea 1 (después,
  `HEAD` ya trae el arreglo).
- Verde:
  `bash $S/verificar.sh dify-kit-r4 1 'env -u FIRMA_DIR bats tests/firma_permisos.bats && env -u FIRMA_DIR DOCKER_HOST=unix:///nonexistent/docker.sock bats tests/'`

**Commit**
`git commit --only -m "fix(firma): la envoltura firmada del almacen lleva permiso explicito 0444, no el que deja el umask" -- scripts/respaldo_firma.py tests/firma_permisos.bats`

## Tarea 2 — rama al día con develop

**Pasos**
0. Antes de nada: `/home/cesar/Dev/scripts/sesion estado .` y `git status --porcelain -- . ':(exclude).superpowers'`.
   Marcador aceptado: el texto empieza por `carril c15: plan dify-kit-r3` o `carril c15: plan dify-kit-r4`;
   no ejecutar `sesion soltar` al terminar (lo suelta el arquitecto). Si hay un marcador de otra sesión o
   cambios que no son de este plan, escribir `bloqueo.md` y parar. Nunca usar stash ni reset.
1. `git fetch origin`. Antes del merge, comprobar que `git rev-list HEAD..origin/develop` lista exactamente (SHA completos)
   `b150381` y `980c26b` (en cualquier orden) y que `git diff --name-only HEAD...origin/develop` imprime solo
   `.github/workflows/ci.yml`; si no, escribir `bloqueo.md` y parar (develop avanzó y hay que replanificar). Esa
   comprobación se **registra** antes del merge:
   `bash $S/verificar.sh dify-kit-r4 2 'git fetch origin && test "$(git rev-list HEAD..origin/develop | sort | tr "\n" " ")" = "$(git rev-parse 980c26b b150381 | sort | tr "\n" " ")" && test "$(git diff --name-only HEAD...origin/develop)" = ".github/workflows/ci.yml" && echo develop-esperado'`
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
`bash $S/verificar.sh dify-kit-r4 2 'set -o pipefail; git cat-file -e "980c26b^{commit}" && test -n "$(git diff 980c26b^ 980c26b -- .github/workflows/ci.yml | sed -n "s/^+\([^+].*\)$/\1/p")" && ! grep -qF "aquasecurity/trivy-action@0.28.0" .github/workflows/ci.yml && grep -qE "^[[:space:]]+uses: aquasecurity/trivy-action@v0\.36\.0[[:space:]]*$" .github/workflows/ci.yml && test "$(git rev-list --count HEAD..origin/develop)" = 0 && git diff 980c26b^ 980c26b -- .github/workflows/ci.yml | sed -n "s/^+\([^+].*\)$/\1/p" | while IFS= read -r l; do grep -qxF -- "$l" .github/workflows/ci.yml || { echo "falta: $l"; exit 1; }; done && DOCKER_HOST=unix:///nonexistent/docker.sock bats tests/ && if command -v actionlint >/dev/null; then actionlint .github/workflows/ci.yml; else echo "actionlint no instalado"; fi'`

**Commit**
El propio commit de merge, con el mensaje literal `merge: trae origin/develop (acción de Trivy verificable) a la rama del kit`. No hace falta otro.

## Tarea final

Desde la raíz del repo, cada uno con `verificar.sh dify-kit-r4 final`:
1. `bash $S/verificar.sh dify-kit-r4 final 'DOCKER_HOST=unix:///nonexistent/docker.sock bats tests/'`
2. `bash $S/verificar.sh dify-kit-r4 final 'python3 -m py_compile scripts/*.py'`
3. `bash $S/verificar.sh dify-kit-r4 final 'if command -v ruff >/dev/null; then ruff check --extend-ignore E741 scripts/respaldo_firma.py; else echo "ruff no instalado"; fi'`
   (Solo el Python que toca el plan. E741 en `scripts/respaldo_firma.py:95`, `for l in texto.splitlines()`, es un
   hallazgo previo fuera de alcance; el repo no tiene `pyproject.toml` ni `ruff.toml`.)
4. `bash $S/verificar.sh dify-kit-r4 final 'red-team-fuzzer .'`
5. `bash $S/verificar.sh dify-kit-r4 final 'universal-pattern-detector --with-semgrep .'`
6. `bash $S/verificar.sh dify-kit-r4 final 'if command -v gitleaks >/dev/null; then gitleaks detect --source . --no-banner --redact; else echo "gitleaks no instalado: lo cubre CI (ci.yml)"; fi'`
7. `bash $S/verificar.sh dify-kit-r4 final 'test -z "$(git status --porcelain -- . ":(exclude).superpowers")"'`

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
- El ensayo real con PostgreSQL (`tests/ensayo_respaldo.bats:10`) no se ejecuta ni en local ni en CI (sin descarga
  previa de imágenes); este plan no toca su código; se anota en el informe.
- Defecto de `scripts/ensayo_respaldo.sh:129-130` (`redes_kernel` concatena dirección y prefijo sin `/`, así que
  descarta casi todas las rutas del host): corrección `ip_network(parte, strict=False)`; otro plan. Mitigado aquí
  por el paso 2b de la Tarea 0. Va al informe.
- `scripts/respaldo_firma.py:224-236`: si `os.fchmod` falla, queda una envoltura vacía (creada con `O_EXCL`) y el
  descriptor sin cerrar; corrección: `os.close` y `os.unlink` del destino antes de lanzar. Trabajo ajeno que este plan
  commitea tal cual; va al informe.
- Otros kits con la misma propagación (openspeedtest, s3-gateway…): los llevan otros carriles.


## Cambios de r4 respecto de r3 (arquitecto Opus, 10-dic)

- Motivo: `dify-kit-r3/bloqueo-resuelto-r4-20261210.md`. `bats tests/` incluye `tests/ensayo_respaldo.bats:10`, que levanta PostgreSQL con
  Docker real si el daemon responde (`scripts/ensayo_respaldo.sh:39`), y r3 prohíbe Docker. En este host el daemon
  responde y el ensayo falló (servidor compartido). Contradicción del plan, no del código.
- Decisión: los tres `bats tests/` de la suite completa corren con `DOCKER_HOST=unix:///nonexistent/docker.sock`; el
  ensayo sale 3 («el daemon de docker no responde») y bats lo marca skip, como el propio test documenta. **El ensayo
  real no se ejecuta en ningún sitio**: tampoco en la CI, que no descarga `postgres:15-alpine` ni `busybox:1.37.0`
  (`scripts/ensayo_respaldo.sh:40-43` sale 3 sin las imágenes). En la comprobación posterior al push ese skip cuenta
  como «no ejecutado», no como verde (ver `## Fuera de alcance`).
  Medido por el arquitecto el 10-dic: `DOCKER_HOST=unix:///nonexistent/docker.sock bats tests/` → `1..96`, rc=0; skips:
  20 (Docker Hub 429, preexistente), 48 (ensayo, esperado), 51 (clave de firma, esperado).
- Docker en local solo para la Tarea 0 (ver `## Docker permitido`).
- Estado heredado de r3: el paso 1 de la Tarea 1 (test 4 en `tests/firma_permisos.bats`) ya está aplicado en el árbol
  y su rojo quedó registrado en `dify-kit-r3/verificacion.txt`. El constructor **no** lo duplica: comprueba que el
  test existe una sola vez (`grep -c 'la envoltura firmada queda en 0444' tests/firma_permisos.bats` = 1) y registra
  de nuevo el rojo con el slug r4 (sigue siendo rojo: `HEAD` aún no trae el arreglo). La comprobación `AJENO_ESPERADO`
  del paso 0 vale igual (el test sigue `??` y el numstat de `scripts/respaldo_firma.py` es `13 1`).
- El marcador de sesión vigente es «carril c15: plan dify-kit-r3 (constructor)»: se acepta (paso 0 de las Tareas 1 y 2).

## Docker permitido

- El ensayo nunca usa la clave del operador: `HOME` temporal y sin `RESPALDO_FIRMA_LLAVE`/`RESPALDO_FIRMA_CLAVE_PUBLICA`.
- Solo `scripts/ensayo_respaldo.sh` en la Tarea 0 (proyectos `hefesto-dify-ensayo-a`/`-b`, imágenes ya presentes en
  el host: `postgres:15-alpine` = `sha256:4d19eae3…`, `busybox:1.37.0` = `sha256:a7dbc319…`; sin `pull`), y los
  `docker ps/volume ls/network ls --filter name=hefesto-dify-ensayo` de lectura.
- Prohibido cualquier otro contenedor, volumen, red o `pull`, y tocar contenedores que ya corrían.
- Fuera de la Tarea 0 la suite corre con `DOCKER_HOST=unix:///nonexistent/docker.sock` (sin Docker).

## Publicación (arquitecto, no constructor)

Precondición: Tarea 0 resuelta (paso 3 con `ENSAYO_RC=0`, o fallo previo documentado en `ensayo-previo.md`) y `revisar` aprobado.
1. Antes del push, avisar en el informe: el push a `feature/**` ejecuta `aquasecurity/trivy-action@v0.36.0`, etiqueta
   mutable. SHA anotado el 10-dic: `refs/tags/v0.36.0^{}` = `ed142fd0673e97e23eac54620cfb913e5ce36c25`. Comprobar
   `git ls-remote https://github.com/aquasecurity/trivy-action 'refs/tags/v0.36.0^{}'`; si difiere, no publicar.
2. `git push origin feature/integracion-kit-20261209`; PR contra `develop` (nunca `main`).
3. `gh pr checks <n> --watch` con salida 0: jobs `validacion` y `trivy` en verde. En el log de «Suite bats», el skip
   del test del ensayo cuenta como «no ejecutado», no como verde, y se dice así en el informe.
4. Toca la firma de los respaldos: zona sensible → PR abierta, sin merge.

## Crítica Opus r4, ronda 4 (10-dic): aplicada

(1) `commit --only -m … -- <rutas>`; (2) paso 2b de solape de red registrado y defecto de `redes_kernel` a fuera de
alcance; (3) `timeout -s INT 1200` y `ENSAYO_RC=124` → bloqueo; (4) envoltura vacía si `fchmod` falla, al informe.

## Crítica Opus r4, ronda 3 (10-dic): aplicada

(1) los ensayos guardan `ENSAYO_RC` como dato y solo fallan si se omitió (3), compatible con la compuerta;
(2) Tarea 0 antes de la Tarea 1, base fija `eb9e1d23adacdd1c5795302da94162fcce3ad8bc` y comprobación de `HEAD`; (3) «fallan igual» definido y el
resto a `bloqueo.md`; (4) `HOME` temporal, sin variables de clave y exigencia de la línea «clave de prueba»;
(5) alcance honesto del ensayo (umask por defecto).

## Crítica Opus r4, ronda 2 (10-dic): aplicada

(1) Tarea 0: diagnóstico del ensayo con árbol de trabajo y con `HEAD`, con decisión literal y `## Docker permitido`
acotado; (2) título corregido; (3) `## Publicación` con pasos y criterio; (4) aviso y SHA de la etiqueta de Trivy antes
del push; (5) referencia al bloqueo corregida; (6) registro de la Tarea 1 sin `git add`/commit y pasos renumerados;
(7) restos del ensayo comprobados antes y después (paso 1 y 4 de la Tarea 0).

## Crítica Opus r4, ronda 1 (10-dic): aplicada

(1) marcador r3 o r4 aceptado en el paso 0 de ambas tareas; (2) paso 1 sin edición, solo `grep -c` = 1 registrado;
(3) frase falsa sobre el ensayo en CI corregida y llevada a fuera de alcance; (4) diagnóstico «r4 se revisa»;
(5) orden de registro numerado.

PLAN_LISTO
