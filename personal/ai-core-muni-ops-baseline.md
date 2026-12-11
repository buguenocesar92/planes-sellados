# ai-core: muni-ops-baseline
Rama bugfix/minimax-muni-ops-baseline, base feature/delta-cve-y-hunter-seguridad. Sin push ni merge (el plan pide commit local).
Revisión del arquitecto: APROBADO (salida 0). Ronda 2 Claude opus, ronda 3 Codex, ronda 4 Codex sobre el diff final.
Pytest 437 passed (428 previos + 9 criterios de aceptación), ruff check verde, red-team-fuzzer 0 alto/medio, universal-pattern-detector 0 alto/medio (78 bajos preexistentes).
Commits: 7868a18 implementación, defee4b prefijo del ID en alivio (sentido único, el que pide el plan), más los artefactos de .superpowers.
Nota: la compuerta mecánica rechazó por un `ruff format --check` rojo registrado antes de corregir el plan (deuda del repo: 67 archivos ya incumplen en HEAD); las revisiones corrieron con ARQ_COMPUERTA_ENTREGA=0 y la entrada se conserva en verificacion.txt con una nota que explica la supersesión.
Observación no bloqueante del arquitecto: si municipal_root no se puede listar, proyecto_existe devuelve False y los ausentes sin directorio se clasifican como retirados (el plan no define ese caso de error).

## 2026-11-03: slug muni-ops-anidado (APROBADO, Claude opus, salida 0)
- Un subproyecto anidado con fichero compose (p. ej. plataforma-graneros/escaneo-archivos-graneros) ya no se da por retirado.
- Si municipal_root no se puede listar, ningún contenedor se retira ni sale de la baseline.
- Se ignoran symlinks. Commit d4618cf; 4 tests nuevos; suite y ruff en verde.
- Pendiente: merge del PR #1 (decisión de César). Sin test: OSError al listar un hijo y symlink de primer nivel.
