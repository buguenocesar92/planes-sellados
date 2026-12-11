cuenta=cbuguenom3lla (Copilot cuenta 2, gh-student2) modelo=auto casa=GPT/Copilot
fecha: 2026-12-09T19:01:55-03:00 contexto: git archive HEAD 6ea5f7e + .superpowers/minimax/foto-ia-api/plan.md
---
1. **[FONDO]** `.superpowers/minimax/foto-ia-api/plan.md:269-270,319-330`: los fixtures usan versiones como `v-ia`, `v-sin` y `v-pendiente`, pero `LegalDocument` solo admite `v` seguido de dígitos (`app/Models/LegalDocument.php:61-62`; el helper los crea en `tests/Pest.php:414-430`). El `beforeEach` de activación falla al crear `v-ia`, antes de ejecutar las aserciones; además, las pruebas que crean políticas fallan por el mismo motivo. Usar versiones válidas y únicas (`v1`, `v2`, etc.).

2. **[FONDO]** `.superpowers/minimax/foto-ia-api/plan.md:45-50,241,246,488,1185`: se exige registrar rojos y verificaciones mediante `bash $S/verificar.sh`, pero los bloques de tareas invocan directamente `~/bin/carga-segura`. Así no se cumple el registro de evidencia que el propio plan exige. Envolver cada comando de esos bloques con `verificar.sh`, asignando el `<N>` correspondiente y conservando `carga-segura` dentro del comando.

3. **[FONDO]** `.superpowers/minimax/foto-ia-api/plan.md:225`: se valida `adult`, pero el consentimiento hereda el registro de evidencia existente, que guarda finalidad, texto, versión, hash y mecanismo, no la declaración de mayoría de edad (`app/Support/Calify/HealthConsent.php:110-115`). La prueba comprueba el rechazo si falta el campo, pero no que la afirmación aceptada quede acreditada. Registrar esa declaración junto con la evidencia del consentimiento y probarlo, sin recopilar fecha de nacimiento.

4. **[FONDO]** `.superpowers/minimax/foto-ia-api/plan.md:3,727-740`: la prueba titulada como defensa frente a «texto de la imagen tomado como orden» solo inyecta respuestas del falso proveedor para validar esquema, HTML y límites; no prueba cómo se trata una instrucción dentro de la imagen. Renombrarla para describir lo que realmente verifica y dejar la prueba de inyección para el plan del adaptador real.

CRITICA: OBJECIONES
--- rc=0
stderr: Warning: Skipped workspace MCP servers (.mcp.json) because the folder "/tmp/cp2.EY4JcN" is not trusted. To load them without approving all tools, add the folder to "trustedFolders" in /home/cesar/.copilot/config.json. COPILOT_ALLOW_ALL=true also trusts it, but approves all tools.
