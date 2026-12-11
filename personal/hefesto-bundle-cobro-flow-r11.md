# hefesto-bundle: cobro-flow-r11 (PR #16)

- Aserción corregida: el test exigía `external_event_id IS NULL` sobre una columna NOT NULL. Ahora verifica la clave `'token:' || token_hash`. Se suma el test estático `tests/estaticos/contrato-flow-clave-token.bats`.
- Commit b1c00c3 (lo construyó sonnet headless, como relevo). Crítica de Opus con 3 objeciones, incorporadas. Revisión de Codex: APROBADO, final por la excepción de César (dos casas).
- CI 47327272936: los dos jobs pass. La cabeza del PR es igual al SHA aprobado. La fusión queda a cargo de dev-8e.
- Pendiente para r12: la misma clase de `! grep` sin efecto bajo `set -e` en `n8n.bats:28,34,54,514` y `n8n-nodos.bats:78`.

## Actualización 4-dic tarde: r12 y revisión completa (cobro-flow-final)

- r12 (0572aba, construido por Codex): 18 negaciones `! grep` nuevas del PR, 16 de ellas mudas bajo el set -e de bats, ahora fallan de verdad. Se agrega el test `sin-negacion-muda.bats`.
- cobro-flow-final (060a4dd..0572aba, 20 commits, 47 archivos): Opus APROBADO, definitivo. b1c00c3 (sonnet) lo aprobó Codex en r11. Las 8 finales y el CI remoto están en verde. La fusión queda a cargo de dev-8e.
