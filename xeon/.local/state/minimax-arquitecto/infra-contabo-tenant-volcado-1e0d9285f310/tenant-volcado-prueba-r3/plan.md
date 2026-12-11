# Plan tenant-volcado-prueba-r3: prueba de descifrado de los volcados de retiro, en streaming, solo en el VPS desechable de restauración

> **r3 (3-dic):** `tenant-volcado-prueba-r2` se bloqueó en la Tarea 3 (su bloqueo.md): el TÍTULO de la prueba 1 del test de aislamiento
> contenía los fragmentos prohibidos enteros y el test se detectaba a sí mismo. Única corrección: ese título (ya no
> nombra los fragmentos; el cuerpo, `fragmentos()` y `carril()` no cambian). La evidencia se arma desde cero en
> `tenant-volcado-prueba-r3`; la base es `911067d`, anterior al trabajo.
> - **Antes de empezar:** `test "$(git rev-parse HEAD)" = "$(git rev-parse b7a753f)"`. Si sale distinto (otra sesión
>   movió HEAD), escribe bloqueo.md con la salida de `git log --oneline -5` y PARA.
> - Tareas 1 y 2 (commits 2aef3c1 y 59801b0) y la Tarea 3 (b7a753f, con el título viejo) ya están implementadas. El
>   ayudante `tests/retiro-prueba-ayudante.bash` y todos los `.bats` quedan SIEMPRE en HEAD, salvo la línea 23 de `tests/retiro-prueba-aislamiento.bats` (el título de la prueba 1), que cambia en la Tarea 3. **Tareas 1 y 2: sin commit en r3.**
>   Las cabeceras de `tests/retiro-prueba-ayudante.bash` y `scripts/retiro-prueba.sh` dicen «plan tenant-volcado-prueba-r2»
>   y la de `tests/stubs/retiro-rclone` dice «tenant-volcado-prueba»: NO se editan para corregir ese texto (sería un
>   diff fuera de alcance). Comandos literales:
>   - Tarea 1, rojo: `mv scripts/retiro-prueba.sh scripts/retiro-prueba.sh.fuera && git checkout 911067d -- tests/stubs/retiro-rclone`,
>     el comando de rojo de la Tarea 1, y restaurar: `mv scripts/retiro-prueba.sh.fuera scripts/retiro-prueba.sh && git checkout HEAD -- tests/stubs/retiro-rclone`.
>     Luego el rojo `t1d` (script en HEAD, solo el stub en 911067d; ver la Tarea 1) y restaurar el stub.
>     Luego sus verdes (incluidos los de regresión del stub: `t1b` y `t1c`).
>   - Tarea 2, rojo: `git checkout 2aef3c1 -- scripts/retiro-prueba.sh` (la versión con solo `probar`), el comando de
>     rojo de la Tarea 2, y restaurar: `git checkout HEAD -- scripts/retiro-prueba.sh`. Luego sus verdes.
>   - Tarea 3: rojo con el README en HEAD y el título VIEJO: `git diff --quiet HEAD -- tests/retiro-prueba-aislamiento.bats`
>     (si falla, el archivo ya tiene ediciones: bloqueo.md y PARA) y el comando de rojo de la Tarea 3 (debe fallar solo la prueba 1).
>     Después, en este orden exacto:
>     1. Reemplaza SOLO la línea 23 de `tests/retiro-prueba-aislamiento.bats` por
>        `@test "aislamiento: ningún archivo del carril ni la sección del README referencia rutas ni servicios del Xeon" {`
>        (no reescribas el archivo desde el bloque del plan).
>     2. `git diff --stat -- tests/retiro-prueba-aislamiento.bats` debe decir `1 insertion(+), 1 deletion(-)` y
>        `git diff --name-only` debe listar solo `tests/retiro-prueba-aislamiento.bats`.
>     3. Verde `t3`.
>     4. Verde `t3b`.
>     5. Mutación del ayudante y rojo `t3c` (ver la Tarea 3).
>     6. `git checkout -- tests/retiro-prueba-ayudante.bash`.
>     7. Repite `git diff --name-only`: debe dar exactamente `tests/retiro-prueba-aislamiento.bats`.
>     8. Commit: `git commit --only -m "retiro: el título del test de aislamiento ya no contiene los fragmentos que busca" -- tests/retiro-prueba-aislamiento.bats`.
>     Es el único commit de la Tarea 3 en r3: el de la sección de la Tarea 3 ya está hecho en b7a753f y no se repite.
>   Nunca commitees el estado de una base.
> - Base de la revisión (respuesta a la crítica, 3-dic): el arquitecto sella con
>   `bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-tenant-volcado tenant-volcado-prueba-r3 911067d`,
>   que tras `sellar` escribe `911067d` en el `base.txt` del estado (práctica aceptada por el coordinador el 2-dic). Sin el
>   script, los mismos pasos a mano, justo después de `sellar` y antes de construir:
>   `STATE=$HOME/.local/state/minimax-arquitecto/infra-contabo-tenant-volcado-1e0d9285f310/tenant-volcado-prueba-r3`,
>   `git rev-parse 911067d > "$STATE/base.txt"` y `test "$(cat "$STATE/base.txt")" = "$(git rev-parse 911067d)"`.
>   Así `revisar` ve el diff completo del carril (Tareas 1–3), no solo el título. Criterio comprobable: `revisar` lista
>   `scripts/retiro-prueba.sh` entre los cambiados. El constructor no toca `base.txt`.
> - Al terminar cada tarea, `git status` limpio. Si un rojo no sale así, anótalo en reporte.md con la causa.
> - Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.


> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: `infra-contabo` (Hefesto, cuenta personal; nunca Graneros). Worktree:
`/home/cesar/ai-worktrees/infra-contabo-tenant-volcado`, rama `feature/tenant-volcado-retiro`. Resella `tenant-volcado-prueba`
(que el constructor dejó en `bloqueo.md`, 2-dic, porque el plan contradecía el anexo del coordinador): este plan reemplaza al
`plan.md` anterior y es coherente con las decisiones vigentes de César (anexo del coordinador, secciones «segunda» y
«APROBADA vía coordinador», más la regla del 2-dic 02:30). `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Pedido (coordinador, 1-dic, a partir de dev-6a): una prueba de descifrado de los volcados de retiro **fuera del nodo**, por
muestreo, que deje constancia de estado. Decisión de César: corre **solo** en el VPS desechable de restauración
(`make restauracion-vps`, flujo de `restauracion-app-viva`), una vez al mes y lanzada por él. Ni el Xeon ni el nodo de
producción de Contabo tienen nunca una identidad capaz de descifrar volcados; no hay identidad persistente de la prueba en
ninguna máquina. Este carril entrega **solo el script** y su documentación; **no** crea unidad, timer, usuario, rol ni tarea
en Contabo (la tarea que lo invoca desde `make restauracion-vps` es del carril `restauracion-app-viva`, Fuera de alcance).

## Diagnóstico

- El nodo no puede descifrar (la privada de cada tenant no está ahí): `tenant-retire-verify` solo compara tamaño y huella del
  manifiesto contra el estado del nodo. Falta comprobar, **después** de subido, que el objeto entero tiene la huella del
  manifiesto, que se descifra con una identidad autorizada, que el listado coincide y que dumps, datadirs y volúmenes están
  completos.
- Contenido real del volcado (lo que el script debe verificar): `roles/tenants_host/files/acciones/tenant-retire-dump:101-116`
  arma `tar … manifest.json dumps archivos/…` → zstd → age (solo `-r <pública del tenant>`), y el manifiesto
  `{version, client_id, proposito, creado_en, bundle_version, destinatario, cifrado:{archivo,sha256,bytes},
  listado:{archivo,sha256_claro,lineas}, contenido:{bases[{nombre,modo,bytes}], volumenes[{nombre,bytes,archivos}], entradas}}`
  (`roles/tenants_host/files/acciones.sh:520-547`: `bytes`/`archivos` son tamaño aparente de archivos regulares; las bases
  son `dump` → `dumps/wordpress.sql` | `dumps/odoo.dump`, `datadir` → `archivos/wpdb` | `archivos/odoodb`, o `ausente`;
  `volumenes` excluye `odoo-conf`, `lost+found`, `wpdb`, `odoodb`).
- Objetos en R2: bucket `hefesto-retiro`, clave `retiro/<id>/<AAAAMMDDTHHMMSSZ>/{volcado.tar.zst.age,listado.txt.age,manifiesto.json}`.
  El plan anterior escribía el prefijo de los tests como `hefesto-respaldos/retiro/…`: está mal; el bucket de la credencial
  de prueba (`tests/retiro-ayudante.bash:67`) y de `tests/acciones-retiro-volcado.bats:8` es `hefesto-retiro`.
- Llavero ya listo para esta decisión: `scripts/retiro-llavero.sh:50-71` cifra la privada de cada tenant para
  `tenants/llavero.destinatarios` **más** la línea única de `RETIRO_DESTINATARIOS_PRUEBA` (por omisión
  `<repo>/retiro.destinatarios-prueba`), la pública de `prueba-retiro`. `reenvolver` ya se niega en un nodo o en el VPS
  desechable (`scripts/retiro-llavero.sh:160`: existe `/etc/hefesto/nodo` o `/etc/hefesto/restauracion-desechable`). No se toca.
- Stub `tests/stubs/retiro-rclone:30-38`: `copyto` solo sube (copia el local al R2 falso). Falta la **descarga**
  (`copyto <remoto> <local>`); `cat` y `lsjson --dirs-only` ya existen.
- `README.md:1087` dice que la prueba corre «en el Xeon, por muestreo»; con la decisión vigente es falso y se corrige.
- Aviso de estado: `avisar-telegram "<texto>"` (solo estado, nunca ids, ubicaciones ni datos).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No.** Un script lineal de comprobaciones con un motivo de salida por comprobación; cada una es una
función con nombre. Un Chain of Responsibility formal no agrega nada en bash.

## Decisiones del arquitecto

1. **Dónde corre:** solo en el VPS desechable. Compuerta de host: el script sale **3** con `host_no_permitido` (una línea,
   sin tocar R2 ni age) salvo que exista el marcador `/etc/hefesto/restauracion-desechable` (lo escribe el aprovisionamiento
   del VPS de restauración) leído **como datos** (nunca `source`): exactamente una línea `entidad=hefesto` y exactamente una
   `desechable=1`, y ninguna otra línea `entidad=`/`desechable=`. `/etc/hefesto/nodo` (marca de un nodo de producción) nunca
   habilita nada. **Variables de prueba, documentadas como tales en la cabecera del script y en el README, que en
   producción nunca se definen:** `RETIRO_PRUEBA_MARCADOR` (ruta del marcador; por omisión el de arriba) y
   `RETIRO_PRUEBA_RUN` (por omisión `/run/retiro-prueba`). La compuerta es un seguro contra accidentes, no una defensa contra
   quien ya controla el entorno del proceso.
2. **Todo vive en `$RUN`** (`/run/retiro-prueba`, tmpfs 0700 que prepara el flujo, no el script): `$RUN/identidad` (la privada de
   `prueba-retiro`, entregada por stdin de ssh), `$RUN/r2.env` (token R2 de **solo lectura** del bucket `hefesto-retiro`,
   mismas claves `RETIRO_R2_*` y mismas reglas que `r2_retiro_cargar`: archivo regular propio, sin permisos de grupo/otros,
   endpoint `https://<32 hex>.r2.cloudflarestorage.com`; se lee como datos) y `$RUN/trabajo` (directorio de trabajo, 0700,
   creado por el script y **borrado entero al salir** con `trap`, pase lo que pase). El script no escribe en ningún otro
   lugar (ni `TMPDIR`, ni `HOME`, ni constancias en disco: la constancia es la salida estándar y el aviso). El script no
   borra `identidad` ni `r2.env`: los borra el flujo y mueren con el VPS.
3. **Streaming, nunca extraer a disco (H1).** `$RUN/trabajo` solo contiene `*.age` y `manifiesto.json`: se descargan
   `volcado.tar.zst.age`, `listado.txt.age` y `manifiesto.json` con `rclone copyto` (remoto `hefestoretiro` definido solo por
   `RCLONE_CONFIG_HEFESTORETIRO_*` en el entorno del proceso, como `r2_retiro`, con `< /dev/null`; ruta remota último
   argumento; binario `RETIRO_PRUEBA_RCLONE`, por omisión `rclone`). El contenido se mide con tuberías:
   - conteo y sumas: `printf '%s\n' "$priv" | age -d -i - volcado.tar.zst.age | zstd -dq | tar -tv --quoting-style=escape -f -`
     (una sola pasada; awk + jq agrupan: entradas, bytes y archivos regulares por `archivos/<volumen>`, tamaño de cada
     `dumps/*`, y si existe `archivos/odoodb/PG_VERSION`);
   - cabeceras: `… | tar -xO -f - dumps/wordpress.sql | head -c 32` (y `dumps/odoo.dump`); `-xO` escribe a la salida estándar,
     nunca a disco; la salida se limpia con `tr -d '\0'`. `wordpress.sql` empieza con `-- MariaDB dump` o `-- MySQL dump`;
     `odoo.dump` con `PGDMP`.
   Nunca `tar -x` sin `-O`, nunca `-C`, nunca `mktemp`, here-strings, here-docs ni `/tmp`.
4. **La privada del tenant nunca toca el disco ni el argv:** se abre `tenants/<id>.age.key.age` con
   `age -d -i "$RUN/identidad" <archivo>`, queda en una variable y se entrega a age por stdin (`printf '%s\n' "$priv" | age -d -i - …`).
   Todo `age -d` lleva `-i -` o `-i <ruta bajo $RUN/>`; jamás una clave en argv ni `-i /dev/fd/…`. El llavero está en
   `RETIRO_LLAVERO_DIR` (por omisión `<raíz>/tenants`, igual que `scripts/retiro-llavero.sh`).
5. **Identidad dedicada `prueba-retiro`, nunca la maestra.** Con la identidad presente se deriva su pública
   (`printf '%s\n' "$ident" | age-keygen -y`); si esa pública es una línea de `<llavero>/llavero.destinatarios` el script sale
   **3** con `identidad_maestra_no_permitida`. Sin `$RUN/identidad` la prueba se omite **sin fallar** (exit 0):
   `PRUEBA_OMITIDA motivo=sin_identidad` (y `MUESTRA_OMITIDA motivo=sin_identidad` en `muestra`, con aviso).
6. **Comprobaciones de `probar <id> <fecha>`**, en orden y con motivo propio (`PRUEBA_FALLA id=<id> motivo=<m>`, exit 1):
   `sin_llavero` (falta `llavero.destinatarios`) → `identidad_invalida` (archivo de identidad no regular, con permisos de
   grupo/otros o que `age-keygen -y` no entiende) → `sin_credencial` → `sin_clave_tenant` (falta `<id>.age.key.age`) →
   `descarga_fallida` (manifiesto) → `manifiesto_invalido` (no es el JSON del contrato con `client_id` = id) →
   descarga del volcado y del listado (`descarga_fallida`) → `tamano_distinto` (bytes ≠ `cifrado.bytes`) →
   `huella_distinta` (sha256 ≠ `cifrado.sha256`) → `clave_tenant_ilegible` (la identidad no abre la clave del tenant, o su
   pública derivada ≠ `destinatario` del manifiesto) → `listado_distinto` (sha256 del listado descifrado ≠
   `listado.sha256_claro`) → `descifrado_fallido` (la tubería `age | zstd | tar -tv` falla) → `entradas_distintas` (líneas de
   `tar -tv` ≠ `contenido.entradas`) → `base_ilegible` (por base: `ausente` con bytes 0; `dump` con el tamaño del manifiesto y
   cabecera válida; `datadir` con los bytes del manifiesto y, para odoo, `archivos/odoodb/PG_VERSION` presente) →
   `volumen_distinto` (los volúmenes del tar —subdirectorios de `archivos/` salvo `wpdb` y `odoodb`— son exactamente los del
   manifiesto, con sus bytes y archivos). Cargar los dumps en una base real queda fuera (decisión de César).
7. **Muestreo** `muestra [N]` (N por omisión 1, 1..10): lista `retiro/` (ids que cumplen `^[a-z][a-z0-9]{2,19}$`) y cada
   `retiro/<id>/` (fechas `^[0-9]{8}T[0-9]{6}Z$`), ordena `id/fecha` con `LC_ALL=C sort` y prueba **min(N, total)** volcados
   distintos: con `RETIRO_PRUEBA_SEMILLA=<n>` (entero) el índice de la k-ésima es `(n + k) mod total`; sin semilla, parte de
   `$RANDOM mod total` y sigue `+k mod total`. Cada volcado se prueba con `"$0" probar <id> <fecha>` (proceso propio, su
   propio `trap`). `lsjson` con salida 3 (prefijo inexistente) o lista vacía → `MUESTRA_SIN_VOLCADOS`, exit 0.
8. **Aviso** (solo `muestra`, al final): `"$AVISAR" "retiro-prueba: ok N/N"` si todo pasó (N probados; `ok 0/0` sin volcados) o
   `"$AVISAR" "retiro-prueba: falla <motivo>"` con el motivo de la primera falla (o `sin_identidad`,
   `identidad_maestra_no_permitida`, `sin_credencial`, `descarga_fallida`). Nunca ids, fechas, ubicaciones ni datos.
   `AVISAR=${RETIRO_PRUEBA_AVISAR:-avisar-telegram}`; si no existe como ejecutable, no avisa y no falla. Con `host_no_permitido`
   **no** se avisa.
9. **Sin unidades ni roles.** Prohibido en todo archivo del carril: `systemd --user`, `%h/`, `/home/cesar`,
   `~/.config/hefesto`, `carga-segura` (ver el test de aislamiento).

## Contrato de salida

- `probar <id> <fecha>` (id `^[a-z][a-z0-9]{2,19}$`, fecha `^[0-9]{8}T[0-9]{6}Z$`, exactamente 2 argumentos):
  0 `PRUEBA_OK id=<id> ubicacion=retiro/<id>/<fecha> entradas=<n>` · 0 `PRUEBA_OMITIDA motivo=sin_identidad` ·
  1 `PRUEBA_FALLA id=<id> motivo=<m>` · 2 uso · 3 `host_no_permitido` o `identidad_maestra_no_permitida` (una sola línea, sin más).
- `muestra [N]`: una línea `PRUEBA_*` por volcado y al final `MUESTRA probados=<n> fallas=<f>` (1 si `f > 0`); o
  `MUESTRA_SIN_VOLCADOS` (0); o `MUESTRA_OMITIDA motivo=sin_identidad` (0); o `MUESTRA_FALLA motivo=<m>` (1, p. ej.
  `sin_credencial` o `descarga_fallida` al listar); 2 uso; 3 igual que `probar`.
- La compuerta (3) se evalúa **antes** que los argumentos: en un host no permitido nada más corre.

## Regla para todo simulado que registre argv

`printf '%s\0' "$@"`, leída con `llamadas` (`tests/retiro-ayudante.bash`). Nunca `$*`. Los tests reutilizan los stubs
`tests/stubs/retiro-{rclone,docker,systemd-run,age}`; el único cambio a un stub existente es la rama `copyto` de
`retiro-rclone` (descarga), que no rompe la subida:

```bash
# tests/stubs/retiro-rclone, reemplaza el cuerpo de la rama copyto:
  copyto)
    if [[ ${args[-2]} == hefestoretiro:* ]]; then
      o=$(ruta "${args[-2]}")
      [[ -f $o ]] || exit 3
      cp "$o" "$ultimo"
    else
      d=$(ruta "$ultimo")
      mkdir -p "$(dirname "$d")"
      if [[ ${STUB_RCLONE_TRUNCAR:-0} == 1 ]]; then
        head -c "$(($(stat -c %s "${args[-2]}") / 2))" "${args[-2]}" > "$d"
      else
        cp "${args[-2]}" "$d"
      fi
    fi
    ;;
```

## Tarea 1: `scripts/retiro-prueba.sh probar`, ayudante de tests y descarga en el stub

Archivos: `scripts/retiro-prueba.sh` (nuevo, 0755, `#!/usr/bin/env bash`, `set -euo pipefail`, `umask 077`; en esta tarea solo
`probar`; cualquier otra orden sale 2), `tests/stubs/retiro-rclone` (el cambio de arriba), `tests/retiro-prueba-ayudante.bash`
(nuevo), `tests/retiro-prueba.bats` (nuevo). Variables: `RETIRO_PRUEBA_MARCADOR`, `RETIRO_PRUEBA_RUN` (solo pruebas),
`RETIRO_LLAVERO_DIR`, `RETIRO_PRUEBA_RCLONE`. Los tests no editan ningún test del carril `tenant-volcado-retiro`.

```bash
# tests/retiro-prueba-ayudante.bash
# shellcheck shell=bash
# Ayudante de los tests de la prueba de descifrado (plan tenant-volcado-prueba-r2). Se carga con `load ayudante`,
# `load retiro-ayudante` y `load retiro-prueba-ayudante`.

PREF="hefesto-retiro/retiro/acme/20261201T000000Z"

# preparar_prueba: volcado de retiro de acme hecho por la acción real, llavero con la identidad maestra y la de
# «prueba-retiro» (distintas) y un VPS desechable falso (marcador y /run/retiro-prueba dentro de $BATS_TEST_TMPDIR).
preparar_prueba() {
  local dump="$RAIZ/roles/tenants_host/files/acciones/tenant-retire-dump"
  preparar_retiro
  export RETIRO_LLAVERO_DIR="$BATS_TEST_TMPDIR/tenants"
  export RETIRO_DESTINATARIOS_PRUEBA="$BATS_TEST_TMPDIR/retiro.destinatarios-prueba"
  mkdir -p "$RETIRO_LLAVERO_DIR"
  age-keygen -o "$BATS_TEST_TMPDIR/maestra.key" 2> /dev/null
  age-keygen -y "$BATS_TEST_TMPDIR/maestra.key" > "$RETIRO_LLAVERO_DIR/llavero.destinatarios"
  age-keygen -o "$BATS_TEST_TMPDIR/prueba.key" 2> /dev/null
  age-keygen -y "$BATS_TEST_TMPDIR/prueba.key" > "$RETIRO_DESTINATARIOS_PRUEBA"
  "$RAIZ/scripts/retiro-llavero.sh" alta acme > /dev/null
  cp "$RETIRO_LLAVERO_DIR/acme.age.pub" "$HEFESTO_CONF/retiro-age/acme.pub"
  STUB_SYSTEMD_EJECUTAR=1 "$dump" acme > /dev/null || true
  STUB_SYSTEMD_EJECUTAR=1 "$dump" acme > /dev/null
  rm -rf "$STUB_DIR/rclone" "$STUB_DIR/age" "$STUB_DIR/systemd-run" "$STUB_DIR/docker"
  # VPS desechable falso.
  export RETIRO_PRUEBA_RUN="$BATS_TEST_TMPDIR/run-retiro-prueba"
  export RETIRO_PRUEBA_MARCADOR="$BATS_TEST_TMPDIR/etc/restauracion-desechable"
  mkdir -p "$RETIRO_PRUEBA_RUN" "$(dirname "$RETIRO_PRUEBA_MARCADOR")"
  chmod 0700 "$RETIRO_PRUEBA_RUN"
  printf 'entidad=hefesto\ndesechable=1\n' > "$RETIRO_PRUEBA_MARCADOR"
  cp "$BATS_TEST_TMPDIR/prueba.key" "$RETIRO_PRUEBA_RUN/identidad"
  cp "$HEFESTO_CONF/retiro-r2.env" "$RETIRO_PRUEBA_RUN/r2.env"
  chmod 0600 "$RETIRO_PRUEBA_RUN/identidad" "$RETIRO_PRUEBA_RUN/r2.env"
  export RETIRO_PRUEBA_RCLONE="$ACC_RCLONE"
  export RETIRO_PRUEBA_AVISAR="$B/avisar"
  cat > "$RETIRO_PRUEBA_AVISAR" << 'SH'
#!/usr/bin/env bash
mkdir -p "$STUB_DIR/avisar"
printf '%s\0' "$@" > "$STUB_DIR/avisar/$(date +%s%N).argv"
SH
  chmod +x "$RETIRO_PRUEBA_AVISAR"
}

# espiar_trabajo: envuelve tar y zstd (y rclone) para registrar su argv y lo que había en $RUN/trabajo en cada llamada
# ($STUB_DIR/trabajo.vista, un nombre por línea).
espiar_trabajo() {
  local h real
  for h in tar zstd; do
    real=$(PATH=/usr/bin:/bin command -v "$h")
    cat > "$B/$h" << SH
#!/usr/bin/env bash
mkdir -p "\$STUB_DIR/$h"
n=\$(find "\$STUB_DIR/$h" -name '*.argv' | wc -l)
printf '%s\0' "\$@" > "\$STUB_DIR/$h/\$(printf '%04d' "\$((n + 1))").argv"
find "\$RETIRO_PRUEBA_RUN/trabajo" -mindepth 1 -printf '%f\n' >> "\$STUB_DIR/trabajo.vista" 2> /dev/null
exec $real "\$@"
SH
    chmod +x "$B/$h"
  done
  cat > "$B/rclone-espia" << SH
#!/usr/bin/env bash
find "\$RETIRO_PRUEBA_RUN/trabajo" -mindepth 1 -printf '%f\n' >> "\$STUB_DIR/trabajo.vista" 2> /dev/null
exec "$ACC_RCLONE" "\$@"
SH
  chmod +x "$B/rclone-espia"
  export RETIRO_PRUEBA_RCLONE="$B/rclone-espia"
}

# rearmar_volcado <directorio> <filtro jq> [pública]: reemplaza en el R2 falso el volcado por el contenido del directorio
# (tar → zstd → age para la pública del tenant, o la dada) y deja en el manifiesto la huella, los bytes y las entradas
# nuevos, más lo que cambie el filtro jq.
rearmar_volcado() {
  local d=$1 filtro=$2 pub=${3:-} V="$STUB_R2/$PREF/volcado.tar.zst.age" M="$STUB_R2/$PREF/manifiesto.json" sha bytes n
  [[ -n $pub ]] || pub=$(< "$HEFESTO_CONF/retiro-age/acme.pub")
  (cd "$d" && tar -cf "$BATS_TEST_TMPDIR/rearmado.tar" -- *)
  n=$(tar -tf "$BATS_TEST_TMPDIR/rearmado.tar" | wc -l)
  zstd -q < "$BATS_TEST_TMPDIR/rearmado.tar" | "$AGE_REAL" -r "$pub" -o "$V"
  sha=$(sha256sum "$V" | cut -d' ' -f1)
  bytes=$(stat -c %s "$V")
  jq -c --arg sha "$sha" --argjson b "$bytes" --argjson n "$n" \
    '.cifrado.sha256 = $sha | .cifrado.bytes = $b | .contenido.entradas = $n' "$M" | jq -c "$filtro" > "$M.nuevo"
  mv "$M.nuevo" "$M"
}
```

```bash
#!/usr/bin/env bats
# tests/retiro-prueba.bats
bats_require_minimum_version 1.5.0
load ayudante
load retiro-ayudante
load retiro-prueba-ayudante

S="$RAIZ/scripts/retiro-prueba.sh"
FECHA=20261201T000000Z

setup() { preparar_prueba; }

@test "compuerta: sin marcador, con entidad=muni, desechable=0, claves repetidas o solo con la marca de un nodo → host_no_permitido (3) sin tocar R2" {
  rm "$RETIRO_PRUEBA_MARCADOR"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 3 ]
  [ "$output" = 'host_no_permitido' ]
  # Un nodo de producción (Contabo, Xeon) con su marca /etc/hefesto/nodo y entidad=hefesto no habilita nada.
  printf 'entidad=hefesto\n' > "$(dirname "$RETIRO_PRUEBA_MARCADOR")/nodo"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 3 ]
  [ "$output" = 'host_no_permitido' ]
  for c in 'entidad=muni\ndesechable=1\n' 'entidad=hefesto\ndesechable=0\n' 'desechable=1\n' 'entidad=hefesto\n' '' \
    'entidad=hefesto\ndesechable=10\n' 'entidad=hefesto\nentidad=muni\ndesechable=1\n' 'entidad=hefesto\ndesechable=1\ndesechable=0\n'; do
    printf '%b' "$c" > "$RETIRO_PRUEBA_MARCADOR"
    run "$S" probar acme "$FECHA"
    [ "$status" -eq 3 ] || { echo "aceptó [$c]"; return 1; }
    [ "$output" = 'host_no_permitido' ]
  done
  # La compuerta va antes que los argumentos: ni siquiera un uso inválido llega al 2.
  run "$S" probar
  [ "$status" -eq 3 ]
  [ ! -d "$STUB_DIR/rclone" ] && [ ! -d "$STUB_DIR/age" ]
  printf 'entidad=hefesto\ndesechable=1\n' > "$RETIRO_PRUEBA_MARCADOR"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "prueba: huella, descifrado con prueba-retiro, listado, entradas, bases y volúmenes en streaming → ok, sin extraer nada a disco" {
  espiar_trabajo
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  n=$(jq .contenido.entradas "$STUB_R2/$PREF/manifiesto.json")
  [ "$output" = "PRUEBA_OK id=acme ubicacion=retiro/acme/$FECHA entradas=$n" ]
  # En cada llamada a rclone, zstd y tar el directorio de trabajo solo tenía *.age y manifiesto.json.
  [ -s "$STUB_DIR/trabajo.vista" ]
  run ! grep -vE '^(.*\.age|manifiesto\.json)$' "$STUB_DIR/trabajo.vista"
  # tar solo lista (-tv) o extrae a la salida estándar (-xO); nunca -C ni extracción a disco.
  run llamadas tar
  [ "${#lines[@]}" -ge 1 ]
  for l in "${lines[@]}"; do
    jq -e '(index("-tv") != null or index("-xO") != null) and index("-C") == null and index("--directory") == null
      and index("-x") == null and index("-xf") == null' <<<"$l"
  done
  # Toda llamada a age -d lleva -i - (stdin) o -i <ruta bajo /run/retiro-prueba>; la privada jamás en argv.
  run llamadas age
  [ "${#lines[@]}" -ge 3 ]
  for l in "${lines[@]}"; do
    jq -e --arg run "$RETIRO_PRUEBA_RUN/" '
      index("-d") != null and index("-i") != null and (.[index("-i") + 1] | (. == "-" or startswith($run)))
      and all(.[]; startswith("AGE-SECRET-KEY-") | not)' <<<"$l"
  done
  # Al salir se borra el directorio de trabajo; los datos del tenant no quedaron en claro en ningún lado.
  [ ! -e "$RETIRO_PRUEBA_RUN/trabajo" ]
  run ! grep -rqaE 'ibdata crudo|<\?php|filestore|PG_VERSION crudo' "$RETIRO_PRUEBA_RUN" "$STUB_DIR"
  run ! grep -rqa 'AGE-SECRET-KEY-' "$STUB_DIR"
  [[ $output != *AGE-SECRET-KEY-* ]]
}

@test "prueba: con las bases corriendo (dumps) comprueba tamaños y cabeceras de wordpress.sql y odoo.dump con tar -xO" {
  rm -rf "$STUB_R2/hefesto-retiro/retiro/acme" "$ACC_RETIRO/acme"
  STUB_WP_DB=c0ffee0000a1 STUB_ODOO_DB=c0ffee0000b2 STUB_SYSTEMD_EJECUTAR=1 "$RAIZ/roles/tenants_host/files/acciones/tenant-retire-dump" acme > /dev/null || true
  STUB_WP_DB=c0ffee0000a1 STUB_ODOO_DB=c0ffee0000b2 STUB_SYSTEMD_EJECUTAR=1 "$RAIZ/roles/tenants_host/files/acciones/tenant-retire-dump" acme > /dev/null
  rm -rf "$STUB_DIR/rclone" "$STUB_DIR/age"
  jq -e '.contenido.bases | map(.modo) == ["dump", "dump"]' "$STUB_R2/$PREF/manifiesto.json"
  espiar_trabajo
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ $output == PRUEBA_OK* ]]
  run llamadas tar
  printf '%s\n' "${lines[@]}" | jq -e -s '
    any(.[]; index("-xO") != null and index("dumps/wordpress.sql") != null)
    and any(.[]; index("-xO") != null and index("dumps/odoo.dump") != null)'
  run llamadas age
  [ "${#lines[@]}" -ge 5 ]
}

@test "prueba: un volcado alterado en R2 → huella_distinta; truncado → tamano_distinto; sin dejar nada en el trabajo" {
  V="$STUB_R2/$PREF/volcado.tar.zst.age"
  cp "$V" "$BATS_TEST_TMPDIR/v.bueno"
  printf 'X' | dd of="$V" bs=1 seek=100 conv=notrunc 2> /dev/null
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=huella_distinta' ]
  cp "$BATS_TEST_TMPDIR/v.bueno" "$V"
  truncate -s 100 "$V"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=tamano_distinto' ]
  [ ! -e "$RETIRO_PRUEBA_RUN/trabajo" ]
}

@test "prueba: un manifiesto que promete más (o distinto) de lo que hay → su motivo" {
  M="$STUB_R2/$PREF/manifiesto.json"
  cp "$M" "$BATS_TEST_TMPDIR/m.bueno"
  jq -c '.contenido.entradas += 1' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=entradas_distintas' ]
  jq -c '.contenido.volumenes[0].bytes += 1' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=volumen_distinto' ]
  jq -c '.contenido.volumenes[0].archivos += 1' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=volumen_distinto' ]
  jq -c '.contenido.volumenes += [{nombre: "fantasma", bytes: 1, archivos: 1}]' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=volumen_distinto' ]
  jq -c '.contenido.bases[0].bytes += 1' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=base_ilegible' ]
  jq -c '.listado.sha256_claro = "0000000000000000000000000000000000000000000000000000000000000000"' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=listado_distinto' ]
  jq -c '.destinatario = "age1qqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqqq0000"' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=clave_tenant_ilegible' ]
  jq -c '.client_id = "beta"' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=manifiesto_invalido' ]
  printf 'no es json' > "$M"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=manifiesto_invalido' ]
}

@test "prueba: volcados armados a medida → cabecera inválida, odoodb sin PG_VERSION o cifrado para otra clave" {
  X="$BATS_TEST_TMPDIR/armado"
  # a) wordpress.sql sin cabecera de MariaDB/MySQL (tamaños coherentes: solo falla la cabecera).
  mkdir -p "$X/dumps"
  printf 'esto no es un dump' > "$X/dumps/wordpress.sql"
  printf 'PGDMP dump de odoo\n' > "$X/dumps/odoo.dump"
  rearmar_volcado "$X" '.contenido.bases = [{nombre: "wordpress", modo: "dump", bytes: 18}, {nombre: "odoo", modo: "dump", bytes: 19}] | .contenido.volumenes = []'
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=base_ilegible' ]
  # b) el mismo volcado con cabeceras buenas pasa.
  printf -- '-- MariaDB dump de wp' > "$X/dumps/wordpress.sql"
  rearmar_volcado "$X" '.contenido.bases = [{nombre: "wordpress", modo: "dump", bytes: 21}, {nombre: "odoo", modo: "dump", bytes: 19}] | .contenido.volumenes = []'
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  # c) datadir de odoo sin PG_VERSION.
  rm -rf "$X"
  mkdir -p "$X/archivos/wpdb" "$X/archivos/odoodb"
  printf 'ibdata crudo\n' > "$X/archivos/wpdb/ibdata1"
  printf 'x' > "$X/archivos/odoodb/otro"
  rearmar_volcado "$X" '.contenido.bases = [{nombre: "wordpress", modo: "datadir", bytes: 13}, {nombre: "odoo", modo: "datadir", bytes: 1}] | .contenido.volumenes = []'
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=base_ilegible' ]
  # d) volcado cifrado para otra clave: huella y tamaño coinciden con el manifiesto, pero no se descifra.
  rearmar_volcado "$X" '.' "$(age-keygen -y "$BATS_TEST_TMPDIR/otra.key")"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=descifrado_fallido' ]
}

@test "prueba: identidad ausente se omite sin fallar; maestra → 3; ajena o dañada, sin clave del tenant, sin llavero, sin credencial o sin objeto → su motivo" {
  mv "$RETIRO_PRUEBA_RUN/identidad" "$BATS_TEST_TMPDIR/identidad.fuera"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 0 ]
  [ "$output" = 'PRUEBA_OMITIDA motivo=sin_identidad' ]
  [ ! -d "$STUB_DIR/rclone" ]
  # La maestra (su pública está en llavero.destinatarios) no se acepta nunca.
  cp "$BATS_TEST_TMPDIR/maestra.key" "$RETIRO_PRUEBA_RUN/identidad"
  chmod 0600 "$RETIRO_PRUEBA_RUN/identidad"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 3 ]
  [ "$output" = 'identidad_maestra_no_permitida' ]
  [ ! -d "$STUB_DIR/rclone" ]
  # Una identidad cualquiera (ni maestra ni de prueba) no abre la clave del tenant.
  cp "$BATS_TEST_TMPDIR/otra.key" "$RETIRO_PRUEBA_RUN/identidad"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=clave_tenant_ilegible' ]
  printf 'basura' > "$RETIRO_PRUEBA_RUN/identidad"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=identidad_invalida' ]
  cp "$BATS_TEST_TMPDIR/identidad.fuera" "$RETIRO_PRUEBA_RUN/identidad"
  chmod 0644 "$RETIRO_PRUEBA_RUN/identidad"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=identidad_invalida' ]
  chmod 0600 "$RETIRO_PRUEBA_RUN/identidad"
  mv "$RETIRO_LLAVERO_DIR/acme.age.key.age" "$BATS_TEST_TMPDIR/k"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=sin_clave_tenant' ]
  mv "$BATS_TEST_TMPDIR/k" "$RETIRO_LLAVERO_DIR/acme.age.key.age"
  mv "$RETIRO_LLAVERO_DIR/llavero.destinatarios" "$BATS_TEST_TMPDIR/d"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=sin_llavero' ]
  mv "$BATS_TEST_TMPDIR/d" "$RETIRO_LLAVERO_DIR/llavero.destinatarios"
  chmod 0644 "$RETIRO_PRUEBA_RUN/r2.env"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=sin_credencial' ]
  chmod 0600 "$RETIRO_PRUEBA_RUN/r2.env"
  sed -i 's|^RETIRO_R2_ENDPOINT=.*|RETIRO_R2_ENDPOINT=https://ajeno.example.com|' "$RETIRO_PRUEBA_RUN/r2.env"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=sin_credencial' ]
  cp "$HEFESTO_CONF/retiro-r2.env" "$RETIRO_PRUEBA_RUN/r2.env"
  chmod 0600 "$RETIRO_PRUEBA_RUN/r2.env"
  run "$S" probar acme 20271231T000000Z
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=descarga_fallida' ]
  STUB_RCLONE_RC=1 run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=descarga_fallida' ]
  # Tras todo lo anterior la prueba buena sigue pasando.
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "prueba: no escribe fuera de /run/retiro-prueba (ni TMPDIR ni HOME), la credencial va por el entorno y la privada nunca toca disco" {
  export TMPDIR="$BATS_TEST_TMPDIR/tmp" HOME="$BATS_TEST_TMPDIR/home"
  mkdir -p "$TMPDIR" "$HOME"
  instantanea() {
    find "$BATS_TEST_TMPDIR" -path "$RETIRO_PRUEBA_RUN" -prune -o -path "$STUB_DIR" -prune -o -type f -printf '%p %s %T@\n' | sort
  }
  antes=$(instantanea)
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$antes" = "$(instantanea)" ]
  [ -z "$(find "$TMPDIR" "$HOME" -mindepth 1)" ]
  # Del directorio de la prueba solo quedan lo que puso el flujo: el trabajo se borró.
  [ "$(ls -A "$RETIRO_PRUEBA_RUN" | sort | tr '\n' ' ')" = 'identidad r2.env ' ]
  sin_credencial_en_argv
  for e in "$STUB_DIR"/rclone/*.entorno; do
    grep -qx "RCLONE_CONFIG_HEFESTORETIRO_SECRET_ACCESS_KEY=$R2_SECRETO" "$e"
  done
  run ! grep -rqa 'AGE-SECRET-KEY-' "$STUB_DIR"
  # El script: sin here-strings, here-docs, sustitución de procesos (/dev/fd), mktemp ni /tmp, y solo lectura de R2.
  run ! grep -nE '<<<|<<-?[[:space:]]*["'"'"']?[A-Za-z_]+|<\(|mktemp|/tmp|/dev/fd' "$S"
  run ! grep -nE 'rclone.*(purge|delete|deletefile|rmdir|moveto|sync)' "$S"
  grep -qF '/etc/hefesto/restauracion-desechable' "$S"
  grep -qF '/run/retiro-prueba' "$S"
}

@test "prueba: argumentos inválidos → 2" {
  for a in '' 'probar' 'probar acme' 'probar Acme 20261201T000000Z' 'probar acme 20261201' 'probar ../x 20261201T000000Z' \
    'probar acme 20261201T000000Z extra' 'borrar acme'; do
    # shellcheck disable=SC2086
    run "$S" $a
    [ "$status" -eq 2 ] || { echo "aceptó [$a]"; return 1; }
  done
}
```

Verificación:
- Rojo: `bash $S/verificar.sh tenant-volcado-prueba-r3 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r3-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'`
- Rojo del stub (la rama de descarga de `copyto`, `tests/stubs/retiro-rclone:31-34`, es necesaria): con el script en
  HEAD y SOLO el stub en la base, `git checkout 911067d -- tests/stubs/retiro-rclone`, luego
  `bash $S/verificar.sh tenant-volcado-prueba-r3 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r3-t1d -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'`.
  Debe fallar con `descarga_fallida` en la salida (si falla por otra causa, anotarlo en reporte.md). Restaurar enseguida:
  `git checkout HEAD -- tests/stubs/retiro-rclone`.
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r3 1 '~/bin/carga-segura tenant-volcado-prueba-r3-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'` → 0 (mismo comando literal que el rojo).
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r3 1 '~/bin/carga-segura tenant-volcado-prueba-r3-t1 -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'` → 0.
- Verde, regresión del stub: `bash $S/verificar.sh tenant-volcado-prueba-r3 1 '~/bin/carga-segura tenant-volcado-prueba-r3-t1b -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-volcado.bats'` → 0.
- Comprobación previa a `t1c`: `grep -l 'preparar_retiro' tests/*.bats | grep -v '^tests/retiro-prueba'` debe listar
  exactamente los archivos de `t1b` más `t1c` (`acciones-retiro-volcado`, `acciones-retiro-verificar`,
  `acciones-retiro-borrar`, `acciones-retiro-lib`); si aparece otro archivo, se suma a `t1c`.
- Verde, regresión del stub en el resto de sus usuarios (todo `.bats` que llama a `preparar_retiro`, que copia
  `tests/stubs/retiro-rclone` en `tests/retiro-ayudante.bash:71`; `retiro-prueba*.bats` lo hacen vía `preparar_prueba` y
  tienen sus propios verdes): `bash $S/verificar.sh tenant-volcado-prueba-r3 1 '~/bin/carga-segura tenant-volcado-prueba-r3-t1c -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats'` → 0.
- Commit: ya hecho en 2aef3c1; en r3 NO se repite.

## Tarea 2: `muestra`, resumen y aviso de estado

Archivos: `scripts/retiro-prueba.sh` (agrega `muestra [N]`; la compuerta, la identidad y la credencial se evalúan una vez
antes de listar, con la misma función de `probar`), `tests/retiro-prueba-muestra.bats` (nuevo). Variables nuevas:
`RETIRO_PRUEBA_SEMILLA`, `RETIRO_PRUEBA_AVISAR`. Cada volcado se prueba con `"$0" probar …` (decisión 7).

```bash
#!/usr/bin/env bats
# tests/retiro-prueba-muestra.bats
bats_require_minimum_version 1.5.0
load ayudante
load retiro-ayudante
load retiro-prueba-ayudante

S="$RAIZ/scripts/retiro-prueba.sh"
FECHA=20261201T000000Z

setup() {
  preparar_prueba
  # beta: copia de acme (client_id = acme) y sin clave propia en el llavero → su prueba falla con sin_clave_tenant.
  mkdir -p "$STUB_R2/hefesto-retiro/retiro/beta/20261202T000000Z" "$STUB_R2/hefesto-retiro/retiro/Mal Nombre/20261201T000000Z"
  cp "$STUB_R2/$PREF"/* "$STUB_R2/hefesto-retiro/retiro/beta/20261202T000000Z/"
}

aviso() { llamadas avisar; }

@test "muestra: con semilla elige de forma determinista, N efectivo = min(N, total), ignora nombres inválidos y avisa solo el estado" {
  RETIRO_PRUEBA_SEMILLA=0 run "$S" muestra 1
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  n=$(jq .contenido.entradas "$STUB_R2/$PREF/manifiesto.json")
  [ "${lines[0]}" = "PRUEBA_OK id=acme ubicacion=retiro/acme/$FECHA entradas=$n" ]
  [ "${lines[-1]}" = 'MUESTRA probados=1 fallas=0' ]
  [ "${#lines[@]}" -eq 2 ]
  run aviso
  [ "$output" = '["retiro-prueba: ok 1/1"]' ]

  rm -rf "$STUB_DIR/avisar"
  RETIRO_PRUEBA_SEMILLA=1 run "$S" muestra 1
  [ "$status" -eq 1 ]
  [ "${lines[0]}" = 'PRUEBA_FALLA id=beta motivo=sin_clave_tenant' ]
  [ "${lines[-1]}" = 'MUESTRA probados=1 fallas=1' ]
  run aviso
  [ "$output" = '["retiro-prueba: falla sin_clave_tenant"]' ]
  # El aviso nunca lleva ids, fechas ni ubicaciones.
  [[ $output != *acme* && $output != *beta* && $output != *2026* && $output != *retiro/* ]]

  # Con semilla 1 y N = 2 se prueban los dos, en el orden (1 + k) mod 2: beta y luego acme.
  rm -rf "$STUB_DIR/avisar"
  RETIRO_PRUEBA_SEMILLA=1 run "$S" muestra 2
  [ "${lines[0]}" = 'PRUEBA_FALLA id=beta motivo=sin_clave_tenant' ]
  [[ "${lines[1]}" == "PRUEBA_OK id=acme "* ]]
  [ "${lines[-1]}" = 'MUESTRA probados=2 fallas=1' ]

  # N mayor que el total: se prueban los dos (nunca el mismo dos veces).
  RETIRO_PRUEBA_SEMILLA=0 run "$S" muestra 10
  [ "${lines[-1]}" = 'MUESTRA probados=2 fallas=1' ]
  [ "$status" -eq 1 ]
  # Sin semilla también: N = 2 prueba los dos volcados distintos.
  run "$S" muestra 2
  [ "${lines[-1]}" = 'MUESTRA probados=2 fallas=1' ]
  # Por omisión N = 1.
  run "$S" muestra
  [[ "${lines[-1]}" == 'MUESTRA probados=1 fallas='* ]]
}

@test "muestra: un volcado malo hace fallar y avisa el motivo; todo bueno avisa ok N/N" {
  rm -rf "$STUB_R2/hefesto-retiro/retiro/beta"
  RETIRO_PRUEBA_SEMILLA=0 run "$S" muestra 1
  [ "$status" -eq 0 ]
  run aviso
  [ "$output" = '["retiro-prueba: ok 1/1"]' ]
  rm -rf "$STUB_DIR/avisar"
  printf 'X' | dd of="$STUB_R2/$PREF/volcado.tar.zst.age" bs=1 seek=100 conv=notrunc 2> /dev/null
  RETIRO_PRUEBA_SEMILLA=0 run "$S" muestra 1
  [ "$status" -eq 1 ]
  [ "${lines[0]}" = 'PRUEBA_FALLA id=acme motivo=huella_distinta' ]
  run aviso
  [ "$output" = '["retiro-prueba: falla huella_distinta"]' ]
}

@test "muestra: sin volcados (o sin prefijo retiro/) no falla" {
  rm -rf "$STUB_R2/hefesto-retiro/retiro"
  mkdir -p "$STUB_R2/hefesto-retiro/retiro"
  run "$S" muestra 1
  [ "$status" -eq 0 ]
  [ "$output" = 'MUESTRA_SIN_VOLCADOS' ]
  run aviso
  [ "$output" = '["retiro-prueba: ok 0/0"]' ]
  rm -rf "$STUB_R2/hefesto-retiro/retiro" "$STUB_DIR/avisar"
  run "$S" muestra 1
  [ "$status" -eq 0 ]
  [ "$output" = 'MUESTRA_SIN_VOLCADOS' ]
}

@test "muestra: sin identidad se omite sin fallar y avisa; la maestra → 3; sin credencial o con R2 caído → falla con su motivo" {
  mv "$RETIRO_PRUEBA_RUN/identidad" "$BATS_TEST_TMPDIR/identidad.fuera"
  run "$S" muestra 1
  [ "$status" -eq 0 ]
  [ "$output" = 'MUESTRA_OMITIDA motivo=sin_identidad' ]
  [ ! -d "$STUB_DIR/rclone" ]
  run aviso
  [ "$output" = '["retiro-prueba: falla sin_identidad"]' ]
  rm -rf "$STUB_DIR/avisar"
  cp "$BATS_TEST_TMPDIR/maestra.key" "$RETIRO_PRUEBA_RUN/identidad"
  chmod 0600 "$RETIRO_PRUEBA_RUN/identidad"
  run "$S" muestra 1
  [ "$status" -eq 3 ]
  [ "$output" = 'identidad_maestra_no_permitida' ]
  [ ! -d "$STUB_DIR/rclone" ]
  run aviso
  [ "$output" = '["retiro-prueba: falla identidad_maestra_no_permitida"]' ]
  rm -rf "$STUB_DIR/avisar"
  cp "$BATS_TEST_TMPDIR/identidad.fuera" "$RETIRO_PRUEBA_RUN/identidad"
  chmod 0600 "$RETIRO_PRUEBA_RUN/identidad"
  chmod 0644 "$RETIRO_PRUEBA_RUN/r2.env"
  run "$S" muestra 1
  [ "$status" -eq 1 ]
  [ "$output" = 'MUESTRA_FALLA motivo=sin_credencial' ]
  chmod 0600 "$RETIRO_PRUEBA_RUN/r2.env"
  rm -rf "$STUB_DIR/avisar"
  STUB_RCLONE_RC=1 run "$S" muestra 1
  [ "$status" -eq 1 ]
  [ "$output" = 'MUESTRA_FALLA motivo=descarga_fallida' ]
  run aviso
  [ "$output" = '["retiro-prueba: falla descarga_fallida"]' ]
}

@test "muestra: fuera de un VPS desechable → 3, sin tocar R2 y sin avisar; sin avisador no falla" {
  rm "$RETIRO_PRUEBA_MARCADOR"
  run "$S" muestra 1
  [ "$status" -eq 3 ]
  [ "$output" = 'host_no_permitido' ]
  [ ! -d "$STUB_DIR/rclone" ] && [ ! -d "$STUB_DIR/avisar" ]
  printf 'entidad=hefesto\ndesechable=1\n' > "$RETIRO_PRUEBA_MARCADOR"
  export RETIRO_PRUEBA_AVISAR="$BATS_TEST_TMPDIR/no-existe"
  RETIRO_PRUEBA_SEMILLA=0 run "$S" muestra 1
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "${lines[-1]}" = 'MUESTRA probados=1 fallas=0' ]
}

@test "muestra: argumentos inválidos → 2" {
  for a in 'muestra 0' 'muestra 11' 'muestra x' 'muestra -1' 'muestra 1 2' 'muestra 1.5'; do
    # shellcheck disable=SC2086
    run "$S" $a
    [ "$status" -eq 2 ] || { echo "aceptó [$a]"; return 1; }
  done
}
```

Verificación:
- Rojo: `bash $S/verificar.sh tenant-volcado-prueba-r3 2 --rojo '~/bin/carga-segura tenant-volcado-prueba-r3-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'`
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r3 2 '~/bin/carga-segura tenant-volcado-prueba-r3-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'` → 0 (mismo comando literal que el rojo).
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r3 2 '~/bin/carga-segura tenant-volcado-prueba-r3-t2 -- shellcheck -x scripts/retiro-prueba.sh'` → 0.
- Commit: ya hecho en 59801b0; en r3 NO se repite.

## Tarea 3: aislamiento del carril (nada de Xeon, nada en Contabo) y README

Archivos: `tests/retiro-prueba-aislamiento.bats` (nuevo), `README.md`. No se crea ningún archivo bajo `scripts/systemd/`, `roles/`
ni `playbooks/`.

README, dentro de `### Volcado de retiro …`:
1. Reemplazar la frase de `README.md:1086-1087` («La prueba de **descifrado** y restauración corre fuera del nodo, en el Xeon,
   por muestreo (plan `tenant-volcado-prueba`).») por: «La prueba de **descifrado** corre fuera del nodo, solo en el VPS
   desechable de restauración (ver «Prueba de descifrado y restauración (VPS desechable)»).»
2. Agregar al final de la sección (antes de `### Despachador HTTPS para n8n`) la subsección
   `#### Prueba de descifrado y restauración (VPS desechable)` que diga: qué hace `scripts/retiro-prueba.sh` (`probar` y
   `muestra [N]`, N efectivo = min(N, total), semilla opcional) y que verifica en **streaming** (nada se extrae a disco; el
   directorio de trabajo solo tiene `*.age` y `manifiesto.json` y se borra al salir); que corre **mensual, lanzada por
   César, solo dentro del VPS desechable** de `make restauracion-vps` y nunca en el Xeon ni en el nodo de Contabo; la
   compuerta `host_no_permitido` (exige `/etc/hefesto/restauracion-desechable` con `entidad=hefesto` y `desechable=1`; las
   variables `RETIRO_PRUEBA_MARCADOR` y `RETIRO_PRUEBA_RUN` son solo de prueba); la identidad dedicada `prueba-retiro`
   (su pública va en `retiro.destinatarios-prueba`; el script rechaza la maestra con `identidad_maestra_no_permitida`; llega
   por stdin a `/run/retiro-prueba`, tmpfs 0700, y muere con el VPS; alcance de una filtración: solo volcados de tenants dados
   de baja); el runbook de César (`age-keygen -o /media/<USB-PRUEBA>/hefesto-prueba-retiro.age-identity`,
   `age-keygen -y … > retiro.destinatarios-prueba`, `make retiro-reenvolver < identidad-maestra`); el token R2 de **solo
   lectura** acotado a `hefesto-retiro`; sin identidad la prueba se omite (`sin_identidad`) sin fallar; el aviso de Telegram
   (`retiro-prueba: ok N/N` o `retiro-prueba: falla <motivo>`, sin ids ni ubicaciones); los motivos de falla de la decisión 6;
   y que la carga real de los dumps en bases efímeras no está.

```bash
#!/usr/bin/env bats
# tests/retiro-prueba-aislamiento.bats
bats_require_minimum_version 1.5.0
load ayudante

S="$RAIZ/scripts/retiro-prueba.sh"

# Los fragmentos prohibidos se arman por partes para que este archivo no se contenga a sí mismo.
fragmentos() {
  printf '%s\n' 'systemd --''user' '%h''/' '/home/''cesar' '.config/''hefesto' 'carga-''segura'
}

# Archivos del carril (todos deben existir; el último, el propio test, también se revisa).
carril() {
  printf '%s\n' scripts/retiro-prueba.sh tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats \
    tests/retiro-prueba-aislamiento.bats tests/retiro-prueba-ayudante.bash tests/stubs/retiro-rclone
}

seccion_readme() {
  awk '/^#### Prueba de descifrado y restauración \(VPS desechable\)$/ {d = 1; next} d && /^#{1,4} / {exit} d' "$RAIZ/README.md"
}

@test "aislamiento: ningún archivo del carril ni la sección del README referencia rutas ni servicios del Xeon" {
  mapfile -t patrones < <(fragmentos)
  args=()
  for p in "${patrones[@]}"; do args+=(-e "$p"); done
  while IFS= read -r f; do
    [ -f "$RAIZ/$f" ] || { echo "falta el archivo del carril: $f"; return 1; }
    run grep -nF "${args[@]}" "$RAIZ/$f"
    [ "$status" -eq 1 ] || { echo "$f referencia algo prohibido:"; echo "$output"; return 1; }
  done < <(carril)
  seccion_readme > "$BATS_TEST_TMPDIR/seccion.md"
  [ -s "$BATS_TEST_TMPDIR/seccion.md" ]
  run grep -nF "${args[@]}" "$BATS_TEST_TMPDIR/seccion.md"
  [ "$status" -eq 1 ] || { echo "$output"; return 1; }
}

@test "aislamiento: ni los playbooks, ni los roles (tenants_host, islas incluidos), ni el inventario, ni una unidad systemd del repo mencionan retiro-prueba" {
  run grep -rlI 'retiro-prueba' "$RAIZ/roles" "$RAIZ/playbooks" "$RAIZ/inventario" "$RAIZ/group_vars"
  [ "$status" -eq 1 ] || { echo "$output"; return 1; }
  # Ningún playbook que apunte a hosts: contabo lo invoca (el script solo se instala/usa en el VPS desechable).
  while IFS= read -r p; do
    run grep -q 'retiro-prueba' "$p"
    [ "$status" -eq 1 ] || { echo "$p"; return 1; }
  done < <(grep -rlE '^[[:space:]-]*hosts:[[:space:]]*contabo' "$RAIZ/playbooks")
  mapfile -d '' u < <(git -C "$RAIZ" ls-files --cached --others --exclude-standard -z -- '*.service' '*.timer' '*.service.j2' '*.timer.j2')
  for f in "${u[@]}"; do
    run grep -q 'retiro-prueba' "$RAIZ/$f"
    [ "$status" -eq 1 ] || { echo "$f"; return 1; }
  done
  [ ! -e "$RAIZ/scripts/systemd/retiro-prueba.service" ] && [ ! -e "$RAIZ/scripts/systemd/retiro-prueba.timer" ]
  [ ! -d "$RAIZ/roles/retiro_prueba" ]
}

@test "aislamiento: la compuerta y el directorio del script son los de producción por omisión y solo hay una variable de prueba para cada uno" {
  grep -qF '/etc/hefesto/restauracion-desechable' "$S"
  grep -qF '/run/retiro-prueba' "$S"
  grep -qF 'RETIRO_PRUEBA_MARCADOR' "$S"
  grep -qF 'RETIRO_PRUEBA_RUN' "$S"
  # Las variables de prueba están documentadas como tales en la cabecera del script.
  head -n 40 "$S" | grep -qiE 'solo (de |para )?prueba'
}

@test "README: prueba de descifrado en el VPS desechable, ya no en el Xeon" {
  s=$(seccion_readme)
  [ -n "$s" ]
  for k in 'scripts/retiro-prueba.sh' 'restauracion-desechable' '/run/retiro-prueba' 'prueba-retiro' 'retiro.destinatarios-prueba' \
    'streaming' 'min(N, total)' 'host_no_permitido' 'identidad_maestra_no_permitida' 'sin_identidad' 'retiro-prueba: ok N/N' \
    'retiro-prueba: falla' 'solo lectura' 'make retiro-reenvolver' 'mensual' 'RETIRO_PRUEBA_MARCADOR'; do
    grep -qF -- "$k" <<<"$s" || { echo "falta en README: $k"; return 1; }
  done
  run ! grep -qF 'en el Xeon, por muestreo' "$RAIZ/README.md"
}
```

Verificación:
- Rojo: `bash $S/verificar.sh tenant-volcado-prueba-r3 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r3-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'`
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r3 3 '~/bin/carga-segura tenant-volcado-prueba-r3-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'` → 0 (mismo comando literal que el rojo).
- Verde, tests que vigilan el README y el índice: `bash $S/verificar.sh tenant-volcado-prueba-r3 3 '~/bin/carga-segura tenant-volcado-prueba-r3-t3b -- env PATH=/usr/bin:$PATH bats tests/documentacion-desfasada.bats tests/gitignore.bats'` → 0. (`tests/estructura.bats` no: usa ansible y con
  `/usr/bin` primero toma el de Debian, no el del CI; lo corre el CI del PR.)
- Rojo de mutación (la prueba 1 sigue detectando una violación real), después de los verdes y sin commitear: agregar al
  final del ayudante una línea de comentario con un fragmento prohibido,
  `printf '# %s\n' "carga-""segura" >> tests/retiro-prueba-ayudante.bash`, y correr
  `bash $S/verificar.sh tenant-volcado-prueba-r3 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r3-t3c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'`
  (debe fallar solo la prueba 1). Restaurar enseguida: `git checkout -- tests/retiro-prueba-ayudante.bash`, y comprobar
  que `git status` no lo muestra modificado antes del commit del título.
- Commit: ya hecho en b7a753f; en r3 NO se repite (ver la cabecera r3: solo el commit del título).

## Final

```
bash $S/verificar.sh tenant-volcado-prueba-r3 final '~/bin/carga-segura tenant-volcado-prueba-r3-final -- red-team-fuzzer .'
bash $S/verificar.sh tenant-volcado-prueba-r3 final '~/bin/carga-segura tenant-volcado-prueba-r3-final -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh tenant-volcado-prueba-r3 final '~/bin/carga-segura tenant-volcado-prueba-r3-final -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'
bash $S/verificar.sh tenant-volcado-prueba-r3 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R buguenocesar92/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

- Por qué siguen los dos escáneres pese a la regla del 2-dic: los exige el flujo del CLAUDE.md global (verificación local
  paso 4); corren envueltos en carga-segura, un trabajo a la vez; universal-pattern-detector no analiza nada aquí y su
  verde no cuenta como evidencia (la evidencia es el shellcheck).
- El final remoto lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los tres comandos locales
  (envueltos en `carga-segura`) y nunca `gh pr checks`, `gh run` ni el final remoto.
- Los bats afectados se corren en local en sus tareas (`t1b`, `t1c`, `t3b`); la suite bats completa (incluidos
  `retiro-llavero` y `estructura`), `make shellcheck` y `make secretos` del repo entero los corre el CI del PR.

## Reglas para el constructor

Las de `tenant-volcado-retiro` («Reglas para el constructor»), con este slug. Además: ninguna unidad, timer, rol, usuario ni
tarea de Ansible; no crear nada bajo `/etc/hefesto`, `/run/retiro-prueba` ni `~/.config/hefesto` (los tests usan
`$BATS_TEST_TMPDIR`); ningún archivo del carril menciona lo que prohíbe la Tarea 3. Los tests de `tenant-volcado-retiro` no se
editan; el único cambio a algo de ese carril es la rama `copyto` del stub `retiro-rclone`. Commits con
`git commit --only -m "<msg>" -- <rutas>`.

## Límites del constructor

- **Motor de pruebas: bats** (`env PATH=/usr/bin:$PATH bats <archivo>`, envuelto en `~/bin/carga-segura` como en cada tarea) con los stubs de `tests/stubs/` y
  `tests/retiro-ayudante.bash`. Ningún otro motor. Nunca `CARGA_MAX_TRABAJOS` ni `CARGA_MAX` (ni envolver al constructor).
- **(a) Prohibido** `docker inspect`, `docker exec`, `docker logs`, `docker ps` contra el daemon real, `nsenter` o leer
  `/proc/<pid>/{environ,cmdline}` de procesos ajenos, o inspeccionar de cualquier forma contenedores o procesos ajenos.
  Este plan no usa contenedores (el `docker` de los tests es `tests/stubs/retiro-docker`). No hay `## Docker permitido`.
- **(b) Prohibido** leer variables de entorno de otros procesos, `.env`, sops, `~/.config/hefesto/**` reales,
  `/etc/respaldos/**`, `/etc/hefesto/**`, tokens de `gh`/Cloudflare/R2 o llaves SSH. Solo valores falsos de los tests.
- **(c) Prohibido editar `verificacion.txt` a mano**; solo `verificar.sh tenant-volcado-prueba-r3 …` lo escribe (de solo anexar).
- **(d)** Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin: no tocarlo, escribir `bloqueo.md` y parar.
- **(e)** Prohibido `gh pr checks`, `gh run` y todo el final remoto (CI de la cuenta personal pausado por facturación; lo corre el
  arquitecto cuando vuelva).
- **Salida por bloqueo:** si algo exige romper una de estas reglas, parar y escribir
  `.superpowers/minimax/tenant-volcado-prueba-r3/bloqueo.md` (tarea, comando, salida exacta, regla) **sin commitearlo**
  (`.superpowers/` está ignorado por `.gitignore:12` y `tests/gitignore.bats` falla si se rastrea; nunca `git add -f` bajo
  `.superpowers/`), contar el bloqueo en `reporte.md` y en el mensaje del último commit de código, y seguir con lo independiente.


Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic): «skipping» no vale para ninguno.

## Fuera de alcance
- Pendientes conocidos, sin decisión en este carril (van al reporte): `tar -tv --quoting-style=escape` escapa nombres
  raros y un volumen legítimo con espacio o no ASCII daría un falso `volumen_distinto`; el `rclone` real deja un
  `*.partial` (cifrado) en `trabajo/` que el test `trabajo.vista` solo valida contra el stub.
- La Tarea 2 queda aprobada sin cubrir la validación de argumentos de `muestra` (va al informe de cierre).
- El slug siguiente, `tenant-volcado-prueba-muestra-args`, agrega esa línea de test antes de cerrar la rama.
- Pendiente (r3 congela los `.bats`, salvo la línea 23 del test de aislamiento; no editarlos ahora): «muestra: argumentos inválidos → 2»
  (`tests/retiro-prueba-muestra.bats`) y el caso `'borrar acme'` de «prueba: argumentos inválidos → 2»
  (`tests/retiro-prueba.bats`) pasan aunque `muestra` no exista, porque el script sale 2 con cualquier orden
  desconocida. Arreglo exacto para el próximo plan: al final de la prueba de `muestra`,
  `RETIRO_PRUEBA_SEMILLA=0 run "$S" muestra 1; [ "$status" -ne 2 ]`.
- El final remoto SÍ cuenta: este carril no se revisa ni se cierra en verde mientras el CI de la cuenta personal siga
  pausado; el arquitecto lo corre cuando vuelva.

- La tarea que invoca el script desde `make restauracion-vps` (entrega de `identidad` y `r2.env` por stdin de `ssh` al tmpfs
  `/run/retiro-prueba`, escritura de `/etc/hefesto/restauracion-desechable`, borrado al terminar): carril `restauracion-app-viva`.
- Unidades, timer, usuario, rol o cualquier tarea en Contabo o en el Xeon; identidad persistente de la prueba; `systemd-creds`.
- Cargar los dumps en MariaDB/Postgres efímeros (exige contenedores; decisión de César).
- Crear el token R2 de solo lectura, generar la identidad `prueba-retiro` y correr `make retiro-reenvolver` (runbook de César, en persona).
- Los tests de `.sops.yaml` y de la regla de `recuperacion/` sobre `retiro.destinatarios-prueba` (carril `tenant-volcado-retiro`).
- Push, PR o merge.

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
