# Reporte — nucleo-caja-r4 (bordes del fiado, contrato de idempotencia y causante explícito de la importación)

Rama `feature/nucleo-caja`. Base: `c713cb61`. Commits: `0b1d2756` (tarea 1) y `0af1383e` (tarea 2).

## Qué se construyó

| Tarea | Commit | Qué |
|---|---|---|
| 1 | `0b1d2756` | Cuatro casos en `tests/Generador/Modulos/Caja/CreditoClienteTest.php`: el pago todo en efectivo con cliente no carga nada a la cuenta; el pago mixto cuyo crédito supera el cupo se rechaza entero (sin cobros, sin solicitudes, sin cargo); el reintento de un fiado con la misma clave y el mismo payload no vuelve a cobrar ni a cargar; la misma clave con otro payload se rechaza y no cobra ni carga. |
| 2 | `0af1383e` | La importación lleva como causante un lote propio del tenant: tabla `caj_lotes_importacion`, modelo `LoteDeImportacion`, habilidad `caja.importar`, `Caja::crearLote`, y `importarCobro` con el lote como primer parámetro, revalidado en la base bajo el tenant de la petición. |

Los tests de la tarea 1 van exactamente como los escribió el plan. Ninguno repite un
nombre de r3, así que no hizo falta el sufijo « (r4)».

### La desviación 6 (el causante de la importación)

`importarCobro` audita ahora con `activity()->causedBy($lote)`; `causedByAnonymous()`
desapareció de `presets/modulos/caja/src` (lo comprueba la verificación
`! grep -rn causedByAnonymous presets/modulos/caja/src`).

El lote es un modelo persistido con clave **entera** (`bigIncrements`), porque
`activity_log.causer_id` es `bigint`: con un ULID no cabía. Por eso `LoteDeImportacion`
no usa `HasUlids` como los otros modelos de caja.

El lote se revalida en la base y bajo el scope del tenant actual
(`LoteDeImportacion::query()->whereKey($clave)->first()`), no se confía en `$lote->exists`
ni en el `tenant_id` de la instancia recibida: ese es el IDOR que tuvo `comun`. El
mensaje es el mismo en los tres casos (no existe, fue borrado, es de otro tenant), para
no revelar si el lote existe en otro tenant.

## Desviación del plan (una, y necesaria)

El plan dice «Ajusta las 3 llamadas existentes a `importarCobro` en `CuadraturaTest.php`
… Las aserciones no cambian». En dos de las tres aserciones no cambian. En la tercera
—el caso «el cobro importado no exige actor»— **no pueden**: el caso afirmaba
`expect($c->cobrado_por)->toBeNull()`, y la especificación del propio plan fija
`cobrado_por = 'importacion:'.<id del lote>`. Las dos reglas no pueden ser ciertas a la
vez, así que manda la especificación: el caso ahora espera
`expect($c->cobrado_por)->toBe('importacion:'.$lote->getKey())`, y crea el lote **antes**
de quitar el actor (el import en sí sigue sin exigir actor: lo prueba el caso).

El plan sí acertó en los dos casos que no cambian: el que mira `sesion_caja_id`,
`fuera_de_cuadratura`, `pagadoNeto` y `esperado`, y el que mira que desde la web no se
escribe nada.

Nada más del plan se apartó. `ClaveIdempotenciaReutilizada` sí vive en
`Hefesto\Modulos\Comun\Idempotencia` y `TenantInmutable` en
`Hefesto\Modulos\Comun\Tenancy`, como el plan suponía.

## Evidencia (`.superpowers/minimax/nucleo-caja-r4/verificacion.txt`)

| Verificación | Código de salida |
|---|---|
| `tarea=1 rojo=1` — el `sed` en el sitio quita la comprobación de huella de `Idempotencia` | `exit=1` (rojo) |
| `tarea=1` — `pest CreditoClienteTest.php CobroTest.php SinThrowsDeModuloTest.php` | `exit=0` |
| `tarea=1` — `pint --test tests/Generador/Modulos/Caja` | `exit=0` |
| `tarea=2 rojo=1` — los tests escritos, antes del modelo y de `crearLote` | `exit=2` (rojo) |
| `tarea=2` — `pest tests/Generador/Modulos/Caja` (carpeta entera) | `exit=0` |
| `tarea=2` — `phpstan analyse --memory-limit=2G` | `exit=1` y luego `exit=0` (ver abajo) |
| `tarea=2` — `pint --test presets/modulos/caja tests/Generador/Modulos/Caja` | `exit=0` |
| `tarea=2` — `! grep -rn causedByAnonymous presets/modulos/caja/src` | `exit=0` |
| `tarea=2` — `pest tests/Generador/Modulos/Caja` de nuevo, sobre el código final | `exit=0` |
| `final` — `red-team-fuzzer .` | `exit=0` |
| `final` — `universal-pattern-detector --with-semgrep .` | `exit=0` |
| `final` — `test -z "$(git status --short)"` | `exit=0` |

El rojo de la tarea 1 falló **sólo** por el caso nuevo: «Exception
`ClaveIdempotenciaReutilizada` not thrown», y los otros ocho casos del archivo pasaron.
Tras el rojo, `git status --short presets/modulos/comun/` quedó vacío: el `trap`
restauró `Idempotencia.php` desde HEAD (comprobado con `git diff` y con
`grep -n "huella !== "`).

El rojo de la tarea 2 falló por «Call to undefined method
`Hefesto\Modulos\Caja\Caja::crearLote()`» y por la clase `LoteDeImportacion` inexistente:
no por un error de arranque ajeno.

El primer `phpstan` salió en `exit=1` con un solo error, ya corregido: `find()` puede
devolver una `Collection` (cuando la clave es un array), así que el tipo de retorno no
cuadraba con `LoteDeImportacion`. Se cambió por `whereKey($clave)->first()`, que sí
devuelve `?LoteDeImportacion`. El `phpstan` repetido con el mismo comando salió en
`exit=0`, y la suite de caja se volvió a correr sobre el código final.

Las tres verificaciones `final` se repitieron **después** del último commit (un `amend`
que corrigió una errata en un docblock): la evidencia del final es del árbol definitivo.

`red-team-fuzzer`: 0 ALTO, 1 MEDIO — el MEDIO es preexistente de `comun`
(`tests/Generador/Modulos/Comun/EsquemaCompletoEnSqliteTest.php:22`, del commit
`87e0d7dc`), no de este r4. `universal-pattern-detector`: 0 ALTO, 0 MEDIO, 22 BAJO.
Los BAJO son la misma línea base que r3 más los que ya traía `comun`; los dos de
este r4 son la firma de 9 parámetros de `importarCobro` y su método de 64 líneas, **que
el plan fija así**. El plan decidió «¿Amerita patrón? No», así que no se introdujo
ninguno: los BAJO quedan anotados y no se siguen.

## Notas del entorno

- Los tests salen con «warnings» de Pest: es el `file_get_contents(.env)` del dotenv,
  porque el worktree no tiene `.env`. El plan prohíbe crearlo, así que se dejó así. No
  hay saltos: `--fail-on-skipped` está en todos los comandos y la corrida verde de caja
  da `exit=0`.
- `APP_KEY` se exportó en el entorno antes de cada corrida de Pest, con un valor nuevo
  cada vez, sin escribirlo en ningún archivo. PHPStan corre con `env -u APP_KEY`.
- La carpeta `tests/Generador/Modulos/Comun` sale con `exit=1` si se le pasa
  `--fail-on-skipped`: es un salto deliberado y preexistente
  (`ThrowsResuelveClasesDelModuloTest`, commit `7299ded4`), ajeno a este r4. La carpeta
  de caja, que es lo que el plan mide, sale con `exit=0`.

## Fuera de alcance

No se tocó nada fuera de `presets/modulos/caja/` y `tests/Generador/Modulos/Caja/`. `Idempotencia`
de `comun` sólo se modificó en el rojo de la tarea 1 y quedó restaurada. No se tocó el
resto de las desviaciones de r2 (2, 3, 4, 5, 7, 8 y 9), ni se creó ningún comando o job
de importación: eso es de cada vertical.

## Revisión

No se lanzó `revisar`: el plan lo condiciona a que Actions no esté bloqueado, y lo está.
La revisión de este r4 va con `nucleo-caja`, r3 y r2, en zona sensible (dinero, causante,
idempotencia y una migración nueva con tenant), y queda PROVISIONAL hasta la
confirmación de otra casa.
