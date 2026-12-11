revisor=agy cuenta 2 (directo, bwrap solo lectura) casa=Google/Gemini modelo=gemini-4-neon-high
fecha: 2026-12-10T18:48:14-03:00 contexto: git archive HEAD 16891db3 + .superpowers/minimax/mcp-github-sin-pat-r1/plan.md .superpowers/minimax/mcp-github-sin-pat-r1/pr-431.diff
---
Revisión independiente de seguridad de la PR #431 (`seguridad-graneros`, solo lectura).

### 1) Corrección y alcance frente al plan

- **Alcance exacto**: [pr-431.diff](file:///home/cesar/.cache/agy2.siTfF9/.superpowers/minimax/mcp-github-sin-pat-r1/pr-431.diff#L1-L182) modifica únicamente [.mcp.json](file:///home/cesar/.cache/agy2.siTfF9/.mcp.json#L38-L52) (`1da7fb91`) y añade [tests/Unit/McpSinTokenEnArchivoTest.php](file:///home/cesar/.cache/agy2.siTfF9/tests/Unit/McpSinTokenEnArchivoTest.php#L1-L149) (`16891db3`), sin tocar `composer.json`/`composer.lock`, `vendor/` ni otros archivos, cumpliendo [plan.md](file:///home/cesar/.cache/agy2.siTfF9/.superpowers/minimax/mcp-github-sin-pat-r1/plan.md#L48) y [plan.md](file:///home/cesar/.cache/agy2.siTfF9/.superpowers/minimax/mcp-github-sin-pat-r1/plan.md#L238).
- **Fidelidad al plan sellado**:
  - `declare(strict_types=1);`, PHP puro sin `TestCase` y docblock en español sin rutas `/home` ni nombres de máquina ([McpSinTokenEnArchivoTest.php](file:///home/cesar/.cache/agy2.siTfF9/tests/Unit/McpSinTokenEnArchivoTest.php#L3-L19)).
  - Exactamente tres funciones globales con `function_exists` y una sola aparición de cada regex ([McpSinTokenEnArchivoTest.php](file:///home/cesar/.cache/agy2.siTfF9/tests/Unit/McpSinTokenEnArchivoTest.php#L20-L39)), idénticas a [plan.md](file:///home/cesar/.cache/agy2.siTfF9/.superpowers/minimax/mcp-github-sin-pat-r1/plan.md#L77-L88).
  - Los cuatro tests con nombres exactos, orden de evaluación `(a) → (a2) → (b) → (c) → (d) → (e)` por servidor, mensajes fijos y entradas sintéticas por concatenación ([McpSinTokenEnArchivoTest.php](file:///home/cesar/.cache/agy2.siTfF9/tests/Unit/McpSinTokenEnArchivoTest.php#L41-L149)).
- **Compatibilidad**: no entra en conflicto con el test preexistente [HerramientasDelProyectoTest.php](file:///home/cesar/.cache/agy2.siTfF9/tests/Feature/HerramientasDelProyectoTest.php#L11-L124) (los 4 servidores obligatorios siguen intactos y `github` ya no contiene claves sensibles ni `npx`).

### 2) Seguridad

- **Exposición del token**:
  - Positivo: [.mcp.json](file:///home/cesar/.cache/agy2.siTfF9/.mcp.json#L38-L52) elimina el bloque `env` con `${GH_PAT_MUNI}` ([pr-431.diff](file:///home/cesar/.cache/agy2.siTfF9/.superpowers/minimax/mcp-github-sin-pat-r1/pr-431.diff#L21-L23)) y pasa solo el nombre de variable `"-e", "GITHUB_PERSONAL_ACCESS_TOKEN"` ([.mcp.json](file:///home/cesar/.cache/agy2.siTfF9/.mcp.json#L46-L47)); el secreto no queda en el repo ni en `argv`/`ps`/`/proc/<pid>/cmdline`.
  - Riesgo residual (no bloqueante, ya anotado fuera de alcance en [plan.md](file:///home/cesar/.cache/agy2.siTfF9/.superpowers/minimax/mcp-github-sin-pat-r1/plan.md#L251-L252)): `gh auth token --user muni-graneros` entrega el token de sesión completo de la cuenta; el solo lectura depende de `GITHUB_READ_ONLY=1` dentro del contenedor ([.mcp.json](file:///home/cesar/.cache/agy2.siTfF9/.mcp.json#L48-L49)), la imagen `:v1.11.0` ([.mcp.json](file:///home/cesar/.cache/agy2.siTfF9/.mcp.json#L50)) es tag mutable sin digest `@sha256:...`, y el valor sigue visible en `docker inspect` mientras corre el contenedor (mismo perfil que antes de la PR).
- **No impresión de secretos en logs de CI**:
  - Correcto: todas las comprobaciones sobre contenido de `.mcp.json` en [McpSinTokenEnArchivoTest.php](file:///home/cesar/.cache/agy2.siTfF9/tests/Unit/McpSinTokenEnArchivoTest.php#L60-L88) y [McpSinTokenEnArchivoTest.php](file:///home/cesar/.cache/agy2.siTfF9/tests/Unit/McpSinTokenEnArchivoTest.php#L99-L129) usan aserciones booleanas (`toBeTrue`/`toBeFalse`) con mensajes fijos, evitando que Pest imprima el JSON o valores filtrados.
  - Observaciones menores (no bloqueantes, ajustadas a [plan.md](file:///home/cesar/.cache/agy2.siTfF9/.superpowers/minimax/mcp-github-sin-pat-r1/plan.md#L106-L124)):
    1. [McpSinTokenEnArchivoTest.php](file:///home/cesar/.cache/agy2.siTfF9/tests/Unit/McpSinTokenEnArchivoTest.php#L56) interpola `{$clave}` en el mensaje de falla; solo filtraría un secreto en el caso extremo de que alguien pegara un `github_pat_...` (coincide con `(?<![A-Za-z])PAT(?![A-Za-z])`) como **clave** JSON de `env` en vez de como valor.
    2. [McpSinTokenEnArchivoTest.php](file:///home/cesar/.cache/agy2.siTfF9/tests/Unit/McpSinTokenEnArchivoTest.php#L95) usa `->toBe('mcp-github-muni')` sobre `$github['command']`; solo imprimiría un secreto si alguien lo escribiera en `command` y ejecutara el test 3 filtrado sin el test 2.
- **Inyección vía `args` y riesgos del envoltorio (`mcp-github-muni`)**:
  - Sin inyección de shell: los `args` en [.mcp.json](file:///home/cesar/.cache/agy2.siTfF9/.mcp.json#L41-L51) se pasan como vector JSON (sin shell intermedio) y [/home/cesar/bin/mcp-github-muni](file:///home/cesar/bin/mcp-github-muni#L5-L8) usa `set -euo pipefail` y `exec "$@"` correctamente entrecomillado (permisos en host: `0700`).
  - Observaciones sobre el envoltorio (fuera del repo y fuera de alcance según [plan.md](file:///home/cesar/.cache/agy2.siTfF9/.superpowers/minimax/mcp-github-sin-pat-r1/plan.md#L249)):
    1. **Proxy sin lista blanca**: [/home/cesar/bin/mcp-github-muni](file:///home/cesar/bin/mcp-github-muni#L6-L8) exporta `GITHUB_PERSONAL_ACCESS_TOKEN` y ejecuta cualquier `$@` sin validar que `$1` sea `docker`, ni la imagen, ni `GITHUB_READ_ONLY=1`. Como mejora posterior en el host, conviene restringir el envoltorio a `docker run` sobre `ghcr.io/github/github-mcp-server:*` con `-e GITHUB_READ_ONLY=1`.
    2. **Resolución por `$PATH` y portabilidad**: [.mcp.json](file:///home/cesar/.cache/agy2.siTfF9/.mcp.json#L40) usa `"mcp-github-muni"` por `$PATH` (el comentario en [/home/cesar/bin/mcp-github-muni](file:///home/cesar/bin/mcp-github-muni#L4) muestra ruta absoluta). Evita filtrar `/home/cesar` en el repo, con el riesgo estándar de `$PATH`-hijacking (igual que `docker`/`npx` en [.mcp.json](file:///home/cesar/.cache/agy2.siTfF9/.mcp.json#L4-L30)) y dependencia local en otros equipos.
    3. [/home/cesar/bin/mcp-github-muni](file:///home/cesar/bin/mcp-github-muni#L6) no comprueba explícitamente salida no vacía (`[ -n "$GITHUB_PERSONAL_ACCESS_TOKEN" ]`) si `gh` devolviera vacío con código 0.

### 3) Calidad del test

- **Sin falsos positivos**: validado sintácticamente (`php -l`) y ejecutado en memoria contra el [.mcp.json](file:///home/cesar/.cache/agy2.siTfF9/.mcp.json#L1-L54) actual; pasan los 4 tests. El lookaround `(?<![A-Za-z])PAT(?![A-Za-z])` en [McpSinTokenEnArchivoTest.php](file:///home/cesar/.cache/agy2.siTfF9/tests/Unit/McpSinTokenEnArchivoTest.php#L23) evita falsos positivos en `PATH`/`NODE_PATH`/`PLAYWRIGHT_BROWSERS_PATH`.
- **Detección de regresiones**: atrapa la configuración anterior (`3f1cd335`) en test 2 (`:55-56`) y test 3 (`:95`), así como interpolaciones (incluso con escapes Unicode JSON tras `json_decode`), literales `gh*`/`github_pat_`, `env`/`headers` no vacíos, credenciales en `url`, `args` no textuales o con claves de credencial (incluyendo `-eGITHUB_PERSONAL_ACCESS_TOKEN=...` en `:83-87`), `GITHUB_PERSONAL_ACCESS_TOKEN=` y `--env-file`/`--env-file=`.
- **Endurecimientos menores sugeridos (no bloqueantes)**:
  1. En [McpSinTokenEnArchivoTest.php](file:///home/cesar/.cache/agy2.siTfF9/tests/Unit/McpSinTokenEnArchivoTest.php#L101-L107), añadir un segundo `"-e", "GITHUB_READ_ONLY=0"` tras `"-e", "GITHUB_READ_ONLY=1"` no haría fallar el test, aunque Docker aplica el último `-e`.
  2. En [McpSinTokenEnArchivoTest.php](file:///home/cesar/.cache/agy2.siTfF9/tests/Unit/McpSinTokenEnArchivoTest.php#L99-L116), `str_starts_with($arg, 'ghcr.io/github/github-mcp-server:v')` no exige `$args[1] === 'run'`, posición final de la imagen ni versión numérica (`:v\d+\.\d+\.\d+`), ni que `-e` preceda a `GITHUB_PERSONAL_ACCESS_TOKEN`.

No hay hallazgos bloqueantes en los cambios de la PR #431.

VEREDICTO: APROBADO
--- rc=0
