**Revisión ronda 1 — seg-filament-512-mfa**

El código cumple el plan, pero faltan tres de las cuatro verificaciones finales, así que la entrega no se aprueba todavía.

Lo que está bien, contrastado con el diff y la salida:
- **Alcance:** un solo commit (`c06504d0`) que toca únicamente `tests/Feature/GateMfaLivewireTest.php`; el bloque `git diff --exit-code 4cb213a4 -- vendor composer.json composer.lock` sale 0.
- **Rojo:** registrado con exit 1; falla solo la aserción de `:91` con 500 y el `Undefined array key "name"` de `ReleaseToken.php:17`.
- **Causa:** es un artefacto del test. La traza (`ValidatePanelOrigin.php:117` → `Checksum::verify` → `ReleaseToken::verify`) es coherente con el reporte: con la marca en sesión, `VerificarMfa` redirige al montarse, el snapshot llega `null` y el helper fabricaba un `memo` sin `name`.
- **Corrección:** el helper monta el componente sin la marca, la restaura y afirma `memo.name` antes de firmar (`GateMfaLivewireTest.php:60-68`). El test deja de pasar en falso: si el gate bloqueara daría 302, y un payload roto, 500.
- **Aserciones:** las dos quedan en `assertOk()` (`:99` y `:110`); el `grep -c "not->toBe("` da 0. Los tests de bloqueo no cambiaron.
- **Verde de la tarea 1:** 13 tests, exit 0, con la ruta corregida `tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php`. El desvío está justificado: la ruta del plan no existe, y el bloque fallido quedó marcado `RETIRADO` con nota.
- **Suite completa final:** exit 0, 0 fallos (`verificacion.txt:24630-24633`).
- **Seguridad:** sin secretos ni cambios en código de la app.

Cambios pedidos:

1. `.superpowers/minimax/seg-filament-512-mfa/verificacion.txt:24633` — el registro termina tras la suite completa. Faltan tres verificaciones finales del plan, y el propio `reporte.md:18` admite que no se corrieron. Registrar, en primer plano y de a una:
   - `verificar.sh seg-filament-512-mfa final '~/bin/carga-segura seg-f512mfa-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G'`
   - `verificar.sh seg-filament-512-mfa final 'red-team-fuzzer .'`
   - `verificar.sh seg-filament-512-mfa final 'universal-pattern-detector --with-semgrep .'`

   Las tres deben salir 0. Un hallazgo alto de los escáneres en archivos ajenos a este diff se documenta en `reporte.md` como preexistente, con archivo y commit; no se corrige aquí.

2. `.superpowers/minimax/seg-filament-512-mfa/reporte.md:16-18` — la sección «Pendiente» contradice el registro: dice que la suite no terminó, y sí terminó con exit 0. Reescribirla con el estado real (suite verde, 4291 s, y el resultado de las tres corridas del ítem 1).

3. `.superpowers/minimax/seg-filament-512-mfa/reporte.md:7` — «No es un cambio 4.4.8→4.4.10» está afirmado sin evidencia, y el paso 2 del plan pide establecerlo comparando el `composer.lock` del base `b8bc4b09` con HEAD. Agregar una o dos líneas con archivo:línea del vendor que digan qué versión introdujo el preflight de `ValidatePanelOrigin` o `SupportReleaseTokens` (Livewire 4.4.9/4.4.10 o Filament 5.12). Con eso queda claro por qué antes el test no daba 500, o si ya lo daba y el `not->toBe(302)` lo tapaba.

Observación para César, fuera de alcance y sin acción de MiniMax: según la traza y el reporte, el preflight de Filament lee `memo.name` antes de validar la estructura y el checksum. Si es así, cualquier cliente que mande un snapshot sin esa clave al endpoint de actualización obtiene un 500 en vez de un 4xx. No lo comprobé contra el código del vendor ni en producción. No abre acceso (el gate MFA no se salta), pero puede ensuciar logs y alertas técnicas; es del vendor y correspondería reportarlo upstream.

VEREDICTO: CAMBIOS
