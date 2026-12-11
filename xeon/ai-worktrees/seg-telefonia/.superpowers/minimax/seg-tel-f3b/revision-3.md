Revisé el diff de las 4 tareas contra el plan sellado y contrasté `verificacion.txt`.

**Verificaciones:** están en orden.
- Hay un rojo registrado con `--rojo` en las Tareas 1 a 3: 6 fallos, que coinciden con los tests nuevos del diff.
- Cada tarea tiene después su verde de Vitest (756/756) y de `tsc`.
- La Tarea 4 pasa Pest (56 tests).
- La final pasa con Vitest, tsc, Pest, PHPStan («No errors»), `red-team-fuzzer` (0 ALTO, 0 MEDIO) y `universal-pattern-detector` (0 ALTO, 0 MEDIO).
- Los fallos de `carga-segura` («Read-only file system») y el bloque interrumpido quedaron superados por corridas idénticas posteriores en verde, y el interrumpido está marcado RETIRADO con nota.
- Los ítems de las revisiones 1 y 2 están resueltos: commits hechos y verificaciones en verde.

**Criterios del plan:** se cumplen.
- u1: la barra va después del encabezado.
- u3: hay columna «Llamadas del 1511» dentro del tablero.
- s1 a s4: icono, «Sonando», tokens existentes. El contraste de `#a3132a` sobre `#f7dde1` es de unos 6,1:1, y en oscuro unos 5,4:1. No hay animación.
- t1 a t3: sin «Pedir ubicación», la llamada que timbra queda fuera de la columna y aparece al contestar.
- No hay problemas de seguridad: solo cambia la presentación, el número sigue enmascarado y no se toca el backend.

**Cambios pedidos:**

1. **`resources/js/consola/components/sala/BarraLlamadaEntrante.tsx:74`**: la barra se tapa con la franja de pánico (u2, WCAG 2.4.11).
   - **Qué está mal:** la barra es `sticky top-0 z-20`. La franja de pánico (`AvisosDeSla.tsx:361`) también es `sticky top-0`, pero con `z-30`. Bajo 1280 px, con un pánico activo y una llamada timbrando, al desplazar la columna las dos se pegan en `top: 0`. La franja tapa la barra, y con ella el botón «Registrar desde esta llamada» y el texto «Sonando».
   - **Es incoherente con el propio diff:** `ZonasDeLaSala.tsx:34` y el `scroll-pt` de `Sala.tsx:378` suman las dos alturas, como si estuvieran apiladas. El resultado es la barra oculta y un hueco bajo la franja.
   - **Corrección:** cambiar `top-0` por `top-[var(--consola-alto-franja-panico,0px)]` en la clase de la barra.
   - **Test:** en `resources/js/consola/pages/Sala.llamadaDel1511.test.tsx` (test «pone la barra después del encabezado…», línea `expect(barra.className).toContain('top-0')`), afirmar `toContain('top-[var(--consola-alto-franja-panico,0px)]')`.

2. **`resources/js/consola/components/sala/estiloRegistrar.ts:2`**: la constante es una copia, cuando el plan (Tarea 2, punto 2) dice «no copiarlas».
   - **Qué está mal:** `CLASES_DE_COLOR_REGISTRAR` repite literalmente la cadena de la variante `peligro` de `components/ui/Boton.tsx:50`. Ahora el rojo vive en dos sitios que pueden divergir. Además, como los dos botones ya usan `variante="peligro"`, el `className` añade las mismas clases dos veces.
   - **Corrección:**
     - En `Boton.tsx`, exportar el mapa de variantes (`export const CLASES_POR_VARIANTE`).
     - En `estiloRegistrar.ts`, definir `export const CLASES_DE_COLOR_REGISTRAR = CLASES_POR_VARIANTE.peligro;`.
     - En `BarraDeSala.tsx:271` y `BarraLlamadaEntrante.tsx:93`, quitar el `className={CLASES_DE_COLOR_REGISTRAR}` redundante y dejar `variante="peligro"`.
   - **Test:** en `BarraDeSala.registrar.test.tsx`, comparar contra `CLASES_DE_COLOR_REGISTRAR` importado en vez de la cadena escrita a mano.

VEREDICTO: CAMBIOS
