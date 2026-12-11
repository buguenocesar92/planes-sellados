# Reporte del constructor: req-filament

Rama `feature/req-filament`, base `640f42c`. Ocho commits locales, sin push.

## Estado

Las seis tareas están construidas y verificadas. **Sin bloqueos**: el de la ronda 1 (Tarea 3) quedó resuelto en la
ronda 2 con el cambio que trajo el plan re-sellado, y `bloqueo.md` se borró como pide el plan.

| Tarea | Commit | Verificación |
|---|---|---|
| 1 Plugin, recurso y candado | `d2ba8ba` | `PanelAccesoTest`: 4 passed |
| 2 Tablero de triage | `f1ecdd1` | `PanelTriageTest`: 5 passed |
| 3 Vista, diff y línea de tiempo | `756772a`, `b771dcb` | Comando literal del plan: 5 passed (exit 0) |
| 4 Acciones de transición | `2b429ff` | `PanelTransicionesTest`: 8 passed |
| 5 Widget de emergencias | `1e1f74a`, `e0f633a` | `PanelEmergenciasTest`: 3 passed |
| 6 Calidad y documentación | `f512462` | Módulo completo: 63 passed · regresión de la app: 14 passed · PHPStan: No errors · Pint: passed (repetidas en la ronda 2) |
| final | — | Módulo: 63 passed · `red-team-fuzzer`: 0 ALTO, 0 MEDIO · `universal-pattern-detector`: exit 0 (solo BAJO) · contenedores detenidos |

## Ronda 2

- `b771dcb`: `PresentacionTest.php` registra el autoload del módulo con
  `beforeEach(fn () => Arranque::registrarAutoload());`, tal cual el plan re-sellado. Ningún otro archivo cambió.
- En `verificacion.txt` queda la corrida vieja de la Tarea 3 con exit 2 (ronda 1) y, después, la misma cadena de
  comando con exit 0. Las verificaciones de la Tarea 6 y `final` se repitieron en serie sobre el HEAD nuevo.

## Decisiones que el plan no traía (para revisar)

1. **`->persistFiltersInSession(false)` en la tabla del recurso.** `app/Providers/AppServiceProvider.php:160-164`
   persiste filtros, búsqueda y orden en sesión para todas las tablas. `PanelTriageTest` «filtra por departamento,
   estado y emergencia» crea tres componentes en el mismo test y cada uno espera partir sin filtros: con la
   persistencia global, el segundo heredaba `departamento = Tránsito` y no encontraba la emergencia. Sin esto el
   test no puede pasar. Efecto para el usuario: el tablero abre siempre sin filtros recordados.
2. **El widget usa `RequerimientoResource::getEloquentQuery()->porVencer(24)`** en vez de
   `Requerimiento::query()->porVencer(24)`. Con el permiso del widget pero sin `view_any_requerimiento` se veían
   las emergencias de todo el tenant. Es más restrictivo que el plan; el tenant sigue acotado por el global scope.
3. **`RequerimientoResource::vista()`** comprueba `view()->exists()` y lanza `LogicException` si falta la vista.
   PHPStan no conoce el namespace `requerimientos::` (lo registra el provider en ejecución) y rechazaba el literal
   como `view-string`; la comprobación lo resuelve sin `@phpstan-ignore`.
4. **Filtro de departamento**: sus opciones salen de `getEloquentQuery()` (mismo alcance que el listado), no de
   todo el tenant, para que un solicitante sin `view_any` no vea nombres de departamentos ajenos.

## Sin probar

- Nada se vio en un navegador real (el plan lo deja fuera de alcance): contraste, foco y modo oscuro de las dos
  vistas Blade no están medidos.
- Las vistas usan utilidades de Tailwind que el tema del panel solo compila si incluye
  `presets/modulos/requerimientos/resources/views` entre sus fuentes. No toqué `app/` ni el CSS (fuera de
  alcance); quedó anotado en el README. El significado no depende del color.
- Las páginas y el widget se registran después de que el panel registró sus componentes Livewire. Los tests
  pasan (GET y `livewire()` por clase), pero el registro por nombre en un host real lo cubre `module add` cuando
  el plugin se declare en el `AdminPanelProvider`.
