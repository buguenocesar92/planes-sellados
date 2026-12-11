# Plan

Que las tres rutas de solicitud con control de restricciones legales (T-04 profesional, T-06 homologación y
extranjero) tengan de verdad su tope de 30 por minuto, con contador propio.

## Diagnóstico

- `routes/web.php:452-456`:
  `Route::middleware('restricciones')->group(function () { …profesional, homologacion, primera-extranjero… })->middleware('throttle:30,1');`
- `RouteRegistrar::group()` registra las rutas en el momento y devuelve el registrar
  (`vendor/laravel/framework/src/Illuminate/Routing/RouteRegistrar.php`, `group()`); el `->middleware()` encadenado
  DESPUÉS ya no alcanza a ninguna ruta. Hoy esas tres rutas no tienen throttle: un usuario autenticado puede crear
  solicitudes T-04/T-06 sin tope.
- Además, el throttle era numérico sin prefijo (`throttle:30,1`), que comparte contador con cualquier otra ruta igual
  (`tests/Feature/Seguridad/LimitadoresSinContadorCompartidoTest.php` explica el defecto). Ese test barre rutas con
  `gatherMiddleware()` y por eso NO detectó este caso: el middleware muerto nunca llega a la ruta.
- Patrón del repo para prefijo propio: `throttle:30,1,verificar-licencia` (`routes/web.php:415`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es mover un middleware al lugar correcto.

## Tarea 1

- Test primero, en `tests/Feature/Seguridad/ThrottleSolicitudesRestringidasTest.php`, con el arranque de
  `LimitadoresSinContadorCompartidoTest.php` (`RefreshDatabase`, `RolesSeeder`, `Sleep::fake()`, `Notification::fake()`)
  y un ciudadano autenticado como lo hacen los tests existentes de `SolicitudController` (búscalos y reutiliza su
  fábrica/estado; si el middleware `restricciones` bloquea al usuario, prepara el usuario para que pase, sin
  desactivar el middleware):
  1. `las tres rutas restringidas llevan su throttle con prefijo propio`: para `solicitud.profesional`,
     `solicitud.homologacion` y `solicitud.extranjero`, `Route::getRoutes()->getByName($n)->gatherMiddleware()`
     contiene `throttle:30,1,solicitudes-restringidas` y también `restricciones`.
  2. `la petición 31 del minuto a una ruta restringida recibe 429`: 30 POST a `/solicitud/profesional` (la respuesta
     de negocio puede ser 302/422, da igual; ninguna 429) y la 31 responde 429.
  3. `el cupo de las restringidas no consume el de verificar licencia`: tras agotar las 30 de arriba, un GET a
     `/licencia/verificar/NO-EXISTE` responde 200.
- Rojo: los tres fallan hoy (1 por ausencia, 2 porque nunca llega 429, 3 puede pasar: si pasa en rojo, dilo en
  `reporte.md`; los otros dos deben fallar).
- Arreglo: el throttle entra al middleware del grupo, `Route::middleware(['restricciones', 'throttle:30,1,solicitudes-restringidas'])->group(…);`
  y se quita el `->middleware('throttle:30,1')` encadenado. Comentario de una línea explicando por qué va adentro.
- Barrido del mismo defecto: busca en `routes/*.php` otros `->group(...)` seguidos de `->middleware(` (cuidado:
  `Route::post(…, function () {…})->middleware(…)` en una ruta con closure SÍ es válido, no es un grupo). Lista en
  `reporte.md` lo que encontraste con archivo:línea; si hay otro grupo afectado, corrígelo igual y agrégale un caso al
  test 1.

Verificación (prefijo de entorno MariaDB copiado tal cual del primer comando de
`.superpowers/minimax/purgas-seguras/verificacion.txt`; si el contenedor `licencias-purgas-test-db` está detenido,
`docker start licencias-purgas-test-db`):

```bash
bash "$S/verificar.sh" throttle-restricciones 1 --rojo '<prefijo> php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Seguridad/ThrottleSolicitudesRestringidasTest.php --colors=never'
bash "$S/verificar.sh" throttle-restricciones 1 '<prefijo> php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Seguridad/ThrottleSolicitudesRestringidasTest.php tests/Feature/Seguridad/LimitadoresSinContadorCompartidoTest.php --colors=never'
bash "$S/verificar.sh" throttle-restricciones 1 '! git grep -nF "})->middleware('"'"'throttle:30,1'"'"');" -- routes'
```

Salida esperada: el rojo sale con exit ≠ 0 y fallan al menos los casos 1 y 2 por aserción; el verde pasa con exit 0
ejecutando todos los casos de ambos archivos; el `git grep` no encuentra nada (exit 0).

Commit: `fix(rutas): el tope de las solicitudes con restricciones legales entra al grupo y lleva contador propio`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" throttle-restricciones final '<comando>'`, todos con exit 0:

```bash
<prefijo> php -d memory_limit=1G ./vendor/bin/pest --colors=never
./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Salida esperada: Pest sin fallos (si uno ajeno falla por tiempo con la máquina cargada, repítelo y muestra que falla
igual en `origin/develop`), PHPStan `[OK] No errors`, Pint `passed`, escáneres 0 ALTO. Una línea al CHANGELOG.

## Fuera de alcance

- Cambiar el número (30/min) o la lógica de `VerificarRestriccionesLegales`.
- Reescribir `LimitadoresSinContadorCompartidoTest.php`.

PLAN_LISTO
