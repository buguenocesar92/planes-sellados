# Plan: los tokens de la Headless API solo admiten habilidades de una lista cerrada (B1, segunda ronda; r2 sin Docker)

- Repo `portafolio-backend`, rama `fix/auditoria-tokens-api`. Base: 66ce637 (B1 aprobado en su segunda ronda,
  `auditoria-tokens-api-r2`). Mismo contrato que `hefesto-scaffold` (rama `fix/tokens-headless-permiso-propio`):
  lista cerrada `read:ssg` y `write:cms`, sin `*`, validada en `HeadlessApiToken::issue`.
- **Por qué r2.** La ronda `tokens-habilidades-cerradas` quedó con un bloque de verificación cortado por el fin de una
  sesión, y su `verificacion.txt` no se puede arreglar (solo se anexa). Se conserva como evidencia y esta ronda repite
  el trabajo con otro slug. El working tree trae el código de la Tarea 1 de esa ronda, sin commit: modelo, pantalla,
  consola y el archivo de prueba. Según `bloqueo-1.md`, 11 de las 12 pruebas pasaban con ese código. **Revísalo contra
  este plan, corrígelo donde no cumpla y commitéalo.** No lo descartes.
- **Regla de César (2-dic, 02:30): en esta máquina no hay Docker ni cargas pesadas.** Las pruebas necesitan Postgres
  (las migraciones no corren en sqlite) y no corren aquí: las corre el CI del PR en GitHub, que levanta
  `services: postgres`. En local solo se comprueba la sintaxis y el estilo de los archivos tocados. No hay `--rojo`
  local: el rojo y el verde los muestra el CI. `correr.sh` queda prohibido.
- Ruta de `verificar.sh`: `~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`.

## Diagnóstico

- `app/Models/HeadlessApiToken.php:70-94`: `issue()` guarda cualquier arreglo de habilidades tal como llega
  (`:85`, `array_values(array_unique($abilities))`). No hay lista: `['*']` o `['admin:all']` se persisten.
- `app/Models/HeadlessApiToken.php:140-146`: `allowsAbility()` concede todo a un token con `'*'`. Emitir `'*'` es emitir
  acceso total.
- `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:31-47`: las opciones del
  `CheckboxList` son `read:ssg` y `write:cms`, pero el valor que llega del cliente solo pasa por `array_filter`
  (`:45-47`); la lista de la vista no es una validación del servidor.
- `app/Console/Commands/ManageHeadlessTokenCommand.php:46-59`: `--scopes` se parte por comas y va directo a `issue()`.
  Hoy `--scopes='*'` emite acceso total desde la consola.
- Llamadores de `issue(` en pruebas (`tests/Feature/Headless*Test.php`, `ObservabilidadTest.php`): todos usan
  `read:ssg` y/o `write:cms`; ninguno emite `'*'`.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es una constante con la lista y una comprobación al inicio de `issue()`. Un objeto de
valor por habilidad o una Specification serían indirección para dos cadenas.

## Tarea 1 — Lista cerrada en el modelo, usada por la pantalla y la consola

Archivos: `app/Models/HeadlessApiToken.php`, `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php`,
`app/Console/Commands/ManageHeadlessTokenCommand.php`, `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php` (crear tal cual).

Reglas:
1. `HeadlessApiToken::HABILIDADES` es una constante pública `list<string>` con exactamente `['read:ssg', 'write:cms']`.
2. `issue()` valida ANTES de generar el secreto y de tocar la base: la lista sin duplicados no puede quedar vacía
   (`InvalidArgumentException('Un token necesita al menos una habilidad.')`) y cada elemento debe ser una cadena de
   `HABILIDADES` (`InvalidArgumentException('Habilidad no permitida: <valor>')`, con el primer valor inválido). El valor
   por omisión del parámetro sigue siendo `['read:ssg']`. Un elemento que no sea cadena da
   `InvalidArgumentException('Habilidad no permitida: (no es texto)')`. La excepción es la global: `use
   InvalidArgumentException;` en cada archivo que la lance o la capture (modelo, página, comando), y los `catch` envuelven
   solo la llamada a `issue()`.
3. La pantalla: las opciones del `CheckboxList` se arman a partir de `HABILIDADES` (las etiquetas actuales se conservan
   en un mapa local habilidad → etiqueta); si `issue()` lanza `InvalidArgumentException`, la acción muestra una
   notificación de peligro con el mensaje y no emite nada (no deja pasar la excepción como error 500).
4. La consola: si `issue()` lanza `InvalidArgumentException`, el comando escribe el mensaje (con `--json`, un objeto
   `{"status":"error","message":"…"}`) y devuelve `self::FAILURE`. Nunca imprime un token.
5. `allowsAbility()` (`:140-146`) NO se toca: un token antiguo con `'*'` que exista en una base desplegada sigue funcionando hasta que
   se revoque (ver «Fuera de alcance»).

```php
<?php

declare(strict_types=1);

use App\Models\HeadlessApiToken;
use App\Models\User;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Spatie\Permission\PermissionRegistrar;

uses(RefreshDatabase::class);

beforeEach(function () {
    Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true]);
    app(PermissionRegistrar::class)->forgetCachedPermissions();
});

function administradorDeHabilidades(): User
{
    $usuario = User::factory()->create(['email' => 'habilidades@example.test']);
    $usuario->assignRole('administrator');

    return $usuario;
}

it('emite con habilidades de la lista', function () {
    $token = HeadlessApiToken::issue('astro', ['read:ssg', 'write:cms'])['token'];

    expect($token->abilities)->toBe(['read:ssg', 'write:cms']);
});

it('rechaza el comodín total', function () {
    HeadlessApiToken::issue('x', ['*']);
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: *');

it('rechaza una habilidad inventada', function () {
    HeadlessApiToken::issue('x', ['read:ssg', 'admin:all']);
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: admin:all');

it('rechaza la lista vacía', function () {
    HeadlessApiToken::issue('x', []);
})->throws(InvalidArgumentException::class, 'Un token necesita al menos una habilidad.');

it('no deja fila si rechaza', function () {
    $lanzo = false;
    try {
        HeadlessApiToken::issue('x', ['*']);
    } catch (InvalidArgumentException) {
        $lanzo = true;
    }

    expect($lanzo)->toBeTrue()
        ->and(HeadlessApiToken::query()->count())->toBe(0);
});

it('rechaza un elemento que no es texto', function () {
    HeadlessApiToken::issue('x', ['read:ssg', 5]);
})->throws(InvalidArgumentException::class, 'Habilidad no permitida: (no es texto)');

it('la lista cerrada es exactamente lectura SSG y escritura CMS', function () {
    expect(HeadlessApiToken::HABILIDADES)->toBe(['read:ssg', 'write:cms']);
});

it('la consola no emite acceso total', function () {
    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => '*', '--actor' => administradorDeHabilidades()->email])
        ->expectsOutputToContain('Habilidad no permitida: *')
        ->assertFailed();

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('la consola sigue emitiendo con habilidades válidas', function () {
    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'astro', '--scopes' => 'read:ssg,write:cms', '--actor' => administradorDeHabilidades()->email])
        ->assertSuccessful();

    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg', 'write:cms']);
});

it('la consola con --json devuelve un error estructurado y ningún token', function () {
    $this->artisan('hefesto:api-token', ['action' => 'create', 'name' => 'x', '--scopes' => 'read:ssg,*', '--actor' => administradorDeHabilidades()->email, '--json' => true])
        ->expectsOutputToContain('"status":"error","message":"Habilidad no permitida: *"')
        ->doesntExpectOutputToContain('plain_text_token')
        ->assertFailed();

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('la pantalla no emite el comodín ni responde con error 500', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    session(['auth.two_factor_verified' => true]);
    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));

    Livewire\Livewire::test(App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens::class)
        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['*']]);

    expect(HeadlessApiToken::query()->count())->toBe(0);
});

it('la pantalla sigue emitiendo con habilidades de la lista', function () {
    Filament\Facades\Filament::setCurrentPanel(Filament\Facades\Filament::getPanel('admin'));
    session(['auth.two_factor_verified' => true]);
    $this->actingAs(conAppDeAutenticacion(administradorDeHabilidades()));

    Livewire\Livewire::test(App\Filament\Resources\HeadlessApiTokenResource\Pages\ListHeadlessApiTokens::class)
        ->callAction('issueToken', ['name' => 'astro', 'abilities' => ['read:ssg']])
        ->assertHasNoErrors();

    expect(HeadlessApiToken::query()->sole()->abilities)->toBe(['read:ssg']);
});
```

Si `Livewire::test(...)->callAction(...)` lanza una excepción no manejada, la prueba falla: eso es el «sin 500». Si el
`CheckboxList` rechaza `*` por validación antes de llegar a `issue()`, la prueba igual pasa (no hay fila); está bien.

Verificación local (con `verificar.sh tokens-habilidades-cerradas-r2 1 '<comando>'`, una a la vez):
```
~/bin/carga-segura pb-tokens-lint -- bash -c 'for f in app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Console/Commands/ManageHeadlessTokenCommand.php tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php; do php -l "$f" || exit 1; done'
~/bin/carga-segura pb-tokens-pint -- vendor/bin/pint --test app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Console/Commands/ManageHeadlessTokenCommand.php tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php
```
Esperado: ambas con salida 0. Las pruebas del archivo las corre el CI.

Dos commits, en este orden (`git commit --only -- <rutas>`, español, sin atribución a IA), para que el CI pueda
mostrar el rojo:
1. Solo `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php`:
   `test(seguridad): las habilidades de los tokens headless deben salir de una lista cerrada`
2. Modelo, pantalla y consola:
   `fix(seguridad): los tokens de la Headless API solo admiten habilidades de una lista cerrada`

## Verificación final

Quien construye registra una sola entrada `final`, después del commit:
```
git status --porcelain -- ':(exclude).superpowers'; test -z "$(git status --porcelain -- ':(exclude).superpowers')"
```
Salida 0. La suite, PHPStan y los escáneres los corre el CI del PR en GitHub. El arquitecto empuja la rama cuando
César autorice el primer push del repo (excepción de strix-guard pendiente) y registra
`gh pr checks <N> --watch --fail-fast -R buguenocesar92/portafolio-backend` como `final`, con todo pass/skipping y
headRefOid = HEAD. Quien construye no empuja ni abre el PR.

Pasos del arquitecto en el CI (respuesta a la crítica de Copilot, `critica-copilot.md`):
1. **Rojo.** Empuja la rama hasta el commit de solo prueba y registra
   `verificar.sh tokens-habilidades-cerradas-r2 1 --rojo 'gh pr checks <N> --watch -R buguenocesar92/portafolio-backend'`.
   Antes de seguir, confirma en el log de «Pint + Pest» que fallan las pruebas de
   `HabilidadesCerradasDeTokensHeadlessTest` por su aserción, y no por un error de arranque. El enlace al log va al
   informe.
2. **Verde.** Empuja el commit del arreglo y registra la entrada `final` con `gh pr checks`. Antes de registrarla
   comprueba que `gh pr view <N> --json headRefOid -q .headRefOid` sea igual a `git rev-parse HEAD`.
3. **Checks obligatorios en pass, no `skipping`:** «Pint + Pest» (Pest contra el Postgres efímero de
   `services: postgres`, más PHPStan), «Trivy (vulnerabilidades)» y «Secretos (gitleaks)». Los demás pueden quedar en
   pass o en skipping.
4. **Exposición del CI (revisado el 2-dic en `.github/workflows/ci.yml`).** Disparador `pull_request` (no
   `pull_request_target`), `permissions: contents: read`, base Postgres efímera del job. El único secreto es
   `COMPOSER_GH_TOKEN`, para instalar paquetes privados, y la rama es del propio repo. No hay secretos de producción.

## Prohibiciones del constructor (regla del 1-dic y del 2-dic, sin excepción)

- Ningún `docker`, `podman` ni `nsenter`, ni `correr.sh`, y no inspeccionar contenedores ni procesos ajenos.
- No correr Pest, PHPStan, builds ni escáneres en esta máquina: solo los comandos literales de este plan.
- No leer el entorno, los `.env` ni las credenciales de otros procesos, contenedores, repos o usuarios.
- No editar `verificacion.txt` (ni el de esta ronda ni el de la anterior): solo lo escribe `verificar.sh`. Una corrida
  interrumpida se repite.
- Todo por `~/bin/carga-segura`; prohibido `nice`, `ionice` y las variables `CARGA_*`. Si la cola tarda, se espera.
- Si un comando no puede pasar tal cual: `.superpowers/minimax/tokens-habilidades-cerradas-r2/bloqueo.md` con el error
  literal, y detenerse.
- La consola exige `--actor` desde la ronda 2: los tests de este plan ya lo pasan.

## Ajuste tras bloqueo-1 (1-dic)

El constructor se detuvo con `bloqueo.md` (renombrado `bloqueo-1.md`): en la prueba «la consola con --json…» dos
`expectsOutputToContain` sobre la MISMA línea JSON no pueden cumplirse a la vez (Pest consume la línea con la primera
expectativa). Defecto del plan: la prueba ahora exige una sola subcadena con estado y mensaje. El código no cambia por
esto. Además: crear `.superpowers/minimax/tokens-habilidades-cerradas-r2/reporte.md` con la consulta SQL de solo lectura
que lista tokens activos con `'*'` en `abilities` (sin ejecutarla).

## Crítica del plan

Zona sensible (tokens de API). El contenido de las tareas es el criticado por Copilot el 1-dic (cuenta personal; se
incorporaron las objeciones 1 a 6 y se descartó la 7). La r2 solo cambia cómo se verifica. Ese cambio lo critica Copilot
antes de sellar: ver `critica-copilot.md` en esta carpeta. Se incorporaron las tres objeciones: el rojo en el CI con
un commit de solo prueba, los checks obligatorios con la comparación de SHA, y la exposición del workflow revisada.

## Fuera de alcance

- Tokens ya emitidos con `'*'` en una base desplegada: `allowsAbility()` los sigue honrando. Antes de desplegar, César
  decide si se revocan (consulta de solo lectura en `reporte.md`). Detectarlos y revocarlos es una
  operación sobre datos de producción que decide César (consulta de solo lectura sugerida en `reporte.md`, sin ejecutarla).
- Caducidad obligatoria y `allowed_ips` por defecto.
- Policy para el recurso, columna de dueño, propagación a otros repos.
- No tocar `.env`, `.githooks/`, `phpunit.xml`, `tests/Pest.php`, `correr.sh` ni pruebas existentes. No push ni merge.
- Correr las pruebas en local por cualquier vía.

PLAN_LISTO
