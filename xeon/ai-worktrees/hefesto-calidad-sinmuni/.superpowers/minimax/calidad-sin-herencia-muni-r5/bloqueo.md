# Bloqueo publicación calidad-sin-herencia-muni-r5 (coordinador Opus, 10-dic) — paso 2b

Revisión Opus APROBADO, push aea190a3, CI en curso/verde. `/code-review high` sobre 4939fe2a..aea190a3 encontró un
hallazgo de correctitud (importante), así que el plan manda NO fusionar:

- `tests/Generador/UnProyectoHefestoNoArrastraIdentidadMuniTest.php:28`: el patrón `gob-(escudo|bar|footer|stripe)\b`
  no detecta variantes BEM (`gob-bar__brand`, `gob-footer_links`: `_` es carácter de palabra y `\b` falla) ni otras
  clases `gob-*` (`gob-topbar`, `gob-nav`), aunque el docblock promete bloquear «las clases `gob-*`».
  Corrección sugerida: `/\bgob-[a-z0-9_-]+/i` (o quitar `\b` y admitir sufijo), con un caso de prueba de cada variante.
Hace falta un plan nuevo con código (este slug solo registra evidencia). PR #218 abierta, sin merge.
