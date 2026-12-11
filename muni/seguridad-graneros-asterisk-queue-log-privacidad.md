# seguridad-graneros · asterisk-queue-log-privacidad (10-dic)

- Estado: APROBADO (Opus, revisión 2). Plan sellado en ronda 2 (crítica Opus).
- Worktree ~/ai-worktrees/asterisk-queue-log-privacidad, rama ci/asterisk-queue-log-privacidad (desde ci/asterisk-endurecido-r2 aa4e1650).
- Commits: 69990675 (queue_log = no en logger.conf.tpl + privacidad.bats q1-q4 + criterio c3 en humo.sh),
  c0b56a73 (humo.sh n1-n4: las negadas 119/122/137/141 leen primero la salida de rx/docker y fallan si el productor cae; t10-t13).
- Diagnóstico: queue_log venía activo por defecto (Asterisk 20.22.0 main/logger.c:788) y la CI de r6 lo listaba (QUEUESTART);
  ENTERQUEUE guarda el número del llamante (app_queue.c:9119-9127). Hoy no había colas definidas.
- CI: c0b56a73 avanzado (sin force) a ci/asterisk-endurecido-r2; run 48648952637 success, HUMO OK, «sin queue_log»,
  listado sin queue_log; ci-github 23/23 verdes.
- PR #438 (borrador) a develop, sin merge: zona sensible y rama solo de CI (arrastra r2-r6).
- Compuerta de entrega apagada una vez: un comando de evidencia mío daba un falso rojo (grep "FALLA" coincidía con el texto del Dockerfile).
- Pendiente fuera de alcance: humo-transcripcion.sh:138 (otra negada, solo con TRANSCRIBIR_LAB=1).
