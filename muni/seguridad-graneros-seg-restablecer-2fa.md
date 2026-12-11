# seguridad-graneros — restablecer el segundo factor desde el panel (28-nov)

**Estado:** aprobado por dos casas (Antigravity ronda 2 + auditor de seguridad Opus independiente). Rama local `feature/claude-seg-restablecer-2fa-20261128` (worktree `~/ai-worktrees/seg-restablecer-2fa`), 11 commits sobre develop 960f1b52, sin push. Va en R9.

## Qué hace
- Acción «Restablecer segundo factor» en Usuarios (fila y ficha), solo administradores, nunca sobre la propia cuenta. Step-up: sesión verificada con TOTP o passkey **y** código TOTP vigente en el modal (sin reuso); motivo escrito (sin `@`, URLs ni `[]<>`). Tope atómico 3/hora por administrador.
- Efecto, en una transacción con las dos filas bloqueadas por id y revalidación de quien actúa: borra passkeys, TOTP, códigos de recuperación y dispositivos confiables; revoca llaves de huella y TODOS los tokens; rota `remember_token`; sella `sesiones_validas_desde` y borra sus sesiones; `mfa_respaldo_ofrecido_en = null`. Al volver entra con correo y `ExigirMetodoFuerte` lo obliga a registrar un método fuerte; tras registrar TOTP el mínimo vuelve a ser `totp`.
- Auditoría `mfa.restablecido` (quién, a quién, motivo, `ip_hash`, conteos) y correo a la persona y a los demás administradores, sin IP ni secretos.
- Aviso en el panel (solo administración, con nombres) y revisión en Salud del sistema (solo conteos) cuando menos de 2 administradores pueden rescatar (con TOTP) o alguno tiene un solo método.
- Runbook `docs/runbooks/rescate-de-segundo-factor.md`: panel vs `panel:codigo-de-rescate --force` por SSH; si el teléfono fue robado, revocar el teléfono de terreno y rotar la contraseña.

## Constructores y revisores
- Ronda 1 y 2: Claude Opus headless (MiniMax no respondió). Revisión: Antigravity (ronda 1 APROBADO; ronda 2 APROBADO). Confirmación: auditor de seguridad Opus — ronda 1 CAMBIOS (M-1 tokens de terreno vivos; B-1 tope no atómico; B-2 cruce de administradores; B-3 cobertura falsa; B-4 motivo con URLs), ronda 2 APROBADO con los cinco cerrados. Codex dio un CAMBIOS falso (bwrap anidado negado) y no se contó; Copilot sin cuota.

## Pendiente / límites
- Step-up con passkey dentro del modal (hoy exige TOTP: un administrador solo con passkey no ve la acción).
- Posible interbloqueo inocuo entre inscripción de huella y restablecimiento (MariaDB revierte una; no deja credenciales ni tokens vivos).
- Runbook: completar el directorio del despliegue en el bloque `ssh graneros`.
- No probado en vivo ni con concurrencia real en MariaDB.
