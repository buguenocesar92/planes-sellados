# Plan: Seguridad — cada teléfono de la app de terreno queda registrado y se puede revocar solo

Slug: `telefono-vinculado`. Base: `<<BASE>>` (la punta de la rama de integración de la que parta la rama nueva). El diagnóstico se leyó en `release/claude-integracion-4-20261118` (punta `c06b9374`), que ya trae el segundo factor del APK: si al partir de `<<BASE>>` una línea citada se movió, manda el contenido citado, no el número.

Origen: diseño `diseno-caso-unico-telefono-mfa-fuerte.md`, sección B («Vínculo teléfono–persona–turno»), recortado a su primera pieza: que el servidor distinga instalaciones de la app. **Zona sensible (autenticación y dispositivos):** cada decisión lleva escrito el vector que cierra o el que deja abierto. La revisión de este plan queda provisional hasta que la confirme otra casa.

Este plan NO sube la versión del APK, no lo compila ni lo publica, no aplica migraciones en producción y no enciende nada: deja el servidor y el código de la app listos, con el interruptor nuevo **apagado**.

## Diagnóstico

### A. Qué pasa hoy

- El ingreso emite siempre un token llamado `app-terreno`. `TokenTerrenoController::__invoke()` valida `dispositivo` como texto libre de hasta 60 caracteres (`app/Http/Controllers/Api/TokenTerrenoController.php:64-67`) y `respuestaConToken()` borra el token del mismo NOMBRE y crea otro (`:187-189`). El docblock lo reconoce: «hoy no hay un token por aparato sino uno por (persona, nombre fijo): revocar "ese teléfono" no se puede» (`:27-35`).
- El segundo paso hace lo mismo: valida `dispositivo` (`app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php:57`), resuelve el desafío con ese nombre (`:128`) y emite con `TokenTerrenoController::respuestaConToken($usuario, $dispositivo)` (`:232`). El desafío guarda el nombre y lo compara (`app/Support/Terreno/DesafioDeIngreso.php:60` y `:91-95`); su docblock dice que la ligadura «es débil y se sabe».
- La app manda una constante: `const DISPOSITIVO = 'app-terreno'` (`resources/app-terreno/api.js:172`), en el ingreso (`:241`), en verificar (`:306`) y en reenviar (`:318`).
- Revocar hoy es por PERSONA: el comando `terreno:revocar-tokens --patrullero` (`app/Console/Commands/RevocarTokensDeTerreno.php:77-83`; `--dispositivo` filtra por nombre, `:283-288`, y como el nombre es fijo equivale a todo el parque) y la acción «Revocar acceso de terreno» de Usuarios (`app/Filament/Resources/UserResource.php:327-406`, lógica en `:601-676`), con el permiso `revocar_acceso_terreno` (`app/Support/Permisos.php:83`, lo recibe el supervisor en `database/seeders/RolesSeeder.php:228`).
- Consecuencia: con dos teléfonos de la misma persona, el segundo ingreso borra el token del primero; no se ve desde qué aparato entra cada patrullero; y no se puede cortar UN aparato sin cortar a la persona.

### B. Qué hay para apoyarse (leído en el repo, no de memoria)

- **Almacenamiento seguro del aparato.** El token del catálogo se guarda cifrado con AES-256-GCM y una clave no exportable del Android Keystore (`android/app/src/main/java/cl/graneros/seguridad/terreno/TokenDelCatalogo.java:19-31`, clase completa `:32-152`). Lo exponen tres métodos del plugin `Actualizador` (`ActualizadorPlugin.java:131-154`) y el puente JS (`resources/app-terreno/terreno-nativo.js:1074-1120`). Es «del APARATO, no de la persona: `salir()` no lo toca». El manifiesto tiene `android:allowBackup="false"` (`android/app/src/main/AndroidManifest.xml:24-26`).
- **Modelo del teléfono, sin identificadores de hardware.** `ActualizadorPlugin.info()` ya devuelve `modelo = Build.MANUFACTURER + " " + Build.MODEL` (`ActualizadorPlugin.java:97-104`) y el puente lo expone como `infoDelTelefono()` (`terreno-nativo.js:1015-1026`).
- **Versión de la app.** Toda petición ya lleva la cabecera `X-Terreno-Version` con el `versionCode` (`resources/app-terreno/api.js:165-169`) y el servidor ya sabe leerla: `ExigirVersionMinimaDeTerreno::versionDeclarada()` (`app/Http/Middleware/ExigirVersionMinimaDeTerreno.php:71-77`). No hace falta un campo nuevo.
- **El 426 «actualiza la app» en un solo lugar:** `ExigirVersionMinimaDeTerreno::respuestaDeActualizar()` (`:53-68`), que el APK instalado ya sabe pintar (`api.js:246-248`).
- **Interruptores administrables:** `config/features.php:112-121` (el de segundo factor), `app/Support/Interruptores/InterruptoresAdministrables.php:25-40`. Tres candados fijan la lista: `tests/Feature/CambiadorDeInterruptoresTest.php:28-29`, `:48-49` y `:57-62`, y `tests/Feature/InterruptoresDelSistemaPaginaTest.php:104-113`. `tests/Feature/InterruptoresDeFeaturesTest.php:50-72` exige que toda feature declarada aparezca entre comillas en `app/`, `resources/` o `routes/`.
- **Topes del ingreso, por cuenta:** `terreno-token` 5 por minuto y `credenciales` 5 por minuto y 50 por día (`app/Providers/AppServiceProvider.php:499-517`).

### C. Hallazgos que cambian el diseño pedido (variantes mínimas)

1. **El token se liga con una columna, no con el nombre.** El nombre `app-terreno` lo afirman decenas de tests (`TokenAppTerrenoTest`, `RevocarTokensDeTerrenoTest`, `RevocarDesdeElPanelTest`, `VerificarSegundoFactorTest`, `DesvincularFuncionarioTest`…) y el filtro `--dispositivo` del comando. Además poner el identificador en el nombre lo dejaría en claro en `personal_access_tokens`. **Variante:** columna `personal_access_tokens.dispositivo_de_terreno_id` (nullable, llave foránea). El nombre no cambia: `CaducidadDeTokensTest`, `RevocarTokensDeTerrenoTest` y la desvinculación (`DesvinculacionDeFuncionario.php:176`, borra todos los tokens de la cuenta) siguen iguales.
2. **El desafío del segundo factor se liga al identificador sin tocar `DesafioDeIngreso`.** `tests/Feature/SegundoFactorDeTerreno/IngresoEnDosPasosTest.php` afirma que lo guardado tiene EXACTAMENTE las llaves `usuario_id`, `dispositivo`, `huella_de_clave` y que `dispositivo` vale `app-terreno`. **Variante:** los controladores pasan a `crear()` y `resolver()` una «ligadura»: sin identificador es el nombre tal cual (`app-terreno`, los tests de hoy no cambian); con identificador es `app-terreno#<huella de 64 hex>`. No se puede falsificar desde el cliente: `dispositivo` admite 60 caracteres y la ligadura con huella mide más.
3. **El cuerpo del ingreso no puede cambiar cuando no hay identificador.** `resources/app-terreno/api-segundo-factor.test.ts:86`, `:175` y `:241` afirman el cuerpo EXACTO de las tres peticiones. **Variante:** `api.js` agrega `instalacion` y `modelo` sólo cuando un proveedor inyectado los entrega; sin proveedor (tests de hoy, `node --test`, bundle fuera del APK) el cuerpo es idéntico al de hoy. El proveedor se conecta en `resources/app-terreno/ui/main.tsx`, el único archivo que ningún test reemplaza con dobles. `api.js` NO importa `terreno-nativo.js`: `tests/js/api-cola.test.js` lo carga en Node puro.
4. **Fuera del APK no hay identificador.** El token del catálogo, fuera del APK, vive en memoria y muere con la página (`terreno-nativo.js:1081-1087`). Un identificador en memoria crearía un «teléfono» nuevo en cada recarga. **Variante:** fuera del APK `identificadorDeInstalacion()` devuelve `null` y el servidor lo registra como «sin identificar».
5. **La huella es SHA-256 simple, no HMAC con la APP_KEY.** Un UUID v4 tiene 122 bits aleatorios: su SHA-256 no se revierte por fuerza bruta. Con HMAC, rotar la APP_KEY dejaría sin efecto todas las revocaciones (ningún teléfono volvería a calzar con su registro). Mismo criterio que `DesafioDeIngreso::huella()`.
6. **El contador del README hay que subirlo.** `tests/Feature/DocumentacionAlDiaTest.php:291-311` exige que el número de `README.md:54` («4820+ pruebas») no supere las pruebas reales ni quede más de 100 por debajo. En `c06b9374` hay 4904 declaraciones; este plan agrega unas 38: el README quedaría más de 100 atrás. Se sube en la Tarea 5.
7. **La migración va ANTES que el código.** Con el código nuevo y sin la columna, el ingreso de la app revienta con un error de SQL. Al revés (columna puesta, código viejo) no pasa nada.

### D. Decisiones de este plan, con su vector

1. **Qué identifica a una instalación:** un UUID v4 que genera el propio teléfono (`java.util.UUID.randomUUID()`), una vez, y guarda cifrado con el Keystore. No es IMEI, ni ANDROID_ID, ni número de serie, ni MAC (Ley 21.719: minimización). Desinstalar la app lo borra: reinstalar es un teléfono nuevo para el servidor. *Vector del Keystore:* una copia del almacenamiento de la app (respaldo de un equipo rooteado, volcado forense) no sirve para presentarse como ese teléfono desde otro aparato, porque la clave no sale del equipo.
2. **Lo que este identificador NO es: una credencial.** Lo declara el cliente. Quien tenga la contraseña (y el segundo factor, si está exigido) puede presentar un identificador nuevo y entrar como «otro teléfono». **Revocar un teléfono no reemplaza cambiar la contraseña** cuando el aparato se perdió con la contraseña conocida; la acción del panel lo dice. Lo que SÍ da: ver desde qué instalaciones entra cada cuenta, cortar la sesión de un aparato sin cortar las demás, y que un aparato dado de baja no vuelva a entrar por descuido. La atestación firmada del diseño (sección B) es la etapa siguiente y queda fuera.
3. **Tabla `dispositivos_de_terreno`:** `user_id`, `identificador_hash` (SHA-256; nunca el UUID en claro), `etiqueta` (modelo, saneado, 60), `version_de_la_app` (entero de la cabecera), `primer_uso_en`, `ultimo_uso_en`, `revocado_en`, `revocado_por`. Único por (`user_id`, `identificador_hash`): una misma persona puede tener varios teléfonos y un teléfono compartido entre turnos tiene una fila por persona.
4. **«Sin identificar»:** una app que no manda identificador queda en UNA fila por cuenta con `identificador_hash = 'sin-identificar'` (valor fijo en vez de NULL, para que el índice único también la cubra).
5. **Bloqueo por aparato, no por fila.** Si CUALQUIER fila con esa huella está revocada, ese aparato no entra con ninguna cuenta; revocar marca todas las filas de la misma huella y borra sus tokens. *Vector:* «revoqué el teléfono perdido» no puede significar «sólo para la última persona que lo usó». La fila «sin identificar» es la excepción: es por cuenta y nunca se propaga.
6. **El rechazo por teléfono revocado sale DESPUÉS de acertar la contraseña** (403, `codigo_de_error: telefono_revocado`). Con la contraseña mala la respuesta es el 422 de siempre: quien no tiene la contraseña no averigua nada, ni de la cuenta ni del teléfono. Queda en `activity('seguridad')` con la cuenta y la huella de la IP: contraseña buena desde un aparato dado de baja es justo la señal que hay que poder revisar. No se guarda el modelo ni la huella del aparato en ese registro.
7. **Tope de 10 teléfonos vigentes por cuenta.** *Vector:* quien tenga una contraseña no puede llenar la tabla con identificadores inventados (el limitador ya lo acota a 50 por día). Los revocados no cuentan. Sobre el tope: 422, `codigo_de_error: demasiados_telefonos`.
8. **El modelo se sanea en el servidor** (sólo letras, números, espacio y `._-+()`, 60 caracteres): lo escribe el cliente y se muestra en el panel. Filament ya escapa; esto es la segunda barrera contra HTML guardado.
9. **Interruptor `exigir-telefono-identificado`, apagado por defecto y administrable.** Apagado: la app sin identificador entra («sin identificar»). Encendido: la petición sin identificador recibe el 426 de actualizar ANTES de mirar las credenciales (responde igual con la buena y con la mala). El campo lo escribe el cliente, pero sólo elige entre «426» y «seguir»: no entrega nada.
10. **El registro se escribe al EMITIR el token**, no al acertar la contraseña: con segundo factor, sólo el segundo paso registra el teléfono.
11. **Panel:** dos acciones en la fila de Usuarios, al lado de «Revocar acceso de terreno». «Revocar un teléfono» (permiso existente `revocar_acceso_terreno`: supervisor y administrador) muestra la lista de teléfonos vigentes con versión, primer y último uso, pide motivo y confirma con el botón «Revocar este teléfono». «Rehabilitar un teléfono» es sólo del administrador. No se crea un Resource nuevo ni un permiso nuevo: no hay que volver a sembrar roles. Los candados se repiten en el servidor (`revocarTelefonoDe()`): el teléfono tiene que ser de ESA cuenta (IDOR), nadie se revoca a sí mismo y no se toca a un administrador.
12. **Tokens anteriores a este cambio** (columna en NULL): al volver a ingresar con el mismo nombre se reemplazan, como hoy; y revocar la fila «sin identificar» de una cuenta los borra también, para que «revocado» no deje una sesión vieja viva.
13. **Nada de esto va al log de la aplicación.** Ni identificador, ni huella, ni modelo, ni correo, ni coordenadas. La traza va a `activity_log` (canales `terreno` y `seguridad`) con motivo y conteos.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- PHP: los tests se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros). Nunca `php artisan test` directo. El worktree necesita su `vendor/` (el mismo `composer.lock` de `<<BASE>>`) y su `node_modules/` (el mismo `package-lock.json`).
- JS: `npx vitest run <archivos>` y `npx tsc --noEmit`.
- Cada verificación se registra con `bash "$S/verificar.sh" telefono-vinculado <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. **No se ensayaron**: este plan se escribió leyendo el código, sin levantar contenedores ni correr suites. Si un test falla por un detalle del test que contradice el código real de `<<BASE>>` (una firma, un nombre de ruta, un texto), se escribe `.superpowers/minimax/telefono-vinculado/bloqueo.md` con el error literal; no se edita el test para que pase ni se le quita una afirmación.
- No se lee ni se modifica `.env`. No se toca nada bajo `vendor/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nunca `->skip()`, `->todo()`, `it.skip` ni `it.todo`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Los textos de la app (`resources/app-terreno/**`, también los comentarios) van en español neutro con «tú»: `resources/app-terreno/sin-voseo.test.ts` rechaza el voseo y «usted».
- Si `./vendor/bin/pint --test` marca SÓLO formato en un archivo de este plan (espacios, orden de imports), se corrige con `./vendor/bin/pint <ese archivo>` antes del commit de la tarea. Eso no es editar un test: pint no cambia afirmaciones.
- Los tests de este plan hacen como máximo cuatro ingresos por cuenta en un mismo caso: el limitador corta al sexto por minuto. No agregar ingresos a un caso.
- Nombres nuevos, verificados contra `<<BASE>>` (no existe ninguno): modelo `DispositivoDeTerreno`, tabla `dispositivos_de_terreno`, servicio `TelefonosDeTerreno`, carpeta `tests/Feature/TelefonoVinculado/`, acciones `revocarTelefono` y `rehabilitarTelefono`, feature `exigir-telefono-identificado`, `identidad-del-telefono.ts`, `IdentificadorDeInstalacion.java`. Antes de crear cada archivo de test, comprobar que no existe: `ls <ruta>` debe fallar.
- Si algo del plan resulta imposible, se escribe `.superpowers/minimax/telefono-vinculado/bloqueo.md` con el error literal y se detiene esa tarea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: es una tabla, un modelo, una clase de servicio sin jerarquía (`TelefonosDeTerreno`: calcular la huella, decidir si el aparato está bloqueado, registrar, revocar, rehabilitar) y dos acciones de panel que la llaman. No hay familias de algoritmos intercambiables (Strategy), ni estados con comportamiento propio (un teléfono está vigente o revocado: una columna con fecha alcanza, State sería ceremonia), ni objetos que construir por pasos. En el cliente, el proveedor de identidad que se inyecta en `api.js` es una función pasada por parámetro, no un patrón: existe sólo para no acoplar `api.js` al puente nativo.

## Tarea 1: la tabla, el registro del teléfono al ingresar y el interruptor

**Archivos:**

- Nuevo: `tests/Feature/TelefonoVinculado/IngresoRegistraElTelefonoTest.php`
- Nuevo: `database/migrations/2026_11_18_150000_crear_dispositivos_de_terreno.php`
- Nuevo: `app/Models/DispositivoDeTerreno.php`
- Nuevo: `database/factories/DispositivoDeTerrenoFactory.php`
- Nuevo: `app/Support/Terreno/TelefonosDeTerreno.php`
- Modificar: `config/features.php` (una entrada)
- Modificar: `app/Support/Interruptores/InterruptoresAdministrables.php` (una entrada)
- Modificar: `app/Http/Controllers/Api/TokenTerrenoController.php`
- Modificar: `app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php` (SÓLO la última línea de `resolver()`, para que compile; el resto es de la Tarea 2)
- Modificar: `tests/Feature/CambiadorDeInterruptoresTest.php` (tres lugares) y `tests/Feature/InterruptoresDelSistemaPaginaTest.php` (un caso)

**Contrato:**

- `TelefonosDeTerreno::INTERRUPTOR = 'exigir-telefono-identificado'`, `SIN_IDENTIFICAR = 'sin-identificar'`, `MAXIMO_POR_CUENTA = 10`, `REVOCADO = 'revocado'`, `DEMASIADOS = 'demasiados'`, `REGLA_DE_INSTALACION` (regla `regex:` de UUID v4 en minúsculas).
- `TelefonosDeTerreno::huella(?string $instalacion): string` — SHA-256 de `'dispositivo-de-terreno:'.$instalacion`, o `'sin-identificar'` si es null o vacío.
- `TelefonosDeTerreno::ligadura(string $dispositivo, ?string $instalacion): string` — el nombre tal cual sin identificador; `nombre#huella` con identificador.
- `TelefonosDeTerreno::etiquetaLimpia(?string $modelo): ?string`.
- `TelefonosDeTerreno::motivoDeBloqueo(User $usuario, ?string $instalacion): ?string` — `null`, `'revocado'` o `'demasiados'`.
- `TelefonosDeTerreno::registrar(User $usuario, ?string $instalacion, ?string $modelo, int $version): DispositivoDeTerreno`.
- `TelefonosDeTerreno::rechazar(Request $request, User $usuario, string $motivo): JsonResponse` — 403 `telefono_revocado` (y lo audita) o 422 `demasiados_telefonos`.
- `TokenTerrenoController::respuestaConToken(User $usuario, string $dispositivo, DispositivoDeTerreno $telefono): JsonResponse` — tercer parámetro NUEVO y obligatorio.

**Paso 1 — el test, completo (crear `tests/Feature/TelefonoVinculado/IngresoRegistraElTelefonoTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\DispositivoDeTerreno;
use App\Models\User;
use App\Support\Interruptores\InterruptoresAdministrables;
use App\Support\Roles;
use App\Support\Terreno\TelefonosDeTerreno;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;
use Laravel\Sanctum\PersonalAccessToken;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

/*
 * Hasta acá el servidor no distinguía aparatos: todo token se llamaba
 * `app-terreno`, el segundo teléfono de una persona le borraba la sesión al
 * primero y no había forma de cortar UN aparato.
 *
 * Lo que este archivo cobra: que el ingreso con identificador registra el
 * teléfono (sólo su huella, nunca el identificador), que el mismo aparato
 * reutiliza su registro, que dos aparatos de una cuenta conviven, que la app
 * anterior sigue entrando mientras el interruptor esté apagado, que el aparato
 * revocado no entra y que nada de esto le dice algo a quien no tiene la
 * contraseña.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->patrullero = User::factory()->create(['password' => bcrypt('Password123!')]);
    $this->patrullero->assignRole(Roles::PATRULLERO);

    // Dos UUID v4 fijos: el tercer grupo empieza con 4 y el cuarto con 8, 9, a o b.
    $this->instalacionA = '0b9d6f0e-2c1a-4e57-9d3b-6a1f4c2e8b10';
    $this->instalacionB = '7c4e1a92-5b3d-4f08-a6c1-2d9e0f3b7a55';

    $this->ingresar = function (array $cambios = [], array $cabeceras = []) {
        return $this->postJson('/api/terreno/token', array_merge([
            'email' => $this->patrullero->email,
            'password' => 'Password123!',
            'dispositivo' => 'app-terreno',
        ], $cambios), $cabeceras);
    };
});

it('el interruptor de exigir teléfono identificado nace apagado y es administrable desde el panel', function () {
    expect(TelefonosDeTerreno::INTERRUPTOR)->toBe('exigir-telefono-identificado')
        ->and(config('features.exigir-telefono-identificado'))->toBeFalse()
        ->and(Feature::active(TelefonosDeTerreno::INTERRUPTOR))->toBeFalse()
        ->and(InterruptoresAdministrables::buscar(TelefonosDeTerreno::INTERRUPTOR))->not->toBeNull();
});

it('el ingreso con identificador registra el teléfono y liga el token a ese teléfono', function () {
    $respuesta = ($this->ingresar)(
        ['instalacion' => $this->instalacionA, 'modelo' => 'Google Pixel 7'],
        ['X-Terreno-Version' => '137'],
    );

    $respuesta->assertOk()->assertJsonStructure(['token', 'nombre', 'usuario_id', 'reverb']);

    $telefono = DispositivoDeTerreno::query()->sole();

    expect($telefono->user_id)->toBe($this->patrullero->id)
        ->and($telefono->etiqueta)->toBe('Google Pixel 7')
        ->and($telefono->version_de_la_app)->toBe(137)
        ->and($telefono->primer_uso_en)->not->toBeNull()
        ->and($telefono->ultimo_uso_en)->not->toBeNull()
        ->and($telefono->revocado_en)->toBeNull()
        ->and($telefono->revocado_por)->toBeNull();

    $token = PersonalAccessToken::findToken((string) $respuesta->json('token'));

    expect($token)->not->toBeNull()
        ->and($token->name)->toBe('app-terreno')
        ->and($token->abilities)->toBe(['terreno'])
        ->and((int) $token->getAttribute('dispositivo_de_terreno_id'))->toBe($telefono->id);
});

it('del identificador se guarda solo la huella, y nada del teléfono va al registro de actividad', function () {
    ($this->ingresar)(['instalacion' => $this->instalacionA, 'modelo' => 'Google Pixel 7'])->assertOk();

    $telefono = DispositivoDeTerreno::query()->sole();

    expect($telefono->identificador_hash)->toBe(hash('sha256', 'dispositivo-de-terreno:'.$this->instalacionA))
        ->and($telefono->identificador_hash)->toBe(TelefonosDeTerreno::huella($this->instalacionA))
        ->and((string) json_encode($telefono->getAttributes()))->not->toContain($this->instalacionA)
        // La huella no sale en una serialización del modelo.
        ->and((string) json_encode($telefono->toArray()))->not->toContain($telefono->identificador_hash);

    $actividad = (string) Activity::query()->get()->toJson();

    expect($actividad)->not->toContain($this->instalacionA)
        ->and($actividad)->not->toContain($telefono->identificador_hash)
        ->and($actividad)->not->toContain('Pixel');
});

it('un segundo ingreso del mismo aparato reutiliza su registro y reemplaza su token', function () {
    $primero = ($this->ingresar)(
        ['instalacion' => $this->instalacionA, 'modelo' => 'Google Pixel 7'],
        ['X-Terreno-Version' => '137'],
    )->assertOk();

    $this->travel(2)->hours();

    $segundo = ($this->ingresar)(
        ['instalacion' => $this->instalacionA, 'modelo' => 'Google Pixel 7'],
        ['X-Terreno-Version' => '140'],
    )->assertOk();

    expect(DispositivoDeTerreno::query()->count())->toBe(1);

    $telefono = DispositivoDeTerreno::query()->sole();

    expect($telefono->version_de_la_app)->toBe(140)
        ->and($telefono->ultimo_uso_en->greaterThan($telefono->primer_uso_en))->toBeTrue()
        ->and($this->patrullero->tokens()->count())->toBe(1)
        ->and(PersonalAccessToken::findToken((string) $primero->json('token')))->toBeNull()
        ->and(PersonalAccessToken::findToken((string) $segundo->json('token')))->not->toBeNull();
});

it('otro aparato de la misma cuenta tiene su propio registro y las dos sesiones conviven', function () {
    $delA = ($this->ingresar)(['instalacion' => $this->instalacionA, 'modelo' => 'Google Pixel 7'])->assertOk();
    $delB = ($this->ingresar)(['instalacion' => $this->instalacionB, 'modelo' => 'Samsung SM-A155M'])->assertOk();

    expect(DispositivoDeTerreno::query()->where('user_id', $this->patrullero->id)->count())->toBe(2)
        ->and($this->patrullero->tokens()->count())->toBe(2);

    $tokenA = PersonalAccessToken::findToken((string) $delA->json('token'));
    $tokenB = PersonalAccessToken::findToken((string) $delB->json('token'));

    expect($tokenA)->not->toBeNull()
        ->and($tokenB)->not->toBeNull()
        ->and($tokenA->getAttribute('dispositivo_de_terreno_id'))->not->toBe($tokenB->getAttribute('dispositivo_de_terreno_id'));

    $etiquetas = DispositivoDeTerreno::query()->orderBy('id')->pluck('etiqueta')->all();

    expect($etiquetas)->toBe(['Google Pixel 7', 'Samsung SM-A155M']);
});

it('con el interruptor apagado, la app anterior entra sin identificador y queda como sin identificar', function () {
    ($this->ingresar)(['modelo' => 'Google Pixel 7'])->assertOk();
    ($this->ingresar)()->assertOk();

    $telefono = DispositivoDeTerreno::query()->sole();

    expect($telefono->identificador_hash)->toBe(TelefonosDeTerreno::SIN_IDENTIFICAR)
        ->and($telefono->esSinIdentificar())->toBeTrue()
        // Sin identificador no se guarda ni el modelo: no hay a qué aparato atribuirlo.
        ->and($telefono->etiqueta)->toBeNull()
        ->and($telefono->version_de_la_app)->toBeNull()
        ->and($this->patrullero->tokens()->count())->toBe(1)
        ->and((int) $this->patrullero->tokens()->sole()->getAttribute('dispositivo_de_terreno_id'))->toBe($telefono->id);
});

it('un token anterior al registro de teléfonos se reemplaza al volver a ingresar', function (bool $conIdentificador) {
    // Así quedó todo token emitido antes de este cambio: sin teléfono ligado.
    $this->patrullero->createToken('app-terreno', ['terreno']);

    ($this->ingresar)($conIdentificador ? ['instalacion' => $this->instalacionA] : [])->assertOk();

    expect($this->patrullero->tokens()->count())->toBe(1)
        ->and($this->patrullero->tokens()->sole()->getAttribute('dispositivo_de_terreno_id'))->not->toBeNull();
})->with([
    'la app nueva' => [true],
    'la app anterior' => [false],
]);

/*
 * Encendido, la app sin identificador recibe el 426 que ya sabe mostrar. Sale
 * ANTES de mirar las credenciales: con la buena y con la mala responde lo mismo.
 */
it('con el interruptor encendido, la app sin identificador recibe el 426 de actualizar y nada más', function () {
    Feature::activate(TelefonosDeTerreno::INTERRUPTOR);

    $conLaBuena = ($this->ingresar)();
    $conLaMala = ($this->ingresar)(['password' => 'la-que-no-es']);

    $conLaBuena->assertStatus(426)
        ->assertJsonPath('message', 'Esta versión de la app ya no se acepta. Actualiza la app de terreno para seguir trabajando.')
        ->assertJsonStructure(['message', 'version_minima', 'url_actualizacion']);

    expect($conLaMala->status())->toBe(426)
        ->and($conLaMala->json())->toBe($conLaBuena->json())
        ->and($this->patrullero->tokens()->count())->toBe(0)
        ->and(DispositivoDeTerreno::query()->count())->toBe(0);
});

it('con el interruptor encendido, la app con identificador entra igual que siempre', function () {
    Feature::activate(TelefonosDeTerreno::INTERRUPTOR);

    ($this->ingresar)(['instalacion' => $this->instalacionA])->assertOk()->assertJsonStructure(['token']);

    expect(DispositivoDeTerreno::query()->count())->toBe(1);
});

it('un identificador mal formado se rechaza antes de mirar la cuenta', function (string $instalacion) {
    $conLaBuena = ($this->ingresar)(['instalacion' => $instalacion]);
    $conLaMala = ($this->ingresar)(['instalacion' => $instalacion, 'password' => 'la-que-no-es']);

    $conLaBuena->assertStatus(422)->assertJsonValidationErrors('instalacion');

    expect($conLaMala->status())->toBe(422)
        ->and($conLaMala->json())->toBe($conLaBuena->json())
        ->and($this->patrullero->tokens()->count())->toBe(0)
        ->and(DispositivoDeTerreno::query()->count())->toBe(0);
})->with([
    'texto libre' => ['pixel-de-la-patrulla-3'],
    'UUID en mayúsculas' => ['0B9D6F0E-2C1A-4E57-9D3B-6A1F4C2E8B10'],
    'UUID versión 1' => ['0b9d6f0e-2c1a-1e57-9d3b-6a1f4c2e8b10'],
    'UUID con cola' => ['0b9d6f0e-2c1a-4e57-9d3b-6a1f4c2e8b10-extra'],
]);

it('el modelo que declara el cliente se limpia y se recorta antes de guardarlo', function () {
    ($this->ingresar)([
        'instalacion' => $this->instalacionA,
        'modelo' => "<script>alert(1)</script>   Pixel 7\n",
    ])->assertOk();

    expect(DispositivoDeTerreno::query()->sole()->etiqueta)->toBe('scriptalert(1)script Pixel 7');

    ($this->ingresar)([
        'instalacion' => $this->instalacionB,
        'modelo' => str_repeat('a', 120),
    ])->assertOk();

    expect(DispositivoDeTerreno::query()->orderByDesc('id')->first()?->etiqueta)->toBe(str_repeat('a', 60));

    ($this->ingresar)([
        'instalacion' => $this->instalacionB,
        'modelo' => str_repeat('a', 121),
    ])->assertStatus(422)->assertJsonValidationErrors('modelo');
});

it('sin la cabecera de versión, la versión queda sin dato', function () {
    ($this->ingresar)(['instalacion' => $this->instalacionA])->assertOk();

    expect(DispositivoDeTerreno::query()->sole()->version_de_la_app)->toBeNull();
});

it('las credenciales malas no registran ningún teléfono', function () {
    ($this->ingresar)(['instalacion' => $this->instalacionA, 'password' => 'la-que-no-es'])->assertStatus(422);

    expect(DispositivoDeTerreno::query()->count())->toBe(0);
});

it('un aparato revocado no vuelve a ingresar: 403 con mensaje claro, y el otro aparato de la cuenta sí entra', function () {
    DispositivoDeTerreno::factory()->revocado()->create([
        'user_id' => $this->patrullero->id,
        'identificador_hash' => TelefonosDeTerreno::huella($this->instalacionA),
    ]);

    ($this->ingresar)(['instalacion' => $this->instalacionA])
        ->assertStatus(403)
        ->assertExactJson([
            'message' => 'Este teléfono fue dado de baja para la app de terreno. Pide a la central que lo rehabilite.',
            'codigo_de_error' => 'telefono_revocado',
        ]);

    expect($this->patrullero->tokens()->count())->toBe(0);

    $rastro = Activity::query()
        ->where('log_name', 'seguridad')
        ->where('description', 'Ingreso rechazado: teléfono revocado')
        ->sole();

    expect($rastro->subject_id)->toBe($this->patrullero->id)
        ->and(array_keys($rastro->properties->all()))->toBe(['guard', 'ip_hash'])
        ->and($rastro->properties['guard'])->toBe('terreno');

    ($this->ingresar)(['instalacion' => $this->instalacionB])->assertOk();

    expect($this->patrullero->tokens()->count())->toBe(1);
});

it('con la contraseña mala, el aparato revocado recibe el 422 de siempre y no queda rastro del teléfono', function () {
    DispositivoDeTerreno::factory()->revocado()->create([
        'user_id' => $this->patrullero->id,
        'identificador_hash' => TelefonosDeTerreno::huella($this->instalacionA),
    ]);

    $sinRevocar = ($this->ingresar)(['instalacion' => $this->instalacionB, 'password' => 'la-que-no-es']);
    $revocado = ($this->ingresar)(['instalacion' => $this->instalacionA, 'password' => 'la-que-no-es']);

    expect($revocado->status())->toBe(422)
        ->and($revocado->json())->toBe($sinRevocar->json())
        ->and(Activity::query()->where('description', 'Ingreso rechazado: teléfono revocado')->count())->toBe(0);
});

it('el mismo aparato revocado tampoco entra con otra cuenta', function () {
    DispositivoDeTerreno::factory()->revocado()->create([
        'user_id' => $this->patrullero->id,
        'identificador_hash' => TelefonosDeTerreno::huella($this->instalacionA),
    ]);

    $otro = User::factory()->create(['password' => bcrypt('Password123!')]);
    $otro->assignRole(Roles::PATRULLERO);

    ($this->ingresar)(['email' => $otro->email, 'instalacion' => $this->instalacionA])
        ->assertStatus(403)
        ->assertJsonPath('codigo_de_error', 'telefono_revocado');

    expect($otro->tokens()->count())->toBe(0);
});

it('revocar el «sin identificar» de una cuenta no bloquea la app anterior de otra cuenta', function () {
    DispositivoDeTerreno::factory()->sinIdentificar()->revocado()->create(['user_id' => $this->patrullero->id]);

    $otro = User::factory()->create(['password' => bcrypt('Password123!')]);
    $otro->assignRole(Roles::PATRULLERO);

    ($this->ingresar)()->assertStatus(403)->assertJsonPath('codigo_de_error', 'telefono_revocado');
    ($this->ingresar)(['email' => $otro->email])->assertOk();
});

it('una cuenta no acumula más de diez teléfonos vigentes, y los revocados no cuentan', function () {
    DispositivoDeTerreno::factory()->count(9)->create(['user_id' => $this->patrullero->id]);
    DispositivoDeTerreno::factory()->count(3)->revocado()->create(['user_id' => $this->patrullero->id]);

    // El décimo vigente todavía entra.
    ($this->ingresar)(['instalacion' => $this->instalacionA])->assertOk();

    // El undécimo no.
    ($this->ingresar)(['instalacion' => $this->instalacionB])
        ->assertStatus(422)
        ->assertExactJson([
            'message' => 'Tu cuenta ya tiene demasiados teléfonos registrados. Pide a la central que dé de baja los que ya no usas.',
            'codigo_de_error' => 'demasiados_telefonos',
        ]);

    expect(DispositivoDeTerreno::query()->where('user_id', $this->patrullero->id)->whereNull('revocado_en')->count())->toBe(10)
        ->and(TelefonosDeTerreno::MAXIMO_POR_CUENTA)->toBe(10);

    // Uno ya registrado sigue entrando aunque la cuenta esté en el tope.
    ($this->ingresar)(['instalacion' => $this->instalacionA])->assertOk();
});

it('Octane: el servicio de teléfonos no guarda estado estático entre peticiones', function () {
    $estaticasPropias = array_filter(
        (new ReflectionClass(TelefonosDeTerreno::class))->getProperties(),
        fn (ReflectionProperty $propiedad): bool => $propiedad->isStatic() && $propiedad->getDeclaringClass()->getName() === TelefonosDeTerreno::class,
    );

    expect($estaticasPropias)->toBe([], 'TelefonosDeTerreno guarda estado estático entre peticiones');
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" telefono-vinculado 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TelefonoVinculado/IngresoRegistraElTelefonoTest.php'
```

Esperado: falla (las clases no existen).

**Paso 3 — la migración (crear `database/migrations/2026_11_18_150000_crear_dispositivos_de_terreno.php`):**

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Los teléfonos desde los que entra la app de terreno (2026-11-18).
 *
 * Una fila por (cuenta, instalación de la app). Del identificador que manda el
 * teléfono se guarda SÓLO su SHA-256: nunca el identificador. No hay IMEI, ni
 * número de serie, ni ningún identificador de hardware (Ley 21.719).
 *
 * `personal_access_tokens.dispositivo_de_terreno_id` liga cada token de terreno
 * al teléfono que lo obtuvo: es lo que permite cortar UN aparato. Queda en NULL
 * en los tokens emitidos antes de este cambio.
 *
 * Aplicar en producción ANTES de desplegar el código: con el código nuevo y sin
 * la columna, el ingreso de la app falla. Ver
 * `docs/migraciones/2026-11-18-dispositivos-de-terreno.sql.txt`.
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('dispositivos_de_terreno', function (Blueprint $tabla): void {
            $tabla->id();
            $tabla->foreignId('user_id')->constrained('users')->cascadeOnDelete();
            $tabla->string('identificador_hash', 64);
            $tabla->string('etiqueta', 60)->nullable();
            $tabla->unsignedInteger('version_de_la_app')->nullable();
            $tabla->timestamp('primer_uso_en')->nullable();
            $tabla->timestamp('ultimo_uso_en')->nullable();
            $tabla->timestamp('revocado_en')->nullable();
            $tabla->foreignId('revocado_por')->nullable()->constrained('users')->nullOnDelete();
            $tabla->timestamps();

            $tabla->unique(['user_id', 'identificador_hash']);
            $tabla->index('identificador_hash');
        });

        Schema::table('personal_access_tokens', function (Blueprint $tabla): void {
            $tabla->foreignId('dispositivo_de_terreno_id')
                ->nullable()
                ->after('tokenable_id')
                ->constrained('dispositivos_de_terreno')
                ->nullOnDelete();
        });
    }

    public function down(): void
    {
        Schema::table('personal_access_tokens', function (Blueprint $tabla): void {
            $tabla->dropConstrainedForeignId('dispositivo_de_terreno_id');
        });

        Schema::dropIfExists('dispositivos_de_terreno');
    }
};
```

**Paso 4 — el modelo (crear `app/Models/DispositivoDeTerreno.php`):**

```php
<?php

declare(strict_types=1);

namespace App\Models;

use App\Support\Terreno\TelefonosDeTerreno;
use Database\Factories\DispositivoDeTerrenoFactory;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Support\Carbon;

/**
 * Un teléfono (una instalación de la app de terreno) desde el que entró una
 * cuenta.
 *
 * `identificador_hash` es el SHA-256 del identificador que generó el propio
 * teléfono; el identificador no se guarda en ningún lado. La fila «sin
 * identificar» (`TelefonosDeTerreno::SIN_IDENTIFICAR`) agrupa los ingresos de
 * una app que todavía no manda identificador.
 *
 * `revocado_en` y `revocado_por` NO son asignables en masa: sólo los escribe
 * `TelefonosDeTerreno` al revocar o rehabilitar.
 *
 * @property int $id
 * @property int $user_id
 * @property string $identificador_hash
 * @property string|null $etiqueta
 * @property int|null $version_de_la_app
 * @property Carbon|null $primer_uso_en
 * @property Carbon|null $ultimo_uso_en
 * @property Carbon|null $revocado_en
 * @property int|null $revocado_por
 */
final class DispositivoDeTerreno extends Model
{
    /** @use HasFactory<DispositivoDeTerrenoFactory> */
    use HasFactory;

    protected $table = 'dispositivos_de_terreno';

    /** @var list<string> */
    protected $fillable = [
        'user_id',
        'identificador_hash',
        'etiqueta',
        'version_de_la_app',
        'primer_uso_en',
        'ultimo_uso_en',
    ];

    /** @var list<string> */
    protected $hidden = ['identificador_hash'];

    /** @return array<string, string> */
    protected function casts(): array
    {
        return [
            'version_de_la_app' => 'integer',
            'primer_uso_en' => 'datetime',
            'ultimo_uso_en' => 'datetime',
            'revocado_en' => 'datetime',
        ];
    }

    /** @return BelongsTo<User, $this> */
    public function usuario(): BelongsTo
    {
        return $this->belongsTo(User::class, 'user_id');
    }

    public function estaRevocado(): bool
    {
        return $this->revocado_en !== null;
    }

    public function esSinIdentificar(): bool
    {
        return $this->identificador_hash === TelefonosDeTerreno::SIN_IDENTIFICAR;
    }

    /** Cómo se nombra en el panel: nunca la huella. */
    public function nombreParaElPanel(): string
    {
        if ($this->esSinIdentificar()) {
            return 'Sin identificar (app anterior)';
        }

        return $this->etiqueta ?? 'Teléfono sin modelo declarado';
    }
}
```

**Paso 5 — la factory (crear `database/factories/DispositivoDeTerrenoFactory.php`):**

```php
<?php

declare(strict_types=1);

namespace Database\Factories;

use App\Models\DispositivoDeTerreno;
use App\Models\User;
use App\Support\Terreno\TelefonosDeTerreno;
use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Str;

/** @extends Factory<DispositivoDeTerreno> */
final class DispositivoDeTerrenoFactory extends Factory
{
    protected $model = DispositivoDeTerreno::class;

    /** @return array<string, mixed> */
    public function definition(): array
    {
        return [
            'user_id' => User::factory(),
            'identificador_hash' => TelefonosDeTerreno::huella((string) Str::uuid()),
            'etiqueta' => 'Google Pixel 7',
            'version_de_la_app' => 137,
            'primer_uso_en' => now(),
            'ultimo_uso_en' => now(),
        ];
    }

    public function revocado(): static
    {
        return $this->state(fn (): array => ['revocado_en' => now()]);
    }

    public function sinIdentificar(): static
    {
        return $this->state(fn (): array => [
            'identificador_hash' => TelefonosDeTerreno::SIN_IDENTIFICAR,
            'etiqueta' => null,
            'version_de_la_app' => null,
        ]);
    }
}
```

**Paso 6 — el servicio (crear `app/Support/Terreno/TelefonosDeTerreno.php`):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Terreno;

use App\Models\DispositivoDeTerreno;
use App\Models\User;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

/**
 * Los teléfonos desde los que entra la app de terreno.
 *
 * Cada instalación de la app genera una vez un identificador aleatorio (UUID
 * v4) y lo manda al ingresar. Acá se guarda su huella, se liga el token a ese
 * teléfono y se decide si el aparato puede entrar.
 *
 * LO QUE ESTO NO ES: una credencial. El identificador lo declara el cliente:
 * quien tenga la contraseña puede presentar uno nuevo. Revocar un teléfono
 * corta SU sesión y no lo deja volver por descuido; si el aparato se perdió con
 * la contraseña conocida, además hay que cambiar la contraseña.
 *
 * - La huella es un SHA-256 simple y no un HMAC con la clave de la app: el
 *   identificador tiene 122 bits aleatorios (no se revierte por fuerza bruta) y
 *   así rotar la clave no deja sin efecto las revocaciones.
 * - No se guarda ni se pide ningún identificador de hardware (Ley 21.719).
 * - Nada de esto va al log de la aplicación.
 *
 * Sin estado: bajo Octane se resuelve en cada petición.
 */
final class TelefonosDeTerreno
{
    /** El interruptor Pennant: encendido, la app sin identificador recibe «actualiza la app». */
    public const INTERRUPTOR = 'exigir-telefono-identificado';

    /** La «huella» de una app que no manda identificador: una fila por cuenta. */
    public const SIN_IDENTIFICAR = 'sin-identificar';

    /** Teléfonos vigentes por cuenta: quien tenga una contraseña no llena la tabla. */
    public const MAXIMO_POR_CUENTA = 10;

    /** UUID versión 4, en minúsculas, y nada más. */
    public const REGLA_DE_INSTALACION = 'regex:/^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/D';

    public const REVOCADO = 'revocado';

    public const DEMASIADOS = 'demasiados';

    /** Lo único del identificador que se guarda. */
    public static function huella(?string $instalacion): string
    {
        if ($instalacion === null || $instalacion === '') {
            return self::SIN_IDENTIFICAR;
        }

        return hash('sha256', 'dispositivo-de-terreno:'.$instalacion);
    }

    /**
     * Con qué se liga el desafío del segundo factor.
     *
     * Sin identificador es el nombre del dispositivo tal cual (el
     * comportamiento de siempre). Con identificador es `nombre#huella`: el
     * segundo paso tiene que venir del mismo teléfono que abrió el desafío. El
     * cliente no puede escribir esa cadena en `dispositivo`: mide más de los 60
     * caracteres que ese campo admite.
     */
    public static function ligadura(string $dispositivo, ?string $instalacion): string
    {
        $huella = self::huella($instalacion);

        return $huella === self::SIN_IDENTIFICAR ? $dispositivo : $dispositivo.'#'.$huella;
    }

    /**
     * El modelo que declara el cliente, apto para mostrarlo en el panel: sólo
     * letras, números, espacio y `._-+()`, hasta 60 caracteres.
     */
    public static function etiquetaLimpia(?string $modelo): ?string
    {
        if ($modelo === null) {
            return null;
        }

        $sinRaros = (string) preg_replace('/[^\p{L}\p{N} ._\-+()]/u', '', $modelo);
        $limpio = trim((string) preg_replace('/\s+/u', ' ', $sinRaros));

        return $limpio === '' ? null : mb_substr($limpio, 0, 60);
    }

    /**
     * Por qué ESTE teléfono no puede entrar con ESTA cuenta, o null si puede.
     *
     * Se llama DESPUÉS de acertar la contraseña: quien no la tiene no averigua
     * nada del teléfono.
     *
     * Un aparato revocado no entra con NINGUNA cuenta: se busca la huella en
     * todas las filas. La fila «sin identificar» es la excepción, porque no
     * identifica un aparato: se mira sólo la de esta cuenta.
     */
    public function motivoDeBloqueo(User $usuario, ?string $instalacion): ?string
    {
        $huella = self::huella($instalacion);

        $revocado = DispositivoDeTerreno::query()
            ->where('identificador_hash', $huella)
            ->whereNotNull('revocado_en')
            ->when($huella === self::SIN_IDENTIFICAR, fn ($consulta) => $consulta->where('user_id', $usuario->id))
            ->exists();

        if ($revocado) {
            return self::REVOCADO;
        }

        $yaRegistrado = DispositivoDeTerreno::query()
            ->where('user_id', $usuario->id)
            ->where('identificador_hash', $huella)
            ->exists();

        if ($yaRegistrado) {
            return null;
        }

        $vigentes = DispositivoDeTerreno::query()
            ->where('user_id', $usuario->id)
            ->whereNull('revocado_en')
            ->count();

        return $vigentes >= self::MAXIMO_POR_CUENTA ? self::DEMASIADOS : null;
    }

    /**
     * Anota el ingreso de este teléfono y devuelve su registro. Se llama al
     * EMITIR el token, nunca antes.
     *
     * `firstOrCreate()` ya resuelve dos ingresos simultáneos del mismo aparato:
     * el índice único hace fallar al segundo y el framework relee la fila.
     */
    public function registrar(User $usuario, ?string $instalacion, ?string $modelo, int $version): DispositivoDeTerreno
    {
        $huella = self::huella($instalacion);
        $ahora = now();

        $telefono = DispositivoDeTerreno::query()->firstOrCreate(
            ['user_id' => $usuario->id, 'identificador_hash' => $huella],
            ['primer_uso_en' => $ahora],
        );

        // Sin identificador no hay a qué aparato atribuir el modelo ni la versión.
        $identificado = $huella !== self::SIN_IDENTIFICAR;

        $telefono->forceFill([
            'etiqueta' => $identificado ? (self::etiquetaLimpia($modelo) ?? $telefono->etiqueta) : null,
            'version_de_la_app' => $identificado && $version > 0 ? $version : ($identificado ? $telefono->version_de_la_app : null),
            'ultimo_uso_en' => $ahora,
        ])->save();

        return $telefono;
    }

    /**
     * La respuesta a un teléfono que no puede entrar.
     *
     * El rechazo por revocación queda en `activity('seguridad')` con la cuenta
     * y la huella de la IP: contraseña buena desde un aparato dado de baja es
     * la señal que hay que poder revisar. No se guarda el modelo ni la huella
     * del aparato.
     */
    public static function rechazar(Request $request, User $usuario, string $motivo): JsonResponse
    {
        if ($motivo === self::DEMASIADOS) {
            return response()->json([
                'message' => 'Tu cuenta ya tiene demasiados teléfonos registrados. Pide a la central que dé de baja los que ya no usas.',
                'codigo_de_error' => 'demasiados_telefonos',
            ], Response::HTTP_UNPROCESSABLE_ENTITY);
        }

        activity('seguridad')
            ->performedOn($usuario)
            ->withProperties([
                'guard' => 'terreno',
                'ip_hash' => hash_hmac('sha256', (string) $request->ip(), (string) config('app.key')),
            ])
            ->log('Ingreso rechazado: teléfono revocado');

        return response()->json([
            'message' => 'Este teléfono fue dado de baja para la app de terreno. Pide a la central que lo rehabilite.',
            'codigo_de_error' => 'telefono_revocado',
        ], Response::HTTP_FORBIDDEN);
    }
}
```

**Paso 7 — `config/features.php`:** agregar al final del arreglo, después de la entrada `'segundo-factor-de-terreno' => false,` y antes del `];`:

```php

    // Exigir que la app de terreno se identifique como teléfono. Nace APAGADO:
    // apagado, una app que no manda su identificador de instalación entra y
    // queda registrada como «sin identificar». Encendido, esa app recibe el
    // 426 de «actualiza la app» antes de mirar sus credenciales. NO se
    // enciende mientras en Usuarios siga apareciendo algún teléfono «sin
    // identificar» con uso reciente (docs/DESPLIEGUE.md, «Teléfonos de la app
    // de terreno»). Se administra desde el panel («Interruptores del sistema»).
    'exigir-telefono-identificado' => false,
```

**Paso 8 — `app/Support/Interruptores/InterruptoresAdministrables.php`:** dentro de `$interruptores = [ ... ]`, después de la entrada de `segundo-factor-de-terreno`:

```php
            new InterruptorAdministrable(
                clave: 'exigir-telefono-identificado',
                nombre: 'Exigir teléfono identificado en la app de terreno',
                descripcion: 'Exige que la app de terreno se presente con el identificador de su instalación. Apagado, una app anterior entra igual y queda registrada como «sin identificar». Encendido, esa app recibe el aviso de actualizar y no puede ingresar.',
                avisoLegal: 'Confirma que ningún teléfono en uso aparece como «sin identificar» en Usuarios. Una app que no mande su identificador recibirá el aviso de actualizar y no podrá ingresar.',
                consecuenciaAlApagar: 'La app que no manda identificador vuelve a entrar y queda como «sin identificar». Las sesiones ya abiertas en los teléfonos no cambian.',
            ),
```

No se toca nada más de ese archivo.

**Paso 9 — `app/Http/Controllers/Api/TokenTerrenoController.php`:**

9.a. Agregar dos imports, en orden alfabético: `use App\Models\DispositivoDeTerreno;` (antes de `use App\Models\User;`) y `use App\Support\Terreno\TelefonosDeTerreno;` (después de `use App\Support\Terreno\DesafioDeIngreso;`).

9.b. En el docblock de la clase, reemplazar el párrafo que empieza con ` * OJO CON «POR DISPOSITIVO»:` y termina con ` * identificador propio por aparato.` (nueve líneas) por:

```php
 * POR TELÉFONO: la app nueva manda el identificador de su instalación
 * (`instalacion`, un UUID v4 que genera el propio teléfono) y el servidor
 * registra el aparato y liga el token a él (`App\Support\Terreno\TelefonosDeTerreno`,
 * columna `personal_access_tokens.dispositivo_de_terreno_id`). El NOMBRE del
 * token sigue siendo el que manda el cliente (`app-terreno`): no identifica un
 * aparato y `--dispositivo=app-terreno` sigue siendo todo el parque. Una app
 * que no manda identificador queda como «sin identificar» mientras el
 * interruptor `exigir-telefono-identificado` esté apagado. Para un teléfono
 * perdido: «Revocar un teléfono» en Usuarios y, si la contraseña pudo quedar
 * expuesta, además rotarla (`docs/DESPLIEGUE.md`).
```

9.c. Reemplazar el método `__invoke()` COMPLETO (desde `public function __invoke(` hasta su `}` de cierre, justo antes del docblock de `buscarLaCuenta()`) por:

```php
    public function __invoke(
        Request $request,
        Timebox $timebox,
        DesafioDeIngreso $desafios,
        CodigoDeTerrenoPorCorreo $correo,
        TelefonosDeTerreno $telefonos,
    ): JsonResponse {
        $datos = $request->validate([
            // `ascii` (pista 9, auditoría 2026-09-29): la base compara el
            // correo con una colación que ignora tildes y ancho completo, así
            // que «pátrullero@…» encontraba la misma cuenta con una llave de
            // limitador nueva y el tope por cuenta se esquivaba variando la
            // escritura. Rechazada acá, la variante nunca llega a la consulta.
            'email' => ['required', 'ascii', 'email'],
            'password' => ['required', 'string'],
            'dispositivo' => ['required', 'string', 'max:60'],
            'acepta_segundo_factor' => ['sometimes', 'nullable', 'boolean'],
            // El identificador de la instalación: UUID v4 y nada más. Lo que no
            // calce se rechaza acá, antes de mirar la cuenta.
            'instalacion' => ['sometimes', 'nullable', 'string', TelefonosDeTerreno::REGLA_DE_INSTALACION],
            // El modelo es texto del cliente: se sanea antes de guardarlo.
            'modelo' => ['sometimes', 'nullable', 'string', 'max:120'],
        ]);

        $dispositivo = (string) $datos['dispositivo'];
        $instalacion = is_string($datos['instalacion'] ?? null) ? $datos['instalacion'] : null;
        $modelo = is_string($datos['modelo'] ?? null) ? $datos['modelo'] : null;

        $exigido = Feature::active(DesafioDeIngreso::INTERRUPTOR);

        /*
         * La app que no conoce el segundo paso no puede recibir un 202: lo
         * guardaría como token. Recibe el 426 que ya sabe mostrar. Va ANTES de
         * mirar las credenciales: responde igual con la buena y con la mala, así
         * que no confirma nada de la cuenta. El campo lo escribe el cliente, pero
         * sólo elige entre este 426 y el 202: ninguno entrega un token.
         */
        if ($exigido && ! $request->boolean('acepta_segundo_factor')) {
            return ExigirVersionMinimaDeTerreno::respuestaDeActualizar();
        }

        /*
         * Con `exigir-telefono-identificado` encendido, la app que no manda su
         * identificador también recibe el 426, y también ANTES de mirar las
         * credenciales: no dice nada de la cuenta.
         */
        if ($instalacion === null && Feature::active(TelefonosDeTerreno::INTERRUPTOR)) {
            return ExigirVersionMinimaDeTerreno::respuestaDeActualizar();
        }

        $usuario = $this->buscarLaCuenta($timebox, (string) $datos['email'], (string) $datos['password']);

        if ($usuario === null) {
            self::anotarElRechazo($request);

            // Mismo mensaje para «no existe», «contraseña mala» y «no es de
            // terreno»: distinguirlos permitiría averiguar qué correos son de
            // funcionarios municipales y cuáles credenciales son buenas.
            throw ValidationException::withMessages([
                'email' => 'Las credenciales no coinciden.',
            ]);
        }

        // Recién con la contraseña acertada se mira el teléfono: quien no la
        // tiene no averigua si un aparato está dado de baja.
        $bloqueo = $telefonos->motivoDeBloqueo($usuario, $instalacion);

        if ($bloqueo !== null) {
            return TelefonosDeTerreno::rechazar($request, $usuario, $bloqueo);
        }

        if (! $exigido) {
            return self::respuestaConToken(
                $usuario,
                $dispositivo,
                $telefonos->registrar($usuario, $instalacion, $modelo, ExigirVersionMinimaDeTerreno::versionDeclarada($request)),
            );
        }

        // El desafío queda ligado al teléfono que lo abrió, no sólo al nombre.
        return $this->respuestaConDesafio($usuario, TelefonosDeTerreno::ligadura($dispositivo, $instalacion), $desafios, $correo);
    }
```

9.d. Reemplazar el método `respuestaConToken()` COMPLETO (con su docblock) por:

```php
    /**
     * Emite el token de la app, ligado al teléfono que lo pidió. Es la emisión
     * de siempre, en un solo lugar: la usan el ingreso de un paso (interruptor
     * apagado) y el segundo paso.
     */
    public static function respuestaConToken(User $usuario, string $dispositivo, DispositivoDeTerreno $telefono): JsonResponse
    {
        // Un token vivo por TELÉFONO: volver a ingresar desde el mismo aparato
        // reemplaza su token y no toca el de otro aparato de la misma cuenta.
        // Los tokens sin teléfono ligado (los emitidos antes de que existiera
        // el registro) también se reemplazan, como se hizo siempre: si no,
        // quedaría viva una credencial que ya nadie tiene.
        $usuario->tokens()
            ->where('name', $dispositivo)
            ->where(fn ($consulta) => $consulta
                ->where('dispositivo_de_terreno_id', $telefono->id)
                ->orWhereNull('dispositivo_de_terreno_id'))
            ->delete();

        $token = $usuario->createToken($dispositivo, ['terreno']);

        // La columna no es asignable en masa en el modelo de Sanctum: se
        // escribe a propósito, y sólo acá.
        $token->accessToken->forceFill(['dispositivo_de_terreno_id' => $telefono->id])->save();

        return response()->json([
            'token' => $token->plainTextToken,
            'nombre' => $usuario->name,
            // El nombre del canal privado `terreno.usuario.{id}` (avisos en vivo del
            // APK). Es el id de quien se autentica: el canal sólo lo firma si coincide.
            'usuario_id' => $usuario->id,
            // La app se instala una vez y puede apuntar a otro servidor, así que
            // no puede traer esto horneado: se lo pide a quien la autentica.
            'reverb' => self::configuracionDeReverb(),
        ]);
    }
```

No se toca `buscarLaCuenta()`, `respuestaConDesafio()`, `anotarElRechazo()` ni `configuracionDeReverb()`.

**Paso 10 — `app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php` (sólo para que compile; la Tarea 2 lo completa):** agregar `use App\Support\Terreno\TelefonosDeTerreno;` (después de `use App\Support\Terreno\DesafioDeIngreso;`) y reemplazar la ÚLTIMA línea de `resolver()`:

```php
        return TokenTerrenoController::respuestaConToken($usuario, $dispositivo);
```

por:

```php
        return TokenTerrenoController::respuestaConToken(
            $usuario,
            $dispositivo,
            app(TelefonosDeTerreno::class)->registrar($usuario, null, null, 0),
        );
```

**Paso 11 — candados de la lista de interruptores (se amplían, no se aflojan):**

En `tests/Feature/CambiadorDeInterruptoresTest.php`:

- Después de `const CLAVE_SEGUNDO_FACTOR_DE_TERRENO = 'segundo-factor-de-terreno';` agregar la línea `const CLAVE_TELEFONO_IDENTIFICADO = 'exigir-telefono-identificado';`.
- Reemplazar el caso `it('la allowlist de hoy es exactamente grabacion-de-terreno y segundo-factor-de-terreno', ...)` completo por:

```php
it('la allowlist de hoy es exactamente grabacion-de-terreno, segundo-factor-de-terreno y exigir-telefono-identificado', function () {
    expect(array_keys(InterruptoresAdministrables::todos()))->toBe([CLAVE_GRABACION, CLAVE_SEGUNDO_FACTOR_DE_TERRENO, CLAVE_TELEFONO_IDENTIFICADO]);
});
```

- En el caso `it('la allowlist no expone el resto de las features', ...)`, reemplazar `in_array($clave, [CLAVE_GRABACION, CLAVE_SEGUNDO_FACTOR_DE_TERRENO], true)` por `in_array($clave, [CLAVE_GRABACION, CLAVE_SEGUNDO_FACTOR_DE_TERRENO, CLAVE_TELEFONO_IDENTIFICADO], true)`.

En `tests/Feature/InterruptoresDelSistemaPaginaTest.php`, reemplazar el caso `it('muestra solo los interruptores administrables: grabación y segundo factor de terreno', ...)` completo por:

```php
it('muestra solo los interruptores administrables: grabación, segundo factor de terreno y teléfono identificado', function () {
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->assertSee('Grabación de voz en terreno (Dictar)')
        ->assertSee('Segundo factor en la app de terreno')
        ->assertSee('Exigir teléfono identificado en la app de terreno')
        ->assertSee('Apagado')
        ->assertDontSee('modo-demostracion')
        ->assertDontSee('patente-por-foto')
        ->assertDontSee('consola-react');
});
```

Ninguna otra afirmación de esos dos archivos se toca.

**Paso 12 — verde y vecinos:**

```bash
bash "$S/verificar.sh" telefono-vinculado 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TelefonoVinculado/IngresoRegistraElTelefonoTest.php'
bash "$S/verificar.sh" telefono-vinculado 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TokenAppTerrenoTest.php tests/Feature/CaducidadDeTokensTest.php tests/Feature/RevocarTokensDeTerrenoTest.php tests/Feature/RevocarDesdeElPanelTest.php tests/Feature/DesvincularFuncionarioTest.php tests/Feature/CuentaDesvinculadaNoEntraTest.php tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php tests/Feature/VidaDelTokenDeTerrenoTest.php tests/Feature/RegistroDeIntentosFallidosTest.php tests/Feature/SegundoFactorDeTerreno'
bash "$S/verificar.sh" telefono-vinculado 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/SupresionCoherenteConElEsquemaTest.php'
bash "$S/verificar.sh" telefono-vinculado 1 './vendor/bin/pint --test app/Models/DispositivoDeTerreno.php app/Support/Terreno/TelefonosDeTerreno.php app/Http/Controllers/Api/TokenTerrenoController.php app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php app/Support/Interruptores/InterruptoresAdministrables.php config/features.php database/migrations/2026_11_18_150000_crear_dispositivos_de_terreno.php database/factories/DispositivoDeTerrenoFactory.php tests/Feature/TelefonoVinculado tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php'
bash "$S/verificar.sh" telefono-vinculado 1 './vendor/bin/phpstan analyse --memory-limit=2G'
```

**Paso 13 — commit:**

```bash
git add -- tests/Feature/TelefonoVinculado/IngresoRegistraElTelefonoTest.php database/migrations/2026_11_18_150000_crear_dispositivos_de_terreno.php app/Models/DispositivoDeTerreno.php database/factories/DispositivoDeTerrenoFactory.php app/Support/Terreno/TelefonosDeTerreno.php
git commit --only -m "feat(terreno): registra el teléfono de cada ingreso y liga el token a él

Cada instalación de la app manda un identificador propio; el servidor guarda
solo su huella y deja de pisar la sesión de otro teléfono de la misma cuenta.
La app anterior entra como «sin identificar» mientras el interruptor
exigir-telefono-identificado esté apagado." -- tests/Feature/TelefonoVinculado/IngresoRegistraElTelefonoTest.php database/migrations/2026_11_18_150000_crear_dispositivos_de_terreno.php app/Models/DispositivoDeTerreno.php database/factories/DispositivoDeTerrenoFactory.php app/Support/Terreno/TelefonosDeTerreno.php config/features.php app/Support/Interruptores/InterruptoresAdministrables.php app/Http/Controllers/Api/TokenTerrenoController.php app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php
```

## Tarea 2: el segundo factor queda ligado al teléfono real

**Archivos:**

- Nuevo: `tests/Feature/TelefonoVinculado/SegundoFactorLigadoAlTelefonoTest.php`
- Modificar: `app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php`

**Contrato:**

- `POST /api/terreno/token/verificar` acepta además `instalacion` (misma regla) y `modelo` (máx. 120). `POST /api/terreno/token/reenviar` acepta además `instalacion`.
- El desafío se resuelve con `TelefonosDeTerreno::ligadura($dispositivo, $instalacion)`: otro identificador, o ninguno cuando se abrió con uno, responde el `desafio_vencido` de siempre.
- El teléfono se registra recién cuando el segundo paso emite el token.
- Un teléfono revocado entre el primer paso y el segundo: 403 `telefono_revocado`, el desafío se consume.

**Paso 1 — el test, completo (crear `tests/Feature/TelefonoVinculado/SegundoFactorLigadoAlTelefonoTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\DispositivoDeTerreno;
use App\Models\User;
use App\Support\Roles;
use App\Support\Terreno\DesafioDeIngreso;
use App\Support\Terreno\TelefonosDeTerreno;
use Database\Seeders\RolesSeeder;
use Filament\Auth\MultiFactor\App\AppAuthentication;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Laravel\Pennant\Feature;
use Laravel\Sanctum\PersonalAccessToken;
use Muni\Mfa\Metodos\Totp;

uses(RefreshDatabase::class);

/*
 * Con el segundo factor exigido, el desafío se ligaba al NOMBRE del
 * dispositivo, que es el mismo en todos los teléfonos. Ahora se liga al
 * identificador de la instalación: el segundo paso tiene que venir del mismo
 * teléfono que puso la contraseña, y el teléfono se registra recién cuando el
 * token sale.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    Notification::fake();
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);

    $this->patrullero = User::factory()->create(['password' => bcrypt('Password123!')]);
    $this->patrullero->assignRole(Roles::PATRULLERO);
    // Secreto aleatorio en cada corrida: la fuente no guarda una semilla TOTP.
    $this->patrullero->forceFill(['app_authentication_secret' => app(Totp::class)->nuevoSecreto()])->save();

    $this->instalacionA = '0b9d6f0e-2c1a-4e57-9d3b-6a1f4c2e8b10';
    $this->instalacionB = '7c4e1a92-5b3d-4f08-a6c1-2d9e0f3b7a55';

    $this->abrir = function (?string $instalacion) {
        return $this->postJson('/api/terreno/token', array_filter([
            'email' => $this->patrullero->email,
            'password' => 'Password123!',
            'dispositivo' => 'app-terreno',
            'acepta_segundo_factor' => true,
            'instalacion' => $instalacion,
        ], fn ($valor): bool => $valor !== null));
    };

    $this->verificar = function (string $desafio, ?string $instalacion, array $cabeceras = []) {
        return $this->postJson('/api/terreno/token/verificar', array_filter([
            'desafio' => $desafio,
            'dispositivo' => 'app-terreno',
            'metodo' => 'totp',
            'codigo' => AppAuthentication::make()->getCurrentCode(
                $this->patrullero,
                (string) $this->patrullero->getAppAuthenticationSecret(),
            ),
            'instalacion' => $instalacion,
            'modelo' => $instalacion === null ? null : 'Google Pixel 7',
        ], fn ($valor): bool => $valor !== null), $cabeceras);
    };
});

it('el primer paso no registra el teléfono, y el desafío guarda la huella y no el identificador', function () {
    $desafio = (string) ($this->abrir)($this->instalacionA)->assertStatus(202)->json('desafio');

    $guardado = Cache::get('terreno:desafio:'.hash('sha256', $desafio));

    expect(DispositivoDeTerreno::query()->count())->toBe(0)
        ->and($guardado['dispositivo'])->toBe('app-terreno#'.TelefonosDeTerreno::huella($this->instalacionA))
        ->and((string) json_encode($guardado))->not->toContain($this->instalacionA);
});

it('el segundo paso desde el mismo teléfono emite el token y recién ahí lo registra', function () {
    $desafio = (string) ($this->abrir)($this->instalacionA)->assertStatus(202)->json('desafio');

    $respuesta = ($this->verificar)($desafio, $this->instalacionA, ['X-Terreno-Version' => '140']);

    $respuesta->assertOk()->assertJsonStructure(['token', 'nombre', 'usuario_id', 'reverb']);

    $telefono = DispositivoDeTerreno::query()->sole();
    $token = PersonalAccessToken::findToken((string) $respuesta->json('token'));

    expect($telefono->user_id)->toBe($this->patrullero->id)
        ->and($telefono->identificador_hash)->toBe(TelefonosDeTerreno::huella($this->instalacionA))
        ->and($telefono->etiqueta)->toBe('Google Pixel 7')
        ->and($telefono->version_de_la_app)->toBe(140)
        ->and($token)->not->toBeNull()
        ->and($token->name)->toBe('app-terreno')
        ->and((int) $token->getAttribute('dispositivo_de_terreno_id'))->toBe($telefono->id);
});

it('el segundo paso desde otro identificador no completa el ingreso, y el teléfono que lo abrió todavía puede', function () {
    $desafio = (string) ($this->abrir)($this->instalacionA)->assertStatus(202)->json('desafio');

    ($this->verificar)($desafio, $this->instalacionB)
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'desafio_vencido');

    expect($this->patrullero->tokens()->count())->toBe(0)
        ->and(DispositivoDeTerreno::query()->count())->toBe(0);

    ($this->verificar)($desafio, $this->instalacionA)->assertOk();

    expect($this->patrullero->tokens()->count())->toBe(1);
});

it('un desafío abierto con identificador no se completa sin identificador', function () {
    $desafio = (string) ($this->abrir)($this->instalacionA)->assertStatus(202)->json('desafio');

    ($this->verificar)($desafio, null)
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'desafio_vencido');

    expect($this->patrullero->tokens()->count())->toBe(0);
});

it('un desafío abierto sin identificador no se completa declarando uno, y sin declararlo queda sin identificar', function () {
    $desafio = (string) ($this->abrir)(null)->assertStatus(202)->json('desafio');

    ($this->verificar)($desafio, $this->instalacionA)
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'desafio_vencido');

    ($this->verificar)($desafio, null)->assertOk();

    expect(DispositivoDeTerreno::query()->sole()->identificador_hash)->toBe(TelefonosDeTerreno::SIN_IDENTIFICAR);
});

it('pedir otro código por correo exige el mismo teléfono que abrió el desafío', function () {
    $desafio = (string) ($this->abrir)($this->instalacionA)->assertStatus(202)->json('desafio');

    $this->postJson('/api/terreno/token/reenviar', [
        'desafio' => $desafio,
        'dispositivo' => 'app-terreno',
        'instalacion' => $this->instalacionB,
    ])->assertStatus(422)->assertJsonPath('codigo_de_error', 'desafio_vencido');

    Notification::assertNothingSent();

    $this->postJson('/api/terreno/token/reenviar', [
        'desafio' => $desafio,
        'dispositivo' => 'app-terreno',
        'instalacion' => $this->instalacionA,
    ])->assertOk()->assertJsonStructure(['correo', 'correo_enmascarado']);
});

it('un teléfono revocado no abre el desafío: 403 claro, sin desafío y sin correo', function () {
    DispositivoDeTerreno::factory()->revocado()->create([
        'user_id' => $this->patrullero->id,
        'identificador_hash' => TelefonosDeTerreno::huella($this->instalacionA),
    ]);

    ($this->abrir)($this->instalacionA)
        ->assertStatus(403)
        ->assertJsonPath('codigo_de_error', 'telefono_revocado')
        ->assertJsonMissingPath('desafio');

    Notification::assertNothingSent();
});

it('un teléfono revocado después de abrir el desafío no recibe el token, y el desafío muere', function () {
    $desafio = (string) ($this->abrir)($this->instalacionA)->assertStatus(202)->json('desafio');

    DispositivoDeTerreno::factory()->revocado()->create([
        'user_id' => $this->patrullero->id,
        'identificador_hash' => TelefonosDeTerreno::huella($this->instalacionA),
    ]);

    ($this->verificar)($desafio, $this->instalacionA)
        ->assertStatus(403)
        ->assertJsonPath('codigo_de_error', 'telefono_revocado');

    expect($this->patrullero->tokens()->count())->toBe(0)
        ->and(Cache::has('terreno:desafio:'.hash('sha256', $desafio)))->toBeFalse();

    ($this->verificar)($desafio, $this->instalacionA)
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'desafio_vencido');
});

it('con los dos interruptores encendidos, el segundo paso sin identificador recibe el 426 de actualizar', function () {
    $desafio = (string) ($this->abrir)(null)->assertStatus(202)->json('desafio');

    Feature::activate(TelefonosDeTerreno::INTERRUPTOR);

    ($this->verificar)($desafio, null)
        ->assertStatus(426)
        ->assertJsonStructure(['message', 'version_minima', 'url_actualizacion']);

    expect($this->patrullero->tokens()->count())->toBe(0);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" telefono-vinculado 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TelefonoVinculado/SegundoFactorLigadoAlTelefonoTest.php'
```

Esperado: falla (el segundo paso todavía ignora `instalacion`).

**Paso 3 — `app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php`:**

3.a. Imports: agregar `use App\Http\Middleware\ExigirVersionMinimaDeTerreno;` (después de `use App\Http\Controllers\Controller;`) y `use Laravel\Pennant\Feature;` (después de `use Illuminate\Validation\Rule;`). `use App\Support\Terreno\TelefonosDeTerreno;` ya está desde la Tarea 1.

3.b. En el docblock de la clase, reemplazar las dos últimas líneas de texto:

```php
 * Todo rechazo del desafío responde lo mismo (`desafio_vencido`): no se dice
 * si no existe, venció, ya se usó o es de otro dispositivo.
```

por:

```php
 * Todo rechazo del desafío responde lo mismo (`desafio_vencido`): no se dice
 * si no existe, venció, ya se usó o es de otro teléfono.
 *
 * El desafío queda ligado al identificador de la instalación que lo abrió
 * (`TelefonosDeTerreno::ligadura()`): el segundo paso tiene que mandar el
 * mismo. El teléfono se registra recién acá, al emitir el token.
```

3.c. Reemplazar el constructor por:

```php
    public function __construct(
        private readonly DesafioDeIngreso $desafios,
        private readonly ContadorDeIntentos $contador,
        private readonly SelectorDeMetodos $selector,
        private readonly TelefonosDeTerreno $telefonos,
    ) {}
```

3.d. Reemplazar el método `verificar()` COMPLETO por:

```php
    public function verificar(Request $request): JsonResponse
    {
        $request->validate([
            'desafio' => ['required', 'string', 'size:64'],
            'dispositivo' => ['required', 'string', 'max:60'],
            'metodo' => ['required', 'string', Rule::in(DesafioDeIngreso::METODOS)],
            'codigo' => ['required', 'string', 'max:32'],
            'instalacion' => ['sometimes', 'nullable', 'string', TelefonosDeTerreno::REGLA_DE_INSTALACION],
            'modelo' => ['sometimes', 'nullable', 'string', 'max:120'],
        ]);

        $instalacion = self::textoONull($request->input('instalacion'));

        // Igual que en el primer paso: con el interruptor encendido, la app que
        // no se identifica recibe «actualiza la app» antes de mirar nada más.
        if ($instalacion === null && Feature::active(TelefonosDeTerreno::INTERRUPTOR)) {
            return ExigirVersionMinimaDeTerreno::respuestaDeActualizar();
        }

        $desafio = $request->string('desafio')->toString();

        // Una verificación a la vez por desafío: dos peticiones paralelas con
        // el mismo código de correo no pueden emitir dos tokens.
        $cerrojo = Cache::lock('terreno:desafio:cerrojo:'.DesafioDeIngreso::huella($desafio), 10);

        if (! $cerrojo->get()) {
            return self::bloqueado('Ya se está verificando este ingreso. Espera un momento.', 'en_curso', 2);
        }

        try {
            return $this->resolver(
                $request,
                $desafio,
                $request->string('dispositivo')->toString(),
                $instalacion,
                self::textoONull($request->input('modelo')),
                $request->string('metodo')->toString(),
                $request->string('codigo')->toString(),
            );
        } finally {
            $cerrojo->release();
        }
    }
```

3.e. En `reenviar()`: agregar a las reglas de validación, después de la línea de `'solo_si_falta'`, la línea:

```php
            'instalacion' => ['sometimes', 'nullable', 'string', TelefonosDeTerreno::REGLA_DE_INSTALACION],
```

y reemplazar el bloque:

```php
        $usuario = $this->desafios->resolver(
            $request->string('desafio')->toString(),
            $request->string('dispositivo')->toString(),
        );
```

por:

```php
        $usuario = $this->desafios->resolver(
            $request->string('desafio')->toString(),
            TelefonosDeTerreno::ligadura(
                $request->string('dispositivo')->toString(),
                self::textoONull($request->input('instalacion')),
            ),
        );
```

3.f. En `resolver()`: reemplazar la firma y el primer bloque. Lo que hoy dice:

```php
    private function resolver(
        string $desafio,
        string $dispositivo,
        string $idDelMetodo,
        string $codigo,
    ): JsonResponse {
        // 1. El desafío. Sin él no hay cuenta: no se toca ningún contador.
        $usuario = $this->desafios->resolver($desafio, $dispositivo);

        if ($usuario === null) {
            return self::vencido();
        }
```

queda:

```php
    private function resolver(
        Request $request,
        string $desafio,
        string $dispositivo,
        ?string $instalacion,
        ?string $modelo,
        string $idDelMetodo,
        string $codigo,
    ): JsonResponse {
        // 1. El desafío, ligado al teléfono que lo abrió. Sin él no hay
        // cuenta: no se toca ningún contador.
        $usuario = $this->desafios->resolver($desafio, TelefonosDeTerreno::ligadura($dispositivo, $instalacion));

        if ($usuario === null) {
            return self::vencido();
        }

        // 1b. El teléfono pudo darse de baja después de abrir el desafío: no
        // recibe el token y el desafío muere. No gasta intentos de la cuenta.
        $bloqueo = $this->telefonos->motivoDeBloqueo($usuario, $instalacion);

        if ($bloqueo !== null) {
            $this->desafios->consumir($desafio);

            return TelefonosDeTerreno::rechazar($request, $usuario, $bloqueo);
        }
```

3.g. En `resolver()`, reemplazar el `return` final que dejó la Tarea 1:

```php
        return TokenTerrenoController::respuestaConToken(
            $usuario,
            $dispositivo,
            app(TelefonosDeTerreno::class)->registrar($usuario, null, null, 0),
        );
```

por:

```php
        return TokenTerrenoController::respuestaConToken(
            $usuario,
            $dispositivo,
            $this->telefonos->registrar($usuario, $instalacion, $modelo, ExigirVersionMinimaDeTerreno::versionDeclarada($request)),
        );
```

3.h. Agregar al final de la clase, después de `tope()`:

```php

    /** Un texto no vacío del cuerpo, o null. */
    private static function textoONull(mixed $valor): ?string
    {
        return is_string($valor) && $valor !== '' ? $valor : null;
    }
```

El resto de `resolver()` (pasos 2 a 8, topes y auditoría) no se toca.

**Paso 4 — verde y vecinos:**

```bash
bash "$S/verificar.sh" telefono-vinculado 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TelefonoVinculado tests/Feature/SegundoFactorDeTerreno'
bash "$S/verificar.sh" telefono-vinculado 2 './vendor/bin/pint --test app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php tests/Feature/TelefonoVinculado'
bash "$S/verificar.sh" telefono-vinculado 2 './vendor/bin/phpstan analyse --memory-limit=2G'
```

**Paso 5 — commit:**

```bash
git add -- tests/Feature/TelefonoVinculado/SegundoFactorLigadoAlTelefonoTest.php
git commit --only -m "feat(terreno): liga el desafío del segundo factor al teléfono que lo abrió

El segundo paso tiene que venir de la misma instalación que puso la
contraseña, y el teléfono se registra recién cuando el token sale." -- tests/Feature/TelefonoVinculado/SegundoFactorLigadoAlTelefonoTest.php app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php
```

## Tarea 3: revocar y rehabilitar un teléfono desde Usuarios

**Archivos:**

- Nuevo: `tests/Feature/TelefonoVinculado/RevocarUnTelefonoDesdeElPanelTest.php`
- Modificar: `app/Support/Terreno/TelefonosDeTerreno.php` (dos métodos nuevos y uno privado)
- Modificar: `app/Models/User.php` (una relación)
- Modificar: `app/Filament/Resources/UserResource.php`

**Contrato:**

- `TelefonosDeTerreno::revocar(DispositivoDeTerreno $telefono, User $actor, string $motivo): int` — marca revocadas todas las filas del mismo aparato, borra sus tokens, audita en `activity('terreno')` y devuelve cuántas sesiones cerró.
- `TelefonosDeTerreno::rehabilitar(DispositivoDeTerreno $telefono, User $actor, string $motivo): void`.
- `User::telefonosDeTerreno(): HasMany`.
- Acciones de tabla `revocarTelefono` y `rehabilitarTelefono` en `UserResource`; barreras de servidor `UserResource::revocarTelefonoDe(User $record, array $data): array` y `UserResource::rehabilitarTelefonoDe(User $record, array $data): void`.
- Permisos: revocar con `Permisos::REVOCAR_ACCESO_TERRENO` (el que ya existe); rehabilitar sólo el rol administrador. No hay permiso nuevo ni cambio en `RolesSeeder`.
- «Con confirmación»: el diálogo muestra la lista, pide el motivo y su botón dice «Revocar este teléfono». Es el mismo patrón de «Revocar acceso de terreno» (`UserResource.php:327-361`).

**Paso 1 — el test, completo (crear `tests/Feature/TelefonoVinculado/RevocarUnTelefonoDesdeElPanelTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\UserResource;
use App\Filament\Resources\UserResource\Pages\ListUsers;
use App\Models\DispositivoDeTerreno;
use App\Models\User;
use App\Support\Roles;
use App\Support\Terreno\TelefonosDeTerreno;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Sanctum\PersonalAccessToken;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;
use Symfony\Component\HttpKernel\Exception\HttpException;

use function Pest\Livewire\livewire;

uses(RefreshDatabase::class);

/*
 * Cortar UN teléfono sin cortar a la persona.
 *
 * Quién revoca: quien ya puede «Revocar acceso de terreno» (supervisor, y el
 * administrador). Quién rehabilita: sólo el administrador. Qué queda: la traza
 * en `activity('terreno')` con quién, sobre qué teléfono y el motivo, sin el
 * modelo ni la huella del aparato.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->supervisor = User::factory()->create();
    $this->supervisor->assignRole(Roles::SUPERVISOR);

    $this->admin = User::factory()->create();
    $this->admin->assignRole(Roles::ADMINISTRADOR);

    $this->patrullero = User::factory()->create(['password' => bcrypt('Password123!')]);
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->instalacionA = '0b9d6f0e-2c1a-4e57-9d3b-6a1f4c2e8b10';
    $this->instalacionB = '7c4e1a92-5b3d-4f08-a6c1-2d9e0f3b7a55';

    $this->ingresar = function (User $cuenta, ?string $instalacion, string $modelo = 'Google Pixel 7') {
        return $this->postJson('/api/terreno/token', array_filter([
            'email' => $cuenta->email,
            'password' => 'Password123!',
            'dispositivo' => 'app-terreno',
            'instalacion' => $instalacion,
            'modelo' => $instalacion === null ? null : $modelo,
        ], fn ($valor): bool => $valor !== null));
    };

    $this->telefonoDe = fn (User $cuenta, ?string $instalacion): DispositivoDeTerreno => DispositivoDeTerreno::query()
        ->where('user_id', $cuenta->id)
        ->where('identificador_hash', TelefonosDeTerreno::huella($instalacion))
        ->sole();
});

it('revocar un teléfono corta su sesión y deja viva la del otro teléfono de la misma cuenta', function () {
    $delA = (string) ($this->ingresar)($this->patrullero, $this->instalacionA)->assertOk()->json('token');
    $delB = (string) ($this->ingresar)($this->patrullero, $this->instalacionB, 'Samsung SM-A155M')->assertOk()->json('token');

    $telefonoA = ($this->telefonoDe)($this->patrullero, $this->instalacionA);

    $cerradas = app(TelefonosDeTerreno::class)->revocar($telefonoA, $this->supervisor, 'telefono perdido en patrullaje');

    expect($cerradas)->toBe(1)
        ->and(PersonalAccessToken::findToken($delA))->toBeNull()
        ->and(PersonalAccessToken::findToken($delB))->not->toBeNull();

    $telefonoA->refresh();
    $telefonoB = ($this->telefonoDe)($this->patrullero, $this->instalacionB);

    expect($telefonoA->estaRevocado())->toBeTrue()
        ->and($telefonoA->revocado_por)->toBe($this->supervisor->id)
        ->and($telefonoB->estaRevocado())->toBeFalse();

    // El revocado ya no entra; el otro sí.
    ($this->ingresar)($this->patrullero, $this->instalacionA)->assertStatus(403)->assertJsonPath('codigo_de_error', 'telefono_revocado');
    ($this->ingresar)($this->patrullero, $this->instalacionB, 'Samsung SM-A155M')->assertOk();
});

it('revocar un aparato lo revoca para todas las cuentas que lo usaron', function () {
    $otro = User::factory()->create(['password' => bcrypt('Password123!')]);
    $otro->assignRole(Roles::PATRULLERO);

    $delPatrullero = (string) ($this->ingresar)($this->patrullero, $this->instalacionA)->assertOk()->json('token');
    $delOtro = (string) ($this->ingresar)($otro, $this->instalacionA)->assertOk()->json('token');

    $cerradas = app(TelefonosDeTerreno::class)->revocar(
        ($this->telefonoDe)($this->patrullero, $this->instalacionA),
        $this->supervisor,
        'telefono perdido en patrullaje',
    );

    expect($cerradas)->toBe(2)
        ->and(PersonalAccessToken::findToken($delPatrullero))->toBeNull()
        ->and(PersonalAccessToken::findToken($delOtro))->toBeNull()
        ->and(($this->telefonoDe)($otro, $this->instalacionA)->estaRevocado())->toBeTrue();
});

it('revocar el «sin identificar» corta también las sesiones anteriores al registro y no toca a otras cuentas', function () {
    $otro = User::factory()->create(['password' => bcrypt('Password123!')]);
    $otro->assignRole(Roles::PATRULLERO);

    // Un token de antes del cambio (sin teléfono ligado) y uno de integración.
    $antiguo = $this->patrullero->createToken('pixel-viejo', ['terreno']);
    $integracion = $this->patrullero->createToken('integracion', ['*']);
    $actual = (string) ($this->ingresar)($this->patrullero, null)->assertOk()->json('token');
    $delOtro = (string) ($this->ingresar)($otro, null)->assertOk()->json('token');

    $cerradas = app(TelefonosDeTerreno::class)->revocar(
        ($this->telefonoDe)($this->patrullero, null),
        $this->supervisor,
        'app anterior en un telefono dado de baja',
    );

    expect($cerradas)->toBe(2)
        ->and(PersonalAccessToken::findToken($actual))->toBeNull()
        ->and(PersonalAccessToken::query()->whereKey($antiguo->accessToken->id)->exists())->toBeFalse()
        // El comodín no es de terreno: no se lo lleva por delante.
        ->and(PersonalAccessToken::query()->whereKey($integracion->accessToken->id)->exists())->toBeTrue()
        ->and(PersonalAccessToken::findToken($delOtro))->not->toBeNull()
        ->and(($this->telefonoDe)($otro, null)->estaRevocado())->toBeFalse();
});

it('rehabilitar deja entrar de nuevo al teléfono', function () {
    ($this->ingresar)($this->patrullero, $this->instalacionA)->assertOk();

    $telefono = ($this->telefonoDe)($this->patrullero, $this->instalacionA);
    $servicio = app(TelefonosDeTerreno::class);

    $servicio->revocar($telefono, $this->supervisor, 'telefono perdido en patrullaje');
    ($this->ingresar)($this->patrullero, $this->instalacionA)->assertStatus(403);

    $servicio->rehabilitar($telefono->refresh(), $this->admin, 'el telefono aparecio en la base');

    $telefono->refresh();

    expect($telefono->estaRevocado())->toBeFalse()
        ->and($telefono->revocado_por)->toBeNull();

    ($this->ingresar)($this->patrullero, $this->instalacionA)->assertOk();
});

it('revocar y rehabilitar quedan trazados con quién y por qué, sin el modelo ni la huella del teléfono', function () {
    ($this->ingresar)($this->patrullero, $this->instalacionA)->assertOk();

    $telefono = ($this->telefonoDe)($this->patrullero, $this->instalacionA);
    $servicio = app(TelefonosDeTerreno::class);

    $servicio->revocar($telefono, $this->supervisor, 'telefono perdido en patrullaje');
    $servicio->rehabilitar($telefono->refresh(), $this->admin, 'el telefono aparecio en la base');

    $revocacion = Activity::query()->where('log_name', 'terreno')->where('description', 'Teléfono de terreno revocado desde el panel')->sole();
    $rehabilitacion = Activity::query()->where('log_name', 'terreno')->where('description', 'Teléfono de terreno rehabilitado desde el panel')->sole();

    expect($revocacion->causer_id)->toBe($this->supervisor->id)
        ->and($revocacion->subject_type)->toBe(DispositivoDeTerreno::class)
        ->and($revocacion->subject_id)->toBe($telefono->id)
        ->and($revocacion->properties->all())->toBe([
            'motivo' => 'telefono perdido en patrullaje',
            'tokens_revocados' => 1,
            'cuentas_afectadas' => 1,
        ])
        ->and($rehabilitacion->causer_id)->toBe($this->admin->id)
        ->and($rehabilitacion->properties->all())->toBe([
            'motivo' => 'el telefono aparecio en la base',
            'cuentas_afectadas' => 1,
        ]);

    $todo = (string) Activity::query()->where('log_name', 'terreno')->get()->toJson();

    expect($todo)->not->toContain('Pixel')
        ->and($todo)->not->toContain($telefono->identificador_hash)
        ->and($todo)->not->toContain($this->instalacionA)
        ->and($todo)->not->toContain($this->patrullero->email);
});

it('el supervisor ve «Revocar un teléfono» solo en cuentas con teléfonos vigentes, y no ve «Rehabilitar»', function () {
    $sinTelefonos = User::factory()->create();
    $sinTelefonos->assignRole(Roles::PATRULLERO);

    DispositivoDeTerreno::factory()->create(['user_id' => $this->patrullero->id]);
    DispositivoDeTerreno::factory()->revocado()->create(['user_id' => $this->patrullero->id]);

    $this->actingAs($this->supervisor);

    livewire(ListUsers::class)
        ->assertTableActionVisible('revocarTelefono', $this->patrullero)
        ->assertTableActionHidden('revocarTelefono', $sinTelefonos)
        ->assertTableActionHidden('rehabilitarTelefono', $this->patrullero);
});

it('quien ve Usuarios pero no tiene el permiso de revocar no ve la acción', function () {
    DispositivoDeTerreno::factory()->create(['user_id' => $this->patrullero->id]);

    $encargado = User::factory()->create();
    $encargado->assignRole(Roles::OPERADOR);
    $encargado->givePermissionTo(Permission::findOrCreate('view_any_user', 'web'));

    $this->actingAs($encargado);

    livewire(ListUsers::class)
        ->assertTableActionHidden('revocarTelefono', $this->patrullero)
        ->assertTableActionHidden('rehabilitarTelefono', $this->patrullero);
});

it('el diálogo lista los teléfonos con su último uso y revoca el elegido', function () {
    $delA = (string) ($this->ingresar)($this->patrullero, $this->instalacionA)->assertOk()->json('token');
    $delB = (string) ($this->ingresar)($this->patrullero, $this->instalacionB, 'Samsung SM-A155M')->assertOk()->json('token');

    $telefonoA = ($this->telefonoDe)($this->patrullero, $this->instalacionA);

    $this->actingAs($this->supervisor);

    livewire(ListUsers::class)
        ->mountTableAction('revocarTelefono', $this->patrullero)
        ->assertSee("Revocar un teléfono de {$this->patrullero->name}")
        ->assertSee('Google Pixel 7')
        ->assertSee('Samsung SM-A155M')
        ->assertSee('Último uso')
        ->assertSee('Revocar este teléfono');

    livewire(ListUsers::class)
        ->callTableAction('revocarTelefono', $this->patrullero, [
            'telefono' => $telefonoA->id,
            'motivo' => 'telefono perdido en patrullaje',
        ])
        ->assertHasNoTableActionErrors()
        ->assertNotified('Teléfono revocado');

    expect(PersonalAccessToken::findToken($delA))->toBeNull()
        ->and(PersonalAccessToken::findToken($delB))->not->toBeNull()
        ->and($telefonoA->refresh()->estaRevocado())->toBeTrue()
        ->and($telefonoA->revocado_por)->toBe($this->supervisor->id);
});

it('sin motivo o sin elegir teléfono, el diálogo no revoca nada', function (array $datos, string $campo) {
    $telefono = DispositivoDeTerreno::factory()->create(['user_id' => $this->patrullero->id]);

    $this->actingAs($this->supervisor);

    livewire(ListUsers::class)
        ->callTableAction('revocarTelefono', $this->patrullero, array_merge(['telefono' => $telefono->id], $datos))
        ->assertHasTableActionErrors([$campo]);

    expect($telefono->refresh()->estaRevocado())->toBeFalse();
})->with([
    'sin motivo' => [['motivo' => ''], 'motivo'],
    'motivo con correo' => [['motivo' => 'lo pidio jefe@municipalidadgraneros.cl'], 'motivo'],
    'sin teléfono' => [['telefono' => null, 'motivo' => 'telefono perdido'], 'telefono'],
]);

it('la barrera del servidor no deja revocar el teléfono de otra cuenta ni actuar sin permiso', function () {
    $ajena = User::factory()->create();
    $ajena->assignRole(Roles::PATRULLERO);
    $telefonoAjeno = DispositivoDeTerreno::factory()->create(['user_id' => $ajena->id]);
    $telefonoPropio = DispositivoDeTerreno::factory()->create(['user_id' => $this->patrullero->id]);

    $this->actingAs($this->supervisor);

    // Un id de teléfono que no es de ESA cuenta: no existe para esta acción.
    expect(fn () => UserResource::revocarTelefonoDe($this->patrullero, [
        'telefono' => $telefonoAjeno->id,
        'motivo' => 'telefono perdido en patrullaje',
    ]))->toThrow(HttpException::class);

    // El supervisor no rehabilita.
    expect(fn () => UserResource::rehabilitarTelefonoDe($this->patrullero, [
        'telefono' => $telefonoPropio->id,
        'motivo' => 'el telefono aparecio',
    ]))->toThrow(HttpException::class);

    $operador = User::factory()->create();
    $operador->assignRole(Roles::OPERADOR);
    $this->actingAs($operador);

    expect(fn () => UserResource::revocarTelefonoDe($this->patrullero, [
        'telefono' => $telefonoPropio->id,
        'motivo' => 'telefono perdido en patrullaje',
    ]))->toThrow(HttpException::class);

    expect($telefonoAjeno->refresh()->estaRevocado())->toBeFalse()
        ->and($telefonoPropio->refresh()->estaRevocado())->toBeFalse();
});

it('nadie revoca un teléfono de un administrador ni uno propio desde aquí', function () {
    $telefonoDelAdmin = DispositivoDeTerreno::factory()->create(['user_id' => $this->admin->id]);
    $telefonoDelSupervisor = DispositivoDeTerreno::factory()->create(['user_id' => $this->supervisor->id]);

    $this->actingAs($this->supervisor);

    expect(fn () => UserResource::revocarTelefonoDe($this->admin, [
        'telefono' => $telefonoDelAdmin->id,
        'motivo' => 'telefono perdido en patrullaje',
    ]))->toThrow(HttpException::class);

    expect(fn () => UserResource::revocarTelefonoDe($this->supervisor, [
        'telefono' => $telefonoDelSupervisor->id,
        'motivo' => 'telefono perdido en patrullaje',
    ]))->toThrow(HttpException::class);

    expect($telefonoDelAdmin->refresh()->estaRevocado())->toBeFalse()
        ->and($telefonoDelSupervisor->refresh()->estaRevocado())->toBeFalse();
});

it('el administrador rehabilita desde el panel y el teléfono vuelve a entrar', function () {
    ($this->ingresar)($this->patrullero, $this->instalacionA)->assertOk();

    $telefono = ($this->telefonoDe)($this->patrullero, $this->instalacionA);
    app(TelefonosDeTerreno::class)->revocar($telefono, $this->supervisor, 'telefono perdido en patrullaje');

    $this->actingAs($this->admin);

    livewire(ListUsers::class)
        ->assertTableActionVisible('rehabilitarTelefono', $this->patrullero)
        ->callTableAction('rehabilitarTelefono', $this->patrullero, [
            'telefono' => $telefono->id,
            'motivo' => 'el telefono aparecio en la base',
        ])
        ->assertHasNoTableActionErrors()
        ->assertNotified('Teléfono rehabilitado');

    expect($telefono->refresh()->estaRevocado())->toBeFalse();

    // Fuera del panel: la app vuelve a entrar desde ese teléfono.
    auth()->logout();

    ($this->ingresar)($this->patrullero, $this->instalacionA)->assertOk();
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" telefono-vinculado 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TelefonoVinculado/RevocarUnTelefonoDesdeElPanelTest.php'
```

Esperado: falla (`revocar()` no existe).

**Paso 3 — `app/Support/Terreno/TelefonosDeTerreno.php`:**

3.a. Agregar tres imports, en orden alfabético: `use Illuminate\Support\Facades\DB;` (después de `use Illuminate\Http\Request;`), `use Laravel\Sanctum\PersonalAccessToken;` (después del anterior) y dejar `use Symfony\Component\HttpFoundation\Response;` al final.

3.b. Agregar al final de la clase, después de `rechazar()`:

```php

    /**
     * Da de baja un teléfono: marca revocadas TODAS las filas de ese aparato
     * (una por cada cuenta que lo usó), borra sus tokens y lo deja trazado.
     * Devuelve cuántas sesiones cerró.
     *
     * La fila «sin identificar» no identifica un aparato: se revoca sólo la de
     * esa cuenta, y con ella las sesiones de terreno de esa cuenta que no
     * tienen teléfono ligado (las emitidas antes de que existiera el
     * registro). Si no, «revocado» dejaría viva una sesión vieja.
     *
     * Quién puede llamarlo lo decide quien llama (`UserResource`): acá no hay
     * usuario autenticado que mirar.
     */
    public function revocar(DispositivoDeTerreno $telefono, User $actor, string $motivo): int
    {
        return DB::transaction(function () use ($telefono, $actor, $motivo): int {
            $ids = $this->filasDelMismoAparato($telefono);

            DispositivoDeTerreno::query()
                ->whereIn('id', $ids)
                ->whereNull('revocado_en')
                ->update(['revocado_en' => now(), 'revocado_por' => $actor->id]);

            $cerradas = (int) PersonalAccessToken::query()->whereIn('dispositivo_de_terreno_id', $ids)->delete();

            if ($telefono->esSinIdentificar()) {
                // La habilidad `terreno` ESCRITA: un token de integración
                // (`['*']`) de la misma cuenta no se toca.
                $sinTelefono = PersonalAccessToken::query()
                    ->where('tokenable_type', User::class)
                    ->where('tokenable_id', $telefono->user_id)
                    ->whereNull('dispositivo_de_terreno_id')
                    ->get()
                    ->filter(static fn (PersonalAccessToken $token): bool => HabilidadDeToken::esDeTerreno($token));

                foreach ($sinTelefono as $token) {
                    $token->delete();
                    $cerradas++;
                }
            }

            activity('terreno')
                ->causedBy($actor)
                ->performedOn($telefono)
                ->withProperties([
                    'motivo' => $motivo,
                    'tokens_revocados' => $cerradas,
                    'cuentas_afectadas' => count($ids),
                ])
                ->log('Teléfono de terreno revocado desde el panel');

            return $cerradas;
        });
    }

    /** Vuelve a dejar entrar a un teléfono dado de baja. No devuelve ninguna sesión: hay que ingresar de nuevo. */
    public function rehabilitar(DispositivoDeTerreno $telefono, User $actor, string $motivo): void
    {
        DB::transaction(function () use ($telefono, $actor, $motivo): void {
            $ids = $this->filasDelMismoAparato($telefono);

            DispositivoDeTerreno::query()
                ->whereIn('id', $ids)
                ->update(['revocado_en' => null, 'revocado_por' => null]);

            activity('terreno')
                ->causedBy($actor)
                ->performedOn($telefono)
                ->withProperties([
                    'motivo' => $motivo,
                    'cuentas_afectadas' => count($ids),
                ])
                ->log('Teléfono de terreno rehabilitado desde el panel');
        });
    }

    /**
     * Los ids de todas las filas del mismo aparato. La fila «sin identificar»
     * no es un aparato: devuelve sólo la suya.
     *
     * @return list<int>
     */
    private function filasDelMismoAparato(DispositivoDeTerreno $telefono): array
    {
        if ($telefono->esSinIdentificar()) {
            return [$telefono->id];
        }

        /** @var list<int> $ids */
        $ids = DispositivoDeTerreno::query()
            ->where('identificador_hash', $telefono->identificador_hash)
            ->pluck('id')
            ->map(static fn (mixed $id): int => (int) $id)
            ->values()
            ->all();

        return $ids;
    }
```

`HabilidadDeToken` vive en el mismo namespace (`App\Support\Terreno`): no necesita import.

**Paso 4 — `app/Models/User.php`:** agregar `use Illuminate\Database\Eloquent\Relations\HasMany;` (después de `use Illuminate\Database\Eloquent\Factories\HasFactory;`) e, inmediatamente DESPUÉS del método `estaDesvinculado()`, agregar:

```php

    /**
     * Los teléfonos desde los que esta cuenta entró a la app de terreno.
     *
     * @return HasMany<DispositivoDeTerreno, $this>
     */
    public function telefonosDeTerreno(): HasMany
    {
        return $this->hasMany(DispositivoDeTerreno::class);
    }
```

`DispositivoDeTerreno` está en el mismo namespace `App\Models`: no necesita import.

**Paso 5 — `app/Filament/Resources/UserResource.php`:**

5.a. Agregar cuatro imports, en orden alfabético: `use App\Models\DispositivoDeTerreno;` (antes de `use App\Models\User;`), `use App\Support\Terreno\TelefonosDeTerreno;` (después de `use App\Support\Roles;`), `use Filament\Forms\Components\Radio;` (después de `use Filament\Forms\Components\CheckboxList;`) y `use Illuminate\Database\Eloquent\Collection;` (después de `use Illuminate\Database\Eloquent\Builder;`).

5.b. En `table()`, reemplazar `return $table` + salto de línea + `->columns([` por:

```php
        return $table
            // Cuántos teléfonos vigentes y revocados tiene cada cuenta, en la
            // MISMA consulta de la lista: sin esto, mostrar u ocultar las dos
            // acciones de teléfonos costaría dos consultas por fila.
            ->modifyQueryUsing(fn (Builder $query): Builder => $query->withCount([
                'telefonosDeTerreno as telefonos_vigentes_count' => fn (Builder $telefonos): Builder => $telefonos->whereNull('revocado_en'),
                'telefonosDeTerreno as telefonos_revocados_count' => fn (Builder $telefonos): Builder => $telefonos->whereNotNull('revocado_en'),
            ]))
            ->columns([
```

5.c. En `->recordActions([ ... ])`, después de la línea `self::accionRevocarTerreno(),` agregar:

```php
                self::accionRevocarTelefono(),
                self::accionRehabilitarTelefono(),
```

5.d. Inmediatamente ANTES del docblock de `accionDesvincular()` (el que empieza con `* «Desvincular funcionario»:`), insertar:

```php
    /**
     * «Revocar un teléfono»: cortar UN aparato sin cortar a la persona.
     *
     * El diálogo es la confirmación: muestra los teléfonos vigentes de la
     * cuenta con su último uso, pide el motivo y el botón dice qué va a pasar.
     * Los candados se repiten en `revocarTelefonoDe()`: ocultar el botón no es
     * la barrera.
     */
    private static function accionRevocarTelefono(): Action
    {
        return Action::make('revocarTelefono')
            ->label('Revocar un teléfono')
            ->icon('heroicon-o-device-phone-mobile')
            ->color('danger')
            ->modalHeading(fn (User $record): string => "Revocar un teléfono de {$record->name}")
            ->modalDescription('Cierra la sesión de la app en ese teléfono y no lo deja volver a ingresar hasta que un administrador lo rehabilite. Los demás teléfonos de la cuenta siguen funcionando. Si el teléfono se perdió y la contraseña pudo quedar expuesta, cambia también la contraseña.')
            ->modalSubmitActionLabel('Revocar este teléfono')
            ->schema(fn (User $record): array => [
                self::selectorDeTelefono($record, revocados: false),
                self::campoDelMotivoDelTelefono(),
            ])
            ->action(function (User $record, array $data): void {
                $resultado = self::revocarTelefonoDe($record, $data);

                Notification::make()
                    ->title('Teléfono revocado')
                    ->body(($resultado['tokens_revocados'] > 0
                        ? 'Se cerró su sesión de la app de terreno.'
                        : 'No tenía una sesión abierta en la app de terreno.').' Ese teléfono no puede volver a ingresar hasta que un administrador lo rehabilite.')
                    ->success()
                    ->send();
            })
            ->authorize(fn (User $record): bool => self::puedeRevocarTelefonoA($record))
            ->visible(fn (User $record): bool => self::puedeRevocarTelefonoA($record));
    }

    /** «Rehabilitar un teléfono»: sólo el administrador deshace una revocación. */
    private static function accionRehabilitarTelefono(): Action
    {
        return Action::make('rehabilitarTelefono')
            ->label('Rehabilitar un teléfono')
            ->icon('heroicon-o-arrow-uturn-left')
            ->color('gray')
            ->modalHeading(fn (User $record): string => "Rehabilitar un teléfono de {$record->name}")
            ->modalDescription('Deja que ese teléfono vuelva a ingresar a la app de terreno. No devuelve la sesión: la persona tiene que ingresar de nuevo.')
            ->modalSubmitActionLabel('Rehabilitar este teléfono')
            ->schema(fn (User $record): array => [
                self::selectorDeTelefono($record, revocados: true),
                self::campoDelMotivoDelTelefono(),
            ])
            ->action(function (User $record, array $data): void {
                self::rehabilitarTelefonoDe($record, $data);

                Notification::make()
                    ->title('Teléfono rehabilitado')
                    ->body('Ese teléfono puede volver a ingresar a la app de terreno.')
                    ->success()
                    ->send();
            })
            ->authorize(fn (User $record): bool => self::puedeRehabilitarTelefonoA($record))
            ->visible(fn (User $record): bool => self::puedeRehabilitarTelefonoA($record));
    }

    /**
     * La lista de teléfonos de la cuenta, para elegir uno. Cada opción dice el
     * modelo y, debajo, la versión, el primer uso y el último. Nunca la huella.
     */
    private static function selectorDeTelefono(User $record, bool $revocados): Radio
    {
        $telefonos = self::telefonosDe($record, $revocados);

        return Radio::make('telefono')
            ->label($revocados ? 'Teléfono dado de baja' : 'Teléfono')
            ->options($telefonos->mapWithKeys(
                static fn (DispositivoDeTerreno $telefono): array => [$telefono->id => $telefono->nombreParaElPanel()],
            )->all())
            ->descriptions($telefonos->mapWithKeys(
                static fn (DispositivoDeTerreno $telefono): array => [$telefono->id => self::detalleDelTelefono($telefono)],
            )->all())
            ->required()
            ->validationMessages(['required' => 'Elige un teléfono.']);
    }

    /** El motivo de revocar o rehabilitar un teléfono: las mismas reglas que «Revocar acceso de terreno». */
    private static function campoDelMotivoDelTelefono(): Textarea
    {
        return Textarea::make('motivo')
            ->label('Motivo')
            ->required()
            ->extraInputAttributes(ObligatorioSinBurbujaNativa::ATRIBUTOS, merge: true)
            ->maxLength(200)
            ->notRegex('/@/')
            ->validationMessages(['not_regex' => 'El motivo no puede llevar un correo: describe el hecho («teléfono perdido en patrullaje»), no a quién.'])
            ->rows(2)
            ->helperText('Obligatorio. Queda en el registro de actividad. Sin correos ni datos de personas.');
    }

    /** @return Collection<int, DispositivoDeTerreno> */
    private static function telefonosDe(User $record, bool $revocados): Collection
    {
        $consulta = DispositivoDeTerreno::query()->where('user_id', $record->id);

        $consulta = $revocados
            ? $consulta->whereNotNull('revocado_en')
            : $consulta->whereNull('revocado_en');

        return $consulta->orderByDesc('ultimo_uso_en')->get();
    }

    private static function detalleDelTelefono(DispositivoDeTerreno $telefono): string
    {
        $partes = [];

        if ($telefono->version_de_la_app !== null) {
            $partes[] = 'Versión '.$telefono->version_de_la_app;
        }

        $partes[] = 'Primer uso: '.($telefono->primer_uso_en?->format('d-m-Y H:i') ?? 'sin dato');
        $partes[] = 'Último uso: '.($telefono->ultimo_uso_en?->format('d-m-Y H:i') ?? 'sin dato');

        if ($telefono->revocado_en !== null) {
            $partes[] = 'Dado de baja: '.$telefono->revocado_en->format('d-m-Y H:i');
        }

        return implode(' · ', $partes);
    }

    /**
     * Cuántos teléfonos (vigentes o revocados) tiene la cuenta. Usa el conteo
     * que ya trajo la lista (`table()`); fuera de la lista, lo consulta.
     */
    private static function cuantosTelefonos(User $record, bool $revocados): int
    {
        $contado = $record->getAttribute($revocados ? 'telefonos_revocados_count' : 'telefonos_vigentes_count');

        if (is_numeric($contado)) {
            return (int) $contado;
        }

        return self::telefonosDe($record, $revocados)->count();
    }

    private static function puedeRevocarTelefonoA(User $record): bool
    {
        return (auth()->user()?->can(Permisos::REVOCAR_ACCESO_TERRENO) ?? false)
            && ! $record->is(auth()->user())
            && ! $record->hasRole(Roles::ADMINISTRADOR)
            && self::cuantosTelefonos($record, revocados: false) > 0;
    }

    private static function puedeRehabilitarTelefonoA(User $record): bool
    {
        return self::autenticadoEsAdministrador()
            && self::cuantosTelefonos($record, revocados: true) > 0;
    }

    /**
     * El teléfono con ese id, SÓLO si es de esa cuenta. Vector: un id de
     * teléfono ajeno escrito a mano en la petición (IDOR).
     */
    private static function telefonoDeLaCuenta(User $record, mixed $id): ?DispositivoDeTerreno
    {
        if (! is_numeric($id)) {
            return null;
        }

        return DispositivoDeTerreno::query()
            ->where('user_id', $record->id)
            ->whereKey((int) $id)
            ->first();
    }

    /**
     * Revoca un teléfono de `$record` y lo deja trazado.
     *
     * Vector que cubre: que quien no debe (operador, jefatura, una petición
     * armada a mano) corte la app de una patrulla, que se use para dejar sin
     * app a un administrador o a uno mismo, o que se revoque el teléfono de
     * otra cuenta cambiando el id.
     *
     * @param  array<string, mixed>  $data  `telefono` (id), `motivo`
     * @return array{tokens_revocados: int}
     */
    public static function revocarTelefonoDe(User $record, array $data): array
    {
        $quien = auth()->user();

        // `if` + `abort()` y no `abort_unless()`: así el analizador estático
        // sabe que de acá en adelante `$quien` es un `User`.
        if (! $quien instanceof User || ! $quien->can(Permisos::REVOCAR_ACCESO_TERRENO)) {
            abort(403);
        }

        abort_if($record->hasRole(Roles::ADMINISTRADOR), 403, 'El teléfono de un administrador no se revoca desde aquí.');
        abort_if($record->is($quien), 403, 'No puedes revocar tu propio teléfono desde aquí.');

        $motivo = is_string($data['motivo'] ?? null) ? trim($data['motivo']) : '';

        abort_unless(self::motivoValido($motivo), 422, 'El motivo es obligatorio, de hasta 200 caracteres y sin correos.');

        $telefono = self::telefonoDeLaCuenta($record, $data['telefono'] ?? null);

        if ($telefono === null || $telefono->estaRevocado()) {
            abort(404);
        }

        return ['tokens_revocados' => app(TelefonosDeTerreno::class)->revocar($telefono, $quien, $motivo)];
    }

    /**
     * Rehabilita un teléfono de `$record`. Sólo el administrador: devolverle la
     * entrada a un aparato dado de baja no es una decisión del turno.
     *
     * @param  array<string, mixed>  $data  `telefono` (id), `motivo`
     */
    public static function rehabilitarTelefonoDe(User $record, array $data): void
    {
        $quien = auth()->user();

        if (! $quien instanceof User || ! $quien->hasRole(Roles::ADMINISTRADOR)) {
            abort(403);
        }

        $motivo = is_string($data['motivo'] ?? null) ? trim($data['motivo']) : '';

        abort_unless(self::motivoValido($motivo), 422, 'El motivo es obligatorio, de hasta 200 caracteres y sin correos.');

        $telefono = self::telefonoDeLaCuenta($record, $data['telefono'] ?? null);

        if ($telefono === null || ! $telefono->estaRevocado()) {
            abort(404);
        }

        app(TelefonosDeTerreno::class)->rehabilitar($telefono, $quien, $motivo);
    }

```

`motivoValido()` y `autenticadoEsAdministrador()` ya existen en la clase (`UserResource.php:579-582` y `:254-259`): se usan, no se copian.

**Paso 6 — verde y vecinos:**

```bash
bash "$S/verificar.sh" telefono-vinculado 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TelefonoVinculado'
bash "$S/verificar.sh" telefono-vinculado 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RevocarDesdeElPanelTest.php tests/Feature/DesvincularDesdeElPanelTest.php tests/Feature/Panel/UsuariosSinJergaTest.php tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/DisenoConsistenteTest.php'
bash "$S/verificar.sh" telefono-vinculado 3 './vendor/bin/pint --test app/Support/Terreno/TelefonosDeTerreno.php app/Models/User.php app/Filament/Resources/UserResource.php tests/Feature/TelefonoVinculado'
bash "$S/verificar.sh" telefono-vinculado 3 './vendor/bin/phpstan analyse --memory-limit=2G'
```

**Paso 7 — commit:**

```bash
git add -- tests/Feature/TelefonoVinculado/RevocarUnTelefonoDesdeElPanelTest.php
git commit --only -m "feat(panel): revocar y rehabilitar un teléfono de terreno desde Usuarios

Corta la sesión de un aparato sin tocar los demás de la misma cuenta y no lo
deja volver a ingresar hasta que un administrador lo rehabilite. Queda trazado
con quién y por qué, sin el modelo ni la huella del teléfono." -- tests/Feature/TelefonoVinculado/RevocarUnTelefonoDesdeElPanelTest.php app/Support/Terreno/TelefonosDeTerreno.php app/Models/User.php app/Filament/Resources/UserResource.php
```

## Tarea 4: la app genera su identificador y lo manda al ingresar

**Archivos:**

- Nuevo: `resources/app-terreno/terreno-nativo-instalacion.test.ts`
- Nuevo: `resources/app-terreno/identidad-del-telefono.test.ts`
- Nuevo: `resources/app-terreno/api-identidad-del-telefono.test.ts`
- Nuevo: `resources/app-terreno/telefono-sin-identificadores-de-hardware.test.ts`
- Nuevo: `resources/app-terreno/identidad-del-telefono.ts`
- Nuevo: `android/app/src/main/java/cl/graneros/seguridad/terreno/IdentificadorDeInstalacion.java`
- Modificar: `android/app/src/main/java/cl/graneros/seguridad/terreno/ActualizadorPlugin.java` (un método)
- Modificar: `resources/app-terreno/terreno-nativo.js` y `resources/app-terreno/terreno-nativo.d.ts`
- Modificar: `resources/app-terreno/api.js` y `resources/app-terreno/api.d.ts`
- Modificar: `resources/app-terreno/ui/main.tsx`

**Contrato:**

- Java: `IdentificadorDeInstalacion#obtener(): String` (lee el guardado o genera uno con `UUID.randomUUID()` y lo guarda cifrado con el Keystore). Método de plugin `Actualizador.instalacion()` → `{ instalacion: string }`.
- `terreno-nativo.js`: `identificadorDeInstalacion(): Promise<string | null>` — fuera del APK `null`; si el Keystore falla o lo devuelto no es UUID v4, `null`.
- `identidad-del-telefono.ts`: `identidadDelTelefono(): Promise<{ instalacion: string | null, modelo: string | null }>`.
- `api.js`: `fijarIdentidadDelTelefono(proveedor | null): void`. `ingresar()` agrega `instalacion` y `modelo` al cuerpo SÓLO si el proveedor entrega un UUID v4; `verificarSegundoFactor()` repite los dos; `reenviarCodigoDeIngreso()` repite sólo `instalacion`. Sin proveedor, los tres cuerpos son idénticos a los de hoy.
- El identificador no se guarda en `Preferences`: vive en el Keystore (lo guarda el plugin) y, durante un ingreso, en memoria.

**Paso 1 — los tests, completos.**

1.a. Crear `resources/app-terreno/terreno-nativo-instalacion.test.ts`:

```ts
/**
 * El identificador de esta instalación de la app, del lado JS del puente.
 *
 * Lo genera y lo guarda el plugin Java (`IdentificadorDeInstalacion`, cifrado
 * con el Keystore); acá se fija el contrato: fuera del APK no hay
 * identificador, y lo que no sea un UUID v4 no se entrega a nadie.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

const nativo = vi.hoisted(() => ({
    instalacion: '0b9d6f0e-2c1a-4e57-9d3b-6a1f4c2e8b10' as unknown,
    falla: false,
    llamadas: 0,
}));

vi.mock('@capacitor/core', () => ({
    registerPlugin: (nombre: string) =>
        nombre === 'Actualizador'
            ? {
                  instalacion: async () => {
                      nativo.llamadas++;

                      if (nativo.falla) {
                          throw new Error('Keystore no disponible');
                      }

                      return { instalacion: nativo.instalacion };
                  },
                  addListener: async () => ({ remove: async () => {} }),
              }
            : {},
}));
vi.mock('@capacitor/local-notifications', () => ({ LocalNotifications: {} }));
vi.mock('@capacitor/network', () => ({
    Network: { addListener: async () => ({ remove: async () => {} }), getStatus: async () => ({ connected: true }) },
}));
vi.mock('@capacitor/haptics', () => ({ Haptics: {}, ImpactStyle: {}, NotificationType: {} }));
vi.mock('@capacitor/camera', () => ({ Camera: {}, CameraResultType: {}, CameraSource: {} }));
vi.mock('@capacitor/app', () => ({ App: { addListener: async () => ({ remove: async () => {} }) } }));

const { identificadorDeInstalacion } = await import('./terreno-nativo.js');

function comoNativo(esNativo: boolean): void {
    (window as unknown as Record<string, unknown>).Capacitor = { isNativePlatform: () => esNativo };
}

beforeEach(() => {
    nativo.instalacion = '0b9d6f0e-2c1a-4e57-9d3b-6a1f4c2e8b10';
    nativo.falla = false;
    nativo.llamadas = 0;
});

afterEach(() => {
    delete (window as unknown as Record<string, unknown>).Capacitor;
});

describe('identificadorDeInstalacion()', () => {
    it('fuera del APK no hay identificador y no se llama al plugin', async () => {
        comoNativo(false);

        expect(await identificadorDeInstalacion()).toBeNull();
        expect(nativo.llamadas).toBe(0);
    });

    it('dentro del APK devuelve el identificador que guarda el plugin', async () => {
        comoNativo(true);

        expect(await identificadorDeInstalacion()).toBe('0b9d6f0e-2c1a-4e57-9d3b-6a1f4c2e8b10');
        expect(nativo.llamadas).toBe(1);
    });

    it.each([
        ['un texto vacío', ''],
        ['un texto cualquiera', 'pixel-de-la-patrulla-3'],
        ['un UUID en mayúsculas', '0B9D6F0E-2C1A-4E57-9D3B-6A1F4C2E8B10'],
        ['un UUID versión 1', '0b9d6f0e-2c1a-1e57-9d3b-6a1f4c2e8b10'],
        ['un número', 12345],
        ['nada', null],
    ])('si el plugin devuelve %s, no se entrega', async (_caso, valor) => {
        comoNativo(true);
        nativo.instalacion = valor;

        expect(await identificadorDeInstalacion()).toBeNull();
    });

    it('si el Keystore falla, no hay identificador y nada revienta', async () => {
        comoNativo(true);
        nativo.falla = true;

        expect(await identificadorDeInstalacion()).toBeNull();
    });
});
```

1.b. Crear `resources/app-terreno/identidad-del-telefono.test.ts`:

```ts
/**
 * @vitest-environment node
 *
 * Lo que la app dice de sí misma al ingresar: el identificador de la
 * instalación y el modelo. Nada más: ni el nivel de API, ni un identificador
 * del hardware.
 */
import { beforeEach, describe, expect, it, vi } from 'vitest';

const nativo = vi.hoisted(() => ({
    identificadorDeInstalacion: vi.fn(),
    infoDelTelefono: vi.fn(),
}));

vi.mock('./terreno-nativo.js', () => nativo);

const { identidadDelTelefono } = await import('./identidad-del-telefono');

const INSTALACION = '0b9d6f0e-2c1a-4e57-9d3b-6a1f4c2e8b10';

beforeEach(() => {
    nativo.identificadorDeInstalacion.mockReset();
    nativo.infoDelTelefono.mockReset();
});

describe('identidadDelTelefono()', () => {
    it('junta el identificador y el modelo, y nada más', async () => {
        nativo.identificadorDeInstalacion.mockResolvedValue(INSTALACION);
        nativo.infoDelTelefono.mockResolvedValue({ sdk: 34, modelo: 'Google Pixel 7', puedeInstalar: true });

        const identidad = await identidadDelTelefono();

        expect(identidad).toEqual({ instalacion: INSTALACION, modelo: 'Google Pixel 7' });
        expect(Object.keys(identidad).sort()).toEqual(['instalacion', 'modelo']);
    });

    it('recorta el modelo a sesenta caracteres y le quita los espacios de los extremos', async () => {
        nativo.identificadorDeInstalacion.mockResolvedValue(INSTALACION);
        nativo.infoDelTelefono.mockResolvedValue({ sdk: 34, modelo: `  ${'a'.repeat(80)}  `, puedeInstalar: true });

        expect((await identidadDelTelefono()).modelo).toBe('a'.repeat(60));
    });

    it('fuera del APK no hay ni identificador ni modelo', async () => {
        nativo.identificadorDeInstalacion.mockResolvedValue(null);
        nativo.infoDelTelefono.mockResolvedValue(null);

        expect(await identidadDelTelefono()).toEqual({ instalacion: null, modelo: null });
    });

    it('un modelo vacío cuenta como sin modelo', async () => {
        nativo.identificadorDeInstalacion.mockResolvedValue(INSTALACION);
        nativo.infoDelTelefono.mockResolvedValue({ sdk: 34, modelo: '   ', puedeInstalar: true });

        expect(await identidadDelTelefono()).toEqual({ instalacion: INSTALACION, modelo: null });
    });
});
```

1.c. Crear `resources/app-terreno/api-identidad-del-telefono.test.ts`:

```ts
/**
 * @vitest-environment node
 *
 * El identificador de la instalación en las tres peticiones del ingreso.
 *
 * `api.js` no conoce el puente nativo: recibe un proveedor. Sin proveedor (los
 * tests de siempre, el bundle fuera del APK) el cuerpo es el de siempre. Con
 * proveedor, manda el identificador y el modelo, y los repite en el segundo
 * paso. El identificador no se escribe en las preferencias.
 */
import { beforeEach, describe, expect, it } from 'vitest';

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }

    /** Todo lo guardado, claves y valores, para buscar lo que no debería estar. */
    volcado(): string {
        return [...this.#datos.entries()].map(([clave, valor]) => `${clave}=${valor}`).join('\n');
    }
}

const almacen = new AlmacenDePrueba();

(globalThis as Record<string, unknown>).window = {
    localStorage: almacen,
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { fijarIdentidadDelTelefono, guardarServidor, ingresar, olvidarToken, reenviarCodigoDeIngreso, verificarSegundoFactor } =
    await import('./api.js');

const DESAFIO = 'd'.repeat(64);
const INSTALACION = '0b9d6f0e-2c1a-4e57-9d3b-6a1f4c2e8b10';
const PENDIENTE = { desafio: DESAFIO, metodos: ['totp'], metodo_sugerido: 'totp' };

type Llamada = { url: string; cuerpo: Record<string, unknown> };

function servidor(status: number, json: unknown = {}): Llamada[] {
    const llamadas: Llamada[] = [];

    (globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
        llamadas.push({
            url: String(url),
            cuerpo: JSON.parse(String(opciones.body ?? '{}')) as Record<string, unknown>,
        });

        return {
            ok: status >= 200 && status < 300,
            status,
            json: async () => json,
        };
    };

    return llamadas;
}

beforeEach(async () => {
    fijarIdentidadDelTelefono(null);
    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await olvidarToken();
});

describe('el identificador de la instalación al ingresar', () => {
    it('sin proveedor, el cuerpo del ingreso es el de siempre', async () => {
        const llamadas = servidor(200, { token: 'nuevo', nombre: 'Patrullero A' });

        await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        expect(llamadas[0].cuerpo).toEqual({
            email: 'patrullero@municipalidadgraneros.cl',
            password: 'clave',
            dispositivo: 'app-terreno',
            acepta_segundo_factor: true,
        });
    });

    it('con proveedor, manda el identificador y el modelo', async () => {
        fijarIdentidadDelTelefono(async () => ({ instalacion: INSTALACION, modelo: 'Google Pixel 7' }));
        const llamadas = servidor(200, { token: 'nuevo', nombre: 'Patrullero A' });

        await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        expect(llamadas[0].cuerpo).toEqual({
            email: 'patrullero@municipalidadgraneros.cl',
            password: 'clave',
            dispositivo: 'app-terreno',
            acepta_segundo_factor: true,
            instalacion: INSTALACION,
            modelo: 'Google Pixel 7',
        });
    });

    it('sin modelo, manda solo el identificador', async () => {
        fijarIdentidadDelTelefono(async () => ({ instalacion: INSTALACION, modelo: null }));
        const llamadas = servidor(200, { token: 'nuevo' });

        await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        expect(llamadas[0].cuerpo.instalacion).toBe(INSTALACION);
        expect('modelo' in llamadas[0].cuerpo).toBe(false);
    });

    it.each([
        ['un texto cualquiera', 'pixel-de-la-patrulla-3'],
        ['un UUID en mayúsculas', '0B9D6F0E-2C1A-4E57-9D3B-6A1F4C2E8B10'],
        ['un UUID versión 1', '0b9d6f0e-2c1a-1e57-9d3b-6a1f4c2e8b10'],
    ])('si el proveedor entrega %s, no se manda ni el identificador ni el modelo', async (_caso, instalacion) => {
        fijarIdentidadDelTelefono(async () => ({ instalacion, modelo: 'Google Pixel 7' }));
        const llamadas = servidor(200, { token: 'nuevo' });

        await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        expect('instalacion' in llamadas[0].cuerpo).toBe(false);
        expect('modelo' in llamadas[0].cuerpo).toBe(false);
    });

    it('si el proveedor falla, se ingresa igual y sin identificador', async () => {
        fijarIdentidadDelTelefono(async () => {
            throw new Error('Keystore no disponible');
        });
        const llamadas = servidor(200, { token: 'nuevo' });

        await expect(ingresar('patrullero@municipalidadgraneros.cl', 'clave')).resolves.toBeDefined();

        expect('instalacion' in llamadas[0].cuerpo).toBe(false);
    });

    it('el segundo paso repite el identificador y el modelo del primero', async () => {
        fijarIdentidadDelTelefono(async () => ({ instalacion: INSTALACION, modelo: 'Google Pixel 7' }));

        servidor(202, PENDIENTE);
        await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        const llamadas = servidor(200, { token: 'nuevo' });
        await verificarSegundoFactor(DESAFIO, 'totp', '123456');

        expect(llamadas[0].cuerpo).toEqual({
            desafio: DESAFIO,
            dispositivo: 'app-terreno',
            metodo: 'totp',
            codigo: '123456',
            instalacion: INSTALACION,
            modelo: 'Google Pixel 7',
        });
    });

    it('pedir otro código repite solo el identificador', async () => {
        fijarIdentidadDelTelefono(async () => ({ instalacion: INSTALACION, modelo: 'Google Pixel 7' }));

        servidor(202, PENDIENTE);
        await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        const llamadas = servidor(200, { correo: 'enviado' });
        await reenviarCodigoDeIngreso(DESAFIO);

        expect(llamadas[0].cuerpo).toEqual({
            desafio: DESAFIO,
            dispositivo: 'app-terreno',
            solo_si_falta: false,
            instalacion: INSTALACION,
        });
    });

    it('un ingreso posterior sin identidad no arrastra la del ingreso anterior', async () => {
        fijarIdentidadDelTelefono(async () => ({ instalacion: INSTALACION, modelo: 'Google Pixel 7' }));
        servidor(202, PENDIENTE);
        await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        fijarIdentidadDelTelefono(async () => ({ instalacion: null, modelo: null }));
        servidor(202, PENDIENTE);
        await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        const llamadas = servidor(200, { token: 'nuevo' });
        await verificarSegundoFactor(DESAFIO, 'totp', '123456');

        expect(llamadas[0].cuerpo).toEqual({ desafio: DESAFIO, dispositivo: 'app-terreno', metodo: 'totp', codigo: '123456' });
    });

    it('el identificador no se escribe en las preferencias del teléfono', async () => {
        fijarIdentidadDelTelefono(async () => ({ instalacion: INSTALACION, modelo: 'Google Pixel 7' }));
        servidor(200, { token: 'nuevo', reverb: { key: 'k', host: 'h', port: 443, scheme: 'https' } });

        await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        expect(almacen.volcado()).not.toContain(INSTALACION);
        expect(almacen.volcado()).not.toContain('Pixel');
    });
});
```

1.d. Crear `resources/app-terreno/telefono-sin-identificadores-de-hardware.test.ts`:

```ts
/**
 * @vitest-environment node
 *
 * Candado de minimización (Ley 21.719): lo que identifica a un teléfono ante
 * el servidor es un número al azar que genera la propia app. Nunca el IMEI, el
 * ANDROID_ID, el número de serie ni la MAC.
 *
 * El plugin Java no se compila ni se ejecuta acá (solo en el teléfono o en el
 * emulador): se lee como texto, que es lo que alcanza para que nadie cuele un
 * identificador del hardware sin que esta prueba lo vea.
 */
import { readFileSync } from 'node:fs';
import { fileURLToPath } from 'node:url';
import { describe, expect, it } from 'vitest';

const RAIZ = fileURLToPath(new URL('../../', import.meta.url));

function leer(ruta: string): string {
    return readFileSync(`${RAIZ}${ruta}`, 'utf8');
}

const JAVA = 'android/app/src/main/java/cl/graneros/seguridad/terreno/';
const DE_HARDWARE = /ANDROID_ID|getImei|getDeviceId|getMeid|getSerial|Build\.SERIAL|getMacAddress|getSubscriberId|getSimSerialNumber/;

describe('el identificador del teléfono', () => {
    it('lo genera la app al azar y lo cifra con el Keystore', () => {
        const clase = leer(`${JAVA}IdentificadorDeInstalacion.java`);

        expect(clase).toContain('UUID.randomUUID()');
        expect(clase).toContain('AndroidKeyStore');
        expect(clase).toContain('AES/GCM/NoPadding');
    });

    it('el plugin lo expone con un solo método, que no recibe nada del cliente', () => {
        const plugin = leer(`${JAVA}ActualizadorPlugin.java`);

        expect(plugin).toContain('public void instalacion(PluginCall');
        expect(plugin).toContain('new IdentificadorDeInstalacion(getContext()).obtener()');
    });

    it.each([
        `${JAVA}IdentificadorDeInstalacion.java`,
        `${JAVA}ActualizadorPlugin.java`,
        'resources/app-terreno/terreno-nativo.js',
        'resources/app-terreno/identidad-del-telefono.ts',
        'resources/app-terreno/api.js',
    ])('%s no lee ningún identificador del hardware', (ruta) => {
        expect(leer(ruta)).not.toMatch(DE_HARDWARE);
    });

    it('el punto de entrada conecta la identidad del teléfono con el ingreso', () => {
        const entrada = leer('resources/app-terreno/ui/main.tsx');

        expect(entrada).toContain('fijarIdentidadDelTelefono(identidadDelTelefono)');
    });
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" telefono-vinculado 4 --rojo 'npx vitest run resources/app-terreno/terreno-nativo-instalacion.test.ts resources/app-terreno/identidad-del-telefono.test.ts resources/app-terreno/api-identidad-del-telefono.test.ts resources/app-terreno/telefono-sin-identificadores-de-hardware.test.ts'
```

Esperado: falla (no existen las funciones ni los archivos).

**Paso 3 — `android/app/src/main/java/cl/graneros/seguridad/terreno/IdentificadorDeInstalacion.java` (crear):**

```java
package cl.graneros.seguridad.terreno;

import android.content.Context;
import android.content.SharedPreferences;
import android.security.keystore.KeyGenParameterSpec;
import android.security.keystore.KeyProperties;
import android.util.Base64;

import java.nio.ByteBuffer;
import java.nio.charset.StandardCharsets;
import java.security.GeneralSecurityException;
import java.security.KeyStore;
import java.util.UUID;

import javax.crypto.Cipher;
import javax.crypto.KeyGenerator;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;

/**
 * El identificador de ESTA instalación de la app de terreno.
 *
 * Es un UUID al azar que se genera una sola vez, acá, en el teléfono. No sale
 * del hardware: no es el IMEI, ni el número de serie, ni ningún otro dato del
 * equipo (Ley 21.719: minimización). Desinstalar la app lo borra; reinstalar
 * genera otro.
 *
 * Se guarda como el token del catálogo (`TokenDelCatalogo`): AES-256-GCM con
 * una clave NO exportable del Android Keystore; en el SharedPreferences queda
 * solo `base64(iv || cifrado)`. La clave no sale del equipo, así que una copia
 * del archivo no sirve para presentarse como este teléfono desde otro.
 *
 * Si algo no descifra (clave perdida, archivo alterado), se genera uno nuevo:
 * para el servidor es un teléfono nuevo, nunca un identificador a medias.
 */
final class IdentificadorDeInstalacion {

    static final String PREFERENCIAS = "instalacion";

    static final String CLAVE = "identificador";

    static final String ALIAS = "terreno.instalacion";

    private static final String KEYSTORE = "AndroidKeyStore";

    private static final String TRANSFORMACION = "AES/GCM/NoPadding";

    private static final String FORMA = "[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}";

    private static final int LARGO_IV = 12;

    private static final int BITS_DE_ETIQUETA = 128;

    /** Un solo cerrojo para toda la app: dos llamadas a la vez no generan dos identificadores. */
    private static final Object CERROJO = new Object();

    private final SharedPreferences preferencias;

    IdentificadorDeInstalacion(Context contexto) {
        preferencias = contexto.getSharedPreferences(PREFERENCIAS, Context.MODE_PRIVATE);
    }

    /** El identificador guardado o, si no hay uno legible, uno nuevo ya guardado. */
    String obtener() throws GeneralSecurityException {
        synchronized (CERROJO) {
            String guardado = leer();

            if (guardado != null) {
                return guardado;
            }

            String nuevo = UUID.randomUUID().toString();
            guardar(nuevo);

            return nuevo;
        }
    }

    private void guardar(String identificador) throws GeneralSecurityException {
        Cipher cifrador = Cipher.getInstance(TRANSFORMACION);
        cifrador.init(Cipher.ENCRYPT_MODE, clave());
        byte[] iv = cifrador.getIV();
        byte[] cifrado = cifrador.doFinal(identificador.getBytes(StandardCharsets.US_ASCII));
        byte[] todo = ByteBuffer.allocate(iv.length + cifrado.length).put(iv).put(cifrado).array();

        if (! preferencias.edit().putString(CLAVE, Base64.encodeToString(todo, Base64.NO_WRAP)).commit()) {
            throw new GeneralSecurityException("No se pudo guardar el identificador de la instalación.");
        }
    }

    private String leer() {
        String guardado = preferencias.getString(CLAVE, null);

        if (guardado == null) {
            return null;
        }

        try {
            byte[] todo = Base64.decode(guardado, Base64.NO_WRAP);

            if (todo.length <= LARGO_IV) {
                throw new GeneralSecurityException("Cifrado truncado.");
            }

            KeyStore keystore = KeyStore.getInstance(KEYSTORE);
            keystore.load(null);

            if (! keystore.containsAlias(ALIAS)) {
                throw new GeneralSecurityException("Sin clave.");
            }

            SecretKey secreta = ((KeyStore.SecretKeyEntry) keystore.getEntry(ALIAS, null)).getSecretKey();
            Cipher descifrador = Cipher.getInstance(TRANSFORMACION);
            descifrador.init(Cipher.DECRYPT_MODE, secreta, new GCMParameterSpec(BITS_DE_ETIQUETA, todo, 0, LARGO_IV));
            String identificador = new String(descifrador.doFinal(todo, LARGO_IV, todo.length - LARGO_IV), StandardCharsets.US_ASCII);

            if (! identificador.matches(FORMA)) {
                throw new GeneralSecurityException("Contenido inesperado.");
            }

            return identificador;
        } catch (Exception ilegible) {
            preferencias.edit().remove(CLAVE).commit();

            return null;
        }
    }

    private SecretKey clave() throws GeneralSecurityException {
        KeyStore keystore = KeyStore.getInstance(KEYSTORE);

        try {
            keystore.load(null);
        } catch (java.io.IOException error) {
            throw new GeneralSecurityException(error);
        }

        if (keystore.containsAlias(ALIAS)) {
            KeyStore.Entry entrada = keystore.getEntry(ALIAS, null);

            if (entrada instanceof KeyStore.SecretKeyEntry) {
                return ((KeyStore.SecretKeyEntry) entrada).getSecretKey();
            }
        }

        KeyGenerator generador = KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, KEYSTORE);
        generador.init(new KeyGenParameterSpec.Builder(ALIAS, KeyProperties.PURPOSE_ENCRYPT | KeyProperties.PURPOSE_DECRYPT)
            .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
            .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
            .setKeySize(256)
            // Se lee al ingresar, sin pedirle huella a nadie.
            .setUserAuthenticationRequired(false)
            .setRandomizedEncryptionRequired(true)
            .build());

        return generador.generateKey();
    }
}
```

No se toca `TokenDelCatalogo.java` (tiene su prueba instrumentada). El Java nuevo NO se compila en este plan (ver «Verificación final»): se copia tal cual.

**Paso 4 — `ActualizadorPlugin.java`:** inmediatamente DESPUÉS del método `olvidarToken(PluginCall llamada)` (su `}` de cierre) y antes de `descargarEInstalar`, insertar:

```java

    /** El identificador de esta instalación, cifrado con el Keystore (`IdentificadorDeInstalacion`). */
    @PluginMethod
    public void instalacion(PluginCall llamada) {
        try {
            JSObject respuesta = new JSObject();
            respuesta.put("instalacion", new IdentificadorDeInstalacion(getContext()).obtener());
            llamada.resolve(respuesta);
        } catch (Exception error) {
            llamada.reject("No se pudo leer el identificador de la instalación.");
        }
    }
```

**Paso 5 — `resources/app-terreno/terreno-nativo.js`:** agregar AL FINAL del archivo:

```js

/*
 * El identificador de esta INSTALACIÓN de la app. Lo genera el plugin una sola
 * vez, al azar, y lo guarda cifrado con una clave del Android Keystore
 * (`IdentificadorDeInstalacion.java`), igual que el token del catálogo. No es
 * un dato del hardware: desinstalar la app lo borra.
 *
 * Fuera del APK (arnés del bundle, espejo) NO hay identificador: uno en memoria
 * sería un teléfono distinto en cada recarga de la página.
 */
const FORMA_DE_INSTALACION = /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/;

/** El identificador de la instalación, o null. Si el Keystore no responde, null: se ingresa sin identificar. */
export async function identificadorDeInstalacion() {
    if (! esNativo()) {
        return null;
    }

    try {
        const { instalacion } = await Actualizador.instalacion();

        return typeof instalacion === 'string' && FORMA_DE_INSTALACION.test(instalacion) ? instalacion : null;
    } catch {
        return null;
    }
}
```

**Paso 6 — `resources/app-terreno/terreno-nativo.d.ts`:** agregar AL FINAL del archivo:

```ts

/** Identificador de esta instalación (UUID v4 en el Android Keystore); fuera del APK, null. */
export declare function identificadorDeInstalacion(): Promise<string | null>;
```

**Paso 7 — `resources/app-terreno/identidad-del-telefono.ts` (crear):**

```ts
/*
 * Lo que esta app dice de sí misma al ingresar.
 *
 * Dos datos y nada más: el identificador de la instalación (un número al azar
 * que la propia app generó) y el modelo del teléfono. Ningún identificador del
 * hardware, ni el nivel de API, ni nada de la persona.
 *
 * Vive aparte de `api.js` a propósito: `api.js` no conoce el puente nativo, y
 * recibe esta función desde el punto de entrada (`ui/main.tsx`).
 */
import type { IdentidadDelTelefono } from './api.js';
import { identificadorDeInstalacion, infoDelTelefono } from './terreno-nativo.js';

const LARGO_DEL_MODELO = 60;

export async function identidadDelTelefono(): Promise<IdentidadDelTelefono> {
    const [instalacion, info] = await Promise.all([identificadorDeInstalacion(), infoDelTelefono()]);

    const modelo = typeof info?.modelo === 'string' ? info.modelo.trim().slice(0, LARGO_DEL_MODELO) : '';

    return { instalacion, modelo: modelo === '' ? null : modelo };
}
```

**Paso 8 — `resources/app-terreno/api.js`:**

8.a. Inmediatamente DESPUÉS de la línea `const ESTADOS_DEL_CORREO = ['enviado', 'vigente', 'tope', 'fallo', 'rescate'];` insertar:

```js

/*
 * LA IDENTIDAD DEL TELÉFONO.
 *
 * El servidor registra desde qué instalación de la app entra cada cuenta, para
 * poder dar de baja UN teléfono sin cerrar los demás. La identidad (un
 * identificador al azar y el modelo) la entrega un proveedor que conecta el
 * punto de entrada de la app: este archivo no conoce el puente nativo.
 *
 * Sin proveedor -las pruebas, el bundle fuera del APK- no se manda nada y el
 * servidor lo registra como «sin identificar».
 *
 * El identificador NO se guarda en Preferences: lo guarda el plugin, cifrado.
 * Acá vive en memoria solo mientras dura un ingreso, para repetirlo en el
 * segundo paso.
 */
const FORMA_DE_INSTALACION = /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/;

const SIN_IDENTIDAD = Object.freeze({ instalacion: null, modelo: null });

let proveedorDeIdentidad = null;

let identidadDelIngreso = SIN_IDENTIDAD;

/** Conecta (o desconecta, con null) quien entrega la identidad del teléfono. */
export function fijarIdentidadDelTelefono(proveedor) {
    proveedorDeIdentidad = typeof proveedor === 'function' ? proveedor : null;
    identidadDelIngreso = SIN_IDENTIDAD;
}

/**
 * La identidad con la que se abre ESTE ingreso. Queda recordada para el
 * segundo paso. Si el proveedor falla o entrega algo que no es un UUID v4, se
 * ingresa sin identificar: no poder leer el identificador no puede dejar a la
 * patrulla sin app.
 */
async function identidadParaIngresar() {
    let identidad = null;

    if (proveedorDeIdentidad !== null) {
        try {
            identidad = await proveedorDeIdentidad();
        } catch {
            identidad = null;
        }
    }

    const instalacion = typeof identidad?.instalacion === 'string' && FORMA_DE_INSTALACION.test(identidad.instalacion)
        ? identidad.instalacion
        : null;
    const modelo = typeof identidad?.modelo === 'string' && identidad.modelo.trim() !== ''
        ? identidad.modelo.trim().slice(0, 60)
        : null;

    // Sin identificador no se manda el modelo: no hay a qué teléfono atribuirlo.
    identidadDelIngreso = instalacion === null ? SIN_IDENTIDAD : { instalacion, modelo };

    return identidadDelIngreso;
}

/** Los campos de identidad para el cuerpo de una petición del ingreso. */
function camposDeIdentidad(identidad, conModelo = true) {
    if (identidad.instalacion === null) {
        return {};
    }

    return conModelo && identidad.modelo !== null
        ? { instalacion: identidad.instalacion, modelo: identidad.modelo }
        : { instalacion: identidad.instalacion };
}
```

8.b. En `ingresar()`, reemplazar:

```js
    const base = await servidor();

    const respuesta = await fetch(`${base}/api/terreno/token`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json', Accept: 'application/json', ...cabecerasDeVersion() },
        body: JSON.stringify({ email, password, dispositivo: DISPOSITIVO, acepta_segundo_factor: true }),
    });
```

por:

```js
    const base = await servidor();
    const identidad = await identidadParaIngresar();

    const respuesta = await fetch(`${base}/api/terreno/token`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json', Accept: 'application/json', ...cabecerasDeVersion() },
        body: JSON.stringify({
            email,
            password,
            dispositivo: DISPOSITIVO,
            acepta_segundo_factor: true,
            ...camposDeIdentidad(identidad),
        }),
    });
```

8.c. En `verificarSegundoFactor()`, reemplazar la línea:

```js
    const cuerpo = await pedirSinToken('token/verificar', { desafio, dispositivo: DISPOSITIVO, metodo, codigo });
```

por:

```js
    const cuerpo = await pedirSinToken('token/verificar', {
        desafio,
        dispositivo: DISPOSITIVO,
        metodo,
        codigo,
        ...camposDeIdentidad(identidadDelIngreso),
    });
```

8.d. En `reenviarCodigoDeIngreso()`, reemplazar la línea:

```js
    const cuerpo = await pedirSinToken('token/reenviar', { desafio, dispositivo: DISPOSITIVO, solo_si_falta: soloSiFalta });
```

por:

```js
    const cuerpo = await pedirSinToken('token/reenviar', {
        desafio,
        dispositivo: DISPOSITIVO,
        solo_si_falta: soloSiFalta,
        ...camposDeIdentidad(identidadDelIngreso, false),
    });
```

El resto de `api.js` no se toca. En particular, `api.js` NO importa `terreno-nativo.js`.

**Paso 9 — `resources/app-terreno/api.d.ts`:** inmediatamente ANTES de la línea `export declare function ingresar(email: string, password: string): Promise<RespuestaDeIngreso | IngresoPendiente>;` insertar:

```ts
/** Lo que identifica a esta instalación ante el servidor. Nada del hardware. */
export interface IdentidadDelTelefono {
    instalacion: string | null;
    modelo: string | null;
}

/** Conecta (o desconecta, con null) quien entrega la identidad del teléfono al ingresar. */
export declare function fijarIdentidadDelTelefono(proveedor: (() => Promise<IdentidadDelTelefono>) | null): void;

```

**Paso 10 — `resources/app-terreno/ui/main.tsx`:** después de la línea `import { arrancarPuenteNativo } from '../arranque-nativo';` agregar:

```ts
import { fijarIdentidadDelTelefono } from '../api';
import { identidadDelTelefono } from '../identidad-del-telefono';
```

e, inmediatamente ANTES del comentario `// `arranque-nativo.ts` NO se auto-arranca al importarse: ...`, insertar:

```ts
// El ingreso manda al servidor el identificador de esta instalación y el
// modelo del teléfono. Se conecta acá, una vez, y no dentro de `api.js`: ese
// archivo no conoce el puente nativo.
fijarIdentidadDelTelefono(identidadDelTelefono);

```

Si `npx tsc --noEmit` reclama el orden de los imports o la extensión, usar la misma forma de import que ya usa ese archivo para `'../arranque-nativo'` (sin extensión).

**Paso 11 — verde y vecinos:**

```bash
bash "$S/verificar.sh" telefono-vinculado 4 'npx vitest run resources/app-terreno/terreno-nativo-instalacion.test.ts resources/app-terreno/identidad-del-telefono.test.ts resources/app-terreno/api-identidad-del-telefono.test.ts resources/app-terreno/telefono-sin-identificadores-de-hardware.test.ts'
bash "$S/verificar.sh" telefono-vinculado 4 'npx vitest run resources/app-terreno/api-segundo-factor.test.ts resources/app-terreno/turno-segundo-factor.test.ts resources/app-terreno/terreno-nativo-actualizador.test.ts resources/app-terreno/sin-voseo.test.ts resources/app-terreno/andamiaje.test.ts resources/app-terreno/espejo resources/app-terreno/ui/Terreno.test.tsx resources/app-terreno/ui/IngresoEnDosPasos.test.tsx'
bash "$S/verificar.sh" telefono-vinculado 4 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" telefono-vinculado 4 'npx tsc --noEmit'
```

**Paso 12 — commit:**

```bash
git add -- resources/app-terreno/terreno-nativo-instalacion.test.ts resources/app-terreno/identidad-del-telefono.test.ts resources/app-terreno/api-identidad-del-telefono.test.ts resources/app-terreno/telefono-sin-identificadores-de-hardware.test.ts resources/app-terreno/identidad-del-telefono.ts android/app/src/main/java/cl/graneros/seguridad/terreno/IdentificadorDeInstalacion.java
git commit --only -m "feat(app-terreno): la app se identifica como teléfono al ingresar

Genera una vez un identificador al azar, lo guarda cifrado con el Keystore y lo
manda con el modelo en el ingreso y en el segundo paso. No usa ningún
identificador del hardware." -- resources/app-terreno/terreno-nativo-instalacion.test.ts resources/app-terreno/identidad-del-telefono.test.ts resources/app-terreno/api-identidad-del-telefono.test.ts resources/app-terreno/telefono-sin-identificadores-de-hardware.test.ts resources/app-terreno/identidad-del-telefono.ts android/app/src/main/java/cl/graneros/seguridad/terreno/IdentificadorDeInstalacion.java android/app/src/main/java/cl/graneros/seguridad/terreno/ActualizadorPlugin.java resources/app-terreno/terreno-nativo.js resources/app-terreno/terreno-nativo.d.ts resources/app-terreno/api.js resources/app-terreno/api.d.ts resources/app-terreno/ui/main.tsx
```

## Tarea 5: runbook, SQL de la migración, registro de cambios y contador del README

**Archivos:**

- Nuevo: `docs/migraciones/2026-11-18-dispositivos-de-terreno.sql.txt`
- Modificar: `docs/DESPLIEGUE.md` (una sección nueva)
- Modificar: `CHANGELOG.md` (una viñeta)
- Modificar: `README.md` (el número de pruebas)

**Paso 1 — `docs/migraciones/2026-11-18-dispositivos-de-terreno.sql.txt` (crear):**

```text
-- Migración: 2026_11_18_150000_crear_dispositivos_de_terreno
-- Propósito: tabla `dispositivos_de_terreno` (un registro por cuenta e instalación de la app de
-- terreno; del identificador del teléfono se guarda SÓLO su SHA-256) y columna
-- `personal_access_tokens.dispositivo_de_terreno_id`, que liga cada token de terreno al teléfono
-- que lo obtuvo. Es lo que permite revocar UN teléfono desde Usuarios.
--
-- CREATE de una tabla nueva y ADD COLUMN nullable con llave foránea sobre `personal_access_tokens`
-- (tabla chica: decenas de filas). Sin relleno: los tokens ya emitidos quedan con la columna en
-- NULL hasta que cada teléfono vuelva a ingresar.
-- Conteos de control tras aplicar:
--   SELECT COUNT(*) FROM dispositivos_de_terreno;                                        -- 0
--   SELECT COUNT(*) FROM personal_access_tokens WHERE dispositivo_de_terreno_id IS NOT NULL; -- 0
--
-- ORDEN: aplicar ANTES de desplegar el código. Con el código nuevo y SIN la columna, el ingreso
-- de la app de terreno falla con un error de SQL. Con la columna y el código anterior no pasa
-- nada.
--
-- Rollback (pierde el registro de teléfonos y las revocaciones; las sesiones siguen vivas):
--   alter table `personal_access_tokens` drop foreign key `personal_access_tokens_dispositivo_de_terreno_id_foreign`;
--   alter table `personal_access_tokens` drop column `dispositivo_de_terreno_id`;
--   drop table if exists `dispositivos_de_terreno`;
-- Escrito siguiendo la gramática de MariaDB de Laravel 13, SIN ejecutarlo contra una base. Antes
-- de aplicar, contrastar con `php artisan migrate --pretend` en una base desechable; no se aplica
-- solo.

create table `dispositivos_de_terreno` (`id` bigint unsigned not null auto_increment primary key, `user_id` bigint unsigned not null, `identificador_hash` varchar(64) not null, `etiqueta` varchar(60) null, `version_de_la_app` int unsigned null, `primer_uso_en` timestamp null, `ultimo_uso_en` timestamp null, `revocado_en` timestamp null, `revocado_por` bigint unsigned null, `created_at` timestamp null, `updated_at` timestamp null) default character set utf8mb4 collate 'utf8mb4_unicode_ci';
alter table `dispositivos_de_terreno` add constraint `dispositivos_de_terreno_user_id_foreign` foreign key (`user_id`) references `users` (`id`) on delete cascade;
alter table `dispositivos_de_terreno` add constraint `dispositivos_de_terreno_revocado_por_foreign` foreign key (`revocado_por`) references `users` (`id`) on delete set null;
alter table `dispositivos_de_terreno` add unique `dispositivos_de_terreno_user_id_identificador_hash_unique`(`user_id`, `identificador_hash`);
alter table `dispositivos_de_terreno` add index `dispositivos_de_terreno_identificador_hash_index`(`identificador_hash`);
alter table `personal_access_tokens` add `dispositivo_de_terreno_id` bigint unsigned null after `tokenable_id`;
alter table `personal_access_tokens` add constraint `personal_access_tokens_dispositivo_de_terreno_id_foreign` foreign key (`dispositivo_de_terreno_id`) references `dispositivos_de_terreno` (`id`) on delete set null;

-- Registro en `migrations`: correr este INSERT SOLO si el SQL de arriba se aplicó a mano.
-- Si el despliegue va a migrar (APLICAR_MIGRACIONES=true), NO correr ni este archivo ni este
-- INSERT: `migrate` aplica el cambio y registra la migración solo.
INSERT INTO migrations (migration, batch) SELECT '2026_11_18_150000_crear_dispositivos_de_terreno', COALESCE(MAX(batch), 0) + 1 FROM migrations;
```

**Paso 2 — `docs/DESPLIEGUE.md`:** insertar el bloque siguiente inmediatamente ANTES del encabezado `### El canal autónomo: una versión nueva sin catálogo externo`. En el bloque, `§§§` es un encabezado de tercer nivel: al copiarlo, reemplazar `§§§` por `###`.

```markdown
§§§ Teléfonos de la app de terreno

Cada instalación de la app genera una vez un identificador al azar (UUID v4), lo guarda cifrado con el Keystore
de Android y lo manda al ingresar junto con el modelo del teléfono. El servidor guarda **sólo la huella** del
identificador (tabla `dispositivos_de_terreno`) y liga cada sesión al teléfono que la obtuvo
(`personal_access_tokens.dispositivo_de_terreno_id`). No se usa IMEI, número de serie ni ningún identificador del
hardware. Desinstalar la app borra el identificador: reinstalar es un teléfono nuevo.

**Al desplegar:** aplicar `docs/migraciones/2026-11-18-dispositivos-de-terreno.sql.txt` **antes** del código. Con
el código nuevo y sin la columna, el ingreso de la app falla.

**Qué cambia para la patrulla:** nada con el APK instalado hoy. Una app que no manda identificador entra igual y
queda como «Sin identificar (app anterior)». Dos teléfonos de la misma persona ya no se cierran la sesión entre sí.

**Teléfono perdido o dado de baja** (Usuarios → fila de la persona → «Revocar un teléfono»; supervisor o
administrador, con motivo): cierra la sesión de ese aparato y no lo deja volver a ingresar, con ninguna cuenta,
hasta que un administrador lo rehabilite («Rehabilitar un teléfono»). Los demás teléfonos de la persona siguen
funcionando. Queda en el registro de actividad (`terreno`).

**Lo que revocar un teléfono NO hace:** el identificador lo declara la app, no es una credencial. Quien tenga la
contraseña puede entrar desde otro aparato o reinstalando la app. Si el teléfono se perdió y la contraseña pudo
quedar expuesta: revocar el teléfono **y** cambiar la contraseña (o quitar el rol Patrullero con «Revocar acceso
de terreno»). Un ingreso con contraseña buena desde un teléfono revocado queda en el registro de actividad
(`seguridad`, «Ingreso rechazado: teléfono revocado»): revisarlo.

**Tope:** diez teléfonos vigentes por cuenta. Al llegar al tope la app dice «Tu cuenta ya tiene demasiados
teléfonos registrados»: revocar los que ya no se usan.

**Exigir que la app se identifique** (interruptor `exigir-telefono-identificado`, nace **apagado**; «Interruptores
del sistema», sólo el administrador, con motivo; por consola `php artisan feature exigir-telefono-identificado
encendida|apagada`). Encendido, la app que no manda identificador recibe «actualiza la app» y no ingresa. Orden:

1. Publicar un APK que mande el identificador y actualizar la flota.
2. Esperar a que ningún teléfono en uso aparezca como «Sin identificar (app anterior)» con uso reciente. Consulta
   de control: `SELECT COUNT(*) FROM dispositivos_de_terreno WHERE identificador_hash = 'sin-identificar' AND
   ultimo_uso_en > NOW() - INTERVAL 14 DAY AND revocado_en IS NULL;` debe dar 0.
3. Subir `TERRENO_VERSION_MINIMA` al `versionCode` de ese APK y recién entonces encender el interruptor.

Vuelta atrás: apagar el interruptor. No requiere desplegar.

**Trampas:** un teléfono cuyo Keystore no responde ingresa «sin identificar»; con el interruptor encendido no
podría ingresar. Las sesiones emitidas antes de este cambio no tienen teléfono ligado hasta que la persona vuelve
a ingresar; revocar «Sin identificar» las cierra también.

```

**Paso 3 — `CHANGELOG.md`:** agregar como PRIMERA viñeta de `## [Sin publicar]` → `### Agregado` (antes de la viñeta «**Botón «Emergencia» en la denuncia ciudadana**»):

```markdown
- **Cada teléfono de la app de terreno queda registrado y se puede revocar solo.** La app genera una vez un identificador al azar (sin IMEI ni datos del hardware), lo guarda cifrado y lo manda al ingresar con el modelo; el servidor guarda sólo su huella y liga la sesión a ese teléfono. Dos teléfonos de la misma persona ya no se cierran la sesión entre sí. En Usuarios, «Revocar un teléfono» (supervisor o administrador, con motivo) muestra los teléfonos de la persona con su último uso, cierra la sesión del elegido y no lo deja volver a ingresar hasta que un administrador lo rehabilite («Rehabilitar un teléfono»). Revocar un teléfono no reemplaza cambiar la contraseña si pudo quedar expuesta. El segundo factor queda ligado al teléfono que puso la contraseña. Tope de diez teléfonos vigentes por cuenta. El interruptor `exigir-telefono-identificado` **nace apagado**: una app anterior, que no manda identificador, sigue entrando como «sin identificar». **Al desplegar:** aplicar `docs/migraciones/2026-11-18-dispositivos-de-terreno.sql.txt` ANTES del código (sin la columna, el ingreso de la app falla). No hay variables ni permisos nuevos. El APK que manda el identificador se publica aparte. Orden de encendido y trampas: `docs/DESPLIEGUE.md`, «Teléfonos de la app de terreno». Candados: `tests/Feature/TelefonoVinculado/`, `resources/app-terreno/api-identidad-del-telefono.test.ts`, `resources/app-terreno/identidad-del-telefono.test.ts`, `resources/app-terreno/terreno-nativo-instalacion.test.ts`, `resources/app-terreno/telefono-sin-identificadores-de-hardware.test.ts`.
```

**Paso 4 — el contador del README.** `tests/Feature/DocumentacionAlDiaTest.php:291-311` exige que el número de `README.md` no supere las pruebas reales ni quede más de 100 por debajo. Contar las declaraciones reales:

```bash
grep -rE "^\s*(it|test)\(" tests/Feature tests/Unit --include=*.php | wc -l
```

Tomar el mayor múltiplo de 50 que sea MENOR O IGUAL a ese resultado (ejemplo: si da 4942, el número es 4900) y, en `README.md`, en la línea `make test      # suite Pest (4820+ pruebas) en BD aislada sistema_test`, reemplazar `4820` por ese número. No se toca nada más del README. Si el número del README ya fuera mayor o igual al calculado (otra rama lo subió), no se toca.

**Paso 5 — verde:**

```bash
bash "$S/verificar.sh" telefono-vinculado 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php'
```

**Paso 6 — commit:**

```bash
git add -- docs/migraciones/2026-11-18-dispositivos-de-terreno.sql.txt
git commit --only -m "docs(terreno): runbook de teléfonos de la app, SQL de la migración y registro de cambios

Deja escrito el orden de despliegue (migración antes que el código), qué hace y
qué no hace revocar un teléfono, y cuándo encender exigir-telefono-identificado." -- docs/migraciones/2026-11-18-dispositivos-de-terreno.sql.txt docs/DESPLIEGUE.md CHANGELOG.md README.md
```

## Verificación final

Uno por uno, en primer plano, cada uno registrado con `verificar.sh ... final`:

```bash
bash "$S/verificar.sh" telefono-vinculado final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" telefono-vinculado final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" telefono-vinculado final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia'
bash "$S/verificar.sh" telefono-vinculado final 'npm run test:js'
bash "$S/verificar.sh" telefono-vinculado final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" telefono-vinculado final 'npx tsc --noEmit'
bash "$S/verificar.sh" telefono-vinculado final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" telefono-vinculado final './vendor/bin/pint --test app/Models/DispositivoDeTerreno.php app/Models/User.php app/Support/Terreno/TelefonosDeTerreno.php app/Support/Interruptores/InterruptoresAdministrables.php app/Http/Controllers/Api/TokenTerrenoController.php app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php app/Filament/Resources/UserResource.php config/features.php database/migrations/2026_11_18_150000_crear_dispositivos_de_terreno.php database/factories/DispositivoDeTerrenoFactory.php tests/Feature/TelefonoVinculado tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php'
```

Además, comprobar que el arnés no cambió: `git status --short` no debe listar nada fuera de las rutas de este plan, y nada bajo `vendor/` ni bajo `/home/cesar/.claude/skills/`.

**Lo que esta verificación NO cubre, y se dice tal cual en el informe de cierre:**

- **El Java no se compila ni se ejecuta.** `IdentificadorDeInstalacion.java` y el método `instalacion` del plugin sólo se leen como texto (`telefono-sin-identificadores-de-hardware.test.ts`). Su compilación la cobra el build del APK en el CI; su comportamiento real (Keystore, que el identificador sobreviva a reinicios y muera al desinstalar) hay que probarlo en un teléfono o en el emulador antes de publicar el APK.
- El SQL de `docs/migraciones/` se escribió sin ejecutarlo: contrastar con `migrate --pretend`.
- No se probó contra producción ni se midió cuántos teléfonos entrarán «sin identificar».

## Decisiones para el dueño

1. **¿Quién rehabilita un teléfono?** El plan deja revocar al supervisor (permiso existente `revocar_acceso_terreno`) y rehabilitar sólo al administrador. Alternativa: un permiso propio para rehabilitar, tildable en «Roles» (exige volver a sembrar roles al desplegar). **Recomiendo lo del plan.**
2. **Tope de teléfonos por cuenta:** 10 vigentes. Si una persona reinstala mucho, llega al tope y hay que revocar los viejos a mano. Alternativa: purga automática de teléfonos sin uso en N días (otra tarea). **Recomiendo partir con 10 y medir.**
3. **Teléfonos personales (decisión 4 del diseño):** este plan guarda el modelo del teléfono de cualquier aparato que ingrese, municipal o personal, y lo liga a la persona. Es un dato personal nuevo («qué teléfono usa cada funcionario»). Si Jurídica no lo aprueba para personales, la variante es no guardar `etiqueta` (dejar sólo la huella y las fechas): un cambio de una línea en `TelefonosDeTerreno::registrar()`. **Hay que decidirlo antes de publicar el APK**, no antes de desplegar el servidor (el APK de hoy no manda modelo).
4. **Aviso al supervisor cuando entra un teléfono nuevo o uno revocado lo intenta:** no está en este plan (sólo queda en el registro de actividad). **Recomiendo** hacerlo como tarea siguiente.
5. **Cuándo encender `exigir-telefono-identificado`:** recién con toda la flota en un APK que mande identificador. Con el interruptor encendido, un teléfono cuyo Keystore falle queda sin poder ingresar.

## Lo que nunca se afloja

- El 422 de credenciales malas es idéntico con o sin identificador, con teléfono vigente o revocado.
- El rechazo por teléfono revocado y el tope de teléfonos sólo salen DESPUÉS de acertar la contraseña.
- El 426 por falta de identificador sale ANTES de mirar las credenciales.
- Del identificador se guarda sólo la huella: ni en la tabla, ni en la caché del desafío, ni en `activity_log`, ni en `Preferences` aparece el UUID.
- Ningún identificador del hardware en el cliente.
- Revocar un teléfono no toca los tokens de otro teléfono de la misma cuenta, ni un token de integración (`['*']`).
- El id de teléfono que llega del navegador se busca SIEMPRE dentro de los teléfonos de esa cuenta.
- Sin proveedor de identidad, los tres cuerpos del ingreso son los de hoy: `api-segundo-factor.test.ts` no se edita.
- Ningún test existente pierde una afirmación; los tres candados de la lista de interruptores se amplían para nombrar el tercero.

## Fuera de alcance

- La atestación firmada por Dispositivos (Ed25519), la tabla `sesiones_de_terreno`, la copia del equipo a `turno_ocupantes` y la columna «Equipo» de la ficha del turno (resto de la sección B del diseño). Este plan sólo deja al servidor distinguiendo instalaciones.
- Play Integrity o cualquier atestación de hardware. El identificador lo declara el cliente.
- Subir el `versionCode`, compilar, firmar o publicar el APK; subir `TERRENO_VERSION_MINIMA`; encender cualquier interruptor; aplicar la migración en producción.
- Cerrar la conexión en vivo (Reverb) de un teléfono al revocarlo: igual que «Revocar acceso de terreno» sin quitar el rol, la conexión abierta cae cuando el token deja de autorizar la siguiente suscripción.
- Avisos al supervisor (teléfono nuevo, intento desde un teléfono revocado) y una pantalla o Resource propio con todos los teléfonos del parque.
- Purga automática de teléfonos sin uso y exportación ARCOP de la tabla nueva.
- Cambiar el comando `terreno:revocar-tokens` (su `--dispositivo` sigue filtrando por nombre) o el nombre del token.
- La pantalla de ingreso de la app: el rechazo por teléfono revocado se muestra con el mensaje del servidor, como cualquier otro rechazo; no hay pantalla nueva.
- Pruebas instrumentadas de Android para `IdentificadorDeInstalacion`.

PLAN_LISTO
