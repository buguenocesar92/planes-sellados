# Confirmación de zona sensible (Claude Opus, auditor de solo lectura, 2-dic): CAMBIOS

**M-1 (media), a corregir.** `src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php:61-78`. Filament ya
guardó el archivo antes de `handleRecordCreation`. Si el titular se borra entre la búsqueda y el envío (`encontrar()`
devuelve `null`), `rechazar()` en `:64` se llama sin `$documentoGuardado`, que recién se calcula en `:78`; igual si el
buscador o `Solicitante::from` lanzan. El documento del apoderado queda en `acreditaciones/` sin fila que lo nombre:
ni el acceso ARCOP ni la supresión lo encuentran. Corrección: calcular `$documentoGuardado` antes de buscar al titular,
pasarlo a ese `rechazar` y meter la búsqueda dentro del `try` (con la misma limpieza ante cualquier Throwable ajeno).

**Nota de test (a corregir junto):** `tests/PanelArcopTest.php:535`: con «titular» el campo probablemente no llega en
`$data`, así que el test no ejercita la rama `exigeAcreditacion` de `documentoGuardado`. Hacer que el test pruebe esa
rama de verdad (que falle si se quita).

Notas bajas sin cambio: consentimientos solo detectan colisiones (documentado); rutas/normalización y logs correctos.
