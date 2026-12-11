# Estándar mínimo del microservicio `transcriptor`

Fecha: 2026-09-21. Origen: spec `2026-09-21-grabacion-y-transcripcion-terreno-design.md` §2.4.

`~/Dev/ECOSISTEMA_KRAFTDO.md` («estándar de microservicios») no estaba en disco al escribir
esto. Se fija acá el mínimo que el `transcriptor` cumple, para que T12/T13 lo verifiquen punto
por punto y para que, cuando el estándar escrito aparezca, se contraste contra esta lista y no
contra la memoria. **Si el estándar dice otra cosa, manda el estándar.**

| # | Requisito | Cómo se cumple | Quién lo cobra |
|---|---|---|---|
| 1 | Python sólo para visión o ML | `faster-whisper` es ML; todo lo demás sigue en Laravel | Este documento |
| 2 | Red Docker privada, sin exposición a internet ni al host | Servicio sin `ports:`; red `seguridad-graneros_transcripcion` con `internal: true` | `ExposicionPuertosDesarrolloTest`, T13 (`docker compose config`) |
| 3 | Salida a internet DENEGADA desde el proceso que tiene el audio | Misma red interna; modelos horneados en la imagen; `HF_HUB_OFFLINE=1` y `HF_HUB_DISABLE_TELEMETRY=1` en el runtime | T13 (`docker compose exec transcriptor python -c "urllib…"` falla) |
| 4 | Autenticación de servicio | Token compartido en `.env` (`TRANSCRIPTOR_TOKEN`), cabecera `Authorization: Bearer`; sin token → 401 | pytest T12 |
| 5 | Nunca aceptar una URL ni un host desde el request | `POST /transcribir` recibe `multipart/form-data` con el binario y `modo`; ningún campo `url`/`modelo` | pytest T12 + Pest T7 |
| 6 | Salud consultable | `GET /salud` con modelo cargado, versión del motor y profundidad de cola | pytest T12, `TranscriptorCheck` T11 |
| 7 | Proceso de larga vida, modelo cargado una vez | Carga en el `lifespan` de FastAPI; `uvicorn --workers 1`; concurrencia por semáforo (1 turbo + 1 small) | pytest T12 |
| 8 | Recursos acotados | `mem_limit`, `cpus` en el compose; `OMP_NUM_THREADS`/`cpu_threads` por modelo | T13 |
| 9 | Sin datos personales en logs | Se registra duración, modo, milisegundos y estado; nunca el texto ni el nombre del archivo del cliente | pytest T12 |
| 10 | Versionado y reproducible | `requirements.txt` con versiones fijas; imagen base con etiqueta completa | T12/T13 |
| 11 | Sin persistencia | El audio vive en memoria durante la petición; no se escribe a disco; no hay volumen | pytest T12 (revisión del código) |
| 12 | Usuario no root en el contenedor | `USER transcriptor` en el Dockerfile | T13 |
