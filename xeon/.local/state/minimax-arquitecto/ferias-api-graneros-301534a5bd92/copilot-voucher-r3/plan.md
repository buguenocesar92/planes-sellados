# Plan: ronda extra (autorizada por César) — la cola no guarda correos ni testigos en claro

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones`. Reglas: TDD, commit por
tarea `git commit --only -- <rutas>`, español Conventional Commits, sin Co-Authored-By, sin push, sin tocar `.claude/`.
Verificación con `2>&1 | tee -a .superpowers/minimax/copilot-voucher-r3/verificacion.txt`: `make test`, PHPStan en el
contenedor, Pint, bats con PATH limpio, `npm run test:js`, `composer audit`.

## Tarea 1 — Notificaciones encoladas cifradas
Hallazgo: `ConfirmacionController.php:239` e `InscripcionController.php:222,428` usan
`Notification::route('mail', $correo)->notify(...)`; el `AnonymousNotifiable` con el correo (y, en
`ConfirmarInscripcion`, el enlace con el testigo) queda serializado en claro en Redis.
Las tres notificaciones (`ConfirmarInscripcion`, `InscripcionRecibida`, `PuestoAsignado`) implementan
`Illuminate\Contracts\Queue\ShouldBeEncrypted` (Laravel cifra el payload de `SendQueuedNotifications` con la
APP_KEY; confirmarlo en `vendor/laravel/framework/src/Illuminate/Notifications/SendQueuedNotifications.php` y con
context7 si hace falta). Si la clase base `SystemNotification` es de todas, ponerlo ahí solo si todas sus hijas deben
cifrarse; si no, en cada una.
Test nuevo `tests/Feature/Ferias/ColaCifradaTest.php` que pruebe el payload REAL: con la conexión de cola `database`
(sqlite en memoria de los tests, creando la tabla `jobs` si hace falta) o capturando el payload con
`Queue::createPayloadUsing`/el evento `JobQueued`, disparar cada uno de los tres envíos por su endpoint y comprobar que
el payload guardado NO contiene el correo de la inscripción, el testigo del enlace, el nombre ni el RUT; y que el job
se puede ejecutar (`queue:work --once` o equivalente) y el correo sale al destinatario correcto.

## Fuera de alcance
Todo lo demás (v1 del aviso, runner: decisiones ya tomadas).

PLAN_LISTO
