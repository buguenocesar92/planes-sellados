# Plan `scaffold-controller-authorizes`: el Controller base trae `AuthorizesRequests` y `ValidatesRequests`

## Datos de cliente: no

## Diagnóstico (léelo primero)

- `app/Http/Controllers/Controller.php:1-8` (origin/develop `5ede6e46`) es `abstract class Controller { // }`: el esqueleto de Laravel 11+ sin traits.
- Toda app generada copia este `app/`. Cuando un controlador de la app hace `$this->authorize(...)` o `$this->validate(...)`, PHP lanza `Error` («Call to undefined method …::authorize()»; la clase no extiende `Illuminate\Routing\Controller` ni tiene `__call`) y la respuesta es **500** en vez de 403/422. Es el bug real del contexto del 6-dic: «el Controller base sin AuthorizesRequests da 500 en todo chequeo de permisos». dev-c9 propaga el fix a las apps cuando esté en develop.
- En el scaffold mismo nadie llama hoy a `$this->authorize(`: los controladores de la consola usan `Gate::authorize` (`presets/inertia-react/archivos/app/Http/Controllers/Consola/EscritorioController.php`, `EventosController.php`). Por eso el defecto no lo detecta ningún test actual.
- Los traits existen en Laravel 13: `vendor/laravel/framework/src/Illuminate/Foundation/Auth/Access/AuthorizesRequests.php` y `vendor/laravel/framework/src/Illuminate/Foundation/Validation/ValidatesRequests.php`.
- `FronteraDeRol` (middleware global, `bootstrap/app.php:49`) deja pasar todo con `config('despliegue.rol')='completo'`, que es la omisión en tests (`config/despliegue.php:13`). Las rutas de prueba se registran sin grupo `web`, así no hay CSRF ni sesión de por medio.

## Patrones de diseño (Refactoring Guru)

No amerita patrón: se agregan dos traits del framework a la clase base existente (el mismo esqueleto que Laravel ≤10). Un patrón nuevo sería sobrediseño.

## Reglas duras para el constructor (construye **Sonnet** por la opción B; revisa Opus. César autorizó sonnet+Opus porque bloquea producción en todas las apps)

- Tocas solo las rutas de la tarea.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ruta absoluta; no la cambies).
- Sin Docker y sin composer. Pest por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo. No crees ni leas `.env`.
- `verificacion.txt` y su espejo **solo se anexan**. Si un comando no da el resultado esperado, escribe bloqueo.md con la salida y PARA.
- El commit lo hace el script con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español y sin atribución a IA. Nada de `core.hooksPath=/dev/null`, `--no-verify` ni `SKIP=`. Sin push y sin PR.
- El script exporta una `APP_KEY` nueva antes de cada comando. PHPStan corre con `env -u APP_KEY` y **completo** (sin rutas).

## Paso 0 (antes de escribir nada)

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh scaffold-controller-authorizes 1 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -n "${APP_KEY:-}" && test -z "$(git status --short)" && git merge-base --is-ancestor 5ede6e46 HEAD'
```

Tiene que salir con 0. Si no, bloqueo.md y PARA.

## Tarea 1: el Controller base autoriza y valida

**Rutas:** `tests/Feature/ControllerBaseTest.php` (nuevo), `app/Http/Controllers/Controller.php`.

### Test (cópialo exacto)

```php
<?php

use App\Http\Controllers\Controller;
use App\Models\User;
use Illuminate\Foundation\Auth\Access\AuthorizesRequests;
use Illuminate\Foundation\Validation\ValidatesRequests;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Route;

/*
 * Toda app generada hereda este Controller. Sin los traits, `$this->authorize()`
 * y `$this->validate()` no existen y la app responde 500 en vez de 403/422.
 */
final class ControladorDePruebaQueAutoriza extends Controller
{
    public function __invoke(): string
    {
        $this->authorize('accion-de-prueba-controller-base');

        return 'autorizado';
    }
}

final class ControladorDePruebaQueValida extends Controller
{
    /** @return array<string, mixed> */
    public function __invoke(Request $request): array
    {
        return $this->validate($request, ['nombre' => ['required', 'string']]);
    }
}

beforeEach(function () {
    Route::get('/_prueba-controller-base/autoriza', ControladorDePruebaQueAutoriza::class);
    Route::post('/_prueba-controller-base/valida', ControladorDePruebaQueValida::class);
});

it('el Controller base usa AuthorizesRequests y ValidatesRequests', function () {
    expect(class_uses_recursive(Controller::class))
        ->toContain(AuthorizesRequests::class)
        ->toContain(ValidatesRequests::class);
});

it('una autorizacion denegada responde 403 y no 500', function () {
    Gate::define('accion-de-prueba-controller-base', fn (?User $user) => false);

    $this->get('/_prueba-controller-base/autoriza')->assertForbidden();
});

it('una autorizacion concedida responde 200', function () {
    Gate::define('accion-de-prueba-controller-base', fn (?User $user) => true);

    $this->get('/_prueba-controller-base/autoriza')->assertOk()->assertSeeText('autorizado');
});

it('una validacion fallida responde 422 y no 500', function () {
    $this->postJson('/_prueba-controller-base/valida', [])
        ->assertUnprocessable()
        ->assertJsonValidationErrors('nombre');
});

it('una validacion correcta devuelve los datos validados', function () {
    $this->postJson('/_prueba-controller-base/valida', ['nombre' => 'Ana', 'extra' => 'x'])
        ->assertOk()
        ->assertExactJson(['nombre' => 'Ana']);
});
```

### Rojo

```bash
bash $S/verificar.sh scaffold-controller-authorizes 1 --rojo 'test -z "$(git status --porcelain -- app)" || { echo "app/ tiene cambios: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura cba-rojo1 -- ./vendor/bin/pest tests/Feature/ControllerBaseTest.php --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +5 failed(, [0-9]+ [a-z]+)* \(" "$o.l" && grep -qE "Expected response status code \[403\] but received 500" "$o.l" && grep -qE "Expected response status code \[422\] but received 500" "$o.l" && ! grep -qE "(ParseError|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
```

Los cinco tests fallan: el primero por la aserción de traits y los otros cuatro porque la respuesta es 500 (`Call to undefined method …::authorize()`/`validate()`).

### Implementación

En `app/Http/Controllers/Controller.php`: `use Illuminate\Foundation\Auth\Access\AuthorizesRequests;` y `use Illuminate\Foundation\Validation\ValidatesRequests;` en la cabecera, y `use AuthorizesRequests, ValidatesRequests;` dentro de la clase, que sigue siendo `abstract class Controller`. Sin más cambios.

### Verde

```bash
bash $S/verificar.sh scaffold-controller-authorizes 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura cba-verde1 -- ./vendor/bin/pest tests/Feature/ControllerBaseTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh scaffold-controller-authorizes 1 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
```

Commit: `fix(app): el Controller base trae AuthorizesRequests y ValidatesRequests` con el porqué (500 en vez de 403/422 en las apps generadas).

## Verificación final

- `bash $S/verificar.sh scaffold-controller-authorizes final 'red-team-fuzzer .'`
- `bash $S/verificar.sh scaffold-controller-authorizes final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh scaffold-controller-authorizes final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto; el constructor no)

Tras empujar `fix/controller-base-authorizes` y abrir su PR, en una sola línea:

    export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh scaffold-controller-authorizes final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold --intervalo 120'

## Revisión

Zona sensible (autorización). Construye Sonnet; revisa Opus (otra instancia, solo lectura), por el AJUSTE de César del 6-dic: bloquea producción en todas las apps.

## Fuera de alcance

- Propagar el fix a las apps ya generadas: lo hace dev-c9.
- Cambiar los controladores de la consola de `Gate::authorize` a `$this->authorize`.
- Policies nuevas o cambios de permisos.
- **`authorizeResource()`:** llama a `$this->middleware(...)` (`AuthorizesRequests.php:104`), que el Controller de Laravel 11+ no tiene. Sigue dando `Call to undefined method …::middleware()`. Indicación para dev-c9: en las apps, implementar `HasMiddleware` o autorizar por ruta (`->can()`) / policies con `$this->authorize`.
- La regresión de los demás controladores (p. ej. `OnboardingControllerTest`, que usa `RefreshDatabase` y no migra en SQLite) la cubre la suite completa en GitHub con `ci-github.sh`.

## Crítica para sellar

Crítica de Opus en solo lectura (Codex sin cuota hasta el 10-dic; AJUSTE de César del 6-dic: sensible que bloquea producción, sonnet construye y Opus revisa). Cómo quedó cada objeción:
1. **Verde con `OnboardingControllerTest` en SQLite** (`REGEXP_REPLACE` en `create_personas_table`): se sacó del verde local; lo cubre la suite de GitHub.
2. **`authorizeResource()` sigue sin `middleware()`:** declarado en Fuera de alcance con la indicación para dev-c9.
3. **Regex del rojo:** ahora acepta cualquier contador extra (`(, [0-9]+ [a-z]+)*`).
4. **Tipo del error:** el diagnóstico dice `Error`, no `BadMethodCallException`.

## Anexo: veredicto literal de Opus (4-dic, Codex sin cuota)

Archivo `critica-opus.txt`, sha256 `e441deb48ad6880bec061b4b71733bc710a680ad979f0bba46123babf80511f7`. Las objeciones están incorporadas arriba, en «Crítica para sellar».

````text
Revisé el plan contra el código. No pude correr el test en local: el modo `dontAsk` me negó Bash para ejecutar Pest. Todo lo de abajo sale de leer el código, no de una corrida.

**Lo que está bien:**
- `app/Http/Controllers/Controller.php:5-8` está vacío.
- Ningún controlador llama a `$this->authorize(` ni a `$this->validate(`. `OnboardingController` usa `$request->validate` y la consola usa `Gate::authorize`.
- `bootstrap/app.php:49` y `config/despliegue.php:13` dicen lo que el plan cita.
- `DB_DATABASE=sistema_test` viene forzado en `phpunit.xml`, así que la guardia de `tests/bootstrap.php` deja pasar.
- El texto del rojo calza con `TestResponse.php:197`.
- `Gate::define` con `?User` funciona con un invitado (`Gate.php:529-533`), y el `Gate::before` de Shield se salta para invitados.
- Ningún controlador redefine `authorize`, `validate` ni `authorizeResource`, así que los traits no chocan con nada.
- El plan no toca escrituras de Eloquent, así que la pregunta del tenant no aplica.

## Objeciones

### 1. El verde fallará por SQLite, no por el cambio (alta)
- **Qué:** el verde corre `tests/Feature/OnboardingControllerTest.php` con `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`. Ese archivo usa `RefreshDatabase` (línea 11), así que corre todas las migraciones contra SQLite.
- **Por qué:** `database/migrations/2026_08_18_120000_create_personas_table.php:86-89` crea una columna generada con `REGEXP_REPLACE` cuando el motor no es pgsql, y SQLite no trae esa función. Hasta donde sé, SQLite revisa las funciones de una columna generada al crear la tabla, así que el `CREATE TABLE` debería fallar con `no such function: REGEXP_REPLACE`. Además el proyecto se prueba siempre contra MariaDB, y no hay ningún antecedente de esta suite corriendo en SQLite.
- **Efecto:** el verde sale distinto de 0 por una causa ajena, el constructor escribe `bloqueo.md` y para.
- **Corrección:** sacar `OnboardingControllerTest.php` del verde local. Ese test lo cubre la suite completa en GitHub con `ci-github.sh`. Si se quiere un control de regresión local sobre un controlador real, que sea uno que no toque la base. La otra opción es documentar una MariaDB aislada, pero el plan prohíbe Docker.

### 2. Arreglo a medias: `authorizeResource()` sigue dando 500 (media)
- **Qué:** el diagnóstico promete arreglar el 500 «en todo chequeo de permisos», pero hay un caso que sigue roto.
- **Por qué:** `AuthorizesRequests.php:104` llama a `$this->middleware(...)`. El Controller de Laravel 11+ no tiene ese método, ni con este cambio. Una app que llame a `$this->authorizeResource(...)` en su constructor (lo habitual en código que viene de Laravel ≤10) sigue cayendo con `Call to undefined method …::middleware()`.
- **Corrección:** una de dos.
  - Declararlo en «Fuera de alcance», con la indicación para dev-c9 de que esas apps implementen `HasMiddleware` o pasen a policies por ruta (`->can()`).
  - Añadir un test que fije la decisión tomada.

### 3. La regex del rojo puede rechazar un rojo válido (baja)
- **Qué:** `"^ *Tests: +5 failed(, [0-9]+ warnings?)? \("` solo admite «warnings» junto a los fallos.
- **Por qué:** con PHP 8.5, Pest 4.7.8 puede escribir `5 failed, N deprecated` (o notices) por avisos de vendor. Con eso la regex no casa y el rojo correcto se registra como «el rojo no falla por el defecto esperado», con salida 0 bajo `--rojo`.
- **Corrección:** cambiarla por `"^ *Tests: +5 failed(, [0-9]+ [a-z]+)* \("`.

### 4. El tipo de error del diagnóstico es inexacto (menor, no rompe nada)
- **Qué:** el plan dice que PHP lanza `BadMethodCallException`.
- **Por qué:** `App\Http\Controllers\Controller` no extiende `Illuminate\Routing\Controller` ni tiene `__call`, así que lo que sale es `Error: Call to undefined method …::authorize()`. El rojo no depende de eso, porque busca «received 500».
- **Corrección:** decir `Error` en el diagnóstico, para que dev-c9 no busque la excepción equivocada en los logs de las apps.

CRITICA: OBJECIONES
````

PLAN_LISTO
