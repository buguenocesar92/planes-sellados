# Plan: los topes de IA aguantan pedidos simultáneos (pruebas faltantes §3b, carril 10) (r3)

## Ronda r4 (pausa 6-dic: plan para la sesión `claude-switch minimax`)

La r3 quedó con un rojo por los colores ANSI de pest.sh y otro cortado en la cola. Esta ronda la ejecuta otra sesión desde cero. **Regla de las rondas anteriores:** nunca envolver `verificar.sh`
en `timeout` ni mandarlo a segundo plano. Cada llamada usa el tiempo máximo de la herramienta (3600000 ms) y se
espera a que termine, aunque `carga-segura` tarde en dar cupo. En el lanzador headless, exportar
`BASH_DEFAULT_TIMEOUT_MS=3600000 BASH_MAX_TIMEOUT_MS=3600000`. Zona sensible: **sí (constructor: sonnet o Codex; revisa otra casa)**.
Todos los comandos `pest.sh` de rojo y verde llevan `--colors=never` como último argumento de `pest.sh` (después del archivo de test), para que los `grep` del plan reconozcan el resumen. Es una revisión a posteriori sin cambios de código: rojo T1 en detached 6cf97dc; rojo T2 restaurando `app/Support/Seguridad/ArranqueDeProduccion.php` desde c599f64 (y de vuelta a d0aa484); verdes y final en d0aa484 con `ci-github.sh --repo Hefesto-spa/hefesto-portal --sha d0aa4840f0a21bdab08ea048e026145b90527dbd --intervalo 120`.

## Ronda r3 (revisión a posteriori)

#48 se fusionó el 6-dic 02:11Z sin revisión de otra casa (lo construyó sonnet). Esta ronda rehace la evidencia desde cero sobre la cabeza fusionada d0aa484 para que la revise Copilot (cuenta 2). La evidencia del r2 no cuenta (sin espejo).

Crítica externa del plan: ya hecha en r2 (Opus, 1-dic); en r3 se sella con ARQ_CRITICA_PLAN=0 porque el contenido no cambia.

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-tope-ia` · rama
`feature/tope-ia-concurrencia`, creada desde `origin/develop` (7d02937). Viene de la spec
`docs/superpowers/specs/2026-12-01-pruebas-faltantes-design.md` (worktree `hefesto-spec-pruebas-faltantes`),
riesgo #12 y §3.1 «`tope-ia-concurrencia`»: «un candado retenido por otro proceso termina en rechazo, no en gasto» y
«un test de arranque exige un store de candados compartido (`redis` o `database`) cuando el tope está activo».

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leer `.env` ni `.env.*`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni
  `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`** ni ninguna otra
  variable de carga-segura: si la cola no avanza, espera.
- No uses `make test` ni `tools/dev/test-aislado.sh`. Los tests corren con
  `~/.local/state/portal-tope-ia/pest.sh [args de pest]` (ver la excepción en «Prohibiciones de entorno»).
- No cambies dependencias.
- Los tests de aceptación se copian tal cual. Solo se permite pasarles `./vendor/bin/pint <archivo>` (formato, sin
  tocar aserciones).
- **No toques** `app/Asistente/ResponderPregunta.php`, `app/Asistente/Chat/ResponderEnElChat.php`,
  `app/Http/Requests/Asistente/ConsultaFaqRequest.php` ni `app/Asistente/RespuestasFijas.php`: los está cambiando la
  rama `feature/asistente-minimizacion` y hay otro carril planificado sobre el asistente (`asistente-sin-bloqueo`).
- **No toques producción, el servidor ni `docker-compose.prod.yml`.** Lo que hay que confirmar en producción está en
  «Pasos de despliegue» y lo hace el operador, no tú.


## Ronda r2 (por qué existe)

r2 de `tope-ia-concurrencia`. En la r1 quedó un bloque `VERIFICAR inicio` sin su `fin`: la herramienta Bash del constructor headless cortaba
los comandos a los 10 minutos y `verificar.sh` esperaba más que eso su turno en `carga-segura` (causa raíz confirmada por
tooling el 2-dic; ahora los lanzadores exportan `BASH_DEFAULT_TIMEOUT_MS=3600000`). Por la regla de solo anexar, ese archivo
no se toca y el carril sigue aquí.
- El trabajo ya hecho está en los commits de la rama: revisa `git log` y consérvalo. Termina lo que falte del plan.
- La evidencia va **desde cero** en `.superpowers/minimax/tope-ia-concurrencia-r4/verificacion.txt`: registra con `verificar.sh tope-ia-concurrencia-r4 <N> '<comando>'`
  el verde de archivo único de **cada** tarea (y el rojo de las tareas que aún no tengan código), `./vendor/bin/pint --test`
  (o `npm run check` en repos Node) como `final`, y los dos escáneres como `final`: `~/bin/carga-segura escaner-fuzzer -- red-team-fuzzer .`
  y `~/bin/carga-segura escaner-patrones -- universal-pattern-detector --with-semgrep .`.
- El CI del PR (verde de las tareas con suites y final) lo registra el arquitecto.

## Docker permitido

Solo el `docker exec` interno de `~/.local/state/portal-tope-ia/pest.sh` hacia la base de pruebas propia del portal.
Nada más; nunca `docker` invocado directamente. La credencial nunca se imprime.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- **Única excepción autorizada:** `~/.local/state/portal-tope-ia/pest.sh` es el motor de pruebas fijo del arquitecto.
  Por dentro hace `docker exec` hacia la base de pruebas propia del portal; esa es la única invocación de docker
  permitida en este carril y ocurre solo a través del script. Lo ejecutas tal cual, como aparece en los comandos de
  este plan. **No lo abras, no leas sus variables, no copies ni reproduzcas sus comandos fuera del script** (ni un
  `docker exec` propio, ni sus credenciales, ni su contenedor) y no lo modifiques.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Régimen del 2-dic: qué se verifica en local y qué en GitHub (manda sobre cualquier comando de abajo)

Orden de César (2-dic 02:30), retransmitida por el coordinador: en el Xeon no hay carga, solo construcción de código.
La verificación pesada la hace el CI del PR en GitHub. Por eso:
- **En local** corres solo: los tests de **un archivo** (`pest.sh tests/.../Archivo.php`, con o sin `--filter`), el rojo y el
  verde de cada tarea, y `./vendor/bin/pint --test` (o `npm run check` en repos Node). Siempre por `carga-segura`.
- **No corres en local** (aunque el plan los liste más abajo): suites por carpeta, la suite completa, `phpstan`,
  `npm run build`, `npm ci`, Playwright ni E2E. Quedan retirados de las tareas y los cubre el CI del PR.
- Cada tarea necesita al menos su verde de archivo único registrado con `verificar.sh <slug> <N>`.
- La verificación final la registra el arquitecto, no tú: abre el PR borrador a `develop` y corre
  `verificar.sh <slug> final 'gh pr checks <N> --watch --interval 300 --fail-fast -R buguenocesar92/<repo>'`.
- Si un test de archivo único falla por algo ajeno al cambio, lo anotas en `bloqueo.md` y **sigues con la tarea
  siguiente**; no te detienes. El CI decide.

## Diagnóstico

Hay tres topes de gasto de IA en el portal y los tres toman un `Cache::lock` del store **por defecto**, con un TTL
literal de 15 segundos (no hay constante: `Cache::lock(self::CANDADO, 15)`):

- Asistente: `App\Asistente\CostGuard::reservar()` (`app/Asistente/CostGuard.php:81-126`), candado
  `asistente:costo` (`:40`, `:92`). Además del candado, comprueba y suma con las filas de
  `assistant_spend_monthly` bloqueadas (`lockForUpdate`, `:215-231`) dentro de `DB::transaction` (`:93`): este tope
  ya es atómico en la base aunque el candado no se comparta.
- Logos: `App\Services\Logo\CostGuard::reservar()` (`app/Services/Logo/CostGuard.php:43-97`), candado `logo:costo`
  (`:35`, `:45`). La comprobación es un `SUM` (`:118-124`) seguido de un `create` (`:76`): **sin candado compartido,
  dos procesos pasan los dos bajo el tope**.
- Maquetas: `App\Maquetas\TopeDeGastoDeMaquetas::reservar()` (`app/Maquetas/TopeDeGastoDeMaquetas.php:26-45`),
  candado `maquetas:costo` (`:24`, `:28`). Mismo esquema: `SUM` (`:50-56`) y la fila la escribe `$registrar` dentro
  del candado (`app/Maquetas/GeneracionDeMaquetas.php:48-60`). **Mismo riesgo que logos.**

Quién convierte «candado ocupado» (`LockTimeoutException`) en rechazo, hoy:
- `ResponderPregunta` (`app/Asistente/ResponderPregunta.php:97-101`) → `AssistantQuery::TOPE`.
- `MarcaController` (`app/Http/Controllers/App/MarcaController.php:287-288`) → vuelve a `app.marca` con error.
- `MaquetasController::subir()` (`app/Http/Controllers/App/MaquetasController.php:159-174`) → devuelve el cupo, borra
  la imagen y la maqueta y responde un error de validación en `imagen`.

Lo que falta:
- La única prueba de «candado ocupado» es la de logos por HTTP (`tests/Feature/App/GenerarLogoTest.php:278-291`), y
  usa el store `array` del proceso de pruebas (`phpunit.xml:26`, `CACHE_STORE=array`): no prueba lo que vería
  **otro** proceso. El asistente y las maquetas no tienen ninguna prueba de candado ocupado, ninguna prueba cubre
  «dos consumos con el gasto a una unidad del tope» y ninguna prueba que un candado vencido de un proceso muerto deje
  de bloquear.
- El portal no tiene `config/cache.php`: vale el del framework, `'default' => env('CACHE_STORE', 'database')`. En
  producción `docker-compose.prod.yml:49-60` no fija `CACHE_STORE`; si el `ISLA_ENV_FILE` lo pusiera en `array` o
  `file`, cada worker de Octane (y cada réplica, si se escala) tendría su propio candado y los topes de logos y
  maquetas dejarían de proteger. Lo que importa es que el candado se comparta entre los workers de Octane y entre
  réplicas, que es donde ocurren las reservas (peticiones HTTP); la cola no es el punto.
- Tampoco basta mirar el driver del store. `DatabaseLock` toma el candado en
  `lock_connection ?? connection ?? database.default` (`vendor/laravel/framework/src/Illuminate/Cache/CacheManager.php:214`);
  si esa conexión es `sqlite`, el archivo es local al contenedor y tampoco se comparte entre réplicas. Con `redis`,
  el candado va a `database.redis.{lock_connection ?? connection ?? 'default'}` (`CacheManager.php:361-371`); si esa
  conexión no está declarada, el candado no tiene dónde tomarse.
- `ArranqueDeProduccion::problemas()` (`app/Support/Seguridad/ArranqueDeProduccion.php:39-91`) no revisa nada de esto,
  y `comprobar()` (`:125-137`, llamado en `app/Providers/AppServiceProvider.php:191`) es donde la aplicación se niega
  a arrancar.
- Cuatro pruebas existentes esperan `ArranqueDeProduccion::problemas(true) === []` con una configuración de
  producción sana, y corren con `CACHE_STORE=array`; al agregar la regla tienen que declarar el store, igual que se
  hizo al agregar el registro:
  - `tests/Feature/Seguridad/HerenciaDelScaffoldTest.php:90-104` (`configuracionDeProduccionSana()`);
  - `tests/Feature/N8n/RespuestaDeN8nConfiableTest.php:233` y `:256`;
  - `tests/Feature/Maquetas/CookiesFueraDelHostDeMaquetasTest.php:78`.
- Una prueba negativa quedaría cegada por la regla nueva: `tests/Feature/N8n/RespuestaDeN8nConfiableTest.php:302`
  espera `problemas(true)` distinto de `[]` con una URL de n8n mala; con `CACHE_STORE=array` el problema del candado
  la haría pasar aunque la regla de n8n se rompiera. Tiene que fijar el store y exigir el mensaje de
  `N8N_INTERNAL_URL`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son pruebas y una regla más en una lista de comprobaciones que ya
  existe (`ArranqueDeProduccion`). Un patrón no agregaría nada.

## Tarea 1: un candado tomado por otro proceso termina en rechazo, no en gasto

Solo pruebas: el comportamiento ya existe y esta tarea lo fija con el mecanismo real (candado en `cache_locks` de la
base, que es lo que ve otro worker). El rojo demuestra que las pruebas detectan un store de candados que no se
comparte: con `TOPES_STORE_DE_PRUEBA=array` el guardián toma su candado en la memoria del proceso, no ve el del otro
proceso y gasta.

### Test de aceptación (archivo nuevo `tests/Feature/Topes/CandadoDeLosTopesDeIaTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

use App\Asistente\CostGuard as GuardiaDelAsistente;
use App\Asistente\TopeAlcanzado as TopeDelAsistenteAlcanzado;
use App\Maquetas\CupoDeSubidas;
use App\Maquetas\TopeDeGastoDeMaquetas;
use App\Models\Consent;
use App\Models\LogoGeneration;
use App\Models\Mockup;
use App\Models\MockupGeneration;
use App\Models\Prospect;
use App\Models\User;
use App\Registry\TenantContext;
use App\Services\Anonimizador\Anonimizador;
use App\Services\Anonimizador\FakeAnonimizador;
use App\Services\Logo\CostGuard as GuardiaDeLogos;
use App\Services\Logo\TopeAlcanzado as TopeDeLogosAlcanzado;
use App\Services\Uploads\AlmacenDeSubidas;
use Illuminate\Contracts\Cache\Lock;
use Illuminate\Contracts\Cache\LockTimeoutException;
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Bus;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;
use Laravel\Pennant\Feature;

/*
 * Topes de gasto de IA bajo concurrencia (pruebas faltantes §3.1, riesgo #12).
 *
 * «Otro proceso» es otro worker de Octane u otra réplica: toma el candado en el
 * store compartido (`database`, tabla `cache_locks`) y lo deja tomado. Quien llega
 * después tiene que rendirse sin gastar, y al soltarse el candado tiene que volver
 * a contar con lo que el otro reservó. Un candado vencido de un proceso muerto no
 * puede bloquear el tope para siempre.
 *
 * TOPES_STORE_DE_PRUEBA=array simula un store que NO se comparte entre procesos:
 * con él estas pruebas tienen que fallar (es el rojo de la tarea).
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    $store = getenv('TOPES_STORE_DE_PRUEBA');
    config()->set('cache.default', is_string($store) && $store !== '' ? $store : 'database');
    config()->set('asistente.segundos_de_espera_del_candado', 0);
    config()->set('logo.segundos_de_espera_del_candado', 0);
    config()->set('maquetas.segundos_de_espera_del_candado', 0);

    config()->set('logo.tandas_gratis', 3);
    config()->set('logo.variantes_por_tanda', 4);
    config()->set('logo.costo_por_imagen_usd', 0.08);
    config()->set('logo.tope_mensual_usd', 20.0);
    config()->set('logo.tope_diario_usd', 1000.0);

    config()->set('maquetas.tope_mensual_usd', 20.0);

    Feature::activate('asistente-ia');
    config()->set('asistente.apagado', false);
    config()->set('asistente.max_tokens', 400);
    config()->set('asistente.tope_mensual_global_usd', 30.0);
    config()->set('asistente.tope_diario_global_usd', 1000.0);
    config()->set('asistente.modelos.modelo-de-prueba', ['entrada_usd_mtok' => 1.0, 'salida_usd_mtok' => 5.0, 'temperatura' => 0.2]);
});

/** Otro proceso toma el candado en el store compartido y lo deja tomado. */
function candadoTomadoPorOtroProceso(string $nombre): Lock
{
    $candado = Cache::store('database')->lock($nombre, 15, 'otro-proceso');
    expect($candado->get())->toBeTrue();

    return $candado;
}

/** Un proceso murió con el candado tomado: la fila quedó en `cache_locks`, ya vencida. */
function candadoVencidoDeUnProcesoMuerto(string $nombre): string
{
    $clave = Cache::store('database')->getStore()->getPrefix().$nombre;
    DB::table('cache_locks')->insert(['key' => $clave, 'owner' => 'muerto', 'expiration' => now()->timestamp - 1]);

    return $clave;
}

/**
 * Corre la reserva y devuelve cuántos segundos de vida tenía el candado del tope
 * mientras la reserva estaba adentro (la fila de su dueño real en `cache_locks`,
 * no la del proceso muerto), o null si nunca apareció.
 */
function segundosDeVidaDelCandadoDuranteLaReserva(string $nombre, callable $reservar): ?int
{
    $clave = Cache::store('database')->getStore()->getPrefix().$nombre;
    $vida = null;

    DB::listen(function (QueryExecuted $consulta) use ($clave, &$vida): void {
        if ($vida !== null || str_contains($consulta->sql, 'cache_locks')) {
            return;
        }

        $vence = DB::table('cache_locks')->where('key', $clave)->where('owner', '!=', 'muerto')->value('expiration');

        if ($vence !== null) {
            $vida = (int) $vence - now()->timestamp;
        }
    });

    $reservar();

    return $vida;
}

it('el candado del otro proceso queda en la base compartida, no en la memoria del proceso', function () {
    $candado = candadoTomadoPorOtroProceso('logo:costo');

    try {
        expect(DB::table('cache_locks')->where('owner', 'otro-proceso')->count())->toBe(1);
    } finally {
        $candado->release();
    }
});

it('logos: con el candado tomado por otro proceso se rechaza sin reservar gasto', function () {
    $contexto = new TenantContext(UUID_DEMOINTERNO, (int) User::factory()->create()->id);
    $candado = candadoTomadoPorOtroProceso('logo:costo');

    try {
        expect(fn () => app(GuardiaDeLogos::class)->reservar($contexto, 'fake', 0))
            ->toThrow(LockTimeoutException::class);
        expect(LogoGeneration::query()->count())->toBe(0);
    } finally {
        $candado->release();
    }

    // Suelto el candado, el mismo pedido pasa: el rechazo fue por el candado, no por el tope.
    expect(app(GuardiaDeLogos::class)->reservar($contexto, 'fake', 0)->status)->toBe(LogoGeneration::PENDIENTE);
});

it('logos: al soltarse el candado se cuenta lo que el otro reservó', function () {
    config()->set('logo.tope_mensual_usd', 0.64);
    $guardia = app(GuardiaDeLogos::class);
    $guardia->reservar(new TenantContext(UUID_DEMOINTERNO, (int) User::factory()->create()->id), 'fake', 0); // 0,32
    $otro = new TenantContext(UUID_OTRO_TENANT, (int) User::factory()->create()->id);

    $candado = candadoTomadoPorOtroProceso('logo:costo');

    try {
        // B llega mientras A (el otro proceso) está adentro: se rinde sin gastar.
        expect(fn () => $guardia->reservar($otro, 'fake', 0))->toThrow(LockTimeoutException::class);

        // A, dentro del candado, reserva la última tanda que cabía.
        LogoGeneration::query()->create([
            'uuid' => (string) Str::uuid(),
            'tenant_uuid' => UUID_OTRO_TENANT,
            'user_id' => User::factory()->create()->id,
            'provider' => 'fake',
            'status' => LogoGeneration::PENDIENTE,
            'variants' => 4,
            'estimated_cost_usd' => 0.32,
            'is_extra' => false,
            'name_included' => false,
        ]);
    } finally {
        $candado->release();
    }

    // B reintenta: ahora cuenta lo que A reservó y el tope lo corta.
    expect(fn () => $guardia->reservar($otro, 'fake', 0))->toThrow(TopeDeLogosAlcanzado::class);
    expect(LogoGeneration::query()->count())->toBe(2)
        ->and((float) LogoGeneration::query()->sum('estimated_cost_usd'))->toBe(0.64);
});

it('logos: un candado vencido de un proceso muerto no bloquea el tope y el candado vive poco', function () {
    $contexto = new TenantContext(UUID_DEMOINTERNO, (int) User::factory()->create()->id);
    $clave = candadoVencidoDeUnProcesoMuerto('logo:costo');

    $vida = segundosDeVidaDelCandadoDuranteLaReserva('logo:costo', function () use ($contexto): void {
        expect(app(GuardiaDeLogos::class)->reservar($contexto, 'fake', 0)->status)->toBe(LogoGeneration::PENDIENTE);
    });

    // Si el proceso muere adentro, el tope se libera solo en menos de un minuto.
    expect($vida)->toBeGreaterThan(0)->toBeLessThanOrEqual(60)
        ->and(DB::table('cache_locks')->where('key', $clave)->count())->toBe(0);
});

it('asistente: con el candado tomado por otro proceso se rechaza sin reservar gasto', function () {
    $candado = candadoTomadoPorOtroProceso('asistente:costo');

    try {
        expect(fn () => app(GuardiaDelAsistente::class)->reservar('modelo-de-prueba', 2000, null))
            ->toThrow(LockTimeoutException::class);
        expect(DB::table('assistant_spend_monthly')->count())->toBe(0);
    } finally {
        $candado->release();
    }

    // 2000 × 1 USD/MTok + 400 × 5 USD/MTok = 0,004 USD.
    expect(app(GuardiaDelAsistente::class)->reservar('modelo-de-prueba', 2000, null)->costoReservado)
        ->toEqualWithDelta(0.004, 1e-9);
});

it('asistente: al soltarse el candado se cuenta lo que el otro reservó', function () {
    DB::table('assistant_spend_monthly')->insert([
        'month' => now()->format('Y-m'), 'scope' => GuardiaDelAsistente::GLOBAL, 'spent_usd' => 29.99,
        'created_at' => now(), 'updated_at' => now(),
    ]);

    $candado = candadoTomadoPorOtroProceso('asistente:costo');

    try {
        // Sin el otro proceso esta consulta cabría (29,99 + 0,004 ≤ 30): se rinde por el candado.
        expect(fn () => app(GuardiaDelAsistente::class)->reservar('modelo-de-prueba', 2000, null))
            ->toThrow(LockTimeoutException::class);

        // El otro proceso, adentro, reserva su máximo.
        DB::table('assistant_spend_monthly')
            ->where('month', now()->format('Y-m'))->where('scope', GuardiaDelAsistente::GLOBAL)
            ->update(['spent_usd' => 29.998]);
    } finally {
        $candado->release();
    }

    expect(fn () => app(GuardiaDelAsistente::class)->reservar('modelo-de-prueba', 2000, null))
        ->toThrow(TopeDelAsistenteAlcanzado::class);
    expect((float) DB::table('assistant_spend_monthly')
        ->where('month', now()->format('Y-m'))->where('scope', GuardiaDelAsistente::GLOBAL)
        ->value('spent_usd'))->toBe(29.998);
});

it('asistente: un candado vencido de un proceso muerto no bloquea el tope y el candado vive poco', function () {
    $clave = candadoVencidoDeUnProcesoMuerto('asistente:costo');

    $vida = segundosDeVidaDelCandadoDuranteLaReserva('asistente:costo', function (): void {
        expect(app(GuardiaDelAsistente::class)->reservar('modelo-de-prueba', 2000, null)->costoReservado)
            ->toEqualWithDelta(0.004, 1e-9);
    });

    expect($vida)->toBeGreaterThan(0)->toBeLessThanOrEqual(60)
        ->and(DB::table('cache_locks')->where('key', $clave)->count())->toBe(0);
});

it('maquetas: con el candado tomado por otro proceso no se registra la generación', function () {
    $registrada = false;
    $registrar = function () use (&$registrada): bool {
        $registrada = true;

        return true;
    };

    $candado = candadoTomadoPorOtroProceso('maquetas:costo');

    try {
        expect(fn () => app(TopeDeGastoDeMaquetas::class)->reservar(0.5, $registrar))
            ->toThrow(LockTimeoutException::class);
    } finally {
        $candado->release();
    }

    expect($registrada)->toBeFalse()
        ->and(app(TopeDeGastoDeMaquetas::class)->reservar(0.5, fn (): string => 'registrada'))->toBe('registrada');
});

it('maquetas: un candado vencido de un proceso muerto no bloquea el tope y el candado vive poco', function () {
    $clave = candadoVencidoDeUnProcesoMuerto('maquetas:costo');

    $vida = segundosDeVidaDelCandadoDuranteLaReserva('maquetas:costo', function (): void {
        expect(app(TopeDeGastoDeMaquetas::class)->reservar(0.5, fn (): string => 'registrada'))->toBe('registrada');
    });

    expect($vida)->toBeGreaterThan(0)->toBeLessThanOrEqual(60)
        ->and(DB::table('cache_locks')->where('key', $clave)->count())->toBe(0);
});

it('maquetas: una subida con el candado del tope tomado se rechaza, no despacha la generación y deshace todo', function () {
    config()->set('mfa.enabled', false);
    abrirCandadoDeMaquetas();
    Feature::activate('maquetas');
    Storage::fake(AlmacenDeSubidas::DISCO);
    config()->set('maquetas.proveedor', 'anthropic');
    config()->set('maquetas.anthropic.clave', 'clave-de-pruebas-que-no-existe');
    app()->instance(Anonimizador::class, new FakeAnonimizador);
    Http::fake();
    Bus::fake();

    $usuario = User::factory()->create();
    Consent::registrar($usuario, 'mockup_notice', '127.0.0.1', 'pruebas', Prospect::deUsuario($usuario));
    $cupoAntes = app(CupoDeSubidas::class)->restantesHoy($usuario, '127.0.0.1');

    $gd = imagecreatetruecolor(320, 200);
    imagefill($gd, 0, 0, (int) imagecolorallocate($gd, 200, 40, 40));
    ob_start();
    imagepng($gd);
    $png = (string) ob_get_clean();

    $candado = candadoTomadoPorOtroProceso('maquetas:costo');

    try {
        $this->actingAs($usuario)
            ->post(route('app.maquetas.subir'), ['imagen' => UploadedFile::fake()->createWithContent('ref.png', $png)])
            ->assertSessionHasErrors(['imagen' => 'Hay muchos pedidos en este momento. Vuelve a intentarlo en unos segundos.']);
    } finally {
        $candado->release();
    }

    // La aserción que manda es la del Bus: la generación (que es la que llamaría a la API) no se despachó.
    Bus::assertNothingDispatched();
    // Documental: con Bus::fake el job no corre, así que esto solo deja constancia de que la subida
    // misma no llama a ninguna API por fuera del job. Http::fake() queda como red de seguridad.
    Http::assertNothingSent();
    expect(Mockup::query()->count())->toBe(0)
        ->and(MockupGeneration::query()->count())->toBe(0)
        ->and(Storage::disk(AlmacenDeSubidas::DISCO)->allFiles())->toBe([])
        ->and(app(CupoDeSubidas::class)->restantesHoy($usuario, '127.0.0.1'))->toBe($cupoAntes);
});
```

Son 10 pruebas. Con el store compartido (`database`) pasan las 10. Con `TOPES_STORE_DE_PRUEBA=array` pasa solo la
primera (toma el candado directo en `Cache::store('database')`) y fallan las otras 9: las de rechazo y «al soltarse»
porque no se lanza `LockTimeoutException`, y las de candado vencido porque la fila del muerto sigue ahí y no aparece
ninguna fila del dueño real (vida `null`).

### Cambio

1. Crear `tests/Feature/Topes/CandadoDeLosTopesDeIaTest.php` con el contenido de arriba, tal cual.
2. **Esta tarea no cambia nada en `app/`.** Si alguna prueba falla con el store compartido (`database`), es un
   hallazgo, no algo que ajustar: no toques la prueba ni `app/`, escribe `bloqueo.md` con el nombre de la prueba,
   la salida del fallo y tu lectura de la causa, y detente. Cualquier corrección en un guardián
   (`app/Services/Logo/CostGuard.php`, `app/Maquetas/TopeDeGastoDeMaquetas.php` o `app/Asistente/CostGuard.php`)
   va en un plan aparte que escribe el arquitecto.
3. Si `candadoTomadoPorOtroProceso`, `candadoVencidoDeUnProcesoMuerto` o
   `segundosDeVidaDelCandadoDuranteLaReserva` chocan con otra función global de la suite («Cannot redeclare»),
   renómbrala en este archivo y en ningún otro lado.

### Verificación (en este orden: primero el verde, después el rojo)

El verde va primero para descartar un rojo por la razón equivocada (base caída, migración faltante, error de
sintaxis): si el verde no pasa, no corras el rojo y vuelve al paso 2 del cambio.

1. Verde, por `bash $S/verificar.sh tope-ia-concurrencia-r4 1 '<comando>'`:
   - `~/bin/carga-segura portal-tope-ia-pest -- ~/.local/state/portal-tope-ia/pest.sh tests/Feature/Topes/CandadoDeLosTopesDeIaTest.php` → 0.
   - `~/bin/carga-segura portal-tope-ia-pest -- ~/.local/state/portal-tope-ia/pest.sh tests/Unit/Logo tests/Unit/Asistente tests/Feature/App/GenerarLogoTest.php tests/Feature/Maquetas` → 0.
2. Rojo (store que no se comparte entre procesos). El comando sale **1 solo si** pest falla, la salida nombra
   `LockTimeoutException` y el resumen dice exactamente 9 fallidas y 1 pasada; en cualquier otro caso imprime
   `ROJO POR OTRA RAZON` y sale 0, y `--rojo` lo rechaza:
   ```
   bash $S/verificar.sh tope-ia-concurrencia-r4 1 --rojo 'out=$(~/bin/carga-segura portal-tope-ia-pest -- env TOPES_STORE_DE_PRUEBA=array ~/.local/state/portal-tope-ia/pest.sh tests/Feature/Topes/CandadoDeLosTopesDeIaTest.php 2>&1); rc=$?; printf "%s\n" "$out"; if [ "$rc" -ne 0 ] && printf "%s" "$out" | grep -q LockTimeoutException && printf "%s" "$out" | grep -Eq "9 failed, 1 passed"; then exit 1; fi; echo "ROJO POR OTRA RAZON (rc=$rc)"; exit 0'
   ```

## Tarea 2: en producción, sin un store de candados compartido no arranca

### Test de aceptación (archivo nuevo `tests/Feature/Arranque/CandadoCompartidoDeLosTopesTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

use App\Support\Seguridad\ArranqueDeProduccion;

/*
 * Los topes de logos y maquetas sólo son atómicos si su `Cache::lock` se comparte
 * entre los workers de Octane y entre réplicas. Con `array` o `file` cada proceso
 * tiene su propio candado; con `database` sobre una conexión sqlite el archivo es
 * local al contenedor; con `redis` sin la conexión declarada no hay dónde tomarlo.
 * En producción, con un tope de IA activo, la aplicación no arranca así
 * (pruebas faltantes §3.1).
 */

/** @return list<string> */
function problemasDelCandadoDeTopes(bool $enProduccion = true): array
{
    return array_values(array_filter(
        ArranqueDeProduccion::problemas($enProduccion),
        static fn (string $problema): bool => str_starts_with($problema, 'CACHE_STORE'),
    ));
}

function mensajeDelCandadoDeTopes(string $driver): string
{
    return 'CACHE_STORE tiene que apuntar a un store compartido y aprobado (redis o database) en producción mientras '
        ."haya un tope de IA activo: con «{$driver}» el candado del tope no se comparte entre los workers de Octane ni "
        .'entre réplicas, y dos pedidos simultáneos podrían pasar ambos bajo el tope.';
}

function mensajeDeConexionDeCandadosNoCompartida(string $conexion, string $driver): string
{
    return "CACHE_STORE usa database, pero sus candados van a la conexión «{$conexion}» ({$driver}): tiene que ser una "
        .'base compartida por los workers de Octane y las réplicas (no sqlite ni una conexión inexistente), o el tope '
        .'de IA deja de ser atómico.';
}

function mensajeDeRedisSinConexionDeCandados(string $conexion): string
{
    return "CACHE_STORE usa redis, pero la conexión de candados «{$conexion}» no está declarada en database.redis: el "
        .'candado del tope de IA no tendría dónde tomarse.';
}

beforeEach(function () {
    config()->set('asistente.tope_mensual_global_usd', 30.0);
    config()->set('asistente.tope_mensual_tenant_usd', 5.0);
    config()->set('logo.tope_mensual_usd', 20.0);
    config()->set('maquetas.tope_mensual_usd', 20.0);

    // Punto de partida fijo, sin depender del entorno de la suite: candados de
    // `database` en la conexión por defecto, que es una base compartida.
    config()->set('database.default', 'mariadb');
    config()->set('cache.stores.database.connection', null);
    config()->set('cache.stores.database.lock_connection', null);
    config()->set('cache.stores.redis.connection', 'cache');
    config()->set('cache.stores.redis.lock_connection', 'default');
});

it('con un store que no se comparte entre procesos, producción no arranca', function (string $store) {
    config()->set('cache.default', $store);

    expect(problemasDelCandadoDeTopes())->toBe([mensajeDelCandadoDeTopes($store)]);
})->with(['array', 'file']);

it('con redis o database el candado se comparte y no hay problema', function (string $store) {
    config()->set('cache.default', $store);

    expect(problemasDelCandadoDeTopes())->toBe([]);
})->with(['redis', 'database']);

it('mira el driver del store, no su nombre', function () {
    config()->set('cache.stores.candados-locales', ['driver' => 'array', 'serialize' => false]);
    config()->set('cache.default', 'candados-locales');

    expect(problemasDelCandadoDeTopes())->toBe([mensajeDelCandadoDeTopes('array')]);
});

it('con database, los candados tienen que ir a una base compartida', function (?string $conexion, ?string $candados, string $resuelta, string $driver) {
    config()->set('cache.default', 'database');
    config()->set('cache.stores.database.connection', $conexion);
    config()->set('cache.stores.database.lock_connection', $candados);

    expect(problemasDelCandadoDeTopes())->toBe([mensajeDeConexionDeCandadosNoCompartida($resuelta, $driver)]);
})->with([
    'database con lock_connection sqlite' => [null, 'sqlite', 'sqlite', 'sqlite'],
    'database con lock_connection inexistente' => [null, 'no-existe', 'no-existe', 'no existe'],
    'database con connection sqlite y sin lock_connection' => ['sqlite', null, 'sqlite', 'sqlite'],
]);

it('con database, lock_connection manda sobre connection', function () {
    config()->set('cache.default', 'database');
    config()->set('cache.stores.database.connection', 'sqlite');
    config()->set('cache.stores.database.lock_connection', 'mariadb');

    expect(problemasDelCandadoDeTopes())->toBe([]);
});

it('con redis, la conexión de candados tiene que estar declarada', function () {
    config()->set('cache.default', 'redis');
    config()->set('cache.stores.redis.lock_connection', 'no-existe');

    expect(problemasDelCandadoDeTopes())->toBe([mensajeDeRedisSinConexionDeCandados('no-existe')]);
});

it('basta un solo tope activo para exigir el candado compartido', function (string $clave) {
    config()->set('cache.default', 'array');
    config()->set('asistente.tope_mensual_global_usd', 0.0);
    config()->set('asistente.tope_mensual_tenant_usd', 0.0);
    config()->set('logo.tope_mensual_usd', 0.0);
    config()->set('maquetas.tope_mensual_usd', 0.0);
    config()->set($clave, 1.0);

    expect(problemasDelCandadoDeTopes())->toBe([mensajeDelCandadoDeTopes('array')]);
})->with([
    'asistente.tope_mensual_global_usd',
    'asistente.tope_mensual_tenant_usd',
    'logo.tope_mensual_usd',
    'maquetas.tope_mensual_usd',
]);

it('con todos los topes en cero no se gasta en IA y no se exige nada', function () {
    config()->set('cache.default', 'array');
    config()->set('asistente.tope_mensual_global_usd', 0.0);
    config()->set('asistente.tope_mensual_tenant_usd', 0.0);
    config()->set('logo.tope_mensual_usd', 0.0);
    config()->set('maquetas.tope_mensual_usd', 0.0);

    expect(problemasDelCandadoDeTopes())->toBe([]);
});

it('documental: fuera de producción problemas() no exige nada (las pruebas y el entorno local usan array)', function () {
    // Pasa antes y después del cambio: problemas(false) sale temprano. Deja constancia del contrato.
    config()->set('cache.default', 'array');

    expect(problemasDelCandadoDeTopes(false))->toBe([]);
});
```

Son 16 casos. Antes del cambio fallan 11 (array, file, driver por nombre, los 4 de «basta un solo tope», los 3 de
conexión de `database` y el de redis sin conexión) y pasan 5 (redis, database, «lock_connection manda», «todos en
cero» y el documental). Después del cambio pasan los 16.

### Cambio

1. `app/Support/Seguridad/ArranqueDeProduccion.php`:
   - En `problemas()`, antes del `return` (`:90`), agregar:
     ```php
     if (self::hayTopeDeIaActivo()) {
         $problemas = [...$problemas, ...self::problemasDelCandadoDeTopes()];
     }
     ```
   - Agregar los métodos privados:
     ```php
     /** Algún tope de gasto de IA (asistente, logos o maquetas) mayor que cero. */
     private static function hayTopeDeIaActivo(): bool
     {
         foreach (['asistente.tope_mensual_global_usd', 'asistente.tope_mensual_tenant_usd', 'logo.tope_mensual_usd', 'maquetas.tope_mensual_usd'] as $clave) {
             if ((float) config($clave, 0) > 0) {
                 return true;
             }
         }

         return false;
     }

     /**
      * El candado de los topes se toma donde lo toma Laravel (CacheManager):
      * database → lock_connection ?: connection ?: database.default;
      * redis → lock_connection ?? connection ?? 'default' en database.redis.
      *
      * @return list<string>
      */
     private static function problemasDelCandadoDeTopes(): array
     {
         $almacen = (string) config('cache.default');
         $store = (array) config("cache.stores.{$almacen}", []);
         $driver = (string) ($store['driver'] ?? '');

         if ($driver === 'database') {
             $conexion = (string) (($store['lock_connection'] ?? null) ?: (($store['connection'] ?? null) ?: config('database.default')));
             $driverDeConexion = (string) config("database.connections.{$conexion}.driver");

             if ($driverDeConexion === '' || $driverDeConexion === 'sqlite') {
                 $descripcion = $driverDeConexion === '' ? 'no existe' : $driverDeConexion;

                 return ["CACHE_STORE usa database, pero sus candados van a la conexión «{$conexion}» ({$descripcion}): tiene que ser una "
                     .'base compartida por los workers de Octane y las réplicas (no sqlite ni una conexión inexistente), o el tope '
                     .'de IA deja de ser atómico.'];
             }

             return [];
         }

         if ($driver === 'redis') {
             $conexion = (string) ($store['lock_connection'] ?? $store['connection'] ?? 'default');

             if (! is_array(config("database.redis.{$conexion}"))) {
                 return ["CACHE_STORE usa redis, pero la conexión de candados «{$conexion}» no está declarada en database.redis: el "
                     .'candado del tope de IA no tendría dónde tomarse.'];
             }

             return [];
         }

         return ['CACHE_STORE tiene que apuntar a un store compartido y aprobado (redis o database) en producción mientras '
             ."haya un tope de IA activo: con «{$driver}» el candado del tope no se comparte entre los workers de Octane ni "
             .'entre réplicas, y dos pedidos simultáneos podrían pasar ambos bajo el tope.'];
     }
     ```
   - Agregar al docblock de la clase (`:9-35`) esta viñeta:
     `- Con un tope de IA activo, CACHE_STORE en un store compartido y aprobado (redis o database, y su conexión de
       candados compartida): si no, cada worker de Octane o réplica tiene su propio candado y dos pedidos simultáneos
       pasan ambos bajo el tope de logos o maquetas.`
2. Pruebas existentes que esperan `problemas(true) === []` con una configuración de producción sana: agregar **solo**
   la línea `config()->set('cache.default', 'database');` (con el comentario
   `// Los topes de IA exigen un candado compartido (ver ArranqueDeProduccion).`), junto a las líneas del registro, en:
   - `tests/Feature/Seguridad/HerenciaDelScaffoldTest.php`, dentro de `configuracionDeProduccionSana()`;
   - `tests/Feature/N8n/RespuestaDeN8nConfiableTest.php`, en los tests
     «en producción, N8N_INTERNAL_URL sin https y sin red interna declarada no arranca» y
     «en producción no arranca sin exigir la firma de la respuesta de n8n (decisión 6f)»;
   - `tests/Feature/Maquetas/CookiesFueraDelHostDeMaquetasTest.php`, en el test
     «en producción no arranca con un dominio de cookie padre del host de maquetas».
   No cambies ninguna aserción en esos tests. Si aparece otra prueba que se rompa por la regla nueva, aplica la misma
   línea y nada más, y nómbrala en el commit. Si alguna de estas sigue en rojo con `database` (por ejemplo, porque la
   conexión por defecto de la suite resultara sqlite), no la ajustes: escribe `bloqueo.md` y detente.
3. Prueba negativa que la regla nueva cegaría: en `tests/Feature/N8n/RespuestaDeN8nConfiableTest.php`, test
   «N8N_RED_INTERNA sólo habilita http hacia la IP de br-islas, nada más amplio» (`:292-311`):
   - agregar `config()->set('cache.default', 'database');` con el mismo comentario, junto a las otras líneas
     `config()->set` del test;
   - cambiar la línea `:302`
     `expect(ArranqueDeProduccion::problemas(true))->not->toBe([]);`
     por
     `expect(implode(' ', ArranqueDeProduccion::problemas(true)))->toContain('N8N_INTERNAL_URL');`
   Es el único cambio de aserción autorizado en esta tarea.

### Verificación (en este orden: primero el verde de lo existente, después el rojo, después el verde completo)

1. Verde de lo que no depende del cambio, por `bash $S/verificar.sh tope-ia-concurrencia-r4 2 '<comando>'`, **antes de
   crear el archivo de prueba nuevo y antes de tocar `app/`** (descarta un rojo por la razón equivocada: base caída,
   arranque roto por otra regla):
   - `~/bin/carga-segura portal-tope-ia-pest -- ~/.local/state/portal-tope-ia/pest.sh tests/Feature/Arranque tests/Feature/Seguridad` → 0.
2. Rojo, con el archivo de prueba creado y `app/` sin cambiar. Sale **1 solo si** pest falla, la salida nombra
   `CACHE_STORE` y el resumen dice exactamente 11 fallidas y 5 pasadas; si no, imprime `ROJO POR OTRA RAZON` y sale 0:
   ```
   bash $S/verificar.sh tope-ia-concurrencia-r4 2 --rojo 'out=$(~/bin/carga-segura portal-tope-ia-pest -- ~/.local/state/portal-tope-ia/pest.sh tests/Feature/Arranque/CandadoCompartidoDeLosTopesTest.php 2>&1); rc=$?; printf "%s\n" "$out"; if [ "$rc" -ne 0 ] && printf "%s" "$out" | grep -q CACHE_STORE && printf "%s" "$out" | grep -Eq "11 failed, 5 passed"; then exit 1; fi; echo "ROJO POR OTRA RAZON (rc=$rc)"; exit 0'
   ```
3. Verde tras el cambio, por `bash $S/verificar.sh tope-ia-concurrencia-r4 2 '<comando>'`:
   - `~/bin/carga-segura portal-tope-ia-pest -- ~/.local/state/portal-tope-ia/pest.sh tests/Feature/Arranque/CandadoCompartidoDeLosTopesTest.php` → 0.
   - `~/bin/carga-segura portal-tope-ia-pest -- ~/.local/state/portal-tope-ia/pest.sh tests/Feature/Arranque tests/Feature/Seguridad tests/Feature/N8n tests/Feature/Maquetas/CookiesFueraDelHostDeMaquetasTest.php tests/Feature/Uploads/AntivirusClamavTest.php` → 0.

## Verificación final

Por `bash $S/verificar.sh tope-ia-concurrencia-r4 final '<comando>'`:
- `~/bin/carga-segura portal-tope-ia-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo y sin
  baseline nuevo.
- `./vendor/bin/pint --test` → 0.
- `~/bin/carga-segura portal-tope-ia-pest -- ~/.local/state/portal-tope-ia/pest.sh` → 0. Suite completa, una sola
  vez y sin argumentos de carpeta.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

## Pasos de despliegue (los ejecuta César o el carril de infraestructura, no el constructor)

Con esta regla, un portal de producción cuyo store de candados no sea compartido **deja de arrancar**. Por eso, antes
de fusionar a `develop`:

1. Confirmar en producción que `cache.default` resuelve a un store compartido. El operador lo corre **dentro del
   contenedor de la app de producción** (el constructor nunca):
   ```
   php artisan tinker --execute='echo config("cache.default")," ",config("cache.stores.".config("cache.default").".driver");'
   ```
   Tiene que imprimir `database database` o `<store> redis`. Si es `database`, confirmar además que la conexión de
   candados (`DB_CACHE_LOCK_CONNECTION`, si no `DB_CACHE_CONNECTION`, si no `DB_CONNECTION`) no es sqlite; si es
   redis, que la conexión de candados está declarada en `database.redis`. Si algo de esto no se cumple, corregir el
   `ISLA_ENV_FILE` **antes** de fusionar.
2. Reversión si el portal no arranca tras desplegar: revertir el commit de la regla (`git revert` del commit de la
   Tarea 2 en `develop` y nuevo despliegue) o fijar `CACHE_STORE=database` en el `ISLA_ENV_FILE` y recrear la app.
3. Aviso aparte: `docker-compose.prod.yml:74` fija `REGISTRY_SSLMODE: prefer`, que ya contradice el `verify-full` que
   exige `ArranqueDeProduccion` (`:68-70`). No es de este carril: lo resuelve el carril `registro-rls-prospecto`
   (ver «Fuera de alcance»), pero quien despliegue tiene que saber que ese problema, no este, también impediría
   arrancar.

## Fuera de alcance

- Tocar producción, el servidor, `docker-compose.prod.yml`, el `CACHE_STORE` de producción o leer el
  `ISLA_ENV_FILE`: la confirmación y la reversión están en «Pasos de despliegue» y las hace el operador.
- `REGISTRY_SSLMODE: prefer` en `docker-compose.prod.yml:74` frente al `verify-full` de `ArranqueDeProduccion`: lo
  resuelve el carril `registro-rls-prospecto`.
- Cualquier cambio en `app/` dentro de la Tarea 1: si una prueba de candado falla con `database`, va a `bloqueo.md`
  y a un plan aparte.
- Convertir el TTL literal `15` de los guardianes en una constante: la Tarea 1 lo mide en la fila de `cache_locks`
  sin tocar `app/`.
- Tocar `ResponderPregunta`, `ResponderEnElChat`, `ConsultaFaqRequest` o `RespuestasFijas` (ramas
  `asistente-minimizacion` y `asistente-sin-bloqueo`).
- Poner un tope de gasto propio al chat público (`ResponderEnElChat` solo mira el interruptor; el gasto lo controla
  n8n): es otro carril si César lo pide.
- Rehacer los topes de logos y maquetas con bloqueo de filas como el del asistente: el candado compartido basta.
- Pruebas con procesos reales en paralelo (`pcntl_fork`, varios workers): serían lentas e inestables; el candado en
  `cache_locks` es exactamente lo que ve otro proceso.
- El E2E de cobro del portal (carril 12) y cualquier cambio en la cobranza.

## Crítica externa del plan

Zona sensible (arranque de producción, tope de gasto): criticado por un subagente Opus de solo lectura el 1-dic (10 objeciones, 5 medias, ninguna alta), todas incorporadas; la confirmación en producción pasó a pasos de despliegue del operador. DeepSeek sin saldo; Gemini aún no integrado como crítico de planes. Sellado con ARQ_CRITICA_PLAN=0 por eso.

PLAN_LISTO
