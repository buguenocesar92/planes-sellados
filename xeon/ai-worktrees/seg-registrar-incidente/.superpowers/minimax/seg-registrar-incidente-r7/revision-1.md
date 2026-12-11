**Revisión de `seg-registrar-incidente-r7`, ronda 1: sin ítems bloqueantes.**

Contrasté el diff (un commit, cinco archivos) con el plan y con `verificacion.txt`. No ejecuté nada.

**Criterios de aceptación**

- **r1 (variante propia):** cumplido. `BarraDeSala.tsx:270` pasa a `variante="registrar"` y `Boton.tsx:53` la define. El test nuevo afirma `bg-registrar` y la ausencia de `bg-peligro-solido`. La línea de `peligro` en `Boton.tsx:52` queda intacta.
- **r2 (tokens y contraste):** cumplido. Los tres tokens `--consola-registrar-*` existen en claro (`consola.css:223-225`) y en oscuro (`consola.css:330-332`), con su puente en `@theme inline` (`consola.css:432-434`). Recalculé a mano los números del comentario y coinciden:
  - Fondo `#c8102e`: tono ≈ 350°, saturación ≈ 85 %, luminosidad ≈ 42 %, o sea rojo y no rosado.
  - Texto blanco sobre el fondo: 5,9:1.
  - Fondo contra la barra: 2,1:1, por eso el 3:1 lo lleva el borde.
  - Borde `#ff8195`: 5,2:1 contra `#0d3a44` y 7,7:1 contra `#05171c` (modo noche).
  - Con `hover:brightness-110` el texto queda en ≈ 5,0:1, sigue sobre AA.
- **`peligro` sin tocar:** `--consola-peligro-*` no cambia en ningún tema y el test lo fija.

**Verificación**

- La secuencia es la del plan: rojo registrado con `--rojo` (5 fallos, los esperados), verde con 704/704, `tsc` con salida 0, y la final con Vitest, `tsc`, `red-team-fuzzer` (0 ALTO, 0 MEDIO) y `universal-pattern-detector` (0 ALTO, 0 MEDIO).
- Todos los bloques tienen inicio y fin.
- El comando de Vitest agrega `resources/js/consola/botonRegistrarContraste.test.ts` al del plan. Es necesario, porque el test nuevo vive fuera de los directorios listados.
- Los fallos del rojo son coherentes con el diff: tokens ausentes y la clase `bg-peligro-solido` en el botón.

**Seguridad y alcance**

Solo CSS, una variante de botón y tests. No hay superficie de inyección, IDOR, SSRF ni secretos, y no hay cambios fuera de alcance.

**Observaciones no bloqueantes**

1. `BarraDeSala.registrar.test.tsx:60`: el test no afirma `border-borde-registrar` ni `border-2!` en el botón. El 3:1 contra la barra depende de ese borde, y quitarlo de `Boton.tsx:53` no rompería ningún test. El plan no lo exigía literalmente; conviene sumar las dos aserciones en una próxima pasada.
2. `botonRegistrarContraste.test.ts:50-51`: los colores de la barra (`#0d3a44`, `#05171c`) están escritos a mano en vez de leerse de `--marca-acento-profundo` y `--marca-superficie-oscura-2`. Si la paleta cambia, el test seguirá midiendo contra los valores viejos.

VEREDICTO: APROBADO
