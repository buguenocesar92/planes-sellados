# arcop-plazo-habiles: plazo ARCOP en días corridos o hábiles, con aviso de vencimiento

## Diagnóstico
Base: `origin/develop` `a27c91c` de laravel-muni-shared.

Hoy el plazo de respuesta de una solicitud ARCOP se cuenta solo en días corridos:
- `src/Privacidad/Solicitudes.php:102`: `vence_en = now()->addDays(config('privacidad.plazo_respuesta_dias'))`.
- `src/Privacidad/Modelos/Solicitud.php:78-81`: `diasRestantes()` usa `diffInDays` en días corridos.
- `src/Privacidad/Modelos/Solicitud.php:90-94`: `scopePorVencer` usa `whereBetween(now(), now()->addDays($dias))`.
- `src/Privacidad/Ciclo/PlazoLegal.php`: `DIAS_POR_VENCER = 5` se aplica sobre `diasRestantes()`.

Nadie avisa cuando una solicitud está por vencer o vencida: el panel ARCOP solo pinta el semáforo.

Decisión de César (6-dic, vía dev-9e):
- la unidad pasa a ser configurable (`corridos` u `habiles`, con feriados de Chile) y se agrega un aviso de vencimiento;
- el comportamiento por omisión NO cambia (`corridos`, 30) hasta que Jurídica confirme el plazo de la Ley 21.719.

## Datos de cliente: no
Sin datos de vecinos en el código ni en los tests. El correo de aviso lleva solo id, sistema, estado de plazo y días.

## Patrones de diseño (Refactoring Guru)
**Strategy, liviano.** Una sola clase, `CalendarioDePlazos`, encapsula la unidad. Todo el que cuenta días pasa por ella,
para que el conteo no vuelva a quedar repartido en tres lugares.

## Reglas del constructor
- Solo se tocan:
  - `src/Privacidad/**`, `config/privacidad.php` y `config/feriados-chile.php` (nuevo);
  - `src/MuniSharedServiceProvider.php`;
  - `tests/Privacidad/**` (incluye `tests/Privacidad/Fixtures/**`, `tests/Privacidad/Fixtures/migrations/**` y `tests/Privacidad/ConfigEnvVaciaTest.php`);
  - `CHANGELOG.md` (sección `## [Sin publicar]`) y `docs/privacidad/modulo.md`.
- Sin vistas: el correo se arma con `MailMessage` (`->subject()`, `->greeting()`, `->line()`), sin `correo()` ni archivos en `resources/views`.
- Prohibido:
  - Docker, `carga-segura`, `CARGA_MAX*`, `composer install/update/require`, `npm`, push, la suite completa y `claude-arquitecto.sh`;
  - editar `verificacion.txt` o el plan, y leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, uno por tarea, con hooks activos,
  sin `--no-verify` y sin atribución a una IA.
- No se relaja ni se borra ningún test existente. Los tests de `SolicitudTest`, `PlazoLegalTest` y `BrechaPlazoTest` siguen
  pasando sin cambios, porque el valor por omisión es `corridos`.
- Ninguna salida (correo, log o consola) lleva nombre, documento, detalle, solicitante ni ninguna columna del titular.
  La consola imprime solo conteos, nunca direcciones.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: CalendarioDePlazos y feriados
### Configuración
- `config/privacidad.php`: clave nueva `'plazo_unidad' => strtolower(trim((string) env('PRIVACIDAD_PLAZO_UNIDAD'))) ?: 'corridos'`.
  Solo vale `corridos` o `habiles` (la validación vive en `unidad()`, ver abajo).
- `config/feriados-chile.php` (nuevo, versionado):
  - forma: lista plana, `return ['fechas' => ['2026-01-01', …, '2027-12-25']];`, con los feriados nacionales de 2026 y 2027.
    No se usan claves por año: `mergeConfigFrom` usa `array_merge` y renumera las claves enteras;
  - cabecera con la fuente: la norma de cada feriado móvil (Ley 19.668 para San Pedro y San Pablo y el 12-oct, Ley 20.299 para el
    31-oct, Ley 21.357 para el 21-jun) y la fecha de la consulta;
  - lista base que el constructor DEBE contrastar con una fuente oficial (bcn.cl o feriados.cl). Si alguna fecha difiere,
    corrige la lista y lo anota en el reporte. Si no consultó una fuente en línea, el reporte dice con el texto literal
    «lista no contrastada en línea». El arquitecto ya contrastó las fechas móviles: Viernes Santo 2026-04-03 y 2027-03-26,
    San Pedro 2027 el 28-jun y el 12-oct de 2027 el día 11.
    - 2026: 01-01, 04-03, 04-04, 05-01, 05-21, 06-21, 06-29, 07-16, 08-15, 09-18, 09-19, 10-12, 10-31, 11-01, 12-08, 12-25.
    - 2027: 01-01, 03-26, 03-27, 05-01, 05-21, 06-21, 06-28, 07-16, 08-15, 09-18, 09-19, 10-11, 10-31, 11-01, 12-08, 12-25.
  - Registro: SOLO `$this->mergeConfigFrom(__DIR__.'/../config/feriados-chile.php', 'feriados-chile')` en `register()`. No hay
    `publishes` ni tag para este archivo: la lista vive en el paquete y se renueva publicando una versión nueva.
- `MuniSharedServiceProvider::register()`: `CalendarioDePlazos` como singleton.

### Clase `src/Privacidad/Ciclo/CalendarioDePlazos.php`
Final, inyectable. Convierte todo instante a `config('app.timezone')` (el docblock de la clase lo dice). La primera línea de
`esHabil`, `sumar` y `diasRestantes` llama a `$this->unidad()` y la siguiente es `$x = CarbonImmutable::instance($x)->setTimezone(config('app.timezone'))`,
de modo que un `Carbon` mutable pasado por el llamador no cambia y el retorno de `sumar` es `CarbonImmutable`. No guarda estado entre
llamadas: la unidad y los feriados se leen de config en cada método (la única propiedad es el memo de años ya avisados).
- `unidad(): string`: lee `config('privacidad.plazo_unidad')`. Si no es `corridos` ni `habiles`, lanza `InvalidArgumentException`
  con un mensaje que contiene `privacidad.plazo_unidad`, `corridos` y `habiles`.
- `esHabil(CarbonInterface $dia): bool`: falso los sábados, los domingos y las fechas de `config('feriados-chile.fechas')`.
- `sumar(CarbonInterface $desde, int $dias): CarbonImmutable`:
  - `corridos` → `$desde->addDays($dias)`, idéntico a hoy;
  - `habiles` → avanza día a día desde el día siguiente a `$desde` y cuenta solo los días hábiles hasta juntar `$dias`.
    Conserva la hora de `$desde`.
- `diasRestantes(CarbonInterface $hoy, CarbonInterface $vence): int`:
  - `corridos` → `(int) $hoy->startOfDay()->diffInDays($vence->startOfDay(), false)`, idéntico a hoy;
  - `habiles`:
    - si la fecha de `$vence` es igual o posterior a la de `$hoy` → cuenta los días hábiles del intervalo (hoy, vence], así que
      el mismo día da 0;
    - si es anterior → `-max(1, hábiles en (vence, hoy])`, para que una solicitud vencida nunca dé 0.
- Año cargado: un año está cargado si `config('feriados-chile.fechas')` contiene al menos una fecha `Y-m-d` de ese año.
  Si una fecha cae en un año no cargado, el cálculo trata los días de ese año sin feriados (lunes a viernes son hábiles). Eso
  adelanta el vencimiento, que es lo conservador para el titular. Además deja UN `Log::warning` por año faltante y por instancia
  del calendario (memo en una propiedad de instancia, no por proceso), con el texto `Feriados de Chile sin cargar para <año>`.
  No lanza excepción: registrar una solicitud ARCOP nunca puede fallar por el calendario.

### Tests
`tests/Privacidad/Ciclo/CalendarioDePlazosTest.php` (con `travelTo` donde haga falta):
- `corridos`: `sumar(2026-09-01 10:00, 30)` = `2026-10-01 10:00`.
- `sumar` en `habiles`:
  - viernes `2026-09-11 10:00`, 1 → `2026-09-14 10:00` (lunes; salta el fin de semana);
  - jueves `2026-09-17`, 1 → `2026-09-21` (salta el 18 y el 19 de septiembre y el domingo);
  - `2026-12-07`, 1 → `2026-12-09` (salta el feriado del 8 de diciembre). Se prueba con un calendario resuelto del contenedor
    (`app(CalendarioDePlazos::class)`) y leyendo `config('feriados-chile.fechas')` después de cargar el provider, nunca con `require`;
  - `2026-12-01`, 15 → `2026-12-23` (con el 8-dic de por medio);
  - `2026-12-24`, 1 → `2026-12-28` (salta el 25, el sábado y el domingo).
- `diasRestantes` en `habiles` (semanas sin feriados):
  - viernes `2026-11-27` → lunes `2026-11-30` = 1;
  - mismo día `2026-11-30` = 0;
  - vence el viernes `2026-11-27` y hoy es el sábado `2026-11-28` = -1;
  - vence el lunes `2026-11-23` y hoy es el jueves `2026-11-26` = -3.
- `diasRestantes` en `corridos`, idéntico al cálculo actual: hoy `2026-11-23` vence `2026-11-30` = 7; mismo día = 0;
  hoy `2026-11-30` vence `2026-11-27` = -3.
- Zona horaria, con `config(['app.timezone' => 'America/Santiago'])`:
  - `sumar(CarbonImmutable::parse('2026-12-04 01:30', 'UTC'), 1)`, pasado a Santiago y formateado `Y-m-d H:i`, da `'2026-12-04 22:30'`
    (sin conversión daría `'2026-12-06 22:30'`);
  - `diasRestantes(hoy = CarbonImmutable::parse('2026-12-04 01:30', 'UTC'), vence = CarbonImmutable::parse('2026-12-04 22:30', 'America/Santiago'))` = 1
    (sin conversión daría 0).
- Carbon: un `Carbon` mutable que se pasa a `sumar` y a `diasRestantes` no cambia, y el retorno de `sumar` es `CarbonImmutable`.
- Unidad inválida: con `config(['privacidad.plazo_unidad' => 'semanas'])`, `app(CalendarioDePlazos::class)->sumar(now(), 1)` lanza
  `InvalidArgumentException` con `privacidad.plazo_unidad`, `corridos` y `habiles` en el mensaje. Lo mismo para `esHabil` y `diasRestantes`.
- Año sin calendario (2031): `sumar(2031-01-03 viernes, 1)` = lunes `2031-01-06` y deja exactamente un `Log::warning` que contiene
  `2031`, aunque se llame dos veces sobre la misma instancia. Una segunda instancia nueva vuelve a avisar una vez.
- `config('feriados-chile.fechas')` (leída por config, no con `require`): fechas `Y-m-d` válidas, sin duplicados, al menos una de 2026
  y una de 2027, ninguna fuera de esos dos años, e incluye 01-01, 05-01, 09-18, 09-19 y 12-25 de 2026 y de 2027.
- `tests/Privacidad/ConfigEnvVaciaTest.php` (archivo existente): agrega el caso `PRIVACIDAD_PLAZO_UNIDAD=` vacío, con el helper
  `configDePrivacidadConEntorno()`, que da `'corridos'`.

Verificación de la Tarea 1 (primero `--rojo`):
`./vendor/bin/pest tests/Privacidad/Ciclo/CalendarioDePlazosTest.php tests/Privacidad/ConfigEnvVaciaTest.php`

## Tarea 2: el plazo de la solicitud respeta la unidad
- `Solicitudes`: el constructor recibe al final `private readonly ?CalendarioDePlazos $calendario = null` (`Solicitudes.php:14-18`) y
  `vence_en` (línea 102) = `($this->calendario ?? app(CalendarioDePlazos::class))->sumar(now(), plazo_respuesta_dias)`.
- `Solicitud::diasRestantes()` delega en `app(CalendarioDePlazos::class)->diasRestantes(now(), vence_en)`. Sin llamadas estáticas.
- `scopePorVencer`:
  - en `corridos` queda EXACTAMENTE como hoy;
  - en `habiles`: `->where('vence_en', '>=', now())->where('vence_en', '<', $cal->sumar(now()->startOfDay(), $dias + 1)->startOfDay())`,
    respetando el parámetro `$dias` existente del scope.
- `PlazoLegal::de` no cambia de firma: sigue usando `diasRestantes()` y el umbral `DIAS_POR_VENCER = 5`, que en `habiles`
  significa 5 días hábiles.
- `scopeVencidas` no cambia (`vence_en < now()` no depende de la unidad).

Tests nuevos en `tests/Privacidad/PlazoDiasHabilesTest.php`. Patrón de creación igual al de `PlazoLegalTest`, con `PersonaDePrueba`
y datos ficticios:
- Registro por `Solicitudes`, con el mismo camino que usa `SolicitudTest`:
  - `habiles` + 15 días + recibida el martes `2026-12-01 10:00` (`travelTo`) → `vence_en` = `2026-12-23 10:00`;
  - `corridos` + 30 → el mismo resultado que hoy (`2026-10-01` desde `2026-09-01`);
  - `Solicitudes` construida sin calendario usa el del contenedor.
- Umbral, con `travelTo('2026-12-02 10:00')`:
  - una solicitud que vence el `2026-12-10 10:00` → `diasRestantes()` = 5 en `habiles` (`PlazoLegal::de` = `PorVencer`) y 8 en
    `corridos` (`EnPlazo`);
  - una que vence el `2026-12-11 10:00` queda fuera de `porVencer()` en `habiles`.
- `scopePorVencer` en `habiles` (mismo `travelTo`):
  - una solicitud que vence el 5.º día hábil (`2026-12-10`) a las 18:00 SÍ aparece en `porVencer()`;
  - una vencida no aparece;
  - `porVencer(2)` incluye una que vence el `2026-12-04 10:00` (2 hábiles) y excluye una que vence el `2026-12-07 10:00` (3 hábiles).
- Los tests existentes de `SolicitudTest`, `PlazoLegalTest` y `BrechaPlazoTest` siguen verdes sin tocarlos.

Verificación de la Tarea 2 (primero `--rojo`):
`./vendor/bin/pest tests/Privacidad/PlazoDiasHabilesTest.php tests/Privacidad/SolicitudTest.php tests/Privacidad/Ciclo/PlazoLegalTest.php tests/Privacidad/BrechaPlazoTest.php`

## Tarea 3: comando `privacidad:avisar-vencimientos` y su agenda
### Configuración
`config/privacidad.php`, bloque `'avisos_plazo'`:
- `hora` → `env('PRIVACIDAD_AVISOS_PLAZO_HORA', '')`. Vacía significa que no se agenda;
- `permiso` → `trim((string) env('PRIVACIDAD_AVISOS_PLAZO_PERMISO')) ?: 'arcop.resolver'`;
- `correos` → `VariableDeEntorno::lista(env('PRIVACIDAD_AVISOS_PLAZO_CORREOS'), [])` (lista separada por comas, con trim y sin vacías).

### Destinatarios
Contrato `src/Privacidad/Contratos/ResuelveDestinatariosDeAvisos.php` con `destinatarios(): iterable` (notificables o direcciones).
En `register()`: `$this->app->bind(ResuelveDestinatariosDeAvisos::class, DestinatariosDeAvisosDePlazo::class)`, igual que
`ResuelveTitularesVencidos` (`MuniSharedServiceProvider.php:62-65`). Implementación por omisión `DestinatariosDeAvisosDePlazo`:
- Usuarios con el permiso configurado, solo si
  `$modelo = config('auth.providers.users.model'); is_string($modelo) && class_exists($modelo) && method_exists($modelo, 'scopePermission')`.
  Se consultan con el scope `permission()` de spatie.
- Se atrapa SOLO `Spatie\Permission\Exceptions\PermissionDoesNotExist` (referenciada con `class_exists`, nunca `\Throwable`): se
  trata como «sin usuarios». Un error real de base de datos no se convierte en «sin destinatarios».
- Se le suman las direcciones de `correos`, normalizadas a minúsculas, y se descartan las que no pasan
  `filter_var(FILTER_VALIDATE_EMAIL)` y las que ya tiene un usuario notificable (la deduplicación compara contra
  `strtolower($usuario->routeNotificationFor('mail'))`).

### Comando `src/Privacidad/Console/AvisarVencimientosCommand.php`
Firma `privacidad:avisar-vencimientos`:
- `privacidad.sistema` vacío (tras `trim`) → error `PRIVACIDAD_SISTEMA no está configurado` y exit 1.
- Toma las solicitudes pendientes del `privacidad.sistema` actual que estén en `PorVencer` o `Vencida`, según `PlazoLegal::de`.
  Prefiltro SQL, igual en las dos unidades y sin cota inferior:
  `pendientes()->where('sistema', …)->where('vence_en', '<', $cal->sumar(now()->startOfDay(), PlazoLegal::DIAS_POR_VENCER + 1)->startOfDay())`;
  después se filtra con `PlazoLegal::de`.
- Sin solicitudes: `No hay solicitudes por vencer ni vencidas.` y exit 0, sin enviar nada.
- Con solicitudes y sin destinatarios: error `No hay destinatarios para el aviso de plazos: configurar PRIVACIDAD_AVISOS_PLAZO_CORREOS o asignar el permiso <permiso>.`
  y exit 1 (FAILURE). Nunca un éxito silencioso.
- Con solicitudes y destinatarios: UNA notificación por destinatario (`AvisoDeVencimientos`, extiende `SystemNotification`).
  - `public readonly array $filas`: una lista de filas con exactamente las claves `id`, `sistema`, `estado`, `dias`, `unidad`.
    `estado` es `EstadoDePlazo::etiqueta()` (`'Por vencer'` o `'Vencida'`) y `dias` es `int`.
  - El correo muestra los días con su unidad y con singular: `3 días hábiles`, `1 día hábil`, `-1 día corrido`, `-2 días corridos`.
  - Asunto: `Solicitudes ARCOP por vencer o vencidas (<sistema>)`. El correo no lleva nombre, documento, detalle, solicitante,
    verificación ni ninguna relación del titular.
  - Las direcciones sueltas van por `Notification::route('mail', …)`.
  - Al final se imprime `Aviso enviado a N destinatarios por M solicitudes.` y, si hubo direcciones descartadas, solo cuántas.
    Nunca direcciones.

### Provider
- Registra el comando junto a los demás.
- `agendarAvisosDePlazo()`, con el mismo patrón que `agendarRetencion()` (`MuniSharedServiceProvider.php:301-323`):
  `callAfterResolving(Schedule)`, la hora se lee dentro del callback, `dailyAt` solo si hay hora, y `withoutOverlapping()->onOneServer()`.
- La hora se valida con `/\A([01]\d|2[0-3]):[0-5]\d\z/`. Si no calza, `Log::warning` sin incluir la hora y no se agenda.

### Fixtures de test
- `tests/Privacidad/Fixtures/UsuarioConPermisos.php`: `class UsuarioConPermisos extends Illuminate\Foundation\Auth\User { use HasRoles, Notifiable; protected $table = 'usuarios_con_permisos'; protected $guarded = []; }`.
- Las tablas NO se crean en `beforeEach` (`TestCase` usa `RefreshDatabase` y en MariaDB un DDL hace commit implícito). Van como
  migraciones en `tests/Privacidad/Fixtures/migrations/`, que `TestCase::defineDatabaseMigrations()` (`tests/TestCase.php:90-93`)
  ya carga (si el constructor comprueba que no es así, lo reporta y no toca `TestCase.php`):
  - una migración crea `usuarios_con_permisos` (id, name, email único y timestamps), protegida con `Schema::hasTable('usuarios_con_permisos')`;
  - otra ejecuta `(require base_path('vendor/spatie/laravel-permission/database/migrations/create_permission_tables.php.stub'))->up()`,
    protegida con `Schema::hasTable(config('permission.table_names.permissions'))`.
- En el `beforeEach` de `AvisarVencimientosTest` quedan solo `forgetCachedPermissions()` y
  `config(['auth.providers.users.model' => UsuarioConPermisos::class])`. El permiso se crea con `guard_name` `web`.

### Tests
`tests/Privacidad/AvisarVencimientosTest.php` (`Notification::fake()`, datos ficticios):
- Una `PorVencer`, una `Vencida`, una `EnPlazo` y una resuelta, más una de otro `sistema`:
  - se notifica una sola vez a cada destinatario;
  - con usuarios: `Notification::assertSentTo(..., fn ($n) => collect($n->filas)->pluck('id')->sort()->values()->all() === [...])`
    con exactamente las ids de las dos primeras; con direcciones sueltas, `assertSentOnDemand`.
- `$filas`: cada fila tiene exactamente las 5 claves; `estado` es `'Por vencer'` o `'Vencida'` (string) y `dias` es `int`.
- Prefiltro con `travelTo('2026-12-02 10:00')`, en las dos unidades:
  - `habiles`: una solicitud que vence el `2026-12-10 18:00` (5.º día hábil) aparece en el aviso y en `porVencer()`;
  - `corridos`: una que vence el `2026-12-07 18:00` (5.º día corrido) aparece en el aviso y `PlazoLegal::de` la da como `PorVencer`.
    En `corridos` NO se afirma nada sobre `porVencer()` (ver «Fuera de alcance»).
- Correo renderizado de verdad, sin fake de vistas: se corre el comando y se toma
  `Notification::sent($usuario, AvisoDeVencimientos::class)->first()->toMail($usuario)->render()`, pasado por
  `html_entity_decode($html, ENT_QUOTES|ENT_HTML5, 'UTF-8')` antes de afirmar:
  - contiene las ids y `días hábiles` cuando la unidad es `habiles`;
  - NO contiene `Paredes`, `11.111.111-1` ni el texto de `detalle`;
  - formatos de singular y plural: `1 día hábil`, `3 días hábiles`, `-1 día corrido`, `-2 días corridos`.
- Destinatarios:
  - un usuario con el permiso `arcop.resolver` recibe el aviso y uno sin el permiso no;
  - si el permiso no existe en la base, el comando no lanza excepción y usa solo `correos`;
  - un modelo de usuarios sin `HasRoles` (`config(['auth.providers.users.model' => <clase sin HasRoles>])`): no lanza excepción y usa solo `correos`;
  - usuario `a@ejemplo.test` con permiso y `correos` = `A@ejemplo.test` → un solo envío;
  - una dirección inválida en `correos` se descarta y la salida informa solo el conteo;
  - con otra implementación de `ResuelveDestinatariosDeAvisos` enlazada en el contenedor, el comando notifica a sus destinatarios.
- Sin solicitudes → exit 0, sin notificaciones y con el mensaje de «No hay solicitudes».
- Con solicitudes y sin destinatarios → exit 1, con el mensaje de error y sin notificaciones.
- `privacidad.sistema` vacío → exit 1 con `PRIVACIDAD_SISTEMA no está configurado`.
- La salida de consola no contiene ninguna dirección de correo (usar `correos` = `aviso@ejemplo.test` y comprobar que no aparece).
- Agenda (mismo estilo que `RetencionProgramadaTest`):
  - con `privacidad.avisos_plazo.hora` vacía, `schedule` no lista el comando;
  - con `'07:30'`, lo lista una vez, `dailyAt` 07:30, con `withoutOverlapping` y `onOneServer`;
  - con `'25:00'`, el aviso no se agenda y la retención sí se sigue listando.
- `tests/Privacidad/ConfigEnvVaciaTest.php` (existente), con `configDePrivacidadConEntorno()`: agrega los casos
  `PRIVACIDAD_AVISOS_PLAZO_PERMISO=` vacío (da `'arcop.resolver'`) y `PRIVACIDAD_AVISOS_PLAZO_CORREOS=` vacío (da `[]`).

Verificación de la Tarea 3 (primero `--rojo`):
`./vendor/bin/pest tests/Privacidad/AvisarVencimientosTest.php tests/Privacidad/RetencionProgramadaTest.php tests/Privacidad/ConfigEnvVaciaTest.php`

## Tarea 4: documentación y changelog
- `CHANGELOG.md`: crear `## [Sin publicar]` entre el encabezado y `## [1.27.4]`, con la subsección `### Agregado`. Explica:
  - `PRIVACIDAD_PLAZO_UNIDAD`, que por omisión es `corridos`, sin cambio de comportamiento;
  - la advertencia explícita: no activar `PRIVACIDAD_PLAZO_UNIDAD=habiles` hasta actualizar laravel-arcop-panel, porque el panel
    mostraría días hábiles como si fueran corridos;
  - `config/feriados-chile.php`: la lista vive en el paquete, no se publica, y hay que renovarla con una versión nueva antes del 1 de enero;
  - el comando, la hora opt-in, el permiso y los correos;
  - que el plazo legal y la unidad los fija Jurídica y no el paquete.
- `docs/privacidad/modulo.md`: una sección corta con lo mismo, `APP_TIMEZONE=America/Santiago` (el calendario cuenta los días en
  `app.timezone`) y el ejemplo de `.env`, sin valores reales.

Verificación de la Tarea 4:
`bash -c 'grep -q "^## \[Sin publicar\]" CHANGELOG.md && grep -q "PRIVACIDAD_PLAZO_UNIDAD" CHANGELOG.md && grep -q "privacidad:avisar-vencimientos" docs/privacidad/modulo.md && grep -q "feriados-chile" CHANGELOG.md && grep -q "laravel-arcop-panel" CHANGELOG.md && grep -q "APP_TIMEZONE=America/Santiago" docs/privacidad/modulo.md'`

## Verificación final
- `bash $S/verificar.sh arcop-plazo-habiles final './vendor/bin/pest tests/Privacidad'` (incluye `ConfigEnvVaciaTest.php`).
- `bash $S/verificar.sh arcop-plazo-habiles final './vendor/bin/phpstan analyse --memory-limit=1G src/Privacidad src/MuniSharedServiceProvider.php'`, al nivel de `phpstan.neon` (level 5); no se exige 8.
- `bash $S/verificar.sh arcop-plazo-habiles final './vendor/bin/pint --test'`.
- `bash $S/verificar.sh arcop-plazo-habiles final 'red-team-fuzzer .'` y `bash $S/verificar.sh arcop-plazo-habiles final 'universal-pattern-detector --with-semgrep .'`.
- La suite completa, `test:mariadb` y PHPStan completo corren en GitHub con el PR, que publica el arquitecto.

## Fuera de alcance
- Cambiar el valor del plazo (30) o la unidad por omisión: lo decide Jurídica.
- laravel-arcop-panel: mostrar «N días hábiles» va en un plan aparte, después de publicar esta versión de shared.
- Plazo de notificación de brechas (`plazo_notificacion_brecha_dias`).
- Feriados regionales y elecciones no fijadas por ley a la fecha.
- Publicar `feriados-chile` con `publishes`: queda sin tag a propósito.
- Inconsistencia previa: una solicitud que vence hoy a una hora ya pasada da `PorVencer` (0 días) en `PlazoLegal` y
  cuenta como vencida en `scopeVencidas`. Ya pasa en `corridos` y no es una regresión de este plan.
- Inconsistencia previa en `corridos`: `scopePorVencer` (`whereBetween(now, now + 5 días)`) no incluye una solicitud que vence el
  5.º día a las 18:00 cuando ahora son las 10:00, aunque `PlazoLegal::de` la da `PorVencer` y el aviso sí la incluye. Queda
  como hoy; no se cambia el scope en `corridos`.

## Crítica
Plan consolidado tras tres rondas de crítica de Opus (r1, r2 y r3), todas incorporadas.
Críticos `copilot,deepseek,opus` (orden de dev-9e: gemini rota la sesión de César hasta que se instale agy-token-vuelta).

PLAN_LISTO
