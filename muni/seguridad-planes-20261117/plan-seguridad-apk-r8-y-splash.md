# Plan

Activar R8 (`minifyEnabled true` + `shrinkResources true`) en el APK de terreno con reglas mínimas y comprobables, pasar el splash a WebP, y probar el APK minificado en el emulador del CI y en un teléfono real antes de etiquetar, sin romper la app de la flota.

## Diagnóstico

Estado actual (rama `feature/claude-apk-r8-y-splash-20261119` desde `develop` en `f9ff646a`):

- `android/app/build.gradle:52-54`: `release { minifyEnabled false; proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro' }`. Sin R8 y sin `shrinkResources`. `debug` (`:48-51`) solo fija `manifestPlaceholders`.
- `android/app/proguard-rules.pro`: la plantilla comentada de Capacitor, sin una sola regla activa.
- `android/variables.gradle:85`: `minSdkVersion = 24` (WebP con y sin pérdida se lee desde la API 18). AGP `8.13.0` (`android/build.gradle:109`); Capacitor Android `8.5.2`.
- `android/gradle.properties:12`: `org.gradle.jvmargs=-Xmx1536m`. R8 corre dentro del proceso de Gradle (AGP 8) sobre ~13 MB de dex: 1,5 GB es poco y puede morir por OutOfMemoryError.
- **Medido sobre la release publicada v1.3.7** (`terreno-graneros-1.3.7.apk`, 8 050 967 B, sha256 verificado): dex 4 855 047 B comprimido (12 965 252 B sin comprimir; 10 544 clases definidas según `apkanalyzer dex packages --defined-only`; androidx 3,5 MB, com.google.android.material 1,04 MB, kotlin 0,95 MB, androidx.constraintlayout 0,69 MB); `res/` 1 236 326 B; `resources.arsc` 1 298 344 B (sin comprimir); marcador del dex `~~D8{"compilation-mode":"release",...}` (D8, no R8). Los 11 `splash` ocupan **545 536 B** en el APK (aapt2 los recomprime; en el repo pesan 1 626 487 B).
- Splash: 11 PNG RGB **de 16 bits por canal** en `android/app/src/main/res/drawable{,-land-*,-port-*}/splash.png` (de 40 KB a 307 KB). Se declaran en `values/styles.xml:19-21` (`AppTheme.NoActionBarLaunch`, padre `Theme.SplashScreen`, `android:background=@drawable/splash`), que usa `MainActivity` en `AndroidManifest.xml:38`. Los genera `tools/iconos-terreno/generar.sh:74-83` desde `escudo-graneros.png` (PNG rasterizado; el propio script dice en `:8-10` que NO se reconstruye el escudo en SVG porque no es fiel). Por eso WebP y no vector. `resources/app-terreno/icono-del-apk.test.ts:62` lee `drawable/splash.png`.
- Plugins y reglas que ya existen (no hay que reescribirlas):
  - `node_modules/@capacitor/android/capacitor/build.gradle:50`: `consumerProguardFiles 'proguard-rules.pro'`. Ese archivo conserva `@CapacitorPlugin public class *` con sus `@PluginMethod/@PermissionCallback/@ActivityCallback/@Permission` y `-keep public class * extends com.getcapacitor.Plugin { *; }`. Eso cubre los cuatro plugins propios (`ActualizadorPlugin`, `GrabacionDeAudioPlugin`, `PreparacionPlugin`, `UbicacionDeFondoPlugin`: todos `public class … extends Plugin`) y los de npm. Los `@PermissionCallback` propios son `private` (`GrabacionDeAudioPlugin.java:102`, `UbicacionDeFondoPlugin.java:65`, `PreparacionPlugin.java:70`) y quedan cubiertos por `{ *; }`.
  - `proguard-android.txt` de AGP 8.13 (leído del jar `gradle-8.13.0.jar`, `proguard-common.txt`): `-keepattributes RuntimeVisibleAnnotations,…`, `@JavascriptInterface <methods>` (el `MessageHandler` del puente), enums, `Parcelable.CREATOR`; y `-dontoptimize`.
  - Componentes del manifiesto (`ServicioDeGrabacion`, el servicio de background-geolocation, los receptores de local-notifications, el `FileProvider`): los conserva AAPT2.
  - Gson 2.13.2 (lo resuelve Gradle entre el 2.10.1 de camera y el 2.13.2 de geolocation) trae `META-INF/proguard/gson.pro`.
  - **Sin reglas propias**: `io.ionic.libs:ioncamera-android:1.0.2` e `iongeolocation-android:2.2.0` (AAR sin `proguard.txt`). `ioncamera` usa Gson en 5 modelos (`io/ionic/libs/ioncameralib/model/IONCAMR{CameraParameters,EditParameters,MediaMetadata,MediaResult,VideoParameters}`).
  - Recursos por nombre (`getIdentifier`): background-geolocation busca `string/capacitor_background_geolocation_notification_icon` con respaldo `mipmap/ic_launcher` (referenciado por el manifiesto: se conserva); local-notifications busca `smallIcon` de la configuración (no está en `capacitor.config.json`: usa `ic_dialog_info` del sistema). `shrinkResources` en modo seguro no rompe nada de eso.
- Documentación oficial de Capacitor: busqué en la web y **no hay una página de capacitorjs.com con reglas de R8**; lo que hay son blogs de terceros (capgo.app) y un issue viejo de ionic-team/capacitor sobre las reglas que faltaban en npm. Las reglas de este plan salen de lo que publican los paquetes instalados (leído arriba), no de esos blogs.
- CI: el job «E2E del APK en emulador Android» (`.github/workflows/ci.yml:1028`) compila `assembleDebug` (`:1222`) y lo instala (`tools/e2e-android/correr.sh:6`, `app-debug.apk`). **Hoy ese job nunca vería R8**: `minifyEnabled` sólo cambiaría `release`. `apk.yml:205` compila la release firmada y `:214` la variante «prueba» (debug). Ninguno comprueba que el APK pasó por R8 ni que los plugins sobrevivieron. El E2E (`e2e/android/terreno-apk.spec.ts:281-385`) cubre arranque, ingreso, Preferences, Network, cola sin señal y salir; la foto está en `test.fixme` (`:347`); no toca grabación, actualizador, GPS de fondo ni el identificador de instalación.
- Riesgo de flota: no hay staging y un APK no tiene interruptor (el código va dentro del teléfono). R8 se decide al compilar: **no puede nacer detrás de Pennant**. Vuelta atrás = una release NUEVA con `versionCode` mayor (Android rechaza instalar un `versionCode` menor encima: reinstalar la v anterior obliga a desinstalar y perder sesión y cola).

Qué falta: R8 en release con las reglas mínimas, un modo minificado opcional del debug para que el emulador y la variante «prueba» prueben lo mismo que la release, un verificador del APK compilado, un caso del E2E que ejercite la reflexión de Capacitor, el splash en WebP, y el procedimiento escrito de prueba en teléfono antes de etiquetar.

Estimación de tamaño:
- **Splash (medido)**: prototipo generado desde la fuente con el mismo `convert` del repo, WebP con pérdida calidad 90: 11 archivos, 95 782 B (PSNR 44 dB contra el PNG actual; comparación visual sin diferencias). Ahorro ≈ **450 KB** del APK (545 536 → ~96 000; aapt2 no recomprime WebP).
- **R8 + shrinkResources (SUPUESTO, no medido)**: no compilo con Gradle aquí y no encontré una cifra oficial. Supuesto: dex −40 a −60 % (−2 a −3 MB, por material, constraintlayout y kotlin sin usar) y `resources.arsc`+`res` −20 a −40 % (−0,5 a −1 MB). APK total estimado **4 a 5,5 MB** frente a 8,05 MB. El plan deja el tamaño en el resumen de cada corrida de `apk.yml` para medirlo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es configuración de compilación, un script de verificación y pruebas; no hay jerarquía ni variación de comportamiento que modelar.

## Tarea 1

**R8 en release y minificado opcional en debug, con las reglas mínimas.**

Cambios:

1. `android/app/build.gradle`:
   - Tras `def terrenoTlsCi = …` (línea 14) agregar:
     ```groovy
     // `-PterrenoMinificar`: el APK de depuración pasa por R8 con las MISMAS reglas que la
     // release. Lo piden el E2E del emulador (ci.yml) y la variante «prueba» (apk.yml),
     // para que lo que se prueba antes de etiquetar sea lo que R8 deja.
     def terrenoMinificar = project.hasProperty('terrenoMinificar')
     ```
   - En `buildTypes.debug`, **después** de `manifestPlaceholders = …` (el candado `tests/js/release-sin-red-de-ci.test.js` corta el bloque en la primera `}`, así que `manifestPlaceholders` tiene que seguir antes del `if`):
     ```groovy
             if (terrenoMinificar) {
                 minifyEnabled true
                 shrinkResources true
                 proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
             }
     ```
   - En `buildTypes.release`: `minifyEnabled true` y una línea `shrinkResources true`; `proguardFiles` sigue con `proguard-android.txt` (con `-dontoptimize`: primer paso que achica y ofusca sin reescribir código; el `-optimize` queda fuera de alcance).
   - El nombre `terrenoMinificar` no contiene «release»: el guardián de `gradle.taskGraph.whenReady` (`:64-68`) no cambia.
2. `android/app/proguard-rules.pro`: reemplazar la plantilla por:
   ```
   # Reglas propias de la app de terreno (R8, `minifyEnabled true` en release).
   #
   # Lo que NO va acá porque ya llega solo:
   #  - Plugins de Capacitor (los de npm y los propios de cl.graneros.seguridad.terreno):
   #    @capacitor/android publica `consumerProguardFiles 'proguard-rules.pro'`, que
   #    conserva toda clase que extiende com.getcapacitor.Plugin con sus miembros y los
   #    métodos @PluginMethod/@PermissionCallback/@ActivityCallback.
   #  - @JavascriptInterface, enums, Parcelable y las anotaciones en tiempo de
   #    ejecución: proguard-android.txt de AGP.
   #  - Actividades, servicios y receptores del manifiesto: los conserva AAPT2.
   #  - Gson >= 2.11 trae sus reglas en META-INF/proguard/gson.pro.
   #
   # Si algo se rompe en un teléfono, NO se arregla con `-keep class ** { *; }`:
   # se agrega la regla mínima del paquete que falló y su caso en el E2E.

   # @capacitor/camera serializa sus parámetros con Gson a través de
   # io.ionic.libs:ioncamera-android, que NO publica reglas de R8. Sus modelos usan
   # @SerializedName (los cubre gson.pro), pero se conservan enteros por si alguno
   # se lee por reflexión sin anotar: son cinco clases chicas.
   -keep class io.ionic.libs.ioncameralib.model.** { *; }

   # Trazas legibles: el número de línea se conserva y el nombre del archivo se
   # reemplaza; con el mapping.txt de la release (adjunto a ella) se recupera el
   # original con `retrace`.
   -keepattributes SourceFile,LineNumberTable
   -renamesourcefileattribute SourceFile
   ```
3. `android/gradle.properties:12`: `org.gradle.jvmargs=-Xmx3072m -Dfile.encoding=UTF-8` (con un comentario: R8 corre en el proceso de Gradle).

Reglas: NO tocar `capacitor.build.gradle` ni `capacitor.settings.gradle` (los regenera `cap sync`). NO agregar `-dontobfuscate`, `-dontshrink` ni `-keep class **`. NO compilar con Gradle en local (memoria justa): la prueba de compilación es el CI (Tarea final).

Test de aceptación (archivo nuevo `tests/js/apk-minificado.test.js`; las Tareas 2 y 3 le agregan casos):

```js
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';
import { join } from 'node:path';
import test from 'node:test';

/**
 * El APK de los teléfonos pasa por R8 (minifyEnabled + shrinkResources) y R8 no
 * puede llevarse lo que Capacitor busca por reflexión en los plugins propios.
 * Este candado mira la configuración; `verificar-r8.sh` (apk.yml y el job del
 * emulador) mira el APK ya compilado, y el E2E del emulador lo ejecuta.
 */
const raiz = new URL('../../', import.meta.url).pathname;
const leer = (ruta) => readFileSync(join(raiz, ruta), 'utf8');

function bloque(gradle, nombre) {
    const tipos = gradle.slice(gradle.indexOf('buildTypes {'));
    const inicio = tipos.search(new RegExp(`\\b${nombre}\\s*\\{`));
    assert.notEqual(inicio, -1, `no hay bloque ${nombre}`);
    let profundidad = 0;
    for (let i = tipos.indexOf('{', inicio); i < tipos.length; i += 1) {
        if (tipos[i] === '{') profundidad += 1;
        if (tipos[i] === '}' && --profundidad === 0) return tipos.slice(inicio, i + 1);
    }
    throw new Error(`bloque ${nombre} sin cerrar`);
}

test('la release minifica y reduce recursos con las reglas del repo', () => {
    const release = bloque(leer('android/app/build.gradle'), 'release');

    assert.match(release, /minifyEnabled true/);
    assert.match(release, /shrinkResources true/);
    // proguard-android.txt (con -dontoptimize) y no el «-optimize»: el primer paso
    // achica y ofusca sin reescribir código, y es lo mismo que prueba el emulador.
    assert.match(release, /getDefaultProguardFile\('proguard-android\.txt'\), 'proguard-rules\.pro'/);
});

test('debug minifica sólo si se pide (-PterrenoMinificar), con las MISMAS reglas que la release', () => {
    const gradle = leer('android/app/build.gradle');
    const debug = bloque(gradle, 'debug');

    assert.match(gradle, /def terrenoMinificar = project\.hasProperty\('terrenoMinificar'\)/);
    assert.match(debug, /if \(terrenoMinificar\) \{[^}]*minifyEnabled true[^}]*shrinkResources true[^}]*getDefaultProguardFile\('proguard-android\.txt'\), 'proguard-rules\.pro'/);
});

test('Gradle tiene memoria para R8 (con 1,5 GB el daemon puede morir por OutOfMemoryError)', () => {
    const xmx = Number(leer('android/gradle.properties').match(/^org\.gradle\.jvmargs=.*-Xmx(\d+)m/m)?.[1] ?? 0);

    assert.ok(xmx >= 3072, `-Xmx${xmx}m`);
});

test('proguard-rules.pro conserva los modelos Gson de la cámara y la información para leer un fallo', () => {
    const reglas = leer('android/app/proguard-rules.pro');

    assert.match(reglas, /-keep class io\.ionic\.libs\.ioncameralib\.model\.\*\* \{ \*; \}/);
    assert.match(reglas, /-keepattributes SourceFile,LineNumberTable/);
    assert.match(reglas, /-renamesourcefileattribute SourceFile/);
    // Nada de un «-keep class ** { *; }» ni de -dontobfuscate/-dontshrink que anule R8 en silencio.
    assert.doesNotMatch(reglas, /^\s*-keep class \*\*/m);
    assert.doesNotMatch(reglas, /^\s*-dont(obfuscate|shrink)/m);
});
```

Los candados existentes `tests/js/release-sin-red-de-ci.test.js` y `tests/js/build-gradle-versionado.test.js` deben seguir verdes sin tocarlos (comprobado en prototipo con estos mismos cambios: 24/24).

Verificación:
bash "$S/verificar.sh" apk-r8-y-splash 1 --rojo 'node --test tests/js/apk-minificado.test.js'
bash "$S/verificar.sh" apk-r8-y-splash 1 'node --test tests/js/apk-minificado.test.js tests/js/release-sin-red-de-ci.test.js tests/js/build-gradle-versionado.test.js'

Commit: `build(terreno): el APK de release pasa por R8 y reduce recursos, con reglas mínimas`

## Tarea 2

**Verificador del APK compilado y los workflows que lo usan.**

1. Script nuevo `tools/e2e-android/verificar-r8.sh` (ejecutable, `chmod +x`), exactamente:

```bash
#!/usr/bin/env bash
# Comprueba, sobre el APK YA COMPILADO, que pasó por R8 y que R8 no se llevó ni
# renombró lo que Capacitor busca por reflexión en los plugins PROPIOS: la clase
# de cada `@CapacitorPlugin` y cada método `@PluginMethod`, `@PermissionCallback`
# o `@ActivityCallback` con su nombre original. Si R8 los renombrara, la app
# arranca igual y el plugin falla recién cuando el patrullero toca el botón.
#
#   tools/e2e-android/verificar-r8.sh [--depuracion] <apk> [apkanalyzer] [carpeta-java]
#
# La lista de plugins y métodos sale del código fuente (por omisión
# android/app/src/main/java), no de una lista escrita a mano: un plugin nuevo
# queda cubierto sin tocar este script.
#
# Modo release (por omisión): exige el marcador de R8 en modo «release».
# `--depuracion`: el APK de depuración minificado del E2E y de la variante
# «prueba» (`-PterrenoMinificar`); exige el marcador de R8 en cualquier modo.
#
# Sale 0 si está bien y 1 si encuentra algo. Lo corren apk.yml (release y prueba)
# y el job del emulador de ci.yml.
set -euo pipefail

modo=release
if [ "${1:-}" = "--depuracion" ]; then
  modo=debug
  shift
fi

apk="${1:?uso: verificar-r8.sh [--depuracion] <apk> [apkanalyzer] [carpeta-java]}"
apkanalyzer="${2:-}"
if [ -z "$apkanalyzer" ]; then
  # setup-android y la imagen del Xeon lo dejan en el PATH; si no, el de cmdline-tools.
  apkanalyzer="$(command -v apkanalyzer || find "${ANDROID_HOME:-/nonexistent}/cmdline-tools" -path '*/bin/apkanalyzer' 2>/dev/null | sort -V | tail -1 || true)"
  [ -n "$apkanalyzer" ] || { echo "::error::No encuentro apkanalyzer (cmdline-tools del SDK)."; exit 1; }
fi
RAIZ="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
java="${3:-$RAIZ/android/app/src/main/java}"
fallos=0

# 1. Pasó por R8. D8 (sin minificar) deja «~~D8{…}» en el dex; R8 deja «~~R8{…}»
#    con el modo de compilación.
marcadores="$(unzip -Z1 "$apk" | grep -E '^classes[0-9]*\.dex$' | while read -r dex; do unzip -p "$apk" "$dex" | grep -ao '~~R8{[^}]*}' || true; done)"
if [ -z "$marcadores" ]; then
  echo "::error::El APK no pasó por R8 (no hay marcador ~~R8 en el dex): minifyEnabled no se aplicó."
  fallos=1
elif [ "$modo" = release ] && ! grep -q '"compilation-mode":"release"' <<<"$marcadores"; then
  # En depuración no se exige el modo: con `debuggable` AGP puede pedirle a R8 el
  # modo «debug», y lo que importa ahí es que R8 haya pasado.
  echo "::error::La release no la compiló R8 en modo release: $(head -1 <<<"$marcadores")"
  fallos=1
fi

# 2. Lo que Capacitor busca por reflexión, con su nombre original.
definido="$("$apkanalyzer" dex packages --defined-only "$apk")"
plugins=0
while IFS= read -r -d '' fuente; do
  grep -q '@CapacitorPlugin' "$fuente" || continue
  paquete="$(sed -nE 's/^package ([a-zA-Z0-9_.]+);.*/\1/p' "$fuente" | head -1)"
  clase="$paquete.$(basename "$fuente" .java)"
  plugins=$((plugins + 1))

  if ! awk -v c="$clase" '$1 == "C" && $NF == c { hay = 1 } END { exit !hay }' <<<"$definido"; then
    echo "::error::R8 quitó o renombró el plugin $clase."
    fallos=1
    continue
  fi

  # El nombre del método va en la primera línea con «void nombre(» después de la anotación.
  metodos="$(awk '/@(PluginMethod|PermissionCallback|ActivityCallback)/ { buscar = 1; next }
                  buscar && match($0, /void [a-zA-Z0-9_]+\(/) { print substr($0, RSTART + 5, RLENGTH - 6); buscar = 0 }' "$fuente")"
  for metodo in $metodos; do
    if ! awk -v c="$clase" -v m="$metodo" '$1 == "M" && index($0, c " void " m "(") { hay = 1 } END { exit !hay }' <<<"$definido"; then
      echo "::error::R8 quitó o renombró $clase.$metodo (Capacitor lo busca por su nombre)."
      fallos=1
    fi
  done
done < <(find "$java" -name '*.java' -print0)

if [ "$plugins" -eq 0 ]; then
  echo "::error::No encontré ningún @CapacitorPlugin en $java: el verificador no estaría mirando nada."
  fallos=1
fi

if [ "$fallos" -eq 0 ]; then
  echo "R8 ($modo) aplicado; $plugins plugins propios conservan clase y métodos."
fi
exit "$fallos"
```

(El formato de `apkanalyzer dex packages --defined-only` —`C d …<TAB>clase` y `M d …<TAB>clase void metodo(args)`— y el marcador `~~D8{…}` los comprobé sobre la release real v1.3.7: el script la rechaza por «no pasó por R8», que es correcto. `shellcheck` limpio.)

2. `.github/workflows/ci.yml`, job `e2e-android`:
   - `:1222`: `cd android && ./gradlew assembleDebug --no-daemon -PterrenoMinificar -PterrenoTlsCi="$RUNNER_TEMP/pki/android"` (una sola línea; el candado de `release-sin-red-de-ci.test.js` exige que sea la única que compila con la CA).
   - Paso nuevo justo después de «Control positivo, el verificador detecta la CA de CI»:
     ```yaml
           - name: El APK del E2E pasó por R8 y conserva los plugins propios
             run: |
               set -u
               APK="$(find android/app/build/outputs/apk/debug -name '*.apk' | head -1)"
               tools/e2e-android/verificar-r8.sh --depuracion "$APK"
     ```
   - Actualizar el comentario de `:1210-1216` para decir que el APK del emulador va minificado con las reglas de la release.
3. `.github/workflows/apk.yml`:
   - `:214`: `./gradlew assembleDebug --no-daemon -PterrenoMinificar \` (la variante «prueba», la que se instala en el teléfono de prueba, va minificada).
   - En «Verificar que la release no lleva la red de CI», tras `verificar-release-limpio.sh "$APK" …`: `tools/e2e-android/verificar-r8.sh "$APK"` y `echo "Tamaño del APK de release: $(stat -c%s "$APK") bytes" >> "$GITHUB_STEP_SUMMARY"`.
   - Paso nuevo «Guardar el mapa de R8 junto al APK» (`if: env.VARIANTE == 'release'`), antes de «Guardar el APK firmado en la caché»: `cp android/app/build/outputs/mapping/release/mapping.txt "dist/terreno-graneros-${VERSION_NAME}-mapping.txt"`.
   - En «Verificar que el APK de prueba no lleva la CA de CI», tras su verificador: `tools/e2e-android/verificar-r8.sh --depuracion "$APK"` y `echo "Tamaño del APK de prueba: $(stat -c%s "$APK") bytes" >> "$GITHUB_STEP_SUMMARY"`.
   - `publicar-release` → «Adjuntar a la release», `files:` agrega `dist/*-mapping.txt`. El paso «Verificar el APK recuperado» no cambia (cuenta sólo `*.apk` y `*.sha256`).

Test de aceptación: en `tests/js/apk-minificado.test.js` reemplazar los imports por

```js
import assert from 'node:assert/strict';
import { execFileSync, spawnSync } from 'node:child_process';
import { chmodSync, mkdirSync, mkdtempSync, readdirSync, readFileSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import test from 'node:test';
```

y agregar al final:

```js
test('el E2E del emulador y la variante prueba compilan el APK minificado y lo verifican', () => {
    const ci = leer('.github/workflows/ci.yml');
    const apk = leer('.github/workflows/apk.yml');

    assert.match(ci, /gradlew assembleDebug --no-daemon -PterrenoMinificar -PterrenoTlsCi=/);
    assert.match(ci, /tools\/e2e-android\/verificar-r8\.sh --depuracion/);
    assert.match(apk, /gradlew assembleDebug --no-daemon -PterrenoMinificar\b/);
    assert.match(apk, /tools\/e2e-android\/verificar-r8\.sh --depuracion/);
    assert.match(apk, /tools\/e2e-android\/verificar-r8\.sh "\$APK"/);
    // El mapa de R8 viaja con la release: sin él un fallo del teléfono no se puede leer.
    assert.match(apk, /outputs\/mapping\/release\/mapping\.txt/);
    assert.match(apk, /dist\/\*-mapping\.txt/, 'el mapa se adjunta a la release');
    // El tamaño queda a la vista en cada corrida: la reducción se mide, no se supone.
    assert.match(apk, /Tamaño del APK de release: .*GITHUB_STEP_SUMMARY/);
});

/** Un APK de mentira: un dex con el marcador pedido y un apkanalyzer que imprime el formato real. */
function verificar({ modo, marcador, definido, java }) {
    const dir = mkdtempSync(join(tmpdir(), 'verificar-r8-'));
    mkdirSync(join(dir, 'zip'));
    writeFileSync(join(dir, 'zip', 'classes.dex'), `dex\n035\0${marcador}\0`);
    const apk = join(dir, 'a.apk');
    execFileSync('zip', ['-q', apk, 'classes.dex'], { cwd: join(dir, 'zip') });
    writeFileSync(join(dir, 'definido.txt'), definido);
    const analizador = join(dir, 'apkanalyzer');
    writeFileSync(analizador, `#!/usr/bin/env bash\ncat "${dir}/definido.txt"\n`);
    chmodSync(analizador, 0o755);
    const carpeta = join(dir, 'java', 'cl', 'x');
    mkdirSync(carpeta, { recursive: true });
    for (const [nombre, fuente] of Object.entries(java)) writeFileSync(join(carpeta, `${nombre}.java`), fuente);
    const args = [...(modo ? [modo] : []), apk, analizador, join(dir, 'java')];
    return spawnSync(join(raiz, 'tools/e2e-android/verificar-r8.sh'), args, { encoding: 'utf8' });
}

const PLUGIN = `package cl.x;
@CapacitorPlugin(name = "Demo", permissions = { @Permission(alias = "a", strings = {}) })
public class DemoPlugin extends Plugin {
    @PluginMethod
    public void info(PluginCall llamada) { }

    @PluginMethod(returnType = PluginMethod.RETURN_CALLBACK)
    public void vigilar(PluginCall llamada) { }

    @PermissionCallback
    private void trasElPermiso(PluginCall llamada) { }

    private void ayudante() { }
}
`;
const R8_RELEASE = '~~R8{"backend":"dex","compilation-mode":"release","min-api":24}';
const R8_DEBUG = '~~R8{"backend":"dex","compilation-mode":"debug","min-api":24}';
const D8 = '~~D8{"backend":"dex","compilation-mode":"release","min-api":24}';
const CLASE = 'C d 3\t3\t500\tcl.x.DemoPlugin\n';
const METODO = (m) => `M d 1\t1\t40\tcl.x.DemoPlugin void ${m}(com.getcapacitor.PluginCall)\n`;
const COMPLETO = CLASE + METODO('info') + METODO('vigilar') + METODO('trasElPermiso');

test('verificar-r8: un APK minificado que conserva clase y métodos pasa', () => {
    const r = verificar({ marcador: R8_RELEASE, definido: COMPLETO, java: { DemoPlugin: PLUGIN } });
    assert.equal(r.status, 0, r.stdout + r.stderr);
    assert.equal(verificar({ modo: '--depuracion', marcador: R8_DEBUG, definido: COMPLETO, java: { DemoPlugin: PLUGIN } }).status, 0);
});

test('verificar-r8: un APK sin R8 (sólo D8) falla, aunque los plugins estén', () => {
    const r = verificar({ marcador: D8, definido: COMPLETO, java: { DemoPlugin: PLUGIN } });
    assert.equal(r.status, 1);
    assert.match(r.stdout, /no pasó por R8/);
});

test('verificar-r8: la release exige R8 en modo release; depuración acepta cualquier modo de R8', () => {
    assert.equal(verificar({ marcador: R8_DEBUG, definido: COMPLETO, java: { DemoPlugin: PLUGIN } }).status, 1);
    assert.equal(verificar({ modo: '--depuracion', marcador: R8_RELEASE, definido: COMPLETO, java: { DemoPlugin: PLUGIN } }).status, 0);
    assert.equal(verificar({ modo: '--depuracion', marcador: D8, definido: COMPLETO, java: { DemoPlugin: PLUGIN } }).status, 1);
});

test('verificar-r8: un plugin renombrado o un método perdido falla, y dice cuál', () => {
    const renombrado = verificar({ marcador: R8_RELEASE, definido: 'C d 3\t3\t500\tcl.x.a\n', java: { DemoPlugin: PLUGIN } });
    assert.equal(renombrado.status, 1);
    assert.match(renombrado.stdout, /cl\.x\.DemoPlugin/);

    for (const perdido of ['info', 'vigilar', 'trasElPermiso']) {
        const definido = CLASE + ['info', 'vigilar', 'trasElPermiso'].filter((m) => m !== perdido).map(METODO).join('');
        const r = verificar({ marcador: R8_RELEASE, definido, java: { DemoPlugin: PLUGIN } });
        assert.equal(r.status, 1, perdido);
        assert.match(r.stdout, new RegExp(`DemoPlugin\\.${perdido}\\b`), perdido);
    }
});

test('verificar-r8: un método sin anotación no se exige, y sin ningún plugin falla (no mira nada)', () => {
    assert.equal(verificar({ marcador: R8_RELEASE, definido: COMPLETO, java: { DemoPlugin: PLUGIN, Otra: 'package cl.x;\nclass Otra {}\n' } }).status, 0);
    const vacio = verificar({ marcador: R8_RELEASE, definido: COMPLETO, java: { Otra: 'package cl.x;\nclass Otra {}\n' } });
    assert.equal(vacio.status, 1);
    assert.match(vacio.stdout, /ningún @CapacitorPlugin/);
});
```

Verificación:
bash "$S/verificar.sh" apk-r8-y-splash 2 --rojo 'node --test tests/js/apk-minificado.test.js'
bash "$S/verificar.sh" apk-r8-y-splash 2 'node --test tests/js/apk-minificado.test.js tests/js/release-sin-red-de-ci.test.js && shellcheck tools/e2e-android/verificar-r8.sh'

Commit: `ci(terreno): el emulador y la variante prueba usan el APK minificado y se verifica que R8 conservó los plugins`

## Tarea 3

**El E2E del emulador ejercita la reflexión de Capacitor en el APK minificado.**

En `e2e/android/terreno-apk.spec.ts`, entre el test «arranca y muestra el ingreso sin errores de JavaScript» y «entra, recibe un incidente…» (los tests son seriales: va después del arranque y antes del ingreso), insertar:

```ts
/**
 * El APK de este job pasa por R8 (`-PterrenoMinificar`, las mismas reglas que la
 * release). Capacitor encuentra los plugins y sus métodos por reflexión: si R8 se
 * llevara o renombrara uno, la app arranca igual y el botón que lo usa falla recién
 * en el teléfono. `PluginHeaders` es lo que el puente nativo armó con esa
 * reflexión, así que acá se ve lo mismo que verá la app.
 */
const PLUGINS_PROPIOS: Record<string, string[]> = {
  Actualizador: ['abrirPermisoDeInstalacion', 'borrarDescargas', 'descargarEInstalar', 'guardarToken', 'info', 'instalacion', 'leerToken', 'olvidarToken'],
  GrabacionDeAudio: ['borrarTodo', 'borrarTramo', 'detener', 'detenerDictado', 'dictar', 'estado', 'iniciar', 'leerTramo', 'pedirPermiso', 'permiso', 'tramos'],
  Preparacion: ['abrir', 'pedirUbicacion', 'revisar'],
  UbicacionDeFondo: ['estado', 'pedir'],
};
const PLUGINS_DE_NPM = ['App', 'BackgroundGeolocation', 'Camera', 'Geolocation', 'Haptics', 'LocalNotifications', 'Network', 'Preferences', 'StatusBar'];

type Cabecera = { name: string; methods: { name: string }[] };
type PuenteNativo = {
  PluginHeaders?: Cabecera[];
  nativePromise: (plugin: string, metodo: string, opciones: object) => Promise<Record<string, unknown>>;
};

test('R8 no se llevó ningún plugin: el puente los ofrece con sus métodos y los propios responden', async () => {
  const cabeceras = await enLaVista((pagina) => pagina.evaluate(() => {
    const puente = (window as unknown as { Capacitor: PuenteNativo }).Capacitor;

    return (puente.PluginHeaders ?? []).map((c) => ({ nombre: c.name, metodos: c.methods.map((m) => m.name) }));
  }));
  const porNombre = new Map(cabeceras.map((c) => [c.nombre, c.metodos]));

  for (const [plugin, metodos] of Object.entries(PLUGINS_PROPIOS)) {
    expect(porNombre.get(plugin), `el puente no ofrece el plugin propio ${plugin}`).toEqual(expect.arrayContaining(metodos));
  }
  for (const plugin of PLUGINS_DE_NPM) {
    expect(porNombre.get(plugin)?.length ?? 0, `el puente no ofrece ${plugin} o lo ofrece sin métodos`).toBeGreaterThan(0);
  }

  // Y responden de verdad: métodos de sólo lectura, sin pedir permisos ni usar la red.
  const respuestas = await enLaVista((pagina) => pagina.evaluate(async () => {
    const puente = (window as unknown as { Capacitor: PuenteNativo }).Capacitor;
    const llamar = (plugin: string, metodo: string) => puente.nativePromise(plugin, metodo, {});

    return {
      info: await llamar('Actualizador', 'info'),
      instalacion: await llamar('Actualizador', 'instalacion'),
      grabacion: await llamar('GrabacionDeAudio', 'estado'),
      fondo: await llamar('UbicacionDeFondo', 'estado'),
      preparacion: await llamar('Preparacion', 'revisar'),
    };
  }));

  expect(typeof respuestas.info.sdk).toBe('number');
  // El identificador cifrado con el Keystore (IdentificadorDeInstalacion): la misma forma que valida api.js.
  expect(respuestas.instalacion.instalacion).toMatch(/^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/);
  expect(respuestas.grabacion.grabando).toBe(false);
  expect(typeof respuestas.fondo.estado).toBe('string');
  expect(typeof respuestas.preparacion.sdk).toBe('number');
});
```

Base comprobada: `JSExport.java:91` inyecta `window.Capacitor.PluginHeaders` con `name` y `methods[].name` armados por reflexión; `native-bridge.js:999` define `cap.nativePromise(plugin, metodo, opciones)` y resuelve con `result.data`; `Actualizador.info` responde `sdk` (`ActualizadorPlugin.java:98-104`), `instalacion` responde `instalacion` (`:158-166`), `GrabacionDeAudio.estado` responde `grabando` (`GrabacionDeAudioPlugin.java:107-116`), `UbicacionDeFondo.estado` responde `estado` (`UbicacionDeFondoPlugin.java:44-74`), `Preparacion.revisar` responde `sdk` (`PreparacionPlugin.java:53-128`). Ninguno pide permisos ni usa red. El identificador se genera igual al ingresar (`terreno-nativo.js:1140`), así que llamarlo antes no cambia el resto del spec. Nombres de plugins de npm leídos de sus `@CapacitorPlugin(name = …)`.

Candado de texto: agregar al final de `tests/js/apk-minificado.test.js` (impide que un plugin o método nuevo quede fuera del E2E):

```js
test('el E2E del emulador exige TODOS los plugins propios con TODOS sus @PluginMethod', () => {
    const spec = leer('e2e/android/terreno-apk.spec.ts');
    const bloqueSpec = spec.slice(spec.indexOf('const PLUGINS_PROPIOS'), spec.indexOf('};', spec.indexOf('const PLUGINS_PROPIOS')));
    const carpeta = 'android/app/src/main/java/cl/graneros/seguridad/terreno';
    const fuentes = readdirSync(join(raiz, carpeta)).filter((f) => f.endsWith('.java')).map((f) => leer(`${carpeta}/${f}`));
    const plugins = fuentes.filter((f) => f.includes('@CapacitorPlugin'));

    assert.ok(plugins.length >= 4, 'no encontré los plugins propios');
    assert.match(spec, /PluginHeaders/);
    for (const fuente of plugins) {
        const nombre = fuente.match(/@CapacitorPlugin\(\s*name\s*=\s*"(\w+)"/)?.[1];
        assert.ok(nombre, 'plugin sin nombre');
        assert.match(bloqueSpec, new RegExp(`\\b${nombre}: \\[`), `el E2E no revisa ${nombre}`);
        for (const [, metodo] of fuente.matchAll(/@PluginMethod[^\n]*\n\s*public void (\w+)\(/g)) {
            assert.match(bloqueSpec, new RegExp(`'${metodo}'`), `el E2E no revisa ${nombre}.${metodo}`);
        }
    }
});
```

(Prototipado: pasa con el spec de arriba y falla nombrando el método si se quita uno, p. ej. «el E2E no revisa GrabacionDeAudio.leerTramo». El spec tipa con `tsc --noEmit` de `e2e/` sin errores nuevos.)

El caso del emulador NO se puede correr en local (sin emulador); su prueba es el job del CI (Tarea final).

Verificación:
bash "$S/verificar.sh" apk-r8-y-splash 3 --rojo 'node --test tests/js/apk-minificado.test.js'
bash "$S/verificar.sh" apk-r8-y-splash 3 'node --test tests/js/apk-minificado.test.js && npm --prefix e2e ci --no-audit --no-fund && npm --prefix e2e run typecheck'

Commit: `test(terreno): el E2E del emulador comprueba que R8 conservó los plugins nativos y que responden`

## Tarea 4

**Splash en WebP.**

1. `tools/iconos-terreno/generar.sh`:
   - Línea 18 del encabezado: `#   - drawable*/splash.webp  el escudo centrado sobre blanco (WebP calidad 90).`
   - Reemplazar el bloque `:74-83` («Splash: …» hasta su `done`) por:
     ```bash
     # Splash: el escudo a 30 % del lado corto, sobre blanco, en WebP con pérdida
     # (calidad 90). Los PNG de 16 bits de la plantilla pesaban 1,6 MB; el WebP, menos
     # de 100 KB y a la vista igual (PSNR ~44 dB). minSdk 24 lee WebP sin problema.
     # Carpetas y medidas: las de la plantilla de Capacitor, para que Android elija
     # igual que antes.
     declare -A LIENZO=(
       [drawable]=480x320
       [drawable-land-mdpi]=480x320 [drawable-land-hdpi]=800x480 [drawable-land-xhdpi]=1280x720
       [drawable-land-xxhdpi]=1600x960 [drawable-land-xxxhdpi]=1920x1280
       [drawable-port-mdpi]=320x480 [drawable-port-hdpi]=480x800 [drawable-port-xhdpi]=720x1280
       [drawable-port-xxhdpi]=960x1600 [drawable-port-xxxhdpi]=1280x1920
     )
     for carpeta in "${!LIENZO[@]}"; do
       medidas=${LIENZO[$carpeta]}
       ancho=${medidas%x*}
       alto=${medidas#*x}
       corto=$(( ancho < alto ? ancho : alto ))
       mkdir -p "$RES/$carpeta"
       # Android no admite dos archivos con el mismo nombre de recurso (splash.png y splash.webp).
       rm -f "$RES/$carpeta/splash.png"
       convert -size "${ancho}x${alto}" xc:white \
         \( "$TMP/escudo.png" -filter Lanczos -resize "x$((corto * 30 / 100))" \) \
         -gravity center -compose Over -composite -alpha off -strip \
         -quality 90 -define webp:method=6 "$RES/$carpeta/splash.webp"
     done
     ```
2. Correr `tools/iconos-terreno/generar.sh` (ImageMagick 6 con WebP, instalado: `convert -list format` muestra `WEBP rw+`, libwebp 1.3.2). El script regenera también íconos y `resources/app-terreno/logo-graneros.png`: **devolver esos a HEAD** con `git restore --source=HEAD -- android/app/src/main/res/mipmap-* android/app/src/main/res/values/ic_launcher_background.xml resources/app-terreno/logo-graneros.png`, y comprobar con `git status --short` que sólo cambian los 11 `splash.png` (borrados), los 11 `splash.webp` (nuevos) y `generar.sh`. `values/styles.xml` NO cambia (`@drawable/splash` resuelve al WebP).
3. Commit con `git add -A android/app/src/main/res/drawable*` para que los borrados entren.

Test de aceptación: `resources/app-terreno/icono-del-apk.test.ts`
- Import: `import { existsSync, readFileSync, statSync } from 'node:fs';`
- En «no quedan los íconos ni el splash de la plantilla de Capacitor», la lista del `for` queda `['mipmap-xxxhdpi/ic_launcher.png', 'mipmap-xxxhdpi/ic_launcher_foreground.png']` con el comentario `// El splash ya no es PNG (ver «splash del APK»): basta con que la plantilla no vuelva.`
- Al final del archivo:

```ts
/** Ancho y alto de un WebP, leídos de su cabecera (VP8 con pérdida, VP8L sin pérdida o VP8X extendido). */
function medidasWebp(ruta: URL): { ancho: number; alto: number } {
    const webp = readFileSync(ruta);

    expect(webp.toString('ascii', 0, 4), 'RIFF').toBe('RIFF');
    expect(webp.toString('ascii', 8, 12), 'WEBP').toBe('WEBP');

    switch (webp.toString('ascii', 12, 16)) {
        case 'VP8 ':
            return { ancho: webp.readUInt16LE(26) & 0x3fff, alto: webp.readUInt16LE(28) & 0x3fff };
        case 'VP8L': {
            const bits = webp.readUInt32LE(21);

            return { ancho: (bits & 0x3fff) + 1, alto: ((bits >> 14) & 0x3fff) + 1 };
        }
        case 'VP8X':
            return { ancho: webp.readUIntLE(24, 3) + 1, alto: webp.readUIntLE(27, 3) + 1 };
        default:
            throw new Error(`WebP desconocido: ${ruta.pathname}`);
    }
}

describe('splash del APK', () => {
    // Las mismas carpetas y medidas que traía la plantilla de Capacitor: cambia el
    // formato, no lo que Android elige para cada pantalla.
    const LIENZOS: Record<string, [number, number]> = {
        drawable: [480, 320],
        'drawable-land-mdpi': [480, 320], 'drawable-land-hdpi': [800, 480], 'drawable-land-xhdpi': [1280, 720],
        'drawable-land-xxhdpi': [1600, 960], 'drawable-land-xxxhdpi': [1920, 1280],
        'drawable-port-mdpi': [320, 480], 'drawable-port-hdpi': [480, 800], 'drawable-port-xhdpi': [720, 1280],
        'drawable-port-xxhdpi': [960, 1600], 'drawable-port-xxxhdpi': [1280, 1920],
    };

    it('cada carpeta trae su splash en WebP, a la medida de siempre, y ya no en PNG', () => {
        for (const [carpeta, [ancho, alto]] of Object.entries(LIENZOS)) {
            expect(existsSync(new URL(`${carpeta}/splash.png`, RES)), `${carpeta}/splash.png sigue ahí`).toBe(false);
            expect(medidasWebp(new URL(`${carpeta}/splash.webp`, RES)), carpeta).toEqual({ ancho, alto });
        }
    });

    it('los once pesan menos de 200 KB en total (los PNG de 16 bits pesaban 1,6 MB)', () => {
        const total = Object.keys(LIENZOS).reduce((suma, carpeta) => suma + statSync(new URL(`${carpeta}/splash.webp`, RES)).size, 0);

        expect(total).toBeLessThan(200 * 1024);
    });

    it('el tema de arranque sigue apuntando a @drawable/splash', () => {
        expect(readFileSync(new URL('values/styles.xml', RES), 'utf8')).toMatch(/<item name="android:background">@drawable\/splash<\/item>/);
    });

    it('el generador escribe WebP: volver a correrlo no trae de vuelta los PNG', () => {
        const generar = readFileSync(new URL('../../tools/iconos-terreno/generar.sh', import.meta.url), 'utf8');

        expect(generar).toMatch(/splash\.webp/);
        expect(generar).not.toMatch(/drawable\*\/splash\.png/);
    });
});
```

(Prototipado con el generador de arriba: 9/9 en verde; los 11 WebP suman 95 782 B; medidas leídas de la cabecera `VP8 `.)

Verificación:
bash "$S/verificar.sh" apk-r8-y-splash 4 --rojo 'npx vitest run resources/app-terreno/icono-del-apk.test.ts'
bash "$S/verificar.sh" apk-r8-y-splash 4 'npx vitest run resources/app-terreno/icono-del-apk.test.ts && bash -n tools/iconos-terreno/generar.sh'

Commit: `perf(terreno): el splash del APK pasa de PNG de 16 bits (1,6 MB) a WebP (~96 KB)`

## Tarea 5

**Procedimiento de prueba antes de publicar, CHANGELOG y docs.**

1. `docs/DESPLIEGUE.md`, sección «La app de terreno (APK)» (`:1187`), subsección nueva «### APK minificado con R8: prueba en teléfono antes de etiquetar» (dentro, sólo listas o `####`: el candado corta la subsección en el siguiente `##`/`###`) con:
   - Qué cambió: release con R8 + `shrinkResources` (reglas en `android/app/proguard-rules.pro`), la variante «prueba» y el emulador del CI usan el mismo R8 (`-PterrenoMinificar`), `verificar-r8.sh` revisa el APK compilado, el `mapping.txt` se adjunta a la release (`retrace` para leer una traza del teléfono).
   - **Procedimiento obligatorio antes de etiquetar** (en este orden; si un paso falla, no se etiqueta):
     1. La PR verde, incluido «E2E del APK en emulador Android» con su paso «El APK del E2E pasó por R8…». Si el job salió omitido por `ya-probado`/`cambios-terreno`, lanzarlo.
     2. `apk.yml` con `variante=prueba`; bajar el artefacto e instalarlo en **un teléfono de prueba que no sea de la flota** (la prueba es debug y `versionCode` 1: no se instala encima de una release; desinstalar la release de ESE teléfono antes, sin cola pendiente).
     3. Recorrer la lista «Sólo en teléfono real» de abajo, anotando cada punto como OK o falla, con `adb logcat | grep -E 'ClassNotFoundException|NoSuchMethodException|NoSuchFieldException|not implemented'` abierto: no debe aparecer nada.
     4. Recién entonces, la etiqueta `vX.Y.Z` (release firmada, minificada, verificada por `verificar-r8.sh`).
     5. Instalar el APK firmado en un teléfono de prueba **encima de la release anterior** (misma firma): debe conservar sesión, cola y el mismo teléfono en «Revocar un teléfono» (el identificador no cambia). Si el catálogo de apps está activo, actualizar desde la app (prueba el actualizador con PackageInstaller sobre el APK minificado).
     6. Sólo después, publicarlo para la flota.
   - **Sólo en teléfono real** (ni el emulador del CI ni el verificador lo cubren): arranque en frío y splash (escudo centrado, sin deformar, en vertical y horizontal, Android < 12 y ≥ 12); ingreso y segundo factor; identificador de instalación (el panel muestra el teléfono con su modelo); «Preparar este teléfono» (cada fila y cada «Abrir» a la pantalla de Ajustes exacta); cámara (foto de procedimiento y de odómetro, con y sin señal, miniatura de la galería: pasa por los modelos Gson de `ioncamera`); GPS en primer plano y **en segundo plano** (turno abierto, pantalla bloqueada ≥ 10 min en movimiento, la consola sigue recibiendo posiciones; la notificación «Turno activo» con su ícono); notificación local del incidente asignado con vibración; cola sin señal (modo avión) y sincronización al volver; dictado; **grabación de intervención** (sólo si el interruptor de grabación puede encenderse para una cuenta de prueba: si no, queda anotada como «no probada»); **actualizador** (paso 5); «Salir del dispositivo» deja el teléfono limpio.
   - Vuelta atrás: reinstalar la release anterior NO sirve encima (su `versionCode` es menor): se publica una release nueva con `versionCode` mayor revirtiendo el commit de R8. Un teléfono que ya tenga la versión minificada no pierde datos con esa actualización.
2. `CHANGELOG.md`, `## [Sin publicar]` → `### Cambiado`: entrada «**El APK de terreno se compila con R8 y el splash pasa a WebP.**» con: qué cambia para quien opera (nada visible; APK más chico: splash −~450 KB medido, R8 estimado 8 MB → 4–5,5 MB, se confirma en el resumen de `apk.yml`); **al desplegar**: no hay migraciones, interruptores ni variables; no toca el servidor; **antes de repartir**: el procedimiento de `docs/DESPLIEGUE.md` «APK minificado con R8»; vuelta atrás con release nueva; candados: `tests/js/apk-minificado.test.js`, `tools/e2e-android/verificar-r8.sh`, `resources/app-terreno/icono-del-apk.test.ts`, el caso «R8 no se llevó ningún plugin» de `e2e/android/terreno-apk.spec.ts`.

Test de aceptación: agregar al final de `tests/js/apk-minificado.test.js`:

```js
test('el procedimiento de prueba en teléfono antes de etiquetar está escrito y enlazado', () => {
    const despliegue = leer('docs/DESPLIEGUE.md');
    const inicio = despliegue.indexOf('### APK minificado con R8');

    assert.notEqual(inicio, -1, 'falta la subsección en DESPLIEGUE.md');
    // Sólo la subsección: hasta el próximo encabezado de nivel 2 o 3.
    const resto = despliegue.slice(inicio + 4);
    const fin = resto.search(/\n#{2,3} /);
    const seccion = fin === -1 ? resto : resto.slice(0, fin);
    for (const punto of ['variante=prueba', 'antes de etiquetar', 'GPS', 'segundo plano', 'cámara', 'grabación', 'actualizador', 'identificador de instalación', 'versionCode', 'mapping.txt']) {
        assert.ok(seccion.toLowerCase().includes(punto.toLowerCase()), `la subsección no menciona «${punto}»`);
    }
    assert.match(leer('CHANGELOG.md'), /APK de terreno se compila con R8/);
});
```

Verificación:
bash "$S/verificar.sh" apk-r8-y-splash 5 --rojo 'node --test tests/js/apk-minificado.test.js'
bash "$S/verificar.sh" apk-r8-y-splash 5 'node --test tests/js/apk-minificado.test.js'

Commit: `docs(terreno): procedimiento de prueba del APK minificado en teléfono antes de etiquetar`

## Tarea final

Cada comando con bash "$S/verificar.sh" apk-r8-y-splash final '<cmd>':

bash "$S/verificar.sh" apk-r8-y-splash final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" apk-r8-y-splash final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" apk-r8-y-splash final 'npm run test:js'
bash "$S/verificar.sh" apk-r8-y-splash final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" apk-r8-y-splash final 'npx tsc --noEmit'
bash "$S/verificar.sh" apk-r8-y-splash final 'npm --prefix e2e run typecheck'
bash "$S/verificar.sh" apk-r8-y-splash final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" apk-r8-y-splash final './vendor/bin/pint --test'
bash "$S/verificar.sh" apk-r8-y-splash final 'shellcheck tools/e2e-android/verificar-r8.sh'
bash "$S/verificar.sh" apk-r8-y-splash final 'red-team-fuzzer .'
bash "$S/verificar.sh" apk-r8-y-splash final 'universal-pattern-detector --with-semgrep .'

No toca UI web pública ni de consola: no aplica `seg-e2e.sh`.

**Compuerta que no es un comando local** (Gradle y emulador no se corren en esta máquina): antes de mergear, la PR tiene que tener en verde el job «E2E del APK en emulador Android» de `ci.yml` **compilado con `-PterrenoMinificar`**, con sus pasos «El APK del E2E pasó por R8 y conserva los plugins propios» y el caso «R8 no se llevó ningún plugin…» en verde. Si sale omitido por `ya-probado` o por el filtro de rutas, lanzarlo a mano. Si R8 falla por memoria o por una regla, se corrige en una ronda (sin `-keep class **`). Comprobar con `GH_TOKEN="$(gh auth token --user muni-graneros)" gh pr checks <n> -R muni-graneros/seguridad-graneros`. Merge a `develop` no publica APK; etiquetar sigue el procedimiento de la Tarea 5.

## Fuera de alcance

- `proguard-android-optimize.txt` (optimización completa de R8): segundo paso, cuando este haya corrido en la flota. AGP 9 deja de aceptar `proguard-android.txt` (no lo verifiqué contra sus notas de versión; se ve al subir AGP).
- Rediseñar el splash para la SplashScreen API de Android 12+ (`windowSplashScreenAnimatedIcon`, `postSplashScreenTheme`, `installSplashScreen()`), o un `layer-list` con el escudo centrado en vez de 11 lienzos: cambia cómo se ve el arranque y pide prueba visual propia.
- Reconstruir el escudo en vector (el repo ya lo descartó por no ser fiel).
- Separar por ABI o quitar `lib/x86*` (152 KB), publicar AAB, subir Capacitor o AGP.
- Correr en CI las pruebas instrumentadas (`androidTest`) o unitarias JVM (`src/test`); no deben usar `-PterrenoMinificar`.
- Encender la grabación de audio de terreno (sigue apagada; sólo se prueba en teléfono si ya puede encenderse para una cuenta de prueba).
- Cualquier cambio en el servidor Laravel: no hay migraciones, interruptores, rutas ni variables.

PLAN_LISTO
