# Plan: guía de inicio automático y ahorro de batería por fabricante (app de terreno 1.3.11, carril d)

Rama `feature/claude-seg-posiciones-nativo-20261128` (desde develop `960f1b52`), worktree
`/home/cesar/ai-worktrees/seg-posiciones-nativo`. `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.

Objetivo: que Android no mate el rastro nativo con la pantalla apagada en Xiaomi/Redmi/POCO, Samsung,
OPPO/realme/OnePlus y Huawei/Honor. Esas capas (MIUI/HyperOS, One UI, ColorOS, EMUI/MagicOS) tienen un «inicio
automático» / «apps protegidas» / «apps que nunca se suspenden» aparte de la optimización de batería de Android, y
ninguna API pública dice si está concedido. La app abre la pantalla de la marca (Intent explícito resuelto antes de
lanzarlo; si no resuelve, la ficha de la app), explica en español qué tocar, y la persona confirma «Ya lo activé».

## Diagnóstico

- `android/app/src/main/java/cl/graneros/seguridad/terreno/ReglasDePreparacion.java:82-107` — `ajustesPara()` sólo
  conoce acciones genéricas de `Settings`. Para `bateria` (`:92-95`) pide `PEDIR_SIN_OPTIMIZACION` (`:21`) y recae en
  `LISTA_DE_OPTIMIZACION` y `DETALLES_DE_LA_APP`. Eso quita Doze, pero NO el inicio automático/limpieza de la capa del
  fabricante, que es lo que corta el rastro en MIUI/ColorOS/EMUI y la «suspensión» de One UI.
- `PreparacionPlugin.java:76-100` (`abrir`) sólo construye Intents por acción (`intentPara`, `:102-117`); no existe
  camino para un `ComponentName` explícito ni comprobación con `PackageManager` antes de lanzar: hoy confía en
  `ActivityNotFoundException`/`SecurityException` (`:94`).
- `PreparacionPlugin.java:119-140` (`revision`) no informa el fabricante; el JS no puede elegir instrucciones por marca.
- `PreparacionPlugin.java:30-31` y `resources/app-terreno/preparacion.ts:5-6` dicen que la app «reemplaza las rutas
  por marca»: cierto para los ajustes de Android, falso para el inicio automático, que sólo existe por marca.
- `android/app/src/main/AndroidManifest.xml` no tiene `<queries>`: con `targetSdk >= 30` (visibilidad de paquetes)
  `resolveActivity` de un componente de `com.miui.securitycenter` etc. devuelve `null` aunque exista. Sin `<queries>`
  el plugin siempre recaería en la ficha de la app.
- `resources/app-terreno/preparacion.ts:32-40` (`RevisionDelTelefono`) sin `fabricante`; `:56` `ClaveDePreparacion`
  sin paso de inicio automático; `:76` `AjusteDelSistema` sin `inicio-automatico`; `:211-266` `pasosDePreparacion`
  arma cinco pasos fijos (+ micrófono/cámara); `:290-317` `debeMostrarse`; `:331-374` `arreglar`.
- `resources/app-terreno/ui/PreparacionDelTelefono.tsx:68-72` sólo pinta un botón por paso; no hay botón de
  confirmación manual. `ui/usePreparacion.ts:28-90` no tiene `confirmar`. `ui/Terreno.tsx:92-99` arma la tarjeta.
- Los tests existentes asumen fixtures SIN `fabricante` y cinco pasos base
  (`preparacion.test.ts:132-160,382-412`, `PreparacionDelTelefono.test.tsx:19-83`, `usePreparacion.test.tsx:57-131`):
  `fabricante` ausente debe comportarse como `'otro'` (sin paso nuevo) para que sigan verdes sin tocarlos.
- Botón `chico` = `min-height: 48px` (`resources/app-terreno/ui/terreno.css:518-521`): cumple 44×44.
- Entorno ya preparado por el arquitecto (comprobado 28-nov): `npm ci`, `npm run app:build && npx cap sync android`
  (working tree queda limpio). Gradle necesita JDK 21 (el 25 del sistema no trae `javac`) y `ANDROID_HOME`.
  Línea base: JVM `BUILD SUCCESSFUL`; vitest de los tres archivos de preparación 51/51.

Comandos de verificación (literal):

- `JVM` = `~/bin/carga-segura seg-guia-jvm -- bash -c "cd /home/cesar/ai-worktrees/seg-posiciones-nativo/android && JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ANDROID_HOME=/home/cesar/Android/Sdk ./gradlew testDebugUnitTest --no-daemon -Porg.gradle.java.installations.paths=/usr/lib/jvm/java-21-openjdk-amd64 -Porg.gradle.java.installations.auto-detect=false"`
- `VITEST` = `~/bin/carga-segura seg-guia-vitest -- npx vitest run resources/app-terreno/preparacion.test.ts resources/app-terreno/ui/usePreparacion.test.tsx resources/app-terreno/ui/PreparacionDelTelefono.test.tsx`
- `TSC` = `~/bin/carga-segura seg-guia-tsc -- npx tsc --noEmit -p .` (el `tsconfig.json` raíz incluye
  `resources/app-terreno/**/*`; línea base exit 0).

Si falta `node_modules` o `android/capacitor-cordova-android-plugins/cordova.variables.gradle`, antes de nada:
`~/bin/carga-segura seg-guia-npm -- npm ci --prefix /home/cesar/ai-worktrees/seg-posiciones-nativo` y
`~/bin/carga-segura seg-guia-build -- bash -c 'cd /home/cesar/ai-worktrees/seg-posiciones-nativo && npm run app:build && npx cap sync android'`.
No commitear nada generado por esos comandos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? No, porque son datos (cuatro familias con su lista fija de componentes y
  su texto) recorridos por el mismo bucle de candidatos en orden que ya usa `ajustesPara()` + `abrir()`, muy por
  debajo del umbral de Chain of Responsibility (más de 10 ramas, ver `claude-arquitecto.sh patron
  chain-of-responsibility`, https://refactoring.guru/es/design-patterns/chain-of-responsibility). Clases manejadoras
  o un Strategy por marca serían jerarquía sin variación de comportamiento: sólo varía la tabla.
- Lo decidible queda en `ReglasDePreparacion` (puro, JVM) y en `preparacion.ts` (puro, vitest); el plugin sólo
  pregunta al sistema y lanza. Separación que el código ya usa.

## Tarea 1: reglas puras por fabricante en Java (independiente de las Tareas 3-4)

Archivos: `android/app/src/main/java/cl/graneros/seguridad/terreno/ReglasDePreparacion.java`,
`android/app/src/test/java/cl/graneros/seguridad/terreno/ReglasDePreparacionTest.java`.

Rojo primero: agregar los tests de abajo al final de `ReglasDePreparacionTest` (dentro de la clase), registrar
`bash $S/verificar.sh seg-guia-fabricante 1 --rojo '<JVM>'` (falla por compilación: no existen los métodos), luego
implementar.

Tests de aceptación (agregar tal cual; `assertNull` no hace falta):

```java
    @Test
    public void elFabricanteSeAgrupaPorCapaDelSistema() {
        assertEquals("xiaomi", ReglasDePreparacion.familiaDelFabricante("Xiaomi", "Redmi"));
        assertEquals("xiaomi", ReglasDePreparacion.familiaDelFabricante("Xiaomi", "POCO"));
        assertEquals("xiaomi", ReglasDePreparacion.familiaDelFabricante("POCO", "POCO"));
        assertEquals("xiaomi", ReglasDePreparacion.familiaDelFabricante("unknown", "redmi"));
        assertEquals("samsung", ReglasDePreparacion.familiaDelFabricante("samsung", "samsung"));
        assertEquals("oppo", ReglasDePreparacion.familiaDelFabricante("OPPO", "OPPO"));
        assertEquals("oppo", ReglasDePreparacion.familiaDelFabricante("realme", "realme"));
        assertEquals("oppo", ReglasDePreparacion.familiaDelFabricante("OnePlus", "OnePlus"));
        assertEquals("huawei", ReglasDePreparacion.familiaDelFabricante("HUAWEI", "HUAWEI"));
        assertEquals("huawei", ReglasDePreparacion.familiaDelFabricante("HONOR", "HONOR"));
        assertEquals("otro", ReglasDePreparacion.familiaDelFabricante("motorola", "motorola"));
        assertEquals("otro", ReglasDePreparacion.familiaDelFabricante("Google", "google"));
        assertEquals("otro", ReglasDePreparacion.familiaDelFabricante(null, null));
        assertEquals("otro", ReglasDePreparacion.familiaDelFabricante("  ", ""));
    }

    @Test
    public void cadaFamiliaConocidaTienePantallasDeInicioAutomaticoYLasDemasNinguna() {
        assertEquals(
            "com.miui.securitycenter/com.miui.permcenter.autostart.AutoStartManagementActivity",
            ReglasDePreparacion.pantallasDeInicioAutomatico("xiaomi")[0]
        );
        assertEquals(
            "com.samsung.android.lool/com.samsung.android.sm.battery.ui.BatteryActivity",
            ReglasDePreparacion.pantallasDeInicioAutomatico("samsung")[0]
        );
        assertEquals(
            "com.coloros.safecenter/com.coloros.safecenter.permission.startup.StartupAppListActivity",
            ReglasDePreparacion.pantallasDeInicioAutomatico("oppo")[0]
        );
        assertEquals(
            "com.huawei.systemmanager/com.huawei.systemmanager.startupmgr.ui.StartupNormalAppListActivity",
            ReglasDePreparacion.pantallasDeInicioAutomatico("huawei")[0]
        );
        assertArrayEquals(new String[0], ReglasDePreparacion.pantallasDeInicioAutomatico("otro"));
        assertArrayEquals(new String[0], ReglasDePreparacion.pantallasDeInicioAutomatico(null));
    }

    @Test
    public void todasLasPantallasDeInicioAutomaticoSonComponentesPaqueteBarraClase() {
        for (String familia : new String[] { "xiaomi", "samsung", "oppo", "huawei" }) {
            String[] pantallas = ReglasDePreparacion.pantallasDeInicioAutomatico(familia);
            assertTrue(familia, pantallas.length >= 1);

            for (String componente : pantallas) {
                assertTrue(componente, componente.matches("[a-z][a-z0-9_.]*/[a-z][A-Za-z0-9_.]*"));
            }
        }
    }

    @Test
    public void siNingunaPantallaDeLaMarcaAbreSeRecaeEnLaFichaDeLaApp() {
        assertArrayEquals(
            new String[] { "android.settings.APPLICATION_DETAILS_SETTINGS" },
            ReglasDePreparacion.ajustesPara("inicio-automatico", 34)
        );
        assertTrue(ReglasDePreparacion.llevaPaquete(ReglasDePreparacion.ajustesPara("inicio-automatico", 34)[0]));
    }

    @Test
    public void losPaquetesDeInicioAutomaticoSonLosDeTodasLasPantallasSinRepetir() {
        java.util.List<String> paquetes = java.util.Arrays.asList(ReglasDePreparacion.paquetesDeInicioAutomatico());

        assertEquals(new java.util.HashSet<>(paquetes).size(), paquetes.size());

        for (String familia : new String[] { "xiaomi", "samsung", "oppo", "huawei" }) {
            for (String componente : ReglasDePreparacion.pantallasDeInicioAutomatico(familia)) {
                assertTrue(componente, paquetes.contains(componente.substring(0, componente.indexOf('/'))));
            }
        }
    }
```

Implementación (en `ReglasDePreparacion`, con Javadoc en español como el resto del archivo):

- `static String familiaDelFabricante(String fabricante, String marca)`: normaliza cada uno con
  `trim().toLowerCase(Locale.ROOT)` (null → `""`); revisa primero `fabricante` y, si da `"otro"`, `marca`.
  `xiaomi|redmi|poco` → `"xiaomi"`; `samsung` → `"samsung"`; `oppo|realme|oneplus` → `"oppo"`;
  `huawei|honor` → `"huawei"`; resto → `"otro"`.
- `static String[] pantallasDeInicioAutomatico(String familia)`, en este orden exacto (null/otro → `new String[0]`):
  - xiaomi: `com.miui.securitycenter/com.miui.permcenter.autostart.AutoStartManagementActivity`
  - samsung: `com.samsung.android.lool/com.samsung.android.sm.battery.ui.BatteryActivity`,
    `com.samsung.android.lool/com.samsung.android.sm.ui.battery.BatteryActivity`,
    `com.samsung.android.sm/com.samsung.android.sm.ui.battery.BatteryActivity`
  - oppo: `com.coloros.safecenter/com.coloros.safecenter.permission.startup.StartupAppListActivity`,
    `com.coloros.safecenter/com.coloros.safecenter.startupapp.StartupAppListActivity`,
    `com.oppo.safe/com.oppo.safe.permission.startup.StartupAppListActivity`,
    `com.oneplus.security/com.oneplus.security.chainlaunch.view.ChainLaunchAppListActivity`
  - huawei: `com.huawei.systemmanager/com.huawei.systemmanager.startupmgr.ui.StartupNormalAppListActivity`,
    `com.huawei.systemmanager/com.huawei.systemmanager.optimize.process.ProtectActivity`,
    `com.hihonor.systemmanager/com.hihonor.systemmanager.startupmgr.ui.StartupNormalAppListActivity`
  - Devolver siempre una copia nueva del arreglo (que nadie pueda mutar la tabla).
- `static String[] paquetesDeInicioAutomatico()`: los paquetes (parte antes de `/`) de todas las familias, sin
  repetir, orden de aparición (`LinkedHashSet`).
- `ajustesPara`: nuevo `case "inicio-automatico": return new String[] { DETALLES_DE_LA_APP };` con comentario: es el
  último eslabón; el plugin prueba antes las pantallas de la marca.
- Actualizar el Javadoc de la clase (`:3-17`): las pantallas de la marca se dan como componentes `paquete/clase`
  porque no hay acción pública de Android para el inicio automático.

Verificación: `bash $S/verificar.sh seg-guia-fabricante 1 '<JVM>'` (exit 0).
Commit: `git commit --only -- android/app/src/main/java/cl/graneros/seguridad/terreno/ReglasDePreparacion.java android/app/src/test/java/cl/graneros/seguridad/terreno/ReglasDePreparacionTest.java`
mensaje en español, p. ej. «Reglas de inicio automático por fabricante para la preparación del teléfono».

## Tarea 2: el plugin abre la pantalla de la marca, resolviendo antes, e informa el fabricante (depende de la 1)

Archivos: `android/app/src/main/java/cl/graneros/seguridad/terreno/PreparacionPlugin.java`,
`android/app/src/main/AndroidManifest.xml`, test nuevo
`android/app/src/test/java/cl/graneros/seguridad/terreno/ManifiestoDeInicioAutomaticoTest.java`.

Rojo primero: crear el test, registrar `bash $S/verificar.sh seg-guia-fabricante 2 --rojo '<JVM>'` (falla: el
manifiesto no tiene `<queries>`), luego implementar.

Test de aceptación (archivo completo; Gradle corre los tests unitarios con directorio de trabajo `android/app`):

```java
package cl.graneros.seguridad.terreno;

import static org.junit.Assert.assertTrue;

import java.nio.charset.StandardCharsets;
import java.nio.file.Files;
import java.nio.file.Path;
import java.nio.file.Paths;

import org.junit.Test;

/**
 * Desde Android 11 la app no «ve» los paquetes de otras apps: sin declararlos en
 * `<queries>`, `resolveActivity` de la pantalla de inicio automático de la marca
 * devuelve null aunque exista y el plugin siempre caería en la ficha de la app.
 */
public class ManifiestoDeInicioAutomaticoTest {

    private static String manifiesto() throws Exception {
        Path ruta = Paths.get("src/main/AndroidManifest.xml");

        if (! Files.exists(ruta)) {
            ruta = Paths.get("app/src/main/AndroidManifest.xml");
        }

        return new String(Files.readAllBytes(ruta), StandardCharsets.UTF_8);
    }

    @Test
    public void cadaPaqueteDeInicioAutomaticoEstaDeclaradoEnQueries() throws Exception {
        String xml = manifiesto();
        int inicio = xml.indexOf("<queries>");
        int fin = xml.indexOf("</queries>");

        assertTrue("falta <queries> en el manifiesto", inicio >= 0 && fin > inicio);

        String queries = xml.substring(inicio, fin);

        for (String paquete : ReglasDePreparacion.paquetesDeInicioAutomatico()) {
            assertTrue(paquete, queries.contains("<package android:name=\"" + paquete + "\" />"));
        }
    }

    @Test
    public void elManifiestoNoPideQueryAllPackages() throws Exception {
        assertTrue(! manifiesto().contains("QUERY_ALL_PACKAGES"));
    }
}
```

Implementación:

- `AndroidManifest.xml`: bloque `<queries>` hijo directo de `<manifest>` (después de los `<uses-feature>`), con un
  `<package android:name="..." />` (exactamente ese formato, con espacio antes de `/>`) por cada paquete de
  `paquetesDeInicioAutomatico()`, y un comentario XML en español: para qué es, que NO se pide `QUERY_ALL_PACKAGES`, y
  que si se agrega una pantalla nueva en `ReglasDePreparacion` el test obliga a declararla acá.
- `PreparacionPlugin.revision()` (`:119-140`): agregar
  `respuesta.put("fabricante", ReglasDePreparacion.familiaDelFabricante(Build.MANUFACTURER, Build.BRAND));`.
- `PreparacionPlugin.abrir()` (`:76-100`): si `"inicio-automatico".equals(llamada.getString("ajuste"))`, antes del
  bucle de acciones genéricas, recorrer `ReglasDePreparacion.pantallasDeInicioAutomatico(familia)`:
  - `ComponentName componente = ComponentName.unflattenFromString(c)`; si es null, siguiente.
  - `Intent intent = new Intent().setComponent(componente).addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);`
  - Sólo si `intent.resolveActivity(getContext().getPackageManager()) != null`, `startActivity` dentro de
    `try { ... } catch (ActivityNotFoundException | SecurityException e) { /* siguiente */ }` (una pantalla no
    exportada lanza `SecurityException` aunque resuelva).
  - Si abre: `resolve` con `{ accion: <componente aplanado>, especifica: true }` y `return`.
  - Si ninguna abre, seguir con el bucle genérico existente (que con `ajustesPara("inicio-automatico")` abre la ficha
    de la app) y en ese camino agregar `especifica: false` a la respuesta. Para los demás ajustes, `especifica`
    también `false` (campo siempre presente).
  - Extraer el intento de la marca a un método privado `abrirPantallaDeLaMarca(String familia)` que devuelva el
    componente abierto o `null`. Sin lógica de decisión nueva en el plugin: la lista viene de las reglas.
- Actualizar los Javadoc de la clase (`:26-38`) y de `abrir` (`:74`, agregar `inicio-automatico`): el inicio
  automático no tiene pantalla de Android; se intenta la de la marca y, si no, la ficha de la app.
- Seguridad: los componentes son constantes del código; el JS sólo elige el nombre del ajuste (lista cerrada). No se
  acepta ningún paquete ni clase venida del JS. Mantenerlo así.

Verificación: `bash $S/verificar.sh seg-guia-fabricante 2 '<JVM>'` (exit 0).
Commit `--only` de los tres archivos.

## Tarea 3: el paso «Inicio automático» en las reglas JS (independiente de las Tareas 1-2)

Archivos: `resources/app-terreno/preparacion.ts`, `resources/app-terreno/preparacion.test.ts`.

Rojo primero: agregar los tests de abajo al final de `preparacion.test.ts`, registrar
`bash $S/verificar.sh seg-guia-fabricante 3 --rojo '<VITEST>'`, luego implementar. Los tests existentes NO se
modifican y deben seguir verdes.

Tests de aceptación (agregar tal cual al final del archivo; usan `modulo`, `nativo`, `TODO_LISTO`, `comoNativo` ya
definidos arriba):

```ts
describe('inicio automático por fabricante', () => {
    const {
        confirmarInicioAutomatico,
        inicioAutomaticoConfirmado,
        INSTRUCCIONES_POR_FABRICANTE,
    } = modulo;

    beforeEach(() => {
        window.localStorage.clear();
    });

    it('sin fabricante, o en una marca sin capa propia, siguen siendo los cinco pasos de siempre', () => {
        expect(pasosDePreparacion(TODO_LISTO)).toHaveLength(5);
        expect(pasosDePreparacion({ ...TODO_LISTO, fabricante: 'otro' })).toHaveLength(5);
    });

    it.each(['xiaomi', 'samsung', 'oppo', 'huawei'] as const)('en %s aparece justo después de la batería', (fabricante) => {
        const pasos = pasosDePreparacion({ ...TODO_LISTO, fabricante });

        expect(pasos.map((paso) => paso.clave)).toEqual([
            'ubicacion',
            'permiso-de-ubicacion',
            'bateria',
            'inicio-automatico',
            'instalacion',
            'avisos',
        ]);
    });

    it('sin confirmar falta, explica qué tocar en esa marca y ofrece abrir el ajuste y confirmar', () => {
        const paso = pasosDePreparacion({ ...TODO_LISTO, fabricante: 'xiaomi' })[3];

        expect(paso.listo).toBe(false);
        expect(paso.titulo).toBe('Inicio automático');
        expect(paso.detalle).toContain('Xiaomi');
        expect(paso.detalle).toContain('Inicio automático');
        expect(paso.boton).toBe('Abrir el ajuste de la marca');
        expect(paso.confirmacion).toBe('Ya lo activé');
    });

    it('cada marca tiene su texto, que nombra la marca y lo que hay que activar', () => {
        expect(INSTRUCCIONES_POR_FABRICANTE.samsung).toContain('Samsung');
        expect(INSTRUCCIONES_POR_FABRICANTE.samsung).toContain('nunca se suspenden');
        expect(INSTRUCCIONES_POR_FABRICANTE.oppo).toContain('OPPO');
        expect(INSTRUCCIONES_POR_FABRICANTE.oppo).toContain('Inicio automático');
        expect(INSTRUCCIONES_POR_FABRICANTE.huawei).toContain('Huawei');
        expect(INSTRUCCIONES_POR_FABRICANTE.huawei).toContain('Gestionar automáticamente');
        expect(INSTRUCCIONES_POR_FABRICANTE.xiaomi).toContain('Sin restricciones');
    });

    it('confirmado queda listo y sin botones', () => {
        const paso = pasosDePreparacion({ ...TODO_LISTO, fabricante: 'samsung' }, null, { inicioAutomaticoConfirmado: true })[3];

        expect(paso.listo).toBe(true);
        expect(paso.boton).toBeNull();
        expect(paso.confirmacion ?? null).toBeNull();
    });

    it('la confirmación se recuerda en este teléfono', () => {
        expect(inicioAutomaticoConfirmado()).toBe(false);

        confirmarInicioAutomatico();

        expect(inicioAutomaticoConfirmado()).toBe(true);
    });

    it('si el almacenamiento falla, no se rompe: se toma como no confirmado', () => {
        const getItem = vi.spyOn(Storage.prototype, 'getItem').mockImplementation(() => {
            throw new Error('bloqueado');
        });
        const setItem = vi.spyOn(Storage.prototype, 'setItem').mockImplementation(() => {
            throw new Error('bloqueado');
        });

        expect(() => confirmarInicioAutomatico()).not.toThrow();
        expect(inicioAutomaticoConfirmado()).toBe(false);

        getItem.mockRestore();
        setItem.mockRestore();
    });

    it('al iniciar el turno, si falta, la tarjeta aparece sola para guiar', () => {
        const pasos = pasosDePreparacion({ ...TODO_LISTO, fabricante: 'oppo' });

        expect(debeMostrarse({ pasos, forzada: false, ocultadaCon: null, enTurno: true })).toBe(true);
    });

    it('el botón abre el ajuste de inicio automático del plugin', async () => {
        await arreglar('inicio-automatico', { ...TODO_LISTO, fabricante: 'xiaomi' });

        expect(nativo.abiertos).toEqual(['inicio-automatico']);
    });

    it('fuera del APK no abre nada', async () => {
        comoNativo(false);

        await arreglar('inicio-automatico', { ...TODO_LISTO, fabricante: 'xiaomi' });

        expect(nativo.abiertos).toEqual([]);
    });

    it('auditarPermisos no exige el inicio automático: no se puede leer del sistema', async () => {
        nativo.revision = { ...TODO_LISTO, fabricante: 'xiaomi' };

        expect((await auditarPermisos())?.todoListo).toBe(true);
    });
});
```

Implementación en `preparacion.ts`:

- `export type FabricanteDelTelefono = 'xiaomi' | 'samsung' | 'oppo' | 'huawei' | 'otro';`
- `RevisionDelTelefono` gana `fabricante?: FabricanteDelTelefono;` (opcional: un APK viejo sin el campo, o un
  fixture, cuenta como `'otro'`). `AuditoriaDePermisos` NO cambia (el test de `toEqual` existente lo exige).
- `ClaveDePreparacion` agrega `'inicio-automatico'`; `AjusteDelSistema` agrega `'inicio-automatico'`.
- `PasoDePreparacion` gana `confirmacion?: string | null;` con doc: texto del botón con que la persona dice que ya lo
  hizo, para lo que Android no deja leer; ausente/null si no aplica o ya está listo.
- `export const INSTRUCCIONES_POR_FABRICANTE: Record<Exclude<FabricanteDelTelefono, 'otro'>, string>` con estos textos
  (en español de Chile, tuteo, nombrando la app «Terreno Graneros»):
  - xiaomi: `En Xiaomi, Redmi y POCO: activa «Inicio automático» para Terreno Graneros y, en Ahorro de batería, elige «Sin restricciones». Si no, el teléfono cierra la app en el bolsillo y la central deja de verte.`
  - samsung: `En Samsung: en Batería, saca a Terreno Graneros de «Apps en suspensión» y agrégala a «Apps que nunca se suspenden». Si no, el teléfono la duerme en el bolsillo y la central deja de verte.`
  - oppo: `En OPPO, realme y OnePlus: permite el «Inicio automático» de Terreno Graneros y, en su batería, permite la actividad en segundo plano. Si no, el teléfono cierra la app en el bolsillo y la central deja de verte.`
  - huawei: `En Huawei y Honor: en Inicio de apps, desactiva «Gestionar automáticamente» para Terreno Graneros y deja activados el inicio automático, el inicio secundario y la ejecución en segundo plano. Si no, el teléfono cierra la app en el bolsillo.`
- `const CLAVE_INICIO_AUTOMATICO = 'terreno.preparacion.inicio-automatico-confirmado';`
  `export function inicioAutomaticoConfirmado(): boolean` (`localStorage.getItem(...) === '1'`, en try/catch → false)
  y `export function confirmarInicioAutomatico(): void` (`setItem(..., '1')` en try/catch, sin relanzar). Comentario:
  el estado del inicio automático no lo expone ninguna API; se guarda lo que la persona confirmó, y reinstalar la app
  (que en esas marcas también reinicia el permiso) lo borra.
- `pasosDePreparacion(revision, captura = null, { inicioAutomaticoConfirmado: confirmado = false }: { inicioAutomaticoConfirmado?: boolean } = {})`:
  si `revision.fabricante` es una familia con instrucciones, insertar después de `bateria`:
  - confirmado: `{ clave: 'inicio-automatico', titulo: 'Inicio automático', listo: true, detalle: 'Confirmaste que el teléfono deja a la app seguir activa.', boton: null, confirmacion: null }`
  - sin confirmar: `{ clave: 'inicio-automatico', titulo: 'Inicio automático', listo: false, detalle: INSTRUCCIONES_POR_FABRICANTE[f], boton: 'Abrir el ajuste de la marca', confirmacion: 'Ya lo activé' }`
  La función sigue pura: NO lee `localStorage` (lo hace el hook, Tarea 4).
- `debeMostrarse`: sin cambios de lógica (`inicio-automatico` no está en la lista de exentos en turno, así que
  interrumpe al iniciar turno); actualizar su comentario para decirlo.
- `arreglar`: `case 'inicio-automatico': await abrir('inicio-automatico'); return;`
- `auditarPermisos`: sin cambios de lógica; comentario de una línea de por qué no exige el inicio automático.
- Corregir el comentario de cabecera `:5-8`: las rutas de Android las resuelve el sistema; el inicio automático sólo
  existe por marca y se guía con instrucciones por fabricante.

Verificación: `bash $S/verificar.sh seg-guia-fabricante 3 '<VITEST>'` (exit 0, los 51 previos + los nuevos).
Commit `--only` de los dos archivos.

## Tarea 4: tarjeta con botón «Ya lo activé», hook que lo recuerda, Terreno y CHANGELOG (depende de la 3)

Archivos: `resources/app-terreno/ui/PreparacionDelTelefono.tsx`, `resources/app-terreno/ui/PreparacionDelTelefono.test.tsx`,
`resources/app-terreno/ui/usePreparacion.ts`, `resources/app-terreno/ui/usePreparacion.test.tsx`,
`resources/app-terreno/ui/Terreno.tsx`, `CHANGELOG.md`.

Rojo primero: agregar los tests de abajo, registrar `bash $S/verificar.sh seg-guia-fabricante 4 --rojo '<VITEST>'`,
luego implementar.

Tests de aceptación — al final del `describe('PreparacionDelTelefono', ...)` de `PreparacionDelTelefono.test.tsx`:

```tsx
    it('el inicio automático ofrece abrir el ajuste de la marca y confirmar, ambos descritos por las instrucciones', () => {
        const alArreglar = vi.fn();
        const alConfirmar = vi.fn();
        render(
            <PreparacionDelTelefono
                pasos={pasosDePreparacion({ ...TODO_LISTO, fabricante: 'samsung' })}
                alArreglar={alArreglar}
                alConfirmar={alConfirmar}
                alCerrar={vi.fn()}
            />,
        );

        expect(screen.getByRole('status').textContent).toContain('Falta 1 de 6');

        const abrir = screen.getByRole('button', { name: 'Abrir el ajuste de la marca' });
        const confirmar = screen.getByRole('button', { name: 'Ya lo activé' });

        for (const boton of [abrir, confirmar]) {
            const descripcion = document.getElementById(boton.getAttribute('aria-describedby') ?? '');
            expect(descripcion?.textContent).toContain('Samsung');
            expect(boton.className).toContain('boton--chico');
        }

        fireEvent.click(abrir);
        expect(alArreglar).toHaveBeenCalledWith('inicio-automatico');

        fireEvent.click(confirmar);
        expect(alConfirmar).toHaveBeenCalledWith('inicio-automatico');
    });

    it('sin alConfirmar no pinta el botón de confirmar', () => {
        render(
            <PreparacionDelTelefono
                pasos={pasosDePreparacion({ ...TODO_LISTO, fabricante: 'xiaomi' })}
                alArreglar={vi.fn()}
                alCerrar={vi.fn()}
            />,
        );

        expect(screen.queryByRole('button', { name: 'Ya lo activé' })).toBeNull();
    });
```

Al final del `describe('usePreparacion', ...)` de `usePreparacion.test.tsx` (y en su `beforeEach` agregar
`window.localStorage.clear();`):

```tsx
    it('en una marca con capa propia agrega el inicio automático, y confirmarlo lo deja listo y recordado', async () => {
        simulado.revision = { ...TODO_LISTO, fabricante: 'xiaomi' };
        const { result } = renderHook(() => usePreparacion({ enTurno: true, señal: '' }));

        await waitFor(() => expect(result.current.pasos).toHaveLength(6));
        expect(result.current.visible).toBe(true);

        act(() => result.current.confirmar('inicio-automatico'));

        expect(result.current.pasos.find((paso) => paso.clave === 'inicio-automatico')?.listo).toBe(true);
        expect(result.current.visible).toBe(false);

        cleanup();
        const otra = renderHook(() => usePreparacion({ enTurno: true, señal: '' }));

        await waitFor(() => expect(otra.result.current.pasos).toHaveLength(6));
        expect(otra.result.current.pasos.find((paso) => paso.clave === 'inicio-automatico')?.listo).toBe(true);
    });

    it('confirmar otra clave no hace nada', async () => {
        simulado.revision = { ...TODO_LISTO, fabricante: 'xiaomi' };
        const { result } = renderHook(() => usePreparacion({ enTurno: false, señal: '' }));

        await waitFor(() => expect(result.current.pasos).toHaveLength(6));
        act(() => result.current.confirmar('bateria'));

        expect(result.current.pasos.find((paso) => paso.clave === 'inicio-automatico')?.listo).toBe(false);
    });
```

Implementación:

- `PreparacionDelTelefono.tsx`: prop opcional `alConfirmar?: (clave: ClaveDePreparacion) => void`. Si el paso no está
  listo y trae `confirmacion` y hay `alConfirmar`, pintar debajo del botón de arreglo un segundo
  `<Boton variante="contorno" chico className="separado" aria-describedby={idDetalle}>` con `paso.confirmacion`.
  Si `paso.boton` es null pero hay confirmación, igual se pinta la confirmación. Nada de color como único portador:
  el estado sigue en «Listo»/«Falta». Actualizar el comentario de cabecera.
- `usePreparacion.ts`: estado `const [inicioConfirmado, setInicioConfirmado] = useState(() => inicioAutomaticoConfirmado());`
  pasado como tercer argumento a `pasosDePreparacion(revision, captura, { inicioAutomaticoConfirmado: inicioConfirmado })`;
  `confirmar = useCallback((clave) => { if (clave !== 'inicio-automatico') return; confirmarInicioAutomatico(); setInicioConfirmado(true); }, [])`
  y devolverlo. Importar las dos funciones de `../preparacion` (el `vi.mock` del test usa `...real`, así que las
  reales quedan disponibles).
- `Terreno.tsx:93-98`: pasar `alConfirmar={preparacion.confirmar}`.
- `CHANGELOG.md`, bajo `## [Sin publicar]` → `### Agregado`, primera viñeta:
  `- **«Preparar este teléfono» guía el inicio automático en Xiaomi, Samsung, OPPO/realme/OnePlus y Huawei/Honor** (app 1.3.11). Esas marcas cierran la app en el bolsillo aunque Android ya no la optimice: la tarjeta suma el paso «Inicio automático» con qué tocar en esa marca, abre su pantalla cuando el teléfono la tiene (si no, la ficha de la app) y la persona confirma con «Ya lo activé»; ningún sistema deja leer ese ajuste, así que la confirmación se recuerda en el teléfono. Si falta, la tarjeta aparece al iniciar el turno. **Al desplegar:** nada en el servidor; va con el APK.`

Verificación: `bash $S/verificar.sh seg-guia-fabricante 4 '<VITEST>'` y
`bash $S/verificar.sh seg-guia-fabricante 4 '<TSC>'` (ambos exit 0).
Commit `--only` de los seis archivos.

## Tarea 5: verificación final

Sin cambios de código salvo lo que estas verificaciones obliguen a corregir (en un commit aparte).

- `bash $S/verificar.sh seg-guia-fabricante final '<JVM>'`
- `bash $S/verificar.sh seg-guia-fabricante final '<VITEST>'`
- `bash $S/verificar.sh seg-guia-fabricante final '~/bin/carga-segura seg-guia-vitest-terreno -- npx vitest run resources/app-terreno'`
- `bash $S/verificar.sh seg-guia-fabricante final '<TSC>'`
- `bash $S/verificar.sh seg-guia-fabricante final 'red-team-fuzzer .'` y
  `bash $S/verificar.sh seg-guia-fabricante final 'universal-pattern-detector --with-semgrep .'` (salida 1 = hallazgo
  alto, se corrige).

## Fuera de alcance

- Subir `versionName`/`versionCode` a 1.3.11 (lo hace quien publica el APK, coordinado con los demás carriles).
- Probar en teléfonos reales: si cada componente abre en cada versión de MIUI/HyperOS, One UI, ColorOS, EMUI/MagicOS
  sólo se valida en el equipo. Los tests prueban el orden, la resolución previa y la recaída.
- Leer el estado real del inicio automático (no hay API pública; nada de reflexión ni APIs ocultas de MIUI).
- `QUERY_ALL_PACKAGES`, vivo, Motorola, Google u otras marcas; manuales en `docs/` y el Pest/PHP del servidor.
- `terreno-nativo-bateria.test.ts` (batería en cada posición): no se toca.
- Push, PR, tags.

PLAN_LISTO
