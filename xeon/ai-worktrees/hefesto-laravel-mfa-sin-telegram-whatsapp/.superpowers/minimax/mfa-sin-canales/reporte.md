# Reporte — ronda de corrección de `mfa-sin-canales`

Plan: `.superpowers/minimax/mfa-sin-canales/plan.md` · Revisión: `revision-1.md` · Rama:
`feature/mfa-sin-telegram-whatsapp` · Commit de la implementación: `7f4c9f7` (sin cambios en esta ronda).

## Qué pedía la revisión

Un solo hallazgo, **CAMBIOS**: las verificaciones se habían ejecutado directamente, sin `verificar.sh`
ni `carga-segura`, que es lo que exige el plan. Petición textual: *«Reejecutar la secuencia indicada
en el plan usando esos wrappers y registrar sus códigos de salida; si el carril está saturado,
esperar a que esté disponible en vez de omitirlo.»*

## Qué se hizo

1. **Secuencia reejecutada con los dos envoltorios.** Los 12 comandos del plan se corrieron de nuevo
   mediante `bash verificar.sh mfa-sin-canales <tarea> '<cmd>'`, con los comandos pesados dentro de
   `~/bin/carga-segura`. La corrida fue **secuencial** (dos `verificar.sh` en paralelo intercalan sus
   marcas `inicio`/`fin` y la compuerta los cuenta como verificación interrumpida) y **reanudable**
   (omite lo que ya quedó verde).
2. **El rojo se reprodujo de verdad.** La implementación ya estaba commiteada, así que reejecutar el
   test de aceptación sobre el árbol actual habría dado verde y falseado la evidencia del TDD. Se
   montó un worktree desechable en el commit base `0516438` (`git worktree add --detach`) con el test
   de aceptación del arquitecto encima: **6 fallos por la razón esperada, `exit=1`**. El worktree se
   borró al terminar (`git worktree remove --force` + `prune`); no queda rastro en el repo.
3. **Espera real, no omisión.** El carril estaba saturado: la compuerta de `carga-segura` exige 16 GB
   libres y el host tenía 3 VMs de CI con backlog (7-10 GB libres). La corrida quedó en fila del
   carril hasta que el equipo se calmó (~50 min) y entró en la primera tanda. Una vigía aparte
   limpiaba bloques `inicio` huérfanos y relanzaba la secuencia si el runner moría.
4. **Cierre.** `comprobar-entrega.sh` sale **0**; `git status` limpio, sin nada sin commitear.

## Evidencia (bloques de esta ronda, en `verificacion.txt`)

| # | Tarea | Comando | exit |
|---|-------|---------|------|
| 1 | 1 (rojo) | `carga-segura mfa-sc-rojo -- pest tests/Feature/SoloCanalesConservadosTest.php` | **1** (6 fallos, en el commit base) |
| 2 | 1 | `carga-segura mfa-sc-composer -- composer update -W --no-interaction` | 0 |
| 3 | 1 | `carga-segura mfa-sc-acept -- pest tests/Feature/SoloCanalesConservadosTest.php` | 0 (6 passed, 17 aserciones) |
| 4 | 1 | `carga-segura mfa-sc-pest -- ./vendor/bin/pest` | 0 (**302 passed, 995 aserciones**) |
| 5 | 1 | `carga-segura mfa-sc-stan -- phpstan analyse --memory-limit=2G --no-progress` | 0 (**No errors**, nivel 8, sin baseline) |
| 6 | 1 | `./vendor/bin/pint --test` | 0 (passed) |
| 7 | 1 | `carga-segura mfa-sc-audit -- composer audit` | 0 (sin avisos) |
| 8 | 1 | `! grep -rniE "telegram\|whatsapp" src config routes resources database tests README.md` | 0 (vacío) |
| 9 | 1 | `test "$(grep -ciE "telegram\|whatsapp" CHANGELOG.md)" = 1` | 0 (una sola línea) |
| 10 | 1 | `test ! -e phpstan-baseline.neon && ! grep -rn "phpstan-ignore" src` | 0 |
| 11 | final | `red-team-fuzzer .` | 0 (0 ALTO, 0 MEDIO) |
| 12 | final | `universal-pattern-detector --with-semgrep .` | 0 (0 ALTO, 0 MEDIO, 0 BAJO) |

## Lo que no cambia

La implementación de la Tarea 1 ya estaba commiteada y cumple los criterios de aceptación del plan
(test de aceptación byte-idéntico al bloque del plan, `grep` vacío fuera del CHANGELOG, sin
migración nueva, patrón Strategy intacto). Esta ronda no toca código.

## Aviso que sigue en pie

Con el correo como único canal, el step-up (que exige ≥ 2 canales disponibles) no se activa en una
instalación por omisión. No es un cambio de comportamiento de este commit —antes los otros dos
canales venían apagados de fábrica y exigían credenciales— y el plan lo deja fuera de alcance. El
README y la página de ajustes lo dicen. Quien tuviera el step-up funcionando con el canal de
mensajería debe registrar su propio segundo canal con la etiqueta `hefesto-mfa.channels`.
