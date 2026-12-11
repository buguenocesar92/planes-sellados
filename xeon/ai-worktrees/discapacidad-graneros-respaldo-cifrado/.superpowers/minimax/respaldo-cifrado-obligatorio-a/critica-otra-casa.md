# Crítica de otra casa — respaldo-cifrado-obligatorio-a (ronda 6)

- Cuenta: agy cuenta 1 (~/.gemini de César), invocación directa, repo en solo lectura (bwrap)
- Casa: Google Antigravity / Gemini (agy por defecto (agy1.sh)), ARQ_GEMINI_MUNI=1 — no Claude
- Fecha: 2026-12-07 07:15 -0300
- Plan criticado: sha256 fd4b1a5d143734a5

revisor=agy cuenta 1 (directo, bwrap solo lectura) casa=Google/Gemini
fecha: 2026-12-07T07:13:21-03:00 contexto: git archive HEAD 2be9fde + .superpowers/minimax/respaldo-cifrado-obligatorio-a/plan.md tests
---
Se revisó el plan [plan.md](file:///home/cesar/.cache/agy1.znUJaB/.superpowers/minimax/respaldo-cifrado-obligatorio-a/plan.md) contrastándolo con el código disponible en el workspace:

- **Tests existentes y citas verificadas:** los tres bloques a reemplazar en [DespliegueConRespaldoTest.php](file:///home/cesar/.cache/agy1.znUJaB/tests/Feature/Seguridad/DespliegueConRespaldoTest.php#L37-L44), [DespliegueConRespaldoTest.php](file:///home/cesar/.cache/agy1.znUJaB/tests/Feature/Seguridad/DespliegueConRespaldoTest.php#L46-L55) y [DespliegueConRespaldoTest.php](file:///home/cesar/.cache/agy1.znUJaB/tests/Feature/Seguridad/DespliegueConRespaldoTest.php#L105-L113) coinciden textualmente con el archivo real, y el test del README ([DespliegueConRespaldoTest.php](file:///home/cesar/.cache/agy1.znUJaB/tests/Feature/Seguridad/DespliegueConRespaldoTest.php#L157-L164)) se conserva para el plan B. Los demás tests del archivo y los que inspeccionan el workflow ([RedisReinicioEnCiTest.php](file:///home/cesar/.cache/agy1.znUJaB/tests/Unit/RedisReinicioEnCiTest.php), [PlataformaPhpRealTest.php](file:///home/cesar/.cache/agy1.znUJaB/tests/Unit/PlataformaPhpRealTest.php), [RedisAutenticadoTest.php](file:///home/cesar/.cache/agy1.znUJaB/tests/Feature/Seguridad/RedisAutenticadoTest.php), [EntornoDeProduccionDelDespliegueTest.php](file:///home/cesar/.cache/agy1.znUJaB/tests/Feature/Seguridad/EntornoDeProduccionDelDespliegueTest.php) y [AuditoriaDeDependenciasBloqueaTest.php](file:///home/cesar/.cache/agy1.znUJaB/tests/Feature/Seguridad/AuditoriaDeDependenciasBloqueaTest.php)) no colisionan con los cambios propuestos.
- **`.gitignore`:** `/respaldos/` está presente en [.gitignore](file:///home/cesar/.cache/agy1.znUJaB/.gitignore#L96).
- **Test de aceptación y bloque bash:** la lógica del bloque (`set -euo pipefail`, `umask 077`, `age -r "$CLAVE_AGE" -o "$PARCIAL"`, piso de 512 bytes, `chmod 600`/`700`, `mv` atómico, retención de 7 incluyendo heredados, `trap` de limpieza) y los 17 casos de `RespaldoPrevioCifradoTest.php` (incluyendo el filtro de redirecciones con auto-test, `-T` en `docker compose exec`, ausencia de `age` y `gzip` con PATH aislado, inspección completa de `$dir` y `TMPDIR`, y `rc=$?; [ "$rc" -eq 1 ]` en los `grep` de verificación) son consistentes y no dejan huecos de seguridad ni ambigüedades para el implementador.
- **Nota de alcance de inspección:** `.github/workflows/ci-cd.yml` no está presente en esta copia (`git archive HEAD`) porque [.gitattributes](file:///home/cesar/.cache/agy1.znUJaB/.gitattributes#L9) marca `/.github export-ignore`; no obstante, las instrucciones de edición del plan anclan los reemplazos por texto exacto y no por número de línea.

No se encontraron objeciones de fondo ni de forma.

CRITICA: SIN_OBJECIONES
--- rc=0
