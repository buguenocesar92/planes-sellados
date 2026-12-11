# Plan: el despliegue de dispositivos-graneros recrea `app` y `worker` cuando cambia el `.env`, y el runbook deja de pedir el parche de la cookie en Caddy

- Repo: `/home/cesar/Dev/muni/dispositivos-graneros` (entidad: Municipalidad de Graneros).
- Slug: `secretos-recrean`.
- Base: `origin/develop` en `8584327e1d379ff1e8b0c8e499ce074af1409ff0` (refrescada el 2026-11-16). Todos los
  números de línea de este plan son de ese commit.
- El checkout principal está en otra rama (`bugfix/claude-correo-en-log-2026-10-29`): trabajar en un worktree
  nuevo desde `origin/develop` (rama sugerida `fix/secretos-recrean-2026-11-16`), con `sesion estado .` antes.
- **Todos los tests de este plan leen archivos por texto (o corren un fragmento de shell con un `docker`
  falso): ninguno consulta la base de datos.** Los de `tests/Unit` ni siquiera arrancan Laravel.
  `tests/Feature/RutasPublicasTest.php` arranca la aplicación (lee las rutas) pero no hace consultas. Se
  corren con `tools/dev/test-aislado.sh` solo porque es el ejecutor estándar del repo (PHP 8.5 de la imagen;
  el host tiene 8.4); la base que ese script crea no se usa.

## Diagnóstico

### Problema 1: un cambio solo de secretos no llega al contenedor

1. `docker-compose.prod.yml:57` (servicio `app`) y `docker-compose.prod.yml:107` (servicio `worker`) montan
   `./.env:/app/.env.host:ro`: el `.env` **del servidor** como archivo único de solo lectura. Un bind mount de
   archivo queda atado al inodo que existía al crear el contenedor. (Precisión sobre el enunciado: el archivo
   del servidor es `.env`; `.env.host` es el nombre **dentro** del contenedor.)
2. `docker/docker-entrypoint.prod.sh:28-32` copia `/app/.env.host` a `/app/.env` **solo al arrancar**, y
   `docker/docker-entrypoint.prod.sh:79` compila `config:cache` con esa copia.
3. `.github/workflows/desplegar.yml:260-284`, paso «Materializar los secretos de producción», corre
   `"$SECRETOS/bin/materializar.sh" dispositivos "$(pwd)"` (línea 284). Ese script escribe el `.env` con
   `install -m 600` (archivo nuevo, inodo nuevo). Además `.github/workflows/desplegar.yml:359-371`
   (`actualizar_env`, paso «Generar el ACL de Redis») vuelve a reemplazar `.env` con `install -m 0600` en
   **cada** despliegue: el inodo cambia siempre, aunque el contenido sea idéntico.
4. `.github/workflows/desplegar.yml:674`: `APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE up -d`. Con el mismo SHA de
   imagen y la misma configuración de compose no recrea nada. Compose solo nota un cambio de secretos cuando
   toca una variable que el compose interpola (`APP_URL`, `DB_*`, `REDIS_PASSWORD`, `OCTANE_WORKERS`:
   `docker-compose.prod.yml:64-82`); `SESSION_SECURE_COOKIE` no es una de ellas.
5. Lo que sigue tampoco lo arregla: `.github/workflows/desplegar.yml:684` (`$EJEC config:cache`) y `:700`
   (`$EJEC octane:reload`) corren dentro del contenedor contra el `/app/.env` viejo; `:705`
   (`$COMPOSE restart worker`) reinicia el worker, cuyo entrypoint vuelve a copiar el inodo viejo. El run
   termina en verde (`:716-724`, salud por `/up`) con la aplicación en el valor anterior.
6. Cómo se invoca compose: `.github/workflows/desplegar.yml:403`
   (`COMPOSE="docker compose --env-file .env -f docker-compose.yml -f docker-compose.prod.yml"`),
   `APP_IMAGE` exportada en `:409`, `working-directory: ${{ vars.RUTA_DESPLIEGUE }}` en `:374`, como el usuario
   de la isla (runner self-hosted, Docker rootless, `:182`). Los artisan van con
   `$COMPOSE exec -T --user www-data app php artisan` (`:680`).
7. Vuelta atrás: función `volver_atras` en `.github/workflows/desplegar.yml:562-598`, trampa `EXIT` armada en
   `:599` y desarmada en `:722`. Cubre cualquier fallo posterior, incluida la recreación que agrega este plan.
8. Nombres fijos de contenedor: `dispositivos-graneros-app-frankenphp` (`docker-compose.yml:3`) y
   `dispositivos-graneros-app-worker` (`docker-compose.yml:74`). La imagen es Alpine
   (`Dockerfile:175`, `dunglas/frankenphp:1.13.2-php8.5-alpine`): `sha256sum` viene con busybox.

**Mecanismo elegido.** Antes del `up` general, comparar en silencio el sha256 del `.env` del servidor con el
del `/app/.env` de `app` y de `worker`; solo si difieren (o si no se puede leer), correr
`up -d --no-deps --force-recreate app worker`. Se compara contra `/app/.env` (la copia que la aplicación
realmente cargó) y no contra `/app/.env.host`: así también se detecta un `.env` reescrito en el mismo inodo,
caso en que `/app/.env.host` ya mostraría el contenido nuevo y la copia seguiría vieja. Además, el candado
existente `tests/Unit/WorkflowDeDespliegueTest.php:146-153` prohíbe la cadena `.env.host` dentro del paso
«Desplegar y verificar».

**Candados existentes que leen el workflow y que el fragmento debe respetar** (ninguno obliga a cambiarse):

- `tests/Unit/WorkflowDeDespliegueTest.php:146-153`: el paso no contiene `.env.host`.
- `tests/Unit/WorkflowDeDespliegueTest.php:174-211`: el primer `APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE up -d`
  seguido de salto de línea va antes de `esperar_sano "$CONTENEDOR_APP"`, y la **primera** aparición de
  `config:cache`, `route:cache`, `event:cache`, `view:cache`, `permission:cache-reset` y `octane:reload`
  (comentarios incluidos) va después. Por eso el comentario nuevo no nombra ningún artisan ni `esperar_sano`.
- `tests/Unit/WorkflowDeDespliegueTest.php:213-245`: `migrate --force` aparece una sola vez y antes del `up`.
- `tests/Unit/WorkflowDeDespliegueTest.php:372-380`: sin `cache:clear`.
- `tests/Feature/HigieneDeDespliegueTest.php:232-269`: ningún `$COMPOSE` antes de `export APP_IMAGE=`.
- `tests/Feature/WorkflowDeDespliegueTest.php:22-37` y `:49-64`: sin marcas de secreto (`sk-`, `ghp_`, …) ni
  nombres de otros sistemas en líneas de código.
- `tests/Unit/DespliegueVuelveAtrasTest.php`: ejecuta el paso real con `docker`, `git`, `curl` y `sleep`
  falsos. Su `docker` falso no contesta nada a `sha256sum`, así que en esa batería el `.env` siempre figura
  desfasado y la recreación siempre corre. Sus afirmaciones siguen valiendo; la Tarea 1 le agrega un caso.

### Problema 2: runbook y test piden un parche que ya no existe

1. `README-despliegue.md:310`: el bloque de Caddy documentado trae
   `header_down Set-Cookie "^(.*)$" "$1; Secure"`.
2. `README-despliegue.md:347-350`: la viñeta dice que la app entrega la cookie sin `Secure` y que el arreglo
   del secreto está «pendiente». Ya no es cierto: el secreto trae `SESSION_SECURE_COOKIE=true` y la línea se
   quitó del Caddy del VPS.
3. `tests/Feature/RutasPublicasTest.php:83` exige esa línea dentro del bloque (y el título del test, `:62`,
   habla de «la cookie segura»).
4. `README-despliegue.md:216` ya declara `SESSION_SECURE_COOKIE=true # el sitio va por HTTPS` en el bloque
   `ini` de «Secretos de producción» (el único bloque `ini` del archivo), pero ningún test lo fija.
   `config/session.php:176` lee `'secure' => env('SESSION_SECURE_COOKIE')`.
5. Patrón existente para candados de configuración por texto: `tests/Feature/PuertosDeProduccionTest.php`,
   `tests/Unit/DockerComposeProduccionTest.php` y `tests/Unit/WorkflowDeDespliegueTest.php:318-325`
   (leen `README-despliegue.md` con `dirname(__DIR__, 2)`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un paso de despliegue y una corrección de documentación; no hay estructura de código que diseñar.

## Tarea 1

**Objetivo:** el paso «Desplegar y verificar» recrea `app` y `worker` cuando el `.env` del servidor no es el
que cargaron, y solo en ese caso.

**Archivos:** `tests/Unit/DespliegueRecreaSiCambianSecretosTest.php` (nuevo),
`.github/workflows/desplegar.yml`, `tests/Unit/DespliegueVuelveAtrasTest.php`, `README-despliegue.md`.

### 1.1 Test primero (rojo)

Crear `tests/Unit/DespliegueRecreaSiCambianSecretosTest.php` con este contenido completo. No usa base de
datos ni arranca Laravel; el fragmento de shell es POSIX y se corre con `sh`, así que también corre en la
imagen de desarrollo (Alpine, sin bash).

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * Un cambio SOLO de secretos tiene que llegar a los contenedores.
 *
 * El compose de producción monta el `.env` del servidor como archivo único de
 * solo lectura y el entrypoint lo copia a `/app/.env` al arrancar. Cada
 * despliegue reemplaza ese archivo (inodo nuevo) y, con el mismo SHA de imagen,
 * `up -d` no recrea nada: el 2026-11-16 se cambió SESSION_SECURE_COOKIE, el run
 * terminó en verde y la aplicación siguió con el valor anterior.
 *
 * El paso «Desplegar y verificar» compara el `.env` del servidor con el que
 * cargó cada contenedor y recrea `app` y `worker` solo si difieren: recrear es
 * un corte del servicio, así que no puede ir en cada despliegue.
 *
 * Se lee el workflow por texto y se corre su función real con un `docker`
 * falso. No toca la base de datos.
 */
const SECRETOS_CONDICION = 'if env_desfasado app || env_desfasado worker; then';

const SECRETOS_RECREAR = 'APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE up -d --no-deps --force-recreate app worker';

function secretosGuionDelDespliegue(): string
{
    $flujo = Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/desplegar.yml');

    foreach ($flujo['jobs']['desplegar']['steps'] as $paso) {
        if (($paso['name'] ?? '') === 'Desplegar y verificar') {
            return (string) $paso['run'];
        }
    }

    throw new RuntimeException('no está el paso «Desplegar y verificar»');
}

/** El guion sin las líneas de comentario: lo que de verdad se ejecuta. */
function secretosGuionSinComentarios(): string
{
    return implode("\n", array_filter(
        explode("\n", secretosGuionDelDespliegue()),
        static fn (string $linea): bool => ! str_starts_with(ltrim($linea), '#'),
    ));
}

/**
 * Corre la función `env_desfasado` y el bloque que decide la recreación, tal
 * como están en el workflow, con un `docker` falso que contesta el resumen que
 * «cargó» cada contenedor.
 *
 * @param  string  $app  'igual' (el mismo .env), 'otro', 'falla' (el contenedor no existe) o 'vacio'
 * @param  string  $worker  ídem
 * @return array{recrea: bool, codigo: int, bitacora: string, salida: string, resumen: string}
 */
function secretosDecidirConDockerFalso(string $app, string $worker): array
{
    $guion = secretosGuionDelDespliegue();
    preg_match('/^(env_desfasado\(\) \{.*?^\})\s*$/ms', $guion, $funcion);
    preg_match('/^if env_desfasado app \|\| env_desfasado worker; then\n.*?^fi$/ms', $guion, $bloque);
    expect($funcion)->not->toBeEmpty('no encuentro la función env_desfasado en el paso «Desplegar y verificar»');
    expect($bloque)->not->toBeEmpty('no encuentro el bloque que decide la recreación');

    $dir = sys_get_temp_dir().'/secretos-'.bin2hex(random_bytes(4));
    mkdir("$dir/bin", 0777, true);
    file_put_contents("$dir/.env", "SESSION_SECURE_COOKIE=true\n");
    $resumen = (string) hash_file('sha256', "$dir/.env");
    $bitacora = "$dir/bitacora";
    touch($bitacora);

    file_put_contents("$dir/bin/docker", <<<'SH'
#!/bin/sh
echo "docker $*" >> "$BITACORA"
responder() {
    case "$1" in
        falla) exit 1 ;;
        vacio) ;;
        *) echo "$1  /app/.env" ;;
    esac
}
case "$*" in
    *"exec -T app sha256sum /app/.env") responder "$EN_APP" ;;
    *"exec -T worker sha256sum /app/.env") responder "$EN_WORKER" ;;
esac
exit 0
SH);
    chmod("$dir/bin/docker", 0755);

    $valor = static fn (string $caso): string => match ($caso) {
        'igual' => $resumen,
        'otro' => str_repeat('0', 64),
        default => $caso,
    };

    $proceso = new Process(
        ['sh', '-c', "COMPOSE='docker compose'\nIMAGEN=ghcr.io/muni/dispositivos\nSHA=abc\n".$funcion[1]."\n".$bloque[0]],
        $dir,
        [
            'PATH' => "$dir/bin:".getenv('PATH'),
            'BITACORA' => $bitacora,
            'EN_APP' => $valor($app),
            'EN_WORKER' => $valor($worker),
        ],
    );
    $proceso->setTimeout(30)->run();

    $resultado = [
        'recrea' => str_contains((string) file_get_contents($bitacora), '--force-recreate'),
        'codigo' => (int) $proceso->getExitCode(),
        'bitacora' => (string) file_get_contents($bitacora),
        'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
        'resumen' => $resumen,
    ];

    (new Process(['rm', '-rf', $dir]))->run();

    return $resultado;
}

it('compara el .env del servidor con el que cargó cada contenedor, sin imprimir nada', function (): void {
    $codigo = secretosGuionSinComentarios();

    expect($codigo)
        ->toContain('env_desfasado() {')
        ->toContain('sha256sum < .env')
        ->toContain('$COMPOSE exec -T "$servicio" sha256sum /app/.env')
        ->toContain(SECRETOS_CONDICION);

    // El resumen de un archivo de secretos no va al log, ni entero ni en parte:
    // ninguna línea que imprima usa las variables que lo guardan, y el paso no
    // activa la traza de bash.
    expect($codigo)
        ->not->toMatch('/^\s*(echo|printf)\b[^\n]*en_(host|contenedor)/m')
        ->not->toMatch('/^\s*set\s+-[a-z]*x/m');

    // El candado de WorkflowDeDespliegueTest sigue valiendo: el paso lee el
    // .env materializado, nunca uno armado a mano.
    expect(secretosGuionDelDespliegue())->not->toContain('.env.host');
});

it('recrea solo app y worker, solo dentro de la condición y antes del up general', function (): void {
    $codigo = secretosGuionSinComentarios();

    // Una única línea ejecutable con --force-recreate, y es exactamente esta:
    // sin nombrar servicios recrearía también la base y Redis.
    $conRecreacion = array_values(array_filter(
        array_map('trim', explode("\n", $codigo)),
        static fn (string $linea): bool => str_contains($linea, '--force-recreate'),
    ));
    expect($conRecreacion)->toBe([SECRETOS_RECREAR]);

    $condicion = strpos($codigo, SECRETOS_CONDICION);
    $recrear = strpos($codigo, SECRETOS_RECREAR);
    $migrar = strpos($codigo, 'php artisan migrate --force');
    $up = strpos($codigo, 'APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE up -d'."\n");

    expect($condicion)->not->toBeFalse('falta la condición que decide la recreación')
        ->and($recrear)->not->toBeFalse()
        ->and($migrar)->not->toBeFalse()
        ->and($up)->not->toBeFalse()
        // Después de la compuerta de migraciones, antes de levantar la imagen.
        ->and($condicion)->toBeGreaterThan($migrar)
        ->and($recrear)->toBeGreaterThan($condicion)
        ->and($recrear)->toBeLessThan($up);

    // Entre la condición y la recreación no se cierra el `if`: la recreación
    // nunca corre fuera de él.
    $entre = substr($codigo, (int) $condicion, (int) $recrear - (int) $condicion);
    expect($entre)->not->toMatch('/^\s*fi\s*$/m');
});

it('el comentario del workflow dice que recrear es un corte y que va solo cuando el .env cambió', function (): void {
    expect(secretosGuionDelDespliegue())
        ->toContain('solo cuando el .env cambió')
        ->toContain('corte del servicio')
        ->toContain('NUNCA se imprime');
});

it('decide la recreación según lo que cargó cada contenedor', function (string $app, string $worker, bool $recrea): void {
    $r = secretosDecidirConDockerFalso($app, $worker);

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['recrea'])->toBe($recrea, $r['bitacora']);

    if ($recrea) {
        expect($r['bitacora'])
            ->toContain('compose up -d --no-deps --force-recreate app worker')
            ->not->toMatch('/force-recreate[^\n]*\b(db|redis)\b/');
    }

    // Ni el resumen del .env del servidor ni el del contenedor salen al log.
    expect($r['salida'])
        ->not->toContain($r['resumen'])
        ->not->toContain(str_repeat('0', 64));
})->with([
    'app y worker cargaron el .env vigente: no se corta el servicio' => ['igual', 'igual', false],
    'app cargó un .env anterior' => ['otro', 'igual', true],
    'worker cargó un .env anterior' => ['igual', 'otro', true],
    'el contenedor de app no existe' => ['falla', 'igual', true],
    'no se pudo leer el .env del contenedor' => ['vacio', 'vacio', true],
]);

it('el runbook explica que un cambio solo de secretos recrea app y worker', function (): void {
    $runbook = (string) file_get_contents(dirname(__DIR__, 2).'/README-despliegue.md');

    expect($runbook)
        ->toContain('Un cambio solo de secretos')
        ->toContain('--force-recreate app worker');
});
```

Verificación en rojo (falla porque el workflow todavía no tiene `env_desfasado`):

```bash
S=~/.claude/skills/minimax-con-arquitecto-claude/scripts
bash "$S/verificar.sh" secretos-recrean 1 --rojo 'tools/dev/test-aislado.sh secretos-recrean tests/Unit/DespliegueRecreaSiCambianSecretosTest.php'
```

### 1.2 Cambio en `.github/workflows/desplegar.yml`

Insertar el fragmento siguiente **entre la línea 665 y el comentario de la línea 667**, es decir, después del
`fi` que cierra `if [ -n "$MIGRAR" ]; then … fi` (líneas 663-665) y de la línea en blanco 666, y antes del
comentario que empieza con «# Sin `--wait`: `up -d` a secas devuelve el control…» (línea 667). La indentación es de **10
espacios** (el bloque `run: |` del paso); el cuerpo de la función y del `if` lleva 4 más. El fragmento termina
con una línea en blanco. No se cambia ninguna línea existente: el `up -d` de la línea 674 queda igual.

```yaml
          # ── Secretos: recrear app y worker SOLO si el .env cambió ────────────
          # El compose monta el .env del servidor como archivo único de solo
          # lectura y el entrypoint lo copia a /app/.env al ARRANCAR. Los pasos
          # anteriores (materializar y ACL) reemplazan ese archivo con `install`:
          # inodo nuevo en el servidor, y el contenedor se queda con el viejo.
          # Con el mismo SHA de imagen `up -d` no recrea nada: el run termina en
          # verde y la aplicación sigue con los secretos anteriores (2026-11-16,
          # SESSION_SECURE_COOKIE). Reiniciar tampoco sirve: el entrypoint vuelve
          # a copiar el inodo viejo.
          #
          # Se compara el .env del servidor con el /app/.env que cargó cada
          # contenedor y se recrea solo cuando el .env cambió: `--force-recreate`
          # es un corte del servicio mientras Octane vuelve a arrancar, así que
          # NO va en cada despliegue. Solo `app` y `worker`, con `--no-deps`: la
          # base y Redis no se tocan. Si el contenedor no existe o no deja leer
          # el archivo se da por desfasado: ahí no hay servicio que cortar.
          #
          # La comparación es por sha256 y en silencio: el resumen vive en dos
          # variables locales y NUNCA se imprime, ni entero ni en parte.
          env_desfasado() {
              local servicio="$1"
              local en_host
              local en_contenedor
              en_host="$(sha256sum < .env | cut -d' ' -f1)"
              en_contenedor="$($COMPOSE exec -T "$servicio" sha256sum /app/.env 2>/dev/null | cut -d' ' -f1 || true)"
              [ -z "$en_host" ] || [ "$en_host" != "$en_contenedor" ]
          }

          if env_desfasado app || env_desfasado worker; then
              echo "::notice::El .env del servidor no es el que cargaron los contenedores: se recrean app y worker (corte breve) para que tomen los secretos nuevos."
              APP_IMAGE="${IMAGEN}:${SHA}" $COMPOSE up -d --no-deps --force-recreate app worker
          else
              echo "El .env es el mismo que cargaron app y worker: no se fuerza la recreación."
          fi

```

Restricciones del texto (las vigilan candados existentes): el fragmento **no** puede contener `.env.host`,
`migrate --force`, `cache:clear`, `esperar_sano`, ni el nombre de ningún artisan (`config:cache`,
`route:cache`, `event:cache`, `view:cache`, `permission:cache-reset`, `octane:reload`), ni siquiera en
comentarios. Copiarlo tal cual.

Por qué va ahí y así:

- Después de la compuerta de migraciones y antes del `up -d` general (línea 674): si además cambió la imagen,
  la recreación ya usa la imagen nueva y el `up -d` siguiente no vuelve a recrear (una sola recreación).
- Dentro de la trampa `volver_atras` (armada en la línea 599): si la recreación falla, se vuelve atrás.
- `esperar_sano` (línea 675), las cachés (684-687), `octane:reload` (700) y `restart worker` (705) siguen
  corriendo después, ya contra el contenedor recreado.
- El sha256 completo **no se imprime**: no hace falta para diagnosticar (el `::notice::` dice qué pasó) y un
  resumen de un archivo de secretos en un log permite confirmar valores candidatos fuera de línea.

### 1.3 Cambio en `tests/Unit/DespliegueVuelveAtrasTest.php`

Esa batería ejecuta el paso real; su `docker` falso no contesta el `sha256sum`, así que la recreación siempre
corre ahí. Dos ediciones:

1. En el dataset del test «vuelve a la versión anterior, rearma cachés y verifica su salud si falla el paso
   indicado» (líneas 137-144), agregar una entrada después de `'levantar db y redis'`:

   ```php
       'recrear app y worker por secretos nuevos' => ['up -d --no-deps --force-recreate app worker'],
   ```

2. En el test «un despliegue sano deja la imagen nueva, el checkout del SHA y la marca, sin volver» (líneas
   98-110), agregar antes de `->and($r['marca'])->toBe(VUELTA_SHA_NUEVO);`:

   ```php
           // Con el .env desfasado se recrean app y worker, nunca la base ni Redis.
           ->and($r['bitacora'])->toContain('up -d --no-deps --force-recreate app worker')
           ->and($r['bitacora'])->not->toMatch('/force-recreate[^\n]*\b(db|redis)\b/')
   ```

(Estos tests se omiten donde no hay bash, como hoy; en el CI corren.)

### 1.4 Cambio en `README-despliegue.md`

En «Secretos de producción: la fuente de verdad es `secretos-graneros`», insertar este párrafo después de la
línea 204 (`sigue siendo manual: hay que crearlo.`) y de su línea en blanco, antes de
`Lo que ese archivo tiene que traer, …` (línea 206):

```markdown
**Un cambio solo de secretos también llega a los contenedores.** El compose monta el `.env`
como archivo único y el entrypoint lo copia a `/app/.env` al arrancar, así que un contenedor
que no se recrea sigue con el `.env` anterior aunque el despliegue termine en verde. El paso
«Desplegar y verificar» compara el `.env` del servidor con el que cargaron `app` y `worker`
(por sha256, sin imprimirlo) y, solo si difieren, corre
`up -d --no-deps --force-recreate app worker` antes de compilar las cachés. Es un corte breve
mientras Octane arranca; por eso no se hace en cada despliegue. Para aplicar un secreto nuevo
sin cambio de código: «Run workflow» de «Despliegue» sobre `main`.

```

### 1.5 Verificación en verde

```bash
bash "$S/verificar.sh" secretos-recrean 1 'tools/dev/test-aislado.sh secretos-recrean tests/Unit/DespliegueRecreaSiCambianSecretosTest.php tests/Unit/DespliegueVuelveAtrasTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Unit/DespliegueTrasElCiTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php'
bash "$S/verificar.sh" secretos-recrean 1 'set -o pipefail; python3 -c "import yaml; d = yaml.safe_load(open(\".github/workflows/desplegar.yml\")); print(next(p[\"run\"] for p in d[\"jobs\"][\"desplegar\"][\"steps\"] if p.get(\"name\") == \"Desplegar y verificar\"))" | bash -n /dev/stdin'
bash "$S/verificar.sh" secretos-recrean 1 'tools/dev/test-aislado.sh secretos-recrean --pint'
```

El segundo comando valida de una vez la sintaxis del YAML (falla si no parsea o si falta el paso) y la del
shell del paso con `bash -n`.

### 1.6 Commit

```bash
git commit --only -m "fix(despliegue): recrear app y worker cuando cambia el .env materializado" \
  -m "Un cambio solo de secretos dejaba el despliegue en verde y la aplicación con el valor anterior: el .env va montado como archivo único y con el mismo SHA de imagen compose no recrea nada. El paso compara el .env del servidor con el que cargó cada contenedor y recrea solo si difieren, porque recrear es un corte." \
  -- .github/workflows/desplegar.yml tests/Unit/DespliegueRecreaSiCambianSecretosTest.php tests/Unit/DespliegueVuelveAtrasTest.php README-despliegue.md
```

Mensaje en español, Conventional Commits, **sin ninguna atribución a una IA** (ni `Co-Authored-By` ni
«Generated with»). El archivo nuevo necesita `git add tests/Unit/DespliegueRecreaSiCambianSecretosTest.php`
antes (`--only` no toma rutas sin seguimiento).

## Tarea 2

**Objetivo:** el runbook y los tests dejan de pedir `header_down Set-Cookie` en Caddy y pasan a exigir que
**no** esté; queda fijado que la cookie `Secure` la pone la aplicación con `SESSION_SECURE_COOKIE=true`.

**Archivos:** `tests/Feature/RutasPublicasTest.php`, `tests/Unit/CookieSeguraEnProduccionTest.php` (nuevo),
`README-despliegue.md`.

### 2.1 Tests primero (rojo)

**a)** En `tests/Feature/RutasPublicasTest.php`, reemplazar el segundo test completo (líneas 62-85) por este.
El primero (`las rutas que no exigen login…`, líneas 46-60) y la cabecera no cambian.

```php
it('el bloque de Caddy del despliegue publica todo el sitio, con la IP real del visitante y sin parchar la cookie', function () {
    $readme = (string) file_get_contents(base_path('README-despliegue.md'));

    preg_match('/```caddy\n\s*dispositivos\.municipalidadgraneros\.cl \{.*?\n\s*```/s', $readme, $coincidencia);
    expect($coincidencia)->not->toBeEmpty('falta el bloque de Caddy de dispositivos en el runbook');

    $bloque = $coincidencia[0];

    // Desde 2026-11-16 el panel es público: el bloque no filtra por red. Si
    // alguien vuelve a poner un matcher de VPN acá, quien inscribe teléfonos
    // sin VPN se queda fuera y este test lo avisa.
    expect($bloque)
        ->not->toContain('remote_ip')
        ->not->toContain('respond 404')
        ->not->toContain('@publico');

    // Lo que sostiene la seguridad del panel en el borde: la IP real del
    // visitante tras Cloudflare (límite de intentos del login) y el código de
    // inscripción fuera del log de acceso.
    expect($bloque)
        ->toContain('header_up X-Forwarded-For {client_ip}')
        ->toContain('delete c');

    // La cookie de sesión con «Secure» la pone la APLICACIÓN
    // (SESSION_SECURE_COOKIE=true en el .env de producción), no Caddy. La línea
    // `header_down Set-Cookie … Secure` fue un parche mientras el secreto estaba
    // mal y se quitó del VPS el 2026-11-16: reponerla tapa un .env mal
    // configurado en vez de mostrarlo.
    expect($bloque)
        ->not->toContain('header_down')
        ->not->toContain('Set-Cookie');
});
```

**b)** Crear `tests/Unit/CookieSeguraEnProduccionTest.php` con este contenido completo (mismo estilo que
`tests/Unit/WorkflowDeDespliegueTest.php:318-325`; no arranca Laravel ni usa base de datos):

```php
<?php

declare(strict_types=1);

/**
 * La cookie de sesión con «Secure» la pone la aplicación, no el proxy.
 *
 * Mientras el secreto de producción traía SESSION_SECURE_COOKIE en falso, el
 * Caddy del VPS le agregaba «; Secure» a cada Set-Cookie. Corregido el secreto
 * (2026-11-16), ese parche se quitó: el runbook tiene que pedir el valor en el
 * `.env` de producción y decir cómo comprobarlo SIN pasar por Caddy, para que
 * un `.env` mal configurado se note en vez de quedar tapado en el borde.
 *
 * Lee archivos por texto: no toca la base de datos.
 */
function cookieSeguraRunbook(): string
{
    return (string) file_get_contents(dirname(__DIR__, 2).'/README-despliegue.md');
}

it('el runbook declara SESSION_SECURE_COOKIE=true entre lo que el .env de producción tiene que traer', function (): void {
    preg_match_all('/```ini\n(.*?)\n```/s', cookieSeguraRunbook(), $bloques);

    $deProduccion = array_values(array_filter(
        $bloques[1],
        static fn (string $bloque): bool => str_contains($bloque, 'APP_ENV=production'),
    ));

    expect($deProduccion)->toHaveCount(1, 'no encuentro el bloque ini del .env de producción en el runbook');
    expect($deProduccion[0])
        ->toMatch('/^SESSION_SECURE_COOKIE=true(\s|$)/m')
        ->not->toMatch('/^SESSION_SECURE_COOKIE=false/m');
});

it('el runbook dice que la cookie Secure la pone la aplicación y cómo comprobarlo sin pasar por Caddy', function (): void {
    expect(cookieSeguraRunbook())
        ->toContain('la pone la aplicación, no Caddy')
        ->toContain("curl -sI -H 'X-Forwarded-Proto: https' http://127.0.0.1:8090/admin/login | grep -i set-cookie");
});

it('el runbook ya no da por pendiente el arreglo del secreto', function (): void {
    expect(cookieSeguraRunbook())
        ->not->toContain('fuerza en el borde hasta corregir')
        ->not->toContain('Corregido el secreto, esta línea se puede quitar');
});

it('la aplicación lee el atributo Secure de SESSION_SECURE_COOKIE', function (): void {
    $config = (string) file_get_contents(dirname(__DIR__, 2).'/config/session.php');

    expect($config)->toContain("'secure' => env('SESSION_SECURE_COOKIE')");
});
```

Nota honesta sobre el rojo: el primer test de (b) y el último **nacen en verde** (`README-despliegue.md:216` y
`config/session.php:176` ya cumplen); son candados nuevos, no reproducen un fallo. El rojo de la tarea lo dan
el test de (a) (`header_down` sigue en el bloque) y el segundo y tercero de (b).

Verificación en rojo:

```bash
bash "$S/verificar.sh" secretos-recrean 2 --rojo 'tools/dev/test-aislado.sh secretos-recrean tests/Feature/RutasPublicasTest.php'
bash "$S/verificar.sh" secretos-recrean 2 --rojo 'tools/dev/test-aislado.sh secretos-recrean tests/Unit/CookieSeguraEnProduccionTest.php'
```

### 2.2 Cambios en `README-despliegue.md`

Los números de línea son los de `origin/develop`; la Tarea 1 insertó 9 líneas más arriba (tras la 204), así
que en el archivo ya editado todo lo de abajo queda 9 líneas más abajo. Ubicar por el texto.

**a) Línea 216** (bloque `ini` de «Secretos de producción»). Reemplazar

```ini
SESSION_SECURE_COOKIE=true # el sitio va por HTTPS
```

por

```ini
SESSION_SECURE_COOKIE=true # obligatorio: la cookie de sesión sale con Secure desde la aplicación, no desde Caddy
```

**b) Línea 310** (bloque de Caddy). Eliminar la línea completa:

```caddy
           header_down Set-Cookie "^(.*)$" "$1; Secure"
```

El `reverse_proxy` queda así (el resto del bloque no cambia):

```caddy
       reverse_proxy 127.0.0.1:8090 {
           header_up X-Forwarded-For {client_ip}
       }
```

**c) Líneas 347-350** (la viñeta `header_down Set-Cookie … Secure`). Eliminar esas cuatro líneas, de modo que
la lista quede con dos viñetas (`header_up …` y `format filter … delete c`), e insertar **después** de la
viñeta `format filter … delete c` (líneas 351-352), antes del párrafo `Comprobar desde fuera de la VPN …`
(línea 354), este texto, con su sangría de 3 espacios y una línea en blanco antes y después:

````markdown
   **La cookie de sesión con `Secure` la pone la aplicación, no Caddy.**
   `SESSION_SECURE_COOKIE=true` es requisito del `.env` de producción (ver «Secretos de
   producción») y con él Laravel entrega las cookies con `secure`. El bloque **no** lleva
   `header_down Set-Cookie`: fue un parche mientras el secreto estaba mal, se quitó del Caddy
   del VPS el 2026-11-16 y no hay que reponerlo (lo vigila `RutasPublicasTest`); reescribir
   `Set-Cookie` en el borde tapa un `.env` mal configurado en vez de mostrarlo. Se comprueba
   **sin pasar por Caddy**, en el VPS:

   ```bash
   curl -sI -H 'X-Forwarded-Proto: https' http://127.0.0.1:8090/admin/login | grep -i set-cookie
   ```

   Las dos cookies tienen que traer `secure`. Si falta, el problema está en el secreto o en
   que el contenedor no lo tomó (ver «Un cambio solo de secretos», en «Secretos de
   producción»), no en Caddy.
````

**d) Línea 358.** Reemplazar la línea

```markdown
   → 200, con las dos cookies terminadas en `Secure`;
```

por

```markdown
   → 200, con las dos cookies con `secure` (lo pone la aplicación);
```

No tocar nada más del runbook.

### 2.3 Verificación en verde

```bash
bash "$S/verificar.sh" secretos-recrean 2 'tools/dev/test-aislado.sh secretos-recrean tests/Feature/RutasPublicasTest.php tests/Unit/CookieSeguraEnProduccionTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Unit/DespliegueRecreaSiCambianSecretosTest.php tests/Feature/PuertosDeProduccionTest.php'
bash "$S/verificar.sh" secretos-recrean 2 'set -o pipefail; git grep -n "header_down" -- README-despliegue.md | python3 -c "import sys; lineas = sys.stdin.read().splitlines(); assert len(lineas) == 1 and \"fue un parche\" in open(\"README-despliegue.md\").read(), lineas; print(\"header_down solo en la explicación\")"'
bash "$S/verificar.sh" secretos-recrean 2 'tools/dev/test-aislado.sh secretos-recrean --pint'
```

### 2.4 Commit

```bash
git add tests/Unit/CookieSeguraEnProduccionTest.php
git commit --only -m "docs(despliegue): la cookie Secure la pone la aplicación, no Caddy" \
  -m "El runbook y RutasPublicasTest exigían header_down Set-Cookie en el bloque de Caddy, un parche de cuando el secreto traía SESSION_SECURE_COOKIE en falso. El secreto ya está corregido y la línea se quitó del VPS: el test pasa a exigir que no vuelva y el runbook explica cómo comprobar la cookie sin pasar por Caddy." \
  -- README-despliegue.md tests/Feature/RutasPublicasTest.php tests/Unit/CookieSeguraEnProduccionTest.php
```

Mensaje en español, Conventional Commits, sin atribución a ninguna IA.

### 2.5 Verificaciones finales

```bash
bash "$S/verificar.sh" secretos-recrean final 'tools/dev/test-aislado.sh secretos-recrean tests/Unit tests/Feature/RutasPublicasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/PuertosDeProduccionTest.php'
bash "$S/verificar.sh" secretos-recrean final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" secretos-recrean final 'red-team-fuzzer --base origin/develop .'
bash "$S/verificar.sh" secretos-recrean final 'universal-pattern-detector --with-semgrep --base origin/develop .'
```

(`phpstan.neon` analiza `app` y `tools`, no `tests/`: PHPStan confirma que no se rompió nada, no revisa los
tests nuevos.)

### Criterios de aceptación

1. Con `app` y `worker` cargados con el mismo `.env` que el del servidor, el paso **no** ejecuta
   `--force-recreate` (test «app y worker cargaron el .env vigente»): un despliegue normal no agrega cortes.
2. Si `app` o `worker` cargaron otro `.env`, o no se puede leer, se ejecuta exactamente
   `up -d --no-deps --force-recreate app worker`, una vez, antes del `up -d` general; nunca toca `db` ni
   `redis`.
3. Ningún resumen sha256, ni entero ni parcial, aparece en la salida del paso; el paso no contiene `set -x`.
4. El comentario del workflow dice que recrear es un corte y que va solo cuando el `.env` cambió.
5. Si la recreación falla, `volver_atras` actúa (dataset nuevo de `DespliegueVuelveAtrasTest`).
6. El YAML parsea y el shell del paso pasa `bash -n`.
7. Todos los candados existentes del workflow siguen en verde sin haberlos relajado
   (`WorkflowDeDespliegueTest` de Unit y de Feature, `HigieneDeDespliegueTest`, `DespliegueTrasElCiTest`,
   `WorkflowRunRamaRealTest`).
8. El bloque de Caddy del runbook no contiene `header_down` ni `Set-Cookie`, y conserva
   `header_up X-Forwarded-For {client_ip}` y `delete c`, sin `remote_ip`, `respond 404` ni `@publico`.
9. El runbook declara `SESSION_SECURE_COOKIE=true` en el bloque `ini` de producción, dice que la cookie
   `Secure` la pone la aplicación y trae el `curl` literal contra `127.0.0.1:8090`.
10. Dos commits locales, uno por tarea, con `git commit --only -- <rutas>`, sin atribución a IA. PHPStan y
    los dos escáneres sin hallazgos altos.

## Fuera de alcance

- El Caddy del VPS (`/etc/caddy/Caddyfile`): ya está sin la línea; no se toca ni se consulta.
- El repositorio `secretos-graneros` (ni `materializar.sh` ni el archivo cifrado) y cualquier `.env`.
- Push, PR, merge, disparo de workflows y despliegue: este plan termina en dos commits locales.
- Conectarse al servidor de producción.
- Otros repos del ecosistema con el mismo patrón de `.env` montado como archivo único (candidato a
  `variante-en-ecosistema` / `propagador` después, con autorización).
- El `environment:` de compose, el entrypoint y el `Dockerfile`: no cambian.
- Corregir el paso 4 de «Qué hace el despliegue, en orden» (`README-despliegue.md:28-30`), que todavía dice
  `up -d --wait` aunque el workflow ya no lo usa para `app`: desfase previo, ajeno a estos dos problemas.
- Revertir secretos en la vuelta atrás: `volver_atras` vuelve imagen y checkout, no el `.env` materializado.

PLAN_LISTO
