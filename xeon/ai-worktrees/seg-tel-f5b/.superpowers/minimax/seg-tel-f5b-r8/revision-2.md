Los dos ítems de la ronda 1 quedaron corregidos, y no encontré problemas nuevos en el diff incremental.

1. **Desborde de la tarjeta (`Tablero.tsx`): corregido.**
   - Se reprodujo con `telefonia:demo-transcripcion` a 1440×900. Los números de `reporte.md` son lista de 339 px contra tarjeta de 351 px.
   - Ese reporte documenta la causa real: el `li` de la tarjeta no podía ceder alto, porque entre la región de transcripción y el `ul` no había ningún `min-h-0`.
   - Los cambios de la ronda 1 que no hacían nada (`xl:min-h-0` y el `min-h-0` del `ul`) se revirtieron.
   - El arreglo está en `TarjetaLlamada1511.tsx` y `TranscripcionEnVivo.tsx`: el `li` es `flex flex-col` y lleva `min-h-0` solo si hay fragmentos, `[data-transcripcion]` lleva `min-h-0`, y la región pasa a `min-h-16 max-h-40`. No usa `overflow-hidden`.
   - El E2E `e2e/tests/consola-sala-llamada-1511.spec.ts` usa `enLaAplicacion()` con `telefonia:demo-transcripcion`. Comprueba `scrollWidth <= innerWidth` y que el `bottom` de la tarjeta no supere el de su `ul`.
   - `verificacion.txt` lo respalda: el rojo falla con 944 > 885 y después viene el verde. Luego repite Vitest (1472 tests), tsc, build y los dos escáneres de la verificación final, todos con exit 0. Los 3 MEDIO de `red-team-fuzzer` son los mismos de la ronda 1, ya revisados.

2. **`Tablero.test.tsx`: corregido.** Ahora hay un test que despacha una segunda llamada `l2` sin fragmentos, hace `rerender` con `[l2]` y comprueba que la columna tiene `lg:flex-1` y no `lg:flex-[2]`. La comprobación de que la columna desaparece con `[]` quedó en un test aparte.

El E2E depende de un stack levantado con `docker run`, y `reporte.md` anota que hubo que levantar la base y Redis de ese stack. No hay cambios fuera del alcance del plan.

VEREDICTO: APROBADO
