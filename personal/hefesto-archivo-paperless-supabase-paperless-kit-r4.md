# hefesto-archivo-paperless-supabase — paperless-kit-r2 → r3 → r4 (10-dic)

- r2: Tareas 1-5 (aee2b4a..30cdf4f). Ensayo bloqueado por `slug` en Tag (no existe en paperless-ngx 3.3.1, verificado
  en src/documents/models.py de v3.3.1).
- r3 (c5d0fcd): quita `slug` + test bats sin Docker contra un doble del modelo. Ensayo real exit 0. Revisión Opus del
  kit entero: CAMBIOS (docs prometían TLS que falla cerrado vía pg_seguro.py, que la receta no usa; erratas).
- r4 (9162353): documentación fiel al código + tests/documentacion.bats; Sellado forzado tras 5 rondas. Revisión Opus
  APROBADO (tras registrar el universal-pattern-detector que el plan omitió).
- PR #12 a develop, CI 2/2 verde, MERGEABLE. Sin merge (zona sensible).
- Decisiones de César: preflight fail-closed para sslmode sin verificación; público en la descripción del catálogo.
