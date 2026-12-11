# seg-1311-doze-causa — informe de construcción

Rama `release/claude-apk-1311-20261128`. Base `e52ba9a1`. Sin push, sin PR, sin PHP tocado.

## Qué se hizo

Cuatro tareas, un commit cada una:

| Commit | Tarea | Qué |
|---|---|---|
| `c6fc6064` | 1 | `clasificarFilas`: función pura que reparte cada fila del turno en UNA categoría (`enFijaciones`, `enElPuntoCero`, `previas`, `cercanas`, `ajenas`) y mide el desvío de las cercanas en metros. Sin tocar `medirRastro` ni ninguna tolerancia. |
| `19e2fbf3` | 2 | El spec de Doze imprime la clasificación (`RASTRO filas:`), la adjunta al informe, falla si el teléfono entregó la posición del punto 0 con hora nueva, y deja de reintentarse. |
| `c5549a7e` | 3 | `ContadoresDeCaptura` (Java): lecturas rechazadas por el filtro, lecturas aceptadas con la misma coordenada exacta y lecturas por proveedor. El informe del plugin los lleva; lo que entra al rastro no cambia. |
| `39cd7b8a` | 4 | El job `e2e-android` detiene Gradle y el daemon de Kotlin antes de encender el emulador, y `correr.sh` muestrea la memoria cada 30 s mientras corre el E2E. |

## Verificación

Todo con `verificar.sh`, con el código de salida real en `verificacion.txt` (17 bloques, 17 pares inicio/fin):

- Tarea 1: rojo (`exit=1`, `clasificarFilas is not a function`) y verde (18 tests).
- Tarea 2: `tsc --noEmit` 0; `vitest run e2e/tests/` 57 tests; los dos `grep -c` en 1.
- Tarea 3: rojo (`exit=1`, 14 errores de compilación por la clase que faltaba) y verde (`BUILD SUCCESSFUL`; `ContadoresDeCapturaTest` con 7 tests y las 14 clases existentes en verde).
- Tarea 4: rojo (`exit=1`, «falta el paso que libera la memoria» y «falta el muestreo MEMORIA») y verde (15 tests, el candado de release sigue verde).
- Final: `npx vitest run` 4181 tests en verde; `tsc --noEmit` 0; los tests JVM en verde; `node --test` de los dos archivos en verde; sin PHP tocado; `red-team-fuzzer` 0 ALTO 0 MEDIO; `universal-pattern-detector --with-semgrep` 0 ALTO 0 MEDIO, 3 BAJO.

## Lo que hay que saber

- **Una corrida de la suite de Vitest salió con 1 fallo** (`FotosDelHecho.test.tsx`, «suma a las ya elegidas»), en un archivo que esta tarea no toca: el job de Gradle estaba corriendo en paralelo. Repetida sin esa carga, la suite entera pasa (409 archivos, 4181 tests). Es la fluctuación por carga ya conocida, no una regresión.
- Los 3 BAJO del detector son olores de tamaño (`medicion-del-rastro.ts` con 424 líneas, el spec con 535 y un método de 240). Dividir el spec está **fuera de alcance** por plan («sólo este archivo») y el plan dice que la solución no amerita patrón de diseño.
- El rojo de la Tarea 4 se produjo revirtiendo `ci.yml` y `correr.sh` con una copia en `/tmp` (sin `git stash`); el diff se restauró byte a byte (mismo hash de diff antes y después).
- **La aserción nueva puede dejar el CI en rojo**: `expect(clasificacion.enElPuntoCero).toBe(0)` falla si el emulador re-sirve la posición del punto 0 con hora nueva. Es deliberado — es el hallazgo que el plan quiere medir, y el siguiente plan sale de la línea `RASTRO filas:`.

## Fuera de alcance (no se tocó)

Umbrales y tolerancias del spec, el intervalo y la prioridad de `ServicioDeRastro`, el contrato de `ubicacionLote`, la `-memory` del AVD, partir el spec en otro job, el guest de la VM (`CI_RAM_GB`), y el push/PR.
