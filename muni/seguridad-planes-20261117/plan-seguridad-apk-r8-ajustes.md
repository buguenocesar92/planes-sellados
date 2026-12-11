# Plan

Cerrar los hallazgos de la auditoría de `feature/claude-apk-r8-y-splash-20261119` antes de publicar un APK minificado: probar en el emulador los plugins de npm con R8, verificar el `mapping.txt` y acotar la memoria de Gradle.

## Diagnóstico

Auditoría del 20-nov. Confirma rutas y líneas leyendo el código antes de tocar.

1. **B-1 (media, disponibilidad).** `tools/e2e-android/verificar-r8.sh:53-80` revisa solo los plugins propios (`android/app/src/main/java`) y `e2e/android/terreno-apk.spec.ts:302` solo comprueba que los plugins de npm expongan algún método. R8 conserva las clases del puente de Capacitor, pero no garantiza lo que esas clases llaman por reflexión dentro de sus librerías (cámara vía `ioncamera`/Gson, ubicación en segundo plano vía play-services, notificaciones locales): la app arrancaría y el E2E pasaría, pero la foto o el GPS de fondo fallarían en la calle.
2. **B-2 (baja).** `.github/workflows/apk.yml:283-293` y `:383` adjuntan `mapping.txt` a la release sin generar ni comprobar su SHA-256, a diferencia del APK (`:~360`).
3. **B-3 (baja).** `android/gradle.properties:14` sube Gradle a `-Xmx3072m` con `--no-daemon`, sin fijar `kotlin.daemon.jvmargs`; con varios slots del CI compilando a la vez puede llevar al anfitrión a quedarse sin memoria.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son un caso de prueba, una suma de verificación y dos valores de configuración.

## Tarea 1

B-1: el E2E del emulador ejercita los plugins de npm con el APK minificado y vigila los errores de R8.

- En el caso nuevo del E2E del emulador (`e2e/android/terreno-apk.spec.ts`), llama métodos de solo lectura o reversibles de cada plugin de npm que usa la app: `Camera.checkPermissions`, `BackgroundGeolocation.addWatcher` con `requestPermissions: false` seguido de `removeWatcher`, `LocalNotifications.checkPermissions`, y los demás plugins de npm instalados (léelos de `package.json` y `android/capacitor.settings.gradle`) con una llamada inocua cada uno.
- `verificar-r8.sh` (o un paso del E2E) revisa el logcat del arranque y de esas llamadas y falla ante `ClassNotFoundException`, `NoSuchMethodError`, `NoSuchFieldException` o `AbstractMethodError`.
- Un candado de texto (test `node --test` existente de este plan, `tests/js/apk-minificado.test.js`) exige que cada plugin de npm instalado tenga su llamada en el E2E.

Verificación:

```bash
bash "$S/verificar.sh" apk-r8-ajustes 1 --rojo 'node --test tests/js/apk-minificado.test.js'
bash "$S/verificar.sh" apk-r8-ajustes 1 'node --test tests/js/apk-minificado.test.js'
bash "$S/verificar.sh" apk-r8-ajustes 1 'bash -n tools/e2e-android/verificar-r8.sh && shellcheck tools/e2e-android/verificar-r8.sh'
```

El E2E del emulador corre en el CI (no aquí, por memoria); anótalo en `reporte.md`.

Commit: `test(apk): el emulador ejercita los plugins de npm con R8 y falla ante errores de reflexión`.

## Tarea 2

B-2 y B-3.

- `apk.yml`: se genera el `.sha256` del `mapping.txt` junto al del APK, se adjunta a la release y la verificación exige exactamente un mapa y su suma correcta.
- `android/gradle.properties`: fija `kotlin.daemon.jvmargs` con un tope explícito y documenta en un comentario el total por compilación; en `ci.yml`/`apk.yml`, los trabajos Android no corren en paralelo entre sí (`concurrency` por grupo), si no lo hacen ya.

Tests de aceptación: casos en `tests/js/apk-minificado.test.js` que lean `apk.yml` y `gradle.properties` y fijen la suma del mapa, la verificación y el tope de memoria de Kotlin.

Verificación:

```bash
bash "$S/verificar.sh" apk-r8-ajustes 2 --rojo 'node --test tests/js/apk-minificado.test.js'
bash "$S/verificar.sh" apk-r8-ajustes 2 'node --test tests/js/apk-minificado.test.js'
```

Commit: `ci(apk): el mapa de R8 lleva su suma verificada y Gradle tiene tope de memoria`.

## Tarea final

Cada comando con `bash "$S/verificar.sh" apk-r8-ajustes final '<comando>'`:

```bash
node --test tests/js/*.test.js
npm run test:js
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Una línea al CHANGELOG por tarea.

## Fuera de alcance

- Compilar el APK o correr el emulador localmente.
- Publicar una release.

PLAN_LISTO
