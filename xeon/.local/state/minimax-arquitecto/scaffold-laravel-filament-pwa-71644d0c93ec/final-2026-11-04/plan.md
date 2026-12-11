## Diagnóstico

- La rama está limpia en `bugfix/claude-correo-en-log-2026-10-29`; `sesion` no está instalado. No se editaron archivos.
- `HuellaDeCuenta::normalizar()` solo aplica `trim`, espacios Unicode y `mb_strtolower`; no usa `Normalizer::FORM_KC/FORM_D`, ni elimina `Mn`/`Cf` (`app/Support/Seguridad/HuellaDeCuenta.php:64-74`). `class_exists('Normalizer')` devuelve `true`.
- `users.email` usa el esquema UTF-8 con `utf8mb4_unicode_ci` (`docker/mariadb-init/01-bd-de-pruebas.sql:12-13`; columna `email` en `database/migrations/0001_01_01_000000_create_users_table.php:14-18`). Las letras de ancho completo pueden resolver la misma cuenta.
- `Ingresar::authenticate()` calcula la llave antes de cualquier `try` (`app/Filament/Pages/Auth/Ingresar.php:79-84`). `cuentaDelLimitador()` solo captura `InvalidArgumentException` (`app/Filament/Pages/Auth/Ingresar.php:275-295`), por lo que una `APP_KEY` ausente produce `RuntimeException`.
- La devolución ya está corregida: `RateLimiter::clear()` solo se ejecuta cuando el `decrement()` queda negativo, es decir, en la rama de ventana vencida (`app/Filament/Pages/Auth/SolicitarRecuperacion.php:239-247`). Para una devolución normal el temporizador se conserva; falta que el test lo compruebe (`tests/Feature/TopeDeRecuperacionPorCuentaTest.php:266-295`).
- No existen `tests/Unit/AuditoriaFueraDeImagenTest.php` ni `tests/Unit/PinDelEscanerStrixGuardTest.php`; esos hallazgos no aplican a este repo.
- El pool de Octane sí está dimensionado: desarrollo usa `--workers=auto` y `cpus: 2` (`docker-entrypoint.sh:133-140`, `docker-compose.yml:3-6`); producción usa `OCTANE_WORKERS:-2` (`docker/docker-entrypoint.prod.sh:83-89`).
- `reporte.md` está versionado y contiene una verificación incorrecta para esta rama: usa otro checkout, otro contenedor y otro esquema (`reporte.md:12-40`). Debe sustituirse por evidencia del worktree actual. No debe añadirse a `.gitignore`, porque la aceptación exige conservarlo.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección localizada de normalización, manejo de excepciones y preservación de una ventana de rate limit; introducir Strategy, Adapter u otro patrón añadiría abstracción sin una familia de comportamientos intercambiables.

## Tarea 1: plegar ancho completo y cerrar el bypass por cuenta

Archivos a modificar:

- `app/Support/Seguridad/HuellaDeCuenta.php`
- `tests/Feature/HuellaDeCuentaTest.php`
- `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`

Qué cambiar:

- Mantener las firmas públicas `paraRegistro(string $correo): string`, `paraLimitador(string $correo): string` y `clave(): string`.
- Reemplazar únicamente el cuerpo de `normalizar()` por este flujo, en este orden:

```php
$normalizado = $correo;

if (class_exists('Normalizer')) {
    $compatibilidad = \Normalizer::normalize($normalizado, \Normalizer::FORM_KC);

    if (is_string($compatibilidad)) {
        $normalizado = $compatibilidad;
    }

    $canonico = \Normalizer::normalize($normalizado, \Normalizer::FORM_D);

    if (is_string($canonico)) {
        $normalizado = $canonico;
    }
} else {
    $normalizado = preg_replace_callback(
        '/[\x{FF01}-\x{FF5E}\x{3000}]/u',
        static fn (array $coincidencia): string => $coincidencia[0] === "\u{3000}"
            ? ' '
            : chr(mb_ord($coincidencia[0]) - 0xFEE0),
        $normalizado,
    ) ?? $normalizado;
}

$normalizado = preg_replace('/[\p{Mn}\p{Cf}]+/u', '', $normalizado) ?? $normalizado;
$normalizado = preg_replace('/\p{Z}+/u', ' ', $normalizado) ?? $normalizado;
$normalizado = mb_strtolower(trim($normalizado));
```

- Conservar el rechazo de correo vacío y la lectura no estática de `APP_KEY`.
- No normalizar el `@` ni el punto por separado en el test de la base: usar solo letras de ancho completo y separadores ASCII.
- No comparar en el test las llaves `acceso-panel:*`; comparar respuestas, avisos enviados y cupo observable del flujo de recuperación.

Test unitario completo a añadir en `tests/Feature/HuellaDeCuentaTest.php`:

```php
it('pliega letras de ancho completo a la misma huella', function (string $variante) {
    expect(HuellaDeCuenta::paraRegistro($variante))
        ->toBe(HuellaDeCuenta::paraRegistro('miguel@ejemplo.invalid'))
        ->and(HuellaDeCuenta::paraLimitador($variante))
        ->toBe(HuellaDeCuenta::paraLimitador('miguel@ejemplo.invalid'));
})->with([
    'local completo' => ['ｍｉｇｕｅｌ@ejemplo.invalid'],
    'dominio completo' => ['miguel@ｅｊｅｍｐｌｅ.invalid'],
    'local y dominio completos' => ['ｍｉｇｕｅｌ@ｅｊｅｍｐｌｅ.invalid'],
]);
```

Test de integración completo a añadir en `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`:

```php
it('las letras de ancho completo consumen el mismo cupo y dejan la misma secuencia observable', function () {
    $rol = (string) config('filament-shield.super_admin.name', 'super_admin');

    $cuentaNormal = User::factory()->create(['email' => 'normal@ejemplo.invalid']);
    $cuentaNormal->assignRole($rol);

    $cuentaAncho = User::factory()->create(['email' => 'miguel@ejemplo.invalid']);
    $cuentaAncho->assignRole($rol);

    $variante = 'ｍｉｇｕｅｌ@ejemplo.invalid';

    expect(User::query()->where('email', $variante)->exists())->toBeTrue();

    $respuestasNormales = [];
    $respuestasAncho = [];

    foreach (range(1, 4) as $i) {
        $respuestasNormales[] = solicitarRecuperacionDesde(
            "10.0.24.{$i}",
            'normal@ejemplo.invalid',
        );

        $respuestasAncho[] = solicitarRecuperacionDesde(
            "10.0.25.{$i}",
            $variante,
        );
    }

    expect($respuestasAncho)
        ->toBe($respuestasNormales)
        ->and($respuestasAncho)
        ->toBe(array_fill(0, 4, respuestaAceptada()));

    Notification::assertSentToTimes(
        $cuentaNormal,
        RestablecerContrasenaNotification::class,
        SolicitarRecuperacion::SOLICITUDES_POR_HORA,
    );

    Notification::assertSentToTimes(
        $cuentaAncho,
        RestablecerContrasenaNotification::class,
        SolicitarRecuperacion::SOLICITUDES_POR_HORA,
    );
});
```

Verificación exacta:

```bash
docker exec <app-de-esta-rama> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php --filter="ancho completo"'
```

Salida esperada: código `0`, todos los casos de ancho completo pasan y ninguna llave `acceso-panel:*` aparece en la prueba.

Criterios de aceptación:

- `FORM_KC` aparece antes de `FORM_D`.
- Se eliminan `Mn` y `Cf`.
- Existe la ruta fallback `FF01–FF5E` y `3000` protegida por `class_exists('Normalizer')`.
- La variante con letras de ancho completo resuelve la cuenta real.
- Cuatro solicitudes producen exactamente tres notificaciones en ambos casos.
- La cuarta respuesta observable es idéntica a las anteriores.
- No se usa `str_replace()` con cuarto argumento ni se comparan llaves crudas del login.

## Tarea 2: fijar la prueba de devolución sin borrar la ventana

Archivos a modificar:

- `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`
- `reporte.md`

Qué cambiar:

- No borrar ni renombrar `devolverCupo()`.
- No cambiar `RateLimiter::clear()` de la rama negativa: en el código actual queda correctamente reservado para la ventana vencida.
- Completar el test existente para guardar la llave antes de solicitar y comprobar que, tras devolver un cupo normal, el contador es cero pero `:timer` sigue existiendo.

Reemplazo completo del test existente:

```php
it('si el correo no se puede encolar, responde igual, no gasta cupo y conserva la ventana', function () {
    Log::spy();

    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');

    $this->instance(Dispatcher::class, new class implements Dispatcher
    {
        public function send($notifiables, $notification): void
        {
            throw new RuntimeException('cola caída: ana@ejemplo.invalid no recibió nada');
        }

        public function sendNow($notifiables, $notification, ?array $channels = null): void
        {
            throw new RuntimeException('cola caída');
        }
    });

    $respuesta = solicitarRecuperacionDesde('10.0.11.1', 'ana@ejemplo.invalid');

    expect($respuesta)
        ->toBe(respuestaAceptada())
        ->and(RateLimiter::attempts($llave))
        ->toBe(0)
        ->and(Cache::has($llave.':timer'))
        ->toBeTrue();

    Log::shouldHaveReceived('error')->once()->withArgs(function (string $mensaje, array $contexto): bool {
        $todo = mb_strtolower($mensaje.' '.json_encode($contexto));

        return ($contexto['cuenta_hash'] ?? null) === HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')
            && ! str_contains($todo, 'ana@')
            && ! str_contains($todo, 'ejemplo')
            && ! str_contains($todo, 'cola caída');
    });
});
```

Verificación exacta:

```bash
docker exec <app-de-esta-rama> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest tests/Feature/TopeDeRecuperacionPorCuentaTest.php --filter="conserva la ventana|ventana ya venció"'
```

Salida esperada: código `0`; el caso normal deja `attempts=0` y `Cache::has("<llave>:timer")=true`, mientras el caso de ventana vencida conserva ambos valores ausentes.

Criterios de aceptación:

- La devolución normal no borra `:timer`.
- La rama vencida sigue eliminando llave y temporizador.
- El método `devolverCupo()` sigue presente.
- No se añade ninguna aserción que exija que desaparezca `devolver`.

## Tarea 3: evitar el 500 de login cuando falta `APP_KEY`

Archivos a modificar:

- `app/Filament/Pages/Auth/Ingresar.php`
- `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`

Qué cambiar:

- Añadir `use RuntimeException;`.
- Cambiar exclusivamente:

```php
} catch (InvalidArgumentException) {
```

por:

```php
} catch (InvalidArgumentException|RuntimeException) {
```

- El contrato de `cuentaDelLimitador()` será el mismo que para entradas no utilizables: `['llave' => $prefijo.'sin-correo', 'correo' => null]`.
- No envolver `authenticate()` entero ni ocultar excepciones de autenticación ajenas a la construcción de la llave.

Reemplazo completo del test actual que espera la excepción:

```php
it('sin APP_KEY y con un correo de texto devuelve la marca fija sin provocar 500', function () {
    config(['app.key' => '']);

    expect(Ingresar::llaveDeCuenta('ana@ejemplo.invalid'))
        ->toBe('acceso-panel:cuenta:sin-correo');
});
```

Verificación exacta:

```bash
docker exec <app-de-esta-rama> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php --filter="sin APP_KEY"'
```

Salida esperada: código `0`, sin `RuntimeException` y con la llave fija `acceso-panel:cuenta:sin-correo`.

Criterios de aceptación:

- `HuellaDeCuenta::clave()` sigue fallando cerrado cuando se invoca directamente.
- Solo la puerta que necesita una llave de limitación convierte ese fallo en `sin-correo`.
- `authenticate()` puede ejecutar su primera línea sin un 500 causado por `APP_KEY`.
- La recuperación conserva su respuesta neutra.

## Tarea 4: reemplazar la evidencia de verificación y cerrar hallazgos no aplicables

Archivos a modificar:

- `reporte.md`

No modificar:

- `docker-compose.yml`
- `docker-compose.prod.yml`
- `phpunit.xml`
- `.env*`
- `.gitignore`
- `.dockerignore`
- credenciales o archivos ACL versionados/no versionados.

Procedimiento exacto:

1. Buscar primero una app que monte este worktree:

```bash
docker ps --format '{{.Names}}\t{{.Mounts}}'
docker inspect <candidato> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'
```

Solo se acepta un contenedor cuyo montaje incluya exactamente:

```text
/home/cesar/Dev/muni/scaffold-laravel-filament-pwa
```

2. Si no existe, levantar un stack temporal fuera del repo. El compose copiado solo puede cambiar `container_name`; el proyecto se aísla con `-p`:

```bash
set -eu
repo="$PWD"
tmp="$(mktemp -d /tmp/scaffold-correo-verificacion.XXXXXX)"
project="scaffold-correo-verificacion-$(date +%s)-$$"
trap 'docker compose -p "$project" -f "$tmp/docker-compose.yml" --project-directory "$repo" down >/dev/null 2>&1 || true; rm -rf "$tmp"' EXIT

cp "$repo/docker-compose.yml" "$tmp/docker-compose.yml"
sed -i -E 's#container_name: scaffold-laravel-filament-pwa-app-#container_name: scaffold-correo-verificacion-#g' "$tmp/docker-compose.yml"

umask 077
export REDIS_PASSWORD="$(openssl rand -hex 32)"
export DB_ROOT_PASSWORD="$(openssl rand -hex 32)"
export REDIS_ACL_FILE="$tmp/redis_acl"

printf '%s\n' \
  'user default off' \
  "user app on >${REDIS_PASSWORD} ~* &* +@read +@write +@keyspace +@list +@hash +@set +@sortedset +@string +@stream +@pubsub +@scripting +@transaction +@connection -@admin -@dangerous -acl -config -debug -module" \
  "user healthcheck on >${REDIS_PASSWORD} +ping" \
  > "$REDIS_ACL_FILE"

docker compose -p "$project" -f "$tmp/docker-compose.yml" --project-directory "$repo" up -d --wait app
```

No registrar valores expandidos de variables ni contenido del ACL. Al finalizar debe ejecutarse el `down` del `trap`.

3. Ejecutar migración, Pest y PHPStan con el esquema fijado por `phpunit.xml:28`:

```bash
docker exec <app-de-esta-rama> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'
docker exec <app-de-esta-rama> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'
docker exec <app-de-esta-rama> sh -lc './vendor/bin/phpstan analyse --memory-limit=2G'
```

Salida esperada:

- Migración: código `0`.
- Tests tocados por esta tarea: código `0`.
- PHPStan: código `0` y `[OK] No errors`.
- Si Pest falla en otros archivos, registrar la salida literal y demostrar que cada archivo fallido no aparece en:

```bash
git diff --name-only origin/develop...HEAD
```

No corregir ni ocultar fallos preexistentes.

4. Registrar cada comando con:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh <slug> <N|final> '<comando>'
```

Si el script devuelve bloqueo de permisos, registrar literalmente el error y el comando equivalente ejecutado; no imprimir secretos.

5. Actualizar `reporte.md` con:

- rama y estado inicial;
- inspección del montaje real;
- comandos reales de migración, Pest y PHPStan;
- códigos de salida y salida literal;
- clasificación de fallos preexistentes mediante `git diff --name-only origin/develop...HEAD`;
- evidencia de que no se tocó compose ni `phpunit.xml`;
- hallazgo 2: ya corregido en código; se añadió la aserción del temporizador;
- hallazgos 4 y 5: no aplican porque los archivos de test no existen;
- hallazgo 6: pool Octane documentado con `--workers=auto`, `OCTANE_WORKERS:-2` y límites de CPU;
- hallazgo 7: no se usa `str_replace()` con cuarto argumento y el test de ancho completo compara respuestas/notificaciones, no llaves `acceso-panel:*`.

Verificación exacta final:

```bash
git diff --check
git status --porcelain=v1 --untracked-files=all | grep -v '^?? \.superpowers/'
```

Salida esperada: `git diff --check` sin salida; la comprobación de estado sin líneas. El código `1` de `grep` cuando no encuentra líneas es esperado.

Criterios de aceptación:

- `reporte.md` deja de mencionar el contenedor y esquema ajenos.
- La suite se ejecuta dentro de un contenedor que monta este worktree.
- El árbol queda limpio ignorando únicamente `.superpowers/`.
- Se crea un commit Conventional Commit por cambio real; no se hace push, PR ni merge.
- El diff total permanece por debajo de 20 KB.

## Fuera de alcance

- Cambiar comportamiento no relacionado con huellas, recuperación, login o devolución del cupo.
- Modificar `docker-compose.yml`, `docker-compose.prod.yml`, `phpunit.xml`, plantillas de entorno o credenciales.
- Crear `AuditoriaFueraDeImagenTest.php` o mover el test del escáner Strix.
- Cambiar el pool de Octane o eliminar el `Timebox`.
- Publicar, abrir PR, hacer merge o limpiar worktrees ajenos.
- Leer, imprimir, copiar o resumir secretos, tokens, claves, certificados, `.env` o archivos SOPS descifrados.

PLAN_LISTO
## Diagnóstico

- La rama está limpia en `bugfix/claude-correo-en-log-2026-10-29`; `sesion` no está instalado. No se editaron archivos.
- `HuellaDeCuenta::normalizar()` solo aplica `trim`, espacios Unicode y `mb_strtolower`; no usa `Normalizer::FORM_KC/FORM_D`, ni elimina `Mn`/`Cf` (`app/Support/Seguridad/HuellaDeCuenta.php:64-74`). `class_exists('Normalizer')` devuelve `true`.
- `users.email` usa el esquema UTF-8 con `utf8mb4_unicode_ci` (`docker/mariadb-init/01-bd-de-pruebas.sql:12-13`; columna `email` en `database/migrations/0001_01_01_000000_create_users_table.php:14-18`). Las letras de ancho completo pueden resolver la misma cuenta.
- `Ingresar::authenticate()` calcula la llave antes de cualquier `try` (`app/Filament/Pages/Auth/Ingresar.php:79-84`). `cuentaDelLimitador()` solo captura `InvalidArgumentException` (`app/Filament/Pages/Auth/Ingresar.php:275-295`), por lo que una `APP_KEY` ausente produce `RuntimeException`.
- La devolución ya está corregida: `RateLimiter::clear()` solo se ejecuta cuando el `decrement()` queda negativo, es decir, en la rama de ventana vencida (`app/Filament/Pages/Auth/SolicitarRecuperacion.php:239-247`). Para una devolución normal el temporizador se conserva; falta que el test lo compruebe (`tests/Feature/TopeDeRecuperacionPorCuentaTest.php:266-295`).
- No existen `tests/Unit/AuditoriaFueraDeImagenTest.php` ni `tests/Unit/PinDelEscanerStrixGuardTest.php`; esos hallazgos no aplican a este repo.
- El pool de Octane sí está dimensionado: desarrollo usa `--workers=auto` y `cpus: 2` (`docker-entrypoint.sh:133-140`, `docker-compose.yml:3-6`); producción usa `OCTANE_WORKERS:-2` (`docker/docker-entrypoint.prod.sh:83-89`).
- `reporte.md` está versionado y contiene una verificación incorrecta para esta rama: usa otro checkout, otro contenedor y otro esquema (`reporte.md:12-40`). Debe sustituirse por evidencia del worktree actual. No debe añadirse a `.gitignore`, porque la aceptación exige conservarlo.

## Patrones de diseño (Refactoring Guru)

**No**. Es una corrección localizada de normalización, manejo de excepciones y preservación de una ventana de rate limit; introducir Strategy, Adapter u otro patrón añadiría abstracción sin una familia de comportamientos intercambiables.

## Tarea 1: plegar ancho completo y cerrar el bypass por cuenta

Archivos a modificar:

- `app/Support/Seguridad/HuellaDeCuenta.php`
- `tests/Feature/HuellaDeCuentaTest.php`
- `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`

Qué cambiar:

- Mantener las firmas públicas `paraRegistro(string $correo): string`, `paraLimitador(string $correo): string` y `clave(): string`.
- Reemplazar únicamente el cuerpo de `normalizar()` por este flujo, en este orden:

```php
$normalizado = $correo;

if (class_exists('Normalizer')) {
    $compatibilidad = \Normalizer::normalize($normalizado, \Normalizer::FORM_KC);

    if (is_string($compatibilidad)) {
        $normalizado = $compatibilidad;
    }

    $canonico = \Normalizer::normalize($normalizado, \Normalizer::FORM_D);

    if (is_string($canonico)) {
        $normalizado = $canonico;
    }
} else {
    $normalizado = preg_replace_callback(
        '/[\x{FF01}-\x{FF5E}\x{3000}]/u',
        static fn (array $coincidencia): string => $coincidencia[0] === "\u{3000}"
            ? ' '
            : chr(mb_ord($coincidencia[0]) - 0xFEE0),
        $normalizado,
    ) ?? $normalizado;
}

$normalizado = preg_replace('/[\p{Mn}\p{Cf}]+/u', '', $normalizado) ?? $normalizado;
$normalizado = preg_replace('/\p{Z}+/u', ' ', $normalizado) ?? $normalizado;
$normalizado = mb_strtolower(trim($normalizado));
```

- Conservar el rechazo de correo vacío y la lectura no estática de `APP_KEY`.
- No normalizar el `@` ni el punto por separado en el test de la base: usar solo letras de ancho completo y separadores ASCII.
- No comparar en el test las llaves `acceso-panel:*`; comparar respuestas, avisos enviados y cupo observable del flujo de recuperación.

Test unitario completo a añadir en `tests/Feature/HuellaDeCuentaTest.php`:

```php
it('pliega letras de ancho completo a la misma huella', function (string $variante) {
    expect(HuellaDeCuenta::paraRegistro($variante))
        ->toBe(HuellaDeCuenta::paraRegistro('miguel@ejemplo.invalid'))
        ->and(HuellaDeCuenta::paraLimitador($variante))
        ->toBe(HuellaDeCuenta::paraLimitador('miguel@ejemplo.invalid'));
})->with([
    'local completo' => ['ｍｉｇｕｅｌ@ejemplo.invalid'],
    'dominio completo' => ['miguel@ｅｊｅｍｐｌｅ.invalid'],
    'local y dominio completos' => ['ｍｉｇｕｅｌ@ｅｊｅｍｐｌｅ.invalid'],
]);
```

Test de integración completo a añadir en `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`:

```php
it('las letras de ancho completo consumen el mismo cupo y dejan la misma secuencia observable', function () {
    $rol = (string) config('filament-shield.super_admin.name', 'super_admin');

    $cuentaNormal = User::factory()->create(['email' => 'normal@ejemplo.invalid']);
    $cuentaNormal->assignRole($rol);

    $cuentaAncho = User::factory()->create(['email' => 'miguel@ejemplo.invalid']);
    $cuentaAncho->assignRole($rol);

    $variante = 'ｍｉｇｕｅｌ@ejemplo.invalid';

    expect(User::query()->where('email', $variante)->exists())->toBeTrue();

    $respuestasNormales = [];
    $respuestasAncho = [];

    foreach (range(1, 4) as $i) {
        $respuestasNormales[] = solicitarRecuperacionDesde(
            "10.0.24.{$i}",
            'normal@ejemplo.invalid',
        );

        $respuestasAncho[] = solicitarRecuperacionDesde(
            "10.0.25.{$i}",
            $variante,
        );
    }

    expect($respuestasAncho)
        ->toBe($respuestasNormales)
        ->and($respuestasAncho)
        ->toBe(array_fill(0, 4, respuestaAceptada()));

    Notification::assertSentToTimes(
        $cuentaNormal,
        RestablecerContrasenaNotification::class,
        SolicitarRecuperacion::SOLICITUDES_POR_HORA,
    );

    Notification::assertSentToTimes(
        $cuentaAncho,
        RestablecerContrasenaNotification::class,
        SolicitarRecuperacion::SOLICITUDES_POR_HORA,
    );
});
```

Verificación exacta:

```bash
docker exec <app-de-esta-rama> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php --filter="ancho completo"'
```

Salida esperada: código `0`, todos los casos de ancho completo pasan y ninguna llave `acceso-panel:*` aparece en la prueba.

Criterios de aceptación:

- `FORM_KC` aparece antes de `FORM_D`.
- Se eliminan `Mn` y `Cf`.
- Existe la ruta fallback `FF01–FF5E` y `3000` protegida por `class_exists('Normalizer')`.
- La variante con letras de ancho completo resuelve la cuenta real.
- Cuatro solicitudes producen exactamente tres notificaciones en ambos casos.
- La cuarta respuesta observable es idéntica a las anteriores.
- No se usa `str_replace()` con cuarto argumento ni se comparan llaves crudas del login.

## Tarea 2: fijar la prueba de devolución sin borrar la ventana

Archivos a modificar:

- `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`
- `reporte.md`

Qué cambiar:

- No borrar ni renombrar `devolverCupo()`.
- No cambiar `RateLimiter::clear()` de la rama negativa: en el código actual queda correctamente reservado para la ventana vencida.
- Completar el test existente para guardar la llave antes de solicitar y comprobar que, tras devolver un cupo normal, el contador es cero pero `:timer` sigue existiendo.

Reemplazo completo del test existente:

```php
it('si el correo no se puede encolar, responde igual, no gasta cupo y conserva la ventana', function () {
    Log::spy();

    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');

    $this->instance(Dispatcher::class, new class implements Dispatcher
    {
        public function send($notifiables, $notification): void
        {
            throw new RuntimeException('cola caída: ana@ejemplo.invalid no recibió nada');
        }

        public function sendNow($notifiables, $notification, ?array $channels = null): void
        {
            throw new RuntimeException('cola caída');
        }
    });

    $respuesta = solicitarRecuperacionDesde('10.0.11.1', 'ana@ejemplo.invalid');

    expect($respuesta)
        ->toBe(respuestaAceptada())
        ->and(RateLimiter::attempts($llave))
        ->toBe(0)
        ->and(Cache::has($llave.':timer'))
        ->toBeTrue();

    Log::shouldHaveReceived('error')->once()->withArgs(function (string $mensaje, array $contexto): bool {
        $todo = mb_strtolower($mensaje.' '.json_encode($contexto));

        return ($contexto['cuenta_hash'] ?? null) === HuellaDeCuenta::paraRegistro('ana@ejemplo.invalid')
            && ! str_contains($todo, 'ana@')
            && ! str_contains($todo, 'ejemplo')
            && ! str_contains($todo, 'cola caída');
    });
});
```

Verificación exacta:

```bash
docker exec <app-de-esta-rama> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest tests/Feature/TopeDeRecuperacionPorCuentaTest.php --filter="conserva la ventana|ventana ya venció"'
```

Salida esperada: código `0`; el caso normal deja `attempts=0` y `Cache::has("<llave>:timer")=true`, mientras el caso de ventana vencida conserva ambos valores ausentes.

Criterios de aceptación:

- La devolución normal no borra `:timer`.
- La rama vencida sigue eliminando llave y temporizador.
- El método `devolverCupo()` sigue presente.
- No se añade ninguna aserción que exija que desaparezca `devolver`.

## Tarea 3: evitar el 500 de login cuando falta `APP_KEY`

Archivos a modificar:

- `app/Filament/Pages/Auth/Ingresar.php`
- `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`

Qué cambiar:

- Añadir `use RuntimeException;`.
- Cambiar exclusivamente:

```php
} catch (InvalidArgumentException) {
```

por:

```php
} catch (InvalidArgumentException|RuntimeException) {
```

- El contrato de `cuentaDelLimitador()` será el mismo que para entradas no utilizables: `['llave' => $prefijo.'sin-correo', 'correo' => null]`.
- No envolver `authenticate()` entero ni ocultar excepciones de autenticación ajenas a la construcción de la llave.

Reemplazo completo del test actual que espera la excepción:

```php
it('sin APP_KEY y con un correo de texto devuelve la marca fija sin provocar 500', function () {
    config(['app.key' => '']);

    expect(Ingresar::llaveDeCuenta('ana@ejemplo.invalid'))
        ->toBe('acceso-panel:cuenta:sin-correo');
});
```

Verificación exacta:

```bash
docker exec <app-de-esta-rama> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php --filter="sin APP_KEY"'
```

Salida esperada: código `0`, sin `RuntimeException` y con la llave fija `acceso-panel:cuenta:sin-correo`.

Criterios de aceptación:

- `HuellaDeCuenta::clave()` sigue fallando cerrado cuando se invoca directamente.
- Solo la puerta que necesita una llave de limitación convierte ese fallo en `sin-correo`.
- `authenticate()` puede ejecutar su primera línea sin un 500 causado por `APP_KEY`.
- La recuperación conserva su respuesta neutra.

## Tarea 4: reemplazar la evidencia de verificación y cerrar hallazgos no aplicables

Archivos a modificar:

- `reporte.md`

No modificar:

- `docker-compose.yml`
- `docker-compose.prod.yml`
- `phpunit.xml`
- `.env*`
- `.gitignore`
- `.dockerignore`
- credenciales o archivos ACL versionados/no versionados.

Procedimiento exacto:

1. Buscar primero una app que monte este worktree:

```bash
docker ps --format '{{.Names}}\t{{.Mounts}}'
docker inspect <candidato> --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'
```

Solo se acepta un contenedor cuyo montaje incluya exactamente:

```text
/home/cesar/Dev/muni/scaffold-laravel-filament-pwa
```

2. Si no existe, levantar un stack temporal fuera del repo. El compose copiado solo puede cambiar `container_name`; el proyecto se aísla con `-p`:

```bash
set -eu
repo="$PWD"
tmp="$(mktemp -d /tmp/scaffold-correo-verificacion.XXXXXX)"
project="scaffold-correo-verificacion-$(date +%s)-$$"
trap 'docker compose -p "$project" -f "$tmp/docker-compose.yml" --project-directory "$repo" down >/dev/null 2>&1 || true; rm -rf "$tmp"' EXIT

cp "$repo/docker-compose.yml" "$tmp/docker-compose.yml"
sed -i -E 's#container_name: scaffold-laravel-filament-pwa-app-#container_name: scaffold-correo-verificacion-#g' "$tmp/docker-compose.yml"

umask 077
export REDIS_PASSWORD="$(openssl rand -hex 32)"
export DB_ROOT_PASSWORD="$(openssl rand -hex 32)"
export REDIS_ACL_FILE="$tmp/redis_acl"

printf '%s\n' \
  'user default off' \
  "user app on >${REDIS_PASSWORD} ~* &* +@read +@write +@keyspace +@list +@hash +@set +@sortedset +@string +@stream +@pubsub +@scripting +@transaction +@connection -@admin -@dangerous -acl -config -debug -module" \
  "user healthcheck on >${REDIS_PASSWORD} +ping" \
  > "$REDIS_ACL_FILE"

docker compose -p "$project" -f "$tmp/docker-compose.yml" --project-directory "$repo" up -d --wait app
```

No registrar valores expandidos de variables ni contenido del ACL. Al finalizar debe ejecutarse el `down` del `trap`.

3. Ejecutar migración, Pest y PHPStan con el esquema fijado por `phpunit.xml:28`:

```bash
docker exec <app-de-esta-rama> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php artisan migrate:fresh --seed --force'
docker exec <app-de-esta-rama> sh -lc 'export DB_DATABASE=sistema_test BROADCAST_CONNECTION=null QUEUE_CONNECTION=sync; php -d memory_limit=1G ./vendor/bin/pest'
docker exec <app-de-esta-rama> sh -lc './vendor/bin/phpstan analyse --memory-limit=2G'
```

Salida esperada:

- Migración: código `0`.
- Tests tocados por esta tarea: código `0`.
- PHPStan: código `0` y `[OK] No errors`.
- Si Pest falla en otros archivos, registrar la salida literal y demostrar que cada archivo fallido no aparece en:

```bash
git diff --name-only origin/develop...HEAD
```

No corregir ni ocultar fallos preexistentes.

4. Registrar cada comando con:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh <slug> <N|final> '<comando>'
```

Si el script devuelve bloqueo de permisos, registrar literalmente el error y el comando equivalente ejecutado; no imprimir secretos.

5. Actualizar `reporte.md` con:

- rama y estado inicial;
- inspección del montaje real;
- comandos reales de migración, Pest y PHPStan;
- códigos de salida y salida literal;
- clasificación de fallos preexistentes mediante `git diff --name-only origin/develop...HEAD`;
- evidencia de que no se tocó compose ni `phpunit.xml`;
- hallazgo 2: ya corregido en código; se añadió la aserción del temporizador;
- hallazgos 4 y 5: no aplican porque los archivos de test no existen;
- hallazgo 6: pool Octane documentado con `--workers=auto`, `OCTANE_WORKERS:-2` y límites de CPU;
- hallazgo 7: no se usa `str_replace()` con cuarto argumento y el test de ancho completo compara respuestas/notificaciones, no llaves `acceso-panel:*`.

Verificación exacta final:

```bash
git diff --check
git status --porcelain=v1 --untracked-files=all | grep -v '^?? \.superpowers/'
```

Salida esperada: `git diff --check` sin salida; la comprobación de estado sin líneas. El código `1` de `grep` cuando no encuentra líneas es esperado.

Criterios de aceptación:

- `reporte.md` deja de mencionar el contenedor y esquema ajenos.
- La suite se ejecuta dentro de un contenedor que monta este worktree.
- El árbol queda limpio ignorando únicamente `.superpowers/`.
- Se crea un commit Conventional Commit por cambio real; no se hace push, PR ni merge.
- El diff total permanece por debajo de 20 KB.

## Fuera de alcance

- Cambiar comportamiento no relacionado con huellas, recuperación, login o devolución del cupo.
- Modificar `docker-compose.yml`, `docker-compose.prod.yml`, `phpunit.xml`, plantillas de entorno o credenciales.
- Crear `AuditoriaFueraDeImagenTest.php` o mover el test del escáner Strix.
- Cambiar el pool de Octane o eliminar el `Timebox`.
- Publicar, abrir PR, hacer merge o limpiar worktrees ajenos.
- Leer, imprimir, copiar o resumir secretos, tokens, claves, certificados, `.env` o archivos SOPS descifrados.

PLAN_LISTO
