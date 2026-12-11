# Plan r2 · hefesto-facturacion-chile-libredte · cierre de la revisión 1 del kit LibreDTE (`libredte-kit-r2`)

Repo: `/home/cesar/ai-worktrees/hefesto-facturacion-chile-libredte-libredte-kit`, rama `feature/minimax-libredte-kit`
(HEAD `67ef0c8`, base `origin/main` = `22aebd1`; el remoto no tiene `develop`). Arquitecto: Claude Opus (carril c04, 10-dic).
Constructor: `implementador-tdd` (Sonnet). Zona sensible: datos personales (RUT de contribuyentes) y respaldo cifrado.

## Datos de cliente: no

## Diagnóstico

Ronda anterior: plan `libredte-kit` (5 tareas, sellado con `ARQ_CRITICA_PLAN=0`). Hoy se registraron la Tarea 4
(`bats tests/Dev/catalogo.bats`, 7/7 ok) y una final (10 suites bats, gitleaks, red-team-fuzzer, universal-pattern-detector:
todo exit 0). `revision-1.md` (Opus, 10-dic) dio **CAMBIOS** con 9 objeciones. Medido hoy y resolución de cada una:

1. `tests/Dev/backup_restore.bats:96-101`: el test «la auditoria y el informe no llevan el RUT» hace
   `grep -rF '19666666-6' "$RAIZ/logs" "$RAIZ/restore-report.json" 2>/dev/null` sobre archivos que **ningún paso crea**.
   `grep` sale 2 y `[ "$status" -ne 0 ]` lo da por bueno: pasa siempre. → **Tarea 1**.
2. `tests/ensayo-restauracion.sh:275-279` (paso 9): `grep -qF … 2>/dev/null` con los archivos ausentes no entra al `if`.
   → **Tarea 2**, paso 5.
3. `tests/ensayo-restauracion.sh:268-273` (paso 8 del script): tras `RC=5` no comprueba que el destino siga intacto.
   → **Tarea 2**, paso 4.
4. `tests/ensayo-restauracion.sh:206-213`: solo inserta el contribuyente; el plan anterior pedía también un DTE. → **Tarea 2**, pasos 2 y 3.
5. `tests/Dev/coolify-check.bats:18-45`: `[ "$status" -ne 0 ]` también pasa si el checker cae antes de llamar al
   verificador (render de compose, falta `jq`, etc.). `scripts/coolify-check.sh:189-196` llama al verificador y sale 1 si
   falla (no propaga el código). → **Tarea 3**. Decisión del arquitecto: **no** se cambia el código del checker (se conserva
   `exit 1`, igual que en los kits hermanos); el test exige que el verificador **se haya llamado** (marca en disco) y `status == 1`.
6. Falta en `verificacion.txt` el `python3 -m py_compile …` del comando de la Tarea 3 anterior. → **Tarea 4**.
7. Falta la ejecución de `scripts/estado-coolify.sh` que respalda `catalogo.yaml:66-82` («el panel responde 0
   aplicaciones»). Medido hoy: `ip route get 10.77.0.1` → `dev contabo`; el token vive en `~/.config/coolify/token` (0600).
   → **Tarea 4**.
8. Falta el log del job `setup` con `==> Listo: LibreDTE Slim`. El ensayo ya corre `setup` (línea 201) pero tira la
   salida a `/dev/null`. → **Tarea 2**, paso 1.
9. Las guardas difieren de los sha256 del plan anterior porque el commit `0a660f9` las subió al canon vigente. Medido hoy:
   `tls_destino.sh` = `c075b94c…` = `hefesto-boveda-vaultwarden-sqlite/scripts/tls_destino.sh`;
   `verificar_base_de_datos.sh` = `64e11e5d…` = el mismo kit hermano; `estado-coolify.sh` = `46dbfa08…`, que es el de
   **24** copias en los kits (`hefesto-traducciones-libretranslate` sigue con el viejo `aef98d29…`, 4 copias). Se acepta
   el canon `46dbfa08…` y se registra la evidencia. → **Tarea 4**.

Crítica de Opus a la primera versión de este plan (`critica-plan.md`, 13 objeciones) y cómo se resuelve cada una:
1. Origen con RUT fuerza `bloqueo.md` (`respaldo_contrato.py:351-369` vuelca `**campos`): **opción a**. El `origen` del
   test es la forma real que crea `backup.py` (`/respaldos/libredte-20261210T000000000000Z`, `backup.py:150` usa
   `%Y%m%dT%H%M%S%fZ`, con microsegundos), sin RUT. El test afirma que el
   contrato no añade al log datos que no recibió; la prueba de punta a punta (RUT de un dato restaurado que no aparece en
   los logs) es la Tarea 2, paso 5, con datos reales. No se toca el contrato compartido.
2. Argumentos ambiguos: la Tarea 1 copia literalmente las dos llamadas, cada una con los suyos.
3. Un `skip` del `setup()` del bats daría verde: el verde exige que la salida no tenga `# skip`, y el sandbox usa `"$TMP/kit-rut"` como el resto del archivo.
4. El destino ocupado podía «sobrescribirse» con lo mismo: se **marca** el destino antes de relanzar y se exige que la marca sobreviva.
5. `<tabla>/<fk>/<pk>` sin resolver: procedimiento literal de descubrimiento con `--conservar` y limpieza explícita (Tarea 2, paso 2); ruta de `reporte.md` fijada.
6. Línea de `setup`: es la **202**.
7. `valkey/valkey:9.2-alpine` se añade a «Docker permitido».
8. Tarea 3: no se copia nada más; `git -C "$tmp" init -q` **obligatorio** en los dos tests; limpieza con `BATS_TEST_TMPDIR`.
9. El mensaje está en `coolify-check.sh:191`.
10. Mutación: solo el test 1 con `--filter` y se exige `not ok 1`; el script de mutación va completo en el plan.
11. `estado-coolify.sh`: se exige `rc=3` **y** `Aplicaciones en el panel: 0`, en un comando que sale 0.
12. `web` y `caddy` healthy: la evidencia vieja usó un override de `/tmp` y `compose.yaml` cambió después
    (`git log d7ca02f..HEAD -- compose.yaml config/` → `5c5eb2d`, `0a660f9`). Se renueva dentro del ensayo (Tarea 2, paso 1b).
13. La final vuelve a demostrar que el ensayo corrió sobre el estado final: `git diff --quiet <commit de la Tarea 2> HEAD -- tests/ensayo-restauracion.sh scripts/ compose.yaml tests/compose.ensayo.yaml`.

Segunda ronda de crítica (7 objeciones), resueltas: (1) la limpieza del paso 0 borra el sandbox
`~/.cache/hefesto-libredte-ensayos/ensayo` (respaldo viejo y llaves privadas); (2) `up --no-log-prefix --exit-code-from setup`
y criterio por prefijo `[ensayo] setup:`; (3) regla literal para las demás FK NOT NULL del DTE; (4) el test del RUT pasa a
lista blanca de claves y se renombra; (5) cuerpo literal del segundo test del checker y `bats --version`; (6) `web`/`caddy`
healthy se renueva en el ensayo (paso 1b); (7) rojo de comportamiento de la Tarea 1 y mutación de la lista blanca.

Tercera ronda de crítica (11 objeciones), resueltas: (1) el ensayo exige `"operacion": "restore"` en el log de
auditoría (el backup ya lo crea); (2) descubrimiento de la tabla de DTE por `pg_constraint` (cualquier app) y `<pk>`
resuelto como `PK_CONTRIB`; (3) `up -d --wait --no-deps web caddy`; (4) `caddy:2.11-alpine` en «Docker permitido»;
(5) el verde del ensayo comprueba las cuatro líneas de los criterios; (6) rojo de la Tarea 1 que prueba el defecto
(archivos ausentes y test viejo en verde); (7) sangría del heredoc explicada; (8) el test 1 del checker exige el
mensaje `no es admisible`; (9) `origen` con microsegundos; (10) la final rechaza `# skip`; (11) `shellcheck --version`
registrado antes del verde.

Cuarta ronda de crítica (7 objeciones), resueltas: (1) tabla de tipos para las columnas NOT NULL del DTE; (2) el
verde del ensayo encadena con `&&` (cuenta el código de salida); (3) el test del RUT lee con `ast` las llamadas reales
de `restore.py` y una segunda mutación agrega `rut=1`; (4) el rojo de la Tarea 1 exige que el test viejo siga en el
archivo; (5) se comprueba que la marca del destino se aplicó; (6) el verde real corre tras el commit con
`git diff --quiet HEAD`, y la final conserva el `git diff --quiet <commit de la Tarea 2> HEAD`; (7) el relanzamiento
de servicios de `backup.py` queda declarado y vigilado en `backup.log`.

Quinta ronda (3 objeciones), resueltas: tabla de tipos con los nombres exactos de `\d` y omisión de columnas
identity/`nextval`; los `CHECK (>= 0)` de Django se aceptan; el paso 1b guarda y muestra el diagnóstico de `web`/`caddy`
antes de la limpieza.

## Sellado forzado (César, 10-dic)

Quinta ronda de crítica Opus cumplida (tope que fijó César). Las 3 objeciones de la ronda 5 están incorporadas arriba;
no queda ninguna objeción pendiente conocida. Se sella con `ARQ_CRITICA_PLAN=0` para no abrir una sexta ronda: lo que
pudiera quedar es de forma (redacción o tablas) y el plan ya manda parar con `bloqueo.md` ante cualquier caso que la
tabla no cubra, así que un error residual detiene al constructor en vez de dejar pasar algo.

Fuera del plan anterior quedaron tres commits (`f3e9ade`, `6e4f4b9`, `67ef0c8`: excepción de gitleaks **por valor**
anclada al commit del Core API, catálogo con la imagen y la etiqueta separadas, test «sin receptor age no hay respaldo»).
Se aceptan dentro del alcance de esta rama; la Tarea final vuelve a correr gitleaks sobre el árbol.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son correcciones de tests que pasaban en falso y evidencia faltante;
  no hay tres casos ni un acoplamiento probado que lo justifique.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación con
  `bash $S/verificar.sh libredte-kit-r2 <N|final> [--rojo] '<comando>'`, ejecutado **desde la raíz del repo**
  (`env -C /home/cesar/ai-worktrees/hefesto-facturacion-chile-libredte-libredte-kit bash $S/verificar.sh …`).
- TDD: en las Tareas 1 a 3, primero el `--rojo` (debe salir 0 = el comando falló), luego el cambio mínimo y luego el verde.
- Commit por tarea: `git -C <repo> commit --only -m "<mensaje literal>" -- <rutas>`. Mensajes en español, sin
  `Co-Authored-By` ni atribución a IA.
- Prohibido: `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, subir `CARGA_MAX`, reset duro, force-push, borrar ramas o
  worktrees, editar `verificacion.txt` a mano, push/PR/merge, `gh`. Docker solo dentro de «Docker permitido».
- No tocar archivos que no nombre la tarea. **Nunca** imprimir ni pasar por argv el token de Coolify.
- Si un test es contradictorio con el plan o con otro test, o un comando no se puede correr: **parar y reportar** en
  `.superpowers/minimax/libredte-kit-r2/bloqueo.md` (comando y salida), no improvisar.

## Tarea 1: el test del RUT genera los archivos que revisa

**Pasos**
1. `tests/Dev/backup_restore.bats`, test `"la auditoria y el informe no llevan el RUT de un contribuyente"` (líneas 96-101):
   reemplazar el test entero (nombre incluido) por este, **literal** (el `$TMP` lo crea el `setup()` del archivo, línea 18, y lo borra el `teardown()`).
   **Sangría:** el bloque va sangrado 3 espacios solo por estar dentro de esta lista; al copiarlo se quitan esos 3
   espacios de **todas** las líneas. Con eso `@test`, `}`, el cuerpo Python (`import sys` … `           destino=…`) y el
   terminador `PY` quedan en la columna 0 (el heredoc es `<<'PY'`, no `<<-`: con sangría bash no lo cierra y Python
   da `IndentationError`); las líneas de bats quedan con sus 2 espacios.
   ```bash
   @test "la auditoria y el informe solo llevan los campos del contrato (sin RUT)" {
     # El RUT es dato personal: no puede quedar en el log de auditoria ni en el
     # informe. Se generan los dos archivos con las MISMAS llamadas que hace
     # restore.py:336-340 y se revisan: antes el grep miraba archivos que no
     # existian y pasaba siempre.
     KIT="$TMP/kit-rut"
     mkdir -p "$KIT"
     run python3 - "$KIT" "$RAIZ/scripts" <<'PY'
   import sys
   from pathlib import Path
   sys.path.insert(0, sys.argv[2])
   from respaldo_contrato import auditar, escribir_informe
   RAIZ = Path(sys.argv[1])
   origen = "/respaldos/libredte-20261210T000000000000Z"
   sha = "0" * 64
   escribir_informe(RAIZ, software="libredte", version="v0.1.0b1", database="postgresql",
                    modo="confirmado", resultado="restaurado", destino=str(RAIZ),
                    origen=origen, sha256=sha)
   auditar(RAIZ, operacion="restore", kit="libredte", origen=origen,
           destino=str(RAIZ), resultado="restaurado", sha256=sha)
   PY
     [ "$status" -eq 0 ]
     [ -f "$KIT/logs/restore-audit.log" ]
     [ -f "$KIT/restore-report.json" ]
     # Lista blanca: si el contrato empezara a volcar otros campos (por ejemplo
     # datos del respaldo, que llevan el RUT), el test cae.
     run python3 -c 'import json,sys; r=json.load(open(sys.argv[1])); a=json.loads(open(sys.argv[2]).readline()); assert set(r)=={"ts","software","version","database","modo","resultado","destino","origen","sha256"}, sorted(r); assert set(a)=={"ts","operacion","kit","origen","destino","resultado","sha256"}, sorted(a)' "$KIT/restore-report.json" "$KIT/logs/restore-audit.log"
     [ "$status" -eq 0 ]
     run grep -rF '19666666' "$KIT/logs/restore-audit.log" "$KIT/restore-report.json"
     [ "$status" -eq 1 ]
     # Las llamadas reales de restore.py pasan exactamente estos campos: si
     # restore.py agrega uno (por ejemplo rut=...), el test cae aunque la copia
     # de arriba siga igual.
     run python3 -c 'import ast,sys; t=ast.parse(open(sys.argv[1]).read()); k={n.func.id:{kw.arg for kw in n.keywords} for n in ast.walk(t) if isinstance(n,ast.Call) and isinstance(n.func,ast.Name) and n.func.id in ("auditar","escribir_informe")}; assert k["escribir_informe"]=={"software","version","database","modo","resultado","destino","origen","sha256"}, k; assert k["auditar"]=={"operacion","kit","origen","destino","resultado","sha256"}, k' "$RAIZ/scripts/restore.py"
     [ "$status" -eq 0 ]
   }
   ```
   (`restore.py` tiene una sola llamada a cada función, `:336-340`; el `ast` mira el código real.)
   `status 1` = sin coincidencias; un archivo ausente (`status 2`) ahora **falla**. La lista blanca hace que una
   mutación del contrato (un campo más en `auditar`/`escribir_informe`) ponga el test en rojo. La prueba de punta a punta de que el
   RUT de un dato restaurado no llega a los logs es la Tarea 2, paso 5.
2. Nada más cambia en el archivo.

**Tests de aceptación**
- Rojo hoy (defecto original): el test viejo revisa `logs/restore-audit.log` y `restore-report.json` de la raíz, que no
  existen, y aun así pasa. El rojo lo prueba: sale 1 solo si el test viejo sigue en el archivo, los dos archivos no
  existen **y** el test viejo («no llevan el RUT») pasa, que es justo el defecto. Se registra **antes** de editar: tras
  el cambio el `grep -qF` del nombre viejo falla, el comando sale 0 y `verificar.sh --rojo` lo rechaza.
  Además el rojo de texto `grep -qF kit-rut`.
- Mutación (después del verde; no se commitea): script `/home/cesar/ai-worktrees/mutacion-libredte-rut.sh`, fuera del
  repo, con este contenido literal (copiarlo a `reporte.md` y borrarlo al terminar):
  ```bash
  #!/usr/bin/env bash
  # Con un campo extra en la llamada a auditar, el test de la lista blanca tiene que caer.
  set -uo pipefail
  REPO=/home/cesar/ai-worktrees/hefesto-facturacion-chile-libredte-libredte-kit
  t="$(mktemp -d)"; trap 'rm -rf "$t"' EXIT
  cp -r "$REPO" "$t/r"
  sed -i 's/destino=str(RAIZ), resultado="restaurado", sha256=sha)/destino=str(RAIZ), resultado="restaurado", sha256=sha, extra="x")/' "$t/r/tests/Dev/backup_restore.bats"
  grep -q 'extra="x"' "$t/r/tests/Dev/backup_restore.bats" || { echo "la mutacion no se aplico"; exit 2; }
  out="$(cd "$t/r" && bats tests/Dev/backup_restore.bats --filter 'campos del contrato' 2>&1)"
  printf '%s\n' "$out"
  grep -q '^not ok 1' <<<"$out"
  ```
  Sale 0 solo si el test cae con la mutación.
- Segunda mutación (después del verde; no se commitea): script `/home/cesar/ai-worktrees/mutacion-libredte-rut-restore.sh`,
  fuera del repo. Mismo contenido literal que `mutacion-libredte-rut.sh` (arriba), con dos cambios: el comentario de la
  segunda línea dice `# Con rut=1 en la llamada real de auditar de restore.py, el test tiene que caer.`, y las dos
  líneas del `sed` y su `grep` de control pasan a ser, literal:
  ```bash
  sed -i 's/destino=str(RAIZ), resultado="restaurado", sha256=sha)$/destino=str(RAIZ), resultado="restaurado", sha256=sha, rut=1)/' "$t/r/scripts/restore.py"
  grep -q 'sha256=sha, rut=1)' "$t/r/scripts/restore.py" || { echo "la mutacion no se aplico"; exit 2; }
  ```
  (el `sed` toca solo `restore.py:340`, la línea que cierra la llamada a `auditar`). Copiarlo a `reporte.md` y
  borrarlo al terminar. Sale 0 solo si el test cae con la mutación.

- Verde: ese grep sale 0 y `bats tests/Dev/backup_restore.bats` sale 0 **sin ningún `# skip`** en la salida
  (un `skip` del `setup()`, `backup_restore.bats:32-33`, no cuenta como verde).

**Verificación**
```bash
bash $S/verificar.sh libredte-kit-r2 1 --rojo 'bash -c "! { grep -qF \"no llevan el RUT de un contribuyente\" tests/Dev/backup_restore.bats && test ! -e logs/restore-audit.log && test ! -e restore-report.json && bats tests/Dev/backup_restore.bats --filter \"no llevan el RUT\"; }"'
bash $S/verificar.sh libredte-kit-r2 1 --rojo 'grep -qF kit-rut tests/Dev/backup_restore.bats'
bash $S/verificar.sh libredte-kit-r2 1 'bash -c "set -o pipefail; grep -qF kit-rut tests/Dev/backup_restore.bats && bats tests/Dev/backup_restore.bats | tee /dev/stderr | { ! grep -q \" # skip\"; }"'
bash $S/verificar.sh libredte-kit-r2 1 'bash /home/cesar/ai-worktrees/mutacion-libredte-rut.sh'   # después del commit de la tarea
bash $S/verificar.sh libredte-kit-r2 1 'bash /home/cesar/ai-worktrees/mutacion-libredte-rut-restore.sh'   # después del commit de la tarea
```

**Commit:** `test(libredte): el test del RUT crea la auditoria y el informe antes de revisarlos` — rutas: `tests/Dev/backup_restore.bats`.

## Tarea 2: el ensayo real prueba lo que dice (setup, DTE, destino intacto, RUT fuera de los logs)

Archivo único: `tests/ensayo-restauracion.sh`.

**Pasos**
0. **Descubrimiento del esquema (antes de editar nada; no se commitea).** El arquitecto no pudo leer el esquema del
   `setup` sin Docker; el constructor lo obtiene así, literal, desde la raíz del repo:
   ```bash
   bash tests/ensayo-restauracion.sh --conservar            # ensayo completo; deja los proyectos arriba
   DC='docker compose --project-directory . -p libredte-ensayo-origen -f compose.yaml -f tests/compose.ensayo.yaml'
   $DC exec -T db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT conrelid::regclass, pg_get_constraintdef(oid) FROM pg_constraint WHERE contype='"'"'f'"'"' AND confrelid='"'"'libredte_contribuyente'"'"'::regclass"'
   $DC exec -T db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "\d <tabla de DTE elegida>"'
   ```
   El primer `psql` lista **todas** las tablas (de cualquier app de Django, no solo `libredte_*`) con una FK a
   `libredte_contribuyente`. La tabla de DTE es, de esas, la que tenga columnas de folio y tipo de documento.
   **`<pk>`** (pasos 2 y 3) es la columna que aparece en `REFERENCES libredte_contribuyente(<col>)` de la fila de esa
   tabla en la salida del primer `psql`; se define arriba del script como `PK_CONTRIB=<col>` junto a `TABLA_DTE` y
   `FK_DTE`, y los pasos 2 y 3 usan `${PK_CONTRIB}` en vez de `<pk>`. Además, `\d <tabla>` y `SELECT count(*)` de **cada** tabla a la que
   apunte una FK NOT NULL de la tabla de DTE. Copiar todas esas salidas (y las de los dos `\d…` a
   `.superpowers/minimax/libredte-kit-r2/reporte.md`). **Limpieza obligatoria** (en este orden: `down` necesita el `.env`):
   ```bash
   $DC down
   docker compose --project-directory . -p libredte-ensayo-destino -f compose.yaml -f tests/compose.ensayo.yaml down
   docker volume ls -q | grep '^libredte-ensayo-' | xargs -r docker volume rm
   docker network rm libredte-ensayo-net
   rm -f .env restore-report.json && rm -rf logs
   rm -rf "${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-libredte-ensayos/ensayo"   # respaldo viejo y llaves del paso 0
   test ! -e "${XDG_CACHE_HOME:-$HOME/.cache}/hefesto-libredte-ensayos/ensayo"
   test -z "$(git status --porcelain --untracked-files=all -- . ':!.superpowers')"
   ```
   Si no hay ninguna tabla con FK a `libredte_contribuyente` y folio/tipo: parar y reportar (sin DTE no se cumple el
   ítem 4 y lo decide el arquitecto).
1. Línea **202** (`compose "$PROY_ORIGEN" up --no-deps setup >/dev/null 2>&1`): pasa a ser
   `compose "$PROY_ORIGEN" up --no-deps --no-log-prefix --exit-code-from setup setup > "$SANDBOX/setup.log" 2>&1 \`
   (el `|| die` de la línea siguiente se conserva; `--exit-code-from` hace que un setup fallido salga distinto de 0; los
   dos flags existen en el compose de este host, medido hoy con `docker compose up --help`). Tras el `|| die …` añadir `grep -qF '==> Listo: LibreDTE Slim' "$SANDBOX/setup.log" || die "el setup no dijo Listo"` y
   `log "setup: $(grep -F '==> Listo: LibreDTE Slim' "$SANDBOX/setup.log" | head -1)"`.
1b. Justo después del paso 1 (setup terminado), levantar y esperar la salud del resto del stack en el proyecto origen:
   `compose "$PROY_ORIGEN" up -d --wait --no-deps web caddy > "$SANDBOX/web-caddy.log" 2>&1 || { cat "$SANDBOX/web-caddy.log"; compose "$PROY_ORIGEN" ps; compose "$PROY_ORIGEN" logs --no-color --tail 50 web caddy; die "web y caddy no quedaron healthy"; }`
   (la salida va a un log y se imprime si falla, con `ps` y `logs`, antes de que `limpiar` borre el sandbox: así
   `bloqueo.md` recibe el diagnóstico) y
   `log "web y caddy healthy"`. `--no-deps` porque `web` depende de `setup` con `service_completed_successfully`
   (`compose.yaml:222-224`): sin él compose relanzaría el job y `--wait` puede fallar cuando una dependencia termina;
   `db`, `valkey` y el core API ya están arriba (línea 200) y `setup` ya terminó en el paso 1. Esto renueva la evidencia de `catalogo.yaml:79-82` con el `compose.yaml` actual (el
   bloque viejo usó un override de `/tmp` y `compose.yaml` cambió después en `5c5eb2d` y `0a660f9`). Si no llegan a
   healthy con el override del ensayo, parar y reportar (no tocar `compose.yaml` ni el override).
   Efecto en el respaldo (declarado): con `web` y `caddy` arriba, `backup.py` detiene `web` (`SERVICIOS_ESCRITURA`,
   `kit_entorno.py:59`) y al terminar los relanza con `dc("up","-d",*activos_antes)` sin `--no-deps`
   (`backup.py:235-239`), que vuelve a correr `setup`; si falla, solo deja un `AVISO`. Por eso, justo después de la
   línea del respaldo (`tests/ensayo-restauracion.sh:223-224`, la que escribe `"$SANDBOX/backup.log"`), añadir:
   `! grep -q "AVISO: no se pudieron levantar" "$SANDBOX/backup.log" || die "el respaldo no devolvio los servicios"`.
2. Tras el `INSERT` del contribuyente (líneas 206-213), dentro del mismo `psql`, un `INSERT` de **un DTE sintético** en la
   tabla del paso 0: todas sus columnas NOT NULL sin default con valores sintéticos según el tipo que muestra `\d` del
   paso 0, con esta tabla (nombres tal como los imprime `\d`) y ninguna otra: `character varying(n)` y `character(n)`
   → `left('ENSAYO', n)`; `text` → `'ENSAYO'`; `integer`, `bigint`, `smallint`, `numeric(p,s)`, `double precision` y
   `real` → `0`, salvo folio (`1`) y tipo de documento (`33`); `boolean` → `false`; `date`,
   `timestamp with time zone` y `timestamp without time zone` → `now()`; `json` y `jsonb` → `'{}'`; `uuid` →
   `gen_random_uuid()`; `bytea` → `''::bytea`. Las columnas con `generated … as identity` o `nextval(…)` en la columna
   Default de `\d` se omiten del `INSERT`. Los `CHECK ("<col>" >= 0)` que Django crea para los campos positivos se
   aceptan (0, 1 y 33 los cumplen). Si una columna NOT NULL tiene un `CHECK` distinto de `("<col>" >= 0)`, o un tipo
   que no esté en la tabla, parar y escribir `bloqueo.md` con la salida de `\d`; y la FK al contribuyente por subconsulta
   `(SELECT ${PK_CONTRIB} FROM libredte_contribuyente WHERE rut=${RUT_SINTETICO})`. **Regla literal para las demás FK NOT NULL:**
   cada una toma `(SELECT <col> FROM <tabla referenciada> ORDER BY <col> LIMIT 1)`, donde `<col>` es la columna de su
   `REFERENCES <tabla referenciada>(<col>)` en `\d <tabla de DTE>` del paso 0, igual que `comuna_id` en la línea 212.
   Si alguna tabla referenciada está vacía tras el `setup` (count 0 en el paso 0), parar y escribir `bloqueo.md`.
   Prohibido insertar filas en otras tablas. Definir arriba del script
   `TABLA_DTE=<tabla>`, `FK_DTE=<columna fk>` y `PK_CONTRIB=<col>` con los nombres reales del paso 0, para que los
   pasos 3 y 4 no repitan literales.
3. Paso 7 (comprobaciones): `DTE_DEVUELTO="$(consultar "$PROY_DESTINO" "SELECT count(*) FROM ${TABLA_DTE} WHERE ${FK_DTE} = (SELECT ${PK_CONTRIB} FROM libredte_contribuyente WHERE rut=${RUT_SINTETICO})")"`,
   `[ "$DTE_DEVUELTO" = "1" ] || die "el DTE NO ha vuelto"` y `log "el DTE volvio"`.
4. Paso 8 (destino ocupado, líneas 268-273): **antes** de relanzar `restore.py`, marcar el destino:
   `consultar "$PROY_DESTINO" "UPDATE libredte_contribuyente SET razon_social='MARCA DESTINO' WHERE rut=${RUT_SINTETICO}" >/dev/null`
   y `compose "$PROY_DESTINO" run --rm --no-deps -T --entrypoint sh setup -c "printf marca > /var/lib/slim/media/marca-destino" >/dev/null 2>&1 || die "no se pudo marcar el destino"`.
   Justo después de las dos marcas y antes de relanzar `restore.py`, comprobar que la marca se aplicó (`consultar` tira
   el stderr, así que un `UPDATE` fallido no se vería):
   `[ "$(consultar "$PROY_DESTINO" "SELECT razon_social FROM libredte_contribuyente WHERE rut=${RUT_SINTETICO}")" = "MARCADESTINO" ] || die "no se pudo marcar el destino"`.
   Después de comprobar `RC=5`: leer `razon_social` del contribuyente y `cat /var/lib/slim/media/marca-destino` (mismo
   patrón que las lecturas del paso 7) y `die "el destino ocupado fue sobrescrito"` si la razón social no es
   `MARCADESTINO` (la función `consultar` quita los espacios) o el fichero no dice `marca`. Un restore que sobrescribiera
   con el mismo respaldo borraría las dos marcas.
5. Paso 9 (líneas 275-279): antes del `grep`, `[ -f "$RAIZ/logs/restore-audit.log" ] || die "falta el log de auditoria"`,
   `grep -qF '"operacion": "restore"' "$RAIZ/logs/restore-audit.log" || die "la restauracion no quedo en la auditoria"`
   y `[ -f "$RAIZ/restore-report.json" ] || die "falta el informe de restauracion"`; quitar el `2>/dev/null` del `grep`.
   La existencia del log no basta: `backup.py:241-242` ya escribe en él con `operacion="backup"` antes de restaurar;
   `respaldo_contrato.py:359` usa `json.dumps` con los separadores por defecto (`": "`).
6. Nada más cambia fuera de lo dicho en los pasos 1 a 5 (incluida la comprobación del `backup.log` del paso 1b): ni
   los proyectos, ni la red, ni la limpieza. La forma con `web-caddy.log`, `ps` y `logs` del paso 1b reemplaza a
   cualquier `>/dev/null 2>&1` en esa línea.

**Tests de aceptación**
- Rojo hoy: el comando estático de abajo (los cuatro textos nuevos) sale 1.
- Verde estático: ese comando sale 0 y `bash -n` + `shellcheck -S warning` salen 0.
- Verde real (Docker): `bash tests/ensayo-restauracion.sh` sale 0 y su salida contiene una línea que empieza por
  `[ensayo] setup:` y contiene `==> Listo: LibreDTE Slim`, la línea `[ensayo] web y caddy healthy`, `el DTE volvio` y
  `[ensayo] OK`.

**Verificación**
```bash
bash $S/verificar.sh libredte-kit-r2 2 --rojo 'bash -c "grep -q \"Listo: LibreDTE Slim\" tests/ensayo-restauracion.sh && grep -q \"falta el log de auditoria\" tests/ensayo-restauracion.sh && grep -q \"la restauracion no quedo en la auditoria\" tests/ensayo-restauracion.sh && grep -q \"el DTE NO ha vuelto\" tests/ensayo-restauracion.sh && grep -q \"fue sobrescrito\" tests/ensayo-restauracion.sh"'
bash $S/verificar.sh libredte-kit-r2 2 'shellcheck --version'
bash $S/verificar.sh libredte-kit-r2 2 'bash -c "grep -q \"Listo: LibreDTE Slim\" tests/ensayo-restauracion.sh && grep -q \"falta el log de auditoria\" tests/ensayo-restauracion.sh && grep -q \"la restauracion no quedo en la auditoria\" tests/ensayo-restauracion.sh && grep -q \"el DTE NO ha vuelto\" tests/ensayo-restauracion.sh && grep -q \"fue sobrescrito\" tests/ensayo-restauracion.sh && bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh"'
bash $S/verificar.sh libredte-kit-r2 2 'bash -c "set -o pipefail; git diff --quiet HEAD -- tests/ensayo-restauracion.sh scripts/ compose.yaml tests/compose.ensayo.yaml && bash tests/ensayo-restauracion.sh 2>&1 | tee /tmp/ensayo-r2.out && grep -q \"^\[ensayo\] setup: .*==> Listo: LibreDTE Slim\" /tmp/ensayo-r2.out && grep -qx \"\[ensayo\] web y caddy healthy\" /tmp/ensayo-r2.out && grep -q \"el DTE volvio\" /tmp/ensayo-r2.out && grep -q \"\[ensayo\] OK\" /tmp/ensayo-r2.out"'
rm -f /tmp/ensayo-r2.out
```
El verde real del ensayo (el comando con `tee`) se corre **después del commit** de la tarea: su `git diff --quiet HEAD`
inicial prueba que el ensayo corrió sobre exactamente lo commiteado, y el `&&` hace que el código de salida del ensayo
cuente. `shellcheck --version` es requisito del verde estático (medido hoy en este host: 0.11.0); si no está instalado,
`bloqueo.md` y PARA. El ensayo real exige en su salida las cuatro líneas de los criterios (no solo el código de
salida); `log` imprime `[ensayo] <texto>` (`tests/ensayo-restauracion.sh:42`).

**Commit:** `test(libredte): el ensayo mete un DTE, guarda el log del setup y comprueba que el destino ocupado queda intacto` — rutas: `tests/ensayo-restauracion.sh`.

## Tarea 3: el test del checker exige que el verificador se haya llamado

**Pasos**
1. `tests/Dev/coolify-check.bats`, test `"el checker falla cuando el verificador del destino falla"` (líneas 18-30):
   - `tmp="$BATS_TEST_TMPDIR/checker"` en vez de `mktemp -d` (bats lo borra aunque falle una aserción; se quita el `rm -r`);
   - **no se copia nada más** que lo que ya copia (el checker no aborta si falla el render: `coolify-check.sh:106-115`
     hace `fail++` y `continue`, y llega a la línea 194);
   - el `mkdir -p "$tmp/scripts" "$tmp/ops" "$tmp/config/caddy"` se conserva y va **antes** de `git -C "$tmp" init -q`;
   - `git -C "$tmp" init -q` **obligatorio** justo después del `mkdir` (`REPO_ROOT` sale de `git rev-parse --show-toplevel`,
     `coolify-check.sh:22-23`; sin repo propio, si el temporal cae dentro de otro repo se ejecutaría otro verificador);
   - el verificador de mentira pasa a ser `printf '#!/bin/sh\ntouch "%s"\nexit 3\n' "$tmp/marca" > "$tmp/scripts/verificar_base_de_datos.sh"`;
   - `echo "$output"` antes de las aserciones; aserciones: `[ -f "$tmp/marca" ]` (el checker **llamó** al verificador) y
     `[ "$status" -eq 1 ]` (`scripts/coolify-check.sh:194-196` sale 1) y
     `[[ "$output" == *"FAIL: el destino de la base de datos no es admisible"* ]]` (mensaje de `coolify-check.sh:195`:
     sin Docker el render ya da `fail>0` y `exit 1`, así que solo el mensaje prueba que se propagó el fallo del
     verificador).
2. Test `"el checker llama al verificador y no lleva su propia copia"` (líneas 32-45): el `run bash -c '…'` pasa a ser,
   literal y sin `rm`:
   `run bash -c 'tmp="$1"; mkdir -p "$tmp/scripts"; git -C "$tmp" init -q; cp "$2/scripts/coolify-check.sh" "$tmp/scripts/"; bash "$tmp/scripts/coolify-check.sh" "$2/compose.yaml"' _ "$BATS_TEST_TMPDIR/sin-verificador" "$RAIZ"`;
   el `grep -F` de la primera línea del test se conserva; cambiar `[ "$status" -ne 0 ]` por
   `[ "$status" -eq 1 ]` y añadir `[[ "$output" == *"falta scripts/verificar_base_de_datos.sh"* ]]` (mensaje de
   `scripts/coolify-check.sh:191`).
3. No se toca `scripts/coolify-check.sh`. Requisito: `bats --version` 1.4 o mayor (`BATS_TEST_TMPDIR`); medido hoy en
   este host: `Bats 1.13.0`. Se registra en la verificación.
4. Script de mutación (para la verificación; **no** se commitea). Crearlo exactamente así en
   `/home/cesar/ai-worktrees/mutacion-libredte-checker.sh` (fuera del repo) y dejar su contenido copiado en `reporte.md`:
   ```bash
   #!/usr/bin/env bash
   # Con la llamada al verificador neutralizada, el test 1 tiene que fallar (no hay marca).
   set -uo pipefail
   REPO=/home/cesar/ai-worktrees/hefesto-facturacion-chile-libredte-libredte-kit
   t="$(mktemp -d)"; trap 'rm -rf "$t"' EXIT
   cp -r "$REPO" "$t/r"
   sed -i 's|^if ! bash "\$VERIFICADOR"|if false \&\& bash "$VERIFICADOR"|' "$t/r/scripts/coolify-check.sh"
   grep -q '^if false && bash "\$VERIFICADOR"' "$t/r/scripts/coolify-check.sh" || { echo "la mutacion no se aplico"; exit 2; }
   out="$(cd "$t/r" && bats tests/Dev/coolify-check.bats --filter 'verificador del destino falla' 2>&1)"
   printf '%s\n' "$out"
   grep -q '^not ok 1' <<<"$out"
   ```
   Sale 0 solo si el test 1 falla con la mutación aplicada.

**Tests de aceptación**
- Rojo hoy: el comando estático de abajo sale 1.
- Verde: sale 0 y `bats tests/Dev/coolify-check.bats` sale 0.
- Mutación (se registra, no se commitea): con la llamada al verificador neutralizada en una **copia** del repo, el test 1
  sale `not ok 1`; el script del paso 4 sale 0.

**Verificación**
```bash
bash $S/verificar.sh libredte-kit-r2 3 'bats --version'
bash $S/verificar.sh libredte-kit-r2 3 --rojo 'bash -c "grep -q marca tests/Dev/coolify-check.bats && grep -q \"falta scripts/verificar_base_de_datos.sh\" tests/Dev/coolify-check.bats && grep -q \"no es admisible\" tests/Dev/coolify-check.bats"'
bash $S/verificar.sh libredte-kit-r2 3 'bash -c "grep -q marca tests/Dev/coolify-check.bats && grep -q \"falta scripts/verificar_base_de_datos.sh\" tests/Dev/coolify-check.bats && grep -q \"no es admisible\" tests/Dev/coolify-check.bats && bats tests/Dev/coolify-check.bats"'
bash $S/verificar.sh libredte-kit-r2 3 'bash /home/cesar/ai-worktrees/mutacion-libredte-checker.sh'
```
(El script de mutación **no** se commitea. El tercer comando se corre después del commit de la tarea: `cp -r` copia el
árbol de trabajo, que ya trae el test nuevo. Después de la verificación, borrar `/home/cesar/ai-worktrees/mutacion-libredte-checker.sh`.)

**Commit:** `test(libredte): el checker de Coolify tiene que llamar al verificador del destino, no solo fallar` — rutas: `tests/Dev/coolify-check.bats`.

## Tarea 4: evidencia que faltaba (sin cambios de código)

Solo registra. Si algo sale distinto de lo esperado, parar y reportar.

**Verificación**
```bash
bash $S/verificar.sh libredte-kit-r2 4 'bash -c "bats tests/Dev/backup_restore.bats && python3 -m py_compile scripts/backup.py scripts/restore.py scripts/check_backup.py scripts/respaldo_contrato.py scripts/respaldo_firma.py scripts/kit_entorno.py"'
bash $S/verificar.sh libredte-kit-r2 4 'bash -c "H=/home/cesar/Dev/personal/mvp/hefesto-boveda-vaultwarden-sqlite/scripts; sha256sum scripts/tls_destino.sh scripts/verificar_base_de_datos.sh scripts/estado-coolify.sh \$H/tls_destino.sh \$H/verificar_base_de_datos.sh && cmp scripts/tls_destino.sh \$H/tls_destino.sh && cmp scripts/verificar_base_de_datos.sh \$H/verificar_base_de_datos.sh && sha256sum scripts/estado-coolify.sh | grep -q ^46dbfa082e985e67edb41efddcdb24b1658690af623b1fd6245137e0e62781e6"'
bash $S/verificar.sh libredte-kit-r2 4 'bash -c "for b in facturacion libredte; do out=\$(env COOLIFY_URL=http://10.77.0.1:8000 COOLIFY_PEER_WG=10.77.0.1 COOLIFY_PEER_WG_DISPOSITIVO=contabo bash scripts/estado-coolify.sh \$b); rc=\$?; printf \"%s\n\" \"\$out\"; [ \$rc -eq 3 ] && grep -q \"Aplicaciones en el panel: 0\" <<<\"\$out\" || exit 1; done"'
```
Esperado: los tres salen 0. El tercero exige, para `facturacion` y para `libredte`, `rc=3` («el kit no está dado de
alta») **y** `Aplicaciones en el panel: 0`, que es lo que afirma `catalogo.yaml:66-82`. Si sale distinto de 0, parar y
reportar (el catálogo estaría desactualizado o el camino al panel cambió). La salida no puede contener el token.
La afirmación de `catalogo.yaml:79-82` (`web` y `caddy` healthy) la renueva el ensayo de la Tarea 2 (paso 1b).

**Commit:** ninguno.

## Tarea final

```bash
bash $S/verificar.sh libredte-kit-r2 final 'bash -c "set -o pipefail; bats tests/Dev/ | tee /dev/stderr | { ! grep -q \" # skip\"; }"'
bash $S/verificar.sh libredte-kit-r2 final 'gitleaks detect --no-banner --redact -c .gitleaks.toml --source .'
bash $S/verificar.sh libredte-kit-r2 final 'red-team-fuzzer .'
bash $S/verificar.sh libredte-kit-r2 final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh libredte-kit-r2 final 'bash -c "test -z \"\$(git status --porcelain --untracked-files=no)\""'
bash $S/verificar.sh libredte-kit-r2 final 'git diff --quiet <hash del commit de la Tarea 2> HEAD -- tests/ensayo-restauracion.sh scripts/ compose.yaml tests/compose.ensayo.yaml'
```
Esperado: todos 0. El último prueba que el ensayo real de la Tarea 2 corrió sobre el mismo código que el estado final
(las Tareas 3 y 4 no tocan esos archivos). El hash se toma con `git -C <repo> log -1 --format=%h --grep 'el ensayo mete un DTE'`.

## Docker permitido

El mismo alcance del plan `libredte-kit`, solo a través de `tests/ensayo-restauracion.sh` y de los comandos literales
del paso 0 de la Tarea 2 (descubrimiento y limpieza), dentro de proyectos `libredte-ensayo-*`:
- `docker pull` solo de `postgres:18-alpine`, `valkey/valkey:9.2-alpine`, `caddy:2.11-alpine` (`compose.yaml:331`),
  `ghcr.io/libredte/libredte-app-slim:v0.1.0b1` y
  `ghcr.io/libredte/libredte-lib-core-api:d296bfdf1be276217fbf10a813537aa84b475085`.
- `docker volume ls -q` (solo lectura) para listar los volúmenes `libredte-ensayo-*` en la limpieza del paso 0.
- `docker compose up/down/run/exec/ps/logs` (incluido `up -d --wait --no-deps web caddy` del paso 1b) **solo** con el compose del repo y proyectos `libredte-ensayo-*`.
- `docker network create/rm` solo para la red del ensayo; `docker volume rm` solo de volúmenes `libredte-ensayo-*`.
- Prohibido: `docker compose down -v`, `docker system prune`, tocar redes, volúmenes o contenedores ajenos.

## Fuera de alcance

- Cambiar `scripts/` (incluidos `coolify-check.sh`, `restore.py` y `respaldo_contrato.py`), `compose.yaml`, `deploy/`,
  `catalogo.yaml` o `.gitleaks.toml`.
- Refactorizar `restore.py:main` (avisos BAJO del detector).
- Dar de alta el kit en Coolify; push, PR y merge (los hace el coordinador).
- Reescribir la historia de la rama.

PLAN_LISTO
