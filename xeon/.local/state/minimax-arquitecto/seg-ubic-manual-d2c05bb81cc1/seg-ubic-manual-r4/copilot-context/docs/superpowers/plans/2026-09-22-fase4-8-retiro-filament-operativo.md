# Fase 4.8: retiro de Filament operativo — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** una sola superficie por rol. T1 (combustible) se puede hacer hoy; el interruptor de respaldo es `consola-react` y lo trae la entrega 1 de la consola; T3 y T4 **solo** un mes después de que la entrega 4 de la consola esté en producción.

**Spec:** `docs/superpowers/specs/2026-09-22-fase4-8-retiro-filament-operativo-design.md`

---

## Global Constraints

Las de 4.3. Además: **T3 y T4 no se arrancan sin la fecha escrita en `CHANGELOG.md`** («4.6 en producción desde AAAA-MM-DD»). Cada permiso que se mueve entre roles lleva su test de rol.

### APIs verificadas

| API | Dónde |
|---|---|
| `CargaCombustiblesTable` | `app/Filament/Resources/CargaCombustibles/Tables/CargaCombustiblesTable.php:17-43` (`vehiculo.id`, `turno.id`, `cargado_por_user_id` crudos) |
| `CargaCombustible` relaciones | `app/Models/CargaCombustible.php:53,59,65` (`vehiculo()`, `turno()`, `cargadoPor()`) |
| Permisos por rol | `database/seeders/RolesSeeder.php:55-131` (`$lectura` incluye `page_despacho`, `page_mapa_operativo`, `widget_resumen_operativo`; `access_panel_admin` a operador, supervisor y jefatura) |
| `User::homePath()` | `app/Models/User.php:65` |
| Páginas con `HasPageShield` | `Despacho.php:31`, `MapaOperativo.php:58` |
| `consola-react` (Pennant) | `config/features.php`; spec de la consola §7 |

---

### Task 1: Combustible legible (hoy)

**Modelo sugerido: Haiku.**

**Files:** `app/Filament/Resources/CargaCombustibles/Tables/CargaCombustiblesTable.php`, `tests/Feature/CargaCombustiblesTablaTest.php` (nuevo; calcar el estilo de otros tests de tablas: `Livewire::test(ListCargaCombustibles::class)->assertCanSeeTableRecords(...)`).

```php
            ->columns([
                TextColumn::make('vehiculo.codigo')->label('Móvil')->sortable()->searchable(),
                TextColumn::make('turno.id')->label('Turno')
                    ->formatStateUsing(fn (CargaCombustible $record): string => '#'.$record->turno_id.' · '.($record->turno?->iniciado_en?->format('d-m-Y') ?? '')),
                TextColumn::make('litros')->label('Litros')->numeric(decimalPlaces: 1)->sortable()->summarize(Sum::make()->label('Total')),
                TextColumn::make('monto')->label('Monto')->money('CLP')->sortable()->summarize(Sum::make()->label('Total')),
                TextColumn::make('odometro')->label('Odómetro')->numeric()->sortable(),
                TextColumn::make('cargado_en')->label('Cargado el')->dateTime('d-m-Y H:i')->sortable(),
                TextColumn::make('cargadoPor.name')->label('Cargó')->placeholder('Sin registro'),
            ])
            ->filters([
                SelectFilter::make('vehiculo_id')->label('Móvil')->relationship('vehiculo', 'codigo'),
                Filter::make('periodo')->schema([
                    DatePicker::make('desde')->label('Desde'),
                    DatePicker::make('hasta')->label('Hasta'),
                ])->query(fn (Builder $query, array $data): Builder => $query
                    ->when($data['desde'] ?? null, fn (Builder $q, string $d): Builder => $q->whereDate('cargado_en', '>=', $d))
                    ->when($data['hasta'] ?? null, fn (Builder $q, string $d): Builder => $q->whereDate('cargado_en', '<=', $d))),
            ])
            ->defaultSort('cargado_en', 'desc')
```

(Verificar en `vendor/filament/tables/src/Columns/Summarizers/Sum.php` y `vendor/filament/tables/src/Filters/Filter.php` que `summarize()` y `Filter::make()->schema()` existen con esas firmas en 5.7; si `schema()` se llama `form()` en esta versión, usar ese.) Tests: «muestra el código del móvil y el nombre de quien cargó, no los ids», «filtra por móvil y por período».

**Commit:** `La tabla de combustible muestra movil, turno y quien cargo por nombre, con filtros por movil y periodo y totales: era inusable con ids crudos`.

---

### Task 2: El interruptor ya existe: `consola-react` (entrega 1 de la consola)

No hay tarea acá. El respaldo lo da `consola-react` (`docs/superpowers/specs/2026-09-22-consola-tiempo-real-design.md` §7 y `InterruptorDeLaConsolaTest`): encendido oculta y cierra con 403 las páginas operativas de Filament; apagado las devuelve. Esta fase **no** agrega otro interruptor.

---

### Task 3: Menú por rol (un mes después de 4.6 en producción)

**Modelo sugerido: Haiku.** `RolesSeeder`: operador **sin** `access_panel_admin`; supervisor sin `$escrituraCatalogo`, sin combustible/inventario; jefatura con todo lo de lectura + catálogos; migración de datos idempotente que aplica lo mismo a la base (SQL de revisión). `homePath()`: operador → `/consola`; supervisor → `/consola`; jefatura/administrador → `/admin`. Menú de Filament: grupo «Consola» con un enlace a `/consola?modo=pared` para jefatura/administrador (`NavigationItem`). Test **de rol**: matriz `[rol][ruta] => código` recorrida con `dataset`, incluida la consola.

**Commit:** `Una superficie por rol: el operador entra solo a la consola, el supervisor administra lo suyo en Filament y la jefatura abre la consola en modo pared`.

---

### Task 4: Borrado definitivo (un mes después de apagar el interruptor)

**Modelo sugerido: Haiku.** Es la «entrega 5» del spec de la consola. Borrar `app/Filament/Pages/Despacho.php`, `MapaOperativo.php`, `resources/views/filament/pages/despacho.blade.php`, `mapa-operativo.blade.php`, `app/Filament/Widgets/ResumenOperativo.php`, `resources/js/mapa.js`, `mapa-recarga.js` (y sus entradas de Vite + `EntradasDeViteTest`), las acciones operativas de `IncidentesTable` y sus tests, los permisos `page_despacho`, `page_mapa_operativo`, `widget_resumen_operativo` (seeder + migración de datos), el interruptor `consola-react` y su test, y sus E2E. El mensaje de commit **lista cada archivo** y por qué (regla del CLAUDE.md sobre borrados). `PoliciesCubrenTodoTest`, `CandadosDelEcosistemaTest` y `EntradasDeViteTest` se ajustan en el mismo commit.

**Commit:** `Retiro definitivo de las paginas operativas de Filament: <lista>. La consola lleva un mes en produccion como unica superficie del operador`.

---

## Dudas que este plan resolvió por su cuenta

1. No hay interruptor propio de esta fase: el respaldo es `consola-react` de la entrega 1; acá solo se borra.
2. El supervisor conserva Filament para lo que administra (turnos, vehículos, reportes, usuarios patrulleros); no se le quita el panel.
3. Tras el borrado, 404 para todos, incluido administrador, cobrado por rol.
