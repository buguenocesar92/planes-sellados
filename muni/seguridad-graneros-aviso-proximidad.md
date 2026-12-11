# seguridad-graneros: aviso por proximidad (24-nov)

- **Qué hace:** una patrulla libre a 300 m o menos de un incidente pendiente sin asignar recibe un aviso con tipo,
  prioridad y distancia, sin datos personales, y los botones «Tomarlo» y «Seguir». Tomarlo lo asigna por el
  Despachador y la sala queda avisada.
- **Pánicos y emergencias ciudadanas:** se avisan solo para informar, y la sala ve a qué patrullas se avisó.
- **Antirruido:** enfriamiento, velocidad, frescura, prioridad y un aviso por modo. La simulación queda excluida.
- **Concurrencia:** el primero que toca «Tomarlo» se queda con el incidente; a los demás se les responde 409 «ya lo
  tomó otra patrulla».
- **Revisión:** Antigravity (provisional), confirmada por Claude.
- **Verificación:** Pest, PHPStan, Vitest (3650), E2E (19) y los escáneres en verde. Carga: 7 consultas constantes por
  revisión.
- **PR:** #322 a develop. Depende del #305.
- **Para desplegar:** aplicar la migración `avisos_de_proximidad`. El interruptor nace apagado y se enciende recién
  con la APK nueva publicada.
