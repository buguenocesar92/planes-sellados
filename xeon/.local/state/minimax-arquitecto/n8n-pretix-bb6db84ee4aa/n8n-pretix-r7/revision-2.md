No encontré nada que corregir. Implementé contra el plan sellado y la construcción lo cumple.

**Revisión anterior.** El único ítem de la ronda 1 era «Tarea 4 sin verificación en verde». Ya está corregido: los cinco comandos `final` de `verificacion.txt` salen con código 0. Son el test, el chequeo de atribución a IA, el working tree limpio, `red-team-fuzzer` y `universal-pattern-detector`.

**Contrastado con el diff y los tests:**
- **Paso 1.0:** se fusionó `hefesto/develop` (commit `f8ca606`) y las dos verificaciones salen con 0. Los archivos ajenos a `n8n/` que aparecen en el diff (`deploy/`, `catalogo.yaml`, `docs/`, `.gitleaks.toml` y otros) llegan con esa fusión. Los commits propios solo tocan `n8n/` y `.github/workflows/ci.yml`, así que no hay cambios fuera de alcance.
- **Tarea 1:** `n8n/kit.json` y `n8n/test/workflows.test.mjs` son idénticos al literal del plan y existe `.gitkeep`. El rojo falla en la aserción de `kit.json`, en el test de CI (`0 !== 1`) y en los tres tests del README (por `ENOENT`), justo lo que el plan anticipaba.
- **Tarea 2:**
  - `pedido-nuevo.json` sigue la cadena exacta del plan:
    - Ventana alineada y la query con exactamente `created_since`, `created_before`, `testmode=false` y `ordering=-datetime`.
    - `include` va literal en la URL.
    - El Filter deja pasar solo los estados `n` y `p`, `Juntar` lleva `keepMissing` y `Resumen` suma el total en centavos solo de los pagados, con `includeOtherFields: false`.
    - `Hay pedidos` compara contra `rightValue` numérico 0, y `Uno` va antes del correo.
  - `resumen-checkin.json` pasa por `Con conteos` antes de `Juntar`.
  - Los dos workflows cumplen además:
    - Autenticación `httpHeaderAuth` con la credencial `pretix-api`, referenciada solo por nombre.
    - Paginación literal por `page`, con `maxRequests` 50 y sin seguir nunca la URL `next`.
    - `active: false` y todos los `settings` de minimización, más la zona `America/Santiago`.
  - En `ci.yml` los pasos se insertaron donde pide el plan, sin `if` ni `continue-on-error`.
  - `mutar.sh` es literal. Las seis mutaciones salen con 1 por el motivo esperado; el script sale 0 si la falla no coincide con el motivo, así que un 1 lo confirma.
  - Hubo una primera tanda de las seis mutaciones que salió con 127 (un `mutar.sh` previo, roto). Se volvió a correr con el script literal y no cuenta como problema.
  - La comprobación de `typeVersion` contra `n8n-nodes-base@1.64.0` sale con 0.
- **Tarea 3:** el rojo sale con 1 antes de editar el README y luego todo queda en verde. El README cubre `errorWorkflow`, `Token REEMPLAZAR`, por qué sondeo y no webhook, la entrega como máximo una vez, el alcance del «total de pagados», el check-in acumulado, la retención de 168 h, las tablas de endpoints y nodos, «Descartados» y el aviso de licencia.
- **Seguridad:**
  - Sin secretos, sin hosts literales y sin correos reales.
  - Ningún nodo lee `code` ni datos del comprador; el test lo prohíbe y dos mutaciones lo prueban.
  - No hay SSRF: las URL salen de `Config`, que solo tiene literales, y la paginación no sigue `next`.
  - Los avisos solo hacen GET.

**Aviso, sin efecto en el veredicto:** `universal-pattern-detector` analizó 0 archivos. Sus heurísticas no cubren JSON, Markdown ni `.mjs`, así que ese escáner no aporta evidencia sobre este diff.

VEREDICTO: APROBADO
