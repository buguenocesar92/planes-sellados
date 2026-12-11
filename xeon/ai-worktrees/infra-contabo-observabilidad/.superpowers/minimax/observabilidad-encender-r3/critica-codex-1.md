# Crítica Codex 1 de observabilidad-encender-r3 (2026-12-04 01:04, codex exec read-only; excepción Brain 4-dic: agy sin sesión)

1. `.superpowers/minimax/observabilidad-encender-r3/plan.md:1517-1520` — `construir-b.py` solo lee el plan sellado y actualmente no existe `.../observabilidad-encender-r3/plan.md` en el estado sellado; el lanzamiento termina antes de crear `bloqueo.md`. Corrección: sellar previamente este plan en el directorio esperado y verificar `cmp -s` contra la copia del worktree antes de lanzarlo.

2. `.superpowers/minimax/observabilidad-encender-r3/plan.md:85,1547` — se exige comprobar `BASH_MAX_TIMEOUT_MS`, pero el guion comprueba `BASH_DEFAULT_TIMEOUT_MS` y `construir-b.py:77` solo exporta esta última. Corrección exacta: exportar también `BASH_MAX_TIMEOUT_MS=3600000` y cambiar la línea 1547 a `test "${BASH_MAX_TIMEOUT_MS:-0}" -ge 3600000`.

3. `.superpowers/minimax/observabilidad-encender-r3/plan.md:1210-1213` — la prosa exige repetir una cuenta si `carga-segura` se corta, pero el guion usa asignaciones desnudas bajo `bash -e`; un retorno distinto de cero aborta el bloque antes de registrar o repetir. Corrección: capturar el retorno de cada `c1=$(...)`/`c2=$(...)` con `if ...; then` o `|| rc=$?`, registrar el corte y repetir antes de validar los conteos.

4. `.superpowers/minimax/observabilidad-encender-r3/plan.md:1028` — contiene `docker buildx imagetools inspect` sin sección `## Docker permitido`, sin imagen y con contacto a un registro real. Corrección: moverlo bajo `## Docker permitido`, declararlo manual y exclusivo de César, y usar la referencia completa `louislam/uptime-kuma:2.5.5-slim-rootless`.

5. `.superpowers/minimax/observabilidad-encender-r3/plan.md:30-31` — exige anotar la versión de Ansible “con que se obtuvo cada verde”, pero el guion solo la registra una vez en la línea 1552. Corrección: cambiar la exigencia a “anotar una vez la versión al inicio” o añadir ese registro después de cada verde.

VEREDICTO: OBJECIONES