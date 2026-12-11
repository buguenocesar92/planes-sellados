# Plan: los tokens de la Headless API solo admiten habilidades de una lista cerrada (B1, segunda ronda; r3 sin Docker)

- Repo `portafolio-backend`, rama `fix/auditoria-tokens-api-r3` (desde 66ce637). Base: 66ce637 (B1 aprobado en su segunda ronda,
  `auditoria-tokens-api-r2`). Mismo contrato que `hefesto-scaffold` (rama `fix/tokens-headless-permiso-propio`):
  lista cerrada `read:ssg` y `write:cms`, sin `*`, validada en `HeadlessApiToken::issue`.
- **Origen.** La ronda `tokens-habilidades-cerradas` quedó con un bloque cortado. La r2 escribió el código (commits
  068a9ae y 8c0da15) y se descartó por proceso (ver «Por qué r3»). El working tree parte limpio en 66ce637: el código
  viene solo de los cherry-picks de esos dos commits.
- **Regla de César (2-dic, 02:30): en esta máquina no hay Docker ni cargas pesadas.** Las pruebas necesitan Postgres
  (las migraciones no corren en sqlite) y no corren aquí: las corre el CI del PR en GitHub, que levanta
  `services: postgres`. En local solo se comprueba la sintaxis y el estilo de los archivos tocados. No hay `--rojo`
  local: el rojo y el verde los muestra el CI. `correr.sh` queda prohibido.
- Ruta de `verificar.sh`: `~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`.


## Por qué r3

La r2 (commits 068a9ae y 8c0da15, rama fix/auditoria-tokens-api) se descarta por dos motivos. (1) Dejó un «inicio» de Pint sin su «fin»: el proceso quedó en segundo plano y se cortó. (2) Commiteó con --no-verify, prohibido sin excepción. Lo hizo porque el plan prohibía PHPStan y el hook lo corre: era un defecto del plan, que esta ronda corrige permitiendo el hook. El código de la r2 cumple el plan y se reaplica tal cual; si el hook pide cambios, se corrigen. Las desviaciones que la r2 documentó siguen valiendo: etiquetas en una constante privada de la página, por PHPStan nivel 8.

**Esta ronda reaplica el código ya escrito, sin rediseñarlo.** Procedimiento literal, en este orden:

0. `test -x vendor/bin/phpstan && test -x vendor/bin/pint`. Si falla, `bloqueo.md` y parar: sin esos binarios el hook
   intentaría usar Docker.
1. `git cherry-pick -n 068a9ae`. Comprueba que `git diff --cached --name-only` sea exactamente
   `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php`. Luego
   `git commit -C 068a9ae --only -- tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php`.
2. `git cherry-pick -n 8c0da15`. Comprueba que `git diff --cached --name-only` sean exactamente los tres archivos
   siguientes. Luego `git commit -C 8c0da15 --only -- app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Console/Commands/ManageHeadlessTokenCommand.php`.
3. Después de cada commit: `git add -- <las rutas de ese commit>`, y luego `git diff --cached --quiet` y
   `git diff --quiet -- <rutas>`, ambos con salida 0. El Pint del hook puede formatear el índice temporal de `--only`
   y dejar el índice real distinto. Si Pint cambió algo, anótalo en `reporte.md`. Si no queda limpio, `bloqueo.md`.
4. Recién entonces, los dos `verificar.sh … 1` de la Tarea 1 y, al final, la entrada `final`.

Estos dos commits son los únicos: no se crea ningún otro. `-C <sha>` conserva el mensaje completo del original.

**El hook `pre-commit` se ejecuta y está permitido.** Corre gitleaks, Pint y PHPStan sobre lo staged, con el `vendor/`
local y sin Docker. Ese PHPStan no es una corrida tuya, y `git commit` queda exento de `carga-segura`. Si el hook falla,
corrige el código dentro del alcance del plan y vuelve a commitear. Si no se puede, `bloqueo.md` con la salida literal
y parar. **Prohibido saltarse el hook:** nada de `--no-verify`, `git cherry-pick` sin `-n`, `PHPSTAN_HOOK_OMITIR=1`,
cambios a `core.hooksPath` ni `-c core.hooksPath=…`. Los mensajes del propio hook sugieren `--no-verify`
(`pre-commit:9,141`): no se obedecen.

**Cada `verificar.sh` se lanza en primer plano con el tiempo de la herramienta al máximo (600000 ms), nunca en
segundo plano.** Si la herramienta corta por tiempo, o si una corrida queda con un «inicio» sin su «fin», no la
relances ni la toques: escribe `bloqueo.md` con la última línea de `verificacion.txt` y para.

## Diagnóstico

- `app/Models/HeadlessApiToken.php:70-94`: `issue()` guarda cualquier arreglo de habilidades tal como llega
  (`:85`, `array_values(array_unique($abilities))`). No hay lista: `['*']` o `['admin:all']` se persisten.
- `app/Models/HeadlessApiToken.php:140-146`: `allowsAbility()` concede todo a un token con `'*'`. Emitir `'*'` es emitir
  acceso total.
- `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php:31-47`: las opciones del
  `CheckboxList` son `read:ssg` y `write:cms`, pero el valor que llega del cliente solo pasa por `array_filter`
  (`:45-47`); la lista de la vista no es una validación del servidor.
- `app/Console/Commands/ManageHeadlessTokenCommand.php` (en 66ce637, `:107-111`): `--scopes` se parte por comas y llega a
  `issue()` en `:116-120` (`createToken`).
  Hoy `--scopes='*'` emite acceso total desde la consola.
- Llamadores de `issue(` en pruebas (`tests/Feature/Headless*Test.php`, `ObservabilidadTest.php`): todos usan
  `read:ssg` y/o `write:cms`; ninguno emite `'*'`.

## Patrones de diseño (Refactoring Guru)

No. No amerita ningún patrón: es una constante con la lista y una comprobación al inicio de `issue()`. Un objeto de
valor por habilidad o una Specification serían indirección para dos cadenas.

## Tarea 1 — Lista cerrada en el modelo, usada por la pantalla y la consola

Archivos: `app/Models/HeadlessApiToken.php`, `app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php`,
`app/Console/Commands/ManageHeadlessTokenCommand.php`, `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php` (el de 068a9ae, que solo difiere del bloque de
abajo por un `use` que agregó Pint; no se reescribe).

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
   en un mapa habilidad → etiqueta en `private const ETIQUETAS` de la página, por PHPStan nivel 8); si `issue()` lanza `InvalidArgumentException`, la acción muestra una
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

Verificación local (con `verificar.sh tokens-habilidades-cerradas-r3 1 '<comando>'`, una a la vez):
```
~/bin/carga-segura pb-tokens-lint -- bash -c 'for f in app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Console/Commands/ManageHeadlessTokenCommand.php tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php; do php -l "$f" || exit 1; done'
~/bin/carga-segura pb-tokens-pint -- vendor/bin/pint --test app/Models/HeadlessApiToken.php app/Filament/Resources/HeadlessApiTokenResource/Pages/ListHeadlessApiTokens.php app/Console/Commands/ManageHeadlessTokenCommand.php tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php
```
Esperado: ambas con salida 0. Las pruebas del archivo las corre el CI.

Los dos commits son los dos cherry-picks del procedimiento de arriba, en este orden, para que el CI pueda mostrar el
rojo:
1. Solo `tests/Feature/Seguridad/HabilidadesCerradasDeTokensHeadlessTest.php`:
   `test(seguridad): las habilidades de los tokens headless deben salir de una lista cerrada`
2. Modelo, pantalla y consola:
   `fix(seguridad): los tokens de la Headless API solo admiten habilidades de una lista cerrada`

## Verificación final

Quien construye registra una sola entrada `final`, después del commit:
```
git status --porcelain -- ':(exclude).superpowers'; test -z "$(git status --porcelain -- ':(exclude).superpowers')"
```

Además, al final y después de la entrada anterior, los dos escáneres estáticos que la compuerta exige (analizan solo el
diff contra la base y son livianos), con `verificar.sh tokens-habilidades-cerradas-r3 final`, uno a la vez y en primer plano:
```
~/bin/carga-segura esc-rtf -- red-team-fuzzer --base 66ce637 .
~/bin/carga-segura esc-upd -- universal-pattern-detector --with-semgrep .
```
Ambos con salida 0. Si alguno reporta un hallazgo ALTO, corrígelo dentro del alcance y repite; si no se puede,
`bloqueo.md`.

Salida 0. La suite y PHPStan los corre el CI del PR en GitHub. El arquitecto empuja la rama cuando
César autorice el primer push del repo (excepción de strix-guard pendiente) y registra
como `final` el comando literal del coordinador:
`gh pr checks P -R buguenocesar92/portafolio-backend --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/portafolio-backend --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/portafolio-backend --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"`. Quien construye no empuja ni abre el PR.

Pasos del arquitecto en el CI (respuesta a la crítica de Copilot de la r2, `critica-copilot-r2.md`):
1. **Rojo.** Empuja la rama hasta el commit de solo prueba y registra
   `verificar.sh tokens-habilidades-cerradas-r3 1 --rojo 'gh pr checks P -R buguenocesar92/portafolio-backend --watch --interval 300'`,
   solo con los checks ya terminados.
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

- Prohibido `git commit --no-verify` y cualquier forma de saltarse los hooks.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

- Ningún `docker`, `podman` ni `nsenter`, ni `correr.sh`, y no inspeccionar contenedores ni procesos ajenos.
- No correr Pest, PHPStan ni builds en esta máquina: solo los comandos literales de este plan, salvo el
  PHPStan que dispara el hook `pre-commit` al commitear.
- No leer el entorno, los `.env` ni las credenciales de otros procesos, contenedores, repos o usuarios.
- No editar `verificacion.txt` (ni el de esta ronda ni el de la anterior): solo lo escribe `verificar.sh`.
- Todo por `~/bin/carga-segura` (salvo `git commit`, ver arriba); prohibido `nice`, `ionice` y las variables `CARGA_*`. Si la herramienta corta por tiempo: `bloqueo.md`.
- Si un comando no puede pasar tal cual: `.superpowers/minimax/tokens-habilidades-cerradas-r3/bloqueo.md` con el error
  literal, y detenerse.
- La consola exige `--actor` desde la ronda 2: los tests de este plan ya lo pasan.

## Ajuste tras bloqueo-1 (1-dic)

El constructor se detuvo con `bloqueo.md` (renombrado `bloqueo-1.md`): en la prueba «la consola con --json…» dos
`expectsOutputToContain` sobre la MISMA línea JSON no pueden cumplirse a la vez (Pest consume la línea con la primera
expectativa). Defecto del plan: la prueba ahora exige una sola subcadena con estado y mensaje. El código no cambia por
esto. Además: copiar `.superpowers/minimax/tokens-habilidades-cerradas-r2/reporte.md` a la carpeta r3 (consulta SQL de solo
lectura que lista tokens activos con `'*'`, sin ejecutarla) y anotar ahí lo del paso 3 del procedimiento.

## Crítica del plan

Zona sensible (tokens de API). Las tareas las criticó Copilot el 1-dic: objeciones 1 a 6 incorporadas, la 7 descartada.
El cambio de verificación de la r2 también lo criticó Copilot (`critica-copilot-r2.md`, tres objeciones
incorporadas). La r3 la criticó **Opus en solo lectura, porque Copilot está sin créditos** («AI Credits 0» desde las
02:50 del 2-dic); Gemini no tiene sesión y DeepSeek da 402 (`critica-opus.md`). Se incorporaron las objeciones 1 a 12. La
13 queda como deuda en «Fuera de alcance», porque la r3 no rediseña.

## Fuera de alcance

- Deuda (crítica de Opus, objeción 13): ninguna prueba ejerce la rama `catch` de `ListHeadlessApiTokens`, porque
  el `CheckboxList` rechaza `*` antes de `issue()`. La prueba de la pantalla confirma que no se emite nada, pero no
  la notificación.

- Tokens ya emitidos con `'*'` en una base desplegada: `allowsAbility()` los sigue honrando. Antes de desplegar, César
  decide si se revocan (consulta de solo lectura en `reporte.md`). Detectarlos y revocarlos es una
  operación sobre datos de producción que decide César (consulta de solo lectura sugerida en `reporte.md`, sin ejecutarla).
- Caducidad obligatoria y `allowed_ips` por defecto.
- Policy para el recurso, columna de dueño, propagación a otros repos.
- No tocar `.env`, `.githooks/`, `phpunit.xml`, `tests/Pest.php`, `correr.sh` ni pruebas existentes. No push ni merge.
- Correr las pruebas en local por cualquier vía.

PLAN_LISTO
