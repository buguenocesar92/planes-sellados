# Plan: el registro público cerrado por configuración hasta la opinión del abogado (portal-registro-cerrado)

## Datos de cliente: no

Sin datos de clientes ni de personas: correos y nombres de prueba sintéticos.

Repo `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-registro-cerrado` · rama
`feature/registro-cerrado-por-config`, movida el 6-dic a `origin/develop` (e6e485e). Integración: PR a `develop`,
merge normal, sin borrar la rama. Va **antes** de cualquier despliegue del portal a producción. Este `plan.md` no se
versiona.

Decisión de César (4-dic, vía Brain y dev-8e): tres puntos legales (Ley 19.496 para pymes, limitación de
responsabilidad y transferencias internacionales) van a un abogado. Hasta tener su opinión, en producción el registro
público queda **cerrado por configuración**, aunque los textos estén aprobados en el panel.

Comando de test del carril (literal salvo `<ARCHIVO>`; se le llama `<PEST ARCHIVO>`):

```
~/bin/carga-segura portal-portal-registro-cerrado-pest -- ~/.local/state/portal-pest/pest.sh /home/cesar/ai-worktrees/hefesto-portal-registro-cerrado sistema_def_regcerrado_test <ARCHIVO>
```

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Reglas de trabajo para quien construye

- Un commit local por tarea, en español, con el porqué y **sin ninguna atribución a IA**, con
  `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`. Nada de push, PR ni merge. Nunca
  `core.hooksPath`, `--no-verify`, `SKIP_PREPUSH_TESTS`, `SKIP=` ni variables `*_OMITIR`.
- No leer `.env`. No tocar nada fuera de este worktree. No cambiar dependencias. No cambiar `CARGA_MAX_*`.
- Los tests de aceptación se copian tal cual y no se debilitan.
- `verificacion.txt` y su espejo en `~/.local/state` son de **solo anexar**: nunca se borran, se mueven ni se
  reescriben, ni siquiera para «regenerar» evidencia. Una línea equivocada se deja y se agrega la correcta después.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, o algo del plan es imposible, escribe
  `bloqueo.md` en la carpeta del plan con el motivo y el error literal, y PARA.

## Docker permitido

Solo `docker exec` de `~/.local/state/portal-pest/pest.sh` a `hefesto-portal-app-mariadb`, para crear la base de test
del carril y leer su usuario de test. Nada más; nunca `docker` invocado directamente. La credencial nunca se imprime.

## Prohibiciones de entorno

- Prohibido `podman`, `nsenter`, mirar procesos ajenos, archivos de `~/.config`, claves de sops y variables
  `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET`. Prohibido editar a mano `verificacion.txt`.

## Régimen del 2-dic

En local solo tests de un archivo por `carga-segura` y Pint correctivo sobre lo tocado. Suite completa, PHPStan del
proyecto, Playwright y E2E: los cubre el CI del PR, que registra el arquitecto.

## Diagnóstico

(develop e6e485e; las líneas citadas no cambiaron desde c599f64)
- `app/Http/Middleware/RegistroPublicoHabilitado.php:21-37`: el único candado del registro es de DATOS
  (`TextosLegales::aprobados()`); su docblock (`:13-19`) y `config/legal.php:9-12` dicen que «no hay variable de
  entorno que lo abra». No existe ningún interruptor que lo **cierre** con los textos aprobados.
- El middleware protege `GET/POST /registro` (`routes/web.php:110-116`), el asistente (`routes/web.php:172`) y el
  Estudio nuevo, su alta y premium (`routes/app.php:135,140,145`). Cerrado responde 503 con
  `resources/views/cuenta/proximamente.blade.php`, que ya elige el texto según `$motivo` (`antibots`, `maquetas`).
- `phpunit.xml` fija el entorno de tests con `<env … force="true"/>` (`:41-62`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una condición más en un middleware existente.

## Tarea 1: `PORTAL_REGISTRO_ABIERTO` cierra el registro aunque los textos estén aprobados

Archivos: `config/legal.php`, `app/Http/Middleware/RegistroPublicoHabilitado.php`,
`resources/views/cuenta/proximamente.blade.php`, `.env.example`, `phpunit.xml` y
`tests/Feature/Legal/RegistroCerradoPorConfiguracionTest.php` (nuevo). Nada más.

Criterios:
- `config/legal.php` agrega `'registro_abierto' => filter_var(env('PORTAL_REGISTRO_ABIERTO', false), FILTER_VALIDATE_BOOL),`
  (no `(bool)`: con `no`, `off` o `0 ` daría `true`) con un comentario:
  la variable solo **cierra**; abrir exige además los textos aprobados en el panel (el candado de datos no cambia).
  El docblock de `config/legal.php` y el del middleware se ajustan para decir eso mismo.
- `RegistroPublicoHabilitado::handle()`: **primero** el candado de datos actual (sin cambios, mismo 503 y mismo texto
  «revisión legal»); **después**, si `config('legal.registro_abierto')` no es `true`, responde
  `response()->view('cuenta.proximamente', ['motivo' => 'registro_cerrado'], 503)`; después, el anti-bots como hoy.
- `proximamente.blade.php`: rama nueva para `registro_cerrado` con exactamente este texto:
  «El registro de cuentas y los pedidos nuevos todavía no están abiertos. Avisaremos en esta página cuando se abran.»
- `.env.example`: inmediatamente después de la última línea `ALERTAS_*` (`:289`), separada por una línea en blanco, un comentario de qué hace la variable (solo cierra;
  en producción `false` hasta la opinión del abogado) y la línea `PORTAL_REGISTRO_ABIERTO=false`.
- `phpunit.xml`: `<env name="PORTAL_REGISTRO_ABIERTO" value="true" force="true" verbatim="true"/>`, junto a `TURNSTILE_ENABLED`
  (`:41`), con el comentario «la suite prueba el registro abierto; los tests del cierre lo cierran con config()->set()», para que los tests existentes
  sigan probando el registro abierto; los tests nuevos lo cierran con `config()->set()`.

Test de aceptación: crear `tests/Feature/Legal/RegistroCerradoPorConfiguracionTest.php` **tal cual**:

```php
<?php

use App\Models\Consent;
use App\Models\User;
use App\Registry\FakeRegistryReader;
use App\Registry\RegistryReader;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Notification;

/**
 * Decisión de César (4-dic-2026): hasta la opinión del abogado, el registro público queda cerrado por
 * configuración (PORTAL_REGISTRO_ABIERTO, false por omisión) aunque los textos estén aprobados en el panel.
 * La variable solo cierra: abrir exige además el candado de datos (textos aprobados).
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    Notification::fake();
    config()->set('mfa.enabled', false);
    $this->app->instance(RegistryReader::class, new FakeRegistryReader);
});

function datosDelRegistroCerradoPorConfiguracion(): array
{
    return [
        'name' => 'Ana Pyme', 'email' => 'ana@ejemplo.cl',
        'password' => 'una-clave-larga-2026', 'password_confirmation' => 'una-clave-larga-2026',
    ];
}

it('por omisión el registro está cerrado', function () {
    $anterior = getenv('PORTAL_REGISTRO_ABIERTO');
    putenv('PORTAL_REGISTRO_ABIERTO');
    unset($_ENV['PORTAL_REGISTRO_ABIERTO'], $_SERVER['PORTAL_REGISTRO_ABIERTO']);

    try {
        $config = require base_path('config/legal.php');

        expect($config)->toHaveKey('registro_abierto')
            ->and($config['registro_abierto'])->toBeFalse();
    } finally {
        if ($anterior !== false) {
            putenv("PORTAL_REGISTRO_ABIERTO={$anterior}");
            $_ENV['PORTAL_REGISTRO_ABIERTO'] = $_SERVER['PORTAL_REGISTRO_ABIERTO'] = $anterior;
        }
    }
});

it('un valor que no es booleano válido («no») también deja el registro cerrado', function () {
    $anterior = getenv('PORTAL_REGISTRO_ABIERTO');
    putenv('PORTAL_REGISTRO_ABIERTO=no');
    $_ENV['PORTAL_REGISTRO_ABIERTO'] = $_SERVER['PORTAL_REGISTRO_ABIERTO'] = 'no';

    try {
        expect((require base_path('config/legal.php'))['registro_abierto'])->toBeFalse();
    } finally {
        if ($anterior !== false) {
            putenv("PORTAL_REGISTRO_ABIERTO={$anterior}");
            $_ENV['PORTAL_REGISTRO_ABIERTO'] = $_SERVER['PORTAL_REGISTRO_ABIERTO'] = $anterior;
        } else {
            putenv('PORTAL_REGISTRO_ABIERTO');
            unset($_ENV['PORTAL_REGISTRO_ABIERTO'], $_SERVER['PORTAL_REGISTRO_ABIERTO']);
        }
    }
});

it('cerrado por configuración, con los textos aprobados: 503 con el mensaje y no se crea la cuenta', function () {
    aprobarTextosLegales();
    config()->set('legal.registro_abierto', false);
    $cliente = User::factory()->create();

    $this->get(route('cuenta.registro'))
        ->assertStatus(503)
        ->assertSee('El registro de cuentas y los pedidos nuevos todavía no están abiertos.')
        ->assertDontSee('revisión legal');
    $this->post(route('cuenta.registrar'), datosDelRegistroCerradoPorConfiguracion())->assertStatus(503);
    $this->actingAs($cliente)->get(route('app.estudio.nuevo'))->assertStatus(503);
    auth()->logout();
    $this->get(route('sitio.portada'))->assertOk();

    expect(User::query()->where('email', 'ana@ejemplo.cl')->exists())->toBeFalse()
        ->and(Consent::query()->count())->toBe(0);
});

it('abierto por configuración y con los textos aprobados, el registro funciona', function () {
    aprobarTextosLegales();
    config()->set('legal.registro_abierto', true);

    $this->get(route('cuenta.registro'))->assertOk();
    $this->post(route('cuenta.registrar'), datosDelRegistroCerradoPorConfiguracion())->assertRedirect(route('cuenta.revisa-correo'));

    expect(User::query()->where('email', 'ana@ejemplo.cl')->exists())->toBeTrue();
});

it('la variable no abre nada sin los textos aprobados: manda el candado de datos', function () {
    documentoLegal('tos', aprobado: false);
    documentoLegal('privacy');
    documentoLegal('logo_notice');
    config()->set('legal.registro_abierto', true);

    $this->get(route('cuenta.registro'))->assertStatus(503)->assertSee('revisión legal');
    $this->post(route('cuenta.registrar'), datosDelRegistroCerradoPorConfiguracion())->assertStatus(503);

    expect(User::query()->where('email', 'ana@ejemplo.cl')->exists())->toBeFalse();
});

it('la plantilla de entorno deja el registro cerrado', function () {
    expect((string) file_get_contents(base_path('.env.example')))->toMatch('/^PORTAL_REGISTRO_ABIERTO=false$/m');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh portal-registro-cerrado 1 --rojo '<PEST tests/Feature/Legal/RegistroCerradoPorConfiguracionTest.php>'`.
- Verde: `bash $S/verificar.sh portal-registro-cerrado 1 '<PEST tests/Feature/Legal/RegistroCerradoPorConfiguracionTest.php>'` → 0.
- Regresión, cada una con su línea → 0: `<PEST tests/Feature/Legal/TextosLegalesTest.php>`,
  `<PEST tests/Feature/Auth/RegistroTest.php>`, `<PEST tests/Feature/Antibots/InterruptoresDeSeguridadTest.php>` y
  `<PEST tests/Feature/ConfiguracionPresenteTest.php>`.
- Sin funciones globales duplicadas en los tests: `bash $S/verificar.sh portal-registro-cerrado 1 'bash .superpowers/minimax/portal-registro-cerrado/chk.sh'` → 0.
- `bash $S/verificar.sh portal-registro-cerrado 1 './vendor/bin/pint --format agent config/legal.php app/Http/Middleware/RegistroPublicoHabilitado.php tests/Feature/Legal/RegistroCerradoPorConfiguracionTest.php'` → 0, antes del commit.
- Commit con `--only --` los seis archivos (el test nuevo con `git add` previo solo de ese archivo).

## Verificación final

- `bash $S/verificar.sh portal-registro-cerrado final '~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .'` → 0 y
  `bash $S/verificar.sh portal-registro-cerrado final '~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .'` → 0.
- `git status --porcelain` sin cambios versionados. El arquitecto abre el PR y registra el CI con `ci-github.sh`.

## Fuera de alcance

- Cambiar el candado de datos, `TextosLegales`, el panel o los textos legales. El `.env` real de producción: lo fija
  el coordinador en el despliegue (`PORTAL_REGISTRO_ABIERTO=false`).

## Crítica del plan (4-dic)

Crítica de Opus como último recurso (Codex sin cuota hasta las 15:49, Copilot con 402, Gemini fuera): «CRITICA:
OBJECIONES», 4 objeciones, todas incorporadas: nombre de la función global (chocaba con `RegistroTest.php:22`),
`filter_var` en vez de `(bool)` con su test, `verbatim="true"` en `phpunit.xml` y la ubicación exacta en
`.env.example`. Se re-sella con `ARQ_CRITICA_PLAN=0`.

PLAN_LISTO
