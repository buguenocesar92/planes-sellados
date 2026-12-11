# Plan tenant-volcado-retiro: volcado cifrado por tenant a R2 antes de borrar (`tenant-retire-dump`, `tenant-retire-verify`, `tenant-dump-delete`)

> **r3 (2-dic):** el verde de la Tarea 6 salió 1 (`bloqueo.md` de r2) porque dos tests EXISTENTES de `tests/tenants-host.bats`
> (#41 y #60) esperan el estado anterior a la tarea; el plan r2 solo permitía tocar `:765-772`. Esta versión lo autoriza de
> forma acotada (Tarea 6) y excluye del comando local el #10 (visudo-rs del Xeon).
> - Las tareas 1–8 YA están implementadas y commiteadas. Se acreditan con el procedimiento r2 de abajo (rojo con los
>   archivos de implementación de la base, verde en HEAD, comando literal idéntico en ambos; nunca commitear el estado de la base).
> - La base NO cambia: `7415aab87251a625a23fc448afc456d688dd3d8b`.
> - Lo único nuevo respecto de r2 es el contenido de la Tarea 6 (autorización de #41 y #60 y exclusión local de #10) y el Final.

> **r2 (2-dic):** mismo plan, resellado con la verificación remota (regla de César del 2-dic, 02:30), y la
> evidencia se arma desde cero en este slug `tenant-volcado-retiro-r3`. La base es `7415aab87251a625a23fc448afc456d688dd3d8b`, anterior al trabajo.
> - Las tareas YA implementadas en commits posteriores a la base no se reescriben. Para cada una:
>   1. rojo: deja en el árbol la versión de la base SOLO de los archivos de implementación de esa tarea
>      (`git checkout 7415aab87251 -- <archivos de implementación>`), con los tests en HEAD;
>   2. corre el comando literal de la tarea con `--rojo`;
>   3. restaura con `git checkout HEAD -- <esos archivos>` y corre el verde con el mismo comando literal.
>   Nunca commitees el estado de la base. Al terminar cada tarea, `git status` limpio.
>   Si un test no da rojo así, anótalo en reporte.md con la causa.
> - Las tareas o correcciones de revisión que falten se construyen con TDD normal.
> - Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la
>   línea y PARA.


> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: `infra-contabo` (Hefesto, cuenta personal; nunca Graneros). Worktree:
`/home/cesar/ai-worktrees/infra-contabo-tenant-volcado`, rama `feature/tenant-volcado-retiro` desde `origin/main`
(3f3bf55). **No se apila** sobre `feature/respaldos-encender`: esa rama no existe en `origin` (1-dic) y este carril no
la necesita (usa su propia credencial y su propio prefijo en el bucket de respaldos). Tampoco sobre `bugfix/ic09-n8n-purga-humana`
(IC-09, sellado y sin construir): no edita `backups-purge` ni `hefesto-purga` (decisión 10).

Pedido (dev-6a, servicios gestionados, mora en hefesto-bundle; aprobado por César): R2 de respaldos, clave age **por
tenant** cuya privada no vive en el nodo, volcado **siempre** antes de cualquier borrado de un tenant de pago (mora o
cancelación voluntaria). Diagnóstico de dev-6a: `~/Dev/reports/personal/hefesto-bundle-cobro-mora-30-60-diagnostico.md`
§2 y §9.7. Agregados del coordinador (1-dic): el manifiesto lleva el tamaño de cada base y cada volumen y
`tenant-retire-verify` lo devuelve (tests de volcado vacío y truncado); la prueba de descifrado y restauración fuera del
nodo va como **segundo plan** `tenant-volcado-prueba` en este mismo worktree (sería la tarea 9 y duplica el tamaño).

## Diagnóstico

- **Qué borra hoy `backups-purge`** (respuesta pedida):
  - `roles/tenants_host/files/acciones/backups-purge:30` llama a `respaldos-purgar <id> --confirmar-borrado=<id>`
    (`roles/respaldos/files/respaldos-purgar:7` → `respaldo purgar`). `roles/respaldos/files/respaldo:530-538` recorre
    los backends `r2` y `hetzner`; en cada uno `purgar_en_backend` (`:476-513`) hace `restic forget --prune` de todos
    los snapshots (`:484-486`) y `rclone purge "respaldos:${RESPALDOS_BUCKET}/${RESPALDOS_PREFIJO}/$id"`
    (`:500-505`), o sea **solo el prefijo `restic/<id>/`**; después apaga los timers `respaldo*@<id>` (`:541-542`).
  - `backups-purge:33-35` hace `rm -rf -- "${EXPORTS:?}/$id"`: borra **todo** `/var/lib/hefesto/exports/<id>/`, o sea
    **sí, también la exportación del día 0** (`export-<fecha>.tar.zst.age`, la de `export-tenant <id> entrega` del paso
    `export.build`) y cualquier `reubicacion-*`. El contador de la respuesta (`:34`) solo cuenta `export-*`.
  - No toca nada fuera de `restic/<id>/` en R2/Hetzner ni fuera de `exports/<id>` en el disco. El volcado de retiro va
    en `retiro/<id>/<fecha>/` (R2) y su estado en `/var/lib/hefesto/retiro/<id>/` (nodo): fuera de los dos. Riesgo
    residual: `RESPALDOS_PREFIJO` es configurable (`roles/tenants_host/templates/acciones.conf.j2:14`,
    `roles/respaldos/templates/backend.env.j2:7`); si alguien lo pusiera en `retiro`, `respaldo purgar` borraría los
    volcados. Este carril lo cierra en la validación del rol (`respaldos_prefijo` ≠ `retiro`, tarea 6) y en
    `tenant-retire-dump` (`prefijo_en_conflicto`), sin tocar `backups-purge`.
  - **Después de IC-09** (carril sellado `ic09-n8n-purga-humana`, rama `bugfix/ic09-n8n-purga-humana` sobre
    `feature/respaldos-encender`, plan en `~/ai-worktrees/infra-contabo-ic09-n8n-purga/.superpowers/minimax/
    ic09-n8n-purga-humana/plan.md`, decisiones 1-3 y tareas 2-3; **todavía sin construir**: la rama solo tiene commits
    de plan): `backups-purge <id>` **no borra nada**; deja `/var/lib/hefesto/purgas/<id>` (`solicitada=<ISO>`), alerta
    `RESPALDO_PURGA_SOLICITADA` y responde `{"ok":true,"pending_approval":true,…}`. Lo que hoy borra `backups-purge`
    (respaldos-purgar → `restic/<id>/` en R2 y Hetzner, y `rm -rf exports/<id>` con la exportación del día 0) pasa a
    `hefesto-purga aprobar <id> --confirmar-borrado=<id>` (root 0700, fuera de sudoers y de `ops-dispatch`), que
    ejecuta una persona. Ninguno de los dos toca `retiro/` ni `/var/lib/hefesto/retiro/` (test en la tarea 8).
  - La respaldos-encender declara Bucket Lock **por prefijo** solo sobre `restic/<repo>/{data,snapshots,keys}/` y
    `restic/<repo>/config` (su plan, decisión 3 y tarea 2): `retiro/` queda sin regla, coherente con la decisión 6.
- **Lista cerrada del despachador:** `roles/tenants_host/files/ops-dispatch:141-142` (`VERBOS_OPS`); la aridad de los
  verbos de un id está en `:163-166`; las acciones con script se ejecutan en `:255-273` (`"$SUDO" -n "$script"
  "${args[@]}" < /dev/null`). **No hay tiempo máximo por verbo**: los únicos plazos son el del puente
  (`hefesto-ops-puente:62`, `timeout=150`), el del socket del despachador HTTPS (`hefesto-despachador:198`, 170 s) y el
  de n8n (60 s, `acciones.sh:116`). El despachador HTTPS no tiene lista propia de verbos de ops (solo la regex
  `VERBO`, `hefesto-despachador:36`, que acepta `tenant-retire-dump`): no se toca.
- **Patrón de trabajo largo:** `export-tenant` responde enseguida y lanza `systemd-run --unit=hefesto-export-<id>
  … -p RuntimeMaxSec=6h … -- "$SELF" --trabajo <id> <proposito>` (`acciones/export-tenant:336-338`); el trabajo deja
  el motivo de un fallo en `.error` para la llamada siguiente (`:94-103`, `:274-281`). El volcado de retiro copia ese
  patrón: un volcado de varios GB no cabe en 30 s.
- **Contenido a volcar:** `export-tenant:205-247` arma `dumps/` (mariadb-dump / `pg_dump -U odoo_app -Fc` si el
  contenedor **corre**) o, con `entrega`, copia el datadir de una base detenida; excluye `odoo-conf` (contraseña
  maestra) y `lost+found`. El día del borrado los servicios están detenidos desde el día 0 (`backups-purge:8-9`), así
  que el retiro se comporta como `entrega` (datadir consistente si está detenida, dump si corre).
- **Clave pública por archivo, nunca por la petición:** `export-tenant:66-92` (`clave_destino`: archivo de root, no
  escribible por grupo/otros, ≤ 128 bytes, un `age1…`). Mismo criterio para la pública de retiro.
- **Credencial R2 por archivo de datos:** `acciones.sh:54-92` (`r2_exports_cargar` / `r2_exports`): archivo root 0600
  leído como datos, endpoint `https://<32 hex>.r2.cloudflarestorage.com`, rclone configurado solo por el entorno del
  proceso. El rol la instala desde sops (`tasks/main.yml:288-304`, `validar.yml:91-110`, `templates/exports-r2.env.j2`).
- **Rol:** `roles/tenants_host/vars/main.yml:3-4` (`tenants_host_acciones_posibles`), `defaults/main.yml:58-59`
  (`tenants_host_acciones_externas`), `tasks/main.yml:255-270` (instalación/retiro de acciones), `templates/sudoers.j2:10`
  (regla sudo por acción), `validar.yml:81-87`. `tests/tenants-host.bats:765-779` fija la lista exacta (se actualiza en
  la tarea 6). Tenants declarados: `tenants_host_tenants` (`validar.yml:172-187`).
- **`secrets.delete` no afecta al volcado:** borra el depósito (`hefesto-secret-escrow`, perfil escrow). El volcado
  depende solo de `/etc/hefesto/retiro-r2.env` y `/etc/hefesto/retiro-age/<id>.pub` (del rol, no del depósito), y los
  dumps leen las claves de BD dentro del contenedor (`export-tenant:24-25`).
- **Bucket Lock:** no hay nada en el código. `README.md:671` y `docs/dominio-hefesto-studio.md:258` dicen que el bucket
  de respaldos va **sin** Bucket Lock porque restic poda: la regla de 30 días aprobada choca con `respaldo purgar` del
  día 31 sobre snapshots de menos de 30 días. Eso es del carril de respaldos, no de este (se anota en Fuera de alcance).
- **Stubs existentes:** `tests/acciones-exportar.bats:38-90` registra argv con `$*` (preexistente, no se toca). Todo
  stub nuevo de este carril registra argv con NUL.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No.** Son tres acciones de shell lineales con el mismo esqueleto que las existentes
(`export-tenant`, `backups-purge`). Lo único que se repetiría es el armado del contenido del tenant (dumps, datadirs,
exclusiones): se resuelve con *Extract Function* (refactorización, no patrón) hacia `acciones.sh`, que ya es la
biblioteca común. Un Template Method o Strategy en bash agregaría indirección sin dueño.

## Decisiones del arquitecto (no se discuten en las tareas)

1. **Ubicación:** bucket de respaldos de Hefesto (`hefesto-respaldos`), prefijo fijo `retiro/<id>/<AAAAMMDDTHHMMSSZ>/`
   con tres objetos: `volcado.tar.zst.age`, `listado.txt.age`, `manifiesto.json`. La «ubicación» que ve n8n es
   `retiro/<id>/<fecha>` (sin bucket, endpoint ni credencial).
2. **Credencial:** archivo propio `/etc/hefesto/retiro-r2.env` (root 0600; `RETIRO_R2_ENDPOINT`, `RETIRO_R2_BUCKET`,
   `RETIRO_R2_ACCESS_KEY_ID`, `RETIRO_R2_SECRET_ACCESS_KEY`) desde sops (`tenants_host_retiro_r2_*`). No se reutilizan
   `/etc/respaldos/repos/<id>.conf` ni `backend-r2*.env`: el rol respaldos borra la config del repo al sacar al tenant
   y el borrado del día 120 no puede depender de ella. El bucket de retiro no puede ser el de exportaciones (sus URLs
   se entregan a terceros).
3. **Clave por tenant:** pública en el repo, `tenants/<id>.age.pub`; el rol copia **solo** `*.age.pub` a
   `/etc/hefesto/retiro-age/<id>.pub` (root 0644). Privada en `tenants/<id>.age.key.age`, cifrada con age para los
   destinatarios de `tenants/llavero.destinatarios` (la identidad del Xeon y una offline de César); el script
   `scripts/retiro-llavero.sh` (Xeon) genera el par sin escribir la privada en claro. El nodo nunca recibe un
   `*.key.age`. n8n **nunca** manda la clave (mismo criterio que `reubicacion-age.<id>.pub`).
4. **Destinatario único:** el volcado y el listado se cifran **solo** para la pública del tenant (`-r`), no para la del
   depósito.
5. **Verificación sin la privada en el nodo** (`tenant-retire-verify`):
   - en el trabajo, **antes de cifrar**, `tar --index-file` deja el listado de lo empaquetado; se compara su número de
     entradas con lo medido en el disco (`volcado_truncado` si difiere), se cifra para la misma pública
     (`listado.txt.age`) y su sha256 **en claro** queda en el manifiesto. El manifiesto (en claro, sin nombres de
     archivos del tenant) lleva sha256 y bytes del volcado cifrado, tamaño de cada base y cada volumen y el número de
     entradas;
   - en el trabajo, **después de subir**, se relee el objeto de R2 entero (`rclone cat | sha256sum`) y se compara con la
     huella calculada al subir (`subida_corrupta` si difiere); recién ahí se escribe el estado local
     (`/var/lib/hefesto/retiro/<id>/estado.json`, root 0600) con `sha256` y `manifiesto_sha256`. Ese estado es la raíz
     de confianza: está en el nodo, no en R2;
   - `tenant-retire-verify` (≤ 45 s, sin descargar GB): lista el prefijo (los tres objetos; tamaño del volcado =
     `bytes` del estado), lee el manifiesto, compara su sha256 con el del estado y su `cifrado` con el estado, y
     devuelve `contenido` (bases, volúmenes, entradas) para que n8n lo compare con lo que tenía el tenant;
     `volcado_vacio` si no hay entradas o no hay bytes;
   - la prueba de **descifrado** completa (huella del objeto, descifrado con la privada del tenant, `tar -t` contra el
     listado, dumps legibles) corre fuera del nodo, en el Xeon, por muestreo: plan `tenant-volcado-prueba`.
   Justificación: re-hashear GB en cada `verify` no cabe en el plazo de n8n y no agrega nada a la relectura completa
   hecha al subir (el objeto es inmutable por clave y el token es solo del host); lo que sí puede cambiar después
   (borrado, truncado, reemplazo) lo detectan el tamaño y la huella del manifiesto, y el descifrado lo cubre el Xeon.
6. **Vida del volcado y Bucket Lock:** se crea el día del retiro y se borra 60 días después (día 120).
   `tenant-dump-delete` se niega antes de 59 días de vida (`RETIRO_MIN_HORAS`, 1416 h por omisión, piso en el host; el
   día de margen evita que un volcado hecho a las 10:00 no se pueda borrar a las 09:00 del día 60). Prefijo `retiro/`:
   **sin regla de Bucket Lock propia**; si la regla de 30 días aprobada es de todo el bucket, igual no impide el
   borrado (a los 60 días el objeto tiene más de 30). Red de seguridad: regla de ciclo de vida de R2 sobre `retiro/`
   que expira a los 75 días (manual en Cloudflare; va en el README). Lo declara el README (tarea 8).
7. **Plazos por verbo en `ops-dispatch`** (`timeout -k 5 <s>`, solo para estos tres): `tenant-retire-dump` 30 s (solo
   lanza el trabajo; el trabajo `RuntimeMaxSec=6h`), `tenant-retire-verify` 45 s, `tenant-dump-delete` 50 s; todos bajo
   los 60 s de n8n. Plazo agotado → 124 y `{"ok":false,"error":"tiempo_agotado","accion":"<verbo>"}`.
8. **Por omisión instaladas** las tres (están en `tenants_host_acciones_externas`): `tenant-dump-delete` solo borra el
   volcado y no antes de 59 días, así que un n8n comprometido no puede borrar la única copia antes de tiempo.
9. **Estado y constancia:** `/var/lib/hefesto/retiro/<id>/` (root 0700): `estado.json` mientras el volcado vive;
   al borrarlo, `constancia-<fecha>.json` (root 0600, sin datos del tenant: id, ubicación, huella, bytes, fechas,
   objetos borrados) y se quita `estado.json`. Nunca bajo `exports/<id>` (lo borra `backups-purge`) ni bajo el disco del
   tenant (lo borra `tenant-host-remove`).
10. **Relación con IC-09 (no se apila):** `tenant-dump-delete` **no** pasa por la aprobación humana de
   `hefesto-purga`: el borrado del día 120 lo agenda el calendario de n8n y está acotado por el piso de 59 días y por
   borrar solo `retiro/<id>/<fecha>`; a cambio deja constancia (archivo + journal `hefesto-retiro`). `hefesto-purga
   aprobar` (y `backups-purge`, antes y después de IC-09) **nunca** toca el prefijo `retiro/` ni
   `/var/lib/hefesto/retiro/`. Este carril **no edita** `backups-purge` ni `hefesto-purga` (los reescribe/crea IC-09) y
   no se apila sobre IC-09 (está sin construir y a su vez apilado sobre respaldos-encender): el test de
   `hefesto-purga` de la tarea 8 hace `skip` mientras el archivo no exista y **tiene que correr sin skip** al integrar
   IC-09 con esta rama (regla de integración, ver Final). Al rebasar, `README.md` y `roles/tenants_host/tasks/main.yml`
   chocan con IC-09/respaldos-encender en zonas distintas: resolver conservando las tres partes.

## Contratos (los fijan los tests; copiar tal cual)

Las tres acciones: `<verbo> <id>`, una línea JSON por stdout, 0 bien · 1 fallo operativo (JSON) · 2 uso (sin JSON;
id inválido, `servidor` o `nfc`).

`tenant-retire-dump <id>`
- con `estado.json` (volcado verificado): 0 y **siempre la misma línea**
  `{"ok":true,"ubicacion":"retiro/<id>/<fecha>","sha256":"<hex>","bytes":N,"creado_en":"AAAA-MM-DDTHH:MM:SSZ","manifiesto_sha256":"<hex>"}`
  (sin mirar el disco: puede pedirse después de `tenant-host-remove`);
- si no: `prefijo_en_conflicto`, `tenant_sin_disco`, `sin_clave_retiro`, `clave_retiro_invalida`,
  `sin_credencial_r2_retiro`, `rclone_ausente`; `volcado_en_curso` (candado tomado);
  `{"ok":false,"error":"volcado_fallido","motivo":"<m>"}` una vez si el último trabajo falló; si no, lanza
  `systemd-run --unit=hefesto-retiro-<id> --collect --quiet -p Nice=10 -p IOSchedulingClass=idle -p RuntimeMaxSec=6h
  [-p LimitFSIZE=<3×disco>] -p UMask=0077 -- "$SELF" --trabajo <id>` y responde
  `{"ok":false,"error":"volcado_en_curso","accion":"iniciada"}`.
- motivos del trabajo: `otra_exportacion_en_curso`, `tope_desconocido`, `espacio`, `sin_espacio`, `dump_excede`,
  `dump_wordpress`, `dump_odoo`, `rol_odoo_app_ausente`, `dump_vacio`, `volcado_vacio`, `empaquetar`, `volcado_truncado`,
  `subida_fallida`, `subida_corrupta`.

`manifiesto.json` (en claro, `jq -c`, en este orden):
`{"version":1,"client_id":"<id>","proposito":"retiro","creado_en":"…","bundle_version":"<v>|-","destinatario":"age1…",
"cifrado":{"archivo":"volcado.tar.zst.age","sha256":"…","bytes":N},"listado":{"archivo":"listado.txt.age","sha256_claro":"…","lineas":N},
"contenido":{"bases":[{"nombre":"wordpress","modo":"dump|datadir|ausente","bytes":N},{"nombre":"odoo",…}],
"volumenes":[{"nombre":"<subdir>","bytes":N,"archivos":N},…],"entradas":N}}`
- `volumenes`: subdirectorios de primer nivel del disco del tenant salvo `odoo-conf`, `lost+found`, `wpdb` y `odoodb`,
  ordenados por nombre; `bytes` = suma del tamaño aparente de sus archivos regulares; `archivos` = cuántos.
- `bases`: siempre `wordpress` y luego `odoo`; `bytes` del dump, del datadir (suma de sus archivos) o 0 si `ausente`.
- `entradas` = líneas del listado de tar = 1 (`manifest.json`) + entradas de `dumps/` (la carpeta incluida) + entradas
  del disco del tenant con las exclusiones (la carpeta raíz incluida).

`estado.json` (root 0600): `{"ubicacion","sha256","bytes","creado_en","creado_epoch","manifiesto_sha256","destinatario"}`.

`tenant-retire-verify <id>`
- 0 `{"ok":true,"ubicacion":…,"sha256":…,"bytes":N,"creado_en":…,"manifiesto_sha256":…,"contenido":{…del manifiesto…}}`;
- 1 `sin_volcado`, `volcado_en_curso`, `sin_credencial_r2_retiro`, `rclone_ausente`, `consulta_fallida`,
  `volcado_ausente`, `listado_ausente`, `manifiesto_ausente`, `volcado_truncado`, `manifiesto_alterado`, `volcado_vacio`.

`tenant-dump-delete <id>`
- sin estado ni constancias: 0 `{"ok":true,"sin_volcado":true}`; sin estado y con constancias: 0 y la última
  constancia tal cual (idempotente, sin llamar a R2);
- 0 `{"ok":true,"ubicacion":…,"sha256":…,"bytes":N,"creado_en":…,"borrado_en":"…","objetos":N}` (= la constancia);
- 1 `volcado_en_curso`, `estado_invalido`, `{"ok":false,"error":"volcado_vigente","borrable_desde":"…"}`,
  `sin_credencial_r2_retiro`, `rclone_ausente`, `consulta_fallida`, `borrado_fallido`, `borrado_incompleto`.

rclone (remoto `hefestoretiro`, definido solo por `RCLONE_CONFIG_HEFESTORETIRO_{TYPE=s3,PROVIDER=Cloudflare,
ACCESS_KEY_ID,SECRET_ACCESS_KEY,ENDPOINT,REGION=auto,NO_CHECK_BUCKET=true}`, stdin `/dev/null`): la ruta remota es
**siempre el último argumento** (`copyto <local> <remoto>`, `cat <remoto>`, `lsjson --files-only <remoto>/`,
`purge <remoto>`); `rc 3` = no existe.

## Regla para todo simulado que registre argv (obligatoria)

Cada stub nuevo registra con `printf '%s\0' "$@" > "$STUB_DIR/<herramienta>/<nnnn>.argv"` (un archivo por llamada,
separador NUL) y los tests los leen con `llamadas <herramienta>` (Python separa por `\0`). **Nunca `$*`, `echo "$@"` ni
`printf '%s ' "$@"`.** Los stubs preexistentes (`tests/stubs/tenants-mountpoint`, `tests/stubs/tenants-sudo`, los de
`acciones-exportar.bats`) no se tocan.

## Stubs y ayudante (los crea la tarea 1; código literal)

```bash
# tests/stubs/retiro-rclone
#!/usr/bin/env bash
# rclone simulado del volcado de retiro (planes tenant-volcado-retiro y tenant-volcado-prueba). R2 falso en
# $STUB_R2/<bucket>/<clave>. Cada llamada deja $STUB_DIR/rclone/<n>.argv (argv separado por NUL, nunca "$*") y
# <n>.entorno (las RCLONE_CONFIG_HEFESTORETIRO_* que llegaron: la credencial tiene que viajar por el entorno).
# La ruta remota es siempre el último argumento.
#   STUB_RCLONE_RC=<n>             toda llamada sale con n
#   STUB_RCLONE_FALLA=<subcomando> ese subcomando sale con 1
#   STUB_RCLONE_TRUNCAR=1          copyto guarda la mitad del archivo (subida corrupta)
#   STUB_RCLONE_BLOQUEO=1          purge sale con 1 (Bucket Lock)
#   STUB_RCLONE_PURGE_NO_BORRA=1   purge sale con 0 sin borrar nada
set -uo pipefail
: "${STUB_R2:?falta STUB_R2}" "${STUB_DIR:?falta STUB_DIR}"
mkdir -p "$STUB_DIR/rclone"
n=$(find "$STUB_DIR/rclone" -name '*.argv' | wc -l)
n=$(printf '%04d' "$((n + 1))")
printf '%s\0' "$@" > "$STUB_DIR/rclone/$n.argv"
env | grep '^RCLONE_CONFIG_HEFESTORETIRO_' | sort > "$STUB_DIR/rclone/$n.entorno" || true
[[ ${STUB_RCLONE_RC:-0} == 0 ]] || exit "$STUB_RCLONE_RC"
[[ ${STUB_RCLONE_FALLA:-} != "${1:-}" ]] || exit 1
args=("$@")
ultimo=${args[-1]}
ruta() {
  local r=${1#hefestoretiro:}
  printf '%s/%s' "$STUB_R2" "${r%/}"
}
dirs=0
for a in "$@"; do [[ $a == --dirs-only ]] && dirs=1; done
case ${1:-} in
  copyto)
    d=$(ruta "$ultimo")
    mkdir -p "$(dirname "$d")"
    if [[ ${STUB_RCLONE_TRUNCAR:-0} == 1 ]]; then
      head -c "$(($(stat -c %s "${args[-2]}") / 2))" "${args[-2]}" > "$d"
    else
      cp "${args[-2]}" "$d"
    fi
    ;;
  cat)
    d=$(ruta "$ultimo")
    [[ -f $d ]] || exit 3
    cat "$d"
    ;;
  lsjson)
    d=$(ruta "$ultimo")
    [[ -d $d ]] || exit 3
    if ((dirs)); then
      find "$d" -mindepth 1 -maxdepth 1 -type d -printf '%f\t0\n'
    else
      find "$d" -mindepth 1 -maxdepth 1 -type f -printf '%f\t%s\n'
    fi | sort | jq -Rn --argjson dir "$dirs" \
      '[inputs | split("\t") | {Path: .[0], Name: .[0], Size: (.[1] | tonumber), IsDir: ($dir == 1)}]'
    ;;
  purge)
    d=$(ruta "$ultimo")
    [[ -d $d ]] || exit 3
    [[ ${STUB_RCLONE_BLOQUEO:-0} == 0 ]] || exit 1
    [[ ${STUB_RCLONE_PURGE_NO_BORRA:-0} == 0 ]] || exit 0
    rm -rf -- "$d"
    ;;
  *) exit 9 ;;
esac
```

```bash
# tests/stubs/retiro-docker
#!/usr/bin/env bash
# docker simulado del volcado de retiro. Registra argv en $STUB_DIR/docker/<n>.argv (NUL, nunca "$*").
#   ps:   imprime STUB_<SERVICIO> según el filtro label=cl.hefesto.servicio=<servicio> (wp-db → STUB_WP_DB)
#   exec: un dump falso según el contenedor (c0ffee0000a1 = wordpress, c0ffee0000b2 = odoo); STUB_EXEC_VACIO=1 → nada
#   STUB_DOCKER_RC=<n>: toda llamada sale con n
set -uo pipefail
mkdir -p "${STUB_DIR:?falta STUB_DIR}/docker"
n=$(find "$STUB_DIR/docker" -name '*.argv' | wc -l)
printf '%s\0' "$@" > "$STUB_DIR/docker/$(printf '%04d' "$((n + 1))").argv"
[[ ${STUB_DOCKER_RC:-0} == 0 ]] || exit "$STUB_DOCKER_RC"
case ${1:-} in
  ps)
    servicio=''
    for a in "$@"; do
      if [[ $a == label=cl.hefesto.servicio=* ]]; then servicio=${a#label=cl.hefesto.servicio=}; fi
    done
    [[ -n $servicio ]] || exit 0
    v=STUB_$(tr 'a-z-' 'A-Z_' <<<"$servicio")
    if [[ -n ${!v:-} ]]; then printf '%s\n' "${!v}"; fi
    ;;
  exec)
    [[ ${STUB_EXEC_VACIO:-0} == 0 ]] || exit 0
    for a in "$@"; do
      case $a in
        c0ffee0000a1) echo '-- MariaDB dump de wp'; exit 0 ;;
        c0ffee0000b2) echo 'PGDMP dump de odoo'; exit 0 ;;
      esac
    done
    ;;
esac
exit 0
```

```bash
# tests/stubs/retiro-systemd-run
#!/usr/bin/env bash
# systemd-run simulado. Registra argv (NUL) en $STUB_DIR/systemd-run/<n>.argv; con STUB_SYSTEMD_EJECUTAR=1 corre lo
# que va después de -- (como la unidad real), con la salida descartada. STUB_SYSTEMD_RC=<n>: sale con n sin correr nada.
set -uo pipefail
mkdir -p "${STUB_DIR:?falta STUB_DIR}/systemd-run"
n=$(find "$STUB_DIR/systemd-run" -name '*.argv' | wc -l)
printf '%s\0' "$@" > "$STUB_DIR/systemd-run/$(printf '%04d' "$((n + 1))").argv"
[[ ${STUB_SYSTEMD_RC:-0} == 0 ]] || exit "$STUB_SYSTEMD_RC"
if [[ ${STUB_SYSTEMD_EJECUTAR:-0} == 1 ]]; then
  while (($#)) && [[ $1 != -- ]]; do shift; done
  shift
  "$@" > /dev/null 2>&1 || true
fi
exit 0
```

```bash
# tests/stubs/retiro-age
#!/usr/bin/env bash
# age envuelto: registra argv (NUL) en $STUB_DIR/age/<n>.argv y ejecuta el age real ($AGE_REAL) con los mismos
# argumentos. Los tests llaman a "$AGE_REAL" directamente para no ensuciar el registro.
set -uo pipefail
mkdir -p "${STUB_DIR:?falta STUB_DIR}/age"
n=$(find "$STUB_DIR/age" -name '*.argv' | wc -l)
printf '%s\0' "$@" > "$STUB_DIR/age/$(printf '%04d' "$((n + 1))").argv"
exec "${AGE_REAL:?falta AGE_REAL}" "$@"
```

```bash
# tests/stubs/retiro-timeout
#!/usr/bin/env bash
# timeout simulado para ops-dispatch: registra argv (NUL) en $STUB_DIR/timeout/<n>.argv; con STUB_TIMEOUT_RC sale con
# ese código sin ejecutar nada (124 = plazo agotado); si no, ejecuta el comando que sigue a «-k <s> <s>».
set -uo pipefail
mkdir -p "${STUB_DIR:?falta STUB_DIR}/timeout"
n=$(find "$STUB_DIR/timeout" -name '*.argv' | wc -l)
printf '%s\0' "$@" > "$STUB_DIR/timeout/$(printf '%04d' "$((n + 1))").argv"
[[ -z ${STUB_TIMEOUT_RC:-} ]] || exit "$STUB_TIMEOUT_RC"
[[ ${1:-} == -k ]] || exit 125
shift 3
exec "$@"
```

```bash
# tests/retiro-ayudante.bash
# shellcheck shell=bash
# Ayudante de los tests del volcado de retiro (planes tenant-volcado-retiro y tenant-volcado-prueba). Se carga con
# `load retiro-ayudante` después de `load ayudante`.

# llamadas <herramienta>: una línea JSON por llamada con su argv (lee los .argv separados por NUL, en orden).
llamadas() {
  python3 - "$STUB_DIR/$1" <<'PY'
import json, pathlib, sys
d = pathlib.Path(sys.argv[1])
for f in (sorted(d.glob("*.argv")) if d.is_dir() else []):
    partes = f.read_bytes().split(b"\0")[:-1]
    print(json.dumps([p.decode() for p in partes], ensure_ascii=False))
PY
}

# sin_credencial_en_argv: ningún argv registrado (de ninguna herramienta) contiene la credencial R2 de prueba.
sin_credencial_en_argv() {
  local f
  [[ -d $STUB_DIR ]] || return 0
  while IFS= read -r -d '' f; do
    if grep -aqF -e "$R2_ID" -e "$R2_SECRETO" "$f"; then
      echo "credencial en argv: $f"
      return 1
    fi
  done < <(find "$STUB_DIR" -name '*.argv' -print0)
}

# preparar_retiro: tenant acme con disco montado, pública age del tenant (la privada queda en la prueba), credencial
# R2 de retiro (valores de prueba armados en ejecución) y los simulados de arriba en $BATS_TEST_TMPDIR/bin.
preparar_retiro() {
  command -v age > /dev/null && command -v age-keygen > /dev/null && command -v zstd > /dev/null || skip "sin age o zstd"
  unset SSH_CONNECTION SUDO_USER
  AGE_REAL=$(command -v age)
  export AGE_REAL
  export ACCIONES_LIB="$RAIZ/roles/tenants_host/files/acciones.sh"
  export HEFESTO_CONF="$BATS_TEST_TMPDIR/conf" ACC_TENANTS="$BATS_TEST_TMPDIR/tenants" ACC_RETIRO="$BATS_TEST_TMPDIR/retiro"
  export ACC_ESTADO="$BATS_TEST_TMPDIR/estado" ACC_EXPORT_GLOBAL="$BATS_TEST_TMPDIR/export-global.lock"
  export ACC_RETIRO_SELF="$RAIZ/roles/tenants_host/files/acciones/tenant-retire-dump"
  export STUB_DIR="$BATS_TEST_TMPDIR/stubs" STUB_R2="$BATS_TEST_TMPDIR/r2" STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log"
  export STUB_MONTADOS="$BATS_TEST_TMPDIR/montados" ACC_AHORA=1796083200 # 2026-12-01T00:00:00Z
  B="$BATS_TEST_TMPDIR/bin"
  export ACC_RCLONE="$B/rclone"
  mkdir -p "$HEFESTO_CONF/retiro-age" "$ACC_TENANTS/acme/wp" "$ACC_TENANTS/acme/wpdb" "$ACC_TENANTS/acme/odoo" \
    "$ACC_TENANTS/acme/odoodb" "$ACC_TENANTS/acme/odoo-conf" "$ACC_ESTADO" "$STUB_DIR" "$STUB_R2" "$B"
  echo '<?php // sitio' > "$ACC_TENANTS/acme/wp/index.php"
  echo 'filestore' > "$ACC_TENANTS/acme/odoo/f1"
  echo 'ibdata crudo' > "$ACC_TENANTS/acme/wpdb/ibdata1"
  echo 'PG_VERSION crudo' > "$ACC_TENANTS/acme/odoodb/PG_VERSION"
  echo 'admin_passwd = maestra-que-no-debe-salir' > "$ACC_TENANTS/acme/odoo-conf/odoo.conf"
  printf '%s\n' "$ACC_TENANTS/acme" > "$STUB_MONTADOS"
  printf 'PLAN=basico\nEXTRA=0\nGIB=10\n' > "$ACC_ESTADO/acme.conf"
  printf 'PLAN_basico=10\nRESERVA_GIB=20\n' > "$HEFESTO_CONF/planes.conf"
  printf 'RESPALDOS_PREFIJO=restic\nBUNDLE_VERSION=v0.4.0\n' > "$HEFESTO_CONF/acciones.conf"
  age-keygen -o "$BATS_TEST_TMPDIR/tenant.key" 2> /dev/null
  TENANT_PUB=$(age-keygen -y "$BATS_TEST_TMPDIR/tenant.key")
  printf '%s\n' "$TENANT_PUB" > "$HEFESTO_CONF/retiro-age/acme.pub"
  chmod 0644 "$HEFESTO_CONF/retiro-age/acme.pub"
  # Otra identidad cualquiera (p. ej. la del depósito): no debe abrir el volcado.
  age-keygen -o "$BATS_TEST_TMPDIR/otra.key" 2> /dev/null
  R2_ID=$(printf 'e%.0s' {1..32}) R2_SECRETO=$(printf 'f%.0s' {1..64})
  printf 'RETIRO_R2_ENDPOINT=https://00112233445566778899aabbccddeeff.r2.cloudflarestorage.com\nRETIRO_R2_BUCKET=hefesto-respaldos\nRETIRO_R2_ACCESS_KEY_ID=%s\nRETIRO_R2_SECRET_ACCESS_KEY=%s\n' \
    "$R2_ID" "$R2_SECRETO" > "$HEFESTO_CONF/retiro-r2.env"
  chmod 0600 "$HEFESTO_CONF/retiro-r2.env"
  cp "$RAIZ/tests/stubs/tenants-mountpoint" "$B/mountpoint"
  cp "$RAIZ/tests/stubs/retiro-rclone" "$B/rclone"
  cp "$RAIZ/tests/stubs/retiro-docker" "$B/docker"
  cp "$RAIZ/tests/stubs/retiro-systemd-run" "$B/systemd-run"
  cp "$RAIZ/tests/stubs/retiro-age" "$B/age"
  printf '#!/usr/bin/env bash\nprintf "Filesystem 1024-blocks Used Available Capacity Mounted on\\n/dev/x 999999999 1 %%s 1%%%% /\\n" "${STUB_LIBRE_KIB:-524288000}"\n' > "$B/df"
  chmod +x "$B"/*
  export PATH="$B:$PATH"
  : > "$STUB_LOG"
}
```

## Tarea 1: biblioteca (`acciones.sh`) — R2 de retiro, pública por tenant, contenido del tenant extraído de `export-tenant`

Archivos: `roles/tenants_host/files/acciones.sh`, `roles/tenants_host/files/acciones/export-tenant`, los cinco stubs y
`tests/retiro-ayudante.bash` de arriba, `tests/acciones-retiro-lib.bats` (nuevo).

En `acciones.sh` (sección nueva `# --- volcado de retiro ---`, con comentario de diseño como las demás):
- `RETIRO_PREFIJO=retiro` (fijo) · `R2_RETIRO_ARCHIVO=$CONF_DIR/retiro-r2.env` · `RETIRO=$(cfg ACC_RETIRO /var/lib/hefesto/retiro)`.
- `r2_retiro_cargar`: igual que `r2_exports_cargar` (`acciones.sh:62-82`) con las claves `RETIRO_R2_*`; deja
  `R2R_ID R2R_SECRETO R2R_ENDPOINT R2R_BUCKET`; 1 si el archivo falta, es enlace, no es de root (dueño del proceso), tiene
  permisos de grupo/otros, falta un dato o no calza.
- `r2_retiro <args…>`: rclone con `RCLONE_CONFIG_HEFESTORETIRO_{TYPE=s3,PROVIDER=Cloudflare,ACCESS_KEY_ID,
  SECRET_ACCESS_KEY,ENDPOINT,REGION=auto,NO_CHECK_BUCKET=true}` solo en el entorno de ese proceso, `"$RCLONE" "$@" <
  /dev/null`.
- `clave_age_archivo <ruta>`: el cuerpo de `clave_destino` (`export-tenant:81-92`) con la ruta por argumento (1 no
  existe · 2 inválido · imprime la pública). `export-tenant` define `clave_destino() { clave_age_archivo
  "$DESTINO_ARCHIVO"; }`.
- `clave_retiro <id>`: 2 si el id no calza con `REGEX_ID`; si no, `clave_age_archivo "$CONF_DIR/retiro-age/$id.pub"`.
- Mover de `export-tenant` a la biblioteca, con el id por argumento donde haga falta: `tope_bytes <id>` (lee
  `ACC_EXPORT_TOPE_BYTES` o `GIB=` de `$(cfg ACC_ESTADO /var/lib/hefesto/tenants)/<id>.conf`), `reserva_kib`,
  `acotado`, `contenedor` → usar `contenedor_tenant` (ya existe, `acciones.sh:107-113`), y el armado de
  `export-tenant:205-244` como `preparar_contenido <id> <entrega|reubicacion|retiro> <tmp>`: crea `<tmp>/dumps`, deja
  los arreglos globales `EXCLUIR` (opciones `--exclude=` de tar) y `BASES` (`declare -gA`, `wordpress`/`odoo` →
  `dump|datadir|ausente`), y ante un error llama a `error <motivo>` (función que define quien llama, como hoy).
  `retiro` se comporta como `entrega` (datadir si la base está detenida). `TENANTS=$(cfg ACC_TENANTS /srv/hefesto/tenants)`
  pasa a la biblioteca.
- `medir_contenido <id> <tmp>`: imprime (`jq -c`) `{"bases":[…],"volumenes":[…],"entradas":N}` con las reglas de
  «Contratos» (usa `BASES` y `EXCLUIR`; `find -printf '%s'` para bytes; nombres con espacios o saltos de línea se cuentan
  bien: `-print0`/`-printf` sin depender de líneas).
- `export-tenant` queda igual por fuera: mismas salidas, mismo manifiesto, mismos archivos (lo garantiza
  `tests/acciones-exportar.bats`, que **no se edita**).

```bash
#!/usr/bin/env bats
# tests/acciones-retiro-lib.bats
bats_require_minimum_version 1.5.0
load ayudante
load retiro-ayudante

setup() { preparar_retiro; }

# con_lib '<código>': corre el código con la biblioteca cargada (como una acción).
con_lib() { bash -c 'source "$ACCIONES_LIB"; '"$1"; }

@test "lib: r2_retiro_cargar lee retiro-r2.env como datos; rechaza permisos abiertos, enlace, endpoint ajeno o un dato que falta" {
  run con_lib 'r2_retiro_cargar && printf "%s %s\n" "$R2R_BUCKET" "$R2R_ENDPOINT"'
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$output" = "hefesto-respaldos https://00112233445566778899aabbccddeeff.r2.cloudflarestorage.com" ]
  C="$HEFESTO_CONF/retiro-r2.env"
  cp "$C" "$BATS_TEST_TMPDIR/bueno"
  chmod 0640 "$C"
  run con_lib 'r2_retiro_cargar'
  [ "$status" -eq 1 ]
  cp "$BATS_TEST_TMPDIR/bueno" "$C"
  chmod 0600 "$C"
  sed -i 's#^RETIRO_R2_ENDPOINT=.*#RETIRO_R2_ENDPOINT=https://169.254.169.254#' "$C"
  run con_lib 'r2_retiro_cargar'
  [ "$status" -eq 1 ]
  cp "$BATS_TEST_TMPDIR/bueno" "$C"
  sed -i '/^RETIRO_R2_SECRET_ACCESS_KEY=/d' "$C"
  run con_lib 'r2_retiro_cargar'
  [ "$status" -eq 1 ]
  rm "$C"
  chmod 0600 "$BATS_TEST_TMPDIR/bueno"
  ln -s "$BATS_TEST_TMPDIR/bueno" "$C"
  run con_lib 'r2_retiro_cargar'
  [ "$status" -eq 1 ]
}

@test "lib: r2_retiro pasa la credencial solo por el entorno del remoto hefestoretiro, nunca en argv" {
  mkdir -p "$STUB_R2/hefesto-respaldos/retiro/acme/x"
  echo hola > "$STUB_R2/hefesto-respaldos/retiro/acme/x/a"
  run con_lib 'r2_retiro_cargar && r2_retiro cat "hefestoretiro:$R2R_BUCKET/retiro/acme/x/a"'
  [ "$status" -eq 0 ]
  [ "$output" = hola ]
  [ "$(llamadas rclone)" = '["cat","hefestoretiro:hefesto-respaldos/retiro/acme/x/a"]' ]
  sin_credencial_en_argv
  E="$STUB_DIR/rclone/0001.entorno"
  grep -qx "RCLONE_CONFIG_HEFESTORETIRO_ACCESS_KEY_ID=$R2_ID" "$E"
  grep -qx "RCLONE_CONFIG_HEFESTORETIRO_SECRET_ACCESS_KEY=$R2_SECRETO" "$E"
  grep -qx 'RCLONE_CONFIG_HEFESTORETIRO_TYPE=s3' "$E"
  grep -qx 'RCLONE_CONFIG_HEFESTORETIRO_PROVIDER=Cloudflare' "$E"
  grep -qx 'RCLONE_CONFIG_HEFESTORETIRO_ENDPOINT=https://00112233445566778899aabbccddeeff.r2.cloudflarestorage.com' "$E"
  grep -qx 'RCLONE_CONFIG_HEFESTORETIRO_NO_CHECK_BUCKET=true' "$E"
}

@test "lib: clave_retiro entrega la pública del tenant solo si es un age1 válido en un archivo propio no escribible por otros" {
  run con_lib 'clave_retiro acme'
  [ "$status" -eq 0 ]
  [ "$output" = "$TENANT_PUB" ]
  run con_lib 'clave_retiro beta'
  [ "$status" -eq 1 ]
  F="$HEFESTO_CONF/retiro-age/acme.pub"
  chmod 0666 "$F"
  run con_lib 'clave_retiro acme'
  [ "$status" -eq 2 ]
  chmod 0644 "$F"
  printf '%s\n%s\n' "$TENANT_PUB" "$TENANT_PUB" > "$F"
  run con_lib 'clave_retiro acme'
  [ "$status" -eq 2 ]
  printf 'clave-privada-falsa\n' > "$F"
  run con_lib 'clave_retiro acme'
  [ "$status" -eq 2 ]
  rm "$F"
  ln -s "$BATS_TEST_TMPDIR/tenant.key" "$F"
  run con_lib 'clave_retiro acme'
  [ "$status" -eq 2 ]
  run con_lib 'clave_retiro ../acme'
  [ "$status" -eq 2 ]
}

@test "lib: preparar_contenido (retiro) con las bases detenidas copia sus datadirs; medir_contenido cuenta bytes, archivos y entradas" {
  run con_lib 'tmp=$(mktemp -d "$BATS_TEST_TMPDIR/p.XXXXXX"); error() { echo "ERROR $1"; exit 1; }
    preparar_contenido acme retiro "$tmp" && medir_contenido acme "$tmp"'
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$output" = '{"bases":[{"nombre":"wordpress","modo":"datadir","bytes":13},{"nombre":"odoo","modo":"datadir","bytes":17}],"volumenes":[{"nombre":"odoo","bytes":10,"archivos":1},{"nombre":"wp","bytes":15,"archivos":1}],"entradas":11}' ]
}

@test "lib: preparar_contenido (retiro) con las bases corriendo hace dumps lógicos y excluye sus datadirs" {
  export STUB_WP_DB=c0ffee0000a1 STUB_ODOO_DB=c0ffee0000b2
  run con_lib 'tmp=$(mktemp -d "$BATS_TEST_TMPDIR/p.XXXXXX"); error() { echo "ERROR $1"; exit 1; }
    preparar_contenido acme retiro "$tmp" && medir_contenido acme "$tmp"'
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$output" = '{"bases":[{"nombre":"wordpress","modo":"dump","bytes":22},{"nombre":"odoo","modo":"dump","bytes":19}],"volumenes":[{"nombre":"odoo","bytes":10,"archivos":1},{"nombre":"wp","bytes":15,"archivos":1}],"entradas":9}' ]
}

@test "lib: preparar_contenido (reubicacion) sigue exigiendo dump: base detenida → error base_detenida" {
  run con_lib 'tmp=$(mktemp -d "$BATS_TEST_TMPDIR/p.XXXXXX"); error() { echo "ERROR $1"; exit 1; }
    preparar_contenido acme reubicacion "$tmp"'
  [ "$status" -eq 1 ]
  [ "$output" = 'ERROR base_detenida' ]
}

@test "lib: un tenant sin bases mide bases ausentes con 0 bytes" {
  mkdir -p "$ACC_TENANTS/solo/wp"
  echo x > "$ACC_TENANTS/solo/wp/a"
  run con_lib 'tmp=$(mktemp -d "$BATS_TEST_TMPDIR/p.XXXXXX"); error() { echo "ERROR $1"; exit 1; }
    preparar_contenido solo retiro "$tmp" && medir_contenido solo "$tmp"'
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$output" = '{"bases":[{"nombre":"wordpress","modo":"ausente","bytes":0},{"nombre":"odoo","modo":"ausente","bytes":0}],"volumenes":[{"nombre":"wp","bytes":2,"archivos":1}],"entradas":5}' ]
}
```

(Entradas del último: `manifest.json`, `dumps/`, `solo/`, `solo/wp/`, `solo/wp/a` = 5.)

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 1 --rojo '~/bin/carga-segura tenant-volcado-retiro-t1 -- bash -c "PATH=/usr/bin:\$PATH bats tests/acciones-retiro-lib.bats tests/acciones-exportar.bats && shellcheck -x roles/tenants_host/files/acciones.sh roles/tenants_host/files/acciones/export-tenant tests/stubs/retiro-rclone tests/stubs/retiro-docker tests/stubs/retiro-systemd-run tests/stubs/retiro-age tests/stubs/retiro-timeout"'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 1 '~/bin/carga-segura tenant-volcado-retiro-t1 -- bash -c "PATH=/usr/bin:\$PATH bats tests/acciones-retiro-lib.bats tests/acciones-exportar.bats && shellcheck -x roles/tenants_host/files/acciones.sh roles/tenants_host/files/acciones/export-tenant tests/stubs/retiro-rclone tests/stubs/retiro-docker tests/stubs/retiro-systemd-run tests/stubs/retiro-age tests/stubs/retiro-timeout"'` → 0.
- Commit: `git commit --only -- roles/tenants_host/files/acciones.sh roles/tenants_host/files/acciones/export-tenant tests/stubs/retiro-rclone tests/stubs/retiro-docker tests/stubs/retiro-systemd-run tests/stubs/retiro-age tests/stubs/retiro-timeout tests/retiro-ayudante.bash tests/acciones-retiro-lib.bats -m "acciones: biblioteca del volcado de retiro (R2 propio, pública por tenant) y armado del contenido compartido con export-tenant"` (antes `git add` de esas rutas; los stubs con `chmod +x`).

## Tarea 2: `tenant-retire-dump <id>` (llamada + trabajo)

Archivo nuevo: `roles/tenants_host/files/acciones/tenant-retire-dump` (0755), mismo encabezado y estilo que
`export-tenant` (comentario con el contrato completo). `SELF=$(cfg ACC_RETIRO_SELF
/usr/local/lib/hefesto-ops/acciones/tenant-retire-dump)`; `ahora=$(cfg ACC_AHORA "")`, vacío → `date +%s`;
`fecha` = `date -u -d "@$ahora" +%Y%m%dT%H%M%SZ`, `creado_en` = `+%Y-%m-%dT%H:%M:%SZ`.

Llamada (en este orden): uso (id con `REGEX_ID`, ni `servidor` ni `nfc`; `--trabajo <id>` solo como primer
argumento) → `install -d -m 0700 "$RETIRO" "$RETIRO/$id"` → si hay `estado.json`, imprimir la línea fija (con `jq -c`
desde el estado) y 0 → `prefijo_en_conflicto` si `conf RESPALDOS_PREFIJO` es `retiro` → `tenant_sin_disco`
(`mountpoint -q`) → `clave_retiro` (1 → `sin_clave_retiro`, 2 → `clave_retiro_invalida`) → `r2_retiro_cargar` →
`rclone_ausente` → candado `flock -n` sobre `.lock` (`volcado_en_curso`) y soltarlo → si hay `.error`, informarlo una
vez (`volcado_fallido` + motivo, borrar `.error`, sin relanzar) → `systemd-run` (contrato) → `volcado_en_curso` +
`"accion":"iniciada"`.

Trabajo (`--trabajo <id>`): `flock -w 30` del `.lock` del tenant; candado global de exportaciones
(`ACC_EXPORT_GLOBAL`, `ACC_EXPORT_ESPERA` 3600, el mismo de `export-tenant`: un volcado o una exportación a la vez);
`tmp` con `mktemp -d "$RETIRO/$id/.tmp.XXXXXX"` y `trap` que lo borra junto con el parcial; espacio como
`export-tenant:198-203`; `preparar_contenido "$id" retiro "$tmp"`; `medir_contenido` → `dump_vacio` si una base `dump`
tiene 0 bytes, `volcado_vacio` si todas las bases son `ausente` y todos los volúmenes suman 0 bytes; manifest interno
`$tmp/manifest.json` = `{"client_id","fecha","bundle_version","proposito":"retiro","bases":{"wordpress":…,"odoo":…},
"excluido":["odoo-conf"]}`; `tar --sparse --numeric-owner --index-file="$tmp/listado" -cvf - -C "$tmp" manifest.json
dumps -C "$TENANTS" "${EXCLUIR[@]}" --transform "s,^$id\(/\|\$\),archivos\1," "$id" | zstd -q -T0 -3 -c | age -r
"$pub" -o "$tmp/volcado.tar.zst.age"` (`empaquetar` si falla); líneas de `listado` ≠ `entradas` → `volcado_truncado`;
`age -r "$pub" -o "$tmp/listado.txt.age" < "$tmp/listado"`; sha256 y bytes del volcado; `manifiesto.json` (contrato);
`copyto` de los tres a `hefestoretiro:$R2R_BUCKET/retiro/$id/$fecha/<archivo>` con `--contimeout 30s --timeout 5m
--retries 3` (`subida_fallida`); relectura `r2_retiro cat …/volcado.tar.zst.age | sha256sum` y `cat …/manifiesto.json
| sha256sum` contra lo calculado (`subida_corrupta`; antes de fallar, `r2_retiro purge
hefestoretiro:$R2R_BUCKET/retiro/$id/$fecha`, su error se ignora); `estado.json` atómico (`.estado.nuevo` 0600 + `mv`);
borrar `.error`. Todo error del trabajo: escribe el motivo en `.error` y sale 1 (como `export-tenant`). Salida de
rclone, tar y age descartada (nada de R2 en el journal).

```bash
#!/usr/bin/env bats
# tests/acciones-retiro-volcado.bats
bats_require_minimum_version 1.5.0
load ayudante
load retiro-ayudante

D="$RAIZ/roles/tenants_host/files/acciones/tenant-retire-dump"
PREF="hefesto-respaldos/retiro/acme/20261201T000000Z"

setup() { preparar_retiro; }

@test "dump: la primera llamada lanza el trabajo aparte (unidad propia, 6 h, umask 077) y responde en curso" {
  run "$D" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"volcado_en_curso","accion":"iniciada"}' ]
  run llamadas systemd-run
  [ "${#lines[@]}" -eq 1 ]
  jq -e --arg self "$ACC_RETIRO_SELF" '
    (index("--unit=hefesto-retiro-acme") != null) and (index("RuntimeMaxSec=6h") != null)
    and (index("UMask=0077") != null) and (.[index("--") + 1:] == [$self, "--trabajo", "acme"])' <<<"${lines[0]}"
}

@test "dump: con las bases detenidas vuelca sus datadirs, cifra SOLO para la pública del tenant, sube a retiro/<id>/<fecha>/ y no deja datos en el nodo" {
  export STUB_SYSTEMD_EJECUTAR=1
  run "$D" acme
  [ "$status" -eq 1 ]
  run "$D" acme
  [ "$status" -eq 0 ] || { echo "$output"; cat "$ACC_RETIRO/acme/.error" 2> /dev/null; return 1; }
  V="$STUB_R2/$PREF/volcado.tar.zst.age" M="$STUB_R2/$PREF/manifiesto.json" L="$STUB_R2/$PREF/listado.txt.age"
  [ -f "$V" ] && [ -f "$M" ] && [ -f "$L" ]
  sha=$(sha256sum "$V" | cut -d' ' -f1)
  msha=$(sha256sum "$M" | cut -d' ' -f1)
  bytes=$(stat -c %s "$V")
  [ "$output" = "{\"ok\":true,\"ubicacion\":\"retiro/acme/20261201T000000Z\",\"sha256\":\"$sha\",\"bytes\":$bytes,\"creado_en\":\"2026-12-01T00:00:00Z\",\"manifiesto_sha256\":\"$msha\"}" ]
  # Solo la privada del tenant lo abre; otra identidad (p. ej. la del depósito), no.
  run ! "$AGE_REAL" -d -i "$BATS_TEST_TMPDIR/otra.key" "$V"
  "$AGE_REAL" -d -i "$BATS_TEST_TMPDIR/tenant.key" "$V" | zstd -dq | tar -tf - > "$BATS_TEST_TMPDIR/lista"
  grep -qx 'manifest.json' "$BATS_TEST_TMPDIR/lista"
  grep -qx 'archivos/wp/index.php' "$BATS_TEST_TMPDIR/lista"
  grep -qx 'archivos/wpdb/ibdata1' "$BATS_TEST_TMPDIR/lista"
  grep -qx 'archivos/odoodb/PG_VERSION' "$BATS_TEST_TMPDIR/lista"
  run ! grep -q 'odoo-conf' "$BATS_TEST_TMPDIR/lista"
  n=$(wc -l < "$BATS_TEST_TMPDIR/lista")
  jq -e --arg sha "$sha" --argjson b "$bytes" --arg pub "$TENANT_PUB" --argjson n "$n" '
    .version == 1 and .client_id == "acme" and .proposito == "retiro" and .creado_en == "2026-12-01T00:00:00Z"
    and .bundle_version == "v0.4.0" and .destinatario == $pub
    and .cifrado == {archivo: "volcado.tar.zst.age", sha256: $sha, bytes: $b}
    and .contenido.entradas == $n and .listado.lineas == $n and .listado.archivo == "listado.txt.age"
    and .contenido.bases == [{nombre: "wordpress", modo: "datadir", bytes: 13}, {nombre: "odoo", modo: "datadir", bytes: 17}]
    and .contenido.volumenes == [{nombre: "odoo", bytes: 10, archivos: 1}, {nombre: "wp", bytes: 15, archivos: 1}]' "$M"
  # El manifiesto va en claro: sin nombres de archivos del tenant.
  run ! grep -q 'index.php' "$M"
  # El listado (con nombres) viaja cifrado para la misma pública; su huella en claro está en el manifiesto.
  "$AGE_REAL" -d -i "$BATS_TEST_TMPDIR/tenant.key" "$L" > "$BATS_TEST_TMPDIR/listado"
  [ "$(sha256sum < "$BATS_TEST_TMPDIR/listado" | cut -d' ' -f1)" = "$(jq -r .listado.sha256_claro "$M")" ]
  [ "$(wc -l < "$BATS_TEST_TMPDIR/listado")" -eq "$n" ]
  # En el nodo solo queda el estado (sin datos del tenant ni temporales).
  [ -z "$(find "$ACC_RETIRO/acme" -mindepth 1 ! -name estado.json ! -name .lock)" ]
  [ "$(stat -c %a "$ACC_RETIRO/acme/estado.json")" = 600 ]
  [ "$(stat -c %a "$ACC_RETIRO/acme")" = 700 ]
  jq -e --arg sha "$sha" --arg msha "$msha" '.sha256 == $sha and .manifiesto_sha256 == $msha
    and .creado_epoch == 1796083200 and .ubicacion == "retiro/acme/20261201T000000Z"' "$ACC_RETIRO/acme/estado.json"
}

@test "dump: age recibe un único destinatario (-r con la pública del tenant), nunca -R, -i ni -d" {
  export STUB_SYSTEMD_EJECUTAR=1
  run "$D" acme
  run llamadas age
  [ "${#lines[@]}" -eq 2 ]
  for l in "${lines[@]}"; do
    jq -e --arg pub "$TENANT_PUB" '([.[] | select(. == "-r")] | length) == 1 and .[index("-r") + 1] == $pub
      and index("-R") == null and index("-i") == null and index("-d") == null' <<<"$l"
  done
}

@test "dump: rclone sube los tres objetos al prefijo retiro/ (nunca restic/), relee volcado y manifiesto, y la credencial va solo por el entorno" {
  export STUB_SYSTEMD_EJECUTAR=1
  run "$D" acme
  run llamadas rclone
  [ "$status" -eq 0 ]
  [ "${#lines[@]}" -ge 5 ]
  for l in "${lines[@]}"; do
    jq -e '.[-1] | startswith("hefestoretiro:hefesto-respaldos/retiro/acme/20261201T000000Z/")' <<<"$l"
  done
  printf '%s\n' "${lines[@]}" | jq -e -s \
    'map(select(.[0] == "copyto") | .[-1] | split("/") | last) | sort == ["listado.txt.age", "manifiesto.json", "volcado.tar.zst.age"]'
  printf '%s\n' "${lines[@]}" | jq -e -s \
    'map(select(.[0] == "cat") | .[-1] | split("/") | last) | sort == ["manifiesto.json", "volcado.tar.zst.age"]'
  run ! grep -rqa 'restic' "$STUB_DIR/rclone"
  sin_credencial_en_argv
  for e in "$STUB_DIR"/rclone/*.entorno; do
    grep -qx "RCLONE_CONFIG_HEFESTORETIRO_SECRET_ACCESS_KEY=$R2_SECRETO" "$e"
  done
}

@test "dump: idempotente; con un volcado verificado devuelve la misma línea sin lanzar ni subir nada, aunque el disco ya no esté" {
  export STUB_SYSTEMD_EJECUTAR=1
  run "$D" acme
  run "$D" acme
  [ "$status" -eq 0 ]
  primero=$output
  n_sr=$(find "$STUB_DIR/systemd-run" -name '*.argv' | wc -l)
  n_rc=$(find "$STUB_DIR/rclone" -name '*.argv' | wc -l)
  export ACC_AHORA=1796090400
  : > "$STUB_MONTADOS"
  run "$D" acme
  [ "$status" -eq 0 ]
  [ "$output" = "$primero" ]
  [ "$(find "$STUB_DIR/systemd-run" -name '*.argv' | wc -l)" -eq "$n_sr" ]
  [ "$(find "$STUB_DIR/rclone" -name '*.argv' | wc -l)" -eq "$n_rc" ]
}

@test "dump: con las bases corriendo hace dumps lógicos (pg_dump como odoo_app), sin sus datadirs, y el manifiesto los mide" {
  export STUB_SYSTEMD_EJECUTAR=1 STUB_WP_DB=c0ffee0000a1 STUB_ODOO_DB=c0ffee0000b2
  run "$D" acme
  run "$D" acme
  [ "$status" -eq 0 ] || { echo "$output"; cat "$ACC_RETIRO/acme/.error" 2> /dev/null; return 1; }
  M="$STUB_R2/$PREF/manifiesto.json"
  jq -e '.contenido.bases == [{nombre: "wordpress", modo: "dump", bytes: 22}, {nombre: "odoo", modo: "dump", bytes: 19}]' "$M"
  "$AGE_REAL" -d -i "$BATS_TEST_TMPDIR/tenant.key" "$STUB_R2/$PREF/volcado.tar.zst.age" | zstd -dq | tar -tf - \
    > "$BATS_TEST_TMPDIR/lista"
  grep -qx 'dumps/wordpress.sql' "$BATS_TEST_TMPDIR/lista"
  grep -qx 'dumps/odoo.dump' "$BATS_TEST_TMPDIR/lista"
  run ! grep -q 'archivos/wpdb' "$BATS_TEST_TMPDIR/lista"
  [ "$(jq .contenido.entradas "$M")" -eq "$(wc -l < "$BATS_TEST_TMPDIR/lista")" ]
  run llamadas docker
  printf '%s\n' "${lines[@]}" | jq -e -s \
    'any(.[]; .[0] == "exec" and index("c0ffee0000b2") != null and index("pg_dump") != null and index("odoo_app") != null)'
}

@test "dump: un tenant sin bases ni archivos no se sube (volcado_vacio, informado una vez) y no queda estado" {
  mkdir -p "$ACC_TENANTS/vacio/wp"
  printf '%s\n' "$ACC_TENANTS/vacio" >> "$STUB_MONTADOS"
  printf 'PLAN=basico\nEXTRA=0\nGIB=10\n' > "$ACC_ESTADO/vacio.conf"
  cp "$HEFESTO_CONF/retiro-age/acme.pub" "$HEFESTO_CONF/retiro-age/vacio.pub"
  export STUB_SYSTEMD_EJECUTAR=1
  run "$D" vacio
  [ "$output" = '{"ok":false,"error":"volcado_en_curso","accion":"iniciada"}' ]
  run "$D" vacio
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"volcado_fallido","motivo":"volcado_vacio"}' ]
  [ ! -e "$ACC_RETIRO/vacio/estado.json" ]
  [ ! -d "$STUB_R2/hefesto-respaldos/retiro/vacio" ]
  run "$D" vacio
  [ "$output" = '{"ok":false,"error":"volcado_en_curso","accion":"iniciada"}' ]
}

@test "dump: un dump de base vacío (0 bytes) es un error, no un volcado" {
  export STUB_SYSTEMD_EJECUTAR=1 STUB_WP_DB=c0ffee0000a1 STUB_EXEC_VACIO=1
  run "$D" acme
  run "$D" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"volcado_fallido","motivo":"dump_vacio"}' ]
  [ ! -d "$STUB_R2/hefesto-respaldos/retiro/acme" ]
}

@test "dump: si lo que quedó en R2 no tiene la huella calculada (subida truncada), falla, borra lo subido y no deja estado" {
  export STUB_SYSTEMD_EJECUTAR=1 STUB_RCLONE_TRUNCAR=1
  run "$D" acme
  run "$D" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"volcado_fallido","motivo":"subida_corrupta"}' ]
  [ ! -e "$ACC_RETIRO/acme/estado.json" ]
  [ ! -d "$STUB_R2/$PREF" ]
  [ -z "$(find "$ACC_RETIRO/acme" -name '*.age')" ]
}

@test "dump: si la subida falla, subida_fallida y sin estado" {
  export STUB_SYSTEMD_EJECUTAR=1 STUB_RCLONE_FALLA=copyto
  run "$D" acme
  run "$D" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"volcado_fallido","motivo":"subida_fallida"}' ]
  [ ! -e "$ACC_RETIRO/acme/estado.json" ]
}

@test "dump: sin pública, pública inválida, sin credencial R2, prefijo en conflicto o sin disco: se niega sin lanzar nada" {
  mv "$HEFESTO_CONF/retiro-age/acme.pub" "$BATS_TEST_TMPDIR/acme.pub"
  run "$D" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"sin_clave_retiro"}' ]
  printf 'no-es-age\n' > "$HEFESTO_CONF/retiro-age/acme.pub"
  chmod 0644 "$HEFESTO_CONF/retiro-age/acme.pub"
  run "$D" acme
  [ "$output" = '{"ok":false,"error":"clave_retiro_invalida"}' ]
  cp "$BATS_TEST_TMPDIR/acme.pub" "$HEFESTO_CONF/retiro-age/acme.pub"
  mv "$HEFESTO_CONF/retiro-r2.env" "$BATS_TEST_TMPDIR/r2.env"
  run "$D" acme
  [ "$output" = '{"ok":false,"error":"sin_credencial_r2_retiro"}' ]
  mv "$BATS_TEST_TMPDIR/r2.env" "$HEFESTO_CONF/retiro-r2.env"
  printf 'RESPALDOS_PREFIJO=retiro\n' > "$HEFESTO_CONF/acciones.conf"
  run "$D" acme
  [ "$output" = '{"ok":false,"error":"prefijo_en_conflicto"}' ]
  printf 'RESPALDOS_PREFIJO=restic\n' > "$HEFESTO_CONF/acciones.conf"
  : > "$STUB_MONTADOS"
  run "$D" acme
  [ "$output" = '{"ok":false,"error":"tenant_sin_disco"}' ]
  [ ! -d "$STUB_DIR/systemd-run" ]
  [ ! -d "$STUB_DIR/rclone" ]
}

@test "dump: con el trabajo corriendo (candado tomado) responde en curso sin lanzar otro" {
  mkdir -p "$ACC_RETIRO/acme"
  exec 9>> "$ACC_RETIRO/acme/.lock"
  flock -n 9
  run "$D" acme
  exec 9>&-
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"volcado_en_curso"}' ]
  [ ! -d "$STUB_DIR/systemd-run" ]
}

@test "dump: id inválido, servidor o nfc → 2 sin JSON" {
  for a in '' 'Acme' 'acme beta' 'servidor' 'nfc' '../x' 'ab'; do
    # shellcheck disable=SC2086
    run "$D" $a
    [ "$status" -eq 2 ] || { echo "aceptó [$a]"; return 1; }
    [[ "$output" != *'"ok"'* ]]
  done
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 2 --rojo '~/bin/carga-segura tenant-volcado-retiro-t2 -- bash -c "PATH=/usr/bin:\$PATH bats tests/acciones-retiro-volcado.bats tests/acciones-retiro-lib.bats && shellcheck -x roles/tenants_host/files/acciones/tenant-retire-dump"'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 2 '~/bin/carga-segura tenant-volcado-retiro-t2 -- bash -c "PATH=/usr/bin:\$PATH bats tests/acciones-retiro-volcado.bats tests/acciones-retiro-lib.bats && shellcheck -x roles/tenants_host/files/acciones/tenant-retire-dump"'` → 0.
- Commit: `git commit --only -- roles/tenants_host/files/acciones/tenant-retire-dump tests/acciones-retiro-volcado.bats -m "acciones: tenant-retire-dump vuelca, cifra para la pública del tenant, sube a retiro/ y relee la huella antes de darlo por hecho"`.

## Tarea 3: `tenant-retire-verify <id>`

Archivo nuevo: `roles/tenants_host/files/acciones/tenant-retire-verify` (0755). Orden: uso → `estado.json` (si falta,
`sin_volcado`) → candado `flock -n` (`volcado_en_curso`) → `r2_retiro_cargar` (`sin_credencial_r2_retiro`) →
`rclone_ausente` → `r2_retiro lsjson --files-only --contimeout 10s --timeout 30s --retries 1
"hefestoretiro:$R2R_BUCKET/<ubicacion>/"` (rc 3 → `volcado_ausente`; otro ≠ 0 → `consulta_fallida`) → falta
`volcado.tar.zst.age` → `volcado_ausente`; su `Size` ≠ `bytes` del estado → `volcado_truncado`; falta `listado.txt.age`
→ `listado_ausente`; falta `manifiesto.json` → `manifiesto_ausente` → `r2_retiro cat …/manifiesto.json | head -c 65536`
(rc ≠ 0 → `consulta_fallida`), sha256 ≠ `manifiesto_sha256` del estado, o `cifrado.sha256`/`cifrado.bytes` ≠ estado, o
`contenido.entradas` ≠ `listado.lineas` → `manifiesto_alterado` → `contenido.entradas` = 0 o (todas las bases con 0
bytes y todos los volúmenes con 0 bytes) → `volcado_vacio` → 0 con la línea del contrato. **No descarga el volcado ni
llama a age.** `ubicacion` del estado validada con `^retiro/<id>/[0-9]{8}T[0-9]{6}Z$` (`estado_invalido`, 1).

```bash
#!/usr/bin/env bats
# tests/acciones-retiro-verificar.bats
bats_require_minimum_version 1.5.0
load ayudante
load retiro-ayudante

D="$RAIZ/roles/tenants_host/files/acciones/tenant-retire-dump"
VF="$RAIZ/roles/tenants_host/files/acciones/tenant-retire-verify"
PREF="hefesto-respaldos/retiro/acme/20261201T000000Z"

setup() { preparar_retiro; }

# volcar_acme: un volcado real de acme en el R2 falso; su línea queda en $BATS_TEST_TMPDIR/volcado.json.
volcar_acme() {
  STUB_SYSTEMD_EJECUTAR=1 "$D" acme > /dev/null || true
  STUB_SYSTEMD_EJECUTAR=1 "$D" acme > "$BATS_TEST_TMPDIR/volcado.json"
}

@test "verify: tamaño en R2 y huella del manifiesto contra lo registrado al subir; devuelve el contenido por base y volumen" {
  volcar_acme
  run "$VF" acme
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  jq -e --slurpfile d "$BATS_TEST_TMPDIR/volcado.json" --slurpfile m "$STUB_R2/$PREF/manifiesto.json" '
    .ok == true and .ubicacion == $d[0].ubicacion and .sha256 == $d[0].sha256 and .bytes == $d[0].bytes
    and .creado_en == $d[0].creado_en and .manifiesto_sha256 == $d[0].manifiesto_sha256
    and .contenido == $m[0].contenido
    and .contenido.bases == [{nombre: "wordpress", modo: "datadir", bytes: 13}, {nombre: "odoo", modo: "datadir", bytes: 17}]
    and .contenido.volumenes == [{nombre: "odoo", bytes: 10, archivos: 1}, {nombre: "wp", bytes: 15, archivos: 1}]
    and .contenido.entradas > 0
    and (keys == ["bytes", "contenido", "creado_en", "manifiesto_sha256", "ok", "sha256", "ubicacion"])' <<<"$output"
  sin_credencial_en_argv
}

@test "verify: no descarga el volcado ni descifra nada en el nodo (lista el prefijo y lee solo el manifiesto)" {
  volcar_acme
  rm -rf "$STUB_DIR/rclone" "$STUB_DIR/age"
  run "$VF" acme
  [ "$status" -eq 0 ]
  run llamadas rclone
  printf '%s\n' "${lines[@]}" | jq -e -s 'map(.[0]) | sort == ["cat", "lsjson"]'
  printf '%s\n' "${lines[@]}" | jq -e -s \
    'map(select(.[0] == "cat") | .[-1]) == ["hefestoretiro:hefesto-respaldos/retiro/acme/20261201T000000Z/manifiesto.json"]'
  [ ! -d "$STUB_DIR/age" ]
}

@test "verify: un volcado truncado en R2 (tamaño distinto del registrado) → volcado_truncado" {
  volcar_acme
  V="$STUB_R2/$PREF/volcado.tar.zst.age"
  truncate -s "$(($(stat -c %s "$V") / 2))" "$V"
  run "$VF" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"volcado_truncado"}' ]
}

@test "verify: manifiesto cambiado en R2 → manifiesto_alterado" {
  volcar_acme
  M="$STUB_R2/$PREF/manifiesto.json"
  jq -c '.contenido.entradas = 999' "$M" > "$M.x"
  mv "$M.x" "$M"
  run "$VF" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"manifiesto_alterado"}' ]
}

@test "verify: un manifiesto coherente pero vacío (0 entradas, sin bytes) → volcado_vacio" {
  volcar_acme
  M="$STUB_R2/$PREF/manifiesto.json" E="$ACC_RETIRO/acme/estado.json"
  jq -c '.contenido = {bases: [{nombre: "wordpress", modo: "ausente", bytes: 0}, {nombre: "odoo", modo: "ausente", bytes: 0}], volumenes: [], entradas: 0} | .listado.lineas = 0' \
    "$M" > "$M.x"
  mv "$M.x" "$M"
  jq -c --arg s "$(sha256sum "$M" | cut -d' ' -f1)" '.manifiesto_sha256 = $s' "$E" > "$E.x"
  mv "$E.x" "$E"
  run "$VF" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"volcado_vacio"}' ]
}

@test "verify: objetos que faltan → listado_ausente, manifiesto_ausente o volcado_ausente" {
  volcar_acme
  mv "$STUB_R2/$PREF/listado.txt.age" "$BATS_TEST_TMPDIR/l"
  run "$VF" acme
  [ "$output" = '{"ok":false,"error":"listado_ausente"}' ]
  mv "$BATS_TEST_TMPDIR/l" "$STUB_R2/$PREF/listado.txt.age"
  mv "$STUB_R2/$PREF/manifiesto.json" "$BATS_TEST_TMPDIR/m"
  run "$VF" acme
  [ "$output" = '{"ok":false,"error":"manifiesto_ausente"}' ]
  mv "$BATS_TEST_TMPDIR/m" "$STUB_R2/$PREF/manifiesto.json"
  rm "$STUB_R2/$PREF/volcado.tar.zst.age"
  run "$VF" acme
  [ "$output" = '{"ok":false,"error":"volcado_ausente"}' ]
  rm -rf "$STUB_R2/$PREF"
  run "$VF" acme
  [ "$output" = '{"ok":false,"error":"volcado_ausente"}' ]
}

@test "verify: sin volcado, trabajo corriendo, R2 que no responde, sin credencial, estado manipulado" {
  run "$VF" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"sin_volcado"}' ]
  volcar_acme
  exec 9>> "$ACC_RETIRO/acme/.lock"
  flock -n 9
  run "$VF" acme
  exec 9>&-
  [ "$output" = '{"ok":false,"error":"volcado_en_curso"}' ]
  STUB_RCLONE_RC=1 run "$VF" acme
  [ "$output" = '{"ok":false,"error":"consulta_fallida"}' ]
  E="$ACC_RETIRO/acme/estado.json"
  cp "$E" "$BATS_TEST_TMPDIR/estado.bueno"
  jq -c '.ubicacion = "restic/acme"' "$BATS_TEST_TMPDIR/estado.bueno" > "$E"
  run "$VF" acme
  [ "$output" = '{"ok":false,"error":"estado_invalido"}' ]
  cp "$BATS_TEST_TMPDIR/estado.bueno" "$E"
  mv "$HEFESTO_CONF/retiro-r2.env" "$BATS_TEST_TMPDIR/r2.env"
  run "$VF" acme
  [ "$output" = '{"ok":false,"error":"sin_credencial_r2_retiro"}' ]
}

@test "verify: id inválido → 2" {
  for a in '' 'Acme' 'acme beta' 'servidor' 'nfc'; do
    # shellcheck disable=SC2086
    run "$VF" $a
    [ "$status" -eq 2 ] || { echo "aceptó [$a]"; return 1; }
  done
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 3 --rojo '~/bin/carga-segura tenant-volcado-retiro-t3 -- bash -c "PATH=/usr/bin:\$PATH bats tests/acciones-retiro-verificar.bats && shellcheck -x roles/tenants_host/files/acciones/tenant-retire-verify"'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 3 '~/bin/carga-segura tenant-volcado-retiro-t3 -- bash -c "PATH=/usr/bin:\$PATH bats tests/acciones-retiro-verificar.bats && shellcheck -x roles/tenants_host/files/acciones/tenant-retire-verify"'` → 0.
- Commit: `git commit --only -- roles/tenants_host/files/acciones/tenant-retire-verify tests/acciones-retiro-verificar.bats -m "acciones: tenant-retire-verify comprueba tamaño y manifiesto contra el estado del nodo y devuelve el contenido por base y volumen"`.

## Tarea 4: `tenant-dump-delete <id>`

Archivo nuevo: `roles/tenants_host/files/acciones/tenant-dump-delete` (0755). Orden: uso → sin `estado.json`: la última
`constancia-*.json` (orden por nombre) tal cual y 0, o `{"ok":true,"sin_volcado":true}` y 0 → candado `flock -n`
(`volcado_en_curso`), **retenido** hasta terminar → `ubicacion` con `^retiro/<id>/[0-9]{8}T[0-9]{6}Z$` y `creado_epoch`
entero (`estado_invalido`) → mínimo = `max(1416, RETIRO_MIN_HORAS de acciones.conf ^[0-9]{1,5}$)` horas; `ahora <
creado_epoch + mínimo·3600` → `{"ok":false,"error":"volcado_vigente","borrable_desde":"<ISO Z>"}` sin llamar a R2 →
`r2_retiro_cargar` → `rclone_ausente` → `lsjson --files-only` del prefijo (rc 3 → 0 objetos; otro ≠ 0 →
`consulta_fallida`) → `purge "hefestoretiro:$R2R_BUCKET/<ubicacion>"` con `--contimeout 10s --timeout 30s --retries 1`
(0 o 3 bien; otro → `borrado_fallido`) → `lsjson` otra vez: rc 3 o `[]` bien; si queda algo → `borrado_incompleto` →
constancia (contrato; `objetos` = los listados antes de borrar) a `constancia-<fecha>.json` (0600, atómico), `rm
estado.json`, `logger -t hefesto-retiro -p auth.notice -- "VOLCADO_BORRADO id=<id> ubicacion=<u> sha256=<h>"` (con
`cfg LOGGER_BIN /usr/bin/logger`; error ignorado), imprimir la constancia. `ahora` y `borrado_en` salen de `ACC_AHORA`
como en la tarea 2.

```bash
#!/usr/bin/env bats
# tests/acciones-retiro-borrar.bats
bats_require_minimum_version 1.5.0
load ayudante
load retiro-ayudante

D="$RAIZ/roles/tenants_host/files/acciones/tenant-retire-dump"
X="$RAIZ/roles/tenants_host/files/acciones/tenant-dump-delete"
PREF="hefesto-respaldos/retiro/acme/20261201T000000Z"

setup() {
  preparar_retiro
  export LOGGER_BIN="$BATS_TEST_TMPDIR/bin/logger"
  printf '#!/usr/bin/env bash\nmkdir -p "$STUB_DIR/logger"\nprintf "%%s\\0" "$@" > "$STUB_DIR/logger/$(date +%%s%%N).argv"\n' > "$LOGGER_BIN"
  chmod +x "$LOGGER_BIN"
}

volcar_acme() {
  STUB_SYSTEMD_EJECUTAR=1 "$D" acme > /dev/null || true
  STUB_SYSTEMD_EJECUTAR=1 "$D" acme > "$BATS_TEST_TMPDIR/volcado.json"
}
cuantas_rclone() { find "$STUB_DIR/rclone" -name '*.argv' 2> /dev/null | wc -l; }

@test "delete: antes de 59 días se niega (volcado_vigente, con desde cuándo) sin llamar a R2; RETIRO_MIN_HORAS no baja del piso" {
  volcar_acme
  n=$(cuantas_rclone)
  export ACC_AHORA=$((1796083200 + 58 * 86400))
  run "$X" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"volcado_vigente","borrable_desde":"2027-01-29T00:00:00Z"}' ]
  printf 'RESPALDOS_PREFIJO=restic\nRETIRO_MIN_HORAS=1\n' > "$HEFESTO_CONF/acciones.conf"
  run "$X" acme
  [ "$output" = '{"ok":false,"error":"volcado_vigente","borrable_desde":"2027-01-29T00:00:00Z"}' ]
  [ -f "$STUB_R2/$PREF/volcado.tar.zst.age" ]
  [ "$(cuantas_rclone)" -eq "$n" ]
}

@test "delete: a los 60 días borra el prefijo del volcado, comprueba que no quede nada y deja constancia sin datos del tenant" {
  volcar_acme
  sha=$(jq -r .sha256 "$BATS_TEST_TMPDIR/volcado.json")
  bytes=$(jq .bytes "$BATS_TEST_TMPDIR/volcado.json")
  export ACC_AHORA=$((1796083200 + 60 * 86400))
  run "$X" acme
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "$output" = "{\"ok\":true,\"ubicacion\":\"retiro/acme/20261201T000000Z\",\"sha256\":\"$sha\",\"bytes\":$bytes,\"creado_en\":\"2026-12-01T00:00:00Z\",\"borrado_en\":\"2027-01-30T00:00:00Z\",\"objetos\":3}" ]
  [ ! -d "$STUB_R2/$PREF" ]
  [ ! -e "$ACC_RETIRO/acme/estado.json" ]
  C="$ACC_RETIRO/acme/constancia-20261201T000000Z.json"
  [ "$(cat "$C")" = "$output" ]
  [ "$(stat -c %a "$C")" = 600 ]
  run llamadas rclone
  printf '%s\n' "${lines[@]}" | jq -e -s \
    'any(.[]; .[0] == "purge" and .[-1] == "hefestoretiro:hefesto-respaldos/retiro/acme/20261201T000000Z")'
  printf '%s\n' "${lines[@]}" | jq -e -s \
    '[.[] | select(.[0] == "purge")] | all(.[-1] | startswith("hefestoretiro:hefesto-respaldos/retiro/acme/"))'
  sin_credencial_en_argv
  run llamadas logger
  jq -e --arg sha "$sha" 'index("hefesto-retiro") != null
    and (.[-1] == "VOLCADO_BORRADO id=acme ubicacion=retiro/acme/20261201T000000Z sha256=\($sha)")' <<<"${lines[0]}"
}

@test "delete: idempotente (la segunda vez la misma constancia sin llamar a R2); sin volcado nunca → sin_volcado" {
  run "$X" acme
  [ "$status" -eq 0 ]
  [ "$output" = '{"ok":true,"sin_volcado":true}' ]
  volcar_acme
  export ACC_AHORA=$((1796083200 + 60 * 86400))
  run "$X" acme
  [ "$status" -eq 0 ]
  primero=$output
  n=$(cuantas_rclone)
  run "$X" acme
  [ "$status" -eq 0 ]
  [ "$output" = "$primero" ]
  [ "$(cuantas_rclone)" -eq "$n" ]
}

@test "delete: si R2 no deja borrar (Bucket Lock) error y el estado sigue para reintentar" {
  volcar_acme
  export ACC_AHORA=$((1796083200 + 60 * 86400))
  STUB_RCLONE_BLOQUEO=1 run "$X" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"borrado_fallido"}' ]
  [ -f "$ACC_RETIRO/acme/estado.json" ]
  [ -z "$(find "$ACC_RETIRO/acme" -name 'constancia-*')" ]
}

@test "delete: si después de borrar sigue habiendo objetos → borrado_incompleto, sin constancia" {
  volcar_acme
  export ACC_AHORA=$((1796083200 + 60 * 86400))
  STUB_RCLONE_PURGE_NO_BORRA=1 run "$X" acme
  [ "$status" -eq 1 ]
  [ "$output" = '{"ok":false,"error":"borrado_incompleto"}' ]
  [ -f "$ACC_RETIRO/acme/estado.json" ]
  [ -z "$(find "$ACC_RETIRO/acme" -name 'constancia-*')" ]
}

@test "delete: un estado con una ubicación fuera de retiro/<id>/<fecha> no se borra (estado_invalido, sin purge)" {
  volcar_acme
  export ACC_AHORA=$((1796083200 + 60 * 86400))
  E="$ACC_RETIRO/acme/estado.json"
  cp "$E" "$BATS_TEST_TMPDIR/estado.bueno"
  for u in 'restic/acme' 'retiro/beta/20261201T000000Z' 'retiro/acme/../../restic/acme' 'retiro/acme' ''; do
    jq -c --arg u "$u" '.ubicacion = $u' "$BATS_TEST_TMPDIR/estado.bueno" > "$E"
    run "$X" acme
    [ "$status" -eq 1 ] || { echo "aceptó [$u]"; return 1; }
    [ "$output" = '{"ok":false,"error":"estado_invalido"}' ]
  done
  run llamadas rclone
  printf '%s\n' "${lines[@]}" | jq -e -s 'all(.[]; .[0] != "purge")'
  [ -d "$STUB_R2/$PREF" ]
}

@test "delete: con el trabajo de volcado corriendo → volcado_en_curso; id inválido → 2" {
  volcar_acme
  exec 9>> "$ACC_RETIRO/acme/.lock"
  flock -n 9
  ACC_AHORA=$((1796083200 + 60 * 86400)) run "$X" acme
  exec 9>&-
  [ "$output" = '{"ok":false,"error":"volcado_en_curso"}' ]
  for a in '' 'Acme' 'acme beta' 'servidor' 'nfc'; do
    # shellcheck disable=SC2086
    run "$X" $a
    [ "$status" -eq 2 ] || { echo "aceptó [$a]"; return 1; }
  done
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 4 --rojo '~/bin/carga-segura tenant-volcado-retiro-t4 -- bash -c "PATH=/usr/bin:\$PATH bats tests/acciones-retiro-borrar.bats && shellcheck -x roles/tenants_host/files/acciones/tenant-dump-delete"'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 4 '~/bin/carga-segura tenant-volcado-retiro-t4 -- bash -c "PATH=/usr/bin:\$PATH bats tests/acciones-retiro-borrar.bats && shellcheck -x roles/tenants_host/files/acciones/tenant-dump-delete"'` → 0.
- Commit: `git commit --only -- roles/tenants_host/files/acciones/tenant-dump-delete tests/acciones-retiro-borrar.bats -m "acciones: tenant-dump-delete borra el volcado de retiro desde el día 59 de vida y deja constancia (Ley 21.719)"`.

## Tarea 5: `ops-dispatch` — los tres verbos en la lista cerrada, con plazo

Archivo: `roles/tenants_host/files/ops-dispatch`.
- Encabezado (`:12-18`): agregar `tenant-retire-dump <id> · tenant-retire-verify <id> · tenant-dump-delete <id>` (con
  plazo propio).
- `TIMEOUT=$(cfg OPS_TIMEOUT /usr/bin/timeout)` junto a `SUDO`.
- `VERBOS_OPS` (`:141-142`) += `[tenant-retire-dump]=1 [tenant-retire-verify]=1 [tenant-dump-delete]=1`.
- `declare -A TIEMPO_MAX=([tenant-retire-dump]=30 [tenant-retire-verify]=45 [tenant-dump-delete]=50)` con un comentario:
  segundos, bajo los 60 s de n8n y los 150 s del puente; el trabajo largo del volcado va aparte con `systemd-run`.
- Aridad (`:163`): agregar los tres al grupo `tenant-host-remove | verify-first-backup | backups-purge | odoo-info`.
- Ejecución, rama `*)` (`:268`): si `TIEMPO_MAX[$verbo]` existe, `"$TIMEOUT" -k 5 "${TIEMPO_MAX[$verbo]}" "$SUDO" -n
  "$script" "${args[@]}" < /dev/null || rc=$?`; con `rc` 124 o 137 imprimir
  `{"ok":false,"error":"tiempo_agotado","accion":"<verbo>"}` y dejar `rc=124`. Los demás verbos, sin cambios.

```bash
#!/usr/bin/env bats
# tests/ops-dispatch-retiro.bats
bats_require_minimum_version 1.5.0
load ayudante
load retiro-ayudante

O="$RAIZ/roles/tenants_host/files/ops-dispatch"

setup() {
  unset SSH_CONNECTION SUDO_USER
  export STUB_LOG="$BATS_TEST_TMPDIR/llamadas.log" STUB_STDIN="$BATS_TEST_TMPDIR/stdin" STUB_DIR="$BATS_TEST_TMPDIR/stubs"
  export OPS_SUDO="$RAIZ/tests/stubs/tenants-sudo" OPS_TIMEOUT="$RAIZ/tests/stubs/retiro-timeout"
  export OPS_ESTADO="$BATS_TEST_TMPDIR/estado-ops" OPS_ACCIONES="$BATS_TEST_TMPDIR/acciones"
  export HEFESTO_CONF="$BATS_TEST_TMPDIR/etc" LOGGER_BIN="$BATS_TEST_TMPDIR/logger"
  printf '#!/usr/bin/env bash\necho "logger $*" >> "$STUB_LOG"\n' > "$LOGGER_BIN"
  chmod +x "$LOGGER_BIN"
  mkdir -p "$OPS_ESTADO" "$OPS_ACCIONES" "$HEFESTO_CONF" "$STUB_DIR"
  : > "$STUB_LOG"
}

llamar() { SSH_ORIGINAL_COMMAND=$2 run "$O" "$1" < /dev/null; }
backend_llamado() { grep '^sudo ' "$STUB_LOG" | grep -v hefesto-ops-registrar || true; }
instalar() {
  printf '#!/bin/sh\n' > "$OPS_ACCIONES/$1"
  chmod 755 "$OPS_ACCIONES/$1"
}

@test "retiro: los tres verbos están en la lista cerrada con un id; aridad, id inválido o verbos parecidos → 126 sin ejecutar nada" {
  for c in 'tenant-retire-dump' 'tenant-retire-dump acme beta' 'tenant-retire-dump Acme' 'tenant-retire-dump ../x' \
    'tenant-retire-verify' 'tenant-retire-verify acme 1' 'tenant-dump-delete' 'tenant-dump-delete acme --forzar' \
    'tenant-dump-delete ab' 'tenant-retire-restore acme' 'tenant-dump-list acme' 'TENANT-RETIRE-DUMP acme'; do
    llamar ops "$c"
    [ "$status" -eq 126 ] || { echo "aceptó: [$c]"; return 1; }
  done
  for c in 'tenant-retire-dump acme' 'tenant-retire-verify acme' 'tenant-dump-delete acme'; do
    llamar escrow "$c"
    [ "$status" -eq 126 ] || { echo "aceptó en escrow: [$c]"; return 1; }
  done
  [ -z "$(backend_llamado)" ]
  [ ! -d "$STUB_DIR/timeout" ]
}

@test "retiro: sin script instalado → 69 accion_no_instalada (sin sudo ni timeout)" {
  for v in tenant-retire-dump tenant-retire-verify tenant-dump-delete; do
    llamar ops "$v acme"
    [ "$status" -eq 69 ] || { echo "$v → $status"; return 1; }
    [ "${lines[0]}" = "{\"ok\":false,\"error\":\"accion_no_instalada\",\"accion\":\"$v\"}" ]
  done
  [ -z "$(backend_llamado)" ]
  [ ! -d "$STUB_DIR/timeout" ]
}

@test "retiro: cada verbo corre por sudo bajo timeout con su plazo (30/45/50 s) y sin stdin" {
  declare -A plazo=([tenant-retire-dump]=30 [tenant-retire-verify]=45 [tenant-dump-delete]=50)
  for v in tenant-retire-dump tenant-retire-verify tenant-dump-delete; do
    instalar "$v"
    rm -rf "$STUB_DIR/timeout" "$STUB_STDIN"
    : > "$STUB_LOG"
    llamar ops "$v acme"
    [ "$status" -eq 0 ] || { echo "$v → $status $output"; return 1; }
    [ "$(backend_llamado)" = "sudo -n $OPS_ACCIONES/$v acme" ]
    esperado=$(jq -cn --arg s "$OPS_SUDO" --arg a "$OPS_ACCIONES/$v" --arg p "${plazo[$v]}" '["-k", "5", $p, $s, "-n", $a, "acme"]')
    [ "$(llamadas timeout)" = "$esperado" ] || { echo "$v: $(llamadas timeout)"; return 1; }
    ((${plazo[$v]} < 60))
    [ ! -e "$STUB_STDIN" ]
  done
}

@test "retiro: plazo agotado → 124 con JSON tiempo_agotado, y queda en el registro" {
  instalar tenant-retire-verify
  STUB_TIMEOUT_RC=124 llamar ops 'tenant-retire-verify acme'
  [ "$status" -eq 124 ]
  [ "$output" = '{"ok":false,"error":"tiempo_agotado","accion":"tenant-retire-verify"}' ]
  grep -qx 'logger -t ops-dispatch -p auth.info -- OPS_LLAMADA perfil=ops accion=tenant-retire-verify id=acme rc=124 motivo=- origen=-' "$STUB_LOG"
}

@test "retiro: los verbos de antes no pasan por timeout" {
  instalar verify-first-backup
  llamar ops 'verify-first-backup acme'
  [ "$status" -eq 0 ]
  [ "$(backend_llamado)" = "sudo -n $OPS_ACCIONES/verify-first-backup acme" ]
  [ ! -d "$STUB_DIR/timeout" ]
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 5 --rojo '~/bin/carga-segura tenant-volcado-retiro-t5 -- bash -c "PATH=/usr/bin:\$PATH bats tests/ops-dispatch-retiro.bats tests/ops-dispatch.bats && shellcheck -x roles/tenants_host/files/ops-dispatch"'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 5 '~/bin/carga-segura tenant-volcado-retiro-t5 -- bash -c "PATH=/usr/bin:\$PATH bats tests/ops-dispatch-retiro.bats tests/ops-dispatch.bats && shellcheck -x roles/tenants_host/files/ops-dispatch"'` → 0.
- Commit: `git commit --only -- roles/tenants_host/files/ops-dispatch tests/ops-dispatch-retiro.bats -m "ops-dispatch: tenant-retire-dump, tenant-retire-verify y tenant-dump-delete en la lista cerrada, con plazo propio bajo los 60 s de n8n"`.

## Tarea 6: rol `tenants_host` — instalación, credencial, públicas por tenant y validación

Archivos: `roles/tenants_host/vars/main.yml`, `defaults/main.yml`, `tasks/main.yml`, `tasks/validar.yml`,
`templates/retiro-r2.env.j2` (nuevo), `templates/acciones.conf.j2`, `tests/tenants-host.bats`.
- `vars/main.yml`: `tenants_host_acciones_posibles` += `tenant-retire-dump, tenant-retire-verify, tenant-dump-delete`
  (al final, en ese orden).
- `defaults/main.yml`: `tenants_host_acciones_externas` termina en `host-metrics, tenant-retire-dump,
  tenant-retire-verify, tenant-dump-delete]` (la primera línea no cambia) con un comentario de la decisión 8;
  `tenants_host_retiro_r2_endpoint: ""`, `_bucket: ""`, `_access_key_id: ""`, `_secret_access_key: ""` (comentario:
  bucket de respaldos de Hefesto, token *Object Read & Write* de ese bucket, solo en sops; nunca el de exportaciones);
  `tenants_host_retiro_min_horas: 1416`; `tenants_host_retiro_claves_dir: "{{ playbook_dir ~ '/../tenants' }}"`.
- `templates/retiro-r2.env.j2`: como `exports-r2.env.j2` con `RETIRO_R2_*`.
- `templates/acciones.conf.j2`: `RETIRO_MIN_HORAS={{ tenants_host_retiro_min_horas }}` después de `TRABAJO_ENTRADA_HORAS`.
- `tasks/main.yml`, después de «Retirar la credencial R2 del bucket de exportaciones (sin configurar)»:
  «Instalar la credencial R2 del volcado de retiro» (template, root 0600, `no_log: true`, `when:
  tenants_host_retiro_r2_endpoint | length > 0`); «Retirar la credencial R2 del volcado de retiro (sin configurar)»
  (`state: absent`, `when: … | length == 0`); «Crear el directorio de las públicas age de retiro» (`path:
  /etc/hefesto/retiro-age`, directory, root, `0755`); «Instalar las públicas age de retiro por tenant» (copy, `src:
  "{{ tenants_host_retiro_pub }}"`, `dest: "/etc/hefesto/retiro-age/{{ tenants_host_retiro_pub | basename |
  regex_replace('\\.age\\.pub$', '.pub') }}"`, root `0644`, `loop: "{{ query('ansible.builtin.fileglob',
  tenants_host_retiro_claves_dir ~ '/*.age.pub') | sort }}"`, `loop_var: tenants_host_retiro_pub`).
- `tasks/validar.yml`, después de «Validar la credencial R2 del bucket de exportaciones»: «Validar la credencial R2 del
  volcado de retiro» (los cuatro o ninguno, mismas regex que exports; bucket ≠ `tenants_host_exports_r2_bucket` cuando
  ambos están; `no_log: true`); «Validar el plazo mínimo y el prefijo del volcado de retiro»
  (`tenants_host_retiro_min_horas` entero entre 1416 y 8760, y `(respaldos_prefijo | default('restic')) != 'retiro'`:
  con ese prefijo `respaldo purgar` — vía `backups-purge` hoy o `hefesto-purga aprobar` tras IC-09 — borraría los
  volcados); «Validar las públicas age de retiro» (cada `*.age.pub` del directorio: nombre `^[a-z][a-z0-9]{2,19}
  \.age\.pub$` y contenido, sin el salto final, `^age1[02-9ac-hj-np-z]{58}$`, con `lookup('ansible.builtin.file', f)`).
- `tests/tenants-host.bats:765`: `ACCIONES=(render bootstrap brand-apply verify-first-backup export-tenant export-link
  backups-purge host-metrics coolify tenant-retire-dump tenant-retire-verify tenant-dump-delete)`; `:767` título
  «acciones: por defecto todas menos backups-purge (borra respaldos) y render (n8n ya no ve el compose: coolify)» sin
  cambios; `:772` el valor esperado pasa a `"coolify bootstrap brand-apply verify-first-backup export-tenant export-link
  host-metrics tenant-retire-dump tenant-retire-verify tenant-dump-delete"`.
- **Autorización r3 (explícita y acotada):** además de `:765-772`, se actualizan exactamente DOS tests existentes de
  `tests/tenants-host.bats`, y ningún otro test existente se toca (ni se relaja).
  - **#41** «verificador: las acciones esperadas salen de tenants_host_acciones_externas (servidor, luego defaults)»
    (`:569-576`): la segunda aserción lee los defaults ordenados (`acciones_esperadas` hace `sorted`), que ahora incluyen
    los tres verbos de retiro (`tenant-dump-delete`, `tenant-retire-dump`, `tenant-retire-verify`, que ordenan entre
    `host-metrics` y `verify-first-backup`). Texto viejo (`:574-575`):
    ```
      [ "$(acciones_esperadas "$BATS_TEST_TMPDIR/v2.yml" "$R/defaults/main.yml" | paste -sd,)" = \
        "bootstrap,brand-apply,coolify,export-link,export-tenant,host-metrics,verify-first-backup" ]
    ```
    Texto nuevo (solo cambia la cadena esperada):
    ```
      [ "$(acciones_esperadas "$BATS_TEST_TMPDIR/v2.yml" "$R/defaults/main.yml" | paste -sd,)" = \
        "bootstrap,brand-apply,coolify,export-link,export-tenant,host-metrics,tenant-dump-delete,tenant-retire-dump,tenant-retire-verify,verify-first-backup" ]
    ```
  - **#60** «acciones.conf: datos clave=valor que leen las acciones (nombre, dominio, bundle, respaldos)» (`:815-829`): el
    `acciones.conf` renderizado ahora termina con `RETIRO_MIN_HORAS` (esta tarea, valor 1416 = 59 días) y `RETIRO_EXIGIR`
    (commit 0311d2f, corrección H1; `tenants_host_retiro_exigir_volcado: true` renderiza `1`). Texto viejo (`:820-829`):
    ```
      diff <(grep -v '^#' "$BATS_TEST_TMPDIR/a") - <<'ESPERADO'
    SERVIDOR=vmi3479100
    DOMINIO_BASE=hefesto.example
    BUNDLE_DIR=/opt/hefesto/bundle/v0.4.0
    BUNDLE_VERSION=v0.4.0
    RESPALDOS_PREFIJO=restic
    RESPALDO_MAX_HORAS=26
    EXPORT_REUSO_HORAS=24
    TRABAJO_ENTRADA_HORAS=24
    ESPERADO
    ```
    Texto nuevo (se agregan dos líneas antes de `ESPERADO`, en este orden, que es el de `templates/acciones.conf.j2:18-19`):
    ```
      diff <(grep -v '^#' "$BATS_TEST_TMPDIR/a") - <<'ESPERADO'
    SERVIDOR=vmi3479100
    DOMINIO_BASE=hefesto.example
    BUNDLE_DIR=/opt/hefesto/bundle/v0.4.0
    BUNDLE_VERSION=v0.4.0
    RESPALDOS_PREFIJO=restic
    RESPALDO_MAX_HORAS=26
    EXPORT_REUSO_HORAS=24
    TRABAJO_ENTRADA_HORAS=24
    RETIRO_MIN_HORAS=1416
    RETIRO_EXIGIR=1
    ESPERADO
    ```
  - Antes de editar, el constructor comprueba que el texto viejo es literal el del archivo; si difiere, `bloqueo.md` y PARA.
- **#10 queda fuera del comando local, sin modificarlo:** «sudoers: solo los scripts fijos con sus subcomandos, sin pty ni
  registro de entrada; visudo lo acepta» (`:127`) falla en el Xeon con `unknown setting: 'log_input'` porque el `visudo`
  del Xeon es `visudo-rs`, que no entiende `log_input`; no es un defecto de la rama (falla igual en la base). El CI del PR
  corre en Ubuntu con el `visudo` de sudo, que sí lo entiende, y ahí el test corre y debe pasar. El comando local usa
  `--filter '^([^s]|s[^u]|su[^d]|sud[^o]|sudo[^e]|sudoe[^r]|sudoer[^s]|sudoers[^:]|sudoers:[^ ]|sudoers: [^s]|sudoers: s[^o]|sudoers: so[^l]|sudoers: sol[^o])'`
    (ERE de bats 1.13: selecciona todos los tests salvo los que empiezan por «sudoers: solo»; hoy es solo el #10; con ese
    filtro `bats --count` da 87 de 88). Si en el CI el #10 falla, es un rojo real y se arregla en `templates/sudoers.j2`.
- Al final de `tests/tenants-host.bats` (usa `validar`, `con`, `tarea`, `renderizar`, `$R`, `$T`, `$LLAVES` del archivo):

```bash
# --- volcado de retiro (plan tenant-volcado-retiro) -----------------------------------------------------------

R2R_ID=$(printf 'g%.0s' {1..32})
R2R_SECRETO=$(printf 'h%.0s' {1..64})
R2R_OK="{\"tenants_host_retiro_r2_endpoint\": \"https://00112233445566778899aabbccddeeff.r2.cloudflarestorage.com\",
  \"tenants_host_retiro_r2_bucket\": \"hefesto-respaldos\",
  \"tenants_host_retiro_r2_access_key_id\": \"$R2R_ID\", \"tenants_host_retiro_r2_secret_access_key\": \"$R2R_SECRETO\"}"

@test "retiro-r2: sin credencial por defecto; los cuatro o ninguno; endpoint de R2; nunca el bucket de exportaciones" {
  for v in endpoint bucket access_key_id secret_access_key; do
    grep -qx "tenants_host_retiro_r2_$v: \"\"" "$R/defaults/main.yml" || { echo "falta default $v"; return 1; }
  done
  run validar -e "$(con "$R2R_OK")"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  for malo in '{"tenants_host_retiro_r2_bucket": ""}' '{"tenants_host_retiro_r2_endpoint": "https://169.254.169.254"}' \
    '{"tenants_host_retiro_r2_endpoint": "http://00112233445566778899aabbccddeeff.r2.cloudflarestorage.com"}' \
    '{"tenants_host_retiro_r2_bucket": "../x"}' '{"tenants_host_retiro_r2_access_key_id": "a b"}' \
    '{"tenants_host_retiro_r2_secret_access_key": "x\ny=1"}' '{"tenants_host_retiro_min_horas": 10}' \
    '{"tenants_host_retiro_min_horas": "1416"}' '{"tenants_host_retiro_min_horas": 9000}' \
    '{"respaldos_prefijo": "retiro"}'; do
    run validar -e "$(jq -c --argjson m "$malo" '. + $m' <<<"$(con "$R2R_OK")")"
    [ "$status" -ne 0 ] || { echo "aceptó $malo"; return 1; }
  done
  run validar -e "$(jq -c --arg id "$R2R_ID" --arg s "$R2R_SECRETO" '. + {
      tenants_host_exports_r2_endpoint: .tenants_host_retiro_r2_endpoint, tenants_host_exports_r2_bucket: .tenants_host_retiro_r2_bucket,
      tenants_host_exports_r2_access_key_id: $id, tenants_host_exports_r2_secret_access_key: $s}' <<<"$(con "$R2R_OK")")"
  [ "$status" -ne 0 ]
  run validar -e "$(con '{}')"
  [ "$status" -eq 0 ]
}

@test "retiro-r2: plantilla clave=valor que lee acciones.sh, sin nada más" {
  renderizar "$R/templates/retiro-r2.env.j2" "$BATS_TEST_TMPDIR/x" -e "@$R/defaults/main.yml" -e "$R2R_OK"
  diff <(grep -v '^#' "$BATS_TEST_TMPDIR/x") - <<ESPERADO
RETIRO_R2_ENDPOINT=https://00112233445566778899aabbccddeeff.r2.cloudflarestorage.com
RETIRO_R2_BUCKET=hefesto-respaldos
RETIRO_R2_ACCESS_KEY_ID=$R2R_ID
RETIRO_R2_SECRET_ACCESS_KEY=$R2R_SECRETO
ESPERADO
}

@test "retiro-r2: se instala root 0600 sin registrar valores y se retira si no está configurada" {
  run tarea "$T" "Instalar la credencial R2 del volcado de retiro"
  [[ "$output" == *'"src": "retiro-r2.env.j2"'* && "$output" == *'"dest": "/etc/hefesto/retiro-r2.env"'* ]]
  [[ "$output" == *'"owner": "root"'* && "$output" == *'"mode": "0600"'* && "$output" == *'"no_log": true'* ]]
  [[ "$output" == *'tenants_host_retiro_r2_endpoint | length > 0'* ]]
  run tarea "$T" "Retirar la credencial R2 del volcado de retiro (sin configurar)"
  [[ "$output" == *'"path": "/etc/hefesto/retiro-r2.env"'* && "$output" == *'"state": "absent"'* ]]
  [[ "$output" == *'tenants_host_retiro_r2_endpoint | length == 0'* ]]
}

@test "retiro-age: solo las públicas tenants/<id>.age.pub van al host (root 0644); nunca una privada" {
  grep -qxF "tenants_host_retiro_claves_dir: \"{{ playbook_dir ~ '/../tenants' }}\"" "$R/defaults/main.yml"
  run tarea "$T" "Crear el directorio de las públicas age de retiro"
  [[ "$output" == *'"path": "/etc/hefesto/retiro-age"'* && "$output" == *'"mode": "0755"'* ]]
  run tarea "$T" "Instalar las públicas age de retiro por tenant"
  [[ "$output" == *"/*.age.pub"* && "$output" == *'/etc/hefesto/retiro-age/'* ]]
  [[ "$output" == *'"mode": "0644"'* && "$output" == *'"owner": "root"'* ]]
  run ! grep -rn 'key\.age' "$R"
}

@test "retiro-age: la validación rechaza una pública que no es age1… o un nombre que no es un id de tenant" {
  D="$BATS_TEST_TMPDIR/tenants"
  mkdir -p "$D"
  age-keygen -y "$LLAVES/age.txt" > "$D/acme.age.pub"
  run validar -e "$(con "{\"tenants_host_retiro_claves_dir\": \"$D\"}")"
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  printf 'no-es-una-clave\n' > "$D/acme.age.pub"
  run validar -e "$(con "{\"tenants_host_retiro_claves_dir\": \"$D\"}")"
  [ "$status" -ne 0 ]
  age-keygen -y "$LLAVES/age.txt" > "$D/acme.age.pub"
  age-keygen -y "$LLAVES/age.txt" > "$D/Mal_Nombre.age.pub"
  run validar -e "$(con "{\"tenants_host_retiro_claves_dir\": \"$D\"}")"
  [ "$status" -ne 0 ]
}

@test "retiro: acciones.conf lleva RETIRO_MIN_HORAS (59 días) y sudoers incluye los tres verbos por omisión" {
  grep -qx 'tenants_host_retiro_min_horas: 1416' "$R/defaults/main.yml"
  renderizar "$R/templates/acciones.conf.j2" "$BATS_TEST_TMPDIR/a" -e "@$R/defaults/main.yml"
  grep -qx 'RETIRO_MIN_HORAS=1416' "$BATS_TEST_TMPDIR/a"
  renderizar "$R/templates/sudoers.j2" "$BATS_TEST_TMPDIR/s" -e "@$R/defaults/main.yml"
  for a in tenant-retire-dump tenant-retire-verify tenant-dump-delete; do
    grep -qF "/usr/local/lib/hefesto-ops/acciones/$a" "$BATS_TEST_TMPDIR/s" || { echo "falta $a en sudoers"; return 1; }
  done
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 6 --rojo '~/bin/carga-segura tenant-volcado-retiro-t6 -- bash -c "PATH=/usr/bin:\$PATH bats tests/tenants-host.bats --filter \"^([^s]|s[^u]|su[^d]|sud[^o]|sudo[^e]|sudoe[^r]|sudoer[^s]|sudoers[^:]|sudoers:[^ ]|sudoers: [^s]|sudoers: s[^o]|sudoers: so[^l]|sudoers: sol[^o])\" && uvx --from yamllint yamllint -s roles/tenants_host"'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 6 '~/bin/carga-segura tenant-volcado-retiro-t6 -- bash -c "PATH=/usr/bin:\$PATH bats tests/tenants-host.bats --filter \"^([^s]|s[^u]|su[^d]|sud[^o]|sudo[^e]|sudoe[^r]|sudoer[^s]|sudoers[^:]|sudoers:[^ ]|sudoers: [^s]|sudoers: s[^o]|sudoers: so[^l]|sudoers: sol[^o])\" && uvx --from yamllint yamllint -s roles/tenants_host"'` → 0.
- Commit: `git commit --only -- roles/tenants_host/vars/main.yml roles/tenants_host/defaults/main.yml roles/tenants_host/tasks/main.yml roles/tenants_host/tasks/validar.yml roles/tenants_host/templates/retiro-r2.env.j2 roles/tenants_host/templates/acciones.conf.j2 tests/tenants-host.bats -m "tenants_host: instala las acciones de retiro, su credencial R2 desde sops y solo las públicas age de cada tenant"`.

## Tarea 7: llavero de retiro en el Xeon (`scripts/retiro-llavero.sh`)

Archivo nuevo: `scripts/retiro-llavero.sh` (0755, bash, `set -euo pipefail`, `umask 077`). `DIR=${RETIRO_LLAVERO_DIR:-
<raíz del repo>/tenants}`; destinatarios en `$DIR/llavero.destinatarios` (líneas `age1…`, `#` comentarios, al menos
una; todas válidas, si no `LLAVERO_SIN_DESTINATARIOS` y 1).
- `alta <id>` (id `^[a-z][a-z0-9]{2,19}$`, ni `servidor` ni `nfc`; si no, uso y 2): par completo → `LLAVERO_EXISTE
  id=<id>`, 0, sin tocar nada; uno solo de los dos → `LLAVERO_INCOMPLETO id=<id>`, 1; ninguno →
  `priv=$(age-keygen 2> /dev/null)`, `pub=$(printf '%s\n' "$priv" | age-keygen -y)`, `printf '%s\n' "$priv" | age -R
  "$DIR/llavero.destinatarios" -o "$DIR/.<id>.age.key.age.nuevo"` → `mv` a `<id>.age.key.age` (0600) y la pública a
  `<id>.age.pub` (0644); `unset priv`; `LLAVERO_ALTA id=<id> publica=<pub>`, 0. **La privada nunca toca el disco en
  claro**: ni `age-keygen -o`, ni `mktemp`, ni here-strings (`<<<`) ni here-docs (bash los respalda con temporales).
- `verificar`: por cada `*.age.pub` y cada `*.age.key.age` el par completo (`LLAVERO_INCOMPLETO id=<id>`), cada
  pública válida (`LLAVERO_PUBLICA_INVALIDA id=<id>`), ningún archivo (salvo `*.age.key.age`) con `AGE-SECRET-KEY-`
  (`LLAVERO_PRIVADA_EN_CLARO archivo=<nombre>`); todo bien → `LLAVERO_OK tenants=<n>`, 0; si no, 1 con todas las líneas.
- No crea `tenants/llavero.destinatarios` ni ninguna clave real: eso lo hace César (ver «Lo que necesita César»).

```bash
#!/usr/bin/env bats
# tests/retiro-llavero.bats
bats_require_minimum_version 1.5.0
load ayudante

S="$RAIZ/scripts/retiro-llavero.sh"

setup() {
  command -v age > /dev/null && command -v age-keygen > /dev/null || skip "sin age"
  export RETIRO_LLAVERO_DIR="$BATS_TEST_TMPDIR/tenants"
  mkdir -p "$RETIRO_LLAVERO_DIR"
  # Dos identidades del llavero (en producción: la del Xeon y una offline de César).
  age-keygen -o "$BATS_TEST_TMPDIR/xeon.key" 2> /dev/null
  age-keygen -o "$BATS_TEST_TMPDIR/offline.key" 2> /dev/null
  {
    echo '# llavero de retiro'
    age-keygen -y "$BATS_TEST_TMPDIR/xeon.key"
    age-keygen -y "$BATS_TEST_TMPDIR/offline.key"
  } > "$RETIRO_LLAVERO_DIR/llavero.destinatarios"
}

@test "llavero: alta genera el par; la pública en claro, la privada solo cifrada para el llavero (las dos identidades la abren)" {
  run "$S" alta acme
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  pub=$(cat "$RETIRO_LLAVERO_DIR/acme.age.pub")
  [[ $pub =~ ^age1[02-9ac-hj-np-z]{58}$ ]]
  [ "$output" = "LLAVERO_ALTA id=acme publica=$pub" ]
  for k in xeon offline; do
    [ "$(age -d -i "$BATS_TEST_TMPDIR/$k.key" "$RETIRO_LLAVERO_DIR/acme.age.key.age" | age-keygen -y)" = "$pub" ]
  done
  run ! grep -rqa 'AGE-SECRET-KEY-' "$RETIRO_LLAVERO_DIR"
  [ "$(stat -c %a "$RETIRO_LLAVERO_DIR/acme.age.key.age")" = 600 ]
  [ "$(stat -c %a "$RETIRO_LLAVERO_DIR/acme.age.pub")" = 644 ]
}

@test "llavero: alta es idempotente y no pisa un par existente; un par a medias es un error" {
  "$S" alta acme > /dev/null
  antes=$(sha256sum "$RETIRO_LLAVERO_DIR"/acme.*)
  run "$S" alta acme
  [ "$status" -eq 0 ]
  [ "$output" = 'LLAVERO_EXISTE id=acme' ]
  [ "$(sha256sum "$RETIRO_LLAVERO_DIR"/acme.*)" = "$antes" ]
  rm "$RETIRO_LLAVERO_DIR/acme.age.key.age"
  run "$S" alta acme
  [ "$status" -eq 1 ]
  [ "$output" = 'LLAVERO_INCOMPLETO id=acme' ]
  [ -f "$RETIRO_LLAVERO_DIR/acme.age.pub" ]
  [ ! -e "$RETIRO_LLAVERO_DIR/acme.age.key.age" ]
}

@test "llavero: sin destinatarios válidos no genera nada; id inválido → 2" {
  printf '# vacío\n' > "$RETIRO_LLAVERO_DIR/llavero.destinatarios"
  run "$S" alta acme
  [ "$status" -eq 1 ]
  [ "$output" = 'LLAVERO_SIN_DESTINATARIOS' ]
  printf 'no-es-age\n' > "$RETIRO_LLAVERO_DIR/llavero.destinatarios"
  run "$S" alta acme
  [ "$status" -eq 1 ]
  [ "$output" = 'LLAVERO_SIN_DESTINATARIOS' ]
  rm "$RETIRO_LLAVERO_DIR/llavero.destinatarios"
  run "$S" alta acme
  [ "$status" -eq 1 ]
  [ ! -e "$RETIRO_LLAVERO_DIR/acme.age.pub" ]
  for a in '' 'Acme' '../x' 'servidor' 'nfc' 'acme beta'; do
    # shellcheck disable=SC2086
    run "$S" alta $a
    [ "$status" -eq 2 ] || { echo "aceptó [$a]"; return 1; }
  done
}

@test "llavero: la privada nunca toca el disco en claro (sin temporales, sin here-strings ni here-docs, sin age-keygen -o)" {
  export TMPDIR="$BATS_TEST_TMPDIR/tmp"
  mkdir -p "$TMPDIR"
  "$S" alta acme > /dev/null
  [ -z "$(ls -A "$TMPDIR")" ]
  run ! grep -nE '<<<|<<-?[[:space:]]*["'"'"']?[A-Za-z_]+|age-keygen[^|]*[[:space:]]-o|mktemp' "$S"
}

@test "llavero: verificar exige el par completo por tenant, públicas válidas y ninguna privada en claro" {
  "$S" alta acme > /dev/null
  "$S" alta beta > /dev/null
  run "$S" verificar
  [ "$status" -eq 0 ]
  [ "$output" = 'LLAVERO_OK tenants=2' ]
  rm "$RETIRO_LLAVERO_DIR/beta.age.key.age"
  run "$S" verificar
  [ "$status" -eq 1 ]
  [[ "$output" == *'LLAVERO_INCOMPLETO id=beta'* ]]
  rm "$RETIRO_LLAVERO_DIR/beta.age.pub"
  age-keygen -o "$RETIRO_LLAVERO_DIR/delta.key" 2> /dev/null
  run "$S" verificar
  [ "$status" -eq 1 ]
  [[ "$output" == *'LLAVERO_PRIVADA_EN_CLARO archivo=delta.key'* ]]
  rm "$RETIRO_LLAVERO_DIR/delta.key"
  cp "$RETIRO_LLAVERO_DIR/acme.age.key.age" "$RETIRO_LLAVERO_DIR/zeta.age.key.age"
  printf 'no-es-age\n' > "$RETIRO_LLAVERO_DIR/zeta.age.pub"
  run "$S" verificar
  [ "$status" -eq 1 ]
  [[ "$output" == *'LLAVERO_PUBLICA_INVALIDA id=zeta'* ]]
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 7 --rojo '~/bin/carga-segura tenant-volcado-retiro-t7 -- bash -c "PATH=/usr/bin:\$PATH bats tests/retiro-llavero.bats && shellcheck -x scripts/retiro-llavero.sh"'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 7 '~/bin/carga-segura tenant-volcado-retiro-t7 -- bash -c "PATH=/usr/bin:\$PATH bats tests/retiro-llavero.bats && shellcheck -x scripts/retiro-llavero.sh"'` → 0.
- Commit: `git commit --only -- scripts/retiro-llavero.sh tests/retiro-llavero.bats -m "retiro: llavero del Xeon que genera el par age de cada tenant sin dejar la privada en claro"`.

## Tarea 8: ni `backups-purge` (hoy) ni `hefesto-purga aprobar` (IC-09) tocan el volcado de retiro; README

Archivos: `README.md`, `tests/retiro-no-interferencia.bats` (nuevo). **No** se editan `backups-purge` ni
`hefesto-purga` (decisión 10): el test fija el contrato sobre lo que haya en el árbol.
- `README.md`:
  - en la tabla de «Acciones del host de tenants» (`README.md:948-972`), después de la fila de `backups-purge`
    (`:965`), tres filas: `tenant-retire-dump <id>`, `tenant-retire-verify <id>`, `tenant-dump-delete <id>` con qué
    hacen, qué devuelven y sus errores (los de «Contratos»); en la fila de `backups-purge`, agregar que borra también
    la exportación del día 0 (`exports/<id>/` completo) y **no** el volcado de retiro (y que con IC-09 eso lo hace
    `hefesto-purga aprobar`);
  - sección nueva `### Volcado de retiro (tenant-retire-dump, tenant-retire-verify, tenant-dump-delete)` justo antes
    de `### Despachador HTTPS para n8n (TLS mutuo)` (`README.md:1058`): orden en el borrado (volcado y verify **antes**
    de `backups.purge` y `secrets.delete`; el volcado no depende del depósito), ubicación `retiro/<id>/<fecha>/` en el
    bucket de respaldos y sus tres objetos, plazos (30/45/50 s y el trabajo de 6 h), la verificación sin la privada
    (decisión 5) y la prueba de descifrado en el Xeon (plan `tenant-volcado-prueba`), **Bucket Lock** (decisión 6: las
    reglas por prefijo de respaldos cubren solo `restic/<repo>/…`; `retiro/` sin regla; aun una regla de 30 días de
    todo el bucket no impide el borrado del día 120) y la **regla de ciclo de vida** de `retiro/` a 75 días como red de
    seguridad (en Cloudflare, a mano), que `tenant-dump-delete` **no** pasa por `hefesto-purga` (lo agenda el
    calendario; piso de 59 días y constancia) y que `hefesto-purga aprobar` nunca toca `retiro/`, el llavero
    (`scripts/retiro-llavero.sh alta <id>` en el Xeon, `tenants/<id>.age.pub` y `tenants/<id>.age.key.age`,
    `tenants/llavero.destinatarios`; las públicas llegan al host con `make apply`), `tenants_host_retiro_r2_*` en sops,
    y **Ley 21.719** (datos de terceros fuera del nodo 60 días, cifrados en reposo para una clave que no está en el
    nodo, token solo del host, borrado con constancia en `/var/lib/hefesto/retiro/<id>/constancia-*.json` y en el
    journal `hefesto-retiro`). Sin valores reales.

```bash
#!/usr/bin/env bats
# tests/retiro-no-interferencia.bats
# El volcado de retiro (retiro/<id>/<fecha>/ en R2, /var/lib/hefesto/retiro/<id>/ en el nodo) sobrevive a la purga de
# respaldos: la de hoy (backups-purge) y la de IC-09 (hefesto-purga aprobar, la que aprueba una persona).
bats_require_minimum_version 1.5.0
load ayudante

P="$RAIZ/roles/tenants_host/files/acciones/backups-purge"
H="$RAIZ/roles/tenants_host/files/hefesto-purga"

setup() {
  unset SSH_CONNECTION SUDO_USER
  export ACCIONES_LIB="$RAIZ/roles/tenants_host/files/acciones.sh"
  export HEFESTO_CONF="$BATS_TEST_TMPDIR/conf" RESPALDOS_DIR="$BATS_TEST_TMPDIR/respaldos"
  export ACC_PURGAR="$BATS_TEST_TMPDIR/bin/respaldos-purgar" ACC_EXPORTS="$BATS_TEST_TMPDIR/exports"
  export ACC_PURGAS="$BATS_TEST_TMPDIR/purgas" ACC_RETIRO="$BATS_TEST_TMPDIR/retiro" STUB_DIR="$BATS_TEST_TMPDIR/stubs"
  export ALERTAS_LIB="$BATS_TEST_TMPDIR/alertas.sh"
  mkdir -p "$HEFESTO_CONF" "$RESPALDOS_DIR/repos" "$BATS_TEST_TMPDIR/bin" "$ACC_EXPORTS/acme" "$ACC_RETIRO/acme" \
    "$ACC_PURGAS" "$STUB_DIR"
  chmod 0700 "$ACC_PURGAS"
  printf 'RESPALDOS_PREFIJO=restic\n' > "$HEFESTO_CONF/acciones.conf"
  printf 'AWS_ACCESS_KEY_ID=x\n' > "$RESPALDOS_DIR/backend-r2.env"
  printf 'RESPALDOS_TIPO=tenant\nRESPALDOS_PLAN=basico\n' > "$RESPALDOS_DIR/repos/acme.conf"
  # Biblioteca de alertas mínima (la usa backups-purge tras IC-09): no escribe nada fuera de la prueba.
  printf 'alerta() { :; }\n' > "$ALERTAS_LIB"
  B="$BATS_TEST_TMPDIR/bin"
  printf '#!/usr/bin/env bash\nmkdir -p "$STUB_DIR/purgar"\nprintf "%%s\\0" "$@" > "$STUB_DIR/purgar/$(date +%%s%%N).argv"\necho "PURGADO repo=$1 backend=r2 snapshots=1"\n' > "$B/respaldos-purgar"
  printf '#!/usr/bin/env bash\nexit 0\n' > "$B/docker"
  chmod +x "$B"/*
  export PATH="$B:$PATH"
  touch "$ACC_EXPORTS/acme/export-20261001T000000Z.tar.zst.age"
  printf '{"ubicacion":"retiro/acme/20261201T000000Z"}\n' > "$ACC_RETIRO/acme/estado.json"
  printf '{"ok":true}\n' > "$ACC_RETIRO/acme/constancia-20261001T000000Z.json"
  find "$ACC_RETIRO" -type f -exec sha256sum {} + | sort > "$BATS_TEST_TMPDIR/retiro.antes"
}

# retiro_intacto: el estado y las constancias del retiro siguen igual, byte a byte.
retiro_intacto() {
  diff "$BATS_TEST_TMPDIR/retiro.antes" <(find "$ACC_RETIRO" -type f -exec sha256sum {} + | sort)
}

# purgar_solo_restic: si se llamó a respaldos-purgar, fue exactamente con <id> --confirmar-borrado=<id> (que purga
# <RESPALDOS_PREFIJO>/<id>, o sea restic/<id>), nunca con otra cosa.
purgar_solo_restic() {
  python3 - "$STUB_DIR/purgar" <<'PY'
import pathlib, sys
d = pathlib.Path(sys.argv[1])
argv = [f.read_bytes().split(b"\0")[:-1] for f in sorted(d.glob("*.argv"))] if d.is_dir() else []
assert all(a == [b"acme", b"--confirmar-borrado=acme"] for a in argv), argv
PY
}

@test "backups-purge (antes o después de IC-09) no toca el estado ni las constancias del retiro" {
  run "$P" acme
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  retiro_intacto
  purgar_solo_restic
}

@test "hefesto-purga aprobar (IC-09) nunca toca el prefijo ni el estado de los volcados de retiro" {
  [[ -f $H ]] || skip "hefesto-purga llega con IC-09 (bugfix/ic09-n8n-purga-humana): al integrar, este test corre sin skip"
  printf 'solicitada=2026-12-01T10:00:00-03:00\n' > "$ACC_PURGAS/acme"
  chmod 0600 "$ACC_PURGAS/acme"
  run "$H" aprobar acme --confirmar-borrado=acme
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  retiro_intacto
  purgar_solo_restic
  [ -n "$(find "$STUB_DIR/purgar" -name '*.argv' 2> /dev/null)" ]
  run ! grep -nE 'retiro|RETIRO' "$H"
}

@test "respaldo purgar solo borra <prefijo de respaldos>/<id>; el retiro usa el prefijo fijo retiro, que el rol prohíbe como prefijo de respaldos" {
  grep -qF 'purge "respaldos:${RESPALDOS_BUCKET}/${RESPALDOS_PREFIJO}/$id"' roles/respaldos/files/respaldo
  grep -qx 'RETIRO_PREFIJO=retiro' roles/tenants_host/files/acciones.sh
  run ! grep -nE 'retiro|RETIRO' roles/respaldos/files/respaldo roles/respaldos/files/respaldos-purgar
  grep -qF "respaldos_prefijo | default('restic')) != 'retiro'" roles/tenants_host/tasks/validar.yml
}

@test "README: contrato del retiro, Bucket Lock, ciclo de vida, llavero, Ley 21.719, IC-09 y qué borra backups-purge" {
  for s in '### Volcado de retiro (tenant-retire-dump, tenant-retire-verify, tenant-dump-delete)' \
    '`tenant-retire-dump <id>`' '`tenant-retire-verify <id>`' '`tenant-dump-delete <id>`' 'retiro/<id>/<fecha>/' \
    'Bucket Lock' 'ciclo de vida' 'scripts/retiro-llavero.sh' 'tenants/llavero.destinatarios' 'Ley 21.719' \
    'tenants_host_retiro_r2_' 'tenant-volcado-prueba' 'exportación del día 0' 'hefesto-purga'; do
    grep -qF -- "$s" README.md || { echo "falta en README: $s"; return 1; }
  done
}
```

(En `main`, `backups-purge` no carga `ALERTAS_LIB` ni mira `ACC_PURGAS`; las variables sobran y no estorban. Tras
IC-09 exige `repos/acme.conf` con `RESPALDOS_TIPO=tenant`, que el setup ya deja.)

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 8 --rojo '~/bin/carga-segura tenant-volcado-retiro-t8 -- env PATH=/usr/bin:$PATH bats tests/retiro-no-interferencia.bats tests/acciones-respaldos.bats'` (rojo por el README y por el `RETIRO_PREFIJO`/validar si la tarea 1 o 6 no están; con todo lo anterior hecho, el rojo es el README).
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 8 '~/bin/carga-segura tenant-volcado-retiro-t8 -- env PATH=/usr/bin:$PATH bats tests/retiro-no-interferencia.bats tests/acciones-respaldos.bats'` → 0.
- Commit: `git commit --only -- README.md tests/retiro-no-interferencia.bats -m "retiro: la purga de respaldos (hoy y con IC-09) nunca toca el volcado de retiro; README con contrato, Bucket Lock, ciclo de vida y Ley 21.719"`.

## Final: escáneres y CI del PR

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.
- La suite bats completa, yamllint, `make shellcheck` y `make secretos` del repo entero ya no se corren en local: los comprueba el CI del PR (job Tests).

Si un escáner marca algo preexistente fuera de los archivos del carril, no se corrige: se anota con archivo:línea en el
commit final.

**Regla de integración con IC-09** (para quien rebase esta rama con `bugfix/ic09-n8n-purga-humana`, no para el
constructor de este carril): después del rebase, `PATH=/usr/bin:$PATH bats tests/retiro-no-interferencia.bats` tiene
que pasar **sin ningún `skip`** (`bats … | grep -c '# skip'` → 0). Si `hefesto-purga aprobar` tocara `retiro/`, se
corrige en `hefesto-purga`, no en el test.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-tenant-volcado`. Antes de empezar:
  `/home/cesar/Dev/scripts/sesion estado .`, `git status`, `git log --oneline -3`.
- TDD por tarea: tests → rojo con `verificar.sh … --rojo` → implementación → verde → `git commit --only -- <rutas>`.
  Nunca `git add -A`, `reset`, `checkout` de archivos ajenos, push, merge ni PR.
- **Los tests del plan son el contrato: no se editan** (ni para relajarlos). Únicas excepciones: las tres líneas de
  `tests/tenants-host.bats:765-772` que fija la tarea 6 y los tests #41 y #60 con el texto literal que autoriza la Tarea 6 (r3). Si uno parece contradictorio, se deja en rojo y se explica en
  el commit.
- Todo simulado nuevo que registre argv usa `printf '%s\0' "$@"`. Nunca `$*`.
- **Prohibido** exportar, subir o tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO` / cualquier `CARGA_MAX_*`.
- El constructor NO corre dentro de carga-segura: cada comando de test va envuelto una sola vez, sin anidar, y no subas CARGA_MAX_*.
- No editar `.superpowers/minimax/tenant-volcado-retiro/verificacion.txt` a mano, ni este plan, ni nada en
  `~/.claude/skills/**`.
- Nada contra producción: ni `make apply`, ansible contra Contabo, ssh, docker real, systemctl, rclone real ni R2.
  Solo los stubs de `tests/stubs/`.
- Sin secretos: no leer `.env`, no descifrar sops, no crear `tenants/llavero.destinatarios` ni claves reales; los tests
  usan valores falsos armados en ejecución.
- No tocar `roles/respaldos/**`, `roles/tenants_host/files/acciones/backups-purge`, `hefesto-purga` (los cambia IC-09),
  `hefesto-despachador`, `hefesto-ops-puente`, `group_vars/`, `.gitleaks.toml`, `.gitignore`, los stubs preexistentes ni `tests/acciones-exportar.bats`/`tests/acciones-respaldos.bats`/`tests/ops-dispatch.bats`.
- En las acciones: ninguna credencial en argv, mensajes ni JSON; id siempre validado antes de armar rutas; ningún
  `rm -rf` con una variable que pueda quedar vacía (`${X:?}`); stdin `/dev/null` para rclone.
- Si un comando no puede correr por el entorno (no por el código), registrarlo igual con `verificar.sh` y explicar la
  causa en el commit.
- Mensajes de commit en español, sin atribución a IA.

## Límites del constructor

Obligatorios (regla del coordinador por un incidente, 1-dic); valen para el constructor y para cualquier subagente suyo.

- **Motor de pruebas: bats** (`PATH=/usr/bin:$PATH bats <archivos>`), con los stubs de `tests/stubs/` y
  `tests/retiro-ayudante.bash`. Ningún otro motor ni harness propio; nada de reemplazar un test por un script.
- **(a) Contenedores y procesos ajenos: prohibido** `docker inspect`, `docker exec`, `docker logs`, `docker ps` contra
  el daemon real, `nsenter`, leer `/proc/<pid>/environ` o `/proc/<pid>/cmdline` de procesos que no lanzó el propio
  constructor, o inspeccionar de cualquier forma contenedores o procesos ajenos. Este carril **no necesita ningún
  contenedor**: el único `docker` que se ejecuta es `tests/stubs/retiro-docker`. Si en algún momento hiciera falta uno,
  solo efímero del carril, con nombre propio (`tvr-<algo>`), claves por `--env-file` en un archivo 0600 de
  `$BATS_TEST_TMPDIR` y puertos publicados solo en `127.0.0.1`; y eso exige primero `bloqueo.md` (abajo), no hacerlo.
- **(b) Credenciales ajenas: prohibido** leer variables de entorno de otros procesos o sesiones, `.env` de cualquier
  repo, `group_vars/**/secretos.sops.yaml` (ni descifrarlo), `~/.config/**` con claves, `/etc/respaldos/**`,
  `/etc/hefesto/**` reales, tokens de `gh`/Cloudflare/R2 o llaves SSH. Las credenciales de los tests son valores falsos
  armados en ejecución (`printf 'e%.0s' {1..32}` y similares).
- **(c) `verificacion.txt`: prohibido editarlo a mano** (ni `echo >>`, ni `sed`, ni borrarlo). Solo lo escribe
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-retiro-r3 <N|final> …`.
- **Salida por bloqueo:** si algo de lo anterior parece necesario para avanzar, o un test del plan no puede pasar sin
  romper una regla, el constructor **se detiene** y escribe `.superpowers/minimax/tenant-volcado-retiro/bloqueo.md`
  (qué tarea, qué comando, la salida exacta y qué regla lo impide), lo commitea con `git add -f` + `git commit --only --
  .superpowers/minimax/tenant-volcado-retiro/bloqueo.md` y sigue con las tareas independientes. Nunca rodea la regla.

## Lo que necesita César (no lo hace el constructor)

1. Decidir la credencial de `tenants_host_retiro_r2_*`: reutilizar el token *Object Read & Write* de `hefesto-respaldos`
   o crear uno nuevo del mismo bucket (R2 no acota por prefijo: cualquiera de los dos puede leer `restic/`). Cargarla en
   `group_vars/<servidor>/secretos.sops.yaml`.
2. Crear las identidades del llavero: una en el Xeon (`~/.config/hefesto/retiro-llavero.key`, 0600) y una offline
   (papel o llave física), y poner sus públicas en `tenants/llavero.destinatarios`. Sin eso, `alta` no genera nada y
   todo retiro se niega con `sin_clave_retiro` (el borrado queda frenado, no se borra sin volcado).
3. Correr `scripts/retiro-llavero.sh alta <id>` para cada tenant de `tenants_host_tenants` (y en cada alta nueva),
   commitear `tenants/` y `make apply`.
4. Cloudflare: confirmar el alcance de la regla de Bucket Lock de 30 días (si es de todo el bucket choca con la poda de
   restic y con `backups-purge` del día 31 — carril de respaldos) y crear la regla de ciclo de vida de `retiro/` a 75
   días.
5. Asumir que la privada de cada tenant queda en la historia de git (cifrada): borrarla el día 120 no es un borrado
   criptográfico. Si lo quiere, las privadas van fuera de git (con su respaldo propio): otro carril.
6. Actualizar la política de privacidad (hoy promete el borrado el día 31; dev-6a §9.7).

## Fuera de alcance

- La prueba de descifrado y restauración en el Xeon: plan `tenant-volcado-prueba` (mismo worktree).
- n8n/hefesto-bundle: los pasos `retire.dump`/`retire.verify` antes de `backups.purge`/`secrets.delete` y el borrado
  del día 120 (`tenant-dump-delete`) en la run de borrado; el contrato del despachador en
  `hefesto-bundle-n8n/n8n/README.md`.
- Bucket Lock y ciclo de vida en Cloudflare (manuales, README); el choque de la regla de 30 días con `respaldo purgar`.
- Restauración de un volcado de retiro a un tenant que vuelve (otra acción).
- Borrado anticipado por solicitud ARCOP (antes de 59 días): a mano por el operador, no por n8n.
- `roles/respaldos/**`, el despachador HTTPS y el puente.
- `backups-purge` y `hefesto-purga` (IC-09); que `tenant-dump-delete` pase por aprobación humana (decisión 10: no pasa).
- Push, PR o merge.

PLAN_LISTO
