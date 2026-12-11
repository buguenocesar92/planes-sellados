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
  - `src/Privacidad/**` (incluye `src/Privacidad/Console/DiagnosticoCommand.php`, existente), `config/privacidad.php` y
    `config/feriados-chile.php` (nuevo);
  - `src/MuniSharedServiceProvider.php`;
  - `tests/Privacidad/**` (incluye `tests/Privacidad/Fixtures/**`, `tests/Privacidad/Fixtures/migrations/**`,
    `tests/Privacidad/ConfigEnvVaciaTest.php` y `tests/Privacidad/DiagnosticoAdopcionTest.php`, existente, al que solo se le AGREGAN casos);
  - `tests/Testing/AssertNingunPermisoHuerfanoTest.php`, con un ÚNICO cambio (ver Tarea 3, «Fixtures de test»), más los archivos
    que aparezcan en el `grep` previo a la Tarea 3, con ese mismo cambio y nada más;
  - `CHANGELOG.md` (sección `## [Sin publicar]`) y `docs/privacidad/modulo.md`.
- Sin vistas: el correo se arma con `MailMessage` (`->subject()`, `->greeting()`, `->line()`), sin `correo()` ni archivos en `resources/views`.
- Prohibido:
  - Docker, `carga-segura`, `CARGA_MAX*`, `composer install/update/require`, `npm`, push y `claude-arquitecto.sh`;
  - la suite completa, SALVO `./vendor/bin/pest` (SQLite en memoria) de la «Verificación final»; `test:mariadb` sigue prohibido;
  - editar `verificacion.txt` o el plan, y leer `.env`.
- Commits: `git -c core.fsmonitor=false commit --only -m '<español, con el porqué>' -- <rutas>`, uno por tarea, con hooks activos,
  sin `--no-verify` y sin atribución a una IA.
- No se relaja ni se borra ningún test existente. Los tests de `SolicitudTest`, `PlazoLegalTest` y `BrechaPlazoTest` siguen
  pasando sin cambios, porque el valor por omisión es `corridos`.
- Ninguna salida (correo, log o consola) lleva nombre, documento, detalle, solicitante ni ninguna columna del titular.
  La consola imprime solo conteos, nunca direcciones.
- Minimización (Ley 21.719): `privacidad:avisar-vencimientos` carga SOLO las columnas `id`, `sistema`, `estado` y `vence_en`
  (`->get(['id', 'sistema', 'estado', 'vence_en'])`). Nunca carga modelos `Solicitud` completos, que traen `detalle`,
  `verificacion_identidad` y `fundamento_resolucion` cifrados, ni sus relaciones.
- En los tests, `Artisan::output()` se lee UNA sola vez por cada `Artisan::call`: llama a `BufferedOutput::fetch()`
  (`vendor/laravel/framework/src/Illuminate/Console/Application.php:205-210`), que vacía el buffer, y una segunda lectura da `''`.
- `ARQ_REPLAN_AUTO=0`.

## Tarea 1: CalendarioDePlazos y feriados
### Configuración
- `config/privacidad.php`: clave nueva `'plazo_unidad' => strtolower(trim((string) env('PRIVACIDAD_PLAZO_UNIDAD'))) ?: 'corridos'`.
  Solo vale `corridos` o `habiles` (la validación vive en `unidad()`, ver abajo).
- `config/feriados-chile.php` (nuevo, versionado):
  - forma: lista plana, `return ['fechas' => ['2026-01-01', …, '2027-12-25']];`, con los feriados nacionales de 2026 y 2027.
    No se usan claves por año: `mergeConfigFrom` usa `array_merge` y renumera las claves enteras;
  - cabecera con la fuente: la norma de cada feriado móvil (Ley 19.668 para San Pedro y San Pablo y el 12-oct, Ley 20.299 para el
    31-oct, Ley 21.357 para el 21-jun, Ley 20.983 para el viernes 17 de septiembre cuando el 18 y el 19 caen sábado y domingo), las
    URL de las fuentes de abajo y la fecha de la consulta;
  - lista base que el constructor DEBE contrastar con una fuente oficial (bcn.cl o feriados.cl). Si alguna fecha difiere,
    corrige la lista y lo anota en el reporte. Si no consultó una fuente en línea, el reporte dice con el texto literal
    «lista no contrastada en línea».
  - El arquitecto contrastó la lista COMPLETA de 2026 y de 2027 el 2026-12-06 contra feriados.cl (https://www.feriados.cl/ para
    2026 y https://www.feriados.cl/2027.php para 2027, que citan la ley de cada fecha) y la regla del 17 de septiembre contra el
    texto de la Ley 20.983 en LeyChile (https://www.bcn.cl/leychile/navegar?idNorma=1098384): «Declárase feriado el día viernes
    17 de septiembre, cada vez que el 18 y el 19 de septiembre de aquel año coincidan con sábado y domingo». En 2027 el 18 cae
    sábado y el 19 domingo, así que el **viernes 2027-09-17 es feriado** y se agrega; en 2026 el 18 cae viernes y no aplica.
    Ley 20.215: el 17 de septiembre es feriado cuando cae lunes, y el 20 cuando cae viernes (es decir, con el 18 y el 19 en martes
    y miércoles, o en miércoles y jueves, respectivamente). Ninguno aplica en 2026 (el 18 cae viernes) ni en 2027 (el 18 cae sábado,
    y rige la Ley 20.983 para el viernes 17). El arquitecto confirmó esa regla el 2026-12-06 con la ficha de la Ley 20.215 en
    LeyChile (https://www.bcn.cl/leychile/navegar?idNorma=264651), que declara feriado «el día lunes 17 o el día viernes 20 de dicho
    mes, según el caso». El constructor contrasta el 17 y el 20 de septiembre de 2026 y 2027 contra ese texto en LeyChile, y la
    cabecera de `config/feriados-chile.php` cita la Ley 20.215 con esa redacción y la Ley 20.983 para el 17 de 2027.
    - 2026 (16 fechas): 01-01, 04-03, 04-04, 05-01, 05-21, 06-21, 06-29, 07-16, 08-15, 09-18, 09-19, 10-12, 10-31, 11-01, 12-08, 12-25.
    - 2027 (17 fechas): 01-01, 03-26, 03-27, 05-01, 05-21, 06-21, 06-28, 07-16, 08-15, 09-17, 09-18, 09-19, 10-11, 10-31, 11-01, 12-08, 12-25.
  - Registro: SOLO `$this->mergeConfigFrom(__DIR__.'/../config/feriados-chile.php', 'feriados-chile')` en `register()`. No hay
    `publishes` ni tag para este archivo: la lista vive en el paquete y se renueva publicando una versión nueva.
- `MuniSharedServiceProvider::register()`: `CalendarioDePlazos` como singleton (`$this->app->singleton(...)`, nunca `bind`): el memo
  de años avisados vive en la instancia, y con `bind` cada `app(CalendarioDePlazos::class)` de `Solicitud::diasRestantes()` crearía
  una nueva, así que el panel dejaría un `Log::warning` por fila y por petición.

### Clase `src/Privacidad/Ciclo/CalendarioDePlazos.php`
Final, inyectable, **sin dependencias en el constructor** (no declara constructor o lo declara vacío), de modo que
`new CalendarioDePlazos()` crea una instancia válida e independiente del singleton. Convierte todo instante a `config('app.timezone')` (el docblock de la clase lo dice). La primera línea de
`esHabil`, `sumar` y `diasRestantes` llama a `$this->unidad()` y la siguiente es `$x = CarbonImmutable::instance($x)->setTimezone(config('app.timezone'))`
para su argumento instante; en `diasRestantes` se convierten **ambos**, `$hoy` en la línea 2 y `$vence` en la línea 3, y desde ahí
solo se usan las variables convertidas (nunca `$vence->startOfDay()` sobre el original),
de modo que un `Carbon` mutable pasado por el llamador no cambia y el retorno de `sumar` es `CarbonImmutable`. No guarda estado entre
llamadas: la unidad y los feriados se leen de config en cada método (la única propiedad es el memo de años ya avisados).
- `public function unidad(): string`: lee `config('privacidad.plazo_unidad')`. Si no es `corridos` ni `habiles`, lanza `InvalidArgumentException`
  con un mensaje que contiene `privacidad.plazo_unidad`, `corridos` y `habiles`.
- Métodos públicos: `unidad`, `esHabil`, `sumar`, `diasRestantes` y `tieneFeriadosDe`; el resto es privado.
- `esHabil(CarbonInterface $dia): bool`: falso los sábados, los domingos y las fechas de `config('feriados-chile.fechas')`.
- `sumar(CarbonInterface $desde, int $dias): CarbonImmutable`:
  - `corridos` → `$desde->addDays($dias)`, idéntico a hoy, donde `$desde` es la variable YA convertida a `CarbonImmutable` en
    `app.timezone` (segunda línea del método), nunca el argumento original del llamador;
  - `habiles` con `$dias <= 0` → devuelve el `$desde` ya convertido, sin iterar (`plazo_respuesta_dias` se lee con
    `VariableDeEntorno::entero`, `config/privacidad.php:24`, que acepta 0 y negativos);
  - `habiles` con `$dias > 0` → avanza día a día desde el día siguiente a `$desde` y cuenta solo los días hábiles hasta juntar `$dias`
    (condición de corte `$contados < $dias`, nunca `!==`).
    Conserva la hora de `$desde`. Avanza y compara por fecha calendario (`addDay()` y `toDateString()`), nunca por diferencia de
    horas ni con `startOfDay()` como punto de comparación: en `America/Santiago` el horario de verano empieza a las 24:00 del
    primer sábado de septiembre, y ese día la medianoche no existe.
- `diasRestantes(CarbonInterface $hoy, CarbonInterface $vence): int`:
  - `corridos` → `(int) $hoy->startOfDay()->diffInDays($vence->startOfDay(), false)`, idéntico a hoy;
  - `habiles`:
    - las fechas se comparan y recorren con `toDateString()` y `addDay()`, nunca por diferencia de horas (ver `sumar`);
    - si la fecha de `$vence` es igual o posterior a la de `$hoy` → cuenta los días hábiles del intervalo (hoy, vence], así que
      el mismo día da 0;
    - si es anterior → `-max(1, hábiles en (vence, hoy])`, para que una solicitud vencida nunca dé 0.
- `tieneFeriadosDe(int $anio): bool` (pública): verdadero si el año está cargado (definición abajo). No llama a `unidad()`
  ni deja log; la usan el cálculo y `privacidad:diagnostico` (Tarea 3), para que la regla de «año cargado» viva en un solo lugar.
- Año cargado: un año está cargado si `config('feriados-chile.fechas')` contiene al menos una fecha `Y-m-d` de ese año.
  Si una fecha cae en un año no cargado, el cálculo trata los días de ese año sin feriados (lunes a viernes son hábiles). Eso
  adelanta el vencimiento, que es lo conservador para el titular. Además deja UN `Log::warning` por año faltante y por instancia
  del calendario (memo en una propiedad de instancia, no por proceso), con el texto `Feriados de Chile sin cargar para <año>`.
  No lanza excepción por un año sin feriados: registrar una solicitud ARCOP no falla por feriados faltantes; sí falla, a
  propósito, por una unidad inválida (`unidad()` lanza `InvalidArgumentException`, y por ahí pasan `Solicitudes::registrar`,
  `Solicitud::diasRestantes()` —o sea `PlazoLegal::de` y el semáforo del panel— y `scopePorVencer`). Ese fallo inmediato se
  conserva; para que no llegue de sorpresa, `privacidad:diagnostico` lo detecta antes (Tarea 3, «Diagnóstico»).

### Tests
`tests/Privacidad/Ciclo/CalendarioDePlazosTest.php` (con `travelTo` donde haga falta). Convenciones de todos los tests del plan,
salvo que el caso diga otra cosa:
- cada caso fija la unidad con `config(['privacidad.plazo_unidad' => …])` en su primera línea; no se depende del valor por omisión,
  salvo en los tests existentes que no se tocan;
- una fecha sin hora significa las `10:00`; un instante sin zona se interpreta en el `app.timezone` del `TestCase`, que solo
  cambian los casos de zona horaria;
- orden de preparación: `config([...])`, después `Log::spy()` si el caso lo usa, después `travelTo`, después los datos y al final la
  acción (`sumar`, `artisan`, `app(Schedule::class)`).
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
- Zona horaria:
  - `sumar`, con `config(['app.timezone' => 'America/Santiago', 'privacidad.plazo_unidad' => 'habiles'])`:
    `sumar(CarbonImmutable::parse('2026-12-04 01:30', 'UTC'), 1)`, pasado a Santiago y formateado `Y-m-d H:i`, da `'2026-12-04 22:30'`
    (sin conversión daría `'2026-12-06 22:30'`). Se fija `habiles` porque en `corridos` el resultado sin conversión es el mismo y el
    test no detectaría la falta;
  - `diasRestantes`, con `config(['app.timezone' => 'America/Santiago'])` y un dataset `['corridos', 'habiles']` para
    `privacidad.plazo_unidad`: `diasRestantes(hoy = CarbonImmutable::parse('2026-12-04 01:30', 'UTC'), vence = CarbonImmutable::parse('2026-12-04 22:30', 'America/Santiago'))`
    = 1 en ambas unidades (sin conversión daría 0).
  - `diasRestantes` con `$vence` en otra zona, para detectar que falte convertir `$vence`. Dos casos, uno por unidad, con
    `config(['app.timezone' => 'America/Santiago'])` y `hoy = CarbonImmutable::parse('2026-12-04 01:30', 'UTC')` (jueves 3 a las 22:30 en Santiago):
    - `habiles`: `vence = CarbonImmutable::parse('2026-12-10 01:30', 'UTC')` (miércoles 9 a las 22:30 en Santiago) da **3**
      (viernes 4, lunes 7 y miércoles 9; el 8 es feriado). Sin convertir `$vence` daría 4;
    - `corridos`: `vence = CarbonImmutable::parse('2026-12-04 20:00', 'Pacific/Honolulu')` (sábado 5 a las 03:00 en Santiago) da **2**.
      Sin convertir `$vence` daría 1.
    - Comprobación del arquitecto (2026-12-06, `php -r` con el Carbon del `vendor`, simulando el conteo del plan con el feriado
      `2026-12-08`): `habiles` con conversión 3 y sin conversión 4; `corridos` con conversión 2 y sin conversión 1. Ambos casos
      fallan si falta convertir `$vence` y pasan con la conversión.
- Cambio de hora en Chile. El arquitecto lo comprobó con Carbon del `vendor`: en `America/Santiago`,
  `CarbonImmutable::parse('2026-09-06 00:00', 'America/Santiago')` da `2026-09-06 01:00 -03` (la medianoche del domingo 6 de
  septiembre no existe). El viernes 4 y el lunes 7 de septiembre de 2026 no son feriados, así que los valores no cambian:
  ```php
  it('cuenta días hábiles a través del cambio de hora de septiembre', function (): void {
      config(['app.timezone' => 'America/Santiago', 'privacidad.plazo_unidad' => 'habiles']);
      $calendario = app(CalendarioDePlazos::class);
      $viernes = CarbonImmutable::parse('2026-09-04 10:00', 'America/Santiago');
      $lunes = CarbonImmutable::parse('2026-09-07 10:00', 'America/Santiago');

      expect($calendario->sumar($viernes, 1)->format('Y-m-d H:i'))->toBe('2026-09-07 10:00')
          ->and($calendario->diasRestantes($viernes, $lunes))->toBe(1);
  });
  ```
- Carbon mutable (`Illuminate\Support\Carbon`), con dataset `['corridos', 'habiles']`:
  ```php
  it('no muta el Carbon del llamador y devuelve CarbonImmutable', function (string $unidad): void {
      config(['privacidad.plazo_unidad' => $unidad]);
      $calendario = app(CalendarioDePlazos::class);
      $mutable = Carbon::parse('2026-12-01 10:00');

      $venceMutable = Carbon::parse('2026-12-10 10:00');

      $resultado = $calendario->sumar($mutable, 3);
      $calendario->diasRestantes($mutable, $venceMutable);

      expect($mutable->format('Y-m-d H:i'))->toBe('2026-12-01 10:00')
          ->and($venceMutable->format('Y-m-d H:i'))->toBe('2026-12-10 10:00')
          ->and($resultado)->toBeInstanceOf(CarbonImmutable::class);
  })->with(['corridos', 'habiles']);
  ```
- `sumar` en `habiles` con días no positivos: `sumar(2026-12-05 10:00, 0)` da `2026-12-05 10:00` (sábado: no se mueve), y
  `sumar(2026-12-01 10:00, -3)` termina y devuelve `2026-12-01 10:00`.
- Unidad inválida: con `config(['privacidad.plazo_unidad' => 'semanas'])`, `app(CalendarioDePlazos::class)->sumar(now(), 1)` lanza
  `InvalidArgumentException` con `privacidad.plazo_unidad`, `corridos` y `habiles` en el mensaje. Lo mismo para `esHabil` y `diasRestantes`.
- Año sin calendario (2031), con `config(['privacidad.plazo_unidad' => 'habiles'])`. Como el calendario es singleton,
  `app(CalendarioDePlazos::class)` devuelve siempre la misma instancia; la segunda instancia se crea con `new CalendarioDePlazos()`:
  ```php
  it('avisa una vez por año faltante y por instancia', function (): void {
      config(['privacidad.plazo_unidad' => 'habiles']);
      Log::spy();

      $primera = new CalendarioDePlazos();
      expect($primera->sumar(CarbonImmutable::parse('2031-01-03 10:00'), 1)->format('Y-m-d H:i'))->toBe('2031-01-06 10:00');
      $primera->sumar(CarbonImmutable::parse('2031-01-03 10:00'), 1);

      Log::shouldHaveReceived('warning')
          ->once()
          ->withArgs(fn (string $mensaje): bool => str_contains($mensaje, 'Feriados de Chile sin cargar para 2031'));

      Log::spy();
      $segunda = new CalendarioDePlazos();
      $segunda->sumar(CarbonImmutable::parse('2031-01-03 10:00'), 1);
      $segunda->sumar(CarbonImmutable::parse('2031-01-03 10:00'), 1);

      Log::shouldHaveReceived('warning')
          ->once()
          ->withArgs(fn (string $mensaje): bool => str_contains($mensaje, '2031'));
  });
  ```
- Singleton:
  ```php
  it('el calendario es singleton y el aviso de año faltante sale una vez por proceso', function (): void {
      config(['privacidad.plazo_unidad' => 'habiles']);
      Log::spy();
      $this->travelTo(CarbonImmutable::parse('2031-01-02 10:00'));   // solo 2031 queda sin feriados en el recorrido

      expect(app(CalendarioDePlazos::class))->toBe(app(CalendarioDePlazos::class));

      // Dos solicitudes que vencen en 2031 (creadas con el `Solicitud::create` de PlazoLegalTest.php:28-41, en un beforeEach
      // igual al de PlazoDiasHabilesTest) y dos llamadas a diasRestantes(), que resuelve el calendario con app().
      $a = ($this->venceEn)(EstadoDeSolicitud::Recibida, '2031-01-06 10:00');
      $b = ($this->venceEn)(EstadoDeSolicitud::Recibida, '2031-01-07 10:00');
      $a->diasRestantes();
      $b->diasRestantes();

      Log::shouldHaveReceived('warning')
          ->once()
          ->withArgs(fn (string $mensaje): bool => str_contains($mensaje, 'Feriados de Chile sin cargar para 2031'));
  });
  ```
  El `expect(...)->toBe(...)` del singleton va en `CalendarioDePlazosTest` (Tarea 1). El resto del caso depende de que
  `Solicitud::diasRestantes()` delegue en el calendario, que es de la Tarea 2: se escribe en `tests/Privacidad/PlazoDiasHabilesTest.php`
  (usa su `beforeEach` y `$this->venceEn`) y entra en la verificación de la Tarea 2.
- `tieneFeriadosDe`: `(new CalendarioDePlazos())->tieneFeriadosDe(2026)` y `(2027)` son `true`; `(2031)` es `false`; con
  `config(['feriados-chile.fechas' => []])`, `(2026)` es `false`. No deja `Log::warning` (`Log::spy()` + `Log::shouldNotHaveReceived('warning')`).
- `config('feriados-chile.fechas')` (leída por config, no con `require`): fechas `Y-m-d` válidas, sin duplicados, ninguna anterior
  a 2026, incluye al menos una de 2026 y una de 2027, incluye 01-01, 05-01, 09-18, 09-19 y 12-25 de 2026 y de 2027, incluye
  `2027-09-17` (Ley 20.983) y NO incluye `2026-09-17`, `2026-09-20` ni `2027-09-20`. No se
  afirma ningún tope superior: agregar 2028 en la renovación no rompe el test.
- `tests/Privacidad/ConfigEnvVaciaTest.php` (archivo existente): agrega el caso `PRIVACIDAD_PLAZO_UNIDAD=` vacío, con el helper
  `configDePrivacidadConEntorno()`, que da `'corridos'`.

Verificación de la Tarea 1 (primero `--rojo`):
`./vendor/bin/pest tests/Privacidad/Ciclo/CalendarioDePlazosTest.php tests/Privacidad/ConfigEnvVaciaTest.php`

## Tarea 2: el plazo de la solicitud respeta la unidad
- `Solicitudes`: el constructor recibe al final `private readonly ?CalendarioDePlazos $calendario = null` (`Solicitudes.php:14-18`) y
  `vence_en` (línea 102) = `($this->calendario ?? app(CalendarioDePlazos::class))->sumar(now(), plazo_respuesta_dias)`. La rama nula
  usa `app(CalendarioDePlazos::class)`, NUNCA `new CalendarioDePlazos()`: `new` esquivaría el singleton y su memo de avisos.
- `Solicitud::diasRestantes()` delega en `app(CalendarioDePlazos::class)->diasRestantes(now(), vence_en)`. Sin llamadas estáticas.
- `scopePorVencer`:
  - en `corridos` queda EXACTAMENTE como hoy;
  - en `habiles`, la rama completa, que conserva `pendientes()`:
    `$query->pendientes()->where('vence_en', '>=', now())->where('vence_en', '<', $cal->sumar(now()->startOfDay(), $dias + 1)->startOfDay())`,
    respetando el parámetro `$dias` existente del scope.
- `PlazoLegal::de` no cambia de firma: sigue usando `diasRestantes()` y el umbral `DIAS_POR_VENCER = 5`, que en `habiles`
  significa 5 días hábiles.
- `scopeVencidas` no cambia (`vence_en < now()` no depende de la unidad).

Tests nuevos en `tests/Privacidad/PlazoDiasHabilesTest.php`, con datos ficticios. Su `beforeEach` completo, en este orden:
- `config(['privacidad.sistema' => 'discapacidad'])`;
- `$this->titular = PersonaDePrueba::create([...])`, igual que `tests/Privacidad/Ciclo/PlazoLegalTest.php:17-21`
  (`'nombre' => 'Rocío Paredes'`, `'documento' => '11.111.111-1'`, `'fecha_nacimiento' => now()->subYears(40)->toDateString()`);
- `$this->verificacion = new ResultadoVerificacion(true, 'cedula_presencial', ['run' => '11.111.111-1'])`, igual que
  `tests/Privacidad/SolicitudTest.php:18` (firma: `ResultadoVerificacion(bool $verificado, string $metodo, array $evidencia = [])`,
  `src/Privacidad/ResultadoVerificacion.php:11-15`);
- la closure `$this->venceEn(EstadoDeSolicitud $estado, string $vence, string $sistema = 'discapacidad'): Solicitud`, idéntica a la
  del `beforeEach` de `AvisarVencimientosTest` (Tarea 3, «Fixtures de test»): el `Solicitud::create` de `PlazoLegalTest.php:28-41`
  con `vence_en = CarbonImmutable::parse($vence)`.
Los registros por `Solicitudes` usan `registrar($this->titular, TipoDeSolicitud::Rectificacion, 'Mi apellido está mal escrito', $this->verificacion)`,
como `SolicitudTest.php:25-30`:
- Registro por `Solicitudes`, con el mismo camino que usa `SolicitudTest`:
  - `habiles` + 15 días + recibida el martes `2026-12-01 10:00` (`travelTo`) → `vence_en` = `2026-12-23 10:00`;
  - `corridos` + 30 → el mismo resultado que hoy (`2026-10-01` desde `2026-09-01`);
  - `Solicitudes` construida sin calendario usa el del contenedor. No se usa `app(Solicitudes::class)`: el contenedor inyecta el
    singleton en el parámetro aunque sea nullable, y no se ejercitaría la rama `?? app(...)`. El constructor actual recibe
    `RegistroDeEvidencia $evidencia` (contrato `Muni\Shared\Privacidad\Contratos\RegistroDeEvidencia`), `Bloqueos $bloqueos` y
    `Edades $edades` (`Solicitudes.php:14-18`):
    ```php
    it('Solicitudes construida sin calendario usa el del contenedor', function (): void {
        config(['privacidad.plazo_unidad' => 'habiles', 'privacidad.plazo_respuesta_dias' => 15]);
        $this->travelTo(CarbonImmutable::parse('2026-12-01 10:00'));

        $solicitudes = new Solicitudes(app(RegistroDeEvidencia::class), app(Bloqueos::class), app(Edades::class));
        // Mismos argumentos que SolicitudTest.php:25-30; $this->titular y $this->verificacion vienen del beforeEach.
        $solicitud = $solicitudes->registrar(
            $this->titular,
            TipoDeSolicitud::Rectificacion,
            'Mi apellido está mal escrito',
            $this->verificacion,
        );

        expect($solicitud->vence_en->format('Y-m-d H:i'))->toBe('2026-12-23 10:00');
    });
    ```
    Ese caso pasa también con `?? new CalendarioDePlazos()`, porque el calendario lee la config en cada llamada y no hay config
    que dé un resultado distinto según de dónde venga la instancia. Lo que sí distingue una instancia de otra es el memo de años
    avisados, así que la clase `final` se prueba sin interfaz con `$this->instance` y el memo:
    ```php
    it('la rama nula de Solicitudes usa la instancia del contenedor, no una nueva', function (): void {
        config(['privacidad.plazo_unidad' => 'habiles', 'privacidad.plazo_respuesta_dias' => 15]);
        $this->travelTo(CarbonImmutable::parse('2031-01-02 10:00'));   // 2031 no tiene feriados cargados

        $delContenedor = new CalendarioDePlazos();
        $this->instance(CalendarioDePlazos::class, $delContenedor);
        $delContenedor->sumar(CarbonImmutable::parse('2031-01-03 10:00'), 1);   // ya avisó 2031: queda en su memo

        Log::spy();
        $solicitudes = new Solicitudes(app(RegistroDeEvidencia::class), app(Bloqueos::class), app(Edades::class));
        $solicitudes->registrar($this->titular, TipoDeSolicitud::Rectificacion, 'Mi apellido está mal escrito', $this->verificacion);

        // Con app() se usa $delContenedor, que ya avisó 2031: no hay warning nuevo. Con `new` habría uno.
        Log::shouldNotHaveReceived('warning');
    });
    ```
- Umbral, con `travelTo('2026-12-02 10:00')`:
  - una solicitud que vence el `2026-12-10 10:00` → `diasRestantes()` = 5 en `habiles` (`PlazoLegal::de` = `PorVencer`) y 8 en
    `corridos` (`EnPlazo`);
  - una que vence el `2026-12-11 10:00` queda fuera de `porVencer()` en `habiles`.
- `scopePorVencer` en `habiles` (mismo `travelTo`):
  - una solicitud que vence el 5.º día hábil (`2026-12-10`) a las 18:00 SÍ aparece en `porVencer()`;
  - una vencida no aparece;
  - `porVencer(2)` incluye una que vence el `2026-12-04 10:00` (2 hábiles) y excluye una que vence el `2026-12-07 10:00` (3 hábiles);
  - una solicitud con `estado` `EstadoDeSolicitud::Acogida` (no pendiente) que vence el `2026-12-04 10:00` NO aparece en `porVencer()`:
    ```php
    it('porVencer en hábiles conserva el filtro de pendientes', function (): void {
        config(['privacidad.plazo_unidad' => 'habiles']);
        $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));

        // `$this->venceEn` es el helper del beforeEach del archivo: la misma closure de `PlazoLegalTest`
        // (`tests/Privacidad/Ciclo/PlazoLegalTest.php:28-41`), pero recibe `EstadoDeSolicitud $estado`,
        // `string $vence` (`Y-m-d H:i`, se guarda `vence_en = CarbonImmutable::parse($vence)`) y `string $sistema = 'discapacidad'`.
        $pendiente = ($this->venceEn)(EstadoDeSolicitud::Recibida, '2026-12-04 10:00');
        $acogida = ($this->venceEn)(EstadoDeSolicitud::Acogida, '2026-12-04 10:00');

        $ids = Solicitud::query()->porVencer()->pluck('id')->all();

        expect($ids)->toContain($pendiente->id)
            ->and($ids)->not->toContain($acogida->id);
    });
    ```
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
Contrato `src/Privacidad/Contratos/ResuelveDestinatariosDeAvisos.php` con `destinatarios(): iterable`, que devuelve **en crudo**
usuarios notificables y cadenas (direcciones sin normalizar ni validar). El contrato no promete limpieza: la validación, la
normalización, la deduplicación y el conteo de descartes viven en el **comando**, para que una implementación propia del
adoptante pase por las mismas reglas y el comando sepa cuántas descartó.
En `register()`: `$this->app->bind(ResuelveDestinatariosDeAvisos::class, DestinatariosDeAvisosDePlazo::class)`, igual que
`ResuelveTitularesVencidos` (`MuniSharedServiceProvider.php:62-65`). Implementación por omisión `DestinatariosDeAvisosDePlazo`, en
`src/Privacidad/DestinatariosDeAvisosDePlazo.php` (`namespace Muni\Shared\Privacidad`, igual que `NingunTitularVencido`, importado
así en `MuniSharedServiceProvider.php:27`). Decide por `Gate`, con la MISMA habilidad que usa el panel ARCOP:
- Por qué: en laravel-arcop-panel, `arcop.resolver` es una habilidad de `Gate` (`src/Permisos.php:24`, `RESOLVER = 'arcop.resolver'`);
  si el adoptante no la definió, el panel la define negando todo (`src/ArcopPanelServiceProvider.php:79-88`, `registrarPermisosQueDeniegan()`
  con `Gate::has()` y `Gate::define($permiso, fn (): bool => false)`). El adoptante la concede con su propio `Gate::define` o con un
  `Permission` de spatie: spatie 8.5.2 (la instalada) registra un `Gate::before` (`vendor/spatie/laravel-permission/src/PermissionRegistrar.php:135`,
  activo por `permission.register_permission_check_method`, `true` por omisión) que llama a `checkPermissionTo`, y este atrapa
  `PermissionDoesNotExist` y devuelve `false` (`src/Traits/HasPermissions.php:253-260`). Un resolvedor por `scopePermission` no vería
  a quien la tiene por `Gate::define`, y el comando saldría con 1 todos los días.
- Algoritmo: `$modelo = config('auth.providers.users.model')`. Si no es `string`, no existe la clase o no es subclase de
  `Illuminate\Database\Eloquent\Model`, no hay usuarios (sin excepción). Si lo es, recorre `$modelo::query()->lazyById()` y se queda con
  los `$u` que cumplan `Gate::forUser($u)->allows($permiso)`, con `$permiso = config('privacidad.avisos_plazo.permiso')`. Sin
  `try/catch`: un error real de base de datos se propaga y no se convierte en «sin destinatarios».
- Habilidad no definida y sin `Permission` de spatie que la conceda → `allows` da `false` para todos → sin usuarios.
- Costo lineal en la cantidad de usuarios (una evaluación de `Gate` por usuario, una vez al día). No filtra usuarios inactivos: si el
  adoptante tiene usuarios dados de baja que conservan la habilidad, su `Gate::define` debe negarla o debe enlazar un resolvedor propio.
- Se le suman las cadenas de `correos` tal como vienen de config, sin normalizar ni validar (eso lo hace el comando).

### Normalización de destinatarios (en el comando)
`AvisarVencimientosCommand` recorre `app(ResuelveDestinatariosDeAvisos::class)->destinatarios()` y arma la lista final:
- usuario notificable: `$ruta = strtolower(trim((string) $usuario->routeNotificationFor('mail')))`. Si `$ruta` está vacía o no pasa
  `filter_var($ruta, FILTER_VALIDATE_EMAIL)`, el usuario se excluye (no se le notifica) y cuenta como descartado. Si su ruta ya
  está en la lista, también se descarta (dos usuarios con el mismo correo reciben un solo aviso);
- cadena: `$correo = strtolower(trim($cadena))`. Se descarta, y cuenta, si no pasa `FILTER_VALIDATE_EMAIL` o si ya está en la lista
  (por un usuario o por otra cadena). Las cadenas se procesan después de los usuarios, para que el usuario gane la deduplicación;
- cualquier otro tipo de elemento se descarta y cuenta;
- el `(string)` es obligatorio: con `email` null, `strtolower(null)` emite una deprecación en PHP 8.1+.

### Comando `src/Privacidad/Console/AvisarVencimientosCommand.php`
Firma `privacidad:avisar-vencimientos`:
- `privacidad.sistema` vacío (tras `trim`) → error `PRIVACIDAD_SISTEMA no está configurado` y exit 1.
- En los DOS caminos con exit 1 (sistema vacío y sin destinatarios), además de `$this->error(...)`, el comando llama a `Log::error`
  con el mismo texto, sin direcciones: un exit 1 dentro de `schedule:run` solo queda en la salida del cron, que suele ir a `/dev/null`.
- Toma las solicitudes pendientes del `privacidad.sistema` actual que estén en `PorVencer` o `Vencida`, según `PlazoLegal::de`.
  Prefiltro SQL, igual en las dos unidades y sin cota inferior:
  `pendientes()->where('sistema', …)->where('vence_en', '<', $cal->sumar(now()->startOfDay(), PlazoLegal::DIAS_POR_VENCER + 1)->startOfDay())->get(['id', 'sistema', 'estado', 'vence_en'])`;
  después se filtra con `PlazoLegal::de`. Solo esas cuatro columnas (regla de minimización en «Reglas del constructor»).
- Sin solicitudes: `No hay solicitudes por vencer ni vencidas.` y exit 0, sin enviar nada.
- Con solicitudes y sin destinatarios: error `No hay destinatarios para el aviso de plazos: configurar PRIVACIDAD_AVISOS_PLAZO_CORREOS o conceder la habilidad <permiso> (Gate::define o Permission de spatie).`
  y exit 1 (FAILURE). Nunca un éxito silencioso. «Sin destinatarios» se evalúa DESPUÉS de la normalización: si quedan 0
  destinatarios válidos (por ejemplo, todas las direcciones son inválidas), es el mismo error con exit 1, no «Aviso enviado a 0».
- Con solicitudes y destinatarios: UNA notificación por destinatario (`AvisoDeVencimientos`, en `src/Privacidad/AvisoDeVencimientos.php`,
  `namespace Muni\Shared\Privacidad`, extiende `SystemNotification`).
  - `public function __construct(public readonly array $filas)` (`SystemNotification` no tiene constructor, `src/SystemNotification.php:24`): una lista de filas con exactamente las claves `id`, `sistema`, `estado`, `dias`, `unidad`, con
    estos tipos exigidos (docblock `@param list<array{id: int, sistema: string, estado: string, dias: int, unidad: 'corridos'|'habiles'}> $filas`):
    `id` es `int` (`(int) $solicitud->id`), `sistema` es `string`, `estado` es `string` (`EstadoDePlazo::etiqueta()`: `'Por vencer'`
    o `'Vencida'`), `dias` es `int` y `unidad` es `'corridos'` o `'habiles'`. Las filas no llevan `vence_en` ni ninguna otra clave.
  - En `toMail()`, una línea por fila, con este texto exacto:
    `->line("Solicitud #{$fila['id']} ({$fila['sistema']}): {$fila['estado']}, {$fila['dias']} {$unidadTexto}")`, donde
    `$unidadTexto` es `día hábil`, `días hábiles`, `día corrido` o `días corridos` según la regla de singular de abajo.
    Ejemplo: `Solicitud #12 (discapacidad): Vencida, -2 días hábiles`.
  - El correo muestra los días con su unidad: singular si y solo si `abs($dias) === 1` (`1 día hábil`, `-1 día corrido`); en otro
    caso plural, incluido el 0 (`0 días hábiles`, `0 días corridos`, `3 días hábiles`, `-2 días corridos`).
  - Asunto: `Solicitudes ARCOP por vencer o vencidas (<sistema>)`. El correo no lleva nombre, documento, detalle, solicitante,
    verificación ni ninguna relación del titular.
  - Las direcciones sueltas van por `Notification::route('mail', …)`.
  - Al final se imprime `Aviso enviado a N destinatarios por M solicitudes.` y, si hubo descartes (según «Normalización de
    destinatarios»), `Destinatarios descartados: K.`. Solo el conteo, nunca direcciones.
- `AvisoDeVencimientos` **NO** implementa `ShouldQueue` (`SystemNotification` solo encola si la subclase lo implementa, `src/SystemNotification.php:20`): se envía de forma síncrona, así una falla de Graph llega como excepción
  al código de salida del comando agendado, coherente con «nunca un éxito silencioso».

### Provider
- Registra el comando junto a los demás.
- `agendarAvisosDePlazo()` se llama en `boot()` justo después de `$this->agendarRetencion();` (`MuniSharedServiceProvider.php:89`).
  Mismo patrón que `agendarRetencion()` (`MuniSharedServiceProvider.php:301-323`):
  `callAfterResolving(Schedule)`, la hora se lee dentro del callback, `dailyAt` solo si hay hora, y `withoutOverlapping()->onOneServer()`.
- Dentro del callback, en este orden: `$hora = trim((string) config('privacidad.avisos_plazo.hora', ''))`. Si es `''`, `return`
  sin log. Solo si no está vacía y no calza con `/\A([01]\d|2[0-3]):[0-5]\d\z/`, `Log::warning` sin incluir la hora y `return`.

### Diagnóstico: `src/Privacidad/Console/DiagnosticoCommand.php`
Hoy el único aviso de que falta renovar la lista de feriados es un `Log::warning` que nadie lee, y una unidad mal escrita
(`hábiles`, con tilde) deja caídos el registro y el semáforo. Se agregan dos comprobaciones con el patrón existente del comando:
un método privado `revisarPlazos(): array` con el docblock `@return list<array{titulo: string, consecuencia: string, arreglo: string}>`,
sumado al `array_merge` de `handle()` (`DiagnosticoCommand.php:43-48`) después de `revisarAlmacenamiento()`. No cambia nada más
del comando (cabecera, conteo singular/plural y código de salida siguen igual).
- Unidad inválida: `app(CalendarioDePlazos::class)->unidad()` dentro de `try`, atrapando SOLO `InvalidArgumentException`. Si lanza,
  devuelve de inmediato (no revisa feriados) un hallazgo:
  - `titulo`: `PRIVACIDAD_PLAZO_UNIDAD tiene un valor inválido: solo vale corridos o habiles (sin tilde).`
  - `consecuencia`: `Registrar una solicitud ARCOP, el semáforo del panel y porVencer() fallan con excepción mientras siga así.`
  - `arreglo`: `Definir PRIVACIDAD_PLAZO_UNIDAD=corridos o PRIVACIDAD_PLAZO_UNIDAD=habiles en el .env, o dejarla vacía (corridos).`
- Feriados faltantes, SOLO si la unidad es `habiles` (en `corridos` los feriados no afectan ningún cálculo): con
  `$anio = (int) now()->setTimezone(config('app.timezone'))->year`, se revisan `$anio` y `$anio + 1` con
  `CalendarioDePlazos::tieneFeriadosDe()`. Si falta alguno, un solo hallazgo:
  - `titulo`: `Faltan los feriados de Chile de <años, separados por « y »>.` (por ejemplo `Faltan los feriados de Chile de 2028.`)
  - `consecuencia`: `En días hábiles esos años se cuentan sin feriados: los plazos vencen antes de lo legal y solo queda un Log::warning como aviso.`
  - `arreglo`: `Actualizar laravel-muni-shared a una versión con config/feriados-chile.php renovado.`
- Que el chequeo de feriados sea solo en `habiles` evita además que el test existente «deja de reclamar lo que el adoptante ya
  resolvió» (`tests/Privacidad/DiagnosticoAdopcionTest.php:111-147`, exige exit 0 sin `travelTo`) empiece a fallar el 1 de enero
  de 2027 por falta de 2028: ese test corre con la unidad por omisión, `corridos`.

### Fixtures de test
- `tests/Privacidad/Fixtures/UsuarioConPermisos.php` (`namespace Muni\Shared\Tests\Privacidad\Fixtures`, igual que `PersonaDePrueba`).
  Se conserva, igual que las migraciones fixture de spatie y el cambio a `AssertNingunPermisoHuerfanoTest`: el caso «`Permission` de
  spatie» necesita `HasRoles` y las tablas de spatie aunque el resolvedor decida por `Gate`. `class UsuarioConPermisos extends Illuminate\Foundation\Auth\User { use HasRoles, Notifiable; protected $table = 'usuarios_con_permisos'; protected $guarded = []; }`.
- Las tablas NO se crean en `beforeEach` (`TestCase` usa `RefreshDatabase` y en MariaDB un DDL hace commit implícito). Van como
  migraciones en `tests/Privacidad/Fixtures/migrations/`, que `TestCase::defineDatabaseMigrations()` (`tests/TestCase.php:90-93`)
  ya carga (si el constructor comprueba que no es así, lo reporta y no toca `TestCase.php`). Los nombres siguen a los existentes
  (`0001_01_01_000000_…` y `0001_01_01_000001_…`), porque el orden de carga depende del nombre:
  - `0001_01_01_000002_create_usuarios_con_permisos_table.php` crea `usuarios_con_permisos` (id, name, email `nullable()->unique()` y timestamps), protegida con `Schema::hasTable('usuarios_con_permisos')`;
  - `0001_01_01_000003_create_permission_tables.php` ejecuta `(require dirname(__DIR__, 4).'/vendor/spatie/laravel-permission/database/migrations/create_permission_tables.php.stub')->up()`,
    protegida con `Schema::hasTable(config('permission.table_names.permissions'))`. NO se usa `base_path()`: en Testbench apunta al
    esqueleto de `orchestra/testbench-core` (`vendor/orchestra/testbench-core/src/Concerns/CreatesApplication.php:56`,
    `default_skeleton_path()`), que no tiene `vendor/` con el stub. `__DIR__` es `tests/Privacidad/Fixtures/migrations`, y cuatro
    niveles arriba está la raíz del repo; el arquitecto comprobó que el stub existe ahí con ese nombre exacto.
- Choque con un test fuera de Privacidad: `TestCase.php:90-93` carga `tests/Privacidad/Fixtures/migrations` en TODOS los tests del
  paquete, y `tests/Testing/AssertNingunPermisoHuerfanoTest.php:16-18` ya ejecuta `(require $stub)->up()` en su `beforeEach` sin
  comprobar si la tabla existe: con la migración `…000003` fallaría con «table permissions already exists». Antes de la Tarea 3:
  - correr `grep -rln "create_permission_tables" tests/` y reportar la lista (el arquitecto la corrió y hoy da solo ese archivo);
  - en cada archivo listado, un ÚNICO cambio: envolver la línea del `require` (en `AssertNingunPermisoHuerfanoTest.php`, la 18) en
    `if (! Schema::hasTable(config('permission.table_names.permissions'))) { (require $stub)->up(); }` y agregar
    `use Illuminate\Support\Facades\Schema;`. Nada más en esos archivos;
  - esos archivos entran en la verificación de la Tarea 3 y en la final.
- En el `beforeEach` de `AvisarVencimientosTest` no se crean tablas. Queda completo así:
  ```php
  beforeEach(function () {
      Notification::fake();
      config(['privacidad.sistema' => 'discapacidad']);
      app(PermissionRegistrar::class)->forgetCachedPermissions();
      config(['auth.providers.users.model' => UsuarioConPermisos::class]);

      // Igual que PlazoLegalTest.php:17-21.
      $this->titular = PersonaDePrueba::create([
          'nombre' => 'Rocío Paredes',
          'documento' => '11.111.111-1',
          'fecha_nacimiento' => now()->subYears(40)->toDateString(),
      ]);

      // Mismo Solicitud::create de PlazoLegalTest.php:28-41, con vence_en fijo y sistema parametrizable.
      $this->venceEn = function (EstadoDeSolicitud $estado, string $vence, string $sistema = 'discapacidad'): Solicitud {
          return Solicitud::create([
              'sistema' => $sistema,
              'tipo' => TipoDeSolicitud::Acceso,
              'estado' => $estado,
              'titular_type' => $this->titular->getMorphClass(),
              'titular_id' => $this->titular->getKey(),
              'titular_ref' => Str::random(32),
              'detalle' => 'Pide copia de su ficha.',
              'solicitante' => Solicitante::Titular,
              'verificacion_identidad' => ['medio' => 'cedula_presencial'],
              'recibida_en' => now(),
              'vence_en' => CarbonImmutable::parse($vence),
          ]);
      };

      $this->usuarioConPermiso = function (?string $email): UsuarioConPermisos {
          Permission::findOrCreate('arcop.resolver', 'web');
          $usuario = UsuarioConPermisos::create(['name' => 'Funcionaria de Prueba', 'email' => $email]);
          $usuario->givePermissionTo('arcop.resolver');

          return $usuario;
      };
  });
  ```
  El permiso se crea con `guard_name` `web`.

### Tests
`tests/Privacidad/AvisarVencimientosTest.php` (`Notification::fake()` en el `beforeEach`, datos ficticios). Escenario base de los
casos que no traen código propio: `config(['privacidad.plazo_unidad' => 'corridos'])` y lo que el caso fije en config, después
`travelTo('2026-12-02 10:00')`, después una solicitud `Recibida` que vence `2026-12-05 10:00` (salvo «Sin solicitudes»), después los
usuarios, y al final `$this->artisan('privacidad:avisar-vencimientos')`; `correos` vale `[]` salvo que el caso diga otra cosa:
- Caso principal, con `travelTo('2026-12-02 10:00')`, unidad `corridos` y `privacidad.sistema` = `discapacidad`. Cada solicitud
  tiene su `vence_en` fijo, para que el test falle si el comando no filtra por `sistema` (la de otro sistema es pendiente y está
  vencida, así que `PlazoLegal::de` la dejaría pasar). Este caso NO prueba el filtro `pendientes()`: una `Acogida` que se cargue igual
  la descarta `PlazoLegal::de` como `Resuelta` (`src/Privacidad/Ciclo/PlazoLegal.php:26-28`); eso lo prueba el caso de SQL de abajo:
  - `PorVencer`: `Recibida`, vence `2026-12-05 10:00`;
  - `Vencida`: `EnTramite`, vence `2026-11-30 10:00`;
  - `EnPlazo`: `Recibida`, vence `2026-12-20 10:00`;
  - resuelta: `Acogida`, vence `2026-11-29 10:00` (en el pasado);
  - de otro sistema: `Recibida`, sistema `otro_sistema`, `vence_en = now()->subDays(2)` (pendiente y vencida).
  ```php
  it('avisa solo las pendientes por vencer o vencidas del sistema actual', function (): void {
      config(['privacidad.plazo_unidad' => 'corridos', 'privacidad.avisos_plazo.correos' => ['aviso@ejemplo.test']]);
      $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));

      $porVencer = ($this->venceEn)(EstadoDeSolicitud::Recibida, '2026-12-05 10:00');
      $vencida = ($this->venceEn)(EstadoDeSolicitud::EnTramite, '2026-11-30 10:00');
      ($this->venceEn)(EstadoDeSolicitud::Recibida, '2026-12-20 10:00');
      $resuelta = ($this->venceEn)(EstadoDeSolicitud::Acogida, '2026-11-29 10:00');
      $otroSistema = ($this->venceEn)(EstadoDeSolicitud::Recibida, now()->subDays(2)->format('Y-m-d H:i'), 'otro_sistema');

      $this->artisan('privacidad:avisar-vencimientos')->assertExitCode(0);

      $esperadas = collect([$porVencer->id, $vencida->id])->sort()->values()->all();
      Notification::assertSentOnDemandTimes(AvisoDeVencimientos::class, 1);
      Notification::assertSentOnDemand(AvisoDeVencimientos::class, function (AvisoDeVencimientos $n) use ($esperadas, $resuelta, $otroSistema): bool {
          $ids = collect($n->filas)->pluck('id');

          return $ids->sort()->values()->all() === $esperadas
              && ! $ids->contains($resuelta->id)
              && ! $ids->contains($otroSistema->id);
      });
  });
  ```
  Con un usuario con permiso como destinatario, mismo escenario: `Notification::assertSentToTimes($usuario, AvisoDeVencimientos::class, 1)`
  y la misma condición sobre `$n->filas`.
- Minimización y filtro de estado en el SQL (escenario base). Las comillas se quitan antes de comparar, para que el test valga
  igual en SQLite (`"`) y en MariaDB (`` ` ``):
  ```php
  it('consulta solo las cuatro columnas y filtra por estado en SQL', function (): void {
      config(['privacidad.plazo_unidad' => 'corridos', 'privacidad.avisos_plazo.correos' => ['aviso@ejemplo.test']]);
      $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));
      ($this->venceEn)(EstadoDeSolicitud::Recibida, '2026-12-05 10:00');

      DB::enableQueryLog();
      $this->artisan('privacidad:avisar-vencimientos')->assertExitCode(0);
      $selects = collect(DB::getQueryLog())
          ->map(fn (array $q): string => strtolower(str_replace(['"', '`'], '', $q['query'])))
          ->filter(fn (string $sql): bool => str_starts_with($sql, 'select') && str_contains($sql, 'from privacidad_solicitudes'));

      expect($selects)->not->toBeEmpty();
      foreach ($selects as $sql) {
          expect($sql)->not->toContain('select *')
              ->toContain('id')->toContain('sistema')->toContain('estado')->toContain('vence_en')
              ->not->toContain('detalle')
              ->not->toContain('verificacion_identidad')
              ->not->toContain('fundamento_resolucion')
              ->toContain('estado in');
      }
  });
  ```
  (`use Illuminate\Support\Facades\DB;`.) Un `->get()` sin columnas produce `select *` y el test falla; un comando sin
  `pendientes()` no produce `estado in` y el test falla.
- `$filas`: cada fila tiene exactamente las 5 claves (`array_keys` ordenadas === `['dias', 'estado', 'id', 'sistema', 'unidad']`);
  `is_int($fila['id'])`, `is_string($fila['sistema'])`, `estado` es `'Por vencer'` o `'Vencida'`, `is_int($fila['dias'])` y
  `unidad` es `'corridos'` (escenario base).
- Prefiltro con `travelTo('2026-12-02 10:00')`, en las dos unidades:
  - `habiles`: una solicitud que vence el `2026-12-10 18:00` (5.º día hábil) aparece en el aviso y en `porVencer()`;
  - `corridos`: una que vence el `2026-12-07 18:00` (5.º día corrido) aparece en el aviso y `PlazoLegal::de` la da como `PorVencer`.
    En `corridos` NO se afirma nada sobre `porVencer()` (ver «Fuera de alcance»).
- Correo renderizado de verdad, sin fake de vistas: se corre el comando y se toma
  `Notification::sent($usuario, AvisoDeVencimientos::class)->first()->toMail($usuario)->render()`, pasado por
  `html_entity_decode($html, ENT_QUOTES|ENT_HTML5, 'UTF-8')` antes de afirmar:
  - se afirma el TEXTO COMPLETO de cada línea, no fragmentos sueltos (con ids 1, 2, 3… un `toContain('1')` calzaría con «1 día hábil»):
    ```php
    it('el correo lleva una línea exacta por solicitud y nada del titular', function (): void {
        config(['privacidad.plazo_unidad' => 'habiles']);
        $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));
        $usuario = ($this->usuarioConPermiso)('a@ejemplo.test');

        $porVencer = ($this->venceEn)(EstadoDeSolicitud::Recibida, '2026-12-07 10:00');   // 3 hábiles
        $vencida = ($this->venceEn)(EstadoDeSolicitud::EnTramite, '2026-11-30 10:00');   // hábiles en (30-nov, 2-dic] = 2 → -2
        $resuelta = ($this->venceEn)(EstadoDeSolicitud::Acogida, '2026-11-29 10:00');

        $this->artisan('privacidad:avisar-vencimientos')->assertExitCode(0);

        $html = html_entity_decode(
            (string) Notification::sent($usuario, AvisoDeVencimientos::class)->first()->toMail($usuario)->render(),
            ENT_QUOTES | ENT_HTML5,
            'UTF-8',
        );

        expect($html)
            ->toContain("Solicitud #{$porVencer->id} (discapacidad): Por vencer, 3 días hábiles")
            ->toContain("Solicitud #{$vencida->id} (discapacidad): Vencida, -2 días hábiles")
            ->not->toContain("Solicitud #{$resuelta->id} ")
            ->not->toContain('Paredes')
            ->not->toContain('11.111.111-1')
            ->not->toContain('Pide copia de su ficha.');
    });
    ```
- Singular y plural: la unidad es global, así que son dos corridas, cada una con `travelTo('2026-12-02 10:00')`, un usuario con
  permiso como destinatario y el correo renderizado como arriba:
  ```php
  it('escribe los días con su unidad, en singular y plural', function (string $unidad, array $vencimientos, array $textos): void {
      config(['privacidad.plazo_unidad' => $unidad]);
      $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));
      $usuario = ($this->usuarioConPermiso)('a@ejemplo.test');

      foreach ($vencimientos as $vence) {
          ($this->venceEn)(EstadoDeSolicitud::Recibida, $vence);
      }

      $this->artisan('privacidad:avisar-vencimientos')->assertExitCode(0);

      $html = html_entity_decode(
          (string) Notification::sent($usuario, AvisoDeVencimientos::class)->first()->toMail($usuario)->render(),
          ENT_QUOTES | ENT_HTML5,
          'UTF-8',
      );

      foreach ($textos as $texto) {
          expect($html)->toContain($texto);
      }
  })->with([
      'habiles' => ['habiles', ['2026-12-02 18:00', '2026-12-03 10:00', '2026-12-07 10:00'], ['0 días hábiles', '1 día hábil', '3 días hábiles']],
      'corridos' => ['corridos', ['2026-12-01 10:00', '2026-11-30 10:00'], ['-1 día corrido', '-2 días corridos']],
  ]);
  ```
  `$this->usuarioConPermiso(?string $email): UsuarioConPermisos` es un helper del `beforeEach`: crea el permiso `arcop.resolver`
  (`guard_name` `web`) si no existe, crea el usuario y le asigna el permiso.
- Destinatarios (resolvedor por `Gate`):
  ```php
  it('es destinatario quien tiene la habilidad por Gate::define', function (): void {
      config(['privacidad.plazo_unidad' => 'corridos']);
      $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));
      ($this->venceEn)(EstadoDeSolicitud::Recibida, '2026-12-05 10:00');
      $elegido = UsuarioConPermisos::create(['name' => 'Resolutora', 'email' => 'resolutora@ejemplo.test']);
      $otro = UsuarioConPermisos::create(['name' => 'Otro', 'email' => 'otro@ejemplo.test']);
      Gate::define('arcop.resolver', fn ($u): bool => $u->id === $elegido->id);

      $this->artisan('privacidad:avisar-vencimientos')->assertExitCode(0);

      Notification::assertSentToTimes($elegido, AvisoDeVencimientos::class, 1);
      Notification::assertNotSentTo($otro, AvisoDeVencimientos::class);
  });

  it('es destinatario quien tiene un Permission de spatie, sin Gate::define', function (): void {
      config(['privacidad.plazo_unidad' => 'corridos']);
      $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));
      ($this->venceEn)(EstadoDeSolicitud::Recibida, '2026-12-05 10:00');
      $conPermiso = ($this->usuarioConPermiso)('a@ejemplo.test');
      $sinNada = UsuarioConPermisos::create(['name' => 'Sin Permiso', 'email' => 'b@ejemplo.test']);

      $this->artisan('privacidad:avisar-vencimientos')->assertExitCode(0);

      Notification::assertSentToTimes($conPermiso, AvisoDeVencimientos::class, 1);
      Notification::assertNotSentTo($sinNada, AvisoDeVencimientos::class);
  });

  it('sin habilidad definida ni permiso no hay destinatarios y sale con 1', function (): void {
      config(['privacidad.plazo_unidad' => 'corridos']);
      $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));
      ($this->venceEn)(EstadoDeSolicitud::Recibida, '2026-12-05 10:00');
      UsuarioConPermisos::create(['name' => 'Sin Permiso', 'email' => 'b@ejemplo.test']);

      Log::spy();

      $this->artisan('privacidad:avisar-vencimientos')
          ->expectsOutputToContain('No hay destinatarios')
          ->assertExitCode(1);

      Notification::assertNothingSent();
      Log::shouldHaveReceived('error')
          ->once()
          ->withArgs(fn (string $mensaje): bool => str_contains($mensaje, 'No hay destinatarios') && ! str_contains($mensaje, '@'));
  });
  ```
  (`use Illuminate\Support\Facades\Gate;` y `use Illuminate\Support\Facades\Log;`.) El caso «`privacidad.sistema` vacío» afirma
  igual `Log::shouldHaveReceived('error')->once()` con `PRIVACIDAD_SISTEMA no está configurado`. Además:
  - si el permiso no existe en la base y no hay `Gate::define` (no se llama a `usuarioConPermiso`), con `correos` = `['aviso@ejemplo.test']`:
    el comando no lanza excepción y envía solo a esa dirección (`assertSentOnDemandTimes(AvisoDeVencimientos::class, 1)`);
  - un modelo de usuarios inexistente, `config(['auth.providers.users.model' => 'App\Models\NoExiste'])`, con `correos` =
    `['aviso@ejemplo.test']`: no lanza excepción y envía solo a esa dirección. (Reemplaza el caso anterior con
    `Illuminate\Foundation\Auth\User`: con el resolvedor por `Gate` ese modelo consultaría la tabla `users`, que el esquema de
    pruebas no tiene.)
  - `($this->usuarioConPermiso)('a@ejemplo.test')` y `correos` = `['A@ejemplo.test']` → un solo envío, al usuario
    (`assertSentToTimes($usuario, …, 1)` y `assertSentOnDemandTimes(…, 0)`), y `Destinatarios descartados: 1.`;
  - `correos` = `['aviso@ejemplo.test', 'no-es-correo']`: se envía solo a la válida y la salida dice `Destinatarios descartados: 1.`
    sin contener `no-es-correo`;
  - con otra implementación de `ResuelveDestinatariosDeAvisos` enlazada en el contenedor (clase anónima que devuelve
    `['propio@ejemplo.test']`), el comando notifica a esa dirección aunque `correos` tenga otra;
  - una implementación propia que devuelve una cadena inválida pasa por la misma validación del comando:
    ```php
    it('valida también los destinatarios de una implementación propia', function (): void {
        config(['privacidad.plazo_unidad' => 'corridos']);
        $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));
        ($this->venceEn)(EstadoDeSolicitud::Recibida, '2026-12-05 10:00');

        app()->bind(ResuelveDestinatariosDeAvisos::class, fn () => new class implements ResuelveDestinatariosDeAvisos
        {
            public function destinatarios(): iterable
            {
                return ['no-es-correo', 'Propio@Ejemplo.test'];
            }
        });

        $this->artisan('privacidad:avisar-vencimientos')
            ->expectsOutputToContain('Destinatarios descartados: 1.')
            ->doesntExpectOutputToContain('no-es-correo')
            ->assertExitCode(0);

        Notification::assertSentOnDemandTimes(AvisoDeVencimientos::class, 1);
        Notification::assertSentOnDemand(
            AvisoDeVencimientos::class,
            fn ($n, $canales, $notificable): bool => $notificable->routes['mail'] === 'propio@ejemplo.test',
        );
    });
    ```
  - un usuario con el permiso y `email` null no recibe el aviso y el comando no lanza excepción:
    ```php
    it('excluye al usuario con permiso pero sin correo', function (): void {
        config(['privacidad.plazo_unidad' => 'corridos', 'privacidad.avisos_plazo.correos' => ['aviso@ejemplo.test']]);
        $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));
        ($this->venceEn)(EstadoDeSolicitud::Recibida, '2026-12-05 10:00');

        $sinCorreo = ($this->usuarioConPermiso)(null);

        $this->artisan('privacidad:avisar-vencimientos')
            ->expectsOutputToContain('Destinatarios descartados: 1.')
            ->assertExitCode(0);

        Notification::assertNotSentTo($sinCorreo, AvisoDeVencimientos::class);
        Notification::assertSentOnDemandTimes(AvisoDeVencimientos::class, 1);
    });
    ```
    Para eso la migración fixture de `usuarios_con_permisos` declara `email` como `nullable()->unique()`, y el helper
    `usuarioConPermiso` acepta `?string $email`.
- Sin solicitudes → exit 0, sin notificaciones y con el mensaje de «No hay solicitudes».
- Con solicitudes y sin destinatarios → exit 1, con el mensaje de error y sin notificaciones.
- Todas las direcciones inválidas cuenta como «sin destinatarios»:
  ```php
  it('falla si después de normalizar no queda ningún destinatario', function (): void {
      config(['privacidad.plazo_unidad' => 'corridos', 'privacidad.avisos_plazo.correos' => ['no-es-correo']]);
      $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));
      ($this->venceEn)(EstadoDeSolicitud::Recibida, '2026-12-05 10:00');

      $this->artisan('privacidad:avisar-vencimientos')
          ->expectsOutputToContain('No hay destinatarios')
          ->assertExitCode(1);

      Notification::assertNothingSent();
  });
  ```
- `privacidad.sistema` vacío → exit 1 con `PRIVACIDAD_SISTEMA no está configurado`.
- La salida de consola no contiene ninguna dirección de correo (usar `correos` = `aviso@ejemplo.test` y comprobar que no aparece).
- Agenda (mismo estilo que `RetencionProgramadaTest`). El callback de `callAfterResolving(Schedule)` corre al resolver `Schedule`,
  así que cada caso se prepara en este orden: primero `config([...])`, después `Log::spy()` (si el caso afirma logs) y al final
  `app(Schedule::class)->events()`. Si se invierte, los casos de `'   '` y `'25:00'` no prueban nada:
  - con `privacidad.avisos_plazo.hora` vacía, `schedule` no lista el comando;
  - con `'07:30'`, lo lista una vez, con `expect($evento->expression)->toBe('30 7 * * *')` (estilo de `RetencionProgramadaTest.php:41`),
    `withoutOverlapping` y `onOneServer`;
  - con `'   '` (solo espacios), no se agenda y no deja `Log::warning` (`Log::spy()` + `Log::shouldNotHaveReceived('warning')`);
  - con `'25:00'` y `privacidad.retencion.hora` fijada explícitamente en `'03:30'`: ningún evento contiene
    `privacidad:avisar-vencimientos` en `(string) $e->command`, deja un `Log::warning` que no contiene `25:00`, y la retención sí se
    sigue listando.
- `tests/Privacidad/ConfigEnvVaciaTest.php` (existente), con `configDePrivacidadConEntorno()`: agrega los casos
  `PRIVACIDAD_AVISOS_PLAZO_PERMISO=` vacío (da `'arcop.resolver'`) y `PRIVACIDAD_AVISOS_PLAZO_CORREOS=` vacío (da `[]`).
- Envío síncrono: `expect(new AvisoDeVencimientos([]))->not->toBeInstanceOf(ShouldQueue::class)` (con `Illuminate\Contracts\Queue\ShouldQueue`).
- Diagnóstico: casos AGREGADOS al final de `tests/Privacidad/DiagnosticoAdopcionTest.php` (existente; no se toca ningún caso ni el
  `beforeEach` actual, que deja `privacidad.sistema` vacío y por eso el comando ya sale con exit distinto de 0). Mismo estilo:
  `Artisan::call('privacidad:diagnostico')` y `Artisan::output()`:
  ```php
  it('detecta una unidad de plazo inválida antes de que tumbe el registro', function (): void {
      // El beforeEach ya deja privacidad.sistema vacío, así que el exit code no prueba nada: se compara el conteo
      // «Faltan N cosas» contra el mismo escenario con una unidad válida, y N tiene que subir en 1.
      // Artisan::output() vacía el buffer: se lee una sola vez por llamada y se devuelven conteo y texto juntos.
      $correr = function (): array {
          Artisan::call('privacidad:diagnostico');
          $texto = Artisan::output();
          preg_match('/Faltan (\d+) cosas/', $texto, $m);

          return [(int) ($m[1] ?? 0), $texto];
      };

      config(['privacidad.plazo_unidad' => 'corridos']);
      [$sinUnidadInvalida] = $correr();

      config(['privacidad.plazo_unidad' => 'hábiles']);
      [$conUnidadInvalida, $texto] = $correr();

      expect($sinUnidadInvalida)->toBeGreaterThan(0)
          ->and($conUnidadInvalida)->toBe($sinUnidadInvalida + 1)
          ->and($texto)->toContain('PRIVACIDAD_PLAZO_UNIDAD tiene un valor inválido')
          ->and($texto)->toContain('corridos')
          ->and($texto)->toContain('habiles')
          ->and($texto)->not->toContain('feriados de Chile');
  });

  it('avisa cuando faltan los feriados del año siguiente en días hábiles', function (): void {
      config(['privacidad.plazo_unidad' => 'habiles']);
      $this->travelTo(CarbonImmutable::parse('2027-06-01 10:00'));

      Artisan::call('privacidad:diagnostico');

      expect(Artisan::output())
          ->toContain('Faltan los feriados de Chile de 2028.')
          ->not->toContain('de 2027');
  });

  it('nombra los dos años cuando no hay feriados cargados', function (): void {
      config(['privacidad.plazo_unidad' => 'habiles', 'feriados-chile.fechas' => []]);
      $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));

      Artisan::call('privacidad:diagnostico');

      expect(Artisan::output())->toContain('Faltan los feriados de Chile de 2026 y 2027.');
  });

  it('no reclama feriados cuando el año en curso y el siguiente están cargados', function (): void {
      config(['privacidad.plazo_unidad' => 'habiles']);
      $this->travelTo(CarbonImmutable::parse('2026-12-02 10:00'));

      Artisan::call('privacidad:diagnostico');

      expect(Artisan::output())->not->toContain('feriados de Chile');
  });

  it('en días corridos no revisa los feriados, porque no afectan el cálculo', function (): void {
      config(['privacidad.plazo_unidad' => 'corridos', 'feriados-chile.fechas' => []]);

      Artisan::call('privacidad:diagnostico');

      expect(Artisan::output())
          ->not->toContain('feriados de Chile')
          ->not->toContain('PRIVACIDAD_PLAZO_UNIDAD');
  });
  ```
  (`use Carbon\CarbonImmutable;` se agrega a los `use` del archivo.)

Verificación de la Tarea 3 (primero `--rojo`):
`./vendor/bin/pest tests/Privacidad/AvisarVencimientosTest.php tests/Privacidad/RetencionProgramadaTest.php tests/Privacidad/ConfigEnvVaciaTest.php tests/Privacidad/DiagnosticoAdopcionTest.php tests/Testing/AssertNingunPermisoHuerfanoTest.php`
(más los archivos que haya dado el `grep` de «Fixtures de test», si hubo otros).

## Tarea 4: documentación y changelog
- `CHANGELOG.md`: crear `## [Sin publicar]` entre el encabezado y `## [1.27.4]`, con la subsección `### Agregado`. Explica:
  - `PRIVACIDAD_PLAZO_UNIDAD`, que por omisión es `corridos`, sin cambio de comportamiento;
  - la advertencia explícita: no activar `PRIVACIDAD_PLAZO_UNIDAD=habiles` hasta actualizar laravel-arcop-panel, porque el panel
    mostraría días hábiles como si fueran corridos;
  - `config/feriados-chile.php`: la lista vive en el paquete, no se publica, y hay que renovarla con una versión nueva antes del 1 de enero;
  - el comando, la hora opt-in, el permiso y los correos (`PRIVACIDAD_AVISOS_PLAZO_CORREOS`);
  - que el resolvedor por omisión usa la MISMA habilidad que el panel ARCOP (`arcop.resolver`, o la de `PRIVACIDAD_AVISOS_PLAZO_PERMISO`),
    evaluada con `Gate`: cuenta tanto un `Gate::define` del adoptante como un `Permission` de spatie; que no filtra usuarios
    inactivos (el `Gate::define` debe negarla a los dados de baja, o se enlaza una implementación propia de
    `ResuelveDestinatariosDeAvisos`); y que el costo es lineal en la cantidad de usuarios;
  - que el plazo legal y la unidad los fija Jurídica y no el paquete;
  - las dos comprobaciones nuevas de `privacidad:diagnostico` (unidad inválida y feriados faltantes en `habiles`);
  - «Qué se rompe al subir: nada (parámetro opcional nuevo en el constructor de `Solicitudes`; claves de configuración nuevas con su valor por omisión)»;
  - «cambiar la unidad no recalcula el `vence_en` de las solicitudes ya registradas: solo se aplica a las nuevas, pero el semáforo de
    las existentes pasa a contarse en días hábiles».
- `docs/privacidad/modulo.md`: una sección corta con lo mismo (incluidos la habilidad compartida con el panel, los usuarios
  inactivos y el costo lineal), `APP_TIMEZONE=America/Santiago` (el calendario cuenta los días en
  `app.timezone`) y el ejemplo de `.env`, sin valores reales.

Verificación de la Tarea 4:
los `grep` del CHANGELOG se acotan a la sección nueva (entre `## [Sin publicar]` y el siguiente `## [`), porque
`CHANGELOG.md:4` ya dice «qué se rompe al subir» y las versiones anteriores ya nombran `laravel-arcop-panel`:
```
bash -c 'grep -q "^## \[Sin publicar\]" CHANGELOG.md || { echo "falta: seccion"; exit 1; }; s=$(awk "/^## \\[Sin publicar\\]/{f=1;next} /^## \\[/{f=0} f" CHANGELOG.md); for p in PRIVACIDAD_PLAZO_UNIDAD feriados-chile laravel-arcop-panel "Qué se rompe al subir" "no recalcula" privacidad:avisar-vencimientos privacidad:diagnostico PRIVACIDAD_AVISOS_PLAZO_CORREOS ResuelveDestinatariosDeAvisos Gate inactivos lineal; do grep -qF "$p" <<<"$s" || { echo "falta: $p"; exit 1; }; done; for p in privacidad:avisar-vencimientos APP_TIMEZONE=America/Santiago Gate inactivos lineal; do grep -qF "$p" docs/privacidad/modulo.md || { echo "falta en modulo.md: $p"; exit 1; }; done'
```

## Verificación final
- `bash $S/verificar.sh arcop-plazo-habiles final './vendor/bin/pest'`: la suite COMPLETA en SQLite en memoria. Es obligatoria porque
  `tests/Pest.php:5` aplica `TestCase` a todo `tests/` y `TestCase::defineDatabaseMigrations()` (`tests/TestCase.php:90-93`) carga
  las migraciones fixture nuevas (`usuarios_con_permisos` y las tablas de spatie) en todos los tests, no solo en `tests/Privacidad`.
- `bash $S/verificar.sh arcop-plazo-habiles final './vendor/bin/phpstan analyse --memory-limit=1G src/Privacidad src/MuniSharedServiceProvider.php'`, al nivel de `phpstan.neon` (level 5); no se exige 8.
- `bash $S/verificar.sh arcop-plazo-habiles final './vendor/bin/pint --test'`.
- `bash $S/verificar.sh arcop-plazo-habiles final 'red-team-fuzzer .'` y `bash $S/verificar.sh arcop-plazo-habiles final 'universal-pattern-detector --with-semgrep .'`.
- `test:mariadb` y PHPStan completo quedan PENDIENTES hasta que César empuje la rama (el `CLAUDE.md` del repo,
  línea 84: «No hacer `git push` ni `git merge`: los hace César»). El informe de cierre lo dice explícitamente y no declara la
  tarea verificada contra MariaDB, que es donde pesan las dos migraciones fixture (un DDL hace commit implícito).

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
Plan consolidado tras cinco rondas de crítica (r1, r2 y r3 de Opus; r4 con 11 objeciones; r5 con 8; r6 con 9; r7 con 4; r8 con 5, con el punto 1 resuelto por decisión del arquitecto: resolvedor por `Gate`; r9 con 2; r10 con 5), todas incorporadas en el texto.
Versiones previas: `plan-r4-antes.md` a `plan-r10-antes.md`.
Críticos `copilot,deepseek,opus` (orden de dev-9e: gemini rota la sesión de César hasta que se instale agy-token-vuelta).

PLAN_LISTO
