# Plan

Bajar el costo de cada posición GPS de patrulla en el servidor, el panel y la sala web, sin tocar la app de terreno (no exige APK nuevo) y sin retrasar ningún evento crítico (incidente, asignación, pánico, turno). Cinco tareas; el índice heredado queda fuera con su motivo.

## Diagnóstico

Todo confirmado leyendo el código de `feature/claude-posiciones-en-vivo-20261118` (HEAD `63c21b78`) y, donde se indica «medido», ejecutando un prototipo fuera del repo contra MariaDB 11 (`scratchpad/proto-posiciones-en-vivo/`).

**La tasa real no es la que el servidor asume.** `resources/app-terreno/terreno-nativo.js:97-106` registra el vigilante con `distanceFilter: 25` y sin intervalo de tiempo: un punto cada 25 m. Los comentarios del servidor dicen «cada 15-20 segundos» (`PatrulleroController.php:642`, `Vehiculo.php:72-73` y `:332`, `VehiculoActualizoPosicion.php:28-30`, `MapaOperativo.php:270`, `DatosDelMapa.php:136`, `docs/ALERTAS-TECNICAS.md:23`, `docs/DESPLIEGUE.md:653`). En movimiento son brechas de 2 a 5 s (dato del piloto).

**Costo por punto suelto (medido).** `POST /api/patrullero/ubicacion` con un token real: 18 sentencias con la cola en `sync` (14 de la petición + 4 del trabajo de difusión):
- Sanctum: `select personal_access_tokens`, `select users`, `update personal_access_tokens set last_used_at` (en CADA petición: `vendor/laravel/sanctum/src/Guard.php:55-57` y `:160-172`), `select roles`.
- `SoloPatrulleroConTurno.php:35-39`: `turnos` + `turno_vehiculos` + `vehiculos` (3).
- `Vehiculo::registrarRastro()` (`Vehiculo.php:387-444`): `Turno::conductor()` hace 2 consultas (`turno_ocupantes` y `users`, `Turno.php:695-700`) para usar sólo el id (`Vehiculo.php:394`); candado `for update` (`:472`); `upsert` del rastro (`:436`); lectura de la posición anterior (`:489`); `update` condicional (`:498-503`); `refresh()` (`:441`).
- El trabajo `BroadcastEvent` (cola `default`, la ruta hoy devuelve cola `null`: medido) restaura los modelos: `vehiculos`, `turnos`, `turno_vehiculos`, `vehiculos` (4), porque el turno viaja con `tramos.vehiculo` cargado.
- 3 escrituras: `last_used_at`, el rastro, `ultima_*`.

**Se difunde aunque la posición no avance.** `avanzarLaPosicionEnVivo()` devuelve `void` y sale en `Vehiculo.php:505-507` cuando el `UPDATE` no tocó nada, pero `registrarRastro()` difunde igual en `Vehiculo.php:440-443`. `tests/Feature/RastroDelLoteEnVivoTest.php:201-206` fija hoy ese comportamiento («La única difusión del lote lleva la posición vigente»): es una difusión de un dato que la sala ya tiene.

**Cola.** `VehiculoActualizoPosicion` es `ShouldBroadcast` sin cola propia: va a `default`, que `supervisor-1` atiende junto con `avisos` (`config/horizon.php:214-232`, producción `:292-298` con `maxProcesses: 3`). Tests que fijan esa configuración: `tests/Feature/HorizonConfiguradoTest.php:35-40` (`avisos,default`), `:51-57` (≤ 3), `:130-141` (los cuatro supervisores suman ≤ 6 y `mem_limit: 896m`) y `tests/Feature/Auditoria/E2ColaDeAvisosDelCadTest.php:92-99`.

**Mapa del panel (`/admin/mapa`).** `resources/js/mapa.js:409` llama a `recargar()` por cada `.vehiculo.posicion`; `recargar()` lanza ocho métodos Livewire (`mapa.js:557-568`) sin mirar la capa: entre ellos `puntosDeCobertura()` (`GROUP BY` sobre `despacho.rastro_dias` = 30 días, `DatosDelMapa.php:390-403`) y `puntosDeCalor()` (12 meses de incidentes, `MapaOperativo.php:564-567`). Además cada recarga detiene la reproducción del recorrido (`mapa.js:592-593`). `verCapa()` (`mapa.js:945-956`) sólo repinta: hoy funciona porque todas las capas ya vienen cargadas.

**Sala React.** Sin agrupación: `useSalaEnVivo.ts:364` despacha cada evento; el reductor reemplaza `estado.patrullas` (`store.ts:366-389`). En `MapaVivo.tsx` el efecto de marcadores depende del objeto `capas` entero (`:751`) y el de capas hace `setData` de las cuatro fuentes y depende de `patrullas` (`:757-781`). `MapaDeLaSala.tsx:190-192` alarga el rastro en un efecto posterior, lo que cambia `capas` y vuelve a disparar los dos. **Medido** con Vitest y espías (`scratchpad/proto-posiciones-en-vivo/js/MapaVivo.rendimiento.test.tsx`): una posición reescribe las 4 fuentes GeoJSON y el cambio de rastro que le sigue reescribe otras 4 y recorre los marcadores por segunda vez. El rastro se reconstruye entero para todos los móviles (`capasDelMapa.ts:94-112`).

**Topes calibrados para 15-20 s.**
- `DatosDelMapa.php:101-108`: `recorrido()` ordena ascendente y corta en 1.500 sin avisar: con un punto cada 3 s son 75 minutos y el resto del turno desaparece.
- `DatosDelMapa.php:205-211`: `rastrosEnVivo()` ordena ascendente con `limit 6000` para TODOS los turnos: con varias patrullas se queda con los puntos más viejos y los móviles que reportaron al final salen sin rastro.
- `Turno.php:288-291`: `kilometrosEstimadosPorGps()` trae el rastro entero a memoria; `ResumenOperacion.php:61` lo llama por turno incompleto.

**`last_used_at`.** Ningún código del sistema lo lee (`grep` en `app/`, `config/`, `routes/`, `docs/`: sólo las migraciones). La revocación borra filas (`RevocarTokensDeTerreno.php:320`) y la vigencia usa `created_at`/`expiration` (`config/sanctum.php`). El runbook consulta `name, created_at` (`docs/DESPLIEGUE-POST-MAIN.md:2086`, `docs/DESPLIEGUE.md:1223`). Sanctum trae el interruptor `sanctum.last_used_at` (`SanctumServiceProvider.php:112`) y emite `TokenAuthenticated` antes de escribir (`Guard.php:53`).

**Índice heredado: NO se puede quitar solo.** `posiciones_patrulla_patrulla_id_registrado_en_index (patrulla_id, registrado_en)` nace en `2026_07_30_123948_crear_posiciones_patrulla.php:22`. Ninguna consulta de `app/` filtra por `patrulla_id` en esa tabla (sólo `MigradorDePatrullas.php`, que lee las tablas viejas), pero es el índice que sostiene la llave foránea `posiciones_patrulla_patrulla_id_foreign` → `patrullas` (misma migración, línea 15). **Medido:** `ALTER TABLE posiciones_vehiculo DROP INDEX …` falla con `1553 Cannot drop index … needed in a foreign key constraint`. Quitarlo exige quitar antes la llave (y decidir qué pasa con la columna `patrulla_id`): no es una migración aditiva. Queda fuera de alcance.

**Qué falta:** no difundir lo que no cambió, un antirrebote con garantía de última posición, cola propia, que el panel y la sala no rehagan todo por punto, topes que aguanten la tasa real y menos consultas por petición.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son un limitador con borde final (cliente y servidor), un búfer y consultas acotadas: funciones y una clase de apoyo, sin jerarquías nuevas.

## Tarea 1

**El mapa del panel deja de recargar todo por posición y pide calor/cobertura sólo con su capa.**

Archivos: `resources/js/mapa-recarga.js`, `resources/js/mapa.js`, `tests/js/mapa-recarga.test.js`, `CHANGELOG.md`.

Reglas:
1. La lógica va en `mapa-recarga.js` (puro, sin dependencias, probado con `node --test`); `mapa.js` sólo la conecta. No se agrega ningún paquete.
2. En `mapa-recarga.js`, agregar (los nombres son contrato de los tests):

```js
/** Una posición recarga, como mucho, los móviles una vez cada diez segundos. */
export const RECARGA_POR_POSICION_CADA_MS = 10_000;

const SIEMPRE = { patrullas: 'patrullasDelMapa', incidentes: 'incidentesDelMapa', enVivo: 'eventosEnVivo', sinUbicar: 'incidentesSinUbicar' };
const POR_CAPA = {
    calor: { calor: 'puntosDeCalor' },
    cobertura: { cobertura: 'puntosDeCobertura' },
    recorrido: { recorrido: 'recorridoDelTurno', eventos: 'eventosDelTurno' },
};

/** Qué métodos del componente pide una recarga: clave de `datos` → método. */
export function metodosDeRecarga(capa, motivo = 'todo') {
    if (motivo === 'posicion') {
        return { patrullas: 'patrullasDelMapa' };
    }

    return { ...SIEMPRE, ...(POR_CAPA[capa] ?? {}) };
}

/** Pide al componente sólo esos métodos y devuelve `{ clave: respuesta }`. */
export async function pedirDatos(wire, metodos) {
    const claves = Object.keys(metodos);
    const respuestas = await Promise.all(claves.map((clave) => wire[metodos[clave]]()));

    return Object.fromEntries(claves.map((clave, indice) => [clave, respuestas[indice]]));
}

/** Mueve el móvil del evento sin ir al servidor. `conocido: false` si no está en la lista. */
export function conPosicion(patrullas, evento) {
    const indice = patrullas.findIndex((patrulla) => patrulla.id === evento?.turno_id);

    if (indice === -1 || evento.latitud == null || evento.longitud == null) {
        return { patrullas, conocido: false };
    }

    const movidas = patrullas.slice();
    movidas[indice] = { ...patrullas[indice], latitud: evento.latitud, longitud: evento.longitud, posicion_vieja: false };

    return { patrullas: movidas, conocido: true };
}

/** Ejecuta en el acto si pasó `cadaMs` desde la última vez; si no, UNA vez al cumplirse. Nunca pierde el último pedido. */
export function crearLimitador({ cadaMs, ejecutar, ahora = Date.now, programar = setTimeout, cancelar = clearTimeout }) {
    let ultima = Number.NEGATIVE_INFINITY;
    let reloj = null;

    const correr = () => {
        reloj = null;
        ultima = ahora();
        ejecutar();
    };

    return {
        pedir() {
            if (reloj !== null) {
                return;
            }

            const falta = ultima + cadaMs - ahora();

            if (falta <= 0) {
                correr();
            } else {
                reloj = programar(correr, falta);
            }
        },
        cancelar() {
            if (reloj !== null) {
                cancelar(reloj);
                reloj = null;
            }
        },
    };
}
```

3. `datosRecargados(nuevos, anteriores = {})` pasa a MEZCLAR: parte de las ocho claves vacías (`[]`), encima `anteriores`, encima sólo las claves de `nuevos` que no sean `undefined`; `sinUbicar` sigue quedando `[]` si nadie la trae. Los tres tests existentes de `datosRecargados` (`tests/js/mapa-recarga.test.js:87-105`) deben seguir pasando sin tocarlos.
4. En `mapa.js`:
   - `recargar(motivo = 'todo')`: reemplazar el `Promise.all` de ocho llamadas (`:557-568`) por `pedirDatos(this.$wire, metodosDeRecarga(this.capa, motivo))` y `this.datos = datosRecargados(nuevos, this.datos)`. La reproducción sólo se reinicia (`:592-593`) si `'recorrido' in nuevos`.
   - Una recarga `'posicion'` NO puede invalidar una `'todo'` en vuelo: lleva su propio contador (`secuenciaDePosicion`); su respuesta se descarta si mientras tanto arrancó otra de posición, si cambió `secuenciaDeRecarga` o si el componente se destruyó. Su fallo sólo va a `console.error`: no toca `this.error` (ese aviso es de la recarga completa).
   - El oyente de posición (`:409`) pasa a `(evento) => this.alLlegarPosicion(evento)`: aplica `conPosicion(this.datos.patrullas, evento)`; si `conocido`, escribe `this.datos = { ...this.datos, patrullas }` y, sólo con `this.capa === 'operativo'`, llama a `this.pintar()`; siempre termina con `this.limitadorDePosicion.pedir()`. El limitador se crea en `escucharCambios()` con `cadaMs: RECARGA_POR_POSICION_CADA_MS` y `ejecutar: () => this.recargar('posicion')` (refresca los textos derivados -señal, batería, «hace cuánto»- y trae un móvil que el cliente no conocía).
   - `.incidente.asignado` y `.incidente.estado` siguen llamando a `this.recargar()` en el acto, sin limitador.
   - `verCapa(capa)`: después de `this.pintar()`, si `capa !== 'operativo'` llama a `this.recargar()` (ahora los datos de esa capa se piden al elegirla).
   - `destroy()`: `this.limitadorDePosicion?.cancelar()` antes de soltar el canal.
5. `CHANGELOG.md` → «Cambiado»: el mapa del panel ya no pide calor ni cobertura si esa capa no está a la vista y, ante una posición, mueve el marcador con el dato del evento y refresca los móviles como mucho cada 10 s. «Al desplegar: nada».

Tests de aceptación (agregar al final de `tests/js/mapa-recarga.test.js`):

```js
import { conPosicion, crearLimitador, metodosDeRecarga, pedirDatos, RECARGA_POR_POSICION_CADA_MS } from '../../resources/js/mapa-recarga.js';

/** Un `$wire` de mentira que anota cada método que le piden. */
function wireEspia() {
    const llamadas = [];
    const wire = new Proxy({}, {
        get: (_, metodo) => async () => {
            llamadas.push(metodo);

            return [metodo];
        },
    });

    return { wire, llamadas };
}

describe('qué pide recargar() al servidor según la capa a la vista', () => {
    it('en la capa operativa son cuatro llamadas, no ocho: ni calor ni cobertura ni recorrido', async () => {
        const { wire, llamadas } = wireEspia();

        const datos = await pedirDatos(wire, metodosDeRecarga('operativo'));

        assert.deepEqual(llamadas.slice().sort(), ['eventosEnVivo', 'incidentesDelMapa', 'incidentesSinUbicar', 'patrullasDelMapa']);
        assert.deepEqual(Object.keys(datos).sort(), ['enVivo', 'incidentes', 'patrullas', 'sinUbicar']);
        assert.deepEqual(datos.patrullas, ['patrullasDelMapa']);
    });

    it('el calor se pide sólo con su capa, y la cobertura sólo con la suya', async () => {
        const calor = wireEspia();
        await pedirDatos(calor.wire, metodosDeRecarga('calor'));

        assert.ok(calor.llamadas.includes('puntosDeCalor'));
        assert.ok(! calor.llamadas.includes('puntosDeCobertura'));

        const cobertura = wireEspia();
        await pedirDatos(cobertura.wire, metodosDeRecarga('cobertura'));

        assert.ok(cobertura.llamadas.includes('puntosDeCobertura'));
        assert.ok(! cobertura.llamadas.includes('puntosDeCalor'));
    });

    it('el recorrido y sus eventos se piden sólo en la capa de recorrido', async () => {
        const { wire, llamadas } = wireEspia();
        await pedirDatos(wire, metodosDeRecarga('recorrido'));

        assert.ok(llamadas.includes('recorridoDelTurno'));
        assert.ok(llamadas.includes('eventosDelTurno'));
        assert.ok(! llamadas.includes('puntosDeCalor'));
    });

    it('una posición pide UNA sola cosa, los móviles, sea cual sea la capa', async () => {
        for (const capa of ['operativo', 'calor', 'cobertura', 'recorrido']) {
            const { wire, llamadas } = wireEspia();
            await pedirDatos(wire, metodosDeRecarga(capa, 'posicion'));

            assert.deepEqual(llamadas, ['patrullasDelMapa']);
        }
    });

    it('lo que no se pidió conserva lo que ya había', () => {
        const anteriores = datosRecargados({ patrullas: [{ id: 1 }], incidentes: [], calor: [], cobertura: [{ lat: 1, lng: 2, peso: 1 }], recorrido: [], eventos: [], enVivo: [], sinUbicar: [{ id: 9 }] });

        const datos = datosRecargados({ patrullas: [{ id: 2 }] }, anteriores);

        assert.deepEqual(datos.patrullas, [{ id: 2 }]);
        assert.equal(datos.cobertura, anteriores.cobertura);
        assert.equal(datos.sinUbicar, anteriores.sinUbicar);
        assert.deepEqual(Object.keys(datos).sort(), ['calor', 'cobertura', 'enVivo', 'eventos', 'incidentes', 'patrullas', 'recorrido', 'sinUbicar']);
    });
});

describe('una posición mueve el marcador sin ir al servidor', () => {
    const patrullas = [
        { id: 7, codigo: 'M-07', latitud: -34.05, longitud: -70.71, posicion_vieja: true, senal_label: 'Al día' },
        { id: 8, codigo: 'M-08', latitud: -34.06, longitud: -70.72, posicion_vieja: false, senal_label: 'Al día' },
    ];

    it('el móvil del evento cambia de lugar y los demás quedan intactos', () => {
        const resultado = conPosicion(patrullas, { turno_id: 7, latitud: -34.051, longitud: -70.711 });

        assert.equal(resultado.conocido, true);
        assert.notEqual(resultado.patrullas, patrullas);
        assert.deepEqual(resultado.patrullas[0], { id: 7, codigo: 'M-07', latitud: -34.051, longitud: -70.711, posicion_vieja: false, senal_label: 'Al día' });
        assert.equal(resultado.patrullas[1], patrullas[1]);
        assert.equal(patrullas[0].latitud, -34.05);
    });

    it('un móvil que el mapa no conoce, o un evento sin coordenadas, no inventa nada', () => {
        assert.deepEqual(conPosicion(patrullas, { turno_id: 99, latitud: -34.05, longitud: -70.71 }), { patrullas, conocido: false });
        assert.deepEqual(conPosicion(patrullas, { turno_id: 7, latitud: null, longitud: null }), { patrullas, conocido: false });
        assert.deepEqual(conPosicion(patrullas, { turno_id: null, latitud: -34.05, longitud: -70.71 }), { patrullas, conocido: false });
    });
});

describe('la recarga por posición va limitada', () => {
    it('veinte posiciones en diez segundos son dos recargas, y la última no se pierde', () => {
        let reloj = 0;
        let ejecuciones = 0;
        const programadas = [];

        const limitador = crearLimitador({
            cadaMs: RECARGA_POR_POSICION_CADA_MS,
            ejecutar: () => { ejecuciones += 1; },
            ahora: () => reloj,
            programar: (tarea, ms) => { programadas.push({ tarea, en: reloj + ms }); return programadas.length; },
            cancelar: () => {},
        });

        for (let i = 0; i < 20; i++) {
            reloj = i * 500;
            limitador.pedir();
        }

        // La primera en el acto; las otras diecinueve dejan UNA sola pendiente.
        assert.equal(ejecuciones, 1);
        assert.equal(programadas.length, 1);
        assert.equal(programadas[0].en, RECARGA_POR_POSICION_CADA_MS);

        reloj = RECARGA_POR_POSICION_CADA_MS;
        programadas[0].tarea();

        assert.equal(ejecuciones, 2);
    });

    it('pasado el plazo, la siguiente sale en el acto; y cancelar suelta la pendiente', () => {
        let reloj = 0;
        let ejecuciones = 0;
        const cancelados = [];

        const limitador = crearLimitador({
            cadaMs: 10_000,
            ejecutar: () => { ejecuciones += 1; },
            ahora: () => reloj,
            programar: () => 'reloj-1',
            cancelar: (id) => { cancelados.push(id); },
        });

        limitador.pedir();
        reloj = 10_001;
        limitador.pedir();

        assert.equal(ejecuciones, 2);

        reloj = 10_500;
        limitador.pedir();
        limitador.cancelar();

        assert.deepEqual(cancelados, ['reloj-1']);
        assert.equal(ejecuciones, 2);
    });
});
```

Verificación:
```
bash "$S/verificar.sh" posiciones-en-vivo 1 --rojo 'node --test tests/js/mapa-recarga.test.js'
bash "$S/verificar.sh" posiciones-en-vivo 1 'node --test tests/js/mapa-recarga.test.js tests/js/mapa-encuadre.test.js tests/js/mapa-marcador.test.js'
bash "$S/verificar.sh" posiciones-en-vivo 1 'npm run build'
```

Commit: `perf(mapa): el mapa del panel no recarga todo por posición y pide calor y cobertura sólo con su capa`

## Tarea 2

**El servidor no difunde lo que no cambió, agrupa la difusión por móvil con garantía de última posición y la saca por la cola `posiciones`.**

Archivos: `app/Models/Vehiculo.php`, `app/Support/Posiciones/DifusionDePosicion.php` (nuevo), `app/Jobs/DifundirPosicionPendiente.php` (nuevo), `app/Events/VehiculoActualizoPosicion.php`, `config/despacho.php`, `config/horizon.php`, `.env.example` (sólo la variable nueva, sin valor secreto), `tests/Feature/DifusionDePosicionTest.php` (nuevo), `tests/Feature/RastroDelLoteEnVivoTest.php`, `tests/Feature/HorizonConfiguradoTest.php`, `docs/DESPLIEGUE.md`, `CHANGELOG.md`.

Reglas:
1. **No difundir sin avance (corrección, sin interruptor).** `avanzarLaPosicionEnVivo()` devuelve `bool` (`false` donde hoy hace `return` en `Vehiculo.php:505-507`). `registrarRastro()` sale sin difundir cuando devuelve `false`. El rastro se sigue guardando SIEMPRE (el `upsert` va antes y no cambia). El orden candado → `upsert` → `ultima_*` y `tomarElCandadoDelMovil()` no se tocan.
2. **Antirrebote por móvil, apagado por defecto.** `config/despacho.php`: `'posicion_difusion_cada_s' => max(0, (int) env('DESPACHO_POSICION_DIFUSION_CADA_S', 0)),` con comentario. `0` = como hoy (una difusión por posición que avanza). No es un interruptor Pennant a propósito: el almacén de Pennant es la base (`config/pennant.php:24`) y costaría una consulta más por posición, justo lo que este plan recorta; dilo en el comentario.
3. `App\Support\Posiciones\DifusionDePosicion` (`final`, constante `COLA = 'posiciones'`), método `avisar(Vehiculo $vehiculo, ?Turno $turno): void`:
   - `$cada = (int) config('despacho.posicion_difusion_cada_s', 0)`.
   - Si `$cada <= 0` **o** `Cache::add("posicion:difundida:{$vehiculo->id}", 1, $cada)` es `true` → `VehiculoActualizoPosicion::dispatch($vehiculo, $turno)` y termina (borde inicial: la primera posición de una ráfaga sale en el acto).
   - Si no, y `Cache::add("posicion:pendiente:{$vehiculo->id}", 1, $cada * 2)` es `true` → `DifundirPosicionPendiente::dispatch($vehiculo->id, $turno?->id)->onQueue(self::COLA)->delay($cada)`. Las demás posiciones de la ventana no encolan nada: el trabajo diferido leerá la última.
   - Las llaves no llevan coordenadas ni datos de personas; nada de esto se escribe en logs.
4. `App\Jobs\DifundirPosicionPendiente` (`ShouldQueue`, traits `Dispatchable`, `InteractsWithQueue`, `Queueable`; `public int $tries = 1;`; constructor `public readonly int $vehiculoId, public readonly ?int $turnoId`). `handle()`:
   - `Cache::forget("posicion:pendiente:{$this->vehiculoId}")`.
   - Lee el móvil fresco (`Vehiculo::query()->find`); si no existe, termina.
   - Si `turnoId !== null`: lee el turno; si no existe o `! $turno->estado->estaAbierto()`, termina SIN difundir (una posición tras el cierre volvería a poner el móvil en la sala).
   - `Cache::put("posicion:difundida:{$this->vehiculoId}", 1, $cada)` si `$cada > 0`, y `VehiculoActualizoPosicion::dispatch($vehiculo, $turno)`.
   Así la ÚLTIMA posición de una ráfaga siempre se difunde, con un atraso máximo de `$cada` segundos más la cola. Si el trabajo se pierde, la llave «pendiente» vence sola (`2 × $cada`) y la posición siguiente lo vuelve a programar.
5. `Vehiculo::registrarRastro()`: el aviso pasa a `AvisoEnVivo::intentar(fn () => app(DifusionDePosicion::class)->avisar($this->refresh(), $turno), "posición del móvil {$this->codigo}")` (el `refresh()` se quita en la Tarea 5). Sigue saliendo después del commit, como hoy.
6. `VehiculoActualizoPosicion`: agregar `public function broadcastQueue(): string { return DifusionDePosicion::COLA; }` (Laravel lo lee en `BroadcastManager.php:208`) y corregir el comentario de `$tries` (ya no son 15-20 s). `broadcastOn()`, `broadcastAs()` y `broadcastWith()` no cambian.
7. **Horizon** (`config/horizon.php`): supervisor nuevo `posiciones` en `defaults` (`connection: redis`, `queue: ['posiciones']`, `balance: auto`, `autoScalingStrategy: time`, `minProcesses: 1`, `maxProcesses: 1`, `balanceMaxShift: 1`, `balanceCooldown: 3`, `maxTime: 3600`, `maxJobs: 0`, `memory: 128`, `tries: 1`, `timeout: 30`, `nice: 3`) y en `environments.production` y `environments.local` con `minProcesses: 1, maxProcesses: 1`. Para no pasar de los seis procesos que caben en el `worker` (`HorizonConfiguradoTest.php:130-141`) **`supervisor-1` de producción baja `maxProcesses` de 3 a 2** (uno para `avisos`, uno para `default`: con `balance: auto` cada cola tiene su propio grupo de procesos, y el tercero atendía sobre todo estas difusiones). `supervisor-1` sigue con `queue: ['avisos', 'default']`: no se le agrega nada. **No tocar** `docker-compose*.yml`, `docker/supervisord.conf` ni nada de un `worker-lento` (lo lleva otra rama).
8. Tests existentes que cambian, y sólo así:
   - `tests/Feature/RastroDelLoteEnVivoTest.php:201-206`: reemplazar el `assertDispatchedTimes(…, 1)` + `assertDispatched(…)` por `Event::assertNotDispatched(VehiculoActualizoPosicion::class);` con el comentario «un lote viejo no mueve nada en el tablero: no hay nada que difundir».
   - `tests/Feature/HorizonConfiguradoTest.php:130-141`: agregar `'posiciones'` a la lista que se suma y ajustar nombre y comentario («los cinco supervisores»). El tope `≤ 6` y el `896m` no cambian.
9. Documentación: sección corta «Difusión de posiciones» en `docs/DESPLIEGUE.md` (qué hace `DESPACHO_POSICION_DIFUSION_CADA_S`, valor sugerido 3, cómo volver atrás poniéndola en 0, que el supervisor `posiciones` debe aparecer en `/horizon` tras desplegar). `CHANGELOG.md` → «Cambiado», con «**Al desplegar:** Horizon debe reiniciarse con la configuración nueva o la cola `posiciones` queda sin atender y el mapa deja de moverse; no hay migraciones; variable opcional `DESPACHO_POSICION_DIFUSION_CADA_S` (nace en 0: sin antirrebote)».

Tests de aceptación — `tests/Feature/DifusionDePosicionTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Events\VehiculoActualizoPosicion;
use App\Jobs\DifundirPosicionPendiente;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Broadcasting\BroadcastEvent;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Bus;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Queue;
use Laravel\Horizon\ProvisioningPlan;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * LA DIFUSIÓN DE POSICIONES NO ES UNA POR PUNTO.
 *
 * La app reporta cada 25 m: en movimiento, un punto cada 2 a 5 s. Cada uno era
 * un trabajo en la cola `default` y un mensaje por pantalla abierta, también
 * cuando la posición no había avanzado. El contrato:
 *
 * - si «dónde está ahora» no se movió, no se difunde nada;
 * - con `despacho.posicion_difusion_cada_s` en N, por móvil sale una difusión
 *   en el acto y, si llegan más dentro de N segundos, UNA diferida que lleva la
 *   última posición guardada: nunca se pierde el final de una ráfaga;
 * - con 0 (por defecto) cada posición que avanza se difunde como siempre;
 * - la difusión viaja por la cola `posiciones`, con su proceso en Horizon.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->vehiculo = Vehiculo::factory()->create(['codigo' => 'M-07', 'ultima_lat' => null, 'ultima_lng' => null, 'ultima_actualizacion' => null]);
    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], $this->vehiculo, $this->operador);
    $this->turno->update(['iniciado_en' => now()->subHours(4)]);

    $this->latitudes = [-34.0671, -34.0672, -34.0673, -34.0674, -34.0675];
});

/** Manda las cinco posiciones seguidas, como una ráfaga de la app. */
function rafagaDePosiciones(object $caso): void
{
    Sanctum::actingAs($caso->patrullero, ['terreno']);

    foreach ($caso->latitudes as $latitud) {
        $caso->postJson('/api/patrullero/ubicacion', ['latitud' => $latitud, 'longitud' => -70.7271])->assertOk();
    }
}

it('un lote viejo que no mueve la posición en vivo no difunde nada', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);
    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])->assertOk();

    Event::fake([VehiculoActualizoPosicion::class]);

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [
        ['latitud' => -34.0800, 'longitud' => -70.7400, 'capturado_en' => now()->subMinutes(30)->toIso8601String()],
        ['latitud' => -34.0810, 'longitud' => -70.7410, 'capturado_en' => now()->subMinutes(20)->toIso8601String()],
    ]])->assertOk()->assertExactJson(['aceptados' => 2, 'rechazados' => 0]);

    Event::assertNotDispatched(VehiculoActualizoPosicion::class);
    expect($this->vehiculo->refresh()->ultima_lat)->toBe(-34.0672);
});

it('sin antirrebote (0, el valor por defecto) cada posición que avanza se difunde en el acto', function () {
    expect(config('despacho.posicion_difusion_cada_s'))->toBe(0);

    Event::fake([VehiculoActualizoPosicion::class]);
    Bus::fake([DifundirPosicionPendiente::class]);

    rafagaDePosiciones($this);

    Event::assertDispatchedTimes(VehiculoActualizoPosicion::class, 5);
    Bus::assertNotDispatched(DifundirPosicionPendiente::class);
});

it('con antirrebote, una ráfaga de cinco posiciones es UNA difusión en el acto y UN trabajo diferido', function () {
    config(['despacho.posicion_difusion_cada_s' => 3]);

    Event::fake([VehiculoActualizoPosicion::class]);
    Bus::fake([DifundirPosicionPendiente::class]);

    rafagaDePosiciones($this);

    Event::assertDispatchedTimes(VehiculoActualizoPosicion::class, 1);
    Bus::assertDispatchedTimes(DifundirPosicionPendiente::class, 1);
    Bus::assertDispatched(
        DifundirPosicionPendiente::class,
        fn (DifundirPosicionPendiente $trabajo): bool => $trabajo->vehiculoId === $this->vehiculo->id
            && $trabajo->turnoId === $this->turno->id
            && $trabajo->queue === 'posiciones'
            && $trabajo->delay === 3,
    );
});

it('el trabajo diferido difunde la ÚLTIMA posición guardada, no la que lo programó', function () {
    config(['despacho.posicion_difusion_cada_s' => 3]);

    Event::fake([VehiculoActualizoPosicion::class]);
    Bus::fake([DifundirPosicionPendiente::class]);

    rafagaDePosiciones($this);

    (new DifundirPosicionPendiente($this->vehiculo->id, $this->turno->id))->handle();

    Event::assertDispatchedTimes(VehiculoActualizoPosicion::class, 2);
    Event::assertDispatched(
        VehiculoActualizoPosicion::class,
        fn (VehiculoActualizoPosicion $evento): bool => $evento->vehiculo->ultima_lat === -34.0675
            && $evento->turno?->is($this->turno) === true,
    );
});

it('si el turno se cerró mientras esperaba, el diferido no devuelve el móvil a la sala', function () {
    config(['despacho.posicion_difusion_cada_s' => 3]);

    Event::fake([VehiculoActualizoPosicion::class]);
    Bus::fake([DifundirPosicionPendiente::class]);

    rafagaDePosiciones($this);
    $this->turno->cerrarPorVencimiento();

    (new DifundirPosicionPendiente($this->vehiculo->id, $this->turno->id))->handle();

    Event::assertDispatchedTimes(VehiculoActualizoPosicion::class, 1);
});

it('pasada la ventana, la posición siguiente vuelve a salir en el acto', function () {
    config(['despacho.posicion_difusion_cada_s' => 3]);

    Event::fake([VehiculoActualizoPosicion::class]);
    Bus::fake([DifundirPosicionPendiente::class]);
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0671, 'longitud' => -70.7271])->assertOk();

    $this->travel(4)->seconds();

    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])->assertOk();

    Event::assertDispatchedTimes(VehiculoActualizoPosicion::class, 2);
    Bus::assertNotDispatched(DifundirPosicionPendiente::class);
});

it('el antirrebote es por móvil: la ráfaga de uno no retiene la posición de otro', function () {
    config(['despacho.posicion_difusion_cada_s' => 3]);

    $otroPatrullero = User::factory()->create();
    $otroPatrullero->assignRole(Roles::PATRULLERO);
    $otroVehiculo = Vehiculo::factory()->create(['codigo' => 'M-08', 'ultima_lat' => null, 'ultima_lng' => null, 'ultima_actualizacion' => null]);
    $otroTurno = Turno::abrir([[$otroPatrullero, RolOcupante::Conductor]], $otroVehiculo, $this->operador);

    Event::fake([VehiculoActualizoPosicion::class]);
    Bus::fake([DifundirPosicionPendiente::class]);

    rafagaDePosiciones($this);
    $otroVehiculo->registrarPosicion(-34.0700, -70.7300, $otroTurno);

    Event::assertDispatchedTimes(VehiculoActualizoPosicion::class, 2);
    Event::assertDispatched(
        VehiculoActualizoPosicion::class,
        fn (VehiculoActualizoPosicion $evento): bool => $evento->vehiculo->is($otroVehiculo),
    );
});

it('la difusión de posición viaja por la cola posiciones, no por default', function () {
    Queue::fake();

    VehiculoActualizoPosicion::dispatch($this->vehiculo, $this->turno);

    Queue::assertPushedOn('posiciones', BroadcastEvent::class);
});

it('Horizon atiende la cola posiciones con un proceso propio', function (string $entorno) {
    $opciones = ProvisioningPlan::get('maestro')->optionsFor($entorno, 'posiciones');

    expect($opciones->connection)->toBe('redis')
        ->and($opciones->queue)->toBe('posiciones')
        ->and($opciones->minProcesses)->toBe(1)
        ->and($opciones->maxProcesses)->toBe(1);
})->with(['production', 'local']);

it('con el supervisor de posiciones, la suma sigue cabiendo en el worker y avisos no comparte cola con ellas', function () {
    $total = 0;

    foreach (['supervisor-1', 'posiciones', 'transcripcion', 'transcripcion-urgente', 'vision'] as $supervisor) {
        $total += ProvisioningPlan::get('maestro')->optionsFor('production', $supervisor)->maxProcesses;
    }

    expect($total)->toBeLessThanOrEqual(6)
        ->and(ProvisioningPlan::get('maestro')->optionsFor('production', 'supervisor-1')->queue)->toBe('avisos,default');
});
```

Comprobado con un prototipo (`scratchpad/proto-posiciones-en-vivo/php/MecanicaTest.php`): la mecánica `Cache::add` + `Bus::fake` (`$trabajo->queue`, `$trabajo->delay === 3`), `travel()` sobre el caché `array`, y que hoy `BroadcastEvent` cae en la cola `null`.

Verificación:
```
bash "$S/verificar.sh" posiciones-en-vivo 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DifusionDePosicionTest.php'
bash "$S/verificar.sh" posiciones-en-vivo 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DifusionDePosicionTest.php tests/Feature/RastroDelLoteEnVivoTest.php tests/Feature/RastroPorLotesTest.php tests/Feature/RastroConMarcaDeTiempoTest.php tests/Feature/RastroGpsTest.php tests/Feature/RastroSinDuplicadosTest.php tests/Feature/TiempoRealTest.php tests/Feature/EventosEnVivoDeUbicacionYTurnoTest.php'
bash "$S/verificar.sh" posiciones-en-vivo 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/HorizonConfiguradoTest.php tests/Feature/HorizonBajoLaPoliticaTest.php tests/Feature/MemoriaDelMaestroDeHorizonTest.php tests/Feature/ConfiguracionDeProduccionTest.php tests/Feature/ColaRedisSinEsperaDeSondeoTest.php tests/Feature/Auditoria/E2ColaDeAvisosDelCadTest.php tests/Feature/Auditoria/E1LimitesDeReverbTest.php tests/Feature/Consola/CanalDelMuroTest.php tests/Feature/Consola/TiempoRealDeLaSalaTest.php'
bash "$S/verificar.sh" posiciones-en-vivo 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia tests/Feature/RastroPorLotesConcurrenteTest.php'
bash "$S/verificar.sh" posiciones-en-vivo 2 './vendor/bin/phpstan analyse --memory-limit=2G'
```

Commit: `perf(posiciones): no se difunde lo que no avanzó, antirrebote por móvil con última posición garantizada y cola propia`

## Tarea 3

**La sala agrupa las posiciones y el mapa reescribe sólo la fuente de rastros, una vez.**

Archivos: `resources/js/consola/sala/buferDePosiciones.ts` (nuevo) y su test, `resources/js/consola/sala/store.ts`, `resources/js/consola/sala/useSalaEnVivo.ts`, `resources/js/consola/sala/useSalaEnVivo.test.tsx`, `resources/js/consola/components/sala/MapaVivo.tsx`, `resources/js/consola/components/sala/MapaVivo.rendimiento.test.tsx` (nuevo), `CHANGELOG.md`.

Reglas:
1. `buferDePosiciones.ts`:
   - `export const ATRASO_MAXIMO_DE_POSICION_MS = 1_000;` (documentado: es el atraso máximo que la sala agrega a una posición).
   - `export function crearBuferDePosiciones(entregar: (posiciones: PayloadPosicion[]) => void, atrasoMs = ATRASO_MAXIMO_DE_POSICION_MS)` devuelve `{ agregar(p), vaciar(), soltar() }`. Con el búfer en reposo, `agregar` entrega `[p]` EN EL ACTO y abre una ventana de `atrasoMs`; lo que llegue dentro se guarda quedándose con la última por móvil (clave `turno_id`, o `v:${id}` si no trae turno) y sale junto al cerrar la ventana (que abre otra sólo si entregó algo). `soltar()` cancela el temporizador y olvida lo pendiente.
2. `store.ts`: evento nuevo `{ tipo: 'patrulla/posiciones'; patrullas: PayloadPosicion[] }` cuyo caso aplica cada una con la misma lógica de `'patrulla/posicion'` (reduciendo sobre `reducir`) y produce UN solo cambio de estado. `'patrulla/posicion'` se conserva.
3. `useSalaEnVivo.ts:364`: el oyente de `.vehiculo.posicion` pasa a `bufer.agregar(p)`, con `const bufer = crearBuferDePosiciones((patrullas) => despachar({ tipo: 'patrulla/posiciones', patrullas }))` creado dentro del efecto y `bufer.soltar()` en su limpieza. **Ningún otro oyente cambia**: incidente, asignación, estado, ubicación, turno, cruce de límite, audio, notificaciones y presencia siguen despachando en el acto.
4. `MapaVivo.tsx` (el cambio completo está prototipado y probado contra los 47 tests existentes de `MapaVivo.test.tsx`: `scratchpad/proto-posiciones-en-vivo/MapaVivo.diff`, úsalo como guía, no lo copies a ciegas):
   - Constantes de módulo `SIN_RASTROS: Rastros = {}` y `SIN_MANCHA: PuntoConPeso[] = []` (los valores por defecto en línea crean un objeto nuevo en cada render).
   - Selector de texto con `recordar`, igual que `viejasDe`: `coloresDe(e)` = `turno_id:estado_despacho_para_mostrar` de cada patrulla unidos por coma. El rastro sólo depende de las patrullas por su color.
   - En el cuerpo del componente: `const { capa, seguido = null, soloSeguido = false, recorrido, rastros = SIN_RASTROS, mancha: puntosDeMancha = SIN_MANCHA } = capas;` y `const coloresDeRastros = useSala(coloresDe);`.
   - El efecto de marcadores (`:444-751`) deja de depender de `capas`: sus dependencias pasan a `[construido, listo, patrullas, incidentes, capa, seguido, soloSeguido, recorrido, viejas, vencidos, encuadre, zoomDeAgrupacion]` y se quita el `const { capa, … } = capas;` interno.
   - El efecto de capas (`:757-781`) se parte en cuatro: rastros (`fijarDatos(instancia, 'rastros', lineasDeRastros(rastros, patrullasActuales.current))`, dependencias `[listo, rastros, coloresDeRastros]`), recorrido (`[listo, recorrido]`), manchas (`[listo, capa, puntosDeMancha]`) y visibilidad de las cuatro capas (`[listo, capa]`).
5. Lo que el operador ve no cambia: mismos marcadores, mismo rastro, mismo deslizamiento. Lo único nuevo es que una posición puede tardar hasta 1 s más en dibujarse cuando llegan varias juntas (y el rastro toma, como mucho, un punto por móvil y por segundo). Sin cambios de marcado, foco, contraste ni teclado.
6. `CHANGELOG.md` → «Cambiado»: la sala agrupa las posiciones (atraso máximo 1 s) y el mapa ya no reescribe todas sus capas por cada una. «Al desplegar: nada».

Tests de aceptación.

`resources/js/consola/sala/buferDePosiciones.test.ts`:

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { ATRASO_MAXIMO_DE_POSICION_MS, crearBuferDePosiciones } from './buferDePosiciones';
import { despachar, leerEstado, restablecerParaPruebas, suscribir } from './store';
import type { PayloadPosicion } from './tipos';

const posicion = (turno: number, latitud: number): PayloadPosicion => ({
    id: turno, codigo: `M-0${turno}`, tipo: 'auto', tipo_label: 'Automóvil', estado: 'disponible', estado_label: 'Disponible',
    estado_despacho_para_mostrar: 'disponible', turno_id: turno, latitud, longitud: -70.71, actualizado_en: '2026-11-18T12:00:00Z',
});

beforeEach(() => {
    vi.useFakeTimers();
    restablecerParaPruebas();
});

afterEach(() => {
    vi.useRealTimers();
});

describe('el búfer de posiciones de la sala', () => {
    it('la primera posición entra en el acto; las que llegan dentro del segundo salen juntas, la última de cada móvil', () => {
        const entregas: PayloadPosicion[][] = [];
        const bufer = crearBuferDePosiciones((lote) => entregas.push(lote));

        bufer.agregar(posicion(7, -34.050));
        expect(entregas).toEqual([[posicion(7, -34.050)]]);

        bufer.agregar(posicion(7, -34.051));
        bufer.agregar(posicion(8, -34.060));
        bufer.agregar(posicion(7, -34.052));
        expect(entregas).toHaveLength(1);

        vi.advanceTimersByTime(ATRASO_MAXIMO_DE_POSICION_MS);

        expect(entregas).toHaveLength(2);
        expect(entregas[1]).toEqual([posicion(7, -34.052), posicion(8, -34.060)]);
    });

    it('treinta posiciones en tres segundos son a lo más cuatro entregas, y la última posición llega', () => {
        const entregas: PayloadPosicion[][] = [];
        const bufer = crearBuferDePosiciones((lote) => entregas.push(lote));

        for (let i = 0; i < 30; i++) {
            bufer.agregar(posicion(7, -34.05 - i / 1000));
            vi.advanceTimersByTime(100);
        }
        vi.advanceTimersByTime(ATRASO_MAXIMO_DE_POSICION_MS);

        expect(entregas.length).toBeLessThanOrEqual(4);
        expect(entregas.at(-1)!.at(-1)!.latitud).toBe(-34.05 - 29 / 1000);
    });

    it('en reposo no deja temporizadores vivos, y soltar() olvida lo pendiente', () => {
        const entregas: PayloadPosicion[][] = [];
        const bufer = crearBuferDePosiciones((lote) => entregas.push(lote));

        bufer.agregar(posicion(7, -34.050));
        vi.advanceTimersByTime(ATRASO_MAXIMO_DE_POSICION_MS);
        expect(vi.getTimerCount()).toBe(0);

        bufer.agregar(posicion(7, -34.051));
        bufer.agregar(posicion(7, -34.052));
        bufer.soltar();
        vi.advanceTimersByTime(ATRASO_MAXIMO_DE_POSICION_MS * 2);

        expect(entregas).toHaveLength(2);
        expect(vi.getTimerCount()).toBe(0);
    });
});

describe('un lote de posiciones en el store', () => {
    const sala = {
        incidentes: [],
        patrullas: [{ turno_id: 7, codigo: 'M-07', tipo: 'auto', tipo_label: 'Automóvil', estado_despacho: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', latitud: -34.05, longitud: -70.71, actualizado_en: null, incidente_id: null, en_panico: false }],
        umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 },
        centro: { lat: -34.07, lng: -70.75 },
        generado_en: 'x',
        umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {},
    };

    it('mueve todos los móviles del lote con UN solo aviso a los suscriptores', () => {
        despachar({ tipo: 'sala/cargar', sala });
        const avisos = vi.fn();
        const soltar = suscribir(avisos);

        despachar({ tipo: 'patrulla/posiciones', patrullas: [posicion(7, -34.052), posicion(8, -34.060)] });

        expect(avisos).toHaveBeenCalledTimes(1);
        expect(leerEstado().patrullas[7]?.latitud).toBe(-34.052);
        expect(leerEstado().patrullas[8]?.codigo).toBe('M-08');
        soltar();
    });

    it('un lote vacío no avisa a nadie', () => {
        despachar({ tipo: 'sala/cargar', sala });
        const avisos = vi.fn();
        const soltar = suscribir(avisos);

        despachar({ tipo: 'patrulla/posiciones', patrullas: [] });

        expect(avisos).not.toHaveBeenCalled();
        soltar();
    });
});
```

En `resources/js/consola/sala/useSalaEnVivo.test.tsx`, junto a «la posición de un móvil sigue moviendo el marcador del muro» (`:580-587`, mismo `describe`, mismo `SondaDelMuro`; ese test existente debe seguir pasando sin tocarlo):

```tsx
        it('una ráfaga de posiciones entra agrupada: la primera en el acto y el resto junto, a lo más un segundo después', async () => {
            servidor({ estado: 200 });
            render(<SondaDelMuro />);

            const posicion = (turno: number, latitud: number) => ({ id: turno, codigo: `M-0${turno}`, tipo: 'camioneta', tipo_label: 'Camioneta', estado: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', turno_id: turno, latitud, longitud: -70.73, actualizado_en: 'x' });

            act(() => {
                oyentes['.vehiculo.posicion']?.(posicion(4, -34.070));
                oyentes['.vehiculo.posicion']?.(posicion(4, -34.071));
                oyentes['.vehiculo.posicion']?.(posicion(5, -34.080));
                oyentes['.vehiculo.posicion']?.(posicion(4, -34.072));
            });

            // Sólo entró la primera: el resto espera su ventana.
            expect(leerEstado().patrullas[4]?.latitud).toBe(-34.070);
            expect(leerEstado().patrullas[5]).toBeUndefined();

            await avanzar(1_000);

            expect(leerEstado().patrullas[4]?.latitud).toBe(-34.072);
            expect(leerEstado().patrullas[5]?.latitud).toBe(-34.080);
        });

        it('un turno que cambia no espera al búfer de posiciones', () => {
            servidor({ estado: 200 });
            render(<SondaDelMuro />);

            act(() => {
                oyentes['.vehiculo.posicion']?.({ id: 3, codigo: 'M-03', tipo: 'camioneta', tipo_label: 'Camioneta', estado: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', turno_id: 4, latitud: -34.07, longitud: -70.73, actualizado_en: 'x' });
            });
            expect(leerEstado().patrullas[4]?.codigo).toBe('M-03');

            act(() => oyentes['.turno.actualizado']?.({ turno_id: 4, abierto: false }));

            expect(leerEstado().patrullas[4]).toBeUndefined();
        });
```

(Si `PayloadTurnoActualizado` exige más campos que `turno_id` y `abierto`, completa el objeto con los que declare `tipos.ts`; el reductor sólo mira esos dos para el cierre: `store.ts`, caso `'turno/actualizado'`.)

`resources/js/consola/components/sala/MapaVivo.rendimiento.test.tsx` (archivo completo; hoy sus dos casos fallan -medido: 4 `setData` en cada uno- y con el cambio prototipado pasan). Los espías: `datosFijados` anota cada `setData` por fuente y `pasadasDeMarcadores` cuenta un `setOffset` por móvil visible y por pasada del efecto de marcadores.

```tsx
import { act, render } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import { MapaVivo, type CapasDelMapa } from './MapaVivo';

/** Cada `setData` que recibe el mapa, por fuente, y cada pasada de marcadores (un `setOffset` por móvil visible). */
const datosFijados: string[] = [];
let pasadasDeMarcadores = 0;
const fuentes = new Set<string>();

class ResizeObserverDePrueba {
    observe() {}
    unobserve() {}
    disconnect() {}
}
vi.stubGlobal('ResizeObserver', ResizeObserverDePrueba);

async function avanzar(): Promise<void> {
    await act(async () => {
        for (let vez = 0; vez < 3; vez += 1) {
            await Promise.resolve();
            await new Promise((resolver) => setTimeout(resolver, 0));
        }
    });
}

vi.mock('maplibre-gl', () => ({
    Map: class {
        lienzo = document.createElement('canvas');
        constructor(public opciones: { container?: HTMLElement }) { opciones.container?.appendChild(this.lienzo); }
        getCanvas() { return this.lienzo; }
        addControl() { return this; }
        on(evento: string, cb: () => void) { if (evento === 'load') { cb(); } return this; }
        remove() {}
        easeTo() {}
        resize() {}
        fitBounds() { return this; }
        addSource(id: string) { fuentes.add(id); return this; }
        getSource(id: string) { return fuentes.has(id) ? { setData: () => { datosFijados.push(id); } } : undefined; }
        addLayer() { return this; }
        getLayer() { return {}; }
        setLayoutProperty() { return this; }
        flyTo() { return this; }
        getZoom() { return 14; }
        getContainer() { return document.createElement('div'); }
        panBy() { return this; }
    },
    NavigationControl: class {},
    Popup: class {
        setLngLat() { return this; }
        setDOMContent() { return this; }
        addTo() { return this; }
        on() { return this; }
        getElement() { return document.createElement('div'); }
        remove() { return this; }
    },
    Marker: class {
        setLngLat() { return this; }
        setOffset() { pasadasDeMarcadores += 1; return this; }
        addTo() { return this; }
        remove() {}
    },
    setWorkerUrl: () => {},
}));

vi.mock('maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url', () => ({ default: '/maplibre-gl-worker.js' }));
vi.mock('maplibre-gl/dist/maplibre-gl.css', () => ({}));

const sala = {
    incidentes: [],
    patrullas: [{ turno_id: 7, codigo: 'M-07', tipo: 'auto', tipo_label: 'Automóvil', estado_despacho: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', latitud: -34.05, longitud: -70.71, actualizado_en: null, incidente_id: null, en_panico: false }],
    umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 },
    centro: { lat: -34.07, lng: -70.75 },
    generado_en: 'x',
    umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {},
};

const posicion = (latitud: number) => ({ id: 1, codigo: 'M-07', tipo: 'auto', tipo_label: 'Automóvil', estado: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', turno_id: 7, latitud, longitud: -70.712, actualizado_en: '2026-09-23T12:00:05Z' });

beforeEach(() => {
    restablecerParaPruebas();
    datosFijados.length = 0;
    pasadasDeMarcadores = 0;
    fuentes.clear();
    document.body.innerHTML = '';
});

describe('MapaVivo: lo que cuesta una posición', () => {
    it('una posición sin rastro nuevo no reescribe ninguna fuente GeoJSON y recorre los marcadores una sola vez', async () => {
        const capas: CapasDelMapa = { capa: 'vivo', rastros: { 7: [{ lat: -34.04, lng: -70.70, ts: 1 }, { lat: -34.05, lng: -70.71, ts: 2 }] } };
        despachar({ tipo: 'sala/cargar', sala } as never);
        render(<MapaVivo capas={capas} />);
        await avanzar();
        datosFijados.length = 0;
        pasadasDeMarcadores = 0;

        act(() => despachar({ tipo: 'patrulla/posicion', patrulla: posicion(-34.052) } as never));

        expect(datosFijados).toEqual([]);
        expect(pasadasDeMarcadores).toBe(1);
    });

    it('un rastro nuevo reescribe sólo la fuente de rastros, una vez, y no vuelve a recorrer los marcadores', async () => {
        const rastro = [{ lat: -34.04, lng: -70.70, ts: 1 }, { lat: -34.05, lng: -70.71, ts: 2 }];
        despachar({ tipo: 'sala/cargar', sala } as never);
        const vista = render(<MapaVivo capas={{ capa: 'vivo', rastros: { 7: rastro } }} />);
        await avanzar();
        datosFijados.length = 0;
        pasadasDeMarcadores = 0;

        vista.rerender(<MapaVivo capas={{ capa: 'vivo', rastros: { 7: [...rastro, { lat: -34.052, lng: -70.712, ts: 3 }] } }} />);

        expect(datosFijados).toEqual(['rastros']);
        expect(pasadasDeMarcadores).toBe(0);
    });
});
```

Verificación:
```
bash "$S/verificar.sh" posiciones-en-vivo 3 --rojo 'npx vitest run resources/js/consola/sala/buferDePosiciones.test.ts resources/js/consola/components/sala/MapaVivo.rendimiento.test.tsx'
bash "$S/verificar.sh" posiciones-en-vivo 3 'npx vitest run resources/js/consola/sala resources/js/consola/components/sala'
bash "$S/verificar.sh" posiciones-en-vivo 3 'npx tsc --noEmit'
```

Commit: `perf(sala): las posiciones entran agrupadas y el mapa reescribe sólo la fuente de rastros`

## Tarea 4

**Los tres topes aguantan la tasa real: el recorrido cubre el turno entero, cada móvil conserva su rastro reciente y los kilómetros no cargan el rastro en memoria.**

Archivos: `app/Support/Mapa/DatosDelMapa.php`, `app/Models/Turno.php`, `app/Services/Flota/DistanciaRecorrida.php`, `tests/Feature/TopesDelRastroTest.php` (nuevo), `CHANGELOG.md`.

Reglas:
1. `DatosDelMapa::recorrido(int $turnoId)`: misma forma de salida (`lat`, `lng`, `hora`, `ts`, en orden). Si el turno tiene hasta `MAXIMO_DE_PUNTOS`, igual que hoy. Si tiene más, **submuestrea**: `$paso = (int) ceil($total / self::MAXIMO_DE_PUNTOS)` y devuelve uno de cada `$paso` puntos MÁS el último, así la línea llega hasta el final del turno. Consulta validada en MariaDB 11 (devuelve 1.251 filas para 2.500 puntos con paso 2):
   ```sql
   select latitud, longitud, registrado_en from (
       select latitud, longitud, registrado_en, row_number() over (order by registrado_en, id) as n
       from posiciones_vehiculo where turno_id = ?
   ) as numeradas where mod(n - 1, ?) = 0 or n = ? order by n
   ```
   con `[$turnoId, $paso, $total]`. Impleméntala con el constructor de consultas o con `DB::select`, pero `hora` y `ts` deben salir con la misma zona horaria que hoy (el test lo comprueba).
2. `DatosDelMapa::pasoDelRecorrido(int $turnoId): int` (público): 1 si el recorrido va completo, `$paso` si se resumió. Es el dato para avisar en pantalla; el texto en el panel y en la sala queda fuera de alcance (ver abajo).
3. `DatosDelMapa::rastrosEnVivo(int $minutos = 30)`: constante nueva `MAXIMO_POR_RASTRO = 600`. Por cada turno abierto, sus `MAXIMO_POR_RASTRO` puntos MÁS RECIENTES dentro de la ventana (`orderByDesc('registrado_en')->orderByDesc('id')->limit(...)`, una consulta por turno abierto: usa el índice `(turno_id, registrado_en)`), devueltos en orden ascendente. Un turno sin puntos en la ventana no aparece. Se elimina el `limit(self::MAXIMO_DE_PUNTOS * 4)` global. Sin auditoría por consulta, como hoy.
4. `Turno::kilometrosEstimadosPorGps()`: las dos guardas iniciales no cambian. Si `$this->posiciones()->count() < 2` devuelve `null`. La distancia se calcula recorriendo `$this->posiciones()->toBase()->select(['id', 'latitud', 'longitud'])->orderBy('registrado_en')->orderBy('id')->lazy(1000)` (medido: 2.500 puntos = 3 consultas con `limit 1000`). `DistanciaRecorrida::entre()` pasa a aceptar `iterable` (hoy `Collection`); su cuerpo no cambia y sus tests existentes siguen pasando.
5. Actualizar los comentarios que dicen «cada 15-20 s» en `DatosDelMapa.php`.
6. `CHANGELOG.md` → «Corregido»: el recorrido de un turno largo ya no se corta a los 1.500 puntos (se resume y llega hasta el final), el rastro en vivo de la sala no pierde los móviles que reportaron al final y el kilometraje estimado por GPS no carga el rastro completo en memoria. «Al desplegar: nada».

Tests de aceptación — `tests/Feature/TopesDelRastroTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Mapa\DatosDelMapa;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

/*
 * LOS TOPES DEL RASTRO, CON LA TASA REAL.
 *
 * La app reporta cada 25 m (un punto cada 2 a 5 s en movimiento), no cada
 * 15-20 s. Con esa tasa, el recorrido de un turno se cortaba a los 75 minutos
 * sin avisar, el rastro en vivo se quedaba con los puntos más viejos de toda la
 * flota y el kilometraje por GPS traía el turno entero a memoria.
 */

/** Un turno abierto con su móvil. */
function turnoAbiertoParaTopes(string $codigo): Turno
{
    $persona = User::factory()->create();
    $vehiculo = Vehiculo::factory()->create(['codigo' => $codigo]);

    return Turno::abrir([[$persona, RolOcupante::Conductor]], $vehiculo, $persona);
}

/**
 * Inserta `$cuantos` posiciones del turno, una cada `$cadaS` segundos desde
 * `$desde`, avanzando hacia el sur (~1,1 m por punto).
 */
function sembrarRastroDelTurno(Turno $turno, int $cuantos, Carbon $desde, float $cadaS): void
{
    $vehiculoId = $turno->tramos()->value('vehiculo_id');
    $filas = [];

    for ($i = 0; $i < $cuantos; $i++) {
        $filas[] = [
            'vehiculo_id' => $vehiculoId,
            'turno_id' => $turno->id,
            'latitud' => round(-34.0600 - $i / 100000, 7),
            'longitud' => -70.7290,
            'registrado_en' => $desde->copy()->addSeconds((int) floor($i * $cadaS)),
            'created_at' => now(),
            'updated_at' => now(),
        ];
    }

    foreach (array_chunk($filas, 500) as $tanda) {
        DB::table('posiciones_vehiculo')->insert($tanda);
    }
}

it('el recorrido de un turno largo llega hasta el final en vez de cortarse a los 1.500 puntos', function () {
    $turno = turnoAbiertoParaTopes('M-01');
    $inicio = now()->subHours(5)->startOfSecond();

    sembrarRastroDelTurno($turno, 4000, $inicio, 3);

    $puntos = app(DatosDelMapa::class)->recorrido($turno->id);
    $ultimo = $puntos[count($puntos) - 1];

    expect(count($puntos))->toBeLessThanOrEqual(DatosDelMapa::MAXIMO_DE_PUNTOS)
        ->and(count($puntos))->toBeGreaterThan(1000)
        ->and($puntos[0]['ts'])->toBe($inicio->getTimestamp())
        ->and($puntos[0]['hora'])->toBe($inicio->format('H:i'))
        ->and($puntos[0]['lat'])->toBe(-34.06)
        ->and($ultimo['ts'])->toBe($inicio->copy()->addSeconds(3999 * 3)->getTimestamp())
        ->and($ultimo['lat'])->toBe(round(-34.0600 - 3999 / 100000, 7));

    // En orden: ningún punto retrocede en el tiempo.
    $horas = array_column($puntos, 'ts');
    $ordenadas = $horas;
    sort($ordenadas);

    expect($horas)->toBe($ordenadas)
        ->and(app(DatosDelMapa::class)->pasoDelRecorrido($turno->id))->toBe(3);
});

it('un recorrido corto sale completo y sin resumir', function () {
    $turno = turnoAbiertoParaTopes('M-01');

    sembrarRastroDelTurno($turno, 10, now()->subHour()->startOfSecond(), 3);

    expect(app(DatosDelMapa::class)->recorrido($turno->id))->toHaveCount(10)
        ->and(app(DatosDelMapa::class)->pasoDelRecorrido($turno->id))->toBe(1);
});

it('el rastro en vivo conserva lo más reciente de CADA móvil, también con uno que reporta muchísimo', function () {
    $ruidoso = turnoAbiertoParaTopes('M-01');
    $callado = turnoAbiertoParaTopes('M-02');

    // 7.000 puntos en 24 minutos, todos anteriores a los del otro móvil.
    $desdeRuidoso = now()->subMinutes(29)->startOfSecond();
    sembrarRastroDelTurno($ruidoso, 7000, $desdeRuidoso, 0.2);
    sembrarRastroDelTurno($callado, 5, now()->subMinutes(2)->startOfSecond(), 10);

    $rastros = app(DatosDelMapa::class)->rastrosEnVivo();

    expect($rastros)->toHaveKeys([$ruidoso->id, $callado->id])
        ->and($rastros[$callado->id])->toHaveCount(5)
        ->and($rastros[$ruidoso->id])->toHaveCount(DatosDelMapa::MAXIMO_POR_RASTRO);

    $delRuidoso = $rastros[$ruidoso->id];

    // Los 600 MÁS RECIENTES, en orden ascendente: el último es el punto 6.999.
    expect($delRuidoso[DatosDelMapa::MAXIMO_POR_RASTRO - 1]['lat'])->toBe(round(-34.0600 - 6999 / 100000, 7))
        ->and($delRuidoso[0]['lat'])->toBe(round(-34.0600 - 6400 / 100000, 7))
        ->and($delRuidoso[0]['ts'])->toBeLessThanOrEqual($delRuidoso[1]['ts']);
});

it('un turno sin puntos dentro de la ventana no trae rastro en vivo', function () {
    $viejo = turnoAbiertoParaTopes('M-01');
    sembrarRastroDelTurno($viejo, 5, now()->subHours(2)->startOfSecond(), 10);

    expect(app(DatosDelMapa::class)->rastrosEnVivo())->toBe([]);
});

it('el kilometraje por GPS recorre el rastro por tandas, sin traerlo entero a memoria', function () {
    $operador = User::factory()->create();
    $vehiculo = Vehiculo::factory()->create();
    $turno = Turno::abrir([[$operador, RolOcupante::Conductor]], $vehiculo, $operador);

    sembrarRastroDelTurno($turno, 2500, now()->subHours(3)->startOfSecond(), 3);
    $turno->cerrarPorVencimiento();
    $turno = $turno->fresh();

    $sentencias = [];
    DB::listen(function ($consulta) use (&$sentencias): void {
        $sentencias[] = $consulta->sql;
    });

    $kilometros = $turno->kilometrosEstimadosPorGps();

    $lecturas = collect($sentencias)
        ->filter(fn (string $sql): bool => str_contains($sql, 'posiciones_vehiculo') && str_contains($sql, 'latitud'));

    // 2.499 tramos de ~1,11 m.
    expect($kilometros)->toBeGreaterThan(2.6)->toBeLessThan(2.9)
        ->and($lecturas->count())->toBeGreaterThanOrEqual(3)
        ->and($lecturas->every(fn (string $sql): bool => str_contains($sql, 'limit 1000')))->toBeTrue();
});
```

Comprobado con el prototipo: la inserción en bloque con esas columnas, `lazy(1000)` (3 consultas con `limit 1000 offset …`), la consulta de los 600 más recientes y el submuestreo con `row_number()`.

Verificación:
```
bash "$S/verificar.sh" posiciones-en-vivo 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TopesDelRastroTest.php'
bash "$S/verificar.sh" posiciones-en-vivo 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TopesDelRastroTest.php tests/Feature/KilometrajePorGpsTest.php tests/Feature/RecorridoConDesempateEstableTest.php tests/Feature/Consola/MapaDeLaSalaTest.php tests/Feature/Consola/PermisosDeLaConsolaTest.php'
bash "$S/verificar.sh" posiciones-en-vivo 4 './vendor/bin/phpstan analyse --memory-limit=2G'
```

Commit: `fix(rastro): el recorrido no se corta, cada móvil conserva su rastro reciente y el kilometraje por GPS va por tandas`

## Tarea 5

**Menos consultas por posición, sólo lo seguro: el conductor sin cargar a la persona, sin relectura del móvil y `last_used_at` con resolución de un minuto.**

Archivos: `app/Models/Turno.php`, `app/Models/Vehiculo.php`, `config/sanctum.php`, `app/Support/Acceso/UltimoUsoDelToken.php` (nuevo), `app/Providers/AppServiceProvider.php`, `tests/Feature/ConsultasPorPosicionTest.php` (nuevo), `CHANGELOG.md`.

Reglas:
1. `Turno::conductorId(): ?int`: `$this->ocupantes()->where('rol', RolOcupante::Conductor)->value('user_id')` (convertido a `int` o `null`). `Turno::conductor()` no cambia. En `Vehiculo::registrarRastro()` (`Vehiculo.php:394`): `$conductorId = $turno?->conductorId();`. Una consulta en vez de dos, mismo dato guardado.
2. `Vehiculo::registrarRastro()`: quitar el `->refresh()` del aviso (`Vehiculo.php:441`): `avanzarLaPosicionEnVivo()` ya deja el modelo en memoria igual que la base (`:511`) y desde la Tarea 2 sólo se llega ahí cuando avanzó. El evento viaja con `SerializesModels`: en la cola se vuelve a leer de la base.
3. **No se toca** el candado (`tomarElCandadoDelMovil()`), el `upsert`, el `UPDATE` condicional, la lectura de la posición anterior (`Vehiculo.php:489`), `DB::transaction(..., INTENTOS_DE_CONCURRENCIA)` del controlador ni `SoloPatrulleroConTurno`. Fundir la lectura anterior con el candado ahorraría una consulta más, pero es el código con historial de errores de concurrencia: queda fuera.
4. `last_used_at` por minuto:
   - `config/sanctum.php`: `'last_used_at' => false,` con comentario (Sanctum deja de escribirlo en cada petición; lo escribe `UltimoUsoDelToken`).
   - `App\Support\Acceso\UltimoUsoDelToken` con `public const int RESOLUCION_S = 60;` y `public static function registrar(): void` que hace `Event::listen(TokenAuthenticated::class, …)`: si `$token->last_used_at === null` o es anterior a `now()->subSeconds(self::RESOLUCION_S)`, `forceFill(['last_used_at' => now()])->save()`, conservando el estado «hubo escrituras» de la conexión igual que `Laravel\Sanctum\Guard::updateLastUsedAt()` (`hasModifiedRecords()` / `setRecordModificationState()`). Se llama desde `AppServiceProvider::boot()`.
   - La revocación no depende de este campo (se borra la fila; el test de abajo lo fija). `last_used_at` sigue sirviendo para «uso reciente» con un error máximo de 60 s; anótalo en el comentario.
5. `CHANGELOG.md` → «Cambiado»: cada posición cuesta tres consultas menos y `last_used_at` de los tokens se actualiza como mucho una vez por minuto. «Al desplegar: nada».

Tests de aceptación — `tests/Feature/ConsultasPorPosicionTest.php`:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\PosicionVehiculo;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

/*
 * LO QUE CUESTA UNA POSICIÓN, EN CONSULTAS.
 *
 * Medido el 18-nov-2026 con un token real y la cola en `sync`: 18 sentencias
 * por punto. Tres sobraban sin tocar la concurrencia: cargar a la persona que
 * conduce para usar sólo su id, releer el móvil recién escrito, y escribir
 * `last_used_at` en cada petición.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->vehiculo = Vehiculo::factory()->create(['codigo' => 'M-07', 'ultima_lat' => null, 'ultima_lng' => null, 'ultima_actualizacion' => null]);
    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], $this->vehiculo, $this->operador);

    $this->token = $this->patrullero->createToken('app-terreno', ['terreno']);
});

/**
 * Manda un punto con el token real y devuelve las sentencias que costó.
 *
 * @return list<string>
 */
function sentenciasDeUnPunto(object $caso, float $latitud, int $estadoEsperado = 200): array
{
    // Cada petición resuelve el token de nuevo, como en producción.
    app('auth')->forgetGuards();

    // Cada llamada cuenta en SU lista: los oyentes de llamadas anteriores
    // siguen vivos, pero escriben en listas que ya nadie lee.
    $sentencias = [];
    DB::listen(function ($consulta) use (&$sentencias): void {
        $sentencias[] = $consulta->sql;
    });

    $caso->withToken($caso->token->plainTextToken)
        ->postJson('/api/patrullero/ubicacion', ['latitud' => $latitud, 'longitud' => -70.7271])
        ->assertStatus($estadoEsperado);

    return $sentencias;
}

it('un punto dentro del mismo minuto cuesta a lo más 15 sentencias (eran 18)', function () {
    sentenciasDeUnPunto($this, -34.0672);

    $this->travel(20)->seconds();
    $sentencias = sentenciasDeUnPunto($this, -34.0680);

    expect(count($sentencias))->toBeLessThanOrEqual(15);
});

it('no carga a la persona que conduce ni relee el móvil recién escrito', function () {
    sentenciasDeUnPunto($this, -34.0672);

    $this->travel(20)->seconds();
    $sentencias = collect(sentenciasDeUnPunto($this, -34.0680));

    // `users` se lee una vez: la del token. Antes eran dos (la del conductor).
    expect($sentencias->filter(fn (string $sql): bool => str_starts_with($sql, 'select * from `users`'))->count())->toBe(1)
        // El `refresh()` del modelo, que se distingue por no calificar la columna.
        ->and($sentencias->contains('select * from `vehiculos` where `id` = ? limit 1'))->toBeFalse();

    // Y el dato guardado es el mismo: el punto queda a nombre de quien conduce.
    expect((int) PosicionVehiculo::query()->latest('id')->value('user_id'))->toBe($this->patrullero->id);
});

it('last_used_at se escribe la primera vez y después como mucho una vez por minuto', function () {
    $escrituras = fn (array $sentencias): int => collect($sentencias)
        ->filter(fn (string $sql): bool => str_starts_with($sql, 'update `personal_access_tokens`'))
        ->count();

    $primera = $escrituras(sentenciasDeUnPunto($this, -34.0672));
    $usadoEn = $this->token->accessToken->fresh()->last_used_at;

    $this->travel(20)->seconds();
    $segunda = $escrituras(sentenciasDeUnPunto($this, -34.0680));

    $this->travel(61)->seconds();
    $tercera = $escrituras(sentenciasDeUnPunto($this, -34.0690));

    expect([$primera, $segunda, $tercera])->toBe([1, 0, 1])
        ->and($usadoEn)->not->toBeNull()
        ->and($this->token->accessToken->fresh()->last_used_at->greaterThan($usadoEn))->toBeTrue();
});

it('un token revocado deja de servir en la petición siguiente, se haya anotado su uso o no', function () {
    sentenciasDeUnPunto($this, -34.0672);

    $this->token->accessToken->delete();

    sentenciasDeUnPunto($this, -34.0680, 401);

    expect(PosicionVehiculo::query()->count())->toBe(1);
});
```

Comprobado con el prototipo: las 18 sentencias de hoy (lista completa en el diagnóstico), `app('auth')->forgetGuards()` + `withToken()` entre peticiones, y el patrón `[1, 0, 1]` con `sanctum.last_used_at = false` y el oyente de `TokenAuthenticated`.

Verificación:
```
bash "$S/verificar.sh" posiciones-en-vivo 5 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ConsultasPorPosicionTest.php'
bash "$S/verificar.sh" posiciones-en-vivo 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ConsultasPorPosicionTest.php tests/Feature/DifusionDePosicionTest.php tests/Feature/RastroDelLoteEnVivoTest.php tests/Feature/RastroPorLotesTest.php tests/Feature/RastroGpsTest.php tests/Feature/BateriaDeLaPosicionTest.php tests/Feature/BateriaEnLaUbicacionTest.php'
bash "$S/verificar.sh" posiciones-en-vivo 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CaducidadDeTokensTest.php tests/Feature/VidaDelTokenDeTerrenoTest.php tests/Feature/RevocarTokensDeTerrenoTest.php tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php tests/Feature/TokenAppTerrenoTest.php tests/Feature/AbilidadesTokenTerrenoTest.php tests/Feature/CupoDeTerrenoSinTurnoTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php'
bash "$S/verificar.sh" posiciones-en-vivo 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia tests/Feature/RastroPorLotesConcurrenteTest.php'
bash "$S/verificar.sh" posiciones-en-vivo 5 './vendor/bin/phpstan analyse --memory-limit=2G'
```

Commit: `perf(terreno): tres consultas menos por posición y last_used_at con resolución de un minuto`

## Tarea final

```
bash "$S/verificar.sh" posiciones-en-vivo final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" posiciones-en-vivo final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" posiciones-en-vivo final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia tests/Feature/RastroPorLotesConcurrenteTest.php'
bash "$S/verificar.sh" posiciones-en-vivo final 'npm run test:js'
bash "$S/verificar.sh" posiciones-en-vivo final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" posiciones-en-vivo final 'npx tsc --noEmit'
bash "$S/verificar.sh" posiciones-en-vivo final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" posiciones-en-vivo final './vendor/bin/pint --test'
bash "$S/verificar.sh" posiciones-en-vivo final 'red-team-fuzzer .'
bash "$S/verificar.sh" posiciones-en-vivo final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" posiciones-en-vivo final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" preparar'
bash "$S/verificar.sh" posiciones-en-vivo final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" probar e2e/tests/consola-sala.spec.ts e2e/tests/consola-mapa-marcadores.spec.ts e2e/tests/consola-sala-recorrido.spec.ts e2e/tests/mapa-recursos.spec.ts e2e/tests/panel-spa.spec.ts'
bash "$S/verificar.sh" posiciones-en-vivo final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" bajar'
```

Si algún test existente fuera de los nombrados en las tareas falla por contar difusiones de posición, por la lista de supervisores de Horizon o por las llamadas del mapa del panel, corrígelo en la tarea que lo causó, explicando en el commit qué contrato cambió; no relajes aserciones que no tengan que ver.

## Fuera de alcance

- **La app de terreno** (`resources/app-terreno/`): va en el plan `posiciones-por-lote` y en el APK siguiente. Nada de este plan exige APK nuevo.
- **Quitar el índice heredado `(patrulla_id, registrado_en)`.** Sostiene la llave foránea `patrulla_id → patrullas`; MariaDB rechaza el `DROP INDEX` (error 1553, medido). Requiere quitar antes la llave y decidir el destino de la columna `patrulla_id`: no es aditivo. Decisión de César.
- **Encender el antirrebote en producción.** Nace en 0. Hay que definir `DESPACHO_POSICION_DIFUSION_CADA_S` en el repositorio de secretos (sugerido: 3) y reiniciar `app` y `worker`. Decisión y acción de César.
- **El aviso en pantalla «recorrido resumido: 1 de cada N posiciones»** en el panel y en la sala. El dato queda disponible (`DatosDelMapa::pasoDelRecorrido()`); mostrarlo en la sala exige cambiar `RecorridoData` y regenerar los tipos TypeScript, y en el panel una llamada Livewire más y texto nuevo.
- **Fundir la lectura de la posición anterior con el candado del móvil** y **quitar las relaciones del turno antes de serializar el evento** (ahorrarían una consulta en la petición y dos en la cola): tocan el código de concurrencia y el contrato del evento.
- **Recortar `SoloPatrulleroConTurno`** (3 consultas) y la carga de roles: sirven a toda la API de terreno.
- **Que un solo teléfono por turno reporte posición.** Hoy reportan todos los que tengan sesión en el turno (`arranque-nativo.ts:213-241`); elegir cuál exige un dato nuevo del servidor y una regla de relevo. Ver el plan `posiciones-por-lote`, «Fuera de alcance».
- **`docker-compose*.yml`, `docker/supervisord.conf` y el `worker-lento`**: los lleva otra rama. Este plan sólo agrega el supervisor `posiciones` y baja `supervisor-1` de 3 a 2 procesos en producción.
- **Los comentarios «cada 15-20 s» de `docs/ALERTAS-TECNICAS.md` y sus umbrales** («móvil callado» a 10 minutos): no dependen de la tasa por punto.
- **`rastro()` de la reproducción de un incidente** (`recorridoDelIncidente()`): ya avisa cuando trunca.

PLAN_LISTO
