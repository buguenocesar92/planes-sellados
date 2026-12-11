# SIGDOM — revisión del PR #4 (fix/auditoria-respuesta-20261116, commit 94b7040b)

Fecha: 2026-11-27. Veredicto: **NO se fusiona a main**. Revisión de solo lectura con 6 revisores; pruebas en contenedor aislado sin red.

## Bloquean el merge
1. **A18-a (alta, no cumplido).** Sin dato SII guardado, urbano/rural se toma de un certificado anterior (`project/services/certificados_antecedentes_service.py:197-207`, `static/js/certificados_app.js:1550-1552`) sin aviso de «dato sin verificar» (`:1385`); la revisión previa solo corre para el CIP (`:1379`). El registro es inmutable y no existe anulación, así que una emisión errónea (folio 509) se repite en el mismo ROL. El servidor no valida nada al emitir (`certificados_emisiones_service.py:159-243`).
2. **A18-b (media-alta).** El cliente clasifica `includes("RURAL") ? "RURAL" : "URBANO"` (`certificados_app.js:1214, 1406, 1548`): cualquier otro texto se imprime URBANO. El test `test_urbano_rural_solo_con_dato` prueba la función Python, no el camino del cliente.
3. **A14-a (alta si se emite oficialmente).** «Abrir PDF» y la vista previa (`certificados_app.js:3033-3040`, `:2572`) generan un certificado completo con el folio siguiente, sin marca de borrador, sin rol y sin registro; alcanzable por el Visor.

## Corregir en la misma ronda
- **S03:** `static/js/eventos.js:89-116` invoca cualquier función global desde `data-click`/`data-args`; inyectar HTML basta para peticiones autenticadas con CSRF. `unpkg.com` completo en `script-src`, sin SRI.
- **M-1:** sin `ProxyFix`, detrás de Caddy toda petición trae la misma IP (`recuperar_clave_routes.py:79-90`, `audit_service.py:47`): 5 solicitudes anónimas bloquean la recuperación de todos y la auditoría pierde la IP. Waitress escucha en `0.0.0.0:5000`.
- **M-2:** el código de recuperación reinicia intentos en cada solicitud (~2.400 intentos/día sobre 1.000.000).
- **B05:** Mercado Público toma `Listado[0]` sin comparar código y compara por subcadena (`proyectos_routes.py:278-327`).
- **A12/A13:** cumplidos en una ruta sin pantalla; la planilla en uso (`tramites_db_service.py:349-357`) acepta estado, tipo y subtipo libres.
- **S06:** `/api/obtener-expedientes` (`expedientes_routes.py:222-244`) entrega el Excel completo al Visor; el control del Visor es por lista de exclusión.
- **Importación:** `api_aplicar` (`patentes_fiscalizaciones_import_routes.py:224-231`) no ata el token a su tabla.
- **A15:** `activo` como texto (`"false"`) deja el sistema sin superadmin activo (`user_service.py:163`).
- **Dependencias:** `requirements.docker.lock` sin hashes (lo instala el Dockerfile) y distinto de `requirements.lock` en 7 paquetes.
- **`/data/<archivo>`:** lista negra de 3 nombres; pasar a lista blanca. La capa de juntas de vecinos muestra presidente, dirección y teléfono a todo perfil.
- Menores: A07, A09, S01, B02, pdf.js 3.11.174 (CVE-2024-4367, mitigado), respaldo sin cifrar, `allow_redirects`, `/api/usuario-actual` devuelve `pw_fp`.

## Cumplidos (por lectura de código)
A01, A02, A03, A04, A05, A06, A08, A10, A11, A16, A17, S02, S04, S05, S07–S11, B01, B03, B04.

## Verificación mecánica
- `unittest`: 74/74 en Linux (incluidas las 2 omitidas en Windows). Frontend 23/23.
- `pip-audit`: sin vulnerabilidades en ambos locks. `gitleaks`: 2 falsos positivos (URL de Power BI ya en main).
- `red-team-fuzzer`: 0 alto, 0 medio. `bandit`: 2 high (MD5 no criptográfico), 77 B608 sin clasificar.
- Sin datos personales reales en el commit.

## No cubierto
Prueba en navegador, `docker compose`, tests de integración con base real, 77 avisos B608 de bandit, resto de `innerHTML` de `obras_activas.js`/`datos_mapa.js`, scripts de `project/scripts`, oportunidades de integraciones 1–8.
