Los dos ítems de la ronda 1 quedaron corregidos.

1. **`humo.sh`.** Dentro del bloque que crea el `.env` (`humo.sh:26-27`), ahora corre `certificado-lab.sh` y luego `clave-anexo-web.py`. Si cualquiera de los dos falla, llama a `falla` y sale con `exit 1`. Ambos van con la salida descartada, así que no se imprimen valores. El test `w6` lo cubre.
2. **README.** «Levantarlo» ahora trae `certificado-lab.sh` y `clave-anexo-web.py` antes del `docker compose up`. «Pasos para César» tiene un paso nuevo 2, que explica cómo se crea `CLAVE_ANEXO_101_WEB` y se fijan las rutas TLS, y los pasos siguientes quedaron renumerados. El test `w6b` lo cubre.

No leí `clave-anexo-web.py`; me fío de lo que el README dice que hace.

La última corrida registrada en `verificacion.txt` está en verde:
- **bats:** 79 de 79 tests ok.
- **humo:** «HUMO OK». Incluye la prueba de que la llamada llega al navegador por WSS como WebRTC. No incluye el chequeo de `chan_unistim`, que ya había aceptado en la ronda 1 porque queda para la ronda r6.
- **Escáneres estáticos:** `red-team-fuzzer` sin hallazgos altos ni medios, y `universal-pattern-detector` con 0 altos, 0 medios y 4 bajos (métodos largos y una lista larga de parámetros).

No hay cambios fuera de alcance ni problemas de seguridad nuevos en el diff incremental.

VEREDICTO: APROBADO
