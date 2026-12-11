# seg-filament-512-snapshot — un snapshot de Livewire malformado responde 4xx, nunca 500, y cuenta para el límite

Worktree `/home/cesar/ai-worktrees/seg-filament-512`, rama `feature/filament-5-12`, base = HEAD actual. Sin push. Zona sensible: superficie pública de Livewire. Hallazgo [MEDIA] de la segunda casa (Codex), en `~/ai-worktrees/_logs/codex2-filament-512.md`.

## Diagnóstico

- Filament 5.12 registra un preflight en el evento `request` de Livewire: `vendor/filament/filament/src/Livewire/ValidatePanelOrigin.php:64-66`, que llama a `preflightRequest()` (`:99-125`).
  - Ese preflight solo comprueba que cada componente sea un array, que `snapshot` sea string, que el JSON decodifique a array y que `checksum` sea string.
  - Después llama a `Checksum::verify($snapshot)` (`vendor/livewire/livewire/src/Mechanisms/HandleComponents/Checksum.php:15`), que primero ejecuta `ReleaseToken::verify()` (`vendor/livewire/livewire/src/Features/SupportReleaseTokens/ReleaseToken.php:17`), y ahí se lee `$snapshot['memo']['name']` sin comprobar.
- **Falla 1:** si falta `memo` o `memo.name`, se lanza `ErrorException` y la respuesta es **500**. Pasa antes de la validación estructural de Livewire, que respondería 404.
- **Falla 2:** como revienta antes de comparar el checksum, el fallo **no** pasa por `Checksum::recordFailure()` (`Checksum.php:69`) y no gasta el límite de fallos de checksum. Repetirlo no tiene tope.
- **Quién puede explotarlo:** cualquier visitante que obtenga sesión, CSRF y la URI de actualización desde una página pública con Livewire, como `/admin/login`. Lo reproducía la ronda roja de `seg-filament-512-mfa` (`verificacion.txt:15`).
- **El arreglo va en la app.** No se edita `vendor/`. Un middleware en la ruta de actualización de Livewire valida la forma mínima del snapshot **antes** de que corra el evento `request` y responde 4xx exacto, con su propio limitador.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es un middleware más en la pila HTTP que Laravel ya provee, con una validación de menos de 10 ramas; no hay condicionales que reemplazar por polimorfismo.

## Tarea 1 — Guardia de forma del snapshot

Archivos: `app/Http/Middleware/SnapshotDeLivewireBienFormado.php` (nuevo) y su registro, buscando cómo agrega middleware hoy la app (`bootstrap/app.php`, y `AppServiceProvider.php:995`, donde están los persistentes de Livewire). Test nuevo: `tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php`.

1. **Tests primero (rojo).** Usar la URI real de actualización, `app(\Livewire\Mechanisms\HandleRequests\HandleRequests::class)->getUpdateUri()`, con el header `X-Livewire: true` y el token CSRF/sesión como hace `tests/Feature/GateMfaLivewireTest.php:58-76`.
   - **(s1)** Sin autenticar, `components = [['snapshot' => json_encode(['checksum' => 'x']), 'updates' => [], 'calls' => []]]` → respuesta **404 exacta**, nunca 500. Mismo resultado para cada variante del dataset:
     - sin `memo`;
     - `memo` no array;
     - `memo` sin `name`;
     - `memo.name` no string;
     - sin `memo.id`;
     - sin `data` o `data` no array;
     - `checksum` ausente o no string;
     - `snapshot` no JSON;
     - `components` no lista;
     - componente no array.
   - **(s2) Límite:** con el limitador nuevo en su valor (tope = N, configurable; por defecto 10 por minuto por IP, igual que el de checksums de Livewire), los primeros N envíos malformados dan 404 y el N+1 da **429**. Un usuario autenticado tiene el mismo tope.
   - **(s3) Sin regresión:** una actualización Livewire **válida** sigue funcionando. Volver a pasar `GateMfaLivewireTest.php` completo (200 exacto y redirección MFA) y `tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php`. Además, un snapshot bien formado con checksum **inválido** sigue respondiendo como hoy (lo decide Livewire); comprobar y fijar en el test el estado exacto que da hoy.
   - **(s4)** El middleware no actúa en rutas que no son la de actualización de Livewire: un POST a `/consultar` o a `/login` con un campo `components` basura no recibe su 404.

   Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512-snapshot 1 --rojo '~/bin/carga-segura seg-f512snap-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php'`. (s1) debe fallar con 500.

2. **Implementación.**
   - El middleware actúa solo si `app(HandleRequests::class)->isLivewireRoute()` y el método es POST.
   - Lee `components` del cuerpo y valida, para cada componente:
     - es array;
     - `snapshot` es string;
     - el JSON es array;
     - `checksum` es string;
     - `data` es array;
     - `memo` es array;
     - `memo.id` y `memo.name` son strings no vacíos.
   - Si algo falla: suma un intento en un `RateLimiter` propio con llave `livewire-snapshot-malformado:{ip}` y responde `abort(404)`. Si el limitador ya está al tope, responde 429 **sin** procesar.
   - Tope y ventana en `config/` (busca dónde están los demás limitadores de la app, p. ej. `config/despacho.php` o `config/seguridad*.php`), con sus variables en `.env.example`.
   - No lee `request()->user()` para decidir y no registra el contenido del snapshot en logs.
   - Registrarlo para que corra **antes** del evento `request` de Livewire: como middleware del grupo `web`, que la ruta de actualización de Livewire usa, o en la definición de la ruta de actualización si la app la personaliza. Comprobar en `vendor/livewire/livewire/src/Mechanisms/HandleRequests/HandleRequests.php` cómo se registra la ruta y qué middleware lleva.
   - **No** tocar `vendor/`, `composer.json` ni `composer.lock`.

Verificación (verde):
- `verificar.sh seg-filament-512-snapshot 1 '~/bin/carga-segura seg-f512snap-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php tests/Feature/GateMfaLivewireTest.php tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php tests/Feature/GateMfaBroadcastingTest.php'`
- `verificar.sh seg-filament-512-snapshot 1 'git diff --exit-code c06504d0 -- vendor composer.json composer.lock'`

Commit: `fix(seguridad): un snapshot de Livewire malformado responde 404 con límite propio, no un 500 sin tope (Filament 5.12)`.

## Tarea 2 — Registro de cambios

En `CHANGELOG.md`, «Sin publicar → Seguridad», una línea sobre el 500 sin tope con snapshot malformado que expone el preflight de Filament 5.12, y su arreglo.

Verificación: `verificar.sh seg-filament-512-snapshot 2 '~/bin/carga-segura seg-f512snap-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/DocumentacionAlDiaTest.php'`

Commit: `docs(changelog): snapshot de Livewire malformado`.

## Verificación final

- `verificar.sh seg-filament-512-snapshot final '<el Pest de la Tarea 1>'`
- `verificar.sh seg-filament-512-snapshot final '~/bin/carga-segura seg-f512snap-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-filament-512-snapshot final 'red-team-fuzzer .'` y `… final 'universal-pattern-detector --with-semgrep .'`

No correr la suite completa (la corre el CI). No subir `CARGA_MAX_TRABAJOS`. Comandos en primer plano. Si un comando de verificación falla por un motivo ajeno al cambio, no lo reemplaces por otro distinto: repite el mismo comando exacto.

## Fuera de alcance

Vendor, versiones, otros middleware, la UI, reportarlo upstream (lo hace el arquitecto), push, PR y merge.

## Crítica del plan

Ronda acotada por hallazgo de revisión; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
