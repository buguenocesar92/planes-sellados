# Plan drawio-kit-r2: corregir la revisión 2 (Claude) del cierre Grupo A del kit drawio

Repo: `/home/cesar/Dev/personal/mvp/hefesto-diagramas-drawio`
Rama: `feature/integracion-grupo-a-drawio` (no cambiar de rama, no crear worktree).
Remoto: `hefesto` = `git@github.com:Hefesto-spa/hefesto-diagramas-drawio.git`.
Plan anterior: `drawio-kit` (sellado; no se reescribe). Este plan solo cierra las cuatro objeciones
de `.superpowers/minimax/drawio-kit/revision-2.md` (Claude Opus, VEREDICTO: CAMBIOS, 2026-12-10).

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10) sobre HEAD `628224f`, con `git fetch hefesto` hecho:
`git rev-list --left-right --count hefesto/develop...HEAD` = `0 10` (al día con develop, 10 commits propios).

Rondas anteriores del slug `drawio-kit`:
- `revision-1.md` (compuerta mecánica): «Tarea 5 sin verificación en verde». **Resuelta**:
  `verificacion.txt` ya trae `### VERIFICAR fin tarea=5 rojo=0 exit=0` (bats, red-team-fuzzer,
  universal-pattern-detector, gitleaks y `scripts/coolify-check.sh`, todo en verde).
- `revision-2.md` (Claude Opus): criterios funcionales cumplidos, cuatro objeciones. Cada una y su
  resolución en este plan:

1. **Cambio fuera de alcance.** `git show --stat 628224f` → solo `docs/CONTRATO-RESPALDO.md`
   (+48 líneas: regla 13 y sección 7 sobre volúmenes de ClickHouse/langfuse). El plan `drawio-kit`
   dice en «Fuera de alcance»: «No se toca `docs/CONTRATO-RESPALDO.md`». → **No se revierte** (corrección del
   arquitecto, 10-dic): `628224f` no es del constructor sino la **propagación deliberada del contrato común** a los
   kits, ordenada y documentada en `~/Dev/reports/symlinks-respaldo-10dic.md` §8 («El criterio, generalizado al
   módulo común»), cuya tabla «Commits de la propagación» lista literalmente `628224f hefesto-diagramas-drawio`.
   Medido hoy: `sha256sum docs/CONTRATO-RESPALDO.md` = `7ce52cca539fc251185fbb7e6949cce13eb1558270c9e960fd80668d784d86d3`,
   el sha canónico del informe (copia byte a byte). Revertirlo dejaría a este kit con un contrato distinto del de sus
   24 hermanos y borraría trabajo ajeno (el plan hermano `nextcloud-kit-r4` lo trata igual con `bfc423d`). Es
   **trabajo ajeno aceptado**; el revisor no lo cuenta como cambio del constructor. → **Tarea 1** solo registra esa
   evidencia, sin commit.
2. **Escritura del `.env` descifrado a través de un enlace simbólico.**
   - `scripts/restore.py:136`: `enlaces_simbolicos(destino, CONFIG)` con `CONFIG`
     (`scripts/restore.py:33`) = los 4 archivos de configuración; **no incluye `.env`**.
   - `scripts/restore.py:97`: `(destino / '.env').is_file()` sigue el enlace; con un enlace roto da
     `False` y sigue.
   - `scripts/restore.py:113`: `age -d -i … -o destino/.env` escribe el secreto descifrado donde
     apunte el enlace (fuera del destino); `scripts/restore.py:118`: `os.chmod` cambia permisos del
     archivo ajeno.
   → **Tarea 2** (test rojo primero).
3. **Test débil.** `tests/backup_restore.bats:171-183` («con receptor age el .env del respaldo
   vuelve al destino») busca en `:181` `SECRETO_DE_PRUEBA`, que es el **nombre** de la variable
   (también presente en `env.vars`, ver `:28`), no el valor descifrado `valor-ficticio-no-real`
   (sembrado por `tests/ayudante.bash` en `preparar_kit`), y no comprueba el 0600 que exige la
   Tarea 2 del plan anterior. → **Tarea 3**.
4. **Comentario falso.** `.gitleaks.toml:6-10` afirma «La allowlist es de VALOR y perdona solo los
   marcadores…» y `:12` «La lista se declara en forma de mapa [allowlist]», pero el archivo no tiene
   ninguna sección `[allowlist]` (lo confirma `:15-17`: «La lista queda vacia a proposito»).
   → **Tarea 4**.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tres arreglos de causa puntuales (una
  guarda de enlace simbólico, un test más estricto y un comentario corregido); no hay
  tres casos de una misma variación ni acoplamiento probado que justifique una abstracción.

## Reglas para el constructor

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación se registra con
  `bash $S/verificar.sh drawio-kit-r2 <N|final> [--rojo] '<comando>'` desde la raíz del repo (usar
  `env -C <repo>` o `git -C`; no `cd`). Nunca editar `verificacion.txt` a mano.
- TDD: en la Tarea 2 el test nuevo se registra **primero** con `--rojo` (debe fallar hoy) y solo
  después se cambia `scripts/restore.py`.
- Un commit por tarea, con `git commit --only -- <rutas>` y el mensaje literal indicado (español,
  sin atribución a IA). La Tarea 1 no tiene commit; `--amend` está prohibido. **Prohibido** tocar
  `docs/CONTRATO-RESPALDO.md` o revertir `628224f`.
- Prohibido: `--no-verify`, variables `*_OMITIR`, `SKIP_PREPUSH`, `git reset --hard`, force-push,
  push, PR o merge (los hace el coordinador), tocar archivos fuera de los listados en cada tarea,
  subir `CARGA_MAX`.
- Docker: ver «## Docker permitido» (el ensayo e2e del propio kit y el `compose config` de `tests/deploy.bats`).
- Si un test de aceptación resulta contradictorio con el código o con otro test, **parar y reportar**
  en `bloqueo.md`; no debilitar el test.

## Docker permitido

Solo para `bash tests/e2e/respaldo_real.sh` (levanta y baja sus propios contenedores con proyecto
efímero) y para `docker compose --project-directory <repo> -f deploy/compose.yaml --env-file <plantilla> config --quiet`,
que corre `tests/deploy.bats:68` dentro de `bats tests/` (solo renderiza: no crea contenedores, volúmenes ni redes).
Ningún otro comando `docker` está permitido; no tocar contenedores, volúmenes ni redes ajenos.

## Tarea 0 — precondiciones (sin commit)

**Pasos**
1. Desde la raíz del repo (CLAUDE.md §1): `bash /home/cesar/Dev/scripts/sesion estado .`,
   `git status`, `git branch --show-current`, `git worktree list`. Si hay marcador de sesión ajeno
   de hoy con PID vivo, parar y anotarlo en `bloqueo.md`.
2. Registrar las precondiciones (se registran como tarea 1, antes de la evidencia de la Tarea 1; `revisar`
   toma la última entrada de la tarea 1, que será la del sha canónico):
   `bash $S/verificar.sh drawio-kit-r2 1 'test "$(git branch --show-current)" = feature/integracion-grupo-a-drawio && test "$(git rev-parse HEAD)" = "$(git rev-parse 628224f)" && test -z "$(git status --porcelain --untracked-files=no)" && echo precondiciones-ok'`
   Si sale distinto de 0 (HEAD se movió, otra rama o cambios rastreados sin commit), **parar**,
   anotar el motivo en `bloqueo.md` y no seguir.

## Tarea 1 — el contrato compartido es la copia canónica (sin cambio, sin commit)

**Pasos**
1. No se edita ningún archivo ni se revierte nada (ver Diagnóstico, punto 1).
2. Registrar la evidencia:
   `bash $S/verificar.sh drawio-kit-r2 1 'test "$(sha256sum docs/CONTRATO-RESPALDO.md | cut -d" " -f1)" = 7ce52cca539fc251185fbb7e6949cce13eb1558270c9e960fd80668d784d86d3 && test "$(git log --format=%h hefesto/develop..HEAD -- docs/CONTRATO-RESPALDO.md)" = 628224f && echo contrato-canonico'`

**Tests de aceptación**
- Salida `contrato-canonico`, exit 0. Regresión, no hay rojo. Si sale distinto de 0 (el archivo cambió o hay otro
  commit sobre él en la rama), **parar** y reportar en `bloqueo.md`.

**Commit**: ninguno.

## Tarea 2 — el `.env` descifrado nunca se escribe a través de un enlace simbólico

**Pasos**
1. `tests/backup_restore.bats`: añadir, justo después del test «restore no escribe a traves de un
   enlace simbolico» (hoy `:156-169`), este test **exacto**:
   ```bash
   @test "restore no descifra el .env a traves de un enlace simbolico" {
     if ! generar_receptor_age; then skip "age-keygen no disponible en este entorno"; fi
     run python3 "$KIT/scripts/backup.py"
     [ "$status" -eq 0 ]
     RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
     export STUB_RUNNING=0
     export AGE_IDENTITY="$BATS_TEST_TMPDIR/age/clave.txt"
     mkdir -p "$KIT/destino"
     ln -s "$BATS_TEST_TMPDIR/fuera-env" "$KIT/destino/.env"
     run python3 "$KIT/scripts/restore.py" "$RESPALDO" "$KIT/destino" --confirmar CONFIRMAR_RESTAURACION
     [ "$status" -eq 5 ]
     [ ! -e "$BATS_TEST_TMPDIR/fuera-env" ]
     run grep -i "enlace" <<<"$output"
     [ "$status" -eq 0 ]
   }
   ```
   Hoy es **rojo**: el restore sale 0 y crea `fuera-env` con el secreto descifrado.
   Inmediatamente después, añadir este segundo test **exacto**, que llama directo a
   `restaurar_env()` (cubre los pasos 4 y 5 aunque `main()` aborte antes; `RespaldoError` está en
   `scripts/respaldo_contrato.py:41-46` con atributo `codigo`):
   ```bash
   @test "restaurar_env rechaza un .env enlazado aunque se salte main" {
     if ! generar_receptor_age; then skip "age-keygen no disponible en este entorno"; fi
     run python3 "$KIT/scripts/backup.py"
     [ "$status" -eq 0 ]
     RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
     export AGE_IDENTITY="$BATS_TEST_TMPDIR/age/clave.txt"
     mkdir -p "$KIT/destino"
     ln -s "$BATS_TEST_TMPDIR/fuera-env2" "$KIT/destino/.env"
     run python3 -c '
   import sys
   sys.path.insert(0, sys.argv[1])
   import restore
   from respaldo_contrato import RespaldoError
   try:
       restore.restaurar_env(sys.argv[2], sys.argv[3])
   except RespaldoError as e:
       print(e)
       sys.exit(e.codigo)
   ' "$KIT/scripts" "$RESPALDO" "$KIT/destino"
     [ "$status" -eq 5 ]
     [ ! -e "$BATS_TEST_TMPDIR/fuera-env2" ]
     run grep -i "enlace" <<<"$output"
     [ "$status" -eq 0 ]
   }
   ```
   **Rojo del segundo test:** hoy `is_file()` da `False` con el enlace roto y `age -o` escribe `fuera-env2`
   (el `[ ! -e … ]` falla). El `grep -i enlace` exige que el verde venga de la guarda del paso 4
   (mensaje «…enlace simbolico…») y no de otro error con código 5.
   Inmediatamente después, un tercer test **exacto** (mismo Python en columna 0), con un `.env` que es un
   **directorio** (no un enlace), que cubre la rama `FileExistsError` del paso 5:
   ```bash
   @test "restaurar_env no sobrescribe un .env que existe y no es un archivo regular" {
     if ! generar_receptor_age; then skip "age-keygen no disponible en este entorno"; fi
     run python3 "$KIT/scripts/backup.py"
     [ "$status" -eq 0 ]
     RESPALDO="$(ls -d "$KIT"/backups/*/ | head -1)"
     export AGE_IDENTITY="$BATS_TEST_TMPDIR/age/clave.txt"
     mkdir -p "$KIT/destino/.env"
     run python3 -c '
   import sys
   sys.path.insert(0, sys.argv[1])
   import restore
   from respaldo_contrato import RespaldoError
   try:
       restore.restaurar_env(sys.argv[2], sys.argv[3])
   except RespaldoError as e:
       print(e)
       sys.exit(e.codigo)
   ' "$KIT/scripts" "$RESPALDO" "$KIT/destino"
     [ "$status" -eq 5 ]
     run grep -i "no es un archivo regular" <<<"$output"
     [ "$status" -eq 0 ]
   }
   ```
   Hoy es **rojo**: `age -o` sobre un directorio falla con «age no pudo descifrar…» (estado 5, pero sin
   «no es un archivo regular»).
   **Sangría:** en el archivo `.bats`, las siete líneas de Python entre `python3 -c '` y
   `' "$KIT/scripts" …` van en la **columna 0** (sin los 3 espacios de este ítem de lista; las
   líneas dentro del `try:`/`except` llevan exactamente 4 espacios). Antes de registrar el rojo,
   comprobar que hay exactamente dos líneas `import restore` y dos `from respaldo_contrato import RespaldoError` en la columna 0 (una por test con Python), con el comando 2a.
2. Registrar los rojos (tres comandos, en este orden):
   a. Sintaxis del test (debe salir 0, sin `--rojo`):
      `bash $S/verificar.sh drawio-kit-r2 2 'test "$(grep -cx "import restore" tests/backup_restore.bats)" = 2 && test "$(grep -cx "from respaldo_contrato import RespaldoError" tests/backup_restore.bats)" = 2 && echo python-en-columna-0'`
   b. Rojo de los tres tests nuevos, rechazando fallos de sintaxis o import y herramientas ausentes.
      El comando sale con el código real de bats, salvo que falte `age`/`age-keygen` o aparezca un
      error de sintaxis/import: en esos casos sale 0 y el `--rojo` queda **inválido** (corrige la forma
      `… | { ! grep …; } && exit 1` de la ronda 3, que con el filtro en 1 también salía 1 y daba un
      rojo falso por válido):
      `bash $S/verificar.sh drawio-kit-r2 2 --rojo 'command -v age >/dev/null && command -v age-keygen >/dev/null || exit 0; out=$(bats -f "(restore no descifra el .env a traves de un enlace simbolico|restaurar_env rechaza un .env enlazado|restaurar_env no sobrescribe un .env que existe)" tests/backup_restore.bats 2>&1); rc=$?; printf "%s\n" "$out"; if printf "%s\n" "$out" | grep -qE "IndentationError|SyntaxError|ModuleNotFoundError|ImportError"; then exit 0; fi; exit $rc'`
   c. Rojo de diagnóstico que prueba el motivo (hoy se escribe a través del enlace): sale ≠ 0
      mientras el agujero exista, porque `fuera-env` aparece:
      `bash $S/verificar.sh drawio-kit-r2 2 --rojo 'T=$(mktemp -d) && trap "rm -rf \"\$T\"" EXIT && mkdir -p "$T/k" && cp -R scripts "$T/k/scripts" && mkdir -p "$T/k/ops" "$T/k/backups" && printf ":8080 {\n}\n" > "$T/k/ops/Caddyfile" && printf "#!/bin/sh\n" > "$T/k/ops/start.sh" && cp compose.yaml compose.bootstrap.yaml "$T/k/" && printf "SECRETO_DE_PRUEBA=valor-ficticio-no-real\n" > "$T/k/.env" && chmod 600 "$T/k/.env" && age-keygen -o "$T/clave.txt" 2>/dev/null && AGE_RECIPIENT="$(age-keygen -y "$T/clave.txt")" PATH="$PWD/tests/stubs:$PATH" HEFESTO_KIT_TEST=1 STUB_RUNNING=1 python3 "$T/k/scripts/backup.py" >/dev/null && mkdir -p "$T/d" && ln -s "$T/fuera-env" "$T/d/.env" && AGE_IDENTITY="$T/clave.txt" python3 -c "import sys; sys.path.insert(0, sys.argv[1]); import restore; restore.restaurar_env(sys.argv[2], sys.argv[3])" "$T/k/scripts" "$(ls -d "$T"/k/backups/*/ | head -1)" "$T/d" 2>/dev/null; test ! -e "$T/fuera-env"'`
      `AGE_RECIPIENT` es el nombre real (confirmado por el arquitecto: `tests/ayudante.bash:54-55` y
      `scripts/respaldo_contrato.py:37`); no modificar el comando. El `trap` borra el temporal (clave age efímera
      y `fuera-env`) al salir. Si este comando no reproduce (sale 0 hoy), **parar y reportar** en `bloqueo.md` en vez de
      ajustarlo hasta que «falle».
   (Si falta `age` o `age-keygen`, el comando falla por el prefijo y el rojo sería falso: en ese caso
   parar y reportar en `bloqueo.md`; hoy ambos están en `/home/cesar/.local/bin`.)
3. `scripts/restore.py`, `main()` (hoy `:136`): cambiar `enlaces_simbolicos(destino, CONFIG)` por
   `enlaces_simbolicos(destino, CONFIG + ['.env'])`. Así el chequeo previo a escribir cubre también
   el `.env` (antes de copiar nada).
4. `scripts/restore.py`, `restaurar_env()` (hoy `:96-97`): inmediatamente después de
   `destino = Path(destino)` y **antes** del `is_file()`, añadir la defensa en profundidad:
   ```python
   if (destino / '.env').is_symlink():
       raise RespaldoError('el .env del destino es un enlace simbolico; '
                           'no se escribe a traves de el', 5)
   ```
   (`RespaldoError` ya existe en el módulo con firma `(mensaje, codigo)`; no crear otra clase.)
   **Sangría:** cada línea del bloque va con 4 espacios adicionales (cuerpo de `restaurar_env`, `restore.py:88-119`);
   las líneas internas conservan su sangría relativa. Lo mismo vale para el bloque del paso 5.
5. `scripts/restore.py`, `restaurar_env()` (hoy `:113-118`): cerrar la carrera entre el chequeo y la
   escritura y la ventana con el secreto legible. Reemplazar el bloque desde
   `proc = subprocess.run(['age', '-d', '-i', identidad, '-o', str(destino / '.env')],` hasta
   `os.chmod(destino / '.env', 0o600)` inclusive por exactamente:
   ```python
   proc = subprocess.run(['age', '-d', '-i', identidad],
                         input=cifrado.read_bytes(), capture_output=True)
   if proc.returncode != 0:
       detalle = proc.stderr.decode('utf-8', 'replace').strip()
       raise RespaldoError('age no pudo descifrar el .env del respaldo: ' + detalle, 5)
   try:
       fd = os.open(destino / '.env',
                    os.O_WRONLY | os.O_CREAT | os.O_EXCL | os.O_NOFOLLOW, 0o600)
   except FileExistsError:
       raise RespaldoError('el .env del destino existe y no es un archivo regular '
                           '(o aparecio durante la restauracion); no se sobrescribe', 5) from None
   try:
       with os.fdopen(fd, 'wb') as f:
           f.write(proc.stdout)
   except BaseException:
       os.unlink(destino / '.env')
       raise
   ```
   (si la escritura falla, por disco lleno o E/S, se borra el `.env` truncado: si no, la próxima restauración lo
   daría por bueno con «el destino conserva su .env», `restore.py:97-98`).
   Por qué: `age -o` sigue enlaces y crea con el umask (0644) hasta el `chmod`; `O_EXCL|O_NOFOLLOW`
   con modo 0600 crea el archivo de una vez, nunca a través de un enlace (un enlace creado entre el
   chequeo y la escritura hace fallar `O_EXCL` con `FileExistsError`). Se conserva el `return` con el
   mensaje «el .env del respaldo quedo restaurado…». El secreto descifrado vive solo en memoria del
   proceso (`proc.stdout`), nunca en disco fuera del destino ni en logs.
6. No tocar nada más de `restore.py` que los pasos 3, 4 y 5.

**Tests de aceptación**
- Nuevo «restore no descifra el .env a traves de un enlace simbolico»: estado 5, `fuera-env` no
  existe, la salida menciona «enlace» (mensaje de `main()`). **Rojo hoy.**
- Nuevo «restaurar_env rechaza un .env enlazado aunque se salte main»: estado 5, `fuera-env2` no
  existe. **Rojo hoy.**
- Nuevo «restaurar_env no sobrescribe un .env que existe y no es un archivo regular»: estado 5 y la salida dice
  «no es un archivo regular». **Rojo hoy.**
- Estructural: `scripts/restore.py` contiene `O_NOFOLLOW` y `O_EXCL`, y ya no contiene la cadena literal `'-o'` (con
  comillas simples; hoy solo en `:113`) ni `os.chmod`.
- Regresión: toda `tests/backup_restore.bats` en verde (incluye «restore acepta un destino que solo
  tiene la linea base del kit», que trae un `.env` regular: no debe romperse).
- **Cambio deliberado de comportamiento:** un `.env` del destino que es un enlace simbólico, aunque apunte a un
  archivo válido, ahora hace abortar la restauración con 5 (antes, `restore.py:97-98`, se conservaba y salía 0).
  Es la misma política que `CONFIG`; ningún despliegue del kit usa un `.env` enlazado (`tests/e2e/respaldo_real.sh:44`
  lo crea regular). El revisor no debe tomarlo como regresión.

**Verificación**
`bash $S/verificar.sh drawio-kit-r2 2 'set -o pipefail; python3 -m py_compile scripts/*.py && ruff check --isolated --select E4,E7,E9,F scripts/restore.py && grep -q "O_NOFOLLOW" scripts/restore.py && grep -q "O_EXCL" scripts/restore.py && ! grep -qF -- "'"'"'-o'"'"'" scripts/restore.py && ! grep -q "os.chmod" scripts/restore.py && command -v age >/dev/null && command -v age-keygen >/dev/null && bats tests/backup_restore.bats | tee /dev/stderr | { ! grep -q "# skip"; }'`
→ exit 0, ninguna línea `# skip` (con `pipefail` un bats en rojo hace fallar la tubería).

**Commit**
`git commit --only -m "fix(respaldos): el .env descifrado no se escribe a traves de un enlace simbolico" -- scripts/restore.py tests/backup_restore.bats`

## Tarea 3 — el test del `.env` restaurado prueba el valor y los permisos

**Pasos**
1. `tests/backup_restore.bats`, test «con receptor age el .env del respaldo vuelve al destino»
   (hoy `:171-183`): reemplazar
   `run grep -F "SECRETO_DE_PRUEBA" "$KIT/destino/.env"` por
   `run grep -F "valor-ficticio-no-real" "$KIT/destino/.env"`
   y, después del `[ "$status" -eq 0 ]` que le sigue, añadir
   `[ "$(stat -c %a "$KIT/destino/.env")" = "600" ]`.
2. No tocar otros tests.

**Tests de aceptación**
- El test endurecido pasa: tras la Tarea 2 el `.env` se crea con `os.open(..., 0o600)` y el test
  pasa sin `chmod`. **No volver a añadir `os.chmod`.** Regresión fortalecida, no hay rojo esperado.
  Si fallara, parar y reportar en `bloqueo.md`.

**Verificación**
`bash $S/verificar.sh drawio-kit-r2 3 'set -o pipefail; command -v age >/dev/null && command -v age-keygen >/dev/null && bats -f "con receptor age el .env del respaldo vuelve al destino" tests/backup_restore.bats | tee /dev/stderr | { ! grep -q "# skip"; }'`
→ exit 0; salida TAP con `1..1` y `ok 1 con receptor age el .env del respaldo vuelve al destino`,
sin `# skip`.

**Commit**
`git commit --only -m "test(respaldos): el .env restaurado trae el valor descifrado y permisos 0600" -- tests/backup_restore.bats`

## Tarea 4 — el comentario de `.gitleaks.toml` dice lo que hay

**Pasos**
1. `.gitleaks.toml`: reemplazar las 13 líneas de comentario 6-18 (el archivo tiene hoy 18 líneas; la
   5 queda en blanco y no se toca), es decir, todas las líneas de comentario después de
   `useDefault = true` hasta el final del archivo (desde
   `# Las plantillas de ejemplo NO quedan exentas` hasta `# excepcion que aparezca debe ser una decision consciente y documentada.`)
   por exactamente:
   ```toml
   # Las plantillas de ejemplo NO quedan exentas: el escaner las mira igual que
   # a cualquier otro archivo. No hay allowlist: la lista queda vacia a
   # proposito. La primera excepcion, de VALOR y nunca de ruta, debe ser una
   # decision consciente y documentada, declarada en forma de mapa [allowlist]
   # (la forma que lee gitleaks 8.18.4, la version fijada en .github/workflows/ci.yml).
   ```
2. No añadir ninguna sección `[allowlist]` ni cambiar otra línea no comentada.

**Tests de aceptación**
- `tail -n +6 .gitleaks.toml | wc -l` = `5` y `wc -l < .gitleaks.toml` = `10` (sin líneas huérfanas).
- `grep -c '^\[allowlist\]\|^\[\[allowlists\]\]' .gitleaks.toml` = `0` y
  `grep -c 'es de VALOR y perdona' .gitleaks.toml` = `0`.
- Regresión: `gitleaks detect --source . --config .gitleaks.toml --no-banner --redact` → `no leaks found`;
  `bats tests/secretos.bats` verde.

**Verificación**
`bash $S/verificar.sh drawio-kit-r2 4 'test "$(tail -n +6 .gitleaks.toml | wc -l)" = 5 && test "$(wc -l < .gitleaks.toml)" = 10 && ! grep -q "es de VALOR y perdona" .gitleaks.toml && ! grep -qE "^\[allowlist\]|^\[\[allowlists\]\]" .gitleaks.toml && bats tests/secretos.bats && gitleaks detect --source . --config .gitleaks.toml --no-banner --redact'` → exit 0.

**Commit**
`git commit --only -m "docs(secretos): el comentario de gitleaks dice que no hay allowlist" -- .gitleaks.toml`

## Tarea final

`.superpowers/` está en `.gitignore` (`.gitignore:5`): `verificacion.txt` y `bloqueo.md` no se
commitean ni se borran.

0. `bash $S/verificar.sh drawio-kit-r2 final 'test -z "$(git status --porcelain --untracked-files=no)" && echo arbol-limpio'` → exit 0.
1. `bash $S/verificar.sh drawio-kit-r2 final 'set -o pipefail; bats tests/ | tee /dev/stderr | { ! grep -q "# skip"; }'` → exit 0, sin `# skip`.
2. `bash $S/verificar.sh drawio-kit-r2 final 'bash tests/e2e/respaldo_real.sh'` → salida con
   `archivos_restaurados_identicos=5`, `http_sin_credenciales=401`, `http_con_credenciales=200` y `OK`
   (Docker permitido solo aquí).
3. `bash $S/verificar.sh drawio-kit-r2 final 'python3 /home/cesar/ai-worktrees/scripts-agrupados/red-team-fuzzer . && /home/cesar/Dev/scripts/universal-pattern-detector --with-semgrep . && gitleaks detect --source . --config .gitleaks.toml --no-banner --redact && bash scripts/coolify-check.sh'` → exit 0.
4. `bash $S/verificar.sh drawio-kit-r2 final 'python3 -m py_compile scripts/*.py && ruff check --isolated --select E4,E7,E9,F scripts/restore.py'` → exit 0.
   (Medido hoy: `ruff check --isolated --select E4,E7,E9,F scripts/` da 2 errores preexistentes en
   `check_backup.py:7` y `configure.py:6`, fuera de alcance; `restore.py` está limpio y debe seguir
   así. El `ruff` sin `--isolated` hereda la config global del usuario con reglas extra y da 4
   avisos preexistentes en `restore.py`: no se usan como compuerta.) No aplica PHPStan ni tsc.

## Crítica Opus ronda 3 (10-dic): resolución

Las 3 objeciones ya estaban incorporadas (Python en columna 0 con `grep -qx`, `grep -i enlace` en ambos tests, rojo
de diagnóstico 2c, `py_compile` + `ruff --isolated` en la Tarea 2 y en la final). Al revisarlas el arquitecto encontró
que el filtro propuesto para el rojo 2b no invalidaba nada (`false && exit 1` sale 1): se reescribió con el código
real de bats y salida 0 ante sintaxis/import o falta de `age`. Menores: `! grep -qF -- "'-o'"` ya es la forma precisa.
Además, el arquitecto quitó el revert de `628224f` (antigua Tarea 1): es la propagación deliberada del contrato común
documentada en `~/Dev/reports/symlinks-respaldo-10dic.md` §8 (sha canónico comprobado); la Tarea 1 solo lo registra.

## Crítica Opus ronda 5 (10-dic, resellado): resolución

(1) sangría de los bloques de los pasos 4 y 5 explícita; (2) 2a cuenta exactamente dos líneas de cada import en
columna 0; (3) el «hoy es rojo» del segundo test va tras su bloque; (4) cambio deliberado (enlace a un `.env` válido
aborta con 5) declarado en aceptación. Además: los `git commit --only` llevan `-m` antes de `--`. Nota: la CI corre
gitleaks sin `--config` (`ci.yml:116`) y carga `.gitleaks.toml` de la raíz; la nota de la Tarea 4 no debe decir otra cosa.

## Crítica Opus ronda 4 (10-dic): resolución

Las 6 objeciones se aplicaron: (1) «## Docker permitido» incluye el `compose config` de `tests/deploy.bats:68`;
(2) `grep O_EXCL` y tercer test con `.env` directorio que cubre `FileExistsError`; (3) la escritura borra el `.env`
truncado si falla; (4) el rojo 2c borra su temporal con `trap` y `AGE_RECIPIENT` queda confirmado; (5) criterio
estructural con la cadena literal `'-o'`; (6) mensaje de `FileExistsError` veraz («existe y no es un archivo regular»).

## Fuera de alcance

- Push, PR, CI y merge (los hace el coordinador después de `revisar`).
- `docs/CONTRATO-RESPALDO.md` y el commit `628224f`: **trabajo ajeno aceptado** (propagación del contrato común,
  `~/Dev/reports/symlinks-respaldo-10dic.md` §8). No se revierte ni se edita.
- Despliegue en Coolify; el slug `coolify` (otro repo/ruta, `/home/cesar/Dev/hefesto-diagramas-drawio`).
- Cualquier otro archivo de `scripts/`, `deploy/`, `docs/` o `catalogo.yaml`.

PLAN_LISTO
