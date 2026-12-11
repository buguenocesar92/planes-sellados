# Plan

Que la consola de la central (sala, muro y su backend) deje de redibujar y de consultar lo que no cambió: una reconciliación igual no toca la pantalla, el reloj de 1 s y el GPS no redibujan las listas ni el televisor, y el estado de la sala no paga una ráfaga de consultas por cada incidente en cola. Cuatro tareas; complementa (no repite) el plan aprobado `posiciones-en-vivo`.

## Diagnóstico

Leído en `39b2d20e` (= `develop`, en producción). «Medido» = Vitest con contadores (`<Profiler onRender>` o espía del botón «Ficha» de cada tarjeta) contra el código de `39b2d20e`, en un prototipo fuera del repo (`scratchpad/proto-rendimiento-consola/`). Las cifras de bundle salen del `public/build/manifest.json` ya construido (gzip -9 calculado sobre los archivos).

**1. Carga inicial: NO es el problema.**
- JS estático por ruta (cierre de imports del manifest, gzip): `/consola/sala` 568 KB / **186 KB**; muro 467 KB / **154 KB**; `/consola/sala/mapa` 478 KB / 157 KB; eventos 425 KB / 138 KB. De eso, `react-dom` 69 KB y `@inertiajs/react` 40 KB gzip. El trozo propio de la sala (`Sala-*.js`) son 157 KB / 50 KB.
- MapLibre (1.059 KB / **284 KB** gzip) ya va en trozo diferido: `Sala.tsx:52` hace `lazy()` de `MapaDeLaSala`, y `MapaVivo.tsx:347` lo importa dinámico; `useMapaDiferido.ts` lo monta de inmediato sólo en ≥ 1280 px (donde el mapa está a la vista) y en móvil al verse o a los 4 s. Echo y Pusher (21 KB gzip) también son dinámicos (`useSalaEnVivo`).
- Props: `HandleInertiaRequests::share()` (`app/Http/Middleware/HandleInertiaRequests.php:88-197`) comparte sólo `app`, `auth.usuario` (closure), `flash` y Ziggy en lista blanca; `/consola/sala/mapa` no lleva datos (`SalaController.php:43-48`). El `data-page` de la sala es la `SalaData` (incidentes abiertos + patrullas en turno): crece ~1 KB por incidente; el tamaño real hay que medirlo en la central.
- Índices: `incidentes.estado` y `(estado, created_at)` (`2026_07_29_180001_crear_incidentes.php:49`, `2026_09_02_133000_…:34`), `turnos (estado, iniciado_en)` (`2026_07_30_180428_crear_turnos.php:28`), `cola_de_turno (turno_id, id)` e `incidente_id` único (`2026_09_23_180000_crear_cola_de_turno.php:32,36`). No falta ninguno para las consultas de la consola.

**2. Fluidez en régimen (lo que sí cuesta).** La sala está abierta 24/7: lo que importa es cuánto se redibuja por segundo, no la primera carga.
- **Cada reconciliación redibuja todo aunque nada haya cambiado (medido).** `store.ts:250-263` (`sala/cargar`) reemplaza `incidentes`, `patrullas`, `listas`, `conteos`, `umbrales`, `transiciones` y `centro` por objetos nuevos. `TarjetaDeIncidente` compara `incidente` por referencia (`TarjetaDeIncidente.tsx:398-430`), así que una reconciliación con los MISMOS datos redibuja **3 de 3** tarjetas de la cola y **2 de 2** del tablero (medido), vuelve a correr el efecto de marcadores del mapa (`MapaVivo.tsx:751`, depende de `incidentes` y `patrullas`) y reescribe la fuente de rastros (`MapaVivo.tsx:781`). Se reconcilia **al menos 60 veces por hora por puesto** (`alDia.ts:18`, `INTERVALO_DE_RESPALDO_MS = 60_000`), más una por cada `incidente.creado` (`store.ts:289`) y cada reconexión (`useSalaEnVivo.ts:334-337`); el muro, además, en cada evento de incidente (`useSalaEnVivo.ts:354`).
- **El reloj de 1 s redibuja las listas y el televisor entero (medido).** `useSalaEnVivo.ts:129` despacha `tick` cada segundo. Se suscriben a `e.ahora` crudo `ColaDeAvisos.tsx:25`, `Tablero.tsx:69` y `Muro.tsx:203`: **20 latidos = 20 renders** de `ColaDeAvisos`, 20 de `Tablero` (con su `PatrullasEnTurno` y sus dos columnas, que no están memoizados) y 20 de la página `Muro` completa, que redibuja su `MapaVivo`, cada `FilaDeIncidente` y reordena las patrullas (`Muro.tsx:206-213`) — medido con el mapa simulado: 20 renders del mapa en 20 s. Lo visible de un plazo cambia como mucho una vez por minuto y por incidente (`sla.ts:18-27`, minutos enteros). Las tarjetas ya se salvan (memo), pero cada latido recorre `aplicarFiltros` y compara todas las tarjetas: 86.400 renders por lista y por día por puesto.
- **Cada posición GPS redibuja la cola, el tablero y la barra de filtros (medido).** `ColaDeAvisos.tsx:29`, `Tablero.tsx:73` y `BarraDeFiltros.tsx:48` se suscriben a `e.patrullas` completo, pero sólo lo usan para ordenar por cercanía (`filtros.ts:135-138`) y, en la barra, para la lista «cerca de» (`BarraDeFiltros.tsx:77,117-118`). **10 posiciones = 10 renders** de cada una (medido). Además `patrulla/posicion` y `turno/actualizado` arman `conteos` nuevos aunque valgan lo mismo (`store.ts:388,402,414`), lo que redibuja `BarraDeSala` (`BarraDeSala.tsx:225`) por cada GPS. El plan `posiciones-en-vivo` (Tarea 3) agrupa las posiciones a ≤ 1 por segundo, pero no evita estos renders: sólo los espacia.
- **Eventos que no son posiciones.** `incidente/asignado` y `incidente/estado` recalculan `ordenar()` y las listas (`store.ts:189-193`): correcto, y ya sólo redibujan la tarjeta que cambió (`listasDeLaSala.renders.test.tsx:73-84`). `turno/actualizado` cambia `patrullas` y hoy arrastra cola, tablero y barra (punto anterior). `incidente/creado` pide reconciliar (punto primero).
- Lo que ya está bien: `TarjetaDeIncidente` memoizada por lo que se ve; `MapaVivo` lee viejas/vencidos como texto (`MapaVivo.tsx:150-156,264-269`); `useIncidentesVisibles` devuelve el mismo objeto sin filtros; `BarraDeFiltros` y `useIncidentesVisibles` sólo miran el reloj con «sólo vencidos»; `PatrullasEnTurno` mira el minuto (`PatrullasEnTurno.tsx:60`); `useLlegadas` recuerda su selector. No hay listas tan largas como para virtualizar (una central municipal tiene decenas de incidentes abiertos, no miles).

**3. Red en régimen.** Por puesto visible: `GET /consola/sala/estado` ≥ 60/h (`alDia.ts`) + 6/h del latido de sesión, que descarta la respuesta (`useSesionViva.ts:14,28`) + una por incidente creado; `GET /consola/sala/llegadas` cada 30 s sólo con incidentes en camino (`useLlegadas.ts:13,76`; el servidor lo cachea 30 s). El muro: una reconciliación por evento de incidente con rebote de 2 s. Las respuestas no llevan ETag: la consola responde `no-store` a propósito (`SinCacheParaAutenticados`, `ConsolaSinCacheTest`). Un `304` sólo ahorraría bytes en la LAN (el servidor igual arma el estado para calcular la etiqueta) y la Tarea 1 ya quita el costo de pantalla de una respuesta igual: **no se propone ETag**.

**4. Muro (televisor, días sin recargar).** Revisado: `MapaVivo` cancela animaciones, quita marcadores, globos y el mapa al desmontar (`MapaVivo.tsx:413-424`) y borra los marcadores que dejan de existir con su animación (`:711-724`); `useCuantasCaben` desconecta su `ResizeObserver` (`Muro.tsx:85-88`); `alDia` y `useSalaEnVivo` limpian temporizadores y canales; `avisosDeTerritorio` está acotado por clave y el muro ni lo usa. No encontré una fuga por lectura de código. Lo que sí cuesta es el redibujo por segundo (punto 2). Hallazgo aparte (no es rendimiento): ninguna página de la consola se recarga tras un despliegue (`api.ts:77-104` usa `fetch` sin mirar la versión de Inertia), así que el muro queda con el bundle viejo hasta que alguien lo recargue: va a «Fuera de alcance» como decisión.

**5. Backend de la consola.**
- `ArmadorDeSala::armar()` (`app/Support/Consola/ArmadorDeSala.php:29-94`) es el endpoint más llamado (sala, reconciliación de cada puesto y muro). Precarga bien: hasta ~12 consultas para incidentes (`:33-54`) y 3 para patrullas (`:56-79`), con `withExists`/`withMax` en vez de N+1.
- **N+1 de la cola por patrulla.** `IncidenteDeSalaData::posicionEnCola()` (`app/Data/Consola/Sala/IncidenteDeSalaData.php:166-172`) llama, por CADA incidente encolado, a `ColaDeDespacho::posicion()` (`app/Services/Despacho/ColaDeDespacho.php:205-222`): la fila con `turno` e `incidente` (3 consultas), un `count()` con `whereHas` (1) y `codigoDe()` (`:404-407`), que pide los tramos y el vehículo del turno (2), aunque `ArmadorDeSala` ya precargó `colaDeTurno.turno.tramos.vehiculo` (`:34`). **6 consultas por incidente en cola, en cada reconciliación de cada puesto y del muro.** Contando sólo las que tocan `cola_de_turno` o `turno_vehiculos`: 6 con uno en cola, 15 con cuatro (estimado por lectura; el test de la Tarea 4 lo fija).
- La ficha (`ArmadorDeFicha`, ~12 consultas) se pide al abrirla, no en régimen: no es problema.

**Qué falta:** referencias estables en el store, que el reloj y el GPS sólo lleguen a quien los muestra, y el lugar en la cola calculado de una vez.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son igualdad por valor en el reductor (compartir estructura), selectores que devuelven texto estable (el patrón que ya usa `MapaVivo`) y una consulta agrupada en un servicio existente.

## Tarea 1

**Una reconciliación que trae lo mismo no cambia ninguna referencia del store, y una posición no rehace los conteos.**

Archivos: `resources/js/consola/sala/store.ts`, `resources/js/consola/components/sala/reconciliacion.renders.test.tsx` (nuevo), `CHANGELOG.md`.

Reglas:
1. En `store.ts`, antes de `esMasVieja`, agregar (nombres de contrato; probados en el prototipo contra los 1.060 tests de la consola):

```ts
/**
 * Igualdad por valor de datos JSON (lo que trae `GET /consola/sala/estado`):
 * primitivos, arreglos y objetos planos. Nada de fechas, mapas ni funciones.
 */
export function mismoValor(a: unknown, b: unknown): boolean {
    if (Object.is(a, b)) {
        return true;
    }

    if (typeof a !== 'object' || typeof b !== 'object' || a === null || b === null || Array.isArray(a) !== Array.isArray(b)) {
        return false;
    }

    const claves = Object.keys(a);

    if (claves.length !== Object.keys(b).length) {
        return false;
    }

    return claves.every((clave) => Object.hasOwn(b, clave) && mismoValor((a as Record<string, unknown>)[clave], (b as Record<string, unknown>)[clave]));
}

/** `anterior` si `nuevo` vale lo mismo: así los selectores devuelven la misma referencia. */
function conservarSiIgual<T>(anterior: T, nuevo: T): T {
    return mismoValor(anterior, nuevo) ? anterior : nuevo;
}

/**
 * Una reconciliación trae objetos NUEVOS aunque nada haya cambiado: cada
 * elemento igual por valor conserva su objeto anterior, y si todos son
 * iguales y son los mismos ids, vuelve el registro anterior entero.
 */
function compartirPorId<T>(anteriores: Record<number, T>, nuevos: Record<number, T>): Record<number, T> {
    let todoIgual = Object.keys(anteriores).length === Object.keys(nuevos).length;
    const resultado: Record<number, T> = {};

    for (const [clave, nuevo] of Object.entries(nuevos)) {
        const id = Number(clave);
        const anterior = anteriores[id];

        if (anterior !== undefined && mismoValor(anterior, nuevo)) {
            resultado[id] = anterior;
        } else {
            resultado[id] = nuevo;
            todoIgual = false;
        }
    }

    return todoIgual ? anteriores : resultado;
}
```

2. Caso `'sala/cargar'` (`store.ts:250-263`): después del `esMasVieja` (que no cambia):

```ts
const incidentes = compartirPorId(estado.incidentes, Object.fromEntries(evento.sala.incidentes.map((i) => [i.id, i])));
const patrullas = compartirPorId(estado.patrullas, Object.fromEntries(evento.sala.patrullas.map((p) => [p.turno_id, p])));
const listas = incidentes === estado.incidentes ? estado.listas : conservarSiIgual(estado.listas, ordenar(incidentes));
const conteos = conservarSiIgual(estado.conteos, contar(listas, patrullas));
```
   y en el `return`: `listas, conteos, umbrales: conservarSiIgual(estado.umbrales, evento.sala.umbrales), umbralesCarga: conservarSiIgual(estado.umbralesCarga, evento.sala.umbrales_carga ?? UMBRALES_CARGA_POR_DEFECTO), transiciones: conservarSiIgual(estado.transiciones, evento.sala.transiciones ?? estado.transiciones), centro: conservarSiIgual(estado.centro, evento.sala.centro)`. `generadoEn` y `necesitaReconciliar` siguen como hoy (el estado de arriba SÍ es nuevo: `generadoEn` cambia).
3. En `'patrulla/posicion'` (`:388`) y en las dos salidas de `'turno/actualizado'` (`:402`, `:414`): `conteos: conservarSiIgual(estado.conteos, contar(estado.listas, patrullas))`.
4. Nada más del reductor cambia. Mantener el comentario de cabecera y sumar una línea: «Una reconciliación igual conserva las referencias (`compartirPorId`).»
5. Coordinación: el plan `posiciones-en-vivo` (Tarea 3) agrega `'patrulla/posiciones'` a este mismo archivo reduciendo sobre `'patrulla/posicion'`: hereda la regla 3 sin más. Si llega antes, rebasar a mano (conflicto de texto, no de lógica).
6. `CHANGELOG.md` → «Cambiado»: «La sala ya no redibuja tarjetas, mapa ni barra cuando la reconciliación de cada minuto trae lo mismo que ya mostraba.» «Al desplegar: nada.»

Tests de aceptación — `resources/js/consola/components/sala/reconciliacion.renders.test.tsx` (hoy fallan 5 de 6: medido; con el cambio pasan):

```tsx
import { act, render } from '@testing-library/react';
import type { ComponentProps } from 'react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, leerEstado, restablecerParaPruebas } from '@/consola/sala/store';
import type { Incidente, Patrulla, Sala } from '@/consola/sala/tipos';
import { ColaDeAvisos } from '@/consola/components/sala/ColaDeAvisos';
import { Tablero } from '@/consola/components/sala/Tablero';

/*
 * La sala reconcilia al menos una vez por minuto (`alDia.ts`) y la respuesta
 * llega como objetos NUEVOS (`JSON.parse`) aunque nada haya cambiado. Cuenta
 * los botones «Ficha» dibujados: uno por tarjeta, sólo cuando ésta se dibuja.
 */
let botones = 0;
vi.mock('@/consola/components/ui/Boton', () => ({
    Boton: ({ children, ...props }: ComponentProps<'button'>) => {
        if (String(props['aria-label'] ?? '').startsWith('Ficha del incidente')) {
            botones += 1;
        }

        return <button {...props}>{children}</button>;
    },
}));
const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}` }));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));
vi.mock('@/consola/lib/permisos', () => ({ usePermiso: () => true }));
vi.mock('@/consola/sala/useLlegadas', () => ({ useLlegadas: () => ({}) }));

const umbrales = { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 };
const T0 = Date.parse('2026-09-22T10:00:30Z');

function incidente(id: number, estado: string): Incidente {
    return { id, folio: `2026-0000${id}`, tipo: 'Robo', tipo_codigo: null, prioridad: 'media', estado, estado_label: estado, origen: 'ciudadano', direccion: null, latitud: null, longitud: null, resumen: null, es_panico: false, turno_id: null, patrulla: null, creado_en: '2026-09-22T10:00:00Z', asignado_en: null, recibido_en: null, actualizado_en: '2026-09-22T10:00:00Z', en_cola_de: null, posicion_en_cola: null, sla_panico_min: null, sla_denuncia_min: null, sla_sin_atender_min: null, sla_asignado_min: null, hay_audio: null, turno_origen_id: null, patrulla_origen: null, enterado_en: null };
}

function patrulla(turno: number): Patrulla {
    return { turno_id: turno, codigo: `M-0${turno}`, tipo: 'auto', tipo_label: 'Automóvil', estado_despacho: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', latitud: -34.05, longitud: -70.71, actualizado_en: '2026-09-22T10:00:00Z', incidente_id: null, en_panico: false } as Patrulla;
}

/** La respuesta de `GET /consola/sala/estado`: objetos NUEVOS cada vez, como un `JSON.parse`. */
function respuesta(generado: string, cambio: Partial<Incidente> = {}): Sala {
    const incidentes = [1, 2, 3].map((i) => incidente(i, 'sin_confirmar')).concat([4, 5].map((i) => incidente(i, 'pendiente')));
    incidentes[0] = { ...incidentes[0]!, ...cambio };

    return { incidentes, patrullas: [patrulla(7), patrulla(8)], umbrales: { ...umbrales }, centro: { lat: -34, lng: -70 }, generado_en: generado, umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: { en_sitio: ['resuelto'] } } as unknown as Sala;
}

beforeEach(() => {
    restablecerParaPruebas();
    botones = 0;
});

describe('una reconciliación que trae lo mismo no cambia nada', () => {
    it('el store conserva las referencias de incidentes, patrullas, listas, conteos y umbrales', () => {
        despachar({ tipo: 'sala/cargar', sala: respuesta('2026-09-22T10:00:00-03:00') });
        const antes = leerEstado();

        despachar({ tipo: 'sala/cargar', sala: respuesta('2026-09-22T10:01:00-03:00') });
        const despues = leerEstado();

        expect(despues.generadoEn).toBe('2026-09-22T10:01:00-03:00');
        expect(despues.incidentes).toBe(antes.incidentes);
        expect(despues.patrullas).toBe(antes.patrullas);
        expect(despues.listas).toBe(antes.listas);
        expect(despues.conteos).toBe(antes.conteos);
        expect(despues.umbrales).toBe(antes.umbrales);
        expect(despues.transiciones).toBe(antes.transiciones);
    });

    it('si cambia UN incidente, sólo ese objeto es nuevo', () => {
        despachar({ tipo: 'sala/cargar', sala: respuesta('2026-09-22T10:00:00-03:00') });
        const antes = leerEstado();

        despachar({ tipo: 'sala/cargar', sala: respuesta('2026-09-22T10:01:00-03:00', { direccion: 'Nueva 1' }) });
        const despues = leerEstado();

        expect(despues.incidentes).not.toBe(antes.incidentes);
        expect(despues.incidentes[1]?.direccion).toBe('Nueva 1');
        expect(despues.incidentes[2]).toBe(antes.incidentes[2]);
        expect(despues.incidentes[4]).toBe(antes.incidentes[4]);
        expect(despues.patrullas).toBe(antes.patrullas);
    });

    it('un incidente que se fue, o uno que llegó, sí cambia el conjunto', () => {
        despachar({ tipo: 'sala/cargar', sala: respuesta('2026-09-22T10:00:00-03:00') });
        const antes = leerEstado();
        const sinElCinco = respuesta('2026-09-22T10:01:00-03:00');
        sinElCinco.incidentes = sinElCinco.incidentes.filter((i) => i.id !== 5);

        despachar({ tipo: 'sala/cargar', sala: sinElCinco });

        expect(leerEstado().incidentes).not.toBe(antes.incidentes);
        expect(leerEstado().incidentes[5]).toBeUndefined();
        expect(leerEstado().listas.pendientes).toEqual([4]);
    });
});

describe.each([['ColaDeAvisos', <ColaDeAvisos key="c" />], ['Tablero', <Tablero key="t" />]])('%s: la reconciliación de cada minuto no dibuja de nuevo las tarjetas', (_nombre, nodo) => {
    it('con los mismos datos no se dibuja ninguna tarjeta', () => {
        despachar({ tipo: 'sala/cargar', sala: respuesta('2026-09-22T10:00:00-03:00') });
        despachar({ tipo: 'tick', ahora: T0 });
        render(nodo);
        const inicial = botones;
        expect(inicial).toBeGreaterThan(0);

        act(() => despachar({ tipo: 'sala/cargar', sala: respuesta('2026-09-22T10:01:00-03:00') }));

        expect(botones).toBe(inicial);
    });
});

describe('una posición GPS no cambia los conteos si no cambió ningún estado', () => {
    it('los conteos conservan su referencia: la barra no se redibuja por cada GPS', () => {
        despachar({ tipo: 'sala/cargar', sala: respuesta('2026-09-22T10:00:00-03:00') });
        const antes = leerEstado().conteos;

        despachar({ tipo: 'patrulla/posicion', patrulla: { id: 7, codigo: 'M-07', tipo: 'auto', tipo_label: 'Automóvil', estado: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', turno_id: 7, latitud: -34.06, longitud: -70.71, actualizado_en: '2026-09-22T10:00:30Z' } });

        expect(leerEstado().patrullas[7]?.latitud).toBe(-34.06);
        expect(leerEstado().conteos).toBe(antes);
    });
});
```

Verificación:
```
bash "$S/verificar.sh" rendimiento-consola 1 --rojo 'npx vitest run resources/js/consola/components/sala/reconciliacion.renders.test.tsx'
bash "$S/verificar.sh" rendimiento-consola 1 'npx vitest run resources/js/consola/components/sala/reconciliacion.renders.test.tsx resources/js/consola/sala/store.test.ts resources/js/consola/sala/useSalaEnVivo.test.tsx resources/js/consola/sala/useSalaEnVivo.alDia.test.tsx resources/js/consola/components/sala/listasDeLaSala.renders.test.tsx resources/js/consola/components/sala/rendersDeTarjetas.test.tsx resources/js/consola/components/sala/MapaVivo.test.tsx resources/js/consola/pages/Muro.test.tsx'
bash "$S/verificar.sh" rendimiento-consola 1 'npx tsc --noEmit'
```

Commit: `perf(sala): una reconciliación igual conserva las referencias del store y una posición no rehace los conteos`

## Tarea 2

**El reloj y el GPS no redibujan la cola, el tablero ni la barra de filtros.**

Archivos: `resources/js/consola/sala/selectoresEstables.ts` (nuevo), `resources/js/consola/components/sala/ColaDeAvisos.tsx`, `resources/js/consola/components/sala/Tablero.tsx`, `resources/js/consola/components/sala/BarraDeFiltros.tsx`, `resources/js/consola/components/sala/listasEnRegimen.renders.test.tsx` (nuevo), `resources/js/consola/components/sala/BarraDeFiltros.gps.test.tsx` (nuevo), `CHANGELOG.md`.

Reglas:
1. `selectoresEstables.ts` (archivo completo; probado en el prototipo):

```ts
/*
 * Selectores que devuelven lo mismo mientras nada VISIBLE cambie. El reloj de
 * la sala late cada segundo y el GPS llega cada pocos segundos, pero lo que
 * se ve de un plazo (nivel y texto, `sla.ts`) cambia como mucho una vez por
 * minuto y por incidente, y las listas sólo usan las patrullas para ordenar
 * por cercanía. Mismo patrón que `viejasDe`/`vencidosDe` de `MapaVivo`.
 */
import { useMemo } from 'react';
import { evaluarSla } from './sla';
import { type EstadoDeSala, leerEstado, useSala } from './store';

let incidentesVistos: EstadoDeSala['incidentes'] | null = null;
let umbralesVistos: EstadoDeSala['umbrales'] | null = null;
let ahoraVisto = Number.NaN;
let firmaVista = '';

/** `id:nivel:texto` de cada incidente abierto. Igual entre latidos que no cambian nada visible. */
export function firmaDePlazos(estado: EstadoDeSala): string {
    if (estado.incidentes !== incidentesVistos || estado.umbrales !== umbralesVistos || estado.ahora !== ahoraVisto) {
        incidentesVistos = estado.incidentes;
        umbralesVistos = estado.umbrales;
        ahoraVisto = estado.ahora;
        firmaVista = Object.values(estado.incidentes)
            .map((incidente) => {
                const sla = evaluarSla(incidente, estado.umbrales, estado.ahora);

                return `${incidente.id}:${sla.nivel}:${sla.texto}`;
            })
            .join('|');
    }

    return firmaVista;
}

/** La hora con que dibujar los plazos: cambia sólo cuando cambia algo que se ve. */
export function useAhoraDeLosPlazos(): number {
    const firma = useSala(firmaDePlazos);

    return useMemo(() => leerEstado().ahora, [firma]);
}

const SIN_PATRULLAS: EstadoDeSala['patrullas'] = {};

/**
 * Las listas sólo usan las patrullas para ordenar por cercanía (`filtros.ts`):
 * con otro orden, una posición GPS nueva no tiene por qué redibujarlas.
 */
export function patrullasParaOrdenar(estado: EstadoDeSala): EstadoDeSala['patrullas'] {
    return estado.filtros.orden === 'cercania' ? estado.patrullas : SIN_PATRULLAS;
}

export interface MovilConPosicion {
    turno_id: number;
    codigo: string;
    estado_label: string;
}

let patrullasVistas: EstadoDeSala['patrullas'] | null = null;
let movilesVistos = '';

/** Los móviles con posición, como texto: cambia cuando uno gana o pierde posición, o cambia su código o estado; no cuando se mueve. */
export function movilesConPosicionDe(estado: EstadoDeSala): string {
    if (estado.patrullas !== patrullasVistas) {
        patrullasVistas = estado.patrullas;
        movilesVistos = Object.values(estado.patrullas)
            .filter((p) => p.latitud !== null && p.longitud !== null)
            .map((p) => JSON.stringify([p.turno_id, p.codigo, p.estado_label]))
            .join('\n');
    }

    return movilesVistos;
}

export function leerMovilesConPosicion(firma: string): MovilConPosicion[] {
    return firma === '' ? [] : firma.split('\n').map((linea) => {
        const [turno_id, codigo, estado_label] = JSON.parse(linea) as [number, string, string];

        return { turno_id, codigo, estado_label };
    });
}
```

2. `ColaDeAvisos.tsx`: `:25` pasa a `const ahora = useAhoraDeLosPlazos();` y `:29` a `const patrullas = useSala(patrullasParaOrdenar);` (import desde `@/consola/sala/selectoresEstables`). Lo demás no cambia: `ahora` sigue llegando a `aplicarFiltros` y a cada tarjeta, sólo que cambia cuando cambia un plazo visible.
3. `Tablero.tsx`: los mismos dos cambios en `:69` y `:73`.
4. `BarraDeFiltros.tsx`: `:48` pasa a `const patrullas = useSala(patrullasParaOrdenar);` + `const firmaDeMoviles = useSala(movilesConPosicionDe);`, y `:77` a `const conPosicion = useMemo(() => leerMovilesConPosicion(firmaDeMoviles), [firmaDeMoviles]);`. El `<select>` «cerca de» (`:117-118`) y `ordenar()` (`:80-82`) no cambian: usan `turno_id`, `codigo` y `estado_label`, que `MovilConPosicion` conserva.
5. Lo que el operador ve no cambia: mismas tarjetas, mismo orden (los vencidos suben en el mismo latido en que cambia su nivel, porque el nivel está en la firma), mismo «Mostrando N de M». No hay cambios de marcado, foco ni contraste.
6. `CHANGELOG.md` → «Cambiado»: «La cola, el tablero y la barra de filtros dejan de redibujarse con cada segundo del reloj y con cada posición GPS; lo hacen cuando cambia un plazo visible o, ordenando por cercanía, la posición que importa.» «Al desplegar: nada.»

Tests de aceptación.

`resources/js/consola/components/sala/listasEnRegimen.renders.test.tsx` (hoy fallan 4 de 8 con «expected 20 to be 0» y «expected 10 to be 0»: medido):

```tsx
import { act, render } from '@testing-library/react';
import { Profiler } from 'react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import type { Incidente } from '@/consola/sala/tipos';
import { ColaDeAvisos } from '@/consola/components/sala/ColaDeAvisos';
import { Tablero } from '@/consola/components/sala/Tablero';

const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}` }));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));
vi.mock('@/consola/lib/permisos', () => ({ usePermiso: () => true }));
vi.mock('@/consola/sala/useLlegadas', () => ({ useLlegadas: () => ({}) }));
// La franja de patrullas se suscribe a ellas por su cuenta (las muestra): acá se mide la lista.
vi.mock('@/consola/components/sala/PatrullasEnTurno', () => ({ PatrullasEnTurno: () => null }));

const umbrales = { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 };
// 10:00:30Z: los incidentes nacieron a las 10:00:00Z, así que el texto «hace N min» cambia en T0 + 30 s.
const T0 = Date.parse('2026-09-22T10:00:30Z');

function incidente(id: number, estado: string): Incidente {
    return { id, folio: `2026-0000${id}`, tipo: 'Robo', tipo_codigo: null, prioridad: 'media', estado, estado_label: estado, origen: 'ciudadano', direccion: null, latitud: null, longitud: null, resumen: null, es_panico: false, turno_id: null, patrulla: null, creado_en: '2026-09-22T10:00:00Z', asignado_en: null, recibido_en: null, actualizado_en: '2026-09-22T10:00:00Z', en_cola_de: null, posicion_en_cola: null, sla_panico_min: null, sla_denuncia_min: null, sla_sin_atender_min: null, sla_asignado_min: null, hay_audio: null, turno_origen_id: null, patrulla_origen: null, enterado_en: null };
}

function cargar(): void {
    despachar({ tipo: 'sala/cargar', sala: { incidentes: [1, 2, 3].map((i) => incidente(i, 'sin_confirmar')).concat([4, 5].map((i) => incidente(i, 'pendiente'))), patrullas: [], umbrales, centro: { lat: -34, lng: -70 }, generado_en: 'x', umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} } as never });
    despachar({ tipo: 'tick', ahora: T0 });
}

let commits = 0;
const contar = () => {
    commits += 1;
};

beforeEach(() => {
    restablecerParaPruebas();
    commits = 0;
});

describe.each([['ColaDeAvisos', () => <ColaDeAvisos />], ['Tablero', () => <Tablero />]])('%s no se dibuja con cada latido del reloj', (_nombre, Lista) => {
    it('veinte latidos que no cambian ningún plazo visible: cero renders de la lista', () => {
        cargar();
        render(<Profiler id="lista" onRender={contar}><Lista /></Profiler>);
        const inicial = commits;

        for (let s = 1; s <= 20; s += 1) {
            act(() => despachar({ tipo: 'tick', ahora: T0 + s * 1_000 }));
        }

        expect(commits - inicial).toBe(0);
    });

    it('cuando cambia el texto de un plazo, la lista sí se dibuja', () => {
        cargar();
        render(<Profiler id="lista" onRender={contar}><Lista /></Profiler>);
        const inicial = commits;

        act(() => despachar({ tipo: 'tick', ahora: T0 + 31_000 }));

        expect(commits - inicial).toBeGreaterThan(0);
    });
});

const posicion = (turno: number, latitud: number) => ({ id: turno, codigo: `M-0${turno}`, tipo: 'auto', tipo_label: 'Automóvil', estado: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', turno_id: turno, latitud, longitud: -70.71, actualizado_en: '2026-09-22T10:00:30Z' });

describe.each([['ColaDeAvisos', () => <ColaDeAvisos />], ['Tablero', () => <Tablero />]])('%s no se dibuja con cada posición GPS', (_nombre, Lista) => {
    it('con el orden por prioridad, diez posiciones: cero renders de la lista', () => {
        cargar();
        render(<Profiler id="lista" onRender={contar}><Lista /></Profiler>);
        const inicial = commits;

        for (let i = 0; i < 10; i += 1) {
            act(() => despachar({ tipo: 'patrulla/posicion', patrulla: posicion(7, -34.05 - i / 1000) }));
        }

        expect(commits - inicial).toBe(0);
    });

    it('ordenando por cercanía a un móvil, su posición sí reordena la lista', () => {
        cargar();
        act(() => despachar({ tipo: 'filtros', filtros: { orden: 'cercania', cercaDe: 7 } }));
        render(<Profiler id="lista" onRender={contar}><Lista /></Profiler>);
        const inicial = commits;

        act(() => despachar({ tipo: 'patrulla/posicion', patrulla: posicion(7, -34.06) }));

        expect(commits - inicial).toBeGreaterThan(0);
    });
});
```

`resources/js/consola/components/sala/BarraDeFiltros.gps.test.tsx` (hoy falla el primero con «expected 10 to be 0»: medido):

```tsx
import { act, render } from '@testing-library/react';
import { Profiler } from 'react';
import { beforeEach, expect, it } from 'vitest';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import { BarraDeFiltros } from '@/consola/components/sala/BarraDeFiltros';

beforeEach(() => {
    restablecerParaPruebas();
    despachar({ tipo: 'sala/cargar', sala: { incidentes: [], patrullas: [{ turno_id: 7, codigo: 'M-07', tipo: 'moto', tipo_label: 'Motocicleta', estado_despacho: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', latitud: -34.05, longitud: -70.71, actualizado_en: null, incidente_id: null, en_panico: false }], umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 }, centro: { lat: -34.07, lng: -70.75 }, generado_en: 'x', umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} } });
});

const posicion = (turno: number, latitud: number | null) => ({ id: turno, codigo: `M-0${turno}`, tipo: 'moto', tipo_label: 'Motocicleta', estado: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', turno_id: turno, latitud, longitud: latitud === null ? null : -70.71, actualizado_en: 'x' });

it('diez posiciones de un móvil que ya tenía posición no redibujan la barra', () => {
    let n = 0;
    render(<Profiler id="barra" onRender={() => { n += 1; }}><BarraDeFiltros /></Profiler>);
    n = 0;

    for (let i = 0; i < 10; i += 1) {
        act(() => despachar({ tipo: 'patrulla/posicion', patrulla: posicion(7, -34.05 - i / 1000) as never }));
    }

    expect(n).toBe(0);
});

it('un móvil que recién tiene posición sí la redibuja (aparece en «cerca de»)', () => {
    let n = 0;
    render(<Profiler id="barra" onRender={() => { n += 1; }}><BarraDeFiltros /></Profiler>);
    n = 0;

    act(() => despachar({ tipo: 'patrulla/posicion', patrulla: posicion(8, -34.06) as never }));

    expect(n).toBeGreaterThan(0);
});
```

Los tests existentes `listasDeLaSala.renders.test.tsx`, `ColaDeAvisos.test.tsx`, `Tablero.test.tsx`, `BarraDeFiltros.test.tsx` y `rendersDeTarjetas.test.tsx` deben pasar sin tocarlos (pasan en el prototipo).

Verificación:
```
bash "$S/verificar.sh" rendimiento-consola 2 --rojo 'npx vitest run resources/js/consola/components/sala/listasEnRegimen.renders.test.tsx resources/js/consola/components/sala/BarraDeFiltros.gps.test.tsx'
bash "$S/verificar.sh" rendimiento-consola 2 'npx vitest run resources/js/consola/components/sala/listasEnRegimen.renders.test.tsx resources/js/consola/components/sala/BarraDeFiltros.gps.test.tsx resources/js/consola/components/sala/listasDeLaSala.renders.test.tsx resources/js/consola/components/sala/ColaDeAvisos.test.tsx resources/js/consola/components/sala/Tablero.test.tsx resources/js/consola/components/sala/BarraDeFiltros.test.tsx resources/js/consola/components/sala/rendersDeTarjetas.test.tsx resources/js/consola/components/sala/PatrullasEnTurno.test.tsx resources/js/consola/sala/filtros.test.ts'
bash "$S/verificar.sh" rendimiento-consola 2 'npx tsc --noEmit'
```

Commit: `perf(sala): el reloj y el GPS ya no redibujan la cola, el tablero ni la barra de filtros`

## Tarea 3

**El muro (televisor) no se redibuja entero cada segundo.**

Archivos: `resources/js/consola/pages/Muro.tsx`, `resources/js/consola/pages/Muro.latido.test.tsx` (nuevo), `CHANGELOG.md`.

Reglas:
1. `Muro.tsx:203`: `const ahora = useSala((e) => e.ahora);` pasa a `const ahora = useAhoraDeLosPlazos();` (import desde `@/consola/sala/selectoresEstables`, Tarea 2). Nada más cambia: cada `FilaDeIncidente` sigue recibiendo `ahora` y calculando su plazo; sólo que la página se redibuja cuando cambia el texto o el nivel de algún plazo, no cada segundo.
2. El muro sigue redibujándose con cada posición (lista de patrullas y su `MapaVivo`, que ya se suscribe solo): eso lo espacia el plan `posiciones-en-vivo`.
3. `CHANGELOG.md` → «Cambiado»: «El muro ya no se redibuja entero cada segundo: sólo cuando cambia un plazo, un incidente o una patrulla.» «Al desplegar: nada.»

Tests de aceptación — `resources/js/consola/pages/Muro.latido.test.tsx` (hoy falla el primero con «expected 20 to be 0»: medido). Usa los mismos simulacros que `Muro.test.tsx`; el mapa simulado anota cada render:

```tsx
import { act, render } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import { salaDesdeMuro } from '@/consola/sala/salaDesdeMuro';
import type { IncidenteDeMuro, Muro as DatosDelMuro } from '@/consola/sala/tipos';
import Muro from '@/consola/pages/Muro';

vi.mock('@inertiajs/react', () => ({ Head: () => null, usePage: () => ({ props: { app: { nombre: 'Seguridad' }, auth: { usuario: null } } }) }));
const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}` }));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));
vi.mock('@/consola/sala/useSalaEnVivo', () => ({ useSalaEnVivo: () => {} }));
const propsDelMapa = vi.hoisted(() => [] as Array<Record<string, unknown>>);
vi.mock('@/consola/components/sala/MapaVivo', () => ({ MapaVivo: (props: Record<string, unknown>) => { propsDelMapa.push(props); return <section aria-label="Mapa de patrullas e incidentes" />; } }));

// 12:00:30Z con incidentes de 11:40:00Z: el «hace N min» cambia a los 30 s.
const AHORA = Date.parse('2026-09-27T12:00:30Z');

function incidente(id: number): IncidenteDeMuro {
    return {
        id, folio: `INC-000${id}`, tipo: 'Robo', tipo_codigo: 'robo', prioridad: 'alta', estado: 'pendiente', estado_label: 'Pendiente',
        origen: 'telefono', zona: 'Los Aromos', latitud: -34.065, longitud: -70.728, es_panico: false, turno_id: null, patrulla: null,
        creado_en: '2026-09-27T11:40:00Z', asignado_en: null, recibido_en: null, actualizado_en: '2026-09-27T11:40:00Z',
        sla_panico_min: null, sla_denuncia_min: null, sla_sin_atender_min: null, sla_asignado_min: null,
    };
}

function muro(): DatosDelMuro {
    return {
        incidentes: [incidente(1), incidente(2)],
        patrullas: [{ turno_id: 7, codigo: 'M-3', tipo: 'camioneta', tipo_label: 'Camioneta', estado_despacho: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', latitud: null, longitud: null, actualizado_en: null, incidente_id: null, en_panico: false }],
        umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 },
        centro: { lat: 0, lng: 0 },
        generado_en: '2026-09-27T12:00:00Z',
        umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 },
    };
}

beforeEach(() => {
    restablecerParaPruebas();
    propsDelMapa.length = 0;
});

describe('el televisor no redibuja la página con cada latido', () => {
    it('veinte latidos sin cambio visible no vuelven a dibujar el muro (ni su mapa)', () => {
        const datos = muro();
        render(<Muro muro={datos} />);
        act(() => {
            despachar({ tipo: 'sala/cargar', sala: salaDesdeMuro(datos) });
            despachar({ tipo: 'tick', ahora: AHORA });
        });
        const inicial = propsDelMapa.length;

        for (let s = 1; s <= 20; s += 1) {
            act(() => despachar({ tipo: 'tick', ahora: AHORA + s * 1_000 }));
        }

        expect(propsDelMapa.length - inicial).toBe(0);
    });

    it('al cambiar el minuto del plazo, el texto de la fila sí cambia', () => {
        const datos = muro();
        const { container } = render(<Muro muro={datos} />);
        act(() => {
            despachar({ tipo: 'sala/cargar', sala: salaDesdeMuro(datos) });
            despachar({ tipo: 'tick', ahora: AHORA });
        });
        const antes = container.querySelector('[data-muro-lista] li')?.textContent;

        act(() => despachar({ tipo: 'tick', ahora: AHORA + 31_000 }));

        expect(container.querySelector('[data-muro-lista] li')?.textContent).not.toBe(antes);
    });
});
```

Verificación:
```
bash "$S/verificar.sh" rendimiento-consola 3 --rojo 'npx vitest run resources/js/consola/pages/Muro.latido.test.tsx'
bash "$S/verificar.sh" rendimiento-consola 3 'npx vitest run resources/js/consola/pages/Muro.latido.test.tsx resources/js/consola/pages/Muro.test.tsx resources/js/consola/sala/salaDesdeMuro.test.ts'
bash "$S/verificar.sh" rendimiento-consola 3 'npx tsc --noEmit'
```

Commit: `perf(muro): el televisor ya no se redibuja entero con cada segundo del reloj`

## Tarea 4

**El estado de la sala calcula el lugar en la cola de todos los incidentes en una consulta, no seis por incidente.**

Archivos: `app/Services/Despacho/ColaDeDespacho.php`, `app/Data/Consola/Sala/IncidenteDeSalaData.php`, `app/Support/Consola/ArmadorDeSala.php`, `tests/Feature/Consola/EstadoDeLaSalaSinNMasUnoTest.php` (nuevo), `CHANGELOG.md`.

Reglas:
1. `ColaDeDespacho`: método público nuevo, junto a `posicion()` (que NO cambia: la siguen usando las respuestas de una acción sobre un solo incidente):

```php
/**
 * El lugar en la cola de cada incidente que espera en una, en UNA consulta.
 * Mismo resultado que `posicion()` incidente por incidente: sólo cuentan las
 * filas del mismo turno cuyo incidente sigue pendiente (y no está borrado),
 * de la más antigua a la más nueva. Exige `colaDeTurno.turno.tramos.vehiculo`
 * precargado, como lo deja `ArmadorDeSala`.
 *
 * @param  iterable<Incidente>  $incidentes
 * @return array<int, array{codigo: string, posicion: int}> incidente_id => lugar
 */
public function lugaresDe(iterable $incidentes): array
{
    $enCola = [];

    foreach ($incidentes as $incidente) {
        $fila = $incidente->colaDeTurno;

        if ($fila !== null && $fila->turno !== null && $incidente->estado === EstadoIncidente::Pendiente) {
            $enCola[(int) $incidente->id] = $fila;
        }
    }

    if ($enCola === []) {
        return [];
    }

    $filas = ColaDeTurno::query()
        ->select(['cola_de_turno.id', 'cola_de_turno.turno_id'])
        ->join('incidentes', 'incidentes.id', '=', 'cola_de_turno.incidente_id')
        ->whereIn('cola_de_turno.turno_id', array_values(array_unique(array_map(fn (ColaDeTurno $fila): int => (int) $fila->turno_id, $enCola))))
        ->where('incidentes.estado', EstadoIncidente::Pendiente->value)
        ->whereNull('incidentes.deleted_at')
        ->orderBy('cola_de_turno.turno_id')
        ->orderBy('cola_de_turno.id')
        ->get();

    $lugarDeLaFila = [];
    $contados = [];

    foreach ($filas as $fila) {
        $contados[$fila->turno_id] = ($contados[$fila->turno_id] ?? 0) + 1;
        $lugarDeLaFila[$fila->id] = $contados[$fila->turno_id];
    }

    $lugares = [];

    foreach ($enCola as $id => $fila) {
        /** @var Turno $turno */
        $turno = $fila->turno;
        $lugares[$id] = ['codigo' => $this->codigoDe($turno), 'posicion' => max(1, $lugarDeLaFila[$fila->id] ?? 1)];
    }

    return $lugares;
}
```
   (`whereNull('incidentes.deleted_at')`: `Incidente` usa `SoftDeletes` y `posicion()` lo excluye por el `whereHas`; el `join` no aplica ese alcance solo.)
2. `IncidenteDeSalaData::fromIncidente()` (`:78`) suma un tercer parámetro opcional `?array $lugaresEnCola = null` (phpdoc `array<int, array{codigo: string, posicion: int}>|null`) y lo pasa a `posicionEnCola()`. En `posicionEnCola()` (`:166-172`), primera línea: `if ($lugaresEnCola !== null) { return $lugaresEnCola[(int) $incidente->id] ?? null; }`. Sin el parámetro, todo sigue como hoy (lo usan `AccionesDeSalaController.php:294` y varios tests). El constructor de la Data no cambia: no hay que regenerar los tipos TypeScript.
3. `ArmadorDeSala`: constructor `public function __construct(private readonly ColaDeDespacho $cola) {}` (se resuelve por el contenedor en `SalaController` y `VistaMuroController`; nadie lo instancia con `new`: comprobado). En `armar()`, separar el `->get()` del `->map()` (`:51-52`): `$modelos = Incidente::query()…->get();`, `$lugares = $this->cola->lugaresDe($modelos);`, y el `map` llama `IncidenteDeSalaData::fromIncidente($incidente, $puedeSaberDelAudio, $lugares)`. El orden, los `with`, los `withExists` y el `addSelect` no cambian.
4. Sin migraciones, sin variables, sin cambios de contrato: la respuesta es idéntica.
5. `CHANGELOG.md` → «Cambiado»: «El estado de la sala y del muro ya no hace seis consultas por cada incidente en cola: calcula todos los lugares de una vez.» «Al desplegar: nada.»

Tests de aceptación — `tests/Feature/Consola/EstadoDeLaSalaSinNMasUnoTest.php` (helpers y factories comprobados en `39b2d20e`: `conSegundoFactorSuperado()` en `tests/Pest.php:329`, `Turno::abrir(array, Vehiculo, User)` como en `ColaDeTurnoTest.php:44`, `ColaDeTurnoFactory` con `turno_id`/`incidente_id`/`encolado_por_user_id`, `IncidenteFactory` nace `Pendiente`, tabla de tramos `turno_vehiculos`). **No lo ejecuté** (el encargo excluye Pest en esta máquina): el primer caso debe fallar hoy (6 contra 15 consultas, estimado) y el segundo pasar hoy y después (candado de paridad con `posicion()`).

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Enums\RolOcupante;
use App\Models\ColaDeTurno;
use App\Models\Incidente;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

/*
 * `GET /consola/sala/estado` lo pide cada puesto al menos una vez por minuto
 * y el muro en cada evento. El lugar en la cola por patrulla costaba seis
 * consultas POR incidente encolado (`ColaDeDespacho::posicion()` uno a uno).
 * Se cuentan sólo las consultas a `cola_de_turno` y `turno_vehiculos`, para
 * que la sesión, los permisos y el resto del armado no ensucien la medida.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $conductor = User::factory()->create();
    $conductor->assignRole(Roles::PATRULLERO);
    $this->turno = Turno::abrir([[$conductor, RolOcupante::Conductor]], Vehiculo::factory()->create(['codigo' => 'P-02']), $this->operador);
});

/** @return list<int> los ids, en el orden en que entraron a la cola */
function encolarParaMedirLaSala(object $caso, int $cuantos): array
{
    $ids = [];

    for ($i = 0; $i < $cuantos; $i++) {
        $incidente = Incidente::factory()->create(['estado' => EstadoIncidente::Pendiente]);
        ColaDeTurno::factory()->create(['turno_id' => $caso->turno->id, 'incidente_id' => $incidente->id, 'encolado_por_user_id' => $caso->operador->id]);
        $ids[] = (int) $incidente->id;
    }

    return $ids;
}

/** @return array{0: int, 1: Illuminate\Testing\TestResponse} */
function consultasDeColaEnElEstado(object $caso): array
{
    DB::flushQueryLog();
    DB::enableQueryLog();

    $respuesta = $caso->actingAs($caso->operador)->getJson('/consola/sala/estado')->assertOk();

    $consultas = count(array_filter(
        DB::getQueryLog(),
        fn (array $consulta): bool => str_contains((string) $consulta['query'], 'cola_de_turno') || str_contains((string) $consulta['query'], 'turno_vehiculos'),
    ));

    DB::disableQueryLog();

    return [$consultas, $respuesta];
}

it('el estado cuesta lo mismo con uno que con cuatro incidentes en la cola, y numera la fila igual', function () {
    $primero = encolarParaMedirLaSala($this, 1);
    [$conUno] = consultasDeColaEnElEstado($this);

    $siguientes = encolarParaMedirLaSala($this, 3);
    [$conCuatro, $respuesta] = consultasDeColaEnElEstado($this);

    expect($conCuatro)->toBe($conUno);

    $enCola = collect($respuesta->json('incidentes'))->whereNotNull('en_cola_de');
    expect($enCola)->toHaveCount(4)
        ->and($enCola->pluck('en_cola_de')->unique()->values()->all())->toBe(['P-02'])
        ->and($enCola->sortBy('posicion_en_cola')->pluck('id')->values()->all())->toBe([...$primero, ...$siguientes])
        ->and($enCola->pluck('posicion_en_cola')->sort()->values()->all())->toBe([1, 2, 3, 4]);
});

it('un incidente borrado que esperaba adelante no corre la fila (paridad con posicion())', function () {
    [$borrado, $queda] = encolarParaMedirLaSala($this, 2);
    // Sin eventos de modelo: sólo se quiere la fila marcada como borrada.
    Incidente::query()->whereKey($borrado)->update(['deleted_at' => now()]);

    $this->actingAs($this->operador)
        ->getJson('/consola/sala/estado')
        ->assertOk()
        ->assertJsonCount(1, 'incidentes')
        ->assertJsonPath('incidentes.0.id', $queda)
        ->assertJsonPath('incidentes.0.en_cola_de', 'P-02')
        ->assertJsonPath('incidentes.0.posicion_en_cola', 1);
});
```

Verificación:
```
bash "$S/verificar.sh" rendimiento-consola 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/EstadoDeLaSalaSinNMasUnoTest.php'
bash "$S/verificar.sh" rendimiento-consola 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/EstadoDeLaSalaSinNMasUnoTest.php tests/Feature/Consola/ColaDeTurnoTest.php tests/Feature/ColaDeDespachoTest.php tests/Feature/ColaAlSalirDePendienteTest.php tests/Feature/Consola/SalaTest.php tests/Feature/Consola/SalaDataTest.php tests/Feature/Consola/ArmadorDeSalaIncidenteIdTest.php tests/Feature/Consola/VistaMuroTest.php tests/Feature/Consola/AccionesDeSalaTest.php tests/Feature/Consola/IndicadorDeAudioEnLaSalaTest.php tests/Feature/Consola/SalaDelPanicoTest.php'
bash "$S/verificar.sh" rendimiento-consola 4 './vendor/bin/phpstan analyse --memory-limit=2G'
```

Commit: `perf(sala): el lugar en la cola por patrulla se calcula en una consulta para todo el estado`

## Tarea final

Cada comando con `bash "$S/verificar.sh" rendimiento-consola final '<cmd>'`:

```
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
npm run test:js
node --test tests/js/*.test.js
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" preparar
bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" probar e2e/tests/consola-sala.spec.ts e2e/tests/consola-muro.spec.ts e2e/tests/presupuesto-sala.spec.ts e2e/tests/consola-sala-semaforo-de-carga.spec.ts e2e/tests/consola-sala-asignar-con-un-clic.spec.ts
bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" bajar
```

## Fuera de alcance

- **Todo lo de posiciones** (búfer de la sala, efectos de `MapaVivo`, mapa del panel, difusión en el servidor, topes del rastro): lo lleva el plan aprobado `posiciones-en-vivo`. Este plan no toca `MapaVivo.tsx`, `useSalaEnVivo.ts`, `capasDelMapa.ts` ni `MapaDeLaSala.tsx`.
- **Recargar sola una pantalla 24/7 tras un despliegue.** Hoy ninguna página de la consola mira la versión de Inertia en sus `fetch` (`api.ts:77-104`): el muro y una sala que nadie recarga siguen con el bundle viejo. Recargar el muro solo (sin operador) es simple; recargar la sala de un operador a media acción no lo es. Decisión de César (y si el muro debe además recargarse una vez al día como higiene de memoria del mapa).
- **ETag/304 en `/consola/sala/estado` y `/consola/muro/estado`**: el servidor igual arma el estado para calcular la etiqueta, la red es local, la consola es `no-store` a propósito, y la Tarea 1 ya quita el costo en pantalla de una respuesta igual.
- **Quitar el latido de sesión (`useSesionViva`, 6 pedidos/h que descartan la respuesta)**: es redundante con la reconciliación de cada minuto mientras la pestaña se ve, pero es una pieza del plan `consola-sala-pwa` con su propio test; el ahorro es marginal.
- **Sacar la demostración del trozo de la sala** (`ModoDemostracion`, `ResaltadoDeDemostracion` van en `Sala-*.js`): ganancia de pocos KB gzip en una página que se carga una vez por turno.
- **`BarraDeSala` y `AvisosDeSla` siguen latiendo cada segundo**: la barra muestra la hora (`BarraDeSala.tsx:235,393`) y las alertas evalúan plazos de pánico al segundo (`AvisosDeSla.tsx:227-241`). Partir el reloj de la barra en un componente propio es posible, pero sin una medición en el equipo real no hay cifra que lo justifique.
- **Virtualizar las listas**: con decenas de incidentes abiertos no corresponde.

PLAN_LISTO
