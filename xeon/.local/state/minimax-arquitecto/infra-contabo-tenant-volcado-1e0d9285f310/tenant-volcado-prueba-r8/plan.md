# Plan tenant-volcado-prueba-r8: bucket exactamente `hefesto-retiro` y verify con el tamaño de los tres objetos

## Diagnóstico

> **r8 (4-dic): corrige las dos observaciones de la revisión de Codex del PR #83 sobre r7** (veredicto CAMBIOS,
> `~/.local/state/minimax-arquitecto/infra-contabo-tenant-volcado-1e0d9285f310/tenant-volcado-prueba-r7/revision-1.md`).
> r7 fue solo re-evidencia con base `0f91deb` (la punta de `main` en el merge `17d078c`) y por eso Codex revisó el PR
> completo. r8 sí cambia código: dos tareas, dos commits sobre `17d078c`.
>
> **HEAD esperado al empezar: `17d078c`** (rama `feature/tenant-volcado-retiro`, PR Hefesto-spa/infra-contabo#83 contra
> `main`). **Base de la revisión: `0f91deb2577b05f4838f70744c796d367fce0c9c`** (la punta de `main`): el diff a revisar es todo lo que
> #83 lleva a `main`, con las correcciones de r8 incluidas. El arquitecto sella con
> `bash /home/cesar/ai-worktrees/_planes/infra-dev78/sellar-r2.sh infra-contabo-tenant-volcado tenant-volcado-prueba-r8 0f91deb2577b05f4838f70744c796d367fce0c9c`.
> **Constructor (opción B), sin modelo:**
> `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-tenant-volcado tenant-volcado-prueba-r8`.
> Todos los cambios son reemplazos exactos (python con el ancla exigida exactamente una vez); no hay bloques `codigo`.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

> Verificación según la regla de César (2-dic): en local solo los bats puntuales de cada tarea, por carga-segura; la
> suite completa, `make shellcheck`, ansible-lint y `make secretos` del repo entero los corre el CI del PR.

Repo: `infra-contabo` (Hefesto, cuenta personal; nunca Graneros). Worktree
`/home/cesar/ai-worktrees/infra-contabo-tenant-volcado`.

### Observación 1: el bucket del retiro acepta cualquier nombre R2 válido

- `roles/tenants_host/tasks/validar.yml:123-124`: `tenants_host_retiro_r2_bucket == '' or … is match('^[a-z0-9][a-z0-9-]{1,61}[a-z0-9]$')`;
  el comentario de `:112-113` y el `fail_msg` de `:131-133` hablan de «distinto del de exportaciones», no del nombre.
- `roles/tenants_host/files/acciones.sh:395` (última línea de `r2_retiro_cargar`, `:378-396`): la misma regex. La usan
  `tenant-retire-dump`, `tenant-retire-verify` y `tenant-dump-delete`.
- `roles/tenants_host/defaults/main.yml:106-108` ya dice que el bucket propio es `hefesto-retiro` (sin cambios), y
  `scripts/retiro-prueba.sh:91` ya exige `[[ $R2R_BUCKET == hefesto-retiro ]]` (el Xeon): el nodo quedaba más laxo que
  la prueba.
- Riesgo real: un nombre mal escrito en sops sube los volcados a otro bucket, sin la regla de ciclo de vida de 75 días
  (`README.md:1154`) y con otro alcance de token.
- **Decisión que cambia:** el plan sellado `.superpowers/minimax/tenant-volcado-retiro-r3/plan.md:108` («Decisiones del
  arquitecto» 1) decía `hefesto-respaldos`. Ya se había cambiado en el código y la documentación a un bucket propio; r8
  lo fija: **exactamente `hefesto-retiro`**. Los planes sellados de slugs anteriores no se editan (`.superpowers/` está
  ignorado y es evidencia).
- Lugares revisados que nombran el bucket del retiro (`git grep` en `17d078c`, sin `.superpowers/`):
  - ya dicen `hefesto-retiro`, sin cambios: `README.md:1136`, `:1154`, `:1176`, `:1197`;
    `roles/tenants_host/defaults/main.yml:106`; `scripts/retiro-prueba.sh:91`; los tests
    `tests/acciones-retiro-{lib,verificar,volcado,borrar}.bats`, `tests/retiro-ayudante.bash:67`,
    `tests/retiro-prueba*.bats`, `tests/tenants-host.bats:1132,1162` y `tests/retiro-no-interferencia.bats:87-88`;
  - **se cambia** `README.md:1140-1141`: «validación del rol: los cuatro o ninguno, nunca el bucket de exportaciones…»
    pasa a nombrar «bucket exactamente `hefesto-retiro`»;
  - `hefesto-respaldos` en `README.md:783`, `RELEASE-NOTES-2026-10-15.md`, `docs/dominio-hefesto-studio.md`,
    `docs/islas-hefesto-ejemplo.yml`, `docs/lista-produccion-hefesto.md`, `docs/rotacion-secretos.md`,
    `docs/superpowers/specs/2026-10-14-hermes-self-hosted.md`, `roles/respaldos/defaults/main.yml:29` y
    `tests/respaldos*.bats` es el bucket de **respaldos restic** (otro carril): correcto, sin cambios. Ningún documento
    de `docs/` nombra el bucket del retiro.
- Con el nuevo `assert`, la línea `:129-130` (retiro ≠ exportaciones) sigue valiendo y se deja: impide configurar
  exportaciones con `hefesto-retiro`.

### Observación 2: verify solo compara el tamaño del volcado

- `roles/tenants_host/files/acciones/tenant-retire-verify:50-52` compara el tamaño de `volcado.tar.zst.age` con
  `.bytes` del estado; `:53-54` solo comprueba que `listado.txt.age` y `manifiesto.json` existan. El manifiesto truncado
  igual se detecta, pero como `manifiesto_alterado` (huella, `:62`); un **listado truncado pasa** como `ok`.
- El estado lo escribe el trabajo de volcado en `roles/tenants_host/files/acciones/tenant-retire-dump:132-137`
  (`ubicacion, sha256, bytes, creado_en, creado_epoch, manifiesto_sha256, destinatario`); los tamaños de los objetos se
  conocen en `:108-117` (los tres archivos están en `$tmp` antes de subir, `:121-124`). Se agregan `listado_bytes` y
  `manifiesto_bytes` (`stat -c %s` de lo que se sube) y verify compara los tres, con motivos distintos:
  `volcado_truncado` (ya existía), `listado_truncado` y `manifiesto_truncado` (tamaño antes que huella: un manifiesto de
  otro tamaño es `manifiesto_truncado`; del mismo tamaño y otra huella, `manifiesto_alterado`).
- La decisión 5 de r3 (`tenant-volcado-retiro-r3/plan.md`, «tamaño del volcado = `bytes` del estado» y huella del
  manifiesto) queda ampliada: tamaño de los **tres** objetos más la huella del manifiesto.
- **Compatibilidad con un `estado.json` anterior (sin `listado_bytes`/`manifiesto_bytes`): falla cerrado,
  `estado_invalido`.** Justificación:
  - el PR #83 no está en `main` (el rol se aplica desde `main`): no hay `estado.json` de producción escritos por la
    versión anterior. Inferencia sin comprobar en el nodo (sin ssh en este plan);
  - ningún test ni documento fija el esquema completo del estado: `tests/acciones-retiro-verificar.bats` y
    `-volcado.bats` lo generan con el propio trabajo; `tests/retiro-quitar.bats:51,67` y
    `tests/retiro-no-interferencia.bats:32` escriben estados a mano pero solo para `hefesto-tenant-disco quitar`
    (`roles/tenants_host/files/hefesto-tenant-disco:287-288`, lee solo `creado_epoch`) y otras acciones;
    `tenant-dump-delete:60-65` valida `ubicacion`, `sha256`, `bytes` y `creado_epoch`, no los campos nuevos. Ninguno
    llama a verify con un estado a mano;
  - el contrato con n8n no cambia: la línea de `tenant-retire-dump` (`:147-149`, `README.md:1029`) y la de verify
    (`:71`, `README.md:1030`, y `tests/acciones-retiro-verificar.bats:30` fija sus claves) proyectan campos fijos; los
    bytes nuevos quedan solo en el estado del nodo;
  - saltarse la comparación dejaría pasar justo el truncado que se quiere detectar. Si un estado viejo apareciera,
    `estado_invalido` lo hace visible y se rehace el volcado.
- Tests existentes que el cambio obliga a ajustar (lo hace el bloque de tests de la Tarea 2):
  - `tests/acciones-retiro-verificar.bats:55-63` («manifiesto cambiado → manifiesto_alterado») cambiaba
    `.contenido.entradas` a 999, lo que cambia el tamaño: pasa a una alteración del mismo tamaño (`"proposito":"retiro"` →
    `"RETIRA"`, el test comprueba que el tamaño es igual y el contenido distinto);
  - `:65-76` («volcado_vacio») rehace el manifiesto y registra su huella en el estado: ahora registra también sus bytes.
- README que describe verify: `README.md:1030` (lista de errores) y `:1148-1149` (qué compara): se actualizan.

### Prueba en seco (al redactar, 4-dic, worktree desechable `_prueba-tenant-r8` desde `17d078c`, ya borrado)

Con los mismos bloques python de este guion, en el mismo orden y con los mismos comandos de bats:
- Tarea 1, rojo: 3 `not ok` (`aceptó otro-bucket` ×2, `falta en README: bucket exactamente \`hefesto-retiro\``). Verde:
  3/3; `bats -f "retiro-r2" tests/tenants-host.bats` 4/4 (30 s); regresión (6 archivos) 49/49; shellcheck y yamllint 0.
- Tarea 2, rojo: exactamente los 5 `not ok` de la Tarea 2; los dos tests existentes ajustados pasan. Verde: 33/33;
  regresión (6 archivos) 45/45; `-f "^README: "` de los tres archivos de r7 + `documentacion-desfasada` 9/9; shellcheck 0.
- Después, en un desechable nuevo, los bloques 1–6 de este guion tal cual (el 0 no: exige la rama), con `$S` apuntando
  a un `verificar.sh` simulado con el mismo formato de bloque y la misma inversión de `--rojo`: todos salieron 0, sin
  `reporte.md` (los rojos fallaron como se espera).
- Los dos commits con `--only` pasaron el pre-commit (gitleaks); `git rev-list --count 17d078c..HEAD` = 2; los dos
  escáneres con salida 0 (`red-team-fuzzer`: 38 archivos del diff contra `0f91deb`, 0 hallazgos;
  `universal-pattern-detector`: 0 archivos, 0 hallazgos).
- Encontrado en la prueba: un comentario en `acciones.sh` que nombraba `scripts/retiro-prueba.sh` rompía
  `tests/retiro-prueba-aislamiento.bats` (los roles no pueden mencionar retiro-prueba): el comentario final no lo nombra.
- **Intermitente ajeno:** `tests/retiro-prueba-muestra.bats:59-71` («un volcado malo hace fallar…») falló una vez de
  cuatro: altera el volcado con `dd` escribiendo `X` en el byte 100, y si ese byte ya era `X` (1/256, el cifrado es
  aleatorio) no altera nada. No se corre en r8 (no toca nada de lo que cambia) y queda en Fuera de alcance.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No.** Son dos comprobaciones más en scripts de bash lineales (una comparación de igualdad y dos
de tamaño, cada una con su motivo de salida), en el mismo estilo que las existentes; un Strategy o Chain of
Responsibility no agrega nada y haría más difícil auditar el orden de los motivos.

## Tarea 1: el bucket del retiro es exactamente `hefesto-retiro` (rol y `acciones.sh`)

Archivos: `tests/acciones-retiro-lib.bats`, `tests/tenants-host.bats`, `tests/retiro-no-interferencia.bats` (tests);
`roles/tenants_host/tasks/validar.yml`, `roles/tenants_host/files/acciones.sh`, `README.md` (cambio).

Tests nuevos (texto exacto en el primer bloque python de la Tarea 1 del guion):
- `lib: r2_retiro_cargar exige el bucket exactamente hefesto-retiro; otro nombre válido → 1` (antes de
  `lib: r2_retiro pasa la credencial…`): con `RETIRO_R2_BUCKET` = `otro-bucket`, `hefesto-respaldos` y
  `hefesto-retiro-x`, `r2_retiro_cargar` sale 1.
- `retiro-r2: el bucket es exactamente hefesto-retiro; otro nombre válido se rechaza` (antes de
  `retiro-r2: plantilla clave=valor…`): el `validar` del rol falla con esos tres nombres.
- `README: el bucket del retiro es exactamente hefesto-retiro (el rol y acciones.sh rechazan cualquier otro)` (al final
  de `tests/retiro-no-interferencia.bats`): el README contiene `bucket exactamente \`hefesto-retiro\``.

Cambio (segundo bloque python): `validar.yml:123-124` → `tenants_host_retiro_r2_bucket in ['', 'hefesto-retiro']`,
comentario `:112-113` y `fail_msg` («_bucket (exactamente hefesto-retiro)»); `acciones.sh:395` →
`[[ $R2R_BUCKET == hefesto-retiro ]]` y su comentario `:375-377` (sin nombrar `retiro-prueba`); `README.md:1140-1141`.

Verificación:
- Rojo (tests nuevos, código de `17d078c`): deben fallar los 3, con `aceptó otro-bucket` (×2) y
  `falta en README: bucket exactamente` (si no, reporte.md):
  `bash $S/verificar.sh tenant-volcado-prueba-r8 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r8-t1 -- env PATH=/usr/bin:$PATH bats -f "exactamente hefesto-retiro" tests/acciones-retiro-lib.bats tests/tenants-host.bats tests/retiro-no-interferencia.bats'`
- Verde, mismo comando: `bash $S/verificar.sh tenant-volcado-prueba-r8 1 '~/bin/carga-segura tenant-volcado-prueba-r8-t1 -- env PATH=/usr/bin:$PATH bats -f "exactamente hefesto-retiro" tests/acciones-retiro-lib.bats tests/tenants-host.bats tests/retiro-no-interferencia.bats'` → 0.
- Verde, validación del rol del retiro: `bash $S/verificar.sh tenant-volcado-prueba-r8 1 '~/bin/carga-segura tenant-volcado-prueba-r8-t1b -- env PATH=/usr/bin:$PATH bats -f "retiro-r2" tests/tenants-host.bats'` → 0.
- Verde, regresión: `bash $S/verificar.sh tenant-volcado-prueba-r8 1 '~/bin/carga-segura tenant-volcado-prueba-r8-t1c -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-lib.bats tests/acciones-retiro-volcado.bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-borrar.bats tests/retiro-no-interferencia.bats tests/retiro-prueba-aislamiento.bats'` → 0.
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r8 1 '~/bin/carga-segura tenant-volcado-prueba-r8-t1d -- shellcheck -x roles/tenants_host/files/acciones.sh'` → 0 y
  `bash $S/verificar.sh tenant-volcado-prueba-r8 1 '~/bin/carga-segura tenant-volcado-prueba-r8-t1d -- yamllint roles/tenants_host/tasks/validar.yml'` → 0.
- Commit (en el guion, tras los verdes):
  `git -c core.fsmonitor=false commit --only -m "retiro: el bucket del volcado es exactamente hefesto-retiro (rol y acciones.sh)" -m "La revisión de Codex del PR #83 (r7) vio que la validación del rol y r2_retiro_cargar aceptaban cualquier nombre de bucket R2 válido: un nombre mal escrito subiría los volcados a otro bucket, sin la regla de ciclo de vida de 75 días. Ahora se rechaza cualquier valor distinto de hefesto-retiro, igual que ya hacía scripts/retiro-prueba.sh en el Xeon." -- roles/tenants_host/tasks/validar.yml roles/tenants_host/files/acciones.sh README.md tests/acciones-retiro-lib.bats tests/tenants-host.bats tests/retiro-no-interferencia.bats`

## Tarea 2: verify compara el tamaño de los tres objetos (`listado_truncado`, `manifiesto_truncado`)

Archivos: `tests/acciones-retiro-verificar.bats`, `tests/acciones-retiro-volcado.bats`,
`tests/retiro-no-interferencia.bats` (tests); `roles/tenants_host/files/acciones/tenant-retire-dump`,
`roles/tenants_host/files/acciones/tenant-retire-verify`, `README.md` (cambio).

Tests (texto exacto en el primer bloque python de la Tarea 2 del guion):
- nuevos en `tests/acciones-retiro-verificar.bats` (antes del de `manifiesto_alterado`):
  `verify: un listado truncado en R2 … → listado_truncado`, `verify: un manifiesto truncado en R2 … → manifiesto_truncado`
  (truncan el objeto a la mitad) y `verify: estado.json sin listado_bytes o manifiesto_bytes (anterior a r8) →
  estado_invalido, falla cerrado` (borra cada campo del estado);
- nuevo en `tests/acciones-retiro-volcado.bats` (antes de `dump: age recibe…`): `dump: estado.json registra los bytes de
  los tres objetos subidos; la respuesta a n8n no cambia` (bytes = tamaño de cada objeto en el R2 falso; las claves de la
  respuesta siguen siendo `bytes,creado_en,manifiesto_sha256,ok,sha256,ubicacion`);
- nuevo al final de `tests/retiro-no-interferencia.bats`: el README nombra `` `listado_truncado` `` y
  `` `manifiesto_truncado` ``;
- ajustados (ver Diagnóstico): `manifiesto_alterado` con una alteración del mismo tamaño y `volcado_vacio` registrando
  también `manifiesto_bytes`.

Cambio (segundo bloque python): `tenant-retire-dump` mide `lbytes`/`mbytes` tras `msha` (`:117`) y los escribe en el
estado (`:132-134`, claves `listado_bytes`, `manifiesto_bytes`), más el comentario `:18-19`; `tenant-retire-verify`
exige los dos campos (enteros > 0) en la validación del estado (`:33-37`), reemplaza `:53-54` por la lectura del tamaño
de cada objeto (`listado_ausente`/`listado_truncado`, `manifiesto_ausente`/`manifiesto_truncado`) y actualiza la
cabecera (`:6-10`, `:15`); `README.md:1030` y `:1148-1149`.

Verificación:
- Rojo (tests nuevos y ajustados, código del commit de la Tarea 1): deben fallar exactamente los 5 tests nuevos y
  ninguno más (si no, reporte.md):
  `bash $S/verificar.sh tenant-volcado-prueba-r8 2 --rojo '~/bin/carga-segura tenant-volcado-prueba-r8-t2 -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats tests/retiro-no-interferencia.bats'`
- Verde, mismo comando: `bash $S/verificar.sh tenant-volcado-prueba-r8 2 '~/bin/carga-segura tenant-volcado-prueba-r8-t2 -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats tests/retiro-no-interferencia.bats'` → 0.
- Verde, regresión (consumidores del estado y del volcado; `retiro-prueba-muestra.bats` no, ver Fuera de alcance):
  `bash $S/verificar.sh tenant-volcado-prueba-r8 2 '~/bin/carga-segura tenant-volcado-prueba-r8-t2b -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats tests/retiro-prueba.bats tests/retiro-prueba-aislamiento.bats tests/retiro-quitar.bats tests/ops-dispatch-retiro.bats'` → 0.
- Verde, README: `bash $S/verificar.sh tenant-volcado-prueba-r8 2 '~/bin/carga-segura tenant-volcado-prueba-r8-t2d -- env PATH=/usr/bin:$PATH bats -f "^README: " tests/tenants-host.bats tests/separacion-entidades.bats tests/respaldos-rol.bats tests/documentacion-desfasada.bats'` → 0.
- Verde, lint puntual: `bash $S/verificar.sh tenant-volcado-prueba-r8 2 '~/bin/carga-segura tenant-volcado-prueba-r8-t2c -- shellcheck -x roles/tenants_host/files/acciones/tenant-retire-dump roles/tenants_host/files/acciones/tenant-retire-verify roles/tenants_host/files/acciones.sh'` → 0.
- Commit (en el guion, tras los verdes):
  `git -c core.fsmonitor=false commit --only -m "retiro: verify compara el tamaño de los tres objetos contra el estado del nodo" -m "La revisión de Codex del PR #83 (r7) vio que tenant-retire-verify solo comparaba el tamaño del volcado; listado.txt.age y manifiesto.json se comprobaban por existencia y un listado truncado pasaba. El volcado registra ahora en estado.json los bytes del listado y del manifiesto que sube, y verify los compara (listado_truncado, manifiesto_truncado). Un estado.json sin esos bytes da estado_invalido (falla cerrado): el PR no está en main y no hay estados anteriores que conservar. La respuesta a n8n no cambia." -- roles/tenants_host/files/acciones/tenant-retire-dump roles/tenants_host/files/acciones/tenant-retire-verify README.md tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats tests/retiro-no-interferencia.bats`

## Verificación final

```
bash $S/verificar.sh tenant-volcado-prueba-r8 final '~/bin/carga-segura tenant-volcado-prueba-r8-final -- red-team-fuzzer .'
bash $S/verificar.sh tenant-volcado-prueba-r8 final '~/bin/carga-segura tenant-volcado-prueba-r8-final -- universal-pattern-detector --with-semgrep .'
bash $S/verificar.sh tenant-volcado-prueba-r8 final '~/bin/carga-segura tenant-volcado-prueba-r8-final -- shellcheck -x roles/tenants_host/files/acciones.sh roles/tenants_host/files/acciones/tenant-retire-dump roles/tenants_host/files/acciones/tenant-retire-verify'
```

- Los corre el guion, uno a la vez por carga-segura. Un hallazgo preexistente fuera de los 6 archivos de código/doc de
  r8 no se corrige: se anota con archivo:línea en reporte.md.
- Cierre del guion: árbol limpio (fuera de `.superpowers/`), **`git rev-list --count 17d078c..HEAD` = 2**, los dos
  commits sin merges (`git rev-list --count --merges 17d078c..HEAD` = 0) y
  `git diff --name-only 17d078c HEAD` = exactamente los 10 archivos de las Tareas 1 y 2.
- La suite bats completa, `make shellcheck`, ansible-lint y `make secretos` del repo entero los corre el CI del PR.

### Final remoto (solo el arquitecto)

Lo corre el arquitecto, fuera del guion (no está en ningún bloque `guion`; `construir-b.py` no lo ve), **después de
empujar** los dos commits de r8 a `feature/tenant-volcado-retiro` (el push es del arquitecto, parte de la tarea del PR).
El comando exige `headRefOid` = HEAD local:

```
bash $S/verificar.sh tenant-volcado-prueba-r8 final 'P=83 && gh pr checks "$P" -R Hefesto-spa/infra-contabo --watch --interval 300 && test "$(gh pr view "$P" -R Hefesto-spa/infra-contabo --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && b="$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json bucket -q ".[].bucket")" && test -n "$b" && ! printf "%s\n" "$b" | command grep -vqxE "pass|skipping" && for j in "Tests (bats)" "Lint (yamllint, ansible-lint, shellcheck)" "Secretos (gitleaks)"; do test "$(gh pr checks "$P" -R Hefesto-spa/infra-contabo --json name,bucket -q ".[] | select(.name==\"$j\") | .bucket")" = pass || exit 1; done'
```

Los tres jobs de `ci.yml` son obligatorios y deben quedar en `pass` por nombre exacto: «skipping» no vale para
ninguno. No cortar este comando a mitad (deja abierto el bloque VERIFICAR); si hay que interrumpirlo, se rehace con
otro slug.

## Reglas para el constructor

- Trabaja solo en `/home/cesar/ai-worktrees/infra-contabo-tenant-volcado`. Antes de empezar: HEAD = `17d078c` y árbol
  limpio (bloque 0 del guion).
- Los únicos cambios son los cuatro bloques python del guion (reemplazos exactos, ancla exactamente una vez) y los dos
  commits con `git -c core.fsmonitor=false commit --only … -- <rutas>`. Nunca `git add`, `reset`, `stash`, `checkout` de
  rama, merge, rebase, push ni PR. Sin atribución a la IA en los commits.
- **Prohibido** exportar, subir o tocar `CARGA_MAX_TRABAJOS` / `CARGA_MAX_HOLGADO`.
- Los comandos pesados van envueltos en `~/bin/carga-segura`, uno por comando simple, sin anidar; antes de cada
  `verificar.sh` pesado, la espera `~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true`.
- **No editar** ningún `verificacion.txt` a mano, ni este plan, ni nada de r7 o slugs anteriores, ni
  `~/.claude/skills/**`, ni `base.txt`, ni ningún espejo.
- Nada contra producción ni el host: ni `make apply`, `make check`, ssh, docker (ni local), systemctl; nada bajo
  `/etc/hefesto`, `/var/lib/hefesto` reales ni `~/.config/hefesto`.
- Sin secretos: no leer `.env`, no descifrar sops, no imprimir tokens.

## Límites del constructor

- **Motor de pruebas: bats** (`env PATH=/usr/bin:$PATH bats <archivo>`, envuelto en `~/bin/carga-segura`).
- **(a)** Prohibido `docker` contra el daemon real, `nsenter` o leer `/proc/<pid>/{environ,cmdline}` ajenos. Los
  `docker`, `rclone`, `age` y `systemd-run` de los tests son stubs. No hay `## Docker permitido`.
- **(b)** Prohibido leer entornos de otros procesos, `.env`, sops, `~/.config/hefesto/**`, `/etc/respaldos/**`,
  `/etc/hefesto/**`, tokens de `gh`/Cloudflare/R2 o llaves SSH.
- **(c)** Solo `verificar.sh tenant-volcado-prueba-r8 …` escribe `verificacion.txt` (de solo anexar).
- **(d)** Bloque VERIFICAR abierto en `verificacion.txt`: no tocarlo, `bloqueo.md` y parar.
- **(e)** Prohibido `gh` y todo el final remoto (lo corre el arquitecto).
- **Salida por bloqueo:** `.superpowers/minimax/tenant-volcado-prueba-r8/bloqueo.md` (tarea, comando, salida exacta,
  regla), sin commitearlo (`.superpowers/` está ignorado; nunca `git add -f`).

## Guion del ejecutor (opción B)

Lo corre `python3 /home/cesar/ai-worktrees/_planes/infra-dev78/construir-b.py infra-contabo-tenant-volcado tenant-volcado-prueba-r8`
(cada bloque con `bash -euo pipefail` en el worktree; `$S` y `$SLUG` vienen en el entorno). Cada rojo: `set +e`, la
línea literal `verificar.sh … --rojo`, `rc=$?`, `set -e` y `test "$rc" = 0` (`--rojo` invierte la salida: 0 si el
comando falló). Los rojos de r8 no restauran nada: los tests nuevos se quedan (TDD) y el bloque siguiente aplica el
cambio. Los avisos «si no sale así, reporte.md» leen el último bloque de `verificacion.txt` (solo lectura).
Reanudación: `--desde K` con el índice del registro. Un bloque python ya aplicado se niega a reaplicarse («el cambio ya
está»): si un bloque de tests o de cambio se cortó después del python, restaurar sus rutas con
`git checkout -- <rutas del bloque>` antes de `--desde`.

```guion tarea=0 fase=shell
# no reanudable: si ya existe verificacion.txt de r8, este bloque para (re-sellar con otro slug).
if [ -e ".superpowers/minimax/$SLUG/verificacion.txt" ]; then
  echo "ya existe verificacion.txt de $SLUG: no se toca (re-sellar con otro slug)"
  exit 1
fi
make hooks
test "$(git config --get core.hooksPath)" = .githooks
if [ "$(git rev-parse HEAD)" != "$(git rev-parse 17d078c)" ]; then
  echo "HEAD no es 17d078c (otra sesión lo movió):"
  git log --oneline -5
  exit 1
fi
test "$(git rev-parse --abbrev-ref HEAD)" = feature/tenant-volcado-retiro
test -z "$(git status --short -- . ':!.superpowers')"
test -z "$(git diff --cached --name-only)"
```

```guion tarea=1 fase=shell
# Tarea 1, tests primero. No reanudable a medias: si se cortó, git checkout -- tests/acciones-retiro-lib.bats tests/tenants-host.bats tests/retiro-no-interferencia.bats
test -z "$(git status --short -- . ':!.superpowers')"
python3 - <<'PY'
import pathlib
def rep(p, viejo, nuevo):
    f = pathlib.Path(p)
    t = f.read_text(encoding="utf-8")
    if t.count(viejo) != 1 or nuevo in t:
        raise SystemExit(f"{p}: el ancla no está exactamente una vez (o el cambio ya está): {viejo[:70]!r}")
    f.write_text(t.replace(viejo, nuevo), encoding="utf-8")

ancla = '@test "lib: r2_retiro pasa la credencial solo por el entorno del remoto hefestoretiro, nunca en argv" {\n'
rep("tests/acciones-retiro-lib.bats", ancla,
    '@test "lib: r2_retiro_cargar exige el bucket exactamente hefesto-retiro; otro nombre válido → 1" {\n'
    '  C="$HEFESTO_CONF/retiro-r2.env"\n'
    '  for b in otro-bucket hefesto-respaldos hefesto-retiro-x; do\n'
    '    sed -i "s|^RETIRO_R2_BUCKET=.*|RETIRO_R2_BUCKET=$b|" "$C"\n'
    '    run con_lib \'r2_retiro_cargar\'\n'
    '    [ "$status" -eq 1 ] || { echo "aceptó $b"; return 1; }\n'
    '  done\n'
    '}\n\n' + ancla)

ancla = '@test "retiro-r2: plantilla clave=valor que lee acciones.sh, sin nada más" {\n'
rep("tests/tenants-host.bats", ancla,
    '@test "retiro-r2: el bucket es exactamente hefesto-retiro; otro nombre válido se rechaza" {\n'
    '  for b in otro-bucket hefesto-respaldos hefesto-retiro-x; do\n'
    '    run validar -e "$(jq -c --arg b "$b" \'. + {tenants_host_retiro_r2_bucket: $b}\' <<<"$(con "$R2R_OK")")"\n'
    '    [ "$status" -ne 0 ] || { echo "aceptó $b"; return 1; }\n'
    '  done\n'
    '}\n\n' + ancla)

p = pathlib.Path("tests/retiro-no-interferencia.bats")
t = p.read_text(encoding="utf-8")
nuevo = ('\n@test "README: el bucket del retiro es exactamente hefesto-retiro (el rol y acciones.sh rechazan cualquier otro)" {\n'
         '  s=\'bucket exactamente `hefesto-retiro`\'\n'
         '  grep -qF -- "$s" README.md || { echo "falta en README: $s"; return 1; }\n'
         '}\n')
if nuevo in t or not t.endswith("}\n"):
    raise SystemExit("tests/retiro-no-interferencia.bats: el test ya está o el archivo no termina en }")
p.write_text(t + nuevo, encoding="utf-8")
PY
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "tests/acciones-retiro-lib.bats tests/retiro-no-interferencia.bats tests/tenants-host.bats "
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
set +e
bash $S/verificar.sh tenant-volcado-prueba-r8 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-r8-t1 -- env PATH=/usr/bin:$PATH bats -f "exactamente hefesto-retiro" tests/acciones-retiro-lib.bats tests/tenants-host.bats tests/retiro-no-interferencia.bats'
rc=$?
set -e
test "$rc" = 0
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
nf=$(printf '%s\n' "$b" | awk '/^not ok /{c++} END{print c+0}')
na=$(printf '%s\n' "$b" | awk '/aceptó otro-bucket/{c++} END{print c+0}')
if [[ $nf != 3 || $na != 2 || $b != *'falta en README: bucket exactamente'* ]]; then
  printf '%s\n' "- Tarea 1, rojo t1: no fallaron los 3 tests nuevos por el bucket (2× aceptó otro-bucket) y el README (ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=1 fase=shell
# Tarea 1, cambio, verdes y commit. No reanudable a medias: si se cortó antes del commit, git checkout -- roles/tenants_host/tasks/validar.yml roles/tenants_host/files/acciones.sh README.md
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "tests/acciones-retiro-lib.bats tests/retiro-no-interferencia.bats tests/tenants-host.bats "
python3 - <<'PY'
import pathlib
def rep(p, viejo, nuevo):
    f = pathlib.Path(p)
    t = f.read_text(encoding="utf-8")
    if t.count(viejo) != 1 or nuevo in t:
        raise SystemExit(f"{p}: el ancla no está exactamente una vez (o el cambio ya está): {viejo[:70]!r}")
    f.write_text(t.replace(viejo, nuevo), encoding="utf-8")

v = "roles/tenants_host/tasks/validar.yml"
rep(v, "# Credencial del bucket R2 del volcado de retiro: los cuatro datos o ninguno, con las mismas formas que la de\n"
       "# exportaciones, y NUNCA el mismo bucket (las URL de exportación se entregan a terceros; el retiro no).\n",
       "# Credencial del bucket R2 del volcado de retiro: los cuatro datos o ninguno, con las mismas formas que la de\n"
       "# exportaciones, el bucket exactamente hefesto-retiro (un nombre mal escrito mandaría los volcados a otro bucket, quizá\n"
       "# con otro ciclo de vida) y NUNCA el de exportaciones (las URL de exportación se entregan a terceros; el retiro no).\n")
rep(v, "      - tenants_host_retiro_r2_bucket == ''\n"
       "        or tenants_host_retiro_r2_bucket is match('^[a-z0-9][a-z0-9-]{1,61}[a-z0-9]$')\n",
       "      - tenants_host_retiro_r2_bucket in ['', 'hefesto-retiro']\n")
rep(v, "_bucket (distinto del de\n      exportaciones), _access_key_id",
       "_bucket (exactamente\n      hefesto-retiro), _access_key_id")

a = "roles/tenants_host/files/acciones.sh"
rep(a, "# del dueño del proceso (root) sin permisos de grupo ni otros, o algún dato falta o no calza (un endpoint ajeno haría\n"
       "# que el host entregue el volcado y la firma a otro servidor).\n",
       "# del dueño del proceso (root) sin permisos de grupo ni otros, o algún dato falta o no calza (un endpoint ajeno haría\n"
       "# que el host entregue el volcado y la firma a otro servidor; el bucket es exactamente hefesto-retiro).\n")
rep(a, "  [[ $R2R_BUCKET =~ ^[a-z0-9][a-z0-9-]{1,61}[a-z0-9]$ ]]\n",
       "  [[ $R2R_BUCKET == hefesto-retiro ]]\n")

rep("README.md",
    "validación del rol: los cuatro o ninguno, nunca el bucket\n  de exportaciones y `respaldos_prefijo` ≠ `retiro`.\n",
    "validación del rol: los cuatro o ninguno,\n"
    "  bucket exactamente `hefesto-retiro` (otro nombre se rechaza también al cargar la credencial en `acciones.sh`), nunca\n"
    "  el bucket de exportaciones y `respaldos_prefijo` ≠ `retiro`.\n")
PY
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r8 1 '~/bin/carga-segura tenant-volcado-prueba-r8-t1 -- env PATH=/usr/bin:$PATH bats -f "exactamente hefesto-retiro" tests/acciones-retiro-lib.bats tests/tenants-host.bats tests/retiro-no-interferencia.bats'
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r8 1 '~/bin/carga-segura tenant-volcado-prueba-r8-t1b -- env PATH=/usr/bin:$PATH bats -f "retiro-r2" tests/tenants-host.bats'
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r8 1 '~/bin/carga-segura tenant-volcado-prueba-r8-t1c -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-lib.bats tests/acciones-retiro-volcado.bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-borrar.bats tests/retiro-no-interferencia.bats tests/retiro-prueba-aislamiento.bats'
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r8 1 '~/bin/carga-segura tenant-volcado-prueba-r8-t1d -- shellcheck -x roles/tenants_host/files/acciones.sh'
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r8 1 '~/bin/carga-segura tenant-volcado-prueba-r8-t1d -- yamllint roles/tenants_host/tasks/validar.yml'
git -c core.fsmonitor=false commit --only -m "retiro: el bucket del volcado es exactamente hefesto-retiro (rol y acciones.sh)" -m "La revisión de Codex del PR #83 (r7) vio que la validación del rol y r2_retiro_cargar aceptaban cualquier nombre de bucket R2 válido: un nombre mal escrito subiría los volcados a otro bucket, sin la regla de ciclo de vida de 75 días. Ahora se rechaza cualquier valor distinto de hefesto-retiro, igual que ya hacía scripts/retiro-prueba.sh en el Xeon." -- roles/tenants_host/tasks/validar.yml roles/tenants_host/files/acciones.sh README.md tests/acciones-retiro-lib.bats tests/tenants-host.bats tests/retiro-no-interferencia.bats
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count 17d078c..HEAD)" = 1
```

```guion tarea=2 fase=shell
# Tarea 2, tests primero. No reanudable a medias: si se cortó, git checkout -- tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats tests/retiro-no-interferencia.bats
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count 17d078c..HEAD)" = 1
python3 - <<'PY'
import pathlib
def rep(p, viejo, nuevo):
    f = pathlib.Path(p)
    t = f.read_text(encoding="utf-8")
    if t.count(viejo) != 1 or nuevo in t:
        raise SystemExit(f"{p}: el ancla no está exactamente una vez (o el cambio ya está): {viejo[:70]!r}")
    f.write_text(t.replace(viejo, nuevo), encoding="utf-8")

vf = "tests/acciones-retiro-verificar.bats"
# Nuevos: listado y manifiesto truncados, y estado.json anterior a r8 (sin sus bytes) → estado_invalido.
ancla = '@test "verify: manifiesto cambiado en R2 → manifiesto_alterado" {\n'
rep(vf, ancla,
    '@test "verify: un listado truncado en R2 (tamaño distinto del registrado al subir) → listado_truncado" {\n'
    '  volcar_acme\n'
    '  L="$STUB_R2/$PREF/listado.txt.age"\n'
    '  truncate -s "$(($(stat -c %s "$L") / 2))" "$L"\n'
    '  run "$VF" acme\n'
    '  [ "$status" -eq 1 ]\n'
    '  [ "$output" = \'{"ok":false,"error":"listado_truncado"}\' ]\n'
    '}\n\n'
    '@test "verify: un manifiesto truncado en R2 (tamaño distinto del registrado al subir) → manifiesto_truncado" {\n'
    '  volcar_acme\n'
    '  M="$STUB_R2/$PREF/manifiesto.json"\n'
    '  truncate -s "$(($(stat -c %s "$M") / 2))" "$M"\n'
    '  run "$VF" acme\n'
    '  [ "$status" -eq 1 ]\n'
    '  [ "$output" = \'{"ok":false,"error":"manifiesto_truncado"}\' ]\n'
    '}\n\n'
    '@test "verify: estado.json sin listado_bytes o manifiesto_bytes (anterior a r8) → estado_invalido, falla cerrado" {\n'
    '  volcar_acme\n'
    '  E="$ACC_RETIRO/acme/estado.json"\n'
    '  cp "$E" "$BATS_TEST_TMPDIR/estado.bueno"\n'
    '  for campo in listado_bytes manifiesto_bytes; do\n'
    '    jq -c --arg c "$campo" \'del(.[$c])\' "$BATS_TEST_TMPDIR/estado.bueno" > "$E"\n'
    '    run "$VF" acme\n'
    '    [ "$status" -eq 1 ] || { echo "$campo: $output"; return 1; }\n'
    '    [ "$output" = \'{"ok":false,"error":"estado_invalido"}\' ] || { echo "$campo: $output"; return 1; }\n'
    '  done\n'
    '}\n\n'
    '@test "verify: manifiesto cambiado en R2 con el mismo tamaño → manifiesto_alterado" {\n')
# El cambio del manifiesto conserva el tamaño: un cambio de tamaño ahora es manifiesto_truncado.
rep(vf, '''  jq -c '.contenido.entradas = 999' "$M" > "$M.x"\n  mv "$M.x" "$M"\n  run "$VF" acme\n''',
    '''  sed 's/"proposito":"retiro"/"proposito":"RETIRA"/' "$M" > "$M.x"\n'''
    '''  ! cmp -s "$M" "$M.x"\n'''
    '''  [ "$(stat -c %s "$M.x")" = "$(stat -c %s "$M")" ]\n'''
    '''  mv "$M.x" "$M"\n  run "$VF" acme\n''')
# volcado_vacio rehace el manifiesto (otro tamaño): el estado registra su huella Y sus bytes.
rep(vf, '''  jq -c --arg s "$(sha256sum "$M" | cut -d' ' -f1)" '.manifiesto_sha256 = $s' "$E" > "$E.x"\n''',
    '''  jq -c --arg s "$(sha256sum "$M" | cut -d' ' -f1)" --argjson b "$(stat -c %s "$M")" \\\n'''
    '''    '.manifiesto_sha256 = $s | .manifiesto_bytes = $b' "$E" > "$E.x"\n''')

ancla = '@test "dump: age recibe un único destinatario (-r con la pública del tenant), nunca -R, -i ni -d" {\n'
rep("tests/acciones-retiro-volcado.bats", ancla,
    '@test "dump: estado.json registra los bytes de los tres objetos subidos; la respuesta a n8n no cambia" {\n'
    '  export STUB_SYSTEMD_EJECUTAR=1\n'
    '  run "$D" acme\n'
    '  run "$D" acme\n'
    '  [ "$status" -eq 0 ] || { echo "$output"; return 1; }\n'
    '  jq -e --argjson v "$(stat -c %s "$STUB_R2/$PREF/volcado.tar.zst.age")" \\\n'
    '    --argjson l "$(stat -c %s "$STUB_R2/$PREF/listado.txt.age")" --argjson m "$(stat -c %s "$STUB_R2/$PREF/manifiesto.json")" \\\n'
    '    \'.bytes == $v and .listado_bytes == $l and .manifiesto_bytes == $m\' "$ACC_RETIRO/acme/estado.json"\n'
    '  [ "$(jq -r \'keys | join(",")\' <<<"$output")" = "bytes,creado_en,manifiesto_sha256,ok,sha256,ubicacion" ]\n'
    '}\n\n' + ancla)

p = pathlib.Path("tests/retiro-no-interferencia.bats")
t = p.read_text(encoding="utf-8")
nuevo = ('\n@test "README: verify compara el tamaño de los tres objetos (listado_truncado, manifiesto_truncado)" {\n'
         "  for s in '`listado_truncado`' '`manifiesto_truncado`'; do\n"
         '    grep -qF -- "$s" README.md || { echo "falta en README: $s"; return 1; }\n'
         '  done\n'
         '}\n')
if nuevo in t or not t.endswith("}\n"):
    raise SystemExit("tests/retiro-no-interferencia.bats: el test ya está o el archivo no termina en }")
p.write_text(t + nuevo, encoding="utf-8")
PY
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats tests/retiro-no-interferencia.bats "
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
set +e
bash $S/verificar.sh tenant-volcado-prueba-r8 2 --rojo '~/bin/carga-segura tenant-volcado-prueba-r8-t2 -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats tests/retiro-no-interferencia.bats'
rc=$?
set -e
test "$rc" = 0
b=$(awk '/^### VERIFICAR inicio /{b=""} {b=b $0 "\n"} END{printf "%s", b}' ".superpowers/minimax/$SLUG/verificacion.txt")
fallas=$(printf '%s\n' "$b" | awk '/^not ok /')
nf=$(printf '%s\n' "$fallas" | awk 'NF{c++} END{print c+0}')
esperado=1
for t in 'un listado truncado en R2' 'un manifiesto truncado en R2' 'estado.json sin listado_bytes o manifiesto_bytes' \
  'estado.json registra los bytes de los tres objetos' 'README: verify compara el tamaño de los tres objetos'; do
  if [[ $fallas != *"$t"* ]]; then esperado=0; fi
done
if [[ $nf != 5 ]]; then esperado=0; fi
if [[ $esperado != 1 ]]; then
  printf '%s\n' "- Tarea 2, rojo t2: no fallaron exactamente los cinco tests nuevos (listado, manifiesto, estado anterior, dump, README; ver verificacion.txt)." >> ".superpowers/minimax/$SLUG/reporte.md"
fi
```

```guion tarea=2 fase=shell
# Tarea 2, cambio, verdes y commit. No reanudable a medias: si se cortó antes del commit, git checkout -- roles/tenants_host/files/acciones/tenant-retire-dump roles/tenants_host/files/acciones/tenant-retire-verify README.md
test "$(git diff --name-only | LC_ALL=C sort | tr '\n' ' ')" = "tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats tests/retiro-no-interferencia.bats "
python3 - <<'PY'
import pathlib
def rep(p, viejo, nuevo):
    f = pathlib.Path(p)
    t = f.read_text(encoding="utf-8")
    if t.count(viejo) != 1 or nuevo in t:
        raise SystemExit(f"{p}: el ancla no está exactamente una vez (o el cambio ya está): {viejo[:70]!r}")
    f.write_text(t.replace(viejo, nuevo), encoding="utf-8")

d = "roles/tenants_host/files/acciones/tenant-retire-dump"
rep(d, "# la raíz de confianza que usa tenant-retire-verify. Nunca queda en el nodo un dump ni un temporal con datos.\n",
       "# la raíz de confianza que usa tenant-retire-verify (huellas y bytes de los tres objetos: bytes, listado_bytes,\n"
       "# manifiesto_bytes). Nunca queda en el nodo un dump ni un temporal con datos.\n")
rep(d, '''  msha=$(sha256sum "$tmp/manifiesto.json" | cut -d' ' -f1)\n''',
       '''  msha=$(sha256sum "$tmp/manifiesto.json" | cut -d' ' -f1)\n'''
       '''  lbytes=$(stat -c %s "$tmp/listado.txt.age")\n'''
       '''  mbytes=$(stat -c %s "$tmp/manifiesto.json")\n''')
rep(d, '''    --argjson e "$ahora" --arg m "$msha" --arg d "$pub" \\\n'''
       '''    '{ubicacion: $u, sha256: $sha, bytes: $bytes, creado_en: $c, creado_epoch: $e, manifiesto_sha256: $m, destinatario: $d}' \\\n''',
       '''    --argjson e "$ahora" --arg m "$msha" --arg d "$pub" --argjson lb "$lbytes" --argjson mb "$mbytes" \\\n'''
       '''    '{ubicacion: $u, sha256: $sha, bytes: $bytes, creado_en: $c, creado_epoch: $e, manifiesto_sha256: $m, destinatario: $d,\n'''
       '''      listado_bytes: $lb, manifiesto_bytes: $mb}' \\\n''')

v = "roles/tenants_host/files/acciones/tenant-retire-verify"
rep(v, "# La raíz de confianza es /var/lib/hefesto/retiro/<id>/estado.json (en el nodo, no en R2). La acción objetos el prefijo\n"
       "# del volcado (tamaño de cada objeto), lee solo el manifiesto (≤ 64 KiB) y lo compara con el estado: huella del\n"
       "# manifiesto, huella y bytes del volcado cifrado, entradas del manifiesto contra las del listado.",
       "# La raíz de confianza es /var/lib/hefesto/retiro/<id>/estado.json (en el nodo, no en R2). La acción lista el prefijo\n"
       "# del volcado y compara el tamaño de los tres objetos con el registrado al subir (volcado_truncado, listado_truncado,\n"
       "# manifiesto_truncado), lee solo el manifiesto (≤ 64 KiB) y lo compara con el estado: huella del manifiesto, huella y\n"
       "# bytes del volcado cifrado, entradas del manifiesto contra las del listado. Un estado.json sin listado_bytes o\n"
       "# manifiesto_bytes (escrito antes de que el volcado los registrara) es estado_invalido: falla cerrado.")
rep(v, "#   volcado_ausente, listado_ausente, manifiesto_ausente, volcado_truncado, manifiesto_alterado, volcado_vacio.\n",
       "#   volcado_ausente, listado_ausente, manifiesto_ausente, volcado_truncado, listado_truncado, manifiesto_truncado,\n"
       "#   manifiesto_alterado, volcado_vacio.\n")
rep(v, '''  and (.bytes | type == "number" and . > 0 and . == floor)' <<<"$estado" > /dev/null 2>&1 || fallar estado_invalido\n''',
       '''  and (.bytes | type == "number" and . > 0 and . == floor)\n'''
       '''  and (.listado_bytes | type == "number" and . > 0 and . == floor)\n'''
       '''  and (.manifiesto_bytes | type == "number" and . > 0 and . == floor)' <<<"$estado" > /dev/null 2>&1 || fallar estado_invalido\n''')
rep(v, '''jq -e 'any(.[]; .Name == "listado.txt.age")' <<<"$objetos" > /dev/null || fallar listado_ausente\n'''
       '''jq -e 'any(.[]; .Name == "manifiesto.json")' <<<"$objetos" > /dev/null || fallar manifiesto_ausente\n''',
       '''tam_listado=$(jq -r '[.[] | select(.Name == "listado.txt.age") | .Size] | first // empty' <<<"$objetos")\n'''
       '''[[ -n $tam_listado ]] || fallar listado_ausente\n'''
       '''[[ $tam_listado == "$(jq -r '.listado_bytes' <<<"$estado")" ]] || fallar listado_truncado\n'''
       '''tam_manifiesto=$(jq -r '[.[] | select(.Name == "manifiesto.json") | .Size] | first // empty' <<<"$objetos")\n'''
       '''[[ -n $tam_manifiesto ]] || fallar manifiesto_ausente\n'''
       '''[[ $tam_manifiesto == "$(jq -r '.manifiesto_bytes' <<<"$estado")" ]] || fallar manifiesto_truncado\n''')

r = "README.md"
rep(r, "`volcado_ausente`, `listado_ausente`, `manifiesto_ausente`, `volcado_truncado`, `manifiesto_alterado`, `volcado_vacio`, `estado_invalido` |",
       "`volcado_ausente`, `listado_ausente`, `manifiesto_ausente`, `volcado_truncado`, `listado_truncado`, `manifiesto_truncado`, `manifiesto_alterado`, `volcado_vacio`, `estado_invalido` |")
rep(r, "  borra); recién entonces escribe `/var/lib/hefesto/retiro/<id>/estado.json` (root 0600), la raíz de confianza.\n"
       "  `tenant-retire-verify` compara tamaño y manifiesto contra ese estado. La prueba",
       "  borra); recién entonces escribe `/var/lib/hefesto/retiro/<id>/estado.json` (root 0600, con las huellas del volcado y del\n"
       "  manifiesto y los bytes de los tres objetos), la raíz de confianza. `tenant-retire-verify` compara el tamaño de los\n"
       "  tres objetos (`volcado_truncado`, `listado_truncado`, `manifiesto_truncado`) y la huella del manifiesto contra ese\n"
       "  estado; un `estado.json` sin esos bytes (anterior a este cambio) da `estado_invalido`. La prueba")
PY
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r8 2 '~/bin/carga-segura tenant-volcado-prueba-r8-t2 -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats tests/retiro-no-interferencia.bats'
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r8 2 '~/bin/carga-segura tenant-volcado-prueba-r8-t2b -- env PATH=/usr/bin:$PATH bats tests/acciones-retiro-borrar.bats tests/acciones-retiro-lib.bats tests/retiro-prueba.bats tests/retiro-prueba-aislamiento.bats tests/retiro-quitar.bats tests/ops-dispatch-retiro.bats'
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r8 2 '~/bin/carga-segura tenant-volcado-prueba-r8-t2d -- env PATH=/usr/bin:$PATH bats -f "^README: " tests/tenants-host.bats tests/separacion-entidades.bats tests/respaldos-rol.bats tests/documentacion-desfasada.bats'
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r8 2 '~/bin/carga-segura tenant-volcado-prueba-r8-t2c -- shellcheck -x roles/tenants_host/files/acciones/tenant-retire-dump roles/tenants_host/files/acciones/tenant-retire-verify roles/tenants_host/files/acciones.sh'
git -c core.fsmonitor=false commit --only -m "retiro: verify compara el tamaño de los tres objetos contra el estado del nodo" -m "La revisión de Codex del PR #83 (r7) vio que tenant-retire-verify solo comparaba el tamaño del volcado; listado.txt.age y manifiesto.json se comprobaban por existencia y un listado truncado pasaba. El volcado registra ahora en estado.json los bytes del listado y del manifiesto que sube, y verify los compara (listado_truncado, manifiesto_truncado). Un estado.json sin esos bytes da estado_invalido (falla cerrado): el PR no está en main y no hay estados anteriores que conservar. La respuesta a n8n no cambia." -- roles/tenants_host/files/acciones/tenant-retire-dump roles/tenants_host/files/acciones/tenant-retire-verify README.md tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats tests/retiro-no-interferencia.bats
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count 17d078c..HEAD)" = 2
```

```guion tarea=final fase=shell
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r8 final '~/bin/carga-segura tenant-volcado-prueba-r8-final -- red-team-fuzzer .'
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r8 final '~/bin/carga-segura tenant-volcado-prueba-r8-final -- universal-pattern-detector --with-semgrep .'
~/bin/carga-segura tenant-volcado-prueba-r8-espera -- true
bash $S/verificar.sh tenant-volcado-prueba-r8 final '~/bin/carga-segura tenant-volcado-prueba-r8-final -- shellcheck -x roles/tenants_host/files/acciones.sh roles/tenants_host/files/acciones/tenant-retire-dump roles/tenants_host/files/acciones/tenant-retire-verify'
```

```guion tarea=final fase=shell
test -z "$(git status --short -- . ':!.superpowers')"
test "$(git rev-list --count 17d078c..HEAD)" = 2
test "$(git rev-list --count --merges 17d078c..HEAD)" = 0
test "$(git rev-parse HEAD~2)" = "$(git rev-parse 17d078c)"
archivos=$(git diff --name-only 17d078c HEAD | LC_ALL=C sort | tr '\n' ' ')
test "$archivos" = "README.md roles/tenants_host/files/acciones.sh roles/tenants_host/files/acciones/tenant-retire-dump roles/tenants_host/files/acciones/tenant-retire-verify roles/tenants_host/tasks/validar.yml tests/acciones-retiro-lib.bats tests/acciones-retiro-verificar.bats tests/acciones-retiro-volcado.bats tests/retiro-no-interferencia.bats tests/tenants-host.bats "
```

## Crítica del plan (excepción de Brain, 4-dic)

agy sin sesión, 4-dic (Copilot sin respuesta, DeepSeek 402): crítica de Claude (opus, solo lectura; Codex sin cuota hasta 05:48) en `minimax/tenant-volcado-prueba-r8/critica-claude-1.md`; sellado con `ARQ_CRITICA_PLAN=0` según la excepción de Brain. Veredicto literal:

> # Crítica Codex 1 de tenant-volcado-prueba-r8 (2026-12-04 07:09, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)
>
> No encontré defectos que bloqueen el plan.
>
> **Lo que comprobé (solo leyendo archivos; no ejecuté nada):**
> - **Anclas.** Todos los reemplazos exactos de los bloques python calzan una sola vez con el código actual: `validar.yml:112-113`, `:123-124` y `:132-133`; `acciones.sh:376-377` y `:395`; `tenant-retire-dump:19`, `:117` y `:133-134`; `tenant-retire-verify:6-8`, `:15`, `:37` y `:53-54`; `README.md:1030`, `:1140-1141` y `:1148-1149`; y los tests `acciones-retiro-verificar.bats:55`, `:58-60` y `:71`, más los anclajes de `acciones-retiro-lib.bats:37`, `tenants-host.bats:1158` y `acciones-retiro-volcado.bats:65`. Los ayudantes que usan los tests nuevos existen: `con_lib`, `validar`, `con`, `R2R_OK`, `PREF`, `volcar_acme` y `$HEFESTO_CONF/retiro-r2.env`.
> - **Rojos.** En la Tarea 1 fallan 3 tests y en dos sale «aceptó otro-bucket», porque hoy la regex acepta el nombre. En la Tarea 2, con el código viejo, salen así:
>   - listado truncado y estado sin bytes: dan `ok`;
>   - manifiesto truncado: da `manifiesto_alterado`;
>   - el test del volcado: el estado no tiene `listado_bytes`;
>   - el test del README: el texto todavía no está.
>   
>   Son exactamente 5. Los dos tests ajustados pasan con el código viejo. El cambio de `"retiro"` a `"RETIRA"` conserva el tamaño y altera la huella, así que da `manifiesto_alterado`.
> - **Verdes.** Ninguno pasa sin el cambio. `volcado_vacio` registra ahora `manifiesto_bytes`, y el listado no se toca. El test existente que usa el mismo bucket para retiro y exportaciones sigue fallando por `:129-130`.
> - **Comandos.** Los de `verificar.sh` del guion coinciden letra por letra con los del cuerpo del plan. El bloque se lee bien con el formato real de `verificar.sh`: marcas `### VERIFICAR inicio/fin` y `--rojo` invertido. El target `make hooks` existe. La lista final de 10 archivos está bien ordenada con `LC_ALL=C`.
> - **Límites.** No hay Docker, ni `gh`, ni ssh ni secretos en los bloques `guion`. El final remoto con `gh` queda fuera del guion. Los commits usan `--only` con sus rutas exactas.
>
> **Nota menor, sin objeción:** `plan.md:191-192` dice que un hallazgo preexistente de los escáneres «se anota en reporte.md». En cambio, el bloque `tarea=final` (`:557-559`) corre con `bash -e`, así que una salida distinta de 0 lo para con `bloqueo.md`. Ante un hallazgo el guion se detiene en vez de seguir, que es lo seguro, y en la prueba en seco los escáneres no encontraron nada. Solo el texto queda impreciso.
>
> VEREDICTO: APROBADO

Respuesta del arquitecto: Sin objeciones. Base 0f91deb (punta de main): la revisión ve el PR #83 completo con las correcciones de r8.

## Fuera de alcance

- Releer de R2 el tamaño del listado tras subirlo en `tenant-retire-dump` (hoy se relee la huella del volcado y del
  manifiesto; el listado se registra con el tamaño local de lo que se subió): un listado que llegue truncado lo detecta
  el primer `verify` (`listado_truncado`).
- Migrar o rehacer `estado.json` anteriores a r8 (se asume que no hay en producción: el PR no está en `main`); si
  apareciera uno, `verify` da `estado_invalido` y se rehace el volcado.
- El intermitente de `tests/retiro-prueba-muestra.bats:59-71` (la mutación con `dd` del byte 100 no cambia nada si ese
  byte ya era `X`, 1/256) y el del mismo estilo de `tests/retiro-prueba.bats` («un volcado alterado en R2»): otro slug.
- Editar los planes sellados de slugs anteriores (`tenant-volcado-retiro-r3`, decisiones 1 y 5): este plan deja
  registrada la decisión nueva.
- Crear el bucket `hefesto-retiro`, su regla de ciclo de vida, los tokens y la entrada en sops (runbook de César), y
  `docs/lista-produccion-hefesto.md` (no lista aún el bucket del retiro).
- Pendientes de r5–r7 sin cambios (nombres de `archivos/` que escapen `tar -tv`, `*.partial` de rclone,
  `make restauracion-vps`, identidad `prueba-retiro`, `make retiro-reenvolver`).
- Mezclar `main` otra vez, rebasar, push, PR o merge desde el guion (el push de los dos commits lo hace el arquitecto
  antes del final remoto).

## Datos de cliente: no

Plan de infraestructura (Ansible, bats, CI): no contiene ni maneja datos de clientes; secretos solo por nombre de variable.

PLAN_LISTO
