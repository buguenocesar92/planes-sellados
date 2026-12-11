# hefesto-portal · security-txt-r5 (10-dic-2026)

- PR #68 `feature/security-txt` → develop, FUSIONADA (merge a65ab189, merge normal, rama conservada). CI 6/6 verde.
- Cadena: r3 (PHPStan `?CarbonInterface`, commit b0dfc02; merge de develop b547653 sin conflictos, 4a3e8aa) →
  r4 (bloqueado: Laravel 13.46 no excluye middleware por clase con parámetros) → r5 (exclusión por texto exacto del
  `cache.headers` del grupo, `Cache-Control: no-store`, regla documentada; commit 40a1631). Revisión Opus APROBADO.
- Pendiente de César: fijar SEGURIDAD_CONTACTO y SEGURIDAD_TXT_EXPIRA en el despliegue (sin ellas, 404) y comprobar
  con curl tras desplegar. MiSistemaTest no corre en el host (necesita registry-test); lo cubrió la CI.
