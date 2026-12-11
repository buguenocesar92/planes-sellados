# venta-puestos: puesto-extra-precio (aprobado 26-nov, ronda 3, Opus)

Rama local bugfix/claude-puestos-extra-precio-20261124 (worktree ~/ai-worktrees/vp-puestos-extra), HEAD b6ea2e2d. SIN push (orden de César: solo código).

Commits: b2136a3a merge develop · 6d48ede8 T3 callable admin (EXIGIR_MFA, editar_matriz, choque con grilla/bloqueado) · a8733867 T4 reglas (create false, creadoPor/motivo inmutables, avisos_admin) · 03cdcb90 T5 diálogo precio+motivo por la función · 11c4b68d T6 extras sin precio + avisos · b6ea2e2d T7 tests de #152 alineados. (T1-T2 del 24-nov: 030ee401, 25a6c578, 1751171a.)

Verificación final: unit web 6116 ok; functions 441; integración emulador 217; reglas 1240; build ok; red-team-fuzzer y universal-pattern-detector 0 altos/medios; 10 capturas (sin modo oscuro: el panel no lo tiene).
Plan v2 y bloqueos en ~/Dev/reports/muni/planes-respaldo-20261124/.
Pendiente al publicar: PR a develop, CI, release y deploy con DEPLOY_FUNCTIONS=true (callable cambia MFA y reglas cambian create).
Defecto previo fuera de alcance: «Precios sin configurar» no entiende matrices con hasta:"final".
