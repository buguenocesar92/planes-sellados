# seg-filament-512-mfa — el 500 del gate MFA con Livewire 4.4.10 y aserciones exactas

Worktree `/home/cesar/ai-worktrees/seg-filament-512`, rama `feature/filament-5-12`, base = HEAD actual (`4cb213a4`, tras el carril `seg-filament-512`). Sin push (lo hace el arquitecto). Zona sensible (gate de MFA).

## Diagnóstico

- `tests/Feature/GateMfaLivewireTest.php:86-92` («deja pasar una actualización Livewire real de una página protegida una vez verificado el segundo factor») afirma solo `not->toBe(302)`. Con Livewire 4.4.10 la respuesta es **500**; el log del test dice:
  `ErrorException: Undefined array key "name" at vendor/livewire/livewire/src/Features/SupportReleaseTokens/ReleaseToken.php:17` (`$snapshot['memo']['name']`), lanzado dentro de la petición de actualización a `/dashboard`.
- El mismo helper `enviarActualizacionLivewireDesde()` (`GateMfaLivewireTest.php:58-76`) con `/verificar-mfa` devuelve 200 (`:94-103`, también con `not->toBe(302)` en `:102`).
- Un 500 en una ruta detrás del gate MFA no es aceptable aunque el test pase: o el payload fabricado está mal para 4.4.10 (artefacto del test), o la app tiene un camino que revienta en producción. Hay que saber cuál.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es corrección de un helper de test (o de un defecto puntual) y endurecer dos aserciones.

## Tarea 1 — Reproducir, diagnosticar y corregir el 500

1. **Rojo primero.** En `GateMfaLivewireTest.php` cambiar la aserción de `:91` a `$respuesta->assertOk();` y la de `:102` a `$respuesta->assertOk();`. Registrar el rojo:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-filament-512-mfa 1 --rojo '~/bin/carga-segura seg-f512mfa-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/GateMfaLivewireTest.php'`
   (debe fallar el de `:91` con 500; si el de `:102` también falla, anotarlo en `reporte.md`).
2. **Diagnóstico.** Leer `storage/logs/laravel.log` del worktree y el código de `vendor/livewire/livewire` (solo lectura) para establecer por qué `memo` llega sin `name` en la actualización a `/dashboard`: qué snapshot se verifica, de dónde sale y qué cambió entre 4.4.8 y 4.4.10 (`composer.lock` del base `b8bc4b09` vs HEAD). Escribir la causa, con archivo:línea del vendor, en `.superpowers/minimax/seg-filament-512-mfa/reporte.md`.
3. **Corrección según la causa:**
   - Si es un artefacto del payload fabricado del test (lo más probable: el helper reusa el snapshot de `VerificarMfa` y le cambia `memo.path/route`, y 4.4.10 exige algo más), corregir **solo** `enviarActualizacionLivewireDesde()` y/o `contextoDeRutaLivewire()` (`tests/Pest.php:536-541`) para que el payload sea el que mandaría un navegador real con 4.4.10. Preferir montar el componente con la API pública de Livewire antes que fabricar claves a mano.
   - Si la causa es de la app (un componente, middleware o ruta propios que en producción también darían 500), corregir la app con el mínimo cambio, agregar en `GateMfaLivewireTest.php` un test que lo reproduzca sin payload fabricado y explicarlo en `reporte.md`.
   - En cualquier caso **nunca** editar `vendor/`, `composer.json` ni `composer.lock`, ni bajar la versión de Livewire.
4. **Estado exacto.** Las dos aserciones quedan en `assertOk()` (200). Si tras corregir la causa el estado correcto de alguno no es 200 (por ejemplo 403/404 legítimo), usar `assertStatus(<exacto>)` y justificar en `reporte.md` por qué ese es el estado esperado; nunca `not->toBe(...)`.
5. Los tests de bloqueo (`:78-84` y `:175-185`) no cambian y siguen verdes.

Verificación (verde):
- `verificar.sh seg-filament-512-mfa 1 '~/bin/carga-segura seg-f512mfa-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512 tests/Feature/GateMfaLivewireTest.php tests/Feature/GateMfaBroadcastingTest.php tests/Feature/PollDelPanelConLaSesionVencidaTest.php'`
- `verificar.sh seg-filament-512-mfa 1 'test "$(grep -c "not->toBe(" tests/Feature/GateMfaLivewireTest.php)" = 0'`
- `verificar.sh seg-filament-512-mfa 1 'git diff --exit-code 4cb213a4 -- vendor composer.json composer.lock'`

Commit: `test(mfa): la actualización Livewire tras verificar responde 200, no un 500 tapado por «no 302»` (o `fix(...)` si la causa fue de la app), con `git commit --only -- <rutas>`.

## Verificación final

- `verificar.sh seg-filament-512-mfa final '~/bin/carga-segura seg-f512mfa-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-filament-512'` (suite completa)
- `verificar.sh seg-filament-512-mfa final '~/bin/carga-segura seg-f512mfa-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
- `verificar.sh seg-filament-512-mfa final 'red-team-fuzzer .'` y `verificar.sh seg-filament-512-mfa final 'universal-pattern-detector --with-semgrep .'`

No subir `CARGA_MAX_TRABAJOS` ni ningún cupo de `carga-segura`. Comandos solo en primer plano.

## Fuera de alcance

Versiones de dependencias, `vendor/`, otros tests que no sean de `GateMfa*`, la UI del panel, push, PR y merge.

## Crítica del plan

Plan acotado de diagnóstico y endurecimiento de test; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
