# Mejoras de la sala (fechas, pánico, ficha, llegada, cola, vecino) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Terminar las mejoras aprobadas por César el 2026-09-23 para la sala de la consola y el vecino: filtro de fechas, pánico reforzado, ficha del incidente, tiempo de llegada, cola por patrulla y llegada para el vecino.

**Architecture:** Laravel 13 + Inertia/React 19 (consola en `resources/js/consola`). Lógica de dominio en servicios PHP (`app/Services/Despacho`, `app/Support/*`) con Data classes para todo lo que viaja al navegador (tipos TS generados, nunca a mano). El cliente guarda estado en `resources/js/consola/sala/store.ts` (reductor puro) y la lógica pura en módulos `sala/*.ts` con tests Vitest.

**Tech Stack:** PHP 8.5, Laravel 13, Filament 5, Pest 4, spatie/laravel-data, Inertia 3, React 19, TypeScript 7, Vitest, MapLibre 6, MariaDB, Reverb.

**Spec:** `docs/superpowers/specs/2026-09-23-sala-permisos-cola-llegada-design.md` (§2 fechas, §3 llegada, §4 cola) y `docs/superpowers/backlog/2026-09-23-sala-y-ecosistema-ideas.md` (ficha del incidente, pánico reforzado).

## Global Constraints

- Checkout: `/home/cesar/Dev/seguridad-nivelar`, rama `fase4-completar`. **No** crear worktree ni cambiar de rama. Hay cambios AJENOS sin commitear (terreno, denuncia, custodia de fotos): **no tocarlos, no incluirlos en commits**.
- Commits: mensaje en español que explica el porqué, **sin** `Co-Authored-By` ni ninguna atribución a IA. Siempre `git add -- <archivos nuevos>` + `git commit --only -F - -- <rutas> <<'EOF'`. Nunca `git add -A`, nunca `--no-verify`, nunca push.
- **Nunca leer `.env`.** Nunca escribir credenciales.
- Tests PHP (FUERA del sandbox de red, `dangerouslyDisableSandbox: true`):
  `docker compose -f /home/cesar/Dev/seguridad-nivelar/docker-compose.yml -p seguridad-nivelar exec -T -e APP_ENV=testing -e DB_DATABASE=sistema_test -e PRIVACIDAD_SISTEMA=seguridad app php -d memory_limit=1G ./vendor/bin/pest --compact <rutas>`
  No pasar un archivo y su carpeta a la vez (Pest: «already uses the test case»).
- Tests JS: `npx vitest run resources/js/consola resources/js/publico resources/js/geo` · tipos: `npx tsc --noEmit` · tras tocar una Data class: `docker compose ... exec -T app php artisan typescript:transform` y commitear `resources/js/consola/types/generated.d.ts` en la MISMA tarea.
- Pint: `docker compose ... exec -T app vendor/bin/pint --format agent <archivos php>`. El pre-commit corre Pint + PHPStan + gitleaks: si PHPStan falla, arreglar el tipo (usar `getTimestamp()` y no `->timestamp`, etc.).
- TDD estricto: test en ROJO visto → implementación → VERDE → contraprueba (romper la línea que el test cuida, verlo caer, restaurar) → commit.
- Toda ruta nueva de la consola va dentro del grupo de `routes/consola.php` y su nombre en `config/ziggy.php` (`only`). La consola ya exige `access_panel_admin` en el grupo.
- Permisos: usar las constantes de `App\Support\Permisos` (`DESPACHAR_INCIDENTE`, `VER_CAPAS_DEL_MAPA`, …).
- **Privacidad (Ley 21.719):** a la sala NUNCA viaja nada del reportante (`reportado_por`, `reportante_telefono`, `reportante_rut_norm`, `reportante_correo`, `persona_id`). Al vecino NUNCA la posición, el código ni los ocupantes del móvil.
- UI: Tailwind con tokens del tema (`bg-superficie`, `text-texto`, `text-atenuado`, `border-borde`, `bg-acento`, `text-sobre-acento`, `rounded-consola`, `outline-foco`); hex sólo para pintura de MapLibre. WCAG 2.2 AA: nombre accesible, foco visible, 24×24 mínimo, color nunca solo, `Esc` cierra los modales.
- Migraciones: nunca se aplican en producción desde acá; se genera el SQL de revisión con `php artisan migrate --pretend --path=<migración>` y se guarda en `docs/migraciones/`.

## Review Focus

1. Un pánico sin «Enterado» no puede quedar en silencio: la sirena se repite y la franja roja no se va sola (Task 2).
2. La cola no puede despachar un incidente que ya no está pendiente (lo tomó otro, se canceló): se salta y se borra de la cola (Task 5).
3. Dos operadores encolando el mismo incidente: la unicidad por incidente lo impide con un 409 legible, no un 500 (Task 5).
4. La ficha nunca debe filtrar datos del reportante aunque existan en la fila (test de claves cerradas + búsqueda de un RUT/teléfono sembrado) (Task 3).
5. El tiempo de llegada con OSRM caído no rompe nada: cae a línea recta y lo marca «aprox.» (Task 4).

---

### Task 1: Filtro de fechas en las capas históricas del mapa

**Files:**
- Modify: `app/Support/Mapa/DatosDelMapa.php` (métodos `turnosConRecorrido`, `cobertura`, `calor`)
- Modify: `app/Http/Controllers/Consola/MapaDeSalaController.php` (`opciones`, `calor`, `cobertura`)
- Modify: `resources/js/consola/components/sala/MapaDeLaSala.tsx`
- Test: `tests/Feature/Consola/MapaDeLaSalaTest.php` (agregar casos), `resources/js/consola/components/sala/MapaDeLaSala.test.tsx` (agregar casos)

**Interfaces:**
- Produces:
  - `DatosDelMapa::calor(?int $tipo = null, int $meses = 12, ?string $franja = null, ?string $dia = null, ?Carbon $desde = null, ?Carbon $hasta = null): array`. Con `$desde`, no usa `$meses`.
  - `DatosDelMapa::cobertura(?Carbon $desde = null, ?Carbon $hasta = null): array`. Por defecto usa los últimos `despacho.rastro_dias`.
  - `DatosDelMapa::turnosConRecorrido(?Carbon $desde = null, ?Carbon $hasta = null): array`.
  - Query `desde` y `hasta` (`Y-m-d`) en `/consola/sala/mapa/{opciones,calor,cobertura}`.
- Filament (`MapaOperativo`) sigue llamando sin fechas: comportamiento intacto.

- [ ] **Step 1: Tests de servidor en rojo** — agregar a `tests/Feature/Consola/MapaDeLaSalaTest.php`:

```php
it('el calor acepta un rango de fechas por calendario', function () {
    Incidente::factory()->create(['latitud' => -34.06, 'longitud' => -70.72, 'created_at' => now()->subDays(40)]);
    Incidente::factory()->create(['latitud' => -34.061, 'longitud' => -70.721, 'created_at' => now()->subDays(2)]);

    $desde = now()->subDays(7)->toDateString();
    $hasta = now()->toDateString();

    $this->actingAs(operadorDelMapa())
        ->getJson("/consola/sala/mapa/calor?desde={$desde}&hasta={$hasta}")
        ->assertOk()
        ->assertJsonCount(1, 'puntos');
});

it('rechaza un rango de fechas al revés, futuro o de más de dos años', function () {
    $u = operadorDelMapa();
    $this->actingAs($u)->getJson('/consola/sala/mapa/calor?desde=2026-09-10&hasta=2026-09-01')->assertUnprocessable();
    $this->actingAs($u)->getJson('/consola/sala/mapa/calor?desde='.now()->addDay()->toDateString())->assertUnprocessable();
    $this->actingAs($u)->getJson('/consola/sala/mapa/calor?desde='.now()->subYears(3)->toDateString())->assertUnprocessable();
});

it('la cobertura y la lista de recorridos respetan el rango y no van más atrás que la retención', function () {
    turnoQueAnduvo();
    $u = operadorDelMapa();

    $this->actingAs($u)->getJson('/consola/sala/mapa/cobertura?desde='.now()->subDays(3)->toDateString())->assertOk()->assertJsonCount(1, 'puntos');
    $this->actingAs($u)->getJson('/consola/sala/mapa/cobertura?desde='.now()->subDays(20)->toDateString().'&hasta='.now()->subDays(10)->toDateString())->assertOk()->assertJsonCount(0, 'puntos');
    $this->actingAs($u)->getJson('/consola/sala/mapa/opciones?desde='.now()->subDays(20)->toDateString().'&hasta='.now()->subDays(10)->toDateString())->assertOk()->assertJsonCount(0, 'turnos');
    $diasDeRetencion = (int) config('despacho.rastro_dias', 30);
    $this->actingAs($u)->getJson('/consola/sala/mapa/cobertura?desde='.now()->subDays($diasDeRetencion + 5)->toDateString())->assertUnprocessable();
});
```

- [ ] **Step 2: Correrlos y verlos fallar** (el rango se ignora hoy; el 422 no existe).

- [ ] **Step 3: Implementar en `DatosDelMapa`** (sin cambiar las firmas que usa Filament; parámetros nuevos opcionales al final):

```php
public function turnosConRecorrido(?Carbon $desde = null, ?Carbon $hasta = null): array
{
    $desde ??= now()->subDays((int) config('despacho.rastro_dias', 30));

    return Turno::query()
        ->whereHas('posiciones')
        ->where('iniciado_en', '>=', $desde->copy()->startOfDay())
        ->when($hasta !== null, fn ($q) => $q->where('iniciado_en', '<=', $hasta->copy()->endOfDay()))
        // ... resto igual (with, orderByDesc, limit(100), mapWithKeys)
}

public function cobertura(?Carbon $desde = null, ?Carbon $hasta = null): array
{
    $desde ??= now()->subDays((int) config('despacho.rastro_dias', 30));
    $filas = DB::table('posiciones_vehiculo')
        ->where('registrado_en', '>=', $desde->copy()->startOfDay())
        ->when($hasta !== null, fn ($q) => $q->where('registrado_en', '<=', $hasta->copy()->endOfDay()))
        // ... resto igual
}

public function calor(?int $tipo = null, int $meses = 12, ?string $franja = null, ?string $dia = null, ?Carbon $desde = null, ?Carbon $hasta = null): array
{
    $incidentes = Incidente::query()
        ->when($tipo !== null, fn ($consulta) => $consulta->where('tipo_incidente_id', $tipo))
        ->where('created_at', '>=', $desde?->copy()->startOfDay() ?? now()->subMonths($meses))
        ->when($hasta !== null, fn ($q) => $q->where('created_at', '<=', $hasta->copy()->endOfDay()))
        // ... resto igual
}
```

(`use Illuminate\Support\Carbon;`).

- [ ] **Step 4: Implementar en el controlador.** Agregar un método privado de validación compartido:

```php
/**
 * Rango por calendario. `hasta` no puede ser futuro ni anterior a `desde`.
 * El calor admite hasta 24 meses atrás; cobertura y recorridos, sólo la
 * retención del rastro (más atrás ya fue purgado: Ley 21.719).
 *
 * @return array{0: ?Carbon, 1: ?Carbon}
 */
private function rango(Request $request, Carbon $limite): array
{
    $datos = $request->validate([
        'desde' => ['nullable', 'date_format:Y-m-d', 'before_or_equal:today', 'after_or_equal:'.$limite->toDateString()],
        'hasta' => ['nullable', 'date_format:Y-m-d', 'before_or_equal:today', 'after_or_equal:desde'],
    ]);

    return [
        isset($datos['desde']) ? Carbon::parse($datos['desde']) : null,
        isset($datos['hasta']) ? Carbon::parse($datos['hasta']) : null,
    ];
}
```

- `calor()`: `[$desde, $hasta] = $this->rango($request, now()->subMonths(24));` y pasarlos a `DatosDelMapa::calor(..., desde: $desde, hasta: $hasta)`.
- `cobertura(Request $request)`: `$this->rango($request, now()->subDays((int) config('despacho.rastro_dias', 30)))`.
- `opciones(Request $request)`: el mismo límite de retención para `turnosConRecorrido($desde, $hasta)`.

- [ ] **Step 5: Tests de servidor en verde.** Correr también `tests/Feature/MapaOperativoTest.php` y `tests/Feature/CoberturaEscalaTest.php` (Filament sin fechas no cambia).

- [ ] **Step 6: Tests de cliente en rojo** — en `MapaDeLaSala.test.tsx`:

```tsx
it('el calor se puede acotar por fechas con un calendario', async () => {
    render(<MapaDeLaSala />);
    await esperar();
    fireEvent.click(screen.getByRole('button', { name: 'Calor' }));
    await esperar();

    fireEvent.change(screen.getByLabelText('Desde'), { target: { value: '2026-09-01' } });
    await esperar();
    fireEvent.change(screen.getByLabelText('Hasta'), { target: { value: '2026-09-20' } });
    await esperar();

    expect(pedidos).toContain('/consola.sala.mapa.calor?meses=12&desde=2026-09-01&hasta=2026-09-20');
    expect((screen.getByLabelText('Desde') as HTMLInputElement).type).toBe('date');
});

it('la cobertura y la lista de turnos también se acotan por fechas', async () => {
    render(<MapaDeLaSala />);
    await esperar();
    fireEvent.click(screen.getByRole('button', { name: 'Cobertura' }));
    await esperar();
    fireEvent.change(screen.getByLabelText('Desde'), { target: { value: '2026-09-10' } });
    await esperar();
    expect(pedidos).toContain('/consola.sala.mapa.cobertura?desde=2026-09-10');

    fireEvent.click(screen.getByRole('button', { name: 'Recorrido' }));
    await esperar();
    expect(pedidos).toContain('/consola.sala.mapa.opciones?desde=2026-09-10');
});
```

- [ ] **Step 7: Implementar en `MapaDeLaSala.tsx`**:
  - Agregar el estado compartido `const [rango, setRango] = useState<{ desde: string; hasta: string }>({ desde: '', hasta: '' });`.
  - Agregar un componente local `CamposDeFecha`: dos `<label className={CLASE_DE_ETIQUETA}>Desde<input type="date" className={CLASE_DE_CAMPO} max={hoy} value=… onChange=…/></label>` (y lo mismo para Hasta). `hoy = new Date().toISOString().slice(0, 10)`. `Hasta` lleva `min={rango.desde || undefined}`.
  - Mostrarlo en los paneles de Calor, Cobertura y Recorrido.
  - Agregar `desde` y `hasta` a los parámetros (sólo si no están vacíos) de las peticiones de calor, cobertura y opciones.
  - `opciones` y `cobertura` se vuelven a pedir cuando cambia el rango: quitar el `opciones !== null` y el `manchaDeCobertura !== null` como guardas y depender de `rango`.
  - El orden de los parámetros del calor es `tipo, meses, franja, dia, desde, hasta`.
  - Texto de ayuda bajo los campos: «Sin fechas: los últimos 12 meses (calor) o los días de retención del rastro (cobertura y recorridos).»

- [ ] **Step 8: Verde + tsc + contraprueba** (quitar `desde` de los parámetros del calor → el test cae → restaurar).

- [ ] **Step 9: Commit** — archivos de esta tarea. Mensaje: «La sala acota calor, cobertura y recorridos por fechas con calendario» + el porqué (la sala en vivo no se filtra; lo histórico sí, dentro de la retención).

---

### Task 2: Pánico reforzado en la sala (franja roja fija + sirena que se repite)

**Files:**
- Modify: `resources/js/consola/sala/alertas.ts`, `resources/js/consola/components/sala/AvisosDeSla.tsx`
- Test: `resources/js/consola/sala/alertas.test.ts`, `resources/js/consola/components/sala/AvisosDeSla.test.tsx`

**Interfaces:**
- Consumes: `evaluarAlertas(anterior, incidentes, umbrales, ahora)` y `EstadoDeAlertas` (tienen `enterados: Set<number>` y `panicos: Set<number>`).
- Produces:
  - `export const INTERVALO_DE_PANICO_MS = 20_000;`
  - un nivel nuevo `'panico_recordatorio'` en `NivelDeAlerta`;
  - en el retorno de `evaluarAlertas`, `panicosSinEnterado: number[]` (ids).

- [ ] **Step 1: Test en rojo (lógica)** en `alertas.test.ts`:

```ts
it('un pánico sin «Enterado» vuelve a sonar cada 20 s y queda en la lista de pánicos activos', () => {
    let r = evaluarAlertas(null, lista(incidente({ id: 1 })), umbrales, T0);
    const conPanico = lista(incidente({ id: 1 }), incidente({ id: 9, es_panico: true, estado: 'sin_confirmar' }));
    r = evaluarAlertas(r.estado, conPanico, umbrales, T0 + 1000);
    expect(r.alertas.map((a) => a.nivel)).toEqual(['panico']);
    expect(r.panicosSinEnterado).toEqual([9]);

    r = evaluarAlertas(r.estado, conPanico, umbrales, T0 + 1000 + INTERVALO_DE_PANICO_MS);
    expect(r.alertas.map((a) => a.nivel)).toEqual(['panico_recordatorio']);

    r.estado.enterados.add(9);
    r = evaluarAlertas(r.estado, conPanico, umbrales, T0 + 1000 + 2 * INTERVALO_DE_PANICO_MS);
    expect(r.alertas).toEqual([]);
    expect(r.panicosSinEnterado).toEqual([]);
});
```

- [ ] **Step 2: Rojo.**

- [ ] **Step 3: Implementar en `alertas.ts`.** Después del bloque que avisa el pánico nuevo:

```ts
const esPanico = i.es_panico || i.tipo_codigo === 'panico_patrulla';
if (esPanico && !estado.enterados.has(i.id)) {
    panicosSinEnterado.push(i.id);
    const ultimo = estado.ultimoAviso.get(i.id) ?? ahora;
    if (!alertas.some((a) => a.id === i.id) && ahora - ultimo >= INTERVALO_DE_PANICO_MS) {
        avisar(i, 'panico_recordatorio', `PÁNICO sin atender · ${nombre(i)}${i.direccion ? ` · ${i.direccion}` : ''}`);
    }
}
```

  Declarar `const panicosSinEnterado: number[] = [];` y devolverlo en el objeto de retorno. Agregar `'panico_recordatorio'` al tipo `NivelDeAlerta`.

- [ ] **Step 4: Test en rojo (componente)** en `AvisosDeSla.test.tsx`:

```tsx
it('un pánico abierto pone una franja roja fija arriba que no se va hasta «Enterado», y la sirena se repite', () => {
    cargar([incidente({ id: 1 })]);
    tic(T0);
    render(<AvisosDeSla conSonido />);
    act(() => despachar({ tipo: 'incidente/actualizado', incidente: incidente({ id: 9, es_panico: true, estado: 'sin_confirmar', estado_label: 'Sin confirmar', tipo: 'Pánico de patrulla' }) }));
    tic(T0 + 1000);

    const franja = screen.getByRole('alert', { name: 'Pánico activo' });
    expect(franja.textContent).toContain('2026-000009');

    tic(T0 + 1000 + 20_000);
    expect(sonados.filter((s) => s === 'panico')).toHaveLength(2);

    fireEvent.click(within(franja).getByRole('button', { name: 'Enterado: 2026-000009' }));
    tic(T0 + 1000 + 40_000);
    expect(screen.queryByRole('alert', { name: 'Pánico activo' })).toBeNull();
    expect(sonados.filter((s) => s === 'panico')).toHaveLength(2);
});
```

- [ ] **Step 5: Implementar en `AvisosDeSla.tsx`**:
  - En `ORDEN_DE_SONIDO` y `URGENTES` agregar `'panico_recordatorio'`. `sonar('panico')` también para `panico_recordatorio`: mapearlo con `sonar(masUrgente === 'panico_recordatorio' ? 'panico' : masUrgente)`.
  - En `PRESENTACION` agregar `panico_recordatorio: { etiqueta: 'PÁNICO', forma: '⚠', clase: <la del pánico> }`.
  - Guardar en estado `const [panicos, setPanicos] = useState<number[]>([])` desde `r.panicosSinEnterado`.
  - Renderizar, ANTES de la sección de tarjetas, si `panicos.length > 0`:

```tsx
<div role="alert" aria-label="Pánico activo" className="fixed inset-x-0 top-0 z-50 flex flex-wrap items-center gap-3 bg-red-700 px-4 py-3 text-white shadow-lg motion-safe:animate-pulse">
    <span className="text-lg font-bold"><span aria-hidden="true">⚠ </span>PÁNICO</span>
    {panicos.map((id) => {
        const i = incidentes[id];
        if (!i) return null;
        return (
            <span key={id} className="flex items-center gap-2">
                <span>{`${i.folio}${i.direccion ? ` · ${i.direccion}` : ''}`}</span>
                <button type="button" onClick={() => { despachar({ tipo: 'seleccionar', id }); enfocarTarjeta(id); }} className="min-h-[32px] rounded-consola-sm border border-white px-2 text-xs font-bold focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-white">{`Ver ${i.folio}`}</button>
                <button type="button" aria-label={`Enterado: ${i.folio}`} onClick={() => cerrar({ clave: `panico:${id}`, id, nivel: 'panico', texto: i.folio, ts: ahora })} className="min-h-[32px] rounded-consola-sm bg-white px-2 text-xs font-bold text-red-800 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-white">Enterado</button>
            </span>
        );
    })}
</div>
```

  - `cerrar` ya agrega el id a `enterados`. Además hace `setPanicos((p) => p.filter((x) => x !== alerta.id))`.
  - Contraste: blanco sobre `red-700` da 6,5:1.

- [ ] **Step 6: Verde + contraprueba** (quitar el `!estado.enterados.has(i.id)` del recordatorio → el test cae → restaurar) + `npx tsc --noEmit`.

- [ ] **Step 7: Commit** — «La sala no deja un pánico en silencio: franja roja fija y sirena cada 20 s hasta «Enterado»».

---

### Task 3: Ficha del incidente en un modal (sala)

**Files:**
- Create: `app/Data/Consola/Sala/FichaDeIncidenteData.php`, `app/Data/Consola/Sala/NotaDeFichaData.php`, `app/Data/Consola/Sala/FotoDeFichaData.php`, `app/Data/Consola/Sala/HitoDeFichaData.php`
- Create: `app/Support/Consola/ArmadorDeFicha.php`
- Modify: `app/Http/Controllers/Consola/SalaController.php` (método `ficha`), `app/Models/Incidente.php` (relación `procedimientos()`), `routes/consola.php`, `config/ziggy.php`
- Create: `resources/js/consola/components/sala/FichaDeIncidente.tsx` (+ `.test.tsx`)
- Modify: `resources/js/consola/sala/store.ts` (estado `ficha: number | null`, evento `{ tipo: 'ficha'; id: number | null }`), `resources/js/consola/sala/tipos.ts` (alias), `resources/js/consola/pages/Sala.tsx` (montar el modal), `resources/js/consola/components/sala/MapaVivo.tsx` (el clic en un marcador abre la ficha además de seleccionar), `resources/js/consola/components/sala/TarjetaDeIncidente.tsx` (botón «Ficha»)
- Test: `tests/Feature/Consola/FichaDeIncidenteTest.php`

**Interfaces:**
- Produces:
  - `GET /consola/sala/incidentes/{incidente}/ficha`, con nombre `consola.sala.ficha` → JSON `FichaDeIncidenteData`.
  - Store: `despachar({ tipo: 'ficha', id })` y `useSala((e) => e.ficha)`.
  - `FichaDeIncidenteData` tiene claves cerradas, en este orden: `id, folio, tipo, tipo_codigo, prioridad, estado, estado_label, origen, direccion, latitud, longitud, relato, creado_en, patrulla, notas_del_vecino, nota_de_cierre, fotos, historial`.
  - `NotaDeFichaData`: `texto, creado_en`.
  - `FotoDeFichaData`: `url, descripcion, tomada_en, difuminada`.
  - `HitoDeFichaData`: `ts, hora, titulo`.

- [ ] **Step 1: Tests de servidor en rojo** — `tests/Feature/Consola/FichaDeIncidenteTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\Incidente;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    $this->withSession(['auth.two_factor_verified' => true]);
});

function operadorDeFicha(): User
{
    $u = User::factory()->create();
    $u->assignRole(Roles::OPERADOR);

    return $u;
}

it('entrega la ficha con claves cerradas y nada del reportante', function () {
    $incidente = Incidente::factory()->create([
        'descripcion' => 'Relato completo del hecho, más largo que el resumen de la tarjeta.',
        'reportado_por' => 'Juana Denunciante',
        'reportante_telefono' => '+56911112222',
    ]);
    $incidente->agregarNotaDelVecino('Era un auto gris.');

    $respuesta = $this->actingAs(operadorDeFicha())->getJson("/consola/sala/incidentes/{$incidente->id}/ficha")->assertOk();

    expect(array_keys($respuesta->json()))->toBe(['id', 'folio', 'tipo', 'tipo_codigo', 'prioridad', 'estado', 'estado_label', 'origen', 'direccion', 'latitud', 'longitud', 'relato', 'creado_en', 'patrulla', 'notas_del_vecino', 'nota_de_cierre', 'fotos', 'historial'])
        ->and($respuesta->getContent())->not->toContain('Juana')->not->toContain('11112222')
        ->and($respuesta->json('relato'))->toContain('más largo que el resumen')
        ->and($respuesta->json('notas_del_vecino.0.texto'))->toBe('Era un auto gris.');
});

it('deja registrado quién abrió la ficha', function () {
    $incidente = Incidente::factory()->create();
    $operador = operadorDeFicha();

    $this->actingAs($operador)->getJson("/consola/sala/incidentes/{$incidente->id}/ficha")->assertOk();

    $registro = Activity::query()->where('description', 'abrió la ficha del incidente en la sala')->sole();
    expect($registro->causer_id)->toBe($operador->id)->and($registro->subject_id)->toBe($incidente->id);
});

it('niega la ficha a quien no puede ver incidentes', function () {
    $incidente = Incidente::factory()->create();
    $sinPermiso = User::factory()->create();
    $sinPermiso->givePermissionTo('access_panel_admin');

    $this->actingAs($sinPermiso)->getJson("/consola/sala/incidentes/{$incidente->id}/ficha")->assertForbidden();
});

it('la ruta de la ficha está en la lista blanca de Ziggy', function () {
    expect(config('ziggy.only'))->toContain('consola.sala.ficha');
});
```

  Agregar además un caso con foto de cierre: `$incidente->update(['foto_cierre_path' => 'incidentes/2026/09/x.jpg']);` → `fotos.0.url` empieza con `route('fotos.ver', ['ruta' => 'incidentes/2026/09/x.jpg'])` y `difuminada` es `false`. También un caso con un `Procedimiento` del incidente que tiene un `ProcedimientoFoto` con `ruta_difuminada`: `difuminada` es `true` y la URL es `fotos.ver` de la ruta ORIGINAL, porque el controlador de fotos ya sirve la copia. Crear el `Procedimiento` y la `ProcedimientoFoto` con sus factories (`ProcedimientoFactory`, `ProcedimientoFotoFactory`).

- [ ] **Step 2: Rojo** (404: la ruta no existe).

- [ ] **Step 3: Relación en `Incidente`** (`app/Models/Incidente.php`):

```php
/** Los procedimientos que la patrulla registró en este incidente (con sus fotos). */
public function procedimientos(): HasMany
{
    return $this->hasMany(Procedimiento::class);
}
```

- [ ] **Step 4: Data classes** (patrón de `OpcionDePatrullaData`: `final class … extends Data` con constructor promovido; listas documentadas con `@param list<…Data>`).

- [ ] **Step 5: `ArmadorDeFicha::armar(Incidente $incidente): FichaDeIncidenteData`.**
  - Datos básicos: igual que `IncidenteDeSalaData::fromIncidente`, pero con `relato` = `descripcion` completa.
  - `notas_del_vecino`: `$incidente->notasDelVecino()->get()` → `texto`, `creado_en` ISO.
  - `nota_de_cierre`: `$incidente->ultimaNota()`, SIN el nombre del autor (sólo `texto` y `creado_en`), o `null`.
  - `fotos`:
    - la foto de cierre (`foto_cierre_path`, con `difuminada` `false`);
    - más cada `ProcedimientoFoto` de `$incidente->procedimientos()->with('fotos')`, con `url` = `route('fotos.ver', ['ruta' => $foto->ruta])`, `descripcion`, `tomada_en` = `capturado_en?->toIso8601String()` y `difuminada` = `$foto->ruta_difuminada !== null`.
  - `historial`:
    - las filas de `activity('despacho')` del incidente (`Activity::where('log_name', 'despacho')->where('subject_type', $incidente->getMorphClass())->where('subject_id', $incidente->id)->orderBy('created_at')`), convertidas con `ts` = `created_at->getTimestamp()`, `hora` = `created_at->format('d/m H:i')` y `titulo` = `description`;
    - más el hito «Entró el aviso» con `created_at`, primero.
  - Sin datos del reportante en ninguna parte.

- [ ] **Step 6: Controlador y ruta.**

```php
public function ficha(Incidente $incidente, ArmadorDeFicha $armador): JsonResponse
{
    Gate::authorize('view', $incidente);

    activity('sala')->causedBy(auth()->user())->performedOn($incidente)->log('abrió la ficha del incidente en la sala');

    return response()->json($armador->armar($incidente));
}
```

  - Ruta: `Route::get('/sala/incidentes/{incidente}/ficha', [SalaController::class, 'ficha'])->name('sala.ficha');`.
  - Agregar `'consola.sala.ficha'` a `config/ziggy.php`.
  - `IncidentePolicy::view` exige `view_incidente`, que el operador ya tiene.

- [ ] **Step 7: Verde servidor + `php artisan typescript:transform`.** En `tipos.ts`: `export type FichaDeIncidente = App.Data.Consola.Sala.FichaDeIncidenteData;`.

- [ ] **Step 8: Store (test en rojo en `store.test.ts`):**

```ts
it('abre y cierra la ficha de un incidente', () => {
    restablecerParaPruebas();
    despachar({ tipo: 'ficha', id: 7 });
    expect(leerEstado().ficha).toBe(7);
    despachar({ tipo: 'ficha', id: null });
    expect(leerEstado().ficha).toBeNull();
});
```

  Implementar: `ficha: number | null` en `EstadoDeSala` (inicial `null`), evento `| { tipo: 'ficha'; id: number | null }` y `case 'ficha': return { ...estado, ficha: evento.id };`.

- [ ] **Step 9: Componente `FichaDeIncidente` (test en rojo)** — `FichaDeIncidente.test.tsx`: mockear `@/consola/lib/ruta` (`useRuta: () => (n, p) => \`/${n}/${p?.incidente ?? ''}\``) y `@/consola/sala/api` (`pedir` devuelve una ficha con 1 nota, 1 foto `{ url: '/fotos/incidentes/x.jpg', descripcion: 'Frente de la casa', tomada_en: null, difuminada: true }` y 2 hitos). Casos:
  1. con `despachar({ tipo: 'ficha', id: 1 })` se abre un diálogo con nombre «Incidente 2026-000001» y muestra el relato, la nota del vecino («Lo que agregó el vecino»), la foto con `alt="Frente de la casa"` y el aviso «Caras difuminadas», y el historial como lista ordenada;
  2. `Esc` o «Cerrar» → `leerEstado().ficha` es `null`;
  3. si `pedir` falla, muestra `role="alert"` «No se pudo cargar la ficha.».

  Implementar con el `Modal` existente (`@/consola/components/ui/Modal`: props `abierto`, `titulo`, `alCerrar`, `children`; revisar su archivo para los nombres exactos).
  - Pide `ruta('consola.sala.ficha', { incidente: id })` al abrir.
  - Las fotos van en una grilla de miniaturas `<img loading="lazy" width={160} height={120} className="aspect-[4/3] object-cover">` con enlace `target="_blank" rel="noopener"` a la misma URL para verla en grande.
  - Sin fotos: «Sin fotos todavía. Los vecinos aún no pueden adjuntar fotos en la denuncia.»
  - El texto del vecino se pinta como texto (React ya escapa; nunca `dangerouslySetInnerHTML`).

- [ ] **Step 10: Abrirla desde el mapa y la tarjeta.**
  - En `MapaVivo.tsx`, dentro de `elegir(id)` agregar `despachar({ tipo: 'ficha', id });`. Actualizar el test existente «elegir un incidente en el mapa lleva el foco a su tarjeta»: además `expect(leerEstado().ficha).toBe(<id>)`.
  - En `TarjetaDeIncidente.tsx` agregar `<Boton type="button" className={botonChico} onClick={() => despachar({ tipo: 'ficha', id: incidente.id })}>Ficha</Boton>`, con test en `TarjetaDeIncidente.test.tsx`.
  - Montar `<FichaDeIncidente />` en `Sala.tsx`, junto a `AvisosDeSla`.

- [ ] **Step 11: Verde todo + tsc + contraprueba** (agregar `'reportado_por'` al armador → el test de claves cae → restaurar).

- [ ] **Step 12: Commit** — «La sala abre la ficha del incidente en un modal desde el mapa o la tarjeta» + privacidad, bitácora y por qué no hay fotos del vecino todavía.

---

### Task 4: Tiempo estimado de llegada en la sala

**Files:**
- Create: `app/Services/Despacho/EstimadorDeLlegada.php`, `app/Data/Consola/Sala/LlegadaData.php`
- Modify: `app/Http/Controllers/Consola/SalaController.php` (método `llegadas`), `routes/consola.php`, `config/ziggy.php`
- Create: `resources/js/consola/sala/useLlegadas.ts`
- Modify: `resources/js/consola/components/sala/TarjetaDeIncidente.tsx` (muestra «Llega en ~N min»), `resources/js/consola/components/sala/Tablero.tsx` (pasa la llegada), `resources/js/consola/pages/Sala.tsx` (monta el hook)
- Test: `tests/Feature/Consola/LlegadasDeLaSalaTest.php`, `tests/Unit/EstimadorDeLlegadaTest.php` (o Feature si necesita BD), `resources/js/consola/sala/useLlegadas.test.tsx`, `TarjetaDeIncidente.test.tsx`

**Interfaces:**
- Consumes: `App\Services\Despacho\Contracts\CalculadorProximidad::masCercanas(float $lat, float $lng, Collection $turnos): Collection<int, TurnoCercano>`. `TurnoCercano` tiene `duracionS`, `distanciaM` y `estimada` (bool: línea recta porque OSRM no respondió).
- Produces:
  - `EstimadorDeLlegada::paraIncidente(Incidente $incidente): ?TurnoCercano`. Da `null` si el incidente no tiene turno, no tiene coordenadas, el móvil no tiene posición o el estado no es `asignado` ni `aceptado`. Se cachea 30 s por incidente+turno: `Cache::remember("llegada:{$incidente->id}:{$turno->id}", 30, …)`.
  - `LlegadaData`: `incidente_id: int, minutos: int, aproximada: bool`.
  - `GET /consola/sala/llegadas`, con nombre `consola.sala.llegadas` → `{ llegadas: LlegadaData[] }`. Cubre los incidentes abiertos en `asignado` o `aceptado`.
  - Cliente: `useLlegadas(): Record<number, { minutos: number; aproximada: boolean }>`. Pide al montar, cada 30 s, y cuando cambia el conjunto de incidentes en camino.
  - `TarjetaDeIncidente` recibe la prop opcional `llegada?: { minutos: number; aproximada: boolean }`.
- Task 5 y Task 6 usan `EstimadorDeLlegada`.

- [ ] **Step 1: Test en rojo del estimador.** `tests/Feature/EstimadorDeLlegadaTest.php`:
  - Turno abierto con un vehículo en (-34.066, -70.726) (`registrarPosicion`, con `Event::fake([VehiculoActualizoPosicion::class])`).
  - Incidente `asignado` a ese turno en (-34.07, -70.73).
  - Se ata un doble de `CalculadorProximidad` que devuelve `new TurnoCercano($turno, 800.0, 240.0, false)`.
  - Se espera `EstimadorDeLlegada::paraIncidente($i)?->duracionS === 240.0`.
  - Casos con `null`: sin turno, incidente `pendiente`, vehículo sin posición.
  - La segunda llamada no vuelve a llamar al calculador (contar llamadas en el doble): se usa el caché.

- [ ] **Step 2: Implementar `EstimadorDeLlegada`:**

```php
final class EstimadorDeLlegada
{
    private const SEGUNDOS_DE_CACHE = 30;

    public function __construct(private readonly CalculadorProximidad $calculador) {}

    public function paraIncidente(Incidente $incidente): ?TurnoCercano
    {
        $turno = $incidente->turno;
        $vehiculo = $turno?->vehiculoActual();

        if ($turno === null || $vehiculo === null || ! $vehiculo->tienePosicion()
            || $incidente->latitud === null || $incidente->longitud === null
            || ! in_array($incidente->estado, [EstadoIncidente::Asignado, EstadoIncidente::Aceptado], true)) {
            return null;
        }

        return Cache::remember(
            "llegada:{$incidente->id}:{$turno->id}",
            self::SEGUNDOS_DE_CACHE,
            fn (): ?TurnoCercano => $this->calculador->masCercanas((float) $incidente->latitud, (float) $incidente->longitud, collect([$turno]))->first(),
        );
    }
}
```

  Ojo: `TurnoCercano` lleva un modelo; si el store de caché serializa mal, cachear sólo `['s' => duracionS, 'm' => distanciaM, 'e' => estimada]` y reconstruir el `TurnoCercano`. Probarlo con el store `array` de los tests.

- [ ] **Step 3: Test en rojo del endpoint.** `tests/Feature/Consola/LlegadasDeLaSalaTest.php`: con el doble del calculador, `GET /consola/sala/llegadas` devuelve `llegadas.0` = `{incidente_id, minutos: 4, aproximada: false}` (240 s → 4 min, con `(int) ceil(s/60)`). Un incidente `pendiente` no aparece. Sin permiso (sólo `access_panel_admin`) da 403. Ziggy contiene `consola.sala.llegadas`.

- [ ] **Step 4: Implementar el endpoint**:
  - `Gate::authorize('view_any_incidente')`.
  - Buscar los `Incidente::query()->with('turno.tramos.vehiculo')->whereIn('estado', ['asignado','aceptado'])->whereNotNull('turno_id')->get()` y mapearlos con el estimador; descartar los `null`.
  - `LlegadaData(incidente_id, minutos: max(1, (int) ceil($c->duracionS / 60)), aproximada: $c->estimada)`.
  - `typescript:transform`.

- [ ] **Step 5: Test en rojo del cliente.** `useLlegadas.test.tsx`:
  - Mockear `pedir` y `useRuta`.
  - Montar un componente de prueba que pinte `JSON.stringify(useLlegadas())`.
  - Tras la carga, contiene `{"5":{"minutos":4,"aproximada":false}}`.
  - Con fake timers, a los 30 s vuelve a pedir.
  - Si no hay incidentes en camino en el store, no pide nada.

- [ ] **Step 6: Implementar `useLlegadas`**: `useEffect` con `setInterval(30_000)`. La clave de dependencia es la lista ordenada de ids en `asignado`/`aceptado` del store (`useSala(e => …join(','))`: string estable, no un arreglo nuevo en cada render). Mapea la respuesta a un `Record`.

- [ ] **Step 7: Mostrarlo en la tarjeta** (test en rojo en `TarjetaDeIncidente.test.tsx`: con `llegada={{ minutos: 4, aproximada: true }}` se ve «Llega en ~4 min (aprox.)»).
  - En la `<dl>`: `<dt>Llegada</dt><dd>{`Llega en ~${llegada.minutos} min${llegada.aproximada ? ' (aprox.)' : ''}`}</dd>`, sólo si viene `llegada`.
  - `Tablero.tsx`: `const llegadas = useLlegadas();` y pasar `llegada={llegadas[incidente.id]}` a cada tarjeta de «En curso».

- [ ] **Step 8: Verde todo + tsc + contraprueba** (quitar `Cache::remember` → cae el test de caché → restaurar).

- [ ] **Step 9: Commit** — «La sala muestra en cuánto llega la patrulla, por calle y cada 30 s».

---

### Task 5: Cola por patrulla (avisar ocupada + encolar + despacho automático)

**Files:**
- Create: `database/migrations/2026_09_23_180000_crear_cola_de_turno.php`, `app/Models/ColaDeTurno.php`, `database/factories/ColaDeTurnoFactory.php`, `app/Services/Despacho/ColaDeDespacho.php`, `app/Observers/TurnoObserver.php` (o agregar a uno existente si ya hay; revisar `app/Observers` y `AppServiceProvider::boot`), `app/Data/Consola/Sala/PatrullaOcupadaData.php`, `docs/migraciones/2026-09-23-cola-de-turno.sql.txt`
- Modify: `app/Http/Controllers/Consola/AccionesDeSalaController.php` (`patrullas()` agrega `ocupadas`; nuevos `encolar()` y `desencolar()`), `routes/consola.php`, `config/ziggy.php`, `app/Data/Consola/Sala/IncidenteDeSalaData.php` (agrega `en_cola_de: ?string`, `posicion_en_cola: ?int`) + `tests/Feature/Consola/SalaDataTest.php` (lista de claves), `resources/js/consola/components/sala/ModalDeAsignacion.tsx`, `resources/js/consola/components/sala/TarjetaDeIncidente.tsx`, `resources/js/consola/components/sala/Tablero.tsx`
- Test: `tests/Feature/Consola/ColaDeTurnoTest.php`, `ModalDeAsignacion.test.tsx`, `TarjetaDeIncidente.test.tsx`

**Interfaces:**
- Consumes:
  - `Despachador::asignar(Incidente, Turno, User): Incidente`. Exige el turno abierto y `estado_despacho->puedeRecibirDespacho()`.
  - `EstimadorDeLlegada` (Task 4). Para «se libera en ~N min» se usa la llegada al incidente que el turno atiende hoy, más 15 min de atención estimada (constante `MINUTOS_DE_ATENCION_ESTIMADOS = 15`). Si está `en_sitio`, sólo esos 15.
- Produces:
  - Tabla `cola_de_turno`: `id`, `turno_id` FK→turnos (cascade), `incidente_id` FK→incidentes **unique** (cascade), `encolado_por_user_id` FK→users (nullOnDelete, nullable) y timestamps.
  - `ColaDeDespacho`:
    - `encolar(Incidente $i, Turno $t, User $autor): ColaDeTurno`. Lanza `TransicionInvalida`/`TurnoInvalido` con mensaje legible si el incidente no está `pendiente`, si es pánico, si ya está en una cola, si el turno está cerrado o si el turno está disponible («Está disponible: asígnala directo»).
    - `quitar(Incidente $i, User $autor): void`.
    - `posicion(Incidente $i): ?array{codigo: string, posicion: int}`.
    - `despacharSiguiente(Turno $t): ?Incidente`.
  - Observer: cuando `Turno` pasa a `estado_despacho = disponible` (`wasChanged('estado_despacho')`), `DB::afterCommit(fn () => app(ColaDeDespacho::class)->despacharSiguiente($turno->fresh()))`.
  - Rutas `POST /consola/sala/incidentes/{incidente}/encolar` (`{turno_id}`), con nombre `consola.sala.encolar`, y `POST /consola/sala/incidentes/{incidente}/desencolar`, con nombre `consola.sala.desencolar`, ambas con `Permisos::DESPACHAR_INCIDENTE`. Responden como las otras acciones: `{ incidente: IncidenteDeSalaData }`; un 409 con `mensaje` si la regla lo impide.
  - `patrullas()` agrega `ocupadas: PatrullaOcupadaData[]`: `turno_id, nombre, ocupada_en (folio o null), libera_min (?int), en_cola (int)`.

- [ ] **Step 1: Tests en rojo** — `tests/Feature/Consola/ColaDeTurnoTest.php`. Los helpers crean un turno abierto con vehículo y posición, `EnCamino` con un incidente asignado, y otro incidente `pendiente`. Casos:
  1. `POST encolar` al turno ocupado → 200, `incidente.en_cola_de` = código del móvil, `posicion_en_cola` = 1; un segundo incidente queda en 2.
  2. Encolar a un turno `disponible` → 409 «Está disponible: asígnala directo».
  3. Encolar un pánico → 409; encolar un incidente ya encolado (el mismo u otro turno) → 409 legible (Review Focus 3).
  4. `POST resolver` del incidente actual del turno → el primero de la cola queda `asignado` a ese turno, sale de la cola, y la actividad `despacho` dice que lo asignó la cola (autor = quien encoló).
  5. Si el primero de la cola ya no está `pendiente` (se canceló), se salta, se borra y se despacha el siguiente (Review Focus 2).
  6. `desencolar` → sale de la cola, sigue `pendiente`.
  7. `GET patrullas` → `ocupadas.0.ocupada_en` = folio del incidente actual, `en_cola` = N.
  8. Permisos: sin `despachar_incidente` → 403.
  9. Ziggy contiene `consola.sala.encolar` y `consola.sala.desencolar`.

- [ ] **Step 2: Rojo.**

- [ ] **Step 3: Migración + modelo + factory.**

```php
Schema::create('cola_de_turno', function (Blueprint $table): void {
    $table->id();
    $table->foreignId('turno_id')->constrained('turnos')->cascadeOnDelete();
    $table->foreignId('incidente_id')->unique()->constrained('incidentes')->cascadeOnDelete();
    $table->foreignId('encolado_por_user_id')->nullable()->constrained('users')->nullOnDelete();
    $table->timestamps();
    $table->index(['turno_id', 'id']);
});
```

  Generar el SQL de revisión: `docker compose ... exec -T app php artisan migrate --pretend --path=database/migrations/2026_09_23_180000_crear_cola_de_turno.php > docs/migraciones/2026-09-23-cola-de-turno.sql.txt` (fuera del sandbox), y aplicarla sólo en local y en la BD de test (`migrate` normal del entorno local).

- [ ] **Step 4: `ColaDeDespacho`.**
  - Todo dentro de `DB::transaction`.
  - `despacharSiguiente`:
    - `lockForUpdate` sobre las filas de la cola del turno, en orden de `id`;
    - por cada fila, si el incidente no está `pendiente`, borrarla y seguir;
    - con el primero pendiente: `app(Despachador::class)->asignar($incidente, $turno, $autor ?? User de sistema)` y borrar la fila;
    - `activity('despacho')->performedOn($incidente)->causedBy($autor)->log('asignado desde la cola de '.$codigo)`;
    - si el autor ya no existe, usar el primer usuario con rol supervisor y anotarlo.
  - Atrapar `TransicionInvalida|TurnoInvalido` al asignar: registrar la actividad, dejar la fila y no reventar el resolver del turno.

- [ ] **Step 5: Observer** registrado en `AppServiceProvider::boot()` (`Turno::observe(TurnoObserver::class)`), si no existe ya uno: en ese caso agregar el método `updated`.

- [ ] **Step 6: Controlador, rutas, Ziggy, `IncidenteDeSalaData`** (`en_cola_de` y `posicion_en_cola` vía `ColaDeDespacho::posicion`; actualizar la lista cerrada de `SalaDataTest` y ArmadorDeSala con `with('colaDeTurno.turno.tramos.vehiculo')` para no hacer N+1: agregar `Incidente::colaDeTurno(): HasOne`). `typescript:transform`.

- [ ] **Step 7: Verde servidor.** Correr también `tests/Feature/Consola` y los tests del `Despachador` (`tests/Feature/*Despach*`).

- [ ] **Step 8: Cliente (tests en rojo).**
  - `ModalDeAsignacion.test.tsx`: con la respuesta `{ patrullas: [...], ocupadas: [{ turno_id: 8, nombre: 'P-02', ocupada_en: '2026-000010', libera_min: 12, en_cola: 1 }], leyenda }` se ve la sección «Ocupadas» con «P-02 · ocupada en 2026-000010 · se libera en ~12 min · 1 en cola» y un botón «Encolar en P-02». Al pulsarlo se llama `alEncolar(8)`.
  - `TarjetaDeIncidente.test.tsx`: con `en_cola_de: 'P-02', posicion_en_cola: 2` se ve «En cola de P-02 (2.º)» y el botón «Sacar de la cola» (acción `desencolar`).
- [ ] **Step 9: Implementar.**
  - `ModalDeAsignacion`: prop nueva `alEncolar?: (turnoId: number) => void`; leer `ocupadas` de la respuesta; si está vacía, no mostrar la sección.
  - `Tablero`: `alEncolar={(t) => modal && void enviar(ruta('consola.sala.encolar', { incidente: modal.incidente.id }), { turno_id: t })}`.
  - `AccionDeTarjeta` agrega `'desencolar'`; `onAccion('desencolar')` → `ejecutarAccion(ruta('consola.sala.desencolar', …))`.
- [ ] **Step 10: Verde todo + tsc + contraprueba** (quitar el salto de incidentes no pendientes → el caso 5 cae → restaurar).
- [ ] **Step 11: Commit** — «Las patrullas ocupadas se ven en el despacho y reciben incidentes en cola que se asignan solos al liberarse» + migración y SQL de revisión.

---

### Task 6: El vecino ve cuándo llega la patrulla (/consultar) y recibe un correo al despachar

**Files:**
- Create: `app/Support/Publico/LlegadaParaElVecino.php`
- Modify: `app/Http/Controllers/ConsultaDeFolioController.php` (`resultado()` agrega `llegada`), `resources/views/consulta/resultado.blade.php`, `app/Listeners/AvisarAlVecino.php` (nuevo momento: primer despacho), `app/Support/Publico/EstadoParaElVecino.php` si hace falta
- Test: `tests/Feature/LlegadaParaElVecinoTest.php`, `tests/Feature/AvisoAlVecinoPorCorreoTest.php` (ajustar el caso «ni al asignar»)

**Interfaces:**
- Consumes: `EstimadorDeLlegada::paraIncidente(Incidente): ?TurnoCercano` (Task 4).
- Produces:
  - `LlegadaParaElVecino::texto(?TurnoCercano $c): ?string`.
    - Da `null` si no hay estimación.
    - Si no, da un RANGO de 5 en 5 min: `$m = max(1, ceil(s/60))`, `$desde = intdiv($m - 1, 5) * 5`, `$hasta = $desde + 5`.
    - Texto: «Llegada estimada: entre {desde} y {hasta} min.». Con `$desde === 0`: «Llegada estimada: menos de 5 min.».
    - Si la estimación es aproximada, se agrega « (aproximado)».
  - Vista: bajo el estado, `<p class="llegada">{{ $incidente['llegada'] }}</p>` si no es `null`.

- [ ] **Step 1: Tests en rojo** — `tests/Feature/LlegadaParaElVecinoTest.php`:
  1. Unidad del rango: 240 s → «entre 0…» → «menos de 5 min»; 420 s → «entre 5 y 10 min»; 1300 s → «entre 20 y 25 min»; `estimada` → termina en «(aproximado)».
  2. `POST /consultar` (folio + RUT de una denuncia ciudadana `asignado` a un turno con posición; el `CalculadorProximidad` es un doble que devuelve 420 s) → la respuesta contiene «Llegada estimada: entre 5 y 10 min.».
  3. **Privacidad:** esa misma respuesta NO contiene el código del móvil (`P-01`), ni la latitud o longitud del vehículo con 3 decimales, ni el nombre de un ocupante sembrado.
  4. Incidente `pendiente` o `en_sitio` → sin línea de llegada.

  Patrón de la consulta: copiar la preparación de `tests/Feature/DatoDelVecinoEnConsultaTest.php` (cómo se crea la denuncia con RUT y cómo se envía el formulario con testigo).

- [ ] **Step 2: Rojo.**

- [ ] **Step 3: Implementar** `LlegadaParaElVecino`, el `resultado()` (`'llegada' => LlegadaParaElVecino::texto(app(EstimadorDeLlegada::class)->paraIncidente($incidente))`) y la vista.

- [ ] **Step 4: Correo al despachar — test en rojo** en `AvisoAlVecinoPorCorreoTest.php`.
  - El caso que hoy afirma «ni al asignar» pasa a afirmar que al PRIMER despacho (`pendiente → asignado`) sale UN correo cuyo estado es «Una patrulla va en camino.» y que lleva el enlace a `/consultar`.
  - El correo **no contiene minutos** (`assertDontSeeInHtml` de «min»), ni el código del móvil, ni la dirección.
  - Una reasignación (`asignado → asignado` con otro turno) NO manda otro correo; llegar (`en_sitio`) tampoco.
  - Dejar un comentario en el test explicando el cambio de la decisión E-P7: «César, 2026-09-23: el vecino se entera de que va una patrulla; el tiempo vive en /consultar para que no quede viejo en un correo ni se lea como promesa».
- [ ] **Step 5: Implementar** en `AvisarAlVecino::esUnMomentoQueSeAvisa`: agregar `if ($anterior === EstadoIncidente::Pendiente && $nuevo === EstadoIncidente::Asignado) return true;`. Actualizar el docblock de la clase con el cambio y su motivo.
- [ ] **Step 6: Verde + contraprueba** (quitar el texto de rango y devolver los minutos exactos → el test del rango cae → restaurar) + correr `tests/Feature/AvisoAlVecinoPorCorreoTest.php tests/Feature/DatoDelVecinoEnConsultaTest.php tests/Feature/CanalCiudadanoTest.php`.
- [ ] **Step 7: Commit** — «El vecino ve en /consultar cuándo llega la patrulla (rango, sin posición) y recibe un correo al despacharse» + privacidad y el cambio de E-P7.
