# Plan: correcciones de la auditoría al restablecimiento del segundo factor

## Diagnóstico
Auditoría independiente (veredicto CAMBIOS) sobre `960f1b52..4c1e5658`:
- **M-1** `app/Support/Acceso/RestablecimientoDeSegundoFactor.php:115-150`: no revoca los tokens Sanctum ni las llaves de huella de terreno. El hook de `app/Models/User.php:60-62` solo revoca con `wasChanged('password')`, y `sesiones_validas_desde` no alcanza a los Bearer; un teléfono perdido sigue usando la API de terreno hasta 30 días (`config/sanctum.php:55`). `app/Support/Acceso/DesvinculacionDeFuncionario.php:192-193` sí lo hace (huella primero con `CredencialesDeHuella::revocarDeCuenta`, luego `tokens()->delete()`).
- **B-1** `:103-105`: `tooManyAttempts` y `hit` por separado; peticiones paralelas saltan el tope.
- **B-2** `:96-116`: `puede()` y el TOTP se validan fuera del bloqueo y solo se bloquea la fila de `$cuenta`: dos administradores pueden restablecerse el uno al otro a la vez y quedar ambos sin método fuerte.
- **B-3** `app/Support/Acceso/CoberturaDeAdministradores.php:28-33` y `app/Filament/Pages/SaludDelSistema.php:417-421`: cuenta TOTP **o** passkey, pero rescatar exige TOTP (`RestablecimientoDeSegundoFactor.php:86`): garantía falsa.
- **B-4** `:61-66` y `app/Notifications/Seguridad/SegundoFactorRestablecido.php:72`: el motivo admite URLs y markdown que llegan a la auditoría y a los correos.

## Patrones de diseño (Refactoring Guru)
No amerita patrón nuevo: correcciones dentro del servicio existente.

## Tarea 1 — M-1: revocar huella y tokens
Dentro de la transacción de `restablecer()`, en este orden: `app(CredencialesDeHuella::class)->revocarDeCuenta($cuentaBloqueada)` y luego `$cuentaBloqueada->tokens()->delete()` (verificar en el código real los nombres exactos usados en `DesvinculacionDeFuncionario.php:185-200`). Sumar `'tokens' => n` a `borrados` de la auditoría.
Test (en `tests/Feature/MetodoFuerte/RestablecerSegundoFactorTest.php`): la cuenta con un token `createToken('terreno', ['terreno'])` y una llave de huella queda con 0 tokens y la huella revocada tras restablecer.

## Tarea 2 — B-1: tope atómico
Reemplazar la consulta + `hit` por `$n = RateLimiter::hit($llave, 3600); abort_if($n > self::TOPE_DE_INTENTOS, 429, …)` (o la constante que use hoy). Mantener que todo intento cuenta.
Test: con `RateLimiter::partialMock()` donde `tooManyAttempts` devuelve false y `hit` devuelve 99, `restablecer()` aborta con 429 y no borra nada.

## Tarea 3 — B-2: bloqueo de ambas filas y revalidación
Dentro de la transacción, `lockForUpdate` sobre las filas de `$quien` y `$cuenta` en orden de id ascendente; con `$quien` recargado bajo candado, abortar 403 si ya no tiene TOTP (`app_authentication_secret` nulo) o si su ingreso es anterior a su propio corte (usar la API real de `CerrarSesionesRevocadas` del paquete, p. ej. `ingresoPosteriorAlCorte`, leyendo el vendor). La verificación del TOTP puede quedar fuera, pero la decisión final se toma con las filas bloqueadas.
Test: un doble de `Totp` cuyo `verificar()` simule que a `$quien` ya lo restablecieron (DB update de `app_authentication_secret` a null y `sesiones_validas_desde` a ahora) y devuelva true → 403 y la cuenta destino conserva sus métodos.

## Tarea 4 — B-3: cobertura de rescate real
En `CoberturaDeAdministradores` agregar `puedenRescatar(): int` (administradores vigentes con TOTP). El aviso del panel y la revisión de Salud del sistema usan `puedenRescatar() < 2` como condición de «atención» (texto: «menos de dos administradores pueden restablecer el segundo factor de otra cuenta: hace falta TOTP»); `conMetodoFuerte()` queda solo informativo.
Test: un administrador con TOTP y otro solo con passkey → `puedenRescatar() === 1` y la revisión da «atención».

## Tarea 5 — B-4: motivo sin URLs y correo escapado
`motivoValido()` además rechaza `http://`, `https://`, `www.` y los caracteres `[`, `]`, `<`, `>`. En la notificación, el motivo se agrega como texto plano escapado (sin interpretarlo como markdown: p. ej. `->line(e($motivo))` o el método que el `MailMessage` use para texto plano; verificar en el código real).
Tests: motivo con URL o `[x](…)` → 422 sin cambios; el correo renderizado no contiene `href="https://`.

## Tarea 6 — runbook
En `docs/runbooks/rescate-de-segundo-factor.md`: el restablecimiento ya revoca tokens y llaves de huella de terreno; si el teléfono fue ROBADO (no solo perdido), además revocar el teléfono de terreno desde la ficha y rotar la contraseña de la cuenta.

Verificación de cada tarea: `~/bin/carga-segura seg-2fa-r2 -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-restablecer-2fa tests/Feature/MetodoFuerte tests/Feature/Panel tests/Feature/DesvincularDesdeElPanelTest.php` (rojo primero con --rojo, luego verde). Final: pint --test, phpstan por carga-segura, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`. Commits por tarea `fix(mfa): …` / `docs: …`, sin atribución a IA, sin push. Entrada en CHANGELOG bajo «Sin publicar».

## Fuera de alcance
Step-up con passkey, `mfa_canales_confirmados`, `password_reset_tokens`, vendor.

PLAN_LISTO
