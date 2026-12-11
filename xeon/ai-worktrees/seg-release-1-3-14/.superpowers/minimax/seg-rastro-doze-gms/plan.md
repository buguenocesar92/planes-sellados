# Plan: E2E del rastro con pantalla apagada — medir solo cuando el entorno es válido (#416)

## Objetivo
El E2E `e2e/android/rastro-pantalla-apagada.spec.ts:296` falla de forma intermitente con «puntos que nunca llegaron al servidor». El diagnóstico está en el issue #416, comentario 7413493277.

Qué pasa: Play Services (`com.google.android.gms.persistent`) se reinicia solo en el emulador después de apagar la pantalla y entrar en Doze. Mientras arranca, el proveedor fused queda unos 10 s sin lecturas y se pierde una fijación. La app recibió 36, entregó 36 y el servidor rechazó 0: la app y el servidor no tienen defecto.

El arreglo es del arnés, SIN relajar ningún umbral:
- un calentamiento en `beforeAll`, para que Play Services aplique su configuración fuera de la medición;
- una guarda de validez: si Play Services se reinició durante la medición, el rojo lo dice;
- un mensaje de pérdidas que no confunda;
- una forma determinista de reproducir el reinicio.

## Diagnóstico (archivo:línea, en f48a6343)
- `e2e/android/rastro-pantalla-apagada.spec.ts:348-354`: `apagarPantalla(); forzarDoze();` y la espera de `IDLE`. La medición empieza en `:362` (`const inicio = Date.now()`) y el inyector de fijaciones está en `:367-377`.
- `e2e/android/rastro-pantalla-apagada.spec.ts:528-537`: la guarda de Doze («no se midió lo que se dice») va ANTES de la aserción de pérdidas. La guarda nueva sigue ese mismo patrón. El mensaje de `:533-537` presenta `en_fijaciones` como si fueran las «llegadas», y no lo es: es una cifra informativa que también vale 0 en los runs verdes.
- `e2e/android/rastro-pantalla-apagada.spec.ts:230-256`: el `beforeAll`.
- `e2e/android/dispositivo.ts:282-292`: `procesoDeLaApp()` lee el PID con `pidof`. Hace falta la misma lectura para cualquier paquete.
- `e2e/android/medicion-del-rastro.ts:536-541,588-611`: los parámetros por entorno, con rango validado, y `parametrosDelRecorrido`.
- `e2e/tests/medicion-del-rastro.vitest.ts`: los tests unitarios del arnés (Vitest, entorno node).

## Patrones de diseño (Refactoring Guru)
No amerita un patrón GoF. El arreglo es de arnés de test: funciones puras (`validezDeLaMedicion`, `esperarPidEstable`, `pidDeLaSalidaDePidof`, `pidDelResultadoDePidof`) con sus efectos inyectados (`leer`, `ahora`, `dormir`), para probarlas con un reloj falso. Es inyección de dependencias por parámetro, no un patrón de la lista. Un Strategy o un State para el entorno del emulador sería sobreingeniería para tres guardas.

## Tarea 1 — Funciones puras: `validezDeLaMedicion`, `esperarPidEstable` y el parámetro `E2E_RASTRO_MATAR_GMS_EN_S`
En `e2e/android/medicion-del-rastro.ts`:

1. Exportar:
   ```ts
   export type EstadoDelEntorno = { pidGmsInicio: number | null; pidGmsFin: number | null; estadosDoze: Iterable<string> };
   export function validezDeLaMedicion(e: EstadoDelEntorno): string | null
   ```
   Devuelve `null` si la medición es válida. Si no, el motivo, comprobando en este orden:
   1. `pidGmsInicio === null`, con cualquier `pidGmsFin`: `'Play Services no corría al empezar la medición: no se midió lo que se dice'`
   2. `pidGmsFin !== pidGmsInicio`: `` `Play Services se reinició durante la medición (pid ${pidGmsInicio} → ${pidGmsFin ?? 'ninguno'}): el proveedor de ubicación del sistema estuvo caído y no se midió lo que se dice` ``
   3. algún estado de Doze distinto de `IDLE` y de `IDLE_MAINTENANCE`: `'el teléfono salió de Doze durante la medición: no se midió lo que se dice'`
2. Exportar:
   ```ts
   export async function esperarPidEstable(
     leer: () => number | null, ahora: () => number, dormir: (ms: number) => Promise<void>,
     opciones: { estableMs: number; topeMs: number; cadaMs: number },
   ): Promise<number>
   ```
   - Algoritmo fijo:
     1. `inicio = ahora()`, `ultimo = undefined`, `desde = inicio`;
     2. bucle: `pid = leer()`; si `pid !== ultimo`, entonces `ultimo = pid; desde = ahora()`; si `pid !== null && ahora() - desde >= estableMs`, devolver `pid`;
     3. si `ahora() - inicio >= topeMs`, lanzar;
     4. `await dormir(cadaMs)`.
   - Lee el PID cada `cadaMs`.
   - Devuelve el PID cuando lleva `estableMs` seguidos sin cambiar y sin ser `null`.
   - Un PID que cambia, o un `null`, reinicia la cuenta.
   - Si se llega a `topeMs` desde el inicio, lanza `Error('Play Services no se estabilizó tras el calentamiento: el emulador no está en condiciones de medir')`.
3. Agregar `matarGmsEnS: number` a `ParametrosDelRecorrido`:
   - se lee de `E2E_RASTRO_MATAR_GMS_EN_S`; por defecto `0`, que significa desactivado;
   - rango `{ minimo: 0, maximo: 3600 }` en la tabla de `:536-541`;
   - si es `> 0` y `>= segundos`, lanzar `` `E2E_RASTRO_MATAR_GMS_EN_S tiene que caer dentro del recorrido: ${matarGmsEnS} s no cabe en ${segundosDelRecorrido} s.` `` (literal: el local de `parametrosDelRecorrido` se llama `segundosDelRecorrido`; `segundos` es la función).
   - La variable vacía (`''`), como llega de un input de dispatch sin valor, cuenta como no definida y vale `0`. Comprobar que `segundos()` ya lo trata así. Si no, tratarlo así SOLO para esta variable.
4. Exportar `pidDeLaSalidaDePidof(salida: string): number | null`: `salida.trim() === ''` → `null`; un único entero → ese entero; más de un PID → `` Error(`hay más de un proceso: ${salida.trim()}`) ``; cualquier otra cosa → `` Error(`salida de pidof inesperada: ${salida.trim()}`) ``.
5. Exportar `pidDelResultadoDePidof(r: { status: number | null; stdout: string }): number | null`:
   - `status === 0` → `pidDeLaSalidaDePidof(stdout)`;
   - `status === 1` con `stdout.trim() === ''` → `null` (no corre);
   - cualquier otro caso (`status` null por timeout, 255, o 1 con salida) → `` Error(`adb pidof falló (status ${r.status}): no se sabe si el proceso corre`) ``.
6. En el test existente `parametrosDelRecorrido › sin variables usa la versión corta del CI` (`e2e/tests/medicion-del-rastro.vitest.ts:357-361`), agregar `matarGmsEnS: 0` al literal. Nada más de ese test cambia.

Tests nuevos (Vitest), en `e2e/tests/medicion-del-rastro.vitest.ts`. Agregar `validezDeLaMedicion`, `esperarPidEstable`, `pidDeLaSalidaDePidof` y `pidDelResultadoDePidof` al import de la línea 6:
```ts
describe('validezDeLaMedicion', () => {
  it('es válida con el mismo pid de Play Services y Doze profundo todo el rato', () => {
    expect(validezDeLaMedicion({ pidGmsInicio: 1527, pidGmsFin: 1527, estadosDoze: ['IDLE', 'IDLE_MAINTENANCE'] })).toBeNull();
  });
  it('no es válida si Play Services se reinició (pid distinto)', () => {
    expect(validezDeLaMedicion({ pidGmsInicio: 1527, pidGmsFin: 6670, estadosDoze: ['IDLE'] }))
      .toBe('Play Services se reinició durante la medición (pid 1527 → 6670): el proveedor de ubicación del sistema estuvo caído y no se midió lo que se dice');
  });
  it('no es válida si Play Services murió y no volvió', () => {
    expect(validezDeLaMedicion({ pidGmsInicio: 1527, pidGmsFin: null, estadosDoze: ['IDLE'] }))
      .toBe('Play Services se reinició durante la medición (pid 1527 → ninguno): el proveedor de ubicación del sistema estuvo caído y no se midió lo que se dice');
  });
  it('no es válida si Play Services no corría al empezar', () => {
    expect(validezDeLaMedicion({ pidGmsInicio: null, pidGmsFin: null, estadosDoze: ['IDLE'] }))
      .toBe('Play Services no corría al empezar la medición: no se midió lo que se dice');
  });
  it('si no corría al empezar, eso manda aunque al final sí corra', () => {
    expect(validezDeLaMedicion({ pidGmsInicio: null, pidGmsFin: 1234, estadosDoze: ['IDLE'] }))
      .toBe('Play Services no corría al empezar la medición: no se midió lo que se dice');
  });
  it('no es válida si el teléfono salió de Doze', () => {
    expect(validezDeLaMedicion({ pidGmsInicio: 1, pidGmsFin: 1, estadosDoze: new Set(['IDLE', 'ACTIVE']) }))
      .toBe('el teléfono salió de Doze durante la medición: no se midió lo que se dice');
  });
  it('el reinicio de Play Services manda sobre la salida de Doze', () => {
    expect(validezDeLaMedicion({ pidGmsInicio: 1, pidGmsFin: 2, estadosDoze: ['ACTIVE'] }))
      .toBe('Play Services se reinició durante la medición (pid 1 → 2): el proveedor de ubicación del sistema estuvo caído y no se midió lo que se dice');
  });
});

describe('esperarPidEstable', () => {
  // Reloj falso: `dormir` avanza el reloj; `leer` devuelve el pid según el instante.
  function reloj(pidEn: (t: number) => number | null) {
    let t = 0;
    return { leer: () => pidEn(t), ahora: () => t, dormir: async (ms: number) => { t += ms; } };
  }
  const OP = { estableMs: 15_000, topeMs: 90_000, cadaMs: 1_000 };

  it('un pid constante se devuelve tras 15 s estable', async () => {
    const r = reloj(() => 42);
    await expect(esperarPidEstable(r.leer, r.ahora, r.dormir, OP)).resolves.toBe(42);
    expect(r.ahora()).toBeGreaterThanOrEqual(15_000);
    expect(r.ahora()).toBeLessThan(17_000);
  });
  it('un pid que cambia reinicia la cuenta de 15 s', async () => {
    const r = reloj((t) => (t < 10_000 ? 1 : 2));
    await expect(esperarPidEstable(r.leer, r.ahora, r.dormir, OP)).resolves.toBe(2);
    expect(r.ahora()).toBeGreaterThanOrEqual(25_000);
  });
  it('un null no cuenta como estable', async () => {
    const r = reloj((t) => (t < 20_000 ? null : 7));
    await expect(esperarPidEstable(r.leer, r.ahora, r.dormir, OP)).resolves.toBe(7);
    expect(r.ahora()).toBeGreaterThanOrEqual(35_000);
  });
  it('si Play Services nunca aparece, al tope lanza el motivo', async () => {
    const r = reloj(() => null);
    await expect(esperarPidEstable(r.leer, r.ahora, r.dormir, OP))
      .rejects.toThrow('Play Services no se estabilizó tras el calentamiento: el emulador no está en condiciones de medir');
    expect(r.ahora()).toBeLessThanOrEqual(91_000);
  });
  it('estable justo al tope se devuelve', async () => {
    const r = reloj((t) => (t < 75_000 ? null : 9));
    await expect(esperarPidEstable(r.leer, r.ahora, r.dormir, OP)).resolves.toBe(9);
    expect(r.ahora()).toBe(90_000);
  });
  it('si nunca se estabiliza, al tope lanza el motivo', async () => {
    const r = reloj((t) => Math.floor(t / 5_000));
    await expect(esperarPidEstable(r.leer, r.ahora, r.dormir, OP))
      .rejects.toThrow('Play Services no se estabilizó tras el calentamiento: el emulador no está en condiciones de medir');
    expect(r.ahora()).toBeLessThanOrEqual(91_000);
  });
});

describe('pidDeLaSalidaDePidof', () => {
  it('vacía es que no corre', () => { expect(pidDeLaSalidaDePidof('')).toBeNull(); });
  it('un pid', () => { expect(pidDeLaSalidaDePidof('1527\n')).toBe(1527); });
  it('más de un pid lanza', () => { expect(() => pidDeLaSalidaDePidof('1527 1530')).toThrow('hay más de un proceso: 1527 1530'); });
  it('basura lanza', () => { expect(() => pidDeLaSalidaDePidof('abc')).toThrow('salida de pidof inesperada: abc'); });
});

describe('pidDelResultadoDePidof', () => {
  it('status 0 con un pid', () => { expect(pidDelResultadoDePidof({ status: 0, stdout: '1527\n' })).toBe(1527); });
  it('status 1 sin salida es que no corre', () => { expect(pidDelResultadoDePidof({ status: 1, stdout: '' })).toBeNull(); });
  it('status 255 lanza', () => { expect(() => pidDelResultadoDePidof({ status: 255, stdout: '' })).toThrow('adb pidof falló (status 255)'); });
  it('timeout (status null) lanza', () => { expect(() => pidDelResultadoDePidof({ status: null, stdout: '' })).toThrow('adb pidof falló (status null)'); });
  it('status 1 con salida lanza', () => { expect(() => pidDelResultadoDePidof({ status: 1, stdout: '1527' })).toThrow('adb pidof falló (status 1)'); });
});

describe('parametrosDelRecorrido: E2E_RASTRO_MATAR_GMS_EN_S', () => {
  it('por defecto está desactivado', () => { expect(parametrosDelRecorrido({}).matarGmsEnS).toBe(0); });
  it('vacía, como llega de un input de dispatch sin valor, está desactivada', () => {
    expect(parametrosDelRecorrido({ E2E_RASTRO_MATAR_GMS_EN_S: '' }).matarGmsEnS).toBe(0);
  });
  it('lee el segundo', () => { expect(parametrosDelRecorrido({ E2E_RASTRO_MATAR_GMS_EN_S: '8' }).matarGmsEnS).toBe(8); });
  it('rechaza un segundo fuera del recorrido', () => {
    expect(() => parametrosDelRecorrido({ E2E_RASTRO_SEGUNDOS: '180', E2E_RASTRO_MATAR_GMS_EN_S: '180' }))
      .toThrow('E2E_RASTRO_MATAR_GMS_EN_S tiene que caer dentro del recorrido: 180 s no cabe en 180 s.');
  });
});
```
Verificación (rojo antes, verde después):
`npx vitest run e2e/tests/medicion-del-rastro.vitest.ts`

## Tarea 2 — Integrar en el spec: calentamiento, guarda, mensaje y reproducción
1. **`e2e/android/dispositivo.ts`:**
   - Exportar `const PLAY_SERVICES = 'com.google.android.gms.persistent'`. Es un nombre de PROCESO, no de paquete: el paquete es `com.google.android.gms`.
   - Exportar `pidDe(proceso: string): number | null`.
     - Agregar `spawnSync` al `import` de `node:child_process` en `dispositivo.ts:1` (hoy solo trae `execFileSync`).
     - Cuerpo exacto:
       ```ts
       const r = spawnSync('adb', ['shell', 'pidof', proceso], { encoding: 'utf-8', timeout: topeDeAdbMs() });
       return pidDelResultadoDePidof({ status: r.status, stdout: r.stdout ?? '' });
       ``` Toda la decisión queda en esa función pura, que tiene tests: `pidDe` no lleva `try/catch`.
   - `procesoDeLaApp()` NO se toca: conserva su lógica y la usan otros sitios. Solo el código nuevo usa `pidDe`.
   - Exportar `export async function matarPlayServices(): Promise<void>`. Las pausas son `await new Promise((r) => setTimeout(r, 500))`, el patrón de `restaurarRed()` (`dispositivo.ts:125`):
     1. lee `const pid = pidDe(PLAY_SERVICES)`. Si es `null`, `throw new Error('no se pudo matar Play Services: no corre')`;
     2. `try { adb(['shell', 'am', 'crash', String(pid)]); } catch { /* el éxito se decide por el PID */ }`. `am crash` puede salir con 0 sin haber hecho nada, o con error habiendo matado el proceso;
     3. revisa `pidDe(PLAY_SERVICES)` cada 500 ms, hasta 10 s. Si el PID cambió o es `null`, terminó;
     4. si no, `try { adb(['shell', 'su', '0', 'kill', String(pid)]); } catch { /* ídem */ }` y verifica igual que en el paso 3;
     5. si el PID sigue igual: `` throw new Error(`no se pudo matar Play Services: el pid ${pid} sigue vivo`) ``.
     El éxito se decide por el PID, no por el código de salida. La rama del `Promise.all` la espera con `await`.
2. **Primera sentencia del `beforeAll`:** `test.setTimeout(420_000);`, inmediatamente después de `test.beforeAll(async () => {`. El comentario va en la línea SIGUIENTE a esa llamada, no antes. Comentario: el calentamiento suma hasta ~150 s (60 s en Doze más 90 s de espera de estabilidad) a lo que ya cuesta `restaurarRed()` + `abrirLaApp()`, y el tope de 240 s de `playwright.android.config.ts` cortaría con un timeout genérico.
3. **Al final del `beforeAll`, después de `abrirLaApp()`, el calentamiento:**
   ```ts
   const pidAntes = pidDe(PLAY_SERVICES);
   apagarPantalla(); forzarDoze();
   // Quedarse en Doze hasta que Play Services se reinicie (máx. 60 s), sondeando cada 1 s:
   for (let t = 0; t < 60 && pidDe(PLAY_SERVICES) === pidAntes; t += 1) { await esperar(1_000); }
   salirDeDoze(); encenderPantalla();
   const pidDespues = await esperarPidEstable(() => pidDe(PLAY_SERVICES), Date.now, esperar, { estableMs: 15_000, topeMs: 90_000, cadaMs: 1_000 });
   console.log(`RASTRO gms: calentamiento pid ${pidAntes ?? 'ninguno'} → ${pidDespues}`);
   ```
   Dato medido en el run 47340662464 (intento 1): entra en Doze a las 13:37:11.8–12.0, «Scheduling killing of process to refresh configuration» a las 13:37:13.775 y `gms.persistent` muere a las 13:37:19.48, unos 7.5 s después de entrar en Doze. Los 60 s de tope dan holgura de sobra; el sondeo sale en cuanto cambia el PID.
   ```ts
   ```
   Después del `console.log`, si Android se llevó la app junto con Play Services (FontsProvider, `dispositivo.ts:302-307`), relanzarla aquí, para que no aparezca la anotación «proceso relanzado» en las corridas verdes:
   ```ts
   if (procesoDeLaApp() !== webview.pid()) {
     await abrirLaApp();
   }
   ```
   `esperar` es el helper que ya existe en el spec. Comentario en español: #416, Play Services aplica una configuración pendiente con el primer apagado de pantalla y Doze, y se reinicia.
4. **En el test:**
   - `const pidGmsInicio = pidDe(PLAY_SERVICES);` ANTES de `apagarPantalla(); forzarDoze();` (hoy `:348`), después de medir el desfase. Así un reinicio provocado por ese mismo apagado y por Doze queda dentro de la ventana que vigila la guarda.
   - Agregar al arreglo del `Promise.all` este tercer elemento, literal y sin `return` temprano:
     ```ts
     (async () => {
       if (P.matarGmsEnS > 0) {
         await esperarHasta(inicio + P.matarGmsEnS * 1000);
         await matarPlayServices();
       }
     })(),
     ```
   - `const pidGmsFin = pidDe(PLAY_SERVICES);` en la misma línea lógica que el `estadosDoze.add(estadoDeDoze())` posterior al drenaje (hoy `:433`): después de que termina el drenaje y ANTES de `salirDeDoze()`.
   - `console.log(`RASTRO gms: medición pid ${pidGmsInicio ?? 'ninguno'} → ${pidGmsFin ?? 'ninguno'}`)`.
5. **La guarda:**
   - Borrar la aserción de Doze de `:528-531`.
   - Insertar `expect(validezDeLaMedicion({ pidGmsInicio, pidGmsFin, estadosDoze }), 'el entorno de la medición no fue válido').toBeNull();` justo DESPUÉS del `console.log` de `RASTRO filas` (hoy `:481-486`) y ANTES del comentario «10. El diagnóstico» (hoy `:498`). A esa altura el adjunto `medicion-del-rastro` y los logs ya están escritos, y la guarda corre antes de `diagnosticarElRastro`, que habla con el WebView y puede fallar si Android se lleva la app junto con Play Services.
6. **El mensaje de pérdidas (`:533-537`):** el segundo argumento pasa a ser exactamente
   ```ts
   `${medicion.perdidas.length} de ${fijaciones.length} fijaciones sin fila en el servidor (índices: ${medicion.perdidas.map((p) => fijaciones.findIndex((f) => f.enviadaEnMs === p.enviadaEnMs) + 1).join(', ')}); `
   + `informativo: en_fijaciones=${clasificacion.enFijaciones} cercanas=${clasificacion.cercanas} `
   + `desvio_max_m=${clasificacion.desvioMaximoCercanasM} ajenas=${clasificacion.ajenas}`
   ```
   Sin coordenadas. El `+1` es el índice en `puntos`, porque el inyector arranca en `i = 1`. La aserción en sí (`toEqual([])`) no cambia.
7. **`tests/Feature/PuertaDelEmuladorAndroidCiTest.php:475-490`:** agregar `'E2E_RASTRO_MATAR_GMS_EN_S'` al arreglo del `foreach` (`:480`), para que los dos pasos del emulador la lleven. En ese mismo test, comprobar además, leyendo el workflow como `RunnersPropiosDelCiTest.php:99`:
   - `$e2eConLaAccion['env']['E2E_RASTRO_MATAR_GMS_EN_S']` es exactamente `'${{ inputs.rastro_matar_gms_en_s }}'`, y nunca un número fijo, que mataría Play Services en todas las corridas;
   - `['on']['workflow_dispatch']['inputs']['rastro_matar_gms_en_s']` existe, con `type` `string` y `default` `''`. Ese test y `RunnersPropiosDelCiTest` se verifican en el job Pest de GitHub: el constructor no tiene Docker.
8. **`.github/workflows/ci.yml`, cambio acotado y único permitido en ese archivo:**
   - Agregar el input de `workflow_dispatch` `rastro_matar_gms_en_s` (`type: string`, `default: ''`, descripción «Segundo del recorrido en que el E2E del rastro mata Play Services, para reproducir #416. Vacío: no se mata»).
   - Agregar `E2E_RASTRO_MATAR_GMS_EN_S: ${{ inputs.rastro_matar_gms_en_s }}` al bloque `env:` de los DOS pasos del emulador, junto a `E2E_RASTRO_SIN_RED_S`.
   - NUNCA interpolar el input dentro de un `run:`: solo va por `env:`, y `segundos()` lo valida como entero.
   - `actionlint` en verde.
9. **Candado de la integración**, en `e2e/tests/medicion-del-rastro.vitest.ts`. Escribirlo y verlo en ROJO antes de tocar el spec. El test `describe('rastro-pantalla-apagada.spec.ts: orden de la integración (#416)')` lee el spec con `readFileSync` (ruta resuelta desde `import.meta.url` o `__dirname`, como haga el repo) y comprueba con `indexOf`:
   - `inicioDelTest = texto.indexOf("test('con la pantalla apagada")`, con `> -1`. Todas las búsquedas siguientes usan `indexOf(aguja, inicioDelTest)` y exigen `> inicioDelTest`: así nunca toman la DEFINICIÓN de una función (por ejemplo `async function diagnosticarElRastro(` en `:175`);
   - dentro del test: `pidDe(PLAY_SERVICES)` < `apagarPantalla();` < `const inicio = Date.now()`;
   - dentro del test: `validezDeLaMedicion(` < `diagnosticarElRastro(` < `medicion.perdidas,`;
   - que no aparezca el texto `e === 'IDLE' || e === 'IDLE_MAINTENANCE'`;
   - que `matarPlayServices()` aparezca una sola vez y que, en los 200 caracteres anteriores, esté `P.matarGmsEnS > 0`;
   - en el `beforeAll` (desde `test.beforeAll(async () => {` hasta el siguiente `test.afterEach(`):
     - el texto que sigue a `test.beforeAll(async () => {` cumple `/^\s*test\.setTimeout\(420_000\);/`;
     - `await abrirLaApp();` < `esperarPidEstable(` < `procesoDeLaApp() !== webview.pid()`.
   - las agujas `const pidGmsInicio = pidDe(PLAY_SERVICES)` y `const pidGmsFin = pidDe(PLAY_SERVICES)` aparecen exactamente una vez cada una.
10. **Prohibido:** tocar los umbrales, `retries`, los `P.*` por defecto, otras partes de `ci.yml`, el código de la app (`android/`, `resources/`) o el servidor.

Verificación (literal):
- `npx vitest run e2e/tests/medicion-del-rastro.vitest.ts`
- `bash -c 'cd e2e && npx tsc --noEmit'`
- `taskset -c 0-3 actionlint .github/workflows/ci.yml`

## Aceptación en GitHub (la hace el arquitecto tras publicar la rama)
Todos los comandos se escriben así: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh <comando> -R Graneros-Municipalidad/seguridad-graneros`.
1. `gh variable get RUNNER_CI`.
2. En el run del PR: Pest en verde, incluidos `PuertaDelEmuladorAndroidCiTest` y `RunnersPropiosDelCiTest`.
3. **5 corridas en verde** del job «E2E del APK en emulador Android» sin `E2E_RASTRO_MATAR_GMS_EN_S`, en `ubuntu-4-cores` (`RUNNER_ANDROID`):
   - si `RUNNER_CI` NO es `xeon`: la corrida del run del PR más 4 `gh run rerun <run-id> --job <job-databaseId>` sobre ese run;
   - si es `xeon`: `gh workflow run ci.yml --ref <rama> -f runner=github`, sin el input, más 4 reruns de ese run. El run del PR queda solo para Pest;
   - en cada log, comprobar el runner y que `RASTRO gms: medición pid X → X` muestra el mismo PID. Anotar también `RASTRO gms: calentamiento pid A → B` y si `A ≠ B`. Si en ninguna de las 5 cambió, el informe dice «calentamiento sin reinicio observado, verde no atribuible al arreglo» y #416 queda abierto.
4. **1 corrida en rojo** con `gh workflow run ci.yml --ref <rama> -f runner=github -f rastro_matar_gms_en_s=8`:
   - tiene que caer con «Play Services se reinició durante la medición» y NO con el de pérdidas;
   - antes del emulador corre Pest completo (~40 min);
   - un dispatch de la misma rama en curso se cancela (`concurrency: ci-${{ github.ref }}`), así que se lanza después de que terminen las corridas del punto 3;
   - nunca se repite con un rerun para buscar verdes, porque el rerun hereda el input.
5. Si alguna de las 5 da rojo por la guarda de Play Services, el calentamiento no alcanza: se vuelve a planificar, sin subir topes.

## Fuera de alcance
- Un respaldo con `LocationManager.GPS_PROVIDER` en la app, para cubrir un reinicio de Play Services en un teléfono real. Es una tarea aparte, si César la pide.
- El runner del job: `RUNNER_ANDROID=ubuntu-4-cores` ya se aprobó el 3-dic.
- El otro modo de fallo, el reinicio de `system_server` del run 47007157218, que ocurrió en un runner estándar.

## Reglas para el constructor
- Sin Docker. Sin push (lo hace el arquitecto). Sin `CARGA_MAX_TRABAJOS`. No editar `verificacion.txt` a mano ni la skill. No leer `.env`.
- `npm ci` (raíz y `e2e/`) por `~/bin/carga-segura` si faltan `node_modules`.
- Commit por tarea con `git -c core.fsmonitor=false commit --only -m "…" -- <rutas>`, en español, sin atribución a IA. Sin push.

## Sellado sin nueva crítica
Se sella con `ARQ_CRITICA_PLAN=0` por decisión del coordinador (Brain, 4-dic). La crítica de Opus convergió en 6 rondas: las 5 primeras con objeciones de fondo, todas corregidas aquí. La 6.ª trajo tres ajustes, también incorporados: el sondeo en Doze con el retraso medido, el candado de unicidad de las lecturas de PID y la atribución del calentamiento en la aceptación. Prioridad: #416 entra hoy para destrabar la release #415.

PLAN_LISTO
