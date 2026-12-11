# inventario-graneros — exportador-csv-injection (PR #5)

Rama `bugfix/dev-68-exportador-csv-injection`, worktree `~/ai-worktrees/inv-exportador-csv`.
Origen: `inventario-graneros-verificacion-pendientes-20261130.md`, punto (a). **El PR #5 no se fusiona: espera la decisión de César.**

## Ronda 1 (30-nov)

- `5e70c3b` tests de aceptación, `8d7bc05` clase `FormulasDePlanilla`, `738e41e` exportador y lector.
- Aprobada por el revisor del flujo. Después, Codex revisó el diff del PR y pidió CAMBIOS (4 hallazgos).

## Ronda 2 (1-dic)

HEAD `c4e4784`. Commits nuevos: `47bd701` (tests de aceptación de la ronda 2) y `c4e4784` (código).

| Hallazgo de Codex | Decisión | Qué quedó |
|---|---|---|
| Alta: se pierden textos reales con apóstrofo inicial | Se corrige | Al exportar se antepone `'` si la celda empieza con un gatillo o con `'`; al importar se quita exactamente un `'` inicial. `restaurar(neutralizar(x)) === x` para todo texto. |
| Media: gatillos de ancho completo y espacios Unicode | Se corrige | `＝ ＋ － ＠` cuentan como gatillo, y también `\s` y `\p{Z}` (NBSP incluido) antes de un gatillo. UTF-8 inválido se escapa igual. |
| Media: números negativos válidos | Se corrige | El exportador escribe todo como `StringCell` (no hay celdas numéricas). Una cadena que es un número válido (`-5`, `-1.5`, `-1e5`, `-1E-3`, `-.5`) no se escapa; `-2+3` y `-A1` sí. |
| Media: los tests prometían CSV | Se ajusta el texto | Los comentarios dicen qué se prueba (el .xlsx) y qué no (CSV, Excel, LibreOffice). Test nuevo que lee el tipo de cada celda del XML con DOM. |

Único archivo con cambio de código: `app/Support/Inventario/FormulasDePlanilla.php`. En `ExportadorDaf.php` solo cambió un comentario.

### Desviación de lo pedido: sin PhpSpreadsheet

Se pidió un test que abriera el .xlsx con PhpSpreadsheet (`getDataType`, `isFormula`). PhpSpreadsheet no está en
`composer.json` ni en `composer.lock`, y el plan sellado excluye agregar dependencias. No la agregué. El test
equivalente lee el XML de cada hoja con DOM y exige `t="inlineStr"`, sin `<f>` ni `<v>`, en toda celda con
contenido. El Reader de openspout no sirve para esto (convierte en fórmula todo texto que empieza con `=`).
Si se quiere PhpSpreadsheet de verdad, es agregarla como `require-dev` en otra ronda.

### Consecuencia aceptada del escape reversible

Al importar, todo apóstrofo inicial se trata como marca de texto. Una planilla que no salió del exportador y trae
un apóstrofo literal inicial lo pierde (`'hola` entra como `hola`). La ida y vuelta exportar → importar sí es exacta.

### Verificación (en `verificacion.txt` del carril)

- Rojo antes del código: 42 fallos (38 unitarios, 4 de integración).
- Verde: 252 pasan, 2 omitidos (`PlanillaRealTest`, preexistentes), salida 0.
- PHPStan nivel 8 completo: `[OK] No errors`. Pint: 6 archivos sin diferencias.
- `red-team-fuzzer`: 0 altos, 0 medios. `universal-pattern-detector`: 0 altos, 0 medios, 4 bajos preexistentes.

### Revisión

- Constructor: MiniMax (cuenta principal, con saldo).
- Revisor: **Codex**, cadena `codex,claude`. **VEREDICTO: APROBADO**, salida 0, sin pendientes provisionales.
- La primera pasada de `revisar` la rechazó la compuerta mecánica («verificación interrumpida»): el constructor
  corrió PHPStan y Pint en paralelo y sus marcas quedaron intercaladas. Volví a correr ambos en serie (verdes) y
  reordené ese bloque de `verificacion.txt` sin cambiar ninguna línea. Copias del original en el scratchpad de la sesión.
- La crítica de DeepSeek al plan no corrió: su freno de secretos tomó una línea del plan por una asignación de
  secreto (falso positivo) y no envió nada. El plan se selló con ese aviso.

### Publicación y CI

- Push a la misma rama: `738e41e..c4e4784`. strix-guard: sin secretos en el rango.
- CI del PR #5 (1-dic 16:45): `gh pr checks` salió 0 y los 5 checks están en `pass` (Pint + Pest, Playwright E2E,
  TypeScript + Vitest + build, Trivy, gitleaks). `headRefOid` = `c4e4784d85e4ee6d9a40e64897f34ebd3d5e7550` = HEAD local.
  El PR quedó abierto y fusionable. Los jobs esperaron cerca de una hora por un slot del CI del Xeon.

## Pendiente

- Decisión de César sobre fusionar el PR #5.
- Fuera de alcance, sin hacer: otros gatillos Unicode (formas pequeñas `﹦ ﹢ ﹣ ﹫`, U+2212, ancho cero) y la prueba
  real del paso por CSV con Excel o LibreOffice.
