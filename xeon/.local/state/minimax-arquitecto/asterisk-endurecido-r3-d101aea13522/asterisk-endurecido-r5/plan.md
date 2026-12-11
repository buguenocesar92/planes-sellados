# Plan: asterisk-endurecido-r5 — la prueba de humo pasa en GitHub: sin SIGPIPE y sin exigir la configuración local

Worktree `/home/cesar/ai-worktrees/asterisk-endurecido-r3`, rama `ci/asterisk-endurecido-r2` (solo CI: nunca se
fusiona), base = HEAD al sellar (`ebd0e471`). **Zona sensible** (CI, infraestructura, telefonía). Sin build ni contenedores de Asterisk en local, sin push:
el push lo hace el arquitecto y la prueba real es el workflow `Imagen Asterisk endurecida (solo CI)` en GitHub.

## Datos de cliente: no

## Diagnóstico

Medido hoy (10-dic):

- El slug `asterisk-endurecido-r4` quedó APROBADO (Codex, 3-dic) y confirmado por Claude Opus (10-dic,
  `revision-3.md`). La rama se empujó el 10-dic y su primera corrida en GitHub (run `48607418511`, SHA `ebd0e471`)
  terminó en `failure`: todos los pasos en verde salvo «Prueba de humo», que cerró con `HUMO CON 2 FALLAS`:
  1. `FALLA falta sub-procesar-1511` — `infra/asterisk/tests/humo.sh:118`:
     `rx 'dialplan show s@sub-procesar-1511' | grep -q 'Dial' && ok … || falla …`.
     La subrutina SÍ está cargada: en la misma corrida pasan «sin horario el 1511 decide 101 (fallback)» y «horario
     guardia: el 1511 decide 102», que la recorren. Causa: `humo.sh:5` tiene `set -euo pipefail`; `grep -q` sale en
     cuanto encuentra `Dial` y cierra la tubería, `docker exec … asterisk -rx` recibe SIGPIPE (141) y, con `pipefail`,
     la tubería entera vale 141 aunque `grep` haya encontrado el texto. Depende de cuánto alcanza a escribir el
     productor antes de que `grep` cierre: en el laboratorio pasaba, en el runner no.
  2. `FALLA falta el endpoint 999-cesar` — `humo.sh:224`. Ese endpoint vive en `infra/asterisk/local/pjsip_local.conf`,
     que está fuera del repo (`.gitignore:165` ignora `/infra/asterisk/local/*`; en el repo solo está
     `local/pjsip_local.conf.example`, que la plantilla incluye con `#tryinclude`, `local.bats` l1/l1b). En el runner
     ese archivo no existe, así que el endpoint no puede existir.
- El mismo patrón `<productor> | grep -q…` aparece en 16 líneas de `humo.sh`
  (`grep -nE '\|\s*grep\s+-[a-zA-Z]*q' infra/asterisk/tests/humo.sh`): 118, 119, 122, 123, 127, 132, 137, 141, 147,
  153, 157, 169, 179, 223, 224, 274. En las comprobaciones **negadas** (119, 122, 137, 141, 157, 169, 179: «si aparece X,
  falla») el SIGPIPE es peor que un falso rojo: con `pipefail` la tubería sale 141 aunque `grep` haya encontrado X, y el
  `|| ok` da por buena una comprobación de seguridad que debía fallar (p. ej. `acl-gtd permite la red Tailscale`).
- Lo mismo en `infra/asterisk/tests/humo-transcripcion.sh:138` (se carga con `source` desde `humo.sh:283`, solo con
  `TRANSCRIBIR_LAB=1`, nunca en CI): `if "${COMPOSE[@]}" logs … | grep -qiE 'ambulancia|herido|arturo prat'; then falla`
  es una comprobación negada de privacidad (la transcripción no puede quedar en los logs) con el mismo falso verde.
- **La corrección elegida** es la de menor superficie: en cada una de esas 17 líneas, `grep -q…` pasa a `grep …
  >/dev/null`. Con la salida a `/dev/null`, GNU grep deja de buscar en la primera coincidencia pero sigue vaciando el
  resto de stdin, así que no cierra la tubería antes de tiempo: el productor termina normal. La tubería vale 0 solo si el productor terminó bien
  y `grep` encontró; con `pipefail`, si el productor falla (p. ej. `rx` con `docker exec` caído) la tubería no vale 0
  aunque `grep` haya encontrado. En las afirmativas eso da `falla` (correcto); en las negadas da `ok`: ese riesgo
  residual queda declarado en «Fuera de alcance». `grep -m1` NO vacía stdin y no es seguro en una tubería con `pipefail`; sus dos
  usos (`humo.sh:191` y `:263`) van dentro de `$(… || true)` y no deciden un `ok`/`falla`, así que quedan como están.
  t6 es el candado de esta conducta en el propio runner. No se agregan capturas en variables,
  así que no aparece ningún `x="$(… | grep …)"` que con `set -e` mate el script cuando `grep` no encuentra nada (el
  caso bueno de las negadas). Las tuberías siguen dentro de listas `&&`/`||` o de un `if`, donde `set -e` no actúa.
  Medido: con `set -uo pipefail`, `seq 500000 | sed 's/.*/Dial/' | grep -q Dial` sale 141; `… | grep Dial >/dev/null`
  sale 0. Aplicado a una copia de `humo.sh`: `bash -n` y `shellcheck -S error` en 0, y la secuencia
  `grep -oE '(&&|\|\|) (ok|falla) "[^"]*"'` idéntica a la de `ebd0e471` (misma lógica, mismos mensajes).
- El workflow `.github/workflows/asterisk-imagen.yml` está bien y **no se toca**: `ci-imagen.bats` y
  `ci-imagen-mutaciones.bats` lo comparan byte a byte por bloques; solo cambia `humo.sh`.
- Suite local hoy: `bats infra/asterisk/tests/` en verde (r4: 120 `ok`), con renders `docker compose config` y sin contenedores de Asterisk (las pruebas de `humo.sh` en
  `infra.bats` usan un `docker` falso que solo deja pasar `compose config`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es corregir cómo se capturan salidas en un script de prueba; un
  patrón solo agregaría indirección.

## Docker permitido

Solo lo que ya usa la suite `bats infra/asterisk/tests/`, igual que en r4: renders `docker compose … config` (no crean
nada; `infra.bats` i4b, i8, a5c, g2*, `dialplan.bats:279-282`) y el contenedor efímero `docker run --rm` de
`webrtc.bats:145` (alpine fijado por digest). Nada de `docker build`, `docker compose up`, `docker run` de la imagen de
Asterisk ni de recursos ajenos. Si Docker no está accesible, las pruebas que lo necesitan hacen `skip` con su motivo:
eso cuenta como verde en local y se anota en el reporte (la corrida de GitHub las ejecuta).

## Reglas para el constructor

- Solo se tocan `infra/asterisk/tests/humo.sh` y `infra/asterisk/tests/humo-transcripcion.sh` (modificar) e
  `infra/asterisk/tests/humo-tuberias.bats` (crear). Nada más: ni el workflow, ni otros tests, ni plantillas.
- TDD: primero el test nuevo en rojo con `verificar.sh asterisk-endurecido-r5 1 --rojo '<comando>'`, después el
  cambio, después el verde. Registra SIEMPRE con
  `env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-endurecido-r5 <N|final> [--rojo] '<comando>'`.
  Nunca edites ni trunques `verificacion.txt`. Si `verificar.sh` sale 65 o 75, escribe `bloqueo.md` y para.
- Docker solo como dice «## Docker permitido». Sin `carga-segura`, sin `CARGA_MAX*`. La prueba de humo real la corre GitHub.
- Commit por tarea con `git -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 commit --only -- <rutas>` y el mensaje
  indicado, con los hooks del repo activos (nunca `--no-verify` ni `core.hooksPath=/dev/null`, nunca `*_OMITIR`), sin
  atribución a una IA. Sin push.
- Nada que ubique al servidor: ninguna IP de tailnet real, nombre de host real ni ruta de un directorio personal
  (`publicacion.bats` lo vigila).
- Si `shellcheck` no está instalado, escribe `bloqueo.md` y para (t7 no puede quedar en `skip` en local: en GitHub corre).
- Copia a `reporte.md` la salida TAP del rojo de la Tarea 1: tienen que fallar exactamente t2, t3, t4 y t8. Si falla otro, para
  y escribe `bloqueo.md`.
- No corras `claude-arquitecto.sh`. No edites este plan. Si un test es contradictorio con lo que ves, para y escribe
  `bloqueo.md` con el comando, la salida y el motivo.

## Tarea 1 — Ninguna comprobación de la prueba de humo depende de una tubería que termina en `grep -q`

**Pasos**

1. Crear `infra/asterisk/tests/humo-tuberias.bats` exactamente con este contenido:

```bash
#!/usr/bin/env bats
# humo-tuberias.bats: humo.sh corre con `set -euo pipefail`. Una comprobación escrita como
# `<productor> | grep -q X` vale 141 cuando grep encuentra X y cierra la tubería antes de que el
# productor termine (SIGPIPE): en las afirmativas es un falso rojo y en las negadas («si aparece X,
# falla») un falso verde. La regla: `grep … >/dev/null`, que lee todo y no cierra antes de tiempo.

setup() {
  HUMO="$BATS_TEST_DIRNAME/humo.sh"
  TRANSCRIPCION="$BATS_TEST_DIRNAME/humo-transcripcion.sh"
}

@test "t1: humo.sh corre con pipefail (la razón de esta regla)" {
  run grep -c '^set -euo pipefail$' "$HUMO"
  [ "$status" -eq 0 ]
  [ "$output" -eq 1 ]
}

@test "t2: ni humo.sh ni humo-transcripcion.sh terminan una tubería en grep -q" {
  run grep -nE '\|[[:space:]]*grep([[:space:]]+-[a-zA-Z]+)*[[:space:]]+-[a-zA-Z]*q|\|[[:space:]]*grep[[:space:]].*--(quiet|silent)' "$HUMO" "$TRANSCRIPCION"
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}

@test "t3: cada línea cambiada queda exactamente con su grep final (opciones y patrón incluidos)" {
  grep -qxF -- 'rx '"'"'dialplan show s@sub-procesar-1511'"'"' | grep '"'"'Dial'"'"' >/dev/null && ok "dialplan sub-procesar-1511" || falla "falta sub-procesar-1511"' "$HUMO"
  grep -qxF -- 'rx '"'"'dialplan show from-lab'"'"' | grep -E '"'"'_(00|\+|X\.)'"'"' >/dev/null && falla "from-lab con comodines de salida" || ok "from-lab sin comodines"' "$HUMO"
  grep -qxF -- 'docker logs "$CONTENEDOR" 2>&1 | grep -iE '"'"'(WARNING|ERROR).*acl'"'"' | grep . >/dev/null && falla "el arranque avisa de un problema con acl" || ok "sin avisos de acl en el arranque"' "$HUMO"
  grep -qxF -- 'rx '"'"'pjsip show endpoint gtd-trunk'"'"' | grep -iE '"'"'acl *: *acl-gtd'"'"' >/dev/null && ok "gtd-trunk muestra el ACL aplicado" || falla "gtd-trunk no muestra acl-gtd"' "$HUMO"
  grep -qxF -- 'if [[ -z "$(grep -E '"'"'^\s*Identify:'"'"' <<< "$ident")" ]] || ! grep -E '"'"'^\s*Identify:'"'"' <<< "$ident" | grep -vE "gtd-trunk" >/dev/null; then' "$HUMO"
  grep -qxF -- '    grep -E '"'"'^\s*Match:'"'"' <<< "$ident" | grep -vF "$esperado/32" >/dev/null && falla "identifies con IP distinta al SBC" || ok "identifies solo con la IP del SBC"' "$HUMO"
  grep -qxF -- 'rx '"'"'acl show acl-gtd'"'"' 2>/dev/null | grep '"'"'100.64.0.0'"'"' >/dev/null && falla "acl-gtd permite la red Tailscale" || ok "acl-gtd sin la red Tailscale"' "$HUMO"
  grep -qxF -- 'rx '"'"'dialplan show'"'"' | grep -E "^ *'"'"'?_" | grep -vE "^ *'"'"'_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX'"'"'" | grep . >/dev/null && falla "el dialplan en ejecución tiene extensiones con patrón" || ok "dialplan completo sin patrones _ (salvo el del UUID de transcripción)"' "$HUMO"
  grep -qxF -- 'log_desde "$inicio" | grep '"'"'destino=101'"'"' >/dev/null && ok "sin horario el 1511 decide 101 (fallback)" || falla "sin horario no decidió 101"' "$HUMO"
  grep -qxF -- 'log_desde "$inicio" | grep '"'"'llamada=.* destino=102'"'"' >/dev/null && ok "horario guardia: el 1511 decide 102" || falla "con horario guardia no decidió 102"' "$HUMO"
  grep -qxF -- 'docker exec "$CONTENEDOR" sh -c '"'"'ls /var/log/asterisk/Master.csv /var/log/asterisk/master.db /var/log/asterisk/*.db /var/log/asterisk/cdr-* /var/log/asterisk/cel-* 2>/dev/null || true'"'"' | grep . >/dev/null \' "$HUMO"
  grep -qxF -- 'if grep -vE '"'"'^(100\.64\.0\.10|127\.0\.0\.1):'"'"' <<< "$publicados" | grep . >/dev/null; then' "$HUMO"
  grep -qxF -- 'if grep -vE '"'"'^(100\.64\.0\.10|127\.0\.0\.1):'"'"' <<< "$wss_publicados" | grep . >/dev/null; then' "$HUMO"
  grep -qxF -- 'rx '"'"'pjsip show transports'"'"' | grep -i '"'"'wss'"'"' >/dev/null && ok "transporte wss listado" || falla "pjsip show transports no lista wss"' "$HUMO"
  grep -qxF -- 'log_desde "$inicio" | grep '"'"'no entregado'"'"' >/dev/null && ok "el hook falló en silencio (una línea de aviso)" || falla "no quedó el aviso del hook"' "$HUMO"
  grep -qxF -- 'if "${COMPOSE[@]}" logs --no-log-prefix puente receptor 2>/dev/null | grep -iE '"'"'ambulancia|herido|arturo prat'"'"' >/dev/null; then' "$TRANSCRIPCION"
}

@test "t4: el endpoint 999-cesar solo se exige si existe local/pjsip_local.conf, y si no se dice que se omitió" {
  esperado='if [[ -f "$DIR/local/pjsip_local.conf" ]]; then
  rx '"'"'pjsip show endpoint 999-cesar'"'"' | grep '"'"'Endpoint: *999-cesar'"'"' >/dev/null && ok "endpoint 999-cesar existe" || falla "falta el endpoint 999-cesar"
else
  printf '"'"'omitido %s\n'"'"' "endpoint 999-cesar: sin local/pjsip_local.conf (CI)"
fi'
  bloque="$(awk '/^if \[\[ -f "\$DIR\/local\/pjsip_local.conf" \]\]; then$/{en=1} en{print} en && /^fi$/{exit}' "$HUMO")"
  [ "$bloque" = "$esperado" ]
  run grep -c 'pjsip show endpoint 999-cesar' "$HUMO"
  [ "$output" -eq 1 ]
}

@test "t5: misma lógica que en ebd0e471: mismas ramas ok/falla, mismos mensajes, mismo orden (salvo 999-cesar)" {
  # Secuencia generada el 10-dic desde ebd0e471 (sin git: el runner clona con profundidad 1).
  esperado="$(cat <<'SECUENCIA'
&& ok "contenedor levantado"
&& ok "asterisk arrancó"
&& ok "endpoint $e"
|| falla "falta el endpoint $e"
&& ok "dialplan sub-procesar-1511"
|| falla "falta sub-procesar-1511"
&& falla "from-lab con comodines de salida"
|| ok "from-lab sin comodines"
&& falla "el arranque avisa de un problema con acl"
|| ok "sin avisos de acl en el arranque"
&& ok "gtd-trunk muestra el ACL aplicado"
|| falla "gtd-trunk no muestra acl-gtd"
&& falla "laboratorio: el troncal identifica una IP"
|| ok "laboratorio: pjsip show identifies sin ninguna IP"
&& falla "identifies con IP distinta al SBC"
|| ok "identifies solo con la IP del SBC"
&& falla "acl-gtd permite la red Tailscale"
|| ok "acl-gtd sin la red Tailscale"
&& falla "el dialplan en ejecución tiene extensiones con patrón"
|| ok "dialplan completo sin patrones _ (salvo el del UUID de transcripción)"
&& ok "sin horario el 1511 decide 101 (fallback)"
|| falla "sin horario no decidió 101"
&& ok "horario guardia: el 1511 decide 102"
|| falla "con horario guardia no decidió 102"
&& falla "hay archivos CDR/CEL en /var/log/asterisk"
|| ok "sin Master.csv, master.db ni cdr-*/cel-* tras las llamadas"
&& falla "hay módulos CDR/CEL corriendo: $(grep -E '^(cdr|cel)_.*Running' <<< "
|| ok "ningún módulo cdr_/cel_ corriendo"
&& ok "sin backends CDR registrados"
|| falla "cdr show status lista backends: $(grep -A10 'Registered Backends' <<< "
|| falla "el contenedor no publica SIP/RTP"
|| falla "8089/tcp no está publicado"
&& ok "el softphone responde 200 por HTTPS con el certificado verificado"
|| falla "el softphone respondió $codigo_web"
&& ok "endpoint WebRTC del 101 con webrtc activo"
|| falla "falta el endpoint WebRTC del 101 o no tiene webrtc"
&& ok "transporte wss listado"
|| falla "pjsip show transports no lista wss"
&& ok "REGISTER del 101 SIP: 401 → 200"
|| falla "REGISTER del 101 SIP no dio 401 → 200"
&& ok "la marcación llegó al final en ${duracion}s con Laravel inalcanzable (< 2 s)"
|| falla "la marcación tardó ${duracion}s (>= 2 s): el hook bloquea"
&& ok "el hook falló en silencio (una línea de aviso)"
|| falla "no quedó el aviso del hook"
SECUENCIA
)"
  ahora="$(grep -oE '(&&|\|\|) (ok|falla) "[^"]*"' "$HUMO" | grep -v '999-cesar')"
  [ -n "$esperado" ]
  [ "$ahora" = "$esperado" ]
}

@test "t6: con pipefail, grep >/dev/null no sufre SIGPIPE y grep -q sí (la razón, medida)" {
  # 141 con SIGPIPE por defecto; 4 (EPIPE de sed) si el proceso padre lo hereda ignorado.
  run bash -c 'set -uo pipefail; seq 500000 | sed "s/.*/Dial/" | grep -q Dial'
  [ "$status" -ne 0 ]
  run bash -c 'set -uo pipefail; seq 500000 | sed "s/.*/Dial/" | grep Dial >/dev/null'
  [ "$status" -eq 0 ]
  run bash -c 'set -uo pipefail; seq 500000 | sed "s/.*/nada/" | grep Dial >/dev/null'
  [ "$status" -eq 1 ]
}

@test "t7: humo.sh y humo-transcripcion.sh son bash válido y shellcheck no da errores" {
  run bash -n "$HUMO"
  [ "$status" -eq 0 ]
  run bash -n "$TRANSCRIPCION"
  [ "$status" -eq 0 ]
  command -v shellcheck >/dev/null 2>&1 || skip "sin shellcheck en este entorno"
  run shellcheck -S error "$HUMO" "$TRANSCRIPCION"
  [ "$status" -eq 0 ]
}

@test "t8: la comprobación de CDR/CEL falla si existe uno solo de los archivos (ls sale 2 por los que faltan)" {
  linea="$(grep -n "^docker exec \"\$CONTENEDOR\" sh -c 'ls /var/log/asterisk/Master.csv" "$HUMO" | cut -d: -f1)"
  [ -n "$linea" ]
  bloque="$(sed -n "${linea},$((linea + 1))p" "$HUMO")"
  d="$BATS_TEST_TMPDIR/asterisk-log"
  mkdir -p "$d"
  comprobar='set -euo pipefail
D="$1"
CONTENEDOR=prueba
ok()    { printf "ok %s\n" "$*"; }
falla() { printf "FALLA %s\n" "$*"; }
docker() { local s="$5"; sh -c "${s//\/var\/log\/asterisk/$D}"; }
eval "$2"'
  run bash -c "$comprobar" _ "$d" "$bloque"
  [ "$status" -eq 0 ]
  [ "$output" = "ok sin Master.csv, master.db ni cdr-*/cel-* tras las llamadas" ]
  : > "$d/Master.csv"
  run bash -c "$comprobar" _ "$d" "$bloque"
  [ "$status" -eq 0 ]
  [ "$output" = "FALLA hay archivos CDR/CEL en /var/log/asterisk" ]
}
```

2. Correr el rojo (abajo). Hoy fallan t2, t3, t4 y t8; t1, t5, t6 y t7 pasan (regresión). Medido sobre una copia: con
   los pasos 3-4 aplicados pasan los ocho (t8 medido por el arquitecto el 10-dic: rojo sobre `ebd0e471` en la
   aserción `FALLA hay archivos CDR/CEL…`, verde con la línea 157 corregida). El rojo exige que la suite falle.
3. Modificar `infra/asterisk/tests/humo.sh` **solo** en estas líneas, quedando exactamente así (`<` hoy, `>` después;
   es el `diff` medido sobre una copia con el cambio aplicado; la línea 224 se convierte en el bloque de 5 líneas
   de `223,224c223,228`: la 223 cambia su `grep` y la 224 pasa a ser el `if … fi`):

```diff
118,119c118,119
< rx 'dialplan show s@sub-procesar-1511' | grep -q 'Dial' && ok "dialplan sub-procesar-1511" || falla "falta sub-procesar-1511"
< rx 'dialplan show from-lab' | grep -qE '_(00|\+|X\.)' && falla "from-lab con comodines de salida" || ok "from-lab sin comodines"
---
> rx 'dialplan show s@sub-procesar-1511' | grep 'Dial' >/dev/null && ok "dialplan sub-procesar-1511" || falla "falta sub-procesar-1511"
> rx 'dialplan show from-lab' | grep -E '_(00|\+|X\.)' >/dev/null && falla "from-lab con comodines de salida" || ok "from-lab sin comodines"
122,123c122,123
< docker logs "$CONTENEDOR" 2>&1 | grep -iE '(WARNING|ERROR).*acl' | grep -q . && falla "el arranque avisa de un problema con acl" || ok "sin avisos de acl en el arranque"
< rx 'pjsip show endpoint gtd-trunk' | grep -qiE 'acl *: *acl-gtd' && ok "gtd-trunk muestra el ACL aplicado" || falla "gtd-trunk no muestra acl-gtd"
---
> docker logs "$CONTENEDOR" 2>&1 | grep -iE '(WARNING|ERROR).*acl' | grep . >/dev/null && falla "el arranque avisa de un problema con acl" || ok "sin avisos de acl en el arranque"
> rx 'pjsip show endpoint gtd-trunk' | grep -iE 'acl *: *acl-gtd' >/dev/null && ok "gtd-trunk muestra el ACL aplicado" || falla "gtd-trunk no muestra acl-gtd"
127c127
< if [[ -z "$(grep -E '^\s*Identify:' <<< "$ident")" ]] || ! grep -E '^\s*Identify:' <<< "$ident" | grep -qvE "gtd-trunk"; then
---
> if [[ -z "$(grep -E '^\s*Identify:' <<< "$ident")" ]] || ! grep -E '^\s*Identify:' <<< "$ident" | grep -vE "gtd-trunk" >/dev/null; then
132c132
<     grep -E '^\s*Match:' <<< "$ident" | grep -qvF "$esperado/32" && falla "identifies con IP distinta al SBC" || ok "identifies solo con la IP del SBC"
---
>     grep -E '^\s*Match:' <<< "$ident" | grep -vF "$esperado/32" >/dev/null && falla "identifies con IP distinta al SBC" || ok "identifies solo con la IP del SBC"
137c137
< rx 'acl show acl-gtd' 2>/dev/null | grep -q '100.64.0.0' && falla "acl-gtd permite la red Tailscale" || ok "acl-gtd sin la red Tailscale"
---
> rx 'acl show acl-gtd' 2>/dev/null | grep '100.64.0.0' >/dev/null && falla "acl-gtd permite la red Tailscale" || ok "acl-gtd sin la red Tailscale"
141c141
< rx 'dialplan show' | grep -E "^ *'?_" | grep -vE "^ *'_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX'" | grep -q . && falla "el dialplan en ejecución tiene extensiones con patrón" || ok "dialplan completo sin patrones _ (salvo el del UUID de transcripción)"
---
> rx 'dialplan show' | grep -E "^ *'?_" | grep -vE "^ *'_XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX'" | grep . >/dev/null && falla "el dialplan en ejecución tiene extensiones con patrón" || ok "dialplan completo sin patrones _ (salvo el del UUID de transcripción)"
147c147
< log_desde "$inicio" | grep -q 'destino=101' && ok "sin horario el 1511 decide 101 (fallback)" || falla "sin horario no decidió 101"
---
> log_desde "$inicio" | grep 'destino=101' >/dev/null && ok "sin horario el 1511 decide 101 (fallback)" || falla "sin horario no decidió 101"
153c153
< log_desde "$inicio" | grep -q 'llamada=.* destino=102' && ok "horario guardia: el 1511 decide 102" || falla "con horario guardia no decidió 102"
---
> log_desde "$inicio" | grep 'llamada=.* destino=102' >/dev/null && ok "horario guardia: el 1511 decide 102" || falla "con horario guardia no decidió 102"
157c157
< docker exec "$CONTENEDOR" sh -c 'ls /var/log/asterisk/Master.csv /var/log/asterisk/master.db /var/log/asterisk/*.db /var/log/asterisk/cdr-* /var/log/asterisk/cel-* 2>/dev/null' | grep -q . \
---
> docker exec "$CONTENEDOR" sh -c 'ls /var/log/asterisk/Master.csv /var/log/asterisk/master.db /var/log/asterisk/*.db /var/log/asterisk/cdr-* /var/log/asterisk/cel-* 2>/dev/null || true' | grep . >/dev/null \
169c169
< if grep -vE '^(100\.64\.0\.10|127\.0\.0\.1):' <<< "$publicados" | grep -q .; then
---
> if grep -vE '^(100\.64\.0\.10|127\.0\.0\.1):' <<< "$publicados" | grep . >/dev/null; then
179c179
< if grep -vE '^(100\.64\.0\.10|127\.0\.0\.1):' <<< "$wss_publicados" | grep -q .; then
---
> if grep -vE '^(100\.64\.0\.10|127\.0\.0\.1):' <<< "$wss_publicados" | grep . >/dev/null; then
223,224c223,228
< rx 'pjsip show transports' | grep -qi 'wss' && ok "transporte wss listado" || falla "pjsip show transports no lista wss"
< rx 'pjsip show endpoint 999-cesar' | grep -q 'Endpoint: *999-cesar' && ok "endpoint 999-cesar existe" || falla "falta el endpoint 999-cesar"
---
> rx 'pjsip show transports' | grep -i 'wss' >/dev/null && ok "transporte wss listado" || falla "pjsip show transports no lista wss"
> if [[ -f "$DIR/local/pjsip_local.conf" ]]; then
>   rx 'pjsip show endpoint 999-cesar' | grep 'Endpoint: *999-cesar' >/dev/null && ok "endpoint 999-cesar existe" || falla "falta el endpoint 999-cesar"
> else
>   printf 'omitido %s\n' "endpoint 999-cesar: sin local/pjsip_local.conf (CI)"
> fi
274c278
< log_desde "$inicio" | grep -q 'no entregado' && ok "el hook falló en silencio (una línea de aviso)" || falla "no quedó el aviso del hook"
---
> log_desde "$inicio" | grep 'no entregado' >/dev/null && ok "el hook falló en silencio (una línea de aviso)" || falla "no quedó el aviso del hook"
```

4. Modificar `infra/asterisk/tests/humo-transcripcion.sh:138`: `| grep -qiE 'ambulancia|herido|arturo prat'; then`
   pasa a `| grep -iE 'ambulancia|herido|arturo prat' >/dev/null; then`. Nada más en ese archivo.
5. Nada más cambia: ni `rx()`, ni el orden, ni los mensajes, ni la guarda de Compose que prueba `infra.bats` g2*.

**Tests de aceptación**

- t1-t8 de `humo-tuberias.bats` en verde (t2, t3, t4 y t8 son rojos hoy; t8: la comprobación de CDR/CEL de
  `humo.sh:157` hoy da `ok` aunque exista `Master.csv`, porque `ls` sale 2 por los archivos que faltan y `pipefail`
  hace fallar la tubería; crítica ronda 5, objeción 1; t3 exige la forma final exacta de las 15
  líneas de `humo.sh` que cambian de una línea a una línea y la de `humo-transcripcion.sh:138`; t1, t5, t6 y t7 son
  regresión).
- `humo-tuberias.bats` también en verde desde un clon de profundidad 1 de la rama (como el `actions/checkout` del
  runner, sin historial): por eso t5 no llama a git.
- Toda la suite `bats infra/asterisk/tests/` en verde, también con `PATH=/usr/bin:/bin` (sin `actionlint`, como el
  runner): `infra.bats` i6 y g2*, `publicacion.bats`, `ci-imagen.bats`, `ci-imagen-mutaciones.bats`.
- `git diff --name-only ebd0e471 HEAD` lista solo los tres archivos de esta tarea.
- Solo cambian las líneas declaradas (crítica ronda 2, objeción 1): `git diff --numstat ebd0e471 HEAD` da `20	16` para
  `humo.sh` (16 líneas `<` y 20 `>` del diff del paso 3, contadas por el arquitecto) y `1	1` para
  `humo-transcripcion.sh`. Está en el comando verde.
- t2 detecta también `-q` en un grupo de opciones posterior (`grep -E -q`, `grep -i -q`; crítica ronda 2, objeción 2).
  Medido por el arquitecto sobre `ebd0e471`: el patrón nuevo encuentra las mismas 16+1 líneas que el viejo y ninguna de
  las 20 líneas `>` del diff.
- **No depende del constructor:** la Tarea 1 no se da por cerrada sin la corrida del workflow en GitHub sobre el HEAD
  empujado en verde (`ci-github.sh` en `exit=0`, ver Tarea final): la prueba de humo real solo corre allí.

**Verificación**

Rojo (después del paso 1, antes del paso 3):

(Crítica ronda 3, objeción 1: el comando sale distinto de 0 **solo** con el rojo exacto: t1, t5, t6 y t7 pasan y t2, t8,
t3 y t4 fallan cada una. Si falla otra o pasa una de las tres, sale 0 y `--rojo` lo rechaza; entonces parar y
reportar.) Después del rojo (crítica ronda 4, objeción 2): correr `env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bats infra/asterisk/tests/humo-tuberias.bats`
(sin `verificar.sh`; su salida distinta de 0 es la esperada) y pegar su salida TAP literal en `reporte.md`. En ella
`not ok` aparece solo en t2, t3, t4 y t8; si no, `bloqueo.md` y parar.

```bash
env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-endurecido-r5 1 --rojo 'F=infra/asterisk/tests/humo-tuberias.bats; bats --filter "^t[1567]:" "$F" || exit 0; for t in t2 t3 t4 t8; do bats --filter "^$t:" "$F" >/dev/null && exit 0; done; exit 1'
```

Verde (después de los pasos 3-4 y del commit de abajo):

```bash
env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-endurecido-r5 1 'command -v shellcheck >/dev/null && shellcheck -S error infra/asterisk/tests/humo.sh infra/asterisk/tests/humo-transcripcion.sh && bats infra/asterisk/tests/humo-tuberias.bats && bats infra/asterisk/tests/ && PATH=/usr/bin:/bin bats infra/asterisk/tests/ && d="$(mktemp -d)" && git clone -q --depth 1 --branch ci/asterisk-endurecido-r2 "file://$PWD" "$d/r" && bats "$d/r/infra/asterisk/tests/humo-tuberias.bats"; rc=$?; rm -rf "$d"; test "$rc" -eq 0 && test -n "$(git diff --name-only ebd0e471 HEAD)" && test -z "$(git diff --name-only ebd0e471 HEAD | grep -vxE "infra/asterisk/tests/(humo\.sh|humo-transcripcion\.sh|humo-tuberias\.bats)")" && test "$(git diff --numstat ebd0e471 HEAD -- infra/asterisk/tests/humo.sh | cut -f1,2)" = "$(printf "20\t16")" && test "$(git diff --numstat ebd0e471 HEAD -- infra/asterisk/tests/humo-transcripcion.sh | cut -f1,2)" = "$(printf "1\t1")"'
```

Salida esperada: `exit=0`.

**Commit** (primero `git -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 add -- infra/asterisk/tests/humo-tuberias.bats`:
el archivo es nuevo y `commit --only` rechaza una ruta sin versionar; crítica ronda 4, objeción 1): `git -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 commit --only -m "ci(asterisk): la prueba de humo no usa grep -q al final de una tubería (SIGPIPE con pipefail) y exige 999-cesar solo con la configuración local" -- infra/asterisk/tests/humo.sh infra/asterisk/tests/humo-transcripcion.sh infra/asterisk/tests/humo-tuberias.bats`

## Tarea final — Escáneres, estado limpio y reporte

**Pasos**

1. Comprobar que no queda nada sin commitear fuera de `.superpowers/`.
2. Correr los dos escáneres.
3. Escribir `.superpowers/minimax/asterisk-endurecido-r5/reporte.md` (commit, salidas, cualquier desvío). No se
   commitea.

**Verificación**

```bash
env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-endurecido-r5 final 'test -z "$(git status --porcelain -- . ":!.superpowers")"'
env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-endurecido-r5 final 'red-team-fuzzer .'
env -C /home/cesar/ai-worktrees/asterisk-endurecido-r3 bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh asterisk-endurecido-r5 final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: `exit=0` en los tres. Si un escáner sale distinto de 0, comprobar si algún hallazgo cae en
`humo.sh`, `humo-transcripcion.sh` o `humo-tuberias.bats`. Si cae ahí: `bloqueo.md` con la salida literal y parar. Si no:
copiar la salida literal en `reporte.md` como preexistente, fuera de alcance (crítica ronda 2, objeción 4).

**Después del constructor (lo hace el arquitecto):** push de la rama y
`verificar.sh asterisk-endurecido-r5 final 'bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/seguridad-graneros --sha <HEAD empujado>'`.
Se lanza en primer plano con plazo de al menos 2 h (el workflow compila Asterisk, `timeout-minutes: 120`;
`ci-github.sh:15` espera hasta 5400 s), o desacoplada con `setsid nohup … &` y esperando por su PID: nunca con un
límite de 10 min que deje un bloque «inicio» sin «fin». Si se corta, el bloque huérfano se anota en la revisión antes de
volver a ejecutarlo (crítica ronda 2, objeción 3). La Tarea 1 no se da por cerrada sin esa corrida en `exit=0` (la prueba de humo real solo corre en GitHub). Si
`ci-github.sh` sale distinto de 0, el arquitecto copia el paso y las líneas `FALLA …` en `bloqueo.md` y abre
`asterisk-endurecido-r6`; no se corrige dentro de r5. Con `exit=0`, el arquitecto confirma además en el log del paso
«Prueba de humo» las líneas `omitido endpoint 999-cesar: sin local/pjsip_local.conf (CI)`,
`ok   sin Master.csv, master.db ni cdr-*/cel-* tras las llamadas` y `HUMO OK`, y las pega en la revisión. La validez
de la línea de CDR/CEL depende de t8 (la comprobación ya no da verde con un productor que sale 2), no solo del verde
del workflow (crítica ronda 5, objeción 2).

## Fuera de alcance

- Comprobaciones negadas con `pipefail` cuyo productor falla (`humo.sh:119, 122, 137, 141`; la 157 se corrige en
  esta tarea con `|| true` dentro del `sh -c` y la prueba t8,
  `humo-transcripcion.sh:138`): hoy un productor caído da `ok`. Queda para r6 (p. ej. entrada por sustitución de
  proceso); r5 solo elimina el SIGPIPE.

- El workflow `.github/workflows/asterisk-imagen.yml`, las plantillas, el Dockerfile y los demás tests.
- Correr la prueba de humo en local o en el laboratorio (prohibido cargar ese servidor, 2-dic).
- Fusionar esta rama: es solo de CI.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus (1 previa, 2-5 en esta tanda). La ronda 5 dejó dos objeciones, ambas corregidas aquí sin
otra ronda (`ARQ_CRITICA_PLAN=0`):

1. `humo.sh:157` (sin CDR/CEL, Ley 21.719) daba verde siempre: `ls` sale 2 por los archivos que faltan y `pipefail`
   tumba la tubería. Era mayor; quedó **resuelta** en el plan: `|| true` dentro del `sh -c`, línea literal en el diff y
   en t3, y prueba nueva t8 con un `docker` falso que ejecuta el `sh -c` sobre un directorio temporal. El arquitecto
   midió t8 el 10-dic: rojo sobre `ebd0e471` (con `Master.csv` presente la línea imprime `ok`), verde con la línea
   corregida, y verde en el caso sin archivos. El `numstat` sigue en `20 16`.
2. El cierre en GitHub exige además la línea `ok   sin Master.csv…` del log y declara que su validez depende de t8.
   Menor.

Ninguna queda abierta. Zona sensible (municipal, privacidad): la aprobación del revisor queda provisional hasta la
confirmación de otra casa.

PLAN_LISTO
