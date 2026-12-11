# config-claude: criticos-sin-gemini (6-dic)

**Estado:** APROBADO (Opus, revisión 2). Rango para instalar: `743259e..b8d216e` (rama `fix/criticos-sin-gemini`, worktree `~/ai-worktrees/config-claude-criticos-sin-gemini`). Instala Brain.

## Qué cambia
- `criticos.sh:37`: `CRITICOS_DEFECTO='copilot,deepseek,opus'`. `sellar`/`criticar` ya no lanzan agy por defecto, y así dejan de rotar el refresh token de la sesión de agy de César. gemini sigue disponible con `ARQ_CRITICOS=gemini,…`.
- Comentarios de `criticos.sh` y `claude-arquitecto.sh`, más `SKILL.md` (título, párrafo, eslabones, tabla).

## Evidencia
- cc09d81: tests en rojo; csg1 y csg2 fallaron cada uno por separado antes del cambio.
- b8d216e: el código.
- Verificaciones en `verificacion.txt`: las 3 suites del crítico 86/86; suite completa 474/474 con carga-segura; shellcheck, los dos grep de restos, red-team-fuzzer y universal-pattern-detector en 0.

## Proceso
- El plan pasó 6 rondas de crítica de Opus (de 8 objeciones a 0), todas con objeciones reales.
- Construyó sonnet vía claude-api, en dos fases: tests y código.
- Revisión 1: CAMBIOS (faltaba registrar un grep). Revisión 2: APROBADO.

## Efecto en datos (Ley 21.719)
- Copilot pasa a primer crítico: en cada sellado recibe el plan y el código de la lista blanca, redactado por RUT y correo.
- DeepSeek pasa a segundo crítico.
- Ambos efectos van declarados en el plan. Los repos municipales siguen vetados para DeepSeek y gemini.

## Pendiente
- El comentario de `criticos.sh:691-693` está desactualizado («se sella igual con AVISO»). Va en un slug aparte.
