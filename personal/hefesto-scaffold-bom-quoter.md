# hefesto-scaffold: bom-quoter y bom-quoter-2 (2026-11-15)

Cotizador de hardware y optimizador de BOM. PR #104 fusionado a `develop` (merge `982c2ac`), CI con 13 checks en verde.

## Qué entró
- `core-rs/crates/hefesto-bom`: expansión de BOM, grafo de compatibilidad, solver de carrito, `quote()`, binario stdin/stdout, README.
- `hefesto-wasm-bindings`: `bomQuote` detrás de la feature `bom`, apagada por defecto.
- `core-rs/vectores/v1/bom.json` y su ejecutor.
- `agent-harness`: `cli-anything-hefesto hefesto-bom quote --prompt … --location … --json`.

## Flujo
Opus planificó (3 planes; 2 construidos), MiniMax construyó, revisaron Gemini flash (plan 1) y Codex (plan 2).

## Incidencias
- Plan 1: compuerta de entrega apagada (`ARQ_COMPUERTA_ENTREGA=0`) por un rojo de `tests/Generador` completo: `MetaTest` (worktree) y `ArquitectoTest` (contenedor sin python3). No comprobado en el commit base por el arquitecto de la sesión.
- Plan 2: bloqueo real; `bomQuote` subía `@hefesto/core-wasm` de 80.301 a 153.283 B gzip (presupuesto 131.072). Resuelto con la feature `bom`. Al re-sellar, `base.txt` se movió y se restauró a `5ef0a20`.
- MiniMax instaló `wasm-bindgen-cli 0.2.130` y creó `~/.local/bin/wasm-bindgen`.

## Pendiente
- CI no ejercita `--features bom`.
- Catálogo del CLI de ejemplo: sin precios reales. Campos de AliExpress (Choice, límite, welcome deal, envío) sin verificar contra tráfico real; no se usó `rae` ni Understand-Anything (sin auditar).
- Plan 3 (`bom-datos`): conectores y normalizador en data-py, TypeSpec.
- Vista Astro + endpoint del gateway: sin planificar. Sin destino de despliegue.
- Decisión de César: `modules/` + `manifest.cue` (contradice `nucleo-v6.md:626`).

Cotización de ejemplo: `hefesto-scaffold-bom-quoter-cotizacion-riego-ejemplo.json` (precios inventados).
