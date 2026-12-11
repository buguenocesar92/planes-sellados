# seguridad-graneros — triangulación de avisos (fase 1)

- Fecha: 2026-11-22
- Rama: feature/claude-triangulacion-incidentes-20261121 → PR #292 a develop
- Último commit: 17f7b612 (merge con develop 6e4aee4f, sin conflictos pendientes)
- Veredicto: APROBADO (revisión 6, confirmada por Claude)
- CI Xeon: run 45079412055 en verde (todos los jobs)

## Entregado
Agrupación persistente (agrupado_en_id), confianza por número de fuentes, tipos de emergencia
(seeder no pisa visible_ciudadano), rol gestion_riesgo (solo emergencias, sin asignar).

## Despliegue
Migración 2026_11_21_100000_agregar_agrupado_en_a_incidentes: APLICAR_MIGRACIONES=true solo en el deploy del release.

## Deuda anotada
- Pánico abierto puede ser principal de agrupación masiva.
- Captura sin incidente servida a quien pase el chequeo general.
- Enlace «llama al 132» sin nombrar el tipo.
- Sin test de «El incidente principal ya está cerrado.» en agrupación masiva.

## Notas de proceso
MiniMax sin saldo en el merge (Claude Sonnet de respaldo); Codex sin cuota hasta 27-nov; revisión
Antigravity con Flash (débil), confirmada con Claude. Fase 2 WhatsApp en pausa.
