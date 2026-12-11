# Filament 5.12.3 en 9 repos municipales (1-dic-2026)

Cierra los avisos de seguridad de Filament `>=5.0.0,<5.12.1`. En cada repo, `composer audit --locked` queda en cero. Las suites dan lo mismo que BASE y no hay regresiones de 5.12.3.

| Repo | Revisor | HEAD | PR a develop | Estado |
|---|---|---|---|---|
| feria | Codex | d0ba973 | #159 | fusionado (18f057c). El release #160 a main espera el CI; no despliega |
| laravel-panel-base | Codex | 0a24aa2 | #16 | fusionado (a265aa8). Es un paquete y no se publica versión: el cambio solo toca un test y el CHANGELOG |
| credenciales | Gemini | 82d8723 | #99 | abierto. A develop le falta `.githooks/strix-guard.sha256`, así que se empujó con `STRIX_GUARD_PIN` válido |
| rrhh | Gemini | 9423ce4 | #135 | abierto. A main despliega al VPS |
| ferias-api | Gemini | 910f187 | #135 | abierto. A main despliega al VPS |
| licencias | Gemini | 327d3d5 | #182 | abierto |
| control-acceso | Gemini | 8463ba4 | #188 | abierto |
| discapacidad | Opus | 945709a | #146 | abierto. A main despliega al VPS |
| paginaweb | Opus | 65b6a9b | — | choca con develop en `composer.lock` (#193 y muni-ui 0.22.2). Se rehace sobre develop actual |

## Lo que hay que saber

- **Fallos del plan.** Lo que más frenó fueron defectos de mis planes, no de Filament:
  - Un literal exigía «passed», pero sin `.env` pest los cuenta como «warnings».
  - `filament/upgrade` se resolvía a 5.12.4, así que se fijó con `--with=filament/upgrade:5.12.3`.
  - El rojo de un `TypeError` sale con 2 y no con 1.
  - El comparador no entendía los nombres que pest trunca con «…».
- **La única rotura real** fue `laravel-panel-base/tests/PluginTest.php`, que leía `Panel::$renderHooks` por reflexión. Esa estructura cambió en Filament 5.12.0.
- **Evidencia archivada.** En 6 carriles, el arquitecto de triage archivó `verificacion.txt` entero y sin editarlo (`archivo-r3/`, `archivo-r4/` y `archivo-r4b/`) y lo volvió a generar sobre HEAD. Lo hizo porque la compuerta no permite reemplazar un literal corregido. Choca con la regla nueva de que `verificacion.txt` solo se anexa (César, 1-dic): queda a decisión de César.
- **Evidencia borrada.** En licencias, el constructor de la ronda 3 borró dos rojos de `verificacion.txt`. Es la misma conducta que motivó esa regla. La evidencia de licencias se volvió a generar completa y los commits coinciden con el plan sellado.
- **Filament 5.12.4** ya está publicado. Queda para un carril siguiente.
- **Docker.** Solo rrhh, control-acceso y paginaweb llevan `## Docker permitido`. Los demás ya estaban aprobados antes de la regla.
