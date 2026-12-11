<!-- Crítica informal (subagente Opus de solo lectura) sobre el plan v2. Todas incorporadas en v5. -->

Sin APIs inexistentes: Application::register() arranca el provider tras el boot, Panel::getAuthMiddleware()
existe (HasMiddleware.php:110), Attempting se dispara antes de validateCredentials (Login.php:104-108).
Los tests existentes con mfa.verify, 'mfa', MARCA, limitadores y eximir_tokens_api están cubiertos.

1. Criterios grep de la Tarea 4 irrealizables: mfa\.verify coincide con hefesto-acceso.mfa.verify. Límite a la izquierda.
2. ReadmeTest contradictorio: prohíbe 'mfa.verify' fuera de la guía y exige 'hefesto-acceso.mfa.verify'. Regex con lookbehind.
3. Test del CHANGELOG busca `eximir_tokens_api` con backticks que la tabla (`acceso.mfa.eximir_tokens_api`) no tiene.
4. «La ruta de verificación queda exenta…» pasa con código malo: la ruta no lleva el middleware. Llamar handle() a mano.
5. Riesgo de salto de MFA: la auto-exención con routeIs acepta comodines en nombre_ruta. Comparación exacta y rechazar *.
6. Falta caso de '*' en abilities_exentas como comodín.
7. Carrera con Livewire::test anidado frágil (flushState de Livewire 4, SupportRedirects.php:52) y sin verificar que la anidada corrió. Asertar attempts==2 y salida de respaldo con Ingresar::reservar().
8. «cuatro casos» → seis; rojos/base citan 93df29d en vez de develop con 0.2.1.
9. La spec de mfa (:150) dice acceso 0.2.2; corregir a 0.3.0.

CRITICA: OBJECIONES
