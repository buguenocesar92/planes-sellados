# Plan seg-e2e-doze: E2E del rastro nativo con pantalla apagada, Doze y corte de red

Repo: seguridad-graneros (municipal). Worktree `/home/cesar/ai-worktrees/seg-e2e-doze`, rama
`feature/claude-seg-e2e-doze-20261128` (desde develop 960f1b52). Solo se agregan pruebas, helpers de prueba, CI y
documentación: **no se toca código de la app, del APK ni del servidor**.

## Diagnóstico

- `e2e/android/terreno-apk.spec.ts:362-364` es lo único que el emulador comprueba del rastro nativo: lee
  `RastroNativo.estado` y nada más ("no se arranca la captura ni se sube nada"). Nadie prueba que los puntos lleguen
  al servidor con la pantalla apagada, en Doze ni tras un corte de red.
- `e2e/playwright.android.config.ts:5-6`: `testDir: './android'`, `testMatch: /.*\.spec\.ts/`, `workers: 1`,
  `retries: 1`, `timeout: 240_000`. Un spec nuevo en `e2e/android/` lo corre el job `e2e-android` sin tocar
  `tools/e2e-android/correr.sh` (que ejecuta `npx playwright test --config playwright.android.config.ts`, y hereda
  el entorno del paso). Orden alfabético: `rastro-…` corre antes que `terreno-apk.spec.ts`, cuyo `beforeAll`
  (`terreno-apk.spec.ts:241-264`) ya hace `pm clear`, `restaurarRed()` y vuelve a sembrar: no depende del spec nuevo.
- `.github/workflows/ci.yml:1028-1047`: job `e2e-android`, `timeout-minutes: 45`, ~20 min en frío. Dos caminos que
  corren el E2E: `E2E del APK en el emulador` (reactivecircus, ci.yml:1371-1395, `env: E2E_FOTO: 0`) y `E2E del APK
  en el emulador horneado` (Xeon, ci.yml:1400-1404, mismo `env`). `tests/Feature/PuertaDelEmuladorAndroidCiTest.php:384`
  exige que `E2E_FOTO` sea igual en los dos; `pasosDelEmulador()` (:201) y `posicionDelPaso()` (:350) sirven para
  el test nuevo. El filtro `cambios-terreno` (ci.yml:1022) ya incluye `e2e/android/`.
- Helpers que se reutilizan: `e2e/android/dispositivo.ts` `adb()` (:25), `fijarPosicion(lng, lat)` (:30, `adb emu
  geo fix`), `cortarRed()` (:39, quita `adb reverse` y apaga wifi/datos), `restaurarRed()` (:74, espera red por
  defecto), `PAQUETE` (:5), `procesoDeLaApp()` (:137), `logcatSinTokens()` (:125). `e2e/android/servidor.ts`
  `TURNO_DEL_PATRULLERO` (:30, no exportado), `liberarElTurnoDelPatrullero()` (:69). `e2e/tests/terreno-acceso.ts:14`
  `sembrarPatrullero()` (turno abierto con el vehículo `E2E-PWA`). `e2e/tests/interruptor.ts:13`
  `conInterruptorEncendido(nombre)` (enciende en `beforeAll` y restaura en `afterAll`). `e2e/tests/tinker.ts:17`
  `enLaAplicacion(php)` (en CI `php artisan tinker`, local `E2E_CONTENEDOR`/compose).
- Interruptores: `config/features.php:204` `rastro-nativo-de-terreno`, `:214` `rastro-nativo-captura`, ambos nacen
  apagados. El turno los anuncia en `app/Http/Controllers/Api/PatrulleroController.php:1578-1581` (`rastro_nativo`,
  `rastro_captura_nativa` solo con los dos). `config/despacho.php:139` `rastro_latido_s` (0 por defecto,
  `.env.example:334`): con latido > 0 la misma coordenada entra varias veces y la cuenta de duplicados no vale.
- Lado nativo: `ServicioDeRastro.java:218-219` pide lecturas `PRIORITY_HIGH_ACCURACY` cada
  `ReglasDeCaptura.INTERVALO_MS = 1_000` con filtro `METROS_ENTRE_PUNTOS = 25` m (`ReglasDeCaptura.java:7,10`):
  cada `geo fix` a más de 25 m del anterior produce **una** lectura; repetir la misma coordenada no produce otra.
  `START_STICKY` (:188). `CanalDelRastro.java:219-283` encola y dispara la pasada; `ReglasDeSubida.java:12`
  `ESPERA_ENTRE_LOTES_MS = 5_000` (retraso esperado con red ≈ 5-10 s), backoff tras fallo hasta 60 s (:29-30,99)
  y `volvioLaRed()` (`CanalDelRastro.java:316`) vacía al volver la red. `RastroNativoPlugin.java:250-262`: el
  informe trae `estado` (`"activo"` = `SubidaDeRastro.ACTIVO`, `SubidaDeRastro.java:58`), `pendientes`,
  `recibidos`, `entregados`, `rechazados`, `descartados`, `ultimoEnvioEn`, `captura` (bool).
- Servidor: `POST /api/patrullero/ubicacion/lote` (`routes/api.php:191`, `PatrulleroController.php:784`) guarda en
  `posiciones_vehiculo`: `registrado_en` = hora de la LECTURA en el teléfono (timestamp, precisión de segundo,
  `crear_posiciones_patrulla.php:33`), `created_at` = hora de recepción (`Vehiculo::registrarRastro`, `$ahora = now()`).
  Coordenadas `decimal(10,7)`. Índice único `posiciones_vehiculo_lectura_unica` (turno, vehículo, registrado_en,
  lat, lng) (`2026_11_17_120000_lectura_unica_en_posiciones_vehiculo.php`): un lote reenviado no duplica filas, así
  que "duplicado" en esta prueba significa **más de una fila para la misma fijación** (dos capas enviando, o lecturas
  repetidas), no la misma fila dos veces. `docs/DESPLIEGUE.md:1609` («Rastro nativo») y `:1674` («Captura propia»)
  son el runbook de terreno; ahí va la versión larga manual.
- Verificación local de base (corrida por el arquitecto antes de sellar): `cd e2e && npx tsc --noEmit -p .` → 0;
  `npx playwright test -c playwright.android.config.ts --list` → "Total: 7 tests in 1 file"; `actionlint -ignore
  SC2012 .github/workflows/ci.yml` → 0 (SC2012 es un aviso info previo en ci.yml:1264, ajeno a este plan).
- **Correr el emulador en local no es viable en este carril** (decisión del arquitecto, prioridad APK 1.3.11): exige
  compilar el APK de depuración con la PKI efímera, levantar MariaDB + Laravel + Reverb + proxy TLS de este árbol y el
  emulador, con el Xeon a carga ~16. La verificación local es estática (tsc, vitest de la lógica pura, `--list`,
  actionlint, Pest de la puerta del CI). La corrida real queda para el job `e2e-android` del CI.

## Patrones de diseño (Refactoring Guru)

**No.** Es una prueba E2E con helpers procedurales; lo único con lógica (emparejar fijaciones con filas y medir
retraso/pérdida/duplicados, y leer los parámetros) se separa en un módulo puro y testeable, que es una extracción de
función, no un patrón de diseño.

## Tarea 1: módulo puro de medición y parámetros, con su test (TDD)

Archivos: crear `e2e/android/medicion-del-rastro.ts` y `e2e/tests/medicion-del-rastro.vitest.ts`.
El sufijo `.vitest.ts` en `e2e/tests/` lo recoge `vitest.config.ts` (include `'e2e/tests/**/*.vitest.{ts,tsx}'`) y
Playwright no. El módulo NO importa nada (ni Playwright ni node:child_process).

Contrato exacto de `e2e/android/medicion-del-rastro.ts`:

```ts
export type Coordenada = { latitud: number; longitud: number };
export type Fijacion = Coordenada & { enviadaEnMs: number };          // reloj del host al hacer `geo fix`
export type FilaDelServidor = Coordenada & { registradoEnMs: number; recibidoEnMs: number }; // registrado_en / created_at
export type VentanaSinRed = { desdeMs: number; hastaMs: number };       // corte .. red confirmada (reloj del host)
export type OpcionesDeMedicion = { desfaseDelTelefonoMs: number; margenAntesDelCorteMs: number; toleranciaGrados: number };
export type Medicion = {
  fijaciones: number; filas: number; conRed: number; sinRed: number;
  perdidas: Fijacion[]; duplicadas: Fijacion[];
  retrasoMaximoConRedS: number; retrasoP95ConRedS: number; retrasoMaximoTrasLaRedS: number;
};
export type ParametrosDelRecorrido = {
  segundos: number; corteEnS: number; sinRedS: number; cadaS: number;
  drenajeS: number; retrasoMaximoS: number; sinExencion: boolean;
};
export function recorrido(n: number, origen: Coordenada, pasoGrados?: number): Coordenada[];
export function medirRastro(fijaciones: Fijacion[], filas: FilaDelServidor[], ventana: VentanaSinRed | null, opciones: OpcionesDeMedicion): Medicion;
export function parametrosDelRecorrido(entorno: Record<string, string | undefined>): ParametrosDelRecorrido;
```

Reglas:
- `recorrido`: `n` entero 1..2000 (si no, `throw new Error`); `pasoGrados` por defecto `0.0004` (~44 m de latitud,
  > 25 m del filtro nativo); punto `i` = `{ latitud: round7(origen.latitud + i * pasoGrados), longitud: round7(origen.longitud) }`
  con `round7(x) = Math.round(x * 1e7) / 1e7` (la precisión de la columna).
- `medirRastro`: una fila corresponde a una fijación si `|Δlat| <= toleranciaGrados && |Δlng| <= toleranciaGrados`.
  Fijación sin fila → `perdidas`; con más de una → `duplicadas`. Retraso de una fijación (s) =
  `(min(recibidoEnMs) - (registradoEnMs_de_esa_fila - desfaseDelTelefonoMs)) / 1000`, con `max(0, …)`. Una fijación es
  "sin red" si `ventana !== null && enviadaEnMs >= ventana.desdeMs - margenAntesDelCorteMs && enviadaEnMs <= ventana.hastaMs`;
  el resto es "con red". `retrasoMaximoConRedS` y `retrasoP95ConRedS` (nearest-rank: orden ascendente, índice
  `Math.ceil(0.95 * n) - 1`) sobre las con red que llegaron; `retrasoMaximoTrasLaRedS` = máx de
  `max(0, recibidoEnMs - ventana.hastaMs) / 1000` sobre las sin red que llegaron. Sin datos → 0. Filas que no
  corresponden a ninguna fijación se cuentan en `filas` y no fallan nada.
- `parametrosDelRecorrido`: variables `E2E_RASTRO_SEGUNDOS` (def. 180, 60..3600), `E2E_RASTRO_CORTE_EN_S` (def. 60,
  0..3600), `E2E_RASTRO_SIN_RED_S` (def. 60, 0..1800), `E2E_RASTRO_CADA_S` (def. 5, 2..60), `E2E_RASTRO_DRENAJE_S`
  (def. 120, 30..900), `E2E_RASTRO_RETRASO_MAX_S` (def. 15, 1..120), `E2E_RASTRO_SIN_EXENCION` (`'1'` → true).
  Valor vacío o ausente = defecto; valor que no sea entero `/^\d+$/` o fuera de rango → `throw new Error` que nombre
  la variable. Si `sinRedS > 0` y `corteEnS + sinRedS >= segundos` → `throw` (el corte tiene que terminar dentro
  del recorrido).

Test COMPLETO (`e2e/tests/medicion-del-rastro.vitest.ts`):

```ts
/**
 * @vitest-environment node
 */
import { describe, expect, it } from 'vitest';

import { medirRastro, parametrosDelRecorrido, recorrido } from '../android/medicion-del-rastro';
import type { Fijacion, FilaDelServidor } from '../android/medicion-del-rastro';

const OPCIONES = { desfaseDelTelefonoMs: 0, margenAntesDelCorteMs: 15_000, toleranciaGrados: 1e-5 };

function fila(f: Fijacion, registradoEnMs: number, recibidoEnMs: number): FilaDelServidor {
  return { latitud: f.latitud, longitud: f.longitud, registradoEnMs, recibidoEnMs };
}

describe('recorrido', () => {
  it('avanza en latitud con pasos mayores que el filtro de 25 m y redondea a 7 decimales', () => {
    const puntos = recorrido(3, { latitud: -34.07, longitud: -70.73 });

    expect(puntos).toEqual([
      { latitud: -34.07, longitud: -70.73 },
      { latitud: -34.0696, longitud: -70.73 },
      { latitud: -34.0692, longitud: -70.73 },
    ]);
    // 0,0004° de latitud son ~44 m.
    expect((puntos[1].latitud - puntos[0].latitud) * 111_000).toBeGreaterThan(25);
  });

  it('rechaza cantidades fuera de rango', () => {
    expect(() => recorrido(0, { latitud: -34.07, longitud: -70.73 })).toThrow();
    expect(() => recorrido(2001, { latitud: -34.07, longitud: -70.73 })).toThrow();
    expect(() => recorrido(1.5, { latitud: -34.07, longitud: -70.73 })).toThrow();
  });
});

describe('medirRastro', () => {
  const base = 1_800_000_000_000;
  const fijaciones: Fijacion[] = recorrido(4, { latitud: -34.07, longitud: -70.73 })
    .map((c, i) => ({ ...c, enviadaEnMs: base + i * 5_000 }));

  it('sin corte: retraso máximo y p95 sobre todas, sin pérdidas ni duplicados', () => {
    const filas = fijaciones.map((f, i) => fila(f, f.enviadaEnMs, f.enviadaEnMs + (i + 1) * 2_000));
    const m = medirRastro(fijaciones, filas, null, OPCIONES);

    expect(m.perdidas).toEqual([]);
    expect(m.duplicadas).toEqual([]);
    expect(m.conRed).toBe(4);
    expect(m.sinRed).toBe(0);
    expect(m.retrasoMaximoConRedS).toBeCloseTo(8);
    expect(m.retrasoP95ConRedS).toBeCloseTo(8);
    expect(m.retrasoMaximoTrasLaRedS).toBe(0);
  });

  it('detecta la fijación perdida y la duplicada', () => {
    const filas = [
      fila(fijaciones[0], fijaciones[0].enviadaEnMs, fijaciones[0].enviadaEnMs + 1_000),
      fila(fijaciones[1], fijaciones[1].enviadaEnMs, fijaciones[1].enviadaEnMs + 1_000),
      fila(fijaciones[1], fijaciones[1].enviadaEnMs + 1_000, fijaciones[1].enviadaEnMs + 2_000),
      fila(fijaciones[3], fijaciones[3].enviadaEnMs, fijaciones[3].enviadaEnMs + 1_000),
    ];
    const m = medirRastro(fijaciones, filas, null, OPCIONES);

    expect(m.perdidas).toEqual([fijaciones[2]]);
    expect(m.duplicadas).toEqual([fijaciones[1]]);
    expect(m.filas).toBe(4);
  });

  it('las fijaciones del corte (y las del margen previo) se miden contra la vuelta de la red, no contra el umbral', () => {
    // Corte de base+10 s a base+20 s con margen de 5 s: 5, 10 y 15 s son «sin red»; 0 s es «con red».
    const ventana = { desdeMs: base + 10_000, hastaMs: base + 20_000 };
    const filas = fijaciones.map((f) => fila(f, f.enviadaEnMs, Math.max(f.enviadaEnMs + 3_000, base + 26_000)));
    const m = medirRastro(fijaciones, filas, ventana, { ...OPCIONES, margenAntesDelCorteMs: 5_000 });

    expect(m.sinRed).toBe(3); // 5 s, 10 s y 15 s
    expect(m.conRed).toBe(1); // 0 s
    expect(m.retrasoMaximoConRedS).toBeCloseTo(26);
    expect(m.retrasoMaximoTrasLaRedS).toBeCloseTo(6);
  });

  it('corrige el desfase del reloj del teléfono', () => {
    const filas = fijaciones.map((f) => fila(f, f.enviadaEnMs + 3_000, f.enviadaEnMs + 4_000));
    const m = medirRastro(fijaciones, filas, null, { ...OPCIONES, desfaseDelTelefonoMs: 3_000 });

    expect(m.retrasoMaximoConRedS).toBeCloseTo(4);
  });

  it('ignora filas ajenas y tolera el redondeo de la columna', () => {
    const filas = [
      { latitud: -34.0672, longitud: -70.7271, registradoEnMs: base, recibidoEnMs: base + 1_000 },
      ...fijaciones.map((f) => ({ ...fila(f, f.enviadaEnMs, f.enviadaEnMs + 1_000), latitud: f.latitud + 4e-6 })),
    ];
    const m = medirRastro(fijaciones, filas, null, OPCIONES);

    expect(m.perdidas).toEqual([]);
    expect(m.filas).toBe(5);
  });
});

describe('parametrosDelRecorrido', () => {
  it('sin variables usa la versión corta del CI', () => {
    expect(parametrosDelRecorrido({})).toEqual({
      segundos: 180, corteEnS: 60, sinRedS: 60, cadaS: 5, drenajeS: 120, retrasoMaximoS: 15, sinExencion: false,
    });
  });

  it('acepta la versión larga manual de 30 min con 5 min sin red', () => {
    const p = parametrosDelRecorrido({ E2E_RASTRO_SEGUNDOS: '1800', E2E_RASTRO_CORTE_EN_S: '600', E2E_RASTRO_SIN_RED_S: '300', E2E_RASTRO_SIN_EXENCION: '1' });

    expect(p.segundos).toBe(1800);
    expect(p.sinRedS).toBe(300);
    expect(p.sinExencion).toBe(true);
  });

  it('rechaza valores no enteros, fuera de rango o un corte que no termina dentro del recorrido', () => {
    expect(() => parametrosDelRecorrido({ E2E_RASTRO_SEGUNDOS: '3m' })).toThrow(/E2E_RASTRO_SEGUNDOS/);
    expect(() => parametrosDelRecorrido({ E2E_RASTRO_CADA_S: '1' })).toThrow(/E2E_RASTRO_CADA_S/);
    expect(() => parametrosDelRecorrido({ E2E_RASTRO_SEGUNDOS: '120', E2E_RASTRO_CORTE_EN_S: '60', E2E_RASTRO_SIN_RED_S: '60' })).toThrow();
  });
});
```

Verificación (rojo primero, con el test escrito y el módulo sin crear; luego verde):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-doze 1 --rojo 'npx vitest run e2e/tests/medicion-del-rastro.vitest.ts'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-doze 1 'npx vitest run e2e/tests/medicion-del-rastro.vitest.ts'
```

Aceptación: el rojo falla por el módulo ausente; el verde pasa los 10 casos (exit 0). Commit:
`git commit --only -- e2e/android/medicion-del-rastro.ts e2e/tests/medicion-del-rastro.vitest.ts`.

## Tarea 2: helpers de dispositivo y servidor

Archivos: modificar `e2e/android/dispositivo.ts` y `e2e/android/servidor.ts` (solo agregar exportaciones; no cambiar
las existentes).

`dispositivo.ts` (todas con `adb([...])`, sin shell interpolado):
- `apagarPantalla(): void` → `['shell','input','keyevent','KEYCODE_SLEEP']`.
- `encenderPantalla(): void` → `KEYCODE_WAKEUP` y luego `['shell','wm','dismiss-keyguard']`.
- `forzarDoze(): void` → `['shell','dumpsys','battery','unplug']`, `['shell','dumpsys','deviceidle','enable','deep']`,
  `['shell','dumpsys','deviceidle','force-idle','deep']`.
- `estadoDeDoze(): string` → `adb(['shell','dumpsys','deviceidle','get','deep']).trim()`.
- `salirDeDoze(): void` → `deviceidle unforce` y `battery reset`, cada uno en su `try/catch` (se llama en `finally`).
- `eximirDeOptimizacion(eximir: boolean): void` → `['shell','dumpsys','deviceidle','whitelist', `${eximir ? '+' : '-'}${PAQUETE}`]`.
  Comentario: producción exige «sin optimización de batería» (docs/DESPLIEGUE.md:1618), por eso la prueba lo replica
  por defecto; `E2E_RASTRO_SIN_EXENCION=1` mide el caso sin exención.
- `relojDelTelefonoMs(): number` → `Number.parseInt(adb(['shell','date','+%s']).trim(), 10) * 1000`; si no es
  finito, `throw`.

`servidor.ts`:
- Importar `type { FilaDelServidor } from './medicion-del-rastro'`.
- `posicionesDelTurnoDesde(desdeMs: number): FilaDelServidor[]`: si `!Number.isSafeInteger(desdeMs) || desdeMs <= 0`
  → `throw` (el valor se interpola en PHP que Tinker ejecuta). PHP exacto (unido con `' '`):
  ```
  TURNO_DEL_PATRULLERO,
  `$desde = Carbon\\Carbon::createFromTimestampMs(${desdeMs})->setTimezone(config("app.timezone"));`,
  '$filas = App\\Models\\PosicionVehiculo::where("turno_id", $turno->id)->where("registrado_en", ">=", $desde)->orderBy("registrado_en")->get(["latitud","longitud","registrado_en","created_at"])->map(fn ($f) => [(float) $f->latitud, (float) $f->longitud, $f->registrado_en->getTimestampMs(), $f->created_at->getTimestampMs()])->values();',
  'echo "@@JSON@@".json_encode($filas);',
  ```
  Parsear lo que sigue a `@@JSON@@` (si falta el marcador, `throw` con la salida) y mapear cada
  `[lat, lng, reg, rec]` a `{ latitud, longitud, registradoEnMs, recibidoEnMs }`. El `setTimezone` es obligatorio:
  sin él el `where` compara en UTC contra una columna en la zona de la app.
- `latidoDelRastroS(): number` → `enLaAplicacion('echo "@@N@@".(int) config("despacho.rastro_latido_s");')`, parsear
  el entero tras `@@N@@`.

Verificación:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-doze 2 'cd e2e && npx tsc --noEmit -p .'
```

Aceptación: exit 0. Commit `git commit --only -- e2e/android/dispositivo.ts e2e/android/servidor.ts`.

## Tarea 3: el spec `e2e/android/rastro-pantalla-apagada.spec.ts`

Crear el spec. No importar nada de `terreno-apk.spec.ts` ni modificarlo. Estructura obligatoria:

- Imports: `_android as android, expect, test` y tipos de `@playwright/test`; `claveDeLasCuentasDemo` de
  `../tests/credenciales`; `patrullero, sembrarPatrullero` de `../tests/terreno-acceso`; `conInterruptorEncendido` de
  `../tests/interruptor`; los helpers de `./dispositivo` y `./servidor` (Tarea 2); `medirRastro,
  parametrosDelRecorrido, recorrido` de `./medicion-del-rastro`.
- Nivel de módulo: `test.describe.configure({ mode: 'serial' });`
  `const P = parametrosDelRecorrido(process.env);`
  `conInterruptorEncendido('rastro-nativo-de-terreno'); conInterruptorEncendido('rastro-nativo-captura');`
  (declarados ANTES del `beforeAll` propio, para que el turno ya los anuncie al entrar).
  `const ORIGEN = { latitud: -34.0700, longitud: -70.7300 }` (dentro de `despacho.bbox_terreno`, distinto de la
  posición -34.0672/-70.7271 que usa terreno-apk).
- `PERMISOS`: los mismos cinco de `terreno-apk.spec.ts:20-26` (incluye `ACCESS_BACKGROUND_LOCATION`).
- `beforeAll`: `sembrarPatrullero(); liberarElTurnoDelPatrullero(); await restaurarRed();`
  `if (latidoDelRastroS() !== 0) throw new Error('RASTRO_LATIDO_S distinto de 0: el latido suma filas con la misma coordenada y la cuenta de duplicados no vale. Correr con RASTRO_LATIDO_S=0.');`
  dispositivo = `(await android.devices())[0]` (error claro si no hay); `pm clear`; `pm grant` de cada permiso;
  `eximirDeOptimizacion(!P.sinExencion)`; `fijarPosicion(ORIGEN.longitud, ORIGEN.latitud)`; `adb logcat -c`;
  abrir la app (`am start -W -n ${PAQUETE}/.MainActivity`, `dispositivo.webView({ pkg: PAQUETE }, { timeout: 60_000 })`,
  `page()`).
- Función local `pagina()`: si la vista está cerrada, toma `contexto.pages().find(p => !p.isClosed())` o
  `await contexto.waitForEvent('page', { timeout: 30_000 })` (Android recrea MainActivity por overlays del sistema,
  ver comentario de `terreno-apk.spec.ts:59-84`); si el proceso cambió (`procesoDeLaApp() !== webview.pid()`),
  vuelve a abrir la app y engancha el WebView nuevo, anotando `test.info().annotations`.
- Función local `estadoDelRastro()`: `(await pagina()).evaluate(() => (window as unknown as { Capacitor: { nativePromise: (p: string, m: string, o: object) => Promise<Record<string, unknown>> } }).Capacitor.nativePromise('RastroNativo', 'estado', {}))`.
- `afterEach` con fallo: adjuntar `logcatSinTokens()` como `logcat` (text/plain), igual que `terreno-apk.spec.ts:266-279`.
- `afterAll`: `salirDeDoze(); encenderPantalla(); eximirDeOptimizacion(false); await restaurarRed();` cada uno en
  `try/catch` (no tapan el error de la prueba).

Un solo test: `'con la pantalla apagada y en Doze, el rastro nativo llega a tiempo, sin pérdidas ni duplicados, también tras un corte de red'`.
`test.setTimeout((P.segundos + P.drenajeS + 300) * 1000);` Pasos, en este orden:

1. Ingresar como en `terreno-apk.spec.ts:386-399` (si se ve «Ingresar», llenar `/correo/i` con `patrullero`,
   `/contraseña/i` con `claveDeLasCuentasDemo()`, clic; luego esperar `getByText('E2E-PWA', { exact: true })`, 30 s).
2. `await expect.poll(async () => { const e = await estadoDelRastro(); return e.estado === 'activo' && e.captura === true; }, { timeout: 90_000, message: 'el turno no encendió el rastro nativo con captura propia (¿interruptores, permiso «todo el tiempo» o APK sin RastroNativo?)' }).toBe(true);`
3. Puntos: `const puntos = recorrido(Math.floor(P.segundos / P.cadaS) + 1, ORIGEN);` `const desdeMs = Date.now() - 5_000;`
   Precondición con pantalla encendida: `fijarPosicion(puntos[0].longitud, puntos[0].latitud)` ya se hizo en
   `beforeAll` con ORIGEN = puntos[0]; reinyectar `puntos[0]` y exigir
   `expect.poll(() => posicionesDelTurnoDesde(desdeMs - 120_000).some(f => Math.abs(f.latitud - puntos[0].latitud) <= 1e-5 && Math.abs(f.longitud - puntos[0].longitud) <= 1e-5), { timeout: 60_000, message: 'con la pantalla encendida el rastro nativo no entregó ni el primer punto' }).toBe(true)`.
   `puntos[0]` NO entra en la medición.
4. `const desfaseDelTelefonoMs = relojDelTelefonoMs() - Date.now();` anotarlo.
5. `apagarPantalla(); forzarDoze();` `await expect.poll(estadoDeDoze, { timeout: 15_000, message: 'el emulador no entró en Doze profundo' }).toBe('IDLE');`
   `const estadosDoze = new Set<string>([estadoDeDoze()]);`
6. Dentro de `try { … } finally { if (cortada) await restaurarRed(); }`, `const inicio = Date.now()` y dos tareas
   en `Promise.all`:
   - Inyector: para `i = 1 … puntos.length - 1`: `await esperarHasta(inicio + i * P.cadaS * 1000)` (helper local con
     `setTimeout`), `fijarPosicion(puntos[i].longitud, puntos[i].latitud)`, `fijaciones.push({ ...puntos[i], enviadaEnMs: Date.now() })`,
     `estadosDoze.add(estadoDeDoze())`.
   - Red (solo si `P.sinRedS > 0`): `await esperarHasta(inicio + P.corteEnS * 1000); cortarRed(); cortada = true; ventana.desdeMs = Date.now();`
     `await esperarHasta(inicio + (P.corteEnS + P.sinRedS) * 1000); await restaurarRed(); cortada = false; ventana.hastaMs = Date.now();`
     (`ventana` = `null` si `P.sinRedS === 0`).
7. Drenaje, TODAVÍA con pantalla apagada y Doze: repetir cada 5 s hasta `Date.now() > fin` (`fin = Date.now() + P.drenajeS * 1000`)
   `filas = posicionesDelTurnoDesde(desdeMs); medicion = medirRastro(fijaciones, filas, ventana, opciones)`; cortar
   antes si `medicion.perdidas.length === 0`. `opciones = { desfaseDelTelefonoMs, margenAntesDelCorteMs: 15_000, toleranciaGrados: 1e-5 }`.
   Luego `estadosDoze.add(estadoDeDoze())`.
8. Salir: `salirDeDoze(); encenderPantalla();`
9. Informe: `await test.info().attach('medicion-del-rastro', { body: JSON.stringify({ parametros: P, desfaseDelTelefonoMs, estadosDoze: [...estadosDoze], ventana, medicion }, null, 2), contentType: 'application/json' });`
   y `console.log(`RASTRO pantalla apagada: fijaciones=${m.fijaciones} perdidas=${m.perdidas.length} duplicadas=${m.duplicadas.length} retraso_max_con_red_s=${m.retrasoMaximoConRedS} p95_s=${m.retrasoP95ConRedS} retraso_max_tras_la_red_s=${m.retrasoMaximoTrasLaRedS} doze=${[...estadosDoze].join(',')}`)`.
   Las mismas cifras como `annotations` (`type: 'medición'`).
10. Aserciones, en este orden y con mensaje:
    - `[...estadosDoze].every(e => e === 'IDLE' || e === 'IDLE_MAINTENANCE')` → true ('el teléfono salió de Doze durante la medición: no se midió lo que se dice').
    - `m.perdidas` → `toEqual([])` ('puntos que nunca llegaron al servidor').
    - `m.duplicadas` → `toEqual([])` ('fijaciones con más de una fila: dos capas enviando o lecturas repetidas').
    - `m.conRed` → `toBeGreaterThan(0)`; `m.retrasoMaximoConRedS` → `toBeLessThan(P.retrasoMaximoS)`.
    - si `ventana`: `m.sinRed` → `toBeGreaterThan(0)`; `m.retrasoMaximoTrasLaRedS` → `toBeLessThanOrEqual(P.drenajeS)`.
    - Con la pantalla encendida: `expect.poll(async () => (await estadoDelRastro()).pendientes, { timeout: 30_000 }).toBe(0)`;
      luego `rechazados` y `descartados` → `toBe(0)`.

Prohibido relajar umbrales para que pase, y prohibido `test.fixme`/`skip` del caso. Si el comportamiento real del APK
no cumple, la prueba debe fallar: es un hallazgo, no un defecto del spec.

Verificación:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-doze 3 'cd e2e && npx tsc --noEmit -p . && npx playwright test -c playwright.android.config.ts --list rastro-pantalla-apagada | tee /dev/stderr | grep -q "rastro-pantalla-apagada.spec.ts.*Doze"'
```

Aceptación: exit 0; `--list` muestra el test nuevo (y `--list` sin filtro: "Total: 8 tests in 2 files"). Commit
`git commit --only -- e2e/android/rastro-pantalla-apagada.spec.ts`.

## Tarea 4: el job e2e-android corre la versión corta, igual en los dos caminos (TDD)

Archivos: `tests/Feature/PuertaDelEmuladorAndroidCiTest.php` (agregar un `it`) y `.github/workflows/ci.yml`.

Test a agregar al final de `PuertaDelEmuladorAndroidCiTest.php`, COMPLETO:

```php
it('el E2E del rastro con pantalla apagada corre corto y con los mismos parámetros en los dos caminos del emulador', function () {
    $job = jobDelEmuladorAndroid();
    [, $e2eConLaAccion] = pasosDelEmulador($job);
    $e2eHorneado = $job['steps'][posicionDelPaso($job, 'E2E del APK en el emulador horneado')];

    foreach (['E2E_RASTRO_SEGUNDOS', 'E2E_RASTRO_SIN_RED_S'] as $variable) {
        expect($e2eConLaAccion['env'])->toHaveKey($variable)
            ->and($e2eHorneado['env'])->toHaveKey($variable)
            ->and((string) $e2eHorneado['env'][$variable])->toBe((string) $e2eConLaAccion['env'][$variable]);
    }

    // Corto en el CI: el job ya tarda ~20 min en frío y tiene 45 de tope. La versión larga es manual (docs/DESPLIEGUE.md).
    expect((int) $e2eConLaAccion['env']['E2E_RASTRO_SEGUNDOS'])->toBeLessThanOrEqual(240)
        ->and((int) $e2eConLaAccion['env']['E2E_RASTRO_SIN_RED_S'])->toBeGreaterThanOrEqual(60)
        ->and($job['timeout-minutes'])->toBe(45);
});
```

Cambio en `ci.yml`: en el `env:` de los pasos `E2E del APK en el emulador` (ci.yml:1374) y `E2E del APK en el
emulador horneado` (ci.yml:1402), junto a `E2E_FOTO: 0`, agregar exactamente:

```yaml
          # El rastro nativo con pantalla apagada, Doze y un corte de red (e2e/android/rastro-pantalla-apagada.spec.ts):
          # versión corta en el CI; la de 30 min con 5 sin red es manual (docs/DESPLIEGUE.md, «Rastro nativo»).
          E2E_RASTRO_SEGUNDOS: 180
          E2E_RASTRO_SIN_RED_S: 60
```

No cambiar `timeout-minutes`, `retries`, `correr.sh` ni ningún otro paso.

Verificación (rojo con el test agregado y ci.yml sin tocar; luego verde):

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-doze 4 --rojo 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest tests/Feature/PuertaDelEmuladorAndroidCiTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-doze 4 'flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest tests/Feature/PuertaDelEmuladorAndroidCiTest.php && actionlint -ignore SC2012 .github/workflows/ci.yml'
```

Aceptación: rojo falla solo por el `it` nuevo; verde: todo el archivo pasa y actionlint exit 0. Commit
`git commit --only -- tests/Feature/PuertaDelEmuladorAndroidCiTest.php .github/workflows/ci.yml`.

## Tarea 5: runbook de la versión larga y CHANGELOG

Archivos: `docs/DESPLIEGUE.md`, `CHANGELOG.md`.

- `docs/DESPLIEGUE.md`: nueva subsección `#### Prueba en emulador: pantalla apagada, Doze y corte de red` dentro de
  «Captura propia», justo antes de `### Un solo teléfono por turno reporta la posición` (hoy :1728). Contenido:
  qué hace el spec (los dos interruptores encendidos solo durante la prueba, `geo fix` cada `E2E_RASTRO_CADA_S`,
  pantalla apagada + `dumpsys deviceidle force-idle`, corte con `adb reverse --remove-all` + wifi/datos apagados,
  medición contra `posiciones_vehiculo`: `created_at - registrado_en`, una fila por fijación); que el CI corre la
  versión corta (180 s, 60 s sin red, retraso < 15 s con red, cero pérdidas y cero duplicados); la versión larga
  manual con el comando exacto:
  ```
  cd e2e && E2E_RASTRO_SEGUNDOS=1800 E2E_RASTRO_CORTE_EN_S=600 E2E_RASTRO_SIN_RED_S=300 \
    npx playwright test --config playwright.android.config.ts rastro-pantalla-apagada
  ```
  (con `E2E_RASTRO_SIN_EXENCION=1` para medir sin la exención de batería que producción exige); el criterio (el mismo
  del spec) y que el JSON `medicion-del-rastro` del informe de Playwright trae las cifras; que **no reemplaza** la
  prueba en teléfono real de esta sección (Doze del emulador ≠ fabricantes) y que requiere `RASTRO_LATIDO_S=0`.
  En «Rastro nativo» (:1609), al final de «La prueba en terreno», una línea que remita a esta subsección.
- `CHANGELOG.md`, en `## [Sin publicar]` → `### Agregado`, una viñeta: «**E2E del rastro nativo con la pantalla
  apagada, Doze y un corte de red**» (qué mide, versión corta en el CI ~+5 min al job del emulador, larga manual en
  DESPLIEGUE.md). **Al desplegar:** nada.

Verificación:

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-doze 5 'grep -q "Prueba en emulador: pantalla apagada, Doze y corte de red" docs/DESPLIEGUE.md && grep -q "E2E_RASTRO_SIN_RED_S=300" docs/DESPLIEGUE.md && grep -q "rastro nativo con la pantalla" CHANGELOG.md && flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest tests/Feature/DocumentacionAlDiaTest.php'
```

Aceptación: exit 0. Commit `git commit --only -- docs/DESPLIEGUE.md CHANGELOG.md`.

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-doze final 'npx vitest run e2e/tests/medicion-del-rastro.vitest.ts && (cd e2e && npx tsc --noEmit -p . && npx playwright test -c playwright.android.config.ts --list | tail -1) && actionlint -ignore SC2012 .github/workflows/ci.yml && flock /home/cesar/ai-worktrees/_planes/seg-suite.lock ./vendor/bin/pest tests/Feature/PuertaDelEmuladorAndroidCiTest.php tests/Feature/DocumentacionAlDiaTest.php'
```

Salida esperada: exit 0 y "Total: 8 tests in 2 files".

## Fuera de alcance

- Código de la app de terreno, del APK (`android/**`), del servidor (`app/**`, `config/**`, `routes/**`) y migraciones.
  Si la prueba revela un defecto real del rastro nativo (pérdida, retraso, Doze), se reporta; no se arregla aquí ni
  se relajan los umbrales.
- `e2e/android/terreno-apk.spec.ts`, `tools/e2e-android/*.sh`, `playwright.android.config.ts`, `avd.conf`, la imagen
  del Xeon. La duplicación del ingreso y de la recuperación del WebView entre los dos specs queda como deuda
  (extraerlos a un módulo común es un refactor del spec estable que no se puede verificar sin emulador).
- Correr el emulador en local (ver Diagnóstico): la corrida real es la del job `e2e-android` en el CI.
- Job opcional por etiqueta: no hace falta con la versión corta (~5-6 min).
- Push, PR, tags, `.env`.

PLAN_LISTO
