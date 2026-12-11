# Plan: Seguridad — botón «Emergencia» en la denuncia ciudadana (aviso con la ubicación del teléfono)

Slug: `emergencia-en-la-denuncia`. Base: `<<BASE>>` (la punta de la rama de integración de la que parte la rama nueva). El diagnóstico se leyó en `release/claude-integracion-3-20261117` (punta `b9b86651`): si al partir de `<<BASE>>` una línea citada se movió, manda el contenido citado, no el número.

Origen: pedido del dueño — «En denuncias formulario podría haber un botón de pánico en caso de que cualquier persona no tenga tiempo de llenar el formulario y pida su ubicación gps». Decisiones ya confirmadas por el dueño: (1) el aviso entra «Por confirmar» (`sin_confirmar`) con prioridad alta; (2) el teléfono de emergencia es el de Seguridad Ciudadana, **1511**, como valor inicial de un ajuste que el administrador cambia desde el panel (enlace `tel:1511`).

## Diagnóstico

### A. Lo que existe hoy

- **Rutas** (`routes/web.php:357-390`): `GET /denuncia` (`denuncia`, React con Inertia), `POST /denuncia` (`denuncia.registrar`, con `throttle:denuncia-ciudadana`, `throttle:denuncia-con-fotos`, `sin-cache-siempre` y `HandleInertiaRequestsPublico`), `GET /denuncia/sin-javascript` (`denuncia.sin-js`, Blade puro) y `GET /denuncia/calles`.
- **Controlador** `app/Http/Controllers/DenunciaCiudadanaController.php:67-100` (`formulario()` entrega `formulario` y `recibida` como Data classes y repite `formulario` en `withViewData()` para el `<noscript>`), `:111-116` (`formularioSinJavascript()`), `:118-132` (`registrar()` redirige con `folio` y `mensaje` en flash).
- **Servicio** `app/Services/Publico/RegistroDeDenunciaCiudadana.php:47-116`: exige un tipo `paraCiudadano()` (`:54`), crea el incidente con `origen = Ciudadano`, `estado = SinConfirmar`, prioridad sugerida por el catálogo (`:123-149`), `ip_hash = hash_hmac('sha256', ip, app.key)` (`:148`) y emite `IncidenteCreado` con `AvisoEnVivo::intentar()` (`:105`). Exige `descripcion`, `cuando`, `telefono` y `rut`: **no sirve tal cual** para un aviso sin relato ni RUT.
- **Validación** `app/Http/Requests/RegistrarDenunciaRequest.php:104-158`: caja de la comuna (`config('despacho.bbox')`, `:107`, `:134-135`) más el límite comunal real (`LimiteComunal`, `:224-231`); teléfono chileno (`:209-214`, `App\Support\TelefonoChileno`).
- **Antiabuso que ya tiene el formulario** (se reutiliza todo):
  - Señuelo invisible `pagina_web` y testigo de tiempo cifrado y de un solo uso `formulario_emitido_en` (entre 3 y 7200 s): trait `app/Http/Requests/Concerns/ConSenueloYTestigoDeTiempo.php:38-159`. El rechazo se cuelga de un campo del dominio (`campoDeRechazoAntiabuso()`).
  - Limitador `denuncia-ciudadana` por IP y por RUT (`app/Providers/AppServiceProvider.php:704-720`). Los limitadores se declaran en `AppServiceProvider` y **no** en el archivo de rutas, porque producción corre `route:cache` (`:675-679`).
  - CSRF del grupo `web` y `ip_hash`. **No hay Turnstile ni captcha** en este formulario.
  - `LimitadoresSinLlaveRepetidaTest` exige una llave distinta por cada límite de un limitador.
- **Geolocalización hoy**: `resources/js/publico/components/denuncia/Formulario.tsx:255-285` ya usa `navigator.geolocation.getCurrentPosition` (alta precisión, 12 s). `Permissions-Policy` ya sale como `geolocation=(self), camera=(), microphone=()` en **todas** las respuestas (`app/Http/Middleware/CabecerasDeEndurecimiento.php:70-74`), porque el mapa operativo del panel y `/ubicacion/{token}` también la usan. Las políticas CSP (`app/Support/Csp/*`) no intervienen en la geolocalización ni en los enlaces `tel:`.
- **Pánico de terreno** `app/Services/Despacho/RegistroDePanico.php:147-160`: resuelve su tipo por `codigo` con `TipoIncidente::firstOrCreate(...)`, con `visible_ciudadano => false`. El código vive en `TipoIncidente::CODIGO_PANICO_PATRULLA` (`app/Models/TipoIncidente.php:49`). Ese es el molde para el tipo nuevo.
- **Procedencia de la ubicación** `app/Enums/ProcedenciaUbicacion.php:13-37`: el caso `Afectado` («Enviada por el afectado») es el que hoy marca la ubicación tomada del GPS del navegador (`RegistroDeDenunciaCiudadana.php:140-144`).
- **Ajustes desde el panel**: la rama SÍ trae el mecanismo. Tabla `ajustes` clave-valor (`database/migrations/2026_11_17_120000_crear_ajustes.php`), servicio `app/Support/Terreno/AjustesDeTerreno.php:38-190` (una clave, valida al guardar y al leer, caché de 5 min, traza en `activity_log` canal `ajustes`, cae a la configuración si la tabla no existe) y su sección en `app/Filament/Pages/InterruptoresDelSistema.php:188-251` + `resources/views/filament/pages/interruptores-del-sistema.blade.php:42-77`.
- **Pantalla React**: `resources/js/publico/pages/Denuncia.tsx:18-43` (props `formulario` y `recibida`), componentes en `resources/js/publico/components/denuncia/`. No existe ningún diálogo modal en el bundle público. Los tipos salen de las Data classes a `resources/js/consola/types/generated.d.ts` (`npm run types:generate`); `tests/Feature/TiposGeneradosAlDiaTest.php` regenera y compara byte a byte.
- **Camino sin JavaScript**: `resources/views/denuncia/sin-javascript.blade.php` y el parcial único `resources/views/denuncia/partials/formulario-sin-javascript.blade.php` (también va dentro del `<noscript>` de `resources/views/publico.blade.php:56-71`). Tailwind sólo genera las clases de los archivos listados con `@source` en `resources/css/publico.css:18-28`.
- **Candados que condicionan el diseño**:
  - `tests/Feature/InertiaVaSoloDondeCorrespondeTest.php:147-163`: `HandleInertiaRequestsPublico` sólo puede colgar de la URI `denuncia`. Una ruta nueva con ese middleware rompe el candado.
  - `bootstrap/app.php:506-627`: el manejador de 419/429 sólo reescribe `denuncia`, `denuncia.registrar` y el acceso.
  - `tests/Feature/DocumentacionAlDiaTest.php:291-311`: el README declara «(4750+ pruebas)» y la suite tiene 4779 declaraciones; el margen es 100. `:185` en adelante: toda variable leída con `env()` debe estar nombrada en `.env.example`.
  - `tests/Feature/Publico/PropsDeLaDenunciaSonDataTest.php:33-70`: toda prop de la denuncia es una Data class o `null`.
  - Los tests Vitest existentes construyen `App.Data.Publico.FormularioDeDenunciaData` a mano (`Formulario.test.tsx`, `Denuncia.test.tsx`): un campo obligatorio nuevo en esa Data class rompe `tsc` en todos.

### B. Decisiones de este plan (y qué vector cierra cada una)

1. **Ruta propia y sin Inertia.** `POST /denuncia/emergencia` (`denuncia.emergencia.enviar`) y `GET /denuncia/emergencia` (`denuncia.emergencia`, formulario mínimo en Blade, sin JavaScript). El botón React envía con `fetch` y lee JSON; el formulario Blade envía un POST clásico y recibe una redirección. Así no se toca el candado de Inertia ni el manejador de la denuncia normal. Es **la misma ruta** para los dos caminos.
2. **Datos nuevos en una Data class nueva** (`App\Data\Publico\EmergenciaCiudadanaData`) que viaja como prop aparte y **opcional** (`emergencia`): no se agrega ningún campo a `FormularioDeDenunciaData` ni a `DenunciaRecibidaData`, y los tests Vitest existentes no cambian.
3. **Se reutiliza `RegistroDeDenunciaCiudadana`**: gana un método `registrarEmergencia()` que comparte la huella de IP (se extrae a un método privado) y el aviso en vivo. No se crea un servicio paralelo.
4. **Tipo «Emergencia ciudadana»** (`codigo = emergencia_ciudadana`), creado con `firstOrCreate` igual que el pánico de patrulla: **sin migración** (el despliegue no necesita `APLICAR_MIGRACIONES`). `visible_ciudadano => false`: no aparece en el selector del formulario normal. *Vector:* si fuera elegible en el selector, cualquiera fabricaría «emergencias» con prioridad alta por el formulario común saltándose el limitador estrecho.
5. **Estado, prioridad, tipo, origen y descripción los fija el servidor.** Entra `sin_confirmar` con prioridad `alta`. *Vector:* el cliente no puede fabricar un incidente ya despachado ni inyectar texto libre en la sala (la descripción es fija; del cliente sólo entran coordenadas, precisión, dirección corta y teléfono, todos validados).
6. **`origen_ubicacion`**: se usa el caso existente `Afectado` cuando hay coordenadas y `SinPrecisar` cuando sólo hay dirección. **No se agrega un caso nuevo al enum**: `Afectado` ya significa «GPS del navegador» en la denuncia normal, y un caso nuevo obligaría a tocar el panel y la sala. La precisión (metros) no tiene columna: va en la descripción fija.
7. **Coordenadas**: mismo rango y misma comuna que la denuncia (caja + `LimiteComunal`). *Vector:* un script no puede sembrar avisos en otra comuna ni con coordenadas imposibles. Costo aceptado: una persona justo fuera del límite comunal recibe «llama al 133» en vez de un folio.
8. **Si no hay ubicación, no se envía a ciegas**: se pide una dirección o referencia corta (campo de texto simple; **sin** el callejero, que es una ayuda de escritura y en una emergencia agrega pasos) y se muestra el teléfono de emergencia como enlace `tel:`.
9. **Antiabuso** (endpoint público que crea trabajo para la sala):
   - Señuelo y testigo de tiempo del trait existente. La Data class emite un testigo **propio** (distinto del que usa el formulario largo): si compartieran testigo, enviar la emergencia dejaría inservible el formulario abierto en la misma página. La respuesta JSON de éxito devuelve un testigo nuevo para un eventual segundo envío.
   - Limitador propio `emergencia-ciudadana`: **3 por hora por huella de IP** y **20 por minuto globales**, los dos configurables. **El límite por IP va PRIMERO**: `ThrottleRequests` cuenta cada límite en orden y corta en el primero que se agota; con el global primero, una sola IP ya bloqueada seguiría gastando el cupo global y dejaría sin canal a toda la comuna. Agotado cualquiera de los dos, la respuesta degrada a «Llama ahora al 1511» (JSON 429 con el teléfono, o redirección con el aviso en el camino sin JavaScript). La llave es la huella HMAC de la IP, no la IP en claro.
   - Deduplicación: un segundo aviso de la misma huella de IP dentro de 2 minutos y a menos de 100 m (o los dos sin coordenadas) **no crea otro incidente**: devuelve el mismo folio con la misma respuesta de éxito. Se serializa con `Cache::lock` por huella. *Vector:* una persona en pánico que toca varias veces, o un script, no multiplican filas en la sala.
   - CSRF se mantiene. *Vector:* sin CSRF, una página ajena podría hacer que los navegadores de sus visitantes envíen emergencias falsas desde miles de IP distintas, saltándose el límite por IP.
   - El aviso entra «Por confirmar»: no despacha nada solo.
10. **Sin datos personales en logs**: ni coordenadas, ni teléfono, ni IP. El código nuevo no escribe en el log; el único texto que puede llegar al log es el de `AvisoEnVivo::intentar()`, que lleva el folio. Un test lo cobra.
11. **Teléfono de emergencia**: clase `App\Support\Publico\TelefonoDeEmergencia` sobre la tabla `ajustes` (clave `emergencia.telefono`), valor inicial `config('denuncia.emergencia.telefono')` = `1511`. Sólo dígitos con `+` inicial opcional, 3 a 15 caracteres, validado al guardar **y al leer**. *Vector:* ese valor termina en un `href="tel:…"` de una página pública; nada que no sean dígitos puede llegar ahí aunque alguien escriba la fila a mano. Vacío (un administrador lo borró) = no se muestra el enlace.
12. **Consentimiento (Ley 21.719)**: el paso de confirmación dice en una línea qué se envía y a quién, y el envío sólo ocurre al pulsar «Enviar aviso de emergencia». El navegador además pide su propio permiso. No se agrega casilla: en una emergencia es un paso más. Queda señalado al dueño (ver «Fuera de alcance»).
13. **`Permissions-Policy`: no se cambia.** El pedido original suponía que hoy bloquea la geolocalización y que habría que abrirla sólo en la denuncia. No es así: ya vale `geolocation=(self)` en todo el sistema y **no se puede restringir a las rutas de la denuncia** sin romper el mapa operativo del panel y `/ubicacion/{token}`. Este plan agrega el candado de que las rutas de la denuncia la permiten para el propio origen y siguen negando cámara y micrófono.
14. **Diálogo**: `role="dialog"` con `aria-modal`, foco atrapado a mano y cierre con `Esc`. No se usa `<dialog>.showModal()` porque jsdom (Vitest) no lo implementa de forma fiable y el flujo quedaría sin test.
15. **La sala no se toca**: el aviso se distingue por el nombre de su tipo («Emergencia ciudadana») y por la prioridad alta, con lo que la sala ya dibuja.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Los tests PHP se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>`. Nunca `php artisan test` directo. Los de JavaScript con `npx vitest run <archivo>`. El worktree necesita su `vendor/` y su `node_modules/`.
- Cada verificación se registra con `bash "$S/verificar.sh" emergencia-en-la-denuncia <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. **No se ensayaron**: este plan se escribió sin levantar contenedores ni correr suites. Si un test falla por un detalle del test que contradice el código real de `<<BASE>>` (una firma, un nombre), se escribe `.superpowers/minimax/emergencia-en-la-denuncia/bloqueo.md` con el error literal; no se edita el test para que pase ni se le quita una afirmación.
- No se lee ni se modifica `.env`. `.env.example` SÍ se edita. No se toca nada bajo `vendor/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nunca `->skip()` ni `->todo()`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Archivos nuevos de este plan (se comprobó que ninguno existe en `b9b86651`): `tests/Feature/TelefonoDeEmergenciaTest.php`, `tests/Feature/Publico/RegistroDeEmergenciaTest.php`, `tests/Feature/Publico/EmergenciaCiudadanaTest.php`, `resources/js/publico/components/denuncia/Emergencia.tsx`, `resources/js/publico/components/denuncia/Emergencia.test.tsx`, `resources/js/publico/pages/Denuncia.emergencia.test.tsx`, `app/Support/Publico/TelefonoDeEmergencia.php`, `app/Data/Publico/EmergenciaCiudadanaData.php`, `app/Http/Requests/EnviarEmergenciaRequest.php`, `app/Http/Controllers/EmergenciaCiudadanaController.php`, `resources/views/denuncia/emergencia.blade.php`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: es un método más en el servicio que ya registra denuncias, un Form Request con el trait antiabuso que ya existe, un limitador con el molde de los demás y una clase de ajuste copiada del molde de `AjustesDeTerreno`. Hay un solo tipo de aviso nuevo y un solo ajuste nuevo: generalizar `AjustesDeTerreno` a un repositorio genérico de ajustes o introducir una Strategy de «tipos de registro» sería diseñar para una tercera variante que no existe.

## Tarea 1: el teléfono de emergencia, ajustable desde el panel (inicial 1511)

**Archivos:**

- Nuevo: `tests/Feature/TelefonoDeEmergenciaTest.php`
- Nuevo: `app/Support/Publico/TelefonoDeEmergencia.php`
- Modificar: `config/denuncia.php` (bloque `emergencia`)
- Modificar: `.env.example` (tres nombres, comentados)
- Modificar: `app/Filament/Pages/InterruptoresDelSistema.php` (un método público y una acción)
- Modificar: `resources/views/filament/pages/interruptores-del-sistema.blade.php` (una sección)

**Contrato:**

- `TelefonoDeEmergencia::numero(): ?string` — el número vigente (sólo dígitos, `+` inicial opcional) o `null`.
- `TelefonoDeEmergencia::enlace(): ?string` — `tel:` + número, o `null`.
- `TelefonoDeEmergencia::guardar(?string $telefono, User $quien): bool` — sólo administrador (403), valida (422), traza en `activity_log` canal `ajustes`; `false` si ya valía eso.
- `TelefonoDeEmergencia::valido(string): bool` y `::limpiar(string): string` (quita espacios y guiones).
- Sin fila en `ajustes`: vale `config('denuncia.emergencia.telefono')` (`1511`). Con fila: manda la fila, también vacía.

**Paso 1 — el test, completo (crear `tests/Feature/TelefonoDeEmergenciaTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\InterruptoresDelSistema;
use App\Models\User;
use App\Support\Publico\TelefonoDeEmergencia;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Spatie\Activitylog\Models\Activity;
use Symfony\Component\HttpKernel\Exception\HttpException;

use function Pest\Livewire\livewire;

/*
 * El teléfono que el botón «Emergencia» de la denuncia le muestra al vecino
 * cuando no hay ubicación o el canal está saturado. Nace en 1511 (Seguridad
 * Ciudadana, decisión del dueño) y el administrador lo cambia desde el panel.
 *
 * Termina en un `href="tel:…"` de una página pública: sólo dígitos pueden
 * llegar ahí, también si alguien escribe la fila a mano.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    Cache::flush();
    config()->set('muni-mfa.enabled', false);
    conSegundoFactorSuperado();
    $this->seed(RolesSeeder::class);
    Filament::setCurrentPanel(Filament::getPanel('admin'));

    $this->admin = User::factory()->create(['name' => 'Ana Administradora']);
    $this->admin->assignRole(Roles::ADMINISTRADOR);
});

it('nace en 1511 y su enlace es tel:1511', function () {
    $telefono = app(TelefonoDeEmergencia::class);

    expect(config('denuncia.emergencia.telefono'))->toBe('1511')
        ->and($telefono->numero())->toBe('1511')
        ->and($telefono->enlace())->toBe('tel:1511');
});

it('el administrador lo cambia, queda en la tabla de ajustes y en el registro de actividad', function () {
    $telefono = app(TelefonoDeEmergencia::class);

    expect($telefono->guardar('14 57', $this->admin))->toBeTrue()
        ->and($telefono->numero())->toBe('1457')
        ->and($telefono->enlace())->toBe('tel:1457')
        ->and(DB::table('ajustes')->where('clave', 'emergencia.telefono')->value('valor'))->toBe('1457');

    $traza = Activity::query()->where('log_name', 'ajustes')->latest('id')->firstOrFail();

    expect($traza->causer_id)->toBe($this->admin->id)
        ->and($traza->properties['clave'])->toBe('emergencia.telefono')
        ->and($traza->properties['valor_anterior'])->toBeNull()
        ->and($traza->properties['valor_nuevo'])->toBe('1457');
});

it('guardar el mismo valor no escribe ni deja traza', function () {
    $telefono = app(TelefonoDeEmergencia::class);
    $telefono->guardar('1457', $this->admin);

    $antes = Activity::query()->where('log_name', 'ajustes')->count();

    expect($telefono->guardar('1457', $this->admin))->toBeFalse()
        ->and(Activity::query()->where('log_name', 'ajustes')->count())->toBe($antes);
});

it('vaciado a propósito no ofrece número ni enlace, aunque la configuración diga 1511', function () {
    $telefono = app(TelefonoDeEmergencia::class);

    expect($telefono->guardar('', $this->admin))->toBeTrue()
        ->and($telefono->numero())->toBeNull()
        ->and($telefono->enlace())->toBeNull();
});

it('quien no es administrador no puede cambiarlo', function () {
    $operador = User::factory()->create();
    $operador->assignRole(Roles::OPERADOR);

    try {
        app(TelefonoDeEmergencia::class)->guardar('1457', $operador);
        $codigo = 200;
    } catch (HttpException $error) {
        $codigo = $error->getStatusCode();
    }

    expect($codigo)->toBe(403)
        ->and(DB::table('ajustes')->where('clave', 'emergencia.telefono')->exists())->toBeFalse();
});

it('rechaza al guardar lo que no es un número marcable', function (string $valor) {
    try {
        app(TelefonoDeEmergencia::class)->guardar($valor, $this->admin);
        $codigo = 200;
    } catch (HttpException $error) {
        $codigo = $error->getStatusCode();
    }

    expect($codigo)->toBe(422)
        ->and(DB::table('ajustes')->where('clave', 'emergencia.telefono')->exists())->toBeFalse();
})->with([
    'letras' => 'llamar ya',
    'muy corto' => '15',
    'muy largo' => '1234567890123456',
    'con parámetros' => '1511;ext=9',
    'con otro esquema' => '1511?body=hola',
    'con etiqueta' => '<b>1511</b>',
]);

it('una fila escrita a mano con basura no llega nunca al enlace', function () {
    DB::table('ajustes')->insert([
        'clave' => 'emergencia.telefono',
        'valor' => '1511"><script>alert(1)</script>',
        'created_at' => now(),
        'updated_at' => now(),
    ]);
    Cache::flush();

    $telefono = app(TelefonoDeEmergencia::class);

    expect($telefono->numero())->toBeNull()
        ->and($telefono->enlace())->toBeNull();
});

it('el panel muestra la sección con el número vigente', function () {
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->assertSuccessful()
        ->assertSee('Emergencia en la denuncia')
        ->assertSee('Número vigente')
        ->assertSee('1511');
});

it('el administrador lo cambia desde la acción del panel', function () {
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->callAction('telefonoDeEmergencia', data: ['telefono' => '1457'])
        ->assertHasNoActionErrors();

    Cache::flush();

    expect(app(TelefonoDeEmergencia::class)->numero())->toBe('1457');
});

it('la acción del panel rechaza un valor que no es un número, con el error en el campo', function () {
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->callAction('telefonoDeEmergencia', data: ['telefono' => 'llamar ya'])
        ->assertHasActionErrors(['telefono']);

    expect(DB::table('ajustes')->where('clave', 'emergencia.telefono')->exists())->toBeFalse();
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" emergencia-en-la-denuncia 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TelefonoDeEmergenciaTest.php'
```

Esperado: falla (la clase no existe).

**Paso 3 — `config/denuncia.php`:** dentro del `return [ ... ]`, después del bloque `'con_fotos' => [...]`, agregar:

```php
    /*
    |--------------------------------------------------------------------------
    | Botón «Emergencia» de la denuncia (POST /denuncia/emergencia)
    |--------------------------------------------------------------------------
    |
    | `telefono`: valor INICIAL del número que se le muestra al vecino cuando no
    | hay ubicación o el canal está saturado. Lo que manda es lo que un
    | administrador guarda en el panel («Interruptores del sistema» →
    | «Emergencia en la denuncia», App\Support\Publico\TelefonoDeEmergencia).
    | Sólo dígitos. Declarada y vacía = sin número.
    |
    | `por_hora_por_ip` y `global_por_minuto`: el limitador `emergencia-ciudadana`
    | (AppServiceProvider). Detrás de un CGNAT comparten cupo los vecinos de la
    | misma salida: si aparecen 429 legítimos, subir `por_hora_por_ip`.
    |
    */
    'emergencia' => [
        'telefono' => (string) env('EMERGENCIA_TELEFONO', '1511'),
        'por_hora_por_ip' => (int) env('EMERGENCIA_POR_HORA_POR_IP', 3),
        'global_por_minuto' => (int) env('EMERGENCIA_GLOBAL_POR_MINUTO', 20),
    ],
```

**Paso 4 — `.env.example`:** inmediatamente después de la línea `# TERRENO_CORREO_SOLICITUD=`, agregar (COMENTADAS: declaradas y vacías pisarían el valor por omisión):

```bash

# --- Boton «Emergencia» de la denuncia (config/denuncia.php) ---
# Valor INICIAL del telefono de emergencia que ve el vecino. Lo que manda es lo que un
# administrador guarda en el panel («Interruptores del sistema» → «Emergencia en la denuncia»).
# EMERGENCIA_TELEFONO=1511
# Limitador del boton: avisos por hora desde una misma conexion, y tope global por minuto.
# EMERGENCIA_POR_HORA_POR_IP=3
# EMERGENCIA_GLOBAL_POR_MINUTO=20
```

**Paso 5 — `app/Support/Publico/TelefonoDeEmergencia.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Publico;

use App\Models\User;
use App\Support\Roles;
use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Spatie\Activitylog\Models\Activity;

/**
 * El teléfono de emergencia municipal que el botón «Emergencia» de la denuncia
 * le muestra al vecino. Mismo molde que `App\Support\Terreno\AjustesDeTerreno`.
 *
 * Dónde vive: tabla `ajustes`, clave `emergencia.telefono`.
 * - Sin fila: vale `denuncia.emergencia.telefono` (valor INICIAL, 1511).
 * - Con fila: manda la fila, también cuando su valor es nulo (un administrador
 *   lo dejó vacío a propósito: no se muestra ningún número).
 *
 * El valor termina en un `href="tel:…"` de una página PÚBLICA: se valida al
 * guardar y otra vez al leer (también el de la configuración o el de una fila
 * escrita a mano). Sólo dígitos con un `+` inicial opcional.
 *
 * Es la barrera real de autorización: Livewire no repite `canAccess()` de la
 * página en las peticiones siguientes.
 *
 * Octane: sin propiedades estáticas ni estado entre peticiones.
 */
final class TelefonoDeEmergencia
{
    public const CLAVE = 'emergencia.telefono';

    public const MENSAJE_INVALIDO = 'Escribe sólo el número, de 3 a 15 dígitos (por ejemplo, 1511), o deja el campo vacío.';

    public const DESCRIPCION_DEL_CAMBIO = 'Teléfono de emergencia de la denuncia cambiado desde el panel';

    private const TABLA = 'ajustes';

    private const LOG = 'ajustes';

    private const CACHE = 'ajustes:emergencia.telefono';

    /** Cinco minutos: acota lo viejo que puede quedar un valor si la invalidación fallara. */
    private const SEGUNDOS_EN_CACHE = 300;

    public function numero(): ?string
    {
        try {
            $ajuste = Cache::remember(self::CACHE, self::SEGUNDOS_EN_CACHE, fn (): array => $this->leer());
        } catch (QueryException) {
            // La tabla todavía no existe: vale la configuración. No se guarda en caché.
            $ajuste = null;
        }

        $crudo = $ajuste !== null && $ajuste['guardado']
            ? $ajuste['valor']
            : config('denuncia.emergencia.telefono');

        $numero = is_string($crudo) ? self::limpiar($crudo) : '';

        return $numero !== '' && self::valido($numero) ? $numero : null;
    }

    /** El `tel:` del número vigente, o null. El número ya pasó por `valido()`. */
    public function enlace(): ?string
    {
        $numero = $this->numero();

        return $numero === null ? null : 'tel:'.$numero;
    }

    /**
     * Guarda (o vacía, con null o cadena vacía) el teléfono.
     *
     * @return bool `false` si ya estaba guardado ese mismo valor (no se escribe ni se audita)
     */
    public function guardar(?string $telefono, User $quien): bool
    {
        abort_unless($quien->hasRole(Roles::ADMINISTRADOR), 403);

        $nuevo = self::limpiar((string) $telefono);
        $nuevo = $nuevo === '' ? null : $nuevo;

        abort_unless($nuevo === null || self::valido($nuevo), 422, self::MENSAJE_INVALIDO);

        $actual = $this->leer();

        if ($actual['guardado'] && $actual['valor'] === $nuevo) {
            return false;
        }

        DB::transaction(function () use ($nuevo, $quien, $actual): void {
            $ahora = now();

            DB::table(self::TABLA)->upsert(
                [[
                    'clave' => self::CLAVE,
                    'valor' => $nuevo,
                    'created_at' => $ahora,
                    'updated_at' => $ahora,
                ]],
                ['clave'],
                ['valor', 'updated_at'],
            );

            // Es un teléfono institucional que la página pública muestra a
            // todos: no es un dato de una persona.
            activity(self::LOG)
                ->causedBy($quien)
                ->withProperties([
                    'clave' => self::CLAVE,
                    'valor_anterior' => $actual['valor'],
                    'valor_nuevo' => $nuevo,
                    'origen' => 'panel',
                ])
                ->log(self::DESCRIPCION_DEL_CAMBIO);
        });

        Cache::forget(self::CACHE);

        return true;
    }

    public function ultimoCambio(): ?Activity
    {
        return Activity::query()
            ->with('causer')
            ->where('log_name', self::LOG)
            ->where('properties->clave', self::CLAVE)
            ->latest('id')
            ->first();
    }

    /** Quita los espacios y los guiones con que se suele escribir un teléfono. */
    public static function limpiar(string $crudo): string
    {
        return str_replace([' ', '-'], '', trim($crudo));
    }

    /**
     * Sólo dígitos, con un `+` inicial opcional. Nada de `;`, `?`, `,` ni
     * letras: en un `tel:` abren extensiones, parámetros o pausas de marcado.
     */
    public static function valido(string $numero): bool
    {
        return preg_match('/^\+?[0-9]{3,15}$/', $numero) === 1;
    }

    /**
     * @return array{guardado: bool, valor: ?string}
     */
    private function leer(): array
    {
        $valores = DB::table(self::TABLA)
            ->where('clave', self::CLAVE)
            ->pluck('valor')
            ->all();

        $valor = $valores[0] ?? null;

        return [
            'guardado' => $valores !== [],
            'valor' => is_string($valor) ? $valor : null,
        ];
    }
}
```

**Paso 6 — `app/Filament/Pages/InterruptoresDelSistema.php`:** agregar `use App\Support\Publico\TelefonoDeEmergencia;` (orden alfabético, junto a los demás `use App\Support\...`). Inmediatamente después del método `reglaDelCorreoDeSolicitud()` (el que termina antes del docblock de `definicion()`), agregar:

```php
    /**
     * Lo que muestra la sección «Emergencia en la denuncia»: el teléfono
     * vigente (o null) y quién lo cambió por última vez.
     *
     * @return array{telefono: ?string, ultimo: ?array{quien: string, cuando: string, motivo: ?string}}
     */
    public function emergenciaEnLaDenuncia(): array
    {
        $telefono = app(TelefonoDeEmergencia::class);

        return [
            'telefono' => $telefono->numero(),
            'ultimo' => self::describirCambio($telefono->ultimoCambio()),
        ];
    }

    /**
     * La única vía para cambiar el teléfono de emergencia de la denuncia.
     * Protegida, igual que `correoDeSolicitudAction()`. El rol y la validación
     * se vuelven a exigir en `TelefonoDeEmergencia::guardar()`.
     */
    protected function telefonoDeEmergenciaAction(): Action
    {
        return Action::make('telefonoDeEmergencia')
            ->label('Cambiar el teléfono')
            ->modalHeading('Teléfono de emergencia de la denuncia')
            ->modalDescription('Es el número que el botón «Emergencia» del formulario público le ofrece llamar al vecino cuando no se puede usar su ubicación o el canal está saturado. Si lo dejas vacío, no se muestra ningún número. El cambio queda en el registro de actividad con tu nombre y la fecha.')
            ->modalSubmitActionLabel('Guardar')
            ->fillForm(fn (): array => ['telefono' => app(TelefonoDeEmergencia::class)->numero()])
            ->schema([
                TextInput::make('telefono')
                    ->label('Teléfono de emergencia')
                    ->helperText('Sólo el número, por ejemplo 1511. Déjalo vacío para no mostrar ninguno.')
                    ->maxLength(20)
                    ->autocomplete('off')
                    ->rule(static fn (): Closure => static function (string $atributo, mixed $valor, Closure $fallar): void {
                        if (! is_string($valor) || ! TelefonoDeEmergencia::valido(TelefonoDeEmergencia::limpiar($valor))) {
                            $fallar(TelefonoDeEmergencia::MENSAJE_INVALIDO);
                        }
                    }),
            ])
            ->action(function (array $data): void {
                $usuario = auth()->user();
                abort_unless($usuario instanceof User, 403);

                $telefono = is_string($data['telefono'] ?? null) ? trim($data['telefono']) : '';

                $cambio = app(TelefonoDeEmergencia::class)->guardar($telefono, $usuario);

                Notification::make()
                    ->title(match (true) {
                        ! $cambio => 'El teléfono de emergencia ya era ese. No se cambió nada.',
                        $telefono === '' => 'Teléfono de emergencia quitado. El formulario público ya no muestra ningún número.',
                        default => 'Teléfono de emergencia guardado. El formulario público ya lo muestra.',
                    })
                    ->{$cambio ? 'success' : 'warning'}()
                    ->send();
            });
    }
```

**Paso 7 — `resources/views/filament/pages/interruptores-del-sistema.blade.php`:** inmediatamente antes de la última línea `</x-filament-panels::page>`, agregar:

```blade

    {{-- Emergencia en la denuncia: el teléfono que ve el vecino. El estado va
         en texto (con o sin número), nunca solo en color. --}}
    @php($emergencia = $this->emergenciaEnLaDenuncia())
    <x-filament::section class="mt-6">
        <x-slot name="heading">Emergencia en la denuncia</x-slot>

        <h3 class="text-sm font-semibold text-gray-950 dark:text-white">
            Teléfono de emergencia municipal
        </h3>

        <p class="mt-1 text-sm text-gray-500 dark:text-gray-400">
            El botón «Emergencia» del formulario público envía la ubicación del teléfono del vecino.
            Si no se puede usar la ubicación o hay demasiados avisos, se le ofrece llamar a este número.
        </p>

        <p class="mt-3 text-sm text-gray-950 dark:text-white">
            @if ($emergencia['telefono'] !== null)
                Número vigente: <strong>{{ $emergencia['telefono'] }}</strong>
            @else
                Sin número definido: el formulario público no muestra ningún teléfono de emergencia.
            @endif
        </p>

        <p class="mt-3 text-sm text-gray-600 dark:text-gray-300">
            @if ($emergencia['ultimo'])
                Último cambio: {{ $emergencia['ultimo']['quien'] }} · {{ $emergencia['ultimo']['cuando'] }}
            @else
                Sin cambios registrados desde el panel
            @endif
        </p>

        <div class="mt-4">
            {{ $this->getAction('telefonoDeEmergencia') }}
        </div>
    </x-filament::section>
```

**Paso 8 — verde y vecinos:**

```bash
bash "$S/verificar.sh" emergencia-en-la-denuncia 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TelefonoDeEmergenciaTest.php'
bash "$S/verificar.sh" emergencia-en-la-denuncia 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AjusteDelCorreoDeTerrenoEnElPanelTest.php tests/Feature/AjustesDeTerrenoTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" emergencia-en-la-denuncia 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Publico/TelefonoDeEmergencia.php app/Filament/Pages/InterruptoresDelSistema.php config/denuncia.php'
bash "$S/verificar.sh" emergencia-en-la-denuncia 1 './vendor/bin/pint --test app/Support/Publico/TelefonoDeEmergencia.php app/Filament/Pages/InterruptoresDelSistema.php config/denuncia.php tests/Feature/TelefonoDeEmergenciaTest.php'
```

Esperado: `exit=0` en los cuatro.

**Paso 9 — commit:**

```bash
git add -- tests/Feature/TelefonoDeEmergenciaTest.php app/Support/Publico/TelefonoDeEmergencia.php
git commit --only -- tests/Feature/TelefonoDeEmergenciaTest.php app/Support/Publico/TelefonoDeEmergencia.php config/denuncia.php .env.example app/Filament/Pages/InterruptoresDelSistema.php resources/views/filament/pages/interruptores-del-sistema.blade.php -m "feat(denuncia): teléfono de emergencia ajustable desde el panel, inicial 1511"
```

**Aceptación:**

- Sin ajustar nada, `numero()` es `1511` y `enlace()` es `tel:1511`.
- Sólo el administrador lo cambia; queda la traza; un valor que no son dígitos se rechaza al guardar y no llega al enlace aunque esté en la tabla.
- El panel muestra la sección y la acción guarda.

## Tarea 2: el servicio registra una emergencia (tipo propio, prioridad alta, deduplicación)

**Archivos:**

- Nuevo: `tests/Feature/Publico/RegistroDeEmergenciaTest.php`
- Modificar: `app/Models/TipoIncidente.php` (una constante)
- Modificar: `app/Services/Publico/RegistroDeDenunciaCiudadana.php` (dos métodos públicos, tres privados, y `crearIncidente()` usa la huella compartida)

**Contrato:**

- `TipoIncidente::CODIGO_EMERGENCIA_CIUDADANA = 'emergencia_ciudadana'`.
- `RegistroDeDenunciaCiudadana::tipoDeEmergencia(): TipoIncidente` — `firstOrCreate` por código: nombre «Emergencia ciudadana», prioridad alta, activo, **no** visible al ciudadano.
- `RegistroDeDenunciaCiudadana::registrarEmergencia(array $datos, Request $request): array{0: Incidente, 1: bool}` — el incidente y si es nuevo. Lee de `$datos` SÓLO `latitud`, `longitud`, `precision`, `direccion`, `telefono`. Emite `IncidenteCreado` sólo cuando es nuevo.
- Repetido = misma huella de IP, mismo tipo, creado hace 120 s o menos, y (los dos con coordenadas a menos de 100 m) o (los dos sin coordenadas).

**Paso 1 — el test, completo (crear `tests/Feature/Publico/RegistroDeEmergenciaTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Enums\OrigenIncidente;
use App\Enums\Prioridad;
use App\Enums\ProcedenciaUbicacion;
use App\Events\IncidenteCreado;
use App\Models\Incidente;
use App\Models\TipoIncidente;
use App\Services\Publico\RegistroDeDenunciaCiudadana;
use Database\Seeders\TiposIncidenteSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Event;

/*
 * El botón «Emergencia» de la denuncia: un aviso sin relato ni RUT, con la
 * ubicación del teléfono. Lo crea el MISMO servicio que la denuncia, para que
 * la huella de IP y el aviso en vivo no tengan dos versiones.
 *
 * Todo lo que decide la urgencia lo fija el servidor. Y un segundo toque desde
 * la misma conexión, en el mismo lugar y dentro de dos minutos, no crea otra
 * fila en la sala.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    Cache::flush();
    $this->seed(TiposIncidenteSeeder::class);
});

function peticionDeEmergenciaDesde(string $ip): Request
{
    return Request::create('/denuncia/emergencia', 'POST', server: ['REMOTE_ADDR' => $ip]);
}

/**
 * @param  array<string, mixed>  $datos
 * @return array{0: Incidente, 1: bool}
 */
function registrarEmergenciaDesde(string $ip, array $datos = []): array
{
    return app(RegistroDeDenunciaCiudadana::class)->registrarEmergencia(
        array_merge(['latitud' => -34.0672, 'longitud' => -70.7271, 'precision' => 35], $datos),
        peticionDeEmergenciaDesde($ip),
    );
}

it('el tipo «Emergencia ciudadana» se crea solo, con prioridad alta y sin ofrecerse al vecino', function () {
    expect(TipoIncidente::where('codigo', TipoIncidente::CODIGO_EMERGENCIA_CIUDADANA)->exists())->toBeFalse();

    $tipo = app(RegistroDeDenunciaCiudadana::class)->tipoDeEmergencia();
    $otraVez = app(RegistroDeDenunciaCiudadana::class)->tipoDeEmergencia();

    expect($tipo->nombre)->toBe('Emergencia ciudadana')
        ->and($tipo->codigo)->toBe('emergencia_ciudadana')
        ->and($tipo->prioridad_sugerida)->toBe(Prioridad::Alta)
        ->and($tipo->activo)->toBeTrue()
        ->and($tipo->visible_ciudadano)->toBeFalse()
        ->and($otraVez->id)->toBe($tipo->id)
        ->and(TipoIncidente::where('codigo', 'emergencia_ciudadana')->count())->toBe(1)
        ->and(TipoIncidente::query()->paraCiudadano()->where('codigo', 'emergencia_ciudadana')->exists())->toBeFalse();
});

it('con coordenadas crea un incidente por confirmar, de prioridad alta y origen ciudadano', function () {
    [$incidente, $esNuevo] = registrarEmergenciaDesde('198.51.100.7', ['telefono' => '+56 9 1234 5678']);

    $incidente->refresh();

    expect($esNuevo)->toBeTrue()
        ->and($incidente->estado)->toBe(EstadoIncidente::SinConfirmar)
        ->and($incidente->prioridad)->toBe(Prioridad::Alta)
        ->and($incidente->origen)->toBe(OrigenIncidente::Ciudadano)
        ->and($incidente->tipo->codigo)->toBe('emergencia_ciudadana')
        ->and((float) $incidente->latitud)->toEqualWithDelta(-34.0672, 0.00001)
        ->and((float) $incidente->longitud)->toEqualWithDelta(-70.7271, 0.00001)
        ->and($incidente->origen_ubicacion)->toBe(ProcedenciaUbicacion::Afectado)
        ->and($incidente->reportante_telefono)->toBe('+56912345678')
        ->and($incidente->reportante_rut_norm)->toBeNull()
        ->and($incidente->descripcion)->toContain('Emergencia ciudadana')
        ->and($incidente->descripcion)->toContain('35 m')
        ->and($incidente->folio)->not->toBeEmpty();
});

it('guarda la huella de la IP y no la IP', function () {
    [$incidente] = registrarEmergenciaDesde('198.51.100.7');

    expect($incidente->ip_hash)->toBe(hash_hmac('sha256', '198.51.100.7', (string) config('app.key')))
        ->and(json_encode($incidente->getAttributes()))->not->toContain('198.51.100.7');
});

it('sin coordenadas guarda la dirección y marca la ubicación como sin precisar', function () {
    [$incidente] = registrarEmergenciaDesde('198.51.100.7', [
        'latitud' => null,
        'longitud' => null,
        'precision' => null,
        'direccion' => '  Santa Julia con Rafael Carvallo  ',
    ]);

    expect($incidente->latitud)->toBeNull()
        ->and($incidente->longitud)->toBeNull()
        ->and($incidente->origen_ubicacion)->toBe(ProcedenciaUbicacion::SinPrecisar)
        ->and($incidente->direccion)->toBe('Santa Julia con Rafael Carvallo')
        ->and($incidente->reportante_telefono)->toBeNull();
});

it('lo que no está en la lista no entra, aunque venga en los datos', function () {
    [$incidente] = registrarEmergenciaDesde('198.51.100.7', [
        'estado' => 'resuelto',
        'prioridad' => 'baja',
        'descripcion' => 'TEXTO DEL CLIENTE',
        'folio' => '2020-000001',
        'turno_id' => 1,
    ]);

    expect($incidente->estado)->toBe(EstadoIncidente::SinConfirmar)
        ->and($incidente->prioridad)->toBe(Prioridad::Alta)
        ->and($incidente->descripcion)->not->toContain('TEXTO DEL CLIENTE')
        ->and($incidente->folio)->not->toBe('2020-000001')
        ->and($incidente->turno_id)->toBeNull();
});

it('un segundo aviso de la misma conexión, a menos de 100 m y dentro de 2 minutos, devuelve el mismo', function () {
    [$primero] = registrarEmergenciaDesde('198.51.100.7');

    $this->travel(90)->seconds();

    // 0,0005° de latitud son unos 55 metros.
    [$segundo, $esNuevo] = registrarEmergenciaDesde('198.51.100.7', ['latitud' => -34.0677]);

    expect($esNuevo)->toBeFalse()
        ->and($segundo->id)->toBe($primero->id)
        ->and(Incidente::count())->toBe(1);
});

it('a más de 100 m sí es otro aviso', function () {
    registrarEmergenciaDesde('198.51.100.7');

    // 0,002° de latitud son unos 220 metros.
    [, $esNuevo] = registrarEmergenciaDesde('198.51.100.7', ['latitud' => -34.0692]);

    expect($esNuevo)->toBeTrue()
        ->and(Incidente::count())->toBe(2);
});

it('pasados los 2 minutos sí es otro aviso', function () {
    registrarEmergenciaDesde('198.51.100.7');

    $this->travel(121)->seconds();

    [, $esNuevo] = registrarEmergenciaDesde('198.51.100.7');

    expect($esNuevo)->toBeTrue()
        ->and(Incidente::count())->toBe(2);
});

it('desde otra conexión sí es otro aviso, aunque sea el mismo lugar', function () {
    registrarEmergenciaDesde('198.51.100.7');

    [, $esNuevo] = registrarEmergenciaDesde('203.0.113.9');

    expect($esNuevo)->toBeTrue()
        ->and(Incidente::count())->toBe(2);
});

it('dos avisos seguidos sin coordenadas de la misma conexión son el mismo', function () {
    $sinUbicacion = ['latitud' => null, 'longitud' => null, 'precision' => null, 'direccion' => 'Plaza de Armas'];

    [$primero] = registrarEmergenciaDesde('198.51.100.7', $sinUbicacion);
    [$segundo, $esNuevo] = registrarEmergenciaDesde('198.51.100.7', $sinUbicacion);

    expect($esNuevo)->toBeFalse()
        ->and($segundo->id)->toBe($primero->id);
});

it('emite IncidenteCreado una sola vez: el repetido no vuelve a sonar en la sala', function () {
    Event::fake([IncidenteCreado::class]);

    [$incidente] = registrarEmergenciaDesde('198.51.100.7');
    registrarEmergenciaDesde('198.51.100.7');

    Event::assertDispatchedTimes(IncidenteCreado::class, 1);
    Event::assertDispatched(IncidenteCreado::class, fn (IncidenteCreado $evento): bool => $evento->incidente->id === $incidente->id);
});
```

Nota para el constructor: la última afirmación usa `$evento->incidente`, que es la propiedad pública del evento (`app/Events/IncidenteCreado.php:42`).

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" emergencia-en-la-denuncia 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/RegistroDeEmergenciaTest.php'
```

**Paso 3 — `app/Models/TipoIncidente.php`:** inmediatamente después de la línea `public const CODIGO_PANICO_PATRULLA = 'panico_patrulla';`, agregar:

```php

    /**
     * El tipo que crea el botón «Emergencia» del formulario público de
     * denuncia (`RegistroDeDenunciaCiudadana::registrarEmergencia()`). Interno:
     * no se ofrece en el selector del vecino.
     */
    public const CODIGO_EMERGENCIA_CIUDADANA = 'emergencia_ciudadana';
```

**Paso 4 — `app/Services/Publico/RegistroDeDenunciaCiudadana.php`:**

a) Agregar los `use` que falten, en orden alfabético: `use App\Enums\Prioridad;`, `use Illuminate\Contracts\Cache\LockTimeoutException;`, `use Illuminate\Support\Facades\Cache;`.

b) Debajo de la constante `MENSAJE_RECIBIDO`, agregar:

```php

    /** Lo que lee el vecino tras el botón «Emergencia». */
    public const MENSAJE_EMERGENCIA_RECIBIDA = 'Seguridad Municipal recibió tu aviso.';

    /**
     * La descripción es FIJA: del cliente no entra texto libre a la sala por
     * este camino.
     */
    private const DESCRIPCION_DE_EMERGENCIA = 'Emergencia ciudadana: aviso enviado con el botón de emergencia del formulario público, sin relato.';

    /** Ventana y radio dentro de los cuales un segundo aviso es «el mismo». */
    private const SEGUNDOS_DE_REPETICION = 120;

    private const METROS_DE_REPETICION = 100.0;
```

c) En `crearIncidente()`, reemplazar la línea

```php
            'ip_hash' => hash_hmac('sha256', (string) $request->ip(), (string) config('app.key')),
```

por

```php
            'ip_hash' => $this->huellaDeIp($request),
```

d) Inmediatamente antes del docblock de `crearIncidente()` (el `/** @param array<string, mixed> $datos */` privado), agregar estos dos métodos públicos:

```php
    /**
     * El aviso del botón «Emergencia»: sin relato ni RUT, con la ubicación del
     * teléfono (o una dirección corta si no la hubo).
     *
     * Estado, prioridad, tipo, origen y descripción los fija el servidor. De
     * `$datos` se leen SÓLO `latitud`, `longitud`, `precision`, `direccion` y
     * `telefono`, ya validados por `EnviarEmergenciaRequest`.
     *
     * Un segundo aviso de la misma conexión (huella de IP), en el mismo lugar
     * y dentro de `SEGUNDOS_DE_REPETICION`, devuelve el primero: una persona
     * en pánico que toca varias veces -o un script- no multiplica filas en la
     * sala. Se serializa con un candado por huella para que dos toques
     * simultáneos no creen dos.
     *
     * @param  array<string, mixed>  $datos
     * @return array{0: Incidente, 1: bool} el incidente y si es nuevo
     */
    public function registrarEmergencia(array $datos, Request $request): array
    {
        $tipo = $this->tipoDeEmergencia();
        $huella = $this->huellaDeIp($request);

        $latitud = is_numeric($datos['latitud'] ?? null) ? (float) $datos['latitud'] : null;
        $longitud = is_numeric($datos['longitud'] ?? null) ? (float) $datos['longitud'] : null;

        if ($latitud === null || $longitud === null) {
            $latitud = null;
            $longitud = null;
        }

        $precision = is_numeric($datos['precision'] ?? null) ? (int) round((float) $datos['precision']) : null;
        $direccion = is_string($datos['direccion'] ?? null) ? mb_substr(trim($datos['direccion']), 0, 255) : '';
        $telefono = is_string($datos['telefono'] ?? null) ? TelefonoChileno::normalizar($datos['telefono']) : null;

        $crear = function () use ($tipo, $huella, $latitud, $longitud, $precision, $direccion, $telefono): array {
            $repetido = $this->emergenciaRepetida($tipo, $huella, $latitud, $longitud);

            if ($repetido instanceof Incidente) {
                return [$repetido, false];
            }

            $descripcion = self::DESCRIPCION_DE_EMERGENCIA;

            if ($latitud !== null && $precision !== null && $precision > 0) {
                $descripcion .= " Precisión aproximada de la ubicación: {$precision} m.";
            }

            $incidente = Incidente::create([
                'tipo_incidente_id' => $tipo->id,
                'origen' => OrigenIncidente::Ciudadano,
                'prioridad' => Prioridad::Alta,
                'estado' => EstadoIncidente::SinConfirmar,
                'descripcion' => $descripcion,
                'cuando' => CuandoOcurrio::Ahora,
                'ocurrido_en' => now(),
                'direccion' => $direccion !== '' ? $direccion : null,
                'latitud' => $latitud,
                'longitud' => $longitud,
                // `Afectado` = tomada del GPS del navegador, igual que en la
                // denuncia. Sin coordenadas, el operador la ubica a mano.
                'origen_ubicacion' => $latitud !== null ? ProcedenciaUbicacion::Afectado : ProcedenciaUbicacion::SinPrecisar,
                'reportante_telefono' => $telefono,
                'ip_hash' => $huella,
            ]);

            return [$incidente, true];
        };

        try {
            /** @var array{0: Incidente, 1: bool} $resultado */
            $resultado = Cache::lock('emergencia-ciudadana:'.$huella, 10)->block(5, $crear);
        } catch (LockTimeoutException) {
            // Antes un posible duplicado que una emergencia perdida.
            $resultado = $crear();
        }

        [$incidente, $esNuevo] = $resultado;

        if ($esNuevo) {
            AvisoEnVivo::intentar(fn () => IncidenteCreado::dispatch($incidente), "incidente {$incidente->folio} creado");
        }

        return [$incidente, $esNuevo];
    }

    /**
     * El tipo del botón «Emergencia»; se crea si todavía no existe (mismo
     * criterio que `RegistroDePanico::tipo()`: sin migración).
     *
     * `visible_ciudadano => false` es obligatorio: si se ofreciera en el
     * selector del formulario normal, cualquiera crearía «emergencias» por el
     * camino largo, saltándose el limitador estrecho de este botón.
     */
    public function tipoDeEmergencia(): TipoIncidente
    {
        return TipoIncidente::firstOrCreate(
            ['codigo' => TipoIncidente::CODIGO_EMERGENCIA_CIUDADANA],
            [
                'nombre' => 'Emergencia ciudadana',
                'color' => 'danger',
                'prioridad_sugerida' => Prioridad::Alta,
                'activo' => true,
                'visible_ciudadano' => false,
                'orden' => 1,
            ],
        );
    }
```

e) Al final de la clase (después de `crearIncidente()`), agregar estos tres métodos privados:

```php
    /**
     * La IP como HMAC: alcanza para detectar abuso desde un mismo origen sin
     * conservar un dato que ubica a una persona en su casa (Ley 21.719).
     */
    private function huellaDeIp(Request $request): string
    {
        return hash_hmac('sha256', (string) $request->ip(), (string) config('app.key'));
    }

    private function emergenciaRepetida(TipoIncidente $tipo, string $huella, ?float $latitud, ?float $longitud): ?Incidente
    {
        $recientes = Incidente::query()
            ->where('ip_hash', $huella)
            ->where('tipo_incidente_id', $tipo->id)
            ->where('created_at', '>=', now()->subSeconds(self::SEGUNDOS_DE_REPETICION))
            ->latest('id')
            ->limit(10)
            ->get();

        foreach ($recientes as $anterior) {
            $latAnterior = is_numeric($anterior->latitud) ? (float) $anterior->latitud : null;
            $lngAnterior = is_numeric($anterior->longitud) ? (float) $anterior->longitud : null;

            if ($latitud === null || $longitud === null) {
                if ($latAnterior === null || $lngAnterior === null) {
                    return $anterior;
                }

                continue;
            }

            if ($latAnterior !== null && $lngAnterior !== null
                && self::metrosEntre($latitud, $longitud, $latAnterior, $lngAnterior) < self::METROS_DE_REPETICION) {
                return $anterior;
            }
        }

        return null;
    }

    /** Distancia en metros entre dos puntos (haversine). */
    private static function metrosEntre(float $lat1, float $lng1, float $lat2, float $lng2): float
    {
        $dLat = deg2rad($lat2 - $lat1);
        $dLng = deg2rad($lng2 - $lng1);

        $a = sin($dLat / 2) ** 2 + cos(deg2rad($lat1)) * cos(deg2rad($lat2)) * sin($dLng / 2) ** 2;

        return 6371000.0 * 2 * atan2(sqrt($a), sqrt(1 - $a));
    }
```

**Paso 5 — verde y vecinos:**

```bash
bash "$S/verificar.sh" emergencia-en-la-denuncia 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/RegistroDeEmergenciaTest.php'
bash "$S/verificar.sh" emergencia-en-la-denuncia 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CanalCiudadanoTest.php tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php tests/Feature/IncidenteCreadoTest.php tests/Feature/Publico/CatalogoOrdenadoTest.php tests/Feature/Vecino/DenunciaDesdeLaPwaTest.php'
bash "$S/verificar.sh" emergencia-en-la-denuncia 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Services/Publico/RegistroDeDenunciaCiudadana.php app/Models/TipoIncidente.php'
bash "$S/verificar.sh" emergencia-en-la-denuncia 2 './vendor/bin/pint --test app/Services/Publico/RegistroDeDenunciaCiudadana.php app/Models/TipoIncidente.php tests/Feature/Publico/RegistroDeEmergenciaTest.php'
```

**Paso 6 — commit:**

```bash
git add -- tests/Feature/Publico/RegistroDeEmergenciaTest.php
git commit --only -- tests/Feature/Publico/RegistroDeEmergenciaTest.php app/Models/TipoIncidente.php app/Services/Publico/RegistroDeDenunciaCiudadana.php -m "feat(denuncia): el registro ciudadano crea emergencias de prioridad alta y no las duplica"
```

**Aceptación:**

- Coordenadas válidas → incidente `sin_confirmar`, prioridad alta, origen ciudadano, tipo «Emergencia ciudadana», ubicación `afectado`, huella de IP.
- Mismo origen, <100 m, ≤2 min → el mismo incidente y un solo `IncidenteCreado`.
- La denuncia normal sigue igual (sus tests vecinos en verde).

## Tarea 3: la ruta pública `POST /denuncia/emergencia`, su limitador y el camino sin JavaScript

**Archivos:**

- Nuevo: `tests/Feature/Publico/EmergenciaCiudadanaTest.php`
- Nuevo: `app/Http/Requests/EnviarEmergenciaRequest.php`
- Nuevo: `app/Data/Publico/EmergenciaCiudadanaData.php`
- Nuevo: `app/Http/Controllers/EmergenciaCiudadanaController.php`
- Nuevo: `resources/views/denuncia/emergencia.blade.php`
- Modificar: `routes/web.php` (dos rutas)
- Modificar: `app/Providers/AppServiceProvider.php` (limitador `emergencia-ciudadana`)
- Modificar: `bootstrap/app.php` (el 419 del camino sin JavaScript)
- Modificar: `app/Http/Controllers/DenunciaCiudadanaController.php` (prop `emergencia`)
- Modificar: `resources/views/denuncia/partials/formulario-sin-javascript.blade.php` (enlace «Emergencia»)
- Modificar: `resources/css/publico.css` (una línea `@source`)
- Regenerar: `resources/js/consola/types/generated.d.ts`

**Contrato:**

- `GET /denuncia/emergencia` (`denuncia.emergencia`): Blade sin JavaScript. Formulario mínimo (dirección obligatoria, teléfono opcional) o, con `folio` en flash, la confirmación «Seguridad Municipal recibió tu aviso» con el folio y el `tel:`.
- `POST /denuncia/emergencia` (`denuncia.emergencia.enviar`): middleware `throttle:emergencia-ciudadana`, `sin-cache-siempre`. **Sin** `HandleInertiaRequestsPublico`.
  - Petición JSON (`Accept: application/json`): 200 `{folio, mensaje, telefono, telefonoEnlace, testigo}`; 422 con `errors`; 429 `{message, telefono, telefonoEnlace}`.
  - Petición de formulario: redirección a `denuncia.emergencia` con `folio`/`mensaje` en flash; errores de validación de vuelta al formulario; 429 y 419 redirigen ahí con `error` en flash.
- Campos: `latitud`, `longitud`, `precision`, `direccion`, `telefono`, `pagina_web` (señuelo), `formulario_emitido_en` (testigo).
- La respuesta es la misma sea el incidente nuevo o repetido (no delata la deduplicación).

**Paso 1 — el test, completo (crear `tests/Feature/Publico/EmergenciaCiudadanaTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Enums\Prioridad;
use App\Events\IncidenteCreado;
use App\Http\Middleware\HandleInertiaRequestsPublico;
use App\Http\Requests\EnviarEmergenciaRequest;
use App\Models\Incidente;
use Database\Seeders\TiposIncidenteSeeder;
use Illuminate\Contracts\Debug\ExceptionHandler;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Request;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Session\TokenMismatchException;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Route;
use Inertia\Testing\AssertableInertia;
use Laravel\Pennant\Feature;

/*
 * `POST /denuncia/emergencia`: la segunda puerta pública que crea trabajo para
 * la sala. Sin RUT ni relato: lo que la protege es el límite por conexión, el
 * tope global, el señuelo, el testigo de tiempo, la comuna y la deduplicación.
 *
 * Una sola ruta para los dos caminos: el botón React (fetch + JSON) y el
 * formulario mínimo sin JavaScript (POST clásico + redirección).
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    Cache::flush();
    $this->withoutVite();
    $this->seed(TiposIncidenteSeeder::class);

    // Los casos que no prueban el limitador no deben toparse con él.
    config()->set('denuncia.emergencia.por_hora_por_ip', 50);
    config()->set('denuncia.emergencia.global_por_minuto', 200);
    config()->set('denuncia.emergencia.telefono', '1511');
});

/**
 * Un aviso válido con la ubicación del teléfono, el señuelo vacío y un
 * testigo de tiempo fresco (cada llamada emite uno distinto).
 *
 * @param  array<string, mixed>  $sobrescribir
 * @return array<string, mixed>
 */
function avisoDeEmergencia(array $sobrescribir = []): array
{
    return array_merge([
        'latitud' => -34.0672,
        'longitud' => -70.7271,
        'precision' => 35,
        'telefono' => null,
        'direccion' => null,
        'pagina_web' => '',
        'formulario_emitido_en' => EnviarEmergenciaRequest::testigoDeTiempo(now()->subSeconds(5)),
    ], $sobrescribir);
}

it('con coordenadas válidas crea el incidente y devuelve el folio', function () {
    $respuesta = $this->postJson('/denuncia/emergencia', avisoDeEmergencia(['telefono' => '+56 9 1234 5678']));

    $incidente = Incidente::sole();

    $respuesta->assertOk()
        ->assertJsonPath('folio', $incidente->folio)
        ->assertJsonPath('mensaje', 'Seguridad Municipal recibió tu aviso.')
        ->assertJsonPath('telefono', '1511')
        ->assertJsonPath('telefonoEnlace', 'tel:1511');

    expect($respuesta->json('testigo'))->toBeString()->not->toBeEmpty()
        ->and(array_keys($respuesta->json()))->toEqualCanonicalizing(['folio', 'mensaje', 'telefono', 'telefonoEnlace', 'testigo'])
        ->and($incidente->estado)->toBe(EstadoIncidente::SinConfirmar)
        ->and($incidente->prioridad)->toBe(Prioridad::Alta)
        ->and($incidente->tipo->nombre)->toBe('Emergencia ciudadana')
        ->and($incidente->reportante_telefono)->toBe('+56912345678')
        ->and($incidente->ip_hash)->toHaveLength(64);
});

it('la respuesta no publica nada interno del incidente', function () {
    $cuerpo = (string) $this->postJson('/denuncia/emergencia', avisoDeEmergencia())->getContent();

    foreach (['sin_confirmar', 'prioridad', 'ip_hash', 'latitud', '"id"'] as $prohibido) {
        expect(str_contains($cuerpo, $prohibido))->toBeFalse("la respuesta trae «{$prohibido}»");
    }
});

it('emite IncidenteCreado', function () {
    Event::fake([IncidenteCreado::class]);

    $this->postJson('/denuncia/emergencia', avisoDeEmergencia())->assertOk();

    Event::assertDispatchedTimes(IncidenteCreado::class, 1);
});

it('rechaza coordenadas fuera de rango o fuera de la comuna, y no crea nada', function (float $latitud, float $longitud) {
    $this->postJson('/denuncia/emergencia', avisoDeEmergencia(['latitud' => $latitud, 'longitud' => $longitud]))
        ->assertStatus(422)
        ->assertJsonValidationErrors(['latitud']);

    expect(Incidente::count())->toBe(0);
})->with([
    'latitud imposible' => [91.0, -70.7271],
    'Santiago' => [-33.4489, -70.6693],
    'el otro hemisferio' => [34.0672, -70.7271],
]);

it('una coordenada sola no alcanza: exige las dos', function () {
    $this->postJson('/denuncia/emergencia', avisoDeEmergencia(['longitud' => null]))
        ->assertStatus(422)
        ->assertJsonValidationErrors(['longitud']);

    expect(Incidente::count())->toBe(0);
});

it('sin coordenadas ni dirección no se envía a ciegas', function () {
    $this->postJson('/denuncia/emergencia', avisoDeEmergencia(['latitud' => null, 'longitud' => null, 'precision' => null]))
        ->assertStatus(422)
        ->assertJsonValidationErrors(['direccion']);

    expect(Incidente::count())->toBe(0);
});

it('rechaza una precisión absurda y un teléfono que no es chileno', function (array $cambio, string $campo) {
    $this->postJson('/denuncia/emergencia', avisoDeEmergencia($cambio))
        ->assertStatus(422)
        ->assertJsonValidationErrors([$campo]);

    expect(Incidente::count())->toBe(0);
})->with([
    'precisión negativa' => [['precision' => -5], 'precision'],
    'precisión de texto' => [['precision' => 'mucha'], 'precision'],
    'teléfono con letras' => [['telefono' => 'llámame'], 'telefono'],
    'teléfono corto' => [['telefono' => '12345'], 'telefono'],
]);

it('el señuelo lleno o un testigo reutilizado se rechazan sin delatar la barrera', function () {
    $this->postJson('/denuncia/emergencia', avisoDeEmergencia(['pagina_web' => 'https://spam.example']))
        ->assertStatus(422)
        ->assertJsonValidationErrors(['direccion'])
        ->assertJsonMissingValidationErrors(['pagina_web', 'formulario_emitido_en']);

    $aviso = avisoDeEmergencia();
    $this->postJson('/denuncia/emergencia', $aviso)->assertOk();
    $this->postJson('/denuncia/emergencia', $aviso)
        ->assertStatus(422)
        ->assertJsonMissingValidationErrors(['pagina_web', 'formulario_emitido_en']);

    expect(Incidente::count())->toBe(1);
});

it('sin testigo de tiempo no entra', function () {
    $this->postJson('/denuncia/emergencia', avisoDeEmergencia(['formulario_emitido_en' => null]))
        ->assertStatus(422);

    expect(Incidente::count())->toBe(0);
});

it('un segundo aviso igual dentro de 2 minutos responde éxito con el mismo folio y no crea otro', function () {
    $primero = $this->postJson('/denuncia/emergencia', avisoDeEmergencia())->assertOk()->json('folio');

    $this->travel(60)->seconds();

    $segundo = $this->postJson('/denuncia/emergencia', avisoDeEmergencia(['latitud' => -34.0677]))->assertOk()->json('folio');

    expect($segundo)->toBe($primero)
        ->and(Incidente::count())->toBe(1);
});

it('el límite por conexión corta al cuarto aviso de la hora y ofrece el teléfono', function () {
    config()->set('denuncia.emergencia.por_hora_por_ip', 3);

    foreach (range(1, 3) as $i) {
        $this->postJson('/denuncia/emergencia', avisoDeEmergencia())->assertOk();
    }

    $cuarta = $this->postJson('/denuncia/emergencia', avisoDeEmergencia());

    $cuarta->assertStatus(429)
        ->assertJsonPath('telefono', '1511')
        ->assertJsonPath('telefonoEnlace', 'tel:1511');

    expect($cuarta->json('message'))->toContain('1511');

    // Otra conexión no paga por la primera.
    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.9'])
        ->postJson('/denuncia/emergencia', avisoDeEmergencia(['latitud' => -34.0692]))
        ->assertOk();
});

it('el tope global degrada a «llama al número» aunque cada conexión esté dentro de su cupo', function () {
    config()->set('denuncia.emergencia.global_por_minuto', 2);

    foreach ([1, 2] as $i) {
        $this->withServerVariables(['REMOTE_ADDR' => "198.51.100.{$i}"])
            ->postJson('/denuncia/emergencia', avisoDeEmergencia())
            ->assertOk();
    }

    $tercera = $this->withServerVariables(['REMOTE_ADDR' => '198.51.100.3'])
        ->postJson('/denuncia/emergencia', avisoDeEmergencia());

    $tercera->assertStatus(429);
    expect($tercera->json('message'))->toContain('1511');
});

it('una conexión ya bloqueada no gasta el cupo global de los demás', function () {
    config()->set('denuncia.emergencia.por_hora_por_ip', 1);
    config()->set('denuncia.emergencia.global_por_minuto', 3);

    $this->withServerVariables(['REMOTE_ADDR' => '198.51.100.1'])
        ->postJson('/denuncia/emergencia', avisoDeEmergencia())->assertOk();

    foreach (range(1, 6) as $i) {
        $this->withServerVariables(['REMOTE_ADDR' => '198.51.100.1'])
            ->postJson('/denuncia/emergencia', avisoDeEmergencia())->assertStatus(429);
    }

    // El global lleva UNO (el primero). Quedan dos para el resto de la comuna.
    foreach ([2, 3] as $i) {
        $this->withServerVariables(['REMOTE_ADDR' => "198.51.100.{$i}"])
            ->postJson('/denuncia/emergencia', avisoDeEmergencia())->assertOk();
    }
});

it('sin teléfono configurado el aviso de saturación manda al 133', function () {
    config()->set('denuncia.emergencia.telefono', '');
    config()->set('denuncia.emergencia.por_hora_por_ip', 1);

    $this->postJson('/denuncia/emergencia', avisoDeEmergencia())->assertOk()->assertJsonPath('telefono', null);

    $segunda = $this->postJson('/denuncia/emergencia', avisoDeEmergencia());

    $segunda->assertStatus(429)->assertJsonPath('telefono', null);
    expect($segunda->json('message'))->toContain('133');
});

it('no deja coordenadas, teléfono ni IP en el log', function () {
    $registrado = [];
    Log::listen(function (MessageLogged $evento) use (&$registrado): void {
        $registrado[] = $evento->message.' '.json_encode($evento->context);
    });

    $this->withServerVariables(['REMOTE_ADDR' => '198.51.100.77'])
        ->postJson('/denuncia/emergencia', avisoDeEmergencia(['telefono' => '+56912345678']))
        ->assertOk();

    // También el rechazo: un 422 tampoco puede volcar lo que mandó el cliente.
    $this->withServerVariables(['REMOTE_ADDR' => '198.51.100.77'])
        ->postJson('/denuncia/emergencia', avisoDeEmergencia(['latitud' => -33.4489, 'longitud' => -70.6693, 'telefono' => '+56912345678']))
        ->assertStatus(422);

    $todo = implode("\n", $registrado);

    foreach (['34.0672', '70.7271', '33.4489', '70.6693', '912345678', '198.51.100.77'] as $dato) {
        expect(str_contains($todo, $dato))->toBeFalse("el log contiene «{$dato}»");
    }
});

it('sin JavaScript: la página trae un formulario mínimo, sin scripts', function () {
    $html = (string) $this->get('/denuncia/emergencia')->assertOk()->getContent();

    expect($html)->toContain('action="'.route('denuncia.emergencia.enviar').'"')
        ->and($html)->toContain('name="direccion"')
        ->and($html)->toContain('name="telefono"')
        ->and($html)->toContain('name="pagina_web"')
        ->and($html)->toContain('name="formulario_emitido_en"')
        ->and($html)->toContain('name="_token"')
        ->and($html)->toContain('href="tel:1511"')
        ->and($html)->not->toContain('name="latitud"')
        ->and($html)->not->toContain('name="rut"')
        ->and(preg_match('/<script\b/i', $html))->toBe(0)
        ->and(substr_count($html, '<h1'))->toBe(1)
        ->and(substr_count($html, '<main'))->toBe(1);
});

it('sin JavaScript: el envío con dirección redirige y la página muestra el folio y el teléfono', function () {
    $this->post('/denuncia/emergencia', avisoDeEmergencia([
        'latitud' => null,
        'longitud' => null,
        'precision' => null,
        'direccion' => 'Santa Julia con Rafael Carvallo',
        'telefono' => '',
    ]))->assertRedirect(route('denuncia.emergencia'));

    $incidente = Incidente::sole();

    expect(session('folio'))->toBe($incidente->folio)
        ->and($incidente->direccion)->toBe('Santa Julia con Rafael Carvallo')
        ->and($incidente->prioridad)->toBe(Prioridad::Alta);

    $html = (string) $this->get('/denuncia/emergencia')->assertOk()->getContent();

    expect($html)->toContain('Seguridad Municipal recibió tu aviso')
        ->and($html)->toContain($incidente->folio)
        ->and($html)->toContain('href="tel:1511"')
        ->and($html)->not->toContain('name="direccion"')
        ->and(substr_count($html, '<h1'))->toBe(1);
});

it('sin JavaScript: sin dirección vuelve al formulario con el error', function () {
    $this->from('/denuncia/emergencia')
        ->post('/denuncia/emergencia', avisoDeEmergencia(['latitud' => null, 'longitud' => null, 'precision' => null, 'direccion' => '']))
        ->assertRedirect('/denuncia/emergencia')
        ->assertSessionHasErrors(['direccion']);

    expect(Incidente::count())->toBe(0);
});

it('sin JavaScript: el 429 vuelve a la página con el aviso y el número', function () {
    config()->set('denuncia.emergencia.por_hora_por_ip', 1);

    $sinUbicacion = ['latitud' => null, 'longitud' => null, 'precision' => null, 'direccion' => 'Plaza de Armas'];

    $this->post('/denuncia/emergencia', avisoDeEmergencia($sinUbicacion))->assertRedirect(route('denuncia.emergencia'));

    $this->post('/denuncia/emergencia', avisoDeEmergencia($sinUbicacion))
        ->assertRedirect(route('denuncia.emergencia'))
        ->assertSessionHas('error', fn (mixed $aviso): bool => is_string($aviso) && str_contains($aviso, '1511'));
});

it('sin JavaScript: un 419 vuelve a la página con un aviso, no a «Page Expired»', function () {
    $peticion = Request::create('/denuncia/emergencia', 'POST');
    $peticion->setRouteResolver(fn () => Route::getRoutes()->getByName('denuncia.emergencia.enviar'));
    $peticion->setLaravelSession(app('session.store'));

    $respuesta = app(ExceptionHandler::class)->render($peticion, new TokenMismatchException('CSRF token mismatch.'));

    expect($respuesta->getStatusCode())->toBe(302)
        ->and($respuesta->headers->get('Location'))->toBe(route('denuncia.emergencia'))
        ->and((string) $respuesta->headers->get('Cache-Control'))->toContain('no-store');
});

it('la ruta lleva su limitador y no-store, y no lleva Inertia', function () {
    $ruta = Route::getRoutes()->getByName('denuncia.emergencia.enviar');

    expect($ruta)->not->toBeNull();

    $capas = array_map(
        fn (mixed $capa): string => is_string($capa) ? $capa : $capa::class,
        $ruta->gatherMiddleware(),
    );

    expect(in_array('throttle:emergencia-ciudadana', $capas, true))->toBeTrue()
        ->and(in_array('sin-cache-siempre', $capas, true))->toBeTrue()
        ->and(in_array(HandleInertiaRequestsPublico::class, $capas, true))->toBeFalse()
        ->and(in_array('web', $capas, true))->toBeTrue();

    $cache = (string) $this->postJson('/denuncia/emergencia', avisoDeEmergencia())
        ->assertOk()
        ->headers->get('Cache-Control');

    expect($cache)->toContain('no-store')
        ->and($cache)->toContain('private')
        ->and($cache)->not->toContain('public');
});

it('las rutas de la denuncia permiten la geolocalización al propio origen y siguen negando cámara y micrófono', function (string $ruta) {
    $politica = (string) $this->get($ruta)->assertOk()->headers->get('Permissions-Policy');

    expect($politica)->toContain('geolocation=(self)')
        ->and($politica)->toContain('camera=()')
        ->and($politica)->toContain('microphone=()')
        ->and($politica)->not->toContain('geolocation=*')
        ->and($politica)->not->toContain('geolocation=()');
})->with(['/denuncia', '/denuncia/emergencia', '/denuncia/sin-javascript']);

it('la pantalla React recibe la prop «emergencia» con la ruta y el teléfono, y nada más', function () {
    Feature::activate('denuncia-en-react');

    $this->get('/denuncia')->assertInertia(fn (AssertableInertia $pagina) => $pagina
        ->component('Denuncia')
        ->where('emergencia.urlEnviar', route('denuncia.emergencia.enviar'))
        ->where('emergencia.urlSinJavascript', route('denuncia.emergencia'))
        ->where('emergencia.telefono', '1511')
        ->where('emergencia.telefonoEnlace', 'tel:1511')
        ->where('emergencia.campoSenuelo', 'pagina_web')
        ->where('emergencia.segundosMinimos', EnviarEmergenciaRequest::SEGUNDOS_MINIMOS_LLENADO)
        ->has('emergencia.testigo')
        ->has('emergencia', 7)
        ->etc());
});

it('el testigo de la emergencia es distinto del testigo del formulario largo', function () {
    Feature::activate('denuncia-en-react');

    $this->get('/denuncia')->assertInertia(fn (AssertableInertia $pagina) => $pagina
        ->where('emergencia.testigo', fn (string $testigo): bool => $testigo !== '' && $testigo !== $pagina->toArray()['props']['formulario']['testigo'])
        ->etc());
});

it('el formulario sin JavaScript de la denuncia enlaza a la página de emergencia', function () {
    $html = (string) $this->get('/denuncia/sin-javascript')->assertOk()->getContent();

    expect($html)->toContain('href="'.route('denuncia.emergencia').'"')
        ->and($html)->toContain('Emergencia');
});
```

Nota para el constructor sobre este test (es el ÚNICO ajuste permitido, y se anota en `reporte.md`):

- En «el testigo de la emergencia es distinto…», si `AssertableInertia::toArray()` no existe en la versión instalada (`vendor/inertiajs/inertia-laravel/src/Testing/AssertableInertia.php`), reemplazar el cuerpo por: obtener las props con `$props = $this->get('/denuncia')->viewData('page')['props'];` y afirmar `expect($props['emergencia']['testigo'])->not->toBe($props['formulario']['testigo']);`.

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" emergencia-en-la-denuncia 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/EmergenciaCiudadanaTest.php'
```

**Paso 3 — `app/Http/Requests/EnviarEmergenciaRequest.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Http\Requests;

use App\Http\Requests\Concerns\ConSenueloYTestigoDeTiempo;
use App\Support\TelefonoChileno;
use App\Support\Territorio\LimiteComunal;
use Closure;
use Illuminate\Foundation\Http\FormRequest;

/**
 * Validación del botón «Emergencia» de la denuncia (`POST /denuncia/emergencia`).
 *
 * Público y sin RUT: lo que entra es poco y todo acotado. Coordenadas dentro
 * de la caja Y del límite real de la comuna (las mismas dos barreras que
 * `RegistrarDenunciaRequest`), precisión numérica, dirección corta sólo cuando
 * no hay coordenadas y un teléfono chileno opcional.
 *
 * Mismo antiabuso que la denuncia (trait): señuelo invisible y testigo de
 * tiempo firmado de un solo uso. El rechazo se cuelga de `direccion`, un campo
 * del dominio: quien lea la respuesta no aprende cuál barrera lo frenó.
 *
 * Estado, prioridad, tipo y descripción NO se validan acá porque no se
 * aceptan del cliente: los fija `RegistroDeDenunciaCiudadana::registrarEmergencia()`.
 */
class EnviarEmergenciaRequest extends FormRequest
{
    use ConSenueloYTestigoDeTiempo;

    public const MENSAJE_FUERA_DE_LA_COMUNA = 'Tu ubicación está fuera de la comuna de Graneros. Si es una emergencia, llama al 133.';

    /** Pública: cualquier persona, con o sin sesión. */
    public function authorize(): bool
    {
        return true;
    }

    /**
     * @return array<string, array<int, mixed>>
     */
    public function rules(): array
    {
        /** @var array{lat_min: float, lat_max: float, lng_min: float, lng_max: float} $bbox */
        $bbox = config('despacho.bbox');

        return [
            'latitud' => ['nullable', 'required_with:longitud', 'numeric', "min:{$bbox['lat_min']}", "max:{$bbox['lat_max']}", $this->dentroDeLaComuna(...)],
            'longitud' => ['nullable', 'required_with:latitud', 'numeric', "min:{$bbox['lng_min']}", "max:{$bbox['lng_max']}"],
            // Metros que informa el navegador. Sólo se guarda redondeada, en la descripción.
            'precision' => ['nullable', 'numeric', 'min:0', 'max:100000'],
            // Sin coordenadas no se envía a ciegas: hace falta decir dónde.
            'direccion' => ['required_without_all:latitud,longitud', 'nullable', 'string', 'max:255'],
            'telefono' => ['nullable', 'string', 'max:20', $this->telefonoChileno(...)],
            ...$this->reglasAntiabuso(),
        ];
    }

    private function dentroDeLaComuna(string $atributo, mixed $valor, Closure $fallar): void
    {
        $longitud = $this->input('longitud');

        if (is_numeric($valor) && is_numeric($longitud) && ! app(LimiteComunal::class)->contiene((float) $valor, (float) $longitud)) {
            $fallar(self::MENSAJE_FUERA_DE_LA_COMUNA);
        }
    }

    private function telefonoChileno(string $atributo, mixed $valor, Closure $fallar): void
    {
        if (! is_string($valor) || TelefonoChileno::normalizar($valor) === null) {
            $fallar(RegistrarDenunciaRequest::MENSAJE_TELEFONO_INVALIDO);
        }
    }

    /**
     * @return array<string, string>
     */
    public function messages(): array
    {
        return [
            'direccion.required_without_all' => 'Escribe dónde estás: una dirección o una referencia.',
            'direccion.max' => 'La dirección es demasiado larga. Máximo 255 caracteres.',
            'telefono.max' => RegistrarDenunciaRequest::MENSAJE_TELEFONO_INVALIDO,
            'latitud.min' => self::MENSAJE_FUERA_DE_LA_COMUNA,
            'latitud.max' => self::MENSAJE_FUERA_DE_LA_COMUNA,
            'longitud.min' => self::MENSAJE_FUERA_DE_LA_COMUNA,
            'longitud.max' => self::MENSAJE_FUERA_DE_LA_COMUNA,
            'longitud.required_with' => 'La ubicación llegó incompleta. Vuelve a intentarlo.',
            'latitud.required_with' => 'La ubicación llegó incompleta. Vuelve a intentarlo.',
            'precision.numeric' => 'La ubicación llegó incompleta. Vuelve a intentarlo.',
            'precision.min' => 'La ubicación llegó incompleta. Vuelve a intentarlo.',
            'precision.max' => 'La ubicación llegó incompleta. Vuelve a intentarlo.',
        ];
    }

    /** El rechazo antiabuso se cuelga de la dirección: un campo del dominio. */
    protected function campoDeRechazoAntiabuso(): string
    {
        return 'direccion';
    }
}
```

**Paso 4 — `app/Data/Publico/EmergenciaCiudadanaData.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Data\Publico;

use App\Http\Requests\EnviarEmergenciaRequest;
use App\Support\Publico\TelefonoDeEmergencia;
use Spatie\LaravelData\Data;

/**
 * Lo que el botón «Emergencia» de la denuncia necesita para dibujarse, en la
 * pantalla React y en la página sin JavaScript. Y sólo eso.
 *
 * Va como prop APARTE (`emergencia`) y no como campos de
 * `FormularioDeDenunciaData`: el formulario largo no cambia de contrato.
 *
 * `testigo` es PROPIO de la emergencia: el testigo de tiempo es de un solo
 * uso, y si se compartiera con el formulario largo, enviar la emergencia
 * dejaría ese formulario sin poder enviarse.
 *
 * `segundosMinimos` es la constante del antiabuso: el cliente espera ese
 * tiempo antes de enviar para que un toque muy rápido no sea rechazado.
 *
 * Lo que NO lleva: la caja de la comuna, los cupos del limitador ni el radio
 * de deduplicación. Son configuración de defensa y no salen al navegador.
 */
final class EmergenciaCiudadanaData extends Data
{
    public function __construct(
        public string $urlEnviar,
        public string $urlSinJavascript,
        public ?string $telefono,
        public ?string $telefonoEnlace,
        public string $campoSenuelo,
        public string $testigo,
        public int $segundosMinimos,
    ) {}

    public static function armar(): self
    {
        $telefono = app(TelefonoDeEmergencia::class);

        return new self(
            urlEnviar: route('denuncia.emergencia.enviar'),
            urlSinJavascript: route('denuncia.emergencia'),
            telefono: $telefono->numero(),
            telefonoEnlace: $telefono->enlace(),
            campoSenuelo: EnviarEmergenciaRequest::CAMPO_SENUELO,
            testigo: EnviarEmergenciaRequest::testigoDeTiempo(),
            segundosMinimos: EnviarEmergenciaRequest::SEGUNDOS_MINIMOS_LLENADO,
        );
    }
}
```

**Paso 5 — `app/Http/Controllers/EmergenciaCiudadanaController.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use App\Data\Publico\EmergenciaCiudadanaData;
use App\Data\Publico\FormularioDeDenunciaData;
use App\Http\Requests\EnviarEmergenciaRequest;
use App\Services\Publico\RegistroDeDenunciaCiudadana;
use App\Support\Publico\TelefonoDeEmergencia;
use Illuminate\Contracts\View\View;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

/**
 * El botón «Emergencia» de la denuncia ciudadana: un aviso con la ubicación
 * del teléfono para quien no alcanza a llenar el formulario.
 *
 * UNA ruta de envío para los dos caminos:
 *  - el botón React manda JSON con `fetch` y lee JSON;
 *  - la página sin JavaScript (`pagina()`) manda un POST clásico y recibe una
 *    redirección a sí misma con el folio en flash.
 *
 * Sin Inertia a propósito: `HandleInertiaRequestsPublico` sólo cuelga de
 * `/denuncia` (InertiaVaSoloDondeCorrespondeTest).
 *
 * La respuesta es la misma sea el incidente nuevo o el repetido: no delata la
 * deduplicación. Y no publica nada interno: folio, mensaje y el teléfono
 * institucional.
 *
 * Nada de lo que manda el cliente se escribe en el log.
 */
class EmergenciaCiudadanaController extends Controller
{
    /** Formulario mínimo (dirección + teléfono), en Blade puro y sin JavaScript. */
    public function pagina(): View
    {
        return view('denuncia.emergencia', [
            'formulario' => FormularioDeDenunciaData::armar(),
            'emergencia' => EmergenciaCiudadanaData::armar(),
        ]);
    }

    public function enviar(EnviarEmergenciaRequest $request, RegistroDeDenunciaCiudadana $registro, TelefonoDeEmergencia $telefono): JsonResponse|RedirectResponse
    {
        [$incidente] = $registro->registrarEmergencia($request->validated(), $request);

        if ($request->expectsJson()) {
            return response()->json([
                'folio' => $incidente->folio,
                'mensaje' => RegistroDeDenunciaCiudadana::MENSAJE_EMERGENCIA_RECIBIDA,
                'telefono' => $telefono->numero(),
                'telefonoEnlace' => $telefono->enlace(),
                // El testigo es de un solo uso: si la persona vuelve a enviar
                // desde la misma página, necesita uno nuevo.
                'testigo' => EnviarEmergenciaRequest::testigoDeTiempo(),
            ]);
        }

        // Destino fijo y nombrado: nunca sale del Referer ni de nada del cliente.
        return redirect()
            ->route('denuncia.emergencia')
            ->with([
                'folio' => $incidente->folio,
                'mensaje' => RegistroDeDenunciaCiudadana::MENSAJE_EMERGENCIA_RECIBIDA,
            ]);
    }

    /**
     * La respuesta del limitador `emergencia-ciudadana` cuando se agota un
     * cupo: no un 429 mudo, sino «llama al número».
     *
     * @param  array<string, mixed>  $cabeceras
     */
    public static function saturado(Request $request, array $cabeceras): Response
    {
        $telefono = app(TelefonoDeEmergencia::class);
        $aviso = self::avisoDeSaturacion($telefono->numero());

        if ($request->expectsJson()) {
            return response()->json([
                'message' => $aviso,
                'telefono' => $telefono->numero(),
                'telefonoEnlace' => $telefono->enlace(),
            ], 429, $cabeceras);
        }

        $respuesta = redirect()->route('denuncia.emergencia')->with('error', $aviso);

        // Mismos valores que `SinCacheSiempre`: esta respuesta nace antes de
        // que el middleware de la ruta la vea.
        $respuesta->headers->set('Cache-Control', 'private, no-store');
        $respuesta->headers->set('Pragma', 'no-cache');
        $respuesta->headers->set('Expires', '0');

        return $respuesta;
    }

    public static function avisoDeSaturacion(?string $numero): string
    {
        return $numero !== null
            ? "No pudimos recibir tu aviso en este momento. Llama ahora al {$numero}."
            : 'No pudimos recibir tu aviso en este momento. Llama ahora al 133.';
    }
}
```

**Paso 6 — `app/Providers/AppServiceProvider.php`:** agregar `use App\Http\Controllers\EmergenciaCiudadanaController;` (orden alfabético). Inmediatamente después del cierre `});` del limitador `denuncia-con-fotos` (y antes del comentario «Un fallo de /login no dejaba ningún rastro»), agregar:

```php

        /*
         * El botón «Emergencia» de la denuncia (POST /denuncia/emergencia).
         * Crea un incidente de prioridad alta sin RUT ni relato: es la puerta
         * pública más barata de abusar, así que su cupo es el más estrecho.
         *
         * EL ORDEN IMPORTA. `throttle` recorre los límites en orden, corta en
         * el primero agotado y sólo cuenta los anteriores. Con el global
         * primero, una sola conexión ya bloqueada seguiría sumando al global y
         * dejaría sin canal a toda la comuna. Por conexión PRIMERO: quien ya
         * está bloqueado no gasta el cupo de los demás.
         *
         * La llave es la huella HMAC de la IP (la misma de `ip_hash`), no la
         * IP en claro. Agotado cualquiera de los dos, la respuesta no es un
         * 429 mudo: `EmergenciaCiudadanaController::saturado()` dice «llama
         * al número». Los cupos viven en `config/denuncia.php`.
         *
         * Acá y no en el archivo de rutas: producción corre `route:cache`.
         */
        RateLimiter::for('emergencia-ciudadana', function (Request $request): array {
            $huella = hash_hmac('sha256', (string) $request->ip(), (string) config('app.key'));
            $saturado = EmergenciaCiudadanaController::saturado(...);

            return [
                Limit::perHour(max(1, (int) config('denuncia.emergencia.por_hora_por_ip', 3)))
                    ->by('emergencia-hora:'.$huella)
                    ->response($saturado),
                Limit::perMinute(max(1, (int) config('denuncia.emergencia.global_por_minuto', 20)))
                    ->by('emergencia-global')
                    ->response($saturado),
            ];
        });
```

**Paso 7 — `routes/web.php`:** agregar `use App\Http\Controllers\EmergenciaCiudadanaController;` (orden alfabético). Inmediatamente después de la ruta `denuncia.sin-js` (la que termina en `->name('denuncia.sin-js');`), agregar:

```php

// Botón «Emergencia» de la denuncia: un aviso con la ubicación del teléfono
// para quien no alcanza a llenar el formulario. UNA ruta de envío para los dos
// caminos (el botón React manda JSON; la página sin JavaScript, un POST
// clásico). Sin Inertia: `HandleInertiaRequestsPublico` sólo va en `/denuncia`.
// El limitador propio (`emergencia-ciudadana`, AppServiceProvider) es más
// estrecho que el de la denuncia y degrada a «llama al número».
Route::get('/denuncia/emergencia', [EmergenciaCiudadanaController::class, 'pagina'])
    ->middleware(['throttle:lectura-publica', 'sin-cache-siempre'])
    ->name('denuncia.emergencia');

Route::post('/denuncia/emergencia', [EmergenciaCiudadanaController::class, 'enviar'])
    ->middleware(['throttle:emergencia-ciudadana', 'sin-cache-siempre'])
    ->name('denuncia.emergencia.enviar');
```

**Paso 8 — `bootstrap/app.php`:** dentro del `$exceptions->render(function (HttpExceptionInterface $e, Request $request): ?Response {` de los 419/429, inmediatamente ANTES de la línea `if (! $request->routeIs('denuncia.registrar')) {`, agregar:

```php
            /*
             * El 419 del botón «Emergencia» en su camino SIN JavaScript: la
             * página quedó abierta y la sesión venció. «Page Expired» no le
             * dice a nadie qué hacer en una emergencia: vuelve al formulario
             * mínimo con un aviso. El camino con JavaScript pide JSON y lee el
             * código 419 por su cuenta. El 429 de esta ruta no pasa por acá:
             * lo arma el propio limitador (`EmergenciaCiudadanaController::saturado()`).
             * Destino fijo y nombrado, nunca el Referer.
             */
            if ($request->routeIs('denuncia.emergencia.enviar')) {
                if ($e->getStatusCode() !== 419 || $request->expectsJson()) {
                    return null;
                }

                $respuestaDeEmergencia = redirect()
                    ->route('denuncia.emergencia')
                    ->with('error', 'La página estuvo abierta demasiado tiempo y el envío venció por seguridad. Vuelve a enviarlo.');

                $respuestaDeEmergencia->headers->set('Cache-Control', 'private, no-store');
                $respuestaDeEmergencia->headers->set('Pragma', 'no-cache');
                $respuestaDeEmergencia->headers->set('Expires', '0');

                return $respuestaDeEmergencia;
            }

```

**Paso 9 — `app/Http/Controllers/DenunciaCiudadanaController.php`:** agregar `use App\Data\Publico\EmergenciaCiudadanaData;`. En `formulario()`, reemplazar el bloque

```php
        $formulario = FormularioDeDenunciaData::armar();

        return Inertia::render('Denuncia', [
            'formulario' => $formulario,
            'recibida' => DenunciaRecibidaData::desdeLaSesion($request),
        ])->withViewData([
            'formulario' => $formulario,
        ]);
```

por

```php
        $formulario = FormularioDeDenunciaData::armar();

        return Inertia::render('Denuncia', [
            'formulario' => $formulario,
            'recibida' => DenunciaRecibidaData::desdeLaSesion($request),
            // El botón «Emergencia»: prop aparte, con su propio testigo.
            'emergencia' => EmergenciaCiudadanaData::armar(),
        ])->withViewData([
            'formulario' => $formulario,
        ]);
```

**Paso 10 — `resources/views/denuncia/emergencia.blade.php` (crear):**

```blade
<!DOCTYPE html>
<html lang="es" class="h-full">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
    <meta name="theme-color" content="#355a63">
    {{-- No se indexa (App\Support\Indexacion: no está en config('sitio.rutas_indexables')). --}}
    <link rel="canonical" href="{{ route('denuncia') }}">
    <title>Aviso de emergencia — Municipalidad de Graneros</title>
    @vite(['resources/css/publico.css'])
</head>
<body class="min-h-full">
    {{--
        Botón «Emergencia» SIN JavaScript: sin `navigator.geolocation` no hay
        ubicación del teléfono, así que acá se pide una dirección corta y un
        teléfono opcional. Entra por la MISMA ruta que el botón de la pantalla
        React (`denuncia.emergencia.enviar`). Sin ningún <script>.

        Con folio en sesión el marco va en modo confirmación y el h1 es el de
        acá. Sin folio, el h1 es el del Hero del marco y este bloque usa h2.
    --}}
    <x-denuncia.marco
        :url-sitio="$formulario->urlSitio"
        :url-ingreso="$formulario->urlIngreso"
        :url-consulta="$formulario->urlConsulta"
        :confirmacion="session()->has('folio')"
    >
        @if (session('folio'))
            <div class="rounded-xl border-2 border-emerald-700 bg-white p-5 text-center text-slate-900">
                <h1 class="text-2xl font-semibold">Seguridad Municipal recibió tu aviso</h1>
                <p class="mt-3 text-xs uppercase tracking-wide text-slate-600">Tu número de folio</p>
                <p class="font-mono text-lg font-bold">{{ session('folio') }}</p>
                <p class="mt-3 text-sm text-slate-700">La central lo revisa ahora. Si dejaste un teléfono, pueden llamarte.</p>
                @if ($emergencia->telefonoEnlace)
                    <p class="mt-4">
                        <a href="{{ $emergencia->telefonoEnlace }}"
                           class="inline-flex min-h-11 items-center justify-center rounded-lg border-2 border-red-700 bg-white px-4 font-bold text-red-700 underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-700">
                            Llamar al {{ $emergencia->telefono }}
                        </a>
                    </p>
                @endif
                <p class="mt-4 text-sm text-slate-700">Si hay riesgo para la vida, llama también al 133.</p>
            </div>
        @else
            @if (session('error'))
                <div role="alert" class="mb-4 rounded-xl border-2 border-red-700 bg-white p-4 text-sm text-slate-800">
                    <p class="font-semibold">No pudimos enviar tu aviso</p>
                    <p class="mt-1">{{ session('error') }}</p>
                </div>
            @endif

            <form method="POST" action="{{ $emergencia->urlEnviar }}" class="space-y-4 rounded-xl border-2 border-red-700 bg-white p-4 text-slate-900 shadow">
                @csrf

                <h2 class="text-xl font-semibold">Aviso de emergencia</h2>
                <p class="text-sm text-slate-700">
                    Dinos dónde estás y Seguridad Municipal recibe el aviso de inmediato. La dirección y el
                    teléfono se usan sólo para atender este aviso.
                </p>

                @if ($emergencia->telefonoEnlace)
                    <p>
                        <a href="{{ $emergencia->telefonoEnlace }}"
                           class="inline-flex min-h-11 items-center rounded-lg px-2 font-bold text-red-700 underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-700">
                            O llama ahora al {{ $emergencia->telefono }}
                        </a>
                    </p>
                @endif

                <div>
                    <label class="block text-sm font-semibold" for="emergencia-direccion">¿Dónde estás? Dirección o referencia</label>
                    <input id="emergencia-direccion" name="direccion" type="text" required maxlength="255"
                           autocomplete="street-address" value="{{ old('direccion') }}"
                           @error('direccion') aria-invalid="true" aria-describedby="emergencia-direccion-error" @enderror
                           class="mt-1 min-h-11 w-full rounded-lg border border-slate-500 p-3">
                    @error('direccion')
                        <p id="emergencia-direccion-error" class="mt-1 text-sm text-red-700">{{ $message }}</p>
                    @enderror
                </div>

                <div>
                    <label class="block text-sm font-semibold" for="emergencia-telefono">Teléfono de contacto (opcional)</label>
                    <input id="emergencia-telefono" name="telefono" type="tel" maxlength="20"
                           autocomplete="tel" value="{{ old('telefono') }}"
                           @error('telefono') aria-invalid="true" aria-describedby="emergencia-telefono-error" @enderror
                           class="mt-1 min-h-11 w-full rounded-lg border border-slate-500 p-3">
                    @error('telefono')
                        <p id="emergencia-telefono-error" class="mt-1 text-sm text-red-700">{{ $message }}</p>
                    @enderror
                </div>

                {{-- Señuelo antiabuso: mismo marcado que el formulario de la denuncia. --}}
                <div aria-hidden="true" style="position:absolute;left:-9999px;top:auto;width:1px;height:1px;overflow:hidden;">
                    <label for="emergencia-{{ $emergencia->campoSenuelo }}">Deja este campo vacío</label>
                    <input type="text" id="emergencia-{{ $emergencia->campoSenuelo }}" name="{{ $emergencia->campoSenuelo }}" tabindex="-1" autocomplete="off">
                </div>
                <input type="hidden" name="formulario_emitido_en" value="{{ $emergencia->testigo }}">

                <button type="submit"
                        class="min-h-14 w-full rounded-lg bg-red-700 px-4 py-4 text-lg font-bold text-white focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-700">
                    Enviar aviso de emergencia
                </button>

                <p class="text-center text-sm">
                    <a href="{{ route('denuncia.sin-js') }}" class="inline-flex min-h-11 items-center underline">Volver al formulario de denuncia</a>
                </p>
            </form>
        @endif
    </x-denuncia.marco>
</body>
</html>
```

**Paso 11 — `resources/views/denuncia/partials/formulario-sin-javascript.blade.php`:** inmediatamente ANTES de la línea que abre el formulario (`<form method="POST" action="{{ $formulario->urlRegistrar }}" enctype="multipart/form-data" ...>`) y después del comentario `{{-- multipart: ... --}}`, agregar:

```blade
{{-- Botón «Emergencia» sin JavaScript: no hay geolocalización, así que lleva
     a un formulario mínimo (dirección + teléfono) que entra por la misma ruta
     que el botón de la pantalla React. Va FUERA del <form>: no es un campo. --}}
<p class="mb-4">
    <a href="{{ route('denuncia.emergencia') }}"
       class="flex min-h-14 w-full items-center justify-center rounded-lg bg-red-700 px-4 py-3 text-center text-lg font-bold text-white focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-700">
        Emergencia: avisar ahora sin llenar el formulario
    </a>
</p>
```

**Paso 12 — `resources/css/publico.css`:** inmediatamente después de la línea `@source '../views/denuncia/sin-javascript.blade.php';`, agregar:

```css
@source '../views/denuncia/emergencia.blade.php';
```

**Paso 13 — regenerar los tipos (NO se escriben a mano):**

```bash
npm run types:generate
```

Si el PHP del host no puede arrancar la aplicación, el equivalente es el mismo contenedor de los tests:

```bash
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD":/app -w /app -e APP_ENV=testing -e HOME=/tmp -e APP_KEY=base64:+A0IapKPysnyJW1OnqAv4M04yBa1ztJGPm1iQZ7yXYs= --entrypoint php seguridad-graneros-app artisan typescript:transform
```

Resultado esperado: `resources/js/consola/types/generated.d.ts` gana, dentro de `namespace Publico {`, un `export type EmergenciaCiudadanaData = { ... }` con los siete campos, y no cambia nada más. Comprobarlo con `git diff --stat -- resources/js/consola/types/generated.d.ts`. Quien juzga es `tests/Feature/TiposGeneradosAlDiaTest.php`.

**Paso 14 — verde y vecinos:**

```bash
bash "$S/verificar.sh" emergencia-en-la-denuncia 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/EmergenciaCiudadanaTest.php tests/Feature/Publico/RegistroDeEmergenciaTest.php'
bash "$S/verificar.sh" emergencia-en-la-denuncia 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/InertiaVaSoloDondeCorrespondeTest.php tests/Feature/ErroresDeLaDenunciaTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php tests/Feature/LimitadoresDelCanalCiudadanoTest.php tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php tests/Feature/AccesibilidadPublicaTest.php tests/Feature/AccesibilidadFormularioSinJavascriptTest.php tests/Feature/CabecerasDeSeguridadTest.php tests/Feature/TiposGeneradosAlDiaTest.php tests/Feature/CanalCiudadanoTest.php'
bash "$S/verificar.sh" emergencia-en-la-denuncia 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico'
bash "$S/verificar.sh" emergencia-en-la-denuncia 3 'npx tsc --noEmit'
bash "$S/verificar.sh" emergencia-en-la-denuncia 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Requests/EnviarEmergenciaRequest.php app/Data/Publico/EmergenciaCiudadanaData.php app/Http/Controllers/EmergenciaCiudadanaController.php app/Http/Controllers/DenunciaCiudadanaController.php app/Providers/AppServiceProvider.php bootstrap/app.php routes/web.php'
bash "$S/verificar.sh" emergencia-en-la-denuncia 3 './vendor/bin/pint --test app/Http/Requests/EnviarEmergenciaRequest.php app/Data/Publico/EmergenciaCiudadanaData.php app/Http/Controllers/EmergenciaCiudadanaController.php app/Http/Controllers/DenunciaCiudadanaController.php app/Providers/AppServiceProvider.php bootstrap/app.php routes/web.php tests/Feature/Publico/EmergenciaCiudadanaTest.php'
```

Esperado: `exit=0` en los seis.

**Paso 15 — commit:**

```bash
git add -- tests/Feature/Publico/EmergenciaCiudadanaTest.php app/Http/Requests/EnviarEmergenciaRequest.php app/Data/Publico/EmergenciaCiudadanaData.php app/Http/Controllers/EmergenciaCiudadanaController.php resources/views/denuncia/emergencia.blade.php
git commit --only -- tests/Feature/Publico/EmergenciaCiudadanaTest.php app/Http/Requests/EnviarEmergenciaRequest.php app/Data/Publico/EmergenciaCiudadanaData.php app/Http/Controllers/EmergenciaCiudadanaController.php resources/views/denuncia/emergencia.blade.php routes/web.php app/Providers/AppServiceProvider.php bootstrap/app.php app/Http/Controllers/DenunciaCiudadanaController.php resources/views/denuncia/partials/formulario-sin-javascript.blade.php resources/css/publico.css resources/js/consola/types/generated.d.ts -m "feat(denuncia): ruta pública de emergencia con limitador propio y camino sin JavaScript"
```

**Aceptación:**

- JSON con coordenadas válidas → 200 con folio; fuera de rango o de la comuna → 422 y ningún incidente.
- Cuarto aviso de la hora desde la misma conexión → 429 con el teléfono; una conexión bloqueada no gasta el cupo global.
- Aviso repetido → éxito con el mismo folio.
- Nada de lo enviado aparece en el log.
- Sin JavaScript: formulario mínimo, redirección y confirmación con folio y `tel:1511`.
- `Permissions-Policy` permite `geolocation=(self)` en las rutas de la denuncia.

## Tarea 4: el botón «Emergencia» en la pantalla React

**Archivos:**

- Nuevo: `resources/js/publico/components/denuncia/Emergencia.test.tsx`
- Nuevo: `resources/js/publico/pages/Denuncia.emergencia.test.tsx`
- Nuevo: `resources/js/publico/components/denuncia/Emergencia.tsx`
- Modificar: `resources/js/publico/pages/Denuncia.tsx`

**Contrato:**

- `<Emergencia emergencia={App.Data.Publico.EmergenciaCiudadanaData} />`.
- Cerrado: una tarjeta con el botón «Emergencia» (alto mínimo 56 px, texto blanco sobre `--sp-err`, ícono + texto: no depende del color).
- Al pulsarlo: diálogo (`role="dialog"`, `aria-modal="true"`) con la línea de consentimiento, teléfono opcional, «Enviar aviso de emergencia» y «Cancelar». El foco entra al título, queda atrapado (Tab y Mayús+Tab dan la vuelta), `Esc` cierra y el foco vuelve al botón.
- «Enviar…» llama a `navigator.geolocation.getCurrentPosition(ok, error, { enableHighAccuracy: true, timeout: 10000, maximumAge: 0 })`.
  - Éxito → `fetch` POST JSON a `emergencia.urlEnviar` con `latitud`, `longitud`, `precision`, `telefono`, `direccion: null`, el señuelo vacío y el testigo.
  - Permiso negado, tiempo agotado, error o navegador sin geolocalización → **no envía**: muestra el campo «¿Dónde estás?» y el enlace `tel:`; al enviar manda `direccion` con `latitud` y `longitud` en `null`.
- Respuestas: 200 → «Seguridad Municipal recibió tu aviso» + folio + `tel:`; 422 → el primer mensaje del servidor (si es de `latitud`/`longitud`, pasa al campo de dirección); 429 → el mensaje del servidor + `tel:`; 419 → «recarga la página»; red caída → mensaje + `tel:`.
- Estados anunciados: una región `role="status"` (`aria-live="polite"`) para «Buscando tu ubicación…» y «Enviando tu aviso…»; los errores con `role="alert"`.
- `Denuncia.tsx` acepta la prop **opcional** `emergencia` y dibuja el botón encima del formulario sólo cuando viene y no hay confirmación.

**Paso 1 — los tests, completos.**

Crear `resources/js/publico/components/denuncia/Emergencia.test.tsx`:

```tsx
/**
 * EL BOTÓN «EMERGENCIA» DE LA DENUNCIA.
 *
 * Qué se afirma: lo que el componente ENVÍA y lo que NO envía. Con ubicación,
 * sale un POST con las coordenadas; sin ubicación (permiso negado, tiempo
 * agotado) no sale nada hasta que la persona escribe dónde está. Y el diálogo
 * se puede usar sin ratón: foco atrapado, Esc cierra.
 *
 * `navigator.geolocation` y `fetch` son los dos únicos bordes que se
 * sustituyen: el resto es el componente de producción.
 */
import { fireEvent, render, screen, waitFor } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { Emergencia } from './Emergencia';

type AlObtener = (posicion: GeolocationPosition) => void;
type AlFallar = (error: GeolocationPositionError) => void;

function propsDeEmergencia(cambios: Partial<App.Data.Publico.EmergenciaCiudadanaData> = {}): App.Data.Publico.EmergenciaCiudadanaData {
    return {
        urlEnviar: '/denuncia/emergencia',
        urlSinJavascript: '/denuncia/emergencia',
        telefono: '1511',
        telefonoEnlace: 'tel:1511',
        campoSenuelo: 'pagina_web',
        testigo: 'testigo-de-emergencia',
        // Cero: el test no espera el mínimo del antiabuso.
        segundosMinimos: 0,
        ...cambios,
    };
}

function respuesta(estado: number, cuerpo: Record<string, unknown>): Response {
    return { ok: estado >= 200 && estado < 300, status: estado, json: async () => cuerpo } as unknown as Response;
}

const pedirPosicion = vi.fn();
const enviar = vi.fn();

function conUbicacion(latitud: number, longitud: number, precision: number): void {
    pedirPosicion.mockImplementation((alObtener: AlObtener) => {
        alObtener({ coords: { latitude: latitud, longitude: longitud, accuracy: precision } } as GeolocationPosition);
    });
}

function sinUbicacion(codigo: number): void {
    pedirPosicion.mockImplementation((_alObtener: AlObtener, alFallar: AlFallar) => {
        alFallar({ code: codigo, message: 'sin ubicación' } as GeolocationPositionError);
    });
}

function cuerpoEnviado(indice = 0): Record<string, unknown> {
    return JSON.parse(String((enviar.mock.calls[indice][1] as RequestInit).body)) as Record<string, unknown>;
}

function abrirYEnviar(): void {
    fireEvent.click(screen.getByRole('button', { name: /^Emergencia/ }));
    fireEvent.click(screen.getByRole('button', { name: 'Enviar aviso de emergencia' }));
}

beforeEach(() => {
    pedirPosicion.mockReset();
    enviar.mockReset();
    Object.defineProperty(navigator, 'geolocation', { configurable: true, value: { getCurrentPosition: pedirPosicion } });
    vi.stubGlobal('fetch', enviar);
    document.cookie = 'XSRF-TOKEN=testigo%3Dcsrf';
});

afterEach(() => {
    vi.unstubAllGlobals();
});

describe('el botón de emergencia', () => {
    it('cerrado: muestra el botón y ningún diálogo, y no pide nada al navegador', () => {
        render(<Emergencia emergencia={propsDeEmergencia()} />);

        expect(screen.getByRole('button', { name: /^Emergencia/ })).toBeTruthy();
        expect(screen.queryByRole('dialog')).toBeNull();
        expect(pedirPosicion).not.toHaveBeenCalled();
        expect(enviar).not.toHaveBeenCalled();
    });

    it('al abrir explica qué se envía y a quién, y todavía no pide la ubicación', () => {
        render(<Emergencia emergencia={propsDeEmergencia()} />);

        fireEvent.click(screen.getByRole('button', { name: /^Emergencia/ }));

        const dialogo = screen.getByRole('dialog');
        expect(dialogo.getAttribute('aria-modal')).toBe('true');
        expect(dialogo.textContent).toContain('ubicación de este teléfono');
        expect(dialogo.textContent).toContain('Seguridad Municipal');
        expect(pedirPosicion).not.toHaveBeenCalled();
    });

    it('éxito: pide la ubicación con alta precisión y 10 s, envía las coordenadas y muestra el folio', async () => {
        conUbicacion(-34.0672, -70.7271, 35.4);
        enviar.mockResolvedValue(respuesta(200, {
            folio: '2026-000321',
            mensaje: 'Seguridad Municipal recibió tu aviso.',
            telefono: '1511',
            telefonoEnlace: 'tel:1511',
            testigo: 'testigo-nuevo',
        }));

        render(<Emergencia emergencia={propsDeEmergencia()} />);
        fireEvent.click(screen.getByRole('button', { name: /^Emergencia/ }));
        fireEvent.change(screen.getByLabelText(/Teléfono de contacto/), { target: { value: '+56 9 1234 5678' } });
        fireEvent.click(screen.getByRole('button', { name: 'Enviar aviso de emergencia' }));

        expect(await screen.findByText('Seguridad Municipal recibió tu aviso')).toBeTruthy();
        expect(screen.getByText('2026-000321')).toBeTruthy();
        expect(screen.getByRole('link', { name: /1511/ }).getAttribute('href')).toBe('tel:1511');

        expect(pedirPosicion).toHaveBeenCalledTimes(1);
        expect(pedirPosicion.mock.calls[0][2]).toEqual({ enableHighAccuracy: true, timeout: 10_000, maximumAge: 0 });

        expect(enviar).toHaveBeenCalledTimes(1);
        const [url, opciones] = enviar.mock.calls[0] as [string, RequestInit];
        const cabeceras = opciones.headers as Record<string, string>;
        expect(url).toBe('/denuncia/emergencia');
        expect(opciones.method).toBe('POST');
        expect(opciones.credentials).toBe('same-origin');
        expect(cabeceras.Accept).toBe('application/json');
        expect(cabeceras['X-XSRF-TOKEN']).toBe('testigo=csrf');
        expect(cuerpoEnviado()).toEqual({
            latitud: -34.0672,
            longitud: -70.7271,
            precision: 35,
            telefono: '+56 9 1234 5678',
            direccion: null,
            pagina_web: '',
            formulario_emitido_en: 'testigo-de-emergencia',
        });
    });

    it('permiso denegado: no envía nada, pide la dirección y muestra el teléfono', async () => {
        sinUbicacion(1);

        render(<Emergencia emergencia={propsDeEmergencia()} />);
        abrirYEnviar();

        expect(await screen.findByLabelText(/Dónde estás/)).toBeTruthy();
        expect(enviar).not.toHaveBeenCalled();
        expect(screen.getByRole('link', { name: /1511/ }).getAttribute('href')).toBe('tel:1511');
    });

    it('permiso denegado y después la dirección: envía la dirección, sin coordenadas', async () => {
        sinUbicacion(1);
        enviar.mockResolvedValue(respuesta(200, { folio: '2026-000322', mensaje: 'ok', telefono: '1511', telefonoEnlace: 'tel:1511', testigo: 't2' }));

        render(<Emergencia emergencia={propsDeEmergencia()} />);
        abrirYEnviar();

        // Sin dirección no sale nada.
        fireEvent.click(await screen.findByRole('button', { name: 'Enviar aviso de emergencia' }));
        expect(enviar).not.toHaveBeenCalled();
        expect(screen.getByRole('alert').textContent).toContain('Escribe dónde estás');

        fireEvent.change(screen.getByLabelText(/Dónde estás/), { target: { value: 'Santa Julia con Rafael Carvallo' } });
        fireEvent.click(screen.getByRole('button', { name: 'Enviar aviso de emergencia' }));

        expect(await screen.findByText('2026-000322')).toBeTruthy();
        expect(cuerpoEnviado()).toMatchObject({ latitud: null, longitud: null, precision: null, direccion: 'Santa Julia con Rafael Carvallo' });
    });

    it('tiempo agotado: tampoco envía a ciegas', async () => {
        sinUbicacion(3);

        render(<Emergencia emergencia={propsDeEmergencia()} />);
        abrirYEnviar();

        expect(await screen.findByLabelText(/Dónde estás/)).toBeTruthy();
        expect(enviar).not.toHaveBeenCalled();
    });

    it('navegador sin geolocalización: va directo a pedir la dirección', async () => {
        Object.defineProperty(navigator, 'geolocation', { configurable: true, value: undefined });

        render(<Emergencia emergencia={propsDeEmergencia()} />);
        abrirYEnviar();

        expect(await screen.findByLabelText(/Dónde estás/)).toBeTruthy();
        expect(enviar).not.toHaveBeenCalled();
    });

    it('un teléfono mal escrito se avisa antes de pedir la ubicación', () => {
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        fireEvent.click(screen.getByRole('button', { name: /^Emergencia/ }));
        fireEvent.change(screen.getByLabelText(/Teléfono de contacto/), { target: { value: '12345' } });
        fireEvent.click(screen.getByRole('button', { name: 'Enviar aviso de emergencia' }));

        expect(screen.getByRole('alert').textContent).toContain('Revisa tu teléfono');
        expect(pedirPosicion).not.toHaveBeenCalled();
        expect(enviar).not.toHaveBeenCalled();
    });

    it('canal saturado (429): muestra el mensaje del servidor y el teléfono', async () => {
        conUbicacion(-34.0672, -70.7271, 20);
        enviar.mockResolvedValue(respuesta(429, { message: 'No pudimos recibir tu aviso en este momento. Llama ahora al 1511.', telefono: '1511', telefonoEnlace: 'tel:1511' }));

        render(<Emergencia emergencia={propsDeEmergencia()} />);
        abrirYEnviar();

        await waitFor(() => expect(screen.getByRole('alert').textContent).toContain('Llama ahora al 1511'));
        expect(screen.getByRole('link', { name: /1511/ }).getAttribute('href')).toBe('tel:1511');
    });

    it('ubicación fuera de la comuna (422): muestra el motivo y deja escribir la dirección', async () => {
        conUbicacion(-33.4489, -70.6693, 20);
        enviar.mockResolvedValue(respuesta(422, { message: 'x', errors: { latitud: ['Tu ubicación está fuera de la comuna de Graneros. Si es una emergencia, llama al 133.'] } }));

        render(<Emergencia emergencia={propsDeEmergencia()} />);
        abrirYEnviar();

        await waitFor(() => expect(screen.getByRole('alert').textContent).toContain('fuera de la comuna'));
        expect(screen.getByLabelText(/Dónde estás/)).toBeTruthy();
    });

    it('sesión vencida (419) y red caída: lo dice y ofrece el teléfono', async () => {
        conUbicacion(-34.0672, -70.7271, 20);
        enviar.mockResolvedValueOnce(respuesta(419, { message: 'CSRF token mismatch.' }));

        render(<Emergencia emergencia={propsDeEmergencia()} />);
        abrirYEnviar();

        await waitFor(() => expect(screen.getByRole('alert').textContent).toContain('Recarga la página'));

        enviar.mockRejectedValueOnce(new TypeError('Failed to fetch'));
        fireEvent.click(screen.getByRole('button', { name: 'Enviar aviso de emergencia' }));

        await waitFor(() => expect(screen.getByRole('alert').textContent).toContain('Revisa tu conexión'));
        expect(screen.getByRole('link', { name: /1511/ })).toBeTruthy();
    });

    it('anuncia que está buscando la ubicación en una región viva', () => {
        // El navegador todavía no contesta.
        pedirPosicion.mockImplementation(() => undefined);

        render(<Emergencia emergencia={propsDeEmergencia()} />);
        abrirYEnviar();

        const estado = screen.getByRole('status');
        expect(estado.getAttribute('aria-live')).toBe('polite');
        expect(estado.textContent).toContain('Buscando tu ubicación');
    });

    it('sin teléfono configurado no dibuja ningún enlace tel:', async () => {
        sinUbicacion(1);

        render(<Emergencia emergencia={propsDeEmergencia({ telefono: null, telefonoEnlace: null })} />);
        abrirYEnviar();

        await screen.findByLabelText(/Dónde estás/);
        expect(document.querySelector('a[href^="tel:"]')).toBeNull();
    });

    it('usa el testigo nuevo que devuelve el servidor en un segundo envío', async () => {
        conUbicacion(-34.0672, -70.7271, 20);
        enviar.mockResolvedValue(respuesta(200, { folio: '2026-000400', mensaje: 'ok', telefono: '1511', telefonoEnlace: 'tel:1511', testigo: 'testigo-nuevo' }));

        render(<Emergencia emergencia={propsDeEmergencia()} />);
        abrirYEnviar();
        await screen.findByText('2026-000400');

        fireEvent.click(screen.getByRole('button', { name: 'Cerrar' }));
        abrirYEnviar();

        await waitFor(() => expect(enviar).toHaveBeenCalledTimes(2));
        expect(cuerpoEnviado(1).formulario_emitido_en).toBe('testigo-nuevo');
    });
});

describe('el diálogo se usa sin ratón', () => {
    it('al abrir, el foco entra al título del diálogo', () => {
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        fireEvent.click(screen.getByRole('button', { name: /^Emergencia/ }));

        expect(document.activeElement).toBe(screen.getByRole('heading', { name: 'Aviso de emergencia' }));
    });

    it('Esc cierra y devuelve el foco al botón', () => {
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        const boton = screen.getByRole('button', { name: /^Emergencia/ });
        fireEvent.click(boton);

        fireEvent.keyDown(screen.getByRole('dialog'), { key: 'Escape' });

        expect(screen.queryByRole('dialog')).toBeNull();
        expect(document.activeElement).toBe(boton);
    });

    it('«Cancelar» también cierra, y nunca se pidió la ubicación', () => {
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        fireEvent.click(screen.getByRole('button', { name: /^Emergencia/ }));
        fireEvent.click(screen.getByRole('button', { name: 'Cancelar' }));

        expect(screen.queryByRole('dialog')).toBeNull();
        expect(pedirPosicion).not.toHaveBeenCalled();
    });

    it('el foco queda atrapado: Tab en el último vuelve al primero y Mayús+Tab en el primero va al último', () => {
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        fireEvent.click(screen.getByRole('button', { name: /^Emergencia/ }));

        const dialogo = screen.getByRole('dialog');
        const primero = screen.getByLabelText(/Teléfono de contacto/);
        const ultimo = screen.getByRole('link', { name: /1511/ });

        ultimo.focus();
        fireEvent.keyDown(dialogo, { key: 'Tab' });
        expect(document.activeElement).toBe(primero);

        fireEvent.keyDown(dialogo, { key: 'Tab', shiftKey: true });
        expect(document.activeElement).toBe(ultimo);
    });

    it('el botón de emergencia mide al menos 44 px de alto por clase y no depende sólo del color', () => {
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        const boton = screen.getByRole('button', { name: /^Emergencia/ });

        expect(boton.className).toContain('min-h-14');
        expect(boton.className).toContain('focus-visible:outline-2');
        expect(boton.querySelector('svg[aria-hidden="true"]')).not.toBeNull();
        expect(boton.textContent).toContain('Emergencia');
    });
});
```

Crear `resources/js/publico/pages/Denuncia.emergencia.test.tsx`:

```tsx
/**
 * LA PÁGINA DIBUJA EL BOTÓN DE EMERGENCIA CUANDO EL SERVIDOR LO ENTREGA.
 *
 * `Emergencia.test.tsx` prueba el componente a solas. Acá se cruza el límite:
 * que `pages/Denuncia` lo monte con la prop `emergencia`, encima del
 * formulario, y que no aparezca ni sin la prop ni en la pantalla del folio.
 */
import { render, screen } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import Denuncia from './Denuncia';

vi.mock('@inertiajs/react', async (importarOriginal) => {
    const real = await importarOriginal<typeof import('@inertiajs/react')>();

    return {
        ...real,
        usePage: () => ({ props: {} }),
    };
});

function formularioDePrueba(): App.Data.Publico.FormularioDeDenunciaData {
    return {
        tipos: [{ id: 1, nombre: 'Robo', grupo: 'Contra la propiedad', ayuda: 'Con violencia, intimidación o fuerza.', desvioA: null }],
        avisoPrivacidad: 'Tus datos los trata la Municipalidad de Graneros.',
        conservacionDias: 365,
        correoContacto: 'privacidad@ejemplo.cl',
        urlRegistrar: '/denuncia',
        urlSinJavascript: '/denuncia/sin-javascript',
        urlConsulta: '/consultar',
        urlSitio: '/',
        urlIngreso: '/ingresar',
        campoSenuelo: 'pagina_web',
        testigo: 'testigo-de-prueba',
        urlCalles: '/denuncia/calles',
        urlEstiloMapa: '/teselas/estilo.json',
        maximoFotos: 3,
        maximoMbPorFoto: 8,
        avisoFotos: 'No subas fotos de otras personas reconocibles.',
    };
}

const emergencia: App.Data.Publico.EmergenciaCiudadanaData = {
    urlEnviar: '/denuncia/emergencia',
    urlSinJavascript: '/denuncia/emergencia',
    telefono: '1511',
    telefonoEnlace: 'tel:1511',
    campoSenuelo: 'pagina_web',
    testigo: 'testigo-de-emergencia',
    segundosMinimos: 0,
};

describe('la página de la denuncia y el botón de emergencia', () => {
    it('con la prop, el botón va antes del formulario', () => {
        render(<Denuncia formulario={formularioDePrueba()} recibida={null} emergencia={emergencia} />);

        const boton = screen.getByRole('button', { name: /^Emergencia/ });
        const formulario = document.querySelector('form') as HTMLFormElement;

        expect(boton.compareDocumentPosition(formulario) & Node.DOCUMENT_POSITION_FOLLOWING).toBeTruthy();
    });

    it('sin la prop no hay botón', () => {
        render(<Denuncia formulario={formularioDePrueba()} recibida={null} />);

        expect(screen.queryByRole('button', { name: /^Emergencia/ })).toBeNull();
    });

    it('en la pantalla del folio no hay botón de emergencia', () => {
        const recibida = { folio: '2026-000123', mensaje: 'Recibimos tu aviso.' } as App.Data.Publico.DenunciaRecibidaData;

        render(<Denuncia formulario={formularioDePrueba()} recibida={recibida} emergencia={emergencia} />);

        expect(screen.queryByRole('button', { name: /^Emergencia/ })).toBeNull();
    });
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" emergencia-en-la-denuncia 4 --rojo 'npx vitest run resources/js/publico/components/denuncia/Emergencia.test.tsx resources/js/publico/pages/Denuncia.emergencia.test.tsx'
```

**Paso 3 — `resources/js/publico/components/denuncia/Emergencia.tsx` (crear):**

```tsx
/*
 * El botón «Emergencia» de la denuncia: para quien no alcanza a llenar el
 * formulario. Envía la ubicación del teléfono a `emergencia.urlEnviar`
 * (POST /denuncia/emergencia) con `fetch` y lee JSON: esta ruta NO es de
 * Inertia.
 *
 * Reglas que no se aflojan:
 *  - No se pide la ubicación hasta que la persona pulsa «Enviar aviso de
 *    emergencia» después de leer qué se envía y a quién (Ley 21.719).
 *  - Sin ubicación NO se envía a ciegas: se pide una dirección corta y se
 *    muestra el teléfono de emergencia.
 *  - Nada se escribe en la consola ni se guarda en el navegador.
 *  - El diálogo atrapa el foco, cierra con Esc y devuelve el foco al botón.
 *    No usa <dialog>.showModal(): jsdom no lo implementa y quedaría sin test.
 */
import { useEffect, useId, useRef, useState, type KeyboardEvent } from 'react';
import { MENSAJE_TELEFONO_INVALIDO, telefonoValido } from '../../lib/telefono';
import { IconoAlerta, Spinner } from './iconos';

type Fase = 'cerrado' | 'confirmar' | 'ubicando' | 'sin-ubicacion' | 'enviando' | 'recibido';

type Recibido = { folio: string; mensaje: string };

type Lugar = { latitud: number; longitud: number; precision: number | null } | { direccion: string };

const SIN_UBICACION = 'No pudimos usar la ubicación de este teléfono. Escribe dónde estás para enviar el aviso.';
const SIN_CONEXION = 'No pudimos enviar tu aviso. Revisa tu conexión y vuelve a intentarlo.';
const SESION_VENCIDA = 'La página estuvo abierta demasiado tiempo. Recarga la página y vuelve a intentarlo.';

const botonPrincipal =
    'inline-flex min-h-14 w-full items-center justify-center gap-2 rounded-lg bg-[var(--sp-err)] px-4 py-3 text-lg font-bold text-white transition-colors duration-150 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-err)] disabled:cursor-progress disabled:opacity-80';
const botonSecundario =
    'inline-flex min-h-11 w-full items-center justify-center rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] px-4 py-2 font-medium text-[var(--sp-tinta)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]';
const control =
    'mt-1 min-h-11 w-full rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] px-3 py-2 text-[var(--sp-tinta)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]';

/** El valor de la cookie XSRF-TOKEN, que Laravel acepta en la cabecera X-XSRF-TOKEN. */
function testigoCsrf(): string {
    const par = document.cookie.split('; ').find((cookie) => cookie.startsWith('XSRF-TOKEN='));

    return par ? decodeURIComponent(par.slice('XSRF-TOKEN='.length)) : '';
}

function esperar(milisegundos: number): Promise<void> {
    return milisegundos <= 0 ? Promise.resolve() : new Promise((resolver) => window.setTimeout(resolver, milisegundos));
}

export function Emergencia({ emergencia }: { emergencia: App.Data.Publico.EmergenciaCiudadanaData }) {
    const id = useId();
    const [fase, setFase] = useState<Fase>('cerrado');
    // A qué formulario se vuelve si el envío falla: el de confirmación o el de dirección.
    const [origen, setOrigen] = useState<'confirmar' | 'sin-ubicacion'>('confirmar');
    const [telefono, setTelefono] = useState('');
    const [direccion, setDireccion] = useState('');
    const [error, setError] = useState<string | null>(null);
    const [recibido, setRecibido] = useState<Recibido | null>(null);
    const [numero, setNumero] = useState({ telefono: emergencia.telefono, enlace: emergencia.telefonoEnlace });

    // El testigo es de un solo uso: se repone con el de las props o con el que
    // devuelve el servidor tras un envío. `emitidoEn` mide el mínimo del antiabuso.
    const testigo = useRef(emergencia.testigo);
    const emitidoEn = useRef(Date.now());

    const abrirRef = useRef<HTMLButtonElement | null>(null);
    const dialogoRef = useRef<HTMLDivElement | null>(null);
    const tituloRef = useRef<HTMLHeadingElement | null>(null);

    const abierto = fase !== 'cerrado';
    const ocupado = fase === 'ubicando' || fase === 'enviando';

    useEffect(() => {
        testigo.current = emergencia.testigo;
        emitidoEn.current = Date.now();
    }, [emergencia.testigo]);

    // Al abrir y al cambiar de paso, el foco va al título del diálogo: quien
    // no ve la pantalla escucha de inmediato en qué paso está.
    useEffect(() => {
        if (fase === 'confirmar' || fase === 'sin-ubicacion' || fase === 'recibido') {
            tituloRef.current?.focus();
        }
    }, [fase]);

    function abrir() {
        setError(null);
        setRecibido(null);
        setOrigen('confirmar');
        setFase('confirmar');
    }

    function cerrar() {
        setFase('cerrado');
        setError(null);
        abrirRef.current?.focus();
    }

    function alTeclear(evento: KeyboardEvent<HTMLDivElement>) {
        if (evento.key === 'Escape') {
            // Mientras se busca la ubicación o se envía no se cierra: el
            // resultado (el folio o el error) no puede perderse.
            if (!ocupado) {
                evento.preventDefault();
                cerrar();
            }

            return;
        }

        if (evento.key !== 'Tab' || !dialogoRef.current) {
            return;
        }

        const enfocables = Array.from(
            dialogoRef.current.querySelectorAll<HTMLElement>('a[href], button:not([disabled]), input:not([disabled])'),
        );

        if (enfocables.length === 0) {
            evento.preventDefault();

            return;
        }

        const primero = enfocables[0];
        const ultimo = enfocables[enfocables.length - 1];
        const activo = document.activeElement;

        if (evento.shiftKey && (activo === primero || activo === tituloRef.current)) {
            evento.preventDefault();
            ultimo.focus();
        } else if (!evento.shiftKey && activo === ultimo) {
            evento.preventDefault();
            primero.focus();
        }
    }

    function telefonoListo(): boolean {
        const limpio = telefono.trim();

        if (limpio !== '' && !telefonoValido(limpio)) {
            setError(MENSAJE_TELEFONO_INVALIDO);

            return false;
        }

        return true;
    }

    function pedirUbicacionYEnviar() {
        setError(null);

        if (!telefonoListo()) {
            return;
        }

        if (!navigator.geolocation) {
            pasarADireccion(SIN_UBICACION);

            return;
        }

        setFase('ubicando');

        navigator.geolocation.getCurrentPosition(
            (posicion) => {
                void enviar(
                    {
                        latitud: posicion.coords.latitude,
                        longitud: posicion.coords.longitude,
                        precision: Number.isFinite(posicion.coords.accuracy) ? Math.round(posicion.coords.accuracy) : null,
                    },
                    'confirmar',
                );
            },
            // Permiso negado, sin señal o tiempo agotado: no se envía a ciegas.
            () => pasarADireccion(SIN_UBICACION),
            { enableHighAccuracy: true, timeout: 10_000, maximumAge: 0 },
        );
    }

    function pasarADireccion(motivo: string) {
        setOrigen('sin-ubicacion');
        setError(motivo);
        setFase('sin-ubicacion');
    }

    function enviarConDireccion() {
        setError(null);

        if (!telefonoListo()) {
            return;
        }

        const lugar = direccion.trim();

        if (lugar === '') {
            setError('Escribe dónde estás: una dirección o una referencia.');

            return;
        }

        void enviar({ direccion: lugar.slice(0, 255) }, 'sin-ubicacion');
    }

    async function enviar(lugar: Lugar, desde: 'confirmar' | 'sin-ubicacion') {
        setOrigen(desde);
        setFase('enviando');

        // El servidor rechaza un envío hecho antes de `segundosMinimos` desde
        // que emitió el testigo (antiabuso): se espera lo que falte.
        if (emergencia.segundosMinimos > 0) {
            await esperar(emergencia.segundosMinimos * 1000 + 500 - (Date.now() - emitidoEn.current));
        }

        const conCoordenadas = 'latitud' in lugar;

        try {
            const respuesta = await fetch(emergencia.urlEnviar, {
                method: 'POST',
                credentials: 'same-origin',
                headers: {
                    Accept: 'application/json',
                    'Content-Type': 'application/json',
                    'X-Requested-With': 'XMLHttpRequest',
                    'X-XSRF-TOKEN': testigoCsrf(),
                },
                body: JSON.stringify({
                    latitud: conCoordenadas ? lugar.latitud : null,
                    longitud: conCoordenadas ? lugar.longitud : null,
                    precision: conCoordenadas ? lugar.precision : null,
                    telefono: telefono.trim() === '' ? null : telefono.trim(),
                    direccion: conCoordenadas ? null : lugar.direccion,
                    [emergencia.campoSenuelo]: '',
                    formulario_emitido_en: testigo.current,
                }),
            });

            if (respuesta.status === 419) {
                setError(SESION_VENCIDA);
                setFase(desde);

                return;
            }

            const datos = (await respuesta.json().catch(() => ({}))) as {
                folio?: string;
                mensaje?: string;
                message?: string;
                telefono?: string | null;
                telefonoEnlace?: string | null;
                testigo?: string;
                errors?: Record<string, string[]>;
            };

            if ('telefono' in datos && 'telefonoEnlace' in datos) {
                setNumero({ telefono: datos.telefono ?? null, enlace: datos.telefonoEnlace ?? null });
            }

            if (respuesta.ok && typeof datos.folio === 'string') {
                if (typeof datos.testigo === 'string') {
                    testigo.current = datos.testigo;
                    emitidoEn.current = Date.now();
                }

                setRecibido({ folio: datos.folio, mensaje: datos.mensaje ?? '' });
                setError(null);
                setFase('recibido');

                return;
            }

            if (respuesta.status === 422 && datos.errors) {
                const fueraDeLugar = datos.errors.latitud?.[0] ?? datos.errors.longitud?.[0];

                if (fueraDeLugar) {
                    pasarADireccion(fueraDeLugar);

                    return;
                }

                setError(Object.values(datos.errors)[0]?.[0] ?? SIN_CONEXION);
                setFase(desde);

                return;
            }

            if (respuesta.status === 429) {
                setError(typeof datos.message === 'string' && datos.message !== '' ? datos.message : SIN_CONEXION);
                setFase(desde);

                return;
            }

            setError(SIN_CONEXION);
            setFase(desde);
        } catch {
            setError(SIN_CONEXION);
            setFase(desde);
        }
    }

    const enlaceDeTelefono = numero.enlace && numero.telefono ? (
        <a
            href={numero.enlace}
            className="inline-flex min-h-11 w-full items-center justify-center rounded-lg border-2 border-[var(--sp-err)] bg-[var(--sp-sup)] px-4 py-2 font-bold text-[var(--sp-err)] underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-err)]"
        >
            Llamar al {numero.telefono}
        </a>
    ) : null;

    const pidiendoDireccion = fase === 'sin-ubicacion' || (ocupado && origen === 'sin-ubicacion');

    return (
        <section aria-labelledby={`${id}-tarjeta`} className="rounded-2xl border-2 border-[var(--sp-err)] bg-[var(--sp-sup)] p-4 shadow-sm sm:p-5">
            <h2 id={`${id}-tarjeta`} className="font-semibold text-[var(--sp-tinta)]">
                ¿No alcanzas a llenar el formulario?
            </h2>
            <p className="mt-1 text-sm text-[var(--sp-gris)]">
                Avisa ahora con la ubicación de este teléfono. Seguridad Municipal recibe el aviso de inmediato.
            </p>
            <button ref={abrirRef} type="button" onClick={abrir} aria-haspopup="dialog" className={`${botonPrincipal} mt-3`}>
                <IconoAlerta />
                Emergencia
            </button>

            {abierto && (
                <div className="fixed inset-0 z-50 flex items-end justify-center bg-black/60 p-4 sm:items-center">
                    <div
                        ref={dialogoRef}
                        role="dialog"
                        aria-modal="true"
                        aria-labelledby={`${id}-titulo`}
                        onKeyDown={alTeclear}
                        className="max-h-full w-full max-w-md overflow-y-auto rounded-2xl bg-[var(--sp-sup)] p-5 text-[var(--sp-tinta)] shadow-xl"
                    >
                        <h2 id={`${id}-titulo`} ref={tituloRef} tabIndex={-1} className="text-xl font-semibold outline-none">
                            {fase === 'recibido' ? 'Seguridad Municipal recibió tu aviso' : 'Aviso de emergencia'}
                        </h2>

                        {/* Lo que está pasando, para quien no ve la pantalla. */}
                        <p role="status" aria-live="polite" className="mt-2 flex min-h-6 items-center gap-2 text-sm font-medium">
                            {fase === 'ubicando' && (
                                <>
                                    <Spinner />
                                    Buscando tu ubicación…
                                </>
                            )}
                            {fase === 'enviando' && (
                                <>
                                    <Spinner />
                                    Enviando tu aviso…
                                </>
                            )}
                        </p>

                        {error && (
                            <p role="alert" className="mt-2 rounded-lg border-2 border-[var(--sp-err)] p-3 text-sm font-medium">
                                {error}
                            </p>
                        )}

                        {fase === 'recibido' && recibido ? (
                            <div className="mt-3 flex flex-col gap-3">
                                <p className="text-sm text-[var(--sp-gris)]">Tu número de folio</p>
                                <p className="text-2xl font-bold tabular-nums">{recibido.folio}</p>
                                <p className="text-sm">La central lo revisa ahora. Si dejaste un teléfono, pueden llamarte. Si hay riesgo para la vida, llama también al 133.</p>
                                <button type="button" onClick={cerrar} className={botonSecundario}>
                                    Cerrar
                                </button>
                                {enlaceDeTelefono}
                            </div>
                        ) : (
                            <div className="mt-3 flex flex-col gap-3">
                                {pidiendoDireccion ? (
                                    <div>
                                        <label htmlFor={`${id}-direccion`} className="block text-sm font-semibold">
                                            ¿Dónde estás? Dirección o referencia
                                        </label>
                                        <input
                                            id={`${id}-direccion`}
                                            type="text"
                                            maxLength={255}
                                            autoComplete="street-address"
                                            value={direccion}
                                            disabled={ocupado}
                                            onChange={(evento) => setDireccion(evento.target.value)}
                                            className={control}
                                        />
                                    </div>
                                ) : (
                                    <p className="text-sm">
                                        Al enviar, se compartirá la ubicación de este teléfono con Seguridad Municipal de Graneros para
                                        que puedan ir a ayudarte. Se usa sólo para atender este aviso.
                                    </p>
                                )}

                                <div>
                                    <label htmlFor={`${id}-telefono`} className="block text-sm font-semibold">
                                        Teléfono de contacto (opcional)
                                    </label>
                                    <input
                                        id={`${id}-telefono`}
                                        type="tel"
                                        maxLength={20}
                                        autoComplete="tel"
                                        value={telefono}
                                        disabled={ocupado}
                                        onChange={(evento) => setTelefono(evento.target.value)}
                                        className={control}
                                    />
                                </div>

                                <button
                                    type="button"
                                    disabled={ocupado}
                                    onClick={pidiendoDireccion ? enviarConDireccion : pedirUbicacionYEnviar}
                                    className={botonPrincipal}
                                >
                                    Enviar aviso de emergencia
                                </button>
                                <button type="button" disabled={ocupado} onClick={cerrar} className={botonSecundario}>
                                    Cancelar
                                </button>
                                {enlaceDeTelefono}
                            </div>
                        )}
                    </div>
                </div>
            )}
        </section>
    );
}
```

Notas para el constructor:

- `IconoAlerta` y `Spinner` ya existen en `resources/js/publico/components/denuncia/iconos.tsx`. Confirmar que `IconoAlerta` dibuja un `<svg aria-hidden="true">`; si no lleva `aria-hidden`, envolver el ícono del botón en `<span aria-hidden="true">` NO alcanza para el test (busca `svg[aria-hidden="true"]`): en ese caso se escribe `bloqueo.md`, no se cambia `iconos.tsx`.
- El orden de los elementos del diálogo es parte del contrato (el test del foco atrapado espera el campo de teléfono primero y el enlace `tel:` último en el paso de confirmación).
- No agregar `console.log`, `localStorage` ni ninguna dependencia nueva.

**Paso 4 — `resources/js/publico/pages/Denuncia.tsx`:**

a) Agregar el import, en orden alfabético con los demás de `../components/denuncia/`:

```tsx
import { Emergencia } from '../components/denuncia/Emergencia';
```

b) Reemplazar la interfaz de props por:

```tsx
interface PropsDeDenuncia {
    formulario: App.Data.Publico.FormularioDeDenunciaData;
    recibida: App.Data.Publico.DenunciaRecibidaData | null;
    /** El botón «Emergencia». Opcional: sin la prop, la pantalla es la de siempre. */
    emergencia?: App.Data.Publico.EmergenciaCiudadanaData | null;
}
```

c) Cambiar la firma a `export default function Denuncia({ formulario, recibida, emergencia = null }: PropsDeDenuncia) {` y reemplazar la rama del formulario

```tsx
                <Formulario formulario={formulario} avisoDelServidor={flash?.error ?? null} />
```

por

```tsx
                <div className="flex flex-col gap-5">
                    {emergencia && <Emergencia emergencia={emergencia} />}
                    <Formulario formulario={formulario} avisoDelServidor={flash?.error ?? null} />
                </div>
```

**Paso 5 — verde y vecinos:**

```bash
bash "$S/verificar.sh" emergencia-en-la-denuncia 4 'npx vitest run resources/js/publico/components/denuncia/Emergencia.test.tsx resources/js/publico/pages/Denuncia.emergencia.test.tsx'
bash "$S/verificar.sh" emergencia-en-la-denuncia 4 'npx vitest run resources/js/publico'
bash "$S/verificar.sh" emergencia-en-la-denuncia 4 'npx tsc --noEmit'
bash "$S/verificar.sh" emergencia-en-la-denuncia 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php tests/Feature/Publico/DenunciaEnReactTest.php tests/Feature/Publico/PropsDeLaDenunciaSonDataTest.php'
```

Esperado: `exit=0` en los cuatro.

**Paso 6 — commit:**

```bash
git add -- resources/js/publico/components/denuncia/Emergencia.tsx resources/js/publico/components/denuncia/Emergencia.test.tsx resources/js/publico/pages/Denuncia.emergencia.test.tsx
git commit --only -- resources/js/publico/components/denuncia/Emergencia.tsx resources/js/publico/components/denuncia/Emergencia.test.tsx resources/js/publico/pages/Denuncia.emergencia.test.tsx resources/js/publico/pages/Denuncia.tsx -m "feat(denuncia): botón de emergencia con la ubicación del teléfono en la pantalla pública"
```

**Aceptación:**

- Éxito: se pide la ubicación con alta precisión y 10 s, sale un POST con coordenadas y se ve el folio con «Seguridad Municipal recibió tu aviso».
- Permiso negado o tiempo agotado: no sale ningún POST; aparece el campo de dirección y el `tel:1511`.
- Diálogo: foco al título, atrapado, `Esc` cierra y devuelve el foco.

## Tarea 5: CHANGELOG, contador del README y documentación de despliegue

**Archivos:**

- Modificar: `CHANGELOG.md`
- Modificar: `README.md` (sólo el número de pruebas)

**Paso 1 — `CHANGELOG.md`:** agregar como PRIMERA viñeta de `## [Sin publicar]` → `### Agregado` (antes de «**«Desvincular funcionario» en Usuarios**»), seguida de una línea en blanco:

```markdown
- **Botón «Emergencia» en la denuncia ciudadana**, para quien no alcanza a llenar el formulario. Tras un paso de confirmación que dice qué se envía y a quién, manda la ubicación del teléfono a Seguridad Municipal y crea un aviso «Por confirmar» de prioridad alta y tipo «Emergencia ciudadana» (el tipo se crea solo, sin migración, y no se ofrece en el selector del vecino). Si la persona no da la ubicación o el teléfono no la obtiene, no se envía a ciegas: se pide una dirección corta y se ofrece llamar al teléfono de emergencia. Sin JavaScript, el botón lleva a un formulario mínimo (`/denuncia/emergencia`) que entra por la misma ruta. Defensas: límite propio de 3 avisos por hora por conexión y 20 por minuto en total (al agotarse responde «llama al número»), señuelo y testigo de tiempo, coordenadas sólo dentro de la comuna, y un segundo aviso de la misma conexión a menos de 100 m y dentro de 2 minutos no crea otro incidente. No se registran coordenadas, teléfono ni IP en el log. El teléfono de emergencia nace en **1511** y el administrador lo cambia en «Interruptores del sistema» → «Emergencia en la denuncia». **Al desplegar:** no hay migraciones nuevas, pero el panel sólo puede guardar el teléfono si existe la tabla `ajustes` (`docs/migraciones/2026-11-17-crear-ajustes.sql.txt`); sin ella vale el 1511. Variables opcionales: `EMERGENCIA_TELEFONO`, `EMERGENCIA_POR_HORA_POR_IP`, `EMERGENCIA_GLOBAL_POR_MINUTO`. Detrás de un CGNAT varios vecinos comparten conexión: si aparecen rechazos legítimos, subir `EMERGENCIA_POR_HORA_POR_IP`. Candados: `tests/Feature/Publico/EmergenciaCiudadanaTest.php`, `tests/Feature/Publico/RegistroDeEmergenciaTest.php`, `tests/Feature/TelefonoDeEmergenciaTest.php`, `resources/js/publico/components/denuncia/Emergencia.test.tsx`.

```

**Paso 2 — `README.md`:** contar las pruebas declaradas con el mismo criterio que `tests/Feature/DocumentacionAlDiaTest.php`:

```bash
grep -rE "^\s*(it|test)\(" tests/Feature tests/Unit --include=*.php | wc -l
```

Sea `N` ese número. En `README.md`, en la línea `make test      # suite Pest (4750+ pruebas) en BD aislada sistema_test`, reemplazar `4750` por `N` redondeado HACIA ABAJO a la decena (por ejemplo, si `N` es 4821, escribir `4820`). No tocar nada más de esa línea.

**Paso 3 — verde:**

```bash
bash "$S/verificar.sh" emergencia-en-la-denuncia 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php tests/Unit/ChangelogTest.php'
```

**Paso 4 — commit:**

```bash
git commit --only -- CHANGELOG.md README.md -m "docs(denuncia): el botón de emergencia en el registro de cambios y el contador de pruebas"
```

**Aceptación:**

- El CHANGELOG describe el botón, sus defensas y qué revisar al desplegar.
- El README declara una cantidad de pruebas dentro del margen del candado.

## Verificación final

Después del commit de la Tarea 5, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" emergencia-en-la-denuncia final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" emergencia-en-la-denuncia final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" emergencia-en-la-denuncia final 'npm run test:js'
bash "$S/verificar.sh" emergencia-en-la-denuncia final 'npx tsc --noEmit'
bash "$S/verificar.sh" emergencia-en-la-denuncia final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" emergencia-en-la-denuncia final './vendor/bin/pint --test'
bash "$S/verificar.sh" emergencia-en-la-denuncia final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" emergencia-en-la-denuncia final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" emergencia-en-la-denuncia final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|public/build/|node_modules/)")"'
```

- Las dos primeras son la suite de Pest en dos mitades por orden alfabético. `tests/Feature/Publico/` cae en la segunda mitad; `tests/Feature/TelefonoDeEmergenciaTest.php`, también.
- Antes de correr, reemplazar `<<BASE>>` por el commit real del que partió la rama (el mismo de `base.txt`).
- Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `<<BASE>>` con el mismo comando; si allá también falla, se anota en `reporte.md` y no se toca.
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` y se deja en un commit `style(denuncia): ...` aparte, sólo de esos archivos.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan. Del detector de patrones sólo obliga un hallazgo con `conveniencia.conveniente == true`.
- En `.superpowers/minimax/emergencia-en-la-denuncia/reporte.md`: `git log --oneline -6`, las últimas 30 líneas de `verificacion.txt` y, si se usó, el ajuste permitido (la forma de leer las props de Inertia).
- UI: este plan NO verifica el botón en un navegador ni la geolocalización real. Queda para la revisión de rama (`revisor-a11y`): capturas de `/denuncia` y `/denuncia/emergencia` en teléfono y escritorio, el diálogo abierto, recorrido completo con teclado, medición de contraste del botón rojo (texto blanco sobre `--sp-err`, mínimo 4.5:1) y del borde, `prefers-reduced-motion`, y una prueba en un teléfono real concediendo y negando el permiso de ubicación.
- Después de construir, comprobar que la skill y el arnés no cambiaron (`git -C ~/.claude/skills/minimax-con-arquitecto-claude status --porcelain` vacío).

## Lo que nunca se afloja

- **El cliente no decide nada del incidente.** Estado (`sin_confirmar`), prioridad (alta), tipo, origen y descripción los fija el servidor. Del cliente sólo entran coordenadas, precisión, dirección corta y teléfono, validados.
- **Sin ubicación no se envía a ciegas.** Ni el componente ni el servidor aceptan un aviso sin coordenadas y sin dirección.
- **La ubicación no se pide antes del consentimiento.** `getCurrentPosition` sólo se llama al pulsar «Enviar aviso de emergencia», nunca al cargar la página ni al abrir el diálogo.
- **Nada de datos personales en logs ni en llaves.** Ni coordenadas, ni teléfono, ni IP en claro en el log, en la llave del limitador ni en la del candado: sólo la huella HMAC. El componente no escribe en la consola ni guarda nada en el navegador.
- **El orden del limitador**: por conexión primero, global después. Invertirlo deja que una sola IP agote el canal de toda la comuna.
- **CSRF se queda.** La ruta no se agrega a ninguna lista de excepciones de CSRF.
- **Sin Inertia en la ruta nueva** y sin tocar `InertiaVaSoloDondeCorrespondeTest`.
- **`CabecerasDeEndurecimiento` no se toca.** `Permissions-Policy` ya permite la geolocalización al propio origen; no se abre a `*` ni se agrega cámara o micrófono.
- **El tipo «Emergencia ciudadana» no es visible al ciudadano.** `visible_ciudadano => false`.
- **El teléfono llega al `tel:` sólo si son dígitos**, validado al guardar y al leer.
- **Sin migraciones.** Si algo pareciera necesitar una columna (la precisión, por ejemplo), se escribe `bloqueo.md`.
- **`FormularioDeDenunciaData`, `DenunciaRecibidaData`, `RegistrarDenunciaRequest`, el trait antiabuso y el limitador `denuncia-ciudadana` no cambian.** La denuncia normal sigue exactamente igual.
- **Los tests no se debilitan.** Los cinco archivos de test nuevos se copian tal cual, salvo el único ajuste nombrado (la lectura de las props de Inertia); ningún test existente se edita.
- **La sala no se toca.**

## Fuera de alcance

- **Cambios en la sala, el panel de despacho o la consola**: sonido propio, color, fila destacada, filtro o aviso durable distinto para «Emergencia ciudadana». Se distingue por el nombre del tipo y la prioridad alta que ya se dibujan.
- **Un caso nuevo en `ProcedenciaUbicacion`** («GPS del navegador») y una **columna para la precisión**: se usa `Afectado` y la precisión va en la descripción.
- **El callejero** (`Callejero.tsx`) dentro del diálogo: la dirección es un campo de texto simple.
- **Turnstile o captcha**: el formulario actual no lo tiene y agregarlo es un servicio de terceros con sus propias decisiones de datos.
- **Restringir `Permissions-Policy` por ruta**: hoy es global y la usan el panel y `/ubicacion/{token}`.
- **La PWA del vecino (`/vecino`)** y la app de terreno: el botón vive sólo en `/denuncia`.
- **Consulta del aviso por folio**: `/consultar` exige RUT y la emergencia no lo pide; el folio de una emergencia sirve para citarlo por teléfono, no para consultarlo en línea.
- **Retención y anonimización** propias de estos avisos: quedan bajo las reglas vigentes de los incidentes ciudadanos.
- **Seguimiento continuo de la posición** (compartir ubicación en vivo): se envía un solo punto.
- **Generalizar `AjustesDeTerreno`** a un servicio genérico de ajustes.
- **Decisiones que quedan para el dueño** (el plan toma un valor por omisión y lo deja ajustable o señalado):
  - El cupo de **3 avisos por hora por conexión**: detrás del CGNAT de una compañía móvil, varios vecinos comparten IP y en un evento masivo el cuarto recibe «llama al 1511». Es configurable (`EMERGENCIA_POR_HORA_POR_IP`); subirlo es una decisión de riesgo entre abuso y canal perdido.
  - El **tope global de 20 por minuto**: una red de muchas IP puede agotarlo a propósito y dejar el botón respondiendo «llama al 1511» para todos durante ese minuto.
  - El **teléfono opcional**: un aviso sin teléfono y sólo con dirección es anónimo y no se puede verificar llamando.
  - Si el **consentimiento** necesita una casilla explícita o un texto revisado por Asesoría Jurídica (hoy es una línea más el botón, y el permiso del propio navegador).
  - La convivencia con el aviso «esto no reemplaza al 133» de la misma página: el botón avisa a Seguridad Municipal, no a Carabineros.
  - Si una persona **fuera del límite comunal** debe poder avisar igual (hoy se rechaza con «llama al 133»).
- `git push`, PR, merge, despliegue, aplicar `docs/migraciones/2026-11-17-crear-ajustes.sql.txt` en producción y cualquier acción sobre el repositorio de secretos.

PLAN_LISTO
