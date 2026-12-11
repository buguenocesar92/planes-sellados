# scaffold-laravel-filament-pwa — candado del nonce de estilos (PR #207)

Fusionado a develop el 2026-12-01 (merge `3ae2368c`, head `abfc8821`). CI verde estricto: 5 checks en pass
(Pint + Pest, Proyecto generado, Playwright E2E, Trivy, gitleaks), leído dos veces sobre el mismo head.

## Qué cambia
- Candado de prueba sobre el nonce de los estilos (CSP): un cambio que lo rompa hace fallar la suite.

## Notas del CI
- Dos corridas cayeron en pasos de descarga del runner del Xeon, no por el código: «Secretos (gitleaks)» no pudo
  bajar el binario (curl 22) y «Pint + Pest» se canceló a los 30 min colgado en «Setup PHP». Se relanzó solo el job
  cancelado y pasó.

## Pendiente
- PR de docs de seguimiento (Filament `^5.12.2`, candado del nonce, máscara del buscador, conteos).
