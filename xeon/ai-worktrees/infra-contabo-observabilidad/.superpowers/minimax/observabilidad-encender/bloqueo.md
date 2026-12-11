# Bloqueo (tarea 1 cerrada; me detengo tras ella)

Regla del coordinador (2-dic): `verificacion.txt` tiene un bloque `VERIFICAR inicio` sin su `fin`, y no debo tocarlo.

- Línea 72: `### VERIFICAR inicio tarea=1 rojo=0 cmd=~/bin/carga-segura observabilidad-encender-t1 -- env PATH=/usr/bin:$PATH bats tests/chequeo-externo.bats tests/documentacion-desfasada.bats`
- Causa: mi primer intento del verde se colgó. En `scripts/chequeo-externo-instalar.sh` puse unas comillas invertidas
  (`instalar`) dentro del heredoc `comandos` sin comillas; bash las ejecutó como sustitución de comando y el script se
  llamó a sí mismo sin fin (bomba de procesos, carga ~53). Maté los procesos con `pkill` y corregí el texto
  (ya no hay comillas invertidas en el heredoc). El verde posterior (líneas 96–128, exit=0, 30 pruebas) es válido.
- La tarea 1 quedó implementada y commiteada. Tareas 2–7 sin empezar. Para seguir hace falta que el coordinador
  cierre o descarte el bloque de la línea 72 (yo no edito `verificacion.txt`).
