# Barrido 1 — data-py (release/2026-11-27 @5d5e82b)
- H-1 ALTA (verificado: DELETE anónimo 204): `data-py/src/hefesto_crud/factory.py:219-222,:373,:396` — `publicWritable`
  omite auth en POST, PATCH, DELETE y batch. Con `ficha_comercio` (pii: rut) + GET abierto se lista y borra/adultera toda
  la tabla sin cuenta. Fix: publicWritable solo afloja POST / (y batch si se decide); PATCH/DELETE siempre auth + dueño.
  Revisar también `packages/hefesto-php/src/Declarativo/SecurityPolicy.php:13`.
- H-2 MEDIA (verificado: `{` sin sesión → 422, no 401): `factory.py:330-331` (HEAD) y `:442` (fix) — `batch-ingest`
  declara `body: BatchIngestBody`; FastAPI parsea el cuerpo completo antes de auth y del tope de 1 MB → DoS de memoria
  sin cuenta. Fix: leer el cuerpo a mano tras auth y `_limit_body`, validar con `model_validate`.
- H-3 BAJA (fix/md-crud-lecturas): con publicWritable y dueño fijo, quien conozca un id lo borra. Se cierra con H-1.
- fix/md-crud-lecturas (2dafdcd…6d8f684) cierra lecturas, dueño, encrypt (incluida la fuga en respuestas de POST/PATCH)
  y public_read+pii; no cubre H-1 ni H-2; parte de un develop viejo (cuidado al resolver conflictos).
- Sin hallazgos: CLI synth, synthetic/, candado schema_sha256, inyección/SSRF/deserialización, logs.
- Tests de reproducción y sondas: scratchpad probe.py / probe_fix.py.
