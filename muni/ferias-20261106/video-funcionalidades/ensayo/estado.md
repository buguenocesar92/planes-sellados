# Ensayo de grabación (2026-11-07)
Rama grabada: release/ferias-front-20261106 @ 600a2d7 (copia temporal, sin plan Blaze ni API). Archivo: seleccion.mp4 (130 s, h264 + aac + subtítulos VTT; `volumedetect` ok) y `seleccion.vtt`. Subtítulos también quemados en el video (ver fotogramas).

## Listas
- c05 La matriz final de 3 columnas (UI real: «Cargar matriz oficial», aviso de reemplazo, versión en historial)
- c08 Plantillas de feria (lámina; la UI real exige `regrabar.sh blaze`, sin probar)
- c14 Permisos granulares (UI real + lámina)
- c15 Reportes y exportación (UI real, tras el arreglo)

## Con problemas (corregidos)
- c15: el selector `getByText(/Ventas exportadas/)` resolvía la `<option>` oculta del filtro del historial y agotaba 30 s. Corregido a `/Ventas exportadas de/` (commit en la rama demo). Segundo intento verde.

## Observaciones
- c14: fotograma muestra casillas de permisos sin el aviso de motivo visible en el punto muestreado; revisar en la grabación completa.
- c15: en esta grabación sin Functions/API la exportación real no se confirma; la fila de bitácora que se muestra es la sembrada.
- Ruido en el log: MetadataLookupWarning (sin red de metadatos GCP), inofensivo.
