# hefesto-scaffold bom-datos

Rama `feature/claude-bom-datos`, 9 commits. PR #106 fusionado a `develop` el 2026-11-15
(merge `ac6049a`), con los checks del CI en verde. Worktree eliminado; la rama remota se conserva.
Fusionar a `develop` no despliega nada: el cotizador aún no tiene vista ni destino de producción.

Plan sellado: `.superpowers/minimax/bom-datos/plan.md` (4 tareas). Veredicto del
arquitecto (Codex): APROBADO en la ronda 3, zona no sensible, sin pendientes.

## Qué entró

- `data-py`: conectores puros de AliExpress y MercadoLibre (leen payloads ya capturados,
  sin red), registro común `OfferRecord` con procedencia por campo, y pipeline Polars
  `bom_normalizer` que une, deduplica, filtra y emite candidatos con la forma exacta de
  `Candidate` del crate.
- `schemas/typespec/hefesto-bom.tsp`: contrato TypeSpec del cotizador, con candado de
  deriva (`tests/contrato_tsp.rs`) que compara nombres de campos y valores de enum.
- README de `data-py` y del crate: el flujo de payload capturado a candidatos, lo
  verificado y lo que no, y el riesgo de términos de uso.

## Verificación

- Tarea 1: 16 tests (los 16 del plan). Tarea 2: 17 tests (el del binario `hefesto-bom`
  corre, no se salta). Tarea 3: `tsp compile` + 2 tests del crate. Tarea 4: README.
- Final: 112 tests de `data-py`, `cargo test -p hefesto-bom`, clippy y `tsp compile` en
  verde. `red-team-fuzzer` y `universal-pattern-detector` sin hallazgos.
- Evidencia: `.superpowers/minimax/bom-datos/verificacion.txt`; rulings en `reporte.md`.

## Hallazgos y decisiones

- Un payload con exponente imposible (`1e999999`) reventaba el motor con una excepción de
  `Decimal` en vez de un `PipelineError`: se atrapa `ArithmeticError` en `to_clp` y en
  `load_payload`. Queda **sin caso propio**: el arquitecto circunscribió la superficie de
  pruebas de la Tarea 1 a los 16 casos del plan (lo pidió en dos rondas).
- Los alias de AliExpress (`UNVERIFIED_ALIASES`) y el formato del detalle de SKU siguen
  **sin verificar** contra tráfico real: son la tabla que hay que corregir.
- El candado TypeSpec compara nombres, no tipos ni opcionalidad.

## Límites que quedan escritos

- `schemas/` no está en `generador/Operaciones/Exclusiones.php`: `schemas/typespec/`
  viaja a los proyectos generados (decisión de César, en otro plan).
- `core-rs.yml` no se dispara con cambios solo en `schemas/**`; dependabot no cubre
  `schemas/typespec` (son de `.github/`, fuera de este plan).
- No hay subcomando del CLI `hefesto-data` para esto: se usa la API de Python.
