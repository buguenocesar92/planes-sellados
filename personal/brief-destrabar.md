# Brief: destrabar UN carril (eres el arquitecto Fable; NO edites código del repo)

Flujo de César (29-nov): Fable arquitecto, MiniMax construye, Copilot critica el plan, Antigravity y Copilot revisan.
Skill: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Español; commits en español, sin atribución a IA.

1. Lee en el worktree `.superpowers/minimax/<slug>/`: `plan.md`, la última `revision-*.md`, `bloqueo.md` si existe,
   el final de `verificacion.txt` y `git log --oneline` de la rama. Lee también el log del carril que te indico.
2. Diagnostica por qué se detuvo:
   - **bloqueo.md**: decide si el constructor tiene razón. Si el defecto está en el PLAN (un comando de verificación
     imposible, una lista de archivos que no puede cumplirse, un falso positivo del escáner provocado por el texto
     del plan), corrige el plan con el cambio mínimo, deja una nota «Corrección del arquitecto (29-nov): …» y borra
     `bloqueo.md`. Nunca rebajes un control de seguridad para que pase: si el escáner tiene razón, es trabajo del
     constructor.
   - **revisar rc=2 (tres rondas con CAMBIOS)**: lee qué pide el revisor en la última revisión. Si son defectos
     reales, el constructor sigue (otra tanda de rondas). Si el revisor pide algo fuera del plan o contradictorio,
     acláralo en el plan (nota del arquitecto) sin quitar exigencias.
3. Si cambiaste el plan: `git add -f` + `git commit --only -m "plan(<slug>): <qué y por qué>" -- <plan.md y bloqueo si lo borraste>`,
   guarda antes `base=$(cat ~/.local/state/minimax-arquitecto/*/<slug>/base.txt)`, vuelve a sellar
   (`cd <wt> && bash $S/claude-arquitecto.sh sellar <slug> < /dev/null`) y RESTAURA `base.txt` con el valor guardado
   (re-sellar lo mueve al HEAD y la revisión perdería el diff). Busca el directorio de estado exacto con
   `ls -d ~/.local/state/minimax-arquitecto/*/<slug>`.
4. Relanza el carril (construcción + revisión, hasta 3 rondas) y espera a que termine:
   `CARRIL_WT=<wt> ~/bin/carga-segura <nombre> -- bash ~/Dev/reports/personal/cierres-aceleracion/carril3.sh <slug> sonnet >> <log> 2>&1; echo rc=$?`
   (córrelo en segundo plano y espera su aviso; puede tardar 30-60 min). rc 0 = aprobado; 4 = aprobado provisional
   (confirma con `ARQUITECTO_CADENA=copilot,claude CLAUDE_REVISOR_MODEL=claude-fable-5-2 bash $S/claude-arquitecto.sh confirmar <slug> < /dev/null`);
   6 = sin revisor con cuota (espera 30 min y repite con `--solo-revisar` como cuarto argumento); 2 = otra vez tres
   rondas: vuelve al paso 2 una vez más y, si se repite, para y reporta.
5. Con APROBADO: corre tú la suite del carril por `~/bin/carga-segura verif-<slug> -- bash -c '<comando final del plan sin escáneres>'`
   y comprueba con `git diff --name-only <base>...HEAD` que no se tocó nada fuera de lo previsto ni la skill del arquitecto.
Reglas: nada de push, PR ni merge. No leas .env ni secretos. No toques `.githooks`, la skill, ni checkouts vivos
(`~/Dev/scripts`, `~/.config-claude`). Todo lo pesado por `~/bin/carga-segura`.
Responde en ≤10 líneas: causa, qué cambiaste en el plan (si algo), resultado final (rc, veredicto, conteo de tests,
archivos tocados) y lo que quede pendiente.
