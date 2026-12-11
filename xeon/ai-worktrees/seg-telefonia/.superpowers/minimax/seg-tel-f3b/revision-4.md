Los dos ítems de la revisión 3 están corregidos y no encontré problemas nuevos.

1. **Barra tapada por la franja de pánico:** corregido. `BarraLlamadaEntrante.tsx` ahora usa `sticky top-[var(--consola-alto-franja-panico,0px)]`, así que la barra queda debajo de la franja de pánico en vez de pegarse en `top: 0`. El test de `Sala.llamadaDel1511.test.tsx` afirma esa clase y el `scroll-pt` sigue siendo coherente.
2. **Rojo de «Registrar» duplicado:**
   - `Boton.tsx` exporta `CLASES_POR_VARIANTE`.
   - `estiloRegistrar.ts` define `CLASES_DE_COLOR_REGISTRAR` como `CLASES_POR_VARIANTE.peligro`, sin copia.
   - `BarraDeSala.tsx` y `BarraLlamadaEntrante.tsx` ya no pasan el `className` redundante.
   - El test compara contra `CLASES_DE_COLOR_REGISTRAR` y `CLASES_POR_VARIANTE.peligro`, y comprueba que ambos botones contengan esas clases.

**Verificaciones:** la corrida final de `verificacion.txt` empezó a las 22:40:32, antes del commit del fix (22:41:11), porque las verificaciones se corrieron con el árbol de trabajo sin commitear. Esa corrida deja Vitest 756/756, `tsc` y Pest de documentación y telefonía en verde. Los escáneres terminan con salida 0. Los "BAJO" que imprime el detector de patrones son de código anterior y no del alcance de esta tarea.

**Seguridad y alcance:** el diff incremental solo toca clases de presentación y tests, sin backend ni datos. No hay cambios fuera de alcance.

VEREDICTO: APROBADO
