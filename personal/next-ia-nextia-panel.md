# next-ia · nextia-panel — APROBADO (Opus, revisión 2, 10-dic-2026)

Rama `feature/minimax-landing-visual` (sin remoto: sin push ni PR).

- Tarea 1 (`131f276`): avatar local en SVG (sin ui-avatars.com), iniciales escapadas, contraste ≥4,5:1 en los 256 tonos.
- Tarea 2 (`99023ae`): tema Next-IA sobre `hefesto/laravel-ui` (`public/css/next-ia/tema.css` tras la hoja del kit, `config/hefesto-ui.php` con nombre y logo).
- Capturas (`b085c44`): 8 PNG en `filament-admin/docs/capturas/`.
- Suite: 54 tests, PHPStan nivel 8 sin errores; escáneres sobre `dbfad09..HEAD` sin hallazgos altos.
- Revisión 2 con la compuerta de entrega apagada (motivo en `compuerta-apagada-20261210.md`).

Pendiente (plan aparte): en modo oscuro, las descripciones de las tarjetas KPI usan `colors()` (#C2410C y el cian oscuro) y
probablemente quedan bajo 4,5:1 sobre la tarjeta; la banda central de la franja de marca casi no se ve en la cabecera oscura.
