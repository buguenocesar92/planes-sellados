# Plan: copilot-review.bats — 5 tests leen `$stderr` después de que `run !` lo vacía

## Diagnóstico

Rama `bugfix/copilot-review-bats-stderr` desde `origin/main` c8c91b4. Bats 1.13.0 (`bats --version`).
Línea base verificada por el arquitecto: `bats tests/copilot-review.bats` → 62/65; fallan **47, 54 y 60**, el resto `ok`.

Causa: en Bats 1.13 cada `run` reescribe `$output`, `$status`, `$lines` y también `$stderr`/`$stderr_lines`
(un `run` sin `--separate-stderr` los deja vacíos). Los tests hacen `run --separate-stderr "$REVIEW"`, luego
`run ! grep …`, y **después** leen `$stderr` del primer run, que ya está vacío. Búsqueda exhaustiva en el archivo
(awk: lectura de `$stderr` posterior a otro `run` dentro del mismo test) da exactamente cinco casos:

| Test (línea `@test`) | ancla `[ "$status" -eq 0 ]` | `run !` | lectura de `$stderr` | estado hoy |
|---|---|---|---|---|
| 47 «contrato: ruta con salto de línea…» (451) | 456 | 457-458 | 461 `done <<<"$stderr"` | **falla** |
| 54 «lockfile con salto de línea…» (527) | 533 | 534 | 537 `done <<<"$stderr"` | **falla** |
| «PII en el nombre del archivo: se enmascara…» (560) | 566 | 567 | 568 `[[ "$stderr" != *12345678* && … ]]` | ok **falso verde** |
| «la extensión conservada nunca reintroduce un RUT…» (586) | 592 | 593 | 594 `[[ "$stderr" != *1234567* ]]` | ok **falso verde** |
| 60 «bytes NUL en el diff…» (597) | 604 | 605 | 606 `[[ "$stderr" == *…grande.php'* ]]` | **falla** |

Los dos falsos verdes son aserciones negativas sobre PII (RUT y correo) en stderr: con `$stderr` vacío pasan siempre,
así que hoy no protegen nada (Ley 21.719). Se incluyen.

El script `copilot-review` no tiene defecto: es solo el test.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: es un arreglo de cinco líneas en tests (capturar una variable antes de que un `run` posterior la
sobrescriba). Se descartó extraer un helper común en `copilot-ayudante.bash`: cinco usos simples, y un helper esconde
la secuencia `run`/captura que es justo lo que el lector debe ver.

## Tarea 1 — preservar el stderr del run de `$REVIEW` en los 5 tests

Archivo: `tests/copilot-review.bats` (único archivo tocado).

En cada uno de los 5 tests, inmediatamente después de la línea ancla `[ "$status" -eq 0 ] || { echo "$output"; return 1; }`
que sigue a `run --separate-stderr "$REVIEW"`, añadir una línea `  err="$stderr"` (misma sangría de dos espacios que la ancla) y reemplazar en la lectura indicada
`$stderr` por `$err` (en 568, las dos apariciones).

En los dos tests de PII (560 y 586), añadir además, justo después de la aserción negativa ya convertida a `$err`,
una aserción positiva de línea completa que pruebe que se capturó el manifiesto (`copilot-review:267` imprime
`ENVIADO\t<campo>\t<campo>\t%q(ruta)`; app.php se modifica en ambos tests y se envía):
`grep -qP '^ENVIADO\t[^\t]*\t[^\t]*\tapp\.php$' <<<"$err"`

No cambiar los `run ! grep …` ni ninguna otra línea, no quitar ni relajar aserciones, no tocar otros tests ni el script.
(Se descarta `! grep` directo: en bats una negación `!` sin `run` no hace fallar el test con `set -e`.)

Resultado esperado del diff: 5 líneas `err="$stderr"` añadidas, 5 lecturas `$stderr`→`$err` (6 apariciones), 2 `grep -qP`.

**Rojo (antes del cambio):**
`bash $S/verificar.sh copilot-review-bats-stderr 1 --rojo 'bats tests/copilot-review.bats'` → salida ≠ 0
(not ok: 47, 54, 60).

**Verde:**
`bash $S/verificar.sh copilot-review-bats-stderr 1 'bats tests/copilot-review.bats'` → salida 0, `1..65`, ningún `not ok`.

**Directorio temporal** (un solo valor para A, B y shellcheck; sin `git stash`, que es compartido entre worktrees):
`T=$(mktemp -d "${TMPDIR:-/tmp}/mut-crbs.XXXXXX") && echo "$T"` — anotar la ruta impresa y usarla **literal** en
todos los pasos siguientes (cada comando puede correr en un shell distinto). Luego
`cp tests/copilot-review.bats "$T/arreglado.bats" && test -s "$T/arreglado.bats"`. Toda restauración se hace con
`cp "$T/arreglado.bats" tests/copilot-review.bats`; nunca se regenera esa copia después de mutar.

**Mutación A (revertir el arreglo; cubre 47, 54 y 60).** Los tests 560 y 586 siguen `ok` en A por diseño: sin el
arreglo vuelven a ser falsos verdes; a ellos los cubre solo la Mutación B.
1. Antes de mutar, `git rev-parse HEAD` debe empezar por `c8c91b4` (el arreglo aún sin commit); si no, detenerse y reportar.
   `git show c8c91b4:tests/copilot-review.bats > tests/copilot-review.bats`.
2. `bash $S/verificar.sh copilot-review-bats-stderr 1 --rojo 'bats tests/copilot-review.bats'` → salida ≠ 0; y comprobar que `bats tests/copilot-review.bats | grep '^not ok'` lista exactamente 47, 54 y 60, registrado:
   `bash $S/verificar.sh copilot-review-bats-stderr 1 'test "$(bats tests/copilot-review.bats | grep "^not ok" | awk "{print \$3}" | paste -sd,)" = "47,54,60"'` → salida 0.
3. `cp "$T/arreglado.bats" tests/copilot-review.bats`.

**Mutación B (la aserción positiva es real; cubre 560 y 586).**
1. Control con arreglo: `bats -f "se enmascara en el prompt, en stderr|nunca reintroduce un RUT" tests/copilot-review.bats`
   debe imprimir `1..2` y dos `ok` (si imprime `1..0`, el filtro está mal: corregirlo antes de seguir).
2. Anotar L1 y L2, números de las líneas `  err="$stderr"` nuevas dentro de los tests de 560 y 586 (`grep -n`), y mutar:
   `sed -i 'L1s/^  err="\$stderr"$/  err=""/;L2s/^  err="\$stderr"$/  err=""/' tests/copilot-review.bats` (con L1/L2 reales). Inmediatamente después, comprobar que el sed mutó:
   `test "$(grep -c '^  err=""$' tests/copilot-review.bats)" -eq 2 && test "$(grep -c '^  err="\$stderr"$' tests/copilot-review.bats)" -eq 3`; si falla, corregir L1/L2.
3. `bash $S/verificar.sh copilot-review-bats-stderr 1 --rojo 'bats -f "se enmascara en el prompt, en stderr|nunca reintroduce un RUT" tests/copilot-review.bats'`
   → salida ≠ 0. 3b: `bash $S/verificar.sh copilot-review-bats-stderr 1 'test "$(bats -f "se enmascara en el prompt, en stderr|nunca reintroduce un RUT" tests/copilot-review.bats | grep -c "^not ok")" -eq 2'` → salida 0.
4. `cp "$T/arreglado.bats" tests/copilot-review.bats`; comprobar `grep -c 'err=""' tests/copilot-review.bats` = 0 y
   `grep -c 'err="\$stderr"' tests/copilot-review.bats` = 5.

**Ningún otro test cambia de estado:** en la línea base solo 47/54/60 son `not ok`; tras el cambio, 65/65 `ok`.

**shellcheck (bloqueante).** Sin `-s` (decide el shebang `bats`; el arquitecto comprobó que no hay errores SC1xxx de
parseo y que la base da 32 avisos):
`git show c8c91b4:tests/copilot-review.bats > "$T/base.bats"` y
`bash $S/verificar.sh copilot-review-bats-stderr 1 'nuevos=$(comm -23 <(shellcheck -f gcc tests/copilot-review.bats | grep -oE "SC[0-9]+" | sort) <(shellcheck -f gcc <T>/base.bats | grep -oE "SC[0-9]+" | sort)); [ -z "$nuevos" ] || { echo "avisos nuevos: $nuevos"; exit 1; }; ! shellcheck -f gcc tests/copilot-review.bats | grep -q "SC1[0-9][0-9][0-9]"'`
(con `<T>` la ruta literal) → salida 0. Un aviso nuevo deja la tarea sin terminar.

**Verde final** (tras restaurar): repetir el comando Verde.

Commit (las opciones antes de `--`):
`git commit --only -m "copilot-review.bats: guardar stderr antes de run ! (Bats 1.13 lo vacía)" -m "En Bats 1.13 cada run reescribe \$stderr. Fallaban 47, 54 y 60; los tests de PII en nombre de archivo y extensión con RUT pasaban en falso con stderr vacío: ahora además exigen la línea ENVIADO de app.php." -- tests/copilot-review.bats`
Sin `Co-Authored-By` ni mención a IA. Sin `--no-verify`.

## Fuera de alcance

- `copilot-review` (script) y otros `.bats`.
- Subir/bajar la versión de Bats, `bats_require_minimum_version`.
- Push, PR y merge (los hace el arquitecto).
- Docker: no se usa.

## Sellado forzado (César, 10-dic)

Cinco rondas de crítica Opus. La 5.ª dejó una sola objeción menor (shellcheck comparaba conteo y no códigos),
ya aplicada tal cual la propuso el crítico. Se sella con `ARQ_CRITICA_PLAN=0` según el brief de César del 10-dic.

PLAN_LISTO
