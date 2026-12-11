# venta-puestos — vp-plantillas-feria (7-nov-2026)

Rama `feature/claude-vp-plantillas-feria-20261106` (worktree `/home/cesar/Dev/muni/.worktrees/vp-plantillas-20261106`,
base `feature/claude-venta-servidor-20261106`). **Aprobado** por Codex (`revision-4.md`, exit 0). Rama local:
el plan no pide push, merge ni despliegue.

## Qué hace

Dos callables de administración (ADR-001) que crean una feria nueva copiando otra o una plantilla guardada, y
guardan una plantilla desde una feria existente:

- `adminGuardarPlantilla` → guarda `plantillas_feria/{id}` con una lista blanca del contenido de la feria
  (descripción, ubicación, límite diario, sectores, rubros, tipos de procedencia, precios, agenda de pagos,
  normas del comprobante y los puestos agregados a mano). No copia ventas, compradores, inscripciones, reservas,
  cupos, vendedores, historial ni tenant.
- `adminCrearFeriaDesdePlantilla` → crea la feria nueva con la agenda desplazada, la tarifa vigente como
  versión 1, los puestos extra disponibles y el espejo `inscripciones_publicas` cerrado. Nace **desactivada**
  y con inscripciones **cerradas**: se revisa antes de operar.

Núcleo puro compartido (`app/src/lib/plantillaFeria.js`, copiado byte a byte a `functions/compartido/`),
núcleo de permisos/tenant de las funciones (`functions/src/plantillas/nucleo.js`), idempotencia por
`operaciones_admin`, reglas de lectura de `plantillas_feria` por municipio (escritura solo del servidor) y
los tres diálogos del panel («Duplicar feria», «Crear desde plantilla», «Guardar como plantilla»).

## Verificación

- `npm run test:unit`: 222 archivos, 1924 tests, verde. `npm --prefix functions run verificar-compartido`: la
  copia de `functions/compartido` coincide con `src/lib`.
- Batería de funciones (unit + integración contra emulador) verde; `comparar-reglas.sh` → **IDENTICAS** (los
  83 fallos de la suite de reglas son preexistentes de la base y no se tocan).
- `npm run build` OK. `red-team-fuzzer`: 0 ALTO, 0 MEDIO. `universal-pattern-detector --with-semgrep`: 0 ALTO,
  0 MEDIO (solo BAJOS de la línea base).
- En vivo en el panel real con emuladores: los tres diálogos, el desplazamiento de la agenda, la llamada real a
  la callable y la bitácora. Capturas en `/tmp/claude-1000/vp-plantillas-feria/capturas/`.

Detalle completo en `.superpowers/minimax/vp-plantillas-feria/reporte.md` del worktree.
