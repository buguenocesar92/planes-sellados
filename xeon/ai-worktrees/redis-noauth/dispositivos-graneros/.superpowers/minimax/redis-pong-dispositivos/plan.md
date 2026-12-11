# Plan: healthcheck de Redis debe exigir PONG (dispositivos-graneros)

## Diagnóstico

- `docker-compose.prod.yml:193` y `docker-compose.yml:213`: el `healthcheck.test` de `redis` termina en
  `redis-cli --user healthcheck ping` sin comprobar la respuesta.
- `redis-cli` sale con 0 aunque Redis responda `NOAUTH` o `WRONGPASS` (error de autenticación en la respuesta, no
  en el código de salida). Con ACL activo, la sonda marca `healthy` sin autenticar.
- Verificado con `docker compose --env-file .env.example -f docker-compose.yml -f docker-compose.prod.yml config`
  (placeholders, sin tocar contenedores): la configuración EFECTIVA de producción conserva la sonda sin PONG.
  El compose base también lleva ACL (`redis_acl`) y el mismo comando, así que el arreglo va en ambos.
- Test existente que cubre la sonda en ambos compose: `tests/Unit/RedisEndurecidoTest.php`, prueba
  «el healthcheck de redis saca la contraseña del secreto y usa el usuario que solo hace PING» (con `->with`
  sobre `docker-compose.yml` y `docker-compose.yml + docker-compose.prod.yml`). Hoy no exige PONG.

## Patrones de diseño (Refactoring Guru)

No aplica un patrón formal: es un cambio de una línea de comando en dos YAML. Se usa fail-closed (la sonda solo
pasa con la respuesta esperada, no con el código de salida de la herramienta).

## Tarea 1: la sonda de redis exige PONG en ambos compose

### Test de aceptación (escribir primero, debe fallar con el compose actual)

En `tests/Unit/RedisEndurecidoTest.php`, dentro de la prueba
«el healthcheck de redis saca la contraseña del secreto y usa el usuario que solo hace PING», añadir a la cadena
de `expect($sonda)` (antes del `;`):

```php
            // redis-cli sale con 0 aunque Redis conteste NOAUTH/WRONGPASS: la sonda solo pasa si la respuesta es PONG.
            ->and($sonda)->toMatch('/ping \| grep -q PONG$/')
```

Debe quedar en rojo en las dos variantes del dataset (`docker-compose.yml` y `docker-compose.yml + docker-compose.prod.yml`).

### Cambio mínimo (después del rojo)

En `docker-compose.yml` (línea 213) y `docker-compose.prod.yml` (línea 193), en el string del `test:`, cambiar
exactamente:

- de: `redis-cli --user healthcheck ping"]`
- a:  `redis-cli --user healthcheck ping | grep -q PONG"]`

No tocar nada más de esas líneas ni de los comentarios previos. Opcional: una línea de comentario encima de `test:`
que diga que `grep -q PONG` exige la respuesta y no el código de salida de `redis-cli`.

### Verificación

Comando: `./vendor/bin/pest tests/Unit/RedisEndurecidoTest.php`

Criterio: el archivo completo en verde (las pruebas de ACL/secretos existentes siguen pasando), y la prueba
del healthcheck pasa en ambas variantes. Antes del cambio, la misma prueba falla en ambas variantes.

Nota de entorno: el worktree no trae `vendor/`. Se usa un enlace simbólico al `vendor/` del checkout principal
(`ln -s ~/Dev/muni/dispositivos-graneros/vendor vendor`); está ignorado por git (`/vendor`).

### Commit

`git commit --only -- docker-compose.yml docker-compose.prod.yml tests/Unit/RedisEndurecidoTest.php`
con mensaje en español que explique el porqué (redis-cli sale con 0 ante NOAUTH/WRONGPASS; la sonda marcaba healthy
sin autenticar).

## Fuera de alcance

- No tocar contenedores en ejecución, no relanzar CI, no hacer deploy, no merge a develop ni a main.
- No cambiar el ACL, el `redis.conf`, el usuario `healthcheck`, ni la forma de leer la contraseña del secreto.
- No tocar `RedisAclTest.php` ni `DockerComposeProduccionTest.php`.
- No crear test nuevo: se extiende el existente.

PLAN_LISTO
