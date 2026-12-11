# Reporte ley-19628

## Commits
- 11aa679 Videotutorial y README: preparados para la Ley 21.719, que entra en vigencia el 15-oct-2027 (tarea 2)
- 1a38853 Landing: rige la Ley 19.628 y la 21.719 entra en vigencia el 15-oct-2027 (tarea 1)

## Verificación
- Tarea 2 (grep + node --check): rc 0.
- Tarea 1: grep rc 0. Test nuevo PASA; RootRedirectTest sale 2 solo por el test preexistente de la línea 10 (conexión a BD).
- Final: grep de barrido 0, red-team-fuzzer 0, universal-pattern-detector 0, PHPStan 0 (217/217, sin errores).
- Final suite completa: rc 2, 818 fallidos / 482 pasan. Sin BD (falta el archivo de entorno).

## Lo que NO queda verificado
El permiso para copiar el archivo de entorno al worktree fue DENEGADO (dos veces), así que no hay BD de test:
la suite completa y el verde de la tarea 1 con salida 0 no se lograron.
Prueba de que no es por estos cambios: en un worktree detached de fb57327 (sin cambios), la suite da
929 fallidos / 370 pasan, también con rc 2 (conexión PDO). Los números difieren porque ese worktree era más pelado
(enlace a vendor, sin caches); no es una comparación exacta, solo la prueba de que la base falla igual sin BD.
Worktree temporal eliminado.

## Dudas
- Repetir tarea 1 y suite con el archivo de entorno disponible para tener salida 0.
- No se adjuntó atribución a IA en los commits (regla de César), pese a la sugerencia del arnés.
