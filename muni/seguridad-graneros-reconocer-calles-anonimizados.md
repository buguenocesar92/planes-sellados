# seguridad-graneros: reconocer-calles excluye anonimizados a pedido (2026-11-27)

- Rama `bugfix/claude-reconocer-calles-anonimizados-20261127` (worktree `~/ai-worktrees/seg-reconocer-calles`), base `bec55033`, HEAD `2eb1599f`. Sin push.
- `incidentes:reconocer-calles` excluye siempre (también `--dry-run`) todo incidente cerrado sin ningún dato de contacto (persona_id, reportado_por, teléfono, correo, RUT, ip_hash), de cualquier origen: ahí caen los anonimizados a pedido por `Persona::anonimizar()`.
- DESPLIEGUE.md levanta la prohibición; CHANGELOG en Seguridad. Test nuevo en `tests/Feature/Calles/IncidenteConCalleTest.php`.
- Verificación: rojo previo, 53 tests del área en verde, PHPStan OK, Pint OK, escáneres en 0. Revisión Opus ronda 1: APROBADO.
- Pendiente aparte: `Persona::anonimizar()` no alcanza incidentes ya en la papelera (conservan su contacto).
