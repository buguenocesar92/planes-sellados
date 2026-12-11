# hefesto-scaffold: rescate-red-segura-b (30-nov)
- Motor de rescate enlazado a hefesto-red-segura: ClienteDeOrigen (única salida, hosts del rescate, lista cerrada de Odoo, credencial solo al dominio verificado), presupuesto de URLs/medios con reserva atómica en Redis, PuertaDeRedSegura, reverificación, PSL real, ArchivoDeLlave (sin symlinks, 0600) y candado de salida única en CI.
- Plan adaptado a firmas nuevas (postJsonRpc con hostDeLaApi, crear() con redes propias, porArchivo sin hosts); sellado sin crítica (Copilot rc=1, Gemini auth caducada, Codex sin cuota).
- Constructor: Claude sonnet (MiniMax sin cuota). Revisión Opus: CAMBIOS (PHPStan sin re-correr) → APROBADO ronda 2.
- Verificación final: pest motor 527 ok, PHPStan [OK], pest red-segura 337 ok, pint, fuzzer 0 alto, upd 0.
- Publicado en feature/rescate-red-segura (PR #166, ab65835c), apilado sobre #154.
- Requisito de despliegue: RESCATE_RED_REDES_PROPIAS (VPS + WireGuard); sin ella el motor falla cerrado.
- Aviso al carril 1: helper rescate() de tests pasó a firstOrCreate.
