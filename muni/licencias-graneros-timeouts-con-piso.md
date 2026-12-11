# licencias-graneros: timeouts-con-piso (22-nov-2026)

- PR #160 → develop (CI del Xeon verde, mergeada 14:31). No llevada a main.
- Seis `(int) env()` de `config/licencias.php` (timeouts de OCR remoto, OCR en vivo, analítica y LLM; umbral de fotomontaje; caché de analítica) pasan a `EnteroDeEntorno::conMinimo(…, defecto, 1)`; cada servicio lee el valor por un método propio con el mismo piso.
- Riesgo que cierra: con una variable vacía, `Http::timeout(0)` esperaba sin límite.
- Plan: DeepSeek (5 rondas de objeciones, todas incorporadas). Construyó Claude Sonnet (MiniMax sin saldo, Codex sin cuota hasta 27-nov). Revisó Claude (2 rondas) y Antigravity Flash.
- Antes de main: confirmar el valor efectivo de OCR_REMOTO_TIMEOUT, OCR_REMOTO_TIMEOUT_VIVO, ANALITICA_TIMEOUT, ANALITICA_CACHE_MIN, LLM_TIMEOUT y VALIDACION_COPYMOVE_UMBRAL.
