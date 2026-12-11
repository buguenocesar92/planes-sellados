# guardian-allowlist: la allowlist no se versiona

`strix-guard/.gitignore:22` ignora `allowlist/` a propósito: las allowlists del operador tienen valores literales y
solo viven en el servidor. El constructor (haiku) lo detectó y no forzó el `git add -f`. Fue la decisión correcta.

Por eso el plan cambia de forma sin cambiar de fondo:
- **Allowlist:** no entra al repo. El arquitecto la instala como configuración del operador en
  `~/Dev/scripts/strix-guard/allowlist/hefesto-scaffold.toml`, dejando antes un respaldo.
  - Contenido: idéntico a `hefesto-scaffold.toml.txt` (sha256 `16d1bf71…a821dc5b9`).
  - Ese archivo está ignorado por git, así que no toca el trabajo ajeno del checkout.
- **Test:** `allowlist-hefesto-scaffold.bats` queda como evidencia en `allowlist-hefesto-scaffold.bats.txt`, porque en un
  checkout limpio no hay allowlist y fallaría.
- **Verificación:** está en `verificacion.txt`.
  - El bats dio 5/5 en verde.
  - Las 12 ramas quedaron sin hallazgos, con exit 0; sin la allowlist, 6 de las 12 sí dan hallazgos.
  - red-team-fuzzer: 0 ALTO.
