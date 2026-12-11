## Revisión req-filament, ronda 1

**Qué revisé:** `diff.patch` completo (módulo, vistas, tests y README), el plan re-sellado y las marcas de `verificacion.txt`.

**Lo que cumple:**
- **Verificaciones:** todas registradas y en verde, en el orden literal del plan.
  - Tarea 1 pasó de rojo a 4 verdes, Tarea 2 a 5, Tarea 3 a 5, Tarea 4 a 8 y Tarea 5 a 3. El comando literal de la Tarea 3 se repitió en verde después del re-sellado.
  - Tarea 6: 63 tests en verde, 14 en la regresión del panel de la app, PHPStan `[OK] No errors` y Pint `passed`.
  - Final: 63 en verde. `red-team-fuzzer` da 0 hallazgos ALTO/MEDIO y `universal-pattern-detector` da 0 ALTO/MEDIO (10 BAJO, olores de estilo). `docker stop` se ejecutó. No queda `bloqueo.md`.
- **Tests:** son los del plan copiados tal cual, incluida la línea `beforeEach(fn () => Arranque::registrarAutoload());` del re-sellado. `ArranquePanel::registrarRutas()` es idéntico al del plan.
- **Alcance:** fuera del código nuevo, el diff solo toca `loadViewsFrom` en `RequerimientosServiceProvider` (la excepción permitida), el README y el plan. No toca el núcleo, `app/`, `composer.json` ni la configuración de la suite.
- **Seguridad:**
  - Todo el contenido del registro se escapa con `{{ }}`; no hay `{!! !!}` ni `HtmlString`.
  - La descripción original va en una `Section` con `visible()` que exige el permiso, así que sin él no se renderiza.
  - Toda transición pasa por `RequerimientoTransiciones::ejecutar()`. Cada acción solo aparece si el estado actual está en su `from` y el usuario puede `view` el registro.
  - El alcance por usuario sale de `getEloquentQuery()` y el tenant lo acota el global scope.
  - El LCS tiene tope de 250 000 celdas.
  - No hay secretos en el código, ni IDOR, SSRF o inyección.
- **Desvío aceptable:** el plan pedía que el widget consultara con `Requerimiento::query()`, y usa `RequerimientoResource::getEloquentQuery()`. Es más restrictivo: sin `view_any_requerimiento`, cada uno ve solo sus emergencias. Está justificado en el commit e0f633a y documentado en el README.
- **Orden de versiones:** el diff entre «las dos últimas versiones» es correcto, porque `versiones()` ordena por `id` (`src/Models/Requerimiento.php:149`).

## CAMBIOS

1. **Criterio de la Tarea 2 no cumplido: la columna `es_emergencia` no tiene etiqueta accesible.**
   - **Dónde:** `presets/modulos/requerimientos/src/Filament/Resources/Requerimientos/RequerimientoResource.php:167-170`.
   - **Qué falla:** el plan exige «ícono con etiqueta accesible «Emergencia»/«Normal»». La implementación es un `IconColumn` cuyo único texto va en `->tooltip(...)`. En Filament el tooltip se pinta con la directiva Alpine `x-tooltip`: no genera `aria-label` ni texto, así que un lector de pantalla no recibe nada. Sin puntero, la columna se distingue solo por la forma del ícono y el color (rojo o gris). Eso infringe la regla del plan «el estado siempre lleva texto» (WCAG 1.1.1 y 1.4.1).
   - **Corrección:** cambiar el `IconColumn` por una columna con texto visible:
     ```php
     TextColumn::make('es_emergencia')->label('Emergencia')->badge()
         ->formatStateUsing(fn (bool $state): string => $state ? 'Emergencia' : 'Normal')
         ->icon(fn (bool $state): string => $state ? 'heroicon-o-bolt' : 'heroicon-o-minus')
         ->color(fn (bool $state): string => $state ? 'danger' : 'gray'),
     ```
     Después, quitar el `use Filament\Tables\Columns\IconColumn;` que queda sin uso.
   - **Test:** agregar al test `'el estado se muestra con texto, no solo con color'` de `PanelTriageTest.php` dos aserciones de solo adición, sin debilitar las existentes:
     ```php
     ->assertTableColumnFormattedStateSet('es_emergencia', 'Emergencia', record: $this->emergencia)
     ->assertTableColumnFormattedStateSet('es_emergencia', 'Normal', record: $this->rentas)
     ```
   - **Verificación:** volver a registrar en verde la de la Tarea 2 (`Tests: 5 passed`) y la de la Tarea 6, y repetir las cuatro de la tarea `final`, en serie.

VEREDICTO: CAMBIOS
