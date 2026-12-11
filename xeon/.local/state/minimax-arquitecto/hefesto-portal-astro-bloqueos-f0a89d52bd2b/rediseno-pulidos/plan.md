# Plan: dos pulidos visuales del rediseño del sitio

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-rediseno` · rama `feature/rediseno-sitio`.
Sigue al plan `rediseno-sitio` (aprobado). Spec: `docs/superpowers/specs/2026-11-29-rediseno-sitio-design.md`.
Reglas que mandan: `.ai/rules/sitio-publico.md` y la skill `blade-livewire-design`.

Reglas de trabajo para quien construye:
- Un commit local, mensaje en español con el porqué, **sin ninguna atribución a IA**, con
  `git commit --only -- <rutas>`. No hacer push, PR ni merge.
- No instalar ni actualizar dependencias: `vendor/` y `node_modules/` ya están.
- No leer `.env`. No tocar nada fuera de este worktree (ni la skill del arquitecto ni sus scripts).
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`; puede tardar en arrancar porque hace fila.
- No uses `make test` ni `tools/dev/test-aislado.sh`: los tests corren con
  `~/.local/state/portal-rediseno/pest.sh [args de pest]` (Pest en el host con base propia).

## Diagnóstico

Medido en el navegador a 1440 y 390 px (claro y oscuro) al cerrar `rediseno-sitio`:

- El signo del estado «Piloto» (`◐`) casi no se ve: hereda los 12 px de `.product-status`
  (`resources/css/sitio/studio.css:1344-1351`) y su regla propia `.product-status span` (`:1353`) solo fija el color.
  El estado igual se lee en texto, así que no es una falla de WCAG; es un signo que no cumple su función.
- El título de ARCOP (`resources/views/sitio/partials/arcop.blade.php:14`) deja «datos,» solo en una línea a 1440 px.
  `.section-title` (`resources/css/sitio/studio.css:64-69`) no reparte las líneas.
- El ancla `#productos` no queda bajo la cabecera: la cabecera es `sticky` de 88 px (`studio.css:158-175`) y
  `resources/css/sitio.css:127` ya fija `scroll-padding-top: 6rem` (96 px). No requiere cambio; el arquitecto lo mide
  en el navegador después.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos declaraciones CSS; no hay comportamiento ni variantes.

## Tarea 1: el signo del estado se ve y los títulos no dejan una palabra sola

Agregar al final de `tests/Feature/Sitio/SitioRedisenoTest.php` estos dos tests, tal cual:

```php
it('los títulos de sección reparten sus líneas para no dejar una palabra sola', function () {
    $css = File::get(resource_path('css/sitio/studio.css'));

    expect(preg_match('/\n    \.section-title \{(.*?)\n    \}/s', $css, $m))->toBe(1)
        ->and($m[1])->toContain('text-wrap: balance');
});

it('el signo del estado de un producto tiene tamaño propio, al menos 16px', function () {
    $css = File::get(resource_path('css/sitio/studio.css'));

    expect(preg_match('/\.product-status span \{([^}]*)\}/', $css, $m))->toBe(1)
        ->and(preg_match('/font-size:\s*(\d+)px/', $m[1], $t))->toBe(1)
        ->and((int) $t[1])->toBeGreaterThanOrEqual(16);
});
```

Rojo (deben fallar los dos antes del cambio de CSS):
`bash $S/verificar.sh rediseno-pulidos 1 --rojo '~/bin/carga-segura portal-pulidos-pest -- ~/.local/state/portal-rediseno/pest.sh tests/Feature/Sitio/SitioRedisenoTest.php --filter="reparten sus líneas|tamaño propio"'`

Cambio, solo en `resources/css/sitio/studio.css`:
- En la regla base `.section-title` (líneas 64-69, la de 4 espacios de sangría) agregar `text-wrap: balance;`. Es
  mejora progresiva: un navegador que no la conoce la ignora. No tocar las reglas `.section-title` de los `@media`.
- La regla `.product-status span` pasa a fijar el tamaño del signo: `font-size: 16px; line-height: 1;` además del
  color que ya tiene. No cambiar el tamaño del texto del estado (sigue en 12 px) ni el marcado Blade.

Verificación:
`bash $S/verificar.sh rediseno-pulidos 1 '~/bin/carga-segura portal-pulidos-pest -- ~/.local/state/portal-rediseno/pest.sh tests/Feature/Sitio'`
→ toda la carpeta en verde.

Verificación final (por `verificar.sh rediseno-pulidos final '<comando>'`):
- `~/bin/carga-segura portal-pulidos-pest -- ~/.local/state/portal-rediseno/pest.sh tests/Feature/Sitio` → verde.
- `~/bin/carga-segura portal-pulidos-build -- npm run build` → compila.
- `./vendor/bin/pint --test tests/Feature/Sitio/SitioRedisenoTest.php` → salida 0.

## Fuera de alcance

- Cualquier otro cambio de diseño, texto, marcado, ruta o dependencia; `hefesto-studio-docker` y otros repos.
- Push, PR, merge y despliegue. Las capturas y la medición en el navegador las hace el arquitecto.

PLAN_LISTO
