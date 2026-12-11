# scripts: strix-hook-reloj-coste (APROBADO, Claude opus, salida 0) — 2026-11-03
PR buguenocesar92/scripts#12 (rama feature/cierre-seguridad-maestro-20261031, avance rapido a b34566d).
- El hook post-commit vuelve a 25 turnos / 40m por defecto (coste); la rotacion nocturna sigue en 60/60m en el unit.
- Reloj externo = interno + 300 s: el escaner alcanza a escribir "incompleto".
- Un informe anterior al inicio del escaneo ya no se atribuye al commit.
- Sin cambios en strix-guard/strix-guard (pin da34f9b8 intacto) ni en la flota.
- Fallo preexistente fuera de alcance: secreto-gate.bats "MISMO alcance que el oraculo" (gitleaks 8.30.1 vs patron AKIA propio).
- Rama de respaldo del primer intento: respaldo/... no creada; commits del intento v1 siguen sin push en el worktree cierre-maestro.
