# seg-e2e-apk-r2 — «duplicadas» del rastro con pantalla apagada: dos lecturas reales en un mismo tramo no son un duplicado

Worktree `/home/cesar/ai-worktrees/seg-e2e-apk`, rama `fix/e2e-develop-apk`, base `4ad63780`. Sin push.

## Diagnóstico

En el CI de #407 (sha 5b9a819a, job «E2E del APK en emulador Android», corrida 46711581722), falla `android/rastro-pantalla-apagada.spec.ts:296` en la aserción `:536` (`medicion.duplicadas` debía estar vacía). En otra corrida sobre el mismo sha pasó, así que es intermitente.

Cifras del log:
- 36 fijaciones, 0 perdidas, 1 «duplicada»;
- 38 filas (1 previa y 37 cercanas), 38 sellos distintos;
- lado nativo: `recibidos=38 entregados=38 repetidas=0 misma_coordenada=0`, todo `fused`.

**No hay un envío duplicado:**
- `ReglasDeCaptura.java:119` rechaza toda lectura con `lecturaMs <= ultimaAceptadaMs`.
- El servidor es idempotente: clave única `(turno_id, vehiculo_id, registrado_en, latitud, longitud)` (`2026_11_17_120000_lectura_unica_en_posiciones_vehiculo.php`) y `upsert` en `Vehiculo.php:535` y `:725`, con tests en `tests/Feature/RastroSinDuplicadosTest.php:62,81,109`.
- Hay tantas filas como lecturas entregó el plugin: ninguna otra capa envió puntos.

**La causa es la medición.** `e2e/android/medicion-del-rastro.ts:305-308` marca como duplicada toda ventana con más de una fila, y su doc lo afirma (`:195-196`). Eso supone una lectura por tramo. Pero el tramo mide unos 44 m (`PASO_POR_DEFECTO_GRADOS`, `:117`) y el filtro nativo es de 25 m (`ServicioDeRastro.java:220-221`, `ReglasDeCaptura.java:10`), así que caben dos lecturas reales, separadas por 25 m o más, en un mismo tramo. Es comportamiento correcto del producto.

**Decisión del arquitecto:** se corrige la definición de «duplicada» en la medición. No se relaja ningún otro umbral (pérdidas, retraso, Doze) y se agrega una aserción que sigue detectando «dos capas enviando».


## Por qué existe este slug (arquitecto, 2-dic)

Es la misma ronda que `seg-e2e-apk-r1`, ya construida y APROBADA, sin código nuevo. Se reabre porque su aprobación se apoyó en un `verificacion.txt` que el arquitecto retocó con `_planes/retirar-interrumpidos.py` para cerrar bloques cortados por reinicios del Xeon. El script cambia `rojo=0` a `rojo=RETIRADO` e inserta `fin … exit=interrumpida` y una NOTA: edita líneas existentes y viola la regla «`verificacion.txt` es de solo anexar» (César, 2026-12-01). El archivo viejo y su respaldo se conservan como evidencia. Acá se repite la evidencia con un `verificacion.txt` nuevo, solo anexado. Base de la revisión: `813533ba`. El rojo de la Tarea 1 se registra restaurando `e2e/android/medicion-del-rastro.ts` y `e2e/android/rastro-pantalla-apagada.spec.ts` desde `813533ba` (con los tests nuevos puestos) y volviendo después a HEAD.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es una regla de comparación dentro de una función de medición existente, más dos tests.

## Tarea 1 — Duplicado es la misma lectura, no dos lecturas reales

**1. `e2e/android/medicion-del-rastro.ts`**
- En `OpcionesDeMedicion` (`:31-54`), añadir el campo opcional `separacionMinimaM?: number`: por omisión 20, por debajo de los 25 m del filtro nativo. Validarlo como los otros campos (`:215-223`): número finito mayor que 0.
- Añadir la función `hayRepetidas(propias, separacionMinimaM)`. Devuelve `true` si dos filas de la ventana comparten `registradoEnMs` o están a menos de `separacionMinimaM` según `distanciaM`.
- En `:307`, reemplazar `else if (propias.length > 1)` por `else if (hayRepetidas(propias, opciones.separacionMinimaM ?? 20))`.
- Añadir a `Medicion` el campo informativo `ventanasConVariasFilas: number` (ventanas con más de una fila). No entra en ninguna aserción.
- Corregir la doc de `:195-196`: dos filas de una ventana son duplicado solo si comparten sello o están a menos de `separacionMinimaM`.

**2. `e2e/android/rastro-pantalla-apagada.spec.ts`**
- En `opciones` (`:401-414`), poner `separacionMinimaM: 20` de forma explícita, con un comentario de que va por debajo de los 25 m de `ReglasDeCaptura.METROS_ENTRE_PUNTOS`.
- Agregar `ventanas_con_varias_filas=${medicion.ventanasConVariasFilas}` a la línea `RASTRO pantalla apagada` (`:466`).
- Junto a `:536`, agregar `expect(clasificacion.filas, 'el servidor tiene más filas que lecturas entregadas por el rastro nativo: otra capa está enviando').toBeLessThanOrEqual(informeDelPlugin.entregados);`. Usar los nombres reales de las variables del spec.
- La aserción de `:536` se deja como está.

**Tests de aceptación**, en `e2e/tests/medicion-del-rastro.vitest.ts`, dentro de `describe('medirRastro: emparejamiento por ventana de tiempo y tramo')`, usando los helpers existentes (`todas`, `atrasada`, `en`, `fij`, `puntos`, `PASO`, `medir`):
- **17.** «Dos lecturas reales del fused en un mismo tramo, separadas por el filtro de 25 m, no son un duplicado (CI 1-dic)». La fila 9 se reemplaza por una en `puntos[9] + 0.1·PASO` de latitud, con sello `fij(10).enviadaEnMs + 300`, y se agrega otra en `+0.7·PASO`, con sello `+2_500`. Esperado: `duplicadas` vacío, `perdidas` vacío y `ventanasConVariasFilas === 1`.
- **18.** «La misma lectura dos veces en una ventana sigue siendo un duplicado». Se agrega una copia de la fila 9 con `recibidoEnMs + 4_000`. Esperado: `duplicadas` igual a `[fij(10)]`.
- Siguen en verde todos los tests existentes, en particular el 4, el 15 y «detecta la fijación perdida y la duplicada».

**Rojo primero:** escribir el 17 y el 18 y registrar el rojo con `--rojo` (el 17 falla hoy). Después, el cambio y el verde con el comando idéntico.

Verificación:
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-e2e-apk-r2 1 [--rojo] '~/bin/carga-segura seg-apk-vitest -- npx vitest run e2e/tests/medicion-del-rastro.vitest.ts'`
- `verificar.sh seg-e2e-apk-r2 1 '~/bin/carga-segura seg-apk-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-e2e-apk tests/Feature/RastroSinDuplicadosTest.php'`

Commit: `test(apk): el rastro con pantalla apagada cuenta como duplicada la misma lectura, no dos lecturas reales que el filtro de 25 m deja en un mismo tramo`.

## Verificación final

- `verificar.sh seg-e2e-apk-r2 final '~/bin/carga-segura seg-apk-vitest -- npx vitest run e2e/tests'`
- `verificar.sh seg-e2e-apk-r2 final 'red-team-fuzzer .'`
- `verificar.sh seg-e2e-apk-r2 final 'universal-pattern-detector --with-semgrep .'`

(`tsc -p e2e/tsconfig.json` ya falla en la base por la falta de los tipos de `@playwright/test`. No se usa como compuerta.)

Reglas:
- Comandos en primer plano.
- Repetir un comando fallido idéntico.
- **Nunca** editar `verificacion.txt`.
- No cambiar `CARGA_MAX_TRABAJOS`.
- Nada sin commitear fuera de `.superpowers/`.
- Sin `--no-verify`.
- No tocar el filtro de 25 m, el paso del recorrido, la cola nativa, el endpoint ni otros umbrales.

## Fuera de alcance

El código de la app Android, el servidor, otros specs, push, PR y merge. La prueba en emulador la hace el CI del Xeon.

PLAN_LISTO
