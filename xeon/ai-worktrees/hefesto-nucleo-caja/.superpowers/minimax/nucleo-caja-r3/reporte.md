# Reporte — nucleo-caja-r3 (fija la desviación 3 de r2 con un test)

Rama `feature/nucleo-caja`. Base: `4e656229`. Commit: `c713cb61`.

## Qué se construyó

| Tarea | Commit | Qué |
|---|---|---|
| 1 | `c713cb61` | Un caso nuevo en `tests/Generador/Modulos/Caja/CreditoClienteTest.php`: en un pago mixto (efectivo 300 + crédito 700) la cuenta corriente recibe sólo los 700 del pago a crédito, y a la caja entran sólo los 300 del efectivo. |

El caso va exactamente como lo escribió el plan. `presets/` no se tocó: el `sed`
del rojo alcanzó la línea 264 de `Caja.php` a la primera, así que no hubo que
ajustar la expresión.

## Evidencia (`.superpowers/minimax/nucleo-caja-r3/verificacion.txt`)

| Verificación | Código de salida |
|---|---|
| `tarea=1 rojo=1` — el `sed` cambia `$pago->monto` por `$s->monto` y corre el archivo | `exit=1` (rojo) |
| `tarea=1` — `pest CreditoClienteTest.php SinThrowsDeModuloTest.php` | `exit=0` |
| `tarea=1` — `pint --test` del archivo | `exit=0` |
| `tarea=1` — `phpstan analyse --memory-limit=2G` (extra, nivel 8) | `exit=0` |
| `final` — `red-team-fuzzer .` | `exit=0` |
| `final` — `universal-pattern-detector --with-semgrep .` | `exit=0` |
| `final` — `test -z "$(git status --short)"` | `exit=0` |

El rojo falló **sólo** por el caso nuevo: el diff de la aserción muestra
`-700` contra `+1000` en `CreditoClienteTest.php:74`, y los otros cuatro casos
del archivo pasaron. Tras el rojo, `git status --short presets/` quedó vacío: el
`trap` restauró `Caja.php` desde HEAD.

`red-team-fuzzer`: 0 ALTO, 1 MEDIO — el MEDIO es preexistente de `comun`
(`tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php:22`), el mismo
que reportó r2. `universal-pattern-detector`: 0 ALTO, 0 MEDIO, 21 BAJO, la misma
línea base de r2; ninguno de los BAJO es del archivo que agregó este r3 (corrido
además sobre el archivo solo: 0 hallazgos).

## Notas del entorno

- Los tests salen con «warnings» de Pest: es el `file_get_contents(.env)` del
  dotenv, porque el worktree no tiene `.env`. El plan prohíbe crearlo, así que
  se dejó así. No hay saltos: `--fail-on-skipped` está en todos los comandos y
  la corrida verde da `exit=0`.
- `APP_KEY` se exportó en el entorno antes de cada corrida de Pest, con un valor
  nuevo cada vez, sin escribirlo en ningún archivo.

## Revisión

No se lanzó `revisar`: el plan lo condiciona a que Actions no esté bloqueado, y
lo está. `gh api repos/buguenocesar92/hefesto-scaffold/actions/runners` no
devuelve ningún runner registrado, y las corridas de otros ramas fallan en 4–9
segundos con los cuatro jobs en `failure` y sin log (`log not found`). La
revisión de este r3 va con `nucleo-caja` y r2, en zona sensible, y queda
PROVISIONAL hasta la confirmación de otra casa.

## Fuera de alcance

No se tocó nada de `presets/`, ni las desviaciones 2, 4, 5, 6, 7, 8 y 9 de r2.
