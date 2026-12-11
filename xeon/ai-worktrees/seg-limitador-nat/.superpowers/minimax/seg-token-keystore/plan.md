# Plan: el token de sesión de terreno, cifrado con una clave del Android Keystore (APK 1.3.11)

Rama `feature/claude-seg-token-keystore-20261128`, creada desde `develop` (`960f1b52`). Worktree
`/home/cesar/ai-worktrees/seg-token-keystore`. Zona sensible (credencial de sesión) y código nativo.

## Reglas para el constructor (obligatorias)

- TDD por tarea: primero el test (rojo, registrado con `--rojo`), luego lo mínimo para verde. Leer el código real citado
  antes de escribir; no inventar APIs de Capacitor ni de Android.
- Commit por tarea con `git commit --only -- <rutas>`; mensaje en español, conciso, con el porqué. **Sin**
  `Co-Authored-By`, sin `Claude-Session`, sin ninguna atribución a IA. Sin push, sin PR, sin `gh`.
- No leer `.env` ni ningún archivo de secretos. No tocar `.github/`, `capacitor.config.json`, `package.json`,
  `package-lock.json`, `android/variables.gradle`, `android/app/build.gradle`. No subir versión del APK.
- **Nunca** escribir el token (ni un fragmento, ni su longitud) en logs (`Log.*`, `printStackTrace`, `System.out/err`,
  `console.*`), en mensajes de excepción, en `reject(...)` ni en nombres de archivo. Los mensajes de error son fijos.
- Todo lo pesado por `~/bin/carga-segura seg-<nombre> -- ...`. Sin `pkill`/`killall` por patrón.
- Cada verificación se registra SOLO con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-token-keystore <N|final> [--rojo] '<comando>'`
  (nunca con `tee`). Los comandos exactos van en cada tarea.
- Requisitos del entorno, ya preparados por el arquitecto (no repetir salvo que falten): `node_modules` instalado
  (`npm ci`) y `npx cap sync android` hecho (genera `android/capacitor-cordova-android-plugins`, sin seguimiento). Si
  faltara: `~/bin/carga-segura seg-token-npm -- npm ci --prefix /home/cesar/ai-worktrees/seg-token-keystore` y luego
  `~/bin/carga-segura seg-token-sync -- bash -c 'cd /home/cesar/ai-worktrees/seg-token-keystore && npm run app:build && npx cap sync android'`.
- Gradle exige JDK 21 (el del CI) y el SDK en `~/Android/Sdk`. Comando JVM (en adelante `GRADLE_JVM`):
  `~/bin/carga-segura seg-token-jvm -- bash -c 'cd /home/cesar/ai-worktrees/seg-token-keystore/android && JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ANDROID_HOME=$HOME/Android/Sdk ./gradlew testDebugUnitTest compileDebugAndroidTestJavaWithJavac --no-daemon -q'`
  (`compileDebugAndroidTestJavaWithJavac` asegura que los tests instrumentados al menos compilan; correrlos exige
  teléfono o emulador: **manual: `./gradlew :app:connectedDebugAndroidTest`**, no lo corre el constructor).
  Línea base verificada por el arquitecto: sale 0 en `960f1b52`.

## Diagnóstico

1. `resources/app-terreno/api.js:18` — `const CLAVE_TOKEN = 'terreno.token';` y `api.js:168-180` — `token()`,
   `guardarToken()` y `olvidarToken()` usan `Preferences.get/set/remove` de `@capacitor/preferences`. En Android ese
   plugin escribe en el SharedPreferences `CapacitorStorage` **en claro**: el token Sanctum, que da acceso completo a la
   API de patrullero, queda legible en `shared_prefs/CapacitorStorage.xml` (respaldo de un equipo rooteado, volcado
   forense). Quien guarda: `api.js:287` (`guardarSesion` tras `ingresar`, verificación del segundo factor y huella).
   Quien borra: `api.js:534`, `api.js:779` (401 en `pedir()`), `api.js:1981` (401 en la descarga autenticada) y
   `salir()` en `turno` (lo afirma `borrado-al-salir.test.ts:88-91`, que envuelve `olvidarToken`).
2. `android/app/src/main/java/cl/graneros/seguridad/terreno/CanalDelRastro.java:45-47` — `ALMACEN_DE_LA_APP =
   "CapacitorStorage"`, `CLAVE_DEL_TOKEN = "terreno.token"`; `CanalDelRastro.java:413-415` `tokenDeLaApp()` lo lee en
   claro de ese SharedPreferences en cada envío; lo usan `CanalDelRastro.java:378` (proveedor del transporte, vía
   `tokenVigente() ? tokenDeLaApp() : null`), `CanalDelRastro.java:418-423` (`tokenVigente()`, compara con la huella
   SHA-256 que guarda `SesionDelRastro`) y `RastroNativoPlugin.java:163` (al iniciar la sesión del rastro). El
   `ServicioDeRastro` (`ServicioDeRastro.java:157`) puede correr sin WebView: el almacén cifrado tiene que poder leerse y
   migrarse desde Java sin que haya JavaScript.
3. Ya existe el patrón a seguir: `TokenDelCatalogo.java:19-31` (AES-256-GCM, clave no exportable del Keystore, falla
   cerrado: si no descifra, olvida todo) y `CifradoConKeystore.java:23-102` (implementa `CifradoDeRastro`, alias fijo
   `ALIAS = "rastro.cola"`, `setUserAuthenticationRequired(false)`, sin StrongBox, `destruirClave()`). El doble JVM
   `android/app/src/test/java/cl/graneros/seguridad/terreno/CifradoDePrueba.java` implementa `CifradoDeRastro` en
   memoria y cuenta `destrucciones`. `android.util.Base64` no existe en la JVM de los tests y `java.util.Base64` exige
   API 26 (`minSdkVersion = 24`, `android/variables.gradle:7`): el núcleo puro codifica en **hexadecimal**.
4. Inyección en JS: `ui/main.tsx:22-24` fija el transporte nativo sólo `if (esNativo())` y `ui/main.tsx:34` conecta
   `fijarIdentidadDelTelefono` porque `api.js` «no conoce el puente nativo» (`api.js:207-233`). Las ~130 pruebas de
   `resources/app-terreno` corren sin APK sobre el `localStorage` (`CapacitorStorage.terreno.token`); el almacén por
   defecto tiene que seguir siendo Preferences para ellas y para la web/espejo (`espejo/arranque.ts:42`). Importante:
   `ui/main.tsx:29` llama `arrancarPuenteNativo()` (que vacía la cola, y la cola usa `token()`): el almacén nativo debe
   fijarse **antes** de esa línea.
5. Candado vigente que cambia: `resources/app-terreno/rastro-nativo-candado.test.ts:75-87` exige que `CanalDelRastro`
   contenga `ALMACEN_DE_LA_APP = "CapacitorStorage"`. Tras el cambio, esas constantes viven en `TokenSeguro.java` (como
   almacén HEREDADO a migrar) y `CanalDelRastro` no debe nombrar `CapacitorStorage`.
6. Clave invalidada: un restablecimiento de seguridad / borrado del Keystore deja el alias ausente o inválido
   (`KeyPermanentlyInvalidatedException` es `GeneralSecurityException`; el proveedor puede lanzar `ProviderException`,
   que es `RuntimeException`). Se trata como **sesión cerrada**: se borra el cifrado, se destruye la clave y `leer()`
   devuelve `null`; nunca crashea. La siguiente escritura crea una clave nueva.
7. Bridge en debug: Capacitor (`loggingBehavior` por defecto `debug`, `capacitor.config.json` no lo fija) registra en
   logcat los argumentos de las llamadas al plugin SOLO en APK de depuración; ya pasaba con `Preferences.set`. En
   release no se registra. Fuera de alcance (ver abajo).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Se reutiliza la interfaz `CifradoDeRastro` ya existente y la misma
  inyección por función de `fijarTransporteDelRastro`/`fijarIdentidadDelTelefono`; el almacén del token tiene dos
  implementaciones (Preferences y plugin) y no tres casos que justifiquen un Strategy con nombre propio: es una
  dependencia inyectada, no una estructura nueva.

## Tarea 1 — Núcleo Java puro `TokenDeSesion` (cifrado, migración, falla cerrado) con tests JVM

Archivos (sólo estos):
- nuevo `android/app/src/main/java/cl/graneros/seguridad/terreno/TokenDeSesion.java`
- nuevo `android/app/src/test/java/cl/graneros/seguridad/terreno/TokenDeSesionTest.java`

Contrato exacto (Java puro: nada de `android.*`):

```java
package cl.graneros.seguridad.terreno;

final class TokenDeSesion {

    /** Un valor de texto guardado (una clave de un SharedPreferences). */
    interface Valor {
        String leer();
        /** true si quedó escrito (commit). */
        boolean escribir(String valor);
        /** true si quedó borrado (commit). */
        boolean borrar();
    }

    static final int LARGO_MAXIMO = 512;

    TokenDeSesion(Valor cifrado, Valor claroHeredado, CifradoDeRastro cifrador);

    /** ASCII imprimible sin espacios, 1..512: lo que puede ir en una cabecera Authorization. */
    static boolean formaValida(String token);   // token != null && token.matches("[\\x21-\\x7E]{1,512}")

    synchronized String leer();
    synchronized void guardar(String token) throws GeneralSecurityException;
    /** true si no quedó nada recuperable (cifrado y claro borrados con commit). */
    synchronized boolean borrar();

    static String aHex(byte[] bytes);            // minúsculas
    static byte[] deHex(String texto);           // IllegalArgumentException si largo impar o carácter no hex
}
```

Reglas (cada una tiene test abajo):
- `leer()`: primero **migra**: si `claroHeredado.leer()` no es `null`: si tiene forma válida, lo cifra y lo escribe en
  `cifrado` (gana sobre un cifrado previo); si el cifrado o la escritura fallan (`GeneralSecurityException` o
  `RuntimeException`), borra `cifrado` y llama `cifrador.destruirClave()`. En **todos** los casos termina borrando el
  claro (`claroHeredado.borrar()`), DESPUÉS de intentar guardar el cifrado. **Si ese borrado del claro devuelve
  `false` (o lanza), se reintenta una vez; si sigue sin borrarse, se borra `cifrado`, `destruirClave()` y `leer()`
  devuelve `null`** (no se da por migrada una sesión cuyo claro sigue en disco; la próxima lectura vuelve a intentar).
  Luego lee `cifrado`: `null` → `null`; si no, `deHex` → `descifrar` → `new String(..., UTF_8)`; si el resultado no
  tiene forma válida o algo lanza (`GeneralSecurityException`, `RuntimeException`), borra `cifrado`, `destruirClave()`
  y devuelve `null`. **`leer()` nunca lanza**: TODO su cuerpo (incluidos `Valor.leer/escribir/borrar` y
  `destruirClave()`, que pueden lanzar `RuntimeException`) va envuelto; cada limpieza «best effort» va en su propio
  `try/catch` para que el fallo de una no impida la siguiente.
- `guardar(token)`: forma inválida → `IllegalArgumentException("El token no tiene la forma esperada.")` sin tocar nada.
  Cifra; si el cifrado lanza (`GeneralSecurityException` o `RuntimeException`), `destruirClave()` y **reintenta una
  vez**; si vuelve a fallar → `GeneralSecurityException("No se pudo cifrar la sesión.")`. Si `cifrado.escribir(hex)`
  devuelve `false` (o lanza `RuntimeException`) → `GeneralSecurityException("No se pudo guardar la sesión.")`. Con
  éxito, borra el claro heredado (best effort: si falla, la próxima `leer()` lo migra y lo vuelve a intentar).
- `borrar()`: borra `cifrado`, borra `claroHeredado`, `destruirClave()`, cada paso en su propio `try/catch`; un
  `Valor.borrar()` que devuelve `false` o lanza se reintenta una vez. Devuelve `true` sólo si, al final,
  `cifrado.leer() == null` y `claroHeredado.leer() == null`. Nunca lanza. (Aunque el cifrado quedara en disco, con la
  clave destruida ya no se puede descifrar; igual se informa `false` para que la app lo sepa.)
- Ningún mensaje de excepción incluye el token.

Test completo (escribir primero; usa `CifradoDePrueba` existente):

```java
package cl.graneros.seguridad.terreno;

import static org.junit.Assert.assertArrayEquals;
import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertNotNull;
import static org.junit.Assert.assertNull;
import static org.junit.Assert.assertTrue;
import static org.junit.Assert.fail;

import org.junit.Before;
import org.junit.Test;

import java.nio.charset.StandardCharsets;
import java.security.GeneralSecurityException;

public class TokenDeSesionTest {

    private static final String TOKEN = "12|AbCdEfGhIjKlMnOpQrStUvWxYz0123456789abcd";

    /** Un valor en memoria; `fallaAlEscribir` simula un commit que no llega a disco. */
    static class ValorEnMemoria implements TokenDeSesion.Valor {
        String valor;
        boolean fallaAlEscribir;
        int borrados;

        @Override public String leer() { return valor; }

        @Override public boolean escribir(String nuevo) {
            if (fallaAlEscribir) { return false; }
            valor = nuevo;
            return true;
        }

        @Override public boolean borrar() { valor = null; borrados++; return true; }
    }

    /** Un cifrador que falla las primeras `fallosAlCifrar` veces, o siempre al descifrar. */
    static class CifradoQueFalla implements CifradoDeRastro {
        final CifradoDePrueba real = new CifradoDePrueba();
        int fallosAlCifrar;
        boolean descifrarFalla;
        boolean conRuntime;
        int destrucciones;

        @Override public byte[] cifrar(byte[] claro) throws GeneralSecurityException {
            if (fallosAlCifrar > 0) {
                fallosAlCifrar--;
                if (conRuntime) { throw new IllegalStateException("proveedor"); }
                throw new GeneralSecurityException("clave invalidada");
            }
            return real.cifrar(claro);
        }

        @Override public byte[] descifrar(byte[] cifrado) throws GeneralSecurityException {
            if (descifrarFalla) {
                if (conRuntime) { throw new IllegalStateException("proveedor"); }
                throw new GeneralSecurityException("clave invalidada");
            }
            return real.descifrar(cifrado);
        }

        @Override public void destruirClave() { destrucciones++; real.destruirClave(); }
    }

    private ValorEnMemoria cifrado;
    private ValorEnMemoria claro;
    private CifradoDePrueba cifrador;
    private TokenDeSesion sesion;

    @Before
    public void preparar() {
        cifrado = new ValorEnMemoria();
        claro = new ValorEnMemoria();
        cifrador = new CifradoDePrueba();
        sesion = new TokenDeSesion(cifrado, claro, cifrador);
    }

    @Test
    public void guardaCifradoYLeeElMismo() throws Exception {
        sesion.guardar(TOKEN);

        assertEquals(TOKEN, sesion.leer());
        assertNotNull(cifrado.valor);
        assertFalse(cifrado.valor.contains(TOKEN));
        assertFalse(cifrado.valor.contains("AbCdEf"));
        assertTrue(cifrado.valor.matches("[0-9a-f]+"));
        assertNull(claro.valor);
    }

    @Test
    public void sinNadaGuardadoLeeNull() {
        assertNull(sesion.leer());
    }

    @Test
    public void migraElClaroHeredadoYLoBorra() {
        claro.valor = TOKEN;

        assertEquals(TOKEN, sesion.leer());
        assertNull(claro.valor);
        assertNotNull(cifrado.valor);
        assertFalse(cifrado.valor.contains(TOKEN));
        // Segunda lectura, ya sin claro: sigue la sesión.
        assertEquals(TOKEN, sesion.leer());
    }

    @Test
    public void elClaroHeredadoGanaSobreUnCifradoAnterior() throws Exception {
        sesion.guardar("1|viejo");
        claro.valor = TOKEN;

        assertEquals(TOKEN, sesion.leer());
        assertNull(claro.valor);
    }

    @Test
    public void siLaMigracionNoPuedeCifrarSeCierraLaSesionYSeBorraElClaro() throws Exception {
        CifradoQueFalla roto = new CifradoQueFalla();
        roto.fallosAlCifrar = 99;
        TokenDeSesion conRoto = new TokenDeSesion(cifrado, claro, roto);
        cifrado.valor = "abcd";
        claro.valor = TOKEN;

        assertNull(conRoto.leer());
        assertNull(claro.valor);
        assertNull(cifrado.valor);
        assertTrue(roto.destrucciones >= 1);
    }

    @Test
    public void siLaMigracionNoPuedeEscribirSeBorraElClaroIgual() {
        cifrado.fallaAlEscribir = true;
        claro.valor = TOKEN;

        assertNull(sesion.leer());
        assertNull(claro.valor);
    }

    @Test
    public void unClaroHeredadoVacioSeBorraYNoHaySesion() {
        claro.valor = "";

        assertNull(sesion.leer());
        assertNull(claro.valor);
    }

    @Test
    public void claveInvalidadaEsSesionCerradaSinExcepcion() throws Exception {
        sesion.guardar(TOKEN);
        cifrador.destruirClave();

        assertNull(sesion.leer());
        assertNull(cifrado.valor);
    }

    @Test
    public void unErrorDelProveedorAlDescifrarTambienEsSesionCerrada() throws Exception {
        CifradoQueFalla roto = new CifradoQueFalla();
        TokenDeSesion conRoto = new TokenDeSesion(cifrado, claro, roto);
        conRoto.guardar(TOKEN);
        roto.descifrarFalla = true;
        roto.conRuntime = true;

        assertNull(conRoto.leer());
        assertNull(cifrado.valor);
        assertTrue(roto.destrucciones >= 1);
    }

    @Test
    public void unCifradoAlteradoOIlegibleEsSesionCerrada() {
        cifrado.valor = "zz-no-es-hex";
        assertNull(sesion.leer());
        assertNull(cifrado.valor);

        cifrado.valor = "00112233";
        assertNull(sesion.leer());
        assertNull(cifrado.valor);
    }

    @Test
    public void guardarReintentaUnaVezConClaveNueva() throws Exception {
        CifradoQueFalla roto = new CifradoQueFalla();
        roto.fallosAlCifrar = 1;
        TokenDeSesion conRoto = new TokenDeSesion(cifrado, claro, roto);

        conRoto.guardar(TOKEN);

        assertEquals(1, roto.destrucciones);
        assertEquals(TOKEN, conRoto.leer());
    }

    @Test
    public void guardarFallaCerradoSiNoPuedeCifrarDosVeces() {
        CifradoQueFalla roto = new CifradoQueFalla();
        roto.fallosAlCifrar = 2;
        roto.conRuntime = true;
        TokenDeSesion conRoto = new TokenDeSesion(cifrado, claro, roto);

        try {
            conRoto.guardar(TOKEN);
            fail("Debió lanzar.");
        } catch (GeneralSecurityException esperado) {
            assertFalse(String.valueOf(esperado.getMessage()).contains(TOKEN));
        }

        assertNull(cifrado.valor);
    }

    @Test
    public void guardarFallaSiNoQuedaEscrito() {
        cifrado.fallaAlEscribir = true;

        try {
            sesion.guardar(TOKEN);
            fail("Debió lanzar.");
        } catch (GeneralSecurityException esperado) {
            assertFalse(String.valueOf(esperado.getMessage()).contains(TOKEN));
        }
    }

    @Test
    public void guardarBorraElClaroHeredado() throws Exception {
        claro.valor = "1|otro";

        sesion.guardar(TOKEN);

        assertNull(claro.valor);
    }

    @Test
    public void guardarRechazaFormasInvalidasSinTocarNada() {
        String[] malos = { null, "", "con espacio", "salto\nde-linea", "tab\t", "ñandú", repetir('a', 513) };

        for (String malo : malos) {
            try {
                sesion.guardar(malo);
                fail("Debió rechazar.");
            } catch (IllegalArgumentException esperado) {
                assertFalse(String.valueOf(esperado.getMessage()).contains("espacio"));
            } catch (GeneralSecurityException inesperado) {
                fail("No es un error de cifrado.");
            }
        }

        assertNull(cifrado.valor);
        assertTrue(TokenDeSesion.formaValida(repetir('a', 512)));
    }

    @Test
    public void borrarOlvidaTodoYDestruyeLaClave() throws Exception {
        sesion.guardar(TOKEN);
        claro.valor = "1|resto";

        assertTrue(sesion.borrar());

        assertNull(cifrado.valor);
        assertNull(claro.valor);
        assertEquals(1, cifrador.destrucciones);
        assertNull(sesion.leer());
    }

    /** Un valor cuyo borrado no llega a disco (commit false) o cuyo acceso lanza. */
    static final class ValorTerco extends ValorEnMemoria {
        int borradosQueFallan;
        boolean leerLanza;

        @Override public String leer() {
            if (leerLanza) { throw new IllegalStateException("disco"); }
            return super.leer();
        }

        @Override public boolean borrar() {
            if (borradosQueFallan > 0) { borradosQueFallan--; return false; }
            return super.borrar();
        }
    }

    @Test
    public void siElClaroNoSePuedeBorrarNoSeDaPorMigrada() {
        ValorTerco terco = new ValorTerco();
        terco.valor = TOKEN;
        terco.borradosQueFallan = 99;
        TokenDeSesion conTerco = new TokenDeSesion(cifrado, terco, cifrador);

        assertNull(conTerco.leer());
        assertNull(cifrado.valor);
        assertTrue(cifrador.destrucciones >= 1);
    }

    @Test
    public void siElClaroSeBorraAlSegundoIntentoMigraIgual() {
        ValorTerco terco = new ValorTerco();
        terco.valor = TOKEN;
        terco.borradosQueFallan = 1;
        TokenDeSesion conTerco = new TokenDeSesion(cifrado, terco, cifrador);

        assertEquals(TOKEN, conTerco.leer());
        assertNull(terco.valor);
    }

    @Test
    public void leerNuncaLanzaAunqueElAlmacenLance() {
        ValorTerco terco = new ValorTerco();
        terco.leerLanza = true;

        assertNull(new TokenDeSesion(terco, claro, cifrador).leer());
        assertNull(new TokenDeSesion(cifrado, terco, cifrador).leer());
    }

    @Test
    public void borrarInformaSiAlgoQuedoEnDisco() throws Exception {
        sesion.guardar(TOKEN);
        assertTrue(sesion.borrar());

        ValorTerco terco = new ValorTerco();
        TokenDeSesion conTerco = new TokenDeSesion(terco, claro, cifrador);
        conTerco.guardar(TOKEN);
        terco.borradosQueFallan = 99;

        assertFalse(conTerco.borrar());
        // Con la clave destruida, lo que quedó ya no se descifra.
        terco.borradosQueFallan = 0;
        assertNull(conTerco.leer());
    }

    @Test
    public void borrarSigueAunqueDestruirLaClaveLance() throws Exception {
        CifradoQueFalla roto = new CifradoQueFalla() {
            @Override public void destruirClave() { throw new IllegalStateException("keystore"); }
        };
        TokenDeSesion conRoto = new TokenDeSesion(cifrado, claro, roto);
        conRoto.guardar(TOKEN);
        claro.valor = "1|resto";

        assertTrue(conRoto.borrar());
        assertNull(cifrado.valor);
        assertNull(claro.valor);
    }

    @Test
    public void hexIdaYVuelta() {
        byte[] bytes = "hola|ÑÑ".getBytes(StandardCharsets.UTF_8);

        assertArrayEquals(bytes, TokenDeSesion.deHex(TokenDeSesion.aHex(bytes)));
        assertEquals("00ff10", TokenDeSesion.aHex(new byte[] { 0, (byte) 0xff, 0x10 }));

        for (String malo : new String[] { "abc", "zz" }) {
            try {
                TokenDeSesion.deHex(malo);
                fail("Debió rechazar " + malo);
            } catch (IllegalArgumentException esperado) {
                // bien
            }
        }
    }

    private static String repetir(char c, int veces) {
        StringBuilder texto = new StringBuilder(veces);
        for (int i = 0; i < veces; i++) { texto.append(c); }
        return texto.toString();
    }
}
```

Verificación:
- rojo (antes de crear `TokenDeSesion.java`, no compila):
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-token-keystore 1 --rojo '<GRADLE_JVM>'`
- verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-token-keystore 1 '<GRADLE_JVM>'`
  → sale 0 (sustituir `<GRADLE_JVM>` por el comando completo de las reglas).

Criterios de aceptación: los 22 tests de `TokenDeSesionTest` en verde; `TokenDeSesion.java` no importa nada de
`android.*` ni `Log`.

## Tarea 2 — Lado Android: `TokenSeguro` (almacén cifrado del proceso), plugin `TokenSeguro`, `CanalDelRastro` lee de ahí

Archivos (sólo estos):
- modificar `android/app/src/main/java/cl/graneros/seguridad/terreno/CifradoConKeystore.java`: campo
  `private final String alias;`, constructor `CifradoConKeystore()` → `this(ALIAS)` y nuevo
  `CifradoConKeystore(String alias)`; todos los usos de `ALIAS` en métodos pasan a `alias`. `static final String ALIAS =
  "rastro.cola"` se conserva (lo usa `CifradoConKeystoreTest`). Mismo spec de clave (sin autenticación, sin StrongBox).
- nuevo `android/app/src/main/java/cl/graneros/seguridad/terreno/TokenSeguro.java`:
  ```java
  final class TokenSeguro {
      static final String PREFERENCIAS = "terreno.seguro";
      static final String CLAVE = "token";
      static final String ALIAS = "terreno.token";
      /** Donde lo dejaba `@capacitor/preferences` hasta el APK 1.3.10: se migra y se borra. */
      static final String ALMACEN_HEREDADO = "CapacitorStorage";
      static final String CLAVE_HEREDADA = "terreno.token";
      private static TokenDeSesion unico;
      static synchronized TokenDeSesion de(Context contexto);   // UNA instancia por proceso (applicationContext)
      private static final class ValorEnPreferencias implements TokenDeSesion.Valor {
          private final SharedPreferences preferencias;
          private final String clave;
          ValorEnPreferencias(SharedPreferences preferencias, String clave) { this.preferencias = preferencias; this.clave = clave; }
          @Override public String leer() { return preferencias.getString(clave, null); }
          // commit() y no apply(): hay que saber si llegó a disco.
          @Override public boolean escribir(String valor) { return preferencias.edit().putString(clave, valor).commit(); }
          @Override public boolean borrar() { return preferencias.edit().remove(clave).commit(); }
      }
  }
  ```
  `de()` usa `Context app = contexto.getApplicationContext()` y arma `new TokenDeSesion(new ValorEnPreferencias(app.getSharedPreferences(PREFERENCIAS, Context.MODE_PRIVATE), CLAVE), new ValorEnPreferencias(app.getSharedPreferences(ALMACEN_HEREDADO, Context.MODE_PRIVATE), CLAVE_HEREDADA), new CifradoConKeystore(ALIAS))`
  con `Context.MODE_PRIVATE`.
- nuevo `android/app/src/main/java/cl/graneros/seguridad/terreno/TokenSeguroPlugin.java`, `@CapacitorPlugin(name = "TokenSeguro")`,
  `public class TokenSeguroPlugin extends Plugin`, tres `@PluginMethod`:
  - `guardar(PluginCall)`: `TokenSeguro.de(getContext()).guardar(llamada.getString("token"))`; `resolve()`.
    `IllegalArgumentException` → `reject("La sesión no tiene la forma esperada.", "token_invalido")`;
    `GeneralSecurityException | RuntimeException` → `reject("No se pudo guardar la sesión en el teléfono.", "sin_almacen_seguro")`.
    Nunca `reject(mensaje, excepcion)` con la excepción (su texto podría viajar).
  - `leer(PluginCall)`: `JSObject r = new JSObject(); String t = TokenSeguro.de(getContext()).leer(); if (t != null) r.put("token", t); llamada.resolve(r);`
  - `borrar(PluginCall)`: `if (TokenSeguro.de(getContext()).borrar()) llamada.resolve(); else llamada.reject("No se pudo borrar la sesión del teléfono.", "sin_borrado");`
  - Sin `load()` (nada de Keystore en el hilo principal al arrancar el puente): la migración ocurre en la primera
    `leer()`, que la app hace al arrancar (`token()`) o el `ServicioDeRastro` al enviar.
- modificar `MainActivity.java`: `registerPlugin(TokenSeguroPlugin.class);` con un comentario de una línea, antes de
  `super.onCreate`.
- modificar `CanalDelRastro.java`: borrar `ALMACEN_DE_LA_APP` y `CLAVE_DEL_TOKEN` (líneas 45-47) y su import de
  `SharedPreferences` sólo si queda sin uso (lo usa `sesion()`: se queda); `tokenDeLaApp()` pasa a
  `return TokenSeguro.de(contexto).leer();`; actualizar el comentario de la clase (líneas 33-34: «se lee del almacén
  cifrado de la app (`TokenSeguro`) en cada envío»). `tokenVigente()` y `RastroNativoPlugin.java:163` no cambian.
- nuevo `android/app/src/androidTest/java/cl/graneros/seguridad/terreno/TokenSeguroTest.java` (instrumentado;
  **manual: `./gradlew :app:connectedDebugAndroidTest`**; el constructor sólo verifica que compila).
- modificar `resources/app-terreno/rastro-nativo-candado.test.ts` (el caso de las líneas 75-87) y nuevo
  `resources/app-terreno/token-seguro-candado.test.ts`.

Test instrumentado completo:

```java
package cl.graneros.seguridad.terreno;

import static org.junit.Assert.assertEquals;
import static org.junit.Assert.assertFalse;
import static org.junit.Assert.assertNotNull;
import static org.junit.Assert.assertNull;
import static org.junit.Assert.assertTrue;

import android.content.Context;
import android.content.SharedPreferences;

import androidx.test.ext.junit.runners.AndroidJUnit4;
import androidx.test.platform.app.InstrumentationRegistry;

import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import org.junit.runner.RunWith;

import java.security.KeyStore;

/** El token de sesión con el Keystore real del teléfono. Corre en un emulador o teléfono. */
@RunWith(AndroidJUnit4.class)
public class TokenSeguroTest {

    private static final String TOKEN = "34|ZyXwVuTsRqPoNmLkJiHgFeDcBa9876543210wxyz";

    private Context contexto;
    private TokenDeSesion sesion;

    @Before
    public void preparar() {
        contexto = InstrumentationRegistry.getInstrumentation().getTargetContext();
        sesion = TokenSeguro.de(contexto);
        sesion.borrar();
    }

    @After
    public void limpiar() {
        sesion.borrar();
    }

    private SharedPreferences cifradas() {
        return contexto.getSharedPreferences(TokenSeguro.PREFERENCIAS, Context.MODE_PRIVATE);
    }

    private SharedPreferences heredadas() {
        return contexto.getSharedPreferences(TokenSeguro.ALMACEN_HEREDADO, Context.MODE_PRIVATE);
    }

    private static KeyStore keystore() throws Exception {
        KeyStore keystore = KeyStore.getInstance("AndroidKeyStore");
        keystore.load(null);
        return keystore;
    }

    @Test
    public void guardaCifradoConClaveDelKeystore() throws Exception {
        sesion.guardar(TOKEN);

        assertEquals(TOKEN, sesion.leer());
        String crudo = cifradas().getString(TokenSeguro.CLAVE, null);
        assertNotNull(crudo);
        assertFalse(crudo.contains(TOKEN));
        assertFalse(crudo.contains("ZyXwVu"));
        assertTrue(keystore().containsAlias(TokenSeguro.ALIAS));
        assertNull(heredadas().getString(TokenSeguro.CLAVE_HEREDADA, null));
    }

    @Test
    public void migraElTokenEnClaroDelApkAnteriorYLoBorra() {
        assertTrue(heredadas().edit().putString(TokenSeguro.CLAVE_HEREDADA, TOKEN).commit());

        assertEquals(TOKEN, sesion.leer());
        assertNull(heredadas().getString(TokenSeguro.CLAVE_HEREDADA, null));
        String crudo = cifradas().getString(TokenSeguro.CLAVE, null);
        assertNotNull(crudo);
        assertFalse(crudo.contains(TOKEN));
    }

    @Test
    public void laClaveBorradaDelKeystoreEsSesionCerradaYSePuedeVolverAEntrar() throws Exception {
        sesion.guardar(TOKEN);
        keystore().deleteEntry(TokenSeguro.ALIAS);

        assertNull(sesion.leer());
        assertNull(cifradas().getString(TokenSeguro.CLAVE, null));

        sesion.guardar(TOKEN);
        assertEquals(TOKEN, sesion.leer());
    }

    @Test
    public void borrarDestruyeLaClave() throws Exception {
        sesion.guardar(TOKEN);

        assertTrue(sesion.borrar());

        assertNull(sesion.leer());
        assertNull(cifradas().getString(TokenSeguro.CLAVE, null));
        assertFalse(keystore().containsAlias(TokenSeguro.ALIAS));
    }

    @Test
    public void elCanalDelRastroLeeDelAlmacenCifrado() throws Exception {
        sesion.guardar(TOKEN);

        assertEquals(TOKEN, CanalDelRastro.de(contexto).tokenDeLaApp());
    }
}
```

Candado vitest: en `rastro-nativo-candado.test.ts`, reemplazar el `it('lee el token del almacén de la app en cada envío y nunca lo recibe ni lo guarda', ...)` por:

```ts
    it('lee el token del almacén cifrado en cada envío y nunca lo recibe ni lo guarda', () => {
        const canal = leer(`${NATIVO}/CanalDelRastro.java`);

        expect(canal).toContain('return TokenSeguro.de(contexto).leer();');
        expect(canal).not.toContain('CapacitorStorage');

        for (const clase of ['RastroNativoPlugin', 'CanalDelRastro', 'ServicioDeRastro']) {
            expect(leer(`${NATIVO}/${clase}.java`), clase).not.toMatch(/getString\("token"/);
            expect(leer(`${NATIVO}/${clase}.java`), clase).not.toMatch(/putString\("token"/);
        }
        // El almacén heredado que se migra es la misma clave con que `api.js` lo guardaba.
        const seguro = leer(`${NATIVO}/TokenSeguro.java`);
        expect(seguro).toContain('ALMACEN_HEREDADO = "CapacitorStorage"');
        expect(seguro).toContain('CLAVE_HEREDADA = "terreno.token"');
        expect(leer('resources/app-terreno/api.js')).toContain("const CLAVE_TOKEN = 'terreno.token';");
    });
```

Nuevo `resources/app-terreno/token-seguro-candado.test.ts` (mismo helper `leer` que `rastro-nativo-candado.test.ts:21-24`):

```ts
/**
 * @vitest-environment node
 *
 * El token de sesión de terreno no vive en claro en el teléfono (APK 1.3.11).
 */
import { readFileSync } from 'node:fs';
import { resolve } from 'node:path';
import { describe, expect, it } from 'vitest';

const raiz = resolve(import.meta.dirname, '../..');
const leer = (ruta: string): string => readFileSync(resolve(raiz, ruta), 'utf8');
const NATIVO = 'android/app/src/main/java/cl/graneros/seguridad/terreno';
const CLASES = ['TokenDeSesion', 'TokenSeguro', 'TokenSeguroPlugin'];

describe('el token de sesión cifrado con el Keystore', () => {
    it('el plugin está registrado', () => {
        expect(leer(`${NATIVO}/MainActivity.java`)).toContain('registerPlugin(TokenSeguroPlugin.class);');
        expect(leer(`${NATIVO}/TokenSeguroPlugin.java`)).toContain('@CapacitorPlugin(name = "TokenSeguro")');
    });

    it('usa una clave propia del Keystore, AES-GCM, que no exige desbloqueo (el servicio envía con la pantalla apagada)', () => {
        expect(leer(`${NATIVO}/TokenSeguro.java`)).toContain('ALIAS = "terreno.token"');
        expect(leer(`${NATIVO}/TokenSeguro.java`)).toContain('new CifradoConKeystore(ALIAS)');
        const cifrado = leer(`${NATIVO}/CifradoConKeystore.java`);
        expect(cifrado).toContain('"AndroidKeyStore"');
        expect(cifrado).toContain('AES/GCM/NoPadding');
        expect(cifrado).toContain('.setUserAuthenticationRequired(false)');
    });

    it('el núcleo es Java puro, probado en la JVM', () => {
        expect(leer(`${NATIVO}/TokenDeSesion.java`)).not.toMatch(/import android\./);
    });

    it('nunca escribe en el log ni manda la excepción por el puente', () => {
        for (const clase of CLASES) {
            const fuente = leer(`${NATIVO}/${clase}.java`);
            expect(fuente, clase).not.toMatch(/\bLog\.[a-z]+\(|printStackTrace|System\.(out|err)/);
            // Un `reject` cuyo último argumento es una variable de excepción: su texto viajaría por el puente.
            expect(fuente, clase).not.toMatch(/\.reject\([^;]*,[^;"]*\b(error|excepcion|e|ex|fallo)\)\s*;/);
        }
    });

    it('el JavaScript no guarda el token en Preferences dentro del APK', () => {
        const nativo = leer('resources/app-terreno/token-seguro.ts');
        expect(nativo).toContain("registerPlugin<PluginTokenSeguro>('TokenSeguro')");
        expect(nativo).not.toMatch(/Preferences\.set/);
    });

    it('el almacén nativo se fija ANTES de arrancar el puente nativo (que vacía la cola con el token)', () => {
        const main = leer('resources/app-terreno/ui/main.tsx');
        const fija = main.indexOf('fijarAlmacenDelToken(almacenNativoDelToken)');
        expect(fija).toBeGreaterThan(-1);
        expect(fija).toBeLessThan(main.indexOf('arrancarPuenteNativo();'));
        expect(main.slice(main.indexOf('if (esNativo())'), fija)).not.toContain('}');
    });
});
```

Verificación (el candado JS depende de `token-seguro.ts` y de `main.tsx` de la Tarea 3: en esta tarea se corre sólo
el candado nativo):
- rojo: `bash .../verificar.sh seg-token-keystore 2 --rojo '~/bin/carga-segura seg-token-vitest -- bash -c "cd /home/cesar/ai-worktrees/seg-token-keystore && npx vitest run resources/app-terreno/rastro-nativo-candado.test.ts"'`
- verde: `bash .../verificar.sh seg-token-keystore 2 '<GRADLE_JVM>'` → 0 (compila `TokenSeguroTest` y pasan los JVM) y
  `bash .../verificar.sh seg-token-keystore 2 '~/bin/carga-segura seg-token-vitest -- bash -c "cd /home/cesar/ai-worktrees/seg-token-keystore && npx vitest run resources/app-terreno/rastro-nativo-candado.test.ts resources/app-terreno/huella-nativa-candado.test.ts"'` → 0.
  (`...` = `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.)

Criterios de aceptación: `CanalDelRastro` no nombra `CapacitorStorage`; `CifradoConKeystoreTest` sigue compilando sin
cambios; `TokenSeguroTest` compila; JVM verde.

## Tarea 3 — JS: almacén del token inyectable en `api.js`, almacén nativo por el plugin, conexión en `main.tsx`

Archivos (sólo estos): `resources/app-terreno/api.js`, `resources/app-terreno/api.d.ts`, nuevo
`resources/app-terreno/token-seguro.ts`, `resources/app-terreno/ui/main.tsx`, nuevo
`resources/app-terreno/api-almacen-del-token.test.ts`, nuevo `resources/app-terreno/token-seguro.test.ts`,
`resources/app-terreno/borrado-al-salir.test.ts` (sólo agregar un caso).

Contratos exactos:
- `api.js` (junto a `CLAVE_TOKEN`, que se conserva literal): 
  ```js
  /*
   * DÓNDE VIVE EL TOKEN. Fuera del APK (pruebas, web, espejo) en Preferences, como siempre. Dentro del APK
   * lo guarda el plugin `TokenSeguro` cifrado con el Keystore (`token-seguro.ts`), conectado desde
   * `ui/main.tsx`: este archivo no conoce el puente nativo.
   */
  const almacenDePreferencias = Object.freeze({
      leer: async () => (await Preferences.get({ key: CLAVE_TOKEN })).value ?? null,
      guardar: async (valor) => { await Preferences.set({ key: CLAVE_TOKEN, value: valor }); },
      borrar: async () => { await Preferences.remove({ key: CLAVE_TOKEN }); },
  });
  let almacenDelToken = almacenDePreferencias;
  /** Conecta (o, con null, desconecta) dónde se guarda el token. */
  export function fijarAlmacenDelToken(almacen) {
      almacenDelToken = almacen && typeof almacen.leer === 'function' && typeof almacen.guardar === 'function' && typeof almacen.borrar === 'function'
          ? almacen : almacenDePreferencias;
  }
  export async function token() { return almacenDelToken.leer(); }
  export async function guardarToken(valor) { await almacenDelToken.guardar(valor); }
  export async function olvidarToken() { await almacenDelToken.borrar(); }
  ```
  Ningún otro `Preferences.*` con `CLAVE_TOKEN` en `api.js`.
- `api.d.ts`: `export interface AlmacenDelToken { leer(): Promise<string | null>; guardar(valor: string): Promise<void>; borrar(): Promise<void>; }`
  y `export declare function fijarAlmacenDelToken(almacen: AlmacenDelToken | null): void;`
- `token-seguro.ts`:
  ```ts
  import { registerPlugin } from '@capacitor/core';
  import { Preferences } from '@capacitor/preferences';
  import type { AlmacenDelToken } from './api.js';

  interface PluginTokenSeguro {
      guardar(opciones: { token: string }): Promise<void>;
      leer(): Promise<{ token?: string | null }>;
      borrar(): Promise<void>;
  }

  const TokenSeguro = registerPlugin<PluginTokenSeguro>('TokenSeguro');
  /** Donde lo dejaba el APK 1.3.10; el plugin lo migra al leer, y al salir se borra igual. */
  const CLAVE_HEREDADA = 'terreno.token';

  export const almacenNativoDelToken: AlmacenDelToken = {
      async leer() {
          try {
              const { token } = await TokenSeguro.leer();
              return typeof token === 'string' && token !== '' ? token : null;
          } catch {
              return null;   // clave invalidada o plugin caído = sesión cerrada
          }
      },
      async guardar(valor) {
          await TokenSeguro.guardar({ token: valor });   // si falla, falla: NUNCA se cae a Preferences
      },
      async borrar() {
          let fallo: unknown = null;
          try { await TokenSeguro.borrar(); } catch (error) { fallo = error; }
          // El claro heredado se borra SIEMPRE, aunque el plugin haya fallado.
          await Preferences.remove({ key: CLAVE_HEREDADA });
          if (fallo !== null) {
              // `salir()` lo junta en sus fallos (`paso()`, turno.ts:4489) y sigue con el resto del borrado.
              throw new Error('No se pudo borrar la sesión del teléfono.');
          }
      },
  };
  ```
- `ui/main.tsx`: dentro del `if (esNativo()) { ... }` existente (líneas 22-24) agregar
  `fijarAlmacenDelToken(almacenNativoDelToken);` (antes de `fijarTransporteDelRastro`), con su import
  (`fijarAlmacenDelToken` desde `'../api'`, `almacenNativoDelToken` desde `'../token-seguro'`) y un comentario de una
  línea. Ese bloque ya está antes de `arrancarPuenteNativo();` (línea 29): no moverlo.

Test `resources/app-terreno/api-almacen-del-token.test.ts` (completo):

```ts
/**
 * @vitest-environment node
 *
 * Dentro del APK el token NO va a Preferences (en Android, SharedPreferences en claro): va al almacén que conecta
 * `ui/main.tsx` (el plugin `TokenSeguro`). Se prueba `api.js` de verdad con un almacén doble.
 */
import { afterEach, beforeEach, describe, expect, it } from 'vitest';

class AlmacenDePrueba {
    #datos = new Map<string, string>();
    getItem(clave: string): string | null { return this.#datos.get(clave) ?? null; }
    setItem(clave: string, valor: string): void { this.#datos.set(clave, String(valor)); }
    removeItem(clave: string): void { this.#datos.delete(clave); }
    volcado(): string { return [...this.#datos.entries()].map(([c, v]) => `${c}=${v}`).join('\n'); }
}

const almacen = new AlmacenDePrueba();
(globalThis as Record<string, unknown>).window = { localStorage: almacen, addEventListener(): void {}, removeEventListener(): void {} };
if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { fijarAlmacenDelToken, guardarServidor, guardarToken, ingresar, olvidarToken, pedir, token } = await import('./api.js');

function almacenDoble() {
    const doble = {
        valor: null as string | null,
        llamadas: [] as string[],
        leer: async () => { doble.llamadas.push('leer'); return doble.valor; },
        guardar: async (v: string) => { doble.llamadas.push('guardar'); doble.valor = v; },
        borrar: async () => { doble.llamadas.push('borrar'); doble.valor = null; },
    };
    return doble;
}

function servidor(status: number, json: unknown = {}): void {
    (globalThis as Record<string, unknown>).fetch = async () => ({ ok: status >= 200 && status < 300, status, json: async () => json });
}

let doble = almacenDoble();

beforeEach(async () => {
    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    doble = almacenDoble();
    fijarAlmacenDelToken(doble);
});

afterEach(() => {
    fijarAlmacenDelToken(null);
});

describe('el almacén del token', () => {
    it('guardar, leer y olvidar van al almacén conectado y nunca a Preferences', async () => {
        await guardarToken('t-secreto-1');

        expect(doble.valor).toBe('t-secreto-1');
        expect(await token()).toBe('t-secreto-1');
        expect(almacen.volcado()).not.toContain('t-secreto-1');
        expect(almacen.volcado()).not.toContain('terreno.token');

        await olvidarToken();

        expect(doble.valor).toBeNull();
        expect(await token()).toBeNull();
    });

    it('el token del ingreso se guarda en el almacén conectado', async () => {
        servidor(200, { token: 'nuevo-del-ingreso', nombre: 'Patrullero A' });

        await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        expect(doble.valor).toBe('nuevo-del-ingreso');
        expect(almacen.volcado()).not.toContain('nuevo-del-ingreso');
    });

    it('un 401 de la API borra el token del almacén conectado', async () => {
        doble.valor = 'vencido';
        servidor(401, { message: 'Unauthenticated.' });

        await expect(pedir('turno')).rejects.toMatchObject({ estado: 401 });

        expect(doble.llamadas).toContain('borrar');
        expect(doble.valor).toBeNull();
    });

    it('sin almacén válido vuelve a Preferences (pruebas, web y espejo)', async () => {
        fijarAlmacenDelToken({ leer: 'no' } as never);
        await guardarToken('en-preferences');
        expect(almacen.getItem('CapacitorStorage.terreno.token')).toBe('en-preferences');

        fijarAlmacenDelToken(null);
        expect(await token()).toBe('en-preferences');
        await olvidarToken();
        expect(almacen.getItem('CapacitorStorage.terreno.token')).toBeNull();
        expect(doble.llamadas).toEqual([]);
    });
});
```

Test `resources/app-terreno/token-seguro.test.ts` (completo):

```ts
/**
 * @vitest-environment node
 *
 * El almacén nativo del token: lo que hace con el plugin `TokenSeguro`, y que nunca cae a Preferences.
 */
import { beforeEach, describe, expect, it, vi } from 'vitest';

const nativo = vi.hoisted(() => ({
    leer: vi.fn(async (): Promise<{ token?: string | null }> => ({})),
    guardar: vi.fn(async (_opciones: { token: string }): Promise<void> => {}),
    borrar: vi.fn(async (): Promise<void> => {}),
    remove: vi.fn(async (_opciones: { key: string }): Promise<void> => {}),
    set: vi.fn(async (): Promise<void> => {}),
    get: vi.fn(async () => ({ value: 'NO-DEBE-LEERSE' })),
}));

vi.mock('@capacitor/core', () => ({
    registerPlugin: (nombre: string) => (nombre === 'TokenSeguro' ? { leer: nativo.leer, guardar: nativo.guardar, borrar: nativo.borrar } : {}),
}));
vi.mock('@capacitor/preferences', () => ({ Preferences: { remove: nativo.remove, set: nativo.set, get: nativo.get } }));

const { almacenNativoDelToken } = await import('./token-seguro');

beforeEach(() => {
    for (const f of [nativo.leer, nativo.guardar, nativo.borrar, nativo.remove, nativo.set, nativo.get]) {
        f.mockClear();
    }
});

describe('almacenNativoDelToken', () => {
    it('lee el token que entrega el plugin', async () => {
        nativo.leer.mockResolvedValueOnce({ token: '5|abc' });
        expect(await almacenNativoDelToken.leer()).toBe('5|abc');
    });

    it('sin token, vacío o con el plugin fallando (clave invalidada) es sesión cerrada, sin excepción', async () => {
        nativo.leer.mockResolvedValueOnce({});
        expect(await almacenNativoDelToken.leer()).toBeNull();
        nativo.leer.mockResolvedValueOnce({ token: '' });
        expect(await almacenNativoDelToken.leer()).toBeNull();
        nativo.leer.mockRejectedValueOnce(new Error('keystore'));
        expect(await almacenNativoDelToken.leer()).toBeNull();
        expect(nativo.get).not.toHaveBeenCalled();
    });

    it('guardar lo pasa al plugin y, si el plugin falla, falla: nunca lo deja en Preferences', async () => {
        await almacenNativoDelToken.guardar('7|xyz');
        expect(nativo.guardar).toHaveBeenCalledWith({ token: '7|xyz' });

        nativo.guardar.mockRejectedValueOnce(new Error('sin_almacen_seguro'));
        await expect(almacenNativoDelToken.guardar('7|xyz')).rejects.toThrow();
        expect(nativo.set).not.toHaveBeenCalled();
    });

    it('borrar borra el cifrado y también el claro heredado; si el plugin no pudo borrar, lo informa', async () => {
        await almacenNativoDelToken.borrar();
        expect(nativo.borrar).toHaveBeenCalledTimes(1);
        expect(nativo.remove).toHaveBeenCalledWith({ key: 'terreno.token' });

        nativo.borrar.mockRejectedValueOnce(new Error('sin_borrado'));
        await expect(almacenNativoDelToken.borrar()).rejects.toThrow('No se pudo borrar la sesión del teléfono.');
        // El claro heredado se borró igual.
        expect(nativo.remove).toHaveBeenCalledTimes(2);
    });
});
```

Caso nuevo en `borrado-al-salir.test.ts`, con el almacén NATIVO de verdad (`token-seguro.ts`) y sólo el plugin
`TokenSeguro` doble. Cambios en ese archivo (aditivos; ningún caso existente cambia):
1. En `registro` (`vi.hoisted`, línea ~26) agregar `tokenSeguro: null as string | null,`.
2. En el `vi.mock('@capacitor/core', ...)` (línea ~42) agregar, junto a `doble`, el doble del plugin:
   ```ts
   const tokenSeguro = {
       leer: async () => (registro.tokenSeguro === null ? {} : { token: registro.tokenSeguro }),
       guardar: async ({ token }: { token: string }) => { registro.tokenSeguro = token; },
       borrar: async () => { registro.llamadas.push('TokenSeguro.borrar'); registro.tokenSeguro = null; },
   };
   ```
   y en `registerPlugin`: `nombre === 'RastroNativo' ? doble : nombre === 'TokenSeguro' ? tokenSeguro : real.registerPlugin(...)`.
3. Agregar `fijarAlmacenDelToken` a la desestructuración del `await import('./api.js')` (línea ~203) y
   `const { almacenNativoDelToken } = await import('./token-seguro');` debajo.
4. Al final del archivo:

```ts
describe('salir() con el token en el almacén cifrado del APK', () => {
    it('borra el token del plugin TokenSeguro y el claro heredado, después de detener el GPS y olvidar la cola', async () => {
        fijarAlmacenDelToken(almacenNativoDelToken);

        try {
            await guardarToken('token-cifrado-del-turno');
            expect(registro.tokenSeguro).toBe('token-cifrado-del-turno');
            // Un resto del APK 1.3.10 en Preferences (web: localStorage `CapacitorStorage.`).
            const almacen = ((globalThis as Record<string, unknown>).window as { localStorage: AlmacenDePrueba }).localStorage;
            almacen.setItem('CapacitorStorage.terreno.token', 'claro-viejo');

            servidorFalso();
            estadoDeUnTurnoUsado();
            registro.llamadas = [];

            await accionesDelTurno.salir();

            expect(registro.tokenSeguro).toBeNull();
            expect(await token()).toBeNull();
            expect(almacen.getItem('CapacitorStorage.terreno.token')).toBeNull();
            const borrado = registro.llamadas.indexOf('TokenSeguro.borrar');
            expect(borrado).toBeGreaterThan(-1);
            expect(registro.llamadas.indexOf('detenerGpsDeFondo')).toBeLessThan(borrado);
            expect(registro.llamadas.indexOf('olvidarCola')).toBeLessThan(borrado);
        } finally {
            fijarAlmacenDelToken(null);
        }
    });
});
```

(`guardarToken` ya está en la desestructuración existente. Si `detenerGpsDeFondo` u `olvidarCola` no aparecen en
`registro.llamadas` durante `salir()`, el constructor lee `turno.ts:4480-4560` y lo reporta en `bloqueo.md`: no relaja
el orden.)

Verificación:
- rojo: `bash .../verificar.sh seg-token-keystore 3 --rojo '~/bin/carga-segura seg-token-vitest -- bash -c "cd /home/cesar/ai-worktrees/seg-token-keystore && npx vitest run resources/app-terreno/api-almacen-del-token.test.ts resources/app-terreno/token-seguro.test.ts resources/app-terreno/token-seguro-candado.test.ts"'`
- verde:
  `bash .../verificar.sh seg-token-keystore 3 '~/bin/carga-segura seg-token-vitest -- bash -c "cd /home/cesar/ai-worktrees/seg-token-keystore && npx vitest run resources/app-terreno/api-almacen-del-token.test.ts resources/app-terreno/token-seguro.test.ts resources/app-terreno/token-seguro-candado.test.ts resources/app-terreno/borrado-al-salir.test.ts resources/app-terreno/api-segundo-factor.test.ts resources/app-terreno/rastro-nativo-candado.test.ts"'` → 0
  y `bash .../verificar.sh seg-token-keystore 3 '~/bin/carga-segura seg-token-tsc -- bash -c "cd /home/cesar/ai-worktrees/seg-token-keystore && npx tsc --noEmit"'` → 0.

Criterios de aceptación: los tests nuevos en verde; los existentes de `borrado-al-salir.test.ts` y
`api-segundo-factor.test.ts` siguen verdes sin tocarlos; `tsc --noEmit` 0.

## Tarea 4 — CHANGELOG y verificación final

Archivo: `CHANGELOG.md`, sección `## [Sin publicar]` → `### Seguridad` (crearla si no existe, debajo de `### Agregado`
o la que corresponda por el orden del archivo). Entrada de 2-4 líneas: «App de terreno 1.3.11: el token de sesión deja
de guardarse en claro (Preferences/SharedPreferences) y se guarda cifrado con AES-GCM y una clave no exportable del
Android Keystore (plugin propio `TokenSeguro`). Al primer arranque se migra el token existente y se borra el claro;
si la clave del Keystore se pierde (restablecimiento de seguridad del teléfono), la app pide volver a ingresar. **Al
desplegar:** nada en el servidor; requiere publicar el APK. Probar en teléfono real: `./gradlew :app:connectedDebugAndroidTest`
y la actualización desde 1.3.10 con sesión abierta.»

Verificación final (todas con `verificar.sh seg-token-keystore final`):
1. `'<GRADLE_JVM>'` → 0
2. `'~/bin/carga-segura seg-token-vitest -- bash -c "cd /home/cesar/ai-worktrees/seg-token-keystore && npx vitest run resources/app-terreno"'` → 0 (toda la app de terreno: el almacén por defecto no debe romper ninguna prueba existente)
3. `'~/bin/carga-segura seg-token-tsc -- bash -c "cd /home/cesar/ai-worktrees/seg-token-keystore && npx tsc --noEmit"'` → 0
4. `'red-team-fuzzer /home/cesar/ai-worktrees/seg-token-keystore'` y
   `'universal-pattern-detector --with-semgrep /home/cesar/ai-worktrees/seg-token-keystore'` (salida 1 = hallazgo
   alto en el diff: se corrige; hallazgos preexistentes fuera del diff se anotan, no se corrigen).
5. `git status --short` limpio salvo archivos sin seguimiento generados por `cap sync`/build (no commitearlos).

## Respuesta a la crítica de Codex (2026-11-28)

Aceptadas e incorporadas: (2) `borrar()` informa con `boolean` y el plugin/JS rechazan con mensaje fijo; (3) `leer()`
envuelve todo; (4) sin borrar el claro no se da por migrada; (6) el caso de `borrado-al-salir` usa
`almacenNativoDelToken` real con el plugin doble y afirma el orden con `detenerGpsDeFondo`; (8) `ValorEnPreferencias`
especificado completo con `commit()`.
No incorporadas, con el porqué:
- (1) `loggingBehavior: "none"`: el volcado de argumentos del puente ocurre SÓLO en APK de depuración
  (`Bridge.java:832-842` con `loggingBehavior` por defecto `debug`); el release no registra. Apagarlo ciega el control
  de `tools/e2e-android/verificar-r8.sh --logcat` sobre las llamadas a plugins en el APK de depuración del E2E. Se
  reporta como pendiente a decidir por César (ver Fuera de alcance).
- (5) Petición HTTP del rastro en vuelo durante `salir()`: comportamiento preexistente e independiente de dónde se
  guarda el token (el bearer ya leído es el mismo que se revoca al salir); cambiar el ciclo de vida de `CanalDelRastro`
  es otro carril.
- (7) Prueba del plugin a través del puente: `TokenSeguroPlugin` es un adaptador de tres líneas por método sobre
  `TokenSeguro`, que sí tiene prueba instrumentada; el puente se valida en el teléfono real (manual) y R8 lo cubre
  `verificar-r8.sh`.
- (9) Bloquear la vuelta a Preferences en runtime: `fijarAlmacenDelToken` tiene un único llamador en producción
  (`ui/main.tsx`, dentro de `if (esNativo())`), protegido por el candado de orden; `null` sólo se usa en pruebas.

## Fuera de alcance

- Subir `versionCode`/`versionName` del APK y publicarlo en el catálogo (lo hace el release).
- `loggingBehavior` de Capacitor (logcat de argumentos del puente sólo en APK de depuración; preexistente con
  `Preferences.set`). Se reporta como pendiente, no se cambia `capacitor.config.json`.
- El token del catálogo (`TokenDelCatalogo`) y el identificador de instalación: ya cifrados.
- Otros valores de Preferences (`terreno.reverb`, `terreno.usuario-id`, cola, servidor): no son credenciales de sesión;
  `terreno.reverb` podría revisarse en otro carril.
- Exigir autenticación de usuario o StrongBox para la clave: el servicio del rastro lee el token con la pantalla
  apagada cada pocos segundos.
- Cambios del servidor (revocación, rotación de tokens Sanctum).
- Correr los tests instrumentados (`connectedDebugAndroidTest`): requiere teléfono o emulador; manual.

PLAN_LISTO
