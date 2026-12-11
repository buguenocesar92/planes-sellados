# Plan

La app de terreno deja de repintar la pantalla entera cuando nada cambió, pinta el turno (y su PÁNICO) a los 2 s aunque la central no conteste, aligera el JS que se interpreta al arrancar y suma una medición mínima, sin datos personales, de arranque y envío de acciones. Sólo `resources/app-terreno/`, un endpoint chico y un interruptor apagado; lo de la app va en el APK siguiente.

## Diagnóstico

Leído en `/tmp/ai-worktrees/seguridad-integracion-5` (= `develop`, `39b2d20e`) y medido con un prototipo fuera del repo: `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/proto-rendimiento-app-terreno/` (copia de `resources/app-terreno/` con los cambios de las Tareas 1, 2, 3 y 5; `turno.diff`, `api.diff`, `tiempo-real.diff` son el diff exacto contra `develop`). Los tests de este plan se corrieron ahí: rojo contra `develop`, verde con el cambio. Sin build ni Gradle (memoria del servidor): las cifras del bundle salen del `capacitor-www/` ya construido del árbol de referencia (18-nov 22:09) y de `esbuild --minify` de los paquetes sueltos.

**1. Re-render de la pantalla entera sin cambios (fluidez y batería).**
- `ui/Terreno.tsx:52-55`: la RAÍZ lee el store entero (`useEstadoDeTerreno`, `useHayRed`, `useGps`, `useAvisos` → `useSyncExternalStore(suscribir, leerEstado)`, `ui/hooks.ts:39-41`). No hay `memo` ni `lazy` en `resources/app-terreno/ui` (grep vacío): cada aviso del store repinta todo el árbol del turno (`PantallaDeTurno`, `IncidenteAsignado` de 24 KB, etc.).
- `turno.ts:1365-1390` (`escribir`): reemplaza el objeto y avisa SIEMPRE, aunque los valores sean iguales.
- `turno.ts:1584-1587` (`anotarPeticion`): dos `escribir` seguidos (`ultimaPeticion` y `conexion`) en cada lectura buena.
- `turno.ts:2508-2550` (`cargarTurno`): cada sondeo escribe `patrulla`, `dotacion`, `incidente`, `resumen`… recién salidos de `JSON.parse`: referencias nuevas con los mismos datos. Medido (test de la Tarea 1 contra `develop`): **releer un turno idéntico = 3 avisos**; `comprobar()` (`arranque-nativo.ts:175-189`, cada 30 s sin tiempo real y 60 s con él) suma `anotarRed` (2 avisos) y `escribirCampo` (1): ~6 repintados completos por sondeo sin novedad.
- `arranque-nativo.ts:221-234` + `turno.ts:4796-4805`: **cada punto del GPS** escribe `posicionPropia` (siempre distinta) y revalida permisos con un `escribir` aunque no cambien: **2 repintados completos por punto** (medido: 2 puntos = 2 avisos de `anotarPosicion`; permisos y red iguales = 3 avisos). Con `distanceFilter: 25` (`terreno-nativo.js:97-106`) a 40 km/h es un punto cada ~2,3 s: del orden de 3.000 repintados por hora de patrullaje, también con la pantalla apagada (el callback del plugin corre en el WebView). `posicionPropia` sólo la dibuja el croquis de un incidente en camino (`ui/IncidenteAsignado.tsx:335-344`, `ui/PantallaDeTurno.tsx:201`).
- Los planes del rastro (`posiciones-por-lote`, `rastro-nativo-*`, `un-reportero-por-turno`) cambian CÓMO sale el punto, no esto: ninguno toca `escribir` ni `anotarPosicion` (grep en los cuatro planes).

**2. Arranque en frío: 15 s sin PÁNICO con señal mala.**
- `turno.ts:2356-2376` (`iniciar`) espera `cargarTurno()`; mientras, `pantalla === 'cargando'` y `ui/Terreno.tsx:193-202` pinta sólo «Cargando…», sin botón de pánico.
- `api.js:462-480` (`pedir`): tope `AbortSignal.timeout(15_000)`. La instantánea del turno (`instantanea.ts`) recién se usa en la rama de error (`turno.ts:2725-2744`). Con una red que no rechaza ni contesta (antena saturada, túnel) son **hasta 15 s sin pánico** tras reabrir la app. Medido con el test de la Tarea 2 contra `develop`: a los 2 s sigue `'cargando'`.

**3. JS inicial.** `capacitor-www/assets/index-DqOwJB2D.js`: **503.258 B (152.449 B gzip)**, un solo chunk; CSS 25.985 B; los cinco `web-*.js` (0,8-3,4 KB) son los fallbacks web de plugins de Capacitor, ya separados. Composición estimada con `esbuild --minify`: React + react-dom ≈ 222.653 B (44 %); **laravel-echo + pusher-js ≈ 74.934 B (15 %, 21.557 B gzip)**; el resto ≈ 205 KB es la app (`turno.ts` sola son 197 KB de fuente). Echo/Pusher entran estáticos por `tiempo-real.js:1-2` y sólo se usan en `conectar()` (`tiempo-real.js:100-145`), después de `GET /turno` y `GET` de la configuración de Reverb. Dentro del APK no hay descarga: la ganancia es de interpretación/compilación en el arranque, no de red. maplibre, motion, driver.js, html5-qrcode, axios, Inertia y Tailwind **no** están en el bundle de terreno (grep sobre el bundle).
- Escudo: `resources/app-terreno/logo-graneros.png` 331×384, **103.250 B**, se dibuja a 24 px (`ui/Marco.tsx:83`, en todas las pantallas) y 64 px (ingreso). Re-exportado desde la fuente oficial a 225×256 WebP: **14.396 B**.
- Fuentes: ninguna `@font-face` en `ui/terreno.css` (usa `var(--fuente)` del sistema). No es problema.

**4. Red.** Sondeo adaptativo correcto (`arranque-nativo.ts:50-52`: 60 s con tiempo real, 30 s sin él, nada en segundo plano). `cache: 'no-store'` deliberado (`api.js:466-474`). Compresión `encode zstd br gzip` en `docker/Caddyfile:50`. `GET /turno` (`PatrulleroController.php` `turno()`) acota el resumen con `MAXIMO_DEL_RESUMEN`. Cascada al abrir turno (`cargarTurno` → `escucharCentral` → `tipos-procedimiento` → `procedimientos/en-curso`) es secuencial pero ya protegida (`tiposProcedimiento.length === 0`, `procedimientoBuscadoEn`), y va DESPUÉS de pintar. No hay N+1 de peticiones por sondeo. Menor, no se toca: `guardarInstantanea` escribe Preferences en cada sondeo (`turno.ts:2558`).

**5. Android.** `android/app/build.gradle:51-55`: `minifyEnabled false` (sin R8) en release; `minSdkVersion 24`, `targetSdk 36` (`android/variables.gradle`); `hardwareAccelerated` por defecto (true desde API 14); `useLegacyBridge` no se fija (false por defecto, correcto); un solo servicio propio en primer plano (`ServicioDeGrabacion`, tipo micrófono, sólo mientras graba) más el del plugin de GPS. Splash: PNG de hasta 307 KB por densidad (`res/drawable-*-xxxhdpi/splash.png`). Nada de esto se puede medir sin compilar: queda fuera de alcance (ver abajo).

**6. Medición.** No hay instrumentación de rendimiento: ni del arranque ni de cuánto tarda una acción en llegar. `X-Terreno-Version` ya viaja en cada petición (`api.js:181-185`, `ExigirVersionMinimaDeTerreno::versionDeclarada`).

**Dependencias y choques.** `api.js` y `ui/main.tsx` también cambian en `feature/claude-posiciones-en-vivo-20261118` (transporte del rastro): las Tareas 3 y 5 tocan pocas líneas de esos archivos; si esa rama ya se integró, resolver el choque conservando ambas cosas. Ninguna tarea toca `terreno-nativo.js`, `arranque-nativo.ts` ni el envío del rastro.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son guardas y cargas diferidas sobre el store y el puente existentes; el medidor es un callback inyectado igual que `fijarIdentidadDelTelefono` (`api.js:220`).

## Tarea 1

**El store sólo avisa cuando cambia algo de verdad.** Corrección de rendimiento sin cambio funcional: sin interruptor.

Archivos: `resources/app-terreno/turno.ts`, `resources/app-terreno/store-sin-avisos-vacios.test.ts` (nuevo), `CHANGELOG.md`.

1. En `turno.ts`, antes de `export function escribir(` (`:1365`), agregar y exportar `igualesEnDatos(a: unknown, b: unknown): boolean`: `Object.is` para primitivos; arreglos por largo y elemento a elemento; objetos SOLO si ambos son planos (prototipo `Object.prototype` o `null`) por claves y valores recursivos; cualquier otra cosa (Blob, Date, Map) → `false` (ante la duda, se avisa).
2. En `escribir()`, después de armar `conSuUrgencia` (sin tocar esa lógica), quedarse sólo con las claves cuyo valor NO es `igualesEnDatos` al actual; si no queda ninguna, `return` sin avisar; si queda alguna, `estado = { ...estado, ...efectivos }` y avisar. Así un valor igual conserva la referencia vieja y `useSyncExternalStore` no repinta.
3. En `accionesDelTurno.anotarPosicion` (`:4796-4805`), escribir `posicionPropia` sólo si `estado.patrulla !== null && rutaSeguidaDe !== null` (incidente en camino: el único que la dibuja es `CroquisDelDestino`). `alMoverseLaPatrulla` sigue igual.
4. CHANGELOG, «Cambiado»: «La app de terreno ya no repinta la pantalla entera con cada sondeo sin novedades ni con cada punto del GPS: menos trabajo y batería con la pantalla encendida y apagada. Sin cambios visibles. Va en el APK siguiente. Candado: `resources/app-terreno/store-sin-avisos-vacios.test.ts`.»

Código de referencia: `proto-rendimiento-app-terreno/turno.diff` (bloques de `igualesEnDatos`, `escribir` y `anotarPosicion`).

Test de aceptación (nuevo, `resources/app-terreno/store-sin-avisos-vacios.test.ts`; rojo contra `develop` con 3/5 fallos — «expected 3 to be 0», «expected 3 to be 0», «expected 2 to be 0» —, verde con el cambio):

```ts
/**
 * @vitest-environment node
 *
 * RENDIMIENTO: el store no despierta a React cuando nada cambió.
 *
 * `Terreno` (la raíz) lee el store entero con `useSyncExternalStore`: cada
 * aviso de `escribir()` repinta TODA la pantalla del turno. Antes avisaban
 * igual el sondeo de `GET /turno` sin novedades (cada 30-60 s), la
 * revalidación de permisos de cada punto del GPS y el punto mismo aunque no
 * hubiera croquis que lo dibujara.
 */
import { beforeEach, describe, expect, it, vi } from 'vitest';

vi.mock('./terreno-nativo.js', () => ({
    esNativo: () => false,
    detenerGpsDeFondo: async (): Promise<void> => {},
    avisarIncidente: async (): Promise<void> => {},
    cancelarAvisosDe: async (): Promise<void> => {},
    vibrarToque: async (): Promise<void> => {},
    iniciarGpsDeFondo: async (): Promise<void> => {},
    permisoDeUbicacionDeFondo: async () => 'concedido',
    pedirUbicacionDeFondo: async () => 'concedido',
    abrirAjustesDeLaApp: async (): Promise<void> => {},
    permisoDeAvisos: async () => 'concedido',
    pedirPermisoDeAvisos: async (): Promise<void> => {},
    vibrarAviso: async (): Promise<void> => {},
    tomarFoto: async () => 'data:image/jpeg;base64,FOTO',
    hayRed: async () => true,
    sincronizarCuandoSePueda: (): void => {},
    alVolverAlPrimerPlano: (): void => {},
    soporteDeGrabacion: async () => 'desconocido',
    permisoDeMicrofono: async () => 'desconocido',
    pedirPermisoDeMicrofono: async () => 'desconocido',
    estadoDeGrabacion: async () => ({ grabando: false, grabacionId: null, msTranscurridos: 0, tramosPendientes: 0, soportado: false }),
    detenerGrabacion: async () => ({ tramos: 0 }),
    borrarTodoElAudio: async (): Promise<void> => {},
    borrarTramoDeAudio: async (): Promise<void> => {},
    leerTramoDeAudio: async () => '',
    alTramoListo: (): void => {},
    alGrabacionInterrumpida: (): void => {},
    alAvisoDeTope: (): void => {},
}));

vi.mock('./tiempo-real.js', () => ({
    conectar: async () => null,
    escucharTurno: (): void => {},
    dejarTurno: (): void => {},
    estadoDeConexion: () => 'desconectado',
    escucharPatrullero: (): boolean => true,
    dejarPatrullero: (): void => {},
    alCambiarConexion: () => (): void => {},
    reintentosDeConexion: () => ({ intentos: 0, tope: 8, agotado: false }),
}));

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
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
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { guardarServidor, guardarToken } = await import('./api.js');
const { accionesDelTurno, leerEstado, restablecerParaPruebas, suscribir } = await import('./turno.js');

const PATRULLA = {
    id: 5,
    codigo: 'M-03',
    nombre: 'Móvil 3',
    estado: 'disponible',
    estado_label: 'Disponible',
    disponible: true,
    es_mixto: false,
    grabacion_habilitada: false,
    en_cola: 0,
    senal: { estado: 'al_dia', hace_s: 12 },
    checklist_salida: { radio: true, chaleco: true, luces_sirena: true, combustible: true, botiquin: true, extintor: true, odometro: true, registrada_en: '2026-10-03T07:55:00-03:00' },
};

/** Un turno sin incidente: lo que se relee decenas de veces en ocho horas sin que nada cambie. */
const TURNO_SIN_NOVEDAD = {
    patrulla: PATRULLA,
    dotacion: [{ nombre: 'Conductora de prueba', rol: 'conductor', rol_label: 'Conductor' }],
    ronda: null,
    incidente: null,
    dictados: [],
    central: { telefono: '+56700000000' },
    resumen: { incidentes: [], procedimientos: [], rondas: [] },
    panico_propio: null,
};

/** Cada respuesta es un objeto NUEVO, como el `JSON.parse` de verdad: igual en datos, distinto en referencia. */
function servidorConTurno(cuerpo: Record<string, unknown>): void {
    (globalThis as Record<string, unknown>).fetch = async (url: string) => {
        if (String(url).endsWith('/tipos-procedimiento')) {
            return { ok: true, status: 200, json: async () => ({ tipos: [{ id: 1, nombre: 'Control' }] }) };
        }

        if (String(url).endsWith('/procedimientos/en-curso')) {
            return { ok: true, status: 200, json: async () => ({ procedimiento: null }) };
        }

        return { ok: true, status: 200, json: async () => structuredClone(cuerpo) };
    };
}

function contarAvisos(): { cuantos: () => number } {
    let avisos = 0;
    suscribir(() => {
        avisos++;
    });

    return { cuantos: () => avisos };
}

beforeEach(async () => {
    (globalThis as Record<string, unknown>).window = {
        ...((globalThis as Record<string, unknown>).window as object),
        localStorage: new AlmacenDePrueba(),
    };
    restablecerParaPruebas();
    await guardarServidor('https://central.invalid');
    await guardarToken('token-de-prueba');
});

describe('el store sólo avisa cuando cambia algo', () => {
    it('releer un turno idéntico no avisa ni una vez', async () => {
        servidorConTurno(TURNO_SIN_NOVEDAD);
        await accionesDelTurno.cargarTurno();

        const antes = leerEstado();
        const contador = contarAvisos();

        await accionesDelTurno.cargarTurno();

        expect(contador.cuantos()).toBe(0);
        // Y la pantalla conserva las mismas referencias: nada que reconciliar.
        expect(leerEstado()).toBe(antes);
    });

    it('un turno que sí cambió avisa y deja el dato nuevo', async () => {
        servidorConTurno(TURNO_SIN_NOVEDAD);
        await accionesDelTurno.cargarTurno();

        const contador = contarAvisos();
        servidorConTurno({ ...TURNO_SIN_NOVEDAD, patrulla: { ...PATRULLA, disponible: false, estado: 'ocupada' } });

        await accionesDelTurno.cargarTurno();

        expect(contador.cuantos()).toBeGreaterThan(0);
        expect(leerEstado().disponible).toBe(false);
        expect(leerEstado().patrulla?.estado).toBe('ocupada');
    });

    it('revalidar permisos que no cambiaron no avisa', () => {
        accionesDelTurno.anotarPermisos({ permisoDeFondo: 'concedido', errorDelGps: null });
        const contador = contarAvisos();

        accionesDelTurno.anotarPermisos({ permisoDeFondo: 'concedido', errorDelGps: null });
        accionesDelTurno.anotarRed(leerEstado().red);

        expect(contador.cuantos()).toBe(0);
    });

    it('un punto del GPS sin incidente en camino no repinta: no hay croquis que lo use', async () => {
        servidorConTurno(TURNO_SIN_NOVEDAD);
        await accionesDelTurno.cargarTurno();
        const contador = contarAvisos();

        accionesDelTurno.anotarPosicion(-34.07, -70.72);
        accionesDelTurno.anotarPosicion(-34.071, -70.721);

        expect(contador.cuantos()).toBe(0);
        expect(leerEstado().posicionPropia).toBeNull();
    });

    it('con un incidente en camino el punto sí llega al croquis', async () => {
        servidorConTurno({
            ...TURNO_SIN_NOVEDAD,
            incidente: {
                id: 77, folio: 'INC-77', tipo: 'Riña', prioridad: 'alta', estado: 'asignado', estado_label: 'Asignado',
                descripcion: 'x', direccion: 'x', latitud: -34.07, longitud: -70.72, asignado_en: null, recibido_en: null,
                rol: 'titular', transiciones: [],
            },
        });
        await accionesDelTurno.cargarTurno();

        accionesDelTurno.anotarPosicion(-34.08, -70.73);

        expect(leerEstado().posicionPropia).toEqual({ lat: -34.08, lng: -70.73 });
    });
});
```

Verificación:
```
bash "$S/verificar.sh" rendimiento-app-terreno 1 --rojo 'npx vitest run resources/app-terreno/store-sin-avisos-vacios.test.ts'
bash "$S/verificar.sh" rendimiento-app-terreno 1 'npx vitest run resources/app-terreno/store-sin-avisos-vacios.test.ts resources/app-terreno/turno.test.ts resources/app-terreno/turno-ruta-en-vivo.test.ts resources/app-terreno/turno-ruta.test.ts resources/app-terreno/arranque-nativo-posicion.test.ts resources/app-terreno/turno-arranque-sin-red.test.ts resources/app-terreno/ui/Terreno.test.tsx resources/app-terreno/ui/IncidenteAsignado-ola3.test.tsx'
bash "$S/verificar.sh" rendimiento-app-terreno 1 'npx tsc --noEmit'
```

Commit: `perf(terreno): el store no repinta la pantalla cuando los datos no cambiaron`

## Tarea 2

**Arranque en frío: si la central tarda más de 2 s, se pinta el turno de la instantánea (con su PÁNICO) mientras la lectura sigue.** Es la misma pantalla que la app ya pinta cuando `GET /turno` falla por red (`turno.ts:2725-2744`), adelantada de 15 s a 2 s; la primera respuesta de la central la pisa (también si dice que el turno se cerró). Se trata como corrección (ver «Decisiones» en la respuesta): sin interruptor, porque antes de esa primera respuesta la app no puede leer ninguno.

Archivos: `resources/app-terreno/turno.ts`, `resources/app-terreno/turno-arranque-con-central-lenta.test.ts` (nuevo), `CHANGELOG.md`.

1. En `turno.ts`, junto al store (antes de `const oyentes`), exportar `ESPERA_ANTES_DE_LA_INSTANTANEA_MS = 2000` y la función privada `pintarLaInstantaneaSiSigueCargando(generacion)`: no hace nada si `pantalla !== 'cargando'`, si ya hay `patrulla` o si `salioDesde(generacion)`; lee `leerInstantanea()` (error → `console.error` y nada); vuelve a comprobar las tres condiciones (la respuesta pudo llegar mientras se leía el teléfono) y, si la instantánea tiene patrulla, escribe en UN `escribir`: `patrulla` con `grabacion_habilitada: false`, `disponible`, `centralTelefono` (el del store si ya hay) y `pantalla: 'turno'`. Instantánea sin patrulla → no pinta nada (sigue «Cargando…»: no se inventa un «sin turno»).
2. En `iniciar()`, rama con token: `const generacion = generacionDeSesion()`; `setTimeout` de `ESPERA_ANTES_DE_LA_INSTANTANEA_MS` que llama a esa función; `await accionesDelTurno.cargarTurno()` dentro de `try`, `clearTimeout` en `finally`.
3. No tocar `cargarTurno()`: su rama de error ya respeta una `patrulla` presente (`estado.patrulla === null && …`) y su rama buena la reemplaza.
4. CHANGELOG, «Cambiado»: «App de terreno: al reabrirla con señal mala, el turno y el botón de PÁNICO aparecen a los 2 s (con lo último que el teléfono sabía del turno) en vez de esperar hasta 15 s a la central; la respuesta de la central, cuando llega, manda. Va en el APK siguiente. Candado: `resources/app-terreno/turno-arranque-con-central-lenta.test.ts`.»

Código de referencia: `proto-rendimiento-app-terreno/turno.diff` (bloques de `ESPERA_ANTES_DE_LA_INSTANTANEA_MS`, `pintarLaInstantaneaSiSigueCargando` e `iniciar`).

Test de aceptación (nuevo; rojo contra `develop` en «la espera es corta» y «con instantánea…» — `'cargando'` en vez de `'turno'` —; los otros dos son guardas que ya pasan y deben seguir pasando):

```ts
/**
 * @vitest-environment node
 *
 * ARRANQUE EN FRÍO CON SEÑAL MALA: el pánico no espera 15 s.
 *
 * Antes la app mostraba «Cargando…» (sin PÁNICO) hasta que `GET /turno`
 * contestaba o vencía su tope de 15 s (`api.js`, `AbortSignal.timeout`); recién
 * con el fallo usaba la instantánea. Con señal mala -una red que no rechaza ni
 * contesta- eran 15 s sin botón de pánico. Ahora, si la lectura tarda más de
 * `ESPERA_ANTES_DE_LA_INSTANTANEA_MS`, se pinta el turno de la instantánea
 * mientras la lectura sigue; la respuesta, cuando llega, manda.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import type { Patrulla } from './tipos.js';

vi.mock('./terreno-nativo.js', () => ({
    esNativo: () => false,
    detenerGpsDeFondo: async (): Promise<void> => {},
    avisarIncidente: async (): Promise<void> => {},
    cancelarAvisosDe: async (): Promise<void> => {},
    vibrarToque: async (): Promise<void> => {},
    iniciarGpsDeFondo: async (): Promise<void> => {},
    permisoDeUbicacionDeFondo: async () => 'concedido',
    pedirUbicacionDeFondo: async () => 'concedido',
    abrirAjustesDeLaApp: async (): Promise<void> => {},
    permisoDeAvisos: async () => 'concedido',
    pedirPermisoDeAvisos: async (): Promise<void> => {},
    vibrarAviso: async (): Promise<void> => {},
    tomarFoto: async () => 'data:image/jpeg;base64,FOTO',
    hayRed: async () => true,
    sincronizarCuandoSePueda: (): void => {},
    alVolverAlPrimerPlano: (): void => {},
    soporteDeGrabacion: async () => 'desconocido',
    permisoDeMicrofono: async () => 'desconocido',
    pedirPermisoDeMicrofono: async () => 'desconocido',
    estadoDeGrabacion: async () => ({ grabando: false, grabacionId: null, msTranscurridos: 0, tramosPendientes: 0, soportado: false }),
    detenerGrabacion: async () => ({ tramos: 0 }),
    borrarTodoElAudio: async (): Promise<void> => {},
    borrarTramoDeAudio: async (): Promise<void> => {},
    leerTramoDeAudio: async () => '',
    alTramoListo: (): void => {},
    alGrabacionInterrumpida: (): void => {},
    alAvisoDeTope: (): void => {},
}));

vi.mock('./tiempo-real.js', () => ({
    conectar: async () => null,
    escucharTurno: (): void => {},
    dejarTurno: (): void => {},
    estadoDeConexion: () => 'desconectado',
    escucharPatrullero: (): boolean => true,
    dejarPatrullero: (): void => {},
    alCambiarConexion: () => (): void => {},
    reintentosDeConexion: () => ({ intentos: 0, tope: 8, agotado: false }),
}));

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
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
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { guardarServidor, guardarToken } = await import('./api.js');
const { accionesDelTurno, leerEstado, restablecerParaPruebas, suscribir, ESPERA_ANTES_DE_LA_INSTANTANEA_MS } = await import('./turno.js');
const { guardarInstantanea } = await import('./instantanea.js');

const PATRULLA: Patrulla = {
    id: 5,
    codigo: 'M-03',
    nombre: 'Móvil 3',
    estado: 'disponible',
    estado_label: 'Disponible',
    disponible: true,
    es_mixto: false,
    grabacion_habilitada: true,
    en_cola: 0,
    senal: { estado: 'al_dia', hace_s: 12 },
    checklist_salida: { radio: true, chaleco: true, luces_sirena: true, combustible: true, botiquin: true, extintor: true, odometro: true, registrada_en: '2026-10-03T07:55:00-03:00' },
};

/** Una red que se traga la petición: ni contesta ni rechaza. */
function servidorMudo(): void {
    (globalThis as Record<string, unknown>).fetch = () => new Promise(() => {});
}

/** La central contesta al tiro: el turno ya se cerró. */
function servidorSinTurno(): void {
    (globalThis as Record<string, unknown>).fetch = async () => ({
        ok: true,
        status: 200,
        json: async () => ({ patrulla: null, incidente: null, mensaje: 'x', central: { telefono: null } }),
    });
}

function pantallasVistas(): string[] {
    const vistas: string[] = [];
    suscribir((estado) => {
        if (vistas.at(-1) !== estado.pantalla) {
            vistas.push(estado.pantalla);
        }
    });

    return vistas;
}

beforeEach(async () => {
    vi.useRealTimers();
    (globalThis as Record<string, unknown>).window = {
        ...((globalThis as Record<string, unknown>).window as object),
        localStorage: new AlmacenDePrueba(),
    };
    restablecerParaPruebas();
    await guardarServidor('https://central.invalid');
    await guardarToken('token-de-prueba');
});

afterEach(() => {
    vi.useRealTimers();
});

describe('arranque con la central lenta', () => {
    it('la espera es corta: muy por debajo del tope de 15 s de la petición', () => {
        expect(ESPERA_ANTES_DE_LA_INSTANTANEA_MS).toBeLessThanOrEqual(3000);
    });

    it('con instantánea, a los pocos segundos se ve el turno (y su pánico) aunque la central no conteste', async () => {
        await guardarInstantanea(PATRULLA, '+56700000000');
        servidorMudo();
        vi.useFakeTimers();

        void accionesDelTurno.iniciar();
        await vi.advanceTimersByTimeAsync(ESPERA_ANTES_DE_LA_INSTANTANEA_MS + 50);

        expect(leerEstado().pantalla).toBe('turno');
        expect(leerEstado().patrulla?.codigo).toBe('M-03');
        // La grabación la decide la central en línea: desde la instantánea, apagada.
        expect(leerEstado().patrulla?.grabacion_habilitada).toBe(false);
    });

    it('sin instantánea sigue esperando: no inventa un turno', async () => {
        servidorMudo();
        vi.useFakeTimers();

        void accionesDelTurno.iniciar();
        await vi.advanceTimersByTimeAsync(ESPERA_ANTES_DE_LA_INSTANTANEA_MS + 50);

        expect(leerEstado().pantalla).toBe('cargando');
        expect(leerEstado().patrulla).toBeNull();
    });

    it('con la central rápida la instantánea nunca se pinta: manda la respuesta', async () => {
        await guardarInstantanea(PATRULLA, '+56700000000');
        servidorSinTurno();
        const vistas = pantallasVistas();
        vi.useFakeTimers();

        void accionesDelTurno.iniciar();
        await vi.advanceTimersByTimeAsync(ESPERA_ANTES_DE_LA_INSTANTANEA_MS * 3);

        expect(leerEstado().pantalla).toBe('sin-turno');
        expect(vistas).not.toContain('turno');
    });
});
```

Verificación:
```
bash "$S/verificar.sh" rendimiento-app-terreno 2 --rojo 'npx vitest run resources/app-terreno/turno-arranque-con-central-lenta.test.ts'
bash "$S/verificar.sh" rendimiento-app-terreno 2 'npx vitest run resources/app-terreno/turno-arranque-con-central-lenta.test.ts resources/app-terreno/turno-arranque-sin-red.test.ts resources/app-terreno/turno.test.ts resources/app-terreno/borrado-al-salir.test.ts resources/app-terreno/ui/Terreno.test.tsx'
bash "$S/verificar.sh" rendimiento-app-terreno 2 'npx tsc --noEmit'
```

Commit: `fix(terreno): con la central lenta el turno y su pánico aparecen a los 2 s, no a los 15`

## Tarea 3

**El arranque no interpreta lo que no pinta: Echo/Pusher con `import()` y el escudo en WebP a su tamaño.**

Archivos: `resources/app-terreno/tiempo-real.js`, `resources/app-terreno/ui/Escudo.tsx`, `resources/app-terreno/index.html`, `resources/app-terreno/logo-graneros.webp` (nuevo), `resources/app-terreno/logo-graneros.png` (se borra), `tools/iconos-terreno/generar.sh`, `tests/Feature/MarcaMunicipalDelApkTest.php`, `tests/js/app-terreno-arranque-liviano.test.js` (nuevo), `CHANGELOG.md`.

1. `tiempo-real.js`: quitar `import Echo from 'laravel-echo'` e `import Pusher from 'pusher-js'` (`:1-2`). En `conectar()` cargarlos con `import('laravel-echo')` / `import('pusher-js')` dentro del mismo `Promise.all` que `servidor()` y `token()`, y volver a comprobar `eco !== null` tras el `await` (dos llamadas concurrentes no crean dos sockets). Diff exacto: `proto-rendimiento-app-terreno/tiempo-real.diff`. Vite deja Echo/Pusher en un chunk aparte dentro de `capacitor-www/assets/` (viaja en el APK; no hay red).
2. Escudo: generar `logo-graneros.webp` desde la fuente oficial con el mismo filtro que hoy, a 256 px de alto (64 px a densidad 3,5 = 224 px):
   `convert tools/iconos-terreno/escudo-graneros.png -filter Lanczos -resize x256 -strip PNG32:/tmp/escudo-256.png && cwebp -quiet -q 85 -alpha_q 100 /tmp/escudo-256.png -o resources/app-terreno/logo-graneros.webp` (medido: 225×256, 14.396 B). Cambiar `tools/iconos-terreno/generar.sh:94` para que produzca ese `.webp` (con `cwebp`) en vez del PNG, y su comentario `:20`. Borrar `resources/app-terreno/logo-graneros.png`. `ui/Escudo.tsx:6` importa `'../logo-graneros.webp'`; `index.html:8` usa `./logo-graneros.webp`.
3. `tests/Feature/MarcaMunicipalDelApkTest.php:30-31`: `.png` → `.webp` en las dos expectativas (el archivo existe; `Escudo.tsx` contiene `from '../logo-graneros.webp'`).
4. CHANGELOG, «Cambiado»: «App de terreno más liviana al arrancar: la conexión en tiempo real (Echo/Pusher, ~75 KB) se carga cuando hace falta y el escudo pasa de 103 KB a 14 KB. Va en el APK siguiente. Candado: `tests/js/app-terreno-arranque-liviano.test.js`.»

Test de aceptación (nuevo, `tests/js/app-terreno-arranque-liviano.test.js`; rojo contra `develop` en 2/3 — Echo/Pusher alcanzables desde `ui/main.tsx` y falta el `.webp` —, verde con el cambio):

```js
/**
 * El arranque en frío de la app de terreno no interpreta lo que no pinta.
 *
 * Todo el JS de la app viaja en UN archivo (`capacitor-www/assets/index-*.js`,
 * ~503 KB sin comprimir al 18-nov). Echo + Pusher son ~75 KB de eso y sólo
 * hacen falta cuando ya hay turno y la central dio la configuración del
 * socket: se cargan con `import()` dentro de `conectar()` (tiempo-real.js).
 * Este candado recorre los `import` ESTÁTICOS desde el punto de entrada y
 * falla si alguien vuelve a colgarlos del arranque.
 *
 * Se lee el código fuente y no el build: el build no corre en `node --test`
 * (no hay `capacitor-www/` en el CI de PR) y un candado que necesita compilar
 * es un candado que nadie corre.
 */
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { existsSync, readFileSync, statSync } from 'node:fs';
import { dirname, resolve } from 'node:path';

const RAIZ = resolve(import.meta.dirname, '../..');
const ENTRADA = resolve(RAIZ, 'resources/app-terreno/ui/main.tsx');

// `import x from 'y'`, `import 'y'`, `export { x } from 'y'`; NO `import type` ni `import('y')`.
const ESTATICO = /^\s*(?:import|export)\s+(?!type\b)(?:[^'"`;]*?\sfrom\s+)?['"]([^'"]+)['"]/gm;

function resolverRelativo(desde, especificador) {
    const base = resolve(dirname(desde), especificador);
    const candidatos = [base, base.replace(/\.js$/, '.ts'), base.replace(/\.js$/, '.tsx'), `${base}.ts`, `${base}.tsx`, `${base}.js`];

    return candidatos.find((ruta) => existsSync(ruta) && statSync(ruta).isFile()) ?? null;
}

function paquetesDelArranque() {
    const visitados = new Set();
    const paquetes = new Set();
    const pendientes = [ENTRADA];

    while (pendientes.length > 0) {
        const archivo = pendientes.pop();

        if (visitados.has(archivo)) {
            continue;
        }

        visitados.add(archivo);

        if (!/\.(ts|tsx|js)$/.test(archivo)) {
            continue;
        }

        for (const [, especificador] of readFileSync(archivo, 'utf8').matchAll(ESTATICO)) {
            if (especificador.startsWith('.')) {
                const destino = resolverRelativo(archivo, especificador);

                if (destino !== null) {
                    pendientes.push(destino);
                }
            } else {
                paquetes.add(especificador);
            }
        }
    }

    return { paquetes, archivos: visitados };
}

test('el recorrido encuentra el store y React (si no, el candado no mira nada)', () => {
    const { paquetes, archivos } = paquetesDelArranque();

    assert.ok([...archivos].some((ruta) => ruta.endsWith('/resources/app-terreno/turno.ts')));
    assert.ok(paquetes.has('react-dom/client'));
});

test('Echo y Pusher no se cargan en el arranque: llegan con import() al conectar', () => {
    const { paquetes } = paquetesDelArranque();
    const prohibidos = [...paquetes].filter((paquete) => /^(laravel-echo|pusher-js)(\/|$)/.test(paquete));

    assert.deepEqual(prohibidos, []);
    assert.match(readFileSync(resolve(RAIZ, 'resources/app-terreno/tiempo-real.js'), 'utf8'), /import\('pusher-js'\)/);
});

test('el escudo pesa lo que se dibuja (64 px a 3x), no 100 KB', () => {
    const escudo = resolve(RAIZ, 'resources/app-terreno/logo-graneros.webp');

    assert.ok(existsSync(escudo), 'falta resources/app-terreno/logo-graneros.webp');
    assert.ok(statSync(escudo).size <= 20 * 1024, `el escudo pesa ${statSync(escudo).size} bytes`);
});
```

Verificación:
```
bash "$S/verificar.sh" rendimiento-app-terreno 3 --rojo 'node --test tests/js/app-terreno-arranque-liviano.test.js'
bash "$S/verificar.sh" rendimiento-app-terreno 3 'node --test tests/js/app-terreno-arranque-liviano.test.js'
bash "$S/verificar.sh" rendimiento-app-terreno 3 'npx vitest run resources/app-terreno/tiempo-real-reconexion.test.ts resources/app-terreno/tiempo-real-canales.test.ts resources/app-terreno/turno-tiempo-real-en-vivo.test.ts resources/app-terreno/ui/useActualizacion.test.tsx resources/app-terreno/ui/Marco.test.tsx resources/app-terreno/ui/PantallaDeIngreso.test.tsx resources/app-terreno/ui/PantallaDeSegundoFactor.test.tsx resources/app-terreno/icono-del-apk.test.ts'
bash "$S/verificar.sh" rendimiento-app-terreno 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MarcaMunicipalDelApkTest.php'
```

Commit: `perf(terreno): Echo y Pusher se cargan al conectar y el escudo pasa a WebP de 14 KB`

## Tarea 4

**Servidor: `POST /api/patrullero/medicion` recibe la medición de la app, detrás del interruptor `medicion-de-terreno`, apagado.** No necesita APK nuevo. Sin migración.

Archivos: `config/features.php`, `app/Http/Controllers/Api/MedicionDeTerrenoController.php` (nuevo), `routes/api.php`, `tests/Feature/MedicionDeTerrenoTest.php` (nuevo), `docs/DESPLIEGUE.md`, `CHANGELOG.md`.

1. `config/features.php`: `'medicion-de-terreno' => false,` con un comentario de una línea. NO se agrega a `InterruptoresAdministrables` (`CambiadorDeInterruptoresTest.php:52` fija esa lista exacta): se enciende con `php artisan feature medicion-de-terreno encendida`.
2. Controlador invocable `final class MedicionDeTerrenoController extends Controller` (`App\Http\Controllers\Api`, igual que `VersionTerrenoController`):
   - Con `! Feature::active('medicion-de-terreno')`: `response()->json(['registrada' => false])` (200) sin validar ni registrar nada.
   - Encendido: `$request->validate([...])` con `arranque_ms` `nullable|integer|min:0|max:600000`; `webview` `nullable|integer|min:0|max:999`; `android` `nullable|integer|min:0|max:99`; `envios` `present|array|max:30`; `envios.*` `array:ruta,n,p50_ms,p95_ms`; `envios.*.ruta` `required|string|max:80|regex:/^[a-z\-\/:]+$/` (sin dígitos: ni un id se cuela); `envios.*.n` `required|integer|min:1|max:1000`; `envios.*.p50_ms` y `envios.*.p95_ms` `required|integer|min:0|max:600000`.
   - `Log::info('rendimiento-terreno', ['version' => ExigirVersionMinimaDeTerreno::versionDeclarada($request), 'arranque_ms' => …, 'webview' => …, 'android' => …, 'envios' => …])`: SIN usuario, turno, patrulla, IP ni modelo (Ley 21.719, minimización). Respuesta `response()->json(['registrada' => true], 202)`.
3. `routes/api.php`, dentro del grupo con turno (el de `Route::get('/turno', …)`, `:161-165`): `Route::post('/medicion', MedicionDeTerrenoController::class)->middleware('throttle:6,1,medicion-de-terreno')->name('medicion');` (hereda `auth:sanctum`, `throttle:terreno-acciones`, `SoloHabilidadDeTerreno`, `SoloPatrulleroConTurno`; `CuposDeTerrenoSeparadosTest` sigue verde: no es ruta de rastro y no usa `throttle:120,1`).
4. `docs/DESPLIEGUE.md`: sección corta «Medición de rendimiento de terreno»: qué guarda (sólo los números del registro `rendimiento-terreno`), cómo se enciende/apaga, y cómo leerla (`grep rendimiento-terreno` en el log del contenedor de la app).
5. CHANGELOG, «Agregado»: «Medición de rendimiento de la app de terreno (interruptor `medicion-de-terreno`, **nace apagado**). Encendido, el servidor registra cuánto tarda la app en mostrar la primera pantalla y cuánto tardan las acciones en llegar, por tipo de acción, con la versión de la app, de Android y del WebView; sin persona, turno, ids ni ubicación. **Al desplegar:** nada; no hay migraciones ni variables. Candado: `tests/Feature/MedicionDeTerrenoTest.php`.»

Test de aceptación (nuevo, `tests/Feature/MedicionDeTerrenoTest.php`; helpers comprobados: `Turno::abrir()` en `app/Models/Turno.php:440`, `RolOcupante::Conductor`, `Roles::OPERADOR`/`PATRULLERO`, `RolesSeeder`, `Sanctum::actingAs($u, ['terreno'])` como en `tests/Feature/DisponibilidadSinCarreraTest.php:36-46`; `Log::spy()` + `shouldHaveReceived(...)->withArgs(closure)` como en `tests/Feature/OsrmAjusteDeRecorridoTest.php:171-181`; `Feature::activate` como en `tests/Feature/TranscribirAudioTest.php:267`). No se corrió (sin Pest en este servidor por memoria): rojo esperado = 404 de la ruta inexistente.

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Http\Middleware\SoloPatrulleroConTurno;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Route;
use Laravel\Pennant\Feature;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * Medición de rendimiento de la app de terreno: dos números (arranque y envío
 * de acciones) y nada que identifique a nadie. Apagada no guarda nada.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $operador = User::factory()->create();
    $operador->assignRole(Roles::OPERADOR);

    $patrullero = User::factory()->create();
    $patrullero->assignRole(Roles::PATRULLERO);

    Turno::abrir([[$patrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $operador);

    Sanctum::actingAs($patrullero, ['terreno']);
});

/** @param  array<string, mixed>  $cambios
 *  @return array<string, mixed> */
function informeDeMedicion(array $cambios = []): array
{
    return array_merge([
        'arranque_ms' => 1830,
        'webview' => 131,
        'android' => 14,
        'envios' => [
            ['ruta' => 'incidentes/:id/aceptar', 'n' => 20, 'p50_ms' => 420, 'p95_ms' => 2100],
        ],
    ], $cambios);
}

it('apagada: contesta registrada=false y no registra nada', function () {
    Log::spy();

    $this->postJson('/api/patrullero/medicion', informeDeMedicion())
        ->assertOk()
        ->assertExactJson(['registrada' => false]);

    Log::shouldNotHaveReceived('info', fn (string $mensaje): bool => $mensaje === 'rendimiento-terreno');
});

it('encendida: registra sólo los números, la versión y nada que identifique', function () {
    Feature::activate('medicion-de-terreno');
    Log::spy();

    $this->postJson('/api/patrullero/medicion', informeDeMedicion(), ['X-Terreno-Version' => '10450'])
        ->assertStatus(202)
        ->assertExactJson(['registrada' => true]);

    Log::shouldHaveReceived('info')->withArgs(function (string $mensaje, array $contexto = []): bool {
        $claves = array_keys($contexto);
        sort($claves);

        return $mensaje === 'rendimiento-terreno'
            && $claves === ['android', 'arranque_ms', 'envios', 'version', 'webview']
            && $contexto['version'] === 10450
            && $contexto['arranque_ms'] === 1830
            && $contexto['envios'] === [['ruta' => 'incidentes/:id/aceptar', 'n' => 20, 'p50_ms' => 420, 'p95_ms' => 2100]];
    })->once();
});

it('rechaza una ruta con números: un id no se cuela en el registro', function () {
    Feature::activate('medicion-de-terreno');

    $this->postJson('/api/patrullero/medicion', informeDeMedicion([
        'envios' => [['ruta' => 'incidentes/77/aceptar', 'n' => 1, 'p50_ms' => 10, 'p95_ms' => 10]],
    ]))->assertUnprocessable()->assertJsonValidationErrors('envios.0.ruta');
});

it('rechaza campos de más en un envío', function () {
    Feature::activate('medicion-de-terreno');

    $this->postJson('/api/patrullero/medicion', informeDeMedicion([
        'envios' => [['ruta' => 'disponibilidad', 'n' => 1, 'p50_ms' => 10, 'p95_ms' => 10, 'latitud' => -34.07]],
    ]))->assertUnprocessable()->assertJsonValidationErrors('envios.0');
});

it('va en el grupo con turno, con el cupo de acciones y un tope propio', function () {
    $ruta = Route::getRoutes()->getByName('api.patrullero.medicion');

    expect($ruta)->not->toBeNull();

    $pila = $ruta->gatherMiddleware();

    expect($pila)->toContain('throttle:terreno-acciones', 'throttle:6,1,medicion-de-terreno', SoloPatrulleroConTurno::class);
});
```

Verificación:
```
bash "$S/verificar.sh" rendimiento-app-terreno 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MedicionDeTerrenoTest.php'
bash "$S/verificar.sh" rendimiento-app-terreno 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MedicionDeTerrenoTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/FeaturesNoSeFiltranEntreTestsTest.php'
bash "$S/verificar.sh" rendimiento-app-terreno 4 './vendor/bin/phpstan analyse --memory-limit=2G app/Http/Controllers/Api/MedicionDeTerrenoController.php'
```

Commit: `feat(terreno): endpoint de medición de rendimiento detrás de un interruptor apagado`

## Tarea 5

**App: medición mínima de arranque y de envío de acciones.** Va DESPUÉS de la Tarea 4. Si el servidor contesta `registrada: false` (apagado) la app deja de informar hasta reiniciarse: apagada cuesta una petición por arranque. Si contesta 404 (servidor sin la Tarea 4), también se calla. Lo medido no entra a la cola sin señal ni se reintenta.

Archivos: `resources/app-terreno/api.js`, `resources/app-terreno/api.d.ts`, `resources/app-terreno/medicion.ts` (nuevo), `resources/app-terreno/medicion.test.ts` (nuevo), `resources/app-terreno/ui/main.tsx`, `CHANGELOG.md`.

1. `api.js`: `fijarMedidorDePeticiones(medidor)` (mismo patrón que `fijarIdentidadDelTelefono`, `:220`); en `pedir()`, `const inicio = performance.now()` al entrar y, justo antes de `return cuerpo` (sólo respuestas `ok`) y sólo si el método no es `GET`, `medidorDePeticiones(ruta, performance.now() - inicio)` dentro de `try/catch` (un medidor que falla no tumba una acción que llegó). Declararlo en `api.d.ts` junto a `pedir`. Diff exacto: `proto-rendimiento-app-terreno/api.diff`.
2. `medicion.ts` nuevo (copia exacta en `proto-rendimiento-app-terreno/resources/app-terreno/medicion.ts`): `plantillaDeRuta()` (cada tramo numérico → `:id`, sin consulta), `anotarEnvio()` (ignora `medicion` y `ubicacion*`; hasta 50 muestras por plantilla; informa cada `ACCIONES_POR_INFORME = 20`), `vigilarElArranque(suscribir)` (la primera vez que `pantalla !== 'cargando'`, `arranque_ms = performance.now()`), `informar()` (sólo con `pantalla === 'turno'`, porque el endpoint exige turno; manda `arranque_ms` una vez, `webview` y `android` como número MAYOR sacado del user agent, y `envios` con `n`, `p50_ms`, `p95_ms`; nunca el modelo, el identificador ni el cuerpo de la petición), `reiniciarMedicionParaPruebas()`.
3. `ui/main.tsx`: tras `fijarIdentidadDelTelefono(...)`, `fijarMedidorDePeticiones(anotarEnvio)` y `vigilarElArranque(suscribir)` (importando `suscribir` de `../turno`). Una sola vez por vida del módulo, fuera de React (mismo motivo que `arrancarPuenteNativo`).
4. CHANGELOG, «Agregado»: «La app de terreno informa su tiempo de arranque y el de sus acciones al endpoint de medición (sólo si `medicion-de-terreno` está encendido). Va en el APK siguiente. Candado: `resources/app-terreno/medicion.test.ts`.»

Test de aceptación (nuevo, `resources/app-terreno/medicion.test.ts`; rojo contra `develop` porque no existen `medicion.ts` ni `fijarMedidorDePeticiones`; verde en el prototipo):

```ts
/**
 * @vitest-environment node
 *
 * MEDICIÓN EN TERRENO: dos números (arranque y envío de una acción), sin
 * datos personales, y una sola petición por arranque si el servidor la tiene
 * apagada.
 */
import { beforeEach, describe, expect, it } from 'vitest';

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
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
    addEventListener(): void {},
    removeEventListener(): void {},
};

Object.defineProperty(globalThis, 'navigator', {
    value: { userAgent: 'Mozilla/5.0 (Linux; Android 14; SM-A145M Build/UP1A; wv) AppleWebKit/537.36 (KHTML, like Gecko) Version/4.0 Chrome/131.0.6778.39 Mobile Safari/537.36' },
    configurable: true,
});

const { fijarMedidorDePeticiones, guardarServidor, guardarToken, pedir } = await import('./api.js');
const { ACCIONES_POR_INFORME, anotarEnvio, plantillaDeRuta, reiniciarMedicionParaPruebas, vigilarElArranque } = await import('./medicion.js');

type Llamada = { url: string; cuerpo: Record<string, unknown> | null };

/** El servidor de prueba: `registrada` es lo que contesta el endpoint de medición. */
function servidor(registrada: boolean): Llamada[] {
    const llamadas: Llamada[] = [];

    (globalThis as Record<string, unknown>).fetch = async (url: string, init?: RequestInit) => {
        llamadas.push({ url: String(url), cuerpo: typeof init?.body === 'string' ? (JSON.parse(init.body) as Record<string, unknown>) : null });

        return {
            ok: true,
            status: 200,
            json: async () => (String(url).endsWith('/medicion') ? { registrada } : { ok: true }),
        };
    };

    return llamadas;
}

const informes = (llamadas: Llamada[]): Llamada[] => llamadas.filter((llamada) => llamada.url.endsWith('/api/patrullero/medicion'));

/** Un store mínimo: sólo lo que `vigilarElArranque` necesita. */
function storeDePrueba(): { pasarA: (pantalla: string) => void; suscribir: (oyente: (estado: never) => void) => () => void } {
    const oyentes = new Set<(estado: never) => void>();

    return {
        pasarA: (pantalla) => {
            for (const oyente of oyentes) {
                oyente({ pantalla } as never);
            }
        },
        suscribir: (oyente) => {
            oyentes.add(oyente);

            return () => oyentes.delete(oyente);
        },
    };
}

const esperar = async (): Promise<void> => {
    for (let i = 0; i < 20; i++) {
        await Promise.resolve();
    }
};

beforeEach(async () => {
    reiniciarMedicionParaPruebas();
    fijarMedidorDePeticiones(anotarEnvio);
    await guardarServidor('https://central.invalid');
    await guardarToken('token-de-prueba');
});

describe('la plantilla de la ruta no lleva ids', () => {
    it('cambia cada número por :id y corta la consulta', () => {
        expect(plantillaDeRuta('incidentes/77/aceptar')).toBe('incidentes/:id/aceptar');
        expect(plantillaDeRuta('procedimientos/12/pasos/3?x=1')).toBe('procedimientos/:id/pasos/:id');
    });
});

describe('el medidor de api.js', () => {
    it('mide las acciones (POST) y no las lecturas', async () => {
        servidor(true);
        const vistas: string[] = [];
        fijarMedidorDePeticiones((ruta) => vistas.push(ruta));

        await pedir('turno');
        await pedir('incidentes/77/aceptar', { method: 'POST', body: '{}' });

        expect(vistas).toEqual(['incidentes/77/aceptar']);
    });
});

describe('el informe', () => {
    it('con turno: arranque y percentiles por plantilla, sin ids, sin modelo, sin coordenadas', async () => {
        const llamadas = servidor(true);
        const store = storeDePrueba();
        vigilarElArranque(store.suscribir);

        store.pasarA('turno');
        await esperar();

        for (let i = 0; i < ACCIONES_POR_INFORME; i++) {
            await pedir(`incidentes/${770 + i}/aceptar`, { method: 'POST', body: JSON.stringify({ latitud: -34.0712 }) });
        }
        await esperar();

        const enviados = informes(llamadas);
        expect(enviados).toHaveLength(2);
        expect(typeof enviados[0].cuerpo?.arranque_ms).toBe('number');
        expect(enviados[0].cuerpo?.webview).toBe(131);
        expect(enviados[0].cuerpo?.android).toBe(14);
        expect(enviados[1].cuerpo?.arranque_ms).toBeNull();
        expect(enviados[1].cuerpo?.envios).toEqual([
            expect.objectContaining({ ruta: 'incidentes/:id/aceptar', n: ACCIONES_POR_INFORME }),
        ]);

        const texto = JSON.stringify(enviados.map((informe) => informe.cuerpo));
        expect(texto).not.toMatch(/77\d|SM-A145M|34\.07|token/);
    });

    it('apagada en el servidor: una sola petición y después silencio', async () => {
        const llamadas = servidor(false);
        const store = storeDePrueba();
        vigilarElArranque(store.suscribir);

        store.pasarA('turno');
        await esperar();

        for (let i = 0; i < ACCIONES_POR_INFORME * 3; i++) {
            await pedir('disponibilidad', { method: 'POST', body: '{}' });
        }
        await esperar();

        expect(informes(llamadas)).toHaveLength(1);
    });

    it('sin turno no informa (el endpoint exige turno abierto)', async () => {
        const llamadas = servidor(true);
        const store = storeDePrueba();
        vigilarElArranque(store.suscribir);

        store.pasarA('sin-turno');
        await esperar();

        expect(informes(llamadas)).toHaveLength(0);
    });
});
```

Verificación:
```
bash "$S/verificar.sh" rendimiento-app-terreno 5 --rojo 'npx vitest run resources/app-terreno/medicion.test.ts'
bash "$S/verificar.sh" rendimiento-app-terreno 5 'npx vitest run resources/app-terreno/medicion.test.ts resources/app-terreno/api-miniatura.test.ts resources/app-terreno/api-version.test.ts resources/app-terreno/api-segundo-factor.test.ts resources/app-terreno/cola.test.ts resources/app-terreno/sin-voseo.test.ts'
bash "$S/verificar.sh" rendimiento-app-terreno 5 'npx tsc --noEmit'
```

Commit: `feat(terreno): la app mide su arranque y el envío de sus acciones, sin datos personales`

## Tarea final

Cada comando con `bash "$S/verificar.sh" rendimiento-app-terreno final '<cmd>'`:
```
bash "$S/verificar.sh" rendimiento-app-terreno final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" rendimiento-app-terreno final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" rendimiento-app-terreno final 'npm run test:js'
bash "$S/verificar.sh" rendimiento-app-terreno final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rendimiento-app-terreno final 'npx tsc --noEmit'
bash "$S/verificar.sh" rendimiento-app-terreno final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" rendimiento-app-terreno final './vendor/bin/pint --test'
bash "$S/verificar.sh" rendimiento-app-terreno final 'red-team-fuzzer .'
bash "$S/verificar.sh" rendimiento-app-terreno final 'universal-pattern-detector --with-semgrep .'
```
No toca UI pública ni de consola: sin Playwright. Después de integrar, construir el APK (`npm run app:build`) y anotar en el informe el tamaño del chunk inicial de `capacitor-www/assets/index-*.js` (hoy 503.258 B) y del nuevo chunk de Echo/Pusher.

## Fuera de alcance

- R8/`minifyEnabled true` en release (`android/app/build.gradle:51-55`): reduce el APK, pero con plugins propios registrados por reflexión (`MainActivity.java`) un error de reglas rompe la app en producción sin staging; exige compilar y probar en un teléfono. Plan aparte.
- Splash PNG de hasta 307 KB por densidad: sólo pesa en el APK y en el primer cuadro nativo; medir antes de tocar.
- Dividir pantallas con `React.lazy` (ingreso, segundo factor, procedimiento): rompe el render síncrono de ~100 tests de `ui/`; la ganancia sin red es de interpretación, a medir primero con la Tarea 5.
- El envío del rastro (lotes, HTTP nativo, captura nativa, un reportero por turno): tiene sus planes. La revalidación del permiso de ubicación por cada punto (`arranque-nativo.ts:229-233`, una llamada al puente nativo por punto) la reescribe `rastro-nativo-traspaso`; la Tarea 1 ya le quita el repintado.
- `guardarInstantanea` en cada sondeo (escritura de Preferences cada 30-60 s): costo bajo, no medido.
- ETag/304 en `GET /turno`: con la Tarea 1 una respuesta igual ya no repinta; el ahorro de bytes es chico con zstd/br.
- Tablero para leer la medición: por ahora `grep` del registro; decidir con datos.
- Cambiar la espera de la Tarea 2 (2 s) o volverla configurable desde el servidor.

PLAN_LISTO
