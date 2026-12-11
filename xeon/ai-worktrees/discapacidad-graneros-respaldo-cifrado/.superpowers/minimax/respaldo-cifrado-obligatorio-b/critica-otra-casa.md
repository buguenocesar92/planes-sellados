# Crítica de otra casa — respaldo-cifrado-obligatorio-b (ronda 6)

- Cuenta: agy cuenta 1 (~/.gemini de César), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini (agy por defecto (agy1.sh)), ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-07 07:18 -0300
- Plan criticado: sha256 06b7544d84b1704b

revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T07:15:10-03:00 contexto: git archive HEAD 2be9fde + .superpowers/minimax/respaldo-cifrado-obligatorio-b/plan.md tests
---
Se revisó [plan.md](file:///home/cesar/.cache/agy1.jVAT9a/.superpowers/minimax/respaldo-cifrado-obligatorio-b/plan.md) frente al código real del snapshot (`git archive HEAD`):

- **Anclajes y reemplazos verificados:** coinciden con el texto real en [README.md](file:///home/cesar/.cache/agy1.jVAT9a/README.md#L138-L142) (paso 3 del despliegue), [README.md](file:///home/cesar/.cache/agy1.jVAT9a/README.md#L260-L291) (restauración, recuadro de SOPS y variables del job, incluyendo el rango `:260-277` citado en el CHANGELOG), [DespliegueConRespaldoTest.php](file:///home/cesar/.cache/agy1.jVAT9a/tests/Feature/Seguridad/DespliegueConRespaldoTest.php#L157-L187) (el bloque de comandos del README con 4 espacios de sangría queda fuera del test de `docker compose` y no quedan referencias a `RESPALDO_CLAVE` ni `openssl enc`) y [.gitignore](file:///home/cesar/.cache/agy1.jVAT9a/.gitignore#L96) (`/respaldos/`). Tampoco hay menciones residuales en [WIKI.md](file:///home/cesar/.cache/agy1.jVAT9a/docs/WIKI.md) ni en [seguridad-strix-20261024.md](file:///home/cesar/.cache/agy1.jVAT9a/docs/seguridad-strix-20261024.md).
- **Nota sobre el snapshot:** `.github/workflows/ci-cd.yml` y `CHANGELOG.md` no están en este directorio porque [.gitattributes](file:///home/cesar/.cache/agy1.jVAT9a/.gitattributes#L9-L10) los marca `export-ignore` para `git archive`; el bloque bash completo y las referencias cruzadas en el plan son consistentes entre sí.
- **Lógica del bloque bash y seguridad:** el uso de FIFO + `tail -c 200` en segundo plano con `umask 077`, `set -euo pipefail`, `trap 'rm -f "$PARCIAL" "$FIFO" "$COLA"' EXIT`, `kill "$PID_COLA"` + `wait` en la rama de error (evita cuelgue si `tee` no abre el FIFO) y `if ! wait "$PID_COLA"` antes del `grep` de cierre cubre todos los caminos de fallo sin escribir el volcado completo en claro en disco ni exponer secretos.
- **Tests y conteos:** los 26 tests del Unit (10 rojos / 16 verdes sobre A), los 6 de [RedisReinicioEnCiTest.php](file:///home/cesar/.cache/agy1.jVAT9a/tests/Unit/RedisReinicioEnCiTest.php), los 4 de [PlataformaPhpRealTest.php](file:///home/cesar/.cache/agy1.jVAT9a/tests/Unit/PlataformaPhpRealTest.php) y los 15 de [DespliegueConRespaldoTest.php](file:///home/cesar/.cache/agy1.jVAT9a/tests/Feature/Seguridad/DespliegueConRespaldoTest.php) cuadran con los resultados esperados (`36 passed`, `15 warnings`) y los dobles (`$roto`, `$falta`, `$modoDump`, `$modoAge`) detectan los mutantes descritos. El comando final de `grep` exige código de salida `1` exacto y solo agrega `.ai` si existe.

No se encontraron objeciones de `[FONDO]` ni de `[FORMA]`.

CRITICA: SIN_OBJECIONES
--- rc=0
