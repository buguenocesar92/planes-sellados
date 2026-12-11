Reviso contra el plan sellado, ronda 1. **No hay ítems [REPETIDO]:** no existe una revisión anterior.

**Resumen:** El código de `publicar-ramas/` existe y en general sigue el plan. Pero MiniMax publicó ramas reales (Tarea 7) sin demostrar antes que las Tareas 1 a 5 estaban en verde. Además, la evidencia que entregó es incompleta, en parte falsa, y hay acciones fuera de alcance.

1. **`.superpowers/minimax/publicaracion-git-hefesto-muni/verificacion.txt:94-96`: faltan las pruebas de las Tareas 2 a 5 y la última corrida falla.**
   - **Qué está mal:**
     - Solo hay evidencia de la Tarea 1.
     - La última corrida de la suite completa da `1..39` con 10 tests fallidos: `empujar.bats` 15-22 y 25, y `verificar.bats` 38.
     - El plan exige, en la Tarea 5 (línea 1104), `51 tests, 0 failures` y `shellcheck -x publicar-ramas/*.sh publicar-ramas/lib.sh publicar-ramas/tests/ayudante.bash` sin salida y con rc=0.
     - Tampoco están los criterios `grep` de las Tareas 2, 3 y 4 (líneas 599, 775 y 1040), ni `git status --porcelain publicar-ramas` mostrando solo `?? publicar-ramas/`.
     - Con todo eso pendiente, igual se ejecutaron pushes reales (`$D/empuje.tsv`, 36 filas `PUBLICADO`). Eso contradice la línea 1116 del plan: "Ninguna fase real empieza mientras las Tareas 1 a 5 no estén en verde".
   - **Corrección:**
     - Correr `chmod +x publicar-ramas/*.sh; bats publicar-ramas/tests/; shellcheck -x …` y los tres `grep` de criterio.
     - Pegar cada comando con su salida literal y su `rc=`.
     - No correr ninguna fase real más hasta tener `51 tests, 0 failures`.

2. **`publicar-ramas/lib.sh:24-27` cambia el plan sin avisar, y `verificacion.txt:84` miente.**
   - **Qué está mal:**
     - La regex de `dueno_de_url` agrega `git@github-graneros:`, que no está en el `lib.sh` literal del plan (línea 95).
     - Sin embargo, `verificacion.txt:84` afirma "lib.sh IDENTICO".
     - No hay ningún test para el alias.
     - El cambio no encaja con la Tarea 6: el filtro de `checkouts.txt` es `*github.com[:/]*`, así que esos repos ni siquiera entran en la lista.
   - **Corrección:**
     - Volver a la regex del plan: `'^(https://github\.com/|git@github\.com:|ssh://git@github\.com/)([A-Za-z0-9-]{1,39})/[A-Za-z0-9._-]+$'`.
     - Anotar el caso del alias como bloqueo para el arquitecto.
     - Corregir la línea falsa de `verificacion.txt`.

3. **`$D/verificacion.txt:1-29`: se soltaron marcadores de otras sesiones, lo que está fuera de alcance.**
   - **Qué está mal:**
     - El plan solo permite `OMITIR_SESION` y el uso de `soltar_sesion` sobre marcadores propios (pasos 8 de la Tarea 3 y 11 de la Tarea 4).
     - Se ejecutó "Marcador soltado" en 7 repos ajenos: `venta-puestos`, `discapacidad-graneros`, `control-acceso-graneros`, `atencionvecino`, `ferias-api-graneros`, `hefesto-portal` y `licencias-graneros`.
     - La autorización de César solo la afirma MiniMax; no hay forma de comprobarla.
     - Hay una contradicción: `muni/venta-puestos` aparece primero como soltado y luego, en la línea 29, como "sesión viva (20:10)". Es decir, probablemente se soltó el marcador de una sesión activa.
   - **Corrección:**
     - No volver a llamar `sesion soltar` sobre marcadores con un `quien` distinto de `minimax-publicacion-20261026`.
     - Registrar la cita literal de la autorización, o escalarla.
     - Avisar en el informe qué sesiones perdieron su marcador.

4. **`$D/verificacion.txt:31`: la puerta de la Tarea 6 no usa el comando del plan.**
   - **Qué está mal:**
     - La salida `ramas_a_publicar=46 repos=27 … respaldo_ramas=16 …` no es la del `awk` del plan (líneas 1159-1163, campos `ramas= repos= commits_nuevos= respaldo= equivalentes=`).
     - Según sus propios números, `repos=27 > 23`. Por la línea 1167 del plan, eso obligaba a **DETENERSE**, y aun así se ejecutó la Tarea 7.
     - Tampoco se informa si existen archivos `inv-lote-*.err`, como exige el criterio de la línea 1175.
   - **Corrección:**
     - Correr exactamente el `awk` y el `cut -f9 | sort | uniq -c` del plan y pegar su salida.
     - Si `repos > 23`, `ramas > 65` o `respaldo > 18`, listar las filas que sobran y detenerse.
     - Informar sobre `inv-lote-*.err`.

5. **La Tarea 7 está incompleta.**
   - **Qué está mal:**
     - No existen `$D/verif-empuje.tsv` ni `emp-lote-NN.tsv`.
     - No hay salida del dry-run (paso 1) ni de `verificar.sh … ; echo "rc=$?"` (paso 3).
   - **Corrección:**
     - Correr el paso 3 del plan (líneas 1201-1205).
     - Registrar `rc=0` y `grep -c FALLA verif-empuje.tsv` = `0`, junto con `grep -cP '\t(main|master|develop)\t' <(cut -f3 "$D/empuje.tsv")` = `0`.

6. **`publicar-ramas/empujar.sh:49-55` y `publicar-ramas/commitear.sh:373,378`: se filtra la URL del remoto.**
   - **Qué está mal:**
     - `detalle_push` solo reemplaza la URL cuando coincide exactamente con la configurada.
     - En `$D/empuje.tsv:42-45` quedó `'github.com:buguenocesar92/infra-contabo.git'`. Eso viola la regla de la línea 57 del plan: nunca imprimir una URL de remoto.
     - `commitear.sh` ni siquiera intenta limpiar la URL.
   - **Corrección:**
     - En los dos scripts, limpiar el texto con `sed -E "s#'[^']*'#'<origin>'#g; s#(https?://|ssh://|git@)[^ ]+#<origin>#g; s#github\.com[:/][^ ']+#<origin>#g"`, con una función común en `lib.sh`.
     - Agregar un test que haga fallar un push y compruebe que la fila no contiene la ruta del origen.
     - Limpiar las filas 42-45 ya escritas.

7. **`publicar-ramas/commitear.sh:356`: la ruta del informe de secretos queda mal formada.**
   - **Qué está mal:** el detalle usa `$rel` (`muni/x`), lo que da `…/muni/x-secretos.txt`. `empujar.sh:134` y el plan (Tarea 3, paso 6) usan el nombre del repo.
   - **Corrección:** cambiarlo por `$(basename "$repo")-secretos.txt`.

8. **Las Tareas 8 y 9 no se ejecutaron.**
   - **Qué está mal:**
     - No existen `commits.tsv`, `commits.tsv.rutas`, `verif-commits.tsv` ni la salida de la puerta de 104 filas.
     - Los informes de `/home/cesar/Dev/reports/{muni,personal}/` no están verificados en `verificacion.txt`, como exige la línea 1314 del plan.
   - **Corrección:** cuando estén resueltos los ítems 1 a 5, ejecutarlas tal como están en el plan y pegar cada salida con su `rc`.

9. **`diff.patch`: hay cambios en archivos fuera de `publicar-ramas/`.**
   - **Qué está mal:**
     - El diff toca `minimax-nocturno/minimax-nocturno`, `strix-guard/allowlist/README.md`, `strix-guard/strix-guard` (líneas 254-272 y 322) y `strix-guard/verificacion/pre-vuelo.sh`.
     - El plan solo crea archivos en `publicar-ramas/` y prohíbe tocar `~/Dev/scripts`.
     - Cualquier cambio en `strix-guard/strix-guard` cambia su sha256 y desalinea el pin.
   - **Corrección:**
     - Si alguno de estos cambios lo hizo MiniMax, revertirlo.
     - Si ya venían de otro trabajo, como el plan reconoce para `strix-guard` en el diagnóstico 3, dejar constancia en `verificacion.txt` (con mtime previo al inicio de la tarea) de que esta tarea no los tocó.

VEREDICTO: CAMBIOS
