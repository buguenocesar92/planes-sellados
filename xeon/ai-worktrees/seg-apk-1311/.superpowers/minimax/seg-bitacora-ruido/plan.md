# Plan: la bitácora deja de crecer una fila por rechazo (hallazgo B-4)

Rama `bugfix/claude-seg-bitacora-ruido-20261127` desde origin/develop `b5fd833b`. Worktree
`/home/cesar/ai-worktrees/seg-bitacora-ruido`. Slug `seg-bitacora-ruido`.

REGLAS (obligatorias):
- Todo Pest SOLO así (levanta MariaDB y Redis propios de este worktree; nunca la suite completa):
  `PEST='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-bitacora-ruido'`
- PHPStan y Pint en docker y bajo el mismo candado:
  `PHPD='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u 1000:1000 -v /home/cesar/ai-worktrees/seg-bitacora-ruido:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G'`
  (`$PHPD ./vendor/bin/phpstan analyse --memory-limit=2G <archivos>` y `$PHPD ./vendor/bin/pint --test <archivos>`).
- Cada verificación se registra con `bash $S/verificar.sh seg-bitacora-ruido <N|final> [--rojo] '<comando>'`
  (`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`), con el comando ya expandido (sin `$PEST` literal).
- Sin `pkill -f`, sin `migrate:fresh`, sin push, sin `gh`, sin atribución a IA en commits (mensajes en español, sin
  Co-Authored-By). Commit por tarea con `git commit --only -- <rutas>`. No tocar `phpunit.xml`. `vendor/` está sin
  seguimiento y NO se commitea. El aviso de phpdotenv «Failed to open stream» que imprime Pest es del entorno y no es un
  fallo.
- El test de aceptación lo escribió el arquitecto y NO se modifica: se copia byte a byte (Tarea 1).

## Diagnóstico

1. `app/Http/Controllers/Api/CamaraController.php:243-249` — cada 401 del canal de cámaras escribe una fila en
   `activity_log` (`log_name = seguridad`). La ruta no está autenticada y su limitador
   (`app/Providers/AppServiceProvider.php:669`) deja 120 por minuto y por IP: 172.800 filas al día por cada IP.
2. `app/Providers/AppServiceProvider.php:844-851` — el listener de `Illuminate\Auth\Events\Failed` escribe una fila por
   cada credencial rechazada de `/login` y del panel (hasta 30 por minuto y por red con el tope encendido, sin tope por
   red en los entornos donde `seguridad.limitar_intentos` está apagado).
3. `app/Http/Controllers/Api/AudioController.php:209-241` + `routes/api.php:317-321` — `POST
   /api/patrullero/audio/descartado` escribe una fila por llamada y sólo tiene el `throttle:120,1` compartido del grupo:
   un token de patrullero puede dejar 172.800 filas al día en el canal `audios`.
4. Reproducido por el test de aceptación (`.superpowers/minimax/seg-bitacora-ruido/BitacoraDeRechazosTest.php.txt`):
   corrido contra `b5fd833b` fallan sus 11 pruebas (100 filas por 100 rechazos, 30 por 30 ingresos, 204 donde debe haber
   429, clases inexistentes).
5. Restricciones que NO se pueden romper: la Ley 21.719 exige poder demostrar los accesos rechazados (se agrega, no se
   elimina); el correo probado, el RUT y la IP nunca van en claro ni en la bitácora ni en la llave de caché ni en la
   cola; la fila de un rechazo aislado queda idéntica a la de hoy (`tests/Feature/RegistroDeIntentosFallidosTest.php` y
   `tests/Feature/CamaraIncidenteTest.php` la leen con `->sole()`); los rechazos responden igual (401 «Token de cámara
   inválido.», «Credenciales inválidas.»).
6. La app de terreno traga el error de `audio/descartado` (`resources/app-terreno/turno.ts:2505-2512`, `catch` con
   `console.error`): un 429 pierde ese registro. Por eso el tope propio es holgado (20 por minuto y 200 por hora por
   persona; la app llama una vez por grabación descartada) y no más bajo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos llamadores (cámaras y el listener de ingreso) de una misma función de agregación con contador en caché y un trabajo de cola que cierra la ventana; no hay tres variantes de comportamiento ni un acoplamiento que pida una jerarquía. Una clase de apoyo estática, como `LimiteDeIntentos`, alcanza.

## Tarea 1: el test de aceptación entra tal cual y queda en rojo

- `mkdir -p tests/Feature/Seguridad` y
  `cp .superpowers/minimax/seg-bitacora-ruido/BitacoraDeRechazosTest.php.txt tests/Feature/Seguridad/BitacoraDeRechazosTest.php`.
- Comprobar: `sha256sum tests/Feature/Seguridad/BitacoraDeRechazosTest.php` =
  `fc3bcdf0d765f1206076e53a477ff9e1326d0afcdf819777f97bcf47ee0ae321`. Ese hash debe seguir igual al terminar TODO el plan.
- Verificación (rojo): `bash $S/verificar.sh seg-bitacora-ruido 1 --rojo '<PEST> tests/Feature/Seguridad/BitacoraDeRechazosTest.php'`
  → falla (11 pruebas en rojo).
- Verificación (verde): `bash $S/verificar.sh seg-bitacora-ruido 1 'sha256sum -c <<< "fc3bcdf0d765f1206076e53a477ff9e1326d0afcdf819777f97bcf47ee0ae321  tests/Feature/Seguridad/BitacoraDeRechazosTest.php"'` → `OK`.
- Commit: `Agrega el candado de la bitácora de rechazos (B-4), todavía en rojo`.

## Tarea 2: tope propio de `audio/descartado`

Archivos: `app/Providers/AppServiceProvider.php`, `routes/api.php`.

- En `AppServiceProvider`, junto a `RateLimiter::for('camaras', …)` (línea 669), un limitador nombrado
  `audio-descartado` (acá y no en el archivo de rutas: producción corre `route:cache`) que devuelve DOS límites con
  llaves distintas, por persona:
  ```php
  RateLimiter::for('audio-descartado', function (Request $request): array {
      $quien = (string) ($request->user()?->getAuthIdentifier() ?? $request->ip());

      return [
          Limit::perMinute(20)->by('audio-descartado:minuto:'.$quien),
          Limit::perHour(200)->by('audio-descartado:hora:'.$quien),
      ];
  });
  ```
  Con un comentario encima que diga por qué (cada llamada es una fila de `activity_log`; la app llama una vez por
  grabación descartada; el 429 pierde ese registro en el teléfono, por eso el tope es holgado).
- En `routes/api.php:321`, a la ruta `audio.descartado` y sólo a ella: `->middleware('throttle:audio-descartado')`
  (antes de `->name(...)`). El `throttle:120,1` del grupo se queda. Actualizar el comentario de las líneas 302-307
  («Mismo throttle que el resto…») para que diga que además tiene tope propio.
- `AudioController::descartado()` NO cambia: cada descarte aceptado sigue dejando su fila.
- Verificación:
  - `bash $S/verificar.sh seg-bitacora-ruido 2 '<PEST> tests/Feature/Seguridad/BitacoraDeRechazosTest.php --filter=descartado'` → 2 pruebas verdes.
  - `bash $S/verificar.sh seg-bitacora-ruido 2 '<PEST> tests/Feature/DictadoTest.php tests/Feature/SubidaDeAudioTest.php tests/Feature/AbilidadesTokenTerrenoTest.php'` → verdes.
- Commit: `Tope propio para el registro de descartes de audio` (cuerpo: por qué 20/min y 200/h).

## Tarea 3: `BitacoraDeRechazos` y el cierre de ventana; cámaras e ingreso la usan

Archivos nuevos: `app/Support/Seguridad/BitacoraDeRechazos.php`, `app/Jobs/CerrarVentanaDeRechazos.php`.
Archivos modificados: `app/Http/Controllers/Api/CamaraController.php` (sólo `verificarToken`),
`app/Providers/AppServiceProvider.php` (sólo el listener de `Failed`, líneas 834-851).

### Contrato de `App\Support\Seguridad\BitacoraDeRechazos` (`final class`, métodos estáticos, sin estado: Octane)

```php
public const int VENTANA_SEGUNDOS = 60;
public const int CONSERVAR_CONTADOR_SEGUNDOS = 7200;

/**
 * @param  array<string, string>  $dimensiones  nombre => material (IP, huella de la cuenta). Nunca se guarda en claro.
 * @param  array<string, mixed>  $propiedades  las de la fila de siempre
 */
public static function anotar(string $canal, string $descripcion, array $dimensiones, array $propiedades): void
```

Comportamiento, exacto:
1. Ventana FIJA: `$balde = intdiv(now()->getTimestamp(), 60)`; la ventana va de `$balde * 60` a `($balde + 1) * 60`.
2. Por cada dimensión, la llave del contador es
   `'rechazos:'.$canal.':'.$nombre.':'.hash_hmac('sha256', $nombre.'|'.$material, HuellaDeCuenta::clave()).':'.$balde`.
   El material (IP, correo, huella) nunca aparece en la llave. Contar con `Cache::add($llave, 0, 7200)` seguido de
   `$n = (int) Cache::increment($llave)` (atómico; por la fachada `Cache`, el test la intercepta).
3. Si TODAS las dimensiones dieron `$n === 1`: se escribe la fila de siempre, idéntica a la de hoy:
   `activity('seguridad')->withProperties($propiedades)->log($descripcion)`. Si alguna dio más de 1, esa fila NO se
   escribe (el rechazo queda contado en la fila agregada de esa dimensión).
4. Por cada dimensión con `$n === 2`: se crea su fila agregada, `activity('seguridad')`, descripción
   `$descripcion.' (agregado por ventana)'`, propiedades = `$propiedades` (sin `ip_hash` cuando la dimensión no es
   `ip`: una fila por cuenta junta muchas IP) más
   `['agregado' => true, 'agrupado_por' => $nombre, 'conteo' => 2, 'ventana_desde' => <ISO 8601 del inicio de la ventana>, 'ventana_segundos' => 60, 'estado' => 'abierta']`.
   Después: guardar el id de esa fila en `Cache::put($llave.':fila', $id, 7200)` y encolar
   `CerrarVentanaDeRechazos::dispatch($id, $llave, ($balde + 1) * 60)->delay(<segundos que faltan para el fin de la ventana> + 5)`.
5. Por cada dimensión con `$n >= 4` y `$n` potencia de dos (`($n & ($n - 1)) === 0`): leer el id de `$llave.':fila'`;
   si existe y la fila sigue con `estado = 'abierta'` y su `conteo` es menor que `$n`, actualizar `conteo` a `$n` en
   esa MISMA fila (nunca una fila nueva). Si el id no está (carrera con el paso 4), no hacer nada: el cierre lo corrige.
   Así una ventana con N rechazos hace a lo sumo `2 + log2(N)` escrituras en `activity_log` y la fila abierta nunca
   declara más que lo real ni menos que la mitad.
6. El conteo es el total de rechazos de esa llave en la ventana, INCLUIDO el primero.
7. Falla hacia dejar rastro y nunca rompe la respuesta: si contar en la caché lanza una excepción ANTES de haber
   escrito alguna fila en esta llamada, se hace `report($e)` y se escribe la fila de siempre (paso 3). Un fallo
   POSTERIOR (guardar el puntero, encolar el cierre, actualizar la fila) se reporta con `report($e)` y no escribe nada
   más. `anotar()` no deja escapar ninguna excepción.
8. Docblock de clase en español, con el porqué (B-4, Ley 21.719: se agrega, no se elimina; qué significa `estado`).

### Contrato de `App\Jobs\CerrarVentanaDeRechazos`

`final class … implements ShouldQueue`, `use Queueable, InteractsWithQueue;`, cola por omisión (`default`),
`public int $tries = 5;`, `public int $timeout = 15;`.
Constructor: `(public readonly int $actividadId, public readonly string $llaveDelContador, public readonly int $finDeLaVentana)`.
`handle(): void`:
- Si `now()->getTimestamp() < $this->finDeLaVentana`: `$this->release($this->finDeLaVentana - now()->getTimestamp() + 1)`
  y volver SIN tocar la fila (la cola `sync` de las pruebas, o un worker adelantado, no pueden fijar un conteo parcial).
- Buscar la fila (`Spatie\Activitylog\Models\Activity::find`). Si no existe o su `estado` no es `abierta`: volver
  (idempotente).
- Leer `Cache::get($this->llaveDelContador)`. Si es numérico y mayor o igual que el `conteo` de la fila:
  `conteo = (int) valor`, `estado = 'cerrada'`. Si no está (caché vaciada o vencida) o es menor: `conteo` se queda como
  está y `estado = 'cerrada_sin_contador'` (cota inferior; no se inventa un número).
- Guardar las propiedades en esa misma fila. No escribe filas nuevas.

### Llamadores

- `CamaraController::verificarToken()` (líneas 243-249): reemplazar el `activity('seguridad')…->log(...)` por
  ```php
  BitacoraDeRechazos::anotar(
      'camaras',
      'Intento rechazado en el canal de cámaras',
      ['ip' => (string) $request->ip()],
      ['canal' => 'camaras', 'ip_hash' => hash_hmac('sha256', (string) $request->ip(), (string) config('app.key')), 'con_token' => $recibido !== ''],
  );
  ```
  El `abort(401, 'Token de cámara inválido.')` queda igual. Ampliar el comentario existente con una frase sobre la
  agregación.
- Listener de `Failed` (`AppServiceProvider.php:844-851`): mismas propiedades de hoy (`guard`, `ip_hash`), canal
  `'login:'.$evento->guard`, descripción `'Credenciales rechazadas'`, dimensiones `['ip' => (string) request()->ip()]`
  y, sólo si `$evento->credentials['email'] ?? null` es un string no vacío tras `trim`, además
  `'cuenta' => HuellaDeCuenta::paraLimitador($correo)` (la huella normaliza mayúsculas y espacios; el correo en claro no
  sale del listener). Actualizar el comentario del listener: el correo sigue sin registrarse; ahora se agrega por
  ventana, por IP y por cuenta, y la fila por cuenta no guarda ni el correo ni su huella.

### Verificación (todas con `verificar.sh seg-bitacora-ruido 3 '<comando>'`)

- `<PEST> tests/Feature/Seguridad/BitacoraDeRechazosTest.php` → 11 pruebas verdes.
- `<PEST> tests/Feature/RegistroDeIntentosFallidosTest.php tests/Feature/CamaraIncidenteTest.php tests/Feature/Auditoria/ATopeDeIngresoDelPanelTest.php tests/Feature/Auditoria/GVariantesUnicodeTest.php tests/Feature/MfaTopesDeIntentosTest.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php tests/Feature/Auditoria/C24LoginWebOlvidaMfaTest.php tests/Feature/HorizonConfiguradoTest.php`
  → verdes. Si una prueba EXISTENTE fallara porque contaba «una fila de `seguridad` por cada fallo» dentro de un mismo
  minuto, NO se cambia el código para complacerla ni se toca la prueba: se escribe el caso exacto en `bloqueo.md` y se
  detiene (lo decide el arquitecto).
- `<PHPD> ./vendor/bin/phpstan analyse --memory-limit=2G app/Support/Seguridad/BitacoraDeRechazos.php app/Jobs/CerrarVentanaDeRechazos.php app/Http/Controllers/Api/CamaraController.php app/Providers/AppServiceProvider.php`
  → `[OK] No errors`.
- `<PHPD> ./vendor/bin/pint --test app/Support/Seguridad/BitacoraDeRechazos.php app/Jobs/CerrarVentanaDeRechazos.php app/Http/Controllers/Api/CamaraController.php app/Providers/AppServiceProvider.php routes/api.php`
  → sin diferencias.
- Commit: `La bitácora agrega los rechazos repetidos por ventana en vez de una fila por petición` (cuerpo: B-4, primer
  rechazo + fila con conteo, cierre por cola, Ley 21.719).

## Tarea 4: CHANGELOG y documentación

- `CHANGELOG.md`, `## [Sin publicar]` → `### Seguridad` (línea 517): PRIMER ítem, estilo de los vecinos (líneas ≤ 120
  columnas, sangría de dos espacios). Debe decir, en lenguaje de quien opera: (a) los rechazos repetidos del canal de
  cámaras y de los ingresos ya no escriben una fila por petición: el primero deja su fila y los siguientes del mismo
  minuto quedan en UNA fila «(agregado por ventana)» con `conteo`, por IP y —en los ingresos— también por cuenta, sin
  guardar el correo ni la IP en claro; nada se deja de contar (Ley 21.719); (b) el conteo exacto lo fija un trabajo de la
  cola `default` al cerrar el minuto; mientras tanto la fila dice `estado: abierta` y lleva una cota inferior, y
  `cerrada_sin_contador` significa que la caché se vació antes del cierre; (c) `audio/descartado` tiene tope propio de
  20 por minuto y 200 por hora por patrullero; (d) candado: `tests/Feature/Seguridad/BitacoraDeRechazosTest.php`;
  (e) `**Al desplegar:** nada.` (no hay migración ni variable nueva; el cierre usa la cola `default`, que ya atiende
  `supervisor-1`).
- `docs/seguridad/limites-de-intentos.md`: una sección corta al final, «Qué queda en la bitácora cuando se rechaza»,
  con lo mismo de (a) y (b) y cómo leer una fila agregada (`agrupado_por`, `conteo`, `ventana_desde`, `estado`), y el
  tope de `audio/descartado`.
- Verificación: `bash $S/verificar.sh seg-bitacora-ruido 4 '<PEST> tests/Feature/DocumentacionAlDiaTest.php'` → verde.
- Commit: `Documenta la agregación de rechazos en la bitácora`.

## Final

Con `bash $S/verificar.sh seg-bitacora-ruido final '<comando>'`, cada uno por separado:
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`
- `<PEST> tests/Feature/Seguridad/BitacoraDeRechazosTest.php tests/Feature/RegistroDeIntentosFallidosTest.php tests/Feature/CamaraIncidenteTest.php tests/Feature/DictadoTest.php tests/Feature/DocumentacionAlDiaTest.php`
- `sha256sum -c <<< "fc3bcdf0d765f1206076e53a477ff9e1326d0afcdf819777f97bcf47ee0ae321  tests/Feature/Seguridad/BitacoraDeRechazosTest.php"`

`git status --short` sin cambios rastreados pendientes. Dejar `reporte.md` en
`.superpowers/minimax/seg-bitacora-ruido/` con los commits y cualquier desviación.

## Fuera de alcance

- `TokenTerrenoController::anotarElRechazo()` (`/api/terreno/token`): mismo patrón de una fila por fallo, ya acotado
  por `LimiteDeIntentos`; no lo nombra el hallazgo. Queda anotado para el arquitecto, no se toca.
- Guardar en la bitácora la cuenta atacada o su huella (decisión de privacidad pendiente de César,
  `AppServiceProvider.php:867-874`).
- Que la app de terreno reintente un `audio/descartado` que recibió 429 (`resources/app-terreno/`).
- El limitador `camaras` (120/min), `LimiteDeIntentos`, `AudioController`, migraciones, `config/horizon.php`,
  `routes/console.php`, `phpunit.xml`, el test de aceptación, cualquier otro test existente.
- La suite completa, push, PR, `gh`.

PLAN_LISTO
