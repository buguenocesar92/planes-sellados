# calify-fit-api — cobros: consistencia transaccional

**Rama:** `bugfix/minimax-cobros-consistencia` (base `b671729` = `origin/develop`)
**Estado:** implementado y verificado localmente; **pendiente de revisión**
**Plan:** `.superpowers/minimax/cobros-consistencia/plan.md` (con sus enmiendas)
**Evidencia:** `.superpowers/minimax/cobros-consistencia/verificacion.txt` (salida y
código real de cada comando)

## Qué se corrigió

Cobros de Webpay en `calify-fit-api`: qué pasa con una orden cuando la cuenta
que la pidió se borra, cuando la pasarela contesta tarde o nunca, y cuando el
worker muere a mitad de una consulta.

Ronda final (Enmienda 5, cuatro puntos):

1. **Una verificación interrumpida bloqueaba la orden para siempre.** La marca
   `v:<motivo>:<ulid>` que dice «esta verificación está en curso» no tenía
   plazo: si el worker moría durante el `commit()`, la marca se quedaba puesta
   y `confirm()` y la conciliación devolvían `null` para siempre. Si Transbank
   había confirmado, la persona pagaba sin suscripción y sin que nadie lo
   supiera. Ahora la marca **vence a los cinco minutos** (la hora sale del ULID)
   y la conciliación retoma la orden devolviendo el motivo anterior; además,
   cualquier caída durante la consulta —no solo la de la pasarela— devuelve la
   marca y se vuelve a lanzar.
2. **Un rescate en curso con la cuenta borrada dejaba el cobro sin rastro.** El
   veredicto se descartaba sin escribir nada. Ahora, con la cuenta borrada, un
   veredicto aprobado deja la orden pagada sin suscripción y con la traza de la
   devolución manual; un veredicto que no aprueba la cierra con
   `account_deleted`. Nunca se sale sin escribir.
3. **La devolución pendiente vivía solo en la actividad.** La orden pagada sin
   dueño queda ahora con el motivo `refund_pending`, y la conciliación no
   vuelve a preguntar a Transbank por una orden ya liquidada.
4. **La ventana en que la cuenta se borra durante el cobro** (entre el `PUT`
   del commit y su respuesta) quedó fijada con un test de punta a punta: la
   orden queda `failed/account_deleted` y la conciliación siguiente la marca
   para la devolución manual.

Rondas anteriores (ya en la rama): cerrar las órdenes al borrar la cuenta,
bloquear los cobros huérfanos, preguntar a Transbank antes de cerrar un
abandono y rescatar solo los abandonos aprobados; separar `commit()` (PUT,
cobra) de `status()` (GET, informa); preguntar a la pasarela sin los candados
tomados; error controlado cuando la cuenta se borra durante la apertura del
cobro; y la conciliación de las órdenes sin dueño, que solo consulta estado y
deja la traza de la devolución manual.

## Verificación (números de la última corrida)

| Verificación | Resultado |
|---|---|
| Suite completa (PostgreSQL, arnés aislado) | **1883 pasadas, 0 fallos, 1 risky, 8 omitidas** (9777 aserciones) — código 0 |
| PHPStan nivel 8 | `[OK] No errors` — código 0 |
| Pint (`--test`) | `passed` — código 0 |
| `red-team-fuzzer .` | `0 ALTO, 0 MEDIO` — código 0 |
| `universal-pattern-detector --with-semgrep .` | `0 ALTO, 0 MEDIO, 12 BAJO` — código 0 |
| `composer install --dry-run` | `Nothing to install` — el `vendor/` coincide con el lock |

La base de las pruebas es PostgreSQL a propósito: `lockForUpdate` no hace nada
en SQLite, y varios de estos caminos dependen de él.

## Lo que NO se hizo y por qué

- **Push, PR y despliegue:** el plan los pide después de la revisión, que
  corresponde a otra casa. La rama queda local y commiteada.
- **Telegram:** no se anunció «aprobado» porque la aprobación aún no existe.
- **Reportes de ingresos:** no hay ninguno en el sistema —nada suma
  `billing_orders.amount`—, así que el punto 3 de la Enmienda 5 (excluir de los
  ingresos la devolución pendiente) quedó satisfecho de hecho: la orden pagada
  sin dueño no se vuelve a seleccionar en la conciliación.
- **Recurso Filament nuevo:** ninguno. El diff contra la base no toca
  `app/Filament/`, `app/Models/` ni `app/Observers/`, así que no hay nada
  nuevo que pueda exponerse en `/api/v1/schema` con el token `read:ssg`.
- **Migraciones, dependencias, `app/Policies/`, `app/Providers/`, `e2e/`,
  `docker-compose*.yml`:** sin tocar.

## Riesgo residual

La ventana entre el `PUT` del commit y su respuesta no se puede eliminar: si la
cuenta se borra justo ahí, el cobro queda en manos de Transbank sin suscripción.
Lo que sí queda cerrado es el rastro: la orden se cierra por supresión, la
conciliación le pregunta el estado (sin confirmar el cobro, para no cobrar a
quien ya borró su cuenta) y, si Transbank lo tenía cobrado, la orden queda
pagada sin dueño con `refund_pending` y una alerta a operaciones para la
devolución manual.
