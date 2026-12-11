# salud-cache — `/api/v1/salud` no da «falla» por el caché cuando Redis funciona

Rama `bugfix/claude-salud-cache-20261111` · worktree `~/Dev/muni/.worktrees/api-salud-cache-20261111`
· base `24dc7a6` (`origin/main`) · plan `.superpowers/minimax/salud-cache/plan.md` (sellado, **v1**).

**Revisión del arquitecto: APROBADO** (Codex, ronda 4, salida 0). Sin pendientes en la cola de provisionales.

**Todo queda en local**: sin push, sin PR, sin merge y sin despliegue — el plan los deja fuera de alcance.
El aviso por Telegram sale solo con estado y nombres.

## Qué quedaba roto

En producción `GET /api/v1/salud` respondía `503 {"estado":"falla"}` todo el tiempo y el log repetía
`ferias.salud {"fallan":["cache"]}`, con Redis sano. La causa: `laCacheResponde` escribía el **número** `1`
y comparaba con `=== 1`, pero Redis guarda los valores numéricos **sin serializar**
(`RedisStore::shouldBeStoredWithoutSerialization`), así que lo que volvía era el texto `"1"` y la
comparación estricta fallaba siempre. Una alarma falsa permanente tapando las alarmas de verdad.

## Qué quedó

| Commit | Qué |
| --- | --- |
| `e0466a4` | `fix(salud)`: la comprobación del caché no depende del tipo que devuelve Redis |
| `dc3218d` | `chore(salud)`: la prueba de la caché comprueba que escribe, lee y borra |
| `0a85aaf` | `chore(salud)`: la prueba del TTL de la caché exige un minuto |
| `2136884` | `chore(salud)`: los tests de la caché van al archivo que pide el plan |

5 archivos, +222/−3: `app/Http/Controllers/Ferias/SaludController.php`, `tests/Feature/SaludDelSistemaTest.php`
y tres dobles en `tests/Fakes/` (`CacheQueDevuelveLosNumerosComoTexto`, `CacheQueNoGuardaLaClaveDeSalud`,
`CacheQueAnotaLoQueHace`).

**El arreglo** es de cuatro líneas: se guarda un texto al azar (`bin2hex(random_bytes(8))`) y se compara
con `===` contra ese mismo texto. Se mantienen la clave con timestamp, el TTL de un minuto, el `forget`
y el `catch (Throwable) → false`. Un texto vuelve siempre como el mismo texto, sea cual sea el store.

**Los tests** comprueban las tres caras: con un store que devuelve los números como texto (lo que hace
Redis) la salud da 200; con la caché de siempre se ve el `put` con su TTL de un minuto, el `get` y el
`forget` sobre la misma clave; y si la caché acepta la escritura y no la guarda, la respuesta es 503 con
`fallan = ['cache']` en el log.

## Las rondas de revisión

| Ronda | Qué pidió el arquitecto | Qué se hizo |
| --- | --- | --- |
| 1 | La prueba de «escribe, lee y borra» solo miraba que no quedara ninguna clave: una implementación que no comprobara nada la pasaba | Se reemplazó por un store registrador que delega en `ArrayStore` y deja ver `put`, `get` y `forget` sobre la misma clave. Comprobado con mutación: con la comprobaciónfalseada en `return true`, la prueba nueva y la del 503 fallan |
| 2 | El TTL aceptaba 55–60 s y el plan exige un minuto | La aserción quedó en `toBeIn([59, 60])`: puede pasar un segundo entre calcular el TTL y usarlo, y nada más |
| 3 | Los tests estaban en `tests/Feature/Ferias/Alertas/SaludTest.php`, no en el archivo que nombra el plan | Se trasladaron a `tests/Feature/SaludDelSistemaTest.php`, con sus imports y el helper |

## Verificaciones

Todo con su código de salida real en `.superpowers/minimax/salud-cache/verificacion.txt`:

- **Rojo previo** (mutado el código al estado viejo): el test de la caché que devuelve números como texto
  falla —503 en vez de 200— en la ubicación final de los tests. Registrado con `verificar.sh … --rojo`.
- `vendor/bin/pest tests/Feature/SaludDelSistemaTest.php` → 11 pasan; `vendor/bin/pest tests/Feature/Ferias/Alertas/SaludTest.php` → 5 pasan.
- `vendor/bin/pest` (suite completa) → **3735 pasan, 2 omitidos, 0 fallos** (~4 m 15 s). Los 2 omitidos son
  del entorno, no del código: `ComunasChileTest` (falta `COMUNAS_CONTRATO`) y `CandadosDelEcosistemaTest`.
- `vendor/bin/phpstan analyse --memory-limit=2G` → 0 · `vendor/bin/pint --test` → 0.
- `red-team-fuzzer .` → 0, sin hallazgos ALTOS · `universal-pattern-detector --with-semgrep .` → 0, ningún
  hallazgo en los archivos tocados · `git diff --check origin/main...HEAD` → 0.

## Notas

- **La clave conserva el timestamp**, como pide el plan. Dos consultas en el mismo segundo comparten la
  clave, así que una podría leer el valor de la otra y dar un 503 puntual. En producción el único cliente
  automático es el vigía externo (un timer), y su aviso tiene 30 minutos de enfriamiento.
- El valor al azar es hexadecimal, así que puede salir numérico (p. ej. `12345678`): Redis lo guardaría sin
  serializar, pero vuelve como el mismo texto y la comparación estricta sigue valiendo.
