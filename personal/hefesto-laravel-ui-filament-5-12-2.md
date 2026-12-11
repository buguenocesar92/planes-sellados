# hefesto-laravel-ui: filament-5-12-2 (seguridad, 2026-11-30)

- **Qué:** `require-dev` de Filament a `^5.12.2` y `conflict` a `<5.12.2`. El `conflict` es lo que impide a un sistema
  que adopta el paquete resolver una versión con avisos (antes dejaba pasar de 5.10.3 a 5.12.0).
- **Rama / PR:** `feature/filament-5-12-2-seguridad`, commit `75aef56` más el merge de `develop`, PR #14. Sin fusionar.
- **Resultado clave:** el panel ARCOP pasa con 5.12.2 sin cambios de código; el fallo de 5.10.2 no reaparece.
- **Construyó:** Sonnet (MiniMax sin saldo). **Revisó:** Claude Opus (Copilot y Codex sin cuota), aprobado en la ronda 4;
  las rondas previas fueron por evidencia (corridas sin cierre y la corrida en rojo que faltaba), no por el código.
- **Verificado:** suite completa 1.405 en verde y 28 saltadas (bancos de navegador, sin entorno en ese worktree);
  `composer audit` sin avisos con y sin dev; PHPStan, Pint y escáneres limpios.
- **Sin verificar:** los avisos de Filament uno por uno (se tomó la lista del coordinador); los bancos de navegador
  con 5.12.2; que algún sistema consumidor quede sin poder resolver por otra restricción suya.
- **Pendiente:** CI del PR, merge, y etiqueta/versión del paquete (decisión posterior al merge).

## Cierre (2026-11-30, 13:25)

- **PR #14** en verde en el runner del Xeon y fusionado a `develop` (`517aaa2`).
- **Release:** rama `release/0.2.1` desde `develop` con la sección `0.2.1` del CHANGELOG; **PR #15** a `main` en verde y
  fusionado. `main` = `f673c5a` (el commit del merge, comprobado).
- **Etiqueta:** `v0.2.1`, anotada, sobre `f673c5a`, empujada.
- **Avisos comprobados:** `composer audit` contra la instalación vieja (Filament 5.10.1) reporta 19 avisos en los
  paquetes `filament/*`; con 5.12.2, ninguno.
- **Efecto:** un sistema con Filament anterior a 5.12.2 no puede actualizar `hefesto/laravel-ui` a 0.2.1 sin subirlo.
- **Pendiente:** PR #16 (reintegración de `release/0.2.1` a `develop`) esperando CI; después se relanzan #10, #12, #13.
