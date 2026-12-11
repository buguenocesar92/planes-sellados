# scaffold-laravel-filament-pwa — Filament ^5.12.2 (PR #209)

Fusionado a develop el 2026-12-01 10:51 UTC (merge `fafe89c6`, head `ae4bed1f`). CI verde estricto: 5 checks en pass
(Pint + Pest, Proyecto generado, Playwright E2E, Trivy, gitleaks), leído dos veces sobre el mismo head.

## Qué cambia
- `filament/filament` y `filament/upgrade` pasan de `^5.10` a `^5.12.2`; el lock mueve los once `filament/*` de
  v5.12.0 a v5.12.2. Livewire queda en v4.4.10 y symfony 8.2.0 no se tocó.
- Assets de Filament republicados en `public/` (8 archivos).
- `tests/Feature/PisoDeFilamentTest.php`: el piso sube a 5.12.2.

## Por qué
5.12.0 tenía 13 avisos de seguridad publicados el 2026-11-28; el paso `composer audit` del CI bloqueaba todo PR.
`composer audit --locked` queda en cero, con y sin dependencias de desarrollo.

## Pendiente
- Los sistemas ya generados no lo reciben solos: cada uno sube Filament y republica sus assets.
- #207 (candado del nonce) y #208 (máscara del buscador) se actualizan con develop y esperan su CI.
- El CI tardó ~19 h en arrancar por saturación de la cola del Xeon (prioridad seguridad).
