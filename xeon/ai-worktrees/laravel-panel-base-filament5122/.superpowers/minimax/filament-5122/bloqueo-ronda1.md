# Bloqueo filament-5122 — Tarea 2, verificación 1 (suite pest sobre el lock de la Tarea 1)

**Comando (verificación 1 de la Tarea 2):**

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh filament-5122 2 '/home/cesar/bin/carga-segura pb5122-test1 -- /home/cesar/ai-worktrees/_planes/filament-5122/php85-test -d memory_limit=1G vendor/bin/pest --colors=never > .../suite-final.log 2>&1; echo "PEST_EXIT=$?" >> .../suite-final.log; grep -qx "PEST_EXIT=0" .../suite-final.log && bash .../comparar-completa.sh .../suite-base.log .../suite-final.log && test -z "$(bash /home/cesar/ai-worktrees/dev26/normalizar-fallos.sh pest < .../suite-final.log)"'
```

**Esperado por el plan:** la suite completa en verde sobre el lock de la Tarea 1 (Filament 5.12.3, symfony 8.1 parchado,
league/csv 9.30.1), sin fallos y sin perder tests que pasan frente a la base.

**Obtenido:** `PEST_EXIT=2`. `Tests: 1 failed, 57 passed (161 assertions)`. El único rojo:

```
FAILED  Tests\PluginTest > it inyecta solo el estilo: el autoguardado era un comentario de 81 bytes que no hacía nada  TypeError
  P\Tests\PluginTest::{closure}(): Argument #1 ($hook) must be of type Closure, string given
  at vendor/laravel/framework/src/Illuminate/Collections/Arr.php:868 (array_map)
  3   tests/PluginTest.php:32
```

Las otras dos verificaciones de la Tarea 2 están en verde: PHPStan nivel 8 sin errores, Pint en verde.
La base (lock viejo, Filament 5.10.3) daba 58 passed / 163 assertions con `PEST_EXIT=0`: el rojo es **nuevo**, no
preexistente.

## Causa raíz (verificada, no supuesta)

`tests/PluginTest.php:27-33` lee la propiedad protegida `Panel::$renderHooks` por reflexión y espera que dentro
hayan solo `Closure`. **Filament cambió esa estructura interna en 5.12.0**:

| versión | `HasRenderHooks::renderHook()` guarda |
|---|---|
| v5.10.3 … v5.11.4 | `$this->renderHooks[$name][$scopeName][] = $hook;` → `array<string, array<string, array<Closure>>>` |
| **v5.12.0 … v5.12.3** | `$this->renderHooks[$name][] = ['hook' => $hook, 'scopes' => $scopes];` → `array<string, array<array{hook: Closure, scopes: array<string>}>>` |

Comparado con `gh api repos/filamentphp/filament/contents/packages/panels/src/Panel/Concerns/HasRenderHooks.php`
en las siete etiquetas desde v5.10.3 hasta v5.12.3: el cambio entra en **v5.12.0**.

Con la estructura nueva, `collect($renderHooks)->flatten()` devuelve `[Closure, '']` (el `''` es el nombre de scope,
no un hook), y el `->map(fn (Closure $hook) => ...)` de `tests/PluginTest.php:32` revienta con el TypeError de arriba.

**El paquete en runtime no está afectado.** `PanelBase::register()` (`src/Filament/PanelBase.php:83-88`) llama
`$panel->renderHook(PanelsRenderHook::STYLES_AFTER, fn (): string => '<link ... panel-base.css>')`: la firma pública
`renderHook(string $name, Closure $hook, string|array|null $scopes = null)` no cambió entre 5.10.3 y 5.12.3, y el
`registerRenderHooks()` de 5.12.3 reenvía bien la estructura nueva a su `ViewManager`
(`$hook['hook']`, `$hook['scopes']`).

Comprobado con un test temporal (creado, ejecutado y borrado; no queda en el repo) que registra el plugin en un
`Panel` real, invoca `registerRenderHooks()` y lee el hook por la vía pública `FilamentView::renderHook(...)`:
**1 passed** — el `<link>` con `panel-base.css` llega al render hook con Filament 5.12.3.

## Fix mínimo, verificado (para la tarea que le toca al arquitecto)

Una línea en `tests/PluginTest.php:30-33`, que filtra a los `Closure` antes de invocarlos:

```php
    $html = collect($propiedad->getValue($panel))
        ->flatten()
        ->filter(fn ($hook): bool => $hook instanceof Closure)   // <- línea nueva
        ->map(fn (Closure $hook): string => (string) $hook())
        ->implode(' ');
```

Verificado con una copia temporal del archivo de test (sin tocar el repo): **6 passed (14 assertions)** con el lock
de la Tarea 1, y el filtro no rompe la estructura de 5.10.3 (allí `flatten()` ya devolvía solo `[Closure]`).

## Qué se hizo y qué no

- **No se corrigió nada en el repo**: el plan deja «corregir fallos de la suite» fuera de alcance y manda que todo
  rojo sea `bloqueo.md` («se reporta para que el arquitecto agregue una tarea con su test»).
- **No se ejecutaron la Tarea 3 ni el Final v3**: la Tarea 2 no está verde y el texto de `CHANGELOG.md` que pide la
  Tarea 3 afirma «pest y PHPStan pasan en PHP 8.5»; afirmarlo ahora sería falso. La Final v3 exige el commit de la
  Tarea 3 (`rev-list --count BASE..HEAD` = 1).
- Sí quedaron en verde y registradas: Paso 0 completo, Tarea 1 completa (4 verificaciones), Tarea 2 v2 (PHPStan) y
  v3 (Pint), Final v1 (`audit-cero.sh`: 0 avisos) y v2 (`series.py`).

## Lo que necesita decidir el arquitecto

1. Agregar al plan la tarea que arregla el test (el fix de una línea de arriba, con su test), y volver a sellar.
   Con ese fix, la Tarea 2 queda en verde (58/58) y siguen la Tarea 3 y el Final v3 sin cambios.
2. Al re-ejecutar, la Tarea 3 corre desde el `CHANGELOG.md` intacto: si el re-ejecución usa este mismo worktree,
   **no insertar dos veces** el bloque `## [Sin publicar]` (el comando de la Tarea 3 no es idempotente: la segunda
   inserción dejaría 12 líneas agregadas en vez de 6 y el `numstat` de la verificación fallaría).

## Nota de versión (no bloqueante)

Contra la prueba en seco del Diagnóstico (2026-11-30) el update resolved `laravel/framework v13.45.0` (no
v13.44.1) y `guzzlehttp/guzzle 8.6.1` (no 8.6.0): son parches publicados después. Mismo mayor, sin saltos, y el
`series.py` lo da por bueno. No aplica la regla de parada (no sube de mayor, ningún symfony pasó a 8.2, y las
versiones que fija la verificación 1 —filament v5.12.3, league/csv 9.30.1, livewire v4.4.10— se cumplen exactas).
