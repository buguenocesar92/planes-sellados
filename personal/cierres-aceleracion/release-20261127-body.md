Release 2026-11-27: develop a main.

Incluye:
- #142 motor declarativo (TypeSpec → CRUD declarativo).
- #144 cierres de aceleración: `@statemachine` (TypeSpec, Rust/Wasm, PHP, acciones Filament), `ChileProvider` de Faker
  (PHP) y datos sintéticos (`hefesto-data synth`), servidor MCP `tools/mcp-hefesto-context`, suite de `hefesto/php` con
  su propio vendor en CI.
- #129 concurrencia del preview por PR, #130 CI de Claude al Xeon, #126 retorno de main.

Requisito previo: #147 (lecturas autenticadas y sin campos encrypt en `hefesto_crud`) fusionado en develop.
El scaffold no despliega al fusionar a main (`desplegar.yml` solo corre en proyectos generados).
