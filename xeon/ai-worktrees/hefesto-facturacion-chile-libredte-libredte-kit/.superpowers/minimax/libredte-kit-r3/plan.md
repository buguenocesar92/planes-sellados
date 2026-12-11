# Plan r3 · hefesto-facturacion-chile-libredte · DTE sintético con su receptor en el ensayo (`libredte-kit-r3`)

Repo: `/home/cesar/ai-worktrees/hefesto-facturacion-chile-libredte-libredte-kit`, rama `feature/minimax-libredte-kit`
(HEAD `f39c668`). Base de revisión: `67ef0c8` (HEAD cuando se selló `libredte-kit-r2`), para que la revisión vea también
los dos commits de r2 (`9cf4edc`, `f39c668`), que nunca se revisaron. El remoto no tiene `develop`.
Arquitecto: Claude Opus (10-dic). Constructor: Sonnet headless. Zona sensible: datos personales (RUT) y respaldo cifrado.

## Datos de cliente: no

Todo dato del ensayo es sintético (RUT de mentira, proyectos `libredte-ensayo-*`, sandbox en `~/.cache`).

## Diagnóstico

`libredte-kit-r2` quedó parado en su Tarea 2 (`.superpowers/minimax/libredte-kit-r2/bloqueo.md`). Hechas y en verde en
`libredte-kit-r2/verificacion.txt`: Tarea 1 (`9cf4edc`, líneas 1-32), Tarea 3 (`f39c668`, líneas 33-51) y Tarea 4
(líneas 52-82). Pendientes: la Tarea 2 (ensayo) y la final. Este r3 parte de ese estado y no toca los commits de r2.

Hueco del plan r2 (medido por el constructor con el ensayo real `--conservar`; salidas de `psql` en
`libredte-kit-r2/reporte.md`, secciones «FKs a libredte_contribuyente», «d billing_dteemitido» y «count de las tablas»):
1. Las dos tablas de DTE con FK a `libredte_contribuyente(id)` tienen otra FK NOT NULL a una tabla **vacía** tras el
   `setup`: `billing_dteemitido.receptor_id → billing_receptor(id)` (count 0) y `billing_dterecibido.emisor_id →
   billing_emisor(id)` (count 0). El r2 prohibía insertar en otras tablas: sin un receptor no hay DTE posible.
   **Decisión del arquitecto:** se usa solo `billing_dteemitido` y se inserta **un** `billing_receptor` sintético del
   mismo contribuyente. Nada en `billing_emisor` ni en `billing_dterecibido`.
2. `tipo_dte_id` es FK a `billing_tipodte(id)` (smallint identity); el código SII 33 vive en `billing_tipodte.codigo`
   (`UNIQUE`, `CHECK codigo >= 0`; 11 filas tras el `setup`). La regla r2 «`ORDER BY id LIMIT 1`» habría elegido un tipo
   cualquiera. **Decisión:** `(SELECT id FROM billing_tipodte WHERE codigo=33)`; si no existe, la subconsulta da NULL, la
   columna NOT NULL lo rechaza y `ON_ERROR_STOP=1` hace caer el `INSERT` (y el ensayo muere con su mensaje).
3. `billing_receptor.pais_id` es NOT NULL FK a `libredte_pais(id)`. Su conteo tras el `setup` **no** se midió; se toma
   `(SELECT id FROM libredte_pais ORDER BY id LIMIT 1)`, igual que `comuna_id` en `tests/ensayo-restauracion.sh:212`. Si
   la tabla estuviera vacía, el `INSERT` cae (NOT NULL) y el ensayo muere: el constructor para y escribe `bloqueo.md`.
4. Esquema exacto (de `\d` en `reporte.md` de r2). `billing_dteemitido`, NOT NULL sin default: `folio bigint`,
   `periodo integer` (`CHECK periodo >= 0`), `fecha date`, `iva bigint`, `total bigint`, `xml_base64 text`,
   `revision_estado varchar(100)`, `revision_detalle text`, `fecha_hora_creacion timestamptz`, `contribuyente_id`,
   `usuario_id`, `receptor_id`, `tipo_dte_id`; `id` es identity; `UNIQUE (contribuyente_id, tipo_dte_id, folio)`.
   `billing_receptor`, NOT NULL sin default: `rut integer`, `dv varchar(1)`, `codigo_interno varchar(20)`,
   `razon_social varchar(100)`, `giro varchar(40)`, `telefono varchar(30)`, `correo varchar(80)`,
   `direccion varchar(70)`, `ciudad varchar(20)`, `numero_identificacion varchar(20)`, `contribuyente_id`, `pais_id`;
   `comuna_id` admite NULL; `UNIQUE (contribuyente_id, codigo_interno)`.
5. Lo que r2 añadía al ensayo además del DTE (log del `setup`, `web`/`caddy` healthy, marca del destino, auditoría con
   `"operacion": "restore"`) **no se ejecutaron en r2** (se paró en el paso 0 con el script sin cambios): su primera
   corrida es la de este r3. Efecto previsto: con `web` y `caddy` arriba, `backup.py:235-239` relanza
   `dc("up","-d",*activos_antes)` sin `--no-deps` y, como `web` depende de `setup`, vuelve a correr el job (`migrate`,
   `collectstatic --clear`, `seed`); si eso falla `backup.py` solo deja `AVISO: no se pudieron levantar` y el ensayo
   muere con «el respaldo no devolvio los servicios» → `bloqueo.md` con `backup.log`, sin tocar `backup.py`. Líneas verificadas hoy
   en el archivo: `setup` en `:202-203`, `INSERT` en `:208-213`, respaldo en `:223-224`, paso 8 en `:268-273`, paso 9 en
   `:275-279`, `log` en `:42`. `compose.yaml:222-224` (`web` depende de `setup` con `service_completed_successfully`),
   `kit_entorno.py:59` (`SERVICIOS_ESCRITURA`), `backup.py:235-239` (relanza con `dc("up","-d",*activos_antes)` y solo
   deja `AVISO` si falla), `respaldo_contrato.py:359` (`json.dumps` con separadores por defecto).
6. Defecto nuevo encontrado al preparar este r3: `tests/ensayo-restauracion.sh:192` hace `mkdir -p "$SANDBOX"` sin
   borrar restos, y `preparar_llaves` (`:121`) usa `age-keygen -o "$SANDBOX/age.key"`, que **no sobrescribe** (medido hoy
   con age v1.3.1: `failed to open output file … file exists`, rc=1). Una corrida con `--conservar` (o una que muera
   antes del `trap`) deja `age.key` y la siguiente muere con «no se pudo generar el par age del ensayo». El arquitecto
   ya borró a mano el sandbox que dejó el paso 0 de r2. → Tarea 1, paso 1.
7. `shellcheck -S warning tests/ensayo-restauracion.sh` sobre el HEAD actual sale **1** (medido hoy): SC2034 en `:43`
   (`FALLO` se asigna en `:40` y `:43` y nunca se lee) y SC2155 en `:137` (`export AGE_RECIPIENT="$(…)"`). Sin
   arreglarlos el verde estático es inalcanzable. → Tarea 1, paso 1b.
8. Restos de otra corrida en `logs/` o `restore-report.json` harían pasar las comprobaciones nuevas del paso 9 sin que
   la restauración actual escriba nada (`preflight`, `:52-54`, solo rechaza el `.env`). → Tarea 1, paso 1c.
9. `restore.py:242-244` extrae media con `tar -xzf` **encima** del volumen, sin vaciarlo: un fichero nuevo del destino
   sobrevive aunque se sobrescriba media. La marca de media del paso 8 se escribe sobre un fichero **que está en el
   respaldo** (el logo sintético): una sobrescritura la borraría. → Tarea 1, paso 6.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (tope que fijó César). Todas las objeciones están incorporadas: ronda 1 (shellcheck
previo, restos en `logs/`, diagnóstico sin editar el script, `/tmp`, marca de media sobre un fichero del respaldo),
ronda 2 (sin `--exit-code-from`, `cat` del `setup.log`, prueba de la guarda de `preflight`, rutas de las mutaciones,
numeración, evidencia de servicios tras el respaldo; la mutación de `operacion="restore"` con el ensayo real queda
como deuda declarada en «Fuera de alcance»), ronda 3 (`trap` antes de crear nada, prueba de la guarda con
precondiciones), ronda 4 (Tarea final autocontenida, mensajes de `die` distintos, rojo de `shellcheck`, limpieza
manual de huérfanos; la edición de `quitar_resto` queda como deuda declarada) y ronda 5 (líneas por contenido,
`up -d --wait` de las dependencias, guarda sobre `logs/` entero, `rm` rechazado no bloquea). Se sella con
`ARQ_CRITICA_PLAN=0` para no abrir una sexta ronda; cualquier caso no previsto detiene al constructor con `bloqueo.md`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un script de ensayo con SQL literal; no hay variación que abstraer.

## Reglas para el constructor

- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación con
  `env -C /home/cesar/ai-worktrees/hefesto-facturacion-chile-libredte-libredte-kit bash $S/verificar.sh libredte-kit-r3 <N|final> [--rojo] '<comando>'`.
- Los números de línea del script son los del HEAD `f39c668` **antes** de editar. Cada cambio se ubica por el
  contenido que cita el plan, no por número (los pasos meten líneas y desplazan las siguientes).
- TDD en la Tarea 1: primero el `--rojo` (sale 0 = el comando falló), luego el cambio y luego los verdes.
- Commit: `git -C <repo> commit --only -m "<mensaje literal>" -- <rutas>`. Sin `Co-Authored-By` ni atribución a IA.
- Prohibido: `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, subir `CARGA_MAX`, reset duro, force-push, borrar ramas o
  worktrees, editar `verificacion.txt`, `plan.md` o `critica-plan.md`, push/PR/merge, `gh`. Docker solo dentro de
  «Docker permitido». No tocar archivos que no nombre la tarea. Nunca imprimir ni pasar por argv el token de Coolify.
- Si un comando falla de forma no prevista o un hook bloquea: parar y escribir
  `.superpowers/minimax/libredte-kit-r3/bloqueo.md` con el comando y la salida. No improvisar.

## Tarea 1: el ensayo real mete un DTE con su receptor y prueba lo que dice

Archivo único: `tests/ensayo-restauracion.sh`.

**Pasos**
1. Arriba, junto a `RUT_SINTETICO`/`DV_SINTETICO` (líneas 37-38), añadir:
   ```bash
   # El receptor del DTE sintetico: otro RUT de mentira, del mismo contribuyente.
   RUT_RECEPTOR=19777777
   DV_RECEPTOR=K
   ```
   Y en la línea 192, **antes** de `mkdir -p "$SANDBOX"`, añadir la línea `rm -rf "$SANDBOX"` con el comentario
   `# Restos de una corrida con --conservar: age-keygen -o no sobrescribe la llave.` encima. `SANDBOX` siempre es
   `"$CACHE/ensayo"` (línea 28), nunca vacío. Además, mover `trap 'limpiar' EXIT` de la línea 197 a la línea
   siguiente a `preflight` (191), antes del `rm -rf "$SANDBOX"`: hoy `preparar_red`, `crear_env` (escribe `.env`) y
   `preparar_llaves` pueden morir antes del `trap` y dejan `.env` y la red, y desde ahí toda corrida muere en
   `preflight`. Es seguro: `preflight` (con el paso 1c) ya garantiza que no hay `.env`, `logs/` ni
   `restore-report.json` previos, así que `limpiar` solo borra lo de esta corrida, y `quitar_resto` tolera que no haya
   nada (`|| true`). Debe quedar **una sola** línea `trap 'limpiar' EXIT`.
1b. Shellcheck limpio: borrar la línea 40 (`FALLO=0`) y, en `die` (línea 43), quitar `FALLO=1; ` (queda
   `die(){ printf '[ensayo] ERROR: %s\n' "$*" >&2; exit 1; }`). La línea 137 pasa a ser dos:
   `  AGE_RECIPIENT="$(age-keygen -y "$SANDBOX/age.key")"` y `  export AGE_RECIPIENT`. Antes de editar, comprobar que
   `grep -n FALLO tests/ensayo-restauracion.sh` da exactamente dos líneas: `FALLO=0` y la de `die(){ … FALLO=1; exit 1; }`.
1c. En `preflight`, justo después del `if [ -f "$RAIZ/.env" ]; then … fi` (líneas 52-54), añadir:
   ```bash
   if [ -e "$RAIZ/logs" ] || [ -e "$RAIZ/restore-report.json" ]; then
     die "quedan logs/ o restore-report.json de otra corrida: borrarlos y volver a lanzarlo"
   fi
   ```
2. Línea 202 (`compose "$PROY_ORIGEN" up --no-deps setup >/dev/null 2>&1 \`) pasa a ser
   `compose "$PROY_ORIGEN" up --no-deps --no-log-prefix setup > "$SANDBOX/setup.log" 2>&1 \`
   (sin `--exit-code-from`: activa `--abort-on-container-exit` y podría bajar `db`, `valkey` y el core API). La línea 203
   pasa a ser `  || { cat "$SANDBOX/setup.log"; die "el job de instalacion (migraciones y catalogos) no termino bien"; }`.
   La puerta real es el `Listo`: `scripts/setup.sh` corre con `set -eu` (`:11`) y solo lo imprime al final (`:90`).
   Además, la línea 200 (`compose "$PROY_ORIGEN" up -d db valkey libredte-lib-core-api >/dev/null 2>&1 \`) pasa a ser
   `compose "$PROY_ORIGEN" up -d --wait db valkey libredte-lib-core-api >/dev/null 2>&1 \` (su `|| die …` queda igual):
   con `--no-deps` el `setup` no espera los `service_healthy` de `compose.yaml:190-196`, y el `seed` llama al core API
   (`start_period 10s`, `compose.yaml:170-175`); con la puerta del `Listo` una carrera ahí sería una caída dura.
   Tras la línea 203 y antes del `log "job de instalacion terminado"`:
   ```bash
   grep -qF '==> Listo: LibreDTE Slim' "$SANDBOX/setup.log" || { cat "$SANDBOX/setup.log"; die "el setup no dijo Listo"; }
   log "setup: $(grep -F '==> Listo: LibreDTE Slim' "$SANDBOX/setup.log" | head -1)"
   ```
3. Justo después del `log "job de instalacion terminado"`:
   ```bash
   compose "$PROY_ORIGEN" up -d --wait --no-deps web caddy > "$SANDBOX/web-caddy.log" 2>&1 \
     || { cat "$SANDBOX/web-caddy.log"; compose "$PROY_ORIGEN" ps; compose "$PROY_ORIGEN" logs --no-color --tail 50 web caddy; die "web y caddy no quedaron healthy"; }
   log "web y caddy healthy"
   ```
   (`--no-deps` porque `web` depende de `setup` con `service_completed_successfully`, `compose.yaml:222-224`.)
   Y justo después de la línea del respaldo que termina en `|| { cat "$SANDBOX/backup.log"; die "el respaldo fallo"; }` (`:223-224`):
   ```bash
   ! grep -q "AVISO: no se pudieron levantar" "$SANDBOX/backup.log" || { cat "$SANDBOX/backup.log"; die "el respaldo no devolvio los servicios"; }
   log "servicios del origen tras el respaldo: $(compose "$PROY_ORIGEN" ps --status running --services | tr '\n' ' ')"
   ```
   (solo evidencia: el ensayo no muere por esa línea; el destino es otro proyecto, así que un `setup` relanzado en el
   origen no interfiere.)
4. Dentro del **mismo** `psql -c "…"` de las líneas 208-213, después del `INSERT INTO libredte_contribuyente … ;` y
   antes de la línea `\"" >/dev/null 2>&1 || die …`, añadir estas líneas, **literal** (van sin sangría, como las de arriba):
   ```sql
   INSERT INTO billing_receptor (rut, dv, codigo_interno, razon_social, giro, telefono, correo, direccion, ciudad, numero_identificacion, comuna_id, contribuyente_id, pais_id)
   SELECT ${RUT_RECEPTOR}, '${DV_RECEPTOR}', 'ENSAYO', 'RECEPTOR DE ENSAYO', 'GIRO DE ENSAYO', '', '', 'DIRECCION DE ENSAYO', 'ENSAYO', '', NULL, (SELECT id FROM libredte_contribuyente WHERE rut=${RUT_SINTETICO}), (SELECT id FROM libredte_pais ORDER BY id LIMIT 1);
   INSERT INTO billing_dteemitido (folio, periodo, fecha, iva, total, xml_base64, revision_estado, revision_detalle, fecha_hora_creacion, contribuyente_id, usuario_id, receptor_id, tipo_dte_id)
   SELECT 1, 202612, current_date, 0, 0, 'ENSAYO', 'ENSAYO', 'ENSAYO', now(), (SELECT id FROM libredte_contribuyente WHERE rut=${RUT_SINTETICO}), (SELECT id FROM auth_user WHERE username='ensayo'), (SELECT id FROM billing_receptor WHERE rut=${RUT_RECEPTOR}), (SELECT id FROM billing_tipodte WHERE codigo=33);
   ```
   Ninguna otra tabla recibe filas. Justo después de ese bloque (tras su `|| die "no se pudieron meter los datos sinteticos"`):
   ```bash
   DTE_ORIGEN="$(consultar "$PROY_ORIGEN" "SELECT count(*) FROM billing_dteemitido d JOIN libredte_contribuyente c ON c.id=d.contribuyente_id JOIN billing_receptor r ON r.id=d.receptor_id JOIN billing_tipodte t ON t.id=d.tipo_dte_id WHERE c.rut=${RUT_SINTETICO} AND r.rut=${RUT_RECEPTOR} AND t.codigo=33 AND d.folio=1")"
   [ "$DTE_ORIGEN" = "1" ] || die "el DTE sintetico no quedo en el origen ('${DTE_ORIGEN:-vacio}')"
   log "DTE sintetico dentro (tipo 33, folio 1)"
   ```
   Si el ensayo muere con «no se pudieron meter los datos sinteticos», **no** se edita el script para diagnosticar: se
   corre `bash tests/ensayo-restauracion.sh --conservar` (morirá igual, dejando el origen arriba) y luego, literal desde
   la raíz, la consulta de diagnóstico
   `docker compose --project-directory . -p libredte-ensayo-origen -f compose.yaml -f tests/compose.ensayo.yaml exec -T db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT (SELECT count(*) FROM libredte_pais) AS paises, (SELECT count(*) FROM billing_tipodte WHERE codigo=33) AS tipo33, (SELECT count(*) FROM libredte_contribuyente) AS contribuyentes"'`;
   se limpia con el bloque de limpieza de abajo y se escribe `bloqueo.md` con las dos salidas. No cambia el SQL por su cuenta.
5. Paso 7 del script (comprobaciones), después del `log "el secreto de state volvio"`:
   ```bash
   DTE_DEVUELTO="$(consultar "$PROY_DESTINO" "SELECT count(*) FROM billing_dteemitido d JOIN libredte_contribuyente c ON c.id=d.contribuyente_id JOIN billing_receptor r ON r.id=d.receptor_id JOIN billing_tipodte t ON t.id=d.tipo_dte_id WHERE c.rut=${RUT_SINTETICO} AND r.rut=${RUT_RECEPTOR} AND t.codigo=33 AND d.folio=1")"
   [ "$DTE_DEVUELTO" = "1" ] || die "el DTE NO ha vuelto ('${DTE_DEVUELTO:-vacio}')"
   log "el DTE volvio"
   ```
6. Paso 8 (líneas 268-273). **Antes** de relanzar `restore.py`, marcar el destino y comprobar la marca:
   ```bash
   consultar "$PROY_DESTINO" "UPDATE libredte_contribuyente SET razon_social='MARCA DESTINO' WHERE rut=${RUT_SINTETICO}" >/dev/null
   compose "$PROY_DESTINO" run --rm --no-deps -T --entrypoint sh setup -c "printf marca > /var/lib/slim/media/contribuyentes/${RUT_SINTETICO}/logo-${RUT_SINTETICO}" >/dev/null 2>&1 \
     || die "no se pudo marcar el fichero de media del destino"
   [ "$(consultar "$PROY_DESTINO" "SELECT razon_social FROM libredte_contribuyente WHERE rut=${RUT_SINTETICO}")" = "MARCADESTINO" ] \
     || die "no se pudo marcar la base del destino (UPDATE fallido o sin el contribuyente)"
   ```
   (`consultar` quita los espacios: `MARCA DESTINO` se lee `MARCADESTINO`. La marca de media va **encima del logo
   restaurado**, un fichero que sí está en el respaldo: `restore.py:242-244` extrae con `tar` encima del volumen, así
   que una marca en un fichero nuevo sobreviviría a una sobrescritura y no probaría nada.) Después de la línea
   `log "destino ocupado rechazado con codigo 5"`:
   ```bash
   RAZON_DESTINO="$(consultar "$PROY_DESTINO" "SELECT razon_social FROM libredte_contribuyente WHERE rut=${RUT_SINTETICO}")"
   MARCA_MEDIA="$(compose "$PROY_DESTINO" run --rm --no-deps -T --entrypoint sh setup \
     -c "cat /var/lib/slim/media/contribuyentes/${RUT_SINTETICO}/logo-${RUT_SINTETICO} 2>/dev/null" 2>/dev/null | tr -d '[:space:]')"
   [ "$RAZON_DESTINO" = "MARCADESTINO" ] && [ "$MARCA_MEDIA" = "marca" ] \
     || die "el destino ocupado fue sobrescrito (razon='${RAZON_DESTINO:-vacio}', media='${MARCA_MEDIA:-vacio}')"
   log "el destino ocupado quedo intacto"
   ```
7. Paso 9 (líneas 275-279). Sustituir el bloque `if grep -qF "$RUT_SINTETICO" … 2>/dev/null; then … fi` por:
   ```bash
   [ -f "$RAIZ/logs/restore-audit.log" ] || die "falta el log de auditoria"
   grep -qF '"operacion": "restore"' "$RAIZ/logs/restore-audit.log" || die "la restauracion no quedo en la auditoria"
   [ -f "$RAIZ/restore-report.json" ] || die "falta el informe de restauracion"
   if grep -qF -e "$RUT_SINTETICO" -e "$RUT_RECEPTOR" "$RAIZ/logs/restore-audit.log" "$RAIZ/restore-report.json"; then
     die "un RUT aparecio en el log de auditoria o en el informe"
   fi
   ```
   (sin `2>/dev/null`: un archivo ausente ya murió arriba). El `log` de la línea 279 se conserva.
8. Nada más cambia: ni los proyectos, ni la red, ni `quitar_resto`, ni `limpiar` (salvo mover el `trap`, paso 1).
   Deuda declarada: `quitar_resto` (`:85-99`) depende de `compose down` (necesita el `.env`) y su `docker rm -f` solo
   nombra `db-1`/`setup-1`; tras un SIGKILL sin `.env`, `web`/`caddy`/`valkey`/core API del origen quedarían huérfanos.
   No se toca en este r3: el bloque de limpieza manual de abajo los cubre.

Limpieza si alguna corrida usa `--conservar` (solo para diagnosticar un fallo; el verde no lo usa), en este orden y desde la raíz:
```bash
DC='docker compose --project-directory . -f compose.yaml -f tests/compose.ensayo.yaml'
$DC -p libredte-ensayo-origen down; $DC -p libredte-ensayo-destino down
docker ps -aq --filter label=com.docker.compose.project=libredte-ensayo-origen | xargs -r docker rm -f
docker ps -aq --filter label=com.docker.compose.project=libredte-ensayo-destino | xargs -r docker rm -f
docker network rm libredte-ensayo-net
rm -f .env restore-report.json && rm -rf logs
```
(los dos `docker ps … | xargs docker rm -f` cubren el caso en que `down` falle por faltar el `.env`; van por
separado porque varios filtros `label` se combinan con AND.)
(los volúmenes `libredte-ensayo-origen_*`/`-destino_*` y el sandbox los borra la siguiente corrida: `quitar_resto` y el paso 1.)

**Tests de aceptación**
- Rojo (antes de editar): el comando estático de abajo sale 1 (hoy además `shellcheck -S warning` sale 1; ninguno de esos textos existe hoy; medido: `grep -c
  RUT_RECEPTOR tests/ensayo-restauracion.sh` = 0).
- Verde estático: el mismo comando sale 0, y `bash -n` y `shellcheck -S warning` salen 0.
- Verde real (Docker, **después del commit**): con un sandbox viejo sembrado (`age.key` presente, que sin el paso 1
  hace morir el ensayo), `bash tests/ensayo-restauracion.sh` sale 0 y su salida contiene, cada una como línea completa
  salvo la primera: una línea que empieza por `[ensayo] setup:` y contiene `==> Listo: LibreDTE Slim`;
  `[ensayo] web y caddy healthy`; `[ensayo] DTE sintetico dentro (tipo 33, folio 1)`; `[ensayo] el DTE volvio`;
  `[ensayo] el destino ocupado quedo intacto`; y una que contiene `[ensayo] OK`.

**Verificación**
```bash
bash $S/verificar.sh libredte-kit-r3 1 'shellcheck --version'
bash $S/verificar.sh libredte-kit-r3 1 --rojo 'shellcheck -S warning tests/ensayo-restauracion.sh'
bash $S/verificar.sh libredte-kit-r3 1 --rojo 'bash -c "grep -q RUT_RECEPTOR=19777777 tests/ensayo-restauracion.sh && grep -q \"codigo=33\" tests/ensayo-restauracion.sh && grep -q \"Listo: LibreDTE Slim\" tests/ensayo-restauracion.sh && grep -q \"web y caddy healthy\" tests/ensayo-restauracion.sh && grep -q \"el DTE NO ha vuelto\" tests/ensayo-restauracion.sh && grep -q \"quedo intacto\" tests/ensayo-restauracion.sh && grep -q \"falta el log de auditoria\" tests/ensayo-restauracion.sh && grep -q \"age-keygen -o no sobrescribe\" tests/ensayo-restauracion.sh && grep -q \"de otra corrida\" tests/ensayo-restauracion.sh && ! grep -q FALLO tests/ensayo-restauracion.sh && grep -A1 -x preflight tests/ensayo-restauracion.sh | grep -qx \"trap .limpiar. EXIT\" && [ \$(grep -c \"^trap .limpiar. EXIT\" tests/ensayo-restauracion.sh) -eq 1 ]"'
bash $S/verificar.sh libredte-kit-r3 1 'bash -c "grep -q RUT_RECEPTOR=19777777 tests/ensayo-restauracion.sh && grep -q \"codigo=33\" tests/ensayo-restauracion.sh && grep -q \"Listo: LibreDTE Slim\" tests/ensayo-restauracion.sh && grep -q \"web y caddy healthy\" tests/ensayo-restauracion.sh && grep -q \"el DTE NO ha vuelto\" tests/ensayo-restauracion.sh && grep -q \"quedo intacto\" tests/ensayo-restauracion.sh && grep -q \"falta el log de auditoria\" tests/ensayo-restauracion.sh && grep -q \"age-keygen -o no sobrescribe\" tests/ensayo-restauracion.sh && grep -q \"de otra corrida\" tests/ensayo-restauracion.sh && ! grep -q FALLO tests/ensayo-restauracion.sh && grep -A1 -x preflight tests/ensayo-restauracion.sh | grep -qx \"trap .limpiar. EXIT\" && [ \$(grep -c \"^trap .limpiar. EXIT\" tests/ensayo-restauracion.sh) -eq 1 ] && bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh"'
# después del commit de la tarea (primero la guarda del paso 1c, luego el ensayo real):
bash $S/verificar.sh libredte-kit-r3 1 'bash -c "{ test ! -e logs && test ! -e .env && mkdir -p logs && : > logs/restore-audit.log; } || exit 2; out=\$(bash tests/ensayo-restauracion.sh 2>&1); rc=\$?; rm -rf logs; printf \"%s\n\" \"\$out\"; [ \$rc -eq 1 ] && grep -q \"de otra corrida\" <<<\"\$out\" && test ! -e .env"'
bash $S/verificar.sh libredte-kit-r3 1 'bash -c "set -o pipefail; C=\${XDG_CACHE_HOME:-\$HOME/.cache}/hefesto-libredte-ensayos; O=\$C/ensayo-r3.out; git diff --quiet HEAD -- tests/ensayo-restauracion.sh scripts/ compose.yaml tests/compose.ensayo.yaml && test ! -e logs/restore-audit.log && test ! -e restore-report.json && mkdir -p \$C/ensayo && : > \$C/ensayo/age.key && bash tests/ensayo-restauracion.sh 2>&1 | tee \$O && grep -q \"^\[ensayo\] setup: .*==> Listo: LibreDTE Slim\" \$O && grep -qx \"\[ensayo\] web y caddy healthy\" \$O && grep -qxF \"[ensayo] DTE sintetico dentro (tipo 33, folio 1)\" \$O && grep -qx \"\[ensayo\] el DTE volvio\" \$O && grep -qx \"\[ensayo\] el destino ocupado quedo intacto\" \$O && grep -q \"\[ensayo\] OK\" \$O; rc=\$?; rm -f \$O; exit \$rc"'
```
La salida va a `~/.cache/hefesto-libredte-ensayos/ensayo-r3.out` (fuera de `/tmp` y del `$SANDBOX`, que `limpiar`
borra) y se borra en la misma cadena conservando el código de salida. El `git diff --quiet HEAD` inicial prueba que el ensayo corrió sobre lo commiteado; `pipefail` y `&&` hacen que cuente
el código de salida del ensayo. `shellcheck --version` es requisito (medido hoy: 0.11.0); si falta, `bloqueo.md` y parar.

**Commit:** `test(libredte): el ensayo mete un DTE con su receptor, guarda el log del setup y comprueba que el destino ocupado queda intacto` — rutas: `tests/ensayo-restauracion.sh`.

## Tarea 2: evidencia de r2 renovada en este slug (sin cambios de código)

Las Tareas 1, 3 y 4 de r2 están commiteadas y registradas en `libredte-kit-r2/verificacion.txt` (sus rojos en las
líneas 1-6 y 36-37). Esta tarea **no** tiene rojo: no cambia código; solo vuelve a correr sus verdes sobre el HEAD
actual para que `libredte-kit-r3/verificacion.txt` los tenga. Se corre después del commit de la Tarea 1.

**Pasos**
1. Recrear los tres scripts de mutación de r2, **literal** desde `.superpowers/minimax/libredte-kit-r2/reporte.md`
   (secciones `mutacion-libredte-rut.sh`, `mutacion-libredte-rut-restore.sh`, `mutacion-libredte-checker.sh`) en
   `/home/cesar/.cache/hefesto-libredte-ensayos/mutacion-libredte-rut.sh`, `…/mutacion-libredte-rut-restore.sh` y
   `…/mutacion-libredte-checker.sh` (mismo directorio), correrlos con `verificar.sh` y, al terminar,
   `rm -f` de esas tres rutas exactas. No se commitean. Si el arnés rechaza ese `rm -f`, no es un bloqueo: se anota
   en `.superpowers/minimax/libredte-kit-r3/reporte.md` (rutas y salida) y se sigue con la tarea final.

**Verificación**
```bash
bash $S/verificar.sh libredte-kit-r3 2 'bash -c "set -o pipefail; bats tests/Dev/backup_restore.bats tests/Dev/coolify-check.bats | tee /dev/stderr | { ! grep -q \" # skip\"; }"'
bash $S/verificar.sh libredte-kit-r3 2 'bash /home/cesar/.cache/hefesto-libredte-ensayos/mutacion-libredte-rut.sh'
bash $S/verificar.sh libredte-kit-r3 2 'bash /home/cesar/.cache/hefesto-libredte-ensayos/mutacion-libredte-rut-restore.sh'
bash $S/verificar.sh libredte-kit-r3 2 'bash /home/cesar/.cache/hefesto-libredte-ensayos/mutacion-libredte-checker.sh'
bash $S/verificar.sh libredte-kit-r3 2 'python3 -m py_compile scripts/backup.py scripts/restore.py scripts/check_backup.py scripts/respaldo_contrato.py scripts/respaldo_firma.py scripts/kit_entorno.py'
bash $S/verificar.sh libredte-kit-r3 2 'bash -c "H=/home/cesar/Dev/personal/mvp/hefesto-boveda-vaultwarden-sqlite/scripts; cmp scripts/tls_destino.sh \$H/tls_destino.sh && cmp scripts/verificar_base_de_datos.sh \$H/verificar_base_de_datos.sh && sha256sum scripts/estado-coolify.sh | grep -q ^46dbfa082e985e67edb41efddcdb24b1658690af623b1fd6245137e0e62781e6"'
bash $S/verificar.sh libredte-kit-r3 2 'bash -c "for b in facturacion libredte; do out=\$(env COOLIFY_URL=http://10.77.0.1:8000 COOLIFY_PEER_WG=10.77.0.1 COOLIFY_PEER_WG_DISPOSITIVO=contabo bash scripts/estado-coolify.sh \$b); rc=\$?; printf \"%s\n\" \"\$out\"; [ \$rc -eq 3 ] && grep -q \"Aplicaciones en el panel: 0\" <<<\"\$out\" || exit 1; done"'
```
Esperado: todos 0. Si alguno sale distinto, parar y reportar (no se corrige nada en esta tarea).

**Commit:** ninguno.

## Tarea final

```bash
bash $S/verificar.sh libredte-kit-r3 final 'bash -c "set -o pipefail; bats tests/Dev/ | tee /dev/stderr | { ! grep -q \" # skip\"; }"'
bash $S/verificar.sh libredte-kit-r3 final 'gitleaks detect --no-banner --redact -c .gitleaks.toml --source .'
bash $S/verificar.sh libredte-kit-r3 final 'red-team-fuzzer .'
bash $S/verificar.sh libredte-kit-r3 final 'universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh libredte-kit-r3 final 'bash -c "test -z \"\$(git status --porcelain --untracked-files=no)\""'
bash $S/verificar.sh libredte-kit-r3 final 'bash -c "h=\$(git log -1 --format=%H --grep \"el ensayo mete un DTE con su receptor\"); test -n \"\$h\" && git diff --quiet \$h HEAD -- tests/ensayo-restauracion.sh scripts/ compose.yaml tests/compose.ensayo.yaml"'
```
Esperado: todos 0. El último prueba que el ensayo real corrió sobre el mismo código que el estado final.

## Docker permitido

Solo a través de `tests/ensayo-restauracion.sh` y de los comandos literales de limpieza de la Tarea 1, dentro de
proyectos `libredte-ensayo-origen`/`libredte-ensayo-destino` y la red `libredte-ensayo-net`:
- `docker pull` solo de `postgres:18-alpine`, `valkey/valkey:9.2-alpine`, `caddy:2.11-alpine`,
  `ghcr.io/libredte/libredte-app-slim:v0.1.0b1` y
  `ghcr.io/libredte/libredte-lib-core-api:d296bfdf1be276217fbf10a813537aa84b475085`.
- `docker compose up/down/run/exec/ps/logs` solo con el compose del repo y esos dos proyectos (incluida la consulta de
  diagnóstico literal del paso 4, solo si el `INSERT` cae). La prueba de la guarda de `preflight` solo llega a
  `docker info`/`docker compose version` y muere antes de crear red, `.env` o contenedores.
- `docker ps -aq --filter label=com.docker.compose.project=<proyecto>` y `docker rm -f` de esos contenedores, solo para
  los dos proyectos y solo en el bloque de limpieza manual.
- `docker network create/rm` solo de `libredte-ensayo-net`; `docker volume rm` solo de `libredte-ensayo-origen_*` y
  `libredte-ensayo-destino_*` (lo hace `quitar_resto`).
- Prohibido: `docker compose down -v`, `docker system prune`, tocar redes, volúmenes o contenedores ajenos (incluidos
  los volúmenes `libredte-ensayo_*` sin sufijo de proyecto que hay en el host: no son de este ensayo).

## Fuera de alcance

- Cambiar `scripts/`, `compose.yaml`, `tests/compose.ensayo.yaml`, `deploy/`, `catalogo.yaml`, `.gitleaks.toml` o los
  bats ya commiteados en r2.
- Insertar filas en `billing_emisor`, `billing_dterecibido` u otra tabla que no sea `auth_user`,
  `libredte_contribuyente`, `billing_receptor` y `billing_dteemitido`.
- Una mutación de `operacion="restore"` en `restore.py` corrida con el ensayo real: costaría un segundo ensayo
  completo con Docker. La guarda del paso 7 de la Tarea 1 es un `grep -qF` literal sobre el formato que fija
  `respaldo_contrato.py:359`, y el test `ast` de `tests/Dev/backup_restore.bats` (r2, `9cf4edc`) ya cae si cambian los
  campos de esa llamada. Queda como deuda declarada.
- Refactorizar `restore.py:main`. Dar de alta el kit en Coolify. Push, PR y merge (los hace el coordinador).
- Reescribir la historia de la rama.

PLAN_LISTO
