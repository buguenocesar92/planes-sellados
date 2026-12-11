# Reporte asterisk-endurecido-r5 (constructor Sonnet, 10-dic)

## Tarea 1 — commit `5be05296`

- Creado `infra/asterisk/tests/humo-tuberias.bats` extrayendo el bloque literal del plan (149 líneas, modo 644 como los demás .bats).
- Diff del paso 3 extraído literal del plan y aplicado con `patch` (sin offsets ni rechazos). `humo-transcripcion.sh:138` cambiado con `sed` sobre esa línea.
- Commit: 3 archivos, +170 −17 (`humo.sh` 20/16, `humo-transcripcion.sh` 1/1, bats nuevo 149). Sin push.

### Rojo (verificar.sh tarea=1 --rojo → exit=1 del comando, aceptado)

Salida TAP de `bats infra/asterisk/tests/humo-tuberias.bats` antes del cambio (salió 1). `not ok` solo en t2, t3, t4 y t8:

```
1..8
ok 1 t1: humo.sh corre con pipefail (la razón de esta regla)
not ok 2 t2: ni humo.sh ni humo-transcripcion.sh terminan una tubería en grep -q
# (in test file infra/asterisk/tests/humo-tuberias.bats, line 20)
#   `[ "$status" -eq 1 ]' failed
not ok 3 t3: cada línea cambiada queda exactamente con su grep final (opciones y patrón incluidos)
# (in test file infra/asterisk/tests/humo-tuberias.bats, line 25)
#   `grep -qxF -- 'rx '"'"'dialplan show s@sub-procesar-1511'"'"' | grep '"'"'Dial'"'"' >/dev/null && ok "dialplan sub-procesar-1511" || falla "falta sub-procesar-1511"' "$HUMO"' failed
not ok 4 t4: el endpoint 999-cesar solo se exige si existe local/pjsip_local.conf, y si no se dice que se omitió
# (in test file infra/asterisk/tests/humo-tuberias.bats, line 50)
#   `[ "$bloque" = "$esperado" ]' failed
ok 5 t5: misma lógica que en ebd0e471: mismas ramas ok/falla, mismos mensajes, mismo orden (salvo 999-cesar)
ok 6 t6: con pipefail, grep >/dev/null no sufre SIGPIPE y grep -q sí (la razón, medida)
ok 7 t7: humo.sh y humo-transcripcion.sh son bash válido y shellcheck no da errores
not ok 8 t8: la comprobación de CDR/CEL falla si existe uno solo de los archivos (ls sale 2 por los que faltan)
# (in test file infra/asterisk/tests/humo-tuberias.bats, line 148)
#   `[ "$output" = "FALLA hay archivos CDR/CEL en /var/log/asterisk" ]' failed
```

### Verde (verificar.sh tarea=1 → exit=0)

shellcheck -S error, humo-tuberias.bats 8/8, suite completa 201 pruebas dos veces (con PATH normal y con PATH=/usr/bin:/bin), clon depth 1 8/8, name-only y numstat (20 16 / 1 1): todo en 0. Único skip: `ci-imagen.bats` c10 (actionlint no instalado), esperado; t7 corrió con shellcheck (no skip). Docker solo vía los renders `compose config` y el `docker run --rm` que ya usa la suite.

## Tarea final

- `git status --porcelain` fuera de `.superpowers`: vacío → exit=0.
- `red-team-fuzzer .`: 0 ALTO, 0 MEDIO → exit=0.
- `universal-pattern-detector --with-semgrep .`: 0 ALTO, 0 MEDIO, 4 BAJO → exit=0. Los 4 BAJO (métodos largos en `infra/asterisk/scripts/llamada-wss-prueba.py:38`, `registro-wss-prueba.py:74,85`, `softphone/app.js:214`) son preexistentes y fuera de alcance; ninguno en los archivos de esta tarea.

## Pendiente (arquitecto)

Push de la rama y corrida `ci-github.sh` del workflow en GitHub: la Tarea 1 no se cierra sin ella.

## Desvíos

Ninguno.
