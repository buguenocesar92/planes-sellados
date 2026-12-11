# laravel-muni-shared: geocodificación inversa (23-nov-2026)

Para la denuncia ciudadana rápida de seguridad-graneros (pedido de César vía dev-b4).

- **Método:** `Geocoder::inversa(float $lat, float $lng): ?array{dir: string, label: string, comuna: string}`
  - Usa Nominatim `/reverse` con la política de la clase: host fijo en constante, mismo User-Agent, límite compartido `geocoder:nominatim` (60/60 s), timeout de 8 s y caché de 30 días solo para aciertos.
  - Devuelve `null` y nunca lanza en estos casos: coordenadas inválidas (no sale a la red), fuera de Chile, sin calle, timeout, 429 o límite alcanzado.
- **Privacidad:** las coordenadas viajan redondeadas a 4 decimales (~11 m). Solo se envían `lat`, `lon`, `format`, `zoom`, `addressdetails` y `accept-language`. En los logs queda la clase de la excepción o el status, nunca las coordenadas.
- **Verificación:**
  - 18 tests nuevos con Http::fake (rojo y luego verde).
  - Suite completa: 707 pasan.
  - PHPStan, Pint, red-team-fuzzer y universal-pattern-detector (solo avisos bajos de tamaño de clase) con exit 0.
- **Revisión:** APROBADO por Claude Opus. Gemini, Copilot y Codex no tenían cuota. MiniMax no tenía saldo, así que construyó Sonnet en modo headless.
- **PR:**
  - #33 a develop, mergeado (e00b0f1).
  - Release 1.25.0: PR #34 a main, **sin mergear**. Lo mergea dev-b4 con la autorización de César; después van el tag v1.25.0 y el back-merge main→develop.
- **Pendiente:**
  - Una observación no bloqueante de la revisión: el segundo `Http::fake` del test de logs probablemente no cubre el caso 429. Ese log solo lleva el status.
  - El consumo en seguridad-graneros va en un carril aparte.
