# hefesto-scaffold · f2-req-exportar (29-nov) — APROBADO ronda 2 (Claude sonnet; ronda 1 Fable pidió 3 cambios)
Rama feature/fabrica-f2-req-exportar (worktree ~/ai-worktrees/hefesto-f2-exportar, base feature/req-api): a6d6eb2..08d4521. Sin push.
- `requerimientos:exportar REQ-AAAA-NNNN --salida=<dir> [--tenant=]` escribe `requerimiento.json` y `requerimiento.comprobante.json`.
  - Solo exporta requerimientos aprobados o sellados.
  - Recalcula la huella SHA-256.
  - Firma con Ed25519 propio y verifica por kid contra config/requerimientos-claves.json (archivo que nace vacío).
- `VerificadorDeExportado` (ClavesPublicas): es el contrato que reutiliza F3.
- La salida es segura: rechaza traversal y symlinks, escribe de forma atómica, nunca sobrescribe y, si falla, borra lo que alcanzó a escribir.
- Verificación: el módulo pasa 349 tests y salta 4 (1773 aserciones). PHPStan OK, Pint passed, red-team-fuzzer 0, universal-pattern-detector 0 ALTO y 0 MEDIO.
Pendiente:
- César publica la primera clave (REQUERIMIENTOS_EXPORTACION_* en .env y la pública en config). Hasta entonces, toda exportación falla con kid_desconocido.
- Publicar las claves por endpoint (GET /claves) queda fuera de este alcance.
- La integración a develop espera que se libere el CI de Hefesto.
