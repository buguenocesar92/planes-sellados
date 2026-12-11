# Plan: sacar la credencial de Composer/GitHub de los contenedores de producción de discapacidad-graneros

Repo: `/home/cesar/Dev/muni/discapacidad-graneros` (entidad: Municipalidad de Graneros). Slug: `token-fuera`.
Base: `origin/main` en `0b8ef5a` (es lo que corre en producción). `origin/develop` (`aa042b3`) está 7 commits DETRÁS de
`main` y 0 adelante: se trabaja como **hotfix desde `origin/main`**, en un worktree nuevo, rama
`hotfix/claude-token-fuera-20261117`, con PR hacia `main`. El checkout principal está en un `develop` local 116 commits
atrasado y con cambios ajenos sin commitear: no se toca.

## Diagnóstico

Verificado en producción el 2026-11-16: los contenedores `discapacidad-graneros-frankenphp`, `-worker` y `-reverb`
tienen `COMPOSER_AUTH` definida y no vacía (token de GitHub de larga vida con lectura sobre repos privados). Queda a la
vista en `docker inspect`, en cualquier `docker exec`, y la heredan Octane, los workers de cola y Reverb.

- `docker-compose.prod.yml:82-85` (servicio `app`): comentario «Token para instalar el paquete privado… en runtime» y
  `- COMPOSER_AUTH=${COMPOSER_AUTH:-}`.
- `docker-compose.prod.yml:122` (servicio `worker`): `- COMPOSER_AUTH=${COMPOSER_AUTH:-}`.
- `docker-compose.prod.yml:155` (servicio `reverb`): `- COMPOSER_AUTH=${COMPOSER_AUTH:-}`.
- `docker-compose.yml` (base) NO la define: solo `COMPOSER_HOME=/tmp/composer` (líneas 39 y 124). El único `env_file`
  del base es el de `reverb` (línea 171) y producción ya lo vacía (`docker-compose.prod.yml:139`, `env_file: !override []`).
- De dónde sale el valor: el job `deploy` (`.github/workflows/ci-cd.yml:609`) NO exporta `COMPOSER_AUTH` (su `env:` es
  `GHCR_USER`, `GHCR_TOKEN`, `DEPLOY_BRANCH`, `DEPLOY_SHA`, `IMAGEN`, `RUTA_DESPLIEGUE`, `APLICAR_MIGRACIONES`, líneas
  642-651). Materializa el `.env` de la isla desde `secretos-graneros` (`ci-cd.yml:711`,
  `sops --decrypt … inclusion/produccion.enc.env > .env.nuevo`, y `mv .env.nuevo .env` en la 742) y `docker compose`
  interpola `${COMPOSER_AUTH:-}` leyendo ese `.env`. `COMPOSER_AUTH` figura por nombre en
  `secretos-graneros:inclusion/produccion.enc.env` (`origin/main` `9bb6b36`); `COMPOSER_GH_TOKEN` no figura ahí.
- Nadie la usa en ejecución: `docker/docker-entrypoint.prod.sh:36-42` solo corre `composer install` si falta
  `/app/vendor`, y es el único uso de Composer del script (no hay `dump-autoload` ni `package:discover` en el arranque;
  `docker/supervisord.conf` tampoco llama a Composer).
- `/app/vendor` siempre está en producción: el job `build-and-push` instala las dependencias en el runner
  (`ci-cd.yml:545-564`, con `composer config --global`, fuera del contexto del build) y el `Dockerfile` las copia
  (`Dockerfile:25` `COPY vendor ./vendor` en la etapa de assets y `Dockerfile:98` `COPY . .` en la final; `.dockerignore`
  no excluye `vendor`). No hay secreto de BuildKit ni `ARG` con token: el token nunca entra a la imagen. En producción
  los tres servicios montan solo `./.env:/app/.env.host:ro` y `graneros_storage:/app/storage`
  (`docker-compose.prod.yml:55-60`, `108-110`, `148-150`, con `volumes: !override`): nada tapa `/app/vendor`.
- Límite del cambio de código (para el arquitecto, no para el constructor): como `COMPOSER_AUTH` está en el `.env` de la
  isla, el valor seguirá dentro de los contenedores como ARCHIVO (`/app/.env.host` y su copia `/app/.env`) hasta que se
  borre del secreto en `secretos-graneros`. Este plan quita la variable del entorno de los procesos; el borrado del
  secreto y la rotación del token son pasos operativos posteriores, fuera de este repo.
- Tests existentes que leen estos archivos como texto y deben seguir en verde (ninguno afirma nada sobre las líneas que
  cambian): `tests/Feature/Seguridad/RedisAutenticadoTest.php`, `tests/Feature/Seguridad/DespliegueConRespaldoTest.php:128-138`,
  `tests/Feature/ArranqueDeProduccionTest.php:87-92`, `tests/Feature/Seguridad/SiembraDeProduccionSinPersonasTest.php:58-65`,
  `tests/Feature/Seguridad/AuditoriaDeDependenciasBloqueaTest.php:24-27`, `tests/Unit/MitigacionPhp2ShellTest.php`,
  `tests/Unit/ImagenDeProduccionTest.php`, `tests/bash/redis-reinicio.bats`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es dejar de pasar una credencial a contenedores que no la usan; no hay estructura de código que diseñar.

## Tarea 1

Quitar `COMPOSER_AUTH` del entorno de los servicios de producción y hacer que el entrypoint de producción no instale
dependencias: si falta `/app/vendor`, aborta. Tres archivos: uno nuevo (el test) y dos modificados.

**Precondiciones (no se corre Composer en ningún momento: ni `install`, ni `update`, ni `dump-autoload`).**
El worktree nuevo no trae `vendor/`. Se COPIA (no enlace simbólico: Pest toma como raíz del proyecto el directorio real
de `vendor`, `vendor/pestphp/pest/bin/pest:144`) desde un árbol que esté al día con `origin/main`:
`cp -a /tmp/ai-worktrees/discapacidad-graneros-base-parchada/vendor vendor`. El `vendor/` del checkout principal NO
sirve: está atrasado y el arranque de los tests muere en `app/Models/User.php:69`. Si esa ruta ya no existe, detenerse
y reportarlo; no instalar. `vendor/` está en `.gitignore`: no entra al commit.

**Paso 1 — test candado, escrito primero.** Crear `tests/Unit/CredencialDeComposerFueraDelContenedorTest.php` con
exactamente este contenido (Pest, solo texto, sin Docker ni base de datos; `tests/Unit` no usa el `TestCase` de Laravel,
por eso `dirname(__DIR__, 2)` y no `base_path()`):

```php
<?php

declare(strict_types=1);

/*
 * El 2026-11-16 se comprobó en producción que los tres contenedores de la
 * aplicación (app, worker y reverb) llevaban COMPOSER_AUTH en su entorno: un
 * token de GitHub de larga vida, con lectura sobre repositorios privados, a la
 * vista en `docker inspect`, en cualquier `docker exec` y heredado por Octane y
 * por los workers de cola. Nadie lo usaba: vendor/ viene horneado en la imagen
 * y el entrypoint solo instalaba dependencias si faltaba.
 *
 * Estos tests leen los archivos como texto, sin Docker y sin base de datos.
 * Ojo con `toContain()` de Pest, que recibe VARIOS patrones y no un mensaje:
 * por eso se compara a mano y el mensaje va en `toBe()`/`toBeTrue()`.
 */

$raiz = dirname(__DIR__, 2);

/** Nombres con los que una credencial de GitHub o de Composer llega a un proceso. */
$credenciales = 'COMPOSER_AUTH|COMPOSER_GH_TOKEN|GITHUB_TOKEN|GH_TOKEN';

/**
 * Las líneas de un archivo que NO son comentario, con su número de línea real.
 *
 * @return array<int, string>
 */
$lineasDeCodigo = static function (string $ruta): array {
    $lineas = file($ruta, FILE_IGNORE_NEW_LINES);
    expect($lineas)->toBeArray("No se pudo leer {$ruta}.");

    $codigo = [];
    foreach ((array) $lineas as $indice => $linea) {
        if (preg_match('/^\s*#/', (string) $linea) === 1) {
            continue;
        }
        $codigo[$indice + 1] = (string) $linea;
    }

    return $codigo;
};

/** El bloque de un servicio del compose (de `  nombre:` hasta el servicio siguiente). */
$bloqueDeServicio = static function (string $contenido, string $servicio): string {
    preg_match(
        '/^  '.preg_quote($servicio, '/').':\R(.*?)(?=^  [a-zA-Z0-9_-]+:\R|^[a-z]+:\R|\z)/ms',
        $contenido,
        $coincidencia,
    );

    return $coincidencia[0] ?? '';
};

it('ningún servicio del compose recibe una credencial de GitHub o de Composer', function (string $archivo) use ($raiz, $credenciales, $lineasDeCodigo): void {
    $culpables = [];

    foreach ($lineasDeCodigo($raiz.'/'.$archivo) as $numero => $linea) {
        // `- NOMBRE=valor`, `- NOMBRE` (paso directo desde el host) y `NOMBRE: valor`.
        $laDefine = preg_match('/^\s*(?:-\s*)?["\']?(?:'.$credenciales.')["\']?\s*(?:=|:|$)/', $linea) === 1;
        // `${NOMBRE}`, `${NOMBRE:-}` o `$NOMBRE` interpolados en cualquier otro valor.
        $laInterpola = preg_match('/\$\{?(?:'.$credenciales.')\b/', $linea) === 1;

        if ($laDefine || $laInterpola) {
            $culpables[] = "{$archivo}:{$numero}: ".trim($linea);
        }
    }

    expect($culpables)->toBe(
        [],
        'El compose de producción se aplica ENCIMA del base: ninguno de los dos puede pasar a un contenedor un token que la aplicación no usa en ejecución.'
    );
})->with(['docker-compose.prod.yml', 'docker-compose.yml']);

it('ningún servicio de producción hereda el .env entero por env_file', function () use ($raiz, $bloqueDeServicio): void {
    $base = (string) file_get_contents($raiz.'/docker-compose.yml');
    $produccion = (string) file_get_contents($raiz.'/docker-compose.prod.yml');

    preg_match_all('/^  ([a-zA-Z0-9_-]+):\R/m', $base, $servicios);
    expect($servicios[1])->not->toBe([], 'No se encontró ningún servicio en docker-compose.yml.');

    foreach ($servicios[1] as $servicio) {
        if (preg_match('/^\s+env_file:/m', $bloqueDeServicio($base, $servicio)) !== 1) {
            continue;
        }

        expect(str_contains($bloqueDeServicio($produccion, $servicio), 'env_file: !override []'))->toBeTrue(
            "El servicio «{$servicio}» carga el .env por env_file en el compose base: en producción hay que vaciarlo, o cada variable del .env —credenciales incluidas— aparece en su entorno."
        );
    }
});

it('el entrypoint de producción no instala dependencias en el arranque', function () use ($raiz, $lineasDeCodigo): void {
    $culpables = [];

    foreach ($lineasDeCodigo($raiz.'/docker/docker-entrypoint.prod.sh') as $numero => $linea) {
        if (preg_match('/\bcomposer\s+(?:install|update|require|create-project)\b/', $linea) === 1) {
            $culpables[] = "docker/docker-entrypoint.prod.sh:{$numero}: ".trim($linea);
        }
    }

    expect($culpables)->toBe(
        [],
        'Instalar en el arranque exige una credencial dentro del contenedor. vendor/ viene en la imagen; si falta, se aborta.'
    );
});

it('el entrypoint de producción aborta si la imagen no trae vendor/', function () use ($raiz): void {
    $script = (string) file_get_contents($raiz.'/docker/docker-entrypoint.prod.sh');

    $aborta = preg_match(
        '/^if \[ ! -d "?\/app\/vendor"? \]; then\R(?:(?!^fi$).*\R)*?[ \t]+exit 1\R(?:(?!^fi$).*\R)*?^fi$/m',
        $script,
        $bloque,
    ) === 1;

    expect($aborta)->toBeTrue('Falta el bloque que corta el arranque con `exit 1` cuando no existe /app/vendor.');
    expect(preg_match('/^[ \t]+echo .*\/app\/vendor.*>&2$/m', $bloque[0] ?? ''))->toBe(
        1,
        'El aborto tiene que decir por stderr qué falta (/app/vendor), para que el log del despliegue lo explique.'
    );
});

it('el entrypoint de producción se desprende de las credenciales antes de ejecutar nada', function () use ($raiz, $lineasDeCodigo): void {
    $codigo = $lineasDeCodigo($raiz.'/docker/docker-entrypoint.prod.sh');

    $lineaDelUnset = null;
    foreach ($codigo as $numero => $linea) {
        if (preg_match('/^unset\s/', $linea) === 1
            && preg_match('/\sCOMPOSER_AUTH\b/', $linea) === 1
            && preg_match('/\sCOMPOSER_GH_TOKEN\b/', $linea) === 1
            && preg_match('/\sGITHUB_TOKEN\b/', $linea) === 1
            && preg_match('/\sGH_TOKEN\b/', $linea) === 1) {
            $lineaDelUnset = $numero;
            break;
        }
    }

    expect($lineaDelUnset)->not->toBeNull(
        'Falta `unset COMPOSER_AUTH COMPOSER_GH_TOKEN GITHUB_TOKEN GH_TOKEN` en una sola línea y sin sangría (fuera de cualquier condicional).'
    );

    // Lo primero que el script EJECUTA (no asignaciones ni la definición de la
    // función): todo lo que corra antes del unset heredaría la credencial.
    $primeraOrden = null;
    foreach ($codigo as $numero => $linea) {
        if (preg_match('/^(?:if|cp|mkdir|chown|chmod|rm|echo|until|exec|php|su-exec|como_app)\b/', $linea) === 1) {
            $primeraOrden = $numero;
            break;
        }
    }

    expect($primeraOrden)->not->toBeNull('No se reconoció la primera orden del entrypoint.');
    expect($lineaDelUnset < $primeraOrden)->toBeTrue(
        "El unset (línea {$lineaDelUnset}) tiene que ir antes de la primera orden del script (línea {$primeraOrden})."
    );
});
```

Rojo (tiene que fallar: 4 de los 6 casos, los del compose de producción y los tres del entrypoint):

```
bash "$S/verificar.sh" token-fuera 1 --rojo 'php vendor/bin/pest tests/Unit/CredencialDeComposerFueraDelContenedorTest.php'
```

**Paso 2 — `docker-compose.prod.yml`.** Tres ediciones; no se toca ninguna otra línea.

Servicio `app` — ANTES (líneas 81-85):

```yaml
      - DB_PASSWORD=${DB_PASSWORD:?DB_PASSWORD es obligatoria}
      # Token para instalar el paquete privado laravel-muni-shared en runtime
      # (el entrypoint corre composer install si no hay vendor/). Formato JSON:
      # {"github-oauth":{"github.com":"<PAT>"}}. Se define en el .env del host.
      - COMPOSER_AUTH=${COMPOSER_AUTH:-}
```

DESPUÉS:

```yaml
      - DB_PASSWORD=${DB_PASSWORD:?DB_PASSWORD es obligatoria}
      # Acá NO va ninguna credencial de Composer ni de GitHub: vendor/ viene
      # horneado en la imagen y el entrypoint aborta si falta, en vez de
      # instalarlo. Candado: tests/Unit/CredencialDeComposerFueraDelContenedorTest.php.
```

Servicio `worker` — ANTES (líneas 121-123):

```yaml
      - HOME=/tmp
      - COMPOSER_AUTH=${COMPOSER_AUTH:-}
      - DB_PASSWORD=${DB_PASSWORD:?DB_PASSWORD es obligatoria}
```

DESPUÉS:

```yaml
      - HOME=/tmp
      - DB_PASSWORD=${DB_PASSWORD:?DB_PASSWORD es obligatoria}
```

Servicio `reverb` — ANTES (líneas 154-156):

```yaml
      - DB_PASSWORD=${DB_PASSWORD:?DB_PASSWORD es obligatoria}
      - COMPOSER_AUTH=${COMPOSER_AUTH:-}
    # Unir Reverb a la red compartida para que el ingress central alcance el
```

DESPUÉS:

```yaml
      - DB_PASSWORD=${DB_PASSWORD:?DB_PASSWORD es obligatoria}
    # Unir Reverb a la red compartida para que el ingress central alcance el
```

**Paso 3 — `docker/docker-entrypoint.prod.sh`.** Dos ediciones.

(a) El `unset`, justo después de `set -e` — ANTES (líneas 9-11):

```sh
set -e

APP_USER=www-data
```

DESPUÉS:

```sh
set -e

# Defensa en profundidad: ninguna credencial de Composer ni de GitHub pasa de
# acá. El compose de producción ya no las entrega; si una vuelve a colarse en el
# entorno (un override, un `docker run -e`), no la heredan artisan, Octane, los
# workers de cola ni Reverb. No la borra de `docker inspect`: eso solo se logra
# no pasándola. Candado: tests/Unit/CredencialDeComposerFueraDelContenedorTest.php.
unset COMPOSER_AUTH COMPOSER_GH_TOKEN GITHUB_TOKEN GH_TOKEN

APP_USER=www-data
```

(b) El bloque de `vendor/` — ANTES (líneas 36-42):

```sh
if [ ! -d "/app/vendor" ]; then
    echo "📦 Instalando dependencias de Composer (producción)..."
    # Sin desactivar el bloqueo de advisories de Composer: si el lock trae una
    # dependencia con aviso de seguridad, que se note acá y no en producción
    # sirviendo.
    composer install --no-interaction --prefer-dist --optimize-autoloader --no-dev
fi
```

DESPUÉS (mismo criterio que `dispositivos-graneros`, `docker/docker-entrypoint.prod.sh:35-44`; el mensaje no puede
contener la orden de instalación literal, porque el candado la busca en todo el script):

```sh
# vendor/ viene HORNEADO en la imagen: el CI instala las dependencias antes del
# build y el Dockerfile las copia. El arranque de producción no instala nada:
# hacerlo exigiría una credencial de GitHub dentro del contenedor y dejaría el
# arranque dependiendo de la red. Si falta, la imagen está mal construida y
# fallar es mejor que reinstalar en silencio.
if [ ! -d "/app/vendor" ]; then
    echo "✘ Falta /app/vendor: la imagen de producción debe traer las dependencias instaladas (las hornea el CI antes del build). No se instalan en el arranque. Revisar el job build-and-push y volver a desplegar." >&2
    exit 1
fi
```

**Verificación de la tarea** (en este orden; todas con código 0):

```
bash "$S/verificar.sh" token-fuera 1 'php vendor/bin/pest tests/Unit/CredencialDeComposerFueraDelContenedorTest.php'
bash "$S/verificar.sh" token-fuera 1 'sh -n docker/docker-entrypoint.prod.sh'
bash "$S/verificar.sh" token-fuera 1 'DB_PASSWORD=ficticia DB_ROOT_PASSWORD=ficticia APP_URL=http://localhost docker compose --env-file /dev/null -f docker-compose.yml -f docker-compose.prod.yml config -q'
bash "$S/verificar.sh" token-fuera 1 'php vendor/bin/pest tests/Unit/EntrypointDeDesarrolloNoTocaProduccionTest.php tests/Unit/ImagenDeProduccionTest.php tests/Unit/MitigacionPhp2ShellTest.php'
```

El `config -q` no necesita secretos: los valores son ficticios y `--env-file /dev/null` impide que lea un `.env`. No
existe `tools/dev/test-aislado.sh` en este repo; los tests de `tests/Feature` que leen estos archivos necesitan la base
`graneros_test` y los corre el CI del PR (jobs `test` y `redis-reinicio`), no este plan. No usar `shellcheck -S error`
sobre el entrypoint: ya falla hoy por SC2145 en una línea que este plan no toca.

**Verificación `final`** (base del diff: `origin/main`):

```
bash "$S/verificar.sh" token-fuera final 'php vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" token-fuera final 'red-team-fuzzer --base origin/main .'
bash "$S/verificar.sh" token-fuera final 'universal-pattern-detector --with-semgrep --base origin/main .'
bash "$S/verificar.sh" token-fuera final 'git diff --name-only origin/main...HEAD | sort | tr "\n" " " | grep -qx "docker-compose.prod.yml docker/docker-entrypoint.prod.sh tests/Unit/CredencialDeComposerFueraDelContenedorTest.php "'
```

**Criterios de aceptación.**

1. El test candado falló antes del cambio (`--rojo` con salida 0) y pasa después: 6 casos en verde.
2. `docker-compose.prod.yml` y `docker-compose.yml` no nombran `COMPOSER_AUTH`, `COMPOSER_GH_TOKEN`, `GITHUB_TOKEN` ni
   `GH_TOKEN` fuera de comentarios.
3. `docker/docker-entrypoint.prod.sh` no ejecuta `composer install`/`update`/`require`; sin `/app/vendor` escribe el
   motivo por stderr y sale con 1; hace el `unset` antes de su primera orden.
4. El diff contra `origin/main` toca exactamente esos tres archivos. No cambian `Dockerfile`, `docker-compose.yml`,
   `docker-entrypoint.sh` (desarrollo), los workflows ni `composer.json`/`composer.lock`.
5. Ningún valor de secreto aparece en el diff, en los mensajes de commit ni en `verificacion.txt`.

**Commits** (locales, en español, Conventional Commits, con `git commit --only -- <rutas>`, sin `Co-Authored-By` ni
ninguna mención o atribución a una IA; no se hace push ni PR desde la construcción):

1. `test(seguridad): candado para que ninguna credencial de GitHub llegue a los contenedores de producción`
   — `tests/Unit/CredencialDeComposerFueraDelContenedorTest.php`.
2. `fix(seguridad): deja de pasar COMPOSER_AUTH a los contenedores de producción`
   — `docker-compose.prod.yml` y `docker/docker-entrypoint.prod.sh`. Cuerpo: el token quedaba en `docker inspect` y lo
   heredaban Octane y los workers sin que nadie lo usara; el entrypoint aborta si falta `vendor/` en vez de instalar.

## Fuera de alcance

- Borrar `COMPOSER_AUTH` de `secretos-graneros` (`inclusion/produccion.enc.env`) y rotar el token en GitHub: pasos
  operativos del dueño, posteriores al merge. Nadie lee, descifra ni imprime el `.env` ni el secreto en este plan.
- Redesplegar, tocar el VPS o cualquier contenedor en ejecución; push, PR, merge y tag.
- `control-acceso-graneros`, `credenciales-graneros` y `feria-graneros` (mismo patrón; se propagan aparte).
- Quitar el binario de Composer de la imagen (`Dockerfile:89-90`) o mover la instalación a una etapa `vendor` del
  `Dockerfile` como en `dispositivos-graneros`.
- El entrypoint de desarrollo (`docker-entrypoint.sh`) y `docker-compose.yml`.
- El secreto `COMPOSER_GH_TOKEN` de GitHub Actions y `.github/dependabot.yml`: se usan en el runner, no en contenedores.
- Sincronizar `develop` con `main` (7 commits de diferencia) y corregir el SC2145 preexistente del entrypoint.
- Correr `composer install`, `update` o `dump-autoload` en cualquier parte.

PLAN_LISTO
