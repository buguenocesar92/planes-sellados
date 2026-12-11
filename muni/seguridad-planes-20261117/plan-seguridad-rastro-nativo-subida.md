# Plan

El lado nativo de Android de la app de terreno aprende a guardar el rastro del GPS en una cola cifrada y a subirlo por lotes a `POST /api/patrullero/ubicacion/lote` sin pasar por el WebView (plugin propio `RastroNativo`). Sólo `android/`, un candado de test y el CI. Queda instalado e INACTIVO: nadie lo inicia hasta el plan `rastro-nativo-traspaso`.

## Diagnóstico

Primera de tres etapas (`rastro-nativo-subida` → `rastro-nativo-traspaso` → `rastro-nativo-captura`). **No depende de `posiciones-por-lote`** ni toca los archivos de ese plan: puede construirse en paralelo. Diseño completo, alternativas y riesgos: `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/diseno-rastro-nativo.md`.

**Por qué no lleva interruptor propio.** El plugin sólo hace algo cuando el JavaScript llama a `RastroNativo.iniciar()`, y en este plan ningún código lo llama: un APK con este plan se comporta igual que hoy. El interruptor de servidor (`rastro-nativo-de-terreno`, apagado) y la llamada llegan juntos en `rastro-nativo-traspaso`.

**Código de referencia, ya compilado y probado fuera del repo** (carpeta `REF` = `/home/cesar/Dev/reports/muni/seguridad-planes-20261117/referencia-rastro-nativo/`):
- `REF/android.patch`: las 17 rutas de `android/` de este plan. `git apply --check` pasa sobre `63c21b78`. Con él: 42 tests JUnit nuevos en verde, `assembleDebug`, `compileDebugAndroidTestJavaWithJavac` y `lintVitalRelease` en verde.
- `REF/ci.patch` y `REF/rastro-nativo-candado.test.ts`.

Cada tarea toma de `REF` SÓLO sus archivos (lista en la tarea). Si `REF` no está, las firmas, las reglas y los tests de cada tarea alcanzan para escribirlo.

**Cómo se envía hoy (y tras `posiciones-por-lote`).**
- La captura es nativa: `terreno-nativo.js:97-106` registra un vigilante del plugin `@capacitor-community/background-geolocation` (1.2.26) con `distanceFilter: 25`. Funciona con la pantalla apagada.
- El envío es del WebView: cada punto cruza el puente hasta el oyente de `terreno-nativo.js:107-118`, que llama a `reportarUbicacion()` (`:262-314`) y de ahí a `pedir()` (`api.js:358-425`). Con `posiciones-por-lote` sale por lotes y por `CapacitorHttp`, pero **sigue dependiendo de que el JavaScript se ejecute con la app en segundo plano**. El README del plugin advierte que tras 5 minutos en segundo plano Android frena lo que nace del WebView y pide `android.useLegacyBridge` para que las entregas al JS no se detengan. En el piloto, 469 de 517 puntos llegaron con más de 2 minutos de atraso.

**Por qué se puede subir sin pasar por JS (leído en el fuente del plugin).** `node_modules/@capacitor-community/background-geolocation/android/src/main/java/com/equimaps/capacitor_background_geolocation/BackgroundGeolocationService.java:89-99`: cada lectura se reparte por `LocalBroadcastManager` con la acción `com.equimaps.capacitor_background_geolocation.broadcast` y el extra `location` (un `android.location.Location`). Recién después `BackgroundGeolocation.java:248-263` la convierte y la manda al JavaScript. Un receptor propio en el mismo proceso recibe la misma lectura.

**Lo que NO cambia con este plan** (límites a decir, no a esconder): el servicio del plugin está ligado a la actividad (`BackgroundGeolocationService.java:54-62`, `BackgroundGeolocation.java:341-346`); si Android destruye la actividad, la captura se detiene, igual que hoy. Lo que quedó en la cola nativa sobrevive en disco y sale al volver a abrir la app en el mismo turno.

**Contrato del servidor (no se toca).** `routes/api.php:152-158`; `PatrulleroController.php:66` (100 puntos por lote), `:69,711` (65.536 bytes → 413), `:709-781` (un punto inválido no tumba el lote: `200 {"aceptados":n,"rechazados":m}`); `SelloDeCaptura.php:52-55` (`capturado_en` exactamente `Y-m-d\TH:i:s.v\Z` o `Y-m-d\TH:i:sP`); `AppServiceProvider.php:584-590` (30 lotes por minuto por usuario, 429 con `Retry-After`). 401: token inválido. 403: sin la habilidad `terreno` o sin turno abierto (`SoloPatrulleroConTurno.php`). 426: versión bajo el mínimo (`X-Terreno-Version`). **409 no existe en las rutas del rastro.** Idempotencia: clave única `turno_id, vehiculo_id, registrado_en, latitud, longitud` (`PosicionVehiculo.php:39`) con `upsert` (`Vehiculo.php:436`); comprobado con un test contra el código actual (va en `rastro-nativo-traspaso`): la misma lectura enviada suelta y dentro de un lote queda en una fila.

**Token.** Vive en claro en `@capacitor/preferences` (`api.js:13,142-154`), que en Android es el `SharedPreferences` `CapacitorStorage` (`node_modules/@capacitor/preferences/android/src/main/java/com/capacitorjs/plugins/preferences/PreferencesConfiguration.java:9`), clave `terreno.token`. El lado nativo lo LEE de ahí en cada envío: no lo recibe ni guarda otra copia.

**Patrones del repo que se siguen.** Reglas en Java puro probadas en la JVM: `ReglasDeDescarga.java` + `ReglasDeDescargaTest.java` (servidor HTTP de prueba con `ServerSocket`). Cifrado con Keystore: `TokenDelCatalogo.java`, `TramosCifrados.java` (clave primero al borrar). Plugin propio registrado en `MainActivity.java:14-26`.

**Qué falta.** (1) Una cola nativa durable y cifrada. (2) La subida por lotes con reintentos. (3) El plugin que une la emisión del GPS, la cola y la subida, y que el CI corra los tests JVM (hoy ningún workflow corre `testDebugUnitTest`: `ci.yml:1222` sólo hace `assembleDebug`).

**Comprobado en este entorno:** `android/gradlew` compila y corre JUnit sin red (`--offline`, Gradle 8.14.6, JDK 21, `ANDROID_HOME=$HOME/Android/Sdk`). Gradle necesita antes `npm run app:build && npx cap sync android` (generan `capacitor-www/` y `android/capacitor-cordova-android-plugins/`, los dos ignorados por git; no modifican archivos versionados). **No comprobado:** nada se ejecutó en un emulador ni en un teléfono; el comportamiento con la pantalla apagada se valida en la prueba de terreno que deja documentada `rastro-nativo-traspaso`.

Comando Gradle de este plan (se abrevia `GRADLE` en el texto; en los bloques de verificación va completo):

```
npm run app:build && npx cap sync android && ANDROID_HOME="$HOME/Android/Sdk" android/gradlew -p android --offline --no-daemon <tareas>
```

Si la caché local de Gradle no tuviera una dependencia, repetir sin `--offline` y decirlo en el commit.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son clases chicas con colaboradores inyectados por el constructor (transporte, reloj, cifrado) para poder probarlas en la JVM; hay una sola implementación real de cada uno y ninguna jerarquía.

## Tarea 1

**La cola durable y cifrada del rastro, en Java puro.**

Archivos (todos nuevos salvo el último): `android/app/src/main/java/cl/graneros/seguridad/terreno/PuntoDeRastro.java`, `…/CifradoDeRastro.java`, `…/ColaDeRastro.java`; `android/app/src/test/java/cl/graneros/seguridad/terreno/CifradoDePrueba.java`, `…/ColaDeRastroTest.java`; `android/.gitignore` (agregar la línea `.kotlin/`: Gradle deja esa carpeta sin seguimiento).

Implementación de referencia: esos tres archivos de `main` en `REF/android.patch`.

Reglas (sin imports de `android.*` ni de `org.json` en estas clases: en los tests JVM esas clases son cascarones que lanzan):
1. `final class PuntoDeRastro` — campos `final double latitud, longitud; final long capturadoEnMs; final int bateria;` constante `SIN_BATERIA = -1`. El constructor rechaza `NaN`/infinito con `IllegalArgumentException` y deja `SIN_BATERIA` si la batería no está entre 0 y 100.
   - `String aJson()`: `{"latitud":…,"longitud":…,"capturado_en":"…"}` más `,"bateria":n` sólo si hay dato. Los números con `BigDecimal.valueOf(valor).toPlainString()` (el mismo valor que manda la web para el mismo punto, sin notación científica).
   - `static String iso8601(long ms)`: `yyyy-MM-dd'T'HH:mm:ss.SSS'Z'` en UTC, `Locale.US` (`SimpleDateFormat`: `java.time` exige API 26 y el mínimo es 24).
   - `String aLinea()` / `static PuntoDeRastro deLinea(String)`: `latitud;longitud;ms;bateria`.
   - `boolean esLaMismaLectura(PuntoDeRastro otro)`: misma hora y mismas coordenadas.
2. `interface CifradoDeRastro { byte[] cifrar(byte[] claro) throws GeneralSecurityException; byte[] descifrar(byte[] cifrado) throws GeneralSecurityException; void destruirClave(); }`.
3. `final class ColaDeRastro` — `PUNTOS_POR_LOTE = 100`, `TOPE_DE_LOTES = 100`. Constructores `ColaDeRastro(File carpeta, CifradoDeRastro cifrado)` y `ColaDeRastro(File carpeta, CifradoDeRastro cifrado, int topeDeLotes)`.
   - Un archivo por lote, `%010d.lote`, cifrado entero; escritura atómica (temporal `lote.tmp`, `getFD().sync()`, `renameTo`).
   - `synchronized boolean agregar(PuntoDeRastro)`: `false` si es la misma lectura que el anterior; si no, lo suma al lote abierto (o abre uno nuevo si no hay o ya tiene 100) y reescribe ese archivo. Pasado el tope, borra el lote MÁS VIEJO y suma sus puntos a `descartados()`.
   - `synchronized Lote tomarLote()`: el lote más antiguo, o `null`. Si es el abierto, lo SELLA (lo siguiente va a otro archivo). NO lo borra. Un archivo ilegible se borra y se cuenta.
   - `synchronized void confirmar(Lote)`: lo borra del disco.
   - `pendientes()`, `lotesPendientes()`, `descartados()`.
   - `synchronized void borrarTodo()`: `cifrado.destruirClave()` PRIMERO, después los archivos.
   - Al construirse lee la carpeta: lo que no tenga nombre de lote, esté vacío o no descifre, se borra (falla cerrado).
   - `static final class Lote { final int numero; final List<PuntoDeRastro> puntos; String cuerpo(); }` con `cuerpo()` = `{"puntos":[…]}`.
4. Sin `Log`, `printStackTrace` ni `System.out` (Ley 21.719: coordenadas fuera de los logs).

Tests de aceptación.

`android/app/src/test/java/cl/graneros/seguridad/terreno/CifradoDePrueba.java` (archivo completo):

```java
package cl.graneros.seguridad.terreno;

import java.nio.ByteBuffer;
import java.security.GeneralSecurityException;
import java.security.SecureRandom;
import java.util.Arrays;

import javax.crypto.Cipher;
import javax.crypto.SecretKey;
import javax.crypto.spec.GCMParameterSpec;
import javax.crypto.spec.SecretKeySpec;

/** AES-256-GCM con una clave en memoria: lo mismo que el Keystore, sin teléfono. */
final class CifradoDePrueba implements CifradoDeRastro {

    private SecretKey clave = nueva();
    int destrucciones;

    private static SecretKey nueva() {
        byte[] bytes = new byte[32];
        new SecureRandom().nextBytes(bytes);

        return new SecretKeySpec(bytes, "AES");
    }

    @Override
    public byte[] cifrar(byte[] claro) throws GeneralSecurityException {
        // Como el Keystore: tras destruir la clave, la siguiente escritura crea otra.
        if (clave == null) {
            clave = nueva();
        }

        Cipher cifrador = Cipher.getInstance("AES/GCM/NoPadding");
        cifrador.init(Cipher.ENCRYPT_MODE, clave);
        byte[] iv = cifrador.getIV();
        byte[] cifrado = cifrador.doFinal(claro);

        return ByteBuffer.allocate(iv.length + cifrado.length).put(iv).put(cifrado).array();
    }

    @Override
    public byte[] descifrar(byte[] cifrado) throws GeneralSecurityException {
        if (clave == null || cifrado.length <= 12) {
            throw new GeneralSecurityException("Ilegible.");
        }

        Cipher descifrador = Cipher.getInstance("AES/GCM/NoPadding");
        descifrador.init(Cipher.DECRYPT_MODE, clave, new GCMParameterSpec(128, Arrays.copyOfRange(cifrado, 0, 12)));

        return descifrador.doFinal(cifrado, 12, cifrado.length - 12);
    }

    @Override
    public void destruirClave() {
        clave = null;
        destrucciones++;
    }
}
```

`android/app/src/test/java/cl/graneros/seguridad/terreno/ColaDeRastroTest.java` (archivo completo; 12 tests en verde con la referencia):

```java
package cl.graneros.seguridad.terreno;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertNotNull;
import static org.junit.Assert.assertNull;
import static org.junit.Assert.assertTrue;

import java.io.File;
import java.io.FileOutputStream;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;

import org.junit.Before;
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.TemporaryFolder;

/** La cola durable del rastro: orden, lotes de cien, cifrado en reposo y reinicios. */
public class ColaDeRastroTest {

    private static final long INICIO = 1_795_000_000_000L;

    @Rule
    public TemporaryFolder temporal = new TemporaryFolder();

    private File carpeta;
    private CifradoDePrueba cifrado;

    @Before
    public void preparar() throws Exception {
        carpeta = temporal.newFolder("rastro");
        cifrado = new CifradoDePrueba();
    }

    private static PuntoDeRastro punto(int n) {
        return new PuntoDeRastro(-34.06 - n / 100000.0, -70.72, INICIO + n * 1000L, 80);
    }

    @Test
    public void elPuntoViajaConElFormatoQueAceptaElServidor() {
        PuntoDeRastro punto = new PuntoDeRastro(-34.0612345, -70.7254321, Long.parseLong("1795000000123"), 57);

        assertEquals(
            "{\"latitud\":-34.0612345,\"longitud\":-70.7254321,\"capturado_en\":\"" + PuntoDeRastro.iso8601(1795000000123L) + "\",\"bateria\":57}",
            punto.aJson()
        );
        // `Y-m-d\TH:i:s.v\Z`: UTC, con milisegundos y terminado en Z (SelloDeCaptura).
        assertTrue(PuntoDeRastro.iso8601(1795000000123L).matches("\\d{4}-\\d{2}-\\d{2}T\\d{2}:\\d{2}:\\d{2}\\.123Z"));
        assertEquals("1970-01-01T00:00:00.000Z", PuntoDeRastro.iso8601(0));
    }

    @Test
    public void sinBateriaLaClaveNoViajaYUnNumeroChicoNoSaleEnNotacionCientifica() {
        PuntoDeRastro punto = new PuntoDeRastro(0.00001, -70.72, 0, PuntoDeRastro.SIN_BATERIA);

        assertEquals("{\"latitud\":0.000010,\"longitud\":-70.72,\"capturado_en\":\"1970-01-01T00:00:00.000Z\"}", punto.aJson());
        assertFalse(new PuntoDeRastro(-34.06, -70.72, 0, 101).aJson().contains("bateria"));
    }

    @Test
    public void entregaLosPuntosEnOrdenYEnUnSoloLote() throws Exception {
        ColaDeRastro cola = new ColaDeRastro(carpeta, cifrado);

        for (int n = 0; n < 3; n++) {
            assertTrue(cola.agregar(punto(n)));
        }

        assertEquals(3, cola.pendientes());

        ColaDeRastro.Lote lote = cola.tomarLote();

        assertEquals(3, lote.puntos.size());
        assertEquals("{\"puntos\":[" + punto(0).aJson() + "," + punto(1).aJson() + "," + punto(2).aJson() + "]}", lote.cuerpo());
    }

    @Test
    public void unLoteNoSeBorraHastaQueSeConfirma() throws Exception {
        ColaDeRastro cola = new ColaDeRastro(carpeta, cifrado);
        cola.agregar(punto(0));

        ColaDeRastro.Lote lote = cola.tomarLote();

        assertEquals(1, cola.pendientes());
        // Se vuelve a tomar el MISMO lote: el reintento manda lo mismo.
        assertEquals(lote.cuerpo(), cola.tomarLote().cuerpo());

        cola.confirmar(lote);

        assertEquals(0, cola.pendientes());
        assertNull(cola.tomarLote());
        assertEquals(0, carpeta.listFiles().length);
    }

    @Test
    public void loQueLlegaMientrasUnLoteViajaVaAOtroLote() throws Exception {
        ColaDeRastro cola = new ColaDeRastro(carpeta, cifrado);
        cola.agregar(punto(0));

        ColaDeRastro.Lote enViaje = cola.tomarLote();
        cola.agregar(punto(1));

        assertEquals(1, enViaje.puntos.size());
        assertEquals(2, cola.pendientes());

        cola.confirmar(enViaje);
        ColaDeRastro.Lote siguiente = cola.tomarLote();

        assertEquals("{\"puntos\":[" + punto(1).aJson() + "]}", siguiente.cuerpo());
    }

    @Test
    public void losLotesLlevanComoMuchoCienPuntos() throws Exception {
        ColaDeRastro cola = new ColaDeRastro(carpeta, cifrado);

        for (int n = 0; n < 250; n++) {
            cola.agregar(punto(n));
        }

        assertEquals(250, cola.pendientes());
        assertEquals(3, cola.lotesPendientes());

        int[] esperados = { 100, 100, 50 };

        for (int esperado : esperados) {
            ColaDeRastro.Lote lote = cola.tomarLote();
            assertEquals(esperado, lote.puntos.size());
            cola.confirmar(lote);
        }
    }

    @Test
    public void laMismaLecturaDosVecesNoSeGuardaDosVeces() throws Exception {
        ColaDeRastro cola = new ColaDeRastro(carpeta, cifrado);

        assertTrue(cola.agregar(punto(7)));
        assertFalse(cola.agregar(punto(7)));
        assertEquals(1, cola.pendientes());
    }

    @Test
    public void enElDiscoNoQuedaNingunaCoordenadaEnClaro() throws Exception {
        ColaDeRastro cola = new ColaDeRastro(carpeta, cifrado);
        cola.agregar(new PuntoDeRastro(-34.0612345, -70.7254321, INICIO, 80));

        File[] archivos = carpeta.listFiles();
        assertEquals(1, archivos.length);

        String crudo = new String(Files.readAllBytes(archivos[0].toPath()), StandardCharsets.ISO_8859_1);

        assertFalse(crudo.contains("34.06"));
        assertFalse(crudo.contains("70.72"));
        assertFalse(crudo.contains(String.valueOf(INICIO)));
    }

    @Test
    public void sobreviveAUnReinicioDelProcesoConUnLoteEnViaje() throws Exception {
        ColaDeRastro antes = new ColaDeRastro(carpeta, cifrado);
        antes.agregar(punto(0));
        antes.agregar(punto(1));
        String enViaje = antes.tomarLote().cuerpo();
        antes.agregar(punto(2));

        // El proceso muere acá: nada se confirmó. Otra instancia lee la misma carpeta.
        ColaDeRastro despues = new ColaDeRastro(carpeta, cifrado);

        assertEquals(3, despues.pendientes());

        ColaDeRastro.Lote primero = despues.tomarLote();
        assertEquals(enViaje, primero.cuerpo());
        despues.confirmar(primero);

        assertEquals("{\"puntos\":[" + punto(2).aJson() + "]}", despues.tomarLote().cuerpo());
    }

    @Test
    public void conElTopeLlenoSePierdeLoMasViejoYSeCuenta() throws Exception {
        ColaDeRastro cola = new ColaDeRastro(carpeta, cifrado, 2);

        for (int n = 0; n < 250; n++) {
            cola.agregar(punto(n));
        }

        assertEquals(150, cola.pendientes());
        assertEquals(100, cola.descartados());
        assertEquals(punto(100).aJson(), cola.tomarLote().puntos.get(0).aJson());
    }

    @Test
    public void unArchivoAlteradoOSinClaveSeDescartaAlCargar() throws Exception {
        ColaDeRastro cola = new ColaDeRastro(carpeta, cifrado);
        cola.agregar(punto(0));

        File archivo = carpeta.listFiles()[0];

        try (FileOutputStream salida = new FileOutputStream(archivo)) {
            salida.write("no es un lote cifrado de verdad".getBytes(StandardCharsets.US_ASCII));
        }

        ColaDeRastro despues = new ColaDeRastro(carpeta, cifrado);

        assertEquals(0, despues.pendientes());
        assertEquals(0, carpeta.listFiles().length);

        // Y con otra clave (la del teléfono se perdió): tampoco se lee, y se borra.
        despues.agregar(punto(1));
        ColaDeRastro conOtraClave = new ColaDeRastro(carpeta, new CifradoDePrueba());

        assertEquals(0, conOtraClave.pendientes());
        assertEquals(0, carpeta.listFiles().length);
    }

    @Test
    public void borrarTodoDestruyeLaClaveYLosArchivos() throws Exception {
        ColaDeRastro cola = new ColaDeRastro(carpeta, cifrado);
        cola.agregar(punto(0));
        assertNotNull(cola.tomarLote());

        cola.borrarTodo();

        assertEquals(1, cifrado.destrucciones);
        assertEquals(0, cola.pendientes());
        assertEquals(0, carpeta.listFiles().length);
        assertNull(cola.tomarLote());
    }
}
```

Verificación:
```
bash "$S/verificar.sh" rastro-nativo-subida 1 --rojo 'npm run app:build && npx cap sync android && ANDROID_HOME="$HOME/Android/Sdk" android/gradlew -p android --offline --no-daemon :app:testDebugUnitTest --tests "cl.graneros.seguridad.terreno.ColaDeRastroTest"'
bash "$S/verificar.sh" rastro-nativo-subida 1 'npm run app:build && npx cap sync android && ANDROID_HOME="$HOME/Android/Sdk" android/gradlew -p android --offline --no-daemon :app:testDebugUnitTest --tests "cl.graneros.seguridad.terreno.ColaDeRastroTest"'
```

Commit (sólo las rutas de la tarea, `git commit --only -- <rutas>`): `feat(terreno): cola nativa cifrada para el rastro del GPS, por lotes y a prueba de reinicios`

## Tarea 2

**La subida por lotes: reglas, orquestación y transporte HTTP, en Java puro.**

Archivos nuevos: `android/app/src/main/java/cl/graneros/seguridad/terreno/ReglasDeSubida.java`, `…/SubidaDeRastro.java`, `…/TransporteHttpDelRastro.java`; `android/app/src/test/java/cl/graneros/seguridad/terreno/ReglasDeSubidaTest.java`, `…/SubidaDeRastroTest.java`, `…/TransporteHttpDelRastroTest.java`.

Implementación de referencia: esos tres archivos de `main` en `REF/android.patch`.

Reglas (mismas restricciones que la Tarea 1: Java puro, sin logs):
1. `final class ReglasDeSubida` (constructor privado):
   - `enum Veredicto { ENTREGADO, REINTENTAR, DESCARTAR, SESION_VENCIDA, SIN_TURNO }`.
   - `ESPERA_ENTRE_LOTES_MS = 5_000L`, `LOTES_POR_PASADA = 2`, `ESPERA_POR_DEFECTO_MS = 60_000L`, `ESPERA_MAXIMA_MS = 300_000L`, `ESPERA_POR_VERSION_MS = 300_000L`.
   - `static Veredicto veredicto(int estadoHttp)`: 2xx → `ENTREGADO`; 401 → `SESION_VENCIDA`; 403 → `SIN_TURNO`; 408, 425, 426, 429, 5xx y todo lo menor que 400 que no sea 2xx → `REINTENTAR`; el resto de los 4xx → `DESCARTAR` (mismo criterio que `resources/app-terreno/reintentos.js`).
   - `static long esperaTrasFalloMs(int fallosSeguidos)`: 5, 10, 20, 40 y desde el quinto 60 s.
   - `static long esperaPedidaMs(String retryAfter)`: segundos enteros (1 a 6 dígitos, con espacios alrededor) → entre 1 s y `ESPERA_MAXIMA_MS`; nulo, cero, negativo o una fecha → `ESPERA_POR_DEFECTO_MS`.
   - `static long esperaTrasRespuestaMs(int estadoHttp, String retryAfter, int fallosSeguidos)`: 429 → `esperaPedidaMs`; 426 → `ESPERA_POR_VERSION_MS`; resto → `esperaTrasFalloMs`.
   - `static boolean servidorPermitido(String base, boolean depurable)`: sólo `https://<dominio>[:puerto]` sin ruta, credenciales ni parámetros (expresión `https://([a-z0-9]([a-z0-9-]*[a-z0-9])?\.)+[a-z]{2,}(:\d{2,5})?`, comparada entera). Si `depurable` es falso, además debe cumplir `https://([a-z0-9-]+\.)*municipalidadgraneros\.cl`. Si es verdadero, también vale `http://(localhost|127\.0\.0\.1)(:\d{2,5})?`.
   - `static String versionDeclarada(String)`: la misma si es `\d{1,9}`, si no `null`.
   - `static int rechazados(String cuerpo)`: el número de `"rechazados":n` o 0.
2. `final class SubidaDeRastro`:
   - `interface Transporte { Respuesta enviar(String cuerpo) throws IOException; }`, `interface Reloj { long ahora(); }`, `static final class Respuesta { final int estado; final String retryAfter; final String cuerpo; }`.
   - Estados (cadenas): `ACTIVO = "activo"`, `DETENIDO = "detenido"`, `SESION_VENCIDA = "sesion_vencida"`, `SIN_TURNO = "sin_turno"`. Nace `DETENIDO`.
   - `SubidaDeRastro(ColaDeRastro cola, Transporte transporte, Reloj reloj)`. Sin hilos propios.
   - `activar()`: pasa a `ACTIVO` y olvida esperas. `detener(boolean borrar)`: `DETENIDO`, y con `borrar` llama a `cola.borrarTodo()`.
   - `boolean recibir(PuntoDeRastro)`: fuera de `ACTIVO` lo IGNORA (sin sesión o sin turno no se guardan coordenadas). Si no, lo agrega y devuelve `tocaEnviar(false)`. Un fallo al guardar cuenta en `descartados()` y no lanza.
   - `boolean tocaEnviar(boolean urgente)`: verdadero si está `ACTIVO`, no hay un envío en vuelo, hay pendientes, ya pasó la espera pedida, y además: es urgente, o nunca se intentó, o pasaron `ESPERA_ENTRE_LOTES_MS` desde el último intento.
   - `long faltaParaEnviarMs()`: -1 si no hay nada que enviar; si no, lo que falta (ventana o espera pedida, lo mayor), nunca negativo.
   - `void enviar(boolean urgente)`: síncrono; si no toca, vuelve. Envía hasta `LOTES_POR_PASADA` lotes: `cola.tomarLote()` → `transporte.enviar(lote.cuerpo())` → según `veredicto`: `ENTREGADO` confirma y suma `entregados()` y `rechazados()`; `DESCARTAR` confirma y suma `descartados()`; `SESION_VENCIDA` cambia el estado y deja el lote en la cola; `SIN_TURNO` cambia el estado y `cola.borrarTodo()`; `REINTENTAR` o `IOException` suman un fallo y fijan la espera. La espera se respeta SIEMPRE, también con `urgente`.
   - `void volvioLaRed()`: olvida la espera sólo si venía de un fallo de red, no de una respuesta del servidor.
   - `estado()`, `pendientes()`, `recibidos()`, `entregados()`, `rechazados()`, `descartados()` (propios más los de la cola), `ultimoEnvioEn()`.
   - El transporte se llama SIN sostener el candado del objeto.
3. `final class TransporteHttpDelRastro implements SubidaDeRastro.Transporte`:
   - `interface Credencial { String token(); }`, `RUTA = "/api/patrullero/ubicacion/lote"`, `ESPERA_MS = 15_000`.
   - `TransporteHttpDelRastro(String base, String version, Credencial credencial)`.
   - `enviar`: toma la cabecera con `ReglasDeDescarga.autorizacion(credencial.token())`; si es `null` o lanza `IllegalArgumentException`, NO llama al servidor y devuelve `new Respuesta(401, null, null)`. Si no, `ReglasDeDescarga.abrir(url, autorizacion)` (sin redirecciones, sin caché, `Accept: application/json`), `POST`, tiempos de conexión y lectura `ESPERA_MS`, `Content-Type: application/json`, `X-Terreno-Version` sólo si la versión es válida. Devuelve estado, `Retry-After` y, sólo en 2xx, los primeros 4.096 bytes del cuerpo.
   - Ninguna clase del rastro configura la validación TLS: vale la del sistema y `network_security_config.xml`.

Tests de aceptación.

`android/app/src/test/java/cl/graneros/seguridad/terreno/ReglasDeSubidaTest.java` (archivo completo; 12 tests):

```java
package cl.graneros.seguridad.terreno;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertNull;
import static org.junit.Assert.assertTrue;

import cl.graneros.seguridad.terreno.ReglasDeSubida.Veredicto;

import org.junit.Test;

/** Qué se reintenta, qué se descarta, cuánto se espera y a qué servidor se le habla. */
public class ReglasDeSubidaTest {

    private static final String HOST = "https://seguridad.municipalidadgraneros.cl";

    @Test
    public void unDosCientosEsEntregado() {
        assertEquals(Veredicto.ENTREGADO, ReglasDeSubida.veredicto(200));
        assertEquals(Veredicto.ENTREGADO, ReglasDeSubida.veredicto(204));
    }

    @Test
    public void elTokenRevocadoYElTurnoCerradoDetienenElEnvio() {
        assertEquals(Veredicto.SESION_VENCIDA, ReglasDeSubida.veredicto(401));
        assertEquals(Veredicto.SIN_TURNO, ReglasDeSubida.veredicto(403));
    }

    @Test
    public void ahoraNoSeReintenta() {
        for (int estado : new int[] { 408, 425, 426, 429, 500, 502, 503, 504, 302 }) {
            assertEquals("estado " + estado, Veredicto.REINTENTAR, ReglasDeSubida.veredicto(estado));
        }
    }

    @Test
    public void estoEstaMalSeDescarta() {
        for (int estado : new int[] { 400, 404, 405, 409, 413, 422 }) {
            assertEquals("estado " + estado, Veredicto.DESCARTAR, ReglasDeSubida.veredicto(estado));
        }
    }

    @Test
    public void laEsperaTrasUnFalloCreceHastaUnMinuto() {
        assertEquals(5_000L, ReglasDeSubida.esperaTrasFalloMs(1));
        assertEquals(10_000L, ReglasDeSubida.esperaTrasFalloMs(2));
        assertEquals(20_000L, ReglasDeSubida.esperaTrasFalloMs(3));
        assertEquals(40_000L, ReglasDeSubida.esperaTrasFalloMs(4));
        assertEquals(60_000L, ReglasDeSubida.esperaTrasFalloMs(5));
        assertEquals(60_000L, ReglasDeSubida.esperaTrasFalloMs(500));
    }

    @Test
    public void elRetryAfterSeRespetaEntreUnSegundoYCincoMinutos() {
        assertEquals(7_000L, ReglasDeSubida.esperaPedidaMs("7"));
        assertEquals(7_000L, ReglasDeSubida.esperaPedidaMs(" 7 "));
        assertEquals(300_000L, ReglasDeSubida.esperaPedidaMs("86400"));
        assertEquals(60_000L, ReglasDeSubida.esperaPedidaMs(null));
        assertEquals(60_000L, ReglasDeSubida.esperaPedidaMs("0"));
        assertEquals(60_000L, ReglasDeSubida.esperaPedidaMs("Wed, 21 Oct 2026 07:28:00 GMT"));
        assertEquals(60_000L, ReglasDeSubida.esperaPedidaMs("-5"));
    }

    @Test
    public void laEsperaTrasUnaRespuestaDependeDeLoQueDijoElServidor() {
        assertEquals(7_000L, ReglasDeSubida.esperaTrasRespuestaMs(429, "7", 3));
        assertEquals(300_000L, ReglasDeSubida.esperaTrasRespuestaMs(426, null, 1));
        assertEquals(20_000L, ReglasDeSubida.esperaTrasRespuestaMs(503, null, 3));
    }

    @Test
    public void enUnApkQueNoEsDepurableSoloElServidorDeLaMunicipalidad() {
        assertTrue(ReglasDeSubida.servidorPermitido(HOST, false));
        assertFalse(ReglasDeSubida.servidorPermitido("https://evil.cl", false));
        assertFalse(ReglasDeSubida.servidorPermitido(HOST + ".evil.cl", false));
        assertFalse(ReglasDeSubida.servidorPermitido("https://evilmunicipalidadgraneros.cl", false));
        assertFalse(ReglasDeSubida.servidorPermitido("http://seguridad.municipalidadgraneros.cl", false));
        assertFalse(ReglasDeSubida.servidorPermitido("http://localhost:8071", false));
        assertFalse(ReglasDeSubida.servidorPermitido(null, false));
        assertFalse(ReglasDeSubida.servidorPermitido("", false));
    }

    @Test
    public void niRutaNiCredencialesNiParametrosEnLaDireccion() {
        assertFalse(ReglasDeSubida.servidorPermitido(HOST + "/", true));
        assertFalse(ReglasDeSubida.servidorPermitido(HOST + "/api", true));
        assertFalse(ReglasDeSubida.servidorPermitido("https://usuario:clave@seguridad.municipalidadgraneros.cl", true));
        assertFalse(ReglasDeSubida.servidorPermitido(HOST + "?x=1", true));
        assertFalse(ReglasDeSubida.servidorPermitido(HOST + "#x", true));
        assertFalse(ReglasDeSubida.servidorPermitido("https://evil.cl\\@seguridad.municipalidadgraneros.cl", true));
    }

    @Test
    public void enUnApkDepurableTambienLocalhostYOtroHttps() {
        assertTrue(ReglasDeSubida.servidorPermitido("http://localhost:8071", true));
        assertTrue(ReglasDeSubida.servidorPermitido("http://127.0.0.1:8071", true));
        assertTrue(ReglasDeSubida.servidorPermitido("https://pruebas.ejemplo.cl", true));
        assertFalse(ReglasDeSubida.servidorPermitido("http://pruebas.ejemplo.cl", true));
    }

    @Test
    public void laVersionEsUnEnteroONoViaja() {
        assertEquals("10305", ReglasDeSubida.versionDeclarada("10305"));
        assertNull(ReglasDeSubida.versionDeclarada(""));
        assertNull(ReglasDeSubida.versionDeclarada(null));
        assertNull(ReglasDeSubida.versionDeclarada("1.3.6"));
        assertNull(ReglasDeSubida.versionDeclarada("10305\r\nX-Inyectada: 1"));
    }

    @Test
    public void cuentaLosPuntosQueElServidorRechazoDentroDelLote() {
        assertEquals(3, ReglasDeSubida.rechazados("{\"aceptados\":97,\"rechazados\":3}"));
        assertEquals(0, ReglasDeSubida.rechazados("{\"aceptados\":100,\"rechazados\":0}"));
        assertEquals(0, ReglasDeSubida.rechazados("{}"));
        assertEquals(0, ReglasDeSubida.rechazados(null));
    }
}
```

`android/app/src/test/java/cl/graneros/seguridad/terreno/SubidaDeRastroTest.java` (archivo completo; 12 tests):

```java
package cl.graneros.seguridad.terreno;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertTrue;

import java.io.File;
import java.io.IOException;
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.HashSet;
import java.util.List;
import java.util.Set;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

import org.junit.Before;
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.TemporaryFolder;

/**
 * La subida nativa del rastro: lotes cada 5 s movidos por el punto que llega,
 * reintentos con espera creciente y `Retry-After`, y las respuestas que la
 * detienen (401, 403). Sin emulador: transporte y reloj de mentira.
 */
public class SubidaDeRastroTest {

    private static final long INICIO = 1_795_000_000_000L;
    private static final Pattern CAPTURA = Pattern.compile("\"capturado_en\":\"([^\"]+)\"");

    @Rule
    public TemporaryFolder temporal = new TemporaryFolder();

    /** Contesta lo que se le encoló (y 200 cuando no hay nada encolado) y anota cada cuerpo. */
    private static final class TransporteDePrueba implements SubidaDeRastro.Transporte {
        final List<String> cuerpos = new ArrayList<>();
        final Deque<Object> respuestas = new ArrayDeque<>();

        void contestar(int estado) {
            respuestas.add(new SubidaDeRastro.Respuesta(estado, null, estado == 200 ? "{\"aceptados\":1,\"rechazados\":0}" : null));
        }

        void contestar(int estado, String retryAfter) {
            respuestas.add(new SubidaDeRastro.Respuesta(estado, retryAfter, null));
        }

        void sinRed() {
            respuestas.add(new IOException("sin red"));
        }

        @Override
        public SubidaDeRastro.Respuesta enviar(String cuerpo) throws IOException {
            cuerpos.add(cuerpo);
            Object siguiente = respuestas.poll();

            if (siguiente instanceof IOException) {
                throw (IOException) siguiente;
            }

            return siguiente == null ? new SubidaDeRastro.Respuesta(200, null, "{\"aceptados\":1,\"rechazados\":0}") : (SubidaDeRastro.Respuesta) siguiente;
        }

        /** Las horas de captura de todo lo que llegó al servidor con un 200, en orden. */
        List<String> capturas(List<Integer> estados) {
            List<String> capturas = new ArrayList<>();

            for (int i = 0; i < cuerpos.size(); i++) {
                if (estados.get(i) == 200) {
                    Matcher encontrado = CAPTURA.matcher(cuerpos.get(i));

                    while (encontrado.find()) {
                        capturas.add(encontrado.group(1));
                    }
                }
            }

            return capturas;
        }
    }

    private long ahora = INICIO;
    private File carpeta;
    private CifradoDePrueba cifrado;
    private ColaDeRastro cola;
    private TransporteDePrueba transporte;
    private SubidaDeRastro subida;

    @Before
    public void preparar() throws Exception {
        carpeta = temporal.newFolder("rastro");
        cifrado = new CifradoDePrueba();
        cola = new ColaDeRastro(carpeta, cifrado);
        transporte = new TransporteDePrueba();
        subida = new SubidaDeRastro(cola, transporte, () -> ahora);
        subida.activar();
    }

    private PuntoDeRastro punto(int n) {
        return new PuntoDeRastro(-34.06 - n / 100000.0, -70.72, INICIO + n * 1000L, 80);
    }

    /** Lo que hace el plugin con cada punto del GPS: guardarlo y, si toca, enviar. */
    private void llega(int n) {
        if (subida.recibir(punto(n))) {
            subida.enviar(false);
        }
    }

    private static int puntosEn(String cuerpo) {
        Matcher encontrado = CAPTURA.matcher(cuerpo);
        int total = 0;

        while (encontrado.find()) {
            total++;
        }

        return total;
    }

    @Test
    public void elPrimerPuntoSaleEnElActoYLosSiguientesEsperanSuLote() {
        llega(0);
        llega(1);
        llega(2);

        assertEquals(1, transporte.cuerpos.size());
        assertEquals(2, subida.pendientes());

        // Pasa la ventana SIN que corra ningún temporizador: el lote lo dispara el punto.
        ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
        llega(3);

        assertEquals(2, transporte.cuerpos.size());
        assertEquals(3, puntosEn(transporte.cuerpos.get(1)));
        assertEquals(0, subida.pendientes());
        assertEquals(4, subida.entregados());
        assertEquals(ahora, subida.ultimoEnvioEn());
    }

    @Test
    public void unMinutoConUnPuntoCadaTresSegundosSonALoMasTrecePeticionesYNoSePierdeNiRepiteNinguno() {
        List<Integer> estados = new ArrayList<>();

        for (int n = 0; n < 20; n++) {
            llega(n);
            ahora += 3_000;
        }

        ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
        subida.enviar(false);

        for (int i = 0; i < transporte.cuerpos.size(); i++) {
            estados.add(200);
        }

        List<String> capturas = transporte.capturas(estados);
        Set<String> distintas = new HashSet<>(capturas);

        assertTrue("peticiones: " + transporte.cuerpos.size(), transporte.cuerpos.size() <= 13);
        assertEquals(20, capturas.size());
        assertEquals(20, distintas.size());
        assertEquals(0, subida.pendientes());
    }

    @Test
    public void loUrgenteAdelantaElLotePeroRespetaLaEsperaQuePidioElServidor() {
        llega(0);
        llega(1);

        assertFalse(subida.tocaEnviar(false));
        assertTrue(subida.tocaEnviar(true));

        transporte.contestar(429, "30");
        subida.enviar(true);

        assertEquals(2, transporte.cuerpos.size());
        assertEquals(1, subida.pendientes());

        // El pánico vuelve a pedir el envío a los 5 s: el servidor pidió 30.
        ahora += 5_000;
        assertFalse(subida.tocaEnviar(true));
        subida.enviar(true);
        assertEquals(2, transporte.cuerpos.size());

        ahora += 25_000;
        subida.enviar(true);

        assertEquals(3, transporte.cuerpos.size());
        // El reintento manda EXACTAMENTE el mismo lote: el servidor lo absorbe si ya lo tenía.
        assertEquals(transporte.cuerpos.get(1), transporte.cuerpos.get(2));
        assertEquals(0, subida.pendientes());
    }

    @Test
    public void sinRedLaEsperaCreceYNoSePierdeNada() {
        transporte.sinRed();
        transporte.sinRed();
        transporte.sinRed();

        llega(0);
        assertEquals(1, transporte.cuerpos.size());

        // 5 s tras el primer fallo, 10 s tras el segundo, 20 s tras el tercero.
        long[] esperas = { 5_000, 10_000, 20_000 };

        for (int i = 0; i < esperas.length; i++) {
            ahora += esperas[i] - 1;
            llega(100 + i * 2);
            assertEquals("antes de la espera " + i, i + 1, transporte.cuerpos.size());

            ahora += 1;
            llega(101 + i * 2);

            // El cuarto intento ya tiene red: sale el primer lote y, en la misma pasada, el resto.
            assertEquals("al cumplirse la espera " + i, i < 2 ? i + 2 : 5, transporte.cuerpos.size());
        }

        assertEquals(transporte.cuerpos.get(0), transporte.cuerpos.get(3));
        assertEquals(0, subida.pendientes());
        assertEquals(7, subida.entregados());
        assertEquals(0, subida.descartados());
    }

    @Test
    public void alVolverLaRedNoSeEsperaElReintentoPeroSiLoQuePidioElServidor() {
        transporte.sinRed();
        llega(0);

        ahora += 1_000;
        assertFalse(subida.tocaEnviar(true));

        subida.volvioLaRed();
        assertTrue(subida.tocaEnviar(true));

        transporte.contestar(429, "30");
        subida.enviar(true);
        subida.volvioLaRed();

        assertFalse(subida.tocaEnviar(true));
    }

    @Test
    public void unLoteQueElServidorRechazaParaSiempreSeDescartaYLaColaSigue() {
        llega(0);
        llega(1);

        transporte.contestar(422);
        ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
        llega(2);

        assertEquals(0, subida.pendientes());
        assertEquals(2, subida.descartados());
        assertEquals(1, subida.entregados());
        assertEquals(SubidaDeRastro.ACTIVO, subida.estado());

        ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
        llega(3);

        assertEquals(2, subida.entregados());
    }

    @Test
    public void conElTokenRevocadoDejaDeEnviarYDeGuardarPeroConservaLoQueTenia() {
        llega(0);
        llega(1);

        transporte.contestar(401);
        ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
        llega(2);

        assertEquals(SubidaDeRastro.SESION_VENCIDA, subida.estado());
        assertEquals(2, subida.pendientes());

        // Sin sesión no se guarda ni se manda nada más.
        ahora += 60_000;
        llega(3);
        subida.enviar(true);

        assertEquals(2, transporte.cuerpos.size());
        assertEquals(2, subida.pendientes());

        // La misma persona vuelve a ingresar en el mismo turno: lo guardado sale.
        subida.activar();
        subida.enviar(true);

        assertEquals(0, subida.pendientes());
        assertEquals(3, subida.entregados());
    }

    @Test
    public void sinTurnoAbiertoBorraLaColaYDejaDeGuardar() {
        llega(0);
        llega(1);

        transporte.contestar(403);
        ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
        llega(2);

        assertEquals(SubidaDeRastro.SIN_TURNO, subida.estado());
        assertEquals(0, subida.pendientes());
        assertEquals(1, cifrado.destrucciones);
        assertEquals(0, carpeta.listFiles().length);

        llega(3);
        assertEquals(0, subida.pendientes());
    }

    @Test
    public void unAtrasoGrandeSaleDeADosLotesPorPasada() {
        transporte.sinRed();
        llega(0);

        for (int n = 1; n < 450; n++) {
            subida.recibir(punto(n));
        }

        assertEquals(450, subida.pendientes());

        ahora += 5_000;
        subida.enviar(false);

        // Seis lotes (el del primer punto, cuatro de 100 y el resto): dos por pasada.
        assertEquals(3, transporte.cuerpos.size());

        ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
        subida.enviar(false);
        assertEquals(5, transporte.cuerpos.size());

        ahora += ReglasDeSubida.ESPERA_ENTRE_LOTES_MS;
        subida.enviar(false);

        assertEquals(7, transporte.cuerpos.size());
        assertEquals(0, subida.pendientes());
        assertEquals(450, subida.entregados());

        for (String cuerpo : transporte.cuerpos) {
            assertTrue(puntosEn(cuerpo) <= ColaDeRastro.PUNTOS_POR_LOTE);
        }
    }

    @Test
    public void detenerConBorradoDestruyeLaColaYDetenidoNoGuardaNada() {
        llega(0);
        llega(1);

        subida.detener(true);

        assertEquals(SubidaDeRastro.DETENIDO, subida.estado());
        assertEquals(0, subida.pendientes());
        assertEquals(0, carpeta.listFiles().length);

        llega(2);
        assertEquals(0, subida.pendientes());
        assertEquals(1, transporte.cuerpos.size());
    }

    @Test
    public void siElProcesoMuereConUnLoteEnViajeElSiguienteLoReenviaIdentico() throws Exception {
        llega(0);
        llega(1);
        llega(2);

        // El lote viaja y el proceso muere antes de saber la respuesta.
        String enViaje = cola.tomarLote().cuerpo();

        TransporteDePrueba otroTransporte = new TransporteDePrueba();
        SubidaDeRastro otra = new SubidaDeRastro(new ColaDeRastro(carpeta, cifrado), otroTransporte, () -> ahora);
        otra.activar();
        otra.enviar(false);

        assertEquals(enViaje, otroTransporte.cuerpos.get(0));
        assertEquals(0, otra.pendientes());
    }

    @Test
    public void diceCuantoFaltaParaElEnvioDelTramoFinal() {
        assertEquals(-1, subida.faltaParaEnviarMs());

        llega(0);
        llega(1);

        assertEquals(ReglasDeSubida.ESPERA_ENTRE_LOTES_MS, subida.faltaParaEnviarMs());

        ahora += 2_000;
        assertEquals(ReglasDeSubida.ESPERA_ENTRE_LOTES_MS - 2_000, subida.faltaParaEnviarMs());

        ahora += 10_000;
        assertEquals(0, subida.faltaParaEnviarMs());
    }
}
```

`android/app/src/test/java/cl/graneros/seguridad/terreno/TransporteHttpDelRastroTest.java` (archivo completo; 6 tests):

```java
package cl.graneros.seguridad.terreno;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertNull;
import static org.junit.Assert.assertTrue;

import java.io.IOException;
import java.io.InputStream;
import java.net.InetAddress;
import java.net.ServerSocket;
import java.net.Socket;
import java.nio.charset.StandardCharsets;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

import org.junit.Test;

/** El `POST ubicacion/lote` nativo: cabeceras, cuerpo, sin redirecciones y sin token no se llama. */
public class TransporteHttpDelRastroTest {

    private static final String CUERPO = "{\"puntos\":[{\"latitud\":-34.06,\"longitud\":-70.72,\"capturado_en\":\"2026-11-18T12:00:00.000Z\"}]}";

    /** Servidor HTTP mínimo en 127.0.0.1 que guarda cada petición entera (JDK puro, como ReglasDeDescargaTest). */
    private static final class Servidor implements AutoCloseable {
        final ServerSocket socket;
        final List<String> peticiones = Collections.synchronizedList(new ArrayList<>());
        private final String respuesta;

        Servidor(String respuesta) throws IOException {
            this.respuesta = respuesta;
            this.socket = new ServerSocket(0, 5, InetAddress.getByName("127.0.0.1"));
            Thread hilo = new Thread(this::atender);
            hilo.setDaemon(true);
            hilo.start();
        }

        String base() {
            return "http://127.0.0.1:" + socket.getLocalPort();
        }

        private void atender() {
            while (! socket.isClosed()) {
                try (Socket cliente = socket.accept()) {
                    InputStream entrada = cliente.getInputStream();
                    StringBuilder texto = new StringBuilder();
                    int largo = -1;
                    int finDeCabeceras = -1;

                    while (finDeCabeceras < 0 || texto.length() < finDeCabeceras + 4 + largo) {
                        int b = entrada.read();

                        if (b < 0) {
                            break;
                        }

                        texto.append((char) b);

                        if (finDeCabeceras < 0 && texto.length() >= 4 && texto.substring(texto.length() - 4).equals("\r\n\r\n")) {
                            finDeCabeceras = texto.length() - 4;
                            largo = 0;

                            for (String linea : texto.toString().split("\r\n")) {
                                if (linea.toLowerCase().startsWith("content-length:")) {
                                    largo = Integer.parseInt(linea.substring(15).trim());
                                }
                            }
                        }
                    }

                    peticiones.add(texto.toString());
                    cliente.getOutputStream().write(respuesta.getBytes(StandardCharsets.ISO_8859_1));
                    cliente.getOutputStream().flush();
                } catch (IOException cerrado) {
                    return;
                }
            }
        }

        /** El valor de una cabecera de la última petición, o null si no llegó. */
        String cabecera(String nombre) {
            String ultima = peticiones.get(peticiones.size() - 1);

            for (String linea : ultima.substring(0, ultima.indexOf("\r\n\r\n")).split("\r\n")) {
                if (linea.toLowerCase().startsWith(nombre.toLowerCase() + ":")) {
                    return linea.substring(nombre.length() + 1).trim();
                }
            }

            return null;
        }

        String cuerpo() {
            String ultima = peticiones.get(peticiones.size() - 1);

            return ultima.substring(ultima.indexOf("\r\n\r\n") + 4);
        }

        @Override
        public void close() throws IOException {
            socket.close();
        }
    }

    private static String http(String linea, String cabeceras, String cuerpo) {
        return "HTTP/1.1 " + linea + "\r\n" + cabeceras + "Content-Length: " + cuerpo.length() + "\r\nConnection: close\r\n\r\n" + cuerpo;
    }

    @Test
    public void mandaElLoteConElTokenLaVersionYElCuerpo() throws Exception {
        try (Servidor servidor = new Servidor(http("200 OK", "Content-Type: application/json\r\n", "{\"aceptados\":1,\"rechazados\":0}"))) {
            TransporteHttpDelRastro transporte = new TransporteHttpDelRastro(servidor.base(), "10305", () -> "12|abcDEF123xyz");

            SubidaDeRastro.Respuesta respuesta = transporte.enviar(CUERPO);

            assertEquals(200, respuesta.estado);
            assertEquals("{\"aceptados\":1,\"rechazados\":0}", respuesta.cuerpo);
            assertTrue(servidor.peticiones.get(0).startsWith("POST /api/patrullero/ubicacion/lote HTTP/1.1\r\n"));
            assertEquals("Bearer 12|abcDEF123xyz", servidor.cabecera("Authorization"));
            assertEquals("application/json", servidor.cabecera("Accept"));
            assertEquals("application/json", servidor.cabecera("Content-Type"));
            assertEquals("10305", servidor.cabecera("X-Terreno-Version"));
            assertEquals(CUERPO, servidor.cuerpo());
        }
    }

    @Test
    public void sinVersionValidaLaCabeceraNoViaja() throws Exception {
        try (Servidor servidor = new Servidor(http("200 OK", "", "{}"))) {
            new TransporteHttpDelRastro(servidor.base(), "", () -> "12|abc").enviar(CUERPO);

            assertNull(servidor.cabecera("X-Terreno-Version"));
        }
    }

    @Test
    public void sinTokenNoLlamaAlServidorYEsUnCuatrocientosUno() throws Exception {
        try (Servidor servidor = new Servidor(http("200 OK", "", "{}"))) {
            assertEquals(401, new TransporteHttpDelRastro(servidor.base(), "10305", () -> null).enviar(CUERPO).estado);
            assertEquals(401, new TransporteHttpDelRastro(servidor.base(), "10305", () -> "").enviar(CUERPO).estado);
            // Un token con salto de línea inyectaría otra cabecera: nunca se manda.
            assertEquals(401, new TransporteHttpDelRastro(servidor.base(), "10305", () -> "12|abc\r\nX-Inyectada: 1").enviar(CUERPO).estado);

            Thread.sleep(200);
            assertEquals(0, servidor.peticiones.size());
        }
    }

    @Test
    public void devuelveElEstadoYElRetryAfterDeUnCuatrocientosVeintinueve() throws Exception {
        try (Servidor servidor = new Servidor(http("429 Too Many Requests", "Retry-After: 7\r\n", "{\"message\":\"Espera.\"}"))) {
            SubidaDeRastro.Respuesta respuesta = new TransporteHttpDelRastro(servidor.base(), "10305", () -> "12|abc").enviar(CUERPO);

            assertEquals(429, respuesta.estado);
            assertEquals("7", respuesta.retryAfter);
            assertNull(respuesta.cuerpo);
        }
    }

    @Test
    public void noSigueRedirecciones() throws Exception {
        try (Servidor servidor = new Servidor(http("302 Found", "Location: /otra\r\n", ""))) {
            SubidaDeRastro.Respuesta respuesta = new TransporteHttpDelRastro(servidor.base(), "10305", () -> "12|abc").enviar(CUERPO);

            Thread.sleep(200);

            assertEquals(302, respuesta.estado);
            assertEquals(1, servidor.peticiones.size());
        }
    }

    @Test(expected = IOException.class)
    public void siNadieContestaEsUnFalloDeRed() throws Exception {
        int puertoLibre;

        try (ServerSocket socket = new ServerSocket(0, 1, InetAddress.getByName("127.0.0.1"))) {
            puertoLibre = socket.getLocalPort();
        }

        new TransporteHttpDelRastro("http://127.0.0.1:" + puertoLibre, "10305", () -> "12|abc").enviar(CUERPO);
    }
}
```

Verificación:
```
bash "$S/verificar.sh" rastro-nativo-subida 2 --rojo 'npm run app:build && npx cap sync android && ANDROID_HOME="$HOME/Android/Sdk" android/gradlew -p android --offline --no-daemon :app:testDebugUnitTest --tests "cl.graneros.seguridad.terreno.SubidaDeRastroTest"'
bash "$S/verificar.sh" rastro-nativo-subida 2 'npm run app:build && npx cap sync android && ANDROID_HOME="$HOME/Android/Sdk" android/gradlew -p android --offline --no-daemon :app:testDebugUnitTest --tests "cl.graneros.seguridad.terreno.*"'
```

Commit: `feat(terreno): subida nativa del rastro por lotes, con reintentos y Retry-After`

## Tarea 3

**El plugin `RastroNativo`: une la emisión del GPS, la cola y la subida. Y el CI corre los tests JVM.**

Archivos: nuevos `android/app/src/main/java/cl/graneros/seguridad/terreno/CifradoConKeystore.java`, `…/RastroNativoPlugin.java`, `android/app/src/androidTest/java/cl/graneros/seguridad/terreno/CifradoConKeystoreTest.java`, `resources/app-terreno/rastro-nativo-candado.test.ts`; modificados `android/app/src/main/java/cl/graneros/seguridad/terreno/MainActivity.java`, `android/app/src/main/AndroidManifest.xml`, `android/app/build.gradle`, `.github/workflows/ci.yml`.

Implementación de referencia: esas rutas de `android/` en `REF/android.patch`; `REF/ci.patch`; `REF/rastro-nativo-candado.test.ts`.

Reglas:
1. `CifradoConKeystore implements CifradoDeRastro`: AES-256-GCM, clave del Android Keystore con alias `rastro.cola` (`static final String ALIAS`), salida `iv(12) || cifrado`, igual que `TokenDelCatalogo.java:54-68,123-151`. `setUserAuthenticationRequired(false)` (cifra con la pantalla apagada), `setRandomizedEncryptionRequired(true)`. **Sin StrongBox** (se cifra en cada punto y el StrongBox tarda décimas de segundo). `cifrar` crea la clave si falta; `descifrar` sin clave lanza `GeneralSecurityException`; `destruirClave()` borra el alias y nunca lanza.
2. `@CapacitorPlugin(name = "RastroNativo") public class RastroNativoPlugin extends Plugin`:
   - Constantes exactas (las fija el candado): `static final String ACCION_DEL_GPS = "com.equimaps.capacitor_background_geolocation.broadcast";`, `static final String ALMACEN_DE_LA_APP = "CapacitorStorage";`, `static final String CLAVE_DEL_TOKEN = "terreno.token";`, `static final String PREFERENCIAS = "rastro";`.
   - Estado del PROCESO (campos `static`: sobrevive a que Android recree la actividad): la `SubidaDeRastro` y la `ColaDeRastro` (carpeta `new File(getContext().getFilesDir(), "rastro")`, cifrado `new CifradoConKeystore()`); dos ejecutores de un hilo, uno para escribir en la cola y otro para la red.
   - `load()`: registra en `LocalBroadcastManager.getInstance(contextoDeAplicacion)` un `BroadcastReceiver` para `ACCION_DEL_GPS`; de cada emisión toma `intento.getParcelableExtra("location")` y, en el ejecutor de escritura, arma el `PuntoDeRastro` (latitud, longitud, `getTime()`, batería de `BatteryManager.BATTERY_PROPERTY_CAPACITY`) y llama a `subida.recibir(punto)`. Si devuelve verdadero, encola una pasada `subida.enviar(false)` en el ejecutor de red. Si no, y `faltaParaEnviarMs()` está entre 0 y `ESPERA_ENTRE_LOTES_MS`, programa esa pasada con `Handler.postDelayed` (el tramo final cuando el móvil se detiene) y toma un `PowerManager.PARTIAL_WAKE_LOCK` (`"terreno:rastro"`, sin conteo de referencias) con tope `falta + 30_000` ms, que se suelta al terminar la pasada si ya no queda nada o si lo que falta es una espera larga. El `WakeLock` nunca se sostiene durante una espera por falta de red.
   - `load()` registra además un `ConnectivityManager.NetworkCallback` (`registerDefaultNetworkCallback`): en `onAvailable`, `subida.volvioLaRed()` y una pasada. Y si las preferencias dicen que había una sesión activa (el proceso murió y volvió), arma la subida con lo guardado, la activa y lanza una pasada.
   - `handleOnDestroy()`: quita el receptor y el vigilante de red, cancela el reloj y suelta el `WakeLock`.
   - `@PluginMethod iniciar({ servidor, version, ambito })`: rechaza con código `servidor_no_permitido` si `ReglasDeSubida.servidorPermitido(servidor, esDepurable())` es falso (`esDepurable` = `ApplicationInfo.FLAG_DEBUGGABLE`); con `sin_ambito` si `ambito` no cumple `[0-9]{1,18}`; con `sin_token` si el almacén de la app no tiene token. Si el `ambito` guardado es distinto del nuevo, destruye la cola anterior (`detener(true)`) antes de activar. Guarda en `PREFERENCIAS`: `activo`, `servidor`, `version`, `ambito` y `huella` (SHA-256 del token, en hexadecimal). Activa, resuelve con el informe y lanza una pasada.
   - El token se lee del almacén en CADA envío (`Credencial`), y sólo se entrega si su SHA-256 es la `huella` guardada; si no, `null` (el transporte lo trata como 401). El plugin nunca recibe el token por un método ni lo escribe en ninguna parte.
   - `@PluginMethod detener({ borrar })`: marca `activo=false`; con `borrar` quita `ambito` y `huella` y destruye la cola (también si no había subida armada). Resuelve con el informe.
   - `@PluginMethod estado()` y `@PluginMethod enviarYa()` (una pasada urgente en el ejecutor de red). Resuelven con el informe.
   - Informe (`JSObject`): `estado`, `pendientes`, `recibidos`, `entregados`, `rechazados`, `descartados`, `ultimoEnvioEn`. Sólo eso: ninguna coordenada cruza al JavaScript.
   - Tras cada pasada, si el estado cambió respecto del último avisado: `notifyListeners("cambio", informe)`.
   - Sin `android.util.Log`, `printStackTrace` ni `System.out`.
3. `MainActivity.java`: `registerPlugin(RastroNativoPlugin.class);` antes de `super.onCreate(...)`, con su comentario, como los otros cuatro.
4. `AndroidManifest.xml`: `<uses-permission android:name="android.permission.WAKE_LOCK" />` con un comentario que diga para qué (segundos, sólo el último lote; permiso normal).
5. `android/app/build.gradle`, en `dependencies`: `implementation "androidx.localbroadcastmanager:localbroadcastmanager:1.0.0"` (la misma versión que usa el plugin del GPS; ya está en la caché de Gradle).
6. `.github/workflows/ci.yml`, job `e2e-android`, justo después del paso «Compilar el bundle y el APK de depuración»:
   ```yaml
         # Las reglas del lado nativo que no necesitan teléfono (la cola cifrada del
         # rastro y su subida, la descarga del APK, «Preparar este teléfono»): JUnit
         # en la JVM del runner, sin emulador. Hasta acá no las corría nadie.
         - name: Tests JVM del lado nativo
           working-directory: android
           run: ./gradlew testDebugUnitTest --no-daemon -PterrenoTlsCi="$RUNNER_TEMP/pki/android"
   ```
   (con la sangría del archivo: los pasos van a seis espacios). No se toca nada más del workflow.

Tests de aceptación.

`resources/app-terreno/rastro-nativo-candado.test.ts` (archivo completo; 7 tests, comprobados contra la referencia y contra el fuente real del plugin del GPS):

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
const DEL_RASTRO = ['RastroNativoPlugin', 'SubidaDeRastro', 'ColaDeRastro', 'TransporteHttpDelRastro', 'CifradoConKeystore', 'PuntoDeRastro', 'ReglasDeSubida'];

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
        const plugin = leer(`${NATIVO}/RastroNativoPlugin.java`);

        expect(plugin).toContain('ALMACEN_DE_LA_APP = "CapacitorStorage"');
        expect(plugin).toContain('CLAVE_DEL_TOKEN = "terreno.token"');
        expect(plugin).not.toMatch(/getString\("token"/);
        expect(plugin).not.toMatch(/putString\("token"/);
        // La misma clave con que `api.js` guarda el token.
        expect(leer('resources/app-terreno/api.js')).toContain("const CLAVE_TOKEN = 'terreno.token';");
    });

    it('sus tests JVM corren en el CI', () => {
        expect(leer('.github/workflows/ci.yml')).toContain('./gradlew testDebugUnitTest --no-daemon');
    });
});
```

`android/app/src/androidTest/java/cl/graneros/seguridad/terreno/CifradoConKeystoreTest.java` (archivo completo; es instrumentado: acá sólo se exige que COMPILE; se ejecuta a mano en emulador o teléfono, ver «Fuera de alcance»):

```java
package cl.graneros.seguridad.terreno;

import static org.junit.Assert.assertArrayEquals;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertFalse;

import androidx.test.ext.junit.runners.AndroidJUnit4;
import androidx.test.platform.app.InstrumentationRegistry;

import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;

import java.io.File;
import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.security.GeneralSecurityException;
import java.security.KeyStore;

/**
 * La cola del rastro queda cifrada con una clave del Android Keystore: en el
 * disco del teléfono no hay coordenadas en claro, y destruida la clave lo que
 * quede es ruido. Corre en el emulador.
 */
@RunWith(AndroidJUnit4.class)
public class CifradoConKeystoreTest {

    private CifradoConKeystore cifrado;
    private File carpeta;

    @Before
    public void preparar() {
        cifrado = new CifradoConKeystore();
        cifrado.destruirClave();

        carpeta = new File(InstrumentationRegistry.getInstrumentation().getTargetContext().getFilesDir(), "rastro-de-prueba");
        File[] viejos = carpeta.listFiles();

        if (viejos != null) {
            for (File viejo : viejos) {
                //noinspection ResultOfMethodCallIgnored
                viejo.delete();
            }
        }
    }

    @Test
    public void cifraYDescifra() throws Exception {
        byte[] claro = "-34.0612345;-70.7254321;1795000000000;80\n".getBytes(StandardCharsets.US_ASCII);

        assertArrayEquals(claro, cifrado.descifrar(cifrado.cifrar(claro)));
    }

    @Test
    public void laColaDelTelefonoNoDejaCoordenadasEnClaro() throws Exception {
        ColaDeRastro cola = new ColaDeRastro(carpeta, cifrado);
        cola.agregar(new PuntoDeRastro(-34.0612345, -70.7254321, 1_795_000_000_000L, 80));

        File[] archivos = carpeta.listFiles();
        assertEquals(1, archivos.length);

        String crudo = new String(Files.readAllBytes(archivos[0].toPath()), StandardCharsets.ISO_8859_1);

        assertFalse(crudo.contains("34.06"));
        assertFalse(crudo.contains("70.72"));
        assertEquals(1, new ColaDeRastro(carpeta, cifrado).pendientes());
    }

    @Test
    public void destruidaLaClaveLoGuardadoYaNoSeLee() throws Exception {
        ColaDeRastro cola = new ColaDeRastro(carpeta, cifrado);
        cola.agregar(new PuntoDeRastro(-34.06, -70.72, 1_795_000_000_000L, 80));
        byte[] guardado = Files.readAllBytes(carpeta.listFiles()[0].toPath());

        cola.borrarTodo();

        KeyStore keystore = KeyStore.getInstance("AndroidKeyStore");
        keystore.load(null);
        assertFalse(keystore.containsAlias(CifradoConKeystore.ALIAS));

        try {
            cifrado.descifrar(guardado);
            throw new AssertionError("Se leyó un lote cuya clave ya no existe.");
        } catch (GeneralSecurityException esperado) {
            // Sin clave no hay lectura.
        }
    }
}
```

Verificación:
```
bash "$S/verificar.sh" rastro-nativo-subida 3 --rojo 'npx vitest run resources/app-terreno/rastro-nativo-candado.test.ts'
bash "$S/verificar.sh" rastro-nativo-subida 3 'npx vitest run resources/app-terreno/rastro-nativo-candado.test.ts'
bash "$S/verificar.sh" rastro-nativo-subida 3 'npm run app:build && npx cap sync android && ANDROID_HOME="$HOME/Android/Sdk" android/gradlew -p android --offline --no-daemon :app:testDebugUnitTest :app:assembleDebug :app:compileDebugAndroidTestJavaWithJavac'
bash "$S/verificar.sh" rastro-nativo-subida 3 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rastro-nativo-subida 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/NetworkSecurityConfigTest.php'
```

Commit: `feat(terreno): plugin RastroNativo, que sube el rastro sin pasar por el WebView, y tests JVM en el CI`

## Tarea final

```
bash "$S/verificar.sh" rastro-nativo-subida final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" rastro-nativo-subida final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" rastro-nativo-subida final 'npm run test:js'
bash "$S/verificar.sh" rastro-nativo-subida final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rastro-nativo-subida final 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-nativo-subida final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" rastro-nativo-subida final './vendor/bin/pint --test'
bash "$S/verificar.sh" rastro-nativo-subida final 'red-team-fuzzer .'
bash "$S/verificar.sh" rastro-nativo-subida final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" rastro-nativo-subida final 'npm run app:build && npx cap sync android && ANDROID_HOME="$HOME/Android/Sdk" android/gradlew -p android --offline --no-daemon :app:testDebugUnitTest :app:assembleDebug :app:compileDebugAndroidTestJavaWithJavac'
```

Este plan no toca UI ni el servidor. Después de construir, comprobar que no quedaron archivos generados en el commit: `git status --short` no debe listar `capacitor-www/`, `android/capacitor-cordova-android-plugins/`, `android/app/build/` ni `android/.kotlin/`.

## Fuera de alcance

- **Que algo inicie el plugin.** Ni `resources/app-terreno/` (salvo el test candado) ni el servidor cambian acá: el interruptor `rastro-nativo-de-terreno`, `patrulla.rastro_nativo`, el envoltorio `rastro-nativo.js`, el traspaso del envío y el contador en pantalla son el plan `rastro-nativo-traspaso`.
- **Capturar el GPS con un servicio propio** (FusedLocationProvider, sin depender de la actividad ni del plugin de terceros): plan `rastro-nativo-captura`.
- **Ejecutar en un dispositivo.** Ni el emulador ni un teléfono corren en este plan: `CifradoConKeystoreTest` sólo se compila. Se ejecuta a mano (`./gradlew :app:connectedDebugAndroidTest`) antes de repartir el APK.
- **WorkManager**, **telemetría hacia el servidor** y **un spec del camino nativo en el E2E del emulador**.
- **Mover el token de Sanctum a Keystore.** Hoy vive en claro en el almacén de la app (preexistente); este plan no agrega ninguna copia. Decisión de César; plan aparte.
- **`android:exported="true"` del servicio del plugin de terceros** (preexistente). Decisión de César.
- **Cambiar los 25 m, el intervalo de captura o la precisión del GPS.**
- **Subir la versión del APK, compilarlo firmado y publicarlo.**
- **iOS.**

PLAN_LISTO
