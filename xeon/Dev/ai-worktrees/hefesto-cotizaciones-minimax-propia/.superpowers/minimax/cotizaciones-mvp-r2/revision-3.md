**Revisión ronda 3: cotizaciones-mvp-r2**

Los cinco ítems de la ronda 2 quedaron corregidos en el código y en la evidencia. Queda un solo punto, en la documentación.

**Ítems de la revisión anterior**

1. **Evidencia en rojo: corregido.** `verificacion.txt` trae ahora entradas `rojo=1` para las tareas 1 a 6, todas con salida 1:
   - T1: 3 pruebas fallan.
   - T2 y T3: `ERR_MODULE_NOT_FOUND` de `lib/privacidad.ts` y `lib/buscador.ts`.
   - T4: 5 pruebas fallan.
   - T5: 1 prueba falla.
   - T6: las 7 pruebas de bats fallan.
   Después aparece la corrida final `rojo=0` en verde.
2. **Retorno de foco con capas anidadas: corregido (`app/page.tsx:20-70`).**
   - Los efectos están separados: uno para el cajón con `[selected]` y otro para el formulario con `[modal]`, cada uno con su propio `previo`.
   - El `keydown` del cajón ignora las teclas mientras `modalAbierto.current` está activo. Ese ref se actualiza en un efecto declarado antes, así que al pulsar Esc con el formulario abierto el cajón no se cierra.
   - La verificación visual agrega el caso del formulario abierto desde el cajón. Salida: `foco:"Registrar aceptación"`, con el cajón abierto y el formulario cerrado.
3. **`@import` de Google Fonts: corregido.** `app/globals.css:1` ya no importa nada de fuera, y el error de consola de `fonts.googleapis.com` desapareció de la verificación. «no sale al exterior» quedó corregido en el texto.
4. **Vocabulario de privacidad: corregido en dos de tres frentes.** `docs/PRIVACIDAD.md` distingue ahora identificación y contacto (no sensibles) de las notas libres (`otro`, sensibles). `app/page.tsx:100` agrega la advertencia junto al campo «Notas» con `aria-describedby`. Queda un defecto en el ítem 1 de abajo.
5. **`scripts/verificacion-visual.mjs`: corregido.** Se quitó el barrido de `~/.npm/_npx`, el texto cirílico ya dice «descrito», y la comprobación de modo oscuro quedó renombrada a «la app sigue en su tema claro y conserva 4,5:1».

**Pendiente**

1. **`docs/PRIVACIDAD.md` (último viñeta de «Minimización y salidas») afirma algo falso.** Dice «La advertencia también está en la pantalla de privacidad de la app». La sección «Privacidad y datos personales» de `app/page.tsx:91` solo lista `SISTEMAS` (nombre, base y finalidad) y `comoSeBusca()`. No menciona que las notas no deben contener datos sensibles. **Corrección:** quitar esa frase. Si se prefiere conservarla, agregar en esa sección un `<p>` con el mismo texto de advertencia que `app/page.tsx:100`.

VEREDICTO: CAMBIOS
