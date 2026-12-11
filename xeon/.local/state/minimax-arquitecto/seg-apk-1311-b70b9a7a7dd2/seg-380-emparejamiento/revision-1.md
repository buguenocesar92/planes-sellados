**Revisión ronda 1: seg-380-emparejamiento**

No encontré ítems bloqueantes: el diff cumple las dos tareas del plan y no toca nada fuera de alcance. No ejecuté nada; contrasté `verificacion.txt` con el diff, los commits y el código.

**Tarea 1 (`medirRastro` por ventana y tramo)**
- **Opciones y validación:** `holguraDeSelloMs` y `corredorM` son obligatorias y comentadas, y un valor negativo o no finito lanza un error en castellano con el valor, sin tope contra el intervalo (`e2e/android/medicion-del-rastro.ts:38-48`, `:187-191`).
- **Emparejamiento:** la ventana, el tramo, el rechazo en el inicio del tramo, el corredor y el segmento de longitud cero están como pide el plan (`:203-226`, `:143-159`). La fórmula de distancia equivale a la de `clasificarFilas`, y el bloque de pérdidas, duplicados y retrasos quedó sin cambios.
- **Cifras nuevas de `Medicion`:** las cinco están, con el redondeo pedido (`:300-304`).
- **Tests:** los 13 casos del plan están y afirman lo que el plan dice. Los cinco tests previos sólo ganaron `OPCIONES` y `origenDe()`, sin tocar ninguna afirmación.
- **Rojo:** es real, 11 fallos con el código viejo, incluido el caso 2 con las 36 pérdidas del CI. El verde posterior da 32/32 y `tsc` sale 0.

**Tarea 2 (spec, reloj, swap, `MEMORIA`)**
- **Reloj:** `relojDelTelefonoMs` pide `+%s%N`, acepta 19 dígitos y cae a `+%s` más 500 ms; `desfaseDelTelefonoMs()` usa el punto medio de la consulta (`e2e/android/dispositivo.ts:209-240`). El test con `adb` falso cubre 19 dígitos, 10 dígitos, `%N` sin expandir y basura.
- **Spec:** están los cinco cambios pedidos (desfase nuevo, `enviadaEnMs` antes del `geo fix`, opciones con su porqué, `puntos[0]` como origen, línea `RASTRO` y anotación). Ninguna aserción ni umbral cambió.
- **Swap en `ci.yml`:** el paso va justo después de «Liberar la memoria…» y cumple las condiciones del plan: salida temprana si ya hay swap, aviso y salida 0 con menos de 6 GB de disco, reintento con `dd`, sin `continue-on-error`.
- **`correr.sh`:** `swap_usada_mb=` con valor 0 si no hay swap.

**Verificación final:** están las cinco verificaciones con salida 0 (Vitest 75/75 en 8 archivos, `tsc`, listado de 8 tests, YAML, `red-team-fuzzer` y `universal-pattern-detector` sin ALTO ni MEDIO). Las horas calzan con los commits. Los 45 BAJO son de archivos PHP y de `resources/` que este diff no toca.

**Observaciones no bloqueantes**
1. `e2e/tests/medicion-del-rastro.vitest.ts:258-268` (caso 12): la fila cae exactamente en el inicio del tramo, así que el rechazo ocurre antes de calcular la distancia. La rama de segmento de longitud cero queda sin ejercer; si alguien quita esa guarda, la distancia sale `NaN` y la fila se asignaría sin que el test falle. El test sigue el plan al pie de la letra, por eso no lo exijo. Se cierra con una fila a unos 5 m del punto en la ventana de la segunda fijación, que debe quedar asignada con `desplazamientoMaximoM` finito.
2. `verificacion.txt:1045-1055`: hay un bloque `tarea=2 rojo=1` con salida 0, una corrida verde etiquetada como roja. El rojo genuino está justo antes (`:981-1044`, salida 1, 3 fallos reales), así que la evidencia TDD existe.
3. Para la Tarea 2 el plan pedía `actionlint` si está instalado. MiniMax usó directamente el parseo con `python3` y no dejó constancia de `command -v actionlint`. La verificación final sólo exige el parseo, que está.

VEREDICTO: APROBADO
