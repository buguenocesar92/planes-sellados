# Compuerta de entrega apagada (10-dic, arquitecto Opus)

revision-1 pidió CAMBIOS solo por la compuerta mecánica: `ci-github.sh` (tarea final) salió 1.
El único check rojo de PR #212 es «Pint + Pest», y cae en el paso 14 «Auditoría de dependencias (composer audit)»:
20 advisories en 4 paquetes (guzzlehttp/guzzle <7.17.4, laravel/framework <13.46.0, ...) publicados el 7-9 dic.
La rama no toca composer.json/composer.lock (diff = desplegar.yml + un test Unit): el rojo es previo y afecta a develop.
Pint y PHPStan nivel 8 pasaron en CI; Pest quedó *skipped* por el fallo del audit. La suite focal (57 tests) pasó en local.
Se repite `revisar` con ARQ_COMPUERTA_ENTREGA=0 para el juicio de fondo. La PR #212 queda abierta sin merge
(zona CI/despliegue) y el rojo del audit se reporta: hay que subir laravel/framework a >=13.46 y guzzle en develop.
