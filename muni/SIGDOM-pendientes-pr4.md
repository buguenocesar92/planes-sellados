# SIGDOM — pendientes tras la revisión del PR #4

Fecha: 2026-11-27. Revisión por lectura de código del commit `94b7040b` (`fix/auditoria-respuesta-20261116`).

## Qué entró a `main`

El PR #4 completo, salvo un punto que se dejó fuera (ver «Excluido»). Quedan cumplidos por lectura de código:
A01, A02, A03, A04, A05, A06, A08, A10, A11, A16, A17, S02, S04, S05, S07–S11, B01, B03, B04.

Verificación sobre lo fusionado: `unittest` 74/74 en Linux, frontend 23/23, `pip-audit` sin vulnerabilidades.
No se probó en navegador, ni con `docker compose`, ni contra una base real.

## Excluido del merge

- **A18-a — urbano/rural heredado de un certificado anterior.** Se quitó de
  `project/services/certificados_antecedentes_service.py` (`situacion_conocida`) el respaldo que, sin dato del SII
  guardado, tomaba el valor de un certificado ya emitido. Un folio mal emitido se repetía en el mismo ROL.
  Ahora, sin dato del SII, el campo queda sin proponer y lo define quien emite.
  `certificados_emisiones_service.situacion_de_rol` quedó sin uso.

## Pendiente — bloqueante para emitir certificados con confianza

Estos tres puntos no se pudieron separar del resto: el módulo de certificados depende de la CSP nueva y de `eventos.js`,
y la versión anterior de la página deja de funcionar con ellas.

1. **A18-a (resto).** Falta el aviso de «dato sin verificar» cuando urbano/rural no viene confirmado
   (`static/js/certificados_app.js:1385`); la revisión previa a emitir solo corre para el CIP (`:1379`).
   No existe anulación de un certificado emitido y el servidor no valida urbano/rural al emitir
   (`project/services/certificados_emisiones_service.py:159-243`).
2. **A18-b.** El navegador clasifica `includes("RURAL") ? "RURAL" : "URBANO"` (`certificados_app.js:1214, 1406, 1548`):
   cualquier otro texto del SII se imprime URBANO. Ya estaba así en `main`. El test `test_urbano_rural_solo_con_dato`
   prueba la función Python, no este camino. Corregir: valor desconocido = vacío, y validarlo en el servidor.
3. **A14-a.** «Abrir PDF» y la vista previa (`certificados_app.js:3033-3040`, folio en `:2572`) generan un certificado
   completo con el folio siguiente, sin marca de borrador y sin registro; lo alcanza el perfil Visor.
   Corregir: marca de agua «BORRADOR» y sin folio hasta que el servidor registre la emisión; restringir por rol.

## Pendiente — corregir en la próxima ronda

- **S03.** `static/js/eventos.js:89-116` invoca cualquier función global desde `data-click`/`data-args`: una inyección
  de HTML basta para hacer peticiones autenticadas con CSRF. Pasar a lista blanca de funciones registradas.
  `unpkg.com` completo en `script-src` y sin SRI: servir las librerías desde `static/js/vendor` o fijar hash.
- **M-1.** Sin `ProxyFix`, detrás de Caddy toda petición llega con la misma IP
  (`project/routes/recuperar_clave_routes.py:79-90`, `project/services/audit_service.py:47`): cinco solicitudes
  anónimas bloquean la recuperación de contraseña de todos y la auditoría pierde la IP real.
  Waitress escucha en `0.0.0.0:5000`: limitar a la interfaz del proxy.
- **M-2.** El código de recuperación reinicia los intentos en cada solicitud (unos 2.400 intentos al día sobre
  1.000.000). Contar intentos por cuenta y por ventana de tiempo, no por código.
- **B05.** Mercado Público toma `Listado[0]` sin comparar el código y compara por subcadena
  (`project/routes/proyectos_routes.py:278-327`): puede mostrar adjuntos de otra licitación.
- **A12/A13.** Las reglas de estado, tipo y subtipo se aplican en una ruta sin pantalla; la planilla en uso
  (`project/services/tramites_db_service.py:349-357`) sigue aceptando texto libre.
- **S06.** `/api/obtener-expedientes` (`project/routes/expedientes_routes.py:222-244`) entrega el Excel completo al
  Visor; el control del Visor es por lista de exclusión. Pasar a lista de permitidos.
- **Importación.** `api_aplicar` (`project/routes/patentes_fiscalizaciones_import_routes.py:224-231`) no ata el token
  a su tabla: un inspector puede escribir filas en la tabla equivocada.
- **A15.** `activo` recibido como texto (`"false"`) puede dejar el sistema sin superadmin activo
  (`project/services/user_service.py:163`).
- **Dependencias.** `requirements.docker.lock` no trae hashes (lo instala el Dockerfile) y difiere de
  `requirements.lock` en siete paquetes. Generar ambos del mismo origen y con `--require-hashes`.
- **`/data/<archivo>`.** Lista negra de tres nombres: pasar a lista blanca. La capa de juntas de vecinos muestra
  presidente, dirección y teléfono a todo perfil (datos personales, Ley 21.719).
- **Menores.** A07, A09, S01, B02; pdf.js 3.11.174 (CVE-2024-4367, mitigado por configuración); respaldo de
  PostgreSQL sin cifrar; `allow_redirects` en llamadas salientes; `/api/usuario-actual` devuelve `pw_fp`.

## Sin revisar

- Prueba en navegador, `docker compose` y tests de integración con base real.
- 77 avisos B608 de `bandit` (SQL armado con cadenas) sin clasificar.
- Resto de `innerHTML` en `obras_activas.js` y `datos_mapa.js`; scripts de `project/scripts`.
