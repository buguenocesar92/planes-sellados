# seg-1311-doze-causa — por qué el rastro en Doze «llega» y no aparece, y que el job e2e-android quepa

Rama `release/claude-apk-1311-20261128`, HEAD `e52ba9a1`. Sin push ni PR. Sin tocar PHP.

## Diagnóstico

Evidencia del job 141253281916 (run 46190238534), dos intentos iguales:
`RASTRO pantalla apagada: fijaciones=36 perdidas=36 duplicadas=0 … doze=IDLE` y
`RASTRO diagnostico: recibidos=37 entregados=37 rechazados=0 descartados=0 desfase_s=-1.462`.

### 1. La hipótesis «misma `getTime()` repetida y deduplicada por el servidor» queda DESCARTADA por el código

- `android/app/src/main/java/cl/graneros/seguridad/terreno/ReglasDeCaptura.java:118-119`: `Filtro.acepta` rechaza toda lectura con `lecturaMs <= ultimaAceptadaMs`. Una lectura con el mismo `time` que la anterior **nunca entra a la cola**, así que no puede sumar en `recibidos` (`SubidaDeRastro.java:128`, solo cuenta lo que `cola.agregar` aceptó). Las 36 lecturas posteriores al punto 0 tenían horas **estrictamente crecientes**.
- `app/Models/PosicionVehiculo.php:40`: `LECTURA_UNICA = [turno_id, vehiculo_id, registrado_en, latitud, longitud]`. Con `registrado_en` distinto, el `upsert` de `Vehiculo.php:535` (y `:725`) **inserta** una fila nueva: no deduplica. El servidor no se comió nada.
- `ServicioDeRastro.java:218-220`: ya pide `Priority.PRIORITY_HIGH_ACCURACY` con intervalo fijo de 1 s (`ReglasDeCaptura.INTERVALO_MS`) y `setMinUpdateDistanceMeters(25)`. La parte (b) del pedido («HIGH_ACCURACY con intervalo fijo» y «no aceptar una lectura con el mismo time») **ya está**.

### 2. Las lecturas llegaron al servidor EN TIEMPO REAL, durante Doze

El artefacto `e2e-android-informe` del run anterior (46172639100, mismo spec, misma falla) trae `_temp/laravel.log` (salida de `php artisan serve`): `POST /api/patrullero/ubicacion/lote` cada ~5 s de 18:42:54 a 18:43:52, hueco de 63 s (el corte de red), dos lotes a las 18:44:55 (el drenaje) y de nuevo cada 5 s hasta 18:45:57; el reintento igual (18:48:25 → 18:51:28). Una petición por `geo fix`, con la pantalla apagada. Se descarta «llegaron tarde, al encender la pantalla». (El run de hoy no subió artefacto: la VM murió antes, ver §4.)

### 3. Lo que queda: las filas EXISTEN, pero no coinciden con ninguna fijación

- `e2e/android/medicion-del-rastro.ts:101-105` y `:127-147`: una fila empareja con una fijación sólo si cae a ≤ `toleranciaGrados` = 1e-5° (~1,1 m) de ella (`rastro-pantalla-apagada.spec.ts:390-394`). Las fijaciones son `puntos[1..36]` (`:358-361`); el punto 0 no está en la lista.
- Una fila con la posición del punto 0 y hora nueva, o una fila desplazada unos metros de su fijación (salida suavizada del FusedLocationProvider en movimiento: 44 m cada 5 s), **no empareja con nada** → `perdidas=36 duplicadas=0`, exactamente lo observado.
- `e2e/android/servidor.ts:91-106` (`posicionesDelTurnoDesde`) filtra por el turno del patrullero (único: `e2e/tests/terreno-acceso.ts:23-24` reutiliza el abierto) y `registrado_en >= desde` en la zona de la app (`SelloDeCaptura.php:77` convierte a `config('app.timezone')`, igual que la consulta). Con desfase −1,46 s y las 36 lecturas posteriores a `desdeMs` (`spec:316`, `:352`), el filtro de hora no las puede dejar fuera. Se descarta «la consulta filtra mal / otro turno».
- **No se puede decidir hoy entre (A) «posición vieja re-sellada»** (el emulador no mueve al proveedor con la pantalla apagada y Fused re-entrega la del punto 0 con hora nueva; choca con el filtro de 25 m, pero no se puede descartar sin datos) **y (B) «lecturas reales pero desplazadas más de 1,1 m»**. El adjunto `diagnostico-del-rastro` (que trae `filasDelTurno`) no llegó nunca: la falla mata la VM antes del `upload-artifact` (`ci.yml:1415-1425`), y la consola sólo imprime contadores que no separan (A) de (B).
- Teléfonos reales: (A) sería grave (la evidencia diría que el móvil estaba quieto con horas nuevas); (B) no es un defecto del teléfono. **Hoy no hay evidencia para afirmar ninguna de las dos en teléfonos reales.** Por eso este plan no cambia la captura: agrega la medición que las separa, en la CONSOLA (que sobrevive aunque muera la VM) y en el informe del plugin. Sin tocar ningún umbral ni la tolerancia.

### 4. El corte de las 07:00 fue OOM dentro de la VM, no la vida máxima

- Consola del guest `/var/lib/ci-xeon/logs/slot-5.20261129-040034.log:4833`: `[ 2123.920778] Out of memory: Killed process 13081 (qemu-system-x86) total-vm:6231884kB, anon-rss:4414472kB … oom_score_adj:500`. El emulador tenía 4,4 GB residentes en una VM de 6 GB (`/etc/ci-xeon/config.env:3` `CI_RAM_GB=6`). Inmediatamente después systemd para `ci-xeon-arranque.service` (el runner) → «The runner has received a shutdown signal» (log del job 07:00:24Z).
- La VM vivió 2123 s (arrancó 06:25Z con el job). `CI_VIDA_MAX=7200` (`~/Dev/scripts/ci-xeon/config.sh:46`, sin override en `/etc/ci-xeon/config.env`; `RuntimeMaxSec=7200`). La vida máxima no se alcanzó.
- Además de la memoria, el tiempo importa: el job del 28-nov 18:35 (141076046691) fue **cancelado por `timeout-minutes: 45`** (`ci.yml:1038`), con el paso E2E en 38 min 47 s.
- Tiempos medidos hoy (log del job): preparación hasta `Running 8 tests` 19 min 10 s (06:25:14 → 06:44:24), de los que la restauración del caché de Gradle fueron 8 min 51 s (679 MB a 1,3 MB/s; el 28-nov 15:28 la preparación completa tomó 7 min 54 s); arranque del emulador horneado 23 s; spec de Doze 5,5 min **y otra vez 5,4 min en el reintento** (`playwright.android.config.ts:9` `retries: 1`); `terreno-apk` 1 y 2 a las 06:56:01; el 3 llevaba 4 min 15 s cuando el OOM mató al emulador (07:00:16).
- Memoria evitable antes del emulador: `android/gradle.properties:17` `kotlin.daemon.jvmargs=-Xmx1024m`. El daemon de Kotlin sobrevive a `./gradlew … --no-daemon` (`ci.yml:1224`, `:1236`) y queda vivo durante todo el E2E.
- Presupuesto tras este plan, con la peor preparación medida: 19,2 (preparación) + 0,5 (arranque e instalación) + 5,5 (Doze, una sola vez) + ~5 (terreno-apk, el E2E entero sin Doze tomó 5 min 01 s el 28-nov 15:36) ≈ **30 min**, contra 45 de timeout y 120 de vida de la VM. Quitar el reintento del spec de Doze ahorra los 5,4 min medidos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son contadores y una función pura de clasificación que siguen el patrón ya existente del repo (`medirRastro`, `ReglasDeSubida`); no hay tres variantes de comportamiento ni un acoplamiento probado que resolver.

## Tarea 1 — `clasificarFilas`: separar «posición vieja re-sellada» de «lectura real desplazada» (TS puro)

Archivos: `e2e/android/medicion-del-rastro.ts`, `e2e/tests/medicion-del-rastro.vitest.ts`.

Contrato exacto (agregar a `medicion-del-rastro.ts`, sin tocar `medirRastro`):

```ts
/** El paso por defecto pasa a exportarse (mismo valor, 0.0004). */
export const PASO_POR_DEFECTO_GRADOS = 0.0004;

/** Qué es cada fila del turno: la explicación de una pérdida, sin una sola coordenada. */
export type ClasificacionDeFilas = {
  filas: number;                 // todas las filas recibidas
  enFijaciones: number;          // a ≤ toleranciaGrados de alguna fijación (las que medirRastro empareja)
  enElPuntoCero: number;         // a ≤ toleranciaGrados del punto 0 y sellada DESPUÉS del inicio del recorrido
  previas: number;               // a ≤ toleranciaGrados del punto 0 y sellada ANTES del inicio (la precondición)
  cercanas: number;              // ni lo anterior, pero a ≤ radioCercanoGrados (por eje) de alguna fijación
  ajenas: number;                // el resto
  sellosDistintos: number;       // valores distintos de registradoEnMs entre TODAS las filas
  desvioMaximoCercanasM: number; // mayor distancia en metros de una «cercana» a su fijación más próxima; 0 sin cercanas; redondeado a 0,1
};

export function clasificarFilas(
  fijaciones: Fijacion[],
  filas: FilaDelServidor[],
  puntoCero: Coordenada,
  inicioDelRecorridoMs: number,   // reloj del HOST
  radioCercanoGrados: number,
  opciones: OpcionesDeMedicion,
): ClasificacionDeFilas;
```

Reglas (en este orden de precedencia, cada fila cae en UNA categoría; `filas = enFijaciones + enElPuntoCero + previas + cercanas + ajenas`):
1. `coincide` (la misma función de `:102`) con alguna fijación → `enFijaciones`.
2. coincide con `puntoCero` → `enElPuntoCero` si `fila.registradoEnMs - opciones.desfaseDelTelefonoMs >= inicioDelRecorridoMs`; si no, `previas`.
3. `|Δlat| <= radio && |Δlon| <= radio` con alguna fijación → `cercanas`; su desvío es la distancia a la fijación más próxima en metros: `Math.hypot(dLat * 111_320, dLon * 111_320 * Math.cos(fijacion.latitud * Math.PI / 180))`.
4. resto → `ajenas`.
Pura: sin imports nuevos. `radioCercanoGrados` debe ser > `toleranciaGrados`; si no, `throw new Error(...)`.

Test (agregar al final de `e2e/tests/medicion-del-rastro.vitest.ts`, y sumar `clasificarFilas`, `PASO_POR_DEFECTO_GRADOS` al import de `../android/medicion-del-rastro`):

```ts
describe('clasificarFilas', () => {
  const ORIGEN = { latitud: -34.07, longitud: -70.73 };
  const puntos = recorrido(4, ORIGEN);
  const INICIO = 1_800_000_000_000;
  const fijaciones: Fijacion[] = puntos.slice(1).map((p, i) => ({ ...p, enviadaEnMs: INICIO + (i + 1) * 5_000 }));
  const RADIO = PASO_POR_DEFECTO_GRADOS / 2;
  const en = (c: { latitud: number; longitud: number }, registradoEnMs: number): FilaDelServidor => (
    { latitud: c.latitud, longitud: c.longitud, registradoEnMs, recibidoEnMs: registradoEnMs + 500 }
  );

  it('las filas que coinciden con su fijación cuentan como en fijaciones, con sellos distintos', () => {
    const filas = fijaciones.map((f) => en(f, f.enviadaEnMs));
    const c = clasificarFilas(fijaciones, filas, puntos[0], INICIO, RADIO, OPCIONES);

    expect(c).toEqual({
      filas: 3, enFijaciones: 3, enElPuntoCero: 0, previas: 0, cercanas: 0, ajenas: 0, sellosDistintos: 3, desvioMaximoCercanasM: 0,
    });
  });

  it('la posición del punto 0 con hora nueva tras el inicio es una posición vieja re-sellada', () => {
    const filas = [1, 2, 3].map((i) => en(puntos[0], INICIO + i * 5_000));
    const c = clasificarFilas(fijaciones, filas, puntos[0], INICIO, RADIO, OPCIONES);

    expect(c.enElPuntoCero).toBe(3);
    expect(c.enFijaciones).toBe(0);
    expect(c.sellosDistintos).toBe(3);
  });

  it('la posición del punto 0 sellada antes del inicio es la precondición, no una pérdida', () => {
    const c = clasificarFilas(fijaciones, [en(puntos[0], INICIO - 1)], puntos[0], INICIO, RADIO, OPCIONES);

    expect(c.previas).toBe(1);
    expect(c.enElPuntoCero).toBe(0);
  });

  it('el borde del inicio se mide en el reloj del host: corrige el desfase del teléfono', () => {
    const conDesfase = { ...OPCIONES, desfaseDelTelefonoMs: 2_000 };
    const antes = clasificarFilas(fijaciones, [en(puntos[0], INICIO + 1_999)], puntos[0], INICIO, RADIO, conDesfase);
    const justo = clasificarFilas(fijaciones, [en(puntos[0], INICIO + 2_000)], puntos[0], INICIO, RADIO, conDesfase);

    expect(antes.previas).toBe(1);
    expect(justo.enElPuntoCero).toBe(1);
  });

  it('una lectura real desplazada ~11 m de su fijación es cercana, con su desvío en metros', () => {
    const f = fijaciones[1];
    const c = clasificarFilas(fijaciones, [en({ latitud: f.latitud + 0.0001, longitud: f.longitud }, f.enviadaEnMs)], puntos[0], INICIO, RADIO, OPCIONES);

    expect(c.cercanas).toBe(1);
    expect(c.desvioMaximoCercanasM).toBeCloseTo(11.1, 1);
    expect(c.enFijaciones + c.enElPuntoCero + c.previas + c.ajenas).toBe(0);
  });

  it('una fila lejos de todo es ajena', () => {
    const c = clasificarFilas(fijaciones, [en({ latitud: -34.2, longitud: -70.9 }, INICIO + 5_000)], puntos[0], INICIO, RADIO, OPCIONES);

    expect(c.ajenas).toBe(1);
    expect(c.desvioMaximoCercanasM).toBe(0);
  });

  it('dos filas con el mismo sello cuentan un solo sello distinto, y las categorías suman las filas', () => {
    const filas = [en(fijaciones[0], INICIO + 5_000), en(puntos[0], INICIO + 5_000), en({ latitud: -34.2, longitud: -70.9 }, INICIO + 9_000)];
    const c = clasificarFilas(fijaciones, filas, puntos[0], INICIO, RADIO, OPCIONES);

    expect(c.sellosDistintos).toBe(2);
    expect(c.enFijaciones + c.enElPuntoCero + c.previas + c.cercanas + c.ajenas).toBe(c.filas);
  });

  it('rechaza un radio cercano que no supera la tolerancia', () => {
    expect(() => clasificarFilas(fijaciones, [], puntos[0], INICIO, 1e-5, OPCIONES)).toThrow();
  });
});
```

Comando (desde la raíz del worktree): `npx vitest run e2e/tests/medicion-del-rastro.vitest.ts` — primero rojo con `verificar.sh … 1 --rojo`, después verde: todos los tests del archivo pasan (los anteriores incluidos).

Criterios: los 8 tests nuevos y todos los existentes en verde; `medirRastro` y sus tests sin cambios.

## Tarea 2 — El spec de Doze imprime la clasificación, explica la pérdida y no se repite

Archivo: `e2e/android/rastro-pantalla-apagada.spec.ts` (sólo este).

Cambios exactos:
1. `:60` → `test.describe.configure({ mode: 'serial', retries: 0 });` con un comentario de una línea: la medición dura 5,5 min, el reintento repetía el mismo resultado (job 141253281916) y empujaba el job contra el OOM y el timeout; un hallazgo no se arregla reintentando.
2. Import: sumar `clasificarFilas`, `PASO_POR_DEFECTO_GRADOS` y el tipo `ClasificacionDeFilas`.
3. Tras el bucle de drenaje (`:399-408`) y ANTES de `salirDeDoze()` (`:417`): `const clasificacion = clasificarFilas(fijaciones, filas, puntos[0], inicio, PASO_POR_DEFECTO_GRADOS / 2, opciones);`
4. En el adjunto `medicion-del-rastro` (`:421-430`) agregar `clasificacion`.
5. Justo después del `console.log` de `RASTRO pantalla apagada` (`:432-437`), una línea nueva, sin coordenadas:
   `console.log(\`RASTRO filas: filas=${clasificacion.filas} en_fijaciones=${clasificacion.enFijaciones} en_punto_cero=${clasificacion.enElPuntoCero} previas=${clasificacion.previas} cercanas=${clasificacion.cercanas} desvio_max_cercanas_m=${clasificacion.desvioMaximoCercanasM} ajenas=${clasificacion.ajenas} sellos_distintos=${clasificacion.sellosDistintos}\`);`
6. `InformeDelRastro` (`:120-131`): campos opcionales `lecturasRepetidas?: number; lecturasMismaCoordenada?: number; lecturasPorProveedor?: Record<string, number>;` (los llena la Tarea 3). El `console.log` de `RASTRO diagnostico` (`:199-203`) agrega al final ` repetidas=${informe.lecturasRepetidas ?? 'n/d'} misma_coordenada=${informe.lecturasMismaCoordenada ?? 'n/d'} proveedores=${JSON.stringify(informe.lecturasPorProveedor ?? {})}`.
7. Entre los `expect` de rechazos/reloj (`:463-467`) y el de Doze (`:471`), una aserción NUEVA (más estricta, no reemplaza nada):
   ```ts
   expect(
     clasificacion.enElPuntoCero,
     `el teléfono entregó ${clasificacion.enElPuntoCero} lecturas con la posición del punto 0 y hora nueva durante el recorrido: la ubicación no se movió con la pantalla apagada (sellos distintos=${clasificacion.sellosDistintos})`,
   ).toBe(0);
   ```
8. El mensaje del `expect(medicion.perdidas, …)` (`:476`) pasa a: `` `puntos que nunca llegaron al servidor (filas: en_fijaciones=${clasificacion.enFijaciones} cercanas=${clasificacion.cercanas} desvio_max_m=${clasificacion.desvioMaximoCercanasM} ajenas=${clasificacion.ajenas})` ``. Mismo `toEqual([])`.

Prohibido: cambiar `toleranciaGrados`, `retrasoMaximoS`, `drenajeS`, cualquier `toBe`/`toEqual`/`toBeLessThan` existente o los parámetros del recorrido.

Comandos: `cd e2e && npx tsc --noEmit` (salida 0) y `npx vitest run e2e/tests/` desde la raíz (verde). Criterio adicional verificable: `grep -c "RASTRO filas:" e2e/android/rastro-pantalla-apagada.spec.ts` = 1 y `grep -c "toleranciaGrados: 1e-5" e2e/android/rastro-pantalla-apagada.spec.ts` = 1.

## Tarea 3 — Contadores de captura en el teléfono (Java), en el informe del plugin

Archivos: nuevo `android/app/src/main/java/cl/graneros/seguridad/terreno/ContadoresDeCaptura.java`; `CanalDelRastro.java`; `ServicioDeRastro.java`; `RastroNativoPlugin.java`; nuevo `android/app/src/test/java/cl/graneros/seguridad/terreno/ContadoresDeCapturaTest.java`.

Contrato exacto:

```java
/** Qué le entregó el sistema a la captura propia: cuentas, nunca coordenadas hacia afuera. */
final class ContadoresDeCaptura {
    /** `aceptada`: lo que dijo `ReglasDeCaptura.Filtro.acepta`. `proveedor` puede ser null. */
    synchronized void anotar(boolean aceptada, boolean esLatido, double latitud, double longitud, String proveedor);
    /** Lecturas NO latido que el filtro rechazó (hora repetida, más vieja que la última o anterior a la sesión). */
    synchronized int repetidas();
    /** Lecturas aceptadas con latitud Y longitud idénticas (==) a la última ACEPTADA. */
    synchronized int mismaCoordenada();
    /** Lecturas aceptadas por proveedor (`Location.getProvider()`; null → "desconocido"). Devuelve una COPIA. */
    synchronized java.util.SortedMap<String, Integer> porProveedor();
}
```

Cableado:
- `CanalDelRastro`: `private volatile ContadoresDeCaptura contadoresDeCaptura = new ContadoresDeCaptura();`, `ContadoresDeCaptura contadoresDeCaptura()` y `void reiniciarContadoresDeCaptura()` (asigna uno nuevo).
- `ServicioDeRastro.onStartCommand` (`:181-184`): al crear el `filtro` nuevo, llamar `canal.reiniciarContadoresDeCaptura()`.
- `ServicioDeRastro.entregar` (`:241-247`): conservar `if (lectura == null || filtro == null) return;`; luego `boolean aceptada = filtro.acepta(lectura.getTime(), esLatido);`, `canal.contadoresDeCaptura().anotar(aceptada, esLatido, lectura.getLatitude(), lectura.getLongitude(), lectura.getProvider());`, `if (! aceptada) return;` y la llamada a `canal.alLlegarLectura(...)` sin cambios. No se cambia QUÉ entra al rastro.
- `RastroNativoPlugin.informe()` (`:250-276`): `lecturasRepetidas`, `lecturasMismaCoordenada` y `lecturasPorProveedor` (un `JSObject` proveedor → cuenta). Ninguna coordenada en el informe ni en logs.

Test completo (`ContadoresDeCapturaTest.java`):

```java
package cl.graneros.seguridad.terreno;

import static org.junit.Assert.assertEquals;

import java.util.SortedMap;

import org.junit.Test;

public class ContadoresDeCapturaTest {

    @Test
    public void lecturasAceptadasDistintasNoSonRepetidasNiMismaCoordenada() {
        ContadoresDeCaptura c = new ContadoresDeCaptura();
        c.anotar(true, false, -34.0700, -70.7300, "fused");
        c.anotar(true, false, -34.0696, -70.7300, "fused");

        assertEquals(0, c.repetidas());
        assertEquals(0, c.mismaCoordenada());
        assertEquals(Integer.valueOf(2), c.porProveedor().get("fused"));
    }

    @Test
    public void unaLecturaRechazadaQueNoEsLatidoCuentaComoRepetidaYNoComoProveedor() {
        ContadoresDeCaptura c = new ContadoresDeCaptura();
        c.anotar(false, false, -34.0700, -70.7300, "fused");

        assertEquals(1, c.repetidas());
        assertEquals(0, c.porProveedor().size());
    }

    @Test
    public void unLatidoRechazadoNoEsUnaRepetida() {
        ContadoresDeCaptura c = new ContadoresDeCaptura();
        c.anotar(false, true, -34.0700, -70.7300, "fused");

        assertEquals(0, c.repetidas());
    }

    @Test
    public void dosAceptadasConLaMismaCoordenadaCuentanUnaMismaCoordenada() {
        ContadoresDeCaptura c = new ContadoresDeCaptura();
        c.anotar(true, false, -34.0700, -70.7300, "fused");
        c.anotar(true, false, -34.0700, -70.7300, "fused");

        assertEquals(1, c.mismaCoordenada());
    }

    @Test
    public void unaRechazadaNoCambiaLaUltimaCoordenadaAceptada() {
        ContadoresDeCaptura c = new ContadoresDeCaptura();
        c.anotar(true, false, -34.0700, -70.7300, "fused");
        c.anotar(false, false, -34.0696, -70.7300, "fused");
        c.anotar(true, false, -34.0696, -70.7300, "fused");

        assertEquals(0, c.mismaCoordenada());
    }

    @Test
    public void sinProveedorSeCuentaComoDesconocido() {
        ContadoresDeCaptura c = new ContadoresDeCaptura();
        c.anotar(true, false, -34.0700, -70.7300, null);
        c.anotar(true, false, -34.0696, -70.7300, "gps");

        assertEquals(Integer.valueOf(1), c.porProveedor().get("desconocido"));
        assertEquals(Integer.valueOf(1), c.porProveedor().get("gps"));
    }

    @Test
    public void porProveedorDevuelveUnaCopia() {
        ContadoresDeCaptura c = new ContadoresDeCaptura();
        c.anotar(true, false, -34.0700, -70.7300, "fused");
        SortedMap<String, Integer> copia = c.porProveedor();
        copia.put("fused", 99);

        assertEquals(Integer.valueOf(1), c.porProveedor().get("fused"));
    }
}
```

Comando (worktree; primero `npm run app:build && npx cap sync android`):
`~/bin/carga-segura seg-doze-jvm -- bash -c 'cd /home/cesar/ai-worktrees/seg-apk-1311/android && JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ANDROID_HOME=/home/cesar/Android/Sdk ./gradlew testDebugUnitTest --no-daemon --tests "cl.graneros.seguridad.terreno.*"'` — salida 0, `ContadoresDeCapturaTest` con 7 tests y los existentes (`ReglasDeCapturaTest`, `SubidaDeRastroTest`, …) en verde.

## Tarea 4 — Que el job e2e-android quepa en la memoria y en el tiempo

Archivos: `.github/workflows/ci.yml` (job `e2e-android` solamente), `tools/e2e-android/correr.sh`, nuevo `tests/js/e2e-android-memoria.test.js`.

1. `ci.yml`: un paso nuevo entre `- name: El APK del E2E pasó por R8 y conserva los plugins propios` (`:1282`) y `- name: Habilitar KVM` (`:1310`), exactamente:
   ```yaml
      # El daemon de Kotlin (`kotlin.daemon.jvmargs=-Xmx1024m`) sobrevive a `--no-daemon` y se quedaba vivo
      # durante todo el E2E: en la VM de 6 GB el emulador (4,4 GB residentes) murió por OOM (job 141253281916).
      - name: Liberar la memoria de Gradle y Kotlin antes del emulador
        working-directory: android
        run: |
          ./gradlew --stop || true
          jps -l | awk '$2 ~ /KotlinCompileDaemon$/ {print $1}' | xargs -r kill || true
          free -m
   ```
   No tocar ninguna otra línea con `./gradlew` (el candado `tests/js/release-sin-red-de-ci.test.js` cuenta las que usan `-PterrenoTlsCi`).
2. `correr.sh`: justo antes de `npx playwright test` (`:59`), un muestreo de memoria en segundo plano cada 30 s que imprime una línea `MEMORIA <hh:mm:ss> usada_mb=<n> disponible_mb=<n> emulador_rss_mb=<n>` (de `free -m` y de `ps -C qemu-system-x86 -o rss=`, sumado y en MB); su pid se guarda en `muestreo_memoria` y se mata en `volcar_logcat` (la trampa de EXIT) con `kill "$muestreo_memoria" 2>/dev/null || true`. Imprime también una línea `MEMORIA` inicial antes de arrancar Playwright. Sin `pkill`.
3. Test completo (`tests/js/e2e-android-memoria.test.js`):

```js
import assert from 'node:assert/strict';
import { spawnSync } from 'node:child_process';
import { readFileSync } from 'node:fs';
import test from 'node:test';

const ci = readFileSync('.github/workflows/ci.yml', 'utf8');
const correr = readFileSync('tools/e2e-android/correr.sh', 'utf8');
const spec = readFileSync('e2e/android/rastro-pantalla-apagada.spec.ts', 'utf8');

function trabajo(nombre) {
  const inicio = ci.indexOf(`\n  ${nombre}:\n`);
  assert.ok(inicio >= 0, `falta el job ${nombre}`);
  const resto = ci.slice(inicio + 1);
  const siguiente = resto.slice(1).search(/\n {2}[a-z0-9-]+:\n/);

  return siguiente < 0 ? resto : resto.slice(0, siguiente + 1);
}

test('e2e-android libera Gradle y Kotlin después de compilar y antes del emulador', () => {
  const job = trabajo('e2e-android');
  const paso = job.indexOf('- name: Liberar la memoria de Gradle y Kotlin antes del emulador');

  assert.ok(paso > 0, 'falta el paso que libera la memoria');
  assert.ok(paso > job.indexOf('- name: El APK del E2E pasó por R8 y conserva los plugins propios'));
  assert.ok(paso < job.indexOf('- name: Habilitar KVM'));
  assert.ok(paso < job.indexOf('- name: E2E del APK en el emulador horneado'));

  const cuerpo = job.slice(paso, job.indexOf('- name: Habilitar KVM'));
  assert.match(cuerpo, /\.\/gradlew --stop/);
  assert.match(cuerpo, /KotlinCompileDaemon/);
  assert.doesNotMatch(cuerpo, /pkill/);
});

test('correr.sh muestrea la memoria antes de Playwright y corta el muestreo al salir', () => {
  const muestreo = correr.indexOf('MEMORIA');

  assert.ok(muestreo > 0, 'falta el muestreo MEMORIA');
  assert.ok(muestreo < correr.indexOf('npx playwright test'));
  assert.match(correr, /qemu-system-x86/);
  assert.match(correr, /kill "\$muestreo_memoria"/);
  assert.doesNotMatch(correr, /pkill/);
  assert.equal(spawnSync('bash', ['-n', 'tools/e2e-android/correr.sh']).status, 0);
});

test('el spec de Doze no se reintenta y no afloja la tolerancia', () => {
  assert.match(spec, /test\.describe\.configure\(\{\s*mode:\s*'serial',\s*retries:\s*0\s*\}\)/);
  assert.match(spec, /toleranciaGrados: 1e-5/);
  assert.match(spec, /RASTRO filas:/);
});
```

Comando (raíz del worktree): `node --test tests/js/e2e-android-memoria.test.js tests/js/release-sin-red-de-ci.test.js` — salida 0, todos en verde (el candado de release sigue verde).

## Verificación final

- `npx vitest run` (toda la suite JS rápida, incluye `e2e/tests/**/*.vitest.ts`) en verde.
- `cd e2e && npx tsc --noEmit` salida 0.
- El comando JVM de la Tarea 3 con `--tests "cl.graneros.seguridad.terreno.*"` en verde.
- `node --test tests/js/e2e-android-memoria.test.js tests/js/release-sin-red-de-ci.test.js` en verde.
- Sin PHP tocado: `git diff --stat e52ba9a1 -- app routes database tests/Feature tests/Unit` vacío (el Pest del rastro no aplica).

## Fuera de alcance

- Cambiar QUÉ lecturas entran al rastro, la prioridad o el intervalo de `ServicioDeRastro` (ya es HIGH_ACCURACY con intervalo fijo) y cualquier umbral o tolerancia del spec. El siguiente plan sale de la línea `RASTRO filas:` del próximo CI: si `en_punto_cero>0` → artefacto del emulador o re-sellado de Fused, y se ataca con el proveedor de prueba (`appops … android:mock_location` + `LocationManager.setTestProviderLocation`) o, si se reproduce en un teléfono real, con un filtro en el teléfono; si `cercanas>0` con desvío de metros → la salida suavizada de Fused, y se decide con César cómo medir sin aflojar.
- `guardados`/`duplicados` en la respuesta de `ubicacionLote`: §1 muestra que el `upsert` no deduplica lecturas con hora distinta y el `Filtro` impide la hora repetida; cambiar el contrato no explica esta falla.
- `-memory` del AVD (cambia la instantánea horneada en la imagen del Xeon y obliga a re-hornearla), partir el spec de Doze en otro job (otros ~19 min de preparación) y la lentitud del caché de Gradle (8 min 51 s a 1,3 MB/s; capa de caché del Xeon).
- El guest de la VM (`OOMPolicy=continue` en `ci-xeon-arranque.service`, swap/zram en la imagen, `CI_RAM_GB`): **decisión de César**.
- Push, PR y lanzar el CI.

## Crítica del plan (por qué se sella con ARQ_CRITICA_PLAN=0)

Ninguna casa externa disponible el 29-nov ~06:00: Copilot «muni-graneros sin Copilot» (copilot-worker, `gh copilot rc=1`); Codex «usage limit … try again at 8:25 AM»; Antigravity `RESOURCE_EXHAUSTED` en argon y flash (reinicio en 126 h); DeepSeek «sin saldo» (con `ARQ_DEEPSEEK_MUNI=1`). Se sella sin crítica externa y la revisión del código la cubre la cadena `gemini,copilot,claude`.

PLAN_LISTO
