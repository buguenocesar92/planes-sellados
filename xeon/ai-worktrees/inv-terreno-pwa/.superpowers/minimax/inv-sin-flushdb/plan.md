# Plan: el despliegue no vacía Redis con FLUSHDB

## Diagnóstico

El primer despliegue a producción (run 47315115257, commit f310de1) levantó todo, migró y compiló las cachés, y falló en el paso 5 de `.github/workflows/desplegar.yml:817`:

```
php artisan cache:clear
NOPERM User app has no permissions to run the 'flushdb' command
```

- `cache:clear` con el almacén Redis llama a `FLUSHDB`. El ACL de producción (`desplegar.yml:389`, `docs/redis-acl.md:34` y `:151`) niega `-@dangerous` a propósito, y `FLUSHDB` está en esa categoría. `tests/Unit/RedisConAclTest.php:486` y `:512` fijan esa regla: todas las denegaciones van después de los permisos. El ACL es correcto y NO se toca.
- La vuelta atrás repite el mismo comando (`desplegar.yml:586`), así que una vuelta atrás real también fallaría.
- El paso existe para que no sobreviva HTML viejo (README-despliegue.md, «Qué hace el despliegue», punto 7). La única caché de la app que depende del código desplegado es el sitemap (`app/Http/Controllers/Sitio/BuscadoresController.php:46`, `Cache::remember('sitio:sitemap', 3600, …)`). El resto son códigos MFA, candados, idempotencia y conteos con TTL propio, que un `FLUSHDB` borraría sin motivo: cortaría segundos factores en curso y soltaría candados.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: es cambiar un comando del guion de despliegue por otro más acotado.

## Tarea 1

Archivos:
- `.github/workflows/desplegar.yml`
- `tests/Feature/DespliegueVuelveAtrasTest.php`
- `README-despliegue.md` (solo el punto 7 de «Qué hace el despliegue, en orden»)

Cambios exactos:

1. En `desplegar.yml`, las DOS apariciones de `php artisan cache:clear` (vuelta atrás, línea 586, y paso 5, línea 817) pasan a:
   ```
   php artisan cache:forget sitio:sitemap
   ```
   con el mismo prefijo `$COMPOSE exec -T --user www-data app`. Sobre el paso 5, reemplazar el comentario por uno que diga: el ACL de Redis niega FLUSHDB (`-@dangerous`, docs/redis-acl.md), así que no se vacía la caché entera; se borra solo la caché que depende del código (el sitemap) y cualquier caché nueva de HTML se agrega aquí con su clave.
2. En `tests/Feature/DespliegueVuelveAtrasTest.php`:
   - línea 249: `->and($despuesDeVolver)->toContain('cache:forget sitio:sitemap')`
   - línea 260: la fila del dataset pasa a `'cache:forget tras levantar' => ['APP_IMAGE=\S+:'.DESPLIEGUE_SHA_NUEVO.' .*cache:forget', false],`
   - agregar al final del archivo este test, completo:

```php
it('el despliegue nunca vacía Redis entero: el ACL de producción niega FLUSHDB', function () {
    $guion = guionDelPasoDeDespliegue();

    expect($guion)
        ->not->toContain('cache:clear')
        ->not->toContain('optimize:clear')
        ->not->toMatch('/flushdb|flushall/i')
        ->and(substr_count($guion, 'cache:forget sitio:sitemap'))->toBe(2);
});
```

3. En `README-despliegue.md`, el punto 7 pasa a decir que se borra la caché del sitemap (`cache:forget sitio:sitemap`) y no la caché entera, porque el ACL de Redis niega `FLUSHDB` y vaciarla borraría también códigos MFA en curso y candados.

Comando de verificación (rojo antes del cambio, verde después):

```
~/bin/carga-segura inv-flushdb -- /home/cesar/ai-worktrees/.herramientas/inv-flushdb-pest.sh tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/ReadmeDeDespliegueDeLaIslaTest.php tests/Feature/DespliegueMaterializaSecretosTest.php tests/Feature/HigieneDeDespliegueTest.php
```

Salida esperada en verde: todos pasan, ninguno omitido.

Criterios de aceptación:
- Ni una sola `cache:clear` en `desplegar.yml`; dos `cache:forget sitio:sitemap`.
- El ACL (`desplegar.yml:389`, `docs/redis-acl.md`) y `tests/Unit/RedisConAclTest.php` quedan idénticos.
- Los tests de vuelta atrás siguen cubriendo el fallo de ese paso.

## Cierre

```
~/bin/carga-segura inv-flushdb -- bash -c "./vendor/bin/pint --test tests/Feature/DespliegueVuelveAtrasTest.php && ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"
```

## Fuera de alcance

- Tocar el ACL de Redis, `docs/redis-acl.md`, `docker/redis/*` o `app/Console/Commands/CleanData.php`.
- No usar Docker; no subir CARGA_MAX; `verificacion.txt` es de solo anexar.

## Crítica del plan

Sellado con ARQ_CRITICA_PLAN=0: agy (Gemini) sin sesión el 4-dic; excepción autorizada por CEREBRO. La revisión la cubren Codex (revisar) y Opus (confirmar).

PLAN_LISTO
