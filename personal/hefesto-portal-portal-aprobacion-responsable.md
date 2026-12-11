# hefesto-portal: portal-aprobacion-responsable (4-dic)

Decisión de César (vía Brain y dev-8e): los textos legales los aprueba el responsable, no siempre un abogado. Entra
antes del despliegue del portal, en el mismo release. Zona sensible (legal y auditoría).

- Plan sellado en 058e5d2 con la excepción de Brain: crítica de Codex (7 objeciones, todas incorporadas; veredicto
  literal anexado), `ARQ_CRITICA_PLAN=0`. Gemini fuera de la cadena por regla de Brain (agy rota el token de César).
- Constructor: Codex (`codex exec -s workspace-write`, paso A tests → rojo → paso B → verde; commits míos).
  - 0dded57: `approver_kind` (abogado|responsable), migración aditiva, triggers (inmutable, binario, nota
    obligatoria, BEFORE INSERT del tipo), SQL de producción `docs/migraciones/2026-12-04-legal-approver-kind.sql`.
  - 1dfe996: panel «Aprobación del responsable», modal «Quién aprobó», auditoría con `aprobador`.
- Local: 9 + 10 tests de aceptación en verde (71 y 81 aserciones), regresión de textos legales, R5 (×2) y API legal
  en verde; Pint limpio; escáneres sin hallazgos (un BAJO informativo).
- Revisión: **Opus, APROBADO** (revision-1, sin bloqueantes).
- PR #56 (borrador) a develop. «Pint + Pest» depende del 403 común de hefesto-registro (#53 paso f).
- Fuera de alcance: INSERT directo aprobado con tipo nulo (estado de filas previas a la migración).
- Producción: aplicar el SQL de `docs/migraciones` antes de desplegar la imagen.
