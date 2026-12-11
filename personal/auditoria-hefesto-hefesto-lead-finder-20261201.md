# Auditoría hefesto-lead-finder (1-dic-2026)
Rama y commit auditados: `origin/main` @ `e0e371a54a163a55daa65e6ceccb289ee6f1eb68` (4-nov-2026; no existe `origin/develop`; la rama local `develop` no está publicada y no se auditó) · worktree `~/ai-worktrees/auditoria-20261201/hefesto-lead-finder`
Stack: Python 3.12, FastAPI + SQLAlchemy/Alembic + Celery/Redis, httpx; frontend Vue 3 + Vite servido por nginx · Qué hace: prospección de negocios (Google Places, Brave/Serper/CSE, Overpass, importación CSV/URL) y rastreo de sus sitios para extraer email, teléfono y redes; enriquecimiento opcional por Instagram (Meta Business Discovery) · Toca: auth (token único de API) sí / cobro no / datos personales **sí** (emails con nombre de persona, teléfonos, perfiles de Instagram)
Alcance leído: `backend/app/main.py`, `api/__init__.py`, `api/auth.py`, `api/integrations.py`, `api/exports.py`, `api/businesses.py` (parcial), `core/config.py`, `core/logging.py` (redacción), `crawler/security.py`, `crawler/transport.py`, `crawler/client.py` (fetch, redirecciones, robots, enlaces), `services/meta/oauth.py` (state), `services/export.py` (sanitización), `services/filters.py`, `services/dnc.py`, `extractors/email_classification.py`, `models.py` (campos personales), `docs/responsible-use.md`; frontend `auth.ts`, `nginx.conf`, `ExternalLink.vue`, usos de `:href`, `BaseDialog.vue`, `style.css`. Historial git completo (todas las ramas) con gitleaks y grep de patrones.
No se leyó: pipeline completo (`services/pipeline/**`), providers uno a uno, `website_resolver.py` salvo el parseo, `cli.py`, `imports.py` en detalle, migraciones, tests, la mayoría de vistas Vue. Accesibilidad no verificada en navegador.

## Secretos (`deploy/prueba.env`)
- **No está en `origin/main`** (el árbol auditado). Lo agregó el commit `7a76a33` (5-oct-2026, «Compose de producción para la isla leadfinder con listmonk…») y está publicado en GitHub en 16 ramas remotas, entre ellas `origin/feat/frontend-caddy`, `origin/feat/frontend-react`, `origin/deploy/coolify-supabase`, `origin/ensayo/coolify-leadfinder`, `origin/feature/minimax-stack-coherente`, `origin/nube/revision-seguridad-2026-10-10` y varias `bugfix/*`. Solo ese commit lo toca (nunca se modificó ni se borró en esas ramas).
- Tipos de secreto que contiene (líneas 14–23): contraseña de base de datos (`DB_PASSWORD`), contraseña root de base de datos (`DB_ROOT_PASSWORD`), contraseña de Redis (`REDIS_PASSWORD`), clave de aplicación (`APP_KEY`), token de API (`API_TOKEN`), contraseña de la base de listmonk (`LISTMONK_DB_PASSWORD`), usuario y contraseña de administrador de listmonk (`LISTMONK_ADMIN_USER`, `LISTMONK_ADMIN_PASSWORD`); `LISTMONK_API_USER` y `LISTMONK_API_TOKEN` vacíos. Resto: no secretos (slug, IP de enlace, puerto, subred, dominio, URLs, user agent).
- Evaluación: el encabezado del archivo (líneas 1–5) declara «valores inertes y claramente falsos, solo para la prueba local en el Xeon» y, sin imprimir valores, todos los secretos no vacíos contienen una palabra de prueba (patrón de valor de ejemplo, no aleatorio). **Riesgo real bajo** salvo que alguno de esos valores se haya reutilizado en el Xeon o en la isla. Confirmar a mano que la isla usa el env-file de sops y no estos valores.
- Resto del historial (523 commits, `gitleaks --log-opts=--all`): 6 coincidencias `generic-api-key`, todas en tests (`tests/test_login_bucket_keys.py:12`, `tests/test_login_bucket_integration.py:15`, `tests/meta_helpers.py:15`, `tests/test_meta_oauth.py:217`, `tests/test_cli.py:400`, `tests/test_pipeline.py:26`): constantes de prueba (clave Fernet de test, clave de respaldo, clave de Google Maps falsa). Grep de formatos reales (Google `AIza…`, OpenAI `sk-`, GitHub `ghp_`/`github_pat_`, Meta `EAA…`, Slack, AWS, claves privadas PEM): **sin coincidencias**.

## Hallazgos

### [MEDIA] LF-01 Derecho de supresión no implementable: el «borrado» de un negocio es lógico y conserva los datos personales
- Categoría: seguridad (datos personales, Ley 21.719)
- Dónde: `backend/app/api/businesses.py:104-110` (`DELETE /api/businesses/{id}` solo pone `excluded=True` y la marca `deleted`); `backend/app/models.py:108-126` (`Contact` guarda el email `named_public` en claro con `is_personal_data=True`); `docs/responsible-use.md:72` dice que «el sistema permite excluir o borrar un negocio»; `docs/responsible-use.md:105,127` reconoce que no hay retención ni purga.
- Vector: un titular (persona cuyo email nombre.apellido@ o teléfono móvil se publicó en el sitio del negocio, o un creador de Instagram) ejerce supresión; el operador usa «borrar» y el contacto, la bio y las fuentes siguen en la base y en respaldos indefinidamente. No es explotable por un tercero; es incumplimiento del deber de supresión y de limitación de plazo.
- Test que lo reproduce (pytest):
  ```python
  def test_delete_business_purges_personal_contacts(client, db, business_with_named_email):
      bid = business_with_named_email.id
      assert client.delete(f"/api/businesses/{bid}", headers=AUTH).status_code == 204
      rows = db.scalars(select(Contact).where(Contact.business_id == bid,
                                              Contact.is_personal_data.is_(True))).all()
      assert rows == []  # hoy falla: el contacto personal sigue guardado
  ```
- Arreglo sugerido: separar «excluir» (lógico, conserva DNC) de «suprimir» (borra `Contact` personales, `Source` asociadas y perfil IG, conservando solo un hash del dominio/email para el DNC); añadir purga programada por antigüedad.

### [MEDIA] LF-02 Parseo HTML de hasta 5 MB dentro del bucle de eventos del crawler
- Categoría: rendimiento
- Dónde: `backend/app/crawler/client.py:202` llama a `_links()` → `client.py:212` `BeautifulSoup(page, "html.parser")` de forma síncrona en la corrutina `_crawl_loop`; el tamaño lo acota `max_response_bytes=5_000_000` (`core/config.py:13`). Contraste: el extractor de contactos sí usa `asyncio.to_thread` (`services/pipeline/stages/enrichment.py:124`). También síncrono en contexto async: `services/website_resolver.py:481` (`_page_title`).
- Vector: un sitio rastreado (controlado por cualquiera, se llega a él desde una búsqueda) sirve 5 MB de HTML con miles de `<a>`; `html.parser` tarda segundos de CPU y congela los demás crawls concurrentes (`crawler_concurrency=5`), el heartbeat del job y los plazos `asyncio.timeout`, que no interrumpen código síncrono (el plazo por dominio de 60 s deja de cumplirse).
- Test que lo reproduce (pytest-asyncio):
  ```python
  async def test_link_parsing_does_not_block_event_loop(fake_transport_serving_big_html):
      ticks = 0
      async def ticker():
          nonlocal ticks
          while True:
              ticks += 1; await asyncio.sleep(0.01)
      t = asyncio.create_task(ticker())
      await WebsiteCrawler(transport=fake_transport_serving_big_html, resolver=public).crawl("https://big.example.com/")
      t.cancel()
      assert max_gap_between_ticks() < 0.2  # hoy el bucle queda bloqueado >1 s
  ```
- Arreglo sugerido: `await asyncio.to_thread(self._links, ...)` y limitar a `max_extract_bytes` el HTML que se parsea para enlaces y título.

### [BAJA] LF-03 Sin límite de intentos sobre `X-API-Token`
- Categoría: seguridad
- Dónde: `backend/app/api/auth.py:25-39` (comparación en tiempo constante, correcta, pero sin contador); `frontend/nginx.conf` sin `limit_req`; no hay ratelimit en `backend/app` de `origin/main` (las ramas `bugfix/codex-ratelimit-ip` y tests `test_ratelimit_bucket_keys.py` existen, pero no están en main).
- Vector: quien alcance el puerto (hoy publicado solo en `127.0.0.1`, `docker-compose.yml:51,97`; en la isla, detrás del proxy) puede probar tokens sin freno. Impacto acotado por la entropía del token, que el código no exige.
- Test que lo reproduce (pytest):
  ```python
  def test_api_token_bruteforce_is_throttled(client):
      codes = [client.get("/api/businesses", headers={"X-API-Token": f"x{i}"}).status_code for i in range(30)]
      assert 429 in codes  # hoy: 30 respuestas 401
  ```
- Arreglo sugerido: integrar la rama de ratelimit por IP (Redis) en `require_api_token` y exigir longitud mínima del `API_TOKEN` al arrancar.

### [BAJA] LF-04 El token de descarga de exportaciones se sigue emitiendo dentro de una URL
- Categoría: seguridad
- Dónde: `backend/app/api/exports.py:196-198` devuelve `download_url` con `?token=` y `exports.py:206-211` lo acepta por query.
- Vector: la URL queda en historial del navegador o en logs de un proxy; quien la obtenga y además tenga el `X-API-Token` (la ruta está bajo el router autenticado) descarga un archivo con datos de contacto. Impacto bajo por esa doble condición.
- Test (pytest): `assert "download_url" not in client.get(f"/api/exports/{eid}", headers=AUTH).json()` y `client.get(f"/api/exports/{eid}/download?token={tok}", headers=AUTH).status_code == 403`.
- Arreglo sugerido: retirar `download_url` y el parámetro `token` (ya marcados como deprecados).

### [BAJA] LF-05 Comodines LIKE del usuario sin escapar y búsqueda `%texto%` sin índice
- Categoría: rendimiento
- Dónde: `backend/app/services/filters.py:66` (`category/country/region/city/tier` con `ilike(f"%{value}%")`) y `filters.py:141-142` (`q` sobre `name` y `domain`).
- Vector: no es inyección SQL (parámetro ligado), pero `%`/`_` del usuario actúan como comodines y el `%…%` impide índices: con decenas de miles de negocios cada listado (y su `count_rows`) hace un barrido completo.
- Test (pytest): `client.get("/api/businesses?city=%25", headers=AUTH)` devuelve todas las filas en vez de 0 (las que contienen un `%` literal).
- Arreglo sugerido: escapar con `ilike(..., escape="\\")`; para `q` en Postgres, índice `pg_trgm` GIN; para los campos de catálogo, igualdad sobre valores normalizados.

## Por confirmar
- `deploy/prueba.env` en ramas remotas: confirmar que ningún valor se reutilizó en el Xeon o la isla (se evaluó solo el patrón, no los valores). Si alguna de esas 16 ramas va a mergearse, sacar el archivo antes.
- Base de licitud: la documentación (`docs/responsible-use.md:49-72,142`) delega al operador la base de licitud y el deber de información antes de contactar; el código no registra base de licitud por negocio/contacto ni fecha de información al titular. Es un vacío de trazabilidad más que un defecto de código: decidir si se modela.
- Teléfonos: `Contact.phone_type` distingue móvil, pero los móviles (que en negocios unipersonales son dato personal) no se marcan `is_personal_data` ni se excluyen por defecto del export como los emails con nombre. No se verificó la lógica del exportador para teléfonos.
- Datos a servicios externos: no hay LLM. Se envían a Google Places/Brave/Serper/Google CSE/Overpass consultas de rubro+ubicación y dominios; a Meta Graph, nombres de usuario de Instagram. No se envían emails ni teléfonos (verificado solo por los nombres de parámetros en `providers/web_search.py:105-147`, no exhaustivo).
- Política de proyecto: el frontend es Vue 3, que el CLAUDE.md global veta; existe `origin/feat/frontend-react` sin integrar. No es un hallazgo de seguridad.

## Lo que está bien (breve)
- SSRF del rastreo muy bien resuelto: validación de esquema, credenciales, puertos permitidos, hostnames internos y formas IPv4 no canónicas (`crawler/security.py:91-134`); todas las IPs resueltas deben ser públicas (IPv4-mapped, 6to4, NAT64, Teredo, ULA, link-local, metadata); DNS fijado por petición con SNI y verificación TLS contra el host original (`crawler/transport.py:64-84`); `follow_redirects=False` y cada redirección se revalida, mismo dominio registrable y sin bajar a http (`crawler/client.py:288-303`); `trust_env=False`; robots.txt por el mismo cliente fijado; plazo total por dominio y por petición. Los providers usan hosts fijos de configuración, no del usuario.
- Auth fail-closed fuera de desarrollo con `compare_digest` (`api/auth.py`); OAuth de Meta con `state` de un solo uso (GETDEL) ligado al navegador por cookie HttpOnly y comparación HMAC, redirección a destino fijo sin open redirect; tokens de Meta cifrados con Fernet.
- Exportación con neutralización de fórmulas CSV/XLSX (`services/export.py:105-120`), emails con nombre excluidos por defecto, registro de exportaciones; logs sin query string ni cabeceras y con redacción de secretos; límite de cuerpo 413; CORS cerrado por defecto; OpenAPI solo en desarrollo; puertos publicados en `127.0.0.1`.
- Frontend: CSP estricta sin `unsafe-eval` ni scripts externos, `X-Frame-Options DENY`, `safeUrl()` en todo `:href` de datos rastreados, sin `v-html`; token en `localStorage` (aceptable con esa CSP). Accesibilidad por lectura: `:focus-visible` con contorno, `prefers-reduced-motion`, `<dialog>` nativo con `showModal()` (atrapa foco y cierra con Esc). No verificado en navegador.
