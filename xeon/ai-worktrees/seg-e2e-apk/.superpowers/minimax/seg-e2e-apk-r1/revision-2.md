La ronda 2 queda aprobada. MiniMax cumplió la Tarea 1 del plan y no hay ítems pendientes de la ronda anterior.

**Lo que pedía el plan, punto por punto:**
- **El campo nuevo:** `separacionMinimaM` existe, vale 20 por omisión y rechaza cualquier valor que no sea un número finito mayor que 0 (`e2e/android/medicion-del-rastro.ts:238-242`).
- **La nueva regla de duplicado:** `hayRepetidas` marca dos filas de una misma ventana solo si tienen el mismo sello o están a menos de 20 m (`:193-204`). Reemplaza a la regla vieja, que marcaba toda ventana con más de una fila (`:337`).
- **El dato informativo:** `ventanasConVariasFilas` se calcula y sale en la línea `RASTRO`, pero no entra en ninguna aserción. La doc de la función quedó corregida.
- **El spec:** pone `separacionMinimaM: 20` con su comentario. Suma la aserción `clasificacion.filas <= informeDelPlugin.entregados` (filas en el servidor contra lecturas entregadas por el plugin) y deja intacta la aserción vieja sobre duplicadas. Los dos nombres existen: `entregados` es un `number` obligatorio de `InformeDelRastro`. `clasificacion.filas` cuenta las filas recibidas desde `desdeMs`, que caben dentro de lo que entregó el plugin. Así la aserción sigue detectando el caso de dos capas enviando.
- **Los tests 17 y 18:**
  - El 17 pone dos lecturas reales en un mismo tramo, a 0,6 tramos de distancia, unos 26 m. Están por encima de 20 m, así que no cuentan como duplicado.
  - El 18 repite la misma fila, que sigue contando como duplicado. Los dos usan los helpers que pedía el plan.
- **La evidencia en `verificacion.txt`:** coincide con el diff.
  - Vitest: rojo real del 17 (exit 1), verde con el mismo comando (39/39) y suite `e2e/tests` 82/82.
  - Pest `RastroSinDuplicadosTest`: 9/9.
  - Escáneres: 0 ALTO y 0 MEDIO. Los BAJO son de archivos ajenos a esta tarea o de tamaño de archivo.
- **Alcance y commit:** no se tocó nada fuera de lo pedido (ni la app Android ni el servidor, ni otros umbrales) y el mensaje del commit es el del plan.

**Dos observaciones que no bloquean:**
- En `verificacion.txt` hay un bloque de Pest marcado `RETIRADO`, con una nota firmada `[Arquitecto]`: la corrida se cortó esperando el candado de la suite. Después se repitió idéntica y salió en verde. Si quien lo marcó fue MiniMax, habría editado un archivo que es de solo anexar; no lo puedo confirmar desde acá.
- El comentario de `ClasificacionDeFilas.filas` dice «Todas las filas recibidas», pero son solo las filas desde `desdeMs`. Es anterior a esta tarea.

VEREDICTO: APROBADO
