# hefesto-scaffold: la API headless solo publica la lista permitida (21-nov)

- PR #124 (borrador) `fix/headless-lista-permitida` → develop, HEAD 8fc9cc6 (base cbd1046).
- Cambio rompiente. Con fallo cerrado, solo se publica lo que está en `allowed_resources` (slug canónico); lista vacía o que no es arreglo = nada; `excluded_resources` resta aunque el recurso esté permitido; el observador de rebuild sigue la misma lista (idempotente, una vez por modelo); `extra_models` también pasa por la lista. No hay variable de entorno.
- Verificación local: Generador 559 passed; Unit 53; Feature 800 passed (0 failed); proyecto generado (`--no-git`, con su propio vendor) 853 passed, 0 failed; PHPStan OK; escáneres 0 alto/medio.
- Revisión: Codex APROBADO (ronda 2), Gemini hydrogen APROBADO (ronda 3). Plan criticado por Codex en 2 rondas; DeepSeek 402.
- Proyectos ya generados sin adoptar: calify-fit-api y hefesto-cotizador (develop) publican todo lo no excluido, `onboarding-tours` incluido. hefesto-portal no lleva el motor headless.
- Evidencia: `~/Dev/reports/personal/evidencia-hefesto-scaffold-headless-lista-permitida/`.
