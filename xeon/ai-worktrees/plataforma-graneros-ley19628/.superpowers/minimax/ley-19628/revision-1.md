# Revisión 1 — compuertas mecánicas
1. Verificación interrumpida (tarea 1): ! git grep -nE 'cumple (con )?la Ley 21[.]719' -- docs/manuales/operacion.md
2. Verificación interrumpida (tarea 1): ! git grep -nE 'cumple (con )?la Ley 21[.]719|cumplimos|ya rige' -- docs/manuales/operacion.md && git grep -n 'Hoy rige' -- docs/manuales/operacion.md && git grep -n 'la Ley 19.628; con esto estamos preparados para la Ley 21.719, que entra en vigencia el' -- docs/manuales/operacion.md && git grep -n '^> 15 de octubre de 2027.$' -- docs/manuales/operacion.md
3. Verificación interrumpida (tarea final): git diff --name-only 33eb9f8..HEAD | grep -vxF docs/manuales/operacion.md | wc -l | grep -qx 0 && ! git grep -nE 'cumple (con )?la Ley 21[.]719' -- docs/manuales/operacion.md
VEREDICTO: CAMBIOS
