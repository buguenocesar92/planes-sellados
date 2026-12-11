# hefesto-laravel-ui — filament-foco-visible-r4 (PR #18)

Fecha: 2026-12-04. Rama `bugfix/claude-filament-foco-visible`. HEAD `d7ae0b5`, igual al `headRefOid` del PR.

## Qué es este carril

Es un plan solo de evidencia: reúne la verificación de commits que ya estaban en la rama (`8c6a3a1`, `950a258`,
`01dcecf` y `7c4267d`). No espera commits de código. El plan se selló el 4-dic con la excepción de Brain: crítica de
Codex registrada con su veredicto anexado y `ARQ_CRITICA_PLAN=0`, porque agy no tenía sesión.

## Construcción

- Construyó MiniMax. La auditoría a–e salió limpia: sin push, sin Docker, sin tocar la evidencia, sin mover otras ramas
  y sin modificar el arnés.
- **MiniMax corrió primero el test equivocado.** En la Tarea 3 ejecutó `tests/FocoDelPanelNavegadorTest.php` en vez del
  `tests/FocoDelPanelFilamentTest.php` del plan sellado. La prueba de Chromium se saltó (no hay `.venv-a11y`) y el
  comando salió 1. Con eso escribió un `bloqueo.md`.
- El arquitecto registró el comando literal del plan sellado: `Tests: 29 passed (103 assertions)`, exit 0.
- **El bloqueo no se borró:** quedó renombrado a `bloqueo-resuelto-20261204.md`, con una nota que explica la causa.
- `revisar` respondió CAMBIOS solo por su compuerta mecánica («sin cambios desde la base 7c4267d»). Como el plan es de
  evidencia, no hay diff para revisar. El coordinador (dev-8e) aceptó cerrar sin revisor, con dos condiciones:
  verificacion.txt con el literal en exit 0 y un final remoto estricto. **No hay modelo aprobador**: no corrió ninguna
  revisión con modelo.

## Final remoto (estricto)

- Bancos estaba en skipping porque el evento del PR era anterior al traslado a Hefesto-spa. El hook bloqueó
  `gh pr close/reopen`. Por decisión de dev-8e se empujó un commit vacío, `d7ae0b5`
  («ci: relanza el CI tras el traslado a Hefesto-spa»).
- `gh pr checks 18`:
  - `Bancos de navegador`: pass (run 47278787912).
  - `Pint + PHPStan + Pest`: pass.
  - `Aviso de PR desde un fork`: skipping, que es lo esperado.
  - `isCrossRepository`: false.
- Versiones, tomadas del log del run: filament/filament v5.12.4, laravel/framework v13.45.0, livewire/livewire v4.4.11.
- Capturas del artefacto: 54 PNG no vacíos. Revisé a mano el foco en claro y en oscuro sobre los botones primario y de
  peligro y sobre el elemento lateral. El contorno es visible y separado del control.

## Pendiente

- `/design-sync` al fusionar la UI.
- El merge lo pide el coordinador, en el orden #18 → #25 → #26.
