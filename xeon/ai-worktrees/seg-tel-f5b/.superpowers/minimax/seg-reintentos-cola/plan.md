# Plan: reintentos con espera en lo que va a la cola y candado del reporte diario

Rama `feature/claude-seg-reintentos-cola-20261127`, creada desde `origin/develop` (`b5fd833b`). Worktree
`/home/cesar/ai-worktrees/seg-reintentos-cola`. Los tests de aceptación YA están commiteados (`58382ea4`) y **NO se
modifican**: `tests/Feature/ReintentosDeLaColaTest.php` y `tests/Feature/Reportes/ReporteDiarioCandadoYCacheTest.php`
(copia de referencia en `.superpowers/minimax/seg-reintentos-cola/aceptacion/`). Hoy están en rojo (10 fallan, 3 pasan).

REGLAS DE MEMORIA (obligatorias): todo Pest/PHPStan SOLO bajo flock y SOLO los tests del área:
`PEST='flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-reintentos-cola'`
(seg-test.sh levanta MariaDB y Redis propios de este worktree; el arquitecto los borra al terminar, no tú).
PHPStan y pint en docker y bajo el mismo flock:
`flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-reintentos-cola:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G <archivos>`
(pint: `./vendor/bin/pint --test <archivos>` en lugar de `./vendor/bin/phpstan analyse --memory-limit=2G <archivos>`).
Nunca la suite completa. Sin `pkill -f`, sin `migrate:fresh` fuera de la base de seg-test.sh, sin push, sin gh, sin
atribución a IA en commits (mensajes en español, sin Co-Authored-By ni Claude-Session). Commit por tarea con
`git commit --only -- <rutas>`. No tocar `phpunit.xml`, `config/horizon.php` ni `config/queue.php`. `vendor/` está sin
seguimiento y NO se commitea; no correr `composer install`. Toda verificación se registra con
`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-reintentos-cola <N|final> '<comando>'`
(nunca con `tee`). El aviso de phpdotenv «Failed to open stream» y los «warnings» que imprime Pest son del entorno
(el worktree no tiene archivo de entorno): Pest sale 0 igual.

## Diagnóstico

1. `config/horizon.php:275-276` — `supervisor-1` (colas `avisos` y `default`) da `tries: 3`, `timeout: 60` y ningún
   backoff. Todo lo que no declare lo suyo reintenta de inmediato: un corte de un par de segundos del SMTP, de Reverb
   o de la base gasta los 3 intentos seguidos y el trabajo muere en `failed_jobs`.
2. Clases `ShouldQueue` sin `$tries`/`$backoff`/`$timeout` propios (son TODAS las de estas tres carpetas):
   - `app/Listeners/AvisarDelIncidente.php:30` (aviso de pánico, denuncia nueva y asignación; cola `avisos`). Tampoco
     tiene `failed()`: si agota los intentos sólo queda la constancia genérica de `JobFailed`
     (`app/Providers/AppServiceProvider.php:479`), que no dice de qué incidente era.
   - `app/Notifications/Avisos/AvisoDelCad.php:31`, `AvisoDeSenalPerdida.php:29`, `AvisoDePatrullaDetenida.php:24`,
     `AvisoDePatrullaFueraDeComuna.php:18`, `AvisoDeChecklistIncompleta.php:22`.
   - `app/Notifications/Auth/BienvenidaUsuarioNotification.php:12` y `RestablecerContrasenaNotification.php:31`
     (esta última no venía en el encargo, pero es `ShouldQueue` y el candado genérico la incluye).
   - `app/Mail/AvisoAlVecino.php:36`, `EnlaceDelVecino.php:24`, `ReporteDiarioJefatura.php:32`.
3. Cómo toma Laravel 13.36 esas propiedades (verificado en `vendor/`): `Illuminate\Events\Dispatcher.php:748-755`
   copia `tries`, `backoff` y `timeout` del listener a `CallQueuedListener`, y `CallQueuedListener::failed()` llama a
   `failed(<evento>, Throwable)` del listener; `Illuminate\Notifications\SendQueuedNotifications.php:99-101,170` y
   `Illuminate\Mail\SendQueuedMailable.php:88-92,113,144` leen `tries`/`timeout`/`backoff` de la notificación o del
   correo y llaman a su `failed(Throwable)`. Basta con propiedades públicas en cada clase.
4. `app/Console/Commands/EnviarReporteDiarioJefatura.php:58-74` — el candado `reporte-diario-jefatura:<fecha>` (36 h)
   sólo se libera si falla el ENCOLADO. Si el correo falla después, en el worker, el día queda marcado como enviado y
   volver a correr el comando contesta «ya se envió».
5. `app/Mail/ReporteDiarioJefatura.php:82,92-95` — `datos()` llama a `DatosDelReporte::armar()` una vez por correo:
   con N destinatarios, N veces las mismas 7 consultas sobre `incidentes` (más las de turnos). El resultado son
   agregados y folios, sin datos personales (`app/Services/Reportes/ReporteDiarioJefatura.php:15-35`).
6. `MotivoDeFallo::contexto()` (`app/Support/Errores/MotivoDeFallo.php:32`) ya da el contexto de una excepción sin su
   mensaje (clase, código y texto genérico): es lo que se registra, nunca `getMessage()`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son propiedades de configuración por clase, dos métodos `failed()`
  y un `Cache::remember`: un arreglo de causa, no una estructura nueva. Un trait o una clase base «ConReintentos»
  escondería los valores que el candado genérico quiere ver declarados en cada clase.

## Tarea 1 — Política de reintentos en todo lo que va a la cola y `failed()` en el listener

Archivos (sólo estos): `app/Listeners/AvisarDelIncidente.php`, los cinco de `app/Notifications/Avisos/` citados, los dos
de `app/Notifications/Auth/` citados, `app/Mail/AvisoAlVecino.php`, `app/Mail/EnlaceDelVecino.php` y
`app/Mail/ReporteDiarioJefatura.php` (de este último, en esta tarea, sólo las tres propiedades).

En cada clase, tres propiedades públicas declaradas EN la clase concreta (no en `SystemNotification` ni en un trait),
con esta forma y estos valores exactos:

```php
public int $tries = 5;

/** @var list<int> */
public array $backoff = [2, 5, 15, 60];

public int $timeout = 30;
```

| Clase | `$tries` | `$backoff` (s) | `$timeout` (s) | Por qué |
|---|---|---|---|---|
| `AvisarDelIncidente` | 5 | `[2, 5, 15, 60]` | 30 | pánico: reintenta en segundos; el último cubre un corte de un minuto |
| `AvisoDelCad` | 5 | `[2, 5, 15, 60]` | 30 | lo mismo: es la campana y el tiempo real del pánico |
| `AvisoDeSenalPerdida`, `AvisoDePatrullaDetenida`, `AvisoDePatrullaFueraDeComuna`, `AvisoDeChecklistIncompleta` | 4 | `[5, 15, 60]` | 30 | avisos del momento a la central, sin correo |
| `BienvenidaUsuarioNotification` | 4 | `[30, 120, 600]` | 60 | correo: puede esperar |
| `RestablecerContrasenaNotification` | 4 | `[30, 120, 600]` | 60 | correo; el testigo vence a los 60 min y los reintentos suman 12,5 min |
| `AvisoAlVecino` | 4 | `[30, 120, 600]` | 60 | correo |
| `EnlaceDelVecino` | 4 | `[15, 60, 180]` | 60 | correo; el enlace vence a los 15 min y los reintentos suman 4,25 min |
| `ReporteDiarioJefatura` (Mail) | 4 | `[60, 300, 900]` | 60 | correo con PDF; no es urgente |

Ningún `$timeout` supera los 60 s de `supervisor-1` (el candado lo comprueba). Cada clase lleva un comentario corto, en
español y en el tono de los docblocks vecinos, que diga el porqué de SUS valores (no un texto idéntico pegado once
veces).

`AvisarDelIncidente` gana además:

```php
public function failed(IncidenteCreado|IncidenteAsignado $evento, Throwable $error): void
```

que hace UNA llamada `Log::error(<mensaje fijo en español>, [...])` con exactamente estas claves de contexto:
`incidente_id` (`$evento->incidente->id`), `evento` (`$evento::class`) y `motivo` (`MotivoDeFallo::contexto($error)`).
Nunca `$error->getMessage()`, ni el folio, la dirección, el relato o cualquier dato del reportante (Ley 21.719). El
docblock de `failed()` dice que la constancia genérica de `JobFailed` no nombra el incidente y que por eso existe. El
docblock de la clase menciona que un reintento puede repetir un aviso ya entregado a algunos destinatarios
(`Notification::send` no es atómico) y que eso es preferible a un pánico sin avisar.

Test (ya commiteado, no se toca): `tests/Feature/ReintentosDeLaColaTest.php`.

Verificación (cada una con `verificar.sh seg-reintentos-cola 1 '<comando>'`):
1. Antes de tocar código, con `--rojo`: `$PEST --compact tests/Feature/ReintentosDeLaColaTest.php` → falla (exit ≠ 0).
2. Después: `$PEST --compact tests/Feature/ReintentosDeLaColaTest.php tests/Feature/Auditoria/E2ColaDeAvisosDelCadTest.php tests/Feature/HorizonConfiguradoTest.php tests/Feature/SecretosFueraDeLaColaTest.php tests/Feature/CorreosEnColaVanCifradosTest.php tests/Feature/FalloDeTransporteDelCorreoDeRestablecimientoTest.php tests/Feature/CorreoDeRecuperacionEnColaTest.php tests/Feature/AvisoEnVivoConBroadcasterCaidoTest.php`
   → exit 0, 0 fallos.
3. PHPStan (comando de arriba) sobre los 11 archivos tocados → exit 0, «No errors».
4. Pint `--test` sobre los 11 archivos → exit 0.

Criterios de aceptación: los 6 tests de `ReintentosDeLaColaTest` en verde; los valores de la tabla, exactos; ningún
otro cambio de comportamiento en esas clases; commit propio.

## Tarea 2 — El correo fallido libera el candado del día y los números se calculan una vez

Archivos (sólo estos): `app/Mail/ReporteDiarioJefatura.php` y `app/Console/Commands/EnviarReporteDiarioJefatura.php`.

En `App\Mail\ReporteDiarioJefatura`:

```php
/** Minutos que se guardan los números del día (agregados y folios, sin datos personales). */
public const MINUTOS_DE_DATOS_GUARDADOS = 10;

/** La clave del candado que impide el envío doble de un día. */
public static function candado(string $dia): string        // 'reporte-diario-jefatura:'.$dia  (la MISMA clave de hoy)

/** La clave de los números guardados de un día. */
public static function claveDeDatos(string $dia): string   // 'reporte-diario-jefatura:datos:'.$dia

public function failed(Throwable $error): void
```

- `failed()`: `Cache::forget(self::candado($this->dia))` y UNA llamada `Log::error(<mensaje fijo en español>, [...])`
  con exactamente las claves `dia` (`$this->dia`) y `motivo` (`MotivoDeFallo::contexto($error)`). Ni en el mensaje ni
  en el contexto va la dirección del destinatario, `$error->getMessage()` ni el carácter `@`.
- `datos()`: conserva la memoización por instancia y, debajo, usa
  `Cache::remember(self::claveDeDatos($this->dia), now()->addMinutes(self::MINUTOS_DE_DATOS_GUARDADOS), fn () => DatosDelReporte::armar(Carbon::parse($this->dia)))`.
  El tipo de retorno sigue siendo `DatosDelReporteDiario` para PHPStan nivel 8 (anotar el `mixed` de `remember`, sin
  `@phpstan-ignore`).
- Docblock de la clase: actualizar el párrafo que hoy dice que ni Redis ni `failed_jobs` guardan una copia del
  reporte — al trabajo en cola sigue viajando sólo la fecha, pero los números del día (agregados y folios, sin datos
  personales) quedan 10 minutos en el caché para no recalcularlos por destinatario. Y documentar en `failed()` la
  consecuencia: con el candado libre, volver a correr `reportes:diario-jefatura` reenvía a TODOS los destinatarios del
  día, también a los que sí lo recibieron; es deliberado (un reporte repetido es mejor que un día sin reporte) y nada
  lo relanza solo: lo hace quien vea el error en el log.

En `App\Console\Commands\EnviarReporteDiarioJefatura::handle()`:
- La clave del candado sale de `ReporteDiarioJefatura::candado($fecha)` (no se repite el literal).
- Con `--forzar`, además de renovar el candado, `Cache::forget(ReporteDiarioJefatura::claveDeDatos($fecha))`: quien
  fuerza un reenvío quiere los números de ahora.
- Actualizar el docblock de la clase (el candado también se libera si el correo falla en el worker).
- Nada más cambia: mismo TTL de 36 h, mismos mensajes, mismo `catch` del encolado.

Test (ya commiteado, no se toca): `tests/Feature/Reportes/ReporteDiarioCandadoYCacheTest.php`.

Verificación (cada una con `verificar.sh seg-reintentos-cola 2 '<comando>'`):
1. Antes de tocar código, con `--rojo`: `$PEST --compact tests/Feature/Reportes/ReporteDiarioCandadoYCacheTest.php`
   → falla (exit ≠ 0).
2. Después: `$PEST --compact tests/Feature/Reportes tests/Feature/ReintentosDeLaColaTest.php` → exit 0, 0 fallos.
3. PHPStan sobre los dos archivos → exit 0. Pint `--test` sobre los dos → exit 0.

Criterios de aceptación: los 7 tests de `ReporteDiarioCandadoYCacheTest` y el resto de `tests/Feature/Reportes` en
verde; commit propio.

## Tarea 3 — CHANGELOG

Archivo: `CHANGELOG.md`, sección `## [Sin publicar]`, bajo `### Corregido` (créala dentro de «Sin publicar» si no
existe, en el orden de Keep a Changelog). Dos entradas en el estilo del archivo (negrita inicial, lenguaje de quien
opera, sin nombres de clases salvo el comando):
- Los avisos y correos en cola ya no gastan sus intentos seguidos ante un corte breve: el aviso de pánico reintenta a
  los 2, 5, 15 y 60 s; los correos esperan de 30 s a 15 min según el caso; si el aviso de un incidente agota los
  intentos queda en el log con el id del incidente y sin datos personales. **Al desplegar:** nada.
- Reporte diario a la jefatura: si un correo falla en el worker tras agotar los reintentos, el día deja de quedar
  marcado como enviado y el error queda en el log (sin direcciones); volver a correr `reportes:diario-jefatura`
  reenvía a todos los destinatarios. Los números del día se calculan una vez y se guardan 10 minutos (sólo agregados
  y folios). **Al desplegar:** nada.

Verificación: `verificar.sh seg-reintentos-cola 3 '$PEST --compact tests/Feature/DocumentacionAlDiaTest.php'` → exit 0.
Commit propio.

## Verificación final

Con `verificar.sh seg-reintentos-cola final '<comando>'`: `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`
y otra vez el comando 2 de la Tarea 1 junto con `tests/Feature/Reportes` y `tests/Feature/DocumentacionAlDiaTest.php`.
`git status --short` sin cambios rastreados pendientes (`vendor/` y `.superpowers/` están ignorados).
`git diff 58382ea4 -- tests/` vacío: los tests de aceptación no se tocaron.

## Fuera de alcance

- `config/horizon.php`, `config/queue.php`, `routes/console.php`, `phpunit.xml`, los Jobs de `app/Jobs`, los listeners
  síncronos y `AlertaTecnica` (no es `ShouldQueue` a propósito).
- Relanzar solo el reporte diario tras un fallo, o marcar la entrega por destinatario para no repetirle a quien ya lo
  recibió: se informa a César como hallazgo, no se construye acá.
- Modificar, renombrar o borrar cualquier test existente; refactors, traits o clases base nuevas.
- Push, PR, merge y cualquier comando `gh`.

PLAN_LISTO
