# Plan: consolidación del release del panel (seguridad, accesibilidad, panel de formularios y B-2)

Worktree `/home/cesar/Dev/muni/.worktrees/vp-integracion-front-20261106` (rama `release/ferias-front-20261106`, integración
APROBADA). Registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh consolidacion <N|final> [--rojo] '<cmd>'`.
Emulador: config temporal fuera del repo, puertos 8851+ (firestore 8851, auth 8852, functions 8853, hub 8854), candado
`/tmp/claude-1000/emulador-consolidacion.lock`, `JAVA_TOOL_OPTIONS=-Xmx1g`. Merges con `git merge --no-ff <rama>`;
commits en español sin atribución a IA. No hagas push. Decisiones vigentes: tenant en compatibilidad; panel sin tema
oscuro; D1; reportes con la tabla exacta (Re-plan v3 de la integración); devs nunca obtiene `exportar_contacto`.

## Diagnóstico

Ramas APROBADAS por separado que faltan en el release: `feature/claude-vp-auditoria-etapa2-20261107` (seguridad: M-1, M-2,
M-3, B-1, B-3, B-4, B-5; base `a05b1ca`), `feature/claude-vp-a11y-etapa2-20261107` (accesibilidad; base `a05b1ca`),
`feature/claude-panel-formularios-20261107` (pantalla de formularios contra la API de formularios; base `78f94e7`).
Pendiente B-2 de la auditoría (`/home/cesar/Dev/reports/muni/ferias-20261106/auditoria-funciones-etapa2.md`): en reportes,
`evaluarFrecuencia` también en `reporteVentas`, el resumen no lee `compradores`, `consumeAppCheckToken` en sus callables.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son merges de ramas aprobadas y una corrección puntual.

## Tarea 1 — Merge de seguridad

Merge de `feature/claude-vp-auditoria-etapa2-20261107`. Resolución: conservar lo integrado (reportes y bitácora con la
fuente única y `puedeAlguna`) y aplicar las correcciones de seguridad a TODO `index.js` (incluidas las funciones de
reportes y bitácora, que la rama de seguridad no veía: guardia doble `appCheckDesactivado()` y `consumeAppCheckToken` en
administración y exportación) y a la regla de `historial` (tipos reservados al servidor fuera del catálogo del cliente,
`detalles.operacion` reservado). `exportar_contacto` queda en `PERMISOS` y `PERMISOS_FIJOS.devs` NO lo incluye (devs nunca
obtiene contacto): ajusta `PERMISOS_FIJOS` si hace falta y su test. Unit + reglas + funciones en verde.

## Tarea 2 — Merge de accesibilidad y del panel de formularios

Merge de `feature/claude-vp-a11y-etapa2-20261107` y luego `feature/claude-panel-formularios-20261107`, conservando ambos y
aplicando los patrones de accesibilidad (foco tras guardar, región viva, 24×24, aria-invalid) también a pantallas que la
rama de accesibilidad no veía (reportes, bitácora, formularios). Cada página nueva con su bloque propio en `firebase.json`
igual a `/historial/**`. Unit en verde.

## Tarea 3 — B-2 en reportes

`reporteVentas` aplica `evaluarFrecuencia` como la exportación; el resumen no lee `compradores` (solo el detalle). Tests
del informe (frecuencia y que el resumen no toque `compradores`).

## Tarea 4 — Verificación final completa

`final`: `npm run test:unit`, reglas completas con 0 fallos, funciones (unit + integración), `copiarCompartido --verificar`,
build + `verificarBundle` en modo CI, `red-team-fuzzer .`, `universal-pattern-detector --with-semgrep .`, y `git status` limpio.

## Fuera de alcance

E2E y filtro de listado por municipio (se integran en una segunda pasada cuando se aprueben).

PLAN_LISTO
