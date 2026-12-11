# Reporte seg-tel-f3

Desviaciones respecto del plan:
- «Copiar dirección anterior»: no se implementó. El historial (`Llamada1511Data.historial`) trae sólo estado, hora y anexo, sin dirección; el plan lo condiciona a que la traiga.
- «Pedir ubicación»: deshabilitado con «Próximamente» (no existe ruta en la consola; carril C).
- Ayuda de la sala: `AyudaDeAtajos` sólo lista atajos de teclado; no se añadió guía allí. Documentado en CHANGELOG.
- El rojo de la Tarea 2 se registró después de escribir la implementación, retirándola temporalmente (fallaron los 4 archivos de test) y restaurándola.
- Los tipos TS se regeneraron (`generated.d.ts`: `llamada_id`) con `typescript:transform`.
- Pendiente: parada de diseño con César antes de integrar (la UI no se vio en navegador).
