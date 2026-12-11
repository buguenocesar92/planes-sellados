Revisé el plan contra el código real. Casi todo se sostiene; tengo dos objeciones, una de contenido y una de proceso.

**Lo que comprobé y está bien**
- `CHANGELOG.md:5` dice hoy `## Sin liberar (en `develop`)`. Las líneas `:7-8` (traspaso, XRC-1/XRC-2) y `:14` (documentación, `docs/PENDIENTE.md`.) existen tal como el plan las cita.
- El conteo del diff del test Verde cuadra: salen 3 líneas (`:5`, `:8`, `:14`) y entran 8 (encabezado, 5 líneas físicas, 2 modificadas). `-- Documentación…` no cae en el filtro `^--- (a/|/dev/null)`.
- Después de editar, los números de línea que revisa el test (6 en blanco, 7 a 12 el bloque nuevo, 13 «Traspaso de cuenta: solo toca») coinciden.
- Lo que dicen las entradas nuevas coincide con el código:
  - PR #3: `install.sh:38-45` (`--managed-python`) e `install.sh:77-79` (falla si no importa `xeon_rc`).
  - PR #4: `deploy/xeon-rc-orchestrator.service.in:6-7` (`StartLimitIntervalSec`/`StartLimitBurst`) y la vigilancia en cada corrida en `scripts/cd-desplegar.sh:98-131`.
- La verificación final reproduce `.github/workflows/ci.yml:63-79`, con más exigencia: no admite tests saltados y shellcheck es obligatorio.
- El rojo de la Tarea 1 falla hoy, como debe, y la Tarea 2 sigue intacta aunque un fallo de `ls-remote` deje `r` vacío.

**Objeciones**

1. **La entrada del PR #9 describe mal la condición.** El plan escribe «va por delante de `origin/main`», pero `scripts/cd-desplegar.sh:102` usa `! git merge-base --is-ancestor HEAD refs/remotes/origin/main`. Eso también bloquea cuando la copia diverge de `origin/main`, no solo cuando va por delante. El propio comentario del script (`:14`) lo resume igual de mal, pero el CHANGELOG no debería repetirlo.
   - **Corrección:** en el bloque de la Tarea 1, cambiar la cuarta entrada por:
     ```
     - El CD no reinstala el bot si la copia tiene cambios, no está en `main` o no desciende de `origin/main`: avisa una
       vez y sale con error (PR #9).
     ```
   - Los tests Verde no cambian: la línea 11 solo se comprueba por su prefijo y la 12 queda idéntica.

2. **La revisión se sale de la cadena acordada sin decir por qué.** La sección «Revisión» fija `ARQUITECTO_CADENA=claude` y `CLAUDE_REVISOR_MODEL=opus`. La regla global vigente pide `ARQUITECTO_CADENA=copilot,codex,claude,claude-api,minimax` con `COPILOT_ARQUITECTO_MODEL=auto` («el code review lo hace Copilot, no Claude», 2026-11-03). Esto toca solo el CHANGELOG, no es zona sensible, y no se justifica gastar Opus.
   - **Corrección:** cambiar el comando por `ARQ_COMPUERTA_ENTREGA=0 ARQUITECTO_CADENA=copilot,codex,claude,claude-api,minimax COPILOT_ARQUITECTO_MODEL=auto ARQ_REPLAN_AUTO=0 bash $S/claude-arquitecto.sh revisar xrc-release-030-r2`.
   - Si se quiere Opus a propósito para mantener la misma casa que la revisión 1, dejarlo escrito en el plan con su motivo.

**Lo que no pude comprobar:** sin shell no pude correr `git log`. La atribución de los merges (`8eee85d` PR #4, `897ba6d` PR #5, `fd253a8` PR #3, `c977a09` PR #6, `f30621c` PR #8) y la afirmación de que el PR #5 subió la versión a 0.3.0 vienen del diagnóstico del plan. Solo `f30621c` = PR #8 coincide con el log reciente.

CRITICA: OBJECIONES
