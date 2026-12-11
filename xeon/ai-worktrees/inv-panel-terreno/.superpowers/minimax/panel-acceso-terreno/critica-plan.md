Revisé el plan contra el código. Lo que está bien:

- La excepción SPA usa `str($url)->is(...)` y por eso admite `*` (`vendor/filament/support/src/View/ViewManager.php:150`).
- El botón calcula `spaMode` desde el `href`, a través de `generate_href_html` (`.../button/index.blade.php:110`).
- `Panel::getNavigationItems()` existe (`vendor/filament/filament/src/Panel/Concerns/HasNavigation.php:148`).
- `ActivoPolicy::viewAny` está en `app/Policies/ActivoPolicy.php:54-57`.
- `EscenarioInventario::usuario()` existe y `conSegundoFactorSuperado()` está en `tests/Pest.php:69`.
- El patrón `GET /admin` con `assertOk` ya funciona con MFA (`ActivoResourceTest.php:51-69`).
- El orden del escritorio (sorts 0, 1, 2, 4 y 5) cuadra con lo que dice el plan.
- Los candados `ConvencionPermisosPanelTest` y `PermisosPorWidgetTest` no se rompen con un widget excluido de Shield que no hereda de `WidgetDePanel`.

Igual quedan objeciones:

1. **La vista usa utilidades de Tailwind que en el panel no hacen nada.** El plan fija la vista con `class="text-sm text-gray-600 dark:text-gray-400"`. Pero `public/css/panel.css:37-42` dice que el CSS compilado del panel no trae utilidades sueltas: «es letra muerta, no falla, simplemente no hace nada». Por eso las vistas existentes usan clases `pb-*` (`estado-del-sistema.blade.php:10-31`). Tal como está:
   - el texto de ayuda queda sin tamaño ni color propio;
   - el párrafo, el botón y la ayuda quedan pegados, sin separación;
   - el implementador no puede corregirlo, porque la estructura es «exacta» y `panel.css` no está en las rutas permitidas.
   
   **Corrección:** agregar `public/css/panel.css` a las rutas permitidas con un bloque fijo:
   - `.pb-lanzador { display:flex; flex-direction:column; align-items:flex-start; gap:.75rem; }`
   - `.pb-lanzador-ayuda { font-size:.875rem; color: var(--muni-muted); }` usa el token medido ≥4,5:1 en los dos temas (`panel.css:171-176`). No usar `rgb(var(--gray-500))`: en Filament 5 es una declaración inválida (`panel.css:194-197`).
   
   En la vista, envolver el contenido en `<div class="pb-lanzador">` y cambiar las clases del segundo `<p>` por `class="pb-lanzador-ayuda"`.

2. **No está demostrado que `size="lg"` dé 44 px.** El plan lo afirma sin respaldo: `fi-size-lg` de Filament no garantiza 44 px de alto, y la captura que promete el plan es manual. **Corrección:** en el mismo bloque de `panel.css`, agregar `.pb-lanzador .fi-btn { min-height: 44px; }`. Así deja de depender del tamaño interno de Filament.

3. **El test contra `style="color:#` pasa aunque el código esté mal.** Nada en la vista emitiría eso. Tampoco detecta las utilidades muertas de la objeción 1. **Corrección:** reemplazarlo por una aserción sobre el archivo:
   ```php
   $v = file_get_contents(resource_path('views/filament/widgets/acceso-a-terreno.blade.php'));
   expect($v)->not->toContain('style=')->not->toMatch('/#[0-9a-fA-F]{3,8}\b/')->not->toMatch('/\btext-gray-\d/')->toContain('pb-lanzador');
   ```
   Si se acepta la objeción 1, agregar también que `public/css/panel.css` contenga `.pb-lanzador` y `min-height: 44px`.

4. **Faltan los imports.** El plan no lista los `use` del provider ni del widget, y el implementador no tiene criterio propio. **Corrección:** declararlos explícitamente.
   - En `AdminPanelProvider`: `use App\Filament\Widgets\AccesoATerreno; use App\Models\Activo; use Filament\Navigation\NavigationItem; use Illuminate\Support\Facades\Gate;`
   - En el widget: `declare(strict_types=1);`, `use App\Models\Activo; use Filament\Widgets\Widget; use Illuminate\Support\Facades\Gate;`, más un docblock corto con el porqué (lanzador sin datos, gateado por la policy, excluido de Shield), como en `ResumenDelInventario.php:17-26`.

5. **La verificación corre `pint --test`, pero ningún paso formatea antes.** Un archivo nuevo mal formateado deja la verificación en rojo sin un paso previo que lo arregle. **Corrección:** antes del comando de verificación, agregar `tools/dev/test-aislado.sh panel_acceso_terreno --pint`. Ya cae dentro de «Docker permitido» y formatea los PHP sucios. El `--test` queda solo en el comando de verificación.

6. **El escenario negativo no prueba la tarjeta por componente.** Solo hay `canView()` falso, sin el caso «el escritorio no monta el widget». **Corrección:** en el caso negativo agregar `->assertDontSeeLivewire(AccesoATerreno::class)` sobre la respuesta de `GET /admin`, y en el positivo `->assertSeeLivewire(AccesoATerreno::class)`, con el mismo patrón que `EscritorioTest.php:37`. Así se cubre la regla del `CLAUDE.md`: «sin permiso NO se ve (ni en el menú)» y «con permiso sí», a nivel del widget montado.

CRITICA: OBJECIONES
