# seguridad-graneros: geocerca-ajustes (24-nov)

- **PR:** #330 a develop. Rama `feature/claude-geocerca-terreno-20261124`, HEAD `6d0ff899`. Sin mergear.
- **Depende de:** #317, #322 y #325.

## Qué se hizo

- **#325 por merge** (`a6fe9f3a`): el candado del móvil queda primero en `registrarRastro()` y en `registrarEvidenciaDeReserva()`, antes de leer la bandera de Pennant.
- **Tests de 1020 con la bandera fuera de la caché** (`33ef4b07`): el constructor movió la bandera antes del candado y los casos fallaron.
- **§11.2** (`d03bd4f5`): el aviso de 15 minutos fuera de la zona también le llega al operador.
- **§11.3** (`3f2327b5`):
  - el login con precisión peor que 100 m entra;
  - la sala recibe `sin_confirmar`;
  - desaparece el código `ubicacion_imprecisa`.
- **Sala y ficha** (`6d0ff899`): muestran «Ubicación sin confirmar» en texto.

## Construcción y revisión

- **Constructores:** Opus hizo las Tareas 1 a 3 y Sonnet la Tarea 4 y la verificación final.
- **Revisión:** Gemini (argon) dio APROBADO en la ronda 1, con salida 0 y sin pendientes.

## Corrección del arquitecto

- **Qué falló:** el comando de la Tarea 3 listaba un archivo y también su carpeta, y Pest abortaba con exit 255.
- **Qué hice:**
  - corregí el plan y lo re-sellé;
  - restauré la base a `7b145a2a`;
  - retiré de `verificacion.txt` el bloque de ese comando imposible.
- **Dónde quedó anotado:** en `notas.md`.

## Riesgo abierto

Un login con mala precisión declarada entra desde cualquier lugar. Si el móvil nunca manda una lectura precisa:

- el turno sigue despachable;
- no dispara el aviso de 15 minutos.

César decide si ese estado lleva un tope de tiempo.
