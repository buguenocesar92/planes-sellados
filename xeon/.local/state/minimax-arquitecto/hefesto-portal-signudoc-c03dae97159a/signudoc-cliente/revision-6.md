No encontré nada que corregir. Doy la confirmación: la aprobación provisional de Gemini se sostiene.

**Revisión anterior (revision-5):** venía aprobada y sin pendientes. Lo que cerró sigue en el estado actual: la `Idempotency-Key` se deriva del tenant y la documentación lo dice en `docs/firma-signudoc.md`, `app/Firma/DocumentoFirmable.php` y `CHANGELOG.md`.

**Contra el plan, tarea por tarea:**
- **Tarea 1:**
  - `Firmante` valida la `ref` con `/D`, el nombre entre 1 y 120 caracteres y el correo; no tiene teléfono.
  - `SignuDocClient` toma el host solo de config, exige https fuera de local y testing, y no sigue redirecciones.
  - Valida el PDF y el número de firmantes (1 a 25) antes de llamar a la red, y valida el id del sobre antes de armar la URL (sin path traversal).
  - Los errores llevan solo el status, nunca el cuerpo ni la llave.
  - Una diferencia con el plan, y la acepto: la `Idempotency-Key` no es la referencia tal cual, sino `hp:` + sha256(tenant + referencia). Con una sola llave de API para todo el portal, la versión del plan dejaba que dos clientes con la misma referencia recibieran el sobre del otro. El cambio corrige ese riesgo, está probado (misma clave dentro del tenant, distinta entre tenants) y documentado.
- **Tarea 2:**
  - La migración tiene el único `tenant_uuid` + `referencia`, `envelope_id` único y ninguna columna de firmantes.
  - El modelo usa `AcotadoAlTenant`.
  - `EnviarAFirma` es idempotente, deja la solicitud en `error` y relanza si falla, y un reenvío no hace retroceder un estado que ya avanzó.
  - Los 5 tests del plan están, más uno de no retroceso.
- **Tarea 3:**
  - El verificador compara en tiempo constante, aplica la ventana de ±300 s y acepta el secreto anterior durante una rotación; si el secreto no tiene el formato `whsec_` o no es base64, rechaza.
  - En el controlador: cuerpo de más de 64 KiB da 413, firma inválida da 401 genérico y un `webhook-id` repetido da 200 `duplicado` gracias a la restricción única dentro de la transacción. Un JSON inválido da 400 y un sha256 que no es hex de 64 también.
  - De la evidencia guarda solo la cadena de hashes, y nunca hace retroceder una solicitud `completada`.
  - El job `GuardarPdfFirmado` compara el hash con `hash_equals`; si no coincide, no guarda nada y falla sin reintentar. Si ya está completada con el mismo hash, no vuelve a descargar.
  - La ruta va sin el grupo `web` y con `throttle:signudoc-webhook`.
  - Los 10 tests del webhook y los 3 del job están y prueban el comportamiento real: firman como el servidor, alteran un byte y hacen las 121 peticiones.
- **Tarea 4:** las condiciones de `DOCS_OK` se cumplen leyendo el diff. La documentación está, `.env.example` tiene las variables sin valores y la nota legal está: firma electrónica simple (Ley 19.799) y minimización de datos (Ley 21.719).

**Seguridad:** no encontré inyección, IDOR, SSRF ni secretos en el código. Las llaves de los tests son ficticias. No hay estado estático, así que no hay problema con Octane.

**Alcance:** no hay cambios fuera del plan. El único archivo extra es el SQL de `docs/migraciones/`, que es solo documentación y sigue la práctica del repo.

**Verificaciones según `verificacion.txt` (contrastadas con el diff):**
- Los nombres de los tests coinciden con el diff.
- Tarea 1: 28 tests pasan.
- Tarea 2: 71 tests pasan; ese comando incluye `tests/Feature/Firma` completo, así que cubre también los de la Tarea 3.
- PHPStan sin errores y Pint limpio.
- `pest` completo sale con código 2: 85 fallas en Studio y otras zonas ajenas, igual que la línea base de `develop`, y 0 en Firma.
- Los dos escáneres dan 0 hallazgos altos o medios.
- No revisé el bloque propio de `DOCS_OK` en el archivo; esa tarea la comprobé leyendo el diff.

VEREDICTO: APROBADO
