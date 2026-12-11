# Plan: correcciones de la revisión bloqueante copilot-review (ronda 1)

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones`. Reglas: TDD, commit por
tarea `git commit --only -- <rutas>`, español Conventional Commits, sin Co-Authored-By, sin push; Pint y PHPStan
limpios; verificación con `2>&1 | tee -a .superpowers/minimax/copilot-r1/verificacion.txt`; suite con `make test`.
Solo se cambian los tests de aceptación existentes en lo que este plan indica.

## Tarea 1 — El RUT no va en la URL (privacidad, Ley 21.719)

Hoy `POST /api/v1/inscripciones/{feriaId}/{rutId}/notificar-asignacion` deja el RUT en los logs de Caddy y Cloudflare.
Nueva ruta: `POST /api/v1/inscripciones/{feriaId}/notificar-asignacion` (mismo nombre de ruta
`ferias.inscripciones.notificar-asignacion`) con cuerpo JSON `{ "rutId": "123456785" }`, validado con
`^[0-9]{7,8}[0-9K]$` (422 `{codigo:"validacion"}` si no cumple). Todo lo demás igual (401/403/404/409/200,
`yaNotificado`, `?forzar=1`, límite por uid, logs con hmac del rutId).
Cambios de tests (EXACTOS):
- `tests/Feature/Ferias/InscripcionesApiTest.php`, test `notificar asignación: solo devs/admin activo con ID token válido`:
  `$url = '/api/v1/inscripciones/f1/notificar-asignacion';` y cada `postJson($url)` pasa a `postJson($url, ['rutId' => '123456785'])`;
  la línea del 404 pasa a `test()->withToken('tok-a')->postJson($url, ['rutId' => '999999999'])->assertNotFound();`.
- `tests/Feature/Ferias/RutasEstrictasTest.php`: en `ids con caracteres raros…` la tercera línea pasa a
  `test()->withToken('x')->postJson('/api/v1/inscripciones/f1/notificar-asignacion', ['rutId' => '../x'])->assertStatus(401);`
  (sin token válido corta en 401 antes de leer; la validación del rutId se prueba abajo) y en
  `usuario con activo no booleano…` `$url = '/api/v1/inscripciones/f1/notificar-asignacion'` y los `postJson($url)`
  con `['rutId' => '123456785']`.
- Test nuevo `tests/Feature/Ferias/NotificarSinRutEnUrlTest.php` (EXACTO):
```php
<?php
// tests/Feature/Ferias/NotificarSinRutEnUrlTest.php — no modificar sin el arquitecto.
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorIdToken;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Route;
use Tests\Fakes\IdTokenFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

it('ninguna ruta api/v1 lleva el RUT en la URL', function () {
    collect(Route::getRoutes())->filter(fn ($r) => str_starts_with($r->uri(), 'api/v1/'))
        ->each(fn ($r) => expect($r->uri())->not->toContain('rut'));
});

it('notificar valida el rutId del cuerpo', function () {
    Notification::fake();
    $repo = new RepositorioFeriasEnMemoria;
    $repo->usuarios = ['uA' => ['rol' => 'admin', 'activo' => true]];
    app()->instance(RepositorioFerias::class, $repo);
    app()->instance(VerificadorIdToken::class, new IdTokenFalso(['tok-a' => 'uA']));
    $url = '/api/v1/inscripciones/f1/notificar-asignacion';
    test()->withToken('tok-a')->postJson($url, [])->assertStatus(422)->assertJsonPath('codigo', 'validacion');
    test()->withToken('tok-a')->postJson($url, ['rutId' => '../x'])->assertStatus(422);
    test()->withToken('tok-a')->postJson($url, ['rutId' => '12.345.678-5'])->assertStatus(422);
});
```

## Tarea 2 — `RuntimeException` del doble de pruebas

`tests/Fakes/RepositorioFeriasEnMemoria.php`: `use RuntimeException;` (o `\RuntimeException`) en las dos instancias.
Verificar que `FallosSinFugaTest` sigue verde lanzando ahora la excepción correcta.

## Tarea 3 — Test de verificadores JWT robusto

`tests/Unit/Ferias/VerificadoresJwtTest.php` (~l.39-53): comprobar el retorno de `openssl_pkey_new`,
`openssl_pkey_export` y `openssl_pkey_get_details` y lanzar `RuntimeException` si alguno falla, antes de usar offsets.
Sin cambiar qué casos prueba.

## Tarea 4 — Tests bats de los scripts de despliegue

`tests/bats/desplegar-isla.bats` y `tests/bats/isla-ferias-api.bats` (bats 1.x disponible en `/usr/bin/bats`).
Sin red, sin root, sin tocar el sistema: probar SOLO lo que se puede aislar.
- `desplegar-isla.sh`: `--help` sale 0 con "Uso:"; opción desconocida sale ≠0; `--host` sin valor sale ≠0;
  `--host 'a;rm -rf /'` y `--host 'a b'` salen ≠0 con "caracteres que no son de un nombre de host"; con un árbol con
  cambios sin commitear (repo git temporal en `$BATS_TEST_TMPDIR`, `rsync` y `ssh` sustituidos por funciones/stubs en
  `PATH` que fallan si se llaman) sale ≠0 con "cambios sin commitear" **sin** haber llamado a rsync ni ssh.
- `isla-ferias-api.sh`: `--help` sale 0; opción desconocida ≠0; ejecutado sin root sale ≠0 con "Corre esto como root";
  y, extrayendo las funciones `publicar`, `fijar` y `quitar_vacia` (sourcing con un guard: agregar al script
  `[[ "${BASH_SOURCE[0]}" != "$0" ]] && return 0` justo después de definirlas y ANTES de la verificación de root y
  los pasos), probar: `fijar` reemplaza y agrega sin duplicar; `fijar` no deja el valor en `ps` (usa ENVIRON);
  `quitar_vacia` borra `CLAVE=` vacía y deja `CLAVE=x`; `publicar` se niega a escribir sobre un symlink.
- `Makefile`: target `test-bats` que corre `bats tests/bats`. Agregarlo al CI (`ci.yml`) como paso propio.
- Corregir de paso en `isla-ferias-api.sh` la búsqueda de la plantilla: `"$(dirname "$0")/../.env.example"` (hoy
  `../../`).

## Verificación
`make test` verde, `bats tests/bats` verde, PHPStan 0 errores, `bash -n deploy/*.sh`.

## Fuera de alcance
Lógica de negocio, despliegue, otros repos (el clon se ajusta en un plan aparte).

PLAN_LISTO
