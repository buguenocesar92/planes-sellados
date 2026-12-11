Eres el constructor. Worktree: /home/cesar/ai-worktrees/php86-base/scaffold-laravel-filament-pwa (rama
feature/php86-base-20261128, repo muni-graneros/scaffold-laravel-filament-pwa). Ya se fusionó origin/develop
(Laravel 13.44.1 + Filament 5.12) en la rama, sin conflictos. Español; commits en español, SIN atribución a IA.

Tarea (cierre previsto en el plan .superpowers/minimax/php86-base/plan.md, línea 19 y Tarea 4):

1. Regenera composer.lock SOLO para predis: `composer update predis/predis --no-scripts --no-interaction`
   (composer.json ya trae "predis/predis": "^3.8"). No subas ninguna otra dependencia: comprueba con
   `git diff composer.lock` que solo entra predis (y el content-hash). Si composer pide credenciales para los
   paquetes privados, usa la cuenta muni-graneros de `gh` por variable de entorno, sin imprimir el token ni
   escribirlo en disco.
2. `composer install --no-interaction` y corre, siempre por `~/bin/carga-segura php86-verif -- <cmd>`:
   `./vendor/bin/pest tests/Feature/RedisConPredisTest.php tests/Feature/ImagenBaseTest.php tests/Feature/EnvExampleCompletoTest.php`,
   luego `./vendor/bin/pest` completo y `./vendor/bin/phpstan analyse --memory-limit=2G`. Reporta conteos reales.
   Si algo falla por el merge de develop, corrígelo con el cambio mínimo y su test.
3. Commit del lock con `git commit --only -m "Regenera composer.lock con predis tras traer Laravel 13.44.1 y Filament 5.12" -- composer.lock`
   (otros archivos que hayas debido tocar, en commits aparte).
4. Publica la rama en origin con keepalive de SSH (`ServerAliveInterval=15`). Si el hook de pre-push falla,
   diagnostica y corrige la causa; no lo saltes ni toques los hooks del repo.
5. Abre el PR hacia develop con `gh pr create` usando el token de la cuenta muni-graneros (por nombre de cuenta,
   nunca cambiando la cuenta activa). Título: «Imagen base con variante PHP 8.6 y Redis por predis». Cuerpo: resumen
   (tres variantes 8.4/8.5/8.6, FrankenPHP 1.14.0 en 8.6 sin phpredis, predis como cliente, Doctor, tests).
   Sin texto de atribución a IA. NO fusiones el PR. No leas archivos .env.

Responde en ≤8 líneas: diff del lock (paquetes), conteo de tests y phpstan, sha publicado, número de PR, pendientes.
