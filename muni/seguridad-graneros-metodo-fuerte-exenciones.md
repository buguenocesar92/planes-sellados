# seguridad-graneros: metodo-fuerte-exenciones (2026-11-24)

- PR #331 → develop (sin mergear). Rama bugfix/claude-metodo-fuerte-exenciones-20261124, commit 7c5863dd.
- Hallazgo: una cuenta CUMPLE con sesión débil gestionaba métodos (mfa.metodos/respaldo/registro passkey) y se elevaba.
- Causas: exención evaluada antes que CUMPLE+débil, y las rutas de gestión del paquete no llevaban mfa.fuerte (tampoco en Livewire).
- Arreglo: verificación vs gestión separadas; gestión con sesión débil solo en rescate de la misma cuenta; mfa.fuerte agregado a las 4 rutas.
- Tests: rojo 9 fallos esperados; verde 56; regresión MFA 185; PHPStan OK; escáneres sin altos/medios.
- Revisión: APROBADO definitivo por Claude (Gemini vetado en muni).
- Pendiente: suite completa (make test) vía CI.
