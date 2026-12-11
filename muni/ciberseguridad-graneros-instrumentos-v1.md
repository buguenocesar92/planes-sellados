# ciberseguridad-graneros: instrumentos-v1 (6-dic-2026)

Estado: **APROBADO** (revisión Opus, salida 0) y fusionado a `develop` (PR #1, merge 77296cf). CI de GitHub verde.

- Seis instrumentos en borrador, ≤ 4.800 palabras y ≤ 16 páginas, con PDF institucional (informe-graneros, versión 0.1).
- PCO, DRP y Riesgos clasificados «Reservado / confidencial»; Política, Incidentes e Inventario «Uso interno». Repo PRIVATE.
- Incorpora: revisión Opus de dev-2a, segmentación de red por categoría, R-11 a R-15 (hallazgos reales), decisión de respaldos de César (copia en equipo municipal, sin nube, NAS 2027).
- Test de aceptación `scripts/verificar-instrumentos.sh` + workflow `instrumentos.yml`.
- Constructor: sonnet (MiniMax sin saldo). Crítica del plan: solo Opus (Copilot y DeepSeek vetados en muni), 4 rondas.

Pendiente (autoridad/Jurídica): «[verificar]» normativos y organigrama; decreto del Encargado/a de Ciberseguridad; ventana de corte de la segmentación; RPO por el Comité; no hay rama main ni release (no aplica despliegue).

## instrumentos-v2 (6-dic)
PR #2 fusionado: hallazgos H-1 a H-4 en Riesgos (R-16, R-17, 14.4) y lección en el DRP. Revisión Opus APROBADO, CI verde.
Ley 21.719: verificada en BCN, vigencia 15-oct-2027 (Ley 21.855). Pendiente: ficha de evaluación de H-1 para Jurídica (esperando hechos de dev-9e) y actualizar los seis instrumentos con la fecha verificada.

## instrumentos-v3 (6-dic)
PR #3 fusionado: vigencia de la Ley 21.719 (15-oct-2027, Ley 21.855) y art. 14 sexies en los seis instrumentos. Revisión Opus APROBADO, CI verde.
