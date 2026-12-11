# Plan: Seguridad — la pantalla del patrullero lleva a instalar la app con su código, el correo de contacto se ajusta desde el panel y el acceso gana un tema claro; además quedan cerrados los hallazgos de la auditoría de la rama de roles

Slug: `ajustes-pantalla-patrullero`. **Base: punta de la rama de roles, marcador `570087f43f9dc5ae40d0cd51362990a6b29aec3c`** (el último commit del plan `roles-y-patrullero`, que a su vez parte de `b655c70c`). Antes de sellar se reemplaza `570087f43f9dc5ae40d0cd51362990a6b29aec3c` por ese hash en todo el archivo. Se construye encima de esa rama, DESPUÉS de que el plan de roles esté aprobado.

Todos los fragmentos están escritos contra el estado que deja el plan de roles (su plan sellado: `.superpowers/minimax/roles-y-patrullero/plan.md`). Donde ese plan crea un archivo entero (`AppDeTerrenoController.php`, `auth/app-de-terreno.blade.php`, `PantallaDelPatrulleroEnLaWebTest.php`), acá se entrega el archivo COMPLETO nuevo. Donde sólo agrega líneas a un archivo que ya existía, acá se dan anclas de texto exactas (no números de línea, que pueden haberse movido).

## Diagnóstico

Tres decisiones del dueño (2026-11-17) sobre la pantalla `/app-de-terreno` que crea el plan de roles.

### A. «El correo no estoy seguro; debe haber una parte para setearlo si cambia»

- El plan de roles deja `despacho.terreno_correo_solicitud` con un valor por omisión que nadie confirmó (`seguridadpublica@municipalidadgraneros.cl`, Tarea 3 paso 4 de ese plan) y lo lee `AppDeTerrenoController::correoDeSolicitud()` con `filter_var`. Cambiarlo exige tocar el entorno y desplegar.
- El repositorio no tiene un almacén de ajustes: no usa `spatie/laravel-settings` y no hay tabla clave-valor. Lo más cercano:
  - `app/Filament/Pages/InterruptoresDelSistema.php:39-73`: página de un solo rol. `canAccess()` exige rol administrador ADEMÁS del permiso de Shield `page_interruptores_del_sistema` (`:58-73`). Cada cambio pasa por una acción protegida (`cambiarAction()`, `:117-180`) que la vista pide con `getAction()` (`resources/views/filament/pages/interruptores-del-sistema.blade.php:36`).
  - `app/Support/Interruptores/CambiadorDeInterruptores.php:31-71`: la barrera real. Vuelve a exigir el rol (`:33`), valida, escribe dentro de una transacción y deja la traza con `activity('interruptores')->causedBy($quien)` (`:53-62`). `ultimoCambio()` (`:73-81`) lee la última traza para mostrar «quién y cuándo».
  - Persiste en Pennant (tabla `features`). No sirve para un correo: Pennant resuelve interruptores por alcance, `Feature::active()` guarda el valor resuelto, y purgar una feature borraría el dato.
  - La bitácora (`activity_log`) tampoco sirve de almacén: se poda sola (`routes/console.php:138`, `activitylog:clean`).
- Decisión: **una tabla `ajustes` clave-valor (clave primaria `clave`, `valor` de texto nulable) y un servicio `App\Support\Terreno\AjustesDeTerreno`**, calcado de `CambiadorDeInterruptores`. Sin modelo Eloquent (una sola clave, la lee y escribe una sola clase). Sin fila vale la configuración (valor inicial); con fila manda la fila, también cuando está vacía.
- Dónde se edita: **una sección «Ajustes de la app de terreno» dentro de «Interruptores del sistema»**, no una página nueva. Hereda la puerta que ya está probada (sólo administrador, mismo permiso de Shield, mismo menú) y no agrega un permiso nuevo que haya que repartir. El título de la página no cambia.
- Producción despliega sin migrar (`README.md:79`: el SQL revisado vive en `docs/migraciones/`). Por eso el servicio no puede reventar si la tabla todavía no existe: cae al valor de la configuración.
- Caché: en producción la caché es Redis (`.env.example:149`, `CACHE_STORE=redis`), compartida por todos los procesos de Octane. La lectura va por `Cache::remember()` y se invalida con `Cache::forget()` al guardar. Nada de propiedades estáticas.
- Inyección en el `mailto:`: `email:rfc` solo no alcanza. La norma acepta `?` y `&` en la parte local, y en un `mailto:` eso abre campos (`?subject=`, `&bcc=`). El servicio rechaza además espacios, saltos de línea, `%`, `,` y `;`, y valida al guardar y al leer.

### B. «El tema me gustaría que fuera oscuro por defecto pero igual tenga opción de claro»

- `resources/views/auth/layout.blade.php` es de tema oscuro fijo: `:root` con los tokens (`:18`) y varios colores escritos a mano (fondo `:21`, tarjeta `:22`, campo `:29`, texto del botón `:42`, anillos `:41` y `:48`, error `:54`, simulador `:87`). Lo usan el ingreso, la recuperación de contraseña y, tras el plan de roles, la pantalla del patrullero. No carga JavaScript, ni Livewire, ni Alpine.
- El segundo factor NO usa este layout: es la pantalla del paquete (`vendor/muni-graneros/laravel-muni-mfa/resources/views/layout.blade.php`), que ya tiene claro y oscuro y sigue `localStorage['theme']` o el sistema (`:31-43`).
- Cómo cambia de tema el resto del sistema (tres mecanismos, ninguno compartido):
  - La sala: `resources/views/consola.blade.php:54` y `:69-71`. Atributo `data-tema` en la raíz, preferencia en `localStorage['consola.tema']` y un guion mínimo en el encabezado con el nonce de la petición.
  - El panel: Filament 5.11.3, `localStorage['filament:theme:mode']` (`vendor/filament/filament/resources/views/components/layout/base.blade.php:104-114`), por defecto claro (`app/Providers/Filament/AdminPanelProvider.php:250`).
  - `laravel-muni-ui` trae `<x-muni::selector-tema>`, pero guarda en una COOKIE con una ruta POST del anfitrión y necesita Alpine: acá no hay Alpine y se pidió no crear cookie.
- Decisión: **el mismo mecanismo de la sala** (el precedente propio del repositorio para una superficie que no es Filament): `data-tema` en `<html>`, `localStorage['acceso.tema']` y un guion en línea con nonce. No se escribe la clave del panel (su tema queda fuera de alcance) ni la del paquete de MFA.
- Alcance: **todo `auth.layout`** (ingreso, recuperación y pantalla del patrullero). Comparten los mismos tokens, así que sale simple: se redefinen los tokens y se agrega una regla por cada color escrito a mano. Ninguna regla existente cambia. No hay que rediseñar las pantallas del paquete de MFA, que ya tienen los dos temas.
  - Límite conocido: el segundo factor sigue su propia clave. Entre el ingreso y la pantalla del patrullero puede verse en otro tema. Alinearlo exige cambiar `laravel-muni-mfa` y queda fuera de alcance. Además ese paquete lee `localStorage['theme']`, que ya no es la clave de Filament 5: tampoco sigue hoy al panel.
- CSP: los guiones exigen nonce (`app/Support/Csp/PoliticaDelSitio.php:30-31`: `script-src 'self'` más nonce) y los estilos en línea están permitidos (`app/Support/Csp/PoliticaBase.php:51`, `style-src 'self' 'unsafe-inline'`). El nonce se resuelve antes de la vista (`app/Http/Middleware/NoncePorPeticion.php`) y Blade lo emite con `@cspNonce` (ya usado en `resources/views/components/sitio/seo.blade.php:49`).
- Candados que leen el layout y deben seguir en verde: `tests/Feature/EstiloDeVerificarMfaTest.php:16-22`, `tests/Feature/Panel/PistaDelIngresoTest.php`, `tests/Feature/CinturonInstitucionalTest.php`, `tests/Feature/AccesibilidadPublicaTest.php` (todo botón con nombre) y `tests/js/contraste-de-los-accesos.test.js` (toma la PRIMERA regla de `:root`, `body`, `.card` e `input`: por eso el tema claro va al final).
- Contraste medido con los tokens reales (peor caso del degradado):

  | Par | Oscuro | Claro |
  |---|---|---|
  | Texto principal sobre la tarjeta / sobre el campo | 13,8:1 / 15,7:1 | 17,9:1 / 17,2:1 |
  | Texto secundario (`--gris`) sobre la tarjeta / el campo | 8,2:1 / 9,3:1 | 7,4:1 / 7,1:1 |
  | Enlaces (`--brand-color`) sobre la tarjeta | 7,9:1 | 11,4:1 |
  | Texto del botón principal, reposo / puntero encima | 9,8:1 / 10,1:1 | 11,4:1 / 8,4:1 |
  | Error sobre su fondo | 7,2:1 | 7,3:1 |
  | Éxito sobre su fondo | 5,3:1 | 6,5:1 |
  | Simulador (sólo local) sobre su fondo | 5,8:1 | 6,6:1 |
  | Borde de controles contra la tarjeta / el campo (mínimo 3:1) | 5,7:1 / 6,5:1 | 4,5:1 / 4,4:1 |
  | Anillo de foco del campo contra el campo (mínimo 3:1) | 9,0:1 | 11,0:1 |
  | Anillo de foco del botón contra la tarjeta (mínimo 3:1) | 13,8:1 | 17,9:1 |

  Tokens del claro: marca `#00404c` (el petróleo del cinturón institucional), puntero encima `#0a5563`, texto `#0f172a`, secundario `#44595f`, borde de controles `#5f7b82`, rojo `#b91c1c`, verde `#166534`; tarjeta `#ffffff`, campo `#f8fbfb`, fondo `#eef4f5`→`#dce8ea`.

### C. «El patrullero debería poder loguearse y solicitar la descarga con el código, como estaba: que el administrador de dispositivos le pase el código»

- El flujo con código EXISTE, y vive en el sistema hermano `dispositivos-graneros` (leído en `origin/main`, commit `2675d40`), no en este repositorio:
  1. El administrador de dispositivos emite el código en su panel: acción «Emitir código de inscripción» (`app/Filament/Resources/DispositivoResource/Pages/ListDispositivos.php:30-33`, permiso `emitir_codigo_de_inscripcion`, `app/Policies/DispositivoPolicy.php:16-19`). `Inscripciones::emitir()` (`app/Services/Catalogo/Inscripciones.php:27-51`) genera 10 caracteres, guarda sólo su hash y lo deja vigente 24 horas (`config/catalogo.php:19`). El panel lo muestra una sola vez, con un QR y un enlace a `/instalar?c=…` (`app/Support/Catalogo/EnlaceDeInstalacion.php:25-29`).
  2. El funcionario abre `/instalar`, página PÚBLICA y sin login (`routes/web.php:66-71`), y escribe el código. `InstalarController::verificar()` (`app/Http/Controllers/Catalogo/InstalarController.php:44-77`) responde lo mismo para inexistente, vencido, usado o mal escrito (`:30`), tiene límite de intentos (`app/Providers/AppServiceProvider.php:343-347`: 5 por minuto y 20 por hora por IP, 500 al día en total) y, si el código sirve, entrega un enlace firmado de 10 minutos al APK (`config/catalogo.php:24`). Verificar NO gasta el código.
  3. Con la app instalada, el funcionario la inscribe con el MISMO código en «Inscribir este teléfono en el catálogo de actualizaciones» (en este repositorio: `resources/app-terreno/ui/InscripcionEnElCatalogo.tsx:50` y `resources/app-terreno/catalogo.ts:344-354`, `POST /catalogo/v1/inscripcion`). Ahí sí se gasta (`Inscripciones::canjear()`, `app/Services/Catalogo/Inscripciones.php:70-114`): un solo uso.
  - En producción la página está abierta fuera de la VPN: `README-despliegue.md:306` y `:353` (`https://dispositivos.municipalidadgraneros.cl/instalar`).
- En este repositorio NO hay código, canje ni inscripción para bajar la app. Lo que hay es otra cosa: `GET /api/terreno/descarga/{version_code}` (`routes/api.php:93-95`), enlace firmado sin código que se cierra con `TERRENO_DESCARGA_SOLO_INSCRITOS` (`app/Http/Controllers/Api/DescargaApkTerrenoController.php:55-59`), y `GET /api/terreno/apk/{version_code}` con Bearer (`routes/api.php:102-104`).
- Decisión: la vía principal de la pantalla es **un enlace a la página pública de instalación de `dispositivos-graneros`**, con la dirección en la configuración (`despacho.terreno_url_instalacion`). Esta pantalla no recibe, valida ni guarda códigos: no hay formulario ni endpoint propio, así que no hay oráculo de códigos acá. El límite de intentos y la respuesta única siguen donde ya están.
  - La dirección se acepta sólo si es `https://` del dominio `municipalidadgraneros.cl` o un subdominio, sin usuario, puerto ni parámetros. Es la misma regla de host que ya usa la app (`resources/app-terreno/catalogo.ts:6-7`).
  - La pantalla deja de enlazar la descarga directa del APK de este servidor (el botón «Descargar la app para Android» del plan de roles). Los endpoints `/api/terreno/*` no se tocan.
  - El correo de contacto (punto A) queda como dato secundario y opcional, bajo «¿No tienes código?».
- Tests del plan de roles cuya expectativa cambia: sólo `tests/Feature/PantallaDelPatrulleroEnLaWebTest.php` (título, texto del correo, valor por omisión y los tres casos de la descarga directa). Se entrega completo en la Tarea 3.

### D. Hallazgos de la auditoría independiente de la rama de roles (gravedad baja)

Una auditoría de los tres commits de la rama de roles (`c3c532e5`, `f37a6d5c`, `570087f4`, sobre `b655c70c`) dejó cinco hallazgos de gravedad baja y un hueco de test. Cada archivo:línea se comprobó contra `570087f4`. Se cierran en las Tareas 5 y 6.

- **B-1 — «Revocar acceso de terreno» con sólo «quitar rol» deja los tokens en la base.** `app/Filament/Resources/UserResource.php:431-438`: con `quitar_rol` se llama a `removeRole()` y a `CorteDeAccesoPorCambioDeRoles::cortar()` (sella y corta sockets), pero los tokens sólo se revocan si además se marcó la otra casilla (`:410-429`). El sello del corte no alcanza a un token: `users.sesiones_validas_desde` lo lee sólo `CerrarSesionesRevocadas` (sesiones web), y la API mira el rol en cada petición (`app/Http/Middleware/SoloPatrulleroConTurno.php`). El token queda inservible (403) pero revive (200) si a la cuenta se le devuelve el rol dentro de su vigencia (30 días, `config/sanctum.php:53`). Por `EditUser` sí se revocan (`app/Support/CorteDeAccesoPorCambioDeRoles.php:59-61`). Además esa acción no deja la traza `activity('seguridad')` del cambio de roles. Arreglo (Tarea 5): la acción pasa por `alCambiarRoles()`.
  - Restricción que impone un test existente: `tests/Feature/RevocarDesdeElPanelTest.php` («si el comando falla…») exige UNA sola llamada a `Artisan::call` con las dos casillas marcadas. Por eso, con «quitar rol», la revocación la hace sólo el servicio (con el motivo que escribió quien actúa) y la rama de la casilla de tokens queda para cuando el rol se conserva.
- **B-2 — el sello del corte no es atómico con el cambio de roles.** `app/Filament/Resources/UserResource/Pages/EditUser.php:46-63`: el sello se escribe en `afterSave()`. Filament sincroniza la relación `roles` dentro de `getState()` (`vendor/filament/schemas/src/Concerns/HasState.php:637`, llamado desde `vendor/filament/filament/src/Resources/Pages/EditRecord.php:180`) y recién después llama a `afterSave` (`:190`). `EditRecord::save()` ya trae la transacción (`beginDatabaseTransaction()` en `:176`, `rollBackDatabaseTransaction()` en `:200`, `commitDatabaseTransaction()` en `:205`), pero esos métodos no hacen nada si `hasDatabaseTransactions()` es falso (`vendor/filament/filament/src/Pages/Concerns/CanUseDatabaseTransactions.php:15-27`), y lo es: ni la página declara `$hasDatabaseTransactions` (`:12`) ni `app/Providers/Filament/AdminPanelProvider.php` llama a `->databaseTransactions()` (`vendor/filament/filament/src/Panel/Concerns/HasDatabaseTransactions.php:11`). Hoy, si el sello falla, quedan los roles cambiados sin corte. Arreglo (Tarea 5): `protected ?bool $hasDatabaseTransactions = true;` sólo en `EditUser`, y el corte de sockets con `DB::afterCommit()` (`vendor/laravel/framework/src/Illuminate/Database/Concerns/ManagesTransactions.php:368`).
  - El código de salida de la revocación se ignora: `app/Support/CorteDeAccesoPorCambioDeRoles.php:102-107` llama a `Artisan::call()` sin mirar lo que devuelve. Arreglo: fallo = código distinto de 0 o tokens que quedan; se registra, va a la traza y se avisa.
  - El servicio es `final`: los tests no lo reemplazan por un doble. El fallo del sello se inyecta con un oyente `User::saving` que lanza cuando cambia la columna del corte, y el de la revocación con `Artisan::shouldReceive('call')` (el mismo recurso que ya usa `RevocarDesdeElPanelTest`). Se ejercita el servicio real.
- **B-3 — `DatosDeDemo` puede crear la combinación prohibida.** `app/Support/Demo/DatosDeDemo.php:76-78`: `assignRole($rol)` sobre una cuenta que ya existe, sin pasar por `Roles::combinacionPermitida()` (`app/Support/Roles.php:64-69`). Una cuenta `demo+1@seguridad.test` que alguien dejó como operador queda de operador y patrullero. Arreglo (Tarea 6): falla con `DemoAtascada`.
  - `app/Console/Commands/ProvisionEnvironment.php:101` (`syncRoles([Roles::ADMINISTRADOR])`) y `database/seeders/RolesSeeder.php:328` (`syncRoles([$rol])`) NO pueden producirla: `syncRoles()` reemplaza todos los roles por uno solo. No se tocan.
- **B-4 — `mailto:` inyectable por configuración: ya queda cerrado por las Tareas 1 y 3; no se duplica.** En la rama de roles, `app/Http/Controllers/AppDeTerrenoController.php:91-96` valida con `FILTER_VALIDATE_EMAIL` (que acepta `a?cc=x@y.cl`) y `resources/views/auth/app-de-terreno.blade.php:42` arma el `href` concatenando. La Tarea 3 reemplaza los dos archivos enteros: el único lector de `despacho.terreno_correo_solicitud` pasa a ser `AjustesDeTerreno::correoDeSolicitud()`, que aplica `correoValido()` al LEER tanto la fila como el valor de respaldo de la configuración (rechaza `?`, `&`, `%`, `#`, `,`, `;`, espacios y saltos de línea), y el `href` sale de `enlaceDeCorreo()` (dirección con `rawurlencode`, asunto fijo). No queda otro lector de esa clave en `app/` ni en `resources/`. Ya lo cobran `AjustesDeTerrenoTest` («interrogación en la parte local», «un valor sucio en la configuración tampoco sale como correo») y `PantallaDelPatrulleroEnLaWebTest` («un valor que abriría campos o cabeceras en el mailto nunca se enlaza», por configuración y por tabla).
- **B-5 — comentario desactualizado.** `app/Support/DestinoTrasIngresar.php:69-70` dice «El patrullero nunca aterriza en el panel ni en la consola». Ya no es cierto para un híbrido heredado: `User::homePath()` (`app/Models/User.php:134-147`) mira primero si la cuenta entra al panel, y ahí gana el panel. Arreglo (Tarea 6): sólo el comentario.
- **Hueco de test.** `tests/Feature/CambioDeRolesCierraLaSesionTest.php:157-173` comprueba que los tokens se borran, pero ningún test presenta el Bearer revocado a la API tras un cambio de roles. `tests/Feature/QuitarElRolCierraLaAppDeTerrenoTest.php:35-58` lo presenta, pero quitando el rol con `removeRole()` a mano (y espera 403, no 401). Se agrega en la Tarea 5, contra `GET /api/patrullero/turno` (`routes/api.php:118-122`), que con un token válido y sin turno responde 200.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Los tests de PHP se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros). Nunca `php artisan test` directo.
- Cada verificación se registra con `bash "$S/verificar.sh" ajustes-pantalla-patrullero <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. Si uno falla, el defecto está en la implementación: no se edita el test para que pase. Nunca `->skip()` ni `->todo()`.
- No se lee ni se modifica `.env`. No se toca nada bajo `vendor/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Si un ancla de texto de este plan no aparece en el archivo (el plan de roles quedó distinto de su versión sellada), o algo resulta imposible, se escribe `.superpowers/minimax/ajustes-pantalla-patrullero/bloqueo.md` con el detalle literal y se detiene esa tarea. No se improvisa otra ancla.
- Si `DocumentacionAlDiaTest` falla por el número de pruebas del `README.md` («el número quedó viejo»), se actualiza ese número al total que informa el propio mensaje, se suma `README.md` al commit de esa tarea y se vuelve a correr.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: es una tabla con una sola clave, una clase de servicio calcada de `CambiadorDeInterruptores`, una acción más en una página que ya existe, un enlace en una vista y reglas CSS; no hay tres casos concretos ni un acoplamiento probado. Un repositorio genérico de ajustes o una estrategia de temas serían anticipación: hoy hay un ajuste y dos temas. Las Tareas 5 y 6 tampoco: reúnen en el servicio que ya existe (`CorteDeAccesoPorCambioDeRoles`) lo que un llamador hacía por fuera, activan una transacción que Filament ya trae y agregan una comprobación a un método.

## Tarea 1: el correo de contacto de la app de terreno se guarda en una tabla de ajustes, con caché y auditoría

**Archivos:**

- Nuevo: `tests/Feature/AjustesDeTerrenoTest.php`
- Nuevo: `database/migrations/2026_11_17_120000_crear_ajustes.php`
- Nuevo: `docs/migraciones/2026-11-17-crear-ajustes.sql.txt`
- Nuevo: `app/Support/Terreno/AjustesDeTerreno.php`

**Contrato:**

- Tabla `ajustes`: `clave` (cadena de 80, clave primaria), `valor` (texto, nulable), marcas de tiempo.
- `AjustesDeTerreno::correoDeSolicitud(): ?string` — con fila manda la fila (nula = vacío a propósito); sin fila vale `config('despacho.terreno_correo_solicitud')`. Devuelve `null` si queda vacío o si no pasa `correoValido()`. Lee por `Cache::remember()` (300 segundos). Si la consulta lanza `QueryException` (tabla sin migrar), vale la configuración y no se guarda nada en caché.
- `AjustesDeTerreno::guardarCorreoDeSolicitud(?string $correo, User $quien): bool` — 403 si `$quien` no es administrador; 422 si el valor no está vacío y no pasa `correoValido()`; `false` si ya estaba guardado ese valor (no escribe ni audita); si cambia, escribe con `upsert`, deja la traza en `activity('ajustes')` dentro de la misma transacción e invalida la caché.
- Traza: causante = quien cambió; propiedades `clave`, `valor_anterior`, `valor_nuevo`, `origen` (`panel`) y nada más. Descripción: `AjustesDeTerreno::DESCRIPCION_DEL_CAMBIO`. El valor se guarda porque es la casilla de contacto que la pantalla muestra a todos los patrulleros y sin él la traza no dice a dónde se desvió un contacto; no se guarda ningún dato de quien cambia más allá del causante.
- `AjustesDeTerreno::correoValido(string): bool` — hasta 254 caracteres, sin espacios, saltos de línea ni `? & % # , ; < > " ' \`, y `email:rfc`.
- `AjustesDeTerreno::enlaceDeCorreo(string): string` — `mailto:` con la dirección codificada (se conserva la arroba) y asunto fijo.
- `AjustesDeTerreno::ultimoCambio(): ?Activity`.
- Sin propiedades estáticas.

**Paso 1 — el test, completo (crear `tests/Feature/AjustesDeTerrenoTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Roles;
use App\Support\Terreno\AjustesDeTerreno;
use Database\Seeders\RolesSeeder;
use Illuminate\Database\QueryException;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Spatie\Activitylog\Models\Activity;
use Symfony\Component\HttpKernel\Exception\HttpException;

uses(RefreshDatabase::class);

/*
 * El correo de contacto de la app de terreno se cambia desde el panel, sin
 * desplegar (decisión del dueño, 2026-11-17: «el correo no estoy seguro; debe
 * haber una parte para setearlo si cambia»).
 *
 * Acá se cobra el servicio, que es la barrera real: quién puede guardar, qué
 * valores acepta, qué deja en la auditoría, y que la lectura va por caché y se
 * invalida al guardar. La página del panel y la pantalla del patrullero tienen
 * sus propios archivos.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('despacho.terreno_correo_solicitud', '');

    $this->admin = User::factory()->create(['name' => 'Ana Administradora', 'email' => 'ana.admin@seguridad.test']);
    $this->admin->assignRole(Roles::ADMINISTRADOR);

    $this->ajustes = app(AjustesDeTerreno::class);

    $this->estadoAlGuardar = function (?string $correo, User $quien): ?int {
        try {
            $this->ajustes->guardarCorreoDeSolicitud($correo, $quien);
        } catch (HttpException $error) {
            return $error->getStatusCode();
        }

        return null;
    };
});

function trazasDeAjustes(): int
{
    return Activity::query()->where('log_name', 'ajustes')->count();
}

it('sin ajuste guardado y con la configuración vacía, no hay correo', function () {
    expect($this->ajustes->correoDeSolicitud())->toBeNull();
});

it('sin ajuste guardado, la configuración vale como valor inicial', function () {
    config()->set('despacho.terreno_correo_solicitud', 'inicial@seguridad.test');

    expect($this->ajustes->correoDeSolicitud())->toBe('inicial@seguridad.test');
});

it('el ajuste guardado manda sobre la configuración', function () {
    config()->set('despacho.terreno_correo_solicitud', 'inicial@seguridad.test');

    expect($this->ajustes->guardarCorreoDeSolicitud('dispositivos@seguridad.test', $this->admin))->toBeTrue()
        ->and($this->ajustes->correoDeSolicitud())->toBe('dispositivos@seguridad.test');
});

it('vaciarlo a propósito también manda sobre la configuración', function (?string $vacio) {
    config()->set('despacho.terreno_correo_solicitud', 'inicial@seguridad.test');

    expect($this->ajustes->guardarCorreoDeSolicitud($vacio, $this->admin))->toBeTrue()
        ->and($this->ajustes->correoDeSolicitud())->toBeNull()
        ->and(DB::table('ajustes')->where('clave', AjustesDeTerreno::CLAVE_CORREO_DE_SOLICITUD)->count())->toBe(1)
        ->and(DB::table('ajustes')->where('clave', AjustesDeTerreno::CLAVE_CORREO_DE_SOLICITUD)->value('valor'))->toBeNull();
})->with(['nulo' => [null], 'cadena vacía' => [''], 'solo espacios' => ['   ']]);

it('solo un administrador puede guardarlo', function (string $rol) {
    $usuario = User::factory()->create();
    $usuario->assignRole($rol);

    expect(($this->estadoAlGuardar)('dispositivos@seguridad.test', $usuario))->toBe(403)
        ->and(DB::table('ajustes')->count())->toBe(0)
        ->and(trazasDeAjustes())->toBe(0);
})->with([Roles::OPERADOR, Roles::SUPERVISOR, Roles::JEFATURA, Roles::PATRULLERO]);

it('rechaza lo que no es un solo correo limpio', function (string $valor) {
    expect(AjustesDeTerreno::correoValido($valor))->toBeFalse()
        ->and(($this->estadoAlGuardar)($valor, $this->admin))->toBe(422)
        ->and(DB::table('ajustes')->count())->toBe(0)
        ->and(trazasDeAjustes())->toBe(0);
})->with([
    'salto de línea (cabecera inyectada)' => ["dispositivos@seguridad.test\nBcc: otro@seguridad.test"],
    'retorno de carro' => ["dispositivos@seguridad.test\r\nCc: otro@seguridad.test"],
    'asunto pegado al final' => ['dispositivos@seguridad.test?subject=Hola'],
    'interrogación en la parte local' => ['dispo?subject=x@seguridad.test'],
    'otro campo con &' => ['dispositivos@seguridad.test&bcc=otro@seguridad.test'],
    'codificación con %' => ['dispositivos%0Abcc@seguridad.test'],
    'dos destinatarios con coma' => ['uno@seguridad.test,dos@seguridad.test'],
    'dos destinatarios con punto y coma' => ['uno@seguridad.test;dos@seguridad.test'],
    'espacio en medio' => ['dispo sitivos@seguridad.test'],
    'no es un correo' => ['esto no es un correo'],
    'más de 254 caracteres' => [str_repeat('a', 250).'@seguridad.test'],
]);

it('acepta un correo corriente', function (string $valor) {
    expect(AjustesDeTerreno::correoValido($valor))->toBeTrue();
})->with([
    'institucional' => ['dispositivos@municipalidadgraneros.cl'],
    'con signo más' => ['central+terreno@seguridad.test'],
    'con punto y guion' => ['seguridad.publica-terreno@seguridad.test'],
]);

it('el cambio queda en la auditoría con quién, cuándo y el valor de antes y de después', function () {
    $this->ajustes->guardarCorreoDeSolicitud('primero@seguridad.test', $this->admin);
    $this->ajustes->guardarCorreoDeSolicitud('segundo@seguridad.test', $this->admin);

    expect(trazasDeAjustes())->toBe(2);

    $traza = Activity::query()->where('log_name', 'ajustes')->latest('id')->firstOrFail();

    expect($traza->description)->toBe(AjustesDeTerreno::DESCRIPCION_DEL_CAMBIO)
        ->and($traza->causer_id)->toBe($this->admin->id)
        ->and($traza->created_at)->not->toBeNull()
        ->and($traza->properties['clave'])->toBe(AjustesDeTerreno::CLAVE_CORREO_DE_SOLICITUD)
        ->and($traza->properties['valor_anterior'])->toBe('primero@seguridad.test')
        ->and($traza->properties['valor_nuevo'])->toBe('segundo@seguridad.test')
        ->and($traza->properties['origen'])->toBe('panel');
});

it('la traza no guarda el nombre ni el correo de quien hizo el cambio', function () {
    $this->ajustes->guardarCorreoDeSolicitud('dispositivos@seguridad.test', $this->admin);

    $traza = Activity::query()->where('log_name', 'ajustes')->sole();
    $propiedades = (string) json_encode($traza->properties);

    $claves = array_keys($traza->properties->all());
    sort($claves);

    expect($propiedades)->not->toContain('ana.admin@seguridad.test')
        ->and($propiedades)->not->toContain('Ana Administradora')
        ->and($claves)->toBe(['clave', 'origen', 'valor_anterior', 'valor_nuevo']);
});

it('guardar el mismo valor no escribe ni audita de nuevo', function () {
    expect($this->ajustes->guardarCorreoDeSolicitud('dispositivos@seguridad.test', $this->admin))->toBeTrue()
        ->and($this->ajustes->guardarCorreoDeSolicitud(' dispositivos@seguridad.test ', $this->admin))->toBeFalse()
        ->and(trazasDeAjustes())->toBe(1);
});

it('la lectura va por caché: una fila cambiada por fuera no se ve hasta que vence', function () {
    $this->ajustes->guardarCorreoDeSolicitud('dispositivos@seguridad.test', $this->admin);

    expect($this->ajustes->correoDeSolicitud())->toBe('dispositivos@seguridad.test');

    DB::table('ajustes')
        ->where('clave', AjustesDeTerreno::CLAVE_CORREO_DE_SOLICITUD)
        ->update(['valor' => 'por.fuera@seguridad.test']);

    DB::enableQueryLog();

    expect($this->ajustes->correoDeSolicitud())->toBe('dispositivos@seguridad.test')
        ->and(DB::getQueryLog())->toBe([]);

    DB::disableQueryLog();
});

it('guardar invalida la caché: la lectura siguiente ya trae el valor nuevo', function () {
    $this->ajustes->guardarCorreoDeSolicitud('primero@seguridad.test', $this->admin);
    expect($this->ajustes->correoDeSolicitud())->toBe('primero@seguridad.test');

    $this->ajustes->guardarCorreoDeSolicitud('segundo@seguridad.test', $this->admin);
    expect($this->ajustes->correoDeSolicitud())->toBe('segundo@seguridad.test');

    $this->ajustes->guardarCorreoDeSolicitud(null, $this->admin);
    expect($this->ajustes->correoDeSolicitud())->toBeNull();
});

it('un valor sucio escrito a mano en la tabla no sale como correo', function () {
    DB::table('ajustes')->insert([
        'clave' => AjustesDeTerreno::CLAVE_CORREO_DE_SOLICITUD,
        'valor' => 'dispositivos@seguridad.test?bcc=otro@seguridad.test',
        'created_at' => now(),
        'updated_at' => now(),
    ]);

    expect($this->ajustes->correoDeSolicitud())->toBeNull();
});

it('un valor sucio en la configuración tampoco sale como correo', function () {
    config()->set('despacho.terreno_correo_solicitud', "inicial@seguridad.test\nBcc: otro@seguridad.test");

    expect($this->ajustes->correoDeSolicitud())->toBeNull();
});

it('si la tabla todavía no existe, vale la configuración y no hay error', function () {
    config()->set('despacho.terreno_correo_solicitud', 'inicial@seguridad.test');

    Cache::shouldReceive('remember')
        ->once()
        ->andThrow(new QueryException('mariadb', 'select `valor` from `ajustes`', [], new RuntimeException('la tabla no existe')));

    expect($this->ajustes->correoDeSolicitud())->toBe('inicial@seguridad.test');
});

it('el enlace de correo codifica la dirección y lleva un asunto fijo', function () {
    expect(AjustesDeTerreno::enlaceDeCorreo('central+terreno@seguridad.test'))
        ->toBe('mailto:central%2Bterreno@seguridad.test?subject=C%C3%B3digo%20para%20la%20app%20de%20terreno');
});

it('no guarda estado entre peticiones (Octane): la clase no tiene propiedades estáticas', function () {
    expect((new ReflectionClass(AjustesDeTerreno::class))->getStaticProperties())->toBe([]);
});
```

**Paso 2 — rojo (antes de escribir la migración y el servicio):**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AjustesDeTerrenoTest.php'
```

Esperado: falla todo el archivo (`Class "App\Support\Terreno\AjustesDeTerreno" not found`); `verificar.sh` registra el rojo y sale 0.

**Paso 3 — crear `database/migrations/2026_11_17_120000_crear_ajustes.php`:**

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

/**
 * Ajustes del sistema que un administrador cambia desde el panel, sin desplegar
 * (2026-11-17). Clave-valor a propósito: hoy guarda UNA clave
 * (`terreno.correo_solicitud`, el correo de contacto de la pantalla web del
 * patrullero) y la lee/escribe sólo `App\Support\Terreno\AjustesDeTerreno`.
 *
 * Sin fila = «nadie lo ajustó»: vale el valor inicial de la configuración. Con
 * fila y `valor` nulo = «un administrador lo dejó vacío a propósito».
 *
 * Quién lo cambió y cuándo NO va acá: va en `activity_log` (canal `ajustes`).
 *
 * Tabla nueva, sin relleno. Aplicar en producción a mano, revisando el SQL; ver
 * `docs/migraciones/2026-11-17-crear-ajustes.sql.txt`. Si la tabla todavía no
 * existe, `AjustesDeTerreno` cae al valor de la configuración: el código nuevo
 * no revienta por desplegarse antes que la migración.
 */
return new class extends Migration
{
    public function up(): void
    {
        Schema::create('ajustes', function (Blueprint $tabla): void {
            $tabla->string('clave', 80)->primary();
            $tabla->text('valor')->nullable();
            $tabla->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('ajustes');
    }
};
```

**Paso 4 — crear `docs/migraciones/2026-11-17-crear-ajustes.sql.txt`:**

```sql
-- Migración: 2026_11_17_120000_crear_ajustes
-- Propósito: tabla `ajustes` (clave-valor) para lo que un administrador cambia desde el panel sin
-- desplegar. Hoy guarda una sola clave, `terreno.correo_solicitud`: el correo de contacto que
-- muestra la pantalla web del patrullero (`/app-de-terreno`). La lee y la escribe sólo
-- `App\Support\Terreno\AjustesDeTerreno`. Quién la cambió y cuándo queda en `activity_log`
-- (canal `ajustes`), no en esta tabla.
--
-- Sólo CREATE: tabla nueva, no toca datos existentes. Sin relleno: sin fila vale el valor inicial
-- de la configuración (`TERRENO_CORREO_SOLICITUD`, vacío por omisión).
-- Conteo de control (debe dar 0 tras aplicar):
--   SELECT COUNT(*) FROM ajustes;
--
-- RIESGO: ninguno de bloqueo (tabla nueva).
-- Orden: indistinto. Con el código nuevo y SIN la tabla, `AjustesDeTerreno` cae al valor de la
-- configuración (no hay error 500); el panel no puede guardar el ajuste hasta que la tabla exista.
--
-- Rollback (pierde el ajuste guardado; antes, anotar el valor):
--   drop table if exists `ajustes`;
-- Escrito siguiendo la gramática de MariaDB de Laravel 13 (`string(80)->primary()`,
-- `text()->nullable()`, `timestamps()`), SIN ejecutarlo contra una base. Antes de aplicar,
-- contrastar con `php artisan migrate --pretend` en una base desechable; no se aplica solo.

create table `ajustes` (`clave` varchar(80) not null, `valor` text null, `created_at` timestamp null, `updated_at` timestamp null, primary key (`clave`)) default character set utf8mb4 collate 'utf8mb4_unicode_ci';

-- Registro en `migrations`: correr este INSERT SOLO si el SQL de arriba se aplicó a mano.
-- Si el despliegue va a migrar (APLICAR_MIGRACIONES=true), NO correr ni este archivo ni este
-- INSERT: `migrate` aplica el cambio y registra la migración solo.
INSERT INTO migrations (migration, batch) SELECT '2026_11_17_120000_crear_ajustes', COALESCE(MAX(batch), 0) + 1 FROM migrations;
```

**Paso 5 — crear `app/Support/Terreno/AjustesDeTerreno.php`:**

```php
<?php

declare(strict_types=1);

namespace App\Support\Terreno;

use App\Models\User;
use App\Support\Roles;
use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Validator;
use Spatie\Activitylog\Models\Activity;

/**
 * Lo que un administrador ajusta de la app de terreno desde el panel, sin
 * desplegar. Hoy es un solo dato: el correo de contacto que la pantalla web del
 * patrullero (`/app-de-terreno`) ofrece a quien no tiene código de inscripción.
 *
 * Dónde vive: tabla `ajustes` (clave-valor), clave `terreno.correo_solicitud`.
 * - Sin fila: vale `despacho.terreno_correo_solicitud` (valor INICIAL, vacío
 *   por omisión).
 * - Con fila: manda la fila, también cuando su valor es nulo (un administrador
 *   lo dejó vacío a propósito).
 *
 * Es la barrera real de autorización, igual que `CambiadorDeInterruptores`: las
 * peticiones siguientes de Livewire no repiten `canAccess()` de la página, así
 * que el rol y la validación se vuelven a exigir acá.
 *
 * El valor se valida al GUARDAR y otra vez al LEER (también el que viene de la
 * configuración o de una fila escrita a mano): lo que no sea un correo limpio
 * no llega nunca a un `mailto:`.
 *
 * Octane: sin propiedades estáticas ni estado entre peticiones. La lectura va
 * por la caché compartida (Redis en producción) y se invalida al guardar.
 */
final class AjustesDeTerreno
{
    public const CLAVE_CORREO_DE_SOLICITUD = 'terreno.correo_solicitud';

    public const MENSAJE_CORREO_INVALIDO = 'Escribe un solo correo, sin espacios ni los signos ? & % , ; (por ejemplo, dispositivos@municipalidadgraneros.cl), o deja el campo vacío.';

    public const DESCRIPCION_DEL_CAMBIO = 'Correo de contacto de la app de terreno cambiado desde el panel';

    private const TABLA = 'ajustes';

    private const LOG = 'ajustes';

    private const CACHE = 'ajustes:terreno.correo_solicitud';

    /** Cinco minutos: acota lo viejo que puede quedar un valor si la invalidación fallara. */
    private const SEGUNDOS_EN_CACHE = 300;

    private const ASUNTO = 'Código para la app de terreno';

    /**
     * El correo de contacto vigente, o null si no hay (o si lo guardado no es
     * un correo limpio).
     */
    public function correoDeSolicitud(): ?string
    {
        try {
            $ajuste = Cache::remember(self::CACHE, self::SEGUNDOS_EN_CACHE, fn (): array => $this->leer());
        } catch (QueryException) {
            // La tabla todavía no existe (el código se desplegó antes que la
            // migración): vale la configuración. No se guarda en caché.
            $ajuste = null;
        }

        $guardado = is_array($ajuste) && ($ajuste['guardado'] ?? false) === true;

        $crudo = $guardado
            ? (is_array($ajuste) ? ($ajuste['valor'] ?? null) : null)
            : config('despacho.terreno_correo_solicitud');

        $correo = is_string($crudo) ? trim($crudo) : '';

        return $correo !== '' && self::correoValido($correo) ? $correo : null;
    }

    /**
     * Guarda (o vacía, con null o cadena vacía) el correo de contacto.
     *
     * @return bool `false` si ya estaba guardado ese mismo valor (no se escribe ni se audita)
     */
    public function guardarCorreoDeSolicitud(?string $correo, User $quien): bool
    {
        abort_unless($quien->hasRole(Roles::ADMINISTRADOR), 403);

        $nuevo = trim((string) $correo);
        $nuevo = $nuevo === '' ? null : $nuevo;

        abort_unless($nuevo === null || self::correoValido($nuevo), 422, self::MENSAJE_CORREO_INVALIDO);

        $actual = $this->leer();

        if ($actual['guardado'] && $actual['valor'] === $nuevo) {
            return false;
        }

        DB::transaction(function () use ($nuevo, $quien, $actual): void {
            $ahora = now();

            DB::table(self::TABLA)->upsert(
                [[
                    'clave' => self::CLAVE_CORREO_DE_SOLICITUD,
                    'valor' => $nuevo,
                    'created_at' => $ahora,
                    'updated_at' => $ahora,
                ]],
                ['clave'],
                ['valor', 'updated_at'],
            );

            // Quién y cuándo los pone el propio registro (causante y fecha). De
            // datos, sólo el valor de antes y el de después: es la casilla de
            // contacto que la pantalla le muestra a todos los patrulleros, y sin
            // ella la traza no sirve para saber a dónde se desvió un contacto.
            activity(self::LOG)
                ->causedBy($quien)
                ->withProperties([
                    'clave' => self::CLAVE_CORREO_DE_SOLICITUD,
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
            ->where('properties->clave', self::CLAVE_CORREO_DE_SOLICITUD)
            ->latest('id')
            ->first();
    }

    /**
     * Un solo correo y nada más. `email:rfc` solo no alcanza: la norma acepta
     * `?` y `&` en la parte local, y en un `mailto:` eso abre campos
     * (`?subject=`, `&bcc=`). Tampoco espacios ni saltos de línea (cabeceras),
     * `%` (codificación doble), ni `,` o `;` (varios destinatarios).
     */
    public static function correoValido(string $correo): bool
    {
        return mb_strlen($correo) <= 254
            && preg_match('/[\s\x00-\x1F\x7F?&%#,;<>"\'\\\\]/u', $correo) !== 1
            && Validator::make(['correo' => $correo], ['correo' => ['email:rfc']])->passes();
    }

    /**
     * El `mailto:` de un correo YA validado. La dirección va codificada (sólo se
     * conserva la arroba) y el asunto es fijo: nada de la persona viaja en él.
     */
    public static function enlaceDeCorreo(string $correo): string
    {
        return 'mailto:'.str_replace('%40', '@', rawurlencode($correo)).'?subject='.rawurlencode(self::ASUNTO);
    }

    /**
     * @return array{guardado: bool, valor: ?string}
     */
    private function leer(): array
    {
        $valores = DB::table(self::TABLA)
            ->where('clave', self::CLAVE_CORREO_DE_SOLICITUD)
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

**Paso 6 — verde:**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AjustesDeTerrenoTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/MigracionesNoTocanRedisTest.php tests/Feature/CambiadorDeInterruptoresTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Terreno/AjustesDeTerreno.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 1 'php -l database/migrations/2026_11_17_120000_crear_ajustes.php && test -s docs/migraciones/2026-11-17-crear-ajustes.sql.txt'
```

Esperado: los cuatro con `exit=0` (17 declaraciones en el archivo nuevo).

**Paso 7 — commit:**

```bash
git add -- tests/Feature/AjustesDeTerrenoTest.php database/migrations/2026_11_17_120000_crear_ajustes.php docs/migraciones/2026-11-17-crear-ajustes.sql.txt app/Support/Terreno/AjustesDeTerreno.php
git commit --only -- tests/Feature/AjustesDeTerrenoTest.php database/migrations/2026_11_17_120000_crear_ajustes.php docs/migraciones/2026-11-17-crear-ajustes.sql.txt app/Support/Terreno/AjustesDeTerreno.php -m "feat(terreno): el correo de contacto de la app se guarda como ajuste, con caché y auditoría"
```

**Aceptación:**

- El ajuste guardado manda sobre la configuración, también cuando se deja vacío.
- Sólo un administrador guarda; un valor con salto de línea, `?subject=`, `&`, `%`, coma o punto y coma se rechaza y no deja fila ni traza.
- Cada cambio deja una traza con causante, fecha y el valor de antes y de después; guardar lo mismo no deja otra.
- La lectura no consulta la base mientras la caché vive, y guardar la invalida.
- Sin la tabla, la lectura devuelve la configuración sin error.

## Tarea 2: la sección «Ajustes de la app de terreno» en el panel, sólo para el administrador

**Archivos:**

- Nuevo: `tests/Feature/AjusteDelCorreoDeTerrenoEnElPanelTest.php`
- Modificar: `app/Filament/Pages/InterruptoresDelSistema.php`
- Modificar: `resources/views/filament/pages/interruptores-del-sistema.blade.php`

**Contrato:**

- La sección vive en la página «Interruptores del sistema» y hereda su puerta: rol administrador Y permiso `page_interruptores_del_sistema`. No se crea ningún permiso.
- Método público de lectura `ajustesDeTerreno(): array` (correo vigente y último cambio). Acción PROTEGIDA `correoDeSolicitudAction()` (nombre de la acción: `correoDeSolicitud`), con un modal de un campo `correo`: no obligatorio, `->email()`, máximo 254 y la regla del servicio (`AjustesDeTerreno::correoValido()`).
- La acción llama a `AjustesDeTerreno::guardarCorreoDeSolicitud()`, que vuelve a exigir rol y valor. Avisa con una notificación distinta si guardó, si vació o si no cambió nada.
- API de Filament 5 usada (consultada en `vendor/filament`): `Action::make()->fillForm()` (`actions/src/Concerns/CanBeMounted.php:35`), `->schema()` (`actions/src/Concerns/HasSchema.php:26`), `->modalDescription()` y `->modalSubmitActionLabel()` (`actions/src/Concerns/CanOpenModal.php:330` y `:277`), `TextInput::email()` (`forms/src/Components/TextInput.php:80`), `->rule()` y `->maxLength()` (`forms/src/Components/Concerns/CanBeValidated.php:481`, `CanBeLengthConstrained.php:25`), y la ranura `heading` de `<x-filament::section>` (`support/resources/views/components/section/index.blade.php:14-15`, se pinta como `h2`).
- Textos en tuteo y sin mayúsculas de título. El estado «sin correo» se dice con texto.

**Paso 1 — el test, completo (crear `tests/Feature/AjusteDelCorreoDeTerrenoEnElPanelTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\InterruptoresDelSistema;
use App\Models\User;
use App\Support\Roles;
use App\Support\Terreno\AjustesDeTerreno;
use Database\Seeders\RolesSeeder;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Permission;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

/*
 * «Ajustes de la app de terreno»: la sección del panel donde el administrador
 * cambia el correo de contacto que ve el patrullero en `/app-de-terreno`.
 *
 * Vive en la página «Interruptores del sistema» y hereda su puerta: solo el
 * administrador. La barrera real está en `AjustesDeTerreno` (AjustesDeTerrenoTest);
 * acá se cobra la página, la acción y lo que la sección le muestra a quien entra.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('muni-mfa.enabled', false);
    config()->set('despacho.terreno_correo_solicitud', '');
    conSegundoFactorSuperado();
    $this->seed(RolesSeeder::class);
    Filament::setCurrentPanel(Filament::getPanel('admin'));

    $this->admin = User::factory()->create(['name' => 'Ana Administradora']);
    $this->admin->assignRole(Roles::ADMINISTRADOR);
});

function trazasDelCorreoDeTerreno(): int
{
    return Activity::query()->where('log_name', 'ajustes')->count();
}

it('el administrador ve la sección, y sin correo lo dice con texto', function () {
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->assertSuccessful()
        ->assertSee('Ajustes de la app de terreno')
        ->assertSee('Correo de contacto para pedir el código')
        ->assertSee('Sin correo definido')
        ->assertSee('Sin cambios registrados desde el panel');
});

it('quien no es administrador recibe 403 en la página de ajustes', function (string $rol) {
    $usuario = User::factory()->create();
    $usuario->assignRole($rol);
    $this->actingAs($usuario);

    $this->get(InterruptoresDelSistema::getUrl())->assertForbidden();

    livewire(InterruptoresDelSistema::class)->assertForbidden();

    expect(DB::table('ajustes')->count())->toBe(0);
})->with([Roles::OPERADOR, Roles::SUPERVISOR, Roles::JEFATURA]);

it('darle el permiso de la página a otro rol no le abre el ajuste', function () {
    $permiso = Permission::firstOrCreate(['name' => 'page_interruptores_del_sistema', 'guard_name' => 'web']);
    Role::findByName(Roles::SUPERVISOR)->givePermissionTo($permiso);

    $supervisor = User::factory()->create();
    $supervisor->assignRole(Roles::SUPERVISOR);
    $this->actingAs($supervisor);

    $this->get(InterruptoresDelSistema::getUrl())->assertForbidden();
    livewire(InterruptoresDelSistema::class)->assertForbidden();
});

it('el administrador guarda el correo y la pantalla del patrullero lo lee', function () {
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->callAction('correoDeSolicitud', data: ['correo' => 'dispositivos@seguridad.test'])
        ->assertHasNoActionErrors()
        ->assertNotified();

    expect(app(AjustesDeTerreno::class)->correoDeSolicitud())->toBe('dispositivos@seguridad.test')
        ->and(trazasDelCorreoDeTerreno())->toBe(1)
        ->and(Activity::query()->where('log_name', 'ajustes')->sole()->causer_id)->toBe($this->admin->id);
});

it('la sección muestra el correo vigente, quién lo cambió y cuándo', function () {
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->callAction('correoDeSolicitud', data: ['correo' => 'dispositivos@seguridad.test'])
        ->assertHasNoActionErrors();

    livewire(InterruptoresDelSistema::class)
        ->assertSee('dispositivos@seguridad.test')
        ->assertSee('Ana Administradora')
        ->assertSee(now()->format('d-m-Y'))
        ->assertDontSee('Sin correo definido');
});

it('se puede dejar vacío: la sección lo dice y el servicio no entrega correo', function (?string $vacio) {
    config()->set('despacho.terreno_correo_solicitud', 'inicial@seguridad.test');
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->callAction('correoDeSolicitud', data: ['correo' => $vacio])
        ->assertHasNoActionErrors();

    expect(app(AjustesDeTerreno::class)->correoDeSolicitud())->toBeNull()
        ->and(trazasDelCorreoDeTerreno())->toBe(1);

    livewire(InterruptoresDelSistema::class)->assertSee('Sin correo definido');
})->with(['nulo' => [null], 'cadena vacía' => ['']]);

it('rechaza en el formulario lo que no es un solo correo limpio', function (string $valor) {
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->callAction('correoDeSolicitud', data: ['correo' => $valor])
        ->assertHasActionErrors(['correo']);

    expect(DB::table('ajustes')->count())->toBe(0)
        ->and(trazasDelCorreoDeTerreno())->toBe(0);
})->with([
    'salto de línea' => ["dispositivos@seguridad.test\nBcc: otro@seguridad.test"],
    'asunto pegado al final' => ['dispositivos@seguridad.test?subject=Hola'],
    'otro campo con &' => ['dispositivos@seguridad.test&bcc=otro@seguridad.test'],
    'dos destinatarios' => ['uno@seguridad.test,dos@seguridad.test'],
    'no es un correo' => ['esto no es un correo'],
]);

it('guardar el mismo correo avisa y no audita de nuevo', function () {
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->callAction('correoDeSolicitud', data: ['correo' => 'dispositivos@seguridad.test'])
        ->assertHasNoActionErrors();

    livewire(InterruptoresDelSistema::class)
        ->callAction('correoDeSolicitud', data: ['correo' => 'dispositivos@seguridad.test'])
        ->assertHasNoActionErrors()
        ->assertNotified();

    expect(trazasDelCorreoDeTerreno())->toBe(1);
});

it('quien deja de ser administrador no puede seguir usando la página que ya tenía abierta', function () {
    $this->actingAs($this->admin);
    $pagina = livewire(InterruptoresDelSistema::class);

    $supervisor = User::factory()->create();
    $supervisor->assignRole(Roles::SUPERVISOR);
    $this->actingAs($supervisor);

    $pagina->call('$refresh')->assertForbidden();

    expect(DB::table('ajustes')->count())->toBe(0);
});

it('la página no tiene métodos públicos que guarden el ajuste por nombre', function () {
    $propios = collect((new ReflectionClass(InterruptoresDelSistema::class))->getMethods(ReflectionMethod::IS_PUBLIC))
        ->filter(fn (ReflectionMethod $m): bool => $m->getDeclaringClass()->getName() === InterruptoresDelSistema::class)
        ->map(fn (ReflectionMethod $m): string => strtolower($m->getName()))
        ->filter(fn (string $nombre): bool => str_contains($nombre, 'guardar') || str_contains($nombre, 'cambiar') || str_contains($nombre, 'correo'));

    expect($propios->values()->all())->toBe([]);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AjusteDelCorreoDeTerrenoEnElPanelTest.php'
```

Esperado: fallan los casos que ven la sección o llaman a la acción `correoDeSolicitud` (no existe); los de 403 ya pasan. `verificar.sh` sale 0.

**Paso 3 — `app/Filament/Pages/InterruptoresDelSistema.php`.**

Tres `use` nuevos, en orden alfabético: `use App\Support\Terreno\AjustesDeTerreno;` (después de `use App\Support\Roles;`), `use Closure;` (después de `use BezhanSalleh\FilamentShield\Traits\HasPageShield;`) y `use Filament\Forms\Components\TextInput;` (después de `use Filament\Forms\Components\Textarea;`).

Los métodos nuevos van justo ANTES del docblock de `private static function definicion(array $arguments)` (o sea, después del cierre de `cambiarAction()`). No se toca ningún método existente:

```php
    /**
     * Lo que muestra la sección «Ajustes de la app de terreno»: el correo de
     * contacto vigente (o null) y quién lo cambió por última vez.
     *
     * @return array{correo: ?string, ultimo: ?array{quien: string, cuando: string, motivo: ?string}}
     */
    public function ajustesDeTerreno(): array
    {
        $ajustes = app(AjustesDeTerreno::class);

        return [
            'correo' => $ajustes->correoDeSolicitud(),
            'ultimo' => self::describirCambio($ajustes->ultimoCambio()),
        ];
    }

    /**
     * La única vía para cambiar el correo de contacto de la app de terreno.
     * Protegida, igual que `cambiarAction()`: la vista la pide por
     * `getAction('correoDeSolicitud')`. El rol y la validación se vuelven a
     * exigir en `AjustesDeTerreno::guardarCorreoDeSolicitud()`.
     */
    protected function correoDeSolicitudAction(): Action
    {
        return Action::make('correoDeSolicitud')
            ->label('Cambiar el correo')
            ->modalHeading('Correo de contacto de la app de terreno')
            ->modalDescription('Es la casilla a la que escribe un patrullero que no tiene código para instalar la app. Si lo dejas vacío, su pantalla le dice que pida la aplicación a su jefatura. El cambio queda en el registro de actividad con tu nombre y la fecha.')
            ->modalSubmitActionLabel('Guardar')
            ->fillForm(fn (): array => ['correo' => app(AjustesDeTerreno::class)->correoDeSolicitud()])
            ->schema([
                TextInput::make('correo')
                    ->label('Correo de contacto')
                    ->helperText('Un solo correo. Déjalo vacío si todavía no hay una casilla definida.')
                    ->email()
                    ->maxLength(254)
                    ->autocomplete('off')
                    ->rule(static fn (): Closure => self::reglaDelCorreoDeSolicitud()),
            ])
            ->action(function (array $data): void {
                $usuario = auth()->user();
                abort_unless($usuario instanceof User, 403);

                $correo = is_string($data['correo'] ?? null) ? trim($data['correo']) : '';

                $cambio = app(AjustesDeTerreno::class)->guardarCorreoDeSolicitud($correo, $usuario);

                if (! $cambio) {
                    Notification::make()
                        ->title('El correo de contacto ya era ese. No se cambió nada.')
                        ->warning()
                        ->send();

                    return;
                }

                Notification::make()
                    ->title($correo === ''
                        ? 'Correo de contacto quitado. La pantalla del patrullero le dice que pida la aplicación a su jefatura.'
                        : 'Correo de contacto guardado. La pantalla del patrullero ya lo muestra.')
                    ->success()
                    ->send();
            });
    }

    /**
     * La misma regla del servicio, para que el error salga en el campo y no
     * como un 422. Un valor vacío no llega acá (el campo no es obligatorio).
     */
    private static function reglaDelCorreoDeSolicitud(): Closure
    {
        return static function (string $atributo, mixed $valor, Closure $fallar): void {
            if (! is_string($valor) || ! AjustesDeTerreno::correoValido(trim($valor))) {
                $fallar(AjustesDeTerreno::MENSAJE_CORREO_INVALIDO);
            }
        };
    }
```

**Paso 4 — `resources/views/filament/pages/interruptores-del-sistema.blade.php`.** Se agrega este bloque entre el `</div>` que cierra la grilla de interruptores y `</x-filament-panels::page>`; lo de arriba no cambia:

```blade
    {{-- Ajustes de la app de terreno: lo que el administrador cambia sin
         desplegar. El estado va en texto (con o sin correo), nunca solo en
         color. --}}
    @php($ajustes = $this->ajustesDeTerreno())
    <x-filament::section class="mt-6">
        <x-slot name="heading">Ajustes de la app de terreno</x-slot>

        <h3 class="text-sm font-semibold text-gray-950 dark:text-white">
            Correo de contacto para pedir el código
        </h3>

        <p class="mt-1 text-sm text-gray-500 dark:text-gray-400">
            Un patrullero que inicia sesión en la web ve cómo instalar la app con su código de inscripción.
            Si no tiene código, se le ofrece escribir a este correo.
        </p>

        <p class="mt-3 text-sm text-gray-950 dark:text-white">
            @if ($ajustes['correo'] !== null)
                Correo vigente: <strong class="break-all">{{ $ajustes['correo'] }}</strong>
            @else
                Sin correo definido: la pantalla del patrullero dice «Pide la aplicación a tu jefatura».
            @endif
        </p>

        <p class="mt-3 text-sm text-gray-600 dark:text-gray-300">
            @if ($ajustes['ultimo'])
                Último cambio: {{ $ajustes['ultimo']['quien'] }} · {{ $ajustes['ultimo']['cuando'] }}
            @else
                Sin cambios registrados desde el panel
            @endif
        </p>

        <div class="mt-4">
            {{ $this->getAction('correoDeSolicitud') }}
        </div>
    </x-filament::section>
```

**Paso 5 — verde:**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AjusteDelCorreoDeTerrenoEnElPanelTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/AjustesDeTerrenoTest.php tests/Feature/Panel'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Filament/Pages/InterruptoresDelSistema.php'
```

Esperado: los tres con `exit=0` (10 declaraciones en el archivo nuevo).

**Paso 6 — commit:**

```bash
git add -- tests/Feature/AjusteDelCorreoDeTerrenoEnElPanelTest.php
git commit --only -- tests/Feature/AjusteDelCorreoDeTerrenoEnElPanelTest.php app/Filament/Pages/InterruptoresDelSistema.php resources/views/filament/pages/interruptores-del-sistema.blade.php -m "feat(panel): el administrador ajusta el correo de contacto de la app de terreno"
```

**Aceptación:**

- El administrador ve la sección con el correo vigente o «Sin correo definido», y quién lo cambió y cuándo.
- Operador, supervisor y jefatura reciben 403 en la página, también con el permiso de la página dado a su rol.
- Un valor sucio da error en el campo `correo` y no guarda ni audita.
- Se puede dejar vacío.
- Los tests existentes de la página siguen en verde.

## Tarea 3: la pantalla del patrullero ofrece instalar con el código, y el correo pasa a ser un dato secundario que viene del panel

**Archivos:**

- Reemplazar (archivo completo): `tests/Feature/PantallaDelPatrulleroEnLaWebTest.php`
- Reemplazar (archivo completo): `app/Http/Controllers/AppDeTerrenoController.php`
- Reemplazar (archivo completo): `resources/views/auth/app-de-terreno.blade.php`
- Modificar: `config/despacho.php`, `.env.example`
- Modificar (documentación): `CHANGELOG.md`, `CLAUDE.md`

**Contrato:**

- La ruta no cambia: `GET /app-de-terreno`, nombre `patrullero.app`, dentro de `['auth', 'mfa', 'sin-cache']`. No se agrega ninguna ruta (ni `POST`).
- Orden de la pantalla: (1) título «Tu cuenta opera desde la aplicación de terreno»; (2) «Instalar la aplicación con tu código»: enlace a `config('despacho.terreno_url_instalacion')`; (3) «¿No tienes código?» → «Pídelo al administrador de dispositivos», con el `mailto:` del correo de contacto si hay uno, o «Pide la aplicación a tu jefatura» si no; (4) cerrar sesión por `POST` con `@csrf`.
- `despacho.terreno_url_instalacion`: `env('TERRENO_URL_INSTALACION') ?: 'https://dispositivos.municipalidadgraneros.cl/instalar'`. El controlador sólo la enlaza si es `https://` de `municipalidadgraneros.cl` o un subdominio, sin usuario, puerto, parámetros ni fragmento; si no, no hay enlace y queda el texto.
- `despacho.terreno_correo_solicitud`: `(string) env('TERRENO_CORREO_SOLICITUD', '')`. Es sólo el valor inicial; el valor por omisión inventado desaparece del código y de `.env.example`.
- El correo sale de `AjustesDeTerreno::correoDeSolicitud()` y el `href` de `AjustesDeTerreno::enlaceDeCorreo()`.
- La pantalla no tiene campos visibles ni recibe códigos, y ya no enlaza `/api/terreno/*`. `ApkDeTerreno`, `VersionTerrenoController` y `DescargaApkTerrenoController` no se tocan.
- Datos personales en el HTML: sólo el nombre.
- Los estilos son los que el plan de roles ya dejó en `auth.layout` (`.titulo`, `.subtitulo`, `.texto`, `.btn-enlace`, `.cierre`): esta tarea no toca el layout.

**Paso 1 — el test, completo (reemplazar `tests/Feature/PantallaDelPatrulleroEnLaWebTest.php` entero por esto).** Es un cambio de expectativas por el requisito nuevo del dueño, no un arreglo para que algo pase:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Roles;
use App\Support\Terreno\AjustesDeTerreno;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Route;
use Muni\Mfa\Http\Middleware\ExigirSegundoFactor;
use Muni\Mfa\Support\MarcaDeVerificacion;

uses(RefreshDatabase::class);

/*
 * La pantalla del patrullero en la web.
 *
 * Reporte de producción (2026-11-17): un patrullero que iniciaba sesión en la
 * web caía en la portada pública, que no le decía nada y le ofrecía volver a
 * ingresar. Ahora aterriza en `/app-de-terreno`: una página Blade que le dice
 * que su cuenta opera desde la aplicación de terreno y le ofrece el camino que
 * ya existe para instalarla.
 *
 * Decisión del dueño (2026-11-17): «el patrullero debería poder loguearse y
 * solicitar la descarga con el código, como estaba: que el administrador de
 * dispositivos le pase el código». La vía principal es un ENLACE a la página
 * pública de instalación del sistema de dispositivos, donde se canjea el
 * código. Esta pantalla no recibe ni valida códigos y ya no enlaza la descarga
 * directa del APK. El correo de contacto es secundario, opcional y lo define
 * un administrador en el panel (AjustesDeTerrenoTest).
 *
 * La página exige sesión Y segundo factor, y sólo la ve quien aterriza en ella
 * (`User::homePath()`): a los demás los manda a su propio aterrizaje.
 */

const PAGINA_DE_INSTALACION_DE_PRUEBA = 'https://dispositivos.municipalidadgraneros.cl/instalar';

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('muni-mfa.enabled', true);
    config()->set('despacho.terreno_url_instalacion', PAGINA_DE_INSTALACION_DE_PRUEBA);
    config()->set('despacho.terreno_correo_solicitud', '');

    $this->patrullero = User::factory()->create(['name' => 'Rosa Patrullera', 'email' => 'rosa.patrullera@seguridad.test']);
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->admin = User::factory()->create();
    $this->admin->assignRole(Roles::ADMINISTRADOR);

    // Sesión con la contraseña Y el segundo factor superados.
    $this->conSegundoFactor = fn (User $usuario) => $this->actingAs($usuario)
        ->withSession([MarcaDeVerificacion::CLAVE => (string) $usuario->id]);

    $this->pantalla = fn (): string => (string) ($this->conSegundoFactor)($this->patrullero)
        ->get('/app-de-terreno')
        ->assertOk()
        ->getContent();
});

it('sin sesión, manda al ingreso', function () {
    $this->get('/app-de-terreno')->assertRedirect('/login');
});

it('con la contraseña pero sin el segundo factor, pide el segundo factor', function () {
    $this->actingAs($this->patrullero)
        ->get('/app-de-terreno')
        ->assertRedirect(route('mfa.verify'));
});

it('la ruta lleva sesión, segundo factor y no se guarda en caché', function () {
    $ruta = Route::getRoutes()->getByName('patrullero.app');

    expect($ruta)->not->toBeNull()
        ->and($ruta->uri())->toBe('app-de-terreno')
        ->and($ruta->methods())->toContain('GET')
        ->and($ruta->methods())->not->toContain('POST')
        ->and($ruta->gatherMiddleware())->toContain('web', 'auth', 'mfa', 'sin-cache')
        ->and(app('router')->getMiddleware()['mfa'])->toBe(ExigirSegundoFactor::class);
});

it('el patrullero con el segundo factor superado ve su pantalla', function () {
    $respuesta = ($this->conSegundoFactor)($this->patrullero)->get('/app-de-terreno');

    $respuesta->assertOk()
        ->assertSee('Tu cuenta opera desde la aplicación de terreno')
        ->assertSee('Rosa Patrullera')
        ->assertSee('Terreno Graneros');

    expect(substr_count((string) $respuesta->getContent(), '<h1'))->toBe(1)
        ->and((string) $respuesta->headers->get('Cache-Control'))->toContain('no-store');
});

it('no muestra más dato personal que el nombre', function () {
    ($this->conSegundoFactor)($this->patrullero)
        ->get('/app-de-terreno')
        ->assertOk()
        ->assertDontSee('rosa.patrullera@seguridad.test')
        ->assertDontSee('rosa.patrullera');
});

it('el cierre de sesión es un formulario POST con su testigo CSRF', function () {
    $html = ($this->pantalla)();

    expect($html)->toMatch('#<form[^>]+method="POST"[^>]+action="'.preg_quote(route('salir'), '#').'"#')
        ->and($html)->toContain('name="_token"')
        ->and($html)->toContain('Cerrar sesión')
        ->and($html)->not->toMatch('#<a[^>]+href="[^"]*/logout#');

    ($this->conSegundoFactor)($this->patrullero)->post(route('salir'))->assertRedirect('/login');
    $this->assertGuest('web');
});

/*
 * La vía principal: instalar con el código que entrega el administrador de
 * dispositivos. Es un enlace a la página que YA canjea el código; acá no hay
 * campo para escribirlo.
 */
it('la vía principal es el enlace a la página de instalación con código, tomado de la configuración', function () {
    $html = ($this->pantalla)();

    expect($html)->toContain('href="'.PAGINA_DE_INSTALACION_DE_PRUEBA.'"')
        ->and($html)->toContain('Instalar la aplicación con tu código')
        ->and($html)->toContain('administrador de dispositivos')
        ->and(strpos($html, 'Instalar la aplicación con tu código'))->toBeLessThan(strpos($html, '¿No tienes código?'));
});

it('la dirección de instalación no está escrita a mano en la vista ni en el controlador', function () {
    $vista = (string) file_get_contents(resource_path('views/auth/app-de-terreno.blade.php'));
    $controlador = (string) file_get_contents(app_path('Http/Controllers/AppDeTerrenoController.php'));

    expect($vista)->not->toContain('https://')
        ->and($vista)->not->toContain('municipalidadgraneros')
        ->and($controlador)->not->toContain('https://dispositivos')
        ->and($controlador)->toContain("config('despacho.terreno_url_instalacion')");

    config()->set('despacho.terreno_url_instalacion', 'https://otro.municipalidadgraneros.cl/instalar');

    expect(($this->pantalla)())->toContain('href="https://otro.municipalidadgraneros.cl/instalar"');
});

it('el enlace de instalación no lleva nada de la persona ni un código', function () {
    $html = ($this->pantalla)();

    preg_match('#<a[^>]+href="('.preg_quote(PAGINA_DE_INSTALACION_DE_PRUEBA, '#').'[^"]*)"#', $html, $enlace);

    expect($enlace[1] ?? null)->toBe(PAGINA_DE_INSTALACION_DE_PRUEBA);
});

it('una dirección de instalación que no es https del dominio municipal no se enlaza', function (string $url) {
    config()->set('despacho.terreno_url_instalacion', $url);

    $html = ($this->pantalla)();

    expect($html)->not->toContain('Instalar la aplicación con tu código')
        ->and($html)->toContain('administrador de dispositivos');

    if ($url !== '') {
        expect($html)->not->toContain(e($url));
    }
})->with([
    'vacía' => [''],
    'sin cifrar' => ['http://dispositivos.municipalidadgraneros.cl/instalar'],
    'otro dominio' => ['https://instalar.ejemplo.test/instalar'],
    'dominio parecido' => ['https://municipalidadgraneros.cl.ejemplo.test/instalar'],
    'usuario delante del host' => ['https://dispositivos.municipalidadgraneros.cl@ejemplo.test/instalar'],
    'con parámetros' => ['https://dispositivos.municipalidadgraneros.cl/instalar?c=ABCDEFGHJK'],
    'otro esquema' => ['javascript:alert(1)'],
]);

it('esta pantalla no recibe ni valida códigos: sin campo de código y sin ruta que acepte envíos', function () {
    $html = ($this->pantalla)();

    preg_match_all('/<input\b[^>]*>/i', $html, $campos);
    $visibles = array_values(array_filter($campos[0], fn (string $campo): bool => ! str_contains($campo, 'type="hidden"')));

    expect($visibles)->toBe([])
        ->and(substr_count($html, '<form'))->toBe(1);

    ($this->conSegundoFactor)($this->patrullero)
        ->post('/app-de-terreno', ['codigo' => 'ABCDEFGHJK'])
        ->assertStatus(405);
});

it('ya no enlaza la descarga directa del APK de este servidor', function () {
    config()->set('despacho.terreno_version_vigente', 99901);
    config()->set('despacho.terreno_descarga_solo_inscritos', false);

    expect(($this->pantalla)())->not->toContain('/api/terreno/');
});

/*
 * El correo de contacto: secundario y opcional. Lo define un administrador en
 * el panel; la configuración sólo vale como valor inicial y nace vacía.
 */
it('la configuración ya no trae un correo de contacto inventado', function () {
    expect((string) file_get_contents(config_path('despacho.php')))
        ->not->toContain('seguridadpublica@municipalidadgraneros.cl')
        ->toContain("'terreno_correo_solicitud'")
        ->toContain("'terreno_url_instalacion'");
});

it('el ejemplo de entorno documenta las dos variables y tampoco trae el correo inventado', function () {
    $ejemplo = (string) file_get_contents(base_path('.env.example'));

    expect($ejemplo)->not->toContain('seguridadpublica@municipalidadgraneros.cl')
        ->toContain('TERRENO_URL_INSTALACION')
        ->toContain('TERRENO_CORREO_SOLICITUD');
});

it('sin correo definido no hay enlace de correo y lo dice con texto', function () {
    $html = ($this->pantalla)();

    expect($html)->not->toContain('mailto:')
        ->and($html)->toContain('¿No tienes código?')
        ->and($html)->toContain('Pídelo al administrador de dispositivos')
        ->and($html)->toContain('Pide la aplicación a tu jefatura');
});

it('sin ajuste guardado, el correo de la configuración vale como valor inicial', function () {
    config()->set('despacho.terreno_correo_solicitud', 'inicial@seguridad.test');

    $html = ($this->pantalla)();

    expect($html)->toContain('href="mailto:inicial@seguridad.test?subject=')
        ->and($html)->toContain('Escribir al administrador de dispositivos')
        ->and($html)->not->toContain('Pide la aplicación a tu jefatura')
        ->and($html)->not->toContain('Rosa%20Patrullera')
        ->and($html)->not->toContain('rosa.patrullera');
});

it('el correo guardado en el panel manda sobre la configuración', function () {
    config()->set('despacho.terreno_correo_solicitud', 'inicial@seguridad.test');
    app(AjustesDeTerreno::class)->guardarCorreoDeSolicitud('dispositivos@seguridad.test', $this->admin);

    $html = ($this->pantalla)();

    expect($html)->toContain('href="mailto:dispositivos@seguridad.test?subject=')
        ->and($html)->not->toContain('inicial@seguridad.test');
});

it('si el administrador lo deja vacío, no hay enlace aunque la configuración traiga uno', function () {
    config()->set('despacho.terreno_correo_solicitud', 'inicial@seguridad.test');
    app(AjustesDeTerreno::class)->guardarCorreoDeSolicitud(null, $this->admin);

    $html = ($this->pantalla)();

    expect($html)->not->toContain('mailto:')
        ->and($html)->not->toContain('inicial@seguridad.test')
        ->and($html)->toContain('Pide la aplicación a tu jefatura');
});

it('el cambio hecho en el panel se ve en la petición siguiente (la caché se invalida al guardar)', function () {
    $ajustes = app(AjustesDeTerreno::class);
    $ajustes->guardarCorreoDeSolicitud('primero@seguridad.test', $this->admin);

    expect(($this->pantalla)())->toContain('mailto:primero@seguridad.test?subject=');

    $ajustes->guardarCorreoDeSolicitud('segundo@seguridad.test', $this->admin);

    $html = ($this->pantalla)();

    expect($html)->toContain('mailto:segundo@seguridad.test?subject=')
        ->and($html)->not->toContain('primero@seguridad.test');
});

it('la dirección va codificada dentro del mailto', function () {
    app(AjustesDeTerreno::class)->guardarCorreoDeSolicitud('central+terreno@seguridad.test', $this->admin);

    expect(($this->pantalla)())->toContain('href="mailto:central%2Bterreno@seguridad.test?subject=');
});

it('un valor que abriría campos o cabeceras en el mailto nunca se enlaza', function (string $sucio) {
    // Por la configuración…
    config()->set('despacho.terreno_correo_solicitud', $sucio);

    expect(($this->pantalla)())->not->toContain('mailto:');

    // …y escrito a mano en la tabla, saltándose el panel.
    DB::table('ajustes')->insert([
        'clave' => AjustesDeTerreno::CLAVE_CORREO_DE_SOLICITUD,
        'valor' => $sucio,
        'created_at' => now(),
        'updated_at' => now(),
    ]);

    $html = ($this->pantalla)();

    expect($html)->not->toContain('mailto:')
        ->and($html)->toContain('Pide la aplicación a tu jefatura');
})->with([
    'salto de línea' => ["dispositivos@seguridad.test\nBcc: otro@seguridad.test"],
    'asunto propio' => ['dispositivos@seguridad.test?subject=Otro'],
    'copia oculta' => ['dispositivos@seguridad.test&bcc=otro@seguridad.test'],
    'no es un correo' => ['esto no es un correo'],
]);

it('quien no aterriza en la pantalla es enviado a su propio aterrizaje', function (string $rol, string $destino) {
    $usuario = User::factory()->create();
    $usuario->assignRole($rol);

    ($this->conSegundoFactor)($usuario)->get('/app-de-terreno')->assertRedirect($destino);
})->with([
    'operador' => [Roles::OPERADOR, '/consola/sala'],
    'supervisor' => [Roles::SUPERVISOR, '/consola/sala'],
    'jefatura' => [Roles::JEFATURA, '/admin'],
    'administrador' => [Roles::ADMINISTRADOR, '/admin'],
]);

it('una cuenta sin ningún rol tampoco ve la pantalla', function () {
    $usuario = User::factory()->create();

    ($this->conSegundoFactor)($usuario)->get('/app-de-terreno')->assertRedirect('/');
});

it('el patrullero aterriza en su pantalla', function () {
    expect(User::INICIO_DEL_PATRULLERO)->toBe('/app-de-terreno')
        ->and($this->patrullero->homePath())->toBe('/app-de-terreno');

    $this->post('/login', ['email' => $this->patrullero->email, 'password' => 'password'])
        ->assertRedirect('/app-de-terreno');

    $this->get('/dashboard')->assertRedirect(route('mfa.verify'));
});

/*
 * Defensa: hoy el formulario ya no deja combinar patrullero con otro rol
 * (PatrulleroEsRolExcluyenteTest), pero el dato puede aparecer por otro camino
 * (una consulta a mano, un sembrador). Si la cuenta puede entrar al panel, gana
 * el panel: nunca más un aterrizaje que la deje dando vueltas.
 */
it('si un patrullero además puede entrar al panel, gana el panel', function (string $otro, string $destino) {
    $this->patrullero->assignRole($otro);
    $cuenta = $this->patrullero->fresh();

    expect($cuenta->homePath())->toBe($destino);

    ($this->conSegundoFactor)($cuenta)->get('/app-de-terreno')->assertRedirect($destino);
    ($this->conSegundoFactor)($cuenta)->get('/dashboard')->assertRedirect($destino);
})->with([
    'administrador' => [Roles::ADMINISTRADOR, '/admin'],
    'operador' => [Roles::OPERADOR, '/consola/sala'],
    'supervisor' => [Roles::SUPERVISOR, '/consola/sala'],
    'jefatura' => [Roles::JEFATURA, '/admin'],
]);

it('la portada sigue siendo pública y no depende de la sesión', function () {
    $this->get('/')->assertOk();
    ($this->conSegundoFactor)($this->patrullero)->get('/')->assertOk();
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PantallaDelPatrulleroEnLaWebTest.php'
```

Esperado: fallan el título nuevo, el enlace de instalación, los casos del correo y el de la descarga directa; los de sesión, segundo factor y aterrizaje ya pasan. `verificar.sh` sale 0.

**Paso 3 — `config/despacho.php`.** Reemplazar el bloque que dejó el plan de roles (el comentario que empieza con «A qué casilla escribe un patrullero que no tiene la app de terreno» y la línea `'terreno_correo_solicitud' => env('TERRENO_CORREO_SOLICITUD') ?: 'seguridadpublica@municipalidadgraneros.cl',`) por:

```php
    /*
     * La página pública donde el patrullero canjea su código de inscripción y
     * baja la app: `/instalar` del sistema de dispositivos
     * (dispositivos-graneros). El código lo emite allá el administrador de
     * dispositivos; este sistema sólo enlaza esa página desde la pantalla web
     * del patrullero (`/app-de-terreno`, AppDeTerrenoController) y nunca recibe
     * el código. `?:` y no un segundo argumento de env(): con la variable
     * declarada en blanco vale la dirección por omisión. Sólo se enlaza si es
     * https de municipalidadgraneros.cl o un subdominio.
     */
    'terreno_url_instalacion' => env('TERRENO_URL_INSTALACION') ?: 'https://dispositivos.municipalidadgraneros.cl/instalar',

    /*
     * Valor INICIAL del correo de contacto que la pantalla web del patrullero
     * ofrece a quien no tiene código. Vacío por omisión. Lo que manda es lo
     * que un administrador guarda en el panel («Interruptores del sistema» →
     * «Ajustes de la app de terreno», AjustesDeTerreno): esto sólo vale
     * mientras nadie lo haya ajustado. Vacío = la pantalla no ofrece correo.
     */
    'terreno_correo_solicitud' => (string) env('TERRENO_CORREO_SOLICITUD', ''),
```

**Paso 4 — `.env.example`.** Reemplazar las cuatro líneas que dejó el plan de roles (desde `# Casilla a la que escribe un patrullero que no tiene la app` hasta `# TERRENO_CORREO_SOLICITUD=seguridadpublica@municipalidadgraneros.cl`, inclusive) por:

```
# Página pública donde el patrullero canjea su código de inscripción y baja la app
# (/instalar del sistema de dispositivos). La enlaza /app-de-terreno. Sólo se acepta
# https de municipalidadgraneros.cl o un subdominio. Por omisión:
# https://dispositivos.municipalidadgraneros.cl/instalar
# TERRENO_URL_INSTALACION=https://dispositivos.municipalidadgraneros.cl/instalar
#
# Valor INICIAL del correo de contacto que /app-de-terreno ofrece a quien no tiene
# código. Vacío por omisión. Lo que manda es lo que un administrador guarda en el panel
# («Interruptores del sistema» → «Ajustes de la app de terreno»). El sistema no envía
# ese correo: abre el programa de correo de la persona.
# TERRENO_CORREO_SOLICITUD=
```

**Paso 5 — reemplazar `app/Http/Controllers/AppDeTerrenoController.php` entero por:**

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use App\Models\User;
use App\Support\Terreno\AjustesDeTerreno;
use Illuminate\Contracts\View\View;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

/**
 * La pantalla web del patrullero (`/app-de-terreno`).
 *
 * El patrullero no tiene pantallas de trabajo en la web: opera desde la app de
 * terreno (APK). Acá se le dice eso y se le ofrece el camino que YA EXISTE para
 * instalarla (decisión del dueño, 2026-11-17: «que el administrador de
 * dispositivos le pase el código»):
 *
 * - «Instalar la aplicación con tu código»: un ENLACE a la página pública de
 *   instalación del sistema de dispositivos (`dispositivos-graneros`,
 *   `/instalar`). El código de inscripción lo emite allá el administrador de
 *   dispositivos, y allá se escribe, se verifica (con su límite de intentos y
 *   la misma respuesta para inexistente, vencido o usado) y se baja el APK.
 *   Este sistema NO recibe, valida ni guarda códigos: no hay formulario ni
 *   endpoint propio, y por lo tanto no hay oráculo de códigos acá. La dirección
 *   sale de `despacho.terreno_url_instalacion`, nunca de la vista ni de la
 *   petición.
 * - «¿No tienes código?»: pedirlo al administrador de dispositivos. Si un
 *   administrador definió un correo de contacto en el panel
 *   (`AjustesDeTerreno`), se ofrece un `mailto:`; si no, un texto.
 * - Cerrar la sesión.
 *
 * Ya no ofrece la descarga directa del APK de este servidor: los endpoints
 * `/api/terreno/*` no cambian, sólo dejan de enlazarse desde acá.
 *
 * La ruta ya exige sesión y segundo factor (`auth` + `mfa`, routes/web.php).
 * Acá se decide QUIÉN la ve: sólo la cuenta que aterriza en ella
 * (`User::homePath()`). A las demás se las manda a su propio aterrizaje.
 *
 * Datos personales: sólo el nombre de quien entró. Ni el correo ni el rol
 * viajan al HTML, y ni el enlace de instalación ni el `mailto:` llevan nada de
 * la persona (Ley 21.719).
 */
final class AppDeTerrenoController extends Controller
{
    /** El único dominio al que esta pantalla enlaza para instalar la app. */
    private const DOMINIO_MUNICIPAL = 'municipalidadgraneros.cl';

    public function __invoke(Request $request, AjustesDeTerreno $ajustes): View|RedirectResponse
    {
        $usuario = $request->user();

        abort_unless($usuario instanceof User, 403);

        if ($usuario->homePath() !== User::INICIO_DEL_PATRULLERO) {
            return redirect($usuario->homePath());
        }

        $correo = $ajustes->correoDeSolicitud();

        return view('auth.app-de-terreno', [
            'nombre' => $usuario->name,
            'urlDeInstalacion' => $this->urlDeInstalacion(),
            'correoDeContacto' => $correo,
            'enlaceDeCorreo' => $correo === null ? null : AjustesDeTerreno::enlaceDeCorreo($correo),
        ]);
    }

    /**
     * La página pública donde se canjea el código de inscripción, o null si lo
     * configurado no es una dirección `https://` del dominio municipal (o un
     * subdominio), sin usuario, sin puerto y sin parámetros: una configuración
     * mal escrita no puede mandar al patrullero a otro sitio.
     */
    private function urlDeInstalacion(): ?string
    {
        $url = config('despacho.terreno_url_instalacion');

        if (! is_string($url) || $url === '' || preg_match('/[\s\x00-\x1F\x7F"\'<>\\\\]/', $url) === 1) {
            return null;
        }

        $partes = parse_url($url);

        if (! is_array($partes)
            || ($partes['scheme'] ?? '') !== 'https'
            || isset($partes['user'])
            || isset($partes['port'])
            || isset($partes['query'])
            || isset($partes['fragment'])) {
            return null;
        }

        $host = strtolower((string) ($partes['host'] ?? ''));

        return $host === self::DOMINIO_MUNICIPAL || str_ends_with($host, '.'.self::DOMINIO_MUNICIPAL)
            ? $url
            : null;
    }
}
```

**Paso 6 — reemplazar `resources/views/auth/app-de-terreno.blade.php` entero por:**

```blade
@extends('auth.layout')

@section('title', 'Aplicación de terreno')

@section('content')
    {{-- La pantalla del patrullero en la web (AppDeTerrenoController). Un solo
         h1; los h2 ordenan lo que puede hacer acá. El único dato personal es el
         nombre. El código de inscripción NO se escribe en esta página: se
         canjea en la página de instalación del sistema de dispositivos. --}}
    <h1 class="titulo">Tu cuenta opera desde la aplicación de terreno</h1>

    <p class="texto">
        Hola, {{ $nombre }}. Las cuentas de patrullero no tienen pantallas en este sitio:
        tu turno, tus incidentes y el botón de pánico están en la aplicación
        «Terreno Graneros» de tu teléfono.
    </p>

    <h2 class="subtitulo">Si ya la tienes instalada</h2>
    <p class="texto">
        Ábrela desde el ícono «Terreno Graneros» de tu teléfono e ingresa con este
        mismo correo y contraseña.
    </p>

    <h2 class="subtitulo">Si no la tienes</h2>
    <p class="texto">
        La aplicación se instala con un código de inscripción que te entrega el
        administrador de dispositivos. Sirve para un solo teléfono y vence pronto.
    </p>
    @if ($urlDeInstalacion !== null)
        <a class="btn-enlace" href="{{ $urlDeInstalacion }}" rel="noopener noreferrer">
            Instalar la aplicación con tu código
        </a>
        <p class="texto suave">
            Se abre la página de instalación de la Municipalidad: ahí escribes tu
            código y descargas la aplicación. Ábrela en el teléfono donde la vas a instalar.
        </p>
    @else
        <p class="texto">
            Junto con el código, el administrador de dispositivos te da el enlace
            o el código QR de la página de instalación.
        </p>
    @endif

    <h2 class="subtitulo">¿No tienes código?</h2>
    <p class="texto">Pídelo al administrador de dispositivos.</p>
    @if ($correoDeContacto !== null)
        <a class="btn-enlace borde" href="{{ $enlaceDeCorreo }}">
            Escribir al administrador de dispositivos
        </a>
        <p class="texto suave">
            Se abre tu correo con un mensaje para {{ $correoDeContacto }}.
        </p>
    @else
        <p class="texto">Pide la aplicación a tu jefatura.</p>
    @endif

    {{-- Cerrar sesión cambia estado: formulario POST con su testigo CSRF, nunca
         un enlace. --}}
    <form class="cierre" method="POST" action="{{ route('salir') }}">
        @csrf
        <button type="submit" class="btn-secundario">Cerrar sesión</button>
    </form>
@endsection
```

**Paso 7 — documentación.**

En `CHANGELOG.md`, sección `## [Sin publicar]` → `### Agregado`: reemplazar el punto completo que empieza con `- **El patrullero que inicia sesión en la web ve una pantalla propia (`/app-de-terreno`)**` por estos dos:

```markdown
- **El patrullero que inicia sesión en la web ve una pantalla propia (`/app-de-terreno`)** en vez de la portada pública, que no le decía nada y le ofrecía volver a ingresar. La pantalla le dice que su cuenta opera desde la aplicación «Terreno Graneros» y lo lleva a instalarla con su código de inscripción: un enlace a la página pública de instalación del sistema de dispositivos, donde escribe el código que le entrega el administrador de dispositivos. Este sistema no recibe ni valida códigos. Si no tiene código, se le indica pedirlo al administrador de dispositivos, con un correo de contacto si hay uno definido. Exige sesión y segundo factor. **Al desplegar:** revisar `TERRENO_URL_INSTALACION` (por omisión `https://dispositivos.municipalidadgraneros.cl/instalar`). Candado: `tests/Feature/PantallaDelPatrulleroEnLaWebTest.php`.

- **El correo de contacto de la app de terreno se cambia desde el panel**, sin desplegar: «Interruptores del sistema» → «Ajustes de la app de terreno», sólo para el administrador. Nace vacío (ya no hay una dirección por omisión): mientras esté vacío, la pantalla del patrullero dice «Pide la aplicación a tu jefatura». `TERRENO_CORREO_SOLICITUD` queda sólo como valor inicial. Cada cambio queda en el registro de actividad. **Al desplegar:** aplicar `docs/migraciones/2026-11-17-crear-ajustes.sql.txt` (tabla `ajustes`); sin la tabla la pantalla funciona con el valor inicial, pero el panel no puede guardar. Candados: `tests/Feature/AjustesDeTerrenoTest.php`, `tests/Feature/AjusteDelCorreoDeTerrenoEnElPanelTest.php`.
```

En `CLAUDE.md`, reemplazar el fragmento que dejó el plan de roles:

```
  aterriza en `/app-de-terreno` (`AppDeTerrenoController`, Blade sin JavaScript, tras `auth` + `mfa`): le dice
  que opera desde la app y le ofrece bajarla (sólo con la descarga pública abierta), pedirla por correo y salir.
```

por:

```
  aterriza en `/app-de-terreno` (`AppDeTerrenoController`, Blade sobre `auth.layout`, tras `auth` + `mfa`): le dice
  que opera desde la app y lo lleva a instalarla con su código de inscripción, que se canjea en `/instalar` de
  dispositivos-graneros (`despacho.terreno_url_instalacion`; acá no se reciben códigos). El correo de contacto es
  opcional y lo ajusta el administrador en el panel (`AjustesDeTerreno`, tabla `ajustes`).
```

**Paso 8 — verde:**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PantallaDelPatrulleroEnLaWebTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AjustesDeTerrenoTest.php tests/Feature/AjusteDelCorreoDeTerrenoEnElPanelTest.php tests/Feature/PatrulleroAterrizaFueraDeTerrenoTest.php tests/Feature/Consola/AterrizajePorRolTest.php tests/Feature/Sitio/RedirectPorRolAlIngresarTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php tests/Feature/ConfiguracionDeProduccionTest.php tests/Feature/SinCacheParaAutenticadosTest.php tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/AppDeTerrenoController.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 3 'php -l config/despacho.php'
```

Esperado: los cinco con `exit=0` (26 declaraciones en el archivo de la pantalla).

**Paso 9 — commit:**

```bash
git commit --only -- tests/Feature/PantallaDelPatrulleroEnLaWebTest.php app/Http/Controllers/AppDeTerrenoController.php resources/views/auth/app-de-terreno.blade.php config/despacho.php .env.example CHANGELOG.md CLAUDE.md -m "feat(patrullero): la pantalla web lleva a instalar la app con el código de inscripción"
```

**Aceptación:**

- La pantalla muestra, en orden: el título, el enlace «Instalar la aplicación con tu código» (dirección de la configuración), «¿No tienes código?» y el cierre de sesión.
- Una dirección de instalación que no es `https` del dominio municipal no se enlaza.
- No hay campo de código ni ruta que acepte envíos; tampoco enlaces a `/api/terreno/`.
- Con correo guardado en el panel hay `mailto:` a ese correo; vacío, no hay enlace y se lee «Pide la aplicación a tu jefatura». Un valor sucio (por configuración o escrito a mano en la tabla) nunca llega a un `mailto:`.
- Sin sesión o sin segundo factor la pantalla no se ve.

## Tarea 4: las pantallas de acceso nacen en oscuro y ofrecen pasar a claro

**Archivos:**

- Nuevo: `tests/Feature/TemaDeLasPantallasDeAccesoTest.php`
- Modificar: `tests/js/contraste-de-los-accesos.test.js`
- Modificar: `resources/views/auth/layout.blade.php`
- Modificar (documentación): `CHANGELOG.md`, `CLAUDE.md`

**Contrato:**

- `<html lang="es" data-tema="oscuro">`. Tema claro = `data-tema="claro"` en la raíz.
- Preferencia por dispositivo en `localStorage['acceso.tema']` (`claro` u `oscuro`), siempre dentro de `try/catch`. Sin cookie. Sin JavaScript, sin almacenamiento o con cualquier otro valor: oscuro.
- Dos guiones en línea, los dos con `@cspNonce`, y ninguno más en el layout:
  - en el encabezado, ANTES del `<style>`: si la preferencia es `claro`, pone el atributo (sin parpadeo);
  - al final del cuerpo: muestra el conmutador, lo conecta y mantiene `aria-pressed`.
- Conmutador: `<button type="button" id="tema-boton" aria-pressed="…">` con el nombre fijo «Tema claro», dentro de `<div class="tema" id="tema" hidden>`. 44 px de alto. El estado se ve en la posición de la perilla (no sólo en el color) y se anuncia con `aria-pressed`. Se opera con Tab y Enter o Espacio (es un botón nativo). El foco usa el anillo de `button:focus-visible`.
- CSS: sólo se AGREGAN reglas al final del `<style>`, después del bloque que dejó el plan de roles. Ninguna regla existente cambia. Cada regla del tema claro lleva `:where(:root[data-tema="claro"])` para pesar lo mismo que la que reemplaza.
- No se instala nada: ni Alpine, ni Livewire, ni un archivo de guion.

**Paso 1 — el test de PHP, completo (crear `tests/Feature/TemaDeLasPantallasDeAccesoTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Testing\TestResponse;
use Muni\Mfa\Support\MarcaDeVerificacion;

uses(RefreshDatabase::class);

/*
 * Tema oscuro por defecto, con opción de claro, en las pantallas de acceso
 * (decisión del dueño, 2026-11-17).
 *
 * El conmutador vive en `auth.layout`, así que lo traen el ingreso, la
 * recuperación de contraseña y la pantalla del patrullero. La preferencia se
 * recuerda por dispositivo en `localStorage['acceso.tema']` (sin cookie) y un
 * guion mínimo en el encabezado la aplica antes del primer pintado. Los dos
 * guiones van con el nonce de la petición: la política sigue sin
 * 'unsafe-inline' para guiones.
 *
 * El contraste de los dos temas se mide en
 * `tests/js/contraste-de-los-accesos.test.js`. Acá se cobra el HTML.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('muni-mfa.enabled', true);

    $this->abrir = function (string $ruta): TestResponse {
        if ($ruta !== '/app-de-terreno') {
            return $this->get($ruta)->assertOk();
        }

        $patrullero = User::factory()->create();
        $patrullero->assignRole(Roles::PATRULLERO);

        return $this->actingAs($patrullero)
            ->withSession([MarcaDeVerificacion::CLAVE => (string) $patrullero->id])
            ->get($ruta)
            ->assertOk();
    };
});

dataset('pantallas de acceso', [
    'ingreso' => ['/login'],
    'recuperar contraseña' => ['/olvide-contrasena'],
    'pantalla del patrullero' => ['/app-de-terreno'],
]);

/** El valor de `script-src` de la política de la respuesta. */
function guionesPermitidosEnElAcceso(TestResponse $respuesta): string
{
    preg_match('/script-src ([^;]+)/', (string) $respuesta->headers->get('Content-Security-Policy'), $directiva);

    return $directiva[1] ?? '';
}

it('nace en oscuro: la raíz lo declara sin esperar a ningún guion', function (string $ruta) {
    $html = (string) ($this->abrir)($ruta)->getContent();

    expect($html)->toContain('<html lang="es" data-tema="oscuro">')
        ->and($html)->toContain('html{color-scheme:dark}')
        ->and($html)->toContain(':root[data-tema="claro"]{color-scheme:light;');
})->with('pantallas de acceso');

it('trae el conmutador con su nombre accesible y su estado', function (string $ruta) {
    $html = (string) ($this->abrir)($ruta)->getContent();

    preg_match('#<button\b([^>]*)\bid="tema-boton"([^>]*)>(.*?)</button>#s', $html, $boton);

    expect($boton)->not->toBeEmpty('La pantalla no trae el conmutador de tema.');

    $atributos = $boton[1].' '.$boton[2];

    expect($atributos)->toContain('type="button"')
        ->and($atributos)->toContain('aria-pressed="false"')
        ->and(trim((string) preg_replace('/\s+/', ' ', strip_tags($boton[3]))))->toBe('Tema claro')
        ->and($boton[3])->toContain('aria-hidden="true"');
})->with('pantallas de acceso');

it('sin JavaScript el conmutador no aparece y la pantalla queda en oscuro', function (string $ruta) {
    $html = (string) ($this->abrir)($ruta)->getContent();

    expect($html)->toMatch('#<div class="tema" id="tema" hidden>#')
        ->and($html)->toContain('.tema[hidden]{display:none}');
})->with('pantallas de acceso');

it('todos los guiones de la pantalla llevan el nonce de la petición', function (string $ruta) {
    $respuesta = ($this->abrir)($ruta);
    $html = (string) $respuesta->getContent();

    preg_match("/'nonce-([^']+)'/", guionesPermitidosEnElAcceso($respuesta), $nonce);
    expect($nonce)->not->toBeEmpty('La política no declara un nonce para los guiones.');

    preg_match_all('/<script\b([^>]*)>/i', $html, $guiones);

    expect(count($guiones[1]))->toBeGreaterThanOrEqual(2);

    foreach ($guiones[1] as $atributos) {
        expect($atributos)->toContain('nonce="'.$nonce[1].'"');
    }
})->with('pantallas de acceso');

it('la política sigue sin unsafe-inline para guiones y la pantalla no usa manejadores en línea', function (string $ruta) {
    $respuesta = ($this->abrir)($ruta);
    $html = (string) $respuesta->getContent();

    expect(guionesPermitidosEnElAcceso($respuesta))->not->toContain('unsafe-inline')
        ->and(guionesPermitidosEnElAcceso($respuesta))->not->toContain('unsafe-eval')
        ->and(preg_match('/<[a-z][^>]*\son[a-z]+\s*=/i', $html))->toBe(0)
        ->and($html)->not->toContain('javascript:');
})->with('pantallas de acceso');

it('el tema se aplica antes de pintar: el guion va en el encabezado, antes de la hoja de estilo', function (string $ruta) {
    $html = (string) ($this->abrir)($ruta)->getContent();

    $guion = strpos($html, "localStorage.getItem('acceso.tema')");
    $estilo = strpos($html, '<style>');
    $cuerpo = strpos($html, '<body');

    expect($guion)->not->toBeFalse()
        ->and($estilo)->not->toBeFalse()
        ->and($guion)->toBeLessThan($estilo)
        ->and($guion)->toBeLessThan($cuerpo);
})->with('pantallas de acceso');

it('la preferencia se guarda en localStorage con try/catch, y sólo acepta claro u oscuro', function () {
    $layout = (string) file_get_contents(resource_path('views/auth/layout.blade.php'));

    expect($layout)->toContain("try{if(localStorage.getItem('acceso.tema')==='claro')")
        ->and($layout)->toContain("try{localStorage.setItem('acceso.tema',")
        ->and(substr_count($layout, 'catch(e){}'))->toBeGreaterThanOrEqual(2)
        ->and(substr_count($layout, '<script @cspNonce>'))->toBe(2)
        ->and(substr_count($layout, '<script'))->toBe(2);
});

it('no crea ninguna cookie para el tema', function (string $ruta) {
    $respuesta = ($this->abrir)($ruta);

    $cookies = array_map(fn ($cookie): string => $cookie->getName(), $respuesta->headers->getCookies());

    expect(array_values(array_filter($cookies, fn (string $nombre): bool => str_contains(strtolower($nombre), 'tema') || str_contains(strtolower($nombre), 'theme'))))->toBe([]);
})->with('pantallas de acceso');

it('no instala nada: el layout no trae Alpine, Livewire ni un archivo de guion propio', function () {
    $layout = (string) file_get_contents(resource_path('views/auth/layout.blade.php'));

    expect($layout)->not->toContain('x-data')
        ->and($layout)->not->toContain('@livewire')
        ->and($layout)->not->toContain('<script src')
        ->and(preg_match('/@vite\(\[[^\]]*\.(js|ts|tsx)/', $layout))->toBe(0);
});

it('el conmutador respeta el movimiento reducido y mide 44 px', function () {
    $layout = (string) file_get_contents(resource_path('views/auth/layout.blade.php'));

    expect($layout)->toContain('@media (prefers-reduced-motion:reduce){.tema-perilla::after{transition:none}}')
        ->and($layout)->toMatch('/\.tema-boton\{[^}]*min-height:44px/');
});
```

**Paso 2 — el test de contraste (`tests/js/contraste-de-los-accesos.test.js`).** Este archivo no lo toca el plan de roles: el diff es contra `b655c70c`. Son tres cambios: `tokens()` acepta un selector, `fondoDePagina()` acepta un selector, y un bloque nuevo al final que mide los dos temas.

```diff
--- a/tests/js/contraste-de-los-accesos.test.js
+++ b/tests/js/contraste-de-los-accesos.test.js
@@ -57,9 +57,12 @@
     return bloque[1];
 };
 
-/** Los tokens del `:root`, como mapa `--nombre` → valor. */
-const tokens = (css) => {
-    const raiz = css.match(/:root\s*\{([^}]*)\}/);
+/** Escapa un selector para usarlo dentro de una expresión regular. */
+const escapar = (selector) => selector.replace(/[.*+?^${}()|[\]\\/]/g, '\\$&');
+
+/** Los tokens de una regla de raíz (`:root` por defecto), como mapa `--nombre` → valor. */
+const tokens = (css, selector = ':root') => {
+    const raiz = css.match(new RegExp(`${escapar(selector)}\\s*\\{([^}]*)\\}`));
     const mapa = {};
 
     if (!raiz) {
@@ -158,8 +161,8 @@
 };
 
 /** El fondo de la página: el extremo más oscuro del degradado (peor caso). */
-const fondoDePagina = (css) => {
-    const cuerpo = regla(css, 'body');
+const fondoDePagina = (css, selector = 'body') => {
+    const cuerpo = regla(css, selector);
     const fondo = (cuerpo.match(/background:\s*([^;}]+)/) ?? [])[1] ?? '';
     const colores = fondo.match(/#[0-9a-f]{6}/gi) ?? [];
 
@@ -292,3 +295,132 @@
         );
     });
 });
+
+/*
+ * Los DOS temas de las pantallas de acceso (ingreso, recuperación de contraseña
+ * y la pantalla del patrullero), medidos con los tokens reales de la hoja.
+ *
+ * El oscuro es el de siempre y el que sale por defecto. El claro se activa con
+ * `data-tema="claro"` en la raíz: redefine los tokens y trae una regla
+ * `:where(:root[data-tema="claro"]) …` por cada color que la hoja escribe a
+ * mano. Acá se mide que, en los dos, el texto llegue a 4,5:1 (WCAG 1.4.3) y
+ * los bordes y anillos de foco a 3:1 (1.4.11): un token que el tema claro
+ * olvide redefinir deja texto claro sobre tarjeta blanca, y eso no lo ve nadie
+ * que pruebe solo en oscuro.
+ */
+const CLARO = ':where(:root[data-tema="claro"]) ';
+
+const TEMAS = [
+    { nombre: 'oscuro (por defecto)', prefijo: '', raiz: null },
+    { nombre: 'claro', prefijo: CLARO, raiz: ':root[data-tema="claro"]' },
+];
+
+/** La hoja sin las reglas del tema claro: lo que pinta el tema oscuro. */
+const sinTemaClaro = (css) => css.replace(/:where\(:root\[data-tema="claro"\]\) [^{]*\{[^}]*\}/g, '');
+
+/** El valor de una propiedad: primero la regla del tema, después la de base. */
+const valorDe = (css, tema, selector, propiedad) => {
+    const patron = new RegExp(`(?:^|;)\\s*${propiedad}:\\s*([^;}]+)`);
+    const deBase = reglasDe(sinTemaClaro(css), selector);
+    const cuerpos = tema.prefijo === '' ? deBase : [...reglasDe(css, `${tema.prefijo}${selector}`), ...deBase];
+
+    for (const cuerpo of cuerpos) {
+        const encontrado = cuerpo.match(patron);
+
+        if (encontrado) {
+            return encontrado[1].trim();
+        }
+    }
+
+    return null;
+};
+
+describe('los dos temas del acceso: texto 4,5:1 y controles 3:1 (WCAG 2.2, 1.4.3 y 1.4.11)', () => {
+    const css = hoja('resources/views/auth/layout.blade.php');
+    const base = tokens(css);
+
+    it('el tema claro redefine todos los tokens de color del oscuro', () => {
+        const claro = tokens(css, ':root[data-tema="claro"]');
+
+        for (const token of ['--brand-color', '--brand-hover', '--texto', '--gris', '--borde', '--borde-control', '--rojo', '--verde']) {
+            assert.ok(base[token], `la hoja ya no declara ${token}`);
+            assert.ok(claro[token], `el tema claro no redefine ${token}`);
+            assert.notEqual(claro[token], base[token], `el tema claro deja ${token} igual que en oscuro`);
+        }
+    });
+
+    for (const tema of TEMAS) {
+        describe(`tema ${tema.nombre}`, () => {
+            const mapa = tema.raiz === null ? base : { ...base, ...tokens(css, tema.raiz) };
+            const color = (selector, propiedad) => {
+                const valor = valorDe(css, tema, selector, propiedad);
+
+                assert.ok(valor, `${selector} no declara ${propiedad} en el tema ${tema.nombre}`);
+
+                return resolver(valor, mapa);
+            };
+            const pagina = fondoDePagina(css, `${tema.prefijo}body`);
+            const tarjeta = componer(color('.card', 'background'), pagina);
+            const campo = componer(color('input', 'background'), tarjeta);
+            const medir = (nombre, delante, fondo, minimo) => {
+                const razon = contraste(componer(delante, fondo), fondo);
+
+                assert.ok(razon >= minimo, `${nombre} mide ${dosDecimales(razon)}:1 y necesita ${minimo}:1`);
+            };
+
+            it('el texto principal y el secundario se leen sobre la tarjeta y sobre el campo', () => {
+                medir('el texto sobre la tarjeta', mapa['--texto'], tarjeta, 4.5);
+                medir('el texto sobre el campo', mapa['--texto'], campo, 4.5);
+                medir('el texto secundario sobre la tarjeta', mapa['--gris'], tarjeta, 4.5);
+                medir('el texto secundario sobre el campo', mapa['--gris'], campo, 4.5);
+            });
+
+            it('los enlaces (color de marca) se leen sobre la tarjeta', () => {
+                medir('el enlace sobre la tarjeta', mapa['--brand-color'], tarjeta, 4.5);
+            });
+
+            it('el texto del botón principal se lee en reposo y al pasar el puntero', () => {
+                medir('el botón en reposo', color('button', 'color'), mapa['--brand-color'], 4.5);
+                medir('el botón al pasar el puntero', color('button', 'color'), mapa['--brand-hover'], 4.5);
+                medir('el enlace-botón en reposo', color('.btn-enlace', 'color'), mapa['--brand-color'], 4.5);
+                medir('el enlace-botón al pasar el puntero', color('.btn-enlace', 'color'), mapa['--brand-hover'], 4.5);
+            });
+
+            it('los avisos de error, de éxito y el simulador se leen sobre su propio fondo', () => {
+                for (const selector of ['.err', '.ok', '.simulador']) {
+                    const fondo = componer(color(selector, 'background'), tarjeta);
+
+                    medir(`el texto de ${selector}`, color(selector, 'color'), fondo, 4.5);
+                }
+            });
+
+            it('el borde de los controles y los anillos de foco se ven (3:1) y son opacos', () => {
+                const anilloDelCampo = (valorDe(css, tema, 'input:focus', 'box-shadow') ?? '').split(/\s+/).pop();
+                const contorno = valorDe(css, tema, 'button:focus-visible', 'outline-color')
+                    ?? (valorDe(css, tema, 'button:focus-visible', 'outline') ?? '').split(/\s+/).pop();
+                const contornoDelEnlace = valorDe(css, tema, '.btn-enlace:focus-visible', 'outline-color')
+                    ?? (valorDe(css, tema, '.btn-enlace:focus-visible', 'outline') ?? '').split(/\s+/).pop();
+
+                for (const [nombre, valor] of [
+                    ['el borde de los controles', mapa['--borde-control']],
+                    ['el anillo de foco del campo', resolver(anilloDelCampo, mapa)],
+                    ['el anillo de foco del botón', resolver(contorno, mapa)],
+                    ['el anillo de foco del enlace-botón', resolver(contornoDelEnlace, mapa)],
+                    ['la perilla del conmutador de tema', mapa['--texto']],
+                ]) {
+                    assert.equal(aRgba(valor)[3], 1, `${nombre} es ${valor}: con alfa su color depende del fondo`);
+                    medir(`${nombre} contra la tarjeta`, valor, tarjeta, 3);
+                }
+
+                medir('el borde de los controles contra el campo', mapa['--borde-control'], campo, 3);
+                medir('el anillo de foco del campo contra el campo', resolver(anilloDelCampo, mapa), campo, 3);
+            });
+        });
+    }
+
+    it('el conmutador de tema mide 44 px de alto y no anima con movimiento reducido', () => {
+        assert.match(regla(css, '.tema-boton'), /min-height:44px/);
+        assert.match(css, /@media \(prefers-reduced-motion:reduce\)\{\.tema-perilla::after\{transition:none\}\}/);
+        assert.match(regla(css, '.tema[hidden]'), /display:none/);
+    });
+});
```

**Paso 3 — rojo (antes de tocar el layout):**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TemaDeLasPantallasDeAccesoTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 4 --rojo 'node --test tests/js/contraste-de-los-accesos.test.js'
```

Esperado: el de PHP falla entero (no hay `data-tema`, ni conmutador, ni guiones); el de JS falla en el bloque nuevo («el tema claro no redefine --brand-color», «el body no declara un fondo que se pueda medir») y conserva en verde los diez casos de antes. `verificar.sh` sale 0 las dos veces.

**Paso 4 — `resources/views/auth/layout.blade.php`.** Cinco cambios; nada más del archivo se toca.

4.1 — La raíz. Reemplazar `<html lang="es">` por:

```blade
<html lang="es" data-tema="oscuro">
```

4.2 — El guion del encabezado. Insertar justo DESPUÉS de la línea `<meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover">`:

```blade
    {{-- Tema antes del primer pintado. La pantalla nace en oscuro (`data-tema`
         de la raíz); si este dispositivo eligió claro, se cambia acá, antes de
         que cargue la hoja de estilo, para que no parpadee. La preferencia vive
         en `localStorage['acceso.tema']` (por dispositivo, sin cookie); con el
         almacenamiento bloqueado o sin JavaScript queda en oscuro. Va con el
         nonce de la petición: la política no concede 'unsafe-inline' a guiones.
         Candado: tests/Feature/TemaDeLasPantallasDeAccesoTest.php --}}
    <script @cspNonce>try{if(localStorage.getItem('acceso.tema')==='claro')document.documentElement.setAttribute('data-tema','claro')}catch(e){}</script>
```

4.3 — Las reglas. Insertar al FINAL del `<style>`, después de la última línea del bloque del plan de roles (`      @media (prefers-reduced-motion:reduce){.btn-enlace{transition:none}}`) y antes de `    </style>`:

```css
      /* Tema claro de las pantallas de acceso (decisión del dueño, 2026-11-17:
         «oscuro por defecto, con opción de claro»). El tema oscuro es TODO lo de
         arriba, sin tocar. El claro se activa con `data-tema="claro"` en la raíz
         (lo pone el guion del encabezado desde `localStorage['acceso.tema']`) y
         son dos cosas: los mismos tokens con otros valores, y una regla por cada
         color que arriba va escrito a mano. Cada regla lleva `:where()` para
         pesar lo mismo que la que reemplaza: así gana por ir después y no le
         pasa por encima a `.btn-secundario` ni a `.salida button`.
         Medido en `tests/js/contraste-de-los-accesos.test.js` (los dos temas). */
      html{color-scheme:dark}
      :root[data-tema="claro"]{color-scheme:light;--brand-color:#00404c;--brand-hover:#0a5563;--texto:#0f172a;--gris:#44595f;--borde:rgba(0,64,76,0.18);--borde-control:#5f7b82;--rojo:#b91c1c;--verde:#166534}
      :where(:root[data-tema="claro"]) body{background:linear-gradient(135deg,#eef4f5,#dce8ea)}
      :where(:root[data-tema="claro"]) .card{background:#ffffff;box-shadow:0 12px 40px rgba(0,64,76,.12)}
      :where(:root[data-tema="claro"]) input{background:#f8fbfb}
      :where(:root[data-tema="claro"]) input:focus{box-shadow:0 0 0 3px #00404c}
      :where(:root[data-tema="claro"]) button{color:#ffffff}
      :where(:root[data-tema="claro"]) button:focus-visible{outline-color:#0f172a}
      :where(:root[data-tema="claro"]) .err{color:#991b1b}
      :where(:root[data-tema="claro"]) .btn-secundario:hover{border-color:#0f172a}
      :where(:root[data-tema="claro"]) .simulador{color:#92400e}
      :where(:root[data-tema="claro"]) .btn-enlace{color:#ffffff}
      :where(:root[data-tema="claro"]) .btn-enlace:focus-visible{outline-color:#0f172a}
      :where(:root[data-tema="claro"]) .btn-enlace.borde:hover{border-color:#0f172a}
      /* El conmutador de tema. Es un botón de alternancia (`aria-pressed`): su
         nombre no cambia («Tema claro») y el estado lo dicen el atributo y la
         posición de la perilla, no el color. 44 px de alto: se toca con el
         pulgar. Nace oculto (`hidden`): sin JavaScript no hay nada que conmutar
         y la pantalla queda en oscuro. */
      .tema{display:flex;justify-content:center;margin-top:18px}
      .tema[hidden]{display:none}
      .tema-boton{display:inline-flex;align-items:center;justify-content:center;gap:10px;width:auto;min-height:44px;padding:8px 14px;
        background:transparent;color:var(--texto);border:1.5px solid var(--borde-control);font-size:12.5px;font-weight:600}
      .tema-boton:hover{background:transparent;border-color:var(--texto)}
      .tema-perilla{position:relative;flex:none;width:34px;height:18px;border:1.5px solid var(--borde-control);border-radius:9px}
      .tema-perilla::after{content:"";position:absolute;top:2px;left:2px;width:11px;height:11px;border-radius:50%;background:var(--texto);transition:transform .15s}
      .tema-boton[aria-pressed="true"] .tema-perilla::after{transform:translateX(16px)}
      @media (prefers-reduced-motion:reduce){.tema-perilla::after{transition:none}}
```

4.4 — El conmutador. Insertar justo DESPUÉS de la línea `        @yield('content')`, dentro de la tarjeta:

```blade
        {{-- El conmutador de tema. Botón de alternancia: el nombre no cambia
             («Tema claro») y el estado va en `aria-pressed` y en la posición de
             la perilla. Nace oculto: lo muestra el guion de abajo, porque sin
             JavaScript no hay nada que conmutar. `type="button"`: no envía
             ningún formulario. --}}
        <div class="tema" id="tema" hidden>
            <button type="button" class="tema-boton" id="tema-boton" aria-pressed="false">
                <span class="tema-perilla" aria-hidden="true"></span>
                Tema claro
            </button>
        </div>
```

4.5 — El guion del conmutador. Insertar entre el `    </div>` que cierra la tarjeta y `</body>`:

```blade
    {{-- El conmutador: cambia `data-tema` en la raíz, lo recuerda en este
         dispositivo y anuncia el estado. Mismo nonce que el guion de arriba. --}}
    <script @cspNonce>
      (function(){var raiz=document.documentElement,caja=document.getElementById('tema'),boton=document.getElementById('tema-boton');if(!caja||!boton)return;
        function pintar(){boton.setAttribute('aria-pressed',raiz.getAttribute('data-tema')==='claro'?'true':'false')}
        boton.addEventListener('click',function(){var tema=raiz.getAttribute('data-tema')==='claro'?'oscuro':'claro';raiz.setAttribute('data-tema',tema);try{localStorage.setItem('acceso.tema',tema)}catch(e){}pintar()});
        pintar();caja.hidden=false})();
    </script>
```

**Paso 5 — documentación.**

En `CHANGELOG.md`, sección `## [Sin publicar]` → `### Agregado`, agregar al final de esa sección:

```markdown
- **Las pantallas de acceso (ingreso, recuperación de contraseña y la pantalla del patrullero) tienen tema claro.** Siguen naciendo en oscuro; un botón «Tema claro» al pie de la tarjeta cambia de tema y la elección se recuerda en ese dispositivo (sin cookie). El segundo factor es la pantalla del paquete `laravel-muni-mfa` y sigue su propia preferencia. Candados: `tests/Feature/TemaDeLasPantallasDeAccesoTest.php` y `tests/js/contraste-de-los-accesos.test.js` (contraste AA de los dos temas).
```

En `CLAUDE.md`, justo después del fragmento que dejó la Tarea 3 de este plan (el que termina en `(`AjustesDeTerreno`, tabla `ajustes`).`), agregar una línea en el mismo punto de lista:

```
  `auth.layout` nace en oscuro y tiene tema claro (`data-tema` en la raíz, `localStorage['acceso.tema']`, dos
  guiones en línea con `@cspNonce`); el tema claro son reglas `:where(:root[data-tema="claro"])` al final de su hoja.
```

**Paso 6 — verde:**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TemaDeLasPantallasDeAccesoTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 4 'node --test tests/js/contraste-de-los-accesos.test.js'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EstiloDeVerificarMfaTest.php tests/Feature/CinturonInstitucionalTest.php tests/Feature/Panel/PistaDelIngresoTest.php tests/Feature/AccesibilidadPublicaTest.php tests/Feature/NoncePorPeticionTest.php tests/Feature/NonceNoSeRegalaTest.php tests/Feature/CabecerasDeSeguridadTest.php tests/Feature/PantallaDelPatrulleroEnLaWebTest.php tests/Feature/DocumentacionAlDiaTest.php'
```

Esperado: los tres con `exit=0` (10 declaraciones en el archivo de PHP; 22 casos en el de JS).

**Paso 7 — commit:**

```bash
git add -- tests/Feature/TemaDeLasPantallasDeAccesoTest.php
git commit --only -- tests/Feature/TemaDeLasPantallasDeAccesoTest.php tests/js/contraste-de-los-accesos.test.js resources/views/auth/layout.blade.php CHANGELOG.md CLAUDE.md -m "feat(acceso): tema oscuro por defecto con opción de claro en las pantallas de acceso"
```

**Aceptación:**

- Las tres pantallas nacen con `data-tema="oscuro"` y traen el botón «Tema claro» con `aria-pressed`, oculto hasta que corre el guion.
- Todos los `<script>` de la página llevan el nonce de la cabecera; `script-src` sigue sin `'unsafe-inline'`.
- El guion del encabezado va antes de la hoja de estilo.
- El test de contraste pasa en los dos temas: texto 4,5:1 o más, bordes y anillos 3:1 o más.
- Los candados existentes del layout siguen en verde.

## Tarea 5: quitar el rol patrullero revoca siempre sus tokens, y los roles cambian junto con el sello del corte o no cambian

Cierra B-1, B-2 y el hueco de test de la auditoría (Diagnóstico, sección D).

**Archivos:**

- Nuevo: `tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php`
- Reemplazar (archivo completo): `app/Support/CorteDeAccesoPorCambioDeRoles.php`
- Modificar: `app/Filament/Resources/UserResource/Pages/EditUser.php`
- Modificar: `app/Filament/Resources/UserResource.php`
- Modificar (documentación): `CHANGELOG.md`

**Contrato:**

- `CorteDeAccesoPorCambioDeRoles::alCambiarRoles(User $cuenta, array $antes, array $despues, ?string $motivo = null): array` devuelve `array{cambiaron: bool, tokens_revocados: int, revocacion_con_error: bool}` (antes devolvía `bool`). Sin cambio de roles no hace nada y devuelve `cambiaron = false`.
- Con cambio, dentro de UNA transacción propia (`DB::transaction`, anidable): sella el corte, revoca los tokens de terreno si la cuenta perdió el rol patrullero y deja la traza `activity('seguridad')` «Sesiones cerradas por cambio de roles», que gana la propiedad `revocacion_con_error`. Las conexiones en vivo (Reverb) se cortan con `DB::afterCommit()`: después de confirmar, nunca antes.
- La revocación falla si el comando devuelve un código distinto de 0 o si queda algún token de terreno. Un fallo NO revierte el cambio de roles: se registra con `Log::error` (id de la cuenta, código y tokens restantes; nunca un correo), queda en la traza y se devuelve en `revocacion_con_error`.
- `cortar()` deja de ser público: el único camino para sellar es `alCambiarRoles()`.
- `EditUser` declara `protected ?bool $hasDatabaseTransactions = true;`. Es la API de Filament 5.11.3 para envolver el guardado: la propiedad vive en `vendor/filament/filament/src/Pages/Concerns/CanUseDatabaseTransactions.php:12` (la lee `hasDatabaseTransactions()`, `:15-18`), el trait lo usa `EditRecord` (`vendor/filament/filament/src/Resources/Pages/EditRecord.php:48`) y `EditRecord::save()` abre la transacción en `:176`, sincroniza las relaciones dentro de `getState()` (`:180`), llama a `afterSave` en `:190`, revierte ante cualquier excepción en `:200` y confirma en `:205`. El panel no la activa globalmente (`AdminPanelProvider` no llama a `->databaseTransactions()`): se activa sólo en esta página.
- `EditUser::afterSave()` avisa con una notificación de error persistente si `revocacion_con_error` es verdadero.
- `UserResource::revocarAccesoDeTerreno()`: con «quitar rol» marcado, quita el rol y llama a `alCambiarRoles()` dentro de una transacción, con el motivo que escribió quien actúa; los tokens se revocan SIEMPRE, esté o no marcada la otra casilla, y el comando corre una sola vez. Sin «quitar rol», la casilla de tokens sigue como estaba. La traza `activity('terreno')` y las notificaciones de la acción no cambian.
- Ningún test existente cambia. Deben seguir en verde `tests/Feature/CambioDeRolesCierraLaSesionTest.php` y `tests/Feature/RevocarDesdeElPanelTest.php` (en especial «si el comando falla…», que exige UNA sola llamada al comando con las dos casillas marcadas).

**Paso 1 — el test, completo (crear `tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\UserResource;
use App\Filament\Resources\UserResource\Pages\EditUser;
use App\Filament\Resources\UserResource\Pages\ListUsers;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Broadcasting\Broadcasters\PusherBroadcaster;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Broadcast;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Laravel\Sanctum\PersonalAccessToken;
use Livewire\Livewire;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Support\RescateDeCuenta;
use Pusher\Pusher;
use Spatie\Activitylog\Models\Activity;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

/*
 * Auditoría de la rama de roles (2026-11-17), hallazgos B-1 y B-2 y el hueco
 * de test que señaló.
 *
 * B-1: «Revocar acceso de terreno» con sólo «quitar el rol» marcado dejaba los
 * tokens de la app en la base. Sin el rol no servían, pero revivían si a la
 * cuenta se le devolvía el rol dentro de la vigencia del token. Ahora quitar
 * el rol patrullero revoca SIEMPRE sus tokens, por la edición de usuarios y
 * por esa acción: las dos pasan por `CorteDeAccesoPorCambioDeRoles`.
 *
 * B-2: el cambio de roles se confirmaba antes de sellar el corte de sesiones;
 * si el sello fallaba quedaban roles cambiados sin corte. Ahora van en una
 * transacción (la de Filament en `EditUser`, una propia en la acción) y las
 * conexiones en vivo se cortan después de confirmar. Un fallo al revocar los
 * tokens ya no pasa en silencio: se registra, queda en la traza y se avisa.
 *
 * El Bearer se presenta de verdad a `/api/patrullero/turno`: ningún test lo
 * hacía tras un cambio de roles.
 */

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
    config()->set('broadcasting.default', 'null');

    $this->admin = User::factory()->create();
    $this->admin->assignRole(Roles::ADMINISTRADOR);

    $this->supervisor = User::factory()->create();
    $this->supervisor->assignRole(Roles::SUPERVISOR);

    $this->patrullero = User::factory()->create(['email' => 'rosa.patrullera@seguridad.test']);
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->idDeRol = fn (string $nombre): int => (int) Role::where('name', $nombre)->where('guard_name', 'web')->sole()->getKey();

    // Guardar la edición de una cuenta, como lo hace el formulario de Usuarios.
    $this->guardarRoles = function (User $quien, User $cuenta, array $roles, ?string $nombre = null) {
        return Livewire::actingAs($quien)
            ->test(EditUser::class, ['record' => $cuenta->getRouteKey()])
            ->fillForm([
                'name' => $nombre ?? $cuenta->name,
                'email' => $cuenta->email,
                'roles' => array_map($this->idDeRol, $roles),
            ])
            ->call('save')
            ->assertHasNoFormErrors();
    };

    // La acción «Revocar acceso de terreno», como la manda el diálogo.
    $this->revocarEnElPanel = function (User $cuenta, array $acciones) {
        return Livewire::actingAs($this->supervisor)
            ->test(ListUsers::class)
            ->callTableAction('revocarTerreno', $cuenta, ['motivo' => 'baja del funcionario', 'acciones' => $acciones])
            ->assertHasNoTableActionErrors();
    };

    /*
     * Una petición de la app con su Bearer. En producción cada petición
     * resuelve el guard de cero; en Pest el contenedor sobrevive y el guard se
     * queda con el usuario que ya cargó (o con la sesión de quien actuó en el
     * panel): sin `forgetGuards()` se mediría la caché del proceso (mismo
     * motivo que en QuitarElRolCierraLaAppDeTerrenoTest).
     */
    $this->conElBearer = function (string $credencial) {
        app('auth')->forgetGuards();

        return $this->getJson('/api/patrullero/turno', ['Authorization' => "Bearer {$credencial}"]);
    };

    // Hace fallar la escritura del sello del corte, y sólo esa escritura.
    $this->queElSelloFalle = function (): void {
        User::saving(function (User $usuario): void {
            if ($usuario->isDirty(RescateDeCuenta::COLUMNA_DE_CORTE)) {
                throw new RuntimeException('No se pudo sellar el corte (fallo simulado).');
            }
        });
    };
});

function trazaDelCambioDeRoles(): Activity
{
    return Activity::query()->where('description', 'Sesiones cerradas por cambio de roles')->sole();
}

/*
 * B-1 — la acción «Revocar acceso de terreno».
 */
it('con sólo «quitar el rol» marcado se revocan sus tokens: devolverle el rol no revive el Bearer viejo', function () {
    $credencial = $this->patrullero->createToken('app-terreno', ['terreno'])->plainTextToken;

    ($this->conElBearer)($credencial)->assertOk();

    ($this->revocarEnElPanel)($this->patrullero, ['quitar_rol'])
        ->assertNotified('Acceso de terreno revocado');

    expect($this->patrullero->fresh()->hasRole(Roles::PATRULLERO))->toBeFalse()
        ->and($this->patrullero->tokens()->count())->toBe(0)
        ->and(PersonalAccessToken::findToken($credencial))->toBeNull();

    // Se le devuelve el rol dentro de la vigencia que tenía el token.
    $this->patrullero->fresh()->assignRole(Roles::PATRULLERO);

    ($this->conElBearer)($credencial)->assertUnauthorized();
});

it('con sólo «quitar el rol» no toca los tokens de otro patrullero ni los que no son de terreno', function () {
    $this->patrullero->createToken('app-terreno', ['terreno']);
    $integracion = $this->patrullero->createToken('integracion', ['*']);

    $otro = User::factory()->create();
    $otro->assignRole(Roles::PATRULLERO);
    $ajeno = $otro->createToken('app-terreno', ['terreno']);

    ($this->revocarEnElPanel)($this->patrullero, ['quitar_rol']);

    expect(PersonalAccessToken::query()->pluck('id')->all())
        ->toEqualCanonicalizing([$integracion->accessToken->id, $ajeno->accessToken->id]);
});

it('la acción deja las dos trazas: la de terreno y la del cambio de roles, con el corte sellado', function () {
    $this->patrullero->createToken('app-terreno', ['terreno']);

    ($this->revocarEnElPanel)($this->patrullero, ['quitar_rol']);

    $deRoles = trazaDelCambioDeRoles();
    $deTerreno = Activity::query()->where('log_name', 'terreno')->sole();

    expect($deRoles->log_name)->toBe('seguridad')
        ->and($deRoles->causer_id)->toBe($this->supervisor->id)
        ->and($deRoles->subject_id)->toBe($this->patrullero->id)
        ->and($deRoles->properties['roles_antes'])->toBe([Roles::PATRULLERO])
        ->and($deRoles->properties['roles_despues'])->toBe([])
        ->and($deRoles->properties['tokens_de_terreno_revocados'])->toBe(1)
        ->and($deRoles->properties['revocacion_con_error'])->toBeFalse()
        ->and((string) json_encode($deRoles->properties))->not->toContain('@')
        ->and($deTerreno->properties->get('tokens_revocados'))->toBe(1)
        ->and($deTerreno->properties->get('rol_quitado'))->toBeTrue()
        ->and($deTerreno->properties->get('revocacion_con_error'))->toBeFalse()
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($this->patrullero->fresh()))->toBeInt();
});

it('a un híbrido heredado (patrullero y operador) también se le revocan los tokens al quitarle el rol', function () {
    $this->patrullero->assignRole(Roles::OPERADOR);
    $credencial = $this->patrullero->createToken('app-terreno', ['terreno'])->plainTextToken;

    ($this->revocarEnElPanel)($this->patrullero, ['quitar_rol']);

    expect($this->patrullero->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR])
        ->and(PersonalAccessToken::findToken($credencial))->toBeNull()
        ->and(trazaDelCambioDeRoles()->properties['roles_despues'])->toBe([Roles::OPERADOR]);
});

/*
 * El hueco de test — la edición de usuarios, con el Bearer presentado a la API.
 */
it('tras quitar el rol por la edición de usuarios el Bearer viejo recibe 401, también si se le devuelve el rol', function () {
    $credencial = $this->patrullero->createToken('app-terreno', ['terreno'])->plainTextToken;

    ($this->conElBearer)($credencial)->assertOk();

    ($this->guardarRoles)($this->admin, $this->patrullero, [Roles::OPERADOR])
        ->assertNotNotified('No se pudieron cerrar sus sesiones de la app de terreno');

    ($this->conElBearer)($credencial)->assertUnauthorized();

    ($this->guardarRoles)($this->admin, $this->patrullero->fresh(), [Roles::PATRULLERO]);

    expect($this->patrullero->fresh()->getRoleNames()->all())->toBe([Roles::PATRULLERO]);

    ($this->conElBearer)($credencial)->assertUnauthorized();
});

/*
 * B-2 — roles y sello cambian juntos o no cambian.
 */
it('la edición de usuarios guarda dentro de una transacción', function () {
    $pagina = Livewire::actingAs($this->admin)
        ->test(EditUser::class, ['record' => $this->patrullero->getRouteKey()])
        ->instance();

    expect($pagina->hasDatabaseTransactions())->toBeTrue();
});

it('si el sello del corte falla al guardar, ni los roles ni el resto de la edición cambian', function () {
    $cuenta = User::factory()->create(['name' => 'Nombre de antes']);
    $cuenta->assignRole(Roles::OPERADOR);

    ($this->queElSelloFalle)();

    expect(fn () => ($this->guardarRoles)($this->admin, $cuenta, [Roles::JEFATURA], 'Nombre de ahora'))
        ->toThrow(RuntimeException::class, 'No se pudo sellar el corte (fallo simulado).');

    expect($cuenta->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR])
        ->and($cuenta->fresh()->name)->toBe('Nombre de antes')
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($cuenta->fresh()))->toBeNull()
        ->and(Activity::query()->where('description', 'Sesiones cerradas por cambio de roles')->exists())->toBeFalse();
});

it('si el sello falla en «Revocar acceso de terreno», el rol no se quita y los tokens no se tocan', function () {
    $this->patrullero->createToken('app-terreno', ['terreno']);

    ($this->queElSelloFalle)();
    $this->actingAs($this->supervisor);

    expect(fn () => UserResource::revocarAccesoDeTerreno($this->patrullero, [
        'motivo' => 'baja del funcionario',
        'revocar_tokens' => false,
        'quitar_rol' => true,
    ]))->toThrow(RuntimeException::class, 'No se pudo sellar el corte (fallo simulado).');

    expect($this->patrullero->fresh()->hasRole(Roles::PATRULLERO))->toBeTrue()
        ->and($this->patrullero->tokens()->count())->toBe(1)
        ->and(Activity::query()->where('log_name', 'terreno')->count())->toBe(0)
        ->and(Activity::query()->where('description', 'Sesiones cerradas por cambio de roles')->exists())->toBeFalse();
});

it('las conexiones en vivo se cortan después de confirmar el cambio, con los roles nuevos ya guardados', function () {
    $cuenta = User::factory()->create();
    $cuenta->assignRole(Roles::OPERADOR);
    $visto = [];

    $pusher = Mockery::mock(Pusher::class);
    $pusher->shouldReceive('terminateUserConnections')
        ->once()
        ->with((string) $cuenta->id)
        ->andReturnUsing(function () use ($cuenta, &$visto): object {
            // Nivel 1 = sólo la transacción que envuelve al test: la del
            // guardado ya se confirmó.
            $visto = [
                'nivel' => DB::transactionLevel(),
                'roles' => $cuenta->fresh()->getRoleNames()->all(),
            ];

            return (object) [];
        });
    Broadcast::extend('reverb-doble-del-corte', fn () => new PusherBroadcaster($pusher));
    config()->set('broadcasting.connections.reverb-doble-del-corte', ['driver' => 'reverb-doble-del-corte']);
    config()->set('broadcasting.default', 'reverb-doble-del-corte');
    Broadcast::forgetDrivers();

    ($this->guardarRoles)($this->admin, $cuenta, [Roles::JEFATURA]);

    expect($visto)->toBe(['nivel' => 1, 'roles' => [Roles::JEFATURA]]);
});

it('si la revocación de tokens falla al guardar, el administrador recibe un aviso de error y queda en la traza y en el registro', function () {
    $this->patrullero->createToken('app-terreno', ['terreno']);

    Log::spy();
    Artisan::shouldReceive('call')->once()->andReturn(1);
    Artisan::shouldReceive('output')->andReturn("No se revocó nada: «{$this->patrullero->email}»");

    ($this->guardarRoles)($this->admin, $this->patrullero, [Roles::OPERADOR])
        ->assertNotified('No se pudieron cerrar sus sesiones de la app de terreno');

    $traza = trazaDelCambioDeRoles();

    // El fallo no revierte el cambio de roles: el rol se quitó y el corte quedó sellado.
    expect($this->patrullero->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR])
        ->and(CerrarSesionesRevocadas::corteEnMicrosegundos($this->patrullero->fresh()))->toBeInt()
        ->and($this->patrullero->tokens()->count())->toBe(1)
        ->and($traza->properties['revocacion_con_error'])->toBeTrue()
        ->and($traza->properties['tokens_de_terreno_revocados'])->toBe(0)
        ->and((string) json_encode($traza->properties))->not->toContain('@');

    $cuentaId = $this->patrullero->id;
    Log::shouldHaveReceived('error')->withArgs(function (string $mensaje, array $contexto = []) use ($cuentaId): bool {
        return $mensaje === 'Cambio de roles: no se pudieron revocar los tokens de terreno de la cuenta'
            && ($contexto['cuenta_id'] ?? null) === $cuentaId
            && ($contexto['codigo'] ?? null) === 1
            && ($contexto['tokens_restantes'] ?? null) === 1
            && ! str_contains((string) json_encode($contexto), '@');
    })->once();
});
```

**Paso 2 — rojo (antes de tocar el servicio, la página y el recurso):**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 5 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php'
```

Esperado: fallan los casos de B-1 (los tokens siguen en la base y el Bearer viejo responde 200), «guarda dentro de una transacción», los dos del sello (los roles cambian igual) y el de la revocación fallida (no hay aviso ni `revocacion_con_error`). Ya pasan el del hueco de test (el Bearer por la edición de usuarios) y el de las conexiones en vivo: quedan como candado. `verificar.sh` registra el rojo y sale 0.

**Paso 3 — reemplazar `app/Support/CorteDeAccesoPorCambioDeRoles.php` entero por:**

```php
<?php

declare(strict_types=1);

namespace App\Support;

use App\Models\User;
use App\Support\Terreno\HabilidadDeToken;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Laravel\Sanctum\PersonalAccessToken;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Support\RescateDeCuenta;

/**
 * Lo que le pasa al acceso de una cuenta cuando le cambian los roles.
 *
 * Una sesión abierta no se entera de que su cuenta perdió (o ganó) un rol: el
 * navegador sigue con las pantallas que ya cargó y la sala sigue recibiendo por
 * su WebSocket. Por eso un cambio de roles:
 *
 * - sella el corte de la cuenta (`users.sesiones_validas_desde`, en
 *   microsegundos): es el MISMO mecanismo del rescate del segundo factor, y lo
 *   aplica `CerrarSesionesRevocadas` de laravel-muni-mfa en la siguiente
 *   petición de cada sesión, con cualquier driver de sesión. A diferencia del
 *   rescate (`RescateDeCuenta::cortar()`), acá NO se rota la contraseña: la
 *   persona no perdió su credencial, sólo cambió lo que puede hacer con ella;
 * - si perdió el rol patrullero, revoca SIEMPRE sus tokens de la app de terreno
 *   con el comando de siempre (`terreno:revocar-tokens`), no con una copia de
 *   su lógica. El corte de sesiones no alcanza a un token: sin esto, un token
 *   sin revocar revive si a la cuenta se le devuelve el rol;
 * - le pide a Reverb cerrar sus WebSockets (`CorteDeConexionesEnVivo`), después
 *   de confirmar la transacción.
 *
 * Es el ÚNICO camino para sellar el corte por roles: lo usan la edición de
 * usuarios (`EditUser`) y la acción «Revocar acceso de terreno»
 * (`UserResource::revocarAccesoDeTerreno()`).
 *
 * El sello, la revocación y la traza van en una transacción propia, que se
 * anida en la de quien llama: `EditUser` guarda los roles en la transacción de
 * Filament y la acción abre la suya, así que los roles y el sello cambian
 * juntos o no cambian.
 *
 * La traza va a `activity('seguridad')` con los NOMBRES de los roles, cuántos
 * tokens se revocaron y si la revocación falló: nunca un correo, un token ni el
 * nombre de un dispositivo (Ley 21.719).
 */
final class CorteDeAccesoPorCambioDeRoles
{
    public const DESCRIPCION_DE_LA_TRAZA = 'Sesiones cerradas por cambio de roles';

    /** Lo que ve quien guardó cuando los tokens de terreno no se pudieron revocar. */
    public const AVISO_DE_REVOCACION_FALLIDA = 'No se pudieron cerrar sus sesiones de la app de terreno';

    public const DETALLE_DE_REVOCACION_FALLIDA = 'El cambio de roles se guardó y sus sesiones web quedaron cerradas, pero puede que alguna sesión de la app de terreno siga abierta. Sin el rol Patrullero esas sesiones no sirven: no le devuelvas el rol hasta revocarlas (terreno:revocar-tokens). Revisa el log del sistema.';

    /** Sin correos ni datos de personas: viaja al log del comando. */
    private const MOTIVO_POR_OMISION = 'rol patrullero retirado en la gestion de usuarios';

    private const REGISTRO_DE_REVOCACION_FALLIDA = 'Cambio de roles: no se pudieron revocar los tokens de terreno de la cuenta';

    public function __construct(private readonly CorteDeConexionesEnVivo $conexionesEnVivo) {}

    /**
     * Compara los roles de antes y de después; si cambiaron, corta el acceso.
     *
     * Un fallo al revocar los tokens NO revierte el cambio de roles (la cuenta
     * ya no debe tener ese rol): se registra, queda en la traza y se devuelve
     * en `revocacion_con_error` para que quien llama lo avise.
     *
     * @param  array<int, string>  $antes  nombres de rol antes de guardar
     * @param  array<int, string>  $despues  nombres de rol después de guardar
     * @param  string|null  $motivo  para el log del comando de revocación; sin correos
     * @return array{cambiaron: bool, tokens_revocados: int, revocacion_con_error: bool}
     */
    public function alCambiarRoles(User $cuenta, array $antes, array $despues, ?string $motivo = null): array
    {
        $antes = array_values(array_unique($antes));
        $despues = array_values(array_unique($despues));
        sort($antes);
        sort($despues);

        if ($antes === $despues) {
            return ['cambiaron' => false, 'tokens_revocados' => 0, 'revocacion_con_error' => false];
        }

        $perdioPatrullero = in_array(Roles::PATRULLERO, $antes, true) && ! in_array(Roles::PATRULLERO, $despues, true);

        return DB::transaction(function () use ($cuenta, $antes, $despues, $perdioPatrullero, $motivo): array {
            $this->sellar($cuenta);

            $revocacion = $perdioPatrullero
                ? $this->revocarTokensDeTerreno($cuenta, $motivo ?? self::MOTIVO_POR_OMISION)
                : ['revocados' => 0, 'con_error' => false];

            activity('seguridad')
                ->causedBy(auth()->user())
                ->performedOn($cuenta)
                ->withProperties([
                    'roles_antes' => $antes,
                    'roles_despues' => $despues,
                    'tokens_de_terreno_revocados' => $revocacion['revocados'],
                    'revocacion_con_error' => $revocacion['con_error'],
                ])
                ->log(self::DESCRIPCION_DE_LA_TRAZA);

            return [
                'cambiaron' => true,
                'tokens_revocados' => $revocacion['revocados'],
                'revocacion_con_error' => $revocacion['con_error'],
            ];
        });
    }

    /**
     * Sella el corte de sesiones de la cuenta y deja pedido el cierre de sus
     * WebSockets para DESPUÉS de confirmar la transacción: un socket cortado
     * antes se reconectaría con la sesión todavía válida, y si la transacción
     * se revierte no hay nada que cortar. Sin transacción abierta,
     * `DB::afterCommit()` lo ejecuta en el acto.
     *
     * `forceFill`: la columna no es asignable en masa a propósito. El instante
     * sale de `CerrarSesionesRevocadas::microsegundos()`, que es quien después
     * lo compara.
     */
    private function sellar(User $cuenta): void
    {
        $cuenta->forceFill([
            RescateDeCuenta::COLUMNA_DE_CORTE => CerrarSesionesRevocadas::microsegundos(now()),
        ])->save();

        DB::afterCommit(function () use ($cuenta): void {
            $this->conexionesEnVivo->cortar($cuenta);
        });
    }

    /**
     * @return array{revocados: int, con_error: bool}
     */
    private function revocarTokensDeTerreno(User $cuenta, string $motivo): array
    {
        $vigentes = $this->tokensDeTerreno($cuenta);

        // Sin tokens el comando FALLA a propósito (un alcance acotado que no
        // empareja nada falla). Acá no es un error: no tenía la app abierta.
        if ($vigentes === 0) {
            return ['revocados' => 0, 'con_error' => false];
        }

        $codigo = Artisan::call('terreno:revocar-tokens', [
            '--patrullero' => $cuenta->email,
            '--motivo' => $motivo,
            '--por' => 'panel-usuario-'.(auth()->id() ?? 'sin-sesion'),
            '--forzar' => true,
        ]);

        $restantes = $this->tokensDeTerreno($cuenta);
        $conError = $codigo !== 0 || $restantes > 0;

        if ($conError) {
            // Sin la salida del comando ni el correo: esa salida puede traer el
            // correo del patrullero. Con el id alcanza para encontrar la cuenta.
            Log::error(self::REGISTRO_DE_REVOCACION_FALLIDA, [
                'cuenta_id' => $cuenta->id,
                'codigo' => $codigo,
                'tokens_restantes' => $restantes,
            ]);
        }

        return ['revocados' => $vigentes - $restantes, 'con_error' => $conError];
    }

    private function tokensDeTerreno(User $cuenta): int
    {
        return $cuenta->tokens()->get()
            ->filter(static fn (PersonalAccessToken $token): bool => HabilidadDeToken::esDeTerreno($token))
            ->count();
    }
}
```

**Paso 4 — `app/Filament/Resources/UserResource/Pages/EditUser.php`.** Tres cambios; nada más del archivo se toca.

4.1 — Un `use` nuevo, después de `use Filament\Actions\DeleteAction;`:

```php
use Filament\Notifications\Notification;
```

4.2 — La transacción. Insertar justo DESPUÉS de la línea `    private ?array $rolesAntesDeGuardar = null;`:

```php

    /**
     * Guardar va en UNA transacción (API de Filament:
     * `CanUseDatabaseTransactions`, que `EditRecord::save()` abre antes de
     * validar y confirma después de `afterSave()`): los roles se sincronizan
     * dentro de ella y el sello del corte se escribe en `afterSave()`, así que
     * cambian juntos o no cambian. Si algo lanza, Filament revierte todo. El
     * panel no activa las transacciones globalmente: se activan sólo acá.
     */
    protected ?bool $hasDatabaseTransactions = true;
```

4.3 — Reemplazar el método `afterSave()` completo, con su docblock (desde la línea `    /**` que precede a `     * Si los roles cambiaron, se cierran las sesiones de la cuenta editada` hasta la llave que cierra el método), por:

```php
    /**
     * Si los roles cambiaron, se cierran las sesiones de la cuenta editada
     * (`CorteDeAccesoPorCambioDeRoles`), dentro de la transacción del guardado:
     * si el sello falla, los roles tampoco cambian. Si la cuenta es la de quien
     * guarda, la respuesta lo manda al ingreso: su sesión ya quedó antes del
     * corte y `CerrarSesionesRevocadas` la cierra en esa misma petición
     * siguiente.
     *
     * Si al quitar el rol patrullero no se pudieron revocar sus tokens de
     * terreno, el cambio se guarda igual y se avisa con un error que no se
     * cierra solo: no pasa en silencio.
     */
    protected function afterSave(): void
    {
        $cuenta = $this->getRecord();

        if (! $cuenta instanceof User || $this->rolesAntesDeGuardar === null) {
            return;
        }

        $corte = app(CorteDeAccesoPorCambioDeRoles::class)->alCambiarRoles(
            $cuenta,
            $this->rolesAntesDeGuardar,
            $cuenta->roles()->pluck('name')->all(),
        );

        if ($corte['revocacion_con_error']) {
            Notification::make()
                ->title(CorteDeAccesoPorCambioDeRoles::AVISO_DE_REVOCACION_FALLIDA)
                ->body(CorteDeAccesoPorCambioDeRoles::DETALLE_DE_REVOCACION_FALLIDA)
                ->danger()
                ->persistent()
                ->send();
        }

        if ($corte['cambiaron'] && $cuenta->is(auth()->user())) {
            $this->redirect(route('ingresar'));
        }
    }
```

**Paso 5 — `app/Filament/Resources/UserResource.php`.** Dos cambios, los dos en lo que rodea a `revocarAccesoDeTerreno()`; la acción (`accionRevocarTerreno()`), sus textos y sus notificaciones no se tocan.

5.1 — Un `use` nuevo, después de `use Illuminate\Support\Facades\Artisan;`:

```php
use Illuminate\Support\Facades\DB;
```

5.2 — Dentro de `revocarAccesoDeTerreno()`, reemplazar el tramo que va desde la línea `        if ($revocarTokens) {` hasta la llave que cierra `if ($quitarRol) { … }` (inclusive; es todo lo que hay entre `        $error = false;` y `        activity('terreno')`) por:

```php
        if ($quitarRol) {
            // Quitar el rol es un cambio de roles y pasa por el MISMO servicio
            // que la edición de usuarios: sella el corte, cierra sus WebSockets
            // y revoca SIEMPRE sus tokens de terreno, esté o no marcada la otra
            // casilla. Un token sin revocar no sirve sin el rol, pero revive si
            // se le devuelve dentro de su vigencia. El rol y el sello van en una
            // transacción: si el sello falla, el rol no se quita.
            $antes = $record->roles()->pluck('name')->all();

            $corte = DB::transaction(function () use ($record, $antes, $motivo): array {
                $record->removeRole(Roles::PATRULLERO);

                return app(CorteDeAccesoPorCambioDeRoles::class)->alCambiarRoles(
                    $record,
                    $antes,
                    $record->roles()->pluck('name')->all(),
                    $motivo,
                );
            });

            $tokensRevocados = $corte['tokens_revocados'];
            $error = $corte['revocacion_con_error'];
        } elseif ($revocarTokens) {
            $vigentes = self::tokensDeTerrenoDe($record);

            // Sin tokens el comando FALLA a propósito («un alcance acotado que
            // no empareja nada falla»). Acá no es un error del operador: el
            // patrullero no tenía la app abierta.
            if ($vigentes > 0) {
                $codigo = Artisan::call('terreno:revocar-tokens', [
                    '--patrullero' => $record->email,
                    '--motivo' => $motivo,
                    '--por' => 'panel-usuario-'.auth()->id(),
                    '--forzar' => true,
                ]);

                $tokensRevocados = $vigentes - self::tokensDeTerrenoDe($record);

                $error = $codigo !== 0;
            }
        }
```

Las líneas `$tokensRevocados = 0;` y `$error = false;` de antes y el bloque `activity('terreno')…` de después quedan como están.

**Paso 6 — documentación.** En `CHANGELOG.md`, sección `## [Sin publicar]` → `### Cambiado`: reemplazar el punto completo que empieza con `- **Cambiar los roles de una cuenta cierra sus sesiones.**` por:

```markdown
- **Cambiar los roles de una cuenta cierra sus sesiones.** Al guardar un cambio de roles en Usuarios, la cuenta editada queda con su corte de sesiones sellado (el mismo mecanismo del rescate del segundo factor, sin rotar la contraseña), se cierran sus conexiones en vivo y, si perdió el rol Patrullero, se revocan sus sesiones de la app de terreno. Los roles y el corte se guardan juntos: si el corte no se puede sellar, los roles tampoco cambian. Quitar el rol Patrullero revoca siempre esas sesiones, también desde «Revocar acceso de terreno» con sólo «Quitar el rol» marcado: devolverle el rol más tarde no revive un teléfono viejo. Si la revocación falla, el cambio se guarda, se avisa con un error en pantalla y queda en el registro de actividad. Quien se cambia sus propios roles sale al ingreso. Cambiar los PERMISOS de un rol en la pantalla de Roles no cierra sesiones. Candados: `tests/Feature/CambioDeRolesCierraLaSesionTest.php`, `tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php`.
```

**Paso 7 — verde:**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CambioDeRolesCierraLaSesionTest.php tests/Feature/RevocarDesdeElPanelTest.php tests/Feature/PatrulleroEsRolExcluyenteTest.php tests/Feature/QuitarElRolCierraLaAppDeTerrenoTest.php tests/Feature/RevocarTokensDeTerrenoTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 5 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/CorteDeAccesoPorCambioDeRoles.php app/Filament/Resources/UserResource.php app/Filament/Resources/UserResource/Pages/EditUser.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 5 'test -z "$(grep -rnF -e "->cortar(" app/Filament)"'
```

Esperado: los cuatro con `exit=0` (10 declaraciones en el archivo nuevo). El último comprueba que el panel ya no sella por fuera de `alCambiarRoles()`.

**Paso 8 — commit:**

```bash
git add -- tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php
git commit --only -- tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php app/Support/CorteDeAccesoPorCambioDeRoles.php app/Filament/Resources/UserResource/Pages/EditUser.php app/Filament/Resources/UserResource.php CHANGELOG.md -m "fix(usuarios): quitar el rol patrullero revoca siempre sus tokens y el corte se sella junto con los roles"
```

**Aceptación:**

- «Revocar acceso de terreno» con sólo «quitar el rol» borra los tokens de terreno de esa cuenta; devuelto el rol, el Bearer viejo responde 401 en `/api/patrullero/turno`.
- Lo mismo por la edición de usuarios, con el Bearer presentado a la API.
- Si el sello del corte lanza, los roles (y el resto de la edición) quedan como estaban, por la edición y por la acción.
- Las conexiones en vivo se cortan después de confirmar.
- Si la revocación devuelve un código distinto de 0, hay notificación de error, `revocacion_con_error = true` en la traza y una línea de error en el registro, sin correos.
- Los tests existentes del cambio de roles y de la revocación siguen en verde sin editarse.

## Tarea 6: los datos de demo respetan el rol excluyente, y el comentario del destino tras ingresar dice lo que pasa

Cierra B-3 y B-5 de la auditoría (Diagnóstico, sección D).

**Archivos:**

- Nuevo: `tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php`
- Modificar: `app/Support/Demo/DatosDeDemo.php`
- Modificar (sólo un comentario): `app/Support/DestinoTrasIngresar.php`
- Modificar (documentación): `CHANGELOG.md`

**Contrato:**

- `DatosDeDemo::usuario()`: si la cuenta ya existe y sumarle `$rol` daría una combinación que `Roles::combinacionPermitida()` rechaza, lanza `App\Support\Demo\DemoAtascada` y no toca sus roles. El mensaje nombra los roles y no lleva el correo. Una cuenta nueva, una que ya tiene ese rol y una combinación permitida (operador + supervisor) siguen como hoy.
- `DemoAtascada` ya la atrapa `DemostracionController` (`app/Http/Controllers/Consola/DemostracionController.php:116`) y la muestra a quien presenta.
- `ProvisionEnvironment` y `RolesSeeder` no se tocan: usan `syncRoles()` con un solo rol y no pueden producir la combinación (Diagnóstico, D).
- En `DestinoTrasIngresar` cambia sólo el comentario; ni una línea de código.

**Paso 1 — el test, completo (crear `tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Demo\DatosDeDemo;
use App\Support\Demo\DemoAtascada;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

/*
 * Auditoría de la rama de roles (2026-11-17), hallazgo B-3.
 *
 * El rol patrullero no se combina con ningún otro (`Roles::combinacionPermitida()`,
 * PatrulleroEsRolExcluyenteTest). El formulario de usuarios ya lo impide, pero
 * `DatosDeDemo::usuario()` le sumaba el rol pedido a una cuenta que ya existía
 * sin mirar los que tenía: una cuenta de demo que alguien dejó como operador
 * terminaba de operador Y patrullero. Ahora falla con un mensaje claro en vez
 * de combinar.
 */
beforeEach(fn () => $this->seed(RolesSeeder::class));

it('no le suma patrullero a una cuenta que ya es operador', function () {
    $cuenta = User::factory()->create(['email' => 'demo+1@seguridad.test']);
    $cuenta->assignRole(Roles::OPERADOR);

    expect(fn () => app(DatosDeDemo::class)->usuario('demo+1@seguridad.test', 'Patrullero de prueba 1', Roles::PATRULLERO))
        ->toThrow(DemoAtascada::class);

    expect($cuenta->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR]);
});

it('tampoco por el atajo del patrullero de demo', function () {
    $cuenta = User::factory()->create(['email' => 'demo+1@seguridad.test']);
    $cuenta->assignRole(Roles::OPERADOR);

    expect(fn () => app(DatosDeDemo::class)->patrullero(1))->toThrow(DemoAtascada::class);

    expect($cuenta->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR]);
});

it('no le suma otro rol a una cuenta que ya es patrullero', function (string $otro) {
    $cuenta = User::factory()->create(['email' => DatosDeDemo::CORREO_CENTRAL]);
    $cuenta->assignRole(Roles::PATRULLERO);

    expect(fn () => app(DatosDeDemo::class)->usuario(DatosDeDemo::CORREO_CENTRAL, 'Central de prueba', $otro))
        ->toThrow(DemoAtascada::class);

    expect($cuenta->fresh()->getRoleNames()->all())->toBe([Roles::PATRULLERO]);
})->with([Roles::OPERADOR, Roles::SUPERVISOR, Roles::JEFATURA, Roles::ADMINISTRADOR]);

it('el mensaje dice qué roles chocan y no lleva el correo de la cuenta', function () {
    $cuenta = User::factory()->create(['email' => 'demo+1@seguridad.test']);
    $cuenta->assignRole(Roles::OPERADOR);

    try {
        app(DatosDeDemo::class)->patrullero(1);
        $mensaje = null;
    } catch (DemoAtascada $error) {
        $mensaje = $error->getMessage();
    }

    expect($mensaje)->toBe('La cuenta de demo ya existe con el rol operador y no se le puede sumar patrullero: el rol Patrullero no se combina con ningún otro. Limpia los datos de demo o corrige los roles de esa cuenta en Usuarios.')
        ->and($mensaje)->not->toContain('@');
});

it('una cuenta nueva recibe su rol, y pedirlo de nuevo no cambia nada', function () {
    $datos = app(DatosDeDemo::class);

    $primero = $datos->patrullero(1);
    $segundo = $datos->patrullero(1);

    expect($segundo->id)->toBe($primero->id)
        ->and($segundo->fresh()->getRoleNames()->all())->toBe([Roles::PATRULLERO])
        ->and($datos->central()->fresh()->getRoleNames()->all())->toBe([Roles::OPERADOR]);
});

it('los roles que sí conviven se siguen sumando', function () {
    $cuenta = User::factory()->create(['email' => DatosDeDemo::CORREO_CENTRAL]);
    $cuenta->assignRole(Roles::SUPERVISOR);

    app(DatosDeDemo::class)->central();

    expect($cuenta->fresh()->getRoleNames()->sort()->values()->all())->toBe([Roles::OPERADOR, Roles::SUPERVISOR]);
});
```

**Paso 2 — rojo (antes de tocar `DatosDeDemo`):**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 6 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php'
```

Esperado: fallan los cuatro primeros (no se lanza nada y la cuenta queda con los dos roles); los dos últimos ya pasan. `verificar.sh` registra el rojo y sale 0.

**Paso 3 — `app/Support/Demo/DatosDeDemo.php`.** Dentro de `usuario()`, reemplazar:

```php
        if (! $usuario->hasRole($rol)) {
            $usuario->assignRole($rol);
        }
```

por:

```php
        if (! $usuario->hasRole($rol)) {
            $actuales = $usuario->getRoleNames()->all();

            // El rol patrullero no se combina con ningún otro
            // (`Roles::combinacionPermitida()`). Si la cuenta ya existe con
            // otro rol, se falla en vez de combinar: una cuenta con las dos
            // cosas no sabe a qué superficie aterrizar.
            if (! Roles::combinacionPermitida([...$actuales, $rol])) {
                throw new DemoAtascada(sprintf(
                    'La cuenta de demo ya existe con el rol %s y no se le puede sumar %s: el rol Patrullero no se combina con ningún otro. Limpia los datos de demo o corrige los roles de esa cuenta en Usuarios.',
                    implode(', ', $actuales),
                    $rol,
                ));
            }

            $usuario->assignRole($rol);
        }
```

`DemoAtascada` está en el mismo espacio de nombres (`App\Support\Demo`): no hace falta ningún `use`.

**Paso 4 — `app/Support/DestinoTrasIngresar.php`.** Dentro de `para()`, reemplazar el comentario:

```php
        // El patrullero nunca aterriza en el panel ni en la consola, tampoco
        // por un enlace profundo: opera desde la app instalada (regla de César).
```

por:

```php
        // Una cuenta con el rol patrullero no sigue ningún enlace guardado: va
        // siempre a `homePath()`. Para el patrullero corriente eso es su
        // pantalla (`/app-de-terreno`): opera desde la app instalada (regla de
        // César). Para un híbrido heredado (patrullero más un rol que entra al
        // panel) `homePath()` devuelve el panel o la sala: ahí gana el panel,
        // pero tampoco llega por un enlace profundo.
```

El `if ($usuario->hasRole(Roles::PATRULLERO))` de abajo no cambia.

**Paso 5 — documentación.** En `CHANGELOG.md`, sección `## [Sin publicar]` → `### Cambiado`: reemplazar el punto completo que empieza con `- **El rol Patrullero ya no se combina con ningún otro.**` por:

```markdown
- **El rol Patrullero ya no se combina con ningún otro.** El formulario de Usuarios lo rechaza al guardar (y lo avisa en el selector): una cuenta con Patrullero y otro rol quedaba dando vueltas entre la portada y el ingreso. Los datos de demostración respetan la misma regla: si una cuenta de demo ya existe con otro rol, la demo se detiene con un mensaje en vez de combinarlos. Si el dato existiera por otro camino, al entrar gana el panel. Candados: `tests/Feature/PatrulleroEsRolExcluyenteTest.php`, `tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php`.
```

**Paso 6 — verde:**

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero 6 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 6 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Demo tests/Feature/Sitio/RedirectPorRolAlIngresarTest.php tests/Feature/PatrulleroAterrizaFueraDeTerrenoTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 6 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Demo/DatosDeDemo.php app/Support/DestinoTrasIngresar.php'
bash "$S/verificar.sh" ajustes-pantalla-patrullero 6 'test -z "$(grep -nF "nunca aterriza en el panel" app/Support/DestinoTrasIngresar.php)"'
```

Esperado: los cuatro con `exit=0` (6 declaraciones en el archivo nuevo).

**Paso 7 — commit:**

```bash
git add -- tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php
git commit --only -- tests/Feature/Demo/DatosDeDemoRespetaElRolExcluyenteTest.php app/Support/Demo/DatosDeDemo.php app/Support/DestinoTrasIngresar.php CHANGELOG.md -m "fix(demo): los datos de demo no combinan el rol patrullero con otro"
```

**Aceptación:**

- `DatosDeDemo` sobre un correo que ya es operador y pide patrullero lanza `DemoAtascada` y la cuenta queda sólo como operador; lo mismo al revés.
- El mensaje nombra los roles y no lleva el correo.
- Los guiones y tests de demo existentes siguen en verde.
- El comentario de `DestinoTrasIngresar::para()` ya no dice que el patrullero «nunca aterriza en el panel».

## Verificación final

Después del commit de la Tarea 6, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" ajustes-pantalla-patrullero final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" ajustes-pantalla-patrullero final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" ajustes-pantalla-patrullero final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia'
bash "$S/verificar.sh" ajustes-pantalla-patrullero final 'node --test tests/js/contraste-de-los-accesos.test.js'
bash "$S/verificar.sh" ajustes-pantalla-patrullero final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" ajustes-pantalla-patrullero final './vendor/bin/pint --test'
bash "$S/verificar.sh" ajustes-pantalla-patrullero final 'red-team-fuzzer --base 570087f43f9dc5ae40d0cd51362990a6b29aec3c .'
bash "$S/verificar.sh" ajustes-pantalla-patrullero final 'universal-pattern-detector --with-semgrep --base 570087f43f9dc5ae40d0cd51362990a6b29aec3c .'
bash "$S/verificar.sh" ajustes-pantalla-patrullero final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|public/build/)")"'
```

- Las tres primeras son la suite completa de Pest, con la misma partición del plan de roles (todo menos el grupo `concurrencia`, ese grupo aparte, y dos mitades por orden alfabético porque `phpunit.xml` fija 512M de memoria y un solo proceso los agota).
- Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `570087f43f9dc5ae40d0cd51362990a6b29aec3c` con el mismo comando; si allá también falla, se anota en `reporte.md` y no se toca.
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` y se agrega un commit `style(...)` aparte, sólo de esos archivos.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan. Del detector de patrones sólo obliga un hallazgo con `conveniencia.conveniente == true`.
- En `.superpowers/minimax/ajustes-pantalla-patrullero/reporte.md`: `git log --oneline -5` y las últimas 30 líneas de `verificacion.txt`.
- UI: este plan no verifica las pantallas en un navegador. Queda para la revisión de rama: capturas del ingreso y de `/app-de-terreno` en teléfono y escritorio, en los dos temas, recorrido con teclado y medición de contraste por píxel (`revisor-a11y`), y la sección del panel en claro y oscuro.

## Lo que nunca se afloja

- **Sólo un administrador cambia el ajuste.** La página exige rol administrador además del permiso de Shield, y `AjustesDeTerreno::guardarCorreoDeSolicitud()` vuelve a exigir el rol. No se agrega el permiso a ningún rol ni se crea otro camino para escribir la tabla `ajustes`.
- **La CSP sigue sin `'unsafe-inline'` para guiones.** Los dos guiones del layout van con `@cspNonce`. No se toca ningún preset de `app/Support/Csp/`, no se agregan manejadores en línea (`onclick=`) ni hashes.
- **La pantalla del patrullero sigue exigiendo sesión y segundo factor.** La ruta queda dentro del grupo `['auth', 'mfa', 'sin-cache']`. No se agrega a `muni-mfa.exentas`, no se saca del grupo y no se le suma ninguna ruta `POST`.
- **Contraste AA en los dos temas.** Texto 4,5:1 y controles 3:1, medidos por `tests/js/contraste-de-los-accesos.test.js`. Si un color no llega, se cambia el color; no se baja el umbral ni se quita el caso.
- **Esta pantalla no recibe, valida ni guarda códigos de inscripción.** Sólo enlaza la página que ya los canjea. No se crea formulario, endpoint, tabla ni llamada al sistema de dispositivos, ni un canal nuevo de descarga del APK.
- **Lo que no es un correo limpio no llega a un `mailto:`.** La validación corre al guardar y al leer; la dirección va codificada y el asunto es fijo. La dirección de instalación sólo se enlaza si es `https` del dominio municipal.
- **Las reglas existentes de `auth.layout` no cambian.** Sólo se agregan reglas al final y dos guiones.
- **Quitar el rol patrullero revoca siempre sus tokens de terreno.** Por la edición de usuarios y por «Revocar acceso de terreno», esté o no marcada la casilla de sesiones. El único camino es `CorteDeAccesoPorCambioDeRoles::alCambiarRoles()`: no se vuelve a sellar el corte ni a quitar el rol por fuera de él, y un fallo de la revocación nunca pasa en silencio (registro, traza y aviso).
- **Los roles y el sello del corte cambian juntos o no cambian.** `EditUser` conserva `$hasDatabaseTransactions = true` y la acción conserva su `DB::transaction`. El corte de las conexiones en vivo va después de confirmar (`DB::afterCommit()`), no antes.
- **El rol patrullero no se combina con ningún otro, tampoco en los datos de demo.** `DatosDeDemo::usuario()` falla antes que combinar.
- **Los tests no se debilitan.** Los archivos de test de este plan se copian tal cual.

## Fuera de alcance

- El tema del panel de Filament (`localStorage['filament:theme:mode']`, claro por defecto) y el de la app de terreno («Automático / Claro / Oscuro»). Tampoco el de la sala (`consola.tema`) ni el de la landing.
- El tema de la pantalla del segundo factor y cualquier cambio en `laravel-muni-mfa`, `laravel-muni-ui` o bajo `vendor/`. Que el segundo factor siga la preferencia del acceso (o la del panel de Filament 5) es trabajo de ese paquete.
- La descarga del APK: `/api/terreno/version`, `/api/terreno/descarga/{version_code}`, `/api/terreno/apk/{version_code}`, `TERRENO_DESCARGA_SOLO_INSCRITOS` y `ApkDeTerreno`. No cambian; la pantalla sólo deja de enlazarlos.
- El sistema `dispositivos-graneros`: emisión de códigos, `/instalar`, sus límites de intentos y su catálogo. No se toca ni se llama desde el servidor.
- Una página propia de ajustes, un almacén general de ajustes para otros datos y un permiso de Shield nuevo. Renombrar la página «Interruptores del sistema».
- Un comando de consola para cambiar el ajuste.
- `git push`, PR, merge, despliegue y aplicar la migración en producción.
- Todo lo que hizo el plan de roles y no se nombra acá: `homePath()`, la ruta, el formulario de usuarios y su regla del rol patrullero. Del cierre de sesiones por cambio de roles sólo se toca lo que dicen las Tareas 5 y 6.
- Activar las transacciones de Filament en todo el panel (`->databaseTransactions()`) o en otras páginas: sólo `EditUser`.
- Revertir el cambio de roles cuando falla la revocación de tokens, y revocar los tokens por otra vía que el comando `terreno:revocar-tokens`.
- `ProvisionEnvironment` y `RolesSeeder` (no pueden producir la combinación prohibida) y los textos de la acción «Revocar acceso de terreno».

PLAN_LISTO
