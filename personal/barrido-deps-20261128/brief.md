# Brief: barrido de dependencias y CVE de UN repo Hefesto (planificador; NO escribir código del repo)

Eres el planificador de un carril de actualización de dependencias en un repo de Hefesto (cuenta `buguenocesar92`).
Español; código en inglés. Objetivo de César: llevar Hefesto a producción con sus PR de dependabot, actualizaciones y
CVE aplicados, con la suite local en verde. Nada de push, PR, CI, merges ni cierres de PR: solo local.

## Pasos
1. `sesion estado <checkout>` y `git -C <checkout> branch -r --sort=-committerdate | head -20`: si otra sesión ya tiene
   una rama de deps/CVE para lo mismo (`*deps*`, `*cve*`, `*symfony*`, `*dependabot*`), NO la dupliques: repórtalo y
   para.
2. Crea el worktree `~/ai-worktrees/deps-<repo>` con rama `chore/deps-20261128` desde `origin/<base>` (base del prompt).
3. Clasifica CADA PR abierto de dependabot/cve-auto del prompt: **aplicable** (se integra), **superado** (la base ya
   trae esa versión o una mayor) o **rompe** (major con cambio incompatible, o la suite cae; di qué cae). Para cada
   aviso de `composer audit` / `npm audit` del prompt: la versión mínima que lo cierra (verifícalo con
   `composer show -a <pkg>` / `npm view <pkg> versions`), sin saltar de major salvo que sea la única salida.
   Usa context7 o el changelog real ante un major; no inventes versiones.
4. Ejecuta en un prototipo (en `~/.cache/deps-<repo>-plan/`, nunca en /tmp) los comandos que el constructor va a
   correr, para que el plan sea ejecutable: `composer update <pkgs> --with-dependencies` / `npm install <pkg>@<v>` /
   editar `.github/workflows` con SHA de acción real (`gh api repos/<owner>/<action>/git/ref/tags/<tag>`), y la suite.
5. Escribe `<worktree>/.superpowers/minimax/deps-20261128/plan.md`:
   - `## Diagnóstico` (avisos con CVE/GHSA, versión actual → objetivo, PR dependabot y su clasificación).
   - `## Patrones de diseño (Refactoring Guru)`: «**No**: actualización de dependencias».
   - `## Tarea N` (1 a 4, agrupando por ecosistema: composer, npm, acciones): comando exacto, verificación con
     `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh deps-20261128 <N> '<cmd>'` que incluya
     la auditoría limpia (`composer audit --locked`, `npm audit --package-lock-only --audit-level=moderate`) Y la suite
     del repo (Pest/PHPUnit, PHPStan si existe, `npm test`/`npm run build` si existen); salida esperada; commit
     `git commit --only -m "<mensaje en español con el porqué, sin atribución a IA>" -- <lockfiles y manifiestos>`.
     Una actualización de dependencias no exige rojo: indícalo («sin rojo: no cambia comportamiento»).
   - Verificación `final`: suite completa + auditorías + `red-team-fuzzer .` + `universal-pattern-detector --with-semgrep .`.
   - `## Fuera de alcance` (incluye lo clasificado «rompe», con el motivo). Última línea exacta: `PLAN_LISTO`.
6. Commitea SOLO el plan (`git add -f` + `git commit --only -- .superpowers/minimax/deps-20261128/plan.md`, mensaje
   «plan: dependencias y CVE 28-nov») y sella: `cd <worktree> && bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/claude-arquitecto.sh sellar deps-20261128 < /dev/null`.
   No construyas ni revises: eso lo lanza el arquitecto.

## Reglas
- No leas ni edites `.env`; si un test necesita `.env`, usa `.env.example` copiándolo solo dentro del prototipo y dilo.
  Si la protección lo impide, no la rodees: deja constancia.
- No toques `.githooks/`, la skill del arquitecto, ni checkouts/ramas de otras sesiones. Nunca `gh auth switch`.
- Docker solo si la suite lo exige; libera lo que levantes.
- Si la base ya está limpia y no hay PR aplicables, no crees plan: repórtalo.

Responde en ≤15 líneas: worktree y si quedó sellado, tabla PR→clasificación, avisos→versión, comandos ejecutados y
resultado de la suite en el prototipo, constructor recomendado (haiku si es mecánico, sonnet si hay ajustes de código),
y dudas o conflictos con otras sesiones.
