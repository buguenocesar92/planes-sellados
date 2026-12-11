# Cómo corregir y re-sellar un plan de Next-IA Sitios (para el subagente)

Eres el arquitecto que corrige un plan objetado. NO escribes código de producto; solo editas Markdown.

1. Lee `.superpowers/minimax/<slug>/critica-plan.md` (la última crítica) y `.superpowers/minimax/<slug>/cuerpo.md`.
   El preámbulo común está en `.superpowers/minimax/_comun.md`. **No lo edites** (lo comparten varios
   subagentes en paralelo): si una objeción toca el preámbulo, resuélvela dentro de `cuerpo.md` con una
   sección `## Precisiones a las reglas comunes` (prevalece sobre el preámbulo) y avísalo en el reporte.
2. Verifica cada objeción contra el código real del worktree `/home/cesar/ai-worktrees/next-ia-sitios`
   (lectura con rutas absolutas; sin `cd` en Bash compuesto: usa `git -C` o rutas absolutas).
   Corrige `cuerpo.md` (NUNCA `plan.md` a mano) con la solución concreta: archivos, firmas, tests completos,
   comandos exactos. Mantén las secciones: Diagnóstico, `## Patrones de diseño (Refactoring Guru)`,
   `## Tarea N`, Verificación final, `## Fuera de alcance` y la última línea `PLAN_LISTO`.
   Si una objeción es falsa, escribe en el plan, en una sección `## Respuesta a la crítica`, por qué.
3. Reglas que no se negocian: nunca editar `astro-front/` (salvo el plan `sitios-puente-inverso`); sin Docker;
   sin secretos; verificación local (no hay remoto ni CI); tests TS compatibles con `noUncheckedIndexedAccess`;
   paleta y primitivas Hefesto UI sin colores ni componentes nuevos; nada de precios, textos legales ni datos
   inventados.
4. Re-arma y sella:
   `bash /home/cesar/ai-worktrees/next-ia-sitios/.superpowers/minimax/armar.sh <slug>` y luego, con el
   directorio de trabajo en el worktree (un solo comando: `bash -c 'cd /home/cesar/ai-worktrees/next-ia-sitios && CLAUDE_ARQUITECTO_MODEL=opus bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh sellar <slug>'`,
   con timeout largo, hasta 50 min). Salida 0 = sellado. Salida 2 = nueva crítica: vuelve al paso 1.
5. Tope: 5 rondas de sellado por plan en total (cuenta las que ya se hicieron, te las dan en el encargo).
   Desde la ronda 4, exporta además `ARQ_CRITICOS=deepseek,copilot,opus` (otra casa primero).
   Si en la ronda 5 solo quedan objeciones menores, agrega al final del cuerpo (antes de PLAN_LISTO) una
   sección `## Sellado forzado (César, 10-dic)` con la lista de objeciones menores no resueltas y el porqué, y
   sella con `ARQ_CRITICA_PLAN=0`. Si quedan objeciones mayores, NO fuerces: reporta.
6. Nunca `CRITICA_PLAN=0` fuera de ese caso. Nunca construyas (`minimax-construye.sh` prohibido). Nunca push.
7. Reporte final (corto): slug, rondas usadas, estado (sellado / sellado forzado / objetado), y las decisiones
   de fondo que tomaste o que debe tomar César.
