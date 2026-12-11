# Plan: el token de Composer no se escribe en disco (scaffold-laravel-filament-pwa)

Slug `token-composer`. Base: `origin/develop`, en `2415a9e` al preparar el plan. Rama `fix/token-composer-sin-disco`.
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Los números de línea son de esa ref: si la rama base avanzó,
ubicar cada bloque por su texto (los ANTES son literales y únicos salvo donde se indica).

## Diagnóstico

- **Workflows (parte A).** `.github/workflows/ci.yml:119` (job de tests, paso «Instalar dependencias», bloque 114-122) y
  `.github/workflows/ci.yml:265` (paso «Instalar dependencias PHP», bloque 260-268) hacen
  `composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"`: el token queda escrito en el `auth.json` global del
  home del runner y lo pueden leer todos los pasos siguientes del job (tests, npm, Playwright). El secreto llega por
  `env: COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}` (`ci.yml:112` y `ci.yml:258`), sin fallback a
  `secrets.GITHUB_TOKEN`: no hay fallback que conservar y la línea `env:` no se toca. Ningún paso usa `set -x`.
  Después de instalar, el job solo corre `composer audit`, que no necesita credenciales.
- `.github/workflows/generador.yml:121` (paso «Instalar dependencias», bloque 116-124, idéntico al de `ci.yml`) y `.github/workflows/generador.yml:171` (paso «Instalar dependencias del proyecto generado», `working-directory: /tmp/sistema-de-prueba`, sin rama `else`). Hoy el segundo es redundante (el `--global` del primero ya dejó el token en el home); con `COMPOSER_AUTH` cada paso necesita el suyo, porque la variable muere con el shell del paso. `generador.yml` NO viaja al proyecto generado (`generador/Operaciones/Exclusiones.php:107`); `ci.yml`, `desplegar.yml`, `Dockerfile` y `tests/Unit/` sí, así que el candado nuevo también corre en cada sistema que se genere y en el job «generado» de `generador.yml`.
- **Dockerfile (parte B).** Etapa `vendor`, `Dockerfile:66` (`RUN --mount=type=secret,id=composer_auth,required=false`):
  lee el secreto como archivo y, si es JSON, lo copia a `$COMPOSER_HOME/auth.json` (`Dockerfile:71`); si es un token crudo,
  lo guarda con `composer config --global github-oauth.github.com` (`Dockerfile:73`). En los dos casos el archivo queda
  en la capa y nadie lo borra. La imagen final no lo lleva (solo copia `/app/vendor`), pero la capa intermedia se exporta a la
  caché de Actions: `.github/workflows/desplegar.yml:127` (`cache-to: type=gha,mode=max`). Que el token esté hoy en esa
  caché es inferido; no se inspeccionó.
- **Quién entrega el secreto.** `.github/workflows/desplegar.yml:113` (`docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0`), entrada
  `secrets:` con `composer_auth=${{ secrets.COMPOSER_GH_TOKEN }}` en la línea 122: el token pelado. Con
  `env=COMPOSER_AUTH` el secreto tiene que ser ya el JSON `{"github-oauth":{"github.com":"<token>"}}`, o Composer aborta con
  «COMPOSER_AUTH environment variable is malformed, should be a valid JSON object» (comprobado con Composer 2.8.9 y un valor
  ficticio; la cadena vacía sí se ignora). `docker-compose.yml` lo entrega desde un archivo
  (`${COMPOSER_AUTH_FILE:-./docker/composer-auth.placeholder}`, placeholder de 0 bytes): sigue sirviendo vacío o con el
  `auth.json` completo, pero deja de admitir el token crudo, y sus comentarios (líneas 13 y 274-284) hay que corregirlos.
- **`desplegar.yml` no corre en las PR:** se dispara por `workflow_run` del CI en `main` (y `workflow_dispatch`). El `ci.yml` no
  construye la imagen. Luego la etapa `vendor` nueva se ejecuta por primera vez en el despliegue posterior al merge a `main`.
- **Referencia.** `seguridad-graneros` (`origin/develop:Dockerfile:124`) ya usa
  `RUN --mount=type=secret,id=composer_auth,env=COMPOSER_AUTH,required=false`. Su `imagen.yml` escribe el JSON en
  `$RUNNER_TEMP/composer_auth.json` y lo borra después; aquí NO se copia eso: el JSON va en la entrada `secrets:` de la acción,
  sin archivo. Ningún Dockerfile de este repo lleva `# syntax=`: usa el frontend del BuildKit que instala
  `docker/setup-buildx-action`; `env=` en un mount de secreto existe desde Dockerfile 1.10 (BuildKit 0.16).
- **Tests de texto que ya leen estos archivos** (no se rompen; verificado contra los archivos ya modificados):
  - `tests/Feature/ComposerEnElBuildTest.php:17-23` exige en el Dockerfile `AS vendor`, `--mount=type=secret,id=composer_auth`,
    `composer install --no-dev` y `COPY --from=vendor /app/vendor ./vendor`; `:47-53` exige en `desplegar.yml` `secrets:`,
    `composer_auth=` y `secrets.COMPOSER_GH_TOKEN`. El DESPUÉS conserva las siete cadenas.
  - `tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php:70-104` exige la palabra «advisories» en las 8 líneas anteriores a
    `composer config policy.advisories.block false` en `ci.yml` y en las 20 anteriores en el `Dockerfile`. Por eso ese
    `composer config` se queda, y el párrafo que lo explica va pegado encima de la RUN.
  - `tests/Feature/HigieneDeDespliegueTest.php` exige que `desplegar.yml` busque `/app/auth.json` en la imagen
    (`desplegar.yml:142`): es una lectura, se conserva, y el candado nuevo solo prohíbe ESCRIBIR un `auth.json`.
- **Cómo corren los tests.** El candado va en `tests/Unit/`, que `tests/Pest.php` no liga a `Tests\TestCase`: no arranca Laravel
  ni usa base de datos. `tests/bootstrap.php` solo exige que no exista `bootstrap/cache/config.php` y que `DB_DATABASE` termine
  en `_test` (lo fuerza `phpunit.xml`). Comprobado sobre una copia de la ref: `php vendor/bin/pest tests/Unit/TokenDeComposerSinDiscoTest.php` corre directo en el host.
  Los `tests/Feature/*` sí arrancan la aplicación: van con `tools/dev/test-aislado.sh token-composer <archivos>`.
- **PHP:** `composer.json` exige `^8.4` y el `php` del host es 8.4.27: Pest y PHPStan corren directo en el host.
- **Dos precisiones sobre el candado pedido**, las dos obligadas por tests existentes:
  1. «El Dockerfile no contiene `composer config`» se aplica a las órdenes (no a los comentarios) y con UNA excepción literal,
     `composer config policy.advisories.block false`, que `PoliticaDeAuditoriaDeDependenciasTest` exige y no toca credenciales.
  2. «El Dockerfile no contiene `auth.json`» sí es literal, comentarios incluidos: el comentario nuevo no lo nombra.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es cambiar cómo el CI y la imagen entregan una credencial a Composer; no hay estructura de código que diseñar.

## Tarea 1

Workflows: el token pasa a `COMPOSER_AUTH`, exportada en el shell del paso que instala, solo si el secreto no viene vacío.
TDD: primero el candado (rojo), después los reemplazos (verde). NO se corre `composer install` ni `composer update`.

### 1.0 Test candado (se escribe primero)

Crear `tests/Unit/TokenDeComposerSinDiscoTest.php` con este contenido exacto:

```php
<?php

use Symfony\Component\Yaml\Yaml;

/*
 * El token de los paquetes privados llega a Composer por la variable
 * COMPOSER_AUTH, que Composer lee del entorno sin escribir nada.
 *
 * Antes el CI hacía `composer config --global github-oauth.github.com <token>`,
 * que lo deja en el archivo de credenciales del home del runner, legible para
 * todos los pasos siguientes del job; y la etapa `vendor` del Dockerfile lo
 * guardaba en un archivo que quedaba en la capa, y esa capa intermedia se
 * exporta a la caché de Actions (`cache-to: type=gha,mode=max`).
 *
 * Son comprobaciones de texto: no arrancan Laravel ni tocan la base de datos.
 */

/**
 * @return list<string>
 */
function tokenDeComposerWorkflows(): array
{
    $carpeta = dirname(__DIR__, 2).'/.github/workflows';

    return array_values(array_merge(glob($carpeta.'/*.yml') ?: [], glob($carpeta.'/*.yaml') ?: []));
}

/**
 * Las líneas que no son comentarios, indexadas por su número de línea.
 *
 * @return array<int, string>
 */
function tokenDeComposerLineasSinComentario(string $ruta): array
{
    $lineas = [];

    foreach (explode("\n", (string) file_get_contents($ruta)) as $indice => $linea) {
        if (preg_match('/^\s*#/', $linea) !== 1) {
            $lineas[$indice + 1] = $linea;
        }
    }

    return $lineas;
}

/**
 * Los pasos `run:` de un workflow que ejecutan `composer install`.
 *
 * @return list<array{nombre: string, run: string, recibeElToken: bool}>
 */
function tokenDeComposerPasosQueInstalan(string $ruta): array
{
    $workflow = Yaml::parse((string) file_get_contents($ruta));
    $pasos = [];

    foreach ((is_array($workflow) ? ($workflow['jobs'] ?? []) : []) as $job) {
        foreach ((is_array($job) ? ($job['steps'] ?? []) : []) as $paso) {
            $run = is_array($paso) && is_string($paso['run'] ?? null) ? $paso['run'] : '';

            if (preg_match('/^\s*composer\s+install\b/m', $run) !== 1) {
                continue;
            }

            $pasos[] = [
                'nombre' => basename($ruta).' «'.(is_string($paso['name'] ?? null) ? $paso['name'] : '?').'»',
                'run' => $run,
                'recibeElToken' => is_array($paso['env'] ?? null) && array_key_exists('COMPOSER_GH_TOKEN', $paso['env']),
            ];
        }
    }

    return $pasos;
}

it('ningún workflow guarda el token de Composer con composer config', function (): void {
    $workflows = tokenDeComposerWorkflows();
    $hallazgos = [];

    foreach ($workflows as $ruta) {
        foreach (tokenDeComposerLineasSinComentario($ruta) as $numero => $linea) {
            // Cubre `composer config --global github-oauth…`, `composer config github-oauth…`
            // y `composer config --auth …`: los tres terminan en un archivo de credenciales.
            if (preg_match('/\bcomposer\s+config\b.*(github-oauth|--auth\b|http-basic|bearer|gitlab-token)/', $linea) === 1) {
                $hallazgos[] = basename($ruta).':'.$numero.': '.trim($linea);
            }
        }
    }

    expect($workflows)->not->toBeEmpty()
        ->and($hallazgos)->toBe([]);
});

it('ningún paso de un workflow escribe un auth.json', function (): void {
    $hallazgos = [];

    foreach (tokenDeComposerWorkflows() as $ruta) {
        foreach (tokenDeComposerLineasSinComentario($ruta) as $numero => $linea) {
            // Leerlo para comprobar que NO está (`test -e /app/auth.json`) sí se admite.
            if (str_contains($linea, 'auth.json') && preg_match('/>|\b(cp|mv|tee|install|touch)\b/', $linea) === 1) {
                $hallazgos[] = basename($ruta).':'.$numero.': '.trim($linea);
            }
        }
    }

    expect($hallazgos)->toBe([]);
});

it('cada paso que instala con el token lo entrega por COMPOSER_AUTH, solo en su entorno y sin traza', function (): void {
    $pasos = array_merge(...array_map(tokenDeComposerPasosQueInstalan(...), tokenDeComposerWorkflows()));
    $conToken = array_values(array_filter($pasos, fn (array $paso): bool => $paso['recibeElToken']));

    expect($conToken)->not->toBeEmpty();

    foreach ($conToken as $paso) {
        // Solo si el secreto no viene vacío (PR de Dependabot), y exportada dentro del paso.
        expect(str_contains($paso['run'], 'if [ -n "$COMPOSER_GH_TOKEN" ]; then'))->toBeTrue($paso['nombre'].' no condiciona al token')
            ->and(str_contains($paso['run'], 'export COMPOSER_AUTH'))->toBeTrue($paso['nombre'].' no exporta COMPOSER_AUTH')
            // `set -x` volcaría al log la asignación con el token dentro.
            ->and(preg_match('/^\s*set\s+-\w*x/m', $paso['run']))->toBe(0, $paso['nombre'].' usa set -x')
            // GITHUB_ENV y GITHUB_OUTPUT son archivos: el token quedaría en disco y lo
            // heredarían los pasos siguientes.
            ->and(preg_match('/GITHUB_(ENV|OUTPUT)/', $paso['run']))->toBe(0, $paso['nombre'].' escribe en GITHUB_ENV/GITHUB_OUTPUT');

        foreach (explode("\n", $paso['run']) as $linea) {
            // La única línea que puede nombrar el token junto a un printf es la que
            // arma la variable dentro de una sustitución de comando: ahí no se imprime.
            $armaLaVariable = preg_match('/^\s*COMPOSER_AUTH="\$\(/', $linea) === 1;
            $imprime = preg_match('/\b(echo|printf|cat|tee)\b.*\$\{?COMPOSER_(AUTH|GH_TOKEN)\b/', $linea) === 1;

            expect($imprime && ! $armaLaVariable)->toBeFalse($paso['nombre'].' imprime el token: '.trim($linea));
        }
    }
});
```

Rojo esperado hoy: fallan el caso 1 (`composer config --global github-oauth…`) y el caso 3 (no hay `export COMPOSER_AUTH`);
el caso 2 pasa desde ya (es una guarda: hoy ningún paso escribe un `auth.json`).

```bash
bash "$S/verificar.sh" token-composer 1 --rojo 'php vendor/bin/pest tests/Unit/TokenDeComposerSinDiscoTest.php'
```

### Reemplazos

#### 1.1 `.github/workflows/ci.yml` líneas 114-122 — paso «Instalar dependencias»

ANTES (literal, 10 espacios de sangría; el cuerpo del `if` lleva 14):

```yaml
          # Con el token en blanco composer manda una autenticación inválida en cada
          # descarga desde github.com y falla hasta con los paquetes públicos. En las
          # PR de dependabot el secret llega vacío, así que va condicionado.
          # --global: el token queda en el home del runner y no en un auth.json del árbol.
          if [ -n "$COMPOSER_GH_TOKEN" ]; then
              composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"
          else
              echo "::notice::Sin COMPOSER_GH_TOKEN: solo se podrán bajar paquetes públicos."
          fi
```

DESPUÉS:

```yaml
          # Con el token en blanco composer manda una autenticación inválida en cada
          # descarga desde github.com y falla hasta con los paquetes públicos. En las
          # PR de dependabot el secret llega vacío, así que va condicionado.
          # El token viaja en COMPOSER_AUTH y solo en el entorno de este paso: Composer
          # lo lee de ahí sin escribirlo en disco, y los pasos siguientes no lo ven.
          if [ -n "$COMPOSER_GH_TOKEN" ]; then
              COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$COMPOSER_GH_TOKEN")"
              export COMPOSER_AUTH
          else
              echo "::notice::Sin COMPOSER_GH_TOKEN: solo se podrán bajar paquetes públicos."
          fi
```

El resto del paso no cambia: ni `env: COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}`, ni el comentario de
`policy.advisories.block`, ni `composer config policy.advisories.block false`, ni la línea de `composer install`.
No se agrega `set -x`, ni `echo` de la variable, ni escritura en `$GITHUB_ENV`/`$GITHUB_OUTPUT`, ni un `env: COMPOSER_AUTH:`
con el secreto interpolado (con el secreto vacío mandaría un token en blanco).

#### 1.2 `.github/workflows/ci.yml` líneas 260-268 — paso «Instalar dependencias PHP»

Mismo ANTES y mismo DESPUÉS que 1.1: el bloque es idéntico byte a byte y aparece exactamente dos veces en `ci.yml`
(se pueden reemplazar las dos ocurrencias de una vez).

#### 1.3 `.github/workflows/generador.yml` líneas 116-124 — paso «Instalar dependencias»

Mismo ANTES y mismo DESPUÉS que 1.1 (el bloque es idéntico byte a byte y aparece una sola vez en este archivo).

#### 1.4 `.github/workflows/generador.yml` líneas 170-176 — paso «Instalar dependencias del proyecto generado»

ANTES (literal; incluye las líneas de contexto que lo hacen único):

```yaml
          if [ -n "$COMPOSER_GH_TOKEN" ]; then
              composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"
          fi
          composer config policy.advisories.block false
          composer install --no-interaction --prefer-dist --no-progress

      - name: Preparar entorno del proyecto generado
```

DESPUÉS:

```yaml
          # Este paso lleva su propio COMPOSER_AUTH: el del paso «Instalar dependencias»
          # murió con su shell, y ya no hay un archivo global del que heredar el token.
          if [ -n "$COMPOSER_GH_TOKEN" ]; then
              COMPOSER_AUTH="$(printf '{"github-oauth":{"github.com":"%s"}}' "$COMPOSER_GH_TOKEN")"
              export COMPOSER_AUTH
          fi
          composer config policy.advisories.block false
          composer install --no-interaction --prefer-dist --no-progress

      - name: Preparar entorno del proyecto generado
```

### Verificación

```bash
bash "$S/verificar.sh" token-composer 1 'php vendor/bin/pest tests/Unit/TokenDeComposerSinDiscoTest.php'
bash "$S/verificar.sh" token-composer 1 'python3 -c "import yaml,sys; [yaml.safe_load(open(f)) for f in sys.argv[1:]]" .github/workflows/ci.yml .github/workflows/generador.yml'
bash "$S/verificar.sh" token-composer 1 './vendor/bin/pint --test tests/Unit/TokenDeComposerSinDiscoTest.php'
bash "$S/verificar.sh" token-composer 1 'tools/dev/test-aislado.sh token-composer tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php'
```

### Criterios de aceptación

- `tests/Unit/TokenDeComposerSinDiscoTest.php` existe y sus tres casos pasan; antes de los reemplazos fallaban el 1 y el 3.
- Ningún workflow contiene `composer config --global github-oauth` ni `composer config github-oauth` fuera de comentarios.
- Cada paso con `composer install` y `COMPOSER_GH_TOKEN` exporta `COMPOSER_AUTH` dentro de `if [ -n "$COMPOSER_GH_TOKEN" ]`.
- Los workflows tocados siguen siendo YAML válido y `PoliticaDeAuditoriaDeDependenciasTest` sigue en verde.

### Commit

```bash
git add tests/Unit/TokenDeComposerSinDiscoTest.php
git commit --only -m "fix(ci): el token de Composer viaja en COMPOSER_AUTH y no se escribe en el runner" -- tests/Unit/TokenDeComposerSinDiscoTest.php .github/workflows/ci.yml .github/workflows/generador.yml
```

Mensaje en español, Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni firmas).

## Tarea 2

Dockerfile y el secreto que le entrega `desplegar.yml`. Van en el MISMO commit: el Dockerfile nuevo exige el JSON y el
`desplegar.yml` viejo manda el token pelado.

### 2.0 Test candado (se amplía primero)

Agregar AL FINAL de `tests/Unit/TokenDeComposerSinDiscoTest.php` estos tres casos (el archivo completo queda: lo de la tarea 1 más esto):

```php
it('la etapa vendor del Dockerfile recibe el token por COMPOSER_AUTH y no lo escribe en ningún archivo', function (): void {
    $ruta = dirname(__DIR__, 2).'/Dockerfile';
    $dockerfile = (string) file_get_contents($ruta);
    $ordenes = tokenDeComposerLineasSinComentario($ruta);

    // BuildKit expone el secreto como variable de entorno SOLO a esa RUN.
    expect($dockerfile)->toContain('--mount=type=secret,id=composer_auth,env=COMPOSER_AUTH')
        // Ni en los comentarios: quien lo lea no debe encontrar la receta vieja.
        ->and($dockerfile)->not->toContain('auth.json');

    $hallazgos = [];

    foreach ($ordenes as $numero => $linea) {
        // El único `composer config` admitido es el que desactiva el bloqueo por
        // avisos (lo exige PoliticaDeAuditoriaDeDependenciasTest): no toca credenciales.
        $configura = preg_match('/\bcomposer\s+config\b/', $linea) === 1
            && preg_match('/\bcomposer\s+config\s+policy\.advisories\.block\s+false\b/', $linea) !== 1;
        // Leer el secreto como archivo es el primer paso para copiarlo a otro sitio.
        $leeElArchivo = str_contains($linea, '/run/secrets/composer_auth');

        if ($configura || $leeElArchivo) {
            $hallazgos[] = 'Dockerfile:'.$numero.': '.trim($linea);
        }
    }

    expect($hallazgos)->toBe([]);
});

it('el Dockerfile no recibe el token de Composer por ARG ni por ENV', function (): void {
    $hallazgos = [];

    foreach (tokenDeComposerLineasSinComentario(dirname(__DIR__, 2).'/Dockerfile') as $numero => $linea) {
        // ARG y ENV quedan grabados en el historial de la imagen (`docker history`).
        if (preg_match('/^\s*(ARG|ENV)\s.*(COMPOSER_AUTH|COMPOSER_GH_TOKEN|GITHUB_TOKEN|GH_TOKEN|github-oauth)/i', $linea) === 1) {
            $hallazgos[] = 'Dockerfile:'.$numero.': '.trim($linea);
        }
    }

    expect($hallazgos)->toBe([]);
});

it('el despliegue entrega el secreto de build ya como el JSON de COMPOSER_AUTH, sin archivo ni build-arg', function (): void {
    $workflow = (string) file_get_contents(dirname(__DIR__, 2).'/.github/workflows/desplegar.yml');

    // Entre comillas dobles y con las comillas internas duplicadas: la entrada
    // `secrets` de docker/build-push-action se lee como CSV.
    expect($workflow)->toContain('"composer_auth={""github-oauth"":{""github.com"":""${{ secrets.COMPOSER_GH_TOKEN }}""}}"')
        // El token pelado: Composer lo rechazaría como COMPOSER_AUTH mal formado.
        ->and($workflow)->not->toContain('composer_auth=${{')
        // `secret-files` obliga a escribir el JSON en el disco del runner.
        ->and($workflow)->not->toContain('secret-files:')
        ->and(preg_match('/^\s*(COMPOSER_AUTH|COMPOSER_GH_TOKEN)\s*=/m', $workflow))->toBe(0);
});
```

Rojo esperado: fallan el caso 4 (falta `env=COMPOSER_AUTH`, el Dockerfile nombra `auth.json`, lee `/run/secrets/composer_auth` y
hace `composer config --global`) y el caso 6 (el secreto es el token pelado); el caso 5 pasa desde ya (guarda de `ARG`/`ENV`).

```bash
bash "$S/verificar.sh" token-composer 2 --rojo 'php vendor/bin/pest tests/Unit/TokenDeComposerSinDiscoTest.php'
```

### Reemplazos

#### 2.1 `Dockerfile` líneas 47-78 — etapa `vendor`

ANTES (literal; son los dos últimos párrafos del comentario y la RUN completa):

```dockerfile
# El secreto llega en DOS formatos posibles, y ambos son legítimos:
#   - Token crudo: lo que pasa `desplegar.yml` (`secrets.COMPOSER_GH_TOKEN`,
#     un fine-grained token de GitHub tal cual, sin comillas ni llaves).
#   - `auth.json`: lo que genera `composer config --auth github-oauth...` a
#     mano en desarrollo (ver docker-compose.yml, bloque `secrets:`), que es
#     JSON, no un token. Antes esta capa asumía SIEMPRE token crudo y le
#     pasaba el JSON entero a `--global github-oauth.github.com`: Composer
#     terminaba con un "token" que empezaba por `{"github-oauth"...}` y
#     packagist devolvía 401/404 sin ninguna pista de qué estaba mal.
#   Se distingue por el primer carácter no vacío: `{` es JSON, cualquier otra
#   cosa es el token crudo.
#
# `policy.advisories.block false`, más abajo: composer se niega a instalar si
# alguna dependencia tiene un aviso de seguridad publicado. Se desactiva a
# propósito —no se puede comentar en la línea, porque esta RUN es un único
# script de shell y un `#` ahí comentaría también el `composer install` que
# sigue—: quien decide es el paso «composer audit» de CI, que bloquea el
# merge y además dice cuál es el paquete. Una imagen de producción no debe
# negarse a construirse porque anoche se publicó un aviso.
RUN --mount=type=secret,id=composer_auth,required=false \
    if [ -s /run/secrets/composer_auth ]; then \
        primer_caracter="$(tr -d '[:space:]' < /run/secrets/composer_auth | head -c 1)"; \
        if [ "$primer_caracter" = '{' ]; then \
            mkdir -p "$COMPOSER_HOME" && \
            cp /run/secrets/composer_auth "$COMPOSER_HOME/auth.json"; \
        else \
            composer config --global github-oauth.github.com "$(tr -d '[:space:]' < /run/secrets/composer_auth)"; \
        fi; \
    fi && \
    composer config policy.advisories.block false && \
    composer install --no-dev --no-interaction --prefer-dist \
        --no-scripts --no-autoloader
```

DESPUÉS:

```dockerfile
# El secreto ES el valor de COMPOSER_AUTH: el JSON
# `{"github-oauth":{"github.com":"<token>"}}`. BuildKit lo expone como variable
# de entorno SOLO a esta RUN (`env=COMPOSER_AUTH`) y Composer lo lee de ahí sin
# escribir nada. Antes esta capa copiaba el secreto al directorio de
# configuración de Composer, o lo guardaba con `composer config --global`, y
# no lo borraba: el token quedaba en la capa de esta etapa, y `desplegar.yml`
# exporta las capas intermedias a la caché de Actions
# (`cache-to: type=gha,mode=max`).
#
# Un token pelado, sin el JSON alrededor, ya no sirve: Composer aborta con
# «COMPOSER_AUTH environment variable is malformed». Sin secreto
# (`required=false`) o con el archivo vacío (el placeholder de
# docker-compose.yml) se instala sin credenciales.
#
# `policy.advisories.block false`, más abajo: composer se niega a instalar si
# alguna dependencia tiene un aviso de seguridad publicado. Se desactiva a
# propósito —no se puede comentar en la línea, porque esta RUN es un único
# script de shell y un `#` ahí comentaría también el `composer install` que
# sigue—: quien decide es el paso «composer audit» de CI, que bloquea el
# merge y además dice cuál es el paquete. Una imagen de producción no debe
# negarse a construirse porque anoche se publicó un aviso.
RUN --mount=type=secret,id=composer_auth,env=COMPOSER_AUTH,required=false \
    composer config policy.advisories.block false && \
    composer install --no-dev --no-interaction --prefer-dist \
        --no-scripts --no-autoloader
```

El párrafo anterior («El secreto vive SOLO en este mount…») y el `COPY composer.json composer.lock ./` no cambian.
No se agrega `ARG` ni `ENV` con el token, ni `# syntax=`.

#### 2.2 `.github/workflows/desplegar.yml` líneas 118-122 — paso «Construir la imagen»

ANTES (literal, 10 espacios de sangría; la entrada del secreto lleva 12):

```yaml
          # Compila vendor/ dentro de la imagen (etapa "vendor" del Dockerfile):
          # el secreto vive solo en el mount de esa etapa, nunca en una capa ni
          # en el historial de la imagen. Mismo token que ya usa ci.yml.
          secrets: |
            composer_auth=${{ secrets.COMPOSER_GH_TOKEN }}
```

DESPUÉS:

```yaml
          # Compila vendor/ dentro de la imagen (etapa "vendor" del Dockerfile):
          # el secreto vive solo en el mount de esa etapa, nunca en una capa ni
          # en el historial de la imagen. Mismo token que ya usa ci.yml.
          #
          # El secreto es el JSON que Composer espera en COMPOSER_AUTH (la etapa
          # lo monta con `env=COMPOSER_AUTH`), no el token pelado. Va entre
          # comillas dobles y con las comillas internas duplicadas porque esta
          # entrada se lee como CSV; así el JSON se arma en memoria, sin un
          # archivo en el runner.
          secrets: |
            "composer_auth={""github-oauth"":{""github.com"":""${{ secrets.COMPOSER_GH_TOKEN }}""}}"
```

El formato (comillas dobles alrededor de la entrada y comillas internas duplicadas) es el que documenta Docker para un secreto
JSON en `docker/build-push-action` (docs.docker.com/build/ci/github-actions/secrets, ejemplo `JSON_SECRET`). No se usa
`secret-files` (obligaría a escribir el JSON en el runner) ni `build-args`. El resto del paso (`tags`, `cache-from`, `cache-to`)
no cambia.

#### 2.3 `docker-compose.yml` línea 13 (comentario)

ANTES:

```yaml
      # (`--mount=type=secret,id=composer_auth,required=false`) y que
```

DESPUÉS:

```yaml
      # (`--mount=type=secret,id=composer_auth,env=COMPOSER_AUTH,required=false`) y que
```

#### 2.4 `docker-compose.yml` líneas 274-284 (comentario del bloque `secrets:`)

ANTES:

```yaml
  # Para paquetes privados, dos formas válidas de generar el archivo —el
  # Dockerfile distingue el formato solo, por el primer carácter (`{` = JSON):
  #   - `auth.json` completo: `composer config --auth github-oauth.github.com
  #     <token>` (JSON: `{"github-oauth":{"github.com":"<token>"}}`).
  #   - Token crudo en texto plano: el mismo valor que `desplegar.yml` pasa
  #     como `secrets.COMPOSER_GH_TOKEN`, sin JSON alrededor.
  # Cualquiera de los dos, ya lo ignora `.gitignore`/`.dockerignore` (nunca se
  # hornea en la imagen); exportar `COMPOSER_AUTH_FILE=./auth.json` (o el
  # nombre que se use) antes de construir. El `--mount=...,required=false` +
  # `[ -s ... ]` del Dockerfile hacen el resto: contenido vacío → sin token;
  # contenido real → lo usa, en el formato que sea.
```

DESPUÉS:

```yaml
  # Para paquetes privados el archivo tiene que ser el `auth.json` completo
  # —el JSON `{"github-oauth":{"github.com":"<token>"}}` que genera
  # `composer config --auth github-oauth.github.com <token>`—: el Dockerfile
  # entrega su CONTENIDO a Composer como COMPOSER_AUTH
  # (`--mount=...,env=COMPOSER_AUTH,required=false`) y no escribe nada. Un
  # token crudo en texto plano ya NO sirve: Composer aborta con «COMPOSER_AUTH
  # environment variable is malformed».
  # Ya lo ignora `.gitignore`/`.dockerignore` (nunca se hornea en la imagen);
  # exportar `COMPOSER_AUTH_FILE=./auth.json` (o el nombre que se use) antes de
  # construir. Contenido vacío (el placeholder) → sin token.
```

La definición `composer_auth: file: …` y el placeholder de 0 bytes no cambian.

### Verificación

```bash
bash "$S/verificar.sh" token-composer 2 'php vendor/bin/pest tests/Unit/TokenDeComposerSinDiscoTest.php'
bash "$S/verificar.sh" token-composer 2 'python3 -c "import yaml,sys; [yaml.safe_load(open(f)) for f in sys.argv[1:]]" .github/workflows/desplegar.yml docker-compose.yml'
bash "$S/verificar.sh" token-composer 2 './vendor/bin/pint --test tests/Unit/TokenDeComposerSinDiscoTest.php'
bash "$S/verificar.sh" token-composer 2 'tools/dev/test-aislado.sh token-composer tests/Feature/ComposerEnElBuildTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/HigieneDeDespliegueTest.php'
```

**El build real de la imagen NO se prueba en local** (necesita el secreto) y NO se corre `docker build`, `composer install` ni
`composer update`. Lo valida el CI: la suite del PR corre el candado, pero la etapa `vendor` solo se construye en
`desplegar.yml`, tras el merge a `main`. El primer despliegue posterior hay que mirarlo: si Composer responde
«COMPOSER_AUTH … malformed», el fallo está en las comillas de 2.2.

### Criterios de aceptación

- Los seis casos de `tests/Unit/TokenDeComposerSinDiscoTest.php` pasan; antes de los reemplazos fallaban el 4 y el 6.
- El `Dockerfile` no contiene la cadena `auth.json`, no lee `/run/secrets/composer_auth`, su único `composer config` es
  `composer config policy.advisories.block false`, contiene `--mount=type=secret,id=composer_auth,env=COMPOSER_AUTH` y no
  recibe el token por `ARG`/`ENV`.
- `desplegar.yml` entrega `"composer_auth={""github-oauth"":{""github.com"":""${{ secrets.COMPOSER_GH_TOKEN }}""}}"` y no usa
  `secret-files`.
- `ComposerEnElBuildTest`, `PoliticaDeAuditoriaDeDependenciasTest` y `HigieneDeDespliegueTest` siguen en verde sin modificarse.

### Commit

```bash
git commit --only -m "fix(imagen): la etapa vendor recibe el token por COMPOSER_AUTH y no lo deja en la capa" -- tests/Unit/TokenDeComposerSinDiscoTest.php Dockerfile .github/workflows/desplegar.yml docker-compose.yml
```

Mensaje en español, Conventional Commits, sin atribución a ninguna IA.

### Verificación final (`final`, tras el commit de la tarea 2)

```bash
bash "$S/verificar.sh" token-composer final 'php vendor/bin/pest tests/Unit/TokenDeComposerSinDiscoTest.php'
bash "$S/verificar.sh" token-composer final 'python3 -c "import yaml,sys; [yaml.safe_load(open(f)) for f in sys.argv[1:]]" .github/workflows/ci.yml .github/workflows/generador.yml .github/workflows/desplegar.yml docker-compose.yml'
bash "$S/verificar.sh" token-composer final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" token-composer final 'test -z "$(git status --porcelain | grep -v "^?? vendor/")"'
bash "$S/verificar.sh" token-composer final 'red-team-fuzzer --base origin/develop .'
bash "$S/verificar.sh" token-composer final 'universal-pattern-detector --with-semgrep --base origin/develop .'
```

PHPStan no analiza `tests/` en este repo (`phpstan.neon`): se corre para confirmar que nada más cambió.

## Fuera de alcance

- Rotar `COMPOSER_GH_TOKEN` y purgar la caché de Actions del repo (`gh cache delete --all`): lo decide y ejecuta César tras el
  merge. Recomendado: las capas viejas de la etapa `vendor`, con el token dentro, siguen en la caché hasta que expiren.
- Otros repos (cada uno tiene su propio plan y su propio sellado).
- `README.md` (instrucción `composer config --auth github-oauth.github.com <token>` para el equipo de desarrollo: escribe un
  `auth.json` local, ignorado por `.gitignore` y `.dockerignore`) y `docker/composer-auth.placeholder`.
- Los tests existentes (`ComposerEnElBuildTest`, `PoliticaDeAuditoriaDeDependenciasTest`, `HigieneDeDespliegueTest`): no se editan.
- `--no-scripts`/`--no-autoloader`, la política de avisos, el `actions/cache` de `vendor`, los runners y `ci-xeon`.
- Push, PR, merge y despliegue.

PLAN_LISTO
