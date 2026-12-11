# Reporte del constructor — seg-tel-r3-boton

Estado: **Tarea 1 detenida en el punto 4 (contraste). Sin commit.** Código de los puntos 1–3 hecho y verificado, sin commitear.

## Qué se hizo

1. `resources/js/consola/components/sala/estiloRegistrar.ts`: `CLASES_DE_COLOR_REGISTRAR = CLASES_POR_VARIANTE.registrar` (antes `.peligro`). Comentario actualizado.
2. `resources/js/consola/components/sala/BarraLlamadaEntrante.tsx:92`: «Registrar desde esta llamada» pasa a `variante="registrar"` (antes `peligro`).
3. `resources/js/consola/components/sala/BarraDeSala.registrar.test.tsx:106`: `expect(clasesDeColor).toBe(CLASES_POR_VARIANTE.registrar)`. El resto de las aserciones no cambió. Otros usos de `CLASES_DE_COLOR_REGISTRAR`: ninguno (solo el test y `estiloRegistrar.ts`). Los otros tests que pulsan «Registrar desde esta llamada» buscan el botón por nombre, no por clase.

## Verificación registrada (verificacion.txt)

- Rojo previo (`--rojo`, antes de implementar): Vitest `resources/js/consola` falló en `BarraDeSala.registrar.test.tsx` (1 test, «comparte las mismas clases…»). Exit 0 de `verificar.sh` (= falló, como debía).
- Tarea 1, Vitest `resources/js/consola`: primera corrida con 1 fallo en `ModalDeMotivo.test.tsx` («catálogo vacío lo dice…»), que no es del cambio y es el flake por carga ya documentado en memoria. Repetida idéntica (regla del plan): **145/145 archivos, 1428/1428 tests, exit 0**.
- Tarea 1, `npx tsc --noEmit`: **exit 0**.

## Punto 4 — contraste: NO cumple, detenido

El plan pide que `borde-registrar` (`--consola-registrar-borde: #ff8195`) tenga 3:1 contra `bg-peligro-fondo`, en claro y en oscuro. Medido con la fórmula WCAG sobre los valores de `resources/css/consola.css`:

| Tema | Fondo de la franja (`--muni-danger-bg`) | Borde `#ff8195` | Resultado |
|---|---|---|---|
| Claro | `#f7dde1` (línea 161) | **1,86:1** | **NO cumple 3:1** |
| Oscuro | `color-mix(in srgb, #ff8195 18%, #0f2025)` ≈ `#3a3139` (línea 298) | ≈ 5,3:1 (cálculo a mano) | cumple |

Para referencia, el borde contra la barra `#0d3a44` da 5,17:1 (el test existente `botonRegistrarContraste.test.ts` mide solo eso, por eso pasa).

Por qué no seguí: el plan dice «si no llega a 3:1, detenerse y reportarlo; no inventar un token». No añadí el par `borde-registrar`/`peligro-fondo` al test (quedaría en rojo) y no cambié ningún token. Por eso no hice commit: el código de los puntos 1–3 deja el botón de la franja clara (tema claro) con un borde de 1,86:1, que es un fallo WCAG 1.4.11.

## Decisión que necesita el arquitecto

Opciones, sin elegir por mi cuenta:
- (a) Un token de borde propio para la franja clara (valor a elegir por diseño que llegue a 3:1 contra `#f7dde1`; el rojo `#c8102e` da 4,59:1 contra la franja, pero no es un borde de identidad).
- (b) Que el botón de la llamada use otra variante o un borde oscuro en claro.
- (c) Aceptar el 1,86:1 de forma explícita, anotado como excepción.

Cuando decidas, el paso que falta es: añadir el par `borde-registrar`/`peligro-fondo` a `resources/js/consola/botonRegistrarContraste.test.ts` (en claro y oscuro), confirmar que pasa, y luego commit de la Tarea 1 con el mensaje del plan.

## Pendiente

- Commit de la Tarea 1: no hecho (depende del punto 4).
- Verificación final: no corrida (depende de cerrar la Tarea 1).
- Sin push, sin atribución a IA, sin tocar el plan, la skill, `~/.local/state/minimax-arquitecto` ni `CARGA_MAX_TRABAJOS`.

## Actualización (ronda de revisión, 11-dic-2026)

Lo anterior quedó superado: la Tarea 1 **sí** está commiteada (`5f561158`) y la verificación
final está en verde (vitest 145/145, `tsc` exit 0, `red-team-fuzzer` 0 ALTO/0 MEDIO,
`universal-pattern-detector` 0 ALTO/0 MEDIO). El punto 4 (contraste) lo resolvió el arquitecto en el
plan heredado `seg-tel-r3-boton-r2`: la regla es `max(relleno, borde) ≥ 3:1` contra la franja de
llamada, no solo el borde. El detalle está en `anexo-1-cierre.md` de este mismo directorio.
