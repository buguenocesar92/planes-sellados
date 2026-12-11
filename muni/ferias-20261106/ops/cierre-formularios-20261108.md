# Cierre de recepción de inscripciones — 2026-11-08

Pedido por César. Motivo: las bases oficiales fijan la inscripción en línea desde el 9-nov-2026 y la feria
todavía no tiene días de cita de pago. Se reabre cuando estén cargados.

## Cómo decide el sistema (origin/main)

- Campo único: `inscripciones_publicas/{id}.abierta` (bool) en Firestore `ferias-graneros`.
- API: `ferias-api-graneros/app/Http/Controllers/Ferias/InscripcionController.php:173` rechaza con
  `403 cerrada` si `abierta !== true`. Antes van App Check (`:108`), parámetros en URL, límite por IP y la
  trampa antibots (`pareceBoton`, `:904`).
- Formulario público: `venta-puestos/app/src/components/FormularioInscripcion.jsx:381` muestra
  «no están abiertas» si `abierta !== true`.
- Catálogo: `ferias-api-graneros/app/Ferias/ProyeccionFeriaPublica.php:136`.
- Acción del panel para una **feria** (`venta-puestos/app/src/components/Inscritos.jsx:365-383`): `setDoc` merge
  del espejo con `abierta` + `actualizado: serverTimestamp()` (los demás campos se vuelven a proyectar desde la
  feria) y la entrada `historial` `inscripciones_cerradas` con `detalles {feriaId, feriaNombre}`.
- Acción del panel para un **formulario sin feria** (`GestionFormularios.jsx:110` → API
  `POST /formularios/{id}/estado`, `FormularioAdminController.php:126`): escribe solo `abierta`
  (`GestionFormularios.php:384`, `updateMask=[abierta]`) y deja una traza en `activity_log` de la API (MariaDB,
  `traza()`, `FormularioAdminController.php:262`). No escribe en `historial` de Firestore.

## Qué se hizo

| Documento | Campo | Antes | Después | Hora (UTC) |
|---|---|---|---|---|
| `inscripciones_publicas/wtRy7JllD8EOFrES4tRX` («8 de Diciembre 2026») | `abierta` | `false` | `false` (sin cambios) | ya estaba cerrada |
| `inscripciones_publicas/Bn1qSWPiSiHbYQ6pD5TQ` («Formulario temporal», `sinFeria`) | `abierta` | `true` | `false` | 2026-11-08T22:58:43.404Z |

- La feria **8 de Diciembre 2026 ya estaba cerrada** al llegar: se cerró desde el panel a las
  2026-11-08T22:48:50Z (usuario `cbm3lla`, `historial/9OV2JkQr2KbbWrbXCrNQ`, tipo `inscripciones_cerradas`).
  No se escribió nada en ella para no duplicar la acción ni la auditoría.
- Formulario temporal: `PATCH` Firestore REST con `updateMask.fieldPaths=abierta` y precondición
  `currentDocument.updateTime=2026-11-07T07:25:49.925880Z`. Ningún otro campo cambió.
- Auditoría: `historial/PCHHqmKd4Y1Kse5Om0vg`, tipo `inscripciones_cerradas`, descripción «cerrado por soporte a
  pedido de César: bases fijan inicio 9-nov y faltan citas de pago», `detalles {feriaId, feriaNombre, motivo,
  via}`. **Pendiente:** no hay entrada en `activity_log` de la API (es MariaDB en el servidor, no se tocó).
- Respaldo previo: `respaldo-feria-antes-de-cerrar-20261108/` (dos espejos completos: son configuración, sin datos
  personales) y `conteos-antes.json`.

## Verificación

- Firestore: `abierta=false` en ambos.
- `GET https://api-ferias.municipalidadgraneros.cl/api/v1/ferias?estado=todas`: ambos `estado: cerrada`;
  `?estado=abierta` devuelve `[]`.
- `https://ferias.municipalidadgraneros.cl/inscripcion/<id>` (navegador real, ambos ids): «Las inscripciones
  para esta feria no están abiertas.»
- POST de prueba: **no se hizo**. App Check se valida antes que `abierta`: sin un token App Check válido la
  respuesta sería `403 appcheck` y no probaría el cierre; conseguir uno implicaría un token de depuración.
- Inscripciones (count de `ferias/{id}/inscripciones`): wtRy 322 → 322; Bn1q 8 → 8.

## Cómo reabrir

- **Feria 8 de Diciembre:** panel → Inscritos de la feria → interruptor «Inscripciones abiertas».
- **Formulario temporal:** panel → Formularios → «Abrir» (llama a `POST /api/v1/formularios/Bn1qSWPiSiHbYQ6pD5TQ/estado`
  con `{"abierta": true}`; queda trazado en `activity_log`).
- **Por REST (owner):**
  `PATCH https://firestore.googleapis.com/v1/projects/ferias-graneros/databases/(default)/documents/inscripciones_publicas/<id>?updateMask.fieldPaths=abierta`
  con cuerpo `{"fields":{"abierta":{"booleanValue":true}}}`. Para la feria, añadir `actualizado` al `updateMask`
  y una entrada `historial` `inscripciones_abiertas`, como hace el panel. Antes de reabrir, comprobar que la feria
  tiene días de cita de pago.
