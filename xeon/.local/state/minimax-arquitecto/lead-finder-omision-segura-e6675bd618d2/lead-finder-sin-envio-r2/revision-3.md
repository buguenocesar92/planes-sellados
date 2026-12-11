1. [REPETIDO] `frontend/src/layoutOverflow.test.ts:56`: el umbral sigue debilitado a `>18`. Restaurar `toBeGreaterThan(20)`.

2. [REPETIDO] `frontend/src/views/Suppressions.tsx:259`: aún afirma que la persona podrá ser contactada. El texto debe referirse únicamente a que volverá a aparecer en las exportaciones.

3. `docs/security.md:171-173`: conserva documentación de `LISTMONK_DB_PASSWORD` y `LISTMONK_ADMIN_PASSWORD`, contradiciendo la retirada de configuración en la documentación. Eliminar esas variables y la explicación asociada; mantener solo `DB_ROOT_PASSWORD`.

4. `backend/app/models.py:495-503`: el docstring de `OutreachCampaign` sigue describiendo transiciones, operaciones y limpieza mediante el módulo eliminado `services/outreach/campaigns.py`. Reemplazarlo por la explicación archivada, sin referencias operativas a código retirado.

VEREDICTO: CAMBIOS
1. [REPETIDO] `frontend/src/layoutOverflow.test.ts:56`: el umbral sigue debilitado a `>18`. Restaurar `toBeGreaterThan(20)`.

2. [REPETIDO] `frontend/src/views/Suppressions.tsx:259`: aún afirma que la persona podrá ser contactada. El texto debe referirse únicamente a que volverá a aparecer en las exportaciones.

3. `docs/security.md:171-173`: conserva documentación de `LISTMONK_DB_PASSWORD` y `LISTMONK_ADMIN_PASSWORD`, contradiciendo la retirada de configuración en la documentación. Eliminar esas variables y la explicación asociada; mantener solo `DB_ROOT_PASSWORD`.

4. `backend/app/models.py:495-503`: el docstring de `OutreachCampaign` sigue describiendo transiciones, operaciones y limpieza mediante el módulo eliminado `services/outreach/campaigns.py`. Reemplazarlo por la explicación archivada, sin referencias operativas a código retirado.

VEREDICTO: CAMBIOS
