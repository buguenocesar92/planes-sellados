# Crítica del plan matriz-paquetes — 2026-11-28

## Antigravity: sin cuota (no criticó)
Intentado con `gemini_lectura` (bwrap, solo lectura), en el orden de César:
- `gemini-4-argon-high` → `RESOURCE_EXHAUSTED (429) Individual quota reached … Resets in 1h20m`.
- `claude-opus-5-5-low` (dentro de agy) → `RESOURCE_EXHAUSTED (429) Third-party quota reached … Resets in 96h47m`.
- `gemini-3.8-flash-high` → `RESOURCE_EXHAUSTED (429) Individual quota reached … Resets in 1h18m`.
DeepSeek (`claude-arquitecto.sh criticar`) se negó a enviar el plan: su filtro de secretos marca la línea
`TOKEN="$(timeout 20 "$GH" auth token …)"` (falso positivo; el plan no contiene secretos).

## Sustituto: crítico Claude (Opus) en solo lectura, sin contexto del arquitecto
Veredicto: `CRITICA: OBJECIONES` (15). Todas resueltas en plan.md antes de sellar:
1 `run !` a mitad de test pisaba $output/$stderr (descubrimiento, personal, muni): movidos al final;
2 negativas sobre reporte/aviso inexistentes: se exige que existan; muni exige que el stub corrió;
3 stub de avisar falla si hereda GH_TOKEN/GITHUB_TOKEN/TOKEN; 4 mensaje de respaldo con <sistema> sin owner;
5 índices BASH_REMATCH[3]/[4] de repo_de_url; 6 tabla de entidades en `datos_entidad` antes del guard;
7 validación de MATRIZ_DEV/REPORTES (absolutas), MATRIZ_GH_BIN (command -v), MATRIZ_AVISAR_BIN (-x con --aviso);
8 fallo al escribir el reporte → error y salida 1; 9 nombre con "\n" final pasaba test() de jq: filtro + `|| continue` + test nuevo;
10 unset GIT_DIR/GIT_WORK_TREE/…; 11 componentes semver acotados a 9 dígitos; 12 forma fija de lectura de tags sin tubería;
13 trampas de set -euo pipefail ((k++), asociativos, `[[ ]] &&`); 14 `git add` antes de `commit --only` en Tarea 1;
15 SC2034 provisional permitido en Tarea 1 y prohibido en Tarea 3.
