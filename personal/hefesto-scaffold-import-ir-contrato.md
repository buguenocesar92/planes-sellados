# hefesto-scaffold · import-ir-contrato (carril 1 de `scaffold import`) — APROBADO

- Fecha: 2026-11-26 · Rama `feature/scaffold-import` · commits fce315e..59f657f (base 8574073)
- Arquitecto y revisor: Claude Opus 5.5 · Constructor: Claude Sonnet (headless) · 4 rondas (2 por evidencia, 1 con dos defectos reales)
- Entregado: `schemas/ir/` (IR v1, resumen estructural v1, manifiesto de módulo v1), espejo TypeSpec con candado de deriva,
  `ValidadorIr`/`ModuloIr` en PHP sin dependencias nuevas, corpus de paridad (3 válidos, 32 inválidos), comando
  `module list|verify --json` con verificación de integridad por sha256 y rechazo de symlinks.
- Defectos que encontró Opus y se corrigieron: expresión de regla terminada en NUL aceptada; regex de slug/rutas sin `/D`
  (aceptaban `\n` final).
- Pendiente (asignado): carril 6 hace que PHP distinga `{}` de `[]` al leer el IR.
- Sin push ni PR (orden de César, 26-nov 17:30).
