# Revisión 1 — compuertas mecánicas
1. Tarea 5 sin verificación en verde.
VEREDICTO: CAMBIOS


## Anexo del arquitecto (crítica de Codex al plan sellado, validada por el arquitecto)

Corregir en esta ronda, además de lo que pida la revisión:

1. **`Intent.resolveActivity()` no comprueba nada con un componente explícito** (la documentación de Android: si
   `getComponent()` está puesto, lo devuelve sin más). En `PreparacionPlugin.abrirPantallaDeLaMarca` reemplazar esa
   comprobación por `getContext().getPackageManager().getActivityInfo(componente, 0)` dentro de
   `try { ... } catch (PackageManager.NameNotFoundException e) { /* siguiente */ }`, y lanzar sólo si
   `info.exported && info.enabled`. Mantener el `catch (ActivityNotFoundException | SecurityException)` del
   `startActivity`. El `<queries>` sigue haciendo falta: sin él `getActivityInfo` da `NameNotFoundException` en
   Android 11+. Corregir el comentario y el Javadoc que digan que se usa `resolveActivity`.
2. **Candidatos adicionales**, agregados AL FINAL de la lista de su familia (sin cambiar el `[0]` que fijan los tests)
   en `ReglasDePreparacion.pantallasDeInicioAutomatico`, y sus paquetes en `<queries>` (el test del manifiesto lo
   obliga):
   - samsung: `com.samsung.android.lool/com.samsung.android.sm.battery.ui.usage.CheckableAppListActivity`
   - oppo: `com.oplus.safecenter/com.oplus.safecenter.startupapp.view.StartupAppListActivity`,
     `com.coloros.safecenter/com.coloros.safecenter.startupapp.view.StartupAppListActivity`
   - huawei: `com.huawei.systemmanager/com.huawei.systemmanager.appcontrol.activity.StartupAppControlActivity`
3. En `usePreparacion.ts` el parámetro de `confirmar` va tipado `(clave: ClaveDePreparacion)`.

Verificación: la misma del plan (`JVM`, `VITEST`, `TSC`) con `verificar.sh seg-guia-fabricante final`.

4. **Compuerta mecánica de la revisión 1:** las verificaciones de la Tarea 5 se registraron como `final`; la compuerta
   exige también el número. Al terminar, registrar las mismas de la Tarea 5 con `verificar.sh seg-guia-fabricante 5
   '<cmd>'` (JVM, VITEST, vitest de `resources/app-terreno`, TSC, `red-team-fuzzer .`,
   `universal-pattern-detector --with-semgrep .`) y además con `final`.
