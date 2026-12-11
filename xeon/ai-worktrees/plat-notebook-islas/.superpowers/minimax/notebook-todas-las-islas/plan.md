# Plan: el notebook municipal se lleva todas las islas (bases y assets)

## Datos de cliente: no

## Zona sensible: sí
Cambia permisos (ACL y dueño) de los directorios donde viven los volcados cifrados de las bases municipales y lo que puede leer una llave SSH que vive en un portátil. La aprobación de Copilot queda provisional y `confirmar` la da otra casa.

## Objetivo
Decisión de César (6-dic-2026): no se usa R2. La copia fuera del servidor es el notebook de la Municipalidad y, en 2027, un NAS. Hoy el notebook solo trae los volcados de 7 islas y los assets de 5. Faltan las bases de app-ferias, app-rrhh, app-inventario, app-accesos, app-dispositivos y app-monitoreo, y los assets de app-ferias, app-rrhh, app-inventario, app-accesos y app-dispositivos.

En el VPS ya se aplicó a mano (6-dic, dev-9e) lo que este plan versiona: ACL de usuario `r-x` en el home de las 8 islas sin grupo, `---` en todo lo demás del home, `r-x` en `respaldos/` y `r--` en cada `.age`; sin ACL por defecto. Un drop-in temporal de systemd da `r--` a los `.age` nuevos después de cada respaldo nocturno. El pull simulado como `respaldo-notebook` da `rc=0` con 13 islas. Este plan lo lleva al repo para que una reinstalación no lo deshaga:
- la lectura mínima pasa a una función de `lib-respaldo.sh`;
- el respaldo nocturno la vuelve a aplicar cada noche;
- el respaldo nocturno da lectura a cada `.age` nuevo;
- se suman los assets de las 5 islas;
- la documentación deja de hablar de «siete islas» y de R2 como plan.

## Diagnóstico (archivo:línea, en origin/develop bd5f2b1, verificado en el worktree)
1. `deploy/respaldos/notebook/preparar-origen-en-vps.sh:85-106`. Da lectura sumando `respaldo-notebook` al grupo de cada isla (`usermod -aG`, l. 94) y abre el home con `chmod g+rx` (l. 102). Medido en el VPS: así el usuario del notebook puede leer unos 126 000 archivos de las islas fuera de `respaldos/` (código, `runner/`, repos de secretos). La llave del notebook vive en un equipo portátil. La cabecera (l. 15-16) y el aviso de la l. 224 describen ese mecanismo de grupos.
2. Una vez abierto el home con `r-x`, cualquier entrada que aparezca después en él (un deploy, un repo clonado) queda legible para el notebook si sus permisos de «otros» la dejan. Nada vuelve a negarla. Por eso la función va a `lib-respaldo.sh` y la llama también el respaldo nocturno (`respaldo-graneros.sh`, que ya hace `source` de la lib en la l. 24 y corre como root sin endurecimiento: `systemd/respaldo-graneros.service`).
3. `deploy/respaldos/respaldo-graneros.sh:85` (`chmod 640 "$salida"`). Después de esa línea nada da lectura al notebook sobre el `.age` nuevo; hoy lo hace el drop-in temporal del VPS. `anotar_aviso` existe en la l. 45 y su texto llega al correo de la l. 126-129 (`avisar`). Para el test: `avisar` usa `RESPALDO_AVISO_CMD` (`lib-respaldo.sh:316-321`) y el script acepta `RESPALDO_CONF` y `R2_ENV` (l. 26 y 28).
4. ACL por defecto prohibida: con ACL por defecto el kernel ignora el umask, y la copia SQLite en claro (`${salida}.copia`, `lib-respaldo.sh:193`) y los `.tmp`/`.cola` (`:247`, `:253`) nacerían legibles para el notebook mientras corre el respaldo. Por eso la lectura de cada `.age` se da después de `chmod 640`.
5. `deploy/respaldos/respaldo-assets.sh:105-117`. Solo 5 islas: web, atencion, inclusion, seguridad y vault. Volúmenes reales de las nuevas, verificados en el VPS: `ferias-api-graneros_storage`, `rrhh-graneros_storage`, `inventario-graneros_storage`, `registro-accesos-graneros_storage` (hoy sin `app/`; `snapshot()` lo salta sin fallar, l. 50) y `dispositivos-graneros_storage`. La cabecera (l. 9-11) dice «hasta que haya presupuesto para R2 de pago».
6. `deploy/respaldos/tests/notebook.bats:228-238`. Los tests «el origen deja atravesable el home de cada isla» (fija `chmod g+rx`) y «el respaldo de assets cubre las cinco islas con media» (fija 5).
7. `preparar-origen-en-vps.sh` se copia por `scp` a `/tmp` del VPS (`notebook/README.md:169-171`). `instalar.sh:26-27` deja `lib-respaldo.sh` en `/usr/local/sbin/`. Por eso `preparar-origen` busca la lib primero junto al repo (`$DIR/../lib-respaldo.sh`) y luego en `/usr/local/sbin`, y el README pasa a pedir `instalar.sh` antes.
8. Documentos con «siete islas» o con R2 como plan:
   - `docs/RESPALDOS.md`: l. 7, la tabla de l. 12-21 (le faltan 5 islas), l. 38-42, l. 69, l. 149-154, la tabla de assets de l. 231-237, l. 271-272 y la sección de l. 336.
   - `deploy/respaldos/notebook/README.md`: l. 9, 15-16, 23-25, 31, 174-178 y 242.
   - `deploy/respaldos/restaurar-graneros.sh`: l. 3-4, 29-30 y 35-36.
   - `deploy/respaldos/respaldo-graneros.sh`: l. 10 y 14-15.
   - `deploy/respaldos/respaldo-assets.sh`: l. 9-11.
   - `deploy/respaldos/notebook/instalar-notebook.sh:10`, `deploy/respaldos/informe-respaldos.sh:167` (texto del correo) y `deploy/respaldos/lib-respaldo.sh:276-278`.
9. `deploy/respaldos/notebook/respaldo-pull.sh:55-61` ya es genérico (`/*/respaldos/*.age`): no se toca.
10. Herramientas: `Makefile:118-125` corre bats y shellcheck por contenedor, y el constructor no tiene Docker. En esta máquina (Xeon) están instalados en el sistema, comprobado el 6-dic con `command -v`: `/usr/bin/bats` (Bats 1.13.0) y `/usr/bin/shellcheck` (0.11.0). `bats deploy/respaldos/tests/` da hoy 85 tests en verde, y `shellcheck --shell=bash --severity=warning deploy/respaldos/*.sh deploy/respaldos/notebook/*.sh` da `rc=0`.
11. `deploy/respaldos/instalar.sh:19-20, 26-31, 34-39`. Solo instala `respaldo-graneros.sh`, `verificar-respaldos.sh`, `lib-respaldo.sh`, `islas.conf` y las unidades de esos dos servicios. `respaldo-assets.sh` y `systemd/respaldo-assets.{service,timer}` existen en el repo pero ningún instalador los lleva al VPS: sin tocar `instalar.sh`, el VPS seguiría corriendo el `/usr/local/sbin/respaldo-assets.sh` viejo, con 5 islas. `respaldo-assets.sh` no carga la lib (no tiene `source`), así que basta copiarlo.
12. Carrera con enlaces simbólicos (TOCTOU). `respaldo-graneros.sh:61` deja `respaldos/` como `chown "$isla:$isla"`: el usuario de la isla puede crear y renombrar entradas dentro. Entre que `find -type f` revisa un `.age` y `setfacl` (que sigue enlaces) le da `r--`, la isla puede cambiarlo por un enlace a un archivo de otra isla (p. ej. su `.env`), y root le daría lectura al notebook. Con `respaldos/` de `root:<isla>` 750 la isla sigue leyendo por grupo, pero ya no puede crear ni renombrar entradas. Ningún test fija hoy el dueño de `respaldos/` (`grep chown deploy/respaldos/tests/*.bats` no encuentra nada).

13. `deploy/respaldos/notebook/respaldo-pull.sh` (ronda 6, auditoría MiniMax). La marca `estado/ultimo-$QUE` solo se escribe al final (l. 118). En `bd` el `rsync` de las l. 55-64 corre bajo `set -euo pipefail` (l. 5): con código 23 el script muere en esa línea, sin marca y sin explicar el 23. En `media`, l. 98-105, el 23 se explica (l. 101) pero `[ "$codigo" -ne 24 ] && exit "$codigo"` (l. 104) sale igual sin marca. `verificar-respaldo-local.sh:39-48` informa entonces «nunca corrió» o «más de N días», no «faltaban permisos». Este plan cambia el acceso de grupo a ACL de usuario: un `.age` sin ACL da justo un 23. Además, el cerrojo y el PID van fijos a `/run` (l. 28, 30 y 33): un test sin root no puede correr el script más allá de esa línea. Por eso hasta hoy solo hay tests de grep sobre el pull (`tests/notebook.bats:245-271`).
14. Los assets no usan la ACL nueva, y a propósito. `/srv/respaldos-assets` queda con `chgrp respaldo-notebook` + `chmod 750` (`preparar-origen-en-vps.sh:117-122`, sección 4, que este plan no toca). Los snapshots reciben `setfacl -R -m g:respaldo-notebook:rX` (`respaldo-assets.sh:83-86`). Es lectura por el GRUPO propio `respaldo-notebook`, no por los grupos de las islas: no abre ningún home. Su riesgo es otro (ver «Fuera de alcance»).

## Patrones de diseño (Refactoring Guru)
- **Extract Function / Move Function** (refactoring): la lectura mínima sale de un bucle de `preparar-origen-en-vps.sh` y pasa a `dar_lectura_respaldos` en `lib-respaldo.sh`. Ahí tiene dos clientes, la preparación y el respaldo nocturno, y se prueba por comportamiento en `lib.bats` con un `setfacl` falso, como las demás funciones de la lib.
- No hace falta un patrón GoF: son scripts de shell con una lista declarativa de snapshots. Se mantiene la forma existente (una línea `snapshot <isla> <volumen>` por isla).

## Paso 0 — Herramientas (antes de la Tarea 1)
```bash
command -v bats shellcheck || { echo "faltan bats/shellcheck"; exit 1; }
```
Si falta alguna, el constructor se detiene y lo informa. No usa Docker ni instala nada por su cuenta. En el Xeon las dos están instaladas (Diagnóstico 10).

## Tarea 1 — Assets de las 5 islas nuevas
En `deploy/respaldos/respaldo-assets.sh`, después de la línea `snapshot app-seguridad …` (l. 110) y antes del comentario de app-vault, agregar:
```bash
# Islas que se sumaron después (6-dic-2026): sin esto el notebook se llevaba
# sus bases pero no los archivos subidos.
snapshot app-ferias       ferias-api-graneros_storage
snapshot app-rrhh         rrhh-graneros_storage
snapshot app-inventario   inventario-graneros_storage
snapshot app-accesos      registro-accesos-graneros_storage
snapshot app-dispositivos dispositivos-graneros_storage
```
Test: en `deploy/respaldos/tests/notebook.bats`, reemplazar el test «el respaldo de assets cubre las cinco islas con media» por:
```bash
@test "el respaldo de assets cubre las diez islas con media" {
  n=$(grep -cE '^snapshot ' "${DIR_RESPALDOS}/respaldo-assets.sh")
  [ "$n" -eq 10 ]
  for par in "app-ferias ferias-api-graneros_storage" \
             "app-rrhh rrhh-graneros_storage" \
             "app-inventario inventario-graneros_storage" \
             "app-accesos registro-accesos-graneros_storage" \
             "app-dispositivos dispositivos-graneros_storage"; do
    set -- $par
    grep -qE "^snapshot[[:space:]]+$1[[:space:]]+$2([[:space:]]|\$)" "${DIR_RESPALDOS}/respaldo-assets.sh"
  done
}
```
Esto no relaja la aserción: la cuenta sube de 5 a 10 y se agregan los nombres exactos.

### 1b. `deploy/respaldos/instalar.sh` lleva `respaldo-assets.sh` y su timer al VPS (Diagnóstico 11)
1. Copia previa (l. 19-20): sumar `/usr/local/sbin/respaldo-assets.sh` a la lista del `for f in …`, para que quede guardado en `/root/respaldos-scripts-previos/<fecha>` antes de pisarlo.
2. Copia de scripts (l. 26-31):
   - agregar `"$DIR"/respaldo-assets.sh` al `scp` de la l. 26-27;
   - agregar `/usr/local/sbin/respaldo-assets.sh` al `chmod 750` de la l. 28 y al `chown root:root` de las l. 30-31.
3. Unidades (l. 34-39):
   - agregar `"$DIR"/systemd/respaldo-assets.service "$DIR"/systemd/respaldo-assets.timer` al `scp` de la l. 34-36;
   - agregar `respaldo-assets.timer` al `systemctl enable --now` de la l. 38 y al `systemctl list-timers` de la l. 39 (y subir el `head -4` a `head -5`).

Test (en `deploy/respaldos/tests/notebook.bats`, nuevo):
```bash
@test "instalar.sh lleva respaldo-assets.sh y su timer al VPS" {
  f="${DIR_RESPALDOS}/instalar.sh"
  grep -qF '"$DIR"/respaldo-assets.sh' "$f"
  grep -qF '"$DIR"/systemd/respaldo-assets.service' "$f"
  grep -qF '"$DIR"/systemd/respaldo-assets.timer' "$f"
  grep -qE 'chmod 750 .*/usr/local/sbin/respaldo-assets\.sh' "$f"
  grep -qE 'enable --now .*respaldo-assets\.timer' "$f"
  [ "$(grep -cF '/usr/local/sbin/respaldo-assets.sh' "$f")" -ge 3 ]
}
```
La última línea exige la ruta instalada en la copia previa, el `chmod` y el `chown` (tres apariciones como mínimo). Hoy el test falla en la primera aserción porque `instalar.sh` no nombra `respaldo-assets.sh`.

Verificación:
- `bash $S/verificar.sh notebook-todas-las-islas 1 --rojo 'bats deploy/respaldos/tests/notebook.bats'` antes del cambio.
- `bash $S/verificar.sh notebook-todas-las-islas 1 'bats deploy/respaldos/tests/'` después.
- `bash $S/verificar.sh notebook-todas-las-islas 1 'shellcheck --shell=bash --severity=warning deploy/respaldos/instalar.sh deploy/respaldos/respaldo-assets.sh'` después.

## Tarea 2 — Funciones de lectura mínima en lib-respaldo.sh
Archivo: `deploy/respaldos/lib-respaldo.sh`. Agregar al final, después de la última función, este bloque:
```bash
# Usuario con el que el notebook municipal se lleva los respaldos.
LECTOR_NOTEBOOK="${LECTOR_NOTEBOOK:-respaldo-notebook}"

# dar_lectura_respaldos <dir-respaldos> [sin-padre]
#
# Lectura MÍNIMA para el notebook por ACL de USUARIO, no por grupo: el grupo de
# la isla le daba a una llave que vive en un portátil todo el home (código,
# runner, repos de secretos). Deja:
#   · «---» en cada entrada del home salvo respaldos/ (manda sobre «otros»);
#   · «r-x» en respaldos/ y «r--» en cada .age ya terminado (solo archivos
#     regulares: un enlace simbólico llevaría la ACL a otro archivo);
#   · «r-x» en el home, AL FINAL: el filtro '/*/' del pull tiene que listarlo.
# Si no puede negar una entrada, quita la ACL del home y devuelve 1: un home
# abierto con una entrada sin negar es justo la fuga que esto evita.
# Sin ACL por defecto: haría legibles las copias en claro (.copia, .tmp,
# .cola) mientras corre el respaldo. Idempotente: el respaldo nocturno la
# repite para negar lo que haya aparecido en el home desde ayer.
# «sin-padre» es para /home/*/respaldos, que el notebook ve por un bind
# mount de ese mismo directorio y nunca atraviesa el home.
dar_lectura_respaldos() {
    local dir="${1%/}" modo="${2:-}" u="$LECTOR_NOTEBOOK" padre hijo
    { [ -d "$dir" ] && [ ! -L "$dir" ]; } || return 1
    padre="$(dirname "$dir")"
    if [ "$modo" != "sin-padre" ]; then
        while IFS= read -r -d '' hijo; do
            if ! setfacl -m "u:${u}:---" "$hijo"; then
                log "no pude negar ${hijo} a ${u}; cierro ${padre}"
                setfacl -x "u:${u}" "$padre" 2>/dev/null || true
                return 1
            fi
        done < <(find "$padre" -mindepth 1 -maxdepth 1 ! -path "$dir" ! -type l -print0)
    fi
    setfacl -m "u:${u}:r-x" "$dir" || return 1
    find "$dir" -maxdepth 1 -type f -name '*.age' -exec setfacl -m "u:${u}:r--" {} + || return 1
    if [ "$modo" != "sin-padre" ]; then
        setfacl -m "u:${u}:r-x" "$padre" || return 1
    fi
}

# dar_lectura_notebook <archivo>
# «r--» para el notebook sobre UN .age recién terminado. Devuelve 0 si no hay
# notebook (el usuario no existe en este servidor) y 1 si existe pero no se
# pudo dar la lectura: el que llama lo convierte en aviso del correo diario.
dar_lectura_notebook() {
    id "$LECTOR_NOTEBOOK" >/dev/null 2>&1 || return 0
    command -v setfacl >/dev/null 2>&1 || return 1
    setfacl -m "u:${LECTOR_NOTEBOOK}:r--" "$1"
}
```
La cabecera de la lib dice «No ejecuta nada al cargarse» (l. 2-3). La asignación de `LECTOR_NOTEBOOK` mantiene esa regla, igual que `CLAVE_AGE` (l. 7).

Tests: agregar al final de `deploy/respaldos/tests/lib.bats`. Su `setup()` ya carga la lib y crea `$TMP`, y su `teardown()` lo borra. Cada test corre en su propio proceso, así que el `export PATH` no se filtra a otros tests.
```bash
setfacl_falso() {
  mkdir -p "$TMP/bin"
  cat > "$TMP/bin/setfacl" <<'FALSO'
#!/usr/bin/env bash
echo "$*" >> "$LLAMADAS"
if [ -n "${FALLA_EN:-}" ] && [ "${*: -1}" = "$FALLA_EN" ]; then exit 1; fi
exit 0
FALSO
  chmod +x "$TMP/bin/setfacl"
  export LLAMADAS="$TMP/llamadas" PATH="$TMP/bin:$PATH"
  : > "$LLAMADAS"
}

id_falso() {
  mkdir -p "$TMP/bin"
  printf '#!/usr/bin/env bash\nexit %s\n' "$1" > "$TMP/bin/id"
  chmod +x "$TMP/bin/id"
}

home_falso() {
  mkdir -p "$TMP/srv/app-x/respaldos" "$TMP/srv/app-x/repo" \
           "$TMP/srv/app-x/actions-runner" "$TMP/srv/app-x/secretos-graneros"
  : > "$TMP/srv/app-x/.env"
  : > "$TMP/srv/app-x/respaldos/a.age"
  : > "$TMP/srv/app-x/respaldos/b.sql.gz.copia"
  ln -s /etc/hostname "$TMP/srv/app-x/respaldos/enlace.age"
  : > "$TMP/srv/app-x/.secreto"
  : > "$TMP/srv/app-x/..raro"
  ln -s respaldos "$TMP/srv/app-x/atajo"
}

@test "dar_lectura_respaldos niega cada entrada del home y lo abre al final" {
  setfacl_falso; home_falso
  run dar_lectura_respaldos "$TMP/srv/app-x/respaldos"
  [ "$status" -eq 0 ]
  esperado="$(printf '%s\n' \
    "-m u:respaldo-notebook:--- $TMP/srv/app-x/..raro" \
    "-m u:respaldo-notebook:--- $TMP/srv/app-x/.env" \
    "-m u:respaldo-notebook:--- $TMP/srv/app-x/.secreto" \
    "-m u:respaldo-notebook:--- $TMP/srv/app-x/actions-runner" \
    "-m u:respaldo-notebook:--- $TMP/srv/app-x/repo" \
    "-m u:respaldo-notebook:--- $TMP/srv/app-x/secretos-graneros" \
    "-m u:respaldo-notebook:r-- $TMP/srv/app-x/respaldos/a.age" \
    "-m u:respaldo-notebook:r-x $TMP/srv/app-x" \
    "-m u:respaldo-notebook:r-x $TMP/srv/app-x/respaldos" | sort)"
  [ "$(sort "$LLAMADAS")" = "$esperado" ]
  [ "$(tail -n 1 "$LLAMADAS")" = "-m u:respaldo-notebook:r-x $TMP/srv/app-x" ]
}

@test "dar_lectura_respaldos no sigue enlaces simbólicos ni toca copias en claro" {
  setfacl_falso; home_falso
  run dar_lectura_respaldos "$TMP/srv/app-x/respaldos"
  [ "$status" -eq 0 ]
  run grep -e 'atajo' -e 'enlace.age' -e 'copia' -e ' -d' -e '--default' "$LLAMADAS"
  [ "$status" -eq 1 ]
}

@test "dar_lectura_respaldos no abre el home si no pudo negar una entrada" {
  setfacl_falso; home_falso
  export FALLA_EN="$TMP/srv/app-x/.secreto"
  run dar_lectura_respaldos "$TMP/srv/app-x/respaldos"
  [ "$status" -eq 1 ]
  run grep -qx -- "-m u:respaldo-notebook:r-x $TMP/srv/app-x" "$LLAMADAS"
  [ "$status" -eq 1 ]
  grep -qx -- "-x u:respaldo-notebook $TMP/srv/app-x" "$LLAMADAS"
}

# El setfacl de los tests es falso, así que esto no prueba la semántica del
# kernel (que «-m» reemplaza la entrada del usuario y no la acumula). Prueba lo
# que sí depende del código: que la segunda pasada, la del respaldo nocturno,
# repite exactamente las mismas llamadas y que todas son «-m» (nada de --set,
# -b o -k, que borrarían las ACL de la isla).
@test "dar_lectura_respaldos aplicada dos veces hace las mismas llamadas, todas -m" {
  setfacl_falso; home_falso
  run dar_lectura_respaldos "$TMP/srv/app-x/respaldos"
  [ "$status" -eq 0 ]
  primera="$(cat "$LLAMADAS")"
  [ -n "$primera" ]
  : > "$LLAMADAS"
  run dar_lectura_respaldos "$TMP/srv/app-x/respaldos"
  [ "$status" -eq 0 ]
  [ "$(cat "$LLAMADAS")" = "$primera" ]
  [ "$(grep -cv '^-m u:respaldo-notebook:' "$LLAMADAS")" -eq 0 ]
}

@test "dar_lectura_respaldos con sin-padre no toca el home" {
  setfacl_falso
  mkdir -p "$TMP/home/app-y/respaldos" "$TMP/home/app-y/otra"
  : > "$TMP/home/app-y/respaldos/c.age"
  run dar_lectura_respaldos "$TMP/home/app-y/respaldos" sin-padre
  [ "$status" -eq 0 ]
  esperado="$(printf '%s\n' \
    "-m u:respaldo-notebook:r-- $TMP/home/app-y/respaldos/c.age" \
    "-m u:respaldo-notebook:r-x $TMP/home/app-y/respaldos" | sort)"
  [ "$(sort "$LLAMADAS")" = "$esperado" ]
}

@test "dar_lectura_notebook da r-- al archivo si existe el usuario del notebook" {
  setfacl_falso; id_falso 0
  : > "$TMP/x.age"
  run dar_lectura_notebook "$TMP/x.age"
  [ "$status" -eq 0 ]
  [ "$(cat "$LLAMADAS")" = "-m u:respaldo-notebook:r-- $TMP/x.age" ]
}

@test "dar_lectura_notebook no hace nada si no existe el usuario del notebook" {
  setfacl_falso; id_falso 1
  : > "$TMP/x.age"
  run dar_lectura_notebook "$TMP/x.age"
  [ "$status" -eq 0 ]
  [ ! -s "$LLAMADAS" ]
}

@test "dar_lectura_notebook falla si setfacl falla, para que el que llama avise" {
  setfacl_falso; id_falso 0
  : > "$TMP/x.age"
  export FALLA_EN="$TMP/x.age"
  run dar_lectura_notebook "$TMP/x.age"
  [ "$status" -eq 1 ]
}
```
Contraste hecho por el arquitecto en una copia fuera del repo: sin el bloque, los 7 tests fallan (función inexistente, código 127). Con el bloque pasan, y `shellcheck --severity=warning` de la lib da 0. Los 8 tests de la ronda 6 (se suma el de idempotencia y `home_falso` gana `actions-runner/`, `secretos-graneros/` y `.env`) fallan igual sin el bloque: `dar_lectura_respaldos` no existe y el primer `[ "$status" -eq 0 ]` recibe 127.

Verificación:
- `bash $S/verificar.sh notebook-todas-las-islas 2 --rojo 'bats deploy/respaldos/tests/lib.bats'` antes del cambio.
- `bash $S/verificar.sh notebook-todas-las-islas 2 'bats deploy/respaldos/tests/'` después.

## Tarea 3 — Cablear la lectura mínima: preparar-origen y respaldo nocturno
### 3a. `deploy/respaldos/notebook/preparar-origen-en-vps.sh`
1. Después de `RAIZ_ASSETS=…` (l. 33) y ANTES de las definiciones de `log`/`aviso`/`fatal` (l. 35-37), cargar la lib. Va antes porque la lib define su propio `log` y el script lo redefine después.
   ```bash
   # dar_lectura_respaldos vive en lib-respaldo.sh: la usa también el respaldo
   # nocturno. Desde el repo está un nivel arriba; en el VPS, donde este script
   # se copia a /tmp, es la que dejó instalar.sh en /usr/local/sbin.
   DIR_ORIGEN="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
   LIB_RESPALDO=""
   for c in "$DIR_ORIGEN/../lib-respaldo.sh" /usr/local/sbin/lib-respaldo.sh; do
       [ -f "$c" ] && { LIB_RESPALDO="$c"; break; }
   done
   [ -n "$LIB_RESPALDO" ] || { echo "Falta lib-respaldo.sh: corre antes deploy/respaldos/instalar.sh." >&2; exit 1; }
   # shellcheck source=../lib-respaldo.sh
   source "$LIB_RESPALDO"
   ```
   La l. 32 queda `USUARIO="respaldo-notebook"` como está. Debajo del `source` agregar `export LECTOR_NOTEBOOK="$USUARIO"`, para que la lib y el script usen el mismo nombre. Va con `export`: ningún comando del script lee la variable (la lee la lib) y, sin `export`, `shellcheck --severity=warning` da SC2034 («appears unused») y rc=1 (comprobado el 6-dic con shellcheck 0.11.0).
2. Sección 3 (l. 85-106): reemplazarla entera, incluido el comentario de las l. 86-88, por:
   ```bash
   # ── 3. Que pueda LEER los volcados de cada isla, y nada más ─────────────────
   # ACL de USUARIO, no grupos: el grupo de la isla le daba a esta llave —que
   # vive en un portátil— todo el home (código, runner, repos de secretos).
   # dar_lectura_respaldos (lib-respaldo.sh) niega cada entrada del home salvo
   # respaldos/ y recién al final deja listar el home, que el pull necesita.
   command -v setfacl >/dev/null || fatal "Falta setfacl (paquete acl): sin eso no se puede dar lectura mínima."
   declare -F dar_lectura_respaldos >/dev/null \
       || fatal "$LIB_RESPALDO es antigua (no trae dar_lectura_respaldos): corre antes instalar.sh."
   log "Dando lectura mínima de los volcados de cada isla…"
   # Una isla que falla NO corta la preparación: las secciones 4, 4b y 5
   # (assets, bind mounts y authorized_keys) tienen que correr igual, o el
   # notebook se queda sin llave para todas las islas.
   FALLOS_ACL=0
   for dir in /srv/*/respaldos; do
       [ -d "$dir" ] || continue
       dar_lectura_respaldos "$dir" || { aviso "No pude dejar la lectura mínima en $dir (revisa getfacl)"; FALLOS_ACL=$((FALLOS_ACL+1)); continue; }
       log "  + ACL $USUARIO ($dir)"
   done
   for dir in /home/*/respaldos; do
       [ -d "$dir" ] || continue
       dar_lectura_respaldos "$dir" sin-padre || { aviso "No pude dejar la lectura mínima en $dir (revisa getfacl)"; FALLOS_ACL=$((FALLOS_ACL+1)); continue; }
       log "  + ACL $USUARIO ($dir, vía /srv/respaldos-externos)"
   done
   ```
   `FALLOS_ACL=0` va antes de los bucles: el script corre con `set -u` (l. 30) y `$((FALLOS_ACL+1))` con la variable sin definir aborta.
   El mensaje no promete que el home quedó cerrado: si falla una negación, la lib quita la ACL del home (`setfacl -x`), pero si falla un paso posterior el home puede seguir abierto por una corrida anterior; por eso dice «revisa getfacl».
2b. Justo antes de `cat <<RESUMEN` (hoy l. 227), agregar:
   ```bash
   [ "$FALLOS_ACL" -eq 0 ] || aviso "$FALLOS_ACL isla(s) sin lectura mínima: el notebook no se llevará sus volcados."
   ```
3. Cabecera, l. 15-16: «usuario «respaldo-notebook», sin contraseña, con ACL de USUARIO que solo le deja listar el home de cada isla y leer sus respaldos/ (no es miembro de los grupos de las islas)».
4. Aviso de la l. 224: «No ve ningún .age: revisa `getfacl` de `/srv/<isla>/respaldos` y del home de la isla.».
4b. Comprobación de la l. 222: en el `ls` que corre como `respaldo-notebook`, `/home/*/respaldos/*.age` pasa a `/srv/respaldos-externos/*/*.age`. La línea queda:
   ```bash
       n_bd="$(sudo -u "$USUARIO" bash -c 'ls /srv/*/respaldos/*.age /srv/respaldos-externos/*/*.age 2>/dev/null | wc -l')"
   ```
   Motivo: con `sin-padre` el notebook no recibe nada sobre `/home/<isla>` (y ya no está en el grupo de la isla), así que el glob `/home/*/respaldos` no se expande para él y esas copias no se cuentan. El notebook las ve por el bind mount de la sección 4b (l. 141-164, `/srv/respaldos-externos/<isla>`), que es además lo único que alcanza `rrsync -ro /srv`. `/srv/*/respaldos/*.age` se queda: cubre las islas bajo `/srv`; el glob nuevo cubre las de `/home`.
5. No se quitan en este script las membresías de grupo que ya existen en el VPS (ver Fuera de alcance).

### 3b. `deploy/respaldos/respaldo-graneros.sh`
0. l. 60-62: `chown "$isla:$isla" "$dir" 2>/dev/null || true` (l. 61, dentro del `if [ "${RESPALDO_SIN_SUDO:-0}" != "1" ]`) pasa a fallar cerrado, sin `|| true`: `chown "root:$isla" "$dir" || { anotar_fallo "${isla}: no se pudo dejar ${dir} como root:${isla}"; continue; }` (Diagnóstico 12; `anotar_fallo` existe en la l. 44 y `mkdir` ya hace lo mismo en la l. 58-59). Así, si el `chown` falla, no se hace el `chmod 750` ni se respalda esa isla con un directorio que sigue siendo de la isla, y el correo diario lo cuenta como FALLO. Con `RESPALDO_SIN_SUDO=1` el bloque no corre, como hoy. El `chmod 750` de la l. 63 no cambia: la isla sigue leyendo sus volcados por grupo, pero ya no puede crear, renombrar ni borrar entradas en `respaldos/`, así que no puede cambiar un `.age` por un enlace simbólico entre el `find` y el `setfacl` de root. El `chown "$isla:$isla" "$salida"` de la l. 83 no se toca. Comentario encima de la l. 61: «root es dueño de respaldos/: si la isla pudiera renombrar entradas, cambiaría un .age por un enlace a un archivo de otra isla justo antes de que root le dé lectura al notebook.» **Punto de corte (ronda 6):** es decisión de César y se cierra ANTES de sellar, no durante la construcción. Con la opción (a) el plan se sella tal cual. Con la (b), el arquitecto saca en una ronda 7, antes de sellar, cuatro cosas: este punto 0, el test «respaldos/ es de root…» (Tarea 3, con su guardia de fallo cerrado), el test «RESPALDOS.md dice que respaldos/ es de root:<isla>» (Tarea 4) y la mitad «`root:<isla>`» de la l. 37 de la Tarea 4. Además, deja el vector del Diagnóstico 12 aceptado por escrito en «Fuera de alcance». El constructor nunca decide esto: si el plan le llega sellado, implementa lo que diga.
1. Justo después de `chmod 640 "$salida"` (l. 85), en las dos líneas siguientes:
   ```bash
       dar_lectura_notebook "$salida" \
           || anotar_aviso "${nombre}: sin ACL de lectura para el notebook en ${salida##*/}"
   ```
   Va después del `chmod` porque `chmod` recalcula la máscara de la ACL.
2. Antes de `if [ -n "$ERRORES" ]; then` (l. 126), para que los avisos entren al correo del día:
   ```bash
   # Lectura mínima del notebook en el home de cada isla bajo /srv. Se repite
   # cada noche porque lo que aparezca en el home después de abrirlo (un
   # deploy, un repo clonado) no trae la negación. Es idempotente.
   if id "$LECTOR_NOTEBOOK" >/dev/null 2>&1; then
       for d in "${RAIZ_ISLAS:-/srv}"/*/respaldos; do
           [ -d "$d" ] || continue
           dar_lectura_respaldos "$d" \
               || anotar_aviso "${d}: no pude dejar la lectura mínima del notebook (revisa getfacl)"
       done
   fi
   ```
3. Cabecera:
   - l. 10: «Las siete islas» pasa a «Todas las islas de islas.conf».
   - l. 14-15: «Destinos: <home de la isla>/respaldos. De ahí el notebook municipal se los lleva cada mañana (deploy/respaldos/notebook/); R2 quedó descartado (César, 6-dic-2026) y su subida solo corre si alguien crea /root/.r2-graneros.env.»

### Tests (en `deploy/respaldos/tests/notebook.bats`)
Borrar el test «el origen deja atravesable el home de cada isla» (l. 228-233): su mecanismo (`chmod g+rx`) desaparece a propósito y lo sustituyen los de abajo. Agregar:
```bash
@test "el origen ya no usa grupos de isla y cablea la lectura mínima" {
  f="${DIR_RESPALDOS}/notebook/preparar-origen-en-vps.sh"
  run grep -E 'usermod -aG' "$f"
  [ "$status" -eq 1 ]
  run grep -E 'chmod g\+rx' "$f"
  [ "$status" -eq 1 ]
  grep -qE 'dar_lectura_respaldos "\$dir" \|\| \{ aviso' "$f"
  grep -qE 'dar_lectura_respaldos "\$dir" sin-padre \|\| \{ aviso' "$f"
  grep -qE '^[[:space:]]*FALLOS_ACL=0' "$f"
  grep -qE 'FALLOS_ACL=\$\(\(FALLOS_ACL\+1\)\)' "$f"
  grep -qE '\[ "\$FALLOS_ACL" -eq 0 \] \|\| aviso' "$f"
  run grep -E 'dar_lectura_respaldos .*\|\| fatal' "$f"
  [ "$status" -eq 1 ]
}

@test "una isla que falla no corta la preparación antes de authorized_keys" {
  f="${DIR_RESPALDOS}/notebook/preparar-origen-en-vps.sh"
  aviso_l="$(grep -n '\[ "\$FALLOS_ACL" -eq 0 \]' "$f" | head -1 | cut -d: -f1)"
  llaves_l="$(grep -n 'authorized_keys' "$f" | tail -1 | cut -d: -f1)"
  resumen_l="$(grep -n '^cat <<RESUMEN' "$f" | head -1 | cut -d: -f1)"
  [ -n "$aviso_l" ] && [ -n "$llaves_l" ] && [ -n "$resumen_l" ]
  [ "$llaves_l" -lt "$aviso_l" ] && [ "$aviso_l" -lt "$resumen_l" ]
}

@test "respaldos/ es de root: la isla no puede cambiar un .age por un enlace" {
  f="${DIR_RESPALDOS}/respaldo-graneros.sh"
  grep -qF 'chown "root:$isla" "$dir"' "$f"
  run grep -F 'chown "$isla:$isla" "$dir"' "$f"
  [ "$status" -eq 1 ]
  # falla cerrado: el chown de respaldos/ no se traga el error
  linea="$(grep -F 'chown "root:$isla" "$dir"' "$f")"
  [ "$(printf '%s\n' "$linea" | wc -l)" -eq 1 ]
  [[ "$linea" != *'|| true'* ]]
  [[ "$linea" != *'2>/dev/null'* ]]
  chown_l="$(grep -n 'chown "root:\$isla" "\$dir"' "$f" | head -1 | cut -d: -f1)"
  sed -n "${chown_l},$((chown_l + 2))p" "$f" | grep -q 'anotar_fallo'
  sed -n "${chown_l},$((chown_l + 2))p" "$f" | grep -q 'continue'
}

@test "la comprobación final cuenta los .age por donde los ve el notebook" {
  f="${DIR_RESPALDOS}/notebook/preparar-origen-en-vps.sh"
  linea="$(grep -F "ls /srv/*/respaldos/*.age" "$f")"
  [ "$(printf '%s\n' "$linea" | wc -l)" -eq 1 ]
  printf '%s' "$linea" | grep -qF '/srv/respaldos-externos/*/*.age'
  run grep -F '/home/*/respaldos/*.age' "$f"
  [ "$status" -eq 1 ]
}

@test "el origen exige setfacl antes de recorrer los respaldos" {
  f="${DIR_RESPALDOS}/notebook/preparar-origen-en-vps.sh"
  chequeo="$(grep -n 'command -v setfacl' "$f" | head -1 | cut -d: -f1)"
  bucle="$(grep -n 'for dir in /srv/\*/respaldos' "$f" | head -1 | cut -d: -f1)"
  [ -n "$chequeo" ] && [ -n "$bucle" ]
  [ "$chequeo" -lt "$bucle" ]
}

# Corre respaldo-graneros.sh sin islas, con id/setfacl/aviso falsos, para ver
# solo la pasada nocturna de lectura mínima sobre RAIZ_ISLAS.
nocturno_falso() {
  mkdir -p "$TMP/bin" "$TMP/srv/app-x/respaldos" "$TMP/srv/app-x/nuevo-deploy"
  : > "$TMP/srv/app-x/respaldos/a.age"
  printf '#!/usr/bin/env bash\nexit 0\n' > "$TMP/bin/id"
  cat > "$TMP/bin/setfacl" <<'FALSO'
#!/usr/bin/env bash
echo "$*" >> "$LLAMADAS"
if [ -n "${FALLA_EN:-}" ] && [ "${*: -1}" = "$FALLA_EN" ]; then exit 1; fi
exit 0
FALSO
  printf '#!/usr/bin/env bash\n{ echo "$*"; cat; } > "%s/aviso"\n' "$TMP" > "$TMP/bin/aviso"
  chmod +x "$TMP/bin/id" "$TMP/bin/setfacl" "$TMP/bin/aviso"
  : > "$TMP/islas-vacia.conf"
  : > "$TMP/llamadas"
}

correr_nocturno() {
  LLAMADAS="$TMP/llamadas" PATH="$TMP/bin:$PATH" RESPALDO_CONF="$TMP/islas-vacia.conf" \
    R2_ENV="$TMP/no-existe.env" RAIZ_ISLAS="$TMP/srv" RESPALDO_AVISO_CMD="$TMP/bin/aviso" \
    run bash "${DIR_RESPALDOS}/respaldo-graneros.sh"
}

@test "el respaldo nocturno vuelve a negar lo nuevo del home y deja leer respaldos/" {
  nocturno_falso
  correr_nocturno
  [ "$status" -eq 0 ]
  grep -qx -- "-m u:respaldo-notebook:--- $TMP/srv/app-x/nuevo-deploy" "$TMP/llamadas"
  grep -qx -- "-m u:respaldo-notebook:r-- $TMP/srv/app-x/respaldos/a.age" "$TMP/llamadas"
  [ "$(tail -n 1 "$TMP/llamadas")" = "-m u:respaldo-notebook:r-x $TMP/srv/app-x" ]
  [ ! -e "$TMP/aviso" ]
}

@test "si no puede dejar la lectura mínima, el correo diario lo dice" {
  nocturno_falso
  export FALLA_EN="$TMP/srv/app-x/nuevo-deploy"
  correr_nocturno
  [ -f "$TMP/aviso" ]
  grep -q "lectura mínima del notebook" "$TMP/aviso"
  run grep -qx -- "-m u:respaldo-notebook:r-x $TMP/srv/app-x" "$TMP/llamadas"
  [ "$status" -eq 1 ]
}

@test "el respaldo nocturno da lectura al .age recién hecho y avisa por correo si falla" {
  f="${DIR_RESPALDOS}/respaldo-graneros.sh"
  chmod_l="$(grep -n 'chmod 640 "\$salida"' "$f" | head -1 | cut -d: -f1)"
  acl_l="$(grep -n 'dar_lectura_notebook "\$salida"' "$f" | head -1 | cut -d: -f1)"
  [ -n "$chmod_l" ] && [ -n "$acl_l" ]
  [ "$acl_l" -eq $((chmod_l + 1)) ]
  sed -n "$((acl_l + 1))p" "$f" | grep -q 'anotar_aviso'
}

# Guardián de regresión, no el rojo de la tarea: hoy ya pasa. Detecta -d, -dm,
# -Rdm y --default en cualquier script de respaldos.
@test "ningún script de respaldos pone ACL por defecto" {
  run grep -rE 'setfacl([^|;]*[[:space:]])?(-[A-Za-z]*d[A-Za-z]*|--default)([[:space:]=]|$)' \
    "${DIR_RESPALDOS}" --include='*.sh'
  [ "$status" -eq 1 ]
}
```
Notas para el constructor:
- El `setup()` de `notebook.bats` exporta `RESPALDO_CONF="$TMP/conf"` (es la conf del notebook). `correr_nocturno` lo pisa en línea con `islas-vacia.conf`; no cambiar el `setup()`.
- Con `islas-vacia.conf`, el script no vuelca nada y no toca `/srv` real: `RAIZ_ISLAS` apunta a `$TMP/srv`.
- «la comprobación final cuenta los .age…» falla hoy por la razón correcta: la l. 222 tiene `/home/*/respaldos/*.age` y no `/srv/respaldos-externos/*/*.age` (falla la tercera línea). La segunda línea exige una sola coincidencia, para que una copia vieja de la línea no deje pasar el test.
- El arquitecto contrastó los tres primeros tests nocturnos en una copia fuera del repo: fallan contra el código actual y pasan con 3b. También comprobó la regex del guardián: no encuentra nada en el código actual y detecta `-d`, `-dm`, `-Rdm` y `--default`. No se dispara con `-m`, `-R -m`, `-x` ni con `find … -exec setfacl -m`.

Verificación:
- `bash $S/verificar.sh notebook-todas-las-islas 3 --rojo 'bats deploy/respaldos/tests/notebook.bats'` antes del cambio.
- `bash $S/verificar.sh notebook-todas-las-islas 3 'bats deploy/respaldos/tests/'` después.
- `bash $S/verificar.sh notebook-todas-las-islas 3 'shellcheck --shell=bash --severity=warning deploy/respaldos/lib-respaldo.sh deploy/respaldos/notebook/preparar-origen-en-vps.sh deploy/respaldos/respaldo-graneros.sh'` después.

## Tarea 4 — Documentos: islas de islas.conf, R2 descartado, notebook + NAS en 2027
Guardián primero, en `deploy/respaldos/tests/notebook.bats`:
```bash
@test "la documentación no habla de siete islas ni de R2 como plan pendiente" {
  run grep -rniE 'siete islas|por siete|7 islas|7 bases|R2 de pago|R2 siga pendiente|No reemplaza a R2|Sigue sin reemplazar a R2' \
    "${DIR_RESPALDOS}/../../docs/RESPALDOS.md" "${DIR_RESPALDOS}" --include='*.sh' --include='*.md'
  [ "$status" -eq 1 ]
}

@test "las tablas de RESPALDOS.md traen las islas nuevas y R2 figura como descartado" {
  doc="${DIR_RESPALDOS}/../../docs/RESPALDOS.md"
  for i in app-ferias app-rrhh app-inventario app-accesos app-dispositivos; do
    [ "$(grep -c "^| \`$i\`" "$doc")" -eq 2 ]
  done
  for par in "app-ferias ferias-api-graneros_storage" "app-rrhh rrhh-graneros_storage" \
             "app-inventario inventario-graneros_storage" \
             "app-accesos registro-accesos-graneros_storage" \
             "app-dispositivos dispositivos-graneros_storage"; do
    set -- $par
    grep -qF "| \`$1\` | \`$2\` |" "$doc"
  done
  run grep -nE 'Cubre solo con|^## Activar R2|Ver «Activar R2»' "$doc"
  [ "$status" -eq 1 ]
  grep -q '^## R2 (descartado el 6-dic-2026)' "$doc"
}

# El nombre del respaldo de cada fila se contrasta con la columna 3 de
# islas.conf (lo que de verdad escribe respaldo-graneros.sh:77 y :71), no con
# una lista copiada en el test.
@test "la tabla de bases de RESPALDOS.md trae cada isla de islas.conf con su nombre de respaldo" {
  doc="${DIR_RESPALDOS}/../../docs/RESPALDOS.md"
  conf="${DIR_RESPALDOS}/islas.conf"
  [ -f "$doc" ] && [ -f "$conf" ]
  n=0
  while IFS='|' read -r isla _ nombre motor _; do
    isla="${isla//[[:space:]]/}"; nombre="${nombre//[[:space:]]/}"; motor="${motor//[[:space:]]/}"
    case "$isla" in ''|'#'*) continue ;; esac
    if [ "$motor" = sqlite ]; then ext=sqlite3.age; else ext=sql.gz.age; fi
    grep -qF "| \`$isla\` |" "$doc" || { echo "falta la fila de $isla"; return 1; }
    grep -F "| \`$isla\` |" "$doc" | grep -qF "| \`${nombre}-<fecha>.${ext}\` |" \
      || { echo "$isla: la fila no dice ${nombre}-<fecha>.${ext}"; return 1; }
    n=$((n+1))
  done < "$conf"
  [ "$n" -eq 13 ]
}

@test "RESPALDOS.md dice que respaldos/ es de root:<isla>" {
  doc="${DIR_RESPALDOS}/../../docs/RESPALDOS.md"
  [ -f "$doc" ]
  run grep -F 'Propietario el usuario de la isla' "$doc"
  [ "$status" -eq 1 ]
  grep -qF '`root:<isla>`' "$doc"
}

@test "las instrucciones piden instalar.sh antes de copiar preparar-origen al VPS" {
  for f in "${DIR_RESPALDOS}/notebook/README.md" "${DIR_RESPALDOS}/notebook/instalar-notebook.sh"; do
    inst="$(grep -n 'bash deploy/respaldos/instalar.sh' "$f" | head -1 | cut -d: -f1)"
    scp_l="$(grep -n 'scp deploy/respaldos/notebook/preparar-origen-en-vps.sh' "$f" | head -1 | cut -d: -f1)"
    [ -n "$inst" ] && [ -n "$scp_l" ]
    [ "$inst" -lt "$scp_l" ]
  done
}

@test "la documentación no dice que los assets o su pull son semanales" {
  run grep -rniE 'domingo' \
    "${DIR_RESPALDOS}/../../docs/RESPALDOS.md" "${DIR_RESPALDOS}" --include='*.sh' --include='*.md'
  [ "$status" -eq 1 ]
}
```
En los tres guardianes la ruta `docs/RESPALDOS.md` se pasa explícita junto con `-r`: si no existiera, `grep` devolvería 2 y `[ "$status" -eq 1 ]` fallaría, así que no hay verde falso por archivo ausente. El conteo `-eq 2` es una fila en la tabla de bases y otra en la de assets; hoy ninguna de las cinco islas aparece en el documento.
Hoy falla. El arquitecto corrió el grep el 6-dic y encontró coincidencias en:
- `docs/RESPALDOS.md:7,69,271`;
- `notebook/README.md:9,15,23,31,242`;
- `notebook/instalar-notebook.sh:10`;
- `restaurar-graneros.sh:4,29`;
- `respaldo-graneros.sh:10`;
- `respaldo-assets.sh:11`;
- `informe-respaldos.sh:167`;
- `lib-respaldo.sh:276,278`.

Los tres tests nuevos también fallan hoy por la razón correcta (contrastado por el arquitecto el 7-dic con el mismo bucle en bash sobre el worktree):
- «la tabla de bases…» falla con `falta la fila de app-ferias`: las 8 filas que ya existen coinciden con la columna 3 de `islas.conf` y las 5 nuevas faltan. El `[ "$n" -eq 13 ]` impide el verde falso si el bucle no leyera ninguna isla. Si una fila nueva dijera `registro-accesos-graneros-<fecha>…`, falla con «la fila no dice registro-accesos-<fecha>.sql.gz.age».
- «RESPALDOS.md dice que respaldos/ es de root:<isla>» falla porque `docs/RESPALDOS.md:37` dice «Propietario el usuario de la isla».
- «las instrucciones piden instalar.sh…» falla porque ni `notebook/README.md` ni `instalar-notebook.sh` nombran hoy `bash deploy/respaldos/instalar.sh` (comprobado con `grep -n`; tampoco hay una mención anterior que dé verde falso con `head -1`).

Ese fallo es el rojo de la tarea. La Tarea 3 ya cambia la l. 10 de `respaldo-graneros.sh`; aunque la Tarea 3 esté hecha, el test sigue fallando por las demás. Los `.bats` quedan fuera del grep a propósito: sus comentarios cuentan historia.

Cambios. Usar el texto indicado; se puede ajustar la redacción sin cambiar el contenido.
1. `docs/RESPALDOS.md`:
   - l. 7: «Las siete islas del VPS municipal» → «Todas las islas de `deploy/respaldos/islas.conf` en el VPS municipal».
   - Tabla l. 12-21: agregar las 5 islas que faltan, con tamaño «—». Las filas, sacadas de `islas.conf`:
     - `app-ferias` | ferias-api-graneros | MariaDB | `ferias-api-graneros-<fecha>.sql.gz.age`
     - `app-rrhh` | rrhh-graneros | MariaDB | `rrhh-<fecha>.sql.gz.age`
     - `app-inventario` | inventario-graneros | MariaDB | `inventario-<fecha>.sql.gz.age`
     - `app-accesos` | registro-accesos-graneros | MariaDB | `registro-accesos-<fecha>.sql.gz.age`
     - `app-dispositivos` | dispositivos-graneros | MariaDB | `dispositivos-<fecha>.sql.gz.age`
     Formato exacto de cada fila, como las existentes (el test busca `` | `<isla>` | `` y `` | `<nombre>-<fecha>.sql.gz.age` | ``):
     ```
     | `app-ferias` | ferias-api-graneros | MariaDB | `ferias-api-graneros-<fecha>.sql.gz.age` | — |
     ```
   - l. 37: «Propietario el usuario de la isla, directorio 750, archivos 640.» → «Directorio 750 de `root:<isla>`, para que la isla lea sin poder renombrar ni sustituir archivos por enlaces; archivos 640 de `<isla>:<isla>`, con ACL de usuario de solo lectura para `respaldo-notebook`.» Sigue a la Tarea 3b punto 0: si César elige la alternativa (b) (no cambiar el dueño), esta línea y su test se quitan junto con ese punto.
   - l. 38-42, el bullet de R2: reemplazarlo por «**Fuera del servidor: el notebook de la Municipalidad**, que se lleva cada mañana los `.age` y los snapshots de assets (sección del notebook más abajo); en 2027 se suma un NAS. **R2 quedó descartado** (César, 6-dic-2026): el código de subida sigue en el script pero solo corre si alguien crea `/root/.r2-graneros.env`.»
   - l. 69: «(el mismo comando para las siete islas)» → «(el mismo comando para todas las islas)».
   - l. 149-154: los dos bullets «Cubre solo con R2 activo» y «Cubre solo con bucket lock» se reemplazan por uno: «**Cubre con la copia del notebook:** que un borrado o un ransomware en el VPS no se lleve también las copias. El notebook no tiene llave de escritura en el VPS y el VPS no puede borrar en el notebook.»
   - Tabla de assets (l. 231-237): agregar las 5 filas de la Tarea 1 (`app-ferias`/`ferias-api-graneros_storage`, `app-rrhh`/`rrhh-graneros_storage`, `app-inventario`/`inventario-graneros_storage`, `app-accesos`/`registro-accesos-graneros_storage`, `app-dispositivos`/`dispositivos-graneros_storage`), con tamaño «—».
   - l. 271-272: «**Sigue sin reemplazar a R2.** …» → «**Es una sola ubicación más.** El notebook y el municipio comparten edificio: un incendio o un robo se lleva las dos cosas. La segunda ubicación es el NAS previsto para 2027.»
   - l. 336: el título pasa a «## R2 (descartado el 6-dic-2026)». Agregar debajo: «César descartó R2 el 6-dic-2026; la copia externa es el notebook y, en 2027, un NAS. Lo que sigue queda solo como referencia, por si la decisión cambia.» El resto de la sección no se toca.
2. `deploy/respaldos/notebook/README.md`:
   - l. 9: «describe las siete islas» → «describe las islas de `islas.conf`».
   - l. 15-16: «y mientras R2 siga pendiente de la cuenta Cloudflare del municipio, las copias…» → «y sin una copia fuera del servidor, las copias de base viven **en el mismo disco que las bases** —que, como dice el propio runbook, es tanto como no tener respaldo—. R2 quedó descartado (César, 6-dic-2026).»
   - l. 23-25: «**No reemplaza a R2.** …» → «**Es una sola ubicación más.** El notebook y el municipio comparten edificio; un incendio o un robo se lleva las dos cosas. En 2027 se suma un NAS como segunda ubicación.»
   - l. 31: «de las 7 islas» → «de todas las islas».
   - Paso 5 (l. 166-171): antes de los `scp`, agregar la línea `bash deploy/respaldos/instalar.sh   # deja lib-respaldo.sh en /usr/local/sbin; preparar-origen la usa`.
   - l. 174-178: reescribir. El usuario recibe ACL de USUARIO, no grupos. Puede listar el home de cada isla, todo lo demás del home le queda negado y lee `respaldos/` y sus `.age`. El respaldo nocturno repite esa ACL cada noche y da `r--` a cada `.age` nuevo. Por qué no grupos: el grupo de la isla le daba todo el home a una llave que vive en un portátil.
   - l. 242: «Volcado cifrado de las 7 bases» → «Volcado cifrado de cada base de `islas.conf`».
3. `deploy/respaldos/restaurar-graneros.sh` (solo comentarios):
   - l. 3: «desde R2 o desde una copia local» → «desde una copia local (la del notebook o la del VPS) o, si algún día se reactiva, desde R2».
   - l. 4: «para las siete islas» → «para todas las islas de islas.conf».
   - l. 29-30: «por siete islas, con rutas distintas —seis en /srv y una en /home—» → «por cada isla, con rutas distintas —casi todas en /srv y alguna en /home—».
   - l. 35-36: «siete conexiones SSH para leer siete directorios» → «una conexión SSH por isla».
4. `deploy/respaldos/respaldo-assets.sh` (solo comentarios), l. 9-11: «Es una medida puente hasta que haya presupuesto para R2 de pago (fin de 2026).» → «La copia fuera del servidor es el notebook municipal (párrafo siguiente) y, en 2027, un NAS; R2 quedó descartado (César, 6-dic-2026).»
5. `deploy/respaldos/notebook/instalar-notebook.sh`:
   - l. 10 (comentario): «de las siete islas» → «de todas las islas».
   - Instrucciones que imprime (l. 224-229, paso «2) Abrir la puerta en el VPS»): antes de la línea `scp deploy/respaldos/notebook/preparar-origen-en-vps.sh graneros:/tmp/` (l. 226), agregar con la misma sangría `bash deploy/respaldos/instalar.sh   # deja lib-respaldo.sh en /usr/local/sbin; preparar-origen la usa`, igual que en el README (punto 2, paso 5).
6. `deploy/respaldos/informe-respaldos.sh:167` (texto del correo): «Mientras R2 siga pendiente, el notebook es la única copia fuera de este VPS» → «Hasta que llegue el NAS (2027), el notebook es la única copia fuera de este VPS».
7. `deploy/respaldos/lib-respaldo.sh:276-278` (solo comentario):
   - «si se le pasan las siete islas mezcladas» → «si se le pasan todas las islas mezcladas»;
   - «Con 7 islas × 10 días eso borraba» → «Cuando eran siete, con 10 días por isla eso borraba».

   El segundo cambio no coincide con el guardián porque no dice «siete islas».
8. Frecuencia de los assets. Los timers son diarios: `systemd/respaldo-assets.timer:8` (`*-*-* 02:30:00`) y `notebook/systemd/respaldo-notebook-media.timer:6` (`*-*-* 05:30:00`). Cinco textos todavía dicen «domingo»:
   - `docs/RESPALDOS.md:226-227`: «los **domingos a las 02:00** (`respaldo-assets.timer`)» → «**cada día a las 02:30** (`respaldo-assets.timer`)».
   - `docs/RESPALDOS.md:256`: «y cada domingo los snapshots de assets» → «y los snapshots de assets».
   - `deploy/respaldos/notebook/README.md:184-185`: «Ahora corre los domingos a las 02:00, antes de que el notebook se lo lleve a las 04:00.» → «Ahora corre cada día a las 02:30, antes de que el notebook se lo lleve a las 05:30.» (coincide con la tabla de la l. 241).
   - `deploy/respaldos/notebook/instalar-notebook.sh:194`: «media domingo 04:00» → «media 05:30 diario».
   - `deploy/respaldos/respaldo-assets.sh:14` (comentario): «estos snapshots cada domingo por Tailscale» → «estos snapshots cada mañana por Tailscale».
8b. `deploy/respaldos/systemd/respaldo-assets.service:2` (`Description=Snapshot semanal de los assets subidos (fotos, videos, documentos)`) → `Description=Snapshot diario de los assets subidos (fotos, videos, documentos)`. El timer ya es diario (`respaldo-assets.timer:8-12`). Test nuevo en `notebook.bats`:
   ```bash
   @test "respaldo-assets.service no se describe como semanal" {
     f="${DIR_RESPALDOS}/systemd/respaldo-assets.service"
     [ -f "$f" ]
     run grep -i 'semanal' "$f"
     [ "$status" -eq 1 ]
     grep -q '^Description=Snapshot diario' "$f"
   }
   ```
   Hoy falla en el `[ "$status" -eq 1 ]` (el grep encuentra «semanal»).
9. Sobre `docs/RESPALDOS.md:42` y `:154` («Ver «Activar R2»»): las dos quedan dentro de los bloques que ya se reemplazan (l. 38-42 y l. 149-154, punto 1); el texto nuevo no remite a «Activar R2». Si queda una referencia a la sección, se escribe «Ver «R2 (descartado el 6-dic-2026)»».

Verificación:
- `bash $S/verificar.sh notebook-todas-las-islas 4 --rojo 'bats deploy/respaldos/tests/notebook.bats'` antes del cambio.
- `bash $S/verificar.sh notebook-todas-las-islas 4 'bats deploy/respaldos/tests/'` después.

## Tarea 5 — El pull del notebook deja marca y constancia aunque rsync termine con 23 (Diagnóstico 13)
Archivos: `deploy/respaldos/notebook/respaldo-pull.sh` y `deploy/respaldos/notebook/verificar-respaldo-local.sh`. Es el único cambio de este plan en el lado del notebook.

Regla:
- **0**: sigue como hoy.
- **23 y 24**: el script escribe la marca `ultimo-$QUE`, porque el pull sí corrió. Solo el 23 es copia parcial; el 24 no. En cada código pasa algo distinto:
  - **23**: deja constancia en `estado/parcial-$QUE` y sale con 23 al final, así que systemd marca la unidad como fallida. No es un éxito silencioso.
  - **24**: un archivo desapareció del origen durante la copia. No es copia parcial: lo copiado es todo lo que había que copiar. Se tolera como `media` ya hacía (l. 102-104): marca, sin `parcial-$QUE`, salida 0 y la purga corre normal. En `bd` hoy un 24 mataba el script por `set -e` (l. 5, 55-64); ahora también se tolera.
- **Otro código**: sale de inmediato, sin marca.
- Con copia parcial (solo el 23) **no se purga nada**, ni en `bd` ni en `media`. Así un snapshot incompleto nunca desplaza a uno completo por la retención por cantidad.
- Un pull completo borra `parcial-$QUE`.

Paso 5a, primero y por separado: el cerrojo y el PID pasan a un directorio configurable. Sin esto ningún test sin root puede llegar más allá de la l. 28, y el rojo de 5b sería por permiso denegado en `/run`, no por la marca. En `respaldo-pull.sh`, reemplazar las l. 28, 30 y 33:
```bash
# RESPALDO_PULL_RUN existe solo para los tests: en el notebook es /run.
RUN_PULL="${RESPALDO_PULL_RUN:-/run}"
exec 9>"$RUN_PULL/respaldo-pull-$QUE.lock"
if ! flock -n 9; then
    echo "Ya hay un respaldo de '$QUE' en curso (PID $(cat "$RUN_PULL/respaldo-pull-$QUE.pid" 2>/dev/null)). Se omite." >&2
    exit 0
fi
echo $$ > "$RUN_PULL/respaldo-pull-$QUE.pid"
```

Paso 5b, en `respaldo-pull.sh`:
1. Justo después de `log() { … }` (l. 41), agregar:
   ```bash
   # revisar_rsync <codigo>. 0 sigue. 23 es copia PARCIAL y 24 (un archivo
   # desapareció) se tolera sin más: se sigue para
   # escribir la marca (el pull SÍ corrió); con 23 queda constancia en
   # estado/parcial-$QUE, que el verificador reporta, y el script sale con 23 al
   # final para que systemd la marque fallida. Otro código: sale ya, sin marca.
   # Sin esto, un 23 mataba el script sin marca y el verificador decía «nunca
   # corrió» sin decir que en realidad faltaban permisos en el VPS.
   PARCIAL=""
   revisar_rsync() {
       local codigo="$1"
       [ "$codigo" -eq 0 ] && return 0
       log "rsync termino con codigo $codigo"
       case "$codigo" in
           23) log "  (23 = no pudo leer algo: revisa permisos en el VPS)"
               PARCIAL="rsync 23: no pudo leer algo en el VPS (revisa getfacl de las islas)" ;;
           24) log "  (24 = algun archivo desaparecio mientras copiaba; no es grave)" ;;
           *)  exit "$codigo" ;;
       esac
   }
   ```
2. `bd`: `codigo=0` en la línea anterior al `rsync -a` (l. 55). La última línea del `rsync` (l. 64) pasa a `"$ALMACEN/bd/" || codigo=$?`, seguida de `revisar_rsync "$codigo"`. El `find … -delete` de la l. 69 queda dentro de `if [ -z "$PARCIAL" ]; then … fi`, y al comentario de las l. 66-68 se le suma «Con una copia parcial no se borra nada.».
3. `media`: `codigo=0` en la línea anterior al `rsync -aH` (l. 95). Las l. 98-105 (`"$DESTINO/" || { … }`) se reemplazan por `"$DESTINO/" || codigo=$?` y `revisar_rsync "$codigo"`. La purga de las l. 109-110 queda dentro de `if [ -z "$PARCIAL" ]; then … fi`, y al comentario de las l. 107-108 se le suma «Un snapshot parcial no cuenta como reemplazo de uno completo: con copia parcial no se purga nada.». El comentario de las l. 86-94 se conserva.
4. Final del script: después de `date -Iseconds > "$ALMACEN/estado/ultimo-$QUE"` (l. 118), agregar:
   ```bash
   if [ -n "$PARCIAL" ]; then
       printf '%s %s\n' "$(date -Iseconds)" "$PARCIAL" > "$ALMACEN/estado/parcial-$QUE"
       exit 23
   fi
   rm -f "$ALMACEN/estado/parcial-$QUE"
   ```

En `verificar-respaldo-local.sh`, dentro del `for que in bd media` de la frescura, después del `fi` de la l. 47 y antes del `done`:
```bash
    if [ -f "$ALMACEN/estado/parcial-$que" ]; then
        malo "$que: la última copia quedó INCOMPLETA ($(cat "$ALMACEN/estado/parcial-$que")). Lo que no se pudo leer no está en el notebook."
    fi
```

Tests, al final de `deploy/respaldos/tests/notebook.bats`. Reusan el `setup()` (`$TMP/almacen/{bd,media,estado}`, `RESPALDO_CONF`) y las funciones `isla_sana`/`todo_al_dia` del archivo. El `rsync` falso no abre red ni SSH. `PERMITIR_SIN_CIFRADO="si"` deja pasar la guarda LUKS de las l. 13-20, como en el test existente «el pull se niega a escribir…».
```bash
# rsync falso con el código pedido; conf del pull con RETENER_MEDIA_SNAPSHOTS=1
# para que la purga, si corriera, borrara el snapshot viejo.
pull_falso() {
  mkdir -p "$TMP/bin" "$TMP/run"
  printf '#!/usr/bin/env bash\nexit %s\n' "$1" > "$TMP/bin/rsync"
  chmod +x "$TMP/bin/rsync"
  cat > "$TMP/conf" <<EOF
ALMACEN="$TMP/almacen"
VPS_HOST="ejemplo"
VPS_USUARIO="nadie"
LLAVE="$TMP/llave"
RETENER_BD_DIAS=365
RETENER_MEDIA_SNAPSHOTS=1
PERMITIR_SIN_CIFRADO="si"
EOF
}

correr_pull() {
  PATH="$TMP/bin:$PATH" RESPALDO_PULL_RUN="$TMP/run" \
    run bash "${DIR_RESPALDOS}/notebook/respaldo-pull.sh" "$1"
}

@test "el pull toma su cerrojo en RESPALDO_PULL_RUN" {
  pull_falso 0
  correr_pull bd
  [ "$status" -eq 0 ]
  [ -f "$TMP/run/respaldo-pull-bd.lock" ]
  [ -f "$TMP/run/respaldo-pull-bd.pid" ]
}

@test "un pull de bd con rsync 23 deja la marca, la constancia de copia parcial y sale con 23" {
  pull_falso 23
  correr_pull bd
  [ -f "$TMP/almacen/estado/ultimo-bd" ]
  [ -f "$TMP/almacen/estado/parcial-bd" ]
  grep -qF 'rsync 23' "$TMP/almacen/estado/parcial-bd"
  [ "$status" -eq 23 ]
  [[ "$output" == *"rsync termino con codigo 23"* ]]
}

@test "un pull de media con rsync 23 deja la marca y no purga snapshots completos" {
  pull_falso 23
  mkdir -p "$TMP/almacen/media/2026-01-01"
  correr_pull media
  [ -f "$TMP/almacen/estado/ultimo-media" ]
  grep -qF 'rsync 23' "$TMP/almacen/estado/parcial-media"
  [ -d "$TMP/almacen/media/2026-01-01" ]
  [ "$status" -eq 23 ]
}

@test "un pull completo borra la constancia de copia parcial" {
  pull_falso 0
  echo "2026-12-01T05:00:00-03:00 rsync 23: no pudo leer algo" > "$TMP/almacen/estado/parcial-bd"
  correr_pull bd
  [ "$status" -eq 0 ]
  [ -f "$TMP/almacen/estado/ultimo-bd" ]
  [ ! -e "$TMP/almacen/estado/parcial-bd" ]
}

@test "un pull de bd con rsync 24 se tolera: marca, sin constancia parcial, sale 0" {
  pull_falso 24
  correr_pull bd
  [ "$status" -eq 0 ]
  [ -f "$TMP/almacen/estado/ultimo-bd" ]
  [ ! -e "$TMP/almacen/estado/parcial-bd" ]
  [[ "$output" == *"rsync termino con codigo 24"* ]]
}

@test "un pull de media con rsync 24 se tolera y la purga sigue corriendo" {
  pull_falso 24
  # dos viejos: con RETENER_MEDIA_SNAPSHOTS=1 el más antiguo se purga aunque el
  # rsync falso no cree el directorio del día.
  mkdir -p "$TMP/almacen/media/2026-01-01" "$TMP/almacen/media/2026-01-02"
  correr_pull media
  [ "$status" -eq 0 ]
  [ -f "$TMP/almacen/estado/ultimo-media" ]
  [ ! -e "$TMP/almacen/estado/parcial-media" ]
  [ ! -d "$TMP/almacen/media/2026-01-01" ]
}

# Guardián, no rojo: con 5a hecho ya pasa. Fija que un error real no se
# disfraza de copia parcial.
@test "un rsync con otro código de error sale sin marca" {
  pull_falso 12
  correr_pull bd
  [ "$status" -eq 12 ]
  [ ! -e "$TMP/almacen/estado/ultimo-bd" ]
  [ ! -e "$TMP/almacen/estado/parcial-bd" ]
}

@test "el verificador avisa si la última copia quedó incompleta" {
  isla_sana app-web
  todo_al_dia
  echo "2026-12-07T05:00:00-03:00 rsync 23: no pudo leer algo en el VPS (revisa getfacl)" > "$TMP/almacen/estado/parcial-bd"
  run bash "$VERIF"
  [ "$status" -gt 0 ]
  [[ "$output" == *"bd: la última copia quedó INCOMPLETA"* ]]
}
```
Contraste del arquitecto (7-dic, sobre una copia de los dos scripts fuera del repo, ya borrada; bats 1.13.0):
- Sin 5a ni 5b, los 8 tests fallan: el `exec 9>"/run/…"` da permiso denegado. No es el rojo de la tarea, y por eso 5a va primero.
- Con solo 5a:
  - pasan «cerrojo» y «otro código»;
  - «bd con 23» falla en `[ -f …/ultimo-bd ]` y «media con 23» en `[ -f …/ultimo-media ]`: la marca no se escribe, que es la razón correcta;
  - «pull completo» falla en `[ ! -e …/parcial-bd ]`;
  - «bd con 24» falla en `[ "$status" -eq 0 ]` (el `set -e` mata el script en el `rsync`) y «media con 24» en `[ -f …/ultimo-media ]` (hoy el 24 se tolera pero no queda marca, porque 5a no la escribe);
  - «verificador» falla en `[ "$status" -gt 0 ]`.
- Con 5b pasan los 8, y `shellcheck --shell=bash --severity=warning` de los dos scripts da rc=0.
- La aserción `[ -d …/2026-01-01 ]` discrimina: con `RETENER_MEDIA_SNAPSHOTS=1` y la purga sin el `if`, `head -n -1` borra ese snapshot.
- Siguen pasando los tests de grep existentes sobre el pull: `rsync termino con codigo`, `rsync -aH`, `flock -n 9` y los filtros anclados.

Verificación:
- `bash $S/verificar.sh notebook-todas-las-islas 5 --rojo 'bats deploy/respaldos/tests/notebook.bats'` con 5a hecho y antes de 5b (fallan 6: «bd con 23», «media con 23», «pull completo», «verificador», «bd con 24» y «media con 24», como dice el contraste; pasan «cerrojo» y «otro código»).
- `bash $S/verificar.sh notebook-todas-las-islas 5 'bats deploy/respaldos/tests/'` después de 5b.
- `bash $S/verificar.sh notebook-todas-las-islas 5 'shellcheck --shell=bash --severity=warning deploy/respaldos/notebook/respaldo-pull.sh deploy/respaldos/notebook/verificar-respaldo-local.sh'` después de 5b.

5a y 5b van en un solo commit de la Tarea 5. El `--rojo` se toma con 5a ya hecho: así el rojo es el de la marca, no el de `/run`.

## Verificación final
- `bash $S/verificar.sh notebook-todas-las-islas final 'command -v bats shellcheck'`
- `bash $S/verificar.sh notebook-todas-las-islas final 'bats deploy/respaldos/tests/'`
- `bash $S/verificar.sh notebook-todas-las-islas final 'shellcheck --shell=bash --severity=warning deploy/respaldos/*.sh deploy/respaldos/notebook/*.sh'` (mismo alcance que `make respaldos-lint`, incluye `lib-respaldo.sh`).
- `bash $S/verificar.sh notebook-todas-las-islas final 'red-team-fuzzer .'`
- `bash $S/verificar.sh notebook-todas-las-islas final 'universal-pattern-detector --with-semgrep .'`

## Fuera de alcance
- Instalar en el VPS (`instalar.sh`, que desde la Tarea 1b también deja `respaldo-assets.sh` y su timer; luego `preparar-origen-en-vps.sh`) y correr `/usr/local/sbin/respaldo-assets.sh`: lo hace el coordinador tras el merge. Antes de correrlo, comprobar con `grep -c '^snapshot ' /usr/local/sbin/respaldo-assets.sh` que el VPS tiene la versión de 10 islas.
- Riesgo residual declarado (carrera en el home): el home de cada isla es de la isla, así que entre el `find` y el `setfacl` puede cambiar una entrada del home, o el propio `respaldos/`, por un enlace simbólico. Con un hijo del home solo consigue que root ponga `---` (niega, no concede: a lo sumo deja sin copia a otra isla, y el verificador del notebook lo detecta). Con `respaldos/` podría hacer que root dé `r-x` a un directorio ajeno bajo `/srv`. `setfacl` no tiene una forma sin enlaces que cierre esto desde shell; cerrarlo del todo exige que el home no sea de la isla o un helper con `O_NOFOLLOW`. Requiere a la vez el usuario de la isla comprometido y la llave del notebook. **Decisión pendiente de César** si se acepta.
- **Quitar tras instalar** el drop-in temporal `respaldo-graneros.service.d/10-lectura-notebook-temporal.conf` del VPS. El respaldo nocturno ya da `r--` a cada `.age` (`dar_lectura_notebook`) y repite la lectura mínima. Antes de quitarlo, comprobar una corrida nocturna con el script nuevo y un pull `bd` con `rc=0`.
- Quitar las membresías de grupo viejas de `respaldo-notebook`. Antes, el coordinador corre `preparar-origen` nuevo y simula el pull `bd` como un usuario sin grupos de isla (`sudo -u respaldo-notebook sg respaldo-notebook -c 'rsync --dry-run …'` con los filtros reales). Exige código 0.
- Los assets siguen con acceso por el GRUPO propio `respaldo-notebook`, a propósito (Diagnóstico 14): `/srv/respaldos-assets` con `chgrp`/`chmod 750` (`preparar-origen-en-vps.sh:117-122`) y los snapshots con `setfacl -R -m g:…:rX` (`respaldo-assets.sh:83-86`). Ese grupo no es el de ninguna isla y no abre ningún home, así que no tiene la fuga que este plan cierra. Su riesgo es distinto y queda declarado, sin cambio ahora: `respaldo-assets.sh:83` da la ACL solo si existe el grupo. Si alguien recrea el usuario sin grupo propio, los snapshots dejan de ser legibles. Desde la Tarea 5 eso ya no pasa en silencio: el pull de `media` termina en 23 y el verificador dice «INCOMPLETA».
- Riesgo declarado: la pasada nocturna solo recorre `/srv/*/respaldos`. Los `/home/*/respaldos` (hoy app-analitica) se leen por el bind mount de solo lectura y no exponen su home; sus `.age` nuevos reciben `r--` por `dar_lectura_notebook`.
- Borrar el código de R2 (`subir_a_r2`, `configurar-r2.sh`, ramas R2 de `restaurar-graneros.sh`): queda inactivo sin `/root/.r2-graneros.env`. Quitarlo es otra decisión.
- Instalar en el notebook los `respaldo-pull.sh` y `verificar-respaldo-local.sh` de la Tarea 5 (el `for s in …` de `instalar-notebook.sh:179` los copia a `/usr/local/sbin`). Lo hace el coordinador tras el merge, igual que lo del VPS. No hace falta tocar las unidades systemd: `RESPALDO_PULL_RUN` no se define y el cerrojo sigue en `/run`.
- Push, PR y merge: el coordinador.

## Reglas para el constructor
- `$S` es el directorio de scripts de la skill, fuera del repo: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` (existe en esta máquina y trae `verificar.sh`). No está en el worktree a propósito; el constructor lo exporta antes de correr los comandos de «Verificación».
- Paso 0 antes de todo. Sin Docker (este plan no trae `## Docker permitido`), sin red, sin ssh al VPS. No leer `.env`. No editar `verificacion.txt` a mano, ni este plan, ni la skill.
- Una tarea por vez y en orden: la Tarea 3 usa las funciones de la Tarea 2. En la Tarea 5, el paso 5a va antes de tomar el `--rojo`.
- Commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español y sin atribución a IA. Sin push.
- No relajar ni borrar otras aserciones. Los únicos tests que se reemplazan son los dos nombrados («cubre las cinco islas» y «deja atravesable el home»).
- Los tests no deben tocar `/srv`, `/home`, `/run` ni ACL reales: todo `setfacl`, `id` y `rsync` de los tests es falso y está en `$TMP/bin`, y el cerrojo del pull va a `$TMP/run`.

## Respuesta a la crítica ronda 3
Las seis objeciones se verificaron contra el worktree (origin/develop bd5f2b1) y se aceptan:
1. SC2034: confirmado con `shellcheck 0.11.0` sobre un caso mínimo (asignación sin uso tras `source` → SC2034, rc=1; con `export` desaparece). Tarea 3a usa `export LECTOR_NOTEBOOK`, y la Tarea 3 corre `shellcheck` sobre `preparar-origen-en-vps.sh` y `respaldo-graneros.sh`.
2. `fatal` en el bucle: confirmado (`preparar-origen-en-vps.sh:30` `set -euo pipefail`; secciones 4-5 en l. 108-216, `authorized_keys` en l. 195-216; el código actual hace `aviso` + `continue` en l. 93). Tarea 3a pasa a `aviso`/`continue` con `FALLOS_ACL` (inicializado por `set -u`) y aviso final antes de `cat <<RESUMEN` (l. 227).
3. `instalar.sh` no lleva `respaldo-assets.sh` (l. 19-20, 26-31, 34-39): confirmado. Nueva Tarea 1b con su test.
4. TOCTOU con enlaces: confirmado (`respaldo-graneros.sh:61` `chown "$isla:$isla" "$dir"`). Se toma la opción (a), la más segura: `respaldos/` pasa a `root:<isla>` 750, con test. El riesgo residual en el home queda declarado en «Fuera de alcance».
5. Guardián de documentos incompleto: confirmado (`docs/RESPALDOS.md:12-21`, `:231-237`, `:149-154`, `:336`, `:42`). Tarea 4 suma el test de tablas y de R2. Se acepta también la nota aparte: los «domingo» de `docs/RESPALDOS.md:226,256`, `notebook/README.md:184`, `instalar-notebook.sh:194` y `respaldo-assets.sh:14` contradicen los timers diarios; van a la Tarea 4 con su guardián.
6. Escáneres fuera de `verificar.sh`: corregido en la Verificación final.

Ninguna objeción se rechazó.

**Decisiones pendientes de César** (el plan deja la opción más segura; el constructor la implementa tal cual):
- [DECIDIDO 7-dic: opción (a)] `respaldos/` de `root:<isla>` en vez de `<isla>:<isla>` (Tarea 3b, punto 0). Efecto: la isla ya no puede borrar ni renombrar sus propios volcados (también la protege de un ransomware dentro de la isla), solo leerlos. Si algún proceso de una isla escribe hoy en su `respaldos/`, dejará de poder hacerlo; en el repo no hay ninguno (solo `respaldo-graneros.sh`, como root). Alternativa (b): no cambiar el dueño y aceptar el vector por escrito.
- Aceptar el riesgo residual de la carrera en el home (Fuera de alcance) o encargar un helper con `O_NOFOLLOW` en otro plan.

## Respuesta a la crítica ronda 4
Contrastadas con el worktree (bd5f2b1):
1. **[FONDO] Nombres de `app-accesos` y `app-dispositivos`: falso positivo en el texto, aceptada en el test.** `islas.conf:14-15` da `registro-accesos` y `dispositivos` en la columna 3, y `respaldo-graneros.sh:77` escribe `${nombre}-${FECHA}.sql.gz.age`. El plan ya decía `registro-accesos-<fecha>.sql.gz.age` y `dispositivos-<fecha>.sql.gz.age` (Tarea 4, punto 1); no decía `…-graneros-<fecha>`. Sí es correcto que el guardián solo miraba la columna 1: se agrega «la tabla de bases de RESPALDOS.md trae cada isla de islas.conf con su nombre de respaldo», que contrasta cada fila con la columna 3 y el motor de `islas.conf` (13 islas, con guardia contra bucle vacío), y el par isla/volumen de la tabla de assets.
2. **[FONDO] `docs/RESPALDOS.md:37` desactualizado: aceptada.** La l. 37 dice «Propietario el usuario de la isla» y la Tarea 3b punto 0 cambia `respaldo-graneros.sh:61` a `root:$isla`. Tarea 4 punto 1 reescribe la l. 37, con test. Queda atada a la decisión pendiente de la Tarea 3b.
3. **[FORMA] `preparar-origen-en-vps.sh:222`: aceptada.** Con `sin-padre` (Tarea 2) el notebook no recibe ACL en `/home/<isla>` y sale de los grupos de isla, así que `/home/*/respaldos/*.age` no se expande para él. El bind mount de l. 141-164 deja esas copias en `/srv/respaldos-externos/<isla>/`, que no calza con `/srv/*/respaldos/*.age`. Se reemplaza solo el glob de `/home` (las islas bajo `/srv` siguen cubiertas por el otro glob). Tarea 3a punto 4b, con test.
4. **[FORMA] l. 62 → l. 63: aceptada.** `respaldo-graneros.sh:62` es `fi` y `chmod 750 "$dir"` está en la l. 63.
5. **[FORMA] `instalar-notebook.sh:226`: aceptada.** Tarea 4 punto 5 agrega `bash deploy/respaldos/instalar.sh` antes del `scp`; un test exige ese orden en el README y en `instalar-notebook.sh`.

Ninguna objeción se rechazó entera. Sin decisiones nuevas para César; siguen las dos de la ronda 3.

## Respuesta a la auditoría MiniMax (ronda 6)
Informe: `~/Dev/reports/auditoria-minimax-planes-muni-7dic.md`, sección 2. Cada objeción se contrastó con el worktree (`bd5f2b1`, sin cambios locales en el código).
1. **[FONDO] Marca de «último pull» y rsync 23: aceptada.** Comprobado en el código:
   - `respaldo-pull.sh:118` escribe la marca solo al final;
   - en `bd`, `set -euo pipefail` (l. 5) mata el script en el `rsync` de las l. 55-64;
   - en `media`, `[ "$codigo" -ne 24 ] && exit "$codigo"` (l. 104) sale con 23 sin marca;
   - `verificar-respaldo-local.sh:42-43` dice entonces «nunca corrió».

   Las líneas que cita MiniMax son correctas. Se acepta además su argumento: el cambio de grupo a ACL de usuario es justo lo que puede dar un 23. El rojo por la razón correcta encontró un obstáculo que el informe no vio: el cerrojo fijo en `/run` (l. 28, 33) impide correr el pull en un test sin root. Se resuelve con la Tarea 5, que tiene dos pasos:
   - 5a: el cerrojo pasa a `RESPALDO_PULL_RUN`, con `/run` por defecto;
   - 5b: con 23, marca + `estado/parcial-$QUE` + salida 23 al final + sin purga; con 24, marca y se tolera; con otro código, sale sin marca. El verificador reporta «INCOMPLETA».

   Son 6 tests de comportamiento, contrastados en una copia: rojo con 5a por la marca ausente y verde con 5b (la ronda 6 de Copilot 2 suma 2 tests de rsync 24; ver su sección). La línea de «Fuera de alcance» que decía «Cambios en el notebook: no hacen falta» se reemplaza por la instalación en el notebook.
2. **[FONDO] Decisión pendiente implementada igual: aceptada.** Es real la contradicción entre «Decisión pendiente de César» (Tarea 3b punto 0) y «el constructor la implementa tal cual» (ronda 3). No se saca del alcance: hacerlo dejaría abierto el TOCTOU del Diagnóstico 12, en zona sensible. Se pone un **punto de corte antes de sellar** (Tarea 3b punto 0):
   - con la opción (a), se sella tal cual;
   - con la (b), una ronda 7 saca este punto 0, sus dos tests y la mitad «`root:<isla>`» de la l. 37 de `RESPALDOS.md` antes de sellar, y declara el vector aceptado.

   El constructor ya no recibe nada condicional. Lo dicho en la ronda 3 («el constructor la implementa tal cual») queda reemplazado por esto.
3. **[MEDIA] Idempotencia sin test: aceptada, con su límite dicho.** Hay un test nuevo en la Tarea 2: dos pasadas sobre el mismo árbol hacen exactamente las mismas llamadas, todas `-m u:respaldo-notebook:`. Con un `setfacl` falso no se prueba la semántica del kernel (que `-m` reemplaza la entrada y no la acumula, por diseño de `setfacl`). Sí se prueba que el código no depende del estado previo y que nunca usa `--set`, `-b` ni `-k`.
4. **[MEDIA] Assets por grupo sin documentar: aceptada.** Comprobado en `preparar-origen-en-vps.sh:117-122` y `respaldo-assets.sh:83-86`. Se suman el Diagnóstico 14 y el párrafo de «Fuera de alcance»: es el grupo propio `respaldo-notebook`, no el de una isla, a propósito y con otro riesgo.
5. **[MEDIA] El test no nombra `actions-runner/`, `secretos*` ni `.env`: aceptada.** `home_falso` gana `actions-runner/`, `secretos-graneros/` y `.env`, y los tres entran a la lista exacta de `---` esperados.

Punto (a) del encargo de la ronda 6 (prueba en seco con `age -d` y una identidad de `age-keygen` de prueba): **no aplica a este plan.** El plan no genera volcados ni migra datos: solo cambia permisos y el pull copia los `.age` byte a byte (`rsync -a`), sin abrirlos. Un `age -d` en sus tests solo probaría `age`, no el código del plan. Además, el notebook no debe tener nada con qué descifrar: el test existente «el notebook nunca pide la clave privada age» (`tests/notebook.bats:127-134`) lo prohíbe en el pull y en el verificador. Lo que este plan sí exige es la integridad que se puede comprobar sin la clave: cabecera age y tamaño (verificador existente) y, desde la Tarea 5, que la copia no quedó parcial. El ciclo de descifrado se prueba donde hay volcado, en el plan `volcado-previo-cifrado`.

**Pendiente de César, antes de sellar:**
- (1) **DECIDIDO por César (7-dic, vía Cerebro): opción (a).** `respaldos/` pasa a `root:<isla>` 750 tal como está en la Tarea 3b, punto 0. Sin ronda 7. Ya no bloquea el sellado;
- (2) aceptar el riesgo residual de la carrera en el home o encargar un helper con `O_NOFOLLOW`: no bloquea, porque ningún código del plan depende de eso.

## Respuesta a la crítica Copilot 2 ronda 6
Contrastada con el worktree (`bd5f2b1`). Cuatro aceptadas (dos de ellas en parte) y dos rechazadas. La decisión de César del 7-dic (opción (a), `respaldos/` de `root:<isla>` 750) no se reabre y ninguna objeción la cuestiona; la 3 solo endurece cómo se aplica.
1. **[FONDO] Nombres `-graneros` en la Tarea 4: rechazada (falso positivo, ya respondida en la ronda 4, punto 1).** Las filas de `docs/RESPALDOS.md` tienen la columna «Sistema» (`docs/RESPALDOS.md:12`, p. ej. `web-graneros`), que es un nombre de sistema y no el nombre de respaldo. El nombre de respaldo va en la columna «Nombre del respaldo» y ahí el plan ya escribe `registro-accesos-<fecha>…`, `dispositivos-<fecha>…`, `rrhh-<fecha>…` e `inventario-<fecha>…`, que coinciden con la columna 3 de `islas.conf:14-15`. Para `app-ferias` el nombre de respaldo SÍ lleva `-graneros` (`islas.conf:12`: `ferias-api-graneros`). El test contrasta la columna del nombre con `islas.conf`, no la de sistema, y exige 13 islas. No hay cambio.
2. **[FONDO] rsync 24 no cumple la regla de «copia parcial»: aceptada.** Tenía razón: `revisar_rsync` solo pone `PARCIAL` con 23 y el texto decía que 23 y 24 eran parciales y no purgaban. Se corrige el plan, no el código: el 24 (un archivo desapareció en el origen mientras se copiaba) no es copia parcial; se tolera como ya hacía `media` (`respaldo-pull.sh:102-104`), con marca, sin `parcial-$QUE`, salida 0 y purga normal. En `bd` un 24 hoy mataba el script por `set -e` (l. 5, 55-64), y ahora se tolera. La regla, el comentario de `revisar_rsync` y el contraste quedan coherentes. Se suman 2 tests de rsync 24 (`bd` y `media`): 8 tests en la Tarea 5, 6 rojos con 5a hecho y 8 verdes con 5b.
3. **[FONDO] `chown … || true` deja `root:<isla>` sin garantía: aceptada.** Correcto: con `|| true` (`respaldo-graneros.sh:61`) un fallo dejaba el directorio de la isla y seguía al `chmod 750`. La Tarea 3b punto 0 pasa a fallar cerrado (`anotar_fallo` + `continue`, sin `|| true` ni `2>/dev/null`) y el test de «respaldos/ es de root» verifica eso en la misma línea y las dos siguientes. Es una prueba de texto: el `chown` real necesita root y los tests no lo tienen. El cambio respeta la decisión (a), solo la hace exigible.
4. **[FONDO] Los diez assets no prueban la copia y `app-accesos` no define `.`: rechazada.** (i) El test fija la lista declarativa, que es lo único que el plan cambia; probar la copia real exige docker y volúmenes, y el constructor no tiene Docker (Diagnóstico 10). `snapshot()` no se toca. (ii) `app-accesos` es una isla Laravel igual que las otras: su volumen monta `storage/` entero y los datos subidos viven en `storage/app` (`respaldo-assets.sh:30-34`, subdirectorio por defecto `app`). Que hoy no tenga `app/` significa que no hay nada subido; `snapshot()` lo omite con un log «sin datos» (l. 50) y en cuanto llegue el primer archivo el snapshot diario lo toma. Pasar `.` copiaría `storage/` entero (hoy solo cache y logs, excluidos) sin ganar un dato y rompería la simetría con las demás islas. El Diagnóstico 5 ya lo documenta.
5. **[FORMA] `$S` sin definir: aceptada (aclaración).** `$S` es la convención de la skill (`~/.claude/skills/minimax-con-arquitecto-claude/scripts`, existe y trae `verificar.sh`); está fuera del repo a propósito. Se define en «Reglas para el constructor». Sin cambio de tests.
6. **[FORMA] `respaldo-assets.service:2` dice «semanal»: aceptada.** Verificado: `Description=Snapshot semanal…` (`systemd/respaldo-assets.service:2`) y el timer es diario (`respaldo-assets.timer:8-12`). Tarea 4 punto 8b lo corrige, con un test nuevo.

PLAN_LISTO
