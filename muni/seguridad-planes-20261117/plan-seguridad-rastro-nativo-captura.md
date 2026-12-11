# Plan

La app de terreno captura el GPS del turno con un servicio en primer plano PROPIO (`ServicioDeRastro`, FusedLocationProvider), que no depende de la actividad ni del plugin de terceros y entrega cada lectura a la cola nativa. Nace detrás del interruptor `rastro-nativo-captura`, apagado; el plugin de terceros queda de respaldo y se vuelve a él sin repartir un APK. El latido con el móvil detenido queda configurable y en cero.

## Diagnóstico

Tercera de tres etapas (`rastro-nativo-subida` → `rastro-nativo-traspaso` → `rastro-nativo-captura`). **Va DESPUÉS de las dos anteriores y las asume fusionadas.** Antes de empezar, comprobar en la rama de trabajo:

```
test -f android/app/src/main/java/cl/graneros/seguridad/terreno/RastroNativoPlugin.java && test -f resources/app-terreno/rastro-nativo.js && grep -q "'rastro-nativo-de-terreno'" config/features.php && grep -q 'consultarRastroNativo' resources/app-terreno/terreno-nativo.js && echo PRECONDICION_OK
```

Sin `PRECONDICION_OK`, detenerse y reportarlo.

Diseño, alternativas, discrepancias con la segunda opinión y riesgos: `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/diseno-rastro-nativo.md`, sección «Etapa 3».

**Código de referencia, ya compilado y probado fuera del repo** (carpeta `REF3` = `/home/cesar/Dev/reports/muni/seguridad-planes-20261117/referencia-rastro-nativo/captura/`), calculado sobre el estado que dejan las dos etapas anteriores:
- `REF3/android.patch`: `ReglasDeCaptura`, `CanalDelRastro`, `ServicioDeRastro`, el `RastroNativoPlugin` adelgazado, el manifiesto, `build.gradle` y `ReglasDeCapturaTest`. Con él: los 78 tests JUnit del proyecto en verde (8 nuevos), `assembleDebug`, `compileDebugAndroidTestJavaWithJavac` y `lintVitalRelease` en verde; en el APK compilado el servicio queda con `foregroundServiceType` «location» y sin exportar (leído con `aapt2`).
- `REF3/web.patch`: las rutas de `resources/app-terreno/`. Con él, en la corrida completa de `resources/app-terreno/` dentro del prototipo pasaron 1.538 tests y fallaron los mismos 7 que leen archivos de la raíz del repo (por la ubicación de la copia).
- `REF3/candado.patch`, `REF3/InterruptorDeCapturaNativaTest.php`.

Si `REF3` no está, las reglas, los fragmentos y los tests de cada tarea alcanzan para escribirlo.

**Qué deja sin resolver la etapa anterior (leído en el fuente del plugin de terceros, 1.2.26).**
- El servicio del plugin sólo existe LIGADO a la actividad: `BackgroundGeolocation.java:303-316` lo crea con `bindService(..., BIND_AUTO_CREATE)`. Si Android o el fabricante destruyen `MainActivity`, o la persona cierra la app desde las recientes, `BackgroundGeolocationService.java:54-62` (`onUnbind`) quita los vigilantes y se termina, y `BackgroundGeolocation.java:341-346` (`handleOnDestroy`) lo detiene. La captura muere con la actividad, y con ella el rastro, aunque la subida ya sea nativa.
- Entrega sólo la ÚLTIMA lectura de cada lote (`getLastLocation()`, `:92`) y no sostiene el teléfono despierto después de entregar.
- No hay nada que envíe con el móvil detenido: con el filtro de 25 m no llegan lecturas y la sala ve envejecer la posición.
- La app depende de un detalle interno del plugin (la emisión local) para la etapa 2; con captura propia esa dependencia queda sólo en el camino de respaldo.

**Lo que ya existe y se reutiliza.** La cola cifrada (`ColaDeRastro`), la subida (`SubidaDeRastro`, `ReglasDeSubida`, `TransporteHttpDelRastro`) y el contrato web (`rastro-nativo.js`): no cambian. El patrón de servicio en primer plano propio: `ServicioDeGrabacion.java:111-227` (canal propio, `startForeground` con tipo, captura de `IllegalStateException` al iniciar en segundo plano) y su declaración en `AndroidManifest.xml:65-68`. Los permisos ya están en el manifiesto (`:86-90`: ubicación, ubicación en segundo plano, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_LOCATION`). El texto de la notificación fija ya existe: «Turno activo» / «Reportando tu posición a la central mientras dure el turno.» (`terreno-nativo.js:99-100`, `capacitor.config.json`); no se escribe texto nuevo.

**Reglas de Android que condicionan el diseño** (conocimiento de la plataforma, `targetSdkVersion = 36`; **no comprobadas en un dispositivo**):
- Un servicio en primer plano de tipo «location» sólo se puede iniciar con el permiso de ubicación concedido y, además, con la app a la vista o con la ubicación «todo el tiempo». Fuera de eso `startForegroundService`/`startForeground` lanzan o el servicio no recibe lecturas.
- El tipo «location» no tiene el tope diario de horas que Android 15 puso a otros tipos.
- Si el sistema mata el proceso, vuelve a crear un servicio `START_STICKY` sin `Intent`. Que ahí pueda mostrarse en primer plano y recibir lecturas depende de la ubicación «todo el tiempo» y del fabricante.

**Con qué credencial retoma si no hay WebView.** El token vive en el `SharedPreferences` `CapacitorStorage` (clave `terreno.token`), que el lado nativo lee sin WebView; la sesión del rastro (servidor, versión, turno, huella SHA-256 del token, si se pidió captura propia, latido y cuándo se inició) vive en el `SharedPreferences` `rastro`. Ninguno guarda una segunda copia del token.

**Qué falta.** (1) Las reglas de la captura, probadas en la JVM. (2) El servicio, y sacar la cola y la subida del plugin a un objeto del proceso para que funcionen sin actividad. (3) El interruptor del servidor y el latido configurable. (4) Que la web deje de vigilar con el plugin del GPS cuando captura el lado nativo, reciba de él la posición para el mapa y la ruta, y vuelva al plugin si la captura propia no arranca o se cae. (5) La documentación de lo que sólo se valida en teléfono.

**Comprobado en este entorno:** todo lo anterior compila; los tests JVM y Vitest de este plan pasan en el prototipo y los Vitest nuevos fallan contra el árbol sin la implementación; el test Pest se ejecutó en rojo (9 fallos esperados) contra el código actual. **No comprobado:** el test Pest en verde (necesita las dos etapas anteriores en la rama); y nada del servicio se ejecutó en un emulador ni en un teléfono. La primera vez que Gradle resuelva el classpath de los tests instrumentados con la dependencia nueva puede necesitar red (en esta máquina ya quedó en la caché).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un servicio de Android con el mismo molde que `ServicioDeGrabacion` y un objeto único por proceso que ya existía repartido dentro del plugin; las reglas son funciones puras y hay una sola implementación de cada pieza.

## Tarea 1

**Las reglas de la captura propia, en Java puro.**

Archivos nuevos: `android/app/src/main/java/cl/graneros/seguridad/terreno/ReglasDeCaptura.java`, `android/app/src/test/java/cl/graneros/seguridad/terreno/ReglasDeCapturaTest.java`.

`ReglasDeCaptura.java` (archivo completo; sin imports de `android.*`):

```java
package cl.graneros.seguridad.terreno;

/** Las reglas de la captura propia del GPS (`ServicioDeRastro`), sin Android de por medio. */
final class ReglasDeCaptura {

    /** Cada cuánto se le pide una lectura al sistema: lo mismo que pedía el plugin del GPS. */
    static final long INTERVALO_MS = 1_000L;

    /** Los metros entre puntos del rastro: los mismos 25 de siempre. */
    static final float METROS_ENTRE_PUNTOS = 25f;

    /**
     * Hasta cuándo el sistema puede volver a levantar el servicio por su cuenta
     * (sin que nadie abra la app) después de matar el proceso: doce horas desde
     * que la app lo inició. Más allá, el turno ya no es el de quien lo inició.
     */
    static final long TOPE_PARA_RETOMAR_MS = 12L * 60 * 60 * 1000;

    /** El latido, si se enciende, va entre medio minuto y diez minutos. */
    static final int LATIDO_MINIMO_S = 30;
    static final int LATIDO_MAXIMO_S = 600;

    private ReglasDeCaptura() {}

    /**
     * Si se puede iniciar un servicio en primer plano de tipo «location» AHORA.
     *
     * Android 14 y 15: hace falta el permiso de ubicación y, además, que la app
     * esté a la vista o que la persona haya concedido la ubicación «todo el
     * tiempo». Pedirlo fuera de esas condiciones lanza una excepción o deja un
     * servicio que no recibe lecturas.
     */
    static boolean puedeArrancar(boolean appALaVista, boolean permisoDeUbicacion, boolean permisoDeFondo) {
        return permisoDeUbicacion && (appALaVista || permisoDeFondo);
    }

    /**
     * Si el servicio, levantado por el sistema tras matar el proceso, debe seguir
     * capturando: sólo con una sesión del rastro activa, con la captura propia
     * pedida, con el MISMO token con que se inició todavía en el almacén de la
     * app, con el permiso «todo el tiempo» (no hay app a la vista) y dentro del tope.
     */
    static boolean debeRetomar(boolean sesionActiva, boolean capturaPedida, boolean tokenVigente, boolean permisoDeUbicacion, boolean permisoDeFondo, long iniciadaEnMs, long ahoraMs) {
        if (! sesionActiva || ! capturaPedida || ! tokenVigente || ! puedeArrancar(false, permisoDeUbicacion, permisoDeFondo)) {
            return false;
        }

        return iniciadaEnMs > 0 && ahoraMs >= iniciadaEnMs && ahoraMs - iniciadaEnMs <= TOPE_PARA_RETOMAR_MS;
    }

    /** El latido en milisegundos: 0 (apagado) si no es positivo; si no, acotado. */
    static long latidoMs(int segundos) {
        if (segundos <= 0) {
            return 0L;
        }

        return 1000L * Math.max(LATIDO_MINIMO_S, Math.min(LATIDO_MAXIMO_S, segundos));
    }

    /**
     * Qué lecturas entran al rastro.
     *
     * - Una lectura anterior al inicio de la sesión no es de este turno (el
     *   sistema puede entregar primero una posición guardada de antes).
     * - Una lectura más vieja que la última aceptada llegó desordenada: se deja.
     * - Un LATIDO (la lectura de «sigo acá» con el móvil detenido) sólo entra si
     *   en ese lapso no entró ninguna otra: en movimiento no agrega nada.
     *
     * Siempre son lecturas reales con su hora real: nunca se reenvía un punto
     * viejo con hora nueva, que falsearía la evidencia.
     */
    static final class Filtro {
        private final long iniciadaEnMs;
        private final long latidoMs;
        private long ultimaAceptadaMs;

        Filtro(long iniciadaEnMs, long latidoMs) {
            this.iniciadaEnMs = iniciadaEnMs;
            this.latidoMs = latidoMs;
        }

        synchronized boolean acepta(long lecturaMs, boolean esLatido) {
            if (lecturaMs < iniciadaEnMs || lecturaMs <= ultimaAceptadaMs) {
                return false;
            }

            if (esLatido && (latidoMs <= 0 || (ultimaAceptadaMs > 0 && lecturaMs - ultimaAceptadaMs < latidoMs))) {
                return false;
            }

            ultimaAceptadaMs = lecturaMs;

            return true;
        }
    }
}
```

Tests de aceptación — `ReglasDeCapturaTest.java` (archivo completo; 8 tests):

```java
package cl.graneros.seguridad.terreno;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertTrue;

import org.junit.Test;

/** Cuándo puede arrancar y retomar la captura propia del GPS, y qué lecturas entran al rastro. */
public class ReglasDeCapturaTest {

    private static final long INICIO = 1_795_000_000_000L;
    private static final long HORA = 60L * 60 * 1000;

    @Test
    public void arrancaConLaAppALaVistaOConUbicacionTodoElTiempo() {
        assertTrue(ReglasDeCaptura.puedeArrancar(true, true, false));
        assertTrue(ReglasDeCaptura.puedeArrancar(false, true, true));
        assertTrue(ReglasDeCaptura.puedeArrancar(true, true, true));
    }

    @Test
    public void sinPermisoDeUbicacionOEnSegundoPlanoSinTodoElTiempoNoArranca() {
        assertFalse(ReglasDeCaptura.puedeArrancar(true, false, false));
        assertFalse(ReglasDeCaptura.puedeArrancar(true, false, true));
        assertFalse(ReglasDeCaptura.puedeArrancar(false, true, false));
    }

    @Test
    public void elSistemaSoloRetomaUnaSesionVivaConElMismoTokenYPermisoTodoElTiempo() {
        assertTrue(ReglasDeCaptura.debeRetomar(true, true, true, true, true, INICIO, INICIO + HORA));

        assertFalse("sin sesión", ReglasDeCaptura.debeRetomar(false, true, true, true, true, INICIO, INICIO + HORA));
        assertFalse("sin captura propia", ReglasDeCaptura.debeRetomar(true, false, true, true, true, INICIO, INICIO + HORA));
        assertFalse("otro token o ninguno", ReglasDeCaptura.debeRetomar(true, true, false, true, true, INICIO, INICIO + HORA));
        assertFalse("sin permiso", ReglasDeCaptura.debeRetomar(true, true, true, false, true, INICIO, INICIO + HORA));
        assertFalse("sin «todo el tiempo»", ReglasDeCaptura.debeRetomar(true, true, true, true, false, INICIO, INICIO + HORA));
    }

    @Test
    public void pasadasDoceHorasElSistemaYaNoRetomaSolo() {
        assertTrue(ReglasDeCaptura.debeRetomar(true, true, true, true, true, INICIO, INICIO + 12 * HORA));
        assertFalse(ReglasDeCaptura.debeRetomar(true, true, true, true, true, INICIO, INICIO + 12 * HORA + 1));
        assertFalse("reloj hacia atrás", ReglasDeCaptura.debeRetomar(true, true, true, true, true, INICIO, INICIO - 1));
        assertFalse("sin hora de inicio", ReglasDeCaptura.debeRetomar(true, true, true, true, true, 0, INICIO));
    }

    @Test
    public void elLatidoNaceApagadoYSeAcotaEntreMedioMinutoYDiez() {
        assertEquals(0L, ReglasDeCaptura.latidoMs(0));
        assertEquals(0L, ReglasDeCaptura.latidoMs(-60));
        assertEquals(30_000L, ReglasDeCaptura.latidoMs(5));
        assertEquals(60_000L, ReglasDeCaptura.latidoMs(60));
        assertEquals(600_000L, ReglasDeCaptura.latidoMs(86_400));
    }

    @Test
    public void unaLecturaAnteriorALaSesionODesordenadaNoEntra() {
        ReglasDeCaptura.Filtro filtro = new ReglasDeCaptura.Filtro(INICIO, 0);

        assertFalse(filtro.acepta(INICIO - 1, false));
        assertTrue(filtro.acepta(INICIO + 2_000, false));
        assertFalse(filtro.acepta(INICIO + 2_000, false));
        assertFalse(filtro.acepta(INICIO + 1_000, false));
        assertTrue(filtro.acepta(INICIO + 3_000, false));
    }

    @Test
    public void conElLatidoApagadoNingunLatidoEntra() {
        ReglasDeCaptura.Filtro filtro = new ReglasDeCaptura.Filtro(INICIO, 0);

        assertFalse(filtro.acepta(INICIO + 60_000, true));
        assertTrue(filtro.acepta(INICIO + 61_000, false));
    }

    @Test
    public void elLatidoSoloEntraSiEnEseLapsoNoHuboOtraLectura() {
        ReglasDeCaptura.Filtro filtro = new ReglasDeCaptura.Filtro(INICIO, 60_000);

        // El primero entra: es la posición con que la sala ve aparecer el móvil.
        assertTrue(filtro.acepta(INICIO + 1_000, true));

        // En movimiento llegan puntos: el latido no agrega nada.
        assertTrue(filtro.acepta(INICIO + 20_000, false));
        assertFalse(filtro.acepta(INICIO + 61_000, true));

        // Detenido: pasó un minuto sin puntos y el latido dice «sigo acá».
        assertTrue(filtro.acepta(INICIO + 80_000, true));
        assertFalse(filtro.acepta(INICIO + 139_999, true));
        assertTrue(filtro.acepta(INICIO + 140_000, true));
    }
}
```

Verificación:
```
bash "$S/verificar.sh" rastro-nativo-captura 1 --rojo 'npm run app:build && npx cap sync android && ANDROID_HOME="$HOME/Android/Sdk" android/gradlew -p android --offline --no-daemon :app:testDebugUnitTest --tests "cl.graneros.seguridad.terreno.ReglasDeCapturaTest"'
bash "$S/verificar.sh" rastro-nativo-captura 1 'npm run app:build && npx cap sync android && ANDROID_HOME="$HOME/Android/Sdk" android/gradlew -p android --offline --no-daemon :app:testDebugUnitTest --tests "cl.graneros.seguridad.terreno.*"'
```

Commit (sólo las rutas de la tarea, `git commit --only -- <rutas>`): `feat(terreno): reglas de la captura propia del GPS: cuándo arranca, cuándo retoma y qué lecturas entran`

## Tarea 2

**El servicio propio `ServicioDeRastro` y el canal del rastro fuera del plugin.**

Archivos: nuevos `android/app/src/main/java/cl/graneros/seguridad/terreno/CanalDelRastro.java`, `…/ServicioDeRastro.java`; modificados `…/RastroNativoPlugin.java`, `android/app/src/main/AndroidManifest.xml`, `android/app/build.gradle`, `resources/app-terreno/rastro-nativo-candado.test.ts`.

Implementación de referencia: esas rutas en `REF3/android.patch` y `REF3/candado.patch`.

Reglas:
1. **`CanalDelRastro`** (clase `final`, UNA instancia por proceso: `static synchronized CanalDelRastro de(Context)` con el contexto de aplicación). Recibe TODO lo que `RastroNativoPlugin` tenía como estado estático: la `ColaDeRastro` (carpeta `getFilesDir()/rastro`, `CifradoConKeystore`), la `SubidaDeRastro`, los dos ejecutores de un hilo (escritura y red), el `Handler` del tramo final y el `WakeLock` (`"terreno:rastro"`, sin conteo de referencias). Y las constantes `ALMACEN_DE_LA_APP = "CapacitorStorage"`, `CLAVE_DEL_TOKEN = "terreno.token"`, `PREFERENCIAS = "rastro"` (el candado las busca acá).
   - `interface Oyente { void cambio(); void posicion(double latitud, double longitud, long capturadaEnMs); }` y `void escuchar(Oyente)` (el plugin se anota al cargar y se borra, con `null`, en `handleOnDestroy`).
   - `void iniciarSesion(String servidor, String version, String ambito, String token, boolean capturaPedida, int latidoS)`: lo que hacía `iniciar()` del plugin (otro turno destruye antes la cola) y guarda además `captura`, `latidoS` e `iniciadaEn` (ms).
   - `void terminarSesion(boolean borrar)`; `boolean retomar()` (rearma la subida con lo guardado si había sesión activa y el servidor guardado sigue siendo válido).
   - `void alLlegarLectura(double latitud, double longitud, long capturadaEnMs, boolean avisarPosicion)`: toma el `WakeLock` con tope de 30 s ANTES de pasar al hilo de escritura (el sistema puede dormirse apenas entrega la lectura), avisa `posicion` al oyente si `avisarPosicion`, guarda el punto y dispara la pasada o programa el tramo final, igual que antes. Suelta el `WakeLock` cuando no queda nada que hacer.
   - `void pasada(boolean urgente)`: como antes; además, si la captura propia está andando y la subida dejó de estar `activo` (401 o 403), llama a `ServicioDeRastro.detener(contexto)`: **sin sesión o sin turno no se captura**.
   - `void capturaPropia(boolean)` / `boolean capturaPropia()`: lo fija el servicio. El aviso `cambio` sale cuando cambia el estado de la subida **o** la captura propia.
   - `boolean tokenVigente()` (el token del almacén da la huella guardada), `String tokenDeLaApp()`, `boolean permisoDeUbicacion()`, `boolean permisoDeFondo()` (antes de Android 10 vale el permiso normal), `boolean esDepurable()`, `SharedPreferences sesion()`, `SubidaDeRastro subida()`, `ColaDeRastro cola()`, `enEscritura(Runnable)`, `enRed(Runnable)`, `volvioLaRed()`.
2. **`ServicioDeRastro extends Service`** (`public final`):
   - `static void iniciar(Context)` (`startForegroundService`; antes de Android 8, `startService`), `static void detener(Context)` (`stopService`), `static void lecturaYa()`.
   - `onBind` devuelve `null`: NO se liga.
   - `onStartCommand`: (a) muestra la notificación fija SIEMPRE y primero (`startForeground(4103, …, ServiceInfo.FOREGROUND_SERVICE_TYPE_LOCATION)` desde Android 10; sin tipo antes), atrapando `RuntimeException`: si Android no lo permite, se detiene y devuelve `START_NOT_STICKY`. (b) Si el `Intent` es `null` (lo levantó el sistema tras matar el proceso), sólo sigue si `ReglasDeCaptura.debeRetomar(activo, captura, canal.tokenVigente(), canal.permisoDeUbicacion(), canal.permisoDeFondo(), iniciadaEn, ahora)` y `canal.retomar()`; si no, se detiene sin pedir ninguna lectura. (c) Pide las lecturas una sola vez y devuelve `START_STICKY`.
   - Lecturas: `LocationRequest.Builder(Priority.PRIORITY_HIGH_ACCURACY, ReglasDeCaptura.INTERVALO_MS).setMinUpdateDistanceMeters(ReglasDeCaptura.METROS_ENTRE_PUNTOS)`. Entrega **todas** las del lote (`getLocations()`), cada una por `ReglasDeCaptura.Filtro` y de ahí a `canal.alLlegarLectura(..., true)`. Con latido mayor que cero, una SEGUNDA petición con ese intervalo y su propio callback, marcada como latido. Un fallo al pedir (`addOnFailureListener`, `SecurityException`) detiene el servicio.
   - `lecturaYa()`: `getCurrentLocation(Priority.PRIORITY_HIGH_ACCURACY, null)`; al llegar, la entrega y lanza una pasada urgente.
   - `onDestroy`: quita las dos peticiones y `canal.capturaPropia(false)`.
   - Notificación: canal `rastro`, importancia baja; título `"Turno activo"` y texto `"Reportando tu posición a la central mientras dure el turno."` (constantes `TITULO` y `TEXTO`; son los textos que ya existen, y el nombre del canal reutiliza el título); icono de la app; al tocarla trae la app al frente.
   - `onTaskRemoved` no se sobreescribe: si la persona cierra la app desde las recientes, el servicio SIGUE (con su notificación a la vista). Se detiene al cerrar sesión, al apagarse el interruptor, o solo cuando el servidor responde 401 o 403.
3. **`RastroNativoPlugin`** queda como la cara hacia el JavaScript: implementa `CanalDelRastro.Oyente`; conserva `ACCION_DEL_GPS`, el receptor de la emisión del plugin del GPS (que IGNORA la lectura si `canal.capturaPropia()`: una sola fuente a la vez) y el vigilante de red; lleva la cuenta de si la app está a la vista (`handleOnResume`/`handleOnPause`).
   - `iniciar` acepta además `captura` (booleano) y `latidoS` (entero). Si `captura` y `ReglasDeCaptura.puedeArrancar(aLaVista, permisoDeUbicacion, permisoDeFondo)`, llama a `ServicioDeRastro.iniciar(...)` atrapando `RuntimeException`; si no se pidió o no se puede, `ServicioDeRastro.detener(...)`. El informe que resuelve trae `captura: true|false` (si la captura propia quedó pedida sin error).
   - `detener` detiene también el servicio. `enviarYa` llama antes a `ServicioDeRastro.lecturaYa()`.
   - El informe suma la clave `captura` (`canal.capturaPropia()`). Evento nuevo `posicion` `{ latitude, longitude, time }`: es la misma posición que antes le entregaba a la pantalla el plugin del GPS.
4. `AndroidManifest.xml`, junto al servicio de grabación:
   ```xml
           <service
               android:name=".ServicioDeRastro"
               android:exported="false"
               android:foregroundServiceType="location" />
   ```
   con un comentario que diga por qué se inicia y no se liga. Ningún permiso nuevo.
5. `android/app/build.gradle`: `implementation "com.google.android.gms:play-services-location:21.0.1"` (la misma versión que usa el plugin del GPS; ya está en la caché de Gradle).
6. Sin `android.util.Log`, `printStackTrace` ni `System.out` en ninguna clase del rastro. Ningún `TrustManager` ni `HostnameVerifier`.

Tests de aceptación — `resources/app-terreno/rastro-nativo-candado.test.ts`, que queda así (archivo completo; 11 tests, comprobados contra la referencia):

```ts
/**
 * @vitest-environment node
 *
 * CANDADO DEL RASTRO NATIVO: lo que no se ve desde el JavaScript.
 *
 * `RastroNativoPlugin` se cuelga de un detalle INTERNO del plugin del GPS: la
 * emisión local con que su servicio reparte cada lectura. Si una actualización
 * de `@capacitor-community/background-geolocation` la cambia, el lado nativo
 * deja de recibir puntos en silencio (la app lo nota y vuelve al camino web,
 * `rastro-nativo.js`, pero se pierde justo lo que se quería ganar). Este test
 * lo dice al subir la dependencia, no en la calle.
 *
 * Y fija lo que la revisión de seguridad exige del lado nativo: validación TLS
 * del sistema, ninguna coordenada en logs, y el plugin registrado con lo que
 * necesita para compilar.
 */
import { readFileSync } from 'node:fs';
import { resolve } from 'node:path';
import { describe, expect, it } from 'vitest';

const raiz = resolve(import.meta.dirname, '../..');
const leer = (ruta: string): string => readFileSync(resolve(raiz, ruta), 'utf8');

const NATIVO = 'android/app/src/main/java/cl/graneros/seguridad/terreno';
const DEL_RASTRO = [
    'RastroNativoPlugin',
    'CanalDelRastro',
    'ServicioDeRastro',
    'SubidaDeRastro',
    'ColaDeRastro',
    'TransporteHttpDelRastro',
    'CifradoConKeystore',
    'PuntoDeRastro',
    'ReglasDeSubida',
    'ReglasDeCaptura',
];

describe('el plugin del GPS sigue repartiendo cada lectura por la emisión local', () => {
    const servicio = leer(
        'node_modules/@capacitor-community/background-geolocation/android/src/main/java/com/equimaps/capacitor_background_geolocation/BackgroundGeolocationService.java',
    );

    it('con el mismo nombre de acción que escucha RastroNativoPlugin', () => {
        expect(servicio).toContain('package com.equimaps.capacitor_background_geolocation;');
        expect(servicio).toMatch(/ACTION_BROADCAST = \(\s*BackgroundGeolocationService\.class\.getPackage\(\)\.getName\(\) \+ "\.broadcast"/);
        expect(leer(`${NATIVO}/RastroNativoPlugin.java`)).toContain('ACCION_DEL_GPS = "com.equimaps.capacitor_background_geolocation.broadcast"');
    });

    it('por LocalBroadcastManager y con la lectura en el extra «location»', () => {
        expect(servicio).toContain('LocalBroadcastManager.getInstance(');
        expect(servicio).toContain('intent.putExtra("location", location);');
        expect(leer(`${NATIVO}/RastroNativoPlugin.java`)).toContain('getParcelableExtra("location")');
    });
});

describe('el lado nativo del rastro', () => {
    it('está registrado en la actividad y compila con lo que usa', () => {
        expect(leer(`${NATIVO}/MainActivity.java`)).toContain('registerPlugin(RastroNativoPlugin.class);');
        expect(leer('android/app/build.gradle')).toContain('androidx.localbroadcastmanager:localbroadcastmanager');
        expect(leer('android/app/src/main/AndroidManifest.xml')).toContain('android.permission.WAKE_LOCK');
    });

    it('no toca la validación TLS: ni TrustManager ni HostnameVerifier propios', () => {
        for (const clase of DEL_RASTRO) {
            expect(leer(`${NATIVO}/${clase}.java`), clase).not.toMatch(/TrustManager|HostnameVerifier|SSLSocketFactory|SSLContext/);
        }
    });

    it('no escribe en el log del sistema: una coordenada en logcat es un dato personal a la vista', () => {
        for (const clase of DEL_RASTRO) {
            expect(leer(`${NATIVO}/${clase}.java`), clase).not.toMatch(/\bLog\.[a-z]+\(|printStackTrace|System\.(out|err)/);
        }
    });

    it('lee el token del almacén de la app en cada envío y nunca lo recibe ni lo guarda', () => {
        const canal = leer(`${NATIVO}/CanalDelRastro.java`);

        expect(canal).toContain('ALMACEN_DE_LA_APP = "CapacitorStorage"');
        expect(canal).toContain('CLAVE_DEL_TOKEN = "terreno.token"');

        for (const clase of ['RastroNativoPlugin', 'CanalDelRastro', 'ServicioDeRastro']) {
            expect(leer(`${NATIVO}/${clase}.java`), clase).not.toMatch(/getString\("token"/);
            expect(leer(`${NATIVO}/${clase}.java`), clase).not.toMatch(/putString\("token"/);
        }
        // La misma clave con que `api.js` guarda el token.
        expect(leer('resources/app-terreno/api.js')).toContain("const CLAVE_TOKEN = 'terreno.token';");
    });

    it('sus tests JVM corren en el CI', () => {
        expect(leer('.github/workflows/ci.yml')).toContain('./gradlew testDebugUnitTest --no-daemon');
    });
});

describe('la captura propia del GPS (ServicioDeRastro)', () => {
    const servicio = leer(`${NATIVO}/ServicioDeRastro.java`);
    const manifiesto = leer('android/app/src/main/AndroidManifest.xml');

    it('está declarada como servicio en primer plano de tipo «location» y sin exportar', () => {
        expect(manifiesto).toMatch(/<service\s+android:name="\.ServicioDeRastro"\s+android:exported="false"\s+android:foregroundServiceType="location"\s*\/>/);
        expect(servicio).toContain('ServiceInfo.FOREGROUND_SERVICE_TYPE_LOCATION');
        expect(leer('android/app/build.gradle')).toContain('com.google.android.gms:play-services-location');
    });

    it('se inicia y no se liga, para sobrevivir a la actividad, y el sistema la puede retomar', () => {
        expect(servicio).toMatch(/public IBinder onBind\(Intent intento\) \{\s*return null;\s*\}/);
        expect(servicio).toContain('return START_STICKY;');
        expect(servicio).toContain('ReglasDeCaptura.debeRetomar(');
    });

    it('la notificación fija dice lo mismo que ya decía la del plugin del GPS: ningún texto nuevo', () => {
        const web = leer('resources/app-terreno/terreno-nativo.js');

        for (const texto of ['Turno activo', 'Reportando tu posición a la central mientras dure el turno.']) {
            expect(web).toContain(`'${texto}'`);
            expect(servicio).toContain(`"${texto}"`);
        }
    });

    it('conserva los 25 metros entre puntos del rastro', () => {
        expect(leer(`${NATIVO}/ReglasDeCaptura.java`)).toContain('METROS_ENTRE_PUNTOS = 25f');
        expect(leer('resources/app-terreno/terreno-nativo.js')).toContain('distanceFilter: 25');
    });
});
```

Verificación:
```
bash "$S/verificar.sh" rastro-nativo-captura 2 --rojo 'npx vitest run resources/app-terreno/rastro-nativo-candado.test.ts'
bash "$S/verificar.sh" rastro-nativo-captura 2 'npx vitest run resources/app-terreno/rastro-nativo-candado.test.ts'
bash "$S/verificar.sh" rastro-nativo-captura 2 'npm run app:build && npx cap sync android && ANDROID_HOME="$HOME/Android/Sdk" android/gradlew -p android --offline --no-daemon :app:testDebugUnitTest :app:assembleDebug :app:compileDebugAndroidTestJavaWithJavac'
bash "$S/verificar.sh" rastro-nativo-captura 2 'node --test tests/js/*.test.js'
```

Commit: `feat(terreno): servicio propio en primer plano que captura el GPS sin depender de la actividad`

## Tarea 3

**El interruptor `rastro-nativo-captura`, apagado, y el latido configurable, en cero.**

Archivos: `config/features.php`, `config/despacho.php`, `.env.example`, `app/Http/Controllers/Api/PatrulleroController.php`, `resources/app-terreno/tipos.ts`, `tests/Feature/InterruptorDeCapturaNativaTest.php` (nuevo).

Sin migración. No se agrega al panel «Interruptores del sistema»: `php artisan feature rastro-nativo-captura encendida|apagada`.

Reglas:
1. `config/features.php`, después de `rastro-nativo-de-terreno`:
   ```php
       // La CAPTURA propia del GPS en la app de terreno (APK): un servicio en
       // primer plano del lado nativo que sigue capturando aunque Android
       // destruya la actividad. Nace APAGADA: apagada, captura el plugin de
       // siempre. Sólo cuenta junto con `rastro-nativo-de-terreno` (la captura
       // propia entrega a la cola nativa). Se apaga con
       // `php artisan feature rastro-nativo-captura apagada` y los teléfonos
       // vuelven al plugin en la relectura siguiente del turno. No se enciende
       // sin la prueba en teléfono de docs/DESPLIEGUE.md («Captura propia»).
       'rastro-nativo-captura' => false,
   ```
2. `config/despacho.php`, junto a las otras claves de terreno, con su bloque de comentario:
   ```php
       'rastro_latido_s' => (int) env('RASTRO_LATIDO_S', 0),
   ```
   (cada cuántos segundos manda la captura propia una lectura con el móvil detenido; 0 = nunca; el servidor lo acota entre 30 y 600). En `.env.example`, `RASTRO_LATIDO_S=0` con una línea de comentario, donde está `TERRENO_VERSION_MINIMA`.
3. `PatrulleroController::turnoComoArray()`, después de `'rastro_nativo' => …`:
   ```php
               // La captura propia sólo se anuncia con los DOS interruptores: sin la
               // subida nativa no tiene a quién entregarle las lecturas.
               'rastro_captura_nativa' => Feature::active('rastro-nativo-de-terreno') && Feature::active('rastro-nativo-captura'),
               // Segundos entre lecturas con el móvil detenido; 0 = nunca.
               'rastro_latido_s' => $this->latidoDelRastro(),
   ```
   y el método privado:
   ```php
       /** El latido configurado, acotado: 0 (apagado) o entre 30 y 600 segundos. */
       private function latidoDelRastro(): int
       {
           $segundos = (int) config('despacho.rastro_latido_s', 0);

           return $segundos <= 0 ? 0 : max(30, min(600, $segundos));
       }
   ```
4. `resources/app-terreno/tipos.ts`, interfaz `Patrulla`, después de `rastro_nativo` (lo exige `ContratoDeTiposDeTerrenoTest`):

```diff
diff --git a/resources/app-terreno/tipos.ts b/resources/app-terreno/tipos.ts
--- a/resources/app-terreno/tipos.ts
+++ b/resources/app-terreno/tipos.ts
@@ -48,6 +48,18 @@
      * servidor anterior no la manda.
      */
     rastro_nativo?: boolean;
+    /**
+     * Si, además, el lado nativo CAPTURA el GPS con su servicio propio, que no
+     * depende de la actividad ni del plugin del GPS (interruptores
+     * `rastro-nativo-de-terreno` y `rastro-nativo-captura`, los dos encendidos).
+     * Opcional: un servidor anterior no la manda.
+     */
+    rastro_captura_nativa?: boolean;
+    /**
+     * Cada cuántos segundos manda la captura propia una lectura con el móvil
+     * detenido (`RASTRO_LATIDO_S` del servidor). 0 o ausente: nunca.
+     */
+    rastro_latido_s?: number;
     /**
      * Cuán fresca es la última posición que tiene el SERVIDOR (F4-36), la
      * misma que ve la central. Opcional: un servidor anterior no la manda.
```

Tests de aceptación — `tests/Feature/InterruptorDeCapturaNativaTest.php` (archivo completo; ejecutado contra el código actual: 9 en rojo, como corresponde, y «no se administra desde el panel» ya pasa):

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Interruptores\InterruptoresAdministrables;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * El interruptor `rastro-nativo-captura`: quién CAPTURA el GPS en el teléfono.
 * Apagado (como nace), el plugin de terceros, ligado a la actividad, como
 * siempre. Encendido -y sólo junto con `rastro-nativo-de-terreno`, porque la
 * captura propia entrega a la cola nativa-, el servicio propio del APK
 * (`ServicioDeRastro`), que sigue capturando aunque Android destruya la actividad.
 *
 * Y el latido (`RASTRO_LATIDO_S`): cada cuántos segundos manda la captura propia
 * una lectura con el móvil detenido. Nace en 0: apagado.
 *
 * Los dos son la vuelta atrás sin repartir un APK.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);

    Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);

    Sanctum::actingAs($this->patrullero, ['terreno']);
});

it('rastro-nativo-captura nace apagado y el latido en cero', function () {
    expect(config('features'))->toHaveKey('rastro-nativo-captura')
        ->and(config('features.rastro-nativo-captura'))->toBeFalse()
        ->and(Feature::active('rastro-nativo-captura'))->toBeFalse()
        ->and(config('despacho.rastro_latido_s'))->toBe(0);
});

it('apagado, el turno dice que captura el plugin de siempre y que no hay latido', function () {
    $this->getJson('/api/patrullero/turno')
        ->assertOk()
        ->assertJsonPath('patrulla.rastro_captura_nativa', false)
        ->assertJsonPath('patrulla.rastro_latido_s', 0);
});

it('la captura propia sólo se anuncia con los DOS interruptores encendidos', function () {
    Feature::activate('rastro-nativo-captura');

    // Sin la subida nativa, la captura propia no tiene a quién entregarle.
    $this->getJson('/api/patrullero/turno')
        ->assertJsonPath('patrulla.rastro_nativo', false)
        ->assertJsonPath('patrulla.rastro_captura_nativa', false);

    Feature::activate('rastro-nativo-de-terreno');

    $this->getJson('/api/patrullero/turno')
        ->assertJsonPath('patrulla.rastro_nativo', true)
        ->assertJsonPath('patrulla.rastro_captura_nativa', true);
});

it('apagar la subida nativa apaga también el anuncio de la captura propia', function () {
    Feature::activate('rastro-nativo-de-terreno');
    Feature::activate('rastro-nativo-captura');
    Feature::deactivate('rastro-nativo-de-terreno');

    $this->getJson('/api/patrullero/turno')->assertJsonPath('patrulla.rastro_captura_nativa', false);
});

it('el latido sale de la configuración, acotado entre medio minuto y diez', function (int $configurado, int $anunciado) {
    config(['despacho.rastro_latido_s' => $configurado]);

    $this->getJson('/api/patrullero/turno')->assertJsonPath('patrulla.rastro_latido_s', $anunciado);
})->with([
    'apagado' => [0, 0],
    'negativo' => [-60, 0],
    'muy corto' => [5, 30],
    'un minuto' => [60, 60],
    'muy largo' => [86400, 600],
]);

it('no se administra desde el panel', function () {
    expect(InterruptoresAdministrables::buscar('rastro-nativo-captura'))->toBeNull();
});
```

Verificación:
```
bash "$S/verificar.sh" rastro-nativo-captura 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/InterruptorDeCapturaNativaTest.php'
bash "$S/verificar.sh" rastro-nativo-captura 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/InterruptorDeCapturaNativaTest.php tests/Feature/InterruptorDeRastroNativoTest.php tests/Feature/ContratoDeTiposDeTerrenoTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/CambiadorDeInterruptoresTest.php'
bash "$S/verificar.sh" rastro-nativo-captura 3 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-nativo-captura 3 './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" rastro-nativo-captura 3 './vendor/bin/pint --test'
```

Commit: `feat(terreno): interruptor rastro-nativo-captura, apagado, y latido del rastro configurable, en cero`

## Tarea 4

**Una sola captura: con la del lado nativo andando, el plugin del GPS no vigila; si no arranca o se cae, vuelve a vigilar.**

Archivos: `resources/app-terreno/rastro-nativo.js`, `resources/app-terreno/rastro-nativo.d.ts`, `resources/app-terreno/terreno-nativo.js`, `resources/app-terreno/terreno-nativo.d.ts`, `resources/app-terreno/arranque-nativo.ts`, `resources/app-terreno/turno.ts`, `resources/app-terreno/arranque-nativo-gps.test.ts`, `resources/app-terreno/terreno-nativo-captura-nativa.test.ts` (nuevo).

Implementación de referencia: esas rutas en `REF3/web.patch` (todo menos `tipos.ts`, que entró en la Tarea 3).

Reglas (los fragmentos son sobre el estado que deja `rastro-nativo-traspaso`):
1. `rastro-nativo.js` y `rastro-nativo.d.ts`:

```diff
diff --git a/resources/app-terreno/rastro-nativo.js b/resources/app-terreno/rastro-nativo.js
--- a/resources/app-terreno/rastro-nativo.js
+++ b/resources/app-terreno/rastro-nativo.js
@@ -36,6 +36,18 @@
 let lecturasSinConfirmar = 0;
 let escucha = null;
 let avisoDeCambio = null;
+
+/*
+ * LA CAPTURA PROPIA (`ServicioDeRastro`). Con `captura: true`, el lado nativo
+ * además CAPTURA el GPS con su propio servicio, que no depende de la actividad:
+ * el plugin del GPS deja de vigilar y la posición que la pantalla necesita (mapa,
+ * ruta) llega por el evento `posicion`. Si el lado nativo no pudo arrancarla, o
+ * la pierde después, quien llama vuelve a vigilar con el plugin del GPS.
+ */
+let capturaActiva = false;
+let escuchaDePosicion = null;
+let avisoDePosicion = null;
+let avisoDeCapturaPerdida = null;
 
 /**
  * Lo que el plugin dice de sí mismo, ya comprobado, o `null` si no se entiende.
@@ -73,33 +85,71 @@
  * El token no viaja por acá: el plugin lo lee del almacén de la app en cada
  * envío. Devuelve si el lado nativo aceptó; `false` deja a la web de dueña.
  *
- * @param {{ servidor: string, version: string, turno: number, alCambiar?: (informe: import('./rastro-nativo.js').InformeDelRastroNativo) => void }} opciones
+ * Con `captura`, le pide además que capture con su servicio propio; si lo logró
+ * se sabe con `capturaNativaActiva()`.
+ *
+ * @param {import('./rastro-nativo.js').OpcionesDelRastroNativo} opciones
  * @returns {Promise<boolean>}
  */
-export async function iniciarRastroNativo({ servidor, version, turno, alCambiar }) {
+export async function iniciarRastroNativo({ servidor, version, turno, alCambiar, captura = false, latidoS = 0, alPosicion, alPerderCaptura }) {
     iniciado = false;
     confirmado = false;
     lecturasSinConfirmar = 0;
+    capturaActiva = false;
     avisoDeCambio = alCambiar ?? null;
-
-    try {
-        const informe = interpretarInforme(await RastroNativo.iniciar({ servidor, version, ambito: String(turno) }));
+    avisoDePosicion = alPosicion ?? null;
+    avisoDeCapturaPerdida = alPerderCaptura ?? null;
+
+    try {
+        // `captura` y `latidoS` sólo viajan cuando se piden: un APK anterior a la
+        // captura propia los ignora y sigue con el plugin del GPS.
+        const crudo = await RastroNativo.iniciar({
+            servidor,
+            version,
+            ambito: String(turno),
+            ...(captura ? { captura: true, latidoS: Number.isInteger(latidoS) && latidoS > 0 ? latidoS : 0 } : {}),
+        });
+        const informe = interpretarInforme(crudo);
 
         if (informe?.estado !== 'activo') {
             return false;
         }
 
         if (escucha === null) {
-            escucha = await RastroNativo.addListener('cambio', (crudo) => {
-                const cambio = interpretarInforme(crudo);
-
-                if (cambio !== null) {
-                    avisoDeCambio?.(cambio);
+            escucha = await RastroNativo.addListener('cambio', (cambioCrudo) => {
+                const cambio = interpretarInforme(cambioCrudo);
+
+                if (cambio === null) {
+                    return;
                 }
+
+                // La captura propia se detuvo sola (permiso revocado, el sistema no
+                // la dejó seguir): que el plugin del GPS vuelva a vigilar.
+                if (capturaActiva && cambioCrudo?.captura !== true && cambio.estado === 'activo') {
+                    capturaActiva = false;
+                    avisoDeCapturaPerdida?.();
+                }
+
+                avisoDeCambio?.(cambio);
             });
         }
 
         iniciado = true;
+
+        if (captura && crudo?.captura === true) {
+            if (escuchaDePosicion === null) {
+                escuchaDePosicion = await RastroNativo.addListener('posicion', (lectura) => {
+                    if (capturaActiva && Number.isFinite(lectura?.latitude) && Number.isFinite(lectura?.longitude)) {
+                        avisoDePosicion?.({ latitude: lectura.latitude, longitude: lectura.longitude, time: lectura.time });
+                    }
+                });
+            }
+
+            // Con la captura propia no hay traspaso que confirmar: la web nunca
+            // recibe lecturas que enviar.
+            capturaActiva = true;
+            confirmado = true;
+        }
 
         return true;
     } catch {
@@ -146,6 +196,11 @@
     return { seHaceCargo: false, pendientes: undefined };
 }
 
+/** Si el lado nativo captura el GPS con su servicio propio (el plugin del GPS no debe vigilar). */
+export function capturaNativaActiva() {
+    return iniciado && capturaActiva;
+}
+
 /** Si la web debe callarse porque el lado nativo ya confirmó que envía. */
 export function rastroNativoConfirmado() {
     return iniciado && confirmado;
@@ -164,6 +219,7 @@
     iniciado = false;
     confirmado = false;
     lecturasSinConfirmar = 0;
+    capturaActiva = false;
 
     try {
         if (! borrar && estabaIniciado) {
diff --git a/resources/app-terreno/rastro-nativo.d.ts b/resources/app-terreno/rastro-nativo.d.ts
--- a/resources/app-terreno/rastro-nativo.d.ts
+++ b/resources/app-terreno/rastro-nativo.d.ts
@@ -19,12 +19,30 @@
 
 export declare function interpretarInforme(valor: unknown): InformeDelRastroNativo | null;
 
-export declare function iniciarRastroNativo(opciones: {
+/** Una lectura del servicio propio, para el mapa y la ruta de la pantalla. */
+export interface LecturaDelRastroNativo {
+    latitude: number;
+    longitude: number;
+    time?: number;
+}
+
+export interface OpcionesDelRastroNativo {
     servidor: string;
     version: string;
     turno: number;
     alCambiar?: (informe: InformeDelRastroNativo) => void;
-}): Promise<boolean>;
+    /** Pedir además la captura propia del lado nativo (`ServicioDeRastro`). */
+    captura?: boolean;
+    /** Cada cuántos segundos mandar una lectura con el móvil detenido; 0 = nunca. */
+    latidoS?: number;
+    alPosicion?: (lectura: LecturaDelRastroNativo) => void;
+    /** La captura propia se detuvo sola: hay que volver a vigilar con el plugin del GPS. */
+    alPerderCaptura?: () => void;
+}
+
+export declare function iniciarRastroNativo(opciones: OpcionesDelRastroNativo): Promise<boolean>;
+
+export declare function capturaNativaActiva(): boolean;
 
 export declare function consultarRastroNativo(): Promise<{ seHaceCargo: boolean; pendientes: number | undefined }>;
 
```

   `captura` y `latidoS` sólo viajan al plugin cuando se pide la captura: sin ella, `iniciar()` recibe exactamente lo mismo que antes (los tests de la etapa anterior lo fijan). Con la captura propia confirmada por el informe no hay traspaso que esperar: la web nunca recibe lecturas que enviar.

2. `terreno-nativo.js` y `terreno-nativo.d.ts`:

```diff
diff --git a/resources/app-terreno/terreno-nativo.js b/resources/app-terreno/terreno-nativo.js
--- a/resources/app-terreno/terreno-nativo.js
+++ b/resources/app-terreno/terreno-nativo.js
@@ -5,7 +5,7 @@
 import { Camera, CameraResultType, CameraSource } from '@capacitor/camera';
 import { App } from '@capacitor/app';
 import { alAccionEntregada, cabecerasDeVersion, encolar, esperaDelServidorMs, generacionDeSesion, pedir, rastroAtascado, sePuedeReintentar, servidor, vaciarCola } from './api.js';
-import { adelantarRastroNativo, consultarRastroNativo, detenerRastroNativo, iniciarRastroNativo } from './rastro-nativo.js';
+import { adelantarRastroNativo, capturaNativaActiva, consultarRastroNativo, detenerRastroNativo, informeDelRastroNativo, iniciarRastroNativo } from './rastro-nativo.js';
 
 /**
  * Lo que la app hace y la PWA no puede: seguir reportando con la pantalla
@@ -95,6 +95,37 @@
 
     await ajustarRastroNativo(opciones, alReportar);
 
+    // UNA SOLA CAPTURA: si el lado nativo captura con su servicio propio, el
+    // plugin del GPS no vigila (y si venía vigilando, se retira).
+    if (capturaNativaActiva()) {
+        await soltarVigilante();
+
+        return;
+    }
+
+    await arrancarVigilante(alReportar, opciones);
+}
+
+/** Retira el vigilante del plugin del GPS, si hay uno. */
+async function soltarVigilante() {
+    if (vigilancia === null) {
+        return;
+    }
+
+    const id = vigilancia;
+
+    vigilancia = null;
+    await BackgroundGeolocation.removeWatcher({ id });
+}
+
+/** Si ya se intentó pasar a la captura propia después de que el vigilante entregó un punto. */
+let capturaReintentada = false;
+
+/**
+ * Vigila con el plugin del GPS: el camino de siempre, y el respaldo de la
+ * captura propia del lado nativo.
+ */
+async function arrancarVigilante(alReportar, opciones = {}) {
     if (vigilancia !== null) {
         return;
     }
@@ -133,6 +164,19 @@
                 longitud: posicion.longitude,
                 ...(nativo.pendientes === undefined ? {} : { rastroPendiente: nativo.pendientes }),
             });
+
+            // El servidor pidió la captura propia y no arrancó (lo usual: faltaba
+            // el permiso de ubicación, que este vigilante acaba de conseguir). Que
+            // haya llegado un punto dice que ya se puede: UN intento más.
+            if (opciones?.rastroNativo === true && opciones.capturaNativa === true && ! capturaNativaActiva() && ! capturaReintentada) {
+                capturaReintentada = true;
+                claveDelRastroNativo = undefined;
+                await ajustarRastroNativo(opciones, alReportar);
+
+                if (capturaNativaActiva()) {
+                    await soltarVigilante();
+                }
+            }
         },
     );
 
@@ -199,10 +243,10 @@
 }
 
 /**
- * A qué turno le sube el rastro el lado nativo, o `null` si el dueño es la web.
- * `undefined`: todavía no se decidió en esta vida del módulo.
- */
-let turnoDelRastroNativo;
+ * Con qué se inició el lado nativo -turno, captura propia y latido-, o `null` si
+ * el dueño es la web. `undefined`: todavía no se decidió en esta vida del módulo.
+ */
+let claveDelRastroNativo;
 
 /**
  * Enciende, cambia de turno o apaga la subida nativa del rastro según lo que
@@ -211,13 +255,16 @@
  */
 async function ajustarRastroNativo(opciones, alReportar) {
     const turno = opciones?.rastroNativo === true && Number.isInteger(opciones.turno) ? opciones.turno : null;
-
-    if (turno === turnoDelRastroNativo) {
-        return;
-    }
-
-    const anterior = turnoDelRastroNativo;
-    turnoDelRastroNativo = turno;
+    const captura = turno !== null && opciones.capturaNativa === true;
+    const latidoS = captura && Number.isInteger(opciones.latidoS) && opciones.latidoS > 0 ? opciones.latidoS : 0;
+    const clave = turno === null ? null : `${turno}|${captura ? 'captura' : 'plugin'}|${latidoS}`;
+
+    if (clave === claveDelRastroNativo) {
+        return;
+    }
+
+    const anterior = claveDelRastroNativo;
+    claveDelRastroNativo = clave;
 
     if (turno === null) {
         // Apagado desde el servidor (o nunca encendido): vuelve el camino web.
@@ -241,6 +288,23 @@
                 alReportar?.({ rastroDetenido: informe.estado });
             }
         },
+        captura,
+        latidoS,
+        // Con la captura propia el plugin del GPS no entrega nada: la posición
+        // para el mapa y la ruta llega del servicio nativo.
+        alPosicion: async (lectura) => {
+            const informe = await informeDelRastroNativo();
+
+            alReportar?.({
+                latitud: lectura.latitude,
+                longitud: lectura.longitude,
+                ...(informe === null ? {} : { rastroPendiente: informe.pendientes }),
+            });
+        },
+        // La captura propia se detuvo sola: vuelve a vigilar el plugin del GPS.
+        alPerderCaptura: () => {
+            void arrancarVigilante(alReportar, opciones);
+        },
     });
 }
 
@@ -249,7 +313,8 @@
 
     // Cierre de sesión: la cola nativa y su clave se destruyen SIEMPRE, haya o no
     // vigilante en esta vida del módulo (pudo quedar de un proceso anterior).
-    turnoDelRastroNativo = undefined;
+    claveDelRastroNativo = undefined;
+    capturaReintentada = false;
     await detenerRastroNativo(true);
 
     // El turno siguiente arranca con la ventana abierta: su primer punto sale directo.
diff --git a/resources/app-terreno/terreno-nativo.d.ts b/resources/app-terreno/terreno-nativo.d.ts
--- a/resources/app-terreno/terreno-nativo.d.ts
+++ b/resources/app-terreno/terreno-nativo.d.ts
@@ -27,6 +27,10 @@
 export interface OpcionesDelGps {
     rastroNativo?: boolean;
     turno?: number;
+    /** `patrulla.rastro_captura_nativa`: que capture el servicio propio del lado nativo. */
+    capturaNativa?: boolean;
+    /** `patrulla.rastro_latido_s`: segundos entre lecturas con el móvil detenido; 0 = nunca. */
+    latidoS?: number;
 }
 
 /** Lo mínimo del incidente que el aviso nativo necesita. */
```

   En resumen: `iniciarGpsDeFondo` ajusta primero el lado nativo; si quedó capturando, retira el vigilante del plugin del GPS (si lo había) y no agrega otro; si no, vigila como antes. El vigilante del plugin es además quien pide el permiso de ubicación (`requestPermissions: true`): cuando entrega su primer punto se hace UN intento más de pasar a la captura propia. La posición para el mapa y la ruta llega por `alPosicion`. Si la captura propia se cae sola, `alPerderCaptura` vuelve a vigilar con el plugin.

3. `arranque-nativo.ts` y `turno.ts`:

```diff
diff --git a/resources/app-terreno/arranque-nativo.ts b/resources/app-terreno/arranque-nativo.ts
--- a/resources/app-terreno/arranque-nativo.ts
+++ b/resources/app-terreno/arranque-nativo.ts
@@ -217,7 +217,7 @@
 export async function arrancarGpsDelTurno(opciones: OpcionesDelGps = {}): Promise<void> {
     // Con el rastro nativo, el turno forma parte de la firma: otro turno es otra
     // cola en el teléfono. Con el camino web la firma no cambia nunca, igual que antes.
-    const firma = opciones.rastroNativo === true ? `nativo:${opciones.turno ?? 0}` : 'web';
+    const firma = opciones.rastroNativo === true ? `nativo:${opciones.turno ?? 0}:${opciones.capturaNativa === true ? 'captura' : 'plugin'}:${opciones.latidoS ?? 0}` : 'web';
 
     if (gpsArrancado && firma === firmaDelGps) {
         return;
diff --git a/resources/app-terreno/turno.ts b/resources/app-terreno/turno.ts
--- a/resources/app-terreno/turno.ts
+++ b/resources/app-terreno/turno.ts
@@ -2400,7 +2400,12 @@
             // Encender el GPS o suscribirse al canal de quien ya salió es
             // reportar la posición de un aparato sin sesión.
             if (datos.patrulla !== null && !salioDesde(generacion)) {
-                await arrancarGpsDelTurno({ rastroNativo: datos.patrulla.rastro_nativo === true, turno: datos.patrulla.id });
+                await arrancarGpsDelTurno({
+                    rastroNativo: datos.patrulla.rastro_nativo === true,
+                    turno: datos.patrulla.id,
+                    capturaNativa: datos.patrulla.rastro_captura_nativa === true,
+                    latidoS: datos.patrulla.rastro_latido_s ?? 0,
+                });
 
                 if (salioDesde(generacion)) {
                     return;
```

4. Nada de coordenadas en `console.*`. El pánico no cambia: sale por la cola de acciones de la web, y al llegar a la central `enviarRastroYa()` adelanta el rastro, que ahora además pide una lectura fresca al servicio.

Tests de aceptación.

`resources/app-terreno/terreno-nativo-captura-nativa.test.ts` (archivo completo; 17 tests):

```ts
/**
 * @vitest-environment node
 *
 * UNA SOLA CAPTURA DEL GPS.
 *
 * Con `patrulla.rastro_captura_nativa` encendido, el lado nativo captura con su
 * servicio propio (`ServicioDeRastro`), que sigue vivo aunque Android destruya la
 * actividad. El plugin del GPS entonces NO vigila -serían dos capturas y dos
 * notificaciones-, y la posición que la pantalla necesita para el mapa y la ruta
 * llega por el evento `posicion` del plugin propio. Si el lado nativo no puede
 * capturar (falta el permiso, Android no deja iniciar el servicio, APK anterior)
 * o deja de hacerlo, vuelve a vigilar el plugin del GPS. Mismo arnés que
 * `terreno-nativo-rastro-nativo.test.ts`.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

const nativo = vi.hoisted(() => ({
    alPosicionDelPlugin: null as null | ((posicion: unknown, error?: unknown) => Promise<void>),
    alCambio: null as null | ((informe: unknown) => void),
    alPosicion: null as null | ((lectura: unknown) => void),
    vigilantes: 0,
    retirados: 0,
    recibidos: 0,
    pendientes: 0,
    /** Si el lado nativo logra arrancar su captura propia. `null`: un APK que no la conoce. */
    puedeCapturar: true as boolean | null,
    iniciar: [] as Record<string, unknown>[],
    detener: [] as unknown[],
}));

vi.mock('@capacitor/core', () => {
    const informe = (captura: boolean | null, estado = 'activo') => ({
        estado,
        pendientes: nativo.pendientes,
        recibidos: nativo.recibidos,
        entregados: 0,
        rechazados: 0,
        descartados: 0,
        ultimoEnvioEn: 0,
        ...(captura === null ? {} : { captura }),
    });

    return {
        registerPlugin: (nombre: string) => {
            if (nombre === 'BackgroundGeolocation') {
                return {
                    addWatcher: async (_opciones: unknown, alPosicion: (posicion: unknown, error?: unknown) => Promise<void>) => {
                        nativo.alPosicionDelPlugin = alPosicion;
                        nativo.vigilantes += 1;

                        return `vigilante-${nativo.vigilantes}`;
                    },
                    removeWatcher: async () => {
                        nativo.retirados += 1;
                    },
                    openSettings: async () => {},
                };
            }

            if (nombre === 'RastroNativo') {
                return {
                    iniciar: async (opciones: Record<string, unknown>) => {
                        nativo.iniciar.push(opciones);

                        return informe(nativo.puedeCapturar === null ? null : opciones.captura === true && nativo.puedeCapturar);
                    },
                    detener: async (opciones: unknown) => {
                        nativo.detener.push(opciones);

                        return informe(false, 'detenido');
                    },
                    estado: async () => informe(nativo.puedeCapturar),
                    enviarYa: async () => informe(nativo.puedeCapturar),
                    addListener: async (evento: string, oyente: (dato: unknown) => void) => {
                        if (evento === 'cambio') {
                            nativo.alCambio = oyente;
                        } else {
                            nativo.alPosicion = oyente;
                        }

                        return { remove: async () => {} };
                    },
                };
            }

            return {};
        },
    };
});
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
const { detenerGpsDeFondo, iniciarGpsDeFondo } = await import('./terreno-nativo.js');

const pedidos: string[] = [];

type Reporte = { latitud?: number; longitud?: number; rastroPendiente?: number; rastroDetenido?: string };

const CON_CAPTURA = { rastroNativo: true, turno: 42, capturaNativa: true, latidoS: 0 };

const informeDeCambio = (captura: boolean, estado = 'activo') => ({
    estado,
    pendientes: 0,
    recibidos: 5,
    entregados: 5,
    rechazados: 0,
    descartados: 0,
    ultimoEnvioEn: 0,
    captura,
});

/** Los vigilantes del plugin del GPS que siguen vivos. */
const vigilando = (): number => nativo.vigilantes - nativo.retirados;

function llegaPosicionDelPlugin(n: number): Promise<void> {
    return (nativo.alPosicionDelPlugin as (posicion: unknown) => Promise<void>)({
        latitude: -34.06 - n / 100000,
        longitude: -70.72,
        time: Date.now(),
    });
}

beforeEach(async () => {
    vi.useFakeTimers({ now: Date.parse('2026-11-19T12:00:00.000Z') });
    ventanaNueva();

    pedidos.length = 0;
    (globalThis as Record<string, unknown>).fetch = async (url: string) => {
        pedidos.push(String(url).replace(/^.*\/api\/patrullero\//, ''));

        return { ok: true, status: 200, headers: { get: () => null }, json: async () => ({}) };
    };

    nativo.puedeCapturar = true;
    nativo.recibidos = 0;
    nativo.pendientes = 0;

    await detenerGpsDeFondo();
    await olvidarCola();
    olvidarEsperas();

    nativo.iniciar.length = 0;
    nativo.detener.length = 0;
    nativo.vigilantes = 0;
    nativo.retirados = 0;
    nativo.alPosicionDelPlugin = null;

    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
});

afterEach(() => {
    vi.useRealTimers();
});

describe('con la captura propia encendida por el servidor', () => {
    it('le pide al lado nativo que capture, y el plugin del GPS no vigila', async () => {
        await iniciarGpsDeFondo(undefined, CON_CAPTURA);

        expect(nativo.iniciar).toEqual([
            { servidor: 'https://seguridad.municipalidadgraneros.cl', version: '', ambito: '42', captura: true, latidoS: 0 },
        ]);
        expect(vigilando()).toBe(0);
        expect(JSON.stringify(nativo.iniciar)).not.toContain('token-del-turno');
    });

    it('el latido que fijó el servidor viaja al lado nativo', async () => {
        await iniciarGpsDeFondo(undefined, { ...CON_CAPTURA, latidoS: 60 });

        expect(nativo.iniciar[0]).toMatchObject({ captura: true, latidoS: 60 });
    });

    it('la posición para el mapa y la ruta llega del servicio nativo, y la web no envía ni encola nada', async () => {
        const reportes: Reporte[] = [];

        await iniciarGpsDeFondo((reporte: Reporte) => void reportes.push(reporte), CON_CAPTURA);

        nativo.pendientes = 3;
        nativo.alPosicion?.({ latitude: -34.0601, longitude: -70.7201, time: Date.now() });
        await vi.advanceTimersByTimeAsync(0);

        expect(reportes).toEqual([{ latitud: -34.0601, longitud: -70.7201, rastroPendiente: 3 }]);
        expect(pedidos).toEqual([]);
        expect(await leerCola()).toEqual([]);
    });

    it('una «posición» que no trae números no llega a la pantalla', async () => {
        const reportes: Reporte[] = [];

        await iniciarGpsDeFondo((reporte: Reporte) => void reportes.push(reporte), CON_CAPTURA);

        nativo.alPosicion?.({ latitude: 'norte', longitude: null });
        nativo.alPosicion?.(null);
        await vi.advanceTimersByTimeAsync(0);

        expect(reportes).toEqual([]);
    });

    it('si el plugin del GPS ya vigilaba (el servidor la enciende con el turno abierto), se retira', async () => {
        await iniciarGpsDeFondo(undefined, { rastroNativo: true, turno: 42 });
        expect(vigilando()).toBe(1);

        await iniciarGpsDeFondo(undefined, CON_CAPTURA);

        expect(vigilando()).toBe(0);
        expect(nativo.iniciar).toHaveLength(2);
    });

    it('si el servidor la apaga con el turno abierto, vuelve a vigilar el plugin del GPS y el envío nativo sigue', async () => {
        await iniciarGpsDeFondo(undefined, CON_CAPTURA);
        await iniciarGpsDeFondo(undefined, { rastroNativo: true, turno: 42, capturaNativa: false });

        expect(vigilando()).toBe(1);
        expect(nativo.iniciar[1]).toEqual({ servidor: 'https://seguridad.municipalidadgraneros.cl', version: '', ambito: '42' });
        expect(nativo.detener).toEqual([]);
    });

    it('si la captura propia se detiene sola, vuelve a vigilar el plugin del GPS', async () => {
        await iniciarGpsDeFondo(undefined, CON_CAPTURA);
        expect(vigilando()).toBe(0);

        nativo.alCambio?.(informeDeCambio(false));
        await vi.advanceTimersByTimeAsync(0);

        expect(vigilando()).toBe(1);

        // Un segundo aviso igual no suma otro vigilante.
        nativo.alCambio?.(informeDeCambio(false));
        await vi.advanceTimersByTimeAsync(0);

        expect(vigilando()).toBe(1);
    });

    it('si lo que cambió es que no hay sesión, no se vuelve a vigilar: se relee el turno', async () => {
        const reportes: Reporte[] = [];

        await iniciarGpsDeFondo((reporte: Reporte) => void reportes.push(reporte), CON_CAPTURA);

        nativo.alCambio?.(informeDeCambio(false, 'sesion_vencida'));
        await vi.advanceTimersByTimeAsync(0);

        expect(vigilando()).toBe(0);
        expect(reportes).toEqual([{ rastroDetenido: 'sesion_vencida' }]);
    });

    it('al cerrar sesión se detiene todo y se destruye la cola nativa', async () => {
        await iniciarGpsDeFondo(undefined, CON_CAPTURA);
        await detenerGpsDeFondo();

        expect(nativo.detener).toEqual([{ borrar: true }]);
        expect(vigilando()).toBe(0);
    });
});

describe('cuando el lado nativo no puede capturar', () => {
    it('vigila el plugin del GPS, como antes (falta el permiso, o Android no deja iniciar el servicio)', async () => {
        nativo.puedeCapturar = false;

        await iniciarGpsDeFondo(undefined, CON_CAPTURA);

        expect(nativo.iniciar[0]).toMatchObject({ captura: true });
        expect(vigilando()).toBe(1);
    });

    it('con un APK que no conoce la captura propia, también', async () => {
        nativo.puedeCapturar = null;

        await iniciarGpsDeFondo(undefined, CON_CAPTURA);

        expect(vigilando()).toBe(1);
    });

    it('cuando el vigilante entrega un punto (ya hay permiso) lo intenta UNA vez más y, si arranca, el plugin del GPS se retira', async () => {
        nativo.puedeCapturar = false;

        await iniciarGpsDeFondo(undefined, CON_CAPTURA);
        expect(nativo.iniciar).toHaveLength(1);

        nativo.puedeCapturar = true;
        await llegaPosicionDelPlugin(1);

        expect(nativo.iniciar).toHaveLength(2);
        expect(vigilando()).toBe(0);
    });

    it('si el segundo intento tampoco arranca, no insiste con cada punto', async () => {
        nativo.puedeCapturar = false;

        await iniciarGpsDeFondo(undefined, CON_CAPTURA);
        await llegaPosicionDelPlugin(1);
        await llegaPosicionDelPlugin(2);
        await llegaPosicionDelPlugin(3);

        expect(nativo.iniciar).toHaveLength(2);
        expect(vigilando()).toBe(1);
    });
});

describe('sin la captura propia', () => {
    it('`captura` y `latidoS` no viajan: el plugin del rastro recibe lo mismo que antes', async () => {
        await iniciarGpsDeFondo(undefined, { rastroNativo: true, turno: 42, latidoS: 60 });

        expect(nativo.iniciar).toEqual([{ servidor: 'https://seguridad.municipalidadgraneros.cl', version: '', ambito: '42' }]);
        expect(vigilando()).toBe(1);
    });

    it('la captura propia no se pide sin el rastro nativo: sin subida nativa no tiene a quién entregarle', async () => {
        await iniciarGpsDeFondo(undefined, { rastroNativo: false, turno: 42, capturaNativa: true });

        expect(nativo.iniciar).toEqual([]);
        expect(vigilando()).toBe(1);
    });
});
```

`resources/app-terreno/arranque-nativo-gps.test.ts`, un caso más:

```diff
diff --git a/resources/app-terreno/arranque-nativo-gps.test.ts b/resources/app-terreno/arranque-nativo-gps.test.ts
--- a/resources/app-terreno/arranque-nativo-gps.test.ts
+++ b/resources/app-terreno/arranque-nativo-gps.test.ts
@@ -167,6 +167,20 @@
         releer.mockRestore();
     });
 
+    it('si el servidor enciende la captura propia o cambia el latido con el turno abierto, el puente se entera', async () => {
+        await arrancarGpsDelTurno({ rastroNativo: true, turno: 42 });
+        await arrancarGpsDelTurno({ rastroNativo: true, turno: 42, capturaNativa: true, latidoS: 0 });
+        await arrancarGpsDelTurno({ rastroNativo: true, turno: 42, capturaNativa: true, latidoS: 0 });
+
+        expect(cuenta.iniciar).toBe(2);
+        expect(cuenta.opciones[1]).toEqual({ rastroNativo: true, turno: 42, capturaNativa: true, latidoS: 0 });
+
+        await arrancarGpsDelTurno({ rastroNativo: true, turno: 42, capturaNativa: true, latidoS: 60 });
+        await arrancarGpsDelTurno({ rastroNativo: true, turno: 42, capturaNativa: false, latidoS: 60 });
+
+        expect(cuenta.iniciar).toBe(4);
+    });
+
     it('salir() deja en cero los puntos que guardaba el lado nativo', async () => {
         await arrancarGpsDelTurno({ rastroNativo: true, turno: 42 });
         await cuenta.alReportar?.({ latitud: -34.06, longitud: -70.72, rastroPendiente: 12 });
```

Verificación:
```
bash "$S/verificar.sh" rastro-nativo-captura 4 --rojo 'npx vitest run resources/app-terreno/terreno-nativo-captura-nativa.test.ts resources/app-terreno/arranque-nativo-gps.test.ts'
bash "$S/verificar.sh" rastro-nativo-captura 4 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" rastro-nativo-captura 4 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rastro-nativo-captura 4 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-nativo-captura 4 'npm run app:build'
```

Commit: `feat(terreno): con la captura propia andando el plugin del GPS no vigila, y vuelve a vigilar si se cae`

## Tarea 5

**La documentación: qué se valida sólo en teléfono, cómo encender y cómo volver atrás.**

Archivos: `CHANGELOG.md`, `docs/DESPLIEGUE.md`.

Reglas:
1. `CHANGELOG.md` → «Agregado» de «[Sin publicar]»: captura propia del GPS en la app de terreno (APK siguiente) detrás de `rastro-nativo-captura`, **apagado**; qué hace encendido (servicio en primer plano propio que sigue capturando aunque Android cierre la pantalla de la app; una sola captura; vuelta al plugin de siempre por comando); el latido `RASTRO_LATIDO_S`, en 0; «**Al desplegar:** nada que configurar; no hay migraciones. `RASTRO_LATIDO_S` es opcional y nace en 0. **No encender** sin la prueba en teléfono de `docs/DESPLIEGUE.md` → «Captura propia»»; y los candados: `android/app/src/test/java/cl/graneros/seguridad/terreno/ReglasDeCapturaTest.java`, `resources/app-terreno/terreno-nativo-captura-nativa.test.ts`, `resources/app-terreno/rastro-nativo-candado.test.ts`, `tests/Feature/InterruptorDeCapturaNativaTest.php`. Sin coordenadas ni nombres de personas.
2. `docs/DESPLIEGUE.md`, dentro de «## La app de terreno (APK)», después de «Rastro nativo», una subsección «### Captura propia (`rastro-nativo-captura`): encender, validar en teléfono y volver atrás» con, en este orden:
   - (a) Qué es y qué requiere: `rastro-nativo-de-terreno` encendido y validado antes; APK con este plan; ubicación «todo el tiempo» y sin optimización de batería («Preparar este teléfono»).
   - (b) Encender y apagar por comando; los teléfonos lo toman en la relectura siguiente del turno. Apagarlo devuelve la captura al plugin de siempre sin tocar la subida nativa.
   - (c) **Lo que SÓLO se valida en un teléfono real, uno por uno, antes de encender para la flota** (ninguno se pudo comprobar en el desarrollo): que el servicio arranca con la app a la vista y aparece UNA notificación «Turno activo» (no dos); que con la pantalla apagada siguen entrando puntos; que al cerrar la app desde las recientes el servicio sigue y siguen entrando puntos; que tras forzar la muerte del proceso (`adb shell am kill cl.graneros.seguridad.terreno` con la app en segundo plano) el sistema lo vuelve a levantar y retoma, y cuánto tarda; que con la ubicación sólo «mientras se usa la app» no retoma y la app, al abrirse, vuelve a capturar; que al cerrar sesión desaparece la notificación; que al cerrar el turno desde la sala el servicio se detiene solo en el primer envío rechazado; que al revocar el permiso de ubicación en Ajustes la app vuelve al plugin y lo avisa; el comportamiento en cada marca de teléfono de la flota; y la batería de un turno completo comparada con el plugin.
   - (d) La medición: las mismas dos consultas de «Rastro nativo», con el mismo criterio (95 % de los puntos con 30 s o menos de atraso con señal), más ningún hueco de más de 60 s en movimiento **incluyendo** el tramo posterior a cerrar la app desde las recientes.
   - (e) El latido: `RASTRO_LATIDO_S` (0 = apagado; entre 30 y 600). Encenderlo es una decisión de la Dirección: cambia lo que la sala ve de una patrulla detenida y suma una fila por intervalo al rastro. Cada latido es una lectura real con su hora real.
   - (f) A saber: con la captura propia, cerrar la app desde las recientes YA NO detiene el reporte de posición; se detiene al cerrar sesión, al cerrarse el turno o al apagar el interruptor. La notificación fija sigue a la vista todo ese tiempo.
   - (g) Los tests instrumentados y el paso manual `./gradlew :app:connectedDebugAndroidTest`.

Verificación:
```
bash "$S/verificar.sh" rastro-nativo-captura 5 'grep -q "rastro-nativo-captura" CHANGELOG.md && grep -q "### Captura propia" docs/DESPLIEGUE.md && grep -q "RASTRO_LATIDO_S" docs/DESPLIEGUE.md && grep -q "am kill" docs/DESPLIEGUE.md'
```

Commit: `docs(terreno): captura propia del GPS: qué se valida en teléfono, cómo encender y cómo volver atrás`

## Tarea final

```
bash "$S/verificar.sh" rastro-nativo-captura final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" rastro-nativo-captura final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" rastro-nativo-captura final 'npm run test:js'
bash "$S/verificar.sh" rastro-nativo-captura final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rastro-nativo-captura final 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-nativo-captura final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" rastro-nativo-captura final './vendor/bin/pint --test'
bash "$S/verificar.sh" rastro-nativo-captura final 'red-team-fuzzer .'
bash "$S/verificar.sh" rastro-nativo-captura final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" rastro-nativo-captura final 'npm run app:build && npx cap sync android && ANDROID_HOME="$HOME/Android/Sdk" android/gradlew -p android --offline --no-daemon :app:testDebugUnitTest :app:assembleDebug :app:compileDebugAndroidTestJavaWithJavac'
```

Este plan no toca UI pública ni de consola ni agrega pantallas a la app: no lleva specs de Playwright. La notificación fija conserva los textos existentes.

Después de construir, comprobar que no quedaron archivos generados en el commit: `git status --short` no debe listar `capacitor-www/`, `android/capacitor-cordova-android-plugins/`, `android/app/build/` ni `android/.kotlin/`.

## Fuera de alcance

- **Ejecutar en un dispositivo.** El servicio sólo se compila y sus reglas se prueban en la JVM. Todo lo de la lista (c) de la Tarea 5 es validación manual en teléfono, previa a encender el interruptor.
- **Encender `rastro-nativo-captura` o el latido en producción.** Los dos nacen apagados; son decisiones posteriores a la validación en teléfono (el latido, de la Dirección).
- **Quitar el plugin de terceros** (`@capacitor-community/background-geolocation`). Queda como respaldo y como quien pide el permiso de ubicación. Retirarlo sería otro plan, después de un período con la captura propia encendida.
- **Un tope de horas para la captura** (detenerla sola pasado cierto tiempo aunque el turno siga abierto). Hoy la app tampoco lo tiene; es decisión de César. Lo que sí se acota es cuánto tiempo después el SISTEMA puede retomarla solo (12 horas).
- **Reiniciar la captura al encender el teléfono** (`BOOT_COMPLETED`).
- **Cambiar los 25 m, el intervalo de 1 s o la precisión del GPS**: la captura propia pide lo mismo que pedía el plugin, para que los dos caminos sean comparables. Ajustarlos por batería es una decisión con medición.
- **Mover el token de Sanctum a Keystore** (preexistente; decisión de César).
- **Telemetría hacia el servidor** y **un spec del camino nativo en el E2E del emulador**.
- **Agregar los interruptores al panel «Interruptores del sistema».**
- **Servidor**: ningún endpoint, validación, límite ni migración cambia. Sólo se agregan dos claves a `GET turno` y una variable de configuración.
- **iOS.**

PLAN_LISTO
