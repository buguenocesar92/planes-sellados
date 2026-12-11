Carril cobros-conciliacion (cabeza 2fdfa3c, base a3cb897). Cierra los 3 hallazgos no bloqueantes de la confirmación de #45.

- **Plan:** sellado tras 17 críticas de Opus; la última, sin objeciones.
- **Construcción:** Codex.
- **Revisión:** Opus (ronda 1, pidió cambios en dos comentarios) y Claude (ronda 2, aprobado).

**Tareas**
1. **Una orden sin dueño se consulta una sola vez.**
   - Un rechazo la cierra como `account_deleted_checked`.
   - Un pendiente o un rechazo dudoso (`unexpected_status`, `reference_mismatch`, `amount_mismatch`) la dejan en la cola.
   - La conciliación atiende primero las órdenes con dueño y, dentro de cada grupo, la consultada hace más tiempo.
2. **Todo borrado de cuenta cierra sus órdenes abiertas.**
   - `User::deleting` llama a `Billing::closeOpenOrdersOfDeletedAccount`, y `User::delete()` corre dentro de una transacción. Cubre la API, la acción de fila, la acción masiva y la edición del panel.
   - Los veredictos tardíos sobre órdenes cerradas por el borrado se liquidan para devolución.
   - Un `commit` que se cae sobre una orden ya consultada la devuelve a la cola.
3. **El panel distingue y filtra** «Devolución pendiente» y «Devolución pendiente (monto distinto)».

**Verificación local**
- Suite completa: 2045 passed, 0 fallos. La línea base en a3cb897 daba 2025.
- PHPStan nivel 8 sin errores.
- Pint aprobado.
- `red-team-fuzzer` y `universal-pattern-detector` sin hallazgos altos ni medios.

**Riesgos residuales (fuera de alcance, van a César)**
- Una huérfana con rechazo dudoso se consulta hasta salir de la ventana de 7 días, sin dejar traza de devolución.
- Las órdenes con dueño de una pasarela deshabilitada ocupan el lote y pueden dejar sin turno a las huérfanas. Lo mismo pasa con una caída larga de Transbank cuando hay 50 o más órdenes con dueño en la cola.
- Una orden con dueño en `failed/reference_mismatch` no se etiqueta en el panel.
- Falta la acción «marcar la devolución como hecha»: el filtro también muestra las ya devueltas.
- Antes de activar Webpay hay que confirmar que no quedan órdenes `pending` sin dueño de borrados anteriores.
- Los borrados por query builder y `deleteQuietly()` no disparan el evento.

## CI remoto

- PR Hefesto-spa/calify-fit-api#62, headRefOid 2fdfa3c.
- `gh pr checks` sale con 0. En pass: Pint + Pest, Playwright E2E, Política de workflows, Trivy, gitleaks, SBOM y Construir y revisar la imagen. Cosign y Provenance aparecen como skipping (solo corren en main).
- La revisión de la ronda 2 la hizo Claude **sonnet**: la cadena cayó de Opus a Sonnet.
