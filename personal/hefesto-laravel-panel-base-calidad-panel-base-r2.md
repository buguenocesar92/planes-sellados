# hefesto-laravel-panel-base — calidad-panel-base-r2 (2-dic-2026)

**Estado:** APROBADO en definitivo por Gemini (`gemini-4-neon-high`) en la ronda 2. Codex y Copilot no tenían cuota. PR #6 contra `main`, head `3bf09c3`, MERGEABLE y CI verde. La rama no se rebasó (main avanzó solo en `63f369e`, un cambio de CI).

## Qué entra
- **Accesibilidad:**
  - Texto secundario en oscuro y palabras de estado «bien» y «lento» en claro con contraste 4,5:1.
  - «Urgente» dicho en texto.
  - Títulos que se parten en líneas en vez de recortarse.
- **Seguridad:**
  - Alcance de movimiento filtrado en SQL, con `canView()` como segunda llave. Se conservan los scopes globales y el soft-delete, ambos con tests y fixtures.
  - «Reintentar» con tope de 3 cada 30 s por persona, panel y tarjeta; el test exige exactamente 3.

## Rondas
- **Revisión 1 (Codex), CAMBIOS:** el tope admitía 0 reintentos y faltaban casos de scope global y soft-delete.
- **Ronda 2:** MiniMax se quedó sin cuota y la construyó sonnet.

## Riesgos pendientes
- El CI solo prueba PHP 8.3, sin 8.4/8.5 ni `composer audit`.
- No se verificaron en navegador el contraste, el ancho de 320 px ni el zoom al 200 %.

## Confirmación cruzada (Opus, auditor de seguridad, solo lectura): CONFIRMACION: APROBADO
No encontró ningún camino para saltarse el alcance:
- La subconsulta parte de `Resource::getEloquentQuery()` con `toBase()`, así que aplica los scopes y el tenant.
- El único `withoutGlobalScope` es `SoftDeletingScope`, condicionado a la config.
- Hay `canView()` por fila.
- El widget no tiene enlaces, búsquedas ni exportaciones.
- La clave del limiter la decide el servidor.

`AlcanceEnSqlTest.php`: 9 tests y 28 aserciones en verde.

Observaciones bajas, no bloquean y quedan pendientes:
- Si el modelo vive en otra conexión, se omite la subconsulta (`MovimientoReciente.php:92`) y solo queda `canView()`. Propuesta: excluir ese tipo del widget, cerrando por defecto.
- Falta un test propio de tenancy con `Filament::setTenant()`.
