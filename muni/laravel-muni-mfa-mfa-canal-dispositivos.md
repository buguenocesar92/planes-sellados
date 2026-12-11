# laravel-muni-mfa: dispositivos confiables y step-up de dos factores (2026-11-16)

Rama local `feature/claude-mfa-dispositivos-20261116` (worktree `/tmp/ai-worktrees/laravel-muni-mfa-claude-mfa-dispositivos-20261116`),
base `5d1cd87`. Sin push, sin PR, sin despliegue.

## Qué se hizo

**Tarea 1 — dispositivos confiables y step-up de dos factores** (commit `fd5e775`, plan
`.superpowers/minimax/mfa-canal-dispositivos/plan.md`).

El segundo factor por correo se ceñía a un solo factor. Ahora el paquete tiene un «step-up»: cuando la cuenta tiene
más de un canal disponible se piden **dos canales DISTINTOS**, no dos veces el mismo. Todo está apagado por omisión
(`MFA_STEP_UP_ENABLED=false`): con el interruptor apagado no se toca la sesión, ni el ingreso, ni los middlewares.

- `src/Support/TrustedDevice.php`: los dispositivos en los que la persona ya se verificó. El token sale de
  `random_bytes(32)`, en la base queda **solo** su huella (`sha256`) y la cookie lo lleva cifrado
  (`Crypt::encryptString`), HttpOnly, Secure y SameSite=Lax. Sin IP, sin ASN, sin GeoIP: la Ley 21.719 los trata
  como datos personales y acá no hacen falta. La cookie es de confianza, **no** un segundo factor: decide si se pide
  uno o dos.
- `src/Support/StepUp.php`: el estado del step-up (la clave del primer canal y su instante), la ventana de
  `window_minutes`, el rechazo del mismo canal dos veces y la regla de que una cuenta con un solo canal (solo
  correo) no queda bloqueada.
- `src/Support/DesafioMfa.php`: `verificar()` acepta `$marcarSesion` (por omisión `true`, el comportamiento de
  siempre). Con `false` el factor se valida y se audita, pero la sesión **no** se marca: es el primer factor de un
  step-up.
- `src/Livewire/VerificarMfa.php`: con el interruptor encendido, el primer éxito no redirige ni marca; muestra el
  segundo selector y exige un canal distinto.
- `src/Livewire/MetodosDeVerificacion.php`: `confiarEsteDispositivo()`, `revocarDispositivo()` y
  `revocarTodosLosDispositivos()`.
- `database/migrations/crear_dispositivos_mfa_confiables.php.stub`: migración publicable (no se carga sola).
- Auditoría: `mfa.dispositivo_confiable`, `mfa.dispositivo_revocado`, `mfa.dispositivos_revocados`, sin token, sin
  cookie, sin IP.
- Cambio de contraseña (`Illuminate\Auth\Events\PasswordReset`) y rescate de cuenta revocan los dispositivos.
  `TrustedDevice::revocarTodos()` queda expuesto para que cada sistema lo invoque en su rutina de invalidación.

**Ronda de corrección** (commit `b83f9e2`): la revisión pidió cuatro cambios, todos resueltos.

- `POST /verificar-mfa/passkey/verificar` marcaba la sesión con **un solo factor** y aceptaba el mismo canal dos
  veces: con el interruptor encendido era un camino para saltarse el segundo factor. Ahora la ruta aplica las mismas
  guardas que la pantalla. La decisión de «¿marco la sesión?» y la resolución del factor viven en `StepUp`
  (`marcaLaSesion()` y `resolverElFactor()`), que usan **tanto** la pantalla como la ruta HTTP: la divergencia
  entre ambos caminos era la causa del bug.
- `revocarDispositivo()` borraba la cookie del navegador actual aunque se revocara el dispositivo de **otro**
  navegador. La cookie ahora solo se borra si el revocado era el de esta sesión.
- La invariante de `mfa.verificado` ahora cubre también las rutas de passkey (`mfa.passkey.register.options` y
  `mfa.passkey.register`): la cookie de dispositivo no habilita registrar una credencial nueva en la cuenta.
- El test de aislamiento entre cuentas no probaba el aislamiento: ahora registra un dispositivo de otra cuenta,
  intenta revocar su `id` desde esta sesión y comprueba que la fila de la otra cuenta sigue existiendo.

Tests nuevos: `tests/Feature/MfaTrustedDeviceTest.php` y `tests/Feature/MfaStepUpTest.php`. No se modificó ninguna
aserción existente.

## Verificación

- Rojo antes del código: 3 tests caídos (2 de la ruta HTTP de passkey + 1 de la cookie), registrado en
  `verificacion.txt` con `--rojo`.
- Suite completa: 613 pruebas en verde (Pest sobre Testbench, SQLite en memoria).
- PHPStan nivel 8 sin errores (sin baseline) y Pint en verde.
- `red-team-fuzzer` y `universal-pattern-detector --with-semgrep`: 0 hallazgos altos y medios. Los 10 BAJO que
  reportan son preexistentes; uno aparece ahora en el alcance del escáner (`PasskeyMfaController::registrar()`,
  lista larga de parámetros) y **no se tocó** porque arreglarlo exigiría cambiar la firma de `Passkey::registrar()`,
  fuera de alcance.
- Revisión: Codex **APROBADO** en `revision-3.md` («cumple el plan y corrige los cuatro hallazgos anteriores, no
  detecté problemas de seguridad ni cambios fuera de alcance»).

## Pendiente

- **Publicar la rama (push y PR) lo hace César.** La aprobación quedó **provisional**: el diff toca auth (endpoint
  de segundo factor) y la zona sensible exige una segunda opinión, que no se pudo obtener — Copilot está sin cuota en
  sus dos modelos (`gpt-6.1-sol` y `auto`) y Gemini está vetado en repos municipales. `confirmar` se reintentó tres
  veces, incluido un reintento con el enfriamiento vencido: la limitación es de cuota del proveedor, no del código.
  Con `confirmar` pendiente, el hook `arquitecto-guard-push.sh` bloquea el push.
- No se encendió Telegram, WhatsApp ni el step-up: el interruptor sigue apagado por omisión y el plan completo los
  deja para tareas propias.
- No se tocaron README ni CHANGELOG: la versión 1.26.0 y las variables nuevas se anuncian con la tarea que encienda
  los canales.
