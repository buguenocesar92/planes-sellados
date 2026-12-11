# Revisión ronda 4: openproject-kit

De los 9 ítems de la revisión 3, cinco están resueltos y cuatro siguen abiertos por partes de las Tareas 11 y 15 que se omitieron o se hicieron más débiles que en el plan. Ninguno de los cuatro es `[REPETIDO]`: lo que pedía la revisión 3 sí se hizo, y lo que falta son exigencias que añadió el plan sellado.

**Cumple:**
- **Tarea 8:** el stub se resuelve en `<raíz>/tests/stubs`, el script sale con 2 si el stub no existe, y el modo `guard_falla` exige `destino no admisible (simulado)` y que no aparezca `Falta el guard`. El rojo quedó registrado.
- **Tarea 9:** `PGCONNECT_*` se comprueba con la regla de conninfo. A las URI se les aplica además la regla de conninfo, lo que es más estricto y es aceptable. El test con `sslmode=verify-full` da 0.
- **Tarea 10:** ya no se copia `database.dump` al destino (`restore.sh:253-254`). Los tests exigen `! -e` y comprueban el `pg_restore` en el registro.
- **Tarea 12:** test de comportamiento con un `age` falso: código 6, sin adjuntos en el destino y sin ninguna llamada a `age`.
- **Tarea 13:** `licencia: null` con `licencia_estado: sin-verificar`, y el test se protege contra pasar sin haber visto ningún componente.
- **Tarea 14:** el test usa un token centinela en un fichero 0600 y exige que no aparezca en la salida.
- **Escáneres:** los dos salen con 0.

## CAMBIOS

1. **`scripts/restore.sh:104-105`: el directorio de destino se sigue creando antes de validar el tar (Tarea 11, paso 4.1; criterio 4(c) endurecido).**
   - `mkdir -p "$DESTINO"` y `chmod 700 "$DESTINO"` siguen en la sección 3. Con un tar inválido, el destino queda creado.
   - **Corrección:** cortar esas dos líneas e insertarlas al principio de la sección 7, justo antes de `if [[ -f "${TEMPORAL}/assets.tar.gz" ]]; then` (hoy en la línea 233).

2. **`tests/restauracion_base.bats:81-132`: faltan las aserciones de la Tarea 11, paso 1.**
   - Hay que añadir al final de **cada uno** de los tres tests de tar inválido (enlace simbólico, ruta que se sale, ruta absoluta):
     ```bash
     run grep -q 'pg_restore --exit-on-error' "$STUB_REGISTRO"
     [ "$status" -ne 0 ]
     [ ! -e "$BATS_TEST_TMPDIR/destino" ]
     ```
   - Hoy solo el test del enlace comprueba el `pg_restore`, y ninguno comprueba que no exista el destino.
   - Falta además, al final del fichero, el test `manifiesto.py validar rechaza un tar con un enlace duro sin escribir nada`, literal del plan.
   - **`scripts/respaldo_contrato.py:298-299`:** `validar_adjuntos` no captura `tarfile.TarError`. Hay que envolverla como pide el plan: `except tarfile.TarError as exc: raise RespaldoError("El tar de assets no se puede leer: " + str(exc), 2)`.

3. **`tests/ensayo-restauracion.sh:327-335`: el cifrado se sigue comprobando solo con `grep` (Tarea 15, paso 1; criterio (c)).**
   - `pg_dump -Fc` y `tar.gz` comprimen, así que el `grep` de "Proyecto de ensayo" no detecta un volcado en claro.
   - **Corrección:** después de los dos `grep`, añadir literal del plan:
     - el bucle que exige la cabecera `age-encryption.org/v1` en `database.dump.age` y en `assets.tar.gz.age`;
     - el bloque Python que rechaza cualquier fichero que empiece por `PGDMP` o `\x1f\x8b`;
     - el `log "ningun fichero del respaldo lleva el texto plano ni la firma de un volcado o un gzip"`.

4. **`tests/ensayo-restauracion.sh:378-391`: la prueba del destino ocupado no sigue el plan (Tarea 15, paso 2).**
   - Falta la guarda `[ ! -e "$OCUPADO" ] || die …`, sin la cual no hay garantía de que el directorio sea nuevo (criterio (a)).
   - El log final no muestra el mensaje real de la puerta.
   - **Corrección:** usar el bloque del plan: `OCUPADO="$SANDBOX/restauracion-ocupada"`, la guarda `! -e`, la salida a `restauracion-ocupada.log`, `grep -qE 'no esta vacio \([0-9]+ tablas en public\)'` y `log "…por la puerta de la base: $(grep -oE …)"`.

5. **`tests/tls_destino.bats:335`: la aserción es más débil que la del plan (Tarea 8).**
   - El test "la puerta rota no se confunde…" exige `!= *"destino remoto"*`, y el plan pide `!= *"destino no admisible"*`.
   - **Corrección:** cambiar la línea 335 a `[[ "$output" != *"destino no admisible"* ]]`.

6. **`.superpowers/minimax/openproject-kit/verificacion.txt`: la evidencia no corresponde a los comandos del plan.**
   - **Numeración:** las Tareas 8-15 se registraron con los números 1, 2, 4, 5, 6 y 7. No hay ningún bloque `tarea=8` … `tarea=15`.
   - **Verificación final:** se corrió solo `bats tests/`. Falta la cadena `&& git show HEAD:scripts/tls_destino.sh | sha256sum | grep -q ^c075b94c && …^64e11e5d && …^46dbfa08`, así que la integridad del guard y de los dos verificadores no tiene evidencia.
   - **Tarea 15:** el ensayo que pasó no muestra las líneas esperadas (`ningun fichero del respaldo lleva…` y `…por la puerta de la base: no esta vacio (N tablas en public)`).
   - **Corrección:** después de los ítems 1-5, volver a ejecutar con `verificar.sh openproject-kit <N>` los comandos exactos de las Tareas 8, 11 y 15, y luego el de la verificación final completo, con los hashes.

**Fuera del alcance del plan (no bloquea; hay que saberlo):** el commit `2b8c145` cambia `restore.sh:187` para leer la imagen con `dc --profile tools config` y toca `tests/stubs/docker`. Lo sacó a la luz el ensayo real: el rechazo salía por "línea base desconocida" en vez de por la puerta de la base. Está justificado y tiene test (`restauracion_base.bats:75`).

VEREDICTO: CAMBIOS
