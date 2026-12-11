# Anexo 2 del arquitecto (10-dic) — Tarea 1, `[2c]` INP

**Hallazgo del constructor (medido en build y en dev):** el clic tarda 624–776 ms; sin el `filter` de las manchas, 40–56 ms.
La causa es el `blur-[110px]`/`blur-[120px]` de las dos manchas que GSAP anima sin parar en `FondoAurora.astro:44-55`
(capa fija z-10 sobre todo el contenido): coste de pintado por frame, no JavaScript.

**Decisión A — se permite tocar `astro-front/src/components/FondoAurora.astro`** (solo ese archivo y su test):
- Quitar `filter: blur(...)` (clases `blur-[…]`) de los elementos que se animan. La suavidad la da el `radial-gradient`
  existente; si hace falta más difuminado, ampliar las paradas del gradiente, nunca un `filter` animado.
- Mantener `prefers-reduced-motion` (sin animación) y el aspecto general (mira la captura antes/después).
- Test vitest `tests/fondoAurora.test.ts` (lee el archivo con `readFileSync`): ningún elemento con animación GSAP lleva clase
  `blur-` ni `filter:`; fase roja antes del cambio con `verificar.sh nextia-completar 1 --rojo`.
- La verificación de la Tarea 1 exige `[2c]` PASS (umbrales sin cambios: 200 ms).

**Decisión B — el reinicio de `estado.latencia` en `instrumento()` del arnés SÍ se corrige**: es un error de medición
(cada interacción debe medirse por separado; hoy la segunda arrastra la primera). Va con test vitest de la función pura que
acumula la latencia (o, si no es extraíble, comprobación por `readFileSync` de que se reinicia al empezar cada interacción) y
fase roja. No cambia umbrales, ventanas ni repeticiones. Commit aparte:
`fix(front): el arnés mide la latencia de cada interacción por separado`.

Orden: B, luego A, luego la verificación completa de la Tarea 1, y seguir con las Tareas 2, 3 y final.
Si con A y B `[2c]` sigue en FAIL, parar y reportar con números.
