Tengo todo lo necesario. Este es el plan reescrito.

## Diagnóstico

Repo: `/home/cesar/ai-worktrees/kit-openproject-contrato`, rama `feature/minimax-kit-contrato-ensayo` (HEAD `2b8c145`).

- **Ya cumplidas:** las Tareas 1-7 (rondas 1-3) y las Tareas 9, 10, 12, 13 y 14 (ronda 4). Se conservan sin cambios.
- **A medias en dos rondas seguidas:** las Tareas 11 y 15 (ítems 3, 4 y 9 de la revisión 3; ítems 1-4 de la revisión 4). Se tratan como `[REPETIDO]` y se reescriben como sustituciones literales «texto actual → texto nuevo», cada una con un comando que demuestra que quedó hecha.

Estado real, comprobado en el código:

1. **`scripts/restore.sh:104-105`:** `mkdir -p "$DESTINO"` y `chmod 700 "$DESTINO"` siguen en la sección 3. Se ejecutan antes de validar el tar (`:132-135`) y antes del `pg_restore` (`:221-226`), así que con un tar inválido el destino queda creado. La validación previa (`manifiesto.py validar`, `:133`) ya existe y va antes de `contar_tablas_del_destino` (`:182`). Lo único que falta es mover esas dos líneas.
2. **`scripts/respaldo_contrato.py:298-299`:** `validar_adjuntos` no captura `tarfile.TarError`. Un tar corrupto produce un traceback en lugar de `RespaldoError(…, 2)`.
3. **Tests de tar inválido en `tests/restauracion_base.bats`:**
   - Los tres tests (`:81-99`, `:101-116`, `:118-132`) no comprueban que el destino no exista.
   - Solo el del enlace (`:98`) mira el `pg_restore`, y lo hace con un `! grep` que deja de ser la última línea en cuanto se añade otra aserción. Bats no hace fallar un `! cmd` que no sea la última línea.
   - Faltan los tests del enlace duro y del tar corrupto.
4. **`tests/ensayo-restauracion.sh:329-335`:** el cifrado solo se comprueba con `grep`. No se mira la cabecera de age ni los bytes mágicos `PGDMP` / `\x1f\x8b`.
5. **`tests/ensayo-restauracion.sh:378-391`:**
   - `OCUPADO` guarda la salida del comando, no la ruta.
   - No hay ninguna guarda `[ ! -e … ]` que demuestre que el directorio es nuevo.
   - El log final no muestra el mensaje real de la puerta.
6. **`tests/tls_destino.bats:335`:** exige `!= *"destino remoto"*`, y el plan pide `!= *"destino no admisible"*`.
7. **`.superpowers/minimax/openproject-kit/verificacion.txt`:**
   - Los bloques llevan la cabecera `### VERIFICAR inicio tarea=N …`, pero las Tareas 8-15 se registraron con números 1-7.
   - La verificación final se corrió sin la cadena de hashes.

**Trampa de bats (vale para todo el plan):** una negación intermedia se escribe siempre en dos líneas:

```bash
run cmd
[ "$status" -ne 0 ]
```

Nunca `! cmd`, salvo que sea la última línea del test.

## Patrones de diseño (Refactoring Guru)

**No.** Son correcciones puntuales: mover dos líneas, envolver una excepción y endurecer tests. No hay ninguna familia de algoritmos ni ninguna jerarquía que justifique un patrón.

## Cambios al plan

- **Ningún criterio de aceptación cambia.**
- **Tareas 11 y 15:** solo cambia la forma de la instrucción. Ahora son sustituciones literales con una comprobación `grep`/`awk` que imprime `…_OK`.
- **Tarea 15, cabecera de age:** se comprueba con `[ "$(head -c 21 f)" = "age-encryption.org/v1" ]` en lugar de `head | grep -q`. Con `pipefail`, el `SIGPIPE` de `head` podía dar un falso fallo. El criterio (c) no cambia.
- **Tarea 11, test nuevo «tar corrupto»:** demuestra el `except tarfile.TarError` que pide la revisión 4. No es un criterio nuevo: es la prueba de uno que ya existía.
- **Tarea 16 (nueva, solo evidencia):** vuelve a ejecutar los comandos de las Tareas 9, 10, 12, 13 y 14 con su número correcto. No toca código.
- **Desvíos aceptados que se mantienen:**
  - `compose.yaml:61-65` (`TLS_DESTINO_SERVICIOS: db`).
  - El commit `985634e`.
  - La devolución de los adjuntos a `opdata` (`restore.sh:237-245`).
  - El commit `2b8c145` (`restore.sh:187`, que lee la imagen con `--profile tools`, y `tests/stubs/docker`).

Variables comunes:
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`
- slug `openproject-kit`

Se trabaja siempre desde la raíz del repo y se hace un commit por tarea con `git commit --only -- <rutas>`.

**Regla de evidencia:** el número que se pasa a `verificar.sh` es **exactamente** el de la cabecera `## Tarea N`. Si se registra mal, se vuelve a ejecutar con el número correcto (el fichero es de solo anexar; no se edita).

## Tarea 1: La puerta de este kit es el preflight — CUMPLIDA

Criterios vigentes:
- (a) El sha256 del guard empieza por `c075b94c`.
- (b) No existe `coolify-check.sh`.
- (c) El preflight sale con código distinto de 0 y sin `Preflight OK` en los dos modos.

## Tarea 2: La mitad de runtime del preflight — CUMPLIDA

Criterios vigentes:
- (a) El guard está intacto.
- (b) No aparece `Preflight OK` cuando algo falla.

## Tarea 3: El respaldo cifrado con age — CUMPLIDA

Criterios vigentes:
- (a) No hay texto plano en el respaldo.
- (b) Sin receptor sale con código 5.
- (c) `cifrar-respaldo.sh` sigue funcionando.

## Tarea 4: La restauración — CUMPLIDA (la Tarea 11 cierra el criterio c)

Criterios vigentes:
- (a) La misma base para el conteo de tablas y para el `pg_restore`.
- (b) Un destino ocupado sale con código 5.
- (c) Un tar inválido se rechaza antes de escribir nada, **sin crear el directorio de destino**.

## Tarea 5: La receta y el catálogo — CUMPLIDA

Criterios vigentes:
- (a) El render da 0.
- (b) `cmp` da 0.
- (c) No hay imágenes sin digest.

## Tarea 6: El estado real de despliegue — CUMPLIDA

Verificación (forma fija):

```bash
bash $S/verificar.sh openproject-kit 6 'COOLIFY_URL=http://10.77.0.1:8000 COOLIFY_PEER_WG=10.77.0.1 COOLIFY_PEER_WG_DISPOSITIVO=contabo bash scripts/estado-coolify.sh; test $? -eq 3'
```

## Tarea 7: El ensayo real — CUMPLIDA (la Tarea 15 la endurece)

## Tarea 8: La puerta rota tiene que llegar al stub — CUMPLIDA salvo una línea

Archivo: `tests/tls_destino.bats`.

**Paso 1.** En la línea 335 (test «la puerta rota no se confunde con un destino que no cumple la politica»), sustituir:

```bash
  [[ "$output" != *"destino remoto"* ]]
```

por:

```bash
  [[ "$output" != *"destino no admisible"* ]]
```

No tocar ninguna otra línea del fichero.

**Paso 2 — comprobación.**

```bash
sed -n '335p' tests/tls_destino.bats | grep -qF '!= *"destino no admisible"*' && echo LINEA_OK
```

Salida esperada: `LINEA_OK`.

**Paso 3 — verificación.** Va sin `--rojo`, porque el rojo de esta tarea ya se registró en la ronda 3.

```bash
bash $S/verificar.sh openproject-kit 8 'bats tests/tls_destino.bats'
```

La última línea de resumen sin `not ok`. Ningún `not ok`.

Criterios:
- (a) `guard_falla` contiene `destino no admisible (simulado)`.
- (b) Ningún modo contiene `Falta el guard`.
- (c) `git show HEAD:scripts/tls_destino.sh | sha256sum` empieza por `c075b94c`.

Commit:

```bash
git commit --only -- tests/tls_destino.bats -m "La puerta rota exige que el guard no haya opinado: ningun destino no admisible"
```

## Tarea 9: Reglas por formato en el preflight — CUMPLIDA

Criterios vigentes:
- (a) Los tests existentes siguen en verde.
- (b) `PGCONNECT_PARAMS='sslmode=verify-full'` da 0.
- (c) El mensaje nombra la variable y nunca su valor.

## Tarea 10: El volcado nunca queda en el destino — CUMPLIDA

Criterios vigentes:
- (a) `grep -n 'DESTINO}/database.dump' scripts/restore.sh` no devuelve nada.
- (b) El `pg_restore` lee de la entrada estándar.

## Tarea 11: El tar de adjuntos se valida antes de tocar la base y sin crear el destino [REPETIDO]

Archivos: `tests/restauracion_base.bats`, `scripts/respaldo_contrato.py` y `scripts/restore.sh`.

### Paso 1 — tests (rojo primero). Fichero `tests/restauracion_base.bats`.

**1a. Test «un tar con un enlace simbolico se rechaza antes de escribir nada».** Sustituir estas dos líneas (hoy 97-98):

```bash
  # El tar se valida ANTES del pg_restore: la base no queda a medias.
  ! grep -q 'pg_restore --exit-on-error' "$STUB_REGISTRO"
```

por estas cuatro:

```bash
  # El tar se valida ANTES del pg_restore: la base no queda a medias.
  run grep -q 'pg_restore --exit-on-error' "$STUB_REGISTRO"
  [ "$status" -ne 0 ]
  [ ! -e "$BATS_TEST_TMPDIR/destino" ]
```

**1b. Test «un tar con una ruta que se sale se rechaza».** Sustituir la línea (hoy 115):

```bash
  [ ! -e "$BATS_TEST_TMPDIR/fuera.txt" ]
```

por estas cuatro:

```bash
  [ ! -e "$BATS_TEST_TMPDIR/fuera.txt" ]
  run grep -q 'pg_restore --exit-on-error' "$STUB_REGISTRO"
  [ "$status" -ne 0 ]
  [ ! -e "$BATS_TEST_TMPDIR/destino" ]
```

**1c. Test «un tar con una ruta absoluta se rechaza».** Es el **único** sitio donde aparece `[[ "$output" == *"path traversal"* ]]` seguido de `}` y de la línea en blanco previa a `@test "un tar con la raiz (.)`. Sustituir, justo antes de ese `}`, la línea (hoy 131):

```bash
  [[ "$output" == *"path traversal"* ]]
```

por estas cuatro:

```bash
  [[ "$output" == *"path traversal"* ]]
  run grep -q 'pg_restore --exit-on-error' "$STUB_REGISTRO"
  [ "$status" -ne 0 ]
  [ ! -e "$BATS_TEST_TMPDIR/destino" ]
```

**1d. Al final del fichero**, después del último `}`, añadir una línea en blanco y estos dos tests literales:

```bats
@test "manifiesto.py validar rechaza un tar con un enlace duro sin escribir nada" {
  python3 - "$BATS_TEST_TMPDIR/duro.tar.gz" <<'TAR'
import io, sys, tarfile
with tarfile.open(sys.argv[1], "w:gz") as tar:
    a = tarfile.TarInfo("a.txt"); a.size = 1
    tar.addfile(a, io.BytesIO(b"x"))
    b = tarfile.TarInfo("b.txt"); b.type = tarfile.LNKTYPE; b.linkname = "a.txt"
    tar.addfile(b)
TAR
  run python3 "$RAIZ/scripts/manifiesto.py" validar "$BATS_TEST_TMPDIR/duro.tar.gz"
  [ "$status" -eq 2 ]
  [[ "$output" == *"enlace"* ]]
}

@test "manifiesto.py validar rechaza un tar corrupto con codigo 2 y sin traceback" {
  printf 'esto no es un tar\n' > "$BATS_TEST_TMPDIR/corrupto.tar.gz"
  run python3 "$RAIZ/scripts/manifiesto.py" validar "$BATS_TEST_TMPDIR/corrupto.tar.gz"
  [ "$status" -eq 2 ]
  [[ "$output" == *"no se puede leer"* ]]
  [[ "$output" != *"Traceback"* ]]
}
```

**1e. Comprobación de que los tests quedaron escritos.**

```bash
test "$(grep -c '\[ ! -e "\$BATS_TEST_TMPDIR/destino" \]' tests/restauracion_base.bats)" -eq 3 \
  && test "$(grep -c '^  ! grep -q .pg_restore --exit-on-error' tests/restauracion_base.bats)" -eq 2 \
  && grep -q 'enlace duro sin escribir nada' tests/restauracion_base.bats \
  && grep -q 'tar corrupto con codigo 2' tests/restauracion_base.bats && echo TESTS_OK
```

Salida esperada: `TESTS_OK`. Los dos `! grep` que quedan son los de las líneas 64 y 76, que son la última línea de su test y por tanto válidos.

**1f. Registrar el rojo.** Hoy fallan los tres tests de tar inválido (el destino existe por `restore.sh:104`) y el del tar corrupto.

```bash
bash $S/verificar.sh openproject-kit 11 --rojo 'bats tests/restauracion_base.bats'
```

### Paso 2 — `scripts/respaldo_contrato.py`

Sustituir estas dos líneas (hoy 298-299, dentro de `validar_adjuntos`):

```python
    with tarfile.open(Path(origen_tar), "r:*") as tar:
        _validar_miembros(tar.getmembers())
```

por:

```python
    try:
        with tarfile.open(Path(origen_tar), "r:*") as tar:
            _validar_miembros(tar.getmembers())
    except tarfile.TarError as exc:
        raise RespaldoError("El tar de assets no se puede leer: " + str(exc), 2)
```

No tocar `extraer_adjuntos` ni `_validar_miembros`.

Comprobación:

```bash
grep -q 'except tarfile.TarError as exc:' scripts/respaldo_contrato.py && python3 -m py_compile scripts/respaldo_contrato.py && echo PY_OK
```

### Paso 3 — `scripts/restore.sh` (mover dos líneas, nada más)

1. **Borrar** las dos líneas 104-105, que están justo después del `fi` de la comprobación «El destino no esta vacio»:

   ```bash
   mkdir -p "$DESTINO"
   chmod 700 "$DESTINO"
   ```

   Las líneas 100-103 (comentario, `if`, `die 5` y `fi`) se quedan.

2. **Insertar** esas mismas dos líneas justo debajo de la línea `# --- 7. Los adjuntos (invariante de miembros planos) --------------------------` y **antes** de `if [[ -f "${TEMPORAL}/assets.tar.gz" ]]; then`. El resultado tiene que ser exactamente este:

   ```bash
   # --- 7. Los adjuntos (invariante de miembros planos) --------------------------
   mkdir -p "$DESTINO"
   chmod 700 "$DESTINO"
   if [[ -f "${TEMPORAL}/assets.tar.gz" ]]; then
     python3 scripts/manifiesto.py extraer "${TEMPORAL}/assets.tar.gz" "${DESTINO}/assets" \
   ```

   Van **fuera** del `if`, porque la sección 8 copia `compose-used.yaml` al destino aunque no haya adjuntos.

3. **Comprobación del orden.** Tiene que imprimir `ORDEN_OK`:

   ```bash
   awk '/manifiesto.py validar/{v=NR} /^contar_tablas_del_destino$/{c=NR} /^# --- 7\./{s=NR} /^mkdir -p "\$DESTINO"$/{m=NR; n++} /^chmod 700 "\$DESTINO"$/{k++} END{exit !(v && c && s && m && n==1 && k==1 && v<c && c<s && s<m)}' scripts/restore.sh && echo ORDEN_OK
   ```

### Verificación

```bash
bash $S/verificar.sh openproject-kit 11 'bats tests/restauracion_base.bats tests/backup_restore.bats && shellcheck -S warning -x scripts/restore.sh && python3 -m py_compile scripts/respaldo_contrato.py scripts/manifiesto.py'
```

Salida esperada: ningún `not ok` y shellcheck sin salida.

Criterios:
- (a) `validar` va antes que `contar_tablas_del_destino` (`ORDEN_OK`).
- (b) Con un tar inválido no hay `pg_restore` en el registro y no existe `$BATS_TEST_TMPDIR/destino`.
- (c) Los tests de la raíz `.` y del destino ocupado siguen en verde.
- (d) Un tar corrupto sale con código 2, sin traceback.

Commit:

```bash
git commit --only -- tests/restauracion_base.bats scripts/respaldo_contrato.py scripts/restore.sh -m "El destino no se crea hasta que el tar de adjuntos y la base pasan sus puertas"
```

## Tarea 12: La firma antes de descifrar — CUMPLIDA

Criterios vigentes:
- (a) No queda ninguna mención a `restore*.py`.
- (b) Código 6, `age` no se invoca y no hay adjuntos.

## Tarea 13: Alpine declara el hueco de licencia — CUMPLIDA

Criterio vigente: ningún componente con nota «SIN VERIFICAR» tiene `licencia` no nula.

## Tarea 14: El test del token prueba algo — CUMPLIDA

Criterios vigentes:
- (a) Centinela en un fichero 0600.
- (b) `sha256sum scripts/estado-coolify.sh` empieza por `46dbfa08`.

## Tarea 15: El ensayo prueba la puerta de la base y el cifrado por contenido [REPETIDO]

Archivo: `tests/ensayo-restauracion.sh`. Hace falta Docker, dentro de «Docker permitido».

### Paso 1 — cifrado por contenido

Localizar este bloque (hoy 332-335):

```bash
if grep -rqa 'adjunto de ensayo' "$RESPALDO"; then
  die "el respaldo lleva los adjuntos EN CLARO"
fi
log "el respaldo es integro, cifrado y sin .env en claro (ni datos ni adjuntos en claro)"
```

y sustituirlo **entero** por:

```bash
if grep -rqa 'adjunto de ensayo' "$RESPALDO"; then
  die "el respaldo lleva los adjuntos EN CLARO"
fi
for pieza in database.dump.age assets.tar.gz.age; do
  [ "$(head -c 21 "$RESPALDO/$pieza")" = "age-encryption.org/v1" ] \
    || die "$pieza no es un fichero cifrado con age"
done
# pg_dump -Fc y tar.gz comprimen: el grep del texto no basta. Ningun fichero
# del respaldo puede empezar por la firma de un volcado (PGDMP) ni de un gzip.
python3 - "$RESPALDO" <<'PY' || die "el respaldo contiene un volcado o un tar EN CLARO"
import pathlib, sys
for p in pathlib.Path(sys.argv[1]).rglob("*"):
    if p.is_file():
        with p.open("rb") as f:
            cabeza = f.read(5)
        if cabeza.startswith(b"PGDMP") or cabeza.startswith(b"\x1f\x8b"):
            raise SystemExit("pieza en claro: " + p.name)
PY
log "ningun fichero del respaldo lleva el texto plano ni la firma de un volcado o un gzip"
```

La línea `log "el respaldo es integro, cifrado y sin .env…"` desaparece y la sustituye la última línea del bloque nuevo.

### Paso 2 — destino ocupado por la base

Localizar el bloque que va desde `log "un destino ocupado se rechaza"` hasta `log "la base ocupada se rechazo con codigo 5 (puerta de la base)"`, ambas incluidas (hoy 378-391), y sustituirlo **entero** por:

```bash
log "un destino ocupado se rechaza (la puerta de la BASE, con un directorio nuevo y vacio)"
OCUPADO="$SANDBOX/restauracion-ocupada"
[ ! -e "$OCUPADO" ] || die "el directorio $OCUPADO ya existe: la prueba no seria de la base"
set +e
( cd "$KIT" && bash scripts/restore.sh "$RESPALDO" "$OCUPADO" \
    --confirmar CONFIRMAR_RESTAURACION ) >"$SANDBOX/restauracion-ocupada.log" 2>&1
CODIGO2=$?
set -e
if [ "$CODIGO2" -ne 5 ]; then
  cat "$SANDBOX/restauracion-ocupada.log" >&2
  die "un destino ocupado deberia rechazarse con codigo 5 y salio con $CODIGO2"
fi
if ! grep -qE 'no esta vacio \([0-9]+ tablas en public\)' "$SANDBOX/restauracion-ocupada.log"; then
  cat "$SANDBOX/restauracion-ocupada.log" >&2
  die "el codigo 5 no lo dio la puerta de la base"
fi
log "el destino ocupado se rechazo con codigo 5 por la puerta de la base: $(grep -oE 'no esta vacio \([0-9]+ tablas en public\)' "$SANDBOX/restauracion-ocupada.log")"
```

### Paso 3 — comprobación estática

Tiene que imprimir `ENSAYO_TEXTO_OK`:

```bash
bash -n tests/ensayo-restauracion.sh && shellcheck -S warning tests/ensayo-restauracion.sh \
  && grep -qF '"age-encryption.org/v1"' tests/ensayo-restauracion.sh \
  && grep -qF 'b"PGDMP"' tests/ensayo-restauracion.sh \
  && grep -qF '[ ! -e "$OCUPADO" ]' tests/ensayo-restauracion.sh \
  && grep -qF 'restauracion-ocupada.log' tests/ensayo-restauracion.sh \
  && ! grep -qF 'OCUPADO="$( cd' tests/ensayo-restauracion.sh \
  && echo ENSAYO_TEXTO_OK
```

### Paso 4 — ensayo real

Se ejecuta después de la Tarea 11, porque depende del `mkdir` movido.

```bash
bash $S/verificar.sh openproject-kit 15 'bash tests/ensayo-restauracion.sh'
```

Salida esperada: código 0, con estas tres líneas en la salida registrada:
- `ningun fichero del respaldo lleva el texto plano ni la firma de un volcado o un gzip`
- `el destino ocupado se rechazo con codigo 5 por la puerta de la base: no esta vacio (N tablas en public)`
- `ENSAYO REAL OK`

Comprobación posterior:

```bash
grep -q 'por la puerta de la base: no esta vacio (' .superpowers/minimax/openproject-kit/verificacion.txt && grep -q 'ningun fichero del respaldo lleva el texto plano' .superpowers/minimax/openproject-kit/verificacion.txt && echo EVIDENCIA_OK
```

Si el ensayo sale con 77, el log tiene que nombrar lo que falta, y eso se informa como **no probado**. No se edita `verificacion.txt` a mano.

Criterios:
- (a) La segunda restauración usa un directorio que no existía (guarda `! -e`).
- (b) El código 5 va acompañado del mensaje de la puerta de la base.
- (c) El ensayo falla si cualquier fichero del respaldo contiene `Proyecto de ensayo` o `adjunto de ensayo`, empieza por `PGDMP` o por la cabecera de gzip, o si una pieza `.age` no lleva la cabecera de age.

Commit:

```bash
git commit --only -- tests/ensayo-restauracion.sh -m "El ensayo mira los bytes del respaldo y exige que el rechazo lo de la puerta de la base"
```

## Tarea 16: Evidencia con la numeración del plan

No toca código. Ejecutar, en este orden y con estos números exactos:

```bash
bash $S/verificar.sh openproject-kit 9  'bats tests/preflight_runtime.bats tests/tls_destino.bats && shellcheck -S warning scripts/preflight.sh'
bash $S/verificar.sh openproject-kit 10 'bats tests/backup_restore.bats tests/restauracion_base.bats'
bash $S/verificar.sh openproject-kit 12 'bats tests/backup_restore.bats'
bash $S/verificar.sh openproject-kit 13 'bats tests/catalogo.bats tests/deploy.bats'
bash $S/verificar.sh openproject-kit 14 'bats tests/estado_coolify.bats'
```

Comprobación: tiene que imprimir `NUMERACION_OK`.

```bash
for n in 8 9 10 11 12 13 14 15; do grep -q "^### VERIFICAR inicio tarea=$n " .superpowers/minimax/openproject-kit/verificacion.txt || { echo "falta tarea=$n"; exit 1; }; done; echo NUMERACION_OK
```

Criterio: hay un bloque `tarea=N` para cada N de 8 a 15, y todos terminan sin `not ok`.

Sin commit: `verificacion.txt` lo gestiona `verificar.sh`.

## Verificación final

Copiar el comando **completo**, con los tres hashes; no recortarlo a `bats tests/`:

```bash
bash $S/verificar.sh openproject-kit final 'bats tests/*.bats && git show HEAD:scripts/tls_destino.sh | sha256sum | grep -q ^c075b94c && git show HEAD:scripts/verificar_base_de_datos.sh | sha256sum | grep -q ^64e11e5d && git show HEAD:scripts/estado-coolify.sh | sha256sum | grep -q ^46dbfa08'
```

Comprobación: tiene que imprimir `FINAL_OK`.

```bash
grep -q '^### VERIFICAR inicio tarea=final .*sha256sum | grep -q ^c075b94c.*\^64e11e5d.*\^46dbfa08' .superpowers/minimax/openproject-kit/verificacion.txt && echo FINAL_OK
```

Además, correr los dos escáneres, que tienen que salir con 0:
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- **No se tocan** `scripts/tls_destino.sh`, `scripts/verificar_base_de_datos.sh` ni `scripts/estado-coolify.sh`: quedan byte a byte.
- **No se tocan** los ficheros de las tareas ya cumplidas (`scripts/preflight.sh`, `catalogo.yaml`, `tests/estado_coolify.bats`, `tests/backup_restore.bats`, `tests/puerta_rota.py`), salvo lo que dice la Tarea 8.
- **No se toca** el token de Coolify (solo lectura).
- No se despliega, no se da de alta el kit en Coolify, no se publica nada y no se hace push, PR, merge ni release.
- No se migra ni se provisiona Supabase.
- No se cambian los servicios ni la estructura del compose. `deploy/` sigue siendo copia byte a byte de la raíz.
- No se versiona `certs/*.key` ni ninguna clave privada (firma ni age).
- No se toca `.github/workflows/`.
- No se edita a mano `verificacion.txt`.
- No se revierten los desvíos aceptados en «Cambios al plan».

## Docker permitido

Este es el alcance exacto, y nada más:

- `docker pull`, por digest, de las imágenes que fija el compose (`postgres:17-bookworm`, `alpine:3.22`, `memcached:1.6-alpine`, `nginx:1.28-alpine`, `openproject/openproject:17.9.1-slim`, `openproject/hocuspocus:17.9.1`).
- `docker run --rm --network none` para leer la línea base de la imagen.
- `docker network create` con un segmento libre del rango 10.216.x.0/24, sin tocar redes ajenas, y `docker network rm` al terminar.
- `docker volume create/rm` de los volúmenes del proyecto `hefesto-proyectos-ensayo`.
- `docker run`, `docker compose up/down/exec/run` y `docker compose config` del proyecto `hefesto-proyectos-ensayo`, que es lo que hace `tests/ensayo-restauracion.sh`.
- Nada de `docker push`, `docker login`, imágenes ajenas al kit ni `docker system prune`, y nada sobre contenedores o volúmenes de otras sesiones.

## Por qué `ARQ_CRITICA_PLAN=0`

La crítica de plan llama a otras casas, y este carril no puede usarlas: la cadena de revisión de este carril es `minimax`. El plan se sella con la compuerta de patrones (`comprobar-patrones.sh`) y con el checklist del encargo. El diagnóstico cita `archivo:línea` de todo lo que afirma.

PLAN_LISTO
