# Reporte del constructor: asterisk-endurecido-r4

Rama `ci/asterisk-endurecido-r2`, base `51046229`. Sin Docker, sin push y sin tocar el workflow.

## Commits

- `1ed7645` Tarea 1: `infra/asterisk/tests/ci-imagen-mutaciones.bats`, creado extrayendo literalmente el bloque del plan (140 líneas).
- `ebd0e47` Tarea 2: `infra/asterisk/tests/ci-imagen.bats` endurecido.

`git diff --name-only 51046229 HEAD` muestra solo esos dos archivos.

## Tarea 1 (rojo)

- Con `actionlint`: `1..22`. Fallan m01–m03, m05–m08, m17, m20 y b01. m04 y m19 pasan, como dice el plan.
- Sin `actionlint` (`PATH=/usr/bin:/bin`): `1..22`. Fallan m01–m08, m17, m19, m20 y b01.

Las dos corridas coinciden con lo que el plan midió.

## Tarea 2 (verde)

- `setup()` genera `$WFA`, la vista activa sin las líneas que son solo comentario, y define los `cmd_*` que comparten c8 y c12. Todo opera sobre `$WFA`, salvo `[ -f "$WF" ]` y el `actionlint "$WF"` de c10.
- `_inicio` exige que el ancla esté en exactamente una línea de `$WFA`.
- `_run_crudo` devuelve el `run:` con su sangría, y `_exige_run_exacto` lo compara por igualdad de cadenas.
- c1 compara la primera línea. c2 exige una sola línea `runs-on:`, idéntica a la del job.
- c4 compara el bloque `concurrency:` exacto.
- c8 ya no tiene los cuatro literales que pasaron a c4, c11 y c12.
- c11 compara la cabecera del job y el paso de checkout exactos.
- c12 compara los once `run:` exactos y cuenta los pasos.

**Desvío del texto del plan, en c12:** el plan pide «12 líneas `^      - `» en `$WFA`, pero el workflow real tiene 13: la rama del disparador (`      - ci/asterisk-endurecido-r2`) también lleva esa sangría. Los 12 se cuentan dentro de `steps:`, que es lo que el plan quiere decir (el checkout y los 11 pasos). La lista de ramas la cubre c4 (m11).

### Verificaciones de la Tarea 2 (todas con salida 0)

- Las mutaciones con `actionlint`: `1..22`, todas `ok`.
- Las mutaciones sin `actionlint`: `1..22`, todas `ok`.
- `ci-imagen.bats`: `1..12`, todas `ok`.
- `actionlint` sobre el workflow: 0.
- `git diff --quiet` del workflow contra `51046229`: 0.
- `shellcheck -S error` sobre los dos bats: 0.

## Final

- La suite completa de los 10 bats: `1..120`, salida 0.
- Las mutaciones sin `actionlint`: `1..22`, salida 0.
- El `test` de `git diff --name-only`: la **primera corrida salió 1**, por la colación de `es_ES.UTF-8`. En ese locale `sort` ignora la puntuación y pone `ci-imagen.bats` antes que `ci-imagen-mutaciones.bats`, mientras que la cadena esperada del plan supone colación C. El contenido del diff era el correcto. Repetí el mismo comando literal con `LC_ALL=C` en el entorno de `verificar.sh` y salió 0. Los dos bloques quedan en `verificacion.txt`, y el último es el verde.
- El `git grep` de identificadores del Xeon: salida 0.

## Notas

- Durante el desarrollo, una corrida sufrió «Se ha excedido la cuota de disco» en `/tmp`, que es transitorio por otras sesiones. Las corridas registradas no la sufrieron.
- El arquitecto puede querer fijar `LC_ALL=C` dentro del comando final de futuros planes.

## Ronda 2

Respuesta a `revision-1.md` (compuertas mecánicas). Sin cambios de código ni commits nuevos: solo verificaciones registradas con `verificar.sh`, en secuencia.

1. Tarea 1 en verde: `bats infra/asterisk/tests/ci-imagen-mutaciones.bats` → salida 0 (22/22 ok).
2. `red-team-fuzzer .` (final) → salida 0: 0 ALTO, 0 MEDIO.
3. `universal-pattern-detector --with-semgrep .` (final) → salida 0. Solo hallazgos BAJO de diseño (métodos largos / muchos parámetros) en `infra/asterisk/scripts/registro-wss-prueba.py` y `infra/asterisk/softphone/app.js`, preexistentes y fuera de alcance: no se tocaron.
4. Verificación final del diff repetida con el comando literal del plan (entorno con `LC_ALL=C`) → salida 0; el diff contra 51046229 son exactamente `ci-imagen-mutaciones.bats` y `ci-imagen.bats`.
