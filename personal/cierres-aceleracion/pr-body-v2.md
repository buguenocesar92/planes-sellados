## Qué trae

Cierres de aceleración sobre el núcleo (spec `docs/superpowers/specs/2026-11-26-cierres-aceleracion-design.md`, con Enmienda 1):

- **Máquina de estados declarativa `hefesto.statemachine/v1`**: decorador TypeSpec `@statemachine` + emisor JSON + JSON Schema
  (`schemas/typespec/statemachine`, `schemas/statemachine`), crate Rust `hefesto-statemachine` con `validateTransition` en Wasm
  (feature `statemachine`), y en `hefesto/php` `Machine`, `TransitionValidator`, `TransitionContext` y el trait Eloquent
  `HasDeclarativeStateMachine` (transición atómica con UPDATE condicionado, evento `StateTransitioned` tras commit).
  Rust y PHP pasan los mismos fixtures: 24 casos, 25 máquinas inválidas, 6 contextos inválidos.
- **Datos sintéticos chilenos deterministas**: `Hefesto\Testing\Faker\ChileProvider` (PHP) y `hefesto_data.synthetic` +
  `hefesto-data synth` a Parquet (Python). RUT módulo 11, EAN-13 GS1 780, celular +569, 346 comunas CUT (SUBDERE
  `CUT_2018_v04.xls`, hash fijado), montos CLP.
- **Servidor MCP `hefesto-context`** (`tools/mcp-hefesto-context`, stdio, sin dependencias) registrado en `.mcp.json`:
  `hefesto_schema_map`, `hefesto_catalog`, `hefesto_check_tsp` (temporal aislado, imports acotados) y `hefesto_diagnostics`
  (lista blanca, entorno saneado, cupo de concurrencia, mata el grupo de procesos al vencer).
- **CI**: `contratos-node.yml` nuevo (TypeSpec + MCP), features `bom` y `statemachine` en `core-rs.yml`, Pest y PHPStan de
  `hefesto/php` en `ci.yml` (no corrían), filtros de paridad en `data-py.yml`, y arreglo de `check-toolchain-pins.test.sh`.

Fuera de alcance (decisión de diseño): CRUD FastAPI, Tauri, `demo-engine`, componentes Astro/Filament de acciones,
`schema:compile` y E2E generados.

## Verificación local

Pest raíz 1401 passed / 43 skipped (MariaDB aislado), paquete PHP 964 + PHPStan 8 + Pint, cargo 220 (fmt/clippy),
TypeSpec 41, MCP 51, data-py pytest/ruff/format, `red-team-fuzzer` y `universal-pattern-detector` sin hallazgos.
Cada carril fue revisado y aprobado; además hubo reviews de cierre (correctitud, seguridad, simplificación) cuyos
hallazgos se corrigieron en `fix/cierres-*`.

## Pendiente de decidir
- Si `tools/mcp-hefesto-context` viaja a los proyectos generados (`Exclusiones.php`).
- Coordinación con la rama del motor declarativo (`feature/motor-declarativo`), que también toca TypeSpec y `remate_cierre`.

## Agregado el 27-nov
- Integra develop (motor declarativo #142 y parches de seguridad); conflictos resueltos conservando ambos lados.
- `fake()->rut()` y el resto de `ChileProvider` se registran desde `NucleoServiceProvider` (fuera de producción).
- `Hefesto\\StateMachine\\Filament\\StateMachineActions`: acciones Filament por transición (motivo auditado en modal, step-up deshabilitado con explicación, confirmación a estados finales); Filament en `suggest`/`require-dev` del paquete.
- MCP: `hefesto_statemachine_check` (valida máquinas v1), `validateMachine` ya no lanza con formas rotas, `hefesto-context` en `.gemini/config.json`.
- CI: la suite y el PHPStan de `hefesto/php` corren con el vendor del paquete (sin testbench en el composer.json raíz, que viaja a los proyectos generados).

Verificación local: paquete 1056, cargo 232, data-py 463, MCP 66, TypeSpec 47, Generador 590, composer audit limpio.
