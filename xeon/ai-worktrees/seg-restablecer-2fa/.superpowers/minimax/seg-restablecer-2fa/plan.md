# Plan: restablecer el segundo factor de una cuenta desde el panel (rescate sin servidor)

## Diagnóstico
- Hoy la única recuperación de una cuenta sin su segundo factor es `panel:codigo-de-rescate {correo} {--force}` por SSH (comando del paquete `vendor/muni-graneros/laravel-muni-mfa`, ver `tests/Feature/CodigoDeRescateTest.php:69-92`). No hay acción de panel.
- Métodos de una cuenta: TOTP en `users.app_authentication_secret` (cast `encrypted`, `app/Models/User.php:339`), tabla `passkeys` (`authenticatable_id`), tabla `mfa_recovery_codes` (`user_id`), tabla `mfa_dispositivos_confiables` (`user_id`). `Muni\Mfa\Metodos\Totp::quitar()` RECHAZA quitar el único método fuerte de un administrador (`tests/Feature/MetodoFuerte/PoliticaDeMetodosTest.php:192-204`): el restablecimiento debe borrar por consulta directa dentro de una transacción, a propósito.
- Corte de sesiones: `sesiones_validas_desde = CerrarSesionesRevocadas::microsegundos(now())` (patrón en `app/Support/CorteDeAccesoPorCambioDeRoles.php:126-131` y `app/Support/Acceso/DesvinculacionDeFuncionario.php:290-303`, que además borra filas de `sessions` si el driver es `database`). El hook `User::booted` (`app/Models/User.php:95-122`) corta Reverb al cambiar esa columna. `remember_token` se rota como en `DesvinculacionDeFuncionario.php:216`.
- Al volver: con `mfa_respaldo_ofrecido_en` en nulo y sin métodos fuertes, `PoliticaDeMetodos::metodoMinimo()` (`app/Support/Acceso/PoliticaDeMetodos.php:52`) devuelve null (entra con correo) y `ExigirMetodoFuerte` (`app/Http/Middleware/ExigirMetodoFuerte.php:94-138`) lo obliga a `mfa.metodos` si es administrador con el interruptor `metodo-fuerte-para-administradores` encendido y la gracia vencida.
- No existe step-up por acción. `Muni\Mfa\Metodos\Totp::verificar(Authenticatable $usuario, string $credencial): bool` (`vendor/.../src/Metodos/Totp.php:40`) sirve para exigir el código TOTP vigente del administrador en el modal. `MarcaDeVerificacion::metodo()` (`vendor/.../src/Support/MarcaDeVerificacion.php:54`) dice con qué método pasó la sesión.
- Auditoría: `activity('seguridad')->causedBy($quien)->performedOn($cuenta)->withProperties([...])->log(...)`; IP solo como `ip_hash = hash_hmac('sha256', $ip, config('app.key'))` (`app/Providers/AppServiceProvider.php:950`). Motivo validado con el helper de `app/Filament/Resources/UserResource.php:965` (`motivoValido`) y el campo `campoDelMotivo()` (`:906`).
- Administradores: `User::role(Roles::ADMINISTRADOR)->vigentes()->get()` (`app/Support/Roles.php:22`, `User.php:216`). Shield deja pasar al administrador en todo `can()`: las acciones comprueban `hasRole(Roles::ADMINISTRADOR)`.
- Avisos del panel: include en `app/Providers/Filament/AdminPanelProvider.php:479-482` (molde `resources/views/partials/aviso-metodo-fuerte.blade.php`); revisiones en `app/Filament/Pages/SaludDelSistema.php:66-81`.

## Patrones de diseño (Refactoring Guru)
Servicio de dominio único (`RestablecimientoDeSegundoFactor`) llamado por la acción Filament, como `DesvinculacionDeFuncionario`: separa la regla de negocio de la UI y deja los candados del servidor en un solo lugar. No amerita otro patrón.

## Tarea 1 — servicio de restablecimiento
Crear `app/Support/Acceso/RestablecimientoDeSegundoFactor.php` (final, inyectable) con:
- `puede(User $quien, User $cuenta): bool` → `$quien->hasRole(Roles::ADMINISTRADOR)` && `$quien` vigente && `! $cuenta->is($quien)` && `$cuenta` vigente && `in_array(MarcaDeVerificacion::metodo(), ['totp','passkey'], true)` && `$quien` tiene TOTP (`filled($quien->app_authentication_secret)`).
- `restablecer(User $quien, User $cuenta, string $codigoTotp, string $motivo, ?string $ip): void`:
  1. `abort_unless($this->puede($quien, $cuenta), 403)`; `abort_if($cuenta->is($quien), 403)`.
  2. Tope: `RateLimiter` llave `restablecer-2fa:{$quien->id}`, máximo 3 por hora; si se excede, `abort(429)`.
  3. `abort_unless(app(Totp::class)->verificar($quien, $codigoTotp), 422)` — el correo nunca sirve de step-up. Un código inválido cuenta en el tope.
  4. Motivo: no vacío, ≤200, sin `@` (reutilizar el criterio de `UserResource::motivoValido`, extrayéndolo a este servicio como `public static function motivoValido(string): bool` y haciendo que UserResource lo llame, sin cambiar su comportamiento).
  5. En `DB::transaction`: contar y borrar `passkeys` (`authenticatable_id`), `mfa_recovery_codes` (`user_id`), `mfa_dispositivos_confiables` (`user_id`); `app_authentication_secret = null`; `mfa_respaldo_ofrecido_en = null`; `remember_token = Str::random(60)`; `sesiones_validas_desde = CerrarSesionesRevocadas::microsegundos(now())`; guardar con `forceFill()->save()`; borrar filas de `sessions` del usuario si `config('session.driver') === 'database'`.
  6. `activity('seguridad')->causedBy($quien)->performedOn($cuenta)->withProperties(['motivo' => $motivo, 'ip_hash' => …, 'borrados' => ['passkeys' => n, 'codigos' => n, 'dispositivos' => n, 'totp' => bool]])->log('mfa.restablecido')`.
  7. Avisos (Tarea 2) tras el commit (`DB::afterCommit`).
Tests `tests/Feature/MetodoFuerte/RestablecerSegundoFactorTest.php` (usar `RolesSeeder`, `conSegundoFactorSuperado()`, fijar `MarcaDeVerificacion::CLAVE_METODO` en sesión, crear TOTP con `app(Totp::class)->nuevoSecreto()` y el código vigente con la librería que use `Totp`, passkey por `DB::table('passkeys')->insert`, códigos con `CodigosDeRecuperacion::generar`; apartar `admin@seguridad.test` como en `tests/Feature/DesvincularDesdeElPanelTest.php:43-44`):
- no administrador → 403 (IDOR); sobre la propia cuenta → 403;
- sesión verificada por correo (`metodo = email`) → `puede()` false y 403;
- código TOTP inválido → 422 y nada borrado; cuarto intento en la hora → 429;
- éxito: quedan 0 passkeys/códigos/dispositivos, TOTP nulo, `mfa_respaldo_ofrecido_en` nulo, `remember_token` distinto, `sesiones_validas_desde` posterior al instante previo, actividad `mfa.restablecido` con causer/subject/motivo/ip_hash y SIN la IP en claro;
- el usuario restablecido (administrador, interruptor encendido) tiene `PoliticaDeMetodos::metodoMinimo()` null (puede entrar con correo) y `MetodoFuerteParaAdministradores::estado()` distinto de `CUMPLE`; tras registrarle un TOTP, `metodoMinimo()` vuelve a ser `'totp'`.
Verificación: `~/bin/carga-segura seg-2fa-t1 -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-restablecer-2fa tests/Feature/MetodoFuerte tests/Feature/DesvincularDesdeElPanelTest.php` (el lock es `_planes`, NO `_plans`).

## Tarea 2 — avisos por correo
`app/Notifications/Seguridad/SegundoFactorRestablecido.php` (`ShouldQueue`, canal `mail`, asunto `[Seguridad Graneros] Se restableció un segundo factor`), con dos variantes por constructor: a la persona afectada («un administrador restableció tu segundo factor; al ingresar te pedirá un código por correo y registrar un método fuerte; si no fuiste tú, avisa a …») y a los administradores vigentes distintos de la cuenta afectada (quién, a quién —nombre, sin correo—, cuándo y el motivo). Sin IP ni secretos en el cuerpo.
Tests: `Notification::fake()`; tras `restablecer()` se envía a la cuenta y a cada administrador vigente salvo la cuenta afectada; ningún cuerpo contiene la IP ni el código.
Verificación: la de la Tarea 1.

## Tarea 3 — acción en el panel
`UserResource::accionRestablecerSegundoFactor(): Action` (pública), agregada a `recordActions` y a `EditUser::getHeaderActions()`. Modal: `TextInput` «Código de tu autenticador» (6 dígitos, requerido, `autocomplete=one-time-code`) + `campoDelMotivo()`; `requiresConfirmation`, color `danger`, `visible`/`authorize` con `RestablecimientoDeSegundoFactor::puede(auth()->user(), $record)`; `action` llama al servicio con `request()->ip()` y muestra `Notification` de éxito; 422 y 429 se muestran como notificación de error legible (no excepción cruda).
Tests (Livewire de Filament): un administrador con sesión TOTP ve la acción y la ejecuta con código válido; no la ve sobre sí mismo; un supervisor no la ve; con sesión por correo no la ve.
Verificación: `~/bin/carga-segura seg-2fa-t3 -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-restablecer-2fa tests/Feature/MetodoFuerte tests/Feature/UserResourceEliminacionTest.php tests/Feature/DesvincularDesdeElPanelTest.php`.

## Tarea 4 — aviso de cobertura de administradores
`app/Support/Acceso/CoberturaDeAdministradores.php` con `conMetodoFuerte(): int` (administradores vigentes con TOTP o passkey) y `conUnSoloMetodo(): Collection` (administradores vigentes con exactamente uno de {TOTP, passkey} y sin códigos de recuperación sin usar). Partial `resources/views/partials/aviso-cobertura-administradores.blade.php` (molde `aviso-metodo-fuerte`), incluido en `AdminPanelProvider.php:479-482`, visible solo a administradores, cuando `conMetodoFuerte() < 2` o `conUnSoloMetodo()` no vacío (texto con nombres, sin correos). Revisión «Administradores con método fuerte» en `SaludDelSistema::revisiones()` (`atención` si < 2 o hay alguno con un solo método; `bien` si no).
Tests: cobertura con 0, 1 y 2 administradores; el aviso aparece/no aparece en el panel; la revisión de salud cambia de estado.
Verificación: `~/bin/carga-segura seg-2fa-t4 -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-restablecer-2fa tests/Feature/MetodoFuerte tests/Feature/Panel`.

## Tarea 5 — runbook
`docs/runbooks/rescate-de-segundo-factor.md`: cuándo usar la acción del panel (otro administrador disponible con TOTP) y cuándo `panel:codigo-de-rescate <correo> --force` por SSH/Tailscale (no queda ningún administrador con método fuerte, o la cuenta afectada es la única administradora); qué hace cada uno (borra métodos y corta sesiones / emite contraseña temporal y código de 5 minutos sin borrar métodos); quién lo corre (administrador de sistemas con acceso al VPS, nunca por chat); cómo verificarlo en la auditoría (`mfa.restablecido` / `mfa.rescate_emitido`). Enlazarlo desde `docs/DESPLIEGUE.md` en la sección de MFA si existe.
Verificación: `test -s docs/runbooks/rescate-de-segundo-factor.md` con `verificar.sh` tarea 5.

Final: `./vendor/bin/pint` sobre los PHP tocados, `./vendor/bin/phpstan analyse --memory-limit=2G` por carga-segura (`seg-2fa-stan`), `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`. Commits por tarea con `git commit --only -- <rutas>`, mensajes en español (`feat(mfa): …`, `docs: …`), sin atribución a IA. CHANGELOG: entrada bajo «Sin publicar».

## Fuera de alcance
vendor (el paquete laravel-muni-mfa), step-up con passkey dentro del modal (queda para después; hoy se exige TOTP), migraciones, cambios a ExigirMetodoFuerte o PoliticaDeMetodos, CI.

PLAN_LISTO
