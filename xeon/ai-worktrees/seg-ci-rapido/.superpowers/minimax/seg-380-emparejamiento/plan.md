# seg-380-emparejamiento — la E2E de Doze empareja por tiempo y tramo, y el job cabe en la memoria

Rama `release/claude-apk-1311-20261128` (PR #380), HEAD `c89b44a6`. Sin push (lo hace el arquitecto). Sin tocar PHP ni Java.

## Diagnóstico

Evidencia: job 141339130632 (run 46247043587), log completo leído.

```
RASTRO pantalla apagada: fijaciones=36 perdidas=36 duplicadas=0 … doze=IDLE
RASTRO filas: filas=37 en_fijaciones=0 en_punto_cero=0 previas=1 cercanas=36 desvio_max_cercanas_m=22 ajenas=0 sellos_distintos=37
RASTRO diagnostico: recibidos=37 entregados=37 rechazados=0 descartados=0 desfase_s=-2.235 repetidas=0 misma_coordenada=0 proveedores={"fused":37}
```

### 1. El rastro en Doze FUNCIONA; el que falla es el criterio del test

- 36 fijaciones inyectadas → 36 filas nuevas con 36 sellos distintos, todas `cercanas` (a ≤ medio paso de una fijación), 0 ajenas, 0 rechazos, 0 descartes, 0 repetidas. Una lectura por `geo fix`, en orden, durante Doze. La hipótesis (A) «posición vieja re-sellada» queda descartada (`en_punto_cero=0`, `misma_coordenada=0`); queda (B): lecturas reales desplazadas.
- El desplazamiento lo explica el propio teléfono, no un defecto: `ServicioDeRastro.java:219-221` pide al FusedLocationProvider `PRIORITY_HIGH_ACCURACY` cada 1 s (`ReglasDeCaptura.java:7`) con `setMinUpdateDistanceMeters(25)` (`ReglasDeCaptura.java:10`). Con un `geo fix` cada 5 s y 44 m entre puntos (`medicion-del-rastro.ts:76`), el fused suaviza la transición de `p(i-1)` a `p(i)` y entrega posiciones intermedias cada segundo; la primera que supera 25 m desde la ÚLTIMA LECTURA ENTREGADA es la que se guarda. Esa lectura cae en el tramo entre la fijación anterior y la suya. Ojo: `desvio_max_cercanas_m=22` es el TECHO de la métrica (el radio de `cercanas` es medio paso = 22,26 m, `spec:429-436`), no una medida del desplazamiento; y ningún sello quedó en el log (el job murió antes de subir adjuntos), así que la parte temporal se instrumenta en esta tarea para verla en la próxima corrida. Un teléfono real en movimiento hace lo mismo; es el comportamiento correcto.
- `medicion-del-rastro.ts:101-105` (`coincide`) y `:127-147` exigen ≤ `toleranciaGrados` = 1e-5° (~1,1 m, `spec:403`) entre fila y fijación. Con el fused en medio, ninguna fila calza → `perdidas=36`.

### 2. Por qué NO basta subir la tolerancia

Subir `toleranciaGrados` a medio paso (22 m) haría que una lectura atrasada empareje con la fijación ANTERIOR (está más cerca de `p(i-1)` que de `p(i)` cuando se atrasa más de 22 m): aparecerían pérdidas y duplicados falsos, y una fila vieja del punto anterior pasaría por buena. El criterio correcto es el del fenómeno: **cada fijación abre una ventana de tiempo, y la fila de esa ventana tiene que estar en el tramo que el teléfono recorrió para llegar a ella**. Eso sigue detectando pérdida (ventana sin fila), duplicado (dos filas en la ventana), fila vieja (fila en el punto 0 en una ventana posterior a la primera, o fuera de su tramo) y fila ajena (fuera del corredor lateral).

### 2b. El desfase del reloj se mide mal

`dispositivo.ts:209-217` (`relojDelTelefonoMs`) usa `date +%s`: trunca al segundo y suma la latencia de adb, así que `desfaseDelTelefonoMs` (`spec:340`) sale entre 0 y ~1,5 s de MÁS negativo y el `selloHost` corregido queda 0-1,5 s TARDE. Además el spec toma `enviadaEnMs` DESPUÉS de `fijarPosicion` (`spec:369-370`), que también es un adb. Con una ventana por fijación eso empuja filas a la ventana siguiente: se corrige en la Tarea 2.

### 3. El corte del job y el test 4 son de memoria

- `MEMORIA` en el log: 1137 MB disponibles al arrancar los tests, 465-614 MB durante el rastro, 195 MB en el test 4 (`terreno-apk.spec.ts:388`, ✘ a los 50,9 s), 94 MB a las 12:57 y a las 12:58:25 «The runner has received a shutdown signal»: la VM (6 GB, `CI_RAM_GB=6` global en el Xeon) se quedó sin memoria con el emulador en 4,3 GB residentes. El job llevaba 28,5 min de 45: no fue el `timeout-minutes`.
- El test 4 no depende del fallo del 1 (el `afterAll` del spec de Doze sale de Doze y enciende la pantalla, `spec:268-292`, y el paso 8 lo hace también, `spec:439-440`): el fallo coincide con el mínimo de memoria. Sin el texto del error (el job se cortó antes del informe) no se puede afirmar más; con swap la próxima corrida lo dirá.
- Agravante evitable: como ninguna fila calzaba, el bucle de drenaje (`spec:409-418`) esperó los `drenajeS` completos con el emulador en Doze. Con el emparejamiento correcto sale apenas llegan todas.
- La RAM de las VMs del CI es decisión pendiente de César (no se toca acá). Lo que SÍ está en el repo: la VM es efímera y el runner tiene `sudo` (lo usa «Habilitar KVM», `ci.yml:1319-1323`), así que el job puede darse swap propio.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: son funciones puras en `medicion-del-rastro.ts`, como las que ya hay; un Strategy de emparejamiento sería una abstracción con un solo uso.

## Tarea 1 — `medirRastro` empareja por ventana de tiempo y tramo (TS puro)

Archivo: `e2e/android/medicion-del-rastro.ts`. Test: `e2e/tests/medicion-del-rastro.vitest.ts`.

Cambios:

1. `OpcionesDeMedicion` gana dos campos obligatorios, con su comentario:
   - `holguraDeSelloMs: number` — cuánto antes de `enviadaEnMs` puede venir el sello de su fila por error residual del desfase; el spec usa 500 (chica a propósito: una holgura grande le roba filas a la ventana anterior).
   - `corredorM: number` — cuánto puede apartarse la fila del tramo, en metros, a lo ancho y en los extremos; el spec usa 10.
   `toleranciaGrados` se queda (lo usan `clasificarFilas` y el punto 0).
2. `medirRastro(fijaciones, filas, ventana, opciones, origen)`: nuevo parámetro final `origen: Coordenada` (el punto 0, desde donde parte el tramo de la fijación 1). Si `opciones.holguraDeSelloMs` o `opciones.corredorM` es negativa o no finita, lanza `Error` con mensaje en castellano que diga el valor. (Nada de topes contra el intervalo: `E2E_RASTRO_CADA_S` admite 2 s en `RANGOS`.)
3. El emparejamiento nuevo (reemplaza el bucle de `:127-147`; `coincide` sigue para `clasificarFilas`):
   - Sello de la fila en el reloj del host: `selloHost = fila.registradoEnMs - opciones.desfaseDelTelefonoMs`.
   - Ventana de la fijación `i` (0-based en el arreglo): `[fijaciones[i].enviadaEnMs - holgura, fijaciones[i+1].enviadaEnMs - holgura)`; la última no tiene fin. Una fila con `selloHost` anterior a la ventana de la primera no se asigna a nada.
   - Tramo de la fijación `i`: el segmento de `anterior = i === 0 ? origen : fijaciones[i-1]` a `fijaciones[i]`. La fila se asigna a la fijación `i` de su ventana SOLO si su distancia al segmento (proyección acotada al segmento, en metros con la misma fórmula equirectangular de `clasificarFilas`, `:309-312`) es ≤ `corredorM`. Si no, no se asigna a nada.
   - Una fila a ≤ `toleranciaGrados` del INICIO de su tramo (`anterior`, el origen para la primera fijación) NO se asigna, para todo `i`: es la posición vieja re-sellada con hora nueva.
   - La distancia punto-segmento tolera un segmento de longitud cero (devuelve la distancia al punto, nunca `NaN`).
   - El resto igual: pérdida = fijación sin filas, duplicado = fijación con >1, retrasos con la primera fila recibida (`:177-205` sin cambios).
4. `Medicion` gana, todo cifras sin coordenadas:
   - `desplazamientoMaximoM` — la mayor distancia de una fila asignada a SU fijación, en metros, redondeada a 0,1 (0 si no hay);
   - `adelantoMaximoDelSelloS` — el mayor `enviadaEnMs − selloHost` positivo de una fila asignada, s con 3 decimales (0 si ninguno);
   - `demoraMaximaDelSelloS` — el mayor `selloHost − enviadaEnMs` de una fila asignada, s con 3 decimales (0 si ninguna);
   - `filasSinVentana` — filas con sello anterior a la primera ventana;
   - `filasFueraDeTramo` — filas con ventana pero fuera del corredor de su tramo o en el inicio del tramo.

Tests de aceptación (agregar en el `describe('medirRastro')`; los existentes se adaptan SOLO para pasar las dos opciones nuevas y `origen` = un paso al SUR de `fijaciones[0]` (latitud − `PASO_POR_DEFECTO_GRADOS`), sin cambiar lo que afirman; si alguno deja de cumplirse por el criterio nuevo, se reporta, no se reescribe la afirmación). Usar `recorrido(37, ORIGEN)` como en los tests actuales, fijaciones = puntos 1..36 con `enviadaEnMs = 1_000_000 + i*5000`, opciones `{ desfaseDelTelefonoMs: 0, margenAntesDelCorteMs: 15_000, toleranciaGrados: 1e-5, holguraDeSelloMs: 500, corredorM: 10 }`. En los tests, «fijación N» es `puntos[N]` (N de 1 a 36; índice N−1 del arreglo) y `p(N)` su posición; `p(0)` es el `origen`:

1. **Lecturas exactas** (fila = fijación, sello = enviada + 300 ms) → `perdidas=0`, `duplicadas=0`, `desplazamientoMaximoM=0`.
2. **Lecturas atrasadas por el fused (el caso del CI, ROJO con el código actual)**: cada fila a `p(i-1) + 0,6·paso` en latitud (≈ 17,7 m antes de su fijación), misma longitud, sello = enviada + 1000 ms → `perdidas=0`, `duplicadas=0`, `desplazamientoMaximoM` entre 17 y 18.
3. **Atrasadas y con desfase de reloj** (como 2, pero `registradoEnMs` restando 2235 ms y `desfaseDelTelefonoMs: -2235`) → `perdidas=0`.
4. **Dos filas en la misma ventana** (fijación 10: una a +1000 ms en `p(9)+0,6·paso`, otra a +3000 ms en `p(10)`) → `duplicadas` contiene la fijación 10 y `perdidas=0`.
5. **Ventana vacía** (se quita la fila de la fijación 20) → `perdidas` es exactamente la fijación 20; ninguna otra fijación ganó un duplicado.
6. **Posición vieja re-sellada**: (a) la fila de la fijación 1 tiene las coordenadas del `origen` → `perdidas` contiene la fijación 1 y `filasFueraDeTramo ≥ 1`; (b) la fila de la fijación 5 tiene las coordenadas exactas de `p(4)` con sello de la ventana 5 → `perdidas` contiene la 5 y la 4 NO es duplicada.
7. **Fuera del corredor lateral**: la fila de la fijación 7 desplazada 30 m al este (longitud + 30/(111320·cos(lat))) → `perdidas` contiene la fijación 7.
8. **Adelantada más allá del tramo**: la fila de la fijación 8 a `p(8) + 0,5·paso` (22 m al norte de su fijación, fuera del corredor de 10 m) → `perdidas` contiene la fijación 8.
9. **Sello antes de la holgura**: la fila de la fijación 12 con sello = enviada − 2000 ms (cae en la ventana de la 11, que ya tiene la suya, pero fuera del tramo de la 11 si su posición es `p(12)`) → `perdidas` contiene la 12 y la 11 NO es duplicada.
10. **Opciones inválidas**: `holguraDeSelloMs: -1` → lanza; `corredorM: Number.NaN` → lanza; `holguraDeSelloMs: 500` con fijaciones cada 2000 ms → NO lanza.
11. **Cifras del sello**: una fila con sello = enviada − 400 ms (dentro de la holgura, en su tramo) y otra fijación con sello = enviada + 3200 ms → ambas aceptadas, `adelantoMaximoDelSelloS = 0.4`, `demoraMaximaDelSelloS = 3.2`.
12. **Segmento de longitud cero**: dos fijaciones consecutivas en la misma coordenada, fila exacta en ella dentro de la ventana de la segunda → sin `NaN` en ninguna cifra; la regla del inicio del tramo la rechaza (es el mismo punto) y eso se afirma explícitamente.
13. **Contadores**: con una fila antes de la primera ventana y una fuera de corredor → `filasSinVentana = 1`, `filasFueraDeTramo = 1`.

Comando (desde la raíz del worktree): `npx vitest run e2e/tests/medicion-del-rastro.vitest.ts` — primero `verificar.sh seg-380-emparejamiento 1 --rojo` (al menos el test 2 en rojo), después verde con todos los tests del archivo. También `cd e2e && npx tsc --noEmit` verde.

## Tarea 2 — El spec usa el emparejamiento nuevo y lo cuenta; el job tiene swap

0. `e2e/android/dispositivo.ts` `relojDelTelefonoMs`: pedir `date +%s%N`; si la salida tiene 19 dígitos, convertir a ms; si no (toybox sin `%N`), usar `+%s` y sumar 500 ms (punto medio del segundo truncado). Nueva función exportada `desfaseDelTelefonoMs()` que toma `antes = Date.now()`, lee el reloj del teléfono, `despues = Date.now()` y devuelve `telefono − (antes + despues)/2`. Test vitest nuevo `e2e/tests/reloj-del-telefono.vitest.ts` con el `adb` simulado (mirar cómo lo simulan `adb-con-tope.vitest.ts` / `estado-de-doze.vitest.ts` y seguir ese patrón): 19 dígitos → ms exactos; 10 dígitos → +500; basura → lanza.
1. `e2e/android/rastro-pantalla-apagada.spec.ts`:
   - `:340` usa `desfaseDelTelefonoMs()` en vez de `relojDelTelefonoMs() - Date.now()`.
   - El inyector (`:369-370`) toma `const enviadaEnMs = Date.now()` ANTES de `fijarPosicion` y empuja esa.
   - `opciones` (`:400-404`) agrega `holguraDeSelloMs: 500` y `corredorM: 10`, con un comentario de 2-3 líneas que diga POR QUÉ (fused + filtro de 25 m: la fila cae entre la fijación anterior y la suya; referencia a `ReglasDeCaptura.METROS_ENTRE_PUNTOS`).
   - `medirRastro(…)` (`:411`) recibe `puntos[0]` como `origen`.
   - La línea `RASTRO pantalla apagada:` (`:456`) agrega `desplazamiento_max_m=… adelanto_max_sello_s=… demora_max_sello_s=… filas_sin_ventana=… filas_fuera_de_tramo=…` con los campos nuevos de `Medicion`; la `description` de la anotación (`:471`) también.
   - No cambia ninguna aserción ni umbral (pérdidas 0, duplicados 0, retrasos, Doze). `clasificarFilas` y su línea `RASTRO filas:` se quedan como están (siguen explicando el detalle si vuelve a fallar).
2. `.github/workflows/ci.yml`, job e2e-android: un paso nuevo justo DESPUÉS de «Liberar la memoria de Gradle y Kotlin antes del emulador» (`:1290-1295`), llamado «Swap para el emulador», que:
   - si `swapon --show --noheadings` ya lista algo, solo lo imprime y sale 0;
   - si no: `sudo fallocate -l 4G /swapfile-e2e`, `sudo chmod 600`, `sudo mkswap`, `sudo swapon`; si `fallocate` o `swapon` fallan (swapon rechaza archivos con huecos en algunos FS), borrar el archivo y repetir con `sudo dd if=/dev/zero of=/swapfile-e2e bs=1M count=4096 status=none`; termina con `free -m` y `swapon --show`;
   - comentario de 2 líneas: la VM efímera del Xeon tiene 6 GB y el emulador llega a 4,3 GB residentes (job 141339130632 murió con 94 MB libres); el swap evita el OOM y la RAM de las VMs es decisión aparte.
   - Sin `continue-on-error`. Si `df` del directorio raíz tiene menos de 6 GB libres antes de crear el archivo, imprime el `df -h /`, emite `::warning::Sin swap para el emulador: poco disco` y sale 0 sin crear swap (no puede quitarle disco al build).
3. `tools/e2e-android/correr.sh`: la línea `MEMORIA` agrega `swap_usada_mb=` (de `free -m`, columna usada de la fila `Swap:`; 0 si no hay). Mirar cómo se arma hoy la línea y seguir el mismo estilo.

Verificación:
- `cd e2e && npx tsc --noEmit && npx playwright test -c playwright.android.config.ts --list` (lista los 8 tests).
- `npx vitest run e2e/tests/` desde la raíz (todo verde, incluido `logcat-con-el-emulador-vivo` y `adb-con-tope`).
- `actionlint .github/workflows/ci.yml` si está instalado (`command -v actionlint`); si no, `python3 -c 'import yaml,sys; yaml.safe_load(open(".github/workflows/ci.yml"))'`.
- `bash -n tools/e2e-android/correr.sh`.

## Verificación final

`verificar.sh seg-380-emparejamiento final '<cmd>'` con: `npx vitest run e2e/tests/`, `cd e2e && npx tsc --noEmit`, el parseo del YAML, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`. Sin PHPStan ni Pest: no hay PHP en el diff.

## Fuera de alcance

- Java/nativo (`ServicioDeRastro`, `ReglasDeCaptura`): el filtro de 25 m y el intervalo son correctos para terreno.
- Umbrales del test (pérdidas, duplicados, retrasos), `E2E_RASTRO_*`, `retries`.
- RAM de las VMs del Xeon, el despachador, `avd.conf` (cambiarlo estrena instantánea).
- Push, PR, merge: los hace el arquitecto.

## Crítica del plan

Criticado por Fable (Copilot no disponible en muni); sus 9 cambios están incorporados. Se sella con ARQ_CRITICA_PLAN=0 por eso.

PLAN_LISTO
