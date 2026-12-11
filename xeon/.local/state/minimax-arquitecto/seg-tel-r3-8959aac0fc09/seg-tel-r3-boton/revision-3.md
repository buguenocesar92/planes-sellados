1. `resources/js/consola/botonRegistrarContraste.test.ts:116` y `:130`: el test usa `Math.max(relleno, borde)`, aunque el plan exige que `borde-registrar` tenga ≥3:1 contra `bg-peligro-fondo`. En claro, `#ff8195` contra `#f7dde1` da aproximadamente 1,86:1. La corrección exacta es asertar directamente el contraste del borde en ambos temas y resolver el token/variante hasta alcanzar ≥3:1; no debilitar el test.

El resto del commit objetivo coincide con los puntos 1–3 del plan, y las verificaciones registradas pasan, pero no prueban correctamente este criterio de contraste.

VEREDICTO: CAMBIOS
1. `resources/js/consola/botonRegistrarContraste.test.ts:116` y `:130`: el test usa `Math.max(relleno, borde)`, aunque el plan exige que `borde-registrar` tenga ≥3:1 contra `bg-peligro-fondo`. En claro, `#ff8195` contra `#f7dde1` da aproximadamente 1,86:1. La corrección exacta es asertar directamente el contraste del borde en ambos temas y resolver el token/variante hasta alcanzar ≥3:1; no debilitar el test.

El resto del commit objetivo coincide con los puntos 1–3 del plan, y las verificaciones registradas pasan, pero no prueban correctamente este criterio de contraste.

VEREDICTO: CAMBIOS
