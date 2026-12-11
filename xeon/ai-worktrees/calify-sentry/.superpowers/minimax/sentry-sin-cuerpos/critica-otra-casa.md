revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-06T20:13:37-03:00 contexto: git archive HEAD 2781858 + .superpowers/minimax/sentry-sin-cuerpos/plan.md
---
Las cuatro correcciones de la ronda anterior son coherentes y están bien cubiertas en las pruebas (plegado UTF-8 con `/iu`, pares `[literal, marcador]` en `tapar()`, `Scope::setUser` con arreglo y ejercicio del correo del usuario en el test de literales). Todas las citas `archivo:línea` del repositorio (`bootstrap/app.php:181-187`, `config/logging.php:19`, `config/database.php:24-28`, `app/Providers/AppServiceProvider.php:72`, `docker/php-seguridad.ini:34`, `phpstan.neon:19-21`, `CHANGELOG.md:10`) coinciden con el código actual y los comandos de verificación cumplen las restricciones de `tools/dev/test-aislado.sh` y de `verificar.sh`.

Solo quedan dos observaciones menores de forma:

1. [FORMA] [plan.md](file:///home/cesar/.cache/agy1.sThx8G/.superpowers/minimax/sentry-sin-cuerpos/plan.md#L591): en la limpieza de `QueryException` se indica `stripos` para buscar bindings en excepciones envolventes, que —al igual que `str_ireplace`— solo pliega ASCII. Para ser coherente con el soporte UTF-8 de [plan.md](file:///home/cesar/.cache/agy1.sThx8G/.superpowers/minimax/sentry-sin-cuerpos/plan.md#L585), cambiar `stripos` por `mb_stripos` (no cambia ninguna prueba actual, pero evita que un binding con tilde o `ñ` en mayúsculas/minúsculas distintas quede fuera de la reescritura).
2. [FORMA] [plan.md](file:///home/cesar/.cache/agy1.sThx8G/.superpowers/minimax/sentry-sin-cuerpos/plan.md#L583): `rutaSegura()` invoca `tapar()` sobre cada segmento decodificado sin precisar si le pasa `$literales`; pasar `$literales` a esa llamada (`tapar($decodificado, $literales)`) cubre también un `username` o `name` en minúsculas que aparezca en el path de la URL.

CRITICA: OK
--- rc=0
