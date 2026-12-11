# Fase 4.7: terreno, ronda 3 — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal (4.7a):** cerrar el turno sin señal, exigir una versión mínima del APK, ver a las otras patrullas, dejar constancia automática del paso por los puntos de ronda y llenar el checklist de inicio de turno. **4.7b** (procedimientos sin señal con id de cliente, relevo en la calle, bloqueo al volver al frente) queda como esquema al final y se planifica cuando 4.7a esté en producción.

**Architecture:** todo lo del teléfono que pueda ocurrir sin señal viaja como **hecho sellado** (`capturado_en` validado con `marcaDeCaptura()`) por la cola que ya existe (`api.js: encolar()`), y el servidor es idempotente donde el reintento pueda repetirse. La API se agranda; el `versionCode` mínimo sale de config y nace apagado.

**Tech Stack:** el de la Fase 4.5.

**Spec:** `docs/superpowers/specs/2026-09-22-fase4-7-terreno-ronda-3-design.md`

**Prerrequisito:** Fase 4.5 mergeada y un APK firmado repartido (P4). T2 se enciende **después** de eso.

---

## Global Constraints

Las de 4.3 y 4.5. Además: **una acción encolada nunca depende de un id que el servidor todavía no dio** (por eso 4.7b introduce `cliente_id` antes de encolar procedimientos). Toda acción encolada nueva se prueba con `api-cola.test.js` intacto (fija la política de la cola: no se toca) y con un test propio en Vitest que simula 5xx → encola → reintento → 2xx.

### APIs verificadas

| API | Dónde |
|---|---|
| `PatrulleroController::cerrarTurno()` | `:138-176` (valida `odometro_final`, `foto`; `Turno::cerrar(User, ?int)`) |
| `Turno::cerrar(User $cerradoPor, ?int $odometroFinal = null): void` | `app/Models/Turno.php:380`; `cerrarPorVencimiento()` `:410` |
| `TurnoVehiculo` | columnas `turno_id vehiculo_id desde hasta odometro_inicial odometro_final foto_apertura_* foto_cierre_*` |
| `Ronda` | `turno_id iniciada_en finalizada_en observaciones` |
| `TokenTerrenoController::__invoke()` | `:47`; valida `email password dispositivo` |
| `api.js` `encolar(accion, generacionDeOrigen)` | `:365`; `pedir(ruta, opciones)` |
| `turno.ts cerrarTurno()` | `:1692-1775` («El cierre NO se encola», `:1763`) |
| `terreno-nativo.js iniciarGpsDeFondo(alReportar)` | `:83`; entrega `{latitud, longitud}` por lectura |

---

## Entorno

El de la Fase 4.5.

---

### Task 1: El cierre de turno viaja sellado y se encola (servidor + app)

**Modelo sugerido: Haiku.**

**Files:**
- Modify: `app/Http/Controllers/Api/PatrulleroController.php` (`cerrarTurno()`)
- Modify: `app/Models/Turno.php` (`cerrar(User, ?int, ?CarbonInterface $en = null)`, y `completarCierre()` para el turno ya vencido)
- Modify: `resources/app-terreno/turno.ts` (`cerrarTurno()`), `resources/app-terreno/api.js` (la acción `turno/cerrar` es encolable)
- Modify: `resources/app-terreno/ui/CierreDeTurno.tsx` (texto)
- Create: `tests/Feature/CierreDeTurnoSelladoTest.php`; Modify: `resources/app-terreno/cierre-de-turno.test.ts` (nuevo)

**Step 1: test en ROJO (servidor):**

```php
it('acepta la hora del teléfono como hora de cierre', function () {
    Carbon::setTestNow('2026-09-22 20:10:00');
    [$patrullero, $turno] = turnoAbiertoPara(/* helper existente: grep -rn "function turnoAbierto" tests/ */);
    Sanctum::actingAs($patrullero, ['terreno']);

    $this->postJson('/api/patrullero/turno/cerrar', ['odometro_final' => 12345, 'capturado_en' => '2026-09-22T19:40:00-03:00'])
        ->assertOk();

    expect($turno->refresh()->finalizado_en?->toDateTimeString())->toBe('2026-09-22 19:40:00');
});

it('si el turno ya lo cerró el vencimiento, completa el odómetro y la foto y responde 200', function () {
    [$patrullero, $turno] = turnoAbiertoPara(/* … */);
    $turno->cerrarPorVencimiento();
    Sanctum::actingAs($patrullero, ['terreno']);

    $this->postJson('/api/patrullero/turno/cerrar', ['odometro_final' => 12345, 'capturado_en' => now()->subHours(3)->toIso8601String()])
        ->assertOk();

    expect($turno->tramos()->latest('id')->first()?->odometro_final)->toBe(12345);
});

it('una hora futura o anterior al turno se rechaza como en el rastro', function () { /* 422 en los dos casos */ });
```

**Step 2: servidor.** En `cerrarTurno()`, validar `'capturado_en' => ['nullable', 'date']`; `$en = isset($datos['capturado_en']) ? $this->marcaDeCaptura($datos['capturado_en'], $turno) : null;`. Si `$turno->estado` ya es cerrado (**vencimiento**): no llamar a `cerrar()`; llamar a `Turno::completarCierre(?int $odometroFinal, ?string $fotoRuta)` (nuevo, actualiza el último tramo) y responder 200 con `['turno' => null, 'mensaje' => 'El turno ya estaba cerrado por vencimiento; se guardaron el odómetro y la foto.']`. Si sigue abierto: `Turno::cerrar($autor, $odometro, $en)` con la firma ampliada: `'finalizado_en' => $en ?? now()`. **Ojo:** `turnoObligatorio()` corta con 4xx si no hay turno abierto; para el caso vencido hay que resolver el turno por `finalizado_en` reciente del mismo patrullero: `Turno::query()->whereHas('ocupantes', user_id)->where('finalizado_en', '>=', now()->subDay())->latest('id')->first()`, en ese orden: primero el abierto, si no, el cerrado hace menos de un día.

**Step 3: app.** En `turno.ts` `cerrarTurno()`: construir el cuerpo con `capturado_en: new Date().toISOString()`; si `pedir()` falla con `sePuedeReintentar(error)`, `await encolar({ ruta: 'turno/cerrar', cuerpo }, generacion)` **y luego** `salir()` igual (la foto ya va dentro del cuerpo). Borrar el comentario «El cierre NO se encola» y su rama; el aviso pasa a «Sin señal: el cierre quedó guardado y se enviará solo cuando vuelva la señal». **Generación de sesión:** la cola de cierre debe sobrevivir a `salir()`; hoy `salir()` olvida la cola (`olvidarCola`). Regla nueva: **antes** de `olvidarCola`, si hay una acción `turno/cerrar` pendiente, se conserva en una clave propia `terreno.cierre-pendiente` (con la huella del usuario, como la custodia de audio) y se reintenta en el siguiente ingreso del **mismo** usuario; otro usuario o 24 h → se descarta y se registra en `audio/descartado`… no: en un endpoint propio `POST /turno/cierre-descartado` (S) o, más simple y suficiente, se **envía igual** porque el servidor lo acepta hasta 24 h después del cierre por vencimiento (ver Step 2) y no lleva datos del siguiente usuario. **Decisión:** se envía igual en el siguiente ingreso de cualquier usuario del mismo teléfono (el cuerpo lleva el turno_id implícito por el token… **no**: el token es del usuario nuevo). → **Decisión final:** el cierre pendiente se conserva con la huella; solo el mismo usuario lo reenvía; otro usuario lo descarta y se registra en `activity` vía `POST /turno/cierre-descartado` `{capturado_en, motivo: 'otro_usuario'|'vencido'}`. Test en Vitest: «sin señal, cerrar deja el cierre pendiente y sale igual», «el mismo usuario lo reenvía al entrar», «otro usuario lo descarta y registra». Texto de `CierreDeTurno.tsx` (spec 4.5 §2 F4-57) se ajusta: «Sin señal: tu cierre queda guardado y se envía solo cuando vuelva. Si no vuelve hoy, avisa a la central por radio o teléfono.»

**Commit:** `El cierre de turno viaja sellado con la hora del telefono y se encola sin señal; el servidor lo acepta aunque el turno ya venciera y completa el odometro`.

---

### Task 2: Versión mínima del APK (426), apagada por defecto

**Modelo sugerido: Haiku.**

**Files:**
- Modify: `config/despacho.php` (`apk_version_minima`, `apk_url_descarga`), `.env.example` (append)
- Create: `app/Http/Middleware/ExigirVersionDeTerreno.php`; registrar en `bootstrap/app.php` como alias `terreno.version` y aplicarlo a `POST /api/terreno/token` **y** al grupo de terreno (`routes/api.php`)
- Modify: `resources/app-terreno/api.js` (cabecera `X-Terreno-Version` en `pedir()` y en `ingresar()`; manejo del 426 → estado `actualizacionRequerida` en el store)
- Modify: `resources/app-terreno/turno.ts` (`actualizacionRequerida: {versionMinima, url} | null`, **y en `estadoDeUnTurnoUsado()`**), `ui/Terreno.tsx` (pantalla «Actualiza la app»)
- Create: `tests/Feature/VersionMinimaDelApkTest.php`

**Middleware:**

```php
/**
 * Rechaza APK por debajo del versionCode mínimo (F4-63, E-T4).
 *
 * Nace APAGADO (mínimo 0): se enciende recién cuando toda la flota tiene el
 * APK firmado, o deja a la flota fuera. Cada respuesta lleva la cabecera
 * X-Terreno-Version-Minima para que la app avise antes de que la corten. 426
 * (Upgrade Required) y no 403: no es un problema de permisos, es de versión.
 */
class ExigirVersionDeTerreno
{
    public function handle(Request $request, Closure $next): Response
    {
        $minima = (int) config('despacho.apk_version_minima');
        $version = (int) $request->header('X-Terreno-Version', '0');

        if ($minima > 0 && $version < $minima) {
            return response()->json([
                'mensaje' => 'Esta versión de la app ya no sirve: actualízala para seguir.',
                'version_minima' => $minima,
                'url_descarga' => (string) config('despacho.apk_url_descarga'),
            ], Response::HTTP_UPGRADE_REQUIRED);
        }

        $respuesta = $next($request);
        $respuesta->headers->set('X-Terreno-Version-Minima', (string) $minima);

        return $respuesta;
    }
}
```

Tests: «con mínimo 0 no exige nada», «por debajo del mínimo 426 con url», «igual o por encima pasa», «toda respuesta lleva la cabecera». App: `X-Terreno-Version: __VERSION_CODE_TERRENO__` (nuevo `define` de Vite desde `VERSION_CODE_TERRENO`, que `tools/version-apk.mjs` ya calcula); 426 → pantalla con el enlace (`window.open(url, '_system')`) y **nada más** (sin turno, sin pánico: el pánico exige API). Vitest: «un 426 deja la app en Actualiza y no reintenta».

**Commit:** `El servidor puede exigir una version minima del APK (426 con enlace de descarga), apagado hasta repartir el APK firmado`.

---

### Task 3: Otras patrullas, la lista

**Modelo sugerido: Haiku.** Servidor: en `turno()`, `'otras_patrullas' => $this->otrasPatrullas($turno)`: turnos abiertos ≠ este, con vehículo con posición y `EstadoDeSenal` ≠ `SinSenal`, `haversine` desde la última posición de este móvil, ordenadas por distancia, máximo 10, `[{codigo, distancia_m, hace_s}]`; **sin** nombres. `tipos.ts`: `OtraPatrulla`. App: sección plegada «Otras patrullas» bajo la dotación. Tests: «no lista a la propia ni a las sin señal», «nunca trae nombres de personas» (`assertJsonMissingPath('otras_patrullas.0.nombre')`).

**Commit:** `El turno lista las otras patrullas por codigo, distancia y antiguedad de la señal: respaldar a otro movil sin pedir la direccion por radio`.

---

### Task 4: Puntos de control de ronda por geocerca

**Modelo sugerido: Haiku.**

**Files:** migración `puntos_de_control` (+ `pasos_de_ronda`: `ronda_id, punto_de_control_id, capturado_en, latitud, longitud`), modelos, `PuntoDeControlResource` (Filament, jefatura; policy + `PoliciesCubrenTodoTest` +1), `GET /turno` (`puntos_de_control: [{id, nombre, lat, lng, radio_m}]`), `POST /rondas/{ronda}/pasos`, `PurgarRastroVehiculos::purgarPasos()` (180 días), app: `geocerca.ts` (haversine puro + test), gancho en `alReportar` del GPS de fondo (marca un punto una vez por ronda cada 10 min), acción encolada; `Ronda` en Filament muestra los pasos.

Servidor, `pasos()`: `exigirQueSeaDeLaPatrulla` sobre la ronda; `capturado_en` por `marcaDeCaptura()`; **revalidación**: existe una `PosicionVehiculo` del turno a ± 2 min de `capturado_en` a menos de `radio_m + 50` del punto; si no, 422 «El paso no coincide con el rastro del móvil». Dedup: `firstOrCreate` por `(ronda_id, punto_de_control_id)` dentro de 10 min. Tests: geocerca pura (dentro/fuera/borde), dedup, revalidación, 403 ronda ajena, purga.

**Commit:** `Puntos de control de ronda por geocerca: el telefono marca el paso solo, el servidor lo revalida contra el rastro y lo deduplica`.

---

### Task 5: Checklist de inicio de turno

**Modelo sugerido: Haiku.** `config/despacho.php` `checklist_items` (6 ítems `[{clave, texto, con_foto}]`, comentario «la Dirección los ajusta acá»); `GET /turno` los trae; `POST /turno/checklist` `{items: {clave: {ok: bool, observacion?: string}}, combustible_pct, foto_danos?, capturado_en}` guarda `turno_vehiculos.checklist` (JSON) + `checklist_en`; **encolado**; se pide una vez por tramo (`checklist_en === null`) al entrar con turno abierto, con «Después» que lo pospone 30 min. Filament: muestra el checklist en el turno; alerta en la ficha del vehículo si un ítem quedó en «no». Tests: guarda, una vez por tramo, «no» genera la alerta, foto de daños pasa por `FotoDeTerreno` (custodia).

**Commit:** `Checklist de inicio de turno en seis items con valores por defecto, encolado, y la alerta del vehiculo cuando algo esta en no`.

---

## Entrega 4.7b — esquema con contratos (planificar después de 4.7a en producción)

| Ítem | Contrato | Tareas previstas |
|---|---|---|
| F4-56 procedimientos sin señal | `POST /procedimientos` `+cliente_id` (uuid, único por turno, idempotente 200); binding `{procedimiento}` acepta `c:<uuid>`; migración `procedimientos.cliente_id` | binding y migración (S) · idempotencia + tests (S) · la cola del APK genera el uuid y encola abrir/pasos/cerrar/fotos en orden (M) · E2E del bundle en modo avión (S) |
| F4-45 relevo en la calle | `POST /turno/relevar` `{entrante: {email, password}, odometro, novedades}`; tabla `relevos`; hereda vehículo y ronda; `salir()` del saliente | modelo y endpoint (M) · pantalla en el APK con credenciales del entrante (M) · formato E-O2 de 4.6a (dependencia) |
| F4-61 bloqueo al volver al frente | `GET /turno` `+bloqueo_minutos`; la app pide la contraseña tras N min en segundo plano; pánico visible bloqueado | store + pantalla (M) · test de que el pánico sigue accesible (S) |
| F4-60 push | bloqueado por E-T1 | — |

## Cierre de la rama (4.7a)

Igual que 4.5, más: jornada en teléfono real con modo avión (cerrar turno sin señal, paso por un punto de control) antes de dar por buena la fase; capturas; `CHANGELOG`; `docs/DESPLIEGUE.md` con el orden **APK repartido → `DESPACHO_APK_VERSION_MINIMA`**.

## Dudas que este plan resolvió por su cuenta

1. El cierre pendiente **solo lo reenvía el mismo usuario** (huella, como la custodia de audio); otro usuario lo descarta y se registra. Es la única lectura compatible con `salir()` (21.719).
2. El servidor **acepta el cierre hasta 24 h después** del cierre por vencimiento y completa odómetro y foto: si no, el cierre encolado nunca serviría.
3. 426 y no 403 para la versión mínima; nace en 0.
4. Otras patrullas sin personas (E-J6), solo el código del móvil.
5. Geocerca con revalidación en el servidor contra el rastro: sin eso un cliente manipulado «pasa» por todos los puntos desde el estacionamiento.
6. Checklist configurable en `config`, no en el APK.
