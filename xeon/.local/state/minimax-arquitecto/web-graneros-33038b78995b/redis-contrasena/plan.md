# Plan: exigir contraseña a Redis en paginaweb-graneros (isla app-web)

Rama: `bugfix/claude-redis-contrasena` (desde `origin/develop`). Laravel 13, Filament 5, Pest 4, PHPStan nivel 8, Pint.

## Convenciones

- Los tests corren en el contenedor `app` contra `sistema_test` (ver `Makefile`). Desde un worktree: `tools/dev/test-aislado.sh <nombre>`.
- TDD obligatorio por tarea: (1) test, (2) rojo por la razón indicada, (3) implementación, (4) verde, (5) PHPStan y Pint.
- Español en nombres, docblocks y tests. Nunca pongas la contraseña en un literal del repo.
- Salida verde esperada: `Tests:  N passed (M assertions)` sin `failed`.

## Diagnóstico

**El Redis de la isla app-web corre sin autenticación y guarda las sesiones de la app pública.**

- `docker-compose.prod.yml` y `docker-compose.yml` de este repo **no declaran `requirepass` ni `REDIS_PASSWORD`** en ningún servicio: `git show origin/main:docker-compose.prod.yml | grep -c requirepass` → **0** (igual en `origin/develop`).
- La app y el worker reciben `REDIS_HOST=redis` pero ninguna credencial → Laravel abre sesión, cache y cola **sin AUTH**.
- En la isla: `docker exec web-graneros-app-redis sh -c 'unset REDISCLI_AUTH REDIS_PASSWORD; redis-cli ping'` → **PONG** (Redis 7.4.12). No hay puerto publicado al host (`docker port` vacío) y Caddy no proxea Redis: el vector es **lateral intra-isla** (app, worker, mariadb y redis comparten `repo_web-graneros_network`), con **374 claves vivas** (db0 186 + db1 188) de sesión/cache/cola.
  - Ojo al medir: `docker exec … redis-cli ping` **sin** `unset REDISCLI_AUTH REDIS_PASSWORD` da un falso negativo (el `redis-cli` se auto-autentica con la variable del entorno del contenedor y responde PONG). El protocolo de la medición correcta es el del `unset`.
- **El secreto ya existe**: `secretos-graneros/web-graneros/produccion.enc.env` (cifrado con SOPS+age) **ya declara `REDIS_PASSWORD`**, y `secretos-graneros/bin/materializar.sh:51-72` lo escribe en el `.env` y el `.env.host` que la isla monta. **No hay que generar, cifrar ni rotar nada**: hay que cablearlo.
- **Patrón de referencia, ya en producción**: `atencionvecino` (`origin/main:docker-compose.yml`, servicio `redis:`) arma un `redis.conf` temporal **dentro** del contenedor (`umask 077`) con `requirepass` leído del entorno, y **no** pasa la contraseña en los argumentos del proceso (quedaría en `ps` y `/proc/*/cmdline`); `dispositivos-graneros` además tiene la sonda con el usuario `healthcheck` del ACL. El servicio redis **no** lleva `environment:` con la contraseña: se lee del secreto montado.
- **Riesgo operativo**: si el compose exige la clave y el `.env` materializado no la trae, la app no autentica, el healthcheck falla y el deploy **revierte solo** (rollback automático). Por eso el test tiene que comprobar que la credencial **viaja desde el secreto**, nunca desde un literal.

## Tarea 1 — el servicio redis exige contraseña

Archivos: `docker-compose.yml` (servicio `redis:`), `docker-compose.prod.yml` (lo que corresponda).

Test primero (Pest, `tests/Feature/`), que lee el compose como texto y falla hoy:

```php
it('redis exige contraseña y la contraseña no viaja en los argumentos del proceso', function () {
    $base = (string) file_get_contents(base_path('docker-compose.yml'));
    $prod = (string) file_get_contents(base_path('docker-compose.prod.yml'));

    foreach ([$base, $prod] as $compose) {
        expect($compose)->toContain('requirepass');
        // La clave no puede ir en el argv: `ps` y /proc/*/cmdline la leerían.
        expect($compose)->not->toMatch('/redis-server[^\n]*--requirepass/');
    }

    // El servicio redis no lleva la contraseña en su `environment:`.
    expect($compose)->not->toMatch('/redis:[\s\S]{0,800}environment:[\s\S]{0,400}REDIS_PASSWORD/');
});
```

Luego implementa: el servicio `redis:` genera su configuración temporal con `umask 077` y `requirepass` leído del secreto, siguiendo el patrón de `atencionvecino` (copia los comentarios que explican por qué la clave **no** va en el argv). La app y el worker reciben la credencial **desde el `.env` materializado** (`REDIS_PASSWORD`), no desde un literal.

Criterio de aceptación: el test queda verde; `docker compose config` renderiza sin error y **no** imprime la contraseña en la salida.

## Tarea 2 — la app y el worker autentican contra Redis

Test primero: un test que compruebe que **ambos** servicios (app y worker) reciben `REDIS_PASSWORD` desde el entorno (que es el `.env` montado), y que la configuración de Laravel usa `REDIS_PASSWORD` (misma clave que `config/database.php`).

Criterio de aceptación: verde; y con `REDIS_PASSWORD` ausente del entorno, el compose **falla** al renderizar (`:?`) en vez de levantar Redis abierto.

## Tarea 3 — candado: el compose no puede volver a abrir Redis

Test primero: un test que falle si alguien vuelve a quitar el `requirepass` o mueve la contraseña a un literal. Es el que evita la regresión en el próximo deploy.

Criterio de aceptación: verde y el test **detecta** el defecto si se revierte el cambio (compruébalo revirtiéndolo en local y vuelva a verde).

## Tarea 4 — verificación

Comandos (con la salida en `.superpowers/minimax/redis-contrasena/verificacion.txt`):

```
docker compose config >/dev/null && echo "compose ok"
vendor/bin/pest tests/Feature/RedisConContrasenaTest.php
vendor/bin/phpstan analyse --memory-limit=2G --no-progress
vendor/bin/pint --test
```

## Fuera de alcance

- **No** generar, cifrar ni rotar el secreto: `REDIS_PASSWORD` ya existe en `secretos-graneros/web-graneros/produccion.enc.env`.
- **No** tocar el frente Redis paralelo (PRs de `licencias-graneros` #127/#129 y `dispositivos-graneros` #89).
- **No** migrar, **no** desplegar y **no** materializar el secreto en la isla: eso lo hace el coordinador (el despliegue tiene rollback automático, pero el orden lo marca él: primero el secreto materializado, después el código).
- **No** tocar `public/storage`, `public/assets`, `public/uploads`, `public/docs/docs` (enlaces simbólicos de `storage:link`).
- **No** cambiar `REDIS_PASSWORD=null` del compose base de desarrollo: el compose de desarrollo puede seguir sin clave; lo que se exige es el de producción.

PLAN_LISTO
