# Plan tenant-volcado-prueba-r5: prueba de descifrado de los volcados de retiro, en streaming, solo en el VPS desechable de restauración

> **r5 (4-dic):** reemplaza a `tenant-volcado-prueba-r4`, que se detuvo en la Tarea 3 (bloque 7, verde t3b): `tests/gitignore.bats:29-33` («ningún archivo rastreado calza con los patrones ignorados») falla porque `b7a753f` (constructor de r2, 3-dic 13:41) commiteó `.superpowers/minimax/tenant-volcado-prueba-r2/bloqueo.md`, que nunca se commitea. r5 agrega la **Tarea 0b**: sacarlo del índice (queda en disco, `.superpowers/` está ignorado). El resto es r4 sin cambios. r4 no dejó commits; el arquitecto restauró su única edición sin commit (`tests/retiro-prueba-aislamiento.bats`). Base: 911067d.


> **r4 (4-dic):** `tenant-volcado-prueba-r3` se bloqueó en el verde de la Tarea 2 (su bloqueo.md): carga-segura tuvo el
> comando en cola más de 3600 s por carga de otras sesiones y la herramienta del constructor lo cortó, dejando un bloque
> VERIFICAR abierto en su `verificacion.txt` (línea 177), que no se toca. No hubo commits en r3: HEAD sigue en `b7a753f`
> y el código no cambia. r4 repite r3 completo con evidencia nueva en `tenant-volcado-prueba-r5/verificacion.txt`.
> Donde el texto de abajo dice «en r3» (commits, congelamiento de los `.bats`), léase «en r4». Cambios respecto de r3:
> - **Paso 0:** `make hooks && test "$(git config --get core.hooksPath)" = .githooks`; si falla, bloqueo.md y PARA.
> - **Espera de carga-segura antes de cada verde y de cada rojo:** corre primero, fuera de `verificar.sh`,
>   `~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true`. Si esa espera se corta por el timeout de la herramienta,
>   repítela (no es un bloqueo: no abrió nada en `verificacion.txt`). Recién cuando salga 0, la llamada a `verificar.sh`.
> - **Timeout:** cada llamada a `verificar.sh` en primer plano con un timeout de la herramienta de al menos 3600000 ms
>   (el lanzador exporta `BASH_DEFAULT_TIMEOUT_MS=3600000 BASH_MAX_TIMEOUT_MS=3600000`; si el constructor es Codex, pide ese
>   timeout en cada comando).
> - **Commits:** `git -c core.fsmonitor=false commit --only -m "<msg>" -- <rutas>`, sin desactivar hooks.
> - **Base:** el arquitecto sella y deja `911067d` en el `base.txt` del estado de `tenant-volcado-prueba-r5`.
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-tenant-volcado tenant-volcado-prueba-r5`
>   (Codex en sandbox escribe, el script verifica y commitea; nunca MiniMax). Corre los bloques de «Guion del ejecutor
>   (opción B)». Este plan no tiene bloques `codigo`: todo es shell determinista.
> - **Con la opción B** las reglas de arriba y de la cabecera r3 para el «constructor» (repetir la espera de carga-segura,
>   timeouts de la herramienta Bash, escribir bloqueo.md y PARAR, comprobar HEAD y el bloque VERIFICAR abierto, anotar en
>   reporte.md los rojos que no salen así) las cumple el guion y `construir-b.py` (sin tope de tiempo; un bloque que sale
>   ≠ 0 escribe bloqueo.md y para). Las reglas siguen vigentes.
> - El CI volvió (org Hefesto-spa, runners hosted): el final remoto lo corre el arquitecto tras empujar y abrir el PR.
> - **Tarea 4 (crítica de Codex, 4-dic):** endurece `scripts/retiro-prueba.sh` según las objeciones 1–4 de
>   `critica-codex-1.md`, con un commit nuevo. **Levanta el congelamiento de los `.bats` de la cabecera r3 SOLO para los
>   cinco `@test` que la Tarea 4 agrega al final** de `tests/retiro-prueba.bats` (tres) y `tests/retiro-prueba-muestra.bats`
>   (dos); nada existente de ningún `.bats` se edita. Al cierre, HEAD = `b7a753f` + 3 commits (baja del índice de `bloqueo.md` de la Tarea 0b, título de la Tarea 3 y
>   Tarea 4). Ver «Crítica del plan».


> **r3 (3-dic):** `tenant-volcado-prueba-r2` se bloqueó en la Tarea 3 (su bloqueo.md): el TÍTULO de la prueba 1 del test de aislamiento
> contenía los fragmentos prohibidos enteros y el test se detectaba a sí mismo. Única corrección: ese título (ya no
> nombra los fragmentos; el cuerpo, `fragmentos()` y `carril()` no cambian). La evidencia se arma desde cero en
> `tenant-volcado-prueba-r5`; la base es `911067d`, anterior al trabajo.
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
>   `bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-tenant-volcado tenant-volcado-prueba-r5 911067d`,
>   que tras `sellar` escribe `911067d` en el `base.txt` del estado (práctica aceptada por el coordinador el 2-dic). Sin el
>   script, los mismos pasos a mano, justo después de `sellar` y antes de construir:
>   `STATE=$HOME/.local/state/minimax-arquitecto/infra-contabo-tenant-volcado-1e0d9285f310/tenant-volcado-prueba-r5`,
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
   creado por el script y **borrado entero al salir** con `trap`, pase lo que pase; desde la Tarea 4 también se borra
   apenas pasa la compuerta de host, antes de cualquier otra salida, por si una corrida cortada dejó restos). El script no escribe en ningún otro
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
   grupo/otros o que `age-keygen -y` no entiende) → `sin_credencial` (desde la Tarea 4, también un bucket distinto de
   `hefesto-retiro`) → `sin_clave_tenant` (falta `<id>.age.key.age`) →
   `descarga_fallida` (manifiesto) → `manifiesto_invalido` (no es el JSON del contrato con `client_id` = id; desde la
   Tarea 4, `contenido.bases` debe tener exactamente `wordpress` y `odoo`, una vez cada una) →
   descarga del volcado y del listado (`descarga_fallida`) → `tamano_distinto` (bytes ≠ `cifrado.bytes`) →
   `huella_distinta` (sha256 ≠ `cifrado.sha256`) → `clave_tenant_ilegible` (la identidad no abre la clave del tenant, o su
   pública derivada ≠ `destinatario` del manifiesto) → `listado_distinto` (sha256 del listado descifrado ≠
   `listado.sha256_claro`) → `descifrado_fallido` (la tubería `age | zstd | tar -tv` falla) → `entradas_distintas` (líneas de
   `tar -tv` ≠ `contenido.entradas`) → `base_ilegible` (por base: `ausente` con bytes 0 y, desde la Tarea 4, sin su dump y
   con su datadir de 0 bytes en el volcado; `dump` con el tamaño del manifiesto, cabecera válida y, desde la Tarea 4, datadir
   de 0 bytes; `datadir` con los bytes del manifiesto y, para odoo, `archivos/odoodb/PG_VERSION` presente) →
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

## Tarea 0b: `bloqueo.md` de r2 fuera del índice

`git rm --cached -- .superpowers/minimax/tenant-volcado-prueba-r2/bloqueo.md` y commit propio. `git commit --only -- <ruta>` no sirve para una baja del índice (volvería a agregar el archivo desde el disco): se comprueba que lo único preparado es esa baja y se usa `git commit` simple. Verificación: `git -c core.excludesFile=/dev/null ls-files -ci --exclude-standard` vacío (es lo que pide `tests/gitignore.bats:30-32`); el verde t3b de la Tarea 3 corre el test completo.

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
- Rojo: `bash $S/verificar.sh tenant-volcado-prueba-r5 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'`
- Rojo del stub (la rama de descarga de `copyto`, `tests/stubs/retiro-rclone:31-34`, es necesaria): con el script en
  HEAD y SOLO el stub en la base, `git checkout 911067d -- tests/stubs/retiro-rclone`, luego
  `bash $S/verificar.sh tenant-volcado-prueba-r5 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t1d -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'`.
  Debe fallar con `descarga_fallida` en la salida (si falla por otra causa, anotarlo en reporte.md). Restaurar enseguida:
  `git checkout HEAD -- tests/stubs/retiro-rclone`.
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r5 1 '~/bin/carga-segura tenant-volcado-prueba-r5-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'` → 0 (mismo comando literal que el rojo).
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r5 1 '~/bin/carga-segura tenant-volcado-prueba-r5-t1 -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'` → 0.
- Verde, regresión del stub: `bash $S/verificar.sh tenant-volcado-prueba-r5 1 '~/bin/carga-segura tenant-volcado-prueba-r5-t1b -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-volcado.bats'` → 0.
- Comprobación previa a `t1c`: `grep -l 'preparar_retiro' tests/*.bats | grep -v '^tests/retiro-prueba'` debe listar
  exactamente los archivos de `t1b` más `t1c` (`acciones-retiro-volcado`, `acciones-retiro-verificar`,
  `acciones-retiro-borrar`, `acciones-retiro-lib`); si aparece otro archivo, se suma a `t1c`.
- Verde, regresión del stub en el resto de sus usuarios (todo `.bats` que llama a `preparar_retiro`, que copia
  `tests/stubs/retiro-rclone` en `tests/retiro-ayudante.bash:71`; `retiro-prueba*.bats` lo hacen vía `preparar_prueba` y
  tienen sus propios verdes): `bash $S/verificar.sh tenant-volcado-prueba-r5 1 '~/bin/carga-segura tenant-volcado-prueba-r5-t1c -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats'` → 0.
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
- Rojo: `bash $S/verificar.sh tenant-volcado-prueba-r5 2 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'`
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r5 2 '~/bin/carga-segura tenant-volcado-prueba-r5-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'` → 0 (mismo comando literal que el rojo).
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r5 2 '~/bin/carga-segura tenant-volcado-prueba-r5-t2 -- shellcheck -x scripts/retiro-prueba.sh'` → 0.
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
- Rojo: `bash $S/verificar.sh tenant-volcado-prueba-r5 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'`
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r5 3 '~/bin/carga-segura tenant-volcado-prueba-r5-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'` → 0 (mismo comando literal que el rojo).
- Verde, tests que vigilan el README y el índice: `bash $S/verificar.sh tenant-volcado-prueba-r5 3 '~/bin/carga-segura tenant-volcado-prueba-r5-t3b -- env PATH=/usr/bin:$PATH bats tests/documentacion-desfasada.bats tests/gitignore.bats'` → 0. (`tests/estructura.bats` no: usa ansible y con
  `/usr/bin` primero toma el de Debian, no el del CI; lo corre el CI del PR.)
- Rojo de mutación (la prueba 1 sigue detectando una violación real), después de los verdes y sin commitear: agregar al
  final del ayudante una línea de comentario con un fragmento prohibido,
  `printf '# %s\n' "carga-""segura" >> tests/retiro-prueba-ayudante.bash`, y correr
  `bash $S/verificar.sh tenant-volcado-prueba-r5 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t3c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'`
  (debe fallar solo la prueba 1). Restaurar enseguida: `git checkout -- tests/retiro-prueba-ayudante.bash`, y comprobar
  que `git status` no lo muestra modificado antes del commit del título.
- Commit: ya hecho en b7a753f; en r3 NO se repite (ver la cabecera r3: solo el commit del título).

## Tarea 4: endurecimiento tras la crítica de Codex (4-dic)

Objeciones 1–4 de `critica-codex-1.md`, comprobadas contra el código en `b7a753f`:
- (1) `tests/retiro-prueba-muestra.bats:717-723` pasa aunque `muestra` no exista: `scripts/retiro-prueba.sh:360` sale 2
  con cualquier orden desconocida, igual que con un argumento inválido.
- (2) `scripts/retiro-prueba.sh:191-193`: el contrato solo pide que cada base se llame `wordpress` u `odoo` (acepta `[]`,
  una sola o repetidas). `:249`: `ausente` solo mira `.bytes == 0`, y `resumen` (`:161-165`) deja `wpdb`/`odoodb` fuera de la
  comparación de volúmenes, así que un datadir o un dump presentes con la base declarada `ausente` pasan. El productor
  (`roles/tenants_host/files/acciones.sh:528-536`) emite siempre las dos bases, `wordpress` y luego `odoo`; `ausente` es «sin
  contenedor y sin datadir» (`:490-491`, `:510-511`) y con `dump` el datadir se excluye del tar (`:486`, `:506`).
- (3) `scripts/retiro-prueba.sh:89`: acepta cualquier nombre de bucket bien formado; el de la prueba es solo `hefesto-retiro`.
- (4) `scripts/retiro-prueba.sh:215-217`: `rm -rf` y `trap` se instalan después de `requisitos` y de la clave del tenant;
  sin identidad (`:209`), sin credencial o con uso inválido el script sale sin borrar un `trabajo/` que dejó una corrida
  cortada por SIGKILL (con `*.age` cifrados). Impacto bajo (tmpfs que muere con el VPS), arreglo barato.

Archivos: `scripts/retiro-prueba.sh`, `tests/retiro-prueba.bats` (tres `@test` nuevos al final),
`tests/retiro-prueba-muestra.bats` (dos `@test` nuevos al final). Nada existente de los `.bats` se edita.

Se agrega al final de `tests/retiro-prueba.bats` (precedido de una línea en blanco):

```bash
@test "prueba: el bucket de la credencial es exactamente hefesto-retiro; otro bucket válido → sin_credencial sin tocar R2" {
  sed -i 's|^RETIRO_R2_BUCKET=.*|RETIRO_R2_BUCKET=otro-bucket|' "$RETIRO_PRUEBA_RUN/r2.env"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=sin_credencial' ]
  [ ! -d "$STUB_DIR/rclone" ]
}

@test "prueba: las bases son exactamente wordpress y odoo, y una base ausente no tiene dump ni datadir en el volcado" {
  M="$STUB_R2/$PREF/manifiesto.json"
  cp "$M" "$BATS_TEST_TMPDIR/m.bueno"
  for f in '.contenido.bases = []' '.contenido.bases |= .[:1]' '.contenido.bases |= [.[0], .[0]]' \
    '.contenido.bases += [.contenido.bases[0]]'; do
    jq -c "$f" "$BATS_TEST_TMPDIR/m.bueno" > "$M"
    run "$S" probar acme "$FECHA"
    [ "$output" = 'PRUEBA_FALLA id=acme motivo=manifiesto_invalido' ] || { echo "aceptó [$f]: $output"; return 1; }
  done
  cp "$BATS_TEST_TMPDIR/m.bueno" "$M"
  X="$BATS_TEST_TMPDIR/armado"
  FILTRO='.contenido.bases = [{nombre: "wordpress", modo: "dump", bytes: 21}, {nombre: "odoo", modo: "ausente", bytes: 0}] | .contenido.volumenes = []'
  # a) odoo «ausente», pero el volcado trae su datadir (fuera de la comparación de volúmenes) → base_ilegible.
  mkdir -p "$X/dumps" "$X/archivos/odoodb"
  printf -- '-- MariaDB dump de wp' > "$X/dumps/wordpress.sql"
  printf 'PG_VERSION crudo\n' > "$X/archivos/odoodb/PG_VERSION"
  rearmar_volcado "$X" "$FILTRO"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=base_ilegible' ]
  # b) odoo «ausente», pero el volcado trae dumps/odoo.dump → base_ilegible.
  rm -rf "$X/archivos"
  printf 'PGDMP dump de odoo\n' > "$X/dumps/odoo.dump"
  rearmar_volcado "$X" "$FILTRO"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=base_ilegible' ]
  # c) wordpress «dump», pero el volcado también trae su datadir → base_ilegible.
  rm "$X/dumps/odoo.dump"
  mkdir -p "$X/archivos/wpdb"
  printf 'ibdata crudo\n' > "$X/archivos/wpdb/ibdata1"
  rearmar_volcado "$X" "$FILTRO"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=base_ilegible' ]
  # d) sin dump ni datadir de odoo y sin datadir de wordpress: pasa.
  rm -rf "$X/archivos"
  rearmar_volcado "$X" "$FILTRO"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "prueba: los restos de una corrida cortada en trabajo/ se borran aunque la prueba se omita, falle antes de descargar o el uso sea inválido" {
  mkdir -p "$RETIRO_PRUEBA_RUN/trabajo"
  printf 'x' > "$RETIRO_PRUEBA_RUN/trabajo/volcado.tar.zst.age"
  mv "$RETIRO_PRUEBA_RUN/identidad" "$BATS_TEST_TMPDIR/identidad.fuera"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 0 ]
  [ "$output" = 'PRUEBA_OMITIDA motivo=sin_identidad' ]
  [ ! -e "$RETIRO_PRUEBA_RUN/trabajo" ]
  mkdir -p "$RETIRO_PRUEBA_RUN/trabajo"
  printf 'x' > "$RETIRO_PRUEBA_RUN/trabajo/volcado.tar.zst.age"
  cp "$BATS_TEST_TMPDIR/identidad.fuera" "$RETIRO_PRUEBA_RUN/identidad"
  chmod 0600 "$RETIRO_PRUEBA_RUN/identidad"
  chmod 0644 "$RETIRO_PRUEBA_RUN/r2.env"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=sin_credencial' ]
  [ ! -e "$RETIRO_PRUEBA_RUN/trabajo" ]
  mkdir -p "$RETIRO_PRUEBA_RUN/trabajo"
  run "$S" probar acme
  [ "$status" -eq 2 ]
  [ ! -e "$RETIRO_PRUEBA_RUN/trabajo" ]
}
```

Se agrega al final de `tests/retiro-prueba-muestra.bats` (precedido de una línea en blanco); el primero lleva la línea
exacta de la objeción 1:

```bash
@test "muestra: con argumentos válidos la orden existe (no sale 2)" {
  RETIRO_PRUEBA_SEMILLA=0 run "$S" muestra 1
  [ "$status" -ne 2 ]
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "muestra: los restos de una corrida cortada en trabajo/ se borran aunque la muestra se omita" {
  mkdir -p "$RETIRO_PRUEBA_RUN/trabajo"
  printf 'x' > "$RETIRO_PRUEBA_RUN/trabajo/volcado.tar.zst.age"
  mv "$RETIRO_PRUEBA_RUN/identidad" "$BATS_TEST_TMPDIR/identidad.fuera"
  run "$S" muestra 1
  [ "$status" -eq 0 ]
  [ "$output" = 'MUESTRA_OMITIDA motivo=sin_identidad' ]
  [ ! -e "$RETIRO_PRUEBA_RUN/trabajo" ]
}
```

Cambio de código en `scripts/retiro-prueba.sh` (literal; lo aplica un bloque shell determinista del guion, que exige que
cada texto viejo aparezca exactamente una vez y es reanudable):
1. `credencial_cargar` (`:89`): la última línea `[[ $R2R_BUCKET =~ ^[a-z0-9][a-z0-9-]{1,61}[a-z0-9]$ ]]` pasa a terminar en
   `|| return 1` y se agregan después el comentario `# Solo el bucket de retiro: una credencial válida de otro bucket no se usa.`
   y la línea `[[ $R2R_BUCKET == hefesto-retiro ]]`.
2. `CONTRATO` (`:193-194`): entre el cierre de `.contenido.bases` y `and (.contenido.volumenes …` se agrega
   `  and (.contenido.bases | map(.nombre) | sort == ["odoo", "wordpress"])`.
3. Comprobación de bases (`:247-253`), reemplazo completo:

```bash
  # Bases: ausente con 0 bytes, sin dump y sin datadir en el volcado; dump con su tamaño y cabecera y sin datadir
  # (el productor lo excluye); datadir con sus bytes (y PG_VERSION para odoo).
  printf '%s' "$tv" | jq -e --slurpfile m "$m" '. as $t | all($m[0].contenido.bases[];
      (if .nombre == "wordpress" then "wordpress.sql" else "odoo.dump" end) as $d
      | (if .nombre == "wordpress" then "wpdb" else "odoodb" end) as $dd
      | if .modo == "ausente" then .bytes == 0 and $t.dumps[$d] == null and $t.datadir[$dd] == 0
        elif .modo == "dump" then $t.dumps[$d] == .bytes and $t.datadir[$dd] == 0
        else $t.datadir[$dd] == .bytes and (.nombre == "wordpress" or $t.pg_version)
        end)' > /dev/null 2>&1 || falla base_ilegible
```

4. `probar` (`:215-217`): se quitan `rm -rf -- "$TRABAJO"`, `trap 'rm -rf -- "$TRABAJO"' EXIT` y `trap 'exit 1' INT TERM HUP`;
   queda solo `mkdir -m 0700 -- "$TRABAJO"`.
5. Nivel superior (`:353-354`), entre `host_permitido || { echo host_no_permitido; exit 3; }` y `(($# >= 1)) || uso`:

```bash
# Restos de una corrida cortada (p. ej. por SIGKILL): se borran antes de cualquier otra salida, y otra vez al salir.
rm -rf -- "$TRABAJO"
trap 'rm -rf -- "$TRABAJO"' EXIT
trap 'exit 1' INT TERM HUP
```

   La compuerta sigue primero: en un host no permitido no se toca nada. `muestra` hereda el `trap`; cada `"$0" probar`
   hijo borra y vuelve a crear su `trabajo/`, uno a la vez.

Verificación:
- Rojo (tests agregados, script en HEAD): `bash $S/verificar.sh tenant-volcado-prueba-r5 4 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t4 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats'`.
  Deben fallar exactamente cuatro `@test`, los nuevos de bucket, bases y restos (×2); «muestra: con argumentos válidos la
  orden existe» pasa con el script actual (su rojo es el de mutación). Si no sale así, anotarlo en reporte.md.
- Rojo de mutación (objeción 1), con los tests agregados: `git checkout 2aef3c1 -- scripts/retiro-prueba.sh` (la versión
  sin `muestra`), luego `bash $S/verificar.sh tenant-volcado-prueba-r5 4 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t4b -- env PATH=/usr/bin:$PATH bats -f "orden existe" tests/retiro-prueba-muestra.bats'`
  (debe fallar `not ok 1`). Restaurar enseguida: `git checkout HEAD -- scripts/retiro-prueba.sh`.
- Verde (tras el cambio de código): `bash $S/verificar.sh tenant-volcado-prueba-r5 4 '~/bin/carga-segura tenant-volcado-prueba-r5-t4 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats'` → 0 (mismo comando literal que el rojo).
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r5 4 '~/bin/carga-segura tenant-volcado-prueba-r5-t4 -- shellcheck -x scripts/retiro-prueba.sh'` → 0.
- Verde, aislamiento (los tres archivos tocados son del carril): `bash $S/verificar.sh tenant-volcado-prueba-r5 4 '~/bin/carga-segura tenant-volcado-prueba-r5-t4c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'` → 0.
- `git diff --name-only` antes del commit: exactamente esos tres archivos; los `.bats` solo con líneas agregadas.
- Commit: `git -c core.fsmonitor=false commit --only -m "retiro: la prueba exige el bucket hefesto-retiro y las bases wordpress y odoo sin dumps ni datadirs ocultos, y borra trabajo/ apenas pasa la compuerta (crítica de Codex)" -- scripts/retiro-prueba.sh tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats`.

## Final

```
bash $S/verificar.sh tenant-volcado-prueba-r5 final '~/bin/carga-segura tenant-volcado-prueba-r5-final -- red-team-fuzzer .'
bash $S/verificar.sh tenant-volcado-prueba-r5 final '~/bin/carga-segura tenant-volcado-prueba-r5-final -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh tenant-volcado-prueba-r5 final '~/bin/carga-segura tenant-volcado-prueba-r5-final -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'
```

- Por qué siguen los dos escáneres pese a la regla del 2-dic: los exige el flujo del CLAUDE.md global (verificación local
  paso 4); corren envueltos en carga-segura, un trabajo a la vez; universal-pattern-detector no analiza nada aquí y su
  verde no cuenta como evidencia (la evidencia es el shellcheck).
- El constructor y el guion solo corren los tres comandos locales de arriba (envueltos en `carga-segura`), nunca
  `gh pr checks`, `gh run` ni el final remoto.
- Los bats afectados se corren en local en sus tareas (`t1b`, `t1c`, `t3b`, `t4c`); la suite bats completa (incluidos
  `retiro-llavero` y `estructura`), `make shellcheck` y `make secretos` del repo entero los corre el CI del PR.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto después de empujar la rama y abrir el PR. **El guion del ejecutor no lo corre** (no está en
ningún bloque `guion`) y `construir-b.py` no lo ve:

```
bash $S/verificar.sh tenant-volcado-prueba-r5 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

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
- **(c) Prohibido editar `verificacion.txt` a mano**; solo `verificar.sh tenant-volcado-prueba-r5 …` lo escribe (de solo anexar).
- **(d)** Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin: no tocarlo, escribir `bloqueo.md` y parar.
- **(e)** Prohibido `gh pr checks`, `gh run` y todo el final remoto (lo corre el arquitecto tras empujar y abrir el PR).
- **Salida por bloqueo:** si algo exige romper una de estas reglas, parar y escribir
  `.superpowers/minimax/tenant-volcado-prueba-r5/bloqueo.md` (tarea, comando, salida exacta, regla) **sin commitearlo**
  (`.superpowers/` está ignorado por `.gitignore:12` y `tests/gitignore.bats` falla si se rastrea; nunca `git add -f` bajo
  `.superpowers/`), y parar. En opción B, `construir-b.py` se detiene en el bloque que falla y no sigue con ningún otro: el registro en `reporte.md` y la reanudación los hace el arquitecto antes de una nueva ejecución.


Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic): «skipping» no vale para ninguno.

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-tenant-volcado tenant-volcado-prueba-r5`
en el orden exacto de la cabecera r3/r4. No hay bloques `codigo`: las Tareas 1–3 ya están en HEAD `b7a753f`; la línea
23 del test de aislamiento (Tarea 3) y los tests y el cambio de código de la Tarea 4 (texto literal del plan) los
escriben bloques shell deterministas. Los avisos «si un rojo no sale así,
anótalo en reporte.md» se cumplen leyendo el último bloque de `verificacion.txt` (solo lectura) y anexando a `reporte.md`.

```guion tarea=0 fase=shell
make hooks
test "$(git config --get core.hooksPath)" = .githooks
if [ "$(git rev-parse HEAD)" != "$(git rev-parse b7a753f)" ]; then
  echo "HEAD no es b7a753f (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=0 fase=shell
f=.superpowers/minimax/tenant-volcado-prueba-r2/bloqueo.md
if git ls-files --error-unmatch -- "$f" > /dev/null 2>&1; then
  test -z "$(git diff --cached --name-only)" || exit 1
  git rm --cached -q -- "$f"
  test "$(git diff --cached --name-only)" = "$f" || exit 1
  git -c core.fsmonitor=false commit -m "chore: saca del índice el bloqueo.md de prueba-r2 (.superpowers está ignorado; lo exige tests/gitignore.bats)"
fi
test -z "$(git -c core.excludesFile=/dev/null ls-files -ci --exclude-standard)"
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
restaurar_t1() {
  if [ -e scripts/retiro-prueba.sh.fuera ]; then mv scripts/retiro-prueba.sh.fuera scripts/retiro-prueba.sh; fi
  git checkout HEAD -- tests/stubs/retiro-rclone
}
trap restaurar_t1 EXIT
mv scripts/retiro-prueba.sh scripts/retiro-prueba.sh.fuera
git checkout 911067d -- tests/stubs/retiro-rclone
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'
mv scripts/retiro-prueba.sh.fuera scripts/retiro-prueba.sh
git checkout HEAD -- tests/stubs/retiro-rclone
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
trap 'git checkout HEAD -- tests/stubs/retiro-rclone' EXIT
git checkout 911067d -- tests/stubs/retiro-rclone
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t1d -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'
git checkout HEAD -- tests/stubs/retiro-rclone
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *descarga_fallida* ]]; then
  printf '%s\n' "- Tarea 1, rojo t1d: la salida no contiene descarga_fallida (falló por otra causa; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=1 fase=shell
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 1 '~/bin/carga-segura tenant-volcado-prueba-r5-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 1 '~/bin/carga-segura tenant-volcado-prueba-r5-t1 -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 1 '~/bin/carga-segura tenant-volcado-prueba-r5-t1b -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-volcado.bats'
usuarios=$(grep -l 'preparar_retiro' tests/*.bats | grep -v '^tests/retiro-prueba' | LC_ALL=C sort | tr '\n' ' ')
if [ "$usuarios" != "tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats " ]; then
  echo "usuarios de preparar_retiro distintos de t1b+t1c (hay que sumarlos a t1c y re-sellar): $usuarios"
  exit 1
fi
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 1 '~/bin/carga-segura tenant-volcado-prueba-r5-t1c -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
trap 'git checkout HEAD -- scripts/retiro-prueba.sh' EXIT
git checkout 2aef3c1 -- scripts/retiro-prueba.sh
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 2 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'
git checkout HEAD -- scripts/retiro-prueba.sh
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 2 '~/bin/carga-segura tenant-volcado-prueba-r5-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 2 '~/bin/carga-segura tenant-volcado-prueba-r5-t2 -- shellcheck -x scripts/retiro-prueba.sh'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=3 fase=shell
if ! git diff --quiet HEAD -- tests/retiro-prueba-aislamiento.bats; then
  echo "tests/retiro-prueba-aislamiento.bats ya tiene ediciones respecto de HEAD"
  exit 1
fi
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
otras=$(printf '%s\n' "$b" | awk '/^not ok [2-9]/{c++} END{print c+0}')
if [[ $b != *"not ok 1 "* || $otras != 0 ]]; then
  printf '%s\n' "- Tarea 3, rojo t3: no falló solo la prueba 1 (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=3 fase=shell
python3 - <<'PY'
p = "tests/retiro-prueba-aislamiento.bats"
lineas = open(p, encoding="utf-8").read().split("\n")
vieja = '@test "aislamiento: ningún archivo del carril ni la sección del README referencia systemd de usuario, %h/, /home/cesar, ~/.config/hefesto ni carga-segura" {'
nueva = '@test "aislamiento: ningún archivo del carril ni la sección del README referencia rutas ni servicios del Xeon" {'
if lineas[22] == vieja:
    lineas[22] = nueva
    open(p, "w", encoding="utf-8").write("\n".join(lineas))
elif lineas[22] != nueva:
    raise SystemExit("la línea 23 no es el título viejo ni el nuevo: " + lineas[22])
PY
git diff --stat -- tests/retiro-prueba-aislamiento.bats | grep -qF '1 insertion(+), 1 deletion(-)'
test "$(git diff --name-only)" = tests/retiro-prueba-aislamiento.bats
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 3 '~/bin/carga-segura tenant-volcado-prueba-r5-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 3 '~/bin/carga-segura tenant-volcado-prueba-r5-t3b -- env PATH=/usr/bin:$PATH bats tests/documentacion-desfasada.bats tests/gitignore.bats'
```

```guion tarea=3 fase=shell
trap 'git checkout -- tests/retiro-prueba-ayudante.bash' EXIT
printf '# %s\n' "carga-""segura" >> tests/retiro-prueba-ayudante.bash
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t3c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'
git checkout -- tests/retiro-prueba-ayudante.bash
trap - EXIT
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
otras=$(printf '%s\n' "$b" | awk '/^not ok [2-9]/{c++} END{print c+0}')
if [[ $b != *"not ok 1 "* || $otras != 0 ]]; then
  printf '%s\n' "- Tarea 3, rojo de mutación t3c: no falló solo la prueba 1 (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
test "$(git diff --name-only)" = tests/retiro-prueba-aislamiento.bats
test -z "$(git status --short -- . ':!.superpowers' ':!tests/retiro-prueba-aislamiento.bats')"
git -c core.fsmonitor=false commit --only -m "retiro: el título del test de aislamiento ya no contiene los fragmentos que busca" -- tests/retiro-prueba-aislamiento.bats
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=4 fase=shell
if ! grep -qF 'el bucket de la credencial es exactamente hefesto-retiro' tests/retiro-prueba.bats; then
  cat >> tests/retiro-prueba.bats <<'FIN'

@test "prueba: el bucket de la credencial es exactamente hefesto-retiro; otro bucket válido → sin_credencial sin tocar R2" {
  sed -i 's|^RETIRO_R2_BUCKET=.*|RETIRO_R2_BUCKET=otro-bucket|' "$RETIRO_PRUEBA_RUN/r2.env"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=sin_credencial' ]
  [ ! -d "$STUB_DIR/rclone" ]
}

@test "prueba: las bases son exactamente wordpress y odoo, y una base ausente no tiene dump ni datadir en el volcado" {
  M="$STUB_R2/$PREF/manifiesto.json"
  cp "$M" "$BATS_TEST_TMPDIR/m.bueno"
  for f in '.contenido.bases = []' '.contenido.bases |= .[:1]' '.contenido.bases |= [.[0], .[0]]' \
    '.contenido.bases += [.contenido.bases[0]]'; do
    jq -c "$f" "$BATS_TEST_TMPDIR/m.bueno" > "$M"
    run "$S" probar acme "$FECHA"
    [ "$output" = 'PRUEBA_FALLA id=acme motivo=manifiesto_invalido' ] || { echo "aceptó [$f]: $output"; return 1; }
  done
  cp "$BATS_TEST_TMPDIR/m.bueno" "$M"
  X="$BATS_TEST_TMPDIR/armado"
  FILTRO='.contenido.bases = [{nombre: "wordpress", modo: "dump", bytes: 21}, {nombre: "odoo", modo: "ausente", bytes: 0}] | .contenido.volumenes = []'
  # a) odoo «ausente», pero el volcado trae su datadir (fuera de la comparación de volúmenes) → base_ilegible.
  mkdir -p "$X/dumps" "$X/archivos/odoodb"
  printf -- '-- MariaDB dump de wp' > "$X/dumps/wordpress.sql"
  printf 'PG_VERSION crudo\n' > "$X/archivos/odoodb/PG_VERSION"
  rearmar_volcado "$X" "$FILTRO"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=base_ilegible' ]
  # b) odoo «ausente», pero el volcado trae dumps/odoo.dump → base_ilegible.
  rm -rf "$X/archivos"
  printf 'PGDMP dump de odoo\n' > "$X/dumps/odoo.dump"
  rearmar_volcado "$X" "$FILTRO"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=base_ilegible' ]
  # c) wordpress «dump», pero el volcado también trae su datadir → base_ilegible.
  rm "$X/dumps/odoo.dump"
  mkdir -p "$X/archivos/wpdb"
  printf 'ibdata crudo\n' > "$X/archivos/wpdb/ibdata1"
  rearmar_volcado "$X" "$FILTRO"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=base_ilegible' ]
  # d) sin dump ni datadir de odoo y sin datadir de wordpress: pasa.
  rm -rf "$X/archivos"
  rearmar_volcado "$X" "$FILTRO"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "prueba: los restos de una corrida cortada en trabajo/ se borran aunque la prueba se omita, falle antes de descargar o el uso sea inválido" {
  mkdir -p "$RETIRO_PRUEBA_RUN/trabajo"
  printf 'x' > "$RETIRO_PRUEBA_RUN/trabajo/volcado.tar.zst.age"
  mv "$RETIRO_PRUEBA_RUN/identidad" "$BATS_TEST_TMPDIR/identidad.fuera"
  run "$S" probar acme "$FECHA"
  [ "$status" -eq 0 ]
  [ "$output" = 'PRUEBA_OMITIDA motivo=sin_identidad' ]
  [ ! -e "$RETIRO_PRUEBA_RUN/trabajo" ]
  mkdir -p "$RETIRO_PRUEBA_RUN/trabajo"
  printf 'x' > "$RETIRO_PRUEBA_RUN/trabajo/volcado.tar.zst.age"
  cp "$BATS_TEST_TMPDIR/identidad.fuera" "$RETIRO_PRUEBA_RUN/identidad"
  chmod 0600 "$RETIRO_PRUEBA_RUN/identidad"
  chmod 0644 "$RETIRO_PRUEBA_RUN/r2.env"
  run "$S" probar acme "$FECHA"
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=sin_credencial' ]
  [ ! -e "$RETIRO_PRUEBA_RUN/trabajo" ]
  mkdir -p "$RETIRO_PRUEBA_RUN/trabajo"
  run "$S" probar acme
  [ "$status" -eq 2 ]
  [ ! -e "$RETIRO_PRUEBA_RUN/trabajo" ]
}
FIN
fi
if ! grep -qF 'con argumentos válidos la orden existe' tests/retiro-prueba-muestra.bats; then
  cat >> tests/retiro-prueba-muestra.bats <<'FIN'

@test "muestra: con argumentos válidos la orden existe (no sale 2)" {
  RETIRO_PRUEBA_SEMILLA=0 run "$S" muestra 1
  [ "$status" -ne 2 ]
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
}

@test "muestra: los restos de una corrida cortada en trabajo/ se borran aunque la muestra se omita" {
  mkdir -p "$RETIRO_PRUEBA_RUN/trabajo"
  printf 'x' > "$RETIRO_PRUEBA_RUN/trabajo/volcado.tar.zst.age"
  mv "$RETIRO_PRUEBA_RUN/identidad" "$BATS_TEST_TMPDIR/identidad.fuera"
  run "$S" muestra 1
  [ "$status" -eq 0 ]
  [ "$output" = 'MUESTRA_OMITIDA motivo=sin_identidad' ]
  [ ! -e "$RETIRO_PRUEBA_RUN/trabajo" ]
}
FIN
fi
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "tests/retiro-prueba-muestra.bats tests/retiro-prueba.bats "
git diff --numstat -- tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats | awk '$2 != 0 {exit 1}'
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 4 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t4 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats'
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
fallas=$(printf '%s\n' "$b" | awk '/^not ok /')
nf=$(printf '%s\n' "$fallas" | awk 'NF{c++} END{print c+0}')
esperado=1
for t in 'el bucket de la credencial es exactamente' 'las bases son exactamente wordpress y odoo' \
  'se borran aunque la prueba se omita' 'se borran aunque la muestra se omita'; do
  if [[ $fallas != *"$t"* ]]; then esperado=0; fi
done
if [[ $fallas == *'orden existe'* || $nf != 4 ]]; then esperado=0; fi
if [[ $esperado != 1 ]]; then
  printf '%s\n' "- Tarea 4, rojo t4: no fallaron exactamente los cuatro @test nuevos de bucket, bases y restos (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=4 fase=shell
trap 'git checkout HEAD -- scripts/retiro-prueba.sh' EXIT
git checkout 2aef3c1 -- scripts/retiro-prueba.sh
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 4 --rojo '~/bin/carga-segura tenant-volcado-prueba-r5-t4b -- env PATH=/usr/bin:$PATH bats -f "orden existe" tests/retiro-prueba-muestra.bats'
git checkout HEAD -- scripts/retiro-prueba.sh
trap - EXIT
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *"not ok 1 "* ]]; then
  printf '%s\n' "- Tarea 4, rojo de mutación t4b: «la orden existe» no falló con el script de 2aef3c1 (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "tests/retiro-prueba-muestra.bats tests/retiro-prueba.bats "
```

```guion tarea=4 fase=shell
python3 - <<'PY'
p = "scripts/retiro-prueba.sh"
t = open(p, encoding="utf-8").read()
cambios = [
    (r'''  [[ $R2R_BUCKET =~ ^[a-z0-9][a-z0-9-]{1,61}[a-z0-9]$ ]]
}
''', r'''  [[ $R2R_BUCKET =~ ^[a-z0-9][a-z0-9-]{1,61}[a-z0-9]$ ]] || return 1
  # Solo el bucket de retiro: una credencial válida de otro bucket no se usa.
  [[ $R2R_BUCKET == hefesto-retiro ]]
}
'''),
    (r'''    and (.bytes | type == "number" and . >= 0)))
  and (.contenido.volumenes | type == "array" and all(.[];
''', r'''    and (.bytes | type == "number" and . >= 0)))
  and (.contenido.bases | map(.nombre) | sort == ["odoo", "wordpress"])
  and (.contenido.volumenes | type == "array" and all(.[];
'''),
    (r'''  # Bases: ausente con 0 bytes; dump con su tamaño y cabecera; datadir con sus bytes (y PG_VERSION para odoo).
  printf '%s' "$tv" | jq -e --slurpfile m "$m" '. as $t | all($m[0].contenido.bases[];
      if .modo == "ausente" then .bytes == 0
      elif .modo == "dump" then $t.dumps[if .nombre == "wordpress" then "wordpress.sql" else "odoo.dump" end] == .bytes
      else $t.datadir[if .nombre == "wordpress" then "wpdb" else "odoodb" end] == .bytes
        and (.nombre == "wordpress" or $t.pg_version)
      end)' > /dev/null 2>&1 || falla base_ilegible
''', r'''  # Bases: ausente con 0 bytes, sin dump y sin datadir en el volcado; dump con su tamaño y cabecera y sin datadir
  # (el productor lo excluye); datadir con sus bytes (y PG_VERSION para odoo).
  printf '%s' "$tv" | jq -e --slurpfile m "$m" '. as $t | all($m[0].contenido.bases[];
      (if .nombre == "wordpress" then "wordpress.sql" else "odoo.dump" end) as $d
      | (if .nombre == "wordpress" then "wpdb" else "odoodb" end) as $dd
      | if .modo == "ausente" then .bytes == 0 and $t.dumps[$d] == null and $t.datadir[$dd] == 0
        elif .modo == "dump" then $t.dumps[$d] == .bytes and $t.datadir[$dd] == 0
        else $t.datadir[$dd] == .bytes and (.nombre == "wordpress" or $t.pg_version)
        end)' > /dev/null 2>&1 || falla base_ilegible
'''),
    (r'''  rm -rf -- "$TRABAJO"
  trap 'rm -rf -- "$TRABAJO"' EXIT
  trap 'exit 1' INT TERM HUP
  mkdir -m 0700 -- "$TRABAJO"
''', r'''  mkdir -m 0700 -- "$TRABAJO"
'''),
    (r'''host_permitido || { echo host_no_permitido; exit 3; }
(($# >= 1)) || uso
''', r'''host_permitido || { echo host_no_permitido; exit 3; }
# Restos de una corrida cortada (p. ej. por SIGKILL): se borran antes de cualquier otra salida, y otra vez al salir.
rm -rf -- "$TRABAJO"
trap 'rm -rf -- "$TRABAJO"' EXIT
trap 'exit 1' INT TERM HUP
(($# >= 1)) || uso
'''),
]
for viejo, nuevo in cambios:
    if t.count(viejo) == 1:
        t = t.replace(viejo, nuevo)
    elif viejo in t or nuevo not in t:
        raise SystemExit("scripts/retiro-prueba.sh no tiene el texto esperado:\n" + viejo)
open(p, "w", encoding="utf-8").write(t)
PY
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "scripts/retiro-prueba.sh tests/retiro-prueba-muestra.bats tests/retiro-prueba.bats "
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 4 '~/bin/carga-segura tenant-volcado-prueba-r5-t4 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats'
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 4 '~/bin/carga-segura tenant-volcado-prueba-r5-t4 -- shellcheck -x scripts/retiro-prueba.sh'
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 4 '~/bin/carga-segura tenant-volcado-prueba-r5-t4c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'
test -z "$(git status --short -- . ':!.superpowers' ':!scripts/retiro-prueba.sh' ':!tests/retiro-prueba.bats' ':!tests/retiro-prueba-muestra.bats')"
git -c core.fsmonitor=false commit --only -m "retiro: la prueba exige el bucket hefesto-retiro y las bases wordpress y odoo sin dumps ni datadirs ocultos, y borra trabajo/ apenas pasa la compuerta (crítica de Codex)" -- scripts/retiro-prueba.sh tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 final '~/bin/carga-segura tenant-volcado-prueba-r5-final -- red-team-fuzzer .'
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 final '~/bin/carga-segura tenant-volcado-prueba-r5-final -- universal-pattern-detector --with-semgrep .'
~/bin/carga-segura tenant-volcado-prueba-r5-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r5 final '~/bin/carga-segura tenant-volcado-prueba-r5-final -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count b7a753f..HEAD)" = 3
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Codex en solo lectura en `minimax/tenant-volcado-prueba-r5/critica-codex-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de tenant-volcado-prueba-r5 (2026-12-04 03:17, codex exec read-only; excepción Brain 4-dic: agy sin sesión)
>
> 1. `.superpowers/minimax/tenant-volcado-prueba-r5/plan.md:31`: indica `b7a753f + 2 commits`, pero la Tarea 0b añade un tercer commit y el guion exige `rev-list ... = 3` en la línea 1433. Corrección exacta: sustituir por «Al cierre, HEAD = `b7a753f` + 3 commits: baja del índice de `bloqueo.md`, título de la Tarea 3 y Tarea 4».
>
> 2. `.superpowers/minimax/tenant-volcado-prueba-r5/plan.md:1068-1071`: exige continuar con tareas independientes y actualizar `reporte.md`/el último commit tras un bloqueo, pero `construir-b.py` termina inmediatamente cuando un bloque shell devuelve ≠0. Corrección exacta: indicar que, en opción B, el constructor se detiene en el bloque fallido y no continúa; el registro posterior debe hacerlo el arquitecto antes de una nueva ejecución.
>
> VEREDICTO: OBJECIONES

Respuesta del arquitecto: 1 incorporada: el cierre dice b7a753f + 3 commits (Tarea 0b, título de la Tarea 3 y Tarea 4), igual que el guion. 2 incorporada: en opción B el constructor se detiene en el bloque que falla; el registro y la reanudación los hace el arquitecto.

## Fuera de alcance
- Pendiente conocido, sin decisión en este carril (va al reporte): un directorio de primer nivel de `archivos/` cuyo nombre
  escape `tar -tv --quoting-style=escape` (no ASCII fuera de una locale UTF-8, barra invertida, caracteres de control) daría
  un falso `volumen_distinto` (falla cerrado; los espacios no parten el nombre: ver la respuesta a la objeción 5). Slug de
  seguimiento: `tenant-volcado-prueba-tar-nombres`.
- Pendiente conocido: el `rclone` real deja un `*.partial` (cifrado) en `trabajo/` que el test `trabajo.vista` solo valida
  contra el stub.
- Los `.bats` siguen congelados salvo la línea 23 del test de aislamiento (Tarea 3) y los cinco `@test` que la Tarea 4
  agrega al final de `tests/retiro-prueba.bats` y `tests/retiro-prueba-muestra.bats`. El caso `'borrar acme'` de «prueba:
  argumentos inválidos → 2» queda como está (una orden desconocida sale 2, que es lo correcto): con la Tarea 4, «muestra:
  con argumentos válidos la orden existe» prueba que `muestra` existe.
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
