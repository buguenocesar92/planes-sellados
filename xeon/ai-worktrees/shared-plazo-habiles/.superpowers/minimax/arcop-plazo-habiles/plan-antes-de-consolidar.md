# arcop-plazo-habiles: plazo ARCOP en días corridos o hábiles, con aviso de vencimiento

## Diagnóstico
Base: `origin/develop` `a27c91c` de laravel-muni-shared.

Hoy el plazo de respuesta de una solicitud ARCOP se cuenta solo en días corridos:
- `src/Privacidad/Solicitudes.php:102`: `vence_en = now()->addDays(config('privacidad.plazo_respuesta_dias'))`.
- `src/Privacidad/Modelos/Solicitud.php:78-81`: `diasRestantes()` usa `diffInDays` en días corridos.
- `src/Privacidad/Modelos/Solicitud.php:90-94`: `scopePorVencer` usa `now()->addDays($dias)`.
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
  - `resources/views/privacidad/**` (nuevo, si hace falta una vista de correo);
  - `tests/Privacidad/**`, `CHANGELOG.md` (sección `## [Sin publicar]`) y `docs/privacidad/modulo.md`.
- Prohibido:
  - Docker, `carga-segura`, `CARGA_MAX*`, `composer install/update/require`, `npm`, push, la suite completa y `claude-arquitecto.sh`;
  - editar `verificacion.txt` o el plan, y leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, uno por tarea, con hooks activos,
  sin `--no-verify` y sin atribución a una IA.
- No se relaja ni se borra ningún test existente. Los tests de `SolicitudTest` y `PlazoLegalTest` siguen pasando sin cambios,
  porque el valor por omisión es `corridos`.
- Ninguna salida (correo, log o consola) lleva nombre, documento, detalle, solicitante ni ninguna columna del titular.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: CalendarioDePlazos y feriados
- `config/privacidad.php`: clave nueva `'plazo_unidad' => env('PRIVACIDAD_PLAZO_UNIDAD', 'corridos')`. Solo acepta
  `corridos` o `habiles`. Cualquier otro valor lanza `InvalidArgumentException` al construir el calendario, con un mensaje que
  nombre la clave y los dos valores válidos. Si existe el patrón `VariableDeEntorno`, se sigue para leer el env.
- `config/feriados-chile.php` (nuevo, versionado):
  - forma `['2026' => ['2026-01-01', …], '2027' => [...]]` con los feriados nacionales de 2026 y 2027;
  - comentario de fuente al inicio (ley o decreto de cada feriado movible y la fecha de la consulta);
  - lista base que el constructor DEBE contrastar con una fuente oficial (bcn.cl o feriados.cl). Si alguna fecha difiere,
    corrige la lista y lo anota en el reporte:
    - 2026: 01-01, 04-03, 04-04, 05-01, 05-21, 06-21, 06-29, 07-16, 08-15, 09-18, 09-19, 10-12, 10-31, 11-01, 12-08, 12-25.
    - 2027: 01-01, 03-26, 03-27, 05-01, 05-21, 06-21, 06-28, 07-16, 08-15, 09-18, 09-19, 10-11, 10-31, 11-01, 12-08, 12-25.
  - Se publica con el tag de config del paquete, igual que `privacidad.php`. Si no hay tag, se carga con `mergeConfigFrom`.
- `src/Privacidad/Ciclo/CalendarioDePlazos.php` (final, inyectable, singleton en el provider):
  - `unidad(): string`;
  - `esHabil(CarbonInterface $dia): bool`: falso los sábados, los domingos y los feriados de la config;
  - `sumar(CarbonInterface $desde, int $dias): CarbonImmutable`:
    - `corridos` → `$desde->addDays($dias)`, idéntico a hoy;
    - `habiles` → avanza día a día desde el día siguiente a `$desde` y cuenta solo los días hábiles hasta juntar `$dias`.
      Conserva la hora de `$desde`;
  - `diasRestantes(CarbonInterface $hoy, CarbonInterface $vence): int`:
    - `corridos` → `(int) $hoy->startOfDay()->diffInDays($vence->startOfDay(), false)`, idéntico a hoy;
    - `habiles`:
      - si la fecha de `$vence` es igual o posterior a la de `$hoy` → cuenta los días hábiles del intervalo (hoy, vence],
        así que el mismo día da 0;
      - si es anterior → `-max(1, hábiles en (vence, hoy])`, para que una solicitud vencida nunca dé 0;
  - Año sin calendario: si una fecha cae en un año que no está en `feriados-chile.php`, el cálculo trata los días de ese año
    sin feriados (lunes a viernes son hábiles). Eso adelanta el vencimiento, que es lo conservador para el titular. Además deja
    UN `Log::warning` por año faltante y por proceso, con el texto `Feriados de Chile sin cargar para <año>`. No lanza excepción:
    registrar una solicitud ARCOP nunca puede fallar por el calendario.

Tests `tests/Privacidad/Ciclo/CalendarioDePlazosTest.php` (con `travelTo` donde haga falta):
- `corridos`: `sumar(2026-09-01 10:00, 30)` = `2026-10-01 10:00`.
- `habiles`:
  - `sumar(viernes 2026-09-11 10:00, 1)` = `2026-09-14 10:00` (lunes; salta el fin de semana);
  - `sumar(jueves 2026-09-17, 1)` = `2026-09-21` (salta el 18 y el 19 de septiembre y el domingo);
  - `sumar(2026-12-07, 1)` = `2026-12-09` (salta el feriado del 8 de diciembre);
  - `sumar(2026-12-01, 15)` = `2026-12-23` (con el 8-dic de por medio);
  - `sumar(2026-12-24, 1)` = `2026-12-28` (salta el 25, el sábado y el domingo);
- `diasRestantes` en `habiles`:
  - viernes → lunes siguiente = 1;
  - mismo día = 0;
  - vence el viernes y hoy es sábado = -1;
  - vence el lunes y hoy es el jueves siguiente = -3;
- `diasRestantes` en `corridos`: idéntico al cálculo actual, con 3 casos que incluyen uno negativo.
- Unidad inválida (`'semanas'`) → `InvalidArgumentException` con el nombre de la clave en el mensaje.
- Año sin calendario (2031): `sumar` trata el año sin feriados (`sumar(2031-01-03 viernes, 1)` = lunes 2031-01-06) y deja
  exactamente un `Log::warning` que contiene `2031`, aunque se llame dos veces.
- `config/feriados-chile.php`:
  - las fechas son `Y-m-d` válidas, sin duplicados y del año de su clave;
  - incluye 01-01, 05-01, 09-18, 09-19 y 12-25 de 2026 y de 2027.

Verificación de la Tarea 1 (primero `--rojo`):
`./vendor/bin/pest tests/Privacidad/Ciclo/CalendarioDePlazosTest.php`

## Tarea 2: el plazo de la solicitud respeta la unidad
- `Solicitudes.php:102`: `vence_en` = `CalendarioDePlazos::sumar(now(), plazo_respuesta_dias)`.
- `Solicitud::diasRestantes()` delega en `CalendarioDePlazos::diasRestantes(now(), vence_en)`.
- `scopePorVencer`: el límite superior es `CalendarioDePlazos::sumar(now(), $dias)` en vez de `now()->addDays($dias)`.
- `PlazoLegal::de` no cambia de firma: sigue usando `diasRestantes()` y el umbral `DIAS_POR_VENCER = 5`, que en `habiles`
  significa 5 días hábiles.
- `scopeVencidas` no cambia (`vence_en < now()` no depende de la unidad).

Tests nuevos en `tests/Privacidad/PlazoDiasHabilesTest.php`. Patrón de creación igual al de `PlazoLegalTest`, con
`PersonaDePrueba` y datos ficticios:
- `habiles` + 15 días + recibida el martes 2026-12-01 10:00 (`travelTo`) → `vence_en` = 2026-12-23 10:00, registrada por
  `Solicitudes`, con el mismo camino que usa `SolicitudTest`.
- `corridos` + 30 → el mismo resultado que hoy (2026-10-01 desde 2026-09-01).
- `PlazoLegal::de`:
  - en `habiles`, una solicitud que vence en 5 días hábiles pero en 7 corridos (cruza un fin de semana) → `PorVencer`;
  - la misma solicitud en `corridos` → `EnPlazo`.
- `scopePorVencer` en `habiles`: incluye la del caso anterior y excluye una que vence en 6 días hábiles.
- Los tests existentes de `SolicitudTest`, `PlazoLegalTest` y `BrechaPlazoTest` siguen verdes sin tocarlos.

Verificación de la Tarea 2 (primero `--rojo`):
`./vendor/bin/pest tests/Privacidad/PlazoDiasHabilesTest.php tests/Privacidad/SolicitudTest.php tests/Privacidad/Ciclo/PlazoLegalTest.php tests/Privacidad/BrechaPlazoTest.php`

## Tarea 3: comando `privacidad:avisar-vencimientos` y su agenda
- `config/privacidad.php`, bloque `'avisos_plazo'`:
  - `hora` → `env('PRIVACIDAD_AVISOS_PLAZO_HORA', '')`. Vacía significa que no se agenda;
  - `permiso` → `env('PRIVACIDAD_AVISOS_PLAZO_PERMISO', 'arcop.resolver')`;
  - `correos` → lista desde `env('PRIVACIDAD_AVISOS_PLAZO_CORREOS', '')`, separada por comas, con trim y descartando las vacías.
- Contrato `src/Privacidad/Contratos/ResuelveDestinatariosDeAvisos.php` con `destinatarios(): iterable`, que devuelve
  notificables o direcciones. Implementación por omisión `DestinatariosDeAvisosDePlazo`:
  - usuarios del modelo `config('auth.providers.users.model')` que tengan el permiso configurado, por el scope
    `permission()` de spatie, solo si la clase existe y el modelo tiene ese método;
  - si el permiso no existe (`PermissionDoesNotExist`), se trata como «sin usuarios», sin excepción;
  - se le suman las direcciones de `correos`, deduplicadas.
- `src/Privacidad/Console/AvisarVencimientosCommand.php`, firma `privacidad:avisar-vencimientos`:
  - Toma las solicitudes pendientes del `privacidad.sistema` actual que estén en `PorVencer` o `Vencida`, según `PlazoLegal::de`.
    Para no leer toda la tabla se consulta `pendientes()` filtrado por `sistema` y por `vence_en <= sumar(now(), DIAS_POR_VENCER)`.
  - Sin solicitudes: `No hay solicitudes por vencer ni vencidas.` y exit 0, sin enviar nada.
  - Con solicitudes y sin destinatarios: error `No hay destinatarios para el aviso de plazos: configurar PRIVACIDAD_AVISOS_PLAZO_CORREOS o asignar el permiso <permiso>.`
    y exit 1 (FAILURE). Nunca un éxito silencioso.
  - Con solicitudes y destinatarios: UNA notificación por destinatario (`AvisoDeVencimientos`, extiende `SystemNotification`)
    con una fila por solicitud: id, sistema, etiqueta del estado de plazo y días restantes con su unidad
    (`3 días hábiles`, `1 día hábil`, `-2 días corridos`, etc.).
    - Asunto: `Solicitudes ARCOP por vencer o vencidas (<sistema>)`.
    - El correo no lleva nombre, documento, detalle, solicitante, verificación ni ninguna relación del titular.
    - Las direcciones sueltas van por `Notification::route('mail', …)`.
    - Al final se imprime `Aviso enviado a N destinatarios por M solicitudes.` Solo los conteos, nunca direcciones.
- `MuniSharedServiceProvider`:
  - registra el comando junto a los demás;
  - agrega `agendarAvisosDePlazo()`, con el mismo patrón que `agendarRetencion()`: `callAfterResolving(Schedule)`, la hora se lee
    dentro del callback, `dailyAt` solo si hay hora, y `withoutOverlapping()->onOneServer()`.

Tests `tests/Privacidad/AvisarVencimientosTest.php` (`Notification::fake()`, datos ficticios):
- Una `PorVencer`, una `Vencida`, una `EnPlazo` y una resuelta, más una de otro `sistema`:
  - se notifica una sola vez a cada destinatario;
  - la notificación contiene exactamente las ids de las dos primeras.
- El correo renderizado (`toMail(...)->render()` o equivalente):
  - contiene las ids y `días hábiles` cuando la unidad es `habiles`;
  - NO contiene el nombre del titular (`Rocío Paredes`), su documento ni el `detalle` de la solicitud.
- Destinatarios:
  - un usuario de prueba con el permiso `arcop.resolver` recibe el aviso y uno sin el permiso no;
  - si el permiso no existe en la base, el comando no lanza excepción y usa solo `correos`.
- Sin solicitudes → exit 0, sin notificaciones y con el mensaje de «No hay solicitudes».
- Con solicitudes y sin destinatarios → exit 1, con el mensaje de error y sin notificaciones.
- La salida de consola no contiene ninguna dirección de correo (usar `correos` = `aviso@ejemplo.test` y comprobar que no aparece).
- Agenda:
  - con `privacidad.avisos_plazo.hora` vacía, `schedule` no lista el comando;
  - con `'07:30'`, lo lista una vez, `dailyAt` 07:30, con `withoutOverlapping` y `onOneServer`. Mismo estilo que
    `RetencionProgramadaTest`.

Verificación de la Tarea 3 (primero `--rojo`):
`./vendor/bin/pest tests/Privacidad/AvisarVencimientosTest.php tests/Privacidad/RetencionProgramadaTest.php`

## Tarea 4: documentación y changelog
- `CHANGELOG.md`, `## [Sin publicar]`, sección «Agregado». Explica:
  - `PRIVACIDAD_PLAZO_UNIDAD`, que por omisión es `corridos`, sin cambio de comportamiento;
  - `config/feriados-chile.php`, que hay que renovar cada año antes del 1 de enero;
  - el comando, la hora opt-in, el permiso y los correos;
  - que el plazo legal y la unidad los fija Jurídica y no el paquete.
- `docs/privacidad/modulo.md`: una sección corta con lo mismo y el ejemplo de `.env`, sin valores reales.

Verificación de la Tarea 4:
`bash -c 'grep -q "^## \[Sin publicar\]" CHANGELOG.md && grep -q "PRIVACIDAD_PLAZO_UNIDAD" CHANGELOG.md && grep -q "privacidad:avisar-vencimientos" docs/privacidad/modulo.md && grep -q "feriados-chile" CHANGELOG.md && grep -q "APP_TIMEZONE=America/Santiago" docs/privacidad/modulo.md'`

## Correcciones r2 (crítica de Opus, ronda 2; MANDAN sobre r1 y el texto anterior)
1. Umbral, con `travelTo('2026-12-02 10:00')`:
   - una solicitud que vence el 2026-12-10 10:00 → `diasRestantes()` = 5 en `habiles` (`PorVencer`) y 8 en
     `corridos` (`EnPlazo`);
   - una que vence el 2026-12-11 10:00 queda fuera de `porVencer()` en `habiles`.
   Reemplaza los números de la corrección 13 de r1.
2. Prefiltro del comando, en las dos unidades:
   `pendientes()->where('sistema', …)->where('vence_en', '<', $cal->sumar(now()->startOfDay(), DIAS_POR_VENCER + 1)->startOfDay())`,
   sin cota inferior, y después se filtra con `PlazoLegal::de`. El test de 10:00 contra 18:00 del 5.º día se repite
   en `corridos`.
3. `scopePorVencer` en `habiles`:
   `->where('vence_en', '>=', now())->where('vence_en', '<', $cal->sumar(now()->startOfDay(), $dias + 1)->startOfDay())`,
   respetando el parámetro `$dias`. Tests:
   - una vencida no aparece;
   - `porVencer(2)` excluye una que vence en 3 días hábiles.
4. Zona horaria:
   - `config(['app.timezone' => 'America/Santiago'])`;
   - `sumar(CarbonImmutable::parse('2026-12-03 22:30', 'America/Santiago'), 1)`, pasado a Santiago y formateado
     `Y-m-d H:i`, da `'2026-12-04 22:30'`.
   Reemplaza el caso del 7 de diciembre.
5. En `config/privacidad.php`, con las variables vacías:
   - `'plazo_unidad' => strtolower(trim((string) env('PRIVACIDAD_PLAZO_UNIDAD'))) ?: 'corridos'`;
   - `'permiso' => trim((string) env('PRIVACIDAD_AVISOS_PLAZO_PERMISO')) ?: 'arcop.resolver'`;
   - `'correos' => VariableDeEntorno::lista(env('PRIVACIDAD_AVISOS_PLAZO_CORREOS'), [])`.
   Los tres casos vacíos van a `tests/Privacidad/ConfigEnvVaciaTest.php`, que se suma a las rutas permitidas y a la
   verificación de las tareas 1 y 3.
6. La validación de la unidad vive en `unidad()`, que `sumar`, `diasRestantes` y `esHabil` llaman primero. Test: con
   `config(['privacidad.plazo_unidad' => 'semanas'])`, `app(CalendarioDePlazos::class)->sumar(now(), 1)` lanza
   `InvalidArgumentException` con `privacidad.plazo_unidad`, `corridos` y `habiles` en el mensaje.
7. En `register()`, `$this->app->bind(ResuelveDestinatariosDeAvisos::class, DestinatariosDeAvisosDePlazo::class)`,
   igual que `ResuelveTitularesVencidos` (`MuniSharedServiceProvider.php:62-65`). Test: con otra implementación
   enlazada, el comando notifica a sus destinatarios.
8. Fixture:
   - `UsuarioConPermisos extends Illuminate\Foundation\Auth\User { use HasRoles, Notifiable; protected $table = 'usuarios_con_permisos'; protected $guarded = []; }`;
   - el `beforeEach` crea esa tabla (id, name, email único y timestamps), ejecuta el `up()` del stub
     `vendor/spatie/laravel-permission/database/migrations/create_permission_tables.php.stub` y llama a
     `forgetCachedPermissions()`;
   - la deduplicación compara contra `strtolower($usuario->routeNotificationFor('mail'))`.
9. El correo se prueba renderizado:
   - con `Notification::sent($usuario, AvisoDeVencimientos::class)->first()->toMail($usuario)->render()`, después de
     correr el comando;
   - con `html_entity_decode($html, ENT_QUOTES|ENT_HTML5, 'UTF-8')` antes de afirmar;
   - exige que aparezcan las ids y que no aparezcan `Paredes`, `11.111.111-1` ni el texto de `detalle`.
10. `Solicitudes` recibe `private readonly ?CalendarioDePlazos $calendario = null` al final del constructor y usa
    `$this->calendario ?? app(CalendarioDePlazos::class)`.
11. Sin `publishes` para `feriados-chile`: la lista vive en el paquete y se renueva publicando una versión nueva. Se
    documenta en el CHANGELOG y en `modulo.md`.
12. La hora de la agenda se valida con `/\A([01]\d|2[0-3]):[0-5]\d\z/`. Si no calza, `Log::warning` sin la hora y
    no se agenda. Test con `'25:00'`: el aviso no se agenda y la retención sí se sigue listando.
13. Singular: «1 día hábil», «-1 día corrido» y «3 días hábiles», con sus tests de formato.

## Verificación final
- `bash $S/verificar.sh arcop-plazo-habiles final './vendor/bin/pest tests/Privacidad'`.
- `bash $S/verificar.sh arcop-plazo-habiles final './vendor/bin/phpstan analyse --memory-limit=1G src/Privacidad src/MuniSharedServiceProvider.php'`, al nivel de `phpstan.neon` (level 5); no se exige 8.
- `bash $S/verificar.sh arcop-plazo-habiles final './vendor/bin/pint --test'`.
- `bash $S/verificar.sh arcop-plazo-habiles final 'red-team-fuzzer .'` y `bash $S/verificar.sh arcop-plazo-habiles final 'universal-pattern-detector --with-semgrep .'`.
- La suite completa, `test:mariadb` y PHPStan completo corren en GitHub con el PR, que publica el arquitecto.

## Fuera de alcance
- Cambiar el valor del plazo (30) o la unidad por omisión: lo decide Jurídica.
- laravel-arcop-panel: mostrar «N días hábiles» va en un plan aparte, después de publicar esta versión de shared.
- Plazo de notificación de brechas (`plazo_notificacion_brecha_dias`).
- Feriados regionales y elecciones no fijadas por ley a la fecha.
- Inconsistencia previa: una solicitud que vence hoy a una hora ya pasada da `PorVencer` (0 días) en `PlazoLegal` y
  cuenta como vencida en `scopeVencidas`. Ya pasa en `corridos` y no es una regresión de este plan.

## Correcciones de la crítica r1 (Opus, `critica-plan.md`). MANDAN sobre el texto anterior.
1. Feriados: la forma es `return ['fechas' => ['2026-01-01', …]];`, una lista plana. `CalendarioDePlazos` la agrupa por año.
   La razón: `mergeConfigFrom` usa `array_merge` y renumera las claves enteras `2026` y `2027`.
   Test: leer `config('feriados-chile.fechas')` después del provider, nunca con `require`. Un calendario resuelto del
   contenedor da `sumar(2026-12-07, 1)` = 2026-12-09.
2. Registro:
   - en `register()`: `$this->mergeConfigFrom(__DIR__.'/../config/feriados-chile.php', 'feriados-chile')`;
   - en `publicarConfiguraciones()`: un `publishes` nuevo con el tag `feriados-chile-config`.
3. Prefiltro SQL. En `habiles`, `scopePorVencer` y el comando usan
   `vence_en < sumar(now()->startOfDay(), DIAS_POR_VENCER + 1)->startOfDay()`. El comando filtra después con `PlazoLegal::de`.
   - En `corridos`, `scopePorVencer` queda EXACTAMENTE como hoy.
   - Test obligatorio: `travelTo` a las 10:00 y una solicitud que vence el 5.º día hábil a las 18:00 → aparece en
     `porVencer()` y en el aviso.
4. Carbon: la primera línea de cada método del calendario es `$x = CarbonImmutable::instance($x)`.
   Test: un `Carbon` mutable que se pasa no cambia, y el retorno es `CarbonImmutable`.
5. Nada de llamadas estáticas:
   - en `Solicitud`: `app(CalendarioDePlazos::class)->…`;
   - en `Solicitudes`: el calendario se inyecta por constructor (`Solicitudes.php:14-18`).
6. Sin estado entre llamadas: la unidad y los feriados se leen de config en cada método. El memo de años ya avisados es
   una propiedad de instancia: un aviso por año y por instancia del calendario, no por proceso.
7. Zona horaria:
   - el calendario convierte todo a `config('app.timezone')` y lo dice en el docblock;
   - test con `config(['app.timezone' => 'America/Santiago'])`: recibida el 2026-12-07 a las 22:30 hora de Chile, en `habiles` + 1 → 2026-12-09;
   - `modulo.md` documenta `APP_TIMEZONE=America/Santiago`.
8. Infraestructura de los tests de destinatarios:
   - fixture `tests/Privacidad/Fixtures/UsuarioConPermisos.php`, con `HasRoles` y tabla propia;
   - el `beforeEach` de `AvisarVencimientosTest` crea esa tabla y las de spatie, con el stub
     `vendor/spatie/laravel-permission/database/migrations/create_permission_tables.php.stub`;
   - `config(['auth.providers.users.model' => UsuarioConPermisos::class])`;
   - el permiso se crea con `guard_name` `web`;
   - el soporte se detecta con `method_exists($modelo, 'scopePermission')`.
9. Correo SIN vista: el `MailMessage` se arma con `->subject()`, `->line()` y `->greeting()`, sin `correo()` ni archivos en
   `resources/views`. Test que renderiza de verdad: `(new AvisoDeVencimientos(...))->toMail($n)->render()`, sin fake de vistas.
10. `privacidad.sistema` vacío (tras `trim`) → error `PRIVACIDAD_SISTEMA no está configurado` y exit 1, con su test.
11. Destinatarios:
    - las direcciones se normalizan a minúsculas;
    - de `correos` se descartan las que ya tiene un usuario notificable y las que no pasan `filter_var(FILTER_VALIDATE_EMAIL)`;
      la salida informa solo cuántas se descartaron;
    - test: usuario `a@ejemplo.test` con permiso y `correos` = `A@ejemplo.test` → un solo envío.
12. `AvisoDeVencimientos` expone `public readonly array $filas`, una lista de `['id','sistema','estado','dias','unidad']`:
    - con usuarios, el test usa `Notification::assertSentTo(..., fn ($n) => collect($n->filas)->pluck('id')->sort()->values()->all() === [...])`;
    - con direcciones sueltas, `assertSentOnDemand`;
    - un test exige que cada fila tenga exactamente esas 5 claves.
13. Tarea 2 con el tiempo fijo:
    - `travelTo('2026-12-02 10:00')`;
    - una solicitud que vence el miércoles 2026-12-09 a las 10:00: son 5 hábiles (el 8-dic es feriado) y 7 corridos;
    - en `habiles` da `PorVencer` y en `corridos`, `EnPlazo`.
14. CHANGELOG: crear `## [Sin publicar]` entre el encabezado y `## [1.27.4]`, con la subsección `### Agregado`.
15. Feriados:
    - la cabecera de `config/feriados-chile.php` cita la norma de cada feriado móvil: Ley 19.668 (San Pedro y San Pablo,
      12-oct), Ley 20.299 (31-oct) y Ley 21.357 (21-jun);
    - si el constructor no consultó una fuente en línea, el reporte lo dice con el texto literal «lista no contrastada en
      línea»;
    - el arquitecto ya contrastó las fechas móviles con el crítico: Viernes Santo 2026-04-03 y 2027-03-26, San Pedro 2027
      el 28-jun y 12-oct 2027 el 11.
16. Verificación final con `universal-pattern-detector --with-semgrep .` y PHPStan a level 5. Ya está corregido arriba.
17. Una solicitud que vence hoy a una hora pasada: ver «Fuera de alcance».

## Crítica
Ronda 1: OBJECIONES de opus (17), todas incorporadas en la sección anterior. Críticos `copilot,deepseek,opus` (orden de dev-9e: gemini rota la sesión de César hasta que se instale agy-token-vuelta).

PLAN_LISTO
