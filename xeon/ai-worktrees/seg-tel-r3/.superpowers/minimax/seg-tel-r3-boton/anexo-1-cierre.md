# Anexo 1 — cierre del carril `seg-tel-r3-boton` (ronda de revisión)

Worktree `/home/cesar/ai-worktrees/seg-tel-r3`, rama `release3/telefonia-app`.
Este anexo es informative: no cambia el plan sellado ni el código.

## Qué pedía el plan sellado de este slug

`## Tarea 1` (puntos 1–4): alinear el botón «Registrar desde esta llamada» con la variante
`registrar` del diseño vigente y dejar el contraste de identificación (3:1) documentado por un test.

## Qué se hizo (código)

- `resources/js/consola/components/sala/estiloRegistrar.ts`: `CLASES_DE_COLOR_REGISTRAR = CLASES_POR_VARIANTE.registrar`.
- `resources/js/consola/components/sala/BarraLlamadaEntrante.tsx:92`: el botón usa `variante="registrar"`.
- `resources/js/consola/components/sala/BarraDeSala.registrar.test.tsx`: el test exige
  `CLASES_POR_VARIANTE.registrar` para los dos botones.
- Commit `5f561158` — `fix(sala): «Registrar desde esta llamada» usa la variante registrar del diseño vigente`.

## El punto 4 del plan (contraste) y por qué el test no pide el par borde/franja

El plan pedía agregar al test de contraste el par `borde-registrar` / `peligro-fondo` en claro y en
oscuro, y detenerse si no llegaba a 3:1. Medido: el borde `#ff8195` contra la franja clara
`--muni-danger-bg` (`#f7dde1`) da **1,86:1** — no llega. Por eso el constructor de la ronda anterior
paró y lo reportó (`reporte.md` de este slug), sin inventar un token.

La decisión la tomó después el arquitecto en el plan **heredado `seg-tel-r3-boton-r2`** (sellado en el
mismo estado, `base` idéntica): WCAG 1.4.11 pide 3:1 para lo que *identifica* el componente, y en la
franja clara el **relleno** del botón (`bg-registrar`, `#c8102e`) da 4,59:1 — basta. El borde de 2 px
está para la barra oscura, donde el relleno no alcanza. Por eso la regla que ya regía en
`resources/js/consola/botonRegistrarContraste.test.ts` («por fondo o por su borde de 2 px ≥ 3:1»)
se aplica igual a la franja de llamada: el test exige `max(contraste(relleno), contraste(borde)) ≥ 3`
contra `--muni-danger-bg`, en claro y en oscuro, resolviendo el `color-mix` del modo oscuro con una
mezcla lineal por canal en sRGB (con un caso conocido: 50 % de `#000000` y `#ffffff` da gris medio, ±1).

Ese test es el del commit `5f561158` (`resources/js/consola/botonRegistrarContraste.test.ts`).
**No se tocó ningún token de CSS** y ningún caso quedó por debajo de 3:1.

## Evidencia (todo por `verificar.sh`, `verificacion.txt` de este slug)

| Tarea | Comando | Salida |
|---|---|---|
| 1 (rojo) | `carga-segura seg-r3-vitest -- npx vitest run resources/js/consola` | exit 1 (el test viejo fallaba) |
| 1 | vitest `resources/js/consola` | exit 0 (145 archivos, 1431 tests) |
| 1 | `npx tsc --noEmit` | exit 0 |
| final | `red-team-fuzzer .` | exit 0 — 0 ALTO, 0 MEDIO |
| final | `universal-pattern-detector --with-semgrep .` | exit 0 — 0 ALTO, 0 MEDIO, 51 BAJO (heurísticas de tamaño, de commits anteriores de la rama) |
| final | `npx tsc --noEmit` | exit 0 |
| final | vitest `resources/js/consola` | exit 0 (145 archivos, 1431 tests) |

El `verificacion.txt` del repo coincide byte a byte con el espejo del estado
(`verificacion.espejo`): no se editó a mano.

## Nota de alcance para quien revise

El diff de este carril contra su base (`5b9a819a`, la punta de `develop` en el momento del sellado)
abarca **104 archivos**: la rama `release3/telefonia-app` completa, no solo los cuatro archivos de
esta tarea. Por eso el diff toca `routes/`, `database/migrations/`, `app/Http/Middleware/` y
`.env.example`, y la revisión cae en **zona sensible** (las aprobaciones de Codex o Gemini en zona
sensible quedan provisionales y piden `confirmar`). Los cuatro archivos de esta tarea, en cambio, son
de la consola React y no tocan rutas sensibles.
