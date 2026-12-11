# hefesto-scaffold: req-github-carreras (#197), 4-dic

- **Hallazgos de la revisión cruzada de #197 que corrige:**
  - el job SincronizarTraza ahora tolera la carrera con el comando: la TransicionRechazada se acepta solo si otro proceso ya desplegó el requerimiento;
  - la reserva de rama en GitHubBridgeService::abrir va bajo Cache::lock por repo+rama, con espera de 10 s; si se agota, GitHubNoDisponible 423;
  - aplicarLote decide con lockForUpdate dentro de la transacción y deja el modelo con el lote real.
- **Plan:** Codex lo criticó en 2 rondas, todas incorporadas.
- **Construcción y revisión:** Codex construyó 7542f95e.
  - La revisión 1 de Opus fue CAMBIOS por una compuerta mecánica: un comando filtrado quedó rojo de antes del arreglo. El arquitecto lo volvió a correr y pasó.
  - La revisión 2 de Opus fue APROBADO.
- **Confirmación:** aplica la excepción de César hasta el 8-dic (si construyó Codex, basta Opus). Constructor GPT; Copilot sin cuota (402).
- **Riesgos residuales declarados:**
  - los tests usan CACHE_STORE=array, así que la atomicidad entre workers depende de redis en producción;
  - `espera_candado` no es configurable por entorno (Opus, observación 2).
- Fusionado a feature/req-portal: 8bd7a905.
