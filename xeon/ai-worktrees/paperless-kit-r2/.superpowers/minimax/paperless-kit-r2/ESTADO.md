# Estado paperless-kit-r2 (2026-12-10)

- Plan SELLADO hoy (v1, «Sellado forzado (César, 10-dic)» tras 5 rondas de crítica Opus). Se construye.
- Constructor: Sonnet headless; revisor Opus (`ARQUITECTO_CADENA=claude`). Zona sensible (respaldos): PR sin merge.
- 10-dic, arquitecto: bloqueo de la Tarea 6 paso 0 resuelto. Borrada por nombre exacto `hefesto-archivo-ensayo-a_default`
  (red del 8-dic, 0 contenedores, sin proceso `ensayo_restauracion` vivo, sin `~/.cache/hefesto-archivo-ensayos`).
  Se relanza el constructor para la Tarea 6 desde el paso 0 y la Tarea final.
- 10-dic, 2.ª vuelta: Tareas 1-5 en verde (aee2b4a..30cdf4f). Tarea 6 BLOQUEADA: el ensayo falla al crear datos
  sintéticos (`scripts/ensayo_restauracion.sh:227` usa `slug=` en Tag; paperless-ngx 3.3.1 no tiene ese campo).
  Requiere re-plan `paperless-kit-r3` (cambio de código fuera del plan sellado). Sin push ni PR.
- 10-dic 16:5x: el STATE del arnés de este slug también desapareció (borrado externo ~16:53).
- 10-dic ~18:00: re-plan `paperless-kit-r3` (quita `slug` de Tag en el ensayo + test bats sin Docker), sellado tras 5
  rondas Opus (ronda 5: SIN_OBJECIONES). base.txt de r3 = 0625372 (revisión del kit entero). Se construye r3.
- 10-dic ~18:30: r3 construido (c5d0fcd, ensayo real exit 0) y revisado: CAMBIOS (documentación de TLS que promete un
  control inexistente + erratas). Re-plan `paperless-kit-r4` (solo documentación + test), Sellado forzado tras 5 rondas.
- 10-dic ~18:45: r4 construido (9162353), revisión Opus APROBADO, PR #12 a develop, CI verde, sin merge (zona sensible).
