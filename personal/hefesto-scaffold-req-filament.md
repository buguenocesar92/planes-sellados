# hefesto-scaffold · req-filament (carril R5): panel Filament del módulo de requerimientos

Fecha: 2026-11-27 · Rama local `feature/req-filament` (base `feature/req-nucleo` 4d0730e) · Worktree
`/home/cesar/ai-worktrees/hefesto-req-filament` · Sin push, sin PR, sin CI (orden vigente de César).

## Veredicto

`revisar` con Opus: ronda 1 con CAMBIOS (la columna `es_emergencia` solo tenía el texto en un tooltip, sin
etiqueta accesible) y ronda 2 APROBADO (salida 0). El constructor fue fable (`claude-fable-5-2`) en las tres
rondas, sin quedarse sin cuota.

## Qué se construyó

- `RequerimientosPlugin` (Filament 5.11): registra el recurso y el widget.
- `RequerimientoResource`:
  - Páginas: solo listado y vista. No crea, no edita y no borra.
  - Tablero de triage con filtros por departamento, estado y emergencia, y búsqueda por código.
  - El estado y la emergencia se muestran siempre con texto.
- Vista del requerimiento:
  - Muestra siempre la descripción anonimizada. La original solo aparece con `view_descripcion_original_requerimiento`.
  - Diff del `borrador_tsp` entre las dos últimas versiones, escapado, con marcas `+`/`−`. El LCS tiene un tope de 250 000 celdas.
  - Línea de tiempo: solicitud → clarificaciones → transiciones → PR → auditoría.
- Acciones de transición (todas menos `vencer`):
  - Pasan por `RequerimientoTransiciones::ejecutar()`.
  - Piden motivo cuando la máquina lo exige.
  - Los rechazos se muestran en español, incluido el de segundo factor reciente.
- Widget `EmergenciasPorVencer` (`HasWidgetShield`):
  - Muestra las emergencias que vencen en menos de 24 h, con el plazo en texto.
  - Se acota al alcance del listado, más restrictivo que el plan.

## Verificación

- Pest del módulo: 63 tests en verde (38 del núcleo + 25 nuevos).
- Regresión del panel de la app (permisos por widget, permisos huérfanos, escritorio, frontera del generador): 14 en verde.
- PHPStan nivel 8 del módulo `[OK] No errors`; Pint `passed`.
- `red-team-fuzzer` y `universal-pattern-detector`: 0 hallazgos ALTO/MEDIO.
- Contenedores de test detenidos.

## Commits

d2ba8ba, f1ecdd1, 756772a, 2b429ff, 1e1f74a, e0f633a, f512462, b771dcb, 8d2f947 (código); 640f42c y 5f83bcb
(plan y re-sellado).

## Pendientes

- **Sin verificación en navegador real:** no se tomaron capturas en escritorio y móvil, claro y oscuro. Para levantar el panel con el módulo habría que registrar el plugin en `app/Providers/Filament/AdminPanelProvider.php`, y eso queda fuera de alcance (lo hará `module add`). Contraste, foco y modo oscuro de las dos vistas Blade quedan sin medir.
- **Tailwind:** las vistas del módulo usan utilidades que el tema del panel solo compila si agrega `presets/modulos/requerimientos/resources/views` a sus fuentes (anotado en el README).
- **Registro en un host real:** el registro por nombre de los componentes Livewire del recurso en un host real queda para `module add`. En los tests, el plugin se monta después del arranque del panel.
- **Gate `step-up-mfa`:** lo define el host.
- **Crítica de DeepSeek:** no se hizo porque no tenía saldo; el plan se selló sin ella.
- **Bloqueo de la ronda 1:** fue un defecto del test del plan, no del código. `PresentacionTest` no registraba el autoload del módulo; se corrigió re-sellando.
