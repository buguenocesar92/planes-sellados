# Plan tenant-volcado-prueba-r6: re-evidencia de la prueba de descifrado de los volcados de retiro, más la referencia al plan que el README perdió

> **r6 (4-dic): re-evidencia; el único cambio es la Tarea 5 (una línea de `README.md`, solo documentación): un solo commit.**
> El CI del PR Hefesto-spa/infra-contabo#83 (run `47281155211`, job «Tests (bats)») falla en **un solo test**:
> `README: contrato del retiro, Bucket Lock, ciclo de vida, llavero, Ley 21.719, IC-09 y qué borra backups-purge`
> (`tests/retiro-no-interferencia.bats:78-85`) con `falta en README: tenant-volcado-prueba`. Causa: `b7a753f` (Tarea 3)
> reescribió la frase de `README.md:1086-1087` y con la parte del Xeon (bien sacada: la prueba ahora corre en el VPS
> desechable, y `tests/retiro-prueba-aislamiento.bats` prohíbe nombrar el Xeon en la sección del carril) se llevó también
> la referencia `(plan \`tenant-volcado-prueba\`)`, que ese test exige en todo el README.
> **Defecto propio del plan (r2–r5):** la Tarea 3 reescribía el README, pero ningún verde corría
> `tests/retiro-no-interferencia.bats` (el `t3b` solo corría `tests/documentacion-desfasada.bats` y `tests/gitignore.bats`),
> así que la regresión llegó al CI. r6 lo corrige en la Tarea 5 con un verde que corre ese archivo entero y, filtrados a
> sus tests `README: …`, todos los `.bats` que buscan en `README.md` textos del retiro o de tenants
> (`tests/tenants-host.bats`, `tests/separacion-entidades.bats`, `tests/respaldos-rol.bats`).
> - **HEAD esperado: `4800e4f`** (rama `feature/tenant-volcado-retiro`, PR #83 con base `main`). Si al empezar HEAD no es
>   `4800e4f`: `git log --oneline -5` y salida 1 (bloqueo.md, PARA). Al cerrar, HEAD = `4800e4f` + 1 commit
>   (`git rev-list --count 4800e4f..HEAD` = 1, el de la Tarea 5, que solo toca `README.md`).
> - `main` ya tiene `452f029e` (de #78): este plan **no** mezcla `main` en la rama ni rebasa; si el PR queda en conflicto,
>   lo resuelve el arquitecto aparte.
> - Commits del carril sobre la base `911067d` y a qué tarea pertenecen (ya hechos, ninguno se repite):
>   `2aef3c1` Tarea 1 · `59801b0` Tarea 2 · `b7a753f` Tarea 3 (README y test de aislamiento) · `36b72dc` Tarea 0b (baja
>   del índice del `bloqueo.md` de r2) · `ca4d775` Tarea 3 (título del test de aislamiento) · `4800e4f` Tarea 4.
> - **Sellado antes de construir; base de la revisión: `911067d`** (anterior a todo el carril). El arquitecto sella con
>   `ARQ_CRITICA_PLAN=0 bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-tenant-volcado tenant-volcado-prueba-r6 911067d`
>   (o a mano tras `sellar`: `git rev-parse 911067d > "$STATE/base.txt"`) y comprueba que el estado de
>   `tenant-volcado-prueba-r6` tenga `plan.md` y `base.txt`. Así `revisar` ve el diff completo del carril (7 commits con el
>   de la Tarea 5). El constructor no toca `base.txt`.
> - **Rojos:** con los tests en HEAD, SOLO los archivos de implementación de la tarea vuelven a la versión del **padre de
>   su commit** (`git checkout <padre> -- <archivos>`), como en r5/r4: Tarea 1, `scripts/retiro-prueba.sh` fuera del árbol
>   y `tests/stubs/retiro-rclone` en `911067d` (padre de `2aef3c1`); Tarea 2, `scripts/retiro-prueba.sh` en `2aef3c1`
>   (padre de `59801b0`); Tarea 3, `tests/retiro-prueba-aislamiento.bats` en `36b72dc` (padre de `ca4d775`: el título
>   viejo); Tarea 4, `scripts/retiro-prueba.sh` en `ca4d775` (padre de `4800e4f`) y, para la mutación, en `2aef3c1`.
>   `verificar.sh … N --rojo` y `git checkout HEAD -- <archivos>` en el mismo bloque, con `trap`. Árbol limpio después de
>   cada bloque. Nunca se commitea el estado de un padre.
> - **Tarea 0b** (ya commiteada en `36b72dc`, una baja del índice): su re-evidencia es solo que
>   `git -c core.excludesFile=/dev/null ls-files -ci --exclude-standard` sale vacío y que nada de `.superpowers/` está
>   rastreado (bloque 0 del guion); el verde `t3b` corre `tests/gitignore.bats` entero.
> - Verdes y comandos: los mismos de r5, literales, con el slug `tenant-volcado-prueba-r6` y los nombres de carga-segura
>   con `-r6-`. La Tarea 5 corre después del rojo y los verdes de las Tareas 1–4, que quedan registrados sobre `4800e4f`.
> - **Constructor (opción B, 4-dic):** `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-tenant-volcado tenant-volcado-prueba-r6`
>   (el script corre los bloques de «Guion del ejecutor (opción B)»; no hay bloques `codigo`; nunca MiniMax). Con la
>   opción B, las reglas de abajo para el «constructor» (esperas de carga-segura, timeouts, bloqueo.md y PARAR, bloque
>   VERIFICAR abierto, anotar en reporte.md los rojos que no salen así) las cumplen el guion y `construir-b.py`; siguen
>   vigentes. Un bloque que sale ≠ 0 escribe bloqueo.md y para; el registro y la reanudación los hace el arquitecto.
> - Antes de cada `verificar.sh`, fuera de él: `~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true`.
> - Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: bloqueo.md con la línea y PARA.
> - **No** se borra ni se toca ningún `verificacion.txt`, espejo, `reporte.md`, `bloqueo.md` ni `revision-*.md` de r5 ni
>   de los slugs anteriores.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

El diseño del carril (Diagnóstico, Decisiones, Contrato de salida y regla de los simulados) es el de r5, sin cambios; se
copia abajo tal cual como contexto. El texto completo de los tests y del cambio de código de las Tareas 1–4 está en HEAD
y en el plan sellado de r5 (`.superpowers/minimax/tenant-volcado-prueba-r5/plan.md`); r6 no lo reescribe. La línea
«`README.md:1087` dice que la prueba corre en el Xeon» del Diagnóstico describe la base `911067d`.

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

## Tarea 0b: `bloqueo.md` de r2 fuera del índice (r6: solo re-evidencia)

Ya commiteada en `36b72dc`. Comprobación (bloque 0 del guion, sin `verificar.sh`):
`test -z "$(git -c core.excludesFile=/dev/null ls-files -ci --exclude-standard)"` y `test -z "$(git ls-files -- .superpowers)"`.
El verde `t3b` de la Tarea 3 corre `tests/gitignore.bats` completo.

## Tarea 1: `scripts/retiro-prueba.sh probar`, ayudante de tests y descarga en el stub (r6: re-evidencia)

Implementada en `2aef3c1` (ver r5, Tarea 1). Sin cambios ni commit en r6.

Verificación:
- Rojo (script fuera del árbol y el stub en `911067d`; tests en HEAD; restaurar en el mismo bloque):
  `mv scripts/retiro-prueba.sh scripts/retiro-prueba.sh.fuera && git checkout 911067d -- tests/stubs/retiro-rclone`, luego
  `bash $S/verificar.sh tenant-volcado-prueba-r6 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'`,
  y `mv scripts/retiro-prueba.sh.fuera scripts/retiro-prueba.sh && git checkout HEAD -- tests/stubs/retiro-rclone`.
- Rojo del stub (script en HEAD, SOLO el stub en `911067d`):
  `bash $S/verificar.sh tenant-volcado-prueba-r6 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t1d -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'`.
  Debe fallar con `descarga_fallida` en la salida (si no, se anota en reporte.md). Restaurar: `git checkout HEAD -- tests/stubs/retiro-rclone`.
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r6 1 '~/bin/carga-segura tenant-volcado-prueba-r6-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'` → 0.
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r6 1 '~/bin/carga-segura tenant-volcado-prueba-r6-t1 -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'` → 0.
- Verde, regresión del stub: `bash $S/verificar.sh tenant-volcado-prueba-r6 1 '~/bin/carga-segura tenant-volcado-prueba-r6-t1b -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-volcado.bats'` → 0.
- Comprobación previa a `t1c` (igual que r5): los usuarios de `preparar_retiro` fuera de `retiro-prueba*` son exactamente
  los cuatro archivos de `t1b` + `t1c`.
- Verde, regresión del stub en el resto de sus usuarios: `bash $S/verificar.sh tenant-volcado-prueba-r6 1 '~/bin/carga-segura tenant-volcado-prueba-r6-t1c -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats'` → 0.

## Tarea 2: `muestra`, resumen y aviso de estado (r6: re-evidencia)

Implementada en `59801b0` (ver r5, Tarea 2). Sin cambios ni commit en r6.

Verificación:
- Rojo (`scripts/retiro-prueba.sh` en `2aef3c1`, solo `probar`; tests en HEAD; restaurar con `git checkout HEAD -- scripts/retiro-prueba.sh`):
  `bash $S/verificar.sh tenant-volcado-prueba-r6 2 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'`
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r6 2 '~/bin/carga-segura tenant-volcado-prueba-r6-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'` → 0.
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r6 2 '~/bin/carga-segura tenant-volcado-prueba-r6-t2 -- shellcheck -x scripts/retiro-prueba.sh'` → 0.

## Tarea 3: aislamiento del carril y README (r6: re-evidencia)

Implementada en `b7a753f` (README y test) y `ca4d775` (título de la prueba 1). Sin cambios ni commit en r6.

Verificación:
- Rojo (el test de aislamiento en `36b72dc`, con el título viejo que contiene los fragmentos que busca; README y el resto
  en HEAD): `git checkout 36b72dc -- tests/retiro-prueba-aislamiento.bats` (diff contra HEAD: `1 insertion(+), 1 deletion(-)`), luego
  `bash $S/verificar.sh tenant-volcado-prueba-r6 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'`
  (debe fallar solo la prueba 1; si no, reporte.md). Restaurar: `git checkout HEAD -- tests/retiro-prueba-aislamiento.bats`.
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r6 3 '~/bin/carga-segura tenant-volcado-prueba-r6-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'` → 0.
- Verde, tests que vigilan el README y el índice: `bash $S/verificar.sh tenant-volcado-prueba-r6 3 '~/bin/carga-segura tenant-volcado-prueba-r6-t3b -- env PATH=/usr/bin:$PATH bats tests/documentacion-desfasada.bats tests/gitignore.bats'` → 0.
  (En r6 este verde sigue sin cubrir `tests/retiro-no-interferencia.bats`, que en HEAD falla: lo cubre la Tarea 5.)
- Rojo de mutación (después de los verdes, sin commitear): `printf '# %s\n' "carga-""segura" >> tests/retiro-prueba-ayudante.bash`, luego
  `bash $S/verificar.sh tenant-volcado-prueba-r6 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t3c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'`
  (debe fallar solo la prueba 1). Restaurar: `git checkout -- tests/retiro-prueba-ayudante.bash`.

## Tarea 4: endurecimiento tras la crítica de Codex (r6: re-evidencia)

Implementada en `4800e4f` (ver r5, Tarea 4). Sin cambios ni commit en r6.

Verificación:
- Rojo (`scripts/retiro-prueba.sh` en `ca4d775`, el padre; tests en HEAD, con los cinco `@test` agregados):
  `bash $S/verificar.sh tenant-volcado-prueba-r6 4 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t4 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats'`.
  Deben fallar exactamente los cuatro `@test` de bucket, bases y restos (×2); «la orden existe» pasa. Si no, reporte.md.
  Restaurar: `git checkout HEAD -- scripts/retiro-prueba.sh`.
- Rojo de mutación (objeción 1; `scripts/retiro-prueba.sh` en `2aef3c1`, sin `muestra`):
  `bash $S/verificar.sh tenant-volcado-prueba-r6 4 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t4b -- env PATH=/usr/bin:$PATH bats -f "orden existe" tests/retiro-prueba-muestra.bats'`
  (debe fallar `not ok 1`). Restaurar: `git checkout HEAD -- scripts/retiro-prueba.sh`.
- Verde: `bash $S/verificar.sh tenant-volcado-prueba-r6 4 '~/bin/carga-segura tenant-volcado-prueba-r6-t4 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats'` → 0.
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r6 4 '~/bin/carga-segura tenant-volcado-prueba-r6-t4 -- shellcheck -x scripts/retiro-prueba.sh'` → 0.
- Verde, aislamiento: `bash $S/verificar.sh tenant-volcado-prueba-r6 4 '~/bin/carga-segura tenant-volcado-prueba-r6-t4c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'` → 0.

## Tarea 5: el README vuelve a nombrar el plan de la prueba de descifrado (r6, CI de #83)

Archivo: `README.md` (única tarea con cambio; solo documentación, una línea).

Diagnóstico: `tests/retiro-no-interferencia.bats:82` exige el texto `tenant-volcado-prueba` en `README.md`. En `911067d`
estaba en `README.md:1087` («fuera del nodo, en el Xeon, por muestreo (plan `tenant-volcado-prueba`).»); `b7a753f`
reemplazó la frase por la de `README.md:1086-1087` en HEAD y la referencia desapareció (en HEAD,
`grep -cF tenant-volcado-prueba README.md` da 0). La línea a cambiar es la 1087, dentro de `### Volcado de retiro …`,
la que remite a la subsección del VPS desechable.

1. Cambio exacto (y único) de la línea 1087 de `README.md`:

```
  solo en el VPS desechable de restauración (ver «Prueba de descifrado y restauración (VPS desechable)»).
```

   pasa a

```
  solo en el VPS desechable de restauración (plan `tenant-volcado-prueba`; ver «Prueba de descifrado y restauración (VPS desechable)»).
```

   Lo aplica un bloque python que exige que la línea vieja aparezca exactamente una vez (reanudable: si ya está la nueva,
   no hace nada). Después: `git diff --stat -- README.md` dice `1 insertion(+), 1 deletion(-)`, `git diff --name-only HEAD`
   solo `README.md` y `grep -cF tenant-volcado-prueba README.md` = 1.
   Comprobación contra `tests/retiro-prueba-aislamiento.bats`: la línea 1087 queda **fuera** de `seccion_readme` (que
   empieza en `#### Prueba de descifrado y restauración (VPS desechable)`, línea 1108); aun dentro, no contiene ninguno de
   los fragmentos de `fragmentos()` (`systemd --user`, `%h/`, `/home/cesar`, `.config/hefesto`, `carga-segura`), ni
   `en el Xeon, por muestreo` (el `run !` de la prueba 4), ni nombra el Xeon.
2. Rojo, sobre HEAD sin el cambio:
   `bash $S/verificar.sh tenant-volcado-prueba-r6 5 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t5 -- env PATH=/usr/bin:$PATH bats -f "README: contrato del retiro" tests/retiro-no-interferencia.bats'`
   → falla con `falta en README: tenant-volcado-prueba` (si sale por otra causa, reporte.md).
3. Verdes, con el cambio:
   - `bash $S/verificar.sh tenant-volcado-prueba-r6 5 '~/bin/carga-segura tenant-volcado-prueba-r6-t5 -- env PATH=/usr/bin:$PATH bats -f "README: contrato del retiro" tests/retiro-no-interferencia.bats'` → 0 (mismo comando que el rojo).
   - `bash $S/verificar.sh tenant-volcado-prueba-r6 5 '~/bin/carga-segura tenant-volcado-prueba-r6-t5b -- env PATH=/usr/bin:$PATH bats tests/retiro-no-interferencia.bats tests/retiro-prueba-aislamiento.bats tests/documentacion-desfasada.bats'` → 0.
   - Hermanos que buscan en `README.md` textos del retiro o de tenants, filtrados a sus tests `README: …`:
     `bash $S/verificar.sh tenant-volcado-prueba-r6 5 '~/bin/carga-segura tenant-volcado-prueba-r6-t5c -- env PATH=/usr/bin:$PATH bats -f "^README: " tests/tenants-host.bats tests/separacion-entidades.bats tests/respaldos-rol.bats'` → 0.
   Ninguno usa docker ni red: `retiro-no-interferencia.bats` pone un `docker` falso en su `PATH` y stubs de purga;
   `retiro-prueba-aislamiento.bats`, `documentacion-desfasada.bats`, `separacion-entidades.bats` y `respaldos-rol.bats`
   (sin `setup`) solo leen archivos con grep/awk/python; el `setup` de `tenants-host.bats` solo genera llaves locales
   (`ssh-keygen`, `age-keygen`) y sus tests `README: …` no llaman a `ansible-playbook`. Ninguno tiene `setup_file`.
   Los demás `.bats` que leen `README.md` (`multi-servidor`, `nuevo-servidor`, `sondeo-kuma`, `despachador`, `islas-*`,
   `hefesto-pos-validar`, `rotacion-doc`, `runbook-v6`, `vpn-acceso-operacion`, `isla-calify`) buscan textos de otras
   secciones; los corre el CI.
4. Commit: `git -c core.fsmonitor=false commit --only -m "retiro: el README vuelve a nombrar el plan tenant-volcado-prueba en la frase de la prueba de descifrado (lo exige tests/retiro-no-interferencia.bats; se perdió en b7a753f)" -- README.md`.
   Al cierre: `git rev-list --count 4800e4f..HEAD` = 1 y ese commit solo toca `README.md`.

## Final

```
bash $S/verificar.sh tenant-volcado-prueba-r6 final '~/bin/carga-segura tenant-volcado-prueba-r6-final -- red-team-fuzzer .'
bash $S/verificar.sh tenant-volcado-prueba-r6 final '~/bin/carga-segura tenant-volcado-prueba-r6-final -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh tenant-volcado-prueba-r6 final '~/bin/carga-segura tenant-volcado-prueba-r6-final -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'
```

- Los corre el guion, envueltos en carga-segura, un trabajo a la vez. universal-pattern-detector no analiza nada aquí y
  su verde no cuenta como evidencia (la evidencia es el shellcheck). Si un escáner marca algo preexistente fuera de los
  archivos del carril, no se corrige: se anota con archivo:línea.
- El constructor y el guion nunca corren `gh pr checks`, `gh run` ni el final remoto.
- La suite bats completa (incluidos `retiro-llavero` y `estructura`), `make shellcheck` y `make secretos` del repo entero
  los corre el CI del PR.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto después de empujar el commit de la Tarea 5 a `feature/tenant-volcado-retiro` (PR #83 ya abierto;
el comando exige `headRefOid` = HEAD local). **El guion del ejecutor no lo corre** (no está en ningún bloque `guion`) y
`construir-b.py` no lo ve:

```
bash $S/verificar.sh tenant-volcado-prueba-r6 final 'P=83 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto (regla de dev-8e del 3-dic):
«skipping» no vale para ninguno.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-tenant-volcado`. Antes de empezar: HEAD = `4800e4f` y árbol
  limpio (bloque 0 del guion).
- **Sin cambios de código; un solo commit** (Tarea 5, solo `README.md`, con `git -c core.fsmonitor=false commit --only`).
  Los demás cambios al árbol son los `git checkout <padre> -- <archivos>` de cada rojo, el `mv` del rojo de la Tarea 1 y
  la mutación del ayudante de la Tarea 3, restaurados en el mismo bloque. Nunca `git add`, `reset`, `stash`, cambio de
  rama, merge de `main`, push ni PR.
- **Prohibido** exportar, subir o tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO` (ni en comandos, ni en archivos).
- Los comandos de verificación van envueltos en `~/bin/carga-segura`, uno por comando simple; sin anidar; antes de cada
  `verificar.sh`, la espera `~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true`.
- **No editar** ningún `verificacion.txt` a mano, ni este plan, ni nada de r5 o slugs anteriores, ni nada en
  `~/.claude/skills/**`, ni `base.txt`, ni ningún espejo.
- Ninguna unidad, timer, rol, usuario ni tarea de Ansible; no crear nada bajo `/etc/hefesto`, `/run/retiro-prueba` ni
  `~/.config/hefesto`. Nada contra producción: ni `make apply`, `make check`, ssh, docker (ni siquiera local) ni systemctl.
- Sin secretos: no leer `.env`, no descifrar sops, no imprimir tokens.

## Límites del constructor

- **Motor de pruebas: bats** (`env PATH=/usr/bin:$PATH bats <archivo>`, envuelto en `~/bin/carga-segura`). Ningún otro motor.
- **(a) Prohibido** `docker inspect`, `docker exec`, `docker logs`, `docker ps` contra el daemon real, `nsenter` o leer
  `/proc/<pid>/{environ,cmdline}` de procesos ajenos. Este plan no usa contenedores (el `docker` de los tests es un stub).
  No hay `## Docker permitido`.
- **(b) Prohibido** leer variables de entorno de otros procesos, `.env`, sops, `~/.config/hefesto/**` reales,
  `/etc/respaldos/**`, `/etc/hefesto/**`, tokens de `gh`/Cloudflare/R2 o llaves SSH.
- **(c) Prohibido editar `verificacion.txt` a mano**; solo `verificar.sh tenant-volcado-prueba-r6 …` lo escribe (de solo anexar).
- **(d)** Si `verificacion.txt` tiene un bloque VERIFICAR inicio sin su fin: no tocarlo, escribir `bloqueo.md` y parar.
- **(e)** Prohibido `gh pr checks`, `gh run` y todo el final remoto (lo corre el arquitecto).
- **Salida por bloqueo:** si algo exige romper una de estas reglas, parar y escribir
  `.superpowers/minimax/tenant-volcado-prueba-r6/bloqueo.md` (tarea, comando, salida exacta, regla) sin commitearlo
  (`.superpowers/` está ignorado y `tests/gitignore.bats` falla si se rastrea; nunca `git add -f` bajo `.superpowers/`).

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-tenant-volcado tenant-volcado-prueba-r6`.
No hay bloques `codigo`: todo es shell determinista. El único commit es el de la Tarea 5 (una línea del README,
reemplazada por un bloque python que exige la línea vieja exactamente una vez). Cada rojo de las Tareas 1–4 lleva SOLO
los archivos de su tarea a la versión del padre de su commit, con los tests en HEAD, y los restaura en el mismo bloque
(también por `trap` si el bloque se corta). Los avisos «si un rojo no sale así, anótalo en reporte.md» se cumplen
leyendo el último bloque de `verificacion.txt` (solo lectura) y anexando a `reporte.md`.

```guion tarea=0 fase=shell
make hooks
test "$(git config --get core.hooksPath)" = .githooks
if [ "$(git rev-parse HEAD)" != "$(git rev-parse 4800e4f)" ]; then
  echo "HEAD no es 4800e4f (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
git cat-file -e '911067d^{commit}'
test "$(git rev-parse 4800e4f^)" = "$(git rev-parse ca4d775)"
test "$(git rev-parse ca4d775^)" = "$(git rev-parse 36b72dc)"
test "$(git rev-parse 36b72dc^)" = "$(git rev-parse b7a753f)"
test -z "$(git status --short -- . ':!.superpowers')"
test -z "$(git -c core.excludesFile=/dev/null ls-files -ci --exclude-standard)"
test -z "$(git ls-files -- .superpowers)"
if [ -e ".superpowers/minimax/$SLUG/verificacion.txt" ]; then
  echo "ya existe verificacion.txt de $SLUG: no se toca (re-sellar con otro slug)"
  exit 1
fi
```

```guion tarea=1 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
restaurar_t1() {
  if [ -e scripts/retiro-prueba.sh.fuera ]; then mv scripts/retiro-prueba.sh.fuera scripts/retiro-prueba.sh; fi
  git checkout HEAD -- tests/stubs/retiro-rclone
}
trap restaurar_t1 EXIT
mv scripts/retiro-prueba.sh scripts/retiro-prueba.sh.fuera
git checkout 911067d -- tests/stubs/retiro-rclone
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'
mv scripts/retiro-prueba.sh.fuera scripts/retiro-prueba.sh
git checkout HEAD -- tests/stubs/retiro-rclone
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=1 fase=shell
trap 'git checkout HEAD -- tests/stubs/retiro-rclone' EXIT
git checkout 911067d -- tests/stubs/retiro-rclone
test "$(git diff --name-only HEAD)" = tests/stubs/retiro-rclone
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t1d -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'
git checkout HEAD -- tests/stubs/retiro-rclone
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *descarga_fallida* ]]; then
  printf '%s\n' "- Tarea 1, rojo t1d: la salida no contiene descarga_fallida (falló por otra causa; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=1 fase=shell
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 1 '~/bin/carga-segura tenant-volcado-prueba-r6-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 1 '~/bin/carga-segura tenant-volcado-prueba-r6-t1 -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 1 '~/bin/carga-segura tenant-volcado-prueba-r6-t1b -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-volcado.bats'
usuarios=$(grep -l 'preparar_retiro' tests/*.bats | grep -v '^tests/retiro-prueba' | LC_ALL=C sort | tr '\n' ' ')
if [ "$usuarios" != "tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats " ]; then
  echo "usuarios de preparar_retiro distintos de t1b+t1c (hay que sumarlos a t1c y re-sellar): $usuarios"
  exit 1
fi
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 1 '~/bin/carga-segura tenant-volcado-prueba-r6-t1c -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- scripts/retiro-prueba.sh' EXIT
git checkout 2aef3c1 -- scripts/retiro-prueba.sh
test "$(git diff --name-only HEAD)" = scripts/retiro-prueba.sh
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 2 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'
git checkout HEAD -- scripts/retiro-prueba.sh
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=2 fase=shell
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 2 '~/bin/carga-segura tenant-volcado-prueba-r6-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-muestra.bats'
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 2 '~/bin/carga-segura tenant-volcado-prueba-r6-t2 -- shellcheck -x scripts/retiro-prueba.sh'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=3 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- tests/retiro-prueba-aislamiento.bats' EXIT
git checkout 36b72dc -- tests/retiro-prueba-aislamiento.bats
test "$(git diff --name-only HEAD)" = tests/retiro-prueba-aislamiento.bats
git diff --stat HEAD -- tests/retiro-prueba-aislamiento.bats | grep -qF '1 insertion(+), 1 deletion(-)'
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'
git checkout HEAD -- tests/retiro-prueba-aislamiento.bats
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
otras=$(printf '%s\n' "$b" | awk '/^not ok [2-9]/{c++} END{print c+0}')
if [[ $b != *"not ok 1 "* || $otras != 0 ]]; then
  printf '%s\n' "- Tarea 3, rojo t3: no falló solo la prueba 1 (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=3 fase=shell
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 3 '~/bin/carga-segura tenant-volcado-prueba-r6-t3 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 3 '~/bin/carga-segura tenant-volcado-prueba-r6-t3b -- env PATH=/usr/bin:$PATH bats tests/documentacion-desfasada.bats tests/gitignore.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=3 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout -- tests/retiro-prueba-ayudante.bash' EXIT
printf '# %s\n' "carga-""segura" >> tests/retiro-prueba-ayudante.bash
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 3 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t3c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'
git checkout -- tests/retiro-prueba-ayudante.bash
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
otras=$(printf '%s\n' "$b" | awk '/^not ok [2-9]/{c++} END{print c+0}')
if [[ $b != *"not ok 1 "* || $otras != 0 ]]; then
  printf '%s\n' "- Tarea 3, rojo de mutación t3c: no falló solo la prueba 1 (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=4 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- scripts/retiro-prueba.sh' EXIT
git checkout ca4d775 -- scripts/retiro-prueba.sh
test "$(git diff --name-only HEAD)" = scripts/retiro-prueba.sh
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 4 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t4 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats'
git checkout HEAD -- scripts/retiro-prueba.sh
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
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
  printf '%s\n' "- Tarea 4, rojo t4: no fallaron exactamente los cuatro @test de bucket, bases y restos (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=4 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
trap 'git checkout HEAD -- scripts/retiro-prueba.sh' EXIT
git checkout 2aef3c1 -- scripts/retiro-prueba.sh
test "$(git diff --name-only HEAD)" = scripts/retiro-prueba.sh
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 4 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t4b -- env PATH=/usr/bin:$PATH bats -f "orden existe" tests/retiro-prueba-muestra.bats'
git checkout HEAD -- scripts/retiro-prueba.sh
trap - EXIT
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *"not ok 1 "* ]]; then
  printf '%s\n' "- Tarea 4, rojo de mutación t4b: «la orden existe» no falló con el script de 2aef3c1 (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=4 fase=shell
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 4 '~/bin/carga-segura tenant-volcado-prueba-r6-t4 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats tests/retiro-prueba-muestra.bats'
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 4 '~/bin/carga-segura tenant-volcado-prueba-r6-t4 -- shellcheck -x scripts/retiro-prueba.sh'
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 4 '~/bin/carga-segura tenant-volcado-prueba-r6-t4c -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-aislamiento.bats'
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=5 fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
if grep -qF 'tenant-volcado-prueba' README.md; then
  echo "README.md ya nombra tenant-volcado-prueba en HEAD: el rojo no aplica (revisar el plan)"
  exit 1
fi
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 5 --rojo '~/bin/carga-segura tenant-volcado-prueba-r6-t5 -- env PATH=/usr/bin:$PATH bats -f "README: contrato del retiro" tests/retiro-no-interferencia.bats'
test -z "$(git status --short -- . ':!.superpowers')"
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
if [[ $b != *"not ok 1 "* || $b != *'falta en README: tenant-volcado-prueba'* ]]; then
  printf '%s\n' "- Tarea 5, rojo t5: no falló con «falta en README: tenant-volcado-prueba» (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=5 fase=shell
python3 - <<'PY'
p = "README.md"
t = open(p, encoding="utf-8").read()
vieja = "  solo en el VPS desechable de restauración (ver «Prueba de descifrado y restauración (VPS desechable)»).\n"
nueva = "  solo en el VPS desechable de restauración (plan `tenant-volcado-prueba`; ver «Prueba de descifrado y restauración (VPS desechable)»).\n"
if t.count(vieja) == 1 and nueva not in t:
    open(p, "w", encoding="utf-8").write(t.replace(vieja, nueva))
elif not (t.count(nueva) == 1 and vieja not in t):
    raise SystemExit("README.md no tiene la frase esperada exactamente una vez")
PY
test "$(git diff --name-only HEAD)" = README.md
git diff --stat HEAD -- README.md | grep -qF '1 insertion(+), 1 deletion(-)'
test "$(grep -cF 'tenant-volcado-prueba' README.md)" = 1
test "$(sed -n 1087p README.md)" = '  solo en el VPS desechable de restauración (plan `tenant-volcado-prueba`; ver «Prueba de descifrado y restauración (VPS desechable)»).'
```

```guion tarea=5 fase=shell
test "$(git diff --name-only HEAD)" = README.md
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 5 '~/bin/carga-segura tenant-volcado-prueba-r6-t5 -- env PATH=/usr/bin:$PATH bats -f "README: contrato del retiro" tests/retiro-no-interferencia.bats'
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 5 '~/bin/carga-segura tenant-volcado-prueba-r6-t5b -- env PATH=/usr/bin:$PATH bats tests/retiro-no-interferencia.bats tests/retiro-prueba-aislamiento.bats tests/documentacion-desfasada.bats'
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 5 '~/bin/carga-segura tenant-volcado-prueba-r6-t5c -- env PATH=/usr/bin:$PATH bats -f "^README: " tests/tenants-host.bats tests/separacion-entidades.bats tests/respaldos-rol.bats'
test "$(git diff --name-only HEAD)" = README.md
test -z "$(git status --short -- . ':!.superpowers' ':!README.md')"
git -c core.fsmonitor=false commit --only -m "retiro: el README vuelve a nombrar el plan tenant-volcado-prueba en la frase de la prueba de descifrado (lo exige tests/retiro-no-interferencia.bats; se perdió en b7a753f)" -- README.md
test -z "$(git status --short -- . ':!.superpowers')"
```

```guion tarea=final fase=shell
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 final '~/bin/carga-segura tenant-volcado-prueba-r6-final -- red-team-fuzzer .'
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 final '~/bin/carga-segura tenant-volcado-prueba-r6-final -- universal-pattern-detector --with-semgrep .'
~/bin/carga-segura tenant-volcado-prueba-r6-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r6 final '~/bin/carga-segura tenant-volcado-prueba-r6-final -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba-ayudante.bash'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count 4800e4f..HEAD)" = 1
test "$(git rev-parse HEAD^)" = "$(git rev-parse 4800e4f)"
test "$(git diff --name-only 4800e4f HEAD)" = README.md
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/tenant-volcado-prueba-r6/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de tenant-volcado-prueba-r6 (2026-12-04 04:08, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> No encontré defectos reales en el plan de r6. Revisé esto:
>
> - **Comandos de verificación.** Los comandos `verificar.sh` del guion coinciden literalmente con los del cuerpo del plan en todas las tareas (t1, t1d, t1b, t1c, t2, t3, t3b, t3c, t4, t4b, t4c, t5, t5b, t5c y final). El rojo y el primer verde de la Tarea 5 usan el mismo comando.
> - **Rojos.** `verificar.sh --rojo` sale 0 cuando el test falla (`verificar.sh:181-184`), así que esos bloques no cortan el `bash -euo pipefail` de `construir-b.py`.
>   - El rojo de la Tarea 5 fallará por el motivo pedido. `README.md:1087` contiene exactamente la línea vieja, y `tests/retiro-no-interferencia.bats:82` exige `tenant-volcado-prueba`, que hoy no aparece en el README.
>   - Los títulos que busca el rojo t4 existen (`retiro-prueba.bats:252,260,301`, `retiro-prueba-muestra.bats:142,148`).
>   - Los `awk` que leen el último bloque funcionan porque `_con_prefijo` solo antepone texto a las líneas `### VERIFICAR`, no a las `not ok`.
> - **Verdes.** El verde de la Tarea 5 solo pasa con el cambio. La línea nueva queda fuera de `seccion_readme` (que empieza en la 1108) y no contiene `en el Xeon, por muestreo`. `-f "^README: "` encuentra tests reales en los tres archivos hermanos.
> - **Restauraciones.** Cada `git checkout <padre> --` y el `mv` se deshacen en el mismo bloque, con `trap`, y el bloque comprueba `git status` limpio. La mutación de t3c se restaura desde el índice, que es igual a HEAD.
> - **Comprobaciones de partida.** `make hooks` existe (`Makefile:60`). La cadena de padres `4800e4f → ca4d775 → 36b72dc → b7a753f` que comprueba el bloque 0 es coherente con los rojos.
> - **Commit.** Es uno solo (`commit --only -- README.md`), sin atribución a la IA, y el bloque final exige exactamente un commit sobre `4800e4f` que solo toque el README.
> - **Seguridad.** No hay Docker, red, `gh` ni secretos en ningún bloque `guion`. El final remoto queda fuera del guion.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones (crítica de Claude opus; Codex sin cuota hasta 05:48); se sella tal cual.

## Fuera de alcance

- Cualquier cambio de código, de stubs, de tests o de otra parte del README: el único commit de r6 es el de la Tarea 5
  (línea 1087 de `README.md`).
- Mezclar `main` (`452f029e`, de #78) en la rama, rebasar o resolver conflictos del PR #83: lo decide el arquitecto aparte.
- Push, PR o merge desde el guion (el push del commit de la Tarea 5 lo hace el arquitecto antes del final remoto).
- Pendientes conocidos de r5, sin cambios: nombres de primer nivel de `archivos/` que escapen `tar -tv --quoting-style=escape`
  (falso `volumen_distinto`, falla cerrado; slug `tenant-volcado-prueba-tar-nombres`) y el `*.partial` del `rclone` real
  en `trabajo/`, validado solo contra el stub.
- Los `.bats` siguen congelados: r6 no agrega ni edita tests.
- La tarea que invoca el script desde `make restauracion-vps` (carril `restauracion-app-viva`); unidades, timer, usuario,
  rol o tarea en Contabo o en el Xeon; identidad persistente de la prueba; cargar los dumps en bases efímeras; crear el
  token R2 de solo lectura, la identidad `prueba-retiro` y correr `make retiro-reenvolver` (runbook de César).
- Borrar o editar la evidencia de r5 o de slugs anteriores (verificacion.txt, espejos, reportes, bloqueos, revisiones).

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
