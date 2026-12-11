# Crítica Codex 2 de ci-tests-reales-r4 (2026-12-04 05:58, claude -p opus solo lectura; Codex sin cuota hasta 05:48, agy sin sesión)

Revisé el plan contra el código real y no encontré defectos que bloqueen.

- **Bloque python:** el texto que reemplaza aparece una sola vez, en `tests/borde.bats:257-258`, igual que el ancla de `:253`. Primero cambia la aserción vieja y después inserta el test nuevo, así que el `assert count == 1` no choca con el texto que el propio script agrega. Los escapes dan en bash el patrón esperado, con `\{` literal y `$'\trespond 404'` con tabulador.
- **Patrón del apex:** con `group_vars/contabo/vars.yml:300-306` y `islas-sitios.caddy.j2:85`, la única línea que calza es la de reservados (`coolify…, hefesto-studio.cl, www.hefesto-studio.cl {`). No calzan `supabase.…`, `*.hefesto-studio.cl` ni `http://supabase.…`. Las tres líneas siguientes son `tls internal`, `respond 404` y `}`, sin `reverse_proxy`. `isla.caddy.j2:4` genera `portal.hefesto-studio.cl {` en la columna 0.
- **Guion contra cuerpo:** los comandos de `verificar.sh` del guion (líneas 99, 105, 108 y 111) son idénticos a los del cuerpo (38 y 44-46). `$SLUG` lo exporta `construir-b.py`. La línea `exit=` coincide con el formato de `verificar.sh:179`. `make hooks` existe (`Makefile:60`).
- **Árbol y verificación final:** el commit usa `--only -- tests/borde.bats`. El final exige un solo commit desde `1c3238e`, un solo archivo cambiado y el árbol limpio, sin contar `.superpowers`.
- **Docker, red y secretos:** el guion no usa docker. `con_caddy` se salta el test cuando no está la imagen y no la descarga. No hay secretos ni contacto con servidores. `gh` solo aparece en el final remoto, que corre el arquitecto.
- **Verde que pasaría sin el cambio:** pasa igual sin la corrección, porque el test real se salta en local por la imagen y el nuevo es una guarda que ya pasa. El plan lo declara y lo cubre: el final remoto exige que el test «Caddy real: el Caddyfile completo…» pase por nombre en el CI con `TESTS_REALES=1`, y que ningún test esté en `not ok`. No cuenta como defecto.

VEREDICTO: APROBADO
