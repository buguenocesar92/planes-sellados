# rclone-kit-r2 — cerrar el kit hefesto-s3-gateway-rclone-gdrive: commitear el contrato firmado, catálogo y CI

Repo: `/home/cesar/Dev/ai-worktrees/integ-5dic/hefesto-s3-gateway-rclone-gdrive` (Hefesto-spa, remoto `origin`),
rama `feature/guards-firma-rclone`. Zona sensible (firma de respaldo, credenciales de Drive, CI): la PR queda
abierta a `develop` con CI verde y **sin merge**.

## Datos de cliente: no

## Diagnóstico

Medido el 2026-12-10 (`git -C <repo> status --short`, `git log --oneline -4`, y los tests corridos en local):

1. **Ronda anterior (`rclone-kit`, plan sellado el 9-dic con `ARQ_CRITICA_PLAN=0`).** Tareas 1 y 2 commiteadas
   (`2d6a8e9` guards; `fd6ad7f` scope mínima). `76e73e3` es la propagación del 9/10-dic (solo `certs/README.md`
   y `tests/firma_permisos.bats`). No hubo `revisar` (no hay `revision-*.md`): no hay objeciones de revisión que
   heredar.
2. **Tarea 3 de la ronda anterior verificada en verde pero SIN commitear** (`rclone-kit/verificacion.txt:58-61`
   rojo exit=1 y `:62-85` verde exit=0). Siguen en el árbol:
   - `M scripts/backup.py` (age directo, `AGE_RECIPIENT` en `scripts/backup.py:54-55`, aborto código 5),
   - `M scripts/check_backup.py`, `M scripts/restore.py` (`O_EXCL|O_NOFOLLOW` en `scripts/restore.py:45`),
   - `M tests/contrato_respaldo.sh`, `?? scripts/respaldo_comun.py` (50 líneas), `?? scripts/respaldo_firma.py`,
   - `?? certs/respaldo-firma.pub`: hoy es un **marcador sin clave** (`certs/respaldo-firma.pub:1-36`, solo comentarios `#`,
     ni PEM ni base64). Sin la clave pública de producción `material_publico()` sale con código 5
     (`scripts/respaldo_firma.py:97-100`): el kit no puede verificar respaldos en producción hasta que el operador la
     instale. Además sus líneas 8-13 copian el procedimiento `openssl genpkey ... -out` **sin** `umask 077`, la ventana
     que `76e73e3` corrigió en `certs/README.md`.
   - `M .gitignore`: el diff (`git diff .gitignore`) añade solo `__pycache__/` y `*.pyc`; `.superpowers/` (`.gitignore:12-13`)
     ya estaba commiteado.
   - `scripts/respaldo_firma.py:28` y `tests/firma_permisos.bats:4` citan `docs/CONTRATO-RESPALDO.md`, que no existe en
     este repo: el procedimiento real está en `certs/README.md`.
   - Deuda aceptada (no se toca en este plan, el archivo es copia byte a byte de la propagación): el fallback de
     `_error` en `scripts/respaldo_firma.py:69-75` importa `respaldo_contrato.RespaldoError`, que no existe en este kit;
     siempre cae en `ErrorFirma`, que `check_backup.py:55-56` traduce a su código. Se cubre con un test de la Tarea 1.
   Hoy `bash tests/contrato_respaldo.sh` → `OK: respaldo cifrado con age, firmado, restaurado identico; alterado,
   sin firma, destino ocupado y symlink rechazados.` rc=0.
3. **Propagación de hoy (10-dic 11:18–11:24, otra sesión ya terminada)** del arreglo de permisos explícitos:
   `scripts/respaldo_firma.py:51-52` (`PERMISO_ENVOLTURA = 0o444`, `PERMISO_TEMPORAL = 0o600`), `:132,151,153,155`
   (`os.chmod` de los temporales), `:226-230` (`os.fchmod` de la envoltura) y `M tests/firma_permisos.bats`
   (+ caso «el script no escribe ficheros con el modo heredado del umask», + skip si `certs/README.md` no documenta
   `genpkey`, y la aserción del caso «no genera claves» endurecida a `[ "$output" = "0" ]`). Contexto:
   `/home/cesar/Dev/reports/clave-firma-permisos-10dic.md`. Hoy `bats tests/firma_permisos.bats` → 3/3 ok.
   Es trabajo ajeno y válido: se conserva y se commitea, no se descarta.
4. **`.github/workflows/ci.yml` modificado sin commitear** y hoy **rompería el CI**: `ci.yml:59` corre
   `bats tests/guards.bats tests/scope_y_secretos.bats tests/catalogo.bats`, y `tests/catalogo.bats` **no existe**
   (`ls tests/` = contrato_respaldo.sh, firma_permisos.bats, guards.bats, scope_y_secretos.bats). Además el paso de
   instalación se movió antes del render e instala `bats`; añade `concurrency`, `timeout-minutes: 30` y
   `persist-credentials: false`. `tests/firma_permisos.bats` no corre en CI (falta en `ci.yml:59`).
5. **Tarea 4 de la ronda anterior no empezada.** `catalogo.yaml` (46 líneas) no tiene `id`, `categoria`,
   SPDX (`software_terceros:` en `catalogo.yaml:19-23` solo trae `licencia: MIT`), ni la firma Ed25519 en
   `respaldo:` (`catalogo.yaml:34-38`, que aún dice «cifrado con SOPS/age», ya falso: el artefacto es age directo),
   ni `datos_personales`/Ley 21.719. El estado de Coolify está fechado el 6-dic (`catalogo.yaml:39-42`).
   `deploy/README.md` (18 líneas) no menciona la clave pública de firma ni `AGE_RECIPIENT`.
6. `origin/develop` (`18960e8`) es ancestro de la base `1502037` (`origin/main`): la rama queda al día con develop.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es commitear trabajo ya verificado y completar datos de catálogo y
  documentación reutilizando los patrones del ecosistema (receta única, contrato de respaldo, guard por subproceso);
  no hay 3 casos de variación ni acoplamiento probado que un patrón resuelva.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda evidencia con `bash $S/verificar.sh rclone-kit-r2 <N|final> [--rojo] '<cmd>'`,
  corrida con `env -C <repo>` (nunca `cd`). `verificacion.txt` es de solo anexar: no se edita a mano.
- TDD: cuando la tarea crea un test nuevo, primero `--rojo` (debe fallar), luego el código, luego verde.
- Un commit por tarea con `git -C <repo> commit --only -- <rutas>` y el mensaje literal dado. Mensajes en español,
  **sin** `Co-Authored-By` ni ninguna atribución a IA, sin `--no-verify`, sin `*_OMITIR`.
- Prohibido: `git reset --hard`, `git stash`, `git checkout -- <archivo>`, borrar ramas o worktrees, force-push,
  `SKIP_PREPUSH`, subir `CARGA_MAX`, tocar `.superpowers/` salvo vía `verificar.sh`.
- Docker: solo lo de `## Docker permitido`.
- No borres ni reviertas cambios ajenos del árbol. Si un test resulta contradictorio con el plan, o un archivo
  difiere de lo descrito en el Diagnóstico, **para y reporta** (escribe `bloqueo.md` en el slug) en vez de improvisar.
- No hagas push, PR ni merge: eso lo hace el arquitecto.

## Tarea 1 — Commitear el contrato de respaldo firmado (Tarea 3 de la ronda anterior + propagación de permisos)

**Pasos:**
1. Comprueba que el árbol coincide con el Diagnóstico 2 y 3: `git -C <repo> status --short` lista 7 `M` + 3 `??`
   (`ci.yml` incluido: se commitea en la Tarea 3, no aquí). `git diff .gitignore` debe añadir **solo** las dos líneas
   `__pycache__/` y `*.pyc` (hoy `.gitignore:10-11`) y no quitar ninguna; si hay otra cosa, `bloqueo.md` y PARA.
2. Comprueba que `certs/respaldo-firma.pub` es un marcador (solo comentarios; `certs/respaldo-firma.pub:24` trae un
   `-----BEGIN PUBLIC KEY-----` **dentro de un comentario**, que no cuenta), con el mismo criterio que
   `material_publico()` (`scripts/respaldo_firma.py:95`):
   `bash $S/verificar.sh rclone-kit-r2 1 'test -z "$(grep -vE "^[[:space:]]*(#|$)" certs/respaldo-firma.pub)"'` (exit 0)
   y `bash $S/verificar.sh rclone-kit-r2 1 '! grep -vE "^[[:space:]]*#" certs/respaldo-firma.pub | grep -qE "PRIVATE|AGE-SECRET-KEY"'` (exit 0).
   Si el segundo falla (material privado): PARA y reporta.
3. Primero el test nuevo, en rojo. Añade a `tests/firma_permisos.bats` el caso
   `@test "la clave publica no documenta genpkey sin umask"` con cuerpo
   `run grep -c genpkey "$RAIZ/certs/respaldo-firma.pub"; [ "$output" = "0" ] || { echo "certs/respaldo-firma.pub documenta genpkey: usar certs/README.md"; return 1; }`
   y regístralo: `bash $S/verificar.sh rclone-kit-r2 1 --rojo 'bats -f "genpkey sin umask" tests/firma_permisos.bats'`.
4. En `certs/respaldo-firma.pub` reemplaza las líneas 8-14 (el paso «1.» con `openssl genpkey` y la línea vacía) por
   exactamente: `#   1. El operador genera el par de claves UNA vez, OFFLINE, siguiendo certs/README.md (la privada nace en 0600, con umask 077).`
   y conserva las líneas 15-36 tal cual. No copies comandos. El archivo sigue siendo solo comentarios (marcador).
   Después vuelve a correr los dos comandos del paso 2 y además
   `bash $S/verificar.sh rclone-kit-r2 1 'test "$(wc -l < certs/respaldo-firma.pub)" -eq 30'` (36 − 7 + 1).
5. Antes de editar, registra el rojo: `bash $S/verificar.sh rclone-kit-r2 1 --rojo '! grep -rn "CONTRATO-RESPALDO" scripts tests certs'`
   (hoy falla: `scripts/respaldo_firma.py:28` y `tests/firma_permisos.bats:4` la citan). Luego cambia la referencia `docs/CONTRATO-RESPALDO.md` por `certs/README.md` en `scripts/respaldo_firma.py:28` y en
   `tests/firma_permisos.bats:4` (solo comentarios; sin cambio de comportamiento).
6. Verifica (el rojo del contrato ya está en `rclone-kit/verificacion.txt:58-61` y el código ya existe):
   - `bash $S/verificar.sh rclone-kit-r2 1 'bash tests/contrato_respaldo.sh | tee /dev/stderr | grep -q "^OK: respaldo cifrado con age"'`
   - `bash $S/verificar.sh rclone-kit-r2 1 'bats tests/firma_permisos.bats'`
   - `bash $S/verificar.sh rclone-kit-r2 1 'python3 -m py_compile scripts/backup.py scripts/check_backup.py scripts/restore.py scripts/respaldo_comun.py scripts/respaldo_firma.py'`
   - `bash $S/verificar.sh rclone-kit-r2 1 '! grep -rn "CONTRATO-RESPALDO" scripts tests certs'`
   - Añade a `tests/firma_permisos.bats` el caso `@test "sin clave publica real check_backup sale con codigo 5 y sin traza"`
     con este cuerpo literal (carpetas hermanas: el almacén no puede estar dentro del respaldo, `respaldo_firma.py:271`):
     ```bash
     d="$BATS_TEST_TMPDIR/respaldo"; a="$BATS_TEST_TMPDIR/almacen"; pub="$BATS_TEST_TMPDIR/pub"
     mkdir -p "$d" "$a"; touch "$d/COMPLETED"
     printf '{"backup_id":"x","envoltura":{"backup_id":"x"}}' > "$d/manifest.json"
     printf '{"firma":"AAAA"}' > "$a/x.envol.json"
     printf '# solo comentarios\n' > "$pub"
     run env -u RESPALDO_FIRMA_LLAVE RESPALDO_FIRMA_CLAVE_PUBLICA="$pub" RESPALDO_FIRMA_DIR="$a" python3 "$RAIZ/scripts/check_backup.py" "$d"
     [ "$status" -eq 5 ]
     [[ "$output" == *"clave publica fijada esta vacia"* ]]
     [[ "$output" != *Traceback* ]]
     ```
     La aserción del mensaje ata el 5 a la clave: sin `COMPLETED` sale 2 (`check_backup.py:41-43`), sin
     `RESPALDO_FIRMA_DIR` sale 5 por el almacén (`respaldo_firma.py:206-210`), sin `<id>.envol.json` sale 6.
     Medido por el arquitecto con este fixture (fuera del repo): `ERROR: La clave publica fijada esta vacia (...)`, rc=5.
     Es test de **caracterización** (verde desde el inicio, sin `--rojo`); su control de que discrimina:
     `bash $S/verificar.sh rclone-kit-r2 1 'T=$(mktemp -d); mkdir -p "$T/r" "$T/a"; touch "$T/r/COMPLETED"; printf "{\"backup_id\":\"x\",\"envoltura\":{\"backup_id\":\"x\"}}" > "$T/r/manifest.json"; printf "# c\n" > "$T/pub"; o=$(env -u RESPALDO_FIRMA_DIR RESPALDO_FIRMA_CLAVE_PUBLICA="$T/pub" python3 scripts/check_backup.py "$T/r" 2>&1); rc=$?; rm -rf "$T"; echo "$o"; test $rc -eq 5 && ! grep -q "clave publica fijada esta vacia" <<<"$o"'`
     (sin almacén también sale 5, pero **sin** el mensaje de la clave: la aserción del mensaje es la que discrimina).
     Verde con `bats tests/firma_permisos.bats`.
7. Commit (rutas exactas):
   `git -C <repo> commit --only -- scripts/backup.py scripts/check_backup.py scripts/restore.py scripts/respaldo_comun.py scripts/respaldo_firma.py tests/contrato_respaldo.sh tests/firma_permisos.bats certs/respaldo-firma.pub .gitignore`
   (antes `git -C <repo> add` de los tres archivos nuevos).

**Tests de aceptación** (todos ya existen; son regresión, verdes hoy):
- `tests/contrato_respaldo.sh`: artefacto con cabecera `age-encryption.org/v1`; sin receptor aborta con código 5 sin
  dejar nada; ciclo respaldo→comprobación→borrado→restauración con sha256 idéntico; alterado rechazado; sin firma
  rechazado; destino ocupado → código 5; symlink no seguido. Salida final literal empieza por `OK: respaldo cifrado con age`.
- `tests/firma_permisos.bats`: `ok 1 el procedimiento del contrato deja la clave privada en 0600 desde el primer byte`,
  `ok 2 el script del kit no genera ninguna clave privada`, `ok 3 el script no escribe ficheros con el modo heredado del umask`
  (regresión, verdes hoy), `ok 4 la clave publica no documenta genpkey sin umask` (ROJO hoy) y
  `ok 5 sin clave publica real check_backup sale con codigo 5 y sin traza` (caracterización, con su control).
- Sin referencias a `docs/CONTRATO-RESPALDO.md` en `scripts`, `tests` ni `certs`.

**Verificación:** los dos comandos del paso 2, el `wc -l` del paso 4, el rojo del paso 5, los cuatro del paso 6, el
control del caso 5 y `bats tests/firma_permisos.bats` (5/5 ok), todos con el exit esperado.

**Commit:** `respaldo: manifiesto firmado con Ed25519, artefacto age, restauración exclusiva y permisos explícitos`

## Tarea 2 — Catálogo del portal completo y estado de despliegue verificado hoy

**Pasos:**
1. Escribe primero `tests/catalogo.bats` (nuevo) con los casos de abajo y regístralo en rojo:
   `bash $S/verificar.sh rclone-kit-r2 2 --rojo 'bats tests/catalogo.bats'` (debe fallar: hoy faltan `id`, SPDX, firma y Ley 21.719).
2. **No consultes Coolify** (el token no debe quedar al alcance del constructor). La consulta la hizo el arquitecto el
   2026-12-10, en solo lectura, con `COOLIFY_URL=http://10.77.0.1:8000 COOLIFY_PEER_WG=10.77.0.1
   COOLIFY_PEER_WG_DISPOSITIVO=contabo bash scripts/estado-coolify.sh s3-gateway-rclone`. Resultado literal:
   `Aplicaciones en el panel: 0` · `Aplicaciones que coinciden con 's3-gateway-rclone': ninguna` ·
   `Estado: el kit NO esta dado de alta en Coolify.` · `rc=3`. Usa ese dato.
3. Edita `catalogo.yaml` conservando las claves existentes (`kit`, `drive`, `recipe`, `pendientes`) y añadiendo/corrigiendo:
   - `id: hefesto-s3-gateway-rclone-gdrive`, `categoria: almacenamiento`;
   - en cada entrada de `software_terceros`: `spdx: MIT` (rclone) y `version: latest` (fijarla sigue en `pendientes`);
   - `respaldo:` corrige `que:` a «rclone.conf cifrado con age (fichero age-encryption.org/v1)», y añade
     dentro de `respaldo:` este bloque literal (2 espacios de sangría bajo `respaldo:`):
     ```yaml
       firma:
         algoritmo: Ed25519
         clave_publica: certs/respaldo-firma.pub
         estado: clave_publica_pendiente
         privada: fuera del repositorio
         almacen: aparte del directorio de respaldo
       ensayo:
         script: tests/contrato_respaldo.sh
         fecha: "2026-12-10"
         resultado: "OK (cifrado age, firmado, restaurado idéntico; alterado, sin firma, destino ocupado y symlink rechazados)"
     ```
   - `recipe.orden` primer ítem (`catalogo.yaml:29`): «instalar rclone.conf en el host con permisos 600, fuera del
     repositorio; su respaldo va cifrado con age (scripts/backup.py)» (sin «SOPS»);
   - `pendientes:` añade «instalar la clave pública de producción en certs/respaldo-firma.pub; sin ella backup, check_backup y
     restore salen con código 5» y «rechazar el override de la clave pública fuera de pruebas (respaldo_firma.py:81-83)»;
   - **no toques** `drive.scope: drive.file` (`catalogo.yaml:8`), `estado:` de primer nivel (`catalogo.yaml:5`) ni `url: null` (`:6`); `coolify.estado: no_desplegado`;
     `coolify.verificado: "2026-12-10: 0 aplicaciones en el panel; el kit no esta dado de alta (rc_estado=3)"`
     — solo fecha, número de aplicaciones y código; nunca nombres, uuid ni fqdn;
   - `datos_personales:` explicando que los ficheros que mueve el gateway pueden contener datos de personas
     (Ley 21.719): cifrado en reposo con rclone crypt, scope mínima, sin copias en el repo.
4. Actualiza `deploy/README.md`, sección «Orden en Coolify»: el paso 1 (`deploy/README.md:5-6`) pasa a «rclone.conf en
   el host con permisos 600, fuera del repositorio; su respaldo va cifrado con age (scripts/backup.py)», sin «SOPS»; y
   añade pasos para instalar la clave pública en `certs/respaldo-firma.pub` con esta frase literal: `la clave
   versionada es la de producción; el host no debe definir la variable de override de la clave pública (ver
   certs/README.md)` (**no** nombres `RESPALDO_FIRMA_CLAVE_PUBLICA`: hoy `scripts/respaldo_firma.py:81-83` la acepta en
   cualquier entorno, así que quien controle el entorno del cron podría cambiar la clave de confianza), definir `AGE_RECIPIENT`, `RESPALDO_FIRMA_LLAVE` (ruta de la
   privada, fuera del repo) y `RESPALDO_FIRMA_DIR` (almacén de firmas, aparte del directorio de respaldo) — solo
   nombres, sin valores —, y guardar la clave privada de
   firma fuera del repo y del almacén de respaldo siguiendo `certs/README.md` (por referencia, sin copiar comandos).
5. Verde: `bash $S/verificar.sh rclone-kit-r2 2 'bats tests/catalogo.bats'` y regresión
   `bash $S/verificar.sh rclone-kit-r2 2 'bats tests/scope_y_secretos.bats'` (su caso 4, «el catalogo anota la scope minima de Drive», `tests/scope_y_secretos.bats:43-49`, lee `catalogo.yaml`).

**Tests de aceptación** (`tests/catalogo.bats`). Regla de escritura (como `tests/scope_y_secretos.bats:20-26`): cada
aserción va en su propia línea con `run ...` seguido de `[ "$status" -eq 0 ]` o `[ "$status" -ne 0 ]`; **nunca** `! cmd`
ni `a && b` en medio de un test (bats no los cuenta). Cabecera literal:
```bash
RAIZ="$(cd "$(dirname "${BATS_TEST_FILENAME}")/.." && pwd)"
bloque() { awk -v k="$1" '$0 ~ "^"k":"{f=1;next} f && /^[a-z_]+:/{f=0} f' "$RAIZ/catalogo.yaml"; }
```
Las funciones (`bloque`) no existen dentro de `run bash -c`: usa `run bloque X` y luego `run grep -Eq '<re>' <<< "$output"`.
Se permiten `[ ]`/`[[ ]]` como aserciones en línea propia; se prohíben `! cmd` y `a && b`. Casos:
- `el catalogo declara id y categoria` (ROJO): `run grep -Eq '^id: hefesto-s3-gateway-rclone-gdrive$' "$RAIZ/catalogo.yaml"`; `[ "$status" -eq 0 ]`; `run grep -Eq '^categoria: ' "$RAIZ/catalogo.yaml"`; `[ "$status" -eq 0 ]`.
- `cada software de terceros lleva SPDX` (ROJO): `n=$(bloque software_terceros | grep -cE '^\s+- nombre: ' || true)`; `s=$(bloque software_terceros | grep -cE '^\s+spdx: MIT$' || true)`; `[ "$n" -ge 1 ]`; `[ "$n" -eq "$s" ]` (cuatro líneas separadas).
- `el respaldo declara la firma Ed25519 y su ensayo` (ROJO): `run bloque respaldo`; `r="$output"`; `run grep -Eq '^\s+algoritmo: Ed25519$' <<< "$r"`; `[ "$status" -eq 0 ]`; `[[ "$r" == *certs/respaldo-firma.pub* ]]`; `run grep -Eq '^\s+ensayo:$' <<< "$r"`; `[ "$status" -eq 0 ]`; `[[ "$r" == *2026-12-10* ]]`.
- `el catalogo es YAML valido` (regresión): `run python3 -c 'import sys,yaml; yaml.safe_load(open(sys.argv[1]))' "$RAIZ/catalogo.yaml"`; `[ "$status" -eq 0 ]` (PyYAML 6.0.3 en local; en el CI lo instala la Tarea 3 con `python3-yaml`).
- `el respaldo ya no dice SOPS` (ROJO): `run bloque respaldo`; `[[ "$output" != *SOPS* ]]`.
- `la receta ya no dice SOPS` (ROJO): `run bloque recipe`; `[[ "$output" != *SOPS* ]]`; `run grep -q SOPS "$RAIZ/deploy/README.md"`; `[ "$status" -ne 0 ]`.
- `la clave publica pendiente esta declarada` (ROJO): `if [ -z "$(grep -vE '^[[:space:]]*(#|$)' "$RAIZ/certs/respaldo-firma.pub")" ]; then` `run bloque respaldo`; `run grep -Eq '^\s+estado: clave_publica_pendiente$' <<< "$output"`; `[ "$status" -eq 0 ]`; `run bloque pendientes`; `[[ "$output" == *certs/respaldo-firma.pub* ]]`; `else` `run bloque respaldo`; `run grep -Eq 'estado: clave_publica_pendiente' <<< "$output"`; `[ "$status" -ne 0 ]`; `fi`. Debe salir `not ok` en el `--rojo`: si sale `ok` en rojo, el test está mal.
- `no declara despliegue que no existe` (regresión, VERDE hoy): `run grep -Eq '^url: null$' "$RAIZ/catalogo.yaml"`; `[ "$status" -eq 0 ]`; `run bloque coolify`; `run grep -Eq '^\s+estado: no_desplegado$' <<< "$output"`; `[ "$status" -eq 0 ]`.
- `el estado de despliegue esta verificado hoy` (ROJO): `run bloque coolify`; `run grep -Eq '^\s+verificado: .*2026-12-10' <<< "$output"`; `[ "$status" -eq 0 ]`.
- `el catalogo no lista apps ajenas de Coolify` (regresión): `run grep -Eiq 'uuid|fqdn' "$RAIZ/catalogo.yaml"`; `[ "$status" -ne 0 ]`; `run bash -c "grep -v '^ *fuente: https://github.com/' '$RAIZ/catalogo.yaml' | grep -Eq '[0-9a-f]{8}-[0-9a-f]{4}-|https?://'"`; `[ "$status" -ne 0 ]`.
- `menciona datos personales y la Ley 21.719` (ROJO): `run grep -Eq '^datos_personales:' "$RAIZ/catalogo.yaml"`; `[ "$status" -eq 0 ]`; `run grep -q '21.719' "$RAIZ/catalogo.yaml"`; `[ "$status" -eq 0 ]`.
- `el README de despliegue explica la clave publica y el receptor age` (ROJO): `run grep -q 'respaldo-firma.pub' "$RAIZ/deploy/README.md"`; `[ "$status" -eq 0 ]`; `run grep -q AGE_RECIPIENT "$RAIZ/deploy/README.md"`; `[ "$status" -eq 0 ]`; `run grep -q RESPALDO_FIRMA_LLAVE "$RAIZ/deploy/README.md"`; `[ "$status" -eq 0 ]`; `run grep -q RESPALDO_FIRMA_DIR "$RAIZ/deploy/README.md"`; `[ "$status" -eq 0 ]`; `run grep -q RESPALDO_FIRMA_CLAVE_PUBLICA "$RAIZ/deploy/README.md"`; `[ "$status" -ne 0 ]`; `run grep -q 'certs/README.md' "$RAIZ/deploy/README.md"`; `[ "$status" -eq 0 ]`; `run grep -q genpkey "$RAIZ/deploy/README.md"`; `[ "$status" -ne 0 ]`; `run grep -q 'no debe definir la variable de override' "$RAIZ/deploy/README.md"`; `[ "$status" -eq 0 ]`; `run bloque pendientes`; `[[ "$output" == *override* ]]`.
- `ningun secreto en el catalogo` (regresión): `run grep -Eq 'GOCSPX-|ya29\.|PRIVATE KEY|AGE-SECRET-KEY' "$RAIZ/catalogo.yaml"`; `[ "$status" -ne 0 ]`.

**Verificación:** `bats tests/catalogo.bats` exit=0 y `bats tests/scope_y_secretos.bats` exit=0.

**Commit:** antes `git -C <repo> add tests/catalogo.bats`; luego
`catalogo: id, SPDX, firma Ed25519 del respaldo, datos personales y estado de Coolify verificado el 10-dic`
(rutas: `catalogo.yaml deploy/README.md tests/catalogo.bats`).

## Tarea 3 — CI: commitear el workflow y que corra todas las suites del kit

**Pasos:**
0. Antes de editar, registra el rojo: `bash $S/verificar.sh rclone-kit-r2 3 --rojo 'grep -q "tests/firma_permisos.bats" .github/workflows/ci.yml'`
   (hoy falla: `ci.yml:59` no lo cita).
1. Edita `.github/workflows/ci.yml:59` para que el paso «Guards de destino, scope minima y catalogo» corra
   `bats tests/guards.bats tests/scope_y_secretos.bats tests/catalogo.bats tests/firma_permisos.bats`
   (renombra el paso a «Guards, scope minima, catalogo y permisos de la firma»), y en `ci.yml:33` cambia
   `sudo apt-get install -y --no-install-recommends age bats` por `sudo apt-get install -y --no-install-recommends age bats python3-yaml`
   (única excepción a «no toques el resto»: el caso `el catalogo es YAML valido` necesita PyYAML). No toques el resto del diff ya
   presente (instalación movida, `concurrency`, `timeout-minutes`, `persist-credentials: false`): se conserva.
2. No añadas ningún secreto, ni `pull_request_target`, ni `permissions` más amplios que `contents: read`.
3. Verifica:
   - `bash $S/verificar.sh rclone-kit-r2 3 'taskset -c 0-3 actionlint .github/workflows/ci.yml'` (`actionlint` está
     instalado en `~/.local/bin/actionlint`; `taskset` evita el cuelgue conocido con 72 núcleos). Si fallara por
     entorno, escribe el motivo en `bloqueo.md` y no des el paso por cumplido.
   - `bash $S/verificar.sh rclone-kit-r2 3 'grep -q "tests/firma_permisos.bats" .github/workflows/ci.yml && grep -q "tests/catalogo.bats" .github/workflows/ci.yml && grep -q "persist-credentials: false" .github/workflows/ci.yml && grep -q "age bats python3-yaml" .github/workflows/ci.yml && ! grep -q "pull_request_target" .github/workflows/ci.yml'`
   - `bash $S/verificar.sh rclone-kit-r2 3 'for f in $(grep -oE "tests/[a-z_]+\.(bats|sh)" .github/workflows/ci.yml | sort -u); do test -f "$f" || { echo "falta $f"; exit 1; }; done'`
     (todo test citado por el CI existe: es lo que hoy rompe `ci.yml:59`).

**Tests de aceptación:** el rojo del paso 0 y los tres comandos del paso 3 en verde.

**Commit:** `ci: instala bats, corre guards, catálogo y permisos de la firma, sin credenciales persistidas y con timeout`
(ruta: `.github/workflows/ci.yml`).

## Tarea final

Todas con `bash $S/verificar.sh rclone-kit-r2 final '<cmd>'` desde la raíz del repo:
1. `cmp docker-compose.yml deploy/compose.yaml`
2. `bats tests/guards.bats tests/scope_y_secretos.bats tests/catalogo.bats tests/firma_permisos.bats`
3. `bash tests/contrato_respaldo.sh`
4. `python3 -m py_compile scripts/*.py`
5. `shellcheck -S warning -x scripts/*.sh tests/*.sh`
6. `gitleaks detect --source . --no-banner --redact`
7. `red-team-fuzzer .`
8. `universal-pattern-detector --with-semgrep .`
9. `test -z "$(git status --porcelain)"` (todo commiteado; `.superpowers/` y `__pycache__/` están ignorados). Si
   muestra algo (p. ej. `backups/`, que `scripts/backup.py:120` crea si se corre sin destino y no está ignorado):
   `bloqueo.md` con la lista y PARA; **no** lo borres ni lo commitees.

Si 6, 7 u 8 salen con 1 (hallazgo alto o fuga): escribe `bloqueo.md` en el slug con el hallazgo (**sin valores**) y PARA.
No edites `.gitleaksignore` ni reescribas historial (el commit 88713033 es conocido y ya está documentado).
El arquitecto añade después, tras el push y la PR, `bash $S/ci-github.sh --repo Hefesto-spa/hefesto-s3-gateway-rclone-gdrive`.

## Docker permitido

Alcance EXACTO y único: `docker compose config` (render, sin `up`, sin `pull`, sin `run`) sobre `docker-compose.yml` y
`deploy/compose.yaml` del propio kit, que es lo que invoca `scripts/coolify-check.sh` dentro de `tests/guards.bats`.
Ningún contenedor, imagen, volumen ni red; nada ajeno.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica de Opus (`consultas.log`: 14:46, 14:48, 14:50 y las dos de este lote). Las 8 objeciones de la
ronda 5 quedaron **resueltas en el plan** antes de sellar; se sella con `ARQ_CRITICA_PLAN=0` por el tope de rondas.
El revisor comprueba:
1. Fixture literal del caso 5 de `firma_permisos.bats` (medido: rc=5 con «La clave publica fijada esta vacia») y su
   control (sin almacén sale 5 **sin** ese mensaje).
2. `ok 5` en los tests de aceptación y en la verificación de la Tarea 1.
3. `python3-yaml` en `ci.yml:33` (Tarea 3) y su grep.
4. Criterio exacto de `git diff .gitignore`.
5. Rojo registrado antes de cambiar `CONTRATO-RESPALDO`.
6. **Seguridad (documentada, no corregida aquí):** `RESPALDO_FIRMA_CLAVE_PUBLICA` se acepta en cualquier entorno
   (`respaldo_firma.py:81-83`). El README lo prohíbe en el host y `pendientes:` lo anota; corregir el código queda
   fuera porque el archivo es copia byte a byte de la propagación de flota (se corrige en todos los kits a la vez).
   Es menor **para este plan**; para el producto es una decisión pendiente de César.
7. `deploy/README.md` cita `certs/README.md` y no copia `genpkey`: en el test.
8. Árbol sucio al cierre → `bloqueo.md`, sin borrar ni commitear.

## Fuera de alcance

- Desplegar o dar de alta el kit en Coolify/Contabo; push, PR y merge (los hace el arquitecto; la PR queda sin merge por zona sensible).
- Fijar `rclone/rclone:latest` por versión o digest; rotar las claves crypt del commit 88713033.
- Tocar `src/s3Client.ts`, `scripts/init-buckets.sh`, `scripts/pack-monthly-logs.sh`, `scripts/configurar-y-desplegar-contabo.sh`,
  los guards versionados (`tls_destino.sh`, `verificar_base_de_datos.sh`, `estado-coolify.sh`, `coolify-check.sh`).
- Reescribir historial o `.gitleaksignore`.

PLAN_LISTO
