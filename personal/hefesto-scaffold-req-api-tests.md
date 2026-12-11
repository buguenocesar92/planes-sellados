# hefesto-scaffold: req-api-tests (#197), 4-dic

- **Hallazgos de la revisión cruzada de #197 que corrige, solo en tests:**
  - la deriva del contrato OpenAPI ahora se compara de forma recursiva: VistaPrevia, Comprobante y ComprobanteFirmado, con `required`;
  - el Gatekeeper usa la URL exacta y `preventStrayRequests`;
  - el PDF prueba el cableado del controlador (View::composer + freezeTime) y la firma y el kid reales;
  - BloqueoAprobarTest prueba que el lock de fila es lo primero que hace la transición (rojo real al quitar el lock) y ya no deja roles en la base.
- **Plan:** Codex lo criticó en 2 rondas, todas incorporadas salvo lo declarado: no se comparan type, format ni enum.
- **Construcción:** Codex construyó 7d6603da y 51fd38a0. El bloqueo por un rol que dejaron corridas anteriores lo diagnosticó el arquitecto, que limpió la base de test efímera.
- **Revisión:** Opus pidió CAMBIOS en las revisiones 1 (compuerta) y 2 (la aserción de firma). En la revisión 3 dio APROBADO.
- **Confirmación:** aplica la excepción de César hasta el 8-dic (si construyó Codex, basta Opus).
- Fusionado a feature/req-portal.
