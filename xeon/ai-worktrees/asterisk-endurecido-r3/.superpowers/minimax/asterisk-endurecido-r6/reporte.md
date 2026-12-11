# Reporte r6 — asterisk-endurecido-r6 (constructor)

## Tarea 1 — commit `aa4e1650`

`ci(asterisk): la prueba de humo busca registros CDR/CEL y no los directorios vacíos que deja make install; lista /var/log/asterisk y falla si no puede revisarlo`

Los bloques de t8/t9 y las nueve líneas de `humo.sh` se extrajeron con un script (python) de los bloques ```bash del
plan.md, sin reescribirlos a mano. `git diff --numstat 5be05296 HEAD`: `humo.sh` 9/3, `humo-tuberias.bats` 41/12.

### Rojo (tras pasos 1-2, antes del paso 4)

`verificar.sh … 1 --rojo …` → `### VERIFICAR fin tarea=1 rojo=1 exit=1` (t1-t7 verdes, t8 y t9 fallan).

TAP literal de `bats infra/asterisk/tests/humo-tuberias.bats` (salió 1, lo esperado):

```
1..9
ok 1 t1: humo.sh corre con pipefail (la razón de esta regla)
ok 2 t2: ni humo.sh ni humo-transcripcion.sh terminan una tubería en grep -q
ok 3 t3: cada línea cambiada queda exactamente con su grep final (opciones y patrón incluidos)
ok 4 t4: el endpoint 999-cesar solo se exige si existe local/pjsip_local.conf, y si no se dice que se omitió
ok 5 t5: misma lógica que en ebd0e471: mismas ramas ok/falla, mismos mensajes, mismo orden (salvo 999-cesar)
ok 6 t6: con pipefail, grep >/dev/null no sufre SIGPIPE y grep -q sí (la razón, medida)
ok 7 t7: humo.sh y humo-transcripcion.sh son bash válido y shellcheck no da errores
not ok 8 t8: CDR/CEL: los directorios vacíos de make install no son registros; cualquier archivo que coincida sí
# (in test file infra/asterisk/tests/humo-tuberias.bats, line 146)
#   `revisar; [ "$salida" = "$OK" ]' failed
not ok 9 t9: con docker caído la comprobación de CDR/CEL falla dos veces y nunca da ok
# (in test file infra/asterisk/tests/humo-tuberias.bats, line 174)
#   `[ "$output" = "FALLA no se pudo listar /var/log/asterisk' failed
```

t8 falla en la línea 146 (`revisar; [ "$salida" = "$OK" ]` tras el `mkdir` de los tres directorios vacíos); t9 en la
comparación de `$output` (la línea vieja imprime `ok` con docker caído).

### Verde (tras el paso 4 y el commit)

`verificar.sh … 1 '<comando del plan>'` → `### VERIFICAR fin tarea=1 rojo=0 exit=0`.
`humo-tuberias.bats` 9/9; `bats infra/asterisk/tests/` 202/202 dos veces (PATH normal y `PATH=/usr/bin:/bin`).

Skips (uno solo, admitido por el plan):

- `ok 10 c10: actionlint no encuentra nada # skip actionlint no está instalado en esta máquina` — solo en la corrida
  con `PATH=/usr/bin:/bin` (actionlint vive en `~/.local/bin`, fuera de ese PATH). En la corrida con PATH normal c10
  pasa sin skip.

Ningún test hizo skip por Docker (Docker accesible; solo renders `compose config` y el `docker run --rm` de
`webrtc.bats`, según «## Docker permitido»). Advertencias BW02 de bats (`run` con flags sin
`bats_require_minimum_version`) en `tls.bats`: preexistentes, fuera de alcance.

## Tarea final

- `test -z "$(git status --porcelain -- . ":!.superpowers")"` → `exit=0`.
- `red-team-fuzzer .` → `exit=0`. «Hallazgos: 0 ALTO, 0 MEDIO … sin hallazgos en las reglas estáticas».
- `universal-pattern-detector --with-semgrep .` → `exit=0`. «Hallazgos: 0 ALTO, 0 MEDIO, 4 BAJO», todos preexistentes y
  fuera de alcance (ninguno en `humo.sh` ni `humo-tuberias.bats`):
  - `infra/asterisk/scripts/llamada-wss-prueba.py:38`
  - `infra/asterisk/scripts/registro-wss-prueba.py:74`
  - `infra/asterisk/scripts/registro-wss-prueba.py:85`
  - `infra/asterisk/softphone/app.js:214` (método `conectar` de 71 líneas)

## Desvíos

Ninguno. Sin push. Sin `revisar` ni `sellar`. Pendiente para el arquitecto: push y la corrida real en GitHub (`ci-github.sh`).
