# seguridad-graneros: el pánico desde fuera de la comuna llega con su ubicación (24-nov)

- **Problema:** un pánico desde fuera de la caja de la comuna se rechazaba. La app lo reenviaba sin ubicación y llegaba
  con la última posición dentro de la caja, o sin ninguna.
- **Arreglo:** el pánico y el rastro se validan contra una caja regional, que solo descarta un GPS delirante. El
  incidente guarda su ubicación exacta y la marca «fuera de comuna».
- **Revisión:** Antigravity (provisional), confirmada por Claude.
- **Verificación:** PHPStan y Pest (127 tests) en verde, y los escáneres sin hallazgos.
- **PR:** #317 a develop.
- **Prerrequisito de despliegue:** aplicar la migración aditiva `agregar_fuera_de_comuna_a_incidentes`. Sin ella, el
  pánico falla.
