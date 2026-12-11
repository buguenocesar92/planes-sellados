# Plan: idempotencia global de la venta y App Check sin escape en producción

Worktree `/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106` (rama `feature/claude-venta-servidor-20261106`).
Registra con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-venta-idempotencia <N|final> [--rojo] '<cmd>'`.
Emulador: envoltorios ya usados en esta rama (`/tmp/claude-1000/vp-venta-servidor/`), candado
`/tmp/claude-1000/emulador-vp-venta-servidor.lock`, `JAVA_TOOL_OPTIONS=-Xmx1g`. Commits `git commit --only -- <rutas>`,
español, sin atribución a IA. Si cambias módulos de `src/lib`, regenera y verifica `functions/compartido`.

## Diagnóstico

Revisión independiente (7-nov):
1. `app/functions/src/venta/registrarVenta.js:31`: el documento de idempotencia vive en
   `ferias/{feriaId}/operaciones_venta/{hash(uid:clave)}`. La misma clave usada en OTRA feria con otro cuerpo registra
   una segunda venta en vez de `idempotencia_conflicto`.
2. `app/functions/src/index.js:30`: App Check se apaga con solo `FUNCTIONS_EMULATOR=true`; un `.env` mal puesto en
   producción lo desactivaría.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son dos correcciones puntuales.

## Tarea 1 — Idempotencia global por usuario y clave

- Mover el registro a la colección raíz `operaciones_venta/{hash(uid:clave)}` (mismo hash), con `feriaId` dentro del
  `requestHash` (la feria forma parte del cuerpo comparado). Misma clave + misma feria + mismo cuerpo → misma respuesta
  sin escribir; misma clave con otra feria u otro cuerpo → `idempotencia_conflicto`.
- Reglas: `match /operaciones_venta/{id} { allow read, write: if false; }` en la raíz (corte barato), y conservar la
  denegación de la subcolección antigua.
- Tests (unitario del núcleo + integración en emulador): agrega el caso del revisor: vendedor asignado a f1 y f2 vende
  con la misma clave en f1 y luego en f2 → la segunda es `idempotencia_conflicto` y no hay segunda venta ni cupo
  consumido; y que el replay en f1 sigue devolviendo la respuesta original. Test de reglas: el cliente no lee ni escribe
  `operaciones_venta/*`.
- Commit: `fix(funciones): la idempotencia de la venta es global por usuario y clave`.

## Tarea 2 — App Check sin escape en producción

- `enforceAppCheck` solo se desactiva si `process.env.FUNCTIONS_EMULATOR === "true"` **y** no existe
  `process.env.K_SERVICE` (presente en Cloud Run/Functions v2). Test unitario de la función que decide (con ambos
  entornos simulados). Commit: `fix(funciones): App Check no se puede apagar en producción`.

## Tarea 3 — Verificación final

`final`: `test:unit`, `test:funciones` (envoltorio, exit 0), reglas sin fallos nuevos vs la base (comparación),
`copiarCompartido.mjs --verificar && npm run build`, escáneres.

## Fuera de alcance

Rate limit y TTL de `operaciones_venta` (pendiente documentado en `docs/venta-servidor.md`).

PLAN_LISTO
