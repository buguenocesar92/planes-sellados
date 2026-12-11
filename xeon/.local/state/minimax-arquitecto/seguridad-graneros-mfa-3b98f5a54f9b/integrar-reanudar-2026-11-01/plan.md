## Diagnóstico

- `sesion` no está instalado; Git sí pudo ejecutarse.
- El repositorio está en una fusión abierta, rama `bugfix/minimax-cve-2026-10-27`, `HEAD=2e3bdefa`, `MERGE_HEAD=f3acf18f`; no hay conflictos sin resolver (`git diff --name-only --diff-filter=U` devuelve `0`).
- `origin/develop` apunta actualmente a `b87d440`, pero la fusión activa usa `f3acf18f`; no se debe retargetear ni recrear la fusión.
- `.env.example` está `MM`: contiene cambios ajenos potencialmente sensibles. No leer, revertir ni incluir sus valores.
- Ya están resueltos y staged:
  - `app/Support/CorteDeConexionesEnVivo.php`
  - `resources/views/vendor/muni-mfa/verificar-mfa.blade.php`
  - `tests/Feature/MfaSinCopiaPropiaTest.php`
  - `tests/Feature/RescateDelSegundoFactorTest.php`
- `CLAUDE.md` coincide con `MERGE_HEAD`; `.githooks/` también coincide y `public/` contiene 38 rutas staged provenientes de la rama integrada.
- `package.json:64` exige `follow-redirects` `1.16.2`, pero `package-lock.json:3815-3817` conserva `1.16.1`.
- `tests/Feature/CodigoDeRescateTest.php:133-138` configura `reverb-doble`, pero no llama a `Broadcast::forgetDrivers()`. Las expectativas `once()` están en `:601` y `:610`.
- El paquete regenera la sesión en `vendor/muni-graneros/laravel-muni-mfa/src/Livewire/VerificarMfa.php:352-368`; el test posterior usa la sesión obsoleta en `tests/Feature/RescateDelSegundoFactorTest.php:88-99`, causando `302` en `/admin`.
- `Dockerfile:164` instala `curl supervisor mariadb-client nodejs npm su-exec`, pero no `bash`.
- `composer.json:30`, `composer.lock:5661` y `vendor/composer/installed.json:7170` todavía usan `dev-feature/segundo-factor-muni-mfa`. `MERGE_HEAD:composer.lock` ya contiene `v1.22.1`.
- `tests/Feature/MfaTopesDeIntentosTest.php:53-61` sólo realiza una llamada secuencial. Además, `phpunit.xml:26` fuerza `CACHE_STORE=array`; una prueba concurrente debe usar explícitamente Redis.
- `README.md:54` declara `4050+ pruebas`; la última evidencia registra `4936 passed` y `23 failed` en `evidencia/pest-completa.txt:472`. No actualizar hasta obtener una corrida verde.
- `evidencia/resoluciones.md` no existe.
- La evidencia previa de Pint y PHPStan ya está verde (`evidencia/pint.txt:3`, `evidencia/phpstan.txt:3`), pero debe repetirse al final.

## Patrones de diseño (Refactoring Guru)

**No**. La solución integra dependencias, conserva resoluciones de merge y adapta pruebas a contratos existentes; no introduce una abstracción nueva que justifique un patrón.

## Cambios al plan

- Se conservan las tareas ya cumplidas de `CLAUDE.md`, `.githooks/`, `public/` y los cuatro archivos MFA staged.
- Se corrige la afirmación incorrecta de que el índice ya usa `v1.22.1`: el índice actual aún usa la rama `dev-feature/...`.
- Se elimina cualquier instrucción destructiva como `git checkout --`, `git reset`, `stash` o `merge --abort`.
- La prueba concurrente usará explícitamente `Cache::store('redis')`, porque `phpunit.xml:26` fuerza el almacén `array`.
- Los criterios funcionales no cambian: cero fallos, Pint verde, PHPStan sin errores, candados verdes y merge consistente.
- El árbol limpio queda condicionado a que una persona autorice qué hacer con el cambio ajeno de `.env.example`; el agente no puede revertirlo ni añadirlo por su cuenta.

## Tarea 0: Capturar el estado sin alterar el merge

Archivos exactos fuera del repositorio:

```text
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/status-inicial.txt
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/merge-inicial.txt
```

Ejecutar:

```bash
cd /home/cesar/Dev/muni/seguridad-graneros-mfa

ESTADO=/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01
EVID="$ESTADO/evidencia"

command -v sesion >/dev/null && sesion estado . || echo "sesion no instalado"
git status --short --untracked-files=all > "$EVID/status-inicial.txt"
{
  git branch --show-current
  git rev-parse --short HEAD
  git rev-parse --verify MERGE_HEAD
  git diff --name-only --diff-filter=U
  git rev-parse --verify origin/develop
} > "$EVID/merge-inicial.txt"

test "$(git branch --show-current)" = "bugfix/minimax-cve-2026-10-27"
test "$(git diff --name-only --diff-filter=U | wc -l)" -eq 0
test -n "$(git rev-parse --verify MERGE_HEAD)"
test "$(git status --short -- .env.example | cut -c1-2)" = "MM"
echo "estado-inicial=OK"
```

Salida esperada:

```text
sesion no instalado
estado-inicial=OK
```

Criterios:

- `MERGE_HEAD` sigue siendo `f3acf18f`.
- No se ejecutan comandos destructivos.
- `.env.example` permanece sin leer y sin modificar.
- Si falta `MERGE_HEAD`, detenerse.

## Tarea 1: Conservar las resoluciones ya correctas

Archivos exactos, sólo verificación:

```text
CLAUDE.md
.githooks/pre-commit
.githooks/commit-msg
.githooks/pre-push
.githooks/pre-push.xeon-strix-original
.githooks/strix-guard.sha256
public/*
```

Test completo:

```bash
test "$(git diff --cached --quiet MERGE_HEAD -- CLAUDE.md; echo $?)" -eq 0
test "$(git diff --cached --quiet MERGE_HEAD -- .githooks; echo $?)" -eq 0
test "$(git diff --cached --name-only -- public/ | wc -l)" -eq 38
test "$(grep -c '^# Cadena de custodia de fotos de terreno' CLAUDE.md)" -eq 1
test "$(grep -c 'PROTOCOLO OBLIGATORIO DE GITFLOW' CLAUDE.md)" -eq 0
echo "documentacion-hooks-public=OK"
```

Salida esperada:

```text
documentacion-hooks-public=OK
```

Criterios:

- No modificar estos archivos.
- No modificar el pin de `.githooks/strix-guard.sha256`.
- No añadir respaldos Xeon.

## Tarea 2: Crear las 14 resoluciones fuera del repositorio

Archivo exacto a crear:

```text
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/resoluciones.md
```

Debe contener exactamente estas 14 entradas:

1. `CHANGELOG.md`: conservar el texto integrado y la viñeta propia de `HEAD`.
2. `README.md`: conservar el texto integrado; el número de pruebas se actualizará sólo en la Tarea 8.
3. `android/gradle/wrapper/gradle-wrapper.properties`: conservar Gradle `8.14.6`.
4. `app/Console/Commands/CodigoDeRescate.php`: mantener eliminado; lo provee `laravel-muni-mfa`.
5. `app/Livewire/VerificarMfa.php`: mantener eliminado; lo provee `laravel-muni-mfa`.
6. `config/mfa.php`: mantener eliminado; usar `config/muni-mfa.php`.
7. `resources/views/livewire/verificar-mfa.blade.php`: mantener eliminado; usar la vista publicada del paquete.
8. `tests/Feature/CodigoDeRescateTest.php`: conservar la adaptación a `Muni\Mfa`.
9. `app/Providers/AppServiceProvider.php`: conservar el listener de corte de WebSockets sin duplicar listeners MFA.
10. `composer.lock`: regenerar para `composer.json` y resolver `laravel-muni-shared` a una versión semver.
11. `package-lock.json`: regenerar para satisfacer los overrides de `package.json`.
12. `routes/web.php`: no registrar manualmente `/verificar-mfa`.
13. `tests/Feature/MfaTopesDeIntentosTest.php`: conservar la política del paquete y añadir concurrencia real.
14. `tests/Unit/ConfigEnvVaciaTest.php`: usar `muni-mfa`, nunca `mfa`.

Anexo obligatorio:

```text
Anexo:
- Los cuatro archivos MFA ya staged se conservan.
- CLAUDE.md coincide con MERGE_HEAD.
- .githooks/ coincide con MERGE_HEAD.
- public/ conserva las 38 rutas integradas.
- Pint y PHPStan ya tenían evidencia verde, pero se repetirán al final.
```

Test completo:

```bash
test -f "$EVID/resoluciones.md"
test "$(grep -cE '^[[:space:]]*[0-9]+\.' "$EVID/resoluciones.md")" -eq 14
! grep -q 'DISCREPA' "$EVID/resoluciones.md"
grep -q '^Anexo:' "$EVID/resoluciones.md"
grep -q 'CLAUDE.md' "$EVID/resoluciones.md"
grep -q '\.githooks/' "$EVID/resoluciones.md"
grep -q 'public/' "$EVID/resoluciones.md"
echo "resoluciones=OK"
```

Salida esperada:

```text
resoluciones=OK
```

## Tarea 3: Verificar los cuatro archivos MFA ya staged

Archivos exactos, no recrear:

```text
app/Support/CorteDeConexionesEnVivo.php
resources/views/vendor/muni-mfa/verificar-mfa.blade.php
tests/Feature/MfaSinCopiaPropiaTest.php
tests/Feature/RescateDelSegundoFactorTest.php
```

Test completo:

```bash
for archivo in \
  app/Support/CorteDeConexionesEnVivo.php \
  resources/views/vendor/muni-mfa/verificar-mfa.blade.php \
  tests/Feature/MfaSinCopiaPropiaTest.php \
  tests/Feature/RescateDelSegundoFactorTest.php
do
  test -f "$archivo"
  git diff --cached --quiet -- "$archivo"
done

test "$(grep -c 'Muni\\Mfa' tests/Feature/RescateDelSegundoFactorTest.php)" -ge 3
test "$(grep -c "'--force' => true" tests/Feature/RescateDelSegundoFactorTest.php)" -eq 1
test "$(grep -c 'CodigoPendiente::huella' tests/Feature/RescateDelSegundoFactorTest.php)" -eq 1
test "$(grep -c 'Hash::check' tests/Feature/RescateDelSegundoFactorTest.php)" -eq 0
grep -q 'aria-disabled' resources/views/vendor/muni-mfa/verificar-mfa.blade.php
echo "archivos-mfa-staged=OK"
```

Salida esperada:

```text
archivos-mfa-staged=OK
```

Criterios:

- No modificar `vendor/`.
- No eliminar la vista publicada.
- Los cuatro archivos permanecen en el índice.

## Tarea 4: Corregir las pruebas MFA y el broadcaster cacheado

Archivos exactos a modificar:

```text
tests/Feature/CodigoDeRescateTest.php
tests/Feature/RescateDelSegundoFactorTest.php
tests/Feature/MfaSinCopiaPropiaTest.php
tests/Feature/MfaCodigoEnPantallaTest.php
tests/Feature/Auditoria/AMfaAtadaAlUsuarioTest.php
tests/Feature/CorteDeSesionesEnMicrosegundosTest.php
tests/Unit/ConfigEnvVaciaTest.php
```

### 4.1 Broadcaster

Reemplazar exclusivamente `conReverbDoble()` por:

```php
function conReverbDoble(Pusher $pusher): void
{
    Broadcast::extend('reverb-doble', fn () => new PusherBroadcaster($pusher));
    config()->set('broadcasting.connections.reverb-doble', ['driver' => 'reverb-doble']);
    config()->set('broadcasting.default', 'reverb-doble');

    // BroadcastManager pudo resolver y cachear el driver durante el bootstrap.
    // La configuración del doble debe ser seguida por esta invalidación.
    Broadcast::forgetDrivers();
}
```

Conservar sin cambios las expectativas:

```php
$pusher->shouldReceive('terminateUserConnections')
    ->once()
    ->with((string) $usuario->id);
```

y:

```php
$pusher->shouldReceive('terminateUserConnections')
    ->once()
    ->andThrow(new ApiErrorException('Reverb no responde'));
```

Test completo:

```bash
bash tools/dev/test-aislado.sh mfa_reverb \
  tests/Feature/CodigoDeRescateTest.php \
  --filter='pide a Reverb cortar los WebSockets|si Reverb no responde'
```

Salida esperada:

```text
Tests:    2 passed
```

### 4.2 Sesión regenerada

En `tests/Feature/RescateDelSegundoFactorTest.php:88-99`, conservar la regeneración realizada por el paquete y guardar el identificador después de Livewire:

```php
$cuenta = entrarDespuesDelRescate($this->cuenta);

Livewire::actingAs($cuenta)->test(VerificarMfa::class)
    ->set('code', $codigo)
    ->call('verificar')
    ->assertHasNoErrors()
    ->assertRedirect();

$sesionRegenerada = session()->getId();

expect(MarcaDeVerificacion::estaVerificada())->toBeTrue()
    ->and($this->cuenta->fresh()->two_factor_code)->toBeNull();

$this->withCookie(config('session.cookie'), $sesionRegenerada)
    ->get('/admin')
    ->assertOk();
```

No sembrar manualmente `MarcaDeVerificacion::CLAVE`. No eliminar `session()->regenerate()` del paquete.

Test completo:

```bash
bash tools/dev/test-aislado.sh mfa_rescate \
  tests/Feature/RescateDelSegundoFactorTest.php \
  --filter='con el correo sin salir'
```

Salida esperada:

```text
Tests:    1 passed
```

### 4.3 Contrato del paquete

Conservar:

- `CodigoPendiente::generar()`.
- `CodigoPendiente::huella()`.
- `Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas`.
- `config('muni-mfa.*')`.
- Regex de `MfaSinCopiaPropiaTest.php` limitadas a llamadas `config(...)`.
- No comparar `two_factor_code` con `Hash::check()`.

Test completo:

```bash
bash tools/dev/test-aislado.sh mfa_contrato \
  tests/Feature/MfaSinCopiaPropiaTest.php \
  tests/Feature/MfaCodigoEnPantallaTest.php \
  tests/Feature/Auditoria/AMfaAtadaAlUsuarioTest.php \
  tests/Feature/CorteDeSesionesEnMicrosegundosTest.php \
  tests/Unit/ConfigEnvVaciaTest.php
```

Salida esperada:

```text
Tests:    ... passed
```

Criterios:

- Las expectativas de Reverb siguen siendo `once()`.
- `/admin` responde `200` después del rescate.
- No reaparecen clases, config ni vistas MFA propias.
- No se relajan aserciones de seguridad.

## Tarea 5: Regenerar dependencias e instalar Bash

### 5.1 `package-lock.json`

Archivos exactos:

```text
package-lock.json
```

`package.json` sólo se modifica si el valor actual no coincide con `1.16.2`.

Ejecutar:

```bash
node -e '
const p = require("./package.json");
if (p.overrides?.["follow-redirects"] !== "1.16.2") process.exit(1);
console.log("package-json=OK");
'

npm install --package-lock-only --ignore-scripts --no-audit --no-fund
```

Test completo:

```bash
node <<'NODE'
const lock = require('./package-lock.json');
const entry = lock.packages?.['node_modules/follow-redirects'];

if (!entry) throw new Error('entrada ausente');
if (entry.version !== '1.16.2') {
    throw new Error(`versión inesperada: ${entry.version}`);
}
if (!entry.resolved.endsWith('/follow-redirects-1.16.2.tgz')) {
    throw new Error(`resolved inesperado: ${entry.resolved}`);
}
console.log(`follow-redirects=${entry.version}`);
NODE

npm ci --ignore-scripts --no-audit --no-fund
```

Salida esperada:

```text
package-json=OK
follow-redirects=1.16.2
```

### 5.2 `laravel-muni-shared`

Archivos exactos:

```text
composer.json
composer.lock
```

Cambiar sólo esta dependencia:

```json
"muni-graneros/laravel-muni-shared": "^1.22",
```

No editar `vendor/composer/installed.json` ni `vendor/composer/installed.php`.

Ejecutar:

```bash
composer update muni-graneros/laravel-muni-shared \
  --with-all-dependencies \
  --no-interaction \
  --prefer-dist \
  --no-scripts

composer install --no-interaction --prefer-dist --no-scripts
```

Test completo:

```bash
php -r '
$j = json_decode(file_get_contents("vendor/composer/installed.json"), true, 512, JSON_THROW_ON_ERROR);
$paquetes = $j["packages"] ?? $j;

foreach ($paquetes as $paquete) {
    if (($paquete["name"] ?? null) !== "muni-graneros/laravel-muni-shared") {
        continue;
    }

    $version = (string) ($paquete["version"] ?? "");
    if (version_compare(ltrim($version, "v"), "1.22.0", "<")) {
        fwrite(STDERR, "versión semver insuficiente\n");
        exit(1);
    }

    echo "shared=$version\n";
    exit(0);
}

fwrite(STDERR, "paquete ausente\n");
exit(1);
'
composer validate --strict
```

Salida esperada:

```text
shared=v1.22.1
./composer.json is valid
```

Criterios:

- `installed.json` expone `v1.22.1` o superior.
- Desaparece el alias `dev-feature/... as 1.22.0`.
- `CandadosDelEcosistemaTest.php` supera la comparación semver.
- No se modifica `vendor/` manualmente.

### 5.3 `Dockerfile`

Archivo exacto:

```text
Dockerfile:164
```

La línea debe quedar exactamente:

```dockerfile
RUN apk add --no-cache bash curl supervisor mariadb-client nodejs npm su-exec
```

Test completo:

```bash
grep -Eq '^RUN apk add --no-cache .*([[:space:]])bash([[:space:]]|$)' Dockerfile

docker build -t seguridad-graneros-app .
docker run --rm seguridad-graneros-app bash -c \
  'test -n "$BASH_VERSION" && command -v bash >/dev/null && echo bash=OK'
```

Salida esperada:

```text
bash=OK
```

Criterios:

- La imagen final contiene Bash.
- No cambiar la imagen base ni PHP.
- No imprimir variables de entorno.

## Tarea 6: Añadir concurrencia real a los topes MFA

Archivo exacto:

```text
tests/Feature/MfaTopesDeIntentosTest.php
```

Añadir imports:

```php
use Illuminate\Cache\RateLimiter as RedisRateLimiter;
use Illuminate\Process\Pool;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Process;
```

Conservar intacta la prueba secuencial existente. Añadir este test completo:

```php
it('incrementa el limitador MFA atómicamente entre ocho procesos PHP', function () {
    $limiter = new RedisRateLimiter(Cache::store('redis'));
    $procesos = 8;
    $clave = 'mfa:concurrencia:'.$this->usuario->getKey().':'.bin2hex(random_bytes(8));
    $basePath = base_path();
    $script = tempnam(sys_get_temp_dir(), 'mfa-concurrencia-');

    if ($script === false) {
        throw new RuntimeException('no se pudo crear el script temporal');
    }

    file_put_contents($script, <<<'PHP'
<?php

declare(strict_types=1);

$basePath = $argv[1];

require $basePath.'/vendor/autoload.php';

$app = require $basePath.'/bootstrap/app.php';
$app->make(Illuminate\Contracts\Console\Kernel::class)->bootstrap();

$limiter = new Illuminate\Cache\RateLimiter(
    Illuminate\Support\Facades\Cache::store('redis')
);

fwrite(STDOUT, (string) $limiter->hit($argv[2], 60));
PHP);

    try {
        $resultados = Process::pool(function (Pool $pool) use (
            $script,
            $basePath,
            $clave,
            $procesos
        ): void {
            for ($i = 0; $i < $procesos; $i++) {
                $pool->as((string) $i)
                    ->path($basePath)
                    ->timeout(30)
                    ->command(['php', $script, $basePath, $clave]);
            }
        })->run();

        expect($resultados->successful())->toBeTrue();

        $valores = $resultados->collect()
            ->map(fn ($resultado): int => (int) trim($resultado->output()))
            ->sort()
            ->values()
            ->all();

        expect($valores)
            ->toBe(range(1, $procesos))
            ->and($limiter->attempts($clave))
            ->toBe($procesos);
    } finally {
        @unlink($script);
        $limiter->clear($clave);
    }
})->group('concurrencia', 'seguridad');
```

Comando exacto:

```bash
bash tools/dev/test-aislado.sh mfa_concurrencia \
  tests/Feature/MfaTopesDeIntentosTest.php

bash tools/dev/test-aislado.sh mfa_concurrencia \
  --group=concurrencia \
  tests/Feature/MfaTopesDeIntentosTest.php
```

Salida esperada:

```text
Tests:    ... passed
```

Criterios:

- Se lanzan ocho procesos PHP independientes.
- Todos usan `Cache::store('redis')`.
- Los resultados ordenados son exactamente `1,2,3,4,5,6,7,8`.
- El contador final es `8`.
- La prueba secuencial continúa comprobando que el intento se registra antes de comparar el código.

## Tarea 7: Ejecutar candados y referencias prohibidas

Archivos de evidencia a crear:

```text
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/pest-candados-final.txt
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/pest-candados-final.fallos.txt
```

Comando exacto:

```bash
PEST=(bash tools/dev/test-aislado.sh mfa_candados)
CANDADOS=(
  tests/Feature/MfaSinCopiaPropiaTest.php
  tests/Feature/RescateDelSegundoFactorTest.php
  tests/Feature/CodigoDeRescateTest.php
  tests/Feature/MfaDelPaqueteTest.php
  tests/Feature/MfaTopesDeIntentosTest.php
  tests/Feature/MfaCodigoEnPantallaTest.php
  tests/Feature/TwoFactorCodeSeguroTest.php
  tests/Feature/EstiloDeVerificarMfaTest.php
  tests/Feature/Strix/VerificarMfaSinDeshabilitarElBotonTest.php
  tests/Feature/Auditoria
  tests/Feature/GateMfaLivewireTest.php
  tests/Feature/GateMfaBroadcastingTest.php
  tests/Feature/BroadcastingAuthConTokenComodinTest.php
  tests/Feature/ApiExigeSegundoFactorTest.php
  tests/Feature/SesionAMediasNoAtrapaTest.php
  tests/Feature/CerrarSesionesRevocadasTest.php
  tests/Feature/CorteDeSesionesEnMicrosegundosTest.php
  tests/Feature/RotacionDeClaveCierraSesionesTest.php
  tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php
  tests/Feature/DocumentacionAlDiaTest.php
  tests/Unit/ConfigEnvVaciaTest.php
)

set -o pipefail
"${PEST[@]}" "${CANDADOS[@]}" 2>&1 |
  tee "$EVID/pest-candados-final.txt"

grep -E '^\s*(FAILED|ERROR)\s' "$EVID/pest-candados-final.txt" |
  sort -u > "$EVID/pest-candados-final.fallos.txt" || true

test ! -s "$EVID/pest-candados-final.fallos.txt"
```

Verificación de referencias:

```bash
if rg -nP --include='*.php' \
  'App\\(Livewire\\VerificarMfa|Console\\Commands\\CodigoDeRescate|Http\\Middleware\\(ExigirSegundoFactor|CerrarSesionesRevocadas)|Support\\(MarcaDeVerificacion|CodigoPendiente|RescateDeCuenta))|livewire\.verificar-mfa|[\x27"]auth\.two_factor_verified[\x27"]' \
  app bootstrap config routes resources/views tests database |
  grep -v 'tests/Feature/MfaSinCopiaPropiaTest.php'
then
  exit 1
else
  echo "referencias-mfa-propias=0"
fi
```

Salida esperada:

```text
referencias-mfa-propias=0
```

Criterios:

- `pest-candados-final.fallos.txt` está vacío.
- No aparecen las clases, configuración o vista MFA retiradas.
- No se omiten fallos mediante filtros adicionales.

## Tarea 8: Pint, PHPStan, suite completa y README

Archivos de evidencia:

```text
evidencia/pint-final.txt
evidencia/phpstan-final.txt
evidencia/pest-completa-final.txt
evidencia/pest-concurrencia-final.txt
evidencia/fallos-finales.txt
```

Ejecutar:

```bash
RUN=(docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" \
  -v "$PWD:/app" -w /app -e HOME=/tmp seguridad-graneros-app)

"${RUN[@]}" ./vendor/bin/pint --test 2>&1 |
  tee "$EVID/pint-final.txt"

"${RUN[@]}" php -d memory_limit=1G ./vendor/bin/phpstan \
  analyse --memory-limit=1G --no-progress 2>&1 |
  tee "$EVID/phpstan-final.txt"

bash tools/dev/test-aislado.sh mfa_final \
  --parallel --processes=4 --exclude-group=concurrencia 2>&1 |
  tee "$EVID/pest-completa-final.txt"

bash tools/dev/test-aislado.sh mfa_final \
  --group=concurrencia 2>&1 |
  tee "$EVID/pest-concurrencia-final.txt"

grep -E '^\s*(FAILED|ERROR)\s' \
  "$EVID/pest-candados-final.txt" \
  "$EVID/pest-completa-final.txt" \
  "$EVID/pest-concurrencia-final.txt" |
  sort -u > "$EVID/fallos-finales.txt" || true

test ! -s "$EVID/fallos-finales.txt"
grep -q 'PASS' "$EVID/pint-final.txt"
grep -q '\[OK\] No errors' "$EVID/phpstan-final.txt"
```

Salida esperada:

```text
PASS ... files
[OK] No errors
Tests: ... passed
```

Después de una suite verde, actualizar únicamente `README.md:54`:

```bash
N="$(sed -n 's/.*Tests:[[:space:]]*\([0-9][0-9]*\) passed.*/\1/p' \
  "$EVID/pest-completa-final.txt" | tail -1)"

test -n "$N"

perl -0pi -e "s/\(4050\+ pruebas\)/(${N}+ pruebas)/" README.md
```

Test completo:

```bash
bash tools/dev/test-aislado.sh mfa_readme \
  tests/Feature/DocumentacionAlDiaTest.php

grep -qE "\(${N}\+ pruebas\)" README.md
```

Criterios:

- No queda ningún `FAILED` ni `ERROR`.
- Pint termina en `PASS`.
- PHPStan termina en `[OK] No errors`.
- El número del README procede de `pest-completa-final.txt`, no de una estimación.
- Si la suite no queda verde, no modificar el README.

## Tarea 9: Crear el commit merge sólo con autorización humana

Archivos exactos fuera del repositorio:

```text
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/verificacion.txt
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/mensaje-merge.txt
```

Antes de preparar el commit:

```bash
test -z "$(git status --short -- .env.example)" || {
  echo "BLOQUEADO: .env.example requiere decisión humana"
  exit 2
}

test "$(git diff --name-only --diff-filter=U | wc -l)" -eq 0
test "$(git status --short | grep -E '^(DU|UD|UU|AA|AU|UA)' | wc -l)" -eq 0
test -z "$(git status --short --untracked-files=all)"
test ! -s "$EVID/sin-anadir-dudosos.txt"
test "$(git diff --cached | grep -cE '^\+(<{7}|={7}|>{7})' || true)" -eq 0
```

Crear `mensaje-merge.txt` con:

```text
chore(merge): concluye integración MFA pendiente

- Conserva las resoluciones verificadas del merge.
- Adapta las pruebas MFA al contrato de laravel-muni-mfa.
- Regenera los locks de Composer y npm según los contratos declarados.
- Instala bash en la imagen final.
- Verifica broadcaster, sesión regenerada, concurrencia y suite completa.
```

Test del mensaje:

```bash
test "$(grep -ciE 'co-authored-by|anthropic|claude' "$ESTADO/mensaje-merge.txt")" -eq 0
```

No ejecutar el commit sin autorización humana explícita. Con autorización:

```bash
MERGE_PARENT="$(git rev-parse MERGE_HEAD)"

git commit -F "$ESTADO/mensaje-merge.txt"

test "$(git rev-parse HEAD^2)" = "$MERGE_PARENT"
test "$(git status --porcelain=v1 | wc -l)" -eq 0
git log -1 --format='%s' | grep -qx \
  'chore(merge): concluye integración MFA pendiente'
```

Salida esperada:

```text
chore(merge): concluye integración MFA pendiente
```

Criterios:

- Commit con dos padres.
- `HEAD^2` es exactamente el `MERGE_HEAD` capturado antes del commit.
- Árbol limpio.
- Sin push, PR ni merge remoto.
- Si `.env.example` sigue `MM`, detenerse sin hacer commit.

## Fuera de alcance

- No leer, imprimir, copiar ni resumir valores de `.env`, `.env.example`, credenciales, tokens, certificados, llaves o archivos SOPS.
- No revertir ni añadir `.env.example` sin autorización humana explícita.
- No modificar `main`, `master`, `develop` ni cambiar de rama.
- No ejecutar `git reset`, `git checkout`, `git clean`, `git stash`, `git merge --abort` ni `rebase`.
- No modificar `vendor/` manualmente.
- No cambiar la política MFA del paquete ni el cast `hashed` de `User`.
- No relajar aserciones de seguridad.
- No modificar el pin de `.githooks/strix-guard.sha256`.
- No ejecutar `push`, abrir PR ni hacer merge remoto.
- No ejecutar Playwright, emulador Android, `vision/` ni `transcriptor/`.
- No actualizar el README antes de una suite final completamente verde.
- No usar una prueba secuencial como sustituto de la prueba concurrente.

PLAN_LISTO
## Diagnóstico

- `sesion` no está instalado; Git sí pudo ejecutarse.
- El repositorio está en una fusión abierta, rama `bugfix/minimax-cve-2026-10-27`, `HEAD=2e3bdefa`, `MERGE_HEAD=f3acf18f`; no hay conflictos sin resolver (`git diff --name-only --diff-filter=U` devuelve `0`).
- `origin/develop` apunta actualmente a `b87d440`, pero la fusión activa usa `f3acf18f`; no se debe retargetear ni recrear la fusión.
- `.env.example` está `MM`: contiene cambios ajenos potencialmente sensibles. No leer, revertir ni incluir sus valores.
- Ya están resueltos y staged:
  - `app/Support/CorteDeConexionesEnVivo.php`
  - `resources/views/vendor/muni-mfa/verificar-mfa.blade.php`
  - `tests/Feature/MfaSinCopiaPropiaTest.php`
  - `tests/Feature/RescateDelSegundoFactorTest.php`
- `CLAUDE.md` coincide con `MERGE_HEAD`; `.githooks/` también coincide y `public/` contiene 38 rutas staged provenientes de la rama integrada.
- `package.json:64` exige `follow-redirects` `1.16.2`, pero `package-lock.json:3815-3817` conserva `1.16.1`.
- `tests/Feature/CodigoDeRescateTest.php:133-138` configura `reverb-doble`, pero no llama a `Broadcast::forgetDrivers()`. Las expectativas `once()` están en `:601` y `:610`.
- El paquete regenera la sesión en `vendor/muni-graneros/laravel-muni-mfa/src/Livewire/VerificarMfa.php:352-368`; el test posterior usa la sesión obsoleta en `tests/Feature/RescateDelSegundoFactorTest.php:88-99`, causando `302` en `/admin`.
- `Dockerfile:164` instala `curl supervisor mariadb-client nodejs npm su-exec`, pero no `bash`.
- `composer.json:30`, `composer.lock:5661` y `vendor/composer/installed.json:7170` todavía usan `dev-feature/segundo-factor-muni-mfa`. `MERGE_HEAD:composer.lock` ya contiene `v1.22.1`.
- `tests/Feature/MfaTopesDeIntentosTest.php:53-61` sólo realiza una llamada secuencial. Además, `phpunit.xml:26` fuerza `CACHE_STORE=array`; una prueba concurrente debe usar explícitamente Redis.
- `README.md:54` declara `4050+ pruebas`; la última evidencia registra `4936 passed` y `23 failed` en `evidencia/pest-completa.txt:472`. No actualizar hasta obtener una corrida verde.
- `evidencia/resoluciones.md` no existe.
- La evidencia previa de Pint y PHPStan ya está verde (`evidencia/pint.txt:3`, `evidencia/phpstan.txt:3`), pero debe repetirse al final.

## Patrones de diseño (Refactoring Guru)

**No**. La solución integra dependencias, conserva resoluciones de merge y adapta pruebas a contratos existentes; no introduce una abstracción nueva que justifique un patrón.

## Cambios al plan

- Se conservan las tareas ya cumplidas de `CLAUDE.md`, `.githooks/`, `public/` y los cuatro archivos MFA staged.
- Se corrige la afirmación incorrecta de que el índice ya usa `v1.22.1`: el índice actual aún usa la rama `dev-feature/...`.
- Se elimina cualquier instrucción destructiva como `git checkout --`, `git reset`, `stash` o `merge --abort`.
- La prueba concurrente usará explícitamente `Cache::store('redis')`, porque `phpunit.xml:26` fuerza el almacén `array`.
- Los criterios funcionales no cambian: cero fallos, Pint verde, PHPStan sin errores, candados verdes y merge consistente.
- El árbol limpio queda condicionado a que una persona autorice qué hacer con el cambio ajeno de `.env.example`; el agente no puede revertirlo ni añadirlo por su cuenta.

## Tarea 0: Capturar el estado sin alterar el merge

Archivos exactos fuera del repositorio:

```text
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/status-inicial.txt
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/merge-inicial.txt
```

Ejecutar:

```bash
cd /home/cesar/Dev/muni/seguridad-graneros-mfa

ESTADO=/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01
EVID="$ESTADO/evidencia"

command -v sesion >/dev/null && sesion estado . || echo "sesion no instalado"
git status --short --untracked-files=all > "$EVID/status-inicial.txt"
{
  git branch --show-current
  git rev-parse --short HEAD
  git rev-parse --verify MERGE_HEAD
  git diff --name-only --diff-filter=U
  git rev-parse --verify origin/develop
} > "$EVID/merge-inicial.txt"

test "$(git branch --show-current)" = "bugfix/minimax-cve-2026-10-27"
test "$(git diff --name-only --diff-filter=U | wc -l)" -eq 0
test -n "$(git rev-parse --verify MERGE_HEAD)"
test "$(git status --short -- .env.example | cut -c1-2)" = "MM"
echo "estado-inicial=OK"
```

Salida esperada:

```text
sesion no instalado
estado-inicial=OK
```

Criterios:

- `MERGE_HEAD` sigue siendo `f3acf18f`.
- No se ejecutan comandos destructivos.
- `.env.example` permanece sin leer y sin modificar.
- Si falta `MERGE_HEAD`, detenerse.

## Tarea 1: Conservar las resoluciones ya correctas

Archivos exactos, sólo verificación:

```text
CLAUDE.md
.githooks/pre-commit
.githooks/commit-msg
.githooks/pre-push
.githooks/pre-push.xeon-strix-original
.githooks/strix-guard.sha256
public/*
```

Test completo:

```bash
test "$(git diff --cached --quiet MERGE_HEAD -- CLAUDE.md; echo $?)" -eq 0
test "$(git diff --cached --quiet MERGE_HEAD -- .githooks; echo $?)" -eq 0
test "$(git diff --cached --name-only -- public/ | wc -l)" -eq 38
test "$(grep -c '^# Cadena de custodia de fotos de terreno' CLAUDE.md)" -eq 1
test "$(grep -c 'PROTOCOLO OBLIGATORIO DE GITFLOW' CLAUDE.md)" -eq 0
echo "documentacion-hooks-public=OK"
```

Salida esperada:

```text
documentacion-hooks-public=OK
```

Criterios:

- No modificar estos archivos.
- No modificar el pin de `.githooks/strix-guard.sha256`.
- No añadir respaldos Xeon.

## Tarea 2: Crear las 14 resoluciones fuera del repositorio

Archivo exacto a crear:

```text
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/resoluciones.md
```

Debe contener exactamente estas 14 entradas:

1. `CHANGELOG.md`: conservar el texto integrado y la viñeta propia de `HEAD`.
2. `README.md`: conservar el texto integrado; el número de pruebas se actualizará sólo en la Tarea 8.
3. `android/gradle/wrapper/gradle-wrapper.properties`: conservar Gradle `8.14.6`.
4. `app/Console/Commands/CodigoDeRescate.php`: mantener eliminado; lo provee `laravel-muni-mfa`.
5. `app/Livewire/VerificarMfa.php`: mantener eliminado; lo provee `laravel-muni-mfa`.
6. `config/mfa.php`: mantener eliminado; usar `config/muni-mfa.php`.
7. `resources/views/livewire/verificar-mfa.blade.php`: mantener eliminado; usar la vista publicada del paquete.
8. `tests/Feature/CodigoDeRescateTest.php`: conservar la adaptación a `Muni\Mfa`.
9. `app/Providers/AppServiceProvider.php`: conservar el listener de corte de WebSockets sin duplicar listeners MFA.
10. `composer.lock`: regenerar para `composer.json` y resolver `laravel-muni-shared` a una versión semver.
11. `package-lock.json`: regenerar para satisfacer los overrides de `package.json`.
12. `routes/web.php`: no registrar manualmente `/verificar-mfa`.
13. `tests/Feature/MfaTopesDeIntentosTest.php`: conservar la política del paquete y añadir concurrencia real.
14. `tests/Unit/ConfigEnvVaciaTest.php`: usar `muni-mfa`, nunca `mfa`.

Anexo obligatorio:

```text
Anexo:
- Los cuatro archivos MFA ya staged se conservan.
- CLAUDE.md coincide con MERGE_HEAD.
- .githooks/ coincide con MERGE_HEAD.
- public/ conserva las 38 rutas integradas.
- Pint y PHPStan ya tenían evidencia verde, pero se repetirán al final.
```

Test completo:

```bash
test -f "$EVID/resoluciones.md"
test "$(grep -cE '^[[:space:]]*[0-9]+\.' "$EVID/resoluciones.md")" -eq 14
! grep -q 'DISCREPA' "$EVID/resoluciones.md"
grep -q '^Anexo:' "$EVID/resoluciones.md"
grep -q 'CLAUDE.md' "$EVID/resoluciones.md"
grep -q '\.githooks/' "$EVID/resoluciones.md"
grep -q 'public/' "$EVID/resoluciones.md"
echo "resoluciones=OK"
```

Salida esperada:

```text
resoluciones=OK
```

## Tarea 3: Verificar los cuatro archivos MFA ya staged

Archivos exactos, no recrear:

```text
app/Support/CorteDeConexionesEnVivo.php
resources/views/vendor/muni-mfa/verificar-mfa.blade.php
tests/Feature/MfaSinCopiaPropiaTest.php
tests/Feature/RescateDelSegundoFactorTest.php
```

Test completo:

```bash
for archivo in \
  app/Support/CorteDeConexionesEnVivo.php \
  resources/views/vendor/muni-mfa/verificar-mfa.blade.php \
  tests/Feature/MfaSinCopiaPropiaTest.php \
  tests/Feature/RescateDelSegundoFactorTest.php
do
  test -f "$archivo"
  git diff --cached --quiet -- "$archivo"
done

test "$(grep -c 'Muni\\Mfa' tests/Feature/RescateDelSegundoFactorTest.php)" -ge 3
test "$(grep -c "'--force' => true" tests/Feature/RescateDelSegundoFactorTest.php)" -eq 1
test "$(grep -c 'CodigoPendiente::huella' tests/Feature/RescateDelSegundoFactorTest.php)" -eq 1
test "$(grep -c 'Hash::check' tests/Feature/RescateDelSegundoFactorTest.php)" -eq 0
grep -q 'aria-disabled' resources/views/vendor/muni-mfa/verificar-mfa.blade.php
echo "archivos-mfa-staged=OK"
```

Salida esperada:

```text
archivos-mfa-staged=OK
```

Criterios:

- No modificar `vendor/`.
- No eliminar la vista publicada.
- Los cuatro archivos permanecen en el índice.

## Tarea 4: Corregir las pruebas MFA y el broadcaster cacheado

Archivos exactos a modificar:

```text
tests/Feature/CodigoDeRescateTest.php
tests/Feature/RescateDelSegundoFactorTest.php
tests/Feature/MfaSinCopiaPropiaTest.php
tests/Feature/MfaCodigoEnPantallaTest.php
tests/Feature/Auditoria/AMfaAtadaAlUsuarioTest.php
tests/Feature/CorteDeSesionesEnMicrosegundosTest.php
tests/Unit/ConfigEnvVaciaTest.php
```

### 4.1 Broadcaster

Reemplazar exclusivamente `conReverbDoble()` por:

```php
function conReverbDoble(Pusher $pusher): void
{
    Broadcast::extend('reverb-doble', fn () => new PusherBroadcaster($pusher));
    config()->set('broadcasting.connections.reverb-doble', ['driver' => 'reverb-doble']);
    config()->set('broadcasting.default', 'reverb-doble');

    // BroadcastManager pudo resolver y cachear el driver durante el bootstrap.
    // La configuración del doble debe ser seguida por esta invalidación.
    Broadcast::forgetDrivers();
}
```

Conservar sin cambios las expectativas:

```php
$pusher->shouldReceive('terminateUserConnections')
    ->once()
    ->with((string) $usuario->id);
```

y:

```php
$pusher->shouldReceive('terminateUserConnections')
    ->once()
    ->andThrow(new ApiErrorException('Reverb no responde'));
```

Test completo:

```bash
bash tools/dev/test-aislado.sh mfa_reverb \
  tests/Feature/CodigoDeRescateTest.php \
  --filter='pide a Reverb cortar los WebSockets|si Reverb no responde'
```

Salida esperada:

```text
Tests:    2 passed
```

### 4.2 Sesión regenerada

En `tests/Feature/RescateDelSegundoFactorTest.php:88-99`, conservar la regeneración realizada por el paquete y guardar el identificador después de Livewire:

```php
$cuenta = entrarDespuesDelRescate($this->cuenta);

Livewire::actingAs($cuenta)->test(VerificarMfa::class)
    ->set('code', $codigo)
    ->call('verificar')
    ->assertHasNoErrors()
    ->assertRedirect();

$sesionRegenerada = session()->getId();

expect(MarcaDeVerificacion::estaVerificada())->toBeTrue()
    ->and($this->cuenta->fresh()->two_factor_code)->toBeNull();

$this->withCookie(config('session.cookie'), $sesionRegenerada)
    ->get('/admin')
    ->assertOk();
```

No sembrar manualmente `MarcaDeVerificacion::CLAVE`. No eliminar `session()->regenerate()` del paquete.

Test completo:

```bash
bash tools/dev/test-aislado.sh mfa_rescate \
  tests/Feature/RescateDelSegundoFactorTest.php \
  --filter='con el correo sin salir'
```

Salida esperada:

```text
Tests:    1 passed
```

### 4.3 Contrato del paquete

Conservar:

- `CodigoPendiente::generar()`.
- `CodigoPendiente::huella()`.
- `Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas`.
- `config('muni-mfa.*')`.
- Regex de `MfaSinCopiaPropiaTest.php` limitadas a llamadas `config(...)`.
- No comparar `two_factor_code` con `Hash::check()`.

Test completo:

```bash
bash tools/dev/test-aislado.sh mfa_contrato \
  tests/Feature/MfaSinCopiaPropiaTest.php \
  tests/Feature/MfaCodigoEnPantallaTest.php \
  tests/Feature/Auditoria/AMfaAtadaAlUsuarioTest.php \
  tests/Feature/CorteDeSesionesEnMicrosegundosTest.php \
  tests/Unit/ConfigEnvVaciaTest.php
```

Salida esperada:

```text
Tests:    ... passed
```

Criterios:

- Las expectativas de Reverb siguen siendo `once()`.
- `/admin` responde `200` después del rescate.
- No reaparecen clases, config ni vistas MFA propias.
- No se relajan aserciones de seguridad.

## Tarea 5: Regenerar dependencias e instalar Bash

### 5.1 `package-lock.json`

Archivos exactos:

```text
package-lock.json
```

`package.json` sólo se modifica si el valor actual no coincide con `1.16.2`.

Ejecutar:

```bash
node -e '
const p = require("./package.json");
if (p.overrides?.["follow-redirects"] !== "1.16.2") process.exit(1);
console.log("package-json=OK");
'

npm install --package-lock-only --ignore-scripts --no-audit --no-fund
```

Test completo:

```bash
node <<'NODE'
const lock = require('./package-lock.json');
const entry = lock.packages?.['node_modules/follow-redirects'];

if (!entry) throw new Error('entrada ausente');
if (entry.version !== '1.16.2') {
    throw new Error(`versión inesperada: ${entry.version}`);
}
if (!entry.resolved.endsWith('/follow-redirects-1.16.2.tgz')) {
    throw new Error(`resolved inesperado: ${entry.resolved}`);
}
console.log(`follow-redirects=${entry.version}`);
NODE

npm ci --ignore-scripts --no-audit --no-fund
```

Salida esperada:

```text
package-json=OK
follow-redirects=1.16.2
```

### 5.2 `laravel-muni-shared`

Archivos exactos:

```text
composer.json
composer.lock
```

Cambiar sólo esta dependencia:

```json
"muni-graneros/laravel-muni-shared": "^1.22",
```

No editar `vendor/composer/installed.json` ni `vendor/composer/installed.php`.

Ejecutar:

```bash
composer update muni-graneros/laravel-muni-shared \
  --with-all-dependencies \
  --no-interaction \
  --prefer-dist \
  --no-scripts

composer install --no-interaction --prefer-dist --no-scripts
```

Test completo:

```bash
php -r '
$j = json_decode(file_get_contents("vendor/composer/installed.json"), true, 512, JSON_THROW_ON_ERROR);
$paquetes = $j["packages"] ?? $j;

foreach ($paquetes as $paquete) {
    if (($paquete["name"] ?? null) !== "muni-graneros/laravel-muni-shared") {
        continue;
    }

    $version = (string) ($paquete["version"] ?? "");
    if (version_compare(ltrim($version, "v"), "1.22.0", "<")) {
        fwrite(STDERR, "versión semver insuficiente\n");
        exit(1);
    }

    echo "shared=$version\n";
    exit(0);
}

fwrite(STDERR, "paquete ausente\n");
exit(1);
'
composer validate --strict
```

Salida esperada:

```text
shared=v1.22.1
./composer.json is valid
```

Criterios:

- `installed.json` expone `v1.22.1` o superior.
- Desaparece el alias `dev-feature/... as 1.22.0`.
- `CandadosDelEcosistemaTest.php` supera la comparación semver.
- No se modifica `vendor/` manualmente.

### 5.3 `Dockerfile`

Archivo exacto:

```text
Dockerfile:164
```

La línea debe quedar exactamente:

```dockerfile
RUN apk add --no-cache bash curl supervisor mariadb-client nodejs npm su-exec
```

Test completo:

```bash
grep -Eq '^RUN apk add --no-cache .*([[:space:]])bash([[:space:]]|$)' Dockerfile

docker build -t seguridad-graneros-app .
docker run --rm seguridad-graneros-app bash -c \
  'test -n "$BASH_VERSION" && command -v bash >/dev/null && echo bash=OK'
```

Salida esperada:

```text
bash=OK
```

Criterios:

- La imagen final contiene Bash.
- No cambiar la imagen base ni PHP.
- No imprimir variables de entorno.

## Tarea 6: Añadir concurrencia real a los topes MFA

Archivo exacto:

```text
tests/Feature/MfaTopesDeIntentosTest.php
```

Añadir imports:

```php
use Illuminate\Cache\RateLimiter as RedisRateLimiter;
use Illuminate\Process\Pool;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Process;
```

Conservar intacta la prueba secuencial existente. Añadir este test completo:

```php
it('incrementa el limitador MFA atómicamente entre ocho procesos PHP', function () {
    $limiter = new RedisRateLimiter(Cache::store('redis'));
    $procesos = 8;
    $clave = 'mfa:concurrencia:'.$this->usuario->getKey().':'.bin2hex(random_bytes(8));
    $basePath = base_path();
    $script = tempnam(sys_get_temp_dir(), 'mfa-concurrencia-');

    if ($script === false) {
        throw new RuntimeException('no se pudo crear el script temporal');
    }

    file_put_contents($script, <<<'PHP'
<?php

declare(strict_types=1);

$basePath = $argv[1];

require $basePath.'/vendor/autoload.php';

$app = require $basePath.'/bootstrap/app.php';
$app->make(Illuminate\Contracts\Console\Kernel::class)->bootstrap();

$limiter = new Illuminate\Cache\RateLimiter(
    Illuminate\Support\Facades\Cache::store('redis')
);

fwrite(STDOUT, (string) $limiter->hit($argv[2], 60));
PHP);

    try {
        $resultados = Process::pool(function (Pool $pool) use (
            $script,
            $basePath,
            $clave,
            $procesos
        ): void {
            for ($i = 0; $i < $procesos; $i++) {
                $pool->as((string) $i)
                    ->path($basePath)
                    ->timeout(30)
                    ->command(['php', $script, $basePath, $clave]);
            }
        })->run();

        expect($resultados->successful())->toBeTrue();

        $valores = $resultados->collect()
            ->map(fn ($resultado): int => (int) trim($resultado->output()))
            ->sort()
            ->values()
            ->all();

        expect($valores)
            ->toBe(range(1, $procesos))
            ->and($limiter->attempts($clave))
            ->toBe($procesos);
    } finally {
        @unlink($script);
        $limiter->clear($clave);
    }
})->group('concurrencia', 'seguridad');
```

Comando exacto:

```bash
bash tools/dev/test-aislado.sh mfa_concurrencia \
  tests/Feature/MfaTopesDeIntentosTest.php

bash tools/dev/test-aislado.sh mfa_concurrencia \
  --group=concurrencia \
  tests/Feature/MfaTopesDeIntentosTest.php
```

Salida esperada:

```text
Tests:    ... passed
```

Criterios:

- Se lanzan ocho procesos PHP independientes.
- Todos usan `Cache::store('redis')`.
- Los resultados ordenados son exactamente `1,2,3,4,5,6,7,8`.
- El contador final es `8`.
- La prueba secuencial continúa comprobando que el intento se registra antes de comparar el código.

## Tarea 7: Ejecutar candados y referencias prohibidas

Archivos de evidencia a crear:

```text
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/pest-candados-final.txt
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/pest-candados-final.fallos.txt
```

Comando exacto:

```bash
PEST=(bash tools/dev/test-aislado.sh mfa_candados)
CANDADOS=(
  tests/Feature/MfaSinCopiaPropiaTest.php
  tests/Feature/RescateDelSegundoFactorTest.php
  tests/Feature/CodigoDeRescateTest.php
  tests/Feature/MfaDelPaqueteTest.php
  tests/Feature/MfaTopesDeIntentosTest.php
  tests/Feature/MfaCodigoEnPantallaTest.php
  tests/Feature/TwoFactorCodeSeguroTest.php
  tests/Feature/EstiloDeVerificarMfaTest.php
  tests/Feature/Strix/VerificarMfaSinDeshabilitarElBotonTest.php
  tests/Feature/Auditoria
  tests/Feature/GateMfaLivewireTest.php
  tests/Feature/GateMfaBroadcastingTest.php
  tests/Feature/BroadcastingAuthConTokenComodinTest.php
  tests/Feature/ApiExigeSegundoFactorTest.php
  tests/Feature/SesionAMediasNoAtrapaTest.php
  tests/Feature/CerrarSesionesRevocadasTest.php
  tests/Feature/CorteDeSesionesEnMicrosegundosTest.php
  tests/Feature/RotacionDeClaveCierraSesionesTest.php
  tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php
  tests/Feature/DocumentacionAlDiaTest.php
  tests/Unit/ConfigEnvVaciaTest.php
)

set -o pipefail
"${PEST[@]}" "${CANDADOS[@]}" 2>&1 |
  tee "$EVID/pest-candados-final.txt"

grep -E '^\s*(FAILED|ERROR)\s' "$EVID/pest-candados-final.txt" |
  sort -u > "$EVID/pest-candados-final.fallos.txt" || true

test ! -s "$EVID/pest-candados-final.fallos.txt"
```

Verificación de referencias:

```bash
if rg -nP --include='*.php' \
  'App\\(Livewire\\VerificarMfa|Console\\Commands\\CodigoDeRescate|Http\\Middleware\\(ExigirSegundoFactor|CerrarSesionesRevocadas)|Support\\(MarcaDeVerificacion|CodigoPendiente|RescateDeCuenta))|livewire\.verificar-mfa|[\x27"]auth\.two_factor_verified[\x27"]' \
  app bootstrap config routes resources/views tests database |
  grep -v 'tests/Feature/MfaSinCopiaPropiaTest.php'
then
  exit 1
else
  echo "referencias-mfa-propias=0"
fi
```

Salida esperada:

```text
referencias-mfa-propias=0
```

Criterios:

- `pest-candados-final.fallos.txt` está vacío.
- No aparecen las clases, configuración o vista MFA retiradas.
- No se omiten fallos mediante filtros adicionales.

## Tarea 8: Pint, PHPStan, suite completa y README

Archivos de evidencia:

```text
evidencia/pint-final.txt
evidencia/phpstan-final.txt
evidencia/pest-completa-final.txt
evidencia/pest-concurrencia-final.txt
evidencia/fallos-finales.txt
```

Ejecutar:

```bash
RUN=(docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" \
  -v "$PWD:/app" -w /app -e HOME=/tmp seguridad-graneros-app)

"${RUN[@]}" ./vendor/bin/pint --test 2>&1 |
  tee "$EVID/pint-final.txt"

"${RUN[@]}" php -d memory_limit=1G ./vendor/bin/phpstan \
  analyse --memory-limit=1G --no-progress 2>&1 |
  tee "$EVID/phpstan-final.txt"

bash tools/dev/test-aislado.sh mfa_final \
  --parallel --processes=4 --exclude-group=concurrencia 2>&1 |
  tee "$EVID/pest-completa-final.txt"

bash tools/dev/test-aislado.sh mfa_final \
  --group=concurrencia 2>&1 |
  tee "$EVID/pest-concurrencia-final.txt"

grep -E '^\s*(FAILED|ERROR)\s' \
  "$EVID/pest-candados-final.txt" \
  "$EVID/pest-completa-final.txt" \
  "$EVID/pest-concurrencia-final.txt" |
  sort -u > "$EVID/fallos-finales.txt" || true

test ! -s "$EVID/fallos-finales.txt"
grep -q 'PASS' "$EVID/pint-final.txt"
grep -q '\[OK\] No errors' "$EVID/phpstan-final.txt"
```

Salida esperada:

```text
PASS ... files
[OK] No errors
Tests: ... passed
```

Después de una suite verde, actualizar únicamente `README.md:54`:

```bash
N="$(sed -n 's/.*Tests:[[:space:]]*\([0-9][0-9]*\) passed.*/\1/p' \
  "$EVID/pest-completa-final.txt" | tail -1)"

test -n "$N"

perl -0pi -e "s/\(4050\+ pruebas\)/(${N}+ pruebas)/" README.md
```

Test completo:

```bash
bash tools/dev/test-aislado.sh mfa_readme \
  tests/Feature/DocumentacionAlDiaTest.php

grep -qE "\(${N}\+ pruebas\)" README.md
```

Criterios:

- No queda ningún `FAILED` ni `ERROR`.
- Pint termina en `PASS`.
- PHPStan termina en `[OK] No errors`.
- El número del README procede de `pest-completa-final.txt`, no de una estimación.
- Si la suite no queda verde, no modificar el README.

## Tarea 9: Crear el commit merge sólo con autorización humana

Archivos exactos fuera del repositorio:

```text
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/evidencia/verificacion.txt
/home/cesar/.local/state/minimax-arquitecto/seguridad-graneros-mfa-3b98f5a54f9b/integrar-reanudar-2026-11-01/mensaje-merge.txt
```

Antes de preparar el commit:

```bash
test -z "$(git status --short -- .env.example)" || {
  echo "BLOQUEADO: .env.example requiere decisión humana"
  exit 2
}

test "$(git diff --name-only --diff-filter=U | wc -l)" -eq 0
test "$(git status --short | grep -E '^(DU|UD|UU|AA|AU|UA)' | wc -l)" -eq 0
test -z "$(git status --short --untracked-files=all)"
test ! -s "$EVID/sin-anadir-dudosos.txt"
test "$(git diff --cached | grep -cE '^\+(<{7}|={7}|>{7})' || true)" -eq 0
```

Crear `mensaje-merge.txt` con:

```text
chore(merge): concluye integración MFA pendiente

- Conserva las resoluciones verificadas del merge.
- Adapta las pruebas MFA al contrato de laravel-muni-mfa.
- Regenera los locks de Composer y npm según los contratos declarados.
- Instala bash en la imagen final.
- Verifica broadcaster, sesión regenerada, concurrencia y suite completa.
```

Test del mensaje:

```bash
test "$(grep -ciE 'co-authored-by|anthropic|claude' "$ESTADO/mensaje-merge.txt")" -eq 0
```

No ejecutar el commit sin autorización humana explícita. Con autorización:

```bash
MERGE_PARENT="$(git rev-parse MERGE_HEAD)"

git commit -F "$ESTADO/mensaje-merge.txt"

test "$(git rev-parse HEAD^2)" = "$MERGE_PARENT"
test "$(git status --porcelain=v1 | wc -l)" -eq 0
git log -1 --format='%s' | grep -qx \
  'chore(merge): concluye integración MFA pendiente'
```

Salida esperada:

```text
chore(merge): concluye integración MFA pendiente
```

Criterios:

- Commit con dos padres.
- `HEAD^2` es exactamente el `MERGE_HEAD` capturado antes del commit.
- Árbol limpio.
- Sin push, PR ni merge remoto.
- Si `.env.example` sigue `MM`, detenerse sin hacer commit.

## Fuera de alcance

- No leer, imprimir, copiar ni resumir valores de `.env`, `.env.example`, credenciales, tokens, certificados, llaves o archivos SOPS.
- No revertir ni añadir `.env.example` sin autorización humana explícita.
- No modificar `main`, `master`, `develop` ni cambiar de rama.
- No ejecutar `git reset`, `git checkout`, `git clean`, `git stash`, `git merge --abort` ni `rebase`.
- No modificar `vendor/` manualmente.
- No cambiar la política MFA del paquete ni el cast `hashed` de `User`.
- No relajar aserciones de seguridad.
- No modificar el pin de `.githooks/strix-guard.sha256`.
- No ejecutar `push`, abrir PR ni hacer merge remoto.
- No ejecutar Playwright, emulador Android, `vision/` ni `transcriptor/`.
- No actualizar el README antes de una suite final completamente verde.
- No usar una prueba secuencial como sustituto de la prueba concurrente.

PLAN_LISTO
