# Notas de versión: API de ferias (ferias-api-graneros)

**Borrador del 7-nov-2026. No publicado.** Repo `muni-graneros/ferias-api-graneros`. Ramas: `feature/claude-api-formulario-sin-feria-20261106` y `feature/claude-api-textos-notificaciones-20261106`, ambas desde `origin/develop`. Se publica como release a `main` (hoy la PR abierta es la #27; hay que comprobar que incluya ambas o rehacer la release).

---

## Para funcionarios

### Nuevo
- **Formularios de inscripción sin feria.** Se puede abrir un formulario de inscripción que no pertenece a una feria. Cuando se decide, se vincula a la feria correspondiente. Las personas que se inscriben reciben su comprobante igual que antes.
- **Confirmación al vincular.** Al vincular un formulario a una feria, las inscripciones confirmadas pasan a la feria destino y cuentan contra su cupo. Ninguna inscripción queda copiada sin su contacto.
- **Textos y plantillas de correo por feria.** Cada feria puede tener sus propios textos del formulario y sus propias plantillas de los cuatro correos. Cada cambio queda como versión, y los correos usan la versión vigente de su feria.
- **Catálogo público de ferias y agenda.** Publica la agenda de pagos y permite filtrar ferias por municipio y por estado.
- **Ingreso de operadores con su cuenta de Firebase y MFA.** Los operadores entran a la API con su sesión, y la API exige el segundo factor cuando está activado.

### Cambios
- La inscripción solo acepta personas de fuera de Graneros, con comuna oficial de la lista. Una inscripción de Graneros se rechaza con su mensaje.
- Configurar el cupo de una feria recalcula el contador con las inscripciones ya guardadas.
- Si la configuración del formulario está mal, la API responde con un error de configuración y no guarda nada a medias.
- Los montos de voucher no válidos se rechazan, y los puestos repetidos se eliminan.

### Seguridad
- **Acceso solo con sesión válida (Sanctum).** La ruta operativa exige sesión; sin ella responde 401.
- **Cierre de sesión revoca el acceso.** Una vez cerrada, el token deja de servir.
- **Aislamiento por municipio.** Cada operador solo gestiona las ferias de su municipio. Un usuario sin municipio se acepta, pero uno con municipio ajeno se rechaza campo por campo. El catálogo valida el municipio antes de mostrar datos.
- **Datos sensibles fuera de los formularios.** Se aplica la lista negra de la Ley 21.719: los campos sensibles no se piden ni se guardan, y los opcionales no se piden por defecto.
- **Cupo sin sobreventa.** Dos confirmaciones al mismo tiempo no pueden pasar por encima del cupo.

### Requiere configuración
Ver el detalle técnico. Resumen en orden:
1. **Antes del despliegue:** completar el respaldo de datos del operador (B4 del runbook) en Firestore. Sin esto la API rechaza a los 5 operadores.
2. **Variables en el servidor** (`.env.host` y `.env`, a mano en el VPS): definir `FERIAS_TENANT_ID`, mantener `FERIAS_LEGACY_FIREBASE_AUTH=true` hasta que el front nuevo esté publicado, y luego ponerlo en `false`.
3. **Migraciones:** activar `APLICAR_MIGRACIONES=true` solo durante ese despliegue y volver a `false` al terminar, pase lo que pase.
4. **Verificación:** la API responde en `/up`, `ferias:formulario-estado` ya no pide el tenant y un operador puede avisar una asignación.
5. **Formulario temporal:** después del despliegue, crear el formulario "Formulario temporal" con `ferias:formulario-crear`.

### Se activa con Blaze
- La API no depende de Cloud Functions. Depende de Firebase en dos puntos: la sesión de cada operador y la verificación de MFA. La verificación de MFA solo funciona cuando Firebase tiene MFA habilitada, que requiere Identity Platform y el plan Blaze. Mientras esté apagada, `FERIAS_EXIGIR_MFA_API` hace que todos los operadores reciban `mfa_requerida`.
- Por eso el encendido de MFA va después del de la venta: ver las notas de `venta-puestos`.

---

## Detalle técnico

### Nuevo
- `feat(ferias)`: formularios sin feria: repositorio con copia cruda y cupo atómico por compare-and-set (`512440e`); comandos para crear, configurar, abrir, vincular y contar (`be05e17`); catálogo de formularios (`05ab121`); la inscripción aplica la configuración del espejo y acepta formularios sin feria (`951ac42`); configuración validada (campos, preguntas, comunas, ventana, cupo) (`f01a13e`).
- `feat(ferias)`: inscripción solo para forasteros con comuna oficial (`b73ecd8`, merge).
- `feat(ferias)`: textos y plantillas por feria: núcleo de plantillas (`ee529c3`), versiones del contenido en MariaDB (`8a17f12`), los cuatro correos usan la plantilla de su feria (`2cce7f1`), endpoints (`30b022a`) y comandos de consola (`948301e`).
- `feat(ferias)`: catálogo público con filtros por municipio y estado (`7252349`, `54866c9`, `27216f6`), agenda publicada (`fcd8f7e`).
- `feat(api)`: puente de autenticación Firebase a Sanctum (`5977574`); enforce de Sanctum en la ruta operativa (`5f6341b`); exigencia de MFA en `/auth/exchange` (`FERIAS_EXIGIR_MFA_API`, `ApiAuthenticationController.php:47`).

### Cambios
- Vincular congela el formulario antes de listar sus inscripciones (`3ad1805`, `dbac1b9`). Limpiar lee la copia del destino y borra el origen en la misma transacción (`f1641ff`).
- Configurar cupo reconcilia el contador (`8984dfa`); la confirmación relee el cupo y lo cobra al formulario, también tras vincular (`aa0b0b2`, `34a1dc2`, `376d187`, `631b79a`).
- Configuración estricta: rechaza `null` en sus claves (`0cff9d9`) y una pregunta con clave fuera del contrato (`86a2dbe`); cualquier fallo al leer la configuración responde como error de configuración (`7b2a909`).
- Textos del formulario y plantillas de correo: docs de changelog (`631199f`).

### Seguridad
- `fix(api)`: Sanctum obligatorio en la ruta operativa (`5f6341b`). Rutas de configuración quedan en la excepción del candado de MFA (`2731952`).
- `fix(ferias)`: el tenant se valida por separado en la feria y en el espejo (`7ba3a4d`), en cada documento de los comandos (`be52530`) y campo por campo (`f2916c8`, `52607f4`); el catálogo valida el tenant antes de fusionar (`7efec2e`); el operador tiene que ser del tenant de la feria que configura (`65cab2c`).
- `fix(ferias)`: lista negra de datos sensibles (Ley 21.719) y opcionales no pedidos por omisión (`05b93b3`); Graneros siempre excluida de los formularios de forasteros y tenant obligatorio en ferias normales (`d5fe8b7`); siglas normalizadas en la lista negra (`e039252`).
- `fix(ferias)`: confirmación de inscripciones con dos cupos intercalados (`19ac01a`); alta solo si el formulario sigue abierto en el mismo commit (`420b019`); el cupo se cobra al confirmar, no al crear (`34a1dc2`).
- `fix(ferias)`: ni vincular ni limpiar dan por copiada una inscripción sin su contacto (`d253a6b`).
- `fix(api)`: CORS con preflight del catálogo GET (`acf2433`).
- `fix(integracion)`: producción no pierde los defaults de Firebase, CORS y buzón de datos (`8c89dad`).
- Pendiente conocido: `FERIAS_CONTACTO_DATOS` no está definida y usa un buzón por defecto (ver configuración).

### Requiere configuración

**Variables en `/srv/app-ferias/app/.env.host` y `/srv/app-ferias/app/.env` (ambos, iguales; a mano, sin `materializar.sh`):**

| Variable | Valor | Motivo |
|---|---|---|
| `FERIAS_TENANT_ID` | `municipio-graneros` | Id lógico, no el tenant de Identity Platform (`config/ferias.php:29`). Requiere el backfill B4 antes. |
| `FERIAS_LEGACY_FIREBASE_AUTH` | `true` (temporal) | Con `false` se exige Sanctum en `notificar-asignacion` y el front de `main` todavía manda el token de Firebase. Volver a `false` después de publicar el front nuevo. |
| `FERIAS_EXIGIR_MFA_API` | `true` | Solo afecta a `/auth/exchange`. No publicar el front con exchange antes de activar MFA en Firebase, o todos recibirían `mfa_requerida`. |
| `SANCTUM_EXPIRATION_MINUTES` | `480` | Duración de la jornada (default de `config/sanctum.php`). |
| `FERIAS_MFA_MAX_AGE_MINUTES` | `720` | Antigüedad máxima de la verificación MFA. |
| `FERIAS_CONTACTO_DATOS` | buzón real de datos personales | Por defecto usa un buzón de Fomento Productivo. Por la Ley 21.719, que lo confirme la unidad responsable. |

Ninguna de estas variables está definida hoy en el servidor (verificado el 7-nov por nombre, sin leer valores).

**Migraciones:**
- `2026_11_06_120000_create_firebase_identities_table`
- `2026_11_06_120001_create_personal_access_tokens_table`
- `2026_11_06_130000_create_contenido_de_feria_tables`: **esta última no figura en el runbook.** Está en la rama de textos y crea las tablas de versiones de textos y plantillas. Agregarla a la lista de B8 antes del despliegue.

Las tres solo crean tablas. Volver a la imagen anterior las deja sin uso sin romper nada.

**GitHub:** `APLICAR_MIGRACIONES=true` solo durante el despliegue; luego `false` (`gh variable set APLICAR_MIGRACIONES -b false`).

**Pasos de despliegue (runbook §6.1):**
1. Backfill B4 en Firestore (`tenantId` en 5 documentos de `usuarios`).
2. Editar `.env.host` y `.env` como en la tabla.
3. Comprobar que la release a `main` incluye ambas ramas.
4. Merge con `AUTORIZAR_MAIN=1` del owner; el CI y `desplegar.yml` hacen respaldo, preflight `arranque:comprobar`, `migrate --force` y `up --wait`.
5. Verificar: `curl -fsS https://api-ferias.municipalidadgraneros.cl/up` responde 200; `migrate:status` marca las tablas como `Ran`; `ferias:formulario-estado <id>` no reporta el tenant como faltante.

**Rollback:** imagen anterior con `gh workflow run desplegar.yml --ref main` sobre el commit anterior, o revertir la release. Si hay que deshacer las migraciones: `php artisan migrate:rollback --step=3` en el worker antes de volver a la imagen, o restaurar el respaldo de esa corrida. Quitar `FERIAS_TENANT_ID` vuelve al comportamiento anterior.

**Después de desplegar la API:** el paso `FERIAS_LEGACY_FIREBASE_AUTH=false` (runbook §6.6) va junto con el front con exchange. Antes, `notificar-asignacion` con un token de Firebase responde 401 y con el Bearer de Sanctum responde 2xx.

### Se activa con Blaze (técnico)
- `FERIAS_EXIGIR_MFA_API=true` depende de que Firebase tenga MFA por SMS habilitada, que requiere Identity Platform (`subtype: IDENTITY_PLATFORM`; hoy es `FIREBASE_AUTH`), la política SMS `CL` y el plan Blaze. Hoy `mfa.state` está `DISABLED`.
- Enrolamiento: 10 usuarios de Auth; hoy 1 sin correo verificado, que bloquea el enrolamiento.

### Fuera de alcance de esta versión
- La API no escribe ventas: la venta por servidor vive en Cloud Functions (`venta-puestos`). Ver sus notas.
- Límite de duración absoluta de sesión: lo impone el token de 480 minutos y la antigüedad de MFA de 720 minutos. No hay cierre automático en el panel.
- Pendiente: el catálogo funcional (punto 1, sección 0) dice que el formulario sin feria no está integrado; las ramas de la API sí lo están, el front falta (ver notas de `venta-puestos`).
