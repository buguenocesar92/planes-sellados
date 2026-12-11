Revisé la ronda 1 de `uptime-kuma-kit` contra el plan sellado. El resultado es CAMBIOS: hay un problema de seguridad en la firma, un error en el ensayo, faltan pruebas en rojo exigidas por el plan y hay dos desvíos de alcance. Leí el código y los tests uno por uno, y además revisé `verificacion.txt`.

**Lo que está bien:**
- **Tarea 1:** `deploy/` está completo.
- **Tarea 2:** `check_backup.py` y el manifiesto `failed` funcionan.
- **Tarea 3:** `restore.py` pide `--confirmar` (sin él sale con 3), compara el destino contra la línea base de la imagen, extrae con `O_EXCL|O_NOFOLLOW`, escribe como el usuario 1000:1000 y audita el aborto.
- **Tarea 4:** la firma Ed25519 usa la librería `cryptography`; no hay criptografía escrita a mano.
- **Tarea 5:** el ensayo real terminó en `ENSAYO REAL OK`, con el sha256 de `kuma.db` igual en origen y destino.
- **Tarea 6:** `estado-coolify.sh` hace solo GET y usa `curl -q`; la consulta real devolvió 0 aplicaciones y código 3.
- **Escáneres y suite:** los tres escáneres dieron 0, y `bats tests/` pasó 64/64.

**Desvíos de los tests sellados que acepto:**
- En «un manifiesto alterado rompe la firma», el test altera `env_vars` en vez de `version`. Con `version` el rechazo vendría de «no corresponde a este kit» y no probaría la firma.
- En `estado_coolify.bats`, los tests del token usan `https://`, porque el script de referencia rechaza `http://` a loopback si no hay un túnel declarado. Además se añadió el test que cubre ese rechazo.

## CAMBIOS

1. **Seguridad: se puede quitar la firma y el respaldo pasa.** `scripts/respaldo_contrato.py:93-94` (`verificar_firma`), que usan `scripts/restore.py:143` y `scripts/check_backup.py:54`.
   - **Problema:** si el manifiesto no trae `firma`, la función devuelve sin comprobar nada. Un atacante puede cambiar `data.tar.gz`, recalcular `sha256` y `SHA256SUMS` y borrar el bloque `firma`. Ese respaldo se restaura aunque `HEFESTO_MONITOR_FIRMA_PUBLICA` esté configurada, así que la firma no protege.
   - **Corrección:** al inicio de `verificar_firma`, si `ruta_clave_publica()` no está vacía y el manifiesto no trae `firma`, lanzar `RespaldoError("Hay clave publica configurada y el manifiesto no va firmado: no se restaura", 2)`.
   - **Test nuevo** en `tests/backup_restore.bats`, «un respaldo sin firma no pasa si hay clave publica configurada»:
     - generar la clave;
     - hacer `backup.py` sin `HEFESTO_MONITOR_FIRMA_CLAVE`;
     - exportar `HEFESTO_MONITOR_FIRMA_PUBLICA`;
     - comprobar que `check_backup.py` sale con 2 y que `restore.py … --confirmar CONFIRMAR_RESTAURACION` sale con 2 sin `/origen:ro` en `$STUB_DOCKER_LOG`.
   - **Documentación:** dejar la regla en `deploy/README.md` §5 y en `catalogo.yaml` → `respaldo.firma`.

2. **El ensayo no ve las redes Docker al buscar una subred libre.** `tests/ensayo-restauracion.sh:62`.
   - **Problema:** `docker network inspect "$(docker network ls -q)"` pasa todos los IDs como un solo argumento con saltos de línea. `inspect` falla, `|| true` lo oculta y la comprobación contra redes Docker queda anulada (incumple el paso 3 de la Tarea 5). Solo queda `ip route`, que no ve redes sin contenedores activos.
   - **Corrección:** `local ids; mapfile -t ids < <(docker network ls -q); [ "${#ids[@]}" -gt 0 ] || return 0; docker network inspect "${ids[@]}" --format '{{range .IPAM.Config}}{{.Subnet}} {{end}}' 2>/dev/null || true`.
   - **Verificación:** volver a correr `verificar.sh uptime-kuma-kit 5 'bash tests/ensayo-restauracion.sh'` hasta `ENSAYO REAL OK`.

3. **Cambio fuera de alcance en un documento normativo compartido.** `docs/CONTRATO-RESPALDO.md:32-42`.
   - **Problema:** ninguna tarea lista este archivo. Su propia cabecera (líneas 3-6) dice que es el mismo documento que en `hefesto-respaldo-kopia`, así que editar solo esta copia hace que las dos se separen.
   - **Corrección:** revertir las líneas 32-42 al texto de la base `9f7ec86`. Esa explicación ya está en `deploy/README.md` §5, en `docs/RESPALDOS-TRASPASO.md` y en `catalogo.yaml` → `respaldo.destino`.

4. **Al catálogo le falta la clave `respaldo.prueba`.** `catalogo.yaml:93-106`.
   - **Problema:** la tabla de la Tarea 7 exige `respaldo.prueba`, con el resultado literal y fechado del ensayo y el comando `bash tests/ensayo-restauracion.sh`. Se entregó como `prueba_real` y `ultima_prueba`, y el portal lee el esquema de referencia.
   - **Corrección:** unir las dos en `respaldo.prueba` con el texto actual de `ultima_prueba`. Si el esquema de referencia `hefesto-notas-memos-supabase/catalogo.yaml` usa otros nombres, citar ese archivo y línea en el commit; no pude leerlo porque está fuera del repo.
   - **Erratas:** corregir «Ensaio» → «Ensayo» (línea 105).
   - **Test:** añadir en `tests/catalogo.bats` la comprobación `(d.get("respaldo") or {}).get("prueba")` no vacía y que contenga `ensayo-restauracion.sh`.

5. **Faltan dos verificaciones en rojo que exige el plan.** `verificacion.txt`.
   - **Tarea 3:** no hay ninguna entrada `tarea=3 rojo=1`. La primera entrada (línea 137) se corrió con la implementación ya puesta (los tests 7-10 fallan porque el código ya exige `--confirmar`), así que no es un rojo previo.
   - **Tarea 8:** tampoco hay entrada `rojo=1`.
   - **Corrección:** registrar el rojo sobre el commit anterior a cada tarea, sin tocar el árbol actual:
     - Tarea 3: `bash …/verificar.sh uptime-kuma-kit 3 --rojo 'bash -c "d=$(mktemp -d) && git worktree add -q $d/w 8807635 && git show c529fe9:tests/backup_restore.bats > $d/w/tests/backup_restore.bats && cd $d/w && bats tests/backup_restore.bats --filter restore; r=$?; cd - >/dev/null; git worktree remove --force $d/w; exit $r"'` → tiene que salir 1.
     - Tarea 8: lo mismo con `f4f9ceb` y el comando `--rojo` del plan → tiene que salir 1.

6. **La comprobación de `kuma.db` es demasiado laxa.** `scripts/check_backup.py:56`.
   - **Problema:** `m.name.endswith(BASE_DATOS)` acepta `./notkuma.db` o `sub/kuma.db`. El paso (5) del plan exige que el respaldo traiga `kuma.db`.
   - **Corrección:** `any(m.isfile() and m.name in ("kuma.db", "./kuma.db") for m in tar)`. Hacer el mismo cambio en `scripts/backup.py:98`.

7. **Errata en el manual.** `deploy/README.md:121`: «alertas associated» → «alertas asociadas».

VEREDICTO: CAMBIOS
