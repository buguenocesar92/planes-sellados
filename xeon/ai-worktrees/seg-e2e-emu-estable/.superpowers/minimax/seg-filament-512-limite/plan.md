# seg-filament-512-limite — el limitador de snapshots malformados no castiga lo válido ni se elude, y dos tests prueban lo que dicen

Worktree `/home/cesar/ai-worktrees/seg-filament-512`, rama `feature/filament-5-12`, base = HEAD actual. Sin push. Zona sensible. Hallazgos de la segunda casa (Codex) en `~/ai-worktrees/_logs/codex2-filament-512-r2.md`.

## Diagnóstico

1. **[MEDIA] Una IP compartida queda bloqueada.** `app/Http/Middleware/SnapshotDeLivewireBienFormado.php:34-36` consulta `tooManyAttempts()` **antes** de saber si la petición actual está malformada. Basta que alguien detrás de la misma NAT municipal mande diez envíos malformados para que todas las actualizaciones **válidas** de esa IP reciban 429 durante la ventana.
2. **[MEDIA] El límite se elude.**
   - La llave usa la IP literal (`:31`), así que cada dirección IPv6 tiene su propio cupo. La app ya tiene `App\Support\Seguridad\RedDeOrigen::de()` (`app/Support/Seguridad/RedDeOrigen.php:23`), que agrupa IPv6 por /64.
   - `tooManyAttempts()` y `hit()` van separados. Peticiones concurrentes pueden leer el contador bajo y pasar todas del tope.
3. **[MEDIA, test falso]** `tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php:74` dice probar el «checksum inválido», pero usa `name = x.y` y no trae `memo.release`. Livewire corta en `ReleaseToken::verify()` antes de comparar el checksum.
4. **[BAJA, test incompleto]** `app/Filament/Pages/Auth/Ingresar.php:192` reemplaza la clave que no es texto por el centinela `'no-es-texto'`, **solo para validar**. `tests/Feature/IngresoConElMismoTrabajoTest.php:95` cuenta una operación bcrypt, pero no prueba que el proveedor reciba el array y no el centinela. Si una actualización futura entregara el centinela al proveedor, un array autenticaría a una cuenta cuya contraseña fuera literalmente `no-es-texto`.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: se reordena un middleware de menos de 10 ramas y se agregan tests.

## Tarea 1 — Limitador que solo cuenta lo malformado, por red y atómico

1. **Tests primero (rojo)**, en `SnapshotDeLivewireMalformadoTest.php`:
   - **(l1)** Desde una IP, agotar el tope con envíos malformados; el siguiente malformado da 429. Después, una actualización Livewire **válida** desde la misma IP (con el helper `enviarActualizacionLivewireDesde()` de `GateMfaLivewireTest.php` o uno equivalente) **pasa** y no recibe 429.
   - **(l2)** Dos direcciones IPv6 del mismo /64 (por ejemplo `2001:db8:1:2::1` y `2001:db8:1:2::ffff`, fijadas con `withServerVariables(['REMOTE_ADDR' => …])`) comparten un solo cupo: si cada una manda la mitad del tope más uno, la petición que lo cruza da 429. Una IPv6 de otro /64 tiene su propio cupo.
   - **(l3)** Con el tope en N, exactamente N malformados dan 404 y el N+1 da 429, contando con `RateLimiter::attempts(<llave por RedDeOrigen>)`.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512-limite 1 --rojo '~/bin/carga-segura seg-f512lim-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php'`. Deben fallar l1 y l2.

2. **Implementación** en `SnapshotDeLivewireBienFormado::handle()`:
   - Si los componentes están **bien formados**, `return $next($request)`, sin consultar ni tocar el limitador.
   - Si están **malformados**: `$intentos = RateLimiter::hit($llave, $ventana)`. `hit` incrementa de forma atómica y devuelve el conteo. Con `$intentos > $maximo` → `abort(429)`; si no, `abort(404)`.
   - La llave es `'livewire-snapshot-malformado:'.RedDeOrigen::de($request->ip())`.
   - Actualizar el docblock con estas tres decisiones: solo cuenta lo malformado, por red y atómico.

Verificación (verde): el mismo Pest más `tests/Feature/GateMfaLivewireTest.php tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php tests/Feature/GateMfaBroadcastingTest.php`, en **un solo** comando.

Commit: `fix(seguridad): el límite de snapshots malformados cuenta solo lo malformado, por red /64 y de forma atómica`.

## Tarea 2 — Dos tests que prueban lo que dicen

1. **Checksum inválido real** (reemplaza el caso de `:74`): obtener un snapshot **real** con `Livewire::test(<un componente del panel accesible sin sesión, p. ej. la página de login de Filament>)->snapshot`, o con el helper existente. Cambiar **solo** `checksum` por un valor distinto con la misma forma y mandarlo a la URI de actualización.
   - Afirmar el estado exacto que devuelve Livewire hoy: medirlo y fijarlo.
   - Afirmar que el fallo **se registró** en el limitador de checksums de Livewire. Lee la llave en `vendor/livewire/livewire/src/Mechanisms/HandleComponents/Checksum.php:69-80` (`rateLimitKey()`) y comprueba que sus intentos subieron en 1 con `RateLimiter::attempts(...)`. Si `rateLimitKey()` no es reproducible desde el test, afirma el efecto observable: tras el tope de Livewire, el siguiente da su código de exceso.
   - Afirmar también que **nuestro** limitador **no** subió: el snapshot está bien formado.
2. **El centinela no autentica:** test nuevo en `tests/Feature/IngresoConElMismoTrabajoTest.php`, o en un archivo hermano.
   - Crear una cuenta cuya contraseña sea literalmente `'no-es-texto'`.
   - Intentar el ingreso por la página de login de Filament (`Ingresar`), como hacen los tests existentes de ese archivo, con `password` = un array (`['no-es-texto']` y `['x']`).
   - Afirmar que **no** autentica (`assertGuest()`) y que responde el mismo error genérico de credenciales. De control: la misma cuenta con `'no-es-texto'` como string **sí** entra (o llega al paso MFA).

Verificación: el Pest de las dos tareas, en un comando.

Commit: `test(seguridad): el checksum inválido se compara de verdad y el centinela de clave no autentica`.

## Verificación final (todas sobre el estado final del código)

- `verificar.sh seg-filament-512-limite final '~/bin/carga-segura seg-f512lim-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php tests/Feature/GateMfaLivewireTest.php tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php tests/Feature/GateMfaBroadcastingTest.php tests/Feature/IngresoConElMismoTrabajoTest.php'`
- `verificar.sh seg-filament-512-limite final '~/bin/carga-segura seg-f512lim-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-filament-512-limite final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`. Van al **final**, después del último cambio de código.
- `verificar.sh seg-filament-512-limite final 'git diff --exit-code c06504d0 -- vendor composer.json composer.lock'`

No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Si un comando falla por algo ajeno, repítelo **idéntico**; no registres variantes.

## Fuera de alcance

Vendor, otras rutas, `RedDeOrigen`, la UI, push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgos de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
