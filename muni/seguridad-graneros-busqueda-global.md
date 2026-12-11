# seguridad-graneros — busqueda-global (F6)

- PR #327 → develop (sin mergear). Rama `feature/claude-busqueda-global-20261124`, último commit `1a1ef5d0`.
- Tarea 3 construida por `claude -p --model opus`; revisión Gemini (provisional, zona sensible) + confirmación Claude Opus: APROBADO.
- Despliegue: `INDICE_RUT_CLAVE` (dev-b4, sops, no APP_KEY) → migrar → `php artisan incidentes:indexar-ruts`.
- Pendiente: navegador (claro/oscuro, 390 px, teclado); botón visible para abrir la búsqueda en consola; proxy delante de Caddy sin verificar.
- Incidente: el constructor usó `/tmp/v.sh`, que chocó con el carril `odometro`: 11 bloques ajenos con exit 2 en `/tmp/ai-worktrees/seguridad-odometro/.superpowers/minimax/odometro/verificacion.txt` (l. 771-825). Avisar a esa sesión.
- Contenedores `seg-bg-db` y `seg-bg-redis` siguen vivos (borrar tras el merge).
