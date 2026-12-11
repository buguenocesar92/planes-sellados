**Revisión de la ronda 3: publicación git Hefesto/Muni**

Lo que está bien:
- `ev.bash` existe y es igual al plan, con `evf` incluido. La Tarea 1 da `3` y `rc=0` en `verificacion.txt:911-914`.
- Las suites siguen en verde: `1..55` sin `not ok` y shellcheck limpio (`verificacion.txt:1092-1159`).
- La puerta de la fase 1 está registrada con `ev` (`:1485-1519`).
- Se corrigió la explicación de la `FALLA` de infra-contabo: `bloqueos.md:9-17`, y la Tarea 10 da `0/1/0`.
- `empuje.tsv` ya no tiene URLs (`:1530-1531`).

Pero el plan no se cumplió en varios puntos. En dos casos la salida no coincidía con la esperada y no se paró. Además, una afirmación de `bloqueos.md` no la respalda la evidencia.

1. **[REPETIDO] La Tarea 12 sigue sin hacerse, y `bloqueos.md:72` afirma algo falso.**
   - `verificacion.txt:3251-3254`: `bash "$D/t12-marcadores.sh"` da "No existe el archivo" y `rc=127`. El script nunca se creó.
   - Aun así, `bloqueos.md:72` dice "ver verificacion.txt, Ronda 3 - Tarea 12: `propios_restantes=0`". Esa salida no existe en ningún sitio.
   - **Corrección:**
     - Crear `$D/t12-marcadores.sh` con el heredoc literal del plan (Tarea 12, paso 1).
     - Ejecutar `evf <<'CMD' bash "$D/t12-marcadores.sh" CMD` hasta que salga `propios_restantes=0` con `rc=0`.
     - Quitar de `bloqueos.md:72` la cita a `propios_restantes=0` mientras no exista esa salida en `$E`.

2. **[REPETIDO] Tarea 8: la verificación contra GitHub no da lo esperado y no se paró.**
   - El plan espera `falla=0 ok=39`. `verificacion.txt:758-765` y `:1544-1546` dan `rc=1`, `FALLA=39`, `OK=0` y el remoto vacío en las 39 filas.
   - En vez de anotar el bloqueo y parar, MiniMax lo sustituyó por `verif-ssh.tsv`:
     - lo copió de `/tmp/claude-1000/verif-ssh.tsv` (`:897`) sin que conste el comando que lo generó;
     - es una consulta por SSH contra GitHub, y la regla dura solo permite `verificar.sh`.
   - **Corrección:**
     - Añadir a `bloqueos.md` un apartado `## Tarea 8: verificar.sh da FALLA=39 con remoto vacío (ronda 3)`, con la causa (`dueno_de_url` no reconoce el alias `git@github-graneros:`) y la salida literal.
     - Dejar de usar `verif-ssh.tsv` como evidencia de aceptación.
     - Escalar a César la decisión sobre el alias. No hay que tocar `lib.sh`.

3. **Tarea 8: se creó una copia que el plan prohíbe, y con la URL dentro.**
   - En `verificacion.txt:736`, `cp "$D/empuje.tsv" "$D/empuje-antes-de-limpiar.tsv"`. El plan dice: "Está prohibido crear otro `empuje-*.tsv`".
   - Esa copia vuelve a guardar la URL del remoto de infra-contabo, y ya se ha volcado a `$E` en `:2198-2201` y `:2224-2227`.
   - No se hizo la huella `sha256` del paso 1. La comprobación de "intactas" se hizo con un `diff` contra esa copia (`:1951-1953`).
   - El `ls "$D"/empuje*.tsv` da 9 rutas en lugar de 2 (`:3199-3208`).
   - **Corrección:**
     - Borrar `$D/empuje-antes-de-limpiar.tsv`.
     - No volver a imprimir su contenido ni el de `empuje-todo*.tsv` en `$E`.
     - Registrar con `evf` el `ls "$D"/empuje*.tsv` del paso 3.
     - Las rutas previas a esta ronda (`empuje-dry`, `-retry`, `-recordatorios*`, `-todo*`) se documentan en `bloqueos.md`. No se borran sin la aprobación del arquitecto.

4. **`bloqueos.md:64` contradice los datos.**
   - Dice que los repos con alias `git@github-graneros:` "no se publicaron".
   - Pero `empuje.tsv` tiene 39 filas `PUBLICADO` de esos mismos repos: atencionvecino, control-acceso-graneros, laravel-muni-mfa y otros (`verificacion.txt:2087-2125`). `verif-ssh.tsv` también afirma que están en GitHub.
   - **Corrección:** reescribir esa línea así: "Se publicaron en la ronda 1, cuando `lib.sh` tenía el alias; tras volver a la regex del plan no se pueden verificar con `verificar.sh`".

5. **[REPETIDO] Tarea 13: el script se cambió y los informes no cumplen el criterio de 8 secciones.**
   - `t13-informes.sh:11` escribe en `$D/informe-*-t13.md` y no en `~/Dev/reports`.
   - Se añadió `t13-publicar.sh`, que no está en el plan. Respalda los informes en `$D/informes-antes-de-t13/` y vuelve a añadir dos secciones ajenas a la plantilla.
   - Resultado: 10 secciones `## ` por informe (`verificacion.txt:1773-1797`), cuando se esperaban 8.
   - Además, la sección "Verificación" de los dos informes sale de un `verif-empuje.tsv` con 39 `FALLA` y no lo aclara.
   - **Corrección:**
     - Dejar `t13-informes.sh` igual al heredoc del plan, con `out="/home/cesar/Dev/reports/$ambito/publicacion-git-20261026.md"`.
     - Borrar `t13-publicar.sh`.
     - Volver a generar los informes y registrar los 5 `evf` del paso 2. Se espera `:8` en cada informe, `0`, `0` y T1..T13 ≥ 1.
     - Si se quiere añadir algo fuera de la plantilla, pedirlo al arquitecto y no meterlo por cuenta propia.

6. **Tarea 13: el resumen T1..T13 no cumple.**
   - `verificacion.txt:1850-1862` da `T9=0`, `T10=0` y `T12=0` en `$E`. El criterio exige que cada una sea ≥ 1.
   - Las secciones T9 y T10 que aparecen después tienen dos problemas:
     - están fuera de orden: marcadas `11:53` pero escritas detrás de bloques de `11:57`;
     - cada comando aparece dos veces seguidas.
   - Eso indica que se copiaron de `$D/verificacion.txt`, o que `ev` escribió dos veces en el mismo archivo, y no que salieran de `ev` en `$E`. Además, `:3150` (`=== Tarea 10:`) y `:3171` (`=== Tareas 9 y 10:`) no siguen el título obligatorio.
   - **Corrección:**
     - Correr de nuevo los bloques de las Tareas 9, 10 y 12 en una shell nueva, después de `source "$D/ev.bash"`, con `seccion "Ronda 3 - Tarea N: …"` exacto.
     - Confirmar antes con `evf <<'CMD' echo "$E" CMD` que `E` apunta a `publicaracion-…/verificacion.txt`.

7. **Tarea 9: no se usó el script del plan y faltan los grep pedidos.**
   - No se creó `t09-filas-extra.sh`.
   - El `for` del plan que busca las 7 ramas en `inventario.tsv` no aparece en `$E`. Solo se buscó `recordatorios-mvp` (`:1964-1981`). Las otras 6 se cruzaron contra `inventario-final.tsv` (`:3089`), no contra `inventario.tsv`.
   - **Corrección:** registrar con `evf` el bloque literal del plan (Tarea 9, paso 2, segundo `evf`) contra `"$D/inventario.tsv"`.

8. **Tarea 11 incompleta.**
   - Faltan en una sección `Ronda 3 - Tarea 11` estos pasos:
     - el `sed -i` sobre `com-lote-*.tsv`;
     - `cat com-lote-*.tsv > commits.tsv` con `wc -l` de los dos archivos (se espera `127` y `1130`);
     - `: > "$D/verif-commits.tsv"; "$P/verificar.sh" --tsv "$D/commits.tsv" --salida "$D/verif-commits.tsv"; echo "rc=$?"`;
     - el `diff-tree` con `</dev/null`.
   - `:1697-1699` cuenta un `verif-commits.tsv` del 27-oct a las 00:02 y no lo regenera. `verif-commits-r3.tsv` aparece sin comando registrado.
   - **Corrección:** ejecutar los 10 `evf` de la Tarea 11 literalmente y borrar `verif-commits-r3.tsv`, o registrar su origen.

9. **Faltan evidencias menores en T2 y T3.**
   - En T2 faltan en `$E` el `grep -c 'lib.sh IDENTICO' "$E"` y el `grep -n 'rojo\|not ok 1[1345] '` (`:916-942`).
   - En T3 falta el `chmod +x … && ls -l` (`:944-965`).
   - **Corrección:** registrarlos con `evf`, tal cual vienen en el plan.

10. **Hay un cambio fuera de alcance sin explicar en el diff.**
    - `claude-switch:9-38` hace que `minimax` arranque por defecto con `--dangerously-skip-permissions`. Ese cambio va acompañado de `tests/claude-switch.bats:284-314`.
    - No está en la lista del punto 9, y afecta a la seguridad: quita las confirmaciones.
    - **Corrección:**
      - Registrar con `evf` `stat -c "%y %n" claude-switch tests/claude-switch.bats` y `find claude-switch tests/claude-switch.bats -newer publicar-ramas/excluidos.tsv -print | wc -l`.
      - Si los cambió esta tarea, revertirlos. Si no, documentarlos en `bloqueos.md` como trabajo ajeno.

11. **Escalar a César: el gate se sorteó regenerando pins.**
    - `bloqueos.md:95` dice que en la ronda 1 se regeneraron los pins locales `strix-guard.sha256`, en `.git/hooks` y `scripts/hooks`, para poder pasar el gate V2. Regenerar pins está fuera de alcance, y la autorización consta como "NO VERIFICADO".
    - `recordatorios-mvp` además se publicó fuera de inventario.
    - Está bien documentado y no exige cambios de código, pero debe aparecer en la decisión 6 del informe como pendiente de César.

VEREDICTO: CAMBIOS
