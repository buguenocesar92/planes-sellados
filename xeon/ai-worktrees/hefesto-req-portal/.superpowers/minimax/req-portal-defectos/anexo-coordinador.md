# Regla de las rondas de corrección (coordinador)

- Después de corregir y commitear, vuelve a correr la batería COMPLETA de la «Verificación final» del plan sobre el árbol final. Cada comando va con su texto exacto y `tarea=final`, también los escáneres sobre `.`, y al final `test -z "$(git status --short)"`. La evidencia de antes del último commit no cuenta.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Sin docker. No subas CARGA_MAX_*. verificacion.txt es solo de anexar.
