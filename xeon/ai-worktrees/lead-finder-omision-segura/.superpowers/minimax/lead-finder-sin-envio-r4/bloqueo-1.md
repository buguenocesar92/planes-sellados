# Bloqueo — lead-finder-sin-envio-r4, Tarea 7 (verde 7a+7b)

## Motivo: el plan se contradice (regla 8)

Los dos tests de la Tarea 7 que el plan manda copiar «tal cual» no pueden pasar juntos:

- **7a** exige en `frontend/src/layoutOverflow.test.ts` la línea
  `for (const gone of ['CampaignDetail.tsx', 'CampaignEdit.tsx', 'Campaigns.tsx']) expect(viewNames).not.toContain(gone)`.
- **7b** exige en `frontend/src/noCampaigns.test.ts` que **ningún** `.ts/.tsx` de `frontend/src` (salvo el propio
  `noCampaigns.test.ts`, excluido en `sources()`) contenga `/campaign|outreach/i`.

`layoutOverflow.test.ts` no está excluido, así que 7b lo marca como infractor. Arreglarlo exige cambiar una
aserción o el texto literal de uno de los dos tests, lo que el plan prohíbe («nunca una aserción»).

## Evidencia (verificacion.txt, primer verde de la Tarea 7, `exit=1`)

```
 FAIL  src/noCampaigns.test.ts > Lead Finder no envía campañas > ningún archivo nombra campañas ni outreach, en ninguna forma
AssertionError: expected [ 'layoutOverflow.test.ts' ] to deeply equal []
 Test Files  1 failed | 1 passed (2)
      Tests  1 failed | 45 passed (46)
### VERIFICAR fin tarea=7 rojo=0 exit=1
```

Comando: `~/bin/carga-segura lf-sinenvio-t7f -- bash -c "test ! -e frontend/src/views/Tmp.tsx && cd frontend && npx vitest run src/layoutOverflow.test.ts src/noCampaigns.test.ts && npm run lint && npm run typecheck"`

## Opciones para el arquitecto (no aplicadas)

1. Excluir también `layoutOverflow.test.ts` en `sources()` de `noCampaigns.test.ts`.
2. Agregar `layoutOverflow.test.ts` a una lista permitida en el caso de campaign/outreach de 7b (como hace el de listmonk).
3. En 7a, construir los nombres sin el literal (p. ej. comprobar que ningún nombre de vista empieza por `Camp`),
   aunque eso cambia el texto del test.

## Estado en el que quedó

- Tareas 1 a 6: rojos `exit=1` y verdes `exit=0`, sin commits (como pide el r4). Recuentos que difieren de los
  ensayados (siguen todos con `exit=1`): T3 16 failed (todo `test_no_sending.py`, parametrizado), T5 10 failed.
- Tarea 7: los cuatro rojos `exit=1` (7a 1 failed/42 passed; 7b 4 failed; 7c incluye los 3 de
  `test_caddy_routes_old_campaign_links_to_the_410_handle`; 7d los 2). Verde 7p (pytest) `exit=0`. Verde 7f
  `exit=1` (este bloqueo). Verde 7r (`ruff format --check`) `exit=1`: los dos `.py` nuevos tenían líneas largas;
  después apliqué `ruff format` sobre esos dos archivos (solo formato, ninguna aserción), pero **no** volví a
  correr el verde 7r con `verificar.sh`.
- Sin commits de la Tarea 7. Quedan sin commitear en el árbol: `frontend/src/layoutOverflow.test.ts`,
  `frontend/src/noCampaigns.test.ts`, `tests/test_infra_sin_listmonk.py` (modificados) y
  `tests/test_docs_sin_envio.py` (nuevo, sin `git add`). Tarea 8 no corrida.
