# xeon-rc-orchestrator · rc-cd-vigila-bot (29-nov)

- Causa: el CD solo miraba la salud tras desplegar; con el commit ya desplegado respondía «al día» con el bot caído.
  La unidad sin StartLimit acumuló 17.428 reinicios sin quedar failed. `xeon-rc-orchestrator-cuenta.service` figuraba
  failed por la misma causa (venv roto); hoy corre bien («Sin cambio de cuenta»).
- Arreglo: vigilancia en cada corrida (venv importa xeon_rc + unidad activa, dos fallos seguidos), aviso único,
  reset-failed, reinstala, aviso de recuperación; StartLimitIntervalSec=600 / StartLimitBurst=10.
- Constructor MiniMax; revisión Claude Opus 5.5 (Copilot sin cuota, Fable agotado en ese momento): APROBADO ronda 1.
  PR #4 a develop.
