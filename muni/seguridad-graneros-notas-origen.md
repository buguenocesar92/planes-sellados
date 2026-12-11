# seguridad-graneros — notas-origen (hallazgo asignado por dev-8b)

Fusionado a develop el 2026-12-01 (PR #408, head `0db2cb0e`). CI verde estricto: 11 pass + 1 skipping, leído dos veces. La primera corrida cayó en dos pruebas Vitest ajenas al cambio (margen de tiempo con la máquina cargada); se relanzó solo ese job.

## Qué cambia
- `Incidente::redondearPosicionDelAfectado()` exige `incidente_notas.origen = central` para reconocer la nota
  automática del enlace de ubicación. Antes bastaba el texto y que no tuviera autor, y el vecino escribe notas sin
  autor con texto libre desde `/consultar/dato`.
- Prueba nueva `tests/Feature/NotaAutomaticaSoloDeLaCentralTest.php` (4 casos) y entrada en el CHANGELOG.

## Riesgo real
Bajo, no medio: el filtro no decide quién ve un incidente. El daño posible era redondear a ~100 m, al anonimizar, un
punto fijado por el operador, y solo si un tercero reclasificaba el aviso. dev-8b aceptó la reclasificación.

## Quién construyó y quién revisó
- Plan: Opus 5.5 (subagente planificador). Crítica del plan: Opus 5.5, porque Antigravity no está autenticado
  (sin bloqueantes; tres menores aplicadas antes de sellar).
- Constructor: MiniMax, sin bloqueos.
- Revisión formal: Codex, APROBADO en la primera ronda.

## Verificación local (códigos reales de `verificar.sh`)
- Pest (prueba nueva, `AnonimizarDenunciantesTest`, `PersonaTitularDeDatosTest`, `DatoDelVecinoEnConsultaTest`): 0.
  PHPStan: 0. Pint: 0. `red-team-fuzzer`: 0. `universal-pattern-detector`: 0. Rojo registrado antes del código.

## Al desplegar
Nada: sin migraciones ni variables.

Logs: `~/Dev/reports/muni/logs/seg-notas-origen-*.log`.
