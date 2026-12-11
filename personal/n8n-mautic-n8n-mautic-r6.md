# n8n-mautic · n8n-mautic-r6 — APROBADO (Opus, 10-dic, ronda 2 de revisión)

Rama `feature/n8n-workflows`, commits 2882f0e, ad1c137, 56da0ff, ef1ad72 sobre 42f84f2. Base de revisión 3ac367c.

- Problema del r5: en Mautic 7.2.1 una baja no mueve `date_modified` (LeadBundle/Entity/Lead.php:1928-1936).
- Salida elegida: polling de `GET /api/stats/lead_donotcontact` (StatsApiController + CommonRepository, 7.2.1), con
  ventana de la hora UTC anterior (`date_added` gte/lt, índice `dnc_date_added`), motivo 1,3, paginación con tope 50.
  Descartados: el webhook `lead_channel_subscription_changed` (n8n no verifica su firma sin un nodo Code) y
  `search=dnc:email` (devuelve todas las bajas históricas, sin fecha).
- En n8n 1.64 un TypeError en una expresión da null y no falla (n8n-workflow 1.63.0 Expression.js:225-248): por eso
  hay un IF «Respuesta válida» y un correo de error fijo. Zona horaria del workflow en UTC.
- Test de contrato (16 pass), 9 mutaciones en rojo, CI `.github/workflows/n8n.yml`, README con operación y límites.

Pendiente de César: el repo no tiene `develop` (solo main/coolify), así que no se publicó; decidir rama destino y PR.
Riesgo: con Basic Auth activo, la credencial puede leer todos los contactos y otras tablas de `/api/stats`;
conviene limitar `/api` en el proxy.
