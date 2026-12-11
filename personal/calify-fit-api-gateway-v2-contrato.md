# calify-fit-api: gateway-v2-contrato (21-nov)

Rama `feature/claude-gateway-v2-20261121` (worktree `/tmp/ai-worktrees/calify-fit-api-gateway-v2`), PR borrador #28 a develop.

- El contrato v2 del gateway ya estaba en `develop` de hefesto-scaffold (#99–#103; navegador = #101), no en main. hefesto-scaffold no necesitó cambios.
- La imagen publicada `ghcr.io/buguenocesar92/hefesto-gw@sha256:cfd25a2bc8f8c826e4757ae0f7a796f8e6628800acd0b3dfb6c4c24b18d8f678` (commit 8bbed33) lleva v2 y CORS en los rechazos.
- Nuevo: `tools/dev/probar-contrato-gateway-v2.sh` + `tools/dev/contrato-gateway-v2/cliente.php` + `tests/Unit/ContratoGatewayV2RealTest.php`. La guía de despliegue quedó al día.
- Verificación: CONTRATO_GATEWAY_V2_OK con la imagen publicada y con la local de develop; suite 1824 passed / 28 skipped / 0 failed; PHPStan sin errores.
- Revisión: Gemini hydrogen APROBADO (revision-1.md); segunda opinión Claude (auditor-seguridad) APROBADO, con hallazgos bajos (el caso 4 reutiliza el nonce del caso 1).
