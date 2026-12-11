# Reporte del constructor — md-sync-fix

Rama `feature/md-sync`, base `6cc7f26`. Sin push, sin merge, sin stash. Los diffs y tests se extrajeron del plan por
rango de líneas y se aplicaron con `git apply --recount`: no se retipeó nada ni se cambió ningún test.

## Commits (uno por tarea)

| Tarea | Commit | Rojo | Verde |
|---|---|---|---|
| 1 | `f192c25` | `11 failed, 3 passed` | `186 passed`, PHPStan `[OK] No errors` |
| 2 | `8275719` | `25 failed, 30 passed` | `225 passed`, PHPStan `[OK] No errors` |
| 3 | `fdb905f` | `19 failed` | `244 passed`, PHPStan `[OK] No errors` |
| 4 | `b587803` | README `1 failed, 1 passed`; CI: solo «falta el job «hefesto-php»» | `6 passed`; `CiDelNucleoTest` sin `failed` |
| 5 | `3bf22d1` | `4 failed, 119 passed` | `123 passed (123)`, `tsc --noEmit` sin salida |

## Verificación final (las nueve con `exit=0` en `verificacion.txt`)

- Pest de `packages/hefesto-php`: `1175 passed (7502 assertions)`.
- PHPStan: `[OK] No errors`. Pint del paquete: `passed`.
- Vitest: `11 passed (11)` archivos, `123 passed (123)`. `tsc --noEmit`: sin salida.
- `CiDelNucleoTest`: `34 warnings, 1 risky (294 assertions)`, cero `failed`; Pint `passed`.
- `red-team-fuzzer .`: `0 ALTO, 0 MEDIO`.
- `universal-pattern-detector --with-semgrep .`: `0 ALTO, 0 MEDIO, 7 BAJO` (salida 0).

## Comprobaciones a mano

- `git status --short` limpio: nada de `reproductores/`, `vendor/` ni `node_modules/` para commitear.
- `git diff 6cc7f26 --stat`: 26 archivos, todos nombrados en las tareas 1 a 5.
- No se editó `~/.claude/skills/**` ni `.superpowers/**` (solo `verificacion.txt` vía `verificar.sh` y este reporte).
- `grep -rn "proc_open(\|shell_exec(\|passthru(\| exec(" packages/hefesto-php/src`: sin resultados.

## Observaciones para el arquitecto (no se actuó sobre ellas)

1. **TOCTOU en `SyncThrottle::takeAnonymousMutations`** (lo marcó el hook `security-guidance`, severidad media):
   `RateLimiter::remaining()` y `RateLimiter::increment()` no son atómicos. Peticiones anónimas concurrentes de una
   misma IP pueden pasar todas la comprobación y superar `anonymous_max_mutations`. El exceso está acotado por el
   cupo de peticiones anónimas (`anonymous_max_attempts` × `max_mutations_anonymous` por ventana), pero el cupo por
   mutación no es estricto bajo concurrencia. Es el código literal del plan, así que no se cambió. Una corrección
   (incrementar primero y devolver el descuento si se pasó) tendría que conservar el test «el lote rechazado no
   descontó nada».
2. Los `34 warnings, 1 risky` de `CiDelNucleoTest` ya salían en la corrida en rojo (33 warnings + 1 failed): no los
   introduce este cambio. No se investigó su causa.
3. Los 7 hallazgos BAJO del detector de patrones sugieren Strategy sobre `match`/condicionales (dos de ellos en
   código de este plan: `SyncBatchProcessor.php:113` y `:223`, `contractValue`). El plan ya descartó Strategy de
   forma explícita.
4. El `composer install` de la raíz (tarea 4) se completó y corrió sus scripts post-install; no dejó cambios
   rastreados ni sin rastrear en git.

## Ronda 2 — corrección de `revision-1.md`

Ítem 1, «Tarea 6 sin verificación en verde». Causa: el plan manda correr la Tarea 6 con la etiqueta `final`, pero la
regla 4 de `comprobar-entrega.sh` exige un bloque `rojo=0 exit=0` con `tarea=<N>` por cada `## Tarea N` del plan, y
`tarea=final` no cuenta como `tarea=6`. Las nueve verificaciones `final` ya estaban con `exit=0`.

Corrección: se repitieron en serie los mismos nueve comandos de la Tarea 6 con `verificar.sh md-sync-fix 6 '<cmd>'`.
Los nueve terminaron con `exit=0` sobre `3bf22d1`: Pest `1175 passed (7502 assertions)`, PHPStan `[OK] No errors`,
Pint `passed` (paquete y `CiDelNucleoTest`), Vitest `123 passed (123)`, `tsc --noEmit` sin salida, `CiDelNucleoTest`
`34 warnings, 1 risky`, cero `failed`; `red-team-fuzzer` `0 ALTO, 0 MEDIO`; `universal-pattern-detector` salida 0.

No se tocó código ni se creó commit: la Tarea 6 no tiene cambios y `git status --short` sigue limpio.
