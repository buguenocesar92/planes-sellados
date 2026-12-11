Revisé el plan contra el código real. La base está bien: las rutas, los middleware, `ApiResponse::ok`, `DashboardData::$calories` (`?int`), el scope global de Pennant (`app/Providers/FeaturesServiceProvider.php:32`), la política RLS `FOR ALL` (`database/migrations/2026_11_17_000001_enable_calify_row_level_security.php:31-34`) y los permisos del rol de prueba sobre `features` y las secuencias (`tests/Pest.php:373-374`) coinciden con lo que el plan da por hecho. En `VaultCoexistenceTest`, la ruta de deltas deja 100 pasos y la importación los reemplaza por el mismo valor, así que la comprobación `data.steps` 100 de `:205` sigue en verde. Hay estas objeciones:

1. **Ninguna prueba comprueba que la feature nazca apagada.** Los dos `beforeEach` (el de la prueba nueva y el de `VaultCoexistenceTest`) la activan, y la prueba de 404 usa `Feature::deactivate`, que escribe una fila. Si el implementador pone `'importacion-health-connect' => true` en `config/features.php`, toda la suite queda en verde y la ruta se publica antes del texto del abogado (D4, Ley 21.719).
   **Corrección:** agregar a `ImportacionDiariaDeActividadTest.php`:
   ```php
   it('nace apagada: sin fila en features la ruta responde 404', function () {
       \Laravel\Pennant\Feature::purge('importacion-health-connect');
       expect(config('features.importacion-health-connect'))->toBeFalse();
       $this->actingAs($this->user)->postJson(RUTA_IMPORTACION, importacion([['date' => '2026-11-11', 'steps' => 1, 'kcal' => 1]]))->assertStatus(404);
       expect(DB::table('calify_daily_activity')->count())->toBe(0);
   });
   ```

2. **La prueba de 404 no detecta un `abort_unless` mal ubicado.** Envía un cuerpo válido, así que si el implementador pone el `abort_unless` después de `validate()`, la prueba pasa igual y, con la feature apagada, la ruta responde 422 con los nombres de los campos (el contrato se filtra).
   **Corrección:** en «con la feature apagada responde 404…», agregar `$this->actingAs($this->user)->postJson(RUTA_IMPORTACION, [])->assertStatus(404);`.

3. **PHPStan nivel 8 va a fallar y el plan no dice cómo evitarlo.** `$request->validate()` devuelve `array<string, mixed>`, así que `foreach ($data['days'] as $dia)` y `$dia['date']` dan error por tipo `mixed`. Además, la regla `integer` acepta cadenas numéricas (`"4000"`), que llegarían sin convertir al `upsert`.
   **Corrección:** fijar el texto literal en el plan:
   ```php
   /** @var list<array{date: string, steps: int|string, kcal: int|string|null}> $dias */
   $dias = $data['days'];
   ```
   y armar cada fila con `'steps' => (int) $dia['steps']` y `'kcal' => $dia['kcal'] === null ? null : (int) $dia['kcal']`.

4. **Variable sin uso.** `$hoy = now()->toDateString()` (plan, línea 281) no se usa en ninguna regla.
   **Corrección:** borrarla del paso, para que solo queden `$desde` y `$hasta`.

5. **El comentario de la prueba literal viene roto.** La línea 177 repite «El error que se exige es el de `days` (max:31).» dos veces, y como el texto se copia literal, entra al repo así.
   **Corrección:** dejar `// 32 días con el último repetido: el error que se exige es el de \`days\` (max:31), no el de \`distinct\`.`

6. **La verificación focal no corre la prueba de la feature que se toca.** El plan cambia `config/features.php`, pero ni el comando focal (línea 314) ni el final (línea 324) incluyen `tests/Feature/InterruptoresDeFeaturesTest.php`.
   **Corrección:** agregar ese archivo al comando `hc-1` y al `hc-final`. En `hc-final` agregar también `tests/Feature/MigracionesPortablesTest.php`, porque una migración nueva sobre una tabla con RLS tiene que pasar `migrate:reset`.

7. **El candado de 401 no conoce la ruta nueva.** La lista de «sin sesión todo responde 401» en `tests/Feature/Calify/IsolationTest.php:84-105` es manual y no incluye la ruta.
   **Corrección:** agregar `['POST', '/api/v1/health/activity/daily-total'],` después de `:90`, y sumar `IsolationTest.php` a las rutas del commit y a la lista de Pint.

8. **La entrada en `docs/CAMBIOS-DE-CONTRATO-PWA.md` es ambigua.** El plan dice «entrada nueva» sin decir dónde ni con qué forma. El archivo va del más nuevo al más viejo, con un encabezado `## AAAA-MM-DD — título`, y cada entrada trae un bloque **«Qué debe hacer la PWA:»** (`:6`, `:31`). Un implementador sin criterio puede ponerla al final o sin ese bloque.
   **Corrección:** indicar que va justo antes de `## 2026-11-22 — Beta cerrada…` (`:6`), con el encabezado `## 2026-12-06 — Importación diaria de Health Connect (apagada)`, un ejemplo JSON del cuerpo y de la respuesta, y un bloque «Qué debe hacer la PWA:» que diga que mande totales y no deltas, que siempre envíe la clave `kcal` (`null` si no hay dato) y que trate el 404 como «función no disponible» sin reintentar.

9. **`config/features.php` queda fuera de Pint en la Tarea 1.** El archivo se edita pero no está en las líneas 313 y 315; solo lo cubre el `pint --test` final.
   **Corrección:** agregar `config/features.php` a las dos listas de Pint de la Tarea 1.

CRITICA: OBJECIONES
