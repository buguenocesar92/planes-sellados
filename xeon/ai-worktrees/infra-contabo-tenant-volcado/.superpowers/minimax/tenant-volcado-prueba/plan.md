# Plan tenant-volcado-prueba: prueba periódica de descifrado y restauración de los volcados de retiro, fuera del nodo

> Verificación según la regla de César (2-dic, 02:30): «nada de carga en este xeon nunca más, todo por github». En local solo el test puntual de cada tarea, por carga-segura; la suite completa, los linters del repo entero, Docker y los builds los corre el CI del PR, que es la evidencia del final.

Repo: `infra-contabo` (Hefesto, cuenta personal; nunca Graneros). Worktree:
`/home/cesar/ai-worktrees/infra-contabo-tenant-volcado`, misma rama `feature/tenant-volcado-retiro`. **Va después de
`tenant-volcado-retiro`**: usa su acción `tenant-retire-dump` para fabricar volcados de prueba, sus stubs
(`tests/stubs/retiro-rclone`, `retiro-docker`, `retiro-systemd-run`, `retiro-age`), `tests/retiro-ayudante.bash` y
`scripts/retiro-llavero.sh`. No se construye hasta que ese plan esté aprobado.

Pedido (coordinador, 1-dic, a partir de dev-6a): una prueba de descifrado y restauración **fuera del nodo**, periódica y
por muestreo, que deje constancia. Corre en el Xeon, que tiene una de las identidades del llavero (decisión 3 del plan
`tenant-volcado-retiro`).

## Diagnóstico

- El nodo no puede descifrar (la privada de cada tenant no está ahí): `tenant-retire-verify` solo comprueba tamaño y
  huella del manifiesto contra el estado del nodo (plan `tenant-volcado-retiro`, decisión 5). Falta comprobar que el
  objeto entero tiene la huella del manifiesto **después** de subido, que se descifra con la privada del tenant, que
  el tar lista lo que dice el manifiesto y que dumps, datadirs y volúmenes están completos.
- Objetos en R2: `retiro/<id>/<AAAAMMDDTHHMMSSZ>/{volcado.tar.zst.age,listado.txt.age,manifiesto.json}` (contrato del
  manifiesto en el plan anterior, sección «Contratos»).
- Llavero: `tenants/<id>.age.key.age` cifrado para `tenants/llavero.destinatarios`; la identidad del Xeon vive en
  `~/.config/hefesto/retiro-llavero.key` (0600; la crea César).
- Patrón de scripts del Xeon con salida de una línea y constancia: `scripts/hefesto-doctor.sh`,
  `scripts/age-verificar.sh` (`tests/age-verificar.bats`). Aviso: `avisar-telegram "<texto>"` (solo estado y nombres).
- Carga del Xeon: lo pesado va por `~/bin/carga-segura` (memoria `feedback-carga-segura-xeon`); el timer lo envuelve,
  el script no lo llama.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No.** Un script lineal de comprobaciones con una salida por motivo; las comprobaciones son
funciones con nombre (`comprobar_huella`, `comprobar_listado`, `comprobar_bases`, `comprobar_volumenes`). Un Chain of
Responsibility formal no agrega nada en bash.

## Decisiones del arquitecto

1. **Dónde corre:** en el Xeon, como usuario `cesar`, con un token R2 de **solo lectura** del bucket de respaldos de
   Hefesto (`~/.config/hefesto/retiro-r2-lectura.env`, 0600, claves `RETIRO_R2_*` como en el nodo). Nunca el token del
   nodo (que puede borrar).
2. **Qué prueba** (`probar <id> <fecha>`), en orden y con motivo propio:
   `sin_credencial`, `sin_identidad`, `sin_clave_tenant` → descarga de `manifiesto.json` (`descarga_fallida`,
   `manifiesto_invalido` si no es el JSON del contrato con `client_id` = id) → descarga del volcado al directorio de
   trabajo → `tamano_distinto` (bytes ≠ `cifrado.bytes`) → `huella_distinta` (sha256 ≠ `cifrado.sha256`) → descifra
   la privada del tenant con la identidad del Xeon (`clave_tenant_ilegible`) → descifra el listado y compara su sha256
   con `listado.sha256_claro` (`listado_distinto`) → descifra y extrae el volcado (`descifrado_fallido`) → líneas de
   `tar -t` = `contenido.entradas` (`entradas_distintas`) → cada base: `dump` con el tamaño del manifiesto y cabecera
   válida (`wordpress.sql` empieza con `-- MariaDB dump` o `-- MySQL dump`; `odoo.dump` empieza con `PGDMP`), `datadir`
   con sus bytes (`odoodb/PG_VERSION` presente para odoo) (`base_ilegible`) → cada volumen: bytes y archivos de
   `archivos/<nombre>` = manifiesto (`volumen_distinto`).
   La carga real de los dumps en un MariaDB/Postgres efímero queda fuera (decisión de César; exige contenedores).
3. **La privada nunca toca el disco:** se descifra a una variable y se entrega a age por sustitución de procesos
   (`-i <(printf '%s\n' "$priv")`, una tubería `/dev/fd`); sin here-strings, here-docs, `mktemp` ni archivos de clave.
4. **Directorio de trabajo** `RETIRO_PRUEBA_TRABAJO` (por omisión `~/.cache/hefesto/retiro-prueba`, 0700): se vacía al
   empezar y al terminar (`trap`), pase lo que pase. Nunca `/tmp` (memoria `worktrees-fuera-de-tmp`).
5. **Constancia:** una línea JSON por prueba en `RETIRO_PRUEBA_CONSTANCIAS` (por omisión
   `~/Dev/reports/personal/retiro-pruebas.jsonl`, 0600):
   `{"probado_en":"<ISO Z>","id":"<id>","ubicacion":"retiro/<id>/<fecha>","resultado":"ok|falla|sin_volcados","motivo":"<m>|","sha256":"<hex>|","entradas":N}`.
   Sin nombres de archivos ni datos del tenant.
6. **Muestreo:** `muestra [N]` (N por omisión 1, máximo 10) lista `retiro/` (ids) y cada `retiro/<id>/` (fechas), y
   prueba N volcados distintos; con `RETIRO_PRUEBA_SEMILLA=<n>` la elección es determinista (índice `(n + k) mod total`
   para k = 0..N-1 sobre la lista ordenada), si no `$RANDOM`. Sin volcados: `MUESTRA_SIN_VOLCADOS`, una constancia
   `sin_volcados` y 0.
7. **Aviso:** con una falla, `"$AVISAR" "infra-contabo: prueba de retiro <id> falló (<motivo>)"` (`RETIRO_PRUEBA_AVISAR`,
   por omisión `avisar-telegram`; si no existe, no avisa). Nunca código ni datos.
8. **Periódica:** unidades `systemd --user` en el repo (`scripts/systemd/retiro-prueba.service` y `.timer`, semanal,
   `Persistent=true`), `ExecStart=%h/bin/carga-segura bash %h/Dev/personal/infra-contabo/scripts/retiro-prueba.sh
   muestra 1`. Instalarlas y activarlas es de César (Fuera de alcance).

## Contrato de salida

- `probar <id> <fecha>`: 0 `PRUEBA_OK id=<id> ubicacion=retiro/<id>/<fecha> entradas=<n>`; 1 `PRUEBA_FALLA id=<id>
  motivo=<m>`; 2 uso (id `^[a-z][a-z0-9]{2,19}$`, fecha `^[0-9]{8}T[0-9]{6}Z$`).
- `muestra [N]`: una línea `PRUEBA_*` por volcado y al final `MUESTRA probados=<n> fallas=<f>`; 1 si `f > 0`; o
  `MUESTRA_SIN_VOLCADOS` y 0.
- rclone: remoto `hefestoretiro` definido solo por `RCLONE_CONFIG_HEFESTORETIRO_*` en el entorno del proceso; ruta
  remota como último argumento (`cat`, `copyto <remoto> <local>`, `lsjson --dirs-only <remoto>/`). Binario
  `RETIRO_PRUEBA_RCLONE` (por omisión `rclone`).

## Regla para todo simulado que registre argv

La del plan `tenant-volcado-retiro`: `printf '%s\0' "$@"`, leída con `llamadas`. Nunca `$*`. Este plan reutiliza
`tests/stubs/retiro-rclone` (que ya soporta `--dirs-only` y `cat`); **agrega** el caso `copyto <remoto> <local>`
(descarga) sin romper el de subida: si el penúltimo argumento empieza con `hefestoretiro:`, copia del R2 falso al local.

```bash
# Cambio en tests/stubs/retiro-rclone, rama copyto (reemplaza el cuerpo de copyto):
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

## Tarea 1: `scripts/retiro-prueba.sh probar` y `muestra`

Archivos: `scripts/retiro-prueba.sh` (nuevo, 0755, bash, `set -euo pipefail`, `umask 077`), `tests/stubs/retiro-rclone`
(el cambio de arriba), `tests/retiro-prueba.bats` (nuevo). Variables: `RETIRO_PRUEBA_R2_ENV`, `RETIRO_PRUEBA_IDENTIDAD`,
`RETIRO_LLAVERO_DIR` (por omisión `<raíz>/tenants`), `RETIRO_PRUEBA_TRABAJO`, `RETIRO_PRUEBA_CONSTANCIAS`,
`RETIRO_PRUEBA_AHORA` (epoch; vacío → `date +%s`), `RETIRO_PRUEBA_SEMILLA`, `RETIRO_PRUEBA_RCLONE`,
`RETIRO_PRUEBA_AVISAR`. La credencial se lee como datos (nunca `source`), con las mismas reglas que `r2_retiro_cargar`
(archivo regular propio, sin permisos de grupo/otros, endpoint `https://<32 hex>.r2.cloudflarestorage.com`).

```bash
#!/usr/bin/env bats
# tests/retiro-prueba.bats
bats_require_minimum_version 1.5.0
load ayudante
load retiro-ayudante

S="$RAIZ/scripts/retiro-prueba.sh"
D="$RAIZ/roles/tenants_host/files/acciones/tenant-retire-dump"
LL="$RAIZ/scripts/retiro-llavero.sh"
PREF="hefesto-respaldos/retiro/acme/20261201T000000Z"

setup() {
  preparar_retiro
  # Llavero de prueba: identidad «del Xeon» y par del tenant generado por el llavero (la pública va al «nodo»).
  export RETIRO_LLAVERO_DIR="$BATS_TEST_TMPDIR/tenants"
  mkdir -p "$RETIRO_LLAVERO_DIR"
  age-keygen -o "$BATS_TEST_TMPDIR/xeon.key" 2> /dev/null
  age-keygen -y "$BATS_TEST_TMPDIR/xeon.key" > "$RETIRO_LLAVERO_DIR/llavero.destinatarios"
  "$LL" alta acme > /dev/null
  cp "$RETIRO_LLAVERO_DIR/acme.age.pub" "$HEFESTO_CONF/retiro-age/acme.pub"
  STUB_SYSTEMD_EJECUTAR=1 "$D" acme > /dev/null || true
  STUB_SYSTEMD_EJECUTAR=1 "$D" acme > /dev/null
  rm -rf "$STUB_DIR/rclone"
  # Entorno del Xeon.
  export RETIRO_PRUEBA_IDENTIDAD="$BATS_TEST_TMPDIR/xeon.key"
  export RETIRO_PRUEBA_R2_ENV="$BATS_TEST_TMPDIR/r2-lectura.env"
  cp "$HEFESTO_CONF/retiro-r2.env" "$RETIRO_PRUEBA_R2_ENV"
  chmod 0600 "$RETIRO_PRUEBA_R2_ENV"
  export RETIRO_PRUEBA_TRABAJO="$BATS_TEST_TMPDIR/trabajo" RETIRO_PRUEBA_CONSTANCIAS="$BATS_TEST_TMPDIR/pruebas.jsonl"
  export RETIRO_PRUEBA_RCLONE="$ACC_RCLONE" RETIRO_PRUEBA_AHORA=1796688000 # 2026-12-08T00:00:00Z
  export RETIRO_PRUEBA_AVISAR="$BATS_TEST_TMPDIR/bin/avisar"
  printf '#!/usr/bin/env bash\nmkdir -p "$STUB_DIR/avisar"\nprintf "%%s\\0" "$@" > "$STUB_DIR/avisar/$(date +%%s%%N).argv"\n' \
    > "$RETIRO_PRUEBA_AVISAR"
  chmod +x "$RETIRO_PRUEBA_AVISAR"
}

ultima_constancia() { tail -n 1 "$RETIRO_PRUEBA_CONSTANCIAS"; }

@test "prueba: descarga, huella, descifrado con la privada del llavero, listado, entradas, bases y volúmenes → ok con constancia" {
  run "$S" probar acme 20261201T000000Z
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  n=$(jq .contenido.entradas "$STUB_R2/$PREF/manifiesto.json")
  [ "$output" = "PRUEBA_OK id=acme ubicacion=retiro/acme/20261201T000000Z entradas=$n" ]
  jq -e --arg sha "$(jq -r .cifrado.sha256 "$STUB_R2/$PREF/manifiesto.json")" --argjson n "$n" '
    . == {probado_en: "2026-12-08T00:00:00Z", id: "acme", ubicacion: "retiro/acme/20261201T000000Z",
          resultado: "ok", motivo: "", sha256: $sha, entradas: $n}' <<<"$(ultima_constancia)"
  [ "$(stat -c %a "$RETIRO_PRUEBA_CONSTANCIAS")" = 600 ]
  # Nada queda en el directorio de trabajo; la constancia no lleva nombres de archivos del tenant.
  [ -z "$(ls -A "$RETIRO_PRUEBA_TRABAJO")" ]
  run ! grep -q 'index.php' "$RETIRO_PRUEBA_CONSTANCIAS"
  [ ! -d "$STUB_DIR/avisar" ]
}

@test "prueba: con las bases corriendo (dumps) también restaura y comprueba las cabeceras" {
  rm -rf "$STUB_R2/hefesto-respaldos/retiro/acme" "$ACC_RETIRO/acme"
  STUB_WP_DB=c0ffee0000a1 STUB_ODOO_DB=c0ffee0000b2 STUB_SYSTEMD_EJECUTAR=1 "$D" acme > /dev/null || true
  STUB_WP_DB=c0ffee0000a1 STUB_ODOO_DB=c0ffee0000b2 STUB_SYSTEMD_EJECUTAR=1 "$D" acme > /dev/null
  run "$S" probar acme 20261201T000000Z
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [[ "$output" == PRUEBA_OK* ]]
}

@test "prueba: un volcado alterado en R2 → huella_distinta; truncado → tamano_distinto; avisa sin datos" {
  V="$STUB_R2/$PREF/volcado.tar.zst.age"
  cp "$V" "$BATS_TEST_TMPDIR/v.bueno"
  printf 'X' | dd of="$V" bs=1 seek=100 conv=notrunc 2> /dev/null
  run "$S" probar acme 20261201T000000Z
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=huella_distinta' ]
  jq -e '.resultado == "falla" and .motivo == "huella_distinta"' <<<"$(ultima_constancia)"
  run llamadas avisar
  [ "$output" = '["infra-contabo: prueba de retiro acme falló (huella_distinta)"]' ]
  cp "$BATS_TEST_TMPDIR/v.bueno" "$V"
  truncate -s 100 "$V"
  run "$S" probar acme 20261201T000000Z
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=tamano_distinto' ]
  [ -z "$(ls -A "$RETIRO_PRUEBA_TRABAJO")" ]
}

@test "prueba: manifiesto que promete más de lo que hay (volcado truncado en origen) → entradas_distintas o volumen_distinto" {
  M="$STUB_R2/$PREF/manifiesto.json"
  cp "$M" "$BATS_TEST_TMPDIR/m.bueno"
  jq -c '.contenido.entradas += 1' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme 20261201T000000Z
  [ "$status" -eq 1 ]
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=entradas_distintas' ]
  jq -c '.contenido.volumenes[0].bytes += 1' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme 20261201T000000Z
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=volumen_distinto' ]
  jq -c '.contenido.bases[0].bytes += 1' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme 20261201T000000Z
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=base_ilegible' ]
  jq -c '.listado.sha256_claro = "0000000000000000000000000000000000000000000000000000000000000000"' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme 20261201T000000Z
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=listado_distinto' ]
  jq -c '.client_id = "beta"' "$BATS_TEST_TMPDIR/m.bueno" > "$M"
  run "$S" probar acme 20261201T000000Z
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=manifiesto_invalido' ]
}

@test "prueba: sin identidad, sin clave del tenant, identidad equivocada o sin credencial → su motivo" {
  mv "$RETIRO_PRUEBA_IDENTIDAD" "$BATS_TEST_TMPDIR/xeon.fuera"
  run "$S" probar acme 20261201T000000Z
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=sin_identidad' ]
  age-keygen -o "$RETIRO_PRUEBA_IDENTIDAD" 2> /dev/null
  run "$S" probar acme 20261201T000000Z
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=clave_tenant_ilegible' ]
  mv "$BATS_TEST_TMPDIR/xeon.fuera" "$RETIRO_PRUEBA_IDENTIDAD"
  mv "$RETIRO_LLAVERO_DIR/acme.age.key.age" "$BATS_TEST_TMPDIR/k"
  run "$S" probar acme 20261201T000000Z
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=sin_clave_tenant' ]
  mv "$BATS_TEST_TMPDIR/k" "$RETIRO_LLAVERO_DIR/acme.age.key.age"
  chmod 0644 "$RETIRO_PRUEBA_R2_ENV"
  run "$S" probar acme 20261201T000000Z
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=sin_credencial' ]
  chmod 0600 "$RETIRO_PRUEBA_R2_ENV"
  run "$S" probar acme 20271231T000000Z
  [ "$output" = 'PRUEBA_FALLA id=acme motivo=descarga_fallida' ]
}

@test "prueba: la credencial va solo por el entorno; la privada nunca toca el disco ni el registro" {
  export TMPDIR="$BATS_TEST_TMPDIR/tmp"
  mkdir -p "$TMPDIR"
  run "$S" probar acme 20261201T000000Z
  [ "$status" -eq 0 ]
  sin_credencial_en_argv
  for e in "$STUB_DIR"/rclone/*.entorno; do
    grep -qx "RCLONE_CONFIG_HEFESTORETIRO_SECRET_ACCESS_KEY=$R2_SECRETO" "$e"
  done
  [ -z "$(ls -A "$TMPDIR")" ]
  run ! grep -rqa 'AGE-SECRET-KEY-' "$RETIRO_PRUEBA_TRABAJO" "$RETIRO_PRUEBA_CONSTANCIAS" "$STUB_DIR"
  run ! grep -nE '<<<|<<-?[[:space:]]*["'"'"']?[A-Za-z_]+|mktemp|/tmp' "$S"
}

@test "muestra: elige N volcados distintos de forma determinista con semilla y resume; sin volcados no falla" {
  mkdir -p "$STUB_R2/hefesto-respaldos/retiro/beta/20261202T000000Z"
  cp "$STUB_R2/$PREF"/* "$STUB_R2/hefesto-respaldos/retiro/beta/20261202T000000Z/"
  RETIRO_PRUEBA_SEMILLA=0 run "$S" muestra 1
  [ "$status" -eq 0 ] || { echo "$output"; return 1; }
  [ "${lines[0]}" = "PRUEBA_OK id=acme ubicacion=retiro/acme/20261201T000000Z entradas=$(jq .contenido.entradas "$STUB_R2/$PREF/manifiesto.json")" ]
  [ "${lines[-1]}" = 'MUESTRA probados=1 fallas=0' ]
  # beta: copia de acme (client_id = acme) y sin clave propia → falla y lo dice.
  RETIRO_PRUEBA_SEMILLA=1 run "$S" muestra 1
  [ "$status" -eq 1 ]
  [[ "${lines[0]}" == 'PRUEBA_FALLA id=beta motivo='* ]]
  [ "${lines[-1]}" = 'MUESTRA probados=1 fallas=1' ]
  RETIRO_PRUEBA_SEMILLA=0 run "$S" muestra 5
  [ "${lines[-1]}" = 'MUESTRA probados=2 fallas=1' ]
  rm -rf "$STUB_R2/hefesto-respaldos/retiro"
  mkdir -p "$STUB_R2/hefesto-respaldos/retiro"
  run "$S" muestra 1
  [ "$status" -eq 0 ]
  [ "$output" = 'MUESTRA_SIN_VOLCADOS' ]
  jq -e '.resultado == "sin_volcados"' <<<"$(ultima_constancia)"
}

@test "prueba: argumentos inválidos → 2" {
  for a in '' 'probar' 'probar acme' 'probar Acme 20261201T000000Z' 'probar acme 20261201' 'probar ../x 20261201T000000Z' \
    'muestra 0' 'muestra 11' 'muestra x' 'borrar acme'; do
    # shellcheck disable=SC2086
    run "$S" $a
    [ "$status" -eq 2 ] || { echo "aceptó [$a]"; return 1; }
  done
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-prueba 1 --rojo '~/bin/carga-segura tenant-volcado-prueba-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-prueba 1 '~/bin/carga-segura tenant-volcado-prueba-t1 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba.bats'` → 0 (mismo comando literal que el rojo).
- Verde, lint puntual: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-prueba 1 '~/bin/carga-segura tenant-volcado-prueba-t1 -- shellcheck -x scripts/retiro-prueba.sh tests/stubs/retiro-rclone'` → 0. La regresión de `tests/acciones-retiro-volcado.bats` (por la rama `copyto` del stub) la comprueba el CI del PR (job Tests).
- Commit: `git commit --only -- scripts/retiro-prueba.sh tests/stubs/retiro-rclone tests/retiro-prueba.bats -m "retiro: prueba en el Xeon que descarga, descifra y restaura volcados de retiro por muestreo y deja constancia"`.

## Tarea 2: unidades `systemd --user` y README

Archivos: `scripts/systemd/retiro-prueba.service`, `scripts/systemd/retiro-prueba.timer` (nuevos), `README.md`,
`tests/retiro-prueba-unidades.bats` (nuevo).
- `.service`: `Type=oneshot`, `ExecStart=%h/bin/carga-segura bash %h/Dev/personal/infra-contabo/scripts/retiro-prueba.sh muestra 1`,
  `Nice=10`, `IOSchedulingClass=idle`, sin `Environment=` con credenciales (las lee el script de sus archivos).
- `.timer`: `OnCalendar=Sun *-*-* 04:30:00`, `Persistent=true`, `RandomizedDelaySec=30m`, `[Install] WantedBy=timers.target`.
- README, dentro de `### Volcado de retiro …` (plan anterior), subsección `#### Prueba de descifrado y restauración
  (Xeon)`: qué comprueba (decisión 2), dónde quedan constancias, archivos que necesita en el Xeon
  (`~/.config/hefesto/retiro-r2-lectura.env`, `~/.config/hefesto/retiro-llavero.key`), cómo instalar las unidades
  (`systemctl --user link …`, `enable --now retiro-prueba.timer`) y que la carga real de los dumps en bases efímeras no
  está.

```bash
#!/usr/bin/env bats
# tests/retiro-prueba-unidades.bats
bats_require_minimum_version 1.5.0
load ayudante

U="$RAIZ/scripts/systemd"

@test "unidades: servicio oneshot por carga-segura con muestra 1, sin credenciales en la unidad; timer semanal persistente" {
  grep -qx 'Type=oneshot' "$U/retiro-prueba.service"
  grep -qx 'ExecStart=%h/bin/carga-segura bash %h/Dev/personal/infra-contabo/scripts/retiro-prueba.sh muestra 1' "$U/retiro-prueba.service"
  run ! grep -nE 'Environment=|SECRET|ACCESS_KEY|CARGA_MAX' "$U/retiro-prueba.service"
  grep -qx 'OnCalendar=Sun \*-\*-\* 04:30:00' "$U/retiro-prueba.timer"
  grep -qx 'Persistent=true' "$U/retiro-prueba.timer"
  grep -qx 'WantedBy=timers.target' "$U/retiro-prueba.timer"
  if command -v systemd-analyze > /dev/null; then
    run systemd-analyze verify --user "$U/retiro-prueba.timer"
    [[ "$output" != *'Unknown key'* && "$output" != *'Unknown section'* ]]
  fi
}

@test "README: prueba de descifrado y restauración en el Xeon" {
  for s in '#### Prueba de descifrado y restauración (Xeon)' 'retiro-prueba.sh muestra' 'retiro-r2-lectura.env' \
    'retiro-llavero.key' 'retiro-pruebas.jsonl' 'retiro-prueba.timer'; do
    grep -qF -- "$s" README.md || { echo "falta en README: $s"; return 1; }
  done
}
```

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-prueba 2 --rojo '~/bin/carga-segura tenant-volcado-prueba-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-unidades.bats'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-prueba 2 '~/bin/carga-segura tenant-volcado-prueba-t2 -- env PATH=/usr/bin:$PATH bats tests/retiro-prueba-unidades.bats'` → 0 (mismo comando literal que el rojo).
- Commit: `git commit --only -- scripts/systemd/retiro-prueba.service scripts/systemd/retiro-prueba.timer README.md tests/retiro-prueba-unidades.bats -m "retiro: timer semanal de la prueba de volcados en el Xeon y su documentación"`.

## Final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-prueba final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-prueba final 'universal-pattern-detector --with-semgrep .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh tenant-volcado-prueba final 'P=$(gh pr view --json number -q .number) && gh pr checks "$P" --watch --interval 300 && test "$(gh pr view "$P" --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks "$P" --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

- El tercero lo corre el arquitecto después de empujar la rama y abrir el PR; el constructor solo corre los dos escáneres.
- La suite bats completa (`retiro-prueba`, `retiro-prueba-unidades`, `acciones-retiro-volcado`, `acciones-retiro-verificar`, `retiro-llavero`), `make shellcheck` y `make secretos` del repo entero los corre el CI del PR (job Tests).

## Reglas para el constructor

Las de `tenant-volcado-retiro` («Reglas para el constructor»), con este slug. Además: no instalar ni activar las
unidades en el Xeon, no crear `~/.config/hefesto/*` ni tocar `~/Dev/reports/**` (los tests usan
`$BATS_TEST_TMPDIR`). Los tests de `tenant-volcado-retiro` no se editan; el único cambio a algo de ese plan es la rama
`copyto` del stub `retiro-rclone` descrita arriba.

## Límites del constructor

- **Motor de pruebas: bats** (`env PATH=/usr/bin:$PATH bats <archivo>`, envuelto en `~/bin/carga-segura` como en cada tarea) con los stubs de `tests/stubs/` y
  `tests/retiro-ayudante.bash`. Ningún otro motor.
- **(a) Prohibido** `docker inspect`, `docker exec`, `docker logs`, `docker ps` contra el daemon real, `nsenter` o leer
  `/proc/<pid>/{environ,cmdline}` de procesos ajenos, o inspeccionar de cualquier forma contenedores o procesos ajenos.
  Este plan no usa contenedores (el `docker` de los tests es `tests/stubs/retiro-docker`). Si alguno fuese
  imprescindible: solo efímero del carril, nombre propio (`tvp-<algo>`), claves por `--env-file` 0600 en
  `$BATS_TEST_TMPDIR`, puertos solo en `127.0.0.1`, y antes `bloqueo.md`.
- **(b) Prohibido** leer variables de entorno de otros procesos, `.env`, sops, `~/.config/hefesto/**` reales,
  `/etc/respaldos/**`, `/etc/hefesto/**`, tokens de `gh`/Cloudflare/R2 o llaves SSH. Solo valores falsos de los tests.
- **(c) Prohibido editar `verificacion.txt` a mano**; solo `verificar.sh tenant-volcado-prueba …` lo escribe.
- **Salida por bloqueo:** si algo exige romper una de estas reglas, parar y escribir
  `.superpowers/minimax/tenant-volcado-prueba/bloqueo.md` (tarea, comando, salida exacta, regla), commitearlo con
  `git add -f` + `git commit --only -- <ruta>` y seguir con lo independiente.

## Fuera de alcance

- Cargar los dumps en MariaDB/Postgres efímeros (exige contenedores; decisión de César).
- Instalar/activar el timer en el Xeon, crear el token R2 de solo lectura y la identidad del llavero (César).
- Probar volcados desde el nodo; cambiar el contrato del manifiesto (plan `tenant-volcado-retiro`).
- Push, PR o merge.

PLAN_LISTO
