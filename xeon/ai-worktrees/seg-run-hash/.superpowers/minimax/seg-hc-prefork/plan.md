# seg-hc-prefork — los healthchecks de Horizon toleran la línea de comandos del maestro preforkeado

Rama `bugfix/healthcheck-horizon-prefork` desde `origin/develop` @ `20a1b68d`. (v2 del plan: el patrón admite `/usr/local/bin/php`, visto en el `ps` real del VPS.) Sin push (lo hace el arquitecto).

## Diagnóstico

- **Incidente del 30-nov.** Con `QUEUE_PREFORK=true`, el despliegue falló con «El contenedor seguridad-graneros-app-worker no llegó a healthy en 300 s» y se hizo rollback. Horizon sí corría («Horizon is running»).
- **Causa (observada por dev-ec en producción).** El maestro forkeado deja `/proc/<pid>/cmdline` = `php /app/artisan horizon` seguido de decenas de `\0` de relleno. `pgrep -f` une los argumentos con espacios, así que ve `php /app/artisan horizon` con espacios al final. Por eso los patrones anclados con `$` dan rc=1:
  - `worker` (heredado de `docker-compose.yml:158`, porque producción usa `-f docker-compose.yml -f docker-compose.prod.yml`, `.github/workflows/imagen.yml:426`): `pgrep -f 'artisan horizon$'`.
  - `worker-lento` (`docker-compose.prod.yml:180`): `pgrep -f '^php artisan horizon --environment=production-lento$'`. Este falla también porque el maestro preforkeado se muestra como `php /app/artisan horizon`: la ruta es absoluta y ya no lleva el `--environment=…`.
- `docs/DESPLIEGUE.md:798` afirma que «los healthchecks `pgrep -f 'artisan horizon$'` siguen valiendo: el maestro conserva su línea de comandos». Es falso con prefork.
- Hay que conservar lo que esos patrones evitan (`docker-compose.yml:148-156`, `docker-compose.prod.yml:170-177`):
  - el shell del propio chequeo (`/bin/sh -c pgrep -f …`);
  - `docker-init` (PID 1 con `init: true`) y el shell del entrypoint, cuyas líneas terminan igual que la del maestro;
  - los hijos `horizon:work` y `horizon:supervisor`, que van y vienen.
- **Dato real del VPS (30-nov, `ps -o pid,ppid,rss,args` con prefork):** el maestro del `worker` es `/usr/local/bin/php /app/artisan horizon` y el del `worker-lento` es `/usr/local/bin/php artisan horizon --environment=production-lento`; los hijos, `/usr/local/bin/php artisan horizon:supervisor …` y `… horizon:work …`; PID 1 de `worker-lento`, `/sbin/docker-init -- /app/docker/docker-entrypoint.prod.sh php artisan horizon --environment=production-lento`. Es decir: con prefork el binario aparece con su ruta absoluta y un `^php` a secas tampoco calzaría.
- `tests/Unit/ProcesosDeColaTest.php:84-96` solo exige que el test contenga `artisan horizon`; nada prueba el patrón contra líneas de comandos reales.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: son dos patrones de `pgrep` y un test.

## Tarea 1 — Un patrón único, anclado al inicio y tolerante al relleno, con test que lo cobra

1. **Los dos healthchecks** (`docker-compose.yml:158` del `worker` y `docker-compose.prod.yml:180` del `worker-lento`) pasan a usar el MISMO patrón (con `$$` para Compose):
   `pgrep -f '^(/usr/local/bin/)?php (/app/)?artisan horizon( --environment=[a-z-]+)? *$$' > /dev/null || exit 1`
   Se actualizan los comentarios de arriba de los dos healthchecks con el porqué: el `^(/usr/local/bin/)?php` excluye al shell del chequeo, a `docker-init` y al entrypoint; ` *$` tolera el relleno del maestro preforkeado; `horizon` seguido de espacio o fin excluye a `horizon:work` y `horizon:supervisor`. También hay que citar el incidente del 30-nov.
2. **Test nuevo** `tests/Unit/HealthcheckDeHorizonConPreforkTest.php` (Pest; usa `Symfony\Component\Yaml\Yaml`):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * El 30-nov, con QUEUE_PREFORK=true, el maestro de Horizon preforkeado dejó su
 * /proc/<pid>/cmdline como «php /app/artisan horizon» seguido de decenas de \0.
 * `pgrep -f` los ve como espacios, y los healthchecks anclados con `$` dieron
 * «unhealthy» con Horizon corriendo: el despliegue hizo rollback.
 * Se prueba el patrón tal como lo ejecuta pgrep (argumentos unidos con espacios;
 * ERE, que para este patrón coincide con PCRE).
 */
function patronDelHealthcheckDeHorizon(string $archivo, string $servicio): string
{
    $compose = Yaml::parseFile(base_path($archivo), Yaml::PARSE_CUSTOM_TAGS);
    $prueba = implode(' ', (array) $compose['services'][$servicio]['healthcheck']['test']);

    expect(preg_match("/pgrep -f '([^']+)'/", $prueba, $m))->toBe(1, "El healthcheck de {$servicio} ya no usa pgrep -f '…'.");

    return str_replace('$$', '$', $m[1]);
}

/** La línea que ve `pgrep -f`: argumentos de cmdline unidos por espacios. */
function lineaComoLaVePgrep(string ...$argumentos): string
{
    return implode(' ', $argumentos);
}

dataset('healthchecks de horizon', [
    'worker (docker-compose.yml)' => ['docker-compose.yml', 'worker'],
    'worker-lento (docker-compose.prod.yml)' => ['docker-compose.prod.yml', 'worker-lento'],
]);

it('encuentra al maestro de Horizon, con y sin prefork', function (string $archivo, string $servicio): void {
    $patron = '~'.patronDelHealthcheckDeHorizon($archivo, $servicio).'~';
    $relleno = array_fill(0, 40, '');

    foreach ([
        lineaComoLaVePgrep('php', '/app/artisan', 'horizon'),
        lineaComoLaVePgrep('php', 'artisan', 'horizon'),
        lineaComoLaVePgrep('php', 'artisan', 'horizon', '--environment=production-lento'),
        lineaComoLaVePgrep('php', '/app/artisan', 'horizon', ...$relleno),
        lineaComoLaVePgrep('php', '/app/artisan', 'horizon', '--environment=production-lento', ...$relleno),
        // Las líneas reales del VPS con prefork (30-nov):
        lineaComoLaVePgrep('/usr/local/bin/php', '/app/artisan', 'horizon', ...$relleno),
        lineaComoLaVePgrep('/usr/local/bin/php', 'artisan', 'horizon', '--environment=production-lento', ...$relleno),
        lineaComoLaVePgrep('/usr/local/bin/php', 'artisan', 'horizon', '--environment=production-lento'),
    ] as $linea) {
        expect(preg_match($patron, $linea))->toBe(1, "{$servicio}: no reconoce al maestro en «".rtrim($linea)."»");
    }
})->with('healthchecks de horizon');

it('no se engaña con el shell del chequeo, el init, el entrypoint ni los hijos', function (string $archivo, string $servicio): void {
    $crudo = patronDelHealthcheckDeHorizon($archivo, $servicio);
    $patron = '~'.$crudo.'~';

    foreach ([
        lineaComoLaVePgrep('/bin/sh', '-c', "pgrep -f '{$crudo}' > /dev/null || exit 1"),
        lineaComoLaVePgrep('/sbin/docker-init', '--', '/app/docker/docker-entrypoint.prod.sh', 'php', 'artisan', 'horizon', '--environment=production-lento'),
        lineaComoLaVePgrep('/bin/sh', '/app/docker/docker-entrypoint.prod.sh', 'php', 'artisan', 'horizon', '--environment=production-lento'),
        lineaComoLaVePgrep('php', '/app/artisan', 'horizon:work', 'redis', '--name=default'),
        lineaComoLaVePgrep('php', 'artisan', 'horizon:supervisor', 'seguridad-1:supervisor-1'),
        lineaComoLaVePgrep('php', '/app/artisan', 'schedule:work'),
        lineaComoLaVePgrep('/usr/local/bin/php', 'artisan', 'horizon:supervisor', 'worker-lento-T0GA:vision', 'redis', '--workers-name=default'),
        lineaComoLaVePgrep('/usr/local/bin/php', 'artisan', 'horizon:work', 'redis', '--name=default', '--supervisor=worker-lento-T0GA:vision'),
    ] as $linea) {
        expect(preg_match($patron, $linea))->toBe(0, "{$servicio}: declara sano por «{$linea}»");
    }
})->with('healthchecks de horizon');

it('los dos contenedores de cola usan el mismo patrón', function (): void {
    expect(patronDelHealthcheckDeHorizon('docker-compose.yml', 'worker'))
        ->toBe(patronDelHealthcheckDeHorizon('docker-compose.prod.yml', 'worker-lento'));
});
```

Verificación (desde la raíz del worktree):
- ANTES del cambio de los compose (rojo): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-hc-prefork 1 --rojo '~/bin/carga-segura seg-hcpf-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-hc-prefork tests/Unit/HealthcheckDeHorizonConPreforkTest.php'`.
- Después: el mismo comando sin `--rojo`, y `verificar.sh seg-hc-prefork 1 '~/bin/carga-segura seg-hcpf-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-hc-prefork tests/Unit/ProcesosDeColaTest.php tests/Unit/QueuePreforkContenedoresTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php'`.
- La prueba con `pgrep` real la hace dev-ec en el VPS tras el merge (fuera de alcance de este carril).

Commit: `fix(cola): los healthchecks de Horizon reconocen al maestro preforkeado (cmdline con relleno)`.

## Tarea 2 — La documentación dice la verdad

1. `docs/DESPLIEGUE.md:798`: reemplazar la línea por: «Los healthchecks de `worker` y `worker-lento` usan `pgrep -f '^(/usr/local/bin/)?php (/app/)?artisan horizon( --environment=[a-z-]+)? *$'`: con prefork, el maestro deja su línea como `php /app/artisan horizon` seguida de relleno, y el patrón viejo anclado con `$` lo daba por muerto (incidente del 2026-11-30, rollback del despliegue). Lo cobra `tests/Unit/HealthcheckDeHorizonConPreforkTest.php`.»
2. En la misma sección de `docs/DESPLIEGUE.md` («Workers preforkeados»), en «Verificar después de encender», agregar un paso: «Comprobar `docker inspect --format '{{.State.Health.Status}}'` de `seguridad-graneros-app-worker` y `seguridad-graneros-app-worker-lento`: los dos `healthy`.»
3. `CHANGELOG.md`, en «Sin publicar», sección de correcciones (o la que use el archivo para arreglos): «**Los healthchecks de Horizon reconocen al maestro preforkeado.** Con `QUEUE_PREFORK=true` el maestro deja su línea de comandos con relleno y sin el `--environment`; los patrones anclados con `$` lo daban por muerto y el despliegue del 30-nov hizo rollback. Ahora los dos contenedores de cola usan un patrón anclado al inicio y tolerante al relleno (`tests/Unit/HealthcheckDeHorizonConPreforkTest.php`).»

Verificación: `verificar.sh seg-hc-prefork 2 '~/bin/carga-segura seg-hcpf-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-hc-prefork tests/Feature/DocumentacionAlDiaTest.php tests/Unit/QueuePreforkRunbookDeEncendidoTest.php'`.
Commit: `docs: los healthchecks de Horizon con prefork y su verificación tras encender`.

## Verificación final

`verificar.sh seg-hc-prefork final` con:
- los tests de las dos tareas, en un solo comando con todas las rutas;
- `~/bin/carga-segura seg-hcpf-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G`;
- `red-team-fuzzer .`;
- `universal-pattern-detector --with-semgrep .`.

Si no hay vendor, antes: `~/bin/carga-segura seg-hcpf-install -- composer install --no-interaction`.

## Fuera de alcance

- Por qué la memoria no bajó con prefork (749/570 MiB): se diagnostica aparte con `queue-prefork:doctor` y `ps` en el VPS.
- El valor de `QUEUE_PREFORK` en los secretos, el paquete `tevkert/queue-prefork`, `supervisord.conf` y el entrypoint.
- Push, PR y merge.

## Crítica del plan

Arreglo acotado de dos patrones con test de comportamiento del patrón. El test no ejecuta `pgrep` real: simula su forma de unir argumentos. La prueba real queda para el VPS, después del merge.

PLAN_LISTO
