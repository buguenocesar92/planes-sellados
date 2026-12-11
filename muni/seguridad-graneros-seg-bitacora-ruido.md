# seguridad-graneros — seg-bitacora-ruido (hallazgo B-4)

- Rama `bugfix/claude-seg-bitacora-ruido-20261127`, worktree `~/ai-worktrees/seg-bitacora-ruido`, HEAD `95f1cc9f` (base `b5fd833b`). Sin push.
- Commits: `cf1c27bb` plan · `abfd2160` candado en rojo · `ec81aff9` tope de audio/descartado · `e05b8881` agregación por ventana · `95f1cc9f` CHANGELOG y docs.
- Qué cambia: cámaras e ingresos dejan la fila del primer rechazo y una fila «(agregado por ventana)» con `conteo` por minuto (por IP y, en ingresos, por cuenta), con contador en caché y cierre por un trabajo de la cola `default`; `audio/descartado` tiene tope propio de 20/min y 200/h por patrullero.
- Verificación (verificar.sh, exit 0): aceptación 11 pruebas (rojo previo exit 2), regresión del área, DocumentacionAlDiaTest, PHPStan, Pint, red-team-fuzzer, universal-pattern-detector.
- Revisión: Opus, ronda 1, VEREDICTO: APROBADO (salida 0). Crítica de DeepSeek no disponible (HTTP 402).
- Pendiente de decisión: la fila por cuenta no dice desde cuántas IP vino (opción `ips_distintas`); `/api/terreno/token` sigue con una fila por fallo; la app de terreno pierde el registro de un descarte que recibe 429; nada probado contra Redis/Horizon reales.
