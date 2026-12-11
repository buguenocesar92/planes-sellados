# Compuerta de entrega apagada (10-dic-2026, arquitecto Opus)

`revisar` salió 2 solo por la compuerta mecánica: «Tarea 4 sin verificación en verde».
Causa: error de forma del plan sellado. Su `## Tarea 4 — Cierre local` ordena registrar sus 5 comandos con
`verificar.sh n8n-chatwoot-r6 final '…'` (plan.md:719-725), no con `4`. El constructor los registró tal cual y los 5
salieron 0 (`verificacion.txt:774-961`: test 26/26, autoría, árbol limpio, red-team-fuzzer, universal-pattern-detector).
No hay rojo ni comando faltante: se repite `revisar` con `ARQ_COMPUERTA_ENTREGA=0` para que la revisión de fondo la haga Opus.
