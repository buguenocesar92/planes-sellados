# xeon-monitor · monitor-cd-candado (29-nov)

- Causa: el candado del CD (`scripts/cd-desplegar.sh`) era un `mkdir` que solo se quitaba con `trap EXIT`. El reinicio
  del 28-nov 08:16 lo dejó tomado y el CD respondió «ocupado» ~30 h sin aviso. Quitado a mano el 29-nov 14:23.
- Arreglo: `flock -n` sobre `candado.lock` (fd 9); el kernel lo suelta al morir el proceso. Resto del directorio viejo se
  borra con `rmdir` si aparece.
- Tests (rojo primero, 4 fallos con el script viejo): candado vivo, huérfano de un corte, proceso matado con SIGKILL,
  candado que no se abre, salud sin dormir al primer éxito. Suite 104 passed, shellcheck 0, escáneres 0.
- Plan `monitor-cicd-pruebas` (sin sellar): sus objeciones quedaron resueltas; lo que pedía ya estaba en `test_cicd.py`
  desde ce2000c, salvo el caso de salud que se agregó acá.
- Constructor: MiniMax. Revisor: Claude Opus 5.5 (Copilot no respondió), APROBADO ronda 1.
- PR #1 healthchecks fusionado (d583c65): main describe ahora lo que corre en producción.
- PR #2 de este carril: ver avance; merge y despliegue cuando el CI del Xeon le dé slot (cola personal detrás de muni).
