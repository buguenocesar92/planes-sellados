# seguridad-graneros — seg-reintentos-cola (2026-11-27)

- Rama `feature/claude-seg-reintentos-cola-20261127` (worktree `~/ai-worktrees/seg-reintentos-cola`), HEAD `8666e964`, sin push.
- Commits: `58382ea4` tests de aceptación (rojo), `3bcda9c7` plan, `ed47119e` reintentos, `7008b379` reporte diario, `8666e964` CHANGELOG.
- Qué cambia: las 11 clases en cola de Listeners/Notifications/Mail declaran tries, backoff y timeout; el listener de avisos
  registra el fallo final con el id del incidente y sin datos personales; el correo del reporte diario libera el candado del
  día al fallar en el worker y guarda los números del día 10 minutos.
- Verificación (verificar.sh, todo exit 0): Pest del área + DocumentacionAlDiaTest, PHPStan, Pint, red-team-fuzzer,
  universal-pattern-detector. Revisión: Claude Opus, ronda 1, APROBADO (salida 0).
- Pendiente de decisión: nada relanza solo el reporte tras un fallo, y el reenvío manual repite el correo a quienes sí lo recibieron.
- No probado con un worker de Horizon real ni con un corte real de SMTP/Reverb.
