# bloqueo comun-tenant-update-masivo (opción B)

Codex escribió bloqueo.md

```
# Bloqueo — Tarea 1 (verde): HistorialDeTransicionesTest

## Fallo

`HistorialDeTransicionesTest > una transicion sobre una fila de otro tenant se rechaza y no deja historial`
espera `TenantAjeno` y recibe `Hefesto\StateMachine\TransitionDenied` (`invalid_from`).

## Causa (no es un error de transcripción)

`HasDeclarativeStateMachine::transition` (`packages/hefesto-php/src/StateMachine/HasDeclarativeStateMachine.php:63-76`)
hace primero un UPDATE condicionado con `setKeysForSaveQuery($this->newModelQuery())->where($field, $from)->update(...)`
y **después** `save()`. Antes de este carril, ese UPDATE escribía la fila ajena (1 fila), y el `save()` disparaba
`updating` → `TenantAjeno` → rollback. Con `TenantBuilder`, el UPDATE queda acotado al tenant resuelto (es justo
lo que pide la Tarea 1), devuelve 0 filas y `transition` lanza `TransitionDenied` antes de llegar al `save()`.
La fila queda intacta (el aislamiento funciona); lo que cambia es la clase de la excepción.

El plan da por hecho que `HistorialDeTransicionesTest` sigue verde sin tocarlo, y eso no se cumple.

## Por qué no lo decido yo

Solo puedo tocar `TenantBuilder.php`, `PerteneceATenant.php` y el test nuevo. Las salidas que veo desde ahí:

1. **Sobrescribir `setKeysForSaveQuery` en `PerteneceATenant`** y lanzar `TenantAjeno` si la fila es de otro
   tenant. Rompe el test del plan «saveQuietly y deleteQuietly de una fila ajena no la tocan» (que espera que no
   lance nada), porque `performUpdate`/`performDeleteOnModel` también pasan por ahí.
2. Lo mismo que (1), pero lanzar solo si el dispatcher de eventos **no** es un
   `Illuminate\Events\NullDispatcher` (lo que instala `withoutEvents`/`saveQuietly`). Pasa los dos tests, pero
   acopla la guarda de tenant a un detalle interno de Laravel y da semánticas distintas según haya o no eventos.
   En zona sensible no me corresponde elegirlo.
3. Cambiar `HasDeclarativeStateMachine::transition` (fuera de mis rutas): por ejemplo, validar la pertenencia
   antes del UPDATE, o dejar que el modelo aporte una guarda previa (`assertWritable()` o similar) que
   `PerteneceATenant` implemente con `TenantAjeno`.
4. Cambiar el test de `HistorialDeTransicionesTest` para aceptar `TransitionDenied` (prohibido: no se tocan
   tests ni aserciones ajenas, y pierde la señal de «es de otro tenant»).

Recomendación: la (3). Es explícita, no depende de detalles internos de Laravel y mantiene `TenantAjeno` como
error de una transición sobre una fila ajena. Hace falta un re-plan que agregue
`packages/hefesto-php/src/StateMachine/HasDeclarativeStateMachine.php` (y su test) a las rutas de la Tarea 1, o
una tarea previa.

## Estado del código

`TenantBuilder.php` y `PerteneceATenant.php` quedan como están (cumplen la Tarea 1). Con lo que se ve en la salida
del fallo, los demás casos de las tres suites pasaron; los avisos son el `.env` ausente del worktree, no fallos.

```
