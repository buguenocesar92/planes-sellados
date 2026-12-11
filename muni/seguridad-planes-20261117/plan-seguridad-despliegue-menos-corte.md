# Plan: Seguridad — despliegue con menos corte (una sola recreación de worker y Reverb, drenado real, migración pegada al cambio, corte medido y sala que reconcilia siempre)

Slug: `despliegue-menos-corte`. Base: `<<BASE>>` (la punta de `develop` después del release del 17-11-2026). Se construye en una rama nueva que parte de ese commit. Diseño de origen: `diseno-despliegue-sin-corte-y-ensayo.md`, etapas 0, 1 y 4. No hay ambiente de ensayo ni recursos nuevos: todo lo de este plan se prueba con tests del repo que ejecutan el guion real del workflow con dobles, y con un guion de comprobación para el primer despliegue real.

## Diagnóstico

Leído en `release/claude-integracion-20261117` (`590f2123`), en el VPS (`caddy version` → v2.11.4) y en las corridas de `imagen.yml`. Todas las rutas son del repo salvo indicación.

### A. El worker y Reverb se reinician dos veces por despliegue

- `.github/workflows/imagen.yml:777-786`: `SERVICIOS_A_RECREAR="app worker reverb"` y `up -d --force-recreate`: los tres se destruyen y se crean a la vez.
- `.github/workflows/imagen.yml:795`: un `up -d` SIN nombres de servicio. Hoy no hace daño porque los tres ya se recrearon; el día que alguno no se recree en el paso anterior, este `up` lo recrea igual (su imagen cambió).
- `.github/workflows/imagen.yml:844-847`: unos 35 s después, `$COMPOSE restart worker reverb`. Segundo corte de WebSocket y segundo corte de cola. El comentario lo justifica con «mantienen el código en memoria», pero acababan de arrancar con la imagen nueva. Lo único que cambió entre medio son los permisos y los catálogos (`:808-839`), que un worker ya arrancado puede tener en memoria.
- Reverb se recrea SIEMPRE, aunque la entrega solo traiga vistas, JS, tests o documentación. En `app/` nada corre dentro del proceso de Reverb (las coincidencias de «reverb» en `app/` son configuración de cliente, salud y la prueba de carga); lo que ese proceso carga es `vendor/`, `config/`, `bootstrap/`, los proveedores y el `.env`.

### B. `stopwaitsecs=3600` no protege a nadie

- `docker/supervisord.conf:26-37`: Horizon con `stopwaitsecs=3600` «para no matar a media entrega un aviso de pánico».
- `docker-compose.prod.yml:83-113` (servicio `worker`) y `docker-compose.yml:120-171`: ninguno declara `stop_grace_period`. Docker manda SIGKILL a los 10 s. El 16-11 recrear el worker tardó 11,1 s.
- `config/horizon.php:266`, `:292`, `:310`, `:330`: los trabajos tienen `timeout` de 60, 300, 300 y 90 s; `config/horizon.php:202`: `fast_termination` en `false` (Horizon espera a sus trabajadores).
- En producción el worker corre `docker-entrypoint.prod.sh` con argumento, que termina en `exec su-exec www-data supervisord …` (`docker/docker-entrypoint.prod.sh:49-52`): supervisord es el PID 1, recibe el SIGTERM de Docker y se lo pasa a Horizon. La cadena de drenado ya existe; solo falta el plazo.
- `.github/workflows/imagen.yml:259`: `timeout-minutes: 20`. El 16-11 el paso tardó 906 s. Con un drenado de hasta 330 s no alcanza, y un job cortado por tiempo no vuelve atrás.

### C. La sala no reconcilia tras un corte corto

- `resources/js/consola/sala/echo.ts:170` (`observarConexion`, `plazoMs = 10_000`) y `:198-225`: `caido` solo se emite tras 10 s seguidos sin `connected`.
- `resources/js/consola/sala/useSalaEnVivo.ts:294-309`: solo se despacha `reconciliar` si `estuvoCaida || ultima === 'caido'`. Un corte de menos de 10 s (el de un despliegue: 5 a 18 s medidos, y la mayoría bajo 10) reconecta sin pedir el estado: lo emitido en el hueco se pierde hasta el siguiente evento.
- Lo que pide al reconciliar ya existe: `despachar({ tipo: 'reconciliar' })` → `alPedirReconciliar()` (`useSalaEnVivo.ts:226-249`) → `GET urlDeEstado` (`/consola/sala/estado`) con rebote de 2 s (`REBOTE_MS`, `:23`). No hace falta endpoint nuevo.
- Test existente que debe seguir en verde: `resources/js/consola/sala/useSalaEnVivo.test.tsx:384-405`.

### D. El código viejo corre largo rato sobre el esquema ya migrado

- `.github/workflows/imagen.yml:737-761`: `migrate:status` y, si corresponde, `migrate --force`.
- `.github/workflows/imagen.yml:763-770`: DESPUÉS, `$COMPOSE build transcriptor vision` (3 a 5 s con caché; 13 min 24 s el 16-11).
- Run 43935110648: migró a las 19:08:57 y la versión nueva sirvió desde las 19:22:46: 13 min 49 s de versión anterior sobre esquema nuevo. Y si el despliegue falla, la vuelta atrás devuelve el código pero no el esquema (`:627-629`).
- `database/migrations/`: 89 archivos; 5 traen en `up()` algo que rompe a la versión anterior (`->change()`, `Schema::rename`, `dropColumn`, `renameColumn`): `2026_07_30_194000_…`, `2026_07_30_195000_…`, `2026_09_17_120000_…`, `2026_09_30_120000_…`, `2026_10_16_120000_…`. Ya están aplicadas. No hay ningún candado que impida la sexta.

### E. Sin el contenedor, Caddy contesta 502 al instante

- VPS, `/etc/caddy/Caddyfile:255` (`reverse_proxy 127.0.0.1:8051 {`, ruta `@reverb`) y `:270` (`reverse_proxy 127.0.0.1:8050 {`): un upstream, sin reintento. El mismo archivo ya usa `lb_try_duration 30s` / `lb_try_interval 250ms` en otro sitio (`:45-46`, upstream `127.0.0.1:8010`).
- Sintaxis comprobada contra el Caddy instalado (v2.11.4), en solo lectura: el archivo con las cuatro líneas agregadas pasa `caddy adapt` y produce `load_balancing: {try_duration: 10s|30s, try_interval: 250ms}` en los dos upstreams de Seguridad.
- El repo no describe ese bloque en ningún test; `docs/DESPLIEGUE.md` solo lo menciona. El Caddyfile se edita a mano como root: NO es trabajo del constructor (ver «Pasos manuales del arquitecto» al final).

### F. Nadie mide el corte

- `/var/log/caddy/seguridad.log`: 0 peticiones en las cuatro ventanas de despliegue revisadas. El corte (13 a 37 s por `docker inspect`) no aparece en ningún registro.
- El paso ya escribe en `$GITHUB_STEP_SUMMARY` (`imagen.yml:486-488`) y ya tiene la URL de salud (`URL_SALUD`, `:549`).

### Con qué se prueba sin producción

- `tests/Feature/DespliegueVuelveAtrasTest.php:55-157`: `desplegarConDoblesDeDocker()` ejecuta el guion REAL del paso «Desplegar y verificar» con `docker`, `git`, `curl` y `sleep` falsos y anota cada llamada en una bitácora. Este plan lo extiende; no inventa otro arnés.
- `tests/Unit/WorkflowDeDespliegueTest.php`, `tests/Unit/MemLimitProduccionTest.php`, `tests/Unit/ProcesosDeColaTest.php`: el patrón de los candados que leen YAML, compose y supervisord.
- El guion nuevo de este plan se ensayó fuera del repo con esos mismos dobles (30 escenarios: sano, con y sin migración, Reverb intacto, cambio de clave de Redis, cada fallo con su vuelta atrás) y pasó `bash -n`; `actionlint` y `shellcheck` no reportan nada nuevo. Pest no se corrió: los tests de abajo se copian tal cual y, si uno falla, el defecto está en la implementación.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Los tests de PHP se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>`. Nunca `php artisan test` directo. El worktree necesita su `vendor/` y, para la Tarea 4, su `node_modules/` (`npm ci`).
- Cada verificación se registra con `bash "$S/verificar.sh" despliegue-menos-corte <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests se copian TAL CUAL. No se edita un test para que pase.
- No se lee ni se modifica `.env`. No se toca `vendor/` ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nunca `->skip()` nuevo ni `->todo()` (los `->skip(fn () => sinBashParaElDespliegue(), …)` de los tests de abajo son el patrón del archivo y se conservan).
- Nada de este plan se ejecuta contra el VPS, GitHub ni Docker de producción: ni `ssh`, ni `gh`, ni `docker compose` de la isla.
- Commits: uno por tarea, en español, Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Si algo del plan resulta imposible, se escribe `.superpowers/minimax/despliegue-menos-corte/bloqueo.md` con el error literal y se detiene esa tarea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: son un reordenamiento de pasos dentro de un guion bash que ya existe, una clave de Compose, una condición más en un `useEffect` y dos tests candado; no hay tres casos concretos ni un acoplamiento probado que un patrón resuelva. Sacar el guion a una clase «Estrategia de despliegue» sería reescribir, sin ensayo, 480 líneas que hoy están probadas.

## Tarea 1: el worker tiene plazo real para terminar su trabajo (`stop_grace_period`) y el job alcanza a esperarlo

**Archivos:**

- Nuevo: `tests/Unit/DrenadoDelWorkerAlDesplegarTest.php`
- Modificar: `docker-compose.prod.yml` (solo el servicio `worker`)
- Modificar: `.github/workflows/imagen.yml` (solo `timeout-minutes` del job `desplegar`)

**Paso 1 — el test, completo (crear `tests/Unit/DrenadoDelWorkerAlDesplegarTest.php`):**

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * El worker tiene tiempo real para terminar el trabajo en curso cuando un
 * despliegue lo recrea.
 *
 * `docker/supervisord.conf` declara `stopwaitsecs=3600` para que Horizon no
 * muera «a media entrega de un aviso de pánico». Ese plazo nunca protegió nada:
 * quien detiene el contenedor es Docker, y sin `stop_grace_period` Docker manda
 * SIGKILL a los 10 segundos, pase lo que pase adentro (el 16-11-2026 recrear el
 * worker tardó 11,1 s: llegó al SIGKILL). El plazo que manda es el de Compose.
 *
 * Tres números tienen que cuadrar, y este archivo los ata:
 *
 *  - `stop_grace_period` del worker cubre el trabajo más largo de la cola
 *    (`timeout` de config/horizon.php) con margen;
 *  - supervisord espera al menos lo mismo (si esperara menos, mataría él);
 *  - el job de despliegue dura lo suficiente para esperar ese drenado y,
 *    si hace falta, volver atrás.
 */
function segundosDeCompose(string $duracion): int
{
    if (preg_match('/^(?:(\d+)m)?(?:(\d+)s)?$/', trim($duracion), $partes) !== 1 || trim($duracion) === '') {
        throw new RuntimeException("duración de Compose no reconocida: «{$duracion}»");
    }

    return ((int) ($partes[1] ?? 0)) * 60 + (int) ($partes[2] ?? 0);
}

function graciaDelWorkerEnProduccion(): int
{
    $produccion = Yaml::parseFile(dirname(__DIR__, 2).'/docker-compose.prod.yml', Yaml::PARSE_CUSTOM_TAGS);

    return segundosDeCompose((string) ($produccion['services']['worker']['stop_grace_period'] ?? ''));
}

function trabajoMasLargoDeLaCola(): int
{
    preg_match_all("/'timeout'\s*=>\s*(\d+)/", (string) file_get_contents(dirname(__DIR__, 2).'/config/horizon.php'), $hallados);

    return max(array_map(intval(...), $hallados[1]));
}

it('el worker de producción declara cuánto espera Docker antes de matarlo', function (): void {
    $produccion = Yaml::parseFile(dirname(__DIR__, 2).'/docker-compose.prod.yml', Yaml::PARSE_CUSTOM_TAGS);

    expect($produccion['services']['worker'] ?? [])->toHaveKey('stop_grace_period');
});

it('el plazo cubre el trabajo más largo de la cola, con medio minuto de margen', function (): void {
    expect(trabajoMasLargoDeLaCola())->toBeGreaterThanOrEqual(300)
        ->and(graciaDelWorkerEnProduccion())->toBeGreaterThanOrEqual(trabajoMasLargoDeLaCola() + 30);
});

it('el plazo tiene techo: un worker colgado no deja el despliegue esperando sin fin', function (): void {
    expect(graciaDelWorkerEnProduccion())->toBeLessThanOrEqual(600);
});

it('supervisord espera a Horizon al menos lo que Docker espera al contenedor', function (): void {
    $conf = (string) file_get_contents(dirname(__DIR__, 2).'/docker/supervisord.conf');
    preg_match('/\[program:laravel-worker\](.*?)(?=\n\[|\z)/s', $conf, $programa);
    preg_match('/^stopwaitsecs=(\d+)$/m', $programa[1] ?? '', $espera);

    expect((int) ($espera[1] ?? 0))->toBeGreaterThanOrEqual(graciaDelWorkerEnProduccion());
});

it('el job de despliegue dura lo suficiente para drenar el worker y volver atrás', function (): void {
    $flujo = Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/imagen.yml');
    $minutos = (int) ($flujo['jobs']['desplegar']['timeout-minutes'] ?? 0);

    // El drenado, más las dos esperas de salud con su techo de 300 s (la app y
    // el worker), más diez minutos para respaldar, bajar la imagen y construir.
    expect($minutos * 60)->toBeGreaterThanOrEqual(graciaDelWorkerEnProduccion() + 2 * 300 + 600);
});

it('la app y Reverb no heredan ese plazo: un corte HTTP no se alarga para esperar a nadie', function (): void {
    $produccion = Yaml::parseFile(dirname(__DIR__, 2).'/docker-compose.prod.yml', Yaml::PARSE_CUSTOM_TAGS);

    expect($produccion['services']['app'] ?? [])->not->toHaveKey('stop_grace_period')
        ->and($produccion['services']['reverb'] ?? [])->not->toHaveKey('stop_grace_period');
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" despliegue-menos-corte 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/DrenadoDelWorkerAlDesplegarTest.php'
```

**Paso 3 — implementación.**

En `docker-compose.prod.yml`, dentro de `worker:`, justo después de `restart: unless-stopped`:

```yaml
    # Docker espera esto antes del SIGKILL (por defecto, 10 s). Tiene que cubrir
    # el trabajo más largo de la cola (`timeout: 300` en config/horizon.php) con
    # margen: sin él, el `stopwaitsecs=3600` de docker/supervisord.conf no sirve
    # de nada, porque quien mata el contenedor es Docker. Es también el techo:
    # un worker colgado no retiene un despliegue más de cinco minutos y medio.
    # Lo ata tests/Unit/DrenadoDelWorkerAlDesplegarTest.php.
    stop_grace_period: 330s
```

En `.github/workflows/imagen.yml`, job `desplegar`, reemplazar

```yaml
    runs-on: [self-hosted, municipal]
    timeout-minutes: 20
```

por

```yaml
    runs-on: [self-hosted, municipal]
    # 30 y no 20: el worker tiene hasta 330 s para terminar el trabajo en curso
    # (`stop_grace_period`) y construir transcriptor puede tardar 13 minutos. Un
    # job cortado por tiempo no alcanza a volver atrás.
    timeout-minutes: 30
```

No se agrega `stop_grace_period` a `app` ni a `reverb`: alargaría el corte HTTP esperando conexiones abiertas, y eso no se puede medir sin ensayo. No se toca `docker/supervisord.conf` ni `docker-compose.yml`.

**Paso 4 — verde y commit:**

```bash
bash "$S/verificar.sh" despliegue-menos-corte 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/DrenadoDelWorkerAlDesplegarTest.php tests/Unit/ProcesosDeColaTest.php tests/Unit/MemLimitProduccionTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Unit/HealthcheckDeArranqueTest.php'
bash "$S/verificar.sh" despliegue-menos-corte 1 'actionlint -shellcheck= -pyflakes= -ignore "label .* is unknown" .github/workflows/imagen.yml'
```

Commit: `fix(despliegue): el worker tiene plazo real para terminar el trabajo en curso`.

## Tarea 2: el paso de despliegue migra pegado al cambio, recrea worker y Reverb una sola vez (Reverb solo si cambió lo que carga) y publica cuánto duró el corte

**Archivos:**

- Modificar: `tests/Feature/DespliegueVuelveAtrasTest.php` (el arnés gana cuatro parámetros; tres expectativas cambian; se agregan los tests de abajo al final)
- Modificar: `.github/workflows/imagen.yml` (solo el paso «Desplegar y verificar» del job `desplegar`)

**Contrato del guion nuevo (orden de las llamadas):**

1. Guardas, respaldo y `pull`: igual que hoy.
2. `migrate:status --pending=3` y la compuerta `APLICAR_MIGRACIONES`: igual que hoy, pero acá solo se DECIDE (`HAY_QUE_MIGRAR`). Sin la variable se falla antes de construir nada.
3. `compose config --services`: lista de servicios sin `worker` ni `reverb`. Vacía → error, sin tocar nada.
4. Huella de Reverb: `git ls-tree "$SHA" -- <rutas>` más el resumen del `.env`. Si coincide con `.huella-reverb-desplegada` y el contenedor está «healthy», Reverb no se recrea.
5. `build transcriptor vision`.
6. `migrate --force` (si había pendientes).
7. Sondeo de `URL_SALUD` en segundo plano (1 por segundo, tope 1800 vueltas).
8. `up -d --force-recreate app` (o `redis app worker reverb` si cambió la clave de Redis) y `up -d <lista del punto 3>`.
9. `esperar_sano` de la app, Shield, seeders, cachés, `permission:cache-reset`, `octane:reload`, `esperar_salud`: igual que hoy.
10. Fin del sondeo y cálculo del corte.
11. `up -d --force-recreate worker` (o `worker reverb`): UNA vez, con el drenado de la Tarea 1. `esperar_sano` de cada uno.
12. Comprobación de `reverb-meta`: igual que hoy. Marcas (`.ultimo-sha-desplegado`, `.huella-reverb-desplegada`) y resumen en `$GITHUB_STEP_SUMMARY`.

Desaparece `$COMPOSE restart worker reverb` del camino normal. La función `volver_atras` NO cambia su lógica (sigue recreando `app worker reverb` con la imagen anterior y reiniciándolos): solo gana una línea que detiene el sondeo.

**Paso 1 — el arnés y los tests (en `tests/Feature/DespliegueVuelveAtrasTest.php`).**

1.1. En el docblock de `desplegarConDoblesDeDocker`, antes de la línea `@return`, agregar:

```php
 * @param  string  $arbolDeReverb  lo que contesta `git ls-tree` sobre lo que carga Reverb (vacío: git no dice nada)
 * @param  string|null  $huellaDeReverbPrevia  contenido de `.huella-reverb-desplegada` del despliegue anterior
 * @param  bool  $sondeoSinRespuesta  el sondeo del corte (curl `--max-time 2`) no recibe respuesta
 * @param  bool  $composeListaServicios  `compose config --services` devuelve los servicios
```

y cambiar la línea `@return` por:

```php
 * @return array{codigo: int, bitacora: string, marca: string, salida: string, entorno: string, resumen: string, huella: string}
```

1.2. En la firma, reemplazar `, bool $baseCorriendo = false): array` por:

```php
, bool $baseCorriendo = false, string $arbolDeReverb = '', ?string $huellaDeReverbPrevia = null, bool $sondeoSinRespuesta = false, bool $composeListaServicios = true): array
```

1.3. Después de la línea `file_put_contents("$dir/trabajo/.ultimo-sha-desplegado", SHA_VIEJO_DESPLIEGUE."\n");`, agregar:

```php
    if ($huellaDeReverbPrevia !== null) {
        file_put_contents("$dir/trabajo/.huella-reverb-desplegada", $huellaDeReverbPrevia."\n");
    }
```

1.4. Antes de `$baseQueResponde = …`, agregar:

```php
    $servicios = $composeListaServicios ? "printf 'app\\nreverb\\nworker\\ndb\\nredis\\nosrm\\ntranscriptor\\nvision\\n'" : 'true';
```

y en el doble de `docker`, justo antes de la línea `  *"migrate:status --pending=3"*) $estado ;;`, agregar la línea:

```
  *"config --services"*) $servicios ;;
```

1.5. En el doble de `git`, dentro de `case "\$1" in`, justo después de la línea `  merge-base) exit $ancestro ;;`, agregar la línea:

```
  ls-tree) printf '%s' '$arbolDeReverb' ;;
```

1.6. Reemplazar la línea que escribe el doble de `curl` por (ahora anota sus argumentos, y el sondeo puede fallar sin que falle la comprobación de salud):

```php
    $sondeo = $sondeoSinRespuesta ? "case \"\$*\" in *'--max-time 2 '*) exit 7 ;; esac\n" : '';
    file_put_contents("$bin/curl", "#!/bin/bash\necho \"curl \$*\" >> '$bitacora'\n".$sondeo.($saludResponde ? 'exit 0' : 'exit 7')."\n");
```

1.7. En `$resultado`, después de la línea de `'resumen'`, agregar:

```php
        'huella' => trim((string) @file_get_contents("$dir/trabajo/.huella-reverb-desplegada")),
```

1.8. Tres expectativas que cambian (y solo estas):

- En «vuelve al commit y a la imagen anteriores…», `->and($vuelta)->toContain('curl')` pasa a ser (el sondeo también llama a `curl`; la comprobación de salud es la de 5 s):

  ```php
        ->and($vuelta)->toContain('curl -fsS --max-time 5 -o /dev/null http://127.0.0.1:8050/up')
  ```

- En el `->with([...])` de ese mismo test, la fila `'reiniciar worker y reverb' => ['APP_IMAGE= .* restart worker reverb'],` pasa a ser:

  ```php
    'recrear el worker al final' => ['APP_IMAGE=\S+:'.SHA_NUEVO_DESPLIEGUE.' .* up -d --force-recreate worker'],
  ```

- En «con la clave vigente el despliegue no reinicia Redis», `->and($r['bitacora'])->toContain('up -d --force-recreate app worker reverb')` pasa a ser:

  ```php
        ->and($r['bitacora'])->toMatch('/up -d --force-recreate app\n/')
        ->and($r['bitacora'])->toContain('up -d --force-recreate worker reverb')
  ```

Las demás expectativas del archivo quedan como están: las de la vuelta atrás (`restart worker reverb`, `up -d --force-recreate app worker reverb` con la imagen ANTERIOR) siguen siendo ciertas porque `volver_atras` no cambia, y las de Redis (`up -d --force-recreate redis app worker reverb`) también.

1.9. Al final del archivo, agregar:

```php
/*
 * ── Despliegue con menos corte (2026-11-17) ─────────────────────────────────
 *
 * Tres cosas medidas en producción y corregidas en el paso:
 *
 *  - el 16-11-2026 la migración corrió ANTES de construir transcriptor y vision
 *    y la versión anterior sirvió 13 min 49 s sobre el esquema ya migrado;
 *  - el worker y Reverb se recreaban con la app y se reiniciaban otra vez medio
 *    minuto después: dos cortes de WebSocket y dos de cola por despliegue;
 *  - nadie medía cuánto estaba la aplicación sin responder.
 */
it('migra pegado al cambio de contenedor: pregunta, construye, migra y recién entonces levanta', function () {
    $r = desplegarConDoblesDeDocker(aplicarMigraciones: 'true', estadoMigraciones: 'pendientes', redisVivo: 'vigente');
    $b = $r['bitacora'];
    $migra = (int) strpos($b, 'migrate --force');
    $levanta = (int) strpos($b, 'up -d --force-recreate app');

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and(strpos($b, 'migrate:status --pending=3'))->toBeLessThan(strpos($b, 'build transcriptor vision'))
        ->and(strpos($b, 'build transcriptor vision'))->toBeLessThan($migra)
        ->and($migra)->toBeGreaterThan(0)
        ->and($migra)->toBeLessThan($levanta)
        // Entre migrar y levantar no se construye ni se baja nada.
        ->and(substr($b, $migra, $levanta - $migra))->not->toMatch('/ build | pull /')
        ->and($r['resumen'])->toMatch('/esquema ya migrado: \d+ s\./');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('sin APLICAR_MIGRACIONES se detiene antes de construir nada', function () {
    $r = desplegarConDoblesDeDocker(estadoMigraciones: 'pendientes', redisVivo: 'vigente');

    expect($r['codigo'])->not->toBe(0)
        ->and($r['bitacora'])->not->toContain('build transcriptor vision')
        ->and($r['bitacora'])->not->toContain('migrate --force')
        ->and($r['salida'])->toContain('La base NO se tocó');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('el worker y Reverb se recrean una sola vez, al final, y ya no hay segundo reinicio', function () {
    $r = desplegarConDoblesDeDocker(redisVivo: 'vigente');
    $b = $r['bitacora'];
    $alFinal = (int) strpos($b, 'up -d --force-recreate worker reverb');

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($b)->not->toContain('restart worker reverb')
        ->and(preg_match_all('/up -d --force-recreate[^\n]*\bworker\b/', $b))->toBe(1)
        ->and(preg_match_all('/up -d --force-recreate[^\n]*\breverb\b/', $b))->toBe(1)
        // Primero solo la app; el worker sigue con la cola mientras tanto.
        ->and($b)->toMatch('/up -d --force-recreate app\n/')
        // El worker arranca cuando los permisos y las cachés ya son los de esta versión.
        ->and($alFinal)->toBeGreaterThan((int) strpos($b, 'permission:cache-reset'))
        ->and($alFinal)->toBeGreaterThan((int) strpos($b, 'octane:reload'))
        // El `up -d` general nombra a todos menos al worker y a Reverb: a secas los recrearía.
        ->and($b)->toMatch('/compose [^\n]* up -d app db redis osrm transcriptor vision\n/')
        ->and($r['resumen'])->toContain('Worker: recreado una vez');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('Reverb no se recrea si no cambió lo que carga: el WebSocket de la central no se corta', function () {
    $primero = desplegarConDoblesDeDocker(redisVivo: 'vigente', arbolDeReverb: 'arbol-1');

    expect($primero['codigo'])->toBe(0, $primero['salida'])
        ->and($primero['huella'])->toMatch('/^[0-9a-f]{64}$/')
        ->and($primero['bitacora'])->toContain('up -d --force-recreate worker reverb');

    $segundo = desplegarConDoblesDeDocker(redisVivo: 'vigente', arbolDeReverb: 'arbol-1', huellaDeReverbPrevia: $primero['huella']);

    expect($segundo['codigo'])->toBe(0, $segundo['salida'])
        ->and($segundo['bitacora'])->not->toMatch('/up -d --force-recreate[^\n]*reverb/')
        ->and($segundo['bitacora'])->not->toContain('restart')
        ->and($segundo['bitacora'])->toMatch('/up -d --force-recreate worker\n/')
        ->and($segundo['resumen'])->toContain('Reverb recreado: no')
        ->and($segundo['huella'])->toBe($primero['huella']);
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('Reverb sí se recrea si cambió lo que carga, o si no se puede saber', function (array $cambio) {
    $base = desplegarConDoblesDeDocker(redisVivo: 'vigente', arbolDeReverb: 'arbol-1');
    $r = desplegarConDoblesDeDocker(...$cambio, redisVivo: 'vigente', huellaDeReverbPrevia: $base['huella']);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['bitacora'])->toContain('up -d --force-recreate worker reverb')
        ->and($r['resumen'])->toContain('Reverb recreado: sí')
        ->and($r['huella'])->not->toBe($base['huella']);
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash')->with([
    'cambió el código que carga' => [['arbolDeReverb' => 'arbol-2']],
    'cambió el .env' => [['arbolDeReverb' => 'arbol-1', 'entorno' => 'REDIS_PASSWORD='.CLAVE_REDIS_DE_PRUEBA."\nREVERB_APP_KEY=otra\n"]],
    'git no dice nada: ante la duda, se recrea' => [['arbolDeReverb' => '']],
]);

it('sin huella anterior Reverb se recrea, como siempre', function () {
    $r = desplegarConDoblesDeDocker(redisVivo: 'vigente', arbolDeReverb: 'arbol-1');

    expect($r['bitacora'])->toContain('up -d --force-recreate worker reverb');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('si cambia la clave de Redis sus clientes van con él, y el worker vuelve a recrearse al final', function () {
    $base = desplegarConDoblesDeDocker(redisVivo: 'vigente', arbolDeReverb: 'arbol-1');
    $r = desplegarConDoblesDeDocker(redisVivo: 'otra', arbolDeReverb: 'arbol-1', huellaDeReverbPrevia: $base['huella']);
    $b = $r['bitacora'];

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($b)->toContain('up -d --force-recreate redis app worker reverb')
        ->and($b)->toMatch('/up -d --force-recreate worker\n/')
        // Reverb ya se recreó con Redis: no se corta dos veces.
        ->and(preg_match_all('/up -d --force-recreate[^\n]*\breverb\b/', $b))->toBe(1)
        ->and($r['resumen'])->toContain('junto con Redis');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('si Compose no entrega la lista de servicios aborta sin tocar nada', function () {
    $r = desplegarConDoblesDeDocker(redisVivo: 'vigente', composeListaServicios: false);

    expect($r['codigo'])->not->toBe(0)
        ->and($r['bitacora'])->not->toContain('up -d')
        ->and($r['bitacora'])->not->toContain('build transcriptor vision')
        ->and($r['salida'])->toContain('lista de servicios')
        ->and($r['salida'])->toContain('sigue sirviendo')
        ->and($r['marca'])->toBe(SHA_VIEJO_DESPLIEGUE);
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('publica en el resumen del run cuánto estuvo la aplicación sin responder', function () {
    $r = desplegarConDoblesDeDocker(redisVivo: 'vigente');

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['resumen'])->toMatch('/Sin responder en http:\/\/127\.0\.0\.1:8050\/up: \d+ s \(mayor tramo: \d+ s\)\. Sondeos sin respuesta: 0 de [1-9]\d*\./')
        ->and($r['resumen'])->toContain('esquema ya migrado: no hubo migración.')
        ->and($r['salida'])->toContain('Sin responder en');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('cuenta los sondeos que no tuvieron respuesta', function () {
    $r = desplegarConDoblesDeDocker(redisVivo: 'vigente', sondeoSinRespuesta: true);
    preg_match('/Sondeos sin respuesta: (\d+) de (\d+)\./', $r['resumen'], $cuenta);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and((int) ($cuenta[1] ?? 0))->toBeGreaterThanOrEqual(1)
        ->and($cuenta[1] ?? 'a')->toBe($cuenta[2] ?? 'b');
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');

it('la huella de Reverb no deja ver el .env: ni su resumen ni su contenido salen por ningún lado', function () {
    $r = desplegarConDoblesDeDocker(redisVivo: 'vigente', arbolDeReverb: 'arbol-1');

    expect($r['salida'].$r['bitacora'].$r['resumen'])
        ->not->toContain(hash('sha256', $r['entorno']))
        ->not->toContain(CLAVE_REDIS_DE_PRUEBA)
        ->not->toContain($r['huella']);
})->skip(fn () => sinBashParaElDespliegue(), 'sin bash');
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" despliegue-menos-corte 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DespliegueVuelveAtrasTest.php'
```

**Paso 3 — implementación (en `.github/workflows/imagen.yml`, paso «Desplegar y verificar»).**

3.1. En `volver_atras()`, justo después de sus tres primeras líneas (`rc=$?`, `trap - EXIT`, `set +e`), agregar con la misma sangría:

```bash
              # El sondeo del corte no sigue corriendo durante la vuelta atrás.
              [ -n "${ALTO_SONDEO:-}" ] && soltar_sondeo
```

3.2. Reemplazar TODO el tramo que va desde la línea `echo "⬇️  Bajando ${IMAGEN}:${SHA}..."` hasta la línea `echo "✅ Desplegado: ${IMAGEN}:${SHA} — ${URL_SALUD} responde."` (las dos incluidas) por este bloque, literal y con esta sangría:

```bash
          echo "⬇️  Bajando ${IMAGEN}:${SHA}..."
          APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE pull app worker reverb

          # ── Migraciones: nunca solas ─────────────────────────────────────────
          # El entrypoint de producción YA NO migra (docker/docker-entrypoint.prod.sh
          # solo avisa con `migrate:status`): lo decide este paso, con el respaldo
          # de arriba ya hecho, y exige la variable APLICAR_MIGRACIONES. Sin ella,
          # el despliegue se detiene y la base no se toca.
          #
          # Son DOS momentos, a propósito. Acá, antes de construir nada, solo se
          # PREGUNTA y se decide (si falta la variable se falla sin haber tocado
          # nada). El `migrate --force` va más abajo, pegado al cambio de
          # contenedor: el 16-11-2026 (run 43935110648) la migración corrió antes
          # de construir transcriptor y vision y la versión anterior sirvió
          # 13 min 49 s sobre el esquema ya migrado.
          #
          # `migrate:status --pending=3`: con valor, artisan devuelve ESE valor
          # como código de salida sólo si hay pendientes (sin valor lista y
          # devuelve 0 igual). No 1: 1 es también «Migration table not found» y
          # cualquier excepción (base caída, credenciales), y con `--pending=1`
          # todo eso se leía como «hay pendientes» (auditoría de la release
          # 2026-10-14). 3 no lo usa artisan para nada más ni `docker run`
          # (125-127). La salida se guarda para distinguir la tabla ausente.
          echo "🔎 Migraciones pendientes en la imagen nueva..."
          set +e
          ESTADO_MIGRACIONES="$(APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE run --rm --no-deps app \
              php artisan migrate:status --pending=3 2>&1)"
          PENDIENTES=$?
          set -e
          printf '%s\n' "$ESTADO_MIGRACIONES"

          HAY_QUE_MIGRAR=""
          if [ "$PENDIENTES" -eq 0 ]; then
              echo "sin migraciones pendientes"
          elif [ "$PENDIENTES" -ne 3 ]; then
              if printf '%s\n' "$ESTADO_MIGRACIONES" | grep -q 'Migration table not found'; then
                  echo "::error::La base no tiene tabla de migraciones («Migration table not found»): eso no es «hay pendientes», es una base vacía o la equivocada. La base NO se tocó. Revisar DB_* del .env del servidor antes de migrar a mano."
              else
                  echo "::error::migrate:status falló con código ${PENDIENTES}: eso no es «hay pendientes», es que el comando no pudo correr (salida arriba). La base NO se tocó."
              fi
              exit 1
          elif [ "${APLICAR_MIGRACIONES:-}" = "true" ]; then
              HAY_QUE_MIGRAR=1
          else
              echo "::error::La imagen nueva trae migraciones pendientes (listadas arriba) y APLICAR_MIGRACIONES no está en 'true'. La base NO se tocó y sigue sirviendo la versión anterior."
              echo "Runbook: README.md, «Migraciones»."
              exit 1
          fi

          # ── Qué se recrea, decidido antes de tocar nada ──────────────────────
          # El worker y Reverb se recrean UNA vez por despliegue y al final (más
          # abajo). Para que el `up -d` general no los recree de paso —su imagen
          # cambió, y Compose recrea lo que cambió— ese `up` nombra a todos los
          # demás servicios. La lista sale del compose del checkout, no de una
          # enumeración a mano que un servicio nuevo dejaría atrás.
          SERVICIOS_SIN_COLA_NI_REVERB="$($COMPOSE config --services | grep -vxE 'worker|reverb' | tr '\n' ' ' || true)"
          if [ -z "${SERVICIOS_SIN_COLA_NI_REVERB// /}" ]; then
              echo "::error::Compose no devolvió la lista de servicios del checkout: sin ella el despliegue no sabe qué levantar. No se tocó nada."
              exit 1
          fi

          # Reverb guarda las conexiones en la memoria de un solo proceso:
          # recrearlo corta el WebSocket de toda la central y de los teléfonos.
          # Solo se recrea si cambió lo que ese proceso carga: dependencias,
          # imagen, compose, configuración, arranque de la aplicación, canales o
          # el `.env`. La huella de lo desplegado vive fuera del árbol versionado,
          # como la marca del SHA. Sin huella, o ante cualquier duda, se recrea.
          CONTENEDOR_WORKER="seguridad-graneros-app-worker"
          CONTENEDOR_REVERB="seguridad-graneros-app-reverb"
          MARCA_REVERB=".huella-reverb-desplegada"
          huella_reverb() {
              local arbol
              arbol="$(git ls-tree "$SHA" -- composer.json composer.lock Dockerfile docker docker-compose.yml docker-compose.prod.yml config bootstrap app/Providers routes/channels.php)" || return 1
              [ -n "$arbol" ] || return 1
              # La huella del `.env` entra a la mezcla y nunca se imprime.
              printf '%s\n%s\n' "$arbol" "$(sha256sum < .env)" | sha256sum | cut -d' ' -f1
          }
          HUELLA_REVERB="$(huella_reverb || true)"
          REVERB_CAMBIA=1
          if [ -n "$HUELLA_REVERB" ] \
              && [ "$HUELLA_REVERB" = "$(cat "$MARCA_REVERB" 2>/dev/null || true)" ] \
              && [ "$(docker inspect -f '{{if .State.Health}}{{.State.Health.Status}}{{else}}sin-healthcheck{{end}}' "$CONTENEDOR_REVERB" 2>/dev/null || true)" = "healthy" ]; then
              REVERB_CAMBIA=""
          fi

          # ── Cuánto estuvo la aplicación sin responder ────────────────────────
          # En las ventanas de despliegue casi no hay tráfico (0 peticiones en el
          # log de Caddy en cuatro despliegues), así que el corte no se ve en
          # ningún registro: se mide acá, con un sondeo por segundo a la misma URL
          # de salud, desde justo antes de recrear la app hasta que vuelve a
          # responder tras `octane:reload`. Tiene tope de vueltas: si nadie lo
          # detiene, se detiene solo.
          ARCHIVO_SONDEO=""
          ALTO_SONDEO=""
          PID_SONDEO=""
          RESUMEN_CORTE="no se midió"
          muestra_de_salud() {
              if curl -fsS --max-time 2 -o /dev/null "$URL_SALUD" 2>/dev/null; then
                  echo "$(date +%s) ok"
              else
                  echo "$(date +%s) caida"
              fi
          }
          iniciar_sondeo() {
              ARCHIVO_SONDEO="$(mktemp)"
              ALTO_SONDEO="${ARCHIVO_SONDEO}.alto"
              (
                  for _ in $(seq 1 1800); do
                      [ -e "$ALTO_SONDEO" ] && break
                      muestra_de_salud
                      sleep 1
                  done
              ) >> "$ARCHIVO_SONDEO" &
              PID_SONDEO=$!
          }
          # Para la vuelta atrás: solo lo detiene, sin esperar ni medir.
          soltar_sondeo() {
              : > "$ALTO_SONDEO" 2>/dev/null || true
          }
          terminar_sondeo() {
              [ -n "$PID_SONDEO" ] || return 0
              soltar_sondeo
              wait "$PID_SONDEO" 2>/dev/null || true
              PID_SONDEO=""
              # Una muestra más, ya sin el sondeo: siempre hay al menos una.
              muestra_de_salud >> "$ARCHIVO_SONDEO"
              RESUMEN_CORTE="$(awk -v url="$URL_SALUD" '
                  { total++ }
                  $2 == "caida" { fallidos++; if (desde == "") desde = $1; hasta = $1; next }
                  desde != "" { tramo = $1 - desde; suma += tramo; if (tramo > mayor) mayor = tramo; desde = "" }
                  END {
                      if (desde != "") { tramo = hasta - desde + 1; suma += tramo; if (tramo > mayor) mayor = tramo }
                      printf "Sin responder en %s: %d s (mayor tramo: %d s). Sondeos sin respuesta: %d de %d.", url, suma, mayor, fallidos, total
                  }' "$ARCHIVO_SONDEO")"
              rm -f "$ARCHIVO_SONDEO" "$ALTO_SONDEO"
              echo "⏱  ${RESUMEN_CORTE}"
          }

          # transcriptor y vision se CONSTRUYEN en el VPS (`build:` en
          # docker-compose.yml, no se publican en el registro) y `up` solo
          # construye si la imagen no existe: sin este paso un cambio en
          # transcriptor/ o vision/ nunca llega a producción. `build` reusa
          # la caché de capas: si la etapa de los modelos no cambió, no se
          # vuelven a bajar. Va ANTES de migrar y del `up`: construir puede
          # tardar minutos, y esos minutos no pueden caer entre la migración y
          # el cambio de contenedor.
          CONSTRUI=1
          $COMPOSE build transcriptor vision

          # Ahora sí, lo más cerca posible del cambio de contenedor: desde acá
          # hasta que la app nueva responde, la versión anterior sirve sobre el
          # esquema ya migrado. Por eso las migraciones son aditivas
          # (tests/Unit/MigracionesAditivasTest.php).
          MIGRADO_EN=""
          if [ -n "$HAY_QUE_MIGRAR" ]; then
              echo "::warning::APLICAR_MIGRACIONES=true: se migra ahora, con el respaldo ya hecho. Apagar la variable al terminar."
              # Antes de migrar: si falla a medias, el esquema ya pudo cambiar.
              MIGRE=1
              APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE run --rm --no-deps app php artisan migrate --force
              MIGRADO_EN=$(date +%s)
          fi

          # El secreto no entra en la configuración que compara Compose: `up -d`
          # no recrearía Redis al cambiar la clave. Por eso se compara acá, y
          # Redis solo se recrea si hace falta: recrearlo siempre vaciaba lo que
          # tuviera sin persistir. `db` queda fuera, y no se usa `-V` ni `down`
          # porque `/data` guarda la RDB.
          #
          # Primero SOLO la app. El worker sigue procesando la cola mientras la
          # app cambia y se recrea al final, una vez. La excepción es el cambio de
          # clave de Redis: sus clientes no pueden quedar con la clave vieja, así
          # que van con él (y ese despliegue, y solo ese, recrea el worker dos
          # veces).
          SERVICIOS_A_RECREAR="app"
          REVERB_YA_RECREADO=""
          if redis_al_dia; then
              echo "Redis ya corre con la clave vigente: no se reinicia."
          else
              echo "Redis se recrea: su clave cambió, no tiene o no se pudo comprobar. Con él van sus clientes."
              SERVICIOS_A_RECREAR="redis app worker reverb"
              REVERB_YA_RECREADO=1
          fi
          iniciar_sondeo
          LEVANTE_NUEVA=1
          # shellcheck disable=SC2086
          APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE up -d --force-recreate $SERVICIOS_A_RECREAR

          # Sin `--wait`: `up -d` a secas devuelve el control cuando los
          # contenedores están «up», no «sanos», y los artisan de abajo salen
          # contra una app a medio arrancar. La espera de salud la hace
          # `esperar_sano` (más arriba): con techo y mirando el estado
          # «healthy» del contenedor. Con `--wait`, Compose v5 cortaba a los
          # pocos segundos mientras la app todavía estaba levantando Octane, y
          # eso revertía un despliegue sano.
          #
          # Con la lista de servicios y no a secas: un `up -d` sin nombres
          # recrearía también el worker y Reverb, porque su imagen cambió.
          # shellcheck disable=SC2086
          APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE up -d $SERVICIOS_SIN_COLA_NI_REVERB
          if ! esperar_sano "$CONTENEDOR_APP"; then
              echo "::error::La imagen nueva no quedó sana: se vuelve atrás."
              exit 1
          fi
          SANA_EN=$(date +%s)
          if ! redis_al_dia; then
              echo "::error::Redis no quedó con la clave que corresponde a esta versión: se vuelve atrás."
              exit 1
          fi

          # `--option=permissions` y NO `--all` a secas: sin la opción, Shield
          # escribe archivos .php en app/Policies/ y falla con «Permission
          # denied» al correr como www-data (postmortem, causa 3).
          $EJEC shield:generate --all --option=permissions --panel=admin --no-interaction

          # Los catálogos con los que arranca la Dirección. Todos son
          # idempotentes (updateOrCreate), así que se re-siembran en cada
          # despliegue sin pisar lo que la Muni haya ajustado desde el panel.
          #
          # NO se llama a DatabaseSeeder: ese incluye VehiculosSeeder, que crea
          # las patrullas de ejemplo P-01/P-02/P-03. En producción los móviles
          # los carga la Dirección.
          #
          # Sin TiposIncidenteSeeder el selector de la denuncia ciudadana queda
          # VACÍO y ningún vecino puede reportar nada — pasó en el primer
          # despliegue y solo se vio abriendo la página.
          $EJEC db:seed --class=RolesSeeder --force
          $EJEC db:seed --class=TiposIncidenteSeeder --force
          $EJEC db:seed --class=ProcedimientosSeeder --force
          $EJEC db:seed --class=OnboardingToursSeeder --force
          $EJEC config:cache
          $EJEC route:cache
          $EJEC view:cache
          $EJEC event:cache
          # Sin vaciar la caché entera: en Redis viven también los topes del
          # segundo factor (`mfa:`, `mfa-dia:`), la marca y los fallos del código
          # de rescate, los limitadores de ingreso y de la denuncia, los testigos
          # de un solo uso del formulario público y las claves de idempotencia.
          # Vaciarla en cada despliegue le devolvía los intentos a quien estuviera
          # adivinando un código y anulaba un rescate en curso (auditoría de la
          # release 2026-10-14). Lo único que un despliegue invalida es la caché
          # de permisos (Shield y RolesSeeder acaban de tocarlos). Lo demás que se
          # cachea vence solo y pronto (sitemap 1 h, «mi turno», llegada estimada):
          # quien cambie la forma de un valor cacheado cambia también su clave.
          $EJEC permission:cache-reset
          # Octane sirve desde memoria: sin recargar sigue corriendo el código
          # viejo aunque los archivos ya cambiaron.
          $EJEC octane:reload

          # Que el contenedor esté «up» no significa que la aplicación funcione.
          # Si no responde en un minuto, `exit 1` dispara la vuelta atrás.
          echo "🔎 Esperando a que ${URL_SALUD} responda..."
          if ! esperar_salud; then
              echo "::error::El sistema no respondió tras un minuto."
              exit 1
          fi
          terminar_sondeo

          # ── Worker y Reverb: una sola vez, al final ──────────────────────────
          # Antes se recreaban junto con la app y, medio minuto después, se
          # reiniciaban otra vez (`restart worker reverb`): dos cortes de
          # WebSocket y dos cortes de cola por despliegue. Ahora el worker se
          # recrea acá, cuando los permisos, los catálogos y las cachés ya son
          # los de esta versión, y Docker le da `stop_grace_period`
          # (docker-compose.prod.yml) para que Horizon termine el trabajo en
          # curso: supervisord recibe el SIGTERM y se lo pasa a Horizon, que
          # deja de tomar trabajos y sale cuando termina el que tiene. Ese plazo
          # es también el techo de la espera: pasado, Docker lo mata.
          SERVICIOS_FINALES="worker"
          REVERB_SE_RECREO="no: no cambió lo que carga, el WebSocket no se cortó"
          if [ -n "$REVERB_YA_RECREADO" ]; then
              REVERB_SE_RECREO="sí, junto con Redis"
          elif [ -n "$REVERB_CAMBIA" ]; then
              SERVICIOS_FINALES="worker reverb"
              REVERB_SE_RECREO="sí: cambió lo que carga o no había huella"
          fi
          DRENADO_DESDE=$(date +%s)
          # shellcheck disable=SC2086
          APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE up -d --force-recreate $SERVICIOS_FINALES
          if ! esperar_sano "$CONTENEDOR_WORKER"; then
              echo "::error::El worker no quedó sano con la imagen nueva: se vuelve atrás."
              exit 1
          fi
          if [ "$SERVICIOS_FINALES" = "worker reverb" ] && ! esperar_sano "$CONTENEDOR_REVERB"; then
              echo "::error::Reverb no quedó sano con la imagen nueva: se vuelve atrás."
              exit 1
          fi
          DRENADO_SEGUNDOS=$(( $(date +%s) - DRENADO_DESDE ))

          echo "✅ Desplegado: ${IMAGEN}:${SHA} — ${URL_SALUD} responde."
```

3.3. El bloque «El tiempo real llega, o el despliegue lo dice» (la comprobación de `reverb-meta`) queda como está. Después de él, reemplazar las dos líneas finales del guion

```bash
          trap - EXIT
          echo "$SHA" > "$MARCA"
```

por:

```bash
          trap - EXIT
          echo "$SHA" > "$MARCA"
          if [ -n "$HUELLA_REVERB" ]; then
              echo "$HUELLA_REVERB" > "$MARCA_REVERB"
          else
              rm -f "$MARCA_REVERB"
          fi

          # Lo medido en esta corrida, a la vista en el resumen del run.
          if [ -n "$MIGRADO_EN" ]; then
              CONVIVENCIA="$(( SANA_EN - MIGRADO_EN )) s"
          else
              CONVIVENCIA="no hubo migración"
          fi
          if [ -n "${GITHUB_STEP_SUMMARY:-}" ]; then
              {
                  echo "### Despliegue de ${SHA}"
                  echo ""
                  echo "- ${RESUMEN_CORTE}"
                  echo "- Versión anterior sirviendo sobre el esquema ya migrado: ${CONVIVENCIA}."
                  echo "- Worker: recreado una vez; drenado y arranque, ${DRENADO_SEGUNDOS} s."
                  echo "- Reverb recreado: ${REVERB_SE_RECREO}."
              } >> "$GITHUB_STEP_SUMMARY" || true
          fi
```

Notas para no desviarse:

- `git ls-tree "$SHA" -- …` con rutas que no existen no falla: simplemente no las lista. Si git falla o no devuelve nada, la huella queda vacía y Reverb se recrea (y la marca se borra).
- El resumen del `.env` (`sha256sum < .env`) entra a la mezcla por una tubería y nunca se imprime ni se guarda solo; la marca guarda solo la huella final.
- `.huella-reverb-desplegada` vive junto a `.ultimo-sha-desplegado`, fuera del árbol versionado. No se agrega a `.gitignore` ni se crea en el repo.
- No se usa `kill` para detener el sondeo: se detiene con el archivo `ALTO_SONDEO` y se espera con `wait`.
- No se agrega `--no-deps`, `--wait`, `-V`, `down` ni `--remove-orphans` a ningún `up`.

**Paso 4 — verde y commit:**

```bash
bash "$S/verificar.sh" despliegue-menos-corte 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/MigracionesNoAutomaticasEnProduccionTest.php tests/Feature/ConfiguracionDeReverbEnElHtmlTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/DrenadoDelWorkerAlDesplegarTest.php'
bash "$S/verificar.sh" despliegue-menos-corte 2 'actionlint -shellcheck= -pyflakes= -ignore "label .* is unknown" .github/workflows/imagen.yml'
```

Commit: `fix(despliegue): migra pegado al cambio, recrea worker y Reverb una sola vez y mide el corte`.

## Tarea 3: candado de migraciones aditivas

**Archivos:**

- Nuevo: `tests/Unit/MigracionesAditivasTest.php`

Es un candado: nace en verde (no tiene `--rojo`) y su detector se prueba con muestras dentro del mismo archivo. No se toca ninguna migración.

**Paso 1 — el test, completo (crear `tests/Unit/MigracionesAditivasTest.php`):**

```php
<?php

declare(strict_types=1);

/**
 * Candado: las migraciones son ADITIVAS.
 *
 * El despliegue migra con la imagen nueva y recién después cambia el
 * contenedor: durante ese rato (segundos si todo va bien; 13 min 49 s el
 * 16-11-2026) la versión ANTERIOR del código atiende a la central sobre el
 * esquema ya migrado. Y si el despliegue falla, la vuelta atrás devuelve el
 * código pero NO el esquema. Por eso toda migración tiene que poder convivir
 * con la versión anterior: se agrega (tabla, columna anulable o con valor por
 * defecto, índice), no se quita ni se renombra.
 *
 * Quitar algo es legítimo, pero en una entrega POSTERIOR a la que dejó de
 * usarlo, y dicho a propósito. La marca es un comentario dentro de `up()`:
 *
 *     // contraer: <qué versión dejó de usarlo y por qué ya es seguro>
 *
 * Lo que este candado NO ve (lo cubre la revisión): un `NOT NULL` nuevo sin
 * valor por defecto, una restricción que el código anterior viole, o SQL crudo
 * armado por partes.
 */
const MIGRACIONES_DESTRUCTIVAS_ANTERIORES_AL_CANDADO = [
    '2026_07_30_194000_agregar_vehiculo_id_a_posiciones_patrulla.php',
    '2026_07_30_195000_renombrar_posiciones_patrulla_a_posiciones_vehiculo.php',
    '2026_09_17_120000_permitir_ubicacion_nula_en_incidentes.php',
    '2026_09_30_120000_ligar_derivaciones_al_incidente.php',
    '2026_10_16_120000_sesiones_validas_desde_en_microsegundos.php',
];

const OPERACIONES_QUE_ROMPEN_A_LA_VERSION_ANTERIOR = [
    'dropColumn' => '/(?:->|Schema::)\s*dropColumns?\s*\(/',
    'renameColumn' => '/->\s*renameColumn\s*\(/',
    'dropTable' => '/Schema::\s*drop(?:IfExists|AllTables)?\s*\(|->\s*dropTable\s*\(|\bDROP\s+TABLE\b/i',
    'renombrar tabla' => '/Schema::\s*rename\s*\(|\bRENAME\s+TABLE\b|\bRENAME\s+TO\b/i',
    'change()' => '/->\s*change\s*\(\s*\)/',
    'SQL destructivo' => '/\b(?:DROP|RENAME|MODIFY|CHANGE)\s+COLUMN\b/i',
];

/** El código de `up()`, con o sin comentarios: desde `function up(` hasta `function down(` (o el final). */
function cuerpoDeUpDeLaMigracion(string $php, bool $conComentarios): string
{
    if (! $conComentarios) {
        $sinComentarios = '';
        foreach (token_get_all($php) as $token) {
            if (is_array($token) && in_array($token[0], [T_COMMENT, T_DOC_COMMENT], true)) {
                continue;
            }
            $sinComentarios .= is_array($token) ? $token[1] : $token;
        }
        $php = $sinComentarios;
    }

    if (preg_match('/function\s+up\s*\(/', $php, $inicio, PREG_OFFSET_CAPTURE) !== 1) {
        return '';
    }
    $desde = $inicio[0][1];
    $hasta = preg_match('/function\s+down\s*\(/', $php, $fin, PREG_OFFSET_CAPTURE, $desde) === 1 ? $fin[0][1] : strlen($php);

    return substr($php, $desde, $hasta - $desde);
}

/**
 * Las operaciones de `up()` que la versión anterior del código no sobrevive.
 * Vacío si no hay ninguna o si la migración lleva la marca `// contraer: …`.
 *
 * @return list<string>
 */
function operacionesQueRompenALaVersionAnterior(string $php): array
{
    if (preg_match('/\/\/\s*contraer:\s*\S.{9,}/u', cuerpoDeUpDeLaMigracion($php, conComentarios: true)) === 1) {
        return [];
    }

    $codigo = cuerpoDeUpDeLaMigracion($php, conComentarios: false);
    $halladas = [];
    foreach (OPERACIONES_QUE_ROMPEN_A_LA_VERSION_ANTERIOR as $nombre => $patron) {
        if (preg_match($patron, $codigo) === 1) {
            $halladas[] = $nombre;
        }
    }

    return $halladas;
}

/** @return list<string> */
function archivosDeMigracion(): array
{
    return array_map(basename(...), glob(dirname(__DIR__, 2).'/database/migrations/*.php') ?: []);
}

it('ninguna migración nueva quita, renombra ni cambia algo que la versión anterior todavía usa', function (): void {
    $infractoras = [];
    foreach (archivosDeMigracion() as $archivo) {
        if (in_array($archivo, MIGRACIONES_DESTRUCTIVAS_ANTERIORES_AL_CANDADO, true)) {
            continue;
        }
        $operaciones = operacionesQueRompenALaVersionAnterior((string) file_get_contents(dirname(__DIR__, 2).'/database/migrations/'.$archivo));
        if ($operaciones !== []) {
            $infractoras[$archivo] = implode(', ', $operaciones);
        }
    }

    expect($infractoras)->toBe([], 'Estas migraciones rompen a la versión anterior del código, que sigue sirviendo mientras se despliega (y a la que se vuelve si el despliegue falla). Hazlo en dos entregas (primero dejar de usarlo, después quitarlo) y marca la segunda con «// contraer: <por qué ya es seguro>» dentro de up(): '.json_encode($infractoras, JSON_UNESCAPED_UNICODE));
});

it('la lista de migraciones anteriores al candado está congelada', function (): void {
    expect(MIGRACIONES_DESTRUCTIVAS_ANTERIORES_AL_CANDADO)->toHaveCount(5);

    foreach (MIGRACIONES_DESTRUCTIVAS_ANTERIORES_AL_CANDADO as $archivo) {
        $ruta = dirname(__DIR__, 2).'/database/migrations/'.$archivo;

        // Existe, es anterior al candado y de verdad tiene algo que eximir: la
        // lista no sirve para dejar pasar una migración nueva.
        expect(is_file($ruta))->toBeTrue("no existe {$archivo}")
            ->and(strcmp($archivo, '2026_11_17') < 0)->toBeTrue("{$archivo} no es anterior al candado")
            ->and(operacionesQueRompenALaVersionAnterior((string) file_get_contents($ruta)))->not->toBe([]);
    }
});

it('reconoce cada operación que rompe a la versión anterior', function (string $linea, string $esperada): void {
    $php = "<?php\nreturn new class extends Migration {\n    public function up(): void\n    {\n        {$linea}\n    }\n\n    public function down(): void\n    {\n    }\n};\n";

    expect(operacionesQueRompenALaVersionAnterior($php))->toContain($esperada);
})->with([
    'dropColumn' => ['Schema::table(\'incidentes\', fn (Blueprint $t) => $t->dropColumn(\'resumen\'));', 'dropColumn'],
    'dropColumns' => ['Schema::dropColumns(\'incidentes\', [\'resumen\']); $t->dropColumns(\'x\');', 'dropColumn'],
    'renameColumn' => ['Schema::table(\'users\', fn (Blueprint $t) => $t->renameColumn(\'a\', \'b\'));', 'renameColumn'],
    'drop' => ['Schema::drop(\'turnos\');', 'dropTable'],
    'dropIfExists' => ['Schema::dropIfExists(\'turnos\');', 'dropTable'],
    'rename de tabla' => ['Schema::rename(\'posiciones_patrulla\', \'posiciones_vehiculo\');', 'renombrar tabla'],
    'change()' => ['Schema::table(\'incidentes\', fn (Blueprint $t) => $t->decimal(\'latitud\', 10, 7)->nullable()->change());', 'change()'],
    'SQL crudo de columna' => ['DB::statement(\'ALTER TABLE users drop column sesiones_validas_desde\');', 'SQL destructivo'],
    'SQL crudo de tabla' => ['DB::statement(\'DROP TABLE turnos\');', 'dropTable'],
]);

it('lo que solo agrega pasa', function (string $linea): void {
    $php = "<?php\nreturn new class extends Migration {\n    public function up(): void\n    {\n        {$linea}\n    }\n};\n";

    expect(operacionesQueRompenALaVersionAnterior($php))->toBe([]);
})->with([
    'tabla nueva' => ['Schema::create(\'novedades\', fn (Blueprint $t) => $t->id());'],
    'columna anulable' => ['Schema::table(\'users\', fn (Blueprint $t) => $t->timestamp(\'respaldo_ofrecido_en\')->nullable());'],
    'índice nuevo' => ['Schema::table(\'incidentes\', fn (Blueprint $t) => $t->index([\'estado\', \'created_at\']));'],
    'una operación comentada no cuenta' => ['// $t->dropColumn(\'resumen\'); se quitará en la entrega siguiente'],
]);

it('lo que deshace `down()` no cuenta: solo importa lo que corre al desplegar', function (): void {
    $php = "<?php\nreturn new class extends Migration {\n    public function up(): void\n    {\n        Schema::create('novedades', fn (Blueprint \$t) => \$t->id());\n    }\n\n    public function down(): void\n    {\n        Schema::dropIfExists('novedades');\n    }\n};\n";

    expect(operacionesQueRompenALaVersionAnterior($php))->toBe([]);
});

it('la marca «contraer» deja pasar la operación, pero solo si dice por qué', function (): void {
    $conMarca = "<?php\nreturn new class extends Migration {\n    public function up(): void\n    {\n        // contraer: la 1.4.0 dejó de leer `resumen`; ya no corre ninguna versión que la use\n        Schema::table('incidentes', fn (Blueprint \$t) => \$t->dropColumn('resumen'));\n    }\n};\n";
    $marcaVacia = str_replace('// contraer: la 1.4.0 dejó de leer `resumen`; ya no corre ninguna versión que la use', '// contraer: ok', $conMarca);
    $marcaEnDown = "<?php\nreturn new class extends Migration {\n    public function up(): void\n    {\n        Schema::table('incidentes', fn (Blueprint \$t) => \$t->dropColumn('resumen'));\n    }\n\n    public function down(): void\n    {\n        // contraer: esta marca está en el lugar equivocado y no exime nada\n    }\n};\n";

    expect(operacionesQueRompenALaVersionAnterior($conMarca))->toBe([])
        ->and(operacionesQueRompenALaVersionAnterior($marcaVacia))->toBe(['dropColumn'])
        ->and(operacionesQueRompenALaVersionAnterior($marcaEnDown))->toBe(['dropColumn']);
});
```

Si en `<<BASE>>` existe alguna migración destructiva que no está en la lista (porque entró con el release de hoy), el primer test la nombra. En ese caso, y SOLO para archivos que `git diff --name-only <<BASE>> -- database/migrations` NO liste (es decir, que ya venían en la base), se agrega su nombre a `MIGRACIONES_DESTRUCTIVAS_ANTERIORES_AL_CANDADO`, se ajusta el `toHaveCount` y la fecha de corte del segundo test, y se deja escrito en `reporte.md` cuáles y por qué. Nunca se agrega a la lista una migración creada en esta rama.

**Paso 2 — verde y commit:**

```bash
bash "$S/verificar.sh" despliegue-menos-corte 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/MigracionesAditivasTest.php tests/Unit/MigracionesNoTocanRedisTest.php'
```

Commit: `test(migraciones): candado para que toda migración conviva con la versión anterior`.

## Tarea 4: la sala reconcilia en toda reconexión del WebSocket

**Archivos:**

- Modificar: `resources/js/consola/sala/useSalaEnVivo.test.tsx` (se agregan tres tests dentro de `describe('modo contingencia', …)`)
- Modificar: `resources/js/consola/sala/useSalaEnVivo.ts` (solo el observador de conexión, líneas 294-309)

**Paso 1 — los tests.** Dentro de `describe('modo contingencia', () => {`, justo después del test «al caer la conexión entra en contingencia; al volver deja de consultar y reconcilia una vez», agregar:

```tsx
    it('un corte corto, que no llega a «caído», también reconcilia al volver: lo emitido en el hueco no vuelve solo', async () => {
        const fetchFalso = servidor({ estado: 200 });
        render(<Sonda />);
        act(() => cambiarConexion?.('conectando'));
        act(() => cambiarConexion?.('en_vivo'));
        await avanzar(5_000);
        // La primera conexión no pide nada: el estado de arranque es reciente.
        expect(fetchFalso).not.toHaveBeenCalled();

        // Un despliegue reinicia Reverb: el socket cae y vuelve antes de los 10 s.
        act(() => cambiarConexion?.('conectando'));
        expect(leerEstado().conexion).toBe('conectando');
        await avanzar(4_000);
        expect(fetchFalso).not.toHaveBeenCalled();

        act(() => cambiarConexion?.('en_vivo'));
        expect(leerEstado().conexion).toBe('en_vivo');
        expect(leerEstado().necesitaReconciliar).toBe(true);
        await avanzar(2_100);
        expect(fetchFalso).toHaveBeenCalledTimes(1);
        expect(leerEstado().necesitaReconciliar).toBe(false);

        // Una consulta, no un sondeo: no entró en contingencia.
        await avanzar(60_000);
        expect(fetchFalso).toHaveBeenCalledTimes(1);
    });

    it('cada reconexión pide el estado, no solo la primera', async () => {
        const fetchFalso = servidor({ estado: 200 });
        render(<Sonda />);
        act(() => cambiarConexion?.('en_vivo'));

        for (const vuelta of [1, 2, 3]) {
            act(() => cambiarConexion?.('conectando'));
            await avanzar(1_000);
            act(() => cambiarConexion?.('en_vivo'));
            await avanzar(2_100);
            expect(fetchFalso).toHaveBeenCalledTimes(vuelta);
        }
    });

    it('dos «en vivo» seguidos, sin corte entre medio, no piden nada', async () => {
        const fetchFalso = servidor({ estado: 200 });
        render(<Sonda />);
        act(() => cambiarConexion?.('en_vivo'));
        act(() => cambiarConexion?.('en_vivo'));
        await avanzar(5_000);

        expect(leerEstado().necesitaReconciliar).toBe(false);
        expect(fetchFalso).not.toHaveBeenCalled();
    });
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" despliegue-menos-corte 4 --rojo 'npm run test:js -- resources/js/consola/sala/useSalaEnVivo.test.tsx'
```

**Paso 3 — implementación.** En `resources/js/consola/sala/useSalaEnVivo.ts`, reemplazar

```ts
        let ultima: EstadoDeConexion = 'conectando';
        let estuvoCaida = false;
        const soltarConexion = observarConexion(echo, (estado) => {
            if (estado === 'caido') {
                estuvoCaida = true;
            }
            // `caido` es la causa; lo que la sala muestra y hace es la contingencia.
            despachar({ tipo: 'conexion', conexion: estado === 'caido' ? 'contingencia' : estado });
            if (estado === 'en_vivo' && (estuvoCaida || ultima === 'caido')) {
                estuvoCaida = false;
                // Pedir el estado tras una reconexión: lo perdido no vuelve solo.
                // Después de `conexion`, para que el sondeo ya esté detenido.
                despachar({ tipo: 'reconciliar' });
            }
            ultima = estado;
        });
```

por

```ts
        let ultima: EstadoDeConexion = 'conectando';
        let estuvoCaida = false;
        let yaEstuvoEnVivo = false;
        const soltarConexion = observarConexion(echo, (estado) => {
            if (estado === 'caido') {
                estuvoCaida = true;
            }
            // `caido` es la causa; lo que la sala muestra y hace es la contingencia.
            despachar({ tipo: 'conexion', conexion: estado === 'caido' ? 'contingencia' : estado });
            if (estado === 'en_vivo') {
                /*
                 * Pedir el estado en TODA reconexión, no solo tras llegar a
                 * «caído»: un corte de menos de 10 s (el reinicio de Reverb en
                 * un despliegue) nunca llega a «caído», y lo emitido en ese
                 * hueco no vuelve solo. La primera conexión no pide nada (el
                 * estado de arranque es reciente), salvo que antes hubiera
                 * caído. Después de `conexion`, para que el sondeo ya esté
                 * detenido; el rebote de 2 s junta las reconexiones seguidas.
                 */
                if (ultima !== 'en_vivo' && (yaEstuvoEnVivo || estuvoCaida)) {
                    despachar({ tipo: 'reconciliar' });
                }
                yaEstuvoEnVivo = true;
                estuvoCaida = false;
            }
            ultima = estado;
        });
```

Y en el comentario de cabecera del archivo, reemplazar «hasta que el tiempo real vuelve; entonces deja de\n * consultar y reconcilia una vez.» manteniendo el sentido y agregando una frase: «Y en toda reconexión del WebSocket, aunque el corte haya sido corto, reconcilia una vez.» No se toca `echo.ts` (el plazo de 10 s para «caído» no cambia), ni el store, ni el panel Filament.

**Paso 4 — verde y commit:**

```bash
bash "$S/verificar.sh" despliegue-menos-corte 4 'npm run test:js -- resources/js/consola/sala/useSalaEnVivo.test.tsx resources/js/consola/sala/echo.test.ts resources/js/consola/sala/contingencia.test.ts resources/js/consola/sala/store.test.ts'
bash "$S/verificar.sh" despliegue-menos-corte 4 'npx tsc --noEmit'
```

Commit: `fix(sala): reconcilia el estado en toda reconexión del WebSocket, no solo tras diez segundos de caída`.

## Tarea 5: documentar el despliegue con menos corte

**Archivos:**

- Modificar: `docs/DESPLIEGUE.md` (una subsección nueva dentro de «## Desplegar», justo antes de «### Migraciones: nunca solas», y una frase en esa sección)

**Paso 1 — el texto.** Agregar la subsección `### Despliegue con menos corte` con estos contenidos, en este orden y sin inventar cifras:

1. **Qué hace el paso, en orden** (los doce puntos del contrato de la Tarea 2, en prosa corta).
2. **Qué se reinicia y cuántas veces:** la app, una vez (corte HTTP medido); el worker, una vez y al final, con hasta 330 s para terminar el trabajo en curso; Reverb, una vez y solo si cambió `composer.json`, `composer.lock`, `Dockerfile`, `docker/`, los dos compose, `config/`, `bootstrap/`, `app/Providers/`, `routes/channels.php` o el `.env`. Excepción: si cambia la clave de Redis, Redis y sus tres clientes se recrean juntos y el worker una segunda vez al final.
3. **Cómo forzar que Reverb se recree en el próximo despliegue:** borrar `.huella-reverb-desplegada` en la carpeta de despliegue.
4. **Qué publica el resumen del run** (las cuatro líneas: sin responder, convivencia con el esquema migrado, worker, Reverb) y cómo leerlas: el sondeo es de 1 por segundo con 2 s de espera, así que la resolución es de 1 a 3 s.
5. **Migraciones aditivas:** la regla (toda migración convive con la versión anterior), qué se permite, qué no, el renombre en tres entregas, la marca `// contraer: <por qué ya es seguro>` y el test `tests/Unit/MigracionesAditivasTest.php`. Lo que el candado no ve (un `NOT NULL` sin valor por defecto, una restricción nueva).
6. **Caddy del servidor (paso manual, una vez, como root):** el bloque «Pasos manuales del arquitecto → Caddy» de este plan, copiado literal (respaldo, edición, `caddy adapt`, `caddy validate`, `systemctl reload caddy`, comprobación y vuelta atrás), con la advertencia de que el Caddyfile es único para todas las islas.
7. **Guion del primer despliegue con este cambio:** el bloque «Guion del primer despliegue real» de este plan, copiado literal.

En «### Migraciones: nunca solas», agregar una frase: la compuerta se evalúa antes de construir y el `migrate --force` corre justo antes de recrear la app.

**Paso 2 — verificación y commit:**

```bash
bash "$S/verificar.sh" despliegue-menos-corte 5 'grep -q "^### Despliegue con menos corte" docs/DESPLIEGUE.md && grep -q "lb_try_duration 30s" docs/DESPLIEGUE.md && grep -q "caddy validate" docs/DESPLIEGUE.md && grep -q "huella-reverb-desplegada" docs/DESPLIEGUE.md && grep -q "// contraer:" docs/DESPLIEGUE.md && grep -q "stop_grace_period" docs/DESPLIEGUE.md'
bash "$S/verificar.sh" despliegue-menos-corte 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ChangelogTest.php'
```

Si `ChangelogTest` exige una entrada en `CHANGELOG.md` para este cambio, se agrega bajo «Sin publicar» una línea por tarea (1 a 4) y se incluye `CHANGELOG.md` en este commit.

Commit: `docs(despliegue): documenta el despliegue con menos corte, el paso de Caddy y el guion del primer despliegue`.

## Verificación final

Después del commit de la Tarea 5, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" despliegue-menos-corte final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" despliegue-menos-corte final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" despliegue-menos-corte final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" despliegue-menos-corte final './vendor/bin/pint --test'
bash "$S/verificar.sh" despliegue-menos-corte final 'npm run test:js'
bash "$S/verificar.sh" despliegue-menos-corte final 'npx tsc --noEmit'
bash "$S/verificar.sh" despliegue-menos-corte final 'actionlint -shellcheck= -pyflakes= -ignore "label .* is unknown" .github/workflows/imagen.yml'
bash "$S/verificar.sh" despliegue-menos-corte final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" despliegue-menos-corte final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" despliegue-menos-corte final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|node_modules/|public/build/)")"'
```

- Las dos primeras son la suite de Pest en dos mitades por orden alfabético (un solo proceso agota los 512M de `phpunit.xml`). Entre las dos cubren `tests/Unit` y todo `tests/Feature`.
- Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `<<BASE>>` con el mismo comando; si allá también falla, se anota en `reporte.md` y no se toca.
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` en un commit `style(...)` aparte.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan. Del detector de patrones solo obliga un hallazgo con `conveniencia.conveniente == true`.
- En `.superpowers/minimax/despliegue-menos-corte/reporte.md`: `git log --oneline -6` y las últimas 30 líneas de `verificacion.txt`.

### Pasos manuales del arquitecto (NO son del constructor)

**Caddy del servidor (etapa 0 del diseño).** Independiente del código: se puede hacer antes o después del merge. Como root en el VPS, en horario sin turno crítico. El Caddyfile es único para todas las islas: si `caddy adapt` o `caddy validate` fallan, se restaura y no se recarga.

```bash
ssh graneros
F=/etc/caddy/Caddyfile
R="$F.antes-lb-try-seguridad-$(date +%Y%m%d%H%M%S)"
cp -p "$F" "$R"
sed -i -E '/^seguridad\.municipalidadgraneros\.cl \{/,/^\}/ {
  s|^([[:space:]]*)reverse_proxy 127\.0\.0\.1:8051 \{$|&\n\1    lb_try_duration 10s\n\1    lb_try_interval 250ms|
  s|^([[:space:]]*)reverse_proxy 127\.0\.0\.1:8050 \{$|&\n\1    lb_try_duration 30s\n\1    lb_try_interval 250ms|
}' "$F"
diff "$R" "$F"            # exactamente 4 líneas agregadas, 2 por upstream, dentro del sitio de Seguridad
caddy adapt --config "$F" --adapter caddyfile >/dev/null && caddy validate --config "$F" --adapter caddyfile \
  && systemctl reload caddy || { cp -p "$R" "$F"; echo "RESTAURADO, sin recargar"; }
systemctl is-active caddy
curl -fsS -o /dev/null -w '%{http_code}\n' https://seguridad.municipalidadgraneros.cl/up
```

- Qué cambia: sin contenedor escuchando, Caddy reintenta la conexión cada 250 ms hasta 30 s (10 s en el WebSocket) en vez de contestar 502. Límite conocido (documentación de `reverse_proxy` de Caddy 2: `lb_retry_match`): si la conexión se alcanzó a abrir y falló después, solo se reintentan los GET; un POST enviado justo en ese instante puede recibir 502 igual.
- Vuelta atrás: `cp -p "$R" /etc/caddy/Caddyfile && caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile && systemctl reload caddy`.
- `caddy validate` corre como root y abre los archivos de log de cada sitio: si deja alguno con dueño root, `chown caddy:caddy /var/log/caddy/*.log` antes de recargar.

**Guion del primer despliegue real** (sin ensayo, es la primera prueba completa). Elegir una entrega chica, fuera de cambio de turno, con alguien mirando la sala:

1. Antes: `ssh graneros 'docker inspect -f "{{.Config.StopTimeout}}" seguridad-graneros-app-worker'` (vacío o 10 hoy); anotar `docker ps --format "{{.Names}} {{.Image}} {{.Status}}" | grep seguridad`.
2. Durante (run de `imagen.yml`): en el log deben aparecer, en este orden, «Migraciones pendientes…», `build transcriptor vision`, (si aplica) «se migra ahora», `up -d --force-recreate app`, «⏱  Sin responder en …», `up -d --force-recreate worker reverb`. Una pestaña de `/consola/sala` abierta debe pasar por «conectando» y volver sola, con la cola al día.
3. Después: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh run view <id> -R muni-graneros/seguridad-graneros` y leer el resumen: segundos sin responder (esperado: menos que los 13 a 37 s de hoy no es exigible; lo exigible es que el número EXISTA), convivencia con el esquema migrado (esperado: menos de 2 min), «Worker: recreado una vez», «Reverb recreado: sí» (primer despliegue: no hay huella).
4. En el VPS: `docker inspect -f "{{.Config.StopTimeout}}" seguridad-graneros-app-worker` → `330`; `docker ps` → app, worker y reverb con la imagen del SHA nuevo y «healthy»; `ls -la <RUTA_DESPLIEGUE>/.huella-reverb-desplegada` existe; Horizon procesa (`docker exec seguridad-graneros-app-worker php artisan horizon:status` → running).
5. Segundo despliegue (una entrega que solo toque vistas, JS o tests): el resumen debe decir «Reverb recreado: no» y `docker ps` debe mostrar a Reverb con la imagen del despliegue ANTERIOR y más tiempo arriba que la app. Si dice «sí» sin que haya cambiado nada de lo que carga, el `.env` materializado no es estable entre corridas: anotarlo, no es una regresión (es el comportamiento de hoy).
6. Si algo sale mal: el paso vuelve atrás solo (recrea `app worker reverb` con la imagen anterior). Para volver a la versión anterior del workflow: revertir el merge y desplegar; `.huella-reverb-desplegada` sobrante es inofensivo.

## Lo que nunca se afloja

- **La vuelta atrás.** `volver_atras` sigue armada desde antes del primer cambio, sigue recreando `app worker reverb` (y Redis si su clave no coincide) con la imagen anterior y sigue fallando el job. Solo gana la línea que detiene el sondeo. Ninguna expectativa de vuelta atrás de `DespliegueVuelveAtrasTest.php` se cambia.
- **Migraciones nunca solas.** `APLICAR_MIGRACIONES` sigue siendo la compuerta humana; sin ella no se migra, y ahora tampoco se construye. `migrate:status --pending=3` y sus tres desenlaces no cambian. El candado nuevo no migra ni autoriza nada.
- **Redis.** La validación de la clave, `alinear_clave_redis`, `redis_al_dia` y la regla «Redis solo se recrea si hace falta» no se tocan. Ninguna clave ni resumen de clave se imprime; el resumen del `.env` tampoco.
- **El respaldo** antes de tocar nada, en 600 y con poda a 37 días, queda donde está.
- **La espera de salud** sigue siendo «healthy» del contenedor con techo (`esperar_sano`) más `URL_SALUD`; ahora también se exige para el worker y para Reverb cuando se recrean.
- **Sin duda no se salta nada.** Sin huella, con git mudo, con el contenedor de Reverb no sano o con la lista de servicios vacía, el guion toma el camino conservador (recrear o abortar sin tocar).
- **El plazo de «caído» de la sala (10 s) y la contingencia** no cambian: la reconciliación en toda reconexión se SUMA.
- **Los tests no se debilitan.** Los archivos nuevos se copian tal cual; del arnés solo cambian las tres expectativas listadas.

## Fuera de alcance

- Azul/verde (dos `app`, dos puertos, volumen de assets, `lb_policy first`, salud activa en Caddy) y el ambiente de ensayo: etapas 2 y 3 del diseño. No hay recursos hasta el próximo año.
- Editar `/etc/caddy/Caddyfile`, recargar Caddy, o cualquier acción sobre el VPS: es el paso manual del arquitecto de arriba.
- `stop_grace_period` en `app` o `reverb`; separar `schedule:work` en su propio servicio; un segundo proceso Reverb con traspaso.
- Construir transcriptor y vision «solo si cambiaron»: con caché tardan 3 a 5 s y moverlos antes de migrar ya saca los 13 minutos de la ventana.
- Mover el guion a un script versionado con bats, y llevar esto al scaffold y a las otras islas (etapa 5).
- La reconciliación del panel Filament (`echo.js`, `mapa.js`, `aviso-denuncia.js`) y un retardo aleatorio por cliente al reconciliar.
- Detectar en el candado un `NOT NULL` sin valor por defecto o restricciones nuevas; reescribir o marcar las cinco migraciones anteriores.
- `git push`, PR, merge, despliegue, `gh`, y cambiar variables o environments de GitHub.

PLAN_LISTO
