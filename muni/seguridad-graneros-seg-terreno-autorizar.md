# seguridad-graneros — seg-terreno-autorizar (2026-11-27)

Rama `bugfix/claude-seg-terreno-autorizar-20261127` (worktree `~/ai-worktrees/seg-terreno-autorizar`), HEAD `103280f9`, sin push.

- B-2: `AudioDeTerrenoPolicy::alcanzaElExpediente()` consulta `AlcanceDeIncidentes` (incidente, con papelera, y procedimiento). Gestión de riesgo con el permiso ya no oye ni descarga el audio de un robo.
- B-3: `resolver` autoriza antes de validar; la subida de audio resuelve el id a mano (inexistente, mal escrito, en papelera y ajeno = mismo 403); `abrir` sin `exists:incidentes,id`.
- Commits: `1d51e568` (tests + plan), `5e1d45fd`, `25562bed`, `103280f9`.
- Verificación (exit 0): tests nuevos (32 casos; antes 20 en rojo), 26 archivos de regresión sin modificar, PHPStan, Pint, DocumentacionAlDiaTest, red-team-fuzzer, universal-pattern-detector.
- Revisión: Claude Opus, ronda 1, APROBADO (salida 0). Constructor: Fable 5.2. Crítica DeepSeek no disponible (sin saldo).
- Pendiente fuera de alcance: audio suelto sin expediente para gestión de riesgo; `TramosDeAudio`/cronologías calculan su propio alcance; resto de rutas de terreno con binding implícito (404 vs 403) y `dictado()` con `(int)` laxo.
