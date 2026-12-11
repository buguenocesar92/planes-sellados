Revisé el plan contra el código. Seis objeciones; las cuatro primeras pueden dejar el resultado roto o inseguro aunque los tests den verde.

1. **Tarea 3a: `shellcheck` fallará en la verificación final (SC2034).** El plan agrega `LECTOR_NOTEBOOK="$USUARIO"` debajo del `source` en `preparar-origen-en-vps.sh`. Ningún comando de ese archivo lee la variable: la usa la lib, y `shellcheck` no la sigue sin `-x`. Con `--severity=warning`, SC2034 («appears unused») devuelve rc=1. Además, el arquitecto solo pasó `shellcheck` sobre la lib, no sobre `preparar-origen`.
   **Corrección:** escribir `export LECTOR_NOTEBOOK="$USUARIO"`, o poner `# shellcheck disable=SC2034  # la lee dar_lectura_respaldos (lib)` justo encima. Pedir también `shellcheck --shell=bash --severity=warning deploy/respaldos/notebook/preparar-origen-en-vps.sh deploy/respaldos/respaldo-graneros.sh` como verificación de la Tarea 3, no solo en la final.

2. **Tarea 3a: un `fatal` dentro del bucle deja la preparación a medias.** En la sección 3 nueva, cada `dar_lectura_respaldos … || fatal` aborta todo el script (`set -euo pipefail`, l. 30). Bastaría que fallara una sola isla, por ejemplo un hijo del home que sea un punto de montaje de solo lectura o un sistema de archivos sin ACL. Entonces no corren la sección 4 (assets), la 4b (bind mounts) ni la 5 (`authorized_keys`, l. 195-216): el notebook queda sin llave para ninguna isla. El código actual hace `aviso` y `continue` (l. 93). El texto de `fatal` también miente: si falla `setfacl -x` (lib, `|| true`) o la parte posterior a las negaciones, el home puede seguir abierto desde una corrida anterior.
   **Corrección:**
   - En los dos bucles, usar `dar_lectura_respaldos "$dir" || { aviso "No pude dejar la lectura mínima en $dir (revisa getfacl)"; FALLOS_ACL=$((FALLOS_ACL+1)); continue; }`.
   - Al final, antes del `RESUMEN`, poner `[ "${FALLOS_ACL:-0}" -eq 0 ] || aviso "$FALLOS_ACL isla(s) sin lectura mínima: el notebook no se llevará sus volcados."`.
   - En el test «el origen ya no usa grupos…», cambiar las dos regex `\|\| fatal` por `dar_lectura_respaldos "\$dir" \|\| \{ aviso` y `dar_lectura_respaldos "\$dir" sin-padre \|\| \{ aviso`.
   - Agregar `grep -q 'FALLOS_ACL' "$f"`.

3. **Tarea 1 y Fuera de alcance: no hay cómo llevar `respaldo-assets.sh` al VPS.** `instalar.sh:26-27` copia solo `respaldo-graneros.sh`, `verificar-respaldos.sh`, `lib-respaldo.sh` e `islas.conf`. Las unidades que copia (l. 34-36) tampoco incluyen `systemd/respaldo-assets.{service,timer}`. Si el coordinador sigue el plan al pie de la letra («instalar.sh y luego correr respaldo-assets.sh»), correrá el `/usr/local/sbin/respaldo-assets.sh` viejo, con 5 islas, y las 5 nuevas seguirán sin assets. Así no se cumple el objetivo.
   **Corrección:** agregar a la Tarea 1 un cambio en `instalar.sh`:
   - copiar `"$DIR"/respaldo-assets.sh` a `/usr/local/sbin/` con `chmod 750` y `chown root:root`;
   - copiar `systemd/respaldo-assets.service` y `systemd/respaldo-assets.timer` a `/etc/systemd/system/`;
   - sumar `respaldo-assets.timer` al `enable --now`;
   - sumar `/usr/local/sbin/respaldo-assets.sh` a la copia previa de las l. 19-20.

   Agregar también el test `@test "instalar.sh lleva respaldo-assets.sh y su timer al VPS" { grep -q 'respaldo-assets.sh' "${DIR_RESPALDOS}/instalar.sh"; grep -q 'respaldo-assets.timer' "${DIR_RESPALDOS}/instalar.sh"; }`.

4. **Seguridad (Tarea 2): una carrera con symlinks permite filtrar archivos de otra isla al notebook.** Esto es un TOCTOU (el archivo cambia entre que `find` lo revisa y `setfacl` lo toca):
   - `respaldos/` es del usuario de la isla: `chown "$isla:$isla" "$dir"`, `respaldo-graneros.sh:61`. Ese usuario puede crear y renombrar entradas dentro.
   - `find "$dir" -maxdepth 1 -type f -name '*.age' -exec setfacl -m u:…:r-- {} +` comprueba `-type f` y después `setfacl`, que sigue symlinks. Lo mismo hace `dar_lectura_notebook "$salida"`.
   - Una isla comprometida puede cambiar `x.age` por un symlink a `/srv/<otra-isla>/.env` (u otro archivo bajo `/srv`). Root le pondría `u:respaldo-notebook:r--`, lo que **pisa** la negación `---` de la otra isla si su pasada corrió antes.
   - Resultado: quien tenga la llave del notebook (que vive en un portátil) lee por `rrsync -ro /srv` secretos de una isla ajena. Es exactamente la fuga que el plan quiere cerrar.

   **Corrección:**
   - (a) En `respaldo-graneros.sh:59-62`, dejar `respaldos/` como `root:<isla>` 750 (`chown "root:$isla" "$dir"`). La isla sigue leyendo por grupo, pero no puede crear entradas. Agregar un test que fije ese `chown`.
   - (b) Si no se acepta (a), declararlo explícitamente en «Fuera de alcance», con el vector, como riesgo aceptado por César.

   Con (a), la negación de los hijos sigue expuesta a la misma carrera en el home (de nuevo, la isla es dueña). Solo puede negar, no conceder, pero conviene anotarlo.

5. **Tarea 4: el guardián no cubre la mitad de los cambios exigidos.** La regex no detecta:
   - las 5 filas nuevas de la tabla de bases (`docs/RESPALDOS.md:12-21`);
   - las 5 filas de la tabla de assets (l. 231-237);
   - los bullets «Cubre solo con R2 activo/bucket lock» (l. 149-151);
   - el título `## Activar R2 (pendiente…)` (l. 336);
   - la referencia «Ver «Activar R2»» (l. 42).

   El constructor puede omitirlos y el test seguirá en verde. **Corrección:** agregar al test:
   - `for i in app-ferias app-rrhh app-inventario app-accesos app-dispositivos; do [ "$(grep -c "^| \`$i\`" docs/RESPALDOS.md)" -eq 2 ]; done` (una fila en cada tabla);
   - `run grep -nE 'Cubre solo con|^## Activar R2|Ver «Activar R2»' docs/RESPALDOS.md; [ "$status" -eq 1 ]`;
   - `grep -q '^## R2 (descartado el 6-dic-2026)' docs/RESPALDOS.md`.

   Para la l. 42, indicar el texto nuevo: ya no apunta a «Activar R2».

6. **Verificación final: los escáneres corren fuera de `verificar.sh`.** `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` aparecen sueltos, así que no queda su código de salida en `verificacion.txt` y `revisar` no tiene evidencia. **Corrección:** `bash $S/verificar.sh notebook-todas-las-islas final 'red-team-fuzzer .'` y `bash $S/verificar.sh notebook-todas-las-islas final 'universal-pattern-detector --with-semgrep .'`.

Contrasté contra el código y está bien:
- Las líneas citadas de `respaldo-graneros.sh` (45, 85, 126) y de `preparar-origen-en-vps.sh` (32-37, 85-106, 224).
- `avisar` pasa el cuerpo por stdin y el asunto con `--subject` (`lib-respaldo.sh:316-321`), así que el `aviso` falso de los tests funciona.
- `log` ya existe en la lib (l. 12), y el servicio systemd no trae endurecimiento.
- `instalar.sh` corre desde el equipo de desarrollo por ssh/scp, así que el paso nuevo del README es correcto.
- `islas.conf` coincide con las filas propuestas.

Aparte, y fuera del plan: `notebook/README.md:182-185` dice «domingos a las 02:00», mientras su propia tabla (l. 241) dice 02:30 diario. Conviene alinearlo de paso en la Tarea 4.

CRITICA: OBJECIONES
