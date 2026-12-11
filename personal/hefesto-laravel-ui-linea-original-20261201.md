# Línea original de Hefesto — lo que dicen las tres fuentes (dev-2c [e595f7], 1-dic)

## Hallazgo: el artifact y el sitio no son la misma línea

| | Artifact «Hefesto UI — Kit de componentes» (`hefesto.css`) | hefesto-studio.cl (CSS de la portada + captura) |
|---|---|---|
| Tema por omisión | claro (`--hf-bg #f5f6f8`) | oscuro (`--bg #101110`) |
| Fondo oscuro | `#0b0f14` (azulado) | `#101110` (casi negro, neutro) |
| Acento / botón primario | verde azulado `#0f766e` en claro, **ámbar `#f59e0b`** en oscuro | **coral `#ff744b`** en oscuro; `#b74322` / `#aa3717` en claro |
| Marca | acero `#44566c` / `#223b59`, durazno `#feaf84`, brasa `#dd7f4b`, oro `#eab02c` | no usa el acero; coral y crema |
| Texto secundario oscuro | `#7a8ba8` (azulado) | `#a5a79e` (gris cálido) |
| Claro | gris frío `#f5f6f8` | crema `#f4f2eb` / `#eeeee5` |
| Tipografía | DM Sans + DM Mono | pila del sistema (`ui-sans-serif, system-ui`) + mono del sistema |

El artifact es, token por token, lo mismo que el kit de hoy (el kit se sincronizó hacia él: commit `2622da9`). La
única diferencia de tokens: el kit usa IBM Plex en oscuro y `--hf-topbar-h: 52px`; el artifact usa DM Sans y 56 px
en los dos temas.

La descripción de la orden (casi negro principal, coral en el primario, segunda línea en gris, etiquetas en mono,
crema como claro, marca gigante al pie) es la del **sitio**, no la del artifact. «Donde difieran manda el artifact»
dejaría el kit como está (ámbar y acero), que es lo contrario de lo descrito.

**Recomendación:** paleta, tema principal y tratamiento tipográfico del **sitio**; estructura, componentes y
animaciones del **artifact** (repintados con esa paleta). Necesita confirmación de César: es la marca.

## Paleta del sitio, tal como está declarada

| Rol | Oscuro (principal) | Claro crema | Claro neutro (tercer tema del sitio) |
|---|---|---|---|
| fondo | `#101110` | `#f4f2eb` | `#ffffff` |
| papel / sección | — | `#eeeee5` | `#f3f5f7` |
| panel / tarjeta | `#191b19` | `#eae9df` | `#f3f5f7` |
| línea / borde | `#343630` | `#c3c8b7` | `#dbe0e6` |
| texto | `#f0f0e8` | `#20271e` | `#18202b` |
| texto secundario | `#a5a79e` | `#59614f` | `#566170` |
| acento | `#ff744b` | `#b74322` (y `#aa3717`) | — |

## Contraste medido (fórmula WCAG; píxeles de la captura y variables de la portada)

| Par | Razón | ¿Cumple? |
|---|---|---|
| texto del botón `#101110` sobre coral `#ff744b` | 7,08:1 | sí |
| texto blanco sobre coral | 2,67:1 | **no**: el texto del primario tiene que ser el oscuro |
| coral sobre fondo `#101110` / panel `#191b19` | 7,08 / 6,48 | sí |
| segunda línea gris `#a5a6a0` sobre `#101110` | 7,72:1 | sí |
| texto secundario `#a5a79e` sobre fondo / panel | 7,77 / 7,11 | sí |
| etiqueta mono `#7a7c75` sobre fondo / panel | 4,48 / 4,10 | **no** (texto chico): subir a `#8b8d85` (5,15 sobre panel) |
| borde `#343630` sobre fondo | 1,55 | decorativo sí; **no** sirve como borde de campo (3:1) |
| crema: texto `#20271e` | 13,1–13,7 | sí |
| crema: secundario `#59614f` sobre bg / panel | 5,77 / 5,30 | sí |
| crema: acento `#b74322` sobre bg / panel | 4,88 / 4,48 | en panel **no** por poco: usar `#aa3717` (5,27) para texto |
| crema: texto claro sobre botón `#b74322` | 4,88–5,47 | sí |
| crema: titular gris `#9a9c94` sobre `#eeeee5` | 2,38 | **no** (ni como texto grande, 3:1): oscurecer a ~`#6f7269` o más |
| crema: borde `#c3c8b7` | 1,53 | decorativo sí; no para campos |

Ajustes que el kit necesitaría sin cambiar la línea: etiqueta mono un punto más clara, un token de borde de campo
≥3:1 en cada tema (el sitio no lo tiene), el gris de titular de la sección crema más oscuro, y acento de texto
`#aa3717` en claro.

## Lo que cambia en el kit si César confirma el sitio como paleta

- Los 53 tokens `--hf-*` de las dos hojas (y el tema Filament «Forja», que hoy es acero): `--hf-bg`, `--hf-surface*`,
  `--hf-panel`, `--hf-text`, `--hf-muted`, `--hf-hint`, `--hf-border*`, `--hf-accent*`, `--hf-on-accent`,
  `--hf-focus`, `--hf-ring`, `--hf-brand-*`, y los cuatro estados (ok, warn, danger, info) recalibrados sobre el
  fondo nuevo.
- Tema por omisión: oscuro. Hoy `:root` es claro y el oscuro entra por `prefers-color-scheme` o `data-hf-theme`.
- Tipografía: decidir entre la pila del sistema (sitio) y DM Sans (artifact); IBM Plex sale en cualquier caso.
- Tokens nuevos: escala de titulares de sitio, etiqueta mono en mayúsculas, gris de segunda línea.
- Todas las pruebas de contraste del repo leen los hexadecimales: se rehacen con el plan (`kit-linea-original`, que
  absorbe `kit-tokens-base`).
- Todo queda pendiente de `/design-sync`, y el artifact habría que republicarlo con la paleta nueva.

## Lo que el sitio no define y el kit tendrá que definir (reporte de dev-88, passkey del Dueño)
Medido por esa sesión sobre el CSS del sitio; sin verificar por mí todavía.
- **`--hf-on-accent` en claro:** el primario deja texto `#161611` sobre `#b74322` → 3,32:1 (falla). Con texto claro,
  5,47:1. Tampoco hay hover del primario en claro (`#ff916f` es solo del oscuro).
- **`--hf-field-border`:** el campo usa `#555d49` sobre `#10140e` → 2,7:1 (falla 3:1) y no tiene variante clara.
- **Estados** (ok, warn, danger, info; fg, bg y borde): el sitio no los tiene. Hay que calibrarlos sobre `#101110` y
  sobre crema.
- **Botón de peligro:** no existe en el sitio.
- **Variante clara** de diálogo, tarjeta de plan y cifra: el sitio usa literales oscuros (`#1a1d17`, `#191c16`,
  `#1d201a`) sin contraparte.
- Tipografía real del sitio según esa lectura: Arial y Courier New (pila del sistema).

Consecuencia: «paleta del sitio» no alcanza sola; el kit completa lo que falta (estados, campos, peligro, claro)
manteniendo la línea. Lienzo de referencia con las brechas marcadas: artifact `MyFJLBgoqpX1Dci8JPQPzW`.

## Decisión de César (1-dic ~22:00, vía dev-8a)
Paleta, tema principal oscuro y tipografía del SITIO (pila del sistema); estructura, componentes y animaciones del
ARTIFACT, repintados. Texto oscuro sobre el coral y los tres tonos corregidos. Modal/Dialog en la segunda ola.

## Paleta candidata calibrada (dev-2c, cálculo WCAG; base del plan `kit-linea-original`)
Superficies oscuras: bg `#101110`, surface `#141511`, surface-2 `#191b19` (panel del sitio), surface-3 `#1f211e`.
Superficies claras (crema): bg `#eeeee5`, surface `#f4f2eb`, surface-2 `#eae9df`, surface-3 `#e5e8dc`.
Mínimo de cada fila = peor caso sobre las cuatro superficies de su tema.

| Token | Oscuro | mín. | Claro (crema) | mín. |
|---|---|---|---|---|
| text | `#f0f0e8` | 14,16 | `#20271e` | 12,34 |
| muted | `#a5a79e` | 6,66 | `#59614f` | 5,21 |
| hint (y etiqueta mono) | `#8f9189` | 5,08 | `#5f6656` | 4,80 |
| field-border / overlay-border (P2) | `#73756d` | 3,47 | `#7d8472` | 3,12 |
| accent (coral; texto y foco) | `#ff744b` | 6,07 | `#aa3717` | 5,17 |
| accent-strong (hover) | `#ff916f` | — | `#8f2d12` | — |
| on-accent (P1) | `#101110` → 7,08 | | `#ffffff` → 6,43 (8,23 en hover) | |
| ok-fg / bg | `#5bd08a` / `#10261a` (8,24) | 8,37 | `#1d6b45` / `#dcebdc` (5,23) | 5,22 |
| warn-fg / bg | `#f2b441` / `#2a2008` (8,70) | 8,79 | `#7a5200` / `#f3e6c4` (5,58) | 5,57 |
| danger-fg / bg (P3) | `#ff7389` / `#2e1217` (6,64) | 6,23 | `#a61b3a` / `#f6dfe0` (5,83) | 5,95 |
| info-fg / bg | `#7fb2ff` / `#101f33` (7,67) | 7,50 | `#1f5a9e` / `#dfe7f0` (5,58) | 5,61 |
| on-danger (P4, botón de peligro) | `#101110` → 7,27 | | `#ffffff` → 7,40 | |
| bordes de estado (≥3:1 vs su bg y surface-3) | ok `#3f9a66` 4,58 · warn `#b08427` 4,72 · danger `#d0566a` 4,03 · info `#5b87c9` 4,44 | | = fg de su estado | |
| accent-soft | `#2a1710` (texto 14,9; coral 6,39) | | `#f3ddd2` (texto 11,7; acento 4,92) | |
| logo-plate / fg | `#d6d6cf` / `#101110` (12,96) | | `#ffffff` / `#101110` (18,9) | |

Riesgo a resolver en el plan: el peligro y el coral quedan casi iguales (1,03:1 en oscuro, 1,15:1 en claro). El
peligro nunca puede depender del color: icono + palabra («Error:») siempre, y el tono de peligro corrido hacia el
carmesí/rosa lo más que permita el contraste. P5 (variante clara de tarjetas, diálogo y cifra) se cierra solo:
todos usan `--hf-surface*`, que tiene valor en los dos temas.

## Planes ya escritos que dependen del color
`kit-contraste-estados` (A1–A3), `kit-foco-marca`, `ui-contrato-de-contraste`: no se sellan hasta fijar la paleta.
No dependen: `arcop-acreditacion-path` (sellado), `kit-tacto-44`, `ui-dialogos-paridad`, #18.
