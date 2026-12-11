# seg-rastro-sello-al-segundo — el emparejamiento del rastro trata el sello del servidor como un segundo entero

Rama `feature/rastro-sello-al-segundo` desde `origin/develop` @ `9aaff243`. Sin push (lo hace el arquitecto).

## Diagnóstico

- E2E del APK rojo intermitente desde #380: #374 run 46297775333 (`perdidas=15 filas_fuera_de_tramo=14`) y #382 run 46318806670 (`perdidas=18 filas_fuera_de_tramo=17`); el relanzamiento de #374 pasó. En el verde de #380 (run 46266584240) `filas_fuera_de_tramo=0`.
- Datos del rojo de #374 (adjunto `diagnostico-del-rastro`): las 37 filas tienen `registradoEnMs` múltiplo de 1000 (la columna `registrado_en` se guarda al segundo; `e2e/android/servidor.ts:100` la lee con `getTimestampMs()`). Entregadas 37/37, sin rechazos ni repetidas; durante el corte de 60 s se encolaron y llegaron al volver la red. Las pérdidas están repartidas en todo el recorrido (−55 s … +115 s del corte), no en el corte.
- `e2e/android/medicion-del-rastro.ts:201-211`: la fila se asigna a la ÚLTIMA fijación con `selloHost >= enviadaEnMs − holguraDeSelloMs` (500 ms, `rastro-pantalla-apagada.spec.ts:410`). Con el sello truncado hasta 999 ms, una lectura tomada poco después de su `geo fix` (y que el fused deja entre la fijación anterior y la suya) puede quedar sellada antes de `enviadaEnMs − 500`: cae en la ventana anterior, cuyo tramo no la contiene → `filasFueraDeTramo` y pérdida. Depende de la fase entre el reloj y los `geo fix`: por eso es intermitente.
- El adjunto no dice nada de cada fila no emparejada (a propósito sin coordenadas: `rastro-pantalla-apagada.spec.ts:440`), así que la próxima vez no se puede probar si una fila fuera de tramo está en el tramo vecino (truncación) o atrasada de verdad (problema de terreno).

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: cambia una regla de emparejamiento dentro de una función pura y suma un campo de diagnóstico.

## Tarea 1 — El sello es un intervalo y la fila elige la primera ventana compatible cuyo tramo la contiene

Archivo: `e2e/android/medicion-del-rastro.ts`. Test: `e2e/tests/medicion-del-rastro.vitest.ts`.

1. `OpcionesDeMedicion` gana `resolucionDelSelloMs: number` (con su comentario: «La columna `registrado_en` se guarda al segundo: el instante real de la lectura está en `[registradoEnMs, registradoEnMs + resolucion)`. El spec usa 1000.»). Se valida igual que `holguraDeSelloMs` y `corredorM` (finito y ≥ 0, mismo mensaje con el nombre y el valor).
2. En `medirRastro`, para cada fila: `a = fila.registradoEnMs − desfaseDelTelefonoMs`, `b = a + resolucionDelSelloMs`. La ventana `i` es `[enviada_i − holgura, enviada_{i+1} − holgura)` (la última sin fin). Candidatas = ventanas que intersecan `[a, b]` (si `resolucion = 0`, el punto `a`: debe dar EXACTAMENTE el comportamiento actual). Se recorren de la más temprana a la más tardía y la fila va a la PRIMERA cuyo tramo la contiene con las reglas actuales (no en el inicio del tramo; distancia al segmento ≤ `corredorM`). Sin candidatas → `filasSinVentana`; con candidatas y ninguna la contiene → `filasFueraDeTramo`.
3. `adelanto`/`demora` del sello se siguen calculando con `a` (sin cambio).
4. `Medicion` gana `filasNoEmparejadas: FilaNoEmparejada[]` (tipo exportado), una entrada por fila sin ventana o fuera de tramo, SOLO números (nada de coordenadas): `{ motivo: 'sin-ventana' | 'fuera-de-tramo'; ventana: number | null` (índice 1-based de la última ventana candidata, `null` si no hay) `; selloRelativoMs: number | null` (`a − enviada` de esa ventana) `; distanciaAlTramoM: number | null` (al tramo de esa ventana, 1 decimal) `; distanciaAlTramoSiguienteM: number | null` (al tramo de la ventana siguiente, 1 decimal; `null` si no hay) `}`.
5. El doc de `medirRastro` explica el intervalo y por qué se elige la primera ventana que contiene la fila (una lectura de verdad atrasada una fijación entera sigue cayendo en la anterior y se ve como duplicado + pérdida: la regla no la esconde).

Tests nuevos en el `describe('medirRastro: emparejamiento por ventana de tiempo y tramo')` (usan sus helpers `fij`, `en`, `atrasada`, `medir`, `todas`, `OPC`; `OPC` y `OPCIONES` ganan `resolucionDelSelloMs: 1000`):

```ts
  /** La lectura atrasada del fused con el sello truncado: tomada 300 ms después de su fijación, guardada 700 ms antes. */
  const truncada = (n: number): FilaDelServidor => en(
    { latitud: puntos[n - 1].latitud + 0.6 * PASO, longitud: puntos[n - 1].longitud },
    fij(n).enviadaEnMs - 700,
  );

  it('13. el sello truncado al segundo empareja con su fijación (el rojo de #374 y #382)', () => {
    const m = medir(todas((n) => truncada(n)));

    expect(m.perdidas).toEqual([]);
    expect(m.duplicadas).toEqual([]);
    expect(m.filasFueraDeTramo).toBe(0);
    expect(m.filasNoEmparejadas).toEqual([]);
  });

  it('14. sin resolución el mismo caso se pierde: la regla de antes, intacta', () => {
    const m = medir(todas((n) => truncada(n)), { ...OPC, resolucionDelSelloMs: 0 });

    expect(m.perdidas.length).toBeGreaterThan(30);
    expect(m.filasFueraDeTramo).toBeGreaterThan(30);
  });

  it('15. una lectura atrasada una fijación entera no se esconde: duplicado de la anterior y pérdida de la suya', () => {
    const filas = todas((n) => atrasada(n));

    // La fila 10 trae la posición del tramo 9 (entre p8 y p9) con un sello que toca las dos ventanas.
    filas[9] = en({ latitud: puntos[8].latitud + 0.6 * PASO, longitud: puntos[8].longitud }, fij(10).enviadaEnMs - 700);

    const m = medir(filas);

    expect(m.perdidas).toContainEqual(fij(10));
    expect(m.duplicadas).toContainEqual(fij(9));
  });

  it('16. cada fila no emparejada trae su diagnóstico, sin coordenadas', () => {
    const filas = todas((n) => atrasada(n));
    const f = fij(7);

    filas[6] = en(
      { latitud: f.latitud, longitud: f.longitud + 30 / (111_320 * Math.cos((f.latitud * Math.PI) / 180)) },
      f.enviadaEnMs + 1_000,
    );

    const m = medir(filas);

    expect(m.filasNoEmparejadas).toHaveLength(1);
    expect(m.filasNoEmparejadas[0]).toMatchObject({ motivo: 'fuera-de-tramo', ventana: 7, selloRelativoMs: 1_000 });
    expect(m.filasNoEmparejadas[0].distanciaAlTramoM).toBeGreaterThan(25);
    expect(Object.keys(m.filasNoEmparejadas[0]).sort()).toEqual(
      ['distanciaAlTramoM', 'distanciaAlTramoSiguienteM', 'motivo', 'selloRelativoMs', 'ventana'],
    );
  });

  it('17. la resolución inválida lanza', () => {
    expect(() => medir([], { ...OPC, resolucionDelSelloMs: -1 })).toThrow(/resolucionDelSelloMs.*-1/);
    expect(() => medir([], { ...OPC, resolucionDelSelloMs: Number.POSITIVE_INFINITY })).toThrow(/resolucionDelSelloMs/);
  });
```

Los tests 1–12 y los demás del archivo NO se tocan salvo agregar `resolucionDelSelloMs: 1000` a `OPC`/`OPCIONES`, y tienen que seguir verdes (en particular el 9: con sello 2000 ms antes, el intervalo sigue entero antes de la holgura). Si alguno de los existentes falla con la regla nueva, NO se cambia su aserción: se reporta en `reporte.md` con el porqué.

Verificación (desde la raíz del worktree):
- ANTES del cambio de `medirRastro` (con los tests ya escritos): `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-rastro-sello-al-segundo 1 --rojo 'npx vitest run e2e/tests/medicion-del-rastro.vitest.ts'` (al menos el 13 en rojo).
- Después: el mismo comando sin `--rojo` (todo verde) y `verificar.sh seg-rastro-sello-al-segundo 1 'cd e2e && npx tsc --noEmit'`.
Commit: `e2e(rastro): el sello del servidor es un segundo entero; la fila empareja con la primera ventana que la contiene`.

## Tarea 2 — El spec pasa la resolución y muestra el diagnóstico

`e2e/android/rastro-pantalla-apagada.spec.ts`:
1. En `opciones` (línea ~404) agregar `resolucionDelSelloMs: 1000` con el comentario: `registrado_en` se guarda al segundo (las filas del rojo de #374 terminan todas en 000 ms).
2. En la línea `RASTRO pantalla apagada:` NO se agregan coordenadas. Si `medicion.filasNoEmparejadas.length > 0`, imprimir UNA línea más `RASTRO no emparejadas: ` + `JSON.stringify(medicion.filasNoEmparejadas)` (son solo números). El adjunto `medicion-del-rastro` ya lleva `medicion` completa: no cambia.
3. Nada más del spec cambia.

Verificación: `verificar.sh seg-rastro-sello-al-segundo 2 'cd e2e && npx tsc --noEmit'` y `verificar.sh seg-rastro-sello-al-segundo 2 'npx vitest run e2e/tests/'`.
Commit: `e2e(rastro): el spec pasa la resolución del sello y lista las filas no emparejadas`.

## Verificación final

`verificar.sh seg-rastro-sello-al-segundo final` con: `npx vitest run e2e/tests/`, `cd e2e && npx tsc --noEmit`, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`. Si falta `node_modules` en la raíz o en `e2e/`: `~/bin/carga-segura seg-rastro-npm -- npm ci` (y lo mismo en `e2e/`) antes. El E2E del emulador lo corre el CI.

## Fuera de alcance

La app Android, el servidor, la columna `registrado_en` (no se cambia su precisión), `holguraDeSelloMs` y `corredorM` (no se tocan sus valores), `clasificarFilas`, `dispositivo.ts`, workflows. Push, PR, merge.

## Crítica del plan

Plan acotado a una función pura con tests completos; se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
