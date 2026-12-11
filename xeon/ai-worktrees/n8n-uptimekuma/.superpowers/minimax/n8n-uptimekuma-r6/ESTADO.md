# ESTADO — n8n-uptimekuma-r6 (10-dic, carril c05)

- Plan r6 escrito (reemplaza a r5, nunca sellado). Webhook de Uptime Kuma 2.5.6 verificado en la fuente de la etiqueta
  (cabeceras propias sí: headerAuth) y versiones de nodos verificadas en n8n-nodes-base@1.64.0.
- Crítica Opus: 3 rondas, las tres con OBJECIONES (9, 6 y 6 ítems). Todas las de las rondas 1-3 están corregidas en el
  plan («Respuesta a la crítica»). **SIN SELLAR**: el brief del carril limita a 3 rondas y prohíbe ARQ_CRITICA_PLAN=0.
- Siguiente paso: `ARQ_CRITICOS=opus bash $S/claude-arquitecto.sh sellar n8n-uptimekuma-r6` (ronda 4) y, si sella,
  construir tareas 1-3 con implementador-tdd y revisar con ARQUITECTO_CADENA=claude.
- `comprobar-caida.py` es del arquitecto; su sha256 va fijado en la verificación de la Tarea 2.
- Publicación: el repo no tiene `develop` (solo main); la PR iría a main. El aviso usa una credencial de webhook
  (headerAuth): tratar como sensible, sin merge.
