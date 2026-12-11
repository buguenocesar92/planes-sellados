# Plan

La app de terreno deja de mandar una petición por cada punto del GPS: junta el rastro y lo envía por el endpoint de lote existente cada 12 s, conservando los 25 m entre puntos, con envío adelantado cuando una acción (pánico, cambio de estado) llega a la central, y por HTTP nativo para que no se frene con la pantalla apagada. Sólo `resources/app-terreno/`; va en el APK siguiente.

## Diagnóstico

Confirmado leyendo el código de `feature/claude-posiciones-en-vivo-20261118` (HEAD `63c21b78`) y con un prototipo fuera del repo (`scratchpad/proto-posiciones-por-lote/`, copia de `resources/app-terreno/` con los cambios de este plan: los 1.489 tests de la carpeta pasan salvo 12 que leen archivos de la raíz del repo y fallan sólo por la ubicación de la copia).

**Cómo se envía hoy.**
- `terreno-nativo.js:97-106`: el vigilante usa `distanceFilter: 25`, sin intervalo de tiempo. En movimiento, un punto cada 2 a 5 s.
- `terreno-nativo.js:262-314` (`reportarUbicacion`): cada punto espera la batería (hasta 500 ms, `:280`) y después sale por `POST ubicacion` **de a uno**. Si ya hay un envío directo en vuelo o `rastroAtascado()` es verdadero, va a la cola (`:297-301`).
- `api.js:486-488`: `rastroAtascado()` es verdadero mientras haya UN punto de rastro en la cola (`rastroEnCola`, que enciende `encolar()` y sólo corrige el final de un vaciado, `api.js:846-848`) o mientras dure una espera pedida por el servidor.
- La cola se vacía por `ubicacion/lote` de a 100 (`api.js:924-1001`), pero el vaciado lo dispara un **temporizador**: `pedirVaciado()` programa `setTimeout` a 1 s (`terreno-nativo.js:674-686`), y si un vaciado termina con algo pendiente reprograma a 60 s (`:660-664`, `ESPERA_ENTRE_REINTENTOS`) y mientras ese reloj exista `pedirVaciado()` no adelanta nada (`:683-685`).
- Todo sale por `fetch` del WebView (`api.js:358-367`) con tope `AbortSignal.timeout(15_000)`, que también es un temporizador.

**Por qué 469 de 517 puntos del piloto llegaron con más de 2 minutos de atraso y sólo 42 en vivo.** No es el límite del servidor: `terreno-rastro` permite 300 puntos sueltos y 30 lotes por minuto (`AppServiceProvider.php:584-590`), muy por encima de un punto cada 2 s. Son dos cosas, una encima de la otra:

1. *El diseño «un POST en vuelo y el resto a la cola» cede a la cola con facilidad* (confirmado en el código): basta que un punto llegue mientras el anterior sigue en vuelo -con brechas de 2 s y una red móvil, es frecuente- para que entre a la cola; desde ahí `rastroAtascado()` manda a la cola TODO lo que sigue hasta que un vaciado la deje vacía. Con la app al frente eso cuesta 1 a 2 s y no explica minutos.
2. *Con la pantalla apagada el WebView frena los temporizadores y las peticiones* (documentado por el propio plugin instalado, `node_modules/@capacitor-community/background-geolocation/README.md`, sección «Android»: «after 5 minutes in the background Android will throttle HTTP requests initiated from the WebView. The solution is to use a native HTTP plugin such as CapacitorHttp»). El oyente del GPS sigue corriendo -lo llama el servicio nativo-, pero su `fetch` no sale o no vuelve, el punto cae a la cola, y la cola depende de un `setTimeout` que tampoco corre a tiempo. El rastro queda guardado y sale junto cuando la app vuelve al frente (`appStateChange`, `terreno-nativo.js:694-700`) o cuando cambia la red (`:688-692`). Un patrullero lleva el teléfono bloqueado casi todo el turno: por eso casi todo llega atrasado y sólo lo de los primeros minutos (o con la pantalla encendida) llega en vivo.

La causa 2 **no se midió en un teléfono**: se deduce del código y de la documentación del plugin, y encaja con la proporción observada. Es un defecto y este plan lo corrige por dos lados: el lote lo dispara el punto que llega y no un reloj (Tarea 1), y el rastro sale por HTTP nativo, como ya hace el catálogo (`catalogo.ts:111-121`) (Tarea 3). Hay que comprobarlo en terreno con el APK nuevo (pantalla apagada 15 minutos en movimiento, y mirar `created_at - registrado_en`).

El mismo README pide además `android.useLegacyBridge: true` «to prevent location updates halting after 5 minutes in the background»; `capacitor.config.json` no lo tiene. Cambia el puente de todos los plugins: queda fuera de alcance, como decisión con prueba en teléfono.

**Dos teléfonos por turno: confirmado, hoy reportan los dos.** `turno.ts:2399-2400` llama a `arrancarGpsDelTurno()` en cualquier teléfono cuyo turno tenga patrulla, y `arranque-nativo.ts:213-241` no mira el rol. El servidor lo sabe (`PatrulleroController.php:676-681`: «dos teléfonos del mismo móvil mandan el mismo punto a la vez») y sólo descarta lecturas idénticas (`PosicionVehiculo::LECTURA_UNICA`); dos GPS distintos dan dos lecturas distintas, así que el rastro se duplica y zigzaguea. La app no puede decidir sola cuál reporta: `turno()` entrega a los ocupantes sin decir cuál es quien pregunta (`tipos.ts:88-92`, `PatrulleroController.php:388`). Elegir exige un dato nuevo del servidor y una regla de relevo (qué pasa si el teléfono elegido se queda sin batería): queda fuera de alcance, con la decisión listada.

**Qué falta:** enviar por lotes cada 10-15 s sin perder puntos ni el orden, que el envío no dependa de temporizadores del WebView, adelantar el rastro cuando la sala acaba de ver una acción, y sacar el rastro por HTTP nativo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una ventana de tiempo sobre la cola que ya existe y un transporte intercambiable de una sola función; `fijarTransporteDelRastro()` es inyección simple, sin jerarquía.

## Tarea 1

**El rastro sale por lotes cada 12 s, movido por el GPS y no por un reloj.**

Archivos: `resources/app-terreno/terreno-nativo.js`, `resources/app-terreno/terreno-nativo.d.ts`, `resources/app-terreno/terreno-nativo-por-lote.test.ts` (nuevo), `resources/app-terreno/terreno-nativo-rafaga.test.ts`, `resources/app-terreno/terreno-nativo-bateria.test.ts`.

Reglas (prototipadas y probadas; el detalle exacto está en `scratchpad/proto-posiciones-por-lote/terreno-nativo.diff`, del que esta tarea toma todo MENOS la suscripción a `alAccionEntregada`, que es de la Tarea 2):
1. Estado de módulo nuevo, junto a `envioDirectoEnVuelo`:
   ```js
   /** Cada cuánto sale el rastro acumulado, como mucho. */
   export const ESPERA_ENTRE_LOTES_MS = 12_000;

   /** Cuándo salió el último envío del rastro (directo o por lote), en ms. Cero: todavía ninguno. */
   let ultimoEnvioDelRastro = 0;

   /** Adelanta el envío del rastro acumulado: tras un pánico o una acción que la sala deba ver ya. */
   export function enviarRastroYa() {
       pedirVaciado?.(true);
   }
   ```
2. `reportarUbicacion()`: la condición para encolar (`:297`) suma la ventana: `envioDirectoEnVuelo || rastroAtascado() || Date.now() - ultimoEnvioDelRastro < ESPERA_ENTRE_LOTES_MS`. Al salir directo, `ultimoEnvioDelRastro = Date.now()` junto a `envioDirectoEnVuelo = true`; en el `catch`, `ultimoEnvioDelRastro = 0` antes de decidir si se encola (un envío que no llegó no abre ventana: así un 429 con `Retry-After: 7` se reintenta a los 7 s, no a los 12, y sin señal el primer intento de vaciado sale en seguida). Nada más cambia ahí: generación de sesión, batería y `capturado_en` quedan igual. Los 25 m del vigilante (`distanceFilter: 25`) NO se tocan.
3. `detenerGpsDeFondo()`: `ultimoEnvioDelRastro = 0` (el primer punto del turno siguiente sale directo).
4. `sincronizarCuandoSePueda()`:
   - Variable `noAntesDe = 0` (hasta cuándo no se insiste: lo que pidió el servidor o el minuto sin señal) y función `enviarLote = () => { ultimoEnvioDelRastro = Date.now(); return intentar(); }`.
   - Tras un vaciado: si `resultado.pendientes > 0`, `cuanto = esperaDelServidorMs() || ESPERA_ENTRE_REINTENTOS`, `noAntesDe = Date.now() + cuanto` y `programar(cuanto)` (igual que hoy); si no, `noAntesDe = 0` y, si hubo `pedidoEnVuelo`, se apaga y se llama a `pedirVaciado()`.
   - `pedirVaciado = (ya = false) => { … }`: con un vaciado en vuelo, sólo anota `pedidoEnVuelo` (como hoy). Si no, `falta = Math.max(esperaDelServidorMs('rastro'), noAntesDe - ahora, ya ? 0 : ultimoEnvioDelRastro + ESPERA_ENTRE_LOTES_MS - ahora)`. Con `falta <= 0` llama a `enviarLote()` EN EL ACTO (lo mueve el punto que llegó); si no, y sólo si no hay reloj (`reintento === null`), `reintento = setTimeout(enviarLote, Math.max(ESPERA_ANTES_DE_VACIAR, falta))` (el reloj queda para el tramo final, cuando el móvil se detuvo).
   - La espera del servidor y el minuto sin señal se respetan siempre, también con `ya = true`.
   - Los disparadores de red, de primer plano y el del arranque siguen llamando a `intentar()` como hoy.
5. `terreno-nativo.d.ts`: declarar `export declare const ESPERA_ENTRE_LOTES_MS: number;` y `export declare function enviarRastroYa(): void;`.
6. Nada de coordenadas en `console.*`. La cola sin señal (`api.js`), su tope de 500 puntos, el orden «acciones primero, rastro después» y el pánico a la cabeza no cambian.

Tests existentes que cambian, y sólo así (son el contrato viejo «cada punto sale directo»):
- `terreno-nativo-rafaga.test.ts`, «NO generan cuatrocientas peticiones…» (`:156-178`): después de la ráfaga, en vez de un solo `advanceTimersByTimeAsync(5_000)`:
  ```ts
        // El resto espera la ventana entre lotes (12 s) y sale junto.
        await vi.advanceTimersByTimeAsync(5_000);
        expect(rutasDe(pedidos)).toEqual(['ubicacion']);

        await vi.advanceTimersByTimeAsync(10_000);
  ```
  El resto de sus aserciones queda igual.
- `terreno-nativo-rafaga.test.ts`, «con la cola vacía y sin espera, el punto sale directo como siempre» (`:206-214`) pasa a:
  ```ts
    it('con la cola vacía y sin espera, el primer punto sale directo y el siguiente espera su lote', async () => {
        const pedidos = servidorFalso();

        await llegaPosicion(1);
        await llegaPosicion(2);

        expect(rutasDe(pedidos)).toEqual(['ubicacion']);
        expect(await leerCola()).toHaveLength(1);
    });
  ```
- `terreno-nativo-bateria.test.ts`, «un nivel que no es un número entre 0 y 1 no se manda» (`:143-150`): manda dos puntos directos seguidos; entre los dos, antes de `cuerpos = [];`, agregar:
  ```ts
        // Otro turno: el segundo punto de un mismo turno esperaría su lote.
        await detenerGpsDeFondo();
        await iniciarGpsDeFondo();
  ```
Los demás tests de la carpeta pasan sin tocarlos (comprobado en el prototipo, incluidos los de `Retry-After` y «un intento por minuto» sin señal).

Tests de aceptación — `resources/app-terreno/terreno-nativo-por-lote.test.ts` (archivo completo; con el prototipo pasan los seis):

```ts
/**
 * @vitest-environment node
 *
 * EL RASTRO EN MOVIMIENTO SALE POR LOTES.
 *
 * La app reporta cada 25 m: en movimiento, un punto cada 2 a 5 s, y cada uno era
 * una petición. Ahora el primer punto sale directo y los siguientes se juntan y
 * salen por `ubicacion/lote` cada `ESPERA_ENTRE_LOTES_MS`. El lote lo dispara el
 * propio punto que llega -no un temporizador, que el WebView frena con la
 * pantalla apagada-; el reloj queda sólo para el tramo final. Mismo arnés que
 * `terreno-nativo-rafaga.test.ts`.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

const nativo = vi.hoisted(() => ({
    alPosicion: null as null | ((posicion: unknown, error?: unknown) => Promise<void>),
}));

vi.mock('@capacitor/core', () => ({
    registerPlugin: (nombre: string) =>
        nombre === 'BackgroundGeolocation'
            ? {
                  addWatcher: async (_opciones: unknown, alPosicion: (posicion: unknown, error?: unknown) => Promise<void>) => {
                      nativo.alPosicion = alPosicion;

                      return 'vigilante-1';
                  },
                  removeWatcher: async () => {},
                  openSettings: async () => {},
              }
            : {},
}));
vi.mock('@capacitor/local-notifications', () => ({ LocalNotifications: {} }));
vi.mock('@capacitor/network', () => ({
    Network: { addListener: async () => ({ remove: async () => {} }), getStatus: async () => ({ connected: true }) },
}));
vi.mock('@capacitor/haptics', () => ({ Haptics: {}, ImpactStyle: {}, NotificationType: {} }));
vi.mock('@capacitor/camera', () => ({ Camera: {}, CameraResultType: {}, CameraSource: {} }));
vi.mock('@capacitor/app', () => ({ App: { addListener: async () => ({ remove: async () => {} }) } }));

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.has(clave) ? (this.#datos.get(clave) as string) : null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }
}

function ventanaNueva(): void {
    (globalThis as Record<string, unknown>).window = {
        localStorage: new AlmacenDePrueba(),
        Capacitor: { isNativePlatform: () => true },
        addEventListener(): void {},
        removeEventListener(): void {},
    };
}

ventanaNueva();

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { guardarServidor, guardarToken, leerCola, olvidarCola, olvidarEsperas } = await import('./api.js');
const { detenerGpsDeFondo, enviarRastroYa, ESPERA_ENTRE_LOTES_MS, iniciarGpsDeFondo, sincronizarCuandoSePueda } = await import('./terreno-nativo.js');

interface Pedido {
    ruta: string;
    cuerpo: string | null;
}

type Contestacion = number | 'sin-senal' | { estado: number; retryAfter?: string };

function servidorFalso(responder: (ruta: string) => Contestacion = () => 200): Pedido[] {
    const pedidos: Pedido[] = [];

    (globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
        const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');

        pedidos.push({ ruta, cuerpo: (opciones.body as string | undefined) ?? null });

        const contestacion = responder(ruta);

        if (contestacion === 'sin-senal') {
            throw new TypeError('Failed to fetch');
        }

        const estado = typeof contestacion === 'number' ? contestacion : contestacion.estado;
        const retryAfter = typeof contestacion === 'number' ? undefined : contestacion.retryAfter;

        return {
            ok: estado < 400,
            status: estado,
            headers: { get: (nombre: string) => (nombre.toLowerCase() === 'retry-after' ? (retryAfter ?? null) : null) },
            json: async () => (estado < 400 ? {} : { message: estado === 429 ? 'Too Many Attempts.' : `Error ${estado}` }),
        };
    };

    return pedidos;
}

const INICIO = Date.parse('2026-11-17T12:00:00.000Z');

/** Entrega al oyente del GPS el punto número `n`, con su propia hora de captura. */
function llegaPosicion(n: number): Promise<void> {
    return (nativo.alPosicion as (posicion: unknown) => Promise<void>)({
        latitude: -34.06 - n / 100000,
        longitude: -70.72,
        time: Date.now(),
    });
}

/** Las horas de captura de todos los puntos que llegaron al servidor, sueltos o en lote. */
function capturasEntregadas(pedidos: Pedido[]): string[] {
    return pedidos.flatMap((pedido) => {
        const cuerpo = JSON.parse(pedido.cuerpo ?? '{}') as { capturado_en?: string; puntos?: { capturado_en: string }[] };

        return pedido.ruta === 'ubicacion/lote' ? (cuerpo.puntos ?? []).map((p) => p.capturado_en) : [cuerpo.capturado_en as string];
    });
}

const rutasDe = (pedidos: Pedido[]): string[] => pedidos.map((pedido) => pedido.ruta);

beforeEach(async () => {
    vi.useFakeTimers({ now: INICIO });
    ventanaNueva();

    await detenerGpsDeFondo();
    await olvidarCola();
    olvidarEsperas();

    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');

    await iniciarGpsDeFondo();
});

afterEach(() => {
    vi.useRealTimers();
});

describe('en movimiento, el rastro sale por lotes y no punto a punto', () => {
    it('un minuto con un punto cada 3 s son a lo más 6 peticiones, y no se pierde ni repite ninguno', async () => {
        const pedidos = servidorFalso();

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        for (let n = 0; n < 20; n++) {
            await llegaPosicion(n);
            await vi.advanceTimersByTimeAsync(3_000);
        }

        await vi.advanceTimersByTimeAsync(ESPERA_ENTRE_LOTES_MS);

        // Antes: 20 peticiones (una por punto). Ahora: la primera directa y un lote cada 12 s.
        expect(pedidos.length).toBeLessThanOrEqual(6);
        expect(rutasDe(pedidos)[0]).toBe('ubicacion');
        expect(rutasDe(pedidos).filter((ruta) => ruta === 'ubicacion/lote').length).toBeGreaterThanOrEqual(4);

        const capturas = capturasEntregadas(pedidos);

        expect(capturas).toHaveLength(20);
        expect(new Set(capturas).size).toBe(20);
        expect(await leerCola()).toEqual([]);
    });

    it('el primer punto del turno sale en el acto: la sala ve el móvil sin esperar el lote', async () => {
        const pedidos = servidorFalso();

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        await llegaPosicion(1);

        expect(rutasDe(pedidos)).toEqual(['ubicacion']);
    });

    it('el lote lo dispara el punto que llega, sin depender de un temporizador', async () => {
        const pedidos = servidorFalso();

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        await llegaPosicion(1);
        await llegaPosicion(2);
        await llegaPosicion(3);

        // Con la pantalla apagada el WebView frena los temporizadores: acá no
        // corre ninguno, sólo pasa el tiempo.
        vi.setSystemTime(Date.now() + ESPERA_ENTRE_LOTES_MS + 1);

        await llegaPosicion(4);
        await vi.waitFor(async () => expect(await leerCola()).toEqual([]));

        expect(rutasDe(pedidos)).toEqual(['ubicacion', 'ubicacion/lote']);
        expect(capturasEntregadas(pedidos)).toHaveLength(4);
    });

    it('enviarRastroYa() adelanta el lote sin esperar la ventana', async () => {
        const pedidos = servidorFalso();

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        await llegaPosicion(1);
        await llegaPosicion(2);
        await llegaPosicion(3);

        expect(rutasDe(pedidos)).toEqual(['ubicacion']);

        enviarRastroYa();
        await vi.waitFor(async () => expect(await leerCola()).toEqual([]));

        expect(rutasDe(pedidos)).toEqual(['ubicacion', 'ubicacion/lote']);
    });

    it('enviarRastroYa() respeta la espera que pidió el servidor', async () => {
        const pedidos = servidorFalso(() => ({ estado: 429, retryAfter: '30' }));

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        await llegaPosicion(1);
        await llegaPosicion(2);

        enviarRastroYa();
        await vi.advanceTimersByTimeAsync(5_000);

        expect(pedidos).toHaveLength(1);
        expect(await leerCola()).toHaveLength(2);
    });

    it('sin señal sigue habiendo un solo intento por minuto aunque lleguen puntos', async () => {
        const pedidos = servidorFalso(() => 'sin-senal');

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        for (let n = 0; n < 10; n++) {
            await llegaPosicion(n);
            await vi.advanceTimersByTimeAsync(5_000);
        }

        // 50 s sin señal: el punto directo y un intento de vaciado.
        expect(pedidos).toHaveLength(2);
        expect(await leerCola()).toHaveLength(10);
    });
});
```

Verificación:
```
bash "$S/verificar.sh" posiciones-por-lote 1 --rojo 'npx vitest run resources/app-terreno/terreno-nativo-por-lote.test.ts'
bash "$S/verificar.sh" posiciones-por-lote 1 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" posiciones-por-lote 1 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" posiciones-por-lote 1 'npx tsc --noEmit'
```

Commit: `perf(terreno): el rastro sale por lotes cada 12 s, movido por el GPS y no por un temporizador`

## Tarea 2

**Una acción que llega a la central adelanta el rastro acumulado.**

Archivos: `resources/app-terreno/api.js`, `resources/app-terreno/api.d.ts`, `resources/app-terreno/terreno-nativo.js`, `resources/app-terreno/terreno-nativo-por-lote.test.ts`.

Reglas:
1. El enganche va en `api.js`, no en `turno.ts`: todas las acciones -las directas y las que salen de la cola- pasan por `pedir()`, y varios tests de `turno.ts` reemplazan `./terreno-nativo.js` entero (importar ahí un símbolo nuevo los rompe: comprobado en el prototipo). En `api.js`, antes de `pedir()`:
   ```js
   const oyentesDeAccionEntregada = new Set();

   /** Se suscribe a «una acción llegó a la central». Devuelve cómo desuscribirse. */
   export function alAccionEntregada(callback) {
       oyentesDeAccionEntregada.add(callback);

       return () => {
           oyentesDeAccionEntregada.delete(callback);
       };
   }

   function avisarAccionEntregada() {
       for (const oyente of oyentesDeAccionEntregada) {
           try {
               oyente();
           } catch {
               // El aviso es accesorio: no puede convertir en error una acción que sí llegó.
           }
       }
   }
   ```
   y en `pedir()`, justo antes del `return cuerpo;` final (sólo se llega ahí con respuesta correcta):
   ```js
       if (opciones.method === 'POST' && cupoDe(ruta) === 'acciones') {
           avisarAccionEntregada();
       }
   ```
   Mismo patrón que `alVersionBloqueada()`. Un `GET` (la relectura del turno cada 30 s) y las rutas del rastro no avisan.
2. `terreno-nativo.js`: importar `alAccionEntregada` de `./api.js` y, dentro de `sincronizarCuandoSePueda()`, `alAccionEntregada(enviarRastroYa);`. El pánico sale primero y sin esperar a nada, como hoy: el rastro va DESPUÉS de que el pánico llegó, nunca delante. Si la acción no llegó (sin señal) no se adelanta nada: tampoco hay red para el rastro.
3. `api.d.ts`: `export declare function alAccionEntregada(callback: () => void): () => void;`.

Tests de aceptación — en `terreno-nativo-por-lote.test.ts`, sumar `pedir` a lo que se importa de `./api.js` y agregar estos dos casos dentro del `describe` (antes de «enviarRastroYa() respeta la espera que pidió el servidor»):

```ts
    it('un pánico que llega a la central adelanta el rastro acumulado', async () => {
        const pedidos = servidorFalso();

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        await llegaPosicion(1);
        await llegaPosicion(2);
        await llegaPosicion(3);

        await pedir('panico', { method: 'POST', body: '{}' });
        await vi.waitFor(async () => expect(await leerCola()).toEqual([]));

        expect(rutasDe(pedidos)).toEqual(['ubicacion', 'panico', 'ubicacion/lote']);
    });

    it('leer el turno (GET) no adelanta nada', async () => {
        const pedidos = servidorFalso();

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        await llegaPosicion(1);
        await llegaPosicion(2);

        await pedir('turno');
        await vi.advanceTimersByTimeAsync(2_000);

        expect(rutasDe(pedidos)).toEqual(['ubicacion', 'turno']);
        expect(await leerCola()).toHaveLength(1);
    });
```

Verificación:
```
bash "$S/verificar.sh" posiciones-por-lote 2 --rojo 'npx vitest run resources/app-terreno/terreno-nativo-por-lote.test.ts'
bash "$S/verificar.sh" posiciones-por-lote 2 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" posiciones-por-lote 2 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" posiciones-por-lote 2 'npx tsc --noEmit'
```

Commit: `feat(terreno): un pánico o un cambio de estado que llega a la central adelanta el rastro`

## Tarea 3

**El rastro sale por HTTP nativo dentro del APK.**

Archivos: `resources/app-terreno/transporte-nativo.ts` (nuevo), `resources/app-terreno/transporte-nativo.test.ts` (nuevo), `resources/app-terreno/api.js`, `resources/app-terreno/api.d.ts`, `resources/app-terreno/ui/main.tsx`, `resources/app-terreno/andamiaje.test.ts`, `CHANGELOG.md`, `docs/DESPLIEGUE.md` (nota de verificación en terreno).

Reglas:
1. `transporte-nativo.ts` (archivo completo, probado en el prototipo):

```ts
/*
 * El rastro del GPS sale por HTTP NATIVO dentro del APK.
 *
 * Con la pantalla apagada Android frena las peticiones que nacen del WebView
 * (lo documenta el propio plugin del GPS: «after 5 minutes in the background
 * Android will throttle HTTP requests initiated from the WebView. The solution
 * is to use a native HTTP plugin such as CapacitorHttp»). El oyente del GPS
 * sigue corriendo, pero su `fetch` no sale: el punto vence a los 15 s y cae a
 * la cola. `CapacitorHttp` hace la petición desde el lado nativo, igual que ya
 * hace el catálogo (`catalogo.ts`).
 *
 * Devuelve lo mínimo de una `Response` que `pedir()` (api.js) usa.
 */
import { CapacitorHttp } from '@capacitor/core';

/** El mismo tope que `pedir()` le da a `fetch`. */
export const ESPERA_DEL_RASTRO_MS = 15_000;

export interface RespuestaMinima {
    ok: boolean;
    status: number;
    headers: { get(nombre: string): string | null };
    json(): Promise<unknown>;
}

export interface OpcionesDeTransporte {
    method?: string;
    headers?: Record<string, string>;
    body?: string | null;
}

export async function transporteNativo(url: string, opciones: OpcionesDeTransporte = {}): Promise<RespuestaMinima> {
    let respuesta: { status: number; data: unknown; headers?: Record<string, string> };

    try {
        respuesta = await CapacitorHttp.request({
            url,
            method: opciones.method ?? 'GET',
            headers: opciones.headers ?? {},
            data: typeof opciones.body === 'string' && opciones.body !== '' ? JSON.parse(opciones.body) : undefined,
            connectTimeout: ESPERA_DEL_RASTRO_MS,
            readTimeout: ESPERA_DEL_RASTRO_MS,
            disableRedirects: true,
        });
    } catch {
        // Sin el mensaje nativo a propósito: puede traer la URL. Este texto es
        // el que `reintentos.js` reconoce como «sin señal»: el punto se encola.
        throw new TypeError('Failed to fetch');
    }

    const cabeceras = respuesta.headers ?? {};
    const datos = respuesta.data;

    return {
        ok: respuesta.status >= 200 && respuesta.status < 300,
        status: respuesta.status,
        headers: {
            get(nombre: string): string | null {
                const clave = Object.keys(cabeceras).find((candidata) => candidata.toLowerCase() === nombre.toLowerCase());

                return clave === undefined ? null : String(cabeceras[clave]);
            },
        },
        json: async () => (typeof datos === 'string' ? JSON.parse(datos) : (datos ?? {})),
    };
}
```

2. `api.js`, antes de `pedir()`:
   ```js
   let transporteDelRastro = null;

   /** Fija (o quita, con `null`) el transporte del rastro. */
   export function fijarTransporteDelRastro(transporte) {
       transporteDelRastro = transporte;
   }
   ```
   con un comentario que diga por qué (pantalla apagada, sólo el rastro), y en `pedir()`:
   ```js
       const enviar = transporteDelRastro !== null && cupoDe(ruta) === 'rastro' ? transporteDelRastro : fetch;

       const respuesta = await enviar(`${base}/api/patrullero/${ruta}`, {
   ```
   El resto de `pedir()` (401, 426, 429 con `Retry-After`, mensajes) no cambia: trabaja sobre la respuesta mínima. El host sigue saliendo de `servidor()` (ya validado por `validarServidor()`): el transporte no decide a qué host conecta, y `disableRedirects: true` impide que una redirección lleve el token a otro lado.
3. `api.d.ts`: `export declare function fijarTransporteDelRastro(transporte: ((url: string, opciones: { method?: string; headers?: Record<string, string>; body?: string | null }) => Promise<{ ok: boolean; status: number; headers: { get(nombre: string): string | null }; json(): Promise<unknown> }>) | null): void;`.
4. `ui/main.tsx`: antes de `arrancarPuenteNativo();`, sólo dentro del APK:
   ```tsx
   import { fijarTransporteDelRastro } from '../api';
   import { esNativo } from '../terreno-nativo';
   import { transporteNativo } from '../transporte-nativo';

   // Con la pantalla apagada Android frena el `fetch` del WebView: el rastro sale por HTTP nativo.
   if (esNativo()) {
       fijarTransporteDelRastro(transporteNativo);
   }
   ```
   Se fija en el punto de entrada y no dentro de `api.js` ni de `arranque-nativo.ts` a propósito: casi todas las pruebas simulan `@capacitor/core` sin `CapacitorHttp` y con `isNativePlatform() === true`; si el transporte se eligiera solo, saldrían por un plugin que no existe.
5. Sólo el rastro (`ubicacion`, `ubicacion/lote`) cambia de transporte. Las acciones, las fotos y el audio siguen por `fetch`: se hacen con la app al frente.
6. `CHANGELOG.md` → «Cambiado» (app de terreno, APK siguiente): el rastro sale por lotes cada 12 s y por HTTP nativo; una acción que llega a la central lo adelanta. «**Al publicar el APK:** probar en un teléfono con la pantalla apagada 15 minutos en movimiento y comprobar que las posiciones llegan con menos de 30 s de atraso (`created_at - registrado_en` en `posiciones_vehiculo`); el servidor no necesita cambios (usa `ubicacion/lote`, que ya existe)». En `docs/DESPLIEGUE.md`, la misma comprobación en la sección «La app de terreno (APK)». Sin coordenadas ni nombres de personas en el texto.

Tests de aceptación.

`resources/app-terreno/transporte-nativo.test.ts` (archivo completo; con el prototipo pasan los cinco):

```ts
/**
 * @vitest-environment node
 *
 * EL RASTRO SALE POR HTTP NATIVO DENTRO DEL APK.
 *
 * Con la pantalla apagada Android frena el `fetch` del WebView; `CapacitorHttp`
 * pide desde el lado nativo. Acá se fija el contrato del transporte y que
 * `pedir()` lo usa SÓLO para el rastro.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

const nativo = vi.hoisted(() => ({ request: vi.fn() }));

vi.mock('@capacitor/core', () => ({ CapacitorHttp: { request: nativo.request } }));

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.has(clave) ? (this.#datos.get(clave) as string) : null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }
}

(globalThis as Record<string, unknown>).window = {
    localStorage: new AlmacenDePrueba(),
    Capacitor: { isNativePlatform: () => true },
    addEventListener(): void {},
    removeEventListener(): void {},
};

const { esperaDelServidorMs, fijarTransporteDelRastro, guardarServidor, guardarToken, olvidarEsperas, pedir, sePuedeReintentar } = await import('./api.js');
const { ESPERA_DEL_RASTRO_MS, transporteNativo } = await import('./transporte-nativo');

const porFetch: string[] = [];

beforeEach(async () => {
    nativo.request.mockReset();
    porFetch.length = 0;
    olvidarEsperas();

    (globalThis as Record<string, unknown>).fetch = async (url: string) => {
        porFetch.push(String(url));

        return { ok: true, status: 200, headers: { get: () => null }, json: async () => ({}) };
    };

    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
    fijarTransporteDelRastro(transporteNativo);
});

afterEach(() => {
    fijarTransporteDelRastro(null);
});

describe('el transporte nativo del rastro', () => {
    it('el lote viaja por CapacitorHttp, con el token, el cuerpo como objeto y el tope de 15 s', async () => {
        nativo.request.mockResolvedValue({ status: 200, data: { aceptados: 2, rechazados: 0 }, headers: {} });

        const respuesta = await pedir('ubicacion/lote', { method: 'POST', body: JSON.stringify({ puntos: [{ latitud: -34.06, longitud: -70.72 }] }) });

        expect(respuesta).toEqual({ aceptados: 2, rechazados: 0 });
        expect(porFetch).toEqual([]);
        expect(nativo.request).toHaveBeenCalledTimes(1);

        const pedido = nativo.request.mock.calls[0]![0] as { url: string; method: string; headers: Record<string, string>; data: unknown; connectTimeout: number; readTimeout: number; disableRedirects: boolean };

        expect(pedido.url).toBe('https://seguridad.municipalidadgraneros.cl/api/patrullero/ubicacion/lote');
        expect(pedido.method).toBe('POST');
        expect(pedido.headers.Authorization).toBe('Bearer token-del-turno');
        expect(pedido.data).toEqual({ puntos: [{ latitud: -34.06, longitud: -70.72 }] });
        expect(pedido.connectTimeout).toBe(ESPERA_DEL_RASTRO_MS);
        expect(pedido.readTimeout).toBe(ESPERA_DEL_RASTRO_MS);
        expect(pedido.disableRedirects).toBe(true);
    });

    it('el punto suelto también; lo que no es rastro sigue por fetch', async () => {
        nativo.request.mockResolvedValue({ status: 200, data: {}, headers: {} });

        await pedir('ubicacion', { method: 'POST', body: '{"latitud":-34.06,"longitud":-70.72}' });
        await pedir('turno');

        expect(nativo.request).toHaveBeenCalledTimes(1);
        expect(porFetch).toEqual(['https://seguridad.municipalidadgraneros.cl/api/patrullero/turno']);
    });

    it('un 429 nativo respeta el Retry-After, venga la cabecera en mayúsculas o en minúsculas', async () => {
        nativo.request.mockResolvedValue({ status: 429, data: { message: 'Espera.' }, headers: { 'retry-after': '7' } });

        const error = await pedir('ubicacion/lote', { method: 'POST', body: '{"puntos":[]}' }).catch((fallo: unknown) => fallo);

        expect((error as { estado: number }).estado).toBe(429);
        expect((error as { reintentarEnS: number }).reintentarEnS).toBe(7);
        expect(esperaDelServidorMs('rastro')).toBeGreaterThan(0);
        expect(sePuedeReintentar(error)).toBe(true);
    });

    it('si el lado nativo no conecta, es «sin señal»: se reintenta y el error no trae la URL', async () => {
        nativo.request.mockRejectedValue(new Error('Failed to connect to seguridad.municipalidadgraneros.cl/api/patrullero/ubicacion'));

        const error = await pedir('ubicacion', { method: 'POST', body: '{"latitud":-34.06,"longitud":-70.72}' }).catch((fallo: unknown) => fallo);

        expect(sePuedeReintentar(error)).toBe(true);
        expect((error as Error).message).not.toContain('municipalidadgraneros');
    });

    it('sin transporte fijado (el navegador, las pruebas de siempre) el rastro sigue por fetch', async () => {
        fijarTransporteDelRastro(null);

        await pedir('ubicacion', { method: 'POST', body: '{"latitud":-34.06,"longitud":-70.72}' });

        expect(nativo.request).not.toHaveBeenCalled();
        expect(porFetch).toHaveLength(1);
    });
});
```

En `resources/app-terreno/andamiaje.test.ts`, dentro de su `describe` y con su función `leer()` (la misma que usa en `:68`):

```ts
    it('el punto de entrada fija el transporte nativo del rastro sólo dentro del APK', () => {
        const entrada = leer('resources/app-terreno/ui/main.tsx');

        expect(entrada).toContain("from '../transporte-nativo'");
        expect(entrada).toMatch(/if \(esNativo\(\)\) \{\s*fijarTransporteDelRastro\(transporteNativo\);\s*\}/);
        // Antes de arrancar el puente: el primer punto del GPS ya sale por el transporte nativo.
        expect(entrada.indexOf('fijarTransporteDelRastro(transporteNativo)')).toBeLessThan(entrada.indexOf('arrancarPuenteNativo();'));
    });
```

Verificación:
```
bash "$S/verificar.sh" posiciones-por-lote 3 --rojo 'npx vitest run resources/app-terreno/transporte-nativo.test.ts resources/app-terreno/andamiaje.test.ts'
bash "$S/verificar.sh" posiciones-por-lote 3 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" posiciones-por-lote 3 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" posiciones-por-lote 3 'npx tsc --noEmit'
bash "$S/verificar.sh" posiciones-por-lote 3 'npm run app:build'
```

Commit: `fix(terreno): el rastro sale por HTTP nativo para que no se frene con la pantalla apagada`

## Tarea final

```
bash "$S/verificar.sh" posiciones-por-lote final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" posiciones-por-lote final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" posiciones-por-lote final 'npm run test:js'
bash "$S/verificar.sh" posiciones-por-lote final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" posiciones-por-lote final 'npx tsc --noEmit'
bash "$S/verificar.sh" posiciones-por-lote final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" posiciones-por-lote final './vendor/bin/pint --test'
bash "$S/verificar.sh" posiciones-por-lote final 'red-team-fuzzer .'
bash "$S/verificar.sh" posiciones-por-lote final 'universal-pattern-detector --with-semgrep .'
```

Este plan no toca UI pública ni de consola (no cambia ninguna pantalla de la app): no lleva specs de Playwright. Si un test de la carpeta `resources/app-terreno/` distinto de los tres nombrados en la Tarea 1 falla por esperar «un punto, una petición», es el mismo contrato viejo: ajústalo igual que aquellos y dilo en el commit; no relajes aserciones de otra cosa (cola, pánico, sesión, Ley 21.719).

## Fuera de alcance

- **Servidor, panel y sala**: van en el plan `posiciones-en-vivo`. Este plan no cambia ningún endpoint: usa `POST ubicacion` y `POST ubicacion/lote` tal como están.
- **Que un solo teléfono por turno reporte posición.** Confirmado que hoy reportan todos (ver diagnóstico). Exige que `turno()` diga a cada teléfono si le toca reportar y una regla de relevo cuando el teléfono elegido deja de reportar. Decisión de César; después, un plan de servidor + app.
- **`android.useLegacyBridge: true` en `capacitor.config.json`**, que el plugin del GPS pide para que las posiciones no se detengan a los 5 minutos en segundo plano. Cambia el puente de todos los plugins: requiere prueba en teléfono antes de decidir.
- **Cambiar los 25 m o agregar un intervalo de tiempo al vigilante**: el rastro conserva su resolución.
- **Subir la versión del APK, compilarlo, firmarlo y publicarlo en el catálogo**: es el flujo de publicación, no este plan.
- **La pausa ocasional de 60 s** cuando un vaciado termina justo mientras entra un punto (`pendientes > 0` sin que nada haya fallado, `terreno-nativo.js:660-664`): existe hoy y no empeora; distinguirla de un fallo real exige que `vaciarCola()` informe si se detuvo por error.
- **Acciones, fotos y audio por HTTP nativo**: sólo el rastro se envía con la pantalla apagada.
- **Medir en terreno** que el atraso baja (pantalla apagada 15 minutos): es la verificación manual que acompaña la publicación del APK; queda anotada en `CHANGELOG.md` y `docs/DESPLIEGUE.md`.

PLAN_LISTO
