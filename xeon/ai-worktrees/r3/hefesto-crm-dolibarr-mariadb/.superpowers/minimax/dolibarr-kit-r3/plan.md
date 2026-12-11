# Plan — `dolibarr-kit-r3`: cerrar las 6 objeciones de la revisión 1 de `dolibarr-kit-r2`

Worktree: `/home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb` (el último componente de la ruta tiene que ser
`hefesto-crm-dolibarr-mariadb`: `tests/catalogo.bats:31-38` compara `basename(RAIZ)` con `catalogo.yaml:2`; por eso el
worktree se movió hoy con `git worktree move` desde `~/ai-worktrees/dolibarr-kit-r3`)
Rama: `feature/minimax-integracion-grupo-a-dolibarr-r3` (creada hoy desde `514b8c6`, HEAD de
`feature/minimax-integracion-grupo-a-dolibarr`). Repo: `Hefesto-spa/hefesto-crm-dolibarr-mariadb`.
Arquitecto: Claude Opus (carril c10b, 10-dic). Zona sensible: **sí** (respaldo cifrado y firma de datos de clientes de
un CRM): la PR queda abierta sin merge hasta la confirmación de otra casa.

## Datos de cliente: no

## Diagnóstico

Medido hoy (10-dic) en el checkout principal `~/Dev/personal/mvp/hefesto-crm-dolibarr-mariadb` y copiado al worktree:

- `git log --format='%h %ci' bb067cb..HEAD`: 13 commits; los cuatro últimos (`fdb6d44` 9-dic, `fc826a8` 9-dic,
  `9f9a817` 10-dic, `514b8c6` 10-dic) son **posteriores** a `verificacion.txt` de r2 (8-dic 18:48) y vienen de una
  campaña de propagación entre kits («Bloque propagado byte a byte a las 30 copias», mensaje de `514b8c6`). La misma
  marca sha256 `7768e130…` aparece en 15 repos de `~/Dev/personal/mvp/` (medido con
  `git log --all --grep=7768e130f3d5`). El checkout principal además tiene **cambios sin commitear ajenos** en
  `scripts/respaldo_firma.py` y `tests/firma_permisos.bats` (umask explícito, 10-dic 11:14, presentes en 16 kits):
  por eso este carril trabaja en un worktree aparte y **no** toca `tests/firma_permisos.bats`.
- `~/.local/state/minimax-arquitecto/hefesto-crm-dolibarr-mariadb-77552b72e64b/dolibarr-kit-r2/` y
  `.superpowers/minimax/dolibarr-kit-r2/revision-1.md` (Opus, hoy): `VEREDICTO: CAMBIOS` con 6 objeciones:
  1. **Evidencia vieja.** `verificacion.txt` de r2 muestra `1..16` en `tests/backup_restore.bats` (hoy 26 casos) y no
     corre `tests/destino_vacio.bats` ni `tests/firma_permisos.bats`. → Tarea 6 (todo se vuelve a verificar sobre HEAD).
  2. **El ensayo real falla con la firma.** `tests/ensayo_restauracion_real.sh:121-124` crea el par age pero no define
     `RESPALDO_FIRMA_LLAVE`/`RESPALDO_FIRMA_DIR`/`RESPALDO_FIRMA_CLAVE_PUBLICA`; `scripts/respaldo_firma.py:242-243`
     (`firmar_y_guardar`) devuelve `""` sin clave, y `check_backup.py` → `con_firma` (`respaldo_firma.py:324-336`) →
     `almacen()` (`:196-203`) aborta con 5 → el ensayo cae en `fallar "check_backup rechazo el respaldo"` (`:187`). → Tarea 1.
  3. **Comando de firma offline que no hace nada.** `docs/CONTRATO-RESPALDO.md:186`,
     `scripts/respaldo_firma.py:236` (docstring) y `scripts/respaldo_firma_cli.py:90,92` (uso) mandan a
     `python3 scripts/respaldo_firma.py firmar …`, y `respaldo_firma.py` no tiene bloque `__main__`: sale 0 sin firmar. → Tarea 2.
  4. **Respaldo sin firma declarado «completo».** `scripts/backup.py:126` imprime «Respaldo completo» aunque no hubo
     firma; `deploy/README.md:96` («## Restauración»), `docs/RESPALDO-TRASPASO.md:13` («## Restaurar en entorno
     aislado») y `catalogo.yaml:111-115` (`pendientes`) no mencionan la clave pública, `RESPALDO_FIRMA_DIR` ni firmar. → Tarea 3.
  5. **Ventana legible de la clave privada en `certs/respaldo-firma.pub:11-12`** (`openssl genpkey … -out` seguido de
     `chmod 600`), que `9f9a817` corrigió solo en el contrato. → Tarea 4.
  6. **Cambios fuera del plan r2** (firma Ed25519, `directorio_seguro`/`extraer_tar_seguro`, `destino_vacio.bats`,
     `firma_permisos.bats`) sin tarea que los respalde. → Este plan los incorpora como alcance explícito (sección
     «Alcance heredado») y la Tarea 6 los verifica; la decisión sobre los repos hermanos queda fuera (es de la campaña).
  - Menores: `docs/CONTRATO-RESPALDO.md:107-111` dice que la ventana de impacto es «la del empaquetado de los volúmenes»
    (desde `12aa470` el respaldo detiene proxy, cron y web); `.gitleaks.toml:12-18` promete en comentario la forma
    `[allowlist]` pero no trae la tabla (y gitleaks 8.30.1 rechaza una tabla vacía: se corrige el comentario). → Tarea 5.

### Alcance heredado (objeción 6)

Quedan dentro del alcance de esta rama, con sus pruebas actuales como criterio, los commits `fdb6d44` (firma Ed25519 del
manifiesto, `scripts/respaldo_firma.py`, `scripts/respaldo_firma_cli.py`, `certs/respaldo-firma.pub`, §7 del contrato,
código de salida 6), `fc826a8` (puerta de destino vacío, `tests/destino_vacio.bats`), `9f9a817` (clave con umask 077 en
el contrato, `tests/firma_permisos.bats`) y `514b8c6` (`directorio_seguro`, `extraer_tar_seguro`). Criterio: las suites
de la Tarea 6 en verde sobre el HEAD final.

**Deuda explícita (no garantizada por esta rama):** `extraer_tar_seguro` (de `514b8c6`) **no** está conectado al camino
real: `scripts/restore.py:184-187` (`restaurar_volumen`) sigue extrayendo con `tar -xzf` dentro del contenedor, y
`tests/backup_restore.bats` solo prueba la función por separado. La Tarea 6 no la presenta como garantía; conectarla
queda fuera de alcance (ver al final).

## Docker permitido

Docker **solo** a través de `bash tests/ensayo_restauracion_real.sh` (Tareas 1 y 6) y de los scripts que ese guion
llama, incluidos: `docker pull` de `mariadb:11.4`, `nginx:1.28-alpine` y `dolibarr/dolibarr:24.0.1` fijados por digest;
`docker network ls`/`network inspect` (`tests/ensayo_restauracion_real.sh:58,61`); `docker inspect` (`:144,212,258`);
`docker compose build` (`:159`) y `docker build` del `Dockerfile`; `docker compose up/down/exec/run/ps`;
`docker compose stop/start` (`scripts/backup.py:92,122`); `docker compose config` (`scripts/restore.py:79`); y
`docker run --rm --pull=never --network none` (`scripts/restore.py:108`). Siempre sobre los proyectos de ensayo
(`hefesto-crm-ensayo-a`, `hefesto-crm-ensayo-b`) en un directorio de trabajo fuera del repo y fuera de `/tmp`. El
constructor no lanza comandos `docker` sueltos. Nada
de contenedores, volúmenes, redes o proyectos ajenos, ni `docker compose down -v` fuera de los proyectos de ensayo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son seis correcciones puntuales (variables de entorno en un guion,
  un guardia `__main__`, un aviso por stderr, textos de documentación y un procedimiento de shell); ninguna repite una
  estructura en 3 casos ni muestra un acoplamiento que reorganizar.

## Reglas para el constructor

1. Trabaja **solo** en `/home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb`. Usa `git -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb`.
   Los comandos `verificar.sh` se lanzan con `env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash …/verificar.sh …`
   (así figuran abajo): `verificar.sh` calcula la raíz desde el directorio actual.
2. TDD: en cada tarea con test, primero el comando `--rojo` (debe fallar hoy), después el cambio mínimo, después el verde.
   Toda verificación se registra con `verificar.sh`; nunca escribas ni edites `verificacion.txt` a mano.
3. Un commit por tarea con el mensaje literal indicado: `git -C <worktree> add -- <rutas nuevas>` y luego
   `git -c core.fsmonitor=false -C <worktree> commit --only -m "<mensaje>" -- <rutas>`. Sin atribución a IA.
4. Prohibido: `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`, subir `CARGA_MAX`, Docker fuera de «Docker
   permitido», `gh`, push, PR, merge, `git reset --hard`, force-push, borrar ramas o worktrees, tocar el checkout
   principal `~/Dev/personal/mvp/hefesto-crm-dolibarr-mariadb` (tiene cambios ajenos sin commitear), tocar
   `tests/firma_permisos.bats` o repos hermanos.
5. Las suites se corren desde `/home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb` (no mover ni renombrar
   el worktree: `tests/catalogo.bats` exige ese nombre de carpeta).
6. **Si un test es contradictorio** con otra regla o con el código, **para y reporta** en
   `.superpowers/minimax/dolibarr-kit-r3/bloqueo.md` (test, regla, evidencia). No debilites un test.

## Tarea 1 — El ensayo real genera y usa un par de firma efímero

**Pasos**
1. `tests/ensayo_restauracion_real.sh`, junto a las comprobaciones de herramientas (`:41-44`), añade
   `command -v openssl >/dev/null 2>&1 || fallar "openssl no esta disponible"`.
2. Inmediatamente después del bloque age (`:121-124`), añade:
   ```bash
   # Par Ed25519 efimero del ensayo: la privada nace 0600 (umask 077) y vive solo en $WORK.
   mkdir -p "$WORK/firma/almacen"
   chmod 700 "$WORK/firma"
   ( umask 077; openssl genpkey -algorithm ed25519 -out "$WORK/firma/privada.pem" ) >/dev/null 2>&1 \
     || fallar "no se pudo generar el par de firma"
   openssl pkey -in "$WORK/firma/privada.pem" -pubout -out "$WORK/firma/publica.pem" >/dev/null 2>&1 \
     || fallar "no se pudo derivar la clave publica de firma"
   export RESPALDO_FIRMA_LLAVE="$WORK/firma/privada.pem"
   export RESPALDO_FIRMA_DIR="$WORK/firma/almacen"
   export RESPALDO_FIRMA_CLAVE_PUBLICA="$WORK/firma/publica.pem"
   ```
   `$WORK` ya está validado fuera del repo y fuera de `/tmp` (`:49-50`) y se borra y recrea en `:87-88`; el almacén
   queda fuera de `kit-a`.
3. **Antes** de `check_backup` (`:186-187`, justo después de `echo "respaldo: $RESPALDO"`), añade la comprobación de
   que **este** respaldo quedó firmado (`ruta_envoltura`, `scripts/respaldo_firma.py:206-207`):
   ```bash
   BID="$(python3 -c 'import json,sys;m=json.load(open(sys.argv[1]));print((m.get("envoltura") or {}).get("backup_id") or m["backup_id"])' "$RESPALDO/manifest.json")"
   [[ -f "$RESPALDO_FIRMA_DIR/$BID.envol.json" ]] || fallar "el respaldo no dejo su envoltura firmada en el almacen"
   ```
4. En el paso del destino ocupado (`:219-223`), cambia la redirección de la llamada a `restore.py` de `>/dev/null 2>&1`
   a `>/dev/null 2>"$WORK/restore-ocupado.err"` y, después de la comprobación de `RC == 5` (`:223`), añade
   `grep -q "ya tiene .* tablas" "$WORK/restore-ocupado.err" || fallar "el codigo 5 no vino de la base ocupada"`
   (mensaje de `scripts/restore.py:156`; 5 también es «falta insumo de firma», `respaldo_firma.py:48`).

**Tests de aceptación**
- `test_ensayo_falla_hoy` (rojo, antes del cambio): `bash tests/ensayo_restauracion_real.sh` sale ≠ 0 (cae en
  «check_backup rechazo el respaldo»). Si **no** falla hoy, anexa la evidencia igual y escribe en `bloqueo.md` por qué
  (no inventes el rojo).
- `test_ensayo_verde` (verde): el guion sale 0 **y** su salida contiene la línea final
  `RESULTADO: ciclo de respaldo y restauracion verificado sobre instancias reales` (`:263`); el comando registrado lo
  comprueba con `pipefail`.

**Verificación**
```bash
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 1 --rojo 'bash tests/ensayo_restauracion_real.sh'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 1 'bash -c "set -o pipefail; bash tests/ensayo_restauracion_real.sh 2>&1 | tee /dev/stderr | grep \"RESULTADO: ciclo de respaldo y restauracion verificado\" >/dev/null"'
```

**Commit**: `fix(respaldo): el ensayo real firma el respaldo con un par efimero` — ruta `tests/ensayo_restauracion_real.sh`.

## Tarea 2 — El comando de firma offline apunta al CLI y el módulo no finge firmar

**Pasos**
1. `scripts/respaldo_firma.py`: al final del archivo añade
   ```python
   if __name__ == "__main__":
       raise SystemExit("respaldo_firma.py es un modulo: usar python3 scripts/respaldo_firma_cli.py firmar <manifest.json>")
   ```
   (`SystemExit` con texto sale con código 1 y escribe el texto en stderr).
2. `scripts/respaldo_firma.py:236` (docstring de `firmar_y_guardar`): en el texto literal
   `` `python3 scripts/respaldo_firma.py firmar <manifiesto.json>`. `` cambia `respaldo_firma.py` por `respaldo_firma_cli.py`.
   (Las líneas citadas en este plan son las del worktree, medidas hoy; el checkout principal tiene 4 líneas más por
   cambios ajenos.)
3. `scripts/respaldo_firma_cli.py:90` y `:92` (mensajes de uso): `scripts/respaldo_firma.py` → `scripts/respaldo_firma_cli.py`.
4. `docs/CONTRATO-RESPALDO.md:186`: `python3 scripts/respaldo_firma_cli.py firmar /ruta/respaldo/manifest.json`.

**Tests de aceptación** — archivo nuevo `tests/firma_cli.bats` (literal):
```bash
#!/usr/bin/env bats
# El modulo de firma no se ejecuta como comando: el que firma es respaldo_firma_cli.py.
RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"

@test "respaldo_firma.py ejecutado como comando falla y manda al CLI" {
  run python3 "$RAIZ/scripts/respaldo_firma.py" firmar /no/existe/manifest.json
  [ "$status" -ne 0 ]
  [[ "$output" == *"respaldo_firma_cli.py"* ]]
}

@test "ninguna instruccion del repo manda a firmar con respaldo_firma.py" {
  run grep -rn --include='*.md' --include='*.py' --include='*.yaml' -E 'respaldo_firma\.py (firmar|verificar)' \
    "$RAIZ/docs" "$RAIZ/scripts" "$RAIZ/deploy" "$RAIZ/catalogo.yaml" "$RAIZ/README.md"
  [ "$status" -eq 1 ]
}
```
Ambos casos son rojos hoy (el primero sale 0; el segundo encuentra 4 líneas).

**Verificación**
```bash
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 2 --rojo 'bats tests/firma_cli.bats'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 2 'bats tests/firma_cli.bats'
```

**Commit**: `fix(respaldo): la firma offline se hace con el CLI; el modulo ya no sale 0 sin firmar` — rutas
`tests/firma_cli.bats scripts/respaldo_firma.py scripts/respaldo_firma_cli.py docs/CONTRATO-RESPALDO.md`.

## Tarea 3 — Un respaldo sin firma lo dice, y la restauración documenta la firma

**Pasos**
1. `scripts/backup.py`, antes de `print("Respaldo completo:", carpeta)` (`:126`): si
   `os.environ.get("RESPALDO_FIRMA_LLAVE", "").strip()` está vacío, escribe en **stderr**
   `AVISO: respaldo SIN FIRMA: no se restaura hasta firmarlo. Llevar solo manifest.json a la maquina offline del operador (la clave privada nunca va al VPS), firmar con python3 scripts/respaldo_firma_cli.py firmar <manifest.json> --salida <dir> y depositar la envoltura en el almacen RESPALDO_FIRMA_DIR`.
   El código de salida no cambia (0): firmar offline es un camino legítimo del contrato (§7).
   **Decisión explícita (crítica ronda 3, objeción 5):** el aviso se decide por la misma variable que usa
   `firmar_y_guardar` y no por su valor de retorno, sin tocar `respaldo_contrato.py` (contrato común de los 16 kits,
   en campaña de propagación ajena). Es equivalente hoy: `backup.py:115` llama `escribir_manifiesto` sin `ruta_llave`,
   y `respaldo_firma.py:241-247` devuelve `""` solo si la variable está vacía; si está puesta y la clave no existe,
   lanza `CODIGO_INSUMO` y el respaldo no termina. Si algún día se pasa `ruta_llave`, el aviso debe pasar a leer el
   retorno (plan aparte).
2. `deploy/README.md`, sección «## Restauración»: entre el párrafo de `:98-100` (termina en «y no se genera aquí.»)
   y el bloque ```` ```sh ```` de `:102`, inserta este párrafo literal (con una línea en blanco antes y después):

   > Firma del respaldo: instalar la clave pública de firma en `certs/respaldo-firma.pub` y exportar
   > `RESPALDO_FIRMA_DIR` (almacén de envolturas firmadas, de solo escritura). Un respaldo sin envoltura firmada en el
   > almacén no se restaura. La firma offline se hace en la máquina del operador, nunca en el VPS (la clave privada no
   > sale de allí): al terminar el respaldo se lleva solo `manifest.json`, se firma con
   > `python3 scripts/respaldo_firma_cli.py firmar <manifest.json> --salida <dir>` y la envoltura se deposita en el
   > almacén `RESPALDO_FIRMA_DIR` del host que restaura; nunca al momento de restaurar. Sin firma válida `check_backup.py` y `restore.py` salen con 6; sin clave
   > pública o sin almacén, con 5.

   (el texto va como párrafo normal, sin el `>` de cita).
   `README.md` (raíz), sección «## Respaldo y restauración»: después del párrafo que termina en «Docker repuebla el
   volumen con lo que la imagen trae).» (`README.md:56`), inserta el mismo párrafo literal (sin `>`), con una línea en
   blanco antes y después.
   `docs/RESPALDO-TRASPASO.md`, sección «## Restaurar en entorno aislado»: inserta como **paso 3** (y renumera los
   actuales 3-6 como 4-7) esta línea literal:
   `3. Instalar la clave pública de firma en `certs/respaldo-firma.pub` y exportar `RESPALDO_FIRMA_DIR` (almacén de envolturas firmadas). Un respaldo sin envoltura firmada en el almacén no se restaura. La firma offline se hace en la máquina del operador, nunca en el VPS (la clave privada no sale de allí): al terminar el respaldo se lleva solo `manifest.json`, se firma con `python3 scripts/respaldo_firma_cli.py firmar <manifest.json> --salida <dir>` y la envoltura se deposita en el almacén `RESPALDO_FIRMA_DIR` del host que restaura; nunca al momento de restaurar. Sin firma válida se sale con 6; sin clave pública o almacén, con 5.`
3. Códigos de salida de `check_backup` (menor de la revisión): en `scripts/check_backup.py:4-5` el docstring pasa a
   `Codigos de salida: 0 integro, 1 uso, 2 integridad o manifiesto invalido,` /
   `4 material sensible en claro dentro del respaldo, 5 falta un insumo de firma (clave publica fijada o almacen),` /
   `6 la firma falta o no valida.`; en `docs/CONTRATO-RESPALDO.md:33` la línea pasa a
   `   Códigos: 0 íntegro, 1 uso, 2 integridad, 4 material sensible en claro, 5 falta un insumo de firma, 6 la firma falta o no valida.`
   (`scripts/respaldo_firma.py:47-48`).
4. `tests/backup_restore.bats:7`: justo después de `load 'ayudante'` añade `bats_require_minimum_version 1.5.0`
   (lo exige `run --separate-stderr`; bats instalado: 1.13.0).
5. `catalogo.yaml`, lista `pendientes` (`:111`): añade el ítem
   `- instalar la clave publica de firma en certs/respaldo-firma.pub y el almacen WORM (RESPALDO_FIRMA_DIR)`.

**Tests de aceptación** — añade a `tests/backup_restore.bats` (al final) estos dos casos (literal):
```bash
@test "un respaldo sin clave de firma avisa por stderr que no se restaura hasta firmarlo" {
  unset RESPALDO_FIRMA_LLAVE
  run --separate-stderr python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  [[ "$stderr" == *"respaldo SIN FIRMA"* ]]
  [[ "$stderr" == *"respaldo_firma_cli.py firmar"* ]]
}

@test "un respaldo con clave de firma no avisa de falta de firma" {
  run --separate-stderr python3 "$KIT/scripts/backup.py"
  [ "$status" -eq 0 ]
  [[ "$stderr" != *"SIN FIRMA"* ]]
}
```
y la comprobación documental (literal, en `tests/catalogo.bats` al final):
```bash
@test "la restauracion documentada y el catalogo nombran la clave publica de firma y el almacen" {
  for f in "$BATS_TEST_DIRNAME/../README.md" "$BATS_TEST_DIRNAME/../deploy/README.md" "$BATS_TEST_DIRNAME/../docs/RESPALDO-TRASPASO.md"; do
    grep -q 'certs/respaldo-firma.pub' "$f"
    grep -q 'RESPALDO_FIRMA_DIR' "$f"
    grep -q 'respaldo_firma_cli.py firmar' "$f"
    grep -q 'nunca al momento de restaurar' "$f"
  done
  grep -q 'certs/respaldo-firma.pub' "$BATS_TEST_DIRNAME/../catalogo.yaml"
  for f in "$BATS_TEST_DIRNAME/../scripts/check_backup.py" "$BATS_TEST_DIRNAME/../docs/CONTRATO-RESPALDO.md"; do
    grep -q '5 falta un insumo de firma' "$f"
    grep -q '6 la firma falta o no valida' "$f"
  done
}
```
Rojos hoy: el primero de `backup_restore.bats` y el de `catalogo.bats`. El segundo de `backup_restore.bats` es de regresión
(ya pasa).

**Verificación**
```bash
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 3 --rojo 'bats tests/backup_restore.bats tests/catalogo.bats'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 3 'bats tests/backup_restore.bats tests/catalogo.bats'
```

**Commit**: `fix(respaldo): un respaldo sin firma lo avisa y la restauracion documenta la firma` — rutas
`scripts/backup.py scripts/check_backup.py README.md deploy/README.md docs/RESPALDO-TRASPASO.md docs/CONTRATO-RESPALDO.md catalogo.yaml tests/backup_restore.bats tests/catalogo.bats`.

## Tarea 4 — La clave de firma nace 0600 también en `certs/respaldo-firma.pub`

**Pasos**
1. `certs/respaldo-firma.pub:11-12`: reemplaza las dos líneas `openssl genpkey … -out ~/.config/hefesto/firma_ed25519.pem`
   y `chmod 600 …` por una sola línea de comentario con la misma sangría:
   `#         ( umask 077; openssl genpkey -algorithm ed25519 -out ~/.config/hefesto/firma_ed25519.pem )`.
   La línea `openssl pkey … -pubout` (`:13`) se conserva.
2. **No** se toca `tests/firma_permisos.bats` (tiene cambios ajenos pendientes en el checkout principal): el test va en
   un archivo nuevo.

**Tests de aceptación** — archivo nuevo `tests/firma_certs_permisos.bats` (literal):
```bash
#!/usr/bin/env bats
# El procedimiento escrito en certs/respaldo-firma.pub crea la clave privada sin ventana legible.
RAIZ="$(cd "$(dirname "$BATS_TEST_FILENAME")/.." && pwd)"

@test "certs/respaldo-firma.pub genera la clave dentro de umask 077 y sin chmod posterior" {
  run grep -nE 'openssl genpkey' "$RAIZ/certs/respaldo-firma.pub"
  [ "$status" -eq 0 ]
  [[ "$output" == *"umask 077"* ]]
  run grep -nE '^#[[:space:]]*chmod 600' "$RAIZ/certs/respaldo-firma.pub"
  [ "$status" -ne 0 ]
}
```
Rojo hoy (no hay `umask 077` y sí `chmod 600`).

**Verificación**
```bash
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 4 --rojo 'bats tests/firma_certs_permisos.bats'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 4 'bats tests/firma_certs_permisos.bats'
```

**Commit**: `security(respaldo): la clave de firma nace 0600 tambien segun certs/respaldo-firma.pub` — rutas
`certs/respaldo-firma.pub tests/firma_certs_permisos.bats`.

## Tarea 5 — Menores: ventana de impacto y comentario de la allowlist

**Pasos**
1. `docs/CONTRATO-RESPALDO.md:107-111`: reemplaza el párrafo que empieza en «**Cada cuánto**» por este texto literal:
   ```
   **Cada cuánto**: **al menos una vez al día**. El dump usa
   `--single-transaction --skip-lock-tables` y no bloquea las tablas. El respaldo
   detiene `proxy`, `cron` y `web` (la base sigue viva) mientras vuelca y
   empaqueta: esa es la ventana de coherencia y también la de indisponibilidad
   del CRM (ver `deploy/README.md`, «Qué se respalda y cada cuánto»). Copiar el
   respaldo (ya cifrado) fuera del VPS con la retención acordada y **probar la
   restauración una vez al mes**.
   ```
2. `.gitleaks.toml`: **no** se añade la tabla `[allowlist]`. Medido hoy: `gitleaks version` = 8.30.1 y una config de
   prueba con `[allowlist]` y `regexes = []` falla al cargar («must contain at least one check for: commits, paths,
   regexes, or stopwords»). Lo que se corrige es el comentario engañoso: reemplaza las líneas `:6-18` completas (desde
   «# Las plantillas de ejemplo NO quedan exentas» hasta «# excepcion que aparezca debe ser una decision consciente y
   documentada.»; `:6-10` también promete «La allowlist es de VALOR») por estas líneas literales:
   ```toml
   # Sin allowlist: este repo no versiona marcadores de posicion que se parezcan
   # a una credencial; las plantillas .env.example se escanean como cualquier otro
   # archivo. No se declara una tabla vacia porque gitleaks 8.30.1 (medido) la
   # rechaza al cargar. La primera excepcion que aparezca debe ser una decision
   # consciente y documentada, en forma de mapa [allowlist] con su regla.
   ```

**Tests de aceptación** (regresión y forma):
- `gitleaks detect --source . --config .gitleaks.toml --no-banner` sale 0 (la config parsea y no hay hallazgos).
- `tests/forma_r3.py` (abajo): `.gitleaks.toml` parsea con `tomllib`, **no** contiene la frase engañosa
  «La lista se declara en forma de mapa» ni «La allowlist es de VALOR» y contiene «Sin allowlist»; `docs/CONTRATO-RESPALDO.md` contiene
  «detiene `proxy`, `cron` y `web`» y no contiene «la ventana de impacto es la del empaquetado». Rojo hoy.

**Verificación**
```bash
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 5 --rojo 'python3 tests/forma_r3.py'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 5 'python3 tests/forma_r3.py'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 5 'gitleaks detect --source . --config .gitleaks.toml --no-banner'
```

Archivo nuevo `tests/forma_r3.py` (literal; se escribe **antes** del cambio, para el rojo):
```python
#!/usr/bin/env python3
# Forma de .gitleaks.toml y del contrato tras dolibarr-kit-r3 (sale 1 si algo falta).
import sys
import tomllib
from pathlib import Path

raiz = Path(__file__).resolve().parent.parent
texto = (raiz / ".gitleaks.toml").read_text(encoding="utf-8")
tomllib.loads(texto)  # tiene que seguir siendo TOML valido
contrato = (raiz / "docs" / "CONTRATO-RESPALDO.md").read_text(encoding="utf-8")
# Frases partidas entre líneas: se compacta el espacio antes de buscar.
plano = " ".join(contrato.split())
texto_plano = " ".join(texto.split())
fallas = []
if "La lista se declara en forma de mapa" in texto_plano:
    fallas.append(".gitleaks.toml promete una allowlist que no declara")
if "La allowlist es de VALOR" in texto_plano:
    fallas.append(".gitleaks.toml describe una allowlist inexistente")
if "Sin allowlist" not in texto_plano:
    fallas.append(".gitleaks.toml no dice que no hay allowlist")
if "la ventana de impacto es la del empaquetado" in plano:
    fallas.append("el contrato sigue diciendo que la ventana es la del empaquetado de los volúmenes")
if "detiene `proxy`, `cron` y `web`" not in plano:
    fallas.append("el contrato no dice que el respaldo detiene proxy, cron y web")
for f in fallas:
    print(f, file=sys.stderr)
sys.exit(1 if fallas else 0)
```

**Commit**: `docs(respaldo): ventana de impacto real y comentario de gitleaks sin allowlist fantasma` — rutas `tests/forma_r3.py docs/CONTRATO-RESPALDO.md .gitleaks.toml`.

## Tarea 6 — Tarea final: toda la evidencia sobre el HEAD final

Correr, en este orden, **después** de las Tareas 1-5 (objeción 1: la evidencia cubre los 4 commits heredados):

```bash
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 final 'bash -c "set -o pipefail; bats --tap tests/ | tee /dev/stderr | { ! grep -E \"^ok .* # skip\"; }"'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 final 'python3 tests/forma_r3.py'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 final 'bash scripts/coolify-check.sh deploy compose.yaml'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 final 'bash -c "set -o pipefail; bash tests/ensayo_restauracion_real.sh 2>&1 | tee /dev/stderr | grep \"RESULTADO: ciclo de respaldo y restauracion verificado\" >/dev/null"'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 final 'ruff check --select F scripts tests/forma_r3.py'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 final 'red-team-fuzzer .'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 final 'universal-pattern-detector --with-semgrep .'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 final 'gitleaks detect --source . --config .gitleaks.toml --no-banner'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 final 'bash -c "! git log bb067cb..HEAD --format=%B | grep -iE \"co-authored-by|generated with\""'
env -C /home/cesar/ai-worktrees/r3/hefesto-crm-dolibarr-mariadb bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh dolibarr-kit-r3 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all)\""'
```

Salida esperada: todos salen 0. `bats tests/` incluye `backup_restore.bats` (28 casos), `destino_vacio.bats`,
`firma_permisos.bats`, `firma_cli.bats`, `firma_certs_permisos.bats` y `catalogo.bats`, ninguno en `skip` por falta de
`age-keygen` u `openssl`: el comando sale ≠ 0 si alguna línea TAP es `ok … # skip` (bats sale 0 con skips, por eso
se filtra la salida TAP). Si sale ≠ 0 por un skip, `bloqueo.md` y PARA: no es verde. `ruff` no tiene configuración en el repo
(no hay `pyproject.toml` ni `ruff.toml`) y con las reglas que aplica este host `ruff check scripts` da 23 hallazgos
previos de estilo (E402, E741, PLW1510…) en archivos que este plan sí toca; por eso se corre `--select F` (errores
reales: nombres indefinidos, imports sin uso). Medido el 10-dic: `ruff check --select F scripts` → «All checks
passed!», exit 0. Si sale ≠ 0, `bloqueo.md` con la salida y PARA; no se corrige estilo previo.

Sin commit (solo evidencia).

## Fuera de alcance

- `docs/CONTRATO-RESPALDO.md:179-182` («El respaldo se firma en el momento (el servidor tiene la clave)») contradice
  `certs/respaldo-firma.pub:9` («nunca en el servidor de respaldo»). Contradicción declarada; la resuelve la campaña
  de propagación de `respaldo_firma`, no este plan.

- Repos hermanos de la campaña de propagación y los cambios ajenos sin commitear del checkout principal
  (`scripts/respaldo_firma.py`, `tests/firma_permisos.bats` de umask explícito): los decide quien lleva la campaña.
- Revertir o rehacer los commits heredados `fdb6d44`, `fc826a8`, `9f9a817`, `514b8c6`.
- Conectar `extraer_tar_seguro` a `scripts/restore.py:184-187` (deuda explícita, ver «Alcance heredado»).
- Push, PR, merge, release, Coolify, CI de GitHub (el repo no tiene `.github/`).

## Crítica opus ronda 3 (10-dic): resolución (ronda 4 de sellado)

1. `ruff check --select F scripts tests/forma_r3.py` (medido: exit 0); el estilo previo queda fuera.
2. `bats --tap` filtrado: un `# skip` hace fallar la evidencia.
3. `.gitleaks.toml:6-18` reemplazado completo, «8.30.1 (medido)», y `forma_r3.py` revisa «La allowlist es de VALOR».
4. `README.md` raíz recibe el párrafo de firma; entra al test de `catalogo.bats` y al commit de la Tarea 3.
5. Aviso SIN FIRMA: decisión explícita de no tocar `respaldo_contrato.py`, con la equivalencia medida.
- Nota no bloqueante sobre `--conservar` y la clave efímera: aceptada sin cambio (la clave es efímera y el directorio
  es del ensayo, fuera del repo).

## Crítica opus ronda 4 (10-dic): resolución (ronda 5 de sellado)

1. `forma_r3.py` compacta los espacios (`" ".join(….split())`) del contrato y de `.gitleaks.toml` antes de buscar:
   la frase vieja partida entre `CONTRATO-RESPALDO.md:108-109` ahora sí se detecta.
2. Seguridad: la documentación de restauración ya no manda a firmar un respaldo sin firma al restaurarlo. Texto nuevo
   en las tres inserciones: sin envoltura firmada no se restaura; la firma offline solo al terminar el respaldo y antes
   de copiarlo fuera del VPS, nunca al restaurar. Aviso de `backup.py` reescrito igual; `catalogo.bats` exige
   «nunca al momento de restaurar».

## Crítica opus ronda 5 (10-dic): resolución

1. Seguridad: aviso de `backup.py` y frase de las tres inserciones reescritos con el texto literal del crítico: la
   firma offline va en la máquina del operador (solo `manifest.json` sale del VPS; la privada nunca entra), con
   `--salida <dir>` (existe: `respaldo_firma_cli.py:8,39-40`) y la envoltura se deposita en `RESPALDO_FIRMA_DIR`.
   Las cadenas que exigen los tests (`respaldo SIN FIRMA`, `respaldo_firma_cli.py firmar`, `nunca al momento de
   restaurar`) se conservan. La contradicción de `CONTRATO-RESPALDO.md:179-182` queda declarada en «Fuera de alcance».

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. La única objeción de la ronda 5 (de seguridad: la documentación empujaba a llevar la
clave privada al VPS) se aplicó con el texto literal que propuso el crítico; no queda objeción abierta. Lo único
pendiente es la contradicción previa de `CONTRATO-RESPALDO.md:179-182`, que es documentación de la campaña común
(16 kits) y queda declarada fuera de alcance: no bloquea la construcción, no cambia ningún test y este plan ya no
la repite en ninguna instrucción nueva.

PLAN_LISTO
